# Deploying
## Hosting platforms
Om de applicatie op het web te zetten zodat iedereen er bij kan, moest ik de applicatie op een hosting service zetten. Als eerste had ik vercel geprobeerd. Vooral in het begin is vercel heel gebruiksvriendelijk, je connect je github en je repository en de rest wordt voor je gedaan. Maar al snel merkte ik dat vercel niet de beste optie is, omdat vercel vooral gericht is op statische websites. Vercel zetten namelijk niet mijn applicatie pagina's online, maar de server javascript. Ik heb het vermoeden dat dit kwam omdat dit bestand in de root van de map stond en daar als enige index(.js) heten. Om vercel duidelijk te maken dat ze in de views map naar home.ejs moeten gaan om die als home pagina te laten zien, was erg lastig.

Vandaar dat ik verder ben gaan zoeken naar een andere hosting service, ik was van plan om gebruik te maken van DigitaOcean. Tot dat ik zag dat dit een betaalde hosting service was. Dit had ik niet heel erg gevonden, maar zeker omdat de vorige hosting service niet optimaal werkte en ik niet het risico wilden lopen dat ik me geld in een niet goed werkende hosting service voor mijn applicatie, ben ik weer verder gaan zoeken. 

tot slot kwam ik uit bij heroku, op dit platform kan je als gebruiker wel gratis je applicatie online zetten. Het opzetten van heroku is prima te doen iets ingewikkelder dan vercel, maar je komt er nog steeds goed doorheen. Ook moet je net als bij Vercel je github en repository verbinden. Maar pas hierna kwam het moeilijke deel. Inplaats van dat mijn applicatie werd weergegeven krijg ik dit te zien:

<a href="https://ibb.co/RgfY9PT"><img src="https://i.ibb.co/3T247Wm/Schermafbeelding-2021-03-08-om-14-27-56.png" alt="Schermafbeelding-2021-03-08-om-14-27-56" border="0"></a>

En in de console van heroku: 

<a href="https://ibb.co/f0tmqZF"><img src="https://i.ibb.co/RHPLYtb/Schermafbeelding-2021-03-08-om-14-52-04.png" alt="Schermafbeelding-2021-03-08-om-14-52-04" border="0"></a>

En in de view logs van heroku: 

<a href="https://ibb.co/h83DvvW"><img src="https://i.ibb.co/KyTFHHq/Schermafbeelding-2021-03-08-om-14-52-54.png" alt="Schermafbeelding-2021-03-08-om-14-52-54" border="0"></a>

<a href="https://ibb.co/kKQx3FR"><img src="https://i.ibb.co/mJ6Gv7L/Schermafbeelding-2021-03-08-om-14-42-06.png" alt="Schermafbeelding-2021-03-08-om-14-42-06" border="0"></a>

Maar uiteindelijk na een paar kleine oplossingen in mijn code zoals de port in mijn javascript veranderen naar: ```const port = process.env.PORT || 3000;``` en heb het start script in mijn package.json van ```nodemon index.js``` veranderd naar ```node index.js```. toen krijg ik weer pas de home pagina te zien.

Maar toen kwam ik al op het volgende probleem. Ik kon niet naar het formulier navigeren. Dit bleek uit eindelijk te komen door de href van de a in mijn html. Ik had de url volledig uitgeschreven voor mijn localhost:8000, dus heb ik in de href de basis weg moeten laten en alleen de "/" of "/ + pagina naam" gezet. 

Nu kan je via de link [foundationmatch](https://foundationmatch.herokuapp.com/) naar mijn online applicatie komen.

<a href="https://ibb.co/YRvgkWw"><img src="https://i.ibb.co/6n6QPZL/Schermafbeelding-2021-03-10-om-21-21-20.png" alt="Schermafbeelding-2021-03-10-om-21-21-20" border="0"></a>
