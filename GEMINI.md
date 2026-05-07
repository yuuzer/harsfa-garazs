# Garázs Építési Projekt - Irányelvek (GEMINI.md)

Ez a fájl tartalmazza a projekt alapvető szabályait és munkafolyamatait a mesterséges intelligencia (Gemini) számára.

## 1. Projekt Célja
Garázs és melléképület bővítés megvalósítása a Veszprém, Hársfa utca 27. szám alatti ingatlanon, a hivatalos építészeti és tartószerkezeti tervek alapján.

## 2. Dokumentum Szerkezet
- **Forrásfájlok:** `C:\Users\csada\projects\garazs\dokumentumok\` (PDF tervrajzok, műszaki leírások).
- **Élő anyaglista:** `C:\Users\csada\projects\garazs\ANYAGKIGYUJT_Harsfa27.md` - Minden kiszámított mennyiséget ide kell rögzíteni.

## 3. Alapvető Szabályok
- **Hűség a tervekhez:** Minden számítást a `dokumentumok` mappában található PDF-ek (Építész műszaki leírás, Alaprajz, Tartószerkezeti munkarész) alapján kell elvégezni.
- **Mértékegységek:** A betonmennyiséget **m³**-ben, a betonacélt **méterben** és **kg**-ban, a faanyagot **fm** (folyóméter) vagy **m³** egységben kell megadni.
- **Élő dokumentáció:** Új számítások elvégzése után a Gemini köteles frissíteni az `ANYAGKIGYUJT_Harsfa27.md` fájlt a legfrissebb adatokkal.
- **Ráhagyások:** A betonrendelésnél 5-10%, a vasalatnál és faanyagnál 10% technológiai ráhagyással kell kalkulálni az összesítésnél.

## 4. Munkafolyamat
1. Adatok kigyűjtése a tervekből.
2. Számítások elvégzése és a felhasználóval való egyeztetés.
3. Az eredmények bevezetése az anyagkigyűjtési fájlba.
4. A folyamatban lévő feladatok (Checklist) aktualizálása.
