# Context in JavaScript
context en scope niet hetzelfde zijn. Elke aanroep van een functie heeft zowel een scope als een context die eraan is gekoppeld. 

In wezen is scope gebaseerd op de functies, **terwijl context op het object gebaseerd is**. 

Met andere woorden, scope heeft betrekking op de toegang van de variabele van een functie wanneer deze wordt aangeroepen en is uniek voor elke aanroep. **Context is altijd de waarde van het 'this' keyword dat een verwijzing is naar het object die de momenteel uitgevoerde code "bezit".**

## “this” Context
De context wordt meestal bepaald door hoe een functie wordt aangeroepen. Wanneer een functie wordt aangeroepen als een methode van een object, **this** wordt deze ingesteld op het object waarop de methode wordt aangeroepen:
```js
var obj = {
    foo: function() {
        return this;   
    }
};

obj.foo() === obj; // true
```
Hetzelfde principe is van toepassing bij het aanroepen van een functie met de **new** operator om van een object een nieuwe te maken. Wanneer de functie op deze manier wordt aangeroepen, wordt de waarde van **this** binnen de scope van de functie ingesteld op het nieuwe object:
```js
function foo() {
    alert(this);
}

foo() // window
new foo() // foo
```


## Bronnen
Chisholm, K. (2020, 3 6). What is the Difference Between Scope and Context in JavaScript? . Opgehaald van kevinchisholm: https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/

Morr, R. (2013, 8 16). Understanding Scope and Context in JavaScript. Opgehaald van Ryan Morr: http://ryanmorr.com/understanding-scope-and-context-in-javascript/



