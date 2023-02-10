[FlatCAM](http://flatcam.org/) on tarkoitettu erityisesti piirilevyjen jyrsintää varten.
Se lukee esimerkiksi [KiCad](https://www.kicad.org/):lla tehdyt [Gerber](https://en.wikipedia.org/wiki/Gerber_format)-muotoiset piirilevykuvat ja luo niistä G-koodin jyrsintä varten.
[FlatCAM:n oma ohje](http://flatcam.org/manual/index.html) on kattava, mutta ohjelma on hyvin monipuolinen ja valittavia asetuksia on paljon.
Siksi tällä wikisivulla on esitetty yksinkertaistettu versio yleisimpiin tapauksiin.

Materiaaliksi tarvitaan kuparipinnoitettu piirilevy, joko 1- tai 2-puoleinen.
Ensimmäiseksi jyrsitään kapealla kaiverrusterällä pois kupari haluttujen alueiden ympäriltä, jolloin ne erottuvat omiksi johtimikseen.
Mahdolliset tyhjät alueet kannattaa jo piirilevyeditorissa täyttää esimerkiksi maatasolla, muutoin ne jäävät vain ylimääräisiksi kuparialueiksi jotka eivät ole yhteydessä mihinkään.
Jyrsin tekee johtimien ympärille vain kapeat eristysvälit, eikä tarpeetonta kuparia ole tarpeen jyrsiä kokonaan pois kaikkialta.

## Tiedostojen lataus FlatCAMiin

Yksikerroksiseen piirilevyyn tarvitaan yleensä kolme tiedostoa: **Front Copper**, **Edge Cuts** ja **Drills**.
Näistä ensimmäinen sisältää piirilevykuviot, toinen piirilevyn ulkorajat ja viimeinen porattavien reikien tiedot.
FlatCAM:ssa kuviot ja rajat avataan valikosta **File** -> **Open Gerber** ja poraustiedot **File** -> **Open Excellon**.

Tiedostojen avauksen jälkeen näkymän pitäisi näyttää suunnilleen tältä:

![FlatCAM perusnäkymä](https://user-images.githubusercontent.com/922265/218175226-443f9656-b0b6-48e0-8f40-0b365d4c5343.png)

## Kuvioiden jyrsintäpolut

Kuvioiden jyrsintään sopii erityisen hyvin [terä numero #91](https://github.com/HacklabJKL/sergei_cnc2/wiki/Jyrsinter%C3%A4t#v-ter%C3%A4t).
Se on 45° kulmassa oleva kaiverrusterä, joka tekee n. 0.1 mm leveän uran.
Vähemmän tarkkoihin piirilevyihin voi käyttää myös terää **#92** joka tekee n. 0.3 mm leveän uran.
Tällöin isojen alueiden jyrsintä on nopeampaa.

FlatCAM:ssa tuplaklikataan tiedostolistasta kuviot sisältävää **F_Cu** tiedostoa, jolloin avautuu **Properties**-välilehti.
Siinä valitaan **Isolation routing**.
Oletusasetuksena on 0.1 mm leveä terä.
**Passes** kannattaa nostaa esimerkiksi 5:een, jotta eristysväli on leveämpi.
Sitten painetaan **Generate Geometry**.

![FlatCAM Isolation Tool](https://user-images.githubusercontent.com/922265/218177677-cce481d9-01f8-4feb-b87c-33826f451638.png)

Tämän jälkeen aukeaa **Geometry Object** näkymä, jossa täytyy asettaa jyrsintäparametrit.
Oletuksista täytyy muuttaa **V-Tip Angle** = **45°** ja **Spindle speed** = **24000**.
Sitten painetaan **Generate CNCJob**.

![FlatCAM Geometry Object](https://user-images.githubusercontent.com/922265/218178555-5118b67f-4bdf-45bf-9d80-65cd010b8664.png)

Nyt lopputuloksena olevat eristevälit näkyvät esikatselussa sinisenä.
Vasemmasta reunasta näkyy arvioitu jyrsintäaika.
Käytännössä feedratea voi lennosta hieman nostaa kun jyrsintä on lähtenyt hyvin alkuun, mikä lyhentää aikaa.

Jyrsintäpolku tallennetaan G-koodiksi valitsemalla **Save CNC Code**.

![FlatCAM CNC Job](https://user-images.githubusercontent.com/922265/218179139-a6b0c4c8-4b6d-4090-943c-e0de3a5f44fd.png)

## Reikien jyrsintäpolut

Seuraavaksi tuplaklikataan **Project**-välilehdellä poraustiedostoa.
Listassa näkyvät kaikki piirilevyllä käytetyt reikien koot.
Käytännössä helpointa on käyttää reiän koosta riippumatta 0.8 mm leveää jyrsinterää **#11**.
Sillä voi tehdä myös isommat reiät jyrsimällä ympyrän.

Valitse listasta **shift**-näppäimen kanssa klikkaamalla kaikki koot, ja avaa sitten **UTILITIES**-valikko.
**Milling Diameter** on oletuksena 0.8 mm.
FlatCAM:ssa on kuitenkin sellainen ominaisuus, että jos jyrsittävänä on 0.8 mm reikiä, täytyy terän koko asettaa aavistuksen pienemmäksi eli esimerkiksi arvoon 0.79 mm.
Sitten klikataan **Mill Drills**.

Useimpiin piirilevyihin riittää 0.8 mm reikien koko.
Mikäli on tarpeen tehdä pienempiä reikiä, täytyy niistä kullekin olla oikean kokoinen poranterä ja käyttää **Drilling Tool** valintaa.

![FlatCAM Mill Drills](https://user-images.githubusercontent.com/922265/218180494-0670c894-6229-4c51-a3a6-16019a28f265.png)

Seuraavaksi avautuu jälleen **Geometry Object** näkymä jyrsintäasetuksia varten.
Oletuksista kannattaa muuttaa **Multi-Depth** päälle, 0.8 mm on sopiva kerrossyvyys, ja **Spindle speed** = **24000**.
Tavallisesti piirilevymateriaali on 1.6 mm paksua, jolloin 2.4 mm syvyys on ihan sopiva jotta reiät menevät hyvin läpi.

![FlatCAM Drill Geometry](https://user-images.githubusercontent.com/922265/218182109-5b318ee3-f0ef-4150-b49e-f1210c0e03c4.png)

Lopuksi jälleen valitaan **Generate CNCJob** ja avautuvasta näkymästä **Save CNC Code**.
Tämä tiedosto tallennetaan eri nimelle kuin aiempi.

## Ulkoreunan jyrsintäpolku

Viimeisenä tuplaklikataan **Edge Cuts**-tiedostoa, jossa ovat piirilevyn ulkoreunat, ja käyttöön valitaan **Cutout Tool**.
Ulkoreunan jyrsintään voi käyttää samaa 0.8 mm terää kuin reikiinkin.
Oletuksista vaihdetaan siis **Tool Dia** = **0.8 mm**, 


# Jyrsinnän aloitus

Tämän voi sitten avata [LinuxCNC:n käyttöliittymään](https://github.com/HacklabJKL/sergei_cnc2/wiki/LinuxCNC-k%C3%A4ytt%C3%B6liittym%C3%A4)