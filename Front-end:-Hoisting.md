# Hoisting
Wanneer je een variabele of functie declareert, definieert je deze voordat je de functie aanroept of de variabele gebruikt. Hoisting is het nauw verbonden gedrag van JavaScript om de **declaraties van variabelen naar de top van de scope te verplaatsen**. dit voorkomt bugs.

In het volgende stukje code krijgt x eerst een waarde voordat x überhaupt is gedeclareert. Toch werkt de code wel, omdat hoisting variabelen en functieverklaringen naar de top van hun scope worden verplaatst voordat de code wordt uitgevoerd. 
```js
x = 5; 
var x;
```
Omdat hoisting alleen variabelen en functieverklaringen naar de top van hun scope verplaatst, maar niet de initialisatie moet deze altijd boven de code staan die de variabelen of functie gebruikt. De juiste volgorde om de code te laten werken is dan ook:
```js 
var x;
x = 2;
console.log(x); //2
```
of
```js 
x = 2;
var x;
console.log(x); //2
```
of
```js 
x = 2;
console.log(x); //2
var x;
```
zolang ```console.log(x)``` maar onder ```x = 2``` staat.

## Let, Const & Var
Ook zit er nog verschil tussen 'let', 'var' en 'const'. Want **let en const worden niet gehoist**, dat zijn block-scoped. Var is daarentegen function-scoped en heeft wel de mogelijkheid tot hoisting.

## functies
Net als variabelen worden **functies ook gehoist** in JavaScript. Dus zelfs als je een functie definitie aan het einde van de regel schrijft en je deze in de eerste regel code aanroept, werkt het zonder problemen.

```js
1   hello () // output zal zijn Hallo, welkom op mijn blog!
2 
3   functie hello () {
4      console.log ('Hello, Welcome!');
5   }
​6 
7   sayHello(); // Dit zou ongedefinieerd retourneren
8 
9   var sayHello = function () { 
10    console.log ('hello'); 
11  }
```

**Alle variabelen krijgen de waarde undefined toegewezen wanneer ze voor het eerst worden gedeclareerd**. En omdat ```Sayhello``` is aangemaakt met een var, heeft ```sayhello``` dat ook. tenzij er voor dat ```sayhello``` aangeroepen werd een waarde wordt mee gegeven. Dus dan zou de code op regel 7 onder regel 11 moeten komen te staan. 

## Bronnen
Gigarthan. (2018, 1 6). JavaScript — Understanding Hoisting. Opgehaald van frontend weekly: https://medium.com/front-end-weekly/javascript-understanding-hoisting-585e2191b4bf

Sachdev, R. (2018, 6 22). Hoisting in Javascript. Opgehaald van Fronetnd weekly: https://medium.com/front-end-weekly/hoisting-in-javascript-e049dc9bf086

Simpson, K. (sd). hoisting. Opgehaald van frontend masters: https://frontendmasters.com/courses/javascript-foundations/hoisting/
