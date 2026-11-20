| Constructor | Description |
| :--- | :--- |
| GradientPaint(float x1, float y1, Color c1, float x2, float y2, Color c2, boolean cyclic) | Creates the same gradient as the first constructor, but if the cyclic parameter is true, the gradient pattern repeats infinitely beyond the two points. |
| GradientPaint(Point2D p1, Color c1, Point2D p2 Color c2, boolean cyclic) | Creates the same gradient as the second constructor, but if the cyclic parameter is true, the gradient pattern repeats infinitely beyond the two points. |

This example sets a gradient fill that varies the color from magenta to yellow:

```
GradientPaint gp =
new GradientPaint(0, 0, Color.MAGENTA,
0, 100, Color.YELLOW);
```

Table 2-3 shows four examples of gradient fills created with the Gradient Paint class. Each of the rectangles is 100 x 100 pixels. The table also shows the locations of the points for each fill relative to x, y width, and height. For each fill, the color for point 1 is black; for point 2, it's white.

| Gradient Fill | Name | Point 1 (Black) | Point 2 (White) |
| :--- | :--- | :--- | :--- |
| [Gradient Swatch] | gp1 | x, y | x, y + height- |
| [Gradient Swatch] | gp2 | x, y | x + width, y- |
| [Gradient Swatch] | gp3 | x, y+35 | x, y + height + 35- |
| [Gradient Swatch] | gp4 | x+35, y+35 | x+width-35, y+height-35- |

Here's the code that creates these four gradient fills:

```
GradientPaint gp1 = new GradientPaint(x, y, Color.BLACK,
x, y + h, Color.WHITE);
GradientPaint gp2 = new GradientPaint(x, y, Color.BLACK,
x + w, y, Color.WHITE);
GradientPaint gp3 = new GradientPaint(x, y+35,
```