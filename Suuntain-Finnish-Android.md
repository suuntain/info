# Suuntain 0.10 (Android) – Käyttöohje

## Yleistä

Suuntain on Android-puhelimen sovellus, joka auttaa liikkumaan luonnossa ja löytämään paikkoja helposti. Sovellus puhuu etäisyyden ja suunnan valittuun paikkaan tai reitin pisteeseen.

Puhelin voi olla taskussa, joten kädet jäävät vapaiksi valkoista keppiä, opaskoiraa tai vaikkapa kävelysauvoja varten. Näyttöä ei tarvitse katsoa.

Sovellus on suunniteltu erityisesti sokeille ja näkövammaisille, mutta siitä on hyötyä kaikille luonnossa liikkujille.

Android-versio on testivaiheessa. 

**Huom! Käyttäjä vastaa aina omasta turvallisuudestaan. Sovellus on apuväline.**

---

## Pikaohje

1. Käynnistä Suuntain-sovellus.
2. Sovellus tallentaa käynnistyessään nykyisen sijainnin automaattisesti, jos lähellä ei ole jo tallennettua paikkaa. Ensimmäisellä käyttökerralla paikan nimi on "Aloituspaikka".
3. Valitse haluamasi paikka Koti-välilehdeltä paikan rivin kytkimellä.
4. Sovellus kertoo etäisyyden ja suunnan valittuun paikkaan.
5. Kun olet perillä, sovellus ilmoittaa siitä äänellä.

---

## Sovelluksen päävalikot

### Koti

- Näet listan paikoista tai reiteistä. Yläreunan "Paikat" / "Reitit" -valinta vaihtaa listaa. Kun olet antanut jollekin paikalle tai reitille tunnisteen, valinnassa on myös "#" (katso kohta "Tunnisteet").
- Valitse paikka tai reitti, johon haluat suunnistaa, rivin kytkimellä.
- Sovellus puhuu etäisyyden ja suunnan valittuun kohteeseen. Kuvassa näkyy suuntanuoli ja etäisyys.
- Reittiä kulkiessa näet, monennessako reittipisteessä olet ("Reittipiste 2 / 8"). "Edellinen" ja "Seuraava" -napeilla voit siirtyä reittipisteestä toiseen.
- "Koti: Reitit" -otsikkorivillä on "Käänteinen reitti" -kytkin, jolla kuljet reitit toiseen suuntaan.
- Reittilistassa on "Paluu omia jälkiä pitkin" -painike (katso kohta "Paluu omia jälkiä pitkin").
- Jos "Näytä auton sijainti" on päällä, Auto on paikkalistan ensimmäisenä (katso kohta "Paikat").
- Kun jokin on valittuna, listan otsikko (esim. "Koti: Paikat") on TalkBackilla painike: kaksoisnapautus lopettaa opastuksen ja poistaa kaikki valinnat.
- Jos olet luonut alueita, valitsimessa on myös "Alueet" (katso kohta "Alueet").
- "+"-nappi tallentaa nykyisen sijainnin uudeksi paikaksi. Jos GPS ei vielä ole valmis, sovellus pyytää odottamaan hetken.
- Otsikon oikeassa reunassa on jakopainike ("Lähetä sijaintini"). Se lähettää nykyisen sijaintisi viestinä: koordinaatit, karttalinkin sekä sijainnin tarkkuuden ja kellonajan. 

### Paikat

- Lista sinun tallentamista paikoista.
- Hakukentällä ("Nimi tai #tunniste") voit suodattaa listaa nimellä tai tunnisteella. Valitut paikat näkyvät aina. Sama haku on Reitit-välilehdellä.
- "Liitä" tallentaa kopioidun tekstin sijainnin paikaksi ja valitsee sen (katso kohta "Vastaanotettu sijainti").
- Kynä-napilla voit nimetä paikan uudelleen, muuttaa sen koordinaatteja (Leveysaste, Pituusaste) ja lisätä muistiinpanoja. Samasta näkymästä voit jakaa paikan ("Jaa sijainti").
- "Muistiinpanot" (enintään 500 merkkiä): jos "Puhu muistiinpanot" on päällä, Suuntain lukee muistiinpanot, kun valitset paikan.
- "Hälytys": kun tulet alle 50 metrin päähän paikasta, kuulet äänimerkin ja "Hälytys: paikan nimi".
- Paikan tiedoista voit tehdä ympyräalueen paikan ympärille ("Luo alue tämän paikan ympärille", katso kohta "Alueet").
- Paikan tarkkuus näkyy listassa, esim. "±15 m". 
- Roskakori-napilla voit poistaa paikan. Valittuna olevaa paikkaa ei voi poistaa.
- Paikan rivin napauttaminen näyttää paikan kartalla.
- Uuden paikan nimi täytetään automaattisesti muotoon "Kaupunki, Katu numero" (esim. "Oulu, Kirkkokatu 1"). Jos osoitetta ei löydy (esim. ei verkkoyhteyttä), nimeksi tulee päivä ja kellonaika (esim. "12. marrask. klo 14.30"). Automaattisesti tallennettujen paikkojen nimen perään lisätään sama aika (esim. "Oulu, Kirkkokatu 1, 12. marrask. klo 14.30").
- Voit määritellä paikan nimelle lempinimen kauttaviivan avulla, esimerkiksi "Pysäköintipaikka / parkki".
- Auto on erikoispaikka, joka on aina Koti- ja Paikat-listan kärjessä. Sen Päivitä-nappi tallentaa nykyisen GPS-sijainnin auton sijainniksi ja osoitteen muistiinpanoihin, ja kuulet "Auton sijainti päivitetty". 
- "Näytä automaattiset paikat" (Asetukset → Paikat ja reitit) näyttää myös automaattisesti tallennetut paikat. Kun valitset automaattisesti tallennetun paikan, siitä tulee tavallinen paikka.
- Yläkulman valikosta voit viedä kaikki paikat GPX- tai KML-tiedostona ("Vie GPX-tiedostona", "Vie KML-tiedostona") tai poistaa kaikki paikat ("Tyhjennä kaikki").

### Reitit

- Lista sinun luomista reiteistä.
- Valitse reitti rivin kytkimellä.
- "Käänteinen reitti" -kytkin: voit kulkea reitin molempiin suuntiin.
- Reitin valikosta voit muuttaa reitin nimeä ja tunnisteita ("Muokkaa"), muokata reittipisteitä kartalla ("Muokkaa karttanäkymässä"), jakaa reitin ("Jaa reitti") tai poistaa sen.
- Yläkulman napeilla voit luoda reitin tallennetuista paikoista ("Lisää reitti"), yhdistää reittejä ("Yhdistä reittejä"), nauhoittaa uuden reitin ("Nauhoita reitti"), tuoda reitin GPX-tiedostosta ("Tuo GPX") tai skannata QR-koodin, joka linkittää GPX-tiedostoon ("Skannaa GPX QR-koodi").
- "Paluu omia jälkiä pitkin" -painike luo kulkemastasi jäljestä reitin takaisin lähtöpaikkaan (katso kohta "Paluu omia jälkiä pitkin").
- "Ehdotetut reitit" -painike näyttää usein kävelemäsi reitit, kun "Opi reitit" on päällä (katso kohta "Ehdotetut reitit").
- Nauhoitetun reitin pisteet nimetään muotoon "reitin nimi - numero" (esim. "Luontopolku - 1"). Kun muutat reitin nimeä, pisteiden nimet muuttuvat mukana. Itse nimeämäsi pisteet säilyttävät nimensä.
- GPX-tiedostosta tuodun reitin ensimmäinen piste on "Aloituspaikka", viimeinen saa reitin nimen ja välissä olevat pisteet nimetään "Reittipiste 1", "Reittipiste 2" ja niin edelleen.
- Reittipisteellä voi olla tyyppi. Saapuessa kuulet tyypin mukaan esimerkiksi "Risteys: …", "Tarkistuspiste: …" tai "Maamerkki: …", ja viimeisessä pisteessä "Reitti päättyy".
- Jos reitin ensimmäinen ja viimeinen piste ovat alle 15 metrin päässä toisistaan, reitti on lenkki.

### Kartta

- Näet sijaintisi ("Minun sijainti"), tallennetut paikat ja valitun reitin kartalla.
- Kartalla näkyy katkoviivalla viimeksi kulkemasi matka, häntä (oletuksena 10 minuuttia). Häntä piirretään jäljestä, joten se näkyy vain, kun "Tallenna jälki" on päällä. Hännän pituuden voit muuttaa kohdassa Asetukset → Kartta.
- Valitun paikan ympärillä (vihreä) ja reitin nykyisen reittipisteen ympärillä (sininen) näkyy saapumisalue: ympyrä, jonka sisällä saapuminen ilmoitetaan. Sen koko riippuu sijainnin tarkkuudesta. Harmaa katkoviiva tarkoittaa, että sijainti on liian epätarkka saapumisen ilmoittamiseen.
- Lisää uusi paikka painamalla karttaa pitkään.
- Kartan tasopainike vaihtaa karttatasoa: maastokartta, OpenStreetMap tai ilmakuva (Maanmittauslaitoksen ortokuva, vain Suomessa).
- Maastokartaksi voit valita kohdassa Asetukset → Kartta Kansalliset kartat, OpenTopoMap-kartan tai Thunderforest Outdoors -kartan (jos se on sovelluksessa käytettävissä). Kansalliset kartat näyttää Suomessa Maanmittauslaitoksen maastokartan, Norjassa Norjan maanmittauslaitoksen (Kartverket) kartan ja muualla OpenTopoMap-kartan.
- Maanmittauslaitoksen maastokartan päällä voit näyttää kiinteistörajat (punaiset viivat) ja kiinteistötunnukset, kun karttaa on lähennetty.
- Kartan kulmassa näkyy kartan lähteen tekijätieto.
- "Lataa näkyvä alue" -nappi lataa näkyvän kartta-alueen puhelimeen, jolloin kartta toimii myös ilman verkkoyhteyttä. Thunderforest-karttaa ei voi ladata etukäteen; sen katsotut alueet tallentuvat puhelimeen.
- Jos verkkoyhteyttä ei ole, Kartta-välilehdellä näkyy ilmoitus "Ei internet-yhteyttä. Onko lentokonetila päällä? Vain aiemmin katsotut kartta-alueet näkyvät." Jos yhteys on päällä mutta karttaruudut eivät lataudu (esim. kirjautumista vaativa Wi-Fi tai karttapalvelin ei vastaa), ilmoitus on "Karttaa ei voi ladata. Tarkista internet-yhteys." Ilmoituksen voi sulkea.
- Yläreunan hakukentässä ("Etsi sijainteja ja paikkoja") voit hakea sekä omia tallennettuja paikkoja että oikean maailman kohteita (Maanmittauslaitoksen paikannimet ja osoitteet).
- Haku löytää myös kiinteistötunnuksen (esim. 564-1-35-6): tuloksena ovat kiinteistön palstat.
- Haku #tunnisteella näyttää kartalla vain tunnisteen paikat ja listaa tunnisteen paikat ja reitit. "Näytä kartalla" sovittaa kartan niihin.
- Hakutuloksen napauttaminen keskittää kartan kyseiseen paikkaan ja näyttää siinä oranssin nastan. Hakutuloksena löytyneen kohteen voit tallentaa paikkalistalle.
- Tallennetun paikan napauttaminen kartalla tai hakutuloksissa käynnistää navigoinnin: vihreä nasta tarkoittaa valittua paikkaa, punainen ei-valittua. Sama nasta vapauttaa valinnan, kun sitä napauttaa uudelleen.

### Asetukset

Asetusten pääsivulla on rivi jokaiselle asetusryhmälle. Rivi avaa sivun, jolla ryhmän asetukset ovat.

- **Opastus**: suuntatapa ("Suuntaopastus": 12h kello, 24h kello tai 8 suuntaa), "Lisäksi 8 suuntaa" (karkea suuntasana kellonsuunnan lisäksi), äänen voimakkuus, sovelluksen kieli ("Kieli": järjestelmän oletus, suomi tai englanti), puheääni ("Puheääni": oletus tai jokin puhelimeen asennetuista äänistä, jotka toimivat ilman verkkoa; valittu ääni kuuluu heti esimerkkilauseena), puheen nopeus ("Puheen nopeus" 0,25–0,75, oletus 0,50) ja äänenkorkeus ("Äänenkorkeus" 0,5–2,0, oletus 1,0).
- **Puheilmoitukset**: paikan ja reitin puheprofiilit sekä "Muokkaa profiileja" (katso kohta "Puheprofiilit"), Pysähtyminen: "Puhu suunta pysähtyessä" ja "Sano ”Pysähtynyt” ja ”Liikkeellä”" (katso kohta "Puhe pysähtyessä").
- **Suunta ja GPS**:
  - "Käytä kompassia kun hitaampi kuin": jos liikut tätä hitaammin, Suuntain käyttää puhelimen kompassia, jos kuljet nopeammin, Suuntain käyttää GPS:n kulkusuuntaa. Vaihtoehdot ovat Pois, 0,75, 1, 1,5 ja 2 km/h; oletus on 0,75 km/h.
  - "Määritä suunta liikeantureilla" (oletuksena päällä) parantaa suuntatietoa, kun pidät puhelinta taskussa ja kuuntelet puheohjeita kaiuttimesta tai kuulokkeista. Se myös nopeuttaa puhetta pysähtyessä (katso kohta "Puhe pysähtyessä"). Jos puhelimessa ei ole gyroskooppia, asetus ei ole käytettävissä ja suunta tulee kompassista.
  - Jälki: "Tallenna jälki" (oletuksena päällä) ja "Tyhjennä jälki" (katso kohta "Paluu omia jälkiä pitkin").
  - Ehdotetut reitit: "Opi reitit" (oletuksena pois) ja "Unohda opitut kävelyt" (katso kohta "Ehdotetut reitit").
  - "Liikkeentunnistuksen aika": kuinka kauan puhelin saa olla paikallaan, ennen kuin GPS pysähtyy (oletus 15 min).
- **Kartta**: karttatasot, "Maastokartan lähde", "Käännä maastokartan värit", "Kiinteistörajat" ja "Kiinteistötunnukset" (vain Kansallisilla kartoilla) sekä hännän pituus ja päivitysväli.
- **Paikat ja reitit**: "Näytä automaattiset paikat", "Näytä auton sijainti", "Lempinimi" (katso kohta "Vastaanotettu sijainti") ja reitin nauhoituksen yksinkertaistus ("Reitin yksinkertaistaminen" 1–10 m, oletus 6 m: raja-arvo, jolla nauhoitetun reitin talletus alkaa).
- **Sovellus**: "Yksinkertainen kotinäkymä" (katso kohta "Yksinkertainen kotinäkymä").
- **Varmuuskopiointi** (pääsivulla): "Luo varmuuskopio" ja "Palauta varmuuskopiosta" (katso kohta "Varmuuskopiot").
- **Tietoja**: "Käyttöohje" (avaa tämän ohjeen) ja sovelluksen versio.

---

## Tärkeimmät toiminnot

- **Lisää paikka:** Tallenna nykyinen sijainti paikkalistalle.
- **Valitse paikka/reitti:** Sovellus kertoo etäisyyden ja suunnan valittuun kohteeseen.
- **Käänteinen reitti:** Kulje reitti myös toiseen suuntaan.
- **Muistiinpanot ja hälytys:** Lisää paikkoihin muistiinpanoja ja ota käyttöön hälytys.
- **Auton sijainti:** Päivitä-napilla tallentuva, aina ajantasainen auton pysäköintipaikka.
- **Reitin nauhoitus:** Nauhoita reitti kävellessäsi ja lisää siihen omia reittipisteitä.
- **GPX-tuonti:** Tuo reitti GPX-tiedostosta tai toisesta sovelluksesta.
- **Reitin muokkaus:** Siirrä, lisää, poista ja nimeä reittipisteitä kartalla ja anna niille tyyppi.
- **Paluu omia jälkiä pitkin:** Palaa samaa reittiä kuin tulit, vaikka et aloittanut nauhoitusta.
- **Ehdotetut reitit:** Suuntain ehdottaa usein kävelemiäsi reittejä talletettaviksi.
- **Alueet:** Kuulet, kun poistut alueelta tai saavut sille.
- **Lähetä sijaintini:** Lähetä sijaintisi viestinä yhdellä painalluksella. Vastaanotetun sijainnin voit liittää paikaksi.
- **Puhe pysähtyessä:** Kun pysähdyt tai käännyt paikallasi, kuulet suunnan heti.
- **Jakaminen:** Jaa paikka tai reitti muille Suuntaimen käyttäjille (myös iPhonen Suuntaimeen).
- **Maastokartta ilman verkkoa:** Lataa kartta-alue puhelimeen etukäteen.
- **Varmuuskopiointi:** Tallenna ja palauta paikat, reitit ja asetukset JSON-tiedostona. Suuntain tekee varmuuskopion myös automaattisesti kerran päivässä.

## Puheprofiilit
Suuntain puhuu etäisyyden ja suunnan paikkaan tai reittipisteeseen puheprofiilin mukaan. Voit valita puheprofiilin kohdassa Asetukset → Puheilmoitukset → Puheprofiilit. Paikka ja reitti voivat käyttää eri profiilia ("Paikan profiili", "Reitin profiili"). Voit myös muokata olemassa olevia profiileja tai luoda uusia ("Muokkaa profiileja").

Puheprofiileja on etäisyyteen ja aikaan perustuvia.

Esimerkiksi **Oletus**-niminen profiili perustuu etäisyyteen eli Suuntain puhuu useammin, kun olet lähempänä paikkaa.

- Kun olet **hyvin lähellä** eli alle 30 metrin päässä, puhe toistuu 3 sekunnin välein.
- Kun olet **lähellä** eli alle 100 metrin päässä, puhe toistuu 10 sekunnin välein.
- Kun olet **keski**vaiheessa eli alle 500 metrin päässä, puhe toistuu 30 sekunnin välein.
- Kun olet **kaukana** eli yli 500 metrin päässä, puhe toistuu 60 sekunnin välein.

Valmiina on myös **Kävely** ja **Pyöräily** -profiilit, joissa etäisyydet on sovitettu kulkutavan mukaan.

Toinen esimerkki on **Aika 30s** -niminen profiili. Se perustuu aikaan eli Suuntain puhuu koko ajan, tässä tapauksessa 30 sekunnin välein.

Etäisyyspohjaisissa profiileissa voit muuttaa metrimääriä ja puheen ajoitusta. Esimerkiksi voit muuttaa **hyvin lähellä** metrimääräksi 15 metriä ja asettaa puheen ajoitukseksi 3 sekuntia.

### Puhe pysähtyessä

- Kun pysähdyt, Suuntain puhuu suunnan ja etäisyyden heti. Jos "Määritä suunta liikeantureilla" on päällä, Suuntain tunnistaa pysähtymisen askelten loppumisesta, noin kaksi sekuntia nopeammin kuin GPS:stä.
- Kun käännyt seisoessasi vähintään 30 astetta ja pysyt hetken samassa suunnassa, kuulet uudestaan suunnan ja etäisyyden.
- Seistessäsi pysähtymisen jälkeen tavalliset puheilmoitukset odottavat. Kun lähdet taas liikkeelle, niiden väli alkaa alusta.
- Suuntain oppii suunnan liikeantureilla, kun olet kävellyt noin 2 sekuntia.

Asetukset ovat kohdassa Asetukset → Puheilmoitukset → Pysähtyminen:

- "Puhu suunta pysähtyessä" (oletuksena päällä). Se ei toimi, jos "Käytä kompassia kun hitaampi kuin" on Pois.
- "Sano ”Pysähtynyt” ja ”Liikkeellä”" (oletuksena pois): kuulet "Pysähtynyt" ennen pysähtymisen jälkeistä suuntaa (esim. "Pysähtynyt. Koti 200 metriä: kello 3") ja "Liikkeellä", kun lähdet taas kävelemään.

## Reittien luominen

Luo reitti talletettujen paikkojen pohjalta:

1. Siirry Reitit-välilehdelle.
2. Aloita reitti "Lisää reitti" (+) -napilla.
3. Valitse reittipisteet listalta napauttamalla paikkoja siinä järjestyksessä, jossa haluat kulkea. Saman paikan voi lisätä useammin kuin kerran (esim. lenkin alku ja loppu).
4. "Valittu reitti" -listassa voit siirtää reittipistettä ylös tai alas tai poistaa sen. "Peru" poistaa viimeksi lisätyn, "Poista kaikki" kaikki.
5. Anna reitille nimi.
6. "Valmis" tallettaa uuden reitin.

Reittipisteet saavat paikan nimen, tarkkuuden ja muistiinpanot. Jos lisäät automaattisesti tallennetun paikan, siitä tulee tavallinen paikka.

Nauhoita uusi reitti kävellessä:

1. Siirry Reitit-välilehdelle.
2. Valitse "Nauhoita reitti". Näytön alareunaan tulee "Nauhoitus käynnissä".
3. Kun lähdet kävelemään, Suuntain nauhoittaa reitin automaattisesti.
4. Valitse "Lisää reittipiste", kun haluat lisätä nykyisen paikan reitin pakolliseksi pisteeksi.
5. Valitse "Lopeta nauhoitus".
6. "Talleta reitti" karttanäkymässä näet Suuntaimen ehdottamat reittipisteet.
7. Muuta "Raja-arvo"-asetusta, jos haluat muuttaa reittipisteiden määrää. Se alkaa asetuksen "Reitin yksinkertaistaminen" arvosta (Asetukset → Paikat ja reitit).
8. Anna reitille nimi.
9. Valitse "Talleta".

"Peru nauhoitus" lopettaa nauhoituksen tallentamatta reittiä.

Tuo reitti GPX-tiedostosta:

1. Siirry Reitit-välilehdelle.
2. Valitse "Tuo GPX" ja valitse GPX-tiedosto laitteeltasi.
3. Jos GPX-tiedostossa on vain yksi reitti, se on valmiiksi valittuna esikatselussa. Jos tiedostossa on useampia, valitse haluamasi reitit napauttamalla niitä kartalla; napautusjärjestys määrää reittien järjestyksen.
4. Muuta tarvittaessa "Yksinkertaistuksen raja-arvo" -asetusta, jos haluat muuttaa reittipisteiden määrää.
5. Anna reitille nimi.
6. Valitse "Talleta".

Voit myös avata `.gpx`-tiedoston suoraan toisesta sovelluksesta (esim. Tiedostot, Gmail) Androidin "Jaa"- tai "Avaa sovelluksella" -valikosta valitsemalla Suuntaimen, tai valita Reitit-välilehdeltä "Skannaa GPX QR-koodi" ja skannata QR-koodin, joka linkittää GPX-reittitiedostoon. Molemmat avaavat saman esikatselunäkymän kuin tiedostosta tuonti. QR-koodin skannaus käyttää Googlen koodiskanneria, joka ei tarvitse kameran käyttölupaa. Ensimmäisellä kerralla puhelin voi ladata skannerin muutaman sekunnin ajan.

GPX-tiedoston erilliset pisteet (waypoints) voit tuoda paikoiksi. Tiedosto, jossa on vain pisteitä, avautuu suoraan paikkojen tuontiin; jos tiedostossa on myös reittejä, esikatselussa on "Tuo tiedoston N paikkaa". Pisteiden nimet säilyvät, jo tallennetut paikat ohitetaan, ja tuoduille paikoille voi antaa olemassa olevan tai uuden tunnisteen.

**Huom!** GPX-esikatselun karttanäkymä, jossa reitit valitaan napauttamalla, ei tue TalkBackia. Jos tiedostossa on useampi reitti, tarvitset tähän vaiheeseen näkevän avustajan.

Uusi reitti löytyy Koti: Reitit -näkymästä.

Yhdistä olemassa olevia reittejä uudeksi reitiksi:

1. Siirry Reitit-välilehdelle. Sinulla tulee olla vähintään kaksi tallennettua reittiä.
2. Valitse "Yhdistä reittejä".
3. Lisää reitit "Lisää reitti" -napilla siinä järjestyksessä, jossa haluat kulkea. Kunkin reitin loppu liittyy seuraavan alkuun. Saman reitin voi lisätä useammin (esim. meno ja paluu samaa reittiä).
4. Käännä tarvittaessa yksittäisen reitin suunta sen kytkimellä, tai valitse "Ehdota suuntia". Kunkin reitin alla näet, kuinka kaukana se alkaa edellisen lopusta. Alle 25 metrin päässä olevat päällekkäiset reittipisteet yhdistetään yhdeksi.
5. Valitse "Esikatselu" ja tarkista tulos kartalta ja reittipisteiden listasta.
6. Anna uudelle reitille nimi (oletuksena reittien nimet, esim. "Lenkki + Kauppa").
7. Valitse "Talleta".

Muokkaa reittiä kartalla:

1. Siirry Reitit-välilehdelle.
2. Valitse reitin valikosta "Muokkaa karttanäkymässä".
3. Valitse moodi:
   - **Raahaa:** paina reittipistettä pitkään ja raahaa se uuteen paikkaan.
   - **Lisää:** lisää uusi reittipiste napauttamalla karttaa.
   - **Poista:** napauta reittipistettä sen poistamiseksi.
4. "Reittipisteet"-listasta voit avata reittipisteen ("Muokkaa reittipistettä"), nimetä sen uudelleen, valita sen tyypin ja lisätä muistiinpanoja (enintään 500 merkkiä). Jos "Puhu muistiinpanot" on päällä, muistiinpanot puhutaan "Seuraava:"-ilmoituksen jälkeen.
5. "Tunnista" ehdottaa reittipisteille tyypit reitin muodon perusteella (esim. risteykset).
6. Valitse "Valmis".

## Tunnisteet
Voit antaa paikoille ja reiteille tunnisteita, esimerkiksi #suosikit tai #koiralenkit. Koti-välilehti näyttää jokaisen tunnisteen omana listanaan, joten löydät esimerkiksi kodin, kaupan ja koiralenkin selaamatta kaikkia paikkoja.

Lisää tunniste:

1. Avaa paikan muokkaus (Paikat-välilehden kynä-nappi) tai reitin valikosta "Muokkaa".
2. Valitse Tunnisteet-kohdassa "Lisää tunniste".
3. Valitse olemassa oleva tunniste tai "Uusi tunniste…" ja kirjoita nimi.
4. Valitse "Talleta".

Tunnisteen voi poistaa sen vieressä olevalla "Poista tunniste" -painikkeella. Tunniste on olemassa niin kauan kuin se on käytössä jollakin paikalla tai reitillä.

Tunnistelista Koti-välilehdellä:

- Jos olet määritellyt jollekin paikalle tai reitille tunnisteen, Koti-välilehden valitsimessa on kolmas vaihtoehto "#" (Tunnisteet).
- Listan otsikko, esimerkiksi "#suosikit", on valikko, josta valitset tunnisteen. TalkBackilla muut tunnisteet ovat myös otsikon toimintoja.
- Listassa ovat ensin tunnisteella merkityt paikat ja sitten reitit.

## Yksinkertainen kotinäkymä
Asetus "Yksinkertainen kotinäkymä" (Asetukset → Sovellus) näyttää Koti-välilehdellä vain yhden listan kerrallaan. Se on suunniteltu erityisesti TalkBack-käyttäjille.

- Ylimpänä on rivi, jossa ovat "Lisää paikka" (+), listan nimi ja "Lähetä sijaintini". Paikat/Reitit-valitsinta ei näytetä.
- Listan nimi on valikko, josta valitset tunnisteen, "Kaikki paikat" tai "Kaikki reitit". TalkBackilla muut listat ovat myös listan nimen toimintoja, joten voit valita toisen listan avaamatta valikkoa. Valittu lista säilyy seuraavalla kerralla.
- Kun tunnistelista on näkyvissä, "Lisää paikka" antaa uudelle paikalle saman tunnisteen. Kuulet esimerkiksi "Kauppa lisätty, tunniste suosikit".
- Jos valittuna on paikka tai reitti, joka ei kuulu näytettyyn listaan, se näkyy listan alussa, jotta voit poistaa valinnan.

## Paluu omia jälkiä pitkin
Suuntain tallentaa kulkemasi matkan, jäljen, aina kun GPS on käytössä. Jälki säilyy, vaikka sovellus suljetaan. Kun haluat palata samaa tietä kuin tulit:

1. Valitse "Paluu omia jälkiä pitkin" Koti-välilehden Reitit-näkymässä tai Reitit-välilehdellä. Painikkeessa näkyy jäljen pituus. Se on käytettävissä, kun jälkeä on vähintään 50 metriä.
2. Suuntain luo jäljestä reitin "Paluu" takaisin jäljen alkuun.
3. Suuntain aloittaa opastuksen "Paluu"-reitin ensimmäisestä reittipisteestä.

Huomioita:

- Uusi paluureitti korvaa edellisen "Paluu"-reitin. Jos haluat säilyttää paluureitin, anna sille uusi nimi.
- Jos kuljet jäljelläsi edestakaisin tai kierrät lenkin, paluureitti oikaisee sen kohdan.
- Tallennetut paikat, jotka ovat alle 25 metrin päässä jäljestä, tulevat paluureitin reittipisteiksi, ja jyrkät käännökset merkitään risteyksiksi.
- Jos olet alle 50 metrin päässä jäljen alusta, kuulet "Jäljen alku on lähellä".
- Uusi jälki alkaa, kun olet ollut 4 tuntia liikkumatta.
- Roskakoripainike "Paluu omia jälkiä pitkin" -painikkeen vieressä tyhjentää jäljen.
- "Tallenna jälki" (Asetukset → Suunta ja GPS → Jälki, oletuksena päällä) pois päältä lopettaa jäljen tallennuksen ja tyhjentää jäljen. Silloin kartalla ei näy häntää.

## Ehdotetut reitit
Kun "Opi reitit" on päällä (Asetukset → Suunta ja GPS → Ehdotetut reitit), Suuntain erottelee jäljestä kävelyt ja ehdottaa usein kulkemiasi reittejä talletettaviksi. Asetus on käytettävissä, kun "Tallenna jälki" on päällä.

1. Valitse Reitit-välilehdeltä "Ehdotetut reitit".
2. Listassa näkyy jokaisesta kävelystä alku ja loppu (esim. "Koti – Kauppakatu 5", tai lenkistä "Kierros: Koti"), kävelykerrat, pituus ja viimeisin kävelypäivä.
3. "Talleta reitiksi" kysyy reitin nimen. Valmiina on kävelyn nimi.
4. "Hylkää" poistaa ehdotuksen. Samaa kävelyä ei ehdoteta uudelleen.

Huomioita:

- Kävely ehdotetaan reitiksi, kun olet kulkenut sen kahtena eri päivänä tai kolme kertaa samana päivänä Suuntaimen ollessa käynnissä. Samaan suuntaan tai takaisin kuljettu kävely lasketaan samaksi; reitti tallentuu siihen suuntaan, johon olet kulkenut useammin.
- Kävely päättyy, kun pysähdyt vähintään 5 minuutiksi tai GPS on ollut poissa yli 2 minuuttia. Alle 200 metrin kävelyjä ja nopeampia matkoja (esim. autolla tai pyörällä) ei oteta mukaan.
- Ehdotuksen alku ja loppu nimetään lähellä olevan tallennetun paikan mukaan, muuten katuosoitteen mukaan.
- Tallennetut paikat, jotka ovat alle 25 metrin päässä kävelystä, tulevat reitin reittipisteiksi, ja jyrkät käännökset merkitään risteyksiksi.
- Kävelyä, joka on jo reittinä, ei ehdoteta. "Paluu"-reitti ei estä ehdotusta.
- Kävelyt säilytetään vain tässä puhelimessa 90 päivää. Ne eivät ole varmuuskopioissa.
- "Unohda opitut kävelyt" poistaa säilytetyt kävelyt ja hylätyt ehdotukset. "Opi reitit" pois päältä tekee saman.

## Alueet
Alue on ympyrä nykyisen sijaintisi tai tallennetun paikan ympärillä tai raja, jonka kävelet alueen ympäri. Suuntain ei sano mitään, kun olet alueella, mutta kertoo, kun poistut alueelta tai saavut sille.

Luo alue:

1. Avaa Reitit-välilehdeltä "Alueet" ja valitse "Uusi alue".
2. Valitse "Alue nykyisen sijainnin ympärille" (anna nimi ja säde) tai "Kävele raja".
3. Rajaa kävellessä Suuntain näyttää kävellyn matkan ja etäisyyden alkuun ja kertoo, kun olet takaisin alussa. "Tallenna alue" yhdistää lopun alkuun suoralla viivalla ja alkaa seurata aluetta. "Peru nauhoitus" hylkää rajan.

Ympyräalueen tallennetun paikan ympärille voit tehdä paikan tiedoissa ("Luo alue tämän paikan ympärille"). Paikan siirtäminen myöhemmin ei siirrä aluetta.

Huomioita:

- "Seuraa aluetta" -kytkin laittaa seurannan päälle tai pois. Seurattu alue pitää GPS:n päällä.
- Kun seuranta alkaa, kuulet kerran, oletko alueella ("Olet alueella Piha") vai sen ulkopuolella ("Olet alueen Piha ulkopuolella. Reuna …" ja suunta reunaan).
- Poistuessa kuulet "Poistuit alueelta Piha. Reuna …" ja suunnan reunaan, palatessa "Saavuit alueelle Piha".
- Alueen tiedoissa näkyy, oletko sisällä vai ulkopuolella ja kuinka kaukana reuna on. Seuratut alueet näkyvät kartalla.
- Alueet tallentuvat varmuuskopioon. Jaettu alue tulee seuranta pois päältä.

## Vastaanotettu sijainti
Kun joku lähettää sinulle sijaintinsa (Suuntaimen "Lähetä sijaintini" -viesti, karttalinkki tai koordinaatit, kuten 65.01234, 25.46512):

1. Kopioi viesti.
2. Valitse Paikat-välilehdeltä "Liitä". Voit myös jakaa tekstin toisesta sovelluksesta Suuntaimeen Jaa-valikosta.
3. Suuntain tallentaa paikan nimellä "Vastaanotettu" ja kellonaika (esim. "Vastaanotettu 9.24") tunnisteella #vastaanotettu, valitsee sen ainoaksi kohteeksi ja kertoo suunnan.

Jos lähettäjä on asettanut lempinimen, paikka saa sen nimen (esim. "Matti 9.24 / Matti"), ja saman lähettäjän seuraava sijainti siirtää samaa paikkaa.

"Lempinimi" (Asetukset → Paikat ja reitit) on nimi sijaintisi karttamerkissä, kun lähetät sijaintisi. Tyhjänä nimi on "Sijaintini".

## Varmuuskopiot

Varmuuskopioon tallentuvat kaikki paikat, reitit ja alueet sekä asetukset ja puheprofiilit.

Luo varmuuskopio:

1. Valitse Asetukset → "Luo varmuuskopio".
2. Valitse, mihin tiedosto tallennetaan tai lähetetään (esim. Tiedostot tai Gmail).

Automaattinen varmuuskopio:

- Suuntain tekee varmuuskopion itse kerran päivässä, kun avaat sovelluksen, jos paikat, reitit tai asetukset ovat muuttuneet edellisestä automaattisesta varmuuskopiosta.
- Seitsemän uusinta automaattista varmuuskopiota säilytetään, vanhemmat poistetaan. Itse tekemiäsi varmuuskopioita ei poisteta.
- Ne löytyvät Tiedostot-sovelluksesta kansiosta Lataukset (Download) → Suuntain. Tiedoston nimi on `suuntain_auto_backup_` ja sen perässä päivä ja kellonaika. Voit kopioida niitä muualle tai palauttaa niistä.

Palauta varmuuskopiosta:

1. Valitse Asetukset → "Palauta varmuuskopiosta" ja valitse tiedosto.
2. Suuntain kysyy "Palautetaanko varmuuskopio?":
   - "Palauta kaikki": paikat, reitit, asetukset ja puheprofiilit.
   - "Vain paikat ja reitit": asetukset ja puheprofiilit pysyvät ennallaan.
   - "Peru": mitään ei muuteta.
3. Sovellus kertoo tuloksen.

**Huom!** Palautusta ei voi perua. Palautus yhdistää varmuuskopion nykyisiin tietoihin: paikat ja reitit, jotka ovat myös varmuuskopiossa, saavat varmuuskopion nimen ja sijainnin, ja varmuuskopion jälkeen poistetut paikat palaavat. Sama kysymys tulee, kun avaat varmuuskopiotiedoston toisesta sovelluksesta (Tiedostot, sähköposti). Tiedosto, jossa ei ole asetuksia (esim. jaettu paikka tai reitti), tuodaan kysymättä.

Jos sovelluksen tietokantaa ei voi avata, Suuntain palauttaa uusimman varmuuskopion Download/Suuntain-kansiosta automaattisesti ja kertoo sen päivämäärän: "Tietokanta palautettu varmuuskopiosta. Varmuuskopio on tehty …". Varmuuskopion jälkeen tehdyt muutokset puuttuvat.

---

## Kellotaulun mukaiset suunnat

- Kello 12: suoraan edessä
- Kello 6: suoraan takana
- Kello 3: oikealla
- Kello 9: vasemmalla
- Kello 1: hieman edessä oikealla
- Kello 12.30: edessä hieman oikealla

Jos haluat kellonsuunnan lisäksi karkean suuntasanan, ota kohdassa Asetukset → Opastus käyttöön "Lisäksi 8 suuntaa". Tällöin kuulutus on esimerkiksi "edessä kello 12" tai "oikealla kello 3".

Suuntaopastus-asetuksesta voit valita myös 24h kellon tai pelkät 8 suuntaa (edessä, oikealla, takana, vasemmalla ja niiden väliset suunnat).

---

## Vinkkejä ja huomioita

- Sovellus toimii myös ilman verkkoyhteyttä (lentokonetila). Lataa maastokartta etukäteen, jos tarvitset karttaa ilman verkkoa.
- Sovellus tukee TalkBack-toimintoa ja Bluetooth-kuulokkeita. TalkBackilla paikan tai reitin valinta listasta poistaa muut valinnat, ja Suuntain odottaa hetken, jotta TalkBack ehtii kertoa valinnan ensin.
- Sovellus suurentaa tekstit puhelimen fonttikoon asetuksen mukaisesti.
- Opastuksen aikana ilmoituspalkissa näkyy Suuntaimen ilmoitus. Sen "Lopeta"-napilla voit lopettaa opastuksen myös lukitusnäytöltä. Jos hälytyksiä on asetettu, ilmoitus näkyy myös silloin, kun mitään ei ole valittuna ("Hälytyksiä päällä"); "Lopeta" pysäyttää silloin GPS:n, kunnes avaat sovelluksen, mutta hälytykset jäävät asetetuiksi.
- Kun paikka tai reitti on valittuna ja GPS-signaali katoaa yli 20 sekunniksi, kuulet "GPS-signaali kadonnut", ja kun se palaa, "GPS-signaali palautunut".
- Saapumista ei ilmoiteta, jos sijainti on epätarkempi kuin 50 metriä, esimerkiksi junassa, jossa sijainti voi tulla tukiasemista. Kuulet silloin "GPS-tarkkuus heikko" (enintään kerran minuutissa). Opastus jatkuu, ja saapuminen ilmoitetaan, kun sijainti tarkentuu.
- Jos olet valinnut useamman paikan, perille saapumisen jälkeen kuulet heti muiden valittujen paikkojen suunnan ja etäisyyden.
- GPS:n käyttö pysähtyy automaattisesti, kun puhelin on ollut paikallaan asetuksen "Liikkeentunnistuksen aika" verran (oletus 15 min), ja kuulet "Puhelin on paikallaan". Kun lähdet kävelemään, GPS käynnistyy itsestään, ja kuulet "Puhelin on liikkeessä", kun opastus jatkuu. Tämä toimii taustalla, kun jokin paikka tai reitti on valittuna tai sijaintilupa on "Salli aina". Muuten kuulet "GPS keskeytetty. Jatka avaamalla Suuntain.", ja opastus jatkuu, kun avaat sovelluksen.
- Kun suljet sovelluksen kokonaan (pyyhkäisemällä sen pois viimeisimpien sovellusten näkymästä), GPS ja liiketunnistus pysähtyvät, eikä sovellus puhu taustalla. Sijainnin seuranta käynnistyy taas, kun avaat sovelluksen.
- Varmuuskopio-, paikka- ja reittitiedostot voi avata Suuntaimessa suoraan sähköpostin liitteestä tai Tiedostot-sovelluksesta.
- Voit jakaa paikkoja ja reittejä muille käyttäjille JSON-tiedostona. Tiedostot toimivat myös iPhonen Suuntaimessa, ja paikkojen muistiinpanot sekä reittipisteiden tyypit säilyvät. Kun avaat toisen jakaman paikan tai reitin, se tuodaan heti omaksesi: uusi paikka ei ole valittuna, eikä siinä ole hälytystä. Jos sinulla on jo sama paikka, se saa jakajan nimen ja sijainnin, mutta valintasi ja hälytyksesi säilyvät. Jaettu auton sijainti tulee tavallisena paikkana eikä korvaa omaasi. Sovellus kertoo tuloksen, esimerkiksi "Reitti 'Luontopolku' tuotu". Paikat, joiden koordinaatit ovat virheelliset, ohitetaan.

---

## Ensimmäinen käyttökerta

1. Käynnistä Suuntain.
2. Salli sijaintitietojen käyttö, kun sovellus on käytössä.
3. Salli ilmoitukset, jotta opastuksen ilmoitus näkyy ilmoituspalkissa.
4. Salli liikkumisen tunnistus (fyysinen aktiivisuus), jotta GPS voidaan pysäyttää, kun puhelin on paikallaan.
5. Salli sijaintitietojen käyttö "Salli aina", jotta sovellus ei pysähdy, kun puhelin on lukittu tai käytät toista sovellusta.
6. Valitse automaattisesti luotu paikka.
7. Kuulet sovelluksen puhuvan etäisyyden ja suunnan.

---

## Tuki ja tietosuoja

- Sovellus ei kerää käyttäjätietoja.
- Ongelmatilanteissa voit lähettää sähköpostia: suuntain@proton.me .
- [Tietosuoja](privacy.html)

---

## Lisenssoidut kirjastot ja karttatiedot
- osmdroid, Apache License 2.0: https://github.com/osmdroid/osmdroid/blob/master/LICENSE
- Android Jetpack (AndroidX) -kirjastot, Apache License 2.0: https://www.apache.org/licenses/LICENSE-2.0
- Maastokartta, ilmakuva, kiinteistörajat ja paikannimet: © Maanmittauslaitos, CC BY 4.0: https://www.maanmittauslaitos.fi/avoindata-lisenssi-cc40
- Norjan kartta: © Kartverket, CC BY 4.0: https://www.kartverket.no/api-og-data/vilkar-for-bruk
- OpenTopoMap: © OpenTopoMap, CC-BY-SA: https://opentopomap.org/about
- Thunderforest Outdoors: © Thunderforest: https://www.thunderforest.com/terms/
- OpenStreetMap: © OpenStreetMap-tekijät, ODbL: https://www.openstreetmap.org/copyright

---

Suuntain (c) Jukka Kemppainen, 2024 - 2026
