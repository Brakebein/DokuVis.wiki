#RampSlider
Directive, die eine Art Slider mit einem Farbverlauf erstellt.

###Verwendung
```html
<div ramp-slider
     rs-model=""
     rs-color="#ddd"
     rs-color-two="#bbb"
</div>
```

###Attribute
* **rs-model** Numerischer Wert, der an die übergebene Variable gebunden wird
* **rs-onchange** Callback-Function, die getriggert wird, sobald sich der Wert ändert (optional)
* **rs-color** Farbwert für Farbverlauf (optional)
* **rs-color-two** zweiter Farbwert für Farbverlauf (optional)