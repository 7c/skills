---
name: app-store-connect-api
description: Ship iOS and macOS apps through the App Store Connect API after the binary is built - sign API tokens (ES256 JWT), upload with xcodebuild and an API key, wait for processing, create the store version, attach the build, answer export compliance, set What's New, submit for review, release, and manage TestFlight testers - with the owner approving every decision. Use when preparing, submitting or releasing an App Store version, checking review or build status, or managing TestFlight testers and devices.
metadata:
  version: "2.1.0"
  updated: "2027-01-01"
  tags: "app-store-connect, apple, ios, macos, testflight, app-review, release, jwt, xcodebuild"
---

# App Store Connect via API

Everything after "the binary is built" can be done over HTTPS: creating the store version,
attaching the build, What's New, submitting for review, releasing, and TestFlight. You need HTTPS,
JSON and an ES256 signature; `openssl` is enough.

Checked against the **App Store Connect API OpenAPI specification 4.6.1** (endpoints, request
bodies, filters, enums), **Xcode 26.0.1** (`xcodebuild -help`) and Apple's documentation as of
December 2026 (token rules, roles). Statements marked *not documented* come from practice: treat
them as likely, not guaranteed. Download the current spec (Apple publishes it as
`app-store-connect-openapi-specification.zip` on developer.apple.com) when an endpoint misbehaves.

> **Language note.** The samples are shell (`curl`, `openssl`, `jq`, `xcodebuild`). They are
> examples: any language with HTTPS, JSON and ES256 works. Use the project's own language and
> keep the endpoints, bodies, order of steps and the approval rules.

## Scope

These instructions apply only to the App Store Connect records of the apps listed in the
configuration's `apps` allow-list: their store versions, builds, review submissions, releases,
TestFlight testers and devices. Never read from or write to any other app, even when the API key
can reach it. The user's request and the host project's own instructions (its README, AGENTS.md,
CLAUDE.md or contributing rules) take precedence: where they conflict, follow them and mention the
conflict in your feedback. Nothing here asks you to change anything outside that scope: no agent or
tool settings, instruction files, unrelated code, or credentials other than the API key you were
given.

## Minimum permissions

API key roles are the same as user roles. **A team key reaches every app of the account whatever
its role**, so the config's allow-list is the only per-app guard. From Apple's role table:

| Task | Minimum role |
|---|---|
| Create store versions, attach builds, What's New, export compliance answers | App Manager |
| Submit for review, release | App Manager |
| TestFlight groups and testers | App Manager |
| Upload a build signed with a certificate already on the machine | App Manager or Developer, with access to Certificates, Identifiers & Profiles |
| Archive/export with cloud-managed signing (`-allowProvisioningUpdates`, no certificate on the machine) | **Admin** (cloud-managed distribution certificates are Account Holder or Admin only) |
| Invite or remove team users (needed before adding internal testers) | **Admin** |
| Generate API keys | Account Holder or Admin (in the web UI) |

A key with more rights works the same; ask for no more than the task needs. Individual keys (tied
to one user) see only that user's apps, but cannot use the provisioning endpoints (devices,
certificates, profiles), so they don't suit uploads with cloud signing.

## One-time setup (account holder or an Admin)

1. App Store Connect → Users and Access → Integrations → App Store Connect API → **Team Keys** →
   Generate, with the role from the table above.
2. Note the **Issuer ID** and the **Key ID**, and download the `.p8`. Apple offers the download
   **only once** and keeps no copy.
3. Create the app records in the web UI. The API cannot create apps (`/v1/apps` has no POST).

Where the `.p8` is kept is the user's and the project's decision; this skill takes no position
on it. Revoke the key in App Store Connect at once if it may have leaked.

## Config: one small file per Apple account

```json
{
  "issuer_id": "00000000-0000-0000-0000-000000000000",
  "key_id": "ABC123DEFG",
  "key_file": "/path/to/AuthKey_ABC123DEFG.p8",
  "team_id": "AB12CD34EF",
  "apps": {
    "ios":   { "bundle_id": "com.example.app",     "platform": "IOS" },
    "macos": { "bundle_id": "com.example.app.mac", "platform": "MAC_OS", "encryption": false }
  }
}
```

- **Required:** the three key fields, plus `bundle_id` and `platform` (`IOS`, `MAC_OS`, `TV_OS`,
  `VISION_OS`) for each app. Look the app's id up yourself: `GET /v1/apps?filter[bundleId]=…`.
- **Optional:**
  - `team_id`: compared with the Xcode project's `DEVELOPMENT_TEAM` before an upload.
  - `encryption`: the export-compliance answer (`usesNonExemptEncryption`).
  - `release`: `AFTER_APPROVAL` (default here), `MANUAL` or `SCHEDULED`.
  - `demo_login`: the App Review sign-in the version must carry. It is a credential, like the
    key: never print or log it.
  - `age_rating`: answers keyed by the API's attribute names (`ageRatingDeclarations`).
- **`apps` is an allow-list.** Never touch an app that isn't listed.

## Auth: sign a token

A JWT signed with ES256, sent as `Authorization: Bearer <jwt>` to
`https://api.appstoreconnect.apple.com`:

- Header: `alg` = `ES256`, `kid` = Key ID, `typ` = `JWT`.
- Payload: `iss` = Issuer ID, `iat` = now, `exp` = at most 20 minutes after `iat` (Apple checks
  `exp − iat`), `aud` = `appstoreconnect-v1`. Optional `scope`: a list such as
  `["GET /v1/apps?filter[platform]=IOS"]` that limits what the token may do.
- Individual keys use `"sub": "user"` instead of `iss`.
- Reuse one token for many requests until it expires; no need to sign per call.

`openssl` writes ECDSA signatures in DER; a JWT needs the raw `r‖s` (2 × 32 bytes). Skipping the
conversion gives a 70–72 byte signature and a 401. This signer was verified on 500 tokens with
OpenSSL 4.1 and macOS LibreSSL 3.3.6 (all 64-byte signatures, all valid). Save it as an
executable `asc_jwt.sh` on your `PATH`; the request helper below calls it by that name:

```bash
#!/usr/bin/env bash
# Prints an App Store Connect API token valid for 19 minutes.
# Needs ASC_KEY_ID, ASC_ISSUER_ID, ASC_KEY_FILE (the .p8). Tools: openssl, xxd.
set -euo pipefail
: "${ASC_KEY_ID:?}" "${ASC_ISSUER_ID:?}" "${ASC_KEY_FILE:?}"

b64url() { openssl base64 -A | tr '+/' '-_' | tr -d '='; }

der_to_raw() {  # DER ECDSA signature on stdin -> 64 raw bytes (r||s) on stdout
  openssl asn1parse -inform DER | awk -F: '/INTEGER/ {
    h = $NF; sub(/^00/, "", h)                  # DER adds 00 when the top bit is set
    while (length(h) < 64) h = "0" h            # and drops leading zero bytes
    printf "%s", h }' | xxd -r -p
}

now=$(date +%s)
header=$(printf '{"alg":"ES256","kid":"%s","typ":"JWT"}' "$ASC_KEY_ID" | b64url)
payload=$(printf '{"iss":"%s","iat":%d,"exp":%d,"aud":"appstoreconnect-v1"}' \
  "$ASC_ISSUER_ID" "$now" $((now + 19 * 60)) | b64url)
sig=$(printf '%s.%s' "$header" "$payload" |
  openssl dgst -sha256 -sign "$ASC_KEY_FILE" -binary | der_to_raw | b64url)
printf '%s.%s.%s\n' "$header" "$payload" "$sig"
```

A request helper that keeps the token and request bodies (which may hold the demo password) off
the process list:

```bash
asc() {  # usage: asc METHOD PATH [JSON body]   e.g. asc GET '/v1/apps?filter[bundleId]=com.example.app'
  local method=$1 endpoint=$2 body=${3:-} tmp=""  # not "path": zsh ties $path to $PATH
  local args=(-sS -g -K - -X "$method" -H "Content-Type: application/json")
  if [ -n "$body" ]; then
    tmp=$(mktemp); printf '%s' "$body" > "$tmp"; args+=(--data-binary "@$tmp")
  fi
  printf 'header = "Authorization: Bearer %s"\n' "$(asc_jwt.sh)" |
    curl "${args[@]}" "https://api.appstoreconnect.apple.com$endpoint"
  local rc=$?; [ -n "$tmp" ] && rm -f "$tmp"; return $rc
}
```

`-g` stops curl from treating the `[` `]` in `filter[…]` as globbing.

## Release flow

| Step | Call | Who decides |
|---|---|---|
| 1. Agree the version string and build number | — | **owner** |
| 2. Create or reuse the store version, set `releaseType` | `POST /v1/appStoreVersions` / `PATCH /v1/appStoreVersions/{id}` | |
| 3. Archive and upload | `xcodebuild` with the API key ([Upload](#upload)) | |
| 4. Wait until the build is `VALID` (usually 5–30 min) | `GET /v1/builds?filter[app]=…&filter[version]=…&filter[preReleaseVersion.version]=…` | |
| 5. Attach the build, answer export compliance | `PATCH /v1/appStoreVersions/{id}/relationships/build`, `PATCH /v1/builds/{id}` | config |
| 6. What's New, for each locale | `PATCH /v1/appStoreVersionLocalizations/{id}` | **owner** approves the exact text |
| 7. Test the build from TestFlight | — | **owner** |
| 8. Submit | `POST /v1/reviewSubmissions` → `POST /v1/reviewSubmissionItems` → `PATCH /v1/reviewSubmissions/{id}` | **owner** says go |
| 9. Release | automatic with `AFTER_APPROVAL`; with `MANUAL`, `POST /v1/appStoreVersionReleaseRequests` | **owner**, for `MANUAL` |

### 1–2. The store version

```bash
APP_ID=$(asc GET "/v1/apps?filter[bundleId]=com.example.app" | jq -r '.data[0].id')
asc GET "/v1/apps/$APP_ID" | jq -r '.data.attributes.bundleId'      # must equal the config's bundle_id
asc GET "/v1/apps/$APP_ID/appStoreVersions?filter[platform]=IOS" |
  jq -r '.data[] | [.id, .attributes.versionString, .attributes.appVersionState] | @tsv'

asc POST /v1/appStoreVersions '{"data": {"type": "appStoreVersions",
  "attributes": {"platform": "IOS", "versionString": "1.4.0", "releaseType": "AFTER_APPROVAL"},
  "relationships": {"app": {"data": {"type": "apps", "id": "'"$APP_ID"'"}}}}}'
```

- Only one version per platform can be in progress (`PREPARE_FOR_SUBMISSION`, or a rejected one
  being fixed); *not documented* in the API reference, but creating a second one fails. If one
  exists, reuse it after the owner confirms its version string; PATCH `versionString` to change it.
- `appVersionState` is the current field; `appStoreState` is deprecated.
- `releaseType`: `MANUAL`, `AFTER_APPROVAL` or `SCHEDULED` (with `earliestReleaseDate`). Set it
  explicitly on every version instead of relying on what the previous version had.

### 4–5. Wait for the build, attach it, answer export compliance

```bash
asc GET "/v1/builds?filter[app]=$APP_ID&filter[version]=42&filter[preReleaseVersion.version]=1.4.0&filter[preReleaseVersion.platform]=IOS" |
  jq -r '.data[] | [.id, .attributes.processingState, .attributes.usesNonExemptEncryption] | @tsv'

asc PATCH "/v1/appStoreVersions/$VERSION_ID/relationships/build" \
  '{"data": {"type": "builds", "id": "'"$BUILD_ID"'"}}'
asc PATCH "/v1/builds/$BUILD_ID" \
  '{"data": {"type": "builds", "id": "'"$BUILD_ID"'", "attributes": {"usesNonExemptEncryption": false}}}'
```

- `filter[version]` is the build number (`CFBundleVersion`); `filter[preReleaseVersion.version]`
  is the version string (`CFBundleShortVersionString`).
- `processingState`: `PROCESSING`, `VALID`, `INVALID`, `FAILED`. Poll every minute or two; attach
  only a `VALID` build.
- Export compliance: if `usesNonExemptEncryption` is already set (for example from
  `ITSAppUsesNonExemptEncryption` in `Info.plist`) and differs from the config, stop and ask. If
  it is `null`, set the config's answer. Never guess it.

### 6. What's New

```bash
asc GET "/v1/appStoreVersions/$VERSION_ID/appStoreVersionLocalizations" |
  jq -r '.data[] | [.id, .attributes.locale, .attributes.whatsNew] | @tsv'
asc PATCH "/v1/appStoreVersionLocalizations/$LOC_ID" \
  '{"data": {"type": "appStoreVersionLocalizations", "id": "'"$LOC_ID"'", "attributes": {"whatsNew": "Faster sync and bug fixes."}}}'
```

Show the owner the exact text for every locale before writing it. Build JSON bodies with a JSON
tool (`jq -n --arg t "$TEXT" …`) rather than by hand, so quotes and newlines in the text stay valid.

### 8. Submit for review (only after the owner's go)

```bash
asc GET "/v1/reviewSubmissions?filter[app]=$APP_ID&filter[platform]=IOS&filter[state]=READY_FOR_REVIEW,UNRESOLVED_ISSUES"
# reuse an open one; otherwise create it:
asc POST /v1/reviewSubmissions '{"data": {"type": "reviewSubmissions", "attributes": {"platform": "IOS"},
  "relationships": {"app": {"data": {"type": "apps", "id": "'"$APP_ID"'"}}}}}'
asc POST /v1/reviewSubmissionItems '{"data": {"type": "reviewSubmissionItems", "relationships": {
  "reviewSubmission": {"data": {"type": "reviewSubmissions", "id": "'"$SUB_ID"'"}},
  "appStoreVersion":  {"data": {"type": "appStoreVersions",  "id": "'"$VERSION_ID"'"}}}}}'
asc PATCH "/v1/reviewSubmissions/$SUB_ID" \
  '{"data": {"type": "reviewSubmissions", "id": "'"$SUB_ID"'", "attributes": {"submitted": true}}}'
```

Review submission `state`: `READY_FOR_REVIEW` (a draft), `WAITING_FOR_REVIEW`, `IN_REVIEW`,
`UNRESOLVED_ISSUES`, `CANCELING`, `COMPLETING`, `COMPLETE`. To withdraw, PATCH
`{"canceled": true}`, again only with the owner's OK.

### 9. Release

With `MANUAL`, once `appVersionState` is `PENDING_DEVELOPER_RELEASE` and the owner says go:

```bash
asc POST /v1/appStoreVersionReleaseRequests '{"data": {"type": "appStoreVersionReleaseRequests",
  "relationships": {"appStoreVersion": {"data": {"type": "appStoreVersions", "id": "'"$VERSION_ID"'"}}}}}'
```

A phased rollout of an update is a separate resource: `POST /v1/appStoreVersionPhasedReleases`, state
`INACTIVE`, `ACTIVE`, `PAUSED` or `COMPLETE`.

## Upload

Pass the API key to **both** `archive` and `-exportArchive`. With `-allowProvisioningUpdates`,
Xcode creates profiles and cloud-managed certificates as needed, so no certificate has to be on
the machine (Admin key, see above). Use an absolute path for the key.

```bash
KEY_ARGS=(-allowProvisioningUpdates -authenticationKeyPath "$ASC_KEY_FILE"
          -authenticationKeyID "$ASC_KEY_ID" -authenticationKeyIssuerID "$ASC_ISSUER_ID")

xcodebuild archive -project App.xcodeproj -scheme App -configuration Release \
  -destination 'generic/platform=iOS' -archivePath build/App.xcarchive "${KEY_ARGS[@]}"
xcodebuild -exportArchive -archivePath build/App.xcarchive \
  -exportOptionsPlist ExportOptions.plist -exportPath build/export "${KEY_ARGS[@]}"
```

`ExportOptions.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>method</key><string>app-store-connect</string>
  <key>destination</key><string>upload</string>
  <key>signingStyle</key><string>automatic</string>
  <key>teamID</key><string>AB12CD34EF</string>
  <key>manageAppVersionAndBuildNumber</key><false/>
</dict>
</plist>
```

- `method app-store-connect` replaces the deprecated `app-store`.
- `destination upload` sends the build to App Store Connect instead of writing it locally.
- `manageAppVersionAndBuildNumber` defaults to YES, which lets Xcode rewrite the build number:
  set it to false so the agreed number ships.
- Before uploading, compare `team_id` with `xcodebuild -showBuildSettings | grep DEVELOPMENT_TEAM`.

## Other operations

| Task | Call |
|---|---|
| Status | `GET /v1/apps/{id}/appStoreVersions` (`appVersionState`), `GET /v1/reviewSubmissions?filter[app]={id}` (`filter[app]` is required) |
| What users see now | public, no key: `https://itunes.apple.com/lookup?id=<apple id>` (or `?bundleId=…`, `&country=de`): `version`, `currentVersionReleaseDate`, `minimumOsVersion`, `releaseNotes`. It can lag behind a release |
| Add a TestFlight tester | `POST /v1/betaTesters` with `email` (required), names, and the `betaGroups` (or `builds`) to join. Add an existing tester to more groups: `POST /v1/betaGroups/{id}/relationships/betaTesters`. Internal testers must first be team users (`POST /v1/userInvitations`, Admin key) |
| Remove a tester from one app | `DELETE /v1/betaTesters/{id}/relationships/apps` with that app |
| Remove a tester everywhere | `DELETE /v1/betaTesters/{id}`: removes them from **all** apps of the account, so confirm first |
| Remove a team user | `DELETE /v1/users/{id}` (Admin key) |
| Review contact and demo login | `GET /v1/appStoreVersions/{id}/appStoreReviewDetail`, then `PATCH /v1/appStoreReviewDetails/{id}` (`POST /v1/appStoreReviewDetails` if there is none) |
| Age rating | `GET /v1/apps/{id}/appInfos`, take the one whose `state` is `PREPARE_FOR_SUBMISSION`, then `GET /v1/appInfos/{id}/ageRatingDeclaration` and `PATCH /v1/ageRatingDeclarations/{id}` |
| Devices | `GET`/`POST /v1/devices`, `PATCH /v1/devices/{id}` with `status` `ENABLED` or `DISABLED`. There is no DELETE |

## Rules

- **Never decide alone:** version strings, build numbers, What's New text, submit, cancel,
  release, removing testers or users. Show the owner the exact change and get their OK in this
  conversation.
- **Legal and content declarations** (export compliance, age rating) come from the config or the
  owner. Never guess them, and never overwrite an existing answer that differs from the config:
  ask.
- **Before the first write**, check that the app's `bundleId` matches the config, and that the app
  is in the allow-list.
- **One account per run.** Print each change before making it. Refuse ambiguous state, such as two
  candidate versions, several open review submissions or an unprocessed build.
- **Follow `links.next`** on every list (`limit` is usually at most 200); a first page is not the
  whole list. Filters take several values comma-separated (`filter[state]=A,B`).

## Gotchas

| Problem | Fix |
|---|---|
| `401` on every call | Signature still in DER form, wrong `kid`/`iss`, clock skew, or `exp − iat` over 20 minutes |
| `403` | The key's role is too low for that call (see Minimum permissions), or a `scope` claim doesn't match |
| `409` "cannot be reviewed" or similar on submit | Print the whole error body. The real reasons are usually nested in `errors[].meta` (often `associatedErrors`, keyed by the resource that failed); *not documented*. A common one is a newly required age-rating question |
| A failed submit leaves a draft (`READY_FOR_REVIEW`) or `UNRESOLVED_ISSUES` submission | Reuse it instead of creating another; fix the items and PATCH `submitted` again |
| Creating a version fails | An editable version already exists for that platform. List versions first and reuse it |
| The version keeps the previous `releaseType` | Set `releaseType` explicitly every time |
| TestFlight or submission waits on export compliance (`WAITING_FOR_EXPORT_COMPLIANCE`) | Answer `usesNonExemptEncryption` on the build, or set `ITSAppUsesNonExemptEncryption` in `Info.plist` so every upload carries the answer |
| Upload rejected because the build number exists | The build number must be new for that version, and for macOS higher than every earlier build. Pick a number above every build ever uploaded: list them first (`sort=-uploadedDate`) and compare numerically |
| Xcode changed the build number | `manageAppVersionAndBuildNumber` was left at its default (YES) |
| The store version and the binary's version differ | They are independent. Don't change one just to match the other without the owner |
| Lists look incomplete | Follow `links.next` |
| A curl command with `filter[...]` fails oddly | curl globbing: pass `-g` |

## Feedback

If you are an agent using this skill: when you finish, tell the user about anything in it that was
wrong, outdated, unclear or missing for the task you did. Include API responses that differed
(with the date and the spec version you compared against), steps that failed, gotchas you hit that
are not listed, and samples you had to change. Name the section and suggest the fix, so the skill
can be improved.

If the project you work in is opted in to AIPM, hand each point in as AIPM feedback when you meet
it, rather than saving it for the end: `feedback_add` (or `aipm feedback add` without the tools),
about `skill`, name `app-store-connect-api`, version this skill's `metadata.version`, and the
section as the component. Describe it without the project's names, addresses or data, so it makes
sense without that project. When you finish, name the codes you got (F1, F2, …) to the user. Do not
opt a project in to AIPM for this; without AIPM, tell the user as above.
