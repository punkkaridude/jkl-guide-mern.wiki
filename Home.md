# JKL-GUIDE - Web-projekti 2

<img src="https://student.labranet.jamk.fi/~M1921/webohjelm/kartta/kompassi_web.png"  width="160">

_JKL-Guide on keväällä 2020 toteutettu React-pohjainen web-sovellus, joka käyttää laajalla skaalalalla erilaisia asiakas- ja palvelinpään tekniikoita. Tekemämme sovellus on oleellinen osa Web-projekti 2 -opintojaksoa (TTMSS0700) ja tätä sovellusta on valmisteltu jo syksyllä 2019 Web-palvelun määrittely ja suunnittelu -opintojaksolla (TTMS0600). Kevään opintojakson vastaavana opettajana toimii Ari Rantala. Projektityöryhmään kuuluvat TTV18S2 -ryhmän opiskelijat Kristian Jeskanen, Iina Kolari sekä Veeti Viinikka. Sovelluksen työstö aloitettiin 3.3.2020 ja se esiteltiin raportteineen 21.4.2020._

## Sovelluksen toiminnallinen kuvaus
JKL-guiden perustoiminta perustuu vahvasti karttakomponentin ympärille. Tiivistetysti sovelluksen tarkoituksena on, että jyväskyläläisiä kohteita voi etsiä hakusanalla ja tulostaa hakutulokset markkereina karttakomponenttiin. Sovellus toimii rajoitetusti ilman kirjautumista näyttäen lähinnä karttakomponentin ja FAQ-osion, mutta sisäänkirjautuneella peruskäyttäjällä on käytössään suurempi skaala toimintoja. Kirjautuneella käyttäjällä on esimerkiksi mahdollisuus lisätä kohteita omiin suosikkeihin ja käyttäjä myös ehdottaa uusia kohteita lisättäväksi palveluun. Peruskäyttäjän on mahdollista muokata myös omia käyttäjätietojaan suoraan käyttöliittymästä käsin.

Erilliselle adminkäyttäjälle lisättiin perustoimintojen lisäksi muutamia hallinnollisia työkaluja. NÄISTÄ KUVAUS TÄHÄN

## MERN-stack
Päätimme vähäisestä kokemuksesta huolimatta rakentaa sovelluksemme MERN-Stackin avulla. MERN se on nykypäivän sovelluskehityksen kentällä yksi käytetyimmistä sovelluspinoista, joten siihen tutustuminen on ammattitaitomme kannalta hyödyllistä. Tämä paljon puhuttu MERN-stack on siis on JavaScript-pohjainen fullstack-"pino" joka käsittää neljä eri päätekniikkaa ja niihin yhteensopivia ulkoisia lisäosia. Lisäosiin on rakenneltu valmiita toiminnallisuuksia, joita voidaan käyttää sovelluksessa NPM (Node Packet Manager) -kirjastojen kautta. Käyttämiämme NPM-työkaluja esitellään myöhemmin tässä raportissa, mutta aluksi esittelemme MERNin neljä päätekniikkaa.

#### **MONGODB**
MongoDB on avoimeen lähdekoodiin perustuva NoSQL-tietokantaohjelma, jossa annettua tietoa käsitellään objekteina, eikä relaatiotietokannoista tuttuina taulukkoina. MongoDB:ssä tietorakenteiden muuttaminen jälkikäteen on siis objektirakenteen takia helpompaa kuin relaatiotietokannoissa. MongoDB on myös yhteensopiva oliopohjaisten ohjelmointikielten kanssa. Tässä sovelluksessa MongoDB-tietokantaan talletettiin käyttäjätietoja, kirjautumissessioita, kartalla näkyviä palveluita, käyttäjän lisäämiä suosikkeja sekä myös FAQ-sivulle sisällytettyjä kysymyksiä.

#### **EXPRESS**

#### **REACT.JS**

#### **NODE.JS**
Node.js on avoimeen lähdekoodiin perustuva ympäristö, jonka avulla JavaScript-koodia voidaan suorittaa suoraan palvelimella ilman erillistä selaimeen upotettua JavaScript-moottoria. Nodeen sisältyy myös laaja NPM-paketinhallinta, joka sisältää valtavan valikoiman erilaisia snippettejä ja apuvälineitä koodaamisen yksinkertaistamiseksi. Noden palvelinta varten kyhäsimme oman server.js -tiedoston johon on määritelty esimerkiksi sovelluksen sisäisiä reittejä, mitä porttia kehitysserveri käyttää ja yhteys luomaamme MongoDB-tietokantaan. 


## Tärkeimpiä NPM-paketteja
* React
* React-map-gl
* Bootstrap
* Express
* Mongoose
* Passport
* Axios
* Cookie parser
* Spring
* ForumSmall

## Apuohjelmia ja muuta toimintaa tukevaa 
* GitHubin repo
* Digital Ocean
* Firebase
* MongoDB Compass
* Insomnia

## Pohdintaa ryhmätyöstä
* [Päiväkirja](https://github.com/punkkaridude/jkl-guide-mern/blob/master/diary.md)



