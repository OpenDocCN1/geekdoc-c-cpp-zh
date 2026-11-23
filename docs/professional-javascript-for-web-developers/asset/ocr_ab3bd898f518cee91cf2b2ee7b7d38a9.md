Keep in mind that DOM Level 3 Events deprecates the keypress event, so you can simulate only the keydown and keyup events using this technique:

```
```javascript
var textbox = document.getElementById("myTextbox"),
    event;
//create event object the DOM Level 3 way
if (document.implementation.hasFeature("KeyboardEvents", "3.0")) {
    event = document.createEvent("KeyboardEvent");
    //initialize the event object
    event.initKeyboardEvent("keydown", true, true, document.defaultView, "a",
        0, "Shift", 0);
}
//fire the event
textbox.dispatchEvent(event);
```
```

This example simulates keydown of the A key while Shift is being held. You should always check for DOM Level 3 keyboard events support before attempting to use document.createEvent ("KeyboardEvent"); other browsers return a nonstandard KeyboardEvent object.

Firefox allows you to create a keyboard event by passing "KeyEvents" into the createEvent() method. This returns an event object with a method called initKeyEvent (), which accepts the following 10 arguments:

+   - type (string) — The type of event to fire, such as "keydown".
+   - bubbles (Boolean) — Indicates if the event should bubble. This should be set to true for accurate mouse event simulation.
+   - cancelable (Boolean) — Indicates if the event can be canceled. This should be set to true for accurate mouse event simulation.
+   - view (AbstractView) — The view associated with the event. This is almost always document.defaultView.
+   - ctrlKey (Boolean) — Indicates if the Ctrl key is pressed. The default is false.
+   - altKey (Boolean) — Indicates if the Alt key is pressed. The default is false.
+   - shiftKey (Boolean) — Indicates if the Shift key is pressed. The default is false.
+   - metaKey (Boolean) — Indicates if the Meta key is pressed. The default is false.
+   - keyCode (integer) — The key code of the key that was pressed or released. This is used for keydown and keyup. The default is 0.
+   - charCode (integer) — The ASCII code of the character generated from the key press. This is used for keypress. The default is 0.