
### Figure 8-2
Attaching four different Popup() effects to avatars

![](img/faacab81da20861e0f8059a56e67dfa4_246_0.png)

Each avatar has a different Popup() style attached to its onmouseover event and will disappear in different ways as you pass your mouse over them.

### About the Plug-in

This plug-in takes an object and then removes it from the browser in one of a variety of styles. It requires the following arguments:

- `id` An object or object ID or an array of objects and/or object IDs
- `type` The type of pop-down—out of 'fade', 'inflate', 'zoom', or 'instant'
- `w` If true or 1, the width of the object (where applicable) will reduce
- `h` If true or 1, the height of the object (where applicable) will reduce
- `msecs` The number of milliseconds the transition should take, except for the type 'instant', which uses no timing
- `interruptible` If true or 1, the plug-in can be interrupted with another call on the same object

### Variables, Arrays, and Functions

| j | Local variable for iterating though id if it is an array |
| --- | --- |
| PO_IsUp | Property of id that is false if it is popped down, otherwise it is popped up |
| FadeOut() | Plug-in to fade out an object over time |
| Deflate() | Plug-in to reduce an object's dimensions over time |
| ZoomDown() | Plug-in to zoom down an object around its center point |
| Hide() | Plug-in to hide an object so it does not appear in the browser |
| InsVars() | Plug-in to insert values into a string |

### How It Works

This plug-in starts with the standard code that iterates through id if it is an array and recursively passes each element back to itself to be dealt with individually, as follows:

```
if (id instanceof Array)
{
    for (var j = 0 ; j < id.length ; ++j)
        PopDown(id[j], type, w, h, msecs, interruptible)
    return
}
```

Next, a group of four if() ... else if() statements check for the different types of pop-down requested in the argument type, like this:

```
if (type == 'fade')
{
    FadeOut(id, msecs, interruptible,
        InsVars("Hide('*1')", id))
}
else if () ...
```

This first section calls the FadeOut() plug-in and passes the callback function name of Hide(), with id as its argument, so that the object will be hidden after it has faded. The other sections call up Deflate() and ZoomDown() in the same way and with the same callback string, with the final section simply calling the Hide() plug-in when the type of pop-down requested is 'instant'.

Finally, the PO_IsUp property of id is set to false to indicate to other plug-ins that the object (or is on the process of being) popped down.

### How to Use It

Using this plug-in is as simple as passing an object (or an array of objects), along with the pop-down type you want, out of 'fade', 'inflate', 'zoom', or 'instant'. If type is either 'inflate' or 'zoom', you also need to specify whether the width or height (or both) dimensions should be modified. If type is either 'fade' or 'instant', you can pass any values for these arguments, such as 0 or null, as they will be ignored. Finally, you specify the length of time in milliseconds the pop-down should take (if it's not 'instant') and whether the plug-in can be interrupted.

Here's an example that displays four images and attaches a different style of pop-down to each:

```
<center><a href=example61.html>Reload</a></center> <br /> <br />
<img id='a1' src='avatar1.jpg' />&nbsp; &nbsp;
<img id='a2' src='avatar2.jpg' />&nbsp; &nbsp;
<img id='a3' src='avatar3.jpg' />&nbsp; &nbsp;
<img id='a4' src='avatar4.jpg' /></center>
<script>
window.onload = function()
{
    O('a1').onmouseover = function() { PopDown('a1','fade', 1,1,500,0) }
    O('a2').onmouseover = function() { PopDown('a2','inflate',1,0,500,0) }
    O('a3').onmouseover = function() { PopDown('a3','zoom', 1,1,500,0) }
    O('a4').onmouseover = function() { PopDown('a4','instant',1,1,500,0) }
}
</script>
```

The HTML section centers a group of four images and gives them unique IDs. A link is also made to reload the page. Next, in the <script> section, four different calls to PopDown() are attached to the different onmouseover events of the images.

When you pass your mouse over any image it will pop down and then hide, and the other images will all move in to take up the space it previously occupied. This is why there is the "Reload" link above them, so that you can reload the example and watch it again.

Take some time to play with each type of pop-down and note what's different about them. For example, the deflate() plug-in reduces the object's dimensions in real time, causing the other objects to reposition as the object is deflating, whereas the ZoomDown() plug-in first zooms the object down and then collapses its width and height. You may also wish to experiment with the w and h arguments to see how they change the type of pop-down effect.

### The Plug-in

```
function PopDown(id, type, w, h, msecs, interruptible)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
            PopDown(id[j], type, w, h, msecs, interruptible)

        return
    }

    if (type == 'fade')
    {
        FadeOut(id, msecs, interruptible,
            InsVars("Hide('*1')", id))
    }
    else if (type == 'inflate')
    {
        Deflate(id, w, h, msecs, interruptible,
            InsVars("Hide('*1')", id))
    }
    else if (type == 'zoom')
    {
        ZoomDown(id, w, h, msecs, 1, interruptible,
            InsVars("Hide('*1')", id))
    }
    else if (type == 'instant') Hide(id)

    O(id).PO_IsUp = false
}
```

## Plug-In 62 PopUp()

This is the partner plug-in for PopDown(). With it, you can pop an object up that has previously been popped down. Figure 8-3 extends the one in the PopDown() plug-in by providing four spans, which you can pass the mouse over and out of to pop an object down and back up again.

### About the Plug-in

This plug-in takes an object and then restores its state using one of a variety of styles. It requires the following arguments:

- **id** An object or object ID or an array of objects and/or object IDs
- **type** The type of pop-up, out of 'fade', 'inflate', 'zoom', or 'instant'
- **w** If true or 1, the width of the object (where applicable) will expand
- **h** If true or 1, the height of the object (where applicable) will expand
- **msecs** The number of milliseconds the transition should take, except for the type 'instant', which uses no timing
- **interrupt** If true or 1, the plug-in can be interrupted with another call on the same object

### Variables, Arrays, and Functions

| j | Local variable for iterating though id if it is an array |
| --- | --- |
| PO_IsUp | Property of id that is false if it is popped down, otherwise it is popped up |
| FadeIn() | Plug-in to fade in an object over time |
| Relate() | Plug-in to expand an object's dimensions over time |
| ZoomRestore() | Plug-in to zoom up an object around its center point |
| Hide() | Plug-in to show an object that has been hidden |
| InsVars() | Plug-in to insert values into a string |

Figure 8-3 With this plug-in you can pop objects back up again.

![](img/faacab81da20861e0f8059a56e67dfa4_249_0.png)

### How It Works

This plug-in has the usual code at the start that iterates through id if it is an array and recursively passes each element back to itself to be dealt with individually, as follows:

```
if (id instanceof Array)
{
    for (var j = 0 ; j < id.length ; ++j)
        PopUp(id[j], type, w, h, msecs, interruptible)
    return
}
```

Next, since the object will previously have been hidden using the Hide() plug-in, it is shown by calling Show():

```
Show(id)
```

This is all that needs to be done at this point if type is 'instant'. If it isn't, a group of if ... else if() statements call one of the FadeIn(), Relate(), or ZoomRestore() plug-ins, depending on the value in type, as follows:

```
if (type == 'fade')
    FadeIn(id, msecs, interruptible)
else if (type == 'inflate')
    Relate(id, w, h, msecs, interruptible)
else if (type == 'zoom')
    ZoomRestore(id, w, h, msecs, 1, interruptible)
```

Finally, the PO_IsUp property of id is set to true to indicate to other plug-ins that the object is (or is in the process of being) popped up.

```
O(id).PO_IsUp = true
```

### How To Use It

You use this plug-in in the same manner as PopDown() to restore an object to its original state. Following is an example that expands on the PopDown() plug-in to make the images pop both down and up again:

```
<center>
<span id='11'>Image 1</span> |
<span id='12'>Image 2</span> |
<span id='13'>Image 3</span> |
<span id='14'>Image 4</span>
<br />
<img id='a1' src='avatar1.jpg' align='left' />
<img id='a2' src='avatar2.jpg' align='left' />
<img id='a3' src='avatar3.jpg' align='left' />
<img id='a4' src='avatar4.jpg' align='left' />
```
