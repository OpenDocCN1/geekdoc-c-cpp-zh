

在 Hadoop 运行之间的内存中。例如，对于迭代甚至多遍算法，这是一个严重问题。

目前正在开发的 Spark 包旨在弥补 Hadoop 的许多不足。早期报告表明速度有显著提升，同时保留了读取 HDFS 文件的能力，并继续具备容错特性。

## 9.3 MapReduce 系统的 R 接口

鉴于 Hadoop 的广泛使用，已开发出多个 R 接口。最流行的可能是由 Revolution Analytics 开发的 rmr，以及由 Saptarshi Guha 作为其博士论文的一部分编写的 RHIPE。可用的 R 接口包还有 sparkr。

## 9.4 一种替代方案：“Snowdoop”

那么，Hadoop 到底能给我们带来什么？两个主要特性是 (a) 分布式数据访问和 (b) 高效的分布式文件排序。Hadoop 对许多应用程序效果良好，但人们逐渐认识到 Hadoop 可能非常缓慢，并且可用的数据操作非常有限。

这些不足在很大程度上得到了新来者 Spark 的解决。Spark 显然比 Hadoop 快得多，有时甚至快得惊人，这归功于其强大的缓存能力和更丰富的可用操作。最近还发布了 distributedR，同样旨在在海量数据集上使用 R，此外还有更成熟的 pbdR。

但即使是 Spark 也面临一个非常实际的问题，这是上述其他系统共有的问题。所有这些系统都很复杂。需要进行大量配置，而对 Java 或 MPI 等基础设施软件的依赖，以及在某些情况下对 rJava 等接口软件的依赖，使情况更加恶化。其中一些需要许多 R 用户可能缺乏的系统知识。一旦他们设置好这些系统，可能需要设计与 R 有着截然不同世界观的算法，尽管他们是在用 R 编码。

那么，我们真的需要所有这些复杂的机制吗？Hadoop 和 Spark 提供高效的分布式排序操作，但如果某人的应用程序不依赖于排序，这里就存在成本效益问题。

这里有一种替代方案，我称之为“Snowdoop”：只需将文件自行分块为分布式的小文件，然后在上述文件上使用 Snow 或其他通用 R 工具。

## 9.4.1 示例：Snowdoop 单词计数

让我们以单词计数作为示例，这是 MapReduce 的“Hello World”。如前所述，单词计数确定文本文件中包含哪些单词，并为每个不同的单词计算频率计数：

```
# each node executes this function
wordcount <- function(basename, ndigs) {
  fname <- filechunkname(basename, ndigs)
  words <- scan(fname, what="")
  tally(words, words, length, simplify=FALSE)
}
```

### 管理器

```
fullwordcount <- function(cls, basename, ndigs) {
  setclsinfo(cls) # give workers ID numbers, etc.
  counts <-
    clusterCall(cls, wordcount, basename, ndigs)
  addlistssum <- function(lst1, lst2)
    addlists(lst1, lst2, sum)
  Reduce(addlistssum, counts)
}
```

上述代码使用了以下例程，这些例程是通用的，并在许多“Snowdoop”应用程序中使用。这些以及其他 Snowdoop 实用程序包含在我的 partools 包中（第 3.5 节）。以下是调用形式：

```
# give each cluster node an ID, in a global
# partoolsenv$myid; number of workers in
# partoolsenv$ncls; at each worker,
# load partools and set the R search path to
# that of the manager
setclsinfo(cls)
```

```
# "add" R lists lst1, lst2, applying the operation
# 'add' to elements in common, copying non-null others
addlists(lst1, lst2, add)
```

```
# form the file name basename.i, where i is the ID
# of this node unless nodenum is specified
filechunkname (basename, ndigs , nodenum=NULL)
```

全是纯 R！无 Java，无配置。确实，值得与 sparkr 发行版中的单词计数示例进行比较。在那里我们看到对 sparkr 函数的调用，例如 flatMap()、reduceByKey() 和 collect()。但 reduceByKey() 函数基本上与 R 经典的 tapply() 相同。collect() 函或多或少就是我们的 Snowdoop 库函数 addlists()。因此，同样，无需求助于 Spark、Hadoop、Java 等等；我们只需使用普通 R。

我们在实现 Hadoop 和 Spark 的并行读取优势的同时，避免了 Hadoop/Spark 的配置麻烦，并坚持使用熟悉的 R 编程范式。在许多情况下，这对我们来说应该是一种非常有益的权衡。

当然，这种方法缺乏 Hadoop 和 Spark 的容错特性，而这可能非常有利。而且截至撰写本文时，尚不清楚这种方法的扩展性如何，例如 parallel 包在非常大量的节点上工作得如何。但 Snowdoop 是许多应用程序的一个有吸引力的方法。

## 9.4.2 示例：Snowdoop k-Means 聚类

让我们再看一下第 4.9 节中的 k-means 聚类示例。

```
# k-means clustering , using Snowdoop

# arguments:
#
# xname: name of chunked data (typical read in
# # earlier from chunked file
# nitrs: number of iterations to perform
# nclus: number of clusters to form
# ctrs: the matrix of initial centroids

# assumes:
#
# setclsinfo already called
# a cluster will never become empty
```

2 注意，如果文件块都在同一磁盘上，Hadoop、Spark 和 Snowdoop 都无法实现完全的并行读取。

```r
kmeans <- function(cls,xname,nitrs,ctrs) {
addlistssum <-
function(lst1,lst2) addlists(lst1,lst2,sum)
for (i in 1:nitrs) {
# for each data point, find the nearest centroid,
# and tabulate: at each worker and for each
# centroid, we compute a vector whose first
# component is the count of the number of
# data points whose nearest centroid is that
# centroid, and whose remaining portion
# is the sum of all such data points
tmp <- clusterCall(cls,findnrst,xname,ctrs)
# sum over all workers
tmp <- Reduce(addlistssum,tmp)
# compute new centroids
for (i in 1:nrow(ctrs)) {
tmp1 <- tmp[[as.character(i)]]
ctrs[i,] <- (1/tmp1[1]) * tmp1[-1]
}
}
ctrs
}
```

```r
findnrst <- function(xname,ctrs) {
require(pdist)
x <- get(xname)
dsts <- matrix(pdist(x,ctrs)@dist,ncol=nrow(x))
# dsts[,i] now has the distances from row i of x
# to the centroids
nrst <- apply(dsts,2,which.min)
# nrst[i] tells us the index of the centroid
# closest to row i of x
mysum <- function(idxs,mxy)
c(length(idxs),colSums(x[idxs,,drop=F]))
tmp <- tapply(1:nrow(x),nrst,mysum,x)
}
```

```r
test <- function(cls) {
m <- matrix(c(4,1,4,6,3,2,6,6),ncol=2)
formrowchunks(cls,m,"m")
initc <- rbind(c(2,2),c(3,5))
kmeans(cls,"m",1,initc)
}
```

## 9.4. 一种替代方案：“SNOWDOOP”

同样，我们像 Hadoop 一样使用分块文件，但编写普通 R 代码，例如 **apply()** 和 **Reduce()**。但是最重要的是，每个工作节点上的数据在迭代之间持续存在。在 Hadoop 中，它将在每次迭代时从磁盘重新读取，而在 Spark 中，我们需要请求缓存，但在这里它是免费的，不需要特别努力。

## 第 10 章

## 并行排序与合并

最常见的计算类型之一是排序，也是本章的主要主题。相关主题是 *合并*，即将两个已排序的向量合并为一个大的已排序向量。

排序不是一种尴尬的并行操作（第 2.11 节）。因此，发明了多种不同类型的并行排序。我们将在此介绍一些入门材料。

### 10.1 难以捉摸的最优性目标

关于排序方法的文献非常丰富，包括用于并行计算的方法。但“最佳”方法在一定程度上取决于数据的性质，进而取决于应用程序的性质，甚至更多地取决于计算平台的性质。例如，在多核机器上效果良好的方法，在 GPU 上可能效果很差。

关于此主题已有整本书撰写。不过，我们在此简要讨论一些通用方法，然后指出一些可供借鉴的优秀库。特别是，Thrust 和 **Rth** 库（第 7 章）将发挥重要作用。

