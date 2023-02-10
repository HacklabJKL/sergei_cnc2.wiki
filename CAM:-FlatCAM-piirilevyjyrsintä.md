[FlatCAM](http://flatcam.org/) on tarkoitettu erityisesti piirilevyjen jyrsintää varten.
Se lukee esimerkiksi [KiCad](https://www.kicad.org/):lla tehdyt [Gerber](https://en.wikipedia.org/wiki/Gerber_format)-muotoiset piirilevykuvat ja luo niistä G-koodin jyrsintä varten.

Materiaaliksi tarvitaan kuparipinnoitettu piirilevy, joko 1- tai 2-puoleinen.
Ensimmäiseksi jyrsitään kapealla kaiverrusterällä pois kupari haluttujen alueiden ympäriltä, jolloin ne erottuvat omiksi johtimikseen.
Mahdolliset tyhjät alueet kannattaa jo piirilevyeditorissa täyttää esimerkiksi maatasolla, muutoin ne jäävät vain ylimääräisiksi kuparialueiksi jotka eivät ole yhteydessä mihinkään.
Jyrsin tekee johtimien ympärille vain kapeat eristysvälit, eikä tarpeetonta kuparia ole tarpeen jyrsiä kokonaan pois kaikkialta.

## Tiedostojen lataus FlatCAMiin

Yksikerroksiseen piirilevyyn tarvitaan kolme tiedostoa: **Front Copper**, **Edge Cuts** ja **Drills**.
Näistä ensimmäinen sisältää piirilevykuviot, toinen piirilevyn ulkorajat ja viimeinen porattavien reikien tiedot.
FlatCAM:ssa kuviot ja rajat avataan valikosta **File** -> **Open Gerber** ja poraustiedot **File** -> **Open Excellon**.

Tiedostojen avauksen jälkeen näkymän pitäisi näyttää suunnilleen tältä:

![image](https://user-images.githubusercontent.com/922265/218175226-443f9656-b0b6-48e0-8f40-0b365d4c5343.png)
