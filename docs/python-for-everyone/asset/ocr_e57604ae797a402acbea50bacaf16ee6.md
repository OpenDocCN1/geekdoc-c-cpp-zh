In order to draw a regular polygon with a given number of sides on the canvas, you must determine how to compute the vertices for the polygon. A regular polygon can be inscribed within a circle such that every vertex lies on the circle.

![](bbox=[0.53, 0.155, 0.68, 0.235])

If the center of the polygon, which is the same as the center of the circle, is at the origin, the x- and y-coordinates of the vertices can be computed using polar coordinates.

![](bbox=[0.53, 0.285, 0.76, 0.365])

We can start by defining the first vertex on the x-axis (where α = 0) and then compute each successive vertex by incrementing the angle by the amount that separates consecutive vertices (Δ). The computations for the first three vertices of the polygon are illustrated below, where Δ equals 360 degrees divided by the number of sides. Note that the coordinate values computed by these division result in floating-point values which must be rounded to integers before they are used to draw the polygon.

![](bbox=[0.3, 0.485, 0.9, 0.645])

# Step 2 Carry out stepwise refinement.

We will use the process of stepwise refinement in solving this problem. Viewing the problem from a high-level, there are only a few steps involved.

+   - **Create and configure a graphics window**
+   - **Repeat until the user quits**
+   - **Obtain the number of sides for the polygon.**
+   - **Clear the canvas.**
+   - **Build the regular polygon.**
+   - **Draw the polygon.**

We can split up the tasks of obtaining the number of sides, building the polygon, and drawing the polygon into functions getNumberSides, buildRegularPolygon, and drawPolygon. The main function for solving this problem is then:

```
WIN_SIZE = 400
POLY_RADIUS = 150
POLY_OFFSET = WIN_SIZE // 2 - POLY_RADIUS
```