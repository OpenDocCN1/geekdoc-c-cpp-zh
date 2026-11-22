This argument is generally passed when you wish to have a second function run when the plug-in has finished executing; you simply pass the function to call in a string as the final parameter to plug-ins that support callbacks natively.

> NOTE Chapter 7 covers callbacks and chaining in much more detail, but I have placed this brief description here due to this being the first plug-in that supports callbacks.

# Changing the Opacity

The last thing this subfunction does is call the Opacity() plug-in to set the current opacity value, with this line of code:

```
Opacity(id, O(id, FA_Level)
```

If clearInterval() has been called, then that's the end of it; otherwise, INTERVAL milliseconds later DoFade() will get called again, and a slightly different value for FA_Level will be computed and passed to the Opacity() plug-in, until the transition has finished.

> NOTE We spent a lot of time going over this particular plug-in because most of the other animation and transition plug-ins work in a similar fashion. Once you understand this one, you will more easily see how the others work.

# How To Use It

To make an object fade, you would use a command such as this:

```
Fade('object', 100, 0, 1000, 0)
```

This will fade the object out starting with full opacity down to being totally transparent, over the course of one second. The final argument of 0 prevents the fade from being interrupted.

You can also embed calls to this plug-in within HTML, like this:

```
<a href="http://abc.com" onmouseover="Fade('object', 75, 100, 500, 1)" onmouseout="Fade('object', 100, 75, 500, 1)">My Link</a>
```

If the link was previously given an opacity of 75, then each time the mouse passes over it the link will gradually increase opacity over half a second, darkening it. When the mouse leaves it will fade back to a 75 percent opacity level.

Here's some example code you can try for yourself (or download from the companion website at plugingavascript.com to ensure you have the images):

```
<center><br /> <img id='11' src='11.gif' /> <img id='12' src='12.gif' />
```

```
<script> window.onload = function()
```