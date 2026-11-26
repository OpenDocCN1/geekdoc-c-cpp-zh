![](bbox=[0.116, 0.126, 0.529, 0.436])

FIGURE 19.1 The mouse click example in action.

NOTE Notice that a single click of the left mouse button triggers three events: onMouseDown, onMouseUp, and onClick.

# # Using Keyboard Events

JavaScript can also detect keyboard actions. The main event handler for this purpose is onkeyPress, which occurs when a key is pressed and released or held down. As with mouse buttons, you can detect the down and up parts of the keypress with the onkeydown and onKeyup event handlers.

NOTE ASCII (American Standard Code for Information Interchange) is the standard numeric code used by most computers to represent characters. It assigns the numbers 0–128 to various characters—for example, the capital letters A through Z are ASCII values 65 to 90.

Of course, you might find it useful to know which key the user pressed. You can find this out with the event object, which is sent to your event handler when the event occurs. In Internet Explorer, event.keyCode stores the ASCII character code for the key that was pressed. In non-Internet Explorer browsers, the event.which property stores the ASCII character code for the key that was pressed.

If you'd rather deal with actual characters than key codes, you can use the fromCharCode string method to convert them. This method converts a numeric ASCII code to its corresponding string character. For example, the following statement converts the event.which property to a character and stores it in the key variable:

```
key = String.fromCharCode(event.which);
```

Because different browsers have different ways of returning the key code, displaying key browsers independently is a bit harder. However, you can create a script that displays keys for either browser. The following function will display each key as it is typed: