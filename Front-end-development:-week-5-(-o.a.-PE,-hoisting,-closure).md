## In klas behandeld
### Progressive enhancement voorbeeld
Attribute aanmaken op je html aanmaken voor je js gaat zo: **[data-hamburger]**. nu heb je dus een hamburger attribute aangemaakt voor in je js.

Er zijn verschillende manieren om progressive enhancement toe te passen, maar waar het om draait is dat js wat toevoegt aan de html/css. Een voorbeeld hoe dit gedaan kan worden:

``` js
var hamburger = document.querySelector('[data-hamburger]');
hamburger.addEventListener('click', function(event) {
  event.preventDefault(); //hiermee zorg je ervoor dat de klik niet doet wat in de html is gedeclareerd
  // wat er hier nu verder kan gebeuren is dat er classes worden toegekend aan elementen wanneer er dus geklikt wordt op hamburger. Deze classen kunnen dan ervoor zorgen dat er iets anders gebeurt met bijvoorbeeld transitions etc.
}
```

### Progressive enhancement eigen project
In mijn eigen project ben ik bezig geweest met een mijn feature progressive enhanced maken. Dit heb ik gedaan door verschillende classen te togglen wanneer de js aan staat. Wanneer de js aanstaat is mijn feature dus het mooist. Wanneer mijn js uitstaat, werkt mijn feature nog wel naar behoren, alleen ziet het er minder mooi uit. In het voorbeeld hieronder is een klein stukje code te zien van hoe ik mijn feature progressive heb enhanced.

```js
// Const declaration
const filterButton = document.querySelector('button');
const section = document.querySelector('section');

// Adding classes to elements
section.classList.add('away');

// function for 'when button is clicked'
filterButton.addEventListener('click', function() {
  event.preventDefault();
  section.classList.toggle('apear');
});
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

**Oftewel: een closure geeft je toeging tot de scope van een outer function, vanuit een inner function.**

Als we kijken naar onderstaand voorbeeld: er wordt een functie gemaakt, scope wordt gecreëerd. Daarna nog een functie en een andere scope wordt gecreëerd.
```js
function init() {
  var name = 'Mozilla';                // name is een local variable 
  function displayName() {             // displayName() is de inner function, dit is closure 
    alert(name);                       // closure want: toeging vanuit inner function tot een outer function
  }
  displayName();
}
init();
```

#### Bronnen  
- Stof in de les behandeld  
- Higher order functions in javascript. (2018, 9 augustus). Geraadpleegd van https://medium.com/@js_tut/higher-order-functions-in-javascript-732dc7a1952d+   
- W3schools. (z.d.). JavaScript Hoisting. Geraadpleegd op 8 april 2020, van https://www.w3schools.com/js/js_hoisting.asp    
- Developer Mozilla. (2020b, 6 maart). Closures. Geraadpleegd van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures