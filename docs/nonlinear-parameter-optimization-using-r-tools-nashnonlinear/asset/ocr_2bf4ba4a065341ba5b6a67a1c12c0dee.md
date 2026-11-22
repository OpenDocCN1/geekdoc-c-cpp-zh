Requiring the second derivatives of the residuals from users is rare, and rarer than it ought to be in the author's view. However, Hessian matrix information is commonly used in deciding if a solution is acceptable. Moreover, Hessians ought to be more commonly used in nonlinear least squares computations instead of "standard" approximations to the Jacobian of the residuals, which leave out some of the Hessian information.

Computing adequately precise derivatives is important for the proper working of some optimization tools, particularly those that make explicit use of gradient information. This is especially true of methods from the conjugate gradient /truncated Newton and quasi-Newton / variable metric families of methods, of which there are a great many algorithms and implementations, for example, Nielsen (2000), Nash (2011a), Nash (2011b), Nielsen and Mortensen (2012), Byrd et al. (1995), Dai and Yuan (1999).

For such optimization methods, it is generally considered that derivatives calculated from analytic functions are likely to work best. Such functions require either human or computer symbolic mathematics, or else automatic differentiation (there are quite good explanations at http://en.wikipedia.org/wiki/Automatic_differentiation and http://www.autodiff.org), which programmatically applies the chain rule and other algorithms to the program code of our function. A number of practitioners use automatic differentiation in optimization, for example, the NEOS web-based optimization system (http://www.neos-server.org) and the AD Model Builder software (http://admb-project.org). These have justifiably attracted a certain following, but my experience is that they require considerable effort to use. On the other hand, many workers, including some very prominent developers of optimization software, prefer to work with numerically approximated derivatives or with methods that obtain this information implicitly.

When symbolic or automatic derivatives are not available, numerical approximations are generally employed. As a rather poor example, simple forward derivative approximations can be computed by code such as

```
gr <- function(par, ...) {
  fbase <- myfn(par, ...) # ensure we have right value, may not be necessary
  df <- rep(NA, length(par))
  teps <- eps * (abs(par) + eps)
  for (i in 1:length(par)) {
    dx <- par
    dx[i] <- par + teps[i] # Dangerous step if a constraint
  is in Che way!
  fdf <- (myfn(dx, ...) - fbase)/teps[i]
  if (!is.finite(fdf) | is.nan(fdf))
    df[i] <- 0 # Is this a good choice?
  df[i] <- fdf
}
df
}
```