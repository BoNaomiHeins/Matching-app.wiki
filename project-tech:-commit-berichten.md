# commit-berichten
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
3. **build**
4. **chore**
5. **ci**
6. **docs**
7. **style**
8. **refactor**
9. **perf**
10. **test**

### optional scope
Extra informatie, gebruik zelfstandige naamwoorden en zet ze tussen []

### description
korte uitleg wat de commit doet, geschreven in de gebiedende wijs

### optional body
een grotere uitleg voor complexe veranderingen die je hebt uitgevoerd 

### optional footer
na de body laat je 1 wit regel en dan de footer. Vaak 1 woord met een # er achter

### Voorbeeld
```
fix: correct minor typos in code

see the issue for details

on typos fixed.

Reviewed-by: Z
Refs #133
```

[Bron: How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/)

[Bron: Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)