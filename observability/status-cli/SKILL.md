---
name: status-cli
description: Use the `status` monitoring CLI (a local daemon that batches health reports and ships them to a collector) to inspect the daemon, write or review scheduled health checks, submit ok/warn/fail reports, query recorded results and diagnose missing or misleading alerts. Covers the status report, info, pull, config, test, serve and systemctl commands. Checked against 0.3.1.
metadata:
  version: "1.1.0"
  updated: "2027-01-01"
  tags: "status-cli, monitoring, health-checks, alerting, daemon, unix-socket, cron, run-parts, systemd, bash, observability"
---

# Monitor services with `status`

`status` is a resident client daemon plus CLI. Checks hand it ok/warn/fail reports over a local
Unix socket. The daemon coalesces and batches them, then sends them as encrypted UDP to one or
more collectors. An API serves the recorded results back.

**Checked against 0.3.1** in a network-isolated container: every report field, limit and exit
code below, the dry daemon, the samples, the packet budget, socket permissions and the sequence
file were run. `status pull`, `status test` against a real collector, `status systemctl` and
visibility in the backend were not run; what is said about them comes from the CLI's own
reference. Builds other than 0.3.1 may differ: compare with `status ai help`.

> **Language note.** The samples are Bash. They are examples: write checks in the project's own
> language and keep the `status` invocations, the exit policy and the order of steps.

## Scope

These instructions apply only to using the `status` CLI and its daemon: health checks that report
through it, its configuration, and reading the results it recorded. The user's request and the
host project's own instructions (its README, AGENTS.md, CLAUDE.md or contributing rules) take
precedence: where they conflict, follow them and mention the conflict in your feedback. Nothing
here asks you to change anything outside that scope: no agent or tool settings, instruction files,
unrelated code, or credentials other than those you were given for this task.

**A report is a live write**: it can open or close an alert. When the request is for a script or
a review, test against the isolated daemon below and send nothing live. Install, schedule, restart
or send live reports only when the user asked for it.

## Start with the installed CLI

```bash
command -v status
status version
status --help
status ai help report --json
status info --json
```

`status ai help` dumps the full command and field reference (add `--json` for a machine-readable
one, or a command path such as `report` to scope it). If it is missing, use `status <command>
--help`. In fish, `status` is a builtin: call the binary by path (usually `/usr/local/bin/status`).

| Question | Command | What the answer means |
|---|---|---|
| Is the local daemon responding? | `status info` | The CLI reached the socket (default `/run/status.sock`). |
| Is the configuration valid? | `status config test` | The merged settings passed validation. Read the warnings too. |
| Where did a setting come from? | `status config show` | Merged values with the file each came from. **It prints an inline key in clear text**: read it privately, never paste it. |
| Can the collector answer a probe? | `status test --timeout-ms 2000 --json` | A ping/pong against the collector over the network. It does not exercise the local report queue. |
| What has the backend recorded? | `status pull --json` | Queries the API for the caller's own host (scoped by source IP, no token). |
| Is the managed unit running? | `status systemctl status` | Checks the `status-client` systemd unit. |

### Keep three outcomes separate

1. **Health** comes from the measurement. A timeout can justify `fail`.
2. **Submission** comes from the exit code of `status report`. Exit 0 means the local daemon
   accepted the report, even when the verdict was `fail`, and **even when the daemon drops it
   later** because it is too large (see [Packet budget](#packet-budget)).
3. **Visibility** comes from a later API read or the monitoring view. The daemon batches and
   coalesces reports before sending them, so a local acknowledgement cannot prove delivery.

## Construct a report

```text
status report <property> <ok|warn|fail> [reason] [json] [--service SERVICE] [--tag k=v]... [-q]
```

The property is the identity of a check: a new verdict for the same service and property records a
transition. Reuse the service and property names already in use, from the existing jobs or the
deployment configuration. If the service is ambiguous, resolve it before sending. Without
`--service`, the daemon's `client.service` applies, which defaults to the hostname.

| Field | Contract (0.3.1) | Practical rule |
|---|---|---|
| Property | Required, 1–128 characters from `A-Z a-z 0-9 . _ -` | Stable keys such as `disk.root` or `queue.age`. Keep measurements out of the key. |
| Verdict | Exactly `ok`, `warn` or `fail`, case-sensitive (`OK` is rejected) | Send recovery on the same service and property. |
| Reason | Up to 512 printable characters; tabs and newlines are rejected | One line: measurement, threshold, units. No credentials, no raw logs. |
| Detail | One valid JSON value, up to 1,024 bytes (arrays and strings are accepted too) | A small object with numeric values. Use an empty reason `""` when only detail is needed. |
| Service | Up to 253 characters, same character set as property | Pass `--service "$SERVICE"` in scheduled checks. **An empty `--service ""` is accepted with exit 0**, so check the variable yourself. |
| Tags | Repeat `--tag key=value`; keys use the property character set | **A tag without `=` is accepted silently.** The CLI's reference says tags are transmitted but not stored or indexed server-side: keep essential context in the reason or detail. |

Exit codes: 0 when the daemon accepted the report; 1 for a rejected field, a usage error or an
unreachable socket alike (the message says which). `-q` drops the `ok` printed on success and
keeps errors and the exit code.

### Packet budget

Each report must fit in one UDP packet: `daemon.max_packet` is 1,200 bytes by default (1,400 at
most), and the hostname, timestamp and identifiers travel in it too. The field limits above are
checked by the CLI, but the packet is only built at flush, so a report within every field limit
can still be too large. Measured on 0.3.1:

- With a 12-character hostname, 1,000 bytes of property, service, reason, detail and tags
  together were sent, and 1,010 were not. A detail of 1,024 bytes never fits, even with a
  one-character property and service and no reason.
- With a 60-character hostname, 940 bytes were already too many.
- A report that is too large **still exits 0 and prints `ok`**. At flush the daemon drops it,
  increments `counters.errors` (not `dropped`), logs `split batch` and sets `counters.last_error`
  to `wire: report "<property>" too large for max_packet 1200`.

Keep the reason plus the detail to a few hundred bytes, and run the largest real report through
the isolated daemon before deploying (drops show there under `--dry` too).

### Report examples

Each line is an independent **live write**: send only the one the current measurement justifies.
To practise, use the isolated daemon below.

```bash
: "${SERVICE:?Set the intended service first}"

status report readiness ok --service "$SERVICE" -q
status report disk.root warn "86% used, warning at 85%" '{"used_pct":86,"warn_pct":85}' --service "$SERVICE" -q
status report queue.age fail "oldest item 920s, limit 600s" '{"age_s":920,"limit_s":600}' --service "$SERVICE" -q
status report queue.age ok "oldest item 8s" '{"age_s":8,"limit_s":600}' --service "$SERVICE" -q
status report latency ok "" '{"p95_ms":42}' --service "$SERVICE" -q
status report sync ok "up to date" --tag source=timer --tag scope=local --service "$SERVICE" -q
```

For dynamic values, build the detail with a JSON encoder and keep arbitrary text out of the reason.
This sample uses `jq` and validates the count before inserting it as a number. Do not name a jq
variable `$label`: `label` is a keyword, and jq 1.6 (still the Debian 12 and Ubuntu 22.04
package) fails with a syntax error and exit 3.

```bash
(
  set -eu
  : "${SERVICE:?}" "${COUNT:?}" "${LABEL:?}"
  [[ "$COUNT" =~ ^(0|[1-9][0-9]{0,8})$ ]] || exit 2
  detail=$(jq -cn --arg name "$LABEL" --argjson count "$COUNT" '{"label":$name,"count":$count}')
  (( $(printf %s "$detail" | wc -c) <= 512 )) || exit 2   # leave room in the packet budget
  status report inventory ok "counted $COUNT items" "$detail" --service "$SERVICE" -q
)
```

## Test without updating live alerts

Run this self-contained Bash block in a disposable environment with the CLI installed. It creates
its own configuration, sequence file and socket. The daemon runs with `--dry`, which builds
packets but sends no UDP (it logs `dry: suppressed send`). Every client call selects the temporary
socket and configuration explicitly. The generated configuration uses a built-in development key
and is fit only for this test.

```bash
(
  set -eu
  lab=$(mktemp -d)
  pid=
  cleanup() {
    if [[ -n "$pid" ]]; then
      kill "$pid" 2>/dev/null || true
      wait "$pid" 2>/dev/null || true
    fi
    rm -rf -- "$lab"
  }
  trap cleanup EXIT
  mkdir "$lab/parts"
  opts=(--config "$lab/base.ini" --config-dir "$lab/parts")
  status config new "$lab/base.ini"
  status config set daemon.seq_file "$lab/seq" "$lab/base.ini" --yes
  status config test "${opts[@]}"
  status serve --dry --socket "$lab/test.sock" "${opts[@]}" >"$lab/daemon.log" 2>&1 &
  pid=$!
  for _ in {1..50}; do
    [[ -S "$lab/test.sock" ]] && break
    sleep 0.1
  done
  [[ -S "$lab/test.sock" ]] || { cat "$lab/daemon.log" >&2; exit 1; }
  status report readiness fail "simulated timeout" '{"timeout_s":3}' \
    --service sample --socket "$lab/test.sock" "${opts[@]}" -q
  sleep 0.5   # one flush (daemon.flush_ms is 200 by default)
  status info --json --socket "$lab/test.sock" "${opts[@]}"
)
```

Expect `"dry": true` and a positive `counters.accepted`; `sent` stays 0 under `--dry`. The
daemon also reports its own health (service `status-client`, `client.self_report`), so do not
assert exact counter values. The simulated failure should exit 0. A rising `counters.errors`
with a `last_error` means a report was dropped.

## Build a scheduled check

Choose the cheapest signal that answers the question. Prefer a bounded readiness request with a
meaningful response over a process lookup. For batch jobs, inspect the last successful result. For
several properties from one source, read one snapshot and judge each property separately. Read
fresh measurements on every run; cache expensive discovery only when you can detect that it
changed.

The daemon's socket is owned by root with mode 0660 (`daemon.socket_mode`), and the packaged unit
runs the daemon as root, so a check running as another user gets `connect: permission denied`.
Run the check as root, or have the owner decide on socket access.

### Complete Bash example

Save this block as `check.sh`. It probes the root filesystem and an HTTP endpoint that must answer
exactly 200. By default it only previews both verdicts (the probes still run); only `--send`
submits reports. The thresholds and the exit policy are examples.

```bash
#!/usr/bin/env bash
set -uo pipefail
PATH=/usr/local/bin:/usr/bin:/bin
export PATH
if [[ -z "${SERVICE:-}" || -z "${HEALTH_URL:-}" ]]; then
  printf 'Set SERVICE and HEALTH_URL\n' >&2
  exit 2
fi
mode=${1:---preview}
[[ $# -le 1 && ( "$mode" == --preview || "$mode" == --send ) ]] || exit 2
rc=0

emit() {
  local prop=$1 verdict=$2 reason=$3 detail=$4
  printf '[%s] %s %s %s\n' "$prop" "$verdict" "$reason" "$detail"
  if [[ "$verdict" == fail && $rc == 0 ]]; then rc=1; fi
  if [[ "$mode" == --send ]]; then
    if ! status report "$prop" "$verdict" "$reason" "$detail" --service "$SERVICE" -q; then
      printf 'Submission failed for %s\n' "$prop" >&2
      rc=2
    fi
  fi
}

if used=$(LC_ALL=C df -Pk / | awk 'NR == 2 {print $5}') &&
   [[ "$used" =~ ^(0|[1-9][0-9]?|100)%$ ]]; then
  used=${used%\%}
  verdict=ok
  if (( used >= 95 )); then verdict=fail
  elif (( used >= 85 )); then verdict=warn
  fi
  emit disk.root "$verdict" "$used% used" "{\"used_pct\":$used,\"warn_pct\":85,\"fail_pct\":95}"
else
  emit disk.root fail "cannot read filesystem usage" '{}'
fi

if code=$(curl -sS --connect-timeout 2 --max-time 5 -o /dev/null \
             -w '%{http_code}' -- "$HEALTH_URL"); then
  if [[ "$code" == 200 ]]; then
    emit readiness ok "HTTP 200" '{"code":200}'
  elif [[ "$code" =~ ^[1-5][0-9]{2}$ ]]; then
    emit readiness fail "expected HTTP 200, got $code" "{\"code\":$code}"
  else
    emit readiness fail "no valid HTTP response code" '{}'
  fi
else
  err=$?
  emit readiness fail "request failed, curl exit $err" "{\"curl_exit\":$err}"
fi
exit "$rc"
```

Export `SERVICE` and `HEALTH_URL` for the intended target. Run `bash -n check.sh` and
`bash check.sh --preview`, and read both lines before anyone authorizes `bash check.sh --send`.
A scheduled run needs the same variables and the explicit `--send`.

- **Exit policy**: 0 when healthy or only warning, 1 when a measurement failed, 2 for a submission
  error, an invalid mode or missing settings. A submission error takes priority, and the second
  check still runs when the first fails. Do not let a missing setting exit 1: a scheduler would
  read it as a failed measurement.
- **Avoid `probe && report ok || report fail`**, even though the CLI's own help shows it: a
  rejected `ok` report would send a false `fail`. Branch on the probe first, then handle the
  submission separately.
- **Check the response contract**: some endpoints answer 200 for errors. If a body marker or JSON
  field is required, check it in the same response. Keep TLS verification on. Redirects are not
  followed here (a 302 is a failure), on purpose.
- **Avoid numeric shortcuts**: empty output, a failed command and zero are different observations.
  Validate before arithmetic. Check whether a timestamp is in seconds or milliseconds, and treat a
  timestamp in the future as invalid.

### Add a file freshness check

Insert this block before `exit "$rc"`. Set `RESULT_FILE` to a file that is updated only after a
successful run. `stat -c %Y` is GNU (Linux); BSD and macOS use `stat -f %m`. Exactly one hour old
passes; a missing, unreadable or future-dated file fails.

```bash
if [[ -f "${RESULT_FILE:-}" ]] && last=$(stat -c %Y -- "$RESULT_FILE") &&
   now=$(date +%s) && [[ "$last" =~ ^[1-9][0-9]{0,10}$ ]] && (( last <= now )); then
  age=$((now - last))
  verdict=ok
  if (( age > 3600 )); then verdict=fail; fi
  emit result.age "$verdict" "age ${age}s, limit 3600s" "{\"age_s\":$age,\"limit_s\":3600}"
else
  emit result.age fail "missing or invalid result timestamp" '{}'
fi
```

A file rewritten on every attempt measures activity, not success. If the result records its own
last-success time, prefer that field.

## Verify delivery and diagnose gaps

```bash
status info --json
status pull "${SERVICE:?}" --json
```

Compare daemon snapshots across a flush interval. With `jq`, keep only the useful fields:

```bash
status info --json | jq '{dry,service:.config.service,queue_depth,oldest_pending_ms,counters}'
```

| Symptom | Next check |
|---|---|
| The CLI printed `ok` after sending `fail` | That acknowledges the submission. Look at the stored verdict for the property. |
| Exit 0, but the report never shows up | `counters.errors` and `counters.last_error`: a report over the [packet budget](#packet-budget) is dropped at flush. |
| Socket missing or `permission denied` | Run `status info` and `status report` as the job's user; both take `--socket`. The default is `/run/status.sock`, root-owned, mode 0660. Check the unit and the socket owner. |
| `accepted` rises but `sent` stays flat | `dry`, flush timing, `queue_depth`, `oldest_pending_ms`, and changes in `dropped` or `errors`. The daemon's own health reports move counters too. |
| Several rapid updates appear as one | `coalesced`. Space transition tests across flushes and confirm each through the API. |
| The latest report is under another service | Compare the explicit `--service` with the daemon default (the hostname unless `client.service` is set). Look for another writer of the same property on the same host and service. |
| The daemon sends but the API looks empty | API URL, service filter and host scope. Own-host reads use the source IP the collector saw; shared egress (NAT) makes that scope ambiguous. |
| Only scheduled runs fail | Reproduce with the scheduler's user, working directory, environment and `PATH`. Check permissions, interpreter and timeout. |

For authorized cross-host history, use the configured API credential. `--host` and `--all` both
need a token, and `--since` works only with one of them. Prefer a single host when it answers the
question. Pass the token through the configuration (`[api].token`) rather than `--token`, which
shows in the process list and shell history.

```bash
status pull "${SERVICE:?}" --host "${TARGET_HOST:?}" --since 24h --json
```

## Configuration and installation gotchas

- Precedence: built-in defaults < `/etc/status/config.ini` < `/etc/status/configs/*.ini` < CLI
  flags. `status config new --console` prints the default configuration without writing anything;
  `status config new` and `status config set` change files. Confirm runtime settings after an
  authorized change.
- `status config test` reports a missing `daemon.seq_file` directory (default `/var/lib/status`)
  as an error. The daemon creates the directory itself when it can (as root, or through the
  packaged unit's `StateDirectory=status`). When it cannot, it refuses to start with
  `counter: mkdir …`. The sequence number is part of the encryption nonce and is persisted in
  reserved blocks, so it keeps rising across restarts: keep the existing file and never reset it.
- With no `client.key` or `client.key_file`, validation passes with a warning and an insecure
  built-in development key is used. An explicitly empty key is an error. Use the approved key file
  and matching `client.keyid` before going live, and prefer `--key-file` to `--key`, which shows
  in the process list.
- The Debian package (0.3.1) installs the binary at `/usr/local/bin/status` and the unit
  `status-client.service`, but neither enables nor starts it. `status systemctl install` enables
  and starts the unit by default; use `--no-enable` and `--no-start` when staging. The unit runs
  as root with `ProtectSystem=full`, so `/usr` and `/etc` are read-only to the daemon: keep the
  sequence file under `/var/lib/status`. Check the installed unit before restarting anything.
- `status serve --test` is an active preflight: it validates, binds the socket and pings every
  collector, and exits 1 if one is unreachable.
- Check existing schedules before adding one. Debian's `run-parts` skips file names with a dot
  (`check.sh` is skipped, `check` and `status_check` run). `run-parts --test "$JOB_DIR"` lists
  what would run without running it. A directory of jobs schedules nothing by itself: something
  (cron, a timer) must call `run-parts` on it.
- If a configuration manager owns the job, change its source when deployment is requested. A manual
  edit on one host may be overwritten. Keep preview and deployment separate.

## Handoff checklist

Record the service, properties, thresholds with units, schedule and source of truth. State which
tests ran, whether they sent live reports, whether the backend confirmed them and where the change
was installed. Mention branches that were not tested. Keep private identifiers and credentials out
of reusable examples.

## Feedback

If you are an agent using this skill: when you finish, tell the user about anything in it that was
wrong, outdated, unclear or missing for the task you did. Include behaviour that differed (with
the output of `status version`), limits or exit codes that changed, steps that failed, gotchas you
hit that are not listed, and samples you had to change. Name the section and suggest the fix, so
the skill can be improved.

If the project you work in is opted in to AIPM, hand each point in as AIPM feedback when you meet
it, rather than saving it for the end: `feedback_add` (or `aipm feedback add` without the tools),
about `skill`, name `status-cli`, version this skill's `metadata.version`, and the section as the
component. Describe it without the project's names, addresses or data, so it makes sense without
that project. When you finish, name the codes you got (F1, F2, …) to the user. Do not opt a project
in to AIPM for this; without AIPM, tell the user as above.
