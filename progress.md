# Progress

## Week 1

Ik heb een aantal subfolders in de repo voor alle vakken, en ik heb nog een subfolder gemaakt voor mijn onderzoek in mijn project tech folder.
Ik heb ook een .gitignore, README.md en een licence (MIT) aangemaakt en heb verschillende pagina's gemaakt in de wiki
Ook heb ik mijn folder waar mijn JSON package en helloworld.js bestanden inzitten, in mijn Back-End subfolder gezet (genaamd Matching App).

Deze week heb ik ook een Requirement List, Wireframe en flow voor mijn wireframes gemaakt. Naar aanleiding van de feedback van Victor Boucher heb ik mijn test.txt bestanden in mijn subfolders verwijderd (om mijn repo georganiseerder te houden).
Als laatste heb ik deze week wat onderzoek gedaan (opgezocht en gelezen over mijn doelgroep (muziek liefhebbers), en de manieren hoe mensen nieuwe muziek vinden). Dit onderzoek heb ik nog in mijn One Note notities staan, maar heb ik nog niet omgezet naar mijn eigen woorden (ben er wel mee bezig!)

**Gebruikte bronnen:**

GitHub repo van alle vakken (Project Tech, Back-End + de gegeven bronnen bij de opdrachten). Ook heb ik Bram een beetje gevraagd om hulp met het opzetten van Git en de .gitignore en dergelijke, omdat hij eerder klaar was dan ik.
Oh, en mijzelf natuurlijk, veel proberen (trial and error style).

## Week 2

Bij lezen en leren over Express, Routing en Templating, had ik wat moeite in het begin met het Routing gedeelte.
Ik kon goed bijhouden wat er gedaan werd, en ik heb zelf ook een aantal verschillende routes aangemaakt, maar bij het maken van een 404 pagina of een 500 server error pagina, wist ik niet zo goed hoe ik deze tevoorschijn kon halen op de server zelf (om ze te testen). Ik weet dus niet of het gelukt is, en moet denk ik nog wel een paar keer goed me inlezen over hoe dat precies moet.
Ik kreeg namelijk de hele tijd een cannot GET error in plaats van mijn 404 pagina.

Wel is het mij gelukt om te werken met Static Files en deze te koppelen.
Voor het gedeelte van de parameters Req en Res, kan ik het volgen, maar ik zou het nog niet goed uit kunnen leggen ben ik bang, dus ik wil me daar nog even extra op inlezen.

Verder heb ik nog een beetje gezocht voor templating engines, maar ik merkte in eerste instantie dat ik het helemaal niet prettig vond om deze te gebruiken (bijvoorbeeld bij PUG, dat je je html op een andere manier schrijft, zonder tags).
Ik vroeg me daarom af of het gebruiken van een templating engine verplicht was, en in de les heb ik hier een antwoord op gekregen dat dat wel in de les stof zat, en dus inderdaad verplicht was. Maar, dat het echt wel heel erg prettig is om mee te werken. Hierna waren er wat voorbeelden laten zien wat je bijvoorbeeld allemaal kon met zo'n templating engine, en hierna was ik iets meer te spreken over het gebruik hiervan.

Uiteindelijk heb ik gekozen voor Handlebars.js (hbs.js), vanwege dat ik de syntax duidelijk en fijn vindt om mee te werken. Ook is HBS een pre-compiler en een logic-less templating engine, wat het sneller maakt om mee te werken en de loaden.

## Week 3

Ik merkte dat ik toch nog niet helemaal op het juiste niveau was qua kennis van de leerstof, dus ben ik in eerste instantie terug gaan kijken en lezen over alle stof die we al hebben gehad. Ik ben als het waren even opnieuw begonnen, en stap voor stap alles door gaan nemen. Dit hielp me wel erg, want ik was toch wel erg in verwarring van sommige dingen (zoals wat middleware was, hoe je moest routen met express, wat de templating engines precies doen, etc). Ik heb de YouTube videos van [Blok Tech](https://www.youtube.com/channel/UCnatfVfgim0QIuwjx8-PnEQ/featured) bekeken, waaronder de uitleg videos van Danny, en de opnames van Sonja van vorig jaar. Deze hielpen mij erg veel met het begrijpen van de stof.

Ik liep alleen vast bij het gebruiken van de Templating Engine van Handlebars. <br>
Ik had de [uitleg video](https://youtu.be/ffKynpftYJY) gevolgd van Sonja over Templating Engines, maar toen ik haar volgde lukte het me niet om hbs te 'verbinden' als het waren met mijn server. Ik kreeg steeds alleen maar de statische html te zien, en niet de hbs code. Ik heb vervolgens erg lang gezocht naar een oplossing, een stuk code wat ik waarschijnlijk miste of iets dergelijks, maar alles wat ik kon vinden over het gebruik van handlebars was of verouderd (2019 ish, toen nog handlebars-express ), en de uitleg op de website van handlebars zelf kon ik helaas ook niet echt volgen. Ik vond dus veel informatie, maar die allemaal verschillend waren en niet hoe Sonja het deed in ieder geval in haar uitleg video. Daarom ga ik bij de volgende BE les hier nog even wat vragen over stellen.

## Week 4

Ik heb uiteindelijk de zondag voor week 4 (6 maart), en in mijn les van maandag (project tech, 7 maart) en in mijn tussenuur gewerkt aan mijn templating engine handlebars. 

Ik ben uiteindelijk ben ik er achter gekomen dat er niet 1, niet 2 maar 3 versies van handlebars zijn. Ik gebruikte hiervoor handlebars maar werd hier in eerste instantie stapel gek van. Met hulp van Melvin (die aangaf dat handlebars niet met express werkt, maar hbs wel (ik dacht dat dat hetzelfde was)) en heel. erg. veel. onderzoek (artikelen, youtube videos), heb ik er uiteindelijk ervoor gekozen om niet te werken met handlebars, maar met express-handlebars.

Toen ben ik vervolgens veel onderzoek gaan doen naar express-handlebars en heb uiteindelijk een nieuwe (test) map aangemaakt, een [deze](https://youtu.be/HxJzZ7fmUDQ) video gevolgd van de YouTuber Wael Yasmina. Deze heb ik 1 op 1 gevolgd, precies gedaan wat hij deed, maar ik kreeg het nog niet voor elkaar omdat ik de error `TypeError: handlebars is not a function` kreeg. Deze error heb ik uiteindelijk verholpen door een van de comments op die video te volgen, die zei:

> I also got that same error.  I found if I changed "const handlebars = require('express-handlebars');" to "const { engine } =  require('express-handlebars');" and changed the engine at set.engine from handlebars to engine, then the code worked.  Hope that helps :)
>
> — Daniel H, responding to Snus Fika

Deze verandering heeft mij geholpen, en toen werkte het test mapje helemaal (inclusief partials). Hierna heb ik de dingen die ik bij de youtube tutorial heb gedaan, over gedaan in mijn Blok-Tech repo. Het werkte in eerste instantie niet, maar dat bleek een typo te zijn. Hierna deed hij het (na 3 volle dagen er aan werken) gelukkig wel!!

Na eindelijk een werkende Template Engine te hebben, ben ik gelijk aan de slag gegaan met het maken van de pagina's voor mijn Matching Applicatie.
Ik heb de pagina layout gemaakt en in de weer gegaan met de header (incl navigatie, hamburger menu en interactief met JS). Ik ben best trots op mezelf, heb binnen een half uur een werkende hamburger menu gemaakt in express-handlebars en JS!
Nu nog de rest van de pagina haha!

Ik heb deze week een klein feedback gesprekje gehad met Samantha van Zandwijk, en ik had al bij haar aangegeven dat ik aardig achter liep met alles. Ze gaf me toen te tip om voor m'n wiki er nog even voor te zitten, deze bij te vullen, en eventueel me te focussen op 1 of 2 vakken en de rest bij de herkansing te pakken. Ze gaf me voor de rest nog de tip om mijn README aan te vullen met nog een "how to install" stukje, om aan te geven hoe mensen mijn code en mijn programma kunnen zien, en eventueel een afbeelding van hoe mijn database er achter de schermen uitziet. Mocht ik er tijd voor hebben zei ze dat het misschien ook leuk is om een kleine banner te maken voor mijn readme, maar alleen als ik er nog aan toe kom. Verder heb ik deze week gewerkt aan het bijvullen aan mijn wiki.

## Week 5

Deze week ga ik kei hard werken het nog te proberen om alles af te krijgen. Ik ga mijn wiki volledig aanvullen en probeer zo veel mogelijk te werken aan mijn applicatie. Wel heb ik tijdens de laatste les van Project Tech voor de eerste deadline (individuele opdracht), het voor elkaar gekregen om mijn applicatie live te deployen met Heroku.

## Week 6

## Week 7

## Week 8