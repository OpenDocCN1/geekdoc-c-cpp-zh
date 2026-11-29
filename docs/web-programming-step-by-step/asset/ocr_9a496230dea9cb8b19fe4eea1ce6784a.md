```
<p id="beercounter">99 bottles of beer</p>

var beerCount = 99;

window.onload = function() {
    $("beercounter").observe("mouseover", countBeers);
};

function countBeers() {
    $("beercounter").innerHTML = (--beerCount) + " bottles of beer";
}
```

![](bbox=[0.06, 0.23, 0.9, 0.3])

# Example 11.4 The mouseover event

# Mouse Event Properties

Mouse events in particular have lots of other properties related to the x/y position where the event occurred and which button (if any) was pressed. But there are lots of incompatibilities between various browsers in terms of which properties are provided. Some of the common properties are listed in Table 11.4, but we actually don't recommend that you use any of them, because your code is unlikely to work in multiple browsers.

Often we want to know the x/y coordinates at which a mouse event occurred. You can ask a mouse event for its x/y position relative to the top/left corner of the following four places:

+   - the user's computer screen (screenX and screenY)
+   - the overall web page (pageX and pageY)
+   - the visible portion of the page on the screen (clientX and clientY)
+   - the element in which the event occurred (offsetX and offsetY) (missing in Firefox)

Figure 11.1 diagrams the difference between several of these properties. The clientX and clientY change as you scroll the browser window, but the pageX and pageY do not.

Though things have improved recently, mouse position has historically been an area rife with browser incompatibilities. Even now, for example, Firefox does not support the offsetX and offsetY properties that other browsers support. And older versions of the browsers provide incorrect values for clientX and clientY, among other incompatibilities.

| Property Name | Description |
| :--- | :--- |
| clientX, clientY | coordinates relative to the top/left corner of the browser window/tab |
| screenX, screenY | coordinates relative to the top/left corner of the entire screen |
| offsetX, offsetY | coordinates from top/left of the element in which event occurred (does not work in Firefox) |
| pageX, pageY | coordinates relative to the top/left corner of the overall document |

# Table 11.4 Mouse event coordinate properties