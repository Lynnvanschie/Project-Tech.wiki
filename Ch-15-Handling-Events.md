# Handling events
##### [Chapter 15 - Eloquentjavascript](https://eloquentjavascript.net/15_event.html)

## Event handlers
**Polling**: het constant checken of er een toets ingedrukt wordt. Daarna wordt het in een queue gezet.  
**Handlers** zijn functies die worden gebruikt om de code te notificeren wanneer er een specifiek event plaatsvindt: `.addEventListener("...")`

## Events and DOM nodes
Elke event handler is geregistreerd in een context. Event listeners worden alleen aangeroepen als het event gebeurd binnen de context van het object waarop hij geregistreerd is: `button.addEventListener("click", function)` wordt alleen aangeroepen als er op een button geklikt wordt.

Je kan een node het `onclick` attribuut meegeven. Dit werkt vergelijkbaar. Het werkt voor de meeste events, maar een node kan maar 1 `onclick` attribuut hebben. De `addEventListener` method staat meerdere handlers toe waardoor je een extra handler kan toevoegen op een element bovenop een andere handler.

De `removeEventListener` method, aangeroepen met vergelijkbare argumenten, verwijderd een handler. De functie moet wel dezelfde functie zijn die aan de `addEventListener` is meegegeven.

## Event Objects
Event handler functies worden meegegeven als een argument: het **event object**. Dit object bevat informatie over het event. Bijvoorbeeld welke muisknop er ingedrukt is. De informatie opgeslagen in een event object verschilt per type event. De object's `type` property bevat altijd een string die het event identificeerd: `"click"`. 

## Propagation
Als de handlers geregistreerd staat op een node met children zal ook events ontvangen dat binnen de children gebeuren. Dit geldt voor de meeste event types. Als er op een `button` binnen een `p` geklikt wordt, zullen de event handlers op de p ook dit klik event zien. Maar als de `p` en de `button` een handler hebben, krijgt de meest specifieke handler, de `button`, voorrang. Het event verspreidt zich naar buiten (propagation), vanaf de node waar het gebeurd is naar zijn parent node enz.

Op elk moment kan een event handler de `stopPropagation` method aanroepen om te voorkomen dat handlers verderop het event ontvangen.

Meeste event objects hebben een `target` property die refereert  naar de node waar ze vandaan kwamen. Dit kan je gebruiken om zeker te weten dat je niet per ongeluk iets aan het handelen bent dat verspreid is van een node die je niet wilt handelen. Het is ook mogelijk om de `target` property te gebruiken om een breed net uit te werpen voor een specifiek event.

## Default actions
Veel events hebben default actions met ze geassocieerd. Als je op een link klikt zal je naar de target van de link gaan. Als je op het pijltje naar beneden drukt zal de browser de pagina naar beneden scrollen. Voor de meeste event types worden de JS event handlers aangeroepen voordat de default actions worden uitgevoerd. Als de handler niet wil dat deze default actions uitgevoerd worden kan het de `preventDefault` method aanroepen om het event object.

## Key events
Als je een toets op het toetsenbord indrukt activeert de browser een `keydown` event. En als je hem loslaat een `keyup` event. Ondanks de naam, `keydown` activeert niet alleen wanneer de toets fysiek ingedrukt wordt. Als een toets ingedrukt wordt en niet wordt losgelaten zal het event opnieuw en opnieuw het event activeren.

``` javascript
if (event.key == "v") {
      document.body.style.background = "violet";
    }
```

De `key` property van het event wordt gebruikt om te zien om welke toets het gaat. Deze property bevat een string die, voor de meeste toetsen, overeenkomt met het karakter dat het indrukken van die toets zou geven. Voor speciale toetsen zoals enter, bevat het een string die de toets benoemd("Enter"). 

Modiefier keys zoals shift, contrall, alt en meta genereren key events net als normale toetsen. Maar wanneer je zoekt voor een toetscombinatie, kan je ook bepalen of deze toetsen zijn ingedrukt door te kijken naar de `shiftKey`, `ctrlKey`, `altKey` en `metaKey` properties: 

``` javascript
if (event.key == " " && event.ctrlKey) {
      console.log("Continuing!");
    }
``

De DOM node waar een key event vandaan komt is afhankelijk van het element dat focus heeft wanneer de toets ingedrukt wordt. De meeste nodes kunnen geen focus hebben tenzij je de een `tabindex` attribuut meegeeft.

## Pointer events
Er zijn verschillende manieren om naar dingen te wijzen op een scherm: een muis/trackpad en touchscreens. Deze geven verschillende soorten events.

### Mouse clicks






