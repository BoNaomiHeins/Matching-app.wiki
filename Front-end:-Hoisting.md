# Hoisting
Wanneer u een variabele of functie declareert, definieert u deze voordat u de functie aanroept of de variabele gebruikt. Hoisting (hijsen) is het nauw verbonden gedrag van JavaScript om de **declaraties van variabelen naar de top van de scope te verplaatsen**. dit voorkomt bugs.

Deze code hieronder is helemaal in orde en werkt perfect in JavaScript, maar het zal niet hetzelfde zijn in andere talen. Dit kan in JavaScript en dit wordt hoisten genoemd.
```
x = 5; 
var x;
```

Hieronder heb ik met simple code uitgeprobeerd welke mogelijk heden werken. Hieruit bleek dat 'x=2' altijd boven 'console.log(x) moest staan, want JavaScript Hoist de declaratie (var x) maar NIET de initialisatie (= 2) van een variabele. 
```
<script>
  var x;
  console.log(x); //undefined
  x = 2;
</script>

<script>
  var x;
  x = 2;
  console.log(x); //2
</script>

<script>
  x = 2;
  var x;
  console.log(x); //2
</script>

<script>
  console.log(x); //undefined
  x = 2;
  var x;
</script>

<script>
  x = 2;
  console.log(x); //2
  var x;
</script>
```
Ook zit er nog verschil tussen 'let', 'var' en 'const' want **let en const worden niet gehoist**.

Net als variabelen worden **functies ook gehoist** in JavaScript. Dus zelfs als u een functie definitie aan het einde van de regel schrijft en deze in de eerste regel code aanroept, werkt het zonder problemen.

```
1  hallo () // output zal zijn Hallo, welkom op mijn blog!
2 
3  functie hallo () {
4     console.log ('Hallo, welkom op mijn blog!');
5  }
​6 
7  sayHello(); // Dit zou ongedefinieerd retourneren
8 
9  var sayHello = function () { 
10    console.log ('hello'); 
11  }
```

**Alle variabelen krijgen de waarde undefined toegewezen wanneer ze voor het eerst worden gedeclareerd**. En omdat Sayhello is aangemaakt met een var, heeft sayhello dat ook. tenzij er voor dat sayhello aangeroepen werd een waarde wordt mee gegeven. Dus dan zou de code op regel 7 onder regel 11 moeten komen te staan. 

## Bronnen
Gigarthan. (2018, 1 6). JavaScript — Understanding Hoisting. Opgehaald van frontend weekly: https://medium.com/front-end-weekly/javascript-understanding-hoisting-585e2191b4bf

Sachdev, R. (2018, 6 22). Hoisting in Javascript. Opgehaald van Fronetnd weekly: https://medium.com/front-end-weekly/hoisting-in-javascript-e049dc9bf086

Simpson, K. (sd). hoisting. Opgehaald van frontend masters: https://frontendmasters.com/courses/javascript-foundations/hoisting/
