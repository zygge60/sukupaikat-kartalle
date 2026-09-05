# Sukupaikat kartalle – käyttöohje

Ohjelma hakee paikkojen (kylien, talojen, muiden paikannimien) koordinaatit kolmesta lähdeaineistosta, näyttää ne kartalla ja tallentaa tulokset tiedostoon. Ohjelma on tehty erityisesti sukututkijoiden käyttöön.

## Lähdeaineistot

| Aineisto | Sisältö | Huomioita |
|---|---|---|
| Nykyinen nimistö (PNR, MML) | n. 800 000 nykyistä paikannimeä | Aluetietona nykykunta (esim. Valkeala→Kouvola) |
| Nimiarkisto (NA, Kotus) | 2,7 milj. kansanomaista paikannimeä, kerätty 1900-luvulla | Pitäjätietona **vanha pitäjäjako** (esim. Valkeala); linkki alkuperäiseen nimilippuun |
| Karjalan karttanimet (KK, MML) | n. 30 000 luovutetun Karjalan paikkaa | Kattaa luovutetun alueen (esim. Antrea) |
| Osoite- ja ulkomaanhaku (OSM) | Nykyiset katuosoitteet ja ulkomaiset paikat | OpenStreetMapin Nominatim-haku; käytössä kun rivillä on Osoite- tai Maa-kenttä täytettynä |

Paikannimihaut tehdään Nimisampo-palvelun (nimisampo.fi, Aalto-yliopisto/HY/Kotus) avoimesta rajapinnasta, osoitehaut OpenStreetMapin Nominatim-palvelusta. Osoite haetaan pitäjän nykyisen seuraajakunnan alueelta (esim. pitäjä Valkeala → haku Kouvolasta). Huomaa, että osoitehaku tuntee vain nykyiset kadunnimet – uudelleennimetyt vanhat kadut on selvitettävä itse.

Aineistot valitaan lomakkeen yläosan valintaruuduilla. Kaikki ovat avointa dataa (CC BY 4.0).

## Tiedostot

Ohjelmaan kuuluu kaksi tiedostoa: `index.html` sisältää koko ohjelman (lomakkeen, kartan ja tulostaulukon) ja `kayttoohje.html` tämän käyttöohjeen. Tiedostot tulee sijoittaa samaan hakemistoon, jotta ohjelman käyttöohjelinkki toimii.

Ohjelma ei vaadi asennuksia: kaikki haut tehdään suoraan selaimesta avoimista verkkopalveluista. Ohjelman voi antaa toiselle käyttäjälle lähettämällä `index.html`- ja `kayttoohje.html`-tiedostot, tai sitä voi käyttää suoraan verkossa julkaisuosoitteesta.

## Vaatimukset

- Nykyaikainen selain (Chrome, Edge, Firefox, Safari)
- Internet-yhteys (karttapohja, kirjastot ja haku tulevat verkosta)

Toimii Windowsissa, macOS:ssä ja Linuxissa – mitään ei tarvitse asentaa.

## Käynnistys

Avaa ohjelman verkko-osoite selaimessa, tai jos sinulla on tiedostot omalla koneellasi, kaksoisnapsauta `index.html`-tiedostoa. Siinä kaikki.

## Käyttö

Ohjelman osiot on numeroitu käyttöjärjestyksessä ylhäältä alas: 1 syöttö, 2 haku, 3 tarkistus ja korjaus, 4 projektin tallennus ja 5 tiedostojen tulostus. Kartta pysyy oikealla näkyvissä koko ajan, myös sivua vieritettäessä.

### 1. Syötä aineisto

**Lomakkeen peruskäyttö.** Täytä lomakkeen kentät ja paina "Lisää aineistoon". Rivi siirtyy Tarkista ja korjaa -listaan ja lomake tyhjenee seuraavaa riviä varten. Listassa rivin ✎ palauttaa tiedot lomakkeeseen muokattaviksi ("Tallenna muutos") ja ✕ poistaa rivin.

**Paikkakentät.** Pitäjä-kenttä kohdistaa haun kyseisen pitäjän alueelle. Kylä/paikka- ja Talo/paikka-kenttiin voi kirjoittaa minkä tahansa paikannimen – myös esim. järven, mäen, torpan tai niityn nimen, sillä etenkin Nimiarkisto sisältää kaikenlaisia paikannimiä. Haku tehdään Talo/paikka-kentällä, jos se on täytetty, muuten Kylä/paikka-kentällä.

**Henkilötiedot ovat vapaaehtoisia.** Henkilö-, tapahtuma- ja päivämääräkentät saa jättää tyhjiksi, jos haluaa geokoodata pelkkiä paikkoja. Jos ne täyttää, saman henkilön paikat yhdistetään kartalla nuolin ja tapahtumat värikoodataan.

**Kaimat kannattaa erottaa nimessä.** Ohjelma tunnistaa henkilön nimen kirjoitusasun perusteella: kaksi täsmälleen samannimistä henkilöä yhdistyvät kartalla, reiteissä ja suodatuksissa yhdeksi. Jos aineistossa on kaimoja, erota heidät nimeen lisätyllä tarkenteella, esim. "Matts Michelsson Kinttu (s. 1828)" ja "Matts Michelsson Kinttu (s. 1843)".

**Jokerimerkit paikannimihauissa** (PNR, NA, KK): `*` korvaa minkä tahansa määrän merkkejä, `?` yhden merkin, ja merkkejä voi yhdistellä (esim. `Inker?l*`). Sumea haku `~` auttaa epävarmoissa kirjoitusasuissa: esim. `Kavansaari~1` löytää kaikki nimet, jotka eroavat kirjoitusasusta enintään yhden merkin verran. Pelkkä `~` ilman numeroa sallii kahden merkin eron mutta tuottaa helposti satoja osumia, joten `~1` on yleensä parempi. Osoite- ja ulkomaanhaussa (OSM) jokerimerkit eivät toimi.

**Moniosaiset nimet.** Väliviivalliset nimet (esim. `Suo-Anttila`) löytyvät sellaisinaan. Välilyönnillinen nimi kannattaa Nimiarkisto- ja Karjala-hauissa (NA, KK) kirjoittaa **lainausmerkkeihin**: `"Iso Vehkajärvi"` löytää täsmälleen tämännimiset paikat, kun taas ilman lainausmerkkejä haku hajoaa sanoiksi ja tuottaa suuren määrän Iso-nimisiä paikkoja. Nykynimistön (PNR) haku ei tue lainausmerkkejä – siinä moniosainen nimi löytyy parhaiten hakemalla nimen erottuvinta sanaa (esim. `Vehkajärvi`) ja kohdistamalla pitäjällä. Osoite-kentässä moniosaiset nimet toimivat sellaisinaan (esim. "Kalevankankaan hautausmaa").

**Osoitehaku.** Jos Osoite-kenttä on täytetty (esim. "Valtakatu 1"), paikka haetaan OpenStreetMapin osoitehausta pitäjän nykykunnan alueelta. Osoite-kenttä ymmärtää myös yleisnimiä: esim. osoite "hautausmaa" + pitäjä "Tampere" listaa Tampereen hautausmaat, ja sama toimii mm. sanoilla kirkko tai koulu.

**Ulkomaiset paikat.** Tyhjä Maa-kenttä tarkoittaa Suomea. Jos Maa-kenttään antaa muun maan (esim. "Ruotsi", "USA"), paikka haetaan OpenStreetMapista koko maailmasta – hyödyllistä siirtolaisten paikoille (esim. kylä/kaupunki "Duluth", maa "USA"; tarkempi haku onnistuu antamalla myös osavaltio tai osoite).

**Tuonti tekstinä.** "Tuo tekstistä / tiedostosta" -painikkeen takaa voi liittää monta riviä kerralla muodossa `henkilö; tapahtuma; pvm; pitäjä; kylä; talo; osoite; maa` tai pelkkiä paikkoja muodossa `pitäjä, kylä`.

**Tuonti tiedostosta.** Samat muodot kelpaavat .txt- tai .csv-tiedostona (UTF-8). Jos tiedoston ensimmäinen rivi on otsikkorivi, ohjelma tunnistaa sen eikä lue sitä datana – ja käyttää otsikoita sarakkeiden kohdistamiseen, jolloin sarakkeiden järjestyksellä ei ole väliä ja ylimääräiset sarakkeet ohitetaan. Tunnistettuja otsikkonimiä ovat mm. henkilö/nimi/name, tapahtuma/event, pvm/päivämäärä/date/vuosi, pitäjä/seurakunta/parish/kunta, kylä/village, talo/tila, osoite/address ja maa/country. Näin myös ohjelman itsensä tallentamat paikat.csv- ja tapahtumat.csv-tiedostot kelpaavat sellaisinaan syötteeksi. Jos otsikkoriviä ei ole, kentät luetaan tässä järjestyksessä: `henkilö; tapahtuma; pvm; pitäjä; kylä; talo; osoite; maa`.

**Valmiit koordinaatit tiedostossa.** Jos tuotavassa CSV-tiedostossa on koordinaattisarakkeet (`lat_wgs84` ja `lon_wgs84`, myös lat/lon/latitude/longitude tunnistetaan), näiden rivien paikat otetaan käyttöön suoraan tiedostosta **eikä niille tehdä uutta hakua** – Hae koordinaatit hakee vain ne rivit, joilta koordinaatit puuttuvat. Myös osuma_nimi-, lähde- ja tarkkuus-sarakkeet luetaan mukaan, jos ne ovat tiedostossa. Näin aiemmin tallennettua CSV-tiedostoa voi käyttää pohjana: tuo tiedosto, lisää tai korjaa rivejä, hae vain uudet, ja tallenna. Samalla tavalla valmiista CSV-tiedostosta voi tulostaa suoraan esim. interaktiivisen HTML-kartan tai muut tiedostomuodot ilman yhtään verkkohakua.

### 2. Hae koordinaatit

Paina **Hae koordinaatit**. Ohjelma kokoaa riveiltä yksilölliset paikat ja hakee kunkin vain kerran (pieni viive hakujen välissä on tahallinen, jotta julkisia palveluja ei kuormiteta). Tulokset ilmestyvät karttaan ja Tarkista ja korjaa -listaan, jossa pudotusvalikon vaihto näkyy heti kartalla; karttamerkin ponnahdusikkuna listaa paikkaan liittyvät henkilöt ja tapahtumat. Projekti-osion vieressä näkyy huomautus "tallentamattomia muutoksia", kunnes tallennat projektin. Tulosten tulkinta on kuvattu jäljempänä omassa luvussaan, projektin tallennus ja tiedostojen tulostus omissaan.

### Aluehaku: kaikki paikannimet kartalta

Kartan alla oleva **Hae kaikki paikannimet kartan näkymästä** -painike hakee kaikki paikannimet kartalla parhaillaan näkyvältä alueelta valituista paikannimiaineistoista (PNR, NA, KK). Lähennä kartta ensin haluamaasi kohtaan (vähintään lähennystaso 12) – mitä pienempi alue, sitä hallittavampi tulos. Toiminto on tehokas tapa löytää kotikylän kaikki vanhat paikannimet: Nimiarkistossa on runsaasti peltojen, mäkien, torppien ja kujien nimiä, joita kukaan ei osaisi hakea nimeltä. Ohjelma kertoo löytyneiden nimien määrän ja kysyy ennen kuin lisää ne aineistoon; sieltä turhat rivit voi poistaa ✕-painikkeella, ja loput käyttäytyvät kuten muutkin paikat (viennit, projektit, kartta).

### Pitäjätaulukko

Ohjelmaan on upotettu taulukko entisistä pitäjistä ja kunnista seuraajakuntineen (lähde: Wikipedia, luettelo Suomen entisistä kunnista). Taulukon hakupäivämäärä näkyy ohjelman vasemman palstan alaosassa, ja **Päivitä pitäjätaulukko** -painike hakee tuoreen version; päivitys tallentuu selaimen muistiin, ei itse tiedostoon, ja käytössä oleva versio päivämäärineen näytetään aina. Taulukkoa käytetään kahteen asiaan: nykynimistön osuma vahvistetaan automaattisesti, jos sen kunta on annetun pitäjän tunnettu seuraajakunta (esim. Valkeala→Kouvola), ja epäonnistuneen haun yhteydessä näytetään opaste ("X liitetty Y:hyn vuonna Z" tai "X on luovutetulla alueella – käytä KK-aineistoa"). Taulukko on johdettu Wikipedian luettelosta automaattisesti, joten yksittäinen liitostieto voi olla epätarkka – etenkin jos pitäjä on jaettu usean kunnan kesken tai kunnan nimi on otettu myöhemmin uudelleen käyttöön. Opaste on tarkoitettu vihjeeksi, ei virallisiksi lähdetiedoksi.

## Tulosten tulkinta

Taulukon rivin reunaväri ja Varmuus-sarake kertovat tilanteen:

- **Oranssi / ehdotus – tarkista** – ohjelma on esivalinnut osuman (esim. pitäjätäsmäyksen perusteella), mutta sitä ei ole vielä hyväksytty. Pudotusvalikon vaihto on vain esikatselua – se ei hyväksy mitään.
- **Vihreä / hyväksytty** – käyttäjä on hyväksynyt paikan Tarkistustilassa (tai koordinaatit on tuotu valmiina tiedostosta).
- **Vaaleanvihreä / pitäjän tarkkuudella** – tarkkaa paikkaa ei voitu varmistaa, joten käytetään pitäjän sijaintia; kartalla merkki on isompi, himmeä ja katkoviivareunainen.
- **Punainen / ei löytynyt** ja **tumma / ei paikkaa** – nimeä ei löytynyt, tai käyttäjä on todennut ettei paikkaa voi määrittää.
- **Harmaa / ei haettu** – riviä ei ole vielä haettu.

Sarakkeet Paikka, Osuma ja Varmuus voi lajitella napsauttamalla otsikkoa (toinen napsautus kääntää järjestyksen, kolmas palauttaa syöttöjärjestyksen).

### Tarkistustila

Paikat hyväksytään **Tarkistustilassa** (painike Tarkista ja korjaa -osiossa), joka käy rivit läpi yksi kerrallaan:

- Kartalla näkyy **vain käsiteltävän rivin valittu ehdokas** – ehdokaslistan selaaminen siirtää täppää välittömästi ja kartta seuraa mukana. "Kiinnitä vertailuun" jättää nykyisen ehdokkaan kartalle himmeänä, jolloin muutamaa vaihtoehtoa voi verrata rinnakkain.
- Ehdokaslistaa voi suodattaa **lähdeaineiston mukaan** (PNR/NA/KK/OSM/CSV) ja rajata **vain pitäjän alueen osumiin** (pitäjä tai sen tunnetut seuraajakunnat); piilotettujen määrä näytetään.
- **Hakusana-kentällä** riville voi hakea lisää ehdokkaita eri nimimuodolla (esim. Selänpää → Suur-Selänpää) rivin omia kenttiä muuttamatta – näin paikkojen ja henkilöiden yhdistäminen ei rikkoudu. "Hae ehdotuksia lisää" käyttää sillä hetkellä valittuja lähdeaineistoja ja lisää uudet osumat entisten rinnalle.
- Hyväksymisvaihtoehdot: **Hyväksy** (tarkka paikka), **Hyväksy pitäjän tarkkuudella** (kun esim. samannimisiä taloja on monta eikä oikeaa voi tietää – ohjelma hakee pitäjän sijainnin ja kirjaa tarkkuudeksi pitäjätason) ja **Ei löytynyt**. Ohita siirtyy seuraavaan hyväksymättömään riviin, ja laskuri näyttää edistymisen.

### Lähdemerkinnät

Tulostaulukon Lähde-sarake ja CSV-tiedostojen lähde-kenttä kertovat lyhenteellä, mistä aineistosta valittu osuma on peräisin. Sama lyhenne näkyy värillisenä merkkinä taulukossa ja karttamerkin ponnahdusikkunassa:

| Merkintä | Aineisto | Mitä tarkoittaa |
|---|---|---|
| **PNR** (vihreä) | Maanmittauslaitoksen paikannimirekisteri | Virallinen nykyinen paikannimistö. Aluetietona nykykunta (esim. Valkeala→Kouvola). Sijainti on yleensä tarkin. |
| **NA** (violetti) | Kotuksen Nimiarkisto | Kansalaisilta 1900-luvulla kerätyt paikannimet. Pitäjätietona vanha pitäjäjako. Mukana keruuvuosi ja linkki alkuperäiseen nimilippuun; sijainti on keruukartan ruudun tarkkuudella, joskus vain pitäjän tarkkuudella. |
| **KK** (sininen) | Maanmittauslaitoksen Karjalan karttanimet | Luovutetun Karjalan paikat vanhoilta kartoilta. Pitäjätietona vanha pitäjä (esim. Antrea). Ainoa lähde luovutetun alueen paikoille. |
| **OSM** (kellanruskea) | OpenStreetMap (Nominatim) | Nykyisten katuosoitteiden haku Suomessa sekä ulkomaisten paikkojen haku koko maailmasta. Käytössä, kun rivillä on Osoite- tai Maa-kenttä täytettynä. |

Lisätieto-sarakkeessa on Nimiarkiston osumille keruuvuosi, linkki alkuperäiseen nimilippuun (nimiarkisto.fi) ja sijaintitarkkuuden kuvaus (vie hiiri "tarkkuus ⓘ" -tekstin päälle).

Kartalla merkin **täyttöväri** kertoo tapahtumatyypin: vihreä = syntymä, turkoosi = kaste, sininen = asuinpaikka, pinkki = avioliitto, tumma harmaa = kuolinpaikka, ruskea = hautapaikka, harmaa = muu tai pelkkä paikka. Jos samassa paikassa on monenlaisia tapahtumia, väri tulee varhaisimmasta; ponnahdusikkuna listaa kaikki. Merkin **reunus** kertoo varmuuden: valkoinen = varma, oranssi = tarkista valinta. Selite näkyy kartan alla. Pistettä napsauttamalla näet tiedot. Kartan oikean yläkulman tasovalikosta voi vaihtaa taustakartaksi historiallisen **Senaatin kartaston** (Etelä-Suomi, 1800–1900-luku) tai **Karjalan kartat** (luovutettu alue, 1:100 000) – hyödyllisiä etenkin Karjalan paikkoja tarkistettaessa. Historialliset kartat latautuvat hitaammin kuin nykykartta.

Koordinaatit annetaan kahdessa muodossa: ETRS-TM35FIN (N, E – suomalainen tasokoordinaatisto, CSV-tiedostossa) ja WGS84 (lat, lon – GPS-muoto, jota Google Maps ja useimmat sukututkimusohjelmat käyttävät).

## Tulosten tallennus

- **Paikat CSV** (`paikat.csv`) – puolipiste-eroteltu, UTF-8; aukeaa suomalaisessa Excelissä. Yksi rivi per paikka koordinaatteineen ja lähdetietoineen.
- **Tapahtumat CSV** (`tapahtumat.csv`) – yksi rivi per henkilö-tapahtuma koordinaatteineen; sopii sukutietokantaan vientiin.
- **GeoJSON** (`paikat.geojson`) – karttatiedosto esim. QGIS- tai Google My Maps -käyttöön (WGS84), tapahtumat ominaisuuksina.
- **Karttakuva** – tallentaa karttanäkymän merkkeineen PNG-kuvaksi. Jos tallennus ei onnistu historiallisella taustakartalla, vaihda OpenStreetMap-taustaan ja yritä uudelleen.
- **Interaktiivinen kartta (HTML)** (`paikkakartta.html`) – itsenäinen karttasivu, jonka voi avata selaimessa ja lähettää toiselle henkilölle: karttaa voi zoomata rajattomasti ja paikkojen tiedot (henkilöt, tapahtumat, koordinaatit) näkyvät hiirellä osoittamalla; myös henkilöiden reittinuolet ja historialliset taustakartat ovat mukana. Sivun avaaminen vaatii internet-yhteyden karttapohjaa varten. Sivun yläreunassa ovat suodatustyökalut:
  - **reitit ja nuolet** -valinta piilottaa tai näyttää henkilöiden reittiviivat nuolineen;
  - **tapahtumaluokkien väriruudut** (esim. syntymä, avioliitto, kuolinpaikka) rajaavat kartalle vain valittujen luokkien tapahtumat – paikka piilotetaan, jos sillä ei ole yhtään näytettävää tapahtumaa;
  - **Henkilöt-painike** avaa henkilöluettelon, josta voi valita yhden tai useita henkilöitä kartalle. Listan yläreunan hakukentällä voi suodattaa nimiä kirjoittamalla nimen osan, ja *Valitse kaikki*- ja *Tyhjennä*-painikkeet nopeuttavat valintaa; tyhjä valinta näyttää kaikki henkilöt. Lisäksi paikan tietoruudussa henkilön nimeä napsauttamalla kartta rajautuu vain kyseisen henkilön paikkoihin;
  - **Rajaa henkilöt -painike** avaa jäsennystyökalun, jossa on kaksi yhdistettävää ehtoa. Kussakin ehdossa voi valita tapahtumalajin, vuosivälin sekä pitäjän ja kylän. Kartalle jäävät henkilöt, joilla on *jokaisesta* täytetystä ehdosta vähintään yksi täsmäävä tapahtuma – esimerkiksi ehto 1 "avioliitto 1810–1820" ja ehto 2 "syntymä, Luumäki" näyttää 1810–1820 avioituneet Luumäellä syntyneet. Se, mitkä tapahtumat näistä henkilöistä piirretään, valitaan tapahtumaluokkien väriruuduilla (esim. vain syntymät → heidän syntymäpaikkansa). Työkalu näyttää, montako henkilöä ehdot täyttää, ja Tyhjennä ehdot -painike palauttaa koko aineiston.
- **Tallenna/Avaa projekti** – tallentaa koko aineiston, haetut koordinaatit ja tekemäsi valinnat JSON-tiedostoksi, jonka voi avata myöhemmin ilman uusia hakuja.

Kaikissa tallennuksissa kysytään tiedoston nimi ja tallennuspaikka (Chrome/Edge: tallennusikkuna; muissa selaimissa kysytään nimi ja tiedosto menee latauskansioon). Oletusnimet ovat ennallaan (paikat.csv, tapahtumat.csv, paikat.geojson, sukupaikat-kartta.png, sukupaikat-projekti.json).

**Huomautus tallennusikkunan varoituksesta:** Chrome/Edge näyttää tallennusikkunan yläreunassa selaimen oman ilmoituksen "Sivusto voi nähdä tekemäsi muokkaukset". Se on selaimen vakiomuotoinen turvailmoitus, joka tulee aina, kun verkkosivu käyttää tallennusikkunaa, eikä sitä voi poistaa. Ilmoitus on tässä tapauksessa harmiton: ohjelma vain kirjoittaa valitsemasi tiedoston kerran eikä lue koneeltasi mitään muuta.

## Rajoitukset

- Nykyinen nimistö (MML) kuvaa nykytilannetta: kuntana näkyy nykykunta, ei historiallinen pitäjä. Nimiarkisto ja Karjalan kartat käyttävät vanhaa pitäjäjakoa.
- Nimiarkiston kortit on paikannettu keruukarttojen ruutujen tarkkuudella – osalla sijainti on vain pitäjän tarkkuudella. Tarkkuustieto näkyy Lisätieto-sarakkeessa ja CSV:n tarkkuus-sarakkeessa.
- Kadonneet tai nimensä vaihtaneet talot ja torpat eivät välttämättä löydy mistään aineistosta.

## Vianetsintä

| Oire | Ratkaisu |
|---|---|
| Punainen virheilmoitus yhteydestä | Tarkista internet-yhteys; nimisampo.fi voi myös olla tilapäisesti poissa käytöstä |
| Sivu näyttää käyttäytyvän vanhalla tavalla | Pakota päivitys: Ctrl+F5 (macOS: Cmd+Shift+R) |
| Kartta tai painikkeet eivät toimi | Selain on voinut estää verkkokirjastojen latauksen – katso konsoli (F12) |
| Historiallinen taustakartta ei näy | Taso latautuu hitaasti ja kattaa vain Etelä-Suomen/Karjalan; lähennä oikealle alueelle |

## Projektit ja tietojen karttuminen

Ohjelmalla ei ole piilotettua tietokantaa: kaikki tieto on sivun muistissa ja tallentuu vain, kun tallennat projektin JSON-tiedostoksi. **Yksi projekti = yksi tiedosto** – nimeä esim. `suku-virtanen.json` ja `suku-lahtinen.json`. Projektien välillä siirrytään "Avaa projekti" -painikkeella, ja uusi projekti aloitetaan "Tyhjennä (uusi projekti)" -painikkeella. Ainoa selaimeen (ei tiedostoon) tallentuva asia on päivitetty pitäjätaulukko, joka on yhteinen kaikille projekteille.

Haku on **karttuva**: kun lisäät aineistoon rivejä ja painat "Hae koordinaatit", verkosta haetaan vain uudet paikat – jo haetut koordinaatit ja tekemäsi valinnat säilyvät. Sama paikka geokoodataan vain kerran, vaikka henkilöitä olisi siinä monta. Lähdeaineistovalinnan muutos vaikuttaa siksi vain uusiin paikkoihin; jos haluat hakea kaikki paikat uudelleen toisilla aineistovalinnoilla, käytä **Hae kaikki uudelleen** -painiketta. Se korvaa myös käsin tehdyt osumavalinnat, joten tallenna projekti ensin – tallennettu tiedosto ei muutu, ja siihen voi aina palata Avaa projekti -painikkeella.

Projekteja voi myös **yhdistää**: kun avaat projektitiedoston ja ohjelmassa on jo aineistoa, ohjelma kysyy, yhdistetäänkö avattava projekti nykyiseen vai korvataanko nykyinen. Yhdistettäessä lisätään uudet rivit ja paikat, ja **saman paikan osumat eri lähteistä yhdistetään samaan paikkaan** – näin esim. PNR-haun ja NA-haun tulokset samoista kylistä saa yhteen projektiin (kaksoiskappaleet ohitetaan, tekemäsi osumavalinnat säilyvät). Yhdistetty kokonaisuus tallennetaan normaalisti Tallenna projekti -painikkeella. Huomaa, että tallennus samalla tiedostonimellä korvaa vanhan tiedoston – tallenna eri nimellä, jos haluat säilyttää molemmat versiot.

## Aineiston muokkaus ja henkilöt

Aineistorivejä voi muokata suoraan taulukossa (myös tuonnin jälkeen), poistaa rivin ✕-painikkeella tai poistaa **koko henkilön kaikki rivit** yhdellä painalluksella Henkilöt-luettelosta taulukon alta. Paikat, kartta ja tallennettava projekti pysyvät automaattisesti ajan tasalla rivien kanssa: poistetun henkilön paikat katoavat kartalta ja projektista, mutta paikka säilyy, jos joku toinen henkilö (tai paikkarivi) viittaa siihen edelleen. Rivin paikkatietojen (pitäjä/kylä/talo/osoite) muokkauksen jälkeen paina "Hae koordinaatit" – vain muuttunut paikka haetaan uudelleen.

## Henkilöiden reitit

Kun aineistossa on henkilöitä, joilla on päivämäärällisiä tapahtumia useassa paikassa, ohjelma voi piirtää kartalle katkoviivat ja nuolet saman henkilön ajallisesti peräkkäisten paikkojen välille (esim. syntymäpaikasta asuinpaikkaan ja kuolinpaikkaan). Toiminto kytketään päälle kartan alla olevasta **Piirrä henkilöiden reitit** -valintaruudusta – se on oletuksena pois päältä (v2.18), koska suurella aineistolla nuolten piirto hidastaa karttaa. Kullakin henkilöllä on oma värinsä; selite näkyy kartan alla, ja viivan päällä hover kertoo henkilön ja tapahtumat. Aikajärjestykseen kelpaavat päivämäärät muodoissa `12.3.1834`, `3.1834` ja `1834` – ilman päivämäärää oleva tapahtuma jää reitin ulkopuolelle (paikkamerkki näkyy silti).

## Aineistolähteet ja lisenssit

Paikannimet: Maanmittauslaitoksen paikannimirekisteri ja Karjalan karttanimet sekä Kotuksen Nimiarkisto (kaikki CC BY 4.0) Nimisampo-palvelun kautta (Aalto-yliopisto, Helsingin yliopisto, Kotus). Osoitehaku: © OpenStreetMapin tekijät, Nominatim-palvelu (ODbL). Pitäjätaulukko: Wikipedia, Luettelo Suomen entisistä kunnista (CC BY-SA). Karttapohjat: © OpenStreetMapin tekijät; historialliset kartat MapWarper-palvelusta (mapwarper.onki.fi). Kirjastot: Leaflet, proj4js ja dom-to-image (avoin lähdekoodi). Käytä hakuja kohtuullisesti – kyseessä ovat julkiset palvelut.

---

Tekijä: Jari Aro, jari.t.aro@gmail.com. Lisenssi: GPL-3.0.
