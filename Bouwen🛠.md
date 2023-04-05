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
### Succes message en error message

Verder heb ik een succes message en een error message toegevoegd. Ik heb dit met de volgende code gedaan;

```
 <% if (posted) { %>
  <div class="succes-container">
    <p id="post-succes">
      Het plaatsen van je stekje is gelukt! Ververs de pagina om je stekje te
      bekijken
    </p>
  </div>
  <% } %>
```
Met een if statement geef ik aan dat wanneer de gebruiker naar de url met ?posted=true erachter gaat de code  eronder uitgevoerd moet worden. In mijn server.js bestand defenieer ik wat "posted" is.

```
 if (data.success) {
      // als het posten succesvol was dan wordt de gebruiker naar wordt er posted achter de link geplakt
      response.redirect('/?posted=true#post-succes')
    }
```

Voor de error message heb ik een else aangemaakt met een variabele met newData. In newData vertel ik wat er allemaal in errors zit. Vervolgens vertel ik dat de pagina opnieuw geladen moet worden met de variabele newData erop.

```
else {

      const newdata = { errors: data.errors, values: newStekje }
      
      response.render('plantForm', newdata)
    }
```

## Card flip

Voor de card flip heb ik een aantal divs gemaakt. Ik ben begonnen met een plant-container maken met hierin een plantcard, front en een back. 


```html
<div class="plant-container">
    <div class="plant-card-flip">
      <div class="plant-card">
        <div class="front">
        </div>
        <div class="back">
        </div>
      </div>
    </div>

```

Vervolgens heb ik de plant container een background transparent gegeven, zodat deze niet te zien is wanneer de kaartjes omdraaien. Toen heb ik perspective toegevoegd om wat perspectief aan de draaiende kaartjes te geven.

De plant-card div heb ik een transition en een transform style gegeven. Daarnaast heb ik een rotateY gegeven aan de onderdelen die gaan draaien (front,back en plantcard). Ook heb ik een :hover op plantcard gebruikt zodat de animatie activeert wanneer de gebruiker hovert. Verder hebben de front, en back een backface-visibility: none. Dit heb ik gedaan zodat je de achterkant niet ziet wanneer het kaartje gedraaid is. Fun fact backface-visibility werkt niet zonder preserve 3d. Zonder preserve 3d blijf je de achterkant van de kaartjes zien. 

## Progressive enhancement

Progressive enhancement is een strategie in websdesign die zich focust op webinhoud(core functionality) eerst, zodat iedereen toegang heeft tot de basisinhoud en functionaliteit van een webpagina. Daarna wordt uitgebreid met css voor de presentatie laag, en javascript voor de laag met het gedrag van de website. Css en js voegen ook toe aan de user experience van de pagina.

Wanneer de gebruiker op verzenden klikt wordt diegene doorgestuurd naar de homepage met hierop een succes melding. Van zich zelf is dit een vrij harde overgang en springt de gebruiker direct naar het bericht. Het is natuurlijk veel mooier als de pagina rustig voor de gebruiker naar beneden scrolt. Voor deze progressive enhancement heb ik een smooth scroll naar het bericht gemaakt. Dat heb ik op de volgende manier gedaan;

Ik heb een id met post-succes gegeven aan de tekst van de succes message.

```
<div class="succes-container">
    <p id="post-succes">
      Het plaatsen van je stekje is gelukt! Ververs de pagina om je stekje te
      bekijken
    </p>
  </div>

```
Vervolgens heb ik met een beetje  javascript een variabele gemaakt waarin post-succes wordt opgehaald. Vervolgens heb ik nog een variabele gemaakt met hierin een standaard variabel, een property en een string. Window is een standaard variabel wat bestaat uit een window & typeof. Location is een property die samen met href de locatie van de gebruiker scant.

```js
const plantList = document.querySelector("#post-succes")

let checkurl = window.location.href;

```
Daarna heb ik een if statement toegevoegd die uitgevoerd wordt zodra de url ?posted=true bevat. Variabele plantList wordt aangeroepen en de pagina begint bovenaan met scrollen (top:0) naar het element met de id post-succes.

```js

if(checkurl.includes('?posted=true')){
    
     plantList.scrollIntoView({behavior: 'smooth', top: '0'})
    
    }
```
