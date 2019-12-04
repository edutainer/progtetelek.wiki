[A rendező algoritmusokat szemléltető animációk](https://visualgo.net/en/sorting)
# Egyszerű rendező algoritmusok 

**[kódok](https://github.com/edutainer/progtetelek/blob/master/conseq/Sequence_2SingleValAndSingleSort.cs)**

_**Mindhárom**_ itt tárgyalt algoritmus "úgy dolgozik", hogy **két külön részt** kezel, **egy rendezett részsorozatot**, és **egy rendezetlent**. A folyamat minden lépésében, eggyel nő a rendezett rész- és ugyanannyival csökken a rendezettlen rész hossza. Előbbi, kezdetben 0 hosszúságú.

**Helyben rendezést** valósítanak meg, és viszonylagos egyszerűségük ára, hogy **[O(n^2)](https://www.google.hu/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=2ahUKEwitiOWAmZzmAhXrk4sKHXCYDekQFjAAegQIAhAB&url=https%3A%2F%2Fen.wikipedia.org%2Fwiki%2FBig_O_notation&usg=AOvVaw0VcwjwQvS-XyLg09dt8Pa8)** - egyszerűen szólva (pontosabban leegyszerűsítve): **n^2-tel [arányos számú](http://www.cs.bme.hu/~friedl/alg/nagysagrend.pdf)** - lépésben hajtódnak végre.

Az első két algoritmus (**Bubble- és Selection Sort**) **minden lépésében**, a rendezettlen rész _**legnagyobb vagy legkisebb eleme fűződik hozzá a rendezett részhez**_. Az, hogy a legnagyobb v legkisebb, függ egyrészt a rendezés irányától (csökkenő v növekvő), másrészt attól, hogy a rendezett sorozatot "melyik oldalról bővítgetjük". Pl. növekvő sorrend esetén, ha a rendezett sorozatot "balról bővítgetjük", akkor a maradék rendezetlen rész maximális elemét kell a rendezett sorozat bal oldalához csatolnunk.

## Buborék rendezés (Bubble Sort)
Itt az extremális (min. v max.) elem úgy kerül át a rendezett sorozat "aljára", hogy az indexek sorrendjében végighaladva, a soron következő elem értékét **összehasonlítjuk az azt követőével**, majd **ha nem az adott (csökkenő v növekvő) rendezésnek megfelelő irányú eltérést kapunk, kicseréljük őket**. Ez **sok cserével** járhat, melyek mindegyike csak **minimális mértékben csökkenti az [inverziós számot](https://en.wikipedia.org/wiki/Inversion_(discrete_mathematics))**, ezért általában a szükségesnél több írási műveletet igényel.

## Kiválasztó rendezés (Selection Sort)
Ekkor **csak megkeressük az extrémumot** a rendezetlen részben, majd **egyetlen csere útján, átkerül** ennek a résznek (rendezetlen), a rendezett résszel szomszédos pozíciójába. Így, **ezt a pozíciót, "átcsatolva" a rendezett részhez, az továbbra is rendezett marad, de hossza eggyel nő**! Tehát, itt egy-egy írási művelethez kapcsolódóan - általában - **nagyobb [inverziós szám](https://en.wikipedia.org/wiki/Inversion_(discrete_mathematics)) csökkenés** történik.
     
## Beszúró rendezés (Insertion Sort)
Ennél az algoritmusnál a rendezetlen rész elemeit vesszük - egyszerűen - az indexüknek megfelelő sorrendben, és nem itt, hanem **a rendezett sorozatrészben keressük meg** a "neki megfelelő helyet". Ennek _**előnye**_, hogy a rendezettség miatt használhatjuk a **logaritmikus keresést** (tehát n*log n lépésben elvégezhető), _**hátránya**_, hogy a beszúrás az adott pozíció "előtti" **elemek "mozgatását" igényli**. Ez utóbbi, az **adatreprezentációtól függően**, több-kevesebb plusz erőforrást igényel.
