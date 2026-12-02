# Walrus Outliner — design documents

Walrus Outliner (WO) is a single-user re-implementation of the ideas behind the
Tabs Outliner browser extension: a persistent, editable tree (outline) of browser
windows, tabs, notes and separators, where tabs can be closed to free resources
and reopened later from the tree.

These documents capture the architecture decisions, principles and behaviour
agreed so far. They are a record of *why*, not an implementation spec.

| Document | Contents |
|---|---|
| [architecture.md](architecture.md) | The chosen architecture, components, lifecycles and decisions (D1–D9) |
| [principles.md](principles.md) | Principles that constrain all implementation work (P1–P13) |
| [behavior.md](behavior.md) | Agreed behaviour: session restore, node states, Lost and Found, profiles, connection errors, cross-browser moves |
| [storage-and-data.md](storage-and-data.md) | Storage model, backup, export, import, versioning of data |
| [platform-constraints.md](platform-constraints.md) | Browser and OS limits the design relies on or works around |
| [options-considered.md](options-considered.md) | Options evaluated (Arch0–Arch4, UI1–UI3, window options 1–4) and why they were rejected |
| [open-questions.md](open-questions.md) | Unresolved questions and deferred details |

## Naming

- **WO** — Walrus Outliner, the desktop application (Go).
- **Extension** — the thin browser extension installed in each browser profile.
- **WO profile** — a distinct tree in WO. One or more browser profiles are attached to it.
- **Browser profile** — a browser's own profile (Chrome profile, Firefox profile).
- Option labels (`ArchN`, `UIN`, window `Option N`) follow the pattern used during
  design discussion. New options should continue the pattern.
- `walrus` is a personal brand used across several projects; WO lives under
  `walrus://weboutliner/...`.
