For "SANN" "maxit" gives the total number of function evaluations: there is no other stopping criterion. Defaults to "10000".

Nonetheless, let us try this method on our five-dimensional problem, using all 1's as a start. We will also fix a random number generator seed and reset this for each method to attempt to get some consistency in output.

```
myseed <- 1234
set.seed(myseed)
ansann1 <- optim(par = start1, fn = Rastrigin, method = "SANN",
                 control = list(trace = 1))

##  sann objective function values
##  initial    value 5.000000
##  iter     1000 value 5.000000
##  iter     2000 value 5.000000
##  iter     3000 value 5.000000
##  iter     4000 value 5.000000
##  iter     5000 value 5.000000
##  iter     6000 value 5.000000
##  iter     7000 value 5.000000
##  iter     8000 value 5.000000
##  iter     9000 value 5.000000
##  iter     9999 value 5.000000
##  final    value 5.000000
##  sann stopped after 9999 iterations
print(ansann1)

## $par
## [1] 1 1 1 1 1
##
## $value
## [1] 5
##
## $counts
## function gradient
##     10000       NA
##
## $convergence
## [1] 0
##
## $message
## NULL
```

Sadly, not only do we make no progress but also the convergence code of 0 implies that we have a "success," even though we have used the maximum number of function evaluations permitted. My opinion is that SANN should be dropped from the function `optim()`.

# 15.3.2 Package GenSA

Given that `GenSA` uses a 30-dimensional Rastrigin function as its example, we can anticipate a more successful outcome with this tool, and indeed this package does