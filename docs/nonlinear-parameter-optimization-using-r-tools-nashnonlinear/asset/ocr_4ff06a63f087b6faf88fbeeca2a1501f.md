```
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
##
## Residual standard error: 0.536 on 9 degrees of freedom
##
## Number of iterations to convergence: 0
## Achieved convergence tolerance: 2.13e-07

anls2$m$deviance()
## [1] 2.587
```

Note that the sum of squared residuals is the square of the residual standard error times the degrees of freedom. We can also use the `deviance()` supplied in the solution object.

# ## 6.5.2 Converting model expressions to sum-of-squares functions

Sometimes we want to use an `R` function to compute the residuals, Jacobian, or the sum-of-squares function so we can use optimization tools like those in `optim()`. See Section 6.6. So far, we have looked at tools that express the problem in terms of a model expression.

We can, of course, write such functions manually, but package `nlmrt` and some others offer tools to do this, such as four tools that start with

+   - model2ssfun() : to create a sum of squares function;
+   - model2resfun() : to create a function that computes the residuals;
+   - model2jacfun() : to create a function that computes the Jacobian;
+   - model2grfun() : to create a function that computes the gradient.

These functions require the formula as well as a “typical” starting vector (to provide the names of the parameters).

There are also two tools that work with the residual and Jacobian functions and compute the sum of squares and gradient from them.

+   - modss() : to compute the sum of squares by computing the residuals and forming their cross-product;
+   - modgr() : to compute the gradient of the sum of squares from the residuals and the Jacobian.

These two functions require functions for the residuals and the Jacobian in their calling syntax.

# ## 6.5.3 Help for nonlinear regression

This book is mostly about the engines inside the vehicles for nonlinear optimization, but many people are more concerned with the bodywork and passenger