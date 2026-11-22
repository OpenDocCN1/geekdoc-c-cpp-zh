# FIGURE 3.36 (continued)

```
/* Draw frown */
arc(midX, midY + headRadius, 65, 115, smileRadius / 2);

setfillstyle(CLOSE_DOT_FILL, WHITE);
pieslice(midX, midY, 10, 60, smileRadius); /* Draw eye patch */

outtextxy(getmaxx() / 3, getmaxy() - 20,
    "PIRATE WITH AN EYE PATCH");

getch();
closegraph();

return(0);
}
```

# Adding Text to Drawings

In graphics mode, you cannot use printf to display characters, but you must instead draw characters just as you draw other shapes. Fortunately, the graphics library provides a function that does this. The function call statement

```
outtextxy(getmaxx() / 3, getmaxy() - 20,
    "PIRATE WITH AN EYE PATCH");
```

draws each character in a string (its third parameter) starting at the pixel whose X-Y coordinates are specified by its first two parameters (see Fig. 3.35). You may see a warning message associated with outtextxy during program compilation, but you can ignore it.

Table 3.4 shows the functions in the graphics library. With the exception of label (in init) and textString (in outtextxy), all arguments are type int. We will pass string "literals" as arguments corresponding to label and textString.

# TABLE 3.4 Functions in Graphics Library

| Function | Effect |
| :--- | :--- |
| `arc(x, y, stAng, endAng, r)` | Draws an arc from angle stAng to endAng with center at (x, y) and radius r |
| `bar(x1, y1, x2, y2)` | Draws a filled rectangle with a diagonal through points (x1, y1) and (x2, y2) |