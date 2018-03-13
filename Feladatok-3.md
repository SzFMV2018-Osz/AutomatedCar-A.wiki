## Parkolóhely megtalálása

* Input: Ultrahang szenzor
* Output: megtalált  parkolóhely az autóhoz viszonyítva
* Assignee: **Team6**

### DoD

- [ ] Indexkapcsoló állása alapján parkolóhely keresés jobbra vagy balra
- [ ] Autó méretének megfelelő hely beazonosítása
- [ ] Megtalált parkoló jelzése, a hely információinak buszra írása
- [ ] A parkolóhely megtalálásához szükséges NPC-k példányosítása

### Megjegyzések

* Még a sofőr vezet a parkolóig, megáll az autósor mellett aktiváltja a parkolóhely keresést (kell valami input a billentyűzetről) ekkor továbbra is "emberi" irányítással el kell haladni a parkolóhelyek mellett és ki kell számolni a szabad hely méretét. Amikor megvan az alkalmas hely, akkor visszajelzést kell adni és a hely dimenziót és az autóhoz viszonyított helyzetét le kell tudni írni.
* Az autónak elérhető a középpontja (továbbá ismert a szélessége és a hosszúsága), a középpont egy megfelelő referenciapont arra, hogy az "autóhoz viszonyítva" legyen leírva a parkolóhely.
* Ami a parkolóhely hosszát illeti, nem a felfestett parkolóhely hosszát kell lemérni (azt nem is lehet az ultrahang szenzorral), hanem a szabad parkolóhelyet közrefogó két parkoló autó által szabadon hagyott helyet (amely akár két felfestésnyi is lehet).
* A szabad hely szélessége ha egyéb akadályt - (pózna (`bollard.png`) vagy fa - nem tesztek külön emiatt, támpontként a pályára, akkor a a szenzor látótávolsága, azaz 3 méter.
* a szabad helyhez egy referenciapontot kell (érdemes) társítani, pl. a helyet leíró téglalap bal felső pontja (ábrán így van) és az autó középpontjával és ezzel a ponttal (ebből számolható a távolság) valamint a hely dimenzióival kielégítően jellemezve van a a parkoló hely.
    * Ezt pl. egy ParkingPlace osztály elemeként ki kell tenni a buszra valami szignállal. Ennek a leíró osztálynak a felépítéséről tájékoztatni kell a parkolásért felelős csakaptot (**Team7**)

![](https://raw.githubusercontent.com/SzFMV2018-Tavasz/documentation/master/find_parking_place.png)

![](https://raw.githubusercontent.com/SzFMV2018-Tavasz/documentation/master/parking_place_found.png)

## Automata parkolás

* Input: parkolóhely
* Output: parkolási manőver végrehajtása
* Assignee: **Team7**

### DoD

- [ ] A parkolás megkezdése külön inputhoz kötött (ehhez -a trigger kiváltásához- lehet kérni a **team4** segítségét)
- [ ] A kormány és gáz/fék vezérlésével beparkolás a talált helyre
- [ ] Párhuzamos parkolás sikeres (ütközés nélkül megtörténik)
- [ ] Sofőr beavatkozására (fék, gáz, kormány) kikapcsolás (megszűnik a szkriptelt vezérlés)

### Megjegyzések

* A parkolóhelyet pl. egy ParkingPlace leíró objektumként kapjátok meg a buszon keresztül.
    * Ez tartalmazza az autó referenciapontját (középpont) és a pakolóhelyet leíró négyzet referenciapontját (várhatóan bal felső pontja - egyeztetés a **Team6**-al) ezekből számítható a távolságuk.
    * Szintén tartalmazza a szabad hely dimenzióit
* (Ha más nem próbálgatásos módszerrel) ki kell tapasztalni, hogy a szükséges "párhuzamos parkolás" manőver hogyan vihető végbe a vezérelt autó irányítószerveivel, majd ezt le kell szkriptelni.
* Az NPC autók példányosítása legalább annyira ide tartozik mint a **Team6**-hoz, bár a manőver elvben legalábbis azok nélkül is leprogramozható
    * Ugyanakkor az NPC autók hiánya nem számít _vis major_-nak.
* A programozott vezérlést a buszon keresztül kapott szabad helyet leíró adatok függvényében kell elindítani
    * ha szükséges az autóval tolatni is kell

![](https://raw.githubusercontent.com/SzFMV2018-Tavasz/documentation/master/parking_place_found.png)

![](https://raw.githubusercontent.com/SzFMV2018-Tavasz/documentation/master/parking.png)

## Sávtartó automatika

* Input: Kamera szenzor, [másik teszt világ](https://raw.githubusercontent.com/SzFMV2018-Tavasz/documentation/master/resources/lane_keeping_test_world.xml)
* Assignee: **Team5**

- [ ] A sávtartó automatika tesztelésére szolgáló pálya használhatóvá tétele
- [ ] 45 foknál enyhébb kanyarodású úton a kocsi a sáv szemmel látható közepén marad
- [ ] Ha el kell engednie a kontrollt (az automatika számára kezelhetetlen forgalmi szituáció következik, pl. éles kanyar, kereszteződés), vizuális figyelmeztetést ad
- [ ] Ha újra elérhető a funkció (pl. elhagytuk a kanyart) vizuális indikáció (a műszerfalon)
- [ ] Van be/kikapcsológomb

### Megjegyzések

* Miután a `Main` refaktorálva lett könnyen beilleszthető az a logika, amely eldönti, hogy melyik pályát kell betölteni. A sártartóhoz szükséges pálya nem lehet alapértelmezett!
* Annak eldöntése, hogy az autó letérni készül-e az útról úgy oldható meg, hogy az autó síkját virtuálisan meghosszabbítva figyeljük, hogy ez a "vonal" metszi-e a sávhatároló görbét. Ha igen, akkor jobbról, vagy balról.
    * Tehát nem azt kell figyelni, hogy az autó metszi-e a sávhatárolót, hanem, hogy metszeni fogja-e.
    * annak, hogy mennyivel előre kell tekinteni valóságos megvalósítása elvileg sebességfüggő, elfogadható, ha ez az érték konstans pl. 1 vagy 2 egocar hossz.
* Attól függően kell a kormányállást befolyásolni, hogy mely irányból közelítjük a sávot.

![](https://raw.githubusercontent.com/SzFMV2018-Tavasz/documentation/master/camera_lanekeeping.png)

## Adaptív tempomat

Adaptív tempomat funkció megvalósítása - a kiválasztott célobjektum (autó előtt haladó NPC) sebességéhez igazítja a gyorsabb saját sebességet, vagy tartja a sofőr által kiválasztott sebességhatárt, ha nincs cél. 

* Assignee: **Team4**

- [ ] Állítható céltávolság (T jelű gombbal, körkörösen 0.8/1/1.2/1.4 másodperc)
- [ ] Állítható célsebesség (+/- gombbal, 30-160, 5-ös lépésközzel), és kijelzése
- [ ] Bekapcsológomb, működő állapotváltás, default az aktuális sebesség, de min célsebesség 30 km/h
- [ ] ha nincs saját sávban autó, a játékos autó tartja a kiválasztott célsebességet
- [ ] ha saját sávban található autó: a saját jármű felveszi a sebességét, ha lassabb; tartja a kiválasztott sebességet, ha gyorsabb
- [ ] fékezésre kikapcsol
- [ ] AEB beavatkozásra kikapcsol
- [ ] Ha speed limitet talál a buszon, azt alkalmazza új célsebességként, amíg a sofőr felül nem írja

### Megjegyzések

* Szabad feltételezni, hogy az NPC kezelés nem, vagy nem időben készül el, lesz elérhető (kerül be a masterba)
    * Annak ellenére, hogy már úgy ahogy láttuk működni
* Ezért célszerű a felhasználó/vezető által megadott sebességhez igazodással kezdeni, ennek akkor is működnie kell, ha nincs NPC a pályán
* A modul olyan triggerekkel vezérelheti az autót mint amilyenek a billentyűlenyomás kezelőtől jönnek (gáz, fék)
    * de figyelni kell, hogy a tényleges billentyűtől érkező inputok felülírják a funkciót

![](https://raw.githubusercontent.com/SzFMV2018-Tavasz/documentation/master/acc.png)


## Vészfékező

Automata vészfékező rendszer megvalósítása, maximum 9 m/s^2 lassulással

* Input: radar szenzor
* Assignee: **Team1**

- [ ] Elkerülhető ütközés esetén vizuális figyelmeztetés a sofőrnek
- [ ] ha a sofőr nem avatkozik közbe, automatikus fékezés (az utolsó pillanatban, ahol az ütközés még elkerülhető)
- [ ] az automatikus fékezés mértéke a sebességgel arányos, de nem lehet 9 m/s^2-nél nagyobb
- [ ] 70 km/h felett figyelmeztetés, hogy az AEB nem tud minden helyzetet kezelni
- [ ] Nincs nem releváns objektumokra való fékezés (fals pozitív) - pl. szembejövő autó
- [ ] Gyalogosra, fára megáll a kocsi

### Megjegyzések

* Szabad feltételezni, hogy az NPC kezelés nem, vagy nem időben készül el, lesz elérhető (kerül be a masterba)
    * Annak ellenére, hogy már úgy ahogy láttuk működni
* Ezért célszerű a fával való ütközés elkerülésével kezdeni, ennek akkor is működnie kell, ha nincs NPC a pályán!
* A radar vissza kell adja az autó előtt levő legközelebbi releváns objektum adatait (táv, sebesség), ezekkel lehet számolni
* A távolságból és az autó sebességéből meghatározható, hogy milyen lassulást kell adni az autónak, hogy még megálljon, de ne lépje túl a 9 m/s^2-et
    * a gyorsítási/fékezési input nem gyorsulásban van, hanem pedállás mértékben. Ebből elvileg egyszerűen nem nyerhető ki a gyorsulás, viszont a gyorsulás az egy másodperc alatti sebesség változás, ami viszont kiszámolható t(n) - t(n-1) módon
* A modul olyan triggerekkel vezérelheti az autót mint amilyenek a billentyűlenyomás kezelőtől jönnek (gáz, fék)
    * de figyelni kell, hogy a tényleges billentyűtől érkező inputok felülírják a funkciót
    * ha szükséges, konzultáció a **Team4**-el.

![](https://raw.githubusercontent.com/SzFMV2018-Tavasz/documentation/master/radar_aeb.png)

## Táblafelismerő rendszer 

A funkció lényegét bemutatja [ez a videó](https://www.youtube.com/watch?v=RFuUvqxbuSc). A kamera szenzorra támaszkodva a visszakapott objektumokból ki kell szűrni a táblákat és az aktuális érvényűt megjeleníteni a műszarfalon.

* Input: kamera szenzor outputja (buszról olvasva)
* Output: Aktuális tábla (buszra írva)
* Challenge: Együttműködés a Team6-al; egyrészt mert övéké volt a műszerfal, másrészt meg övéké a kamera
* Assignee: **Team 3**

### Definition of Done

- [ ] Az utolsó látott releváns tábla megjelenik a HMI-n 
- [ ] Az utolsó látott releváns tábla elérhető a buszon

***

## Tolatóradar

* Input: hátsó két ultrahang szenzor
* Assignee: **Team3**

### DoD

- [ ] Csak hátramenetben aktív
- [ ] figyelmeztetés megjelenítése a műszerfalon
- [ ] távolság megjelenítése a műszerfalon
- [ ] a buszon keresztül történik a modulok (tolatóradar és műszerfal) kommunikáció

### Megjegyzés

* A kijelzés 3 fokozatban történik
    * nincs akadály
    * közel van akadály (0.8m-en belül)
    * nagyon közel van akadály (0.4m-en belül)
* Valami ehhez hasonlóként lehet elképzelni: https://www.youtube.com/watch?v=qZkCoDChS4A

![](https://raw.githubusercontent.com/SzFMV2018-Tavasz/documentation/master/reverse_radar_system.png)