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

