# FIGURE 3.30 House Drawn by house.c

![](bbox=[0.26, 0.11, 0.89, 0.54])

# Drawing Circles, Ellipses, and Arcs

We use function circle to draw a circle. The function call statement

```
circle(x, y, radius);
```

draws a circle whose center is at (x, y). The third parameter is the circle radius.

Function arc draws an arc, or part of a circle. To draw an arc, you must specify its starting angle and ending angle in degrees. The statement

```
arc(x, y, 0, 180, radius);
```

draws the top half of a circle with center at (x, y). If you imagine a clock on the screen, 0 degrees is at 3 o'clock (horizontal direction), 30 degrees is at 2 o'clock, 60 degrees is at 1 o'clock, 90 degrees is at 12 o'clock (vertical direction), and function ellipse draws an ellipse or a portion of an ellipse: the third argument is the start angle, the fourth argument is the end angle, the fifth argument is the horizontal radius, and the sixth argument is the vertical radius. The statement

```
ellipse(x, y, 0, 360, radius, 2 * radius);
```

draws a complete ellipse that is twice as high as it is wide.