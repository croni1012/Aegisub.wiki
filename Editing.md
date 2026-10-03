# Editing

## Magyar

A dokumentáció a külön `Aegisub.wiki.git` tárolóban található; a helyi munkamappa neve `Aegisub-docs`. Az oldalak a GitHub **Edit** gombjával is szerkeszthetők.

- Az angol oldalak az `en`, a magyarok a `hu` mappában vannak. További nyelvekhez hozz létre külön nyelvi mappát.
- A fájlnév az oldal teljes magyar vagy angol címe, `.md` kiterjesztéssel. A GitHub Wiki a mappákat figyelmen kívül hagyva azonosítja az oldalakat, ezért a fájlneveknek az egész Wikiben egyedinek kell lenniük.
- Az angol kezdőlap `en/Introduction.md`, a magyar `hu/Bevezetés.md`. A gyökérben lévő `Home.md` az angol kezdőlap másolata, hogy a rövid Wiki-cím is az angol tartalmat mutassa. Az angol kezdőlap módosításakor ezt a két fájlt együtt frissítsd.
- Minden nyelvi kezdőlap tartalmi főcíme `Aegisub -- nyaa's edition`. A GitHub saját oldalcíme ettől függetlenül a fájlnévből származik.
- Nyelvválasztó csak a kezdőlapokon szerepeljen. Az aloldalakon a saját nyelvű kezdőlapra mutató visszalink használható. Az aloldalak címét a GitHub a fájlnévből jeleníti meg, ezért ne ismételd meg a tartalomban első szintű címsorként.
- A képek a közös `images` mappában vannak JPG-formátumban. Kép beszúrása: `![Fontválasztó](https://raw.githubusercontent.com/wiki/croni1012/Aegisub/images/font-picker.jpg)`.
- Oldalhivatkozás: `[Fontválasztó](https://github.com/croni1012/Aegisub/wiki/%C3%9Aj-fontv%C3%A1laszt%C3%B3)`. A Wiki URL-jében nincs nyelvi mappa és nincs `.md` kiterjesztés.
- A videók a meglévő tárhelyen maradnak; MP4-et ne adj a Wiki tárolójához.
- Új nyelv hozzáadásakor frissítsd a nyelvválasztót minden kezdőlapon. Új aloldalt az adott nyelv kezdőlapján linkelj; átnevezéskor minden rámutató hivatkozást módosíts.

## English

Edit this documentation in the separate `Aegisub.wiki.git` repository, cloned locally as `Aegisub-docs`, or use GitHub's **Edit** button.

Keep English pages in `en`, Hungarian pages in `hu`, and future languages in their own directories. Filenames are the full page titles. GitHub Wiki resolves pages without their directory paths, so filenames must remain unique across all languages.

The introductions are `en/Introduction.md` and `hu/Bevezetés.md`. The root `Home.md` mirrors the English introduction for the short wiki URL; update both English copies together. Every introduction uses the content heading `Aegisub -- nyaa's edition`.

Keep language selectors on the introductions only. Add future languages to the selector on every introduction. Feature pages may link back to their own introduction, and should not repeat their filename-derived title as a first-level heading.

Store JPG images in the shared `images` directory and use their raw wiki URLs. Wiki page links omit both the language directory and the `.md` extension. Videos remain on the external host. Update incoming links whenever a page is renamed.
