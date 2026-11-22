
There is, of course, no particular reason for stepping forward, and a backward derivative approximation is equally reasonable:

d_backward = (f(x) - f(x - h)) / h (10.4)

A central approximation averages these:

d_central = 0.5 * ((f(x) - f(x - h)) / h + (f(x + h) - f(x)) / h) = (f(x + h) + f(x - h) - 2 * f(x)) / (2 * h)

As Wikipedia points out (http://en.wikipedia.org/wiki/Finite_difference), the central difference yields an approximation with error proportional to the square of h, while for forward and backward approximations the error is proportional to h. We pay for the extra accuracy with an extra function evaluation. The central difference approximation is the default in function grad() from package pracma (Borchers, 2013). Note that there is also a grad() in package numDeriv.

## 10.6 Improved numerical derivative approximations

There are a couple of other ways by which we can improve our numerical approximations.

### 10.6.1 The Richardson extrapolation

The Richardson extrapolation is a general technique that aims to estimate a “better” answer for approximate computations. The forward, backward, and central derivative approximations of the previous section all become the desired derivative in the limit of h going to zero, but only if we can evaluate the function sufficiently precisely, so the subtraction does not cancel all the digits. The idea of the Richardson extrapolation is to compute the derivative approximation for several values of h and extrapolate to get the value for h = 0. The same idea when extended to numerical integration is called the Romberg method. Wikipedia provides a readable summary (http://en.wikipedia.org/wiki/Richardson_extrapolation). R package numDeriv (Gilbert, 2009) uses the Richardson extrapolation as its default method for computing derivative approximations. method="simple" or method="complex" can also be specified.

### 10.6.2 Complex-step derivative approximations

If the function for which we wish derivatives is analytic in complex values of the function, it turns out that we can find approximations that are almost as good as the analytic derivatives. This somewhat surprising result seems to have been first published by James Lyness. Besides many contributions to numerical mathematics, I owe James a personal debt of gratitude for saving me from an uncomfortable night at O'Hare Airport when a careless equipment operator cut a power cable for runway lights. A short and readable account of complex-step derivatives is given by Squire and Trapp (1998).

The complex-step approximation to the first derivative of f(x) is given as

$f'(x) \sim \text{Im}(f(x + ih))/h$ (10.5)

This requires only one function evaluation and can be shown to provide a very accurate approximation when it works. The fly in the ointment is that we need a function that can generate a complex result. Thus anything with “if”-like structures, absolute values, or similar forms will fail. Generally, it is best to stick to very simple functions when using this derivative approximation, although it is certainly worth trying. Here is a small example using numDeriv. Thanks to Hans Werner Borchers for this.

```
detach(package:pracma) # avoid confusion between two grad() functions
f1 <- function(x) 1 * x^2
f2 <- function(x) abs(1 + x^2)
require(numDeriv)
grad(f1, 1, method = "complex")

## [1] 2

grad(f2, 1, method = "complex")

## Error: function does not return a complex value as required by method
## 'complex'.
```

## 10.7 Strategy and tactics for derivatives

Before suggesting what I believe are reasonable approaches for derivative calculations, let us examine the costs and accuracy of different methods (Figure 10.1). We will use the generalized Rosenbrock function with scale factor 100 for different numbers of parameters.

```
genrose.f <- function(x, gs = 100) {
  # objective function A generalization of the Rosenbrock
  # banana valley function to n parameters
  n <- length(x)
  fval <- 1.0 + sum(gs * (x[1:(n - 1)]^2 - x[2:n])^2 + (x[2:n] -
        1)^2)
  return(fval)
}
```

```
genrose.g <- function(x, gs = 100) {
  # vectorized gradient for genrose.f
  n <- length(x)
  gg <- as.vector(rep(0, n))
  tn <- 2:n
  tn1 <- tn - 1
  z1 <- x[tn] - x[tn1]^2
  x2 <- 1 - x[tn]
  gg[tn] <- 2 * (gs * x1 - x2)
  gg[tn1] <- gg[tn1] - 4 * gs * x[tn1] * x1
  return(gg)
}
```

![](img/b57d61aa6c84afe20d6743d63bdb1514_147_0.png)

Figure 10.1 Genrose function

We compute relative errors in the gradients compared to analytic values by taking the ratio of the maximum absolute error to the maximum absolute gradient element. That is, we are not computing all the relative errors and then finding their maximum absolute value. This is to avoid a zero divide, while still obtaining a measure of the relative error. The results are given in the table at the end of this section.

Overall, my recommendation to users of optimization software is to try first to use analytic derivatives. This may sometimes give slightly slower timings or work measures for the optimization calculation than using a numerical approximation to the derivative, especially when the starting point is far from the solution. At least a partial understanding of this reality can be seen from a one-dimensional problem, where a secant line will in early iterations make better progress toward a minimum than the Newton (i.e., tangent) line. On the other hand, the analytic derivatives are much more reliable for determining that we are actually at an optimum. Moreover, they save much work in running the KKT and other optimality tests, as well as in evaluating test quantities that are used to decide termination of an optimization code.

If analytic derivatives are not available, then clearly the complex-step approximation, which here gives full accuracy, is the next best choice, but it may not be computable for particular functions. While numDeriv does better than a central difference approximation, the latter is much more economical of computing time and does achieve a reasonable accuracy.

## Derivative relative errors

| npar | forward | central | numDeriv | complexstep |
|---|---|---|---|---|
| 2 | 3.25e-07 | 7.57e-10 | 6.51e-12 | 0 |
| 4 | 3.53e-07 | 8.37e-10 | 6.21e-12 | 0 |
| 6 | 3.53e-07 | 8.37e-10 | 9.91e-12 | 0 |
| 8 | 3.53e-07 | 5.37e-10 | 2.49e-12 | 0 |
| 10 | 3.52e-07 | 1.18e-09 | 1.11e-11 | 0 |
| 12 | 3.53e-07 | 8.37e-10 | 2.49e-12 | 0 |
| 14 | 3.55e-07 | 8.37e-10 | 1.07e-11 | 0 |
| 16 | 3.52e-07 | 1.18e-09 | 6.94e-12 | 0 |
| 18 | 3.52e-07 | 1.18e-09 | 7.84e-12 | 0 |
| 20 | 3.52e-07 | 1.18e-09 | 1.86e-11 | 0 |

## References

Borchers HW 2013 pracma: Practical Numerical Math Functions. R package version 1.5.0.

Gilbert P 2009 numDeriv: Accurate Numerical Derivatives. R Foundation for Statistical Computing. R package version 2009.2-1.

Karsh W 1993 Minima of functions of several variables with inequalities as side constraints. Master's thesis, MSc Dissertation, Department of Mathematics, University of Chicago, IL.

Kuhn HW and Tucker AW 1951 Nonlinear programming. Proceedings of 2nd Berkeley Symposium, pp. 481–492, Berkeley, USA.

McCullagh P and Nelder J 1989 Generalized Linear Models, Monographs on Statistics and Applied Probability, Second Edition. Chapman and Hall, London.

Nash JC 1979 Compact Numerical Methods for Computers: Linear Algebra and Function Minimisation. Adam Hilger, Bristol. Second Edition, 1990, Bristol: Institute of Physics Publications.

Nash JC 1995 Computer algebra systems: Derive. American Statistician 49(1), 93–99.

Squire W and Trapp G 1998 Using complex variables to estimate derivatives of real functions. SIAM Review 40(1), 110–112.

## Bounds constraints

Bounds, sometimes called box constraints, are among the most common constraints that users wish to impose on nonlinear optimization or modeling parameters. Fortunately, they are also quite easy to include, although as always care is needed in their implementation and use.

In this treatment, I will generally use the term “bounds.” In fact, we will not always impose a lower and upper bounds on every parameter, so we will not always have a “box,” and some methods do not lend themselves to imposing a true n-dimensional box in which we will seek a solution.

The general conditions we wish to satisfy are, therefore,

lower_i <= par_i and/or par_i <= upper_i (11.1)

### 11.1 Single bound: use of a logarithmic transformation

Suppose we want one of our optimization parameters – call it y – to be nonnegative in our modeling or objective function m(..., y, ...). For the moment, we will ignore other inputs to m(), and we will leave the generalization to bounds other than zero until later. Clearly, we could rewrite our function to use a different parameter x and then compute m(..., x^2, ...) or m(..., exp(x), ...). The second form has, in my experience, worked a little better. It avoids the degeneracy that –x and x give the same value of y, which may give some issues for different optimization tools.

We therefore have the transformation from our original parameter to the internal parameter over which we optimize as

x = log(y) (11.2)
