# Client Side Component

Ik heb globaal al verteld in de pagina [Progressive Enhancement](https://github.com/YaraPrins/blok-tech/wiki/progressive-enhancement) hoe ik het heb geïmplementeerd, maar hier nog even verduidelijking voor de Client Side code.

Dit is de Clientside JavaScript code die ik gebruikt heb voor mijn applicatie. Dit wordt ondersteunt door alle browsers. De fallback voor als de JavaSript niet werkt is dat de gebruiker handmatig deze coördinaten nog in kan voeren.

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
