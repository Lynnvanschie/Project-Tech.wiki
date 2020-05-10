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

