# Performance
## Quinesha

- Uglify
- lazy loading
- Minimize assets (img/css/js/html)

# Hoe minimize je plaatjes/bestanden?
Het minimizen van plaatjes en bestanden kan op verschillende manieren. Een aantal van deze manieren zijn als volgt: 

## Image Compression
Door het comprimeren van afbeeldingen kan de de grootte van deze files significant verkleinen zonder de kwaliteit van de afbeeldingen te verlagen. Om dit te kunnen doen kan je gebruik maken van verschillende soorten tools of libraries zoals TinyPNG, TinyJPG, ImageOptim of Kraken.io. 

<img src="https://github.com/JopMolenaar/Blok-Tech4-Team-2/assets/113134070/59c2e0f4-b1ff-4b82-ad0e-d0484fc6a4b2" width="20%">
<img src="https://github.com/JopMolenaar/Blok-Tech4-Team-2/assets/113134070/86e9a92a-502d-4bcf-9570-a02e830461b0">
<img src="https://github.com/JopMolenaar/Blok-Tech4-Team-2/assets/113134070/e3276803-351a-492a-bebb-3d5ee1e288eb">

## Image formats
![image](https://github.com/JopMolenaar/Blok-Tech4-Team-2/assets/113134070/1e545594-1b6e-434d-9296-63977467fcda)

Door het kiezen van de juiste formats gebaseerd op content en requirements kan ook helpen met het verminderen van de grootte van je bestanden. Kies bijvoorbeeld voor JPEG bij het gebruik van foto's of complexe afbeeldingen, PNG voor afbeeldingen met transparante delen of infographics en SVG voor vector afbeeldingen.

## How to Uglify

<img src="https://github.com/JopMolenaar/Blok-Tech4-Team-2/assets/113134070/cf8aca32-443a-4305-8aed-b3d5cac9df9b" width="100%">

<br></br>
Er zijn een aantal verschillende manieren om Uglifying toe te passen.
- Minification: Minification houdt in dat onnodige tekens worden verwijderd uit de code, zoals spaties, regelovergangen en opmerkingen. Dit vermindert de bestandsgrootte en maakt de code moeilijker leesbaar. Er zijn verschillende minificatietools beschikbaar voor verschillende programmeertalen, zoals UglifyJS voor JavaScript en Terser voor JavaScript en TypeScript.

- Variabelen hernoemen: Een veelgebruikte techniek is het hernoemen van variabelen, functies en klassen naar kortere en minder betekenisvolle namen. Dit maakt de code moeilijker te volgen en te begrijpen. Het is echter belangrijk om op te merken dat overdreven gebruik van deze techniek de code ononderhoudbaar kan maken.

- Code obfuscation: Dit houdt in dat de code op een manier wordt getransformeerd die het moeilijk maakt om de logica ervan te begrijpen. Technieken zoals het vervangen van betekenisvolle namen door betekenisloze namen, het gebruik van gecodeerde of versleutelde strings en het toevoegen van overmatige controlestructuren kunnen de code moeilijker maken om te reverse-engineeren. Tools zoals Obfuscator voor JavaScript kunnen dit proces automatiseren.

- Function-inlining: Functie-inlining houdt in dat functieaanroepen worden vervangen door de daadwerkelijke code van de functie. Deze techniek vermindert het aantal functieaanroepen en kan de code moeilijker leesbaar maken, vooral bij overmatig gebruik. Het kan echter een negatieve invloed hebben op de onderhoudbaarheid van de code en de bestandsgrootte vergroten.

- Code opsplitsen in meerdere bestanden: Door de code op te splitsen in meerdere bestanden en technieken zoals het samenvoegen (concatenation) of bundelen (bundling) te gebruiken, kan het moeilijker worden om de logische stroom van het programma te begrijpen. Tools zoals webpack voor JavaScript kunnen hierbij helpen.

Hoewel het Uglyfying van code voordelen heeft, er zijn ook nadelen aan verbonden. De code is moeilijker te debuggen, te onderhouden en te begrijpen, zowel voor mensen als voor tools.

## Hoe heb ik Uglyfying toegepast?
Voor ons project heb ik gebruik gemaakt van van UglifyJS, dit is een veelgebruikte tool voor het minimaliseren van JavaScript-bestanden. Het doel van deze tool is om de omvang van JavaScript-bestanden te verkleinen door onnodige tekens, spaties en variabelen te verwijderen, evenals door variabelen van een andere naam te voorzien. Het resultaat is een gecomprimeerde versie van de code.

Het proces van UglifyJS kan worden onderverdeeld in verschillende stappen. Allereerst wordt de JavaScript-code geanalyseerd met behulp van een lexer, die de code opsplitst in afzonderlijke tokens, zoals sleutelwoorden, operators, variabelen en strings.

Vervolgens wordt een Abstract Syntax Tree (AST) gegenereerd. Dit is een hiërarchische weergave van de structuur van de JavaScript-code. Elk element van de code, zoals een functie, variabelendeclaratie of instructie, wordt gerepresenteerd als een "node" in de tree.

Daarna voert UglifyJS verschillende transformaties uit op de AST om de code te optimaliseren. Dit omvat het verwijderen van overbodige witruimte, regelafbrekingen en opmerkingen om de bestandsgrootte te verkleinen. Bovendien worden variabelen en functienamen hernoemd naar kortere namen, vaak bestaande uit letters zoals "a" en "b". Deze techniek staat bekend als "variable mangling" en helpt verder bij het minimaliseren van de bestandsgrootte. 

Expressies worden vereenvoudigd en geoptimaliseerd, bijvoorbeeld door het evalueren van expressies met bekende waarden op compileertijd, het verwijderen van onbereikbare code en het vervangen van variabelen door hun bekende waarden. Bovendien kan UglifyJS kleine functies of codeblokken inline plaatsen om de overhead van functieaanroepen te verminderen.

Nadat deze transformaties zijn toegepast, genereert UglifyJS de geminificeerde JavaScript-code door de geoptimaliseerde AST te doorlopen en om te zetten naar een tekenreeksrepresentatie.

Het gebruik van UglifyJS resulteert in kleinere JavaScript-bestanden, waardoor websites sneller kunnen worden gedownload en betere prestaties kunnen leveren. Het is echter van belang om voorzichtig te zijn bij het toepassen van agressieve optimalisaties, aangezien dit de functionaliteit van de resulterende code kan beïnvloeden. Het is belangrijk om de geminificeerde code grondig te testen om te controleren of deze correct functioneert.

## welke onderdelen uit UglifyJS heb ik gebruikt?
Dit is een breakdown van de opties die ik heb gebruikt:

- `-c` or `--compress`: Enables code compression.
- `-m` or `--mangle`: Enables variable en function naam mangling.
- `-o [output.js]` or `--output [output.js]`: Specificeert de output file naam.

En dit heb ik vervolgens als het volgende command geschreven:
```
uglifyjs server.js -o server.min.js -c -m
```
## Uglify met gulp
Na nog wat extra onderzoek en uitleg over gulp van de mensen die dat als topic hadden bleek dat het handiger was om de server te uglifyen met gulp. Hierdoor blijft de uglified server (ugly.js) up to date zolang gulp deze watched. en hoeft deze niet meer handmatig ge-update te worden. Ik heb dit gedaan met behulp can de volgende gulp task:

```
const uglify = require("gulp-uglify")
const rename = require("gulp-rename")
const argv = require("yargs").argv

gulp.task("server-uglify", function() {
	const compress = argv.c || argv.compress
	const mangle = argv.m || argv.mangle
	const output = argv.o || argv.output || "ugly.js"
  
	return gulp
		.src("server.js")
		.pipe(uglify({ compress, mangle }))
		.pipe(rename(output))
		.pipe(gulp.dest("./"))
		.pipe(livereload())
})
```
Hiermee voer ik dezelfde opties uit als voorheen maar nu doet gulp dit automatisch zodra er iets word veranderd in de "server.js".

## Lazy loading?
Lazy loading is een techniek die wordt gebruikt om het laden of initialiseren van een bron uit te stellen totdat deze daadwerkelijk nodig is. In plaats van alle bronnen direct te laden, wordt het laden ervan uitgesteld totdat de bron specifiek wordt opgevraagd.

Lazy loading wordt vaak gebruikt om de laadtijd van webpagina's of -applicaties te optimaliseren door de initiële paginalaadtijd te verminderen en de algehele prestaties te verbeteren. Het is vooral nuttig bij het werken met grote of een grote hoeveelheid bronnen zoals afbeeldingen, video's of andere mediabestanden.

Het basisidee achter lazy loading is om alleen de inhoud te laden die op dat moment zichtbaar is voor de gebruiker, meestal binnen het zichtbare venster, en het laden van de rest van de inhoud uit te stellen totdat de gebruiker scrolt. Deze aanpak helpt bandbreedte te besparen en versnelt het renderen van de pagina.

Lazy loading kan op verschillende manieren worden geïmplementeerd, in HTML bijvoorbeeld kan op het "img" -element lazy loading worden toegepast via het "loading" attribuut, waarbij je "lazy" kunt specificeren om lazy loading-gedrag te gebruiken. Maar er kan bijvoorbeeld ook gebruik gemaakt worden van een IntersectionObserver die kijkt wat er op dit moment zichtbaar is in het scherm en dit laad zodra het zichtbaar is.

Over het algemeen is lazy loading een optimalisatietechniek die helpt bij het verbeteren van de prestaties en gebruikerservaring van webpagina's of -applicaties door het laden van niet direct nodige bronnen uit te stellen totdat deze wel nodig zijn.

## Hoe heb ik lazyloading geïmplementeerd?
Voor onze applicatie heb ik elke <img> tag de volgende 2 onderdelen gegeven. Een loading, en een class:
```
<img src="images/favicon.ico" alt="" loading="lazy" class="lazy-load"/>
```
De loading zorgt ervoor dat de images pas geladen worden zodra de pagina geladen word. Maar de class zorgt ervoor dat de images pas geladen worden op het moment dat de IntersectionObserver deze in het scherm zit verschijnen. Dit was in ieder geval het doel. Maar omdat alle images worden geladen via dezelfde img tag lijkt het niet te werken. Desalniettemin wil ik wel graag de code laten zien die ik hiervoor heb gebruikt.

```
//lazy loading 
const lazyImages = document.querySelectorAll(".lazy-load")

const lazyLoad = (entries, observer) => {
	entries.forEach(entry => {
		if (entry.isIntersecting) {
			const img = entry.target
			img.src = img.dataset.src
			img.classList.remove("lazy-load")
			observer.unobserve(img)
		}
	})
}

const observer = new IntersectionObserver(lazyLoad)
lazyImages.forEach(image => {
	observer.observe(image)
})
```
In deze code geef ik aan dat lazyImages alle images zijn met de class lazy-load. Dan vervolgens remove ik die class op het moment dat de image geobserveerd word door de IntersectionObserver. Waardoor de image geladen word waarna de observer stopt met het observeren.

## Quinesha's sources
- [TinyPNG](https://tinypng.com/)
- [TinyJPG](https://tinyjpg.com/)
- [imageoptim](https://imageoptim.com/howto.html)
- [npm UglifyJS](https://www.npmjs.com/package/uglify-js)
- [mdn web docs Lazy loading](https://developer.mozilla.org/en-US/docs/Web/Performance/Lazy_loading)
- [mdn web docs Intersection Observer API](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API)
- [ChatGPT](https://chat.openai.com/)

## Arron

### Fonts optimization

Bijna alle moderne websites maken gebruik van aangepaste webfonts. Dit zijn niet-standaard lettertypen die door de browser worden geladen wanneer de website wordt geopend.
Webfonts bieden de mogelijkheid om een betere webervaring te creëren, maar kunnen ook problemen veroorzaken tijdens het laden van de pagina, zoals verborgen tekst, langzame laadtijden en tijdelijke bevriezing van de weergave.

Aangepaste lettertypen hebben zowel voordelen als nadelen. Het kan de vormgeving van de pagina verbeteren, maar het kan ook daarbij ook problemen veroorzaken.

Er zijn drie manieren om fonts in te laden:

1. web safe fonts
2. font-service
3. @font-face

### Web safe fonts
Web safe fonts zijn lettertypen die op de meeste computers en besturingssystemen beschikbaar zijn zonder dat ze apart hoeven te worden gedownload. Ze worden "veilig" genoemd omdat ze er consistent uitzien op verschillende apparaten en browsers. 
Voorbeelden van web safe fonts zijn Arial, Times New Roman en Verdana. Deze lettertypen worden vaak gebruikt op websites omdat ze betrouwbaar zijn en goed werken op verschillende computers en browsers. Ze helpen problemen met het laden van lettertypen te voorkomen en zorgen ervoor dat de tekst op een duidelijke en consistente manier wordt weergegeven.

### Font-service
Een font-service is een online dienst waarmee webdevelopers aangepaste lettertypen kunnen gebruiken die niet standaard beschikbaar zijn op de meeste computers. Je kunt bijvoorbeeld gebruik maken van Google-fonts door een code-snippet van een specifieke font te kopiëren en plaatsen in je eigen stukje code. 

### @font-face
@font-face is een CSS-regel waarmee je aangepaste lettertypen op je website kunt gebruiken. Met @font-face kun je niet-standaard lettertypen laden en gebruiken, zodat je meer creatieve vrijheid hebt bij het vormgeven van je website. De methode heeft een snelle laadtijd, maar het vergt wel meer werk dan de andere twee, omdat @font-face lokaal gehost wordt.

### Optimalisatie technieken

Er zijn een aantal manieren om de laadtijden van een fonts te optimaliseren.
In dit project ga ik gebruik maken van twee manieren:

- font-display
- font-preload


### Font-display

font-display is een CSS-eigenschap waarmee je kunt bepalen hoe lettertypen op een webpagina worden weergegeven tijdens het laden. Het stelt je in staat om te kiezen tussen snelheid en zichtbaarheid van het lettertype.

### font-display: auto: 
De standaardwaarde. Het browsergedrag wordt gevolgd, waarbij het lettertype mogelijk tijdelijk onzichtbaar kan zijn tijdens het laden, maar het biedt een goede balans tussen laadsnelheid en visuele weergave.

### font-display: swap: 
Het browsergedrag wordt gevolgd, maar het lettertype wordt snel vervangen door een fallback-lettertype totdat het gewenste lettertype is geladen. Dit zorgt voor een snelle zichtbare tekst, maar de weergave kan tijdens het laden veranderen.

### font-display: block: 
Het lettertype wordt geblokkeerd totdat het volledig is geladen. Dit zorgt voor een consistente weergave, maar kan de laadtijd van de pagina vertragen.

### font-display: fallback: 
Het lettertype wordt onmiddellijk weergegeven als het beschikbaar is, anders wordt een fallback-lettertype gebruikt. Dit geeft de hoogste prioriteit aan de snelst mogelijke weergave van tekst, zelfs als dit betekent dat het gewenste lettertype niet wordt gebruikt.

Ik ga gebruik maken van het font-display: fallback

```
@font-face {
  font-family: "poppins-bold";
  src: url(../../fonts/Poppins-Bold.woff2);
  font-weight: bolder;
  font-display: fallback; /*aangeven wat de browser moet doen tijdens het laden*/
}

```

### Font-preload

font-preload is een techniek om lettertypen vooraf te laden op een webpagina, voordat ze daadwerkelijk nodig zijn. Het wordt gebruikt om de laadtijd van lettertypen te optimaliseren en ervoor te zorgen dat de tekst op de pagina sneller wordt weergegeven.
Om dit te gebruiken voeg de volgende code aan binnen een <link>

```
<link 
    rel="preload" 
    as="font" 
    href="/my-font.woff2" 
    type="font/woff2" 
    crossorigin="anonymous"
>

```
## sources
- [WP-Rocket](https://wp-rocket.me/blog/guide-web-font-optimization/)
- [Web-dev](https://web.dev/optimize-webfont-loading/)
- [Dev](https://dev.to/danielbellmas/preload-fonts-2jh7)
- [pagespeed](https://pagespeedchecklist.com/optimize-fonts)



## Tool om website performance te testen
PageSpeed Insights