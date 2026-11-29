```
var oldX = null;    // x/y position of last mousemove event
var oldY = null;

// Called when the user moves the mouse.  Drags a square.
function squareMouseMove(event) {
  if (oldX !== null && oldY !== null) {
    var dx = event.pointerX() - oldX;
    var dy = event.pointerY() - oldY;
    this.style.left = parseInt(this.style.left) + dx + "px";
    this.style.top  = parseInt(this.style.top)  + dy + "px";
  }
  oldX = event.pointerX();  // update old x/y to current position
  oldY = event.pointerY();
}
```

# Example 11.9 Colored squares mouse movement code

This code does cause squares to move on the page when we test it. But it doesn't pay attention to the mouse button; it moves any square that the mouse moves onto. That isn't quite what we wanted.

To implement the behavior properly, there are actually three events to consider: pressing the button, moving the cursor, and releasing the button. When the user presses down on the button on a square, that is the one and only square that we should now allow to be dragged. So we'll store the element on which the event occurred in a variable named moving, so that when future mousemove events occur, we'll know which square to move. When the user lifts the mouse button, we'll erase our memory of the moving square so that it no longer drags. We'll also modify our mouse-move code so that we only move a square if it is the square that is being clicked and moving. Example 11.10 shows the new code, which now behaves as desired, and the appearance in the browser before and after dragging.