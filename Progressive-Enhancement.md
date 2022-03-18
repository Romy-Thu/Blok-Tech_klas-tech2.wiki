**Opdracht:**
Doe onderzoek naar progressieve verbetering. Bedenk vervolgens het onderdeel dat je tijdens dit project wilt bouwen. Zoek hierbij inspiratie en bedenk wat er dan gebeurd als JavaScript is uitgeschakeld. Zal het dan netjes degraderen naar HTML & CSS?

***
<img align="right" width="250" alt="Screenshot 2022-03-18 at 18 35 42" src="https://user-images.githubusercontent.com/94401597/159054499-8a7d9515-4d7b-40b3-9669-288c29a48a05.png">
Eerst is het belangrijk om te begrijpen wat **progressive enhancement** is.
In 2008 publiceerde Aaron Gustafson “Understanding Progressive Enhancement” bij A List Apart. Hij zette progressieve verbeteringen voorop in het denken van websontwikkelaars. Wat het eigenlijk inhoud is dat je problemen voorkomt in je ontwerp. Het helpt je ook met incompatibiliteiten met browsers de bestrijden.
Soms ondersteunen browsers niet altijd alles wat je maar maakt en ontwerpt. Door progressive enhancement te gebruiken denk je eerst na hoe het zo minimaal mogelijk kan werken om het vervolgens verder te verbeteren en uit te breiden.

Een voorbeeld is een roltrap. Wanneer die werkt is het ideaal, je hoeft niet meer te bewegen om naar boven te komen. Maar wanneer de roltrap niet meer werkt is die nog steeds functioneel. Het is dan gewoon een stilstaande trap. 

Met dit als idee in je achterhoofd moet dus ook gaan designen. Een voorbeeld hiervan is _webfonts_. Je kan zelf 1 importeren met google font bijvoorbeeld. Maar als die niet wordt ondersteund heb je als het goed is een back up die je in je css hebt gezet. Zodat je toch nog een font hebt die je woorden displayed

***
## Mijn Applicatie <br>

**Zonder Javascript**<br>
<img align="left" width="233" alt="Screenshot 2022-03-18 at 18 10 20" src="https://user-images.githubusercontent.com/94401597/159050522-4c109e7b-173b-48b0-9235-097e51d49f85.png">
Hier wil ik me binnen mijn applicatie op gaan richten. Wanneer een gebruiker een formulier niet invult maar wel wilt versturen wil ik dit tegenhouden tot er wel iets is ingevuld of aangeklikt.

Dit kun je voor elkaar krijgen met het HTML element **required**. Dit zet je in de input neer. Wanneer er dan op de submit button wordt geklikt zal er een standaard melding komen met dat je eerst een optie moet selecteren of een veld moet invullen. 
<br>

Daarna kun je required overschrijven met JavaScript. Dit doe je met behulp van  een _.removeAttribute._ Want wanneer JavaScript wel ondersteund wordt wil je de gebruikerservaring verbeteren met JavaScript. Met JavaScript kun je namelijk extra goed zo’n submit button tegenhouden en nagaan of er nog iets ontbreekt aan het formulier. Daarnaast kun je er extra vormgeving aan toevoegen met EventListeners en de bijbehorende classes in de CSS. Wanneer JavaScript wel ondersteund wordt zal de gebruikerservaring nog progressiever verbeterd worden.
<img align="left" width="236" alt="Screenshot 2022-03-18 at 00 15 29" src="https://user-images.githubusercontent.com/94401597/159056449-bdc4a73f-bd91-4564-8a3a-5cb705147c0f.png">



***
<br>
<br>
<br>
<br>
<br>
Als laatst wil ik ook laten zien dat alle matches naast elkaar zijn geplaatst. Zo kan een gebruiker hier doorheen scrollen. Nu komt hier verder geen JavaScript bij kijken, maar dit is wel progressive enhancement te noemen. Wanneer je op een mobiel de applicatie gebruikt kun je deze met je vinger bedienen. Wanneer je op een laptop bekijkt kan je met je muis de scrollbar bedienen maar daarnaast kun je ook door de matches scrollen met je toetsenbord. Dus wanneer je niet werkt met een muis of touchpad kun je alsnog scrollen langs alle matches waarmee je een match kunt krijgen.
<img width="1137" alt="Screenshot 2022-03-18 at 00 14 53" src="https://user-images.githubusercontent.com/94401597/158909086-0d165b00-b7c7-4d8b-83b0-10cededc46af.png">


Hiervoor benoemde ik ook dat het dus progressive enhancement is als je een font gebruikt en deze niet ondersteund wordt, je een back-up font kunt definiëren. Zelf heb ik dit ook toegepast. Zo maak ik gebruik van een font uit Google Fonts. Dit is het font genaamd Inter. Deze kan echter niet ondersteund worden door elk device, daarom heb ik als back-up font Arial gekozen en anders sans-serif. Dit is omdat deze heel erg lijken op het font Inter en haast ondersteund worden door elk device wanneer Inter niet geladen kan worden.

