```
## y~v0, control=list(trace=2))
afix4 <- Rvmin(start, lhobs.lik, lhobs.lg, bdmsk = bdmsk,
y = y0, control = list(trace = 0))
print(afix4)

## Spar
## [1] 1 1 1 1
## Svalue
## [1] 1520
## Counts
## [1] 5 2
## sConvergence
## [1] -1
## $message
## [1] "Rvmmin appears to have converged"
## bdmsk
## [1] 1 1 1 0
```

Let us now take the parameters from this run and use them on the four-parameter problem with all parameters free, that is, without masks.

```
start2 <- afix4spar
## new start
print(start2)
## [1] 1 1 1 1
## [1] 1 1 1 1
bdmsk <- rep(1, 4) ## EXPLICITLY free all parameters
all <- Rvmin(start2, lhobs.lik, lhobs.lg, bdmsk = bdmsk,
y = y0)
print(all)

## Spar
## [1] 5.2791 3.8937 -1.1597 -0.7672
## Svalue
## [1] 7.821
## Counts
## [1] 393 91
## sConvergence
## [1] 0
## $message
## [1] "Rvmmin appears to have converged"
```

Finally, let us return to the full four-parameter problem and then compare the work done by the two approaches.