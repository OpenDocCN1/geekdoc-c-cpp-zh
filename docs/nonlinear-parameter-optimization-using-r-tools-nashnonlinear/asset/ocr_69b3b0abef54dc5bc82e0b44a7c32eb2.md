```
ydata <- ymod + rnorm(length(x), 0, 2)
plot(x, ymod, type = "l", ylim = c(0, 40), ylab = "y*")
points(x, ydata)
title(main = "2 straight lines data")
title(sub = "Lines are those used to generate data")
```

![](bbox=[0.26, 0.21, 0.8, 0.38])

# Figure 6.5

We can model this data quite nicely with `nls()` if we take a little care in how we define the modeling expression and select starting values. Note that we are supposed to be able to leave out `start`, but that does not seem to work here. Nor does putting in a very naive set of starting parameters. However, a very rough choice does work.

```
trylsep <- ~ y*( yint + (x-xint)*slb)*(x > xint) + (yint + (x-xint)*sla)*
( x < xint)*
mydf <- data.frame(x = x, y = ydata)
nls1 <- try(nls(trylsep, trace = FALSE, data = mydf))
strwrap(nls1)
## [1] "Error in getInitial.default(formula, data, mCall = "
## [2] "as.list(match.call(call) , : no 'getInitial' method"
## [3] "found for '^function()' objects""
mystart <- c(yint = 1, yint = 1, slb = 1, slb = 1)
nls1 <- try(nls(trylsep, start = mystart, trace = FALSE, data = mydf))
strwrap(nls1)
## [1] "Error in nlsModel(formula, mf, start, wts) : singular"
## [2] "gradient matrix at initial parameter estimates"
myst2 <- c(xint = 15, yint = 25, sla = 1, slb = -1)
nls1.2 <- try(nls(trylsep, start = myst2, trace = FALSE, data = mydf))
summary(nls1.2)
##
## Formula: y ~ (yint + (x - xint) * slb) * (x > xint) + (yint + (x - xint) *
```