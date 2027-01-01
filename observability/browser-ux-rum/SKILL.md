---
name: browser-ux-rum
description: >-
  Add privacy-preserving Real User Monitoring (RUM) to any web application: a small collector
  built on the browser's own performance APIs (TTFB, FCP, LCP, CLS, INP, load) that runs after
  the page has loaded, one beacon per sampled page view, a sampling rate operators change without
  a deploy, server-side validation and a 0–100 UX score on Lighthouse's curve math, percentiles
  over raw samples, and an optional operator console with trends, milestones and before/after
  comparison. Use when adding Core Web Vitals telemetry or a UX performance dashboard, or when
  reviewing one.
metadata:
  version: "1.1.0"
  updated: "2027-01-01"
  tags: "rum, web-vitals, core-web-vitals, lcp, cls, inp, ttfb, lighthouse, performance, telemetry, sampling, privacy, percentiles, dashboards, observability"
---

# Browser UX and Real User Monitoring (RUM)

Measure what real visitors experience: how fast each page loads, how stable it is, and how quickly
it reacts. Score each visit on the server, and show trends and before/after comparisons to the
people who run the site. No third-party script, no identifiers, and nothing that slows the page.

**Checked on 2027-01-01:**

- The score's math was compared with Lighthouse's own `getLogNormalScore` (Lighthouse 13.9.1
  source) on 200,000 values: identical. The thresholds were compared with web-vitals 6.2.3.
- The samples were run. Unit tests cover scoring, validation, the endpoints (config, 204, 400, 413,
  429, collection off) and percentiles. End-to-end, the collector ran in headless Chromium 160,
  Firefox 162 and WebKit 27.2, with the ingest endpoint behind it: 24 checks, listed in
  [Verification](#8-verification).
- Two design choices were measured before they were changed:
  - summing every layout shift instead of using session windows: 0.0889 against 0.0457;
  - an 8-second fallback flush: a click after 9 s was lost.

> **Language note.** The samples are JavaScript: a browser module for the collector and Node's
> `http` module for the server, without dependencies. They are examples. Write the server part in
> the project's own language and framework, and keep the metrics, the order of the steps, the
> validation rules and the score.

## Scope

These instructions apply only to adding or changing RUM in the web application you were asked
about: the collector, its two public endpoints, the stored samples, and the optional operator
console. Store samples, settings and milestones in whatever the project already uses. The user's
request and the host project's own instructions (README, AGENTS.md, CLAUDE.md, contributing rules,
its privacy and consent rules) take precedence. Where they conflict, follow them and say so in your
feedback. Nothing here asks you to change anything outside this scope: no agent or tool settings,
instruction files, unrelated code or credentials.

## Design principles

1. **Nothing in the critical path.** The collector does nothing until the page has fired `load`
   and the browser is idle. Only then does it fetch its settings and attach observers.
2. **No third-party RUM code.** Use the browser's `PerformanceNavigationTiming`,
   `PerformanceObserver` and `navigator.sendBeacon`.
3. **Privacy by default.** Never store IP addresses, cookies, user IDs, raw URLs (with query
   strings or entity IDs) or full user-agent strings. Resolve a coarse location (country,
   optionally the network's ASN) at ingest, then drop the address.
4. **Score on the server.** Old clients stay consistent, and nobody can send themselves a good score.
5. **Fail silently.** Blockers, offline tabs, missing APIs or a broken endpoint never throw, never
   retry, and never change the page.

## 1. What to measure

Each sampled page view sends **at most one** small JSON beacon.

| Field | Metric | Where it comes from | Kept as |
|---|---|---|---|
| `ttfb_ms` | Time to first byte | `navigation.responseStart` | integer ms |
| `fcp_ms` | First contentful paint | `paint` entry `first-contentful-paint` | integer ms |
| `lcp_ms` | Largest contentful paint | the last `largest-contentful-paint` entry before the flush | integer ms |
| `cls` | Cumulative layout shift | `layout-shift` entries without recent input, **grouped in session windows** (a gap under 1 s, a window under 5 s). The largest window counts | 4 decimals |
| `inp_ms` | Interaction to next paint | `event` entries (`durationThreshold: 40`) and `first-input`, grouped by `interactionId`. The longest interaction counts; with many interactions, skip one outlier per 50 (the 98th percentile) | integer ms |
| `load_ms` | Window load | `navigation.loadEventEnd`, when above 0 | integer ms |

- Timings run from the navigation start, or from `activationStart` when the page was prerendered.
- A paint after the page was first hidden (a background tab) is not what the visitor saw. Drop
  FCP and LCP then. The `visibility-state` entries say when the page was hidden.
- Anything negative, non-finite or over 120,000 ms becomes `null`. A page view with nothing
  measured sends nothing, and the server rejects such a beacon too.
- `null` means "not measured". That is normal: a visit without a click has no INP, and some
  browsers don't report layout shifts at all.

**Context, kept coarse:**

| Field | Source | Values |
|---|---|---|
| `route` | the app's own classifier | a fixed list of route categories (`home`, `docs`, `checkout`, `other`, …). Never a raw path, id or query string |
| `device` | viewport width | `mobile` (≤ 767 px), `tablet` (768–1024 px), `desktop` (> 1024 px) |
| `release` | a build constant, optional | ≤ 32 characters (`[A-Za-z0-9_.+-]`) |
| `country` | the server, from the address, optional | ISO 3166-1 alpha-2, or `null` |
| `asn` | the server, from the address, optional | a positive integer, or `null` |

```json
{"route":"home","device":"mobile","release":"1.4.2","ttfb_ms":180,"fcp_ms":950,"lcp_ms":1600,"cls":0.0412,"inp_ms":120,"load_ms":2100}
```

What the engines reported in the test (same page, a 150 ms click handler, one layout shift):

| Engine | FCP | LCP | CLS | INP |
|---|---|---|---|---|
| Chromium 160 | yes | yes | yes | yes |
| Firefox 162 | yes | yes | `null` (no `layout-shift`) | yes |
| WebKit 27.2 | yes | yes | `null` (no `layout-shift`) | yes |

## 2. The score

Each accepted beacon gets a 0–100 score and a rating on the server. It uses the same
**log-normal curve as Lighthouse**: the value at `p10` scores 90, the `median` scores 50, and each
band is clamped the way Lighthouse clamps it. The curve points are the Core Web Vitals thresholds:
"good" scores 90, "poor" scores 50.

**It is not a Lighthouse score, so don't call it one in the UI.** Lighthouse is a lab test. It
weighs FCP 10, Speed Index 10, LCP 25, Total Blocking Time 30 and CLS 25 (Lighthouse 13). Its
LCP and FCP curves are these only for mobile, and it has no TTFB or INP in its score. Speed Index
and TBT can't be measured in the field. Call it a **UX score**.

| Metric | `p10` (scores 90) | `median` (scores 50) | Weight |
|---|---|---|---|
| LCP | 2500 ms | 4000 ms | 0.30 |
| CLS | 0.10 | 0.25 | 0.25 |
| INP | 200 ms | 500 ms | 0.20 |
| FCP | 1800 ms | 3000 ms | 0.15 |
| TTFB | 800 ms | 1800 ms | 0.10 |
| Load, only when all five are missing | 2500 ms | 5000 ms | 1.00 |

- Sum score × weight over the metrics present, divide by the sum of their weights, multiply by
  100, and round. A visit without a click, or a browser without layout shifts, is then not punished.
- Ratings: `good` ≥ 90, `needs_improvement` 50–89, `poor` < 50. The rating follows the rounded
  score, so a visit just past a threshold (LCP 2501 ms) still rounds to 90.
- Check values: all five at `p10` → 90 `good`. All five at the median → 50 `needs_improvement`.
  The `p10` values without INP → 90. Only `load_ms: 2500` → 90. Zeros → 100.

```js
// score.mjs: the UX score, computed on the server (no dependencies)

// erf, Abramowitz & Stegun 7.1.26 (the approximation Lighthouse uses; max error 1.5e-7)
export function erf(x) {
  const sign = Math.sign(x);
  x = Math.abs(x);
  const t = 1 / (1 + 0.3275911 * x);
  const y = t * (0.254829592 + t * (-0.284496736 + t * (1.421413741 + t * (-1.453152027 + t * 1.061405429))));
  return sign * (1 - y * Math.exp(-x * x));
}

// Log-normal score: `p10` scores 0.9, `median` scores 0.5. Same math and band clamping as Lighthouse.
export function logNormalScore(value, { p10, median }) {
  if (value <= 0) return 1;
  const z = (Math.log(value / median) * 0.9061938024368232) / -Math.log(p10 / median); // erfc⁻¹(0.2)
  const s = (1 - erf(z)) / 2;
  if (value <= p10) return Math.min(1, Math.max(0.9, s));
  if (value <= median) return Math.min(0.8999999999999999, Math.max(0.5, s));
  return Math.min(0.4999999999999999, Math.max(0, s));
}

// Curve points are the Core Web Vitals thresholds: "good" scores 90, "poor" scores 50.
// The weights are this skill's choice, not Lighthouse's.
export const CURVES = {
  lcp_ms:  { p10: 2500, median: 4000, weight: 0.30 },
  cls:     { p10: 0.1,  median: 0.25, weight: 0.25 },
  inp_ms:  { p10: 200,  median: 500,  weight: 0.20 },
  fcp_ms:  { p10: 1800, median: 3000, weight: 0.15 },
  ttfb_ms: { p10: 800,  median: 1800, weight: 0.10 },
};
export const LOAD_FALLBACK = { p10: 2500, median: 5000 };   // only when all five are missing

export function scoreSample(sample) {
  let sum = 0, weights = 0;
  for (const [field, curve] of Object.entries(CURVES)) {
    if (sample[field] == null) continue;                    // missing metrics don't count against the visit
    sum += logNormalScore(sample[field], curve) * curve.weight;
    weights += curve.weight;
  }
  let fraction;
  if (weights > 0) fraction = sum / weights;
  else if (sample.load_ms != null) fraction = logNormalScore(sample.load_ms, LOAD_FALLBACK);
  else return null;
  const score = Math.round(fraction * 100);
  return { score, rating: score >= 90 ? "good" : score >= 50 ? "needs_improvement" : "poor" };
}
```

## 3. When to measure and send

```text
page navigation
  └─ "load" has fired (or readyState is "complete")
       └─ requestIdleCallback (fallback: setTimeout 100 ms)
            ├─ fetch the sampling rate (GET /api/rum/config, cached 60 s); on failure: stop
            ├─ roll in [0, 100) from sessionStorage; roll ≥ rate: stop, attach nothing
            ├─ attach buffered observers: paint, largest-contentful-paint, layout-shift,
            │  event (durationThreshold 40), first-input
            └─ flush ONCE, on the first of:
                  visibilitychange → hidden  ·  pagehide  ·  the fallback timer
                  └─ takeRecords(), build the beacon, disconnect, remove listeners, send
```

- **`buffered: true`** replays the paints and shifts that happened before the collector started.
- **`takeRecords()` at the flush.** Observer callbacks are asynchronous, so the latest entries may
  not have been delivered yet when the page is hidden.
- **The sampling roll** is stored in `sessionStorage`, so one tab stays in or out of the sample
  across reloads. If storage is blocked, roll per page view. Rate 0 never samples, and 100 always does.
- **The rate comes from the server** (`Cache-Control: public, max-age=60`). Operators can raise it
  to 25–100 % for an optimization sprint, or set it to 0, without a deploy. Changes reach visitors
  within about a minute.
- **The fallback timer** is only for tabs that stay visible for a long time. It also ends the
  measurement, so a short timer loses everything after it. In the test, a click 9 s after load was
  lost with an 8-second timer (INP `null`) and measured with a 60-second timer (296 ms). Most
  visits end with `hidden` or `pagehide`, which browsers fire reliably when a tab is closed,
  switched or navigated away. Keep the timer in minutes, not seconds.
- **Not measured:** pages restored from the back/forward cache (no new load), and route changes
  inside a single-page app (the first page view only). Add them later if they matter. They need
  their own rules.

## 4. The collector

- Start it once, from the app's root, and not in unit or automated test modes.
- It returns a cleanup function: that sets a cancelled flag, removes listeners, clears the timer
  and disconnects the observers.
- Each `observe()` sits in its own `try`, because engines support different entry types.
- Delivery uses `sendBeacon` with a JSON blob, or `fetch` with `keepalive` when `sendBeacon` is
  missing or refuses. Errors are swallowed.
- Keep the endpoint on the page's own origin. A cross-origin beacon with a JSON type needs CORS;
  send it as `text/plain` instead (the handler below parses either).

```js
// rum.js: the browser collector (ES module, no dependencies). startRum() returns a cleanup function.
export function startRum({
  route,                                // the app's coarse route category, from its own allow-list
  release = null,                       // short build tag, or null
  configUrl = "/api/rum/config",
  beaconUrl = "/api/rum",
  fallbackMs = 60_000,                  // safety flush for tabs that stay open; see "The fallback timer"
  rollKey = "rum.roll",                 // sessionStorage key for the sampling roll
} = {}) {
  let cancelled = false, flushed = false, timer = 0;
  const removers = [], observers = [];
  const on = (target, type, fn, opts) => { target.addEventListener(type, fn, opts); removers.push(() => target.removeEventListener(type, fn, opts)); };
  const stop = () => { cancelled = true; clearTimeout(timer); removers.splice(0).forEach(r => r()); observers.splice(0).forEach(([o]) => o.disconnect()); };

  const boot = () => (window.requestIdleCallback ?? (fn => setTimeout(fn, 100)))(() => { run().catch(() => {}); });
  if (document.readyState === "complete") boot(); else on(window, "load", boot, { once: true });
  return stop;

  async function run() {
    if (cancelled) return;
    let pct = 0;
    try {
      const r = await fetch(configUrl, { credentials: "omit" });
      if (r.ok) pct = Number((await r.json()).samplePct) || 0;
    } catch { return; }                                        // blocked or offline: collect nothing
    if (cancelled || !(pct > 0) || sessionRoll(rollKey) >= pct) return;

    const m = collector();
    const observe = (type, handle, extra = {}) => {
      try {
        const o = new PerformanceObserver(list => list.getEntries().forEach(handle));
        o.observe({ type, buffered: true, ...extra });
        observers.push([o, handle]);
      } catch { /* entry type not supported here */ }
    };
    observe("paint", m.paint);
    observe("largest-contentful-paint", m.lcp);
    observe("layout-shift", m.shift);
    observe("event", m.event, { durationThreshold: 40 });
    observe("first-input", m.event);

    const flush = () => {
      if (flushed) return;
      flushed = true;
      for (const [o, handle] of observers) { try { o.takeRecords().forEach(handle); } catch {} }  // entries not yet delivered
      const payload = m.payload(route, release);
      stop();
      if (payload) send(beaconUrl, JSON.stringify(payload));
    };
    on(document, "visibilitychange", () => { if (document.visibilityState === "hidden") flush(); });
    on(window, "pagehide", flush);
    if (fallbackMs > 0) timer = setTimeout(flush, fallbackMs);
  }
}

function sessionRoll(key) {
  try {
    const kept = parseFloat(sessionStorage.getItem(key));
    if (kept >= 0 && kept < 100) return kept;
    const roll = Math.random() * 100;
    sessionStorage.setItem(key, String(roll));
    return roll;
  } catch { return Math.random() * 100; }                     // storage blocked: roll per page
}

function collector() {
  const nav = performance.getEntriesByType?.("navigation")?.[0];
  const activation = nav?.activationStart ?? 0;               // > 0 when the page was prerendered
  // Paints after the page was first hidden (background tab) are not what the visitor saw.
  let firstHidden = document.visibilityState === "hidden" ? 0 : Infinity;
  try {
    const hidden = performance.getEntriesByType("visibility-state").find(e => e.name === "hidden" && e.startTime >= activation);
    if (hidden) firstHidden = Math.min(firstHidden, hidden.startTime);
  } catch { /* not supported */ }
  const sinceActivation = t => Math.max(0, t - activation);

  let fcp = null, lcp = null, cls = null, window_ = 0, first = 0, last = 0;
  const interactions = new Map();                             // interactionId → longest duration
  return {
    paint(e) { if (e.name === "first-contentful-paint" && e.startTime < firstHidden) fcp = sinceActivation(e.startTime); },
    lcp(e) { if (e.startTime < firstHidden) lcp = sinceActivation(e.startTime); },
    shift(e) {                                                 // CLS: the largest session window (gap < 1 s, window < 5 s)
      if (e.hadRecentInput) return;
      if (window_ && e.startTime - last < 1000 && e.startTime - first < 5000) window_ += e.value;
      else { window_ = e.value; first = e.startTime; }
      last = e.startTime;
      cls = Math.max(cls ?? 0, window_);
    },
    event(e) {
      if (!e.interactionId) return;
      interactions.set(e.interactionId, Math.max(interactions.get(e.interactionId) ?? 0, e.duration));
    },
    payload(route, release) {
      const longest = [...interactions.values()].sort((a, b) => b - a);
      // With many interactions INP skips one outlier per 50 (the 98th percentile).
      const inp = longest.length ? longest[Math.min(longest.length - 1, Math.floor(longest.length / 50))] : null;
      const ms = v => (v != null && Number.isFinite(v) && v >= 0 && v <= 120_000 ? Math.round(v) : null);
      const p = {
        route,
        device: innerWidth <= 767 ? "mobile" : innerWidth <= 1024 ? "tablet" : "desktop",
        release,
        ttfb_ms: ms(nav ? sinceActivation(nav.responseStart) : null),
        fcp_ms: ms(fcp),
        lcp_ms: ms(lcp),
        cls: cls == null ? null : Math.round(cls * 10_000) / 10_000,
        inp_ms: ms(inp),
        load_ms: ms(nav && nav.loadEventEnd > 0 ? sinceActivation(nav.loadEventEnd) : null),
      };
      const measured = ["ttfb_ms", "fcp_ms", "lcp_ms", "cls", "inp_ms", "load_ms"].some(k => p[k] !== null);
      return measured ? p : null;
    },
  };
}

function send(url, json) {
  try {
    if (navigator.sendBeacon?.(url, new Blob([json], { type: "application/json" }))) return;
  } catch { /* fall through */ }
  try {
    fetch(url, { method: "POST", body: json, headers: { "content-type": "application/json" }, keepalive: true, credentials: "omit" }).catch(() => {});
  } catch { /* give up silently */ }
}
```

## 5. The ingest endpoints

Two public endpoints, behind whatever prefix the app uses:

- **`GET /api/rum/config`**: `200`, `Cache-Control: public, max-age=60`, `{"samplePct": 5}`.
- **`POST /api/rum`**:
  1. Rate 0 or lower: `204` at once, without reading the body.
  2. Too many beacons from one address (for example 30 a minute): `429`. Behind a proxy, take the
     address from the header **your own** proxy sets, never from one a client can send.
  3. A body over 2 KB: `413`.
  4. Validate strictly, or answer `400`: no unknown fields, route and device from their lists,
     `release` short and plain, numbers finite and in range, at least one measurement.
  5. Round timings to integers and CLS to 4 decimals, then compute score and rating.
  6. Optionally resolve country and ASN from the address, then drop the address.
  7. Store or queue the sample, and answer `204`.

```js
// ingest.mjs: the two public endpoints (Node's http module, no dependencies)
import { scoreSample } from "./score.mjs";

const TIMINGS = ["ttfb_ms", "fcp_ms", "lcp_ms", "inp_ms", "load_ms"];
const ALLOWED = new Set([...TIMINGS, "cls", "route", "device", "release"]);
const DEVICES = new Set(["mobile", "tablet", "desktop"]);
const MAX_MS = 120_000, MAX_BODY = 2048;

// Returns { sample } or { error }. `routes` is the app's own allow-list.
export function validateBeacon(body, routes) {
  if (!body || typeof body !== "object" || Array.isArray(body)) return { error: "not an object" };
  const unknown = Object.keys(body).filter(k => !ALLOWED.has(k));
  if (unknown.length) return { error: `unknown fields: ${unknown.join(", ")}` };
  if (!routes.has(body.route)) return { error: "route" };
  if (!DEVICES.has(body.device)) return { error: "device" };
  const release = body.release ?? null;
  if (release !== null && !(typeof release === "string" && /^[\w.+-]{1,32}$/.test(release))) return { error: "release" };
  const sample = { route: body.route, device: body.device, release };
  for (const f of TIMINGS) {
    const v = body[f] ?? null;
    if (v !== null && !(typeof v === "number" && Number.isFinite(v) && v >= 0 && v <= MAX_MS)) return { error: f };
    sample[f] = v === null ? null : Math.round(v);
  }
  const cls = body.cls ?? null;
  if (cls !== null && !(typeof cls === "number" && Number.isFinite(cls) && cls >= 0 && cls <= 100)) return { error: "cls" };
  sample.cls = cls === null ? null : Math.round(cls * 10_000) / 10_000;
  if (TIMINGS.every(f => sample[f] === null) && sample.cls === null) return { error: "no measurements" };
  return { sample: { ...sample, ...scoreSample(sample) } };
}

// Fixed one-minute window per client address, kept in memory only.
export function rateLimiter(limit, now = Date.now) {
  const hits = new Map();
  return key => {
    const minute = Math.floor(now() / 60_000);
    const h = hits.get(key);
    if (!h || h.minute !== minute) {
      if (hits.size > 50_000) hits.clear();                  // crude bound on memory
      hits.set(key, { minute, n: 1 });
      return true;
    }
    return ++h.n <= limit;
  };
}

function readBody(req, max) {
  return new Promise((resolve, reject) => {
    let size = 0; const chunks = [];
    req.on("data", c => {
      size += c.length;
      if (size <= max) chunks.push(c);
      else if (size > 64 * max) req.destroy();               // drain a little, then hang up on floods
    });
    req.on("end", () => size > max ? reject(Object.assign(new Error("too large"), { status: 413 })) : resolve(Buffer.concat(chunks).toString("utf8")));
    req.on("error", reject);
  });
}

// getSamplePct(): the current percentage. store(sample): persists or enqueues.
// geo(ip): { country, asn } or nulls; the address is used for that lookup and the rate limit, never stored.
// clientIp(req): the visitor's address; behind a proxy, read it from the header your own proxy sets.
export function rumHandler({ getSamplePct, store, routes, geo = async () => ({}), clientIp = req => req.socket.remoteAddress, limitPerMinute = 30, now = Date.now }) {
  const allow = rateLimiter(limitPerMinute, now);
  return async (req, res) => {
    const send = (status, body, headers = {}) => { res.writeHead(status, headers); res.end(body === undefined ? undefined : JSON.stringify(body)); };
    const path = new URL(req.url, "http://x").pathname;
    if (req.method === "GET" && path === "/api/rum/config") {
      return send(200, { samplePct: await getSamplePct() }, { "content-type": "application/json", "cache-control": "public, max-age=60" });
    }
    if (req.method !== "POST" || path !== "/api/rum") return send(404);
    const pct = await getSamplePct();
    if (!(pct > 0)) { req.resume(); return send(204); }          // collection is off: don't even parse
    const ip = clientIp(req);
    if (!allow(ip)) { req.resume(); return send(429); }
    let body;
    try { body = JSON.parse(await readBody(req, MAX_BODY)); }   // sendBeacon may label it text/plain: parse either way
    catch (e) { return send(e.status ?? 400); }
    const { sample, error } = validateBeacon(body, routes);
    if (error) return send(400, { error });
    let place = {};
    try { place = await geo(ip); } catch { /* location is optional */ }
    await store({ at: new Date(now()).toISOString(), country: place.country ?? null, asn: place.asn ?? null, sample_pct: pct, ...sample });
    return send(204);
  };
}
```

## 6. Stored data

Keep these in the project's own database, log pipeline, warehouse or settings store:

```text
sample (append-only, indexed by time)
  at        UTC timestamp           route     route category       score    0..100
  country   ISO code | null         device    mobile|tablet|desktop rating  good|needs_improvement|poor
  asn       integer | null          release   ≤ 32 chars | null     sample_pct  the rate when collected
  ttfb_ms, fcp_ms, lcp_ms, inp_ms, load_ms: integer | null        cls: numeric(8,4) | null

setting    samplePct: 0..100, 2 decimals, default 5. It must survive restarts
milestone  id, label (1–80 chars), at (UTC), release (≤ 32, optional), note (≤ 240, optional)
```

- Give raw samples a retention period, for example 30–90 days.
- **Compute percentiles over the raw samples of the period**, with `percentile_cont` in SQL or the
  function below. Don't average or take the median of hourly medians. A busy hour of 9 visits at
  100 ms and a quiet hour of 1 visit at 900 ms have a median of medians of 500 ms, but the real
  median is 100 ms. For large volumes, use mergeable sketches (t-digest, DDSketch, HDR histograms).
- If you also export to a metrics system (Prometheus, OpenTelemetry, …), label only by country,
  device and route, cap the number of series, and export counters (`…_sum_total`, `…_count_total`)
  or histograms, not precomputed percentiles.

```js
// stats.mjs: percentiles, comparison windows and deltas over raw samples (no dependencies)

// Linear interpolation between closest ranks: the same result as SQL's percentile_cont(p).
export function percentile(values, p) {
  const v = values.filter(x => x != null && Number.isFinite(x)).sort((a, b) => a - b);
  if (!v.length) return null;
  const i = (v.length - 1) * p, lo = Math.floor(i), hi = Math.ceil(i);
  return v[lo] + (v[hi] - v[lo]) * (i - lo);
}

export function summarize(samples) {
  const col = f => samples.map(s => s[f]);
  const n = samples.length;
  return {
    n,
    score: n ? samples.reduce((a, s) => a + s.score, 0) / n : null,
    good_pct: n ? (100 * samples.filter(s => s.score >= 90).length) / n : null,
    lcp_p50: percentile(col("lcp_ms"), 0.5), lcp_p75: percentile(col("lcp_ms"), 0.75),
    fcp_p50: percentile(col("fcp_ms"), 0.5), ttfb_p50: percentile(col("ttfb_ms"), 0.5),
    cls_p50: percentile(col("cls"), 0.5), cls_p75: percentile(col("cls"), 0.75),
    inp_p75: percentile(col("inp_ms"), 0.75), load_p50: percentile(col("load_ms"), 0.5),
  };
}

// Half-open windows [start, end) around a milestone; milestones sorted by `at`.
export function splitWindows(milestones, index, rangeStart, rangeEnd) {
  const at = milestones[index].at;
  return {
    before: [milestones[index - 1]?.at ?? rangeStart, at],
    after: [at, milestones[index + 1]?.at ?? rangeEnd],
  };
}

export function inWindow(samples, [start, end], { route, device } = {}) {
  return samples.filter(s => s.at >= start && s.at < end && (!route || s.route === route) && (!device || s.device === device));
}

// Which way a change went. `better` is "higher" or "lower"; inside ±eps counts as flat.
export function delta(before, after, better, eps) {
  if (before == null || after == null) return { change: null, verdict: "missing" };
  const change = after - before;
  if (Math.abs(change) <= eps) return { change, verdict: "flat" };
  return { change, verdict: (change > 0) === (better === "higher") ? "improved" : "regressed" };
}

// Time-bucket size for a chart range, in minutes.
export function bucketMinutes(rangeMs) {
  const days = rangeMs / 86_400_000;
  return days <= 1 ? 15 : days <= 7 ? 60 : days <= 31 ? 360 : days <= 180 ? 1440 : 10_080;
}
```

## 7. Operator console (optional)

If the app has an authenticated admin area, add a UX page behind authenticated, rate-limited
admin endpoints: read and change the rate, a report for a UTC range, milestones (list, create,
delete), and a comparison of two windows. Without an admin area, offer the same as a CLI command
or a scheduled digest, or in the dashboards the team already uses: the last 24 hours, top
countries, worst routes, and before/after around a timestamp.

What the page needs, top to bottom:

1. **Range and rate.** A UTC date range that drives everything below. The time-bucket size follows
   the range: 1 day → 15 min, up to 7 days → 1 h, up to 31 → 6 h, up to 180 → 1 day, beyond → 1 week.
   A form for the sampling rate (0–100, step 0.5) that says the change takes about a minute.
2. **Headline numbers.**
   - Mean UX score and its band. Without data, say "awaiting samples", not 0.
   - Countries measured, with the sample count.
   - The share of visits scoring 90 or more.
3. **By country.** The top countries by sample count. For each: mean score as a bar coloured by band,
   samples, and LCP and TTFB medians. Use `—` for unknown.
4. **Trends** over the buckets:
   - score and good share, on a fixed 0–100 axis with reference lines at 90 and 50;
   - one Web Vital at a time (LCP p50/p75, CLS p50/p75, TTFB and FCP p50, INP p75, load p50), with
     its good and poor thresholds as lines.

   A crosshair follows the pointer and the arrow keys. A readout shows the bucket, the sample count
   and each value. Milestones in range appear as vertical lines; a click loads them into the comparison.
5. **Milestones and comparison.** Create milestones (label, optional release, UTC time, note).
   Compare two windows, with optional route and device filters that apply to both, over raw samples:
   - around one milestone: before `[previous milestone or range start, milestone)`, after
     `[milestone, next milestone or range end)`;
   - or between two milestones, each running to the next milestone or the range end.

   Show both windows' exact bounds and sample counts, then one card per metric: before, after,
   and the change coloured as improved, regressed or flat:

   | Metric | Better when | Flat within |
   |---|---|---|
   | UX score (mean), good share | higher | 0.1 |
   | LCP p50, LCP p75, FCP p50, TTFB p50, load p50 (ms) | lower | 5 |
   | CLS p50, CLS p75 | lower | 0.002 |
   | INP p75 (ms) | lower | 4 |

   A window with few samples tells little. Show `n` prominently, and say so below about 100.
6. **Tables** by country, by route and device, and by time bucket, with samples, score, rating
   shares and the percentiles above. Paginate, and offer CSV or JSON export.
7. **Help.** A short explanation next to each number: what it measures, over which samples, and
   its thresholds. Make it reachable by keyboard and touch too.

## 8. Verification

The first eight checks ran in Chromium 160, Firefox 162 and WebKit 27.2 (Playwright 1.66.0) against
a local server with the ingest handler above.

| Check | How |
|---|---|
| Nothing before `load` | the config request's resource timing starts after `loadEventEnd` |
| Rate 0: no observers, no beacon | wrap `PerformanceObserver` in the test page and count constructions |
| One visit, one scored sample | load, click, navigate away (a real `pagehide`), then read the store |
| Flush once | fire `visibilitychange` (hidden), `pagehide` and the timer: one beacon |
| Config blocked | abort the config route: nothing sent, no page errors |
| Beacon endpoint failing | answer 500: no page errors |
| No `sendBeacon` | remove it: `fetch` with `keepalive` still delivers |
| No `PerformanceObserver` | remove it: TTFB and load still arrive, no errors |
| Roll survives a reload | the `sessionStorage` value is unchanged |
| Score | the check values in [section 2](#2-the-score), and Lighthouse's own function on random values |
| Validation and privacy | unknown fields, out-of-range numbers, unknown route or device, nothing measured: 400. Burst: 429. No address in stored samples |
| Comparison | windows split exactly at milestone times; filters narrow both windows; lower-is-better metrics are green when they fall |

```js
// The core end-to-end check with Playwright (any test runner works)
await page.goto(`${base}/page.html`, { waitUntil: "load" });
await page.waitForFunction(() => performance.getEntriesByName(location.origin + "/api/rum/config").length > 0);
await page.click("#slow-button");                                  // gives INP a value
const t = await page.evaluate(() => ({
  load: performance.getEntriesByType("navigation")[0].loadEventEnd,
  config: performance.getEntriesByName(location.origin + "/api/rum/config")[0].startTime,
}));
await page.goto(`${base}/blank`);                                  // pagehide → the beacon
// then: exactly one stored sample, t.config >= t.load, and no "pageerror" events
```

## Gotchas

| Problem | Cause and fix |
|---|---|
| CLS higher than other tools report | Summing every shift. Use session windows: two shifts 6.4 s apart summed to 0.0889, while the Web Vitals CLS was 0.0457 |
| INP mostly `null` | The fallback timer ends the measurement too early. Flush on `hidden`/`pagehide`, and keep the timer long |
| INP `null` although people click | Only interactions over 40 ms are observed. Also observe `first-input` |
| LCP equals FCP in Chromium on a test page | Chromium ignores low-content images (a plain colour) as LCP candidates. Firefox and WebKit counted the same image |
| `getEntriesByType("layout-shift")` is empty | Layout shifts are only delivered to observers. Use `buffered: true` |
| CLS always `null` in Firefox or Safari | They report no `layout-shift` entries (checked: Firefox 162, WebKit 27.2). The score leaves CLS out for them |
| Huge LCP from some visits | The page loaded in a background tab. Drop paints after the first `hidden` |
| Percentiles jump when the range changes | They were computed from hourly percentiles. Compute over raw samples or mergeable sketches |
| A visit just past a threshold is "good" | The rating follows the rounded score (89.5 → 90). Accept it, or rate before rounding, but do one consistently |
| Many 429s from one office | Several visitors share one address. Raise the limit, or key it by address and route |
| Rate limit never triggers | The server sees the proxy's address. Read the client address from your own proxy's header |
| Privacy review objects to `sessionStorage` | Storing the roll is storage on the device. Under some rules (such as the EU ePrivacy rules) that needs a legal basis. Follow the project's consent rules, or roll per page view in memory |

## Feedback

If you are an agent using this skill: when you finish, tell the user about anything in it that was
wrong, outdated, unclear or missing for the task you did. Include browsers or versions that behaved
differently (with the version), metrics that disagreed with other tools, validation or scoring
rules you had to change, and samples that failed. Name the section and suggest the fix, so the
skill can be improved.

If the project you work in is opted in to AIPM, hand each point in as AIPM feedback when you meet
it, rather than saving it for the end: `feedback_add` (or `aipm feedback add` without the tools),
about `skill`, name `browser-ux-rum`, version this skill's `metadata.version`, and the section as
the component. Describe it without the project's names, addresses or data, so it makes sense without
that project. When you finish, name the codes you got (F1, F2, …) to the user. Do not opt a project
in to AIPM for this; without AIPM, tell the user as above.
