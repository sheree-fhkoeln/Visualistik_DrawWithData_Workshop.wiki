##Phase 4 - Scatterplot erstellen
In diesem Beispiel geht es um den Datenzugriff auf ein mehrdimensionales Array. Als Vorgabe existiert das nachfolgende Array.
```javascript
var dataarray = [
    [5, 20],
    [480, 90],
    [250, 50]
];
```
Dieses Datenarray kann man sich auch als Matrix vorstellen, bei der die äußere Klammer die Zeilen darstellt und die inneren entsprechend die Spalten, wie es in Fig 4.1. dargestellt ist.

<figure>
  <img src="https://dl.dropboxusercontent.com/u/46521033/VI%20-%20Github/Matrix.png" alt="Matrizendarstellung eines mehrdimensionalen Arrays" width="20%" /><br />
  <figcaption>Fig 4.1. - Matrizendarstellung eines mehrdimensionalen Arrays</figcaption>
</figure>
<br />

Der Aufruf von `dataarray[2][1]` liefert entsprechend den Wert `50`. Im vorliegenden Beispiel des Kapitels wird über die Datensätze iteriert, so dass ein möglicher Zugriff folgendermaßen aussieht:
```javascript
.attr("x", function(d) {
        return d[0];
    })
.attr("y", function(d) {
        return d[1];
    })

``` 
Auch im Rahmen der Scatterplots ist es möglich Labels hinzuzufügen. Die Positionierung erfolgt wie in [[Phase 3 - Labels|Handout-Phase-3#labels]]. Der Zugriff auf die Werte erfolgt wie im vorherigen Abschnitt beschrieben.
```javascript
.text(function(d) {
        return d[0] + "," + d[1];
    })
```