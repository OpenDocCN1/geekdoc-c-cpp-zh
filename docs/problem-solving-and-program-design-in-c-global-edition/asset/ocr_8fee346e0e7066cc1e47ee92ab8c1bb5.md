# FIGURE 5.19 Finding a Function Root Using the Bisection Method

```
/*
 * Finds roots of the equations
 * g(x) = 0 and h(x) = 0
 *
 * on a specified interval [x_left, x_right] using the bisection method.
 */

#include <stdio.h>
#include <math.h>

#define FALSE 0
#define TRUE 1
#define NO_ROOT -99999.0

double bisect(double x_left, double x_right, double epsilon,
              double f(double farg));
double g(double x);
double h(double x);

int
main(void)
{
    double x_left, x_right, /* left, right endpoints of interval */
           epsilon,         /* error tolerance       */
           root;

    /* Get endpoints and error tolerance from user */
    printf("\n\nEnter interval endpoints > ");
    scanf("%lf%lf", &x_left, &x_right);
    printf("\n\nEnter tolerance > ");
    scanf("%lf", &epsilon);

    /* Use bisect function to look for roots of g and h */
    printf("\n\nFunction g");
    root = bisect(x_left, x_right, epsilon, g);
    if (root == NO_ROOT)
        printf("\n g(%.7f) = %e\n", root, g(root));
```