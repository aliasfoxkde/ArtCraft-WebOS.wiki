# The Craft Apps

WebOS currently registers 13 independently deployed Craft applications. Their current versions and release details live in the canonical [apps guide](https://github.com/aliasfoxkde/ArtCraft-WebOS/blob/main/docs/getting-started/apps.md) and [registry reference](https://github.com/aliasfoxkde/ArtCraft-WebOS/blob/main/docs/reference/craft-apps.md).

| App | Workflow |
|---|---|
| CADCraft | CAD and drafting |
| DeckCraft | Presentations |
| DesignCraft | Page layout |
| EffectCraft | Motion graphics and effects |
| FireCraft | Vector and bitmap design |
| GridCraft | Spreadsheets |
| LightCraft | Photo library and RAW workflow |
| PdfCraft | PDF documents |
| PhotoCraft | Raster image editing |
| SolidCraft | 3D solid modeling |
| SoundCraft | Audio production |
| VectorCraft | Vector illustration |
| WordCraft | Word processing |

The apps release independently. WebOS embeds their published web bundles when framing is allowed; it does not absorb their source code. The external catalogue is separate from the shell's 13 bundled first-party plugins.

See the canonical [browser limitations](https://github.com/aliasfoxkde/ArtCraft-WebOS/blob/main/docs/architecture/browser.md) for how blocked embeds are handled, and the [bridge protocol](Bridge-Protocol) for host-managed app files.
