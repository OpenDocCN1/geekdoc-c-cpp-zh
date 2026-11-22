```
<script>
window.onload = function()
{
    Locate('p1', ABS, 0, 0)
    Locate('p2', ABS, 160, 0)
    Locate('p3', ABS, 320, 0)
    Deflate('p1', 1, 0, 2000, 0)
    Deflate('p2', 1, 1, 2000, 0)
    Deflate('p3', 0, 1, 2000, 0)
}
</script>
```

The HTML section of this example places three images on the screen and assigns them unique IDs. The <script> section then uses the Locate() plug-in to give them all a position of absolute' and places them overlapping each other, along the top of the browser.
The final three lines call up a different Deflate() effect on each, which is achieved by passing different values of the second and third parameters. The first image shrinks only in a horizontal direction because the two width and height parameters are 1 and 0. The middle image has width and height parameters of 1 and 1, so it shrinks in both directions. The last image has width and height parameters of 0 and 1 and shrinks only in a vertical direction.
The final two parameters of 2000 and 0 cause the animations to take 2000 milliseconds each (although they run concurrently), and the 0 specifies that they are not interruptible.

# The Plug-in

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
```