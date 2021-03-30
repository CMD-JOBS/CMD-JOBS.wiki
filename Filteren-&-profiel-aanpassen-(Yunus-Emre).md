![banner](https://github.com/CMD-JOBS/CMD-JOBS/blob/main/images/banner_filterenProfielaanpassen.svg)

Jobstory

> Wanneer ik de app gebruik, wil ik makkelijk kunnen filteren naar vacatures, zodat ik precies kan vinden waarnaar ik opzoek ben.

> Wanneer ik mijn profiel heb aangemaak, wil ik deze later kunnen aanpassen wanneer dit moet, zodat mijn profiel altijd up-to-date is.

## Filteren

De resultaten, oftewel de vacatures in de applicatie worden op basis van de interesses van de gebruiker weergegeven, die bij het aanmaken van zijn of haar profiel is opgegeven. Deze interesses kunnen gemakkelijk aangepast worden op de profielpagina samen met de biografie. Dit doet de gebruiker door op het pennetje naast zijn of haar profielfoto te klikken.

![Profiel pagina](https://github.com/CMD-JOBS/CMD-JOBS/blob/main/images/Profiel-pagina.png)

Zoals aangegeven kun je je profielgegevens aanpassen door op het pennetje te klikken naast de profielfoto. Door op het pennetje te klikken wordt het formulier op de pagina actief gemaakt. Met Sass is de pagina zo gestijfd dat de pagina niet op een formulier lijkt, maar zodra er op het pennetje wordt geklikt wordt er een nieuwe class toegevoegd aan het formulier, waardoor het formulier actief wordt gesteld. De gebruiker kan dan zijn of haar gegevens aanpassen door nieuwe keuzes te maken uit de select-boxen. Wanneer de gebruiker zijn of haar nieuwe gegevens heeft opgegeven, kan de gebruiker klikken op `gegevens aanpassen`.

```js
var bewerkKnop = document.getElementById("bewerk-knop");

function textareaBewerken() {
    var textarea = document.querySelector("textarea");
    textarea.classList.toggle("bewerk-textarea");

    var selectBox, i;
    selectBox = document.querySelectorAll("select");
    for (i = 0; i < selectBox.length; i++) {
        selectBox[i].classList.toggle("bewerk-select");
    }
  
    var bewerktVerzendKnop = document.getElementById("bewerkt-verzend-knop");
    bewerktVerzendKnop.classList.toggle("laat-bewerkt-verzend-knop-zien");
}
bewerkKnop.addEventListener("click", textareaBewerken); 
```

![Profiel pagina aanpassen](https://github.com/CMD-JOBS/CMD-JOBS/blob/main/images/Profiel-pagina-aanpassen.png)

```scss

.bewerk-textarea {
  border: 1px solid $tekstkleur;
  outline: unset;
  pointer-events: unset;
  padding: 0.25em;
  border-radius: 0.25em;
}

.bewerk-select {
  border: 1px solid $tekstkleur;
  outline: unset;
  pointer-events: unset;
  border-radius: 0.25em;
  -webkit-appearance: auto;
  appearance: auto;
}

#bewerkt-verzend-knop {
  display: none;
  margin-top: 1.5em;
}
```

Wanneer de gebruiker op `gegevens aanpassen` heeft geklikt, refresht de pagina zich en wordt de aangepaste gegevens in het profiel weergegeven. De aangepaste gegevens worden direct doorgevoerd in de database. Wanneer de gebruiker navigeert naar de resultaten pagina, zal de gebruiker gelijk zien dat de resultaten zijn aangepast, op basis van het profiel. Hoe de resultaten/vacatures eruit zien, kan in dit artikel bekeken en gelezen worden: [Resultaten & Opslaan](https://github.com/CMD-JOBS/CMD-JOBS/wiki/Resultaten-&-Opslaan-(Ashley-&-Robbin))

_Zelfs wanneer de gebruiker uitlogt en weer inlogt worden de aangepaste gegevens behouden_

![Profiel pagina aangepast](https://github.com/CMD-JOBS/CMD-JOBS/blob/main/images/Profiel-pagina-aangepast.png)


> Bijhorende topics: [Sass](https://github.com/CMD-JOBS/CMD-JOBS/wiki/Sass)