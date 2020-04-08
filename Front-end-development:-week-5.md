## In klas behandeld
### Looping
Loops herhalen een x aantal keer een stukje code tussen de accolades. Verschillende soorten loops: 
- **for loop**  
```js
for (i = 0; i < 5; i++) {
  text += "The number is " + i + "<br>";
}
```
- **for..of loop** --> met de 'for of' loop, loop je door de values van de objecten heen  
```js
for (variable of object)
  statement
 ```
- **for.. in loop** --> "The for..in loop provides a simpler way to iterate through the properties of an **object**." Met de 'for in' loop, loop je door de keys van de objecten heen   
``` js
for (variable in object)
  statement
 ```  
- **forEach loop**  
- **while loop** --> handig om te gebruiken voor alleen true en false. dus bijv als je iets uit een database haalt. gaat alleen als ie true is, dus als ie false is wordt ie over geslagen  
``` js
while (i < 10) {
  text += "The number is " + i;
  i++;
}
```
- **do..while loop** --> eerst gaat de uitvoering dus maakt niet uit of ie false is of niet, hij voert hem uit en daarna wordt pas aangegeven hoe vaak dit moet gebeuren  
``` js
do {
   statement(s);
} while( condition );
```

### Progressive enhancement (voorbeeld behandeld in de les, niet alles kunnen meetypen)  
Attribute aanmaken op je html aanmaken voor je js gaat zo: **data-hamburger**. nu heb je dus een hamburger attribute aangemaakt voor in je js
```html
<!-- wat we nou eigenlijk doen is ondanks dat we de list (nav) aan de bovenkant van de pagina in de html zetten, op de pagina index.html krijg je door display flex en order hem toch onderaan de paigna -->
<div class="container">
<a class="hamburger" href='#'>Hamburger menu</a>
<nav>
  <ul>
    <li><a href='#'>item 1</a></li>
    <li><a href='#'>item 2</a></li>
    <li><a href='#'>item 3</a></li>
    <li><a href='#'>item 4</a></li>
  </ul>
</nav>
</div>
```
```css
.container {
  display: flex;
  fles-direction: column:
  max-width: 4-rem;
  margin: 0 auto;
}

nav.js {
  position: fixed;            /* blijft kleven aan de bovenkant, linkt hem aan de viewport */
  top: 0;
  left: 0;
}

.hamburger {
  align-self: flex-start;     /* zorgt ervoor dat ie niet de hele breedte pakt */
}
```
``` js
var hamburger = document.querySelector('[data-hamburger]');
hamburger.addEventListener('click', function(event) {
  event.preventDefault(); //hiermee zorg je ervoor dat de klik niet doet wat in de html is gedeclareerd
  // wat er hier nu verder kan gebeuren is dat er classes worden toegekend aan elementen wanneer er dus geklikt wordt op hamburger. Deze classen kunnen dan ervoor zorgen dat er iets anders gebeurt met bijvoorbeeld transitions etc.
}
```

## Huiswerk javascript concepts

### Hoisting
Hoisting betekent letterlijk takelen of omhoog hijsen. Hosting gaat er om dat declaratie en gebruik op een andere plek kunnen staan in het script.
>In JavaScript, a variable can be declared after it has been used.
In other words; a variable can be used before it has been declared.
```js
x = 5;                                    // 5 wordt toegewezen aan x
elem = document.getElementById("demo");    
elem.innerHTML = x;                      
var x;                                    // x wordt gedeclareerd
```
In principe is hosting in dit voorbeeld niet heel logisch om te doen. Om code overzichtelijk te maken zou het beter opgeschreven kunnen worden als het voorbeeld hieronder. Wel is het allebei goed en gaat het allebei om hosting.
```js
var x;                                    // x wordt gedeclareerd
x = 5;                                    // 5 wordt toegewezen aan x
elem = document.getElementById("demo");    
elem.innerHTML = x;                    
```

### Higher order functions
"A higher-order function is a function that either *takes a function as one of its parameters or *returns another function."  
Dus dat een functie een andere functie returnt. Een outerfunction en een innerfunction komen samen en heten dan een higher order function.  
***Voorbeeld:***
```js
function greaterThan(number) {
  return innerNumber => number . innerNumber;
}

greaterThan10 = greaterThan(10); 
gretertThan20 = greaterThan(20); 
greaterThan10(10);                  // returns true 
greaterThan20(12);                  // returns false

var user = { preverence: 21 }
greaterThan20(user.preverence);     // returns true
// dit kan bijvoorbeeld gebruikt worden voor de dating app

```

### Closures
Closure heeft te maken met scope. Eigenlijk is het vrij simpel: wanneer er een functie wordt aangemaakt wordt er een nieuwe scope gecreëerd voor die functie en that's it. Wanneer je dus een nieuwe functie maakt in een andere functie wordt er weer een andere scope aangemaakt. Let dus goed op de accolade haakjes zodat er geen errors ontstaan!!

>A closure is the combination of a function bundled together (enclosed) with references to its surrounding state (the lexical environment). In other words, a closure gives you access to an outer function’s scope from an inner function. In JavaScript, closures are created every time a function is created, at function creation time.

Als we kijken naar onderstaand voorbeeld: er wordt een functie gemaakt, scope wordt gecreëerd. Daarna nog een functie en een andere scope wordt gecreëerd.
```js
function init() {
  var name = 'Mozilla';                // name is a local variable created by init
  function displayName() {             // displayName() is the inner function, a closure
    alert(name);                       // use variable declared in the parent function
  }
  displayName();
}
init();
```

#### Bronnen  
- Stof in de les behandeld  
- The complete guide to loops in javascript. (2019, 26 februari). Geraadpleegd van https://www.freecodecamp.org/news/the-complete-guide-to-loops-in-javascript-f5e242921d8c/   
- Developer Mozilla. (2020, 30 januari). Loops and iteration. Geraadpleegd van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration#for...in_statement    
- Higher order functions in javascript. (2018, 9 augustus). Geraadpleegd van https://medium.com/@js_tut/higher-order-functions-in-javascript-732dc7a1952d+   
- W3schools. (z.d.). JavaScript Hoisting. Geraadpleegd op 8 april 2020, van https://www.w3schools.com/js/js_hoisting.asp    
- Developer Mozilla. (2020b, 6 maart). Closures. Geraadpleegd van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures