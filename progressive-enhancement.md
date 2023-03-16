# Progressive Enhancement

Explain in your own words what a progressive enhancement is. Then document the research you did on your progressive enhancement feature.

What examples did you find?
Did you make any sketches of your progressive enhancement idea?

Het woord _progressive_ in _progressive enhancement_ betekent het creëren van een ontwerp dat een eenvoudigere, maar nog steeds bruikbare, ervaring biedt voor gebruikers van oudere browsers en apparaten met beperkte mogelijkheden, terwijl het tegelijkertijd een ontwerp is dat de user experience verbetert naar een meer boeiende, volledig uitgeruste ervaring voor gebruikers van nieuwere browsers en apparaten met uitgebreidere mogelijkheden.

![voorbeeld progressive enhancement](https://user-images.githubusercontent.com/27287809/159024351-2f779404-b37e-4c56-bf87-c8385177f70c.png)

## Progressive Enhancement: What It Is, And How To Use It?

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

## Implementatie PE bij Musicr

De progressive enhancement die ik heb geimplementeerd bij mijn applicatie Musicr is voor het gedeelte van een account aanmaken (de 'sign up pagina'). Bij de eerste laag, de html laag, gebruik ik niet alleen de standaard `<form>` tags met de bijhordende `<fieldsets>`, `<labels>` en `<inputs>` maar gebruik ik daarbij een aantal attributen, zoals `type`, `value`, `minlength`, `maxlength` en `require`. Hierbij kan je dus zonder de tweede en derde laag nog steeds gebruik maken van de inschrijf velden.

De tweede laag van mijn PE is de CSS laag, waarbij ik gebruik maak van de pseudo-classes zoals `:valid` en `:active`. Hierbij zou je meteen feedback terug krijgen van de browser waar je bent, en of de gegevens die je hebt ingevuld valide zijn voor het formulier.

Als laatste de derde laag, ofwel de JavaScript laag. Hierbij heb ik de geolocation api gebruikt. Als je JavaScript aan hebt staan, en je de locatie delen toestaan, vult hij automatisch jouw coördinaten in waar je je op dat moment begint, maar zodra de JavaScript uitstaat, kan je die alsnog zelf invullen. De JavaScript en API zijn dus een toevoeging op de al bestaande twee lagen, en kan worden gezien als de derde laag in Progressive Enhancement.

