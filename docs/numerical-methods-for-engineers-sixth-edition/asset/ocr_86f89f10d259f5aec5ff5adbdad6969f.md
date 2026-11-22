Therefore, the root lies in the first subinterval, and \(x_r\) becomes the upper limit for the next iteration, \(x_u = 14.9113\):

\(x_l = 12 \quad f(x_l) = 6.0699\)
\(x_u = 14.9113 \quad f(x_u) = -0.2543\)

\(x_r = 14.9113 - \frac{-0.2543(12 - 14.9113)}{2.0669 - (-0.2543)} = 14.7942\)

which has true and approximate relative errors of 0.09 and 0.79 percent. Additional iterations can be performed to refine the estimate of the roots.

A feeling for the relative efficiency of the bisection and false-position methods can be appreciated by referring to Fig. 5.13, where we have plotted the true percent relative errors for Examples 5.4 and 5.5. Note how the error for false position decreases much faster than for bisection because of the more efficient scheme for root location in the false-position method.

Recall in the bisection method that the interval between \(x_l\) and \(x_u\) grew smaller during the course of a computation. The interval, as defined as \(\Delta x/2 = |x_u - x_l|/2\) for the first iteration, therefore provided a measure of the error for this approach. This is not the case

**FIGURE 5.13**
Comparison of the relative errors of the bisection and the false-position methods.

![](bbox=[0.3, 0.5, 0.66, 0.95])