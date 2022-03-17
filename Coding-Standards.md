Goede software ontwikkelingsorganisaties willen dat hun programmeurs zich houden aan een goed gedefinieerde en standaard coderingsstijl, dit noem je de coding standards.

Bijna elk bedrijf heeft zijn eigen richtlijnen, dit is afhankelijk van wat het bedrijf zelf. Het is belangrijk dat de programmeur zich houd aan deze richtlijnen. Zonder deze standarden zal het werk overnemen of bekijken heel moeilijk worden

In de css zie je ook comments staan, de grote vlakken zijn hoofstukken zodat je overzichtelijk kan zien wat bij wat hoort

/* ********************************************************************************************* */
/* ********************************************************************************************* */
/* Algemeen */
/* ********************************************************************************************* */
/* ********************************************************************************************* */

Daaronder zijn soms sub kopjes te vinden. Dit doe ik vooral bij de matches.hbs om aan te geven welke CSS hoort bij een bepaalde section.
/* Section 1 ******************************************************* */

Als laatste wil ik benoemen dat in de .js bestanden alle constanten een heldere naam hebben zodat ik weet wat ik er mee aanroep.
Wanneer er methodes, functions, constanten of andere voor mij in eerste instantie onbekende dingen worden gebruikt zal dit worden toegelicht met een comment. Het liefst in 1 zin zodat dit direct duidelijk is en er niet een geheel boekwerk hoeft worden geschreven.

// Wanneer JavaScript ondersteund is required in html weghalen zodat custom melding kan worden gemaakt.
const verwijderenRequired = () => {
    document.getElementById("Sports").removeAttribute("required");
}
