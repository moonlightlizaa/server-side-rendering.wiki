# Bouwen

Hier hou ik mijn bouwfase bij. Ik heb hier gedocumenteerd hoe mijn nieuwe versie van visual thinking heb gemaakt ! 🌷

Ik heb een paar dingen nog kunnen overnemen van mijn oude Visual Thinking project van de vorige sprints, maar een groot deel daarvan heb ik ook nog moeten aanpassen, omdat ik er nu achter ben gekomen dat sommige dingen op een andere manier konden. 

### Inhoudsopgave

[Basics: Server side 🌷](https://github.com/moonlightlizaa/server-side-rendering/wiki/Bouwen#basics-server-side)
<br>
[Partials: Head & Custom Properties 🌷](https://github.com/moonlightlizaa/server-side-rendering/wiki/Bouwen#partials-head--custom-properties)
<br>
[Media Queries: Mobile First 🌷](https://github.com/moonlightlizaa/server-side-rendering/wiki/Bouwen#media-queries-mobile-first)
<br>
[Methodes Toevoegen 🌷](https://github.com/moonlightlizaa/server-side-rendering/wiki/Bouwen#methodes-toevoegen)
<br>
[Laad meer knop 🌷](https://github.com/moonlightlizaa/server-side-rendering/wiki/Bouwen#laad-meer-knop)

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

## Methodes toevoegen 

Het belangrijkste was het toevoegen van mijn methodes in mijn `index.ejs`

1. Ik heb alle methodes op de pagina gekregen met behulp van een JavaScript loop (forEach) om elk method object in de methods array te doorlopen.

2. Ik heb ook een placeholder image toegevoegd voor de methodes die nog geen afbeelding hebben. Deze placeholder image heb ik zelf gemaakt in photoshop, zodat het wel nog in de huisstijl past. Ik heb hiervoor een if else statement gebruikt en die werkt als volgt: 

Als het method object een template bevat met een URL van de image, dan wordt deze template image gebruikt als de bron van de image `(<img src="<%= method.template.url %>" alt="Voorbeeld van <%= method.title%>">)` Zo niet, dan wordt er de placeholder image gebruikt `(<img src="/assets/placeholder.jpg" alt="Placeholder Image">)`.

3. Met `<h2><%= method.title %></h2>` heb ik ervoor gezorgd dat de namen van de methodes ook zichtbaar werden onder de afbeelding. 


![wiki-bouwen-6](https://user-images.githubusercontent.com/106411511/229350595-7cd02c38-7fd2-4112-9f9a-700f5d796021.png)


In mijn screenshot hierboven zie je ook de CSS die ik heb toegepast op de methodes. Dit is de CSS van mijn mobile versie. Voor mijn grotere schermen heb ik gebruik gemaakt van een CSS Grid. 

## Laad meer knop

Ik heb ook een laad meer knop toegevoegd, want op dit moment laat het heel veel methodes zien in 1 keer. Ik heb met JavaScript (en een klein beetje hulp van ChatGPT toen het even niet werkte) ervoor gezorgd dat het er eerst 12 laat zien en als je op de laad meer knop klikt alle andere methodes erbij komen. Ondertussen veranderd te laad meer knop in een laad minder knop en kan je weer terug gaan naar het zien van 12 methodes.

Ik heb in mijn code comments geplaatst die uitleggen wat er gebeurd in mijn laad meer knop: [code](https://github.com/moonlightlizaa/server-side-rendering/blob/c18411498fbfc38683cb5e2c6d1d8844c3611ae0/public/scripts/script.js#L12)

![laadmeer](https://user-images.githubusercontent.com/106411511/229375069-3e00ca76-dd07-40c1-a3e4-2b30471e4b52.jpg)



