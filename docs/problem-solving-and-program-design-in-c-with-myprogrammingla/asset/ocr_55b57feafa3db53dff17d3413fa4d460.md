arc from 210 degrees (8 o'clock) to 330 degrees (4 o'clock). The arc has the same center as the outer circle, but its radius is 75% as large:

```
smileRadius = int(0.75 * headRadius + 0.5);
/* 3/4 of head radius */
arc(midX, midY, 210, 330, smileRadius);
```

Note that this program uses functions getmaxx and getmaxy to determine the width and height of the drawing window, instead of getmaxwidth and getmaxheight, which return the screen width and height. The statements

```
midX = getmaxx() / 2;    /* center head in x-direction */
midY = getmaxy() / 2;    /* center head in y-direction */
```

use these functions to find the coordinates of the center of the window.

# Program Style Writing General Graphics Programs

The program in Fig. 3.31 is general and bases the happy face position and dimensions on the window dimensions as determined by getmaxx and getmaxy. If you change the window dimensions, the happy face will expand or shrink to fit. Conversely, the size of the house drawn by the program in Fig. 3.29 is fixed and is independent of the window size. If the window is too small, part of the house may be missing. It is generally easier to draw figures with fixed dimensions; however, with a little practice you should be able to draw general graphics figures. To generalize the program in Fig. 3.29, you could base the coordinates of the house corners on the window dimensions as follows (see Self-check Exercise 4).

```
xl = getmaxx() / 4; yl = getmaxy() / 2; /* top-left corner */
x2 = getmaxx() / 2; y2 = getmaxy() / 4; /* roof peak */
```

# Drawing Filled Figures

To fill in sections of the screen, all our graphics figures have been line drawings. To fill in sections of the screen using different colors and patterns, you would use function setfillstyle to specify the pattern and color. The function call statement

```
setfillstyle(SLASH_FILL, RED);
```

sets the fill pattern to red slashes until you change it through another call to setfillstyle. Table 3.3 shows the options for the first parameter in a call to setfillstyle. Use either the constant name or its value (for example, SLASH_FILL or 4) and any color constant in Table 3.2 as the second parameter.

Use function floodfill to actually fill in a portion of a diagram. The function call statement

```
floodfill(x, y, WHITE);
```