# JavaScript and the Browser
##### [Chapter 13 - Eloquentjavascript](https://eloquentjavascript.net/13_browser.html)

## Netwerken en het internet
Computer netwerken bestaan sinds de jaren vijftig: het verbinden van twee computers met een kabel waardoor data heen en weer gestuurd kan worden.  In de jaren tachtig werd **het internet** ontwikkeld: een manier om meerdere machines over de hele wereld te verbinden.  Een computer het internet gebruiken om bits naar een andere computer te sturen. De computers aan beide kanten moeten wel weten wat de bits betekenen.  

Een **netwerk protocol** is een manier van communicatie over een netwerk. Er zijn protocollen voor het versturen van email, het ontvangen van email en het delen van bestanden. Het **Hypertext Transfer Protocol (HTTP)** is een protocol voor het ophalen van benoemde bronnen (stukjes informatie zoals afbeeldingen of webpagina's). 

De meeste protocollen zijn gebouwd op andere protocollen. **Transmission Control Protocol (TCP)** is een protocol waar de meeste communicatie over het internet op gebaseerd is. Voor een TCP connectie moet een computer aan het wachten *listening* voordat een andere computer met die computer kan communiceren. Elke *listener* heeft een nummer: een poort. Een andere computer kan een connectie maken door het correcte poortnummer te gebruiken. Dit is een client die verbind met een server. 

## Het web
Het **World Wide Web** is een set protocollen en formats die ervoor zorgen dat gebruikers webpagina's kunnen bezoeken in een browser. Om deel uit te maken van het Web moet je een machine verbinden met het internet en zorgen dat het luistert naar port 80 met het HTTP protocol.  

Elk document op het web heeft een **Uniform Resource Locator (URL)**:  `http://eloquentjavascript.net/13_browser.html`. Deze geeft aan dat het HTTP protocol gebruikt wordt. Dan geeft hij aan vanaf welke server het document komt en tot slot het pad dat het specifieke document op de server aangeeft.  

Machines die verbonden zijn met het internet krijgen een **IP-adres*. Dit is een nummer dat gebruikt kan worden om berichten naar die machine te sturen. 

## HTML
**Hypertext Markup Language** is een document format dat gebruikt wordt voor webpagina's. Een HTML document bevat tekst en tags om structuur aan te brengen. Het document begint met `<!doctype html>`. Hierdoor weet de browser om de pagina te interpreteren als moderne HTML. In de head van de HTML staat informatie over het document, in de body staat het document zelf. HTML is parsed op een error-tolerant manier. Als er tags niet aanwezig zijn reconstrueert de browser de zelf.

## HTML en JavaScript
De HTML tag `<script>` kan er een stuk JavaScript in een document toegevoegd worden. Met het `src` attribute kunnen er externe JavaScript bestanden gelinkt worden.

## In de sandbox
Programma's van het internet uitvoeren kan gevaarlijk zijn. Niet iedereen op het internet bedoeld goed. Je computer kan geïnfecteerd raken met virussen of gehackt worden. **Sandboxing** is het isoleren van een programmeeromgeving. De programma's die je erin runt kunnen niet buiten die omgeving komen.

