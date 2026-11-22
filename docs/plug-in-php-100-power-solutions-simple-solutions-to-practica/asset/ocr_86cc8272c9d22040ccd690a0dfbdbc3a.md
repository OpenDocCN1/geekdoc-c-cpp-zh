Then, if this is the first time the plug-in has been called, a new div object with the ID of 'LB_DIV' is created and appended to the HTML for use as the darkened frame around id—otherwise, the div has previously been created so this code is skipped:

```
if (!$('LB_DIV'))
{
    var newdiv = document.createElement('div')
    newdiv.setAttribute('id', 'LB_DIV')
    document.body.appendChild(newdiv)
}
```

Next, the overflow property of the document.body is set to 'hidden' to disable scrolling the web page, then both the frame and id are hidden with a call to Hide(). This is so that they can both be moved about and otherwise modified without these actions being seen by the user.

After that, the frame is moved to the top left of the browser and resized to fill the entire window, and its zIndex property is set to the highest value used so far (held in ZINDEX), like this:

```
$(document.body).overflow = HID
Hide(Array(id, 'LB_DIV'))
Locate('LB_DIV', ABS, 0, 0)
Resize('LB_DIV', GetWindowWidth(), GetWindowHeight())
$('LB_DIV').zIndex = ZINDEX
```

Having set up the frame, id is processed next by setting its opacity to 0, which releases it from the HTML by calling Position() to set its style position attribute to 'absolute'. Next, its zIndex is set to a value that is 1 higher than the frame's, and the ZINDEX global variable is also incremented to contain this higher value:

```
Opacity(id, 0)
Position(id, ABS)
$(id).zIndex = ++ZINDEX
```

With both objects now prepared, the Show() plug-in is called to re-enable the objects in the browser, and id is centered. Next, the new div (with the ID 'LB_DIV') is faded to the value in opacity over msecs milliseconds, id is faded in to an opacity of 100, and the background color of the frame is faded between col1 and col2 over the same time period, like this (remembering that FadeIn() fades an object from 0 percent to 100 percent opacity):

```
Show(Array(id, 'LB_DIV'))
Center(id)
Fade('LB_DIV', 0, opacity, msecs)
FadeIn(id, msecs, 0)
FadeFade('LB_DIV', col1, col2, 'back', msecs, 1)
```

Finally, in the display section of code, the onclick event of id is set to call up the DismissLB() subfunction when clicked, as follows:

```
$(id).onclick = DismissLB
```