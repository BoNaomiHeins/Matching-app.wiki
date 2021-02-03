# Theorie
## Pro Git Online Book
Centralized Version Control Systems (CVCSs) -> een single server die alle versies van de files bevat. Als computer kan je de files daar vandaan krijgen. Maar als de server eruit ligt kan Niemand meer wat doen en verlies je alles.
Distributed Version Control Systems (DVCSs) (zoals git) -> als gebruiker krijg je niet alleen de laatste versie van de file, maar een hele kopie van alle aanpassingen die er aan gedaan zijn. Dus als de server eruit ligt heeft die gebruiker volledige backup van de data.

De meeste operaties in Git hebben alleen lokale bestanden en bronnen nodig om te werken - in het algemeen is er geen informatie nodig van een andere computer op je netwerk. je kan dus offline werken en als je weer verbinding hebt het uploaden. Alles in Git wordt gecontroleerd voordat het wordt opgeslagen en er wordt dan naar verwezen met die checksum. Dit betekent dat het onmogelijk is om de inhoud van een bestand of directory te veranderen zonder dat Git hiervan op de hoogte is. Het mechanisme dat Git gebruikt voor deze checksumming wordt een SHA-1 hash genoemd. Als je acties in Git uitvoert, voegen ze bijna allemaal alleen data toe aan de Git-database. Het is moeilijk om het systeem iets te laten doen dat niet ongedaan kan worden gemaakt of om het op enigerlei wijze gegevens te laten wissen.
Git heeft drie hoofdstatussen waarin je bestanden kunnen verblijven: modified, staged, and committed:
- Gewijzigd betekent dat je het bestand hebt gewijzigd, maar het nog niet hebt vastgelegd in je database.
- Staged betekent dat je een gewijzigd bestand in zijn huidige versie hebt gemarkeerd om naar je volgende commit-snapshot te gaan.
- Committed betekent dat de gegevens veilig zijn opgeslagen in uw lokale database.

## Understanding the GitHub Flow
- Branch aanmaken.
Veranderingen die je aanbrengt in een branch hebben geen invloed op de mainbranch
- Commits toevoegen.
Zodra uw branch is aangemaakt, is het tijd om wijzigingen aan te brengen. Elke keer dat je een bestand toevoegt, bewerkt of verwijdert, maak je een commit en voeg je ze toe aan je branch. Commits creëren ook een transparante geschiedenis van je werk die anderen kunnen volgen om te begrijpen wat je hebt gedaan en waarom.
- Open een Pull Request.
Pull Requests starten een discussie over je commits. Omdat ze nauw zijn geïntegreerd met de onderliggende Git-repository, kan iedereen precies zien welke wijzigingen zouden worden samengevoegd als ze uw verzoek accepteren. Door het @mention-systeem van GitHub te gebruiken in je Pull Request-bericht, kun je feedback vragen aan specifieke mensen of teams, of ze nu in de gang zijn of tien tijdzones verderop.
- Bespreek en bekijk uw code.
Zodra een Pull Request is geopend, kan de persoon of het team dat uw wijzigingen beoordeelt, vragen of opmerkingen hebben. Pull Requests zijn ontworpen om dit soort gesprekken aan te moedigen en vast te leggen.
- Deploy.
Met GitHub kun je vanuit een filiaal implementeren voor laatste tests in productie voordat je samenvoegt met main.
- Samenvoegen.
Nu uw wijzigingen zijn geverifieerd in productie, is het tijd om uw code samen te voegen in de hoofdtak. Eenmaal samengevoegd, bewaren Pull Requests een record van de historische wijzigingen in uw code.

Hierbij hoorde de opdracht Hallo world die ik heb uitgevoerd met mijn eigen GitHub (https://github.com/BoNaomiHeins/hello-world).

## Creating your wiki
Deze tekst heb ik doorlezen en toepast op de hello world repo.

## Starting an Open Source Project
Wanneer een project open source is, betekent dit dat iedereen vrij is om uw project voor elk doel te gebruiken, bestuderen, wijzigen en verspreiden. Deze machtigingen worden afgedwongen via een open source-licentie . Open source is krachtig omdat het de barrières voor acceptatie en samenwerking verlaagt, waardoor mensen projecten snel kunnen verspreiden en verbeteren. 
Vrije software verwijst naar dezelfde reeks projecten als open source . Soms zie je deze termen ook gecombineerd als 'gratis en open source software' (FOSS) of 'gratis, libre en open source software' (FLOSS). Free en libre verwijzen naar vrijheid, niet naar prijs .
Er zijn veel redenen waarom een ​​persoon of organisatie een project zou willen open source maken:
- Samenwerking
- Adoptie en remixen
- Transparantie
Ongeacht in welke fase u besluit uw project te openen, elk project moet de volgende documentatie bevatten:
Open source license
README
Contributing guidelines
Code of conduct

Probeer in je README de volgende vragen te beantwoorden:
Wat doet dit project?
Waarom is dit project nuttig?
Hoe begin ik eraan?
Waar kan ik meer hulp krijgen als ik die nodig heb?

## The Legal Side of Open Source
Dit artikel heb gebruikt tijdens het aan maken van een repo voor project tech.
Deze repo heeft van mij de naam project tech gekregen en een description matching Application. hij staat op public. ik heb een ReadMe toegevoegd en de license MIT. En ik heb een Wiki aangemaakt.

# Terminal
Ik heb geprobeerd om mijn terminal te customizen door verschillende theme (peppermind en flat) te downloaden en installeren. Uiteindelijk heb ik gekozen voor peppermind. Toch vond ik het nog niet helemaal leuk genoeg, dus heb ik het lettertype aangepast en de cursor een andere kleur gegeven. Toen besloot ik om de pompt aan te passen. Hiervoor heb ik een .bash_profile, .zprofile en .bashrc file aangemaakt en bewerkt in de code editor atom. Met behulp van de video's https://www.youtube.com/watch?v=LXgXV7YmSiU en https://www.youtube.com/watch?v=vDOVEDl2z84&t=0s en het artikel https://react.design/terminal heb ik geprobeerd om de prompt aan te passen, dit lukte met de kleuren die ik aanbracht wel maar niet met \u om de username weer te geven. Dus hield ik het bij alleen een kleur geven, maar als ik de terminal heropende waren mijn aanpassingen weer verdwenen... ik kreeg van Sam Slootemaker te horen dat ik waarschijnlijk nog geen rechten heb om het bestand aan te passen en ik gebruik kon maken van sudo. Alleen durfde ik dat nog niet, dus ga ik dit later nog eens uitzoeken.

Bij deze opdracht heb ik eerst gekeken naar het filmpje 'Command Line Basics video'. Het artikel 'A Designer’s Guide to the Terminal' heb ik vooral tijdens de opdracht gebruikt. De opdracht zelf ging me goed af tot dat ik bij 9/14 kwam, toen had ik blijkbaar een type fout gemaakt en hierdoor lukte het mij lang niet om verder te komen. Maar uiteindelijk is het gelukt en heb ik de code: Qm9Ob2FtaUhlaW5zCg== terug gekregen. de onderdelen die ik het lastigste vond waren , echo, cat en >>.

# Mijn Concept
voor mijn concept wil ik een matching Application maken, waarbij gebruikers de beste foundation (make-up) voor hun huid kunnen vinden. Ik wil me dan ook richten op de doelgroep: meiden/ jongens tussen de 15 & 30 jaar die make-up (willen) gebruiken, maar moeite hebben met de juiste foundation vinden. 

## De job stories die ik hiervoor had bedacht:
1. Wanneer ik op zoek ben naar een foundation met de applicatie, wil ik kunnen filteren op de kenmerken van mijn huis, zodat ik een foundation vind die aan mijn eisen voldoet en het beste bij mijn huid past.
2. wanneer ik de juiste foundation heb gevonden, wil ik deze kunnen bewaren, zodat ik hem later kan terug vinden en kopen.
3. Wanneer ik een filter optie verkeerd heb ingevuld, wil ik deze makkelijk kunnen wijzigen, zodat ik verder kan met zoeken naar de juiste foundation.
4. Wanneer ik voor het eerst de applicatie open, wil ik dat mij word uitgelegd hoe de applicatie werkt, zodat ik niet zelf het hoef uit te zoeken.
5. Wanneer ik meerdere foundations heb gevonden, wil ik ze met elkaar kunnen vergelijken, zodat ik uiteindelijk de beste kan kiezen.

de Job story die mij het leukste lijkt is de 2de job story.

## Requirements list:
- Je moet foundations als favorieten kunnen opslaan
- gebruikers moeten hun favorieten kunnen terug vinden
- gebruikers moeten hun favorieten ook kunnen verwijderen
- gebruikers moeten verschillende favorieten lijsten kunnen maken
- gebruikers moeten hun favorieten kunnen delen
- gebruikers moeten hun favorieten kunnen vergelijken met elkaar
- gebruikers moeten hun favorieten kunnen filteren en sorteren.

## Wireframe
Dit vond ik nog te lastig om te bedenken hoe ik het eruit wil laten zien ik heb wel een hele grove schets gemaakt en wat in aspiratie afbeeldingen verzameld.
/Users/boheins/Desktop/Schermafbeelding 2021-02-03 om 14.05.48.png
/Users/boheins/Desktop/Schermafbeelding 2021-02-03 om 14.06.02.png