![](bbox=[0.313, 0.053, 0.953, 0.42])

FIGURE PT6.3 The contrast between (a) differentiation and (b) integration.

similarities and differences from a numerical perspective. In addition, our discussion will have relevance to the next parts of the book where we will cover differential equations.

# PT6.1.1 Noncomputer Methods for Differentiation and Integration

The function to be differentiated or integrated will typically be in one of the following three forms:

+   1. A simple continuous function such as a polynomial, an exponential, or a trigonometric function.
+   2. A complicated continuous function that is difficult or impossible to differentiate or integrate directly.
+   3. A tabulated function where values of x and f(x) are given at a number of discrete points, as is often the case with experimental or field data.

In the first case, the derivative or integral of a simple function may be evaluated analytically using calculus. For the second case, analytical solutions are often impractical, and sometimes impossible, to obtain. In these instances, as well as in the third case of discrete data, approximate methods must be employed.

A noncomputer method for determining derivatives from data is called equal-area graphical differentiation. In this method, the (x, y) data are tabulated and, for each interval, a simple divided difference Δy/Δx is employed to estimate the slope. Then these values are plotted as a stepped curve versus x (Fig. PT6.4). Next, a smooth curve is drawn that attempts to approximate the area under the stepped curve. That is, it is drawn so that