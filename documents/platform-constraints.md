# Platform constraints

Browser and OS limits the design relies on or works around. Recheck these when
upgrading targets; browsers change.

## Browser extensions

- **Side panel cannot open itself.** `sidePanel.open()` (and Firefox's
  `sidebarAction.open()`) requires a user gesture: a click on the toolbar icon or
  a keyboard shortcut registered via `commands`. Each browser window has its own
  side panel. Whether Chrome reliably restores an open side panel after restart is
  untested.
- **MV3 service worker lifetime.** Chrome stops idle service workers (~30 s). An
  open WebSocket keeps it alive (Chrome 116+); an open native-messaging port does
  too (Chrome 105+). While disconnected, retries rely on `chrome.alarms`
  (30-second minimum) or on new browser events waking the worker.
- **No profile identity API.** No WebExtensions API returns a profile's name or
  directory. `identity.getProfileUserInfo` only works when signed in. Hence the
  install client ID and the launch-nonce binding (see [behavior.md](behavior.md#profiles)).
- **Browser detection.** Firefox: `runtime.getBrowserInfo()`. Chromium family:
  `navigator.userAgentData.brands`. Brave reports as Chrome; detect via
  `navigator.brave`.
- **Favicons.** Extensions read favicons via Chrome's `_favicon/` URL (with the
  `favicon` permission). Pages outside the extension can't, so the extension
  sends them to WO.
- **Extension install.** Branded Chrome removed the `--load-extension` launch flag
  (Chrome 137), so WO cannot inject the extension at launch; it must be installed
  in each profile (unpacked in developer mode, or from the store).
- **Firefox signing.** Release Firefox only installs signed extensions; use
  unlisted AMO signing for personal use.
- **Self-hosted extensions on Windows** only install on organisation-managed
  machines; the store is the realistic route there.
- **Browser startup setting.** No API to change "On startup"; WO can only detect
  a browser-restored session and warn.
- **Crash restore.** Chrome's "Restore pages?" prompt appears after a crash
  regardless of the startup setting.
- **Quit events.** Chrome does not reliably send per-tab close events when it
  quits, and WO cannot distinguish a crash from a normal quit (hence Lost and
  Found).
- **Reserved keys.** Pages (including the side panel) cannot override
  browser-reserved shortcuts (Ctrl+W, Ctrl+T, Ctrl+N).
- **Tab-strip drags** are handled internally by the browser and cannot be dropped
  into web content or another app. Links and selected text can be.

## WO's own window (Option 4)

- Requires a Chromium-family browser (Chrome, Chromium, Edge). Firefox has no
  `--app` mode. Browser path is configurable; fall back to a normal tab in the
  default browser.
- Uses its own `--user-data-dir`, without the extension. Pass
  `--no-first-run --no-default-browser-check`.
- May group with Chrome in the taskbar (`--class` on Linux; fiddlier on Windows).
- WO's "browser running" check must ignore this instance.

## Operating system

- **Wayland focus.** Apps generally can't raise another app's window without an
  activation token. Avoided by design: WO's window only exists when no browser is
  running (except error display). Windows has similar foreground-window rules.
- **Detached launch.** Linux: `setsid` / new process group. Windows:
  `DETACHED_PROCESS`.
- **URL scheme registration.** Linux: `.desktop` file with
  `x-scheme-handler/walrus`. Windows: registry under `HKCU\Software\Classes\walrus`.
  One handler per scheme.
- **Single instance.** Lock file / socket on Linux; named mutex / pipe on Windows.
- **Browser already running.** Launching `google-chrome` hands off to the running
  instance and exits immediately; `--profile-directory` still routes to the right
  profile.
