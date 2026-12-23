# Asset licences: PAWPRINT website

Every asset the website ships, with its source and licence. No PetFinder.my or Kaggle competition material is used.
The only third-party images are the photographs listed below.

| Asset | Files | Source | Licence |
|---|---|---|---|
| Cormorant Garamond (variable, weights 400–600, Latin subset) | `public/fonts/cormorant-garamond-latin.woff2` | Copyright 2015 the Cormorant Project Authors (github.com/CatharsisFonts/Cormorant) | SIL Open Font License 1.1: `public/fonts/OFL-CormorantGaramond.txt` |
| Inter (variable, weights 300–650, Latin subset) | `public/fonts/inter-latin.woff2` | Copyright 2020 The Inter Project Authors (github.com/rsms/inter) | SIL Open Font License 1.1: `public/fonts/OFL-Inter.txt` |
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

## Photographs (all other pages)

22 further photographs supplied by the project owner on 2026-12-21, on the same terms as above: owner-stated
free Unsplash downloads used under the Unsplash License, photographer and page not recorded. They are listed in
`src/lib/photos.ts` (each `licenceEvidence: "owner-stated"`) and self-hosted in `public/media/site/` (AVIF and WebP,
480/960/1600 px for landscape photos and 480/960 px for portrait photos, metadata stripped).

Campaigns on PAWPRINT are synthetic demonstrations. Where a photograph appears beside a campaign it is labelled
"Illustrative photo" on the page, and it never shows the campaign's animal.

| Slot | File base | Shows | Licence evidence |
|---|---|---|---|
| p01 | `site/p01` | A black-and-white dog resting against a smiling woman, with a ginger cat and another dog beside them | Owner-stated free Unsplash download |
| p02 | `site/p02` | A French bulldog and a small fluffy dog sitting side by side in patterned jackets | Owner-stated free Unsplash download |
| p04 | `site/p04` | A white-and-ginger kitten looking up at a happy black-and-white dog outdoors | Owner-stated free Unsplash download |
| p06 | `site/p06` | Four dogs sitting on a brick plaza while a person holds their leads | Owner-stated free Unsplash download |
| p09 | `site/p09` | A long-eared spaniel looking out of a car window on a sunny day | Owner-stated free Unsplash download |
| p10 | `site/p10` | A small terrier and a corgi running happily along a path between tall grass | Owner-stated free Unsplash download |
| p11 | `site/p11` | A young spaniel puppy sitting on a sandy beach under a pale sky | Owner-stated free Unsplash download |
| p12 | `site/p12` | A pug in a denim jacket looking straight at the camera | Owner-stated free Unsplash download |
| p13 | `site/p13` | A corgi puppy sitting in front of an orange wall | Owner-stated free Unsplash download |
| p15 | `site/p15` | A black-and-white collie smiling against a dark teal background | Owner-stated free Unsplash download |
| p17 | `site/p17` | Two corgis sitting together on a chair against a white wall | Owner-stated free Unsplash download |
| p19 | `site/p19` | A fluffy dog with its eyes half closed among yellow and purple flowers | Owner-stated free Unsplash download |
| p21 | `site/p21` | A dog running out of the sea waves in evening light | Owner-stated free Unsplash download |
| p24 | `site/p24` | A golden retriever holding a pink flower in its mouth | Owner-stated free Unsplash download |
| p25 | `site/p25` | A kitten reaching up with one paw against a turquoise background | Owner-stated free Unsplash download |
| p26 | `site/p26` | A long-haired ginger cat lying on a wooden table and looking up | Owner-stated free Unsplash download |
| p27 | `site/p27` | A couple on a sofa with a white poodle sitting at their feet and a grey cat on a lap | Owner-stated free Unsplash download |
| p28 | `site/p28` | A curly-coated ginger dog sitting on a white bed | Owner-stated free Unsplash download |
| p29 | `site/p29` | A ginger-and-white dog sitting beside a ceramic bowl in a bright studio | Owner-stated free Unsplash download |
| p30 | `site/p30` | A cream doodle and a black Labrador sitting on a patterned rug and looking up | Owner-stated free Unsplash download |
| p31 | `site/p31` | A yellow Labrador puppy with a blue collar looking upwards | Owner-stated free Unsplash download |
| p32 | `site/p32` | A Cavalier King Charles spaniel puppy resting its chin on a white blanket | Owner-stated free Unsplash download |

The fonts are self-hosted, so the site makes no request to a font CDN.

## Test-only dependency

`axe-core` (Mozilla Public License 2.0) is a development dependency used only by the browser accessibility tests
(`e2e/run.mjs`). It is not part of the built website.
