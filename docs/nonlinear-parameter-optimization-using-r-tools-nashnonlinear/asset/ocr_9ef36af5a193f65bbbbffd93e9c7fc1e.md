has a root at

$x^* = -\log(0.2)/\text{alpha}$ (4.3)

For small alpha, the root will be large, as the function will be very “flat” as it crosses zero. For alpha moderate to large, the function will be very rapidly changing as it crosses the y-axis near x = 0. This problem provides a simple example of some root-finding and a quite good test of software. Of course, we already have the answer and can see it clearly if we draw the $efn$ function and also draw a line for $x$-axis. Let us look at the cases alpha = 1 and alpha = 0.02. The $efn$ function is drawn in dashed and dotted, respectively, by the code that follows. Note that an attempt to find a root in an interval where the end points do not have function values with different signs gives an error (Figure 4.1).

```
cat("*exponential example*")
## exponential example
require("rootSolve")
alpha <- 1
efn <- function(x, alpha) {
    exp(-alpha * x) - 0.2
}
zfn <- function(x) {
    x * 0
}
tint <- c(0, 100)
curve(efn(x, alpha = 1), from = tint[1], to = tint[2], lty = 2,
    ylab = "efn(x, alpha)")
title(sub = "Dashed for alpha = 1, dotted for alpha = 0.2*")
curve(zfn, add = TRUE)
curve(efn(x, alpha = 0.02), add = TRUE, lty = 3)
rform1 <- "-log(0.2)/1
rfroot2 <- -log(0.2)/0.02
resrl <- uniroot(efn, tint, tol = 1e-10, alpha = 1)
cat("alpha = 1", "\n")
## alpha = 1
cat("root(formula)=", rform1, " root1=", resrl$root, " tol=",
    resrl$estim.prec,
    " fval=", resrl$f.root, " in ", resrl$iter, "\n")
## root(formula)= 1.609 root1= 1.609 tol= 0.0005702 fval= 0 in 13
resr2 <- uniroot(efn, tint, tol = 1e-10, alpha = 0.02)
cat("alpha = 0.02", "\n")
## alpha = 0.02
cat("root(formula)=", rform2, " root2=", resr2$root,
    " tol=", resr2$estim.prec, " fval=", resr2$f.root, " in ", resr2$iter, "\n")
## root(formula)= 80.47 root2= 80.47 tol= 5.004e-11 fval= 9.381e-15 in 8
cat("\n")
```