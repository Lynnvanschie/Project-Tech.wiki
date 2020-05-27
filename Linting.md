# Linting

Een linter is een tool dat code analyseerd en errors, bug of stylistische fouten herkent en registreert. Het is een programma dat jouw code scant voor fouten. Een linter kan helpen door bugs aan te wijzen, waarschuwingen te geven als code misschien niet intuitief is, het geven van suggesties voor best practices, het houden van een consistente code style.

## Codestyle
Door een linter wordt de code consistenter. Gebruik dubbele *of* enkele quotes, wel of geen semi-colons, waar je spaties gebruikt enz.  
Een consistente style zorgt ervoor dat de code makkelijker te lezen is. Ook zorgt een consistente style ervoor dat het makkelijker is om standaard tools aan te nemen voor error checking.

## Common linting tools
Populaire linters zijn:
* JSLint: gebaseerd op Douglas Crockford's *Javascript: the good parts*. Heeft weinig configuratie mogelijkheden. Maar is wel makkelijk om te gebruiken
* JSHint: Heeft meer configuratie mogelijkheden dan JSLint.
* ESLint: Heeft enorm veel configuratie mogelijkheden en kan een autoformat gebruiken om overeen te komen met jouw code formatting style. 

## Intergrating linting
Ik denk dat ESLint een goede optie is om te intergreren met mijn project. Je kan met autoformat een eigen coding style registreren wat ik heel fijn vindt.

## Difference between syntax and stylistic errors
Stylistische fouten zijn fouten die te maken hebben met de code style: enkele of dubbele quotes, wel of geen semi-colons spaties tussen operators enz. Syntax fouten zijn fouten in de syntax van de JavaScript code die voor bugs en fouten in de code kunnen zorgen. Deze fouten kunnen het resultaat meer op een negatieve manier beïnvloeden dan stylistische fouten.

## EditorConfig
Een EditorConfig kan helpen met het onderhouden van een consistente codingstyle. Een EditorConfig is een bestand waarin je bepaalde code styles definieert. Bijvoorbeeld de indent style. Dit is heel handig voor een consistente code style. Je kan een EditorConfig samen gebruiken met een text-editor plugin om de codestyle definitisch toe te passen. Ik ben zeker van plan dit te gebruiken in mijn project om mijn codestyle aan te geven, omdat ik een consistente code style belangrijk vindt en zelf maak je toch per ongeluk foutjes die je zo kan rechtzetten.

## Bronnen
Wikipedia contributors. (2020, 27 april). Lint (software) - Wikipedia. Geraadpleegd op 27 mei 2020, van https://en.wikipedia.org/wiki/Lint_(software)  
Fayock, C. (2019, 9 oktober). What is linting and how can it save you time? Geraadpleegd op 27 mei 2020, van https://www.freecodecamp.org/news/what-is-linting-and-how-can-it-save-you-time/  
Code Style. (z.d.). Geraadpleegd op 27 mei 2020, van https://guide.meteor.com/code-style.html  
JavaScript Linters. (2018, 28 september). Geraadpleegd op 27 mei 2020, van https://gomakethings.com/javascript-linters/  
EditorConfig Team. (z.d.). EditorConfig. Geraadpleegd op 27 mei 2020, van https://editorconfig.org/