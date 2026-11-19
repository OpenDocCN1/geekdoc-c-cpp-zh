*8.31 (Geometry: intersecting point) Write a function that returns the intersecting point of the two lines. The intersecting point of the two lines can be found by using the formula shown in Programming Exercise 3.22. Assume that (x1, y1) and (x2, y2) are the two points in line 1 and (x3, y3) and (x4, y4) on line 2. If the equation has no solutions, the two lines are parallel. The function header is

```
const int SIZE = 2;
bool getIntersectingPoint(const double points[][SIZE],
 double result[]);
```

The points are stored in a 4 × 2 two-dimensional array points with [points[0][0], points[0][1]] for (x1, y1). The function returns the intersecting point and true if the two lines are parallel. Write a program that prompts the user to enter four points and display the intersecting point. See Programming Exercise 3.22 for a sample run.

*8.32 (Geometry: area of a triangle) Write a function that returns the area of a triangle using the following header:

```
const int SIZE = 2;
double getTriangleArea(const double points[][SIZE]);
```

The points are stored in a 3 × 2 two-dimensional array points with [points[0][0], points[0][1]] for (x1, y1). The triangle area can be computed using the formula in Programming Exercise 2.19. The function returns 0, if the three points are on the same line. Write a program that prompts the user to enter two lines and display the intersecting point. Here is a sample run of the program:

> > Enter x1, y1, x2, y2, x3, y3: 2.5 2.5 -1.0 4.0 2.0 0
> > The area of the triangle is 2.25

> > Enter x1, y1, x2, y2, x3, y3: 2 2 4 4 5 5 6 6
> > The three points are on the same line

*8.33 (Geometry: polygon subareas) A convex 4-vertex polygon is divided into four triangles, as shown in Figure 8.8.

![](bbox=[0.2, 0.68, 0.6, 0.8])

FIGURE 8.8 A 4-vertex polygon is defined by four vertices.

Write a program that prompts the user to enter the coordinates of the four vertices and displays the areas of the four triangles in increasing order. Here is a sample run:

> > Enter x1, y1, x2, y2, x3, y3, x4, y4: -2.5 2 4 4 3 -2 -2 -3.5
> > The areas are 1.390 1.517 8.082 8.333