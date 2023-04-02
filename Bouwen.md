# Bouwen

Hier hou ik mijn bouwfase bij. Ik heb hier gedocumenteerd hoe mijn nieuwe versie van visual thinking heb gemaakt ! 🌷

Ik heb een paar dingen nog kunnen overnemen van mijn oude Visual Thinking project van de vorige sprints, maar een groot deel daarvan heb ik ook nog moeten aanpassen, omdat ik er nu achter ben gekomen dat sommige dingen op een andere manier konden. 

### Inhoudsopgave

[Basics: Server side 🌷](https://github.com/moonlightlizaa/server-side-rendering/wiki/Bouwen#basics-server-side)
<br>
[Partials: Head & Custom Properties 🌷](https://github.com/moonlightlizaa/server-side-rendering/wiki/Bouwen#partials-head--custom-properties)
<br>
[Media Queries: Mobile First 🌷](https://github.com/moonlightlizaa/server-side-rendering/wiki/Bouwen#media-queries-mobile-first)

## Basics: Server side

Voor nu heb ik mijn files van mijn profile card gekopieerd en aangepast op het project om er een start mee te maken (want op dit moment kon ik dit nog niet zelf schrijven)

Vervolgens heb ik een `npm install` en `npm start` uitgevoerd, alles is voor nu goed gegaan en ik kan beginnen met mijn project. 

Ik heb voor deze opdracht de Visual Thinking API gebruikt. Ik had een paar dingen moeten aanpassen, omdat ik een copy had gemaakt van mijn profile card files. 

**1. API URL**

Als eerste heb ik mijn API URL gedefineerd met daarin de URL naar de Visual Thinking API. 
<br>
`const url = "https://api.visualthinking.fdnd.nl/api/v1/methods?first=100";`

![wiki-bouwen copy](https://user-images.githubusercontent.com/106411511/229347802-a9bf6035-d7ae-4e07-ac6f-633929c9f83e.jpg)


## Partials: Head & Custom Properties 

Ik heb als eerste mijn head partial gemaakt. Hierin heb ik (naast de link naar CSS, fonts en JS files) de navigatie van mijn website staan, zodat ik dit niet steeds opnieuw hoef te maken. Ook heb ik meteen voor de belangrijke kleuren en fonts van Visual Thinking custom properties gemaakt. 

Dit is vooral handig om te gebruiken, omdat het makkelijk is om dingen aan te passen die ik vaak heb gebruikt. 

![wiki-bouwen-3](https://user-images.githubusercontent.com/106411511/229349643-2ab2dcbd-e914-4fb0-808e-838fde7cad3c.jpg)


## Media Queries: Mobile first

Na de workshop in sprint 6 over Mobile First beginnen ben ik erachter gekomen dat ik het makkelijker vind om mobile first te beginnen dus heb ik het vanaf dat moment ook zo gelaten. 

Ik gebruik hiervoor (bijna) altijd dezelfde media queries en zet ze ook alvast klaar in mijn CSS. het gaat hier om de volgende: 

`@media (min-width: 31em) `

`@media (min-width: 45em) `

`@media (min-width: 68em)`

Hierdoor is mijn website te gebruiken op telefoons, tablets en laptops. Ik test dit tijdens het bouwen met [Polypane](https://polypane.app/) (we love web van 18 januari) maar ook om het even op verschillende apparaten die ik thuis heb te openen. 

Voor mijn mobile design zijn de methodes te zien in 1 column, daarna is het voor de iPad/tablet in 2 columns of 3 (ligt eraan welke je hebt en hoe je scherm gebruikt: horizontaal of verticaal). Voor laptop/ desktop is het 3 columns, maar ik denk erover na om het voor nog grotere schermen te veranderen naar 4, maar voor nu heb ik dat nog niet gedaan. 

![wiki-bouwen-5](https://user-images.githubusercontent.com/106411511/229350022-7e417491-9438-4aa2-89a9-2a6d15a6ed5d.jpg)

