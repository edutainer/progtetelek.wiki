## Euklideszi Algoritmus
## Két egész szám legnagyobb közös osztója (LNKO - GCD)
Ha a két szám helyett, a kisebbik és a különbség LNKO-ját tekintjük, könnyen belátható, hogy ez azonos az "eredeti" két szám LNKO-jával. Ha a>b, LNKO(a, b) helyett, a vele egyenlő LNKO(a-b,b) értéket véve egyszerűsödik a feladat, mert kisebb számok LNKO-ját kell meghatároznunk. Ezt a "trükköt" ismételten alkalmazva, "nem túl sok" lépésben eljutunk abba az állapotba, melyben a két szám megegyezik. (Lehet hogy mindkettő 1 értékű.) Ez természetesen **azonos a keresett LNKO-val**. A következő lépésben, a különbségként kapott érték, 0 lenne.
```
       int lnko(int a, int b){
            while (a != b){
                if (a < b)
                    b -= a;
                else
                    a -= b;
            }
            return a;
        }
```

### Még hatékonyabb eljárás (Euklideszi Algoritmus)
A fenti eljárás egyes lépéseiben, a két szám különbsége helyett, használjuk fel az a%b maradékot! Nyilvánvaló, hogy ez nem más, mint b többszöri kivonása a-ból (itt is feltételeztük, hogy a>b). Tehát az LNKO itt is változatlan az egyes lépések során, de "nagyobb lépésekben haladunk". Így, "többnyire" kevesebb, de biztosan nem több lépésben jutunk el a 0 maradékig, ami azt jelzi, hogy a legutóbbi osztó az LNKO.
```
       int lnko(int a, int b){
           while (a != 0 && b != 0){
               if (a > b)
                    a %= b;
               else
                    b %= a;
           }
           if (a == 0)
                return b;
           else
                return a;
       }
```
Rekurzióval:
```
        int lnko_r(int a, int b){
            if (a == 0)
                return b;
            if (b == 0)
                return a;
            if (a > b)
                return lnko_r(a % b, b);
            else
                return lnko_r(a, b % a);
        }
```  
## Két egész szám legkisebb közös többszöröse (LKKT - LCM)
Mely tényezőket tartalmazza az LKKT?

Az _**a**_ saját törzstényezőit * a közös törzstényezőket (LNKO) * _**b**_  saját törzstényezőit.

Mely tényezőket tartalmazza _**a**_ és _**b**_ szorzata?

_**a**_ saját törzstényezőit * közös törzstényezőket (LNKO) * _közös törzstényezőket ismét (LNKO)_ * _**b**_  saját törzstényezőit.

Tehát, LKKT = Szorzat / LNKO.
```
        int lkkt(int a, int b)
                    return a*b / lnko;
        }

```
Bővebben: [algoritmizalas_alapjai.pdf](https://www.tankonyvtar.hu/hu/tartalom/tamop425/0005_22_algoritmizalas_alapjai_pdf/22_algoritmizalas_alapjai.pdf)
