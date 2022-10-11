Tässä ohjeessa neuvotaan työstöpolkujen eli G-koodin luonti ilmaisella [FreeCAD](https://www.freecadweb.org/)-suunnitteluohjelmalla.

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

Oikean reunan 3D-näkymässä voi valita kappaleita tai niiden yksittäisiä osia, kuten pintoja, särmiä tai kulmapisteitä.
Näkymää voi käyttää myös mittojen tarkistamiseen, sillä alareunan tilarivillä näkyy koordinaatit joiden kohdalla hiiri on.
Esimerkiksi yllä kuvassa nähdään että kuution yläpinnan Z = 10 mm.

# Kappaleiden suunnittelu FreeCAD:lla

Kappaleita voi suunnitella FreeCAD:lla kahdella tavalla:

1. 2-ulotteisten mittakaavapiirrosten pohjalta **Part Design** -työtilassa. Tämä soveltuu erityisesti monimutkaisemmille kappaleille, joissa on tarkkoja mittoja. Oppaita: [FreeCAD Creating a Simple Part with PartDesign](https://wiki.freecadweb.org/Creating_a_simple_part_with_PartDesign) [FreeCAD Basic Part Design Tutorial](https://wiki.freecadweb.org/Basic_Part_Design_Tutorial], [K.Kotron opasvideo suomeksi](https://www.youtube.com/watch?v=vGX0dhbIshM)

2. 3-ulotteisia perusmuotoja yhdistelemällä **Part**-työtilassa. Tämä sopii kappaleille, joissa on vain vähän yksityiskohtia - esimerkkinä laatikko, jossa on reikiä. Oppaita: [FreeCAD Whiffle Ball Tutorial](https://wiki.freecadweb.org/Whiffle_Ball_tutorial), [Rick Hoeferin opasvideo englanniksi](https://www.youtube.com/watch?v=izAB2ax3Mis)

# 3D-mallien tuonti muista ohjelmista
