of these are for real variables. However, much of LP is for integer or mixed-integer variables. The package `Rglpk` (Theussl and Hornik, 2013) provides an interface to the Gnu LP Kit and can handle both real- and mixed-integer problems. The same authors provide `Rsymphony` (Harter et al. 2013) and `ROI` (Hornik et al. 2011) for mixed-integer programming problems. These are all quite complicated packages, with a style for inputting a problem that is quite different from the problem statements we have seen elsewhere in this book.

Similarly, Jelmer Ypma of the University College London offers interfaces `nloptr` to Steven Johnson's NLopt and `ipoptr` to the COIN-OR interior point optimizer(`ipopt` ). (This should not be confused with `ipop` ) from `kernlab`.) These are not part of the CRAN repository and like the tools of the previous paragraph require installation at a way that is not common with other R packages. I have decided not to discuss either set of tools as I have not had enough experience with them to comment fairly. However, it is important to note that interior point methods have been much discussed in the optimization literature over the past two decades, and there is no mainstream R package that addresses the need. Nor does R appears to offer any tool for convex optimization at the time of writing.

There are also R interfaces to some commercial solvers. `Rcplex` is an interface to the CPLEX optimization engine. The history of this suite of solvers is described in http://en.wikipedia.org/wiki/CPLEX. The R interface appears to support only Linux platforms. Similarly, `Rmosek` (http://rmosek.r-forge.r-project.org/) is an R interface to the MOSEK solvers and claims to deal with large-scale optimization problems having linear, quadratic, and some other objectives with integer constraints. Again, installation will be nonstandard because the user must first install the commercial package. I will have no experience with such packages and will not provide a treatment here.

There are R packages that build on some of the tools above. For example, package `parma` for "Portfolio Allocation and Risk Management Applications" calls the `Rglpk` tools. In the rest of this chapter, we will look at using some of them for some illustrative problems of a statistical nature.

# 14.3 Example problem: L1 regression

Traditional regression estimation problems minimize the sum of squared residuals. However, there are many arguments in favor of other loss functions based on the residuals (L-infinity or minimax regression, M-estimators, and others). Here we will look at L1 or least absolute deviations (LAD) regression. For a linear model, this is stated as

```
x* = argmin_x (sum(abs(Ax - y))) (14.1)
```

where A is the matrix of predictor variables (generally one column is all 1's to provide a constant or intercept term) and y is the independent or predicted variable. Instead of minimizing the sum of squared residuals, we are minimizing the sum of absolute values.