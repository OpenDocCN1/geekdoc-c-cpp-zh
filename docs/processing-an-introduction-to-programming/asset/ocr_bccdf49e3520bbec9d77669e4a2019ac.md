*value* The value to be displayed; this can be a value of primitive or `String` type

*column* The pixel column number where the left edge of the text will be displayed on the canvas

*row* The pixel row number where the baseline of the text will be displayed on the canvas

For example, the following program,

```
text("Hi!", width / 2, height / 2);
```

generates the following output to the canvas:

![](bbox=[0.43, 0.29, 0.55, 0.38])

The current fill color determines the color of the text that is drawn on the canvas. Because Processing's default fill color is white, any text drawn on the canvas will be white unless we change the fill color using the `fill()` function prior to calling the `text()` function. For example, adding the following statement,

```
fill(0, 0, 0);
text("Hi!", width / 2, height / 2);
```

causes the text to be black when we run the program again:

![](bbox=[0.43, 0.56, 0.55, 0.64])

Save the CanvasText program. We will continue working with it in the next section.

# ## The textSize() Function

Return to the CanvasText program.

By default, the height of the text drawn by the `text()` function is 12 pixels. To change this height, we can use the `textSize()` function.

The basic form of a call to the `textSize()` function is

```
textSize(pixels);
```

The parameter is

*pixels* The pixel height of the text to be displayed by a subsequent call to the `text()` function. (This will be the pixel height of the tallest characters.)