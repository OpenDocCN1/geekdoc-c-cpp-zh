four arguments: the string to draw, the x-coordinate, the y-coordinate, and an optional maximum pixel width to draw. Both methods base their drawing on the following three properties:

+   - font — Indicates the font style, size, and family in the same manner specified in CSS, such as *10px Arial*.
+   - textAlign — Indicates how the text should be aligned. Possible values are “start”, “end”, “left”, “right”, and “center”. It’s recommended to use “start” and “end” instead of “left” and “right” as these are more indicative of rendering in both left-to-right languages and right-to-left languages.
+   - textBaseline — Indicates the baseline of the text. Possible values are “top”, “hanging”, “middle”, “alphabetic”, “ideographic”, and “bottom”.

These properties have a default value, so there’s no need to set them each time you want to draw text. The fillText() method uses the fillStyle property to draw the text, whereas the strokeText() method uses the strokeStyle property. You will probably use fillText() most of the time, since this mimics normal text rendering on web pages. For example, the following renders a 12 at the top of the clock created in the previous section:

```
context.font = *bold 14px Arial*;
context.textAlign = *center*;
context.textBaseline = *middle*;
context.fillText("12", 100, 20);
```

![](bbox=[0.65, 0.48, 0.9, 0.75])

The resulting image is displayed in Figure 15-5.

Since textAlign is set to “center” and textBaseline is set to “middle”, the coordinates (100,80) indicate the horizontal and vertical center and top coordinates for the text. If textAlign were “start”, then the x-coordinate would represent the left coordinate of the text in a left-to-right language while “end” would make the x-coordinate represent the right coordinate in a left-to-right language. For example:

```
//normal
context.font = *bold 14px Arial*;
context.textAlign = *center*;
context.textBaseline = *middle*;
context.fillText("12", 100, 20);
```

```
//start-aligned
context.textAlign = "start";
context.fillText("12", 100, 40);
```

```
//end-aligned
context.textAlign = "end";
context.fillText("12", 100, 60);
```