# FIGURE 3.28
Window Drawn by lines.c

![](bbox=[0.26, 0.11, 0.93, 0.51])

the two calls to function line draw a pair of intersecting lines in this window. Method setcolor changes the drawing color from white (the default color) to blue for the second line. Then, the statements

```
getch(); /* pause until user presses a key */
closegraph(); /* close the window */
```

call the getch function (also part of graphics.h) to pause the program until the user presses a key. Once a key is pressed, or the user clicks on the close icon on the top right [icon], the closegraph function closes the window. Finally, the statement beginning with printf displays the window size in the console window as normal text output.

# Program Style Camelback Notation

In the optional graphics sections, we use CamelBack notation for variable names rather than the usual C naming convention. This means that we will capitalize the start of each new word in a variable name rather than use the underscore symbol between words. For example, bigX instead of big_x and myLastName instead of my_last_name.