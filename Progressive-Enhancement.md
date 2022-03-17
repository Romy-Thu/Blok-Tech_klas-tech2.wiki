**Opdracht:**
Doe onderzoek naar progressieve verbetering. Bedenk vervolgens het onderdeel dat je tijdens dit project wilt bouwen. Zoek hierbij inspiratie en bedenk wat er dan gebeurd als JavaScript is uitgeschakeld. Zal het dan netjes degraderen naar HTML & CSS?

Eerst is het belangrijk om te begrijpen wat **progressive enhancement** is.
In 2008 publiceerde Aaron Gustafson “Understanding Progressive Enhancement” bij A List Apart. Hij zette progressieve verbeteringen voorop in het denken van websontwikkelaars. Wat het eigenlijk inhoud is dat je problemen voorkomt in je ontwerp. Het helpt je ook met incompatibiliteiten met browsers de bestrijden.
Soms ondersteunen browsers niet altijd alles wat je maar maakt en ontwerpt. Door progressive enhancement te gebruiken denk je eerst na hoe het zo minimaal mogelijk kan werken om het vervolgens verder te verbeteren en uit te breiden.

Een voorbeeld is een roltrap. Wanneer die werkt is het ideaal, je hoeft niet meer te bewegen om naar boven te komen. Maar wanneer de roltrap niet meer werkt is die nog steeds functioneel. Het is dan gewoon een stilstaande trap. 

Met dit als idee in je achterhoofd moet dus ook gaan designen. Een voorbeeld hiervan is webfonts. Je kan zelf 1 importeren met google font bijvoorbeeld. Maar als die niet wordt ondersteund heb je als het goed is een back up die je in je css hebt gezet. Zodat je toch nog een font hebt die je woorden displayed
<img width="874" alt="Screenshot 2022-03-18 at 00 04 14" src="https://user-images.githubusercontent.com/94401597/158908195-9af80507-46d8-43b6-87e6-7ad9c6ce909c.png">


Hier wil ik me binnen mijn applicatie op gaan richten. Wanneer een gebruiker een formulier niet invult maar wel wilt versturen wil ik dit tegenhouden tot er wel iets is ingevuld of aangeklikt.

Dit kun je voor elkaar krijgen met het HTML element **required**. Dit zet je in de input neer. Wanneer er dan op de submit button wordt geklikt zal er een standaard melding komen met dat je eerst een optie moet selecteren of een veld moet invullen. 
<br>
Zo ziet de applicatie eruit zonder ondersteuning van JavaScript:



Daarna kun je required overschrijven met JavaScript. Dit doe je met behulp van .removeAttribute. Want wanneer JavaScript wel ondersteund wordt wil je de gebruikerservaring verbeteren met JavaScript.
Met JavaScript kun je namelijk extra goed zo’n submit button tegenhouden en nagaan of er nog iets ontbreekt aan het formulier. Daarnaast kun je er extra vormgeving aan toevoegen met EventListeners en de bijbehorende classes in de CSS.
Wanneer JavaScript wel ondersteund wordt zal de gebruikerservaring nog progressiever verbeterd worden.

Zo met javascript:
<img width="233" alt="Screenshot 2022-03-18 at 00 16 04" src="https://user-images.githubusercontent.com/94401597/158909169-81e9a5a3-b5a3-454b-bb1f-c1a541eeb61c.png">



Als laatst wil ik ook laten zien dat alle matches naast elkaar zijn geplaatst. Zo kan een gebruiker hier doorheen scrollen. Nu komt hier verder geen JavaScript bij kijken, maar dit is wel progressive enhancement te noemen. Wanneer je op een mobiel de applicatie gebruikt kun je deze met je vinger bedienen. Wanneer je op een laptop bekijkt kan je met je muis de scrollbar bedienen maar daarnaast kun je ook door de matches scrollen met je toetsenbord. Dus wanneer je niet werkt met een muis of touchpad kun je alsnog scrollen langs alle matches waarmee je een match kunt krijgen.
<img width="1137" alt="Screenshot 2022-03-18 at 00 14 53" src="https://user-images.githubusercontent.com/94401597/158909086-0d165b00-b7c7-4d8b-83b0-10cededc46af.png">

