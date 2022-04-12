**Opdracht** <br>
De code die je schrijft moet worden uitgevoerd door computers, maar de code zelf wordt gelezen door mensen. Daarom is het belangrijk dat je code gemakkelijk te lezen. Ga terug naar je code en zorg ervoor dat deze makkelijker te begrijpen zijn voor “buitenstaanders” van je project.
Refactor delen van je JavaSript code. Haal alle verdere code weg die je niet meer nodig hebt. Documenteer de verschillen

```
const {utilsDB} = require('./utils/db')
```
Voor mij was dit duidelijk, over wat het doet. maar voor een buitenstaander niet. dus daarom moeten er comments bij + plus na "prettier" is het nog duidelijker

```
// Hiermee haal ik het db.js bestand op.
const {
  utilsDB
} = require('./utils/db')
```

De volgende code wordt uitgevoerd wanneer je de applicatie laad.

```
// async geeft aan dat dit een functie is waarin dingen langer duren, zoals data uit een database halen
// res.render() wordt gebruikt om een view te renderen en verstuurd de gerenderde HTML naar de client.
// duurt wat langer nog even wachten...
app.get("/", async (req, res) => {
  // data uit de database wat in een array is gestopt wordt nu in de constante gebruikers gezet.
  const gebruikers = await test(client);

  console.log(gebruikers);

  // ophalen gebruikers database
  res.render("matches", {
    gebruikers: gebruikers,
  });
});
```

Ik had al prettier erop gedaan, en comments erbij geschreven. maar als dat niet was dan zag het er waarschijnlijk zo uit


```
app.get("/", async (req, res) => {

  // wat in array staat naar const
  const gebruikers = await utilsDB(client);

  // ophalen dieren database
  res.render("matches", {gebruikers:gebruikers});
});
```

Wanneer ik de ESLint run op mijn index.js krijg ik veel kleine foutjes te zien. Hier zie je de eerste daarvan:
<img width="687" alt="Screenshot 2022-03-17 at 23 55 32" src="https://user-images.githubusercontent.com/94401597/158907417-de8ba635-8328-47d6-9908-3c06ea3683e1.png"> <br>
Hier zie je dat ik aantal dingen niet heb gebruikt en dat sommige dingen undefiend zijn

Ik heb in mijn _**.eslint.json**_ dit toegevoegd en nu geeft hij de melding niet meer.
"Om omgevingen in een configuratiebestand op te geven, gebruikt je de env-sleutel en geeft je op welke omgevingen je wilt inschakelen door elke omgeving in te stellen op **true**. Het volgende schakelt bijvoorbeeld de browser-, es6- en Node.js-omgevingen in:"
```
"env": {
    "es6": true,
    "node": true,
    "browser": true,
    "amd": true
```
<img width="600" alt="Screenshot 2022-04-12 at 17 21 35" src="https://user-images.githubusercontent.com/94401597/162996897-0d14e3fa-6617-4d9d-a5ad-869f9e894289.png">

Omdat ik bodyparser & Multer niet gebruik, heb ik die weggehaald in mijn index.js.
Nu is mijn eslinter error free
<img width="571" alt="Screenshot 2022-04-12 at 17 24 43" src="https://user-images.githubusercontent.com/94401597/162997854-eb65d031-c2ed-443d-965e-20964d5034da.png">

