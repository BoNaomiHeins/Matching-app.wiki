# Chapter 15: Handling Events

## Event handlers
**Polling** is in de computertechniek een van de methoden om de in- en uitvoer te verzorgen. De hardware of het besturingssysteem kan de toetsaanslag opmerken en in een wachtrij plaatsen. Een programma kan dan periodiek de wachtrij controleren op nieuwe evenementen en reageren op wat het daar aantreft.

Maar het is beter als het systeem de code activeert pas als een gebeurtenis plaats vind, dit kan door functies te registreren als **handlers**:
```
AddEventListener ("click", () => {
console. Log ("You knocked?");
});
```
Door zijn addEventListenermethode aan te roepen op de window, wordt het tweede argument geregistreerd dat moet worden aangeroepen wanneer de eerste argument (gebeurtenis die wordt beschreven) zich voordoet.

Je kan ook een handler op een node zetten:
```
  button.addEventListener("click", () => {
    console.log("Button clicked.");
  });
```
of het kan door de onclick attribuut aan de node te geven.
## Event objecten
event handler functions krijgen een argument mee, event objecten. Dit object bevat aanvullende informatie over de gebeurtenis. 

## Propagation
De meeste event types registreert de handlers op de node ook de gebeurtenissen van de childer van de node. Het is zelfs zo dat de meest spesifieke handler eerst gaat. Er wordt gezegd dat de **gebeurtenis zich naar buiten voortplant** , van het node waar het is gebeurd naar het bovenliggende parent node en verder naar de root van het document.

Op elk moment kan een gebeurtenishandler de **stopPropagationmethode** op het event object aanroepen om te voorkomen dat handlers verderop de gebeurtenis ontvangen.

Het is ook mogelijk om het **target property** te gebruiken om een ​​breed net uit te werpen voor een bepaald type evenement. Als u bijvoorbeeld een node heeft met een lange lijst met knoppen, kan het handiger zijn om een ​​enkele click handler op het buitenste knooppunt te registreren en deze de target property te laten gebruiken om erachter te komen of er op een knop is geklikt, in plaats van individuele handlers te registreren op alle knoppen.

## Default actions
