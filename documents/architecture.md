# Architecture

Chosen: **Arch4 + UI3 + window Option 4.**

```
                    ┌────────────────────────────────────────────┐
                    │ WO (Go, single binary, user-launched)      │
                    │  - tree model, logic, session restore      │
                    │  - SQLite storage, backups, export         │
                    │  - HTTP + WebSocket server on loopback     │
                    │  - embedded HTML UI (go:embed)             │
                    └───────▲───────────────▲──────────────▲─────┘
             WebSocket      │               │ HTTP         │ HTTP
     (events, snapshots,    │               │ (UI)         │ (UI)
      commands)             │               │              │
┌───────────────────────────┴───┐   ┌───────┴──────────┐  ┌┴─────────────────────────┐
│ Extension (per browser        │   │ Side panel       │  │ WO's own window:          │
│ profile, TypeScript)          │   │ wrapper page     │  │ chrome --app=<url>        │
│  - forwards tab/window events │   │ (iframe of WO UI)│  │ --user-data-dir=<WO dir>  │
│  - executes WO commands       │   │                  │  │ (only when no browser     │
│  - buffers while WO absent    │   │                  │  │  is running, or errors)   │
└───────────────────────────────┘   └──────────────────┘  └───────────────────────────┘
          inside the user's browser profile(s)              separate Chrome instance
```

## Decisions

| # | Decision |
|---|---|
| D1 | **Arch4.** WO is a user-launched app — not a background or systemd service — and is the user's gateway into the browser. WO launches the browser as an independent (detached) process. A thin extension in each browser profile connects back to WO over a loopback WebSocket. |
| D2 | **UI3.** One HTML UI, served by WO. While a browser runs, it is shown in the browser's side panel (an iframe inside the extension's wrapper page). When no browser is running, WO either quits or opens its own window, per configuration. |
| D3 | **Window Option 4.** WO's own window is `chrome --app=<loopback URL> --user-data-dir=<WO's own folder>`. No GUI toolkit. The UI is embedded in the WO binary with `go:embed`. |
| D4 | **Languages.** Go for WO. TypeScript/JavaScript for the extension and the UI. |
| D5 | **Platforms.** Linux first. Tool and library choices must also support Windows. macOS is not a goal. Mobile is out of scope (mobile Chrome has no extensions). |
| D6 | **Backup.** One-way, local. WO writes backup files to a user-chosen folder; the user syncs that folder with whatever tool they like. No cloud APIs in WO. |
| D7 | **Profiles.** Each WO profile is a distinct tree. WO tracks browser profiles (browser + extension install ID). When an unknown browser profile connects, the user is asked to attach it to an existing WO profile or create a new one. |
| D8 | **Browser-agnostic.** The extension targets Chromium-family browsers and Firefox via the WebExtensions API. |
| D9 | **Extension distribution.** Unpacked during development. Unlisted Chrome Web Store listing / unlisted AMO signing when needed. The extension ID is fixed (manifest `key` / `gecko.id`). |
| D10 | **Session restore is owned exclusively by WO.** Browsers are configured to open a New Tab page at startup. See [behavior.md](behavior.md#session-restore). |
| D11 | **Storage.** SQLite (pure-Go driver) holding current state plus a change log, with periodic compaction. See [storage-and-data.md](storage-and-data.md). |
| D12 | **Port.** A configurable port, with the same default in WO and the extension. Default value TBD. Loopback only. |

## Components

### WO (Go)
- Owns the tree structure, WO profiles, the mapping of browser profiles to WO profiles, and all business logic.
- Launches browsers (detached) and its own `--app` window.
- Serves the HTML UI and the extension's WebSocket on loopback.
- Stores data in SQLite; writes backups; exports JSON; imports Tabs Outliner HTML exports.
- Single-instance: a second launch (or a `walrus://weboutliner/...` URL) is handed to the running instance.
- Registers the `walrus://` URL scheme handler (see [behavior.md](behavior.md#url-scheme)).

### Extension (TypeScript, one per browser profile)
- Forwards tab and window events; sends full snapshots on connect.
- Executes WO's commands (open, close, move, focus) and reports actual results, including new browser IDs.
- Holds only: install client ID, connection settings (port), and a transient event buffer.
- Provides the side panel wrapper page (iframe of WO's UI, plus the "not connected" view).
- Shows the "WO missing" popup window and `!` badge.
- Expected to change rarely.

### UI (HTML/TypeScript, embedded in WO)
- Talks only to WO; never to extension or browser APIs.
- Runs in the side panel iframe (one per browser window) and in WO's own window. All are WO clients receiving pushed updates.

## Lifecycles

- **Normal start:** user starts WO → WO starts listening → WO launches the browser profile(s) for the WO profile (with a wake-up URL) → extension connects → WO restores "open at startup" nodes.
- **Browser already running when WO starts:** WO launches with a wake-up URL (`/hello?n=<nonce>`) so the extension wakes and connects immediately; the wake-up tab (and window, if created only for it) is closed by the extension.
- **Browser started without WO:** extension buffers events, shows popup + badge, retries. "Open at startup" is not applied.
- **Browser closes:** WO detects it (connection closed, grace period, process check excluding WO's own `--user-data-dir`; a browser with zero windows counts as closed). Temporary nodes from that session move to Lost and Found. WO then quits or shows its own window, per configuration.
- **WO quits while browser runs:** browser keeps running (detached launch). Extension buffers and shows the badge.
- **Errors:** WO may open its own window while a browser runs, only to report connection errors.
