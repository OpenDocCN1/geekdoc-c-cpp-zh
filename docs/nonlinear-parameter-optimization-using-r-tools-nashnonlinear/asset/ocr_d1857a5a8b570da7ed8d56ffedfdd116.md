The main steps in using this approach repeat for each iteration of a method.

+   At the start of the iteration, the gradient (or a proxy) is computed. For each component i of the gradient, if gradient_i * (bdmsk_i + 2) < 0, then the objective DECREASES as we hit the bound, so we cannot proceed in that direction without moving into the infeasible region. In this case, we set gradient_i = 0. Otherwise, we “free” the parameter by setting bdmsk_i = 1.

+   Once we have a search direction t, we want to perform a line search along it. However, we cannot proceed further than the upper or lower bound in each parameter direction. If the current parameters are par, then for t_i > 0, we can only go as far as (upper_i - par_i)/t_i, while if t_i < 0, the limit is (lower_i - par_i)/t_i. Clearly, if t_i = 0, we need not limit the stepsize. Looping over all components of t, we reduce the steplength allowed for the line search to the smallest value found.

+   Once our line search selects a steplength and new set of parameters, we check the bounds and reset indicators appropriately. Clearly, we only need to look at currently free parameters. However, there is the consideration that we may have move to a point very close to a bound. This forces us to use a tolerance for the “closeness.” I check if

(par_ - lower_) < ceps * (abs(lower_) + 1) (11.8)

with a similar test on upper bounds. This test is scaled to the size of the bound, with 1 added to avoid difficulties with the very commonly encountered bound at zero. For eps, I have been using 100 * macheps, where macheps is the floating-point machine precision in use. However, I am always concerned that tolerances such as this will be inappropriate for some problems.

Rvmin() from the package of the same name uses this approach. I believe, but have not closely examined the codes, that method L-BFGS-B from the function optim() and bobyqa() from package minqa use similar techniques.

```
ans4 <- optimx(start, fn = f1b, method = c("Rvmin", "L-BFGS-B",
"bobyqa"), lower = 10, upper = up, control = list(trace=0))
## Warning: Replacing NULL gr values with 'numDeriv' approximation
print(summary(ans4))
##
##       p1 p2     p3 p4     value fevals gevals niter
## Rvmin  2  2 2.1091 4 32.106    106    22    NA
## L-BFGS-B 2  2 2.1091 4 32.106     7     7    NA
## bobyqa 2  2 2.1091 4 32.106    44    NA    NA
##
## convcode  KKT1 KKT2 xtime
## Rvmin       0    TRUE TRUE 0.012
## L-BFGS-B    0 FALSE TRUE 0.004
## bobyqa      0 FALSE TRUE 0.000
```