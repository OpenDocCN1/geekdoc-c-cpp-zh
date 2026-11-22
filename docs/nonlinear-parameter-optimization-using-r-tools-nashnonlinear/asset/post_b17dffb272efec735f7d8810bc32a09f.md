
```
JJ <- jacsoln(alx$par)
evd(JJ)$d
## [1] 3.3853e+00 2.4743e-06
res <- dsalnex(alx$par)
res
## [1] 0.20548 -0.37569
g <- t(JJ) %*% res
g
## [,1]
## [1,] 6.8001e-05
## [2,] 1.0596e-06
fn <- dsalnex(alx$par)
fn
## [1] 0.18336
H <- hessian(sdsaln, alx$par)
H
## [,1] [,2]
## [1,] 2.2522e+01 3.0642e-05
## [2,] 3.0642e-05 8.2190e-01
eigen(H)$values
## [1] 22.5220 0.8219
```

Thus the gradient of the sum of squares at the reported answer is nearly null, and the Hessian is positive definite. We have found a local minimum of the sum-of-squares function, but it is not a solution of the NLEs. Again, for the moment, we will not search for the reasons why `nls.lm` has converged to the particular point returned.

Which of the methods is the most efficient? We have used `microbenchmark`, so we have the timing on a particular machine (in Chapter 18, we see how to calibrate such timings to that machine). Note that the output from `optimx` above includes a single timing for each method, while `microbenchmark` provides a set of such timings. As the optimization results were generally unacceptable, we will not deal with them further.

We also have some data on the number of residual evaluations (`fevals`), Jacobian evaluations (`jevals`), or "iterations." Unfortunately, the last element is not comparable between methods. We also may have some return code from a method that may provide information on the validity of the returned solution. Note that the output from `optimx` above includes similar information.

First, let us look at the returned parameters and residuals. This restates what we already know, that is, that all but `nls.lm` and `optimx` return the solution at `c(1, 1)`.

| | par | par2 | real | res2 |
|---|---|---|---|---|
| BSolve | 1.0000 | 1.00e+00 | 0.00000001 | -0.00000001 |
| same | 1.0000 | 1.00e+00 | 0.00000000 | 0.00000000 |
| dfsae | 1.0000 | 1.00e+00 | 0.00000000 | 0.00000000 |
| nleqslv | 1.0000 | 1.00e+00 | 0.00000000 | 0.00000000 |
| nleqslvJV | 1.0000 | 1.00e+00 | 0.00000000 | 0.00000000 |
| nleqslvJVB | 1.0000 | 1.00e+00 | 0.00000000 | 0.00000000 |
| nls.lm | 1.4851 | 2.06e-06 | 2.054770 | -0.3756872 |
| nls.lm-noJ | 1.4851 | 4.57e-05 | 2.054591 | -0.3756979 |
| nlfb | 1.0000 | 1.00e+00 | 0.00000000 | 0.00000000 |
| nlfb-noJ | 1.0000 | 1.00e+00 | 0.00000000 | 0.00000000 |

The timing for the different methods – mean and standard deviation in milliseconds – over the default 100 times each method is run by microbenchmark is as follows.

| | mean(t) | sd(t) |
|---|---|---|
| BSolve | 2343 | 300 |
| same | 1573 | 274 |
| dfsae | 974 | 47 |
| nleqslv | 1076 | 1925 |
| nleqslvJV | 454 | 25 |
| nleqslvJVB | 502 | 42 |
| nls.lm | 733 | 32 |
| nls.lm-noJ | 777 | 35 |
| nlfb | 5934 | 573 |
| nlfb-noJ | 6252 | 344 |

This timing data largely reflects the nature and implementation of the methods. nlfb and nls.lm are very similar methods, but the latter is implemented in Fortran and the former is implemented in R and designed to aggressively seek solutions. Both methods for nonlinear least squares. nleqslv is intended to solve NLEs and it is implemented in Fortran. If there are no surprises, it is that

- the standard deviations of times are quite large, suggesting that it is difficult to time methods accurately in a general-purpose computer,
- none of the approaches takes very much time. These are fairly inexpensive tasks.

The count and status data are

| | fevals | jevals | niter | ncode |
|---|---|---|---|---|
| BSolve | 68 | NA | 6 | 0 |
| same | 33 | NA | 16 | 0 |
| dfsae | 17 | NA | 16 | 0 |
| nleqslv | 12 | 1 | 10 | 1 |
| nleqslvJV | 6 | 5 | 5 | 1 |
| nleqslvJVB | 12 | 1 | 10 | 1 |
| nls.lm | NA | NA | 11 | NA |
| nls.lm-noJ | NA | NA | 12 | NA |
| nlfb | 11 | 7 | NA | NA |
| nlfb-noJ | 11 | 7 | NA | NA |

These are, as noted, not strictly comparable, but the level of effort for all the methods is of the same order of magnitude. To make a careful comparison, we would need to insert code in the residual and Jacobian codes to record the actual calls to those routines.

## 7.3 A statistical example

Varadhan and Gilbert (2009b) present an example (using simulated data) of Poisson regression with offset, where we want to solve the estimating equations

$$\sum_{i=1}^n X_i^T (Y_i - t_i * exp(X_i^T \beta)) = 0$$ (7.3)

These are the equations for the maximizing the likelihood of the counts \(Y_i\) at observation \(i\), which are observed at times \(t_i\) where the covariates are \(X_i\). The \(\beta\) are our parameters that we wish to determine. Because the \(Y_i\) are counts, we cannot expect the residuals

$$Y_i - t_i * exp(X_i^T \beta) = 0$$ (7.4)

to be zero. There is an "offset" defined by the times \(t_i\). The following code runs the solution via `dfsane()` from BB as well as giving the solution via the generalized linear models package `glm` and the minimization of the appropriate negative log likelihood. Thus there are several acceptable ways to solve these problems. Details can, and very often do, create ample opportunities for "silly" errors. It is often a good idea to try multiple solution methods, at least on some trial problems.

```r
# Poisson estimating equation with 'offset'
U.Epn <- function(theta, Y, X, obs.period) {
  Xb <- c(X %*% theta)
  as.vector(crossprod(Y, X - (obs.period * exp(Xb)))) # changed 130129
}

poisson.sim <- function(beta, X, obs.period) {
  Xb <- c(X %*% beta)
  mean <- exp(Xb)
  rpois(nrow(X), lambda = mean)
}

require(BB)
set.seed(123)
# this RNG setting can be used to reproduce results
test.rng <- list(kind = "Mersenne-Twister", normal.kind = "Inversion",
                 seed = 1234)
old.seed <- setRNG(test.rng)
n <- 500
X <- cbind(matrix(rX, n, 8))
X[, 1] <- rep(1, n)
X[, 3] <- rbinom(n, 1, prob = 0.5)
X[, 5] <- rbinom(n, 1, prob = 0.4)
X[, 7] <- rbinom(n, 1, prob = 0.4)
X[, 9] <- rbinom(n, 1, prob = 0.2)
X[, 2] <- exp(runif(n, -1/4))
X[, 4] <- rnorm(n)
X[, 6] <- rnorm(n, mean = 10, sd = 2)
obs.p <- c(-rnorm(n, mean = 100, sd = 30)) # observation period
beta <- c(-0.5, 0.04, 0.3, 0.05, 0.3, -0.005, 0.1, -0.4)
Y <- poisson.sim(beta, X, obs.p)
# Using dpois for Exp
mBB <- dfsane(par = rep(0, 8), fn = U.Epn, control = list(BM = TRUE,
M = 100, trace = FALSE), Y = Y, X = X, obs.period = obs.p)
mBB
## $par
## [1] -5.015727 0.0424482 0.3082518 0.0492517 0.3184578
## [6] -0.0055035 0.0747347 -0.4615516
##
## $residual
## [1] 2.4552e-08
##
## $fn.reduction
## [1] 914
##
## $feval
## [1] 1748
##
## $iter
## [1] 1377
##
## $convergence
## [1] 0
##
## $message
## [1] "Successful convergence"
##
# 'glm' gives same results as solving the estimating
# equations
ans.glm <- glm(Y ~ X[, -1], offset = log(obs.p), family =
poisson(link = "log"))
ans.glm
##
## Call: glm(formula = Y ~ X[, -1], family = poisson(link = "log"),
offset = log(obs.p))
##
## Coefficients:
## (Intercept) X[, -1]1 X[, -1]2 X[, -1]3
## -5.0157 0.0424 0.3083 0.0493
## X[, -1]4 X[, -1]5 X[, -1]6 X[, -1]7
## -0.3185 -0.0055 0.0747 -0.4614
##
## Degrees of Freedom: 499 Total (i.e. Null); 492 Residual
## Null Deviance: 2170
## Residual Deviance: 519 AIC: 1660
```

As before, nonlinear least squares and general optimization offer other approaches to a solution by seeking a minimal sum of squares of the residuals (constraint violations) that is zero.

```
## nonlinear least squares on residuals

ssfn <- function(beta, Y, X, obs.p) {
  resfn <- U.Epn(beta, Y, X, obs.p)
  as.double(crossprod(resfn))
}

ansopt <- optim(beta, ssfn, control = list(trace = 0, maxit = 5000),
                Y = Y, X = X, obs.p = obs.p)
ansopt

## $par
## [1] -0.5263739  0.0422081  0.2379272  0.0495724  0.3418662
## [6] -0.00118923  0.0785324 -0.5124464
##
## $value
## [1] 682.68
##
## $counts
## function gradient
##     3009       NA
##
## $convergence
## [1] 0
##
## $message
## NULL
```

```
negl <- function(beta, Y = Y, X = X, obs.p = obs.p) {
  # log likelihood
  Xb <- c(X %*% beta)
  l1 <- crossprod(Y, Xb - sum(obs.p * exp(Xb)))
  nll <- -as.double(l1)
}

require(optimx)
print(negl(beta, Y, X, obs.p = obs.p))

## [1] 5987.9

ansopll <- optimx(beta, negl, gr = NULL, control = list(trace = 0,
                          usenumDeriv = TRUE, all.methods = TRUE), Y = Y, X = X, obs.p = obs.p)

## Warning: Replacing NULL gr with 'numDeriv' approximation
## Warning: bounds can only be used with method L-BFGS-B (or Brent)
## Warning: bounds can only be used with method L-BFGS-B (or Brent)
## Warning: bounds can only be used with method L-BFGS-B (or Brent)
## Warning: bounds can only be used with method L-BFGS-B (or Brent)
## Warning: M/Inf replaced by maximum positive value
## Warning: M/Inf replaced by maximum positive value
## Warning: M/Inf replaced by maximum positive value
## Warning: M/Inf replaced by maximum positive value
## Warning: Regrn - undefined function
## Warning: Rcgmin - undefined function
## Warning: Rcgmin - undefined function
## Warning: Too many gradient evaluations
##
## Note: trace-1 gives TEX error 'dimension too large'.
ansopll
```
