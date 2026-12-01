# Architecture

ArtCraft WebOS is a browser desktop where **every app is a plugin**: a
self-contained directory with a data manifest, its own UI, and optionally
scoped CSS. The shell (window manager, taskbar, start menu, store,
settings) knows nothing about individual apps — it renders whatever the
registry hands it.

The authoritative deep dive is
[`docs/planning/webos-apps/ARCHITECTURE.md`](https://github.com/aliasfoxkde/ArtCraft-WebOS/blob/main/docs/planning/webos-apps/ARCHITECTURE.md)
in the repository — its Module index is machine-enforced against
`webos/src/` by CI.

## Layers

```
webos/src/
├── main.jsx / App.jsx    entry + desktop root (windows, icons, deep links)
├── os/                   OS core, no UI: registry, state/persistence, themes,
│                         IndexedDB virtual disk, snapping, wallpapers, bridge
├── shell/                window system UI: Window, Taskbar, StartMenu, Store,
│                         Settings, ContextMenu, Sidebar, Screensaver, ErrorBoundary
└── apps/                 bundled plugins: browser, calculator, chat, editor,
                          files, notepad, photos, taskmgr, terminal, video, weather
```

## Key contracts

- **Crash containment** — a render throw renders a per-window recovery
  card, never a blank desktop.
- **Themes** — token presets enforced to WCAG 2.1 AAA by a CI contrast
  audit (see [[Quality Gates]]).
- **Persistence** — reducer + `webos.*` localStorage keys; IndexedDB
  virtual disk (`fileGet/filePut/fileList`).
- **Automation** — a dev-driver bridge accepts evalAsync envelopes and
  screenshots ([[Bridge Protocol]] is the file-storage flavor).
- **Docs gates** — cited repo paths must exist; the Module index must
  list every source file.

See also: [Browser limitations](https://github.com/aliasfoxkde/ArtCraft-WebOS/blob/main/docs/architecture/browser.md) · [[Liquid Glass]] · [[Quality Gates]]
