# The Craft Apps

Twelve embedded desktop applications, each a clean-room pure-Rust
reimagining of a classic, compiled to WebAssembly and hosted in an iframe
window inside WebOS. Each also deploys standalone at `<name>-web.pages.dev`.

| App | Parity target |
|---|---|
| CADCraft | AutoCAD |
| DeckCraft | PowerPoint |
| DesignCraft | InDesign |
| EffectCraft | After Effects |
| FireCraft | (flagship web app) |
| GridCraft | Excel |
| LightCraft | Lightroom |
| PdfCraft | Acrobat |
| PhotoCraft | Photoshop |
| SoundCraft | Pro Tools |
| VectorCraft | Illustrator |
| WordCraft | Word |

Current versions and deploy routes:
[[Craft App Registry]].

## Embedding

The shell hosts each app in an `EmbedFrame` (iframe). If the iframe
cannot load, the frame falls back to an honest "open in new tab" panel
instead of a blank window. Registry rows are pinned to the deployed
asset + wasm hash by a CI test.

An embedded app owns `/Apps/<appId>/` on the WebOS virtual disk and
reads/writes it through the file bridge — see [[Bridge Protocol]].

## Sources

Each craft app is its own repository under
[github.com/aliasfoxkde](https://github.com/aliasfoxkde) (Apache-2.0 OR
MIT). WebOS pulls their release web zips via `packaging/fetch-apps.sh` —
see [[Packaging & Release]].
