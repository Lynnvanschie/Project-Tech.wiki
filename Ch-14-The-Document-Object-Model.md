# The Document Object Model
##### [Chapter 14 - Eloquentjavascript](https://eloquentjavascript.net/14_dom.html)


## Document Structuur
Een HTML document is een set geneste boxen. Tags zoals `<body> </body>` bevatten andere tags. 

![DOM](https://eloquentjavascript.net/img/html-boxes.svg)

De datastructuur die de browser gebruikt laat het document zien via die vorm. Voor elke box is een object. Deze representatie noemen we het **Document Object Model**. De globale binding `document` geeft ons toegang tot deze objecten. Het `documentElement` property refereert naar het object dat de `<html>` tag representateert.

## Trees
De structuur van een boom is vergelijkbaar met de structuur van een browser document. Elk *knooppunt/node* kan verwijzen naar andere nodes (children), die weer hun eigen children hebben. Dit typisch van een geneste structuur waar elementen subelementen bevatten.

We noemen een datastructuur een boom als het een vertakte structuur heeft, geen cycles heeft en een enkele goed gedefinieerde root heeft. Bomen komen vaak voor in computer science. Ze worden vaak gebruikt om gesorteerde sets aan data te onderhouden. Een typische boom heeft verschillende nodes: identifiers, values en applicatie nodes. Applicatie nodes kunnen kinderen hebben. Identifiers en values zijn 'leaves': nodes zonder children. Dit geldt ook voor de DOM: nodes voor elementen (HTML tags) zorgen voor de structuur van het document. Deze kunnen child nodes hebben die leave nodes kunnen zijn.

Elk DOM node object heeft een `nodeType` property. Deze bevat een code dat het type node identificeert. Elements hebben code 1. Text nodes hebben code 3 en comments hebben code 8.

## Moving through the tree
DOM nodes bevatten heel veel links naar andere nodes in de buurt:

![Dom](https://eloquentjavascript.net/img/html-links.svg)

Het diagram laat een link per type zien. Echter elke node heeft een `parentNode` property dat verwijst naar de node waar hij deel van uitmaakt. Zo heeft elk element node een `childNodes` property dat verwijst naar een object met al zijn children.

In theorie kan je overal in de boom kunnen bewegen door deze parent en child links te gebruiken. Maar JavaScript geeft je toegang tot een aantal extra handige links. De `firstChild` en `lastChild` verwijzen naar de eerste en laatste child elementen. `previousSibling` en `nextSibling` verwijzen naar aangrenzende nodes. Er is ook het `children` property die een element children bevat, niet andere typen van child nodes (zoals `childNodes`). 

## Het vinden van elementen
Je kan een specifieke node in het document vinden met `getElementsByTagName`. Deze method verzameld alle elementen met de gegeven tagname die afstammelingen zijn van die node en returns deze als een array-like object:

``` javascript
let link = document.body.getElementsByTagName("a")[0];
console.log(link.href);
```

Om één specifieke node te vinden kan je het een id geven en `document.getElementById` gebruiken. Een vergelijkende method is `getElementsByClassName` die door de contents van een elementnode zoekt en alle elementen return met de gegeven string in hun class attribute.

## Aanpassen van het document
Bijna alles van de DOM structuur kan veranderd worden. De vorm van de boom kan aangepast worden door parent-child relaties te veranderen. Nodes hebben een `remove` method om ze te verwijderen van hun huidige parent node. Om een child node toe te voegen aan een element node kan je `appendChild` gebruiken die een child toevoegt aan het einde van de lijst van children. `insertBefore` voegt de node gegeven in het eerste argument toe voor de node gegeven als tweede argument. De `replaceChild` method wordt gebruikt om een child node te vervangen met een ander.

## Aanmaken van nodes
Text nodes worden aangemaakt met het `document.createTextNode` method. Met een gegeven string maakt deze een text node dat we in een document kunnen toevoegen.

Als je element nodes wil aanmaken kan je de `document.createElement` method gebruiken. Deze method neem een tag name en returns een nieuwe lege node van het gegeven type.

## Attributes
In HTML kan je attributes op elke node instellen. Als je je eigen attribute namen verzint zijn deze niet aanwezig als properties op de element node. Dan moet je de `getAttribute` en `setAttribute` methods gebruiken om met ze te werken. Deze attributes geef je altijd de prefix `data-` aan mee.

```html
<p data-classified="secret">The launch code is 00000000.</p>
<p data-classified="unclassified">I have two feet.</p>

<script>
  let paras = document.body.getElementsByTagName("p");
  for (let para of Array.from(paras)) {
    if (para.getAttribute("data-classified") == "secret") {
      para.remove();
    }
  }
</script>
```

## Layout
Verschillende elementen hebben verschillende layouts. `<p>` en `<h1>` nemen een heel blok in beslag, dit noemen we blok elementen. Maar `<a>` en `<strong>` liggen in dezelfde line als de tekst om hun heen, dit noemen we inline elementen. 

De grootte en positie van een element is toegankelijk vanuit JavaScript. De `offsetWidth` en `offsetHeight` properties geven de ruimte die het element inneemt in pixels. Vergelijkbaar geven `clientWidth` and `clientHeight` je de grootte van de ruimte binnen het element. 

De meest effectieve manier om de precieze positie van een element op het scherm te vinden is de `getBoundingClientRect` method. Deze return een object met `top`, `bottom`, `left`, and `right` properties. 

## Styling
Je kan style attributes toevoegen aan je HTML. Deze kunnen een of meer declaraties bevatten. JavaScript code kan de style van een element direct manipuleren via de `style` property. 

```html
<p id="para" style="color: purple">
  Nice text
</p>

<script>
  let para = document.getElementById("para");
  console.log(para.style.color);
  para.style.color = "magenta";
</script>
```

Sommige style property namen bevatten een koppelteken, zoals `font-family`. De namen in het style object voor dat soort properties hebben geen koppelteken en de letters na het koppelteken worden hoofdletters: `style.fontFamily`.

## Query selectors
De `querySelectorAll` method neemt een selector string en returns een NodeLost met alle elementen die matchen. Het object returned is niet live. Het verandert dus niet als je het document aanpast. 

De `querySelector` method werkt op een vergelijkbare wijze. Deze is handig als je een specifiek los element wil aanroepen. Hij returns alleen het eerste element dat matches. Of null als geen elementen matchen.

## Positioning and animating
De `position` style property beïnvloed de layout sterk. De default value is `static`: het element zit op zijn normale plek in het document. Bij `relative` neemt het element nog steeds ruimte in, in het document maar de `top` en `left` style properties kunnen gebruikt worden om het element te verplaatsen relatief tot zijn normale plek. Bij `absolute` wordt het element uit de normale flow van het document gehaald waardoor het met andere elementen kan overlappen. Hiermee kan je animaties maken.