## Bevezetés a programozási tételek programkódjaihoz
### Szükséges előismeretek
[Bevezetés az imperatív kódolásba: változók, értékadás, ciklusok elágazások](https://github.com/edutainer/progtetelek/wiki/Bevezet%C3%A9s-az-imperat%C3%ADv-k%C3%B3dol%C3%A1sba:-v%C3%A1ltoz%C3%B3k,-%C3%A9rt%C3%A9kad%C3%A1s,-ciklusok-el%C3%A1gaz%C3%A1sok)



### Mit jelent az, hogy programozási tételek?
Az elkészült programokat futtatva tipikus helyzet, hogy bizonyos feltételek teljesülése esetén, gond nélkül elvégzi a neki szánt feladatot. Ua. ha megváltozik a program környezetének állapota, hibásan fut, esetleg teljesen használhatatlan eredménnyel. Rosszabb esetben nem derül ki időben hogy pl. hibás adatokat szolgáltat. Ez kritikus helyzetben akár katasztrófát is okozhat! Közismertek például [a Boeing 737](https://www.portfolio.hu/gazdasag/20200118/ujabb-szoftverhibat-talaltak-a-boeing-737-max-gepeken-412919) tragikus következményekkel járó szoftverhibái. Ezért, a programok helyes működéséről meg kell győződnünk. Ez általában tesztelés segítségével történik. A tesztelés szükséges alapossága, függ attól is, hogy mennyire komoly következményekkel járhatnak az esetleges hibák. Kritikus esetekben szükségessé válhat, hogy a program működésére vonatkozó bizonyos állításokat matematikai egzaktsággal bizonyítani tudjunk.
Bonyolultabb esetekben ez komoly nehézségeket jelenthet ill. jelent. Jelen tanulmányaink során, olyan egyszerű feladatokkal foglalkozunk, amikor ez felkészült informatikusok számára, nem jelent nehézséget. Mi azonban, még kezdőként tanulmányozva a programozás alapjait, nem vállalkozunk formális bizonyítások tanulmányozására. Mindössze megállapítjuk, hogy azok az az egyszerű kódok, melyekkel foglalkozunk, bizonyos előfeltételek esetén bizonyíthatóan végrehajtanak egy-egy jól meghatározott feladatot. Az egzakt bizonyításhoz a körülmények egzakt leírása lenne szükség. Gondolom kevesen bánják, hogy jelenleg ezzel nem foglalkozunk. Vagyis a kódokon kívül, - azok futtatásával kapcsolatban - csak olyan előfeltételekről, és az eredményektől elvárt követelményekről fogunk beszélni, melyek nem igényelnek különösebben elvont gondolkodást, és bonyolult fokozottan precíz megfogalmazásokat.

## Javasolt olvasnivaló
[EKTF Wiki](http://aries.ektf.hu/~hz/wiki7/kezdolap)

Reiter I. [C# + … + FORMS + WPF + DB](http://bekefi.kfg.hu/csp/csharp.pdf)

Reiter I. [C# + … + VS](https://mek.oszk.hu/10300/10384/10384.pdf)

Reiter I. [C# + … + FORMS](https://reiteristvan.files.wordpress.com/2018/01/reiter-istvc3a1n-c-programozc3a1s-lc3a9pc3a9src591l-lc3a9pc3a9sre.pdf)

Illés Z. [Programozás C# nyelven](http://compalg.inf.elte.hu/~tony/Informatikai-Konyvtar/09-Programozas%20C-sharp%20nyelven/Programozas-Csharp-nyelven-Konyv.pdf)

* [javasolt_reszek](http://alea.uw.hu/prog_tetel/oop/felkeszul/Ajanlott_irodalom_javasolt_reszei.html)

[csharp-ekf.pdf](http://csharptk.ektf.hu/download/csharp-ekf.pdf)

