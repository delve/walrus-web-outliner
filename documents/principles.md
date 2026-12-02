# Principles

These constrain all implementation work. Changing one is an architecture decision.

## Ownership and data

**P1 — WO owns structure; the browser owns live state.**
WO is the source of truth for the tree's structure. The browser is the source of
truth for live tab state (URL, title, loading state, history). The extension
carries out WO's commands and reports what actually happened, including the new
IDs the browser assigned.

**P2 — Local-first, user-owned data.**
Data lives in local files the user controls. It survives loss of the browser,
the browser profile or the extension. It can always be exported to an open,
human-readable format.

## Extension

**P3 — The extension is thin.**
It forwards events, executes commands and hosts the UI wrapper page. Its only
state is its install ID, its connection settings and a transient event buffer.
It should rarely change (each store update waits for review).

**P4 — The extension expects WO to be absent.**
It buffers events, retries the connection, signals that WO is missing (popup +
badge), and sends a full snapshot when it reconnects.

**P5 — Snapshots for correctness, events for speed.**
A full snapshot on connect is the basis for reconciliation. Events keep WO up to
date in between. Commands are safe to repeat (idempotent).

## UI

**P6 — The UI never depends on the extension.**
The UI talks only to WO. Favicons, titles and everything else it shows come from
WO (the extension sends them; WO stores them). This is required because WO's
own window runs in a Chrome instance without the extension.

**P7 — All navigation goes through WO.**
Links in the UI (e.g. in notes, or `target=_blank`) are never opened by the
window they were clicked in. The UI asks WO to open them in the correct browser
profile, launching it if needed.

**P8 — The UI ships inside WO.**
The UI is embedded in the WO binary, so their versions always match.

## Interfaces and processes

**P9 — Every boundary with independent versions on each side is versioned.**
- Extension ↔ WO handshake carries: protocol version, extension version, browser
  name and version, install client ID, and a capability list (e.g. side panel vs
  sidebar, tab groups, tab discard). WO only sends commands a client supports.
- Data and backup files carry a format version; WO upgrades old data at startup
  and can restore older backups.
- The UI reloads itself if, on reconnect, WO's version has changed.
- Extension ↔ browser (WebExtensions API) is not ours to version: declare a
  minimum browser version in the manifest and feature-detect at runtime.

**P10 — Many clients.**
WO serves any number of extension clients and UI clients, and pushes updates to
all of them.

**P11 — Independent lifecycles.**
- WO launches browsers detached; quitting WO never closes a browser.
- One instance of WO runs at a time.
- "Browser running" = a client is connected, confirmed by a process check that
  ignores WO's own `--user-data-dir`. A browser with zero windows counts as closed.
- A dropped connection only counts as the browser closing after a grace period.

## Security and upkeep

**P12 — Loopback server security.**
- Listen on loopback only (`127.0.0.1`, `::1`).
- Check the `Host` header (DNS rebinding).
- Check the `Origin` of the extension WebSocket (`chrome-extension://<id>` /
  `moz-extension://<id>`).
- UI clients authenticate with a one-time code (in the launch URL or handed to the
  wrapper page) that WO exchanges for a session cookie. No long-lived tokens in URLs.
- No state changes on plain GET requests.

**P13 — Low maintenance is a design goal.**
Prefer stable standard libraries, few dependencies, one binary and one rendering
engine (Chromium). Avoid native/cgo dependencies where a pure-Go option exists.
