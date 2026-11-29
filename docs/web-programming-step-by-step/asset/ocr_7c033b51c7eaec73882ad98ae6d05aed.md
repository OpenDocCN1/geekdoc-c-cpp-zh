```
window.onload = function() {
 var clothes = $$("#dollcloset img");
 for (var i = 0; i < clothes.length; i++) {
 new Draggable(clothes[i], {
 scroll: window
 });
 }
};
```

# Example 10.31 Revised draggable code

Another enhancement we'd like to make improves the organization of the clothes. Right now, we can move the clothing wherever we'd like, quickly cluttering the screen and making the clothes selection difficult to see. We can improve this by restricting the movement of the Draggable objects: if the Draggable element is moved to the Droppable area (i.e. the doll's body), the element should be freely movable; otherwise, it should return back to where it came from.

This movement behavior can be obtained by setting the revert option on the Draggable elements. When revert is set to true, the element returns back to its original position after dragging. We don't want the elements to always revert, though -- instead we set revert to "failure", which is a special string that tells Scriptaculous to let the element stay where it's been dragged only if it's been dropped into and accepted by a Droppable area.

Therefore we must also register the dollbody element as a Droppable area. We do this by calling the add method from the Droppables object and passing the dollbody id to the method.

Finally, we must also define the onDrop callback method for the Droppable. This is a silly Scriptaculous quirk: the Droppable won't accept any Draggable objects unless the Droppable's onDrop callback method is defined. This appears to be a bug and will hopefully be fixed in future versions of Scriptaculous. For now, we simply set onDrop to a blank, anonymous function.

```
window.onload = function() {
 var clothes = $$("#dollcloset img");
 for (var i = 0; i < clothes.length; i++) {
 new Draggable(clothes[i], {
 scroll: window,
 revert: "failure"
 });
 }
};

 Droppables.add("dollbody", {
 onDrop: function() {} // hack so that Droppables accept Draggables
 });
};
```

# Example 10.32 Final paper dolls code

# Sortable Lists

The Scriptaculous library also provides the means to make a list "sortable" by dragging and dropping list items into any order. The behavior is implemented in the Sortable class, and you can give a list this behavior by calling Sortable's create method. This method takes as a parameter the parent element of the sortable items, e.g. a reference to the ul or ol of the list. (Technically, Sortable can be used to make any container's child elements sortable by drag and-drop, but in this book we will