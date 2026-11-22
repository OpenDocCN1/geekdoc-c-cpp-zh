

```javascript
window.onload = function()
{
    Position('d', 'absolute')
    CenterX('d')

    O('11').onmouseover = function() { PopDown('a1','fade', 1,1,500,1) }
    O('12').onmouseover = function() { PopDown('a2','inflate',1,0,500,1) }
    O('13').onmouseover = function() { PopDown('a3','zoom',   1,1,500,1) }
    O('14').onmouseover = function() { PopDown('a4','instant',1,1,500,1) }

    O('11').onmouseout  = function() { PopUp('a1' ,'fade',   1,1,500,1) }
    O('12').onmouseout  = function() { PopUp('a2' ,'inflate',1,0,500,1) }
    O('13').onmouseout  = function() { PopUp('a3' ,'zoom',   1,1,500,1) }
    O('14').onmouseout  = function() { PopUp('a4' ,'instant',1,1,500,1) }
}
```

As well as displaying the four images, the HTML section now includes four spans that you can pass the mouse over and out of to make the associated images pop down and back up again. The images have their alignment set to make them line up beside each other, and they are placed in a div that is centered by a statement in the <script> section.

Also, in the <script> section, there are four more statements that attach PopUp() plug-ins to the onmouseout events of the spans.

### The Plug-in

```javascript
function PopUp(id, type, w, h, msecs, interruptible)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
            PopUp(id[j], type, w, h, msecs, interruptible)
        return
    }

    Show(id)

    if (type == 'fade')
        FadeIn(id, msecs, interruptible)
    else if (type == 'inflate')
        Reflate(id, w, h, msecs, interruptible)
    else if (type == 'zoom')
        ZoomRestore(id, w, h, msecs, 1, interruptible)

    O(id).PO_IsUp = true
}
```

### PopToggle()

With this plug-in, you can cut down on a lot of code by calling it whenever you want to reverse the pop-down or up state of an object. Figure 8-4 shows the result of optimizing the code from the PopUp() plug-in section to use only this plug-in.

### Figure 8-4
With PopToggle()
you can
substantially
optimize your code.

![](img/faacab81da20861e0f8059a56e67dfa4_252_0.png)

### About the Plug-in

This plug-in takes an object and then toggles its state between popped up and down using one of a variety of styles. It requires the following arguments:

- **id** An object or object ID or an array of objects and/or object IDs
- **type** The type of pop-up or pop-down, out of ‘fade’, ‘inflate’, ‘zoom’, or ‘instant’
- **w** If true or 1, the width of the object (where applicable) will be modified
- **h** If true or 1, the height of the object (where applicable) will be modified
- **msecs** The number of milliseconds the transition should take, except for the type ‘instant’, which uses no timing
- **interruptible** If true or 1, the plug-in can be interrupted with another call on the same object

### Variables, Arrays, and Functions

| j | Local variable for iterating through id if it is an array |
|---|---|
| PO_IsUp | Property of id that is false if it is popped down, otherwise it is popped up |
| PopDown() | Plug-in to pop down an object |
| PopUp() | Plug-in to pop up an object |

### How It Works

This plug-in starts with the code used by many plug-ins to iterate through id if it is an array and recursively pass each element back to itself to be processed individually, like this:

```javascript
if (id instanceof Array)
{
    for (var j = 0 ; j < id.length ; ++j)
        PopToggle(id[j], type, w, h, msecs, interruptible)
    return
}
```

Next, the PO_IsUp property of id is tested to see whether it has a value. If its type is UNDEF (or ‘undefined’) then it doesn’t, and the object has to be popped down (since it hasn’t been popped down yet), so PO_IsUp is set to true, like this:

```javascript
if (typeof O(id).PO_IsUp == UNDEF)
O(id).PO_IsUp = true
```

Then a check is again made on PO_IsUp now that it must have a value of either true or false. If it is true, the PopDown() plug-in is called; otherwise, the object is already popped down so the PopUp() plug-in is called, as follows:

```javascript
if (O(id).PO_IsUp) PopDown(id, type, w, h, msecs, interruptible)
else PopUp(id, type, w, h, msecs, interruptible)
```

### How To Use It

To use this plug-in, pass it an object and the type of pop-up and down effect to use, out of ‘fade’, ‘inflate’, ‘zoom’, or ‘instant’. Then decide whether the width, height, or both dimensions will resize (if applicable), how long the transition should take, and whether it can be interrupted, like this:

```javascript
PopToggle('object', 'inflate', 0, 1, 500, 0)
```

Here’s an example that rewrites the code used in the previous pop-in example to significantly shorten it:

```html
<center>
<span id='11'>Image 1</span> |
<span id='12'>Image 2</span> |
<span id='13'>Image 3</span> |
<span id='14'>Image 4</span>
</center>
<br /><br /><div id='d'>
<img id='a1' src='avatar1.jpg' align='left' />
<img id='a2' src='avatar2.jpg' align='left' />
<img id='a3' src='avatar3.jpg' align='left' />
<img id='a4' src='avatar4.jpg' align='left' /></div></center>
<script>
window.onload = function()
{
Position('d', 'absolute')
CenterX('d')
O('11').onmouseover = O('11').onmouseout = fade
O('12').onmouseover = O('12').onmouseout = inflate
O('13').onmouseover = O('13').onmouseout = zoom
O('14').onmouseover = O('14').onmouseout = instant
}
</script>
```

```javascript
function fade() { PopToggle('a1', 'fade', 1, 1, 500, 1) }
function inflate() { PopToggle('a2', 'inflate', 1, 0, 500, 1) }
function zoom() { PopToggle('a3', 'zoom', 1, 1, 500, 1) }
function instant() { PopToggle('a4', 'instant', 1, 1, 500, 1) }
</script>
```

The HTML section is unchanged, but the <script> uses a technique I haven't shown you yet, which is to assign both the onmouseover and onmouseout events to the same function, using a single statement, like this:

```javascript
O('11').onmouseover = O('11').onmouseout = fade
```

This works because these events are readable as well as writable, so the onmouseout event is first assigned to the fade() function, and the onmouseover event is then assigned to the value in the onmouseover event.

This means only four statements are used in place of eight. Likewise, because PopToggle() can replace both the PopDown() and PopUp() plug-ins, only four functions are required to manage eight actions.

In fact, the functions can be attached to the events using inline, anonymous functions, but the line lengths would become rather long and less easy to edit.

### The Plug-in

```javascript
function PopToggle(id, type, w, h, msecs, interruptible)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
            PopToggle(id[j], type, w, h, msecs, interruptible)
        return
    }

    if (typeof O(id).PO_IsUp == UNDEF)
        O(id).PO_IsUp = true

    if (O(id).PO_IsUp) PopDown(id, type, w, h, msecs, interruptible)
    else PopUp(id, type, w, h, msecs, interruptible)
}
```

### FoldingMenu()

Using the pop-up and down features of the preceding plug-ins, it's possible to create professional looking folding menus, which is what this plug-in offers. With it, you can create a wide variety of different folding menus with different transition styles. For example, Figure 8-5 shows a folding menu with four headings, each with different sets of contents.

### Figure 8-5 Creating a folding menu side bar.

![](img/faacab81da20861e0f8059a56e67dfa4_255_0.png)

### About the Plug-in

The plug-in requires a pair of arrays of heading and contents objects and then displays a folding menu based on the styles and actions you supply. It takes the following arguments:

- **headings** An array of objects and/or object IDs
- **contents** An array of objects and/or object IDs
- **action** The menu action type, either 'hover' or 'click'
- **type** The type of transitions to use, out of 'fade', 'inflate', 'zoom', or 'instant'
- **multi** If true or 1, more than one contents section can be open at a time
- **w, h** If type is 'inflate' or 'zoom', these arguments specify whether the width, height, or both dimensions will be modified during transitions
- **msecs1** The transition time in milliseconds of popping down
- **msecs2** The transition time in milliseconds of popping up
- **interruptible** If true or 1, the PopUp() and PopDown() plug-in can be interrupted by another call on the same id

### Variables, Arrays, and Functions

| j | Local variable for iterating through the headings array |
| --- | --- |
| FO_C | Property of each heading containing the object in the contents array to which it refers |
| PO_IsUp | Property of each object in the contents array, which is false when an object is popped down, otherwise the object is popped up |
| cursor | Property of each heading's style object used for changing the mouse pointer when over the heading |

