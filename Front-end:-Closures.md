# Closures
JavaScript variabelen kunnen tot het lokale of globale scope behoren. Globale variabelen kunnen lokaal worden gemaakt met closures.

Dit ga ik duidelijk proberen te maken met een variabele a.

variabele a zit in een functie en krijgt op regel 2 een waarden. Maar op regel 4 wordt de waarden die a kreeg op regel 2 weer terug gedraaid naar de waarden a. Dus t/m regel 3 heeft a de waarden 4.
```js
1 function myFunction() {
2   var a = 4;
3   console.log(a + a); //8
4   return a * a;
5   console.log(a + a); //undefined
6 }
7 
8 myFunction();
```

Dit kan ook als de variabelen uiten de functie is gedefinieerd. (a is een globale variabele in de onderstaande code). Binnen de functie ```myFunction``` heeft a niet meer de waarde 4. Maar daar buiten wel weer, dit is gedemonteerd op regel 5. 
```js
1 var a = 4;
2 function myFunction() {
3   return a * a;
4 }
5 console.log(a + a); //8
6 
7 myFunction();
```

> Variabelen die gecreëerd zijn zonder een verklaring trefwoord ( var, let of const) zijn altijd globaal, zelfs als ze zijn gemaakt in een functie.

## Outer & inner
```js
function makeFunc() {
  var name = 'Bo';
  function displayName() {
    var text = 'welcome, nice to see you';
    alert(text + name);
  }
  return displayName;
}

var myFunc = makeFunc();
myFunc();
```
Het voorbeeld hier boven heeft twee functies.

Een buitenste functie (outer) ```makeFunc``` heeft een variabel ```name``` die wordt gebruikt in ```displayName```. Een innerlijke functie (inner) ```displayName``` wordt een alert aangemaakt met de variabel ```name``` van de outer functie ```makeFunc``` en een eigen variabel ```text```. De scope van de variabele ```name``` is beperkt tot de "outer" functie en de scope van de variabele ```text``` is beperkt tot de "inner" functie.

## Bronnen
Anoniem. (2020, 9 24). Variable scope, closure . Opgehaald van javascript: https://javascript.info/closure

Anoniem. (sd). Closures in Javascript for beginners. Opgehaald van codingame: https://www.codingame.com/playgrounds/6516/closures-in-javascript-for-beginners

Anoniem. (sd). JavaScript Closures. Opgehaald van w3schools: https://www.w3schools.com/js/js_function_closures.asp

MDN contributors. (2021, 19 februari). Closures - JavaScript | MDN. Developer Mozilla. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures


