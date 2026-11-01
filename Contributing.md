# Contributing

Full guide:
[`.github/CONTRIBUTING.md`](https://github.com/aliasfoxkde/ArtCraft-WebOS/blob/main/.github/CONTRIBUTING.md)
in the repository.

Highlights:

- This repo is the **WebOS shell** (`webos/`) + packaging; craft apps live
  in their own repositories and take their own contributions.
- `cd webos && npm run ci` green before every commit — lint
  (zero warnings), coverage ratchets, build.
- Ratchets only go up; accessibility (WCAG 2.1 AAA) is a gate; docs are
  gated (cited paths must exist, Module index must match `src/`).
- One logical change per PR; fixes ship with regression tests; no
  placeholder code or fetched artifacts committed.
- Be civil — the
  [Code of Conduct](https://github.com/aliasfoxkde/ArtCraft-WebOS/blob/main/.github/CODE_OF_CONDUCT.md)
  applies to all community spaces.
- Security issues: [private reporting](https://github.com/aliasfoxkde/ArtCraft-WebOS/security/advisories/new),
  never public issues.
