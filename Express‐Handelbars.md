# Näkymien tuottaminen Express-Handlebars-kirjastolla
Jotta palvelin osaa tuottaa Express-Handlebars-näkymät palvelin on alustettava käyttämään okeita kirjastoja. Seuraavassa koodikatkelmassa on tyypilliset palvelimen asetukset. Esimerkissä sovellus on kirjoitettu tiedostoon `app.js`.

```js
// NODE.JS-POHJAINEN WEB-PALVELIN EXPRESS-KIRJASTOLLA TOTEUTETTUNA
// ===============================================================

// KIRJASTOT
// ---------

const express = require('express');
const {engine} = require('express-handlebars');

// Luodaan palvelin
const app = express();

// Määritellään TCP-portti, jota palvelöin kuuntelee
// Se luetaan ympäristömuuttujasta PORT tai jos sitä ei ole käytetään porttia 8080
const PORT =process.env.PORT || 8080;

// Määritellän polut kansioihin
// Määritellään polku staattisten tiedostojen kansioon
app.use(express.static('public'));

// Määritellään polku sivujen näkymiin
app.set('view', './views');

// Tehdään palvelimen express-asetukset
app.engine('handlebars', engine());
app.set('view engine', 'handlebars');

// Määtirellään URL-reitit

// Käynnistetään palvelin
```

Edellä kuvatun koodin jälkeen kirjoitetaan palvelimen varsinainen ohjelmakoodi, jonk ytimen muodostaa URL-reititys. Viimeisenä rivinä `app.js`-tiedostossa on palvelimen käynnistys ja mahdolliset lokitulostukset.

```js
app.listen(PORT)
console.log('Started server on port', PORT)
```