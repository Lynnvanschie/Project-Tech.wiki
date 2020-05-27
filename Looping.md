# Looping
Loops kunnen gebruikt worden om een bepaalde actie een x aantal keer te herhalen. Er zijn verschillende soorten loops:
* For loops
* While loops
* Do...while loops
* For..in loops
* For.. of loops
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
Bij een while loop declareer je de index buiten de loop.

```javascript

```

## Bronnen
Programming with Mosh. (2018). JavaScript Loops [Videobestand]. YouTube. Geraadpleegd van https://www.youtube.com/watch?v=s9wW2PpJsmQ. 
