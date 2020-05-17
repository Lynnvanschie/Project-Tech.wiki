# HTTP and Forms
##### [Chapter 15 - Eloquentjavascript](https://eloquentjavascript.net/18_http.html)

## The protocol
Als je een url in typt, zoekt de browser eerst naar het adres van de server om vervolgens een TCP connectie te openen op poort 80. De informatie die door de client verstuurt wordt is het **request**. Dit ziet er zo uit: 

`GET /18_http.html HTTP/1.1`. 

`GET` is de method van het request en geeft aan dat we een specifieke resource willen ophalen. Ander methods zijn `DELETE` om een resource te verwijderen, `PUT` om een resource te maken of te vervangen en `POST` om informatie naar de resource te sturen. Het gedeelte na de method naam is het pad van de resource dat van toepassing is op het request. Na het resource pad komt het stuk `HTTP/1.1`. Dit geeft aan welke versie van het HTTP protocol er gebruikt wordt.

De response van een server begint ook met een HTTP versie, daarna de status van de response: eerst een drie getal lange code en daarna een een string: `HTTP/1.1 200 OK`.  Statuscodes die met een 2 beginnen geven aan dat het request succesvol was. Codes die beginnen met een 4 geven aan dat er iets verkeerd is gegaan. Codes die beginnen met een 5 geven aan dat er een error heeft plaatsgevonden op de server, niet van het request. 

De eerste regel van een request of response kan gevolgd worden door een aantal headers in de vorm van; `name: value`. Deze geven extra informatie mee: 
```
Content-Length: 65585  
Content-Type: text/html  
Last-Modified: Thu, 04 Jan 2018 14:05:30 GMT
```
Dit vertelt ons de grootte en het type van het response document en wanneer het document voor het laatst is aangepast.

De meeste van de headers zijn hoeven niet opgenomen worden in het request of response. Maar een aantal zijn verplicht. Zoals de `Host` header die de hostnaam specificeert moet in het request omdat een server misschien meerdere hostnamen op een IP-adres heeft geserveerd.

Na de headers is kunnen requests en responses een lege regel hebben en vervolgens een body die data bevat dat verstuurt wordt in het geval van een `PUT` of `POST` request.

## Browsers en HTTP
Een browser maakt een request wanneer we een URL in de adresbar invoeren. Als het gevraagde HTML bestand naar andere bestanden refereert worden deze ook opgehaald. Om de 10 tot 200 resources die een matig ingewikkelde website kan bevatten worden er een aantal `GET` requests tegelijkertijd uitgevoerd, in plaats van een voor een te wachten op de responses.

HTML paginas kunnen formulieren bevatten. Een gebruiker kan deze invullen en de informatie wordt naar de server gestuurd. Als je op de submit knop drukt wordt het formulier ingeleverd wat betekent dat de content in een HTTP request verpakt wordt en de browser navigeert naar het resultaat van dat request.

Wanneer het formuliers method `GET` is, wordt de informatie van het formulier toegevoegd aan het einde van de action URL als een *query string*: `GET /example/message.html?name=Jean&message=Yes%3F HTTP/1.1`. HEt vraagteken geeft het einde van het pad gedeelte van de URL aan en het begin van de query. Het vraagteken wordt opgevolgd door de naam en value paren gescheiden door een`&`. 

Sommige karakters moeten escaped worden in een query string. Een vraagteken wordt in een query %3F. Met `encodeURIComponent` en `decodeURIComponent` kunnen deze codes gecodeerd en ontcijfert worden.

Als de method van een formulier `POST` is, zal het HTTP request de query string in de body van het request zetten in plaats van de URL.

## Fetch
De interface waarmee de browser JS HTTP-verzoeken kan doen, is `fetch`. Door `fetch` aan te roepen wordt er een promise returned die wordt omgezet in een `Response` object. Hierin zit informatie over de response van de server, zoals de statuscode en headers. 

Het eerst argument van `fetch` is de URL dat opgevraagd moet worden. Als die niet begint met een protocol naam wordt hij als relatief behandeld: het wordt geïnterpreteerd relatief tot het huidige document. Als het begint met een `/` wordt het huidige pad vervangen. Om de content van een response te krijgen kan je zijn `text` method gebruiken. 

Standaard gebruikt `fetch` de `GET` method zonder een request body om zijn request te maken. Dit kan je anders configureren door een object mee te geven als tweede argument met extra opties. Om een body of headers toe te voegen kan je een `body` of `headers` optie meegeven/

## Appreciating HTTP
Als je een systeem bouwt waar communicatie tussen een JS programma in de browser en een programma op de servere moet plaatsvinden, zijn hier verschillende opties voor.

**Remote procedure calls** is een model waar de communicatie een patroon volgt van normale function calls. Behalve dat de functie die runt op een andere machine. Als je die aan wilt roepen moet je een request indienen bij de server met de functie naam en argumenten. De response bevat de returned value. Een andere aanpak is om de communicatie te bouwen om het concept van de resources en HTTP methods.

## Security and HTTPS
Data dat over het internet gaat over een lange gevaarlijke route. Om op de plaats van bestemming te komen komt de data langs allerlei netwerken van verschillende bedrijven. Op elk moment langs die route kan de data bekeken of zelfs aangepast worden.

Als het belangrijk is dat iets geheim blijft, zoals een wachtwoord, is HTTP niet genoeg. Het veilige HTTP protocol is HTTPS. HTTPS pakt HTTP verkeer in op een manier dat het lastiger is om te bekijken en aan te passen. Voordat er data uitgewisseld wordt, kijkt de client of de server zijn 'cryptographic certificate' heeft uitgegeven bij een 'certificate authority' die de browser herkent. Vervolgens wordt alle data versleuteld en verstuurt. 

## Form fields
Forms zijn ontworpen voor het pre-JS web om informatie die gebruikers invoeren te versturen in een HTTP request. Dit ontwerp gaat er vanuit dat interactie met een server altijd gebeurd door te navigeren naar een andere pagina.

Maar de elementen zijn deel van de DOM, net als de rest van de pagina. En de DOM elementen die form fields representateren ondersteunen een aantal properties en events die niet aanwezig zijn op andere elementen. Dit maakt het mogelijk om aan de input fields met JS programma's nieuwe functionaliteiten toe te voegen. 

Een webformulier bestaat uit een aantal input fields gegroepeerd in een `<form>` tag. De input hebben verschillende 
stijlen van fields zoals checkboxen en dropdowns. Een textvak met meerdere regels heeft een eigen tag: `<textarea>` en de `<select>` tag wordt gebruikt om een field te maken waar de gebruiker uit meerdere opties kan kiezen.

## Focus
Anders dan de meeste HTML elementen kunnen form fields wel keyboard focus krijgen. Als erop geklikt wordt of geactiveerd wordt op een andere manier worden ze het actieve element en kan het toetsenbord input geven. Je kan alleen in een tekstveld typen als het gefocust is. 

We kunnen focus beheersen vanuit JS met de `focus` en `blur` methods. Deze methods geven een element focus of verwijderen deze juist. HTML heeft een `autofocus` attribuut.

Browsers geven gebruikers de optie om de focus door het document te navigeren met de TAB toets. De volgorde waarin dit gebeurt kan aangepast worden met het `tabindex` attribuut. Je kan dit attribuut ook gebruiken om een HTML element die normaal gesproken geen focus heeft, een focus te geven. Een `tabindex` van -1 zorgt ervoor dat een element geskipt wordt.

## Disabled fields
Form fields kunnen uitgeschakeld worden met het `disabled` attribuut. Uitgeschakelde fields kunnen geen focus krijgen of verandert worden. Browsers geven ze een grijs en faded vorm. 

## The form as a whole
Als een field zich in een `<form>` element bevindt, heeft het DOM element een formulier property die terugverwijst naar het DOM-element van het formulier. Het `<form>` element heeft een `elements` property die een array achtige collectie van fields bezit. De `name` attribuut van een form field bepaald de manier waarop zijn waarde geïdentificeerd zal worden als het formulier ingeleverd wordt.

Een knop met een `type` attribuut dat `submit` is, zal als hij ingedrukt wordt het formulier inleveren. Enter indrukken geeft hetzelfde effect. Normaal gesproken zal de browser navigeren naar de pagina in `action` attribuut van het formulier met een `GET` of `POST` request. Maar voordat dat gebeurd wordt het `'submit'` event geactiveerd.

## Textfields
`<textarea>` en `<input type="text/password">` delen dezelfde interface. De elementen hebben een `value` property dat te huidige content bevat in een string waarde. 

De `selectionStart` en `selectionEnd` properties van text fields geven informatie over de cursor en selectie in de tekst. 

## Checkboxes en radiobuttons
Een checkbox field is een binaire toggle. De waarde kan eruit gehaald worden of veranderd door zijn `checked` property die een Boolean waarde bevat

De `<label>` tag associeert een stuk van het document met een input field. Door ergens op het label te klikken activeer je het veld. 

Een radiobutton lijkt op een checkbox, maar het is gelinkt met de andere radio buttons met dezelfde `name` attribuut zodat er maar een actief kan zijn.

## Select fields
Select fields lijken conceptueel op radio buttons: de gebruiker kan kiezen tussen een aantal opties. Een radio button geeft de layout control bij ons, de `<select>` tags vormgeving hangt af van de browser. Als je een select tag de `multiple` attribuut meegeeft kan je net als een checkbox meerdere opties activeren. 

Elke `<option>` tag heeft een value gedefinieerd in het `value` attribuut. Als deze niet gegeven is zal de tekst in het element als value tellen. De `value` van een `<select>` element geeft de huidige geselecteerde optie aan. Dit betekend niet veel als het een `multiple` field is. 

## File fields
File fields zijn ontworpen om bestanden te uploaden van een gebruikers apparaat via een formulier. In moderne browsers geven ze ook de mogelijkheid om dit soort bestanden te lezen van JS programma's. Het field is een gatekeeper. HEt script kan niet beginnen met het lezen van privé bestanden op een gebruikers computer, maar als de gebruiker een bestand selecteert in een field, interpreteert de browser die actie als goedkeuren en kan het script het bestand lezen.

De `files` property van een file field is een array-achtig object dat de gekozen elementen bevat. File fields ondersteunen een `multiple` attribuut, waardoor er meerdere bestanden tegelijkertijd geselecteerd kunnen worden.

Objects in het `files` object hebben properties zoals `name` van het bestand, `size` in bytes, en `type` die het media type aangeeft.

Een bestand lezen wordt gedaan door een `FileReader` object te maken, een `'load'` event handler ervoor te registreren en door zijn `readAsText` method aan te roepen. Als het loaden klaar is bevindt de inhoud van het bestand zich in de `result` property.  `FileReader` kan ook een `"error"` event activeren als het lezen van het bestand voor een reden niet goed gaat. 

## Storing data client-side
Simpele HTMl pagina's met een beetje JS kunnen een goed format zijn voor 'mini-applicaties'. Wanneer een applicatie zoals dat iets moet onthouden tussen sessies kan je geen JS-bindings gebruiken. Die worden weggegooid elke keer als de pagina afgesloten wordt. Je kan wel een server opzetten, die verbinden met het internet om daar informatie op te zetten.

Het `localStorage` object kan gebruikt worden om informatie op te slaan op een manier dat het herladen van een pagina overleeft. Dit object staat het toe om string values op te slaan onder namen. Een value in `localStorage` blijft staan totdat het overschreven wordt, verwijderd wordt met `removeItem` of als de gebruiker zijn locale data verwijderd. 

Sites van verschillende domeinen krijgen verschillende opslag compartimenten. Dat betekent dat data in `localStorage` door een gegeven website alleen gelezen kan worden door scripts van dezelfde site. Browsers geven wel een limiet aan de grootte van de data een site kan opslaan in `localStorage`. Dit zorgt ervoor dat de feature niet teveel ruimte opneemt. 