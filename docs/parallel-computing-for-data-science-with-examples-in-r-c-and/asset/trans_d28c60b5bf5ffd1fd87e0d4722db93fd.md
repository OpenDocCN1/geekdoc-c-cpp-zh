

再次，将变量Y列与
# 所有可能的Xi预测变量子集，
# 子集大小最高达k；返回每个子集的
# 调整后的R平方值
#
# 调度参数：
# 静态（clusterApply()）
# 动态（clusterApplyLB()）
# 反转任务顺序
# 分块大小（在动态情况下）
#
# 参数：
# cls: Snow集群
# x: 预测变量矩阵，每列一个
# y: 响应变量向量
# k: 预测变量集的最大大小
# reverse: TRUE表示反转
# 迭代的顺序
# dyn: TRUE表示动态调度
# chunksize: 调度分块大小

1 在QR情况下，复杂度可能为O(m^2)，具体取决于正在计算的内容。

```
# return value:
#   R matrix, showing adjusted R-squared values,
#   indexed by predictor set

snowapr <- function(cls, x, y, k, reverse=F, dyn=F,
                    chunksize=1) {
  require(parallel)
  p <- ncol(x)
  # generate predictor subsets, an R list,
  # 1 element for each predictor subset
  allcombs <- genallcombs(p, k)
  ncombs <- length(allcombs)
  clusterExport(cls, "dolpset")
  # set up task indices
  tasks <- if (!reverse)
             seq(1, ncombs, chunksize) else
             seq(ncombs, 1, -chunksize)
  if (!dyn) {
    out <- clusterApply(cls, tasks, dochunk, x, y,
                        allcombs, chunksize)
  } else {
    out <- clusterApplyLB(cls, tasks, dochunk, x, y,
                          allcombs, chunksize)
  }
  # each element of out consists of rows showing
  # adj. R2 and the indices of the predictor set
  # that produced it; combine all those vectors
  # into a matrix
  Reduce(rbind, out)
}
```

```
# generate all nonempty subsets of 1..p of size <= k;
# returns an R list, one element per predictor set,
# in the form of a vector of indices
genallcombs <- function(p, k) {
  allcombs <- list()
  for (i in 1:k) {
    tmp <- combn(1:p, i)
    allcombs <- c(allcombs, matrixtolist(tmp, rc=2))
  }
  allcombs
}
```

```
# extracts rows (rc=1) or columns (rc=2) of a matrix,
# producing a list
matrixtolist <- function(rc, m) {
  if (rc == 1) {
    Map(function(rownum) m[rownum, ], 1:nrow(m))
  } else Map(function(colnum) m[, colnum], 1:ncol(m))
}
```

```
# process all the predictor sets in the allcombs
# chunk whose first index is psetsstart
dochunk <- function(psetsstart, x, y, allcombs,
                    chunksize) {
  ncombs <- length(allcombs)
  lasttask <- min(psetsstart + chunksize - 1, ncombs)
  t(sapply(allcombs[psetsstart:lasttask],
           dolpset, x, y))
}
```

```
# find the adjusted R-squared values for the given
# predictor set oneset; return value will be the
# adj. R2 value, followed by the predictor set
# indices, with 0s as filler--for convenience, all
# vectors returned by calls to dolpset() have
# length k+1; e.g. for k = 4, (0.28, 1, 3, 0, 0) would
# mean the predictor set consisting of columns 1 and
# 3 of x, with an R2 value of 0.28
dolpset <- function(oneset, x, y) {
  slm <- summary(lm(y ~ x[, oneset]))
  n0s <- ncol(x) - length(oneset)
  c(slm$adj.r.squared, oneset, rep(0, n0s))
}
```

```
# predictor set seems best
snowtest <- function(cls, n, p, k, chunksize=1,
                     reverse=F, dyn=F) {
  gendata(n, p)
  snowapr(cls, x, y, k, reverse, dyn, chunksize)
}
```

```
gendata <- function(n, p) {
  x <<- matrix(rnorm(n * p), ncol=p)
  y <<- rnorm(rep(0.5, p)) + rnorm(n)
}

