# 14.4 Example problem: minimax regression

A very similar problem is the minimax or L-infinity regression problem. For a linear model, this is stated

```
x* = argmin_y(max(abs(Ax - y))) (14.8)
```

where A is the matrix of predictor variables (generally, one column is all 1's to provide a constant or intercept term) and y is the independent or predicted variable. That is, we replace the sum with maximum in finding the measure of the size of the absolute residuals.

Once again, our traditional optimization tools do poorly. We will use the data as above.

```
minimax <- function(x, A, y) {
  res <- y - A %*% x
  val <- max(abs(res))
  attr(val, "where") <- which(abs(res) == val)
  val
}
minimax <- function(x, A, y) {
  res <- y - A %*% x
  val <- max(abs(res))
}
require(optimx)
## Loading required package: optimx
```

```
st <- c(1, 1, 1)
ansm1 <- optimx(st, stminmax, gr = "grnd", method = "all", A = A, y = y)
## Warning: Replacing BFGS Gr with 'grnd' approximation
## Loading required package: numDeriv
## Warning: bounds can only be used with method L-BFGS-B (or Brent)
## Warning: bounds can only be used with method L-BFGS-B (or Brent)
```

```
print(summary(ansm1, order = value))
```

| ## | ucminf | 2.780301 | -1.9519752 | -1.00600 | 7.27790 | 49 |
| --- | --- | --- | --- | --- | --- | --- |
| ## | Rvmmin | 2.269671 | -1.7219634 | -1.02950 | 0.856668 | 73 |
| ## | nkb | 2.361915 | -1.8620677 | -1.01989 | 1.015446 | 375 |
| ## | BFGS | 0.000000 | 0.0000000 | 0.00000 | 0.000000 | 505 |
| ## | nm | 0.914282 | -0.9066519 | -1.10660 | 1.570571 | NA |
| ## | hjkb | 0.424068 | -0.6979692 | -1.12500 | 1.717397 | 446 |
| ## | lmbfgs | 0.503606 | -1.2808044 | -1.02800 | 2.130163 | 77 |
| ## | bobyqa | 3.194253 | -0.0163896 | -1.25020 | 4.747844 | 62 |
| ## | cg | 0.000000 | 0.0000000 | 0.00000 | 0.000000 | 96 |
| ## | CG | 0.974467 | -0.7610416 | -1.30768 | 4.942183 | 96 |
| ## | Nelder-Mead | 0.974467 | 0.7610416 | -1.30768 | 4.942183 | 96 |
| ## | L-BFGS-B | 0.974467 | 0.7610416 | -1.30768 | 4.942183 | 96 |
| ## | Rcgmin | 0.975069 | 0.7623942 | -1.30792 | 4.946218 | 1013 |
| ## | newuoa | 2.819482 | 0.5579348 | -1.21273 | 5.640493 | 79 |
| ## | grcals | niter | convcode | KKT1 | KKT2 | KKT3 |