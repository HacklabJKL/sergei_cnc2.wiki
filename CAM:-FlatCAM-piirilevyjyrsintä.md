[FlatCAM](http://flatcam.org/) on tarkoitettu erityisesti piirilevyjen jyrsintää varten.
Se lukee esimerkiksi [KiCad](https://www.kicad.org/):lla tehdyt [Gerber](https://en.wikipedia.org/wiki/Gerber_format)-muotoiset piirilevykuvat ja luo niistä G-koodin jyrsintä varten.
[FlatCAM:n oma ohje](http://flatcam.org/manual/index.html) on kattava, mutta ohjelma on hyvin monipuolinen ja valittavia asetuksia on paljon.
Siksi tällä wikisivulla on esitetty yksinkertaistettu versio yleisimpiin tapauksiin.

Materiaaliksi tarvitaan kuparipinnoitettu piirilevy, joko 1- tai 2-puoleinen.
Siitä jyrsitään kapealla kaiverrusterällä pois kupari haluttujen alueiden ympäriltä, jolloin ne erottuvat omiksi johtimikseen.
Mahdolliset tyhjät alueet kannattaa jo piirilevyeditorissa täyttää esimerkiksi maatasolla, muutoin ne jäävät vain ylimääräisiksi kuparialueiksi jotka eivät ole yhteydessä mihinkään.
Jyrsin tekee johtimien ympärille vain kapeat eristysvälit, eikä johtimien ulkopuolelle jäävää kuparia ole tarpeen jyrsiä kokonaan pois kaikkialta.

<img src="https://user-images.githubusercontent.com/922265/218275771-3db2242d-afca-43e2-816c-2f6853de6e1a.png" width="400" /> <a href="https://www.youtube.com/watch?v=8mO9gfq7ywM"><img src="https://user-images.githubusercontent.com/922265/218276490-7ee11bbb-66cc-43ae-bf80-a67f3aa2ccc9.png" /></a>


## Suunnitteluparametrit

Kerhon jyrsimelle sopivat minimikoot piirilevynsuunnitteluun.
Isompia kannattaa käyttää kun se on mahdollista.

* **Trace width:** >= 0.3 mm
* **Trace space:** >= 0.2 mm
* **Hole size:** >= 0.8 mm

Pienempiä reikiä varten ei ole toistaiseksi hankittu teriä, mutta teknisesti n. 0.3 mm on vielä mahdollista porata.

![Piirilevyn parametrit](https://user-images.githubusercontent.com/922265/218275544-95668a1f-4ab3-4863-abdf-fbd5afbc4d29.png)

## Tiedostojen lataus FlatCAMiin

FlatCAM:n viimeisin julkaisu on muutaman vuoden takaa, joten kannattaa käyttää uusinta Beta-versiota.
CNC:n ohjauskoneelle se on asennettu valmiiksi.
Omalle koneelle voi ladata kerhon jyrsimelle sopivat oletusasetukset [täältä](https://github.com/HacklabJKL/sergei_cnc2/tree/main/CAM_configs/FlatCAM).

Yksikerroksiseen piirilevyyn tarvitaan yleensä kolme tiedostoa: **Front Copper**, **Edge Cuts** ja **Drills**.
Näistä ensimmäinen sisältää piirilevykuviot, toinen piirilevyn ulkorajat ja viimeinen porattavien reikien tiedot.
FlatCAM:ssa kuviot ja rajat avataan valikosta **File** -> **Open Gerber** ja poraustiedot **File** -> **Open Excellon**.

Tiedostojen avauksen jälkeen näkymän pitäisi näyttää suunnilleen tältä:

![FlatCAM perusnäkymä](https://user-images.githubusercontent.com/922265/218175226-443f9656-b0b6-48e0-8f40-0b365d4c5343.png)

## Kuvioiden jyrsintäpolut

Kuvioiden jyrsintään sopii erityisen hyvin [terä numero #91](https://github.com/HacklabJKL/sergei_cnc2/wiki/Jyrsinter%C3%A4t#v-ter%C3%A4t).
Se on 45° kulmassa oleva kaiverrusterä, joka tekee n. 0.2 mm leveän uran.

FlatCAM:ssa tuplaklikataan tiedostolistasta kuviot sisältävää **F_Cu** tiedostoa, jolloin avautuu **Properties**-välilehti.
Siinä valitaan **Isolation routing**.
Oletusasetukset 0.25 mm ja 5 passes sopivat useimmille piirilevyille.

Mikäli piirilevykuvassa on käytetty 0.2 mm eristevälejä, pitää **Tools**-taulukossa halkaisijaksi **Dia** vaihtaa 0.19 mm.
Tällöin terä jyrsii hieman matalammalta ja ura on kapeampi.

Lopuksi painetaan **Generate Geometry**.

![FlatCAM Isolation Tool](https://user-images.githubusercontent.com/922265/218274359-0bf6dfbc-43de-47d5-bedf-5de7a54bdbb8.png)

Tämän jälkeen aukeaa **Geometry Object** näkymä, jossa asetetaan terän koko ja jyrsintäparametrit.
Terän asetukset ovat **V-Tip Dia** = **0.10 mm** ja **V-Tip Angle** = **45°**.
Jyrsintänopeuksiksi sopivat **Feedrate X-Y** = **500 mm/min**, **Feedrate Z** = **250 mm/min** ja **Spindle speed** = **24000**.
Näiden pitäisi olla oletuksina, mutta kannattaa tarkistaa.
Sitten painetaan **Generate CNCJob**.

![FlatCAM Geometry Object](https://user-images.githubusercontent.com/922265/218274609-c24e1175-10bb-4fa3-9b30-23d23b6264ce.png)

Nyt lopputuloksena olevat eristevälit näkyvät esikatselussa sinisenä.
Vasemmasta reunasta näkyy arvioitu jyrsintäaika.
Jyrsintäpolku tallennetaan G-koodiksi valitsemalla **Save CNC Code**.

![FlatCAM CNC Job](https://user-images.githubusercontent.com/922265/218274652-2b062e61-d153-43f5-899a-f01b591724f4.png)

## Reikien jyrsintäpolut

Seuraavaksi tuplaklikataan **Project**-välilehdellä poraustiedostoa.
Listassa näkyvät kaikki piirilevyllä käytetyt reikien koot.
Käytännössä helpointa on käyttää reiän koosta riippumatta 0.8 mm leveää jyrsinterää **#11**.
Sillä voi tehdä myös isommat reiät jyrsimällä ympyrän.

Valitse listasta **shift**-näppäimen kanssa klikkaamalla kaikki koot, ja avaa sitten **UTILITIES**-valikko.
**Milling Diameter** on oletuksena oikein eli 0.8 mm, joten klikataan **Mill Drills**.

Useimpiin piirilevyihin riittää 0.8 mm reikien koko.
Mikäli on tarpeen tehdä pienempiä reikiä, täytyy niistä kullekin olla oikean kokoinen poranterä ja käyttää **Drilling Tool** valintaa.

![FlatCAM Mill Drills](https://user-images.githubusercontent.com/922265/218274828-ef00f111-5b17-45d7-bc9a-6eef9110105b.png)

Seuraavaksi avautuu jälleen **Geometry Object** näkymä jyrsintäasetuksia varten.
Oletuksista kannattaa muuttaa **Multi-Depth** päälle, 0.8 mm on sopiva kerrossyvyys, ja **Spindle speed** = **24000**.
Koska terä on niin ohut, pitää nopeuksia säätää alaspäin: **Feedrate X-Y** = **200 mm/min** ja **Feedrate Z** = **100 mm/min**.
Tavallisesti piirilevymateriaali on 1.6 mm paksua, mutta oletuksena oleva 2.4 mm syvyys on ihan sopiva jotta reiät menevät hyvin läpi.

![FlatCAM Drill Geometry](https://user-images.githubusercontent.com/922265/218274916-db4095f6-97c4-470b-bed8-ef9193e549d0.png)

Lopuksi jälleen valitaan **Generate CNCJob** ja avautuvasta näkymästä **Save CNC Code**.
Tämä tiedosto tallennetaan eri nimelle kuin aiempi.

## Ulkoreunan jyrsintäpolku

Viimeisenä tuplaklikataan **Edge Cuts**-tiedostoa, jossa ovat piirilevyn ulkoreunat, ja käyttöön valitaan **Cutout Tool**.
Ulkoreunan jyrsintään voi käyttää samaa 0.8 mm terää kuin reikiinkin.
Oletuksista vaihdetaan siis **Tool Dia** = **0.8 mm**.

Jos piirilevymateriaali on kiinnitetty kaksipuoleisella teipillä alustalevyyn (kuten alempana suositellaan), voi jyrsiä koko reunan ympäri eli antaa olla **Gaps** = **None**.
Jos taas piirilevy lähtisi muuten kokonaan irti, valitaan 4, jolloin reunoille jää pienet kiinnikkeet.

Lopuksi valitaan ylempi **Generate Geometry** painike, jonka kuvake kuvastaa sitä että kyseessä on vapaamuotoinen reuna.
Alempi jyrsii aina teräväkulmaisen neliön, mutta monesti piirilevyeditorissa tehdyt pyöristetyt kulmat ovat mukavammat.

![FlatCAM Cutout](https://user-images.githubusercontent.com/922265/218183559-2cc99b34-4bb8-4d57-a09c-577ecb17e5ee.png)

**Geometry Object** näkymässä asetetaan jyrsintäasetukset.
Oletuksista muutetaan **Feedrate X-Y** = **200 mm/min** ja **Feedrate Z** = **100 mm/min**.
Painetaan **Generate CNCJob** ja tallennetaan tulos uuteen tiedostoon.

![FlatCAM Cutout Geometry](https://user-images.githubusercontent.com/922265/218275026-6b4d285a-c9d7-488f-ae86-32a498519698.png)

## Piirilevymateriaalin kiinnitys

Piirilevyn alle tarvitaan tasainen hukkapala, esimerkiksi lastulevyn kappale sopii hyvin.
Piirilevyn saa hyvin kiinni alustaan joko ohuella kaksipuoleisella teipillä, tai sitten kiinnittämällä molempiin maalarinteippiä jotka sitten pikaliimataan yhteen.
Muitakin tapoja voi käyttää, jyrsintävoimat ovat hyvin pienet joten kiinnitykseltä ei vaadita paljoa.

![Piirilevyn kiinnitys alustaan](https://user-images.githubusercontent.com/922265/218275634-975df045-8fd5-469a-9e64-59598f50ba44.png)

Alustapala kannattaa sijoittaa symmetrisesti jyrsinpöydän keskelle.
Jyrsimessä pöytänä käytetyt alumiiniprofiilit eivät ole täydellisen tasaisia, joten näin saadaan alusta mahdollisimman suoraan.
Kiinnityspaloja ei kannata kiristää ylettömästi, koska sekin vääntää piirilevyä mutkalle.

![Alustan kiinnitys jyrsimeen](https://user-images.githubusercontent.com/922265/218275668-97eda2b5-aba3-402b-9cae-87b709a1fba4.png)

## Jyrsinterän kiinnitys

Ensimmäiseksi käytetään kaiverrusterää.
Sekä sen että ohuiden jyrsinterien kiinnityksessä kannattaa olla erityisen huolellinen puhtauden suhteen.
Pienikin roska terän, holkin ja karan välissä aiheuttaa sen, että terä ei pyöri suorassa eikä tee niin tarkkaa jälkeä.
Jos heitto on erityisen iso, se voi johtaa terän katkeamiseen.

Jos holkki on pölyisen näköinen, kannattaa se puhdistaa paineilmalla.
Karan kiinnityskartion sisäpinnan voi pyyhkäistä räsyllä, joskin se on yleensä aika hyvin suojassa pölyltä.
Kun terä on kiinnitetty paikalleen, sitä voi käsin pyörittää - silmällä ei pitäisi olla havaittavissa minkäänlaista vaappumista.
Laatikossa on myös mittakello jolla asian voi varmistaa tarkemmin, mutta se ei yleensä ole tarpeen.

## Nollakohdan asetus

Piirilevyeditorista riippuen nollakohta voi olla joko levyn nurkassa, tai jossain ihan hassussa paikassa.
FlatCAM:ssa näkee koordinaattiarvot.

X- ja Y-koordinaattien asettamista varten jyrsin ajetaan haluttuun kohtaan.
Nollausnapit löytyvät suoraan ohjaimesta.
Mikäli piirilevyn koordinaatit eivät ala nollasta, voi hyödyntää **Camera**-välilehden asetusnappia jossa koordinaatit voi syöttää numeroina.

Z-koordinaatin nollaukseen käytetään mittalevyä, sillä korkeuden täytyy olla tarkasti oikein.
Se kytketään **Probe**-porttiin ja asetetaan jyrsinterän alapuolelle.
Sitten painetaan **Probe Z with pad** ja pidetään vihreää **Run**-nappia pohjassa niin että jyrsin mittaa korkeuden.
Mittaus kannattaa tehdä piirilevyn alueen keskivaiheilta.

## Piirilevykuvioiden jyrsintä

Avataan aiemmin tallennettu piirilevykuvioiden G-koodi.
Varmista näkymästä että jyrsinterän paikka suhteessa jyrsintäkuvioihin on odotettu, eli että nollakohta on oikein.

Aseta sivupalkista **Air blast**-valinta **Auto**-asentoon.
Tällöin paineilma puhaltaa jyrsintäpölyt pois terän tieltä ja lopputulos on siistimpi.

Jyrsinnän voi aloittaa vihreästä **Run**-napista.
FlatCAM:n tiedostoissa on teränvaihtokäsky `M6`, joten LinuxCNC ilmoittaa heti alkuun **Insert tool 1** ja pysähtyy.
Tästä jatketaan painamalla **Run** uudelleen.

Mikäli jyrsintäsyvyys ei näytä täsmälleen oikealta, voi sitä hienosäätää ohjaimesta valitsemalla [Enable Offsets](https://github.com/HacklabJKL/sergei_cnc2/wiki/Ohjauskytkimet-ja--konsoli) valinnalla.

## Reikien ja ulkoreunojen jyrsintä

Kaiverruksen jälkeen vaihdetaan 0.8 mm leveä jyrsinterä, ja nollataan Z-korkeus uudelleen.
Tämän voi tehdä joko mittalevyllä tai silmämääräisesti, koska läpijyrsinnässä on hieman virhemarginaalia.

Ajetaan vuorollaan ensin reikien jyrsintätiedosto ja sitten ulkoreunojen tiedosto.

## Vinkkejä kaksipuoleisen levyn jyrsintään

Ylläolevalla tavalla voi jyrsiä kuviot yhdelle puolelle levyä.
Toinen puoli voi olla joko tyhjä tai siellä voi olla yhtenäinen kupari, käytetystä piirilevymateriaalista riippuen.

Kaksipuoleisen levyn jyrsintätiedostot tehdään muuten samoin, mutta toisen puolen kuviot sekä ulkoreuna tehdään peilikuvina verrattuna Gerber-tiedostoihin.

Jotta piirilevymateriaalin saa käännettyä täsmällisesti, siihen jyrsitään piirilevyn alueen ulkopuolelle hukkapalaan asti ulottuvat kohdistusreiät. Reikiin työnnetään pienet kohdistustapit ja näin toisen puolen kuviot osuvat täsmälleen kohdalleen.

Kaksipuoleisen piirilevyn jyrsinnästä on tarkemmin [FlatCAM:n omassa ohjeessa](http://flatcam.org/manual/doubleside.html).