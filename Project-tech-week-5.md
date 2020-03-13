## Restore/rollback changes in git
Het is mogelijk om als je iets gecommit hebt en dit niet de bedoeling was, dit terug te draaien.  
- git stash: dan krijg je te zien waar in welke branche je iets opslaat   
- git checkout: uitchecken van je huidige branch  
- git checkout + naam van file: kan je dan de aanpassing terugdraaien  
- git stash apply:   
- git revert (commit-id): 'go to' commando om changes ongedaan te maken. eerst deze proberen

Wanneer je op je eigen branch zit, dus niet master oud en je wil iets terugdraaien:  
- git reset --soft(commit-id): dit herschrijft je git geschiedenis. Alleen handig als je individueel werkt!! want als je met meerdere mensen op een branch werkt overschrijf je geheid code van andere teamleden

## Git(hub) flow
Manieren om samen te werken met een groepje aan een project.  

**GITHUB FLOW**
- Masterbranch is de brand waar de definitieve versie op staat: deze site is te zien. Belangrijk dat de master brance schoon is  
- Develop branch is een extra branch, nieuwe branch die je hebt gestart vanaf master branch. Deze branch ga je gebruiken als startpunt om je eigen branches te starten  
- feature branches: extra branches die je start vanaf de develop branch om bepaalde dingen te ontwerpen. Als een branch (oftewel onderdeel), klaar is, 'stop' je die in de develop branch met 'merch'  
- release branch: use a release branch to isolate and stabilize the release. Zodat je voordat je echt gaat committen naar de masterbranch even nog een soort checkups doen.  

_Voorbeeld van de beginstappen:_

![IMG_6614](https://user-images.githubusercontent.com/24520560/76607057-99f55e80-6513-11ea-8b9f-fa2fd9477932.jpg)

**GIT FLOW**
- master branch: dit is de enige 'aller belangrijkste' branch die er is  
- feature branches, hier worden 

_Bron handig filpje: the gifflow workflow - in less than 5 mins (youtube)_
