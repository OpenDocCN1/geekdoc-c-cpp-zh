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