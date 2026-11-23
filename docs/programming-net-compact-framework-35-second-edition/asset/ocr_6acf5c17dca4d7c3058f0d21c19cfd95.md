![](bbox=[0.335, 0.095, 0.645, 0.355])

# FIGURE 11.1: A Stretchable Rubber Rectangle Created in the DrawRectangles Program

from the MouseDown point to the MouseUp point. The program accumulates rectangles as the user draws them.

The DrawRectangles program uses both Paint and non-Paint event drawing. In response to the Paint event, the program draws each of the accumulated rectangles. In response to the MouseMove event, the stretchable rectangle is drawn to allow the user to preview the result before committing to a specific location.

The basic template for the code used in non-Paint event drawing appears here:

```
Graphics g = CreateGraphics();
// Draw
g.Dispose();
```

This follows a programming pattern familiar to some as the Windows sandwich.15 The top and bottom lines of code make up the two pieces of bread—these are always the same. The filling in between the two slices of bread consists of the drawing, which is accomplished with the drawing methods from the Graphics class.