[NativeCAM](https://github.com/FernV/NativeCAM) on LinuxCNC:hen integroitu ohjelma työstöpolkujen luontiin.
NativeCAM on tarkoitettu yksinkertaisten perusmuotojen jyrsintään nopeasti, ilman että täytyy erikseen piirtää suunnitelmia.
Perusmuodot asetetaan kohdalleen kirjoittamalla niiden mitat ja sijainnit numeroina käyttöliittymään.

![NativeCAM käyttöliittymä](https://user-images.githubusercontent.com/922265/200109027-590fa643-e0c7-44cd-abe0-eff15467cb1f.png)

# Peruskäyttö

Käyttöliittymän vasemman laidan listaan tulevat näkyviin jyrsintään valitut muodot.
Lisäksi listassa on jo valmiiksi **Workpiece** ja **End Mill Change**.

## Workpiece-asetukset

![NativeCAM Workpiece-sivu](https://user-images.githubusercontent.com/922265/200109256-78e7abde-d4ca-46a0-9fa9-fe035aaff466.png)

Workpiece-sivulla voi asettaa jyrsittävän materiaalin mitat ja paksuuden.
Se ei ole välttämätöntä, mutta jos paksuuden asettaa valmiiksi, voi jyrsintäoperaatioissa valita suoraan *"Cut down to through"* leikatakseen koko materiaalin läpi.

Lisäksi materiaalin reunaviivat saa näkyviin **Preview**-välilehdellä painamalla LinuxCNC:n työkaluriviltä 
![Toggle skip lines with /](https://user-images.githubusercontent.com/922265/200109355-e4a91f2a-0ec0-4aca-8b7e-e7d12d9f5330.png).
Se voi auttaa tarkistamaan näyttääkö jyrsintäpolku siltä miltä haluat.
Tarkistusvaiheessa myös 
![LinuxCNC top view toolbar button](https://user-images.githubusercontent.com/922265/200109381-3fd245e4-1a96-41d7-ad72-e417b1c897fa.png) on avuksi, se näyttää näkymän suoraan ylhäältä.

# NativeCAM virheilmoituksia

* **Unknown m code used: M123** - Kytke työkaluriviltä kappaleen reunaviivojen esikatselu pois päältä painamalla 
![Toggle skip lines with /](https://user-images.githubusercontent.com/922265/200109466-ed36f523-7527-4338-abea-a57fa5c855ce.png)

* **Named parameter #&lt;_tool_usage&gt; not defined** - Varmista että jyrsittävät muodot tulevat vasta jyrsinterän valinnan (End Mill Change) jälkeen listalla.


