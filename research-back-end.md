# Research - Back-End Development

Een gedeelte van mijn research van Back-End Development zal verspreidt staan over mijn wiki. Op deze pagina zal ik ook naar alle onderdelen linken (per week ingedeeld), maar zal ik ook mijn eigen onderzoek hier plaatsen, zodat alles ook op deze pagina mooi overzichtelijk komt te staan.

## Inhoudsopgave
- [Week 1](https://github.com/YaraPrins/blok-tech/wiki/research-back-end/#week-1)
  - [Front-End vs Back-End](https://github.com/YaraPrins/blok-tech/wiki/research-back-end#front-end-vs-back-end)
  - [Node.js](https://github.com/YaraPrins/blok-tech/wiki/research-back-end/#nodejs)
  - [NPM](https://github.com/YaraPrins/blok-tech/wiki/research-back-end/#npm) 
    - [(dev)Dependencies](https://github.com/YaraPrins/blok-tech/wiki/research-back-end#devdependencies)
    - [Updaten en taken uitvoeren](https://github.com/YaraPrins/blok-tech/wiki/research-back-end#updaten-en-taken-uitvoeren)
  - [Modules](https://github.com/YaraPrins/blok-tech/wiki/research-back-end/#modules)
  - [Versioning](https://github.com/YaraPrins/blok-tech/wiki/research-back-end/#versioning)

- [Week 2](https://github.com/YaraPrins/blok-tech/wiki/research-back-end/#week-2)
  - [Servers](https://github.com/YaraPrins/blok-tech/wiki/research-back-end/#servers)
    - [Express](https://github.com/YaraPrins/blok-tech/wiki/research-back-end/#express)
    - [Server opstarten met Express](https://github.com/YaraPrins/blok-tech/wiki/research-back-end#server-opstarten-met-express)
  - [Routing](https://github.com/YaraPrins/blok-tech/wiki/research-back-end/#routing)
  - [Middleware](https://github.com/YaraPrins/blok-tech/wiki/research-back-end/#middleware)
  - [Static Files](https://github.com/YaraPrins/blok-tech/wiki/research-back-end/#static-files) 
  - [Templating & Templating Engines](https://github.com/YaraPrins/blok-tech/wiki/research-back-end/#templating--templating-engines)
    - [Dynamic Info](https://github.com/YaraPrins/blok-tech/wiki/research-back-end/#dynamic-info)
    - [Partials](https://github.com/YaraPrins/blok-tech/wiki/research-back-end/#partials)
  - [Request, Response & Headers](https://github.com/YaraPrins/blok-tech/wiki/research-back-end/#request-response--headers)
  - [Routes & Route Parameters](https://github.com/YaraPrins/blok-tech/wiki/research-back-end/#routes--route-parameters)
    - [req.params](https://github.com/YaraPrins/blok-tech/wiki/research-back-end/#reqparams)

- [Week 3](https://github.com/YaraPrins/blok-tech/wiki/research-back-end/#week-3)
  - [HTTP](https://github.com/YaraPrins/blok-tech/wiki/research-back-end/#http)
  - [URL](https://github.com/YaraPrins/blok-tech/wiki/research-back-end/#url)
  - [Status Codes & Message](https://github.com/YaraPrins/blok-tech/wiki/research-back-end/#status-codes--message)
  - [(Request) Methods](https://github.com/YaraPrins/blok-tech/wiki/research-back-end/#request-methods) 
  - [Slug](https://github.com/YaraPrins/blok-tech/wiki/research-back-end/#slug)
  - [Body-Parser & Multer](https://github.com/YaraPrins/blok-tech/wiki/research-back-end/#body-parser--multer)
    -[Body-Parser](https://github.com/YaraPrins/blok-tech/wiki/research-back-end/#body-parser)
    -[Multer](https://github.com/YaraPrins/blok-tech/wiki/research-back-end/#multer)

  - [Database (MongoDB)](https://github.com/YaraPrins/blok-tech/wiki/research-back-end/#database-mongodb)
    - [Connecting to MongoDB](https://github.com/YaraPrins/blok-tech/wiki/research-back-end/#connecting-to-mongodb)

- [Week 4](https://github.com/YaraPrins/blok-tech/wiki/research-back-end/#week-4)  
  - [SQL & NoSQL](https://github.com/YaraPrins/blok-tech/wiki/research-back-end/#sql--nosql)
  - [Data modelling](https://github.com/YaraPrins/blok-tech/wiki/research-back-end/#data-modelling)
  - [CRUD](https://github.com/YaraPrins/blok-tech/wiki/research-back-end/#crud)

## Week 1

### Front-End vs Back-End

In de wereld van Web Development zijn de talen HTML, CSS en JavaScript onmisbaar. Maar, er is bij JavaScript een verdeling te maken tussen front-end JavaScript, en back-end JavaScript.

Front-end JavaSript richt zich meer op de client-side van de code (code wat de gebruiker, de client, uiteindelijk gaat zien en mee kan interacteren) en back-end JavaScript richt zich op de server-side van de code (code wat de gebruiker niet meteen ziet, en gaat om het communiceren met servers en databases en dergelijke).

Om JavaScript te gebruiken heb je een compiler nodig, wat vaak je webbrowser is. Maar, er zijn ook manieren om JavaScript zonder browsers te kunnen gebruiken, zoals met Node.js

### Node.js

Node.js is gebouwd op de V8 JavaScript engine van Chrome, en is een non-browser environment die het makkelijker maakt om (bijvoorbeeld) je server te schrijven. Het is een open-source, cross-platform run-time environment voor het uitvoeren van JavaScript code, specifiek voor de server-side kant.

Omdat Node.js op je eigen computer draait, kan je werken met je filesystem en kan je bijvoorbeeld ook bestanden aanmaken. Je kan dus ook als het waren praten met dingen die op je computer staan. Dit kan dus ook bijvoorbeeld je network zijn, je bluetooth, wi-fi, etc.

Je hoeft met Node.js, omdat het een non-browser environment is, niet te werken met de developer tools in je browser, maar kan je werken met de terminal die op je computer staat.

Hieronder een mooi schema te zien met wat verschillen tussen de browser JS en node JS:

<img src="https://user-images.githubusercontent.com/27287809/161957663-c61778a1-289b-4a86-91a2-9d5eb79e8d28.png" width="600"/>

>
> Bron afbeelding
>
> Rouwhorst, S. (z.d.). Back-End lab 1, 21–22. GitHub. Geraadpleegd op 6 april 2022, van https://github.com/cmda-bt/be-course-21-22/blob/main/slides/be_lab-1_21-22.pdf
>

Je kan dus bijvoorbeeld met JavaScript in de browser dingen ophalen via de DOM (document object model), maar met node kan je dat niet, want er is geen DOM om dingen in op te halen (aangezien je niet in de browser werkt). Andersom, kan je dingen uit je FileSystem ophalen met node, maar niet met de browser.

Het voordeel van het gebruiken van Node.js voor Back-End Development is dat veel developers weten hoe JavaScript werkt, dus als je iets voor de server wilt schrijven, pik je dat snel op omdat je de taal al kent. JavaScript is ook een snelle taal, en is event-based en is ook non-blocking (later meer over die termen). 

Met het installeren van Node.js, komt ook automatisch NPM erbij kijken.

### NPM

NPM staat voor Node Package Manager en is dus (zoals de naam het al zegt) de package manager voor Node.JS. Je krijgt bij NPM een command line client (ook genaamd npm), en een online database van packages, genaamd de NPM Registry.

Packages (of modules in het Nederlands), kunnen zelf geschreven worden, maar kunnen ook ergens anders vandaan gehaald worden. Deze staan dus allemaal in de NPM Registry.

NPM heeft voor die registry ook hun eigen website genaamd [npmjs.com](https://www.npmjs.com/), en hier kan je ook oneindig veel packages vinden die je met een `npm install` command in je terminal kan downloaden.

De broncode die bij (veel van) die packages hoort staat op GitHub.

In een Node.JS project worden alle packages die gebruikt worden opgeslagen in een `package.json` bestand (die in de root van je project staat), onder de namen `dependency` of `devDependency`.

Om een package te installeren met NPM gebruik je in je terminal de command `npm install <naam-module>`. Als een project een `package.json` bestand heeft, kan je alle packages die daar in staan downloaden via `npm install`.

Het downloaden van een package maakt in een `package.json` bestand automatisch een `node_modules` map aan, als hij niet al bestaat.

(om een package.json bestand aan te maken, gebruik je de commands `npm innit` of `npm init -y` als je alle vragen met ja wilt beantwoorden en dus snel een bestand wilt aanmaken.)

#### (dev)Dependencies

Je kan packages op verschillende manieren installeren, zoals met `--save-dev` ( `-D`), `--no-save`, `--save-optional` (`-O`) of `--no-optional`.

>
> Ook is er een optie om de package globaal op je computer te installeren, met `npm install -g <naam-module>`. Deze globale package komt daarom dus ook niet in je node_modules ze staan. 
> Een package zou globaal geïnstalleerd moeten worden als het van een uitvoerbaar command voorziet, dat je kan uitvoeren in de Command Line Interface, en herbruikbaar is voor verschillende projecten.
>

Met `--save-dev` installeert hij de package als _devDependency_, met `--no-save` installeert hij de package, maar voegt hem niet toe aan de _dependencies_ in `package.json`, met `--save-optional` installeert hij de package en voegt hij hem toe in `package.json` onder _optionalDependencies_, en `--no-optional` zorgt het ervoor dat er geen dependencies worden geïnstalleerd die optioneel zijn.

Het verschil tussen _devDependencies_ en _dependencies_ is dat de eerste development tools bevat, zoals een testing library, terwijl de laatste gebundeld is met de app in productie.

Met de _optionalDependencies_ is het zo dat build failures van de dependency er niet voor zorgen dat de installatie zal mislukken.  

#### Updaten en taken uitvoeren

Om packages te updaten kan je de commands `npm update` invoeren om bij iedere package te kijken of er updates beschikbaar zijn, of met `npm update <naam-module>` om voor één specifieke package te kijken.

Om een taak uit te voeren gebruik je het command `npm run <taak-naam>`

### Modules

Zoals eerder gezegd kunnen packages (modules) gemaakt worden door jouzelf, of door iemand anders. Als ze gemaakt zijn door iemand anders is deze package waarschijnlijk terug te vinden in het [NPM Registry](https://www.npmjs.com/) en kan je deze bekijken en staat er uitgelegd hoe je deze moet installeren en gebruiken.

Over het algemeen, om een package te gebruiken in jouw eigen project (of je eigen package voor verschillende projecten), moet je die package gaan `requiren`. Dit houdt in dat je eigenlijk tegen jouw project zegt, voordat je dit project uitvoert, _moet_ ik deze packages kunnen gebruiken.

Om packages te kunnen laten gebruiken door andere mensen, moet jij dan die package ook exporteren ( met `<module>.exports = sum`), zodat andere hem kunnen requiren (met `const sum = require('./sum.js')`). 

een goed voorbeeld is bijvoorbeeld dit:

<img src="https://user-images.githubusercontent.com/27287809/161970828-63f03bd7-d6fb-4c8a-9a34-488229263aa7.png" width="600"/>

>
> Bron afbeelding
>
> Rouwhorst, S. (z.d.). Back-End lab 1, 21–22. GitHub. Geraadpleegd op 6 april 2022, van https://github.com/cmda-bt/be-course-21-22/blob/main/slides/be_lab-1_21-22.pdf
>

Het handige van dit voor jezelf, is dat je je code op kan delen in verschillende pakketjes, en deze dus kan exporteren en ergens anders weer hergebruiken. Zo blijft je code structuur geordend en raak jij zelf dus niet in de war als je vele regels aan code gaat schrijven. De andere reden om dit te gebruiken is dus vanwege het hergebruiken van andermans code, zodat jij dit zelf niet meer hoeft te doen - scheelt jou weer tijd!

### Versioning

Bij het installeren van packages met NPM, die dan in je (dev)Dependencies komen te staan, komen ook nummers achter de naam van de package. Deze nummers worden ookwel _semver_ (semantic versioning) genoemd, en zijn het versienummer van die package.

Versie nummers worden als volgt opgebouwd:

"version": "^2.5.1", waarbij het eerste getal van die reeks (2), de _major_ update is, de middelste (5) de _minor_ update is, en de laatste (1) de _patch_ update.

De `^` in die reeks houdt in dat het "die versie of later" moet zijn.

Major updates houden in dat je iets toevoegt wat wellicht dingen kan breken, een grote verandering, het veranderd de API wat niet backwards-compatible is.

Minor updates houden in dat je een nieuwe functionaliteit toevoegt, wat niets breekt, maar dus een nieuwe feature is voor je project.

Patch updates houden in dat je geen nieuwe functionaliteiten toevoegt, het breekt niets, maar is bijvoorbeeld een kleine bug fix. 

Elke keer als je een update doet, gaat het getal wat bij de update hoort omhoog met 1.

>
> Bronnen
>
> 
>

## Week 2

### Servers

Zoals eerder gezegd werken we bij Back-End Development aan de "server-side" van JavaScript. Maar, hoe werkt zo'n nou precies?

Je hebt een browser, en deze vraagt iets op (hij doet een request), en gaat dan via wifi / internet kabel, naar een modem, naar een internet kabel naar je provider, en gaat hij over het internet, naar een webserver toe. Deze webserver geeft je een bepaalde response terug. De browser vraagt dus iets op (request) en de server serveert iets terug (response). Servers zijn eigenlijk machines die ergens in de wereld staan, die continu aan het wachten is op requests van een client.

<img src="https://user-images.githubusercontent.com/27287809/161983631-c00136fb-af7a-4fd2-b8bb-9552aaf24a51.png" width="600"/>

>
> Bron afbeelding
>
> Rouwhorst, S. (z.d.). Back-End lab 2, 21–22. GitHub. Geraadpleegd op 6 april 2022, van https://github.com/cmda-bt/be-course-21-22/blob/main/slides/be_lab-2_21-22.pdf
>

Een HTTP server bestaat uit twee delen, namelijk de `header` en de `body` (niet te verwarren met de header en body van een HTML bestand), maar hier ga ik later nog op in.

#### Express

Je kan zelf een server schrijven door middel van bijvoorbeeld Express. Express is een framework, een NPM package, die het makkelijker maakt om (bijvoorbeeld) je server te schrijven.

#### Server opstarten met Express

Om een server (die je uiteindelijk kan zien in je browswer) te kunnen opstarten heb je `npm` en `express` nodig. Ik heb hierboven al het een en ander verteld over NPM, en zal hier dus niet te veel bij stil staan. 

Om überhaupt iets te kunnen doen met een server, NPM of Express, hebben we een nieuw JavaScript document nodig, laten we die `server.js` noemen. Met het openen van deze server.js kan je ook een `package.json`aanmaken door `npm innit` te typen (dit is ervan uitgaand dat je NPM al hebt geïnstalleerd).

Express is een package van NPM die we kunnen installeren met `npm install express`. Na dit gedaan te hebben zie je dat je bij je `package.json` onder _dependencies_ express hebt staan, en dat er een `node_modules` map is aangemaakt.

In je `server.js` bestand kan je vervolgens de volgende code schrijven om express te requiren en te kunnen gebruiken:

```
const express = require('express')
const app = express()
const port = 3000
```

Met die eerste regel zeg je dus tegen je `server.js` dat je je code alleen kan gebruiken, als je express hebt geïnstalleerd. Vervolgens geef je met de tweede regel aan de variabelen `app` een bepaald object mee vanuit Express genaamd `express()`, en geef je in de derde regel aan de variabelen `port` een waarde mee van 3000. 

Laten we het volgende stuk code schrijven:

```
app.get('/', (req, res) => {
  res.send('Hello World!')
})

app.listen(port, () => {
  console.log(`Example app listening on port ${port}`)
})
```

>
> Bron code
>
> Express “Hello World” example. (z.d.). Express. Geraadpleegd op 6 april 2022, van https://expressjs.com/en/starter/hello-world.html
>

Hier staat met `app.get`, dat hij van de variabelen `app` (met de waarde van het object `express()`), een bepaalde methode moet uitvoeren genaamd `.get()`. Vervolgens laat je weten wat hij precies moet doen daarmee, en in dit geval geef je in de parameters van deze methode twee dingen mee, de eerste (`'/'`) is de path (of route) van de URL in je webbrowser. Als er alleen een / staat, houdt dit in dat hij iets moet doen met de root url. De tweede parameter is een callback en in dit geval is dat een functie, die zelf twee parameters mee krijgt van `req` en `res` (van `request` en `response`). Deze functie zegt vervolgens dat hij iets moet versturen, namelijk "hello world!".

Het laatste stuk van de code, `app.listen` maakt ook gebruik van een methode van Express, `.listen()`. Deze krijgt ook twee parameters mee, een port waarde (die hier gedeclareerd is als 3000), en callback (een functie). In deze functie wordt er in dit geval iets naar de console verstuurd met `console.log`, waarbij je schrijft: "Example app listening on port 3000". 

Deze 3000 staat niet echt in de code, maar is wel wat er uitkomt als je dit uitvoert. Het stukje van deze code maakt gebruik van zogenaamde `template literals`, en kan je herkennen aan `${}` met tussen de {} een naam van een variabelen. Als deze variabelen dan veranderd, veranderd dit stukje code dus ook gelijk mee (stel je zegt `port = 4000`, dan zegt hij dus ook in de `console.log`: "listening on port 4000").

Je kan ook methodes gebruiken om bijvoorbeeld iets te versturen (`.put()`) of te verwijderen (`.delete()`). Dit zijn HTTP Methods (later meer over dit onderwerp).

### Routing

Ik had het hiervoor al eventjes over de route van de server (in het voorbeeld hierboven stond bijvoorbeeld `app.get('/',`, waarvan '/' de route of path is). Je kan op verschillende manieren deze route aangeven, zoals bijvoorbeeld `/movies`, waar als iemand dan in hun URL balk `localhost:<portnummer>/movies` in typt, dat je dan daar iets mee gebeurd. 

Je kan ook aparte routes maken voor wanneer er pagina niet bestaat (met een status 404 pagina), of als de server even niet werkt (een status 500 pagina).

Bijvoorbeeld:

```
app.use(function (req, res, next) {
  res.status(404).send('Sorry! Can\'t find that!')
});
```

of 

```
app.use((err, req, res, next) => {
  console.error(err.stack)
  res.status(500).send('Something broke!')
})

```

### Middleware

Middleware is een functie of programma, wat gaat runnen tussen het moment dat de server de request van de client binnen krijgt, en het moment dat de server een response terug stuurt van die request.

<img src="https://user-images.githubusercontent.com/27287809/162433626-25cae495-9eab-4f21-9163-668e61c705da.png" width="600"/>

>
> Bron afbeelding
>
> TheNetNinja. (2020, 23 juni). Node.js Crash Course Tutorial #8 - Middleware. YouTube. Geraadpleegd op 8 april 2022, van https://www.youtube.com/watch?v=_GJKAs7A0_4&feature=youtu.be
>

Je kan meerdere stukken middleware hebben in de tijd tussen de request en de response. Vaak wordt de `app.use(func)` gebruikt om middleware mee te runnen, maar in principe is de `app.get('/', func)` ook een stuk middleware, aangezien dit ook een functie is die zich afspeelt tussen de request en de response.
Het verschil tussen de `app.get` en `app.use` zit hem in dat bij `app.get` er alleen een functie uitgevoerd wordt voor een `get` request voor een bepaalde route, en de `app.use` wordt voor elke soort request gebruikt voor alle routes, inclusief `post` requests.

Middleware wordt in onze code ook (zoals we al gewend zijn) van boven naar beneden gelezen en wordt dus ook van boven naar beneden uitgevoerd. Volgorde maakt dus uit in dit geval! Middleware blijft doorgaan met lezen tot het proces verlaten wordt, of wanneer er een response wordt mee gegeven.

Bijvoorbeeld je hebt de volgende middleware staan wanneer je een `request` doet naar de route '/' :

```
\\ Request naar de route '/'

app.use(func)
app.get('/', func)
app.use(func)
```

Bij dit stuk code, wordt alleen de eerste twee stukken middleware uitgevoerd. Dit omdat wanneer hij van boven naar onder leest, de eerste `app.use` tegenkomt, die uitvoert, naar de volgende gaat, wat een `app.get` is. Deze `app.get` matched de route van de request, en hierin wordt een response mee gegeven. Hierbij eindigt dan de middleware bij dat stuk. De laatste middleware van `app.use` wordt daarom niet uitgevoerd.

Om naar de volgende stuk middleware te komen moet je iets extra's toevoegen in de parameters van je middleware, genaamd `next`, wat een functie is binnenin Express. Met `next` geef je aan dat na dit stuk middleware, de volgende middleware gebruikt moet worden. Je geeft dus een extra parameter mee aan je middleware (na `req` en `res`), en vervolgens aan het einde van je stuk middleware code, roep je die aan door `next()` te schrijven.

Als je niet gebruik maakt van de `next` functie in je middleware, blijft je web browser hangen, aangezien hij niet weet waar hij vervolgens heen moet gaan of wat hij moet doen. 

De enige plek waar je geen `next` hoeft te gebruiken is bij middleware waar je een response terug stuurt

Het gave van middleware is dat je ook gebruik kan maken van je `req` of `res` parameters, door die in je middleware code te accessen

### Static Files

Statische bestanden zijn bestanden die niet veranderen (zoals een HTML bestand). Deze bestanden stuur je gelijk naar de client en hoeft er niets meer te gebeuren.

In je mappen structuur van je project maak je (op de hoogte van je `server.js`) een map aan genaamd 'static' of 'public', en hier zet je dan je statische bestanden, zoals je `.html` of `.css` bestanden.

Vervolgens kan je in je `server.js` aangeven door middel van Express, dat je een mapje hebt met statische bestanden, en dat hij daar in moet gaan zoeken als hij een statische HTML pagina wilt laten zien. Dit doe je door dit te schrijven:

`app.use('/static', express.static('static'));`

Met dit regeltje middleware zeg je dus dat Express alle bestanden die in het mapje 'static' staan, statische bestanden zijn en deze vanaf dat mapje moet serveren. Afbeeldingen zijn ook voorbeelden van statische bestanden, en omdat je die bestanden in een static map zet, blijft de server die serveren. Je hoeft daar verder niets meer mee te doen en om die reden kan je die bestanden ook in de HTML gebruiken. 

### Templating & Templating Engines

Templating is een manier van dynamische data te schrijven voor jouw code. Dit kan gedaan worden door Templating Engines, zoals Pug, Handlebars, EJS en nog meer.

Templating Engines zorgen ervoor dat je een statische template bestand in je applicatie kan gebruiken, en vervangt variabelen in een template file met echte waardes, vervolgens transformeert hij de template in een HTML bestand die weer verstuurd wordt naar de gebruiker.



#### Dynamic Info

#### Partials

### Request, Response & Headers

Eerder sprak ik al een beetje over het communiceren tussen de browser en de server, waarbij de browser een request doet ("ik heb een index.html nodig!") en waarbij hij dan over het internet naar een server toe gaat en die geeft dan een response ("oké! Hier heb je een index.html"). Dit communiceren tussen de client en de server gaat door middel van HTTP.

Onderwater ziet dat er een beetje zo uit:

Tijdens het maken van een request kunnen er een aantal dingen meegestuurd worden. Zoals de taal waarin de request geschreven is, wat de host is (de url waar je iets opvraagt), en eventueel de geaccepteerde taal.

<img src="https://user-images.githubusercontent.com/27287809/162181965-fe0aaae7-a1cb-451e-b100-e419e474e6c6.png" width="600"/>

>
> Bron afbeelding
>
> Blok Tech. (2020, 4 december). Request & Response (http) - be(). YouTube. Geraadpleegd op 6 april 2022, van https://www.youtube.com/watch?v=IS3HRyUXJX0&feature=youtu.be
>

Met de response komen er ook een flink aantal dingen terug. De response wordt opgedeeld in twee delen, de `header` en de `body`. In de header krijg je de status code, de datum waarop dat verstuurd wordt, wanneer het voor het laatst bewerkt is, hoe veel bytes de content heeft (content-length) en wat het bestandstype is (content-type).

De body van de response die je terug krijgt, is dan echt het gene wat je terug krijgt - zoals bijvoorbeeld de HTML of CSS.

<img src="https://user-images.githubusercontent.com/27287809/162182793-e2c87270-57f1-4f3f-800c-655bded33e72.png" width="600"/>

>
> Bron afbeelding
>
> Blok Tech. (2020, 4 december). Request & Response (http) - be(). YouTube. Geraadpleegd op 6 april 2022, van https://www.youtube.com/watch?v=IS3HRyUXJX0&feature=youtu.be
>

De content-types (bestandstypes), worden ook wel "MIME Types" genoemd. Een Mime type kan dus bijvoorbeeld zijn "text/html", of "text/css", maar ook "image/jpeg" of ""video/mp4".

>
> Verschillende soorten MIME Types:
>

| Type | Subtype |
|:---|---|
| Text | text/plain, text/html, text/javascript, ... |
| Image | image/jpeg, image/png, ... |
| Audio | audio/webm, audio.ogg, ... |
| Video | video/webm, video.ogg, ... |
| Application | application/pdf, application/octet-stream, ... | 

### Routes & Route Parameters

Je kan ook dynamisch een bepaalde route meegeven, als je bijvoorbeeld voor veel verschillende pagina's een route wilt aanmaken wat eigenlijk dezelfde pagina is met andere informatie. Bijvoorbeeld als je detailpagina's wilt aanmaken voor veel verschillende films, je wilt niet voor elke film een aparte route aanmaken. Dit kan simpeler door te werken met _route parameters_. 

Route parameters zijn benoemde URL-segmenten die worden gebruikt om de waarden vast te leggen die zijn opgegeven op hun positie in de URL.

Bijvoorbeeld:

Dit kan je doen door bij de route `/home/:<naam>`, mee te geven, waarbij <naam> zelf gekozen kan zijn (bijvoorbeeld `/:id`, of `/:username`).

#### req.params

Je kan deze route parameter vervolgens accessen door middel van `req.params.<naam-parameter>` (in het geval van het voorbeeld zou dit dan zijn `req.params.id`.

>
> Bronnen
>
> 
>

## Week 3

### HTTP

HTTP staat voor Hypertext Transfer Protocol. HTTP is dus de manier hoe bijvoorbeeld HTML, CSS en dergelijke verstuurd worden. Het is erg goed in tekst gebaseerde bestandstypes, maar ook erg goed met afbeeldingen en videos.

### URL

Om de bestandstypes van het HTTP op te vragen, heb je een URL nodig. URL staat voor Uniform Resource Locator, en is dus een referentie naar het bestand wat je nodig hebt.

Een voorbeeld hoe zo'n URL is opgebouwd:

<img src="https://user-images.githubusercontent.com/27287809/162179241-39aa687a-b272-4f12-83aa-bac3490ac54c.png" width="600"/>

>
> Bron afbeelding
>
> Rouwhorst, S. (z.d.). Back-End lab 3, 21–22. GitHub. Geraadpleegd op 6 april 2022, van https://github.com/cmda-bt/be-course-21-22/blob/main/slides/be_lab-3_21-22.pdf
>

Het eerste gedeelte is het gedeelte waar de server op leeft. Dat gedeelte bestaat uit het protocol (HTTP of HTTPS als je een beveiligde verbinding hebt), een (sub)domein, en een portnummer, maar dit portnummer wordt vaak weg gelaten. 

Daarna kom je op het gedeelte van de route, wat bestaat uit het pad en eventueel een query (als je bijvoorbeeld iets aan het zoeken bent). 

Als laatste heb je soms ook nog het browser gedeelte, met een fragment, wat je vaak ziet als je ergens op klikt wat gelinkt is naar een `id` op die pagina.

### Status Codes & Message

Een HTTP response kan verschillende statuscodes bevatten, waarvan 200 het meest voorkomende is. Een status code van 200 betekend namelijk dat het een succes is, het is allemaal OK.

Er zijn vijf categorieën aan status codes:

- Information
- Success
- Redirect
- Client error
- Server error

Deze categorieën hebben ook allemaal hun eigen bereik aan codes. Hieronder een klein schemaatje met wat voorbeelden er achter.

| Categorie | Bereik | Voorbeeld |
|:---|---|---|
| Information | 1.. | 101 Switching Protocols |
| Success | 2.. | 200 OK, 201 Created |
| Redirect | 3.. | 301 Moved Permanently |
| Client error | 4.. | 400 Bad Request, 404 Not Found |
| Server error | 5.. | 500 Internal Server Error |

### (Request) Methods

Er zijn een aantal verschillende soorten HTTP Methods: Create, Read, Update, Delete (CRUD).

Create methodes zijn `PUT` of `POST`, bij Read is dat `GET`, Update heeft `PATCH`, en Delete `DELETE`.

Met `PUT` of `POST` verstuur je iets naar de server, zoals bijvoorbeeld een formulier of een bestand, met `GET` haal je iets op van de server (html pagina, afbeelding, etc). Met `DELETE` verwijder je iets van de server.

Het concept wat we gewend zijn met GET, is redelijk hetzelfde met andere HTTP methodes. Als je bijvoorbeeld een formulier hebt waarbij je iets kan toevoegen of versturen, moet je in je `form` tag, vertellen dat het een POST methode is, (met `method=post`). Dit zorgt ervoor dat je een POST request kan sturen. Bij het stukje `action=/` zet je dan de route waar hij dit naartoe moet versturen.

Met het gebruiken van een formulier die je met POST verstuurd, zijn de `name` attributen van een invoerveld extra belangrijk, aangezien wat je daaraan hebt mee gegeven, dat zijn de dingen die je op kan vragen in je server.

Vervolgens kan je in je server (bijvoorbeeld `server.js`), bij het stukje `express()`, een `post` route toevoegen, door middel van `.post('/', add` waarbij de gewenste route geschreven wordt achter de / . 

De `add` in dat stukje is een functie, waarbij je schrijft wat er precies moet gebeuren. In deze functie wordt er gekeken naar wat er in het `req` object staat, (`req.body` met de hulp van body-parser, met achter de req.body, de attributen die je hebt aangegeven in de invoervelden van het formulier - wat er achter de `name=` stukken komt).

Het `req` object heeft erg veel informatie, maar daarin staat onder andere de `body`, en in die `body` staat de informatie die is ingevoerd in het formulier.

Dit ging vooral over het uploaden van stukken tekst (invoervelden van formulieren bijvoorbeeld), maar als je bestanden wilt versturen heb je daar Multer voor nodig. Je moet, om Multer te gebruiken, je formulier een klein beetje aanpassen. Je moet namelijk naast de `name` en `method` attribuut, ook het `enctype` attribuut meegeven, en bij je inputtype moet je `file` neer zetten, en wat voor soort bestand er dan geaccepteerd wordt (zoals bijvoorbeeld `accept=image/`). Met het gebruiken van Multer kan je dan ook gebruik maken van `req.file`, ipv `req.body`. Later nog meer over Body-Parser en Multer.
 
### Slug

Een slug is het laatste gedeelte van de URL, wat een unieke string aan karakters bevat en die de bron identificeert die door die web server geserveerd wordt. Het is dus een unieke identificatie voor die bron. Een slug maakt altijd gebruik van een limited charset, die alleen maar kleine letters en cijfers gebruikt en gebruikt maakt van `-` in plaats van spaties.

Sommige websites maken gebruik van een random gegenereerde set aan tekens, maar een slug kan ook een leesbare variant zijn van je route. Bijvoorbeeld als je "dfasd12kdjs00-123kd" in je url hebt staan, je dit ook kan schrijven als bijvoorbeeld "blog-about-slug-2022". Dit is veel beter te lezen en te begrijpen. 

>
> "Slug makes a string (such as a title) URL safe"
>
> \- Rouwhorst, S. (z.d.). Back-End lab 3, 21–22. GitHub. Geraadpleegd op 6 april 2022, van https://github.com/cmda-bt/be-course-21-22/blob/main/slides/be_lab-3_21-22.pdf
>

Slug zorgt er ook voor dat je geen JavaScript in een invoerveld kan invoeren. Het schoont dus ook een beetje je invoervelden op.

### Body-Parser & Multer

#### Body-Parser

Met het maken van een formulier (met de methode POST) kan je wanneer je de formulieren invult en op 'verstuur' of 'send' of iets dergelijks drukt, kan je die ingevulde informatie ophalen door de informatie op te splitsen (te parsen). Tijdens het versturen met POST komt namelijk die informatie in de request body te staan als een soort string. Deze string is met de Node.js middleware Body-parser weer op te splitsen in leesbare, bruikbare data.

Je kan de informatie die je hebt gekregen van je POST request, ophalen door gebruik te maken van `req.body`. 

Bijvoorbeeld, je hebt een formulier voor het toevoegen van films, waarbij je de invoervelden hebt van; naam van de film, jaartal van uitkomen, checkbox lijstje van genres die je kan aantikken, en een korte beschrijving van die film.

Wanneer je deze informatie hebt ingevuld en op de voeg toe knop drukt, verstuurt de web browser een POST naar de server, met de informatie die je net hebt ingevuld. 

Je kan deze vervolgens ophalen uit de request body door in de route waar je heen wilt met je POST request, een variabele aan te maken voor jouw film (bijv `let movie`). 

In deze variabele kan je vervolgens werken met `req.body` met daar achter de naam van het bijhorende invoerveld 

```
let movie = {
  name: req.body.name,
  year: req.body.year,
  categories: req.body.categories,
  storyline: req.body.storyline
}
```

Om deze nieuwe film toe te kunnen voegen aan je lijst, zet je na deze variabelen movie, de naam van het object waar je bestaande films al in staan (zoals `movies`), en hier geef je `.push` aan mee, met wat je wilt pushen aan dat object ( `movies.push(movie);`).

Dit is dan op dit moment een tijdelijke oplossing voor het opslaan van deze film, want wanneer je jouw server stopt en herstart, is de net toegevoegde film weer weg. Hierom wordt er gewerkt met databases, zoals MongoDB (later hier meer over).

#### Multer

Multer is een Node.js middleware voor het gebruiken van een multipart/form-data, wat voornamelijk gebruikt wordt voor het uploaden van bestanden.

Met het gebruiken van Multer moet je een map aanmaken waar alle uploads naar toe gaan, in bijvoorbeeld je static folder (met bijv. de naam upload).

Zoals eerder al gezegd bij moet je, om Multer te gebruiken, je formulier een klein beetje aanpassen als dat je normaal gewend bent. Je moet namelijk naast de name en method attribuut, ook het enctype attribuut meegeven, en bij je inputtype moet je file neer zetten, en wat voor soort bestand er dan geaccepteerd wordt (zoals bijvoorbeeld accept=image/). Met het gebruiken van Multer kan je dan ook gebruik maken van req.file, ipv req.body. 

Om Multer te gebruiken moet je die eerst requiren boven aan je server met `const multer = require('multer');`.

Daarna moet de storage gemanaged worden. Als je bijvoorbeeld een cover afbeelding wilt uploaden voor een film, kan je dit doen via

```
const upload = multer({dest: 'static/upload/'})

express()
  ...
  .post('/', upload.single('cover'), add)
  ...

function add (req, res) {
   ...
   data.push({
      ...
      cover: req.file ? req.file.filename : null,
      ...
   })
}

...
    
```

>
> Bron code
>
> Rouwhorst, S. (z.d.-b). Back-End Lab 3, 21–22. GitHub. Geraadpleegd op 8 april 2022, van https://github.com/cmda-bt/be-course-21-22/blob/main/slides/be_lab-3_21-22.pdf
>

`dest` staat in dit geval voor destination, en is dus de plek waar Multer zijn bestanden moet neer gaan zetten. Als je meerdere bestanden wilt uploaden kan je in plaats van `upload.single('cover')`, `upload.array('cover', [maxCount])` gebruiken. Voor het uploaden van verschillende soorten bestanden kan je gebruik maken van `.fields(fields)`, waarbij `fields` die tussen de haakjes staat een array van objecten is, met een naam en eventueel een `maxCount`.

Als je alleen tekst velden accepteert, kan je gebruik maken van `.none()`, en als er een bestand wordt geüpload wordt er een error gestuurd met de code `LIMIT_UNEXPECTED_FILE`. Wanneer je alle soorten bestanden kan accepteren kan je gebruik maken van `.any()`. 

Ook kan je met Multer voorwaarde meegeven van de bestanden die geüpload worden, zoals bijvoorbeeld de max grootte van de naam en een max aan bestandsgrootte.

### Database (MongoDB)

Er zijn twee soorten databases, relational en non-relational. Relational databases worden ook wel SQL databases genoemd, en non-relational databases worden ook wel NoSQL genoemd. Later meer over deze termen. Een van de meest bekende NoSQL databases is MongoDB, en ik ga hier dan ook gebruik van maken voor dit project.

Mongo komt van het woord 'humongous', wat enorm betekend. Het is een open-source, cross-platform document-oriented database programma. MongoDB maakt gebruik van JSON-achtige documenten met een data structuur wat bestaat uit een field en value paar. De values van velden kunnen andere documenten bevatten, maar ook arrays, of arrays aan documenten. 

#### Connecting to MongoDB

Om MongoDB te kunnen gebruiken heb je eerst een MongoDB account nodig. Dit kan je doen via (de website van MongoDB)[https://www.mongodb.com/cloud/atlas/register1]. Na het aanmaken van dit account kan er een organisatie worden aangemaakt, en vervolgens kan je een (gratis) cluster aan maken. Met het maken van dit cluster worden er een aantal dingen gevraagd, zoals bij welke cloud provider & regio je het wilt (aan te raden zo dicht mogelijk van waar je woont), de rest staat meestal al goed, maar je kan wel eventueel nog de naam aanpassen van het cluster. 

Na het aanmaken van dit cluster moet je je IP adres 'whitelisten', om aan te geven aan Mongo dat het IP adres waar je nu op zit veilig is om de database mee te gebruiken. Dit doe je door op het kopje 'Network Access' te drukken, en vervolgens op de groene knop '+ Add IP Adress' te klikken. Je kan dan vervolgens het IP adres invoeren en eventueel een comment bij zetten (ook kan je aangeven of dit IP adres tijdelijk gewhitelist moet worden of niet).

Om de verbinding te maken met de database, heb je nog een username en wachtwoord nodig, die je kan aanmaken onder het kopje 'Database Access'. Hierbij kan je een nieuwe database gebruiker toevoegen door op de groene knop '+ add new database user' te drukken.
Vervolgens kan je de manier van authenticatie kiezen (ik gebruik wachtwoord), en kan je in de invoervelden je gebruikersnaam en wachtwoord invoeren voor die gebruiker. Ook kan je bepalen welke rol deze gebruiker heeft (atlas admin, read and write to any database, only read any database, of een custom rol). Na dit gedaan te hebben scroll je naar onder, en druk je op de knop 'add user'.

Als je wilt verbinden met jouw database, druk je bij het kopje Database, bij het overzicht van jou cluster, op het knopje 'connect'. Vervolgens kies je op welke manier je je database wilt verbinden (in mijn geval is dat via Connect Your Application). Je krijgt vervolgens de optie te zien wat voor driver je gebruikt en welke versie (in mijn geval Node.JS met versie 4.0 of later), en zie je een bepaalde string aan code.

Deze code ziet er zo uit:

`mongodb+srv://<username>:<password>@<clustername>...`

Deze code plak je vervolgens in een apart bestandje genaamd `.env`, wat een onzichtbaar bestand gaat zijn in je applicatie map. De _username_, _password_ en _clusername_ stukken moeten wel nog even toegevoegd worden, want dat zijn de data die jij net zelf hebt aangemaakt. 

Dit regeltje stop je vervolgens in een variabelen bijvoorbeeld genaamd `DB_URI`, en maak je ook een variabelen bijvoorbeeld genaamd `DB_NAME` met als waarde de naam van je database.

Vervolgens installeer je in je server.js , het npm package `dotenv`, die je vervolgens bovenaan required en gelijk toevoegen van het bestand met `const dotenv = require('dotenv').config();`

Hierna kunnen de variabelen die in `.env` staan gebruikt worden door middel van `proces.env.<naamvariabelen>`.

Om vervolgens daadwerkelijk verbinding te maken met MongoDB, heb je het npm package mongodn nodig, door `npm install mongodb` te typen. Deze moet je ook requiren. Daarna kan je een (asynchrone) functie schrijven genaamd `connectDB`, waarin je dit zegt:

```
async function connectDB() {
   const uri = process.env.DB_URI
   const options = { useUnifiedTopology: true};
   const client = new MongoClient(uri, options)
   await cient.connect();
   db = await client.db(process.env.DB_Name)
}
```

Vervolgens kan je die verbinding laten aanroepen en testen door dit regeltje code:

```
connectDB()
  .then(() => {
    //if succesfull connection is made, show a message
    console.log('We have a connection to MongoDB!');
  })
  .catch( error => {
    //if connection is failed, show errors
    console.log(error);
  })

```

>
> Bron code
>
> Blok Tech. (2022, 27 januari). MongoDB Connection - be(). YouTube. Geraadpleegd op 8 april 2022, van https://www.youtube.com/watch?v=FNJkd2aDOy0&feature=youtu.be
> 

!!! Stop je `.env` bestand in je `.gitignore` als je werkt met GitHub !! je wilt namelijk niet dat iedereen zo maar in je database komt.

Dit ging vooral over het verbinden met jouw applicatie, maar je kan op de laatste stappen na, zo ook verbinding maken met de GUI van MongoDB, genaamd MongoDB Atlas.

>
> Bronnen
>
> 
>

## Week 4

### SQL & NoSQL

SQL staat voor Structured Query Language, en is een manier om met Relational Database Management Systems (RDBMS) om te gaan. NoSQL staat voor Not Only SQL, en is non-relational.

In SQL wordt er gebruikt gemaakt van een bepaalde standaard syntax, zoals insert, update, delete, select en meer. De data is weergegeven in een tabel, met rijen en kolommen en de data is gerelateerd aan elkaar door middel van keys. Het is dus allemaal met elkaar gelinkt en daar komt de naam relational ook vandaan. Een voorbeeld van een stukje SQL kan zijn:

`SELECT id, name, price FROM products`

Deze tabellen staan vaak vast in een bepaald schema, die bepaald worden door zogenaamde fields (kolommen, ofwel de naam van die kolom aan data) en elke nieuwe toevoeging ook wel Records genoemd (rijen) komen onder die namen van die kolom te staan. 

Hierdoor is het ook vaak lastig om na het bepalen van het schema de data nog te veranderen. Je kan dus niet zomaar een  field (kolom) meer of minder doen. Als je een extra field wilt maken voor een record, moeten alle records ook een waarde krijgen voor die field, en als die geen echte waarde heeft, moet je een waarde van `null` meegeven.

Zo'n database structuur kan er zo uitzien: 

<img src="https://user-images.githubusercontent.com/27287809/162511463-9d38d734-2617-4a34-b436-8dd8afdb7cb9.png" width="600"/>

>
> Bron afbeelding
>
> Academind. (2018, 25 juli). SQL vs NoSQL or MySQL vs MongoDB. YouTube. Geraadpleegd op 8 april 2022, van https://www.youtube.com/watch?v=ZS_kXvOeQ5Y&feature=youtu.be
>

Vaak zijn er met een relational database, meerdere schema's die een bepaalde relatie hebben met elkaar. Deze relatie wordt bepaald door een `id`, en wordt ook wel de key genoemd.

Hoe meerdere database structures met elkaar kunnen werken is bijvoorbeeld te zien op deze afbeelding:

<img src="https://user-images.githubusercontent.com/27287809/162515391-a94d1c7d-c4b4-45e5-8749-d5e57bce5929.png" width="600"/>

>
> Bron afbeelding
>
> Admin AfterAcademy. (2019, 17 december). What is a Schema? AfterAcademy. Geraadpleegd op 8 april 2022, van https://afteracademy.com/blog/what-is-a-schema
>

Er kan op meerdere manieren een relatie worden gedeclareerd, zoals een _one-to-one_, _one-to-many_, of een _many-to-many_.

NoSQL is eigenlijk het tegenovergestelde van SQL. Het volgt niet die standaard SQL syntax, en maken zich niet zo veel zorgen over relational data. Met MongoDB bijvoorbeeld wordt alles opgeslagen in collections en in die collections zit een document, in plaats van een tabel, en dit document heeft JSON data. 

Deze documenten hoeven niet hetzelfde schema aan te houden. Je kan ook meerdere documenten hebben in een collectie, met verschillende fields. Eigenlijk, is er dus geen schema in een NoSQL database. Een nadeel hiervan kan zijn dat je zelf soms niet weet of de data die je hebt ingevoerd de voor jouw correcte format gebruikt, maar eigenlijk is dit niet erg aangezien het erg flexibel te gebruiken is.

In een NoSQL database is er ook niet zo iets als relations (soort van, dit kan je handmatig nog aangeven), maar staat eigenlijk alles wat je nodig hebt op één plek.  

### Data modelling

### CRUD



>
> Bronnen
>
> 
>
