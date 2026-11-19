# **6.32 (Algebra: solve quadratic equations)**

The two roots of a quadratic equation ax^2 + bx + c = 0 can be obtained using the following formula:

![](bbox=[0.25, 0.13, 0.65, 0.16])

Write a function with the following header:

```
void solveQuadraticEquation(double a, double b, double c,
double& discriminant, double& r1, double& r2)
```

b^2 - 4ac is called the discriminant of the quadratic equation. If the discriminant is less than 0, the equation has no roots. In this case, ignore the value in r1 and r2.

Write a test program that prompts the user to enter values for a, b, and c and displays the result based on the discriminant. If the discriminant is greater than or equal to 0, display the two roots. If the discriminant is equal to 0, display the one root. Otherwise, display "the equation has no roots". See Programming Exercise 3.1 for sample runs.

# **6.33 (Algebra: solve 2 x 2 linear equations)**

You can use Cramer's rule to solve the following 2 x 2 system of linear equations:

![](bbox=[0.25, 0.42, 0.65, 0.45])

Write a function with the following header:

```
void solveEquation(double a, double b, double c, double d,
double e, double f, double& x, double& y, bool& isSolvable)
```

If ad - bc is 0, the equation has no solution and isSolvable should be false. Write a program that prompts the user to enter a, b, c, d, e, and f and displays the result. If ad - bc is 0, report that "The equation has no solution." See Programming Exercise 3.3 for sample runs.

# ***6.34 (Current date and time)

Invoking time(0) returns the elapse time in milliseconds since midnight January 1, 1970. Write a program that displays the date and time. Here is a sample run:

![](bbox=[0.11, 0.67, 0.72, 0.7])

# **6.35 (Geometry: intersection)

Suppose two line segments intersect. The two endpoints for the first line segment are (x1, y1) and (x2, y2) and for the second line segment are (x3, y3) and (x4, y5). Write the following function that returns the intersecting point if the two lines intersect:

```
void intersectPoint(double x1, double y1, double x2, double y2,
double x3, double y3, double x4, double y4,
double& x, double& y, bool& isIntersecting)
```

Write a program that prompts the user to enter these four endpoints and displays the intersecting point. (Hint: Use the function for solving 2 x 2 linear equations in Programming Exercise 6.33.)