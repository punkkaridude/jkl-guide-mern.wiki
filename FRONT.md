# FRONTEND-toimenpiteet pähkinänkuoressa

#### KOMPONENTIT (Components)
#### **home.jsx**

Home.jsx toimii landing pagena, josta sovelluksen käyttö alkaa. Animoitu SVG-muotoinen JklGuideLogo toistuu sekä landerissä että rekisteröinti- ja sisäänkirjautumissivulla. Otsikko ja sisään feidaavat buttonit on animoitu käyttäen react-spring -paketin tarjoamaa animaatiomahdollisuutta. Käytössä on react-router-dom -paketti, jonka kautta elementtien linkkiviittaukset on helppo tehdä käyttäen vain < Link to="/X" > -tagia. Sekä react-springiä että react-router-domia käytetään laajasti läpi sovelluksen useissa eri komponenteissa, joten tätä ominaisuutta ei avata enää uudelleen myöhemmissä raportin osissa.

#### **login.jsx**

Login-sivu toimii käyttäjän autentikoinnissa AuthService.jsx:n kanssa. Kirjautumispainiketta painettaessa OnLogin()-funktio välittää kirjautumistiedot AuthServicen login-metodille, joka tarkistaa passportin avulla, täsmäävätkö annetut kirjautumistiedot tietokannassa oleviin parametreihin. Login-sivulla tapahtuva kirjautumistoiminta määrittelee myös sen, mitkä reitit käyttäjälle näkyvät kirjautumisen jälkeen. 


#### **register.jsx**

Myös rekisteröintisivu hyödyntää aiemmin mainittua AuthService-palvelua käyttäjän todentamiseen. Annetut tiedot välitetään AuthServicen register-metodille, joka lähettää ne tietokantaan POST-metodina. Jokainen uusi käyttäjä määritellään automaattisesti rooliltaan peruskäyttäjäksi. Rekisteröintisivu myös tarkistaa tietojen lähetyksen yhteydessä, matchaavatko annetut salasanat toisiinsa. 


#### **nav.jsx**

Kotinäkymän jälkeen aukeava sovelluksen pääleiska on varsin staattinen, sillä sekä navbar että footer pysyvät miltei muuttumattomina sovelluksen käytön aikana. Miltei ainoa käyttäjälle asti näkyvä komponentin sisäinen muutos on, kun navbarin otsikoksi välitetään selattavan sivun nimi {props.sitename} -viittauksen avulla. Myös kirjautuneen käyttäjän tunnus näkyy palkissa user.username -viittauksen kautta. 

Navikomponenttiin on määritelty erilaisten CSS-nätitysten lisäksi kiinteät, sovelluksen sisäiset navigaatiopainikkeet, käyttäjäpainikkeesta aukeava dropdown-menu sekä sisään- ja uloskirjautumiseen liittyvä yhteys AuthServiceen. AuthServicen kautta määritellään kirjautuneen sekä kirjautumattoman käyttäjän näkymät, sillä kirjautumattoman käyttäjän navbar on selkeästi rajoitetumpi kuin kirjautuneen käyttäjän. 

#### **mapapp.jsx**

Mapapp-komponentti perustuu hyvin laajasti ReactMapGL-pakettiin, johon on sisäänrakennettu miltei kaikki se, mitä karttaelementin rakentamiseen tarvitaan. Karttaelementtiin on sidottu myös erillinen hakupalkki, jonka kautta voidaan hakea tietokantaan lisättyä dataa getResults()-metodin avulla. Tämä haettu data toistetaan kartalla markkereina, joita klikkaamalla aukeaa erillinen pop-up-ikkuna kohteen tiedoista. Popupin sisältä löytyvällä sydänpainikkeella kohde voidaan lisätä suosikkeihin favorite-komponentin avulla.

#### **add-favorite.jsx**

Suosikkien lisäyksessä on hyödynnetty FontAwesome-kirjaston tarjoamia SVG-ikoneita, jotta sydänikonin kanssa puljaaminen olisi mahdollisimman yksinkertaista. Ikonille on alustettu kaksi erillistä tyyliä, isFavorite ja notFavorited, joiden perusteella sydän muuttuu joko harmaaksi tai punaiseksi sen staten perusteella. Data välitetään postFavorite()-klikkieventillä eteenpäin siten, että suosikkibjekti lisätään käyttäjän ID:n mukana tietokannan suosikki-collectioniin. Sydänikonia uudelleen klikkaamalla objekti poistuu tietokannasta.


#### **footer.jsx**

Footerissa ei ole juurikaan nähtävää, joskin tässä osassa sivua React-komponenttien käytön yksinkertaisuus on esitelty mainiosti. Importissa on tuotu jokainen SVG-ikoni erillisenä, nimettynä komponenttina kuvakirjastosta ja näihin on jäljempänä viitattu vain < Komponentin nimi /> -tagilla. Simple!

