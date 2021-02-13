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

## Bronnen
[bron: Embedded JavaScript templates](https://www.npmjs.com/package/ejs)

[Bron: stackshare](https://stackshare.io/stackups/ejs-vs-pug)

[Bron: freecodecamp](https://forum.freecodecamp.org/t/whats-the-best-view-engine-for-node-js-ejs-jade-or-handlebars/76192)

[Bron: DEV](https://dev.to/jkimquickdev/pug-vs-ejs-5epa)

[Bron: strackshare](https://stackshare.io/stackups/handlebars-vs-pug)

[Bron: pug](https://pugjs.org/language/code.html)

[Bron: How To Use EJS to Template Your Node Application](https://www.digitalocean.com/community/tutorials/how-to-use-ejs-to-template-your-node-application)

[Bron: ejs github](https://github.com/tj/ejs)

[Bron: handlebars](https://handlebarsjs.com/guide/#installation)

[Bron: handlebars](https://www.sitepoint.com/a-beginners-guide-to-handlebars/)

[Bron: Extended Syntax](https://www.markdownguide.org/extended-syntax/)

[Bron: Getting started with EJS](https://medium.com/@atingenkay/getting-started-with-ejs-28fe4a693e53)