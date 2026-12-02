# Storage and data

## Storage model

**SQLite** with a pure-Go driver (e.g. `modernc.org/sqlite`, no cgo), following a
snapshot + change-log pattern:
- **Current-state tables** hold the tree.
- **A change-log table** records each change (tens to hundreds of bytes each).
- **Compaction** periodically trims the change log by age; the retained log gives
  history and undo across restarts with bounded size.
- The whole tree of the active WO profile is held in memory (10k–100k nodes is
  tens of MB).

Rejected alternative: log in memory, flattened to disk. A crash would lose the log
exactly when it is needed, and rewriting the whole tree per change costs more than
appending a record.

## Backup

- One-way, local. WO writes **snapshots** to a user-chosen folder; the user syncs
  it with any tool. No cloud APIs.
- Write each backup to a temporary file and rename it into place, so sync clients
  never upload a half-written file.
- The live SQLite database (and its WAL files) must not live in the synced folder.

## Export

- **JSON export** — a human-readable way to pull data out. Not the backup
  mechanism.

## Import

- **Tabs Outliner HTML export.** Inspect a real export first: it may embed its
  data as JSON/JS, which is easier to parse than nested HTML lists.
- Confirm what survives: notes, separators, window vs tab, open vs saved,
  favicons.
- Import into a new WO profile, with every node saved and closed.

## Versioning

- Data files and backups carry a format version. WO upgrades old data at startup
  and can restore backups written by older versions.
- See P9 in [principles.md](principles.md) for protocol versioning.

## Stored per node (non-exhaustive)

- Type (window, tab, note, separator), state (temporary/saved), open/closed.
- Parent and order.
- URL, title, favicon (cached in WO — the UI cannot fetch favicons from the
  extension).
- Owning browser profile (client ID) for tabs/windows.
- "Open at startup" flag.
- Live browser IDs while open (ephemeral).
