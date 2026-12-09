# site

The public website: Langle's home page (`langle/`) and privacy policy (`langle/privacy/`), plain HTML and CSS.
This folder is copied to the root of the repository `kskt-dev/kskt-dev.github.io`, which GitHub Pages serves at `https://kskt-dev.github.io/` (Langle at `/langle/`).
The privacy policy must change whenever the way Langle handles data changes (and the first-run consent is asked again, `CONSENT_VERSION`).
`google1ac0ec03cd168137.html` proves ownership to Google Search Console, at the root for `https://kskt-dev.github.io/` (the OAuth consent screen's Authorized domain) and in `langle/` for `https://kskt-dev.github.io/langle/` (the consent screen's home page, which brand verification checks as its own URL-prefix property); keep both.
`app-ads.txt` at the root lists Langle's AdMob publisher ID; AdMob reads it only from the host of the App Store marketing URL (`https://kskt-dev.github.io/`), so it must stay at the root.
`robots.txt` and `sitemap.xml` sit at the root, where crawlers look; set a page's `lastmod` when its content changes.

## Home page

`langle/index.html` with `langle/home.css` is the UI mock's `ProductC` board ([UI](../docs/specs/ui.md) "Website"): its text and layout follow the mock, so change the mock first. The privacy policy keeps `langle/style.css`.
The head carries the title, description, canonical URL, Open Graph and Twitter cards (`img/og.jpg`, the mock's `ProductOg`) and JSON-LD for the Chrome extension and the iPhone app. The JSON-LD states only facts: no ratings or reviews.
The language table's pairs come from `src/core/packs/packs.lock.json`; when a pair is added, update the mock's table and then this one.

When the iPhone app is in the App Store, with its URL (`https://apps.apple.com/app/id<id>`):

- set it as the `href` of the two links marked `data-app-store` (the hero button and the device card's): they stop looking disabled once they have an `href`
- remove the "Coming soon" under each (`<span class="soon-note">`), here and in the mock
- add `<meta name="apple-itunes-app" content="app-id=<id>" />` to the head
- add `"installUrl"` and `"downloadUrl"` with it to the `MobileApplication` in the JSON-LD

## Images

The page's images are rendered from the mock: `npm run site:images -- <folder>` (sandbox off: it runs Chromium). The folder holds `ProductC.dc.html`, `ProductOg.dc.html` and the boards they import, the mock's runtime as `support.js` and the images they use as `_blob/<id>`, as for the store images ([development.md](../docs/development.md) "Store images"). It writes:

- `langle/img/`: the two phone screens and the three browser images as WebP at twice their shown size, `og.jpg` (1200 × 630), and `flags/` (from flag-icons, MIT: `flags/LICENSE.txt`)
- `langle/icon.svg` and `langle/apple-touch-icon.png` from `src/ui/brand/icon.svg`
- `langle/fonts/`: Inter (latin, variable) from `@fontsource-variable/inter`, with its license `OFL.txt`

Look at the page after a render (width, height and alt of each image are in `index.html`).
