# Behaviour

## Node states

Applies to every node type. A tab with child tabs behaves the same as a window
with child tabs.

### States
- **Temporary** — the node exists because something was opened in the browser and
  nothing has been done to it in WO. Temporary nodes are removed when closed.
  They are only kept (in Lost and Found) when the session ends by disconnect.
- **Saved** — the user saved the node in WO. Saved nodes persist however they are
  closed, until deleted in WO.

There is no "unsave". The only way to remove a saved node is to delete it.

### What makes a node saved
- The **save** action in WO.
- **Naming** (renaming) a node in WO.
- **Notes and separators** are saved when created.
- **Moving** a node in WO does **not** save it.

### Inheritance and cascading
- A newly created node **inherits its parent's state** (a new tab in a saved
  window is saved; a tab opened from a saved tab is saved). This is a starting
  point to be revisited with use.
- **Actions cascade to children.** Saving a node saves its descendants. Naming a
  node saves it and its descendants. Deleting a node deletes its descendants
  (see the exception for notes and separators below, and
  [open-questions.md](open-questions.md)).
- Deleting an open node in WO also closes the tab/window in the browser — one
  click in WO is enough.

### Closing
- **Closing a temporary window** that contains saved nodes **saves the window**.
  Temporary nodes under it are removed.
- **Closing a temporary tab** that has saved child nodes **lifts** those saved
  children to the tab's level (they take its place in the tree, in order).
  Temporary children are removed.
- **Notes and separators are always lifted** when their parent is deleted,
  regardless of how tabs are treated.
- Closing a saved node leaves it in the tree as saved-and-closed.

### Nesting
Tabs are nested under the tab that opened them (opener). This is the "outline"
in outliner: a research trail stays a tree, not a flat list.

### Visual states
| State | Where it appears |
|---|---|
| Open + temporary | Main tree |
| Open + saved | Main tree — visually distinct from temporary |
| Closed + saved | Main tree — visually distinct from open |
| Closed + temporary | Lost and Found only; looks like open + temporary |

## Lost and Found

WO cannot reliably tell a browser crash from a normal quit, so every disconnect
is treated the same way:
- Temporary nodes from that session move to **Lost and Found**, a distinct tree
  shown alongside the main tree. The area must be visually distinct.
- The user can rescue nodes from it (by saving / moving them).
- Contents are cleared automatically (after the next normal session or N days —
  details TBD).

Closing individual tabs/windows during a session produces normal events, so the
closing rules above apply directly and nothing goes to Lost and Found.

## Session restore

WO owns session restore exclusively. Letting the browser restore would bring
back the tab-matching problem that the architecture avoids.
- Browsers are set to open a New Tab page at startup. WO cannot change this
  setting; the extension detects a browser-restored session (tabs other than a
  single New Tab page at startup) and the UI warns the user.
- **Tabs restored by the browser** (Chrome's crash "Restore pages?" prompt,
  Ctrl+Shift+T, History menu) are **always treated as new tabs**. No matching
  against previously closed nodes. Mirrors Tabs Outliner and needs no time-based
  heuristics.
- **"Open at startup" flag** on nodes: when WO launches a browser, nodes flagged
  this way are opened. Details TBD. Not applied to browsers started outside WO.

## Save means close

The save action that frees resources closes the tab (not suspend/discard). See
[open-questions.md](open-questions.md) for how this relates to "open + saved".

## Profiles

- Each WO profile is a separate tree; it can have one or more browser profiles
  attached.
- Each extension install generates a random client ID (in `storage.local`) and
  sends it in the handshake. That is the only identity available; no browser API
  exposes profile names.
- WO names a browser profile automatically the first time WO launches it: it
  launches with `--profile-directory=<dir>` (Chromium) / `-P <name>` (Firefox)
  plus a wake-up URL containing a nonce. The extension reports its client ID and
  the nonce; WO binds the ID to that profile and reads the display name from
  Chromium's `Local State` / Firefox's `profiles.ini`. The binding is stored.
- A profile that only ever connects without WO stays unnamed until the user names
  it or WO launches it.
- New, unknown client → the user is asked to attach it to an existing WO profile
  or create a new one.
- Reinstall → new ID; WO rebinds on next WO launch and can offer to move the old
  tree. Copied profile folder → two clients with the same ID; WO asks.

## Moving nodes between browsers / browser profiles

Applies between different browsers and between profiles of the same browser.
- The browser owns live tab state, so a move loses it (history, form data, scroll).
- Open the tab in the target first; close it in the source only once the target
  confirms.
- If the target browser is not running, WO launches it with only the dragged tab,
  ignoring "open at startup" in its tree.
- The node keeps its saved/temporary state.

## Connection errors and WO missing

Both sides report a useful error when the connection can't be made (including a
port mismatch).

### WO side
- After launching the browser, WO waits for the extension with a generous timeout
  (~10–15 s, showing "waiting for browser…"). On timeout, WO opens its own window
  showing the connection error.
- If the port is held by something other than WO, WO opens its window with the
  error immediately. The single-instance check runs first, so a second WO instance
  hands over to the first instead of reporting a port conflict.
- Showing WO's window while a browser runs is an exception to UI3, for errors only.

### Extension side
- When WO is unreachable: a small popup window plus a `!` badge on the toolbar
  icon.
- The popup is not shown again until the next browser start if the user closes it;
  the badge remains and retries continue.
- Clicking the toolbar icon **always opens the side panel** (Option B). When
  disconnected, the panel shows the status and a **Launch Walrus Outliner** button.
- While a browser is running, the side panel *is* WO's UI, so "focus WO" means
  opening the side panel.

## URL scheme

- WO uses `walrus://weboutliner/...`, e.g. `walrus://weboutliner/launch`.
- `walrus` is a personal brand shared by several projects. The OS registers a
  handler for the whole scheme (one `.desktop` entry on Linux, one registry key on
  Windows), so treat the handler as shared:
  - Now: WO registers the scheme, handles only `weboutliner`, and rejects other
    hosts with a clear message.
  - Later: a small `walrus` dispatcher owns the scheme and routes by host to each
    project.
- The URL scheme reaches WO via the OS handler and WO's single-instance mechanism,
  not the port. If the extension uses the wrong port, launching via `walrus://`
  still reaches the running WO, which can report the mismatch.
