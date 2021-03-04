Er zijn twee manieren om een softwareontwerp te construeren
1.  om het zo eenvoudig te maken dat er duidelijk geen tekortkomingen zijn
2.  om het zo ingewikkeld te maken dat er geen duidelijke tekortkomingen zijn.


```
let total = 0, count = 1;
while (count <= 10) {
  total += count;
  count += 1;
}
console.log(total);
```

Kan je ook neer zetten als:
```
console.log(sum(range(1, 10)));
```

Het is beter om het zo te doen omdat er minder kans is op een bug, omdat de oplossing wordt uitgedrukt in een vocabulaire dat overeenkomt met het probleem dat wordt opgelost.

De definities van dit vocabulaire (de functies sumen range) zullen nog steeds lussen, tellers en andere incidentele details bevatten. Maar omdat ze eenvoudiger concepten uitdrukken dan het programma als geheel, zijn ze gemakkelijker goed te begrijpen.

Ook wel **abstractions** genoemd. Abstracties verbergen details en geven ons de mogelijkheid om op een hoger (of abstracter) niveau over problemen te praten.

Je kan de abstracte functie ook meerdere keerden aanroepen. En te gelijkertijd iets anders wilt kunnen doen. kan dit worden weergegeven als een functie en functies slechts waarden zijn, kunnen we onze actie doorgeven als een functiewaarde:

```
function repeat(n, action) {
  for (let i = 0; i < n; i++) {
    action(i);
  }
}

repeat(3, console.log);
// → 0
// → 1
// → 2
```

Functies die op andere functies werken, ofwel door ze als argumenten te beschouwen of door ze terug te geven, worden **higher-order functions** genoemd. Deze stellen ons in staat te abstraheren over acties , niet alleen over waarden. Ze werken goed bij het processen van data.

Om de scripts in de dataset te vinden die nog in gebruik zijn, kan dat met een functie die een array doorloopt.

De **map methode** transformeert een array door een functie toe te passen op al zijn elementen en een nieuwe array te bouwen op basis van de geretourneerde waarden. De nieuwe array heeft dezelfde lengte als de invoerarray, maar de inhoud is door de functie aan een nieuwe vorm toegewezen .

De **bewerking van de higher-order** die dit patroon vertegenwoordigt, wordt **reduce** (soms ook **fold** genoemd ) genoemd. Het bouwt een waarde op door herhaaldelijk een enkel element uit de array te nemen en dit te combineren met de huidige waarde. 

De **some methode** is een andere functie van een hogere orde. Het heeft een testfunctie nodig en vertelt u of die functie true retourneert voor een van de elementen in de array.
In JavaScript-strings worden gecodeerd als een reeks van 16-bits getallen. Dit worden **code units** genoemd .

De **charCodeAtmethode** van JavaScript geeft u een code-eenheid, geen volledige tekencode. De **codePointAt** later toegevoegde methode geeft wel een volledig Unicode-teken. We zouden dat dus kunnen gebruiken om karakters uit een string te halen. 