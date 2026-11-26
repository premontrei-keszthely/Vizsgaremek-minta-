# AutoProject – Autókereskedés ügyviteli REST API

> **Projektterv:** új és használt autók nyilvántartása, készletkezelése és értékesítésének támogatása MySQL, Node.js, Express és React segítségével.

![MySQL](https://img.shields.io/badge/MySQL-adatbázis-4479A1?logo=mysql&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-backend-339933?logo=nodedotjs&logoColor=white) ![React](https://img.shields.io/badge/React-frontend-149ECA?logo=react&logoColor=white) ![Állapot](https://img.shields.io/badge/%C3%A1llapot-tervez%C3%A9s_alatt-orange)

## 📑 Tartalomjegyzék

1. [A projekt célja](#a-projekt-célja)
2. [Funkcionális követelmények](#funkcionális-követelmények)
3. [Rendszerarchitektúra](#rendszerarchitektúra)
4. [Adatmodell](#adatmodell)
5. [Egyed–kapcsolat diagram](#egyedkapcsolat-diagram)
6. [Adatbázistáblák](#adatbázistáblák)
7. [REST API terv](#rest-api-terv)
8. [React felület](#react-felület)
9. [Projektstruktúra](#projektstruktúra)
10. [Fejlesztési ütemterv](#fejlesztési-ütemterv)
11. [Üzleti szabályok](#üzleti-szabályok)
12. [Tesztelési terv](#tesztelési-terv)
13. [Dokumentáció és források](#dokumentáció-és-források)
14. [Projektcsapat és feladatmegosztás](#projektcsapat-és-feladatmegosztás)
15. [Telepítés és futtatás](#telepítés-és-futtatás)
16. [Átadási feltételek](#átadási-feltételek)

---

## A projekt célja

Az AutoProject egy autókereskedés belső ügyviteli alkalmazásának **tervezett** megoldása. Kezeli az új és használt autókat, a telephelyeket, az ügyfeleket és az értékesítéseket. A React a felhasználói felületet, a Node.js + Express a REST API-t, a MySQL pedig az adatok tartós tárolását biztosítja.

### Célcsoport és oktatási célok

Az alkalmazás tervezett felhasználói a kereskedés munkatársai és vezetői. A fejlesztési projekt a szoftverfejlesztő és -tesztelő képzésben gyakoroltatja az adatbázis-tervezést, az SQL-t, a REST API készítését, a React komponenseket, a tesztelést és a dokumentálást.

**Tervezett végeredmény:** az értékesítő rögzíthet egy autót, kereshet a készletben, kezelheti az ügyfelet, majd lezárhatja az értékesítést. A vezető megtekintheti a készlet- és értékesítési statisztikákat.

> [!NOTE]
> Ez a README jelenleg a projekt **tervét** dokumentálja. A backend, a frontend, az adatbázis-scriptek és a Docker-konfiguráció későbbi megvalósítási lépések; jelenleg nem állítjuk, hogy futtatható alkalmazás tartozik a csomaghoz.

## Funkcionális követelmények

| Modul | Elvárt funkció |
|---|---|
| Autók | Új és használt autók felvitele, szerkesztése, listázása |
| Keresés | Márka, típus, évjárat, ár és állapot szerinti szűrés |
| Készlet | Elérhető, lefoglalt, eladott státusz |
| Telephelyek | Autók telephely szerinti nyilvántartása |
| Ügyfelek | Vevők és érdeklődők adatainak kezelése |
| Értékesítés | Eladás rögzítése és készletfrissítés |
| Statisztika | Készletérték, darabszám, bevétel |
| Felhasználók | Adminisztrátor és értékesítő szerepkör |

## Rendszerarchitektúra

```mermaid
flowchart TD
    R["React frontend"] -->|"HTTP / JSON"| N["Node.js + Express REST API"]
    N -->|"SQL"| M[("MySQL")]
    P["phpMyAdmin"] --> M
```

A frontend nem csatlakozik közvetlenül az adatbázishoz. A backend ellenőrzi a kéréseket, végrehajtja az üzleti szabályokat, majd JSON-választ ad.

## Adatmodell

Az adatmodell a táblák fontosabb oszlopait, adattípusait, valamint az elsődleges (`PK`) és idegen (`FK`) kulcsokat mutatja.

![AutoProject MySQL adatmodell](docs/images/adatmodell.png)

**[Adatmodell megnyitása teljes méretben](docs/images/adatmodell.png)**

## Egyedkapcsolat diagram

Az ER-diagram a rendszer üzleti egyedeit és a közöttük lévő kapcsolatokat mutatja. A `0..1` azt jelenti, hogy egy autóhoz legfeljebb egy értékesítési rekord tartozhat; az eladásig egy sem.

![AutoProject egyed-kapcsolat diagram](docs/images/egyed_kapcsolat.png)

**[Egyed–kapcsolat diagram megnyitása teljes méretben](docs/images/egyed_kapcsolat.png)**

## Adatbázistáblák

<details>
<summary><strong>autok</strong> – járművek</summary>

`id` (PK), `telephely_id` (FK), `marka`, `tipus`, `evjarat`, `ar`, `szin`, `allapot`, `kilometer`, `alvazszam`, `statusz`.

- `allapot`: `uj` vagy `hasznalt`.
- `statusz`: `elerheto`, `lefoglalt` vagy `eladott`.
- `alvazszam`: ha megadott, egyedi.

</details>

<details>
<summary><strong>telephelyek</strong> – tárolási helyek</summary>

`id` (PK), `megnevezes`, `cim`. Egy telephelyen több autó lehet.

</details>

<details>
<summary><strong>ugyfelek</strong> – vásárlók</summary>

`id` (PK), `nev`, `telefon`, `email`, `cim`. Egy ügyfél több autót is vásárolhat külön értékesítésekben.

</details>

<details>
<summary><strong>ertekesitesek</strong> – lezárt eladások</summary>

`id` (PK), `auto_id` (FK, UNIQUE), `ugyfel_id` (FK), `felhasznalo_id` (FK), `eladas_datum`, `eladasi_ar`.

Az egyedi `auto_id` biztosítja, hogy a tervezett nyilvántartásban ugyanaz az autó ne szerepelhessen két lezárt értékesítésben.

</details>

<details>
<summary><strong>felhasznalok</strong> – munkatársak</summary>

`id` (PK), `nev`, `email`, `jelszo_hash`, `szerepkor`.

A jelszót csak ellenőrzésre alkalmas, korszerű hash formájában szabad tárolni.

</details>

## REST API terv

| Metódus | Végpont | Feladat |
|---|---|---|
| `GET` | `/api/autok` | Autók listázása |
| `GET` | `/api/autok/:id` | Egy autó lekérdezése |
| `POST` | `/api/autok` | Új autó rögzítése |
| `PUT` | `/api/autok/:id` | Teljes módosítás |
| `PATCH` | `/api/autok/:id` | Részleges módosítás |
| `DELETE` | `/api/autok/:id` | Törlés, ha megengedett |
| `GET` | `/api/autok?marka=Ford` | Márka szerinti szűrés |
| `GET` | `/api/autok?maxAr=5000000` | Felső árhatár |

Későbbi végpontcsoportok: `/api/ugyfelek`, `/api/telephelyek`, `/api/ertekesitesek`, `/api/statisztikak`, `/api/auth`.

<details>
<summary><strong>Példa HTTP-kérés és tervezett válasz</strong></summary>

```http
GET /api/autok?marka=Toyota&maxAr=6000000
```

```json
[
  {
    "id": 12,
    "marka": "Toyota",
    "tipus": "Corolla",
    "evjarat": 2020,
    "ar": 5490000,
    "allapot": "hasznalt",
    "kilometer": 68000,
    "statusz": "elerheto"
  }
]
```

</details>

## React felület

A tervezett oldalak: **vezérlőpult**, **autólista**, **autó adatlap**, **autó felvitele**, **ügyfelek**, **értékesítés**, **statisztikák** és **bejelentkezés**. A felületek külön jelezzék a betöltés, mentés, sikertelen kérés és üres találat állapotát.

## Projektstruktúra

```text
AutoProject/
├── Backend/
│   └── src/
│       ├── config/
│       ├── routes/
│       ├── controllers/
│       ├── services/
│       ├── models/
│       ├── middleware/
│       └── app.js
├── Frontend/
│   └── src/
├── database/
│   ├── schema.sql
│   └── seed.sql
├── docs/
│   └── images/
│       ├── adatmodell.png
│       └── egyed_kapcsolat.png
├── compose.yaml
└── README.md
```

*A fenti fa a későbbi teljes alkalmazás célstruktúrája. A most átadott dokumentációs csomag a README-t és a két képet tartalmazza.*

## Fejlesztési ütemterv

| Szakasz | Tanóra |
|---|---:|
| Követelmények és specifikáció | 3 |
| Adatbázis-tervezés | 6 |
| MySQL és SQL-lekérdezések | 6 |
| Express előkészítése | 3 |
| Autók REST API | 9 |
| Keresés és szűrés | 6 |
| Ügyfelek, telephelyek, értékesítés | 9 |
| React alapok | 6 |
| React–API integráció | 9 |
| Hitelesítés és jogosultságok | 6 |
| Docker és tesztelés | 6 |
| Dokumentáció és projektvédés | 6 |
| **Összesen** | **75** |

## Üzleti szabályok

- Eladott autót nem lehet még egyszer eladni.
- A tényleges eladási ár független a hirdetési ártól.
- Negatív ár vagy kilométeróra-állás nem engedélyezett.
- A backend minden bemeneti adatot ellenőriz, és paraméterezett SQL-lekérdezéseket használ.
- Az eladás rögzítése és az autó státuszának átállítása **egy tranzakcióban** történik.
- Az ügyféladatokat megfelelő jogosultság és adatvédelmi szabályok szerint kezeljük.
- A lezárt értékesítési adatok megőrzése elsőbbséget élvez a fizikai törléssel szemben.

## Tesztelési terv

- [ ] Az adatbázis táblái és kulcsai létrejönnek.
- [ ] `GET /api/autok` működik.
- [ ] Hibás azonosítóra `404` érkezik.
- [ ] Új autó felvitele után `201` érkezik.
- [ ] Hibás adatokra ellenőrzési hiba érkezik.
- [ ] A React autólista megjeleníti az API válaszát.
- [ ] Egy eladott autó újraértékesítését a backend megakadályozza.
- [ ] Sikertelen tranzakció után az adatok változatlanok maradnak.
- [ ] A Docker Compose szolgáltatásai sikeresen elindulnak.

## Dokumentáció és források

- [Express útvonalkezelés](https://expressjs.com/en/guide/routing/)
- [React hivatalos oktatóanyag](https://react.dev/learn)
- [MySQL tranzakciók](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-model.html)
- [Docker Compose](https://docs.docker.com/compose/gettingstarted/)

## Projektcsapat és feladatmegosztás

Háromfős tanulói csoport esetén az alábbi felelősségi körök alkalmazhatók. A tervezés és a tesztelés közös feladat; a szerepkörök a projekt során cserélhetők.

| Szerepkör | Elsődleges feladat |
|---|---|
| Adatbázis-fejlesztő | ER-modell, SQL-scriptek, kulcsok, tesztadatok |
| Backend-fejlesztő | Express API, üzleti logika, hitelesítés, API-tesztek |
| Frontend-fejlesztő | React felület, űrlapok, API-integráció, felhasználói tesztek |

### Verziókezelési munkamenet

1. Egy feladathoz külön fejlesztői ág (`feature/...`) készül.
2. A módosítást a fejlesztő teszteli és dokumentálja.
3. Pull requestben történik a kódellenőrzés.
4. A jóváhagyott változtatás a `main` ágba kerül.
5. A projekt állapota a README tesztelési ellenőrzőlistájában követhető.

## Telepítés és futtatás

> [!IMPORTANT]
> **Ez a fejezet előkészítés.** A jelenlegi dokumentációs csomag még nem tartalmazza a futtatáshoz szükséges backend- és frontend-projektet, illetve a `compose.yaml` fájlt. Az alábbi eljárás csak a megvalósítás után lesz használható.

### Tervezett fejlesztői környezet

- Node.js és npm
- MySQL adatbázis
- Visual Studio Code
- Postman (API-teszteléshez)
- Docker Desktop és Docker Compose (konténeres futtatáshoz)

### Tervezett indítási folyamat

1. A GitHub-repozitórium klónozása.
2. Környezeti változók beállítása `.env.example` alapján.
3. A MySQL-adatbázis inicializálása a `database/schema.sql` és `database/seed.sql` fájlokkal.
4. A Node.js backend függőségeinek telepítése és szerver indítása.
5. A React frontend függőségeinek telepítése és fejlesztői szerver indítása.
6. A REST API és a böngészős felület ellenőrzése.

A pontos parancsokat a tényleges projektfájlok elkészítése után dokumentáljuk, hogy a README ne tartalmazzon nem működő utasításokat.

## Átadási feltételek

Az 1.0-s verzió akkor tekinthető elkészültnek, ha:

- [ ] Az adatbázis új környezetben létrehozható és feltölthető.
- [ ] A REST API összes tervezett CRUD művelete dokumentált és tesztelt.
- [ ] A React felület támogatja az autók keresését és felvitelét.
- [ ] Az értékesítés során az adatbázis-tranzakció megakadályozza a félkész állapotot.
- [ ] A jogosulatlan hozzáférést a backend visszautasítja.
- [ ] Az alkalmazás dokumentált módon elindítható.
- [ ] Elkészült a tesztjegyzőkönyv és a projektbemutató.

### Értékelés

| Terület | Pont |
|---|---:|
| Adatbázis és SQL | 20 |
| Node.js REST API | 25 |
| React frontend | 20 |
| Integráció | 15 |
| Tesztelés és hibakezelés | 10 |
| Dokumentáció és projektvédés | 10 |
| **Összesen** | **100** |

---

[⬆ Vissza a tartalomjegyzékhez](#tartalomjegyzék)

