## Parkolóhely megtalálása

* Input: Ultrahang szenzor
* Output: megtalált  parkolóhely az autóhoz viszonyítva
* Assignee: **Team6**

### DoD

- [ ] Indexkapcsoló állása alapján parkolóhely keresés jobbra vagy balra
- [ ] Autó méretének megfelelő hely beazonosítása
- [ ] Megtalált parkoló jelzése, külön gombnyomásra parkolás megkezdése

![](https://raw.githubusercontent.com/SzFMV2017-Osz/documentation/master/find_parking_place.png)

## Automata parkolás

* Input: parkolóhely
* Assignee: **Team7**

### DoD

- [ ] A kormány és gáz/fék vezérlésével beparkolás a talált helyre
- [ ] Párhuzamos parkolás sikeres
- [ ] Sofőr beavatkozására (fék, gáz, kormány) kikapcsolás

![](https://raw.githubusercontent.com/SzFMV2017-Osz/documentation/master/parking.png)

## Sávtartó automatika

* Input: Kamera szenzor, [másik teszt világ](https://raw.githubusercontent.com/SzFMV2017-Osz/documentation/master/resources/lane_keeping_test_world.xml)
* Assignee: **Team5**

- [ ] 45 foknál enyhébb kanyarodású úton a kocsi a sáv szemmel látható közepén marad
- [ ] Ha el kell engednie a kontrollt, vizuális figyelmeztetést ad
- [ ] Ha újra elérhető a funkció (elhagytuk a kanyart) vizuális indikáció
- [ ] Van be/kikapcsológomb

![](https://raw.githubusercontent.com/SzFMV2017-Osz/documentation/master/camera_lanekeeping.png)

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

## Vészfékező

Automata vészfékező rendszer megvalósítása, maximum 9 m/s^2 lassulással

* Assignee: **Team1**

- [ ] Elkerülhető ütközés esetén vizuális figyelmeztetés a sofőrnek
- [ ] ha a sofőr nem avatkozik közbe, automatikus fékezés (az utolsó pillanatban, ahol az ütközés még elkerülhető)
- [ ] az automatikus fékezés mértéke a sebességgel arányos
- [ ] 70 km/h felett figyelmeztetés, hogy az AEB nem tud minden helyzetet kezelni
- [ ] Nincs nem releváns objektumokra való fékezés (fals pozitív) - pl. szembejövő autó
- [ ] Gyalogosra, fára, biciklire megáll a kocsi

![](https://raw.githubusercontent.com/SzFMV2017-Osz/documentation/master/radar_aeb.png)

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

![](https://raw.githubusercontent.com/SzFMV2017-Osz/documentation/master/reverse_radar_system.png)