# Options considered

## Architecture (ArchN)

| Option | Description | Outcome |
|---|---|---|
| **Arch0** | Pure Chrome extension: service worker + IndexedDB + extension-page UI. | **Rejected.** Little benefit over continuing to use Tabs Outliner. Data lost with the extension/profile; MV3 service worker makes state handling awkward; restart tab-matching is guesswork. |
| **Arch1** | Firefox extension (same layout as Arch0). `sessions.setTabValue` survives restarts; persistent background page; native sidebar. | **Rejected.** A browser-agnostic solution is preferred over Firefox-only. |
| **Arch2** | Desktop app controlling Chrome via the debugging protocol (CDP), no extension. | **Rejected.** Chrome 136+ ignores the debugging flag on the default profile; exposes the browser to any local process; limited window/tab-group information. |
| **Arch3** | Thin extension + desktop app started by Chrome via native messaging (`connectNative`). | **Viable, not chosen.** Simpler (no "WO missing" case), but Chrome owns WO's process lifetime, WO can't be the gateway into the browser, and WO can't show a window after Chrome closes. Needs per-browser host registration; Flatpak/Snap browsers often can't launch hosts. |
| **Arch4** | User-launched desktop app (WO) that launches the browser; thin extension connects back over a loopback WebSocket. | **Chosen.** |

## UI placement (UIN)

| Option | Description | Outcome |
|---|---|---|
| **UI1** | Native UI in WO's own window. | **Rejected.** Wayland (and Windows) focus restrictions break "click node → focus tab"; second UI technology to maintain. |
| **UI2** | WO serves HTML; shown only in the browser (side panel / tab). | **Rejected alone.** Nothing to see when no browser is running. |
| **UI3** | One HTML UI: side panel while a browser runs; WO's own window when none does. | **Chosen.** |

## WO window technology (Option N)

| Option | Description | Outcome |
|---|---|---|
| **Option 1** | Electron for everything; WO core in Node. | **Rejected.** Not Go; highest dependency churn (Electron majors every 8 weeks, native module rebuilds). |
| **Option 2** | Go core + minimal Electron shell. | **Rejected.** Two programs to release; ~150–250 MB; Electron upkeep. |
| **Option 3** | Go + Wails (system web view: WebKitGTK / WebView2). | **Rejected.** WebKitGTK as an extra rendering engine and distro version split; dependence on Wails' long-term health. |
| **Option 4** | Go core; window is `chrome --app=... --user-data-dir=...`. | **Chosen.** Lowest maintenance; one binary; Chromium only. Costs are cosmetic. |

## Other

| Topic | Considered | Outcome |
|---|---|---|
| Cloud backup | Google Drive API integration | **Replaced** by local backups to a user-synced folder. |
| Session restore | Let the browser restore and match tabs | **Rejected.** WO owns restore. |
| Browser-restored tabs | Match against recently closed nodes by URL/time | **Rejected.** Always treated as new tabs. |
| Storage | Log in memory, flattened to disk | **Rejected** in favour of SQLite snapshot + change log. |
| Disconnected icon click | Icon click launches WO while disconnected (Option A) | **Rejected** in favour of the icon always opening the side panel, with a Launch button when disconnected (Option B). |
| Save | Suspend (discard) instead of close | **Rejected.** Save closes the tab. |
