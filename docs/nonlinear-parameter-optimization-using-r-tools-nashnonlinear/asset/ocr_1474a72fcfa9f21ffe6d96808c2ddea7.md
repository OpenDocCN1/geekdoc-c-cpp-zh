```
## expr8 <- t * exp1 * expr6
##
## expr7 <- .expr8^2
## value <- .expr8
## grad <- c(array(0, c(length(.value), 3L), list(NULL, c("b1",
##     "b2", "b3"))))
## grad[, "b1"] <- .expr8 * .expr6
## grad[, "b2"] <- t * (.expr1 * (10 * .expr6/.expr13))
## grad[, "b3"] <- .expr1 * (.expr2 * (.expr6 * (0.1 * t)))/.expr13
## attr(value, "gradient") <- .grad
## value
## })
```

We can now copy and paste this expression into a function for computing the residuals and Jacobian of the model. We then compute the sum of squares and gradient.

```
resfn <- function(par, t = t, y = y) {
    b1 <- pars[[1]]
    b2 <- pars[[2]]
    b3 <- pars[[3]]
    .expr1 <- 100 * b1
    .expr2 <- 10 * b2
    .expr6 <- exp(-0.1 * b3 * t)
    .expr13 <- 1 + .expr2 * .expr6
    .expr8 <- .expr1/.expr13
    value <- .expr8
    grad <- array(0, c(length(.value), 3L), list(NULL, c("b1",
        "b2", "b3")))
    grad[, "b1"] <- .expr8 * .expr6
    grad[, "b2"] <- t * (.expr1 * (.expr2 * .expr6/.expr13))
    grad[, "b3"] <- .expr1 * (.expr2 * (.expr6 * (0.1 * t)))/.expr13
    attr(value, "gradient") <- .grad
    value
    res <- .value - y
    attr(res, "jacobian") <- .grad
    res
}
```

```
# Test the function
ydat <- c(5.308, 7.24, 9.638, 12.866, 17.069, 23.192, 31.443,
    38.58, 50.156, 62.948, 75.995, 91.972) # for testing
tdat <- 1:11 # length(ydat) # for testing
start <- c(b1, 1, 1)
myres <- resfn(start, y = ydat, t = tdat)
print(as.vector(myres)) # we don't want the 'gradient'
## [1] 4.64396 3.64458 2.25518 0.11562 -2.91533
## [6] -7.77921 -14.68094 -20.35397 -30.41538 -41.57497
## [11] -52.89343 -67.04642
ss <- as.numeric(crossprod(as.vector(myres)))
ss
## [1] 10685
JJ <- attr(myres, "jacobian")
JJ
```