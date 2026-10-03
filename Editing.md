# Szerkesztés / Editing

## Magyar

A dokumentáció a külön `Aegisub.wiki.git` tárolóban található. A helyi munkamappa neve `Aegisub-docs`. A Wiki aktuális oldala a böngészőben az **Edit** gombbal is szerkeszthető.

- A magyar oldalak neve `HU-`, az angoloké `EN-` előtaggal kezdődik. A kezdőlapok: `HU-Home.md`, `EN-Home.md`; a közös belépő: `Home.md`.
- A képek az `images` mappában vannak, JPG-formátumban. Azonos témához a két nyelv használhatja ugyanazt a képet. A képfájlokat a Wiki klónozott mappájába másold, majd commitold és pushold.
- A kép beszúrása: `![Fontválasztó](https://raw.githubusercontent.com/wiki/croni1012/Aegisub/images/font-picker.jpg)`.
- Oldalhivatkozás: `[Fontválasztó](https://github.com/croni1012/Aegisub/wiki/HU-font-picker)`. A Wiki URL-jében nincs `.md` kiterjesztés.
- A videók a meglévő tárhelyen maradnak. Példa: `[Videó](https://kintsugi-fansub.hu/public/nyaa/aegisub/docs/media/color-picker.mp4)`. MP4-et ne adj a Wiki tárolójához.
- Új oldalt vegyél fel az adott nyelv kezdőlapjára és az `_Sidebar.md` oldalsávba. Az `_Footer.md` minden oldalon megjelenő lábléc.
- A korábbi dokumentációt átköltöztettük; az új módosításokat itt, a Wikiben tartsd karban. A fordítások nem automatikusak. Ha egy témának még nincs másik nyelvű oldala, a nyelvváltó az adott nyelv kezdőlapjára mutat.

## English

The documentation lives in the separate `Aegisub.wiki.git` repository, cloned locally as `Aegisub-docs`. Pages can also be edited with the wiki's **Edit** button.

Use `HU-` and `EN-` prefixes for Hungarian and English pages. Store JPG screenshots in `images`, commit and push them with the wiki, and reference their raw wiki URLs as shown above. Video links point to the original host; do not add MP4 files to this repository.

Update the language indexes, `_Sidebar.md`, and translation links when adding a page. Wiki page URLs omit the `.md` extension. Maintain future documentation changes here rather than in the old application repository copy. Translation links fall back to the language index when a corresponding page does not yet exist.
