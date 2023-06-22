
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

- Traversy Media. (2017, November 15). Intro To JavaScript Unit Testing With Mocha JS & ChaiVideo]. YouTube. https://www.youtube.com/watch?v=MLTRHc5dk6s

- MammothInteractive. (2018, September 17).Simple Node.js Unit Testing with Mocha [Video]. YouTube. https://www.youtube.com/watch?v=xDI2KK2gSgQ

Hierdoor begreep ik meer wat testen inhield en gaf mij een start om mocha te integreren in ons project. Het toevoegen van mocha heb ik gedaan door eerst een mapje met een punt aan te maken met daarin een test bestand, het leek mij niet dat dat in de repo zou moeten staan. In dat mapje ben ik gaan oefenen met mocha door een tutorial te volgen. Met mocha kan je functies testen, daarvoor moet je eerst assert requireen door: 
```js 
const assert = require("assert")

```
te typen. Hiermee kan je de assert package gebruiken voor assertions (beweringen/verklaringen). Daarna kan je functies testen op hun uitkomst doormiddel van ```describe``` , ```it``` en ```assert``` zoals dit: 
```js

describe("Test", () => {
    describe("Multiply", () => {
        it("should be 15 when 3 x 5", () => {
            const result = 5 * 3
            assert.equal(result, 15)
        })
    })

    describe("Divide", () => {
        it("should not be 3 when 15 : 5", () => {
            const value = 3
            const result = 15 / 5
            assert.notEqual(result, value)
        })
    })
})

```
Deze test geeft dit in de terminal:
 
<img width="439" alt="Screenshot 2023-06-22 at 21 40 46" src="https://github.com/JopMolenaar/Blok-Tech4-Team-2/assets/112875494/33fcde55-937b-4fb4-a8b8-fe107131a940">

Dit kan je ook doen met grotere functies. Het doel van het testen met mocha is dat je uiteindelijk weet of je functie goed werkt of niet, als je functie niet goed werkt dan moet je of de test aanpassen of de functie. 



## Quinesha

### 3 - Implement user authentication with passport.js
--
Passport is authentication middleware for Node. It offers more detailed support for authentication using a username and password but also external login methods like Facebook, Twitter.

### Wat is passport.js?
Passport.js is een tool voor Node.js-applicaties waarmee je gemakkelijk gebruikersauthenticatie kunt implementeren. Het neemt veel van de complexiteit weg die komt kijken bij het toevoegen van inloggen, registreren en sessiebeheer.

Wat handig is aan Passport.js, is dat het je verschillende opties geeft voor authenticatie. Je kunt kiezen voor lokale authenticatie met gebruikersnamen en wachtwoorden, maar ook voor externe authenticatie via platforms zoals Google, Facebook of Twitter. Hierdoor kan je de strategie kiezen die het beste bij jouw applicatie past. Een ander voordeel is dat Passport.js gemakkelijk te integreren is. Het werkt goed samen met verschillende frameworks en tools die je mogelijk al gebruikt.

Verder kun je met Passport.js ook plug-ins toevoegen om de authenticatie aan te passen aan jouw specifieke behoeften. Zo kun je bijvoorbeeld aangepaste authenticatielogica implementeren of integreren met andere externe services.

Kortom, Passport.js maakt het toevoegen van gebruikersauthenticatie aan Node.js-applicaties een stuk eenvoudiger. Het biedt verschillende strategieën, is redelijk makkelijk te integreren en kan worden aangepast aan jouw persoonlijke voorkeuren. Met Passport.js kan je snel en efficiënt een betrouwbare en veilige gebruikersauthenticatie implementeren.

### Hoe heb ik passport.js gebruikt?
Binnen onze applicatie heb ik passport.js gebruikt om de gebruiker de mogelijkheid te geven om met google in te loggen. hierdoor kunnen zij de sign up stap overslaan en gelijk een account creëren doormiddel van het gebruikt van de account informatie van hun al bestaande google account. 

<img width="473" alt="image" src="https://github.com/JopMolenaar/Blok-Tech4-Team-2/assets/113134070/44933a99-5dd3-4be8-9d7e-c13839dd0b19">

## Mijn passport code
```
const GoogleStrategy = require("passport-google-oauth20").Strategy

// Configure Passport to use the Google strategy
passport.use(
	new GoogleStrategy(
		{
			clientID: GOOGLE_CLIENT_ID,
			clientSecret: GOOGLE_CLIENT_SECRET,
			callbackURL: "/auth/google/callback",
		},
		async (accessToken, refreshToken, profile, done) => {
			try {
				// Check if the user already exists in the database
				let user = await User.findOne({ googleId: profile.id })

				if (user) {
					// User already exists, return it
					done(null, user)
				} else {
					// Create a new user in the database
					user = await User.create({
						googleId: profile.id,
						name: profile.displayName,
						email: profile.emails[0].value,
					})

					// Return the newly created user
					done(null, user)
				}
			} catch (err) {
				done(err, null)
			}
		}
	)
)

// Initialize Passport and session
app.use(passport.initialize())
app.use(passport.session())

// Serialize and deserialize user
passport.serializeUser((user, done) => {
	// Serialize the user object to store in the session
	done(null, user.id)
})

// Deserialize user using async/await
passport.deserializeUser(async (id, done) => {
	try {
		// Deserialize the user object from the session
		const user = await User.findById(id)
		done(null, user)
	} catch (err) {
		done(err, null)
	}
})

// Google authentication route
app.get("/auth/google", passport.authenticate("google", { scope: ["profile", "email"] }))

// Google authentication callback route
app.get("/auth/google/callback", passport.authenticate("google", { failureRedirect: "/login" }), (req, res) => {
	// Authentication succeeded, redirect to the desired page
	res.redirect("/products")
})
```

### Quinesha's Recources:
- https://www.passportjs.org/
- [Tutorial by Coding Shiksha](https://youtu.be/uA1VO_E8tXM)
- [Totorial by Web Dev Simplified](https://www.youtube.com/watch?v=-RCnNyD0L-s&t=599s)
- [Google API](https://developers.google.com/identity/protocols/oauth2)
- [ChatGPT](https://chat.openai.com/)

