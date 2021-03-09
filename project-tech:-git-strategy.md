# git strategy
Het is belangrijk dat je in de commit-berichten beknopt en consistent neerzet wat je hebt aangepast, toegevoegd of verwijderd. Omdat Git-commit-bericht de beste manier is om context over een verandering te communiceren naar mede-ontwikkelaars. Een diff zal je vertellen wat er is veranderd, maar alleen het commit-bericht kan je correct vertellen waarom.

Het succes van een project op de lange termijn berust (onder andere) op de onderhoudbaarheid ervan, en een onderhouder heeft weinig tools die krachtiger zijn dan het logboek van zijn project.

let op de volgende dingen:
* **Stijl** (grammatica, hoofdlettergebruik, interpunctie)
* **Inhoud** (welke informatie moet het bevatten en welke informatie niet?)
* **Metadata** (Hoe moeten tracking-ID's, pull-aanvraagnummers, enz. Worden verwezen?)

## De zeven regels van een geweldig Git-commit-bericht
1. Scheid het onderwerp van de hoofdtekst met een lege regel
2. Beperk de onderwerpregel tot 50 tekens
3. Schrijf de onderwerpregel met een hoofdletter
4. Sluit de onderwerpregel niet af met een punt
5. Gebruik de imperatieve stemming in de onderwerpregel
6. Wikkel het lichaam om 72 tekens
7. Gebruik het lichaam om uit te leggen wat en waarom vs. hoe

## structuur van commit message
```
<type> [optional scope]: <description>

[optional body]

[optional footer(s)]
```

### type
1. **fix** : een commit van het type repareertfix een bug in je codebase 
2. **feat** : een commit van het type feat introduceert een nieuwe functie in de codebase
3. **build** : Wijzigingen die van invloed zijn op het buildsysteem of externe afhankelijkheden (voorbeeldscopes: gulp, broccoli, npm)
4. **chore** : regelmatig codeonderhoud.
5. **ci** : Wijzigingen in onze CI-configuratiebestanden en -scripts
6. **docs** : Alles met betrekking tot documentatie
7. **style** : functie en updates met betrekking tot styling
8. **refactor** : herstructureren van een specifiek gedeelte van de codebase
9. **perf** : Een codewijziging die de prestaties verbetert
10. **test** : alles met betrekking tot testen

### optional scope
Extra informatie, gebruik zelfstandige naamwoorden en zet ze tussen []

### description
korte uitleg wat de commit doet, geschreven in de gebiedende wijs

### optional body
een grotere uitleg voor complexe veranderingen die je hebt uitgevoerd 

### optional footer
na de body laat je 1 wit regel en dan de footer. Vaak 1 woord met een # er achter

### Opzet voorbeeld van commit
```
fix: correct minor typos in code

see the issue for details

on typos fixed.

Reviewed-by: Z
Refs #133
```
## Voorbeeld 
Deze commits komen uit de repo [better roam research](https://github.com/joshbuchea/better-roam-research/commits/master) van oshbuchea. Dit is hoe ik zou willen dat mijn commits er uit gaan zien.

<a href="https://ibb.co/ggG7kyG"><img src="https://i.ibb.co/XJ94cX9/Schermafbeelding-2021-03-09-om-11-52-37.png" alt="Schermafbeelding-2021-03-09-om-11-52-37" border="0"></a>

### Bronnen:

[Bron: How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/)

[Bron: Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)

[Bron: How to Write Good Commit Messages: A Practical Git Guide](https://www.freecodecamp.org/news/writing-good-commit-messages-a-practical-guide/)