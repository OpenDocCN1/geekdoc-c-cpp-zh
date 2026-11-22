# FIGURE 5.17 Change of Sign Implies an Odd Number of Roots

![](bbox=[0.26, 0.132, 0.93, 0.33])

assume that the function f(x) is continuous on this interval. If we bisect this interval by computing its midpoint x_mid using the formula

```
x_{mid} = \frac{x_{left} + x_{right}}{2.0}
```

there are three possible outcomes: the root is in the lower half of the interval, [x_left, x_mid]; the root is in the upper half of the interval, [x_mid, x_right]; or f(x_mid) is zero. Figure 5.18 shows these three possibilities graphically.

A fourth possibility is that the length of the interval is less than epsilon. In this case, any point in the interval is an acceptable root approximation.

# DATA REQUIREMENTS

```
Problem Inputs
double x_left     /* left endpoint of interval     */
double x_right    /* right endpoint of interval    */
double epsilon    /* error tolerance               */
double f(double farg) /* function whose root is sought */

Problem Outputs
double root       /* approximate root of f         */
```

# DESIGN

The initial interval on which to search for a root is defined by the input parameters x_left and x_right. Before searching this interval, we must verify that it contains an odd number of roots. If it does, we need to repeatedly bisect the interval, searching the half containing an odd number of roots until we find a true root or until the length of the interval to search is less than epsilon.