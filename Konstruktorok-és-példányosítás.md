### Konstruktorok és példányosítás
Minden osztályhoz tartozik egy speciális metódus, az un. _**konstruktor**_, mely az adott osztály alapján létrehozott objektumok **példányosításakor** (objektumpéldány létrehozása) **fut le**.
#### A konstruktor szerepe
**Beállítja az osztály kezdeti állapotát (Inicializálja)**. Mivel az állapotot az objektumváltozók (más néven **adattagok**) értékei határozzák meg, ezért lényegében ezek **beállításáról van szó**. Az alábbi példában, egyetlen osztályváltozó szerepel, az int típusú "oltasokSzama".
#### A konstruktor Formája
  Ennek nincs és **nem is lehet visszaadott értéke**. **Neve megegyezik** a kérdéses **osztály nevével**. Legalábbis, ha például, a c# nyelvről beszélünk.
#### Példányosítás
Egy-egy **objektum példányt** a **new kulcsszó** segítségével hozunk létre, megadva az **konstruktor nevét**, (vagyis c#-ban, az osztály nevét)  és **paramétereit**.
Készítsünk egy "Hazikedvenc" nevű osztályt:
```
class Hazikedvenc{
  int oltasokSzama;  // változó (adattag)
  public Hazikedvenc(){  // Konstruktor
    oltasokSzama = 0; // beállítja a változó kezdeti értékét
  }
  public void inc( int ujoltasokszama){  // Metódus
    this.oltasokSzama += ujoltasokszama; // növeli az oltasokSzama változó (adattag) értékét,
    // az ujoltasokszama paraméter értékkel.
  }
}
```
Példányosítsuk, majd hívjuk meg az "inc" metódusát, 2-es paraméter értékkel! Így kettővel növelve az oltások számát. Egy c# nyelven készült példa:
```
     Hazikedvenc frakk = new Hazikedvenc(); // új Hazikedvenc példány
     frakk.inc(2); // 2-vel növeli az oltasokSzama változó (adattag) értékét 
```
Vagy,
```
     Hazikedvenc lukrecia = new Hazikedvenc(); // új Hazikedvenc példány
     lukrecia.inc(3); // 3-mal növeli az oltasokSzama változó (adattag) értékét 
```
