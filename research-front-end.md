# Research - Front-End Development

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

#### 


> bronnen
>
> Copes, F. (2020, 7 maart). The Complete ECMAScript 2015–2019 Guide. Flavio Copes. Geraadpleegd op 5 maart 2022, van https://flaviocopes.com/ecmascript/
>
> Fun Fun Function. (2016, 11 juli). var, let and const - What, why and how - ES6 JavaScript Features. YouTube. Geraadpleegd op 18 maart 2022, van https://www.youtube.com/watch?v=sjyJBL5fkp8&feature=youtu.be
>
> Simpson, K., Sonnerberg, R., Tassia, J., & Molina, C. (z.d.). You don’t know JS yet: Get started - 2nd edition. GitHub. Geraadpleegd op 5 maart 2022, van https://github.com/getify/You-Dont-Know-JS/blob/2nd-ed/get-started/ch1.md

## Week 2

## Week 3

## Week 4