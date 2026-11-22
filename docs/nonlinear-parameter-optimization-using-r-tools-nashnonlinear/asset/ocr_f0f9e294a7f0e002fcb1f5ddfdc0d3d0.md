```
## $eminimum
## [1] 4.9999
##
## $objective
## [1] -4788
minx <- optimize(ml, interval = c(-5, 5))
## Warning: NaNs produced
## Warning: NA/Inf replaced by maximum positive value
print(minx)
## $eminimum
## [1] 4.9999
##
## $objective
## [1] -4788
## But we missed the solution!
min2 <- optimize(mlp, interval = c(-5, 55))
print(min2)
## $eminimum
## [1] 20.624
##
## $objective
## [1] -7792.1
```

The failure of `optimize()` to tell us that the minimum has not been found is a weakness that I believe is unfortunate. We can easily check if the function has a small gradient. However, it is also suspicious that the reported minimum is at the limit of our supplied interval.

Adding better safeguards to a version of `optimize()` is one of the tasks on my "to do" list.

# ## 5.5 The line-search subproblem

One-dimensional minimization occurs very frequently in multiparameter optimizations, where a subproblem is to find "the minimum" of the function along a search direction from a given point. In practice, because the search direction is likely to be imperfect, a precise minimum along the line may not be required, and many line-search subprocceses seek only to provide a satisfactory improvement. Note also that the "point + step" formulation is more convenient than the interval start approach for the line search, although interval approaches may have their place in trust region methods where there is a limit to how far we want to proceed along a particular search direction.