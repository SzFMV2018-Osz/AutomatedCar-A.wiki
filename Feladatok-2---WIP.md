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
- [ ] Határozza meg a táblafelismerő, sávtartó szempontjából releváns objektumokat (utak, táblák), pozícióval és távolsággal


## Ütközés detekció és mozgásállapot-változás szimuláció

* Input: világmodell
* Output: Az ütközések detektálása, objektumtípus függőség, új mozgásállapot minden mozgó, ütköző objektumnak
* Assignee: **Team 4**

## Szenzor háromszög transzformáció

A szenzor háromszög autóval együttes forgatásának megoldása mind a 10 szenzorra.
A wiki/Fizika cikkében látotthoz hasonlóan meghatározni a háromszögeket

* Input: vezérelt autó
* Output:
* Assignee: **Team 5**

### Definition of Done

- [ ] 

## Táblafelismerő rendszer 

A funkció lényegét bemutatja [ez a videó](https://www.youtube.com/watch?v=RFuUvqxbuSc). A kamera szenzorra támaszkodva a visszakapott objektumokból ki kell szűrni a táblákat és az aktuális érvényűt megjeleníteni a műszarfalon.

* Input: kamera szenzor outputja (buszról olvasva)
* Output: Aktuális tábla (buszra írva)
* Challenge: Együttműködés a Team6-al; egyrészt mert övéké volt a műszerfal, másrészt meg övéké a kamera
* Assignee: **Team 3**

### Definition of Done

- [ ] Az utolsó látott releváns tábla megjelenik a HMI-n 
- [ ] Az utolsó látott releváns tábla elérhető a buszon