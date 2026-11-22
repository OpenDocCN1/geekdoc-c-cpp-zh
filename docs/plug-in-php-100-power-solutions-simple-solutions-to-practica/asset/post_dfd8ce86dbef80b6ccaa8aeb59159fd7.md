
## The Plug-in

```
function GetWindowHeight()
{
 var de = document.documentElement
 if (BROWSER == 'IE')
 {
 var barwidth = de.scrollWidth > de.clientWidth ? 17 : 0
 return window.innerHeight - barwidth
 }
 return de.clientHeight || document.body.clientHeight
}
```

### GoToEdge()

These plug-ins are starting to come together in such a way that it's now easy to build a plug-in that will move one or more objects to one of the edges of the browser, which is what this one does: it allows you to move objects to the top, left, right, or bottom edges of the browser, as shown in Figure 4-9.

### About the Plug-in

This plug-in locates one or more objects at one of the four edges of the browser window. It requires the following arguments:

- **id** An object, an object ID, or an array of objects or object IDs
- **where** The edge to which the object or objects should be moved, out of 'top', 'bottom', 'left', or 'right'
- **percent** The distance from the left or top of the browser depending on the value in where

![](img/faacab81da20861e0f8059a56e67dfa4_116_0.png)

Figure 4-9 Attaching GIF images to different edges of the browser

### Variables, Arrays, and Functions

| j | Local integer for indexing into id if it is an array |
|---|---|
| width | Local variable containing the width of the browser, less than that of id |
| height | Local variable containing the height of the browser, less than that of id |
| amount | Local variable containing percent as a percent |
| TP, BM, LT and RT | Global variables with the values 'top', 'bottom', 'left', and 'right' |
| GetWindowWidth() | Plug-in to return the browser width |
| GetWindowHeight() | Plug-in to return the browser height |
| W() | Plug-in to return the width of an object |
| H() | Plug-in to return the height of an object |
| GoTo() | Plug-in to move an object to a new location |

### How It Works

Like many others, this plug-in supports the passing of an object, an object ID, or an array of objects and/or object IDs. This is managed by the initial `if()` section, which determines whether id is an array using the `instanceof` operator. If it is, then each element of the array is recursively passed to the same function, along with the values of where and percent. Once all have been processed, the function then returns.

After the three local variables width, height, and amount are assigned values representing the amount of width and height remaining in the browser window (after the width and height of the object are taken into account). This is done by fetching the width and height of the browser window using the GetWindowWidth() and GetWindowHeight() plug-ins and then subtracting the object's width from one and its height from the other, as determined by calls to W() and H().

The variable amount is set to percent / 100 so that it can be used as a multiplier. For example, if percent has a value of 40, then dividing it by 100 assigns it the value of 0.40, which can then be multiplied by any number to reduce it to 40 percent of its original value. In this case, the multiplier determines how far along an edge the object should appear.

Next, a switch() statement tests the four allowed argument values for where, which are 'top', 'bottom', 'left', or 'right'. The shorthand global variables equivalents of TP, BM, LT, and RT are used in place of these values to make the code shorter and clearer. A break command ends each subsection of the switch() statement except for the final one, where it is not required because program flow will continue on the next line down anyway.

Depending on which of the four values has been passed in where, the local variables x and y are set to align the object in id right up against the edge specified. The object is also displayed at a position between 0 and 100 percent along (or down), according to the value in percent. Finally, a call to GoTo() is made to move the object to the new location.

There are many uses for this plug-in; one in particular is a dock bar, similar to the one used at the bottom of the screen on the Apple OS X operating system, with a row or column of expanding and collapsing icons. Plug-in 66, DockBar() provides exactly this functionality for any web page.

### How To Use It

To use this plug-in, pass an object to it along with details on where to display it, as in the following example, which displays four different icons, one per edge:

```
<img id='i1' src='i1.gif' />
<img id='i2' src='i2.gif' />
<img id='i3' src='i3.gif' />
<img id='i4' src='i4.gif' />
```

```
<script>
window.onload = function()
{
    ids = Array('i1', 'i2', 'i3', 'i4')
    Position(ids, FIX)
    GoToEdge('i1', TP, 50)
    GoToEdge('i2', BM, 10)
    GoToEdge('i3', LT, 33)
    GoToEdge('i4', RT, 66)
}
</script>
```

In the first section of HTML, four GIF images are loaded in, with each given a different ID. Then, in the `<script>` section the array ids is populated with these IDs so that the following `Position()` command can set all of them to have a `style.position` of 'fixed'. This means they will stay where they are put, even if the browser page scrolls.

Finally, each image is attached to a different edge using four different calls to `GoToEdge()`. The top one is 50 percent in, the bottom 10 percent in, the left 35 percent down, and the right 66 percent down.

> NOTE As with all of this book's examples, you can download this plug-in and all associated content (such as the images used) from the companion website at pluginjavascript.com.

### The Plug-in

```
function GoToEdge(id, where, percent)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
            GoToEdge(id[j], where, percent)
        return
    }

    var width = GetWindowWidth() - W(id)
    var height = GetWindowHeight() - H(id)
    var amount = percent / 100

    switch(where)
    {
        case TP: var x = width * amount
        var y = 0
        break
        case BM:
            var x = width * amount
            var y = height
            break
        case LT:
            var x = 0
            var y = height * amount
            break
        case RT:
            var x = width
            var y = height * amount
    }
    GoTo(id, x, y)
}
```

## 28 Center(X)

Another very useful function is to center an object, which is what this plug-in does. By using the browser width and object width it moves an object horizontally to exactly the center of the browser. Figure 4-10 shows a div that has been centered horizontally using this plug-in.

### About the Plug-in

This plug-in centers an object (or objects) on a horizontal axis. It requires the following argument:

- **id** An object, an object ID, or an array of objects or object IDs

![](img/faacab81da20861e0f8059a56e67dfa4_119_0.png)

Figure 4-10 Centering a div horizontally

### Variables, Arrays, and Functions

| j | Local integer variable for indexing into id if it is an array |
|---|---|
| left | The style.left property of object |
| SCROLL_X | Global variable containing the number of pixels by which the browser has scrolled horizontally |
| GetWindowWidth() | The available width of the browser window, taking into account any scroll bars |
| W() | Plug-in to fetch an object's width |
| Px() | Plug-in to append the suffix 'px' |

### How It Works

This plug-in allows arrays of objects and/or object IDs, as well as single objects or object IDs. It does this by using the `instanceof` operator to tell whether `id` is an array and, if it is, it iterates through the array using the local variable `j` as an index, recursively calling itself with the single element values. Upon completion, the `if ()` section of code returns.

In the second part of the plug-in, the `S()` plug-in sets the object's style.left property to the correct value (using a call to `Px()`) to add the 'px' suffix to center the object horizontally.

The correct value is determined by looking up the width of the window (less 17 if there's a scroll bar), minus the width of `id`. This value is then divided by 2. For example, if the window is 600 pixels wide and the object is 100 (and there is no scroll bar), the value is determined by subtracting 100 from 600, which equals 500; and this number is divided by 2 to get a final result of 250. Therefore, an offset of 250 pixels from the left will be exactly an object of 100 pixels width in a 600-pixel wide browser. If there is a scroll bar, the values become 583 - 100 / 2, which equals 241.5. The `Math.round()` call deals with a fractional result, which in this case is rounded up to 242.

If the browser has not scrolled, this is all the calculation that is needed. However, because the horizontal offset is from the left edge of the document (not the window), if there has been a horizontal scroll the object will be displayed left of center by the amount of the scrolling. Therefore, the global variable `SCROLL_X` is added to the calculated value in order to place the object exactly between the left and right hand edges of the window.

### How To Use It

To center an object, as long as it is capable of being moved, just call `CenterX()` in the following manner, which creates a simple div and then centers it:

```html
<div id="test" style="position:absolute; ...">Test div</div>
<script>
window.onload = function()
{
    Locate("test", ABS, 20, 20)
    Resize("test", 100, 100)
    S("test").border = "solid " + Px(1)
    CenterX("test")
}
</script>
```
