

## 1.4.1 串行代码

让我们先用串行代码实现这个过程：

```
mutoutser <- function(links) {
  nr <- nrow(links)
  nc <- ncol(links)
  tot = 0
  for (i in 1:(nr-1)) {
    for (j in (i+1):nr) {
      for (k in 1:nc)
        tot <- tot + links[i,k] * links[j,k]
    }
  }
  tot / (nr * (nr-1) / 2)
}
```

这里 links 是一个表示各站点外链的矩阵，links[i,j] 为 1 或 0，取决于是否存在从站点 i 到站点 j 的外链。该代码是对上文清单 1.4.1 中伪代码的直接实现。

这段代码的性能如何？考虑以下模拟：

```
sim <- function(nr,nc) {
  lnk <- matrix(sample(0:1,(nr*nc),replace=TRUE),
  nrow=nr)
  system.time(mutoutser(lnk))
}
```

我们生成随机的 1 和 0，并调用该函数。以下是示例运行：

```
> sim(500,500)
 user system elapsed
106.111 0.030 106.659
```

耗时 106.659 秒——糟糕！我们处理的是 500 个网站，与外部数以百万计的网站相比，这只是一个微小的数量，但却花了将近 2 分钟才找出这小群网站的平均互相外链值。

不过，众所周知，R 中显式的 for 循环很慢，而这里有两个循环。避免循环的首选方案是向量化，即用向量计算替换循环。这样可以获得底层向量操作的 C 代码速度，而不是在每次迭代中为循环的每一行重复翻译 R 代码。

在上面的 mutoutser() 代码中，内层循环可以重写为矩阵乘积，如下文所示，这将消除我们的两个循环。

要了解矩阵表达式，假设我们有这个矩阵：

| 0 | 1 | 0 | 0 | 1 |
|---|---|---|---|---|
| 1 | 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 0 | 1 |

考虑上述伪代码（清单 1.4.1）中 i 为 2、j 为 4 的情况。最内层循环，即涉及 k 的循环，计算

```
1 . 1 + 0 . 1 + 0 . 1 + 1 . 0 + 1 . 0 + 1 . 0 = 1
```

但这仅仅是矩阵中第 i 行和第 j 行的内积！换句话说，它是

```
links[i,] %% links[j,]
```

还有更多。再次考虑 i 为 2 的情况。与上述推理相同表明，所有 j 和 k 的完整计算，即两个最内层循环，可以写成

```
\begin{pmatrix}
0 & 1 & 0 & 1 & 0 \\
1 & 1 & 1 & 0 & 0 \\
1 & 1 & 1 & 0 & 1
\end{pmatrix}
\begin{pmatrix}
1 \\
0 \\
0 \\
1 \\
1
\end{pmatrix}
=
\begin{pmatrix}
1 \\
1 \\
2
\end{pmatrix}
```

左侧矩阵是原始矩阵第 2 行以下的部分，右侧向量是第 2 行本身。

这些数字 1、1 和 2，就是当 i 等于 2 且 j 分别等于 3、4 和 5 时运行代码所得到的结果。（请自行验证，以更好地理解其工作原理。）

因此，我们可以按以下方式消除两个循环：

```
mutoutser1 <- function(links) {
nr <- nrow(links)
nc <- ncol(links)
tot <- 0
for (i in 1:(nr-1)) {
tmp <- links[(i+1):nr,] %% links[i, ]
tot <- tot + sum(tmp)
}
tot / nr
}
```

这实际上带来了巨大的改进：

```
sim1 <- function(nr, nc) {
lnk <- matrix(sample(0:1, (nr*nc), replace=TRUE),
nrow=nr)
print(system.time(mutoutser1(lnk)))
}
```

```
> sim1(500,500)
user system elapsed
1.443 0.044 1.496
```

太棒了！不过，这仍然仅适用于非常小的 500 个站点的情况。让我们对 2000 个站点运行一下：

```
> sim1(2000,2000)
user system elapsed
92.378 1.002 94.071
```

超过 1.5 分钟！而 2000 仍然不算很大。

我们可以进一步微调代码，但并行化似乎是一个更好的选择。让我们走这条路。

## 1.4.2 并行工具选择

并行 R 最流行的工具是 snow、multicore、foreach 和 Rmpi。由于前两者现在已作为名为 parallel 的包包含在 R 核心中，因此在本章的入门材料中使用其中之一最为简单，而无需让用户此时安装另一个包。由于 **multicore** 仅在 Unix 系列（例如 Linux 和 Mac）平台上运行，不支持 Windows，因此我们的选择范围进一步缩小。因此，在本书的早期阶段，我们将专注于 **snow**。

## 1.4.3 本书中“snow”的含义

如前所述，R 的一个旧贡献包 **snow** 后来被并入 R 基础，包含在后者的 **parallel** 包中（略有修改）。我们将频繁使用该包的这部分内容，因此需要一个简短的名称。“源自 **snow** 的 **parallel** 部分”绝不简短。因此，我们将其简称为 **snow**。

## 1.4.4 snow 简介

以下是 **snow** 的运行概述：上述四个流行包（包括 **snow**）通常采用 _分散/收集_ 范式：我们有多个 R 实例同时运行，可以在集群的多台机器上，也可以在多核机器上。我们将其中一个实例称为 _管理器_，其余称为 _工作器_。并行计算按以下方式进行：

- scatter: 管理器将所需计算分解为块，并将块发送（“分散”）给工作器。
- chunk computation: 工作器随后对每个块进行计算，并将结果发回给管理器。
- gather: 管理器接收（“收集”）这些结果，并将它们组合起来以解决原始问题。

在我们这里的互相外链示例中，每个块将由清单 1.4.1 中外层 `for` 循环的一些 `i` 值组成。换句话说，每个工作器将确定其分配的 `i` 值的互相外链总数，然后将该计数返回给管理器。后者将收集这些计数，将它们相加得到总数，然后通过除以节点对数 n(n-1)/2 来得到平均值。

## 1.4.5 互相外链问题，解决方案 1

以下是我们对互相外链问题的初步尝试：

### 1.4.5.1 代码

```r
library(parallel)

doichunk <- function(ichunk) {
  tot <- 0
  nr <- nrow(links) # links global at worker
  for (i in ichunk) {
    tmp <- links[(i+1):nr, ] %% links[i, ]
    tot <- tot + sum(tmp)
  }
  tot
}
```

```r
mutoutpar <- function(cls, links) {
  nr <- nrow(links) # links global at manager
  clusterExport(cls, "links")
  # each "chunk" has only 1 value of i, for now
  ichunks <- 1:(nr-1)
  tots <- clusterApply(cls, ichunks, doichunk)
  Reduce(sum, tots) / nr
}
```

```r
snowsim <- function(nr, nc, cls) {
  links <-
    matrix(sample(0:1, (nr*nc), replace=TRUE),
         nrow=nr)
  system.time(mutoutpar(cls, links))
}
```

```r
# set up cluster of nworkers workers on
# multicore machine
initmc <- function(nworkers) {
  makeCluster(nworkers)
}
```

```r
# set up a cluster on machines specified,
# one worker per machine
initcls <- function(workers) {
  makeCluster(spec=workers)
}
```

### 1.4.5.2 计时

在解释这段代码的工作原理之前，让我们看看它是否能带来速度提升。我在之前使用的同一台机器上运行，但这次使用两个工作器，即两个核心。以下是结果：

```
> cl2 <- initmc(2)
> snowsim(2000,2000,cl2)
user system elapsed
0.237 0.047 80.348
```

我们确实获得了加速，运行时间减少了近 14 秒。不错，但请注意，加速比仅为 94.071/80.348 = 1.17，而不是使用两个工作器可能期望的 2.00。这说明通信和其他开销确实可能是一个主要因素。

请注意这里 user 时间和 elapsed 时间之间的显著差异。请记住，这些是管理器的时间。主要计算由工作器完成，它们的时间除了在 elapsed 时间中外，这里不显示。

你可能会想两个核心是否足够，因为我们总共有三个进程——两个工作器和管理器。但是，由于在两个工作器计算时管理器处于空闲状态，即使我们有一个单独的核心（从某种意义上说，我们确实有，即超线程，将很快解释），让管理器在单独的核心上运行也没有好处。

此次运行在双核机器上执行，因此我们使用了两个工作器。然而，由于这台机器具有超线程处理器，我们可能能做得更好。这意味着每个核心在某种程度上能够同时运行两个程序。因此，我尝试使用四个工作器运行：

```
> cl2 <- initmc(4)
> snowsim(2000,2000,cl2)
user system elapsed
0.484 0.051 70.077
```

因此，超线程确实带来了进一步的改进，将我们的加速比提高到 1.34。不过，请注意，现在与我们可能希望使用四个工作器获得的 4.00 加速比之间存在更大的差距。如前所述，这些问题将在本书中频繁出现；开销来源将被讨论，并提出补救措施。

我们上面的加速不那么令人印象深刻的另一个原因是：我们的代码本质上是不公平的——它让某些工作器承担比其他工作器更多的工作。

