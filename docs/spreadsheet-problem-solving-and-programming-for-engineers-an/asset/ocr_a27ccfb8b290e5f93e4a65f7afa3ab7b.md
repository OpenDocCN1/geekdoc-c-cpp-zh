| Term | Value |
|---|---|
| 1 | 0.5 |
| 2 | -0.02083 |
| 3 | 0.0002604 |
| 4 | -1.550E-06 |
| 5 | 5.362E-09 |

![](bbox=[0.12, 0.3, 0.88, 0.54])

FIGURE 3.33 Series example complete with formulas shown.

To complete the example, we add a column that computes a running sum of the term values and an error column showing the percent error compared to the true value. The final spreadsheet is presented in Figure 3.33. We observe that the series converges to the true result quickly to about one part in 10^5 in five iterations. Speed of convergence will depend on the value of x.

As a trailing note to this example, it is pointed out that, when many terms are used in an approximation like this, the separate values of the numerator and denominator may become very large, and a better technique is to compute the next term starting with a value of the previous term.

# 3.4.2 HYPERBOLIC FUNCTIONS

The hyperbolic functions arise through relationships from a hyperbola curve, as illustrated in Figure 3.34. The primary property of interest is the hyperbolic angle, denoted POP' in the figure and u in the accompanying equations, and the hyperbolic functions are defined in terms of y and x coordinates of a point on