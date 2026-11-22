```
## $generations
## [1] 0.0000e+00 0.0000e+00 -1.18516e-09 -9.83822e-10
## [[5]] -2.28939e-09
##
## $generations
## [1] 21
## $speakGeneration
## [1] 10
## $popsize
## [1] 100
## $operators
## [1] 122 125 125 125 125 126 125 126 0
```

# 15.3.8 Package GA

This package has many options. Here we will use only a simple setup, which may be less than ideal. The package is able to use parallel processing, for example. Because this package uses vocabulary and syntax very different from that in the *optimx* family, I have not been drawn to use it except in simple examples to see that it did work, more or less.

```
suppressPackageStartupMessages(require(GA))
set.seed(1234)
GA <- ga(type = "real-valued", fitness = function(x) -Rastrigin(x),
         min = c(-5.12, -5.12), max = c(5.12, 5.12), popsize = 50, maxiter = 1000, monitor = NULL)
print(summary(GA))
## -- Genetic Algorithm -------------------
##
## GA settings:
## Type                  =  real-valued
## Population size       =  50
## Number of generations =  1000
## Elitism               =  8
## Crossover probability =  0.8
## Mutation probability  =  0.1
##
## Search space =
##        x1      x2      x3      x4      x5
## Min -5.12 -5.12 -5.12 -5.12 -5.12
## Max  5.12  5.12  5.12  5.12  5.12
##
## GA results:
## Iterations             = 1000
## Fitness function value = -4.62579e-05
## Solution =
##              x1      x2      x3      x4
## [1,] -6.2239e-05 0.000180146 4.46949e-05 0.000138658
##
## [1,] -0.00041905
```