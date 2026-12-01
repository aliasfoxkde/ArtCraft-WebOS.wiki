# Browser and the removed proxy (historical note)

The same-origin `/proxy` service described in older Wiki revisions was removed in PR #26. It is not an active Browser feature. The endpoint now fails closed with a fixed 410 response; it does not fetch or rewrite remote pages.

Serving remote HTML from the WebOS origin would make untrusted scripts same-origin with the shell and its browser storage. WebOS therefore leaves frame-hostile pages in the browser's normal security boundary and offers an external-tab handoff where supported. Client-side code cannot bypass `X-Frame-Options` or CSP `frame-ancestors`.

For current behavior, see the canonical [Browser limitations and safe handoff documentation](https://github.com/aliasfoxkde/ArtCraft-WebOS/blob/main/docs/architecture/browser.md). This page remains only to clarify older links and discussions.
