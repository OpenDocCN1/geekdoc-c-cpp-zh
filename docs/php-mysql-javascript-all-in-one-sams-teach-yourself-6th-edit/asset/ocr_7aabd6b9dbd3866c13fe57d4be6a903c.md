Listing 6.6 shows the JavaScript variables and functions that are called in the HTML in Listing 6.5. This code is expected (by the <script> tag) to be in a file called position.js.

# LISTING 6.6 The Script for the Movable Layer Example

```
var x=100,
var y=150;

function pos(dx,dy) {
    if (!document.getElementById) return;
    x += 30*dx;
    y += 30*dy;
    var obj = document.getElementById("square");
    obj.style.top=y + "px";
    obj.style.left = x + "px";
}
function hideSquare() {
    if (!document.getElementById) return;
    var obj = document.getElementById("square");
    obj.style.display="none";
}
function showSquare() {
    if (!document.getElementById) return;
    var obj = document.getElementById("square");
    obj.style.display="block";
}
```

The var statement at the beginning of the script defines two variables, x and y, that will store the current position of the container. The pos function is called by the event handlers for all four of the movement buttons.

The parameters of the pos() function, dx and dy, tell the script how the container should move: If dx is negative, a number is subtracted from x, moving the container to the left. If dx is positive, a number is added to x, moving the container to the right. Similarly, dy indicates whether to move up or down.

The pos() function begins by making sure the getElementById() function is supported, so it won't attempt to run in older browsers. It then multiplies dx and dy by 30 (to make the movement more obvious) and applies them to x and y. Finally, it sets the top and left properties to the new position (including the "px" to indicate the unit of measurement), thus moving the container layer.

Two more functions, hideSquare() and showsquare(), hide or show the container by setting its display property to "none" (hidden) or "block" (shown).