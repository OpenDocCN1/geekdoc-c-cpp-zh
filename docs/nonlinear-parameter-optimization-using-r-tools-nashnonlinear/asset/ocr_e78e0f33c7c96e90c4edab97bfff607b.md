```
# $value
# [1] 8.3759
#
# $counts
# function gradient
# 92 36
#
# $convergence
# [1] 0
#
# $message
# NULL
```

The conclusion of all this? While we can find acceptable solutions, the tools may not automatically provide us the evidence that we have the BEST solution. This is an area that is still worthy of research (into the mathematics) and development (of the software tools).

# 6.3 The structure of the `nls()` solution

The R function `str()` can quickly reveal what is returned by `nls()`, and it is an impressive set of capabilities. As indicated, my only concern is that it is too rich for many applications and users. Some users will also find that the nomenclature is at odds with usage in the optimization community. Suppose the solutions to the weight loss problem in Section 6.1.1 from `nls()` and `nlsb()` are `wnls` and `wlnlsb`, respectively. The Jacobian of the residuals at the solution is obtained from `wnls` as `wnls$m$gradient()` (note that it is a function call), while from `wlnlsb` as `wlnlsb$jacobian`. This use of the term "gradient" carries over to the error message "singular gradient," which, I believe, confuses users.

```
require(nlme)
wlsmd <- "Weight ~ b0 + b1*x^(-Days/th)"
wlnlsb <- nlsxb(wlmod, data = wl, start = c(b0 = 1, b1 = 1, th = 1))
wlnlsb
# nls class object: x
# residual sumsquares = 39.245 on 52 observations
# after 9 Jacobian and 13 function evaluations
#     name       coef   SE    tstat      pval       gradient   JSing-
# val
# b0   61.3751   2.366   25.9     0   7.707e-05   8.53
# b1   102.683   2.108   49.36    0   -8.111e-05   1.427
# th   141.1006  5.289   26.63    0   -2.034e-05   0.1871
```

Both `nlsb()` and `nls()` can use a function `coef()` to get at the parameters or coefficients of the linear model. Thus,