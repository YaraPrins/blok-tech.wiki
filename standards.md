# Coding Standards

Mijn Coding Standards zijn alsvolgt:

Wanneer ik een nieuw project aanmaak waar ik uiteindelijk ga werken met bijvoorbeeld HTML, CSS en JS bestanden, zorg ik dat ik als eerste alles meteen met elkaar verbindt. 

Dit doe ik door eerst een map te maken, deze te openen in mijn code editor, en mijn bestanden aan te maken. Mijn CSS en JS bestanden zal ik in een aparte submap zetten genaamd Styles en Scripts. Mijn HTML bestand zal ik niet in een sub-folder zetten. Vervolgens zet ik met de extensie Emmet, een boilertemplate klaar voor mijn HTML door op '! -> enter' te drukken. In mijn Head link ik vervolgens mijn CSS bestand met een `<link>` tag, en zal mijn JS bestand onderaan mijn HTML, net boven de afsluitende `</body>` tag zetten met een `<script>` tag.

Voor het overzichtelijk houden van mijn code maak ik gebruik van de `tab` toets voor het inspringen van mijn code, en zal voor ieder genest gedeelte van mijn code een volgende `tab` gebruiken.

Om een comment neer te zetten gebruik ik grote stukken comments met veel = tekens. Bijvoorbeeld:

```
/*
    =========================================================
    =================== ALGEMENE STYLING ====================
    =========================================================
*/
```

Ik zal overal werken met comments, om mijn HTML, CSS en JS overzichtelijk te houden en aan te duiden waar het gedeelte voor is. Als ik binnen dat stuk nog een onder verdeling moet maken, zal ik gebruik maken van kleinere stukken comments, zoals:

```
/* 
    ====================================
    =============== NAV ================
    ====================================
*/
```

of

```
/* 
    ====================
        Programma's
    ====================
*/
```

Ik zal mijn code schrijven op een logische volgorde, onderverdeeld in gedeeltes, werkend van boven naar onder. Bijvoorbeeld als ik een pagina aan het stylen ben in CSS, zal ik eerst de algemene styling maken, vervolgens de header, de main en onderaan de footer. In die gedeeltes werk ik ook zo goed mogelijk op een (voor mij) logische volgorde, maar zal ook werken met comments om het overzichtelijk te houden voor andere personen die mijn code bekijken.

Bij mijn CSS code zal ik zo veel mogelijk gebruik maken van een logische volgorde van selectoren. Ik zal bijvoorbeeld als ik de link van de tweede div in de derde sectie van mijn main wil stylen, zal ik werken met `main section:nth-of-type(3) div:nth-of-type(2) a` , of zal ik werken met classes met duidelijke benamingen. ID's vermijdt ik zo veel mogelijk, tenzij ik niet anders kan.

Ik zal bij benamingen werken met camelCase.

Ik zal zo vaak mogelijk opslaan en goede back-ups maken, door per keer als ik iets belangrijks af heb gekregen of als ik klaar ben voor die dag op te slaan met een duidelijke beschrijving van wat ik gedaan heb of wat ik de volgende keer moet doen.
Ik zal mijn bestanden of lokaal opslaan met kopieën genaamd met versies en de datum wanneer ik die heb opgeslagen, of zal werken met GitHub om het online op te slaan.