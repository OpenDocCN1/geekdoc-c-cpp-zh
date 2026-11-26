Unfortunately, although both Internet Explorer and non-Internet Explorer browsers support event objects, they support different properties. One property that is the same in both browsers is event.type, the type of event. This is simply the name of the event, such as mouseover for an onMouseOver event and keypress for an onKeyPress event. The following sections list some additional useful properties for each browser.

# Internet Explorer event Properties

The following are some of the commonly used properties of the event object for Internet Explorer:

+   > event.button—The mouse button that was pressed. This value is 1 for the left button and usually 2 for the right button.
+   > event.clientX—The x-coordinate (column, in pixels) where the event occurred.
+   > event.clientY—The y-coordinate (row, in pixels) where the event occurred.
+   > event.altKey—A flag that indicates whether the Alt key was pressed during the event.
+   > event.ctrlKey—A flag that indicates whether the Ctrl key was pressed.
+   > event.shiftKey—A flag that indicates whether the Shift key was pressed.
+   > event.keyCode—The key code (in Unicode) for the key that was pressed.
+   > event.srcElement—The object where the element occurred.

# Non-Internet Explorer event Properties

The following are some of the commonly used properties of the event object for modern browsers that are not Internet Explorer:

+   > event.modifiers—Indicates which modifier keys (Shift, Ctrl, Alt, and so on) were held down during the event. This value is an integer that combines binary values representing the different keys.
+   > event.pageX—The x-coordinate of the event within the web page.
+   > event.pageY—The y-coordinate of the event within the web page.
+   > event.which—The keycode for keyboard events (in Unicode) or the button that was pressed for mouse events (It’s best to use the cross-browser button property instead.)