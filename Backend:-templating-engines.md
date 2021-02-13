# Verschillende templating-engines
omdat templating-engine voor mij helemaal nieuw is moest ik er eerst achter komen welke templating-engine ik denk dat het beste zou zijn om dit blok mee te werken. Hierbij heb ik gekeken naar EJS, Handlebars en Pug.

## EJS
ejs is blijkbaar de **beste optie als je nieuw bent** met templating-engines, omdat het zoveel op **html lijkt**. Net als put en handelbars is ejs open source-tool. EJS is wel bekent maar over het algemeen een stuk minder gebruikt dan put en handlebars, het heeft 3,71K GitHub-sterren en 418 forks op GitHub. 
Het schijnt dus de beste optie te zijn voor beginners, maar om dat je de <%, <%= of <%- is er meer ruimte om fouten te maken.

Voorbeeld code:
```
<h1> Example variable name: <%= exampleVar %> </h1>
//"exampleVar" gets outputted as the value "JavaScript"

<% if( exampleVar === "JavaScript") { %>
     <p> Good Choice </p> 
<% } %>
```

## Pug
Daar in tegen vinden de meeste mensen dat je met pug de code er een stuk **schoner en overzichtelijker uitziet**. Het is een open source-tool. Pug heeft ** 18,5K GitHub-sterren en 1,9K- forks** op GitHub.

Stel ik zou deze code willen maken:
```
<li>item</li>
<li>item</li>
<li>item</li>
```
Moet inde volgende pug code schrijven:
```
- for (var x = 0; x < 3; x++)
  li item
```
## Handlebars
Handlebars.js is naast pug ook veel gebruikt met 14,6K GitHub-sterren en 1,87K forks op Github. Het enige echte grote verschil is dat je met handlebars gebruik maakt van {

Voorbeeld code:

Handlebars:
```
<p>{{firstname}} {{lastname}}</p>
```
Input:
```
{
  firstname: "Yehuda",
  lastname: "Katz",
}
```
Output:
```
<p>Yehuda Katz</p>
```

## Mijn code
Met dit blok ga ik gebruik maken van EJS, puur omdat deze veel wordt aan geraden voor beginners die wel al enige ervaring hebben met HTML. 