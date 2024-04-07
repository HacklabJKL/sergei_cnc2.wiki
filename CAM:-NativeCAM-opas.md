[NativeCAM](https://github.com/FernV/NativeCAM) on LinuxCNC:hen integroitu ohjelma työstöpolkujen luontiin.
NativeCAM on tarkoitettu yksinkertaisten perusmuotojen jyrsintään nopeasti, ilman että täytyy erikseen piirtää suunnitelmia.
Perusmuodot asetetaan kohdalleen kirjoittamalla niiden mitat ja sijainnit numeroina käyttöliittymään.

![NativeCAM käyttöliittymä](https://user-images.githubusercontent.com/922265/200109027-590fa643-e0c7-44cd-abe0-eff15467cb1f.png)

Käyttöliittymän vasemman laidan listaan tulevat näkyviin jyrsintään valitut muodot.
Lisäksi listassa on jo valmiiksi **Workpiece** ja **End Mill Change**.

# Workpiece-asetukset

![NativeCAM Workpiece-sivu](https://user-images.githubusercontent.com/922265/200109537-c1c368f3-b31e-4eb5-9465-92ca5b66125a.png)

Workpiece-sivulla voi asettaa jyrsittävän materiaalin mitat ja paksuuden.
Se ei ole välttämätöntä, mutta jos paksuuden asettaa valmiiksi, voi jyrsintäoperaatioissa valita suoraan *"Cut down to through"* leikatakseen koko materiaalin läpi.

Lisäksi materiaalin reunaviivat saa näkyviin **Preview**-välilehdellä painamalla LinuxCNC:n työkaluriviltä 
![Toggle skip lines with /](https://user-images.githubusercontent.com/922265/200109355-e4a91f2a-0ec0-4aca-8b7e-e7d12d9f5330.png).
Se voi auttaa tarkistamaan näyttääkö jyrsintäpolku siltä miltä haluat.
Tarkistusvaiheessa myös 
![LinuxCNC top view toolbar button](https://user-images.githubusercontent.com/922265/200109381-3fd245e4-1a96-41d7-ad72-e417b1c897fa.png) on avuksi, se näyttää näkymän suoraan ylhäältä.

# End Mill Change -asetukset
![NativeCAM End Mill Change -sivu](https://user-images.githubusercontent.com/922265/200109606-933ff18a-0b83-4375-b68c-5e6f24623d7b.png)

End Mill Change -sivulla asetetaan käytetyn jyrsinterän halkaisija sekä [jyrsintäasetukset](https://github.com/HacklabJKL/sergei_cnc2/wiki/Jyrsint%C3%A4asetuksia).

Halkaisija on helpointa asettaa **Dynamic diameter**-kohdassa.
Jyrsintäasetuksista on tarpeen asettaa syöttönopeus **Feed**, karan pyörimisnopeus **Spindle speed** sekä leikkuusyvyys **Step down**.

# Jyrsittävien muotojen lisääminen

Työkaluriviltä löytyvät perusmuodot, kuten suorakaide ![NativeCAM rectangle](https://user-images.githubusercontent.com/922265/200109864-d0a70434-0127-445f-896c-34e9302ba3ae.png) ja ympyrä ![NativeCAM circle](https://user-images.githubusercontent.com/922265/200109853-56ff1f18-7104-44b9-882c-45e0219d5fd6.png).

Jos listassa on valmiiksi esimerkiksi "Circle" esimerkkimuotona, sen voi ottaa pois 
![image](https://github.com/HacklabJKL/sergei_cnc2/assets/922265/0197eebe-c400-4bf6-9d9b-f5807afd3460)
painikkeella.

Painamalla ![NativeCAM add subroutine](https://user-images.githubusercontent.com/922265/200109880-1400e9b0-e0c1-4c39-bf1f-b15bfcbd91e7.png) aukeaa valikko, josta löytyy enemmän muotoja kuten ellipsi ja monikulmio.

![NativeCAM rectangle settings](https://user-images.githubusercontent.com/922265/200110048-6fa3b78e-79fb-477b-8df6-1a8ada943261.png)

Lisätyn muodon sijainti syötetään koordinaatteina.
Nollakohdan voi valita vapaasti, se on se kohta mihin itse jyrsinterä nollataan suhteessa materiaaliin.
Esimerkiksi pyöreää reikää jyrsittäessä tyypillinen valinta on reiän keskikohta, jolloin reiän koordinaattien voi antaa jäädä oletusarvoon X = 0 ja Y = 0.

Muodon ulkomitat asetetaan millimetreinä **Width** ja **Height** -kohdissa.

**Milling**-osiossa valitaan **Option** eli mitä muodolle tehdään:

* **Inside Normal** jyrsii muodon sisäpuolelta kierroksen, jolloin keskeltä irtoaa pienempi hukkapala ja materiaaliin jäävän reiän mitat ovat asetetut.
* **Pocket** jyrsii koko muodon sisäosan, jolloin materiaaliin tulee sen kokoinen upotus eikä hukkapalaa jää. Tämä sopii erityisesti jos tarkoitus ei ole jyrsiä läpi asti.
* **On the line** jyrsii täsmälleen reunaviivaa pitkin, eli terä leikkaa sekä muodon sisä- että ulkopuolelta. Tämä sopii erityisesti kaivertamiseen.
* **Outside** jyrsii muodon ulkopuolelta, jolloin materiaalista irtoaa halutun kokoinen pala.

Jyrsintäsyvyys asetetaan **Cut start** ja **Cut down to**-kohdissa.
Jos asetit aiemmin Workpiece-sivulla materiaalin paksuuden, käytetään tässä oletuksena niitä.
Klikkaamalla voi syöttää vapaasti millimetreinä halutun syvyyden.

# NativeCAM virheilmoituksia

* **Unknown m code used: M123** - Kytke työkaluriviltä kappaleen reunaviivojen esikatselu pois päältä painamalla 
![Toggle skip lines with /](https://user-images.githubusercontent.com/922265/200109466-ed36f523-7527-4338-abea-a57fa5c855ce.png)

* **Named parameter #&lt;_tool_usage&gt; not defined** - Varmista että jyrsittävät muodot tulevat vasta jyrsinterän valinnan (End Mill Change) jälkeen listalla.

* **Poraus tai thread milling ei toimi:** - Vaihda "Endmill Change" tilalle esim. "Drill Change" ja aseta poranterän tiedot.
