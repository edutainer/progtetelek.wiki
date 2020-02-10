**Először is, ajánlott figyelmesen elolvasni (az alapos megértésre törekedve) az alább linkelt cikkeket:**

[ NET-es programozási technológiák - **LINQ**](https://www.tankonyvtar.hu/hu/tartalom/tamop412A/2011-0038_23_biro_kovasznai_hu/ch15.html)
* [Lambda kifejezések](https://www.tankonyvtar.hu/hu/tartalom/tamop412A/2011-0038_23_biro_kovasznai_hu/ch15.html#id519070)

[LINQ lekérdezések - Prognyelvek portál - ELTE](http://nyelvek.inf.elte.hu/leirasok/Csharp/index.php?chapter=25)

Az alábbi példában, a 
```
r => rnd.Next()
```
lambda kifejezést fogjuk használni, mely az "_**r**_" paraméternek (vagyis a kifejezés bal oldalának) minden értékéhez, egy új véletlen számot rendel.

Egy _**linq**_ példa, melyet később fel fogunk használni:
> "[ ... _egyszerű (csak „return …;”) jobb oldal esetén nem kötelező sem a return-t, sem a kapcsos zárójeleket szerepeltetni_](https://www.tankonyvtar.hu/hu/tartalom/tamop412A/2011-0038_23_biro_kovasznai_hu/ch15.html#id519070)"

```
Enumerable.Range(-50, 100).//Hozzunk létre egy [-50, 50), azaz -50-től +49 -ig terjedő számtartományt!
OrderBy(r => rnd.Next()).//Rakjuk véletlen sorrendbe!
Take(30); //Vegyük az első 30 db elemet
```
A fenti linq kifejezés visszaad egy 30 elemű - ismétlődést nem tartalmazó (!) - számsorozatot, melynek elemei a -50 -től +49 -ig terjedő számtartományból kerülnek ki.

**Expression body**

A továbbiakban szintén felhasználjuk a következő példában látható függvénydefiníciót. Vegyük észre, hogy az alább olvasható függvénydefiníció paramétere (d), itt közvetlenül a lambda kifejezés "bal oldalaként" szolgál (a lambda kifejezés "bemeneti paramétereként" is) - az alábbi formában. Anélkül, hogy külön is szerepeltetnénk a "d paramétert", azaz a szóban forgó bal oldalt:
```
 int osszegKepzes(int d) =>
		(from int v in new []{ 3, 4, 5, 44, 55} where v % d == 0 select v).Sum();
```
Ha például a fenti függvényt 4-es paraméterértékkel hívjuk, akkor 48-at fog visszaadni, hiszen a felhasznált sorozatból, csak a 4 és a 44 osztható 4-gyel.
[Futtatható kódváltozat a FIDDLE-n](https://dotnetfiddle.net/GqjVlv)

Ld. [Expression body definition](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-operator#expression-body-definition)

[Régi szakköri mintapélda](http://alea.uw.hu/szakkor/2012_12_14.html)

