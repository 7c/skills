---
name: grafana-dashboards-as-code
description: Generate Grafana dashboards from code, test every query against Grafana before pushing, and upload by uid with a guard that refuses to overwrite edits made elsewhere. Use when adding or changing a metric, panel or dashboard on a Prometheus-compatible stack, when writing PromQL for panels, or when judging whether a change worked using annotations and fixed time windows.
---

# Grafana: dashboards as code

A small script generates the dashboard JSON, tests every query against Grafana and uploads by uid.
The generator is the source of truth for dashboards: any dashboard can be rebuilt from the repo.
Grafana still holds things that are not code (annotations, users, alert state, datasource secrets),
so back those up separately or accept losing them.

> **Language note.** The samples are Python (standard library only) because it is short to read.
> They are examples, not a required implementation: write the tool in the language the project
> already uses and keep the behaviour (order of checks, the guard, the token handling), not the syntax.

## Requirements

- Grafana, and a dedicated service account for the generator with a token.
  - **Editor** covers dashboards, folders and annotations.
  - **Admin** is needed only to create or change datasources.
  - Plugins cannot be installed with a service-account token: service accounts belong to one
    organisation and cannot be server admins. Install plugins through server configuration or the
    Grafana CLI instead.
- A **separate** service account for anything else that talks to Grafana (MCP server, ad-hoc
  scripts, humans' tools). Viewer if it only reads; Editor if it must write annotations. Separate
  accounts make the version history readable and let you revoke one without breaking the other.
- A Prometheus-compatible datasource with a fixed uid, so every panel can reference it. Set its
  scrape interval (`jsonData.timeInterval`) to the real one: `$__rate_interval` is computed from it,
  and a value smaller than the real interval gives gappy rate lines.
- Optional: the official `mcp-grafana` server for queries and annotations, pinned to a version.

## Rules

1. **Edit dashboards only in the generator.** A save from anywhere else (UI, MCP, API, even with the
   generator's own token) is caught by the version guard below: that dashboard is skipped and its
   live JSON saved so the change can be moved into the generator.
2. **A new or changed metric updates its panel in the same change.**
3. **Never print the token or put it on a command line, in a URL or in a log.** Read it inside the
   script from a secrets file (mode 600) or a secret store.
4. **Read-only queries run freely.** Anything that changes Grafana runs only with `--confirm`, after a
   dry run has listed what will change.
5. **Labels stay low-cardinality:** fixed enums, region or country codes, app version, OS. Never IPs,
   user, session or device ids, hostnames, URLs with ids in them, or free text. Rule of thumb: the
   series count of a metric is the product of its label value counts; keep it in the hundreds.
6. **A metrics outage must never affect the service.** Prefer being scraped (pull). If the service
   pushes, send off the request path, use short timeouts, a bounded buffer that drops the oldest
   data when full, no unbounded retries, and a counter of dropped samples.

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

1. **Datasource.** Create it if missing (queries cannot be tested without it). Leave an existing one
   alone unless explicitly told to change it. A dry run only reports that it is missing.
2. **Queries.** Run every query with variables at their defaults. Stop on any error or unknown
   variable.
3. **Folders.** Create missing ones.
4. **Guard.** For each dashboard, compare the live version with the version this tool last wrote
   (kept in a committed state file). If they differ, skip it and save the live JSON to `drift/`.
5. **Upload** changed dashboards with `overwrite: false` and the last written version, so Grafana
   itself rejects the save if someone changed the dashboard in between. Record the new version.

A dashboard that already exists but is not in the state file counts as edited elsewhere. Once the
generator reproduces it, adopt it by writing its live version into the state file.

## Sample: HTTP wrapper and token

```python
import json, os, re, sys, urllib.error, urllib.request

GRAFANA_URL = os.environ.get("GRAFANA_URL", "http://localhost:3000").rstrip("/")
TOKEN_FILE = os.path.expanduser(os.environ.get("GRAFANA_TOKEN_FILE", "~/.config/grafana/token"))
TIMEOUT_S = 15


def read_token(path):
    if os.stat(path).st_mode & 0o077:
        sys.exit(f"{path} is readable by others: chmod 600 it")
    with open(path) as f:
        return f.read().strip()


TOKEN = read_token(TOKEN_FILE)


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

For ad-hoc calls from a shell, pass the header on stdin so the token stays out of the process list:

```bash
curl -sS -K - "$GRAFANA_URL/api/health" <<<"header = \"Authorization: Bearer $(cat ~/.config/grafana/token)\""
```

## Sample: generate

```python
DS = {"type": "prometheus", "uid": "metrics"}
GRAFANA_DS = {"type": "grafana", "uid": "-- Grafana --"}  # built-in source, used for annotations
SCHEMA_VERSION = 42  # what Grafana 13 writes; copy the value from a dashboard your Grafana saved
FOLDER = {"uid": "observability", "title": "Observability"}
SEL = 'job="api",env="$env"'
VAR_ENV = {"name": "env", "type": "custom", "query": "production,staging",
           "current": {"text": "production", "value": "production"}}


def target(expr, legend="", ref="A"):
    return {"refId": ref, "datasource": DS, "expr": expr, "legendFormat": legend or "__auto"}


def ts(title, *targets, unit="short", desc="", w=12, h=8):
    return {"type": "timeseries", "title": title, "description": desc, "datasource": DS,
            "targets": list(targets), "_w": w, "_h": h,
            "fieldConfig": {"defaults": {"unit": unit}, "overrides": []}}


def row(title):
    """A full-width row header; it always starts a new line."""
    return {"type": "row", "title": title, "collapsed": False, "panels": [], "_w": 24, "_h": 1}


def tag_annotations(name, tags, color="rgba(255, 96, 96, 1)"):
    """Draws annotations that carry any of `tags`, e.g. the ones posted at each deploy."""
    return {"name": name, "datasource": GRAFANA_DS, "enable": True, "iconColor": color,
            "target": {"type": "tags", "tags": list(tags), "matchAny": True, "limit": 100}}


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
    return dashboard("api-overview", "API overview", variables=[VAR_ENV],
                     annotations=[tag_annotations("Deploys", ["deploy"])],
                     panels=[row("How much traffic does each route get?"),
                             ts("Requests per route", target(rps, "{{route}}"), unit="reqps",
                                desc="Requests per second by route, all status codes.")])


def build():
    """Every dashboard this tool owns, by uid, with the folder it lives in."""
    return {d["uid"]: (FOLDER, d) for d in (api_overview(),)}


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
    out = {}
    for v in dash.get("templating", {}).get("list", []):
        value = v.get("current", {}).get("value", "")
        out[v["name"]] = "|".join(value) if isinstance(value, list) else value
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


def check_query(expr, defaults):
    """Runs one instant query. Returns ("error", why), ("empty", None) or ("ok", None)."""
    resolved, unknown = resolve(expr, defaults)
    if unknown:
        return "error", f"unknown variables: {', '.join(unknown)}"
    q = {"refId": "A", "datasource": DS, "expr": resolved, "instant": True, "range": False}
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
                kind, why = check_query(t["expr"], defaults)
                bucket = errors if kind == "error" else empty if kind == "empty" else None
                if bucket is not None:
                    bucket.append((uid, panel["title"], t["expr"], why))
    return errors, empty
```

Only the default value of each variable is tested. If a variable has an "All" option or several
values, test those too, because an "All" value usually needs a regex matcher (`=~`).

## Sample: guard and push

```python
DATASOURCE = {"name": "Metrics", "uid": DS["uid"], "type": "prometheus", "access": "proxy",
              "url": os.environ.get("METRICS_URL", "http://prometheus:9090"),
              "jsonData": {"timeInterval": "15s"}}  # the real scrape interval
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


def live_dashboard(uid):
    status, body = api("GET", f"/api/dashboards/uid/{uid}")
    if status == 404:
        return None
    if status != 200:
        sys.exit(f"GET dashboard {uid}: HTTP {status} {body}")
    return body["dashboard"]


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
        live = live_dashboard(uid)
        if live is not None and live.get("version") != state.get(uid):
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
        if not confirm:
            print(f"datasource {DS['uid']} is missing: a push would create it; queries not checked")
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
4. Mark the moment with an annotation. Dashboards built with `tag_annotations()` draw it by tag:
   ```
   POST /api/annotations
   {"time": 1700000000000, "timeEnd": 1700000300000, "tags": ["deploy"], "text": "Enable new cache, build 1.2.3"}
   ```
   Times are epoch milliseconds; `timeEnd` is optional and makes it a region.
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
| The checker passes but every panel is empty | Grafana reports a misspelled variable as "no data", not an error. Use the unknown-variable check above |
| A fleet value is 2 or 3 times too high | A per-host copy of the same value was summed. Use `max` |
| Rate lines have gaps | The datasource scrape interval is lower than the real one, so `$__rate_interval` is too short |
| Table rows are out of order | The sort is not the outermost call. Sort in the table panel instead |
| Saving fails with "Cannot save provisioned dashboard" | That uid is provisioned from files on the server. Choose one owner: files or this tool |
| `409 Dashboard already exists` on push | The version sent is not the live one: someone saved in between. Rerun the dry run |
| `403` creating a datasource | The token's role is below Admin |
| A container name won't resolve as the datasource URL | The default Docker bridge network has no DNS. Use a user-defined network or a routable address |
| `bad math expression` in zsh | `$VAR[1d]` reads as a subscript. Write `${VAR}[1d]` or use single quotes |

## Feedback

If you are an agent using this skill: when you finish, tell the user about anything in it that was
wrong, outdated, unclear or missing for the task you did. Include API responses that differed,
steps that failed, gotchas you hit that are not listed, and samples you had to change. Name the
section and suggest the fix, so the skill can be improved.
