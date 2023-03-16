# API's Research

Ik wilde oorspronkelijk gebruik maken van de Spotify API voor het ophalen van data over de titels van nummers, artiesten, albums, en de bijbehorende afbeelding voor het album. Dit verliep in het begin erg moeizaam, omdat de server van de developer dashboard van spotify er erg lang uit lag. Het dashboard bleef maar laden en laden (zie afbeeldingen). 

![api-frustrations-1](https://user-images.githubusercontent.com/27287809/225682559-e1666257-aaf0-45e8-8050-56f266444bff.png)
![api-frustrations-2](https://user-images.githubusercontent.com/27287809/225682562-57a37673-22d2-45a5-ad35-6cf4ebb8f4d6.png)

Toen was ik voor de zekerheid maar gaan kijken naar een andere muziek API, namelijk die van Deezer. Maar, bij Deezer was het probleem dat je een domeinnaam moest opgeven om te kunnen werken met de API, en localhost niet als geldige domein gezien werd. Daarom was ik maar terug gegaan naar de Spotify API.

![api-frustrations-3](https://user-images.githubusercontent.com/27287809/225682564-f9d1a937-b486-4938-b11c-41301c44eb3c.png)
![api-frustrations-4](https://user-images.githubusercontent.com/27287809/225682554-47c30296-6bb2-4c6a-ac45-3d4ed65346e1.png)

Uiteindelijk hadden ze de problemen met de server opgelost en kon ik aan de slag met de API. Dit ging nog steeds niet gemakkelijk. Ik kon er niet achter komen hoe ik precies met deze API aan de slag zou moeten gaan, de documentatie was (in mijn mening) erg onoverzichtelijk en onduidelijk. Ik probeerde te volgen wat ze in de quickstart guide beschreven, maar dit werkte niet. 

Na de hulp en mening van mijn begeleider te hebben ingeschakelt, ben ik overgestapt van API. Ik ga nu niet meer de gegevens ophalen van de artiesten en de nummers om te laten zien in mijn matcher, maar ik laat nu een geolocation api zien bij het sign up gedeelte van mijn applicatie. Dit werd uiteindelijk ook mijn derde laag van de progressive enhancement.

Dit ging ontzettend snel en ik begreep hier meteen alles van. Ik maakte gebruik van een [youtube tutorial](https://youtu.be/3ls013DBcww) die haarfijn uitlegde hoe je deze API kon gebruiken. Na een klein beetje zelf tweaken was me dit allemaal erg snel gelukt om te maken.
`
De code die ik gebruikt heb in mijn JavaScript

```
const locationFieldset = document.querySelector('.location');
const locationLong = document.querySelector('.location div #long');
const locationLat = document.querySelector('.location div #lat');

navigator.geolocation.getCurrentPosition(position => {
  const lat = position.coords.latitude;
  const long = position.coords.longitude;

  locationLat.value = lat;
  locationLong.value = long;
});
```

en hoe dit er uiteindelijk uit kwam te zien op mijn applicatie

![image](https://user-images.githubusercontent.com/27287809/225684879-ce11f199-c65e-494b-b08b-9757e247551f.png)

