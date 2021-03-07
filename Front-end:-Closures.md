# Closures
JavaScript variabelen kunnen tot het lokale of globale scope behoren. Globale variabelen kunnen lokaal (privé) worden gemaakt met closures.

Dit ga ik duidelijk proberen te maken met een variabele a.

variabele a zit in een functie en krijgt op regel 2 een waarden. Maar op regel 4 wordt de waarden die a kreeg op regel 2 weer terug gedraaid naar de waarden a. Dus t/m regel 3 heeft a de waarden 4.
```
1 function myFunction() {
2   var a = 4;
3   console.log(a + a); //8
4   return a * a;
5   console.log(a + a); //undefined
6 }
7 
8 myFunction();
```

Dit kan ook als de variabelen uiten de functie is gedefinieerd. (a is een globale variabele in de onderstaande code). Binnen de functie myFonction heeft a niet meer de waarde 4. Maar daar buiten wel weer, dit is gedemonteerd op regel 5. 
```
1 var a = 4;
2 function myFunction() {
3   return a * a;
4 }
5 console.log(a + a); //8
6 
7 myFunction();
```

> Variabelen die gecreëerd zijn zonder een verklaring trefwoord ( var, letof const) zijn altijd globaal, zelfs als ze zijn gemaakt in een functie.

## Bronnen
Anoniem. (2020, 9 24). Variable scope, closure . Opgehaald van javascript: https://javascript.info/closure

Anoniem. (sd). Closures in Javascript for beginners. Opgehaald van codingame: https://www.codingame.com/playgrounds/6516/closures-in-javascript-for-beginners

Anoniem. (sd). JavaScript Closures. Opgehaald van w3schools: https://www.w3schools.com/js/js_function_closures.asp


