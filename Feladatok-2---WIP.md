## A szenzorok számára hozzáférés biztosítása a világhoz

### Definition of Done

- [ ] Van interfész az egyes szenzorok számára a világ objektumaihoz
- [ ] A kamera szenzor helyesen kapja vissza a világból az általa látott elemeket
- [ ] A radar szenzor helyesen kapja vissza a világból az általa látott elemeket
- [ ] Az ultrahang szenzorok helyesen kapják vissza a világból az általuk látott elemeket


## Ultrahang Szenzorok

Park pilot alapjául szolgáló Ultrasonic Sensor array szimulációjának implementálása

### Definition of Done

- [ ] 8 db - elöl/hátul 4-4 - ultrahang szenzor, egyenként 3 méter látótávolsággal, 100 fok látószöggel
- [ ] A látószög és távolság által meghatározott területen kérjék el az objektumokat
- [ ] Határozzák meg a legközelebbi (ütközés szempontjából) objektum pozícióját, kiterjedését, távolságát


## Radar szenzor

Adaptív sebességtartó, automata vészfékező alapjául szolgáló radar szenzor implementációja

### Definition of Done

- [ ] 1 db, az autó első lökhárítója mögött elhelyezett radar szenzor
- [ ] A látószög és távolság által meghatározott területen kérjék el az objektumokat
- [ ] Határozzák meg a legközelebbi, sávon belüli (lateral offset alapján) objektum helyzetét
- [ ] A látószög 60 fok, a látótávolság 200m
- [ ] Az automata vészfékező számára releváns objektumok (az autó középvonala felé halad, látjuk) kiválogatása és visszaadása


## Kamera szenzor implementálása

Sávtartó automatika és táblafelismerő alapjául szolgáló kamera szenzor implementációja

### Definition of Done

- [ ] 1 db, a szélvédő mögé elhelyezett kamera implementálása
- [ ] A látószög és távolság által meghatározott területen kérje el az objektumokat
- [ ] Határozza meg a táblafelismerő, sávtartó szempontjából releváns objektumokat (utak, táblák), pozícióval és távolsággal


## Ütközés detekció és mozgásállapot-változás szimuláció

* Input: világmodell
* Output: Az ütközések detektálása, objektumtípus függőség, új mozgásállapot minden mozgó, ütköző objektumnak
* Assignee: ???

## 6. task

* szenzor háromszög forgatásának megoldása mind a 10 szenzorra
