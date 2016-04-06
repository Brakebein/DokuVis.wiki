Die Resizer-Directive erlaubt es, die Größe zweier Div-Container mittels eines Balkens zu verschieben.

###Verwendung
```html
<div class="parent">
    <div class="container1"></div>
    <div class="container2"></div>
    <div class="resizer-v" 
        resizer="vertical"
        resizer-left=".container1"
        resizer-left-min="780"
        resizer-right=".container2"
        resizer-right-min="280"
        resizer-anim="animValue">
    </div>
</div>
```
-
###Attribute
* **`resizer`** Art des Resizers (`vertical` oder `horizontal`)
* **`resizer-anim`** Position, zu der Resizer animiert hinfahren soll. Durch Ändern des Wertes wird die Animation ausgelöst. D.h., am besten wird eine `$scope`-Variable im Controller angelegt und hier übergeben. (optional)

**Vertical:**
* **`resizer-left`** CSS-Selektor des linken Containers
* **`resizer-left-min`** Mindestbreite des linken Containers, die nicht unterschritten werden darf (optional)
* **`resizer-right`** CSS-Selektor des rechten Containers
* **`resizer-right-min`** Mindestbreite des rechten Containers, die nicht unterschritten werden darf (optional)

**Horizontal:**
* **`resizer-top`** CSS-Selektor des linken Containers
* **`resizer-top-min`** Mindesthöhe des oberen Containers, die nicht unterschritten werden darf (optional)
* **`resizer-bottom`** CSS-Selektor des oberen Containers
* **`resizer-bottom-min`** Mindesthöhe des unteren Containers, die nicht unterschritten werden darf (optional)

-
###Style
CSS bereits in `project.css` definiert. (Sollte man vielleicht noch auslagern.)
```css
.resizer-h {
	position: absolute;
	left: 0;
	right: 0;
	bottom: 234px; /* initiale Position */
	height: 6px;
	cursor: n-resize;
}
.resizer-v {
	position: absolute;
	top: 0;
	bottom: 0;
	left: 66%; /* initiale Position */
	width: 6px;
	cursor: e-resize;
}
```