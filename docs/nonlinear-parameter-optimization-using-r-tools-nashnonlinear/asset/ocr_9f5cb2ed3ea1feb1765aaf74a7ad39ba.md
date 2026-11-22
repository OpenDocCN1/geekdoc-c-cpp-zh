```
X[, 4] <- rnorm(n = 1/10)
X[, 6] <- rnorm(n, mean = 10, sd = 2)
obs.p <- c(-rnorm(n, mean = 100, sd = 30) # observation period
beta <- c(-0.5, 0.04, 0.3, 0.05, 0.3, -0.005, 0.1, -0.4)
Y <- poisson(sim.beta, X, obs.p)
# Using dpois for Exp
mBB <- dfba(par = regp(0, 8), fn = U.eqn, control = list(BM = TRUE,
M = 100, trace = FALSE), Y = Y, X = X, obs.period = obs.p)
mBB
## Spar
## [1] -5.015727 0.0424482 0.3082518 0.0492517 0.3184578
## (6] -0.0055035 0.0747347 -0.4615516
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