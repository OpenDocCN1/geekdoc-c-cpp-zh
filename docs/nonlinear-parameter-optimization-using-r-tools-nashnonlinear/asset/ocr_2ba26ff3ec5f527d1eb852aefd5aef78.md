# 21

# Miscellaneous nonlinear estimation tools for R

This chapter concerns a number of R tools that are extensions or accessories to the materials we have discussed so far. Because they are treated here at the end of the book does not mean that they are unimportant. However, my concerns have been the machinery to find estimates of nonlinear parameters by optimizing functions. A number of the tools in this chapter stress other aspects of statistical estimation that illuminate the data or models in other ways.

# 21.1 Maximum likelihood

As maximum likelihood estimation is such a common task in computational statistics, several tools and packages exist for carrying out some of the forms of ML tasks.

mle in the stats4 (part of the base R distribution, R Core Team (2013), but it appears that one needs to log in with require(stats4) ) is intended for minimizing a function minuslogl using a method chosen from optim() . This tool appears to have fallen into disuse, possibly because it seems to be rather fragile. However, it does compute the solution for our Hobbs maximum likelihood example introduced in Chapter 12, and we include an illustration of use of fixed parameters (masks).

```
```
require(stats4, quietly = TRUE)
hobbs.res <- function(x, y) ({
  # log scaled hobbs weeds problem -- residual base parameters on log(x)
  x <- exp(x)
  if (abs(x12 > (x1) > 50) {
    if (abe(x12 > (x1) > 50) {
      # check computability
    }
  }
}
```
```