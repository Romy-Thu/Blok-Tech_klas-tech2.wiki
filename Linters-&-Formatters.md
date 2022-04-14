**Linters**
**Opdracht:**<br>
Er zijn talloze tools beschikbaar die je helpen bij het ‘opschonen’ van je code, zoals linters. beautifiers, en (type-)checkers. Grofweg worden ze onderverdeeld in twee categorieën: linters en formatters.
Onderzoek wat ze doen en welke jij gaat installeren.

#linter
Een linter is een tool die je helpt consistent, betere code te schrijven. Een linter analyseert je code en vindt bijvoorbeeld verouderde code, memory leaks of syntax fouten. In mijn project gebruik ik ook een linter; ESLint.


![eslint](https://user-images.githubusercontent.com/94401597/163180911-94e83e8c-e349-4707-bc82-d24c6883a3f9.png)
### ESLint

ESLint analyseert uw code statisch om snel problemen te vinden. ESLint is ingebouwd in de meeste teksteditors en u kunt ESLint gebruiken als onderdeel van uw continue integratiepijplijn.

**Pro's**
* Goede ES6-ondersteuning
* Zeer flexibele regelset
* Waarschuwingen en foutmeldingen wissen
* Functionaliteit kan worden uitgebreid met een breed scala aan plug-ins

**nadelen**
* Vereist enige configuratie voor gebruik
* De documentatie kan een schot in de roos zijn

![68747470733a2f2f7777772e72657a6f75727a652e636f6d2f727a2d73746f726167652f323032302f30392f4a534c696e742d446576656c6f7065722d546f6f6c2d4a6176615363726970742d5265736f75726365732d436f64652d506c617967726f756e642e6a7067](https://user-images.githubusercontent.com/94401597/163378575-be3aaf38-dd91-4f39-b492-224b4a418882.jpeg)

### JSLint
Het is een statische code-analysetool die wordt gebruikt bij softwareontwikkeling om te controleren of de JavaScript-broncode voldoet aan de codeerregels. Het wordt voornamelijk geleverd als een browsergebaseerde webtoepassing die toegankelijk is via hun domein, maar er zijn ook aanpassingen aan de opdrachtregel.

**Pro's**
* Dwingt een zeer hoge standaard af
* Geen installatie vereist

**nadelen**
* Zeer eigenwijs
* Moeilijk om te weten welke regel welke fout veroorzaakt

![jshint-logo](https://user-images.githubusercontent.com/94401597/163269969-7e0ae95a-619d-4148-94d1-1db6e8605194.jpeg)
### JSHint
JSHint is een community-gestuurde tool die fouten en potentiële problemen in JavaScript-code detecteert. Omdat JSHint zo flexibel is, kun je het eenvoudig aanpassen in de omgeving waarin je verwacht dat je code wordt uitgevoerd. JSHint is openbaar beschikbaar en zal altijd zo blijven.

**Pro's**
* Aanpasbare regelset
* Wordt geleverd met ondersteuning voor veel bibliotheken
* Basis ES6-ondersteuning

**nadelen**
* Geen manier om ESnext te ondersteunen
* Moeilijk om te weten welke regel een fout veroorzaakt

### Conclusie
Ik heb nog nooit van een linter gehoord of ermee gewerkt, dus dit is nieuw voor mij, maar na enig onderzoek besloot ik voor ESLint te kiezen omdat overal waar ik las over linters ESLint naar voren kwam en mensen er positief over waren. Een reden om voor ESlint te kiezen was ook omdat de meeste van mijn medestudenten er ook mee werken, dus als ik ergens mee zit kan ik ze om hulp vragen.

### In het kort over de linters

|    |ESlint     | JSlint    | JSHint    |
| ------------- | ------------- | -------- | -------- |
| Documentatie         | Goed        | Slect  | Goed  |
| Configureerbaar      | Ja         | nee  | ja  |
| Custom rules      | Ja        | Nee  | Nee  |
| Uitbreng datum      | 2013       | 2002  | 2011  |
| Configuratie nodig?      | Ja        | Nee | Nee |


## Formatters
Een formatter zorgt ervoor dat je code er automatisch mooi uit komt te zien. Ik heb in mijn wiki pagina Text Editor heb ik al eerder benoemd dat ik de extention Beautify heb geïnstalleerd. Dit is een voorbeeld van een formatter. Wanneer ik “Shift + option + F” intik wordt mijn code automatisch netjes gemaakt. Denk hierbij vooral aan inspringingen.

Zonder formatter:<br>
<img width="951" alt="Screenshot 2022-04-13 at 14 46 43" src="https://user-images.githubusercontent.com/94401597/163183150-e75e9967-0730-42d0-9504-e78454e67ff8.png">

Met formatter:<br>
<img width="875" alt="Screenshot 2022-04-13 at 14 47 03" src="https://user-images.githubusercontent.com/94401597/163183221-8f51d92b-c5ff-4574-baa8-3df5739fbe43.png">

Door een formatter te gebruiken zorg je ervoor dat je code overdraagbaar wordt. Anderen kunnen je code gemakkelijker begrijpen wanneer deze is gemaakt volgens bepaalde code regels. Maar niet alleen het begrijpen wordt er makkelijker van, zo kunnen andere ontwikkelaars ook verder met jouw code werken. Vooral handig wanneer je in een team samenwerkt aan 1 applicatie.

De regels die formatters aanhouden zijn vaak de industry standard. Omdat niet iedereen die standaard gebruikt, zijn er ook formatters die custom rules toestaan. Een voorbeeld van zo'n formatter is Beautify. Beautify is een formatter die te downloaden is als extensions in vscode. In eerste instantie was de custom rules mogelijkheid van beautify een groott aantrekpunt voor mij. Na het gebruiken van de extension met de default settings kwam ik er echter achter dat ik de default settings wel goed vond.

Een formatter die ik eerder gebruikt had is prettier. Ook dit is een extension die te downloaden is in vscode. De reden dat ik deze formatter niet meer gebruik is omdat deze formatter botste met mijn linter. Omdat prettier niet instelbaar is zoals beautify, kon ik niks doen aan dit probleem. Hierdoor ben ik overgestapt op beautify.

## Bronnen
### Linters
https://www.testim.io/blog/what-is-a-linter-heres-a-definition-and-quick-start-guide/
https://eslint.org/
https://www.digitalocean.com/community/tutorials/linting-and-formatting-with-eslint-in-vs-code
https://eslint.org/docs/user-guide/getting-started

### Formatters
https://marketplace.visualstudio.com/items?itemName=HookyQR.beautify
https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode