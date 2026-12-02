# Open questions

## Possible inconsistencies to resolve

- **Delete cascade vs lifting notes/separators.** "Actions always cascade to
  children, save or delete" conflicts with "notes and separators are lifted when
  their parent is deleted". Current reading: deleting cascades to tabs/windows,
  but notes and separators are lifted. Confirm, and decide whether a deliberate
  delete of a subtree should also be able to remove its notes.
- **Save closes vs "open + saved".** "Save means close the tab" was decided when
  comparing close vs suspend. Open + saved nodes still exist (inherited saves,
  naming, reopened saved nodes). Decide whether WO has one action (save = save and
  close) or two (save; save and close), and whether naming closes (presumably not).

## Behaviour details (TBD)

- **"Open at startup"**: how the flag is set, whether it cascades, ordering of
  restored windows.
- **Lost and Found retention**: cleared after the next normal session, after N
  days, or manually.
- **Inheritance from the opener**: tabs opened from a saved tab start saved — to be
  revisited with use.
- **Default port** value (in 49152–65535, not used by common software).
- **Connection timeout** value after launching the browser (~10–15 s proposed).
- **Restoring a lifted saved tab** that has no window node: new window or current
  window?
- **Several browser profiles in one WO profile**: how the UI presents which
  browser/profile a node belongs to.

## Deferred features

- Tabs Outliner HTML import: inspect a real export before designing the parser.
- `walrus` scheme dispatcher, when a second `walrus` project needs the scheme.
- Keyboard shortcuts and clipboard operations in the UI.
- Undo/history UI on top of the change log.
- Incognito/private windows, pinned tabs, browser tab groups, app/pop-up windows:
  include, exclude or special-case.
- Backup schedule and retention.
