# Browser & Proxy

The bundled browser app runs as a plugin window: tab strip with per-tab
history, smart address bar, and a four-mode rendering stack that is
honest about what the web platform allows.

## The X-Frame-Options question

When a site sends `X-Frame-Options: DENY` (or CSP `frame-ancestors`),
the *user's browser* refuses to paint it inside an iframe. No
client-side trick bypasses this. The one legitimate escape is fetching
the page server-side and serving it from your own origin — WebOS does
this with a Cloudflare Pages Function (`webos/public/_worker.js`,
scoped to `/proxy` by `_routes.json`).

## What the proxy can and cannot do

| Works through the proxy | Does not |
|---|---|
| Server-rendered / static sites (docs, news, wikis) | CORS-gated client apps (e.g. Discord) — loads but API calls are blocked by the browser |
| Relative subresources, via injected `<base href>` | OAuth flows (Google sign-in etc.) — framebusting + COOP by design |
| Sites that merely send framing headers | Cookies (not forwarded — the proxy is stateless and anonymous) |
| | Absolute-URL navigation inside the page (jumps out of the proxy) |

## Privacy

The proxy is stateless: no cookies forwarded, nothing stored.

Full write-up:
[`docs/planning/webos-apps/BROWSER.md`](https://github.com/aliasfoxkde/ArtCraft-WebOS/blob/main/docs/planning/webos-apps/BROWSER.md).
