# FRONTEND-toimenpiteet pähkinänkuoressa

#### KOMPONENTIT (Components)
* **nav.jsx**

Kotinäkymän jälkeen aukeava sovelluksen pääleiska on varsin staattinen, sillä sekä navbar että footer pysyvät miltei muuttumattomina sovelluksen käytön aikana. Miltei ainoa käyttäjälle asti näkyvä komponentin sisäinen muutos on, kun navbarin otsikoksi välitetään selattavan sivun nimi {props.sitename}-viittauksen avulla. Myös kirjautuneen käyttäjän tunnus näkyy palkissa user.username -viittauksen kautta. 

Navikomponenttiin on määritelty erilaisten CSS-nätitysten lisäksi kiinteät, sovelluksen sisäiset navigaatiopainikkeet, käyttäjäpainikkeesta aukeava dropdown-menu sekä sisään- ja uloskirjautumiseen liittyvä yhteys AuthServiceen. AuthServicen kautta määritellään kirjautuneen sekä kirjautumattoman käyttäjän näkymät, sillä kirjautumattoman käyttäjän navbar on selkeästi rajoitetumpi kuin kirjautuneen käyttäjän. 

* **mapapp.jsx**

* **footer.jsx**

Footerissa ei ole juurikaan nähtävää, joskin tässä osassa sivua React-komponenttien käytön yksinkertaisuus on esitelty mainiosti. Importissa on tuotu jokainen SVG-ikoni erillisenä, nimettynä komponenttina kuvakirjastosta ja näihin on jäljempänä viitattu vain < Komponentin nimi /> -tagilla. Simple!

* **home.jsx**

* **login.jsx**

* **register.jsx**

* **add-favorite.jsx**

#### PALVELUT (Services)
loreem loreem

#### SERVERI JA PASSPORT
Loreem loreem
