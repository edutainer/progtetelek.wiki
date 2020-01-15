## Öröklés (Inheritance)
Szükséges előismeretek: [C# Osztályok és Objektumok - Bevezető és Alapfogalmak.](https://github.com/edutainer/progtetelek/wiki/C%23-Osztályok,-objektumok---bevezető-ismeretek-és-néhány-alapfogalom)

Ha egy alaposztályt **_többféle módon is szeretnénk bővíteni_**, adat- és program tagokkal (field, property, method), akkor minden egyes bővítést úgy valósítunk meg, hogy egy **_az adott bővítésnek megfelelő_**, **_külön leszármazott osztályt hozunk létre_**. A leszármazott osztály, c**sak az új osztálytagokat tartalmazza explicit módon**, de valójában **az alaposztály tagjait is használhatjuk** a leszármazott osztályon keresztül. Ezzel lehetővé válik **a programkód _hierarchikus szervezése_**, és ezáltal **_áttekinthetőségének_ növelése**, ill. az egymástól **_független kódrészek/adatok_ külön kezelése**, a programrészek **_közös funkcióinak_ közös programelemek** segítségével történő megvalósítása mellett. 

[Kód példa a fiddle-ön:](https://dotnetfiddle.net/QguKIY)
Beágyazás html-be: <iframe width="100%" height="475" src="https://dotnetfiddle.net/Widget/QguKIY" frameborder="0"></iframe>
Folyt. köv. … 


