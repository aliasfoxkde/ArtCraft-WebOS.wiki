# Quality Gates

This page used to hold a snapshot of the quality gate counts. Those counts
are now stale; GitHub Actions and the canonical docs are the current record.
The full program record is
[`docs/planning/QUALITY-PROGRAM.md`](https://github.com/aliasfoxkde/ArtCraft-WebOS/blob/main/docs/planning/QUALITY-PROGRAM.md)
in the repository. Working summary:

| Gate | Rule |
|---|---|
| Lint | strictest ruleset, zero warnings (`--max-warnings 0`) |
| Coverage | ratchet floors (stmts/branches/funcs/lines) — **only go up** |
| WCAG 2.1 AAA | contrast audit of every theme token, incl. wallpaper-extreme flattening |
| Docs coverage | ARCHITECTURE.md Module index must name every file under `src/` |
| Docs references | every backticked repo path in root docs must exist |
| Registry versions | See the current registry and CI checks |
| E2E sweep | See the current workflow and its exact-head run |
| Shellcheck + Aegis | shell scripts linted; Aegis scanner pinned + baseline-gated |

## Principles

- **Ratchets only go up** — never lower a floor or delete a test to go
  green; fix the change.
- **A measured metric must be reproducible** — timing/order-dependent
  metrics are broken gates.
- **Every fix ships with a regression test** naming the failure it
  prevents.

Related: [[Development Setup]] · [[Contributing]] · [current quality workflow](https://github.com/aliasfoxkde/ArtCraft-WebOS/blob/main/.github/workflows/ci.yml)
