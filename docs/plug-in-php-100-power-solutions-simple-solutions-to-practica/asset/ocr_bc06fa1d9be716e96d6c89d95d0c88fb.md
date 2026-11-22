```
if (+count == INTERVAL)
{
    O(id).TM_Flag = false
    clearInterval(iid)
}
}
```

# PLUG-IN 74 ColorFade()

This plug-in provides a very smooth transition effect between two different colors, and you can use it with either an object's text or its background colors. Figure 9-5 shows two elements that have been set to fade colors. The first continuously alternates between yellow and blue text and background colors, while the second fades from black to light blue when the mouse is passed over it.

# About the Plug-in

This plug-in changes the text or background color of the contents of an object over a specified period of time. It requires the following arguments:

+   * id An object or object ID or an array of objects and /or object IDs
+   * color1 The start color expressed as a six-digit hexadecimal number
+   * color2 The end color expressed as a six-digit hexadecimal number
+   * what The property to change, either 'text' for the text color, or 'back' (or anything other than 'text') for the background color
+   * msecs The number of milliseconds the transition should take
+   * number The number of times the transition should repeat, with 0 meaning infinite repeats

![](bbox=[0.22, 0.66, 0.77, 0.82])

Figure 9-5 This plug-in is great for banners and mouseover highlights.