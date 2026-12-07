Kreditindex és átlag kalkulátor

Egy modern, gyors, teljesen böngészőben futó (szerveroldali adatfeldolgozás nélküli) egyetemi kreditindex és tanulmányi átlag kalkulátor, amely támogatja a Neptunból exportált táblázatok közvetlen beolvasását.

Főbb funkciók

Neptun táblázat importálás (.xlsx, .xls, .csv): Külső könyvtárak nélküli, natív böngészős értelmezővel olvassa be a Neptun Törzslapból exportált féléves táblázatokat. Egyszerre több félév fájlja is kijelölhető és betölthető.

Hiányzó jegyek kezelése: A még érdemjegy nélküli tantárgyakat vizuálisan elkülöníti (? jelölés és figyelmeztető jelvény a félév fülén), így nem torzítják az aktuális átlagot, de egy kattintással szimulálhatók a várható jegyek.

Valós idejű egyetemi mutatók:

Összesített nézet: Teljesített/felvett kreditek, kumulált kreditindex és súlyozott tanulmányi átlag minden rögzített félévre.

Féléves nézet: Aktuális félév kreditjei, kreditindex (KI) és korrigált kreditindex (KKI).

Félévek rugalmas kezelése: Félévek hozzáadása, átnevezése, törlése és sorrendjének módosítása (húzd-és-ejtsd módszerrel vagy nyílgombokkal).

Biztonsági mentés és visszaállítás (.json): Az összes rögzített félév egyetlen kattintással exportálható és később visszaimportálható, emellett a böngésző automatikusan menti az állapotot (localStorage).

Beépített súgó (sugo.html): Lépésről lépésre bemutató képes útmutató a Neptun táblázat letöltéséhez.

Fájlstruktúra

index.html – A kalkulátor fő alkalmazásfájlja (HTML, CSS és natív JavaScript egyetlen fájlban).

sugo.html – Vizuális útmutató a Neptun Törzslap exportálásához.

average.png – Az oldal ikonja (favicon).

Használat és telepítés

Az oldal semmilyen build folyamatot vagy backend szervert nem igényel:

Klónozd a repót vagy töltsd le a fájlokat.

Nyisd meg az index.html fájlt bármely modern böngészőben, vagy publikáld statikus tárhelyen (pl. GitHub Pages, Vercel, Netlify).

Adatvédelem

Minden feltöltött Neptun táblázat és rögzített eredmény kizárólag a felhasználó saját böngészőjében kerül feldolgozásra és tárolásra – semmilyen adat nem kerül továbbításra külső szerverre.
