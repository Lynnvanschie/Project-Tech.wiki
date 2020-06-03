# Hoisting
De definitie van hoisting suggereert dat variabele en functie declaraties fysiek naar de top van de code verplaatst worden. Maar dit is niet wat er gebeurd. De variabele en functie declaraties worden in het geheugen gestop tijdens de *compile* fase maar blijven staan waar jij ze getypt hebt in de code.

Het voordeel van JS dat de functie declaraties in het geheugen stopt voordat ze uitgevoerd worden is dat je een functie kan aanroepen/gebruiken voordat je het gedeclareerd hebt in jouw code:

```javascript
catName("Chloe");

function catName(name) {
  console.log("My cat's name is " + name); //Geeft "My cat's name is Chloe"
}
```

Hoisting werkt goed met andere datatypes en variabelen. Variabelen kunnen worden gebruikt voordat ze zijn gedeclareerd.

JS hoist alleen declaraties en niet initialisaties. Als een variabele is gedeclareerd en initialiseerd na gebruik zal de value undefined zijn:

```javascript
console.log(num); // Returns undefined
var num;
num = 6;
```

Als je de variabele declareerd na gebruik maar initialiseerd voor gebruik werkt het wel:

```javascript
num = 6;
console.log(num); // returns 6
var num;
```

Dit heeft te maken met de **execution context** waarbij eerst de declaraties worden aangemaakt in de *creation phase*. Er wordt ruimte aangemaakt voor de declaraties en deze wordt de waarde `undefined` assigned. Echter pas in de *execution phase* worden de waardes/values aan de declaraties assigned.

## Bronnen
Hoisting. (2020, 27 maart). Geraadpleegd op 3 juni 2020, van https://developer.mozilla.org/en-US/docs/Glossary/Hoisting
