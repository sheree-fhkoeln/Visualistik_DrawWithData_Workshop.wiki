## Phase 2 - Erzeugung von SVG's 
### SVG erzeugen
Zur Erinnerung: SVG ist die Abkürzung für **scalable vector graphics**. <br>
Alle Eigenschaften einer SVG werden als Attribute definiert. So werden sie wie folgt mit Eigenschaft-/Werte-Paaren initialisiert: `<element property="value"></element>`<br> <br>
Im Rahmen des D3-Frameworks können SVG's auch wie HTML Elemente mit `append()` und `attr()` generiert werden. (siehe [[Phase 1 |Handout-Phase-1]]) <br>
Zunächst muss eine SVG erzeugt werden: 
```javascript
d3.select("body").append("svg");
```
Das SVG-Objekt erfordert eine Breite und eine Höhe, welche die darzustellende Fläche beschränkt. Diese Attribute werden dem `<svg>`-Element wie folgt zugeordnet:
```javascript
var svg = d3.select("body")
            .append("svg")
            .attr("width", 500)
            .attr("height", 50);
```

### Circles
Nun soll dem zuvor erstellten `<svg>`-Element ein Kreis hinzugefügt werden. Dies funktioniert wie gehabt mit der Funktion `append()`. Zu bedenken ist, wie sich ein Kreis definiert. Er wird definiert durch seinen Radius und den Mittelpunkt des Kreises. Diese Attribute müssen dem Kreis hinzugefügt werden. Zwingend erforderlich ist der Radius. Lässt man die Angabe des Mittelpunktes weg, so platziert sich der Kreis im Ursprung des `<svg>`-Elementes bei dem Punkt `P(0, 0)`. Demzufolge ist es sinnvoll einen Kreis bewusst unter Angabe der Position zu platzieren. Die HTML-Syntax für einen Kreis lautet wie folgt:
```html
<circle cx="0" cy="0" r="20"></circle>
```
Entsprechend sieht die JavaScript-Implementierung folgendermaßen aus:
```javascript
svg.append("circle")    
.attr("cx", "0")    
.attr("cy", "0")    
.attr("r", "20");
```
Weitere Attribute für einen Kreis sind: fill, stroke und stroke-width (http://www.w3.org/TR/SVG/shapes.html#CircleElement). 

###Anbindung von Daten
Die Anbindung von externen Daten erfolgt wie in [[Phase 1 |Handout-Phase-1]] mit den Methoden `selectAll()`, `data()` und `enter()`. Auch in diesem Fall kann mit den Werten des Arrays interagiert werden. Sie können für die Positionierung und die Festlegung des Radius herangezogen werden.
```javascript
var dataarray = [20, 40, 60, 80, 100];
```

Am Beispiel der Positionierung der Kreise entlang der x-Achse wird nun gezeigt, wie auf einzelne Daten des Datenarrays zugegriffen werden kann.
Fig 2.1. zeigt die verschiedenen Attribute des Kreises. `r` steht hier für den Radius, `d` für den Durchmesser und das `X` bezeichnet den Mittelpunkt des Kreises.

<figure>
  <img src="https://dl.dropboxusercontent.com/u/46521033/VI%20-%20Github/svg_circle.png" alt="Attributzuordnung innerhalb eines Kreises" width="60%" /><br />
  <figcaption>Fig 2.1. - Attributzuordnung innerhalb eines Kreises</figcaption>
</figure>
<br /> 

```javascript
var radius = 20;
...
.attr("cx", function(d, i) {
    var dataValue = d;
    var dataIndex = i;
    var diameter = 2 * radius;
    var positionX = radius + ( i * diameter);
    return positionX; 
}
```
Bei diesem Funktionsaufruf ist die Parameterliste interessant. Der Parameter `d` steht für den aktuellen Wert an der aktuellen Position im Array und der Parameter `i` für den aktuellen Index. Im Falle der Positionierung, die in Fig 2.1. angedeutet ist, befindet sich der Mittelpunkt des 
* 1. Kreis bei `0 + radius`
* 2. Kreis bei `0 + ( 1 * Durchmesser ) + radius`
* 3. Kreis bei `0 + ( 2 * Durchmesser ) + radius`
* ...

Daraus lässt sich erkennen, dass die Position des aktuellen Kreises vom eigenen Radius abhängt und von der Anzahl der vorangegangenen Kreise. Letzteres lässt sich auf den Index reduzieren. Demzufolge ergibt sich der Algorithmus: `radius + ( i * Durchmesser )`. 
Folglich ergeben sich für das o. a. Beispiel folgende Werte:
```javascript
20 + (0 * 40)   //Returns 20
20 + (1 * 40)   //Returns 60
20 + (2 * 40)   //Returns 100
20 + (3 * 40)   //Returns 140
20 + (4 * 40)   //Returns 180 
...
``` 