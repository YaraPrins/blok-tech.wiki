# Templating

## Research on Handlebars.js

> Handlebars.js is a compiler built with JavaScript that takes any HTML and Handlebars expression and compiles them to a JavaScript function. This derived JavaScript function then takes one parameter, an object—your data—and it returns an HTML string with the object properties’ values inserted (interpolated) into the HTML. So, you end up with a string (HTML) that has the values from the object properties inserted in the relevant places, and you insert the string on a page.
>
> — **[javascriptissexy.com](https://javascriptissexy.com/handlebars-js-tutorial-learn-everything-about-handlebars-js-javascript-templating/)**

Handlebars is dus een compiler gemaakt met JavaScript en pakt ieder HTML en Handlebars expression, en zet het om in een JS functie. Deze afgeleide JS functie neemt dan één parameter, een object, en geeft het vervolgens weer terug in een HTML string met ingevoerde data, de object eigenschappen en hun waardes. Dit zodat je dan uiteindelijk overblijft met een HTML string die je vervolgens weer ergens anders (op een relevante plek) kan invoeren.

Ook maakt handlebars gebruik van Partials, waardoor je stukken code op kan splitsen en kan ophalen door een paar regels code te schrijven, in plaats van alles op één plek te schrijven. Dit is dus overzichtelijker en scheelt tijd.


***


Ik ben er uiteindelijk achter gekomen dat ik de verkeerde handlebars gebruikte. Hij werkte een tijd lang niet namelijk, maar naar veel onderzoek (en een andere handlebars te gebruiken, namelijk express-handlebars), is het uiteindelijk wel gelukt om dit te laten werken. <br>
Ik merk dat ik (nu het eindelijk werkt) het heel erg prettig werkt, de syntax is fijn, en het is vrij logisch hoe alles werkt (als je het eenmaal weet).