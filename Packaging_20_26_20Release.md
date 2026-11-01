# Packaging & Release

Canonical checklist: phase H6 of
[`docs/planning/HANDOFF.md`](https://github.com/aliasfoxkde/ArtCraft-WebOS/blob/main/docs/planning/HANDOFF.md).
Summary:

## Craft-app builds

Releases come from GitHub as `{app}-web-<version>.zip`:

```bash
packaging/fetch-apps.sh                  # sync all twelve into apps/<name>/
packaging/fetch-apps.sh --app firecraft  # one app
```

- Fetched builds are gitignored — never hand-edit or commit `apps/`,
  `zips/`, `r2-blobs/`.
- Bundles over the Pages 25 MiB per-asset cap go to the R2 `craftweb`
  route (`packaging/r2-publish.sh <app>`).
- Adopting new upstream versions = registry rows + `fetch-apps.sh` list
  + `sw.js` cache-name bump, verified by a CI test.

## Release checklist (short form)

1. Version bump ×3: `package.json`, `src/version.js`, `public/sw.js`.
2. `npm run ci` green; e2e sweep PASS.
3. Commit `chore(release): X.Y.Z`, push, CI green.
4. `gh release create vX.Y.Z` with honest notes.
5. Deploy: `wrangler pages deploy dist --project-name artcraft-webos`.
6. Verify served asset hash + `sw.js` cache name; update PROGRESS /
   HISTORY / SESSIONS.

See [[Craft App Registry]] for versions and routes.
