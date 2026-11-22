We could check the functions by running the following code.

```
# Check Functions:
xx <- rep(1, 3)
resfn
print(resfn(xx, d, C))
jacfn
print(jacfn(xx, d, C))
ggfun
print(ggfun(xx, d, C))
ggfun::print(ggfun(xx, d, C))
```

Using `nlfb()` from package `nlmrt` is straightforward.

```
require(nlmrt, quietly = TRUE)
stt <- c(p1 = 0, p2 = 0, p3 = 0)
strt <- c(p1 = 0, p2 = 0, p3 = 0)
acnlfb <- nlfb(strt, resfn, jacfn, lower = 0, matvec = d, A = C)
acDnlfb

# nlmrt class object: x
# rescale sumsquares = 0.55031 on 19 observations
# after 3 Jacobian and 4 function evaluations
# name coef SE tstat pval gradient JSingval
# p1 0.233008 0.01645 14.16 1.80e-14 -3.94e-11 41.11
# p2 0.407237 0.00032 25.41 2.39e-14 -2.97e-12 11.57
# p3 0.101946 0.009912 10.32 7.93e-09 6.798e-11 16.07
```

Finally, let us try some summary tools. We note that starting on the bounds does not yield a solution for `bobyqa()` and `nmkb()`. The latter code specifically says NOT to start on the bound, but this is not mentioned for `bobyqa()`, although this outcome is not totally surprising to me given that this code does use some heuristics that might not always work. We get solutions when we alter the start. Also note how we would call the optimizers without a gradient function.

```
require(optimx, quietly = TRUE)
strt <- c(p1 = 0, p2 = 0, p3 = 0)
atrt <- c(p1 = 0.1, p2 = 0.1, p1 = 0.1)
lo <- c(0, 0, 0)
aop <- optimx(strt, resfn, ggfun, method = "all", lower = lo,
matvec = d, A = C)

# Loading required package: numDeriv
# Attaching package: 'numDeriv'
# The following object is masked from 'package:maxLik':
#
# hessian
# Warning: no non-missing arguments to max; returning -Inf
# Warning: no non-missing arguments to min; returning Inf
# Warning: maxit cannot be started if any parameter on a bound

summary(aop, order = value)
```