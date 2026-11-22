# The ContextDown Sub-subfunction

This function monitors the position of the mouse by checking the MOUSE_X and MOUSE_Y global variables:

```
if (MOUSE_X < x || MOUSE_X > (x + W(contents)) ||
    MOUSE_Y < y || MOUSE_Y > (y + H(contents)))
```

If the mouse pointer is not within the boundaries of contents, the object is popped down and the repeating interrupts are stopped with a call to clearInterval(), passing it the value in the property ContextID that was saved when setInterval() was called. Also, the property PO_isUp is set to false because contents has now been popped down:

```
PopDown(contents, type, w, h, msecs, 1)
clearInterval(O(contents).Context_ID)
O(contents).PO_isUp = false
```

If the mouse is still within the bounds of contents, the function returns to be called again in another INTERVAL milliseconds.

Note With a little tweaking, this plug-in could easily be adapted to create a slight buffer around the context menu so the menu won't disappear if the mouse goes slightly outside the boundary.

# How To Use It

To use this plug-in, use HTML (and CSS if you wish) to create an attractive menu (or whatever object you want the right-click to call up), and pass it to the plug-in, along with the object to which it should be attached, the type of pop-up transition to use, and the time the transition should take.

Here's an example that creates a simple menu for a hardware store:

```
<center><h1>Tom's Hardware</h1>
Right click anywhere for the main menu</center>

<span id="menu" style="center">
<font face="Arial" size="12"><b>
<font size="-3" color="#000d7d">
&nbspnbsp;Tom's Hardware&nbspnbsp;</font></b></font>
<a href="#">Kitchen</a><br />
<a href="#">Bathroom</a><br />
<a href="#">Furniture</a><br />
<a href="#">Lighting</a><br />
<a href="#">Flooring</a><br />
<a href="#">Decorating</a><br />
<a href="#">Electrical</a><br />
<a href="#">Plumbing</a><br />
<a href="#">Tools</a><br />
<a href="#">Gardening</a><br />
<a href="#">Offers</a></span>
</center></span>
```