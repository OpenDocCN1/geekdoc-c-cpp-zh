or not displaying it at all (and not even reserving any space for it). This function will also change the text on the button (see Figure 5.14).

The code for the makeCollapsible() and toggleVisibility() functions is given in Figure 5.15. While I think that the code should be fairly self-explanatory for the most part, let me mention one small point. Notice that immediately after creating a node I insert it into the document tree, before doing anything else with the node. Although the DOM Level 2 standard does not explicitly require this order of operation, my experience has been that some browsers may behave badly if you do not follow this convention.

```
// BlockCollapse.js

// Add a button before the specified element (assumed
// to be block style) that will make the element
disappear when clicked once and re-appear when
// clicked a second time.
// The button is placed within a div to ensure that
// the markup we generate is valid XHTML.

function makeCollapsible(elementId) {
var element = window.document.getElementById(elementId);
if (element) {
var div = window.document.createElement("div");
element.parentNode.insertBefore(div, element);
var button = window.document.createElement("button");
div.appendChild(button);
button.setAttribute("type", "button");
var buttonText = window.document.createTextNode("Click to collapse");
button.appendChild(buttonText);
button.setAttribute("onclick",
"toggleVisibility(this, '" + elementId + "');");
}
return;
}

// Function called when the button is clicked.
function toggleVisibility(button, elementId) {
var element = window.document.getElementById(elementId);
if (element) {
if (element.style.display == "none") {
element.style.display = "block";
button.childNodes[0].data = "Click to collapse";
} else {
element.style.display = "none";
button.childNodes[0].data = "Click to expand";
}
}
return;
}
```

FIGURE 5.15 JavaScript code for makeCollapsible() and toggleVisibility() functions.