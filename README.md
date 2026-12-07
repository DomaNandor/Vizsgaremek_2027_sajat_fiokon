# ElectroDesign weboldal és raktárkezelő demó

Ez a mappa az ElectroDesign publikus bemutatkozó oldalát és egy külön adminisztrációs próbaoldalt tartalmaz. A raktárkezelő jelenleg frontend-demó: a böngésző helyi tárhelyét használja, nem csatlakozik a vállalkozás valódi adataihoz.

## Indítás

- Csomagold ki a projektet.
- Nyisd meg a mappát Visual Studio Code-ban.
- Indítsd el az `index.html` fájlt Live Serverrel, vagy használj más egyszerű helyi webszervert.
- A főoldal navigációjában válaszd az **Admin belépés** lehetőséget.

## Teszt belépési adatok

- Felhasználónév: `admin`
- Jelszó: `Electro2026!`

A belépési adatok a `js/config.js` fájlban módosíthatók. Ez a megoldás kizárólag bemutatásra alkalmas. A felhasználónév és jelszó a kliensoldali JavaScriptből kiolvasható, a `sessionStorage` pedig nem biztosít valódi hozzáférés-védelmet. Éles rendszerben szerveroldali hitelesítésre, jelszóhash-elésre, jogosultság-ellenőrzésre és védett API-végpontokra van szükség.

## Raktárkezelő demó

- Minta elektronikai alkatrészek és Raspberry Pi eszközök listája.
- Készletmennyiség növelése és csökkentése.
- Minimumkészlet alapján alacsony készlet és elfogyott állapot jelzése.
- Keresés cikkszám, név, beszállító vagy tárolóhely alapján.
- Kategória és készletállapot szerinti szűrés.
- Új alkatrész felvétele cikkszámmal, kategóriával, mennyiséggel és tárolóhellyel.
- Készletmozgások naplója.
- Demóadatok visszaállítása.
- Mobilon is használható, reszponzív adminfelület.

A raktáradatok a böngésző `localStorage` tárhelyére kerülnek, ezért ugyanabban a böngészőben és eszközön újranyitás után is megmaradnak. Másik eszközön nem jelennek meg, és a böngésző tárhelyének törlésével elveszhetnek.

## Fájlok

- `index.html` – publikus céges weboldal.
- `admin.html` – adminisztrátori belépés.
- `raktar.html` – raktárkezelő demófelület.
- `adatkezeles.html` – kitöltendő adatkezelési mintaszöveg.
- `css/style.css` – publikus oldal stílusai.
- `css/admin.css` – belépési és raktárkezelő felület stílusai.
- `js/main.js` – publikus oldal működése.
- `js/admin-login.js` – demó belépés.
- `js/warehouse.js` – raktárkezelő interakciók és helyi mintaadatok.
- `js/config.js` – cégadatok és demó belépési adatok.
- `assets/` – logó és favicon.

## Élesítés előtt

- A `js/config.js` fájlban add meg a vállalkozás tényleges elérhetőségeit.
- Az adatkezelési tájékoztatót jogilag ellenőrzött, valós cégadatokkal kell kiegészíteni.
- A kapcsolatfelvételi űrlap jelenleg a látogató levelezőprogramját nyitja meg; szerveroldali üzenetküldés nincs mögötte.
- A raktárkezelőt valódi használat előtt össze kell kötni szerveroldali REST API-val és adatbázissal.
- Az admin belépést a frontendből át kell helyezni a backendbe. A mostani demo hitelesítés éles környezetben nem használható.
