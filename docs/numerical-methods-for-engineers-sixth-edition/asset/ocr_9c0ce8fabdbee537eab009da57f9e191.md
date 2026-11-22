the sum are much larger than the final result of the sum. Furthermore, unlike the previous case, the individual terms vary in sign. Thus, in effect we are adding and subtracting large numbers (each with some small error) and placing great significance on the differences—that is, subtractive cancellation. Thus, we can see that the culprit behind this example of smearing is, in fact, subtractive cancellation. For such cases it is appropriate to seek some other computational strategy. For example, one might try to compute y = e^x as y = (e^{-x})^{-1}. Other than such a reformulation, the only general recourse is extended precision.

# Inner Products.

As should be clear from the last sections, some infinite series are particularly prone to round-off error. Fortunately, the calculation of series is not one of the more common operations in numerical methods. A far more ubiquitous manipulation is the calculation of inner products, as in

\sum_{i=1}^n x_i y_i = x_1 y_1 + x_2 y_2 + \dots + x_n y_n

This operation is very common, particularly in the solution of simultaneous linear algebraic equations. Such summations are prone to round-off error. Consequently, it is often desirable to compute such summations in extended precision.

Although the foregoing sections should provide rules of thumb to mitigate round-off error, they do not provide a direct means beyond trial and error to actually determine the effect of such errors on a computation. In Chap. 4, we will introduce the Taylor series, which will provide a mathematical approach for estimating these effects.

# PROBLEMS

+   3.1 Convert the following base-2 numbers to base-10: (a) 1011001, (b) 110.00101 and (c) 0.01011

+   3.2 Convert the following base-8 numbers to base 10: 71.563 and 3.14.

+   3.3 Compose your own program based on Fig. 3.11 and use it to determine your computer's machine epsilon.

+   3.4 In a fashion similar to that in Fig. 3.11, write a short program to determine the smallest number, x_min, used on the computer you will be employing along with this book. Note that your computer will be unable to reliably distinguish between zero and a quantity that is smaller than this number.

+   3.5 The infinite series f(n) = \sum_{i=1}^n \frac{1}{i^4} converges on a value of f(n) = \pi^4/90 as n approaches infinity. Write a program in single precision to calculate f(n) for n = 10,000 by computing the sum from i = 1 to 10,000. Then repeat the calculation but in reverse order—that is, from i = 10,000 to 1 using increments of -1. In each case, compute the true percent relative error. Explain the results.

+   3.6 Evaluate e^{-5} using two approaches e^{-x} = 1 - x + \frac{x^2}{2} - \frac{x^3}{3!} + \dots and e^{-x} = \frac{1}{e^x} = \frac{1}{1 + x + \frac{x^2}{2!} + \frac{x^3}{3!} + \dots} and compare with the true value of 6.737947 \times 10^{-3}. Use 20 terms to evaluate each series and compute true and approximate relative errors as terms are added.

+   3.7 The derivative of f(x) = 1/(1 - 3x^2) is given by \frac{6x}{(1 - 3x^2)^2}. Do you expect to have difficulties evaluating this function at x = 0.577? Try it using 3- and 4-digit arithmetic with chopping.

+   3.8 (a) Evaluate the polynomial y = x^3 - 7x^2 + 8x - 0.35