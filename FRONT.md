# FRONTEND-toimenpiteet pähkinänkuoressa

#### KOMPONENTIT (Components)
* **home.jsx**

Home.jsx toimii landing pagena, josta sovelluksen käyttö alkaa. Animoitu SVG-muotoinen JklGuideLogo toistuu sekä landerissä että rekisteröinti- ja sisäänkirjautumissivulla. Otsikko ja sisään feidaavat buttonit on animoitu käyttäen react-spring -paketin tarjoamaa animaatiomahdollisuutta. Käytössä on react-router-dom -paketti, jonka kautta elementtien linkkiviittaukset on helppo tehdä käyttäen vain < Link to="/X" > -tagia. Sekä react-springiä että react-router-domia käytetään laajasti läpi sovelluksen useissa eri komponenteissa, joten tätä ominaisuutta ei avata enää uudelleen myöhemmissä raportin osissa.

* **login.jsx**



* **register.jsx**



* **nav.jsx**

Kotinäkymän jälkeen aukeava sovelluksen pääleiska on varsin staattinen, sillä sekä navbar että footer pysyvät miltei muuttumattomina sovelluksen käytön aikana. Miltei ainoa käyttäjälle asti näkyvä komponentin sisäinen muutos on, kun navbarin otsikoksi välitetään selattavan sivun nimi {props.sitename} -viittauksen avulla. Myös kirjautuneen käyttäjän tunnus näkyy palkissa user.username -viittauksen kautta. 

Navikomponenttiin on määritelty erilaisten CSS-nätitysten lisäksi kiinteät, sovelluksen sisäiset navigaatiopainikkeet, käyttäjäpainikkeesta aukeava dropdown-menu sekä sisään- ja uloskirjautumiseen liittyvä yhteys AuthServiceen. AuthServicen kautta määritellään kirjautuneen sekä kirjautumattoman käyttäjän näkymät, sillä kirjautumattoman käyttäjän navbar on selkeästi rajoitetumpi kuin kirjautuneen käyttäjän. 

* **mapapp.jsx**

* **footer.jsx**

Footerissa ei ole juurikaan nähtävää, joskin tässä osassa sivua React-komponenttien käytön yksinkertaisuus on esitelty mainiosti. Importissa on tuotu jokainen SVG-ikoni erillisenä, nimettynä komponenttina kuvakirjastosta ja näihin on jäljempänä viitattu vain < Komponentin nimi /> -tagilla. Simple!

* **add-favorite.jsx**

#### PALVELUT (Services)
loreem loreem

#### SERVERI JA PASSPORT
Loreem loreem
