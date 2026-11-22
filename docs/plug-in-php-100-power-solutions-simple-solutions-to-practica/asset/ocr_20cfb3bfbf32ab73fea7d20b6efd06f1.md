# Variables, Arrays, and Functions

| j | Local variable for indexing into id if it is an array |
| Deflated | Property of id that is true if id is deflated |
| Deflate() | Plug-in to deflate an object to 0 width by 0 height |
| Reflate() | Plug-in to reflate an object to its original dimensions |

# How It Works

This plug-in uses the standard recursive techniques of many of the others to determine whether id is an array and if it is, to pass each element of the array recursively back to the same function to be dealt with individually, as follows:

```
if (id instanceof Array)
{
    for (var j = 0 ; j < id.length ; ++j)
        DeflateToggle(id[j], w, h, msecs, interruptible, CB)
    return
}
```

After that there are just two statements, the first of which tests the Deflated property of id. If it is true, the object has been (or is in the process of being) deflated, so the Reflate() plug-in is called. Otherwise, the object is inflated (or is in the process of being reinflated), so the Deflate() plug-in is called, like this:

```
if (O(id).Deflated)    Reflate(id, w, h, msecs, interruptible, CB)
else                  Deflate(id, w, h, msecs, interruptible, CB)
```

# How To Use It

You can use this plug-in to replace having to call both of the Deflate() and Reflate() plug-ins and to save having to track their deflated/inflated states. The following code is similar to the previous example in the Reflate() section, except that it is shorter because it uses DeflateToggle() instead of both the Deflate() and Reflate() plug-ins:

```
<span id='d'>Mouseover Me</span>

<img id='p1' src='photo1.jpg' />
<img id='p2' src='photo2.jpg' />
<img id='p3' src='photo3.jpg' />

<script>
window.onload = function()
{
    Locate('p1', ABS, 0, 30)
    Locate('p2', ABS, 160, 30)
    Locate('p3', ABS, 320, 30)
    Deflate('p2', 1, 0, 1, 1)

    O('d').onmouseover = toggle
    O('d').onmouseout = toggle
```