
## Variables, Arrays, and Functions

| Variable | Description |
| :--- | :--- |
| MOUSE_DOWN | Global integer set to `true` if a mouse button is currently held down, otherwise `false` |
| MOUSE_IN | Global integer set to `true` if the mouse pointer is currently within the browser window, otherwise `false` |
| MOUSE_X | Global integer containing the current horizontal coordinate of the mouse pointer |
| MOUSE_Y | Global integer containing the current vertical coordinate of the mouse pointer |
| SCROLL_X | Global integer containing the amount the browser has been scrolled vertically, in pixels |
| SCROLL_Y | Global integer containing the amount the browser has been scrolled horizontally, in pixels |
| KEY_PRESS | Global integer containing the value of the last key pressed |
| ZINDEX | Global integer containing the maximum z-index of any object accessed via the plug-ins |
| CHAIN_CALLS | Global array containing plug-ins that have been chained together and which are yet to be executed |
| INTERVAL | Global integer containing the time in milliseconds between calls to a repeated event |
| UNDEF | Global string containing the value 'undefined' |
| HID | Global string containing the value 'hidden' |
| VIS | Global string containing the value 'visible' |
| ABS | Global string containing the value 'absolute' |
| FIX | Global string containing the value 'fixed' |
| REL | Global string containing the value 'relative' |
| TP | Global string containing the value 'top' |
| BM | Global string containing the value 'bottom' |
| LT | Global string containing the value 'left' |
| RT | Global string containing the value 'right' |
| BROWSER | Global string containing the name of the current browser |
| NavCheck() | Subfunction to check for the existence of a string in the browser User Agent string |

### How It Works

Let's look first at each of this plug-in's global variable definitions:

- **MOUSE_DOWN** This integer variable is updated by the two inline, anonymous functions (later in the plug-in) that are attached to the `document.onmouseup` and `document.onmousedown` events. With it you can quickly make a check to see whether or not a mouse button is being pressed anywhere in the browser window by simply looking at this variable, which has a value of true if down, otherwise it is set to false.

- **MOUSE_IN** In a similar fashion, the `document.onmouseout` and `document.onmouseover` events are captured, and this global variable is set to `true` when the mouse pointer is within the bounds of the browser window; otherwise it is set to `false`.

- **MOUSE_X and MOUSE_Y** This pair of global variables is constantly updated by the `CaptureMouse()` plug-in (in the plug-in-following this one), which is attached to the `document.onmousemove` event. Therefore, you can reference these variables at any time to determine the position of the mouse pointer.

- **SCROLL_X and SCROLL_Y** These global variables are also kept updated by the `CaptureMouse()` plug-in. They are continuously updated with values representing the amount by which the browser has scrolled in both vertical and horizontal directions.

- **KEY_PRESS** This global variable is updated by the `CaptureKeyboard()` plug-in, which captures the `document.onkeydown` and `document.onkeypress` events and sets the variable depending on the key that was pressed.

- **ZINDEX** This global variable starts off with a default value of 1,000. It is used by the plug-ins to determine the `zIndex` property of objects it uses. This is the depth at which it will be displayed on the screen, with lower or negative numbers being behind higher and positive numbers. For example, the `ContextMenu()` plug-in in Chapter 8, which opens a drop-down element when you right-click, uses this value to ensure that the element it displays appears in front of all other windows. Also, the `BrowserWindow()` plug-in (also in Chapter 8), which creates in-browser, movable pop-up windows, sets windows that are clicked to the value of `ZINDEX + 1`, to ensure that they come to the front.

- **CHAIN_CALLS** Some of the plug-ins have the ability to be chained together so that they run consecutively, each one starting after the previous one has finished. Normally, JavaScript doesn't allow such behavior and, if you call up a function that, for example, sets up an interrupt to perform an animation, that function will return immediately to the calling code without waiting for the sequence of interrupts to complete. This is exactly the behavior normally required, as it allows other things to happen at the same time. But some of these plug-ins work better when they are chained, which is achieved by placing a sequence of functions in the `CHAIN_CALLS` array so that as each function completes, the next in the chain can be called. The only reasons you might want to access this array are either to determine if (and how many) functions are queued up, or possibly to empty the array to cancel all queued up functions.

- **INTERVAL** After many hours of experimentation on all the major browsers across a range of computers and operating systems, I have derived a value of 30 milliseconds as being the optimal time to allow between interrupt calls, because some shorter functions complete in under 10 milliseconds, while others may take 20 or more, but none should take any longer than 30 milliseconds. Therefore, I have set the global variable INTERVAL to 30. This fixed value is required for timing purposes, so that all the interrupt functions in this book can ensure that they take exactly the number of milliseconds passed to them. If JavaScript speeds creep up over the next few years, as they inevitably do, this allows you to optimize these plug-ins and drop the value of this variable to 25, 20, 15, or even fewer milliseconds, as computers get faster and JavaScript interpreters improve. This will not speed up the plug-ins, but it will allow animations to have extra steps between the first and last frame, making the transitions smoother.

## Global String Variables

After these first ten global variables, a further ten global string variables are defined. These are UNDEF, HID, VIS, ABS, FIX, REL, STA, INH, TP, BM, LT and RT, and in order they stand for the strings 'undefined', 'hidden', 'hidden', 'visible', 'absolute', 'fixed', 'relative', 'static', 'inherit', 'top', 'bottom', 'left' and 'right'.

Although they are not essential, I have created these variables because the strings to which they refer are used frequently by the plug-ins, and this helps to keep the code more compact. It also serves to make the listings in this book narrower, so that lines that might previously have wrapped around now display on a single line. Additionally, they help to make the code more readable, as long as you refer back to this section if you forget the values of any of them.

## Determining the Current Browser

Because JavaScript varies in its implementation between different developers, you sometimes need to know which browser you are dealing with. So, in conjunction with the subfunction NavCheck(), the next ten lines of code will set the global variable BROWSER to one out of the following strings, depending on the browser used: 'IE', 'Opera', 'Chrome', 'iPod', 'iPhone', 'iPad', 'Android', 'Safari', 'Firefox', and 'UNKNOWN'. You can then refer to this variable in the same way that some of the plug-ins do in order to offer different code to different browsers. When 'Firefox' is returned it means that a browser running on the Gecko rendering engine is in use, which includes browsers other than Firefox.

## Attaching Functions to Events

Much of the functionality of these plug-ins rests on the capturing of various built-in browser events, as is done by the remaining seven lines of code. The first three attach the CaptureMouse() function to the document.onmousemove event, and the CaptureKeyboard() function to the document.onkeydown and document.onkeypress events. What these plug-ins do is documented in their own sections, but suffice it to say that they are called each time one of those events occurs and they keep the global variable KEY_PRESS updated.

The final four lines attach functions that are so small that I have created them as anonymous, inline functions. All they do is capture the document.onmouseout, document.onmouseover, document.onmouseup and document.onmousedown events, keeping the global variables MOUSE_IN and MOUSE_DOWN updated.
