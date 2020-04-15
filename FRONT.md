# FRONTEND-toimenpiteet pähkinänkuoressa

#### KOMPONENTIT (Components)
* **nav.jsx**

Kotinäkymän jälkeen aukeava sovelluksen pääleiska on varsin staattinen, sillä sekä navbar että footer pysyvät miltei muuttumattomina sovelluksen käytön aikana. Miltei ainoa käyttäjälle asti näkyvä komponentin sisäinen muutos on, kun navbarin otsikoksi välitetään selattavan sivun nimi {props.sitename}-viittauksen avulla. 

Navikomponenttiin on määritelty erilaisten CSS-nätitysten lisäksi kiinteät, sovelluksen sisäiset navigaatiopainikkeet, käyttäjäpainikkeesta aukeava dropdown-menu sekä sisään- ja uloskirjautumiseen liittyvä yhteys AuthServiceen. AuthServicen kautta määritellään kirjautuneen sekä kirjautumattoman käyttäjän näkymät, sillä kirjautumattoman käyttäjän navbar on selkeästi rajoitetumpi kuin kirjautuneen käyttäjän. 

* **mapapp.jsx**

* **footer.jsx**

* **home.jsx**

* **login.jsx**

* **register.jsx**

* **add-favorite.jsx**

#### PALVELUT (Services)
loreem loreem

#### SERVERI JA PASSPORT
Loreem loreem
