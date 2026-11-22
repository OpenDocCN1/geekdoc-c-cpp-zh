| INTERVAL | Global variable with the value 30 |
| --- | --- |
| HID | Global variable with the value 'hidden' |
| setInterval() | Function to set up repeating interrupts |
| clearInterval() | Function to stop repeating interrupts |
| DoDeflate() | Subfunction to perform the animation |
| W() | Plug-in to fetch an object's width |
| H() | Plug-in to fetch an object's height |
| Resize() | Plug-in to resize an object |

# How It Works

This plug-in has a few different parts. The first part tests whether id is an array; if it is, it calls itself recursively with each element of id using the following code:

```
if (id instanceof Array)
{
    for (var j = 0 ; j < id.length ; ++j)
        Deflate(id[j], w, h, msecs, interruptible, CB)
    return
}
```

This allows many objects to be deflated at once, as long as they are passed to Deflate() in an array.

Next, the code has to take into account the fact that when only one dimension of an image is changed, most browsers will automatically modify the other one to keep the image at the same aspect ratio. However, in this case that feature is not wanted, so if either the horizontal or vertical width is not to be changed (as decided by the values in the w and h arguments), that dimension is given a fixed value representing its current length to replace its default value of 'auto'. This allows one dimension to be altered and the other will not change:

```
if (!w) ResizeWidth(id, W(id))
if (!h) ResizeHeight(id, H(id))
```

Next, if a deflate animation is already in progress on id (as determined by its DF_Flag property having a value of true or 1), its DF_int property is checked. This contains true or 1 if the animation may be interrupted; if it is not true or 1, the function returns. Otherwise, if any deflate interrupt is currently running, it is stopped with a call to clearInterval(). The code for these two actions is as follows:

```
if (O(id).DF_Flag)
{
    if (!id.DF_int) return
    else clearInterval(O(id).DF_IID)
}
```