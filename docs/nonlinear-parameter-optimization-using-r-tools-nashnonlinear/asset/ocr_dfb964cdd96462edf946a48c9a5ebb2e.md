+   - function spg from BB (Varadhan and Gilbert, 2009), an R implementation of the Birgin and Raydan (2001) code by Ravi Varadhan;
+   - package ucminf (Nielsen and Mortensen, 2012), a variable metric method using an unseen Hessian approximation with a line search due to Nielsen (2000);
+   - functions nmkb and hjkb from package dfoptim (Varadhan and Borchers, 2011), which are Kelley's (1987) variant of the Nelder–Mead method with bounds and a Hooke and Jeeves (1961) method with bounds
+   - methods newuoa and bobyqa from package minqa (Bates et al. 2010), an interfacing of Powell's BOBYQA Powell (2009) that is written in Fortran;

# 9.1.2 Example use of optimx()

Let us use the traditional Rosenbrock function fr() with, where it can be used, the analytic gradient frg() as presented in Chapter 8.

```
require(optimx)

## Loading required package: optimx

fr <- function(x) {
  ## Rosenbrock Banana function
  x1 <- x[1]
  x2 <- x[2]
  100 * (x2 - x1 * x1)^2 + (1 - x1)^2
}

frg <- function(x) {
  ## Gradient of Rosenbrock Banana function
  x1 <- x[1]
  x2 <- x[2]
  g1 <- 400 * (x2 - x1 * x1) * x1 - 2 * (1 - x1)
  g2 <- 200 * (x2 - x1 * x1)
  gg <- c(g1, g2)
}

setopt <- c(-1.2, 1)
arb <- optimx(par = setopt, fn = fr, gr = frg, method = "all")

## Loading required package: numDeriv
## Warning: Bounds can only be used with method L-BFGS-B (or Brent)
## Warning: Bounds can only be used with method L-BFGS-B (or Brent)
## Warning: Bounds can only be used with method L-BFGS-B (or Brent)

print(summary(arb, order = value))

## p1 p2 value fevals gevals niter
## Rvmmin 1.0000 1.0000 1.706e-26 59 39 NA
## nlmnb 1.0000 1.0000 4.292e-22 43 36 35
## Rcgmin 1.0000 1.0000 8.605e-18 735 434 NA
## Rvmminb 1.0000 1.0000 1.706e-26 59 39 NA
## ucminf 1.0000 1.0000 2.179e-15 257 NA NA
## bobyqa 1.0000 1.0000 2.266e-13 47 47 NA
## BFGS 1.0000 1.0000 2.266e-13 47 47 NA
## CG 1.0000 1.0000 2.266e-13 47 47 NA
## Nelder-Mead 1.0000 1.0000 2.266e-13 47 47 NA
```