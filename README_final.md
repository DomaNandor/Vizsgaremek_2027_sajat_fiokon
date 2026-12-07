# ElectroDesign Production Manager

**Projekt típusa:** Szoftverfejlesztési vizsgaremek\
**Projektstátusz:** Tervezési szakasz\
**Cél:** Az ElectroDesign elektronikai gyártási folyamatainak belső
digitális támogatása\
**Tervezett architektúra:** Kliens--szerver alkalmazás REST API-val

## Tartalomjegyzék

1.  [A projekt bemutatása](#a-projekt-bemutatása)
2.  [A megoldandó probléma és a projekt
    célja](#a-megoldandó-probléma-és-a-projekt-célja)
3.  [Tervezett fő funkciók](#tervezett-fő-funkciók)
4.  [Felhasználói szerepkörök](#felhasználói-szerepkörök)
5.  [Tervezett technológiák](#tervezett-technológiák)
6.  [Rendszerfelépítés](#rendszerfelépítés)
7.  [Adatbázis-terv](#adatbázis-terv)
8.  [Egyed--kapcsolat diagram](#egyedkapcsolat-diagram)
9.  [Biztonság és adatvédelem](#biztonság-és-adatvédelem)
10. [Tesztelési terv](#tesztelési-terv)
11. [Fejlesztési ütemterv](#fejlesztési-ütemterv)
12. [Vizsgaremekhez elkészítendő átadási
    csomag](#vizsgaremekhez-elkészítendő-átadási-csomag)
13. [Csapatmunka és
    projektmenedzsment](#csapatmunka-és-projektmenedzsment)
14. [Vizsgabemutató](#vizsgabemutató)
15. [Várható eredmény](#várható-eredmény)
16. [Projektstátusz és tervezési
    megjegyzés](#projektstátusz-és-tervezési-megjegyzés)

------------------------------------------------------------------------

## A projekt bemutatása

Az ElectroDesign Production Manager egy tervezett, webalapú belső
vállalatirányítási alkalmazás, amely az elektronikai készülékek
gyártásához kapcsolódó készletek, termékek, vevők, megrendelések és
gyártási feladatok kezelését támogatja.

A vállalkozás elektronikai eszközöket állít össze, többek között
Raspberry Pi-alapú megoldásokat, amelyekhez saját fejlesztésű programkód
és meghatározott alkatrészek, illetve összeállítási lépések
tartozhatnak. A rendszer célja, hogy ezek az információk egy egységes,
kereshető és jogosultságokkal védett felületen legyenek
nyilvántarthatók.

A projekt nem csupán nyilvános céges bemutatkozó oldal: elsődleges része
egy bejelentkezés után elérhető, belső munkát támogató alkalmazás. Az
`electrodesign.hu` domain a későbbiekben lehetséges közzétételi
helyszínként szolgálhat, a telepítés és a domain beállításai azonban
külön egyeztetést igényelnek.

## A megoldandó probléma és a projekt célja

A gyártási munkához többféle adatot kell összehangolni: milyen
alkatrészek állnak rendelkezésre, melyik terméket kell legyártani,
melyik megrendelőnek és határidőre készül a termék, milyen
szoftververzió kerül az eszközre, valamint megtörtént-e az ellenőrzése.

A rendszer célja, hogy ezek az adatok egy helyen legyenek kezelhetők,
csökkentse a kézi nyilvántartásokból adódó hibákat, és segítse a
gyártási folyamat állapotának követését.

A konkrét folyamatokat és szerepköröket a fejlesztés elején a
vállalkozás tényleges munkamenetével egyeztetni kell.

## Tervezett fő funkciók

### Bejelentkezés és jogosultságkezelés

-   Bejelentkezés és kijelentkezés.
-   Felhasználói fiókok kezelése.
-   Szerepkörök és hozzáférési jogosultságok, például adminisztrátor,
    készletkezelő és gyártási munkatárs.
-   A felhasználók csak a szerepkörük szerint engedélyezett műveleteket
    végezhetik el.

### Alkatrész- és készletnyilvántartás

-   Elektronikai alkatrészek és egyéb készletelemek nyilvántartása.
-   Cikkszám, megnevezés, kategória, mértékegység és aktuális készlet
    megadása.
-   Bevételezések és készletcsökkenések naplózása.
-   Minimális készletszint meghatározása és alacsony készletre
    figyelmeztetés.
-   Beszállítói adatok és beszerzési információk rögzítése.
-   Keresés, szűrés és készletmozgási előzmények megtekintése.

### Termékek és összeállítási jegyzékek

-   Gyártott termékek és termékváltozatok nyilvántartása.
-   Termékenként a felhasznált alkatrészek és azok darabszámának
    rögzítése (anyagjegyzék / BOM).
-   A termék összeállításához szükséges főbb munkalépések meghatározása.
-   A termékhez tartozó szoftver vagy firmware verziójának azonosítása.
-   A termék dokumentációjára vagy a forráskód-tárolóra mutató
    hivatkozás rögzítése, bizalmas forráskódok közvetlen tárolása
    helyett.

### Megrendelők és megrendelések

-   Megrendelők adatainak nyilvántartása.
-   Megrendelések létrehozása, szerkesztése és megtekintése.
-   Megrendelési tételek, darabszámok, határidők és megjegyzések
    kezelése.
-   Megrendelések állapotának követése, például új, visszaigazolt,
    gyártás alatt, ellenőrzés alatt, készre jelentett és lezárt.
-   Kapcsolat a megrendelés, a legyártandó termék és a gyártási feladat
    között.

### Gyártási feladatok és státuszkövetés

-   Gyártási munkalap létrehozása egy megrendeléshez vagy termékhez.
-   A gyártási feladat felelősének, darabszámának és tervezett
    határidejének rögzítése.
-   A folyamatlépések és azok állapotának követése, például előkészítés,
    összeszerelés, programozás, tesztelés és csomagolás.
-   Felhasznált alkatrészek mennyiségének követése.
-   Figyelmeztetés, ha a gyártáshoz nem áll rendelkezésre elegendő
    készlet.
-   Áttekintő oldal az aktív, késésben lévő és befejezett munkákról.

### Eszközazonosítás és minőség-ellenőrzés

-   Egyedi gyártási vagy sorozatszám rögzítése, amennyiben a vállalkozás
    folyamata ezt igényli.
-   Az adott eszközhöz telepített szoftver-/firmware-verzió rögzítése.
-   Teszteredmények és az ellenőrzés dátumának dokumentálása.
-   Hiba esetén megjegyzés és javításra váró státusz rögzítése.
-   A termék gyártási előzményeinek visszakereshetősége.

### Áttekintő felület és kimutatások

-   Aktív megrendelések és gyártási munkák száma.
-   Határidőhöz közeledő vagy késésben lévő munkák.
-   Alacsony készletű alkatrészek listája.
-   A készlet, a megrendelések és a gyártási állapotok kereshető listái.
-   Egyszerű, időszakra szűrhető kimutatások.

## Felhasználói szerepkörök

A végleges szerepköröket a tényleges munkafolyamatokkal kell egyeztetni.
Kiinduló tervként:

-   **Adminisztrátor:** felhasználók, szerepkörök és rendszeradatok
    kezelése.
-   **Készletkezelő:** alkatrészek, beszállítók és készletmozgások
    kezelése.
-   **Gyártási munkatárs:** gyártási feladatok, szerelési lépések és
    teszteredmények rögzítése.
-   **Megrendeléskezelő:** megrendelők és megrendelések kezelése.

Kisebb csapat esetén egy személy több szerepkört is betölthet.

## Tervezett technológiák

-   **Frontend:** React és TypeScript.
-   **Backend:** C# és ASP.NET Core Web API.
-   **Adatbázis:** PostgreSQL.
-   **Adatbázis-hozzáférés:** Entity Framework Core.
-   **Kommunikáció:** REST API, a végpontok dokumentálásához
    OpenAPI/Swagger.
-   **Verziókezelés és csapatmunka:** Git és GitHub.
-   **Tesztelés:** automatizált backendtesztek és frontendtesztek.

A pontos keretrendszer- és csomagverziókat a fejlesztés kezdetén
rögzítjük. A technológiai terv a fejlesztés során az iskola elvárásaihoz
és a rendelkezésre álló környezethez igazítható.

## Rendszerfelépítés

A tervezett megoldás három fő komponensből áll:

1.  **Kliensoldali webalkalmazás:** reszponzív felület asztali
    számítógépre, tabletre és mobiltelefonra.
2.  **Szerveroldali REST API:** az üzleti logika, validálás,
    jogosultság-ellenőrzés és adatbázis-műveletek kezelése.
3.  **Adatbázis:** a felhasználók, termékek, készlet, megrendelések,
    gyártási munkák és teszteredmények tárolása.

## Adatbázis-terv

A végleges táblák és kapcsolatok az igényfelmérés után készülnek el.

**Adatbázismodell-diagram:**

> \[Adatbázismodell-diagram feltöltési helye\]

## Egyed--kapcsolat diagram

**ER-diagram:**

> \[ER-diagram feltöltési helye\]

## Adatbázistáblák

Tervezett főbb entitások:

-   `Users` és `Roles` -- felhasználók és jogosultságok.
-   `Customers` -- megrendelők.
-   `Suppliers` -- beszállítók.
-   `Components` -- készletezett alkatrészek.
-   `StockMovements` -- bevételezési és készletcsökkenési események.
-   `Products` -- gyártott termékek és változatok.
-   `ProductBOMItems` -- a termékhez szükséges alkatrészek és
    mennyiségek.
-   `SoftwareReleases` -- termékekhez kapcsolt
    szoftver-/firmware-verziók vagy verzióhivatkozások.
-   `Orders` és `OrderItems` -- megrendelések és tételeik.
-   `ProductionJobs` -- gyártási munkák.
-   `ProductionSteps` -- munkafázisok és azok állapotai.
-   `SerialUnits` -- egyedi gyártási egységek, ha szükséges.
-   `TestResults` -- ellenőrzési eredmények.

Az adatbázisterv része lesz az entitások közötti kapcsolatok, az
elsődleges és idegen kulcsok, valamint a fontosabb adatintegritási
szabályok meghatározása.

## Biztonság és adatvédelem

-   Hitelesítés és szerveroldali jogosultság-ellenőrzés.
-   Bemeneti adatok validálása.
-   A megrendelői és belső üzleti adatokhoz való hozzáférés korlátozása.
-   Jelszavak biztonságos, megfelelő hash-eléssel történő tárolása;
    nyers jelszavak nem kerülhetnek az adatbázisba.
-   Titkos kulcsok, jelszavak és hozzáférési tokenek nem kerülhetnek a
    GitHub-repóba.
-   Hibakezelés és lényeges adatváltozások követhető naplózása.
-   Fejlesztési és tesztelési célra valós ügyféladatok helyett
    tesztadatok használata.

## Tesztelési terv

A projekt része lesz a tesztkód és az elvégzett tesztek eredményeit
bemutató dokumentáció.

Tervezett ellenőrzések:

-   **Egységtesztek:** készletmennyiség ellenőrzése, jogosultsági és
    státuszváltási szabályok.
-   **API-integrációs tesztek:** végpontok, adatbázis-műveletek és hibás
    kérések kezelése.
-   **Felhasználói folyamatok tesztelése:** megrendelés felvitele,
    gyártási munka indítása, alkatrészek felhasználása és tesztelés
    lezárása.
-   **Reszponzivitás ellenőrzése:** a fő műveletek használhatósága
    asztali és mobil méretű képernyőn.
-   **Jogosultsági tesztek:** annak ellenőrzése, hogy egy felhasználó ne
    férhessen hozzá nem engedélyezett műveletekhez vagy adatokhoz.

## Fejlesztési ütemterv

1.  **Igényfelmérés:** a tényleges készletkezelési, megrendelési és
    gyártási folyamatok egyeztetése.
2.  **Rendszertervezés:** követelmények, felhasználói szerepkörök,
    képernyőtervek és adatbázismodell elkészítése.
3.  **Alapok:** adatbázis, REST API, bejelentkezés és jogosultságkezelés
    kialakítása.
4.  **Készlet és termékek:** alkatrésznyilvántartás, készletmozgások,
    termékek és anyagjegyzékek fejlesztése.
5.  **Megrendelések és gyártás:** megrendelések, gyártási munkák és
    státuszkövetés megvalósítása.
6.  **Tesztelés és reszponzivitás:** automatizált tesztek, hibajavítás
    és mobilos használat ellenőrzése.
7.  **Dokumentáció:** adatbázisdiagram, adatbázis-export, műszaki és
    felhasználói dokumentáció, teszteredmények.
8.  **Bemutatás:** használati forgatókönyvek előkészítése, magyar nyelvű
    gyakorlati bemutató és angol nyelvű ismertető.

A funkciók pontos sorrendje és terjedelme a rendelkezésre álló idő és a
csapat létszáma alapján véglegesítendő.

## Vizsgaremekhez elkészítendő átadási csomag

A projekt végére az alábbi anyagok elkészítése tervezett:

-   A teljes, rendezett forráskód.
-   Az adatbázismodell diagramja.
-   Az adatbázis exportfájlja (`dump`).
-   A szoftver műszaki dokumentációja, benne a cél, a komponensek, a
    technikai feltételek és a működés rövid ismertetésével.
-   Telepítési, indítási és felhasználói útmutató.
-   A tesztek forráskódja.
-   A teszteredmények dokumentációja.
-   A csapaton belüli feladatmegosztás, az egyéni szerepek és a használt
    projektmenedzsment-eszközök bemutatása.

Mivel a jelenlegi terv reszponzív webalkalmazás, natív asztali
telepítőkészlet nem tervezett. Amennyiben a végleges
követelményértelmezés vagy az oktatói egyeztetés más kliensformát ír
elő, a tervet ehhez kell igazítani.

## Csapatmunka és projektmenedzsment

A vizsgaremeket a követelményeknek megfelelő 2--3 fős fejlesztőcsapat
készíti. A munkát Git és GitHub segítségével követjük, a feladatokat
pedig előre meghatározott mérföldkövek és felelősök szerint osztjuk fel.

A repóban dokumentálni kell a csapattagok feladatait, a fejlesztési
folyamat során betöltött szerepüket és a használt
projektmenedzsment-eszközöket. A konkrét feladatmegosztás a csapat
végleges összetételéhez igazítandó.

## Vizsgabemutató

A bemutató a rendszer célját, műszaki megvalósítását, működését és
forráskódját ismerteti, valamint kitér a csapaton belüli
munkamegosztásra és a használt projektmenedzsment-eszközökre.

A követelménydokumentumban szereplő elvárás szerint 3--5 perces, angol
nyelvű ismertetővel is készülni kell a szoftver céljáról és működéséről,
valamint angolul válaszolni kell a vizsgáztató végfelhasználói szerepben
feltett kérdéseire.

## Várható eredmény

A projekt eredménye egy tesztelt és dokumentált, adatbázis-alapú, REST
API-val működő belső webalkalmazás, amely az elektronikai termékek,
alkatrészek, megrendelések és gyártási munkák nyilvántartását támogatja.

A rendszer célja a gyártási folyamat áttekinthetőségének javítása, a
készlet- és rendelési információk összekapcsolása, valamint a gyártott
eszközök és a hozzájuk kapcsolódó szoftververziók követhetőségének
támogatása.

## Projektstátusz és tervezési megjegyzés

**Jelenlegi állapot:** tervezési szakasz. A README a tervezett
funkciókat írja le; a megvalósítás és a tesztelés még nem tekinthető
befejezettnek.
