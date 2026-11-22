| Function | Effect |
| :--- | :--- |
| circle(x, y, r) | Draws a circle with center at (x, y) and radius r |
| closegraph() | Closes graphics mode |
| ellipse(x, y, stAng, endAng, xRad, yRad) | Draws an ellipse with center at (x, y) from stAng to endAng with xRad as horizontal radius and yRad as vertical radius |
| fillellipse(x, y, xRad, yRad) | Draws a filled ellipse with center at (x, y) with xRad as horizontal radius and yRad as vertical radius |
| floodfill(x, y, border) | Fills with the current fill pattern the figure containing the point (x, y) and bounded by lines with color border |
| getch() | Pauses the program until the user enters a character |
| getmaxheight() | Returns the position of the last pixel in the y-direction in the screen |
| getmaxwidth() | Returns the position of the last pixel in the x-direction in the screen |
| getmaxx() | Returns the window width in pixels |
| getmaxy() | Returns the window height in pixels |
| initgraph(x, y, label) | Displays a window x pixels wide and y pixels high with the given label and top-left corner at (0, 0) |
| initgraph(x, y, label, x0, y0) | Displays a window x pixels wide and y pixels high with the given label and top-left corner at (x0, y0) |
| line(x1, y1, x2, y2) | Draws a line with end points (x1, y1) and (x2, y2) |
| outtextxy(x, y, textString) | Draws the characters for textString starting at point (x, y) |
| pieslice(x, y, stAng, endAng, r) | Draws a filled pie slice with center at (x, y) from angle stAng to endAng with radius r |
| rectangle(x1, y1, x2, y2) | Draws a rectangle with a diagonal through points (x1, y1) and (x2, y2) |
| setbkcolor(backColor) | Sets the background color to backColor |
| setcolor(foreColor) | Sets the foreground color to foreColor |
| setfillstyle(filPat, filCol) | Sets the fill pattern to filPat and the fill color to filCol |

# EXERCISES FOR SECTION 3.6

# Self-Check

+   1. In Fig. 3.36, what is the reason for basing the head radius on getmaxy and not getmaxx?
+   2. Describe or show the drawing produced by the following fragment. Assume a 640 x 480 window.
+   ```
+   circle(200, 50, 25);
+   line(200, 75, 100, 100);
+   ```