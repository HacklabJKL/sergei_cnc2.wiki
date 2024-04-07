[Kiri:Moto](https://grid.space/kiri/) on nettiselaimessa toimiva CAM-ohjelma.
Se on helpoimmasta päästä avoimen lähdekoodin ohjelmia jyrsintäpolkujen luontiin, ja on myös ominaisuuksiltaan melko kattava.
Kiri:Moto sopii erityisen hyvin STL-muodossa olevien 3D-mallien jyrsintään.

Kiri:Moto toimii parhaiten Google Chromessa, Firefoxissa osa valikoista ajoittain tökkii.

Kiri:Moton [omat ohjeet ovat täällä](https://docs.grid.space/projects/kiri-moto).

# Profiilit Hacklabin jyrsimelle

Hacklabin jyrsimen ja perusterien tiedot saa ladattua tästä:

* [HacklabCNC.kmz](https://github.com/HacklabJKL/sergei_cnc2/raw/main/CAM_configs/KiriMoto/HacklabCNC.kmz)

Tiedosto ladataan Kiri:Motoon vasemman reunan **Files** -> **Import** kohdasta.

Kun profiili on ladattu oikein, pitäisi yläreunassa näkyä `Mode: CNC`, `Device: Hacklab CNC`, `Profile: Hacklab CNC`.

Kiri:Moto tallentaa muutetut asetukset selaimen muistiin.
Takaisin alkutilaan pääsee joko lataamalla profiilitiedoston uudelleen, tai oikean laidan **Profile** valikosta palauttamalla.

# Kiri:Moton käyttöliittymä

![image](https://github.com/HacklabJKL/sergei_cnc2/assets/922265/054a8de0-63a4-426b-815e-0481295c1671)

Käyttöliittymän keskellä näkyy ladatut tiedostot sekä niiden mahtuminen jyrsimen työalueelle.
Kappaleen tarkalla paikalla käyttöliittymässä ei ole väliä, koska jyrsinnän nollakohta suhteessa fyysiseen materiaaliin asetetaan joka tapauksessa LinuxCNC:n puolella.
Kappaleen asento kannattaa kuitenkin huomioida, sillä sitä ei pysty LinuxCNC:ssä enää pyörittämään.
Kiri:Moton käyttämä kappaleen nollakohta on korostettu punaisella (X-akseli) ja sinisellä (Y-akseli) viivalla.

Käyttöliittymän vasemmassa laidassa on toiminnot joilla siirrytään asetusten ja esikatselun välillä.
Tärkeimmät toiminnot ovat:

* **Files → Import**: Tiedostojen lataus. Tuetut muodot ovat **STL**, **OBJ**, **3MF** ja **SVG**.
* **Start → Preview**: Jyrsintäpolun esikatselu.
* **Start → Animate**: Jyrsintäpolun ja siitä syntyvän kappaleen simulointi.
* **Start → Export**: Jyrsintätiedoston (`.ngc`) lataus, näyttää myös arvion jyrsinnän kestosta.
* **View → Arrange**: Paluu asettelutilaan jossa voi vaihtaa asetuksia.

Käyttöliittymän alalaidassa on jyrsinnän vaiheet.
Hacklabin profiilissa oletuksena on neljä vaihetta, joita voi muuttaa tai poistaa tarpeen mukaan.
Kutakin vaihetta klikkaamalla aukeaa asetusvalikko, ja vaiheiden järjestystä voi muuttaa raahaamalla.
Uusia vaiheita lisätään +-napista.

* **rough**: Vaaka- ja pystysuorien pintojen jyrsintä, poistaa suurimman osan materiaalista.
* **contour (X)**: Kaarevien pintojen jyrsintä.
* **contour (Y)**: Kaarevat pinnat ristikkäisessä suunnassa.
* **outline**: Kappaleen ulkoreunan jyrsintä.

Käyttöliittymän oikeassa laidassa on asetuksia jotka koskevat kaikkia jyrsintävaiheita:

* **Tabs**: Lisää pienet kiinnityskorvakkeet jotka jyrsin jättää pitämään kappaleen kiinni materiaalissa.
* **Stock**: Materiaalin mitat. Oletuksena otetaan kappaleen mitoista, mutta etenkin paksuus on usein tarpeen asettaa. Jos `offset` valinta on päällä, mitat lisätään kappaleen mittoihin.
* **Limits**: Kappaleen sijainti korkeussuunnassa ja jyrsinnän maksimisyvyys.
* **Output**: Jyrsinnän aloitusta ja jyrsintäsuuntaa koskevia asetuksia.
* **Origin**: Nollakohdan paikka.
* **Expert**: Kappaleen reunojen alle "varjoon" jäävien alueiden käsittelytapa.
* **Profile**: Asetuskokonaisuuksien tallennus ja palautus.

# Esimerkkikappaleen jyrsintä

Profiilitiedostossa on esimerkkinä kiekko, jossa on suoria sekä kaarevia pintoja.

Valitaan **Start → Preview**, jolloin nähdään luotu jyrsintäpolku:

![image](https://github.com/HacklabJKL/sergei_cnc2/assets/922265/52232758-7dd6-4003-a069-38f2930b1738)

Alareunan säätimistä voi piilottaa yksittäisiä vaiheita tai selata jyrsintäpolkua aikajärjestyksessä.

Kokeillaan seuraavaksi **Start → Animate**, jolloin päästään simulointitilaan.
Alareunan ▷ napista käynnistyy animaatio, joka esittää jyrsinterän liikkeet ja vaikutukset materiaaliin.
Kun kelataan simulaatio loppuun, nähdään esikatselu siitä miltä lopputulos näyttäisi:

![image](https://github.com/HacklabJKL/sergei_cnc2/assets/922265/44402974-0229-43d0-ab9f-691df8175770)

Palaa lopuksi **View → Arrange** tilaan, niin käydään läpi yksityiskohtaisemmin mitä kukin vaihe tekee.

