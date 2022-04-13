Voor onze opdracht moesten we onze data naar een database sturen.

Voor mijn project heb ik gebruik gemaakt van een database om mijn gegevens op te slaan. Bij een database is er een request en een response. Bij een request wordt er data verzonden naar de database waar het wordt opgeslagen. De response is dat de database data stuurt naar je website.
<img width="689" alt="Screenshot 2022-04-13 at 22 38 03" src="https://user-images.githubusercontent.com/94401597/163266293-b6468c32-561e-406d-83ad-650f165205ac.png">

## MongoDB
Voor mijn opdracht heb ik gebruik gemaakt van MongDB. MongoDB is een opensource document-georiënteerde database. Bij MongDB wordt de data opgeslagen als binairy JSON (Je kan een voorbeeld zien bij de afbeelding hier onder). Verder is MongDB zeer geschikt voor big data.

Wij op school hebben gebruik gemaakt van deze database, omdat het flexibel is om te gebruiken maar ook omdat er een gratis versie beschikbaar is.

![mongodb-image-6](https://user-images.githubusercontent.com/94401597/163266687-df8897d9-1115-47b9-9c84-aeac292ae70f.png)

Ik heb MongDB gebruikt om data op te slaan van mijn applicatie. Via mijn untils/db.js heb ik gebruikers aangemaakt voor mij database.

```
      const doc = {
        naam: "Lori Harvey",
        imgSrc: "static/images/persoon4.png",
        Leeftijd: "30",
        locatie: "Rotterdam",
        Intresse: "Drinks",
    }

      // hier gaat een document in - fuctie insertOne (promises)
      await collection.insertOne(doc).then(event => {
        console.log('event', event)
      })
```


