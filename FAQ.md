# FAQ

**Is it free? Do I need an account?**
Free, no account. Everything runs and persists locally in your browser.

**Where is my data stored?**
IndexedDB + localStorage on your device. Clearing site data erases it —
there is no cloud copy. Do not store sensitive information (the project
is experimental; see the
[security policy](https://github.com/aliasfoxkde/ArtCraft-WebOS/blob/main/SECURITY.md)).

**Why won't some sites load in the Browser app?**
The site may forbid iframe embedding with `X-Frame-Options` or CSP. WebOS
does not proxy remote HTML to bypass those browser protections. Use the
external-tab handoff when available. See the canonical
[browser limitations](https://github.com/aliasfoxkde/ArtCraft-WebOS/blob/main/docs/architecture/browser.md).

**Can I use the craft apps standalone?**
Yes — each deploys at `<name>-web.pages.dev` (links in
[[Craft App Registry]]).

**How do I report a bug?**
[Open an issue](https://github.com/aliasfoxkde/ArtCraft-WebOS/issues/new/choose)
with the template. Security issues go through
[private reporting](https://github.com/aliasfoxkde/ArtCraft-WebOS/security/advisories/new).

**How is this related to AutoCAD/Photoshop/etc.?**
It isn't. Each craft app is an independent clean-room reimplementation —
the classics were only observed as black boxes; no proprietary code or
assets were used.

**What license?**
MIT for this repo; each craft app is Apache-2.0 OR MIT. Asset
attributions: [`docs/ATTRIBUTION.md`](https://github.com/aliasfoxkde/ArtCraft-WebOS/blob/main/docs/ATTRIBUTION.md).
