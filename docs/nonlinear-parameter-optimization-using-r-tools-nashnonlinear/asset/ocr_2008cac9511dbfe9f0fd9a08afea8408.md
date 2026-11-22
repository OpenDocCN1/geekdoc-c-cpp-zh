```
dyn.load("/home/john/nlopr/supportdocs/tuning/rqmoler.so")
cat("Is the Fortran RQ function loaded?", .is.loaded("rqmoller"), "\n")
## Is the Fortran RQ function loaded? TRUE
```

We need to get the negative of the Rayleigh quotient for our maximal Eigensolution and then optimize it, which we do with the following code.

```
frqmoller <- function(x) {
  n <- length(x)
  rq <- 0
  res <- .Fortran("rqmoller", n = as.integer(n), x = as.double(x),
                  rq = as.double(rq))
  res$rq
}
nfrqmoller <- function(x) {
  (-1) * frqmoller(x)
}
tqcgr <- system.time(ansmi <- optim(x, fn = nfrqmoller, method = "Rcgmin",
                  control = list(trace=1, maximize = TRUE),
                  kkt = FALSE, trace = 1))[[3]]
```

# 18.4.2 Summary of Rayleigh quotient timings

Noting that these examples are, of course, just examples, let us look at the timings for different tasks in the Rayleigh quotient minimization for the Moler matrix of dimension 200 on our machine named J6

+   - In R, just building the Moler matrix of order 200 takes on average 147.857 ms, but the byte compiler reduces this dramatically to 42.787 ms.
+   - Our main comparison is with the function eigen(), which computes all eigensolutions in a mean time of 30.614 ms. This is very fast and hard to beat. Note that the overall time should add in the “build” if we compare with methods that develop the matrix implicitly.
+   - Once we have the matrix A, then computing the Rayleigh quotient in R takes an average of 0.215 ms, interpreted, or 0.201 ms, byte compiled.
+   - If we use the Moler matrix implicitly to compute the Rayleigh quotient in R, this takes an average of 5.602 ms, interpreted, or 5.291 ms, byte compiled.
+   - Using a Fortran version of the Rayleigh quotient called through frqmoller(), where the matrix is generated implicitly about 0.083 ms. For compatibility with a calling program that specifies the matrix, I actually tested a version of this with the matrix in the argument list but found almost identical timings. That is, I specified

```
frqmoller<-function(x, a)
```