## Öröklés (Inheritance)
Szükséges előismeretek: [C# Osztályok és Objektumok - Bevezető és Alapfogalmak.](https://github.com/edutainer/progtetelek/wiki/C%23-Osztályok,-objektumok---bevezető-ismeretek-és-néhány-alapfogalom)

Ha egy alaposztályt akár többféle módon is **_szeretnénk bővíteni_**, **új adat-, ill. program tagokkal** (field, property, method), akkor egy ilyen "bővítést" úgy valósítunk meg, hogy egy **_az adott bővítésnek megfelelő_**, **_külön leszármazott osztályt hozunk létre_**. A leszármazott osztály, **csak az új osztálytagokat tartalmazza explicit módon**, de valójában **az alaposztály tagjait is használhatjuk** a leszármazott osztályon keresztül. Ezzel lehetővé válik **a programkód _hierarchikus szervezése_**, és ezáltal **_áttekinthetőségének_ növelése**, ill. az egymástól **_független kódrészek/adatok_ külön kezelése**, a programrészek **_közös funkcióinak_ közös programelemek** segítségével történő megvalósítása mellett.
#### Egészítsük ki a "[Konstruktorok és példányosítás](https://github.com/edutainer/progtetelek/wiki/Konstruktorok-%C3%A9s-p%C3%A9ld%C3%A1nyos%C3%ADt%C3%A1s)" szócikkben szereplő progaramot úgy, hogy kiterjesztjük az ott bemutatott  Hazikedvenc osztályt (mint "ősosztályt") egy "Kutya" nevű ("leszármazott") osztállyá:
```
 class Kutya : Hazikedvenc{ //A leszármazott osztály
   public void ugat(){ // Új metódus
    Console.WriteLine("vau-vau");
   }
   public void show(){ // Új metódus
    Console.WriteLine($"{this.oltasokSzama} alkalommal oltották.");
   }	
 }
```
A Kutya nevű osztály (a "leszármazott osztály") örökli a "Hazikedvenc" nevű osztály osztályszintű változóit (ebben a példában csak egyet), valamint a metódusait, de kiegészül egy "ugat" nevű metódussal. Így a Kutya osztályú (típusú) objektumokra már használhatjuk az ugat() metódust is. Kívülről is, hiszen publikus.
```
 Kutya frakk = new Kutya(); //A leszármazott osztály új példánya
 frakk.ugat();  // Kiírja, hogy "vau-vau"
 frakk.inc(1);  // Eggyel nő az értéke, a "frakk" nevű változó által tartalmazott objektum "oltasokSzama" adattagjának.
 frakk.show();  // Kiírja, hogy hány alkalommal kapott oltást ("oltasokSzama" adattag értéke).
```
[A fenti példa futtatható kódja a fiddle oldalán](https://dotnetfiddle.net/v9U5HJ)
***
Mielőtt tanulmányoznánk az öröklést illusztráló alábbi példát, meg kell ismerkednünk a [linq-val, ill. a lambda kifejezésekkel](https://github.com/edutainer/progtetelek/wiki/Linq,-lambda-kifejez%C3%A9sek-(lambda-expressions)--%C3%A9s-expression-body)!
#### Mintafeladat
 1. Készítsünk egy alaposztályt, melynek van egy egészekből álló tömb adattagja! A konstruktor úgy készüljön, hogy töltse fel a tömböt véletlen számokkal! Aki hajlandó rákeresni problémákra a google keresőben, (olvasson utána, majd) készítsen el, egy az [object osztály-tól örökölt ToString metódust](https://www.webmaster442.hu/programozzunk-c-ban-4-resz/) felülíró ([override](https://github.com/edutainer/progtetelek/wiki/Override-%C3%A9s-egy%C3%A9b-az-%22absztrakt-oszt%C3%A1lyokhoz%22-kapcsol%C3%B3d%C3%B3fogalmak)) függvényt is, mellyel string-gé alakítjuk a tömb tartalmát!
 2. Készítsük egy leszármazott osztályt, mely örökli a fenti alaposztálytól az adattagját és metódusait, és ezen felül, tartalmaz egy olyan metódust, amely visszaadja a paraméterként kapott számmal - maradék nélkül - osztható tömbelemek összegét.
   
#### Egy lehetséges megoldás, 
(Linq, lambda-expressions és expression-body felhasználásával):
[Kód példa a fiddle-ön:](https://dotnetfiddle.net/Axan8Z)




