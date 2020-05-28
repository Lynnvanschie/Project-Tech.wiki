# Technical research

## Templating engine
Als templating engine heb ik [EJS](https://ejs.co/) gekozen. Ik heb ook gekeken naar handlebars. De documentatie van handlebars vond ik verwarrend en niet uitgebreid genoeg. Ik snapte niet echt wat er in de documentatie stond. Bij EJS was dit niet het geval. De documentatie voor EJS vond ik persoonlijk veel duidelijker. De installatie was makkelijk, en er is veel documentatie beschikbaar over de verschillende dingen die je met EJS kan doen. Ook vond ik op het internet los van de EJS documentatie meer video's en artikelen van mensen die EJS gebruiken en uitleg gaven. Dit vind ik heel belangrijk. Ik heb nog nooit met een templating engine gewerkt en wist niet waar ik moest beginnen. Een duidelijke documentatie en veel uitleg is iets wat dan erg belangrijk is. Verder vond ik in de EJS documentatie uitleg over `includes`, en dit kon ik niet vinden bij handlebars. Al met al zijn dat de redenen dat ik voor EJS gekozen heb.

## Packages
Ik heb de package express geïnstalleerd om mijn server op te draaien. Verder heb ik de package nodemon geïnstalleerd. Nodemon start de server opnieuw op nadat je een wijziging heb doorgevoerd in een bestand. Dit zorgt ervoor dat je niet handmatig steeds de server opnieuw op hoeft te starten en dit scheelt een hoop tijd. 

Verder heb ik body-parser geïnstalleerd. Met body-parser kan je informatie uit de body van een request halen en opslaan in een array, die je vervolgens weer ergens anders kan weergeven op jouw website. Bijvoorbeeld informatie die een gebruiker invoert op een formulier.

Ook heb ik mongodb en dotenv geïnstalleerd. Met deze packages is het mogelijk om data die de gebruiker invoert op te slaan in een database, zodat je de data niet verliest als de pagina refreshed wordt. Dotenv is daarvoor belangrijk, omdat je met een database te maken hebt met gevoelige informatie als wachtwoorden. Met dotenv kan je deze wachtwoorden opslaan in variabelen in een .env bestand. Die variabelen kan je dan gebruiken in je code zonder dat je de gevoelige informatie weergeeft. 

## Bronnen
EJS. (z.d.). Geraadpleegd op 17 mei 2020, van https://ejs.co/  
Handlebars. (z.d.). Geraadpleegd op 17 mei 2020, van https://handlebarsjs.com/  
Npm: nodemon. (2020, 14 mei). Geraadpleegd op 17 mei 2020, van https://www.npmjs.com/package/nodemon  
Npm: body-parser. (2019, 26 april). Geraadpleegd op 23 mei 2020, van https://www.npmjs.com/package/body-parser  
MongoDB. (z.d.). Geraadpleegd op 24 mei 2020, van https://www.mongodb.com/  
Npm: dotenv. (2019, 16 oktober). Geraadpleegd op 24 mei 2020, van https://www.npmjs.com/package/dotenv