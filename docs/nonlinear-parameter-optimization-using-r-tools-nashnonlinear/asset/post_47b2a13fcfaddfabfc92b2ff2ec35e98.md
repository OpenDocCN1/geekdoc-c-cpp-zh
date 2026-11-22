
## 11.5 Checking bounds

Setting bounds, as we shall discuss in the following text, can assist in getting appropriate solutions to optimization and nonlinear equations problems. However, there is no guarantee that software will respect these bounds. It is, therefore, especially important to check that starting values of parameters are consistent with these bounds.

I regard starting values as infeasible if they violate constraints. Some authors, quite reasonably, choose to reset starting values to the nearest bound that makes the starting values feasible. (This will not work for programs such as nlmxb that use the transfinite function approach to bounds.)

It is also sensible to check solutions AFTER optimization to ensure that the constraints are still satisfied. I have seen several cases where optimization codes failed to respect constraints, even though that was a stated capability. I have also seen bounds-constrained optimizations that simply failed to achieve the true bounded optimum.

```
require(optimx)
# extract first solution from ans4
ans4
coef(ans4) # get coefficients
bcd <- coef(ans4)
bdc <- bmchk(cd41, lower = lo, upper = up, trace = 1)
# admissible = TRUE
# masked = FALSE
# parchanged = FALSE
# At least one parameter is on a bound
print(bdc$bchar)
## [1] "l" "l" "p" "p" "u"
```

## 11.6 The importance of using bounds intelligently

Why should we bother with bounds?

First, there are problems where the optimal point is actually on one or more bounds. For such problems, ignoring the bounds clearly implies that we have not solved the problem we have been given.

Second, bounds – generally “loose” bounds – prevent our optimization tools from jumping far away from the solution due to some artifact of the calculation procedure. In this usage, bounds serve more or less like starting values, except that we now localize the solution to be within a box. My experience is that this saves quite a lot of grief when solving problems where the solutions are generally familiar and there are good reasons to expect solutions to be within some region of the parameter space. That does not mean that we know the answer before we start. Bounds used in this context can still be two or three orders of magnitude apart, so there is still an optimal set of parameters to be found. However, knowing a parameter is between 1 and 1500 is extremely helpful compared to the possibility it is anywhere on the real line.

### 11.6.1 Difficulties in applying bounds constraints

The first issue when applying bounds constraints is that there are fewer methods for carrying out the optimization. Personally, I feel that all unconstrained optimization tools should be augmented to have a bounds-constrained sibling, because it is fairly straightforward to do this. Nevertheless, at the time of writing, there are a number of tools that are only applicable to unconstrained problems.

A trickier situation arises when gradients or other derivatives are evaluated by numerical approximation. The current working point – that is set of parameters – may be inside the feasible region. However, the typical numerical approximation (see Chapter 10) requires that each parameter be augmented by a small amount and the function evaluated at this new point, which may be OUTSIDE the constraint. This becomes a serious matter if the constraint has been imposed to avoid a computational disaster such as zero-divide, log(0), or sqrt(–1).

It is clearly possible to work out how much one might check that a parameter is “close enough” to a bound (or other constraint) that numerical derivative approximation would put a parameter into infeasible territory. However, I have not seen software that actually does this, which while eminently possible, is tedious and imposes potentially large inefficiencies when it is unnecessary.

## 11.7 Post-solution information for bounded problems

Solutions to bounds-constrained optimization problems pose a reporting issue for statistical interpretation. If a parameter is at a bound, then our interpretation of standard errors is awkward. We generally consider the standard error as a measure of the uncertainty of the quantity reported. However, it is conventional to take such measures as symmetric about the estimated value. The presence of the bound at best renders the interpretation as valid on the half-interval.

There are two computational choices.

- Report the Hessian, gradient, standard errors, and consequent statistics as if there were no bound. This is the choice of the function `optim()`.
- Zero the appropriate elements of the Hessian, gradient, and resultant statistics. This is the choice with `nlmrt` and other codes with which I have been part of the development team.

The choice I have made is largely because the optimization method actually zeros the gradient and so on as discussed earlier for working with bounds. The unconstrained Jacobian or Hessian can, of course, be separately computed. I believe both choices have their place. Unfortunately, there does not seem to be much well-structured discussion of the issues of reporting uncertainty in the presence of bounds. Here is a small example. Note that the gradient and Jacobian singular values, while displayed with particular parameters, do not pertain directly to those parameters.

```
require(nlmrt)
y <- c(5.308, 7.24, 9.638, 12.866, 17.069, 23.192, 31.443, 38.558,
    50.156, 62.948, 75.995, 91.972)
tt <- seq_along(y)
wdta <- data.frame(y = y, t = tt)
anlbx <- nlsxb(y ~ b * 100 * asy^(1/10 * strt * exp(-0.1 * rate * t)),
    start = c(asy = 2, strt = 2, rate = 2), lower = c(2, 2, 2),
    upper = c(4, 4, 4), data = wdta, trace = FALSE)
print(anlbx)
## nonlinear class object: x
## residual sumsquares = 27.72 on 12 observations
## after 9 Jacobian and 10 function evaluations
## name      coeff       SE      tstat      pval      gradient    JSingval
## asy       2.1       NA       NA         NA         NA          102.7
## strt      40        NA       NA         NA         NA          0
## rate      2.90391   NA       NA         NA         -7.753e-07   0
## Get unconstrained Jacobian and its singular values First
## create the function (you can display it if you wish)
myformula <- y ~ 100 * asy/(1 + 10 * strt * exp(-0.1 * rate * t))
## The parameter vector values are unimportant; the names are needed
myform2jacfn(myformula, pvec = coef(anlbx))
## Evaluate at the solution parameters
myval <- mj(prm = coef(anlbx), y = y, t = tt)
## and display The singular values
print(svd(myval)$d)
## [1] 111.4248  7.6714  2.6137
## Create the sumsquares function
ms <- model2ssfun(myformula, pvec = coef(anlbx))
## Evaluate gradient at the solution
mygrl <- grad(ms, x = coef(anlbx), y = y, t = tt)
print(mygrl)
## [1]  6.6324e-01 -6.0970e-01  8.1152e-06
## Evaluate the hessian at the solution (x rather than prm!)
require(numDeriv)
mhessval <- hessian(ms, x = coef(anlbx), y = y, t = tt)
print(eigen(mhessval)$values)
## [1] 34617.706 151.004 28.294
```

We note that the gradient is NOT near zero – we are on bounds constraints. The code above illustrates that it is fairly easy to get the quantities that we may want to review concerning the solution, although there is the common R annoyance that the same quantities are given different names in different functions, such as start, pvec, prm, and x. And writing this section reminded me that I am one of the guilty in this regard.

Outside of statistics, optimization commonly looks at a different sort of uncertainty, namely, that of the strictness of the constraints. Clearly, we cannot relax a bound that would lead to log(0) or similar impossibility. However, many bounds are matters of policy, such as a floor price on a commodity in some model of an economy. In this latter situation, we can consider the rate of change of the objective function per unit change in the constraint (i.e., bound). This is the concept of a shadow price (http://en.wikipedia.org/wiki/Shadow_price). The concept is most commonly associated with linear programming, and I do not know of any R package that provides such information for bounded solutions of nonlinear function minimization.

## Appendix 11.A Function transfinite

```r
##--------------------------------------------------------------
## transfinite.R
##--------------------------------------------------------------
transfinite <- function(lower, upper, n = length(lower)) {
  stopifnot(is.numeric(lower), is.numeric(upper))
  if (any(!is.na(lower)) || any(is.na(upper)))
    stop("Any 'NA's not allowed in 'lower' or 'upper' bounds.")
  if (any(lower > upper))
    stop("'lower' bounds and 'upper' bounds must be equal.")
  if (any(lower == -upper))
    stop("No component of 'lower' can be equal to the one in 'upper'.")
  if (length(lower) == 1 && n > 1) {
    lower <- rep(lower, n)
    upper <- rep(upper, n)
  }
  else if (length(lower) != n)
    stop("If 'length(lower) != n', then it must be one.")
  low.finite <- is.finite(lower)
  upp.finite <- is.finite(upper)
  c1 <- low.finite & upp.finite # both lower and upper bounds are finite
  c2 <- (!low.finite) & upp.finite # both lower and upper bounds infinite
  c3 <- (!c1) & c2 & low.finite # finite lower bound, infinite upper bound
  c4 <- (!c1) & c2 & upp.finite # finite upper bound, infinite lower bound
  q <- function(x) {
    if (any(x < lower) || any(x > upper))
      return(rep(NA, n))
    qx <- x
    qx[c1] <- atanh(2 * (x[c1] - lower[c1]) / (upper[c1] -
    lower[c1]) - 1)
    qx[c2] <- log(x[c2] - lower[c2])
    qx[c4] <- log(upper[c4] - x[c4])
    return(qx)
  }
}
```
