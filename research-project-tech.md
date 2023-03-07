# Research - Project Tech

Veel van mijn research van Project Tech zal verspreidt staan over mijn wiki. Op deze pagina zal ik ook naar alle onderdelen linken (per week ingedeeld), maar zal ik ook mijn eigen onderzoek hier plaatsen (bijv. onderzoek naar mijn doelgroep), zodat alles ook op deze pagina mooi overzichtelijk komt te staan.


## Inhoudsopgave
- [Week 1](https://github.com/YaraPrins/blok-tech/wiki/research-project-tech#week-1)
  - [Mijn Doelgroep](https://github.com/YaraPrins/blok-tech/wiki/research-project-tech#mijn-doelgroep)
  - [Version Control](https://github.com/YaraPrins/blok-tech/wiki/research-project-tech#version-control) 
  - [History of Git](https://github.com/YaraPrins/blok-tech/wiki/research-project-tech#history-of-git)
  - [Over Git](https://github.com/YaraPrins/blok-tech/wiki/research-project-tech#over-git)
  - [Git flow](https://github.com/YaraPrins/blok-tech/wiki/research-project-tech#git-flow)
  - [Open Source](https://github.com/YaraPrins/blok-tech/wiki/research-project-tech#open-source)
  - [CLI](https://github.com/YaraPrins/blok-tech/wiki/research-project-tech#cli)

- [Week 2](https://github.com/YaraPrins/blok-tech/wiki/research-project-tech#week-2)
  - [Style Research voor mijn app](https://github.com/YaraPrins/blok-tech/wiki/research-project-tech#style-research-voor-mijn-app)
  - [Keuze Version Control](https://github.com/YaraPrins/blok-tech/wiki/research-project-tech#keuze-version-control)

- [Week 3](https://github.com/YaraPrins/blok-tech/wiki/research-project-tech#week-3)
  - [Dev Environment](https://github.com/YaraPrins/blok-tech/wiki/research-project-tech#dev-environment)
  - [IDE](https://github.com/YaraPrins/blok-tech/wiki/research-project-tech#ide) 
  - [Text Editor](https://github.com/YaraPrins/blok-tech/wiki/research-project-tech#text-editor)
  - [Linting](https://github.com/YaraPrins/blok-tech/wiki/research-project-tech#linting)
  - [Formatters](https://github.com/YaraPrins/blok-tech/wiki/research-project-tech#formatters)
  - [Non-code Tools](https://github.com/YaraPrins/blok-tech/wiki/research-project-tech#non-code-tools)
  - [Build Tools](https://github.com/YaraPrins/blok-tech/wiki/research-project-tech#build-tools)

- [Week 4](https://github.com/YaraPrins/blok-tech/wiki/research-project-tech#week-4)  
  - [Clean Code](https://github.com/YaraPrins/blok-tech/wiki/research-project-tech#clean-code)
  - [Design Patterns](https://github.com/YaraPrins/blok-tech/wiki/research-project-tech#design-patterns) 
  - [Refacctored code, before & after](https://github.com/YaraPrins/blok-tech/wiki/research-project-tech#refactored-code-before--after)
  - [Deployment](https://github.com/YaraPrins/blok-tech/wiki/research-project-tech#deployment)

## Week 1

### Mijn Doelgroep

Mijn doelgroep zullen mensen zijn die opzoek zijn naar nieuwe muziek. Deze doelgroep kan ontzettend varieren qua leeftijd, maar zal waarschijnlijk een leeftijdsdoelgroep hebben van 8 - 75 jaar (jonger en ouder is het niet zeker of ze met de technologie om kunnen gaan).

### Version Control

Voor dit onderdeel zal ik doorverwijzen naar een andere wiki pagina over [version control](https://github.com/YaraPrins/blok-tech/wiki/git#version-control)

### History of Git

Git begon in 2005, maar had eigenlijk nog een stukje geschiedenis ervoor. De Linux kernel is een Open Source software project die vrij groot was. In de onderhoud van de vroege jaren van Linux kernel, tussen '91 en '02, waren veranderingen die gemaakt waren aan de software, aangegeven als patches en gearchiveerde bestanden. In 2002 begon het Linux kernel project met het gebruiken van eigen DVCs (Distributed Version Control Systems), genaamd BitKeeper.

In 2005 was de relatie tussen de community die Linux kernel ontwikkelde en de commerciële kant die BitKeeper ontwikkelde, verbroken en werd de gratis status van de tool ingetrokken. Dit zorgde ervoor dat de Linux ontwikkelingscommunity hun eigen tool wilde ontwikkelen gebaseerd op de lessen die ze geleerd hadden tijdens het gebruiken van BitKeeper. Er waren een aantal doelen die ze stelde dat het nieuwe systeem moest hebben: Snelheid, een Simpel Design, sterke ondersteuning voor Niet-Lineaire ontwikkelingen (vertakkingen), Volledig Gedistribueerd, in staat om grotere projecten efficiënt af te handelen (met snelheid en gegevensgrootte).

Dit, was de geboorte van Git. Sinds het begin ervan, is Git gegroeid en gerijpt tot een makkelijk te gebruiken software, die alsnog de originele kwaliteiten behouden heeft.

### Over Git

Git is een VCS (version control system), met als grootste verschil tussen Git en andere VCSs, de manier hoe Git over data nadenkt. Andere VCSs denken over de data die ze bewaren als een set van bestanden en veranderingen die gemaakt zijn over een bepaalde tijdsperiode ( _delta-based version control_ ).

![delta-based version control](https://user-images.githubusercontent.com/27287809/159540160-d6fd9d51-4a70-4027-b807-d30eccb472df.png)


>
> Delta-based version control
> bron: Git - What is Git? (z.d.). Git Scm. Geraadpleegd op 22 maart 2022, van https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F
>

Dit is niet de manier hoe Git omgaat met de data. Het gebruikt eerder een reeks aan snapshots van een miniatuur file systeem. Elke keer als je met Git een commit doet, of de state bewaard van je project, maakt Git eigenlijk een soort van afbeelding van hoe alle bestanden er op dat moment uit zien en bewaard een verwijzing daarvan. Als er geen veranderingen zijn gemaakt, slaat Git niet dat bestand opnieuw op, maar linkt hij naar de vorige (identieke) versie die hij al bewaard heeft. Dus, Git ziet zijn data meer als een reeks van snapshots.

![Data bewaren als reeks snapshots](https://user-images.githubusercontent.com/27287809/159523433-476d6adc-26c3-42e5-9c0a-77b878a8c187.png)

>
> Data bewaren als reeks snapshots
> bron: Git - What is Git? (z.d.). Git Scm. Geraadpleegd op 22 maart 2022, van https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F
>

Over het algemeen voegt Git alleen data toe, en hierom is het ook erg lastig om data te verliezen, aangezien je met Git vorige versies kan inzien en kan herstellen.

Er zijn drie fases van Git: `modified`, `staged` en `committed`. Deze drie fases houden in:

- Modified: Er zijn veranderingen aangebracht aan het bestand maar zijn nog niet  toegewijd aan je database.
- Staged: je hebt het aangepaste bestand gemarkeerd in zijn huidige versie om in je volgende snapshot toe te voegen.
- Commited: je data is veilig opgeslagen in je lokale database.

Dit leidt ons naar de drie hoofd secties van een Git project: de `working tree`, de `staging area` en de `Git directory`.

![Working tree, Staging Area, Git Directory](https://user-images.githubusercontent.com/27287809/159528346-64ab33e1-1666-4e73-9c0b-631ab3e432d4.png)

>
> Working tree, Staging Area, Git Directory
> bron: Git - What is Git? (z.d.). Git Scm. Geraadpleegd op 22 maart 2022, van https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F
>

De working tree is een enkele checkout van één versie van het project. Deze bestanden zijn uit een gecomprimeerde database gehaald in de Git directory, en zijn op je schijf geplaatst om aan te passen of te gebruiken.

De staging area is een bestand wat vaak je Git directory bevat, dat informatie bewaard van wat er in je volgende commit moet staan. 

De Git directory is waar Git de metadata en object database van je project bewaard.

### Git flow

Over het algemeen gaat de Git workflow als volgt: 

1. Je bewerkt je bestanden in je working tree
2. In stappen geef je aan welke veranderingen je in je volgende commit wilt toevoegen , wat alleen die veranderingen toevoegt aan de staging area.
3. Je commit die veranderingen, wat de bestanden neemt hoe ze zijn in de staging area, en bewaard permanent een snapshot naar je Git diretory.

Als een bepaalde versie van een bestand in de Git directory staat, wordt het beschouwd als `committed`, als het bewerkt en toegevoegd is aan de staging area, wordt het beschouwd als `staged`, en als het bewerkt is sinds de checkout maar nog niet is gestaged, wordt het beschouwd als `modified`.

### Open Source

Als een project 'open source' is, betekend dat dat iedereen vrij is om het te gebruiken, te bestuderen, aan te passen en te verder te verspreiden. 

Er zijn een veel verschillende redenen waarom iemand of waarom een organisatie ervoor kiest om hun project open source te maken, zoals: 

- Collaboration: projecten met open source kunnen aanpassingen accepteren van iedereen in de wereld

- Adoption & remixing: open source projecten kunnen door iedereen gebruikt worden voor bijna elk doeleinde, en mensen kunnen het ook gebruiken om andere dingen mee te bouwen

- Transparency: Iedereen kan een open source project inspecteren voor fouten of inconsistenties. Dit is vaak belangrijk voor overheidsinstanties, banken, de zorg, etc.

De term open source is niet specifiek voor software, maar kan ook gaan over boeken, muziek, groepen van data, en nog meer.

Open source is vooral aantrekkelijk omdat het geen geld kost. Maar, dit betekend niet dat het geen geld _mag_ kosten, het is alleen zo door de waarde van open source, dat iedereen het mag gebruiken en een gratis versie aan kan bieden. Hierdoor zijn veelal open source projecten en dergelijke gratis, omdat er anders toch verlies geleden kan worden.

Ieder open source project moet het volgende hebben staan in de documentatie:

- Open source licentie
- README
- Contributing guideline
- Code of Conduct

Als je een open source project begint, _moet_ je een licentie kiezen. Er zijn een aantal verschillende open source licenties, waarvan MIT, Apache 2.0 en GPLv3 de bekendste zijn.

Ook heeft je project, zoals al eerde benoemd, een README nodig. READMEs doen meer dan alleen je project uitleggen. Ze leggen ook uit waarom je project uit maakt en wat gebruikers er mee kunnen doen. Je kan in je README vragen beantwoorden zoals wat doet dit project? Waarom is dit project nuttig? Hoe begin ik? Als ik hulp nodig heb, waar moet ik dan zijn?

In je contributing guidelines kan je je publiek vertellen hoe ze kunnen deelnemen aan je project. Dit kan bijvoorbeeld informatie bevatten over hoe je een bug report moet sturen of hoe je een suggestie aangeeft voor een nieuwe feature, maar kan ook een mogelijkheid zijn om je verwachtingen voor bijdragen aan dit project op te stellen zoals wat voor soort bijdrage zoek je, een roadmap of visie voor het project en hoe bijdragers juist wel of niet in contact met je kunnen komen. 

In het begin kan je contributing guidelines vrij simpel zijn, zoals het uitleggen hoe je een bug report moet sturen of een issue moet filen, maar je kan na verloop van tijd ook wat FAQs er in zetten als je steeds dezelfde vragen krijgt.

In een Code of Conduct beschrijf je de gedragsregels voor het deelnamen aan je project. Dit kan erg waardevol zijn, vooral als je iets maakt voor een community of bedrijf. Het stelt je in staat om een gezonde, constructief community gedrag te ondersteunen, wat de stress van jou als onderhouder kleiner zal maken.

Naast het beschrijven van de gedragsregels over hoe bijdragers zich moeten gedragen, beschrijft een code of conduct ook voor wie deze verwachtingen gelden, wanneer deze van toepassingen zijn en wat er moet gebeuren als er overtreding plaatsvindt. 

### CLI

Voor dit onderdeel zal ik doorverwijzen naar een andere wiki pagina over [command line interface](https://github.com/YaraPrins/blok-tech/wiki/cli#command-line-interface)

## Week 2

### Style Research voor mijn app

### Keuze version control

Ik merk dat ik qua version control voor dit project, afwissel tussen de CLI variant (via powershell of de terminal van VS Code), en de web interface van GitHub. Ik vind voor het pushen van veranderingen en dergelijke de CLI erg fijn en snel werken, en kan ondertussen de commands van `git add .`, `git commit -m "commit"` en `git push` wel dromen haha!
Voor het inzien van mijn code en bewerken van mijn wiki of readme.md, gebruik ik liever de web interface van GitHub, aangezien ik gelijk visueel kan zien wat mijn veranderingen zijn en sneller even iets opzoeken hierin. Ik zal daarom ook veel afwisselen tussen deze twee, maar de GUI van Git zal ik wat links laten liggen. Dit omdat ik mijn pushes veel sneller kan doen (denk ik) in de terminal, dan via de GUI.

## Week 3

### Dev Environment

De developer environment bestaat niet alleen uit Code Editors, maar ook uit Build Tools, Linter/Formatters, en non-code tools. Eigenlijk houdt de developer invironment in, alles wat het leven van jou, als (web)developer, makkelijker maakt. Van je code editor personaliseren met verschillende thema's, fonts, lettergrootte of iconen, tot en met je eigen fysieke omgeving terwijl je aan het coderen bent (denk aan goede bureau stoel vs een houten stoel, genoeg / voldoende licht, hoogte van je stoel, welke muis, laptop/desktop, toetsenbord je gebruikt, etc), of bijvoorbeeld dat je genoeg drinkt en slaapt, of dat je genoeg pauzes neemt.

Er wordt dus eigenlijk heel veel bedoeld met je developer environment, zolang alles bij elkaar er maar voor zorgt dat jij zo goed en zo fijn mogelijk werkt.

### IDE

De term IDE staat voor Integrated Development Environment. Het is een soort gereedschapsriem, met verschillende tools om software mee te schrijven in één omgeving. Het versimpelt software development door het tegelijk in staat stellen van deployment en management van verschillende tools. Zoals code editors, code libraries, compilers en test platforms. Een voorbeeld van een IDE die geschikt is voor web-based applicaties, is Visual Studio Code.

### Text Editor

Voor dit onderdeel zal ik doorverwijzen naar een andere wiki pagina over [mijn text editor](https://github.com/YaraPrins/blok-tech/wiki/editor#text-editor)

### Linting

Voor dit onderdeel zal ik doorverwijzen naar een andere wiki pagina over [linting](https://github.com/YaraPrins/blok-tech/wiki/linters#linters)

### Formatters

Een formatter is net als een linter, een extra toevoeging op je code editor. Het helpt met het behouden van een consistente coding stijl - eigenlijk een soort 'style guide' voor hoe je je code schrijft. Het kan bijvoorbeeld ook stilistische verbeteringen zijn, het formateren van je code maakt het namelijk leesbaarder.
Voorbeelden van formatters zijn bijvoorbeeld editorconfig, wat zorgt dat de instellingen van iedereen waarmee je samenwerkt gelijk zijn, en zorgt dat je nooit wisselt tussen het gebruik van een `tab` of `spatie`.

Bij linters en formatters moet er wel verteld worden welke regels er toegepast moeten worden. Dit kan handmatig, maar zijn ook genoeg templates te vinden om hier in te plakken.

### Non-code Tools

Non-code tools zijn erg breed. Het kan software of een website zijn waar je niet in codeert maar die je uiteindelijk wel helpen voor het maken van je project (zoals Whimsical, Adobe Color, Excalidraw), tot aan je eigen omgeving en leefstijl (genoeg slaap, goede laptop en stoel, genoeg pauzes nemen etc.). 

### Build tools

Build tools zijn toevoegingen die je gebruikt in je project, en worden meestal gebruikt voor het automatiseren of transformeren van code. Denk aan preproccesors, bundlers, postproccesors, compiling, ai, machine learning, etc.

Met een buildtool zoals Sass, kan je niet alleen code nesten in CSS, maar zet hij vervolgens ook deze nieuwe scss bestanden (1 of meer), om naar één css bestand. 

## Week 4

### Clean Code

Voor dit onderdeel zal ik doorverwijzen naar een andere wiki pagina over [Clean Code](https://github.com/YaraPrins/blok-tech/wiki/research-front-end#clean-code)

### Design Patterns

### Refactored code, before & after

### Deployment
Voor dit onderdeel zal ik doorverwijzen naar een andere wiki pagina over [deployment](https://github.com/YaraPrins/blok-tech/wiki/deployment)