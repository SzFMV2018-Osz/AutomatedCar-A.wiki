A félév során a GitHubot használjuk a kód tárolására és a feladatok menedzselésére is.
GitHub használatához segítség: https://help.github.com/, https://guides.github.com/

Minden hallgató tagja lesz a [SzFMV2018-Tavasz](https://github.com/SzFMV2018-Tavasz) szervezetnek (`Organization`), és egy-egy csapatnak (Team1, ..., Team4). Minden csapat külön issue board-dal rendelkezik (`Projects`), ezen kell vezetni a feladatok (`task`) megoldását (részletében lásd [Munkafolyamat](https://github.com/SzFMV2018-Tavasz/AutomatedCar/wiki/Munkafolyamat)).

Issue-t nem csak feladatra lehet felvenni, kérdésre is, probléma megvitatására is. Ez esetben célszerű megjelölni a `Question` címkével.
A comment szekciókban élnek az @ jeles említések, ez a mi esetünkben `@ravaszla`, `@usanyo` és `@pintergreg`, ugyanígy működik csapatra is pl. `@SzFMV2018-Tavasz/team1`, illetve `@SzFMV2018-Tavasz/staff ` a mi esetünkben. Csapat esetében a csapat valamennyi tagja kap értesítést az hivatkozásról.

## Branching modell

Az „[A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/)” című posztban lehet olvasni egy szélesebb körben kedvelt modellről. A félév során használt többé-kevésbé ehhez hasonló.

![](https://raw.githubusercontent.com/SzFMV2018-Tavasz/documentation/master/branching.png)

A `master` branch védett, nem lehet bele commitolni. Nem egy, hanem több (4) fejlesztői branch-ünk van (`team1`, ..., `team4`), ezek szintén védettek. Minden feladathoz létre kell hozni egy *feature branch-et*, azon lehet dolgozni. Ha a feladat elkészült, akkor a csapat branchbe lehet *merge-eni*. Ami mivel védett [*pull request-et*](https://help.github.com/articles/about-pull-requests/) (továbbiakban PR) küldeni. A PR lehetőséget biztosít ellenőrzésekre és [review-zásra](https://help.github.com/articles/about-pull-request-reviews/). Csak a lefordítható, teszteknek megfelelő, ütközés (conflict) mentes PR kerülhet elfogadásra!

**Fontos**: Ha egy PR *nem* fogadható el, akkor sem kell a PR-t lezárni, lehet tovább dolgozni a forrás branchen, az új commit-okkal automatikusan frissül a PR is addig míg a teszteknek meg nem felel és elfogadásra nem került.

Ha a PR el lett fogadva, a feature branch-re nincs már tovább szükség. Le lehet törölni és be lehet zárni azt az *issue-t* is, amihez a branch kapcsolódott. Tehát ideálisan minden (nem user-story és kérdés) issue-hoz készül(t) egy branch.

### Érdekes írások a témában

* [A _fork_ és a _branch_ közötti különbségekről](https://www.gitprime.com/the-definitive-guide-to-forks-and-branches-in-git/)
* [a simple git branching model](https://gist.github.com/jbenet/ee6c9ac48068889b0912)
* [Git branching and forking in the enterprise: why fork?](https://www.atlassian.com/blog/git/git-branching-and-forking-in-the-enterprise-why-fork)
* [Using the Fork-and-Branch Git Workflow](https://blog.scottlowe.org/2015/01/27/using-fork-branch-git-workflow/)
* https://stackoverflow.com/a/34343080/4737417
* [A succesful Git branching model considered harmful](https://barro.github.io/2016/02/a-succesful-git-branching-model-considered-harmful/)