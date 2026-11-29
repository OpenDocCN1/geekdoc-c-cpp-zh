
```html
<body onload="addEventHandlers();">
<table cellpadding="0" cellspacing="0" class="menubar">
<tbody>
<tr>
<td>
<div id="MenuBar1">
<Books><div id="DropDown1">
<table cellpadding="3" cellspacing="0" class="navbar">
<tbody>
<tr>
<td id="DropDown1_1"><a
href="http://www.example.com"
>Home</a>
</td>
</tr>
<tr>
<td id="DropDown1_2"><a
href="http://www.example.org"
>Products</a>
</td>
</tr>
...
</tbody>
</table>
</td>
</tr>
</tbody>
</table>
</td>
</tr>
</tbody>
</table>
</td>
</tr>
</tbody>
</table>
<td>
<div id="MenuBar2">
<Tools><div id="DropDown2">
<table cellpadding="3" cellspacing="0" class="navbar">
<tbody>
<tr>
<td id="DropDown2_1"><a
href="http://www.example.com"
>Sockets</a>
</td>
</tr>
...
</tbody>
</table>
</td>
</tr>
</tbody>
</table>
</td>
</tr>
</tbody>
</table>
</td>
</tr>
</tbody>
</table>
</body>
```

menu. Notice that I actually used two nested div elements within each menu bar item td. The outer div (e.g., MenuBar1) will act as the containing block for the inner div (e.g., DropDown1). That is, we will make the outer div a positioned element (by applying a position:relative style declaration to it) so that the inner div containing the dropdown menu can be positioned relative to this outer div.

The style rules for these outer and inner div elements are:

```
.menubar div { position:relative;
    line-height:1.5em;
    padding:0 0.5em;
    margin:0;
}
.menubar div div { position:absolute;
    top:1.5em; left:0;
    z-index:1;
    display:none }
```

Notice that the top value of the inner div (e.g., DropDown1) is the same as the line-height value of the outer div, which contains the text of the menu bar item (e.g., "Books"). The dropdown menu will therefore appear immediately under the text of the menu bar. This means that it will overlap the border of the menu bar, as you can see if you look closely at Figure 5.21. It is important that there be no space between the bottom of the menu bar and the top of the dropdown menu: recall that we want the dropdown menu to disappear when the mouse leaves both the menu bar item and its dropdown menu, and if there is any space between the two, then the dropdown menu could disappear as the user attempts to move from the menu bar item to the menu. So this slight overlap is preferable to a small gap, which might be present due to the difference between specified and actual values of style properties if we tried to position the dropdown menu more exactly.

Now we develop the JavaScript event listeners (all of the following code is contained in a file DropDown.js). Four functions will be used: one to cause a dropdown menu to become visible, one to make it invisible again, and two to change the background colors of menu boxes as the cursor moves into and out of them. We'll begin with the first two of these functions, which will be named showDropDown() and hideDropDown(), respectively. We will add event listeners referencing these functions to the outer div for each menu bar item by including initialization code such as the following in the addEventHandlers() function called immediately after the HTML document has been loaded by the browser:

```
var menubar1 = window.document.getElementById("MenuBar1");
menubar1.addEventListener("mouseover", showDropDown, false);
menubar1.addEventListener("mouseout", hideDropDown, false);
```

For convenience, we'll also store a reference to the inner div (the one containing the menu) as a property of the outer div's DOM object, so that we don't have to search through the children of the outer div for this inner div object:

```
menuBar1.dropDown = window.document.getElementById("DropDown1");
```

The listener functions themselves, along with a utility function called by one of these functions, are shown in Figure 5.23. The core of each listener is straightforward: specify a value for the `display` style property of the div containing the dropdown menu in order to make this menu either visible or invisible. As just noted, a reference to this div was stored by initialization code in the dropDown property of the outer div object, which is the object that is the currentTarget for the event, since the event listener is registered on the outer div. So, actually, changing the visibility of the menu is easy.

```
// mouseover listener for a menu bar item
function showDropDown(event) {
  // If mouse is over a menu bar item, then display
  // the drop-down menu associated with this menu bar item
  // if (event.target == event.currentTarget) {
  var dropDown = event.currentTarget.dropDown;
  dropDown.style.display = "block";
  }
  return;
}
```

```
// mouseout listener for a menu bar item
function hideDropDown(event) {
  // If this menu bar item is not an ancestor of the node to which
  // the mouse is moving, hide the drop-down menu associated with
  // this menu bar item
  if (!ancestorOf(event.currentTarget, event.relatedTarget)) {
  var dropDown = event.currentTarget.dropDown;
  dropDown.style.display = "none";
  }
  return;
}
```

```
// Is ancestorElt an ancestor of descendElt?
// This treats a node as an ancestor of itself.
function ancestorOf(ancestorElt, descendElt) {
  var found;

  // Base cases: descendElt is null or same as ancestorElt
  if (!descendElt) {
  found = false;
  } else if (descendElt === ancestorElt) {
  found = true;
  }

  // Recursive case: check descendElt's parent
  } else {
  found = ancestorOf(ancestorElt, descendElt.parentNode);
  }

  return found;
}
```

FIGURE 5.23 Event listeners called for mouseover and mouseout events related to menu bar items.

However, each function also contains an if statement, which is where event propagation becomes involved. First, note that the only time the menu needs to be made visible is when the mouse moves over the menu bar div for this menu (the outer div element). Any mouseover event in a descendant of the outer div can be ignored, and for efficiency purposes probably should be ignored. The if statement in showDropDown() guarantees that mouseover events generated by descendant elements are ignored. Without this statement, all mouseovers in descendants would bubble to this event listener and cause the outer div's display property to be changed needlessly.

The if statement in hideDropDown() makes use of a utility function ancestorOf() that returns true if and only if its first argument is an ancestor of the second argument in the document tree. So the net effect of this if statement is that hideDropDown() only hides the dropdown menu if the mouse is moving to an element (as indicated by relatedTarget) that is not a descendant of the outer div element (which is the currentTarget, since it is the element on which the event listener is registered). Since the HTML content of this outer div consists of both the menu bar item and the dropdown menu (and nothing else), and since we want to hide the dropdown menu when the mouse moves outside both of these entities, this short test captures exactly the effect we want. You might want to try to code a dropdown menu without using event bubbling in order to appreciate just how much this feature can simplify event handling code.

We still need two functions for changing the background color of menu items as the mouse moves into and out of them. Recall that we used functions highlight() and lowlight() for this purpose in the earlier navbar example, and we could use the same functions now by registering them as event listeners on the td elements of the menu, as in

```
var dropDown1_1 = window.document.getElementById("DropDown1_1");
dropDown1_1.addEventListener("mouseover", highlight, false);
dropDown1_1.addEventListener("mouseout", lowlight, false);
```

However, now that we know more about event propagation, we can modify these functions slightly to make our menu system more efficient. For example, we now know that if the mouse moves over the anchor element contained within a menu box's td element, this will generate a mouseout event for the td element and a mouseover for the a element. In this situation, our old code should have made the td background gray in response to the mouseout, then made the td background silver again in response to the mouseover bubbled up from the a element. The browser display probably was not modified by this (because there was no net change, and the browser probably did not attempt to update its display while the script was executing), but this still does not constitute "clean" code. We can avoid this problem by again using the ancestorOf() utility (see lowlight() in Figure 5.24). Specifically, a menu td element's background will be made gray only if the mouse moves to an element that is not a descendant of this td element. With this change, moving the mouse to an element within a td will not cause any change to the style of the td.

Similarly, the new version of highlight() only changes the background color of a td element if it hasn't already been changed. This means that bubbling events from descendants will not cause redundant style changes. Also notice that the highlight() function stops propagation of the mouseover event. If it did not, the event would bubble to the
