# EXAMPLE 5.11

The program in Fig. 5.22 draws a "quilt" consisting of nested filled rectangles (see Figure 5.21). It first draws a large black bar, which fills the output window. Each subsequent bar is centered inside the previous one, overwriting its pixels in a new color, so only a border from the previous rectangle remains on the screen.

Before switching to graphics mode, the program prompts the user to specify the number of bars. The statements

```
stepX = width / (2 * numBars);    // * x increment */
stepY = height / (2 * numBars);   /* y increment */
```

define the change in x and y values for the corners of each bar and are computed so that there will be room to display all the bars.

In the for loop, the statements

```
foreColor = i % 16;        /* 0 <= foreColor <= 15 */
setcolor(foreColor);
setfillstyle(i % 12, foreColor); /* set fill style. */
bar(x1, y1, x2, y2);       /* draw a bar. */
```

# FIGURE 5.21
Nested Rectangles
for a Quilt Pattern

![](bbox=[0.25, 0.5, 0.89, 0.9])