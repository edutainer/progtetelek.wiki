## Öröklés (Inheritance)
Szükséges előismeretek: [C# Osztályok és Objektumok - Bevezető és Alapfogalmak.](https://github.com/edutainer/progtetelek/wiki/C%23-Osztályok,-objektumok---bevezető-ismeretek-és-néhány-alapfogalom)

Ha egy alaposztályt **_többféle módon is szeretnénk bővíteni_**, adat- és program tagokkal (field, property, method), akkor egy ilyen "bővítést" úgy valósítunk meg, hogy egy **_az adott bővítésnek megfelelő_**, **_külön leszármazott osztályt hozunk létre_**. A leszármazott osztály, c**sak az új osztálytagokat tartalmazza explicit módon**, de valójában **az alaposztály tagjait is használhatjuk** a leszármazott osztályon keresztül. Ezzel lehetővé válik **a programkód _hierarchikus szervezése_**, és ezáltal **_áttekinthetőségének_ növelése**, ill. az egymástól **_független kódrészek/adatok_ külön kezelése**, a programrészek **_közös funkcióinak_ közös programelemek** segítségével történő megvalósítása mellett.
#### Egészítsük ki a "[Konstruktorok és példányosítás](https://github.com/edutainer/progtetelek/wiki/Konstruktorok-%C3%A9s-p%C3%A9ld%C3%A1nyos%C3%ADt%C3%A1s)" szócikkben szereplő progaramot úgy, hogy kiterjesztettük a fenti osztályt:

  class Kutya extends hazikedvenc{
     public void ugat(){
         Console.Writeline("vau-vau");
     }
  }
A Kutya osztály örökli a Hazikedvenc osztály osztályváltozóit (ebben a példában csak egyet), valamint a metódusait.
A Kutya osztályú (típusú) objektumnak már használhatjuk az ugat() metódusát is. Kívülről is, hiszen publikus.
```
Kutya frakk = new Kutya();
frakk.ugat();  // "vau-vau"
frakk.inc(1);  // eggyel nő a "frakk" nevű objektum "oltasokSzama" adattagjának értéke.
```
Mielőtt tanulmányoznánk az öröklést illusztráló alábbi példát, meg kell ismerkednünk a [linnq-val, ill. a lambda kifejezésekkel](https://github.com/edutainer/progtetelek/wiki/Linq,-lambda-kifejez%C3%A9sek-(lambda-expressions)--%C3%A9s-%22expression-body%22)!

[Kód példa a fiddle-ön:](https://dotnetfiddle.net/QguKIY)
Beágyazás html-be: <iframe width="100%" height="475" src="https://dotnetfiddle.net/Widget/QguKIY" frameborder="0"></iframe>

Folyt. köv. … 


