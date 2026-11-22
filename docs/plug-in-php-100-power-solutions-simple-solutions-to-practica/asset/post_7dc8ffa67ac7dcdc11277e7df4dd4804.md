
## About the Plug-in

This plug-in returns the HTML code required to embed a YouTube video. It requires the following arguments:

- **video** A YouTube video identifier such as ‘apEZpYnN_Ig’
- **width, height** The width and height at which to display the video
- **hq** If ‘true’ (and it is available), the video is played in high quality
- **full** If ‘true’, the video is allowed to be viewed in full screen mode
- **auto** If 1, the video starts playing automatically

## Variables, Arrays, and Functions

| temp | Local variable containing the HTML to display the video |
| --- | --- |
| InsVars() | Plug-in to insert values into a string |

## How It Works

This plug-in begins by assigning to hq the query string to use to display a video in high quality (if the argument hq is 1 or true); otherwise, it is assigned the empty string:

```
if (hq) hq = '&amp;ap=2526fmt=3D18'
else hq = ''
```

The next four lines of code account for when one or both of the width or height arguments are omitted, assigning sensible default values to them that will display a video in a 4:3 aspect ratio, if required:

```
if (width && !height) height = width * 0.7500
if (!width && height) width = height * 1.3333
if (!width) width = 425
if (!height) height = 324
```

This means that, for example, if you want a video to be 300 pixels wide you can enter that for the width, and set the height to '', and that empty value will be calculated for you (it will be set to 225 in this case).

I will gloss over the remaining statements as they simply build the string variable temp using the various HTML parameters required and then return the string.

## How To Use It

To use this plug-in, you need to have prepared a container object such as a div or span and then pass this, along with the result of calling the plug-in, to the html() plug-in to insert the HTML code into the object. The following example shows how:

```
<span id='movie'></span>
<script>
window.onload = function()
{
 Html('movie', EmbedYouTube('apEzPYnN_Ig', 320, 240,
 'true', 'true', 1))
}
</script>
```

All you have to decide is the width and height for the video and whether to allow high quality, full screen, and auto starting. At the most basic, you can issue a simple call such as the following to place the video in a web page, ready for the user to click its Play button:

```
Html('movie', EmbedYouTube('apEzPYnN_Ig'))
```

## The Plug-in

```
function EmbedYouTube(video, width, height, hq, full, auto)
{
 if (hq) hq = ';amp;ap=%2526fmt%3D18'
 else hq = ''

 if (width && !height) height = width * 0.7500
 if (!width && height) width = height * 1.3333
 if (!width) width = 425
 if (!height) height = 344

 var temp = InsVars('<object width="#1" height="#2">" +
 "<param name="movie" value="http://www.youtube.com/v/" +
 "#3&amp;fs=1&amp;autoplay=#4#5">', width, height, video,
 auto, hq)
 temp += InsVars("</param><param name="allowFullScreen" " +
 "value="#1"></param><param name="allowscriptaccess" " +
 "value="always"></param>", full)
 temp += InsVars("<embed src="http://www.youtube.com" +
 "v/#1&amp;fs=1&amp;autoplay=#2#3" type="application/" +
 "x-shockwave-flash" allowscriptaccess="always" " +
 "allowfullscreen="true" width="#4" height="#5"></embed></object>",
 width, height)
 return temp
}
```

## PulsateOnMouseover()

With this plug-in, you can create an onmouseover hover effect for an object that slowly fades it in and out again, over a time and by an amount you specify. Figure 10-8 shows the same image attached to this plug-in using three different levels of fading and transition times.

Figure 10-8 Attach this plug-in to an object and it will pulsate when the mouse passes over it.

![](img/faacab81da20861e0f8059a56e67dfa4_345_0.png)

### About the Plug-in

This plug-in takes an object and attaches to its onmouseover and onmouseout events to create a pulsating effect. It requires the following arguments:

- * id An object or object ID or an array of objects and/or object IDs
- * op1 The default opacity for the object, between 0 and 100
- * op2 The opacity to which the object should be faded, between 0 and 100
- * msecs The number of milliseconds each full cycle should take

### Variables, Arrays, and Functions

| j | Local variable used to index into id if it is an array |
| --- | --- |
| finish | Local variable set to true if the pulsating stops |
| faded | Local variable set to true when the object is faded (or fading), otherwise false |
| id | Local variable assigned the result of calling setInterval() to be used later when clearInterval() is called |
| FA_Level | Property of id used by the Fade() plug-in to set its opacity |
| FA_Flag | Property of id used by the Fade() plug-in and set to true to indicate that a fade transition is in progress, otherwise it is false or 'undefined' |
| onmouseover | Event attached to id triggered when the mouse passes over |
| onmouseout | Event attached to id triggered when the mouse passes out |
| PulseOn() | Subfunction that sets up the main variables |
| DoPulse() | Subfunction that performs the transitions |
| Fade() | Plug-in to fade an object from one opacity level to another |
| setInterval() | Function to set up repeating interruptions to another function |
| clearInterval() | Function to stop the repeating interrupts |

### How It Works

This plug-in begins by checking whether id is an array. If it is, it iterates through it and recursively calls itself, separately passing each element of the array to be processed individually, like this:

```
if (id instanceof Array)
{
  for (var j = 0 ; j < id.length ; ++j)
    PulseOnMouseover(id[j], op1, op2, msecs)
  return
}
```

Next, the variable finish is set to false—it will later be set to true whenever the mouse passes out of an object and the pulsing has to stop. The id variable is also declared, which will be used to store the value returned by the setInterval() function:

```
var finish = false
var id
```

After this, the opacity of id is set to the level in the argument op1, to which the FA_Level property of id is also set. This property is used by the Fade() plug-in, but this plug-in needs to access it in order to know when an object has faded in or out by the correct amount:

```
Opacity(id, op1)
O[id].FA_Level = op1
```

Finally, in the setup section, the mouse events of id are attached to the PulseOn() subfunction for starting the pulsations, and to an inline, anonymous function that sets the variable finish to true when the mouse moves away from an object, like this:

```
O(id).onmouseover = PulseOn
O(id).onmouseout = function() { finish = true }
```

### The PulseOn() Subfunction

This function's job is to set up the variables required prior to calling the DoPulse() subfunction. It first declares the variable faded and assigns it the value of false, indicating that the object is faded in—it will be true when it is faded out. The finish variable is also set to false in case the plug-in has been restarted after having been previously stopped:

```
var faded = false
finish = false
```

If the variable id has a value, a previous call has been made to the plug-in, so it is passed to the clearInterval() function to stop any repeating interrupts that may currently be in place. After that, setInterval() is called to set up repeating interrupts to the DoPulse() plug-in every INTERVAL milliseconds, like this:

```
if (id) clearInterval(id)
id = setInterval(DoPulse, INTERVAL)
```

### The DoPulse() Subfunction

This function is where the pulsing is made to occur, and it is in two parts: one for fading out and the other for fading in. The first part checks the faded variable and, if it is not true, the object is not faded out. Next it checks the FA_Level property of id and, if it is the same as the value in op1, then id is at its default opacity and is ready to be faded out. Here is the line of code that performs these two tests:

```
if (!faded && O(id).FA_Level == op1)
```

Inside the if() statement, a further check is made to see whether the finish variable has been set to true. If it has, rather than fade the object out, it’s necessary to stop the repeating interrupts, like this:

```
if (finish) clearInterval(id)
```

When the function next returns, it will not be called up again unless a new set of repeating interrupts is triggered by another onmouseover event. However, if finish is not true, then it’s business as usual for the function, which instigates a fade out by calling the Fade() plug-in with a final opacity value of op2. The variable faded is also set to true to indicate that the object is faded or is in the process of doing so, like this:

```
Fade(id, op1, op2, msecs / 2, 0)
faded = true
```

The transition duration of msecs / 2 is used because there are two transitions in each full cycle, so each transition must take only half the value in msecs to complete.

In the second part of this function, if the variable faded is true, the FA_Flag property of id is tested. This property is set to true by the Fade() plug-in whenever a fade transition is in progress and is set to false once a transition has completed. If FA_Flag is true, the function will return because a fade is in progress, and it must not be interrupted:

```
else if (!O(id).FA_Flag)
```

Otherwise, the code within the if() statement will be executed, as follows:

```
Fade(id, op2, op1, msecs / 2, 0)
faded = false
```

Here a call to Fade() is made with a final opacity value of op1 to fade the object back to its default opacity level, and the variable faded is set to false to indicate that the object is faded in or is in the process of doing so.

### How To Use It

The plug-in is written so that it will always fade back to the default opacity for an object when the mouse is moved away. To use it, attach it to any objects that you would like to pulsate when the mouse passes over them. These can be images, divs, spans, or anything that has an opacity property that can be changed.
