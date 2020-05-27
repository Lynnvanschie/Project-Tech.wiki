# Looping
Loops kunnen gebruikt worden om een bepaalde actie een x aantal keer te herhalen. Er zijn verschillende soorten loops:
* For loops
* For...in loops
* For...of loops
* While loops
* Do...while loops
* forEach loop

## For loop
```javascript
for(let i = 0; i <5; i++){
  //Code die je wilt herhalen
}
```

Bij een for loop geef je drie statements aan. De eerste noem je de **initial expression**: deze geef je vaak een waarde van 0. De naam van deze loop variabele is vaak `i`, dit staat voor index.  
Het tweede statement van de for loop is de **condition**. De loop door loopen mits deze condition nog waar is. Dus zolang `i` kleiner is dan vijf zal de loop nog een keer uitgevoerd worden.  
Het laatste statement is de **increment expression**, deze geeft aan met hoeveel de initial expression toeneemt (of afneemt) na elke loop. Dus met `i++` zal de index waarde `i` na elke loop 1 bij de waarde optellen.  
In de eerste loop is de waarde van `i` 0, dit getal is lager dan vijf, dus wordt de loop nog een keer uitgevoerd, en wordt er door `i++` 1 opgeteld bij 0. De waarde van `i` is nu 1, dit is nog steeds kleiner dan 5, dus wordt de loop weer uitgevoerd en wordt er 1 opgeteld bij `i`, net zo lang totdat de waarde 5 is en de conditional niet meer true is. 

Je kan ook een loop afbreken met een if statement:
```javascript
for(let i = 0; i <5; i++){
  //Code die je wilt herhalen

  if (i === 3) break
}
```
Als je dit doet zal de loop stoppen nadat `i` de waarde van 3 bereikt heeft.

Je kan ook door een array heen loopen:
```javascript
const namen = ['john', 'bob', 'mary', 'joe']
for(let i = 0; i namen.length; i++){
  console.log(namen[i])
}
```
Nu representateert `i` de index van de array. En dus welke naam er opgehaald zal worden uit de array. Dit kan je makkelijker doen met een for...of loop

## For...of
```javascript
const namen = ['john', 'bob', 'mary', 'joe']

for (naam of namen){
  console.log(naam);
}
```
Dit geeft hetzelfde resultaat als namen.length te gebruiken in een for loop. Met deze loop wordt de 'naam' uit de array 'namen' gehaald. Aan elke waarde van de array `namen` wordt de variabele `naam` gegeven. Deze loop is wel een stukje langzamer dan een for loop.

## For...in
Je kan ook door een object loopen.
```javascript
const gebruiker = {
  'voornaam' = 'John',
  'achternaam' = 'Doe'
}

for(key in gebruiker){
 console.log(user[key]);
}
```
Hij loopt door elke key van het object gebruiker, in dit geval voornaam en achternaam, en logt deze waarde naar de console.

## While loop
```javascript
let i = 0;

while(i < 10){
  console.log(i);
  i++;
}
```

Bij een while loop declareer je de index buiten de loop. Na de code die je geschreven hebt moet je nog aangeven hoeveel je bij `i` wilt optellen, in dit geval 1. Als je geen increment expression toevoegt in deze loop wordt het een oneindige loop.  
Ook in deze loop kan je de `break` condition gebruiken. Maar in deze loop is er ook een `continue` condition:
```javascript
let i = 0;

while(i < 10){
  i++;
  if(i === 5) continue;
  console.log(i);
}
```
Continue stop de huidige loop en gaat verder met een tweede loop. In de console zullen de getallen 1,2,3,4,6,7,8 en 9 staan. Dus niet 5.

## Do...while 
```javascript
let i = 0;
do{
  i++;
  if(i === 5) continue;
  console.log(i);
} while(i < 10)
```
Dit werkt bijna hetzelfde als een while loop. De code in `do` wordt uitgevoerd `while` i kleiner is dan 10. Het verschil is dat het `do` statement altijd de eerste keer zal runnen, de code wordt uitgevoerd en als de condition waar is wordt hij nog een keer uitgevoerd. Dus als je zegt `while(i < 0)`, krijg je alsnog 1, in de console, omdat de loop een keer uitgevoerd wordt voordat de condition gecheckt wordt.

## forEach
forEach is een higher order array function. forEach roept een callback functie aan die uitgevoerd wordt voor elk element in een array.
```javascript
const dieren = ['kat', 'hond', 'konijn', 'kip'];

dieren.forEach(dier => {
  console.log(dier);
});
```
De forEach method geeft de functie drie parameters mee: item, index en array. 

Een andere notatie:
```javascript
const dieren = ['kat', 'hond', 'konijn', 'kip'];

dieren.forEach(function output(item, index, array){
  console.log(index, item);
});
```

## Bronnen
Loops and iteration. (2020, 30 januari). Geraadpleegd op 27 mei 2020, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration  
Programming with Mosh. (2018). JavaScript Loops [Videobestand]. YouTube. Geraadpleegd van https://www.youtube.com/watch?v=s9wW2PpJsmQ.  
codeSTACKr. (2019). JavaScript Loops Made Easy [Videobestand]. YouTube. Geraadpleegd van https://www.youtube.com/watch?v=Kn06785pkJg  
Array.prototype.forEach(). (2020, 14 mei). Geraadpleegd op 27 mei 2020, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach  
Steve Griffith. (2016). JavaScript Array forEach Method [Videobestand]. YouTube. Geraadpleegd van https://www.youtube.com/watch?v=159EAISAxwg