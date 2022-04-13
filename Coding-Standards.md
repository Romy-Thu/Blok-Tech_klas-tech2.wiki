## Coding standards
Goede software ontwikkelingsorganisaties willen dat hun programmeurs zich houden aan een goed gedefinieerde en standaard coderingsstijl, dit noem je de coding standards.

## Voordelen
Bijna elk bedrijf heeft zijn eigen richtlijnen, dit is afhankelijk van wat het bedrijf zelf. Het is belangrijk dat de programmeur zich houd aan deze richtlijnen. Zonder deze standarden zal het werk overnemen of bekijken heel moeilijk worden

## Mijn coding standards
### html comments
Zelf zie je in de code van deze repository vaak veel comments terug.
In de HTML zal ik benoemen wanneer ik gebruik maak van een sectie en aangeven de hoeveelste dit is. Dit is makkelijk overzicht houden als je bezig bent met het stijlen in de CSS.

### css comments

In de css zie je ook comments staan, de grote vlakken zijn hoofstukken zodat je overzichtelijk kan zien wat bij wat hoort
```
/********************************************************************************/
/********************************************************************************/
/*********************************** Algemeen ***********************************/
/********************************************************************************/
/********************************************************************************/
```
      

Daaronder zijn soms sub kopjes te vinden. Dit doe ik vooral bij de matches.hbs om aan te geven welke CSS hoort bij een bepaalde section.

```
/******************************* Section 1 ********************************/
```

Als laatste wil ik benoemen dat in de .js bestanden alle constanten een heldere naam hebben zodat ik weet wat ik er mee aanroep.
Wanneer er methodes, functions, constanten of andere voor mij in eerste instantie onbekende dingen worden gebruikt zal dit worden toegelicht met een comment. Het liefst in 1 zin zodat dit direct duidelijk is en er niet een geheel boekwerk hoeft worden geschreven.

// Wanneer JavaScript ondersteund is required in html weghalen zodat custom melding kan worden gemaakt.
const verwijderenRequired = () => {
    document.getElementById("Sports").removeAttribute("required");
}

## Bronnen
https://www.geeksforgeeks.org/coding-standards-and-guidelines/
https://medium.com/@psengayire/the-importance-of-coding-standards-and-conventions-in-the-software-development-team-how-they-can-5d252556a05
https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties
https://marketplace.visualstudio.com/items?itemName=HookyQR.beautify