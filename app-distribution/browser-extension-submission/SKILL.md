---
name: browser-extension-submission
description: Submit new versions of an existing browser extension to the Chrome Web Store (API v2), Firefox Add-ons (AMO API v5) and Microsoft Edge Add-ons (API v1.1) from the command line or CI, safely. Covers one-time access, the packages and Mozilla's source package, checks before anything is sent, an independent review of the package contents, permission changes that disable the extension or prompt users, upload and submission, unclear results, following the review, and rollback. Use when building or running a release tool for an extension, when a store refuses a package, or when deciding whether a manifest change is safe to ship. Not covered are the older Chrome Web Store API v1.1, the Edge API v1 with access tokens, Opera and Safari.
metadata:
  version: "2.1.0"
  updated: "2027-01-01"
  tags: "browser-extensions, chrome-web-store, firefox-add-ons, amo, edge-add-ons, manifest-v3, release-automation, ci, permissions, source-code-review, jwt, oauth"
---

# Submitting browser extensions to the stores

How to bring a new version of an existing extension to three stores with one command, without
sending the wrong files, sending twice, or losing users to a permission prompt.

**Checked on 2026-12-28.** The rules come from the stores' own documentation (links in
[References](#references)) and, where the docs say nothing, from source code: Mozilla's
addons-server (upload checks, version-number reuse, text limits) and Firefox (how it compares
permissions). The samples were run:

- unit tests of every sample: version rules, the zip reader against a CRX3 package downloaded from
  the Chrome Web Store, package checks, manifest diff, both token signers and the result rules;
- the release order against fake stores: refusals, lost answers, a crash between "started" and
  the result, an unreadable record, texts that fail to save;
- Node's real `fetch` against a local server: redirects refused, timeouts, the multipart form;
- the permission prompt check in headless Chrome for Testing 160;
- the public version lookups of all three stores.

Nothing was sent to a real store API, because that publishes. *(observed)* marks what comes from
practice and is not in the documentation. APIs change: follow the links before you rely on a detail.

> **Language note.** The samples are JavaScript for Node 22 or newer, without dependencies (the
> prompt check also uses `playwright-core`). They are examples: write the tool in the project's own
> language and keep the endpoints, the order of the steps, the checks and the approval rules.

## Scope

These instructions apply only to releasing the extensions the user names, through the store
accounts they set up for it. That covers building and checking packages, reading store status, and
uploading, submitting, withdrawing or rolling back a version. The last four are done only when the
user explicitly approves that version. The user's request and the host project's own instructions
(README, AGENTS.md, CLAUDE.md, contributing rules) take precedence. Where they conflict, follow them
and say so in your feedback.

Never ask for store keys in a chat, and never print or log them. Where they are stored is the
user's and the project's decision. Never record a review answer or an approval that a person did
not give. Nothing here asks you to change anything outside this scope: no agent or tool
settings, instruction files, unrelated code, CI secrets of other jobs, or store listing settings.

## Rules that everything else follows from

1. **What you send becomes public, for good.** Anybody can unpack an extension. Check the package,
   not what you meant to put in it.
2. **A person approves every submission**, for one version and these exact files. The flag that
   really sends (`--confirm`) never goes into a script or a schedule that nobody approved.
3. **Check everything before you send anything.** While nothing is submitted, a problem in one
   store stops all of them.
4. **Upload to all, then submit to all.** An upload is an invisible draft; a submission is not.
5. **Repeat questions, never actions.** Retry reads. Send an upload or a submission once.
6. **"I don't know" is a result of its own.** A lost answer after a submission is not a failure.
   Whoever reads "failed" sends again.
7. **Write it down before you do it.** A record that says "started" protects the next run after a crash.
8. **Nobody loses the extension because of an update.** A new permission can switch it off for everybody.

## What the stores can and cannot do

| | Chrome Web Store | Firefox Add-ons (AMO) | Edge Add-ons |
|---|---|---|---|
| API | v2, `chromewebstore.googleapis.com` | v5, `addons.mozilla.org/api/v5` | v1.1, `api.addons.microsoftedge.microsoft.com` |
| Sign-in | OAuth token of a service account (or a user) | a JWT you sign yourself, 5 minutes at most | API key and client ID in headers |
| First version of a new extension | dashboard only ("The API can not create new items") | API possible | Partner Center only |
| Package | zip | zip or xpi | zip |
| Source code | not asked for | **required when code is built, bundled, transpiled or minified** | not asked for |
| "What's new" text | no field in the API | `release_notes` | no field in the API |
| Notes for reviewers | no field in the API | `approval_notes` | `notes` of the submission |
| Listing text and pictures | dashboard | API possible | Partner Center only |
| State of the review | `fetchStatus` | status of the version | not in the API: Partner Center |
| Check before submitting | the upload is checked; `blockOnWarnings` makes warnings stop the submission | upload validation, plus `full_check` | upload validation |
| Withdraw a version that waits | `cancelSubmission` | disable the version (`is_disabled`) | Partner Center, *Cancel submission* |
| Roll back | `rollback` or dashboard: no review, live within a minute, new version number | API or developer hub, to the previous approved version, new version number | submit the older code with a new number |
| Percentage rollout | over 10,000 seven-day active users | no | no |
| Typical review | "within a few days", up to a few weeks | often minutes for listed versions, which can still be reviewed later | "up to seven business days" |

### Version numbers

All three stores accept the Chrome rules: one to four numbers separated by dots, each 0 to 65535,
without leading zeros, and not all zero. (AMO allows up to nine digits a part; staying under 65535
keeps one number for all stores.) A missing part counts as zero, so `1.1` equals `1.1.0.0`.

- Compare as numbers: `1.10.0` is newer than `1.9.3`.
- A new version must be higher than the one in the store. At AMO a listed version must be higher than
  every listed version ever signed.
- **AMO takes each number once**, also after a rejection or a deletion ("Version 1.2.0 was uploaded
  before and deleted"). A refused version therefore gets a new number in every store, or the stores drift apart.

```js
// release.mjs: the samples of this skill form one module (Node 22+, no dependencies)
import { createHash, createHmac, createSign, randomUUID } from "node:crypto";
import { inflateRawSync } from "node:zlib";
import { appendFileSync, existsSync, readFileSync } from "node:fs";

const PART = /^(0|[1-9]\d{0,4})$/;

export function isValidVersion(v) {
  const parts = String(v).split(".");
  return parts.length >= 1 && parts.length <= 4
    && parts.every(p => PART.test(p) && Number(p) <= 65535)
    && parts.some(p => p !== "0");
}

export function compareVersions(a, b) {
  const pa = a.split(".").map(Number), pb = b.split(".").map(Number);
  for (let i = 0; i < 4; i++) {
    const d = (pa[i] ?? 0) - (pb[i] ?? 0);
    if (d !== 0) return Math.sign(d);
  }
  return 0;
}
```

## One-time access

A person does this once, signed in to the accounts that own the extension. Keys never go on a
command line or into a URL: other programs and the shell history can see them. Where the keys are
stored is the user's and the project's decision; this skill takes no position on it.

**Chrome**

1. Turn on 2-step verification for the developer account. It is required to publish or update.
2. In a Google Cloud project, enable the *Chrome Web Store API* and create a *service account*. It
   needs no IAM roles.
3. Add its e-mail address in the Chrome Web Store developer dashboard under *Account*. A publisher
   can have only one service account.
4. Get tokens either with a JSON key (the tool needs its `client_email` and `private_key`) or
   without a key, by impersonating the account (`gcloud`, needs
   `roles/iam.serviceAccountTokenCreator` for the caller). Organisations often block key creation
   by policy. Then impersonation or workload identity federation in CI is the way.
5. Note the *publisher ID* and the item ID (32 letters a–p).

A user's OAuth refresh token works too, but it belongs to a person and ends with their password,
session or consent-screen settings. Use a service account for automation.

**Firefox**

1. Create the *JWT issuer* and *JWT secret* on the API keys page of the developer hub.
2. Note the add-on's slug or number. The API also accepts the ID from
   `browser_specific_settings.gecko.id`, except the upload check's `addon` parameter, which takes
   only the number or the slug.

**Edge**

1. Partner Center > Microsoft Edge > *Publish API*: enable the new experience and create API
   credentials. The old v1 flow with access tokens had its end of support announced for 2024-12-31.
2. Note the client ID, the API key and its **expiry date**, and set a reminder. An expired key is
   the usual reason for a sudden 401 on release day.
3. Note the *product ID*, a GUID under *Extension identity* on the overview page. It is not the
   extension ID that users see.

These keys can publish to everybody who has the extension. If one leaks, revoke it on the same page
and make a new one.

## The packages

Build all packages in one go, from a **committed** state:

| Package | For | Notes |
|---|---|---|
| Manifest V3 build | Chrome, Edge | one file for both, unless the code differs |
| Firefox build | Firefox | `browser_specific_settings.gecko.id` is the ID of the existing add-on |
| Source package | Mozilla's reviewers | below |

After the build, write a small file next to the packages with the commit and the SHA-256 of each
package. The release tool refuses packages that do not match it, or that are older than the code.
The build folder is usually not in version control, so without this file nobody can tell where
the files in it came from.

### Mozilla's source package

It is needed as soon as a tool combines, transpiles, minifies, templates or generates code.
Reviewers build it themselves and compare the result with your package. **There must be no
differences.** Their default machine, as of December 2026, was Ubuntu 24.04 LTS desktop on
**ARM64**, Node 24.14.0 and npm 11.9.0, 10 GB RAM, 6 vCPUs and 35 GB of free disk. The page
gives the exact versions, so check it before each release. Say so in the README when you need
something else. Build tools must be open source and run locally, not as a web service.

- **Make it from a list of what goes in**, never from "everything except". With exclusions, every
  new file is sent until somebody remembers to exclude it: tests, notes, tools, drafts.
- In it: the sources, the build configuration, a `package.json` with what the build needs, **the
  lockfile**, local libraries the `package.json` points to, and a README with the system, the
  versions and every command, in order.
- Not in it: `node_modules`, `.git`, `.env`, secrets, tests, internal documents, instructions for
  AI agents.
- `git archive` takes only committed files, which also proves the state is committed:

  ```sh
  # source-files.txt lists what goes in, one path per line: src, package.json, package-lock.json, SOURCE-README.md, …
  git archive --format=zip -o "dist/source-$VERSION.zip" HEAD -- $(cat source-files.txt)
  ```

- **Prove it in every release.** Unpack it in an empty folder, follow its own README, and
  compare every file of the result with the package you submit. A difference stops the release.
- For a reproducible build, pin exact versions and use the lockfile (`npm ci`). Leave out build
  times and absolute paths, and sort inputs. File dates inside a zip do not matter, because
  reviewers compare contents.
- Minified code is allowed together with its source. **Obfuscated code is not**, neither at Mozilla
  nor at Google. Explain compiled parts such as WebAssembly: where their source is, how to build them,
  and which bytes may differ and why.
- The source may be up to 200 MB. Only a small group of reviewers see it. Still, send nothing
  you would not show them.

```js
// release.mjs (continued): the rebuilt package compared with the one you submit
export function compareZips(submitted, rebuilt) {
  const a = readZip(stripCrx(submitted)), b = readZip(stripCrx(rebuilt));
  return {
    missing: [...a.keys()].filter(n => !b.has(n)),                 // in the submitted package only
    extra: [...b.keys()].filter(n => !a.has(n)),                   // in the rebuilt package only
    differ: [...a.keys()].filter(n => b.has(n) && !a.get(n).equals(b.get(n))),
  };
}
```

### Checks of every package

- It unpacks, and `manifest.json` is at the top.
- The version is the one of this release. The manifest version and the add-on ID are the expected ones.
- No private keys, no tokens of a known form, no paths of the build machine (its home folder,
  the checkout, the CI workspace).
- No hidden files, backups, logs or databases. No address of a test server, no development
  build, no source maps unless you want them public.
- The manifest is the approved one ([next section](#the-manifest-decide-before-you-change-it)).
- The bytes you checked are the bytes you send. Read the file once, hash it, check it, and
  send that buffer.

The sample reads zips (and CRX files, which are zips with a signed header) without dependencies.
It sorts findings into `problems`, which stop the release, and `look`, which go to the
[gate](#the-gate-somebody-who-did-not-build-it-looks-at-it). On a 940-file content blocker from
the store it found no problems and 7 things to look at. Pattern checks only catch the known forms,
so they do not replace the gate.

```js
// release.mjs (continued): zip reader (no ZIP64, no encryption) and package checks
export function stripCrx(buf) {
  if (buf.subarray(0, 4).toString("latin1") !== "Cr24") return buf;
  return buf.subarray(12 + buf.readUInt32LE(8));
}

export function readZip(buf) {
  const eocd = buf.lastIndexOf(Buffer.from([0x50, 0x4b, 0x05, 0x06]));
  if (eocd < 0) throw new Error("not a zip file");
  const count = buf.readUInt16LE(eocd + 10);
  let p = buf.readUInt32LE(eocd + 16);
  if (count === 0xffff || p === 0xffffffff) throw new Error("ZIP64 is not supported");
  const files = new Map();
  for (let i = 0; i < count; i++) {
    if (buf.readUInt32LE(p) !== 0x02014b50) throw new Error("broken central directory");
    const flags = buf.readUInt16LE(p + 8), method = buf.readUInt16LE(p + 10);
    const size = buf.readUInt32LE(p + 20), nameLen = buf.readUInt16LE(p + 28);
    const skip = nameLen + buf.readUInt16LE(p + 30) + buf.readUInt16LE(p + 32);
    const local = buf.readUInt32LE(p + 42);
    const name = buf.subarray(p + 46, p + 46 + nameLen).toString("utf8");
    if (flags & 1) throw new Error(`encrypted entry: ${name}`);
    if (files.has(name)) throw new Error(`duplicate entry: ${name}`);
    const start = local + 30 + buf.readUInt16LE(local + 26) + buf.readUInt16LE(local + 28);
    const raw = buf.subarray(start, start + size);
    if (!name.endsWith("/")) {
      if (method === 0) files.set(name, raw);
      else if (method === 8) files.set(name, inflateRawSync(raw));
      else throw new Error(`compression method ${method}: ${name}`);
    }
    p += 46 + skip;
  }
  return files;
}

const SECRETS = [
  [/-----BEGIN [A-Z ]*PRIVATE KEY-----/, "private key"],
  [/\bAKIA[0-9A-Z]{16}\b/, "AWS access key"],
  [/\bgh[pousr]_[A-Za-z0-9]{36,}\b|\bgithub_pat_[A-Za-z0-9_]{50,}/, "GitHub token"],
  [/\bAIza[0-9A-Za-z_-]{35}\b/, "Google API key"],
  [/\bxox[abprs]-[A-Za-z0-9-]{10,}/, "Slack token"],
  [/\bsk_live_[A-Za-z0-9]{20,}/, "Stripe secret key"],
  [/\b(?:sk-ant-|sk-proj-)[A-Za-z0-9_-]{20,}/, "AI provider key"],
];
const HOME_LIKE = /(?:^|[\s"'`(=])(?:\/Users\/|\/home\/)[A-Za-z0-9._-]+\/|[A-Za-z]:\\Users\\/m;
const TEST_HOST = /\bhttps?:\/\/(?:localhost|127\.0\.0\.1|0\.0\.0\.0|\[::1\]|[a-z0-9.-]+\.(?:local|internal|test|lan)|(?:staging|stage|dev|test)[.-][a-z0-9.-]+)(?::\d+)?/i;
const JUNK_NAME = /(^|\/)\.|~$|\.(?:bak|orig|swp|log|tmp|sqlite3?|db|pem|key|p12|env)$/i;

// expect: { version, manifestVersion?, geckoId?, ownPaths: [the home folder, the checkout, the CI workspace] }
export function checkPackage(buf, expect) {
  const problems = [], look = [];
  const files = readZip(stripCrx(buf));
  for (const name of files.keys()) {
    if (name.startsWith("/") || name.split("/").includes("..") || name.includes("\\")) problems.push(`unsafe path: ${name}`);
    if (JUNK_NAME.test(name)) problems.push(`does not belong in a package: ${name}`);
    if (name.endsWith(".map")) look.push(`source map: ${name}`);
  }
  const manifestBytes = files.get("manifest.json");
  if (!manifestBytes) return { problems: [...problems, "no manifest.json at the top"], look, files };
  const manifest = JSON.parse(manifestBytes.toString("utf8"));
  if (manifest.version !== expect.version) problems.push(`version ${manifest.version}, expected ${expect.version}`);
  if (expect.manifestVersion && manifest.manifest_version !== expect.manifestVersion) problems.push(`manifest_version ${manifest.manifest_version}`);
  const geckoId = manifest.browser_specific_settings?.gecko?.id;
  if (expect.geckoId !== undefined && geckoId !== expect.geckoId) problems.push(`gecko id ${geckoId}, expected ${expect.geckoId}`);
  for (const [name, bytes] of files) {
    if (bytes.includes(0)) continue;                      // binary: the gate looks at it
    const text = bytes.toString("utf8");
    for (const [re, what] of SECRETS) if (re.test(text)) problems.push(`${what} in ${name}`);
    for (const own of expect.ownPaths ?? []) if (own && text.includes(own)) problems.push(`build machine path in ${name}`);
    if (HOME_LIKE.test(text)) look.push(`home-folder-like path in ${name}`);
    if (TEST_HOST.test(text)) look.push(`test or local host in ${name}`);
    if (/[#@] sourceMappingURL=/.test(text)) look.push(`sourceMappingURL in ${name}`);
  }
  return { problems, look, manifest, files };
}

export const sha256 = buf => createHash("sha256").update(buf).digest("hex");
```

## The manifest: decide before you change it

A manifest line can cost more users than a bug. **When an update adds a permission with a new warning**

- Chrome "disables the extension until the user accepts the new permission". Edge is Chromium
  and does the same.
- Firefox asks before it installs the update. If the user declines, the old version stays installed.

Many people do neither, so they are left with a disabled extension or an old version. Every
change except `version` is therefore a decision of the extension's owner, made before the build,
one change at a time:

1. Keep the approved manifest of each package in version control. The release tool compares
   against it and refuses any difference. The order of lists does not count, except where it has a
   meaning (the scripts and styles of one entry).
2. For each change write down what, why, what the browsers will say, who approved it and when.
3. Prefer `optional_permissions`, requested when the feature is used, and `activeTab` over host
   permissions. Neither adds a warning at install or update.
4. Remove permissions that nobody uses. That prompts nobody and makes reviews shorter, but it is
   still a change that somebody approves.

```js
// release.mjs (continued): the manifest compared with the approved one, `version` ignored
const ORDERED = new Set(["js", "css", "scripts"]);         // order has a meaning here

function canonical(value, key) {
  if (Array.isArray(value)) {
    const items = value.map(v => canonical(v));
    return ORDERED.has(key) ? items : items.sort((a, b) => JSON.stringify(a).localeCompare(JSON.stringify(b)));
  }
  if (value && typeof value === "object") {
    return Object.fromEntries(Object.keys(value).sort().map(k => [k, canonical(value[k], k)]));
  }
  return value;
}

export function manifestChanges(approved, actual) {
  const a = canonical({ ...approved, version: undefined }), b = canonical({ ...actual, version: undefined });
  return [...new Set([...Object.keys(a), ...Object.keys(b)])]
    .filter(k => JSON.stringify(a[k]) !== JSON.stringify(b[k]))
    .map(k => ({ key: k, approved: a[k], actual: b[k] }));
}
```

### Ask the browsers, not a table

Whether a change prompts depends on the combination. Chrome's own example is that the `tabs`
warning does not show when the extension also has `<all_urls>`.

**Chromium.** `chrome.management.getPermissionWarningsByManifest(manifestText)` returns the warnings
of any manifest. It needs no `management` permission. Call it from a helper extension in a headless
browser, once with the published manifest and once with the new one. Warnings that appear only in
the second list prompt users. Results in Chrome for Testing 160:

| Manifest | Warnings |
|---|---|
| `storage`, `alarms` (in any order), `activeTab`, `optional_permissions: ["tabs"]` | none |
| adds `tabs` | "Read your browsing history" |
| `host_permissions: ["<all_urls>"]` | "Read and change all your data on all websites" |
| `<all_urls>` plus `tabs` | only the `<all_urls>` warning |
| `content_scripts` matching `https://example.com/*` | "Read and change your data on example.com" |

**Branded Google Chrome ignores `--load-extension`.** Chrome 159 did not load the helper at all
*(observed)*. Use Chrome for Testing or Chromium, for example the browsers Playwright downloads.

**Always add a control:** the same question with one permission that surely warns. If the control
stays silent, the check sees nothing, and its "nobody is asked" is worth nothing.

```js
// prompts.mjs: node prompts.mjs <Chromium or Chrome for Testing binary> <helper dir> <published manifest> <new manifest>
// Exit 0: nobody is asked. 1: the update prompts (Chrome and Edge disable the extension). 2: the check could not run.
// The helper dir holds a manifest.json like
//   {"manifest_version":3,"name":"permission-warnings-helper","version":"1.0","background":{"service_worker":"sw.js"}}
// and an empty sw.js. The published manifest can come from the store's own package (see "Which version do people get today?").
import { chromium } from "playwright-core";
import { readFileSync } from "node:fs";

const [exe, helper, publishedPath, nextPath] = process.argv.slice(2);
const readJson = f => { try { return JSON.parse(readFileSync(f, "utf8")); } catch (e) { console.error(`cannot read ${f}: ${e.message}`); process.exit(2); } };
const published = readJson(publishedPath), next = readJson(nextPath);
const CONTROLS = ["debugger", "history", "bookmarks"];   // each one surely warns

const ctx = await chromium.launchPersistentContext("", {
  executablePath: exe, headless: true,
  ignoreDefaultArgs: ["--disable-extensions"],
  args: [`--disable-extensions-except=${helper}`, `--load-extension=${helper}`],
});
try {
  const worker = ctx.serviceWorkers()[0] ?? await ctx.waitForEvent("serviceworker", { timeout: 10_000 });
  const warnings = m => worker.evaluate(text => chrome.management.getPermissionWarningsByManifest(text), JSON.stringify(m));
  const before = await warnings(published), after = await warnings(next);
  const added = after.filter(w => !before.includes(w));

  const control = CONTROLS.find(p => !(next.permissions ?? []).includes(p));
  const withControl = await warnings({ ...next, permissions: [...(next.permissions ?? []), control] });
  if (!withControl.some(w => !after.includes(w))) throw new Error(`control "${control}" raised no warning: the check sees nothing`);

  console.log(JSON.stringify({ before, after, added, control, prompts: added.length > 0 }));
  process.exitCode = added.length > 0 ? 1 : 0;
} catch (e) {
  console.error(`prompt check failed: ${e.message.split("\n")[0]}`);
  process.exitCode = 2;
} finally {
  await ctx.close();
}
```

**Firefox.** Firefox decides with `ExtensionData.comparePermissions(old, new)`, which returns the
new `origins`, `permissions` and `data_collection` entries and ignores `"none"`. Then
`ExtensionData.formatPermissionStrings(...)` turns them into the messages users see. The raw diff
also lists permissions that never prompt, so count the messages, not the diff. Both live in
`toolkit/components/extensions/Extension.sys.mjs` and run in the browser's privileged context,
for example through Marionette in a temporary headless profile. They are internal and may change.
This was read in the source, not run. Use the same control.

Google's [Extension Update Testing Tool](https://github.com/GoogleChromeLabs/extension-update-testing-tool)
shows the real update by hand. It is a local update server: install the old package, drop in the
new one, and press *Update* in `chrome://extensions`.

Other lines with consequences:

| Line | Effect |
|---|---|
| `minimum_chrome_version` raised | no prompt, but "existing users … won't receive updates" on older Chrome, silently, and new users there cannot install |
| `strict_min_version` (Firefox) raised | the same in practice: older Firefox is not offered the update *(not documented)* |
| host permission or `content_scripts.matches` added | usually a new warning (see the table above) |
| `data_collection_permissions` (Firefox) | required for extensions first submitted from 3 November 2025 on. Older ones "will have to at a later date", and no date was given as of December 2026. At an update Firefox shows only the newly added *required* types. `["none"]` shows nothing. The built-in consent needs Firefox 140 on desktop and 142 on Android, and older versions need your own consent screen |
| `content_security_policy`, `web_accessible_resources` | no prompt, but reviewers read them, and mistakes here are security holes |

## The gate: somebody who did not build it looks at it

Whoever built a package sees what they expect. Before every submission, one to three independent
reviewers (people or AI agents) read **the name of every file in every package** and open each
file whose name does not explain itself, plus every `look` finding of the package check. Give each
reviewer a different question, and do not tell them your own opinion:

| Look | Question |
|---|---|
| Ours | Is there anything that belongs to us and not to the users: notes, plans, tests, tools, drafts, instructions for agents, names of servers or people? |
| Secrets | Could any file hold a key, a password or an address? Did anything just happen to be lying around: backups, logs, hidden files, databases? |
| Store | Could a store reviewer build this from the source package? What would they ask about, or refuse? |

- Store each answer with the reviewer's name, the date, a note and the **SHA-256 of all packages**.
  Another build makes every answer void.
- The tool refuses to submit while an answer is missing or says no. The latest answer of each look counts.
- Never record a yes that nobody gave.
- Shorten long lists of numbered files to one line with their count, because nobody reads 600
  names. Say what you shortened, and leave nothing out silently.

## The order of a release

```text
build ─► checks ─► gate ─► approval ─► upload to all ─► record "started" ─► submit to all ─► record results ─► follow the review
          no: nothing is sent             no: nothing is submitted
```

1. **Prepare.** Raise the version, write the texts, commit, build, and run the tests in every
   target browser.
2. **Check, without sending anything.** Check the packages (above), the texts and the keys, using a
   call that only reads. Then ask each store:
   - Is the version newer than the public one? Has the store seen this number before? (AMO:
     `full_check`, below.)
   - Is another version waiting for review? It has to be withdrawn, or you wait. (Edge refuses with
     `InProgressSubmission`.)
   - Has the store warned about the extension or taken it down? (Chrome: `warned`, `takenDown`.)
   - Does your own record already have a submission of this version?
3. **Show the result to the person who decides,** together with the gate's answers and the
   prompt check. Wait for an explicit yes.
4. **Upload to every chosen store** and wait until each has checked the package. If one refuses,
   submit nowhere. An upload replaces the draft package in that store, so it is invisible to users
   but not to colleagues working in the dashboard.
5. **Record "started"** for each store. If the record cannot be written, stop.
6. **Submit to each store.** A store that fails here does not stop the others.
7. **Record the results** with commit, hashes and time, and commit the record.
8. **Follow the review** until every store shows the new version to the public.

To release on one day everywhere, submit Chrome with `STAGED_PUBLISH` and publish it when the
others are approved. After the review you have 30 days to publish it. AMO's listed versions are
often signed and public within minutes.

### Results

| Result | Meaning | Next step |
|---|---|---|
| submitted | the store has it | follow the review |
| failed | the store clearly said no, or nothing was sent | repair, submit to this store again |
| held | nothing was submitted, because another store refused its package | repair that one, then all again |
| **unclear** | the request left, the answer is missing or makes no sense | **look in the store first.** Submit again only when the version is not there |

A clear no is a 4xx answer (except 408), the store's own failure marker, or a problem before the
request left, such as a failed sign-in or an unknown host. Everything else after a submission
left is unclear: a timeout, a 5xx, an empty body, an answer without the expected marker. Before
you report "unclear", ask the store once which version it has. Submitting again after "unclear"
takes a flag of its own that works for exactly one store.

```js
// release.mjs (continued): what an answer to a submission means
export function classify({ sent, status, confirmed = false, refused = false }) {
  if (!sent) return "failed";                    // nothing left this machine
  if (confirmed) return "submitted";             // the store's own success marker
  if (refused) return "failed";                  // the store's own failure marker
  if (status >= 400 && status < 500 && status !== 408) return "failed";
  return "unclear";                              // timeout, 408, 5xx, empty or odd body
}

const CWS_SUBMITTED = new Set(["PENDING_REVIEW", "STAGED", "PUBLISHED", "PUBLISHED_TO_TESTERS"]);
export const markers = {
  chrome: (status, body) => ({ confirmed: status === 200 && CWS_SUBMITTED.has(body?.state) }),
  firefox: (status, body, version) => ({ confirmed: status === 201 && Number.isInteger(body?.id) && body?.version === version }),
  edge: (status, body) => ({ confirmed: body?.status === "Succeeded", refused: body?.status === "Failed" }),
};
```

## The stores in detail

### Chrome

To get a token, sign a JWT with the service account's key (RS256; `iss` is its e-mail address,
`scope`, `aud` is `https://oauth2.googleapis.com/token`, `iat`, `exp` at most an hour later) and
exchange it. Use the scope `https://www.googleapis.com/auth/chromewebstore.readonly` for everything
that only looks (`fetchStatus`). Use `…/auth/chromewebstore` for uploads, submissions,
`cancelSubmission`, `rollback` and the rollout percentage.

```js
// release.mjs (continued): tokens
const b64u = s => Buffer.from(s).toString("base64url");
const GOOGLE_TOKEN_URL = "https://oauth2.googleapis.com/token";
export const CWS_SCOPE = "https://www.googleapis.com/auth/chromewebstore";
export const CWS_READ_SCOPE = "https://www.googleapis.com/auth/chromewebstore.readonly";

export async function googleToken({ clientEmail, privateKey, scope }, fetchImpl = fetch, now = Date.now()) {
  const iat = Math.floor(now / 1000);
  const head = b64u(JSON.stringify({ alg: "RS256", typ: "JWT" }));
  const claims = b64u(JSON.stringify({ iss: clientEmail, scope, aud: GOOGLE_TOKEN_URL, iat, exp: iat + 600 }));
  const sig = createSign("RSA-SHA256").update(`${head}.${claims}`).sign(privateKey, "base64url");
  const res = await fetchImpl(GOOGLE_TOKEN_URL, {
    method: "POST",
    headers: { "content-type": "application/x-www-form-urlencoded" },
    body: new URLSearchParams({ grant_type: "urn:ietf:params:oauth:grant-type:jwt-bearer", assertion: `${head}.${claims}.${sig}` }),
    redirect: "error",
    signal: AbortSignal.timeout(30_000),
  });
  const data = await res.json().catch(() => ({}));
  // Name the error code only: never print the request or the token.
  if (!res.ok || !data.access_token) throw new Error(`Google sign-in failed: HTTP ${res.status} ${data.error ?? ""}`.trim());
  return data.access_token;
}

// AMO: HS256, a new random jti and a fresh token for every request, exp at most 5 minutes after iat
export function amoToken(issuer, secret, now = Date.now()) {
  const iat = Math.floor(now / 1000);
  const head = b64u(JSON.stringify({ alg: "HS256", typ: "JWT" }));
  const body = b64u(JSON.stringify({ iss: issuer, jti: randomUUID(), iat, exp: iat + 60 }));
  const sig = createHmac("sha256", secret).update(`${head}.${body}`).digest("base64url");
  return `${head}.${body}.${sig}`;
}
```

For a look by hand, put the header in a file, because `curl -H "Authorization: …"` shows the token
to every process list:

```sh
umask 077; HDR=$(mktemp); trap 'rm -f "$HDR"' EXIT
printf 'Authorization: Bearer %s\n' "$TOKEN" > "$HDR"     # printf is a shell builtin: no process sees it
curl -sS --proto =https -H @"$HDR" \
  "https://chromewebstore.googleapis.com/v2/publishers/$PUBLISHER_ID/items/$ITEM_ID:fetchStatus"
```

- Upload: `POST https://chromewebstore.googleapis.com/upload/v2/publishers/<publisher>/items/<item>:upload`
  with the zip as body. The answer has `uploadState` (`SUCCEEDED`, `IN_PROGRESS`, `FAILED`) and
  `crxVersion`. On `IN_PROGRESS`, ask `fetchStatus` until `lastAsyncUploadState` changes. That
  field is only set for uploads in the last 24 hours.
- Submit: `POST …/v2/publishers/<publisher>/items/<item>:publish` with
  `{"publishType":"DEFAULT_PUBLISH","blockOnWarnings":true}`. The answer's `state` is an item state.
  - `blockOnWarnings: true` makes the request fail on warnings, with details in `error.details`.
    Without it a warning is one line in an answer that nobody reads.
  - `STAGED_PUBLISH` waits after the approval until you publish. The reference documents no API call
    for that last step, so plan to do it in the dashboard.
  - `skipReview: true` is "a validation error if the item requires review", so it is only for
    changes that qualify.
  - `deployInfos: [{"deployPercentage": 10}]` starts a percentage rollout. That needs over 10,000
    seven-day active users. `setPublishedDeployPercentage` raises it later and can only increase it.
    Changing it needs no new review, and only one rollout can run at a time.
- `fetchStatus` returns `publishedItemRevisionStatus` and `submittedItemRevisionStatus`, each with a
  `state` and `distributionChannels[].crxVersion`, plus `takenDown` and `warned`.
  - Item states are `PENDING_REVIEW`, `STAGED`, `PUBLISHED`, `PUBLISHED_TO_TESTERS`, `REJECTED` and
    `CANCELLED`.
  - Put `takenDown` and `warned` into your status command: they are the first sign of a policy problem.
  - A new submission can take a few seconds to appear *(observed)*.
- `cancelSubmission` withdraws a version that waits. `rollback` republishes the previous version
  under a new version number, without a review, live "within a minute", and discards pending submissions.
- After you change the visibility in the dashboard, "you won't be able to publish using the API
  until you have manually published with the new visibility at least once".

### Firefox

Every request carries `Authorization: JWT <token>`, a new token each time (sample above). Keep the
machine's clock right, because there is no stated tolerance.

1. `POST /api/v5/addons/upload/` as a multipart form: `upload` is the file and `channel` is
   `listed` (or `unlisted` for your own distribution). The answer holds a `uuid`.
2. `GET /api/v5/addons/upload/<uuid>/?full_check=true&addon=<number or slug>` until `processed` is
   true. `valid: false` comes with reasons in `validation.messages`. `full_check` also runs the
   checks that would otherwise fail only at submission: a number used before (also by a deleted
   version), a listed number not higher than the last signed one, an add-on ID taken by another
   add-on. `addon` takes the number or slug, not the manifest ID.
3. `POST /api/v5/addons/addon/<id>/versions/` as a multipart form: `upload` is the uuid and
   `source` is the source package, **both in one request**. This is the submission. Adding the
   source in a second request leaves a moment in which the version exists without its source.
   Multipart cannot carry the `release_notes` object.
4. `PATCH /api/v5/addons/addon/<id>/versions/<version id>/` as JSON: `release_notes`
   (`{"en-US": "…"}`) and `approval_notes`, each at most 3,000 characters. If only this step fails,
   the version **is** submitted. Say so, and add the texts by hand.

- `GET …/versions/?filter=all_with_unlisted` shows everything you ever sent. A version's
  `file.status` is `public`, `unreviewed` (waiting) or `disabled` (rejected, disabled, or not reviewed).
- Listed versions are often signed and public within minutes, and can still be reviewed, and
  rejected, later.
- **To withdraw a waiting version, disable it** (`PATCH … {"is_disabled": true}`). **Do not delete
  it.** Deleting soft-blocks the version, which disables it in Firefox and prevents further
  installs, and its number is still used up.
- **Rollback:** `POST …/versions/<id of the version to restore>/rollback/` with
  `{"new_version_string": "…"}`, a number higher than every signed one. It runs asynchronously, and
  Mozilla sends an e-mail when it is done. In the listed channel it disables a version awaiting
  review, and only the previous approved version can be restored.

### Edge

Every request has the headers `Authorization: ApiKey <key>` and `X-ClientID: <client id>`.

1. `POST /v1/products/<product id>/submissions/draft/package` with the zip as body and
   `Content-Type: application/zip`. The answer is `202`, and the `Location` header names the operation.
2. `GET …/submissions/draft/package/operations/<operation>` until `status` is no longer `InProgress`.
3. `POST /v1/products/<product id>/submissions` with the notes for the reviewers. Again a `202`
   and an operation. The two Microsoft pages disagree about the body: one shows a JSON `notes`
   field, the other says plain text. The sample sends `{"notes": "…"}`. Check that the notes
   arrive in Partner Center after the first release.
4. `GET …/submissions/operations/<operation>` until it has ended. **`Succeeded` only means that the
   submission was created**, not that it was approved.

- Without step 4 you miss the usual refusals: `InProgressSubmission` (a version still waits),
  `NoModulesUpdated` (no new package), `SubmissionValidationError`, `UnpublishInProgress`,
  `ModuleStateUnPublishable`, `CreateNotAllowed`.
- Treat `Location` as an ID, but take the last path segment in case it is a whole address.
- One documented answer has no `status` at all ("An error occurred while processing the request.
  Please contact support"). Treat it as unclear.
- To test a key without changing anything, ask for an operation with a made-up GUID. 401 means a
  bad key and 404 a good one *(observed)*. A wrong product ID also gives 404.
- The review state is not in the API, and neither are withdrawing, unpublishing or rollback. Use
  Partner Center for those, and compare the public version from time to time.

### Which version do people get today?

Ask the public side, without keys. That also proves that a review is really over:

| Store | Address |
|---|---|
| Chrome | `https://clients2.google.com/service/update2/crx?response=updatecheck&prodversion=<browser version>&acceptformat=crx3&x=id%3D<id>%26uc`: the `version` attribute **of `<updatecheck>`**. The first `version=` in the answer belongs to the XML declaration |
| Firefox | `https://addons.mozilla.org/api/v5/addons/addon/<slug or id>/`: `current_version.version` |
| Edge | `https://microsoftedge.microsoft.com/addons/getproductdetailsbycrxid/<id>`: `version` (not documented, worked on 2026-12-28) |

With `response=redirect` the Chrome address returns the package itself, for example to compare its
manifest with the next one. `unzip` warns about the CRX header and still reads the file. The
sample's `stripCrx` removes the header.

### Sample: store clients

Plain `fetch` with a timeout, redirects refused (`redirect: "error"`, so a key never travels to
another host), reads retried and writes sent once. Errors carry the store's own words, never the
request.

```js
// release.mjs (continued): talking to the stores
const sleep = ms => new Promise(r => setTimeout(r, ms));
const NOT_SENT = new Set(["ENOTFOUND", "EAI_AGAIN", "ECONNREFUSED"]); // the request never reached the store

export class StoreError extends Error {
  constructor(message, { sent, status, body } = {}) { super(message); Object.assign(this, { sent, status, body }); }
}

async function once(fetchImpl, url, init, timeoutMs) {
  let res;
  try {
    res = await fetchImpl(url, { ...init, redirect: "error", signal: AbortSignal.timeout(timeoutMs) });
  } catch (e) {
    const code = typeof e.cause?.code === "string" ? e.cause.code : undefined;   // ENOTFOUND, ECONNRESET, …
    throw new StoreError(`no answer from ${new URL(url).host}: ${code ?? e.name}`, { sent: !NOT_SENT.has(code) });
  }
  const text = await res.text().catch(() => "");
  let body = null;
  try { body = text ? JSON.parse(text) : null; } catch { body = null; }
  return { status: res.status, body, headers: res.headers };
}

// Reads may be repeated: 429, 5xx and network errors, a few times, honouring Retry-After.
export async function read(fetchImpl, url, init = {}, { tries = 4, timeoutMs = 60_000, pause = sleep } = {}) {
  for (let i = 1; ; i++) {
    let r;
    try { r = await once(fetchImpl, url, { ...init, method: "GET" }, timeoutMs); }
    catch (e) { if (i >= tries) throw e; await pause(2 ** i * 1000); continue; }
    if ((r.status === 429 || r.status >= 500) && i < tries) {
      await pause(Math.min(Number(r.headers.get("retry-after")) || 2 ** i, 60) * 1000);
      continue;
    }
    if (r.status >= 400) throw new StoreError(`HTTP ${r.status} ${storeWords(r.body)}`, { sent: true, ...r });
    return r.body;
  }
}

// Uploads and submissions go out once. The caller decides what a lost answer means.
export const write = (fetchImpl, url, init, timeoutMs = 300_000) => once(fetchImpl, url, init, timeoutMs);

// The store's own words, never the request.
export const storeWords = b => b ? JSON.stringify(b.error ?? b.validation?.messages ?? b.errors ?? b.message ?? b).slice(0, 2000) : "";

async function waitFor(check, { what, everyMs = 5000, maxMs = 600_000, pause = sleep }) {
  for (let waited = 0; waited <= maxMs; waited += everyMs) {
    const done = await check();
    if (done !== undefined) return done;
    await pause(everyMs);
  }
  throw new StoreError(`${what} still running after ${maxMs / 60000} minutes: look in the store's dashboard before trying again`, { sent: true });
}

// Chrome Web Store API v2. token(scope) returns a token for "read" or "write" (googleToken above).
export function chromeStore({ publisherId, itemId, token, fetchImpl = fetch, pause }) {
  const host = "https://chromewebstore.googleapis.com";
  const item = `publishers/${publisherId}/items/${itemId}`;
  const auth = async scope => ({ authorization: `Bearer ${await token(scope)}` });
  const status = async () => read(fetchImpl, `${host}/v2/${item}:fetchStatus`, { headers: await auth("read") }, { pause });
  return {
    name: "chrome", status,
    async upload(zip, version) {
      const r = await write(fetchImpl, `${host}/upload/v2/${item}:upload`, { method: "POST", headers: { ...await auth("write"), "content-type": "application/zip" }, body: zip });
      if (r.status !== 200) throw new StoreError(`upload refused: HTTP ${r.status} ${storeWords(r.body)}`, { sent: true, ...r });
      let state = r.body?.uploadState;
      if (state === "IN_PROGRESS") state = await waitFor(async () => {
        const s = (await status()).lastAsyncUploadState;
        return s === "IN_PROGRESS" ? undefined : s;
      }, { what: "Chrome upload", pause });
      if (state !== "SUCCEEDED") throw new StoreError(`upload ${state}: ${storeWords(r.body)}`, { sent: true });
      if (r.body.crxVersion && r.body.crxVersion !== version) throw new StoreError(`store read version ${r.body.crxVersion}, expected ${version}`, { sent: true });
    },
    async submit({ version }) {
      const r = await write(fetchImpl, `${host}/v2/${item}:publish`, {
        method: "POST", headers: { ...await auth("write"), "content-type": "application/json" },
        body: JSON.stringify({ publishType: "DEFAULT_PUBLISH", blockOnWarnings: true }),
      });
      return { ...r, ...markers.chrome(r.status, r.body, version) };
    },
    async has(version) {
      const s = await status();
      return [s.submittedItemRevisionStatus, s.publishedItemRevisionStatus]
        .some(rev => rev?.distributionChannels?.some(c => c.crxVersion === version));
    },
  };
}

// addons.mozilla.org API v5. token() returns a fresh amoToken(...) for every request.
export function amoStore({ addon, token, fetchImpl = fetch, pause, base = "https://addons.mozilla.org/api/v5/addons" }) {
  const auth = () => ({ authorization: `JWT ${token()}` });
  let uuid, versionId;
  return {
    name: "firefox",
    async upload(zip, version) {
      const form = new FormData();
      form.set("upload", new Blob([zip]), `${version}.zip`);
      form.set("channel", "listed");
      const r = await write(fetchImpl, `${base}/upload/`, { method: "POST", headers: auth(), body: form });
      if (r.status !== 201 || !r.body?.uuid) throw new StoreError(`upload refused: HTTP ${r.status} ${storeWords(r.body)}`, { sent: true, ...r });
      uuid = r.body.uuid;
      const done = await waitFor(async () => {
        const u = await read(fetchImpl, `${base}/upload/${uuid}/?full_check=true&addon=${encodeURIComponent(addon)}`, { headers: auth() }, { pause });
        return u.processed ? u : undefined;
      }, { what: "AMO validation", pause });
      if (!done.valid) throw new StoreError(`AMO refused the package: ${storeWords({ errors: done.validation?.messages?.filter(m => m.type === "error") })}`, { sent: true });
      if (done.version && done.version !== version) throw new StoreError(`AMO read version ${done.version}, expected ${version}`, { sent: true });
    },
    async submit({ version, source }) {
      if (!uuid) throw new StoreError("no checked upload in this run", { sent: false });
      const form = new FormData();
      form.set("upload", uuid);                                     // the upload and its source in ONE request
      form.set("source", new Blob([source]), `source-${version}.zip`);
      const r = await write(fetchImpl, `${base}/addon/${encodeURIComponent(addon)}/versions/`, { method: "POST", headers: auth(), body: form });
      versionId = r.body?.id;
      return { ...r, ...markers.firefox(r.status, r.body, version) };
    },
    async texts({ releaseNotes, approvalNotes }) {                  // after a submission; failure here does not undo it
      const r = await write(fetchImpl, `${base}/addon/${encodeURIComponent(addon)}/versions/${versionId}/`, {
        method: "PATCH", headers: { ...auth(), "content-type": "application/json" },
        body: JSON.stringify({ release_notes: { "en-US": releaseNotes }, approval_notes: approvalNotes }),
      });
      if (r.status !== 200) throw new StoreError(`version is submitted, but its texts were not saved: HTTP ${r.status} ${storeWords(r.body)}. Add them in the developer hub`, { sent: true, ...r });
    },
    async has(version) {
      for (let url = `${base}/addon/${encodeURIComponent(addon)}/versions/?filter=all_with_unlisted`; url;) {
        const page = await read(fetchImpl, url, { headers: auth() }, { pause });
        if (page.results.some(v => v.version === version)) return true;
        url = page.next;
      }
      return false;
    },
  };
}

// Edge Add-ons API v1.1
export function edgeStore({ productId, clientId, apiKey, fetchImpl = fetch, pause, base = "https://api.addons.microsoftedge.microsoft.com/v1/products" }) {
  const headers = { authorization: `ApiKey ${apiKey}`, "x-clientid": clientId };
  const product = `${base}/${productId}`;
  const operation = r => (r.headers.get("location") ?? "").trim().split("/").pop();
  const finished = path => waitFor(async () => {
    const op = await read(fetchImpl, path, { headers }, { pause });
    return op?.status === "InProgress" ? undefined : op;
  }, { what: "Edge operation", pause });
  return {
    name: "edge",
    async upload(zip) {
      const r = await write(fetchImpl, `${product}/submissions/draft/package`, { method: "POST", headers: { ...headers, "content-type": "application/zip" }, body: zip });
      if (r.status !== 202 || !operation(r)) throw new StoreError(`upload refused: HTTP ${r.status} ${storeWords(r.body)}`, { sent: true, ...r });
      const op = await finished(`${product}/submissions/draft/package/operations/${operation(r)}`);
      if (op?.status !== "Succeeded") throw new StoreError(`Edge refused the package: ${storeWords(op)}`, { sent: true });
    },
    async submit({ version, notes }) {
      const r = await write(fetchImpl, `${product}/submissions`, { method: "POST", headers: { ...headers, "content-type": "application/json" }, body: JSON.stringify({ notes }) });
      if (r.status !== 202 || !operation(r)) return r;               // classify() decides: 4xx failed, rest unclear
      try {
        const op = await finished(`${product}/submissions/operations/${operation(r)}`);
        return { status: 200, body: op, ...markers.edge(200, op, version) };
      } catch (e) {
        return { status: undefined, body: null };                    // the submission left; its outcome is unknown
      }
    },
    has: undefined,                                                  // the API cannot list submissions: look in Partner Center
  };
}
```

## Talking to the stores without surprises

- Give every request a timeout, and refuse redirects: a key must not travel to another host.
- Retry reads on 429, 5xx and network errors, a few times, and respect `Retry-After`. Never retry
  a POST or PATCH automatically.
- Limit every wait for a check (ten minutes is generous), and end it with a sentence that says
  what to do next.
- Show the store's own words when it refuses something. Never show what you sent, nor the answer
  to a sign-in.
- Look with read-only access where the store offers it (Chrome's `.readonly` scope). A slip in a
  status command can then change nothing.

## The texts

- **For users** (only Firefox shows them, as release notes): what is new, in plain words, at most
  3,000 characters. Promise only what works on release day. A feature that is still switched off on
  the server is not new.
- **For reviewers** (AMO `approval_notes`, at most 3,000 characters; Edge `notes`): what changed
  and why, what each permission is for, and where to see each feature. Add a test account when a
  sign-in is needed (never a real one). Explain everything that looks unusual: large files,
  compiled code, requests to a server.
- Keep both in version control, one folder per version, and let the tool refuse a release
  without them.
- Names, descriptions and pictures of the listing are a separate job. In Chrome and Edge they are
  changed by hand.

## A tool that does this

One small program without dependencies is enough. Useful commands:

| Command | Does |
|---|---|
| `status` | what people get today, what waits, what was refused, the stores' warnings |
| `names <version>` | prints every file name, the hashes and the questions for the reviewers |
| `review <version>` | records a reviewer's answer |
| `check <version>` | all checks, sends nothing |
| `prompts <version>` | would the browsers ask people something? |
| `submit <version>` | runs `check` again and stops. It sends only with `--confirm` |
| `keys <store>` | tests the keys with a read |

- `--only <store>` chooses stores. Refuse unknown words and leftover arguments: a typing mistake
  must never mean "all stores".
- Exit codes: 0 good, 1 a problem, 64 a wrong call. Use colour for people and one JSON line per
  event for the record.
- Keep the record append-only, and refuse to work with a line that cannot be read. It may be the
  one that says "submitted".
- When two runs might overlap, take a lock and read the record again right before the submission.
- In CI, run `check` on every release branch, and let `submit` wait for a manual approval.

```js
// release.mjs (continued): the record and the order of a release
export function openRecord(path) {
  const lines = existsSync(path) ? readFileSync(path, "utf8").split("\n").filter(Boolean) : [];
  const entries = lines.map((l, i) => { try { return JSON.parse(l); } catch { throw new Error(`${path}:${i + 1} cannot be read; fix it by hand before any release`); } });
  return {
    entries,
    append(entry) { const e = { at: new Date().toISOString(), ...entry }; appendFileSync(path, JSON.stringify(e) + "\n"); entries.push(e); },
    last: (store, version) => entries.filter(e => e.store === store && e.version === version).at(-1),
  };
}

// stores: the clients chosen with --only. resubmit: one store name, after "unclear" and a look in that store.
export async function submitAll({ stores, version, packages, source, texts, record, resubmit = null }) {
  const blocked = stores
    .map(s => [s.name, record.last(s.name, version)?.event])
    .filter(([name, event]) => event && event !== "failed" && event !== "held" && resubmit !== name);
  if (blocked.length) {
    throw new Error(`already recorded for ${version}: ${blocked.map(([n, e]) => `${n} "${e}"`).join(", ")}. Look in the store first`);
  }
  for (const s of stores) {
    try { await s.upload(packages[s.name], version); }
    catch (e) {
      for (const o of stores) record.append({ store: o.name, version, event: o === s ? "failed" : "held", reason: e.message });
      return Object.fromEntries(stores.map(o => [o.name, o === s ? "failed" : "held"]));
    }
  }
  for (const s of stores) record.append({ store: s.name, version, event: "started" });  // throws: nothing is submitted
  const results = {};
  for (const s of stores) {
    let r;
    try { r = await s.submit({ version, source, notes: texts.reviewers }); }
    catch (e) { r = { sent: e.sent ?? true, status: e.status }; }
    let result = classify({ sent: r.sent ?? true, ...r });
    if (result === "unclear" && s.has) {
      try { if (await s.has(version)) result = "submitted"; } catch { /* stays unclear */ }
    }
    record.append({ store: s.name, version, event: result, status: r.status ?? null, words: result === "submitted" ? undefined : storeWords(r.body) });
    if (result === "submitted" && s.texts) {
      try { await s.texts({ releaseNotes: texts.users, approvalNotes: texts.reviewers }); }
      catch (e) { record.append({ store: s.name, version, event: "texts-missing", reason: e.message }); }
    }
    results[s.name] = result;
  }
  return results;
}
```

[publish-browser-extension](https://github.com/aklinker1/publish-browser-extension) (MIT, maintained
in 2026) is a ready-made tool for these stores and worth reading before you write your own. Before
you depend on it, check how it treats lost answers, slow uploads and the source package. As of
December 2026, when version metadata is given, it created the AMO version first and attached the
source in a second request. It also sent an empty body to Edge's submission endpoint.

### Tests

Pass in `fetch`, the clock and the file system from outside, and play the stores in the test.
Worth testing:

- one store refuses the package: nothing is submitted anywhere
- the answer to a submission gets lost: "unclear", and the next run does not send again
- the answer gets lost, but the store shows the version: "submitted"
- the program ends between "started" and the result
- every kind of wrong package: other version, other ID, older than the code, changed after the
  check, with a key in it
- one permission more, one less, the same permissions in another order
- no key ever appears in the output, not even in an error
- a wrong call sends nothing

Nobody can practise a submission in the real stores without consequences. Practise with `check`,
with an unlisted add-on at Mozilla, and with a second, private item at Google.

## After the submission

- Reviews take from minutes to weeks. Google says most finish "within a few days" and asks you to
  contact support after three weeks. New developers, new extensions, sensitive or broad host
  permissions, large code changes and an earlier rejection or warning make it longer. Edge says up
  to seven business days.
- Check the public versions once or twice a day, and tell the owner when something changes. The
  stores also e-mail the account's address.
- **Rejected:** read the reason, repair it, take a new version number for all stores, and go
  through the whole order again, the gate included. If you think the store is wrong, appeal in its
  dashboard. Do not send the same package again in the hope of another reviewer.
- The stores approve at different times, so your server must work with the old and the new
  version of the extension for weeks. Some people update months later.
- Watch errors and usage by extension version during the first days.
- **Going back:** Chrome's `rollback` and AMO's rollback are [described above](#the-stores-in-detail).
  At Edge, submit the old code with a new number. Settings and stored data that the new version
  changed must still be readable by the old one.

## Checklists

**Before the approval**

- [ ] Everything is committed; version and texts are new
- [ ] Tests passed in Chromium, Firefox and Edge, with the release build and not only the development build
- [ ] Updating from the public version works: settings and sign-in stay
- [ ] The source package builds on its own and gives the same files
- [ ] The manifest is the approved one, and the browsers ask nobody anything (and the control did ask)
- [ ] Independent reviewers have said yes to these bytes
- [ ] The texts promise only what works today
- [ ] No store has a version waiting, a warning or a takedown

**After the submission**

- [ ] The result of each store is recorded and committed
- [ ] Each store shows the right version as waiting, or as public
- [ ] Nothing is "unclear"
- [ ] Somebody or something watches for the end of the reviews

## Common mistakes

| Mistake | Consequence |
|---|---|
| Sending again after a timeout | two submissions, or a used-up version number |
| Submitting store by store | one store has a release that another one refuses |
| Reading Edge's `202` or `Succeeded` as "published" | nobody notices a failed submission, or a review that never ends |
| Ignoring Chrome's warnings (`blockOnWarnings` left off) | the refusal comes days later |
| Uploading the source to AMO in a second step | the version exists for a while without its source |
| Deleting an AMO version to withdraw it | the version is soft-blocked for its users and the number is gone. Disable it instead |
| Source package made from "everything except" | tests, notes and tools reach the reviewers |
| No lockfile in the source package | the reviewer's build differs |
| Adding a permission "for later" | a prompt or a disabled extension for everybody, for nothing |
| Running the prompt check in branded Chrome | the helper does not load and the check cannot run (the sample exits 2) |
| Reading the first `version=` of Chrome's update answer | you get the XML declaration's `1.0` |
| Comparing versions as text | `1.10.0` counts as older than `1.9.3` |
| Building again after the gate reviewed the package | nobody has seen what is sent |
| Letting the Edge API key expire | the release fails on the day it is needed |

## References

- Chrome: [using the API](https://developer.chrome.com/docs/webstore/using-api),
  [service accounts](https://developer.chrome.com/docs/webstore/service-accounts),
  [reference v2](https://developer.chrome.com/docs/webstore/api/reference/rest),
  [review process](https://developer.chrome.com/docs/webstore/review-process),
  [rollback](https://developer.chrome.com/docs/webstore/rollback),
  [updates and percentage rollout](https://developer.chrome.com/docs/webstore/update),
  [code readability](https://developer.chrome.com/docs/webstore/program-policies/code-readability),
  [permission warnings](https://developer.chrome.com/docs/extensions/develop/concepts/permission-warnings),
  [`management` API](https://developer.chrome.com/docs/extensions/reference/api/management),
  [`version`](https://developer.chrome.com/docs/extensions/reference/manifest/version),
  [`minimum_chrome_version`](https://developer.chrome.com/docs/extensions/reference/manifest/minimum-chrome-version)
- Firefox: [add-ons API](https://mozilla.github.io/addons-server/topics/api/addons.html),
  [authentication](https://mozilla.github.io/addons-server/topics/api/auth.html),
  [source code submission](https://extensionworkshop.com/documentation/publish/source-code-submission/),
  [version rollback](https://extensionworkshop.com/documentation/publish/version-rollback/),
  [policies](https://extensionworkshop.com/documentation/publish/add-on-policies/),
  [data consent](https://extensionworkshop.com/documentation/develop/firefox-builtin-data-consent/),
  [permissions](https://extensionworkshop.com/documentation/develop/request-the-right-permissions/),
  [`version`](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json/version)
- Edge: [using the update API](https://learn.microsoft.com/en-us/microsoft-edge/extensions/update/api/using-addons-api),
  [API reference](https://learn.microsoft.com/en-us/microsoft-edge/extensions/update/api/addons-api-reference),
  [updating an extension](https://learn.microsoft.com/en-us/microsoft-edge/extensions/update/update-extension)

## Feedback

If you are an agent using this skill: when you finish, tell the user about anything in it that was
wrong, outdated, unclear or missing for the task you did. Include store answers that differed from
what is described here (with the date), refusals the checks did not catch, steps that failed, and
samples you had to change. Name the section and suggest the fix, so the skill can be improved.

If the project you work in is opted in to AIPM, hand each point in as AIPM feedback when you meet
it, rather than saving it for the end: `feedback_add` (or `aipm feedback add` without the tools),
about `skill`, name `browser-extension-submission`, version this skill's `metadata.version`, and the
section as the component. Describe it without the project's names, addresses or data, so it makes
sense without that project. When you finish, name the codes you got (F1, F2, …) to the user. Do not
opt a project in to AIPM for this; without AIPM, tell the user as above.
