# The BWToFront() and BWCloseWindow() Subfunctions

The BWToFront() function simply changes the style zIndex property of the pop-up so that it is brought to the front, like this:

```
S(id).zIndex = +zINDEX
```

Every time an in-browser window such as id is clicked, this function is called, moving it to the front, and updating the value in zINDEX.

The BWCloseWindow() function pops the pop-up down, like this:

```
PopDown(id, type, w, h, msecs, interruptible)
```

# The BWMove Subfunction

The job of this subfunction is to prepare the pop-up for being dragged around. First, the pop-up is brought to the front with a call to BWToFront() and the mouse cursor is changed to the operating system's icon for moving a window, like this:

```
BWToFront()
```

```
S(headerid).cursor = 'move'
```

Next, it makes copies of the current corner of the pop-up and the current mouse position, placing them in xoffset and yoffset, and setInterval() is called to create repeating interrupts to the DoBWMove() sub-subfunction every 10 milliseconds to allow the object to be dragged about, as follows:

```
var xoffset = MOUSE_X - X(id)
var yoffset = MOUSE_Y - Y(id)
var id = setInterval(DoBWMove, 10)
```

# The DoBWMove() Sub-subfunction

This is the function that actually moves the pop-up about. It starts by giving the local variables x and y the difference between the current mouse location and the location that was stored in xoffset and yoffset when BWMove() was initially called, like this:

```
var x = MOUSE_X - xoffset
var y = MOUSE_Y - yoffset
```

Then the bounds argument is tested. If it is true or 1, then the pop-up must stay within the main browser window, and the farthest horizontal and vertical locations the pop-up may go to are placed in the local variables r and b (for right and bottom). These values are then used to calculate the new values of x and y, using the Math.min() and Math.max() functions to ensure the pop-up stays in bounds, like this:

```
var r = browserw - popupw - borderw + SCROLL_X
var b = browserh - popuph - borderh + SCROLL_Y
x = Math.max(0, Math.min(x, r))
y = Math.max(0, Math.min(y, b))
```

Next, the current mouse position is tested to see whether it is outside the bounds of the browser window or if the mouse button is no longer down. In any of these cases, dragging