```
$('ALERT_DIV').border = 'solid #444444 1px';
$('SHADOW_DIV').backgroundColor = '#444444';
$('ALERT_OK').value = 'OK';
```

These statements set the correct colors, fonts, alignments, padding, and borders for the elements, and the message alert has its overflow property set to 'auto', so that larger messages will have scrollbars added if necessary to scroll through the content.

Finally, the onclick event of the OK button is attached to the AlertHide() subfunction, and the divs are made visible, like this:

```
$('ALERT_OK').onclick = AlertHide
Visible(divs)
```

The plug-in ends with the AlertHide() subfunction, which is called when the OK button is clicked:

```
function AlertHide()
{
Invisible(divs)
}
```

# How To Use It

You use this plug-in in the same manner as the built-in alert() function: by simply passing a value or expression to display, like this:

```
Alert("You must log-in before you can use this website")
```

Or, here's an example that combines a string and an expression:

```
Alert("The product of 6 and 7 is " + 6 * 7)
```

One of the best things about this plug-in is that you can use it to watch values changing in real time without having to click OK after each alert message as you would with the standard alert() function. Here's an example you can try that creates repeating interrupts to call the plug-in and display the current mouse coordinates, which change as you move the mouse about:

```
window.onload = function()
{
setInterval(mousecoords, INTERVAL)
function mousecoords()
{
Alert("Mouse X = " + MOUSE_X + " | Mouse Y = " + MOUSE_Y)
}
}
```

In this particular example, because the calls to Alert() repeat continuously, nothing will happen if you click the OK button to dismiss the message, as another Alert() call is