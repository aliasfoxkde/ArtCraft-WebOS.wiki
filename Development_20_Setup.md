# Development Setup

## Prerequisites

- Node.js (see `webos/package.json` / CI)
- A checkout of
  [the repository](https://github.com/aliasfoxkde/ArtCraft-WebOS). The
  `cadcraft/`…`wordcraft/` sibling directories in some deployments are
  separate repos — you do not need them to work on the WebOS shell.

## Run

```bash
cd webos
npm install
npm run dev        # Vite dev server on 127.0.0.1
```

## Gates (before every commit)

```bash
npm run ci         # lint → coverage (ratchet floors) → build
```

Details on each gate: [[Quality Gates]].

## E2E sweep

`packaging/e2e/webos-sweep.mjs` drives real Chrome through 27 phases and
saves screenshots (default `/var/tmp/sweep-shots`, override
`SWEEP_SHOTS`). CI runs it on every push.

## Deploy (maintainers)

```bash
cd webos && npm run build
wrangler pages deploy dist --project-name artcraft-webos
```

Full checklist: [[Packaging & Release]].
