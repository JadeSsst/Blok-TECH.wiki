Process Documentation (Job story designed in Project Tech course)

If you encounter any problems with the development of the component, post an image of the part you are struggling with (visual) and paste your current code solution in the code snippet below. If you did not encounter any problem whatsoever, post your process.




Research Looping and Higher Order functions, document your findings in your Wiki and think about the implementation of these two concepts into your Feature
## Onderzoek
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
### Higher order functions
_Voor onderzoek higher order functions zie week 5_

#### Bronnen
- The complete guide to loops in javascript. (2019, 26 februari). Geraadpleegd van https://www.freecodecamp.org/news/the-complete-guide-to-loops-in-javascript-f5e242921d8c/   
- Developer Mozilla. (2020, 30 januari). Loops and iteration. Geraadpleegd van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration#for...in_statement    