# Sukupaikat kartalle

Ohjelma hakee paikkojen (kylien, talojen, muiden paikannimien) koordinaatit kolmesta lähdeaineistosta, näyttää ne kartalla ja tallentaa tulokset tiedostoon. Ohjelma on tehty erityisesti sukututkijoiden käyttöön.

Koko ohjelma on yksi selaimessa toimiva HTML-sivu – ei asennuksia, ei palvelinta, ei API-avaimia.

**Käytä ohjelmaa selaimessa:** [https://zygge60.github.io/sukupaikat-kartalle/](https://zygge60.github.io/sukupaikat-kartalle/) (GitHub Pages) – tai lataa `index.html` ja `kayttoohje.html` omalle koneellesi ja kaksoisnapsauta `index.html`-tiedostoa. Mitään ei tarvitse asentaa, eikä API-avaimia tarvita. Osoite- ja ulkomaanhaku (OpenStreetMap) toimii vain verkkoversiossa, koska palvelun [käyttöehdot](https://operations.osmfoundation.org/policies/nominatim/) edellyttävät, että hakija tunnistetaan sivun osoitteesta; omalta koneelta avattu tiedosto ei lähetä osoitetta.

## Ominaisuudet

- Geokoodaus kolmesta avoimesta lähdeaineistosta: MML:n nykyinen paikannimirekisteri (PNR), Kotuksen Nimiarkisto vanhalla pitäjäjaolla (NA) ja luovutetun Karjalan karttanimet (KK) – kaikki Nimisampo-palvelun kautta. Lisäksi katuosoitteiden ja ulkomaisten paikkojen haku OpenStreetMapista (OSM, vain verkkoversiossa).
- Haku tukee jokerimerkkejä (`*`, `?`), sumeaa hakua (`~1` epävarmoihin kirjoitusasuihin) ja moniosaisia nimiä lainausmerkeissä.
- **Aluehaku:** yhdellä painalluksella kaikki paikannimet kartalla näkyvältä alueelta – tehokas tapa löytää kotikylän vanhat pelto-, mäki- ja torpannimet Nimiarkistosta.
- Henkilöiden elämänkulku kartalle: tapahtumat (syntymä, kaste, asuinpaikka, avioliitto, kuolinpaikka, hautapaikka) värikoodattuina merkkeinä ja haluttaessa saman henkilön paikat nuolin yhdistettyinä aikajärjestyksessä (reittipiirto kytketään päälle valintaruudusta).
- Sisäänrakennettu pitäjä→seuraajakunta-taulukko: vanhan pitäjän nimi täsmäytetään automaattisesti nykykuntaan (esim. Valkeala→Kouvola), ja luovutetun alueen pitäjistä opastetaan käyttämään KK-aineistoa.
- Aineiston syöttö lomakkeella, liitettynä tekstinä tai CSV-tiedostona (otsikkorivi tunnistetaan ja sarakkeet kohdistetaan otsikoiden mukaan). Jos CSV:ssä on valmiit koordinaatit, ne otetaan käyttöön suoraan eikä paikkoja haeta uudelleen – aiemmin tallennettu tiedosto kelpaa siis pohjaksi ja tulosteisiin sellaisenaan. Käyttöliittymä etenee numeroituina vaiheina: syöttö → haku → tarkistus → projekti → tulosteet, ja kartta pysyy näkyvissä koko ajan.
- **Tarkistustila** osumien hyväksyntään rivi kerrallaan: kartalla näkyy vain käsiteltävän rivin valittu ehdokas, ehdokaslistaa voi suodattaa lähdeaineiston ja pitäjän mukaan, hakusanalla voi hakea lisää ehdokkaita eri nimimuodolla (esim. Selänpää → Suur-Selänpää), ja paikan voi hyväksyä tarkkana, pitäjän tarkkuudella tai merkitä löytymättömäksi.
- Tulosten vienti: paikat ja tapahtumat CSV-taulukoina, GeoJSON karttaohjelmiin, karttakuva PNG:nä sekä **interaktiivinen karttasivu (HTML)** – itsenäinen, zoomattava ja jaettava karttatiedosto, jossa paikkojen tiedot näkyvät hiirellä osoittamalla. Karttasivulla on omat jäsennystyökalut: reittinuolten kytkin, tapahtumaluokkien suodatus, haettava henkilöluettelo monivalinnalla sekä **Rajaa henkilöt** -työkalu, jolla kartalle saa esim. tiettyinä vuosina avioituneiden tietyssä pitäjässä syntyneiden syntymäpaikat (kaksi yhdistettävää ehtoa: tapahtumalaji + vuosiväli + pitäjä/kylä).
- Projektin tallennus ja avaus JSON-tiedostona: yksi suku = yksi projektitiedosto; haetut koordinaatit ja tehdyt valinnat säilyvät, ja ohjelma huomauttaa tallentamattomista muutoksista. Projekteja voi myös yhdistää: avattava projekti liitetään haluttaessa nykyiseen aineistoon, ja saman paikan osumat eri lähteistä yhdistyvät.
- Historialliset taustakartat (Senaatin kartasto, Karjalan kartat) kartan tasovalikosta.

## Pikaohje

Kirjoita lomakkeeseen paikka – pitäjä ja kylä, talo tai osoite – ja paina **Lisää aineistoon**. Paina sitten **Hae koordinaatit**: ohjelma hakee koordinaatit ja merkitsee paikat kartalle. Henkilön, tapahtuman ja päivämäärän voi lisätä halutessaan. Jos osumia on useita, valitse oikea Tarkista ja korjaa -listan pudotusvalikosta – valinta näkyy heti kartalla. Tallenna työsi **Tallenna projekti** -painikkeella ja jatka myöhemmin **Avaa projekti** -painikkeella.

Tarkempi käyttöohje: [kayttoohje.html](kayttoohje.html) (verkossa) / [kayttoohje.md](kayttoohje.md).

## Tiedostot

Ohjelmaan kuuluu kaksi tiedostoa: `index.html` sisältää koko ohjelman (lomakkeen, kartan ja tulostaulukon) ja `kayttoohje.html` käyttöohjeen. Tiedostot tulee sijoittaa samaan hakemistoon, jotta ohjelman käyttöohjelinkki toimii.

## Aineistolähteet ja lisenssit

Paikannimet: Maanmittauslaitoksen paikannimirekisteri ja Karjalan karttanimet sekä Kotuksen Nimiarkisto (kaikki CC BY 4.0) [Nimisampo](https://nimisampo.fi)-palvelun kautta (Aalto-yliopisto, Helsingin yliopisto, Kotus). Osoitehaku: © [OpenStreetMapin tekijät](https://www.openstreetmap.org/copyright), Nominatim-palvelu (ODbL). Pitäjätaulukko: Wikipedia, Luettelo Suomen entisistä kunnista (CC BY-SA). Karttapohjat: © OpenStreetMapin tekijät; historialliset kartat MapWarper-palvelusta (mapwarper.onki.fi). Kirjastot: Leaflet, proj4js ja dom-to-image (avoin lähdekoodi). Käytä hakuja kohtuullisesti – kyseessä ovat julkiset palvelut.

## Tekijä ja lisenssi

Tekijä: Jari Aro. Lisenssi: [GPL-3.0](LICENSE).
