# LISTING 4-13 (continued)

```
// Calculate the ideal size of your control
// within this maximum size.
// If your control fills the available space
// return the outer bound.
result = specSize;
} else if (specMode == MeasureSpec.EXACTLY) {
// If your control can fit within these bounds return that value.
result = specSize;
}
return result;
}
```

# Handling User Interaction Events

In order for your new View to be interactive, it will need to respond to user events like key presses, screen touches, and button clicks. Android exposes several virtual event handlers, listed here, that let you react to user input:

+   - onKeyDown Called when any device key is pressed; includes the D-pad, keyboard, hang-up, call, back, and camera buttons
+   - onKeyUp Called when a user releases a pressed key
+   - onTrackballEvent Called when the device's trackball is moved
+   - onTouchEvent Called when the touchscreen is pressed or released, or when it detects movement

Listing 4-14 shows a skeleton class that overrides each of the user interaction handlers in a View.

# LISTING 4-14: Input event handling for Views

```
@Override
public boolean onKeyDown(int keyCode, KeyEvent keyEvent) {
// Return true if the event was handled.
return true;
}

@Override
public boolean onKeyUp(int keyCode, KeyEvent keyEvent) {
// Return true if the event was handled.
return true;
}

@Override
public boolean onTrackballEvent(MotionEvent event ) {
// Get the type of action this event represents
int actionPerformed = event.getAction();
// Return true if the event was handled.
return true;
}
```