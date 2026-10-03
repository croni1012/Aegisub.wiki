[English](https://github.com/croni1012/Aegisub/wiki/Home) | [Magyar](https://github.com/croni1012/Aegisub/wiki/Aegisub-‐‐-nyaa's-edition-‐‐-útmutató)

A projekt azért készült, hogy megkönnyítse a fansubbolást vagy akár olyan lehetőségeket biztosítson mindenki számára, amire addig nem volt igazán lehetőség vagy csak nagyon macerás kerülőúttal. Több fansubberrel egyűttműködve lettek megalkotva a funkciók, de aktív fejlesztés alatt áll, így érdemes figyelemmel követni.

> Innen beszerezheted: [https://github.com/croni1012/Aegisub/releases](https://github.com/croni1012/Aegisub/releases)

> Hibát találtál vagy ötleted volna? Írj egy issuet vagy bátran kereshetsz Discordon: [nyaa](https://discord.com/users/209700198350323715)

## Funkciók mindenkinek

> Azon funkciók és fejlesztések listája, mely nem csak formázók számára lehetnek érdekesek. Néhány funkció külön oldalon van részletezve.

### Videók, hozzárendelt fájlok

#### MKV betöltés
a fájl menüben betölthető az MKV videó egyben felirattal, videóval egy kattintással

- **<ins>MKV betöltés</ins>**: a fájl menüben betölthető az MKV videó egyben felirattal, videóval egy kattintással
- **<ins>Gyors videóbetöltés</ins>**: `video/open/recent` parancs a legutóbbi videó betöltéséhez
- **<ins>Utólagos betöltés</ins>**: a felirat menüből elérhető az aktuális fájlhoz tartozó videó/audió betöltése utólag
- [Forrásmappák](https://github.com/croni1012/Aegisub/wiki/Forr%C3%A1smapp%C3%A1k): videók kényelmesebb betöltéséhez

### Munkafolyamat

- [Forrássorok](https://github.com/croni1012/Aegisub/wiki/Forr%C3%A1ssorok): forrás mondat (pl. angol) automatikus megjegyzése
- [AI review és utóellenőrzés](https://github.com/croni1012/Aegisub/wiki/AI-review-%C3%A9s-ut%C3%B3ellen%C5%91rz%C3%A9s): jelenet fordításának ellenőrzése japánból hang alapján, utólagos helyesírási, stilisztikai, fordítási ellenőrzés
- [Keresés mappában](https://github.com/croni1012/Aegisub/wiki/Keres%C3%A9s-mapp%C3%A1ban): adott kifejezésre való kényelmes keresés több feliratban egyszerre
- **<ins>Kulcskocka beolvasás és időzítés javítás</ins>**: beépített funkció a kulcskockák beolvasásához ([bővebb infó](https://github.com/eldonishere/scuisei-rs)) a `Videó → Kulcskockák betöltése a videóból` menüpontban és a kijelölt sorok időzítését lehet intelligensen javítani az `Időzítés → Kijelölt sorok intelligens javítása...` menüpontban (*folytonosság, kulcskockához igazítás, stb* -- **javasolt a munkamenet legelején futtatni**)
- **<ins>Szöveg módosítás</ins>**: kijelölt sorokra jobb klikk menüben `Szöveg módosítása` vagy `edit/line/change-text` paranccsal több sor szövegét lehet egyszerre módosítani és a karakterenkénti gradientet is újraalkalmazza arányosan
- **<ins>Szöveg megjegyzésbe rakása</ins>**: kijelölt szövegrész az editorban jobb klikk menüben `Megjegyzés` vagy `edit/comment` paranccsal {} karakterek közé rakható
- **<ins>Szöveg másolása a fordítónak</ins>**: jobb klikk menüben `Szöveg másolása a fordítónak` vagy `grid/copytext/translator` paranccsal adott sort lehet másolni és ilyen formában formázás és egyéb karakterek nélkül ki lehet másolni a sort: `01:42 --- "Nézze meg ezt."`

### Felület

- [Fontválasztó](https://github.com/croni1012/Aegisub/wiki/%C3%9Aj-fontv%C3%A1laszt%C3%B3): teljesen újradolgozott fontválasztó, rengeteg extrával
- [Dark mód](https://github.com/croni1012/Aegisub/wiki/Dark-m%C3%B3d): rendes dark mód ikonokkal
- **<ins>Fényerő és lejátszási sebesség</ins>**: a videó fényerejét 0-400% között, a lejátszási sebességet pedig 0.25 - 10x között lehet beállítani a videódoboz alatt (jobb klikkel resetelni), és a hang is igazodik hozzá. Támogatott audio playerek: DirectSound, PulseAudio és ALSA

### Egyéb

- Sorok eltolása az aktuális képkockához a végidejük alapján (`Időzítés` menü vagy `time/frame/current_end` parancs)

## Formázóknak

> Kifejezetten formázók számára fejlesztett kényelmi funkciók, hogy egy rész elkészítése könnyebb legyen, adott esetben akár jóval hatékonyabb is. Néhány funkció ezelőtt akár elérhetetlen is volt a kezdő formázók számára, mert akár programozói ismeretek voltak szükségesek hozzá vagy a scriptek teljeskörű ismerete és egy kis kreativitás (pl. glitch effekt, szövegdoboz, szekresztéses képbeillesztés). Néhány funkció külön oldalon van részletezve.

- **<ins>Sorok elrejtése</ins>**: videón megjelenő összes sor vagy csak maszkok elrejtése, áttetszőség állítása csak vízuálisan (pl. nem megjegyzésbe kerülnek a sorok) a videódoboz alatt, videóra kattintott jobbklikk menüben vagy `video/toggle_mask` és `video/toggle_subtitle` paranccsokkal
- **<ins>Utolsó script</ins>**: korábbi script újrafuttatása az `Automatizáció → Utolsó script` menüponttal vagy `am/last` paranccsal, a hozzárendelt billentyű gyors kétszeri megnyomása listát nyit az utoljára használt scriptlehetőségekből
- **<ins>Képmaszkok és foldok</ins>**: A beillesztett képek összevonva jelennek meg, melyet az egér görgő lenyomásával lehet ki-be nyitni. A működést a foldok is megkapták, ráadásul bármelyik sorra kattintva bezáródnak. A képernyőn látható foldok ki vannak emelve, egyben lehet őket kijelölni (nyitó elemre CTRL lenyomása közben kattintással), másolni/beilleszteni másik feliratba, és nem esnek össze idővel. Valódi csoportként működnek most már.
- [Színlevétel](https://github.com/croni1012/Aegisub/wiki/Sz%C3%ADnkijel%C3%B6l%C3%A9s-egy-gyorsgombbal): az egér pozíciójából egy kattintásos új színlevételi módszer
- [Transzformációk](https://github.com/croni1012/Aegisub/wiki/Photoshop-szer%C5%B1-transzform%C3%A1ci%C3%B3k): több sor szerkesztése egyszerre photoshophoz hasonló műveletekkel: `Szabad alakítás`, `Torzítás`, `Auto perspektíva`, `Ívelés`, `Hajlítás`, stb
- [Clippelés](https://github.com/croni1012/Aegisub/wiki/Kijel%C3%B6l%C3%A9s%2C-ecset-%C3%A9s-t%C3%B6bbsoros-szerkeszt%C3%A9s): extra funkcionalitások a clippelésben, autó felismerés AI-al
- [Pipetta mód](https://github.com/croni1012/Aegisub/wiki/Pipetta-m%C3%B3d-%C3%B6sszetett-kijel%C3%B6l%C3%A9sekhez): clip hozzáadása színtartomány szerint
- [Maszkolás](https://github.com/croni1012/Aegisub/wiki/Maszk-l%C3%A9trehoz%C3%A1sa%2C-szerkeszt%C3%A9se-%C3%A9s-AI-s-elt%C3%A1vol%C3%ADt%C3%A1s): maszk létrehozás egyszerűbben, szövegeltávolítás AI-al
- [Alakzatok rajzolása](https://github.com/croni1012/Aegisub/wiki/Alakzatok-%C3%A9s-szabadk%C3%A9zi-rajzok): paint szerű alakzat rajzolás + szabadkezű rajz
- [Színátmenet](https://github.com/croni1012/Aegisub/wiki/Sz%C3%ADn%C3%A1tmenet): vizuális gradient létrehozás, ami egyszerre kezeli a karakterenkénti, az elforgatott és a radiális színátmeneteket, külön arányokban megadható a `\c`, `\3c` és `\4c` + animáció lehetőség (pl. fénycsík végigmenéséhez)
- [Szövegdoboz](https://github.com/croni1012/Aegisub/wiki/Sz%C3%B6vegdoboz): képernyőn szerkeszthető szövegdoboz sorkizárt rendezéssel és sormagasság állítással
- [Glitch effekt](https://github.com/croni1012/Aegisub/wiki/Glitch-effekt): különféle glitch effektek létrehozása vizuálisan + animáció lehetőség
- [Motion és Auto motion](https://github.com/croni1012/Aegisub/wiki/Motion-%C3%A9s-Auto-motion): újragondolt motion kezelés, mely egyszerre kezeli a perspektívát is (akár régi Mochával) és kényelmesebb használatot biztosít Mocha mellett + auto motion
- [Képbeillesztés](https://github.com/croni1012/Aegisub/wiki/K%C3%A9pbeilleszt%C3%A9s-szerkeszt%C3%A9ssel): képek beillesztésének lehetősége (PNG-t is támogat áttetszőséggel) + photoshop szerű szerkesztés
- [Vizuális eszközök](https://github.com/croni1012/Aegisub/wiki/Jav%C3%ADtott-vizu%C3%A1lis-eszk%C3%B6z%C3%B6k): extra funkcionalitások a videódobozon megjelenő vizuális eszközökben

## Apróbb javítások

> Olyan apróbb javítások listája, melyek már meglévő dolgon javítanak kicsit és nem fért máshova.

- 32-nél több fájlt tartalmazó MKV-k megnyitása
- Videó doboz villogása méretezés közben
