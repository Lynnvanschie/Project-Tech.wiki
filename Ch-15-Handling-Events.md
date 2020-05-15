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
```

De DOM node waar een key event vandaan komt is afhankelijk van het element dat focus heeft wanneer de toets ingedrukt wordt. De meeste nodes kunnen geen focus hebben tenzij je de een `tabindex` attribuut meegeeft.

## Pointer events
Er zijn verschillende manieren om naar dingen te wijzen op een scherm: een muis/trackpad en touchscreens. Deze geven verschillende soorten events.

### Mouse clicks
Een muisknop indrukken geeft een `mousedown` event en loslaten een `mouseup` event. Deze kunnen plaatsvinden op DOM nodes die direct onder de muispointer zijn wanneer het event plaatsvindt. Een `click` event activeert op de meest specifieke node die het indrukken en loslaten meemaakt: als je de muis indrukt boven een paragraaf en loslaat boven een andere paragraaf, zal het event plaatsvinden op het element dat beide paragrafen bevat. Een `dblclick` event vindt plaats als er kort achter elkaar twee keer de muis wordt ingedrukt.

Om precieze informatie te krijgen over de plaats waar een mouse event plaatsvindt kan je naar zijn `clientX` en `clientY` properties kijken. Die bevatten de coordinaten van het event, in pixels relatief tot de hoek links boven.

### Mouse motion
Elke keer als een muis beweegt wordt er een `mousemove` event geactiveerd. Dit event kan gebruikt worden om de positie van de muis te volgen. Dit is handig als je een mouse-dragging functionaliteit hebt.

## Touch events
Een touchscreen werkt anders dan een muis: er zijn geen meerdere knoppen, je kan niet een vinger tracken als het beweegt op een scherm, en je kan meerdere vingers tegelijkertijd gebruiken op een scherm.

Mouse events gebruiken voor touch interactie werkt alleen in standaard gevallen. Als je een `click` handler toevoegt aan een knop, kunnen touch gebruikers hem nog steeds gebruiken. Maar `mousemove` kan je niet gebruiken.

Er zijn specifieke event types die geactiveerd worden door toch interactie. `touchstart` registreert een aanraking van een vinger op het scherm. Als het beweegt wordt het `touchmove` event geactiveerd. En bij loslating wordt `touchend` geactiveerd. Omdat veel touchscreens meerdere vingers tegelijkertijd kunnen waarnemen, hebben deze events geen enkele set aan coördinaten. Event objects hebben een `touches` property: een array achtig object met zijn eigen `clientX`, `clientY`, `pageX`, and `pageY` properties. 

## Scroll events
Elke keer als er gescrold word op een element wordt er een `scroll` event geactiveerd. 

## Focus events
Als er een focus op een element staat wordt er een `focus` event geactiveerd. En wanneer hij de focus verliest een `blur` event. Deze twee events doen geen propagation. 

## Load event
Als een pagina stopt met laden wordt het `load` event geactiveerd op het window en de document body objects. 

Elementen zoals afbeeldingen en script tags, die een extern bestand laden hebben ook een `load` event dat aangeeft dat de bestanden geladen zijn.

Wanneer een pagina gesloten wordt of wanneer er naar een andere pagina genavigeerd word(bv door een link te volgen), wordt er een `beforeunload` event uitgevoerd. Dit is vooral om te voorkomen dat de gebruiker per ongeluk werk verliest door het document te sluiten.

## Events and the event loop
Browser events gedragen zich als andere asynchrone notifications, in de context van een event loop. Ze staan gepland om uitgevoerd te worden als het event plaatsvindt, maar moeten wachten tot de rest van het script is gerunt voordat ze een kans krijgen om uitgevoerd te worden. Dit betekent dat als er een loop aan het runnen is, dat elke interactie met de pagina vertraagt wordt totdat er tijd is om ze te verwerken.

Voor gevallen dat je wel iets tijd-innemends wilt draaien op de achtergrond zonder dat de pagina vastloopt, bieden browsers iets aan dat **web workers** heet. Een worker is een JS process dat runt naast het main script, op zijn eigen tijdlijn.

## Timers
De `setTimeout` functie plant een andere functie die later moet worden aangeroepen na een gegeven aantal milliseconden.

Soms moet je een functie die je gepland hebt annuleren. Dit kan je doen door de value returnt door `setTimeout` op te slaan en `clearTimeout` erop aan te roepen.

De `cancelAnimationFrame` functie werkt hetzelfde als `clearTimeout`. Door het aan te roepen op een value dat gereturnt is door `requestAnimationFrame` zal het dat frame annuleren.

Een vergelijkbare set functies zijn `setInterval` en `clearInterval`.  Deze worden gebruikt om timers in te stellen die elke X aantal milliseconden herhaald moeten worden.

## Debouncing
Sommige type events hebben de kans om snel achter elkaar geactiveerd te worden (zoals mousemove en scroll events). Als je dat soort events handled moet je er rekening mee houden dat je niet iets dat te veel tijd inneemt uitvoert. Als je dit wel moet doen kan je `setTimeout` gebruiken om ervoor te zorgen dat het event niet te vaak geactiveerd wordt. Dit noem je een event **debouncen**
