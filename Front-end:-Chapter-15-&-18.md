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
Voor de meeste soorten events worden de JavaScript event handlers aangeroepen voordat het **standaardgedrag** plaatsvindt. Als de handler niet wil dat dit normale gedrag zich voordoet, meestal omdat hij de event al heeft afgehandeld, kan hij de **preventDefault methode** voor het event object aanroepen. **Maar het is beter om het standaardgedrag niet aan te passen.**

## Key events
**Wanneer een toets op het toetsenbord wordt ingedrukt, activeert** uw browser een "keydown" event, **wanneer een toets wordt ingedrukt en vastgehouden,** wordt de event **opnieuw geactiveerd** telkens wanneer de toets wordt herhaald. Zo kan het dus voorkomen dat de event 100 keer geactiveerd wordt. We kijken dan naar de key property van het event object om te zien over welke key de event gaat. Deze property bevat een tekenreeks (string) die, voor de meeste toetsen, overeenkomt met het ding dat op die toets zou worden gedrukt.

De DOM node waar een key event vandaan komt, is afhankelijk van het element dat de focus heeft wanneer de toets wordt ingedrukt. De meeste nodes kunnen **geen focus** hebben tenzij u ze een **tabindex attribuut** geeft, maar zaken als **links, knoppen en formuliervelden kunnen dat wel**.

## Pointer events
* mouse click

(Om informatie te krijgen over de plaats waar een muis event plaatsvond, kunt je clientX en clientY gebruiken, die de coördinaten van de event (in pixels) bevatten van de window. of pageX en pageY, die relatief zijn van het hele document (dit kan verschillen als het venster is gescrolld).)

* Mouse motion
* Touch events
* Scroll events
* Focus events
* Load event

## Events and the event loop
**Events kunnen alleen worden verwerkt als er niets anders actief is**, betekent dat, als de event loop verbonden is met ander werk, elke interactie met de pagina (die plaatsvindt via events) wordt vertraagd totdat er tijd is om deze te verwerken. Dus zal de pagina traag worden.

De oplossing is web workers. **Web workers** zijn een JavaScript-proces dat naast het hoofdscript draait, op zijn eigen tijdlijn.

## Timers
De cancelAnimationFramefunctie werkt op dezelfde manier als — als clearTimeoutu het op een waarde roept die wordt geretourneerd door, requestAnimationFramewordt dat frame geannuleerd (ervan uitgaande dat het nog niet is aangeroepen).

Een vergelijkbare set functies, setIntervalen clearInterval, wordt gebruikt om timers in te stellen die elke X milliseconden moeten worden herhaald .

## DeBoungen
Als u iets onbelangrijks moet doen in zo'n handler, kunt u setTimeoutervoor zorgen dat u het niet te vaak doet. Dit wordt meestal het **debouncing** van de events genoemd. 