# Context in JavaScript
context en reikwijdte niet hetzelfde zijn. Elke functie-aanroep heeft zowel een bereik als een context die eraan is gekoppeld. 

In wezen is scope (bereik) gebaseerd op functies, **terwijl context op het object gebaseerd is**. 

Met andere woorden, bereik heeft betrekking op de toegang van de variabele van een functie wanneer deze wordt aangeroepen en is uniek voor elke aanroep. **Context is altijd de waarde van het 'this' sleutelwoord dat een verwijzing is naar het object dat de momenteel uitgevoerde code "bezit".**

Context is gerelateerd aan objecten. Het verwijst naar het object waartoe een functie behoort. Wanneer u het JavaScript-sleutelwoord “this” gebruikt, verwijst het naar het object waartoe de functie behoort.

## “this” Context
Context wordt meestal bepaald door hoe een functie wordt aangeroepen. Wanneer een functie wordt aangeroepen als een methode van een object, **this** wordt deze ingesteld op het object waarop de methode wordt aangeroepen:
```
var obj = {
    foo: function() {
        return this;   
    }
};

obj.foo() === obj; // true
```
Hetzelfde principe is van toepassing bij het aanroepen van een functie met de **new** operator om een ​​instantie van een object te maken. Wanneer op deze manier wordt aangeroepen, wordt de waarde van **this** binnen het bereik van de functie ingesteld op de nieuw gemaakte instantie:
```
function foo() {
    alert(this);
}

foo() // window
new foo() // foo
```
Wanneer aangeroepen als een niet-gebonden functie, **this** wordt standaard de globale context of het vensterobject in de browser gebruikt. Als de functie echter in **strikte modus** wordt uitgevoerd , wordt de **context standaard ongedefinieerd**.

## Bronnen
Chisholm, K. (2020, 3 6). What is the Difference Between Scope and Context in JavaScript? . Opgehaald van kevinchisholm: https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/

Morr, R. (2013, 8 16). Understanding Scope and Context in JavaScript. Opgehaald van Ryan Morr: http://ryanmorr.com/understanding-scope-and-context-in-javascript/



