```
## sla) * (x < xint)
##
## Parameters:
##       Estimate Std. Error t value Pr(>|t|)
## xint  19.9341   1.5623  12.76  6.4e-15 ***
## yint  29.4904   0.6922  42.61  < 2e-16 ***
## sla   -0.4617   0.0915  -5.05  1.3e-05 ***
## xsh   -0.4276   0.0797  -5.36  4.0e-06 ***
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
##
## Residual standard error: 2.18 on 36 degrees of freedom
## Number of iterations to convergence: 5
## Achieved convergence tolerance: 8.05e-09
mls1$n$deviance()
## [1] 171.62
```

Unfortunately, as yet nlsxb () does not handle this model form.

```
require(nlmrt)
mllxb <- try(nlsxb(talexp, start = mystart, trace = FALSE, data = mydf))
strwrap(mllxb)
## [1] "Error in deriv.default(parse(text = resexp,)"
## [2] "names(start)) : Function '<<' is not in the"
## [3] "derivatives table"
```

By the time this book is published, this obstacle may be overcome. However, in the meantime, it is relatively straightforward to convert the problem to one involving a residual function and call nlfb () using a numerical Jacobian approximation.

```
myres <- model2resfun(talexp, mystart)
#> How check the calculation
#> tres <- myres(myres$x2, x = mydf$x, y = mydf$y)
tres
## [1]  -7.85402  -6.18029 -10.22992  -7.97355  -7.47842
## [6] -10.14639  -6.34569  -7.05972  -7.98057  -5.55515
## [11]  -2.36927  -5.91993  -1.74969  -1.90661  -6.03365
## [16]  -4.57540  -6.47660  -5.84212  -6.91754  -10.38309
## [21] 10.74823  -7.26644 -14.16790 -11.29679  13.85938
## [26]  -2.15598  -12.68729 -14.22140 -12.35207 -15.71322
## [31]  -3.16487  -13.01026 -25.21813 -16.42888 -21.10703
## [36] -20.28866 -19.41485 -19.42144 -14.75998 -24.22293
## But Jacobian fails
}catchy <- try(myjac <- model2jacfun(talexp, mystart))
strwrap(jactry)
## [1] "Error in deriv.default(parse(text = resexp, pnames)*
```