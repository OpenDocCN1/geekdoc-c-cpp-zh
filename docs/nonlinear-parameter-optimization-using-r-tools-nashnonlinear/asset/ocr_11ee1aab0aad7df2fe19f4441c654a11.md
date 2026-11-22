```
## # 1   218.35

ah$model

## [1] "logistic"

summary(ah$nls)

##
## Formula: data ~ logistic(time, A, mu, lambda, addpar)
##
## Parameters:
##         Estimate Std. Error t value Pr(>|t|)
## A    196.186    11.307   17.4  3.2e-08 ***
## mu     15.380     0.582   26.4  7.8e-10 ***
## lambda  6.039     0.205   29.4  3.0e-10 ***
## ---
## Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
##
## Residual standard error: 0.536 on 9 degrees of freedom
## Number of iterations to convergence: 6
## Achieved convergence tolerance: 3.07e-07

ah$scales

## Nonlinear regression model
##  model: data ~ logistic(time, A, mu, lambda, addpar)
##  data: parent.frame()
##  A   mu   lambda
## 196.19 15.38   6.04
## residual sum-of-squares: 2.59
##
## Number of iterations to convergence: 6
## Achieved convergence tolerance: 3.07e-07
```

# 21.5 Nonnegative least squares

A rather different tool is provided in nls (Mullen and van Stokkum, 2012). Here we wish to solve a least squares problem that looks to be like a usual linear least squares calculation. However, we require that the resulting parameters to be positive and possibly that there sum be scaled. Such problems arise in decoding spectra, in various imaging calculations (where the pixel cannot have a negative intensity), and some other domains.

To keep the presentation simple, we will fabricate a small example. Suppose we have three substances that have known spectra signals given as Sig1, Sig2, and Sig3 below. These form our dictionary matrix. We have a mixture of these, with proportions or concentrations 0.23, 0.4, and 0.1. We will not impose a sum constraint but simply assume the combined signal is given by the linear combination of the columns of the dictionary matrix. We can measure the signal (spectrum) of the combination, but there is some measurement error or “noise” which we add to simulate a real problem.