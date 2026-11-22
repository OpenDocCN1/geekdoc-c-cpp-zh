
Only this highest numbered image needs to be given the mouse coordinates, because each time around the loop the coordinates of each item are copied down to the one behind it. For example, the next time around the image with the ID 'CT_8' will be passed the values in the image with the ID 'CT_9', and so on.

### How to Use It

To use this plug-in, pass it the URL of an image to display as the trail, a value for how long the trail should be (with 1 being the smallest), and a value of `true` or `1` for the state argument, like this:

```
CursorTrail('mousepointer.gif', 20, 1)
```

To turn the effect off, just change the state argument to 0 or false, like this:

```
CursorTrail('mousepointer.gif', 20, 0)
```

For example, Figure 13-7 shows the file `snowflake.gif` being used in place of `mousepointer.gif`, with the following code:

```
<script>
window.onload = function()
{
    CursorTrail('snowflake.gif', 20, 1)
}
</script>
```

> **Tip** For an even more interesting effect, try displaying animated GIFs in the cursor trail instead of static ones.

FIGURE 13-7 You can use this plug-in to provide seasonal or festive cursor trails.

![](img/faacab81da20861e0f8059a56e67dfa4_406_0.png)

### The Plug-in

```
function CursorTrail(image, length, state)
{
    var w = GetWindowWidth()
    var h = GetWindowHeight()
    var c = 'CT_'

    if (!state) return clearInterval(CT_IID)

    if (!O("TT_O"))
    {
        for (var j = 0 ; j < 10 ; ++j)
        {
            var newimg = document.createElement('img')
            newimg.setAttribute('id', c + j)
            document.body.appendChild(newimg)
            Position(newimg, ABS)
            Opacity(newimg, (j + 1) * 9)
            newimg.src = image
            O(c + j).X = 9999
            O(c + j).Y = -9999
        }
    }

    CT_IID = setInterval(DoCurTrail, length)

    function DoCurTrail()
    {
        for (var j = 0 ; j < 10 ; ++j)
        {
            GoTo(c + j, O(c + j).X + 2, O(c + j).Y + 2)
            S(c + j).zIndex = ZINDEX + 1

            if (O(c + j).X == MOUSE_X && O(c + j).Y == MOUSE_Y) Hide(c + j)
            else Show(c + j)

            if (j > 0)
            {
                O(c + (j - 1)).X = O(c + j).X
                O(c + (j - 1)).Y = O(c + j).Y
            }
        }

        O(c + 9).X = MOUSE_X < (w - 12) ? MOUSE_X : -9999
        O(c + 9).Y = MOUSE_Y < (h - 20) ? MOUSE_Y : -9999
    }
}
```

## TouchEnable()

Interest in touch screen devices really picked up momentum with Apple's release of the iPad in the spring of 2010, so I couldn't resist adding a bonus 101st plug-in to this collection. Here's the final plug-in, which allows you to touch-enable a web page. Figure 13-8 shows a copy of the web page for *Plug-in PHP*, a companion book to this one, in which a small frame has been attached to the top of the browser window with links to turn touch-enabling on and off.

### About the Plug-in

This plug-in changes the mouse click action so that a click and drag operation becomes a scroll operation, allowing users of touch-enabled screens to scroll a document up, down, left, and right simply by touching the screen and moving their finger (or a stylus) about, in the same manner they would using an iPhone, iPad, Android phone, or other touch device. It requires the following argument:

- **state** If 1 or true, touch enabling is turned on; otherwise, it is turned off

![](img/faacab81da20861e0f8059a56e67dfa4_408_0.png)

### Variables, Arrays, and Functions

| db | Local variable used as shorthand for document.body |
| --- | --- |
| iid | Local variable containing the result of calling setInterval() to be used later when calling clearInterval() |
| flag | Local variable set to true when touch enabling is on |
| oldmousex & oldmousey | Temporary copies of MOUSE_X and MOUSE_Y to save the mouse position when StartTE() is called |
| tempmousex & tempmousey | Temporary copies of MOUSE_X and MOUSE_Y used in DoTE() to see if the mouse has moved |
| MOUSE_X & MOUSE_Y | Global variables containing the location of the mouse cursor |
| MOUSE_IN | Global variable set to true if the mouse is within the bounds of the browser, otherwise false |
| onmousedown & onmouseup | Events of the document body that trigger when the mouse is clicked and released |
| StartTE() | Subfunction to begin touch enabling |
| DoTE() | Subfunction to scroll the document as required |
| StopTE() | Subfunction to turn off touch enabling |
| PreventAction() | Plug-in to prevent the default action of an event |
| setInterval() | Function to set up repeated interrupts to another function |
| clearInterval() | Function to stop repeated interrupts |
| scrollBy() | Function to scroll the document body by a specified amount |

### How It Works

This plug-in starts by making a copy of document.body in the local variable db, thus creating a shorthand reference to shorten the code:

```
var db = document.body
```

The state argument is then tested and, if it is 1 or true, touch enabling is being turned on, so the variables iid and flag are initialized, PreventAction() is called to disable the default actions for drag and select operations on the document body, and the onmousedown and onmouseup events of the document body are attached to the StartTE() and StopTE() subfunctions, as follows:

```
var id = null
var flag = false
PreventAction(db, 'both', true)
db.onmousedown = StartTE
db.onmouseup = StopTE
```

If state is 0 or false, then touch enabling is to be turned off, so PreventAction() is called to restore the default actions for drag and select operations on the document body, its onmousedown and onmouseup event hooks are removed, and the plug-in returns:

```
PreventAction(db, 'both', false)
db.onmousedown = ''
db.onmouseup = ''
return
```

### The StartTE() Subfunction

This function first checks the flag variable to see whether touch control has already been enabled. If it has, false is returned; otherwise, copies of the mouse cursor position are placed in temporary variables to compare later to see if the document body should be scrolled, like this:

```
var oldmousex = MOUSE_X
var oldmousey = MOUSE_Y
var tempmousex = MOUSE_X
var tempmousey = MOUSE_Y
```

Next, flag is set to true to indicate that touch control has been enabled, and setInterval() is called to set up repeating interrupts to DoTE():

```
flag = true
id = setInterval(DoTE, 10)
```

### The DoTE() Sub-subfunction

This function first checks whether the mouse button is currently held down and is within the bounds of the browser, like this:

```
if (MOUSE_DOWN && MOUSE_IN)
```

If the mouse button is either not down or not within the browser's bounds, the StopTE() subfunction is called to release the current scroll. Otherwise, a test is made to see whether the mouse has moved from the position that was stored in the variables tempmousex and tempmousey when StartTE() was first called:

```
if (MOUSE_X !== tempmousex || MOUSE_Y !== tempmousey)
```

If the mouse has moved, tempmousex and tempmousey are updated to the new mouse location, like this:

```
tempmousex = MOUSE_X
tempmousey = MOUSE_Y
```

Next, the window is scrolled by the difference between the current mouse location and the one that was stored in oldmousex and oldmousey when StartTE() was first called, like this:

```
window.scrollBy(oldmousex - MOUSE_X, oldmousey - MOUSE_Y)
```

This causes oldmousex and oldmousey to retain the location of the mouse at the point when the mouse button was clicked, and this location is compared to the current mouse location to determine the amount by which the document body should be scrolled.

However, the variables tempmousex and tempmousey are used only to see whether the mouse has moved since the last interrupt to the DoTE() sub-function and to decide whether a scroll is required. The scrolling is always relative to the values stored in oldmousex and oldmousey, not those in tempmousex and tempmousey.

### The StopTE() Subfunction

This function simply sets the flag variable to false to indicate that a scroll is not currently in operation and clears the repeating intervals. The document will not scroll again until the mouse button is held down once more—the same action as touching a touch screen.

### How To Use It

To use this plug-in, call it up with a value of 1 or true, like this:

```
TouchEnable(1)
```

To turn it off again, call it with a value of 0 or false, like this:

```
TouchEnable(0)
```

The following example shows how you can embed on and off controls for this feature in a web page, in a similar way to the one shown in Figure 13-8:

```
<div id="enabled" style="font size='2' face='Verdana'>
This webpage has been <i>touch enabled</i>. &nbsp;
<a href="javascript:TouchEnable(1)"
title="Turn on touchscreen control">Activate</a> &#183;
<a href="javascript:TouchEnable(0)"
title="Turn off touchscreen control">Deactivate</a> &#183;
<a href="javascript:ZoomDown('enabled', 1, 1, 1000); FadeOut('enabled', 1000);" title="Remove this panel"><</a>
<br /><font size='1' face='Verdana'>
When activated you can touch anywhere to scroll this page
using a touch screen.</font></div>
<script>
Location('enabled', 'fixed', 0, -100)
S('enabled').backgroundColor = '#eeeeaa'
S('enabled').padding = '2px 5px 2px 5px'
S('enabled').border = 'dotted black 1px'
Opacity('enabled', 0)
GoToEdge('enabled', 'top', 50)
FadeIn('enabled', 1000)
</script>
```

Just add this code to any existing web page that is long enough to require scrolling.
