## Proces Documentatie 
Allereerst werd in de les verteld dat het noodzakelijk is om termen in de html/css/js in het engels te doen. Dit zodat de code makkelijk te lezen is voor iedereen in plaats van voor alleen nederlanders. 

Wat heb ik gedaan de afgelopen week?
- Mijn feature omgebouwd zodat de termen en layout in het engels zijn
- Mijn html duidelijker herschreven. Zo werkte ik eerst met een `<button>` bij het invoeren van de filter, maar na wat onderzoek kwam ik er achter dat ik dit moest ombouwen naar `<input type='radio'>`. De styling werd daardoor wat moeilijker maar uiteindelijk is het me gelukt.  
- Door het opschonen van mijn html raakte ik wat classes en id's kwijt omdat dit 'mooier' is, maar dit resulteerde wel in dat ik nog eens goed naar mijn css moest gaan kijken om ervoor te zorgen dat alles bleek werken. 
- Ik heb onderzoek gedaan naar hoe ik met javascript mijn sliders kon laten werken. Vooralsnog had ik deze wel werkend maar niet dat ze ook 'live' de waardes aan gaven. Dit wil ik gaan maken met javascript.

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

Ik weet nog niet precies hoe ik looping ga gebruiken in mijn filter functie. Dit vind ik lastig om te bedenken omdat het volgens mij niet nodig is om een loop te hebben in een filter functie.
 
### Higher order functions
_Voor onderzoek higher order functions zie week 5_

#### Bronnen
- The complete guide to loops in javascript. (2019, 26 februari). Geraadpleegd van https://www.freecodecamp.org/news/the-complete-guide-to-loops-in-javascript-f5e242921d8c/   
- Developer Mozilla. (2020, 30 januari). Loops and iteration. Geraadpleegd van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration#for...in_statement    