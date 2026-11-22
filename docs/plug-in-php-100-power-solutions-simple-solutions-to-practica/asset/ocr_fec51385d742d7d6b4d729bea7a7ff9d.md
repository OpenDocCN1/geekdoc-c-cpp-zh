# About the Plug-in

This plug-in toggles the zoomed down state of an object. If it is zoomed down then the object is restored to its original dimensions; otherwise, the object is zoomed down to zero width and height. It requires the following arguments:

+   * **id** An object, an object ID, or an array of object IDs and/or object IDs
+   * **w** If true or 1, the object's width will be zoomed
+   * **h** If true or 1, the object's height will be zoomed
+   * **msecs** The number of milliseconds the animation should take
+   * **pad** If 0, the object will be moved during resizing so as to remain centered. If greater than 0, the object will be padded with CSS padding to retain its original dimensions as it zooms down. If -1, no padding will be applied and the object will not be moved during resizing.
+   * **interruptible** If true (or 1), this plug-in can be interrupted by a new call on the same object; otherwise, if false (or 0), the call is uninterruptible

# Variables, Arrays, and Functions

| j | Local variable for indexing into id if it is an array |
|---|---|
| ZO_Flag | Property of id that contains true if a zoom on id is in process |
| ZO_Int | Property of id that contains true if a zoom is interruptible |
| ZoomDown() | Property of id that contains true if it has been zoomed down |
| ZoomDown() | Plug-in to zoom an object down to zero width and height |
| ZoomRestore() | Plug-in to zoom an object back to its original dimensions |

# How It Works

This plug-in begins with the familiar code to iterate through id if it is an array and recursively call itself with each element to process it individually, as follows:

```
if (id instanceof Array)
{
    for (var j = 0 ; j < id.length ; ++j)
        ZoomRestore(id[j], w, h, msecs, pad, interruptible, CB)
    return
}
```

Next, the ZO_Flag property of id is tested. If it is true, a zoom is currently in progress on id so the ZO_Int property is then tested. If it is not true, the current zoom may not be interrupted, so the plug-in returns, using the following code:

```
if (o(id).ZO_Flag && !o(id).ZO_Int) return
```