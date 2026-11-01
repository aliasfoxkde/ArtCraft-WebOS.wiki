# Quickstart

Open **https://artcraft-webos.pages.dev** — nothing to install. Your
desktop, files, and settings persist locally (IndexedDB + localStorage);
there is no account and no server-side storage.

## First minute

1. The desktop appears with app icons and a taskbar.
2. Double-click an icon (single tap on mobile) to launch an app.
3. The **Start menu** (taskbar) lists all apps — including the twelve
   embedded craft apps and the App Store.
4. Right-click the desktop for wallpaper/display/personalization;
   right-click any icon or titlebar for its property sheet.

## Files & persistence

The **Files** app shows a virtual disk backed by IndexedDB. Downloads,
saved documents, and app data live there. Clearing site data in your
browser erases everything — there is no cloud copy.

## Mobile

Small screens switch to a full-screen app drawer; windows maximize by
default. Widgets and taskbar behave the same.

## Privacy

No analytics, no telemetry, no accounts. The only extra network call the
shell makes beyond static assets is the Browser app's optional `/proxy`
reader — see [[Browser & Proxy]]. It forwards no cookies and stores
nothing.

See also: [[The Craft Apps]] · [[Keyboard & Mouse]] · [[FAQ]]
