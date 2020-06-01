# Linting

Een linter is een tool dat code analyseert en errors, bugs of stylistische fouten herkent en registreert. Het is een programma dat jouw code scant voor fouten. Een linter kan helpen door bugs aan te wijzen, waarschuwingen te geven als code misschien niet intuïtief is, het geven van suggesties voor best practices, het houden van een consistente code style. 

## Codestyle
Door een linter wordt de code consistent. Een linter geeft aan of je dubbele *of* enkele quotes gebruikt en implementeert dit door het hele document. Hetzelfde geldt voor bijvoorbeeld het gebruik van semi-colons en spaties. Door dit soort dingen consistent te gebruiken in een document zorgt voor een consistente codestyle. En een consistente codestyle zorgt ervoor dat de code makkelijker te lezen is. Ook is het makkelijker om standaard tools te gebruiken voor error checking.

## Common linting tools
Populaire linters zijn:
* JSLint: gebaseerd op Douglas Crockford's *Javascript: the good parts*. Heeft weinig configuratie mogelijkheden. Maar is wel makkelijk om te gebruiken
* JSHint: Heeft meer configuratie mogelijkheden dan JSLint.
* ESLint: Heeft enorm veel configuratie mogelijkheden en kan een autoformat gebruiken om overeen te komen met jouw code formatting style. 

## Intergrating linting
Ik heb gekozen voor ESLint. Ik heb voor deze codelinter gekozen omdat je meer mogelijkheden hebt vergeleken met JSLint en JSHint. Er zijn voor ESLint enorm veel rules beschikbaar die je kan gebruiken om de linter te configureren. Hiermee kan je ESLint heel goed instellen naar jouw wensen en ben je niet afhankelijk van regels die ingesteld zijn door anderen. Dit betekent ook dat je rules uit kan zetten als jij ze niet vind bevallen. Wat ik ook heel fijn vind aan ESLint is dat er veel documentatie beschikbaar is, dit helpt niet alleen bij het installeren maar ook bij het gebruik. Dit vind ik heel fijn, omdat ik nog nooit een linter gebruikt hebt. En dan is een uitgebreide, duidelijke heel fijn en handig.

## Difference between syntax and stylistic errors
Stylistische fouten zijn fouten die te maken hebben met de codestyle: gebruik je enkele of dubbele quotes? Wel of geen semi-colons? Enz. Dit soort fouten hebben niet altijd invloed op de werking van een applicatie: als een applicatie een paar semi-colons mist betekent dit niet dat de applicatie niet werkt, maar dit soort kleine fouten kunnen wel voor bugs zorgen. Dit kan je voorkomen door een linter te gebruiken.

Syntax fouten zijn fouten in de syntax van de JavaScript. De JavaScript syntax is een set regels die aangeven hoe JavaScript gestructureerd moet worden. Fouten in de syntax beïnvloeden de werking van een applicatie direct. Maar veel van deze fouten kunnen opgevangen worden door een linter te gebruiken.

## EditorConfig
Een EditorConfig kan helpen met het onderhouden van een consistente codestyle. Een EditorConfig is een bestand waarin je bepaalde code styles definieert. Bijvoorbeeld de indent style. Dit is heel handig voor een consistente code style. Je kan een EditorConfig samen gebruiken met een text-editor plugin om de codestyle toe te passen. Ik vind een editorconfig heel fijn, omdat het zorgt voor een consistente codestyle. Maar ook omdat je per verschillend filetype een andere codestyle kan aangeven.

## Bronnen
Wikipedia contributors. (2020, 27 april). Lint (software) - Wikipedia. Geraadpleegd op 27 mei 2020, van https://en.wikipedia.org/wiki/Lint_(software)  
Fayock, C. (2019, 9 oktober). What is linting and how can it save you time? Geraadpleegd op 27 mei 2020, van https://www.freecodecamp.org/news/what-is-linting-and-how-can-it-save-you-time/  
Code Style. (z.d.). Geraadpleegd op 27 mei 2020, van https://guide.meteor.com/code-style.html  
JavaScript Linters. (2018, 28 september). Geraadpleegd op 27 mei 2020, van https://gomakethings.com/javascript-linters/  
EditorConfig Team. (z.d.). EditorConfig. Geraadpleegd op 27 mei 2020, van https://editorconfig.org/
List of available rules. (z.d.). Geraadpleegd op 27 mei 2020, van https://eslint.org/docs/rules/