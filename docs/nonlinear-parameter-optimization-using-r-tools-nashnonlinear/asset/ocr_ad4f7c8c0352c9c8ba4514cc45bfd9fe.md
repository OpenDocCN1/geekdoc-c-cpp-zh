```
```
JJ <- jacsoln(alx&par)
evd(JJ)$d
## [1] 3.3853e+00 2.4743e-06
res <- dsalnex(alx&par)
res
## [1] 0.20548 -0.37569
g <- t(JJ) %*% res
g
## [,1]
## [1,] 6.8001e-05
## [2,] 1.0596e-06
fn <- dsalnex(alx&par)
fn
## [1] 0.18336
H <- hessian(sdsaln, alx&par)
H
## [,1] [,2]
## [1,] 2.2522e+01 3.0642e-05
## [2,] 3.0642e-05 8.2190e-01
eigen(H)$values
## [1] 22.5220 0.8219
```
```

Thus the gradient of the sum of squares at the reported answer is nearly null, and the Hessian is positive definite. We have found a local minimum of the sum-of-squares function, but it is not a solution of the NLEs. Again, for the moment, we will not search for the reasons why `nls.lm` has converged to the particular point returned.

Which of the methods is the most efficient? We have used `microbenchmark`, so we have the timing on a particular machine (in Chapter 18, we see how to calibrate such timings to that machine). Note that the output from `optimx` above includes a single timing for each method, while `microbenchmark` provides a set of such timings. As the optimization results were generally unacceptable, we will not deal with them further.

We also have some data on the number of residual evaluations (`fevals`), Jacobian evaluations (`jevals`), or "iterations." Unfortunately, the last element is not comparable between methods. We also may have some return code from a method that may provide information on the validity of the returned solution. Note that the output from `optimx` above includes similar information.

First, let us look at the returned parameters and residuals. This restates what we already know, that is, that all but `nls.lm` and `optimx` return the solution at `c(1, 1)`.