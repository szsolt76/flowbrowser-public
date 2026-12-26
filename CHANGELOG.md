# Változások

A FlowBrowser két változata (Android és asztali: Windows, Debian/Ubuntu) a 3.0 óta közös verziószámot
használ. A kiadások címkéje a buildszámot is mutatja (pl. `android-v4.0.161`, `desktop-v4.0.138`).
A 4.2-beta2 utáni kiadásoktól a buildszám is közös: ugyanarról a változatról készült asztali és androidos
kiadás azonos számot kap.

## 4.3 – 2026-12-26
- Beépített VPN: a Firefox saját VPN-je (Mozilla-fiókkal, havi 50 GB), asztalon és Androidon is. A Browsec a
  Beállításokban kapcsolható be helyette; frissítés után magától kikapcsol, ezért a VPN-t egyszer újra be
  kell kapcsolni.
- Asztali: új elrendezés: bővebb főmenü a címsor bal szélén, „Új lap” és inkognitó gomb az oldalsó lapsáv
  elején vagy végén, felgördítés gomb a címsorban.
- Asztali: a beállítások teljes oldalon, kategóriákra bontva nyílnak meg.
- Asztali: választható üveg téma (Beállítások › Megjelenés) kiemelőszínnel és átlátszósággal; az áttetszőség
  újraindítás után látszik, Windowson Windows 11 kell hozzá.
- Asztali: újra működik a mentett jelszavak módosítása és törlése (a mostani Firefoxban megszűnt a régi
  hívás), a jelszókezelőben, a kitűzött oldalaknál és a jelszóválasztóban is.
- Asztali: a jelszó szerkesztése közben a háttérben érkező változás nem írja felül a beírt adatokat.
- Asztali: az indítás után hamar megnyitott inkognitó ablak nem záródik be magától.

## 4.3-beta1 – (előzetes kiadás)
Csak tesztelésre: a programok frissítésként nem ajánlják fel, közvetlen linkről tölthető le.
- A 4.3 minden újdonsága (részletek fent).

## 4.2 – 2026-12-21
Végleges kiadás, a 4.2-alpha1 … 4.2-beta6 előzetes kiadások minden újdonságával (részletek lent).
- Asztali (Windows): megújult telepítő a FlowBrowser mostani kinézetében, választható asztali és inkognitó
  parancsikonnal.
- Asztali: saját bejelentkezés a szinkronizáláshoz a Firefox felülete helyett.
- A webhely tanúsítványa saját ablakban, asztalin és Androidon is (a címsor lakat ikonjára kattintva).
- Tanúsítványhiba után „Megnyitás mégis”, asztalin és Androidon is, a szigorú HTTPS-t (HSTS) kérő
  oldalaknál is.
- Beépített VPN: Browsec, asztalon és Androidon is, fiók nélkül. Androidon a címsor VPN ikonja egy
  koppintással kapcsolódik/bont. (A korábbi előzetes kiadásokban próbált VPN Meetet rejtett követő kódja
  miatt automatikusan eltávolítjuk.)
- Asztali: a felső sáv FlowBrowser ikonja egy menüt nyit (beállítások, könyvjelzők, jelszavak, letöltések,
  mentett lapcsoportok, fiók); a letöltés gomb letöltés közben magától megjelenik; a Ctrl+F keresősáv
  bezárva teljesen eltűnik.
- Asztali Beállítások: a „Kép a képben gomb a videókon” az Eszköztár és könyvjelzők alá került, a
  letöltéskezelő gombja lekerült, az Egyéb rész neve Frissítés lett.
- Android Beállítások: az Egyéb rész neve Frissítés lett; a „Minden lap bezárása kilépéskor” és a „Fülek
  betöltése induláskor” a Lapok és lapváltó alá került.
- Az asztali és az androidos kiadás buildszáma mostantól közös.

## 4.2-beta6 – (előzetes kiadás)
Csak tesztelésre: a programok frissítésként nem ajánlják fel, közvetlen linkről tölthető le.
- Asztali: a Ctrl+F keresősáv bezárva teljesen eltűnik.
- Asztali: letöltés közben a letöltés gomb megjelenik a sávon, és a letöltés vége után 5 másodperccel eltűnik.

## 4.2-beta5 – (előzetes kiadás)
Csak tesztelésre: a programok frissítésként nem ajánlják fel, közvetlen linkről tölthető le.
- Android: a címsor VPN ikonja egy koppintással kapcsolódik/bont. Ha első alkalommal 4 másodpercen belül
  nem kapcsolódik, megnyílik a Browsec ablaka; az ikon csak akkor világít, ha a VPN tényleg él.

## 4.2-beta4 – (előzetes kiadás)
Csak tesztelésre: a programok frissítésként nem ajánlják fel, közvetlen linkről tölthető le.
- Beépített VPN: Browsec Androidon és asztalon (fiók nélkül), a Proton helyett. Kapcsolódási statisztikát
  küld (a Browsec beállításaiban kikapcsolható), és néhány nagy oldalon saját reklámsávot mutathat.

## 4.2-beta3 – (előzetes kiadás)
Csak tesztelésre: a programok frissítésként nem ajánlják fel, közvetlen linkről tölthető le.
- Android: Proton VPN javítások. Az ablaka rendes lapon nyílik meg (a párbeszédablakban üres maradt), első
  bekapcsoláskor magától megnyílik, és az engedély megadása után a bővítmény újraindul.
- Az asztali és az androidos kiadás buildszáma mostantól közös.

## 4.2-beta2 – (előzetes kiadás)
Csak tesztelésre: a programok frissítésként nem ajánlják fel, közvetlen linkről tölthető le.
- Biztonság: a VPN Meet bővítményt eltávolítjuk (rejtett követő kódot tartalmazott). A VPN mostantól a
  Proton VPN (ingyenes, korlátlan, ingyenes Proton-fiókkal), asztalon és Androidon is.

## 4.2-beta1 – (előzetes kiadás)
Csak tesztelésre: a programok frissítésként nem ajánlják fel, közvetlen linkről tölthető le.
- VPN: a 1VPN helyett a VPN Meet (ingyenes, fiók nélkül), asztalon és Androidon is.
- Android: javítva, hogy a VPN Meet nem kapcsolt be, és a Beállításokból nem nyílt meg a VPN ablaka.
- Asztali: a felső sáv FlowBrowser ikonja egy menüt nyit: FlowBrowser beállítások, Könyvjelzők, Jelszavak,
  Letöltések, Mentett lapcsoportok (almenüben a csoportokkal) és Fiók és szinkron. Ezek gombjai lekerültek
  a felső sávból (a Gombok átrendezésével visszatehetők).
- Asztali: megszűnt a „Kép a képben” gomb a felső sávban; videóknál a címsorban úgyis megjelenik.

## 4.2-alpha2 – (előzetes, teszt kiadás)
Csak tesztelésre: a programok frissítésként nem ajánlják fel, közvetlen linkről tölthető le.
- Asztali: a címsorban újra a lakat látszik (a Firefox 162 pajzs ikonja helyett), és erre kattintva nyílik
  a FlowBrowser tanúsítványablaka.
- VPN: próbaképp újra a 1VPN (fiók nélkül) a Windscribe helyett, asztalon és Androidon is.

## 4.2-alpha1 – (előzetes, teszt kiadás)
Csak tesztelésre: a programok frissítésként nem ajánlják fel, közvetlen linkről tölthető le.
- Asztali (Windows): megújult telepítő a FlowBrowser mostani kinézetében (zöld földgömb ikon, menta
  színek, „FlowBrowser” felirat, éles kép nagy felbontású kijelzőn). Választható asztali és inkognitó
  parancsikon; ha a FlowBrowser fut, a telepítő és az eltávolító megvárja a bezárását.
- Asztali: saját bejelentkezés a szinkronizáláshoz (Fiók és szinkron oldal) a Firefox felülete helyett:
  e-mail és jelszó, az e-mailben kapott megerősítő kód, kétlépcsős azonosítás (hitelesítő alkalmazás vagy
  tartalék kód) és feloldókód is itt adható meg. Bejelentkezve: szinkronizálás most, mit szinkronizáljon,
  eszköznév, kijelentkezés. A Firefox fiókmenüje, a Beállítások › Fiók és szinkron, a profilmenü és a
  „Lapok más eszközökről” oldal is ide vezet. Jelszó nélküli (Google/Apple) fiókhoz megmaradt a
  bejelentkezés a Mozilla oldalán.
- Tanúsítványhiba után „Megnyitás mégis”, asztalin és Androidon is: ha a FlowBrowser egy oldal
  tanúsítványát nem fogadja el, a figyelmeztetés alján egy kattintással mégis megnyitható. Működik a
  szigorú HTTPS-t (HSTS) kérő oldalaknál is, amelyeket eddig semmiképp sem lehetett megnyitni.
  Kivétel: a rögzített tanúsítványú oldalak (pl. Google, Mozilla) és a nem áthidalható hibák.
- A webhely tanúsítványa saját, FlowBrowser stílusú ablakban, asztalin és Androidon is: a címsor lakat
  ikonjára kattintva (asztalin a lapfül menüjéből, Androidon a főmenüből is). Egy pillantással látszik,
  hogy biztonságos-e a kapcsolat, kinek szól a tanúsítvány, ki állította ki, meddig érvényes és milyen
  ellenőrzésen ment át (DV / OV / EV). A Részletek alatt: alternatív nevek, kulcs, aláírás, sorozatszám,
  ujjlenyomatok; asztalin a teljes tanúsítványlánc is. A tanúsítvány másolható (PEM), asztalin menthető,
  Androidon megosztható. Asztalin a Firefox webhelypanelje (engedélyek, sütik) az „Engedélyek és sütik…”
  gombbal érhető el.

## 4.0.139 (asztali) – 2026-12-18
- Kitűzött oldalak: újraindítás után is megmaradnak a helyükön, és megvárják a munkamenet visszaállítását
  (eddig a jelölésük elveszhetett, és megduplázódhattak).

## 4.0.138 (asztali) – 2026-12-18
- Frissítéskeresés javítva: az asztali változat eddig mindig azt írta, hogy „Nem sikerült elérni a
  kiadásokat”, ezért nem jelezte az új verziót. Mostantól megbízhatóan megtalálja.

## 4.0 – 2026-12-18 (Android 4.0.161, asztali 4.0.137)
Az első 4.0-s végleges kiadás – a 4.0-alpha1 … 4.0-beta5 előzetes kiadások minden újdonságával (lásd lent).
- Új név: a Zsen Browserből FlowBrowser lett, minden belső azonosítóval együtt (Android:
  `hu.szsolt.flowbrowser`). Emiatt a régi Zsen Browser fölé nem frissítésként, hanem új alkalmazásként
  települ.
- Frissítés a programból: a FlowBrowser naponta megnézi, van-e újabb verzió.
  - Android: az APK a háttérben letöltődik, a telepítés a rendszer telepítőjével indul (Beállítások ›
    Egyéb › Frissítések). A korábban letöltött APK-k induláskor törlődnek.
  - Asztali: értesítősáv a böngésző tetején; a frissítés abban a formában érkezik, ahogy a FlowBrowser
    telepítve van (Windows-telepítő, hordozható zip, .deb vagy tar.xz).
- Támogatói licenc (FLBR kulcs): Beállítások › Támogatás (Revolut, QR-kód, kulcs aktiválása). Ingyenes
  módban az alap alkalmazásikon és a lekerekített lapfülek használhatók, az inkognitó színei nem
  szabhatók testre, és (asztalin) nincs oldalankénti böngészőazonosítás.
- Új alapbeállítások első indításkor: világos mód, az ikon zöldjéhez illő világos menta színek; keret,
  üveghatás, árnyékolás, animációk, elmosás és a keret nélküli teljes képernyő kikapcsolva. Előre
  felvett gyorshívók: FlowSoft.hu, YouTube, Facebook, pchospital.hu, vmet.hu, Google.
- Kezdőlap lábléce: „Flow” vékonyan, „Browser” vastagon, FlowSoft hivatkozással.
- VPN: a beépített VPN a Windscribe (a korábbi 1VPN ingyenes szerverei már nem működnek).
- Asztali mobil nézet: a lap fix szélességet kap, nem zsugorodik vékony sávvá.
- Debian: javítva, hogy a .deb csomag telepítése hibával leállt.

## 4.0-beta5 – 2026-12-10 (előzetes kiadás)
- Nem aktív lapok altatása: a régóta nem használt lapok memóriát szabadítanak fel (beállítható, kevés
  memóriánál azonnal). Asztalin memóriatakarékos mód és „Memória felszabadítása” is.
- Keresés az oldalon.
- Asztali nézet fülenként (Android), mobil nézet fülenként (asztali).
- Új alapikon: a FlowPhone zöld, hullámos háttere nagyobb földgömbbel.
- Android: a címsor alatti előzmény-javaslatok kisebb betűvel, sűrűbben; a lapváltóban jobbra/balra
  húzással lehet váltani a Fülek és az Inkognitó között.
- Asztali: a kitűzött oldalak nem duplikálódnak újraindításkor.
- Asztali: a gyorshívó mappa animálva nyílik (a kattintás helyéről) és zárul; a mappán kívülre
  kattintva vagy Esc-re bezárul.

## 4.0-beta4 – 2026-12-04 (előzetes kiadás)
- Gyorshívó- és gyorsindító-szinkron: javítva, hogy a bejegyzések megduplázódtak (csak a változás íródik,
  a meglévő duplikátumok összefésülődnek).
- Mentett lapcsoportok eszközönként a saját mappába kerülnek; választható, melyik eszköz csoportjait
  látod, és egy másik eszköz csoportjai is hozzáadhatók.
- Asztali: kitűzött oldalak – a lapsáv elején fixen, indításkor betöltve, automatikus bejelentkezéssel
  (űrlap és HTTP Basic). Oldalsó lapsávnál két oszlopban csempék, fent/lent színes dokk; a csempén a
  megadott név látszik. Kezelés a Beállításokban.

## 4.0-beta3 – 2026-11-27 (előzetes kiadás)
- Négy alternatív alkalmazásikon: Áramlat, Glóbusz, Szalag, Iránytű.
- Android: a Beállítások az asztali mintájára (kategóriasáv, kártyák); a lapváltóban a trapéz, ferde és
  levágott sarkú kártyák sarkai is lekerekítettek.

## 4.0-beta2 – 2026-11-27 (előzetes kiadás)
- Asztali: állítható lapfül-magasság és -szélesség, lapfülek lent is; sok lapnál zsugorodás vagy fix méret
  görgetéssel; a kitűzött kezdőlap nem zárható be.

## 4.0-beta1 – 2026-11-26 (előzetes kiadás)
- Kitűzött kezdőlap a kitűzött lapok elején, kiemelt színátmenetes füllel; kikapcsolva visszakerül.
- Ferde oldalú lapfül és lapváltó kártya (fent vagy lent szélesebb változattal); az árnyék a fül formáját
  követi.
- Asztali: fenti lapsávon is a lapcsoport keretbe foglalja a lapjait.
- Android (táblagép): a lapsáv fülei is a beállított formát kapják; a Mentett csoportok a főmenüből érhetők el.
- Android: egyetlen APK; a letöltött APK-k közvetlen telepítése a Beállításokban kapcsolható (alapból ki).

## 4.0-alpha1 – 2026-11-26 (előzetes kiadás)
- Lapcsoportok szinkronizálása eszközök között.
- Bezáráskori adattörlés, saját inkognitó színek, választható fülforma, kitűzött kezdőlap, animációk.
- Gyorshívók / gyorsindítók bemásolása másik eszközről.
- Android: új gombok a lapváltóban.
- Asztali: saját profilkezelő és indításkori profilválasztó, „Más könyvjelzők” kapcsoló, új link menü,
  átlátszó keret fehér oldalháttérrel, új beállítások.
- Asztali: a VPN üdvözlő lapja magától bezárul.

## 3.5 – 2026-11-22
- Gyorshívók szinkronizálása könyvjelzőkön át, eszközönként (az asztali és az Android közös formátumban).
- Szabad színkeverés: színenkénti fényerő, pontos szín hexában.
- Asztali: oldalankénti böngészőazonosítás (Chrome, Edge, Safari, Firefox Windows, Internet Explorer).
- Android: a Play Protect miatt az app nem kér telepítési engedélyt; a letöltött APK a rendszer
  Letöltések alkalmazásából telepíthető.

## 3.2 (asztali) – 2026-11-20
- Saját előzménynézet és más eszközök lapjai.
- Lapcsoportok: lapfül méretű színes fejléc (név balra, ✕ jobbra) a gyors bezáráshoz, színes keret a csoport
  lapjai körül.
- Húzás külső alkalmazásokból.
- Az oldalsáv kulcs ikonja a saját jelszókezelőt nyitja; a felesleges oldalsáv-gombok elrejtve.

## 3.0 – 2026-11-18
- Új név és ikon: FlowBrowser (korábban Zsen Browser).
- Üveghatás és árnyékolás.
- Inkognitó lapok, gyorsindítók megnyitása inkognitóban.
- Profilok és profilváltó.
- Android: új letöltéskezelő.

## Korábbi verziók (Zsen Browser)
A 3.0 előtt az Android és az asztali változat külön verziószámot használt.

### Android

#### 2.6 – 2026-11-15
- Pakli lapváltó az Android legutóbbi alkalmazások stílusában; az aktuális lap nincs bekeretezve.
- A GeckoView motor ismét mindig a legfrissebb.

#### 2.5 – 2026-11-13
- Csoportosítható lapfülek, megjegyzett lapcsoportok (bezárás után is visszahívhatók).
- Link menü hosszú nyomásra: új lapon, lapcsoportban, új lapcsoportban, inkognitóban.
- HTTP-hitelesítés (bejelentkező ablak) kezelése.
- QR-kód olvasó; kamera és mikrofon a weboldalaknak; fájlfeltöltés galériából és kamerával.
- Teljes képernyős mód (videó és menü), kilépés a Vissza gombbal; megerősítés jelszó törlése előtt.

#### 2.4 – 2026-11-10
- Választható könyvjelzősáv (az asztalival szinkronban), gyors kapcsoló a menüben.

#### 2.3 – 2026-11-10
- Saját mentettjelszó-választó a billentyűzet fölött, törléssel és ideiglenes elrejtéssel.
- Minden lap bezárása kilépéskor (beállítás).

#### 2.2 – 2026-11-09
- Beépített VPN (fiók nélkül), kapcsoló a címsor mellett.
- Magyar hibaoldal, ha egy oldal nem tölthető be.
- Lapváltó: animált nyitás és zárás (a lap a kártyájába zsugorodik).

#### 2.1 – 2026-11-09
- Lapváltó stílusok: Alap, Pakli, Mozaik (2–4 oszlop), Lista.
- A lapsáv fent is lehet.

#### 2.0 – 2026-11-09
- Táblagép mód oldalsó vagy alsó lapsávval; átméretezhető oldalsáv; a címsor fent vagy lent.

#### 1.8 – 1.9 – 2026-11-09
- Kezdőlap: méretezhető gyorshívók előnézettel és mappákkal, átrendezés húzással, választható keresősáv.
- Hosszú nyomás a Kezdőlap gombon: az aktuális oldal felvétele a kezdőlapra.
- Simább görgetés.

#### 1.0 – 1.7 – 2026-11-08
- GeckoView alapú böngésző saját keretszínnel (színkör, színátmenet, átlátszóság), sötét móddal és
  elmosható háttérrel.
- Gyorsindító kezdőlap, választható keresőmotor.
- Több lap, teljes képernyős és iPhone-stílusú fülváltó, lapváltás oldalra húzással a címsoron.
- Könyvjelzők mappákkal, jelszavak, előzmények, Mozilla-fiók és Sync.
- Inkognitó mód, bekapcsolható hirdetésblokkoló (uBlock Origin + követésvédelem).
- Letöltéskezelő, lehúzással frissítés, előzmény-javaslatok a címsor fölött, letöltött adatmennyiség.

### Asztali

#### 2.3 – 2026-11-16
- Saját stílusú jobb klikkes menük (lapfül, link, kép).

#### 2.2 – 2026-11-11
- Az új lap gomb jobb klikkes menüje (inkognitó lap), Internet Explorer kompatibilis mód.

#### 2.1 – 2026-11-11
- Teljes képernyő keret nélkül (beállítás), kép a képben videóablak.

#### 2.0 – 2026-11-10
- Saját könyvjelző- és jelszókezelő importtal és exporttal.
- Lapcsoportok, megjegyzett lapcsoportok; HTTP-hitelesítés bejelentkező ablakkal.
- A letöltéskezelő újraindítás után is megőrzi a korábbi letöltéseket.

#### 1.1 – 1.3 – 2026-11-09 – 2026-11-10
- Beépített VPN (fiók nélkül).
- A választott színekből színezett menük és felugrók, saját stílusú címsor-legördülő.
- Könyvjelzősáv kapcsoló, minden lap bezárása kilépéskor.

#### 1.0 – 2026-11-09
- Az első asztali kiadás: Firefox alapú, magyar nyelvű böngésző Windowsra és Debian/Ubuntura, saját
  kezdőlappal, letöltéskezelővel és színekkel.
