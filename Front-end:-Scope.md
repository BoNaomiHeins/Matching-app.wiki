# JavaScript Function Scope
Het bereik van een variabele wordt bepaald door de locatie van de variabele declaratie en definieert het deel van het programma waar een bepaalde variabele toegankelijk is. Scoping regels variëren van taal tot taal. Er zijn in js twee types scopes (bereik):
* Local scope
* Global scope

Elke functie in js creëert een nieuwe scope. Scope bepaalt de toegankelijkheid (zichtbaarheid) van deze variabelen. Variabelen die binnen een functie zijn gedefinieerd, zijn niet toegankelijk (zichtbaar) van buiten de functie.

## Local JavaScript Variables
Variabelen die binnen een JavaScript-functie zijn gedeclareerd, worden LOKAAL voor de functie. Lokale variabelen hebben een functiebereik: ze zijn alleen toegankelijk vanuit de functie. 

Omdat lokale variabelen alleen binnen hun functies worden herkend, kunnen variabelen met dezelfde naam in verschillende functies worden gebruikt. Lokale variabelen worden gemaakt wanneer een functie start en worden verwijderd wanneer de functie is voltooid.

```
function myFunction() {
  var carName = "Volvo";
```

## Global JavaScript Variables
Een variabele die buiten een functie wordt gedeclareerd, wordt GLOBAL. Een globale variabele heeft een globaal bereik: alle scripts en functies op een webpagina hebben er toegang toe. Met JavaScript is het globale bereik de volledige JavaScript-omgeving. met globale variabelen (of functies) kunnen venstervariabelen (of functies) overschrijven. In een webbrowser worden globale variabelen verwijderd wanneer u het browservenster (of tabblad) sluit.
```
var carName = "Volvo";

function myFunction() {

}
```

### Automatically Global
> Scope bepaalt de toegankelijkheid van variabelen, objecten en functies uit verschillende delen van de code.

Als u een waarde toewijst aan een variabele die niet is gedeclareerd, wordt deze automatisch een GLOBAL- variabele.

In de **strikte modus** zijn niet-gedeclareerde variabelen niet automatisch globaal.

## Duidelijk voorbeeld
Laten we om dingen duidelijk te maken een eenvoudige metafoor gebruiken. Elk land in onze wereld heeft grenzen. Alles binnen deze grenzen behoort tot de reikwijdte van het land. In elk land zijn er veel steden, en elk van hen heeft zijn eigen reikwijdte. De landen en steden zijn net als JavaScript-functies - ze hebben hun lokale bereik.
```
var locales = {
  europe: function() {          // The Europe continent's local scope
    var myFriend = "Monique";

    var france = function() {   // The France country's local scope
      var paris = function() {  // The Paris city's local scope
        console.log(myFriend);
      };

      paris();
    };

    france();
  }
};

locales.europe();
```
Laten we zeggen dat ik een vriend van mij wil vinden wiens naam Monique is. Ik weet dat ze in Parijs woont, dus ik begin van daaruit te zoeken. Als ik haar niet in Parijs kan vinden, ga ik een niveau hoger en breid ik mijn zoektocht uit in heel Frankrijk. Maar nogmaals, ze is er niet. Vervolgens breid ik mijn zoeken weer uit door een ander niveau omhoog te gaan. Ten slotte vond ik haar in Italië, wat in ons geval de lokale reikwijdte van Europa is.

Dit type opzoeken wordt **lexicale (statische) scope** genoemd. De statische structuur van een programma bepaalt de variabele reikwijdte. **Het bereik van een variabele wordt bepaald door zijn locatie** binnen de broncode en geneste functies hebben toegang tot variabelen die in hun buitenste bereik zijn gedeclareerd. **Het maakt niet uit waarvandaan een functie wordt aangeroepen**, of zelfs hoe deze wordt aangeroepen, de lexicale reikwijdte hangt alleen af ​​van waar de functie is gedeclareerd.

## Bronnen:
Anoniem. (sd). JavaScript Scope. Opgehaald van w3schools.com: https://www.w3schools.com/js/js_scope.asp

Gerchev, I. (2014, 12 1). Ontrafeling van JavaScript-variabele reikwijdte en hijsen. Opgehaald van sitepoint: https://www.sitepoint.com/demystifying-javascript-variable-scope-hoisting/

Rascia, T. (2018, 2 20). Understanding Variables, Scope, and Hoisting in JavaScript. Opgehaald van community: https://www.digitalocean.com/community/tutorials/understanding-variables-scope-hoisting-in-javascript#:~:text=Scope%20in%20JavaScript%20refers%20to,declared%20inside%20of%20a%20block





