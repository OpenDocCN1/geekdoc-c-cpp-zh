

Macintosh的OS X。但使用这样的平台，你可能会发现multicore的性能优于snow。3

## 3.7.1 性能优势的来源

Unix类操作系统包含一个系统调用，即应用程序员可以作为服务调用的操作系统中的一个函数，名为fork()。这里的fork是指“岔路口的分叉”，而不是“刀叉中的叉子”。这个术语意图唤起的图像是一个进程分裂成两个。

multicore所做的就是调用操作系统的fork()。结果是，如果你在parallel包中调用multicore的某个函数，你的机器上现在会运行两个或更多R实例！假设你有一台四核机器，并在对multicore函数mclapply()的调用中将mc.cores设置为4。你现在会有五个R实例在运行——你原来的实例加上四个副本。（你可以通过运行操作系统的ps命令来检查这一点。）

原则上，这应该在当前计算中充分利用你的机器——四个子R进程在四个核心上运行。（父R进程处于休眠状态，等待四个子进程完成。）

一个绝对关键的点是，最初四个子R进程将是父进程的精确副本。它们将拥有你变量的相同值，状态为fork发生时。同样重要的是，最初四个子进程实际上是共享数据的，即访问内存中的相同物理位置。（注意“initially”一词；由工作进程对变量所做的任何更改都不会反映到管理进程或其他工作进程。）

要了解为什么这如此重要，请再次回想本章前面提到的“所有可能回归”示例，具体是3.6节中讨论的改进版本。这里的想法是通过仅确定一次xpx和xpy，并将它们发送到工作进程，来限制重复计算。

但后者可能是一个问题。将大对象发送到工作进程可能需要相当长的时间。事实上，将两个矩阵发送到工作进程会增加更多开销，因为如前所述的2.10节，snow包序列化通信。

但使用multicore时，不需要这样的操作。因为fork()创建原始R进程的精确共享副本，它们都已经拥有变量xpx和xpy！至少对于Linux，使用写时复制策略，即子进程在数据被写入之前在物理上共享数据。但在此应用中，变量不会改变，因此使用multicore应该是有益的。请注意，变量allcombs也可能获得同样的收益。

snow包也有一个基于fork()的选项，称为makeForkCluster()。因此，潜在地可以在snow中达到同样的性能优势，使用该函数而不是makeCluster()。如果你在多核平台上使用snow，应该考虑这个选项。

## 3.7.2 示例：使用multicore的所有可能回归

multicore的核心是mclapply()，它是lapply()的并行版本。让我们将之前的代码转换为使用这个函数。由于它在很大程度上类似于snow的clusterApply()，对我们之前代码的更改将非常小。事实上，由于没有（显式）集群，我们这里的代码将比snow版本简单一些。

这里是代码：

```
# regresses response variable Y column against
# all possible subsets of the Xi predictor variables ,
# with subset size up through k; returns the
# adjusted R-squared value for each subset
#
# this version computes X'X and X'Y first
#
# scheduling methods:
#
# static (clusterApply())
#
# dynamic (clusterApplyLB())
#
# reverse the order of the tasks
#
# chunk size (in dynamic case)
#
# arguments:
#
# x: matrix of predictors , one per column
# y: vector of the response variable
# k: max size of predictor set
# reverse: TRUE means reverse the order
# of the iterations
#
# dyn: TRUE means dynamic scheduling
# chunk: chunk size
```

```
# return value:
# R matrix, showing adjusted R-squared values ,
# indexed by predictor set
mcpar <- function(x,y,k,ncores,reverse=F,
dyn=F,chunk=1)
{
require(parallel)
# add 1s column to X
x <- cbind(1,x)
# find X'X, X'Y
xpx <- crossprod(x,x)
xpy <- crossprod(x,y)
xpy <- crossprod(x,y)
# generate matrix of predictor subsets
allcombs <- genallcombs(ncol(x)-1,k)
ncombs <- length(allcombs)
# set up task indices
tasks <- if (reverse) seq(1,ncombs,chunk) else
seq(ncombs,1,-chunk)
out <- mclapply(tasks,dochunk2,x,y,xpx,xpy,
allcombs,chunk, mc.cores=ncores, mc.preschedule=F, dyn)
Reduce(rbind,out)
}
```

```
# process all the predictor sets in the chunk
# whose first allcombs index is psetsstart
dochunk2 <- function(psetsstart,x,y,
xpx,xpy,allcombs,chunk) {
ncombs <- length(allcombs)
lasttask <- min(psetsstart+chunk-1,ncombs)
t(sapply(allcombs[psetsstart:lasttask],dolpset2 ,
x,y,xpx,xpy))
}
```

```
# find the adjusted R-squared values for the given
# predictor set, onepset
dolpset2 <- function(onepset,x,y,xpx,xpy) {
ps <- c(1,onepset+1) # account for 1s column
xps <- x[,ps]
xpxps <- xpx[ps,ps]
xpyps <- xpy[ps]
ar2 <- lm.ridge2(xps,y,xpxps,xpyps)
n0s <- ncol(x) - length(ps)
}
```

```
# form the report for this predictor set; need
# trailing 0s so as to form matrices of uniform
# numbers of rows, to use rbind() in mclapply()
c(ar2,onepset ,rep(0,n0s))
}
```

```
# do linear regression with given xpx, xpy,
# return adj. R2
linregadjr2 <- function(xps,y,xpx,xpy) {
  # get beta coefficient estimates
  bhat <- solve(xpx,xpy)
  # find R2 and then adjusted R2
  resid <- y - xps %*% bhat
  r2 <- 1 - sum(resids ^2)/sum((y-mean(y) ^2))
  n <- nrow(xps); p <- ncol(xps) - 1
  1 - (1-r2) * (n-1) / (n-p-1)
}
```

```
# generate all nonempty subsets of 1..p of size <= k;
# returns a list, one element per predictor set
genallcombs <- function(p,k) {
  allcombs <- list()
  for (i in 1:k) {
    tmp <- combn(1:p,i)
    allcombs <- c(allcombs ,matrixtolist(tmp,rc=2))
  }
  allcombs
}
```

```
# extracts rows (rc=1) or columns (rc=2) of a matrix,
# producing a list
matrixtolist <- function(rc,m) {
  if (rc == 1) Map(function(rownum) m[rownum,],1:nrow(m))
  else Map(function(colnum) m[,colnum],1:ncol(m))
}
```

```
# test data
gendata <- function(n,p) {
  x <- matrix(rnorm(n*p),ncol=p)
  y <- x%*%(rep(0.5,p)) + rnorm(n)
}
```

如前所述，与**snow**版本的更改非常小。对集群的引用已消失，我们不再将`do1pset1()`之类的函数导出到工作进程，同样是因为工作进程已经拥有它们！对`clusterApply()`的调用已被`mclapply()`替换。<sup>4</sup>

让我们看看对`mclapply()`的调用：

```
out <- mclapply( tasks , dochunk2,x,y,xpx,xpy , allcombs ,chunk ,
mc.cores=ncores , mc.preschedule=!dyn)
```

调用格式（至少在此处使用时）与`clusterApply()`几乎相同，主要区别在于我们指定核心数量而不是指定集群。

与**snow**一样，**multicore**提供静态和动态调度，分别通过将**mc.preschedule**参数设置为TRUE或FALSE。（默认值为TRUE。）因此这里我们只需将**mc.preschedule**设置为**dyn**的相反值。

在该静态情况下，**multicore**以循环方式将循环迭代分配给核心，类似于`clusterApply()`。

对于动态调度，`mclapply()`最初创建与指定核心数量相等的若干个R子进程；每个子进程将处理一个迭代。然后，每当子进程将其结果返回给原始R进程时，后者会创建一个新子进程来处理另一个迭代。

### 计时：

那么，它效果好吗？让我们在比之前稍大的问题上试一下——再次使用八个核心，相同的n和p，但k = 5而不是k = 3。

以下是我们之前开发的改进版**snow**运行中找到的更好时间：

```
> system.time(snowaprl(c8,x,y,5,dyn=T,chunk=3000))
 user  system elapsed
 7.561   0.368   3.398
> system.time(snowaprl(c8,x,y,5,dyn=T,chunk=4500))
 user  system elapsed
 5.420   0.228   7.175
> system.time(snowaprl(c8,x,y,5,dyn=T,chunk=6000))
 user  system elapsed
 3.696   0.124   6.677
```

4. 尽管**mclapply()**仍然有**xpx**等作为参数，但将被复制的只是指向共享内存中这些变量的指针；不会复制实际数据。相比之下，如果我们在由`makeCluster()`形成的集群上运行我们之前的**snow**代码，数据将通过套接字作为副本。

