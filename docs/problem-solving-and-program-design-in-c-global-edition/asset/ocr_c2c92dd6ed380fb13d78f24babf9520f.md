# TABLE 3.1 Some Mathematical Library Functions

| Function | Standard Header File | Purpose: Example | Argument(s) | Result |
| :--- | :--- | :--- | :--- | :--- |
| abs(x) | <stdlib.h> | Returns the absolute value of its integer argument: if x is -5, abs(x) is 5 | int | int |
| ceil(x) | <math.h> | Returns the smallest integral value that is not less than x: if x is 45.23, ceil(x) is 46.0 | double | double |
| cos(x) | <math.h> | Returns the cosine of angle x: if x is 0.0, cos(x) is 1.0 | double (radians) | double |
| exp(x) | <math.h> | Returns e where e = 2.71828...: if x is 1.0, exp(x) is 2.71828 | double | double |
| fabs(x) | <math.h> | Returns the absolute value of its type double argument: if x is -6.432, fabs(x) is 6.432 | double | double |
| floor(x) | <math.h> | Returns the largest integral value that is not greater than x: if x is 45.23, floor(x) is 45.0 | double | double |
| log(x) | <math.h> | Returns the natural logarithm of x for x > 0.0: if x is 2.71828, log(x) is 1.0 | double | double |
| log10(x) | <math.h> | Returns the base-10 logarithm of x for x > 0.0: if x is 100.0, log10(x) is 2.0 | double | double |
| pow(x, y) | <math.h> | Returns x: if x is negative, y must be integral: if x is 0.16 and y is 0.5, pow(x, y) is 0.4 | double, double | double |
| sin(x) | <math.h> | Returns the sine of angle x: if x is 1.5708, sin(x) is 1.0 | double (radians) | double |
| sqrt(x) | <math.h> | Returns the nonnegative square root of x (√x) for x ≥ 0.0: if x is 2.25, sqrt(x) is 1.5 | double | double |
| tan(x) | <math.h> | Returns the tangent of angle x: if x is 0.0, tan(x) is 0.0 | double (radians) | double |

EXAMPLE 3.2 We can use the C functions pow (power) and sqrt to compute the roots of a quadratic equation in x of the form ax² + bx + c = 0