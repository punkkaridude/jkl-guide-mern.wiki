# JKL-GUIDE - Web-projekti 2

<img src="https://student.labranet.jamk.fi/~M1921/webohjelm/kartta/kompassi_web.png"  width="160">

_JKL-Guide on keväällä 2020 toteutettu MERN-stack web-sovellus, joka käyttää laajalla skaalalalla erilaisia asiakas- ja palvelinpään tekniikoita. Tekemämme sovellus on oleellinen osa Web-projekti 2 -opintojaksoa (TTMSS0700) ja tätä sovellusta on valmisteltu jo syksyllä 2019 Web-palvelun määrittely ja suunnittelu -opintojaksolla (TTMS0600). Kevään opintojakson vastaavana opettajana toimii Ari Rantala. Projektityöryhmään kuuluvat TTV18S2 -ryhmän opiskelijat Kristian Jeskanen, Iina Kolari sekä Veeti Viinikka. Sovelluksen työstö aloitettiin 3.3.2020 ja se esiteltiin raportteineen 21.4.2020._

***

## Sovelluksen toiminnallinen kuvaus
JKL-guiden perustoiminta perustuu vahvasti karttakomponentin ympärille. Tiivistetysti sovelluksen tarkoituksena on, että jyväskyläläisiä kohteita voi etsiä hakusanalla ja tulostaa hakutulokset markkereina karttakomponenttiin. Sovellus toimii rajoitetusti ilman kirjautumista näyttäen lähinnä karttakomponentin ja FAQ-osion, mutta sisäänkirjautuneella peruskäyttäjällä on käytössään suurempi skaala toimintoja. Kirjautuneella käyttäjällä on esimerkiksi mahdollisuus lisätä kohteita omiin suosikkeihin ja käyttäjä myös ehdottaa uusia kohteita lisättäväksi palveluun. Peruskäyttäjän on mahdollista muokata myös omia käyttäjätietojaan suoraan käyttöliittymästä käsin. Loimme myös erillisen roolin Admin-käyttäjälle, jolla on omasta käyttöliittymästään pääsy hallintasivulle. Admin toolissa tuli lopulta näkymään vain lista kaikista palveluun lisätyistä käyttäjistä rooleineen sekä listaus kaikista palveluun lisätyistä kohteista. Admin tooliin on myöhemmässä vaiheessa mahdollista lisätä toiminnallisuutta esimerkiksi lisätyn datan poistamiseksi suoraan UI:stä käsin, mutta tähän aikamme ei tällä kertaa riittänyt.

***

## MERN-stack
Päätimme vähäisestä kokemuksesta huolimatta rakentaa sovelluksemme MERN-Stackin avulla. MERN se on nykypäivän sovelluskehityksen kentällä yksi käytetyimmistä sovelluspinoista, joten siihen tutustuminen on ammattitaitomme kannalta hyödyllistä. Tämä paljon puhuttu MERN-stack on siis on JavaScript-pohjainen fullstack-"pino" joka käsittää neljä eri päätekniikkaa ja niihin yhteensopivia ulkoisia lisäosia. Lisäosiin on rakenneltu valmiita toiminnallisuuksia, joita voidaan käyttää sovelluksessa NPM (Node Packet Manager) -kirjastojen kautta. Käyttämiämme NPM-työkaluja esitellään myöhemmin tässä raportissa, mutta aluksi esittelemme MERNin neljä päätekniikkaa.

#### **MONGODB**
MongoDB on avoimeen lähdekoodiin perustuva NoSQL-tietokantaohjelma, jossa annettua tietoa käsitellään objekteina, eikä relaatiotietokannoista tuttuina taulukkoina. MongoDB:ssä tietorakenteiden muuttaminen jälkikäteen on siis objektirakenteen takia helpompaa kuin relaatiotietokannoissa. MongoDB on myös yhteensopiva oliopohjaisten ohjelmointikielten kanssa. Tässä sovelluksessa MongoDB-tietokantaan talletettiin käyttäjätietoja, kirjautumissessioita, kartalla näkyviä palveluita, käyttäjän lisäämiä suosikkeja sekä myös FAQ-sivulle sisällytettyjä kysymyksiä.

#### **EXPRESS**
Express on nopeaksi ja kevyeksi kehuttu Node.js:n serveri-frameworkki joka on suunniteltu single- multi- ja hybdrid-page -web-applikaatioille ja mobiilisovelluksille. Se mahdollistaa backend-funktioiden toimivuuden sovelluksessa, mutta mahdollistaa kuitenkin myös perinteisten Node.js-ominaisuuksien käytön niiden ohella. Expressiin voidaan liittää useita apuohjelmia ja väliohjelmia, omassa sovelluksessamme esimerkiksi Passport-autentikointi kulkee käsi kädessä Expressin kanssa.

#### **REACT.JS**

React.js on Facebookin kehittäjien toteuttama ja ylläpitämä JavaScript-kirjasto, joka toimii pohjana web-käyttöliittymissä ja myös sille on tarjolla useita erilaisia sovelluskirjastoja. React-käyttöliittymä perustuu sisäiseen DOM-puuhun ja erillisiin sovelluksen komponentteihin, joista jokainen komponentti renderöi itsensä näkyville tarvittaessa. Reactin nopeus perustuu siihen, että DOM-puusta muutetaan vaan tarvittavia osia kerrallaan, eikä kokonaista sivulatausta tarvitse tehdä ellei sitä erikseen tarvita. Yleisenä kielenä Reactin rakentelussa käytetään JSX:ää, jolla komponentit useimmiten kirjoitetaan. JSX:n syntaksi on hyvin samankaltainen kuin puhtaassa JavaScriptissä. 

#### **NODE.JS**
Node.js on avoimeen lähdekoodiin perustuva ohjelmistoalusta, jolla voidaan rakentaa skaalautuvia verkkosovelluksia. Noden avulla JavaScript-koodia voidaan suorittaa suoraan palvelimella ilman erillistä selaimeen upotettua JavaScript-moottoria. Nodeen sisältyy myös laaja NPM-paketinhallinta, joka sisältää valtavan valikoiman erilaisia snippettejä ja apuvälineitä koodaamisen yksinkertaistamiseksi. Noden palvelinta varten kyhäsimme oman server.js -tiedoston johon on määritelty esimerkiksi sovelluksen sisäisiä reittejä, mitä porttia kehitysserveri käyttää ja yhteys luomaamme MongoDB-tietokantaan. 

***

## Tärkeimpiä NPM-paketteja
#### **React ja react-dom**

React-pakettia käytetään react-komponenttien määrittelemisessä. Tämän lisäksi asennettu react-dom hallitsee verkkosivulla näkyviä DOM-elementtejä.
#### **React-map-gl**

Tätä pakettia käytetään sivuston MapBox-karttaelementin näyttämisessä.
#### **Bootstrap**

Fronttipään tyylimäärittelyt on tehty pääasiallisesti Bootstrapin avulla.
#### **Express**

Expressiä käytetään serveri-frameworkina.
#### **Mongoose**

Mongoosen avulla otetaan yhteys MongoDB-tietokantaan jotta siellä olevaa dataa voidaan mallintaa sovellukseen.
#### **Bcrypt**

BCryptin avulla annettuja salasanoja voidaan kääntää hashattuun, turvalliseen muotoon jotta ne eivät näy edes tietokannassa salaamattomana.
#### **Passport**

Passport on Expressin kanssa yhteensopiva autentikointityökalu, jolla voi suojata sovelluksen reittejä kirjautumattomilta käyttäjiltä.
#### **Axios**

Tällä työkalulla hallitaan HTTP-pyyntöjä ja haetaan dataa tietokannasta.
#### **Spring**

Spring on animaatiokirjasto, jonka avulla käyttöliittymän elementtien pienet animaatiot määriteltiin.

***

## Apuohjelmia ja muuta toimintaa tukevaa 
#### **Discord**

Hoidimme poikkeuksellisen koronatilanteen vuoksi koko projektin täysin etänä. Kokoonnuimme useita kertoja viikossa Discordiin voice chattiin pitämään palaveria ja tekemään projektitöitä yhdessä. Myös neuvojen jakaminen onnistui näin reaaliajassa ja hyödynsimme paljon myös näytönjako-ominaisuutta. Sovitut ajat Discord-kokoontumisiin auttoivat myös pysymään ruodussa projektin edistämisen kanssa.
#### **MS Teams**

Teamsia ja siellä olevaa "Web-projekti 2"-tiimiä hyödynnettiin projektin aikana palaveriaikojen ulkopuolisista asioista tiedottamiseen ja tuntikirjanpitoon. Tapasimme ilmoittaa Teamssissa myös mahdollisista sairaspoissaoloista ja tallettaa hyödyllisiä linkkejä kanavalta löytyvään chattiin.
#### **GitHubin repo**

Talletimme kaiken työhön liittyvän koodin sekä dokumentaation Kristianin GitHubiin, jotta versionhallinta olisi ajantasaista ja koodi muokattavissa useammalta koneelta yhtäaikaa. Tämä projekti olikin oivallinen tapa tuoda varmuutta omiin Git-taitoihin ja päästä käyttämään ympäristöä ns. oikeassa projektityöskentelyssä
#### **MongoDB Compass**

MongoDB Compass on oivallinen työkalu Puttyn avulla luomamme tietokannan tarkasteluun ja sen sisältävien tietojen reaaliaikaiseen muokkaukseen. MongoDB Compassilla pystyimme myös nopeasti demottamaan sivulla olevia toimintoja esim. käyttäjän ja palveluitten lisäyksen osalta, sillä onnistuneesti lisätty data tuli Compassiin näkyviin heti kun toiminto oli tehty. Myös dataan lipsahtaneitten kirjoitusvirheitten korjaaminen tätä kautta oli nopeaa!
#### **Digital Ocean**

Pystytimme projektin aluksi palvelimen DigitalOceaniin tietokannan säilyttämistä varten ja loimme sen käyttöä varten myös private keyn, jotta autentikointi onnistuisi sen avulla. Loimme Digital Oceaniin myös kullekin henkilökohtaiset käyttäjätunnukset ja salasanat. Digital Oceanin turvallisuuden kanssa meinasi olla pientä häikkää ja saimme useampaankin kertaan tietoa siitä, että palvelintamme olisi käytetty epäilyttävään toimintaan. Lopulta suojasimme tietokantaa ottamalla myös palomuuri käyttöön.
#### **Insomnia**
Ennen varsinaisten datan lisäyskomponenttien toimimista koetimme myös lisätä dataa tietokantaan JSON-muodossa Insomnian avulla. Tämä tietokannassa näkyvä data oli tärkeää sivun komponenttien yleisen conffailun kanssa, sillä esim. popupeja luodessa oli hyvä saada edes jotain testitietoja näkyville suoraan tietokannasta. 
#### **Heroku**
Sovelluksemme julkaistiin Herokussa. Heroku on pilvessä toimiva, useita eri ohjelmointikieliä tukeva niin kutsuttu polyglot-alusta, joka sisältää myös useita ominaisuuksia jotka tukevat ohjelmien devaamista. Sovelluksellemme generoitiin uniikki domain osoitteeseen http://https://jklguide.herokuapp.com/.

***

## Pohdintaa projektista

#### Ajankäyttö ja tekemisen dokumentointi
Aikaa projektin toteuttamiseen alusta loppuun kului 3.3.-21.4. välisenä aikana melkein 300 tuntia. Kristian tykitteli työn parissa lähemmäs 125 tuntia, Iinalla tunnit ylittivät 100 tuntia ja Veetilläkin vaadittu 81 tunnin rajapyykki ylittyi reippaasti lopullisen tuntimäärän ollen yli 88 tuntia. Tarkempi erittely projektiin käytetyistä resursseista löytyy [täältä](https://teams.microsoft.com/_#/xlsx/viewer/teams/https:~2F~2Fjamkstudent.sharepoint.com~2Fsites~2FVeetijaosagootit-Web-projekti2~2FShared%20Documents~2FWeb-projekti%202~2Fresurssit-projekti2.xlsx?).

Erittelimme myös tarkemmin päiväkohtaista projektin edistymistä Gitin päiväkirjaan, joka löytyy [täältä](https://github.com/punkkaridude/jkl-guide-mern/blob/master/diary.md). Kommentoimme myös ohjelmakoodia ajantasaisesti projektin edetessä. Muu projektin dokumentointi suoritettiin tässä nimenomaisessa Gitin wiki-osiossa.

#### Suuria ongelmatilanteita
Projektin edetessä vastaan tuli jos jonkinlaista ongelmaa, jouduimme esimerkiksi vaihtamaan karttasovelluksemmekin pohjaa kokonaan. Heroku-palvelua käyttäessämme julkaisun yhteydessä ilmeni myös ongelmia, joita ei ollut huomattu ennen julkaisua. Yrittäessämme poistaa tai lisätä tietoa tietokannassa, palvelu onnistui lisäämään tai poistamaan tietokannasta tietoa, mutta tämän jälkeen näytti joko virhettä "Cannot get /JKL-Guide" tai JSON-tiedoston sisältöä.
Lisäsimme uudelleenohjauksen server.js-tiedostoon reittien jälkeen, joka mahdollisti sivun päivittämisen jälkeen tapahtuvan uudelleenohjauksen takaisin Reactin index.html:ään. Ongelma johtui siis siitä, että palvelin yritti hakea /JKL-Guiden sisältä uutta "JKL-Guide"-sijaintia, jota ei siellä siis ole.

Huomasimme myös suosikit-ominaisuudessamme ongelman, suosikkeja lisätessä tietokannassamme oli vain yksi taulukko suosikeille. Tämän vuoksi tietyn suosikin pystyi lisäämään vain yhdelle käyttäjälle. Korjasimme tämän tekemällä jokaiselle käyttäjälle oman suosikit-taulukon. 

#### Kommunikointi 
Mielestämme kommunikointi projektin aikana sujui vallitsevasta koronatilanteesta huolimatta hyvin. Vaikka emme pystyneet tapaamaan toisiamme projektin tiimoilta kertaakaan, sovimme joka viikolle vähintään kaksi päivää, jolloin toimimme projektin äärellä yhteisesti Discordin kautta. Projektin lähestyessä loppuaan tihensimme viimeisellä viikolla tapaamisten määrää useampaan kertaan viikossa. Myös MS teams toimi hyvin ajantasaisena välineenä esimerkiksi siinä, jos tapaamisten aikatauluista oli tarvetta sopia tai projektitapaamisten ulkopuolella ilmeni kysymyksiä projektista. Myös omalla ajalla tehdyistä toimenpiteistä on pidetty tiimiä ajan tasalla mahdollisimman tarkasti, jotta jokainen tiimin jäsen tietäisi missä mennään ja mitä on tehty. Myös edellämainittu dokumentointi on ollut tärkeä osa kommunikaatiota. 

#### Työn jakautuminen
Projektin päällikkönä toimi Kristian. Kristianilla oli selkeä ajatus siitä, mitä tehdään, millä tavalla ja miksi tehdään. Kristianin lähtötaso aiheesta oli vahvempi kuin Iinan ja Veetin (react-osaaminen oli täysin keltanokkatasolla), joten otimme projektiin selkeän roolituksen siihen että Kristian toimii työnjohtajana. Iina keskittyi enemmän front endiin ja kirjalliseen ulosantiin, Veeti back endiin ja Kristian toimi fullstack-yleismiehenä ja käytti paljon aikaansa myös keltanokkien neuvomiseen ja avustamiseen. Työnjako voi tuntimääriä tarkastellessa näyttää epäreilulta, mutta yleisellä tasolla projektia tehtiin yhdessä jokaisen tiimin jäsenen taitotaso huomioon ottaen.

#### Mitä parannettavaa
Projektia olisi voinut tehdä pienemmissä komponenteissa, jotta jokaisen olisi ollut helpompi saada aikaiseksi toimivia osia projektiin. Isojen kokonaisuuksien hallinta sekoitti välillä päätä turhautumiseen asti. Haukkasimme varsin suuren palan aiemman kurssin suunnitelman pohjalta, mutta lopulta valmiista sovelluksesta putosi pois vain suunniteltu foorumiosio. Aina toki voi parantaa koodin kommentoinnin tarkkuudessa ja koodin yleisessä siisteydessä ja koodien rakenteissa. 

#### Arvosanaehdotukset

Arvioimme koko sovelluksen arvosanalla **5**, sillä se käyttää erilaisia asiakas- ja palvelinpään tekniikoita laajasti. Otimme käyttöön MERN-stackin, jota ei olla käyty varsinaisesti läpi millään opintojaksolla. Tämä antoi haastetta projektiin. Sovelluksen käyttöliittymä näyttää kivalta ja toimii käyttäjälle riittävän hyvin ottaen huomioon sen, miten lyhyt aika projektin tekemiseen oli varattu. 

_Kristian:_

Ehdotamme Kristianille arvosanaa 5.
Kristianilla on harrastuneisuutta aiheeseen ja se näkyi vahvasti koko projektin alusta loppuun. Kristianin arvosanaa vahvistaa myös se, että hän osasi auttaa tiimin jäseniä ratkaisemaan eteen tulleita vaikeuksia.

_Iina ja Veeti:_ 

Ehdotamme Iinalle ja Veetille arvosanaa 4.
Lähtötaso oli huomattavasti matalampi ja monta tekniikkaa täytyi opetella aivan nollasta alkaen. Aikaansaannokset eivät olleet niin suuria ja näyttäviä, mutta molemmat tiimin jäsenet olivat sitkeästi mukana tekemisessä ja oppivat matkan varrella paljon uutta. 


***

