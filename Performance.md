# Performance
## Quinesha

- Uglify
- lazy loading
- Minimize assets (img/css/js/html)

# Hoe minimize je plaatjes/bestanden?
Het minimizen van plaatjes en bestanden kan op verschillende manieren. Een aantal van deze manieren zijn als volgt: 

## Image Compression: Door het comprimeren van afbeeldingen kan de de grootte van deze files significant verkleinen zonder de kwaliteit van de afbeeldingen te verlagen. Om dit te kunnen doen kan je gebruik maken van verschillende soorten tools of libraries zoals TinyPNG, TinyJPG, ImageOptim of Kraken.io. 

## Image formats: Door het kiezen van de juiste formats gebaseerd op content en requirements kan ook helpen met het verminderen van de grootte van je bestanden. Kies bijvoorbeeld voor JPEG bij het gebruik van foto's of complexe afbeeldingen, PNG voor afbeeldingen met transparante delen of infographics en SVG voor vector afbeeldingen.

## Wat is uglify?
Uglify werkt doormiddel van UglifyJS, dit is een veelgebruikte tool voor het minimaliseren van JavaScript-bestanden. Het doel van deze tool is om de omvang van JavaScript-bestanden te verkleinen door onnodige tekens, spaties en variabelen te verwijderen, evenals door variabelen van een andere naam te voorzien. Het resultaat is een gecomprimeerde versie van de code.

Het proces van UglifyJS kan worden onderverdeeld in verschillende stappen. Allereerst wordt de JavaScript-code geanalyseerd met behulp van een lexer, die de code opsplitst in afzonderlijke tokens, zoals sleutelwoorden, operators, variabelen en strings.

Vervolgens wordt een Abstract Syntax Tree (AST) gegenereerd. Dit is een hiërarchische weergave van de structuur van de JavaScript-code. Elk element van de code, zoals een functie, variabelendeclaratie of instructie, wordt gerepresenteerd als een "node" in de tree.

Daarna voert UglifyJS verschillende transformaties uit op de AST om de code te optimaliseren. Dit omvat het verwijderen van overbodige witruimte, regelafbrekingen en opmerkingen om de bestandsgrootte te verkleinen. Bovendien worden variabelen en functienamen hernoemd naar kortere namen, vaak bestaande uit letters zoals "a" en "b". Deze techniek staat bekend als "variable mangling" en helpt verder bij het minimaliseren van de bestandsgrootte. 

Expressies worden vereenvoudigd en geoptimaliseerd, bijvoorbeeld door het evalueren van expressies met bekende waarden op compileertijd, het verwijderen van onbereikbare code en het vervangen van variabelen door hun bekende waarden. Bovendien kan UglifyJS kleine functies of codeblokken inline plaatsen om de overhead van functieaanroepen te verminderen.

Nadat deze transformaties zijn toegepast, genereert UglifyJS de geminificeerde JavaScript-code door de geoptimaliseerde AST te doorlopen en om te zetten naar een tekenreeksrepresentatie.

Het gebruik van UglifyJS resulteert in kleinere JavaScript-bestanden, waardoor websites sneller kunnen worden gedownload en betere prestaties kunnen leveren. Het is echter van belang om voorzichtig te zijn bij het toepassen van agressieve optimalisaties, aangezien dit de functionaliteit van de resulterende code kan beïnvloeden. Het wordt aanbevolen om de geminificeerde code grondig te testen om te controleren of deze correct functioneert zoals verwacht.

## Wat is lazy loading?
Lazy loading is een techniek die wordt gebruikt om het laden of initialiseren van een bron uit te stellen totdat deze daadwerkelijk nodig is. In plaats van alle bronnen direct te laden, wordt het laden ervan uitgesteld totdat de bron specifiek wordt opgevraagd.

Lazy loading wordt vaak gebruikt om de laadtijd van webpagina's of -applicaties te optimaliseren door de initiële paginalaadtijd te verminderen en de algehele prestaties te verbeteren. Het is vooral nuttig bij het werken met grote of een grote hoeveelheid bronnen zoals afbeeldingen, video's of andere mediabestanden.

Het basisidee achter lazy loading is om alleen de inhoud te laden die op dat moment zichtbaar is voor de gebruiker, meestal binnen het zichtbare venster, en het laden van de rest van de inhoud uit te stellen totdat de gebruiker scrolt. Deze aanpak helpt bandbreedte te besparen en versnelt het renderen van de pagina.

Lazy loading kan op verschillende manieren worden geïmplementeerd, in HTML bijvoorbeeld kan op het "img" -element lazy loading worden toegepast via het "loading" attribuut, waarbij je "lazy" kunt specificeren om lazy loading-gedrag te gebruiken.

Over het algemeen is lazy loading een optimalisatietechniek die helpt bij het verbeteren van de prestaties en gebruikerservaring van webpagina's of -applicaties door het laden van niet direct nodige bronnen uit te stellen totdat deze wel nodig zijn.

## Arron
- Minify requests (img/css/js/html)
- Remove "render-blocking" resources
- Use cashing appropriately 
- Compress assets (gzip)


## Tool om website performance te testen
PageSpeed Insights

## Tool om images te comprimeren
Tinyjpg