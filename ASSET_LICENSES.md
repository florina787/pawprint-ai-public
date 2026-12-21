# Asset licences: PAWPRINT website

Every asset the website ships, with its source and licence. No PetFinder.my or Kaggle competition material is used.
The only third-party images are the How It Works photographs listed below.

| Asset | Files | Source | Licence |
|---|---|---|---|
| Cormorant Garamond (variable, weights 400–600, Latin subset) | `public/fonts/cormorant-garamond-latin.woff2` | Copyright 2015 the Cormorant Project Authors (github.com/CatharsisFonts/Cormorant) | SIL Open Font License 1.1: `public/fonts/OFL-CormorantGaramond.txt` |
| Inter (variable, weights 300–650, Latin subset) | `public/fonts/inter-latin.woff2` | Copyright 2020 The Inter Project Authors (github.com/rsms/inter) | SIL Open Font License 1.1: `public/fonts/OFL-Inter.txt` |
| Campaign and hero illustrations (paw trails, gradients) | generated at runtime by `src/components/Art.tsx` and `src/pages/Home.tsx` | Original SVG drawn in code for this project | Same licence as this repository's code |
| Favicon (gold paw on ink) | `public/favicon.svg` | Original, drawn for this project | Same licence as this repository's code |
| Emoji (🐾) in Buddy | none (rendered by the visitor's system font) | Unicode character | Not distributed by PAWPRINT |

## Photographs (How It Works page)

Ten photographs supplied by the project owner on 2026-12-21 as **free Unsplash downloads** (not Unsplash+), used
under the [Unsplash License](https://unsplash.com/license). The owner chose not to record each photo's page link,
so the photographer and page are **not recorded** here; each entry in `src/lib/media.ts` is marked
`licenceEvidence: "owner-stated"` so this stays visible. If a page link is found later, record it with
`scripts/import_photo.py --source ... --photographer ...`, which marks the entry `page-checked`.

Files are self-hosted in `public/media/hiw/` (AVIF and WebP, 480/960/1600 px, metadata stripped). The originals are
not in the repository. They show pets in everyday settings and are not used as pictures of any campaign's animal.

| Slot | File base | Shows | Licence evidence |
|---|---|---|---|
| hero | `hiw/hero` | A corgi and a small terrier running on a sunlit path | Owner-stated free Unsplash download |
| discover | `hiw/discover` | Three puppies on a gravel road | Owner-stated free Unsplash download |
| understand | `hiw/understand` | A dog in glasses resting on a magazine | Owner-stated free Unsplash download |
| participate | `hiw/participate` | Ten dogs in front of a pink wall | Owner-stated free Unsplash download |
| difference | `hiw/difference` | A small white dog running on a lawn | Owner-stated free Unsplash download |
| lovers | `hiw/lovers` | A dog with a tabby kitten curled against it | Owner-stated free Unsplash download |
| rescuers | `hiw/rescuers` | A tabby cat and a puppy on the grass | Owner-stated free Unsplash download |
| sponsors | `hiw/sponsors` | A corgi and a terrier in front of yellow flowers | Owner-stated free Unsplash download |
| institutions | `hiw/institutions` | A dog in glasses at a desk | Owner-stated free Unsplash download |
| closing | `hiw/closing` | A person (seen from behind) and a small dog looking over hills | Owner-stated free Unsplash download |

The fonts are self-hosted, so the site makes no request to a font CDN.

## Test-only dependency

`axe-core` (Mozilla Public License 2.0) is a development dependency used only by the browser accessibility tests
(`e2e/run.mjs`). It is not part of the built website.
