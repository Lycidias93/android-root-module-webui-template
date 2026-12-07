# Android Root Module Standalone WebUI Template

A public foundation for Magisk-compatible root modules with a local browser
interface that works **without a companion app**. Supported embedded root-manager
hosts such as KsuWebUI can optionally bootstrap the same standalone loopback
session instead of acting as a second privileged API backend.

The module Action button starts a short-lived native server on `127.0.0.1`,
opens the default Android browser, exchanges a one-time bootstrap token for an
HttpOnly session cookie, and exposes only typed, allowlisted module operations.
An embedded KsuWebUI launch uses its host bridge only to start that same server
and then redirects the WebView to the authenticated loopback session.

## Foundation status

See [CHANGELOG.md](CHANGELOG.md) for the public stable delta and [Core synchronization](docs/CORE_SYNC.md) for consumer migration requirements.

`CORE_VERSION=0.7.2`

| Capability | Included |
|---|---|
| Magisk Action → default browser | Yes |
| KsuWebUI embedded launch → same standalone loopback session | Yes |
| Companion app, Termux, Python, CDN or cloud dependency | No |
| Loopback-only dynamic port | Yes |
| Token absent from server argv | Yes |
| One-time bootstrap → clean URL + HttpOnly cookie | Yes |
| Exact Host, loopback peer and same-origin mutation checks | Yes |
| Capability-driven settings and actions | Yes |
| Capability-driven read-only navigation | Yes |
| Adapter-defined Overview summary cards | Yes |
| Adapter-reported active/blocked action state | Yes, optional status convention |
| Preview-vs-apply action UX | Yes |
| Preview action → declared background apply job | Yes, optional `apply_job` |
| Bounded per-action result panel + read-only action labels | Yes |
| Bounded background jobs with status and output | Yes |
| Typed inventory views | Yes |
| Session-cached inventory switching + explicit live refresh | Yes |
| Mobile responsive inventory rows and touch navigation | Yes |
| Typed repeated-record/profile editor | Yes, optional v0.3 extension |
| Preview-bound whole-collection apply | Yes, optional v0.3 extension |
| Bounded schema-declared import/export | Yes, optional v0.3 extension |
| Secret/reference/credential export policy metadata | Yes |
| Startup mutation lock and stale-response guard | Yes |
| Global unsaved-area coordinator | Yes |
| Typed operation timeline + safe diagnostics | Yes |
| Bounded logs | Yes |
| ARM64 Android build | Yes |
| 32-bit/x86 builds | No; intentionally not advertised |
| WebUI boot dependency | No |

The v0.3 administration extension is opt-in. Modules that do not implement
`capabilities-v03` continue to use the same base v1 UI/API and do not show the
additional Profiles/Backup tabs.

Core v0.5 added the browser-session observability layer. Core v0.6 keeps the
server action allowlist unchanged and adds state-aware/mobile base-UI behavior:
optional adapter-reported active/blocked actions, explicit Preview vs Apply
wording, session-cached inventory switching with stale-response protection,
and responsive mobile inventory/navigation rendering. Core v0.6.1 adds a
bounded embedded-host bootstrap for KsuWebUI-style hosts while keeping every
privileged module operation on the existing loopback HTTP API. Core v0.6.2
hardens the normal Action-button browser launch by detaching the short-lived
loopback server from the launcher shell's stdin and SIGHUP lifetime, so Android
can finish opening the one-time bootstrap URL after `action.sh` returns. Core
v0.6.3 adds an optional `apply_job` action binding so a quick synchronous
Preview can use `/api/v1/action` while the productive Apply is started through
the already bounded background-job API instead of holding an HTTP response open.
Core v0.6.4 keeps the 15-minute idle shutdown but raises the launcher session
lifetime to one hour so the default 30-minute background-job window cannot
invalidate the browser session while the job is still legitimately running.
Long action output remains in a bounded Actions result panel, and safe read-only
actions use **Run check** rather than mutation wording. Base-v1, v0.3 and v0.4
consumers remain API-compatible when they omit optional state objects.

## Design goals

- Capability-driven tabs for read-only dashboards without empty settings/action views.
- Adapter-defined Overview summary cards with shared rendering and risk levels.
- Optional action-state reporting makes the current effective choice visible without moving domain authority into JavaScript.
- Dry-run is presented as **Preview only** and never visually confused with a productive Apply action.
- Safe actions that do not offer Preview are labeled **Run check**, not **Apply change**.
- Long action output stays in a bounded per-action result area; the global notice remains a short status surface.
- Inventory view switching should be instant after first load; explicit Refresh performs the live adapter read.
- Stale or out-of-order inventory responses must never replace the currently selected view.
- One coherent core for read-only dashboards, settings modules, diagnostics,
  inventories, long-running workflows and typed administration.
- Repeated records are edited as typed collections, never raw config or shell text.
- Import is preview-first, bounded and staged only in the private WebUI runtime.
- Generic export is secret-safe and cannot expose arbitrary device files.
- Module-specific shell or native logic remains authoritative.
- Normal authenticated UI JavaScript never constructs or executes arbitrary shell commands.
- The optional embedded-host bootstrap may construct only one fixed launcher command from a strictly validated installed-module path; no UI field, action name, payload or user text enters that command.
- State-dependent base mutations remain locked until status is ready and while
  a previous mutation is still completing.
- Stale overlapping status/log responses are prevented from replacing newer UI state.
- Session diagnostics record typed operation metadata and allowlisted redacted state,
  never arbitrary request payloads, shell commands, logs or job output.
- Global draft UX never pretends independent mutations are one atomic "save all" action.
- Every mutable value is validated in the server and again at the module/domain boundary.
- Runtime session/upload/preview files remain outside the replaceable module directory.
- Persistent configuration survives module updates under `/data/adb/<module-id>`.
- A broken WebUI cannot prevent boot or normal module operation.
- Credits and source provenance stay explicit.

## Runtime flow

```text
Module manager Action                         KsuWebUI module selection
        |                                              |
        v                                              v
module/action.sh                               embedded-host-bootstrap.js
        |                                              |
        |                                              +-- validates /data/adb/modules/<id>
        |                                              +-- invokes fixed launcher --print-url
        |                                              +-- redirects WebView to 127.0.0.1 bootstrap URL
        |                                              |
        +----------------------+-----------------------+
                               |
                               v
                    short-lived loopback server
                               |
                               +-- private /data/local/tmp/<module-id>-webui
                               +-- 0600 one-time token file
                               +-- listens on 127.0.0.1:0
                               +-- consumes /bootstrap?token=<one-time-token>
                               +-- sets bounded HttpOnly SameSite=Lax cookie
                               +-- redirects to clean /
                               +-- serves offline UI and typed /api/v1 endpoints
                               +-- optionally exposes v0.3 typed collection/import/export endpoints
                               |
                               v
                    module/bin/module-control
                               |
                               +-- capabilities
                               +-- status
                               +-- config-get / config-apply
                               +-- log
                               +-- action-file
                               +-- job-run
                               +-- inventory
                               +-- optional capabilities-v03
                               +-- optional collection-get / collection-preview / collection-apply
                               +-- optional import-preview / import-apply / export
```

The server invokes `module-control` with an argument array. It never evaluates
shell text supplied by the browser. KsuWebUI is used only for the initial fixed
launcher handoff; after redirect the WebUI uses the same authenticated HTTP path
as the normal browser launch.

## Repository layout

```text
CORE_VERSION                     Version of the reusable core
core/manifest.txt                Files managed by core synchronization
module/action.sh                 Secure browser/embedded-host launcher
module/bin/module-control        Example module-owned base adapter
module/config/*.default          Packaged defaults only
module/webroot/embedded-host-bootstrap.js  Bounded KsuWebUI bootstrap redirect
module/webroot/                  Generic capability-driven UI + observability + optional extensions
server/cmd/webui-server/         Native loopback server and tests
scripts/sync-core.sh             Plan/apply core updates to another repo
scripts/verify.sh                Policy, syntax, unit and integration checks
scripts/webui-release-audit.py   Pre-release HTTP/static-route contract audit
docs/                            API, architecture, migration, security and release-audit policy
third_party/licenses/            Retained licenses for imported third-party code
```

## Create a module

1. Use **Use this template** on GitHub.
2. Edit `module/module.prop`.
3. Replace the example implementation in `module/bin/module-control`.
4. Keep its `capabilities` document aligned with implemented base operations.
5. Optionally report current `status.action_state` so stateful actions are marked active/blocked in the shared UI.
6. If typed collections/import/export are needed, implement `capabilities-v03`
   and only the declared extension operations.
7. Replace example defaults in `module/config/module.conf.default`.
8. Keep the generic UI; extend module semantics through the adapter rather than
   forking browser shell/path behavior.
9. Run:

```text
./scripts/verify.sh
./scripts/build.sh
```

The installable ZIP and `build-manifest.json` are written to `dist/`. The
manifest records SHA-256 and size without publishing a per-ZIP `.sha256`
sidecar.

## Release audit

Any release candidate that changes HTTP handling, WebUI, WebUI Core/server/static assets, embedded-host bootstrap, API/schema behavior, or a WebUI-backed module adapter must additionally pass the candidate-bound release audit before publication:

```text
./scripts/verify.sh
python3 scripts/webui-release-audit.py
./scripts/build.sh
```

The exact installed candidate must then pass the consumer repository's device WebUI audit, including HTTP reachability of every shipped page-referenced asset and a safe Settings `GET -> POST -> GET/effective-state` round-trip when config is enabled. Package/install/postboot verification by itself is not full WebUI functional acceptance. See [RELEASE_AUDIT.md](docs/RELEASE_AUDIT.md).

## Module adapter boundary

Base operations:

```text
module-control capabilities
module-control status
module-control config-get
module-control config-apply <server-created-request-file>
module-control log <validated-line-count>
module-control action-file <declared-action> <server-created-request-file>
module-control job-run <declared-job>
module-control inventory <declared-inventory>
```

Optional v0.3 extension operations:

```text
module-control capabilities-v03
module-control collection-get <declared-collection>
module-control collection-preview <declared-collection> <private-request-file>
module-control collection-apply <declared-collection> <private-request-file>
module-control import-preview <declared-import> <private-upload-file>
module-control import-apply <declared-import> <private-upload-file> <private-request-file>
module-control export <declared-export>
```

The core owns authentication, private staging, byte/field bounds and preview
binding. The adapter owns domain validation, persistent backup, atomic commit,
effective-state verification and rollback. A module must reject files outside
the expected private runtime paths and never turn typed fields into arbitrary
shell/config channels.

See [API contract](docs/API_CONTRACT.md),
[import/export contract](docs/IMPORT_EXPORT_CONTRACT_V1.md), and
[module migration guide](docs/MIGRATION_GUIDE.md).

## Background jobs

The server owns job identity and lifecycle:

- at most a configured number of concurrent jobs;
- fixed module-declared job names;
- context timeout;
- bounded stdout and stderr;
- explicit `queued`, `running`, `success`, or `failed` state;
- no false percentage progress;
- the idle shutdown waits for active jobs;
- the default launcher session lifetime is one hour, exceeding the default
  30-minute job timeout so an ordinary long job cannot outlive its browser session.

Expensive diagnostics, scans or backup generation can therefore run without
holding an HTTP request open. Import preview/apply itself remains a separate
preview-bound transaction contract rather than a generic background shell job.

## Reusing the core in existing projects

A generated project can periodically import reviewed core updates:

```text
./scripts/sync-core.sh /path/to/module-repository
./scripts/sync-core.sh --apply /path/to/module-repository
```

The target must be a clean Git worktree. The script copies only files listed in
`core/manifest.txt` and writes `webui.lock`. It does not overwrite
`module-control`, `module.prop`, module services or module documentation.

Consumer release candidates must pin a concrete template commit/core version;
do not consume floating `main` silently.

See [core synchronization](docs/CORE_SYNC.md).

## Recommended migration order

1. Read-only status/log modules.
2. Small settings and control modules.
3. Modules with scans, diagnostics or other jobs.
4. Typed inventories and repeated-record/profile administration.
5. Secret-safe configuration import/export with preview and rollback.
6. Restore, destructive actions and high-risk tuning only after dry-run,
   readiness and exact-confirmation contracts are proven.

The specific patterns extracted from existing Lycidias93 projects are recorded
in [PATTERN_LIBRARY.md](docs/PATTERN_LIBRARY.md).

## Security invariants

A contribution must not:

- bind to `0.0.0.0`, Wi-Fi, mobile, Tailscale or another network interface;
- put bootstrap or session secrets in server argv;
- turn a root-manager bridge into a generic command or API transport;
- add a generic command, raw SSH-config editor or unrestricted path endpoint;
- let an uploaded filename choose a device path;
- bypass exact Origin checks for mutations;
- expose private-key bytes, tokens or credential material through generic export;
- package live config, logs, session state or private values;
- make the WebUI start at boot;
- fetch scripts, fonts, analytics or UI dependencies from the network;
- claim unsupported ABIs.

Review [SECURITY_MODEL.md](docs/SECURITY_MODEL.md) before extending the core.

## Credits and provenance

The foundation combines clean implementations of ideas from public Android
root-module projects and first-party patterns from existing Lycidias93 modules.
GPL-licensed projects may be listed only as design references when no code or
assets are imported. Attribution and pinned commits are in
[CREDITS.md](CREDITS.md), [UPSTREAMS.md](UPSTREAMS.md), `NOTICE`, and retained
license files where applicable.

No upstream project is represented as endorsing this template.

## License

Original project code is MIT-licensed. Third-party notices remain under their
respective retained license files.

## Core v0.4 typed async extension

Core v0.4 keeps the base v1 and v0.3 contracts backward compatible and adds an opt-in `capabilities-v04` extension for workflows that need typed parameters without exposing an arbitrary command or path channel.

Reusable primitives:

- typed parameterized background jobs staged through private request files;
- active-job dedupe on declared identity fields;
- collection-backed reference parameters;
- inventory-bound operations that re-resolve a selected identity before launch;
- visibility-aware bounded polling without fake percentage progress;
- one shared status timeout for HTTP status and server self-test.

Modules that do not implement `capabilities-v04` continue to use the existing UI/API unchanged. See [Core v0.4 contract](docs/ROADMAP_V0_4.md).

## Core v0.5 observability layer

Core v0.5 keeps the base-v1, v0.3 and v0.4 server/adapter contracts unchanged and adds generic browser-session UX:

- one global indicator for unsaved Settings, Profiles and Import drafts;
- a bounded typed API operation timeline with result and duration;
- a Diagnostics tab with safe, redacted snapshots of selected API state;
- copyable diagnostics with no request bodies, query parameters, shell commands, logs or job output;
- local discard through page reload instead of a cross-transaction "save all" action.

See [Core v0.5 contract](docs/ROADMAP_V0_5.md).

## Core v0.6 state-aware mobile UX

Core v0.6 keeps all existing typed server mutation contracts and adds reusable browser behavior for stateful root-module controls:

- optional `status.action_state.active` marks declared actions as currently effective;
- optional `status.action_state.blocked` gives display-safe dependency reasons while the server/module remain authoritative;
- dry-run controls are labeled **Preview only**, and the action button explicitly says Preview, Apply, or Reapply;
- loaded inventory views are cached for the browser session and switched without another root adapter invocation;
- an explicit **Refresh view** performs the live inventory read;
- request sequencing prevents stale inventory results from replacing the selected view;
- base job polling is single-flight and pauses while the document is hidden;
- operation errors no longer mark the whole local session disconnected unless the session itself is invalid;
- mobile inventory rows wrap long values and tabs avoid smooth-centering/visible scrollbars.

The status convention is optional. Consumers that do not report `action_state` keep the same action capability contract and simply omit active/blocked highlighting.

## Core v0.6.5 Action SIGHUP survival correction

Core v0.6.5 closes the remaining standalone Action lifetime race discovered on an Android root-manager execution surface. Core v0.6.2 detached the server with `nohup`/inherited `SIGHUP=ignore`, but the Go server then subscribed to `SIGHUP` with `signal.Notify`, which re-enabled delivery and shut the server down when the Action shell disappeared. The server now handles `SIGINT`/`SIGTERM` for explicit shutdown while intentionally inheriting the launcher's ignored `SIGHUP` disposition. Integration verification starts the server with the same detach contract, sends `SIGHUP`, and requires the listener/health endpoint to remain alive.

Consumers that use standalone Action browser launch must pin the exact Core v0.6.5 template commit, rebuild their candidate, and repeat exact-device Action-button verification. The HTTP/session/authentication surface is unchanged.

## Core v0.6.4 session/job lifetime alignment

Core v0.6.4 keeps the HTTP API and authentication mechanism unchanged. The
launcher now uses a one-hour default session lifetime while preserving the
15-minute idle shutdown and 30-minute default background-job timeout. This
prevents the default authenticated browser session from expiring halfway through
a valid long-running job while keeping the loopback server explicitly
user-triggered and idle-bounded. Consumer-specific overrides remain explicit.

## Core v0.6.3 action-to-job apply handoff

Core v0.6.3 keeps existing action and job endpoints backward compatible and adds
one optional base-capability field: `apply_job`. A declared action may use it
only when the action supports dry-run, does not use base-action confirmation,
the named background job is declared, Jobs are enabled, and action/job risks
match.

With that binding, Preview stays a synchronous `POST /api/v1/action`, while
unchecking Preview starts the declared `POST /api/v1/jobs` operation. The action
button follows the matching job's queued/running state and the normal Jobs view
owns lifecycle and output. Direct non-preview calls to the action endpoint are
rejected for bound actions, so a caller cannot bypass the bounded job path.

## Core v0.6.2 Action browser lifetime hardening

Core v0.6.2 keeps the v0.6.1 API, authentication and embedded-host behavior
unchanged. The normal module Action launcher now starts the loopback server with
closed stdin and SIGHUP-safe detachment before it hands the bootstrap URL to the
default browser. This removes the race where the Action shell could finish and
the server disappear before the browser reached `127.0.0.1`.

The launcher reports `server_detach=hup_safe` in verify, print-url and normal
open modes. The server remains loopback-only, idle-bounded and explicitly
user-triggered; no boot service or permanent listener is introduced.

## Core v0.6.1 embedded-host bootstrap

Core v0.6.1 keeps the typed API and standalone-server security model unchanged
while adding compatibility with KsuWebUI-style embedded module hosts:

- `embedded-host-bootstrap.js` detects the fixed `mui.kernelsu.org` asset host and
  the host-provided KernelSU-compatible bridge;
- the bridge is used only to invoke the installed module's fixed launcher with
  `--print-url`;
- the launcher returns a one-time `127.0.0.1` bootstrap URL without opening the
  external browser;
- the WebView validates and follows that URL, after which the ordinary HttpOnly
  session and same-origin typed API apply;
- temporary `/api/v1/*` requests against the asset host are held during the
  redirect instead of surfacing misleading static-file `404 Not Found` errors;
- long action output stays in the bounded Actions result panel while the global
  notice shows only a short status;
- safe read-only actions use **Run check** instead of **Apply change**;
- no settings, actions, jobs, inventory or arbitrary shell input are transported
  through the root-manager bridge.

This lets the default-browser Action path and compatible embedded WebUI hosts
coexist without maintaining two privileged backends.

## Core v0.6.6 Android boolean request parsing correction

Core v0.6.6 makes adapter JSON boolean parsing portable to Android/Toybox `sed`. The previous example used GNU-style BRE alternation (`\|`), which can yield an empty `dry_run` value on Android and incorrectly fall through to a productive action. The example adapter now extracts a bounded scalar token and validates it with a shell `case`, so `dry_run=true` remains non-mutating on Android. A dedicated regression runs the adapter behind an Android-like `sed` compatibility shim and requires persistent config to remain byte-identical.

Consumers with module-owned adapters must update their own boolean parser; `module/bin/module-control` remains deliberately outside `core/manifest.txt`. Rebuild and repeat exact-device WebUI release acceptance after syncing Core v0.6.6.


## Core v0.6.7 native mobile scrolling and unobtrusive dirty-state UX

Core v0.6.7 removes the fixed global Review/Discard dirty-state toolbar and the focused-control `scrollIntoView()` helper. Dirty scopes remain session-local, are still visible in Diagnostics, clear only after authoritative successful requests, and continue to protect unsaved drafts with the browser `beforeunload` guard. Settings/Profile/Import keep their own transaction-specific controls; the core no longer overlays module controls with a second global action surface.

Mobile field focus is left to the browser/WebView instead of being re-centered by core JavaScript when the visual viewport changes. Consumers must sync the complete v0.6.7 core manifest and repeat exact-device browser acceptance, including real checkbox edit -> Save -> authoritative reload and focus/keyboard behavior through the same root-manager launch path used by users.

## Core v0.7.0 standardized notifications

Core v0.7.0 adds an opt-in `notifications` capability. The first standardized provider is `ntfy`. Consumers declare lifecycle events; the server exposes authenticated secret-safe status and same-origin test endpoints, and the shared UI renders a Notifications panel.

The status schema intentionally has no endpoint/topic/token value fields. `module/lib/ntfy.sh` supplies allowlisted private-config loading, endpoint resolution and bounded non-fatal delivery so consumers can reuse an existing private ntfy configuration without duplicating secrets.


## Core v0.7.1 Android Action PID identity portability

Core v0.7.1 replaces the Action launcher's NUL-translation pipeline in `is_our_pid()` with a direct fixed-string read of `/proc/<pid>/cmdline`. On the measured Android/Magisk shell, the previous `tr '\\000' ... | grep` pipeline could remain blocked while checking a PID, preventing `action.sh --print-url` from returning even after the loopback server stopped.

The direct `grep -Fq` check is bounded by the finite procfs cmdline file, preserves executable identity validation, and is covered by the shared integration regression plus exact-device consumer acceptance.

## Core v0.7.2 visibility-safe inventories

Core v0.7.2 invalidates in-flight inventory reads and stale cache entries across browser visibility changes. Resuming the browser refreshes the active inventory; older responses cannot overwrite current UI state. The typed loopback API and bootstrap-only embedded-host boundary remain unchanged.
