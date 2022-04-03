# Deployment

Voor het live zetten van onze code (deployen), kregen we een aantal Hosting Platforms aangeraden, waaronder Heroku en DigitalOcean. DigitalOcean werd als iets ingewikkelder beschouwd, en omdat ik nog helemaal niet bekend was met het deployen van mijn code (naast GitHub pages), heb ik gekozen voor Heroku, aangezien deze redelijk makkelijk was om te gebruiken.

Als eerste heb ik een account gemaakt op [Heroku](heroku.com), en vervolgens heb ik mijn GitHub gekoppeld. Daarna heb ik een repository gekozen om te deployen, (blok-tech), en ik kreeg in eerste instantie het niet voor elkaar om hem live te krijgen. 

Dit kwam uiteindelijk omdat ik gebruik maakte van "nodemon" in mijn code, om niet elke keer de server te hoeven herstarten, maar nodemon werkt niet met Heroku. Hierom heb ik mijn code aangepast van `script: nodemon server.js` naar `script: node server.js`. Hierna kreeg ik nog een foutmelding, maar dit had te maken omdat ik iets verkeerd had geschreven in mijn code. Na dit aangepast te hebben werkte hij wel!

Ik had op dat moment nog geen verbinding gemaakt met MongoDB (mijn database) in mijn code, maar na dit gedaan te hebben moest ik alleen nog even de Keys van mijn database toevoegen, en heb hem toen opnieuw gedeployed, en gelukkig werkte hij meteen.

Ik vind Heroku erg prettig werken (al kan je gratis maar één app deployen per keer), en zal ook zeker gaan denken om een betaalde versie van Heroku aan te schaffen om meerdere apps te kunnen deployen.