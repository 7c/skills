# Skills

Generic, self-contained agent skills. Each skill is a single `SKILL.md` that holds everything,
code samples included, inside `<category>/<skill-name>/`.

Conventions every skill follows:

- No personal data, credentials, or hints at specific services or infrastructure.
- Neutral about where secrets are stored: that is the user's and the project's decision.
- Validated before it is added, and extended where it was thin.
- Code samples are examples: agents write in the project's own language.
- Ends with a **Feedback** section asking agents to report issues and gaps, so the skill improves;
  in projects opted in to AIPM, agents hand it in as AIPM feedback about the skill.
- Carries `metadata.version` (MAJOR.MINOR.PATCH), `metadata.updated` (date of the last change) and
  `metadata.tags` in its frontmatter; the version is bumped on every change.
- When it covers several versions of its subject, names them in its description and has a
  **Versions** section: how to tell which version you have, which versions are covered and how each
  was checked, and the differences, marked where they happen.
- States its scope near the top. Its instructions bind only that scope, never the project it is
  used in, and the user's request and the project's own instructions take precedence.

## Index

### AI media

| Skill | What it does | Tags |
|---|---|---|
| [ideogram-api](ai-media/ideogram-api/SKILL.md) | Use the Ideogram API v2 for images, edits, upscaling, video, SVG and 3D without surprise charges: endpoint layout, which endpoints are sync, async or either, polling and signed webhooks, `dry_run` quotes, safety outcomes and billing, mask colours, Precise Edit size limits, rate limits, retries without paying twice, v1 migration | ideogram, image-generation, image-editing, inpainting, upscaling, video-generation, generative-ai, rest-api, openapi, async-jobs, webhooks, ed25519 |

### App distribution

| Skill | What it does | Tags |
|---|---|---|
| [app-store-connect-api](app-distribution/app-store-connect-api/SKILL.md) | Ship iOS and macOS apps through the App Store Connect API: ES256 tokens, upload with `xcodebuild`, store version, build, export compliance, What's New, review submission, release, TestFlight testers; the owner approves every decision | app-store-connect, apple, ios, macos, testflight, app-review, release, jwt, xcodebuild |
| [browser-extension-submission](app-distribution/browser-extension-submission/SKILL.md) | Submit new versions of an extension to the Chrome Web Store (API v2), Firefox Add-ons (AMO v5) and Edge Add-ons (v1.1) without sending the wrong files, sending twice or losing users to a permission prompt: one-time access, Mozilla's source package, package checks, an independent review of the contents, asking the browsers which changes prompt, upload to all then submit to all, unclear results, review and rollback; tested samples | browser-extensions, chrome-web-store, firefox-add-ons, amo, edge-add-ons, manifest-v3, release-automation, ci, permissions, source-code-review, jwt, oauth |

### Cloud infrastructure

| Skill | What it does | Tags |
|---|---|---|
| [worldstream-cloud-api](cloud-infrastructure/worldstream-cloud-api/SKILL.md) | Work with the Worldstream Cloud API safely: least-privilege keys and IP allowlist, cost estimates before creating, the owner's OK for costly or destructive calls, async polling, one-time secrets, per-endpoint pagination; VPS, network edge, object storage, dedicated servers, DNS | worldstream, cloud, iaas, vps, dedicated-servers, bare-metal, firewalls, load-balancers, object-storage, s3, dns, pricing, rest-api, openapi |

### Design

| Skill | What it does | Tags |
|---|---|---|
| [product-icons](design/product-icons/SKILL.md) | Choose, match, audit, fix or draw SVG product icons that fit the host set: reuse first, effective stroke math, Lucide, Heroicons, Radix, Phosphor, Material Symbols and SF Symbols conventions, transparent cutouts, scoped ids, optimizer pitfalls, light, dark and forced-colors checks, accessibility; audit and contact-sheet scripts | icons, svg, iconography, lucide, heroicons, radix-icons, phosphor, material-symbols, sf-symbols, svgo, design-systems, accessibility, dark-mode, forced-colors, rtl |

### Desktop

| Skill | What it does | Tags |
|---|---|---|
| [zero-native](desktop/zero-native/SKILL.md) | Build, run, debug and package zero-native 0.2.0 and 0.3.0 apps (Zig shell around the system WebView or CEF): CLI on PATH, framework path, `window.zero` bridge permissions, shortcuts and zoom, logs, signing. Not for its successor Native SDK | zero-native, zig, desktop, webview, wkwebview, webkitgtk, webview2, cef, javascript-bridge, packaging, macos |

### Observability

| Skill | What it does | Tags |
|---|---|---|
| [browser-ux-rum](observability/browser-ux-rum/SKILL.md) | Privacy-preserving Real User Monitoring for any web app: a collector on the browser's own APIs that starts after load (TTFB, FCP, LCP, CLS in session windows, INP), one beacon per sampled page view, a sampling rate changed without a deploy, strict ingest, a 0–100 UX score on Lighthouse's curve math, percentiles over raw samples, an optional console with milestones and before/after comparison; tested in Chromium, Firefox and WebKit | rum, web-vitals, core-web-vitals, lcp, cls, inp, ttfb, lighthouse, performance, telemetry, sampling, privacy, percentiles, dashboards, observability |
| [bugsink-error-tracking](observability/bugsink-error-tracking/SKILL.md) | Manage a self-hosted Bugsink through its canonical API: teams, projects, DSNs, retention and alerts, issue triage, events and releases; send test events and wire Sentry SDKs | bugsink, sentry, error-tracking, crash-reporting, dsn, issues, releases, rest-api, observability |
| [grafana-dashboards-as-code](observability/grafana-dashboards-as-code/SKILL.md) | Generate Grafana dashboards from code on a Grafana shared by several apps: test every query, push into the app's own namespace with a guard against edits made elsewhere; PromQL patterns and how to judge a change | grafana, prometheus, promql, dashboards, dashboards-as-code, annotations, observability |
| [graylog-go-gelf](observability/graylog-go-gelf/SKILL.md) | Send a Go service's logs to Graylog as GELF over UDP or TCP, as JSON lines or searchable fields through a `log/slog` handler, without a Graylog outage blocking or crashing the service; inputs, pipelines and searches on the Graylog side | graylog, gelf, go, golang, logging, slog, structured-logging, opensearch, observability |
| [status-cli](observability/status-cli/SKILL.md) | Report ok/warn/fail health checks through the `status` daemon and CLI: report fields and the shared packet budget, a dry daemon for testing, a preview-first scheduled check, delivery diagnosis, configuration and install gotchas | status-cli, monitoring, health-checks, alerting, daemon, unix-socket, cron, run-parts, systemd, bash, observability |
