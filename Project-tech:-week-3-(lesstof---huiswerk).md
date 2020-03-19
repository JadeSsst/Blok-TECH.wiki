## Feedback op feature
In de les hebben wij elkaars feature tot nu toe beoordeeld. Ik heb verschillende mensen laten kijken naar mijn feature en ik kreeg complimenten over dat ik al goed op weg was. Dit was fijn om te horen want dit gaf mij weer nieuwe moed om verder te gaan. Ik kreeg de feedback dat ik de slippers nog beter kon uitwerken want hier was ik nog niet optimaal aan toe gekomen. Ook werd mij aangeraden om nog wat javascript aan mijn feature toe te voegen.

## Technical research
### Template engine
Ik zal 3 template engines onderzoeken om te ondervinden welke template engine mij het fijnst in gebruik lijkt. De template engines die ik ga onderzoeken zijn pug, ijs en handlebars.

#### Pug
Pug is een template engine die vrij makkelijk in gebruik lijkt. Stukjes code/commands die noodzakelijk zijn zien er als volgt uit: 
```js
$ npm install pug  
const pug = require('pug');
// Compile the source code
const compiledFunction = pug.compileFile('template.pug');
```
Pug is mogelijk met express, files kunnen op een erg simpele manier geinclude worden, namelijk: 'include includes/head.pug'  
_Bron: https://pugjs.org/api/getting-started.html_
 
#### EJS
De template engine ejs is ook vrij makkelijk in gebruik, dit vermeld de site dan ook. Het is goed te overzien op de website hoe alles precies werkt, dit is goed gedocumenteerd. De stukjes code/commands die uitgevoerd moeten worden zijn als volgt:
```js
$ npm install ejs
let ejs = require('ejs')
<h2><%= user.name %></h2>
```
Ook bij ejs is het gemakkelijk om andere ejs files te includen. Dit gaat zo: '<%- include('header'); -%>'. Lijkt wel iets lastiger, wat het ook is, maar door de 'rare' tekens is het wel duidelijk dat er iets anders gebeurd en is het makkelijk te zien waar precies iets geinclude wordt.  
_Bron: https://ejs.co/#promo_

#### Handlebars
Ook handlebars vermeld op hun site simpel te zijn. Echter lijkt mij deze template engine lastiger in gebruik vanwege de vele accolades die gebruikt worden. Het is zo gemakkelijker om ergens een accolade te vergeten wat resulteert in dat de code uiteindelijk niet werkt. Code die gebruikt wordt:
```js
$ npm install handlebars
const Handlebars = require("handlebars");
var template = Handlebars.compile("Handlebars <b>{{doesWhat}}</b>");
<p>{{firstname}} {{lastname}}</p>

```
_Bron: https://handlebarsjs.com/guide/#what-is-handlebars_

### npm packages
Ik ben gaan kijken wat voor packages handig kunnen zijn voor mijn feature. Omdat ik de feature filter heb was dit nog best een moeilijke taak, want de handig/gemakkelijke packages die bijvoorbeeld gebruikt kunnen worden bij de feature inloggen/registreren, waren niet van toepassing op mijn feature.

Uiteindelijk heb ik een package gevonden namelijk: **@hapi/joi**, want zoals op npm staat beschreven: _The most powerful schema description language and data validator for JavaScript._ Dit klonk mij goed in de oren dus ik ben gaan kijken wat hier precies mee mogelijk is bij de filter optie en dit was vrij simpel. In mijn filter optie maak ik gebruik van knoppen die aangeklikt moeten worden. Er kan natuurlijk zonder @hapi/joi ook gekeken worden of de knoppen aangeklikt zijn, maar met @hapi/joi is dit makkelijker, ook voor het backend gedeelte. Dit zal dan gaan als volgt:
```js
const schema = Joi.object({
    username: Joi.string()
        .required()
    })
```
_Bron: https://hapi.dev/module/joi/_ & _https://www.npmjs.com/package/@hapi/joi_

Ook kwam ik het package **Lodash** tegen. Dit package zorgt ervoor dat er geen gedoe, want zoals de site al vermeld: _Lodash makes JavaScript easier by taking the hassle out of working with arrays, numbers, objects, strings, etc._. Ik begrijp nog niet precies wat ik hier mee zou kunnen doen met mijn feature dus daarom zal ik besluiten dit package niet te implementeren in mijn feature.
