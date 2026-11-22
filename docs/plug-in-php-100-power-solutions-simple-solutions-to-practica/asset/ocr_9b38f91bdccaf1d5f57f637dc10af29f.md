# Variables, Arrays, and Functions

| e | The event as passed to the function by browsers other than Internet Explorer. e.pageX and e.pageY contain the X and Y locations of the mouse pointer. |
|---|---|
| window.event | Internet Explorer uses the window.event property instead of an event passed as an argument. The clientX and clientY subproperties contain the X and Y locations of the mouse pointer. |
| document.documentElement | If the browser is Internet Explorer then the scrollLeft and scrollTop properties of this property are accessed to determine the amount of horizontal and vertical scroll. |
| window | On browsers other than Internet Explorer the pageXOffset and pageYOffset properties of window are accessed to determine the amount of horizontal and vertical scroll. |
| MOUSE_X | Global integer containing the current horizontal coordinate of the mouse pointer. |
| MOUSE_Y | Global integer containing the current vertical coordinate of the mouse pointer. |
| SCROLL_X | Global integer containing the amount the browser has been scrolled vertically, in pixels. |
| SCROLL_X | Global integer containing the amount the browser has been scrolled vertically, in pixels. |

# How It Works

This function traps the document.onmousemove event and accesses either the e value passed to it in browsers other than Internet Explorer or, in Internet Explorer, it accesses the global window.event property. Using these values it sets the values of the global variables MOUSE_X and MOUSE_Y to the current X and Y coordinates of the mouse pointer.

The scrollLeft and scrollTop properties of document.documentElement are also accessed in Internet Explorer to determine the amount of any horizontal and vertical scrolling. These values are placed in the global variables SCROLL_X and SCROLL_Y. In browsers other than Internet Explorer, SCROLL_X and SCROLL_Y are given their values based on the pageXOffset and pageYOffset properties of window.

The value true is then returned to allow the event to be acted on by the browser.

# How To Use It

You will not access this function directly. Instead, by calling the Initialize() plug-in as recommended, the values needed to determine the X and Y locations of the mouse pointer and any horizontal or scrolling values are placed in the global variables MOUSE_X, MOUSE_Y, SCROLL_X, and SCROLL_Y and are kept constantly updated.

To illustrate how you can use these, the following code will display these values in real time:

```
<div id='output'></div><p>
PaddingPaddingPaddingPaddingPaddingPaddingPaddingPaddingPaddingPaddingPaddingPadding
```