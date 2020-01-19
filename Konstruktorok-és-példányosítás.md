### Konstruktorok és példányosítás
Minden osztályhoz tartozik egy speciális metódus, az un. _**konstruktor**_, mely az adott osztály alapján létrehozott objektumok **példányosításakor** (objektumpéldány létrehozása) **fut le**.
#### A konstruktor szerepe
Beállítja az osztály kezdeti állapotát (Inicializálja). Mivel az állapotot az osztályváltozók (más néven adattagok) értékei határozzák meg, ezért lényegében ezek beállításáról van szó. Az alábbi példában, egyetlen osztályváltozó szerepel, ez az int típusú "oltasokSzama".
#### A konstruktor Formája
  Ennek nincs és **nem is lehet visszaadott értéke**. **Neve megegyezik** a kérdéses **osztály nevével**. Legalábbis ha például, a c# nyelvről beszélünk.
#### Példányosítás
Egy-egy **objektum példányt** a **new kulcsszó** segítségével hozunk létre, megadva az **konstruktor nevét**, (vagyis c#-ban, az osztály nevét)  és **paramétereit**.
Készítsünk egy "Kutya" nevű osztályt:
```
class Kutya{
  int oltasokSzama;  // osztályváltozó (adattag)
  public Kutya(){  // Konstruktor
    oltasokSzama = 0; // beállítja az osztályváltozó kezdeti értékét
  }
  public void inc( int ujoltasokszama){  // Metódus
    this.oltasokSzama += ujoltasokszama; // növeli az oltasokSzama osztályváltozó (adattag) értékét,
    // az ujoltasokszama paraméter értékkel.
  }
}
```
Példányosítsuk, majd hívjuk meg az "inc" metódusát, 2-es paraméter értékkel! Így kettővel növelve az oltások számát. Egy c# nyelven készült példa:
```
     Kutya morzsi = new Kutya();
     morzsi.inc(2);
```
