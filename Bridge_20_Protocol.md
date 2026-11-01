# Bridge Protocol

How an embedded app (iframe) reads and writes its own slice of the WebOS
disk. Host implementation: `webos/src/os/bridge.js` + the listener in
`webos/src/shell/EmbedFrame.jsx`. A working fixture ("Bridge Demo") is
installable from the App Store.

## Model

- Every embedded app owns **`/Apps/<appId>/`** in the Files virtual disk
  (IndexedDB). No read/write access outside it — an app cannot see
  another app's files or `/Home`. Users reach those files via the Files
  app.
- Bridge request paths are **relative names** (`settings.json`,
  `saves/slot1.json`). The host joins them under the app root, rejects
  `..` and absolute paths, and verifies containment before touching
  storage.

## Trust model

Embedded craft apps run on a separate origin from the shell; the bridge
uses origin-checked `postMessage` with correlated request/response ids.
The host never executes content from an app; it only performs named
storage operations on the app's own subtree.

Full protocol:
[`docs/planning/webos-apps/BRIDGE-PROTOCOL.md`](https://github.com/aliasfoxkde/ArtCraft-WebOS/blob/main/docs/planning/webos-apps/BRIDGE-PROTOCOL.md).

See also: [[Architecture]] · [[The Craft Apps]]
