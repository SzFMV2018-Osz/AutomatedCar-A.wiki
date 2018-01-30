A munka kultúráról egy remek videót tett közzé a Spotify, [megtekinthető itt](https://labs.spotify.com/2014/03/27/spotify-engineering-culture-part-1/).

A munkafolyamat alapvetően egyéni munkára van kitalálva, de legkevésbé sem tilos a [pair programming](https://en.wikipedia.org/wiki/Pair_programming) sem. Ilyenkor mindig felvetődik a kérdés, hogy csak az egyik kolléga nevében történhet a commit de mi van a másikkal... A GitHub [bevezetett egy új funkciót](https://github.com/blog/2496-commit-together-with-co-authors) ennek orvoslására. Részletek [elérhetőek itt](https://help.github.com/articles/creating-a-commit-with-multiple-authors/).

Ebben az esetben a commit üzenet törzse után 2 üres sorral elválasztva kell a társszerzőket feltüntetni. Pl.:

```
Commit message header

Commit message body preceded by an empty line and followed by two empty lines and the trailer.


Co-authored-by: name <name@example.com>
Co-authored-by: another-name <another-name@example.com>"
```

A konkrét feladatmegoldáshoz az alábbi folyamat az elvárt:

![](https://raw.githubusercontent.com/SzFMV2018-Tavasz/documentation/master/proc1.png)

* User Story:
    * high level description of sprint goal by customer not complete! Never detailed enough!
* Component Design:
    * what will realize the functions in the user story You have to recognize the (hidden?) functionality!
* Requirement Specification:
    * what makes the component work as expected basically the Definition of Done for the component

![](https://raw.githubusercontent.com/SzFMV2018-Tavasz/documentation/master/proc2.png)

* Dod: Definition of Done

## Code Review in details

![](https://raw.githubusercontent.com/SzFMV2018-Tavasz/documentation/master/proc3.png)

* Clean Code:
    * no magic numbers
    * no abbreviations
    * no extreme unit lengths
    * talkative names
    * unambiguous code
* in short:
    * Easy to understand and maintain
    * Reads like well written prose