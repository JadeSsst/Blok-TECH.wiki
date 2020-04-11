## Scope
## Context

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



