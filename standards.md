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