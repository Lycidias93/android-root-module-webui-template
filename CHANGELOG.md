# Changelog

## v0.7.2 — changes since v0.6.1

- Fixed standalone Action launches that could lose the loopback server when the launcher exits or receive SIGHUP, and fixed an Android PID identity check that could hang before browser startup.
- Improved mobile action feedback and kept the authenticated session available for long-running background jobs: the default session lifetime is one hour, with a 15-minute idle timeout and 30-minute default job timeout.
- Added optional Preview-to-background-Apply bindings for long-running actions without blocking the browser request.
- Fixed Android/Toybox boolean parsing in the example adapter so a dry-run cannot accidentally fall through to a productive action. Existing module-owned adapters must adopt the portable parser independently.
- Removed the fixed global Review/Discard toolbar and custom focus scrolling. Mobile inputs use native browser focus behavior; per-editor saving, dirty-state Diagnostics and unsaved-change protection remain available.
- Added opt-in standardized ntfy notifications with a shared Notifications panel, secret-safe status and test operations, and bounded non-fatal delivery.
- Fixed stale inventory responses after browser visibility changes. Returning to the browser refreshes the selected inventory and prevents pre-hide responses from replacing current state.

## v0.6.1

- Added optional KsuWebUI-style embedded launch into the same authenticated loopback session as the standalone Action browser.
- Improved startup readiness and retained the typed API and optional administration extensions.

## Compatibility

This is a reusable source foundation, not an update to every consuming module. Consumers pin the exact Core revision, sync the complete manifest, retain their own typed adapters and repeat candidate-bound acceptance before distributing an updated module. Notifications remain opt-in. The embedded host is a bootstrap transport, not a general privileged file, package-manager or shell API.
