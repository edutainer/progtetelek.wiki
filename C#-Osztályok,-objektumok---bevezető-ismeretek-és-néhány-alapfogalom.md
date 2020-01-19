## C# Osztályok, objektumok - bevezető ismeretek és néhány alapfogalom.
A Java nyelvhez hasonló módon, a c# kód is (lényegében) **osztályokból**, **objektumokból** és **interfészekből** áll. Első lépésben - az egyszerűség kedvéért - a _**kód szerkezetét**_ három alapfogalom felhasználásával fogjuk jellemezni:
 * **statikus osztályok**
 * **nem statikus osztályok**
 * (dinamikus) **objektumok**
### Nem statikus osztályok és Objektumok
A _**nem statikus osztályokat**_ gyakran említik, a dinamikus **objektumok "tervrajzaiként"** (utóbbiakra a továbbiakban egyszerűen objektum-ként hivatkozunk). _Meghatározzák az általuk leírt objektumtípus **adatváltozóit**, és **műveleteit**._
  *  Az egy-egy objektum _**változóiban tárolt adatok**_ (field), az adott **objektum állapotát** írják le.
  *  A **_műveleteket_** pedig olyan **alprogramok valósítják meg, amelyek az objektumpéldány adatváltozóinak értékeivel** dolgoznak. Módosítják a változók értékeit (tehát az objektum állapotát) és/vagy az objektum állapotának megfelelő (azt jellemző) értékeket nyújtanak más programelemek számára. A _**műveletek**_ lehetnek un. **metódusok** (method), vagy un. **tulajdonságok** (property).
A property-k szerepe az, hogy segítségükkel, kívülről lekérdezhessük, ill. módosíthassuk az objektum állapotát meghatározó adattagokat. Így, egyrészt, lehetőség nyílik "szabályozni" az objektumok közötti kapcsolatokat, másrészt, ha módosítani kell az osztály adatreprezentációját, akkor elég annak belső műveleteit módosítanunk. (Nem kell esetleg több 100000 vagy még több sort átvizsgálnunk.)  A property-kel kapcsolatban megjegyzendő, hogy arra törekszünk, hogy egy-egy property, szeparáltan a lehető legkevesebb adatváltozóval álljon kapcsolatban. Kicsit leegyszerűsítve: ha lehet, egy változó - egy property. (A következő probléma, egyszerű példa olyan esetre, amikor az utóbbi nem lehetséges. Egy pont helyzetének leírására szeretnénk két féle módot is lehetővé tenni: Descartes-, ill. polárkoordináták. Vagyis lehetőséget szeretnénk biztosítani arra, hogy a külső programelemek tetszőlegesen használhassák bármelyiket, a fenti két lehetőség közül, amikor akár ki akarják olvasni-, akár módosítani szeretnék a kérdéses osztályú (pl. pontszerű testet leíró) objektumok helyzetét. Ha pl. a Descartes koordinátákat tárolom közvetlenül, akkor a szög(ek)-, ill. a távolságkoordináta számításához és módosításához is, minden koordinátát tároló változóra szükségem van. És "fordítva" is u.a. )

Nem statikus osztályok elemei önmagukban nem részei a programnak. Csak a felhasználásukkal "életre keltett" objektum példányok kapnak helyet a memóriában, csak ezek használhatók fel a program állapotának kezelése során. Csak ezen objektum példányok elemeire hivatkozhatunk más programrészekből is. (Kivétel: a new operátor.)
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
[A ("Kutya" helyett) "Dog" osztály egy kissé realisztikusabb és futtatható változatának mintakódja a fiddle-n. Példa a property-k és Dictionary használatára ](https://dotnetfiddle.net/R5RUQG)
#### Overloading

[A "Dog" osztály következő futtatható változatának, mintakódja a fiddle-n. Példa a property-k és overloading használatára ](https://dotnetfiddle.net/XZi3BG)

Az ebben a github repóban használt sequence osztályban 3 különböző szignatúrájú konstruktor készült.
[Az osztály kódja ide kattinva elérhető.](https://github.com/edutainer/progtetelek/blob/master/conseq/Sequence.cs)

### Statikus osztályok
A statikus osztályok példányosítás nélkül is helyet kapnak a memóriában, tehát mint statikus példányok a new operátor használata nélkül is részei a programnak, elemeikre - megfelelő módon - hivatkozhatunk más programrészekből is. Ilyen értelemben, objektumként is hivatkozhatunk rájuk.
### Belépési pont - "Hello World!"  
Minden C# alkalmazás belépési pontja, a "main(...)" metódus, mely egy statikus osztály metódusa. Tehát a legegyszerűbb alkalmazásnak is tartalmaznia kell legalább egy osztályt. 
[Statikus metódus / Belépési pont - a repónk Program osztálya](https://github.com/edutainer/progtetelek/blob/master/conseq/Program.cs)

***
[Egy szemléltető példa (ez még **c++** volt)](http://alea.uw.hu/prog_tetel/oop/felkeszul/OOP_bevez.txt). Megj: itt a property fogalmát nagyon-nagyon "leegyszerűsítettem"! :)

[Viszonylag egyszerű mintafeladat (HF)](http://alea.uw.hu/prog_tetel/oop/felkeszul/szinhaz.txt)
* [Megoldás helyett, a fenti színház feladathoz kapcsolódó példakód, magyarázat nélkül](http://alea.uw.hu/prog_tetel/oop/felkeszul/all_in_1.cs)
* [Adatkezelés](http://alea.uw.hu/prog_tetel/oop/felkeszul/feltolt38_cs.html)

***


