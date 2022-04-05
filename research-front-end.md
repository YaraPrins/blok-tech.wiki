# Research - Front-End Development

## Inhoudsopgave
- [Week 1](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#week-1)
  - [ES5 - ES6 en later](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#es5---es6-en-later)
    - [Geschiedenis van ECMAScript](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#geschiedenis-van-escmascript)
    - [TC39](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#tc39)
    - [ES Versions](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#tc39)
    - [Herkomst van de naam JavaScript](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#herkomst-van-de-naam-javascript)
    - [Backwards & Forwards Compatibility](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#backwards--forwards-compatibility)
  - [ES6 JavaScript Features](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#es6-javascript-features) 
    - [Var, let & Const](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#var-let--const)
  - [JS Values, Types en Operators](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#js-values-types-en-operators)
    - [Arithmetic | Rekenkunde](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#arithmetic--rekenkunde)
    - [Strings](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#strings)
    - [Boolean waardes](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#boolean-waardes)
    - [Logical Operator](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#logical-operators)
    - [Lege waardes](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#lege-waardes)
    - [Automatic type conversion](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#automatic-type-conversion)
  - [Progressive Enhancement](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#progressive-enhancement)
  - [JavaScript Data Types](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#javascript-data-types)

- [Week 2](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#week-2)
  - [De Dom](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#de-dom)
  - [Events](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#events)
  - [Web APIs](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#web-apis)

- [Week 3](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#week-3)
  - [Coding Principles](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#coding-principles)
  - [Clean Code](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#clean-code)
    - [Variabelen](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#variabelen)
    - [Functions](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#functions)
    - [Kiss - Dry](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#kiss---dry)
  - [Scope & Hoisting](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#scope--hoisting)
    - [Scope](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#scope)
    - [Hoisting](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#hoisting)
  - [Object Literals](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#object-literals)
  - [Progressive Enhancement: What It Is, And How To Use It?](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#object-literals)

- [Week 4](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#week-4)
  - [Asynchronous JavaScript](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#asynchronous-javascript)
  - [JavaScript Promises](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#javascript-promises)
    - [De basis terminology van een Promise](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#de-basis-terminology-van-een-promise)
    - [Syntax van een Promise](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#syntax-van-een-promise)
  - [Async and Await](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#async-and-await)

## Week 1

### ES5 - ES6 en later

#### Geschiedenis van ESCMAScript

ECMAScript is de standaard waar JavaScript op is gebaseerd en is vaak afgekort naar ES. Er zijn naast JavaScript, ook andere talen die het ECMAScript implementeren, zoals ActionScript (scripting taal van Flash) en JScript (scripting dialect van Microsoft), maar JavaScript is veruit de populairste taal die gebruikt maakt van ES.

De naam ECMAScript komt van de Zwitserse standaard vereniging Ecma International, die gaan over het definiëren van de internationale standaarden.

Toen JavaScript bedacht was, werd het aan Ecma gepresenteerd door Netscape en Sun Microsystems, en die gaven het de naam ECMA-262 of ook wel ECMAScript genoemd.

Na Internet Explorer 9 (IE9), stopte Microsoft met het brandmerken van de ES ondersteuning in de browsers als JScript en begon met het JavaScript te noemen.

#### TC39

TC39 is het bestuur dat JavaScript ontwikkelt. De leden van het bestuur zijn bedrijven die betrokken zijn bij JavaScript en browser verkopers, zoals bijvoorbeeld Mozilla, Google, Apple, Microsoft, Intel en andere.
Elk voorstel voor een standaard versie moet verschillende fases doorlopen voordat deze uitgerold kan worden.

#### ES Versions

| Edition | Official name | Date published |
|:---|:---:|---:|
| ES11 | ES2020	| Summer 2020? |
| ES10 | ES2019 | Summer 2019 |
| ES9 | ES2018 | June 2018 |
| ES8 | ES2017 | June 2017 |
| ES7 | ES2016 | June 2016 |
| ES6 | ES2015 | June 2015 |
| ES5.1 | ES5.1 | June 2011 |
| ES5 | ES5 | December 2009 |
| ES4 | ES4 | Abandoned |
| ES3 | ES3 | December 1999 |
| ES2 | ES2 | June 1998 |
| ES1 | ES1 | June 1997 |


#### Herkomst van de naam JavaScript

De naam JavaScript komt niet, zoals veel mensen denken, van Java af.
De naam komt eigenlijk van een marketing plan af, waarin de taal origineel gezien ontworpen was om op Java programmeurs aan te spreken en het woord "script" was populair in die tijd om te verwijzen naar een lichtgewicht programma. Deze lichtgewicht scripts zouden de eerste paginas zijn die gebruikt zou worden op het web.

#### Backwards & Forwards Compatibility

Backwards Compatibility houdt in dat wanneer iets geaccepteerds is als valide JS code, er niet in de toekomst een verandering aan de taal komt waardoor die code opeens invalide JS wordt. Ofwel, code geschreven in de jaren negentig, zou nog steeds moeten werken op de dag van vandaag. Het idee daarvan is dat JS developers code kunnen schrijven met het vertrouwen  dat hun code niet spontaan stopt met werken omdat er een browser update is geweest. Dit maakt de beslissing om voor JS te kiezen, jarenlang een verstandige en veilige investering.

Forward Compatibility houdt in dat het opnemen van een nieuwe toevoeging aan de taal in een programma, er niet voor zou zorgen dat dat programma kapot zou gaan als het in een oudere JS machine zou uitgevoerd worden. JS is niet forward compatible. HTML en CSS zijn daarentegen wel forward compatible, maar niet backwards compatible. 

### ES6 JavaScript Features

#### Var, let & const

In ES5 was er maar één manier om variabelen te declareren, namelijk `var`. Met ES6 zijn er twee bij gekomen: `let` en `const`. 

In ES5 is er maar één type variabele scope, de functie scope. Variabelen die gedeclareerd zijn in een functie, kunnen niet buiten die functie opnieuw worden aangeroepen. Dit kan dus nogal voor problemen zorgen, en vaak zie je in JS code iets vergelijkbaars als dit:

```
(function () {
 for (var i=0; i < 10; i++) {
  console.log(i)
}
})()
```

Dit is een functie die gedeclareerd is en onmiddellijk aangeroepen wordt. Dit wordt een "immediately Invoked Function Expression", ofwel IIFE genoemd.

Hoisting: Declaraties van variabelen worden omhoog getrokken naar de top van hun functie. Als er geen variabelen gedeclareerd is in de functie zelf, zoekt JS omhoog in de scope totdat hij er een tegenkomt, en plaatst de variabelen declaratie daar. 

Dit kan erg gevaarlijk zijn omdat je per ongeluk zonder dat je het zou willen globale variabelen zou kunnen declareren. Om fouten daarmee te voorkomen is de "use strict" statement erbij gekomen.

Met het introduceren van `let` is het probleem van de functie scope verholpen.  Met `let` is er namelijk een andere scope bij gekomen, de block scope. In de block scope wordt er alleen maar gekeken in bijvoorbeeld een `for` loop of een ìf` statement.

Met de komst van `let` en `const` , is er bijna geen enkele reden meer om `var` te gebruiken. `let` kan je her-declareren (net als var), maar `const` niet (het is een constante). Maar, const is niet onveranderlijk. Bijvoorbeeld:

```
const x = {
 y: 5
}
x.y = 6
console.log(x)
```
geeft
`{ y: 6 }`

Gebruik zo veel mogelijk `const` , tenzij je zeker weet dat je de waarde later nog moet kunnen veranderen, gebruik dan `let` . Dit, omdat we de mutable state (verandelijke states), willen minimaliseren. 

### JS Values, Types en Operators

In de computer wereld is er alleen data. Deze data is bewaard in een lange reeksen van bits en is dus op fundamentele basis gelijk. Bits kunnen maar twee soorten waardes hebben, 0 en 1. Deze nemen vorm in de computer zelf als bijvoorbeeld een hoge of lage elektrische lading, een sterk of zwak signaal of een glimmend of dof stukje op oppervlakte van een CD. 

Om bijvoorbeeld het getal 13 uit te beelden in bits, werkt het op dezelfde manier als een decimaal getal, maar in plaats van tien verschillende cijfers, gebruik je er maar 2, en het gewicht van elk neemt met een factor 2 toe van rechts naar links. 

13 schrijf je in binaire taal als 00001101 

 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 |
 |---|---|---|---|---|---|---|---|
 | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

#### Arithmetic | Rekenkunde

In JS heb je een aantal rekenkundige symbolen: `+` `-` `*` `/` en `%` . 

De `+` staat voor opsommen, de `-` voor aftrekken, de `*` voor vermenigvuldigen, de `/` voor delen en de `%` voor restant ( `x % y` geeft het restant van x gedeeld door y, dus bijv `314 % 100` geeft 14, en `144 % 12` geeft 0).

In JS zijn er drie speciale waardes die beschouwd worden als nummers, maar zich niet gedragen als normale nummers. De eerste twee daarvan zijn `Infinity` en `-Infinity`, die de positieve en negatieve waardes van oneindigheid voorstellen. De derde speciale waarde in JS is `NaN`, wat staat voor "not a number".  

#### Strings

Strings zijn ook een basis data type in JavaScript. Strings vertegenwoordigen teksten en zijn geschreven tussen `` , '', of "". Je kan bijna alles tussen deze tekens zetten en JS maakt er een string van. Maar, er zijn ook moeilijkheden met strings, bijvoorbeeld als je een quote of apostrof wilt gebruiken. Om ervoor te zorgen dat je wel kan werken met deze tekens zonder de string af te sluiten, is er een oplossing bedacht. Wanneer je een `\` voor een speciaal teken ( bijv ' " of ` zet, geeft dat aan dat het teken een speciale betekenis heeft. Dit heet "escaping" het teken. Wanneer er een \n na een gedeelte staat, wordt dat beschouwd als een nieuwe regel en een \t na een gedeelte, wordt beschouwd als een tab.

Strings kunnen ook omgezet worden in een reeks van bits om te kunnen leven in een computer. De manier waarop JS dat doet is gebaseerd op _Unicode_ standaarden. Deze standaard geeft een bepaalde waarde aan bijna elk teken die je ooit nodig zal hebben.

Strings kunnen niet gedeeld, vermenigvuldigt of afgetrokken worden, maar de `+` operator kan wel gebruikt worden. Dit somt de strings niet op, maar gaat ze aan elkaar plakken (concatenate). Bijvoorbeeld: `"con" + "cat" + "e" + "nate"` wordt gewoon `"concatenate"`.

Strings geschreven in '' of "" gedragen zich nagenoeg hetzelfde, maar strings geschreven in `` (ook wel _template literals_ genoemd), kunnen iets meer. Behalve dat ze een aantal regels in beslag kunnen nemen, kunnen ze ook andere waardes in zich hebben. Wanneer je iets schrijft in `${}` in een template literal, wordt het resultaat berekend, omgezet naar een string en wordt ingevoegd in de positie van `${}`. 

#### Boolean waardes

Dit datatype heeft maar twee mogelijke waardes (eigenlijk net als bit). Deze waardes kunnen `false` of `true` zijn, als een soort van "yes" or "no" of bijvoorbeeld "on" or "off".

Bij boolean waardes komen er een aantal andere operators bij. Namelijk de `>` (groter dan), `<` (kleiner dan), `>=` (groter dan of gelijk aan), `<=` (kleiner dan of gelijk aan), `==` (gelijk aan), en `!=` (niet gelijk aan).

Strings kunnen ook vergeleken worden, en die worden gelezen van links naar rechts, en worden vergelijkt met hun Unicode. Hoofdletters zijn altijd kleiner dan kleine letters, en niet-alfabetische karakters (!, -, ?, etc), worden ook in deze volgorde opgenomen. 

De enige waarde in JS die niet gelijk is aan zichzelf is `NaN`.  

#### Logical Operators

Er zijn ook een aantal bewerkingen die toegepast kunnen worden op Boolean waardes zelf. JavaScript ondersteunt drie logical operators: _and_, _or_, en _not_. 

De `&&` operators representeert de logical operator _and_. De uitkomst zal alleen _true_ zijn, als alle twee de gegeven waardes waar zijn. Bijvoorbeeld:

```
console.log(true && false)
// → false
console.log(true && true)
// → true
```

De `||` operator representeert de logical operator _or_. De uitkomst zal _true_ zijn als één of meer van de waardes waar zijn.  Zoals bijvoorbeeld:

```
console.log(false || true)
// → true
console.log(false || false)
// → false
```

De logical operator _not_ wordt weergegeven als een `!`. Het is een unary operator die de waarde die het gekregen heeft, omdraait (!true wordt false, en !false wordt true).

#### Lege waardes

Er zijn twee speciale waardes, `null` en `undefined`, die gebruikt worden om de afwezigheid van een betekenisvolle waarde aan te duiden. Op zichzelf zijn het waardes, maar bevatten geen informatie.

Het verschil tussen _undefined_ en _null_ is dat iets alleen een waarde van _null_ krijgt, als die specifiek aangeduid wordt als iets met de waarde van _null_. Anders, heeft het, ondanks dat het net als null geen informatie bevat, een waarde van _undefined_.

#### Automatic type conversion

Wanneer je in JavaScript een operator een 'verkeerde' waarde meegeeft, zal JS het ongemerkt omzetten naar een waarde die het nodig heeft. Dit wordt _"type coercion"_ genoemd.

`console.log("5" - 1)` geeft `4`, ondanks dat `"5"` een string is, en `1` een numerieke waarde.

Wanneer er waardes die het zelfde type zijn vergeleken worden met `==`, is de uitkomst vaak vrij gemakkelijk te voorspellen. Je zou `true` moeten krijgen als alle twee de waardes hetzelfde zijn, behalve met `NaN`. Maar, wanneer het type verschilt, ligt het iets ingewikkelder. In veel van de gevallen probeert JS een van de waardes om te zetten naar het type van de andere waarde. Wanneer _null_ of _undefined_ aan een van de kanten van de operator staat, komt er alleen _true_ uit wanneer aan alle twee de kanten _null_ of _undefined_ staat.

Om te voorkomen dat je fouten maakt met het vergelijken met twee verschillende soorten types, zijn er de volgende operators bedacht: `===` (strictly equal to), en `!==` (strictly not equal to). 

### Progressive Enhancement

Het woord _progressive_ in _progressive enhancement_ betekent het creëren van een ontwerp dat een eenvoudigere, maar nog steeds bruikbare, ervaring biedt voor gebruikers van oudere browsers en apparaten met beperkte mogelijkheden, terwijl het tegelijkertijd een ontwerp is dat de user experience verbetert naar een meer boeiende, volledig uitgeruste ervaring voor gebruikers van nieuwere browsers en apparaten met uitgebreidere mogelijkheden.

![voorbeeld progressive enhancement](https://user-images.githubusercontent.com/27287809/159024351-2f779404-b37e-4c56-bf87-c8385177f70c.png)

### JavaScript Data types

Zoals al eerder benoemd zijn er verschillende soorten datatypes binnen JS. Een aantal heb ik hierboven al benoemd en een uitleg bij gegeven, maar er zijn nog een paar andere datatypes die ik nog niet benoemd heb, zoals `object`, `array`, en `function`. 

Deze laatste drie data types worden gezien als _"Non-Primitive Data Types"_. De andere data types (number, string, boolean, undefined en null), zijn _"Primitive Data Types"_.


> bronnen
>
> Copes, F. (2020, 7 maart). The Complete ECMAScript 2015–2019 Guide. Flavio Copes. Geraadpleegd op 5 maart 2022, van https://flaviocopes.com/ecmascript/
>
> De Vries, D. A., & Spier, R. (z.d.). Front-End lab 1, 21–22. GitHub. Geraadpleegd op 18 maart 2022, van https://github.com/cmda-bt/fe-course-21-22/blob/main/slides/fe_lab-1_21-22.pdf
>
> Fun Fun Function. (2016, 11 juli). var, let and const - What, why and how - ES6 JavaScript Features. YouTube. Geraadpleegd op 18 maart 2022, van https://www.youtube.com/watch?v=sjyJBL5fkp8&feature=youtu.be
>
> Simpson, K., Sonnerberg, R., Tassia, J., & Molina, C. (z.d.). You don’t know JS yet: Get started - 2nd edition. GitHub. Geraadpleegd op 5 maart 2022, van https://github.com/getify/You-Dont-Know-JS/blob/2nd-ed/get-started/ch1.md
>
> Values, Types, and Operators :: Eloquent JavaScript. (z.d.). Eloquent JavaScript. Geraadpleegd op 18 maart 2022, van https://eloquentjavascript.net/01_values.html

## Week 2

### De DOM

De Document Object Model (DOM), is een programmering interface voor web documenten. Het representeert de pagina zodat programma's de structuur van het document, de stijl, en de content kunnen aanpassen. Een web pagina is een document dat kan weergegeven worden in een web browser, of als de HTML bron.

Alle eigenschappen, methoden en events die beschikbaar zijn voor het manipuleren en maken van webpagina's zijn geordend in objecten. De DOM is gebouwd met behulp van meerdere API's die samenwerken. 

### Events

Events in JS zijn acties of gebeurtenissen die gebeuren in het systeem dat je programmeert, waar het systeem je over vertelt, zodat je code erop kan reageren. 
Bijvoorbeeld als de gebruiker op een knop klikt, kan er misschien een actie gebeurt (het openen van een informatie box bijv).

Op het web gebeuren de signalen van de events binnen in de browser window, vaak geplakt aan een specifiek item die daar in zit. Dit kan één, of meerdere elementen zijn, gebeurt in het huidige tablad of over de gehele browser window.

Voorbeelden van events die kunnen gebeuren:

- De gebruiker hovert met zijn muis boven een bepaald element
- De gebruiker toets een bepaalde toets in op hun toestenbord
- De gebruiker resized of sluit zijn window
- De pagina is klaar met laden
- Het formulier is verstuurd
- Er is een foutmelding
- etc.

Om te reageren op een event, voeg je er een _event handler_ aan toe. Dit is een stuk code dat uitgevoerd wordt wanneer er een event gebeurd.

Vaak wordt er gebruik gemaakt van `document.querySelector()` op een bepaald element uit de DOM te selecteren, en met de `addEventListener()` methode, kan er vervolgens een event handler en een gebeurtenis aan toe worden gevoegd.

Bij `addEventListener()` komen er binnen de (), minimaal twee soorten argumenten te staan. Als eerste de event zelf (bijvoorbeeld "click"), en als tweede wat er gebeurd wanneer het event uitgevoerd wordt (bijvoorbeeld naam van een functie, of met een arrow functie code geschreven in die addEventListener zelf).

Een andere manier van events afvuren is door de property `on` gevolgd door het event ( bijv `onclick` ).

Om het standaard gedrag van een event tegen te gaan, kan er gebruik gemaakt worden van de `preventDefault()` functie.

### Web APIs

>
> "Een web API is een Application Programming Interface voor een web server of een web browser. Het is een concept van web development, wat vaak gelimiteerd is tot de client-side van de web applicatie" 
> \- Wikipedia
>


Application Programming Interfaces (API's) zijn constructs die in programmeertalen beschikbaar worden gesteld, om developers in staat te stellen makkelijker complexe functionaliteit te maken. Ze halen abstracte, complexere code van je weg en geven daar makkelijker te gebruiken syntax voor in de plaats.

Er zijn twee soorten Web API's: Browser API's en Third Party API's. 

- Browser API's zijn native en ingebouwd in je web browser om data weer te geven van de browser en het apparaat.

- Third Party API's is vaak bedoeld om data op te halen. Het is dus data "fetchen" van een server.

> bronnen
>
> De Vries, D. A., & Spier, R. (z.d.-b). Front-End lab 2, 21–22. GitHub. Geraadpleegd op 4 april 2022, van https://github.com/cmda-bt/fe-course-21-22/blob/main/slides/fe_lab-2-21-22.pdf
>
> MDN contributors. (2022a, februari 18). Introduction to the DOM - Web APIs | MDN. Mozilla Developer. Geraadpleegd op 18 maart 2022, van https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Introduction
> 
> MDN contributors. (2022b, maart 19). Introduction to events - Learn web development | MDN. Mozilla Developer. Geraadpleegd op 18 maart 2022, van https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Building_blocks/Events
> 
> Wikipedia contributors. (2022, 26 maart). Web API. Wikipedia. Geraadpleegd op 4 april 2022, van https://en.wikipedia.org/wiki/Web_API
>

## Week 3

### Coding Principles

Coding principles zijn geen handleiding hoe je code moet schrijven, maar meer een leidraad om leesbare, herbruikbare en refactorability (kunnen modules aangepast worden zonder het systeem te breken) code te kunnen schrijven. Met coding principles kan je goede, "clean code" schrijven.

### Clean Code

Voorbeelden van Clean Coding zijn onder andere:

#### Variabelen
- Gebruik betekenisvolle (en uitspreekbare) variabele namen
- Gebruik dezelfde woordenschat voor hetzelfde type variabele
- Gebruik zoekbare namen
- Gebruik vanzelfsprekende namen voor variabele
- Vermijdt Mental Mapping (iemands point of view perceptie, in dit geval van jou als programmeur)
- Voeg geen onnodige context toe

#### Functions
- 2 of minder functie argumenten
- functies zouden één ding moeten doen
- de namen van functies zouden moeten doen wat ze zeggen
- functies zouden maar één niveau van abstractie moeten hebben (de complexiteit van de functie, hoe hoger het niveau - hoe minder detail (bijv het hele systeem), hoe lager het niveau - hoe meer detail (bijv aparte objecten).
- Verwijder dubbele code

#### Kiss - Dry 

KISS (Keep It Simple Stupid) en DRY (Don't Repeat Yourself) zijn principles die elke developer wel zou moeten gebruiken in hun code. 

Deze principes zorgen ervoor dat elke developer niet werk verricht die niet nodig is. Met KISS zorg je ervoor dat alle code (of uitleg) die je schrijft, zo simpel mogelijk gehouden wordt (maar wel nog steeds duidelijk is) en met DRY zorg je ervoor dat je niet steeds code opnieuw gaat schrijven als het op een betere manier kan.

### Scope & Hoisting

#### Scope

Scope bepaald de toegankelijkheid van variabelen in een JavaScript programma. JavaScript heeft een aantal scopes gedeclareerd:

- Functional Scope
- Global Scope
- Block Scope

Bij Functional Scope zijn de variabelen die binnen een functie gedeclareerd zijn, alleen daar toegankelijk of binnen andere functies die gedeclareerd zijn in die specifieke functie. Deze variabelen worden ook wel _local variables_ genoemd.

voorbeeld:

```
function greeting() {
 var helloWorld = "Hello World";
 console.log(helloWorld);  Hello World
}
greeting();
console.log(helloWorld);  variable  is not defined
````

In de Global Scope zijn de variabelen en functies die gedefinieerd zijn buiten een functional scope, in de global scope, en zijn dus _global variables/functions_. Deze kunnen door ieder stuk in het programma aangeroepen worden en kan door iedereen gebruikt/aangepast worden.

Voor ES6 JavaScript bestond er niet zo iets als een Block Scope. Met de block scope zijn er twee nieuwe keywords toegevoegd: `let` en `const`, die het gedrag bepaald van de block scope.
Als een variabelen gedefinieerd is in een block {} die gebruik maakt van `let` of `const`, kunnen deze niet bereikt worden buiten dat blok. Met var kan dat dus wel, als je een var declareert binnen een blok {}, kan deze ook hierbuiten worden aangeroepen (zie function scope).

voorbeeld:

```
{
 let getal = 70;
}
// getal kan hier niet worden gebruikt
```
vs
```
{
 var getal = 24;
}
// getal kan hier wel worden gebruikt
```

#### Hoisting

Met het begrijpen van het concept van Scopes, komen we bij het volgende concept: Hoisting.

Hoisting wordt omschreven als een mechanisme waar declaraties van functies/variabelen in een programma, naar de top van hun scope worden gehesen, voordat de code uitgevoerd wordt.
Dit betekend dat het niet uitmaakt waar in de scope het gedeclareerd wordt, omdat het allemaal naar de bovenkant wordt gehesen (globally of locally). 

Dit kan doordat JavaScript de functie declaratie eerst in het geheugen zet, voordat hij een stuk code uitvoert. Dit zorgt ervoor dat je een functie kan gebruiken voordat je het declareert in je code. Een belangrijk stuk om nog te weten is dat JavaScript alleen de declaraties van een variabelen hoist, maar niet de toewijzingen aan daar aan.

```
cat="meow";
console.log(cat); meow
var cat;
```
maar dus niet
```
console.log(cat);  undefined
var cat;
cat = "meow";
```

Functie expressions worden niet gehoist.

### Object Literals

Object Literals is een lijst van naam-waarde paren, verdeeld met komma's, die binnen twee {} staan.

voorbeeld: 
```
{ 
  name: "Yara", 
  age: 24,
  place: "Amsterdam"
}
```

In JavaScript, verwijst de term "context" naar een object. Binnen een object, verwijst het keyword "this" naar dat object zelf, en geeft een interface aan de eigenschappen en methoden die bij dat object horen. Als er een functie wordt uitgevoerd, verwijst "this" naar het object waarin de functie wordt uitgevoerd.

Voorbeelden:

- Als er een functie uitgevoerd wordt in de globale context, verwijst "this" naar de global, of "window" object.
- Als een functie een method is van een object, verwijst "this", naar dat object.
- Als er een functie uitgevoerd wordt in een andere functie, verwijst "this" naar het object waarvan de context daarbinnen wordt uitgevoerd.

Met Object Literals, heb je geen lokale variabelen, maar waardes van een object.

Voorbeeld:

```
drink = 'wine';
 
var foo = {
    drink: "beer",
    getDrink: function(){
        return drink;
    }    
};
 
console.log( foo.getDrink() ); // wine
```

In dit voorbeeld, geeft hij aan dat "wine" de waarde is van `foo.getDrink()`, terwijl deze wel de regel erboven is gedeclareerd. 

Hij pakt niet deze nieuwe waarde, omdat in het object `foo` , is `drink` een eigenschap is van foo, en geen variabele. In een functie, wanneer er een verwijzing wordt gemaakt naar een variabelen, zoekt JavaScript naar de eerst volgende match in de scope chain die hij tegen komt. 

`foo` heeft dus geen variabele genaamd "drink", maar wel een eigenschap. Omddat het geen variabelen is zoekt JavaScript dus verder tot hij wel een variabele tegenkomt van `drink`.

Om de waarde van `drink: "beer"` te kunnen loggen, moeten we wat aanpassen in de code. Namelijk, in plaats van `return drink;`, moeten we ervan maken `return this.drink`, waarvan "this" dus verwijst naar het object "foo".

Dit detail is belangrijk, omdat wanneer een functie uitgevoerd wordt, "this" verwijst naar _dat object_. 

Object literals kunnen ook los gedefinieerd worden:

```
var drank = 'cola';
var foo = {};

foo.drank = "fanta";
 
foo.getDrank = function(){
        return this.drank; // 'this' verwijst naar het object "foo""
    };
 
console.log( foo.getDrank() ); // fanta
```

Op deze wijze voeg je dus niet in het object zelf de waarde, maar, met een verwijzing naar dat object, daarna.
Ook kan je een object literal in een object literal zetten.


### Progressive Enhancement: What It Is, And How To Use It?

Progressive Enhancement (PE) is het principe van het te beginnen met een ijzersterke basis, en daar dingen aan toevoegen die de User Experience (UX) verbeterd (enhancen), als je weet dat user-agents* die verbeteringen aankunnen.

>
> \* 
> "any software, acting on behalf of a user, which "retrieves, renders and facilitates end-user interaction with Web content"
>
> \- Wikipedia contributors. (2004, 25 februari). User agent. Wikipedia. Geraadpleegd op 4 april 2022, van https://en.wikipedia.org/wiki/User_agent
>

PE is eigenlijk het tegenovergestelde van Graceful Degradation (GD), in de zin van dat GD gaat van complex naar simplistisch, terwijl PE van simplistisch naar complex gaat.

Hoe je progressive enhancement gebruikt is om je concept onder te verdelen in verschillende lagen, wat steeds op elkaar bouwt om zo de vorige laag te verbeteren en de UX van je website te verbeteren.

De eerste laag moet schone, semantische HTML zijn. Dit zorgt dat tekst-gebaseerde, spraak-gebaseerde, verouderde en robot-achtige user-agents de content van je website op de juiste manier kan navigeren.

De tweede laag is de CSS van je concept. Dit zorgt ervoor dat visueel-gebaseerde user-agents, de visuele weergave van de inhoud van je website te bekijken of te wijzigen.

De derde laag is de JavaScript. Dit zorgt ervoor dat user-agents die er gebruik van kunnen maken, je een verbeterde bruikbaarheid aanbiedt.

> bronnen
>
> De Vries, D. A., & Spier, R. (z.d.-b). Front-End lab 3, 21–22. Github. Geraadpleegd op 23 maart 2022, van https://github.com/cmda-bt/fe-course-21-22/blob/main/slides/fe_lab-3-21-22.pdf
>
> Dwyer, S. (2009, 22 april). Progressive Enhancement: What It Is, And How To Use It? Smashing Magazine. Geraadpleegd op 4 april 2022, van https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/
>
> JavaScript Object Literal. (z.d.). Dynamic Web Coding. Geraadpleegd op 23 maart 2022, van https://www.dyn-web.com/tutorials/object-literal/
>
> level of abstraction. (z.d.). TheFreeDictionary.com. Geraadpleegd op 23 maart 2022, van https://encyclopedia2.thefreedictionary.com/level+of+abstraction
> 
> Mandwarya, A. (2019, 4 februari). Scope & Hoisting in JavaScript. HackerNoon. Geraadpleegd op 23 maart 2022, van https://hackernoon.com/scope-hoisting-in-javascript-19b991babc4f
>

## Week 4

### Asynchronous JavaScript

Asynchroon programmeren is een techniek waarmee het mogelijk is voor jouw programma om een mogelijk langdurige taak te starten, en dan in plaats van te moeten wachten tot die taak klaar is, in staat zijn om door te gaan met reageren op andere events terwijl die taak bezig is. Wanneer die taak compleet is, krijgt je programma een resultaat te zien.

Veel functies van browsers kunnen mogelijk een lange tijd duren en zijn asynchroon: HTTP request doen met `fetch()`, toegang krijgen van de camera of microfoon van de gebruiker met `getUserMedia()`, of vragen of de gebruiker bestanden wilt selecteren met `showOpenFilePicker()`.

Met synchroon programmeren wordt er één regel per keer gekeken wat er gedaan moet worden, en de volgende regel wordt pas gelezen als de vorige klaar is. Dit omdat iedere regel afhangt van het werk dat er gedaan is in de vorige regels.

Als de synchrone functie lang duurt, is het niet alleen vervelend voor de gebruiker aangezien het een aantal seconden kan duren voordat je een response terug krijgt, maar ook erg onpraktisch. Terwijl de functie bezig is, is het programma volledig unresponsive. De gebruiker kan niets typen, klikken of iets anders doen.

Dit willen we natuurlijk anders, we een langedurige operation kunnen starten door een functie te callen, wanneer we de functie (en dus daarmee de operation) starten willen we gelijk een return krijgen, zodat ons programma nog steeds beschikbaar is voor andere events, en we willen graag op de hoogte gehouden worden van de resultaten van de operation, wanneer het uiteindelijk klaar is.

Wat hierboven is beschreven, kunnen we goed doen met asynchrone functies.
>
> Synchrone code, regel per regel, van boven naar onder tot het klaar is (single-threaded).
> Asynchrone code, regel per regel, van boven naar onder tot het een asynchrone operation tegen komt, en die uitvoert op een aparte 'zijdraad' (multi-threaded), terwijl hij doorgaat met de volgende code. Dit doet het voor elke asynchrone operation die hij tegenkomt. 
>

<img src="https://user-images.githubusercontent.com/27287809/161752132-b74af52b-8212-4ebd-a8ac-9709f596f227.png" width="300"/>
<img src="https://user-images.githubusercontent.com/27287809/161752184-9e8168d4-5dc0-454e-ae5c-f796025cae4e.png" width="300"/>

>
> bron afbeeldingen
> 
> Shaheb, J. (2021, 2 juni). JavaScript Async/Await Tutorial – Learn Callbacks, Promises, and Async/Await in JS by Making Ice Cream. freeCodeCamp.Org. Geraadpleegd op 5 april 2022, van https://www.freecodecamp.org/news/javascript-async-await-tutorial-learn-callbacks-promises-async-await-by-making-icecream/
>

Event handlers zijn eigenlijk ook een vorm van asynchrone functies: je geeft een functie mee (de event handler), die gecalled gaat worden, niet meteen, maar wanneer het event gebeurd. Als 'het event' de 'de asynchrone operation is klaar' is, dan kan je dat gebruiken om de gebruiker op de hoogte te stellen van het resultaat van de asynchrone functie call.

Een event handler is een bepaald type `callback`. Een callback is eigenlijk gewoon een functie die wordt doorgegeven aan een andere functie, met de verwachting dat de callback gecalled wordt op de juiste tijd. Callbacks waren eerst de belangrijkste manier om asynchrone functies te implementeren in JavaScript. Maar, een callback gebaseerde code kan moeilijk te begrijpen zijn wanneer de callback zelf een functie moet callen die een callback accepteerd. Moeilijk, ja ik weet het. Ik moest die zin ook drie keer lezen voordat ik hem een beetje begreep haha!

Dit is wel een veel voorkomende situatie, als je bijvoorbeeld een operation moet uitvoeren dat opgedeeld is in een reeks van asynchrone functies. 

Bijvoorbeeld in deze operation:

```
function doStep1(init, callback) {
  const result = init + 1;
  callback(result);
}

function doStep2(init, callback) {
  const result = init + 2;
  callback(result);
}

function doStep3(init, callback) {
  const result = init + 3;
  callback(result);
}

function doOperation() {
  doStep1(0, result1 => {
    doStep2(result1, result2 => {
      doStep3(result2, result3 => {
        console.log(`result: ${result3}`);
      });
    });
  });

}

doOperation();
```

>
> bron code:
> 
> Introducing asynchronous JavaScript - Learn web development | MDN. (z.d.). MDN Web Docs. Geraadpleegd op 5 april 2022, van https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Asynchronous/Introducing
>


Omdat we callbacks callen in een callback, kan dit een diep geneste code worden (kijk maar bij `doOperations()`). Dit is veel lastiger om te lezen en te debuggen. Dit wordt ook wel een "callback hell" of "pyramid of doom" genoemd.

Als we callbacks op deze manier nesten, kan het ook lastig zijn om met errors om te gaan. Je moet namelijk vaak error oplossen op elk level van de "pyramide", in plaats alleen op het hoogste level.

Dit zijn ook de redenen waarom moderne asynchrone API's geen gebruik maken van callbacks, maar in plaats daarvan is de basis van asynchroon programmeren in JavaScript de `promise`.

### JavaScript Promises

Het format van callbacks (callback hell) en het format van promises zien verschillend uit:

<img src="https://user-images.githubusercontent.com/27287809/161752765-1a03bb21-0259-49f5-9e48-c7dabb64dd6c.png" width="300"/>
<img src="https://user-images.githubusercontent.com/27287809/161752813-73895022-f3aa-4623-b057-9d2c1c18c13f.png" width="300"/>

>
> bron afbeeldingen
> 
> Shaheb, J. (2021, 2 juni). JavaScript Async/Await Tutorial – Learn Callbacks, Promises, and Async/Await in JS by Making Ice Cream. freeCodeCamp.Org. Geraadpleegd op 5 april 2022, van https://www.freecodecamp.org/news/javascript-async-await-tutorial-learn-callbacks-promises-async-await-by-making-icecream/
>

Een promise in JavaScript lijkt eigenlijk op een belofte (promise) in het echte leven. Je verbindt je aan iets door te zeggen: "Ik beloof iets te doen", en die belofte heeft dan twee resultaten: De belofte is vervuld, het is opgelost, of die belofte is mislukt en wordt afgewezen.

De life cycle van een promise ziet er als volgt uit (ik ga hieronder dieper in op wat de termen betekenen):

<img src="https://user-images.githubusercontent.com/27287809/161767954-8604e00d-92a4-45b5-a7f6-a90ae977838e.png" width="200"/>

>
> bron afbeeldingen
> 
> Shaheb, J. (2021, 2 juni). JavaScript Async/Await Tutorial – Learn Callbacks, Promises, and Async/Await in JS by Making Ice Cream. freeCodeCamp.Org. Geraadpleegd op 5 april 2022, van https://www.freecodecamp.org/news/javascript-async-await-tutorial-learn-callbacks-promises-async-await-by-making-icecream/
>


#### De basis terminology van een Promise

Een promise kan zijn:

- **pending** \- Nog niet voldaan of afgewezen
- **fulfilled** \- De actie die gerelateerd is aan de promise is geslaagd
- **rejected** \- De actie die gerelateerd is aan de promise is gefaald
- **settled** \- Voldaan of afgewezen

#### Syntax van een Promise

```
let p = new Promise((resolve, reject) => {
  let a = 1 + 1
  if (a == 2) {
    resolve('success')
  } else {
    reject('failed')
  }
})
```

>
> bron code
>
> Web Dev Simplified. (2019, 17 januari). JavaScript Promises In 10 Minutes. YouTube. Geraadpleegd op 5 april 2022, van https://www.youtube.com/watch?v=DHvZLI7Db8E&feature=youtu.be
>

Hierboven zie je dat we een nieuwe variabelen `p` hebben aangemaakt, en die de waarde hebben gegeven van een nieuwe promise. Deze promise object krijgt een parameter  mee, wat een functie is, en deze functie krijgt twee parameters mee. Een `resolve` en een `reject`.

In de functie (de parameter van de promise object), moeten we zeggen wat de promise precies is. We maken hier een variabelen aan genaamd `a`, waar we zeggen dat `a = 1 + 1`. Als `a` gelijk staat aan 2, moet de resolve afgaan (je krijgt dan een 'succes'), maar anders (als `a` niet gelijk staat aan 2), moet de reject af gaan ('failed').

In de `resolve` en `reject` kunnen we alles wat we willen mee geven, maar in dit geval hebben we een string er in gezet met het bericht "succes" of "failed".

In de code hierboven zal je altijd een `succes` terug krijgen, aangezien 1 + 1 altijd 2 is. Maar, als je de waarde van `a` veranderd (naar bijvoorbeeld `a = 1 + 2`), zal het altijd gaan naar `failed`.

Je kan promises gebruiken door iets anders te doen als de promise `resolved` of `rejected` is.

Als je iets wilt doen wanneer de promise `resolved` is, kan je gebruik maken van de `.then()` methode. Als je iets wilt doen wanneer de promise `rejected` is, kan je gebruik maken van de `.catch()` methode.

Met `.then()` kan je dus iets doen _nadat_ de promise resolved is. Je kan bijvoorbeeld een bericht versturen in `.then()` met:

```
p.then((message) => {
 console.log('This is in then then ' + message)
}).catch((message) => {
 console.log('This is the catch ' + message)
})
``` 

>
> bron code
>
> Web Dev Simplified. (2019, 17 januari). JavaScript Promises In 10 Minutes. YouTube. Geraadpleegd op 5 april 2022, van https://www.youtube.com/watch?v=DHvZLI7Db8E&feature=youtu.be
>

Je kan `.then()` aan elkaar linken (chainen), dus wanneer de promised resolved is, doe dan dit, dan dit, dan dit, dan dit, etc. tot het een `.catch()` tegenkomt. Met de `.catch()` methode kan je als de promise rejected is (bijvoorbeeld een error message). 

Als je meerdere promises tegelijkertijd wil laten draaien, kan je ook iets doen met `Promise.all`, `Promise.any` en `Promise.race`. Je kan namelijk met `Promise.all` iets laten returnen (in de vorm van een array), als alle promises resolved zijn. Met `Promise.any` maar het niet uit welke, zolang er maar één promise resolved is. Als er géén promises resolved zijn (en dus allemaal rejected), is de returende promise rejected met een `AggregateError` (meerdere errors in één). Met `Promise.race`, kan je iets returnen, zodra er één van de promises resolved of rejected is.

Als laatste heb je ook nog iets als de `.finally()` methode, wat altijd werkt! Het maakt met die methode dus niet uit of de promise resolved of rejected is.

### Async and Await

Toen promises in JavaScript kwamen met ES6, loste promises een probleem op van asynchrone code (de callback hell). Maar, met promises kwamen er ook complexiteit mee, en ook syntax complexiteit. 

Om de syntax van promises duidelijker te maken (door het synchroon te laten lijken en het zogenaamde 'promise chaining' tegen te gaan), kwamen ze in ES8 (ES2017) met Async & Await. Met Async en Await hebben we eigenlijk geen nieuwe functionaliteiten. Het is een andere manier om een asynchrone functie te schrijven die een promise returned. Het maakt dingen makkelijker te volgen. 

Async & Await wordt daarom ook wel een "syntactic sugar"* genoemd.

>
> \* 
>
> "... a syntax within a programming language that is designed to make things easier to read or to express. It makes the language "sweeter" for human use: things can be expressed more clearly, more concisely, or in an alternative style that some may prefer."
>
> \- Wikipedia
>

Je schrijft een async/await code door voor de functie naam `async` te zetten, en voor het gene wat je wilt returnen `await` te zetten. Bijvoorbeeld:

```
const doSomethingAsync = () => {
  return new Promise(resolve => {
    setTimeout(() => resolve('I did something'), 3000)
  })
}

const doSomething = async () => {
  console.log(await doSomethingAsync())
}

console.log('Before')
doSomething()
console.log('After')

\\ Uitkomst:
\\
\\ Before
\\ After
\\ I did something
```

>
> Bron code
>
> NodeJS Contributers. (z.d.). Modern Asynchronous JavaScript with Async and Await. NodeJS. Geraadpleegd op 5 april 2022, van https://nodejs.dev/learn/modern-asynchronous-javascript-with-async-and-await
>

In het stuk code hierboven zie je bij de uitkomst dat 'before' en 'after' eerst geladen worden en dan pas 'I did something'. Dit is omdat 'I did something' wordt gereturned in de async functie `doSomething()` In deze functie wordt met het keyword `async` laten weten dat het een asynchrone functie is, en zegt hij in die functie dat hij moet wachten met returnen, tot dat `doSomethingAsync()` gereturned is, die zelf een `setTimeout()` van 3 seconden heeft.

Daarom worden eerst 'before' en 'after' gereturned, en daarna (dus na 3 seconden), pas de `doSomething()` functie.

Een ander voorbeeld (met vergelijking tussen een normale asynchrone code met `.then()` en een async/await) is:

```
fetch('https://restcountries.eu/rest/v2/all')
  .then(response => {
    return response.json()
  }).then(json => {
  console.log(json)
  }).catch(err => {
  console.log('errors: ' + err.message)
})


\\ Hier een normale promise `.then()` chain code
\\ Je fetched hier iets van de countries API
\\ Wanneer die klaar is voer je een functie uit met .then()
\\ Wanneer die klaar is voer je een functie uit met .then()
\\ Wanneer er een error is voert hij de .catch uit
```

Om dit te schrijven naar een async/await functie zal het er zo uitzien:

```
async function getData() {
  const response = await fetch('https://restcountries.eu/rest/v2/all')
  const data = await response.json()
  return data
}

getData()
```

oke... we hebben het omgeschreven naar een async/await functie, maar hoe zit dat dan met errors?

dit kan je doen door je `await` code te wrappen in een `try` statement, en je error message te wrappen in een `catch` statement.

Het voorbeeld van hierboven zal er dan zo uitzien:

```
async function getData() {
  try {
    const response = await fetch('https://restcountries.eu/rest/v2/all')
    const data = await response.json()
    return data
  } catch (err) {
    console.log(err)
  }
}

getData()
```

>
> bron code
> 
> Code with Ania Kubów. (2021, 29 augustus). Part 5: Async and Await. YouTube. Geraadpleegd op 5 april 2022, van https://www.youtube.com/watch?v=2MJnTmoAdwI&feature=youtu.be
>

Op deze manier zeg je dat het een asynchrone functie is, moet wachten met het geven van de waarde aan de const, nadat het gene na de await klaar is, en dat die moet proberen om de promises te resolven (`try`). In het geval van de eerst zal het dus zijn, wacht met het geven van een waarde aan `const response`, tot de `fetch` klaar is.

Als er ergens tijdens het proberen met `try` er een error op de try code komt, laat dan de `catch` afgaan met de error message. De statements`try` en `catch` komen altijd gepaard met elkaar.

> bronnen
>
> AggregateError - JavaScript | MDN. (2022, 4 februari). MDN Web Docs. Geraadpleegd op 5 april 2022, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/AggregateError
>
> Code with Ania Kubów. (2021, 29 augustus). Part 5: Async and Await. YouTube. Geraadpleegd op 5 april 2022, van https://www.youtube.com/watch?v=2MJnTmoAdwI&feature=youtu.be
>
> Dev Ed. (2020, 28 maart). Async Javascript Tutorial For Beginners (Callbacks, Promises, Async Await). YouTube. Geraadpleegd op 5 april 2022, van https://www.youtube.com/watch?v=_8gHHBlbziw&feature=youtu.be
>
> Introducing asynchronous JavaScript - Learn web development | MDN. (z.d.). MDN Web Docs. Geraadpleegd op 5 april 2022, van https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Asynchronous/Introducing
>
> NodeJS Contributers. (z.d.). Modern Asynchronous JavaScript with Async and Await. NodeJS. Geraadpleegd op 5 april 2022, van https://nodejs.dev/learn/modern-asynchronous-javascript-with-async-and-await
>
> Promise.any() - JavaScript | MDN. (2022, 15 maart). MDN Web Docs. Geraadpleegd op 5 april 2022, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/any
>
> Promise.race() - JavaScript | MDN. (2021, 20 juli). MDN Web Docs. Geraadpleegd op 5 april 2022, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/race
>
> Shaheb, J. (2021, 2 juni). JavaScript Async/Await Tutorial – Learn Callbacks, Promises, and Async/Await in JS by Making Ice Cream. freeCodeCamp.Org. Geraadpleegd op 5 april 2022, van https://www.freecodecamp.org/news/javascript-async-await-tutorial-learn-callbacks-promises-async-await-by-making-icecream/
>
> try. . .catch - JavaScript | MDN. (2022, 11 maart). MDN Web Docs. Geraadpleegd op 5 april 2022, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/try. . .catch
>
> Web Dev Simplified. (2018, 27 december). Asynchronous Vs Synchronous Programming. YouTube. Geraadpleegd op 5 april 2022, van https://www.youtube.com/watch?v=Kpn2ajSa92c&feature=youtu.be
>
> Web Dev Simplified. (2019a, 17 januari). JavaScript Promises In 10 Minutes. YouTube. Geraadpleegd op 5 april 2022, van https://www.youtube.com/watch?v=DHvZLI7Db8E&feature=youtu.be
>
> Web Dev Simplified. (2019b, 9 februari). JavaScript Async Await. YouTube. Geraadpleegd op 5 april 2022, van https://www.youtube.com/watch?v=V_Kr9OSfDeU&feature=youtu.be
> 