## C# Osztályok, objektumok - bevezető ismeretek és néhány alapfogalom.
  A XX. század utolsó évtizedeiben az informatikában, olyan fejlődési folyamat kezdődött, mely a szükséges programok komplexitásának rohamos növekedésével járt (jár). Ennek kezelése céljából, előbb elterjedtek azok a nyelvek, melyek megkövetelték az **adattípusok szigorú, tervszerű kezelését**. Később **további megkötések váltak szükségessé** ahhoz, hogy az **egyre összetettebb programok fejlesztését és karbantartását kézben tudjuk tartani**.

  A modern programozási nyelvekben megjelent az a lehetőség (talán közelebb áll a valósághoz, ha inkább követelménynek nevezzük), hogy programjainkat az **általunk (a fejlesztők által) definiált típusok** segítségével építsük fel. **Lényegében, ezeket a felhasználó által definiált típusokat nevezzük osztályoknak**.

  A Java nyelvhez hasonló módon, a c# kód is (lényegében) **osztályokból**, **objektumokból** és **interfészekből** áll. Ezeknek- és az ezekhez kapcsolódó fogalmaknak a megértéséhez (_a könnyebb érthetőség kedvéért, némi egyszerűsítéssel élve_), első lépésben, **három alapfogalom** felhasználásával fogjuk jellemezni a _**kód szerkezetét**_:
 * **statikus osztályok**
 * **nem statikus osztályok**
 * (dinamikus) **objektumok**

_**Fontos megjegyzés**_: az alábbiak megértése (legtöbbünk számára) **példákon keresztül** lényegesen **könnyebb**, ezért ha az olvasó nem tud helyére tenni mindent a linkeken található példák tanulmányozása előtt, **nem érdemes "leragadni"! A mintapéldák alapos átgondolását követően, valószínűleg sokkal könnyebben érthetővé válnak** az itt leírt fogalmak és összefüggések!
### Nem statikus osztályok és Objektumok
A _**nem statikus osztályokat**_ gyakran említik, a dinamikus **objektumok (objektumpéldányok) "tervrajzaiként"** (a dinamikus objektumokra a továbbiakban egyszerűen objektum-ként hivatkozunk). A _**nem statikus osztályok**_ _meghatározzák az általuk leírt objektumtípus **adatváltozóit**, és **műveleteit**._ Az alábbi tagokból (member) állnak.
  *  Az egy-egy objektum _**változóiban tárolt adatok**_ (field), az adott **objektum állapotát** írják le.
  *  A **_műveleteket_** pedig olyan **alprogramok valósítják meg, amelyek az objektumpéldány (lásd alább) adatváltozóinak értékeivel** dolgoznak. Módosítják a változók értékeit (tehát az objektum állapotát) és/vagy az objektum állapotának megfelelő (azt jellemző) értékeket nyújtanak más programelemek számára. A _**műveletek**_ lehetnek un. **metódusok** (method), vagy un. **tulajdonságok** (property).

A **metódusok**, olyan függvények, melyek az **adott osztályhoz kötődnek**. További sajátságaik, az alábbi példák átgondolását követően válnak könnyebben érthetővé, ezért, a szócikk végén térünk vissza kissé részletesebb jellemzésükhöz.

A **property**-k szerepe az, hogy segítségükkel, kívülről lekérdezhessük, ill. módosíthassuk az objektum állapotát meghatározó adattagokat. Így, egyrészt, lehetőség nyílik "szabályozni" az **objektumok közötti kapcsolatokat**, másrészt, ha módosítani kell az osztály **adatreprezentációját**, akkor elég annak **belső műveleteit** módosítanunk. (Nem kell esetleg több 100000 vagy még több sort átvizsgálnunk.)  A property-kel kapcsolatban megjegyzendő, hogy arra törekszünk, hogy egy-egy property, szeparáltan a lehető legkevesebb adatváltozóval álljon kapcsolatban. Kicsit leegyszerűsítve: ha lehet, egy változó - egy property. (A következő probléma, egyszerű példa olyan esetre, amikor az utóbbi nem lehetséges. Egy pont helyzetének leírására szeretnénk két féle módot is lehetővé tenni: Descartes-, ill. polárkoordináták. Vagyis lehetőséget szeretnénk biztosítani arra, hogy a külső programelemek tetszőlegesen használhassák bármelyiket, a fenti két lehetőség közül, amikor akár ki akarják olvasni-, akár módosítani szeretnék a kérdéses osztályú (pl. pontszerű testet leíró) objektumok helyzetét. Ha pl. a Descartes koordinátákat tárolom közvetlenül, akkor a szög(ek)-, ill. a távolságkoordináta számításához és módosításához is, minden koordinátát tároló változóra szükségem van. És "fordítva" is u.a. )

Nem statikus osztályok elemei önmagukban nem részei a programnak. Csak a felhasználásukkal "életre keltett" objektum példányok kapnak helyet a memóriában, csak ezek használhatók fel a program állapotának kezelése során. Csak ezen objektum példányok elemeire hivatkozhatunk más programrészekből is. (Kivétel pl. a **new operátor**.)
#### [Konstruktorok és példányosítás](https://github.com/edutainer/progtetelek/wiki/Konstruktorok-%C3%A9s-p%C3%A9ld%C3%A1nyos%C3%ADt%C3%A1s)


#### Láthatóság
Egy osztály valamely elemére az osztályon kívülről csak akkor hivatkozhatuk, ha public kulcszót használunk a definíciója előtt. Pl. a ["Konstruktorok és példányosítás"](https://github.com/edutainer/progtetelek/wiki/Konstruktorok-%C3%A9s-p%C3%A9ld%C3%A1nyos%C3%ADt%C3%A1s) c. szócikkben szereplő mintát használva a 
```
     frakk.inc(2);
```
metódus hívása csak akkor lehetséges, ha az "inc" metódus publikus. Az említett osztályból kiemelve a "megfelelő részt":

    ... public void inc(){ ...


[**Öröklés**](https://github.com/edutainer/progtetelek/wiki/Öröklés-(Inheritance)).

#### Példa a property-k használatára
Az alábbi kód, a következő módon működik. Egy szótárban, kulcsként nemzetiségeket, értékként az adott nemzet által használt, ugatást utánzó szövegeket tárolunk.
A Dog konstruktorának paraméterén keresztül, felhasználva a Nationality setter-t, nationality adattag értékét állítjuk be.
A SoundText getter-e, a Nationality getter-én keresztül, kiolvasva a nationality értékét, majd ezt szótárkulcsként használva, visszaadja az osztálypéldányra beállított nemzetiséghez tartozó kutyahangot. Ha nincs a szótárban a beállított nemzetiség (mint kulcs), akkor a "yip-yip" kutyahangot adja vissza. 

[A ("Kutya" helyett) "Dog" osztály egy kissé realisztikusabb és futtatható változatának mintakódja a fiddle-n.](https://dotnetfiddle.net/R5RUQG)  Példa a property-k és [Dictionary-k](https://chevenix.wordpress.com/2011/04/16/hogyan-mukodik-a-dictionary/) használatára 
#### Overloading
Ez a kód az előzőhöz hasonló, de itt van paraméter nélküli konstruktor is, melynek hívása esetén, a "variety" osztály szintű változó a "Malamut" értéket kapja. 
Továbbá van egy paraméteres bark metódus mely közvetlenül megadja az adott objektum ugatási szövegét, bármi is annak nemzetisége (nationality).

[A "Dog" osztály következő futtatható változatának, mintakódja a fiddle-n.](https://dotnetfiddle.net/KH7FGu)
 Példa a property-k és [overloading](https://www.tankonyvtar.hu/hu/tartalom/tamop412A/2011-0003_15_programozas_alapjai/10_5_fuggveny_overloading_3cqJmTJrFK45H3bM.html) használatára. 
***
Az ebben a github repóban használt sequence osztályban 3 különböző szignatúrájú konstruktor készült.
[Az osztály kódja ide kattinva elérhető.](https://github.com/edutainer/progtetelek/blob/master/conseq/Sequence.cs)
***
### Statikus osztályok
A statikus osztályok adattagjai példányosítás nélkül is helyet kapnak a memóriában, tehát mint statikus példányok a new operátor használata nélkül is részei a programnak, elemeikre - megfelelő módon - hivatkozhatunk más programrészekből is. Ilyen értelemben, objektumként is hivatkozhatunk rájuk.
### Belépési pont - "Hello World!"  
Minden C# alkalmazás belépési pontja, a "main(...)" metódus, mely egy statikus osztály metódusa. Tehát a legegyszerűbb alkalmazásnak is tartalmaznia kell legalább egy osztályt. 
[Statikus metódus / Belépési pont - a repónk Program osztálya](https://github.com/edutainer/progtetelek/blob/master/conseq/Program.cs)

***

[Egy szemléltető példa (ez még **c++** volt)](http://alea.uw.hu/prog_tetel/oop/felkeszul/OOP_bevez.txt). Megj: itt a property fogalmát nagyon-nagyon "leegyszerűsítettem"! :)

[Viszonylag egyszerű mintafeladat (HF)](http://alea.uw.hu/prog_tetel/oop/felkeszul/szinhaz.txt)
* [Megoldás helyett, a fenti színház feladathoz kapcsolódó példakód, magyarázat nélkül](http://alea.uw.hu/prog_tetel/oop/felkeszul/all_in_1.cs)
* [Adatkezelés](http://alea.uw.hu/prog_tetel/oop/felkeszul/feltolt38_cs.html)

***
Adósok maradtunk, a **metódusok jellemzésével**, mely a fenti példák alapos átgondolása nyomán, - remélhetőleg - érthetővé válik:

A metódusok az "osztályból készült" egyes objektumpéldányokon keresztül hívhatók meg, a meghívásuk során használt objektum **adataihoz korlátozás nélkül hozzáférnek** és az objektumpéldányokon **kívülről történő elérhetőségük** a program fejlesztője által **szabályozható**.

