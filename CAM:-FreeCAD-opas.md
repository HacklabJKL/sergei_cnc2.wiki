Tässä ohjeessa neuvotaan työstöpolkujen eli G-koodin luonti ilmaisella [FreeCAD](https://www.freecadweb.org/)-suunnitteluohjelmalla.

Aiheesta on tekstitetty opasvideo (ei ääniraitaa):

[![Jyrsintäpolkujen luonti FreeCAD:lla](https://github.com/HacklabJKL/sergei_cnc2/assets/922265/ed1b93d4-6737-4fdd-9459-42990f1165c9)](https://youtu.be/3f0bIO0ujUs)

# FreeCAD:n käyttöliittymän perusteet

![FreeCAD:n käyttöliittymä](https://user-images.githubusercontent.com/922265/195068602-999f94dc-6b84-40b2-bd51-358e48d80e13.png)

FreeCAD:n toiminta perustuu eri työtiloihin (engl. Workbench), jotka valitaan työkalurivin pudotusvalikosta.
Valittu työtila määrää mitkä toiminnot ovat kulloinkin näkyvillä valikoissa ja työkaluriveillä.
Useimmin tarvitut työtilat ovat:

* [Path Workbench](https://wiki.freecadweb.org/Path_Workbench): Työstöpolkujen luonti
* [Part Workbench](https://wiki.freecadweb.org/Part_Module): Kappaleiden muokkaus ja yhdistely
* [Part Design Workbench](https://wiki.freecadweb.org/PartDesign_Workbench): Uusien kappaleiden suunnittelu
* [Mesh Workbench](https://wiki.freecadweb.org/Mesh_Workbench): Muista ohjelmista tuotujen polygonimuotoisten mallien (kuten STL-tiedostot) käsittely

Käyttöliittymän vasemmassa laidassa näkyy puurakenteena kaikki kappaleet ja muut objektit, joita tiedostossa on.
Kappaleita voi piilottaa näkyvistä valitsemalla ne ja painamalla välilyöntiä.

Oikean reunan 3D-näkymässä voi valita kappaleita tai niiden yksittäisiä osia, kuten pintoja, särmiä tai kulmapisteitä.
Näkymää voi käyttää myös mittojen tarkistamiseen, sillä alareunan tilarivillä näkyy koordinaatit joiden kohdalla hiiri on.
Esimerkiksi yllä kuvassa nähdään että kuution yläpinnan Z = 10 mm.

# Kappaleiden suunnittelu FreeCAD:lla

Kappaleita voi suunnitella FreeCAD:lla kahdella tavalla:

1. 2-ulotteisten mittakaavapiirrosten pohjalta **Part Design** -työtilassa. Tämä soveltuu erityisesti monimutkaisemmille kappaleille, joissa on tarkkoja mittoja. Oppaita: [FreeCAD Creating a Simple Part with PartDesign](https://wiki.freecadweb.org/Creating_a_simple_part_with_PartDesign) [FreeCAD Basic Part Design Tutorial](https://wiki.freecadweb.org/Basic_Part_Design_Tutorial), [K.Kotron opasvideo suomeksi](https://www.youtube.com/watch?v=vGX0dhbIshM)

2. 3-ulotteisia perusmuotoja yhdistelemällä **Part**-työtilassa. Tämä sopii kappaleille, joissa on vain vähän yksityiskohtia - esimerkkinä laatikko, jossa on reikiä. Oppaita: [FreeCAD Whiffle Ball Tutorial](https://wiki.freecadweb.org/Whiffle_Ball_tutorial), [Rick Hoeferin opasvideo englanniksi](https://www.youtube.com/watch?v=izAB2ax3Mis)

# 3D-mallien tuonti OpenSCAD:sta

FreeCAD osaa tuoda useimmat [OpenSCAD](https://openscad.org/)-mallit suoraan koodina, jolloin kaarevien pintojen muoto säilyy.

Mallit tuodaan **OpenSCAD**-työtilan toiminnolla *Add OpenSCAD element...*.
FreeCAD laskee OpenSCAD-koodin pohjalta muodon uusiksi perusmuodoista lähtien, samaan tapaan kuin **Part**-työtilassa kappaleita luotaessa.
Kappaletta voi siis muokata myös graafisesti tuonnin jälkeen.

# 3D-mallien tuonti muista ohjelmista

Yleisimmät tiedostomuodot 3D-malleille ovat STL ja STEP. Näistä STEP on suositeltavampi, koska se pystyy esittämään myös kaarevat pinnat alkuperäisessä muodossaan.

**STEP**-tiedoston avaus onnistuu **Part**-työtilassa valitsemalla valikosta *Part* → *Import CAD...*.
Kappale on heti sopivassa muodossa jyrsintäpolkujen luontia varten.

**STL**-tiedoston avaus tapahtuu **Mesh Design** -työtilassa valitsemalla valikosta *Meshes* → *Import Mesh...*.
Tuotu malli täytyy kuitenkin muuttaa polygonimallista solidiksi eli yhtenäiseksi kappaleeksi ennen kuin sitä voi käyttää **Path**-työtilassa.
Muunnos tapahtuu näin:

1. Vaihda **Part**-työtilaan.
2. Valitse polygonimalli ![](https://user-images.githubusercontent.com/922265/195073015-e1d3ba44-e076-455e-a3b6-4fbdc1084984.png) vasemman reunan listasta ja sitten valikosta *Part* → *Create shape from mesh...*.
3. Avautuvassa dialogissa valitse *Sew shape* ja aseta toleranssiksi esimerkiksi 0.1 millimetriä. Tämä määrää kuinka lähekkäiset pisteet yhdistetään samaksi pinnaksi.
3. Nyt listaan tulee kappaleeksi muunnettu kopio ![](https://user-images.githubusercontent.com/922265/195073211-22a27e8a-be11-4aa2-ab7e-64cf254c10a3.png). Valitse se.
4. Malli koostuu yhä erillisistä kolmioista, mikä vaikeuttaa sen käsittelyä. Valitse *Part* → *Create a copy* → *Refine shape*, mikä yhdistää samassa tasossa olevat kolmiot yhtenäisiksi pinnoiksi.
5. Lopuksi valitaan vielä äskeinen *Refine*-kopio, ja valitaan *Part* → *Convert to solid*.
6. Nyt tuloksena on viimein **Path**-työtilalle soveltuva kappale ![image](https://user-images.githubusercontent.com/922265/195075110-aed48ea9-6940-4766-9f83-5397b9ee32f6.png). Voit poistaa muut objektit listasta valitsemalla ne ja painamalla <kbd>Del</kbd>.

# Asetukset Path-työtilalle

Hacklabin CNC-työaseman tietokoneella FreeCAD:n asetukset ovat valmiiksi sopivat, mutta kotikoneella käytettäessä täytyy tehdä pari muutosta:

1. Valitse työkalurivin pudotusvalikosta *Path* -työtila.
2. Avaa valikosta *Edit* → *Preferences*.
3. Valitse vasemmalta *General*, yläreunasta *Units* ja sitten *Unit system: Metric small parts & CNC (mm, mm/min)*.
4. Valitse vasemmalta *Path* ja aseta *Post processor*-osiosta *Default Post Processor: LinuxCNC*
5. Valitse ylhäältä *Advanced*-välilehti, ja kytke päälle *Enable OCL dependent features*.

Lisäksi on hyödyllistä lisätä Hacklabin CNC:lle tehdyt oletusasetukset ja työkalukirjasto:

1. Lataa repository `git`:llä, tai [.zip-tiedostona](https://github.com/HacklabJKL/sergei_cnc2/archive/refs/heads/main.zip)
2. Valitse FreeCADin asetuksissa vasemmalta *Path* ja *General*-osiosta aseta *Path*:ksi lataamasi hakemisto *CAM_configs/FreeCAD*.
3. Aseta *Template*:ksi lataamasi *CAM_configs/FreeCAD/job_FreeCAD_template.json*

Osa Path-toiminnoista on toistaiseksi kokeellisia, ja ne täytyy kytkeä erikseen päälle.
Näistä olennaisin on *3D Surface*, jota tarvitaan kolmiulotteisesti kaarevien pintojen jyrsintään.
Experimental-ominaisuuksien päällekytkentään on ohje [FreeCAD:n wikissä](https://wiki.freecadweb.org/Path_experimental).

Lopuksi käynnistä FreeCAD uudelleen.

# Path Jobin luonti

Jyrsintäpolkujen luomista varten vaihda **Path**-työtilaan.

Aluksi luodaan *Path* → *Job* objekti, joka kokoaa yhteen tiedot jyrsittävästä kappaleesta ja tehdyistä jyrsintäpoluista.
Avautuvasta dialogista valitaan kappaleet, joita ollaan jyrsimässä.

Tämän jälkeen aukeaa *Job Edit* -näkymän *Setup*-sivu.
Tässä voi asettaa materiaalin mitat sekä asettaa jyrsinnässä käytettävän nollapisteen.
Valittu nollapiste näkyy kolmivärisenä nuoliosoittimena 3D-näkymässä.
Monesti kätevintä on laittaa nollapiste kappaleen ylä- tai alapintaan joko keskelle tai johonkin kulmista.
Nollapisteen muuttaminen tapahtuu valitsemalla jokin kohta kappaleesta ja painamalla esimerkiksi Z=0 painiketta.

![FreeCAD Path Job Edit](https://user-images.githubusercontent.com/922265/195641426-b67c909e-2eee-4498-bd36-91dfd716fd0d.png)

Muihin asetuksiin ei vielä tässä vaiheessa tarvitse puuttua, joten voit painaa yläreunasta *OK*.
Jos muutit kappaleen nollakohtaa, kannattaa piilottaa objektipuussa alkuperäinen kappale valitsemalla se ja painamalla välilyöntiä, ja tuoda *Job*:n alla oleva *Model* näkyviin.
FreeCAD ei nimittäin siirrä alkuperäistä kappaletta vaan luo siitä linkitetyn kopion.

# Jyrsinterien ja nopeuksien asettaminen

Valitsemalla *Path* → *Toolbit dock* aukeaa oikeaan laitaan terälista, josta voi tuplaklikata haluamansa jyrsinterät mukaan jobiin.
Vasemmanpuoleisesta listasta tuplaklikkaamalla pääsee asettamaan kyseiselle terälle käytettävät liike- ja pyörimisnopeudet.
Vinkkejä saa [Jyrsintäasetuksia](https://github.com/HacklabJKL/sergei_cnc2/wiki/Jyrsint%C3%A4asetuksia)-sivulta.

FreeCAD:ssa kuhunkin jyrsinterään liittyy *Tool Controller*, joka määrää nopeudet sekä *Toolbit*, joka määrää terän muodon.
Jos käytettyä terää ei ole valmiiksi listassa, voi sen tehdä muokkaamalla *Toolbit*-asetuksia.

# FreeCAD:n työstöpolut

Tässä tärkeimmät FreeCAD:n tukemista erilaisista työstöpoluista:

* **Profile**: Pystysuorien pintojen luonti jyrsimällä joko kappaleen sisä- tai ulkopintaa myöten.
* **Pocket**: Kuoppien luonti jyrsimällä valitun alueen sisältä haluttuun syvyyteen asti.
* **Adaptive**: Sisältää sekä pocket- että profile-tyyliset polut, mutta välttää koko terän leveyden käyttöä. Tästä on hyötyä erityisesti metalleja jyrsittäessä, koska se pienentää terän kuormitusta ja lastut pääsevät paremmin pois.
* **Helix**: Pyöreiden reikien luonti jyrsimällä spiraalimaisesti alaspäin.
* **3D Surface**: Syvyyssuunnassa kaareutuvien pintojen jyrsintä. Sopii myös tasaisille pinnoille.
* **3D Waterline**: Pystypintojen jyrsintä korkeuskäyrien perusteella.

# Luodun polun tallennus

Polku tallennetaan G-koodiksi "Post process" -valinnalla.