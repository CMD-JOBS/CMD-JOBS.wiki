# <img src="https://github.com/CMD-JOBS/CMD-JOBS/blob/main/images/banner_Sass.svg" width="100%" alt="banner">

Naar aanleiding van het team project heb ik onderzoek gedaan naar Syntactically awesome style sheets oftewel Sass. Sass is CSS, maar dan veel uitgebreider met veel meer functies die het leven gemakkelijker maken. Alleen een klein dingetje is, de browser kan geen Sass code lezen, alleen maar CSS. Dus je zou de Sass code eerst moeten omzetten naar CSS, hiervoor gebruiken we de module "node-sass". Node-sass is een module die kijkt naar je sass bestand en je css bestand, als er iets nieuws staat in het sass bestand dan zet hij deze sass om naar css.

## Mogelijkheden met Sass

Zoals ik al zei is Sass veel uitgebreider dan Css, hier op een rij wat je kan doen met Sass, wat niet mogelijk is met CSS:

### Variables maken
Door een dollar teken "$" te gebruiken kun je bijvoorbeeld een variabele aanmaken voor de tekstkleur. Deze variabele kan je dan steeds toepassen. Stel je zou in de toekomst de tekstkleur willen aanpassen, dan hoef je alleen maar de de kleur in de variabele aan te passen.

![Sass Variabelen](https://github.com/CMD-JOBS/CMD-JOBS/blob/main/images/sass-variabelen.png)

### Code nesten 
Je kunt je code nesten, dit zorgt ervoor dat je niet de heletijd dezelfde code opnieuw hoeft te schrijven, en daarnaast vind ik het ook nog eens overzichtelijker. Je nest als het waren de verschillende (html)elementen in elkaar, in plaats van uit en door elkaar. Hieronder het verschil tussen CSS en Sass:

#### CSS

```css
main.registreren {
  background-color: $hoofdkleur;
  width: 414px;
  height: 736px;
  @extend .flex-center;
  flex-direction: column;
  justify-content: center;
}

main.registreren form {
    flex-direction: column;
    justify-content: center;
    @extend .flex-center;
}

main.registreren form div {
      display: flex;
      flex-direction: column;
}
```

#### Sass

```scss
main.registreren {
  background-color: $hoofdkleur;
  width: 414px;
  height: 736px;
  @extend .flex-center;
  flex-direction: column;
  justify-content: center;

  form {
    flex-direction: column;
    justify-content: center;
    @extend .flex-center;

    div {
      display: flex;
      flex-direction: column;
    }
  }
}
```

### Verschillende styling combineren
Je kunt met Sass verschillende styling documenten aanmaken en deze aan elkaar koppelen door @import te gebruiken. Dit is erg handig als je bijvoorbeeld 1 heel lang document hebt met styling. Je kunt dan voor elk onderdeel van je website, bijvoorbeeld de header, de main content, footer etc. een aparte .scss document aanmaken en deze koppelen aan elkaar. Je kunt ook een aparte document aanmaken voor al je variabelen. Zoals je hieronder kunt zien zijn we erg geordend en overzichtelijk te werk gegaan, door alle componenten die bij elkaar horen in mapjes te doen.

![Sass Mappenstructuur](https://github.com/CMD-JOBS/CMD-JOBS/blob/main/images/sass-mappenstructuur.png)

### @mixins ()

Elke browser interpreteert CSS op zijn eigen manier. Daarom maken browsers gebruik van zogenaamde vendor prefixes. Het gebruiken van deze vendor prefixes maakt CSS-code vaak langdradig en complex. Sass is goed in het vereenvoudigen van langdradige code, in plaats van voor ieder element dat gebruik maakt van bijvoorbeeld border-radius, alle vendor prefixes opnieuw uit te hoeven typen, kun je met Sass een Mixin maken waarin je deze vendor prefixes (-webkit-border-radius, -moz-border-radius, -ms-border-radius, border-radius) om zet. Daarna hoef je alleen de @mixin te includen in het element, dat gaat op deze manier @include _mixinnaam_();

![Sass Mixins](https://github.com/CMD-JOBS/CMD-JOBS/blob/main/images/sass-mixins.png)


### @extend
Met @extend kun je lange regels overnemen van elementen en deze toepassen bij een ander element. Je definieert een class. Een soort shortcut van (lange) regels code. Denk bijvoorbeeld aan het centreren van content met display flex. Hierbij komen meerdere regels code bij kijken, als `jusitify-content`, `align-items` etc. Je kan hiervan een @extend maken, deze @extend kan je toepassen op elke plek in je code door @extend _".class"_ te gebruiken in je code.

@extend kunnen ook een variabele tot zich nemen, je kunt de code in de @extend dan overrulen.

Definieren 
```scss
.inputvelden {
    padding: 1em;
    display: block;
    border: none;
    border-radius: 1em;
    color: $tekstkleur;
    background-color: $achtergrondkleur-input;
    outline-color: $uitlijnkleur-input;
    margin: 0.5em 0;
}

.flex-center{
    display: flex;
    align-items: center;
}
```

Toepassen
```scss
  textarea,
  select {
    @extend .inputvelden;
    outline: initial;
    width: initial;
    pointer-events: unset;
    -webkit-appearance: auto;
    appearance: auto;
  }

main.registreren {
  background-color: $hoofdkleur;
  width: 414px;
  height: 736px;
  @extend .flex-center;
  flex-direction: column;
  justify-content: center;

  form {
    flex-direction: column;
    justify-content: center;
    @extend .flex-center;

    div {
      display: flex;
      flex-direction: column;
    }
  }
}
```

![Sass Extends](https://github.com/CMD-JOBS/CMD-JOBS/blob/main/images/sass-extends.png)

### Bronnen

* [Kleine curcus Sass](https://www.youtube.com/watch?v=Zz6eOVaaelI&t=785s&ab_channel=DevEd)
* [Compilen Sass](https://www.youtube.com/watch?v=gI0_bAD4FEk&ab_channel=Walker%27sWeb)
* [Sass mappen structuur](https://itnext.io/structuring-your-sass-projects-c8d41fa55ed4)
* [Sass mappen structuur](https://www.webdesignerdepot.com/2020/12/2-smartest-ways-to-structure-sass/)
* [Sass mappen structuur](https://vanseodesign.com/css/sass-directory-structures/)
* [Sass componenten uitleg](https://www.byyoursite.nl/belang-sass-webdesign/#:~:text=Sass%20(Syntactically%20Awesome%20StyleSheets)%20is,compileren%20(samenvoegen)%20naar%20CSS.&text=Het%20helpt%20ook%20om%20dingen,je%20stylesheets%20sneller%20kan%20maken.)