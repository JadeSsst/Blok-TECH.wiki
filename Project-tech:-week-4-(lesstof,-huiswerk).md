## Coding standards

code quality: wat is slechte code? 
- complex, onlogisch, rommeltje, werkt niet  
- denk aan witregels en consistentie!

Waarom is goede code belangrijk?
- makkelijk te debuggen voor andere developers  
- tijdbesparend voor als je er verder op wil werken  

## Linters
Lint, or a linter, is tool that analyzes source code to flag programming errors, bugs, stylistic errors, and suspicious constructs

Linting is the process of checking the source code for **programmatic** as well as **stylistic** errors. 

_Voorbeeld_: linting zorgt ervoor dat onderstaande allebei werken, maar met semicolon is het netter en handiger. Want js plaatst overal op een lijn een semicolon achter als js er geen ziet. Soms is dat niet handig als je bijv een andere style hanteert. 
```js
var foo = 'string';
var foo = 'string'
```
#### Linting research
- Linting is the process of running a program that will analyse code for potential errors  
- Lint was the name of a program that would go through your C code and identify problems before you compiled, linked, and ran it. It was a static checker, much like FindBugs today for Java.  
- LINTING SCHEELT TIJD

Stylistic errors =   
Syntax error = verkeerd opgeschreven hoe een bijvoorbeeld een bepaald element werkt. haakjes vergeten, spelfout, etc.

**.editorconfig** is ook een helper, maar die doet achter de schermen ook al dingen. Voor formatting van je files. Zoals vermeld wordt op hun website _'EditorConfig helps maintain consistent coding styles for multiple developers working on the same project across various editors'_. EditorConfig is dus een file format.  
**.eslintignore** werkt hetzelfde als gitignore    
**.eslintrc.json**  

RULES voorbeelden     
- "no-multiple-empty-lines": "error"; ("warn" kan ook)   
- "brace-style": "error"; ("warn" kan ook)  
- "max-depth": ["error", 3]; ("warn" kan ook)  

## Extensions
Er zijn verschillende plugins die je kan downloaden om je editor (Atom) te stylen. Ook kleuren thema's en andere dingen om te customizen. Bij Atom en dan preferences. 
De extensies die ik geïnstalleerd heb zijn:  
- atom-clock -> Display a customizable clock in the status bar, geinstalleerd met de command $ apm install atom-clock  
- teletype -> An Atom package that lets developers share their workspace with team members and collaborate on code in real time. Dit leek mij handig voor misschien een keer in de toekomst. Een soort google drive gedeelde workspace idee. $ apm install teletype

## MOSCOW
In mijn moscow lijst heb ik de 4 belangrijke functionaliteiten gezet. Dit zijn de sliders, de buttons, hoe de filteroptie wordt weergegeven en er moet een resultaten pagina zijn. De must haves en de should haves komen voor in mijn feature, de could haves en would haves komen alleen voor in de feature als hier nog tijd voor gaat zijn.

![MOSCOW](https://user-images.githubusercontent.com/24520560/77078885-7e002a00-69f7-11ea-99f2-1d22d084b3aa.jpg)


