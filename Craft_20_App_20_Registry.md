# Craft App Registry

Versions of the deployed set (v3.23.0 snapshot, 2026-10-25). Live truth:
`webos/src/os/registry.js` in the repo, pinned by
`webos/tests/registry-versions.test.js`.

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
