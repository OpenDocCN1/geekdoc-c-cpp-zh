# TABLE 3.3 Fill Pattern Constants

| Constant | Value | Fill Pattern | Constant | Value | Fill Pattern |
| :--- | :--- | :--- | :--- | :--- | :--- |
| EMPTY_FILL | 0 | Background color | LTBKSLASH_FILL | 6 | \\ \\ (light) |
| SOLID_FILL | 1 | Solid color | HATCH_FILL | 7 | Hatch (light) |
| LINE_FILL | 2 | --- | XHATCH_FILL | 8 | Crosshatch |
| LTSLASH_FILL | 3 | // // (light) | INTERLEAVE_FILL | 9 | Interleaving line |
| SLASH_FILL | 4 | // // (heavy) | WIDE_DOT_FILL | 10 | Dots (light) |
| BKSLASH_FILL | 5 | \\ \\ (heavy) | CLOSE_DOT_FILL | 11 | Dots (heavy) |

fills with the current fill pattern an area on the screen that contains the point (x, y) and is bounded by white lines. If the point (x, y) is outside an area bounded by white lines, the exterior of the bounded figure is filled.

The floodfill function sometimes gives unexpected results and is a bit inefficient. As an alternative to drawing a rectangle and then filling it, function bar draws a filled rectangle. The function call statement

```
setfillstyle(SOLID_FILL, GREEN);
bar(x1, y1, x2, y2);
```

draws a green rectangle that has a diagonal with end points (x1, y1) and (x2, y2).

# EXAMPLE 3.9

We can insert the following program fragment at the end of the program in Fig. 3.29 to paint the house (Fig. 3.33).

```
/* Paint the house */
setfillstyle(HATCH_FILL, LIGHTGRAY);
floodfill(x2, y2 + 10, WHITE); /* Paint the roof */
setfillstyle(LINE_FILL, WHITE);
floodfill(x2, y1 + 10, WHITE); /* Paint the house front */
floodfill(x2, y1 + 10, WHITE);
```

In the two calls to floodfill, we use x2, the midpoint in the X-direction, as the first parameter. The second parameter (the Y-coordinate) determines which section (roof or house front) to fill in. All boundary lines for the house are white (the default foreground color), so the third parameter is white. The roof is painted in a gray hatch pattern, the house itself is painted in a white lined pattern.

The call to function bar below paints the door blue. It replaces the earlier call to function rectangle with the same arguments. Figure 3.34 shows the complete program.

```
setfillstyle(SOLID_FILL, BLUE);
bar(x5, y5, x6, y6); /* Draw blue door */
```