# Git strategy
**Opdracht:**

Implementeer je git strategy. Hoe ga je commit berichten schrijven? Ga je branches maken? Ga je gebruik maken van issues? Kijk gewoon hoe je het het leukst vindt om git op de terminal te gebruiken.

Ik wil dat mijn git strategy vooral eenvoudig en makkelijk te gebruiken wordt. Hierbij wil ik duidelijke commit messages schrijven. Zo zal ik benoemen wat er gewijzigd of toegevoegd wordt en voor welk vak het het huiswerk is. Dit is dan ook makkelijk te begrijpen voor een buitenstaander of toekomstige teamgenoten. Voorbeelden hiervan zijn:

“Huiswerk be/p/fe week klaar”
“Feedback verwerkt week1”
“Opdracht ... BE/p/FE klaar”
“versie 1 README.md”
“Update README.md”
“toevoeging nieuwe afbeeldingen”

Bij deze voorbeelden zie je goed wat er gedaan is, en kan ik dus goed mijn versie beheer bijhouden. ik zal mijn bericht ook kort en krachtig houden, zodat je wel ziet/leest wat er is veranderd, zonder dat er een heel lap tekst bij is. Daarnaast wil ik het voor mezelf simpel houden. Ik ga pas branches gebruiken wanneer ik alles snap op git & github. De issues gebruik ik vooral voor registratie voor huiswerk en het krijgen van feedback.

https://www.freecodecamp.org/news/how-to-write-better-git-commit-messages/

***

# API
Opdracht:
Doe onderzoek naar Web API’s. Hoe werken ze? Wat doen ze?

Op het moment zijn we verbonden met de gehele wereld. We kunnen kopen, verzenden, ontvangen en zelfs pinnen waar me waar willen. Maar wat zorgt ervoor dat dat van de ene plek naar de andere gaat?

API staat voor Application Programming Interface. Dit is een software “tussenpersoon” waarmee twee applicaties met elkaar kunnen communiceren. Elke keer wanneer je een app gebruikt, zoals een weer app, maak je gebruik van een API.
De app maakt namelijk een connectie met het internet en verzend data naar een server. Deze server haalt die gegevens op, interpreteert ze, voert de benodigde actie uit en verzend dit uiteindelijk terug naar je app. Deze data wordt uiteindelijk voor jou gepresenteerd op zo’n manier dat je de data duidelijk kan lezen en gebruiken.

Met API’s is het dus gemakkelijker om een programma te ontwikkelen. Developers kunnen complexe processen gemakkelijk hergebruiken met maar kleine beetjes code. Zo kan het ontwikkelen van apps veel sneller gaan. Daarnaast zijn ontwikkelaars met API’s veel productiever, omdat ze niet steeds opnieuw hoeven uit te zoeken hoe ze een applicatie moeten bouwen. De standaard functionaliteiten kunnen ze API’s halen waardoor ze meer tijd hebben voor het maken van de unieke functionaliteiten.

https://www.mulesoft.com/resources/api/what-is-an-api
https://www.youtube.com/watch?v=s7wmiS2mSXY
https://www.salesforce.com/nl/blog/2019/10/wat-is-een-api.html


***

# Text Editor
**Opdracht:** <br>
Er is veel keuze tussen verschillende text editors. Waarom heb jij gekozen voor degene die je nu hebt gebruikt?
Daarnaast zijn er talloze tools en extensies beschikbaar die je helpen betere code te schrijven. Onderzoek de wereld van ontwikkelingstools. Beschrijf waarom jij ze nuttig vind om te gebruiken tijdens je eigen werk, of waarom niet.

Visual Studio Code
Zelf maak ik gebruik van Visual Studio Code. Om heel eerlijk te zijn in eerste instantie omdat dit werdt aangeraden op school. Maar na dat ik er wat dieper in ben gaan duiken ben ik erg tevreden met deze tekst editor.
Het grootste voordeel is dat het gratis te gebruiken is. Het is makkelijk te instaleren en te gebruiken. De editor heeft veel kant-en-klare functionaliteiten zoals auto-complete en Git-integratie.
VSC is gericht op JavaScript-ontwikkelaars. Daarnaast is het ook erg handig in gebruik in combinatie met node.js. Aangezien er binnen dit project veel gebruik zal worden gemaakt van JavaScript en node.js is dit dus een prima editor.
Het is geen zwaar programma waardoor het op heel veel besturingssystemen kan draaien.

https://kinsta.com/nl/blog/beste-teksteditors/
https://nl.macspots.com/what-is-visual-studio-code
https://websetnet.net/nl/visuele-studiocode-of-atoom-welke-code-editor-moet-je-gebruiken/

Tools en extenties
Na wat gespeeld te hebben met verschillende Color Themes ben ik verder gaan werken met het thema Monokai. De verschillende kleuren hebben een duidelijk verschil van elkaar wat ik prettig vind werken. Zo zie ik in 1 oogopslag wat welk woord betekent. Daarnaast heb ik mijn schermresolutie vaak erg laag, maar met dit felle thema kan ik dan nog steeds volgen wat ik aan het typen ben.

Daarnaast heb ik rondgekeken in de settings van VSCode. Maar echte aanpassingen heb ik niet gedaan. Ik ben tevreden met de defaultsettings. Ik heb nog geprobeerd te werken met AutoSave aan. Daarbij heb ik de delay seconden ook nog een paar keer aangepast, maar ik merk dat ik het veel fijner vind om zelf in de hand te hebben wanneer ik op opslaan druk.

Al vanaf het begin maak ik al wel gebruik van de extention Beautify. Wat deze extentie doet is dat het wanneer je (op een Windows systeem) “Shift + Alt + F” intikt je code automatisch netjes wordt gemaakt. Denk hierbij vooral aan inspringingen. Het handige aan deze extentie is dat dit niet alleen voor HTML, maar ook voor CSS en JavaScript werkt.

Daarnaast heb ik nu ook Color Highlight geinstalleerd. Dit maakt het voor mij makkelijker om te zien welke kleur ik gebruik in mijn CSS door de gehele kleurcode die kleur te geven.

En als laatste koos ik er voor om ook nog om :emojisense te installeren. Ik heb het nog niet echt nodig gehad maar het leek me leuk voor in de toekomst. Met deze extention kun je gemakkelijk emoji’s toevoegen aan je code. Je hoeft alleen twee keer een :: in te tikken en je krijg de hele lijst met emoji’s te zien. Als het goed is wordt dit ook ondersteund door Github!

https://marketplace.visualstudio.com/items?itemName=HookyQR.beautify
https://code.visualstudio.com/docs/getstarted/themes
https://code.visualstudio.com/docs/getstarted/settings
https://medium.com/geekculture/fun-extensions-for-vs-code-7784adec6dad https://marketplace.visualstudio.com/items?itemName=naumovs.color-highlight https://marketplace.visualstudio.com/items?itemName=bierner.emojisense



***


# Linters & Formatters
**Opdracht:**<br>
Er zijn talloze tools beschikbaar die je helpen bij het ‘opschonen’ van je code, zoals linters. beautifiers, en (type-)checkers. Grofweg worden ze onderverdeeld in twee categorieën: linters en formatters.
Onderzoek wat ze doen en welke jij gaat installeren.

Linters In het kort is een linters een tool om je te helpen je code te verbeteren. Dit kan voor verschillende code, maar de meeste worden gebruikt voor JavaScript.
Wanneer je JavaScript schrijft in VSCode zijn er verschillende manieren om te zorgen dat je code syntactically correct is en overeenstemt met de huidige best practices. Met een linter kun je je code controlleren op syntax errors, het zal je fouten markeren waardoor je deze snel kunt vinden en oplossen. Een veelgebruikte linter is ESlint. Deze kan je code zowel opmaken als analyseren om suggesties voor verbetering te doen. Het is ook configureerbaar. Dit betekent dat je kunt aanpassen hoe uw code wordt geëvalueerd.

https://www.testim.io/blog/what-is-a-linter-heres-a-definition-and-quick-start-guide/
https://www.digitalocean.com/community/tutorials/linting-and-formatting-with-eslint-in-vs-code
https://eslint.org/docs/user-guide/getting-started

Formatters
Een formatter zorgt ervoor dat je code er automatisch mooi uit komt te zien. Ik heb in mijn wiki pagina Text Editor heb ik al eerder benoemd dat ik de extention Beautify heb geïnstalleerd. Dit is een voorbeeld van een formatter. Wanneer ik “Shift + Alt + F” intik wordt mijn code automatisch netjes gemaakt. Denk hierbij vooral aan inspringingen.

Door een formatter te gebruiken zorg je ervoor dat je code overdraagbaar wordt. Anderen kunnen je code gemakkelijker begrijpen wanneer deze is gemaakt volgens bepaalde code regels. Maar niet alleen het begrijpen wordt er makkelijker van, zo kunnen andere ontwikkelaars ook verder met jouw code werken. Vooral handig wanneer je in een team samenwerkt aan 1 applicatie.

Ik gebruik Beautify dus al. Het jammere is dat je niet zelf echt de mogelijkheid heb om de stijl die je wilt gebruiken aan te passen. Echter ben ik er wel tevreden mee. Er is een reden waarom Beautify deze format aanhoud, dat betekend dat het werkt en dus duidelijk is.
Wel heb ik nog gekeken naar Prettier, maar ik houd het op Beautify.

https://medium.com/@ryconoclast/why-you-should-use-a-code-formatter-4f02dd40db14
https://marketplace.visualstudio.com/items?itemName=HookyQR.beautify
https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode


***

# Build Tools
**Opdracht:** <br>
Build tools zijn aanvullende tools die je in je project kunt gebruiken en worden meestal gebruikt voor het automatiseren van taken of het transformeren van code.
Onderzoek minstens 1 build tool om te implementeren.

Ik heb onderzoek gedaan naar Sass. Dit is een CSS- preprocessor die ‘standaard’ CSS meer functies en mogelijkheden geeft.
Deze wordt vooral behulpzaam wanneer een stylesheet lang en onoverzichtelijk wordt. Met Sass kan ik makkelijker correct CSS schrijven wat me een stuk zal verder helpen.

https://sass-lang.com/guide
https://www.youtube.com/watch?v=Rnxyf6Vyqiw