Hier werden die verwendeten Technologien vorgestellt.

## Grundsätzliches
Es wird die [Middleman](http://middlemanapp.com/) Bibliothek verwendet. Diese bietet viele Vorteile für statische Seiten. Mehr Informationen auf der Seite der Bibliothek.

Verwendet werden außerdem
- haml statt pures html
- coffeescript statt pures javascript
- sass statt pures css

## Stylesheet Bibliotheken
[Bourbon](http://bourbon.io/) - a Sass Mixin Library  
[Neat](http://neat.bourbon.io/) - Grid Library  
[Bitters](http://bitters.bourbon.io) - Predefined Styles for Bourbon  

## Javascript Bibliotheken
- d3
- underscore
- queue-async
- jquery 

## Dependencies
Für Dependencies wird [Bower](http://bower.io) verwendet.  
``bower install`` zum auflösen der Dependencies.  
Wird über sprockets eingebunden. Definiert in der ``config.rb`` Zeile 74
