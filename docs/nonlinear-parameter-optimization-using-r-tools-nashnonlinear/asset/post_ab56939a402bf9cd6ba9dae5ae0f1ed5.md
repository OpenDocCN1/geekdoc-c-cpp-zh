
function as our base model and use the starting parameter vector c(1, 1, 1). We transform this start for the unscaled Hobbs model and the Hobbs–Bates model. Moreover, we optimize only the scaled Hobbs function and then transform the parameters for the other two models at the supposed optimum. However, we do re-evaluate the unscaled and Bates functions to ensure we have the same solution.

| | fn value | p1 effect | p2 effect | p3 effect |
|---|---|---|---|---|
| hobbss - start | 10685.28775 | -0.9481658 | 0.7259787 | -0.771187 |
| uhobbs - start | 10685.28775 | -0.941062 | 0.7239787 | -0.771187 |
| hbates - start | 10685.28775 | -0.941062 | 1.689136 | -0.906786 |
| hbates - final | 2.58765 | 92.435940 | 40.769094 | 387.872740 |
| uhobbs - final | 2.58765 | 92.435940 | 40.769094 | 387.872740 |
| hbates - final | 2.58765 | 92.435940 | 405.478530 | 47.916044 |

The table shows that the effect of shifting one of the parameters by 1% near the starting parameters has a modest effect on the sum-of-squares function value. Indeed, the change in the function value is at most a modest 1.7%. By contrast, at the minimum, changing the asymptotic parameter (b1, sb1, or Asym) changes the sum of squares by better than 92%. For similar percentage changes to the other two parameters, both the hobbs.f() and shobbs.f() change identically, but for a 1% change in the parameters, the functions change roughly 41 and 388%, respectively. The Bates reparameterization is different, with the sum of squares being highly sensitive to the xmid parameter – a 605% change, while a 1% change in scale “only” results in a 48% change.

## 16.7 Robustness of methods to starting points

We are now in a position to examine whether scaling or reparameterization allows us to find solutions more easily. A frequent admonition to novice users of optimization and nonlinear modeling is to choose different and hopefully better starting points for the iterative methods. However, this is not always useful advice. If we knew our answer, we would not need the optimization!

For this exercise, we originally created 1000 points generated pseudo-randomly in a box that is bounded by 0 and 5 for each of the three scaled parameters. We then generated the unscaled and Bates starts. The code looked like this.

```r
# generate 1000 sets of points in [0, 5] with runif()
set.seed(1234)
nrun <- 1000
ustart <- matrix(runif(n * nrun, 0, 5), nrow = nrun, ncol = 3)
ustart <- cbind(ustart, diag(c(100, 10, 0.1)))
bstart <- matrix(NA, nrow = nrun, ncol = 3)
for (i in 1:nrun) {
  b1 <- ustart[i, 1]
  b2 <- ustart[i, 2]
  b3 <- ustart[i, 3]
  Asym <- 1/b3
  scale <- 1/b3
  xmid <- log(b2)/b3
  bstart[i, 1] <- xmid
  bstart[i, 2] <- xmid
  bstart[i, 3] <- scal
}
```

As the starts are equivalent, we can compare performance for the three models, namely, unscaled, scaled, and Bates. This exercise showed poorer results for the Bates model than I had expected, and in checking, I discovered that some starting parameter sets were inadmissible for the Bates model – infinite or NaN results were returned in function or gradient calculations. I then tried starting with the Bates model and generated parameters as in the code below. Note that we now not restrict the Asym parameter to be larger than 92 (the largest data value). This is not an absolute requirement because data can be higher or lower than our model, but it does avoid some inadmissible starts. Furthermore, the xmid parameter is limited to be between 2 and 11, and scale bigger than 0.05.

```r
## random Bates start generate 1000 sets of points in [0, 5) with runif()
set.seed(12345)
runm <- 1000
bstart <- matrix(runif(3 * runm, 0, 1), nrow = runm, ncol = 3)
minasymp <- 92
bstart[, 1] <- bstart[, 1] * (500 - minasymp) + minasymp
bstart[, 2] <- bstart[, 2] * 9 + 2 # inside t interval
scal0 <- 0.05
bstart[, 3] <- bstart[, 3] * (5 - scal0) + scal0 # no check for zero!
nrun <- runm
ustart <- bstart
for (i in 1:nrun) {
  Asym <- bstart[i, 1]
  xmid <- bstart[i, 2]
  scal <- bstart[i, 3]
  b1 <- Asym
  b2 <- exp(xmid/scal)
  b3 <- 1/scal
  ustart[i, 1] <- b1
  ustart[i, 2] <- b1/100
  ustart[i, 3] <- b2
  ustart[i, 2] <- b2/10
  ustart[i, 2] <- b2/10
  ustart[i, 3] <- b3
  ustart[i, 3] <- b3 * 10
}
dput(bstart, file = "supportdocs/scaling/batestrtb.dput")
dput(ustart, file = "supportdocs/scaling/batesstrtu.dput")
dput(ustart, file = "supportdocs/scaling/batesestru.dput")
```

However, even with the precautions in generating parameters above for the Bates model, the models sometimes gave infinite or NaN results on initial evaluation when trying the optimizations. Thus we eliminated some points from the starting set by finding the unique set that caused failure for any of the three models.

```r
exlist <- c() # empty
extype <- c() # to record type
nex <- 0

cat("Run scaled model -- ")
## Run scaled model --

for (i in 1:nrun) {
  # for (i in 1:160) {
  st <- as.numeric(ustart[i, ])
  ga <- shobbs.g(st)
  badgrad <- FALSE
  if (any(is.na(ga)) | any(!is.finite(ga))) {
    badgrad <- TRUE
  }
  if (badgrad) {
    exlist <- c(exlist, i)
    extype <- c(extype, "B")
  }
}
cat("found ", length(exlist) - nex, " bad starts\n")
## found 0 bad starts

nex <- length(exlist)
cat("Run scaled model -- ")
## Run scaled model --

for (i in 1:nrun) {
  # for (i in 1:160) {
  st <- as.numeric(ustart[i, ])
  ga <- shobbs.g(st)
  badgrad <- FALSE
  if (any(is.na(ga)) | any(!is.finite(ga))) {
    badgrad <- TRUE
  }
  if (badgrad) {
    exlist <- c(exlist, i)
    extype <- c(extype, "S")
  }
}
cat("found ", length(exlist) - nex, " bad starts\n")
## found 0 bad starts

nex <- length(exlist)
cat("Run unscaled model -- ")
## Run unscaled model --

for (i in 1:nrun) {
  # for (i in 1:160) {
  st <- as.numeric(ustart[i, ])
  ga <- hobbs.g(st)
  badgrad <- FALSE
  if (any(is.na(ga)) | any(!is.finite(ga)))
    badgrad <- TRUE
  if (badgrad) {
    exlist <- c(exlist, i)
    extype <- c(extype, "u")
  }
}
cat("Found ", length(exlist) - nex, " bad starts\n")

## found 38 bad starts

nex <- length(exlist)
exlist <- unique(exlist)
options(width = 80)
print(exlist)

##  [1] 11 28 94 99 119 120 175 265 281 347 358 373 442 446 474 538
## 541 551 557
##  [20] 579 595 595 616 250 623 671 693 723 731 774 776 780 832 871 878
## 900 945 986
```

We can now proceed to discover how well different methods fare in optimizing the sum-of-squares function under the three models.

### 16.7.1 Robustness of optimization techniques

Using package optimx, the code for running the calculations is straightforward but tedious and will be omitted here.

| | Marter | shobes | shobes | Total |
|---|---|---|---|---|
| ss=v2.6 | 6155 | 4869 | 8103 | 19116 |
| ss <2.6 | 7187 | 8482 | 5241 | 20910 |
| Total | 13342 | 13342 | 13342 | 40026 |

These results indicate that despite the stabilization provided by the reparameterization, the Bates model gives a lower success rate than the scaled Hobbs model, with the unscaled model showing much lower success. If we restrict our measure of success to those results also satisfying the KKT conditions, the unscaled model fails miserably, although this is likely a direct result of the lack of scaling. This lack of scaling increases the condition number of the unscaled Hessian, but the tolerances used for the KKT tests in optimx are 0.001 for the gradient and 1e-06 for the ratio of the smallest to largest Hessian eigenvalues. Note that the solution we are working with is the application of optimx() method BFGS to the first random start of the unconstrained Hobbs model. We scale this solution and compute the scaled Hobbs model quantities. The application of BFGS to the scaled version of the same start in the scaled Hobbs model actually does not succeed in finding a good solution. Such is life with nonlinear modeling.

```r
brunall$j12.6.k <- ( brunall$j12.6.k & brunall$kkt1 & brunall$kkt2)
mypopt26k <- table(brunall$j12.6.k, brunall$model, useNA = "no")
print(mypopt26k)
```

| | hbates | shobbs | shobbs |
|---|---|---|---|
| FALSE | 7841 | 7355 | 13342 |
| TRUE | 5501 | 5997 | 0 |

```r
## Get the first unscaled solution parameters
hobbs <- as.numeric(c(brun1[1, "b1"], brun1[1, "b2"], brun1[1, "b3"]))
cat("First unscaled solution has sum of squares=", hobbs.f(hobbs), "\n")
## First unscaled solution has sum of squares= 22.9947
```

```r
require(numDeriv)
hessian <- hessian(hobbs.f, hobbs)
## Residual of the unscaled function at this solution
print(hessian)
```

| | [,1] | [,2] | [,3] |
|---|---|---|---|
| [1,] | 0.225654 | -0.998172 | 910.664 |
| [2,] | -0.998173 | 4.427138 | -3989.510 |
| [3,] | 910.663644 | -3989.509799 | 3756349.376 |

```r
## Eigenvalues
print(eigen(hessian)$value)
## [1] 3.75635e+06 1.94973e-01 -1.96168e-04
```

```r
## Gradient of unscaled function
print(as.numeric(hobbs.g(hobbs)))
## [1] 0.0751719 -0.1095026 48.5989307
```

```r
## scale the parameters
shobbs <- hobbs * c(0.1, 0.01, 0.1, 10) # scale the parameters
shobbs.f <- hessian(hobbs.f, hobbs)
## Hessian of the scaled function at this solution (when scaled)
print(shobbs.f)
```

| | [,1] | [,2] | [,3] |
|---|---|---|---|
| [1,] | 2255.543 | -998.713 | 9108.64 |
| [2,] | -998.173 | 442.714 | -3999.51 |
| [3,] | 9108.636 | -3989.510 | 375631.49 |

```r
## Eigenvalues
print(eigen(shobbs.f)$value)
## [1] 40200.24451 63.07288 -0.56663
```

```r
## Gradient of scaled function
print(as.numeric(hobbs.g(hobbs)))
## [1] 7.51719 -1.09503 4.85989
```

In the above tables, we are working with 14 methods on slightly fewer than 1000 starting points. We can segment the results by method. We only display the
