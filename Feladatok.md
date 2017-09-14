## 1. XML beolvasás

* Input: generált világ  leíró XML
* Output: Objektumlista mérettel, pozícióval, orientációval, típussal
* Assignee: [Team2](https://github.com/orgs/SzFMV2017-Osz/teams/team2/members)

## 2. Világ kialakítás

* Input: XML-ből parse-olt objektumlista
* Output: Modellezett világ; Mozgó/álló, áthajtható, ütközhető, tömeggel, mérettel rendelkező objektumok, koordináta-rendszerben
* Challenge: 1-es story felelősével egyeztetés az objektumok meghatározásáról
* Assignee: [Team1](https://github.com/orgs/SzFMV2017-Osz/teams/team1/members)

## 3. Világ populálása mozgó NPC objektumokkal

* Input: Világmodell
* Output: Mozgó/álló objektumok, gyalogosok, biciklisek, autók. Szkriptelt útvonalak, mozgások megvalósítása, a megvalósított objektumok a modellbe illesztése
* Challenge: 2-es story felelősével egyeztetés, NPC objektumok típusairól
* Assignee: [Team7](https://github.com/orgs/SzFMV2017-Osz/teams/team7/members)

## 4. Automata sebességváltó

* Input: HMI-ről sebesggéváltó állása
* Output: Sebességváltó állásától függő mozgásállapot (vagy nem-mozgás) megvalósítása (PRND), Ego pozíciófrissítése a világban (mozgásvektor).
* Challenge: 2-es story felelősével egyeztetés ego objektumról, a hozzá tartozó interfészekről
* Assignee: [Team8](https://github.com/orgs/SzFMV2017-Osz/teams/team8/members)

## 5. Gáz, fék, kormányállás, pozíciófrissítés dinamika alapján

* Input: HMI-ről a fentiek.
* Output: Gyorsulás/lassulás számítása gáz/fék alapján
* Challenge: 4-es story csapattal egyeztetés a mozgásvektor befolyásolásáról
* Assignee: [Team3](https://github.com/orgs/SzFMV2017-Osz/teams/team3/members)

## 6. Ütközés detekció és mozgásállapot-változás szimuláció

* Input: 2-es és 3-as storyban létrehozott világ
* Output: Az ütközések detektálása, objektumtípus függőség, új mozgásállapot minden mozgó, ütköző objektumnak
* Assignee: **None, only in [Sprint 2](https://github.com/SzFMV2017-Osz/AutomatedCar/milestone/2)**

## 7. pálya modelljének megjelenítése az XML "tiles" használatával

* Input: 2-es story felelőse által kialakított világ
* Output: Illeszkedő, résmentes "puzzle" megjelenítése
* Challenge: Az objektumtranszformációk megfelelő végrehajtása, 2-es story felelősével egyeztetés az objektumok elérését illetően
* Assignee: [Team5](https://github.com/orgs/SzFMV2017-Osz/teams/team5/members)

## 8. mozgó objektumok pozícióhelyes kirajzolása

* Input: 3-as story felelőse által előállított objektumok, 2-es story felelőse által létrehozott világ
* Output: 24 FPS-el frissülő, folyamatos mozgás
* Challenge: 7-es story csapatával való egyeztetés a rétegek egymásra rajzolásáról
* Assignee: Ideal for [Team5](https://github.com/orgs/SzFMV2017-Osz/teams/team5/members), but might only be in [Sprint2](https://github.com/SzFMV2017-Osz/AutomatedCar/milestone/2)

## 9. Input interfész megvalósítása

* Input: n.a.
* Output: PRND váltó(fel-le), gáz, fék, kormány 0->100% skálán, amíg tartják, ha elengedik, vissza, index, billentyűleütés alapján
* Challenge: mozgásállapotváltozásért felelős csapatokkal egyeztetés az interfészeket illetően
* Assignee: [Team4](https://github.com/orgs/SzFMV2017-Osz/teams/team4/members)

## 10. Műszerfalon látható paraméterek megvalósítása

* Input: az Ego objektum mozgásállapota, hozzá kapcsolódó adatok
* Output: Fordulatszám, sebesség, kormány, gáz, fék, sebességváltó állása, irányjelző visszajelző, kocsi pozíció megjelenítése
* Challenge: 4-es story felelőseivel egyeztetés a fordulatszámról, pozícióról, 9-es feladat csapatával egyeztetés az interfészekről.
* Assignee: [Team6](https://github.com/orgs/SzFMV2017-Osz/teams/team6/members)