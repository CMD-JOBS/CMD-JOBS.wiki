# <img src="https://github.com/CMD-JOBS/CMD-JOBS/blob/main/images/banner_resultatenOpslaan.svg" width="100%" alt="banner">

Deze features zijn door Robbin en Ashley samen gedaan omdat deze functionaliteiten nauw met elkaar zijn verweven.

De Job Story die deze features oplossen zijn:

> 4. Wanneer ik de app gebruik, wil ik duidelijk zien wat de vacatures precies inhoudt, zodat ik weet of het echt iets voor mij is.

> 6. Wanneer ik een vacatures heb gevonden, wil ik makkelijk in contact kunnen komen met de opdrachtgever, zodat ik mijn interesse en motivatie kan toelichten.

> 8. Wanneer ik een toepasselijke vacature heb gevonden, wil ik deze opslaan, zodat ik deze later makkelijk kan terugvinden.


## Resultaten
Op basis van het profiel worden er met behulp van deze feature verschillende resultaten getoond die passen bij de gebruiker.

```js
await vacaturesCollection.find({})
    //  Filteren op profiel van ingelogde gebruiker
    .where('opleidingsNiveau').equals(req.session.user.opleidingsNiveau)
    .where('functie').equals(req.session.user.functie)
    .where('dienstVerband').equals(req.session.user.dienstverband)
    .where('bedrijfsGrootte').equals(req.session.user.bedrijfsGrootte)
```
Flow: 
![resultatenpagina](https://github.com/CMD-JOBS/CMD-JOBS/blob/main/images/resultatenpagina.png)
Zoals je ziet kan de gebruiker door de verschillende vacatures heen scrollen. Wanneer de gebruiker een vacature heeft gevonden die past bij zijn/haar vereisten kan er op de contact button geklikt worden. Via deze button wordt je doorverwezen naar de website van het bedrijf.


***


## Opslaan
Naast het tonen van vacatures kunnen ze ook worden opgeslagen. Deze vacatures worden in de database toegevoegd aan de desbetreffende user die deze actie heeft genomen. De vacature wordt opgeslagen in een array zodat deze opnieuw kan worden binnengehaald bij het inloggen.

```js
// Vacatures opslaan
app.post('/resultaten', async (req, res) => {
  const huidigeUserData = req.session.user;
  const huidigeUserID = huidigeUserData._id;
  
  // Zoekt in mongo naar de ingelogde gebruiker
  await userModel.findOneAndUpdate({_id: huidigeUserID}, {
    // Voegt aangeklikte vacature toe aan de opgeslagen array van de user
    $addToSet: { opgeslagen: req.body.vacatureID }
    }, (error, data) => {
        if (error) {
          console.log(error);
        };
      }
  );

  //Vult session met de nieuwe user data
  await userModel.findOne({ _id: huidigeUserID })
      .then(user => {
        req.session.user = user;
      })
      .catch(err => console.log(err));

  res.redirect('/resultaten');
});
```

![opslaan van vacatures](https://github.com/CMD-JOBS/CMD-JOBS/blob/main/images/vacatures-opslaan.png)

Array in de user collectie (Mongo):

![database](https://github.com/CMD-JOBS/CMD-JOBS/blob/main/images/databaseuserarray.JPG)


## Error Handling
Wanneer de applicatie geen geschikte vacature kan vinden, dus beter gezegd: de aangegeven opties in je profiel komen niet overeen met een beschikbare vacature. Indien dit het geval is krijg je een error dat er helaas genoeg geen vacatures beschikbaar zijn, de gebruiker kan dan zijn/haar profiel aanpassen om resultaten te krijgen, of natuurlijk te wachten totdat er nieuwe vacatures in de applicatie worden toegevoegd.

Ook krijgt de gebruiker een error, als hij/zij naar de opgeslagen pagina gaat, wanneer er geen opgeslagen vacatures zijn. De applicatie geeft dan aan, dat er helaas genoeg (nog) geen vacatures zijn die zijn opgeslagen. De gebruiker kan deze error verhelpen door een vacature op te slaan door op het hartje te klikken bij een vacature (rechtsboven in de card).

![Resultaten errors](https://github.com/CMD-JOBS/CMD-JOBS/blob/main/images/Resultaten-errors.png)

Zie topic voor meer info: [Error Handeling](https://github.com/CMD-JOBS/CMD-JOBS/wiki/Topic:-Error-handeling---Ashley-Keuning)

> Bijhorende topics: [Sass](https://github.com/CMD-JOBS/CMD-JOBS/wiki/sass), [helmet](https://github.com/CMD-JOBS/CMD-JOBS/wiki/Helmet), [error handeling](https://github.com/CMD-JOBS/CMD-JOBS/wiki/Topic:-Error-handeling---Ashley-Keuning)
