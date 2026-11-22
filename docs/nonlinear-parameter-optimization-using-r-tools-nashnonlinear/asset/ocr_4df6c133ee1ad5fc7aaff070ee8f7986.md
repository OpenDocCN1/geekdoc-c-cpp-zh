Let us try using the parscale offered by optim. Note that many optimization tools do NOT include this facility. For the BFGS method, we will include a trace so that we can check if the initial function value is as expected. It is easy to get the wrong scaling values in parscale.

```
cat("Try using parscale\n")
## Try using parscale
start <- c(100, 10, 1)
ampsp1 <- c(optim(start, hobb.f, control = list(trace = FALSE,
parscale = c(100, 10, 0.1)))
optim("Nelder" = parscale, ampsp1)
## Nelder + parscale : f( 196.145 , 49.116 , 0.313398 ) = 2.58765
## after 196 Fn & Na gr evals
abFps1 <- optim(start, hobb.f, gr = hobb.g, method = "BFGS",
control = list(trace = TRUE, parscale = c(100, 10, 0.1)))
## initial value 10698.287754
## iter 10 value 1023.938721
## iter 20 value 45.644964
## iter 30 value 2.629944
## final value 2.587277
## converged
optim("BFGS + parscale", abFps1)
## BFGS + parscale : f( 196.186 , 49.0916 , 0.31357 ) = 2.58728
## after 119 Fn & 36 gr evals
```

Using parscale is, as we see, equivalent within some small rounding errors of using the explicit scaling. Possibly it is my own prejudice, but I prefer the explicit scaling and find it easier to use.

# 16.4 The KKT conditions and scaling

For an unconstrained objective function f(x), the KKT (Karush–Kuhn–Tucker) conditions (Karush, 1939; Kuhn and Tucker, 1951) for a (local) minimum at y are that the gradient of f at y is null and that the eigenvalues of the Hessian of f at y are all positive. The gradient is the vector of first derivatives of f with respect to the parameters (evaluated at y). The Hessian is the matrix of second derivatives.

Of course, “null” and “positive” are ideas that presume exact arithmetic. The reality is that we want the gradient to be “small.” For the Hessian, we want all eigenvalues positive as a first condition. That is relatively easy to check. However, if the ratio of smallest to largest eigenvalue is less than, say, 1e–6, we may suspect that the Hessian is very close to singular. This means that we cannot be sure that we are at a local minimum. Interpreted another way, it suggests that it is difficult to determine the minimum as a region of parameter space may be “flat.”