
***

### KOMPONENTIT (Components)

#### **AuthContext.jsx**
Tässä komponentissa on hyödynnetty Reactin omaa createContext()-funktiota, joka luo "kontekstin". Kontekstin tarkoituksena on tiedonsiirto koko komponenttipuun läpi automaattisesti kaikille käyttäjille.
AuthContextilla tarkistamme, onko käyttäjä kirjautunut käyttämällä useEffect()-metodia. 

#### **PrivateRoute.jsx**
Privateroutessa luodaan yksityinen reitti, johon on pääsy vaan AuthContextissa todennetuilla, kirjautuneilla käyttäjillä. Täällä tehdään myös tarkistus siitä, onko käyttäjän rooliksi määritelty tietokannassa "admin" vaiko "user". Jos määritelty reitti vaatii adminoikeuksia, peruskäyttäjä ohjataan automaattisesti etusivulle.

#### **PublicRoute.jsx**
Myös tässä komponentissa hyödynnetään AuthContextissa tapahtuvaa käyttäjän kirjautumistodennusta. PublicRoute on julkinen reitti kirjautumattomille käyttäjille. PublicRoute suojaa myös sitä, ettei kirjautunut käyttäjä pysty navigoitumaan esimerkiksi login- tai rekisteröintisivulle kirjautumatta ensin ulos tunnukseltaan. Myös tässä komponentissa on määritelty uudelleenohjaus etusivulle, jos kirjautunut käyttäjä navigoituu julkisen suojauksen omaaville reiteille.

#### **Authservice.jsx**
AuthService.jsx pitää sisällään käyttäjän autentikointiin liittyvät funktiot, joissa toteutetaan kyselyt autentikointiin liittyen. Service-tiedostossa tavallaan yhdistetään backendissä määritetyt toiminnot frontendin kanssa. Esim. login-funktiossa otetaan parametrina saadut käyttäjätiedot ja lähetetään ne autentikointipalvelimelle.
***

### MALLIT (Models)
Malleissa hyödynnetään Mongoose-npm:ää. Kussakin mallissa tehdään mongoosea varten oma schema, jossa rakennetaan pohja sille, missä muodossa annettu data syötetään tietokantaan. Oikeastaan kaikissa sovelluksemme malleissa (faq.model.js, favorites.model.js, service.model.js, user.model.js) on hyvin samankaltainen rakenne joissa data syötetään pääosin stringeinä ja numeroina, mukana on toki myös muutama boolean ja datekin. 

Isossa osassa malleissa kentän täytön pakollisuuteen on viitattu avainsanalla "required". Tämä määrittää sen, että esimerkiksi rekisteröityneellä käyttäjällä on oltava käyttäjänimi ja salasana. Tietokantaan lähetettävä salasana hashataan bcrypt-npm:n avulla sellaiseen muotoon, ettei se näy edes tietokantaa tarkastellessa kenellekkään plaintext-muodossa. Bcrypt tarkistaa myös sen, että annettu salasana on vahvistettu ilman kirjoitusvirheitä ennen käyttäjän lisäämistä tietokantaan. 

***

### REITIT (Routes)
Backendissä on määritetty routes-kansio, joka sisältää kaikki tarvittavat määrtykset sille kuinka clientin requesteihin vastataan kussakin URL:ssa. Sovelluksessamme on käytössä user-route, joka käsittelee käyttäjän tekemät kyselyt, faq-route, joka käsittelee faq-sivun kyselyt, favorites-route, jonka kautta käsitellään favorite-sivun kyselyt kuten favoriteihin lisääminen ja poistaminen sekä service-route, jossa käsitellään palveluiden kyselyt lisäämisestä ja kaikkien palveluiden näyttämisestä.


***

### Passport ja JWT
Athentikointiin ja istunnonhallintaan käytimme JSON Web Token:ia ja Passport-autentikointi väliohjelmistoa. Käyttäjän kirjautuessa passport tarkastaa onko tietokannassa kyseistä käyttäjää ja onko sen salana validi, jos on se palauttaa käyttäjän tiedot. JWT:n avulla luodaan kirjautuneelle käyttäjälle access_token, joka toimii autentikoinnissa. Käyttäjän tietoja voidaan käyttää aina requesteissa, koska ne löytyvät aina request-headerista.

***
