**Opdracht:** <br>
Ga aan de slag met data modelling. Bedenk hoe je de gegevens gaat opslaan. Elk stukje data heeft een type nodig. Denk aan numbers, strings en booleans. Teken vervolgens de structuur van je database.

_**Wat doet een database?**_
Een database is een digitale plek waar gegevens (met andere woorden: data) gestructureerd/georganiseerd worden opgeslagen. De info/gegevens die staan in de database kan je ook weer snel op vragen. De database is een soort archieve kast, voor elk tabel is lade en voor elk dossier is je data. Een database zal je gegevens permanent opslaan. Het slaat de gegevens die je bijvoorbeeld in een formulier ontvangt op, in plaats van dat het op je lokale server komt te staan.

Bij mij feature gaat het erom dat een gebruiker kan filteren tussen al bestaande mede gebruikers. Hierdoor is het voor mijn project belangrijk dat alle gebruikers met hun gegevens staan in een database. Hierbij maak ik vooral gebruik van _Strings_.
Een naam is een stukje tekst, net als een leefijtd en budget. Deze data zal ik dus sowieso opslaan als een string.

Daarnaast heb ik een locatie. Deze kun je opslaan met decimalen voor de coördinaten. Maar ik heb deze nog niet toegevoegd aan mijn filter omdat het erg moeilijk is. Voor nu houd ik deze data ook nog even op een String, zodat ik het duidelijk kan weergeven op de pagina wanneer ik deze uit de database ophaal.

Ook heeft elke gebruiker/match een eigen afbeelding. Dit kan ook op andere maniern heb ik gehoord, maar ik heb voor nu voor de bekende weg gekozen. Ik heb een manier gevonden waarop een image wel werkt. Ik kan de path naar zo’n image opslaan als een string en deze vervolgens inladen in de src. Op deze manier staan de images nog lokaal maar sla ik de data wel op in een database waardoor ik voor elk gebruiker/match hun eigen afbeelding kan ophalen.

Dit alles komt er als volgt uit te zien als je gaat kijken naar de database structuur:
![datastructure](https://user-images.githubusercontent.com/94401597/158050942-62397282-5572-481c-ac56-ca03ee2ad182.jpg)

