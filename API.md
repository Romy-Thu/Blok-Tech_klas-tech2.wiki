**Opdracht** <br>
Doe onderzoek naar Web API’s. Hoe werken ze? Wat doen ze?

# Ten eerste wat is een **API?**
Op het moment zijn we verbonden met de gehele wereld. We kunnen kopen, verzenden, ontvangen en zelfs pinnen waar me waar willen. Maar wat zorgt ervoor dat dat van de ene plek naar de andere gaat? Een API (Application Programming Interface) is een software-interface die het mogelijk maakt dat twee applicaties met elkaar kunnen communiceren. Je zou kunnen zeggen de boodschapper die een verzoek indient bij een provider en vervolgens het antwoord terugkoppelt.

Met API’s is het dus gemakkelijker om een programma te ontwikkelen. Developers kunnen complexe processen gemakkelijk hergebruiken met maar kleine beetjes code. Zo kan het ontwikkelen van apps veel sneller gaan. Daarnaast zijn ontwikkelaars met API’s veel productiever, omdat ze niet steeds opnieuw hoeven uit te zoeken hoe ze een applicatie moeten bouwen. De standaard functionaliteiten kunnen ze API’s halen waardoor ze meer tijd hebben voor het maken van de unieke functionaliteiten.

https://www.salesforce.com/nl/blog/2019/10/wat-is-een-api.html
https://nl.wikipedia.org/wiki/Application_programming_interface
https://www.talend.com/resources/what-is-an-api/#:~:text=The%20Google%20Maps%20API%20and,the%20provider's%20site%20as%20well.

# Onderzoek API's
### @font-face
De _FontFaceinterface_ vertegenwoordigt een enkel bruikbaar lettertype. Het maakt controle over de bron van het lettertype mogelijk, zijnde een URL naar een externe bron, of een buffer; het maakt ook controle over wanneer het lettertype wordt geladen en de huidige status ervan.

```
async function loadFonts() {
    const font = new FontFace('myfont', 'url(myfont.woff)');
    // wait for font to be loaded
    await font.load();
    // add font to document
    document.fonts.add(font);
    // enable font with CSS class
    document.body.classList.add('fonts-loaded');
}
```
^ voorbeeld van https://developer.mozilla.org/en-US/docs/Web/API/FontFace/FontFace 

### Foodish 
Deze Public API krijgt telkens een nieuw random food foto, als je hem refreshed. Deze API maakt gebruik van Node.js/Express.js om een ​​willekeurig beeld te krijgen van voedselgerechten.

<img width="1680" alt="Screenshot 2022-03-18 at 18 03 14" src="https://user-images.githubusercontent.com/94401597/159049274-02295ec7-e29e-4a54-84c6-bbd32bfc82a2.png">

Eindpunten

| Routes  | Beschrijving |
| ------------- | ------------- |
| GE/api | Willekeurig gerecht uit willekeurige categorie. |
| Content Cell  | Content Cell  |

Voorbeeld aanvraag-

GET /api/

Voorbeeld Reactie-
```
{"image":"https://foodish-api.herokuapp.com/images/burger/burger101.jpg"}
```



https://github.com/surhud004/Foodish#readme