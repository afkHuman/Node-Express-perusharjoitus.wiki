# Alkutoimet
Asennetaan node.js-ympäristö, jollei sitä ole koneessa ennestään. Lataus tapahtuu osoitteesta: https://nodejs.org/en. Visual Studio Codeen voi lisätä Node-projekteja varten **npm Intellisense**-laajennuksen, joka helpottaa komentojen kirjoittamista. Projektia varten luodaan repositorio Githubiin. Repositoioon luodaan **gitignore**-tiedosto, jonka malliksi valitaan Node.

Kun repositorio on kloonattu paikalliselle koneelle, luodaan `package.json`-tiedosto, joka sisältää sovelluksen persutiedot ja listaa asennetut kirjastot. Luonti tapahtuu komennolla `npm init` Esimerkkisovelus tallennetaan nimellä `app.js` ja sitä varten asennetaan **express**- ja **express-handlebar**-kirjastot:

`npm install express`

`npm install express-handlebar`

Jotta palvelinta ei tarvitse jatkuvasti käynnistää koodimuutoksten jälkeen voi asentaa **nodemon**-sovelluksen komennolla `npm install nodemon`. Tarvittaessa komennon perään voi listä argumentrin `-g` jolloin laajennus on käytettävissä kaikissa Node-projekteissa.