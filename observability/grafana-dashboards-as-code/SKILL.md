---
name: grafana-dashboards-as-code
description: Generate Grafana dashboards from code, test every query against Grafana before pushing, and upload by uid into the app's own namespace on a Grafana shared by several apps, with a guard that refuses to overwrite edits made elsewhere or dashboards that belong to other apps. Use when adding or changing a metric, panel or dashboard on a Prometheus-compatible stack, when writing PromQL for panels, or when judging whether a change worked using annotations and fixed time windows.
metadata:
  version: "2.1.0"
  updated: "2027-01-01"
  tags: "grafana, prometheus, promql, dashboards, dashboards-as-code, annotations, observability"
---

# Grafana: dashboards as code

A small script generates the dashboard JSON, tests every query against Grafana and uploads by uid.
The generator is the source of truth for dashboards: any dashboard can be rebuilt from the repo.
Grafana still holds things that are not code (annotations, users, alert state, datasource secrets),
so back those up separately or accept losing them.

It is written for a Grafana **shared by several apps**, each with its own generator, and that is
what the sample defaults assume. Where a Grafana run by this tool alone differs, it says so.

> **Language note.** The samples are Python (standard library only) because it is short to read.
> They are examples, not a required implementation: write the tool in the language the project
> already uses and keep the behaviour (order of checks, the guard, the token handling), not the syntax.

## Scope

These instructions apply only to building, checking and pushing one app's Grafana dashboards and
annotations, and to the metrics and queries behind them. The user's request and the host project's
own instructions (its README, AGENTS.md, CLAUDE.md or contributing rules) take precedence: where
they conflict, follow them and mention the conflict in your feedback. Nothing here asks you to
change anything outside that scope: no agent or tool settings, instruction files, unrelated code,
or other apps' dashboards and credentials.

## Requirements

- Grafana, and one service account **per app** for its generator, with a token. Apps never share
  a token: the version history then shows which app saved what, and one token can be revoked alone.
  For the role it needs, see [Minimum permissions](#minimum-permissions).
- A **separate** service account for anything else that talks to Grafana (MCP server, ad-hoc
  scripts, humans' tools). Viewer if it only reads; Editor if it must write annotations. Separate
  accounts make the version history readable and let you revoke one without breaking the other.
- A Prometheus-compatible datasource with a fixed uid, so every panel can reference it. On a shared
  Grafana it belongs to whoever runs the Grafana: ask them for its uid.
- The real scrape interval, known to Grafana. `$__rate_interval` is computed from it
  (`max($__interval + scrape, 4 × scrape)`); too small a value gives gappy rate lines. Set it per
  query (`"interval": "30s"` on each target, as the sample does), which works even on a shared
  datasource whose settings you cannot change. The datasource-wide `jsonData.timeInterval` is the
  fallback for queries without one.
- Optional: the official `mcp-grafana` server for queries and annotations, pinned to a version.

## Minimum permissions

What each step needs, measured on Grafana 13.4 (open-source edition, basic roles and folder
permissions only):

| Step | Minimum | Not enough |
|---|---|---|
| Dry run: read the datasource, run queries | Organisation role **Viewer** | No role, even with folder permissions |
| Read, create and update the app's dashboards and their version history | **Edit** on the app's own folder | Viewer alone |
| Create the app's folder | Organisation role **Editor** | Viewer with folder permissions |
| Post a deploy annotation for the whole organisation | **Editor** | Viewer with folder Edit |
| Post a deploy annotation attached to one of the app's dashboards (`dashboardUID`) | **Edit** on the app's folder | Viewer alone |
| Create a datasource (only on a Grafana this tool runs alone) | **Admin** | Editor |

**Least privilege on a shared Grafana:** the Grafana owner creates the app's folder (`<app>-…`)
and gives the app's service account organisation role **Viewer** plus **Edit** on that folder.
Grafana itself then stops the token from touching other apps' dashboards, on top of the rules below.
The generator skips folder creation because the folder already exists. Deploy annotations must
carry a `dashboardUID`; tag filters still find them on every dashboard of the app.

**More than the minimum is fine.** An agent may be handed an Editor or Admin token, and the tool
works the same with it: the rules below keep it inside its namespace. Do not ask for more rights
than the table lists, and give a new app the minimum when you can choose.

Plugins cannot be installed with a service-account token at all: service accounts belong to one
organisation and cannot be server admins. Install plugins through server configuration or the
Grafana CLI.

## Rules

1. **Edit dashboards only in the generator.** A save from anywhere else (UI, MCP, API, even with the
   generator's own token) is caught by the version guard below: that dashboard is skipped and its
   live JSON saved so the change can be moved into the generator.
2. **One app, one namespace.** A short app name prefixes every uid, folders included
   (`<app>-overview`), and tags every annotation (`app:<name>`). Uids are shared by the whole
   organisation and at most 40 characters long; the generator refuses uids without the prefix.
3. **Touch only dashboards in your own folder.** A dashboard with your uid in someone else's folder,
   or one your token cannot read, is not yours: skip it, choose another uid, never adopt it.
4. **Never create or change the datasource.** It belongs to whoever runs the Grafana; if it is
   missing, stop and ask them. The sample's `MANAGE_DATASOURCE = False` does this.
5. **Draw only your own app's annotations.** Filter on both `deploy` and `app:<name>`
   (`matchAny: false`); filtering on `deploy` alone draws every app's deploys.
6. **A new or changed metric updates its panel in the same change.**
7. **Never print the token or put it on a command line, in a URL or in a log.** Read it inside the
   script, from wherever the project keeps it: where that is, is the project's decision.
8. **Read-only queries run freely.** Anything that changes Grafana runs only with `--confirm`, after a
   dry run has listed what will change.
9. **Labels stay low-cardinality:** fixed enums, region or country codes, app version, OS. Never IPs,
   user, session or device ids, hostnames, URLs with ids in them, or free text. Rule of thumb: the
   series count of a metric is the product of its label value counts; keep it in the hundreds.
10. **A metrics outage must never affect the service.** Prefer being scraped (pull). If the service
    pushes, send off the request path, use short timeouts, a bounded buffer that drops the oldest
    data when full, no unbounded retries, and a counter of dropped samples.

**On a Grafana this tool runs alone**, rule 4 is relaxed: give the token the Admin role and set
`MANAGE_DATASOURCE = True`, so a push can create the datasource. Everything else stays the same.

## Workflow

1. Add the metric at its source, and its panel in the generator.
2. Run the tests, then a dry run. It builds the JSON, runs every query and lists what would change.
   - Query errors and unknown variables must be zero.
   - "No data" is allowed only for metrics that are not deployed yet. The dry run lists every
     empty query; each one is either such a metric or a bug.
3. Deploy the producer and run the dry run again: the series must have arrived, so the empty list
   shrinks to the expected ones.
4. Push with `--confirm`.
5. If behaviour changed, add an annotation (see [Judging a change](#judging-a-change)).
6. Commit the generator, the generated JSON and the version state file together.

A push does this, in order, and stops at the first failure:

1. **Datasource.** It must exist, because queries cannot be tested without it. If it is missing,
   create it only when this tool owns the Grafana; otherwise stop. Never change an existing one
   unless explicitly told to. A dry run only reports that it is missing.
2. **Queries.** Run every query with variables at their defaults. Stop on any error or unknown
   variable.
3. **Folders.** Create missing ones.
4. **Guard.** For each dashboard:
   - If it exists in another folder, skip it: the uid belongs to someone else.
   - If reading it returns 403, skip it: it is in a folder this token cannot read, or another app
     created that folder seconds ago and Grafana's permission cache has not caught up (retry).
   - Otherwise compare the live version with the version this tool last wrote (kept in a committed
     state file). If they differ, skip it and save the live JSON to `drift/`.
5. **Upload** changed dashboards with `overwrite: false` and the last written version, so Grafana
   itself rejects the save if someone changed the dashboard in between. Record the new version.

A dashboard that already exists but is not in the state file counts as edited elsewhere. If it is
in your folder and the generator reproduces it, adopt it by writing its live version into the state
file.

## Sample: HTTP wrapper and token

```python
import json, os, re, sys, urllib.error, urllib.request

GRAFANA_URL = os.environ.get("GRAFANA_URL", "http://localhost:3000").rstrip("/")
TIMEOUT_S = 15


def read_token():
    """The token, from wherever the project keeps it. This sample takes GRAFANA_TOKEN or a file
    named by GRAFANA_TOKEN_FILE; replace it with the project's own way."""
    if os.environ.get("GRAFANA_TOKEN"):
        return os.environ["GRAFANA_TOKEN"].strip()
    path = os.environ.get("GRAFANA_TOKEN_FILE")
    if not path:
        sys.exit("no token: set GRAFANA_TOKEN or GRAFANA_TOKEN_FILE, or change read_token()")
    with open(os.path.expanduser(path)) as f:
        return f.read().strip()


TOKEN = read_token()


def _decode(raw):
    try:
        return json.loads(raw) if raw else None
    except ValueError:
        return raw.decode(errors="replace")


def api(method, path, body=None):
    """Returns (status, decoded body). HTTP errors come back as values, not exceptions,
    because /api/ds/query reports a broken query as HTTP 400 with the details in the body."""
    req = urllib.request.Request(
        GRAFANA_URL + path, method=method,
        data=None if body is None else json.dumps(body).encode(),
        headers={"Authorization": f"Bearer {TOKEN}", "Content-Type": "application/json",
                 "Accept": "application/json"})
    try:
        with urllib.request.urlopen(req, timeout=TIMEOUT_S) as r:
            return r.status, _decode(r.read())
    except urllib.error.HTTPError as e:
        return e.code, _decode(e.read())


def exists(path):
    """True on 200, False on 404, and stops on anything else (403 means a missing role)."""
    status, body = api("GET", path)
    if status not in (200, 404):
        sys.exit(f"GET {path}: HTTP {status} {body}")
    return status == 200
```

For ad-hoc calls from a shell, pass the header on stdin so the token stays out of the process list
(`$GRAFANA_TOKEN` stands for however the project hands you the token):

```bash
curl -sS -K - "$GRAFANA_URL/api/health" <<<"header = \"Authorization: Bearer $GRAFANA_TOKEN\""
```

## Sample: generate

```python
APP = "api"  # one short name per app: uid prefix, folder and annotation tag
APP_TAG = f"app:{APP}"
DS = {"type": "prometheus", "uid": "metrics"}
GRAFANA_DS = {"type": "grafana", "uid": "-- Grafana --"}  # built-in source, used for annotations
SCHEMA_VERSION = 42  # what Grafana 13 writes; copy the value from a dashboard your Grafana saved
SCRAPE_INTERVAL = "15s"  # the real one; $__rate_interval is computed from it
FOLDER = {"uid": f"{APP}-dashboards", "title": "API"}
SEL = 'job="api",env="$env"'
VAR_ENV = {"name": "env", "type": "custom", "query": "production,staging",
           "current": {"text": "production", "value": "production"}}


def target(expr, legend="", ref="A"):
    # "interval" is the query's min step. Grafana derives $__rate_interval from it, so this works
    # even on a shared datasource whose scrape interval setting is wrong and not yours to change.
    return {"refId": ref, "datasource": DS, "expr": expr, "legendFormat": legend or "__auto",
            "interval": SCRAPE_INTERVAL}


def ts(title, *targets, unit="short", desc="", w=12, h=8):
    return {"type": "timeseries", "title": title, "description": desc, "datasource": DS,
            "targets": list(targets), "_w": w, "_h": h,
            "fieldConfig": {"defaults": {"unit": unit}, "overrides": []}}


def row(title):
    """A full-width row header; it always starts a new line."""
    return {"type": "row", "title": title, "collapsed": False, "panels": [], "_w": 24, "_h": 1}


def tag_annotations(name, tags, match_any=False, color="rgba(255, 96, 96, 1)"):
    """Draws annotations that carry all of `tags` (any of them with match_any=True)."""
    return {"name": name, "datasource": GRAFANA_DS, "enable": True, "iconColor": color,
            "target": {"type": "tags", "tags": list(tags), "matchAny": match_any, "limit": 100}}


def layout(panels):
    """Flows panels left to right on Grafana's 24-unit grid, wrapping to a new line when full."""
    out, x, y, line = [], 0, 0, 0
    for pid, p in enumerate(panels, 1):
        w, h = p["_w"], p["_h"]
        if x + w > 24:
            x, y, line = 0, y + line, 0
        rest = {k: v for k, v in p.items() if not k.startswith("_")}
        out.append({**rest, "id": pid, "gridPos": {"x": x, "y": y, "w": w, "h": h}})
        x, line = x + w, max(line, h)
    return out


def dashboard(uid, title, panels, variables=(), annotations=()):
    # Grafana fills in neither schemaVersion nor annotations when saving through the API.
    return {"uid": uid, "title": title, "schemaVersion": SCHEMA_VERSION, "refresh": "1m",
            "time": {"from": "now-24h", "to": "now"}, "templating": {"list": list(variables)},
            "annotations": {"list": list(annotations)}, "panels": layout(panels)}


def api_overview():
    rps = f"sum by (route) (rate(http_requests_total{{{SEL}}}[$__rate_interval]))"
    return dashboard(f"{APP}-overview", "API overview", variables=[VAR_ENV],
                     annotations=[tag_annotations("Deploys", ["deploy", APP_TAG])],
                     panels=[row("How much traffic does each route get?"),
                             ts("Requests per route", target(rps, "{{route}}"), unit="reqps",
                                desc="Requests per second by route, all status codes.")])


def build():
    """Every dashboard this tool owns, by uid, with the folder it lives in."""
    dashboards = {d["uid"]: (FOLDER, d) for d in (api_overview(),)}
    bad = [u for u in dashboards if not u.startswith(f"{APP}-") or len(u) > 40]
    if bad:
        sys.exit(f"uids must start with '{APP}-' and be at most 40 characters: {bad}")
    return dashboards


def write_generated(dashboards, out_dir="dashboards"):
    """Writes stable, diffable JSON that is committed next to the generator."""
    os.makedirs(out_dir, exist_ok=True)
    for uid, (_, dash) in dashboards.items():
        with open(f"{out_dir}/{uid}.json", "w") as f:
            json.dump(dash, f, indent=2, sort_keys=True)
            f.write("\n")
```

## Sample: check queries

Grafana fills in its own `$__…` macros on the server, so only dashboard variables need defaults.
An unfilled dashboard variable is not a query error: it just matches nothing and reads as "no data".
That is why the checker reports it.

```python
BUILTINS = {"__interval", "__interval_ms", "__rate_interval", "__range", "__range_s", "__range_ms"}
VAR_RE = re.compile(r"\$\{(\w+)(?::\w+)?\}|\$(\w+)|\[\[(\w+)\]\]")


def var_defaults(dash):
    """Default value per variable. "All" is stored as the text $__all, which matches nothing:
    use the variable's allValue instead, or .* when it has none."""
    out = {}
    for v in dash.get("templating", {}).get("list", []):
        value = v.get("current", {}).get("value", "")
        values = value if isinstance(value, list) else [value]
        is_all = "$__all" in values
        out[v["name"]] = (v.get("allValue") or ".*") if is_all else "|".join(values)
    return out


def resolve(expr, defaults):
    """Fills dashboard variables with defaults. Returns the expression and unknown names."""
    unknown = []

    def sub(m):
        name = m.group(1) or m.group(2) or m.group(3)
        if name in defaults:
            return defaults[name]
        if name not in BUILTINS and not name.isdigit():  # $1 is a label_replace group
            unknown.append(name)
        return m.group(0)

    return VAR_RE.sub(sub, expr), unknown


def check_query(expr, defaults, interval=None):
    """Runs one instant query. Returns ("error", why), ("empty", None) or ("ok", None).
    `interval` is the target's own: without it, $__rate_interval falls back to the datasource
    setting and the check uses a different window than the panel does."""
    resolved, unknown = resolve(expr, defaults)
    if unknown:
        return "error", f"unknown variables: {', '.join(unknown)}"
    q = {"refId": "A", "datasource": DS, "expr": resolved, "instant": True, "range": False}
    if interval:
        q = {**q, "interval": interval}
    status, body = api("POST", "/api/ds/query", {"queries": [q], "from": "now-1h", "to": "now"})
    result = body.get("results", {}).get("A", {}) if isinstance(body, dict) else {}
    if result.get("error") or status != 200:
        # A missing datasource returns 404 with no per-query result: still an error.
        return "error", result.get("error") or f"HTTP {status}: {body}"
    # An empty result is a frame with no fields: {"data": {"values": []}}.
    has_data = any(any(f.get("data", {}).get("values") or []) for f in result.get("frames", []))
    return ("ok" if has_data else "empty"), None


def check_all(dashboards):
    """Returns (errors, empty) as lists of (uid, panel title, expr, detail)."""
    errors, empty = [], []
    for uid, (_, dash) in dashboards.items():
        defaults = var_defaults(dash)
        for panel in dash["panels"]:
            for t in panel.get("targets", []):
                kind, why = check_query(t["expr"], defaults, t.get("interval"))
                bucket = errors if kind == "error" else empty if kind == "empty" else None
                if bucket is not None:
                    bucket.append((uid, panel["title"], t["expr"], why))
    return errors, empty
```

Only the default value of each variable is tested. If a variable has an "All" option or several
values, test those too. An "All" or multi-value selection is a regex, so the query must use `=~`:
with `=` it matches nothing and shows up only as "empty". Without an `allValue`, Grafana sends
every option joined with `|`; the checker's `.*` is close enough to catch the wrong matcher.

## Sample: guard and push

```python
DATASOURCE = {"name": "Metrics", "uid": DS["uid"], "type": "prometheus", "access": "proxy",
              "url": os.environ.get("METRICS_URL", "http://prometheus:9090"),
              "jsonData": {"timeInterval": SCRAPE_INTERVAL}}
MANAGE_DATASOURCE = False  # True only when this tool owns the whole Grafana
STATE_FILE = "dashboards/versions.json"  # committed: the version this tool last wrote, per uid


def load_state():
    try:
        with open(STATE_FILE) as f:
            return json.load(f)
    except FileNotFoundError:
        return {}


def save_state(state):
    with open(STATE_FILE, "w") as f:
        json.dump(state, f, indent=2, sort_keys=True)
        f.write("\n")


def must(method, path, body):
    status, resp = api(method, path, body)
    if status != 200:
        sys.exit(f"{method} {path}: HTTP {status} {resp}")
    return resp


FORBIDDEN = object()  # folder marker: the dashboard exists but this token may not read it


def live_dashboard(uid):
    """Returns (dashboard, folder uid); (None, None) when it does not exist."""
    status, body = api("GET", f"/api/dashboards/uid/{uid}")
    if status == 404:
        return None, None
    if status == 403:
        return None, FORBIDDEN
    if status != 200:
        sys.exit(f"GET dashboard {uid}: HTTP {status} {body}")
    return body["dashboard"], body["meta"].get("folderUid", "")


def is_unchanged(dash, live):
    return live is not None and all(live.get(k) == v for k, v in dash.items())


def save_drift(uid, live):
    os.makedirs("drift", exist_ok=True)
    with open(f"drift/{uid}.json", "w") as f:
        json.dump(live, f, indent=2, sort_keys=True)


def plan_uploads(dashboards, state):
    """Applies the guard. Returns (folder, dashboard) pairs to upload, and the skipped uids."""
    todo, skipped = [], []
    for uid, (folder, dash) in dashboards.items():
        live, live_folder = live_dashboard(uid)
        if live_folder is FORBIDDEN:
            skipped.append(uid)
            print(f"SKIP {uid}: HTTP 403; another app's folder, or permissions not yet refreshed")
        elif live is not None and live_folder != folder["uid"]:
            skipped.append(uid)
            print(f"SKIP {uid}: exists in folder '{live_folder}', not ours; choose another uid")
        elif live is not None and live.get("version") != state.get(uid):
            save_drift(uid, live)
            skipped.append(uid)
            print(f"SKIP {uid}: edited outside the generator; live JSON in drift/{uid}.json")
        elif is_unchanged(dash, live):
            print(f"same {uid}")
        else:
            print(f"{'update' if live else 'create'} {uid}")
            todo.append((folder, dash))
    return todo, skipped


def upload(dash, folder_uid, last_version):
    """overwrite=False plus the version this tool last wrote: Grafana rejects the save if anyone
    changed the dashboard since, even between the guard and this call."""
    body = {"dashboard": {**dash, "id": None, "version": last_version}, "folderUid": folder_uid,
            "overwrite": False, "message": "as code"}
    return must("POST", "/api/dashboards/db", body)["version"]


def main(argv):
    confirm = "--confirm" in argv
    dashboards = build()
    write_generated(dashboards)
    if not exists(f"/api/datasources/uid/{DS['uid']}"):
        if not (confirm and MANAGE_DATASOURCE):
            fix = "a push would create it" if MANAGE_DATASOURCE else "ask the Grafana owner"
            print(f"datasource {DS['uid']} is missing ({fix}); queries not checked")
            return 1
        must("POST", "/api/datasources", DATASOURCE)
    errors, empty = check_all(dashboards)
    for uid, title, expr, why in errors:
        print(f"ERROR {uid} / {title}: {why}\n    {expr}")
    for uid, title, expr, _ in empty:
        print(f"empty {uid} / {title}: {expr}")
    if errors:
        return 1
    state = load_state()
    todo, skipped = plan_uploads(dashboards, state)
    if confirm:
        for folder, dash in todo:
            if not exists(f"/api/folders/{folder['uid']}"):
                must("POST", "/api/folders", folder)
            state = {**state, dash["uid"]: upload(dash, folder["uid"], state.get(dash["uid"]))}
            save_state(state)
    return 1 if skipped else 0  # a skipped dashboard is unfinished work, not success


if __name__ == "__main__":
    sys.exit(main(sys.argv[1:]))
```

## PromQL samples

| Need | Query |
|---|---|
| Rate line | `sum by (route) (rate(http_requests_total[$__rate_interval]))` |
| Total over the chosen range | `sum(increase(jobs_total[$__range]))` |
| Success share | `sum(increase(runs_total{result="ok"}[7d])) / sum(increase(runs_total[7d]))` |
| Median | `histogram_quantile(0.5, sum by (le) (rate(latency_seconds_bucket[$__rate_interval])))` |
| Share under a bound | `sum(increase(latency_seconds_bucket{le="8.0"}[1d])) / sum(increase(latency_seconds_bucket{le="+Inf"}[1d]))` |
| Band (lo, hi] from buckets | `sum(increase(score_bucket{le="97.5"}[7d])) - sum(increase(score_bucket{le="94.5"}[7d]))` |
| Same value reported by every host | `sum by (region) (max by (region, kind) (queue_capacity))` |
| Show 0 instead of a gap | `sum(increase(runs_total{result="ok"}[1d])) or sum(increase(runs_total[1d])) * 0` |
| Show 0 even when the metric is absent | `sum(increase(runs_total{result="ok"}[1d])) or vector(0)` (ungrouped sums only) |
| Add a constant label | `label_replace(expr, "band", "95-97", "", "")` |
| One side has many series | `a * on (region) group_right () b` (the right side is the "many" side) |

- Counters reset on restart, so always apply `increase()` or `rate()` first, then sum over hosts.
  Never `rate(sum(...))`.
- `increase()` extrapolates to the window edges, so totals are not exact integers. Round for display,
  never for comparisons.
- A value every host reports identically takes `max`; a `sum` multiplies it by the host count.
- Distinct counts each host keeps for itself (unique users, for example) overlap between hosts, so
  their sum is an upper bound, not the total. A ratio of two such sums is biased in an unknown
  direction: compute it per host and show the spread rather than one fleet number.
- **A `le` selector must match the stored string exactly.** Prometheus 3 rewrites `le` and
  `quantile` values to float form when it ingests them: an exporter's `le="8"` is stored as `le="8.0"`, and
  large bounds as `1e+06`. A wrong string is not an error, just "no data". Check with
  `count by (le) (metric_bucket)` first.
- With integer values, put bucket bounds between them (94.5, 97.5). Every band is then unambiguous
  despite `le` meaning "≤", float rounding cannot shift a value across a bound, and the stored `le`
  string is the same in every Prometheus version.
- `sort()` orders instant query results only, and only when it is the outermost call: a function
  wrapped around it may reorder. For tables, set the sort in the panel instead.
- Backends differ in details. For example, VictoriaMetrics hides the newest ~30 s from instant
  queries at "now" (`-search.latencyOffset`), so a just-pushed sample looks missing.
- VictoriaMetrics stores Influx line protocol (`/write`) as one series per field, named
  `<measurement>_<field>` with the tags as labels: `jobs_run,result=ok done=3i` becomes
  `jobs_run_done{result="ok"}`. Writing to `/write?db=<name>` adds a `db` label too.

## Panels

- One row per question, and a panel title that says what the panel answers.
- A description with the window, what is counted, and what not to conclude from it.
- The count next to the share, and shares hidden when data is thin: `busiest / (total >= 10)`. The
  comparison drops series under the threshold, so the division returns nothing for them instead of a
  noisy percentage.

## Judging a change

1. Before the change, write down the question, metric, window and threshold.
2. Record the baseline numbers in a document. Retention will eventually drop the raw data, and
   annotations live in Grafana's database, not in the repo.
3. Work out the value the new behaviour should produce, and compare against that.
4. Mark the moment with an annotation. Dashboards built with `tag_annotations()` draw the ones that
   carry both tags, so other apps' deploys stay off your dashboards:
   ```
   POST /api/annotations
   {"time": 1700000000000, "timeEnd": 1700000300000, "tags": ["deploy", "app:api"], "text": "Enable new cache, build 1.2.3"}
   ```
   Times are epoch milliseconds; `timeEnd` is optional and makes it a region. A token with only
   Edit on the app's folder must add `"dashboardUID": "api-overview"` (any of the app's
   dashboards); without it the annotation is organisation-wide and needs Editor.
5. Compare fixed windows of equal length, never rolling lines. Windows of whole weeks avoid
   weekday/weekend mix differences.
6. Check that the input population stayed comparable. Split by anything that confounds the result,
   and give per-segment verdicts only where the sample allows.
7. Write down the result and the next step.

## Gotchas

| Problem | Fix |
|---|---|
| A change vanished after a push | It was made outside the generator. Move it in (the guard now skips such dashboards instead) |
| A push skips a dashboard as "edited outside" | Diff `drift/<uid>.json` with the generated JSON, move the change into the generator, then set its live version in the state file |
| A panel is empty after a push | No data yet, a variable doesn't match, or a `le` string differs. Check that the series exists with the exact labels |
| A panel is empty only when a variable is set to "All" | The query uses `=` for that variable; "All" and multi-value selections need `=~` |
| The checker passes but every panel is empty | Grafana reports a misspelled variable as "no data", not an error. Use the unknown-variable check above |
| A fleet value is 2 or 3 times too high | A per-host copy of the same value was summed. Use `max` |
| Rate lines have gaps | Grafana's scrape interval is lower than the real one, so `$__rate_interval` is too short. Set `"interval"` on each target |
| Other apps' deploys appear on your dashboards | The annotation filters on `deploy` alone. Add the app tag and filter on both (`matchAny: false`) |
| A push skips a dashboard as "exists in folder …, not ours" | Another app uses that uid. Rename yours; never adopt it |
| `403` reading a dashboard or folder another app just created | Grafana caches each token's permissions; in 13.4 a new folder was readable after about 20 s. Retry. A 403 that persists means a folder closed to your token |
| Table rows are out of order | The sort is not the outermost call. Sort in the table panel instead |
| Saving fails with "Cannot save provisioned dashboard" | That uid is provisioned from files on the server. Choose one owner: files or this tool |
| `409 Dashboard already exists` on push | The version sent is not the live one: someone saved in between. Rerun the dry run |
| A printed dashboard link returns 404, with the subpath twice (`https://grafana.example.com/grafana/grafana/d/…`) | On a Grafana served under a subpath, the `url` in the save answer and in `meta.url` already starts with that subpath. Resolve it against the base URL (Python `urljoin(base, url)`, JavaScript `new URL(url, base)`), never `base + url` |
| `403` creating a datasource | The token's role is below Admin. On a shared Grafana, don't create it: ask the owner |
| `403` creating the app's folder | The token has less than Editor. Ask the Grafana owner to create the folder and grant Edit on it |
| `403` posting an annotation | Organisation-wide annotations need Editor. Add the `dashboardUID` of one of the app's dashboards |
| A container name won't resolve as the datasource URL | The default Docker bridge network has no DNS. Use a user-defined network or a routable address |
| `bad math expression` in zsh | `$VAR[1d]` reads as a subscript. Write `${VAR}[1d]` or use single quotes |

## Feedback

If you are an agent using this skill: when you finish, tell the user about anything in it that was
wrong, outdated, unclear or missing for the task you did. Include API responses that differed,
steps that failed, gotchas you hit that are not listed, and samples you had to change. Name the
section and suggest the fix, so the skill can be improved.

If the project you work in is opted in to AIPM, hand each point in as AIPM feedback when you meet
it, rather than saving it for the end: `feedback_add` (or `aipm feedback add` without the tools),
about `skill`, name `grafana-dashboards-as-code`, version this skill's `metadata.version`, and the
section as the component. Describe it without the project's names, addresses or data, so it makes
sense without that project. When you finish, name the codes you got (F1, F2, …) to the user. Do not
opt a project in to AIPM for this; without AIPM, tell the user as above.
