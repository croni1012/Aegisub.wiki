# Editing

## Magyar

A dokumentáció a külön `Aegisub.wiki.git` tárolóban található; a helyi munkamappa neve `Aegisub-docs`. Az oldalak a GitHub **Edit** gombjával is szerkeszthetők.

- A fájlnév az oldal teljes magyar vagy angol címe, `.md` kiterjesztéssel. Ne használj `HU-` vagy `EN-` előtagot. Azonos címek helyett válassz természetes, eltérő nyelvű címet, például `Színátmenet.md` és `Gradient.md`.
- A Wiki alapértelmezett kezdőlapja az angol `Home.md`, a magyar kezdőlap `Bevezetés.md`. Nyelvválasztó csak ezen a két oldalon szerepeljen; az aloldalakon a megfelelő bevezetőre mutató visszalink használható.
- Az aloldalak címét a GitHub a fájlnévből jeleníti meg, ezért a tartalomban nem szükséges megismételni első szintű címsorként.
- A képek az `images` mappában vannak JPG-formátumban. Kép beszúrása: `![Fontválasztó](https://raw.githubusercontent.com/wiki/croni1012/Aegisub/images/font-picker.jpg)`.
- Oldalhivatkozás: `[Fontválasztó](https://github.com/croni1012/Aegisub/wiki/%C3%9Aj-fontv%C3%A1laszt%C3%B3)`. A Wiki URL-jében nincs `.md` kiterjesztés; a szóközöket kötőjel helyettesíti, az ékezetes karakterek URL-kódolhatók.
- A videók a meglévő tárhelyen maradnak; MP4-et ne adj a Wiki tárolójához.
- Új oldalt vegyél fel az adott nyelv kezdőlapjára. Átnevezéskor frissíts minden rámutató hivatkozást. Az `_Sidebar.md` és `_Footer.md` közös navigációjában ne legyen nyelvválasztó.

## English

Edit this documentation in the separate `Aegisub.wiki.git` repository, cloned locally as `Aegisub-docs`, or use GitHub's **Edit** button.

Name each file after its full page title, with a `.md` extension and no language prefix. GitHub displays the filename as the page title; avoid repeating it as a first-level heading in the body.

`Home.md` contains the English introduction; `Bevezetés.md` is the Hungarian introduction. Keep the language selector on these two pages only. Feature pages may link back to their own introduction.

Store JPG images in `images` and reference the raw wiki URLs shown above. Videos remain on the external host. Add new pages to their language's introduction, and update incoming links when renaming a page. Keep language selectors out of the shared sidebar and footer.
