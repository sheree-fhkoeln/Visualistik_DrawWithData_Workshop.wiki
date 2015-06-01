##Phase 3 - Bar Charts als SVG
Im Folgenden sollen BarCharts als SVG erzeugt werden. Dazu wird zunächst ein SVG-Element definiert: siehe [[Phase 2 - SVG erzeugen|Handout-Phase-2#svg-erzeugen]]

Anschließend werden dem SVG `<rect>`-Elemente hinzugefügt. Zu beachten ist, dass nun die x- und y-Positionen berücksichtigt werden müssen. Zunächst werden alle Balken ausgehend von der Stelle `P(0,0)` für die x- und y-Achsen positioniert. Dies führt zunächst zu einer Überlappung der Balken, sodass demnach nur ein Balken ersichtlich ist: 
```javascript
   .attr("x", 0)
   .attr("y", 0)
```

Um alle Balken darzustellen und Überlappungen zu vermeiden, wird die x-Position flexibel angepasst. Hier wird erneut der Index `i` verwendet, sodass jeder weitere Balken jeweils an der Stelle x steht, welches im Verhältnis der Breite zur jeweiligen Anzahl der Daten im Datensatz steht.
```javascript
 .attr("x", function (d, i) {
        return (i * (width / dataset.length));
    })
```

Anschließend soll die Balkenbreite an die Grenzen des SVG angepasst werden. Die Breite wird nun als Fraktion der Breite des SVG's mit der Anzahl der Datenpunkte gesetzt, wobei ein bestimmter Padding-Wert abgezogen wird, um die Balken voneinander zu separieren.
```javascript
.attr("width", function (d) { 
        return (width / dataset.length) - barpadding;
    })
```

Das Balkendiagramm soll nun in formal korrekter Form dargestellt werden, sodass die Grundlinie der Balken der Grundlinie des SVG's entspricht. Dazu wird die y-Position angepasst, indem diese in das Verhältnis der Höhe der SVG und dem jeweiligen Wert der Daten gesetzt wird.
```javascript
 .attr("y", function (d) {
        return height - d;
    })
```
**optional: andere Schreibweise** <br>
Attribute können auch in einem Array zusammengefasst werden:
```javascript
   .attr({
        x: function(d, i) { return i * (w / dataset.length); },
        y: function(d) { return h - (d * 4); },
        width: w / dataset.length - barPadding,
        height: function(d) { return d * 4; },
        fill: function(d) { return "rgb(0, 0, " + (d * 10) + ")"; }
   });
```

###Farbverlauf
Mit Hilfe von `attr()` oder auch `style()` kann Farbe hinzugefügt werden. Dies wird meist verwendet, um den Balken eine zusätzliche Qualität zu verleihen, indem die Farbe die jeweiligen Werte repräsentieren und somit eine Enkodierung auslösen. Auf diese Weise hat man in zweierlei Hinsicht eine Repräsentation der Daten: durch die Höhe und die Farbe der Balken.
```javascript
.style("fill", function(d) {
    return "rgb(0, 0, " + (d * 10) + ")";
});
```
Hier erhält man eine Vorstellung davon wie Daten in Farbe übersetzt werden. Der Blau-Anteil wird ausgedrückt durch `d * 10`. Hierbei ist zu beachten, dass der Maximalwert für einen Farbteil bei 255 liegt.

###Labels
In vielen Fällen ist es sinnvoll die Daten zusätzlich textuell zu visualisieren. Dies erreicht man durch ein `text`-Element, welches ein Label darstellen soll. Der Inhalt des Textes ist der Wert der Daten. Dieser Text muss dementsprechend an den jeweiligen Balken platziert werden. 
```javascript 
    .text(function (d) {
        return d;
    })
    .attr("x", function (d, i) {
        return (i * (width / dataset.length) + (barWidth / 2));
    })
    .attr("y", function (d) {
        return height - d + 14;
    })
```
Durch `attr()` kann die Schriftart und -größe definiert werden.