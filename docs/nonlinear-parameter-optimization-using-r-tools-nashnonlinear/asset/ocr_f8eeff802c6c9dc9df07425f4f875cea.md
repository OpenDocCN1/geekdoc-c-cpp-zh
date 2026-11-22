Typically, such data consists of M observations on a number of variables. M can be a very large number. Communicating this data to the objective and constraint functions as well as to the functions to compute their derivatives is sometimes awkward task. Even when it is straightforward, it can be tedious and error prone. This difficulty is magnified when one wishes to apply a number of different minimization algorithms, because each may have its own structure.

In R, data available in the user workspace is generally available to lower level routines. We can see this in the following example, where `xx` and `yy` do not need to be passed in the call to `nlsLM()` of package **minpack.lm**. On the other hand, function `nls.lm()` (of package **nls.lm**) requires us to specify a data frame `data` as an argument in its call.

```
xx <- 1:12
YY <- exp(-0.1 * sin(0.3 * xx))
require(minpack.lm, quietly = TRUE)
data <- list(x = xx, y = YY)
## have to explicitly specify any exogenous data
ans1 <- nlsLM(YY ~ exp(p1 * sin(p2 * xx)), start = strt1, trace = FALSE)
ans1

## Nonlinear regression model
## model: YY ~ exp(p1 * sin(p2 * xx))
## data: parent.frame()
## p1 p2
## -0.0113 0.9643
## residual sum-of-squares: 0.0496
## Number of iterations to convergence: 7
## Achieved convergence tolerance: 1.49e-08

res <- function(par) {
  p1 <- par[1]
  p2 <- par[2]
  res <- exp(p1 * sin(p2 * xx)) - YY
  sum(res * res)
}
## Check the initial sum of squares
print(res(c(-0.1, 0.3)))

## [1] 0

## [1] and the final sum of squares
print(res(coef(ans1)))

## [1] 0.04957

## Now try with an optimizer (default method=Nelder-Mead)
ann <- optim(strt1, res)
ann

## $par
## p1 p2
## -0.01131 0.96426

## $value
## [1] 0.04957
```