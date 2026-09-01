Sukupaikat kartalle

Ohjelma hakee paikkojen (kylien, talojen, muiden paikannimien) koordinaatit kolmesta lähdeaineistosta, näyttää ne kartalla ja tallentaa tulokset tiedostoon. Ohjelma on tehty erityisesti sukututkijoiden käyttöön.

Käytä ohjelmaa selaimessa: avaa julkaisuosoite (GitHub Pages https://zygge60.github.io/sukupaikat-kartalle/ ) tai lataa index.html ja kayttoohje.html omalle koneellesi ja kaksoisnapsauta index.html-tiedostoa. Mitään ei tarvitse asentaa, eikä API-avaimia tarvita.

Ominaisuudet
Geokoodaus kolmesta avoimesta lähdeaineistosta: MML:n nykyinen paikannimirekisteri (PNR), Kotuksen Nimiarkisto vanhalla pitäjäjaolla (NA) ja luovutetun Karjalan karttanimet (KK) – kaikki Nimisampo-palvelun kautta. Lisäksi katuosoitteiden ja ulkomaisten paikkojen haku OpenStreetMapista (OSM).
Henkilöiden elämänkulku kartalle: tapahtumat (syntymä, kaste, asuinpaikka, avioliitto, kuolinpaikka, hautapaikka) värikoodattuina merkkeinä ja saman henkilön paikat nuolin yhdistettyinä aikajärjestyksessä.
Sisäänrakennettu pitäjä→seuraajakunta-taulukko: vanhan pitäjän nimi täsmäytetään automaattisesti nykykuntaan (esim. Valkeala→Kouvola), ja luovutetun alueen pitäjistä opastetaan käyttämään KK-aineistoa.
Aineiston syöttö lomakkeella, liitettynä tekstinä tai CSV-tiedostona (otsikkorivi tunnistetaan ja sarakkeet kohdistetaan otsikoiden mukaan).
Tulosten vienti: paikat ja tapahtumat CSV-taulukoina, GeoJSON karttaohjelmiin, karttakuva PNG:nä sekä projektin tallennus ja avaus JSON-tiedostona.
Historialliset taustakartat (Senaatin kartasto, Karjalan kartat) kartan tasovalikosta.
Pikaohje

Kirjoita taulukkoon paikka – pitäjä ja kylä, talo tai osoite – ja paina Hae koordinaatit: ohjelma hakee koordinaatit ja merkitsee paikan kartalle. Henkilön, tapahtuman ja päivämäärän voi lisätä halutessaan, jolloin saman henkilön paikat yhdistetään nuolin. Jos osumia on useita, valitse oikea tulostaulukon pudotusvalikosta. Tallenna työsi Tallenna projekti -painikkeella ja jatka myöhemmin Avaa projekti -painikkeella.

Tarkempi käyttöohje: kayttoohje.html (verkossa) / kayttoohje.md.

Tiedostot

Ohjelmaan kuuluu kaksi tiedostoa: index.html sisältää koko ohjelman (lomakkeen, kartan ja tulostaulukon) ja kayttoohje.html käyttöohjeen. Tiedostot tulee sijoittaa samaan hakemistoon, jotta ohjelman käyttöohjelinkki toimii.

Aineistolähteet ja lisenssit

Paikannimet: Maanmittauslaitoksen paikannimirekisteri ja Karjalan karttanimet sekä Kotuksen Nimiarkisto (kaikki CC BY 4.0) Nimisampo-palvelun kautta (Aalto-yliopisto, Helsingin yliopisto, Kotus). Osoitehaku: © OpenStreetMapin tekijät, Nominatim-palvelu (ODbL). Pitäjätaulukko: Wikipedia, Luettelo Suomen entisistä kunnista (CC BY-SA). Karttapohjat: © OpenStreetMapin tekijät; historialliset kartat MapWarper-palvelusta (mapwarper.onki.fi). Kirjastot: Leaflet, proj4js ja dom-to-image (avoin lähdekoodi). Käytä hakuja kohtuullisesti – kyseessä ovat julkiset palvelut.

