# Craft App Registry

Historical app-version snapshot from v3.23.0 (2026-10-25). It is not the
current registry. For current app names and versions, see the canonical
[apps guide](https://github.com/aliasfoxkde/ArtCraft-WebOS/blob/main/docs/getting-started/apps.md)
and [`webos/src/os/registry.js`](https://github.com/aliasfoxkde/ArtCraft-WebOS/blob/main/webos/src/os/registry.js),
which is pinned by `webos/tests/registry-versions.test.js`.

| App | Version | Source | Notes |
|---|---|---|---|
| cadcraft | 0.13.0 | storytold | |
| deckcraft | 0.11.1 | storytold | |
| designcraft | 0.13.0 | storytold | |
| effectcraft | 0.17.0 | storytold | ships own PWA glue |
| firecraft | 0.2.3 | aliasfoxkde | firecraft-web.pages.dev |
| gridcraft | 0.12.1 | storytold | |
| lightcraft | 0.14.0 | storytold | |
| pdfcraft | 0.14.0 | storytold | |
| photocraft | 0.16.0 | storytold | |
| soundcraft | 0.13.1 | storytold | |
| vectorcraft | 0.17.0 | storytold | |
| wordcraft | 0.11.0 | storytold | |

Eight of twelve are served from the R2 `craftweb` route (bundles over
Cloudflare Pages' 25 MiB per-asset cap).

Asset naming: `{app}-web-<version>.zip` from the upstream release, synced
by `packaging/fetch-apps.sh`. See [[Packaging & Release]].
