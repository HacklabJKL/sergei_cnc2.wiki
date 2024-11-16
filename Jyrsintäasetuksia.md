Jyrsimen nopeudet asetetaan CAM-ohjelmassa materiaalin ja käytettävän terän mukaan.
Jyrsintäasetuksissa on kolme tärkeää parametria:

* **Spindle speed:** karanopeus eli terän pyörimisnopeus (RPM, kierrosta minuutissa, tällä koneella 6000 - 24000 RPM)
* **Feedrate:** syöttönopeus eli terän liikenopeus (mm/min, millimetriä minuutissa, tällä koneella 1 - 6000 mm/min)
* **Depth of cut:** kuinka syvälle materiaaliin terä työntyy. Paksumpi materiaali leikataan siivu kerrallaan.

Näistä pyörimis- ja liikenopeutta voi muuttaa myös lennosta ohjauskonsolin override-säätimillä.
Jyrsintäsyvyyttä voi muuttaa vain CAM-ohjelmassa.

## Esimerkkejä jyrsintäasetuksista

Tässä perusasetuksia eri materiaaleille ja terille.
Nämä ovat pelkkiä karkeita nyrkkisääntöjä, paljon riippuu myös jyrsintäpolusta ja esim. terän pituudesta.
Parempia saa FSWizardilla laskemalla.

Useimmiten näitä on varaa säätää ylöspäin *Feed Override* säätimellä, kun näkee jyrsinnän lähtevän hyvin liikkeelle.
Jos on epävarma, voi myös aluksi laittaa *Feed Override*:n vaikka 50%:iin kunnes näkee mitä tapahtuu.
Korvia raastava meteli toimii vihjeenä siitä, että nopeus ei ole kohdallaan - mutta joskus esim. pyörimisnopeuden nosto voi auttaa enemmän kuin liikenopeuden laskeminen.

| Materiaali | alle 1 mm terä | 1-2 mm terä | 3-4 mm terä | 5-8 mm terä |
|------------|----------------|-------------|-------------|-------------|
| **Puu**    | 24000 RPM      | 24000 RPM   | 20000 RPM   | 15000 RPM   |
|            | 100 mm/min     | 200 mm/min  | 1000 mm/min | 800 mm/min  |
|            | 1 mm syvyys    | 2 mm syvyys | 3 mm syvyys | 5 mm syvyys |
| | | | | |
| **Muovi**  | 15000 RPM      | 12000 RPM   | 10000 RPM   | 10000 RPM   |
|            | 100 mm/min     | 200 mm/min  | 1000 mm/min |  800 mm/min |
|            | 0.5 mm syvyys  | 1 mm syvyys | 2 mm syvyys | 3 mm syvyys |
| | | | | |
|**Alumiini**| 24000 RPM      | 24000 RPM   | 24000 RPM   | 15000 RPM   |
|            | 50 mm/min      | 200 mm/min  | 400 mm/min  | 500 mm/min  |
|            | 0.2 mm syvyys  |0.5 mm syvyys| 1 mm syvyys | 3 mm syvyys |
| | | | | |
| **Teräs**  | 24000 RPM      | 24000 RPM   | 12000 RPM   | 8000 RPM    |
| (karbiditerä) | 50 mm/min      | 100 mm/min   | 200 mm/min  | 400 mm/min  |
|            | 0.1 mm syvyys  |0.2 mm syvyys| 1 mm syvyys | 2 mm syvyys |
| | | | | |
| **Teräs**  | 20000 RPM      | 15000 RPM   | 10000 RPM   | 8000 RPM    |
| (HSS-terä) | 50 mm/min      | 50 mm/min   | 100 mm/min  | 200 mm/min  |
|            | 0.1 mm syvyys  |0.2 mm syvyys| 1 mm syvyys | 2 mm syvyys |

Syviä muotoja jyrsittäessä kannattaa laittaa sivupalkista "Air blast: Auto" päälle, joka puhaltaa lastuja pois jyrsintäurasta.

Terästä jyrsittäessä kannattaa laittaa Fluid-kohdasta leikkuunesteen syöttö 25%:iin tai suuremmaksi.
Alumiinia voi yleensä jyrsiä ilmankin leikkuunestettä.

## Jyrsintäasetusten haku FSWizardilla

Jyrsintäasetusten hakuun voi käyttää myös [FSWizard](https://app.fswizard.com/)-ohjelmaa. Siihen syötetään tarkat tiedot terästä ja materiaalista, ja se laskee suositeltavat arvot. Käytännössä lasketut arvot ovat käyttökelpoisia, mutta eivät välttämättä parhaat mahdolliset kuhunkin tilanteeseen.