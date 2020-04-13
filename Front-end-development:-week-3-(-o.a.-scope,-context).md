## Scope
Het komt wel eens voor bij programmeren dat er een error message komt als iets van 'variable undefined' terwijl je wel iets aan deze variable hebt toegewezen. Dit heeft te maken met `scope`.  
Scope houdt in dat variabelen in sommige gedeeltes van de code wel toegankelijk zijn en in sommige gedeeltes niet.
Als we het hebben over javascript kunnen er twee verschillende soorten scopes zijn: 
- local scope 
- global scope

**Global scope**  
Wanneer variabele gedefinieerd worden buiten een functie hebben we het over de global scope.
Wat belangrijk is om te weten is dat een variabele in de default modus altijd een glocal scope heeft
>Variables inside the Global scope can be accessed and altered in any other scope.

Voorbeeld:
```js
var name = 'Jade';       // hier wordt de variabele gedefinieerd en een waarde aan toegekend

function logName() {
    console.log(name);   // Omdat name gedefinieerd is in de global scope, dus beschikbaar vanaf overal, werkt dit
}
```
**Local scope**  
Wanneer variabelen gedefinieerd worden binnen een functie hebben we het over de local scope. 
Voorbeeld:
```js
function logName() {
    var name = 'Jade';   // variabele wordt hier gedefinieerd 
    console.log(name);   // variabele heeft local scope dus dit werkt ook
}
```
Een functie kan meerdere scopes hebben. Dit gebeurt wanneer er functies binnen functies bestaan. De scope is dan telkens anders voor elke functie.
Voorbeeld:
```js
// Global Scope
function someFunction() {
    // Local Scope #1
    function someOtherFunction() {
        // Local Scope #2
    }
}
```
**Block statements**
Block statements creëren geen nieuwe scope. variabelen die gedefinieerd zijn binnen een block statement blijven in de scope waar ze al in zaten. Block statements zijn `if`, `while`, `switch` en `for`.
Voorbeeld:
```js
if (true) {              // blocks statement if maakt geen nieuwe scope aan. 
    var name = 'Jade';   // name is dus in de global scope
}
console.log(name);       // werkt dus omdat name in de global scope zit
```

## Context
Context lijkt een beetje op scope, maar toch is het anders.
>Scope pertains to the visibility of variables, and context refers to the object to which a function belongs.

De conclusie is dus: context verwijst naar het object waartoe een functie behoort. Wanneer het woordje `this` voorkomt in javascript code weten we dat het over context gaat.

Voorbeeld van context in local scope. In local scope verwijst het woordje `this` ALTIJD naar het window object; oftewel het object met de eigenschappen die betrekking hebben op het huidige DOM-document
```js
console.log(this);      

function logFunction() {
    console.log(this);   // in global scope EN logFunction() is geen property van een object, dus doet het
}
logFunction(); 
```
Voorbeeld in local scope:
```js
class User {
    logName() {
        console.log(this);
    }
}
(new User).logName();    // logs User {}, want (this) verwijst naar een object in de local scope dus gaat over context
```

## In klas behandeld
### Recursion
Recursion moet voldoen aan 2 regels: 
- een call naar zichzelf (dus herhaalt zichzelf)
- end state/condition hebben
> In programming terms a recursive function can be defined as a routine that calls itself directly or indirectly.

voorbeeld recursive function
```js
function recur(data, tries) {a
  if(tries == 10) {
    return data;
  }
  if(!data) {
  data = [];
  }
  data.push(tries);
  return recur(data, tries+1);
}
```
Een goed idee bij recursive functies is uittekenen wat je nou precies wil doen. Dit zorgt voor het overzicht.
![IMG_0947](https://user-images.githubusercontent.com/24520560/75431950-ebb3bb80-594d-11ea-9c9a-b5f6c610bf8e.JPG)

## Huiswerk artikelen
### Chapter 15: Handling Events
Veel programma's werken met user input, dus bijvoorbeeld klikken ('click), met een muis ergens overheen gaan ('mousedown') of iets invullen.   
`.addEventListener()` --> op deze manier koppel je een eventListener aan bijvoorbeeld een object. Er bestaat ook `.removeEventlistener`    
Eventlisteners kan je koppelen aan DOM elementen, op deze manier: `document.querySelector("button")`

- `.stopPropagation()` methode zorgt ervoor dat dat een bepaald event niet uitgevoerd wordt wanneer er iets gebeurt. 
- `.preventDefault()` methode is handig wanneer je er voor wil zorgen dat de standaard/default settings van een bepaald object niet uitgevoerd worden.

Data-help is een handige proportie die meegegeven kan worden aan een DOM element, zodat er iets kan gebeuren wanneer er een eventhandler plaatsvindt.
```js
<p>Name: <input type="text" data-help="Your full name"></p>
<p>Age: <input type="text" data-help="Your age in years"></p>
<p id="help"></p>

<script>
  let help = document.querySelector("#help");
  let fields = document.querySelectorAll("input");
  for (let field of Array.from(fields)) {
    field.addEventListener("focus", event => {
      let text = event.target.getAttribute("data-help");
      help.textContent = text;
    });
    field.addEventListener("blur", event => {
      help.textContent = "";
    });
  }
</script>
```

`setTimeOut()` en `clearTimeOut()` kunnen gerukt worden om een functie te cancellen die anders wel aangeroepen zou worden. 

### Chapter 18: HTTP and Forms
Hypertext Transfer Protocol  
Method="get" en method="post" bij forms. kan je dingen sturen en krijgen van de server.  
De interface waardoor een browser met javascript een HTTP request kan maken heet fetch.

HTTPS is veiliger dan HTTP. 
> HTTPS prevents other people from impersonating the website you are trying to talk to and from snooping on your communication. 

#### Bronnen
- Geeks for Geeks. (2020, 19 februari). Recursive Functions. Geraadpleegd van https://www.geeksforgeeks.org/recursive-functions/  
- Ahmed, H. (2017, 15 februari). Understanding Scope in JavaScript. Geraadpleegd van https://scotch.io/tutorials/understanding-scope-in-javascript#toc-context  
- Chisholm, K. (2018, 28 februari). What is the difference between scope and context in JavaScript. Geraadpleegd van https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/




