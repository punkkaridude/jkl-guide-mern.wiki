# BACKEND-toimenpiteet pähkinänkuoressa

#### KOMPONENTIT (Components)

#### **AuthContext.jsx**
Tässä komponentissa on hyödynnetty Reactin omaa createContext()-funktiota, joka luo "kontekstin". Kontekstin tarkoituksena on tiedonsiirto koko komponenttipuun läpi automaattisesti kaikille käyttäjille.
AuthContextilla tarkistamme, onko käyttäjä kirjautunut käyttämällä useEffect()-metodia. 

#### **PrivateRoute.jsx**
Privateroutessa luodaan yksityinen reitti, johon on pääsy vaan AuthContextissa todennetuilla, kirjautuneilla käyttäjillä. Täällä tehdään myös tarkistus siitä, onko käyttäjän rooliksi määritelty tietokannassa "admin" vaiko "user". Jos määritelty reitti vaatii adminoikeuksia, peruskäyttäjä ohjataan automaattisesti etusivulle.

#### **PublicRoute.jsx**

#### **Authservice.jsx**

#### MALLIT (Models)
loreem loreem lorem

#### REITIT (Routes)
loreem loreem


