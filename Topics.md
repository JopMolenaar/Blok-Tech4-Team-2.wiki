
## Mila

### 7 - Work on proper error handling
--
Learn about how to handle errors in a Node Project and implement those. There is lots of resources online on error handling in node (error object, try / catch, throw, promises). Look where error-handling is especially usefull in your application (submitting forms for example).

***

Try-catch blokken stelt je in staat om mogelijke fouten af te vangen en ermee om te gaan op een gecontroleerde manier.
Als er zich een fout voordoet binnen de try-blok, wordt de uitvoering van de code in de try-blok gestopt en wordt er overgeschakeld naar de bijbehorende catch-blok. In de catch-blok kun je de fout afhandelen door foutmelding te loggen of een respons naar de client te sturen.
Als er een onverwachte fout optreedt, wordt er een 500-statuscode naar de client gestuurd met een bijbehorende foutmelding.

de volgende foutafhandelingsmechanismen:
1. Try/Catch: De code omhult het potentieel foutgevoelige gedeelte met een try-catch blok. Hierdoor kunnen fouten die optreden in het try block worden opgevangen en afgehandeld in het catch block.

2. Error object: Het vangblok vangt het foutobject op dat als argument wordt doorgegeven. Het error object bevat informatie over de fout, zoals de foutmelding en stack trace.

3. Promises: De code gebruikt async/await syntaxis om met beloften te werken. Het async wordt gebruikt om een asynchrone functie te definiëren en het await wordt gebruikt om de uitvoering te pauzeren en te wachten tot een belofte wordt opgelost of afgewezen. Promises worden gebruikt bij het uitvoeren van asynchrone bewerkingen, zoals het bevragen van de database of het renderen van producten.


4. Throw: De throw statement wordt vaak gebruikt om handmatig aangepaste fouten te gooien. Wanneer niet wordt voldaan aan een specifieke voorwaarde of wanneer zich een uitzonderlijke situatie voordoet, kun je een fout gooien om de normale stroom te onderbreken.

## Jop

### 14 - Implement Unit Testing
--
As your application becomes 'larger' it's common to add an extra testing step. Basically unit testing is checking that a function by itself, separate from everything around, should do what it is intended to do. Mocha (a JavaScript test framework) can be a good starting point.

Een aantal bronnen die ik heb bekeken zijn:
- https://www.youtube.com/watch?v=MLTRHc5dk6s
- https://www.youtube.com/watch?v=xDI2KK2gSgQ

Hierdoor begreep ik meer wat testen inhield en gaf mij een start om mocha te integreren in ons project. 

## Quinesha

### 3 - Implement user authentication with passport.js
--
Passport is authentication middleware for Node. It offers more detailed support for authentication using a username and password but also external login methods like Facebook, Twitter.

