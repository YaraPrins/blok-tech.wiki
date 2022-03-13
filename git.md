# Version Control

Version control: systeem dat veranderingen opslaat naar een bestand of bestanden over een specifieke tijd, zodat je specifieke bestanden later kan terug roepen.
Version Control heeft de afkorting VCS, en is verstandig om te gebruiken. Het maakt het mogelijk om  geselecteerde bestanden of het volledige project, terug te laten vallen naar een vorige staat, veranderingen vergelijken over een bepaalde tijd, en je kan zien wie iets voor het laatst heeft aangepast (en wat misschien een probleem veroorzaakt kan hebben), en nog meer.
Het gebruik van een VCS betekent meer en deels dat wanneer je in de problemen raakt, iets fouts doet, of bestanden verliest, je het makkelijk kan herstellen door terug te vallen op een eerdere versie.

## Lokale Version Control Systemen
<figure>
<img src="https://git-scm.com/book/en/v2/images/local.png" alt="Figuur 1, Local Version Control" width="300" align="right"/>
<figcaption>Figuur 1, Local Version Control</figcaption>
</figure>
Een veelgebruikte manier van version control is door bestanden te kopiëren naar een andere map. Dit doen veel omdat het zo simpel is, maar het kan ook erg snel leiden tot fouten. Het is vrij gemakkelijk om te vergeten in welke map je bent en per ongeluk bestanden in de verkeerde map te zetten, of bestanden herschrijven die je niet overschreven wilde hebben.
Om deze problemen tegen te gaan, hebben programmeurs een tijd geleden lokale VCSs ontwikkeld, die een simpele database hadden die alle veranderingen van bestanden bij hield onder een herziening.
Een van de populairste VCSs was een systeem genaamd RCS. RCS werkt door middel van patch sets (het verschil tussen bestanden) in een speciale format op een schijf; het kan vervolgens namaken hoe een bestand er uit zag op ieder punt in de tijd, door alle patches bij elkaar op te tellen.

## Gecentraliseerde Version Control Systemen
<figure>
<img src="https://git-scm.com/book/en/v2/images/centralized.png" alt="Figuur 2, Centralized Version Control" width="300" align="right"/>
<figcaption>Figuur 2, Centralized Version Control</figcaption>
</figure>
Het volgende grote probleem waar mensen tegenaan liepen was dat ze met andere developers moesten samenwerken op andere systemen. Om dit probleem tegen te gaan waren Centralized Version Control Systems (CVCSs) ontworpen.
Deze systemen hebben een enkele server die alle versies van bestanden bevat, en een aantal clients die bestanden van dat centrale punt halen. Dit is voor jaren lang de standaard geweest voor version control.
Deze setup biedt veel voordelen, vooral ten opzichten van lokale VCS’en. Iedereen weet bijvoorbeeld tot op zekere hoogte wat iedereen op het project doet. Beheerders hebben controle over wie wat kan doen, en het is veel gemakkelijker om een CVCS te beheren dan om met lokale databases op elke client om te gaan. 
Maar, deze setup heeft ook serieuze nadelen. De meest duidelijke is dat wanneer de server down gaat, niemand wat kan doen voor een bepaalde tijd en kan er ook niets opgeslagen worden. Een ander punt is dat als de harde schijf waarop de centrale database staat beschadigd raakt en er geen goede back-ups zijn bewaard, je letterlijk alles verliest. Lokale VCSs ervaren deze zelfde problemen, als je volledige geschiedenis van een project zich op één plek bevindt, is een kans dat je alles verliest.

## Gedistribueerde Version Control Systemen
<figure>
<img src="https://git-scm.com/book/en/v2/images/distributed.png" alt="Figuur 3, Distributed Version Control" width="300" align="right"/>
<figcaption>Figuur 3, Distributed Version Control</figcaption>
</figure>
Dit is waar Distributed Version Control Systems (DVCSs) in het spel komen. In een DVCS (zoals Git), kunnen klanten niet zomaar de laatste snapshot van de bestanden ophalen, maar weerspiegelen ze de volledige repository, inclusief de volledige geschiedenis ervan. Dus, als er een server down gaat en de samenwerking ging volledig via die server, kan elk van de klant zijn repositories naar de server worden gekopieerd om deze te herstellen. Elke kloon is dus eigenlijk een volledige back-up van alle gegevens.  
Bovendien gaan veel van deze systemen redelijk goed om met het hebben van verschillende externe repositories waarmee ze kunnen werken, zodat je met verschillende groepen mensen tegelijkertijd op verschillende manieren binnen hetzelfde project kunt samenwerken. Hiermee kan je verschillende soorten workflows instellen die niet mogelijk zijn in CVCSs, zoals hiërarchische modellen
