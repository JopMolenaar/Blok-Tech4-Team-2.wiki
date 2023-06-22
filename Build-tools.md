# Bundle CSS: (Mila)

### Parcel
Met Parcel kun je verschillende CSS-bestanden importeren en ze bundelen tot één bestand dat efficiënt kan worden geladen door een webbrowser. Het biedt ook opties voor het optimaliseren van CSS-code, zoals het verwijderen van ongebruikte stijlen en het verkleinen van de bestandsgrootte.

### Gulp 
kan worden gebruikt als een CSS-bundler. Met Gulp kun je CSS-bestanden samenvoegen, compileren en optimaliseren als onderdeel van je buildproces. Je kan css gebruiken voor:
Samenvoegen, Compileren, Minifyen en optimaliseren

### webpack
webpack kan worden gebruikt als een CSS-bundle, maar wordt voornamelijk met js gebruikt. Webpack kan gebruikt worden voor:
Laden van CSS-bestanden (loaders), Optimalisatie en minificatie Modulebundeling

***

### Complexiteit
Parcel is eenvoudig en gemakkelijk te gebruiken zonder veel configuratie. Parcel is een zero-configuration bundler die automatisch de meeste taken voor je afhandelt.

### Flexibiliteit
Gulp biedt een grote flexibiliteit en aanpasbaarheid vanwege het brede scala aan plug-ins en configuratie mogelijkheden. Gulp is goed om gedetailleerd te kunt aanpassen.

### Geavanceerde mogelijkheden
Voor code splitting, lazy loading of hot module replacement, dan is webpack wellicht de beste keuze. Webpack is krachtig en biedt een uitgebreide set aan mogelijkheden voor het optimaliseren en bundelen van CSS en JavaScript.

***
### Gekozen
Ik heb Gulp gekozen omdat het flexibel is en kan worden aangepast aan mijn manier van werken. Met Gulp kan ik specifieke taken uitvoeren, zoals het omzetten van Sass naar CSS, het verkleinen van CSS-bestanden en het combineren van JavaScript-bestanden.

Gulp heeft veel extra functies die beschikbaar zijn via plug-ins, en er is een actieve gemeenschap van ontwikkelaars die ondersteuning biedt en nuttige informatie deelt.

Kortom, ik heb Gulp gekozen vanwege de flexibiliteit en de mogelijkheid om mijn ontwikkelingsproces aan te passen, met hulp van andere ontwikkelaars in de gemeenschap.Ook had een van de andere teamleden hiervoor gekozen daarom heb ik besloten om mijn deel hier aan toevoegen inplaats van verschillende bundlers. Ik heb gekozen om deze 3 onderdelen te verwerken=

**gulp-autoprefixer:** Deze plug-in is essentieel om ervoor te zorgen dat je CSS-regels correct werken in verschillende webbrowsers. Met behulp van automatische vendor-prefixes worden specifieke CSS-eigenschappen toegevoegd aan je stijlen. Hierdoor worden compatibiliteitsproblemen tussen browsers voorkomen en krijg je een consistente weergave van je webpagina.

<img width="343" alt="Schermafbeelding 2023-06-22 om 23 07 11" src="https://github.com/JopMolenaar/Blok-Tech4-Team-2/assets/92277795/1f776858-d226-4067-954a-cdf45759ced1">

**gulp-clean-css:** Deze plug-in biedt optimalisatie voor je CSS-bestanden door ze te minimaliseren en te comprimeren. Dit leidt tot een aanzienlijke verkleining van de bestandsgrootte, wat op zijn beurt de laadtijd van je webpagina verbetert. Door overbodige opmaak te verwijderen en de CSS-code te optimaliseren, wordt de efficiëntie van je website verhoogd.

**gulp-livereload:** Met behulp van de gulp-livereload-plug-in en de bijbehorende LiveReload-browserextensie kun je wijzigingen in je CSS-bestanden direct in de browser zien, zonder handmatig de pagina te vernieuwen. Zodra je wijzigingen opslaat, wordt automatisch de webpagina herladen, waardoor je onmiddellijk het resultaat kunt zien en je ontwikkelingsproces versnelt.


***

### Bronnen

* CSS. (z.d.). https://parceljs.org/languages/css/#:~:text=Parcel%20includes%20equivalents%20of%20autoprefixer,not%20need%20PostCSS%20at%20all.
* Kanevsky, A. (2016). Gulp: A Web Developer’s Secret Weapon for Maximizing Site Speed. Toptal Engineering Blog. https://www.toptal.com/javascript/optimize-js-and-css-with-gulp
* Bundling CSS with webpack Loaders. (z.d.). https://www.learnhowtoprogram.com/intermediate-javascript/test-driven-development-and-environments-with-javascript/bundling-css-with-webpack-loaders#:~:text=The%20loaders%20will%20actually%20transform,so%20webpack%20can%20bundle%20it.
* Gulp. (2022, August 14). DEV Community. https://dev.to/t/gulp
# Bundle JS:

### Rollup

Some key features of Rollup are:
- Helps application optimizations.
- Supports tree-shaking and scope-hoisting.
- The main goal is to bundle ES modules together and optimize the bundle.
- Offers more elasticity.


# Task runner (gulp, grunt of iets anders) - Jop:
## Wat is een task runner? 
Een task runner kan bepaalde taken zoals het brengen van scss naar css, het minifyen en het lelijk maken van files en nog meer, automatiseren. Er zijn een aantal verschillende taskrunners namelijk onderandere Gulp, Grunt, en Bower. Bower is handig voor het managen van de client-side libraries en Gulp en Grunt zijn vooral voor het automatiseren van de workflow. Gulp is wel sneller dan Grunt en ik ben al een keer in aanraking gekomen met Gulp op stage, hierdoor kies ik ervoor om Gulp in ons project te verwerken. 

Dit is uiteindelijk gelukt na wat trial and error en het proberen te begrijpen. Ik begrijp het nu en het ziet er al iets overzichtelijker uit. Ik ben gestart met alleen het converten van scss naar css maar met gulp kan je nog veel meer automatiseren zoals minifyen en uglifyen van de css files, maar ook script files en nog meer. 

### Bronnen: 
Stack Overflow. (2016, January 2). What are the differences between Grunt, Gulp.js, and Bower? Why/when to use them? https://stackoverflow.com/questions/34287542/what-are-the-differences-between-grunt-gulp-js-and-bower-why-when-to-use-them

Matskas, C. (2017, January 2). Setting up a Gulp task with Visual Studio Code. cmatskas. https://cmatskas.com/setting-up-a-gulp-task-with-visual-studio-code/#:~:text=Open%20the%20Node.,This%20command%20installs%20Gulp%20globally.

KeyCDN. (2017, February 28). Gulp vs Grunt: What's the difference and which is better? https://www.keycdn.com/blog/gulp-vs-grunt#:~:text=Gulp%20vs%20Grunt%3A%20Speed&text=The%20reason%20for%20Gulp's%20current,one%20task%20at%20a%20time.

[freeCodeCamp.org](https://www.youtube.com/@freecodecamp). (2017, February 28). Simple Node.js Unit Testing with Mocha. YouTube. https://www.youtube.com/watch?v=LYbt50dhTko

Gulp.js. (n.d.). Gulp.js. https://gulpjs.com/
