
```
## t1 t2 t3 t4
## 11.6 -44.84 84.8 -26.1
## residual sum-of-squares: 1377
##
## Number of iterations to convergence: 1000
## Achieved convergence tolerance: NA
```

This is not nearly so good as our Marquardt solutions from `nlsxb()` or `nlsSim()`, but trials with those routines from other starting points give "answers" that are all over the place. Something is not right!

We could, however, try partial linearization tools in `nls2()`. We note that the parameter `t1` is an intercept, and `t2` multiplies the exponential construct involving `t3` and `t4`, so we can treat the problem as one of finding the latter two parameters with a nonlinear modeling tool and solve for the other two with linear regression. Package `nlmrt` does not yet have such a capability, but `nls2` does. The following code shows how to use it.

```r
require(nls2)
set.seed(123) # for reproducibility
plinform <- yield ~ cbind(1, -exp(-exp(t3 * t4 + log(time))))
gtstartp <- data.frame(cbind(t1=0, t2=10, c(10, 80)))
ansnls2plb <- try(nls2(plinform, start = gtstartp, data = pastured,
algorithm = "plinear-brute", control = list(maxiter = 200)))
print(ansnls2plb)
```

```
## Nonlinear regression model
## model: yield ~ cbind(1, -exp(-exp(t3 * t4 + log(time))))
## data: pastured
## t3 t4 t1.lin t2.lin
## -10.0 2.5 75.5 64.8
## residual sum-of-squares: 38.6
##
## Number of iterations to convergence: 225
## Achieved convergence tolerance: NA
```

```r
ansnls2plr <- try(nls2(plinform, start = gtstartp1, data = pastured,
algorithm = "plinear-random", control = list(maxiter = 200)))
print(ansnls2plr)
```

```
## Nonlinear regression model
## model: yield ~ cbind(1, -exp(-exp(t3 * t4 + log(time))))
## data: pastured
## t3 t4 t1.lin t2.lin
## -6.42 1.57 87.95 84.82
## residual sum-of-squares: 29.9
##
## Number of iterations to convergence: 200
## Achieved convergence tolerance: NA
```

Unfortunately, we see two rather different results, suggesting that something is not satisfactory with this model. However, we can use the final results of `nls2` and try them with `nls()`. Here we now take advantage of putting `t3` and `t4` first in the starting vector, because we only need to fix the parameter names. From both these starts, we find the same solution as `nlsxb()`.

To visually compare the models found from each of the `nls2` solutions above with the best solution found, we graph the fitted lines for all three models. So that we can compute the fitted values and graph them, we will use the `wrapnls()` function of `nlmrt` and graph the fits versus the original data (Figure 6.3). `wrapnls()` simply calls `nls()` with the results parameters of `nlsxb()` to obtain the special result structure `nls()`. The residuals can also be displayed in boxplots to compare their sizes, and we present that display also (Figure 6.4).

![](img/b57d61aa6c84afe20d6743d63bdb1514_87_0.png)

## Figure 6.3

![](img/b57d61aa6c84afe20d6743d63bdb1514_87_1.png)

## Figure 6.4

```r
require(nlme)

## Loading required package: nlme

splb <- coef(nls2plb)
splr <- coef(nls2plr)
names(splb) <- names(huestart)
names(splr) <- names(huestart)
anlsfromplb <- nls(regmod, start = splb, trace = FALSE, data = pastured)
anlsfromplr <- nls(regmod, start = splr, trace = FALSE, data = pastured)
agcomp <- wrapnls(regmod, start = huestart, data = pastured)
fitnls2b <- fitted(anlsfromplb)
fitnls2b <- fitted(anlsfromplb)
fitnls2r <- fitted(anlsfromplr)
plot(pastured$time, fitnls2b, type = "l", lwd = 2, xlab = "time")
points(pastured$time, fitnls2b, col = "red", type = "l", lty = "dashed",
       pch = 2)
points(pastured$time, fitnls2r, col = "blue", type = "l", lty = "dotdash",
       lwd = 2)
points(pastured$time, pastured$yield)
title(main = "Fitted models for pasture data")
seglines <- solid lines(anls2plb, pch = "brute = dashed,
nls2plb(pastured, dotted)
title(sub = est, cex.sub = 0.8)
```

```r
resnlsb <- pastured$yield - fitnls2b
resnls2b <- pastured$yield - fitnls2b
resnls2r <- pastured$yield - fitnls2r
```

While the graphs show the `nlsxb()` solution is “better” than the others, there remains a sense of discomfort that a reasonable solution has not been reliably obtained. Other experiments show that `nlsxb()` can give unsatisfactory solutions from many sets of starting values. We were lucky here. Note that `nls2()` must be provided with intervals that include “good” parameters, thereby requiring us to have an idea where these are.

A similar variation in results is found by using the `nlmrt` codes `model2ssfun()` and `model2grfun()` to generate an objective function and its gradient for use with optimization routines.

```r
ssfn <- model2ssfun(regmod, ones)
grfn <- model2grfun(regmod, ones)
time <- pastured$time
yield <- pastured$yield
## optxto-optim(ones, ssfn, gr=grfn, yield=yield, time=time,
## method="BFGS", control=list(maxit=10000)) print(sopto) ##
# We did not run this one.
acopt <- opm(par = ones, ssfn, gr = grfn, yield = yield, time = time,
method = "BFGS", control = list(maxit = 10000))
print(acopt)
```

```
## $par
## t3 t4 t1 t2
## -9.2098 2.3778 69.9552 61.6815
## $value
## [1] 8.3759
##
## $counts
## function gradient
## 92 36
##
## $convergence
## [1] 0
##
## $message
## NULL
```

The conclusion of all this? While we can find acceptable solutions, the tools may not automatically provide us the evidence that we have the BEST solution. This is an area that is still worthy of research (into the mathematics) and development (of the software tools).

## 6.3 The structure of the `nls()` solution

The R function `str()` can quickly reveal what is returned by `nls()`, and it is an impressive set of capabilities. As indicated, my only concern is that it is too rich for many applications and users. Some users will also find that the nomenclature is at odds with usage in the optimization community. Suppose the solutions to the weight loss problem in Section 6.1.1 from `nls()` and `nlsb()` are `wnls` and `wlnlsb`, respectively. The Jacobian of the residuals at the solution is obtained from `wnls` as `wnls$m$gradient()` (note that it is a function call), while from `wlnlsb` as `wlnlsb$jacobian`. This use of the term "gradient" carries over to the error message "singular gradient," which, I believe, confuses users.

```r
require(nlme)
wlmod <- "Weight ~ b0 + b1*x^(-Days/th)"
wlnlsb <- nlsxb(wlmod, data = wl, start = c(b0 = 1, b1 = 1, th = 1))
wlnlsb
```

# nls class object: x
# residual sumsquares = 39.245 on 52 observations
# after 9 Jacobian and 13 function evaluations

| name | coef | SE | tstat | pval | gradient | JSing-val |
|------|------|-----|-------|------|----------|-----------|
| b0 | 61.3751 | 2.366 | 25.9 | 0 | 7.707e-05 | 8.53 |
| b1 | 102.683 | 2.108 | 49.36 | 0 | -8.111e-05 | 1.427 |
| th | 141.1006 | 5.289 | 26.63 | 0 | -2.034e-05 | 0.1871 |

Both `nlsb()` and `nls()` can use a function `coef()` to get at the parameters or coefficients of the linear model. Thus,

```r
coef(wnls)
## b0 b1 th
## 81.374 102.684 141.910
coef(wlnlsb)
```

However, internally, `nlsxb()` returns the coefficients as `wlnlsb$coefficients`, that is, as a simple element of the solution. By contrast, one needs to extract them from the `nls()` solution object using `wnls$m$getPars()`. This is a function that appears to be undocumented by the conventional `R` approach of using `?getPars` or `??getPars`. It is visible by `str(wnls)`. There is also documentation in a web page titled “Create an nlsModel Object” at http://web.njit.edu/all_topics/Prog_Lang_Docs/html/R/manuals/html/nlsModel.html. However, I could not find this page in the main `R` manuals on the www.r-project.org web site. My complaint is not that the information is at all difficult to obtain once the mechanism is known but that finding how to do so requires more digging than it should.

Certainly, as I point out in Chapter 3, it is difficult to structure the output of complicated tools like `nls()` in a manner that is universally convenient. Knowing how to use functions `getPars()` or `coef(wnls)`, users can quickly access the information they need. There is yet another possibility in `summary(wnls)$coefficients[, 1]`.

It is helpful to be able to extract a set of parameters (coefficients) from one solution or model and try it in another solver as a crude check for stability of these estimates or, as in the control parameter `follow.on` in package `optimx`, to be able to run an abbreviated solution process with one solver to get close to a solution and then use another to complete the process. This approach tries to take advantage of differential advantages of different methods.

Unlike `nls()` or `nlsLM` of `minpack.lm`, `nlmrt` tools generally do not return the large nls-style object. In part, this is not only because the `nlmrt` tools are intended to deal with the zero-residual case where some of the parts of the `nlsModel` structure make little sense but also because I prefer a simpler output object. However, as mentioned, there is `wrapnls` that calls `nls()` appropriately (i.e., with bounds) after running `nlsxb()`.

## 6.4 Concerns with `nls()`

`nls()` seems to be designed mainly for nonlinear regression, so it is not entirely suitable for general nonlinear least squares computations. In my view, the following are the main issues, which are sometimes seen in similar codes both in `R` and other systems.
