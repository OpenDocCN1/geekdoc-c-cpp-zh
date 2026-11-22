# Hobbs' weed infestation data

![](bbox=[0.22, 0.12, 0.78, 0.28])

# Figure 16.1

Now we will express the sum-of-squares function in R. First we will use an unscaled version of the loss function and residual. Then we will scale by simple powers of 10. Note that the data is embedded in the function.

```
hobbs.f <- function(x) { # Hobbs weeds problem -- function
  if (abs(12*x[3]) > 50) { # check computability
    fbad <- .Machine$double.xmax
    return(fbad)
  }
  res <- hobbs.res(x)
  f <- sum(res*res)
}
hobbs.res <- function(x) { # Hobbs weeds problem -- residual
  # This variant uses looping
  if(length(x) == 3) stop("hobbs.res -- parameter vector n!=3")
  y<-c(5.308, 7.24, 9.638, 12.866, 17.069, 23.192, 31.443,
       38.558, 50.156, 62.948, 75.995, 91.972)
  t <- 1:12
  if(abs(x[2]*x[3])>50) {
    res<-rep(x[1],12)
  } else {
    res<-x[1]/(1+x[2]*exp(-x[3]*t)) - y
  }
}
```

Let us try running this problem in optim() using the standard Nelder-Mead method starting at the vector expressed as c(100, 10, 0.1). This unscaled start point corresponds to c(1, 1, 1) in the following scaled version.

```
cat("Running the Hobbs problem - code already loaded - with Nelder-Mead\n")
## Running the Hobbs problem - code already loaded - with Nelder-Mead
start <- c(100, 10, 0.1)
f0 <- hobbs.f(start)
cat("Initial function value=", f0, "\n")
## Initial function value: 10495.3
tu <- system.time(anml <- optim(start, hobbs.f,
                                control = list(maxit = 5000)))[3]
```