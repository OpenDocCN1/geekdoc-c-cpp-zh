```
require(optimx)
optxres <- optimx(parms, LLode, lower = rep(0, 4), upper = rep(500, 4),
      method = c("nmkb", "bobyqa"), control = list(trace=0)
maxit = 5000, trace = 0))
summary(optxres, order = value)
# dput(optxres, file="includes/C20optresult.dput")
bestpar <- coef(summary(optxres, order = value)[1, ])
cat("best parameters:")
print(bestpar)
# dput(bestpar, file="includes/C20bestpar.dput")

bpsim <- ode(initCond, tspan, SIRode, bestpar, method = "ode45")
X11()
plot(tspan, initSim[1, 3]/k, type = "l", lty = "dashed")
points(tspan, data),
lines(tspan, bpsim[1, 3]/k, type = "l", lty = "twodash")
points(tspan, bpsim[1, 3]/k, type = "l")
title(main = "Improved fit using optimx")
```

```
# From running supportdocs/ODEprobs/ODE1emline.R
optrex <- dget("includes/C20optresult.dput")
optxpress

# Bi scaled value fevals gevals niter
# bobbyqa 0.106051 1.97848 0.283434 0.981722 207751806 5000 NA NA
# nmkb 0.30523253 493.818482 0.064977 314.234593 149072644560 585 NA NA
# nlm 0.00000000 Kkt1 Kkt2 1.000000
# bobbyqa 0 FALSE FALSE 29.010
# nmkb 0 FALSE FALSE 104.606
bestpar <- dget("includes/C20bestpar.dput")
```

# 20.6 Using nonlinear least squares

Given the form of the likelihood, we could use a nonlinear least squares method. Here is the residual function.

```
Lemres <- function(params) {
  k <- params[1] * 1e-05
  IO <- data[1] * k
  R0 <- 0
  S0 <- 1 - IO
  W0 <- 0
  init.c <- c(S0, IO, W0, R0)
  times <- length(tspan)
  real <- rep(NA, nobs)
  # Run the ODE
  odeout <- ode(initCond, tspan, SIRode, params, method = "ode45")
  if (odeout["status"] == "failure") { IO <- 0 {
    cat("Check if satisfactory")
    cat("Integration possibly failed\\n")
    real <- rep(.Machine$double.xmax * 1e-12, nobs)
  } else {
```