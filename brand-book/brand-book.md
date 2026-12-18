# Mimee Creation · Brand book 1.0

frissítve: 2026-11-13 · felhasználás: webshop és közösségi posztok

> Ez a brand book szöveges kísérője: a márkadöntéseket és használati szabályokat rögzíti. A [HTML brand book](https://mimeecreation.github.io/mimee-creation/brand-book/) a vizuális példákat, képeket, kipróbálható elemeket és kontraszttáblát is megmutatja, ezért a két fájl nem szó szerinti másolat. A módosítások a [CHANGELOG.md](https://github.com/mimeecreation/mimee-creation/blob/main/brand-book/CHANGELOG.md) fájlban vannak. Technikai változók: [`tokens.css`](https://github.com/mimeecreation/mimee-creation/blob/main/brand-book/tokens.css).

## A márka egy mondatban

A Mimee Creation személyre szabott ajándékokat és dekorációkat készít az élet fontos pillanataihoz, Kendéné Tóth Enikő személyes figyelmével a tervezéstől a csomagolásig.

**Szlogen:** „Ajándékok és dekorációk, amik hozzád szólnak, rólad mesélnek.” A megadott [webshopos fejléc-képen](https://www.mimeecreation.hu/!common_design/custom/mimeecreation.unas.hu/element/layout_hu_header_logo-260x60_2_default.jpg?time=1786094765) ellenőrizve, 2026-11-10.

A források közt lévő korábbi arculati táblán ettől eltérő szlogen szerepel. A felhasználó által most megadott webshopos fejléc szövege az irányadó.

**Alapgondolat:** A név, a dátum és a saját üzenet kapcsolja az ajándékot az ajándékozó és a címzett történetéhez. A termék a főszereplő; a márka és a kabalák ezt támogatják. Forrás: `01-forrasok/ceg/marka/Mimee_Creation_markaleiras.txt`.

## Márkaszemélyiség és hang

Kedves, személyes, igényes és természetes. Lehet játékos, de nem gyerekes; érzelmes, de nem túlírt. A vásárlót tegezzük, és az alkotó nevében egyes szám első személyben beszélünk: „elkészítem”, „köszönöm”.

| Használd | Kerüld |
|---|---|
| Konkrét részletek: kinek, milyen alkalomra, hogyan személyes | Üres marketingfordulatok, túlzó jelzők |
| Rövid, közvetlen mondatok | Mesterkélt meghatottság és nagyvállalati „mi” |
| „Köszönöm”, „örülök”, „elkészítettem” természetes helyzetben | Állandó szuperlatívuszok és több emoji egymás után |

A vásárlói vélemények szó szerint és az engedélyezett névformában jelenjenek meg. A részletes hangminták a belső márkahang-dokumentációban vannak.

## Logó és szlogen

Az eredeti, rózsaszínről türkizre futó kézírásos „Mimee” felirat és a grafitszürke „CREATION” kötött márkaelem. Az SVG-logók a `logo/` mappában és az eredeti forrásoknál találhatók. A megadott fejléc-kép a logót a szlogennel együtt mutatja; a szlogen szövege önállóan is használható, Montserrat betűvel. A logó kézírásos karakterét ne próbáld a címsorbetűvel utánozni.

| Változat | Használat |
|---|---|
| Színes logó | Világos, egyszínű háttéren; webshop fejléc, poszt és köszönőkártya |
| Grafitszürke vagy fekete | Egyszínű nyomtatás, ahol a színes változat nem használható |
| Fehér | Sötét, egyenletes hátteren; csak megfelelő kontraszttal |
| „Mi” embléma | Kis méretű profilkép vagy grafikai részlet, ha az eredeti fájl rendelkezésre áll |

### Faviconok

A kör alakú „Mi” jel három eredeti PNG-változata a [logófejezetben](https://mimeecreation.github.io/mimee-creation/brand-book/#logo) is látható:

| Változat | Forrás |
|---|---|
| Rózsaszín | `00-agy/ceg/design-rendszer/logo/faviconok/mimee-favicon-rozsaszin@4x-8.png` |
| Türkiz | `00-agy/ceg/design-rendszer/logo/faviconok/mimee-favicon-turkiz@4x-8.png` |
| Arany | `00-agy/ceg/design-rendszer/logo/faviconok/mimee-favicon-arany@4x-8.png` |

Mindhárom nagy felbontású forrás 2262 × 2262 px. A böngészőikonhoz külön 16 × 16 px-es rózsaszín fájl is van: `00-agy/ceg/design-rendszer/logo/faviconok/mimee-favicon-rozsaszin@16x16.png`. A brand book ezt használja böngészőikonként; a 32 px-es oldalbeli előnézet a nagy felbontású forrásból készül, hogy éles maradjon. A változatokat ne színezzük át és ne torzítsuk.

**Javasolt védőtávolság:** minden oldalon legalább a logó teljes magasságának 20%-a. **Javasolt minimális méret:** a teljes logó képernyőn 140 px széles; ennél kisebb helyen inkább az embléma vagy favicon. A szlogenes összeállításnál a szöveg tényleges olvashatóságát nézd, mert a megadott fejléc-kép 520 × 120 px.

Ne torzítsd, ne színezd át a logó betűit, és ne tedd mintás vagy zsúfolt fotóra olvashatóságot biztosító egyszínű felület nélkül.

**Alkalmazott logócímke:** a `00-agy/ceg/design-rendszer/logo/logo-cimke.png` eredeti, 912 × 550 px-es fájl a [Logó fejezetben](https://mimeecreation.github.io/mimee-creation/brand-book/#logo) látható. A kész címke arányait és áttetszőségét meg kell őrizni. Fehér felületen a színes logó, színes felületen a külön meglévő szürke logóváltozat használható.

## Színrendszer

A rózsaszín és a türkiz egyenrangú márkaszín, eltérő szereppel. Az egyes felületeken egy domináljon, a másik kis hangsúly legyen. Ez a megoldás megtartja mindkét színt anélkül, hogy minden elemen egyszerre versenyeznének.

| Szín | Kód | Szerep |
|---|---|---|
| Púderrózsaszín | `#E09AA6` | Érzelmi akcentus, finom díszítés, idézet és alkalmi háttérelem |
| Türkiz | `#39B7C4` | Gomb, ikon, link alatti jelölés, információs elem |
| Grafit | `#3E454F` | Hosszú szöveg és címsor; az eredeti `#5D6672` sötétebb olvasható párja |
| Márkagrafit | `#5D6672` | Kiegészítő szöveg, finom címke, logó „CREATION” részének közelítő színe |
| Törtfehér | `#F9F5EF` | Meleg váltakozó háttér |
| Bézs | `#D6C3A6` | Ritka háttér- és csomagolási hangsúly |
| Zsályazöld | `#A8B8A2` | Kiegészítő: nyugodt dekorációs részlet, kisebb háttérfelület |
| Lágy vajsárga | `#EEDB91` | Kiegészítő: meleg, derűs részlet ünnepi és ajándékos felületen |
| Fehér | `#FFFFFF` | Alap felület, termékfotók körüli levegő |

A márkaszínek az eredeti színpalettából és a márkaleírásból jönnek. A webshop jelenlegi fehér gombfelirata az eredeti rózsaszínen és türkizen 2,25:1, illetve 2,40:1 kontrasztú; ez nem éri el a normál szöveg 4,5:1 értékét. Ezt a jelenlegi megjelenés dokumentálásakor külön jelöljük. Akadálymentesebb változathoz a türkiz gombon `#26313A` sötét felirat 5,52:1 arányt adna.

A zsályazöld és a lágy vajsárga 2026-11-13-án jóváhagyott kiegészítő színek. A rózsaszín és a türkiz marad a két fő márkaszín. A grafit szöveg (`#3E454F`) a zsályazöldön 4,63:1, a vajsárgán 7,00:1 kontrasztot ad; fehér feliratot egyikre sem használunk.

**Javasolt felületi arány:** kb. 70% fehér vagy törtfehér, 20% grafit és termékkép, 10% rózsaszín/türkiz kiemelés. Nem merev szabály: a termékfotó és az alkalom határozza meg a pontos arányt.

### Színhasználat együtt

Három bemutatott összeállítás a [brand book Színek fejezetében](https://mimeecreation.github.io/mimee-creation/brand-book/#szinek):

| Helyzet | Színek | Szerep |
|---|---|---|
| Ajándék és ünnep | Rózsaszín + vajsárga + törtfehér | Meleg, személyes hangulat; a vajsárga kis fényfolt |
| Webshop és tájékozódás | Türkiz + zsályazöld + fehér | A türkiz marad felismerhető, a zsálya puhítja az összhatást |
| Csomagolás és poszt | Vajsárga + bézs + rózsaszín | A kiegészítő színek kisebb felületen kapcsolódnak a fő márkaszínhez |

A termékfotó minden esetben főszereplő marad. A zsályazöld és a vajsárga kisebb dekorációs felületekre való. Rajtuk grafit szöveget használjunk: a zsályán 4,63:1, a vajsárgán 7,00:1 a kontraszt; fehér szöveget egyikre se tegyünk.

**Áttetszőség:** a rózsaszín, türkiz, grafit és fehér 20/40/80%-os változatai a `tokens.css` fájlban vannak (`33`, `66`, `CC` HEX-alfa). **Státusz:** siker `#1F7A54`, figyelmeztetés `#8A6414`, hiba `#B4344B`, információ `#3E454F`. Mindig szöveg is jelezze az állapotot. A gombok hover-állapotát a [Gombok fejezet](https://mimeecreation.github.io/mimee-creation/brand-book/#gombok) részletezi.

A [kontraszttábla](https://mimeecreation.github.io/mimee-creation/brand-book/#kontraszt) az elsődleges, kiegészítő és funkcionális színek szöveg/háttér párjait számítja, a 4,5:1 és 3:1 határokkal jelölve. A státuszszínek külön maradnak; státuszszínű háttéren csak fehér szöveg használható.

## Betűk

A felhasználó 2026-11-10-én a forrásban is látható **Playfair Display + Montserrat** párost választotta.

| Szerep | Betű | Javasolt használat |
|---|---|---|
| Főcím és kiemelt idézet | Playfair Display, 500–600 | Rövid, érzelmi cím; normál kis- és nagybetűkkel |
| Alcím, törzsszöveg, gomb, menü | Montserrat, 400–700 | Olvasható termékadat, rendelési információ, navigáció |
| Logó | Eredeti SVG | Soha ne szedd újra egyik Google-betűvel sem |

**Javasolt webes méretek:** H1 `clamp(36px, 5vw, 60px)`, H2 `clamp(28px, 3.5vw, 42px)`, H3 24 px; bevezető 19 px, törzsszöveg 16–17 px, apró információ 14 px. Cím sormagasság 1,12; törzs 1,6. A webshop termékadatainál inkább a tiszta Montserrat domináljon; a Playfair maradjon a főcímnek és kevés kiemelésnek.

A H1–H4, szám, Body L, Body, Body bold, Body S, alcím, gomb és címke szerepeket bemutató méretsor a [tipográfia fejezetben](https://mimeecreation.github.io/mimee-creation/brand-book/#tipografia) látható.

## Piktogramok

A [piktogramok fejezetben](https://mimeecreation.github.io/mimee-creation/brand-book/#piktogramok) húsz egységes SVG-jel szerepel. Az első hat eredeti jel változatlan: ajándék, személyre szabás, üzenet, alkalom, csomagolás és szállítás. A további tizennégy: kedvencek, kiemelt, termékfotó, színválasztás, méret, kedvezmény, kosár, keresés, fiók, rendelés, elkészítési idő, vélemény, kapcsolat és információ. A fájlok a [`piktogramok/`](https://github.com/mimeecreation/mimee-creation/blob/main/brand-book/piktogramok) mappában találhatók. Ezek a webshop és a posztok tájékozódását segítik, nem helyettesítik a logót.

Az alaprajz 24 × 24-es nézőmezőben készül, 1,8-as vonalvastagsággal, lekerekített vonalvégekkel és csatlakozásokkal. Javasolt megjelenítési méretek: 20 px sűrű listában, 24 px általános használatra, 32 px kiemelt blokkban. Alapszínük a szöveggrafit `#3E454F`. Funkcionális helyzetben mindig szöveges címke kísérje őket; például a szállítási jel önmagában nem jelent szállítási ígéretet.

## Fotók és grafikai elemek

A termékfotó az elsődleges bizonyíték. Világos vagy semleges háttér, látható anyag és részlet, természetes fény, kevés kellék. A webshopban legyen egy tiszta főfotó, utána részlet- és méretkép. A közösségi posztban lehet élethelyzet és csomagolási jelenet, de a termék maradjon felismerhető.

A forrásokban található plüssbagoly-, body- és dekorációképek a termékvilág mintái. A szalag- és selyempapír-színminták a csomagolási döntésekhez használhatók. A színes, puha szívkabalák kedves kiegészítők: poszt, ünnepi üzenet, kupon vagy köszönőfelület. Webshop termékfőképen ne takarják el a terméket, és ne helyettesítsék a logót. Az AI-val készült kabalakép és arculati tábla stílusreferencia, nem kész termékfotó.

## Gombok

A [Gombok fejezet](https://mimeecreation.github.io/mimee-creation/brand-book/#gombok) a webshop két meglévő stílusából indul. Az elsődleges „Kosárba” gomb türkiz `#39B7C4`, fehér felirattal. Hoverkor a gomb **háttere** az eredeti türkiz 80%-os és a márkagrafit 20%-os keverékére színeződik (közelítőleg `#40A7B4`); nincs külső hover-keret. A másodlagos „Bővebben” gomb fehér alapon rózsaszín `#E09AA6` körvonalat és feliratot kap. Hoverkor a gomb rózsaszínnel telik meg, fehér felirattal.

A felirat Montserrat félkövér, nagybetűvel. Az elsődleges gomb javasolt minimális magassága 56 px, a másodlagosé 44 px. A billentyűzetes fókusz külön jelölést kap. A jelenlegi fehér felirat kontrasztja a türkiz alapon 2,40:1, a hover árnyalaton körülbelül 2,84:1, a rózsaszín alapon 2,25:1; ezek a webshop vizuális mintáját követik, de nem érik el a normál szöveg WCAG AA 4,5:1 küszöbét.

### Termékváltozat-választók

A típus, méret és minta választása a vásárlási gomboktól eltérő feladat. A [kipróbálható mintában](https://mimeecreation.github.io/mimee-creation/brand-book/#gombok) minden csoport natív rádiógombokat használ: egy csoportban egyszerre egy érték választható. A szürke háttér helyett törtfehér `#F9F5EF`, a nem kijelölt opció fehér, grafit felirattal. Hoverkor 20%-os türkiz kitöltés jelenik meg a gomb belsejében. A kijelölt opció 40%-os türkiz kitöltést, erősebb türkiz szegélyt és pipát kap; saját hoverje 80%-os türkiz kitöltés. A kijelölt felirat sötét `#26313A`, hogy a 40%-os türkizen is jól olvasható legyen. A termékoldalon csak a ténylegesen rendelhető változatok szerepeljenek.

## Felületi szabályok

A [vizuális példák](https://mimeecreation.github.io/mimee-creation/brand-book/#feluleti-szabalyok) a webshop és a posztok világos, levegős alapját mutatják. A fehér `#FFFFFF` a termékoldal, termékfotó és űrlap elsődleges felülete. A törtfehér `#F9F5EF` váltakozó szakaszháttér; rajta fehér kártya finom kerettel. A 20%-os rózsaszín `#E09AA633` idézethez, ajándéküzenethez és köszönőfelülethez adhat puha hangsúlyt.

**Termékmockup háttér:** a `00-agy/ceg/design-rendszer/feluletek/temek-mockup-background-color.png` eredeti, 2799 × 2799 px-es, nagyon világos és finoman mintázott fájl a termékbemutató mockupok visszafogott háttere. A [Felületi szabályok fejezetben](https://mimeecreation.github.io/mimee-creation/brand-book/#feluleti-szabalyok) külön mintaként szerepel. A termék maradjon a fő látványelem; a háttér ne helyettesítse a valódi termékfotót.

| Szabály | Javaslat |
|---|---|
| Tér és ritmus | Webes szakaszok között 72 px, mobilon 48 px; kártyán belül 18–30 px; szakaszonként egy fő üzenet |
| Kártya | Fehér alap, finom keret, 12 px-es lekerekítés; árnyék csak szükség esetén |
| Színes felület | Egy szakaszban egy szín domináljon; a rózsaszín, türkiz, zsálya és vajsárga kisebb hangsúly maradjon |
| Termékfotó | Világos, nyugodt környezet; az anyag és a személyre szabott részlet látszódjon; szöveg és díszítés ne takarja a terméket |
| Díszítés | Hullám és levélvonal köszönő- vagy csomagolási felületen; űrlapban, árnál és rendelési lépésnél háttérben marad |
| Űrlap | Világos mező, jól látható keret és címke; státuszt szöveg is jelezzen |

## Grafikai elemek

A [Grafikai elemek fejezetben](https://mimeecreation.github.io/mimee-creation/brand-book/#grafikai-elemek) kilenc áttetsző PNG négy csoportban — levelek, hullám, szívek, pöttyök — látható. Minden csoportban együtt szerepel a kép és a használati javaslat:

| Elem | Használható fájl | Használat |
|---|---|---|
| Rózsaszín levél | `00-agy/ceg/design-rendszer/grafikai-elemek/level-rozsaszin@4x-8.png` | Sarok vagy szabad margó világos felületen |
| Türkiz levél | `00-agy/ceg/design-rendszer/grafikai-elemek/level-turkiz@4x-8.png` | A rózsaszín levél párja, az adott felület hangsúlyához választva |
| Rózsaszín hullám | `00-agy/ceg/design-rendszer/grafikai-elemek/hullam-bg@4x-8.png` | Alsó háttérelem köszönő- vagy csomagolási felületen |
| Rózsaszín szív | `00-agy/ceg/design-rendszer/grafikai-elemek/sziv-rozsaszin@4x-8.png` | Kis hangsúly, kedves részlet |
| Türkiz szív | `00-agy/ceg/design-rendszer/grafikai-elemek/sziv-turkiz@4x-8.png` | Kis hangsúly türkiz környezetben |
| Rózsaszín vonalas szív | `00-agy/ceg/design-rendszer/grafikai-elemek/sziv-vonal-rozsaszin_1@4x-8.png` | Könnyed díszítés világos felületen |
| Türkiz vonalas szív | `00-agy/ceg/design-rendszer/grafikai-elemek/sziv-vonal-turkiz@4x-8.png` | Könnyed díszítés türkiz hangsúllyal |
| Rózsaszín pöttyök | `00-agy/ceg/design-rendszer/grafikai-elemek/pottyok-rozsaszin_1@4x-8.png` | Apró sarokdísz vagy elválasztó |
| Türkiz pöttyök | `00-agy/ceg/design-rendszer/grafikai-elemek/pottyok-turkiz@4x-8.png` | Apró sarokdísz vagy elválasztó |

**Használható fájlok:** a `00-agy/ceg/design-rendszer/grafikai-elemek/` mappában. A `01-forrasok/` az eredeti, nyers fájlok helye. A HTML brand bookban a négy csoport képei és használati szabályai együtt láthatók.

**Javaslat:** a leveleket eredeti arányukban, fontos szövegtől távol helyezzük el. A szíveket és pöttyöket kis felületen, visszafogottan használjuk. A javított hullámot eredeti arányában, a teljes ívét megmutatva használjuk. A cím, logó, gomb és termékfotó maradjon jól kivehető fölötte. A forrásfájlok az eredeti áttetszőséget és rajzolatot őrzik.

**Színes szegélyű információs kártya:** a [Grafikai elemek fejezetben](https://mimeecreation.github.io/mimee-creation/brand-book/#grafikai-elemek) szereplő felületi elem nem új képfájl. Fehér háttérből, finom szürke keretből és 4 px-es bal szegélyből áll. A türkiz eligazításhoz és rendelési tudnivalóhoz, a rózsaszín személyes részlethez vagy idézethez, a bézs kiegészítő információhoz használható. Rövid tartalommal, néhány kártyát együtt alkalmazzunk; termékfotóra ne kerüljön. Hiba- és sikerjelzést szöveggel is ki kell írni.

## Illusztrációk: szív kabala

Az [Illusztrációk szakaszban](https://mimeecreation.github.io/mimee-creation/brand-book/#illusztraciok) hat eredeti, áttetsző hátterű PNG-kép látható: az `00-agy/ceg/design-rendszer/illusztraciok/sziv-kabala/` mappa öt használati képe — az egyedül integető szív, a kézen fogva integető pár, az ajándékot tartó pár, az ölelkező pár és az ugró pár —, valamint a `00-agy/ceg/design-rendszer/illusztraciok/szivkabala-kedvezmeny@4x-8.png`. A brand book fehér felületen mutatja őket. A kedvezményes kabalán beépített 10%-os felirat szerepel, ezért csak ténylegesen ilyen kedvezményt kínáló kampányban használható. A termékfotót és a logót nem helyettesítik; poszton, köszönő vagy tájékoztató felületen használhatók kísérő illusztrációként. Az eredeti arányukat tartsuk meg, és hagyjunk külön, olvasható helyet a szövegnek.

## Elrendezés

Az [Elrendezés szakasz](https://mimeecreation.github.io/mimee-creation/brand-book/#elrendezes) a meglévő webshopkártyára, két Instagram- és Facebook-mintára és a [Pinterest pin-mappára](https://drive.google.com/drive/folders/1LY055FbENTcuQFMWUPiNo1j3rJfJyRKI?usp=sharing) épül. A termékkártya-képernyőképből egy kártyát mutatunk a saját szabályai mellett; az Instagram és Facebook közös szabályaihoz két önálló mintakép tartozik, az egyik alul, a másik felül elhelyezett logóval. A képek másolatai a `referenciak/` mappában vannak.

- **Termékkártya:** nagy fotó, középre zárt nagybetűs név, rózsaszín ár, alul azonos magasságban türkiz gomb. A kártyák azonos magasságúak; a hosszabb nevek számára legalább két sor helyet kell hagyni.
- **Instagram és Facebook:** ugyanaz a kép kerülhet ki mindkét feedbe. Az álló kép közös kiinduló mérete **1080 × 1350 px (4:5)**. A két mintán a logó külön, fehér körben látható, alul vagy felül. A termékfotó szövegét nem fedjük új felirattal. Feltöltés előtt mindkét felületen ellenőrizni kell az előnézetet; a Stories és Reels más képarányt igényel.
- **Pinterest:** a megtekintett minták több elrendezést használnak. Lehet felül cím és alul hullám, domináns termékfotó külön alsó üzenetsávval, vagy világos kompozíció csak keskeny kategóriasávval. A 2:3 arány közös álló vászonként szolgál, de a cím és a színes felület helye a termékhez igazodik. A márka grafikai elemei — levél, pöttyök vagy szív — használhatók kiegészítésként. Ezek mellett opcionálisan 1–2 finom hullámvonal is megjelenhet; nem kötelező. A tervezett hátterek, feliratok és díszítések csak a brand book márkaszíneit használhatják; a termékfotó eredeti színei megmaradnak. A pin maradjon szellős: a termék és a fő üzenet legyen gyorsan felismerhető, a díszítés ne takarja őket.

**Kiinduló térközök:** mobilon legalább 16 px külső margó; nagyobb képernyőn 24–40 px. Belső távolságok: 8, 16, 24 és 32 px. Ezek tervezési javaslatok, nem a jelenlegi webshop CSS-ének kimért értékei.

## Social

A [Social fejezet](https://mimeecreation.github.io/mimee-creation/brand-book/#social) a közösségi felületeken használt azonosítást rögzíti. Minden csatornán ugyanaz az eredeti színes Mimee Creation logó kerül fehér körbe, halványszürke kerettel. A brand book ezt a `logo/logo.svg` forrásból jeleníti meg. A kör és a logó körüli fehér teret meg kell őrizni; a képet ne vágjuk szorosabbra és ne díszítsük. A termékeken és a weboldalon eltérő közösségi ikonváltozat szerepel.

**Termékeken:** a logó alatt a `www.mimeecreation.hu` cím, majd az egyszínű, körvonalas Facebook-, Instagram- és TikTok-jel, végül a `@mimee.creation` azonosító szerepel. Fehér háttéren az eredeti színes logót, színes háttéren az eredeti szürke logót használjuk. Eredeti ikonok: `00-agy/ceg/design-rendszer/social/ikonok/fb-icon-grey@4x-8.png`, `insta-icon-grey@4x-8.png`, `tiktok-icon-grey@4x-8.png`. A felhasználó által adott termékes minta: `referenciak/termek-social-alairas.png`.

**Weboldalon:** a „Kövess más oldalakon is” felirat alatt a Facebook, Instagram és TikTok színes platformlogói láthatók. Eredeti ikonok: `00-agy/ceg/design-rendszer/social/ikonok/icon-faceboook.png`, `icon-instagram.png`, `icon-tiktok.png`. A felhasználó által adott minta: `referenciak/webshop-social-ikonok.png`. A három csatorna ikonja és hivatkozása a HTML-ben kattintható. A posztok képi elrendezése az Elrendezés fejezetben található.

## Webshop alkalmazás

- **Fejléc:** a színes logó és a szlogen fehér vagy törtfehér háttéren. Kisebb mobilméreten a szlogen elhagyható, ha olvashatatlanná válna.
- **Termékkártya:** tiszta fotó, rövid név, ár; a jelenlegi fő gomb eredeti türkiz, fehér felirattal. A kontrasztkorlátot a színrendszer jelzi. Ne használj rózsaszínt és türkizt egyszerre két azonos rangú gombhoz.
- **Termékoldal:** első kép a termék, utána változatok és részletek. A személyre szabás mezői Montserrattal, jól látható kerettel és egyszerű magyarázattal jelenjenek meg.
- **Vásárlói vélemény:** fehér vagy törtfehér kártyán, grafitszöveggel; a rózsaszín csak finom idézetjel vagy szegély lehet.
- **Hibák és figyelmeztetések:** a márkaszínektől elkülönülő, jól látható jelzés; ne csak szín közvetítsen fontos információt.

## Közösségi posztok

Három visszatérő sablon elegendő kiindulásnak:

1. **Termék a főszerepben:** nagy termékfotó, rövid Playfair cím, legfeljebb egy rózsaszín vagy türkiz részlet, alul kis logó.
2. **Alkalom és üzenet:** név vagy rövid üzenet részlete, meleg fehér tér, visszafogott díszítés; a személyes történet fontosabb a dekorációnál.
3. **Információs poszt:** Montserrat cím és rövid pontok, türkiz cselekvési elem; határidő, rendelési lépés vagy válasz egy gyakori kérdésre.

A posztokra is az egyes szám első személyű hang vonatkozik. Egy képen egy fő állítás és egy cselekvés legyen; az apró részletek a kísérőszövegbe kerülhetnek. A szívkabala alkalmi hangsúly, ne állandó fejléc.

## Amit ne

- Ne használj világos szöveget az eredeti rózsaszín vagy türkiz felületen nagyobb szövegtömbhöz.
- Ne szedj hosszú bekezdéseket Playfairrel vagy kézírásos betűvel.
- Ne tedd a kabalát vagy a logót minden termékfotó közepére.
- Ne keverd a régi és új arculati elemeket egy képen ellenőrzés nélkül.
- Ne használj garantált érzelmi eredményt vagy nem ellenőrzött számot marketingállításként.

## Források és döntések

| Elem | Forrás vagy döntés |
|---|---|
| Márkatörténet, értékek, hang | `01-forrasok/ceg/marka/Mimee_Creation_markaleiras.txt` és `00-agy/ceg/markahang.md` |
| Logó és szlogen | Felhasználó által megadott webshopos fejléc-kép; eredeti SVG-k a `01-forrasok/ceg/arculat/` mappában |
| Alapszínek | `01-forrasok/ceg/arculat/Mimeee_Creation_brand_szinpaletta.pdf`, márkaleírás és arculati tábla |
| Betűpár | Felhasználói választás, 2026-11-10 |
| Gombfelirat, hover, méretek, védőtávolság és mintaszabályok | Javaslat, kontrasztszámítással ellenőrizve |
| Fotók, csomagolási minták, kabalák | `01-forrasok/ceg/marka/` és `01-forrasok/ceg/sziv-kabala/` |
| Felületi minták | `01-forrasok/ceg/marka/csomagzaro-matrica-202608.jpg` és `01-forrasok/ceg/marka/leiras_hasznalti_utmutato_01.jpg` |
| Használható grafikai elemek | `00-agy/ceg/design-rendszer/grafikai-elemek/` — a két levél, a hullám, a két telt szív, a két vonalas szív és a két pöttyös elem PNG-je |
