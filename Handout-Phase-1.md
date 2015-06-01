## Phase 1 - Einfaches Balkendiagramm

Ein einfaches Balkendiagramm kann mithilfe von mehreren `<div>`-Elementen erstellt werden. In den Aufgaben wird schrittweise an die vollständige Lösung herangeführt. 

### Balken erzeugen
Um einen Balken zu erzeugen, muss zuerst die Stelle selektiert werden, an der der Balken im DOM-Baum erscheinen soll. Im Anschluss wird das `<div>`-Element, welches als Balken dienen soll, angefügt und mit dem Attribut `class="bar"` versehen. Die Implementierung führt zu folgender HTML-Syntax: `<div class="bar"></div>`.

```javascript
d3.select("body")
    .append("div")
    .attr("class", "bar");
```

### Einbindung eines Datensatzes
Das Framework D3 bietet die Möglichkeit beliebige Daten im DOM einzubinden und zu visualisieren.

```javascript
var dataarray = [20, 40, 60, 80, 100];

d3.select("body")
```
Hierzu selektiert man die Position im DOM, an welcher die Elemente eingefügt werden sollen. Dieser Befehl bietet eine Referenz auf das selektierte Element.
```javascript
.selectAll("div")
```
Dieser Befehl liefert eine Menge mit allen `<div>`-Elementen, die Kindelemente des referenzierten Elements sind. Wenn keine vorhanden sind, wird eine leere Selektion zurückgeliefert, welche im Anschluss die einzufügenden Elemente beinhalten soll.
```javascript
.data(dataarray)
```
Diese Methode zählt die Werte, die im übergebenen Datenarray enthalten sind, und übersetzt sie. Im Beispiel sind 5 Elemente im Array enthalten, was zur Folge hat, dass die nachfolgenden Befehle 5x ausgeführt werden. Man kann dies ähnlich zu einer `for each`-Schleife ansehen.
```javascript
.enter()
```
Mit dieser Methode werden die Daten an die Elemente gebunden. Existieren mehr Werte als Elemente zur Verfügung stehen, werden leere Platzhalter an das nächste Kettenglied des Methodenaufrufs weitergeleitet.
```javascript
.append("div")
```
Hiermit wird dem DOM ein neues `<div>`-Element hinzugefügt und die Referenz an die folgenden Methoden weitergereicht.
```javascript
.attr("class", "bar");
```
Dieser Befehl nimmt das referenzierte Element entgegen und versieht es mit der Klasse "bar".


###Styling
Im Hinblick auf die Diagrammbalken, bei der die Balkenhöhe den darzustellenden Wert repräsentieren soll, müssen die verwendeten `<div>`-Elemente in der Höhe justiert werden. Dies geschieht am einfachsten mit der Möglichkeit des Inline-CSS, welches in JavaScript mit der Methode `.style(key, value)` verwirklicht wird.
Will man demzufolge die Höhe des Elements ändern, so lautet der Methodenaufruf mit fixem Wert:

```javascript
.style("height", "75px");
```
Dieser Methodenaufruf geschieht auf dem zu stylenden Element. Wie auch die Methoden zuvor, kann diese Methode aneinander gekettet werden. Will man nun die Höhe flexibel gestalten, dann muss an die Stelle des fixen Wertes eine Funktion gesetzt werden, die die entsprechenden Werte liefert. 

```javascript
.style("height", function(d){
    return d + "px";
});
```

### Zufallswerte
Das Datenarray kann unter anderem auch mit zufälligen Werten befüllt werden. Die einfachste Methode hierzu ist eine `for`-Schleife, die das angegebene Array entsprechend des Laufindex und der Begrenzung befüllt.

```javascript
dataset = [];
for (var i = 0; i < 10; i++){
    var newNumber = Math.floor(Math.random() * 31);
    dataset.push(newNumber);
}
```   
Das oben angegebene Beispiel befüllt das Array `dataset` mit 10 ganzzahligen Werten aus dem Wertebereich `[0; 30]`. Verwirklicht wird dies mit der Methode `Math.random()`, welche Werte zwischen 0 und 1 liefert, und der Methode `Math.floor()`, welche den erhaltenen Wert auf die Vorkommastelle abrundet. 