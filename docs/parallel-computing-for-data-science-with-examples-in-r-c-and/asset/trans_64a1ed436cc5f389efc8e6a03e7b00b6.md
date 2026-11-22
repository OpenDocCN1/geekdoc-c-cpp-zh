

```
> system.time(snowapr1(c8,x,y,5,dyn=T,chunk=800))
   user  system elapsed
   2.984   0.124   6.544
> system.time(snowapr1(c8,x,y,5,dyn=T,chunk=1000))
   user  system elapsed
   2.505   0.092   6.441
> system.time(snowapr1(c8,x,y,5,dyn=T,chunk=1200))
   user  system elapsed
   2.248   0.072   7.218
```

Compare to these results for the multicore version:

```
> system.time(mcapr(x,y,5,dyn=T,chunk=50,ncores=8))
   user  system elapsed
   35.186  14.777   7.285
> system.time(mcapr(x,y,5,dyn=T,chunk=75,ncores=8))
   user  system elapsed
   36.546  15.349   7.236
> system.time(mcapr(x,y,5,dyn=T,chunk=100,ncores=8))
   user  system elapsed
   37.218   9.940   6.606
> system.time(mcapr(x,y,5,dyn=T,chunk=125,ncores=8))
   user  system elapsed
   38.871   9.572   6.675
> system.time(mcapr(x,y,5,dyn=T,chunk=150,ncores=8))
   user  system elapsed
   34.458   8.101   5.843
> system.time(mcapr(x,y,5,dyn=T,chunk=175,ncores=8))
   user  system elapsed
   34.754   5.936   5.716
> system.time(mcapr(x,y,5,dyn=T,chunk=200,ncores=8))
   user  system elapsed
   39.834   7.389   6.440
```

这里有两点值得注意。首先，当然，我们看到多核版本表现更好，大约好10%。但也要注意，snow版本需要更大的分块大小才能表现良好。这应该说得通，回想一下，分块的整个意义在于分摊开销。由于snow版本的开销更大，它需要更大的分块大小才能获得良好性能。

## 3.8 分块大小的问题

我们在这里看到，程序性能对分块大小可能非常敏感。如果分块大小太小，我们将有更多的分块需要处理，从而产生更多开销。但如果分块太大，我们可能会在运行结束时遇到负载平衡问题。

那么，如何选择这个值呢？

数据科学充满了此类令人困扰的问题。确实，前面使用的示例（我们计算了所有可能的回归）正是由这样一个问题所激发：我们如何选择预测变量集？尽管开发了大量方法，但这个问题从未得到完全解决。分块大小的情况实际上更糟，因为甚至没有标准（即使是次优的）方法来处理这个问题。

在许多应用程序中，必须处理一系列问题，而不仅仅是一个。在这种情况下，可以通过对前一两个问题进行实验来确定一个良好的分块大小，然后从那时起使用该分块大小。

还要注意，我们还没有尝试使用随时间变化的分块大小的方法，本章早期简要提到过。回想一下，其思想是：在早期迭代中使用大分块以减少开销，但在接近结束时使用小分块，以实现更好的负载平衡。

你可能会想，这是否在snow或multicore中甚至可能。事实上，是可能的。回想一下，我们可以使用这两个包实现分块，尽管两者都没有将分块作为选项提供；我们只需正确编写代码即可。

考虑这个简单示例：我们有20次迭代和两个进程。例如，我们可以定义分块，分别包含迭代1-7、迭代8-14、迭代15-17和迭代18-20。换句话说，我们将拥有大小为7、7、3和3的分块。

然后我们将相应地对代码进行调整。

因此，我们确实可以拥有随时间变化的分块大小，尽管代价是更复杂的编码。而且，不能保证随时间变化的分块大小会给我们带来多少改进，如果有的话。

这个问题将在第5.3节中再次出现。

## 3.9 示例：并行距离计算

假设我们有两个数据集，分别包含m和n个观测值。有许多应用程序需要计算一个集合中的观测值与另一个集合中的观测值之间的mn对距离。（这里假设两个数据集是相互独立的，但如果集合相同，代码可以相应调整。）

例如，许多聚类算法都使用距离。这些算法往往比较复杂，因此为了更直观地理解为什么距离在许多统计应用中很重要，请考虑非参数回归。

假设我们要从另外两个变量中预测一个变量。为了简化说明，让我们使用具体变量的示例。假设我们要根据身高和年龄预测人体重量。本质上，这涉及将平均体重表示为身高和年龄的函数，然后从所有三个变量均已知的样本数据中估计这种关系，这通常被称为训练集。我们还有另一个数据集，包含只知道身高和年龄的人，称为预测集；这用于比较我们在训练集上运行的几个模型的性能，而不会出现可能的过拟合问题。

在非参数回归中，响应变量和预测变量之间的关系不被假设为线性或其他参数形式。要猜测预测集中某人的体重（已知身高70英寸，年龄32岁），我们可以查看训练集中身高在该身高附近（例如2英寸以内）、年龄在该年龄附近（例如3年以内）的人。然后我们将取这些人的平均体重，并将其作为我们对预测集中身高70英寸、年龄32岁的人的预测体重。作为一种改进，我们可以给训练集中身高非常接近70英寸、年龄非常接近32岁的人在这个平均值中更大的权重。

无论如何，我们需要知道训练集中观测值到预测集中点的距离。假设我们的样本中有n个人，希望预测p个新人。这意味着我们需要计算np个距离，正是上述描述的场景。这可能涉及大量计算，所以让我们看看如何将所有内容并行化，如下一节所示。

### 3.9.1 代码

像往常一样，我们希望编写利用现有R串行函数的并行代码，在此例中为pdist()。

```
# finds distances between all possible pairs of rows
# in the matrix x and rows in the matrix y, as with
# pdist() but in parallel

# arguments:
#
# cls: cluster
# x: data matrix
# y: data matrix
# dyn: TRUE means dynamic scheduling
# chunk: chunk size
# return value:
#   full distance matrix, as pdist object

library(parallel)
library(pdist)

snowpdist <- function(cls, x, y, dyn=F, chunk=1) {
  nx <- nrow(x)
  ichunks <- npart(nx, chunk)
  dists <-
    if (!dyn) { clusterApply(cls, ichunks,
                           dochunk, x, y)
    } else clusterApplyLB(cls, ichunks, dochunk, x, y)
  tmp <- Reduce(c, dists)
  new("pdist", dist = tmp, n = nrow(x), p = nrow(y))
}
```

```
# process all rows in ichunk
dochunk <- function(ichunk, x, y) {
  pdist(x[ichunk, ], y)@dist
}
```

```
# partition 1:m into chunks of approx. size chunk
npart <- function(m, chunk) {
  splitIndices(m, ceiling(m/chunk))
}
```

让我们看看这段代码是如何工作的。

首先，它基于**pdist**包，该包可从R的CRAN贡献代码仓库获得。函数**pdist()**反过来调用用C编写的**Rpdist()**。再次，我们遵循第1.1节中的建议。在构建我们的并行代码时，我们利用了R中强大且实现高效的操作。

基本方法很简单：我们将矩阵**x**分成分块，然后使用**pdist()**来查找每个分块中的行到**y**的距离。但是，在合并结果时我们有一些细节需要处理。

**pdist**包定义了一个同名的S4类，其核心是距离矩阵。以下是这样的矩阵示例：

```
> x
    [,1] [,2]
[1,]    2    5
[2,]    4    3
> y
    [,1] [,2]
[1,]    1    4
[2,]    3    1
```

这两个数据集的距离矩阵是

\(\begin{pmatrix} 1.414214 & 4.123106 \\ 3.162278 & 2.236068 \end{pmatrix}\) (3.3)

**x**第1行到**y**第1行的距离是\(\sqrt{(1-2)^2+(4-5)^2} = 1.414214\)，而**x**第1行到**y**第2行的距离是\(\sqrt{(3-2)^2+(1-5)^2} = 4.123106\)。这些数字构成距离矩阵的第1行，第2行的形成方式类似。

函数**pdist()**计算距离矩阵，并将其作为**pdist**类对象中的**dist**槽返回：

```
> pdist(x,y)
An object of class "pdist"
Slot "dist":
[1] 1.414214 4.123106 3.162278 2.236068
attr(,"class")
[1] TRUE

Slot "n":
[1] 2

Slot "p":
[1] 2

Slot ".S3Class":
[1] "pdist"
```

请注意，距离矩阵作为一维向量给出，将所有行串联在一起。如果需要，可以将其转换为矩阵：

