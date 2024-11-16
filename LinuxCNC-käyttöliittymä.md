
![image](https://github.com/user-attachments/assets/1875d2ce-8e52-4d30-96c2-e710b0aa3999)


## Työkalurivi

Työkalurivin painikkeet vasemmalta oikealle:

* ![image](https://user-images.githubusercontent.com/922265/192026678-1bda3884-57d1-49b1-9c96-83ef1c5a4a70.png) **Emergency stop:** Ohjelmallinen hätäseis. Nappi toimii myös indikaattorina jos fyysinen hätäseis-nappi pohjassa.
* ![image](https://user-images.githubusercontent.com/922265/192026761-09be9130-8382-46be-ad0b-844dd2b6f3d2.png) **Machine power:** Laitteen virrat, menee automaattisesti päälle kun virrat kytketään fyysisestä kytkimestä.
* ![image](https://user-images.githubusercontent.com/922265/192026791-2dcfacd7-a92f-4d57-9f92-c038140957e0.png) **Open G-Code file:** Valitsee avattavan jyrsintätiedoston.
* ![image](https://user-images.githubusercontent.com/922265/192026819-a61f0834-88b9-4b6d-853e-0b597711192a.png) **Reopen current file:** Lukee jyrsintätiedoston uusiksi, päivittää esikatselun jos koordinaatiston nollakohta on muuttunut.
* ![image](https://user-images.githubusercontent.com/922265/192026864-96b165a0-cc7e-4225-9164-62c5ff098616.png) **Begin executing current file:** Käynnistää jyrsinnän.
* ![image](https://user-images.githubusercontent.com/922265/192026899-96b808e7-6dd9-441a-8c96-b261eb08b084.png) **Execute next line:** Suorittaa jyrsintätiedostoa rivi kerrallaan, käytetään jos on tarpeen tutkia tarkasti mitä G-koodi tekee.
* ![image](https://user-images.githubusercontent.com/922265/192027659-a16bb010-cfbf-4303-94f6-485f529bb4b7.png) **Pause/resume:** Keskeyttää jyrsinnän niin että sitä voi jatkaa samasta kohdasta. Keskeytyksen aikana manuaaliohjaus ei toimi.
* ![image](https://user-images.githubusercontent.com/922265/192027693-c88c8179-b626-444e-af0b-575464753144.png) **Stop program execution:** Pysäyttää jyrsinnän kokonaan ja palaa manuaaliohjaustilaan.
* ![image](https://user-images.githubusercontent.com/922265/192027723-c9adfbe4-94d4-4ad4-87f3-5ed4829b966d.png) **Toggle skip lines:** Ohittaa **/**-viivalla alkavat rivit. Jotkin CAM-ohjelmat käyttävät näitä lisätietojen näyttämiseen tai kommentteina.
* ![image](https://user-images.githubusercontent.com/922265/192027756-1566faa2-98dd-4c03-8eb2-04eeb56985b6.png) **Toggle optional pause:** Pysäyttää **M1**-käskyjen kohdalla. Jotkin CAM-ohjelmat lisäävät pysäytyskohtia ohjelmaan esim. kappaleen kääntöä varten.
* ![image](https://user-images.githubusercontent.com/922265/192027784-1ad41118-04b5-418f-8a72-122287ca7d13.png) **Zoom in/out:** Suurentaa / pienentää 3D-esikatselua. Voi käyttää myös hiiren rullaa.
* ![image](https://user-images.githubusercontent.com/922265/192027816-926207c3-0f0d-4044-970e-ed4f4405e0ff.png) **Top view:** Näyttää jyrsintäalueen esikatselussa ylhäältä päin.
* ![image](https://user-images.githubusercontent.com/922265/192027845-473ae799-674a-4e61-aa10-c7b79662b6d8.png) **Rotated top view:** Sama kuin Top view, mutta 90° käännetty näkymä.
* ![image](https://user-images.githubusercontent.com/922265/192027872-ee638e66-fc79-4ec0-b1f4-f117f3c6336d.png) **Side view:** Näkymä vasemmalta päin.
* ![image](https://user-images.githubusercontent.com/922265/192027895-76e57e96-f156-43af-bb8f-3361a6fed223.png) **Front view:** Näkymä suoraan edestä päin.
* ![image](https://user-images.githubusercontent.com/922265/192027918-552c641d-cec2-4b6f-97eb-a5f7a54366b0.png) **Perspective view:** 3D-näkymä yläviistosta.
* ![image](https://user-images.githubusercontent.com/922265/192027939-a21703e8-8e06-4e84-bae4-86b6e948a09c.png) **Toggle drag/rotate mode:** Valitsee siirtääkö vai pyörittääkö hiirellä raahaus näkymää. Pyörityksen voi tehdä myös painamalla hiiren rullaa.
* ![image](https://user-images.githubusercontent.com/922265/192027959-2282dc6c-1f4f-40a8-9e41-47c07a33281a.png) **Clear live plot:** Pyyhkii 3D-näkymästä historiaviivat, eli sen mitä reittiä on tähän mennessä kuljettu.

## Manual control -välilehti

Käytön aluksi akselit pitää ajaa "Home all"-kytkimellä kotiutuskytkimiinsä.
Oven pitää olla suljettuna jotta kotiutuksen saa käyntiin.

Kun akselit on kotiutettu, tulee näkyviin manuaaliohjauksen kontrollit:

![image](https://user-images.githubusercontent.com/922265/192028351-f447a149-73aa-4109-a584-6bc44d24db2e.png)

Plus- ja miinusnapeilla voi ajaa akseleita joko jatkuvasti tai pykälittäin.
Käytännössä kätevämpää on käyttää fyysistä [ohjauskonsolia](Ohjauskytkimet-ja--konsoli).

**Touch off**-painikkeella voi asettaa akselin nollakohdan, tai muun halutun arvon.
Sen painaminen avaa dialogin:

![image](https://user-images.githubusercontent.com/922265/192028742-d1884732-16d5-4d61-b437-930e97d30465.png)

Ohjauskonsolissa on pikanapit akseleiden nollakohtien asettamiseen. **Touch off** on kätevä jos tarkoitus ei ole asettaa nollakoordinaatti, vaan jokin muu arvo. Esimerkiksi jos tietää kohdistusreiän sijainnin CAD-kuvassa, voi sen avulla asettaa LinuxCNC:n koordinaatiston.

![image](https://user-images.githubusercontent.com/922265/192029033-7f48e99d-84e8-4f23-aaed-2243ebf29bbd.png)

**Spindle**-säätimillä voi käynnistää jyrsinkaran pyörityksen joko myötä- tai vastapäivään. Vastapäivään pyöritys on joskus tehokas muovilastujen irrottaja. Oven täytyy olla suljettuna, jotta jyrsinkara käynnistyisi.

## Sivupalkki

![image](https://github.com/user-attachments/assets/0e23ce28-243f-49e8-84cf-325bc08cb2ed)

* **Clear notifications:** Sulkee oikeaan alakulmaan ilmestyvät LinuxCNC:n virheilmoitukset ja varoitukset.
* **Home all axis:** Käynnistää akselien kotiutuksen, indikaattori on vihreä kun kotiutus on tehty.

Tilaindikaattorit:
* **Spindle target / at speed:** Karamoottorin tavoitenopeus, ja indikaattori onko se saavutettu.
* **Spindle load:** Karamoottorin kuormitus. Syöttönopeutta rajataan automaattisesti jos kuormitus nousee yli 50%.
* **+48V supply status:** Ovatko liikemoottorien virrat päällä.
* **Mode & door switch status:** Onko ovikytkin painettuna.
* **Emergency stop off:** Onko hätäseis pois päältä.
* **Motor full power mode:** Liikemoottorien teho on rajoitettu oven ollessa auki.
* **Motor status:** Moottoriohjaimien virhe/ylikuormitussignaali.

Koordinaatistot:
* **G54/G55/G56/G57:** Valitsee käytettävän koordinaatiston. G54 on oletus, muita voi käyttää jos tarvitsee useampia nollakohtia tai jyrsii vuoronperään useampaa kappaletta.
* **Clear global offsets (G92):** Tyhjentää G92-koordinaatiston asetukset. Näitä ei yleensä tarvita ja oletuksena ne ovat nollassa.
* **Clear work offsets (G5x):** Tyhjentää valitun G5x-koordinaatiston asetukset. Tämän jälkeen nollakohta on jyrsintäpöydän keskellä.
* **Zero X/Y/Z:** Asettaa valitun koordinaatiston nollakohdan kullakin akselilla siihen, missä jyrsinterä nyt on.
* **Koordinaatistolukemat:** Näyttää koneen absoluuttisissa koordinaateissa, mihin suhteellinen nollakohta on asetettu. Extra-rivillä näkyy ohjauskonsolista tehdyt hienosäädöt.

Ilmasuihku ja leikkuuneste:
* **Off:** ei ilmasuihkua, **Auto:** ilmasuihku terän jyrsiessä, **Pulse**: pulssitettu ilmasuihku, **On:** ilmasuihku myös paikallaan ollessa.
* **Fluid:** leikkuunesteen syöttö, hyödyllinen erityisesti metalleja jyrsittäessä. Yleensä n. 10% riittää, mutta aluksi voi laittaa 100% että nestettä alkaa tulla putkesta. Leikkuunestepumppu käynnistyy vain jos ilmasuihku on päällä.

Työkalun pituus:
* **Autoset tool length:** Mittaa työkalun pituuden pöydän etureunan mittalevyllä. Hyödyllinen jos työkaluja vaihdellaan, niin Z-nollakohtaa ei tarvitse asettaa uudelleen.
* **Clear tool length:** Palaa alkutilaan (työkalun pituus 0 mm)
* **Set Z=0 with probe pad:** Alalaatikosta löytyvän mittalevyn kanssa voi asettaa jyrsittävän kappaleen yläpinnaksi Z=0.

Kuvaajat:
* **Velocity graph:** Jyrsinterän liikenopeus
* **Path follow error:** Ohjauksen tarkkuus, ts. kuinka tarkasti jyrsin pystyy seuraamaan polkua. Nopeissa kiihtyvyyksissä voi tulla hieman virhettä. Yleensä alle 0.05 mm. Tarvittaessa voi säätää G64-asetusta.

## Kameranäkymä

![Screenshot_2024-11-16_17-29-22](https://github.com/user-attachments/assets/26e35ac6-3352-4477-98d0-666f6c921424)

Kohdistuskamera on jyrsinkaran vieressä, oikeassa etukulmassa.
Sen sijainti suhteessa jyrsinkaraan on kalibroitu ja sitä voi käyttää koordinaattien asettamiseen n. 0.1 millimetrin tarkkuudella.

**Camera**-välilehdellä näkyvät koordinaatit vastaavat kuvassa olevaa ruksia. Se on kalibroitu siten, että ruksi pysyy fyysisesti samassa kohdassa vaikka Z-akseli olisi eri korkeuksilla. Paras tarkkuus saadaan kun kamera on lähempänä kohdetta, mutta varo ettei jyrsinterä osu kappaleeseen.

Rullaamalla hiirellä kuvan päällä voi säätää punaisen kohdistusympyrän kokoa. Sillä voi paikoittaa pienten reikien keskikohdan.

Oikeassa reunassa on työkalut koordinaattien nollaukseen:

* **= 0** asettaa valitun koordinaatin nollaksi.
* **= ½** asettaa valitun koordinaatin puoleen nykyisestä arvosta.
* Numeroruutu ja **Set** asettaa koordinaatin vapaavalintaiseen arvoon.

Käyttöesimerkkejä:

* Kohdistaminen kappaleen kulmaan: Liikuta ohjaimella kunnes ruksi on kappaleen nurkassa, paina sitten **= 0** painikkeita.
* Kohdistaminen kappaleen keskelle: Aja ensin yhteen reunaan, paina **=0**. Aja sitten vastakkaiseen reunaan ja paina **= ½**. Nollakohta on nyt näiden puolivälissä.
* Kappaleen suoruuden tarkistus: Aja ruksi kappaleen reunan kohdalle. Sitten liiku joko X- tai Y-suunnassa ja katso pysyykö ruksi reunan kohdalla. Näin voit tarkistaa että kappale on koordinaattiakselien suhteen suorassa.