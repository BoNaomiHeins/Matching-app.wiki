# JavaScript Function Scope
Scope in JavaScript verwijst naar de huidige content van code (locatie van de declaratie), die de toegankelijkheid van variabelen voor JavaScript bepaalt. Er zijn in javascript twee soorten scope:
* Local scope
* Global scope

## Local JavaScript Variables
Elke functie in javascript creëert een nieuwe scope. Scope bepaalt de toegankelijkheid van deze variabelen. Variabelen die binnen een functie zijn gedefinieerd, zijn niet toegankelijk van buiten de functie en zijn lokaal. De lokale variabelen zijn alleen toegankelijk vanuit de functie. 

```js
function myFunction() {
  var carName = "Volvo";
}
function yourFunction() {
  var carName = "audi";
}
```
In de code hierboven zal ik Local scope proberen te verduidelijken. In de functie ```myFunction```, is de autonaam een Volvo. Maar de zelfde variabel heeft in ```yourFunction``` een andere waarde namelijk Audi. Dit is mogelijk omdat de variabelen alleen binnen hun functies worden herkend. Het variabel ```carName``` kan in verschillende functies worden gebruikt. Maar deze variabelen zijn niet hetzelfde en hoeven dan ook niet de zelfde waarde te hebben. Lokale variabelen worden namelijk gemaakt wanneer een functie start en worden verwijderd wanneer de functie is voltooid. 

## Global JavaScript Variables
Een variabele die buiten een functie wordt gedeclareerd, behoord tot global scope. Het hele scripts en alle functies daarin hebben er toegang toe deze variabelen. Met globale variabelen kun je venstervariabelen overschrijven. In een webbrowser worden globale variabelen verwijderd wanneer u het browservenster (of tabblad) sluit.

```js
var carName = "Volvo";

function myFunction() {
   var secondCarName = " Audi";
   console.log(carName + secondCarName) // Volvo Audi
}
```
In de code hierboven heb ik een globale variabel ```carName``` aangemaakt, deze kan ik overal in de javascript gebruiken, dus ook in ```myFunction```.

### Automatically Global

Als je een waarde geeft aan een variabele die niet is gedeclareerd, wordt deze automatisch een global variable. Maar in de **strikte modus** zijn niet-gedeclareerde variabelen niet automatisch globaal.

## Duidelijk voorbeeld
Elk land in onze wereld heeft grenzen. Alles binnen deze grenzen behoort tot de reikwijdte van het land. In elk land zijn er veel steden, en elk van hen heeft zijn eigen reikwijdte. De landen en steden zijn net als JavaScript functies ze hebben hun local scope.
```js
var locales = {
  europe: function() {          // local scope
    var myFriend = "Monique";

    var france = function() {   // local scope
      var paris = function() {  // local scope
        console.log(myFriend);
      };

      paris();
    };

    france();
  }
};

locales.europe();
```
Ik ben opzoek naar mijn vriendin Esmee en wil dit oplossing met de hier bovenstaande code. Ik weet dat ze in Parijs woont, dus ik begin van daaruit te zoeken. Als ik haar niet in Parijs kan vinden, ga ik een niveau hoger en breid ik mijn zoektocht uit in heel Frankrijk. Maar nogmaals, ze is er niet. Vervolgens breid ik mijn zoeken weer uit door een ander niveau omhoog te gaan. Ten slotte vond ik haar in Italië, wat in ons geval de lokale reikwijdte van Europa is.

Dit type opzoeken wordt **lexicale (statische) scope** genoemd. **De scope van een variable wordt bepaald door zijn locatie** binnen de broncode en **Het maakt niet uit waar vandaan een functie wordt aangeroepen**, of zelfs hoe deze wordt aangeroepen, de lexicale scope is alleen belangrijk ​​van waar de functie is gedeclareerd.

## Bronnen:
Anoniem. (sd). JavaScript Scope. Opgehaald van w3schools.com: https://www.w3schools.com/js/js_scope.asp

Gerchev, I. (2014, 12 1). Ontrafeling van JavaScript-variabele reikwijdte en hijsen. Opgehaald van sitepoint: https://www.sitepoint.com/demystifying-javascript-variable-scope-hoisting/

Rascia, T. (2018, 2 20). Understanding Variables, Scope, and Hoisting in JavaScript. Opgehaald van community: https://www.digitalocean.com/community/tutorials/understanding-variables-scope-hoisting-in-javascript#:~:text=Scope%20in%20JavaScript%20refers%20to,declared%20inside%20of%20a%20block





