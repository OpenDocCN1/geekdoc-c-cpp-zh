
counts where the result is “good,” namely, the sum of squares is less than 2.6 and will ignore the KKT conditions.

| | hbates | shobbs | uhobbs | Sum |
|---|---|---|---|---|
| PBGS | 195 | 298 | 501 | 994 |
| bobbya | 925 | 842 | 79 | 1846 |
| CG | 8 | 1 | 0 | 9 |
| hjkb | 266 | 874 | 19 | 1159 |
| L-BFGS-B | 944 | 835 | 373 | 2150 |
| Nelder-Mead | 933 | 901 | 301 | 2139 |
| newuoa | 950 | 848 | 183 | 1981 |
| nlme | 186 | 256 | 181 | 623 |
| nlmnb | 946 | 897 | 861 | 2704 |
| nkb | 896 | 764 | 588 | 2248 |
| Rcgmin | 319 | 529 | 271 | 1114 |
| Rvmmin | 210 | 349 | 717 | 1276 |
| spg | 16 | 754 | 0 | 770 |
| ucminf | 923 | 733 | 811 | 2467 |
| Sum | 7187 | 8482 | 5241 | 20910 |

Here we see that the scaled model has a decided advantage over the unscaled one. For some of the methods, the scaled model seems favored in comparison to the Bates reparameterization.

## 16.7.2 Robustness of nonlinear least squares methods

For nonlinear least squares solvers, we can perform a similar robustness exercise, using the same starting points to allow for comparisons. Here we will not follow through with the Hessian eigenvalues, but only look at results where the sum of squares does not exceed 2.6.

```
## Loading required package: nlmrt
## Loading required package: minpack.lm

## save computation by reading data
nlmru <- dget(file = "supportdocs/scaling/nlmru.dput*")
nlmru <- dget(file = "supportdocs/scaling/nlmru.dput*")
nlmru <- dget(file = "supportdocs/scaling/nlmru.dput*")
nlmru <- rbind(nlmru, nlmru, nlmru)
nlmru <- as.data.frame(nlmru)
nlmru[, "y"] <- as.character(nlmru[, "meth"])
nlmru[, "model"] <- as.character(nlmru[, "model"])
nlmru <- as.data.frame(nlmru)
rownames(nlmru) <- NULL
nlmruall$value[which(is.na(nlmruall$value))] <- 1e+300
nlmru[12, 2, 6] <- FALSE
nlmruall$Value <- nlmruall$value < 2.6
## Subsets by models and methods
mynltab <- table(nlmru$12,6, nlmru$meth, nlmru$model)[2, , ]
mynltab <- addmargins(mynltab)
```

```
rownames(mynltab) <- c(rownames(mynltab)[1:3], "Total")
colnames(mynltab) <- c(colnames(mynltab)[1:3], "Total")
print(mynltab)
```

| | hbates | shobbs | uhobbs | Total |
|---|---|---|---|---|
| nls | 902 | 695 | 695 | 2292 |
| nlsLM | 962 | 816 | 817 | 2595 |
| nlxb | 960 | 879 | 919 | 2758 |
| Total | 2824 | 2390 | 2431 | 7645 |

In the above table, it is clear that the Bates form of the model is the easiest for the methods to solve from random starts. It also appears that nlxb() does a little better than nlsLM(). I believe (but have not verified) that this is due to the latter code using some elements of nls() and not attempting a solution when the Jacobian is effectively singular at the start. By contrast, I did not bother to check this possibility in writing nlxb(), and the Levenberg-Marquardt stabilization is able to move the parameters to values where the sum of squares is reduced. I have seen instances of this behavior on several occasions. nls() also seems to exit in a "failure" if a singular Jacobian is encountered along the minimization trajectory.

There are also some "failures" that I investigated where the reported result is on a plateau or saddle point with small residual and/or near singular Hessian. One such is obtained by nlsLM() or nlxb() from starting point 67 when trying to use the scaled Hobbs model. Note that it is important to properly initiate the random number generator to be able to reproduce results in cases like this. That is, starting parameter set 67 is dependent on how we initiate the random number generator and how we subsequently generate parameter values.

We omit some of the exploratory work to find the particular solution to examine but give a few hints on how the search is done. Here we use the final parameters found by nlsLM() from this starting point with the scaled Hobbs model. Computing the gradient and the Hessian, we see that whether we use scaled or unscaled models, the Hessian is effectively singular, but the gradient is not null. nls() does not return a solution for this start and model, while nlxb() returns a result similar to that examined.

```
which(nlruna1$start == 67)
## [1] 193 194 195 3079 3080 3081 5965 5966 5967
test <- nlruna1[195, ]
print(test)
##          b1       b2       b3 value coov start model meth it2.6
## 195 40.2016 19420.60 1.80099 9133.98    0    67 shobbs nlsLM FALSE
tpar <- c(test["b1"], test["b2"], test["b3"])
tpar <- unlist(tpar) # this seems to be necessary
opam <- tpar * c(0.01, 0.1, 10) # scaled parameters
names(opam) <- names(tpar) # scaled parameters
## scaled parameters
ftest <- shobbs.f(tpar)
ftest
## [1] 9133.98
gg <- shobbs.g(tpar)
gg
## [1] 0.510603 0.482218 70.795188
require(numDeriv)
## We use Jacobian of gradient rather than hessian of function
hh <- jacobian(shobbs.g, tpar)
hh
##          [,1]        [,2]        [,3]
## [1,]  188371.371634 -2.76312097 -5258.67826
## [2,]   -2.76112   0.00787602     0.03935
## [3,] -5258.67826   0.03935276   8548.91821
eigen(hh)$values
## [1] 1.88525e+05 8.39527e-03 2.90094e-04
## ... BUT ...
utest <- hobb.f(tpar)
utest
## [1] 9133.98
gu <- hobb.g(tpar)
gu
## [1]  5.10063e-03 4.82218e-02 7.07952e+02
hu <- jacobian(hobb.g, tpar)
eigen(hu)$values
## [1] 8.54892e+05 1.85137e-01 2.90094e-04
```

## 16.8 Strategies for scaling

From the above examples, let us distill some ideas on how to approach scaling in nonlinear models.

First, if your work is exploratory, and you work interactively, it is possible that you do not need to spend a lot of effort on scaling. In this case, my inclination is to try the computations in the form that is presented to you, but watch for obvious differences in scale. If it is easy to adjust the computations, as in the scaled Hobbs versus unscaled form, then that seems to be a worthwhile thing to do.

For scripts that are to be run by others and/or automated into tools where there will be limited chance for meaningful intervention, there is a much higher level of scrutiny needed. One then looks to arrange that parameters are in a reasonable scale and that all have a moderately similar magnitude. Starting values should be considered for their concordance with reality of the underlying system. We did this with the Hobbs problem by considering that the Asym parameter should not be less than the largest value of the modeled variable.

As I will state in other words elsewhere, highly accurate starting values are generally not needed, but really wild or lazy choices are asking for trouble. Generally, some quite simple rules can generate good starts. I recommend loose bounds on parameters to keep them away from ridiculous values.

Transformations are valuable but can be time consuming and error prone to code. However, for parameters that must be positive, I suggest using blog = log(b) as the working parameter. Suppose we wanted the asymptote Asym to always be positive inside the model functions. Then AsymL = log(Asym) would be chosen as the working parameter and early in the central function that computes the residuals (for a nonlinear least squares) we would have

```
Asym <- exp(AsymL)
```

Asym is now always positive, but we do not impose a bounds constraint separately.

After results are obtained, I believe it is almost always worth checking the KKT conditions. This can be computationally expensive but making use of erroneous values is much more directly costly to us in money, effort, and reputation. Of course, before running the KKT calculations, it is a really good idea to check that the optimizer used has returned a satisfactory termination code. I have on a number of occasions seen messages 'Your program does not work right' from users who have not bothered to note that converge or some similarly named return code is telling them the results are likely wrong.

## References

- Karush W 1939 Minima of functions of several variables with inequalities as side constraints. Master's thesis, MSc Dissertation, Department of Mathematics, University of Chicago, Chicago, IL.
- Kuhn HW and Tucker AW 1951 Nonlinear programming. Proceedings of 2nd Berkeley Symposium, pp. 481–492, Berkeley, USA.
