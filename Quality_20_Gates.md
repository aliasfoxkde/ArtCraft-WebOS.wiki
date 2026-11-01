# Quality Gates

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
| Registry versions | 12/12 craft-app rows match the deployed bundle |
| E2E sweep | 27 phases, console errors attributed per phase |
| Shellcheck + Aegis | shell scripts linted; Aegis scanner pinned + baseline-gated |

## Principles

- **Ratchets only go up** — never lower a floor or delete a test to go
  green; fix the change.
- **A measured metric must be reproducible** — timing/order-dependent
  metrics are broken gates.
- **Every fix ships with a regression test** naming the failure it
  prevents.

Related: [[Development Setup]] · [[Contributing]]
