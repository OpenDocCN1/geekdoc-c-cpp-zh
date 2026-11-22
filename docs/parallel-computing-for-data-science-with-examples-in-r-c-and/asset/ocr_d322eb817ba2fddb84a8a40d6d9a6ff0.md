# 3.6. IMPROVED VERSION

For example, say we are currently working with the predictor set (2,3,4). Let X denote the analog of X for this set. Then it can be shown that X'X is equal to the 3x3 submatrix of X'X corresponding to rows 3-5 and columns 3-5 of the latter.

So it makes sense to calculate X'X once and for all, and then extract submatrices as needed.

# 3.6.1 Code

```
# regresses response variable Y column against
# all possible subsets of the Xi predictor variables ,
# with subset size up through k; returns the
# adjusted R-squared value for each subset
#
# this version computes X'X and X'Y first , and
# stores it at the workers
#
# scheduling methods:
#
# static (clusterApply())
# dynamic (clusterApplyLB())
# reverse the order of the tasks
# varying chunk size (in dynamic case)
#
# arguments:
# cls: cluster
# x: matrix of predictors , one per column
# y: vector of the response variable
# k: max size of predictor set
# reverse: TRUE means reverse the order of
# the iterations
# dyn: TRUE means dynamic scheduling
# chunksize: scheduling chunk size
# return value:
# R matrix, showing adjusted R-squared values ,
# indexed by predictor set
snowapr1 <- function(cls,x,y,k,reverse=F,dyn=F,
chunksize=1) {
require(parallel)
# add 1s column
```