# site

The public website: Langle's home page (`langle/`) and privacy policy (`langle/privacy/`), plain HTML and CSS.
This folder is copied to the root of the repository `kskt-dev/kskt-dev.github.io`, which GitHub Pages serves at `https://kskt-dev.github.io/` (Langle at `/langle/`).
The privacy policy must change whenever the way Langle handles data changes (and the first-run consent is asked again, `CONSENT_VERSION`).
`google1ac0ec03cd168137.html` proves ownership to Google Search Console, at the root for `https://kskt-dev.github.io/` (the OAuth consent screen's Authorized domain) and in `langle/` for `https://kskt-dev.github.io/langle/` (the consent screen's home page, which brand verification checks as its own URL-prefix property); keep both.
`app-ads.txt` at the root lists Langle's AdMob publisher ID; AdMob reads it only from the host of the App Store marketing URL (`https://kskt-dev.github.io/`), so it must stay at the root.
`robots.txt` and `sitemap.xml` sit at the root, where crawlers look; set a page's `lastmod` when its content changes. The sitemap is submitted in Search Console under the root property `https://kskt-dev.github.io/` (2026-12-09), not under `/langle/`, where `sitemap.xml` would resolve to `/langle/sitemap.xml`.

## Home page

`langle/index.html` with `langle/home.css` is the UI mock's `ProductC` board ([UI](../docs/specs/ui.md) "Website"): its text and layout follow the mock, so change the mock first. The privacy policy keeps `langle/style.css`.
The head carries the title, description, canonical URL, Open Graph and Twitter cards (`img/og.jpg`, the mock's `ProductOg`) and JSON-LD for the Chrome extension and the iPhone app. The JSON-LD states only facts: no ratings or reviews.
The language table's pairs come from `src/core/packs/packs.lock.json`; when a pair is added, update the mock's table and then this one.

When the iPhone app is in the App Store, with its URL (`https://apps.apple.com/app/id<id>`):

- set it as the `href` of the two links marked `data-app-store` (the hero button and the device card's): they stop looking disabled once they have an `href`
- remove the "Coming soon" under each (`<span class="soon-note">`), here and in the mock
- add `<meta name="apple-itunes-app" content="app-id=<id>" />` to the head
- add `"installUrl"` and `"downloadUrl"` with it to the `MobileApplication` in the JSON-LD

## Other languages

`langle/ja/index.html` is the home page in Japanese (the mock's `ProductC-ja` and `ProductOg-ja`). It is generated, never edited: `npm run site:locale` writes it from `langle/index.html` with the pairs of English and Japanese text in `scripts/site-strings.json` and the language names of `scripts/app-shots-strings.json`; `npm run site:locale -- mock <folder>` writes the mock's two boards from `ProductC` and `ProductOg` the same way. A pair that no longer finds its English text stops the script, and a unit test (`scripts/site-locale.test.ts`) fails while the page differs from what the script writes, so change the English page, then its pairs, then run both. The pages name each other with `hreflang` (in the English head, copied), and the header's last link switches between them. The privacy policy is in English only.

To add a language: its pairs in `site-strings.json` (the window images in `IMAGES` of `scripts/site-locale.ts`, rules its script needs in `home.css` and `MOCK_STYLE`), its own window captures and share image in `scripts/site-images.ts`, an `hreflang` link and a header link on the English page, and its page in `sitemap.xml`.

## Images

The page's images are rendered from the mock: `npm run site:images -- <folder>` (sandbox off: it runs Chromium). The folder holds `ProductC.dc.html`, `ProductOg.dc.html` and the boards they import, the mock's runtime as `support.js` and the images they use as `_blob/<id>`, as for the store images ([development.md](../docs/development.md) "Store images"). It writes:

- `langle/img/`: the two phone screens and the three browser images as WebP at twice their shown size (the browser images again in Japanese, `-ja`), `og.jpg` and `og-ja.jpg` (1200 × 630, from `ProductOg-ja` too), and `flags/` (from flag-icons, MIT: `flags/LICENSE.txt`)
- `langle/icon.svg` and `langle/apple-touch-icon.png` from `src/ui/brand/icon.svg`
- `langle/fonts/`: Inter (latin, variable) from `@fontsource-variable/inter`, with its license `OFL.txt`

Look at the page after a render (width, height and alt of each image are in `index.html`).
