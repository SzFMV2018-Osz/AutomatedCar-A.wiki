## A szenzorok számára hozzáférés biztosítása a világhoz

Minden szenzor látómezeje egy háromszög. Tetszőlegesen definiálható háromszögbe eső objektumokat kell biztosítani a szenzorok számára (a háromszöget majd definiálják). Szenzorspecifikusan kell tudni vissza adni a kért háromszögbe eső objektumok közül azt, ami az egyes szenzort érdekelheti.

* Input: világmodell
* Assignee: **Team 1**

### Definition of Done

- [ ] Van interfész az egyes szenzorok számára a világ objektumaihoz
- [ ] A kamera szenzor helyesen kapja vissza a világból az általa látott elemeket
- [ ] A radar szenzor helyesen kapja vissza a világból az általa látott elemeket
- [ ] Az ultrahang szenzorok helyesen kapják vissza a világból az általuk látott elemeket


## Ultrahang Szenzorok

Park pilot alapjául szolgáló Ultrasonic Sensor array szimulációjának implementálása. 

* Assignee: **Team 7**

### Definition of Done

- [ ] 8 db - elöl/hátul 4-4 - ultrahang szenzor, egyenként 3 méter látótávolsággal, 100 fok látószöggel
- [ ] A látószög és távolság által meghatározott területen kérjék el az objektumokat
- [ ] Határozzák meg a legközelebbi (ütközés szempontjából) objektum pozícióját, kiterjedését, távolságát


## Radar szenzor

Adaptív sebességtartó, automata vészfékező alapjául szolgáló radar szenzor implementációja

* Assignee: **Team 8**

### Definition of Done

- [ ] 1 db, az autó első lökhárítója mögött elhelyezett radar szenzor
- [ ] A látószög és távolság által meghatározott területen kérjék el az objektumokat
- [ ] Határozzák meg a legközelebbi, sávon belüli (lateral offset alapján) objektum helyzetét
- [ ] A látószög 60 fok, a látótávolság 200m
- [ ] Az automata vészfékező számára releváns objektumok (az autó középvonala felé halad, látjuk) kiválogatása és visszaadása


## Kamera szenzor implementálása

Sávtartó automatika és táblafelismerő alapjául szolgáló kamera szenzor implementációja. A Sávtartó automatika a nagyobb feladat, ugyanis meg kell tudni határozni a sávot. Az autó előtt levő pályaelemekből kiszámítani, hogy hol vannak a sávot meghatározó vonalak. A sávtartó automatikának arra lesz majd szüksége, hogy az autó közelít-e a sávját meghatározó felfestésekhez.

* Assignee: **Team 6**

### Definition of Done

- [ ] 1 db, a szélvédő mögé elhelyezett kamera implementálása
- [ ] A látószög és távolság által meghatározott területen kérje el az objektumokat
- [ ] Határozza meg a táblafelismerő szempontjából releváns objektumokat (táblákat) pozícióval és távolsággal
- [ ] Határozza meg a sávtartó szempontjából releváns objektumokat (utak)
- [ ] Határozza meg a sávot és számítsa ki a sáv változását (pl. kanyarodni fog, merre milyen szögben)

### Megjegyzés

* A kamerának előre kell látnia, ha az út kanyarodni fog, azt is, hogy merre fog kanyarodni és erről a sávtartó automatikának használható információt kellene előállítani
* A valóságban kiszámolják a pálya görbét, ezt itt oly módon lehetne megoldani, hogy a kanyar út elemekből (mint képekből) ki kell számolni az útelem sugarát, pontosabban sugarait (a 3 felfestés esetében egyet-egyet, ebből kettő határozza meg az autó sávját); az ábrán piros vonalak szemléltetik
* Továbbá figyelik, hogy az autó hol lesz a következő időpillanatban (pl. másodperc múlva). Az ábrán a kék nyilak szemléltetik és ha ezek metszik a görbéket, akkor a sávtartó automatikának közbe kell avatkoznia (az ábra szerint balra kell kormányozni)
    * Itt ez nem feladat, de a ráépülő modul megértése miatt itt is leírom. A sáv görbék meghatározása feladat

![](https://raw.githubusercontent.com/SzFMV2017-Osz/documentation/master/camera_lanekeeping.png)


## Ütközés detekció és mozgásállapot-változás szimuláció

* Input: világmodell
* Output: esemény kiváltása ütközések bekövetkezésekor (ez írja le, hogy mik ütköztek); új mozgásállapot minden mozgó, ütköző objektumnak
* Assignee: **Team 4**

### Definition of Done

- [ ] A vezérelt autó - tereptárgy ütközésének detektálása és esemény kiváltása
- [ ] A vezérelt autó - NPC-vel való ütközésének detektálása és esemény kiváltása
- [ ] Ha a vezérelt autó nekimegy egy „stabil” tereptárgynak (pl. fa), akkor álljon meg, érjen véget a játék, egy táblán azonban át tud menni (el tudja sodorni), lassuljon le
- [ ] Ha a vezérelt autó elüt egy gyalogost, akkor érjen véget a játék
- [ ] Ha a vezérelt autó nekimegy egy NPC autónak akkor ez legyen rá hatással (lassuljon le)

### Megjegyzések

* Az NPC - NPC ütközés nem fontos, tehát NPC autó ha átmegy a gyalogoson nem kell, hogy kiváltson különösebb reakciót
* Ugyanígy az NPC - tereptárgy ütközés sem túl magas prioritású, ugyanis ha az NPC jól van szkriptelve, nem fog letérni az útról és nekimenni a fának


## Szenzor háromszög transzformáció

A szenzor háromszög autóval együttes forgatásának megoldása mind a 10 szenzorra.
A wiki/Fizika cikkében látotthoz hasonlóan meghatározni a háromszögeket (elhelyezni az autón).

* Input: vezérelt autó
* Output: 10 darab háromszög korrdináta
* Assignee: **Team 5**

### Definition of Done

- [ ] A 10 darab háromszög korrdinátái az autó helyzetétől függően folyamatosan frissülnek
- [ ] debug célra bekapcsolható módon ezek a háromszögek legyen kirajzolhatóak
- [ ] legyen kapcsolható (debug paraméterrel), hogy melyik szenzorok kerülnek kirajzolásra (kamera, radar, ultrahang szenzorok, mind)

### Megjegyzés

* A háromszöget kirajzolása lehet sima vonal rajzolással

## Táblafelismerő rendszer 

A funkció lényegét bemutatja [ez a videó](https://www.youtube.com/watch?v=RFuUvqxbuSc). A kamera szenzorra támaszkodva a visszakapott objektumokból ki kell szűrni a táblákat és az aktuális érvényűt megjeleníteni a műszarfalon.

* Input: kamera szenzor outputja (buszról olvasva)
* Output: Aktuális tábla (buszra írva)
* Challenge: Együttműködés a Team6-al; egyrészt mert övéké volt a műszerfal, másrészt meg övéké a kamera
* Assignee: **Team 3**

### Definition of Done

- [ ] Az utolsó látott releváns tábla megjelenik a HMI-n 
- [ ] Az utolsó látott releváns tábla elérhető a buszon