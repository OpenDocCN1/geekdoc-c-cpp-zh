PC)? One alternative is to develop and test your game with *simulated inputs* for each finger, and then test each input separately in the emulator. This actually works quite well! Suppose your game requires one input to move a ship left or right on the screen, and another input to fire a weapon. The easy approach is to just leave the ship's movement alone (presumably at the center of the screen without movement) to test the firing input. When that is working satisfactorily, then you might test left-to-right movement input with random or regular shooting intervals. This is how most developers will approach the problem.

# Using Gestures on the Touchscreen

A related capability of the TouchPanel class is a gesture interface. This is potentially a really *great* feature for WP7 games, so don't pass it up! A gesture is essentially nonverbal communication with your hands. A gesture on a touchscreen might be to flick an object across the screen rather than dragging to the exact location where you want it to go. Instead of manually moving something one direction or another, one might just *flick it* in the general direction. So, it's up to the game to interpret the gestures based on the game's user interface design.

Since gesture input can be used in place of touch input, you might want to just use gesture input instead. If all you need for your game is single-touch input, a tap gesture would work in place of the mouse-like touch code seen previously. The main difference between the two methods is that gesture input does *not* support multitouch.

XNA supports gestures with the same TouchPanel class used for touch input. Here are the contents of the GestureType enumeration:

+   - None
+   - Tap
+   - DoubleTap
+   - Hold
+   - HorizontalDrag
+   - VerticalDrag
+   - FreeDrag
+   - Pinch
+   - Flick
+   - DragComplete
+   - PinchComplete

> Gesture-based input does *not* support multitouch. Only a single gesture (with one finger) can be used at a time.