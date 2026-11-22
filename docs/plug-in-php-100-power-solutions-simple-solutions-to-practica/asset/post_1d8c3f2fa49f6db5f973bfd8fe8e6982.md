
The HTML section of this example places three images on the screen and assigns them unique IDs. The <script> section then uses the Locate() plug-in to give them all a position: absolute and places them overlapping each other, along the top of the browser.
The final three lines call up a different Deflate() effect on each, which is achieved by passing different values of the second and third parameters. The first image shrinks only in a horizontal direction because the two width and height parameters are 1 and 0. The middle image has width and height parameters of 1 and 1, so it shrinks in both directions. The last image has width and height parameters of 0 and 1 and shrinks only in a vertical direction.
The final two parameters of 2000 and 0 cause the animations to take 2000 milliseconds each (although they run concurrently), and the 0 specifies that they are not interruptible.

## The Plug-in

```
function Deflate(id, w, h, msecs, interruptible, CB)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
            Deflate(id[j], w, h, msecs, interruptible, CB)
        return
    }

    if (iw) ResizeWidth(id, W(id))
    if (ih) ResizeHeight(id, H(id))

    if (O(id).DF_Flag)
    {
        if (O(id).DF_Int) return
        else clearInterval(O(id).DF_ID)
    }
    else
    {
        if (w) O(id).DF_OldW = W(id)
        if (h) O(id).DF_OldH = H(id)
        O(id).DF_Count = msecs / INTERVAL
    }

    var stepw = O(id).DF_OldW / (msecs / INTERVAL)
    var steph = O(id).DF_OldH / (msecs / INTERVAL)
    S(id).overflow = 'hidden'
    O(id).Deflated = true
    O(id).DF_Flag = true
    O(id).DF_Int = interruptible
    O(id).DF_ID = setInterval(DoDeflate, INTERVAL)

function DoDeflate()
{
    if (w) ResizeWidth(id, stepw * O(id).DF_Count)
    if (h) ResizeHeight(id, steph * O(id).DF_Count)

    if (O(id).DF_Count-- < 1)
    {
        O(id).DF_Flag = false
        if (w) ResizeWidth(id, 0)
        if (h) ResizeHeight(id, 0)
        clearInterval(O(id).DF_ID)
        if (typeof CB != undefined) eval(CB)
    }
}
```

## Reflate()

This is the companion plug-in to `Deflate()`. With it, you can expand a deflated object back to its original dimensions over a specified period of time, with a choice of three different animation types. In Figure 6-4, a div has been added to the example in the `Deflate()` plug-in with which you can deflate or reflate the objects.

![](img/faacab81da20861e0f8059a56e67dfa4_176_0.png)

FIGURE 6-4 Both the plug-ins Deflate() and Reflate() are attached to mouse events.

### About the Plug-in

This plug-in takes an object (or an array of objects) and reinflates it to its original dimensions after it was deflated using the `Deflate()` plug-in. You can call this plug-in only on objects that have been previously deflated, otherwise the call will be ignored. It takes the following arguments:

- **id** An object, an object ID, or an array of objects and/or object IDs
- **w** If `true` or `1`, the object’s width will expand to its original value
- **h** If `true` or `1`, the object’s height will expand to its original value
- **msecs** The number of milliseconds the animation should take
- **interruptible** If `true` (or `1`), this plug-in can be interrupted by a new call on the same object; otherwise, if `false` (or `0`), the call is uninterruptible

### Variables, Arrays, and Functions

| j | Local variable to index into id if it is an array |
|---|---|
| stepw | Local variable containing the amount of horizontal change per frame |
| steph | Local variable containing the amount of vertical change per frame |
| width | Local variable containing the width to which id should be changed at each step |
| height | Local variable containing the height to which id should be changed at each step |
| DF_Flag | Property of id that is true if a Deflate() call is in progress |
| DF_Int | Property of id containing true if the deflation is interruptible |
| DF_ID | Property of id that clears an interrupt with clearInterval() |
| DF_OldW | Property of id containing the unshrunk width of id |
| DF_OldH | Property of id containing the unshrunk height of id |
| DF_Count | Property of id that counts the number of frames in the animation |
| Deflated | Property of id set to true if it has been deflated—used by the DeflateToggle() plug-in |
| INTERVAL | Global variable with the value 30 |
| setInterval() | Function to set up repeating interrupts |
| clearInterval() | Function to stop repeating interrupts |
| DoReflate() | Subfunction to perform the animation |
| Resize() | Plug-in to resize an object |

### How It Works

This plug-in works in a very similar way to the Deflate() plug-in with two main differences. First, if the Deflated property of id is not true, the plug-in returns because the object cannot be reinflated. Here is the piece of code that does that:

```
if (!O(id).Deflated) return
```

Second, instead of DF_Count counting down from the maximum step count to zero, it counts upward from 0 and so is initialized to a value of zero in this plug-in (as opposed to the value it is assigned with msecs / INTERVAL in the Deflate() plug-in). The DoReflate() subfunction uses the following statement to increment the DF_Count property each frame of the animation (instead of decrementing, as in the doDeflate() subfunction of Deflate()):

```
if (O(id).DF_Count++ >= msecs / INTERVAL)
```

The Deflated property of id that indicates whether an object is deflated or inflated is set to false by this plug-in (rather than true, as with Deflate()), but the rest of the code is virtually the same, so please read the details on Deflate() for further details.

### How To Use It

You should call this plug-in on an object only after the object has been deflated using the Deflate() plug-in. If you try to use it on an object that hasn’t yet been deflated, the plug-in will simply return.

The following example is expanded from the one in the Deflate() plug-in section. It has a div inserted before the images that you can pass the mouse over to either deflate or reflate the images:

```
<span id='d'>Mouseover Me</span>
```

```
<img id='p1' src='photo1.jpg' />
<img id='p2' src='photo2.jpg' />
<img id='p3' src='photo3.jpg' />
```

```
<script>
window.onload = function()
{
Locate('p1', ABS, 0, 30)
Locate('p2', ABS, 160, 30)
Locate('p3', ABS, 320, 30)
O('d').onmouseover = down
O('d').onmouseout = up
function down()
{
Deflate('p1', 1, 0, 2000, 1)
Deflate('p2', 1, 1, 2000, 1)
Deflate('p3', 0, 1, 2000, 1)
}
function up()
{
    Reflate('p1', 1, 0, 2000, 1)
    Reflate('p2', 1, 1, 2000, 1)
    Reflate('p3', 0, 1, 2000, 1)
}
</script>
```

This example replaces the direct calls to the Deflate() plug-in with a pair of new functions, down() and up(). These are attached to the onmouseover and onmouseout events of the span displaying the text ‘Mouseover Me’, so that when you move the mouse over the text the objects deflate, and when you move it away, they inflate.

The calls to the two plug-ins have their final parameter set to 1. This is the interruptible argument, and, therefore, interrupting of the plug-in has been enabled. This means that the example is very responsive and the animations occur immediately upon moving the mouse in or out of the span, taking into account the current amount of deflation or reflation to smoothly inverse the previous animation.

### The Plug-in

```
function Reflate(id, w, h, msecs, interruptible, CB)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
            Reflate(id[j], w, h, msecs, interruptible, CB)
        return
    }

    if (!O(id).Deflated) return
    else if (O(id).DF_Flag)
    {
        if (!O(id).DF_Int) return
        else clearInterval(O(id).DF_ID)
    }
    else O(id).DF_Count = 0

    var stepw = O(id).DF_OldW / (msecs / INTERVAL)
    var steph = O(id).DF_OldH / (msecs / INTERVAL)

    O(id).DF_Flag = true
    O(id).Deflated = false
    O(id).DF_Int = interruptible
    O(id).DF_ID = setInterval(DoReflate, INTERVAL)
}
function DoReflate()
{
    if (w) ResizeWidth(id, stepw * O(id).DF_Count)
    if (h) ResizeHeight(id, steph * O(id).DF_Count)

    if (O(id).DF_Count++ >= msecs / INTERVAL)
```
