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