---
name: zero-native
description: Build, run, debug and package desktop apps made with zero-native 0.2.0 or 0.3.0, the Zig desktop shell that hosts a web frontend in the system WebView (WKWebView, WebKitGTK, WebView2) or bundled Chromium (CEF). Use when working on an app with an app.zon manifest and the `zero-native` CLI, e.g. build or package failures, the `window.zero` JavaScript bridge and its permission errors, keyboard shortcuts and zoom, logs and app data, signing. Not for its successor Native SDK (0.4 and later); 0.1.x was not checked.
metadata:
  version: "2.1.0"
  updated: "2027-01-01"
  tags: "zero-native, zig, desktop, webview, wkwebview, webkitgtk, webview2, cef, javascript-bridge, packaging, macos"
---

# zero-native: building and debugging apps

zero-native (github.com/vercel-labs/zero-native, Apache-2.0) is a Zig desktop shell that hosts a
web UI in the platform WebView (WKWebView on macOS, WebKitGTK on Linux, WebView2 on Windows) or
in bundled Chromium through CEF. These notes cover the behaviour you only find by trying or by
reading the source.

**Checked against v0.3.0**, the last release under the zero-native name: every claim was compared
with the source at that tag, and the framework, the CLI and a scaffolded Vite app were built and
packaged on macOS (Apple Silicon) with Zig 0.16.0. Where 0.2.0 behaves differently, it is said (see [Versions](#versions)).
Statements about Linux and Windows come from the source only; they were not run.

> **Language note.** A zero-native app is Zig (framework, runner and `main.zig`) plus a web
> frontend. Zig snippets follow the framework's API at 0.3.0 with Zig 0.16 and must stay Zig. The
> JavaScript snippets are examples: write the frontend in whatever language and framework it
> already uses.

## Scope

These instructions apply only to developing, building, debugging and packaging a zero-native app
and to the framework code it builds against. The user's request and the host project's own
instructions (its README, AGENTS.md, CLAUDE.md or contributing rules) take precedence: where they
conflict, follow them and mention the conflict in your feedback. Nothing here asks you to change
anything outside that scope: no agent or tool settings, instruction files, unrelated code or
credentials.

## Versions

Check which version you have first:

```bash
zero-native version            # or: the "version" in the app's framework package.json
```

| Version | Status | Checked | What differs |
|---|---|---|---|
| 0.4.0 and later | not covered | | Renamed **Native SDK**: npm `@native-sdk/cli`, `native` command, `app.json`, `packages/core` and `packages/native-sdk`. This skill does not apply |
| 0.3.0 | current | Built, run and packaged on macOS; Linux and Windows read in the source | Everything below describes this version |
| 0.2.0 | covered | Read in the source and changelog at the tag; not run | [Keyboard shortcuts](#keyboard-shortcuts-zoom-and-reload) are built into the macOS host; Windows refuses [child WebViews with the bridge](#built-in-bridge-commands-are-off-by-default) |
| 0.1.0 – 0.1.9 | not covered | Not checked | Treat every step here as unverified and check it against the source at your tag |

zero-native, up to 0.3.0, means an `app.zon` manifest, the `zero-native` CLI and the npm package
`zero-native`. 0.3.0 was the last release under that name.

The CLI also ships the project's own agent guides for exactly its version:
`zero-native skills list`, then `zero-native skills get core` (and `automation`). Read them as
reference when you need depth beyond these notes.

## Two things share the name

- **The framework**: the runtime, platform hosts, build helpers and tooling. In the public repo
  it sits at the root (`build.zig`, `src/`, `tools/`, `docs/`).
- **The npm package** `zero-native` (`packages/zero-native/` in the repo): a launcher
  (`bin/zero-native.js`) that runs a prebuilt native CLI binary for the host OS, plus a copy of
  the framework `src/` and the bundled skills, which `prepack` copies in. Versions are kept in sync
  by a script.

An app does not use the Zig package manager to find the framework: its `build.zig` points at a
framework directory on disk (see [How the app finds the framework](#how-the-app-finds-the-framework)).
Some app repos vendor a full framework checkout, for example under `packages/zero-native/`; then
that directory has its own `build.zig`, unlike the npm package.

## The CLI must be on PATH for `dev` and `package`

The generated `build.zig` shells out to a `zero-native` binary for three steps:

| Step | Runs | Needs the CLI |
|---|---|---|
| `zig build` | compiles the app into `zig-out/bin/<name>` | no |
| `zig build run` | installs and builds the frontend, then runs the app on `frontend/dist` | no |
| `zig build test` | app tests | no |
| `zig build dev` | `zero-native dev --manifest app.zon --binary …` (dev server plus shell) | **yes** |
| `zig build package` | `zero-native package …` | **yes** |
| Chromium with `cef.auto_install` | `zero-native cef install --dir …` | **yes** |

Without it, the step fails like this (Zig 0.16 output):

```
package
+- run zero-native failure
error: failed to spawn and capture stdio from zero-native: FileNotFound
```

Either install the CLI that matches the framework version:

```bash
npm install -g zero-native@0.3.0      # prebuilt binary; framework sources included
```

or build it from a framework checkout and put it on `PATH`:

```bash
(cd <framework-root> && zig build)    # builds zig-out/bin/zero-native and zig-out/lib/libzero-native.a
export PATH="<framework-root>/zig-out/bin:$PATH"
zig build package -Doptimize=ReleaseFast
```

`<framework-root>` is the directory that contains `src/root.zig` and a `build.zig`: the repo root
of a git checkout, or a vendored copy inside the app.

## How the app finds the framework

The generated `build.zig` starts with a path constant and builds the framework modules directly
from files under it (`.cwd_relative` paths such as `src/root.zig`). The app's `build.zig.zon` has
`.dependencies = .{}`.

```zig
const default_zero_native_path = "/absolute/path/to/framework";
```

- `zero-native init` writes the **absolute** path of the framework next to the CLI it was run
  with, for example the global npm package. The repo's own examples use `"../.."` instead.
- Moving or reinstalling that framework breaks the build with module-not-found errors. A global
  npm package moves whenever the Node.js install changes, for example a version-manager switch.
- Override without editing: `zig build -Dzero-native-path=/path/to/framework`. Pin the framework
  version the app was built with; the API changes between minor versions.

## Where each setting really takes effect

`app.zon` is read by the CLI and the build (validate, dev, package, bundle metadata, and the
manifest shortcuts that the generated runner embeds at compile time). The **running app's**
security, bridge policy and frontend source come from the options in `src/main.zig`, passed to
`runner.runWithOptions`. Several values therefore exist twice and must agree:

| Value | In `app.zon` (tooling, package) | In `src/main.zig` (runtime) |
|---|---|---|
| Bundle id | `.id`, becomes `CFBundleIdentifier` | `.bundle_id`, names the log and window-state directories |
| Allowed origins | `.security.navigation.allowed_origins` (validated) | `.security.navigation.allowed_origins` (**enforced**) |
| Frontend | `.frontend.dist`, `.entry`, `.spa_fallback` | `sourceFromEnv(…, .{ .dist, .entry })`; `spa_fallback` defaults to `true` |
| Permissions | `.permissions` (validated) | `.security.permissions` |
| Bridge command policies | `.bridge.commands` (documented, validated) | `.bridge` dispatcher policy and `.builtin_bridge` |
| Names, icon | `.name`, `.display_name`, `.icons` | `.app_name`, `.window_title`, `.icon_path` |

Run `zero-native validate` after every manifest change: it reports schema errors that `zig build`
turns into cryptic Zig errors.

## `app.zon` essentials

```zig
.{
    .id = "dev.example.myapp",            // reverse-DNS bundle id
    .name = "myapp",
    .display_name = "My App",
    .version = "0.1.0",
    .icons = .{ "assets/icon.icns" },
    .platforms = .{ "macos", "linux" },
    .permissions = .{},
    .capabilities = .{ "webview" },        // declarations only, see below
    .frontend = .{
        .dist = "frontend/dist",           // Next.js static export: "frontend/out"
        .entry = "index.html",
        .spa_fallback = true,
        .dev = .{
            .url = "http://127.0.0.1:5173/",
            .command = .{ "npm", "--prefix", "frontend", "run", "dev", "--", "--host", "127.0.0.1" },
            .ready_path = "/",
            .timeout_ms = 30000,
        },
    },
    .security = .{
        .navigation = .{
            .allowed_origins = .{ "zero://app", "zero://inline", "http://127.0.0.1:5173" },
            .external_links = .{ .action = "deny" },
        },
    },
    .web_engine = "system",               // "chromium" = CEF
    .cef = .{ .dir = "third_party/cef/macos", .auto_install = false },
    .windows = .{
        .{ .label = "main", .title = "My App", .width = 1280, .height = 820, .restore_state = true },
    },
}
```

- **The dev URL must be an allowed origin in `main.zig`**, where it is enforced; keep `app.zon` in
  step. The generated `main.zig` has a `dev_origins` constant with
  `zero://app`, `zero://inline` and the dev URL.
- `zero://app` is the origin the packaged frontend is served from. `zero://inline` is the
  framework's other built-in origin. Both are in the default allow-list.
- `external_links.action` is `"deny"` (default) or **`"open_system_browser"`**. Any other value,
  such as `"open"`, fails `zero-native validate` with "app.zon security policy is invalid".
- `restore_state` defaults to `true` and saves window frames to `windows.zon` in the app's state
  directory (see [Runtime data](#runtime-data-lives-outside-the-bundle)).
- `capabilities` are feature declarations recorded in the package manifest. They grant nothing.

## Built-in bridge commands are off by default

`window.zero` is injected into the main WebView at document start whether or not any command is
allowed. Child WebViews get it only when created with `bridge: true`.

- **0.2.0 (Windows):** the WebView2 host refuses a child WebView with `bridge: true`; the call fails
  with "This backend does not support bridge-enabled child WebViews yet". Create it without the
  bridge, or move to 0.3.0.

Its surface:

```js
window.zero.invoke(command, payload)   // Promise; rejects with an Error that has .code
window.zero.on(name, callback)         // returns an unsubscribe function
window.zero.off(name, callback)
window.zero.windows.{ create, list, focus, close }
window.zero.webviews.{ create, list, setFrame, navigate, setZoom, setLayer, close }
window.zero.dialogs.{ openFile, saveFile, showMessage }
```

Every event is also dispatched on `window` as a `CustomEvent` named `zero-native:<name>`, so
plain `addEventListener` works too.

The built-in commands (`zero-native.window.*`, `.webview.*`, `.dialog.*`) are denied unless
enabled. A denied call rejects with `code: "permission_denied"` and the message
`WebView API is not permitted`, `Window API is not permitted` or `Dialog API is not permitted`.
`capabilities` in `app.zon` do not change that. The rule, from `allowsBuiltinBridgeCommand` in
`src/runtime/root.zig`:

1. If `builtin_bridge.enabled` is true, only its policy decides: the command must be listed, its
   `origins` must contain the caller (an empty list allows every origin), and its `permissions`
   must be granted. When `security.permissions` is non-empty, it replaces the policy's own list.
2. Otherwise, with `js_window_api = true`, **window and WebView** commands are allowed for callers
   whose origin is in `allowed_origins`. If `security.permissions` is non-empty it must contain
   `"window"`. **Dialogs are never enabled this way**: they need the policy from point 1.

Both are fields of the generated runner's `RunOptions`, so set them in `main.zig`. You do not need
to edit `runner.zig`:

```zig
const dev_origins = [_][]const u8{ "zero://app", "zero://inline", "http://127.0.0.1:5173" };

// Option A: window and WebView commands for every allowed origin.
try runner.runWithOptions(app.app(), .{
    .app_name = "My App",
    .bundle_id = "dev.example.myapp",
    .js_window_api = true,
    .security = .{ .navigation = .{ .allowed_origins = &dev_origins } },
}, init);

// Option B: an explicit list, the only way to allow dialogs. List the origins every time.
const builtin_commands = [_]zero_native.BridgeCommandPolicy{
    .{ .name = "zero-native.dialog.openFile", .origins = &.{ "zero://app", "http://127.0.0.1:5173" } },
    .{ .name = "zero-native.webview.setZoom", .origins = &.{ "zero://app", "http://127.0.0.1:5173" } },
};
// … then pass .builtin_bridge = .{ .enabled = true, .commands = &builtin_commands }
```

App-defined commands go through the `BridgeDispatcher` passed as `.bridge`. Its policy works the
same way: the dispatcher must be enabled and the command listed. A command whose `origins` list is
empty is callable from **any** origin, including remote pages a WebView navigates to, so always
list origins.

Prefer the narrowest option that works. A frontend-only solution, like CSS zoom below, needs no
bridge permission at all.

## Keyboard shortcuts, zoom and reload

What the shell does with shortcuts changed in 0.3.0:

- **0.3.0:** nothing is built in. Declare shortcuts in `app.zon` (at most 64). The generated runner
  embeds them at compile time and delivers them to Zig as `Event.shortcut` and to JavaScript as a
  `zero-native:shortcut` event with
  `detail = { id, command /* same as id */, key, windowId, modifiers }`.
- **0.2.0:** no `shortcuts` in `app.zon`. On macOS the AppKit host itself catches ⌘= / ⌘+ / ⌘- / ⌘0 /
  ⌘R (with Command, without Control or Option) and emits `zero-native:shortcut` with only
  `detail.command`, set to `zoom-in`, `zoom-out`, `zoom-reset` or `reload`.

```zig
// app.zon (0.3.0)
.shortcuts = .{
    .{ .id = "zoom-in", .key = "=", .modifiers = .{ "primary" } },   // primary = Cmd on macOS, Ctrl elsewhere
    .{ .id = "zoom-out", .key = "-", .modifiers = .{ "primary" } },
    .{ .id = "zoom-reset", .key = "0", .modifiers = .{ "primary" } },
    .{ .id = "reload", .key = "r", .modifiers = .{ "primary" } },
},
```

Use unshifted keys (`=`, not `+`). On macOS the host also matches ⌘+ when + is Shift-= on the
keyboard layout. Single characters and text-entry keys need at least one modifier. Linux Chromium
builds reject a non-empty shortcut list.

In both versions the shell only reports the shortcut: zooming and reloading are the app's job,
and without a handler ⌘R does nothing. A frontend-only handler that works in both versions, with
no bridge permission:

```js
const ZOOM_KEY = "app-zoom";
const ZOOM_MIN = 0.25, ZOOM_MAX = 5, ZOOM_STEP = 0.1;
let zoom = Number(localStorage.getItem(ZOOM_KEY)) || 1;

function applyZoom() {
  document.documentElement.style.zoom = String(zoom);   // CSS zoom; WebKit supports it
  localStorage.setItem(ZOOM_KEY, String(zoom));
}

window.addEventListener("zero-native:shortcut", (event) => {
  const action = event.detail.id ?? event.detail.command;  // 0.3.0 sends id; 0.2.0 sends command
  if (action === "reload") return location.reload();
  if (action === "zoom-reset") zoom = 1;
  else if (action === "zoom-in" || action === "zoom-out") {
    const step = action === "zoom-in" ? ZOOM_STEP : -ZOOM_STEP;
    zoom = Math.min(ZOOM_MAX, Math.max(ZOOM_MIN, Math.round((zoom + step) * 100) / 100));
  } else return;
  applyZoom();
});
applyZoom();
```

Native page zoom renders more crisply:
`window.zero.webviews.setZoom({ label: "main", zoom })` accepts `0.25` to `5.0` and needs the
permission from the previous section. Zooming the **main** WebView natively is implemented only on
macOS: the Linux and Windows hosts answer "This backend does not support zooming the main WebView
yet". Use CSS zoom there.

## Build steps and options

```bash
zig build                                 # compile only; does not touch the frontend
zig build run                             # npm install + frontend build, then run on frontend/dist
zig build dev                             # needs the CLI: dev server + shell on the dev URL
zig build package -Doptimize=ReleaseFast  # needs the CLI
zig build frontend-install | frontend-build | test
```

`-D` options of a generated app (from `zig build -h`):

| Option | Values and meaning |
|---|---|
| `-Dplatform` | `auto` (default), `null` (headless), `macos`, `linux`, `windows`; must match the target OS |
| `-Dweb-engine` | `system` or `chromium`; overrides `app.zon` |
| `-Dpackage-target` | `macos` (default), `windows`, `linux` |
| `-Dtrace` | `off`, `events` (default), `runtime`, `all`; see [Logs](#logs-and-tracing) |
| `-Ddebug-overlay` | prints backend, engine and trace mode at start |
| `-Dautomation` | starts the automation server (files under `.zig-cache/zero-native-automation`) for `zero-native automate` |
| `-Djs-bridge` | only exposes a `js_bridge` build option to app code; the framework itself ignores it |
| `-Dzero-native-path` | framework directory; overrides `default_zero_native_path` |
| `-Dcef-dir`, `-Dcef-auto-install` | Chromium runtime location and on-demand install |

**npm runs on every `run`, `dev` and `package`**, not just the first time: these steps run
`npm install --prefix frontend` (and `npm --prefix frontend run build` for `run` and `package`)
each time; after the first install it is quick. If a first build fails with Vite, React or Next
errors, the npm step is the place to look. Plain `zig build` never runs npm.

## Packaging and signing

`zig build package` writes `zig-out/package/<name>-0.1.0-<target>-<optimize>` with `.app` on macOS
and a plain directory for Linux and Windows. The **`0.1.0` is hard-coded in the generated
`build.zig`**, whatever `app.zon` says, while the bundle's `Info.plist` does take its version and
bundle id from `app.zon`. Edit that line in `build.zig` if file names must carry the real version.

- The `.app` contains the binary, `Contents/Resources/frontend` (the built `dist`), the icon and a
  package manifest. A scaffolded Vite app came to about 0.8 MB with the system WebView. Chromium
  builds also carry the CEF runtime, which adds far more (well over 100 MB; size not measured
  here).
- The generated `package` step does not sign (the CLI's default `--signing none`). Gatekeeper
  blocks such an app on other Macs. Locally, `xattr -dr com.apple.quarantine "My App.app"` lifts
  it. To distribute, run the CLI directly with `--signing identity --identity <name> --team-id
  <id> [--entitlements path]`, then notarize with `xcrun notarytool`. `zero-native doctor` checks
  that `codesign`, `notarytool` and `hdiutil` are available.
- Chromium (`web_engine = "chromium"`): the docs list it as supported for macOS builds. Runtimes
  live in `third_party/cef/<macos|linux|windows>/` (gitignored). Get them with
  `zero-native cef install --dir <dir>` (or `cef.auto_install = true`), or build them with
  `tools/cef/build-from-source.sh` from the framework repo. Use it only when you need rendering
  parity or features the system WebView lacks; the system engine is the default.

## Runtime data lives outside the bundle

Directories are named after the **bundle id passed in `main.zig`**:

| | macOS | Linux (source only) | Windows (source only) |
|---|---|---|---|
| Logs | `~/Library/Logs/<id>/zero-native.jsonl` | `$XDG_STATE_HOME/<id>/logs/` or `~/.local/state/<id>/logs/` | `%LOCALAPPDATA%\<id>\Logs\` |
| Window state | `~/Library/Application Support/<id>/State/windows.zon` | `~/.local/state/<id>/windows.zon` | `%LOCALAPPDATA%\<id>\State\windows.zon` |

A panic is written to `last-panic.txt` in the log directory. `ZERO_NATIVE_LOG_DIR` overrides the
log directory and `ZERO_NATIVE_LOG_FORMAT` the file format (JSON lines by default).

WebView storage (cookies, localStorage, IndexedDB) is not managed by zero-native: WKWebView uses
the default data store of the running process. The packaged app (with a bundle id) and an
unbundled `zig build run` binary therefore keep **separate** storage. That is a common reason for
"works in dev, not packaged". To reset an app, delete its log and state directories and its WebKit
data under `~/Library/WebKit/` and `~/Library/Caches/` for that bundle id. Those last locations are
macOS defaults and were not inspected here.

## Logs and tracing

- The console shows trace records as text on **stderr**. With the generated runner, `-Dtrace=events`
  (the default) and `all` both print every record; `runtime` prints only records whose name
  contains "runtime"; `off` prints none.
- The log file above receives **every** record as JSON lines, whatever `-Dtrace` says: the trace
  setting filters only the console. When the app is started from Finder the console is gone but the
  file still fills: `tail -f ~/Library/Logs/<id>/zero-native.jsonl`.

## `main.zig` shape

```zig
const std = @import("std");
const runner = @import("runner");
const zero_native = @import("zero-native");

pub const panic = std.debug.FullPanic(zero_native.debug.capturePanic);

const App = struct {
    env_map: *std.process.Environ.Map,

    fn app(self: *@This()) zero_native.App {
        return .{
            .context = self,
            .name = "myapp",
            .source = zero_native.frontend.productionSource(.{ .dist = "frontend/dist" }),
            .source_fn = source,
        };
    }

    fn source(context: *anyopaque) anyerror!zero_native.WebViewSource {
        const self: *@This() = @ptrCast(@alignCast(context));
        return zero_native.frontend.sourceFromEnv(self.env_map, .{
            .dist = "frontend/dist",
            .entry = "index.html",
        });
    }
};

const dev_origins = [_][]const u8{ "zero://app", "zero://inline", "http://127.0.0.1:5173" };

pub fn main(init: std.process.Init) !void {
    var app = App{ .env_map = init.environ_map };
    try runner.runWithOptions(app.app(), .{
        .app_name = "My App",
        .window_title = "My App",
        .bundle_id = "dev.example.myapp",
        .icon_path = "assets/icon.icns",
        .security = .{ .navigation = .{ .allowed_origins = &dev_origins } },
    }, init);
}
```

- `sourceFromEnv` serves the dev server when `ZERO_NATIVE_FRONTEND_URL` is set (`zero-native dev`
  sets it, with `ZERO_NATIVE_MODE=dev`) and the packaged `dist` otherwise. Keep it, so one binary
  works in both modes.
- `std.process.Init`, `std.process.Environ.Map` and `std.debug.FullPanic` are Zig 0.16 APIs. The
  framework requires Zig 0.16.0 (`minimum_zig_version`).
- `src/runner.zig` is generated into the app and belongs to it. Its `RunOptions` already expose
  `bridge`, `builtin_bridge`, `security`, `js_window_api` and (0.3.0) `shortcuts`.

## Frontend layout

- The frontend lives in `frontend/` (or wherever `frontend.dist` points). Scaffolds exist for
  `next`, `vite`, `react`, `svelte` and `vue` (`zero-native init <path> --frontend <name>`).
  Next.js builds as a static export to `frontend/out`.
- A `frontend` symlink to another repo is a valid way to ship one UI as a web app and a desktop
  app, but a broken link fails in confusing ways. Check `readlink frontend` resolves to a real
  directory.
- `spa_fallback` (default `true`) serves the entry page for unknown paths, so client-side routes
  survive a reload in the packaged app.

## CLI commands

| Command | Purpose |
|---|---|
| `init [path] --frontend <next\|vite\|react\|svelte\|vue>` | Scaffold an app (`--frontend` is required) |
| `dev [--manifest app.zon] --binary <path> [--url …] [--command …] [--timeout-ms …]` | Run the shell against a managed dev server |
| `doctor [--strict] [--manifest app.zon] …` | Check the host: Zig, WebView, log path, signing tools, CEF |
| `validate [app.zon]` | Validate the manifest |
| `package [--target …] [--signing none\|adhoc\|identity] …` | Package (called by `zig build package`) |
| `package-windows`, `package-linux`, `package-ios`, `package-android` | Platform artifact directories and host skeletons |
| `bundle-assets [app.zon] [assets] [output]` | Copy frontend assets into a build output |
| `cef install\|path\|doctor [--dir …]` | Manage the Chromium runtime |
| `automate <command>` | Talk to a running app built with `-Dautomation=true` |
| `skills list\|get <name>` | The project's own agent guides |
| `version` | Print the version |

## When things break

| Symptom | Likely cause |
|---|---|
| `run zero-native failure` / `FileNotFound` in `dev` or `package` | The CLI is not on `PATH`; see above |
| Module-not-found errors after moving things | `default_zero_native_path` points to a framework that moved or was reinstalled |
| `… API is not permitted` (`permission_denied`) from `window.zero.*` | Built-in commands not enabled in `main.zig`; dialogs need a `builtin_bridge` policy |
| Blank window in `zig build dev` | Dev URL missing from the allowed origins in `main.zig`, or the dev server did not become ready within `timeout_ms` |
| `app.zon security policy is invalid` | A wrong value, e.g. `external_links.action = "open"`; use `"open_system_browser"` |
| Shortcut events never fire (0.3.0) | Shortcuts are not declared in `app.zon`, or a key needs Shift; use the unshifted key |
| Shortcut events fire but nothing happens | The shell only reports them; the app must implement the action |
| Package name says `0.1.0` | Hard-coded in the generated `build.zig` |
| Packaged `.app` blocked on another Mac | Not signed: sign and notarize, or `xattr -dr com.apple.quarantine` locally |
| Works in dev, not packaged | Separate WebView storage, `dist` out of date, or a deep link without `spa_fallback` |
| First build slow, frontend errors | The npm install and build steps; run `zig build frontend-build` alone to see them |

## Not covered

- The bridge payload validation rules: read `src/bridge/root.zig` and `src/runtime/root.zig`.
- The automation protocol: `src/automation/`.
- The window-state file format: `src/window_state/`.
- iOS and Android hosts (`package-ios`, `package-android`, linking `libzero-native.a` through the C
  ABI).
- Linux and Windows behaviour was read from `src/platform/linux/` and `src/platform/windows/`,
  not run. The platform hosts are small; their source is the contract.

## Feedback

If you are an agent using this skill: when you finish, tell the user about anything in it that was
wrong, outdated, unclear or missing for the task you did. Include the zero-native version you
worked with, behaviour that differed (especially on Linux and Windows), steps that failed, gotchas
you hit that are not listed, and samples you had to change. Name the section and suggest the fix,
so the skill can be improved.

If the project you work in is opted in to AIPM, hand each point in as AIPM feedback when you meet
it, rather than saving it for the end: `feedback_add` (or `aipm feedback add` without the tools),
about `skill`, name `zero-native`, version this skill's `metadata.version`, and the section as the
component. Describe it without the project's names, addresses or data, so it makes sense without
that project. When you finish, name the codes you got (F1, F2, …) to the user. Do not opt a project
in to AIPM for this; without AIPM, tell the user as above.
