# Asset licences: PAWPRINT website

Every asset the website ships, with its source and licence. No stock photography, no third-party images and no
PetFinder.my material are used.

| Asset | Files | Source | Licence |
|---|---|---|---|
| Cormorant Garamond (variable, weights 400–600, Latin subset) | `public/fonts/cormorant-garamond-latin.woff2` | Copyright 2015 the Cormorant Project Authors (github.com/CatharsisFonts/Cormorant) | SIL Open Font License 1.1: `public/fonts/OFL-CormorantGaramond.txt` |
| Inter (variable, weights 300–650, Latin subset) | `public/fonts/inter-latin.woff2` | Copyright 2020 The Inter Project Authors (github.com/rsms/inter) | SIL Open Font License 1.1: `public/fonts/OFL-Inter.txt` |
| Campaign and hero illustrations (paw trails, gradients) | generated at runtime by `src/components/Art.tsx` and `src/pages/Home.tsx` | Original SVG drawn in code for this project | Same licence as this repository's code |
| Favicon (gold paw on ink) | `public/favicon.svg` | Original, drawn for this project | Same licence as this repository's code |
| Emoji (🐾) in Buddy | none (rendered by the visitor's system font) | Unicode character | Not distributed by PAWPRINT |

The fonts are self-hosted, so the site makes no request to a font CDN.

## Test-only dependency

`axe-core` (Mozilla Public License 2.0) is a development dependency used only by the browser accessibility tests
(`e2e/run.mjs`). It is not part of the built website.
