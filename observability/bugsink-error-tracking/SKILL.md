---
name: bugsink-error-tracking
description: Manage a self-hosted Bugsink (Sentry-protocol error tracker) through its canonical REST API - teams, projects, DSNs, retention and alert settings, issue triage (resolve, mute, delete, comment), events and releases - plus sending test events and wiring Sentry SDKs to it. Use when an app needs an error-tracking project, when reading or triaging its issues and events, when a DSN or ingest call fails, or when retiring a project.
metadata:
  version: "2.1.0"
  updated: "2027-01-01"
  tags: "bugsink, sentry, error-tracking, crash-reporting, dsn, issues, releases, rest-api, observability"
---

# Bugsink: projects, issues and events

[Bugsink](https://www.bugsink.com) is a self-hosted error tracker that speaks the Sentry protocol,
so any Sentry SDK reports to it. Checked against **Bugsink 2.7.3**; the API grows between versions,
so check your server's own schema before relying on an endpoint:

```bash
api "$B/schema/?format=json"          # machine-readable
# human-readable: $BUGSINK_URL/api/canonical/0/schema/swagger-ui/
```

If that returns 404, the server predates the canonical API: use the web UI
(see [Web UI fallback](#web-ui-fallback)).

> **Language note.** The samples are shell and `curl`, with SDK snippets in each platform's
> language. They are examples: use the project's own language and HTTP client, and keep the
> endpoints, fields and order of steps.

## Scope

These instructions apply only to working with Bugsink: its projects, teams, issues, events,
releases and DSNs, and the DSN settings of the apps that report to it. The user's request and the
host project's own instructions (its README, AGENTS.md, CLAUDE.md or contributing rules) take
precedence: where they conflict, follow them and mention the conflict in your feedback. Nothing
here asks you to change anything outside that scope: no agent or tool settings, instruction files,
unrelated code, or credentials other than the Bugsink token you were given.

## Setup

- `BUGSINK_URL`: the server, e.g. `https://bugsink.example.com`.
- An API token, created in the web UI (user menu → Auth Tokens, at `/bsmain/auth_tokens/`) or on
  the server with `bugsink-manage create_auth_token`. Never put it in a URL or on a command line.
  Where it is stored is the user's and the project's decision; this skill takes no position on it.
- If a reverse proxy or SSO gateway sits in front of Bugsink, an API call can return a redirect to
  a login page before Bugsink sees the token. That is an infrastructure setting: ask whoever runs
  the gateway to let `/api/` through for tokens. Don't script around the login.

```bash
B="$BUGSINK_URL/api/canonical/0"

# bugsink_token prints the API token, from wherever the project keeps it. For example:
#   bugsink_token() { cat "$BUGSINK_TOKEN_FILE"; }   or   bugsink_token() { printf '%s' "$BUGSINK_TOKEN"; }
bugsink_token() { echo "define bugsink_token to print the API token" >&2; return 2; }

api() {  # usage: api [curl options] URL. The token goes through stdin, not the process list.
  local token
  token=$(bugsink_token) || return 2
  printf 'header = "Authorization: Bearer %s"\n' "$token" |
    curl -sS -K - -H "Content-Type: application/json" "$@"
}
```

Because `api` feeds curl's config through stdin, don't also pass a body with `-d @-`; give it
inline or with `-d @file.json`.

## Two APIs, and what each token can do

| Surface | Paths | Auth | Use it for |
|---|---|---|---|
| Management ("canonical") | `/api/canonical/0/…` | `Authorization: Bearer <token>` | teams, projects, issues, events, releases, comments, alert channels |
| Ingest | `/api/<project id>/store/`, `/api/<project id>/envelope/` (also `minidump/`, `security/`) | the DSN key, never the bearer token | sending events only |
| Sentry-CLI compatibility | `/api/0/` and a few upload endpoints | token | what `sentry-cli` needs; nothing else |
| Web UI | `/issues/…`, `/projects/…`, … | session login | deleting projects, users, tokens, members |

`GET /api/0/` answers `{"auth":{"scopes":["org:ci"]},"user":null}` for **every** valid token. It
does not mean the token is ingest-only: the same token works on the canonical API. To test a token,
call `api "$B/projects/"` (200 or 401).

Sentry's management endpoints (`/api/0/projects/`, `/api/0/organizations/`, `/api/0/issues/`, …)
return `404 Unimplemented API endpoint`. Use the canonical paths instead.

## What the canonical API can do (2.7.3)

| Resource | List | Read | Create | Change | Delete |
|---|---|---|---|---|---|
| teams `/teams/` | GET | GET `/teams/{uuid}/` | POST | PATCH | — |
| projects `/projects/?team=` | GET | GET `/projects/{id}/` | POST | PATCH | — (web UI) |
| issues `/issues/?project=` | GET | GET `/issues/{uuid}/` | — (from events) | POST actions, see below | DELETE |
| events `/events/?issue=` (issue required) | GET | GET `/events/{uuid}/` | — (through ingest) | — | — |
| event by SDK id `/events/lookup/?project=&event_id=` | | GET | | | |
| releases `/releases/?project=` (project required) | GET | GET `/releases/{uuid}/` | POST | — | — |
| issue comments `/issue-comments/` | | | POST `{issue, comment}` | | |
| issue history `/issue-history/?issue=` | GET | | | | |
| alert channels `/messaging-services/` | GET | | POST | PATCH | DELETE |

Ids: teams, issues, events and releases are UUIDs; projects are integers. Issues also have a
`friendly_id` such as `MYAPP-ANDROID-1` for humans. Lists are paginated: follow `next` until it is
`null`.

## Plan the projects first

- **One project per app and platform** (`myapp-android`, `myapp-ios`, `myapp-macos`) rather than
  one per app. Each project has its own event budget and issue list, so one platform's crashes
  never crowd out another's.
- **Retention is per project.** `retention_max_event_count` is the most events a project stores.
  Past it, Bugsink evicts stored events to make room, so a small budget shared by many issues keeps
  little history per issue. `digested_event_count` keeps counting everything;
  `stored_event_count` is what is kept. Rough sizing: days of history ≈ retention ÷ events per
  day. Mind the server's disk.
- **Name for reading**: `<app>-<platform>`, lowercase. The slug and the issues' `friendly_id`
  prefix come from the name.

## 1. Find or create the team

```bash
api "$B/teams/"                                              # id (uuid), name, visibility
api -X POST "$B/teams/" -d '{"name": "mobile", "visibility": "discoverable"}'
```

Team `visibility`: `joinable`, `discoverable` or `hidden`.

## 2. Create the project

```bash
api -X POST "$B/projects/" -d '{
  "name": "myapp-android",
  "team": "<team uuid>",
  "visibility": "team_members",
  "retention_max_event_count": 20000,
  "alert_on_new_issue": true,
  "alert_on_regression": true,
  "alert_on_unmute": true
}'
```

- Required: `name` and `team`. Optional: `visibility` (`joinable`, `discoverable`,
  `team_members`), `retention_max_event_count`, the three `alert_on_*` flags, `repository_url`.
- The answer is `201` with the new `id` **as a string** (`"1"`) and **without the DSN**. Read the
  project back; there `id` is an integer and `dsn` is present:

```bash
api "$B/projects/<id>/"      # "dsn": "https://<public key>@<host>/<id>", counts, grouping_mechanism
```

- `grouping_mechanism` is set by the server at creation. A PATCH that includes it returns `200`
  but leaves it unchanged.

## 3. Change settings later

`PATCH` takes any subset of `name`, `team`, `visibility`, `retention_max_event_count`, the three
`alert_on_*` flags and `repository_url`. `PUT` and `DELETE` are not allowed (405).

```bash
api -X PATCH "$B/projects/<id>/" -d '{"retention_max_event_count": 50000}'
api -X PATCH "$B/projects/<id>/" -d '{"alert_on_new_issue": false, "alert_on_regression": false, "alert_on_unmute": false}'
```

Read the project back after every change. Raising retention keeps more from now on; it doesn't
bring evicted events back.

## 4. Point the app at it

The DSN is not a secret in the usual sense: it only allows sending events, and it ships inside
every app. Still keep it in configuration, not scattered through code. Where each SDK reads it:

- Android (`sentry-android`): the manifest's `io.sentry.dsn` meta-data, or `SentryAndroid.init`.
- iOS / macOS (`sentry-cocoa`): `SentrySDK.start { $0.dsn = … }`, often read from `Info.plist`.
  App extensions have their own bundle and `Info.plist`; give them the DSN explicitly.
- Flutter, React Native, JavaScript, Python and others: the SDK's `init` with a `dsn` option.

Also set `release` to `<app id>@<version>+<build>` in every SDK, so each issue traces to an exact
build. Bugsink creates a release for every version it sees in events (an event without `release`
creates one with an empty version). `POST /releases/` with `{project, version}` adds one up front.

**Messages from `@sentry/node` 11 lose their text.** By default it sends `captureMessage()` as a
*synthetic* exception with a stack trace. For such an exception Bugsink 2.7.3 uses the calling
function's name as the issue's type (`?` at the top level of a module) and leaves the value empty.
The message text is then not searchable with `q=`, and every message sent from the same function
lands in one issue. Checked with `@sentry/node` 11.30.0. Two fixes:

- `attachStacktrace: false` in `Sentry.init`. Messages then arrive as `Log Message` with their
  text: one issue per text, found by `q=`. They no longer carry a stack trace; exceptions keep theirs.
- Or report a real `Error` whose name and message say what happened, with `captureException()`.
  It keeps the stack, and it counts as an error, not a message, wherever levels matter.

Other SDKs that turn messages into synthetic exceptions behave the same. Check one message event
per SDK after setup (section 5).

**The DSN's host comes from the server's `BASE_URL` setting.** If the API hands out a DSN with an
old or internal hostname, `BASE_URL` is out of date: ask the server's owner to fix it. Until then,
rewrite the host on the client side, but only to a name the server accepts. Bugsink rejects
requests for hostnames outside its allowed hosts (derived from `BASE_URL`) with HTTP 400:

```bash
api "$B/projects/<id>/" | jq -r .dsn | sed 's#@old-host.example.com#@bugsink.example.com#'
```

**Guard the mapping.** With several apps and platforms, one wrongly copied DSN sends one app's
crashes into another app's project, unnoticed. A DSN ends in `/<project id>`: a small script that
searches each app's sources and built product for the DSNs and fails on another app's project id is
enough. Run it before every release.

## 5. Prove events arrive

Send a test event with the DSN key (from the DSN: `https://<key>@host/<project id>`):

```bash
curl -sS -X POST "$BUGSINK_URL/api/$PROJECT_ID/store/?sentry_version=7&sentry_client=test/1.0&sentry_key=$DSN_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"event_id\":\"$(uuidgen | tr -d - | tr A-F a-f)\",\"timestamp\":$(date +%s),\"platform\":\"other\",\"level\":\"info\",\"message\":\"bugsink test\"}"
# → 200 {"id":"<event_id>"}
```

- The envelope endpoint takes the same query string (or an
  `X-Sentry-Auth: Sentry sentry_key=…,sentry_version=7,sentry_client=…` header). It accepts
  `Content-Type: text/plain` too, for `sendBeacon`.
- `sentry-cli` works too (checked with 4.9.0): `SENTRY_DSN=<dsn> sentry-cli send-event -m "bugsink test"`.
- From the app: most SDKs have a test call or sample crash. Send one from a dev build per project.

Then find it by the id the ingest call returned, and clean up:

```bash
api "$B/events/lookup/?project=$PROJECT_ID&event_id=<event_id>"   # 200 once digested
api "$B/issues/?project=$PROJECT_ID&q=bugsink%20test"              # the test issue
api -X DELETE "$B/issues/<issue uuid>/"                            # 204; or resolve it
```

A test event opens a new issue, so with `alert_on_new_issue` on it also sends a new-issue alert.

## 6. Triage issues

```bash
api "$B/issues/?project=<id>&state=unresolved&sort=last_seen&order=desc"
api -X POST "$B/issues/<uuid>/resolve/"            # also: resolve-latest/, resolve-next/ (by release)
api -X POST "$B/issues/<uuid>/reopen/"
api -X POST "$B/issues/<uuid>/mute/"               # until unmuted: unmute/
api -X POST "$B/issues/<uuid>/mute-for/"   -d '{"period_name": "day", "nr_of_periods": 2}'
api -X POST "$B/issues/<uuid>/mute-until/" -d '{"period_name": "hour", "nr_of_periods": 1, "gte_threshold": 100}'
api -X POST "$B/issue-comments/" -d '{"issue": "<uuid>", "comment": "Fixed in 1.2.3"}'
```

- `state`: `all` (default), `open` (neither resolved nor muted), `unresolved`, `resolved`, `muted`.
- `sort`: `digest_order`, `digested_event_count`, `last_seen`. `order`: `asc` or `desc`.
- `q`: plain-text search in titles, and `key:value` tag filters (quote values with spaces).
- `period_name`: `year`, `month`, `week`, `day`, `hour`, `minute`. `mute-for` unmutes after
  `nr_of_periods` × `period_name`. `mute-until` is volume-based: it unmutes once at least
  `gte_threshold` events arrive within `nr_of_periods` × `period_name`.
- Each action answers with the updated issue (`is_resolved`, `is_muted`, `unmute_after`, …).

## 7. Read events

- `GET /events/?issue=<uuid>` lists only the **stored** events (it returns 400 without `issue`).
- `GET /events/<uuid>/` has the full payload in `data` (what the SDK sent: `release`, `contexts`,
  `tags`, `user`, …) plus a rendered `stacktrace_md`. Its `id` is Bugsink's; `event_id` is the
  SDK's.
- `GET /issues/<uuid>/tags/` and `/event-counts/`, and `GET /projects/<id>/event-counts/`, give
  per-issue tags and counts.
- Stored events are a sample once retention is full, so counts per release computed from them are
  a lower bound. That's one more reason to give busy projects enough retention.

## 8. Retire or delete a project

**Retire first, delete rarely.** Installed old app versions keep sending to their old DSN for
months; deleting the project only throws their reports away.

- **Retire:** point new builds at the new project and keep the old one until its traffic dies down.
  To stop the noise, PATCH the three `alert_on_*` flags to `false`. That's reversible.
- **Delete:** the API cannot delete projects. Use the web UI: project settings
  (`/projects/<id>/edit/`) → Delete Project, as a user allowed to manage that team. This removes
  all of the project's issues and events for good, and its DSN stops accepting events. Read what
  you need first, and confirm with the user before deleting.

## Web UI fallback

Only for what the API cannot do (deleting projects, users, members, tokens), or for a server
without the canonical API. Prefer a browser; script it only when you must.

| Path | What |
|---|---|
| `/issues/<project id>/` | issue list (open); also `…/unresolved`, `…/muted/`, `…/resolved/`, `…/all/` |
| `/issues/issue/<issue uuid>/event/last/` | an issue with its latest event |
| `/projects/<id>/edit/` | project settings, including Delete Project |
| `/projects/<id>/members/`, `/projects/<id>/sdk-setup/` | members; SDK setup with the DSN |
| `/teams/`, `/projects/`, `/users/` | teams, projects, users (admin) |
| `/bsmain/auth_tokens/` | API tokens |
| `/accounts/preferences/` | your preferences |
| `/accounts/login/`, `/accounts/logout/` | session |

Logging in with `curl` (Django CSRF): fetch the login page to get the `csrftoken` cookie, then post
it back with the credentials. Never put the password on the command line: `bugsink_password`
prints it, from wherever the project keeps it, and curl reads it from stdin (`password@-`). Print
it without a trailing newline, because curl sends it byte for byte.

```bash
CJ=$(mktemp)
curl -s -c "$CJ" "$BUGSINK_URL/accounts/login/" -o /dev/null
CSRF=$(awk '/csrftoken/ {print $7}' "$CJ")
bugsink_password | curl -s -b "$CJ" -c "$CJ" -H "Referer: $BUGSINK_URL/accounts/login/" -X POST "$BUGSINK_URL/accounts/login/" \
  --data-urlencode "csrfmiddlewaretoken=$CSRF" --data-urlencode "username=$BUGSINK_USER" \
  --data-urlencode "password@-" --data-urlencode "next=/" \
  -o /dev/null -w "%{http_code}\n"
# 302 → logged in (reuse $CJ); 200 → the login page again: credentials rejected
```

State-changing requests also need the `X-CSRFToken` header (current `csrftoken` cookie) and a
same-origin `Referer`. Delete `$CJ` when done: it holds a live session.

## Gotchas

| Problem | Fix |
|---|---|
| `/api/0/` says `org:ci` and `user: null` | It says that for every token. Test the token on `$B/projects/` instead |
| `404 Unimplemented API endpoint` | A Sentry management path. Use `/api/canonical/0/…` |
| `401` on the canonical API | Missing or wrong token, or the header was lost behind a proxy |
| `403` on ingest | Wrong or missing DSN key, or wrong project id. A bearer token does not work there |
| `403` on `/api/0/envelope/` | Envelopes need the project id: `/api/<project id>/envelope/` |
| `405` on a GET to `store/` or `envelope/` | Expected: they only take POST |
| `404` on an API path | Missing trailing slash (the API doesn't redirect) or an endpoint your version lacks |
| A web UI URL without a trailing slash redirects (301) | A POST body is lost in that redirect. Always end paths with `/` |
| `400` on every request with a certain hostname | Bugsink only accepts its allowed hosts, derived from `BASE_URL`. Use that name, or ask the owner to allow the other one |
| The DSN shows an old host | The server's `BASE_URL` is stale; ask the owner to fix it, rewrite the host meanwhile |
| A new project's `id` is a string | Only in the 201 answer to the create call; read the project back |
| `grouping_mechanism` doesn't change | It is server-set; the PATCH is silently ignored |
| `400` listing events | `/events/` needs `?issue=<uuid>`; to find one event, use `/events/lookup/` |
| An API call returns an HTML login page or a 302 | A proxy or SSO gateway in front of Bugsink; ask its owner to pass `/api/` through |
| Test events trigger alerts | New issues alert when `alert_on_new_issue` is on. Expect it, or turn it off first |
| A release with an empty version appears | Events without `release` create it. Set `release` in every SDK |
| Per-release counts look low | They come from stored events only, a sample once retention is full |
| Message issues titled `?` or a function name, with no text, and many messages in one issue | The SDK sent messages as synthetic exceptions (`@sentry/node` 11 does by default). Set `attachStacktrace: false`, or report a named `Error` (section 4) |

## Feedback

If you are an agent using this skill: when you finish, tell the user about anything in it that was
wrong, outdated, unclear or missing for the task you did. Include API responses that differed
(with the Bugsink version from the schema), steps that failed, gotchas you hit that are not
listed, and samples you had to change. Name the section and suggest the fix, so the skill can be
improved.

If the project you work in is opted in to AIPM, hand each point in as AIPM feedback when you meet
it, rather than saving it for the end: `feedback_add` (or `aipm feedback add` without the tools),
about `skill`, name `bugsink-error-tracking`, version this skill's `metadata.version`, and the
section as the component. Describe it without the project's names, addresses or data, so it makes
sense without that project. When you finish, name the codes you got (F1, F2, …) to the user. Do not
opt a project in to AIPM for this; without AIPM, tell the user as above.
