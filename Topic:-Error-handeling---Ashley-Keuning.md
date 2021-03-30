# <img src="https://github.com/CMD-JOBS/CMD-JOBS/blob/main/images/banner_errorHandeling.svg" width="100%" alt="banner">

### Wat is een error handeling:

Het schrijven van programma's die werken als alles verloopt zoals verwacht als bouwer, is een goed begin. Om ervoor te zorgen dat uw programma's zich correct gedragen in onverwachte omstandigheden, wordt het echt een uitdaging.

er zijn aantal situaties waar je als programma mee te maken kan krijgen, 2 dingen: programmeer fouten en fouten waar je als gebruiker mee te maken krijgt.
Als iemand vergeet een vereist argument aan een functie door te geven (zoals hieronder is laten zien), is dat een voorbeeld van het eerste soort probleem. Aan de andere kant, als een programma de gebruiker vraagt om een naam in te voeren en het krijgt een lege string terug, dan kan de programmeur dat niet voorkomen.

Over het algemeen behandelt men programmeerfouten door ze op te sporen en op te lossen or door feedback te geven aan de gebruiker om het opnieuw beter te kunnen doen, en echte fouten door de code erop te laten controleren en een passende actie uit te voeren om ze te verhelpen (bijvoorbeeld door opnieuw om de naam te vragen).

<img src="https://github.com/CMD-JOBS/CMD-JOBS/blob/main/docs/ashley%20wiki%20docs/vereistingen.png" width="300" height="500">

**hier zie je de vereisten in de placeholder.**

### Waarom is een error handeling nodig?

Error handling is nodig om de gebruiker te sturen op het gebruik van de app, zoals bij het inloggen of het begruik van de app.
dit is de feedback die de gebruiker moet toepassen om de juiste content of data te hebben en of in te voeren.

### Error handling in CMD jobs 

<img src="https://github.com/CMD-JOBS/CMD-JOBS/blob/main/docs/ashley%20wiki%20docs/email%20bestaat%20nog%20niet.png" width="300" height="500"> <br>
deze error krijg je wanneer je probeert in te loggen maar nog geen account hebt aangemaakt.

<img src="https://github.com/CMD-JOBS/CMD-JOBS/blob/main/docs/ashley%20wiki%20docs/wachtwoord%20fout.png" width="300" height="500"> <br>
deze error krijg je wanneer je probeert in te loggen maar je wachtwoord fout is.


### error handling in code 

<img src="https://github.com/CMD-JOBS/CMD-JOBS/blob/main/docs/ashley%20wiki%20docs/registreren%20wachtwoorden%20niet%20overeen.png" width="300" height="500">


```js
if(password !== password2) {
  errors.push({ message:'Wachtwoorden komen niet overeen'});
}
```
_**Wanneer je bevestigde wachtwoord niet overeen komt met de wachtwoord die je hebt in gevuld geeft het een error, zoals hier boven te zien is **_

<img src="https://github.com/CMD-JOBS/CMD-JOBS/blob/main/docs/ashley%20wiki%20docs/registreren%20wachtwoorden%20niet%20overeen%20en%20kort.png" width="300" height="500">

```js
 if(password.length < 6) {
    errors.push({message: 'Wachtwoord te kort'})
  }
```

_**Wanneer je bevestigde wachtwoord niet overeen komt met de wachtwoord die je hebt in gevuld en het is te kort geeft het twee errors**_

<img src="https://github.com/CMD-JOBS/CMD-JOBS/blob/main/docs/ashley%20wiki%20docs/error%20geen%20vacatures%20main.png" width="300" height="500">


```js
 if (vacatures.length === 0) {
          //  Als er geen vacatures zijn wordt er een error aangemaakt
          let errors = [];
          errors.push({message:"Helaas er zijn geen vacatures voor jou"});
          res.render('resultaten', { title: 'Een lijst met resultaten', errors});
        }  
```

_**elke gebruiker heeft een sessie, wanneer de gebruiker zijn voorkeuren aangeeft bij het registreren worden deze gefiltered op de resulaten pagina. wanneer er geen vacatures beschikbaar zijn op basis van zijn voorkeuren geeft het een error**_

<img src="https://github.com/CMD-JOBS/CMD-JOBS/blob/main/docs/ashley%20wiki%20docs/error%20geen%20vacatures.png" width="300" height="500">

```js 
  if (opgeslagenVacatures.length === 0) {
        //Als er geen opgeslagen vacatures zijn wordt er een error aangemaakt
        let errors = [];
        errors.push({message:"Helaas je hebt nog geen vacatures opgeslagen"});
        res.render('opgeslagenvacatures', { title: 'Een lijst met resultaten', errors});
      } 
```

_**elke gebruiker heeft een sessie, wanneer de gebruiker een vacature heeft opgeslagen wordt deze opgeslagen op de opgeslagen vacatures pagina, maar wanneer de gebruiker niks heeft opgeslagen geeft het ook een error**_


***


Bronnen:
4. Error Handling — A Modern Introduction to Programming with JavaScript and jQuery. (z.d.). www.openbookproject.net. Geraadpleegd op 27 maart 2021, van https://www.openbookproject.net/books/mi2pwjs/ch04.html 

