# Bouwen

Tijdens het bouwen liep ik vast met het opzetten van de ontwikkelomgeving. Nadat ik de juiste bestanden had aangemaakt probeerde ik npm install uit te voeren en kreeg ik een foutmelding. De foutmelding gaf aan dat er bestanden niet gevonden konden worden. Ik heb aan Krijn gevraagd wat er niet goed ging. En toen kwam ik erachter dat ik was vergeten om npm init uit te voeren om een json package aan te maken. Nadat ik init had uitgevoerd en Krijn nog iets heeft aangepast in de module kon ik aan de slag met de core neerzetten.

## Core functionality

Dit is hoe de eerste pagina met ongestijlde html eruit zag.
![core functionality ss](https://user-images.githubusercontent.com/112861166/227181551-219f7a60-3314-4a46-baa0-46121d9f93d9.png)

Hieronder is een afbeelding te zien met het ongestijlde formulier voor de stekjes.

![core functionality form ss](https://user-images.githubusercontent.com/112861166/227186257-4c435e49-532a-444b-a015-ffc4e6f049a2.png)

### GET

Daarna was mijn volgende stap om een formulier te maken op een andere pagina. Ik wist alleen niet goed hoe ik met node naar een andere pagina moest verwijzen. Ik heb aan Ralph gevraagd hoe hij dit had gedaan, en hij heeft me laten zien dat ik was vergeten een nieuwe route aan te maken.

In de code hieronder verwijs ik in mijn navigatie naar "stekjesform", maar daarvoor heb ik eerst een route aangemaakt.

``` <li> <a href="/stekjesform" class="homepage-button-right">Ruilen</a></li> ```

app is mijn variabel waar express in zit. App haalt /stekjesform op, en ik definieer /stekjesform met de inhoud van plantForm. Hierdoor wordt het formulier geladen op de stekjesform pagina. Hieronder is de code die ik hiervoor heb gebruikt.

``` app.get('/stekjesform', (request, response) => { response.render('plantForm')}) ```

### POST

Wat ik daarna heb proberen te doen is een functie maken om mee te posten. Dit zorgt ervoor dat de gebruiker stekjes kan posten op de detailpagina van de stekjesbieb. Ik heb een post functie gemaakt met hierin een variabel voor de url. Daarna heb ik in deze funtie nog een functie gemaakt die alle informatie uit de body ophaalt, zodat de gebruiker dezelfde pagina weer te zien krijgt nadat er iets is gepost. Vervolgens heb ik een if statement toegevoegd waarin staat waar de gebruiker heen wordt gestuurd bij een succesvolle actie. Hier staat ook een error bericht is voor wanneer de gebruiker iets niet goed heeft ingevuld. 

```js
app.post('/stekjesform', (request, response) => {
  const stekjesUrl = 'https://api.buurtcampus-oost.fdnd.nl/api/v1'

  const url = `${stekjesUrl}/stekjes`

  postJson(url, request.body).then((data) => {
    let newPlant = { ... request.body }

    if (data.success) {
      response.redirect('/?stekjesPosted=true') 
    } else {
      const errormessage = `${data.message}: Mogelijk komt dit door de slug die al bestaat.`
      const newdata = { error: errormessage, values: newPlant }
      
      response.render('plantForm', newdata)
      console.log(errormessage)
    }
  })
})
```

Het ging niet goed met het posten van de stekjes. De pagina stuurde niks door omdat er "geen data" was om door te sturen. Dit kwam omdat express niet wist hoe het om moest gaan met json. Dit heb ik opgelost met de volgende regels code;

``` 
app.use(express.json());
app.use(express.urlencoded({ extended: true}))
```
