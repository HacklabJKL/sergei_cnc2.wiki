[<img src="https://user-images.githubusercontent.com/922265/192011610-a8321d0f-ee23-43a1-875f-7c04d2f2d647.png" width="400" />](https://user-images.githubusercontent.com/922265/192011610-a8321d0f-ee23-43a1-875f-7c04d2f2d647.png)

## Ohjauskytkimet

**Ovikytkin:** Automaattiset liikkeet pysähtyvät kun ovi on auki ja karamoottori sammuu.

**Run:** Oven ollessa kiinni käynnistää/jatkaa G-koodin suoritusta. Oven ollessa auki Run-napin pitäminen pohjassa ohittaa ovikytkimen.

**Pause:** Pysäyttää G-koodin suorituksen, Run-napilla voi jatkaa.

**On/Off/Setup:** On-tila on normaali käyttötila. Off-asennossa moottoreilta on virrat pois. Setup-tilassa toiminta on sama kuin ovi olisi jatkuvasti auki, eli hitaat liikkeet ovat mahdollisia mutta jyrsinterää ei saa pyörimään.

**Hätäseis (oven alapuolella):** Pysäyttää kaikki moottorit ja katkaisee niiltä sähköt. Tietokone pysyy päällä, mutta G-koodin suoritus pysäytetään kokonaan eli tiedosto täytyy aloittaa alusta jatkamista varten.

## Ohjauskonsoli

**Manual move / jog:** Liukusäätimellä asetetaan manuaalisten liikkeiden nopeus. Painikkeilla voi liikkua jatkuvasti joko plus- tai miinussuuntaan kullakin akselilla. Rullasäätimillä voi liikkua pykälä kerrallaan.

**Set X/Y/Z = 0:** Nollaavat akselin koordinaatin jyrsinterän sen hetkiseen paikkaan. Napissa palaa valo kun ollaan nollakoordinaatin kohdalla.

**Probe Z = 0:** Käytetään 1.6 mm paksun anturilevyn kanssa (löytyy laatikosta). Kytke anturin johto probe-liittimeen koneen oikeassa kyljessä. Siirrä terä työkappaleen yläpuolelle n. sentin päähän. Aseta anturi työkappaleen päälle. Paina ohjauskonsolin Probe Z -nappia ja sen jälkeen pidä Run-painiketta pohjassa, niin kone liikkuu alaspäin kunnes terä osuu anturiin.

**Probe tool length:** Asettaa työkalun pituuden automaattisesti koneen kyljessä olevan anturin avulla. Kätevä jos työstössä tarvitaan useita eri teriä.

**Go to tool change position:** Siirtää jyrsinkaran ylös keskelle terän vaihtoa varten.

**Lift Z +100mm:** Lisää Z-akselin sijaintiin 100 mm. Tämä toimii myös ohjelman ollessa keskeytettynä eikä vaikuta muihin koordinaatistoasetuksiin. Sillä voi siis esim. testata jyrsintäpolkua ilmassa jyrsien, tai nostaa terän ylös jos jyrsinnän aikana ilmenee ongelmia.

**Extra offset:** Kun *Enable offsets* on päällä, voi kiertokytkimillä tehdä 0.01 mm pykälissä hienosäätöä akselien paikkaan. Tämä onnistuu myös jyrsinnän ollessa käynnissä, eli jos näkee että jyrsintä menee esim. hieman liian syvältä tai sivuun, pystyy sitä säätämään lennosta.

**Spindle override:** Säätää jyrsinkaran pyörimisnopeutta isommaksi tai pienemmäksi kuin mitä G-koodissa on määrätty.

**Feedrate override:** Säätää liikenopeuksia isommaksi tai pienemmäksi kuin mitä G-koodissa on määrätty.

