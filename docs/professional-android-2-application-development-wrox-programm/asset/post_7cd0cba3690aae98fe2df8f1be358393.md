
ACTION_POINTER_UP) and the pointer ID that triggered it, respectively. Call getPointerCount to find if this is a multiple-touch event as shown in Listing 15-25.

**LISTING 15-25: Handling multiple-touch events**

```java
@Override
public boolean onTouchEvent(MotionEvent event) {
    int action = event.getAction();
    if (event.getPointerCount() > 1) {
        int actionPointerId = action & MotionEvent.ACTION_POINTER_ID_MASK;
        int actionIndex = action >> MotionEvent.ACTION_MASK;
        // Do something with the pointer ID and event.
    }
    return super.onTouchEvent(event);
}
```

The MotionEvent also includes the coordinates of the current screen contact. You can access these coordinates using the getX and getY methods. These methods return the coordinate relative to the responding View or Activity.

In the case of multiple-touch events, each MotionEvent includes the current position of each pointer. To find the position of a given pointer, pass its index into the getX or getY methods. Note that its index is not equivalent to the pointer ID. To find the index for a given pointer use the findPointerIndex method, passing in the pointer ID whose index you need as shown in Listing 15-26.

**LISTING 15-26: Finding screen touch coordinates**

```java
int xPos = -1;
int yPos = -1;
if (event.getPointerCount() > 1) {
    int actionPointerId = action & MotionEvent.ACTION_POINTER_ID_MASK;
    int actionIndex = action >> MotionEvent.ACTION_MASK;
    int pointerIndex = findPointerIndex(actionPointerId);
    xPos = (int)event.getX(pointerIndex);
    yPos = (int)event.getY(pointerIndex);
} else {
    // Single touch event.
    xPos = (int)event.getX();
    yPos = (int)event.getY();
}
```

The MotionEvent parameter also includes the pressure being applied to the screen using getPressure, a method that returns a value usually between 0 (no pressure) and 1 (normal pressure).

> Depending on the calibration of the hardware, it may be possible to return values greater than 1.

Finally, you can also determine the normalized size of the current contact area using the getSize method. This method returns a value between 0 and 1, where 0 suggests a very precise measurement and 1 indicates a possible “fat touch” event in which the user may not have intended to press anything.

## Tracking Movement

Whenever the current touch contact position, pressure, or size changes, a new onTouchEvent is triggered with an ACTION_MOVE action.

As well as the fields described previously, the MotionEvent parameter can include historical values. This history represents all the movement events that have occurred between the previously handled onTouchEvent and this one, allowing Android to buffer rapid movement changes to provide fine-grained capture of movement data.

You can find the size of the history by calling getHistorySize, which returns the number of movement positions available for the current event. You can then obtain the times, pressures, sizes, and positions of each of the historical events, using a series of getHistorical* methods and passing in the position index, as shown in Listing 15-27. Note that as with the getX and getY methods described earlier, you can pass in a pointer index value to track historical touch events for multiple cursors.

**LISTING 15-27: Finding historical touch event values**

```java
int historySize = event.getHistorySize();
long time = event.getHistoricalEventTime(i);

if (event.getPointerCount() > 1) {
    int actionPointerIndex = action & MotionEvent.ACTION_POINTER_INDEX_MASK;
    int pointerIndex = findPointerIndex(actionPointerId);
    for (int i = 0; i < historySize; i++) {
        float pressure = event.getHistoricalPressure(pointerIndex, i);
        float x = event.getHistoricalX(pointerIndex, i);
        float y = event.getHistoricalY(pointerIndex, i);
        float size = event.getHistoricalSize(pointerIndex, i);
        // TODO: Do something with each point
    }
} else {
    for (int i = 0; i < historySize; i++) {
        float pressure = event.getHistoricalPressure(i);
        float x = event.getHistoricalX(i);
        float y = event.getHistoricalY(i);
        float size = event.getHistoricalSize(i);
        // TODO: Do something with each point
    }
}
```

The normal pattern used for handling movement events is to process each of the historical events first, followed by the current MotionEvent values, as shown in Listing 15-28.

**LISTING 15-28: Handling touch screen movement events**

```java
@Override
public boolean onTouchEvent(MotionEvent event) {
    int action = event.getAction();
    switch (action) {
    case (MotionEvent.ACTION_MOVE) {
        int historySize = event.getHistorySize();
        for (int i = 0; i < historySize; i++) {
            float x = event.getHistoricalX(i);
            float y = event.getHistoricalY(i);
            processMovement(x, y);
        }

        float x = event.getX();
        float y = event.getY();
        processMovement(x, y);

        return true;
    }
    }

    return super.onTouchEvent(event);
}

private void processMovement(float _x, float _y) {
    // Todo: Do something on movement.
}
```

## Using an On Touch Listener

You can listen for touch events without subclassing an existing View by attaching an OnTouchListener to any View object, using the setOnTouchListener method. Listing 15-29 demonstrates how to assign a new OnTouchListener implementation to an existing View within an Activity.

**LISTING 15-29: Assigning an On Touch Listener to an existing View**

```java
myView.setOnTouchListener(new OnTouchListener() {
    public boolean onTouch(View _view, MotionEvent _event) {
        // TODO Respond to motion events
        return false;
    }
});
```

## Using the Device Keys, Buttons, and D-Pad

Button and key-press events for all hardware keys are handled by the onKeyDown and onKeyUp handlers of the active Activity or the focused View. This includes keyboard keys, D-pad, volume, back, dial, and hang-up buttons. The only exception is the _home_ key, which is reserved to ensure that users can never get locked within an application.

To have your View or Activity react to button presses, override the onKeyUp and onKeyDown event handlers as shown in Listing 15-30.

**LISTING 15-30: Handling key press events**

```java
@Override
public boolean onKeyDown(int _keyCode, KeyEvent _event) {
    // Perform on key pressed handling, return true if handled
    return false;
}

@Override
public boolean onKeyUp(int _keyCode, KeyEvent _event) {
    // Perform on key released handling, return true if handled
    return false;
}
```

The keyCode parameter contains the value of the key being pressed; compare it to the static key code values available from the KeyEvent class to perform key-specific processing.

The KeyEvent parameter also includes the isAltPressed, isShiftPressed, and isSymPressed methods to determine if the function, shift, and symbol/alt keys are also being held. The static isModifierKey method accepts the keyCode and determines if this key event was triggered by the user pressing one of these modifier keys.

## Using the On Key Listener

To respond to key presses within existing Views in your Activities, implement an OnKeyListener, and assign it to a View using the setOnKeyListener method. Rather than implementing a separate method for key-press and key-release events, the OnKeyListener uses a single onKey event, as shown in Listing 15-31.

**LISTING 15-31: Implementing an On Key Listener within an Activity**

```java
myView.setOnKeyListener(new OnKeyListener() {
    public boolean onKey(View v, int keyCode, KeyEvent event) {
        // TODO Process key press event, return true if handled
        return false;
    }
});
```

Use the keyCode parameter to find the key pressed. The KeyEvent parameter is used to determine if the key has been pressed or released, where ACTION_DOWN represents a key press, and ACTION_UP signals its release.
