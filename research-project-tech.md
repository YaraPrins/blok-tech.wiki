# Research - Project Tech

Veel van mijn research van Project Tech zal verspreidt staan over mijn wiki. Op deze pagina zal ik ook naar alle onderdelen linken (per week ingedeeld), maar zal ik ook mijn eigen onderzoek hier plaatsen (bijv. onderzoek naar mijn doelgroep), zodat alles ook op deze pagina mooi overzichtelijk komt te staan.

## Week 1

### Mijn Doelgroep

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

### CLI

Voor dit onderdeel zal ik doorverwijzen naar een andere wiki pagina over [command line interface](https://github.com/YaraPrins/blok-tech/wiki/cli#command-line-interface)


## Week 2

### Soorten Licences

### Community Files

### Style Research voor mijn app

### Keuze version control

Ik merk dat ik qua version control voor dit project, afwissel tussen de CLI variant (via powershell of de terminal van VS Code), en de web interface van GitHub. Ik vind voor het pushen van veranderingen en dergelijke de CLI erg fijn en snel werken, en kan ondertussen de commands van `git add .`, `git commit -m "commit"` en `git push` wel dromen haha!
Voor het inzien van mijn code en bewerken van mijn wiki of readme.md, gebruik ik liever de web interface van GitHub, aangezien ik gelijk visueel kan zien wat mijn veranderingen zijn en sneller even iets opzoeken hierin. Ik zal daarom ook veel afwisselen tussen deze twee, maar de GUI van Git zal ik wat links laten liggen. Dit omdat ik mijn pushes veel sneller kan doen (denk ik) in de terminal, dan via de GUI.

## Week 3

### IDE

### Text Editor

Voor dit onderdeel zal ik doorverwijzen naar een andere wiki pagina over [mijn text editor](https://github.com/YaraPrins/blok-tech/wiki/editor#text-editor)

### Linting

Voor dit onderdeel zal ik doorverwijzen naar een andere wiki pagina over [linting](https://github.com/YaraPrins/blok-tech/wiki/linters#linters)

### Formatters

### Non-code Tools

### Build tools

## Week 4

### Clean Code

### Design Patterns

### Refactored code, before & after

### Deployment
