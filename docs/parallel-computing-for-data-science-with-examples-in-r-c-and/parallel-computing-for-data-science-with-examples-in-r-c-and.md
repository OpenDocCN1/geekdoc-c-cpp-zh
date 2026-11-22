# 数据科学的并行计算：R, C++ and CUDA 示例










# 前言

感谢您对本书的关注。写作本书的过程令我非常愉快，并希望它对您大有裨益。为铺垫背景，我想先介绍几点一般性信息。

## 目标：

本书希望名副其实——面向数据科学的并行计算。与我所知的几乎所有其他并行计算书籍不同，您在这里不会找到任何涉及求解偏微分方程及其他物理应用的示例。本书确实专注于数据科学应用——无论您将该术语定义为统计学、数据挖掘、机器学习、模式识别、分析或其他任何内容。1

这不仅仅意味着本书的示例涉及从数据科学领域选取的应用。它还意味着数据结构、算法等都体现了这种取向。这将涵盖从经典的“n 个观测值，p 个变量”矩阵格式，到时间序列、网络图模型，再到数据科学中常见的各种其他结构。

虽然本书充满了示例，但其目的是强调一般性原则。因此，在第 1 章介绍一个入门代码示例之后（没有实际示例来关联，一般性原则就毫无意义），我在第 2 章中着重讲述的不是如何编写并行代码，而是解释哪些一般性因素会削弱并行程序的速度。这是一个至关重要的章节，后续章节会不断提及。确实，可以将整本书视为在解决第 2 章开头描述的那个可怜家伙的困境：

1 具有讽刺意味的是，我本人并不太喜欢“数据科学”这个术语，但它确实涵盖了这些不同的观点，并强调本书关注的是数据，而非物理学。

以下是一个司空见惯的场景：一位分析师购买了一台全新的多核机器，能够完成惊人的任务。他兴致勃勃地在新机器上编写他最喜欢的大型问题——却发现并行版本的运行速度比串行版本还要慢。多么令人失望！让我们看看哪些因素可能导致这种情况……

书名中使用 *计算* 一词，反映了本书的主要焦点确实是 *计算*。这与并行数据处理形成对比，例如由 Hadoop 等分布式文件存储所体现的处理方式，尽管本书有一章专门讨论此类场景。

本书涵盖的主要计算平台类型包括多核、集群和 GPU。此外，还大量介绍了 Thrust，这是一个非常棒的工具，极大地简化了多核机器和 GPU 的编程——并且，从同一份代码可在两个平台上使用的意义上说，它同时适用于两者！我相信读者会发现这些材料特别有价值。

本书并非用户手册。虽然全书使用了特定工具，例如 R 的 **并行** 和 **Rmpi** 包、OpenMP、CUDA 等，但这只是为了具体性。本书将为读者提供这些工具的扎实入门介绍，但并非所有不同函数参数、环境选项等的汇编。其意图是，读者读完本书后，将能够很好地深入了解这些工具，并最重要的是，能够用 Python、Julia 或其他各种语言编写高效的并行代码。

## 必要背景：

如果您自认为对 R 的使用相当熟练，那么大部分内容应该都很容易理解。少数章节使用了 C/C++，如果您希望详细阅读这些章节，则需要具备这些语言的背景知识。不过，即使不了解 C/C++，您也应该会觉得这些材料相当易读，并且非常有价值。本书附录中包含了面向 C 程序员的 R 总结，以及面向 R 人员的 C 语言介绍。

您应该熟悉矩阵的基本数学运算，主要是乘法和加法。偶尔会使用一些更高级的运算，例如求逆（及其相关方法，如 QR 方法）和对角化，这些内容在附录 A 中介绍。

## 机器：

除非另有说明，本书中所有计时示例均在一台具有 2 倍超线程的 16 核 Ubuntu 机器上运行。我通常使用 2 到 24 个核心，这个范围应该与大多数读者可用的平台相似。我预计典型读户将能够使用拥有 4 到 16 个核心的多核系统，或者拥有几十个节点的集群。但即使您只有一台双核机器，也应该会发现这里的材料很有价值。

对于那些幸运地能够使用由数千个核心组成的系统的极少数读者来说，这些材料仍然适用，但需遵循本书的观点：对于此类系统，著名问题“它能扩展吗？”的答案通常是否定的。

## CRAN 包和代码：

本书使用了我在 CRAN（R 贡献软件仓库，http://cran.r-project.org）上的几个包：Rdsm、partools 和 matpow。

本书示例的代码可在本书作者的网页上找到，http://heather.cs.ucdavis.edu/pardatasci.html。

## 关于字体的说明：

函数和变量名使用粗体，R 包也是如此（但其他包除外）。代码清单使用 LaTeX 的 lstlisting 宏包，通常针对所使用的语言（例如 R 或 C）进行定制。数学斜体字体用于数学量。

## 致谢：

我要感谢所有直接或间接为本项目提供有用信息的每一位人士。按字母顺序的名单包括 Jill Allaire、Stuart Armbler、Matt Butner、Federico De Giuli、Matt Dowle、Dirk Eddelbuettel、David Giles、Stuart Hansen、Richard Heiberger、Bill Hsu、Michael Kane、Sameer Khan、Bryan Lewis、Mikel McDaniel、Richard Minner、George Ostrouchov、Drew Schmidt、Lars Seemann、Marc Sossnick 和 Johan Wikström。我还非常感谢 Hsu 教授为我提供一台配备先进 GPU 的机器，以及感谢 Hao Chen 教授允许我使用他的多核系统。

我最初开发 Rdsm 包（本书部分内容使用了该包）的时间，正值 Michael Kane 和 Jay Emerson 开发 bigmemory 包之时。一旦我们发现彼此的工作，就进行了我认为非常有价值的电子邮件交流。事实上，在我的后续版本中，我决定以 bigmemory 为基础，原因之一是它能够使用后备存储。在这方面，我从与 Michael 以及 Bryan Lewis 的交谈中获益良多。




内部审稿人 David Giles、Mike Hannon 和 Michael Kane 值得由衷感谢。我特别感谢我的老朋友 Mike Hannon，他提供了极其详细的反馈。同时也要感谢 Chapman and Hall 统计学执行编辑 John Kimmel，他自始至终都给予了大力支持。

我的妻子 Gamis 和女儿 Laura 都具有令人感染的幽默感和对生活的热情，这大大改善了我所做的一切。

## 作者简介

Matloff 博士出生于洛杉矶，在东洛杉矶和圣盖博谷长大。他拥有 UCLA 纯数学博士学位，专攻概率论和统计学。他在计算机科学和统计学领域发表了大量论文，当前研究兴趣包括并行处理、统计计算和回归方法学。他是 *Journal of Statistical Software* 的编委会成员。

Matloff 教授曾受任命为 IFIP 工作组 11.3 成员，这是一个在 UNESCO 框架下成立的、关注数据库软件安全的国际委员会。他是 UC Davis 统计系的创始成员，也参与了 UCD 计算机科学系的筹建。他获得了 UC Davis 校园级杰出教学奖和杰出公共服务奖。

# 第 1 章

# R 中并行处理简介

与其从并行编程的抽象概述开始，不如直接在 R 中通过一个具体示例入手。抽象概述可以稍后再看。但我们首先应将 R 放在适当的语境中。

## 1.1 反复主题：相当不错的并行性原则

本书的大多数示例涉及 R 编程语言，这是一种解释型语言。R 的核心操作通常具有非常高效的内部实现，因此如果使用得当，该语言通常可以提供良好的性能。

### 1.1.1 足够快

在确实需要最大化执行速度的场景中，你可能希望转而使用 C/C++ 等编译型语言编写代码，本书偶尔也会这样做。然而，通过编译型语言获得的额外速度通常不值得付出的努力。换句话说，我们可以类比 Pretty Good Privacy 安全系统：

### 相当不错的并行性原则：

在许多情况下，“相当快”就足够了。从 R 转到 C/C++ 可能获得的额外速度，并不足以证明在该层面编写、调试和维护代码所需的可能更长的时间是合理的。

这当然也是各种并行 R 包受欢迎的原因。它们满足了人们既想编写并行操作，又想留在 R 中的愿望。例如，Rmpi 包提供了到消息传递接口（MPI）的 R 连接，MPI 是一种非常广泛使用的并行处理系统，其中的应用程序通常用 C/C++ 或 FORTRAN 编写。1 Rmpi 让分析人员有机会在留在 R 中的同时利用 MPI。但作为 Rmpi 的替代方案（该方案也使用 MPI），R 用户可以用 C/C++ 编写应用程序代码，调用 MPI 函数，然后将 R 与生成的 C/C++ 函数进行接口连接。但这样做，他们将放弃 R 中可用的编码便利性和丰富的软件包。因此，大多数人选择仅通过 Rmpi 接口使用 MPI，而不直接在 C/C++ 中使用。

本书的目的是对数据科学中的并行处理进行一般性阐述。R 提供了一组丰富的强大高级数据和统计操作，这意味着 R 中的示例通常比其他语言中的示例更短、更简单。这使读者能够真正专注于并行计算方法本身，而不是被迫陷入例如复杂嵌套循环的细节中。这不仅从学习角度很有用，而且还能使这里介绍的代码和技术更容易适应其他语言，例如 Python 或 Julia。

### 1.1.2 “R+X”

确实，R 中当前的一个主要趋势是所谓的“R+X”，其中 X 是其他某种语言或库。R+C（即主要代码用 R 编写，但需要额外速度的部分用 C 或 C++ 编写）自 R 诞生之初就很常见。如今，X 可能是 Python、Julia、Hadoop、H2O 或许多其他东西。

1 为简洁起见，我通常不会提及 FORTRAN，因为它在数据科学中不那么常用。

## 1.2 关于机器的说明

本书将使用三种类型的机器进行说明：多核系统、集群和图形处理单元（GPU）。如前言所述，本书并非面向那些有幸能使用超级计算机的少数人（尽管这里介绍的方法也适用于此类机器）。相反，假设大多数读者可以使用更规模适中的系统，例如拥有 4-16 个核心的多核系统，或节点数量达几十个的集群，或一款可能不是最新型号的单个 GPU。

本书中大多数多核示例是在一个 32 核系统上运行的，我在那个系统上很少使用所有核心（因为我是访客用户）。计时实验通常从少量核心开始，例如 2 或 4 个。

至于集群，我对“消息传递”软件的介绍通常是在多核系统上运行的，尽管偶尔会在真实的集群上运行以展示开销的影响。

此处的 GPU 示例通常是在中端硬件上运行的。

同样，这里使用的方法也适用于更强大的系统，例如拥有多个 GPU 的庞大超级计算机等。此类系统通常需要调整，但这超出了本书的范围。

## 1.3 反复主题：降低风险

我于 2014 年撰写此文时，正值并行处理的激动人心时代。家用硬件的速度和并行度已达到十年前普通 PC 用户难以想象的水平。软件方面也有巨大改进；R 现在有多种并行方法，如本书所述；Python 几年前终于摆脱了 GIL 的枷锁；² C++11 内置了并行支持；等等。

然而，由于所有这些变动，展望未来几年，我们确实处于一种相当不稳定的状态。GPU 会越来越主流吗？多核芯片是否会常规地包含如此多的核心，以至于 GPU 仍然是一种不错的硬件类型？像 Intel Xeon Phi 这样的加速器芯片会超越 GPU 吗？编程语言会跟上硬件进步的步伐吗？

² 这是全局解释器锁，它阻止了 Python 中的真正并行操作。GIL 仍然存在，但 Python 现在有绕过它的方法。

出于这个原因，跨越多种硬件类型且可从多种编程语言使用的软件包非常有吸引力。Thrust 包是第 7 章和一些后续章节的主题，它体现了这一概念。相同的 Thrust 代码可以在多核或 GPU 平台上运行，并且由于它基于 C++，可以从 R 或大多数其他语言访问。简而言之，Thrust 让我们在开发并行代码时能够“降低风险”。

消息传递软件系统，例如 R 的 snow、Rmpi 和 pbdR，具有类似的优势，因为它们可以在多核机器或集群上运行。

## 1.4 扩展示例：相互 Web 外部链接

那么，让我们来看看我们承诺的具体示例。

假设我们正在分析 Web 流量，我们的一个问题是两个网站指向同一第三个站点的链接出现的频率。假设我们有 n 个网页的外部链接信息。我们希望找出所有站点对中，每对站点的平均共同外部链接数。

这种计算实际上与许多统计方法（如 Kendall 的 $\tau$ 和 U-统计量家族）的模式相似。该模式采用以下形式。对于包含 n 个观测值的数据，该模式是为每对观测值计算某个量 g，然后对所有这些值求和，如下面的伪代码（即大纲）所示：

```
sum = 0.0
for i = 1,...,n-1
    for j = i+1,...,n
        sum = sum + g(obs.i, obs.j)
```

像这样带有嵌套循环的代码，你会发现本书中通常更容易并行化外层循环而不是内层循环。例如，如果我们有一台双核机器，可以分配一个核心来处理上述代码中 i 的一些值，另一个核心来处理其余值。最终我们会在这里这样做，但让我们先退一步，思考一下这个场景。




### 1.4.1 串行代码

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

### 1.4.2 并行工具选择

并行 R 最流行的工具是 snow、multicore、foreach 和 Rmpi。由于前两者现在已作为名为 parallel 的包包含在 R 核心中，因此在本章的入门材料中使用其中之一最为简单，而无需让用户此时安装另一个包。由于 **multicore** 仅在 Unix 系列（例如 Linux 和 Mac）平台上运行，不支持 Windows，因此我们的选择范围进一步缩小。因此，在本书的早期阶段，我们将专注于 **snow**。

### 1.4.3 本书中“snow”的含义

如前所述，R 的一个旧贡献包 **snow** 后来被并入 R 基础，包含在后者的 **parallel** 包中（略有修改）。我们将频繁使用该包的这部分内容，因此需要一个简短的名称。“源自 **snow** 的 **parallel** 部分”绝不简短。因此，我们将其简称为 **snow**。

### 1.4.4 snow 简介

以下是 **snow** 的运行概述：上述四个流行包（包括 **snow**）通常采用 _分散/收集_ 范式：我们有多个 R 实例同时运行，可以在集群的多台机器上，也可以在多核机器上。我们将其中一个实例称为 _管理器_，其余称为 _工作器_。并行计算按以下方式进行：

- scatter: 管理器将所需计算分解为块，并将块发送（“分散”）给工作器。
- chunk computation: 工作器随后对每个块进行计算，并将结果发回给管理器。
- gather: 管理器接收（“收集”）这些结果，并将它们组合起来以解决原始问题。

在我们这里的互相外链示例中，每个块将由清单 1.4.1 中外层 `for` 循环的一些 `i` 值组成。换句话说，每个工作器将确定其分配的 `i` 值的互相外链总数，然后将该计数返回给管理器。后者将收集这些计数，将它们相加得到总数，然后通过除以节点对数 n(n-1)/2 来得到平均值。

### 1.4.5 互相外链问题，解决方案 1

以下是我们对互相外链问题的初步尝试：

#### 1.4.5.1 代码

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

#### 1.4.5.2 计时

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




others. 这被称为 _负载均衡_ 问题，是并行处理领域的核心问题之一。我们将在第三章的改进版本中解决这个问题。

#### 1.4.5.3 代码分析

那么，这一切是如何工作的？让我们来解剖一下代码。

虽然 **snow** 和 **multicore** 现在通过 **parallel** 包成为 R 的一部分，但该包不会自动加载。因此我们需要先处理这个问题，方法是在源文件顶部放置一行 `library(parallel)`（如果所有这些函数都在一个文件中），或者直接在命令行上执行上述 `library()` 调用。

或者，我们可以在使用 **snow** 的函数中插入一行 `require(parallel)`。

现在，谁做什么？重要的是要理解，串行版本中的大部分代码行由管理器执行。工作器运行的唯一代码将是 `doichunk()`，当然，主要工作正是在那里完成。如将会看到，管理器将该函数（和数据）发送给工作器，工作器根据管理器的指示执行该函数。

基本思路是将我们早先串行代码（清单 1.4.1）中 `i` 循环里的 `i` 值拆分成块，然后让每个工作器处理其分配的块。我们的函数 `doichunk()`（“在 `ichunk` 中处理元素 `i`”），

```
doichunk <- function(ichunk) {
tot <- 0
nr <- nrow(lnks) # lnks global at worker
for (i in ichunk) {
tmp <- lnks[(i+1):nr, ] %*% lnks[i, ]
tot <- tot + sum(tmp)
}
tot
}
```

将为每个工作器执行，其中 **ichunk** 对每个工作器都不同。

我们的函数 **mutoutput()** 封装了整个过程，将 **i** 值划分为块，并在每个块上调用 **doichunk()**。因此它并行化了串行代码的外层循环。

```
mutoutput <- function(cls ,lnks) {
  nr <- nrow(lnks)
  clusterExport(cls ,"lnks")
  ichunks <- 1:(nr-1)
  tots <- clusterApply(cls ,ichunks ,doichunk)
  Reduce(sum,tots) / nr
}
```

要概览该函数，请注意主要操作包括对 **snow** 和 R 函数的以下调用：

- 我们调用 **snow** 的 **clusterExport()** 将我们的数据（在此例中为 **lnks** 矩阵）发送给工作器。
- 我们调用 **snow** 的 **clusterApply()** 指示工作器执行其分配的工作块。
- 我们调用 R 的核心函数 **Reduce()** 作为一种方便的方式来合并工作器返回的结果。

以下是详细信息：即使在调用 **mutoutput()** 之前，我们也会设置我们的 **snow** 集群：

```
makeCluster(nworkers)
```

这将设置 **nworkers** 个工作器。请记住，每个工作器都将是独立的 R 进程（管理器也是如此）。在这种简单形式下，它们都将在同一台机器上运行，大概是多核机器。

集群是 **snow** 的抽象，而非物理实体，尽管我们可以在物理机器集群上设置一个 **snow** 集群。如将在后文详细说明，集群是一个 R 对象，包含关于各个工作器及如何连接它们的信息。因此，如果我运行

```
cls <- initcls(4)
```

我创建了一个 4 节点 **snow** 集群（用于 4 个工作器），并将其信息保存在 R 对象 **cls**（类为 "**cluster**"）中，该对象将用于我随后对 **snow** 函数的调用。

**cls** 中每个工作器都有一个组件。因此在上述调用后，运行

```
length(cls)
```

将输出 4。

我们也可以在物理机器集群上运行 snow，即通过网络连接的多台机器。调用上述函数 initcls() 可以实现这一点。例如，在我的系里，我们有名为 pc1、pc2 等的学生实验室机器，因此例如
`cl2 <- initcls(c("pc28", "pc29"))`

将设置一个两节点 snow 运行。

无论如何，在上述 makeCluster() 的默认调用中，管理器与工作器之间的通信是通过网络套接字进行的，即使我们在多核机器上。

现在，让我们更仔细地看看 mutoutput()，首先是调用
clusterExport(cls, "lnks")

这将我们的数据矩阵 lnks 发送给 cls 中的所有工作器。

需要注意的是，clusterExport() 默认要求传输的数据在管理器的工作空间中是全局的。然后它被放置在每个工作器的全局工作空间中（未提供任何替代选项）。为了满足此要求，我在 snowsim() 中创建此数据时就已将 lnks 设为全局，使用超级赋值运算符 `<<-`：
`lnks <<- matrix(sample(0:1, nr*nc), replace = TRUE), nrow = nr)`

在软件开发界，使用全局变量颇具争议。在我的著作《R 语言编程艺术》（The Art of R Programming, NSP, 2011）中，我探讨了一些程序员对全局变量的反对意见，并主张在许多情况下（尤其是在 R 中），全局变量是最佳（或最不糟糕）的解决方案。

无论如何，这里 clusterExport() 的结构基本上迫使我们使用全局变量。对于讲究的人，有一个选项是使用 R 环境而不是管理器的全局工作空间。例如，我们可以将与 mutoutput() 的上述调用更改为
clusterExport(cls, "lnks", envir=environment())

R 函数 environment() 返回当前环境，即 mutoutput() 内部代码的上下文，其中 lnks 是局部变量。但即便如此，数据在工作器上仍然是全局的。

以下是 `clusterApply()` 调用的详细信息。让我们将 `clusterApply()` 的第二个参数（在此例中为 `ichunks`）称为“工作分配”参数，因为它将工作分配给工作器。

为了在本入门示例中保持简单，每个“块”只有一个 `i` 值：

```
ichunks <- 1:(nr-1)
tots <- clusterApply( cls , ichunks , doichunk )
```

（我们将在 3.2.1 节中将其扩展到更大的块。）

这里 `clusterApply()` 将把该 `ichunks` 向量视为包含 `nr - 1` 个元素的 R 列表。在对该函数的调用中，管理器将 `ichunks[[1]]` 发送到 `cls[[1]]`，即第一个工作器。同样，`ichunks[[2]]` 发送到 `cls[[2]]`，即第二个工作器，以此类推。

除非问题很小（小到无法并行化），否则这里的块数将多于工作器数量。`clusterApply()` 函数以 `Round Robin` 方式处理此情况。假设我们有 1000 个块和 4 个工作器。在 `clusterApply()` 将第四个块发送到第四个工作器后，它会重新开始，将第五个块发送到第一个工作器，将第六个块发送到第二个工作器，以此类推，反复循环遍历块。事实上，内部代码使用 R 的 `recycling` 操作来实现这一点。

每个工作器都被指示在管理器发送给该工作器的每个块上运行 `doichunk()`。例如，第二个工作器将在 `ichunks[[2]]`、`ichunks[[6]]` 等上调用 `doichunk()`。

因此，每个工作器处理其分配的块，并将结果（即在块中发现的相互外链数量）返回给管理器。`clusterApply()` 函数收集这些结果，并将它们放入一个 R 列表中，我们在此将其赋值给 `tots`。该列表将包含 `nr - 1` 个元素。

有人可能期望，我们可以通过简单地调用 R 的 `sum()` 函数来找到工作器返回的所有总计的总和：

```
sum( tots )
```

如果 `tots` 是向量，这样做本可以工作，但它是列表，因此我们使用了 R 的 `Reduce()` 函数。这里 `Reduce()` 将 `sum()` 函数应用于列表 `tots` 的每个元素，从而得到所需的总和。您会发现，在类似 `snow` 的包中，`Reduce()` 的使用很常见，这些包通常以列表形式返回值。

此时指出这一点恰逢其时：*许多并行 R 包要求*

## 1.4 扩展示例：相互 Web 外部链接

用户擅长使用 R 列表。我们对 clusterApply() 的调用返回了列表类型，事实上，其第二个参数通常是 R 列表，但此处并非如此。

此示例说明了一些主要问题，但只是皮毛。下一章将开始深入探讨这个多方面的主题。




# 第 2 章

# “我的程序为什么这么慢？”：速度的障碍

Here is an all-too-common scenario: An analyst acquires a brand new multicore machine, capable of wondrous things. With great excitement, he codes up his favorite large problem on the new machine—only to find that the parallel version runs more slowly than the serial one. What a disappointment!

这是一个再常见不过的场景：一位分析师购买了一台全新的多核机器，能够完成惊人的工作。他兴致勃勃地在新机器上编写他最喜欢的大型问题——却发现并行版本比串行版本运行得更慢。多么令人失望！

Though we are no doubt eager to get to some more code, a firm grounding in the infrastructural issues will prove to be quite valuable indeed, hence the need for this chapter. These issues will arise repeatedly in the rest of the book. If you wish, you could skip ahead to the other chapters now, and come back to this one as the need arises, but it’s better if you go through it now. So, let’s see what factors can lead to such a situation in which our hapless analyst above sees his wonderful plans go awry.

尽管我们无疑渴望尽快进入更多代码，但对基础设施问题有扎实的了解确实非常有价值，因此有必要有本章。这些问题在本书余下部分会反复出现。如果你愿意，现在可以跳到其他章节，需要时再回来看这一章，但最好现在就通读一遍。那么，让我们看看哪些因素会导致上述不幸的分析师看到他美好的计划落空。

## 2.1 Obstacles to Speed

## 2.1 速度的障碍

Let’s refer to the computational entities as _processes_, such as the workers in the case of snow. There are two main performance issues in parallel programming:

让我们将计算实体称为 _进程_，例如雪花案例中的工人。并行编程中有两个主要的性能问题：

- Communications overhead: Typically data must be transferred back and forth between processes. This takes time, which can take quite a toll on performance.

- 通信开销：通常数据必须在进程之间来回传输。这需要时间，会对性能造成相当大的影响。

In addition, the processes can get in each other's way if they all try to access the same data at once. They can collide when trying to access the same communications channel, the same memory module, and so on. This is another sap on speed.

此外，如果所有进程都试图同时访问相同的数据，它们可能会互相妨碍。当它们试图访问相同的通信通道、相同的内存模块等时，可能会发生冲突。这也是速度的另一种消耗。

The term granularity is used to refer, roughly, to the ratio of computation to overhead. Large-grained or coarse-grained algorithms involve large enough chunks of computation that the overhead isn't much of a problem. In fine-grained algorithms, we really need to avoid overhead as much as possible.

粒度一词大致用于指计算与开销的比率。大粒度或粗粒度算法涉及足够大的计算块，使得开销不是大问题。在细粒度算法中，我们确实需要尽可能避免开销。

- Load balance: As noted in the last chapter, if we are not careful in the way in which we assign work to processes, we risk assigning much more work to some than to others. This compromises performance, as it leaves some processes unproductive at the end of the run, while there is still work to be done.

- 负载均衡：如前一章所述，如果我们在分配工作给进程时不够小心，就有可能给某些进程分配远多于其他进程的工作。这会影响性能，因为在运行结束时，有些进程无所事事，而仍有工作未完成。

There are a number of issues of this sort that occur generally enough to be collected into this chapter, as an "early warning" of issues that can arise. This is just an overview, with details coming in subsequent chapters, but being forewarned of the problems will make it easier to recognize them as they are encountered.

这类问题足够普遍，足以收集到本章中，作为可能出现的问题的“早期警告”。这只是一个概述，详细内容将在后续章节中介绍，但事先了解这些问题将使在遇到它们时更容易识别。

## 2.2 Performance and Hardware Structures

## 2.2 性能与硬件结构

> Scorecards, scorecards! You can't tell the players without the scorecards!—old chant of scorecard vendors at baseball games

> 记分卡，记分卡！没有记分卡你就分不清球员！——棒球比赛中记分卡小贩的古老吆喝

> The foot bone connected to the ankle bone, The ankle bone connected to the shin bone.—from the children's song, "Dem Bones"

> 脚骨连着脚踝骨，脚踝骨连着胫骨。——出自儿童歌曲《Dem Bones》

The reason our unfortunate analyst in the preceding section was surprised that his code ran more slowly on the parallel machine was almost certainly due to a lack of understanding of the underlying hardware and systems software. While one certainly need not understand the hardware on an electronics level, a basic knowledge of "what is connected to what" is essential.

前一节中我们不幸的分析师惊讶于他的代码在并行机器上运行得更慢，这几乎肯定是由于缺乏对底层硬件和系统软件的理解。当然，无需在电子学层面理解硬件，但了解“什么连接到什么”的基本知识是必不可少的。

In this section, we'll present overviews of the major hardware issues, and of the two parallel hardware technologies the reader is most likely to encounter, multiprocessors and clusters¹。

本节将介绍主要硬件问题的概述，以及读者最可能遇到的两种并行硬件技术：多处理器和集群¹。

- A multiprocessor system has, as the name implies, two or more processors, i.e., two or more CPUs, so that two or more programs (or parts of the same program) can be doing computation at the same time. A *multicore* system, common in the home, is essentially a low-end multiprocessor, as we will see later. Multiprocessors are also known as *shared-memory* systems, since they indeed share the same physical RAM.

顾名思义，多处理器系统有两个或多个处理器，即两个或多个 CPU，因此两个或多个程序（或同一程序的部分）可以同时进行计算。*多核*系统在家庭中很常见，本质上是一种低端多处理器，我们将在后面看到。多处理器也称为*共享内存*系统，因为它们确实共享相同的物理 RAM。

These days, almost any home PC or laptop is at least dual core. If you own such a machine, congratulations, you own a multiprocessor system!

如今，几乎任何家用 PC 或笔记本电脑至少都是双核的。如果你拥有这样的机器，恭喜你，你拥有一个多处理器系统！

You are also to be congratulated for owning a multiprocessor system if you have a fairly sophisticated video card in your computer, one that can serve as a *graphics processing unit*. GPUs are specialized shared-memory systems.

如果你的电脑里有一块相当高级的显卡，可以充当*图形处理单元*，那么拥有多处理器系统也值得恭喜。GPU 是专用的共享内存系统。

- A cluster consists of multiple computers, each capable of running independently, that are networked together, enabling their engaging in a concerted effort to solve a big numerical problem.

集群由多台计算机组成，每台都能独立运行，通过网络连接在一起，使它们能够共同努力解决大型数值问题。

If you have a network at home, say with a wireless or wired router, then congratulations, you own a cluster²

如果你在家里有一个网络，比如带有无线或有线路由器，那么恭喜你，你拥有一个集群²

I emphasize the “household item” aspect above, to stress that these are not esoteric architectures, though of course scale can vary widely from what you have at home to far more sophisticated and expensive systems, with quite a bit in between.

我上面强调“家用物品”方面，是为了强调这些并非晦涩难懂的架构，尽管规模当然可以从你家里的设备到更复杂、更昂贵的系统有很大差异，中间还有很多。

The terms *shared-memory* and *networked* above give clues as to the obstacles to computational speed that arise, which are key. So, we will first discuss the high-level workings of these two hardware structures, in Sections 2.3 and 2.4.

上面的*共享内存*和*联网*术语为计算速度出现的障碍提供了线索，这至关重要。因此，我们将首先在 2.3 节和 2.4 节中讨论这两种硬件结构的高级工作原理。

We’ll then explain how they apply to the overhead issue with our two basic platform types, multicore (Section 2.5.1.1) and cluster (Section 2.5.1.2). We’ll cover just enough details to illustrate the performance issues discussed later in this chapter, and return for further details in later chapters.

然后我们将解释它们如何应用于我们两种基本平台类型（多核（第 2.5.1.1 节）和集群（第 2.5.1.2 节））的开销问题。我们将涵盖足够的细节来说明本章后面讨论的性能问题，并在后续章节中返回以获取更多细节。

## 2.3 Memory Basics

## 2.3 内存基础

Slowness of memory access is one of the most common issues arising in high-performance computing. Thus a basic understanding of memory is vital.

内存访问缓慢是高性能计算中最常见的问题之一。因此，基本了解内存至关重要。

Consider an ordinary assignment statement, copying one variable (a single integer, say) to another:

考虑一个普通的赋值语句，将一个变量（例如一个整数）复制到另一个变量：

```
y = x
```

Typically, both x and y will be stored somewhere in memory, i.e., RAM (Random Access Memory). Memory is broken down into bytes, designed to hold one character, and words, usually designed to contain one number. A byte consists of eight bits, i.e., eight 0s and 1s. On typical computers today, the word size is 64 bits, or eight bytes.

通常，x 和 y 都将存储在内存中的某个位置，即 RAM（随机存取存储器）。内存被分解为字节，设计用于容纳一个字符，以及字，通常设计用于包含一个数字。一个字节由八位组成，即八个 0 和 1。在当今典型的计算机上，字长为 64 位，即八个字节。

Each word has an ID number, called an address. (Individual bytes have addresses too, but this will not concern us here.) So the compiler (in the case of C/C++/FORTRAN) or the interpreter (in the case of a language like R), will assign specific addresses in memory at which x and y are to be stored. The above assignment will be executed by the machine's copying one word to the other.

每个字都有一个 ID 号，称为地址。（单个字节也有地址，但这里不涉及。）因此，编译器（在 C/C++/FORTRAN 的情况下）或解释器（在 R 等语言的情况下）将在内存中分配特定地址来存储 x 和 y。上述赋值将由机器执行，将一个字复制到另一个字。

A vector will typically be stored in a set of consecutive words. This will be the case for matrices too, but there is a question as to whether this storage will be row-by-row or column-by-column. C/C++ uses row-major order: First all of the first row (called row 0) is stored, then all of the second row, and so on. R and FORTRAN use column-major order, storing all of the first column (named column 1) etc. So, for instance, if z is a 5 x 8 matrix in R, then z[2,3] will be in the 12th word (5+5+2) in the portion of memory occupied by z. These considerations will affect performance, as we will see later.

向量通常存储在一组连续的字中。矩阵也是如此，但问题是这种存储是按行还是按列进行。C/C++ 使用行优先顺序：首先存储第一行（称为第 0 行）的所有内容，然后存储第二行的所有内容，依此类推。R 和 FORTRAN 使用列优先顺序，存储第一列（称为第 1 列）的所有内容等。例如，如果 z 是 R 中的 5 x 8 矩阵，那么 z[2,3] 将位于 z 所占内存部分的第 12 个字（5+5+2）。这些考虑因素将影响性能，我们将在后面看到。

Memory access time, even though measured in tens of nanoseconds—billionths of a second—is slow relative to CPU speeds. This is due not only to electronic delays within the memory chips themselves, but also due to the fact that the pathway to memory is often a bottleneck. More on this below.

内存访问时间，即使以几十纳秒（十亿分之一秒）来衡量，相对于 CPU 速度也很慢。这不仅是由于内存芯片内部的电子延迟，还因为通往内存的通道往往是瓶颈。关于这一点将在下面详细说明。

### 2.3.1 Caches

### 2.3.1 缓存

A device commonly used to deal with slow memory access is a cache. This is a small but fast chunk of memory that is located on or near the processor chip. For this purpose, memory is divided into blocks, say of 64 bytes each. Memory address 1200, for instance, would be in block 18, since 1200/64 is equal to 18 plus a fraction. (The first block is called Block 0.)

一种常用于处理内存访问缓慢的设备是缓存。这是一小块位于处理器芯片上或附近的快速内存。为此，内存被分成块，例如每块 64 字节。例如，内存地址 1200 将位于块 18，因为 1200/64 等于 18 加一个分数。（第一个块称为块 0。）

The cache is divided into lines, each the size of a memory block. At any given time, the cache contains local copies of some blocks of memory, with the specific choice of blocks being dynamic—at some times the cache will contain copies of some memory blocks, while a bit later it may contain copies of some other blocks.³

缓存被分成行，每行的大小与内存块相同。在任何给定时间，缓存都包含一些内存块的本地副本，具体选择的块是动态的——有时缓存会包含某些内存块的副本，而稍后可能包含其他一些块的副本。³

If we are lucky, in most cases, the memory word that the processor wishes to access (i.e., the variable in the programmer’s code she wishes to access) already has a copy in its cache—a cache hit. If this is a read access (of x in our little example above), then it’s great—we avoid the slow memory access.

如果我们幸运的话，在大多数情况下，处理器希望访问的内存字（即程序员代码中她希望访问的变量）在其缓存中已经有一个副本——缓存命中。如果这是读取访问（如上例中的 x），那就太好了——我们避免了缓慢的内存访问。

On the other hand, in the case of a write access (to y above), if the requested word is currently in the cache, that’s nice too, as it saves us the long trip to memory (if we do not “write through” and update memory right away, as we are assuming here). But it does produce a discrepancy between the given word in memory and its copy in the cache. In the cache architecture we are discussing here, that discrepancy is tolerated, and eventually resolved when the block in question is “evicted,” as we will see below. (With a multicore machine, cache operation becomes more complicated, as typically each core will have its own cache, thus potentially causing severe discrepancies. This will be discussed in Section 2.5.1.1.)

另一方面，在写入访问（如上例中的 y）的情况下，如果请求的字当前在缓存中，那也很好，因为它省去了去内存的长途跋涉（如果我们不“直写”并立即更新内存，如我们在此假设的那样）。但这确实会在内存中的给定字及其在缓存中的副本之间产生差异。在我们讨论的缓存架构中，这种差异是被容忍的，并且最终在相关块被“逐出”时得到解决，我们将在下面看到。（在多核机器上，缓存操作变得更加复杂，因为通常每个核心都有自己的缓存，从而可能导致严重的差异。这将在第 2.5.1.1 节中讨论。）

If in a read or write access the desired memory word is not currently in the cache, this is termed a cache miss. This is fairly expensive. When it occurs, the entire block containing the requested word must be brought into the cache. In other words, we must access many words of memory, not just one. Moreover, usually a block currently in the cache must be evicted to make room for the new one being brought in. If the old block had been written to at all, we must now write that entire block back to memory, to update the latter.⁴

如果在读取或写入访问中，所需的内存字当前不在缓存中，这被称为缓存未命中。这代价相当高。当发生这种情况时，包含所请求字的整个块必须被加载到缓存中。换句话说，我们必须访问许多内存字，而不仅仅是一个。此外，通常必须逐出缓存中当前的一个块，为即将加载的新块腾出空间。如果旧块曾经被写入过，我们现在必须将整个块写回内存，以更新后者。⁴

So, though we save memory access time when we have a cache hit, we incur a substantial penalty at a miss. Good cache design can make it so that the penalty is incurred only rarely. When a read miss occurs, the hardware makes “educated guesses” as to which blocks are least likely to be needed again in the near future, and evicts one of these. It usually guesses well, so

因此，尽管在缓存命中时我们节省了内存访问时间，但在未命中时会承受相当大的惩罚。良好的缓存设计可以使这种惩罚只很少发生。当发生读取未命中时，硬件会做出“明智的猜测”，判断哪些块在不久的将来最不可能再次被需要，并逐出其中一个。它通常猜得很准，所以

³What follows below is a description of a common cache design. There are many variations, not discussed here.
⁴There is a dirty bit that records whether we’ve written to the block, but not which particular words were affected. Thus the entire block must be written.

³下面是对常见缓存设计的描述。有许多变体，此处不予讨论。
⁴有一个脏位记录我们是否写入了该块，但不记录受影响的具体字。因此必须写入整个块。





缓存命中率通常远高于 90%。不过请注意，这可能受我们编码方式的影响。这将在后续章节中讨论。

一台机器通常会有两个或更多级别的缓存。位于 CPU 内部或旁边的称为 L1，即一级缓存。然后可能会有 L2 缓存，即“缓存的缓存”。如果所需项目在 L1 缓存中未找到，CPU 将在不得不访问内存中的项目之前先搜索 L2 缓存。

### 2.3.2 虚拟内存

虽然在我们的上下文中不会经常遇到，但我们至少应简要讨论一下虚拟内存。考虑上面的示例，其中我们的程序包含变量 x 和 y。假设它们分别被分配给地址 200 和 8888。很好，但如果机器上还运行着另一个程序怎么办？编译器/解释器可能已将其一个变量（假设为 g）分配给地址 200。我们如何解决这个问题？

标准解决方案是将地址 200（以及所有其他地址）仅设为“虚拟”。例如，第一个程序中的 x 实际上可能存储在物理地址 7260。程序仍会说 x 在字 200 处，但硬件在程序执行时会将 200 转换为 7260。如果第二个程序中的 g 实际上在字 6548 处，每当程序请求访问字 200 时，硬件都会将 200 替换为 6548。硬件有一个表来执行这些查找，机器上当前运行的每个程序都有一个表，该表由操作系统维护。

虚拟内存系统将内存分为页面，例如每个页面 4096 字节，类似于缓存块。通常，在任何给定时间，只有你程序的一部分页面驻留在内存中，其余页面在磁盘上。如果你的程序需要当前未驻留的某个内存字——即页面错误，类似于缓存未命中——硬件会感知到这一点，并将控制权移交给操作系统。操作系统必须从磁盘加载所需页面，这是一项在时间上极其昂贵的操作，因为磁盘驱动器是机械的，而非像 RAM 那样是电子的。5

5 有些更昂贵的驱动器，称为固态驱动器（SSD），实际上是电子的。

### 2.3.3 监控缓存未命中和页面错误

缓存未命中和页面错误都是良好性能的敌人，因此监控它们将是件好事。

在页面错误的情况下，这实际上是可以做到的。如前所述，页面错误会触发跳转到操作系统，因此操作系统可以记录它。在类 Unix 系统中，time 命令不仅给出运行时间，还给出页面错误计数。

相比之下，缓存未命中完全由硬件处理，因此操作系统无法记录。但有人可能会尝试使用页面错误数量作为代理来衡量程序的缓存行为。还有模拟器，例如 valgrind，可用于测量缓存性能。

### 2.3.4 引用局部性

显然，缓存和虚拟内存的有效性取决于在短时间内反复使用同一块中的项目（空间局部性）以及在短时间内反复使用同一项目（时间局部性）。如前所述，这反过来在一定程度上可能受程序员编码方式的影响。

假设我们希望计算矩阵中所有元素的总和。我们的代码应该按行遍历矩阵还是按列遍历？例如，在 R 中（如前所述，R 按列主序存储矩阵），我们应该按列遍历，以获得更好的局部性。

关于缓存行为的详细案例研究将在第 5.8 节中介绍。

## 2.4 网络基础

单个以太网（或其他类似系统），例如在一栋建筑物内，称为网络。互联网只是许多网络（数百万个）的互连。

假设你指示计算机上的浏览器前往有线新闻网（CNN）主页，而你位于旧金山。由于 CNN 总部位于亚特兰大，信息包将从旧金山发送到亚特兰大。（实际上，它们可能不会走那么远，因为互联网服务提供商（ISP）通常会缓存网页，但让我们假设不会发生这种情况。）实际上，数据包的旅程将相当复杂：

- 你的浏览器程序会将 Web 请求写入套接字。后者不是物理对象，而是你的程序到网络的软件接口。
- 套接字软件将从你的请求中形成一个数据包，然后该数据包将经过操作系统中网络协议栈的多个层。在此过程中，数据包会增长，因为正在添加更多信息，但也会拆分成多个更小的数据包。
- 最终，数据包将到达计算机的网络接口硬件，然后从那里进入网络。
- 网络上的网关会注意到最终目标位于此网络之外，因此数据包将被转移到网关也连接的另一个网络。
- 你的数据包将穿越全国，从一个网络发送到下一个网络。6
- 当你的数据包到达 CNN 计算机时，它们将沿操作系统的各个层级向上传递，最终到达 Web 服务器程序。

## 2.5 延迟和带宽

*路途本身就是乐趣的一半——一句古语，关于旅行的乐趣*

通信信道的速度——无论是共享内存平台中处理器核心与内存之间，还是机器集群中网络节点之间——都以延迟（单个比特的端到端旅行时间）和带宽（每秒可以泵入信道的比特数）来衡量。

为了使这些概念更具体，请考虑旧金山湾大桥，这是一座长距离多车道结构，西行车辆需支付过路费。延迟的概念将描述一辆汽车从大桥一端开到另一端所需的时间。（为简单起见，假设它们都以相同速度行驶。）相比之下，带宽将是每单位时间驶出收费站的汽车数量。我们可以通过提高大桥限速来降低延迟，而可以通过增加更多车道和更多收费站来增加带宽。

以秒为单位的网络时间，用于发送 n 字节消息，延迟为 l 秒，带宽为 b 字节/秒，显然是

```
l + n/b
```

当然，这假设没有其他消息争夺通信信道。

显然，网络中存在许多延迟，包括穿越操作系统各层时产生的不那么明显的延迟。这种穿越涉及将数据包从一层复制到另一层，在本书感兴趣的情况下，这种复制可能涉及巨大的矩阵，因此需要花费大量时间。

虽然并行计算通常在网络内部进行，而不是像上面那样跨越网络，但许多延迟仍然存在。因此，无论是延迟还是带宽，网络速度都远低于处理器速度。

即使是像 Infiniband 这样的快速网络，其延迟也在微秒级别，即百万分之一秒，与处理器中机器指令的纳秒级执行时间相比，这非常巨大。（警惕那些号称快速但实际上只有高带宽而没有低延迟的网络。）

延迟和带宽问题也出现在共享内存系统中。例如，考虑 GPU。在大多数应用程序中，CPU 和 GPU 之间存在大量数据传输，伴随潜在的减速。例如，延迟是单个比特从 CPU 到 GPU 或反之所需的时间。

缓解长延迟延迟导致的减速的一种方法是延迟隐藏。基本思想是尝试在长延迟通信挂起时做其他有用的工作。例如，这种方法用于消息传递系统（第 8.7.1 节）中非阻塞 I/O 的使用以处理网络延迟，以及在 GPU（第 6 章）中处理内存延迟。

### 2.5.1 两个代表性硬件平台：多核机器和集群

多核机器已成为桌面（甚至手机！）的标准，许多数据科学家可以使用计算机集群。这些平台上的性能问题是什么？接下来的两个部分



![](img/190ef0eade46da319b6cb80785075a77_50_0.png)

提供概览。

#### 2.5.1.1 多核

从组件以及最重要的是它们的互连来看，对称多处理器系统大致如图 2.1 所示。我们看到了什么？

- 有处理器，由 Ps 表示，你的程序在其中被物理执行。
- 有内存体，由 Ms 表示，你的程序和数据在执行期间驻留其中。7
- 处理器和内存体连接到总线，即一组用于这些计算机组件之间通信的并行导线。

7 过去这些被称为银行。后来“模块”这一术语更为流行，但随着 GPU 的近期普及，“银行”一词又重新受到青睐。

你的输入/输出硬件——磁盘驱动器、键盘等等——也连接到总线，实际上可能不止一条总线，但我们的重点主要放在处理器和内存上。

多线程程序会有自身的多个实例，称为线程，它们协同工作以实现并行性。它们独立运行，只是共享程序的数据。如果你的程序是多线程的，它将同时在多个处理器上运行，每个线程在不同的核心上。正如我们将看到的，一个关键点是，共享内存成为各进程之间通信的载体。

你的程序由许多机器语言指令组成。（如果你使用 R 等解释型语言编写，解释器本身也由此类指令组成。）当处理器执行你的程序时，它们会从内存中获取指令。

如前所述，你的数据——即程序中的变量——存储在内存中。机器指令根据需要从内存中获取数据，以便在处理器中进行处理，例如求和。

直到最近，你当地电子商店销售的普通个人计算机仍遵循图 2.1 的模型，但只有一个 P。多处理器系统实现了并行计算，但成本高达数十万美元。但随后，系统采用多核形式成为标准。这意味着有多个 P，但重要的区别在于它们都在单个芯片上（每个 P 是一个核心），从而构成了廉价系统。8 无论是否在单个芯片上，拥有多个 P 都能实现并行计算，出于显而易见的原因，这被称为共享内存范式。

8 遗憾的是，术语并不统一。通常将该芯片称为“处理器”，尽管实际上内部有多个处理器。

顺便说一句，为什么图 2.1 中有多个 M？为了提高内存性能，系统被设置为将内存分区为多个内存体（通常 M 的数量与 P 的数量相同）。这使我们不仅可以按并行基础进行计算——多个 P 并行处理问题的不同部分——还可以按并行方式进行内存访问——多个内存访问在不同的内存体中并行活动。这分摊了内存访问惩罚。当然，如果多个 P 碰巧在大约同一时间需要访问同一个 M，我们就会失去这种并行性。

如你所见，潜在的瓶颈是总线。当多个 P 需要同时访问内存时，即使访问的是不同的内存体，试图将内存访问请求放置在总线上，除了一个之外，其他所有请求都需要等待。这种总线竞争可能导致显著的减速。已经开发出更为复杂的系统，具有多个通往内存的通信通道，而不仅仅是一条总线，以缓解瓶颈问题。然而，本书的大多数读者更可能使用单条内存总线的多核系统。

现在你可以明白，为什么高效的内存访问是实现高性能的如此关键因素。还有另一个工具必须在此讨论：使用缓存。注意复数形式；在图 2.1 中，每个 P 和总线之间通常有一个 C。

与单处理器系统一样，缓存可以带来巨大的性能提升。事实上，在多处理器系统中，潜力甚至更大，因为缓存现在还能带来减少总线竞争的额外好处。不幸的是，它也产生了一个新问题，即缓存一致性，如下所示。9

考虑写命中时会发生什么，即写入本地缓存中存在副本的位置。例如，考虑如下代码

```
x = 28;
```

假设 x 的地址为 200。当该处理器的缓存中存在字 200 的副本时，可能会执行此代码。问题是，其他缓存也可能有这个字的副本，因此对于该块来说，它们现在都无效。（回顾一下，有效性仅在块级别定义；如果一个块中除了一个字之外的所有字都是有效的，则整个块被视为无效。）硬件现在必须通知其他缓存，该块的副本已无效。

硬件通过总线完成此操作，从而产生昂贵的总线操作。然而，下次在其他缓存之一请求这个字（或者该块中的任何字）时，会发生缓存未命中，这同样是一个昂贵的事件。

再次强调，程序员的正确编码有时可以缓解缓存一致性问题。

关于多核结构的最后一点：即使在单处理器机器上，也通常有多个程序并发运行。例如，你的浏览器可能正在忙于下载文件，而与此同时你正在使用照片处理应用程序。只有一个处理器时，这些程序实际上会轮流运行；每个程序运行一小段时间，例如 50 毫秒，然后以循环方式将处理器交给下一个程序。（作为用户，你可能不会直接意识到这一点，但可能会注意到整个系统变慢。）顺便说一句，如果一个程序正在进行大量输入/输出（例如文件访问），它在 I/O 期间实际上处于空闲状态；一旦开始 I/O 操作，它就会释放处理器。

相比之下，在多核机器上，你可以有多个程序物理上同时运行（当然，如果程序数量多于核心数量，它们仍然会轮流运行）。

#### 2.5.1.2 集群

这些要简单得多，可以描述，尽管同样面临棘手的性能障碍。

术语 *集群* 简单地指一组由局域网（例如常见的以太网或高性能 Infiniband）连接的独立 *处理元素*（PE）或 *节点*。每个 PE 包含一个 CPU 和一些内存。PE 可以是一台完整的台式计算机，包括键盘、磁盘驱动器和显示器，但如果主要用于并行计算，那么整个系统只需一个显示器、键盘等即可。集群还可能有一个特殊的操作系统，用于协调将用户程序分配给 PE。

我们将每个 PE 配备一个计算进程（除非每个 PE 本身是多核系统，这很常见）。进程之间的通信通过网络进行。当然，后一个方面正是主要问题所在。

### 2.5.2 “就地留存”原则

所有这些关于延迟和带宽的考虑意味着，数据复制往往是速度的敌人，这一点对于集群和 GPU 等高延迟平台尤其正确。

在这种情况下，设计算法以尽量减少复制可能至关重要。例如，对于迭代算法，请务必在集群情况下将中间结果留在远程节点上，在 GPU 设置中则留在 GPU 内存中（如果可能）。

## 2.6 线程调度

假设你有一个多线程程序，例如有四个线程和一台有四个核心的机器。那么这四个线程将物理上同时运行（如果没有其他程序与它们竞争）。这当然是全部目的，即实现并行性，但还有更多内容。

面向通用计算机的现代操作系统使用 *分时*：用户不可见，程序轮流（*时间片*）使用机器的核心。例如，假设 Manny 和 Moe 正在使用一所大学


名为 Jack 的计算机，Manny 坐在控制台前，Moe 远程登录。为具体起见，假设 Manny 正在运行一个 R 程序，Moe 正在运行一个 Python 程序，两者目前都有长时间运行的计算正在进行。

首先假设这是一台单核机器。那么一次只能运行一个程序。Manny 的程序会运行一段时间，但在设定的时间后，硬件定时器会发出中断，导致跳转到另一个程序。该程序已配置为操作系统。操作系统将查看其进程表，找到另一个处于就绪状态（即可运行，而不是例如等待键盘输入而挂起）的程序。假设没有其他进程，Moe 的程序现在将获得运行机会。从 Manny 到 Moe 的这种转换称为上下文切换。Moe 的程序将运行一段时间，然后又来一个中断，Manny 将再次获得运行机会，以此类推。

现在假设这是一台双核机器。在这里，Manny 和 Moe 的程序或多或少会连续并行运行，尽管会因中断和随之而来的短暂操作系统运行而出现周期性停顿。

但假设 Moe 的代码是多线程的，运行两个线程。现在我们将有三个线程——Moe 的两个和 Manny 的一个（即使是非多线程程序也包含一个线程）——竞争使用三个核心。Moe 的两个线程有时会相互并行运行，有时则不会。Moe 获得的加速比不是 2X，而是大约 1.5X。10

还存在可能的缓存问题。当一个线程开始新的运行时，它可能位于与上次不同的核心上。如果每个核心都有单独的缓存，那么新核心的缓存可能几乎不包含对该线程有用的任何内容。因此，在这个时间片中，一开始会有大量缓存未命中。一种补救措施可能是设置处理器亲和性；参见第 5.9.4 节。

顺便说一句，当其中一个程序完成计算并返回用户提示符时会发生什么，例如 Manny 的 R 程序中的 >？R 将等待 Manny 的键盘输入。但操作系统不会等待，并且操作系统确实会介入。R 正在尝试从键盘读取，为此它调用一个 C 库函数，该函数又调用操作系统中的一个函数。操作系统意识到 Manny 可能要过一段时间才会输入，因此会将他在进程表中的条目标记为睡眠状态。当他最终按下一个键时，键盘会发送一个中断，11 导致操作系统运行，后者将把他的程序标记为重新处于就绪状态，并且它最终会再次获得运行机会。

## 2.7 进程/线程数量是多少？

如前所述，在 R 世界中，习惯将 **snow** 程序中的每个 worker 称为一个进程。那么随之而来的问题是，我们应该运行多少个进程？

例如，假设我们有一个由 16 个节点组成的集群。我们应该为我们的 **snow** 程序设置 16 个 worker 吗？多线程程序（例如 **Rdsn** 或 OpenMP（第 4 和 5 章））也会出现同样的问题。在四核机器上，我们应该运行 4 个线程吗？

对这些问题的答案并非自动是 **是**。对于粒度细的程序，使用过多的进程/线程可能实际上会降低性能，因为开销可能会压倒投入更多硬件解决问题的预期优势。因此，人们可能实际上会使用比可用的更少的集群节点或更少的核心。

另一方面，人们可能会尝试 **超订阅** 资源。如前所述，缓存未命中会造成相当大的延迟，而缺页中断则更甚。在此期间，某个节点/核心不会执行任何计算，从性能角度来看，这带来了机会成本。因此，为程序准备“额外”的线程以供运行可能是有益的。

## 2.8 示例：相互外链问题

为了具体化，让我们测量相互外链问题（第 1.4 节）的运行时间，使用越来越多的进程。

我在一台共享内存机器上运行了测试，该机器由四个处理器芯片组成，每个芯片有八个核心。这为我们提供了一个 32 核心系统，我将核心数 nc 的值设为 2、4、6、8、10、12、16、24、28 和 32 来运行相互外链问题。问题大小为 1000 行乘以 1000 列。运行时间如图 2.2 所示。

这里我们看到一个典型的 U 形模式：当我们向问题中投入越来越多的进程时，在早期阶段有所帮助，但性能在某个点之后实际上会下降。后一种现象可能是由于我们之前讨论过的通信开销，在这种情况下是总线竞争等。12

![](img/190ef0eade46da319b6cb80785075a77_56_0.png)

图 2.2：运行时间与核心数量

顺便说一句，对于我们的每个 **nc** worker，机器上都有一个 R 实例在运行。还有一个额外的实例，用于管理器。然而，在这种情况下，这不是性能问题，因为管理器大部分时间处于空闲状态，等待 worker。

## 2.9 “大 O” 表示法

在讨论了诸如内存访问时间等需要克服的物理障碍之后，同样重要的是要提出这样一个问题：应用程序本身是否一开始就非常可并行化。衡量这一点的一个指标是“大 O”表示法。

在我们的相互外链示例中，对于一个 \( n \times n \) 邻接矩阵，我们平均需要每行执行 \( n/2 \) 次求和操作，共有 \( n \) 行，因此总共需要 \( n \cdot n/2 \) 次操作。在并行处理领域，关于硬件、软件、算法等的关键问题是，“它是否可扩展？”，意思是，随着问题规模的增长，运行时间是否以可控的方式增长？

如上文所示，相互外链问题的运行时间与问题规模（在此情况下为网站数量）的平方成正比。（除以 2 不影响这种增长率。）我们将其写为 O(n^2)，通俗地称为“大 O”表示法。当应用于运行时间分析时，我们说它衡量时间复杂度。

具有讽刺意味的是，易于处理的应用程序通常并不适合并行处理，因为开销在这样的问题中起着更大的作用。例如，具有 O(n) 时间复杂度的应用程序可能会带来挑战。我们将在本书的各个地方回到这一概念。

## 2.10 数据序列化

一些并行 R 包，例如 snow，在通过网络发送数据时会对数据进行序列化，即将其转换为 ASCII 形式。然后数据必须在接收端进行反序列化。这会产生延迟，这种延迟可能严重也可能不严重，但必须予以考虑。

## 2.11 “尴尬并行”应用程序

### 2.11.1 人们所说的“尴尬并行”是什么意思

> 穷并不可耻……但也并无多大荣耀——《屋顶上的提琴手》中的角色提维耶

例如，考虑一个矩阵乘法应用程序，我们要为矩阵 A 和向量 X 计算 AX。并行化此问题的一种方法是让每个处理器处理 A 的一组行，将每行与 X 相乘，与其他处理器并行，后者处理其他行组。我们称该问题为尴尬并行，其中“尴尬”意味着问题太简单，即不涉及任何智力挑战。很明显，通过将 A 的行分成组，计算 Y = AX 可以非常容易地并行化。

相比之下，大多数并行排序算法需要大量交互。例如，考虑归并排序。它将要排序的向量分成两个（或更多）独立部分，例如左半部分和右半部分，然后由两个进程并行排序。到目前为止，这至少在向量对半分割后是尴尬并行的。但随后，两个已排序的半部分需要合并以生成原始向量的排序版本，而该过程不是尴尬并行的；它可以并行化，但方式更复杂、不那么明显。

当然，拥有一个尴尬并行的问题并不可耻！恰恰相反，除了爱炫耀的学者之外，拥有一个尴尬并行的应用程序是值得庆祝的，因为它易于编程。

近年来，“尴尬并行”一词的含义有所偏移。在上述简单意义上尴尬并行的算法往往进程间通信量非常低，这是良好性能的关键。后一种特性是当今关注的焦点，因此“尴尬并行”通常指通信需求低的算法。

### 2.11.2 非尴尬并行应用程序的合适平台

适用于非尴尬并行应用程序的唯一通用并行计算平台是多核/多处理器系统。这是因为处理器/内存副本的通信开销最小。请仔细注意，这并不意味着没有开销——如果发生缓存一致性事务，我们将付出高昂代价。但至少“基础”开销很小。

尽管如此，非尴尬并行问题通常是难啃的硬骨头。一个常见的好例子是线性回归分析。在这里，矩阵求逆或等价操作（如 QR 分解）很难并行化。我们将在本书中多次回到这个问题。





# Chapter 3

# 并行循环调度原则

许多并行编程应用程序，无论是在 R 中还是一般情况下，都涉及 for 循环的并行化。如稍后所述，这乍看似乎是一类非常容易编程的应用程序，但可能会出现严重的性能问题。

首先，让我们定义一下所考虑的类。在本章中，将假设循环的迭代之间相互独立，这意味着一个迭代的执行不会使用前一个迭代的结果。

以下是不满足此条件的代码示例：

```
total <- 0
for (i in 1:n) total <- total + x[i]
```

暂且不论此计算可以使用 R 的 sum() 函数完成这一事实，重点在于对于每个 i，计算都需要 total 的先前值。

在独立迭代的限制下，似乎我们拥有一类尴尬的并行应用程序。就可编程性而言，这是真的。例如，使用 snow，如第 1.4.5 节中的相互 Web 链接代码，我们只是对串行循环中曾经拥有的 i 范围调用了 clusterApply()：

```
ichunks <- 1:(nr-1)
tots <- clusterApply(cls, ichunks, doichunk)
```

这将各种迭代分发给工作线程执行。那么，对于任何 for 循环，难道不是同样简单吗？

答案是否定的，因为不同迭代的时间可能差异很大。如果我们不小心，可能会出现严重的负载不平衡问题。事实上，在上面的相互 Web 链接代码中也是如此——对于较大的 t 值，函数 doichunk() 有更少的工作要做：在第 6 页的清单 1.4.1（串行）代码中，迭代 i 时的矩阵乘法涉及一个具有 n-i 行的矩阵。

如果我们不小心如何将迭代分配给工作线程，即如何进行循环调度，这可能会导致严重的负载平衡问题。而且，我们通常事先不知道循环迭代时间，因此高效循环调度的问题更加困难。解决这些问题的方法将是本章的重点。

## 3.1 循环调度的一般概念

假设我们有 k 个进程和许多循环迭代。假设我们事先不知道每个循环迭代需要多长时间。常见的循环调度类型如下：

- 静态调度：循环迭代分配给进程的安排在执行开始前完成。
- 动态调度：循环迭代分配给进程的安排在执行期间完成。每当一个进程完成一个循环迭代，它就会拿起一个新的（或几个，使用分块）来处理。
- 分块：将一组循环迭代分配给进程，而不是单个循环迭代。在动态调度中，例如，当一个进程空闲时，它会拿起一组循环迭代来下次处理。
- 逆序调度：在某些应用程序中，随着循环索引的增大，迭代的执行时间会变长。出于下文将变得清楚的原因，反转迭代顺序更高效。

请注意，虽然静态调度和动态调度是互斥的，但可以在任一调度中使用分块和逆序调度。

为了具体说明，假设我们有循环迭代 A、B 和 C，以及两个进程 $P_1$ 和 $P_2$。考虑两个循环调度：

- **调度 I：** 按 *轮询* 方式分配循环迭代，即循环顺序——将 A 分配给 $P_1$，B 分配给 $P_2$，C 分配给 $P_1$，静态分配。
- **调度 II：** 随着执行的进展，一次动态分配一个循环迭代。假设我们按逆序进行，即 C、B 和 A，因为我们怀疑它们的循环迭代时间按此顺序递减。（下文将看到其相关性。）

现在假设循环迭代 A、B 和 C 的执行时间分别为 10、20 和 40。让我们看看在两种调度下，我们能多早完成完整的循环迭代集，以及会有多少浪费的空闲时间。

在调度 I 中，当 $P_1$ 在时间 10 完成循环迭代 A 时，它开始执行 C，并在时间 50 完成后者。$P_2$ 在时间 20 完成，然后在时间 20-50 期间空闲。

在调度 II 中，$P_1$ 和 $P_2$ 中哪个获得循环迭代 C 可能存在一些随机性。假设是 $P_1$。$P_1$ 只会执行循环迭代 C，永远没有机会做更多。$P_2$ 将执行 B，然后拿起 A 并执行该循环迭代。完整的循环迭代集将在时间 40 完成，只有 10 个单位的空闲时间。换句话说，调度 II 在项目完成速度和必须容忍的空闲时间方面都优于调度 I。

顺便说一句，请注意，调度 II 的静态版本，仍然使用 (C,B,A) 顺序，在这种情况下将与调度 I 具有相同的糟糕性能。

不过，我们必须考虑两个方面：

- 如前所述，通常我们事先不知道循环迭代时间。在上面的示例中，调度 II 中的循环迭代按逆序获取工作，是出于 C 可能需要最长时间等猜测。该猜测正确（在这个人为的示例中），将工作队列按此方式放在逆序，结果证明是调度 II 在此情况下优越的关键。
- 调度 II 和任何动态方法都可能预期有相当大的开销惩罚。例如，在 **snow** 中，工作线程和管理器之间需要通信，以便工作线程确定下一个分配给它的任务是什么。静态调度没有这个缺点。

这就是动态情况下分块的动机（尽管也可以在静态情况下使用）。通过将循环迭代以组而不是单个分配给进程，进程不需要频繁访问工作队列，从而减少开销。

另一方面，大的分块大小可能会重新引入负载不平衡问题。每个进程处理的最后一个分块可能在不同进程之间开始时间差异很大。这会导致某些进程产生空闲时间——正是动态调度旨在缓解的问题。因此，开发了一些调度方法，其中分块大小随时间减少，在计算早期节省开销，但在计算末尾减少严重负载不平衡的可能性。（更多内容请参见第 5.3 节。）

## 3.2 snow 中的分块

**snow** 包本身不提供分块功能。不过，这很容易自行处理，这将在我们修订后的相互外链代码中体现。

### 3.2.1 示例：相互外链问题

第 1.4.5 节中的代码只有一行会更改，但为方便起见，让我们完整地看一下：

```
doichunk <- function(ichunk) {
tot <- 0
nr <- nrow(lnks) # lnks global at worker
for (i in ichunk) {
tmp <- lnks[(i+1):nr, ] %% lnks[i, ]
tot <- tot + sum(tmp)
}
tot
}
```

```
mutoutpar <- function(cls, lnks) {
nr <- nrow(lnks)
clusterExport(cls, "lnks")
ichunks <- clusterSplit(cls, 1:(nr-1))
tots <- clusterApply(cls, ichunks, doichunk)
Reduce(sum, tots) / nr
}
```

和以前一样，我们的函数 **mutoutput()** 将 **i** 值分成分块，但现在它们是真正的分块，而不是像以前那样每个分块一个 **i** 值。它通过 **snow** 函数 **clusterSplit()** 实现：

```
mutoutput <- function(cls, links) {
  nr <- nrow(links) # links global at manager
  clusterExport(cls, "links")
  ichunks <- clusterSplit(cls, 1:(nr-1))
  tots <- clusterApply(cls, ichunks, doichunk)
  Reduce(sum, tots) / nr
}
```

那么，**clusterSplit()** 到底做什么？假设 **links** 有 500 行，我们有 4 个工作线程。这里的目标是将行号 1,2,...,500 分成 4 个相等（或大致相等）的子集，这些子集将作为每个工作线程要处理的索引分块。显然，结果应该是 1-125、126-250、251-375 和 376-500，分别对应外部循环迭代中 **i** 的值，即 **i** = 1,2,...,125，以此类推。

让我们验证一下。为了节省下面的空间，让我们在集群 **cls** 上尝试一个较小的示例，1,2,...,50：

```
> clusterSplit(cls, 1:50)
[[1]]
[1] 1 2 3 4 5 6 7 8 9 10 11 12 13
[[2]]
[1] 14 15 16 17 18 19 20 21 22 23 24 25
[[3]]
[1] 26 27 28 29 30 31 32 33 34 35 36 37
[[4]]
[1] 38 39 40 41 42 43 44 45 46 47 48 49 50
```

对 **clusterSplit()** 的调用返回了一个包含 4 个元素的列表，每个元素都是一个向量，显示给定工作线程要处理的索引。它按预期工作。由于 50 不能被 4 整除，**snow** 给了我大小为 13、12、12 和 13 的子集。该函数尽可能使子集均匀划分。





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





### 3.4.3 示例运行

以下是一些示例输出：

```
> snowtest(c8,100,4,2)
[,1] [,2] [,3] [,4] [,5]
[1,] 0.21941625 1 0 0 0
[2,] 0.05960716 2 0 0 0
[3,] 0.11090411 3 0 0 0
[4,] 0.15092073 4 0 0 0
[5,] 0.26576805 1 2 0 0
[6,] 0.35730378 1 3 0 0
[7,] 0.32840075 1 4 0 0
[8,] 0.17534962 2 3 0 0
[9,] 0.20841665 2 4 0 0
[10,] 0.27900555 3 4 0 0
```

此处模拟生成了大小为 n = 100 的数据，包含 p = 4 个预测变量，最大预测变量集大小为 k = 2。使用预测变量 1 和 3（即 x 的第 1 列和第 3 列）的模型，其调整后 R^2 值最高，约为 0.36。

### 3.4.4 代码分析

如第 3.3 节所述，并行代码往往涉及大量细节，因此牢记算法的整体策略非常重要。在此情况下，策略如下：

- 管理器确定大小不超过 k 的所有预测变量集。
- 管理器为每个工作进程分配指定的预测变量集进行处理。
- 每个工作进程计算其分配的每个预测变量集的调整后 R^2 值。
- 管理器收集结果，并将其组装成结果矩阵。矩阵的第 i 行显示调整后 R^2 值及其关联的预测变量集。

请注意，我们的方法与第 1.1 节的讨论一致，即让我们的代码利用 R 的强大功能：每个工作进程调用 R 的线性模型函数 lm()。

要了解细节，下文继续考虑 p = 4, k = 2 的情况。此外，假设我们的分块大小为 2，且有两个工作进程。我们将使用静态非反向调度。

#### 3.4.4.1 我们的任务列表

我们的主函数 `snowapr()` 首先会调用 `genallcombs()`，正如其名称所暗示的那样，它将生成所有预测变量的组合，每个列表元素为一个组合：

```
> genallcombs(4,2)
[[1]]
[1] 1

[[2]]
[1] 2

[[3]]
[1] 3

[[4]]
[1] 4

[[5]]
[1] 1 2

[[6]]
[1] 1 3

[[7]]
[1] 1 4

[[8]]
[1] 2 3

[[9]]
[1] 2 4

[[10]]
[1] 3 4
```

例如，最后一个列表元素表示其中一个组合是 (3,4)，对应于使用预测变量 3 和 4 的模型，即 x 的第 3 列和第 4 列。

因此，列表 allcombs 是我们的任务列表，列表的每个元素为一个任务。

如前所述，基本思路很简单：我们将这些任务（本例中共 10 个）分配给工作进程。然后每个工作进程对其分配的每个组合运行回归，并将结果返回给管理器，由管理器将其合并。

#### 3.4.4.2 分块

此处我们通过以下行设置分块：

```
tasks <- seq(1, ncombs, chunksize)
```

在上述示例中，tasks 将为 (1,3,5,7,9)。我们的代码将这些数字解释为各个分块的起始索引，例如 3 表示从第三个组合开始的分块，即 allcombs 的第三个元素。由于本例中我们的分块大小为 2，该分块将由 allcombs 中的第三个和第四个组合组成：该分块将包含两个单预测变量模型，一个使用预测变量 3，另一个使用预测变量 4。

#### 3.4.4.3 任务调度

让我们将两个工作进程命名为 P1 和 P2，并假设我们使用静态调度，这是 snow 的默认设置。该包以循环方式实现调度。回顾我们的向量 tasks 为 (1,3,5,7,9)，我们看到 1 将分配给 P1，3 将分配给 P2，5 将分配给 P1，依此类推。同样，请注意，例如将 3 分配给 P2，意味着该工作进程将处理组合 3 和 4，因为我们的分块大小为 2。

在调用 snowapr() 时，我们将 chunksize 设置为 2，并将 dyn 设置为 FALSE，因为我们使用静态调度。我们没有反转任务顺序，因此将 rvrs 设置为 FALSE。

在动态情况下，最初的分配将与静态情况相同，P1 获得组合 1 和 2，P2 被分配组合 3 和 4。之后，情况就变得不可预测了。管理器可以将组合 5 和 6 分配给 P1 或 P2 中的任何一个，具体取决于哪个工作进程先完成其初始组合。这是一种“先到先得”的设置。snow 包包含 clusterApply() 的一个变体，用于执行动态调度，名为 clusterApplyLB()（“LB”代表“负载均衡”）。

如第 3.1 节的玩具示例所示，以逆序安排迭代可能有利。这是通过将 reverse 设置为 TRUE 来请求的。由于此应用程序中的迭代时间明显增加，我们应该考虑使用此选项。

#### 3.4.4.4 工作实际分发

这将我们带到了代码的核心，即 snow 调用

```
out <- clusterApply(cls, tasks, dochunk, x, y, allcombs, chunksize)
```

（以及以相同方式工作的 clusterApplyLB() 的配对调用）。如前所述，tasks 将为 (1,3,5,7,9)，每个元素都将由工作进程传递给函数 dochunk()。如前所述，P1 将对元素 1、5 和 9 执行此操作，导致 P1 进行三次 dochunk() 调用。在这些调用中，psetstart 将分别设置为 1、5 和 9。

请注意，我们已将函数 dochunk() 编写为具有五个参数。第一个参数将来自 tasks 的一部分，如上所述。该参数的值对每个工作进程都不同。但其他四个参数将从调用中 dochunk 之后的项目中获取

```
out <- clusterApply(cls, tasks, dochunk, x, y, allcombs, chunksize)
```

这些参数的值对所有工作进程都相同。snow 函数 clusterApply() 就是这样结构的，即，工作函数（本例中为 dochunk()）之后的所有参数都由所有工作进程共同分配。

为方便起见，以下是当前相关的代码副本：

```
dochunk <- function(psetstart, x, y, allcombs, chunksize) {
ncombs <- nrow(allcombs)
lasttask <- min(psetstart+chunksize-1,ncombs)
t(sapply(allcombs[psetstart:lasttask], dolpset, x, y))
}
```

```
dolpset <- function(onepset, x, y) {
  slm <- summary(lm(y ~ x[, onepset]))
  n0s <- ncol(x) - length(onepset)
  c(slm$adj.r.squared, onepset, rep(0, n0s))
}
```

以下是我们之前为 allcombs 找到的（部分）内容：

```
[[1]]
[1] 1

[[2]]
[1] 2

[[3]]
[1] 3

...
```

让我们看看当 P1 对元素 1 调用 dochunk() 时会发生什么，即 psetstart 设置为 1：

psetstart 这个名称旨在唤起“预测变量集开始”的联想，暗示我们的预测变量集从 allcombs 的第 1 个元素开始，其中预测变量集只是单个预测变量 1，因为 allcombs[[1]] 只是 (1)。并且由于在 min() 调用中计算的 lasttask 将为 2，我们的第二个也是最后一个预测变量集将是单个 2。回顾一下：P1 对当前分块的工作将首先是使用 x 的第 1 列作为预测变量进行回归分析，然后改用第 2 列运行回归。

现在让我们看看 dochunk() 中对 sapply() 的调用，

```
t(sapply(allcombs[psetstart:lasttask], dolpset, x, y))
```

这指定 dolpset() 将首先在 allcombs[psetstart] 上调用，然后在 allcombs[psetstart+1] 等上调用，一直到 allcombs[lasttask]。换句话说，dolpset() 将在该工作进程的 allcombs 分块中的每个预测变量集上调用。在此情况下，这将是集合 {1} 和集合 {2}。

由于 dolpset() 的返回值具有向量类型，sapply() 的结果将按列排列。因此，最终需要调用矩阵转置函数 t()。

函数 dolpset() 本身相当简单。请注意，调用回归函数 lm() 然后 summary() 返回的对象的组件之一是 adj.r.squared，即调整后 R^2 值。

最终结果是，当 psetstart 等于 1 时调用 dochunk() 将返回第 3.4.3 节中看到的最终输出的第 1 行和第 2 行。因此，尽管 snow 本身缺乏分块功能，但分块是以这种方式处理的。

这有点难以消化！由于分块而导致的工作划分相当复杂，不分块的版本会简单得多。但我们将在第 3.4.5 节中发现，分块是必要的；没有它，我们的并行代码将比串行版本更慢。

#### 3.4.4.5 总结

回到 snowapr() 中，我们使用 Reduce() 来合并工作进程返回的结果（如前所述，结果将以列表形式）：

```
Reduce(rbind, out)
```

### 3.4.5 计时实验

此处不会尝试进行详尽的分析，改变所有因素——n、p、调度方法、分块大小、进程数量等等。但让我们稍微探索一下。

在我们通常的 32 核机器上，使用 n = 10000、p = 20 和 k = 3 进行了一些计时，尽管此处只使用了八个核心。作为基准，让我们看看仅使用一个核心（不使用 snow）运行需要多长时间。代码的修改版本（未显示）产生了以下结果：

```
> system.time(apr(x,y,3))
   user system elapsed
35.070 0.132 35.295
```

现在让我们在双进程集群上试试：

```
> system.time(snowapr(c2,x,y,3))
   user system elapsed
31.006 5.028 77.447
```





这太糟糕了！与其将运行时间减半，使用两个进程反而使时间翻了一番。这是开销可能带来的问题的一个绝佳例子。

让我们看看动态调度是否有帮助：

```
> system.time(snowapr(c2,x,y,3,dyn=T))
  user  system elapsed
33.370  4.844 64.543
```

好了一点，但仍然比串行版本慢。分块处理会有帮助吗？

```
> system.time(snowapr(c2,x,y,3,dyn=T,chunk=10))
  user  system elapsed
2.904 0.572 22.753
```

```
> system.time(snowapr(c2,x,y,3,dyn=T,chunk=25))
  user  system elapsed
1.340 0.240 19.677
```

```
> system.time(snowapr(c2,x,y,3,dyn=T,chunk=50))
  user  system elapsed
0.652 0.128 19.692
```

啊！这才对。从这个有限的实验中不太清楚哪个分块大小最好，但上述所有大小都效果不错。

八进程 snow 集群怎么样？

```
> system.time(snowapr(c8,x,y,3,dyn=T,chunk=10))
  user  system elapsed
3.861 0.568 7.542
```

```
> system.time(snowapr(c8,x,y,3,dyn=T,chunk=15))
  user  system elapsed
2.592 0.284 6.828
```

```
> system.time(snowapr(c8,x,y,3,dyn=T,chunk=20))
  user  system elapsed
1.808 0.316 6.740
```

```
> system.time(snowapr(c8,x,y,3,dyn=T,chunk=25))
  user  system elapsed
1.452 0.232 7.082
```

这比串行版本大约快了五倍，非常不错。

当然，理论上我们可能希望获得八倍的加速，因为我们有八个进程，但开销阻止了这一点。

顺便说一句，在变量值中，素符号表示矩阵转置。如果我们在模型中包含常数项，如通常所做的那样，X 的第一列全是 1。

问题是，在每次调用 **lm()** 时，我们都在重复这部分计算。特别是，看看 \(X'X\) 这个量。对于我们使用的每组预测变量，我们都在为 X 的不同列集形成这个乘积。为什么不为所有 X 只做一次呢？

## 3.6 改进版本

例如，假设我们当前正在使用预测变量集 (2,3,4)。令 X 表示该集对应的 X 类似物。那么可以证明，X'X 等于后者 X'X 对应于第 3-5 行和第 3-5 列的 3x3 子矩阵。

因此，一次性计算 X'X，然后根据需要提取子矩阵是有意义的。

### 3.6.1 代码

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
x <- cbind(1,x)
xpx <- crossprod(x,x)
xpy <- crossprod(x,y)
p <- ncol(x) - 1
# generate matrix of predictor subsets
allcombs <- genallcombs(p,k)
ncombs <- length(allcombs)
clusterExport( cls , "do1pset1" )
clusterExport( cls , "linregadjr2" )
# set up task indices
tasks <- if ( !reverse )
  seq(1,ncombs,chunksize) else
  seq(ncombs,1,-chunksize)
if ( !dyn ) {
  out <- mclapply(tasks ,dochunk2,
    x,y,xpx,xpy,allcombs ,chunksize)
} else {
  out <- clusterApplyLB(cls ,tasks ,dochunk2,
    x,y,xpx,xpy,allcombs ,chunksize)
}
Reduce(rbind,out)
}
```

```
# generate all nonempty subsets of 1..p of size <= k;
# returns a list , one element per predictor set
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
  if (rc == 1) {
    Map(function(rownum) m[rownum,] ,1:nrow(m))
  } else Map(function(colnum) m[,colnum] ,1:ncol(m))
}
```

```
# process all the predictor sets in the chunk
# whose first index is psestart
dochunk2 <- function(psestart, x, y, xpx, xpy,
allcombs, chunksize) {
ncombs <- length(allcombs)
lasttask <- min(psestart+chunksize-1,ncombs)
t(apply(allcombs[psestart:lasttask], dolpset1,
x,y,xpx,xpy))
}
```

```
# find the adjusted R-squared values for the given
# predictor set index
dolpset1 <- function(oneset, x, y, xpx, xpy) {
ps <- c(1,oneset+1) # account for constant term
x1 <- x[,ps]
xpx1 <- xpx[ps,ps]
xpy1 <- xpy[ps]
ar2 <- linregadjr2(x1,y,xpx1,xpy1)
n0s <- ncol(x) - length(ps)
# form the report for this predictor set; need
# trailing 0s so as to form matrices of uniform
# numbers of rows, to use rbind() in snowappr()
c(ar2,oneset,rep(0,n0s))
}
```

```
# finds regression estimates "from scratch"
linregadjr2 <- function(x,y,xpx,xpy) {
bhat <- solve(xpx,xpy)
resids <- y - x %*% bhat
r2 <- 1 - sum(resids^2)/sum((y-mean(y))^2)
n <- nrow(x); p <- ncol(x) - 1
1 - (1-r2) * (n-1) / (n-p-1) # adj R2
}
```

```
# which predictor set seems best
snowtest1 <- function(cls,n,p,k,chunksize=1,
dyn=F,rvrs=F)
gendata(cls,n)
snowapr(cls,x,y,k,rvrs,dyn,chunksize)
}
```

```
gendata <- function(n,p) {
x <- matrix(rnorm(n*p),ncol=p)
y <- x%*%c(rep(0.5,p)) + rnorm(n)
}
```

### 3.6.2 代码分析

与之前的代码相比，只有少数几处更改：

- 如前所述，回归模型通常包含常数项，即模型中的 \(\beta_0\)
- 平均响应 = \(\beta_0 + \beta_1 \text{ 预测变量1} + \beta_2 \text{ 预测变量2} + ...\) (3.2)

为了适应这一点，回归的数学基础要求在 X 矩阵前预加一列 1。这是通过 snowapr1() 中的这一行完成的：

```
x <- cbind(1, x)
```

- 我们的预测变量集索引，例如上面的 (2,3,4)，然后必须在 do1pset() 中相应地移位，在新代码中现在命名为 do1pset1()。
- ps <- c(1,oneset+1) # 考虑常数项

- 请注意，使用了 R 的 crossprod() 函数。对矩阵 A 和 B 调用时，它计算 A'B。

- 函数 linregadjr2() 从数学定义计算调整后的 \(R^2\)。（此处无法使用 R 函数 lm.fit()，因为它无法利用我们已经计算好的 X'X 和 X'Y。）

### 3.6.3 计时

让我们在与之前为 snowapr() 使用的相同设置下运行 snowapr1()。同样，这是针对 n = 10000、p = 20 和 k = 3，所有设置均为 dyn = T、reverse = FALSE，在八节点 snow 集群上。

| 分块大小 | snowapr() | snowapr1() |
|---|---|---|
| 1 | 39.81 | 63.67 |
| 10 | 7.54 | 6.16 |
| 15 | 6.83 | 4.60 |
| 20 | 6.74 | 3.39 |
| 25 | 7.08 | 3.13 |

除了非分块情况下的奇怪增加外，还有显著改善。不仅如此：由于在 chunksize = 25 时时间似乎仍在下降，我尝试了一些更大的尺寸：

| 分块大小 | snowapr1() |
|---|---|
| 50 | 1.632 |
| 75 | 1.026 |
| 150 | 0.726 |
| 200 | 0.633 |
| 350 | 0.683 |
| 500 | 0.831 |

因此，预计算 \(X'X\) 和 \(X'Y\) 不仅有助于改善相应的早期时间，还能更好地利用分块。

读者可能会想知道是否值得并行化这些计算，即 \(X'X\) 和 \(X'Y\)。对于上面看到的问题规模，答案是否定的；串行计算这两个矩阵的时间已经相当小，因此开销会导致速度净损失。然而，在更大的问题上可能值得。

## 3.7 引入另一个工具：multicore

如在第 1.4.2 节中所述，**parallel** 包是由两个贡献的 R 包 **snow** 和 **multicore** 形成的。现在我们已经了解了前者的工作原理，让我们来看看后者。（请注意，就像我们一直使用 **snow** 作为“从 **snow** 改编的 **parallel** 包部分”的缩写一样，我们也将对 **multicore** 做同样的处理。）

正如名称所暗示，**multicore** 必须在多核机器上运行。此外，它仅限于 Unix 系列操作系统，尤其是 Linux 和



Macintosh的OS X。但使用这样的平台，你可能会发现multicore的性能优于snow。3

### 3.7.1 性能优势的来源

Unix类操作系统包含一个系统调用，即应用程序员可以作为服务调用的操作系统中的一个函数，名为fork()。这里的fork是指“岔路口的分叉”，而不是“刀叉中的叉子”。这个术语意图唤起的图像是一个进程分裂成两个。

multicore所做的就是调用操作系统的fork()。结果是，如果你在parallel包中调用multicore的某个函数，你的机器上现在会运行两个或更多R实例！假设你有一台四核机器，并在对multicore函数mclapply()的调用中将mc.cores设置为4。你现在会有五个R实例在运行——你原来的实例加上四个副本。（你可以通过运行操作系统的ps命令来检查这一点。）

原则上，这应该在当前计算中充分利用你的机器——四个子R进程在四个核心上运行。（父R进程处于休眠状态，等待四个子进程完成。）

一个绝对关键的点是，最初四个子R进程将是父进程的精确副本。它们将拥有你变量的相同值，状态为fork发生时。同样重要的是，最初四个子进程实际上是共享数据的，即访问内存中的相同物理位置。（注意“initially”一词；由工作进程对变量所做的任何更改都不会反映到管理进程或其他工作进程。）

要了解为什么这如此重要，请再次回想本章前面提到的“所有可能回归”示例，具体是3.6节中讨论的改进版本。这里的想法是通过仅确定一次xpx和xpy，并将它们发送到工作进程，来限制重复计算。

但后者可能是一个问题。将大对象发送到工作进程可能需要相当长的时间。事实上，将两个矩阵发送到工作进程会增加更多开销，因为如前所述的2.10节，snow包序列化通信。

但使用multicore时，不需要这样的操作。因为fork()创建原始R进程的精确共享副本，它们都已经拥有变量xpx和xpy！至少对于Linux，使用写时复制策略，即子进程在数据被写入之前在物理上共享数据。但在此应用中，变量不会改变，因此使用multicore应该是有益的。请注意，变量allcombs也可能获得同样的收益。

snow包也有一个基于fork()的选项，称为makeForkCluster()。因此，潜在地可以在snow中达到同样的性能优势，使用该函数而不是makeCluster()。如果你在多核平台上使用snow，应该考虑这个选项。

### 3.7.2 示例：使用multicore的所有可能回归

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


```
> d <- pdist(x,y)
> as.matrix(d)
     [,1]      [,2]
[1,] 1.414214 4.123106
[2,] 3.162278 2.236068
```

牢记这一点，请查看代码：

```
dists <-
  if (!dyn) { clusterApply(cls, ichunks,
                           dochunk,x,y)
  } else clusterApplyLB(cls, ichunks, dochunk,x,y)
  tmp <- Reduce(c, dists)
  new("pdist", dist = tmp, n = nrow(x), p = nrow(y))
}
```

列表 dists 将包含对各个分块调用 pdist() 的结果。每个结果都将是 pdist 类的对象。我们需要基本上将它们拆开，合并距离槽，然后形成一个新的 pdist 类对象。

由于 pdist 对象中的 dist 槽本身就包含逐行距离，我们可以直接使用标准 R 连接函数 c() 来进行合并。然后我们使用 new() 为最终结果创建一个大的 pdist 对象。

如果我们只想要距离矩阵本身，可以将 as.matrix() 作为 dochunk() 的最后一步应用，并在 snowpdist() 中不调用 new()。

### 3.9.2 计时

与之前一样，这里不会尝试对代码效率进行一般性研究，但下面是在 2 核和 4 核上的一些示例计时。

```
> genxy
function (n, k)
{
x <<- matrix(runif(n * k), ncol = k)
y <<- matrix(runif(n * k), ncol = k)
}
> genxy(15000,20)
> system.time(pdist(x,y))
user system elapsed
40.459 6.144 46.885
> system.time(snowdist(c2,x,y,chunk=500))
user system elapsed
15.189 3.156 46.520
> system.time(snowdist(c4,x,y,chunk=500))
user system elapsed
15.749 3.620 34.537
```

2 节点集群未能实现加速。4 节点系统更快，但加速比仅约为 1.36，而非理论值 4.0。

开销似乎在这里影响很大，因此研究了一个更大的问题，使用 50 个变量而非 20 个，并使用多达 8 个核心进行计算：

```
> genxy(15000, 50)
> system.time(pdist(x,y))
user system elapsed
88.925 5.597 94.901
> system.time(snowdist(c2,x,y,chunk=500))
user system elapsed
16.973 3.832 77.563
> system.time(snowdist(c4,x,y,chunk=500))
user system elapsed
17.069 3.800 49.824
> system.time(snowdist(c8,x,y,chunk=500))
user system elapsed
15.537 3.360 32.098
```

在这里，即使只使用两个节点也带来了改进，集群大小为 4 和 8 时显示了进一步的加速。

## 3.10 foreach 包

另一个用于并行化循环的流行 R 工具是 foreach 包，可从 CRAN 贡献代码仓库获得。实际上，foreach 更明确地面向循环场景，从其名称即可看出，它让人联想到 for 循环。

该包要求用户像串行代码一样设置 **for** 循环，但随后使用 **foreach()** 函数而非 **for()**。还需要做一个小改动，添加一个运算符 **%dopar%**，但这正是用户并行化其串行代码所需做的全部工作。

因此，**foreach** 具有非常吸引人的简洁性。然而，在某些情况下，这种简洁性可能会掩盖实现加速的重大机会，这将在下一节的示例中体现。

### 3.10.1 示例：相互外链问题

下面是针对相互外链问题的 foreach 代码。

```
mutoutfe <- function(links) {
  require(foreach)
  nr <- nrow(links)
  nc <- ncol(links)
  tot = 0
  foreach (i = 1:(nr-1)) %dopar% {
    for (j in (i+1):nr) {
      for (k in 1:nc)
        tot <- tot + links[i,k] * links[j,k]
    }
  }
  tot / nr
}
```

```
simfe <- function(nr, nc, ncores) {
  require(doMC)  # loads 'parallel' too
  cls <- makeCluster(ncores)
  registerMC(cores=ncores)
  nrows <- matrix(sample(0:1,(nr*nc),replace=TRUE),
                  nrow=nr)
  print(system.time(mutoutfe(links)))
}
```

上面的函数 **mutoutfe()** 是第 1 章中串行算法的改编：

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
    tot / nr
  }
}
```

带有索引 `i` 的原始 `for` 循环现已被 `foreach` 和 `%dopar%` 取代：

```
foreach(i = 1:(nr-1)) %dopar% {
```

用户还需要指定运行平台，即 `foreach` 术语中的 `backend`。这可以是 `snow`、`multicore` 或各种其他并行软件系统。这就是上面提到的灵活性——可以在不同平台上使用相同的代码。

要了解其工作原理，下面是一个对上述代码进行速度测试的函数：

```
simfe <- function(nr, nc, ncores) {
    require(doMC)
    registerDoMC(cores=ncores)
    links <- matrix(sample(0:1, (nr*nc), replace=TRUE),
                    nrow=nr)
    print(system.time(mutoutfe(links)))
}
```

这里我们选择使用 `multicore` 后端。包 `doMC` 就是为此目的而设计的。我们调用 `registerDoMC()` 来设置使用所需核心数调用 `multicore`，然后当 `mutoutfe()` 中的 `foreach` 运行时，它会使用该 `multicore` 平台。

让我们看看它的效果如何：

```
> simfe(500,500,2)
user system elapsed
17.392 0.036 17.663
> simfe(500,500,4)
user system elapsed
52.900 0.176 13.578
> simfe(500,500,8)
user system elapsed
62.488 0.352 7.408
```

### 3.10.2 使用 foreach 时的注意事项

如前所述，**foreach** 的一个强大吸引力在于，（对于 embarrassingly parallel 问题）我们可以通过仅更改串行代码中的一行来并行化它。我们只需将

```
for (i in irange)
```

替换为

```
foreach (i in irange) %dopar%
```

然而，在某些情况下，这种简洁性可能非常具有欺骗性。

例如，**foreach** 在相关外线问题上的上述计时初看良好；使用的核心越多，运行时间越短。但这里有件事应该让我们担忧：我们一次检查一行，即一次一个 i 值，因此没有利用 R 快速矩阵乘法能力，这在 1.4.5 节曾给我们带来显著的速度提升。

事实上，这里的 **snow** 版本利用了矩阵乘法，速度快得多：

```
> simsnow
function(nr, nc, ncores) {
require(parallel)
links <<- matrix(sample(0:1,(nr*nc),replace=TRUE),
nrow=nr)
nrow <- nr
cls <- makeCluster(ncores)
print(system.time(mutoutpar(cls)))
}
> simsnow(500,500,2)
user system elapsed
0.272 0.076 11.266
> simsnow(500,500,4)
user system elapsed
0.304 0.036 6.008
> simsnow(500,500,8)
user system elapsed
0.348 0.040 3.407
```

另一个例子是 3.9 节中我们的并行距离计算。实际上，你可以看到这是一种常见场景，每当有一个 R 函数在处理分块而非单个实体（如矩阵行）时效率最高时，就会出现这种情况。

解决方案当然很简单。我们只需将分块和矩阵乘法融入 foreach 版本，然后让 i 相应地遍历分块。但故事的真正寓意是，天真地使用 foreach() 可能会掩盖真正的加速机会；我们不应轻率地认为仅通过并行化代码就实现了所有可能的加速。

这当然也适用于 snow 和其他并行化包，但同样，在 foreach() 的情况下我们应特别小心，避免认为仅因为使用了该包，问题就容易并行化。

## 3.11 步长

在并行循环计算的讨论中，经常会看到 stride 一词，它指的是连续内存访问之间的地址间距。假设我们有一个具有 m 行和 n 列的矩阵。考虑一下对某一列元素求和的影响。如果我们的存储使用列序，则访问在内存中相隔一个字，即步长为 1。另一方面，如果我们使用行序，则步长为 n。

这是内存银行结构（2.5.1.1 节）中的一个问题。通常使用低位交叉，意味着连续的字存储在连续的银行中。如果我们有 4 个银行，即交叉因子为 4，则第一个字将存储在 Bank 0，接下来的三个存储在 Bank 1、2 和 3，然后下一个存储在 Bank 0，以此类推，循环往复。

问题是避免银行冲突。例如，如果步长为 1，我们可能同时让所有银行都忙碌，这是我们所能期望的最佳情况。另一方面，假设步长为 4。这将是灾难性的，因为所有访问都将访问同一个银行，破坏我们并行操作的机会。

尽管我们使用 R 或 C 等高级语言编写代码，但牢记我们设计的算法将隐含什么样的步长很重要。我们可能不知道代码将在其上运行的机器的银行交叉因子，但至少应牢记此类问题。在 GPU 编程中，真正最大化速度可能取决于此。




## 3.12 另一种调度方法：随机任务排列

在事先对迭代时间一无所知的情况下，另一种可能性是在计算开始前随机化迭代顺序。

例如，请参考第 3.4.2 节中的代码：

```
tasks <- if (!reverse) seq(1,ncombs ,chunk ) else
         seq(ncombs,1,-chunk)
nt <- length(tasks)
randperm <- sample(1:nt,nt ,replace=F)
tasks <- tasks[randperm]
if (!dyn) {
  out <- clusterApply(cls ,tasks ,dochunk ,x,y,
                      allcombs ,chunk)
} else {
  out <- clusterApplyLB(cls ,tasks ,dochunk ,x,y,
                        allcombs ,chunk)
}
```

### 3.12.1 数学原理

如果你对数学不感兴趣，本小节可以轻松跳过，但对于继续阅读的人来说，它可能会提供一些见解。

假设我们有 n 次迭代，耗时分别为 t1,...,tn，由 p 个进程在静态调度下处理。令 pi 表示 (1,...,n) 的一个随机排列，并设

```
$T_i = t_{\pi(i)}, i = 1,..n$ (3.4)
```

因此 $T_i$ 是随机排列后的 $t_i$，因而具有随机性。

然后我们的第 $i$ 个进程处理从 $\pi_s$ 到 $\pi_e$ 的迭代，其中

```
$s = (i-1)c + 1$ (3.5)
```

以及

$e = ic$

与 c 为分块大小：

$c = n/p$

（假设 n 可以被 p 整除）。

令 \(\mu\) 和 \(\sigma^2\) 表示 \(t_i\) 的均值和方差：

\(\mu = \frac{1}{n} \sum_{i=1}^n t_i\)

\(\sigma^2 = \frac{1}{n} \sum_{i=1}^n (t_i - \mu)^2\)

请注意，这些并非某个假设总体分布的均值和方差。对 \(t_i$ 并未假设任何概率模型；事实上，它们甚至未被假设为随机。因此，\(\mu\) 和 \(\sigma^2$ 仅仅是数字集合 \(t_1, ..., t_n$ 的均值和方差。

然后 \(T_s, ..., T_c$ 构成从 \(t_1, ..., t_n$ 中抽取的简单随机样本（即不放回抽样）。根据有限总体抽样理论，第 \(i\) 个进程的总计算时间 \(U_i$ 的均值为

\(c\mu\)

方差为

\((1-f)c\sigma^2\)

其中 f = c/n。

\(U_i$ 的变异系数，即其标准差除以均值，则为

\(\frac{\sqrt{(1-f)c\sigma^2}}{c\mu} \to 0 \text{ as } c \to \infty\)

使用标准分析方法，例如切比雪夫不等式，我们知道变异系数很小的随机变量本质上是常数。由于 c = n/p，当 n 很大时，T_i 本质上是常数。（这里要么假设 p 固定，要么 p/n -> 0。）换句话说，随机方法在渐进意义上实现了完全负载均衡。

与此同时，随机方法涉及最小可能的调度开销：工作进程仅与管理进程通信两次，一次接收数据，一次返回结果。换句话说，随机方法在理论上是渐进最优的。

### 3.12.2 随机方法与其他方法在实践中的对比

随机方法背后的直觉是，在大型问题中，线程间处理时间的方差应该很小。这意味着良好的负载均衡。

作者的模拟结果表明，随机方法通常表现相当不错。然而，并行处理世界中并不存在“银弹”。请注意以下几点：

- 通过随机化迭代顺序，可能会丢失一些引用局部性，从而导致缓存和/或虚拟内存性能不佳。这可以通过随机化分块而不是单个迭代来缓解。

- 在前一节的记法中，随机方法的理论依据基于随机变量 T_i 的方差。然而，负载均衡涉及这些随机变量的最大值（例如通过最大值减最小值的量），而不是它们的方差。对于固定的 n/p 和增加的 p，这可能导致性能不佳，因为某个进程处理其分块花费很长时间的机会会增加。

相当典型的情况是，要么 (a) 已知迭代时间是单调的，要么 (b) 运行任务队列的开销相对于任务时间来说很小。在这种情况下，随机方法可能不会带来改进。然而，这是值得放在你的循环调度工具箱中的东西。

## 3.13 调试 snow 和 multicore 代码

一般来说，调试任何代码都很难，但调试并行代码更加困难。就像杂耍演员一样，我们必须擅长同时观察许多事情！

更糟的是，无法直接使用调试工具，例如 R 内置的 debug() 和 browser() 函数。这是因为我们的工作进程代码并未在终端/窗口环境中运行。出于同样的原因，即使是 print() 调用也无法工作。

那么，让我们看看能做什么。

### 3.13.1 在 snow 中调试

仍然可以以一种“技巧性”的方式使用 browser()，下面将进行介绍。由于这种方法有点笨拙，请注意，如果你使用的是类 Unix 系统（Mac/Linux/Cygwin 等），我 partools 包中的 dbs() 函数（第 3.5 节）会为你自动化整个过程！在这种情况下，你可以高兴地忽略以下内容。

以下是该过程的概要，以 2 个工作进程的集群为例：

- 我们在工作进程要执行的代码中插入 browser() 调用。
- 设置集群时，我们在调用 makeCluster() 时设置 manual=T。
- 该调用将创建集群，然后打印一条消息，告知我们管理进程可用的 IP 地址和端口。
- 在屏幕上的另外 2 个窗口中，我们启动 R，并带有一个选项以监听来自给定 IP 地址的管理进程的命令。
- 在每个工作进程窗口中，我们指示工作进程执行管理进程发送的命令。
- 在管理进程窗口中，我们调用要由管理进程执行的代码。该代码将包括对 clusterApply() 或其他 snow 服务的调用。这会导致工作进程开始运行我们的应用程序！
- 工作进程将遇到 browser() 调用，然后我们可以像往常一样在两个窗口中进行调试。

### 3.13.2 在 multicore 中调试

不幸的是，上述方案不适用于 multicore。

解决无法使用 **print()** 的一个方法是使用 **cat()** 并打印到文件。假设我们想确认某个变量 **x** 的值为 8，如果我们的代码运行正确，我们相信它应该是 8。（我称之为确认原则，调试中的一条基本规则：逐步执行代码，检查各个点上的变量是否具有我们认为它们应该具有的值。最终我们会遇到一个无法确认的地方，这为我们提供了关于错误大致位置的重要线索。）我们可以插入如下代码

```
cat("x is ",x,"\n",file="dbg")
```

如果接下来想检查变量 **y**，我们插入如下代码

```
cat("y is ",y,"\n",file="dbg",append=T)
```

请注意 **append** 参数。然后我们可以从另一个窗口检查文件 **dbg**。

这的一个主要缺点是，来自不同工作进程的所有调试输出都会混在一起！即使为每个工作进程打印一个 ID 号，这也难以阅读。这也可以通过 **partools** 包中的函数 **dbsmsg()** 来解决，该函数让不同的工作进程写入不同的文件；该函数与平台无关。

# 第 4 章

# 共享内存范式：通过 R 的温和介绍

共享内存范式（在硬件意义上）的熟悉模型是多核机器。多个并行进程通过访问它们在一台机器中共有的内存（RAM）单元相互通信。这与消息传递硬件形成对比，后者有若干独立的机器，进程通过连接机器的网络进行通信。

许多并行处理社区的人认为共享内存编程是各种可用范式中最清晰的一种。由于编程开发时间通常与程序运行时间同样重要，共享内存范式清晰简洁的形式可能是一大优势。

另一种共享内存硬件是加速器芯片，尤其是图形处理单元（GPU）。在这里，可以使用计算机的显卡不仅用于图形，还用于非图形特定操作的快速并行计算，例如矩阵乘法。

共享内存编程将在三个章节中介绍。本章将介绍该主题的概述，并使用 R 包 Rdsm 进行说明。虽然要从共享内存中获得最大优势，应该使用 C/C++ 编程，但 Rdsm 使人们能够实现共享



R 级别的内存并行性，其编程难度远低于 C/C++。

1 情况类似于著名的消息传递包 MPI；要真正发挥 MPI 的威力，应该使用 C/C++ 编写，但使用 Rmpi（MPI 的一个接口，第 8 章）在 R 中编写要容易得多，并且通常“足够快”（第 1.1.1 节）。此外，Rdsm 表明，对于某些应用程序，共享内存编程的运行速度可显著快于 R 的其他并行包。

除了 Rdsm 作为 R 并行包的直接价值外，它在本章中还对我们有用，可作为共享内存编程的温和入门。R 在数据和统计操作方面承担了繁重工作这一事实意味着，我们可以专注于学习共享内存编码，而且比从 C/C++ 开始更加清晰。

本章之后的章节将讨论 C/C++ 中的共享内存编程，该系列的第三个章节将讨论 GPU 编程。

## 4.1 那么，究竟共享什么？

共享内存一词意味着所有处理器共享一个公共内存地址空间。让我们看看这到底意味着什么。

### 4.1.1 全局变量

本书不会涉及机器语言，但一个简短的示例会有所帮助。处理器通常包含多个寄存器，它们类似于内存单元，但位于处理器内部。在 Intel 处理器中，一个寄存器名为 RAX。2 请注意，在多核机器上，每个核心都有自己的寄存器，因此例如每个核心都有自己独立的名为 RAX 的寄存器。

回顾第 2.5.1.1 节，编程多核机器的标准方法是设置线程。这些是同一程序的多个同时运行的实例，其关键特征是它们共享内存。要了解这意味着什么，假设所有核心都在运行我们程序的线程，而后者包含以下 Intel 机器语言指令

```
movl 200, %eax
```

该指令将内存位置 200 的内容复制到核心的 RAX 寄存器中。

在继续之前，值得提出一个问题：“这个 200 从哪里来？”在我们的高级语言源代码中，假设是 C，我们可能有一个名为 z 的变量。C 编译器会决定将 z 存储在哪个内存地址，假设是 200，并可能将我们访问 z 的一行 C 代码翻译成上述机器指令。

同样的原理也适用于带有虚拟机的解释型语言，如 R。如果我们在 R 代码中有一个变量 w，R 解释器会为其选择一个内存位置，最终我们将执行类似上述的机器指令。

那么，当该机器指令执行时会发生什么？请记住，只有一个内存位置 200，由所有核心共享，但每个核心都有自己独立的寄存器集。如果核心 1 和核心 4 碰巧在大约同一时间执行这条相同的指令，那么在上述示例中，内存位置 200 的内容将被复制到核心 1 的 RAX 和核心 4 的 RAX 中。

应该提到的一个技术问题是，当今大多数机器都使用虚拟寻址，如第 2 章所述。位置 200 在执行期间实际上由硬件映射到不同的地址，假设是 5208。但是，由于在我们的示例中，核心运行的是同一程序的线程，虚拟地址 200 将映射到所有核心的同一位置 5208。因此，无论是讨论虚拟地址还是物理地址，关键点是所有核心都在访问同一个实际内存单元。

### 4.1.2 局部变量：栈结构

这里的一个细微之处是，在提及共享变量时，我们通常指的是全局变量，而不是在函数内声明的局部变量。局部变量也存储在共享内存中，但它们通常位于栈中，栈是分配给线程的内存区域，每个线程都有单独的栈。

在大多数机器上，栈中的项目通过名为栈指针的寄存器引用，我们将其称为 SP。惯例是栈向内存地址 0 方向增长，因此在 64 位（即 8 字节）机器上将栈扩展一个字是通过从 SP 减去 8 来完成的。

为了说明这一点，请考虑以下代码

```
f <- function(x) {
  ...
  y <- 2
  z <- x + y
  ...
}
```

```
g <- function() {
  t <- 3
  v <- 6
  w <- f(v)
  u <- w + 1
}
```

当线程从 g() 内部执行调用 f(v) 时会发生什么？内部 R 代码（或在 C/C++ 的情况下是编译后的机器代码）将从 SP 减去 8，然后将 6 写入（新扩展的）栈顶，即当前由 SP 指向的字。然后，为了开始执行 f()，代码将执行两件事：(a) 它将再次将 SP 减去 8，并将调用后的代码地址写入栈，在此例中为代码 u <- w + 1（以便稍后知道返回哪里）。(b) 它将跳转到存储 f() 的内存区域，从而开始执行该函数。内部 R 代码随后将再次通过从 SP 减去 8 为 y 在栈上腾出空间，当执行 y <- 2 时，2 将被写入栈中 y 的位置。任何使用 x 的代码都能够从栈中获取它，因为它之前已被放置在那里。

上述信息总体上很有用，书中稍后将再次讨论，但就我们当前的目的而言，要点如下：由于每个核心都有单独的栈指针，各个线程的栈将位于不同的内存区域。因此，我的面向 R 的线程包 Rdsm（即将介绍）的设计目的是使局部变量 y 在每个线程中都有单独的独立实例化。相比之下，Rdsm 共享变量只有一个实例化，可由所有线程读取和写入，如我们将看到的。

顺便说一句，还要注意当函数 f() 执行完毕并返回时会发生什么。内部代码将通过将 SP 移回在将 6 和 2 写入栈之前的位置来清理栈。SP 现在将指向一个包含步骤 (a) 中记录的地址的字，代码将跳转到该地址，即执行 u <- w + 1，这正是我们想要的。因此，g() 恢复执行，其自身的局部变量（如 t）仍然可用，因为它们仍在栈上，从 g() 本身被调用时起就一直如此。

### 4.1.3 非共享内存系统

在非共享内存系统中，例如我们正在运行 Rmpi 或 snow 的工作站网络，每个工作站都有自己的内存，并且每个工作站都有自己的位置 200，与其他工作站内存中的位置 200 完全独立。不过请注意，每个工作站可能运行多核硬件，在这种情况下我们拥有一个混合系统。

还要注意，我们仍然可以在多核机器上运行消息传递软件，如 Rmpi 和 snow（事实上，在早期章节中确实如此）。但在这种情况下，我们只是没有利用共享内存。例如，如果我们使用 Rmpi，那么我们的几个进程将不是线程，虚拟位置 200 可能在一个核心上映射到 5208，而在另一个核心上映射到 28888。

## 4.2 共享内存代码的清晰性

许多并行处理社区的人认为共享内存编程世界观是并行编程最清晰的形式之一。让我们看看为什么。

例如，假设我们希望将 x 复制到 y。在 Rmpi 等消息传递环境中，x 和 y 可能分别位于网络节点 2 和 5 的进程中。程序员可能会编写在进程 2 上运行的代码，如 mpi.send(Robj(x, tag=0, dest=5) # send to worker 5

并编写代码

3请回顾，我们使用 snow 来指代 R 的并行包中最初名为 snow 的包的部分。

4您可能记得，如果我们使用 makeForkCluster() 创建 snow 集群：我们的全局变量最初在工作进程之间共享，但工作进程对全局变量所做的更改不会共享。

5参见 Chandra, Rohit. (2001), Parallel Programming in OpenMP. Kluwer, pp.10ff（尤其是表 1.1）；以及 Hosseini, Matthias et al (2003), Experiences Using OpenMP Hardware Transactional Memory Software DSM on a PC Cluster, in OpenMP Shared Memory Parallel Programming: International Workshop on OpenMP Applications and Tools, Michael Voss (ed.), Springer, p.216。





# receive from worker 2
y <- mpi.recv.Robj(tag=0,source=2)
```

to run on process 5. By contrast, in a shared-memory environment, the variables x and y would be shared, and the programmer would merely write y <- x

What a difference! Now that x and y are shared by the processes, we can access them directly, making our code vastly simpler.

Note carefully that we are talking about human efficiency here, not machine efficiency. Use of shared memory can greatly simplify our code, with far less clutter, so that we can write and debug our program much faster than we could in a message-passing environment. That doesn't necessarily mean our program itself has faster execution speed. We may have cache performance issues, for instance; we'll return to this point later.

It will turn out, though, that Rdsm can indeed enjoy a speed advantage over other parallel R packages for some applications. We'll return to this issue in Section 4.5.

## 4.3 High-Level Introduction to Shared-Memory Programming: Rdsm Package

Though one sometimes needs to write directly in C/C++ in order to truly maximize speed, it is highly desirable to stay within R whenever possible, in order to leverage R's powerful data manipulation and statistical operations. This is the philosophy underlying R packages such as Rmpi and snow.

However, those are message-passing approaches, and as mentioned above, the inherent simplicity of the shared-memory programming paradigm makes it highly desirable to get the best of both worlds—working in shared memory but writing in R. At the time of this writing, my package Rdsm is the only such package. You can download it from the R contributed package repository, CRAN.

R itself is not threaded (or more accurately, R does not make threading available at the R programming level). But Rdsm brings threads programming to R. And as noted earlier, in addition to Rdsm's direct value as a parallel package for R, it is also useful for us here in this chapter as a gentle introduction to shared-memory programming.

### 4.3.1 Use of Shared Memory

As with snow and Rmpi, in Rdsm each process is a separate, independent instantiation of R. However, the difference is that with Rdsm, the processes must run on the same machine, and they share variables, in fact doing so via physical shared memory.

Modern operating systems allow the programmer to request that a chunk of memory be made available on a shared basis by any process that holds a certain code, a key. The bigmemory package in R's CRAN code repository enables this for R programmers, and Rdsm builds on this.6

Ironically, the shared-memory package Rdsm also uses the message-passing software snow for some infrastructure. Specifically, the Rdsm programmer makes a certain call to set up each shared variable, and snow is used to distribute the associated keys to the Rdsm threads, thus enabling the threads to share variables!

The shared variables must take the form of matrices, a bigmemory constraint. Of course, one can still have a shared scalar, as a 1 x 1 matrix. A shared matrix will have the class "big.matrix".

Note that one must use brackets in referencing the shared matrices. For instance, to print the shared matrix m, write

```
print (m[ , ])
```

rather than

```
print (m)
```

The latter just prints out the location of the shared memory object.

## 4.4 Example: Matrix Multiplication

The standard "Hello World" example of the parallel processing community is matrix multiplication. Here is the Rdsm code, along with a small test.

6Though Rdsm is intended to run on shared-memory machines, bigmemory also enables shared variables with storage in shared disk files. Thus potentially, Rdsm could also be used to run the shared-memory world view on a distributed system, e.g. clusters, provided that a shared file system of a sort exists, such as the Network File System (NFS). Thus as of this writing, Rdsm offers this only as an experimental feature.

### 4.4.1 The Code

```
# matrix multiplication; the product u %*% v is
# computed on the snow cluster cls , and written
# in-place in w; w is a big.matrix object
mmultthread <- function(u,v,w) {
  require(parallel)
  # determine which rows this thread will handle
  myidxs <-
    splitIndices(nrow(u),
                 myinfo$nwrks)[[myinfo$id]]
  # compute this thread 's portion of the product
  w[myidxs,] <- u[myidxs,] %*% v
  0 # don 't do expensive return of result
}
```

```
# test on snow cluster cls
test <- function(cls) {
  # init Rdsm
  mgrinit(cls)
  # set up shared variables a,b,c,
  mgrmakavar(cls ,"a",6,2)
  mgrmakavar(cls ,"b",2,6)
  mgrmakavar(cls ,"c",6,6)
  # fill in some test data
  a[,] <- 1:12
  b[,] <- rep(1,12)
  # give the threads the function to be run
  clusterExport(cls ,"mmultthread")
  # run it
  clusterEvalQ(cls ,mmultthread(a,b,c))
  print(c[,]) # not print(c)!
}
```

Here is a test run:

```
> library(parallel)
> c2 <- makeCluster(2) # 2 threads
> test(c2)
     [,1] [,2] [,3] [,4] [,5] [,6]
[1,]    8    8    8    8    8    8
[2,]   10   10   10   10   10   10
[3, ] 12 12 12 12 12 12
[4, ] 14 14 14 14 14 14
[5, ] 16 16 16 16 16 16
[6, ] 18 18 18 18 18 18
```

Here we first set up a two-node snow cluster c2. Remember, with snow, clusters are not necessarily physical clusters, and can be multicore machines. For Rdsm the latter is the case.

The code test() is run as the snow manager. It creates shared variables, then launches the Rdsm threads via snow's clusterEvalQ().

### 4.4.2 Analysis

The setup phase in Rdsm here involves the following.

First, Rdsm's mgrinit() is called to initialize the Rdsm system, after which we use the Rdsm function mgrmakearray() to create three matrices in shared memory, a, b and c (a and b could have been simple R globals, rather than Rdsm arrays). This action will distribute the necessary keys and the sizes of the shared objects to the snow worker nodes, i.e., the Rdsm threads.

Then snow's clusterEvalQ() is used to launch the threads. This function is the analog of R's evalq(), but it is run on the worker nodes, using their environments. On a quadcore machine running four Rdsm threads, for example, the above call

```
clusterEvalQ(cls , mmultthread(a,b,c))
```

will cause

```
mmultthread(a,b,c)
```

to run on all threads at once (though it probably won't be the case that all threads are running the same line of code simultaneously). Note that we first needed to ship the function mmultthread() itself to the threads, again because clusterEvalQ() runs our specified command in the context of the environments at the threads.

It is crucial to keep in mind the sharing, e.g. of c[,]. The manager acquires the key for a chunk of memory containing this variable and shares it with the workers, via mgrmakearray(). The workers write to that memory, and due to sharing—remember, sharing means they are all accessing the same physical memory locations—the manager can then read it and print out c[,].

### 4.4.3 The Code

Now, how does mmultthread() work? The basic idea is break the rows of the argument matrix u into chunks, and have each thread work on one chunk.7 Say there are 1000 rows, and we have a quadcore machine (on which we've set up a four-node snow cluster). Thread 1 would handle rows 1-250, thread 2 would work on rows 251-500 and so on.

The chunks are assigned in the code

```
myidxs <-
splitIndices(nrow(u), myinfo$nwrkrs)[[myinfo$id]]
```

calling the snow function splitIndices(). For example, the value of myidxs at thread 2 will be 251:500. The built-in Rdsm variable myinfo is an R list containing nwrkrs, the total number of threads, and id, the ID number of the thread executing the above displayed line. On thread 2 in our example here, those numbers will be 4 and 2, respectively.

The reader should note the “me, my” point of view that is key to threads programming. Remember, each of the threads is (more or less) simultaneously executing mmultthread(). So, the code in that function must be written from the point of view of a particular thread. That’s why we put the “my” in the variable name myidxs. We’re writing the code from the anthropomorphic view of imagining ourselves as a particular thread executing the code. That thread is “me,” and so the row indices are “my” indices, hence the name myidxs.

Each thread multiplies v by the thread’s own chunk of u, placing the result in the corresponding chunk of w:

```
w[myidxs,] <- u[myidxs,] %*% v[,]
```

As noted in Section 4.2, unlike a message-passing approach, here we have no shipping of objects back and forth among threads; the objects are “already there,” in shared memory, and we access them simply and directly.

Note in particular that the product matrix w is NOT part of the return value of the function. Instead, it is simply there in the matrix that the manager specified for w in the call to mmultthread(), in this case c. Hence in the code

```
clusterEvalQ(cls , mmultthread(a,b,c))
print(c[,])
```

7Some parallel algorithms partition both u and v. See Chapter 12.





### 4.4.4 深入了解我们数据的共享特性

如前所述，矩阵 **w** 不会返回给调用者。相反，它直接作为共享变量，可供持有该变量密钥的各方使用。

让我们通过调试器运行测试代码，更仔细地看一下：

```
> debug(test)
> test(c2)
debugging in: test(c2)
...
debug at MM.tex#16: mgrmakevar(cls , "c", 6, 6)
Browse[2]> n
debug at MM.tex#17: a[ , ] <- 1:12
Browse[2]> print(c)
An object of class "big.matrix"
Slot "address":
<pointer: 0x105804ce0>
```

如前所述，**Rdsm** 变量是 "big.matrix" 对象，一种 R S4 类。我们上面看到，"big.matrix" 类主要由一个内存地址（本例中为 0x105804ce0，即实际共享矩阵的位置）及其相关信息（如行数和列数）组成。8 让我们看看谁访问该内存地址：

由管理器执行的行 clusterEvalQ(cls, mmulthread(a, b, c)) 命令每个工作线程执行 mmulthread(a, b, c)

当他们这样做时，调用中的变量 **c** 将在 **mmulthread()** 中成为 **w**，因此对 **w** 的引用将再次通过同一个地址，即 0x105804ce0。

8 精通 C 等语言的读者可能对该地址的实际使用方式感兴趣。基本上，在 R 中，数组访问操作本身就是函数，例如内置函数 "["。因此，它们可以被重载，如同 C++ 中的操作一样。在 **Rdsm** 中，"["、 "[["、 "$" 和 "@" 运算符被重载，例如 w[2,5] 指向共享内存访问。在 **bigmemory** 编写期间独立开发的早期版本 **Rdsm** 采用了相同的方法。

由此可见，所有线程确实都在共享这个矩阵，管理器也是如此，因为它们都在访问内存中的这个位置。例如，如果这些实体中的任何一个向该共享对象写入数据，其他实体都会看到新值。

旁注：传统上，R 是一种函数式语言，（大部分）没有副作用。为了解释这个概念，考虑函数调用 f(x)。f(x) 对 x 所做的任何更改都不会更改调用者中 x 的值。如果它能更改，这将是调用的副作用，在 C/C++ 等语言中很常见，但在 R 中不常见。如果我们确实希望 x 在调用者中发生更改，我们必须让 f() 返回 x 的更改后的值，然后在调用者中重新赋值，例如：

```
x <- f(x)
```

如上所述，bigmemory 包（以及因此的 Rdsm）确实会产生副作用。9

R 从未完全没有副作用，例如由于使用 <<- 运算符，且例外数量在增加。bigmemory 和 data.table 包就是例子，R 的新引用类也是。允许副作用的动机是避免在只更改大对象的一个小组件时进行昂贵的复制。这对于我们的并行处理上下文尤其重要；如前所述，不必要的大对象复制会削弱并行程序的速度。

Rdsm 包包含将密钥保存到文件，然后从同一机器上的另一个 R 调用中加载它的说明。后者随后也将能够访问该共享变量。例如，有人可能会编写一个 Web 爬虫应用程序，收集 Web 数据并将其存储在共享成员中，同时通过单独的 R 进程交互式地监控它。

### 4.4.5 计时比较

我们这里不会进行广泛的计时实验，但让我们检查一下代码是否确实提供了加速：

```
> n <- 5000
> m <- matrix(runif(n^2), ncol=n)
> system.time(m %*% m)
   user  system elapsed
345.077   0.220  346.356
> cls <- makeCluster(4)
> mgrinit (cls)
> mgrmakevar(cls , "msh", n,n)
> mgrmakevar(cls , "msh2", n,n)
> msh[ , ] <- m
> clusterExport(cls , "mmulthread" )
> system.time(clusterEvalQ(cls ,
mmulthread(msh,msh,msh2))) ,
user system elapsed
0.004   0.000  91.863
```

因此，核心数量增加四倍带来了近四倍的速度提升，非常好。

### 4.4.6 利用 R

如前所述，如果可能避免使用 C/C++ 的一个好理由是能够利用 R 强大的内置操作。在此示例中，我们利用了 R 的内置矩阵乘法功能，以及其提取矩阵子集的能力。

这是一种常见策略。要解决大问题，我们将其分解为同类型的较小问题，将 R 的工具应用于这些小问题，然后以某种方式组合以获得最终结果。这当然是一种通用的并行处理设计模式，不仅适用于 R，但不同之处在于这里我们需要找到合适的 R 工具。R 是一种解释型语言，因此倾向于运行缓慢，但其基本操作通常使用用 C 编写的函数（运行速度快）。矩阵乘法就是这样的操作，因此我们的方法确实效果良好。

## 4.5 共享内存可带来性能优势

除了共享内存代码倾向于更清晰、更简洁之外，在许多应用中，我们还可以获得显著的性能提升。消息传递系统定义上会进行大量数据复制，有时是非常大量的数据，这通常是不必要的。使用共享内存，我们可以直接读写所需的数据，如前面所见。

不过，请注意，共享内存访问可能涉及隐藏的数据复制。每个缓存一致性事务（第 2.5.1.1 节）都涉及数据复制，如果此类事务频繁发生，总量可能会很大。确实，其中一些复制可能是不必要的，例如当缓存块被加载但之后很少使用时。因此，共享内存编程不一定是“赢家”，但下面将清楚，对于某些应用，相对于 snow、multicore、foreach 甚至 Rmpi 等其他 R 并行包，它可能快得多。

要了解原因，以下是使用 snow 包的 mmulthread() 版本：

```
snowmmul <- function(cls ,u,v) {
 require(parallel)
 idxs <- splitIndices(nrow(u) ,length(cls))
 mmulchunk <-
 function(idxchunk) u[idxchunk ,] %% v
 res <- clusterApply(cls ,idxs ,mmulchunk)
 Reduce(rbind,res)
}
```

此测试代码使用了：

```
testcmp <- function(cls ,n) {
 require(Rdsm)
 require(parallel)
mgrinit(cls)
mgrmakevar(cls ,"a",n,n)
mgrmakevar(cls ,"c",n,n)
amat <- matrix(runif(n^2),ncol=n)
a[,] <- amat
clusterExport(cls ,"mmulthread")
print(system.time(clusterEvalQ(cls ,
 mmulthread(a,a,c))))
print(system.time(cmat <-
 snowmmul(cls ,amat,amat)))
}
```

结果表明，snow 比 Rdsm 实现慢得多，如表 4.1 所示。结果针对各种大小的 n×n 矩阵和各种核心数。该机器有 16 个核心，超线程程度为 2（第 1.4.5.2 节）。

罪魁祸首之一是这一行

```
Reduce(rbind , res )
```

在 snow 版本中。这涉及大量数据复制，而且可能更糟的是多次分配大型矩阵，极大地削弱了速度。这与 Rdsm 情况形成鲜明对比，在 Rdsm 中，线程直接将其分块乘法结果写入所需的输出矩阵。请注意，Reduce() 操作本身是串行执行的，尽管我们也可以尝试将其并行化，但那本身需要大量复制，因此可能难以做好。

| n | 核心数 | Rdsm 时间 | Snow 时间 |
|---|---|---|---|
| 2000 | 8 | 2.604 | 4.754 |
| 3000 | 16 | 9.280 | 13.187 |
| 3000 | 24 | 6.660 | 17.390 |

表 4.1：Rdsm vs. snow

这当然不是 snow 特有的问题。使用 multicore、foreach（使用 .combine 选项）、Rmpi 等也需要相同的 Reduce() 操作或等效操作。10 Rdsm 通过直接将结果写入所需输出，避免了该问题。

很明显，有许多应用存在类似情况，其中 snow 等工具在并行阶段后进行大量串行数据操作。此外，迭代算法（如 k-means 聚类（第 4.9 节））涉及串行和并行阶段之间的重复交替。在这些应用中，Rdsm 通常应该比其他工具更快。

另一方面，使用 unlist() 代替 Reduce() 可以获得一些改进，将 mmulthread() 的最后一行写为 11

```
matrix(unlist(res),ncol=ncol(v))
```

使用这种方法，上面看到的 3000×3000 矩阵在 16 节点和 24 节点集群上的 snow 时间分别降低到了 11.600 和 13.792（后续未显示的运行也证实了这一点）。

共享内存与消息传递的争论在并行处理社区中已持续很长时间。传统上，人们倾向于认为



共享内存范式扩展性不佳（第 2.9 节），但现代多核系统（尤其是 GPU）的出现很大程度上反驳了这一论点。

## 4.6 锁与屏障

这是共享内存编程中的两个核心概念。为解释它们，我们先从竞态条件的概念开始。

### 4.6.1 竞态条件与临界区

考虑用于管理在线航空预订的软件，为简化起见，假设没有超售座位。在程序的某个点上，会有一段由一行或多行代码组成的代码段，其目的是执行实际的座位预订。客户姓名和其他数据会被输入到给定航班在给定日期的数据库中。该代码段被称为临界区，原因如下。

想象这样一个场景：两个想要在给定日期预订给定航班的客户大约在同一时间登录预订系统。他们各自将运行程序的独立线程（当然，他们自己不会意识到这一点）。假设航班上只剩一个座位。可能发生的情况是：每个线程都发现航班上还剩一个座位，因此每个线程都进入临界区——于是每个线程都为其客户预订了航班！其中一个线程会稍微领先另一个，后到达的线程会覆盖先到达线程写入的内容。换句话说，第一个客户认为她已成功预订航班，但实际上并没有。

现在你可以明白为什么这样的代码段被称为“临界”了。它充满危险，这种情况被称为竞态条件。（抱歉，接下来的几个段落里你将接触到大量术语。）

我们说，上述航班预订问题的根源在于未能对预订记录进行原子性更新。希腊语中“atom”意为“不可分割”，这里的暗示是：如果在临界区中将“读取”（检查座位可用性）和“写入”（将座位提交给客户）阶段“分割”开来，而不是将两个阶段合并在一个不可分割的动作中完成，就可能引发问题。以原子方式执行意味着线程将读取和写入作为不可分割的对来执行，不允许任何其他线程在两个阶段之间插入操作，从而消除危险。

### 4.6.2 锁

为避免竞态条件，我们需要一种机制，一次只允许一个线程访问临界区，这被称为*互斥*。常见的机制是*锁变量*或*互斥锁*。大多数线程系统都包含作用于锁变量的函数**lock()**和**unlock()**。在临界区之前插入对**lock()**的调用，并在临界区之后跟随对**unlock()**的调用。执行过程如下。

假设锁变量已被锁定，因为另一个线程当前正在临界区内。那么调用**lock()**的线程将*阻塞*，意味着它会暂时冻结，尚未返回。当当前在临界区内的线程最终退出时，它会调用**unlock()**，此时被阻塞的线程将解除阻塞：该线程将进入临界区并重新锁定锁。（当然，如果有多个线程在锁处等待，只有一个会成功，其他线程将继续等待。）

为具体说明，请看**Rdsm**中的这个玩具示例。我们已将**Rdsm**初始化为双线程系统 c2，并设置了一个 1 x 1 共享变量 **tot**。代码只是简单地将 1 重复加到总数上 n 次，因此最终值应为 n。

```
# this function is not reliable ; if 2 threads both try
# to increment the total at about the same time, they
# could interfere with each other
s <- function(n) {
  for (i in 1:n) {
    tot[1,1] <- tot[1,1] + 1
  }
}
library(parallel)
c2 <- makeCluster(2)
clusterExport(c2, "s")
mgrinit(c2)
mgrmakevar(c2,"tot",1,1)
tot[1,1] <- 0
clusterEvalQ(c2,s(1000))
tot[1,1] # should be 2000, but likely far from it
```

我运行了两次。第一次，tot[1,1] 的最终值为 1021，第二次为 1017。两次都未得到“应有”的 2000。而且，结果是随机的。

这里的问题是，该操作

```
tot[1,1] <- tot[1,1] + 1
```

不是原子的。可能出现以下事件序列：

```
thread 1 reads tot[1,1], finds it to be 227
thread 2 reads tot[1,1], finds it to be 227
thread 1 writes 228 to tot[1,1]
thread 2 writes 228 to tot[1,1]
```

这里，tot[1,1] 应为 229，但却只有 228。难怪在上述实验中，总数远未达到正确值 2000。

但使用锁后，一切都能正常工作。继续上述示例，我们运行代码

```
# here is the reliable version , surrounding the
# increment by lock and unlock , so only 1 thread
# can execute it at once
s1 <- function(n) {
  for (i in 1:n) {
    rdsmlock("totlock")
    tot[1,1] <- tot[1,1] + 1
    rdsmunlock("totlock")
  }
}
```

```
mgrmakelock(c2,"totlock")
tot[1,1] <- 0
clusterExport(c2,"s1")
clusterEvalQ(c2,s1(1000))
tot[1,1] # will print out 2000, the correct number
```

这里我们调用 Rdsm 函数 mgrmakelock() 来创建一个锁变量（我们需要为其命名，因为程序中可能有多个锁变量），然后在将 1 加到当前总数之前和之后调用 Rdsm 的锁定和解锁函数。后两个调用使“将 1 加到总数”的操作变为原子操作，因此结果代码能正常工作。

### 4.6.3 屏障

另一个关键结构是*屏障*，用于同步所有线程。例如，假设我们需要一个线程执行某个特殊操作，但需要其他线程等待该操作完成。线程系统会提供一个用于完成此操作的函数。在**Rdsm**中，该函数名为 `barr()`，当线程调用它时，该线程将阻塞，直到所有线程都调用它。之后，它们都会继续执行下一行代码。

请注意，在内部，屏障需要使用锁来实现。作为应用程序员，你不会看到这个锁（除非你好奇），但你需要知道它的存在，因为锁会对性能产生不利影响。

## 4.7 示例：时间序列中的最大突发

考虑一个长度为 n 的时间序列。我们可能对突发感兴趣，即维持高平均值的时期。我们可以规定只查看长度为 k 连续点的时期，k 由用户指定。因此，我们希望找到平均值最大的长度为 k 的时期。

### 4.7.1 代码

再次利用 R 的强大功能。**zoo** 时间序列包包含函数 `rollmean(w,m)`，它返回所有长度为 k 的块的均值，即通常所说的*移动平均值*—这正是我们需要的。

代码如下：

```
# Rdsm code to find max burst in a time series ;

# arguments:
# x: data vector
# k: block size
# mas: scratch space, shared, 1 x (length(x)-1)
# rslts: 2-tuple showing the maximum burst value,
#   and where it starts; shared, 1 x 2
```

```
maxburst <- function(x,k,mas,rslts) {
  require(Rdsm)
  require(zoo)
  # determine this thread's chunk of x
  n <- length(x)
  myidxs <- getidxs(n-k+1)
  myfirst <- myidxs[1]
  mylast <- myidxs[length(myidxs)]
  mas[1,myfirst:mylast] <-
    rollmean(x[myfirst:(mylast+k-1)],k)
  # make sure all threads have written to mas
  barr()
  # one thread must do wrapup, say thread 1
  if (myinfo$id == 1) {
    rslts[1,] <- which.max(mas[,])
    rslts[1,2] <- mas[1,rslts[1,1]]
  }
}
```

```
test <- function(cls) {
  require(Rdsm)
  mgrinit(cls)
  mgrmakevar(cls,"mas",1,9)
  mgrmakevar(cls,"rslts",1,2)
  x <- c(5,7,6,20,4,14,11,12,15,17)
  clusterExport(cls,"maxburst")
  clusterExport(cls,"x")
  clusterEvalQ(cls,maxburst(x,2,mas,rslts))
  print(rslts[,]) # not print(rslts)!
}
```

这里的分工涉及将数据的不同块分配给不同的 Rdsm 线程。为确定这些块，我们可以像以前一样调用 snow 的 splitIndices()，但实际上 Rdsm 提供了一个更简单的封装函数 getidxs()，我们在此调用了它，以确定当前线程的块从哪里开始和结束：

```
n <- length(x)
myidxs <- getidxs(n-k+1)
myfirst <- myidxs[1]
mylast <- myidxs[length(myidxs)]
```





我们接着对该线程的块调用 **rollmean()**，并将结果写入该线程的 **mas** 部分：

```
mas[1, myfirst:mylast] <-
rollmean(x[myfirst:(mylast+k-1)], k)
```

当所有线程都执行完上述行后，我们就可以合并结果了。但我们如何知道它们何时完成？这时就用到屏障了。我们调用 **barr()** 来确保所有人都完成，然后指定一个线程来合并各线程找到的结果：

```
barr() # make sure all threads have written to mas
if (myinfo$id == 1) {
  rslts [1,] <- which.max(mas[ ,])
  rslts [1,2] <- mas[1, rslts [1,1]]
}
```

## 4.8 示例：转换邻接矩阵

这里是屏障的另一个示例，这个示例更复杂，既因为计算稍微复杂一些，也因为这次我们需要 _两个_ 变量。

假设我们有一个带有邻接矩阵的图

![](img/190ef0eade46da319b6cb80785075a77_123_0.png)

例如，第1行第2列和第4行第1列的1，分别表示从顶点1到顶点2以及从顶点4到顶点1存在一条边。我们希望将其转换为一个两列的矩阵来显示这些链接，在此例中为

```
( 1 2 )
( 2 1 )
( 2 4 )
( 3 2 )
( 3 4 )
( 4 1 )
( 4 2 )
( 4 3 )
(4 2)
```

例如，最后一行中的(4,3)表示从顶点4到顶点3存在一条边，对应邻接矩阵中第4行第3列的1。

### 4.8.1 代码

这是用于此目的的Rdsm代码：

```
# inputs a graph adjacency matrix, and outputs a
# two-column matrix listing the edges emanating from
# each vertex, each row of the form (fvert,tvert),
# i.e. "from vertex" and "to vertex"
#
# arguments:
# adj: adjacency matrix
# links: edges matrix; shared, nrow(adj)^2 rows
# and 2 columns
# counts: numbers of edges found by each thread;
# shared; 1 row, length(cls) columns
#
# (i.e. 1 element per thread)
#
# in this version, the matrix links must be created
# prior to calling findlinks(); since the number of
# rows is unknown a priori, one must allow for the
# worst case, nrow(adj)^2 rows; after the run, the
# number of actual rows will be in
# counts[1,length(cls)], so that the excess
# remaining rows can be removed
findlinks <- function(adj,links,counts) {
require(parallel)
nr <- nrow(adj)
```

```
# get this thread's assigned portion of the
# rows of adj
myidxs <- getidxs(nr)
```

```
# determine where the 1s are in this thread's
# portion of adj; for each row number i in myidxs,
# an element of myout will record the column
# locations of the 1s in that row, i.e. record the
# edges out of vertex i
myout <- apply(adj[myidxs,], 1,
function(onerow) which(onerow==1))
```

```
# this thread will now form its portion of links,
# storing in tmp
tmp <- matrix(nrow=0,ncol=2)
mylstrow <- myidxs[1]
for (idx in myidxs)
tmp <- rbind(tmp,convert1row(idx,
myout[[idx-mylstrow+1]]))
```

```
# we need to know where in links to put tmp; e.g.
# if threads 1 and 2 find 12 and 5 edges, then
# thread 3's portion of links will begin at row
# 12+5+1 = 18 of links
```

```
# so, let's find cumulative edge sums, and
# place them in counts
nmyedges <-
Reduce(sum,lapply(myout,length)) # my count
me <- myinfo$id
counts[1,me] <- nmyedges
barr() # wait for all threads to write to counts
```

```
# determine where in links the portion of thread
# 1 ends; thread 2's portion of links begins
# immediately after thread 1's, etc., so we need
# cumulative sums, which we'll place in counts;
# we'll have thread 1 perform this task, though
# any thread could do it
if (me == 1) counts[1,] <- cumsum(counts[1,])
barr() # others wait for thread 1 to finish
```

```
# this thread now places tmp in its proper
# position within links
mystart <- if (me == 1) 1 else counts[1,me-1] + 1
myend <- mystart + nmyedges - 1
links[mystart:myend,] <- tmp
0 # don't do expensive return of result
}
```

```
# if, say, row 5 in adj has 1s in columns 2, 3 and 8,
# this function returns the matrix
# 5 2
# 5 3
# 5 8
```

```
convert1row <- function(rownum, colswith1s) {
if (is.null(colswith1s)) return(NULL)
cbind(rownum,colswith1s) # use recycling
}
```

```
test <- function(cls) {
require(Rdsm)
mgrinit (cls)
mgrmakevar(cls ,"x",6,6)
mgrmakevar(cls ,"links",36,2)
mgrmakevar(cls ,"counts",1,length(cls))
x[,] <- matrix(sample(0:1,36,replace=T),ncol=6)
clusterExport(cls ,"findlinks")
clusterExport(cls ,"convert1row")
clusterEvalQ(cls ,findlinks(x,links,counts))
print(links[1:counts[1,length(cls)],])
}
```

这里的分工涉及将邻接矩阵的不同行块分配给不同的Rdsm线程。我们先像之前一样对行进行分区，然后确定该线程行块中1的位置：

```
myidxs <- getidxs(nr)
myout <- apply(adj[myidxs,] ,1 ,function(rw) which(rw==1))
```

R列表 myout 将按行列出该线程行块中所有1的列号。请记住，我们的最终输出矩阵 links 将对每个这样的1占据一行，因此 myout 中的信息非常有用。

对于给定行，它使用该信息的方式如下：

```
convert1row <- function(rownum, colswith1s) {
  if (is.null(colswith1s)) return(NULL)
  cbind(rownum, colswith1s) # use recycling
}
```

该函数返回一个最终将进入 links 的块，具体是 adj 中对应行 rownum 的块。为我们给定线程形成所有此类块的代码是

```
tmp <- matrix(nrow=0,ncol=2)
mylstrow <- myidxs[1]
for (idx in myidxs) tmp <-
  rbind(tmp, convert1row(idx, myout[[idx-mylstrow+1]]))
```

请注意，这里的代码需要认识到，adj 中行号 idx 的信息存储在 myout 的第 idx - mylstrow + 1 个元素中。

既然该线程已计算出其 links 部分，就必须将其放置在那里。但为了做到这一点，该线程必须知道在 links 中从哪里开始写入。为此，该线程需要知道它之前的线程找到了多少个1。例如，如果线程1找到八个1，线程2找到三个，那么线程3必须从 links 的第 8 + 3 + 1 = 12 行开始写入。因此，我们需要为每个线程找到1的总计数（跨越该线程的所有行），

```
nmyedges <- Reduce(sum, lapply(myout, length))
```

然后需要计算累积和并共享它们。为此，我们将（例如）让线程1找到这些和，并将它们放在我们的共享变量 counts 中：

```
me <- myinfo$id
counts[1,me] <- nmyedges
barr()
if (me == 1) {
  counts[1,] <- cumsum(counts[1,])
}
barr()
```

请注意线程1前后的屏障调用。第一个调用是必要的，因为在所有单独计数都准备好之前，线程1无法开始计算累积和。然后我们需要第二个屏障，因为所有线程都将使用这些累积和，我们需要确保这些和首先准备好。这些是屏障使用的典型示例。

既然我们的线程知道在 links 中的哪里写入其结果，就可以继续了：

```
mystart <- if (me == 1) 1 else counts[1,me-1] + 1
myend <- mystart + nmyedges - 1
links[mystart:myend, ] <- tmp
```

### 4.8.2 内存过度分配

上面的一个问题是，必须为 links 矩阵分配足以应对最坏情况的空间，从而浪费空间和执行时间。问题在于，我们事先不知道我们的“输出”（在此例中为数组 links）的大小。在上面的小示例中，邻接矩阵的大小为4x4，而边矩阵为7x2。我们知道边矩阵的列数将是2，但行数 _事先_ 未知。

请注意，用户可以在调用返回后通过检查 counts[1,length(cls)] 来确定 links 中“真实”行的数量，如测试代码所示。可以将“真实”行复制到另一个矩阵中，然后释放大矩阵。

另一种方法是推迟分配，直到我们知道 links 矩阵需要多大，这将在计算 counts 中的累积和后得知。然后我们可以让线程1直接调用 bigmemory 而不是使用 mgrmakevar() 来创建共享矩阵 links。为了分发该矩阵的共享内存键，线程1会将 bigmemory 描述符保存到文件中，然后让其他线程通过从文件加载来访问 links。

实际上，这个问题在并行处理应用中很常见。我们将在第5.4.2节中再次讨论它。

### 4.8.3 时序实验

为了对比，这是代码的串行版本：

```
> getlinksnonpar
function(a, links) {
nr <- nrow(a)
```



```
myout <- apply(a[,] ,1 ,function(rw) which(rw==1))
nmyedges <- Reduce(sum,lapply(myout,length))
lnksidx <- 1
for (idx in 1:nr) {
 jdx <- idx
 myoj <- myout[[jdx]]
 endwrite <- lnksidx + length(myoj) - 1
 if (is.null(myoj)) {
 lnks[lnksidx:endwrite,] <- cbind(idx,myoj)
 }
 lnksidx <- endwrite + 1
}
```

```
> n <- 10000
> system.time(findlinks(x,lnks))
 user system elapsed
26.170 1.224 27.516
```

(为方便起见，我们仍然使用 Rdsm 来设置共享变量，尽管我们在非 Rdsm 代码中运行。)

现在尝试并行版本：

```
> cls <- makeCluster(4)
> mgrinit(cls)
> mgrmakevar(cls, "counts", 1, length(cls))
> mgrmakevar(cls, "x", n, n)
> mgrmakevar(cls, "lnks", n^2, 2)
> x[,] <- matrix(sample(0:1, n*2, replace=T), ncol=n)
> clusterExport(cls, "findlinks")
> clusterExport(cls, "convertrow")
> system.time(clusterEvalQ(cls, findlinks(x, lnks, counts)))
 user system elapsed
0.000 0.000 7.783
```

所以，并行代码确实加快了速度。

## 4.9 示例：k-Means 聚类

在讨论数据科学的并行计算时，一个几乎和矩阵乘法一样常见的示例应用是 k-Means 聚类。目标是从我们的数据矩阵中形成 k 个组，希望以一种在视觉上（或其他方面）有意义的方式。让我们看看如何在 R 中实现这一点。

k-Means 方法本身相当简单，使用迭代算法。在迭代过程中的任何步骤，k 个组都由其质心总结。12 我们迭代以下步骤：

- 1. 对于每个数据点，即我们数据矩阵的每一行，确定该点最接近哪个质心。
- 2. 将此数据点添加到对应于该质心的组中。
- 3. 以这种方式处理所有数据点后，更新质心以反映当前的组成员资格。
- 4. 下一次迭代。

本示例将引入共享内存工作中的一个概念，该概念在我们的矩阵乘法示例中未出现，与步骤 3 中的短语“在处理所有数据点后...”相关。还会出现一些其他新概念，将在下面全部解释。

### 4.9.1 代码

所以，这里是代码，同样附带一个小测试函数：

```
# k-means clustering on the data matrix x, with
# k clusters and ni iterations ; final cluster
# centroids placed in cntrds
# initial centroids taken to be k randomly chosen
# rows of x; if a cluster becomes empty, its new
# centroid will be a random row of x
library(Rdsm)
```

```
# arguments:
# x: data matrix x; shared
# k: number of clusters
# ni: number of iterations
# cntrds: centroids matrix; row i is centroid i ;
# shared, k by ncol(x)
# cinit: optional initial values for centroids;
# k by ncol(x)
# sums: scratch matrix; sums[j,] contains count,
# sum for cluster j; shared, k by 1+ncol(x)
# lck: lock variable; shared
kmeans <- function(x, k, ni, cntrds, sums, lck, cinit = NULL) {
  require(parallel)
  require(pdist)
  nx <- nrow(x)
  # get my assigned portion of x
  myidxs <- getidxs(nx)
  myx <- x[myidxs, ]
  # random initial centroids if none specified
  if (is.null(cinit)) {
    if (myinfo$id == 1)
      cntrds[, ] <- x[sample(1:nx, k, replace = F), ]
    barr()
  } else cntrds[, ] <- cinit
  # mysum(j) sums the rows in myx corresponding to the
  # indices idxs; we also produce a count of those rows
  mysum <- function(idxs, myx) {
    c(length(idxs), colSums(myx[idxs, drop = F]))
  }
  for (i in 1:ni) { # ni iterations
    # cluster node 1 is sometimes asked to do
    # some "housekeeping"
    if (myinfo$id == 1) {
      sums[, ] <- 0
    }
    # other nodes wait for node 1 to do its work
    barr()
    # find distances from my rows of x to the
    # centroids, then find which centroid is closest
    # to each such row
    dsts <-
      matrix(pdist(myx, cntrds[, ]) @ dist, ncol=nrow(myx))
    nrst <- apply(dsts, 2, which.min)
    # nrst[i] contains the index of the nearest
    # centroid to row i in myx
    tmp <- tapply(1:nrow(myx), nrst, mysum, myx)
    # in the above, we gather the observations
    # in myx whose closest centroid is centroid j,
    # and find their sum, placing it in tmp[j];
    # the latter will also have the count of such
    # observations in its leading component;
    # next, we need add that to sums[j,],
    # as an atomic operation
    realrdsmllock(lck)
    # j values in tmp will be strings, so convert
    for (j in as.integer(names(tmp))) {
      sums[j,] <- sums[j,] + tmp[[j]]
    }
    realrdsmunlock(lck)
    barr() # wait for sums[,] to be ready
    if (myinfo$id == 1) {
      # update centroids, using a random
      # data point if a cluster becomes empty
      for (j in 1:k) {
        # update centroid for cluster j
        if (sums[j,1] > 0) {
          cntrds[j,] <- sums[j,-1] / sums[j,1]
        } else cntrds[j,] <- x[sample(1:nx, 1), ]
      }
    }
  }
  0 # don't do expensive return of result
}
```

```
test <- function(cls) {
  library(parallel)
  mgrinit(cls)
  mgrmakevar(cls, "x", 6, 2)
  mgrmakevar(cls, "cntrds", 2, 2)
  mgrmakevar(cls, "sums", 2, 3)
  mgrmakelock(cls, "lck")
  x[,] <- matrix(sample(1:20, 12), ncol=2)
  clusterExport(cls, "kmeans")
}
```

```
clusterEvalQ(cls, kmeans(x, 2, 1, cntrds, sums, "lck",
  cinit = rbind(c(5, 5), c(15, 15))))
}
```

```
testl <- function(cls) {
  mgrinit(cls)
  mgrmakevar(cls, "x", 10000, 3)
  mgrmakevar(cls, "cntrds", 3, 3)
  mgrmakevar(cls, "sums", 3, 4)
  mgrmakelock(cls, "lck")
  x[,] <- matrix(rnorm(30000), ncol=3)
  ri <- sample(1:10000, 3000)
  x[ri, 1] <- x[ri, 1] + 5
  ri <- sample(1:10000, 3000)
  x[ri, 2] <- x[ri, 2] + 5
  clusterExport(cls, "kmeans")
  clusterEvalQ(cls, kmeans(x, 3, 50, cntrds, sums, "lck"))
}
```

让我们先讨论 kmeans() 的参数。我们的数据矩阵是 x，在注释中被描述为共享变量（基于它通常会是这样的假设），但实际上不必是。

相比之下，cntrds 需要是共享的，因为线程在迭代过程中反复使用它。我们有线程 1 向该变量写入，

```
if (myinfo$id == 1) {
  for (j in 1:k) {
    if (sums[j, 1] > 0) {
      cntrds[j, ] <<- sums[j, -1] / sums[j, 1]
    } else cntrds[j, ] <<- x[sample(1:nx, 1), ]
  }
}
```

在每次迭代结束时，所有线程都读取它：

```
dsts <- matrix(pdist(myx, cntrds[, ]) @ dist,
  ncol = nrow(myx))
```

如果 cntrds 不是共享的，整个东西就会崩溃。当线程 1 向其写入时，它将成为该线程的局部变量，新值对其他线程不可见。请注意，与我们之前的示例一样，我们将函数的最终结果（在此例中为 cntrds）存储在共享变量中，而不是作为返回值。

参数 sums 也出于必要而共享。它仅用于存储中间结果，但同样，该变量由一些线程写入，随后由其他线程读取，因此必须是共享的。

kmeans() 的另一个共享参数是 lck，一个锁变量，将在下面讨论。

那么，让我们看看实际代码，从以下开始：

```
# get my assigned portion of x
myidxs <- getidxs(nx)
myx <- x[myidxs, ]
```

我们的方法再次是将数据矩阵分解为行块。每个线程将处理一个块，查找其块中行到当前质心的距离。上述代码如何为此做准备？

请再次注意这里的“我，我的”观点，在第 4.4 节中指出，并且几乎存在于我所有的线程函数中。这里的代码是从特定线程的角度编写的。因此，代码首先需要确定此线程的行块。

为什么要有这个单独的变量 myx？为什么不直接使用 x[myidxs,]？首先，拥有单独的变量会使代码更简洁。但其次，反复访问 x 可能会导致大量代价高昂的缓存未命中和缓存一致性操作。

接下来我们看到屏障的另一种用法：

```
if (is.null(cinit)) {
  if (myinfo$id == 1)
    cntrds[, ] <- x[sample(1:nx, k, replace = F), ]
  barr()
} else cntrds[, ] <- cinit
```

我们已经设置好，如果用户未指定质心的初始值，它们将被设置为 x 的 k 个随机行。我们编写代码，使线程 1 执行此任务，但我们需要其他线程等待任务完成。如果不这样做，一个线程可能会抢先一步并在 cntrds 准备好之前开始访问它。我们对 barr() 的调用确保不会发生这种情况。

我们在主循环开始时也有类似的屏障用法：

```
if (myinfo$id == 1) {
  sums[, ] <- 0
}
```



barr() # 其他节点等待节点 1 完成其工作

我们需要计算本线程数据部分中所有行到各个质心的距离：

```
dsts <- matrix(pdist(myx ,cntrds [ , ])@dist ,ncol=nrow(myx))
```

R 的 pdist 包来救场了！这个包我们在第 3.9 节中见过，它可以找出一个矩阵的所有行到另一个矩阵的所有行的距离，这正是我们需要的。因此，这里我们又一次利用了 R！（确实，与我们在此处所做的相比，并行化计算的另一种方法是并行化 pdist()，例如此前使用 Rdsm 而非 snow。）

接下来，我们利用 R 的 which.min() 函数，该函数用于查找极小值的索引（而非极小值本身）。我们使用它来确定 myx 中数据点的新组成员关系：

```
nrst <- apply(dsts ,2 ,which.min)
```

接下来，我们需要将 nrst 中的信息收集到更易用的形式中，其中对于每个质心，都有一个向量，列出 myx 中现将属于该质心组的所有行的索引。对于每个质心，我们还需要对所有此类行求和，以便之后对它们求平均以找到新的质心。

同样，我们可以利用 R 以相当紧凑的方式完成此操作（尽管需要稍加思考）：

```
mysum <- function(idxs , myx) {
c(length(idxs) ,colSums(myx[idxs ,drop=F]))
}
...
tmp <- tapply(1:nrow(myx) , nrst , mysum , myx)
```

但请记住，所有线程都在执行此操作！例如，线程 1 正在查找其现最接近质心 6 的行的和，但线程 4 也在做同样的事。对于质心 6，我们需要跨所有此类线程汇总所有此类行的和。

换句话说，多个线程可能会在大约同一时间向求和的同一行写入数据。前方存在竞态条件！因此，我们需要一个锁：

```
lock(lock)
for (j in names(tmp)) {
j <- as.integer(j)
sums[j,] <- sums[j,] + tmp[[j]]
}
unlock(lck)
```

此处的 **for** 循环是一个临界区。如果没有限制，可能会导致混乱。例如，假设两个线程分别想要向某个总数添加 3 和 8，而当前总数为 29。可能发生的情况是，它们都看到 29，并分别计算出 32 和 37，然后将这些数字写回共享总数。结果可能是新总数为 32 或 37，而实际上应该是 40。锁可以防止此类灾难。

一种改进方法是设置 k 个锁，每个 **sums** 行一个。如前所述，锁会通过暂时串行化线程执行来消耗性能。在此处，使用 k 个锁而不是一个可能会缓解此问题。

所有线程完成此工作后，我们可以让线程 1 计算新的平均值，即新的质心。但上一句中的关键词是“之后”。在确定所有线程都完成之前，我们不能让线程 1 执行该计算。这就需要使用屏障：

```
barr()
if (myinfo$id == 1) {
for (j in 1:k) {
if (sums[j,1] > 0) {
cntrds[j,] <- sums[j,-1] / sums[j,1]
} else cntrds[j,] <- x[sample(1:nx,1),]
}
}
```

如前所述，共享变量 **sums** 用作中间结果的存储，不仅存储组中数据点的和，还存储它们的计数。我们现在可以使用该信息来计算新的质心：

```
if (myinfo$id == 1) {
for (j in 1:k) {
# update centroid for cluster j
if (sums[j,1] > 0) {
cntrds[j,] <- sums[j,-1] / sums[j,1]
} else cntrds[j,] <- x[sample(1:nx,1),]
}
}
```

### 4.9.2 计时实验

设 n 表示数据矩阵中的行数。有 k 个簇时，每次迭代需要计算 nk 个距离，然后取 n 个极小值。因此时间复杂度为 O(nk)。

这对并行化来说并不十分有希望。在许多情况下，O(n)（此处固定 k）无法提供足够的计算量来克服开销问题。然而，使用我们的代码，开销确实不大。我们只复制一次数据矩阵，

```
myx <- x[myidxs ,]
```

从而避免了共享内存竞争等问题。

看来我们确实可以在某些情况下从并行版本中获得加速：

```
> x <- matrix(runif(100000*25), ncol=25)
> system.time(kmeans(x,10)) # kmeans(), base R
user  system elapsed
8.972   0.056   9.051
> cls <- makeCluster(4)
> mgrinit (cls)
> mgrmakevar (cls, "cntrds",10,25)
> mgrmakevar (cls, "sms",10,26)
> clusterExport (cls, "kmeans")
> mgrmakevar (cls, "x",100000,25)
> x[,] <- x
> system.time(clusterEvalQ(cls ,
kmeans(x,10,10,cntrds,sms,lck)))
user  system elapsed
0.000   0.000   4.086
```

四核心的加速比略高于 2 倍，考虑到上述因素，这相当不错。

# 第 5 章

# 共享内存范式：C 级别

如前所述，在第 1.1.1 节中，R 越来越常见的用法是“R+X”，即使用 R 和其他某种语言的组合进行编码。从 R 开始之初，一个常见的例子就是让 C/C++ 语言扮演 X 的角色，这对于并行计算尤其重要。

在多核机器上直接编程的标准方法是使用线程库，所有现代操作系统都提供此类库。例如，在 Unix 类系统（Linux、Mac）上，pthreads 库非常流行。

程序员调用线程库中的函数。例如，在 pthreads 中调用 pthread_mutex_lock() 函数来锁定锁变量。然而，这可能会变得非常繁琐，因此开发了专门针对并行计算的更高级别库，例如 OpenMP、Intel 的 Threads Building Blocks 和 Cilk++，它们都是跨平台软件。1 尽管后两者非常强大，但在此我们主要介绍 OpenMP，即三者中最流行的一种。我们将使用 C 作为语言。

（致读者。即使您没有 C 语言背景，凭借对 R 编程的了解，您仍然应该能够相当好地跟上此处的代码。附录 C 中有相关介绍。）

1 目前，OpenMP 不受 clang（Mac 的默认编译器）支持。因此，需要安装另一个编译器，例如 gcc。

## 5.1 OpenMP

OpenMP 应用程序仍然使用线程，但抽象级别更高。可以通过 C、C++ 或 FORTRAN 访问 OpenMP。R 用户可以用其中一种语言编写 OpenMP 应用程序，然后从 R 调用该应用程序；为此可使用 R 提供的 .C() 或 .Call() 函数；如果您大量进行此类操作，可能应该使用 Rcpp 包作为接口。为保持简单，我们暂时坚持使用 .C() 接口，稍后再切换到 .Call()/Rcpp。（为了方便与 R 的接口，我们使用 C 的 double 类型而不是 float。）

## 5.2 示例：查找时间序列中的最大爆发

考虑一个长度为 n 的时间序列，在我们第 4.7 节示例的背景下，但目标有所修改，即找到至少包含 k 个连续时间点且具有最大平均值的时期。

用 x1, x2, ..., xn 表示我们的时间序列。考虑检查长度为 k、k + 1、...、n - i + 1 的爆发，即大约 n - i - k 种不同的情况。由于 i 本身可以取 O(n) 个值，因此对于固定 k 和变化的 n，此应用程序的时间复杂度为 O(n^2)。n 的这种增长率表明这是并行化的一个良好候选。

### 5.2.1 代码

以下是代码，暂时未编写 R 接口。

我们将在下面详细讨论它，但您应先浏览一遍。

浏览时，请注意 pragma 行，例如

```
#pragma omp single
```

这些实际上是 OpenMP 指令，指示编译器在该点插入某些线程操作。

为方便起见，代码将假设时间序列值为非负数。

```
// OpenMP example program , Burst.c ; burst() finds
// period of highest burst of activity in a time series

#include <omp.h>
#include <stdio.h>
#include <stdlib.h>
```

// burst() 的参数

// 输入：
//     x: 时间序列，假设为非负
//     nx: x 的长度
//     k: 感兴趣的最短周期
// 输出：
//     startmax, endmax: 指向
//         最大爆发周期的索引的指针
//     maxval: 指向最大爆发值的指针

// 查找 y[s] 和 y[e] 之间块的平均值

```
double mean(double *y, int s, int e) {
    int i; double tot = 0;
    for (i = s; i <= e; i++) tot += y[i];
    return tot / (e - s + 1);
}
```

```
void burst(double *x, int nx, int k,
           int *startmax, int *endmax, double *maxval)
{
    int nth; // number of threads
    #pragma omp parallel
    { int perstart, // period start
        perlen, // period length
        perend, // perlen end
        pll; // perlen - 1
    // best found by this thread so far
    int mystartmax, myendmax; // locations
    double mymaxval; // value
    // scratch variable
    double xbar;
    int me; // ID for this thread
    #pragma omp single
    { nth = omp_get_num_threads();
    }
}
```





```c
me = omp_get_thread_num();
mymaxval = -1;
#pragma omp for
    for (perstart = 0; perstart <= nx-k;
         perstart++) {
        for (perlen = k; perlen <= nx - perstart;
             perlen++) {
            perend = perstart+perlen-1;
            if (perlen == k)
                xbar = mean(x,perstart,perend);
            else {
                // update the old mean
                pll = perlen - 1;
                xbar =
                    (pll * xbar + x[perend]) / perlen;
            }
            if (xbar > mymaxval) {
                mymaxval = xbar;
                mystartmax = perstart;
                myendmax = perend;
            }
        }
    }
#pragma omp critical
    {
        if (mymaxval > *maxval) {
            *maxval = mymaxval;
            *startmax = mystartmax;
            *endmax = myendmax;
        }
    }
}
```

```c
// here's our test code
int main(int argc, char **argv)
{
    int startmax, endmax;
    double maxval;
    double *x;

    int k = atoi(argv[1]);
    int i,nx;
    nx = atoi(argv[2]); // length of x
    x = malloc(nx*sizeof(double));
    for (i = 0; i < nx; i++)
        x[i] = rand() / (double) RAND_MAX;
    double starttime, endtime;
    starttime = omp_get_wtime();
    // parallel
    burst(nx,x,k,&startmax,&endmax,&maxval);
    // back to single thread
    endtime = omp_get_wtime();
    printf(" elapsed time: %f\n",endtime-starttime);
    printf("%d %d %f\n",startmax,endmax,maxval);
    if (nx < 25) {
        for (i = 0; i < nx; i++) printf("%f ",x[i]);
        printf("\n");
    }
}
```

### 5.2.2 编译与运行

确实需要指示编译器正在使用 OpenMP。例如在 Linux 上，我通过命令 `% gcc -g -o burst Burst.c -fopenmp -lgomp` 编译了代码。

这里我指示编译器 gcc 处理我的 C 源文件 Burst.c，生成可执行文件 burst。我指定 `-fopenmp` 来提醒编译器我正在使用 OpenMP pragma，并链接 OpenMP 运行时库 gomp。出于调试目的，我包含了标志 `-g`。

同样要注意的是，代码中有一个对应的包含文件行，用于包含 OpenMP 定义：

```c
#include <omp.h>
```

下面是 k = 10 和 n = 2500 的示例运行：

```
% burst 3 10
elapsed time: 0.000626
2 4 0.831062
0.840188 0.394383 0.783099 0.798440 0.911647 0.197551
0.335223 0.768230 0.277775 0.553970
```

### 5.2.3 分析

现在，来看看 burst()：

```c
void burst(double *x, int nx, int k,
           int *startmax, int *endmax, double *maxval)
{
    int nth; // number of threads
    #pragma omp parallel
    { int perstart, // START OF PARALLEL BLOCK
        perlen, // period length
    ...
    ...
    ...
        *startmax = mystartmax;
        *endmax = myendmax;
    } }
} // END OF PARALLEL BLOCK
```

这才是 OpenMP 的核心所在。注意这个 pragma：

```c
#pragma omp parallel
```

这条指示编译器的指令会启动一组线程。每个线程都将执行随后的代码块，2 关于局部变量有一些规则：

考虑变量 nth。3 它是 burst() 的局部变量，但重要的是它位于线程执行的代码块之外。这意味着，从线程的角度来看，nth 实际上是全局的，该变量由所有线程共享。如果一个线程更改了该变量的值，其他线程在读取 nth 时会看到新值。

相比之下，perstart 在线程代码块内部声明。这意味着每个线程都有自己的 perstart，与其他线程完全独立；该变量不共享。

共享内存编程，按定义，需要共享变量。在线程编程中，所有全局变量都是共享的，但上述作用域规则使程序员能够将一些非全局变量也指定为共享。（OpenMP 还有其他用于此目的的选项，此处不予介绍。）

让我们看看下一个 pragma：

```c
#pragma omp single
{
  nth = omp_get_num_threads();
}
```

**single** pragma 指示一个线程（最先到达该行的线程）将执行下一个代码块，而其他线程等待。在此例中，我们只是设置 **nth**，即线程数量，由于该变量是共享的，只需一个线程来设置它。

如前所述，其他线程将等待执行该 **single** 块的线程。换句话说，块之后有一个隐式屏障。事实上，OpenMP 在所有 **parallel**、**for** 和 **sections** pragma 块之后插入不可见的屏障。在某些情况下，程序员知道这样的屏障是不必要的，可以使用 **nowait** 子句指示 OpenMP 在块之后不插入屏障：

```c
#pragma omp for nowait
```

当然，程序员可能需要在代码的各个位置插入自己的屏障。OpenMP **barrier** pragma 可用于此目的。

和往常一样，我们需要每个线程知道自己的 ID 编号：

```c
me = omp_get_thread_num();
```

再次注意，**me** 是在 **parallel** pragma 块**内部**声明的，因此每个线程都会有一个不同的、独立的该变量副本——这当然正是我们需要的。

与我们之前的大多数示例不同，这里的代码并没有将数据分成块。相反，工作负载以不同的方式分配给线程。具体做法如下。看看嵌套循环，

```c
for (perstart = 0; perstart <= nx-k; perstart++) {
  for (perlen = k; perlen <= nx - perstart; perlen++) {
```

外层循环遍历突发周期的所有可能起始点，而内层循环遍历周期的所有可能长度。在线程之间分配工作的一种自然方式是并行化外层循环。**for** pragma 正好做到了这一点：

```c
#pragma omp for
for (perstart = 0; perstart <= nx-k; perstart++) {
```

这个 pragma 表示，随后的 **for** 循环的迭代将在线程之间分配。每个线程将处理一组独立的迭代，从而并行完成循环的工作。（显然，一个要求是迭代必须相互独立。）一个线程将处理一些 **perstart** 的值，第二个线程将处理其他一些值，依此类推。

请注意，我们事先不知道哪些线程将处理哪些循环迭代。我们将在下面详细说明这一点，但关键是 OpenMP 代码会进行一些分区，从而并行化计算。当然，如果 **for** pragma 不在 **parallel** 块内部，则是没有意义的，因为没有线程可以分配迭代。

我们在这里设置的方式下，内层循环，

```c
for (perlen = k; perlen <= nx - perstart; perlen++) {
```

的工作不会在线程之间分区。对于任何给定的 **perstart** 值，所有 **perlen** 值都将由同一个线程处理。

因此，每个线程将跟踪自己的记录值，即迄今找到的最大突发的位置和值。最后，每个线程都需要更新总体记录值，代码如下：

```c
if (mymaxval > *maxval) {
	*maxval = mymaxval;
	*startmax = mystartmax;
	*endmax = myendmax;
}
```

这是一个临界区，代码必须原子执行。如果我们直接使用线程接口库进行编程，需要声明一个锁变量并在函数 **burst()** 开头初始化锁，然后在临界区前后立即加锁和解锁。相比之下，使用 OpenMP 程序员的生活要轻松得多：只需插入一个 OpenMP **critical** pragma：

```c
#pragma omp critical
{
    if (mymaxval > *maxval) {
        *maxval = mymaxval;
        *startmax = mystartmax;
        *endmax = myendmax;
    }
}
```

### 5.2.4 关于线程调度的注意事项

在第 5.2.3 节中，关于代码

```c
#pragma omp parallel
```

曾经说过：“这条指示编译器的指令会启动一组线程。”这听起来无害，但它究竟意味着什么？它只是说线程将被创建。它们现在将出现在操作系统的进程表中，处于就绪状态（第 2.6 节）——换句话说，它们不一定真的正在运行。

线程开始运行的顺序是随机的、不可预测的。牢记这一点非常重要，因为如果忽略这一点，可能会发生微妙且难以修复的错误。

### 5.2.5 设置线程数量

可以在执行前或执行期间设置线程数量。对于前者，可以设置 OMP_NUM_THREADS 环境变量，例如：

```bash
export OMP_NUM_THREADS=8
```

以在类 Unix 系统的 bash shell 中指定 8 个线程。要以编程方式实现此目的，请使用 omp_set_num_threads()。

从技术上讲，这些只是指定了使用的线程数量的上限。OpenMP 运行时系统可能会选择用较小的数字覆盖指定的值。可以通过以下方式禁用此行为：

```c
omp_set_dynamic(0)
```


| # 线程 | 时间 |
|---|---|
| 2 | 18.543343 |
| 4 | 11.042197 |
| 8 | 6.170748 |
| 16 | 3.183520 |

表 5.1: 最大突发示例的计时

### 5.2.6 计时

模拟数据的计时，n = 50000 且 k = 100，在本书前言中描述的 16 核机器上，如表 5.1 所示。该模式相当线性，线程数每翻倍，运行时间大约减半。

## 5.3 OpenMP 循环调度选项

你可能已经注意到，在上面的最大突发示例中存在潜在的负载平衡问题。`perstart` 值较大的迭代执行的工作较少。事实上，这里的模式与我们的相互外链示例非常相似，我们在其中首次提到了负载平衡问题（第 1.4.5.2 节）。因此，迭代分配给线程的方式可能会对程序速度产生重大影响。

到目前为止，我们尚未讨论循环中各种迭代如何分配给各个线程的细节。回到第 3.1 节，我们讨论了为此目的的一般策略，OpenMP 为程序员提供了几个沿着这些思路的选项。

### 5.3.1 OpenMP 调度选项

调度类型通过 `for` pragma 中的 `schedule` 子句指定，例如

```
#pragma omp for schedule(static)
```

和

```
#pragma omp for schedule(dynamic,50)
```

关键字 static 和 dynamic 对应第 3.1 节中介绍的调度策略，可选的第二个参数是该节讨论的块大小。static 版本在循环执行前分配块，以循环方式分配。

第三种调度选项是 guided。它在早期迭代中使用较大的块大小，但随着循环执行的进展，块大小会逐渐减小。这种策略也在第 3.1 节中讨论过，旨在尽量减少早期轮次的开销，同时尽量减少后期的负载不平衡。详细信息取决于具体实现。

与上面硬编码选项不同，可以允许在运行时做出选择，可以通过函数 `omp_set_schedule()` 或设置环境变量 OMP_SCHEDULE 来实现。

延续第 5.2.6 节的计时实验，使用 k = 10 和 n = 75000，得到了表 5.2 中的结果。

没有出现明显的模式。使用 4 个线程时，块大小过大似乎确实会带来惩罚，这可能反映了负载不平衡。

最重要的是，默认设置似乎工作良好。不幸的是，它们取决于具体实现，但至少在这个平台上（Ubuntu 上的 GCC 版本 4.6.3）工作良好。

经验法则是，微调调度设置只会在非常特殊的应用中产生影响。例如，如果线程数量较少、迭代次数较少，且迭代时间较大且变化幅度大（以不可预测的方式），可以尝试块大小为 1 的动态调度。

### 5.3.2 通过工作窃取进行调度

我们注意到一些类似 OpenMP 的系统会进行内部工作窃取，例如 Threading Building Blocks（TBB，第 5.11 节）和 Cilk++。它们用于将工作分区到线程的内部算法旨在提供更好的负载平衡。这些算法会进行运行时检查，以查看一个线程是否已空闲而另一个线程有待处理的工作队列。在这种情况下，工作会从负担过重的线程转移到空闲线程——所有这些都无需程序员付出任何努力。

| # 线程 | 调度, 块 | 时间 |
|---|---|---|
| 4 | default | 22.773100 |
| 4 | static, 1 | 22.932213 |
| 4 | static, 50 | 22.887986 |
| 4 | static, 500 | 25.730284 |
| 4 | dynamic, 1 | 22.841720 |
| 4 | dynamic, 50 | 22.774348 |
| 4 | dynamic, 500 | 23.669525 |
| 4 | guided | 22.767232 |
| 16 | default | 7.081358 |
| 16 | static, 1 | 7.046007 |
| 16 | static, 50 | 7.059683 |
| 16 | static, 500 | 7.010607 |
| 16 | dynamic, 1 | 7.060027 |
| 16 | dynamic, 50 | 7.020815 |
| 16 | dynamic, 500 | 7.010607 |
| 16 | guided | 7.194322 |

表 5.2: 各种调度选项的计时

同样，对于大多数循环应用来说，这不是必需的。但对于带有动态工作队列的复杂算法，工作窃取可能会带来性能提升。

## 5.4 示例：转换邻接矩阵

让我们看看第 4.8 节中的示例如何在 OpenMP 中实现。
（建议读者在继续之前先回顾此算法的 R 版本。下面使用的模式类似，但在 C 中稍微难以跟踪，C 是比 R 更低级的语言。）

### 5.4.1 代码

```
// AdjMatXform.c
// takes a graph adjacency matrix for a directed
// graph, and converts it to a 2-column matrix of
// pairs (i,j), meaning an edge from vertex i to
// vertex j; the output matrix must be in
// lexicographical order
#include <omp.h>
#include <stdlib.h>
#include <stdio.h>
// transgraph() does the work
// arguments:
//    adjm: the adjacency matrix (NOT assumed
//       symmetric), 1 for edge, 0 otherwise;
//       matrix is overwritten by the function
//    n: number of rows and columns of adjm
//    nout: output, number of rows in returned matrix
//    returned value: pointer to the converted matrix
// finds chunk among 0 ..., n-1 to assign to thread
// number me among nth threads
void findmyrange(int n,int nth,int me,int *myrange)
{
int chunksize = n / nth;
myrange[0] = me * chunksize;
if (me < nth-1)
myrange[1] = (me+1) * chunksize - 1;
else myrange[1] = n - 1;
}
```

```
int *transgraph(int *adjm, int n, int *nout)
{
int *outm, // to become the output matrix
*numls, // i-th element will be number of 1s
// in row i of adjm
*cumulls; // cumulative sums in numls
#pragma omp parallel
{
int i, j, m;
int me = omp_get_thread_num(),
nth = omp_get_num_threads();
int myrows[2];
int totls;
int outrow, num1si;
#pragma omp single
{
numls = malloc(n*sizeof(int));
cumulls = malloc((n+1)*sizeof(int));
}
// determine the rows in adjm to be handled
// by this thread
findmyrange(n,nth,me,myrows);
// now go through each row of adjm assigned
// to this thread, recording the locations
// (column numbers) of the 1s; to save on
// malloc() ops, reuse adjm, writing locations
// found in row i back into that row
for (i = myrows[0]; i <= myrows[1]; i++) {
// number of 1s found in this row
totls = 0;
for (j = 0; j < n; j++) {
if (adjm[n*i+j] == 1) {
adjm[n*i+(totls++)] = j;
}
}
numls[i] = totls;
}
// one thread will use numls, set by all
// threads so make sure they're all done
#pragma omp barrier
#pragma omp single
{
    // cumuls [i] tot 1s before row i of adjm
    cumuls[0] = 0;
    // now calculate where the output of
    // each row in adjm should start in outm
    for (m = 1; m <= n; m++) {
        cumuls[m] = cumuls[m-1] + numls[m-1];
    }
    //nout = cumuls[n];
    outm = malloc(2*(*nout) * sizeof(int));
}
// implied barrier after "single" pragma
// now fill in this thread's portion of the
// output matrix
for (i = myrows[0]; i <= myrows[1]; i++) {
    // current row within outm
    outrow = cumuls[i];
    numlsi = numls[i];
    for (j = 0; j < numlsi; j++) {
        outm[2*(outrow+j)] = i;
        outm[2*(outrow+j)+1] = adjm[n*i+j];
    }
}
}
// implied barrier after " parallel" pragma
return outm;
}
```

### 5.4.2 代码分析

开始之前，请注意，涉及矩阵的并行 C/C++ 代码通常以一维形式编写，如下所示：

考虑一个 3x8 的数组 x。由于 C/C++ 使用行主序（回顾第 2.3 节），数组在内部按行顺序存储在 24 个连续的内存字中。请记住，C/C++ 索引从 0 开始，而不是像 R 那样从 1 开始。数组中第二行第五列的元素是 x[1,4]，它将是内部存储中的第 8 + 4 = 12 个字。一般来说，x[i,j] 存储在数组的字

```
8 * i + j
```

中。

在编写通用代码时，我们通常在编译时不知道矩阵有多少列（如上面小示例中的 8 列）。因此，通常会认识到内部存储的线性特性，并在 C 代码中明确使用它，例如

```
if ( adjm[n*i+j] == 1 ) {
	adjm[n*i+(totIs++)] = j;
}
```

内存分配问题再次出现，就像在 Rdsn 实现中一样。回顾在后者中，我们为输出分配了等于最坏情况大小的内存。在此例中，我们选择在执行过程中分配内存，而不是事先分配，并使用一个名为 numIs 的数组，它将服务于以下目的。

请注意，如果输入矩阵中的某一行包含，例如，五个 1，那么该行将在输出中贡献五行。我们为每个输入行计算此类信息，并将此信息放在数组 numIs 中：

```
for (i = myrows[0]; i <= myrows[1]; i++) {
	totIs = 0; // number of 1s found in this row
	for (j = 0; j < n; j++) {
		if (adjm[n*i+j] == 1) {
			adjm[n*i+(totIs++)] = j;
		}
	numIs[i] = totIs;
}
```

一旦知道该数组，我们就计算其累积值。这些值将告知每个线程在输出矩阵中的写入位置，并让我们知道输出矩阵有多大。后者信息用于调用 C 库内存分配函数 malloc()：

```
#pragma omp barrier
#pragma omp single
{
cumuls[0] = 0; // cumuls[i] will be tot 1s before row i of adjm
// now calculate where the output of each row in adjm
// should start in outm
for (m = 1; m <= n; m++) {
cumuls[m] = cumuls[m-1] + numIs[m-1];
}
}
```




```
}
*nout = cumuls[n];
outm = malloc(2*(*nout) * sizeof(int));
}
```

请再注意，内存分配可能代价高昂，因此在此特定实现中，我们决定通过重用 adjm 作为暂存空间来节省分配时间（和空间）。因此输入矩阵会被覆盖写入，如果仍需要，必须在调用前保存。那些存储在 adjm 被重用部分中的中间结果（即找到的 1 的列号）随后被用来填充输出矩阵：

```
// now fill in this thread's portion of the output matrix
for (i = myrows[0]; i < myrows[1]; i++) {
    outrow = cumuls[i]; // current row within outm
    num1s = cumuls[i+1] - cumuls[i];
    for (j = 0; j < num1s; j++) {
        outm[2*(outrow+j)] = i;
        outm[2*(outrow+j)+1] = adjm[n+i*j];
    }
}
```

请注意，此程序中使用了隐式屏障和显式屏障。例如，考虑第二个 single pragma：

```
... }
num1s[i] = tots;
}
#pragma omp barrier
#pragma omp single
{
    cumuls[0] = 0; // cumuls[i] will be tot is before row i of adjm
    // now calculate where the output of each row in adjm
    // should start in outm
    for (m = 1; m <= n; m++) {
        cumuls[m] = cumuls[m-1] + num1s[m-1];
    }
    *nout = cumuls[n];
    outm = malloc(2*(*nout) * sizeof(int));
    for (i = myrows[0]; i < myrows[1]; i++) {
        outrow = cumuls[i];
    ...
}
```

num1s 数组在 single pragma 内部使用，但在其之前刚刚计算完成。因此我们需要在 pragma 之前插入一个屏障，以确保 num1s 已就绪。

同样，**single** pragma 计算 **cumuls**，它在 pragma 之后被所有线程使用。因此在 pragma 之后需要一个屏障，但 OpenMP 会在那里为我们插入一个隐式屏障，所以我们不需要显式屏障。

请注意，第 5.2.1 节程序中使用的 OpenMP 构造在当前示例中已缺失——即 **omp for** pragma。在这里，我们特意将某些线程分配给邻接矩阵的某些（连续）行，而 **omp for** pragma 无法为我们提供这一点。

## 5.5 示例：邻接矩阵，可由 R 调用的代码

典型的应用场景可能是分析师出于便利考虑用 R 编写大部分代码，但将并行部分用 C/C++ 编写以最大化速度。最常见的接口是 R 函数 `.C()`、`.Call()` 和 `Rcpp`。我们将在此说明该表示法，修改我们在第 5.4.1 节中用于转换邻接矩阵的先前代码。

### 5.5.1 代码，适用于 .C()

适用于 `.C()` 接口的代码如下。

```
// AdjMatXformForR.c

#include <R.h>
#include <omp.h>
#include <stdlib.h>

// transgraph() does this work
// arguments:
// adjm: the adjacency matrix (NOT assumed
// symmetric), 1 for edge, 0 otherwise;
// note: matrix is overwritten
// np: pointer to number of rows and
// columns of adjm
// nout: output, number of rows in
// returned matrix
// outm: the converted matrix
```

```
void findmyrange(int n,int nth,int me,int *myrange)
{
 int chunksize = n / nth;
 myrange[0] = me * chunksize;
 if (me < nth-1)
  myrange[1] = (me+1) * chunksize - 1;
 else myrange[1] = n - 1;
}
```

```
void transgraph(int *adjm, int *np, int *nout,
 int *outm)
{
 int *num1s, // i-th element will be the number
 // of 1s in row i of adjm
 *cumuls, // cumulative sums in num1s
 n = *np;
 #pragma omp parallel
 {
 int i,j,m;
 int me = omp_get_thread_num(),
 nth = omp_get_num_threads();
 int myrows[2];
 int tots[1];
 int outrow, num1si;
 #pragma omp single
 {
 num1s = malloc(n*sizeof(int));
 cumuls = malloc((n+1)*sizeof(int));
 }
 findmyrange(n,nth,me,myrows);
 for (i = myrows[0]; i <= myrows[1]; i++) {
 tots[0] = 0; // number of 1s found in this row
 for (j = 0; j < n; j++) {
 if (adjm[n*j+i] == 1) {
 adjm[n*(tots[0]++)+i] = j;
 }
 }
 num1s[i] = tots[0];
 }
 #pragma omp barrier
 #pragma omp single
 {
 // cumuls[i] will be tot 1s before
 // row i of adjm
 cumuls[0] = 0;
 // now calculate where the output of each
```

```
// row in adjm should start in outm
for (m = 1; m <= n; m++) {
    cumuls[m] = cumuls[m-1] + num1s[m-1];
}
*nout = cumuls[n];
}
int n2 = n * n;
for (i = myrows[0]; i <= myrows[1]; i++) {
    // current row within outm
    outrow = cumuls[i];
    num1si = num1s[i];
    for (j = 0; j < num1si; j++) {
        outm[outrow+j] = i + 1;
        outm[outrow+j+n2] = adjm[n*j+i] + 1;
    }
}
}
}
```

我们本可以在此处定义 main() 函数，但相反，我们将很快从 R 调用此代码，如下文所示。

### 5.5.2 编译与运行

在编写包含我们将从 R 调用的函数 f() 的 C 文件 y.c 时，可以使用 R 从 shell 命令行进行编译：

```
R CMD SHLIB y.c
```

这将生成一个可在运行时加载的库文件。例如，在 Linux 或 Mac 系统上，将创建文件 y.so（Windows 上对应的可能是 y.dll）。然后我们从 R 加载它：

```
> dyn.load( "y.so" )
```

之后可以以某种方式从 R 调用 f()，例如使用 .C() 或 .Call()。我们已将上述代码编写为与更简单的接口 .C() 兼容，其形式为

```
> .C("f", our arguments here)
```

一种更复杂但更强大的调用形式 .Call() 也可用，将在下文讨论。

文件 y.c 必须包含 R 头文件：

```
#include <R.h>
```

通过 R CMD SHLIB 编译的好处通常是我们不必担心头文件的位置，也不必担心库文件。但如果代码使用 OpenMP，事情会稍微复杂一些，这种情况下我们必须告知编译器。我们可以通过设置适当的环境变量来实现这一点。例如，对于 C 代码和 bash shell，我们会发出 shell 命令

```
% export SHLIB_OPENMP_CFLAGS=-fopenmp
```

以下是一个示例运行，同样在 R 交互式 shell 中，C 文件为 AdjMatXformForR.c：

```
n <- 5
dyn.load("AdjMatXformForR.so")
a <- matrix(sample(0:1, n^2, replace=T), ncol=n)
out <- .C("transgraph", as.integer(a), as.integer(n),
    integer(1), integer(2*n^2))
```

将此最后一行与 transgraph() 的签名进行比较：

```
void transgraph(int *adjmat, int *np, int *nout, int *outm)
```

请注意以下几点：

- 返回值必须为 void 类型，实际上返回值是通过参数传递的，在此例中为 nout（输出矩阵的行数）和 outm（输出矩阵本身）。
- 所有参数都是指针。
- 我们的 R 代码必须为输出参数分配空间。

关于最后一点，不再需要让我们的 C 代码为输出矩阵分配内存，如在第 5.4 节中所做的那样。在此，我们在调用前将该矩阵设置为最坏情况下的大小，如我们在 Rdsn 版本中所做的那样。

因此，以下是一个测试运行：

```
> n <- 5
> dyn.load("AdjMatXformForR.so")
> a <- matrix(sample(0:1,n^2,replace=T),ncol=n)
> out <- .C("transgraph",a=as.integer(a),as.integer(n),
+         integer(1),integer(2*n^2)),
+ out
[[1]]
 [1] 0 0 0 0 1 0 3 0 1 4 3 4 0 0 3 4 1 0 0 4 1 1 0 1 1
[[2]]
[1] 5
[[3]]
[1] 14
[[4]]
 [1] 1 1 1 1 2 2 3 3 4 4 5 5 5 5 0 0 0 0 0 0 0 0 0 0 1
2 4 5 1 4 5 1 2 5 1 2 4
[39] 5 0 0 0 0 0 0 0 0 0 0
```

如您所见，.C() 的返回值是一个 R 列表，包含 transgraph() 每个参数的一个元素，包括输出参数。

请注意，默认情况下，所有输入参数都会被复制，因此对它们的任何更改仅在输出列表中可见，而不会体现在原始参数中。这里 out[[1]] 与输入矩阵 a 不同：

```
> a
  [,1] [,2] [,3] [,4] [,5]
[1,]    1    1    0    1    1
[2,]    1    0    0    1    1
[3,]    1    0    0    0    0
[4,]    0    1    0    0    1
[5,]    1    1    0    1    1
```

数据复制可能会导致一定的减速，并且可以禁用，但 R 开发团队不鼓励这种用法。

我们的输出矩阵 out[[4]] 以线性形式难以阅读。让我们将其显示为矩阵，同时请记住，我们的另一个输出变量 out[[3]] 告诉我们输出矩阵中有多少（实际）行：

```
> (nout <- out[[3]])
[1] 14
```



> o4 <- out( [4] )
> om <- matrix(o4, ncol=2)
> om[1:nout ]
     [,1] [,2]
[1,] 1 1
[2,] 1 2
[3,] 1 4
[4,] 1 5
[5,] 2 1
[6,] 2 4
[7,] 2 5
[8,] 3 1
[9,] 4 2
[10,] 4 5
[11,] 5 1
[12,] 5 2
[13,] 5 4
[14,] 5 5

### 5.5.3 分析

那么，这个版本有什么变化？大部分变化是由于R和C之间的差异造成的。

最重要的是，R对矩阵使用列主序存储而C使用行主序（第2.3节）这一事实意味着我们的大量新代码必须“反转”旧代码。例如，这一行

```
outm[2*(outrow+j)*i] = adjm[n*i+j] ;
```

在原始代码中现在变为

```
int n2 = n * n;
...
outm[outrow*j+n2] = adjm[n*j+i] + 1 ;
```

### 5.5.4 面向 Rcpp 的代码

从R调用C/C++代码的另一种主要方式是通过.Call()函数。它被认为比.C()更高级，但也复杂得多。不过，这种复杂性可以通过使用Rcpp包在很大程度上对程序员隐藏，事实上，净结果是Rcpp路径实际上比使用.C()更容易。

下面是我们之前代码的Rcpp版本：

```
// AdjRcpp.cpp

#include <Rcpp.h>
#include <omp.h>

// the function transgraph() does the work
// arguments:
// adjm: the adjacency matrix (NOT assumed
// symmetric), 1 for edge, 0 otherwise;
// note: matrix is overwritten
// return value: the converted matrix

// finds the chunk of rows this thread will process
void findmyrange(int n,int nth,int me,int *myrange)
{ int chunksize = n / nth;
  myrange[0] = me * chunksize;
  if (me < nth-1)
    myrange[1] = (me+1) * chunksize - 1;
  else myrange[1] = n - 1;
}

RcppExport SEXP transgraph(SEXP adjm)
{ int *numls, // i-th element will be the number
    // of ls in row i of adjm
    *cumulls, // cumulative sums in numls
    n;
  Rcpp::NumericMatrix xadjm(adjm);
  n = xadjm.nrow();
  int n2 = n*n;
  Rcpp::NumericMatrix outm(n2,2);

#pragma omp parallel
{ int i,j,m;
  int me = omp_get_thread_num(),
      nth = omp_get_num_threads();
  int myrows[2];
  int totls;
  int outrow,numlsi;
#pragma omp single
{
numls = (int *) malloc(n*sizeof(int));
cumulls = (int *) malloc((n+1)*sizeof(int));
}
findmyrange(n,nth,me,myrows);
for (i = myrows[0]; i <= myrows[1]; i++) {
// number of 1s found in this row
totls = 0;
for (j = 0; j < n; j++) {
if (xadjm(i,j) == 1) {
xadjm(i, (totls++)) = j;
}
}
numls[i] = totls;
}
#pragma omp barrier
#pragma omp single
{
// cumulls[i] will be tot 1s before row
// i of xadjm
cumulls[0] = 0;
// now calculate where the output of each
// row in adjm should start in outm
for (m = 1; m <= n; m++) {
cumulls[m] = cumulls[m-1] + numls[m-1];
}
}
for (i = myrows[0]; i <= myrows[1]; i++) {
// current row within outm
outrow = cumulls[i];
numlsi = numls[i];
for (j = 0; j < numlsi; j++) {
outm(outrow+j,0) = i + 1;
outm(outrow+j,1) = xadjm(i,j) + 1;
}
}
}
Rcpp::NumericMatrix outmshort =
outm(Rcpp::Range(0, cumulls[n]-1),
     Rcpp::Range(0, 1));
return outmshort ;
}
```

### 5.5.5 编译与运行

我们仍将运行R CMD SHLIB进行编译，但在这种情况下需要指定更多库。在bash shell中，我们可以运行

```
export R_LIBS_USER=/home/nm/R
export PKG_LIBS="-lgomp"
export PKG_CXXFLAGS="-fopenmp -I/home/nm/R/Rcpp/include"
```

第一条命令让R知道我们的R包在哪里，在这里是Rcpp包。第二条说明我们需要链接gomp库，它用于OpenMP，第三条既提醒编译器注意OpenMP指令，又包含Rcpp头文件。

请注意，最后一条export假设我们的源代码是C++，如下文所示的文件名.cpp后缀所示。由于C是C++的子集，我们的代码可以是纯C，但我们将其作为C++呈现。

然后我们运行

```
R CMD SHLIB AdjRcpp.cpp
```

这会生成一个.so文件或等效文件，与之前一样。下面是一个示例运行：

```
> library(Rcpp) # don't forget to do this FIRST
> dyn.load("AdjRcpp.so")
> m <- matrix(sample(0:1,16,replace=T),ncol=4)
> m
 [,1] [,2] [,3] [,4]
[1,] 1 1 1 0
[2,] 1 1 0 1
[3,] 1 1 0 0
[4,] 1 0 0 1
> .Call("transgraph", m)
 [,1] [,2]
[1,] 1 1
[2,] 1 2
[3,] 1 3
[4,] 2 1
[5,] 2 2
[6,] 2 4
[7,] 3 1
[8,] 3 2
[9,] 4 1
[10,] 4 4
```

果然，我们使用.Call()而不是.C()。请注意，这里只有一个参数m，而不是之前的五个参数，而且结果实际上在返回值中，而不是在某个参数中。换句话说，尽管.Call()比.C()更复杂，但使用Rcpp使一切比在.C()下简单得多。此外，Rcpp允许我们编写C/C++代码，仿佛使用了列主序，与R一致。难怪Rcpp变得如此流行！

### 5.5.6 代码分析

使用.Call()（包括通过Rcpp）的核心是SEXP（“S-expression”，暗示R在s语言中的根源）的概念。在R内部，SEXP是指向包含给定R对象及其相关信息的C结构体的指针。例如，R矩阵的内部存储将由一个结构体组成，该结构体保存矩阵的元素及其行数和列数。正是这种将数据和元数据封装到结构体中的方式，使我们在transgraph()的新版本中只能有一个参数：

```
RcppExport SEXP transgraph(SEXP adjm)
```

RcppExport术语将在稍后解释。但首先，请注意，输入参数adjm和返回值都是SEXP类型。换句话说，输入是一个R对象，输出也是一个R对象。在上面的运行示例中，

```
> .Call("transgraph", m)
```

输入是R矩阵m，输出是另一个R矩阵。

.Call()中的机制是为C设置的，C++用户（包括上面示例中的我们）需要一行类似

```
extern "C" transgraph;
```

在C++代码中。RcppExport术语是对程序员的便利，实际上是

```
#define RcppExport extern "C"
```

现在，让我们看看还做了哪些更改。考虑这些行：

```
Rcpp::NumericMatrix xadjm(adjm);
n = xadjm.nrow();
int n2 = n*n;
Rcpp::NumericMatrix outm(n2, 2);
```

Rcpp有自己的向量和矩阵类型，充当R中这些类型与C/C++中相应数组之间的桥梁。上面的第一行从我们的原始R矩阵adjm创建了一个Rcpp矩阵xadjm。（实际上，没有分配新内存空间；这里xadjm只是指向存储adjm的结构体数据部分的指针。）前面提到的封装体现在Rcpp矩阵具有内置方法nrow()这一事实，我们在这里使用它。然后我们创建一个新的n^2 x 2 Rcpp矩阵outm，它将作为我们的输出矩阵。与之前一样，我们考虑最坏情况，即输入矩阵全为1。

Rcpp在矩阵代码方面确实大放异彩。回顾第5.4.2节开头的讨论。在这个邻接矩阵代码的早期版本中，无论是独立C版本还是R可调用版本，我们都被迫使用一维下标，尽管在处理二维数组，例如

```
if (adjm[n*i+j] == 1) {
```

这是因为C/C++中的普通二维数组必须在编译时声明列数，而在此应用中，此类信息直到运行时才知晓。这对于面向对象结构（如C++标准模板库（STL）和Rcpp中的结构）不是问题。

现在，有了Rcpp，我们可以使用真正的二维索引，尽管使用括号而不是方括号：

```
if (xadjm(i, j) == 1) {
```

不过，请注意，Rcpp下标遵循C/C++风格，从0开始而不是R中的1。代码中的“+1”

```
outm(outrow+j,1) = xadjm(i,j) + 1;
```

，我们插入邻接矩阵中的某个列号，这是为了消除这一差异所必需的。

仍然可以使用方括号进行一维索引，但请记住，Rcpp使用列主序以与R兼容。

其余大部分代码保持不变，除了返回值：

```
Rcpp::NumericMatrix outmshort =
outm(Rcpp::Range(0, cumulls[n]-1), Rcpp::Range(0, 1));
return outmshort;
```

与之前一样，我们为**outm**分配了空间以允许最坏情况，即需要n^2行。通常，邻接矩阵中的1远少于n^2个，因此**outm**中的最后几行填充了0。在这里，我们将非零行复制到一个新的**Rcpp**矩阵**outmshort**中，然后返回它。

总的来说，**Rcpp**使我们的代码更简单、更易于编写：我们的参数更少，参数采用显式R对象形式，我们不需要处理行主序与列主序的问题，而且我们的结果以确切的所需R对象返回，而不是作为返回的R列表的一个组件。

### 5.5.7 高级Rcpp

撰写本文时，**Rcpp**正变得越来越多功能，提供了几种设置代码的方式，而不仅仅是这里介绍的最基本方法。

一项高级功能（许多人会认为它是基础而非高级）是Rcpp属性，它能实现更简单的代码，尽管需要额外的构建步骤。例如，**transgraph()**中的参数**adjm**可以声明为**Rcpp::NumericMatrix**类型，而不是**SEXP**。这会更清晰，并省去我们创建额外变量**xadjm**的麻烦。

另一个示例是Rcpp _语法糖_，它神奇地允许你向C++添加一些R风格的语法，非常好！

## 5.6 C中的加速

那么，让我们检查一下在C中运行是否确实能在并行环境下比R好得多，如第1.1节所讨论的那样。

```
> n <- 10000
```



| 核心数 | 语言 | 时间 |
|---|---|---|
| 1 | R | 27.516 |
| 4 | R (Rdsm) | 7.783 |
| 4 | C (OpenMP) | 3.193 |

Table 5.3: 时间比较

```
> a <- matrix(sample(0:1, n^2, replace=T), ncol=n)
> system.time(out <- C("transgraph", as.integer(a),
+     as.integer(n), elapser(1), integer(2*n^2)))
user   system elapsed
5.692   0.852   3.193
```

汇集我们之前的计时结果，各种方法在表 5.3 中进行了比较。

## 5.7 运行时间与开发时间

检查表 5.3，我们看到从串行 R 到并行 R 将运行时间缩短了约 72%，而 OpenMP 的相应数字为 88%。可以肯定，OpenMP 版本实际上比并行 R 版本快两倍多。但是，*相对于串行 R 代码*，转向 C 相比并行 R 只带来了适度的改进。

因此，这里有一个第 1.1 节中介绍的“相当不错的并行性原则”的具体例证：如果我们愿意投入开发时间，用 C 运行确实可以带来回报，但这种回报可能不值得付出的努力。

## 5.8 进一步的缓存/虚拟内存问题

本书多次提到，缓存一致性事务（以及虚拟内存分页）确实会严重影响性能。结合第 2.3.4 节提出的观点，即同一代码的不同设计可能具有截然不同的内存访问模式，从而具有截然不同的缓存性能，我们看到在编写共享内存代码时必须注意这些问题。请记住，在多核环境下，由于缓存一致性问题（第 2.5.1.1 节），这一问题尤其严重。

为了使这一想法具体化，我们将研究两个用于原地矩阵转置的 OpenMP 程序。这是第一个：

```
// CacheRow.c
#include <omp.h>
#include <stdio.h>
#include <stdlib.h>
// translate from 2-D to 1-D indices
int onedim(int n,int i,int j) { return n * i + j; }
void transp(int *m, int n)
{
#pragma omp parallel
{
int i,j,tmp;
// walk through all the above-diagonal elements ,
// swapping them with their below-diagonal mates
#pragma omp for
for (i = 0; i < n; i++) {
for (j = i+1; j < n; j++) {
tmp = m[onedim(n,i,j)];
m[onedim(n,i,j)] = m[onedim(n,j,i)];
m[onedim(n,j,i)] = tmp;
}
}
}
}
int *m;
int main(int argc, char **argv)
{
int i,j;
int n = atoi(argv[1]);
m = malloc(n*n*sizeof(int));
for (i = 0; i < n; i++)
for (j = 0; j < n; j++)
m[n*i+j] = rand() % 24;
if (n <= 10) {
for (i = 0; i < n; i++) {
for (j = 0; j < n; j++) printf("%d ",m[n*i+j]);
printf("\n");
}
}
double starttime,endtime;
starttime = omp_get_wtime();
transp(m,n);
endtime = omp_get_wtime();
printf("elapsed time: %f\n",endtime-starttime);
if (n <= 10) {
for (i = 0; i < n; i++) {
for (j = 0; j < n; j++) {
printf("%d ",m[n*i+j]);
printf("\n");
}
}
}
}
```

代码相当直截了当。它逐行遍历矩阵，交换每行中对角线以上元素与其对应的对角线以下元素。

再次回顾，C 按行主序存储矩阵。因此，当上述代码遍历矩阵时，它会在同一缓存块中停留相当长的时间，也就是说，缓存性能相当好。我们这里只说“相当好”，因为对角线以下元素是按列遍历的，这对缓存性能并不有利。尽管如此，这个代码似乎仍然会比第二个版本表现更好：

```
// CacheWave.c
#include <omp.h>
#include <stdlib.h>
#include <stdio.h>
// translate from 2-D to 1-D indices
int onedim(int n,int i,int j) { return n * i + j; }
void trade(int *m,int n,int i,int j) {
int tmp;
tmp = m[onedim(n,i,j)];
m[onedim(n,i,j)] = m[onedim(n,j,i)];
m[onedim(n,j,i)] = tmp;
}
void transp(int *m, int n)
{ int n1 = n - 1;
  int n2 = 2 * n - 3;
  #pragma omp parallel
  { int w,j;
    int row, col;
    #pragma omp for
    // w is wavefront number, indexed across
    // top row, bottom row
    // we move from northeast to southwest
    // within diagonals
    for (w = 1; w <= n2; w++) {
      if (w < n) {
        row = 0;
        col = w;
      } else {
        row = w - n1;
        col = n1;
      }
      for (j = 0; ; j++) {
        if (row > n1 || col < 0) break;
        if (row >= col) break;
        trade(m,n,row++,col--);
      }
    }
  }
}
int *m;
int main(int argc, char **argv)
{ int i, j;
  int n = atoi(argv[1]);
  m = malloc(n*n*sizeof(int));
  for (i = 0; i < n; i++)
    for (j = 0; j < n; j++)
      m[n*i+j] = rand() % 24;
  if (n < 10) {
    for (i = 0; i < n; i++) {
      for (j = 0; j < n; j++)
        printf("%3d ", m[n*i+j]);
      printf("\n");
    }
  }
  double starttime, endtime;
  starttime = omp_get_wtime();
  transp(m,n);
  endtime = omp_get_wtime();
  printf("elapsed time: %f\n",endtime-starttime);
  if (n <= 10) {
    for (i = 0; i < n; i++) {
      for (j = 0; j < n; j++) {
        printf("%d ",m[n*i+j]);
        printf("\n");
      }
    }
  }
}
```

此版本采用*波前*方法。在这里，`for` 循环的每次迭代不再处理不同的行，而是每次迭代都涉及不同的“东北到西南”反对角线。例如，考虑 `transp()` 中外层 for 循环的迭代 `w = 3`。它将处理 `m[0,3]`、`m[1,2]`、`m[2,1]` 和 `m[3,0]`。

波前方法在矩阵算法中被广泛使用，可能非常有利。然而，在这个特定的应用中，从缓存角度来看，内存使用模式更为分散，人们怀疑由此产生的较低命中率会对性能产生不利影响。用大白话说：第二个版本应该更慢。

此外，我们猜测，使用的核心越多，两个程序版本之间的速度差异就越大。写入时的任何缓存未命中都可能导致其他缓存中的缓存操作，由于每个核心都有一个缓存，随着系统规模增长，我们的麻烦应该会加剧。

表 5.4 所示的计时实验证实了这一点。矩阵大小为 25000x25000。我们立即看到，在编写代码时注意缓存影响确实是有回报的。果然，使用的核心越多，两个代码版本之间的运行时间比率就越差。

花时间真正优化代码的程序员可能会更进一步，例如担心*伪共享*。假设我们的代码写入变量 `x`，从而使该特定缓存块失效——请回顾，这意味着*整个*块。另一个变量 `y` 的一个完全正常的副本可能位于同一块中。

| 核心数 | 按行 | 波前 | 比率 |
|---|---|---|---|
| 4 | 9.119054 | 10.767355 | 0.8469168 |
| 8 | 4.874676 | 6.173957 | 0.7895546 |
| 16 | 2.586739 | 3.545786 | 0.7295249 |

Table 5.4: 计时：同一应用程序，不同内存模式

位于同一块中。然而，现在对 y 的访问将触发不必要且昂贵的缓存一致性操作，因为 y 位于一个“坏”块中。

可以通过在 x 和 y 的声明之间插入填充来避免这种灾难，例如

```
int x,w[63],y; // all assumed global
```

如果我们的缓存块大小为 512 字节，即 64 个 8 字节整数，那么 y 在内存中应位于 x 之后 512 字节处，因此不在同一块中。

## 5.9 OpenMP 中的归约操作

归约是并行计算中非常常见的操作，即从许多值中计算出一个总计或其他单个数值。除了求和，我们还可以计算最小值、最大值等等。大多数并行计算编程语言和库都包含某种归约结构。例如，本书前面提到过，R 有一个 Reduce() 函数，大多数消息传递系统也有类似功能。OpenMP 也提供此功能，我们将在本节中看到。

### 5.9.1 示例：相互入链

在这里，我们再次回顾第 1.4 节中的相互出链问题。在此情况下，我们将计算入链，部分是为了变化，也是为了在第 5.9.2 节中关于缓存的观点。





#### 5.9.1.1 代码

```
// MutInLinks.cpp
// mutual in-links prevalence computation
// input is a graph adjacency matrix, element (i,j)
// being 1 or 0, depending on whether there is an
// edge from vertex i to vertex j
// we find the total number of mutual in-links , over
// all possible pairs of vertices
#include <Rcpp.h>
#include <omp.h>
// count number of mutual inlinks among vertices
// j > i with vertex i, in the matrix xa of type
// Rcpp::NumericMatrix
int do_one_i(Rcpp::NumericMatrix xa,int i)
{
    int nr = xa.nrow();
    int nc = xa.ncol();
    int sum = 0,j,k;
    if (i >= nc - 1) return 0;
    for (j = i+1; j < nc; j++) {
        for (k = 0; k < nr; k++) sum += xa(k,i) * xa(k,j);
    }
    return sum;
}
RcppExport SEXP ompmutin(SEXP adj , SEXP nth)
{
    Rcpp::NumericMatrix xadj(adj);
    int nr = xadj.nrow();
    int nc = xadj.ncol();
    // set number of threads
    int nthreads = INTEGER(nth)[0];
    omp_set_num_threads(nthreads);
    // simplest approach
    int tot,i;
    #pragma omp parallel for reduction(+:tot)
    for (i = 0; i < nc; i++)
        tot += do_one_i(xadj,i);
    return Rcpp::wrap(tot);
}
```

#### 5.9.1.2 示例运行

```
> dyn.load("MutInlinks.so")
> m <- matrix(sample(0:1, 25, replace=T),ncol=5)
> m
   [,1] [,2] [,3] [,4] [,5]
[1,]    0    1    1    1    0
[2,]    1    0    0    1    1
[3,]    1    0    0    1    0
[4,]    1    1    1    0    0
> library(Rcpp)
> .Call("ompmutin",m,as.integer(2))
[1] 11
```

请注意，在调用中需要写入 2，即 as.integer(2)。这不是 Rcpp 的问题；相反，问题是 R 将常量 2 视为 double 类型。

#### 5.9.1.3 分析

此处可以看到 OpenMP 的 reduction 子句：

```
#pragma omp parallel for reduction(+:tot)
for (i = 0; i < nc; i++)
    tot += do_one_i(xadj,i);
```

在这个 pragma 中，首先要注意，在这种情况下，我们的 for 子句伴随着 parallel 和 reduction 子句。前者仅仅是为了节省输入。代码

```
#pragma omp parallel
...
#pragma omp for
```

可以更紧凑地写成

```
#pragma omp parallel for
```

但这里对我们来说，**reduction** 子句是新的。在这种情况下，

```
reduction(+:tot)
```

指定我们将计算一个求和(+)，将其存储在变量 **tot** 中，并以"安全"的方式执行，其含义如下。请仔细注意，可能会出现多个线程同时执行

```
tot += do_one_i(xadj, i);
```

同时，从而存在竞态条件（第 4.6.1 节）的风险。我们需要上述语句以原子方式执行。

我们可以使用 OpenMP 的 **critical** pragma（第 5.2.1 节）来避免这种情况，但好的是，当我们指定 **reduction** 时，OpenMP 会在幕后为我们完成所有这些工作。OpenMP 会为各个线程设置 **tot** 的独立副本，然后在退出循环时将它们原子地合并到"真实"的 **tot** 中，但同样，我们无需担心这个问题。

## 5.9.2 缓存问题

每当发现程序运行缓慢时，首要嫌疑对象就是缓存行为。这种怀疑往往是成立的。

## 5.9.3 行与列

请记住，R 使用列优先矩阵存储，因此同一列中的元素是连续存储的。这意味着相互入链应用的缓存行为应该比相互出链应用更好，因为在前者中，我们的代码（至少在简单直接的实现中）遍历的是列而不是行。

这也意味着，如果我们感兴趣的是出链，那么在进行分析之前对邻接矩阵进行转置可能是值得的。这本身需要一些时间，但如果我们将对矩阵进行大量分析，且这些算法通常也会遍历行，那么这种成本可能是值得的。

## 5.9.4 处理器亲和性

请回顾第 2.6 节，当一个线程在某个核心上开始一个时间片时，该核心的缓存可能不包含对该线程有用的任何内容。然后需要重建缓存内容，在一段时间内会导致大量缓存未命中，从而减慢速度。

因此，能够将某些线程分配到某些核心上是可取的，这被称为指定 *处理器亲和性*。例如，如果你使用 `gcc` 编译器，可以为此设置环境变量 GOMP_CPU_AFFINITY。或者，在 OpenMP 程序内部可以调用 `sched_setaffinity()`。有关详细信息，请查阅系统文档。

## 5.10 调试

大多数调试工具都有能力跟踪特定线程。这里我们将使用 GDB。

### 5.10.1 GDB 中的线程命令

首先，在 GDB 下运行程序时，新线程的创建会被宣布，例如：

```
(gdb) r 100 2
Starting program: /home/primes 100 2
[New Thread 16364 (LWP 26676)]
[New Thread 16365 (LWP 26677)]
[New Thread 16366 (LWP 26677)]
[New Thread 16368 (LWP 26678)]
[New Thread 32771 (LWP 26678)]
```

你可以像往常一样执行 backtrace (bt) 等操作。以下是一些与线程相关的命令：

- `info threads` (提供所有当前线程的信息)
- `thread 3` (切换到线程 3)
- `break 88 thread 3` (当线程 3 到达源代码第 88 行时停止执行)
- `break 88 thread 3 if x==y` (当线程 3 到达源代码第 88 行且变量 x 和 y 相等时停止执行)

### 5.10.2 在从 R 调用的 C/C++ 代码上使用 GDB

基本思路如下：

- 在 GDB 下启动 R 本身。
- 在要调试的 C/C++ 函数处设置断点。
- 向 GDB 发出 r ("run") 命令，进入 R 提示符。
- 如果使用 Rcpp，请先加载它。
- 调用 dyn.load() 以加载 C/C++ 代码。
- 运行 .Call()，导致 GDB 在所需的 C/C++ 函数处停止。
- 然后像往常一样使用 GDB。

以下是第 5.2.1 节代码中的一个示例。

```
% R -d gdb
GNU gdb (GDB) 7.5.91.20130417-cvs-ubuntu
...
(gdb) b burst
Function "burst" not defined.
Make breakpoint pending on future shared library load? (y or [n]) y
Breakpoint 1 (burst) pending.

Breakpoint 1 (burst) pending.
(gdb) r
Starting program: /usr/local/lib/R/bin/exec/R
[Thread debugging using libthread_db enabled]
Using host libthread_db library "/lib/i386-linux-gnu/libthread_db.so.1".
R version 3.0.1 (2013-05-16) -- "Good Sport"
...
dyn.load("Burst.so")
> .C("c_sample(0,1,00,replace=T)
> .Call("burst", x, as.integer(100), as.integer(10))
Breakpoint 1, burst (x=0x86c6c28, nx=411814546, k=141249936, startmax=0x0,
    endmax=0x8617748, maxval=0x83b8938) at Burst.c:27
27              {
(gdb) n
42              nth = omp_get_num_threads();
...
```

## 5.11 Intel 线程构建块 (TBB)

撰写本文时（2015 年春季），作为线程的更高级接口，与 OpenMP 最接近的竞争对手是 TBB，这是 Intel 开发的开源库。以下是一些优点和缺点：

- 由于工作窃取（第 5.3.2 节）以及可能更好的缓存行为，TBB 代码在某些情况下可获得更好的性能。
- TBB 不需要特殊的编译器能力，例如与 OpenMP 形成对比，OpenMP 要求编译器理解 OpenMP pragma。
- TBB 比 OpenMP 提供更大的灵活性，但代价是复杂性显著增加。

关于最后一点，TBB 要求使用 C++ 函数对象（functors），它们是以结构体或类形式出现的函数对象。我们将在第 7 章的 Thrust 上下文中使用它们，但函数对象只是 TBB 增加的复杂性的开端。

例如，以 reduction 为例。TBB 中提供了一个函数 `tbb::parallel_reduce()`，但它不仅要求定义一个“普通”函数对象，还要求定义一个与结构体或类关联的第二个函数，名为 `join()`。

除了通过 Thrust 间接使用 TBB 外，本书不会涵盖 TBB。但是，如果你是一名优秀的 C++ 程序员，可能会发现 TBB 结构很有趣且强大。本章介绍的 OpenMP 原则应该为你提供一个良好的起点。

## 5.12 无锁同步

请记住，锁和屏障是“必要的恶”。我们确实需要它们（或等价物）来确保程序的正确执行，但它们会减慢速度。例如，我们说锁变量，或它们所保护的临界区，会在使用它们的区域将程序串行化，也就是说，它们将其并行特性改为串行；一次只允许一个线程进入临界区，因此执行暂时是串行的。而且对锁的竞争会导致大量缓存一致性事务，无疑会拖累性能。因此，如果可能，应始终尝试找到巧妙的方法来避免锁和屏障。

做到这一点的一种方法是利用硬件。现代处理器通常包含各种硬件辅助功能，以使同步更高效。

例如，Intel 机器允许一条机器指令前加上一个称为 lock 前缀的特殊字节。它指示硬件在给定指令执行期间锁定系统总线——因此执行



是原子的。（需要注意的是，这个前缀——一种硬件操作——名为**lock**，不应与软件中的锁变量混淆。）

在临界区方法下，原子地给 **y** 加 1 的代码大致如下：

```
lock   the lock
add    $1, y
unlock the lock
```

相比之下，我们可以用一条机器指令完成所有这些操作：

```
lock add $1, y
```

OpenMP 包含一个 **atomic** pragma，我们可以在上面的示例中通过以下代码使用它：

```
#pragma omp atomic
y++;
```

这指示编译器尝试寻找类似上面的 **lock** 前缀的硬件结构来实现互斥，而不是采用效率较低的临界区路径。

此外，C++ 标准模板库包含相关结构，例如函数 **fetch_add()**，它同样指示编译器尝试为上面的更新总和示例寻找原子硬件解决方案。这一想法在 C++11 中得到了进一步推进。

# 第 6 章

# 共享内存范式：GPU

## 6.1 概述

视频游戏市场利润丰厚，因此行业开发出了速度越来越快的显卡，以处理速度越来越快、画面细节越来越丰富的视频游戏。这些实际上是并行处理硬件设备，因此在 2003 年左右，一些人开始思考是否可以将它们用于非图形应用程序的并行处理。这种编程被称为 _GPGPU_，即图形处理器上的通用编程，后来简称为 GPU 编程。

最初这很麻烦。人们需要想出巧妙的方法，将自己的应用程序映射到某种图形问题上，即伪装自己的问题，使其看起来像是在进行图形计算。尽管开发了一些高级接口来自动化这种转换，但有效的编码仍需要对图形原理有一定的理解。

但当前一代 GPU 将图形操作分离出来，现在由在熟悉的共享内存线程模型下运行的多处理器元素组成。诚然，有效的编码仍需要深入了解硬件，但至少这是（多少有点）熟悉的硬件，不需要图形知识。

此外，与多核机器不同，多核机器一次只能有效运行少数几个线程，例如四核机器上的四个线程，GPU 可以一次很好地运行 *数百或数千* 个线程。这带来了各种限制，但你可以看到这里有着极佳的加速潜力。

这里我们将重点介绍 NVIDIA 的 GPU 系列。（为简洁起见，此处的介绍通常会提到“GPU”而非“NVIDIA GPU”，但后者是隐含的。）它们使用一种称为 CUDA 的 C/C++ 扩展进行编程，为此已开发出各种 R 接口。因此，与第 5 章中的 OpenMP 一样，我们再次有了第 1.1 节中介绍的 R-X 概念的一个实例。

要运行此处的示例，你需要一块支持 CUDA 的显卡，以及 CUDA 开发工具包。要检查你的 GPU 是否支持 CUDA，首先确定你拥有什么类型（例如，在 Linux 下运行 `/sbin/lspci` 或可能 `/usr/bin/lspci`），然后查看 NVIDIA 网站或 CUDA 维基百科条目。

CUDA 工具包可以从 NVIDIA 网站下载。它是免费的（尽管需要大约 1 GB 的磁盘空间）。

## 6.2 关于代码复杂性的另一说明

回顾第 3.3 节的讨论，其中指出高效的并行编程通常需要密切关注细节。这一点对 GPU 尤其适用，GPU 具有复杂的硬件结构，将在稍后介绍。因此，优化 CUDA 代码很困难。

另一个问题是，NVIDIA 正在不断向该硬件添加越来越多强大的功能。因此，我们面临一个“移动目标”，使优化更具挑战性（尽管已保持向后兼容性）。

另一方面，在第 4 章开头曾指出，在并行处理领域，速度与编程工作量之间始终存在权衡。在许多情况下，人们只需获得“足够好”的速度，而无需在编程上付出超人的努力，就感到满足了。

鉴于后一点，此处介绍的 CUDA 代码旨在保持简单的同时兼具良好的速度。但还有更多：

解决上述问题的一个重要方法是使用库。对于许多应用，已开发出非常高效的 CUDA 库，例如用于矩阵运算的 CUBLAS 库。此外，还开发了一些包含优秀 CUDA 代码的 R 包。这些方法的一大好处，与上述“移动目标”比喻相呼应，是随着 NVIDIA 硬件的发展，这些库通常会被更新。这样就无需你更新自己的 CUDA 代码。

## 6.3 本章目标

因此，本章将首先介绍直接用 CUDA 编写的示例，其复杂度相对较低，但速度相当不错。这些示例将发挥双重作用，介绍 CUDA

- (a) 适用于希望编写此类代码的人，以及
- (b) 说明硬件的工作原理，这对于仅使用库的人来说也至关重要。

## 6.4 NVIDIA GPU 和 CUDA 简介

如前所述，NVIDIA 硬件和 CUDA 编程面向线程和共享内存。目前为止还好，但这里有一些复杂之处，所以首先请做好迎接大量专业术语的准备：在 GPU（称为设备）上的执行是通过调用程序员编写的内核，从 CPU（称为主机）启动的。请注意，在此上下文中，术语“共享内存”现在指的是显卡上的内存，而不是 CPU 访问的内存；这种显卡内存称为全局内存。更令人困惑的是，实际上还有一种称为“共享内存”的东西，你会发现它实际上只是一个缓存。在启动过程中，程序员还会配置一些特殊结构，即网格和块，它们决定了线程的组织方式。所有这些将在接下来的几页中展开。

CUDA 库包含用于在设备上为数据对象分配空间的例程，以及用于在主机和设备之间双向传输数据的例程。请仔细注意：这种传输可能成为代码效率方面的瓶颈，因此必须谨慎使用。

### 6.4.1 示例：计算行和

先从一个简单的开始。下面是 CUDA 代码，它输入一个矩阵，并输出一个由矩阵行和组成的数组。

```
// RowSums.cu: simple illustration of CUDA

#include <stdio.h>
#include <stdlib.h>
#include <cuda.h>

// CUDA example: finds row sums of an integer
// matrix m

// find1elt() finds the row sum of one row of the
// nxn matrix m, storing the result in the
// corresponding position in the rowsum array rs;
// matrix is in 1-dimensional, row-major order

// this is the "kernel", which each thread on the
// GPU executes
__global__ void find1elt(int *m, int *rs, int n)
{
   // this thread will handle row # rownum
   int rownum = blockIdx.x;

   int sum = 0;
   for (int k = 0; k < n; k++)
      sum += m[rownum*n+k];
   rs[rownum] = sum;
}

// the remaining code is executed on the CPU
int main(int argc, char **argv)
{
   // number of matrix rows/cols
   int n = atoi(argv[1]);
   int *hm, // host matrix
       *dm, // device matrix
       *hrs, // host rowsums
       *drs; // device rowsums
   // size of matrix in bytes
   int msize = n * n * sizeof(int);
   // allocate space for host matrix
   hm = (int *) malloc(msize);
   // as a test, fill matrix with consec. integers
   int t = 0, i, j;
   for (i = 0; i < n; i++) {
       for (j = 0; j < n; j++) {
           hm[i*n+j] = t++;
       }
   }
   // allocate matrix space at device
   cudaMalloc((void **)&dm, msize);
   // copy host matrix to device matrix
   cudaMemcpy(dm, hm, msize, cudaMemcpyHostToDevice);
   // allocate host, device rowsum arrays
   int rssize = n * sizeof(int);
   hrs = (int *) malloc(rssize);
   cudaMalloc((void **)&drs, rssize);
   // set up threads structure parameters
   dim3 dimGrid(1, 1); // n blocks in the grid
   dim3 dimBlock(1, 1, 1); // 1 thread per block
   // launch the kernel
   find1elt<<<dimGrid, dimBlock>>>(dm, drs, n);
   // wait until kernel finishes
   cudaThreadSynchronize();
   // copy row vector from device to host
   cudaMemcpy(hrs, drs, rssize, cudaMemcpyDeviceToHost);
   // check results
   if (n < 10)
       for (int i = 0; i < n; i++) printf("%d\n", hrs[i]);
   // clean up, very important
   free(hm);
   cudaFree(dm);
   free(hrs);
   cudaFree(drs);
}
```

概述如下：

- 需要引入 CUDA 定义：

  `#include <cuda.h>`

- main() 函数像往常一样在 CPU 上运行。




- 核函数，在此例中为 findIelt()，在 GPU 上运行，并由前缀 __global__ 标识。

- 主机代码通过调用 cudaMalloc() 在设备内存中分配空间，并通过调用 cudaMemcpy() 在主机与设备之间传输数据。设备端的数据对所有线程都是全局的。

- 主机代码通过以下行启动核函数

```
dim3 dimGrid(n,1); // n blocks in the grid
dim3 dimBlock(1,1,1); // 1 thread per block
findIelt<<<dimGrid , dimBlock>>>(dm, drs , n);
```

- 每个线程执行核函数，处理共享输入矩阵的不同行，并将结果写入共享输出数组的不同元素。

除了主机/设备区别之外，上述描述听起来非常像普通的多线程编程。然而，在线程结构上存在重大差异。

GPU 上的线程被分解为块，所有块的总体称为网格。在启动核函数时，我们必须告诉硬件网格应有多少个块，以及每个块应有多少个线程。我们的代码

```
dim3 dimGrid(n,1); // n blocks in the grid
dim3 dimBlock(1,1,1); // 1 thread per block
```

指定每个网格 n 个块和每个块一个线程。也可以对网格和块施加虚拟的二维和三维结构，将在下文解释；在上述代码中，dimGrid(n,1) 中的 1 以及 dimBlock(1,1,1) 中的后两个 1 基本上是不使用此功能。每个块拥有多个线程的优势将在下文讨论。在这个简单的代码中，我们为矩阵的每一行分配一个单独的线程。

在核函数代码本身中，以下行

```
int rownum = blockIdx.x;
```

决定了特定线程将处理哪一行矩阵，如下所示。每个块和线程都有一个 ID，存储在程序员可访问的结构体 blockIdx 和 threadIdx 中，分别包含网格中的块 ID 和块中的线程 ID。由于在我们的例子中，我们设置了每个块只有一个线程，因此块 ID 实际上就是线程 ID。

.x 字段指块 ID 中的第一个坐标。块在网格中的“坐标”以及线程在块中的“坐标”仅仅是抽象。例如，如果有人在编程计算二维板材上的热流，程序员可能会发现为线程使用二维 ID 更清晰。但这并不对应硬件中的任何物理布局。

还需提及以下几点：

- 此类代码使用 CUDA 工具包中的 nvcc 编译，例如
% nvcc -o rowsums RowSums.cu

将生成可执行文件 rowsums。请注意，nvcc 是底层编译器（如 gcc）的包装器，因此后者的所有命令行选项均被保留。例如，添加 -g 选项将启用调试（尽管仅在主机上）。

CUDA 的标准源文件名后缀为 .cu。可以通过 -x 标志覆盖，例如
% nvcc -x cu -o rowsums RowSums.c

一个非常重要的选项是指定目标 GPU 架构。由于 NVIDIA 家族随时间演变，需要告诉编译器为某个特定成员或更高版本准备代码。这是通过 -arch 命令行标志指定的，例如
nvcc x.cu -arch=sm_11

告诉编译器我们需要计算能力（NVIDIA 术语）至少为 1.1 的代码，例如因为我们调用 CUDA 函数 atomicAdd()。

- 关于 GPU 架构的另一个问题是，早期型号不支持 double 类型。不过，至少在我的系统上，nvcc 会自动将 double 变量降级为 float，并显示警告消息。请注意，即使您的 GPU 支持 double，使用该类型也会减慢计算速度。

- 核函数只能具有 void 返回类型。因此，核函数必须通过其参数返回结果。

- 除核函数外，将在设备上运行的函数由前缀 __device__ 标识……这些函数可以有返回值。它们仅由核函数或其他设备函数调用。

顺便说一句，关于看似无害的代码

```
int *hm, // host matrix
*dm, // device matrix
```

这里显然 hm 是 CPU 上的内存地址。但是，尽管有注释，dm 并不是 GPU 上的内存地址。相反，dm 将指向 CPU 上的 C 结构体，该结构体的一个字段是我们矩阵在 GPU 上的地址。当然，CPU 和 GPU 的地址空间互不相关。2

### 6.4.2 NVIDIA GPU 硬件结构

> 买记分卡，在这里买记分卡！没有记分卡你就分不清球员——棒球比赛中小贩的经典叫卖

> 知彼知己——孙子，《孙子兵法》

如果不深入了解硬件，GPU 的巨大计算潜力就无法真正释放。这当然是并行处理领域的基本常识，但对于 GPU 编程来说至关重要。本节介绍硬件概览。3

#### 6.4.2.1 核心

GPU 由大量流式多处理器（SM）组成。由于每个 SM 本质上本身就是一台多核机器，可以说 GPU 是一台多多核机器。尽管 SM 独立运行，但它们共享相同的 GPU 全局内存。另一方面，与普通多核系统不同，屏障同步等设施非常有限（且缓慢）。

每个 SM 进而由若干个 _流处理器_（SP）组成——即单个核心。核心运行线程，与普通核心一样，但 SM 中的线程以同步步调运行，将在下文解释。

理解这种 SM/SP 层次结构的动机很重要：位于不同 SM 中的两个线程无法在屏障意义上相互同步。虽然这起初听起来像是一个缺点，但实际上是一个巨大的优势，因为不同 SM 中线程的独立性意味着硬件可以运行得更快。因此，如果 CUDA 应用程序员能够编写算法，使其包含某些独立的块，并且这些块可以分配给不同的 SM（我们将很快看到如何操作），那么这就是一个“胜利”。

#### 6.4.2.2 线程

如我们所见，在编写 CUDA 应用程序时，您将线程划分为称为块的组。要点如下：

- 硬件会将整个块分配给单个 SM，尽管多个块可以在同一个 SM 中运行。

- 同一块中的线程可以进行屏障同步。

- 同一块中的线程可以访问一种程序员管理的缓存，令人困惑地称为 _共享内存_。

- 硬件将每个块划分为 _线程束_，目前每个线程束 32 个线程。

- 线程调度以线程束为基础处理。当某些核心空闲时，这将以一组 32 个核心的形式发生。然后硬件会找到一个新的线程束在这些 32 个核心上运行。

- 线程束中的所有线程以同步步调运行相同的指令。在机器指令获取周期中，相同的指令将为线程束中的所有线程获取。然后在执行周期中，每个线程要么执行该特定指令，要么什么也不执行。什么也不执行的情况发生在分支情况下；见下文。

这是早期一些专用计算机（如 ILLIAC）中使用的经典单指令多数据流（SIMD）模式；在这里它被称为 _单指令多线程_（SIMT）。

了解硬件的工作方式后，程序员控制块大小和块数量，并通常编写代码以利用硬件的工作方式。

#### 6.4.2.3 线程分歧问题

线程执行的 SIMT 特性对性能有重大影响。考虑 if/then/else 代码会发生什么。如果线程束中的某些线程采用“then”分支，而其他线程走“else”方向，它们就无法以同步步调运行。这意味着一些线程必须等待，而其他线程执行。这使得该点的代码是串行而非并行的，这种情况称为线程分歧。正如一个 CUDA Web 教程所指出的，这可能是“性能杀手”。同一块中但不同线程束中的线程可以毫无问题地分歧。

#### 6.4.2.4 “硬件中的操作系统”

每个 SM 以时间分片方式运行线程，就像操作系统（OS）一样。然而，这种时间分片是在硬件中实现的，而不是像 OS 那样在软件中实现。（读者在继续之前可能希望复习第 2.6 节。）

“硬件 OS”在很大程度上与普通 OS 类似运行：

- 在普通 OS 中，线程被分配固定长度的时间片，以便线程轮流运行。在 GPU 的硬件 OS 中，线程束轮流运行，具有固定长度的时间片。

- 在普通 OS 中，如果线程到达输入/输出操作，OS 会在 I/O 待处理时挂起线程，即使它的时间片未用完。然后 OS 会运行其他线程，以避免在 I/O 所需的长时间内浪费 CPU 周期。

在 SM 中，类似的情况发生在存在长内存操作（访问全局内存）时。如果一组线程束需要访问全局内存，SM 将在内存访问待处理时调度其他线程束。（即使对于当前正在执行的线程束，硬件也一次只访问半个线程束的内存。）

硬件对线程的支持非常出色；从一个线程束切换到另一个线程束的上下文切换所需时间非常短，这与 OS 形成鲜明对比。



case。此外，如前所述，全局内存的长延迟可能通过拥有大量硬件可以分时共享的线程来解决，以隐藏该延迟；当一个 warp 正在从内存获取数据时，另一个 warp 可以执行，因此不会因长获取延迟而浪费时间。出于这些原因，CUDA 程序员通常使用大量线程，每个线程只执行少量工作——这与 OpenMP 之类的东西形成了鲜明对比。

#### 6.4.2.5 网格配置选择

在选择块数量和每块线程数量时，人们通常知道想要的线程数量（回顾，这可能远多于设备一次能物理运行的数量，这是出于改善内存延迟问题的考虑），因此配置主要归结为选择块大小。这是一门微妙的艺术，同样超出了本书的范围，但以下是注意事项的概述：

- 设备对块大小、每个 SM 上的线程数量等会有限制。（参见下文 6.4.2.9 节。）
- 由于调度是以 warp 为基础进行的，块大小应为 warp 大小的倍数，目前为 32。
- 希望利用所有 SM。如果块大小设置得太大，则并非所有 SM 都会被使用，因为一个块不能跨 SM 拆分。
- 如前所述，屏障同步只能在块级别有效进行。块越大，屏障延迟越多，因此可能希望使用较小的块。
- 另一方面，如果使用共享内存，这只能在块级别进行，高效使用可能表明应使用较大的块。
- 如果两个线程在做不相关的工作，或者做相同的工作但包含许多 if/else，如果它们在同一个块中，会导致大量线程分歧。在某些情况下，可能预先知道哪些线程会执行“if”，哪些会执行“else”，在这种情况下，如果可能，应将它们放在不同的块中。
- 一个常被引用的经验法则是每块线程数在 128 到 256 之间。

#### 6.4.2.6 GPU 中的延迟隐藏

在 6.4.1 节的代码示例中，我们为矩阵的每一行分配一个线程。这种细粒度并行程度可能会让习惯于经典共享内存编程的人感到惊讶。2.7 节确实指出，由于缓存效应等原因，拥有比核心更多的线程可能有好处，但在多核环境下，这仅仅意味着多出 *少数* 线程。相比之下，在 GPU 世界中，鼓励拥有大量线程，⁴ 以绕过 GPU 中的内存延迟问题：如果 GPU 操作系统感知到给定线程所需的内存访问可能会有相当大的延迟，则该线程会被挂起，并找到另一个线程来运行；通过拥有大量线程，我们确保操作系统能成功找到一个新线程来处理此事。这里我们使用了 *延迟隐藏*（2.5 节）。

还要注意，虽然上一段提到操作系统感知到 *某个* 线程面临内存延迟，但这是一种过度简化。由于线程是以 warp 为单位调度的，如果只有一个线程面临内存延迟，那么整个 warp 必须等待。

另一方面，这实际上是一个优点，具体如下。GPU 中的全局内存使用 *低位交错*，这意味着连续的内存地址在物理上存储在可同时访问的位置。此外，内存支持 *突发模式*，这意味着可以一次请求访问多个连续位置。

这意味着，如果我们能设计代码，使得连续线程访问内存中的连续位置，就能获得巨大的好处。在这种情况下，你可以明白为什么 NVIDIA 设计师明智地选择以 warp 组为单位安排线程执行，从而为我们提供了出色的延迟隐藏。

⁴ 不过，也有限制，设置过多线程的请求可能会失败。

#### 6.4.2.7 共享内存

如前所述，GPU 拥有少量的 *共享内存*，术语 *共享* 的意思是块中的线程共享该存储。与访问全局内存（位于芯片外）相比，访问共享内存既低延迟又高带宽。如前所述，其大小较小，因此程序员必须预测在任何给定时间，代码可能会反复访问哪些数据（如果有）。如果数据存在，代码可以将其从全局内存复制到共享内存，并访问后者，从而获得性能提升。本质上，共享内存是程序员管理的缓存。

共享内存在内核启动时作为第三个配置参数分配，例如：

```
sieve <<<dimGrid, dimBlock, psize>>>(dprimes, n, nth);
```

它需要在内核中声明，例如：

```
extern __shared__ int sprimes[];
```

#### 6.4.2.8 更多硬件细节

共享内存的使用细节超出了本书的范围。事实上，这里有太多内容，无法舒适地全部包含在内。

这一切都说明了为什么我们在 6.2 节中的讨论建议大多数用户要么（a）满足于编写“相当快但简单”的 CUDA 代码，要么（b）主要依赖于预优化 CUDA 代码库或与高质量 CUDA 代码交互的 R 代码库。

#### 6.4.2.9 资源限制

任何 CUDA 设备对块数量、每块线程数等都有限制。出于安全考虑，对 cudaMalloc() 的调用应伴随错误检查，例如：

```
if (cudaSuccess != cudaMalloc(...)) {...}
```

以下是打印一些选定资源限制的代码：

```
#include <cuda.h>
#include <stdio.h>

int main()
{
    cudaDeviceProp Props;
    cudaGetDeviceProperties(&Props, 0);
    printf("shared mem: %d\n", Props.sharedMemPerBlock);
    printf("max threads/block: %d\n", Props.maxThreadsPerBlock);
    printf("max blocks: %d\n", Props.maxGridSize[0]);
    printf("total Const mem: %d\n", Props.totalConstMem);
}
```

我在我的机器上编译并运行了该程序：

```
% nvcc -o cudaprops CUDAProperties.cu
% cudaprops
shared mem: 49152
max threads/block: 1024
max blocks: 65535
total Const mem: 65536
```

查阅 cudaGetDeviceProperties() 的文档以确定其他资源限制。

## 6.5 示例：相互入链问题

再次，我们的示例涉及我们的相互 Web 出链问题，最初在 1.4 节中介绍。以下是 GPU 上计算的一种方法，但与 5.9.1 节中所做的更改相同：我们现在查看入站链接。因此，我们正在寻找邻接矩阵列对之间 1 的匹配，而不是出链示例中的行。（或者等效地，假设我们对出链感兴趣，但以转置形式存储矩阵。）

做此更改的原因是，该示例将说明 6.4.2.6 节中讨论的 GPU 延迟隐藏原理。例如，考虑线程 3 和 4。在下面代码中的 "i"（即最外层）循环中，这两个线程将处理矩阵的连续列。由于 GPU 以同步方式运行这两个线程，并且存储是行主序的，线程 4 将始终访问与线程 3 相同行中的矩阵元素，但这两次访问是相邻元素。因此，我们可以真正利用内存芯片中的突发模式。

### 6.5.1 代码

```
// MutIn.cu: finds mean number of mutual inlinks,
// among all pairs of Web sites in our set; in
// checking (i,j) pairs, thread k will handle all i
// such that i mod toth = k, where toth is
// the number of threads
//
// usage:
//    mutin numvertices numblocks

#include <cuda.h>
#include <stdio.h>
#include <stdlib.h>

// block size is hard coded as 192
#define BLOCKSIZE 192

// kernel: processes all pairs assigned to
// a given thread
__global__ void procpairs(int *m, int *tot, int n)
{
    // total number of threads =
    // number of blocks * block size
    int toth = gridDim.x * BLOCKSIZE,
        // my thread number
        me = blockIdx.x * blockDim.x + threadIdx.x;
    int i, j, k, sum = 0;
    // various columns i
    for (i = me; i < n; i += toth) {
        for (j = i + 1; j < n; j++) { // all columns j > i
            for (k = 0; k < n; k++)
                sum += m[n * k + i] * m[n * k + j];
        }
    }
    atomicAdd(tot, sum);
}

int main(int argc, char **argv)
{
    int n = atoi(argv[1]),    // number of vertices
        nblk = atoi(argv[2]); // number of blocks
    // the usual initializations
    int *hm,    // host matrix
        *dm,    // device matrix
        htot,   // host grand total
        *dtot;  // device grand total
    int msize = n * n * sizeof(int);
```




hm = (int *) malloc(msize);
// as a test, fill matrix with random 1s and 0s
int i, j;
for (i = 0; i < n; i++) {
    hm[n * i + i] = 0;
    for (j = 0; j < n; j++) {
        if (j != i) hm[i * n + j] = rand() % 2;
    }
}
// more of the usual initializations
cudaMalloc((void **)&dm, msize);
// copy host matrix to device
cudaMemcpy(dm, hm, msize, cudaMemcpyHostToDevice);
htot = 0;
// set up device total and initialize it
cudaMalloc((void **)&dtot, sizeof(int));
cudaMemcpy((dtot, &htot, sizeof(int),
    cudaMemcpyHostToDevice);
// OK, ready to launch kernel, so configure grid
dim3 dimGrid(nblk, 1);
dim3 dimBlock(BLOCKSIZE, 1, 1);
// launch the kernel
procpairs<<<dimGrid, dimBlock>>>(dm, dtot, n);
// wait for kernel to finish
cudaThreadSynchronize();
// copy total from device to host
cudaMemcpy(&htot, dtot, sizeof(int),
    cudaMemcpyDeviceToHost);
// check results
if (n <= 15) {
    for (i = 0; i < n; i++) {
        for (j = 0; j < n; j++)
            printf("%d ", hm[n * i + j]);
        printf("\n");
    }
}
printf("mean = %f\n", htot / (float)((n * (n - 1)) / 2));
// clean up
free(hm);
cudaFree(dm);
cudaFree(dtot);
}

此刻，读者会立刻认识到，错开列的原因在于，给定线程所处理的工作是为了实现负载均衡。此外，我们继续计算每对列之间的“点积”，以避免线程分歧。唯一的新内容是对 **atomicAdd()** 的调用，将在第 6.6 节中讨论。

### 6.5.2 计时实验

该代码在配备 Geforce 285 GPU 的机器上运行，使用了不同数量的块，并与普通 CPU 代码进行了比较。以下是结果，时间单位为秒：

| 块数 | 时间 |
| :--- | :--- |
| CPU | 97.26 |
| 4 | 4.88 |
| 8 | 3.17 |
| 16 | 2.48 |
| 32 | 2.36 |

首先，我们看到使用 GPU 带来了巨大的性能提升！不过请注意，虽然 GPU 对某些应用效果很好，但对其他应用则效果不佳。例如，任何必然需要大量 if-then-else 操作的算法，都不适合在 GPU 上运行；如果算法需要大量同步操作，情况亦然。即使在我们这里的 Web 链接示例中，outlinks 版本（此处未显示）的相应加速比也远小得多，原因是我们讨论过的内存延迟问题。

其次，块数确实很重要。但由于我们的块大小为 192，我们只能使用大约 1750/192 个块，因此超过 32 个块也没有意义。

## 6.6 GPU 上的同步

调用

```
`atomicAdd( tot , sum );`
```

与第 5.12 节的内容类似。在那里提到，在某些 CPU 架构中，可以执行类似 _原子加_ 的操作，其中一条机器指令对共享求和进行递增，该操作是原子的但不需要锁变量。后一个方面可以显著提升性能。

NVIDIA GPU（最早的型号除外）确实提供多种此类原子操作，例如我们上面使用过的那一种。5 其他还包括 atomicExch()（交换两个操作数）、atomicCAS()（如果第一个操作数等于第二个，则用第三个替换第一个）、atomicMin()、atomicMax()、atomicAnd()、atomicOr() 等等。

在使用这些操作编译代码时，我们必须提醒编译器，它需要生成在 Model 1.1 及以上版本上运行的可执行文件：

```
% nvcc -o mutin Mutin.cu -arch=sm_11
```

这些操作看起来不错，但表象可能具有欺骗性，在此情况下掩盖了这些操作极其缓慢的事实。例如，虽然原则上可以从原子操作构建屏障，但其开销会相当高。在早期型号中，该延迟接近一微秒，尽管该问题在较新型号中有所缓解，但以这种方式实现屏障，也不会比通过返回主机并在其中调用 cudaThreadSynchronize() 来实现互锁块同步快多少。后者是实现屏障的一种可能方法，因为内核调用之间全局内存保持完整，但同样，它会很慢。

NVIDIA 确实通过调用 __syncthreads() 提供了块级屏障同步。这相当高效，但它仍然无法为我们提供一种在整个 GPU 上执行全局屏障操作的高效方式。

这一切的总体结果是，高度依赖屏障的算法在 GPU 上可能运行不佳。

### 6.6.1 全局内存中的数据是持久的

全局内存中的数据在程序生命周期内持续存在。换句话说，如果我们的程序执行以下操作：

```
allocate space for an array dx in GPU global memory
copy a host array hx to dx
call some kernel that uses (and possibly modifies) dx
do some more computation
call some kernel that uses (and possibly modifies) dx
```

5 请注意，第一个参数必须是 GPU 上的地址，在这里确实如此。

那么在第二次内核执行中，dx 仍将包含第一次内核调用结束时的任何数据。

上述场景在许多基于 GPU 的应用程序中很常见。例如，考虑迭代算法。如第 6.6 节所述，跨块实现屏障操作很困难，在每次迭代后返回 CPU 可能更简单，本质上是使用 cudaThreadSynchronize() 来实现屏障。或者，算法可能不是迭代的，但我们的数据可能太大，无法装入 GPU 内存，因此需要一次处理一个数据块，并为每个块单独调用内核。

在这种情况下，如果我们必须在 hx 和 dx 之间不断来回复制，可能会产生非常显著的延迟。因此，我们应该利用全局内存中的数据在内核调用之间持续存在这一事实。6

6 相比之下，例如，共享内存中的数据仅在给定的内核调用期间存在。

## 6.7 R 与 GPU

鉴于大多数 R 应用程序的数值特性，开发用于 R 与 GPU 之间接口的包是很自然的，这是第 1.1 节中引入的“R+X”表示法的又一个示例。要了解目前在这方面有哪些可用资源，一个好的去处是 [CRAN 任务视图，“R 的高性能与并行计算”](http://cran.r-project.org/web/views/HighPerformanceComputing.html)。对于矩阵操作尤其如此，由于其规则的模式，它们通常非常适合 GPU 计算。

使用 R GPU 包的示例将在后续章节中经常出现，但让我们先在这里做一个：

### 6.7.1 示例：并行距离计算

gputools 包可能是 R 中最常用的 GPU 包。它主要由线性代数操作组成，但让我们看看它在距离计算方面做了什么。

在第 3.9 节中，我们使用 snow 来并行化计算一个矩阵的行到另一个矩阵的行之间的距离。基础 R 函数 dist() 计算单个矩阵的行到同一矩阵中行的距离。gputools 函数 gpuDist() 也执行这种矩阵内计算，但在 GPU 上。在它们最简单的调用形式中，两个函数都只有一个参数，即矩阵。

同样，此处计算的非常规则性质应该使 GPU 能为我们带来重大加速。事实确实如此。

我像往常一样安装了该包：

```
> install.packages( "gputools", "~/Pub/Rlib" )
```

我用 U(0,1) 数据填充了各种 n 的 n×n 矩阵，比较了运行时间。以下是结果，单位为秒：

| n | dist() | gpuDist() |
|---|---|---|
| 1000 | 3.671 | 0.258 |
| 2500 | 103.219 | 3.220 |
| 5000 | 609.271 | error |

前两种情况的加速比非常令人印象深刻，但最后一种情况发生了执行错误，显示消息“启动超时并被终止”。问题在于，GPU 既用于计算，也用于承载 GPU 的计算机的普通图形屏幕。如果拥有该机器，可以禁用超时，或者更好的做是，购买第二个 GPU 仅用于计算。GPU 工作并不容易...

## 6.8 Intel Xeon Phi 芯片

GPU 只是一种加速器芯片。其他类型的芯片也存在，事实上可以追溯到 20 世纪 80 年代 PC 时代的开端，当时人们可以购买浮点硬件协处理器。

NVIDIA GPU 家族的巨大成功没有逃过 Intel 的眼睛。2013 年，Intel 发布了 Xeon Phi 芯片，该芯片此前已开发数年。撰写本文时（2014 年春季），NVIDIA 已

如果 CUDA 安装在非标准位置，则需要下载 gputools 源代码，然后使用 R CMD INSTALL 进行构建，并指定库和头文件的位置。请参阅包中包含的 INSTALL 文件。在执行和使用过程中，请确保环境变量 LD_LIBRARY_PATH 包含 CUDA 库。




## 6.8 Intel Xeon Phi 芯片

在这个市场上占有很大先发优势，因此英特尔芯片在未来几年的表现如何尚不清楚。

至强 Phi 拥有 60 个核心，每个核心支持 4 路超线程，因此理论并行度为 240。这个数字在 NVIDIA 芯片中属于较低水平。但另一方面，英特尔芯片的编程要容易得多，因为它更接近经典的多核设计。可以运行 OpenMP、MPI 等等。不过，与 GPU 类似，CPU 与加速器芯片之间的数据传输带宽和延迟可能是一个主要问题。

必须再次牢记，虽然 NVIDIA 芯片在某些应用上可以获得非常出色的性能，但在其他应用上表现不佳。许多分析人士进行了计时测试，确实存在一些应用，英特尔芯片似乎比 NVIDIA Tesla 系列等表现更好，尽管核心数量较少。

# 第 7 章

# Thrust 和 Rth

如第 6.2 节所述，GPU 编程很难做到真正高效，因此建议尽可能使用 GPU 代码库。其中一个库就是 Thrust，将在本章介绍。

同样，Thrust 编程本身需要良好的 C++ 基础，尤其是一些更晦涩的特性。另一种选择是 **Rth** 包，它让 R 程序员可以访问用 Thrust 编写的某些算法，*而这些程序员不需要知道 Thrust/C/C++/CUDA*；这个包也将在此介绍。

更有价值的是，Thrust，因此 **Rth**，不仅可以在配备 GPU 的机器上使用，也可以在多核系统上使用！事实上，Thrust 可以被指示生成 OpenMP 或 Thread Building Blocks（TBB 代码，第 5.11 节）代码。

## 7.1 对冲赌注

共享内存系统的性能价格权衡在未来几年将如何发展仍然非常不明确——多核、GPU、像英特尔至强 Phi 这样的加速器，或者其他可能等待我们的东西。另一方面，如第 4.2 节所述，共享内存范式很有吸引力，尤其是对于某些类型的应用，编写可在各种共享内存硬件上运行的代码是可取的。

已经开发了几种软件系统，以此“对冲赌注”。例如，OpenCL 是 C/C++ 的扩展，专为这种异构计算设计。这里将介绍两种这样的“对冲”系统，Thrust 和 Rth。

## 7.2 Thrust 概述

Thrust 由 NVIDIA 开发，NVIDIA 是运行 CUDA 的显卡制造商。它由一组 C++ 模板组成，模仿 C++ 标准模板库（STL）。模板方法的一大优势是不需要特殊编译器；Thrust 只是一组“#include”文件。

从某种意义上说，Thrust 可以被视为开发 GPU 代码的更高级方式，避免了编程 GPU 时出现的繁琐细节。但更重要的是，如上所述，Thrust 确实支持异构计算，即它可以生成不同版本的机器代码以在不同平台上运行。

使用 Thrust 编译代码时，可以选择后端，可以是 GPU 代码或多核。在后一种情况下，目前可以为多核机器选择 OpenMP 或 TBB。

换句话说，Thrust 允许编写一段代码，该代码可以在 GPU 或经典多核机器上运行。当然，该代码不会被优化，但在许多情况下，对于这种多样化的硬件类型，可以获得合理的速度。

## 7.3 Rth

如下文所示，尽管 Thrust 旨在简化 GPU 编程任务，但用 Thrust 编码有些困难。如果你不习惯像 STL 这样的东西（或者即使你有 STL 经验），C++ 模板代码可能会变得相当复杂和抽象。

因此，再次希望有可用的 R 库来与较低级语言接口，即第 1.1.2 节中提到的“R+X”概念。Drew Schmidt 和我开发了 Rth (https://github.com/rth-org/Rth)，这是一个基于 Thrust 的 R 包。Rth 在 Thrust 中实现了一些可由 R 调用的基本操作。

目标是让 R 程序员获得 Thrust 的优势，而无需自己用 Thrust（更不用说 C++、CUDA 或 OpenMP）进行编程。

例如，**Rth** 提供并行排序，这实际上只是 Thrust 排序的 R 封装。（参见第 10.5 节。）同样，这是一种多功能排序，因为它可以同时利用 GPU 和多核机器。

## 7.4 跳过 C++

C++ 正越来越成为 R 程序员工具箱中的重要元素。但是，希望暂时搁置 C++ 的读者可以跳过 Thrust 编程材料，直接转到 **Rth**，第 7.6 节。

## 7.5 示例：查找分位数

尽管初始学习曲线有点陡峭，但 Thrust 编程很简单。下面是提取数组中每 k 个元素的 Thrust 代码。它因此找到数据的 i · k/n 分位数，i = 1, 2, .... 请注意，虽然如果后端是 GPU，则“设备”是 GPU，但在多核情况下它只是共享内存。

### 7.5.1 代码

当然，为给定应用程序编写代码有很多种方法，这里当然也是如此。下面展示的方法主要是为了说明 Thrust 的工作原理，而不是声称是最优实现。

```
// Quantiles.cpp, Thrust example
// calculate every k-th element in given numbers,
// going from smallest to largest; k obtained from
// command line and fed into the ismultk() functor
// these are the ik/n * 100 percentiles , i = 1, 2, ...
#include <stdio.h>
#include <thrust/device_vector.h>
#include <thrust/sort.h>
#include <thrust/sequence.h>
#include <thrust/copy.h>

// functor
struct ismultk {
  const int increment; // k in above comments
  // get k from call
  ismultk(const int _increment): increment(_increment) {}
  __device__ bool operator()(const int i)
  {
    return i != 0 && (i % increment) == 0;
  }
};

int main(int argc, char **argv)
{
  int x[15] =
    {6,12,5,13,3,5,4,5,8,88,1,11,9,22,168};
  int n=15;
  // create int vector dx on the device, init. to
  // x[0], x[1], ..., x[n-1]
  thrust::device_vector<int> dx(x,x+n);
  // sort dx in-place
  thrust::sort(dx.begin(), dx.end());
  // create a vector seq of length n
  thrust::device_vector<int> seq(n);
  // fill seq with 0,1,2,...n-1
  thrust::sequence(seq.begin(), seq.end(), 0);
  // set up space to store our quantiles
  thrust::device_vector<int> out(n);
  // obtain k from command line
  int incr = atoi(argv[1]);
  // for each i in seq, call ismultk() on this i,
  // and if get a true result, put dx[i] into out;
  // return pointer to (one element past) the end
  // of this output array
  thrust::device_vector<int>::iterator newend =
    thrust::copy_if(dx.begin(), dx.end(), seq.begin(),
                    out.begin(), ismultk(incr));
  // print results
  thrust::copy(out.begin(), newend,
               std::ostream_iterator<int>(std::cout, " "));
  std::cout << "\n";
}
```

### 7.5.2 编译和计时

如前所述，Thrust 的一大优势是不需要特殊编译器，因为它仅由“include”文件组成。因此，要为多核后端（例如 OpenMP）编译 Thrust 应用程序，可以使用 gcc 或任何其他支持 OpenMP 的编译器。当然，对于 GPU 后端，使用 nvcc。

Thrust 库随 CUDA 一起提供。但是，本书中许多示例使用的多核机器没有 NVIDIA GPU，因此我从 http://thrust.github.com/ 下载了 Thrust，并将包解压到我主目录中我选择命名为 Thrust 的子目录中。解压操作产生了进一步的子目录 Thrust/thrust，其中存放 .h 文件。

要为 OpenMP 后端编译上述源文件 Quantiles.cpp，我输入了

```
g++ -o quants Quantiles.cpp -fopenmp \
-DTHRUST_DEVICE_SYSTEM=THRUST_DEVICE_SYSTEM_OMP \
-lgomp -I/home/matloff/Thrust -g
```

对于 TBB，我使用了

```
g++ -o quants Quantiles.cpp -g \
-DTHRUST_DEVICE_SYSTEM=THRUST_DEVICE_SYSTEM_TBB \
-ltbb -I/home/matloff/Thrust \
-I/home/matloff/Pub/TBB/include \
-L/home/matloff/Pub/TBB/lib/tbb
```

后来我在另一台机器的 GPU 上尝试了它，输入了

```
nvcc -x cu -o quants Quantiles.cpp -g
```

（无需说明 Thrust 在哪里，因为它已内置于 CUDA 中。）

### 7.5.3 代码分析

在 Thrust 中，使用向量而不是数组，因为向量是对象，非常类似于 R。因此它们具有内置方法，导致诸如 dx.begin() 这样的表达式，这是一个函数调用，返回 dx 的起始位置。同样，dx.size() 告诉我们 dx 的长度，dx.end() 指向 dx 末尾之后一个元素的位置，等等。




请注意，虽然 dx.begin() 表现得像一个指针，但它被称为迭代器，其功能比指针更广泛。

代码中大部分向量操作在注释中有所描述。但有趣之处在于结构体 ismultk，虽然它是一个普通的 C 结构体，但在 C++ 术语中被称为仿函数。

仿函数是 C++ 中用于生成可调用函数的一种机制，其目标与使用函数指针大体相同，但增加了保存状态的概念。这是通过将 C++ 结构体或类对象转换为可调用函数来实现的。由于结构体和类可以拥有成员变量，我们可以在其中存储所需数据，这正是仿函数与函数指针的区别所在。请看以下代码：

```
thrust::device_vector<int>::iterator newend =
thrust::copy_if(dx.begin(), dx.end(), seq.begin(),
out.begin(), ismultk(incr));
```

这里的关键是函数 copy_if()，正如其名称所示，它会复制输入向量（此处为 dx）中满足特定谓词的所有元素。后者角色由 ismultk 扮演，稍后将予以说明，借助一个掩模，在此例中即向量 seq。

输出存储在此处的 out 中，但该向量并不会全部被填充。因此，copy_if() 的返回值（此处赋给 newend）用于告知我们输出实际在哪里结束。

现在让我们来看看 ismultk（“是 k 的倍数”）：

```
struct ismultk {
const int increment; // k in above comments
// get k from call
ismultk(int increment) : increment(increment) {}
__device__ bool operator()(const int i)
{
return i != 0 && (i % increment) == 0;
}
};
```

这里的关键字 operator 告诉编译器，ismultk 将充当一个函数。同时，它也是一个结构体，包含数据 increment，正如注释所述，在我们的描述“获取数组中每个第 k 个元素”中，它就是“k”。

## 7.5 示例：查找分位数

那么，该函数是如何被调用的？让我们来看看上面研究过的 copy_if() 调用：

```
thrust::copy_if(dx.begin(), dx.end(), seq.begin(),
out.begin(), ismultk(incr));
```

该调用内部还包含另一个调用！它位于以下代码中：

```
ismultk(incr)
```

而该调用的作用是实例化结构体 ismultk。换句话说，该调用返回一个类型为 ismultk 的结构体，其中结构体的成员变量 increment 被设置为 incr。该赋值在以下行中完成：

```
ismultk(int increment): increment(increment) {}
```

换句话说：对 ismultk() 的内部调用

```
thrust::copy_if(dx.begin(), dx.end(), seq.begin(),
out.begin(), ismultk(incr));
```

返回一个函数，其函数体为

```
__device__ bool operator()(const int i)
{
 return i != 0 && (i % increment) == 0;
}
```

copy_if() 的作用是将该函数应用于掩模中的所有值 i，后者由 0,1,2,...,n-1 组成。

总而言之，这实际上是一种绕弯子的方式，用于将 dx[i] 复制到 out 中，其中 i = k, 2k, 3k, ...，且 ik 不得超过 n-1。这正是我们想要的。

上文中的“绕弯子”一词用得恰当，可以说这正是 Thrust（以及 C++ STL）的典型特征。但我们确实从中获得了硬件通用性，我们的代码既可应用于 GPU，也可应用于多核平台。

重要提示：如果你打算自行编写 Thrust 代码，或任何使用仿函数的其他代码，C++11 Lambda 函数可以大大简化事情。示例请参见第 11.6.4 节。

## 7.6 Rth 简介

如前所述，请从 https://github.com/Rth-org/Rth 下载该包。有关安装说明，请参阅包中包含的 INSTALL 文件。更多信息可在项目主页上找到，http://heather.cs.ucdavis.edu/~matloff/rth.html。

作为示例，让我们计算标准（Pearson 积矩）相关性，并将其运行时间与 R 内置的 cor.test() 函数进行比较，在多核后端上先使用两个线程，然后使用八个线程：

```
> n <- 100000000
> tmp <- matrix(runif(2*n), ncol=2)
> x <- tmp[,1]
> y <- x + tmp[,2]
> system.time(c1 <- cor.test(x,y))
```

```
user system elapsed
13.150 1.166 14.333
```

```
> c1$estimate
cor
0.7071664
```

```
> system.time(c2 <- rthpearson(x,y,2))
```

```
user system elapsed
2.843 0.514 2.471
```

```
> c2
[1] 0.7071664
```

```
> system.time(c2 <- rthpearson(x,y,8))
```

```
user system elapsed
3.540 0.529 1.792
```

重复运行时也出现了类似的时间。这是一种超线性加速，可能是由于算法差异所致。

如前所述，R 程序员可以在不了解 C++/CUDA/OpenMP/Thrust 的情况下使用 Rth。但对于希望开发自己的 Rth 函数的人来说，以下是 rthpearson() 的内部实现：

```
#include <thrust/device_vector.h>
#include <thrust/inner_product.h>
#include <math.h>

#include <Rcpp.h>
#include "backend.h"

typedef thrust::device_vector<int> intvec;
typedef thrust::device_vector<double> doublevec;

RcppExport SEXP rthpearson(SEXP x, SEXP y,
SEXP nthreads)
{
    Rcpp::NumericVector xa(x);
    Rcpp::NumericVector ya(y);
    int n = xa.size();
    doublevec dx(xa.begin(), xa.end());
    doublevec dy(ya.begin(), ya.end());
    double zero = (double) 0.0;

#if RTH_OMP
    omp_set_num_threads(INT(nthreads));
#endif
    RTH_TBB
    tbb::task_scheduler_init init(INT(nthreads));
#endif

    double xy =
        thrust::inner_product(dx.begin(), dx.end(),
        dy.begin(), zero);
    double x2 =
        thrust::inner_product(dx.begin(), dx.end(),
        dx.begin(), zero);
    double y2 =
        thrust::inner_product(dy.begin(), dy.end(),
        dy.begin(), zero);
    double xt =
        thrust::reduce(dx.begin(), dx.end());
    double yt =
        thrust::reduce(dy.begin(), dy.end());
    double xm = xt/n, ym = yt/n;
    double xsd = sqrt(x2/n - xm*xm);
    double ysd = sqrt(y2/n - ym*ym);
    double cor = (xy/n - xm*ym) / (xsd*ysd);

    return Rcpp::wrap(cor);
}
```

这里，Thrust 函数 inner_product() 执行“点积” \(\sum_{i=1}^n X_i Y_i\)，而 Thrust 的 reduce() 执归约操作，类似于 OpenMP 和 Rmpi 中同名构造；默认操作为加法。

# 第 8 章

# 消息传递范式

我们在之前的示例中与 snow 一起看到的散射-聚集范式对许多问题效果良好，但可能会感到局限。本章将介绍一种更通用的方法。

与工作进程仅与管理进程通信的情况不同（例如在 snow 中），现在考虑允许工作进程互相发送消息。这种一般情况称为 *消息传递范式*，也是本章的主题。

## 8.1 消息传递概述

消息传递包将具有一些 `send()` 和 `receive()` 函数用于基本操作，以及诸如向所有进程广播消息等变体。此外，可能还有用于其他操作的函数，例如：

- 散射/聚集（第 1.4.4 节）。
- 归约，类似于 R 的 `Reduce()` 函数。
- 远程过程调用，即一个进程在另一个进程中触发函数调用，类似于 *snow* 中的 `clusterCall()`。

消息传递中最流行的 C 级包是消息传递接口（MPI），这是一组可从 C/C++ 调用的例程。[^1] 西安大略大学的 Hao Yu 教授编写了一个 R 包 **Rmpi**，用于将 R 与 MPI 接口连接，并添加了许多 R 特定的函数。**Rmpi** 将是本章的重点。（另外两个流行的消息传递包 PVM 和 0MQ 也为它们开发了 R 接口，即 **Rpvm** 和 **Rzmq**，以及一个非常有前途的新 MPI R 接口 **pbdR**。）

因此，使用 **Rmpi** 时，我们的集群中可能有，比如说，八台机器。当我们从一台机器上运行 **Rmpi** 时，它将在其他每台机器上启动 R 进程。这与我们在物理集群上使用 **snow** 时发生的情况相同，例如调用 **makeCluster(8)** 会在管理机器上创建 8 个 R 进程。各个进程会不时通过调用 **Rmpi** 函数交换数据，以并行运行给定的应用程序。同样，这与 **snow** 的情况相同，但这里工作进程可以直接相互交换数据。

我们稍后将介绍一个具体示例。但首先，让我们继续讨论第 2.5 节的内容，并指出消息传递代码中出现的特殊问题。（读者在继续之前可能希望回顾该节中关于延迟和带宽的概念。）

## 8.2 集群模型

消息传递是一种软件/算法概念，因此并不意味着底层硬件平台具有任何特殊结构。然而，消息传递通常被认为是在集群上运行，即一组独立的独立机器网络，每台机器都有自己的处理器和内存。因此，尽管 MPI 和 **Rmpi** 可以在多核机器上运行（这很常见），但心智模型仍然是集群。我们将在整个过程中假设这种情况。

例如，在小型企业或大学计算机实验室中，可能有若干台通过网络连接的 PC。尽管每台 PC 独立运行，但可以使用网络在 PC 之间传递消息，从而形成一个并行处理系统。在专用集群中，节点通常甚至不是完整的 PC；由于节点不用作独立的通用计算机，因此省去了键盘和显示器，并将多台 PC 放置在同一机架上。

[^1]: 有关 MPI 的介绍，请参阅我的在线图书 *平行机器编程*，http://heather.cs.ucdavis.edu/parprocbook。





## 8.3 性能问题

回顾第 2.4 节中关于网络基础设施的讨论。网络，字面上说，是最薄弱的环节，意味着减速的主要来源。在数据科学应用中，这种延迟可能特别严重，因为复制大量数据会带来巨大的时间损失。

一个优秀的集群通常会比办公室或实验室中使用的标准以太网拥有更先进的网络。一个例子是 InfiniBand。在这项技术中，单一通信信道被多个点对点链路所取代，这些链路通过交换机连接。

由于存在多个链路，潜在带宽大大增加，对给定链路的争用减少。InfiniBand 还致力于低延迟。

不过请注意，即使使用 InfiniBand，延迟也在微秒级，即百万分之一秒。由于 CPU 时钟速度通常超过千兆赫，即 CPU 每秒能够执行数十亿次操作，即使是 InfiniBand 网络延迟也会带来相当大的开销。

减少由网络系统软件产生的开销的一种方法是使用 *远程直接内存访问*（RDMA），这涉及非标准硬件和软件。该名称源自当今即使在个人计算机中也很常见的直接内存访问设备。

例如，在从快速磁盘读取时，DMA 可以绕过“中间人”，即 CPU，直接写入内存，从而实现显著的加速。（DMA 设备实际上本身就是专用 CPU，旨在直接在输入输出设备和内存之间复制数据。）磁盘写入也可以以同样的方式完成。

使用 RDMA 时，我们绕过另一种“中间人”，在这里是操作系统中的网络协议栈。当读取从网络到达的消息时，RDMA 将消息直接存入我们程序使用的内存中，绕过处理普通网络流量的操作系统各层。

## 8.4 Rmpi

如前所述，**Rmpi** 是著名 MPI 协议的 R 接口，后者通常通过 C、C++ 或 FORTRAN 访问。MPI 包含数十个可从用户程序调用的函数。

请注意，MPI 还提供超越简单发送和接收消息的网络服务。一个重要点是，它强制执行消息顺序。例如，如果消息 A 和 B 按该顺序从进程 8 发送到进程 3，那么进程 3 中的程序将按该顺序接收它们。进程 3 中对从进程 8 接收的调用将首先接收 A，而 B 直到第二次此类调用时才会被处理。²

这使得应用程序代码中的逻辑更容易编写。确实，如果你是并行处理领域的初学者，请牢记这一点。导致各进程中事件发生顺序错误的代码是并行编程中 bug 最常见的原因之一。

此外，MPI 允许程序员定义几种不同类型的消息。例如，可以进行一次调用，其本质是说，“从进程 8 读取下一个类型 2 的消息”，甚至“从任何进程读取下一个类型 2 的消息”。

**Rmpi** 为 R 程序员提供对这些操作的访问，还提供一些 R 特定的新消息操作。这是一个非常丰富的包，这里我们只能提供一个简短的介绍。

### 8.4.1 安装与执行

拥有如此强大的功能也带来了复杂性。**Rmpi** 安装起来可能比较棘手——甚至启动也一样——需要处理各种平台依赖，例如与不同 MPI 变体相关的依赖。由于可能的场景太多，我将简单讨论一个示例设置。

在某台 Linux 机器上，我将 MPI 安装在目录 /home/matloff/Pub/MPICH 中，然后按以下方式安装了 **Rmpi**。从 CRAN 下载源代码包后，我运行了

```
$ R CMD INSTALL -l ~/Pub/Rlib Rmpi \
--configure-args="--with-mpi=/home/matloff/Pub/MPICH \
--with-mpi-type=MPICH"
```

这里我将 Rmpi 存储在目录 /home/matloff/Pub/Rlib 中。

更困难的部分是让包实际运行。在某些 MPI 版本中，函数 mpi.spawn.Rslaves()（旨在作为管理进程启动工作进程的标准方式）无法工作。³

相反，我进行了以下设置以启用 **Rmpi** 的运行，利用 **Rmpi** 包附带的用于此目的的文件 **Rprofile**：

```
$ mkdir ~/MyRmpi
$ cd ~/MyRmpi
$ make copy of R
$ cp /usr/bin/R Rmpi
$ make it runnable
$ chmod u+x Rmpi
# edit my shell startup file (not shown):
# place Rmpi file in my execution path
# add /home/matloff/Pub/MPICH/lib
# to LD_LIBRARY_PATH
# edit Rmpi file (not shown):
# after "export R_HOME", insert
R_PROFILE=/home/matloff/MyRmpi/Rprofile;
$ export R_PROFILE
$ cp ~/Pub/Rlib/Rmpi/Rprofile .
# edit Rprofile (not shown):
# insert at top
# ".libPaths( "/home/matloff/Pub/Rlib" )"
# test:
# set up to run all processes on local machine
$ echo "localhost" > hosts
# run MPI on the Rmpi file , with 3 processes
$ mpiexec -f hosts -n 3 Rmpi --no-save -q
# R now running, with Rmpi loaded, mgr and 2 workers
> mpi.comm.size() # number of processes, should be 3
have the 2 workers run sum(), one on 1:3 and
# the other on 4:5
> mpi.apply(list(1:3, 4:5),sum) # should print 6, 9
```

## 8.5 示例：查找素数的流水线方法

并行算法的一个常见示例是查找素数。它与数据科学的联系并不强——尽管在实验设计和密码学中存在示例——但操作的极度简单性使其成为介绍 **Rmpi** 的绝佳方式。我们将采用流水线方法。

### 8.5.1 算法

我们的函数 primepipe（即将展示）有三个参数：

- n：函数返回 2 到 n（包含）之间的所有素数向量
- divisors：函数检查每个潜在素数是否能被该向量中的数字整除
- msgsize：从管理器到第一个工作进程的消息大小

详情如下：

这是经典的埃拉托斯特尼筛法。我们列出 2 到 n 的数字，然后“划掉”所有 2 的倍数，然后是所有 3 的倍数，然后是所有 5 的倍数，依此类推。例如，在 2、3 和 5 的划掉之后，我们的列表 2,3,4,5,6,7,8,9,10,11,12 将变为

```
2 3 4 5 6 7 8 9 10 11 12 ...
```

最终，未被划掉的数字就是素数。

这非常像工厂的装配线。线上的第一个站划掉 2 的倍数，下一个站在第一个站的输出剩余部分中划掉 3 的倍数，依此类推。因此，这种算法的一个好名称可能是装配线，但传统上称其为流水线。

向量 divisors “启动了泵”，姑且这么说。我们使用非并行方式找到一小组素数，然后在更大的并行问题中使用它们。但我们需要它们的什么范围呢？推理如下。

如果一个数 i 有一个大于 √n 的除数 k，那么它必然还有一个（具体来说，即数 i/k）小于该值。因此，在划掉 k 的所有倍数时，我们只需考虑 k 直到 √n 的值。所以，为了实现找到 n 以内所有素数的目标，我们将 divisors 向量取为 √n 以内的所有素数。

将在 8.5.2 节中展示的代码中的函数 serprime() 将完成此操作。例如，假设 n 为 1000。那么我们首先使用非并行函数找到小于或等于 √1000 的所有素数，并将该结果作为输入传给我们的流水线函数 primepipe()，以找到 1000 以内的所有素数。

为了完成所有这些，我首先按 8.4.1 节的方式启动了 **Rmpi**，并将 8.5.2 节中的代码放在文件 **PrimePipe.R** 中。然后我按以下方式运行：

```
> source("PrimePipe.R")
> dvs <- serprime(ceiling(sqrt(1000)))
> dvs
 [1] 2 3 5 7 11 13 17 19 23 29 31
> res <- mpi.apply(dvs, function(x) {
+     2:5 * 7 11 13 17 19 23 29 31 37 41 43 47 53 59 61
+ })
[[1]]
 [1] 2 3 5 7 11 13 17 19 23 29 31 37 41 43 47 53 59 61
[19] 67 71 73 79 83 89 97 101 103 107 109 113 127 131 137 139 149 151
[37] 157 163 167 173 179 181 191 193 197 199 211 213 223 227 229 233 239 241 251
[55] 257 263 269 271 277 281 283 293 307 311 313 317 331 337 347 349 353 359
[73] 367 373 379 383 389 397 401 409 419 421 431 433 439 443 449 457 461 463
[91] 467 479 487 491 499 503 509 521 523 541 547 557 563 569 571 577 587 593
[109] 599 601 607 613 617 619 631 641 643 647 653 659 661 673 677 683 691
[127] 709 719 727 733 739 743 751 757 761 769 773 787 797 809 811 821 823 827 829 831 833 839
[145] 853 857 859 863 877 881 883 887 907 911 919 929 937 941 947 953
[163] 967 971 977 983 991 997
```

现在，要理解参数 **msgsize**，请考虑上面 n = 1000 的情况。每个工作进程将负责其特定的 **divisors** 块。如果我们有两个工作进程，那么进程 0（管理器）将“划掉” 2 的倍数；进程 1（第一个工作进程）将处理 3、5、7、11 和 13 的倍数；进程 2 将处理 19、23、29 和 31 的倍数。因此，进程 0 将划掉 2 的倍数，并将剩余数字（即奇数）发送到进程 1。后者将消除 3、5、7、11 和 13 的倍数，并将剩余部分传递给进程 2。从后者中出现的是我们的最终结果，由进程 2 返回给进程 0。

参数 **msgsize** 指定进程 0 发送到进程 1 的奇数块的大小。关于这一点，稍后将详细说明。

### 8.5.2 代码

```
# Rmpi code to find prime numbers

# for illustration purposes, not intended to be
# optimal, e.g. needs better load balancing

# returns vector of all primes in 2..n; the vector
# "divisors" is used as a basis for a Sieve of
# Eratosthenes operation; must have n <=
# (max(divisors)^2) and n even; "divisors" could
# first be found, for instance, by applying a serial
# prime-finding method on 2..sqrt(n), say
```





```R
# with serprime() below
# the argument "msgsize" controls the chunk size in
# communication from the manager to the first worker,
# node 1
```

```R
# manager code
primepipe <- function(n, divisors, msgsize) {
# supply the workers with the functions they need
mpi.bcast.Robj2slave(dowork)
mpi.bcast.Robj2slave(dosieve)
# start workers , instructing them to each
# run dowork():
# note nonblocking call
mpi.bcast.cmd(dowork,n,divisors,msgsize)
# remove the evens right away
odds <- seq(from=3,to=n,by=2)
nodd <- length(odds)
# send odds to node 1, in chunks
startmsg <- seq(from=1,to=nodd,by=msgsize)
for (s in startmsg) {
rng <- s:min(s+msgsize -1,nodd)
# only one message type, 0
mpi.send.Robj(odds[rng] , tag=0, dest=1)
}
# send end-data sentinel , chosen to be NA
mpi.send.Robj(NA,tag=0,dest=1)
# wait for and receive results from last node,
# and return the result;
# don't forget the 2, the first prime
# ID of last process
lastnode <- mpi.comm.size()-1
c(2,mpi.recv.Robj(tag=0,source=lastnode))
}
```

```R
# worker code
dowork <- function(n,divisors, msgsize) {
me <- mpi.comm.rank()
# which chunk of "divisors" is mine?
lastnode <- mpi.comm.size()-1
ld <- length(divisors)
tmp <- floor(ld / lastnode)
mystart <- (me-1) * tmp + 1
myend <- mystart + tmp - 1
if (me == lastnode) myend <- ld
mydivs <- divisors [mystart:myend]
# "out" will eventually contain the final results
if (me == lastnode) out <- NULL
# keep receiving a chunk from my predecessor node,
# filtering it according to mydivs, sending what
# survives to my successor node
pred <- me - 1
succ <- me + 1
repeat {
msg <- mpi.recv.Robj(tag=0, source=pred)
# anything left to process?
if (me < lastnode) {
if (!is.na(msg[1])) {
# do the crossouts for my range
# of divisors
sieveout <- dosieve(msg, mydivs)
# send what remains to next node
mpi.send.Robj(sieveout , tag=0, dest=succ)
} else {
# no more coming, so relay sentinel
mpi.send.Robj(NA, tag=0, dest=succ)
return()
}
} else { # I am the last node
if (!is.na(msg[1])) {
sieveout <- dosieve(msg,mydivs)
out <- c(out, sieveout)
} else { # no more coming, so send results
# to manager
mpi.send.Robj(out , tag=0, dest=0)
return()
}
}
}
}
}
```

```R
# check divisibility of x by div
dosieve <- function(x, div) {
for (d in div) {
x <- x[x %% d != 0 | x == d]
}
x
}
```

```R
# serial prime finder; can be used to generate
# divisor list
serprime <- function(n) {
  nums <- 1:n
  # all in nums assumed prime until shown otherwise
  prime <- rep(1,n)
  maxdiv <- ceiling(sqrt(n))
  for (d in 2:maxdiv) {
    # don't bother dividing by nonprimes
    if (prime[d]) {
      # try divisor d on numbers not yet
      # found nonprime
      prime[prime != 0 & nums > d & nums %% d == 0] <-
        0
    }
  }
  nums[prime != 0 & nums >= 2 ]
}
```

### 8.5.3 计时示例

让我们尝试 n = 1000000 的情况。串行代码耗时 424.592 秒。

让我们在 PC 网络上尝试并行运行，先用两个，然后三个，再四个工作进程，并使用不同的 msgsize 值。结果如表 8.1 所示。

并行版本确实比串行版本快。这部分归因于并行性，部分归因于并行版本更高效，因为串行算法进行的总划去操作更多。更公平的比较可能是 serprime() 的递归版本，这将减少划去操作的次数。但计时数字还有其他重要方面。

首先，如预期，使用更多工作进程产生了更高的速度，至少在本文尝试的范围内是如此。不过，请注意，加速比并非线性。三个工作进程的最佳时间仅比两个工作进程快 30%，而“完美”加速比为 50%。用四个工作进程代替两个仅带来 53% 的性能提升。其次，我们看到 msgsize 是一个重要因素，将在下一节中解释。

| msgsize | 2 个工作进程 | 3 个工作进程 | 4 个工作进程 |
|---|---|---|---|
| 1000 | 59.487 | 58.175 | 47.248 |
| 5000 | 22.855 | 17.541 | 15.454 |
| 10000 | 19.230 | 14.734 | 12.522 |
| 15000 | 19.198 | 14.874 | 12.689 |
| 25000 | 22.516 | 18.057 | 15.591 |
| 50000 | 23.029 | 18.573 | 16.114 |

表 8.1：计时，素数查找

### 8.5.4 延迟、带宽与并行性

这里另一个显著方面是 **消息大小** 很重要。回顾第 2.5 节，尤其是公式 (2.1)。让我们看看它们在此处如何影响事物。

在上述计时中，将 **消息大小** 参数设置为较低值 1000，会导致更多的分块，从而更多次承受网络延迟。另一方面，值为 50000 会产生较少的并行性——如果分块大小为 100000000/2，则根本不会有并行性——从而阻碍我们进行延迟隐藏（第 2.5 节），即我们试图重叠计算和通信；这会降低速度。

### 8.5.5 可能的改进

从算法角度改进代码有多种方法。特别是，我们存在严重的负载均衡问题（第 2.1 节）。原因如下：

为简化起见，假设每个进程只处理 **除数** 的一个元素。进程 0 首先去除所有 2 的倍数，剩下 n/2 个数。进程 1 然后从后者中去除所有 3 的倍数，剩下 n/3 个数。由此可见，进程 2 的工作量远小于进程 1，进程 3 的负载远轻于进程 2，以此类推。

一种可能的解决方案是让代码以不均匀的方式对向量 **除数** 进行分区，将较大的块分配给后续进程。

请注意，代码通过 `mpi.send.Robj()` 和 mpi.recv.Robj() 函数发送数据消息，而不是 mpi.send() 和 mpi.recv()。后两者会更高效，因为前两者执行序列化/反序列化操作（第 2.10 节），从而减慢速度，并且在内存分配方面也更慢（第 8.6 节）。尽管如此，Rmpi 是一个非常丰富、复杂的包，因此以简单方式介绍它最为合适，这就是我们使用稍慢函数的原因。

### 8.5.6 代码分析

那么，让我们来看看代码。首先，做一些准备工作。就像使用 snow 包一样，我们需要将工作进程将使用的函数发送给它们：

```
mpi.bcast.Robj2slave(dowork)
mpi.bcast.Robj2slave(dosieve)
```

“Robj”当然代表“R 对象”，因此我们可以发送任何东西，在此例中是发送函数。这说明了 Rmpi 相对于 MPI 的一个优秀特性。

接下来，让我们让管理者向第一个工作进程发送数据，从而启动流程。

```
odds <- seq(from=3,to=n,by=2)
nodd <- length(odds)
startmsg <- seq(from=1,to=nodd,by=msgsize)
for (s in startmsg) {
rng <- s:min(s+msgsize-1,nodd)
mpi.send.Robj(odds[rng],tag=0,dest=1)
}
mpi.send.Robj(NA,tag=0,dest=1)
```

请记住，我们的素数查找算法首先去除 2 的倍数，然后是 3 的倍数，以此类推。在这里，管理者执行了第一步，去除了偶数。

请注意，for 循环实现了管理者分块发送奇数（而非一次性发送）的计划。这对于并行化至关重要。如果不使用高级（且困难）的非阻塞 I/O 技术（第 8.7.1 节），则一次性发送整个 odds 向量，并且工作进程也采取类似操作，将根本没有并行性；我们一次只能有一个工作进程执行“划去”操作。通过分块发送数据，一旦流水线填满，就可以让所有人同时忙碌起来。

如前所述，参数 **消息大小** 控制计算/通信重叠与发送消息开销之间的权衡。较大的值意味着支付延迟代价的次数更少，但并行性较低。

请注意，每个工作进程需要知道其前驱节点不再有后续输入。发送 NA 值可实现此目的。

在上面对 `mpi.send.Robj()` 的调用中，

```
mpi.send.Robj(odds[rng], tag=0,dest=1)
```

参数 **tag=0** 表示我们将此消息视为类型 0。消息类型由程序员定义，此处我们只有一种消息类型。但在某些应用程序中，我们可能会定义多种不同的类型。即使在我们的代码中，也可以定义第二种类型，以表示“没有更多数据”条件，而不是像我们在这里这样通过发送 NA 值来表示该条件。MPI 使接收方能够接收指定类型的下一条消息，或不考虑类型接收任何消息，然后询问 MPI 该消息的类型。在这里，我们本可以定义类型 1 表示“没有更多数据”，并在执行接收后检查类型 1。

参数 **dest=1** 的意思是“将此消息发送到进程 1”，即第一个工作进程。由于 MPI 从 0 而非 1 开始对进程编号，**Rmpi** 也采用同样的方式，管理者为进程 0。

接下来，管理者启动工作进程。从技术上讲，它们已经在运行。例如，我们可能之前调用过 **Rmpi** 函数 **mpi.spawn.Rslaves()**。但它们尚未执行任何有用工作。每个工作进程在启动后会进入一个循环，反复执行 **mpi.bcast.cmd()**，其中“bcast”代表“广播”。这里存在一些微妙的问题。

因此，请考虑当管理者执行以下操作时会发生什么：

```
mpi.bcast.cmd(dowork,n,divisors,msgsize)
```

如前所述，每个工作进程都执行了对 **mpi.bcast.cmd()** 的调用，该调用处于挂起状态，等待管理者进行此类调用。当管理者在上述代码中这样做时，每个工作进程对 **mpi.bcast.cmd()** 的调用



将通过执行管理器的请求来完成，在此情况下是运行 dowork() 函数的命令。

管理器在此广播的命令告诉 worker 执行 dowork(n,divisors,msgsize)。因此它们现在将在执行有用的工作，也就是说它们现在正在运行应用程序，尽管它们仍必须等待接收数据。

最终，最后一个 worker 将把最终的质数列表发回给管理器，管理器将接收它，并将结果返回给调用者：

```
lastnode <- mpi.comm.size()-1
c (2,mpi.recv.Robj(tag=0,source=lastnode))
```

请注意，由于管理器最初已移除了 2 的倍数，因此接收到的内容中不会包含数字 2。但 2 当然确实是一个质数，所以我们需要将其添加到列表中。

函数 mpi.comm.size() 返回通信器大小，即进程总数，包括管理器。回想后者是进程 0，我们可以看出最后一个 worker 的进程号将是通信器大小减 1。在更高级的 MPI 应用程序中，我们可以设置多个通信器，即多个进程组，而不仅仅是一个，如我们在此情况中。广播则意味着向该通信器中的所有进程传输消息。

那么，由 worker 执行的 dowork() 函数呢？首先，请注意 worker i 必须从 worker i-1 接收数据并向 worker i+1 发送数据。因此 worker 需要知道其进程 ID 号，即 MPI 术语中的 rank：

```
me <- mpi.comm.rank()
```

现在 worker 必须决定它将负责哪些除数。这将是一个标准的分块操作：

```
ld <- length(divisors)
tmp <- floor(ld / lastnode)
mystart <- (me-1) * tmp + 1
myend <- mystart + tmp - 1
if (me == lastnode) myend <- ld
mydivs <- divisors[mystart:myend]
```

另一种选择是使用 mpi.scatter()，通过散射操作分发向量 divisors。由于 divisors 向量会很短，这种方法不会给我们带来性能提升，但会使代码更加优雅一些。

dowork() 的核心是一个大的重复循环，worker 在其中反复从其前驱接收数据。

```
msg <- mpi.recv.Robj( tag=0, source=pred )
```

执行必要的“划去”操作，

```
sieveout <- dosieve( msg, mydivs )
```

并将结果发送给其后继 worker，

```
mpi.send.Robj( sieveout , tag=0, dest=succ )
```

在最后一个 worker 的情况下，它将其“划去”结果累积在向量 out 中，

```
sieveout <- dosieve( msg, mydivs )
out <- c( out, sieveout )
```

最后将其发送给管理器，即进程 0：

```
mpi.send.Robj( out , tag=0, dest=0 )
```

“划去”函数 dosieve() 很简单，但请注意我们确实试图很好地利用向量化：

```
x <- x[ x %% d != 0 | x == d ]
```

## 8.6 内存分配问题

内存分配是一个主要问题，无论是在此应用程序还是许多其他应用程序中，因此值得在此花些额外时间。问题是当消息到达一个进程时，Rmpi 需要有一个地方来存放它。

请回想，虽然上面的质数查找代码调用了 mpi.recv.Robj()，接收一个通用 R 对象，但更基本的接收操作是 mpi.recv()。如果我们调用后者，必须为其设置缓冲区，例如 b 在

```
b <- double(100000)
```

```
b <- mpi.recv(x=b, type=2, source=5)
```

如果接收调用在循环中，反复设置缓冲区空间的开销可能很大。这当然可以通过将语句移动到循环之前来解决。4

```
b <- double(100000)
```

使用 mpi.recv.Robj() 时，这种内存分配开销会“隐形”地发生。如果该函数在循环中被调用，每次迭代都可能发生重新分配。因此，虽然这种接收调用更方便，但你不应该被误导认为没有内存问题。因此，我们可能从 mpi.recv() 获得比 mpi.recv.Robj() 更好的效率。如前所述，后者还会因序列化而出现一些减速。

另一方面，如果我们使用 mpi.recv() 并在循环之前设置内存分配，必须为可能接收到的最大消息分配足够的内存。这可能会浪费内存，如果内存空间是个问题，这是一个必须考虑的问题。

## 8.7 消息传递性能细节

在消息传递系统中，即使是看似无害的操作也可能有许多重要的细节。本节将概述这些内容。

### 8.7.1 阻塞与非阻塞 I/O

调用

```
mpi.send (x,type=2,tag=0,dest=8)
```

发送 x 中的数据。但调用何时返回？答案取决于底层 MPI 实现。在某些实现中，可能大多数情况下，调用一旦 x 的空间可重用就会返回，如下所示。Rmpi 将调用 MPI，MPI 又将调用操作系统中的网络发送函数。最后一步涉及将 x 的内容从一个人的 R

> *即使这样可能也不够。R 具有写时复制策略，这意味着如果向量元素被更改，向量的内存可能会被重新分配。单词“可能”在这里是关键，R 的最新版本试图减少重新分配的次数，但对此从来没有任何保证。

程序到操作系统空间，之后 x 即可重用。关键是调用可能在数据到达接收者之前很久就返回。

然而，其他 MPI 实现会等待目标进程（上述示例中的进程 8）接收到传输的数据。源进程对 mpi.send() 的调用在发生这种情况之前不会返回。

由于网络延迟，两种 MPI 实现之间可能存在很大的性能差异。还有可能对死锁（第 8.7.2 节）产生影响。

事实上，即使是第一种实现，也可能存在一些延迟。出于这些原因，MPI 提供了非阻塞发送和接收函数，Rmpi 为其提供了诸如 mpi.isend() 和 mpi.irecv() 等接口。这样你可以让代码启动发送或接收，去做一些其他有用的工作，然后稍后使用诸如 mpi.test() 之类的函数检查操作是否已完成。

### 8.7.2 可怕的死锁问题

考虑进程 3 和 8 交换数据的代码：

```
me <- mpi.comm.rank()
if (me == 3) {
  mpi.send(x, type=2, tag=0, dest=8)
  mpi.recv(y, type=2, tag=0, source=8)
} else if (me == 8) {
  mpi.send(x, type=2, tag=0, dest=3)
  mpi.recv(y, type=2, tag=0, source=3)
}
```

如果 MPI 实现使发送操作阻塞直到匹配的接收被发布，那么这将创建一个死锁问题，意味着两个进程卡住，互相等待。在这里，进程 3 将开始发送，但随后会等待来自 8 的确认，而 8 也会做同样的事情并等待 3。它们将永远等待下去。

这也可能以各种其他方式发生。假设我们有管理器通过调用启动 worker：

```
mpi.bcast.cmd(dowork, n, divisors , msgsize)
```

这将命令发送给 worker，然后立即返回。相比之下，

```
res <- mpi.remote.exec(dowork ,n ,divisors ,msgsize)
```

将在 worker 上进行相同的调用，但会等待 worker 完成工作后才返回（然后将结果分配给 res）。现在假设函数 dowork() 从管理器接收数据，并且我们使用上面的第二个调用，即 mpi.remote.exec()，之后管理器执行一个发送操作，旨在与 worker 上的接收操作配对。在这种情况下，我们将发生死锁。

死锁也可能发生在共享内存编程中（第 4 章），但消息传递范式尤其容易受到其影响。编写消息传递代码时必须时刻警惕这种可能性。

那么，解决方案是什么？在上面涉及进程 3 和 8 的示例中，可以简单地切换顺序：

```
me <- mpi.comm.rank()
if (me == 3) {
  mpi.send(x,type=2,tag=0,dest=8)
  mpi.recv(y,type=2,tag=0,source=8)
} else if (me == 8) {
  mpi.recv(y,type=2,tag=0,source=3)
  mpi.send(x,type=2,tag=0,dest=3)
}
```

MPI 还有一个组合的发送-接收操作，通过 Rmpi 的 mpi.sendrecv() 接口提供。

摆脱死锁的另一种方法是使用非阻塞发送和/或接收，代价是增加代码复杂性。





# 第 9 章

# MapReduce 计算

As the world emerged into an era of Big Data, demand grew for a computing paradigm that (a) is generally applicable and (b) works on *distributed* data. The latter term means that data is physically distributed among many chunks, possibly on different disks and maybe even different geographical locations. Having the data stored in a distributed manner facilitates parallel computation — different chunks can be read simultaneously — and also enables us to work with data sets that are too large to fit into the memory of a single machine. Demand for such computational capability led to the development of various systems using the *MapReduce* paradigm.

MapReduce is really a form of the scatter-gather pattern we've seen frequently in this book, with the added feature of a sorting operation added in the middle. In rough form, it works like this. The input is in a (distributed) file, fed into the following process:

- **Map 阶段：** 有各种称为 *映射器* 的并行进程，全部运行相同的代码。对于输入文件的每一行，处理该文件块的 *映射器* 读取该行，以某种方式对其进行处理，然后发出一行输出，由键值对组成。

- **Shuffle/排序阶段：** 共享相同键的所有 *映射器* 输出行被聚集在一起。

- **Reduce 阶段：** 有各种称为 *规约器* 的并行进程，全部运行相同的代码。每个 *规约器* 将处理其自己的键集，即，对于任何给定的键，所有具有相同键的 *映射器* 输出行都会发送到同一个 *规约器*。此外，馈入任何给定 *规约器* 的行都将按键排序。

## 9.1 Apache Hadoop

就本文撰写时而言，最流行的 MapReduce 软件包是 Hadoop。它是用 Java 编写的，并且在该语言（或 C++）中使用效率最高，但它包含一个流式传输功能，使人们可以使用几乎任何语言（包括 R）来使用 Hadoop。Hadoop 包含其自己的分布式文件系统，不出所料地称为 Hadoop 分布式文件系统（HDFS）。请注意，HDFS 的一个优势是它是复制的，从而实现了一定程度的容错能力。

### 9.1.1 Hadoop 流式传输

如前所述，Hadoop 实际上是为 Java 或 C++ 应用程序编写的。但是，在 Hadoop 的流式传输选项下，Hadoop 可以处理任何语言编写的程序，通过从 STDIN 读取并写入 STDOUT，两种情况均为文本、面向行的形式。

*映射器* 的输入来自 HDFS 文件，*规约器* 的输出再次写入 HDFS 文件，每个 *规约器* 一个块。文件行格式为

```
key \t data
```

其中 \t 是制表符字符。

使用文本格式确实会导致数值程序出现一些减速，因为需要在字符串和数字之间进行转换，但同样，Hadoop 并非为最大效率而设计。

### 9.1.2 示例：单词计数

典型的“Hello World”入门示例是文本文件的单词计数。*映射器* 程序将一行拆分为单词，并以 (word,1) 的形式发出 (key,value) 对。（如果一个单词在一行中出现多次，则会为该单词发出多个对。）在 Reduce 阶段，给定单词的所有这些 1 都会被求和，从而得到该单词的频率计数。这样，我们就能得到所有单词的计数。

以下是 *映射器* 代码：

```
#! /usr/bin/env Rscript

# wordmapper.R

si <- file("stdin",open="r")
while (length(inln <-
    scan(si,what="",nlines=1,quiet=TRUE,
         blank.lines.skip=FALSE))) {
    for (w in inln) cat(w,"\t 1\n")
}
```

以下是 *规约器*：

```
#! /usr/bin/env Rscript

# wordreducer.R

si <- file("stdin",open="r")
oldword <- ""

while (length(inln <- scan(si,what="",nlines=1,
                           quiet=TRUE))) {
    word <- inln[1]
    if (word != oldword) {
        if (oldword != "")
            cat(oldword,"\t",count,"\n")
        oldword <- word
        count <- 1
    } else {
        count <- count + as.integer(inln[2])
    }
}
```

上述代码并不十分精细，例如将 *The* 视为与 *the* 不同。但主要目的只是为了说明原理。

### 9.1.3 运行代码

我从 Hadoop 目录树的顶层运行了以下代码，对于其他运行点可以做明显的修改。首先，我需要将我的数据文件 rnyt 放置，

```
$ bin/hadoop fs -put ./rnyt rnyt
$ bin/hadoop jar contrib/streaming/*.jar \
  -input rnyt \
  -output wordcountsnyt \
  -mapper .../wordmapper.R \
  -reducer ./wordreducer.R
```

第一个命令指定它是针对文件系统（fs），并且我正在将文件放入该系统中。我文件的普通版本位于我的主目录中。

由于 Hadoop 是基于 Java 的，它运行 Java 存档（.jar）文件。因此，上面的第二个命令指定我想以流式模式运行。它还声明我希望输出写入我 HDFS 系统中的文件 wordcountsnyt。最后，我在 HDFS 系统中指定了我的 *映射器* 和 *规约器* 代码文件，然后运行了程序。我允许 Hadoop 使用其默认的 *映射器* 和 *规约器* 数量，如果需要，也可以在上面指定它们。

请记住，最终输出以 HDFS 中的块形式出现。以下是检查方法（部分材料未显示），以及查看实际文件内容的方法：

```
$ bin/hadoop fs -ls wordcountsnyt
```

```
Found 3 items
-rw-r--r--   1 ... /user/matloff/wordcountsnyt/_SUCCESS
drwxr-xr-x   - ... /user/matloff/wordcountsnyt/_logs
-rw-r--r--   1 ... /user/matloff/wordcountsnyt/part-00000
```

```
$ bin/hadoop fs -cat wordcountsnyt/part-00000
```

```
1
NA
$2
1
1,600
1
18th
1
1991,
1
1996,
1
2009
1
209,
1
250,000       1
6,
1
7,
1
```

1 该文件是文章 "Data Analysts Captivated by R's Power,"（《纽约时报》，2009 年 1 月 6 日）的内容。

- A 1
- ASHLEE 1
- According 1
- America , 1
- Analysts 2
- Anne 1
- Another 1
- Apache , 1
- Are 1
- At 1
- ...

因此，在 HDFS 中，一个分布式文件存储为一个目录，其中包含 part-00000、part-00001 等块。此处我们只有足够的数据来填充一个块。

### 9.1.4 代码分析

首先需要注意的是，这两个 R 文件并非由 R 直接执行，而是在 Rscript 下运行。这是以批处理（即非交互）模式运行 R 的标准做法。

接下来，如前所述，*映射器* 的输入来自 STDIN，在此例中来自我 HDFS 中的重定向文件 rnyt，在 *映射器* 中体现为标识符 si。最终输出写入 STDOUT，重定向到指定的 HDFS 文件，因此 *规约器* 中调用了 cat()。*映射器* 的输出进入 shuffle，然后进入 *规约器*，同样使用 STDOUT，在 *映射器* 代码的 cat() 调用中可见。

读者在这里可能会对以下行感到疑惑

```
count <- count + as.integer(inln[2])
```

在 *规约器* 中。迄今为止的描述方式，似乎表达式 as.integer(inln[2]) —— 来自 *映射器* 的单词计数输出 —— 应该总是 1。然而，事情还有更多，因为 Hadoop 还允许指定 *组合器* 代码，如下所示。

请记住，所有通信（例如，从 *映射器* 到 shuffler）都通过我们的网络进行，每条网络消息包含一个 (key,value) 对。因此，我们可能会有大量的短消息，从而多次承担网络延迟惩罚，并且由于许多 *映射器* 试图同时使用网络等原因而造成严重的网络拥塞。解决方案是让每个 *映射器* 在发送到 shuffler 之前尝试合并其消息。

合并是由用户指定的 *组合器* 完成的。通常 *组合器* 与 *规约器* 相同。因此，发生的情况是每个 *映射器* 会在其自己的 *映射器* 输出上运行 *规约器*，然后将 *组合器* 输出发送到 shuffler，之后照常进入 *规约器*。

因此，在我们的单词计数示例中，当一行到达 *规约器* 时，其 count 字段可能已经具有大于 1 的值。顺便说一句，*组合器* 代码通过运行命令中的 -combiner 字段指定，类似于 -mapper 和 -reducer。

### 9.1.5 磁盘文件的作用

如前所述，Hadoop 有自己的文件系统 HDFS，它构建在机器的本地操作系统文件系统之上。为了可靠性，它是复制的，每个 HDFS 块至少存在 3 个副本，即位于至少 3 个独立磁盘上。非常大的文件是可能的，在某些情况下跨越多个磁盘/机器。

磁盘文件在 Hadoop 程序中起着重要作用：

- - 输入来自 HDFS 系统中的文件。
- - *映射器* 的输出写入本地操作系统文件系统中的临时文件。
- - 最终输出写入 HDFS 系统中的文件。如前所述，该文件可能分布在多个磁盘/机器上。

请注意，通过将输入和输出文件放在 HDFS 中，我们将数据在集群节点之间传输的通信成本降至最低。使用的口号是“移动计算比移动数据更便宜”。然而，所有这些磁盘活动在运行时间方面可能非常昂贵。

## 9.2 其他 MapReduce 系统

截至 2014 年底，人们对 Hadoop 的性能越来越担忧。问题之一是无法保留中间结果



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

### 9.4.1 示例：Snowdoop 单词计数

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

### 9.4.2 示例：Snowdoop k-Means 聚类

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

## 9.4 一种替代方案：“Snowdoop”

同样，我们像 Hadoop 一样使用分块文件，但编写普通 R 代码，例如 **apply()** 和 **Reduce()**。但是最重要的是，每个工作节点上的数据在迭代之间持续存在。在 Hadoop 中，它将在每次迭代时从磁盘重新读取，而在 Spark 中，我们需要请求缓存，但在这里它是免费的，不需要特别努力。

# 第 10 章

# 并行排序与合并

最常见的计算类型之一是排序，也是本章的主要主题。相关主题是 *合并*，即将两个已排序的向量合并为一个大的已排序向量。

排序不是一种尴尬的并行操作（第 2.11 节）。因此，发明了多种不同类型的并行排序。我们将在此介绍一些入门材料。

## 10.1 难以捉摸的最优性目标

关于排序方法的文献非常丰富，包括用于并行计算的方法。但“最佳”方法在一定程度上取决于数据的性质，进而取决于应用程序的性质，甚至更多地取决于计算平台的性质。例如，在多核机器上效果良好的方法，在 GPU 上可能效果很差。

关于此主题已有整本书撰写。不过，我们在此简要讨论一些通用方法，然后指出一些可供借鉴的优秀库。特别是，Thrust 和 **Rth** 库（第 7 章）将发挥重要作用。





## 10.2 排序算法

> 没有免费的午餐——经济学中的著名术语

如前所述，排序算法种类繁多。在本节中，我们将讨论几种常见的算法，以让读者了解它们的工作原理。不幸的是，每种算法都有其缺点，尤其是在并行实现时。

### 10.2.1 比较交换操作

许多排序算法大量使用_比较交换操作_。对于两个数字 x 和 y，这意味着

```
if (x > y) then swap x and y
```

由于开销问题，例如需要分摊网络延迟（第 2.5 节）或减少缓存一致性操作（第 2.5.1.1 节），这通常以组形式进行，即对两组数字执行比较交换操作。组情况下的“<”定义因算法而异，如下文所示。

### 10.2.2 一些“代表性”排序算法

这些算法每种都可以简单描述；这里将展示它们的大纲；详细信息可以在众多网站上找到，包括 C 或其他语言的特定实现。

这里假设我们有一个长度为 n 的 R 向量 x 需要排序。为简单起见，假设 n 个值互不相同。

- **备受诟病的冒泡排序**

此算法常被作为不应怎么做的例子广泛教授。在串行平台上对 n 个数字排序，它需要 O(n^2) 时间，而更好的算法需要 O(n log n) 时间。然而，正如我们将很快看到的，在并行上下文中，冒泡排序可能很有用。

该算法非常简单。我们从 x[1] 开始，与 x[2] 执行比较交换操作。然后在 x[2] 和 x[3] 之间进行比较交换（记住，x[2] 现在可能是原始的 x[1]），并继续进行，最后在 x[n-1] 处执行比较交换。总共需要 n-1 步。

然后我们回到 x[2]，以同样的方式向右遍历整个向量。这将涉及 n-2 次比较交换操作。然后我们在 x[3] 处执行此操作，涉及 n-3 次操作，以此类推。因此，我们对向量进行了 n-1 次遍历，比较交换操作的数量为

n - 1 + n - 2 + n - 3 + ... + 1

根据一个著名的数学公式，这简化为 (n-1)n/2，即 O(n^2)。

一个变体是偶/奇转置排序。在第一步中，x 中所有偶数位置的元素与它们的右侧邻居执行比较交换；例如，x[8] 将与其右侧邻居 x[9] 进行比较交换。在第二步中，操作是与左侧邻居进行。在第三步中，交换方向回到右侧，以此类推。

这大约进行 n 步，同样，在每一步中我们执行大约 n/2 次比较。因此，时间复杂度为 O(n^2)，与冒泡排序相同。

如果我们希望对数据进行分块，我们使用相邻块执行比较交换，并以各种方式定义该操作。例如，可以让一对中的每个线程将其所有数据发送给另一个线程，然后让较低 ID 的线程保留结果的下半部分，而另一个线程保留上半部分。

因此，该算法可以轻松并行化。一般来说，它不是首选算法，但在某些专用硬件形式上可以工作得很好。

- 快速排序

以 x[1] 作为我们的基准，即比较的基础。确定 x 中哪些元素小于 x[1]，并将它们称为“小组”。假设有 k 个。其余的，即大于 x[1] 的元素，形成“大组”。将小组写回 x 中，第一个写在元素 1，以此类推；将原始 x[1] 写在元素 k+1，并将大组写在元素 k+2 到 n 中。

现在对小组和大组各应用一次相同的操作。在前一种情况下，取新的 x[1] 作为基准，而在后一种情况下，取新的 x[k+2]。

以这种方式继续。每次形成一个组时，将其拆分为各自的小组和大组，并在两个组内重新排列。最终，向量将原地排序。

下面的粗略分析显示了时间复杂度。我们将数据分成两半（虽然不完全是一半），然后分成四分之一，然后是八分之一，以此类推。最终，我们的组大小都为 1，因此该过程大约需要 log2 n 步。在每一步中，我们将所有元素与当前基准进行比较，因此大约需要 n 次操作。换句话说，时间复杂度是 O(n log n)。

熟悉递归编程的读者会在这里识别出该算法。大纲如下

```
qs <- function(x) {
  if (length(x) <= 1) return ()
  find small group'
  find large group
  move small group to left part of x
  move large group to right part of x
  move x[1] to position k+1 within x
  x[small group] <- qs(x[small group])
  x[large group] <- qs(x[large group])
}
```

该算法的递归性体现在函数 qs() 会调用自身！起初，这可能看起来像魔法，但当人们思考内部处理方式时，这真的很合理。有兴趣的读者可能希望从第 4.1.2 节开始复习，并思考递归在内部是如何实现的。请注意，递归在 R 中实际上效率不高，尽管它可以在 C/C++ 中很好地使用。完整的 C 代码将在第 10.4 节中介绍。

快速排序在原则上是最优的，但即使是串行实现也必须非常小心才能获得良好的效率。在并行中，第 2 章讨论的所有噩梦——内存竞争、缓存一致性、网络开销等等——都会猛烈地出现。

一个变体，超立方快速排序，是为超立方体网络拓扑开发的，但通常适用，尤其是对于分布式数据。它在第 10.7.1 节中讨论。

- 归并排序

假设 n 为 100000，我们有四个线程。我们可以将 x[1] 到 x[25000] 分配给第一个线程，将 x[25001] 到 x[50000] 分配给第二个线程，以此类推。然后每个线程对其块进行本地排序，然后合并所有排序后的块。

到目前为止，这非常容易并行化。但是合并阶段不是。后者通常以树状方式进行。在上面的四线程示例中，假设我们可以让线程 1 和 2 合并各自的块，将结果交给线程 1，同时让线程 3 和 4 做同样的事情，将结果交给线程 3。然后线程 1 和 3 将合并它们的新块，向量现在就排序好了。

以这种方式，合并阶段将需要 O(log2 n) 步，因为在每一步中，我们都将活动线程的数量减半。在每一步中，向量的所有 n 个元素都会以某种方式被访问，因此与快速排序一样，总时间复杂度是 O(n log n)。顺便说一句，Thrust 确实包含一个合并函数，thrust::merge(x,y,z)，它合并排序后的向量 x 和 y，并将结果放在 z 中。

归并排序的主要缺点是，在合并阶段的各个点上，许多线程会变得空闲，从而剥夺了进程的并行性。

- 桶排序

此算法有时称为样本排序，类似于单层快速排序。假设我们有三个线程和 90000 个数字需要排序。我们可以先取一个小子样本，比如大小为 1000，然后（如果我们在 R 中）调用 quantile() 来确定 0.33 和 0.67 分位数的位置，我将其称为 b 和 c。线程 1 处理所有小于 b 的数字，线程 2 处理介于 b 和 c 之间的数字，线程 3 处理大于 c 的数字。每个线程在本地对自己的组进行排序，然后将结果放回向量的适当位置。例如，如果线程 1 有 29532 个数字要处理，它将排序结果放在 x[1] 到 x[29532] 中，以此类推。

## 10.3 示例：R 中的桶排序

在求助于 C/C++ 之前，让我们看看一个纯 R 示例。这里我们使用 parallel 包的多核部分实现桶排序。

```
# mc.cores is the number of cores to use in computation
mcsort <- function(x, ncores, nsamp=1000) {
  require(parallel)
  # get subsample to determine approximate quantiles
  samp <-
    sort(x[sample(1:length(x),nsamp,replace=TRUE)])
  # each thread will run dowork()
  dowork <- function(me) {
    # which numbers will this thread process?
```


```
# (could also use quantile() here)
k <- floor(nsamp / ncores)
if (me > 1) mylo <- samp[(me-1) * k + 1]
if (me < ncores) myhi <- samp[me * k]
if (me == 1) myx <- x[x <= myhi] else
if (me == ncores) myx <- x[x > mylo] else
myx <- x[x > mylo & x <= myhi]
# this thread now sorts its assigned group
sort(myx)
}
res <- mclapply(1:ncores, dowork, mc.cores=ncores)
# string the results together
c(unlist(res))
}
```

```
test <- function(n, ncores) {
x <- runif(n)
mcbsort(x, ncores=ncores, nsamp=1000)
}
```

这是桶排序的一个直接实现；详情请参见注释。

不过，直觉上应该觉得这并非我们所能做到的最好。我们稍后将进行一些计时测试。

## 10.4 示例：OpenMP 中的快速排序

```
// OpenMP example program:
// quicksort; not necessarily efficient
// exchange the elements pointed to by yi and yj
void swap(int *yi, int *yj)
{ int tmp = *yi;
*yi = *yj;
*yj = tmp;
}
// consider the section of x from x[low] to x[high],
// comparing each element to the pivot, x[low]; keep
// shuffling this section of x until, for some m,
// all the elements to the left of x[m] are <= the pivot,
// and all the ones to the right
// are >= the pivot
int *separate(int *x, int low, int high)
{
    int i, pivot, m;
    pivot = x[low];
    swap(x+low, x+high);
    m = low;
    for (i = low; i < high; i++) {
        if (x[i] <= pivot) {
            swap(x+m, x+i);
            m += 1;
        }
    }
    swap(x+m, x+high);
    return m;
}
// quicksort of the array z, elements zstart through
// zend; set the latter to 0 and n-1 in first call ,
// where n is the length of z; firstcall is 1 or 0,
// according to whether this is the first of the
// recursive calls
void qsort(int *z, int zstart, int zend, int firstcall)
{
    #pragma omp parallel
    {   if (firstcall == 1) {
            #pragma omp single nowait
            qs(z, 0, zend, 0);
        } else {
            if (zstart < zend) {
            part = separate(z, zstart, zend);
            #pragma omp task
            qs(z, zstart, part-1, 0);
            #pragma omp task
            qs(z, part+1, zend, 0);
            }
        }
    }
}
```

```
// test code
main(int argc, char**argv)
{
 int i, n, *w;
 n = atoi(argv[1]);
 w = malloc(n*sizeof(int));
 for (i = 0; i < n; i++) w[i] = rand();
 qs(w, 0, n-1, 1);
 if (n < 25)
 for (i = 0; i < n; i++) printf("%d\n", w[i]);
}
```

下面的代码

```
if (firstcall == 1) {
 #pragma omp single nowait
 qs(z, 0, zend, 0);
}
```

启动程序。我们希望只有一个线程执行递归树的根节点，因此需要 single 子句。其他线程本轮无事可做，但根调用会设置两个新调用，每个调用都会再次遇到 omp parallel pragma 和下面的代码

```
part = separate(z, zstart, zend);
#pragma omp task
qs(z, zstart, part-1, 0);
```

这里 task 指令表示：“OpenMP 系统，请确保这个子树最终由某个线程处理。”如果有空闲线程可用，则该新任务会立即由其中一个线程启动；否则，这是一个稍后再来处理的承诺。

因此，在执行过程中，我们先使用一个线程，然后是两个，然后是三个，依此类推，直到所有线程都忙碌。换句话说，执行开始时会出现一定的负载平衡问题，正如我们之前对归并排序所指出的那样。

有多种可能的改进，例如类似屏障的 taskwait 子句。

## 10.5 Rth 中的排序

不幸的是，上述算法中没有一个是尴尬并行的，而且大多数都需要大量的数据移动。这使得在纯 R 中高效地编码它们变得困难。幸运的是，Thrust 提供了一个 C++ 解决方案，Rth 中的 rthsort() 为其提供了一个便捷的接口。

请记住，上面的桶排序是针对多核平台的。Rth 的一个主要优点是，我们可以在多核机器或 GPU 上运行代码。

先测试一下：

```
> library(Rth)
Loading required package: Rcpp
> x <- runif(25)
> x
 [1] 0.90189818 0.68357514 0.93200351 0.41806736
0.40032554 0.09877424
[7] 0.70001364 0.01025429 0.30682519 0.74398691
0.04592790 0.57226260
[13] 0.66428864 0.14953737 0.30014257 0.92142903
0.99587218 0.16254603
[19] 0.36737230 0.46898850 0.76138804 0.67405064
0.15926002 0.19043531
[25] 0.81125042
> rthsort(x)
 [1] 0.01025429 0.04592790 0.09877424 0.14953737
0.15926002 0.16254603
[7] 0.19043531 0.30014257 0.30682519 0.36737230
0.40032554 0.41806736
[13] 0.46898850 0.57226260 0.66428864 0.67405064
0.68357514 0.70001364
[19] 0.74398691 0.76138804 0.81125042 0.90189818
0.92142903 0.93200351
[25] 0.99587218
```

计时结果将很快呈现。

同样，使用 Rth 不需要知道 Thrust/C/C++/CUDA，但查看其实现很有启发：

```
#include <thrust/device_vector.h>
#include <thrust/sort.h>
#include <Rcpp.h>
#include "backend.h"
```

```
RcppExport SEXP rthsort_double(SEXP a,
SEXP decreasing, SEXP inplace, SEXP nthreads)
{
// construct a C++ proxy for the R vector
Rcpp::NumericVector xa(a);

// set up device vector and copy xa to it
thrust::device_vector<double> dx(xa.begin(), xa.end());

// sort, then copy back to R vector
if (INTEGER(decreasing)[0]) {
    thrust::sort(dx.begin(), dx.end(),
        thrust::greater<double>());
} else
    thrust::sort(dx.begin(), dx.end());
if (INTEGER(inplace)[0]) {
    thrust::copy(dx.begin(), dx.end(), xa.begin());
    // return xa;
} else {
    Rcpp::NumericVector xb(xa.size());
    thrust::copy(dx.begin(), dx.end(), xb.begin());
    return xb;
}
}
```

请注意，R 的 double 和 integer 模式是分别处理的，因此上述代码需要针对后一种模式进行调整。

rthsort() 的一个可选参数 decreasing，如果为 TRUE，则指定降序排列。与此相关的是 INTEGER() 函数的使用。这来自 R 内部，而非 Rcpp，但与后者类似。我们输入一个 SEXP 并为其构建 C++ 代理。在这里，输入是一个整数向量（长度为 1）。¹ INTEGER() 的输出是一个 C++ 整数向量，我们想要第一个（也是唯一的）元素，在 C++ 世界中其索引为 0。

然后在下面的语句中使用它：

```
thrust::sort(dx.begin(), dx.end(), thrust::greater<int>());
```

Thrust 有一个可选参数，用于指定排序中使用的比较类型。这里我们指定 Thrust 的内置函数

```
thrust::greater<int>(x,y)
```

如果 x > y，则返回 **真**。由于 Thrust 排序函数的设置方式，这相当于指定降序排列。但我们可以设置自定义排序，使用针对我们的应用量身定制的自定义比较函数。

由于 **Rcpp** 和 Thrust 都模仿 C++ STL，因此它们彼此非常相似；学会其中一个，再学另一个就容易多了。因此，诸如下面这样的语句

```
thrust::copy(dx.begin(), dx.end(), xb.begin());
```

## 10.6 一些计时比较

这里我们比较 R 的内置串行 sort()、我们的多核桶排序实现，以及带有 OpenMP 后端的 Rth 的 rthsort()。²

| n | 函数 | 线程数 | 时间 (s) |
|---|---|---|---|
| 50000000 | sort() | 1 | 11.132 |
| 50000000 | mcbsort() | 4 | 11.173 |
| 50000000 | rthsort() | 4 | 4.162 |
| 50000000 | mcbsort() | 8 | 11.009 |
| 50000000 | rthsort() | 8 | 3.852 |
| 100000000 | sort() | 1 | 21.445 |
| 100000000 | mcbsort() | 4 | 21.856 |
| 100000000 | rthsort() | 4 | 7.647 |
| 100000000 | mcbsort() | 8 | 22.137 |
| 100000000 | rthsort() | 8 | 7.728 |
| 250000000 | sort() | 1 | 90.079 |
| 250000000 | mcbsort() | 4 | 51.951 |
| 250000000 | rthsort() | 4 | 22.865 |
| 250000000 | mcbsort() | 8 | 51.005 |
| 250000000 | rthsort() | 8 | 19.806 |

从 R 切换到 C/C++ 在这里确实收益颇丰。另请注意，纯 R 并行化直到我们尝试最大规模 n = 250000000 时才带来速度优势。即便如此，当我们将线程数从 4 增加到 8 时，mcbsort() 也没有获益。

² 第 10.4 节中直接的 OpenMP 快速排序未被包含在内，因为它不是从 R 调用的。





在 GeForce GTX 550 Ti GPU 上运行 n = 50000000 仅耗时 1.243 秒，不到多核机器上 8 核运行时间的三分之一。然而，n = 100000000 的尝试失败了，原因是显存不足。有关解决方案，请参见第 10.7 节。

## 10.7 分布式数据排序

请回顾第 9 章，其中解释了对于非常大的数据集，将文件分块存储可能是可取的。尽管对用户而言它看起来是一个单一文件，但该文件被分解为许多独立的文件，使用不同的（通常是带编号的）文件名，可能位于不同的磁盘上，甚至在地理位置上相隔很远。Hadoop 分布式文件系统体现了这种方法。

在这种情况下，我们对排序的看法通常与本章前面看到的不同。我们的输入数据可能位于物理上分离的文件中，或者可能在内存中但位于不同的机器上，例如在一个集群中——并且我们可能希望输出具有相同的分布式结构。换句话说，我们将把排序后的数组存储为分块形式，不同的块位于不同的文件或不同的机器上。在本节中，我们将探讨如何实现这一点。

第 2.5 节讨论的网络延迟和带宽问题，在集群和分布式数据集中变得尤为突出。由于排序不是并行操作，这些问题在开发此类环境下的高效并行排序时至关重要。这高度依赖于特定的通信上下文，这里只提出一些一般性建议。

### 10.7.1 超级快速排序

为简单起见，假设我们有 2^k 个进程，ID 编号为 0, 1, 2, ..., 2^k - 1，并且我们的数据分布在各个进程中。我们不会在这里介绍详细信息，但其大致工作原理如下。

共有 k 次迭代。在第 i 次迭代中，进程被分解为称为 i-立方体的不相交组，每个组包含 2^i 个进程，并且每个进程在其 i-立方体内被分配一个伙伴。i-立方体中的一个进程将其中位数广播到 i-立方体中的所有其他进程，本质上充当枢轴。然后每个进程与其伙伴执行比较交换操作，比枢轴小的数字被传输到较低 ID 的伙伴，较大的数字传输到较高 ID 的伙伴。

当一切尘埃落定后，向量将以排序形式存在，尽管再次是跨进程的分布式方式。

# 第 11 章

# 并行前缀扫描

前缀扫描计算累积操作，例如 R 的 cumsum() 用于累积和：

```
> x <- c(12,5,13)
> cumsum(x)
[1] 12 17 30
```

(12,5,13) 的求和扫描结果将为

(12, 12 + 5, 12 + 5 + 13) = (12, 17, 30),

如上文所示。

## 11.1 一般公式

在其一般的抽象形式中，我们有一个结合运算符 $\otimes$，前缀扫描输入对象序列 $(x_0, ..., x_{n-1})$，并输出 $(s_0, ..., s_{n-1})$，其中

```
s_0 = x_0,
s_1 = x_0 \otimes x_1,
s_2 = x_0 \otimes x_1 \otimes x_2,
\dots
s_{n-1} = x_0 \otimes x_1 \otimes ... \otimes x_{n-1}
```

操作数 \(x_i\) 不必是数字。例如，它们可以是矩阵，而 \(\otimes\) 为矩阵乘法。

上面使用的扫描形式称为**包含性**扫描，其中 \(x_i\) 包含在 \(s_i\) 中。**排他性**版本省略 \(x_i\)。因此，例如上面小示例中的排他性累积和向量将为

```
(0, 12, 12 + 5) = (0, 12, 17),
```

## 11.2 应用

前缀扫描已成为实现并行计算算法的流行工具，适用于惊人多样的场景。

例如，考虑一个并行 `filter` 操作，如下所示：

```
> x
[1] 19 24 22 47 27 8 28 39 23 4 43 11 49 45 43
2 13 8 50 41 24 13 7 14 38
> y <- x[x > 28]
> y
[1] 47 39 43 49 45 43 50 41 38
```

为了将此操作并行化，让我们看看如何将其表述为前缀扫描问题，如下所示：

```
> b <- as.integer(x > 28)
> b
[1] 0 0 0 1 0 0 0 1 0 0 1 0 1 1 1 0 0 0 1 1 0 0 0 0 1
> cumsum(b)
[1] 0 0 0 1 1 1 1 2 2 2 3 3 3 4 5 6 6 6 6 7 8 8 8 8 9
```

观察向量 `b` 值发生变化的位置——在第 4、8、11、13、14、15、19、20 和 25 个元素处。但这些正是进入 `y` 的 `x` 元素。

因此，这里 `cumsum()`（一种前缀扫描操作）实现了过滤操作。所以，如果我们能找到并行化前缀扫描的方法，就可以并行化过滤。（上面创建 `b` 以及检查 `b` 中变化值的操作，都是尴尬地并行的。）

而且，出人意料地，这为我们提供了一种并行化快速排序的高效方法。分区步骤——找出所有小于枢轴和大于枢轴的元素——归根结底只是两个过滤操作。桶排序的第一步也是一个过滤操作。

## 11.3 一般策略

那么，我们如何并行化前缀扫描？实际上，对此有相当好的方法。

### 11.3.1 基于对数的方法

并行化前缀扫描的一种常见方法首先处理 \(x_i\) 的相邻对，然后处理间隔两个索引的对，然后是四个、八个，依此类推。

暂时假设我们有 \(n\) 个线程，即每个数据一个线程。显然，这种条件通常不成立，但我们稍后会进行扩展。线程 \(i\) 将处理对 \(x_i\) 的赋值。基本思路如下，以 \(n = 8\) 为例：

- 步骤 1:
  - \(x_1 \leftarrow x_0 + x_1\) (11.2)
  - \(x_2 \leftarrow x_1 + x_2\) (11.3)
  - \(x_3 \leftarrow x_2 + x_3\) (11.4)
  - \(x_4 \leftarrow x_3 + x_4\) (11.5)
  - \(x_5 \leftarrow x_4 + x_5\) (11.6)
  - \(x_6 \leftarrow x_5 + x_6\) (11.7)
  - \(x_7 \leftarrow x_6 + x_7\) (11.8)

- 步骤 2:
  - \(x_2 \leftarrow x_0 + x_2\) (11.9)
  - \(x_3 \leftarrow x_1 + x_3\) (11.10)
  - \(x_4 \leftarrow x_2 + x_4\) (11.11)
  - \(x_5 \leftarrow x_3 + x_5\) (11.12)
  - \(x_6 \leftarrow x_4 + x_6\) (11.13)
  - \(x_7 \leftarrow x_5 + x_7\) (11.14)

- 步骤 3:
  ```
  x_4 <- x_0 + x_4 (11.15)
  x_5 <- x_1 + x_5 (11.16)
  x_6 <- x_2 + x_6 (11.17)
  x_7 <- x_3 + x_7 (11.18)
  ```

在第 1 步中，我们查看相隔 1 个元素的项，然后第 2 步考虑相隔 2 个的项，第 3 步则是 4 个。

为什么这有效？考虑 x_7 的内容随时间如何演变。设 a_i 为原始 x_i，i = 0,1,...,n-1。那么 x_7 在各步骤后的内容如下：

| 步骤 | 内容 |
|---|---|
| 1 | a_6 + a_7 |
| 2 | a_4 + a_5 + a_6 + a_7 |
| 3 | a_0 + a_1 + a_2 + a_3 + a_4 + a_5 + a_6 + a_7 |

因此，最终 x_7 确实将包含它应有的内容。通过 i = 2 的情况可以看出，x_2 最终包含 a_0 + a_1 + a_2，同样符合预期。而且，在这种情况下，“最终”会较早到来，即在第 2 步结束时；这将是下面的一个重要问题。

对于一般 n，路由方式如下。在第 i 步，每个 x_j 既路由到自身，也路由到 x_{j+2^{i-1}}，其中 j = 2^{i-1}。

如果 n 是 2 的幂，则将有 log_2 n 个步骤；否则步骤数为 ⌈log_2 n⌉。

请注意以下要点：

- 上述赋值操作中，位置 x_i 既作为输入又作为输出。在我们的代码实现中，需要注意在读取其值之前不要写入该位置。

实现此目的的一种方法是设置一个辅助数组 y_i。在奇数步骤中，y_i 以 x_i 作为输入进行写入，偶数步骤则反之。这一类方法通常——即我们维护两个数据对象而不是一个，并在两者之间交替——被称为红黑方法，灵感来自棋盘，其中相邻方格颜色不同。在这里，x_i 是“红色”，y_i 是“黑色”。

- 还要注意，随着时间的推移，越来越多的线程将变得空闲；\( x_i \) 最迟在第 \( i \) 步后将不再改变，通常更早。因此，线程 \( i \) 将变得空闲，负载均衡较差。

在多核/多处理器环境中，每个步骤的同步都会带来开销。（如果使用多个块，GPU 的情况更糟。）

现在，如果 \( n\) 大于 \(p\)（即我们的线程数，这是典型情况）怎么办？一种方法是使线程与数据的分配动态化，在每个步骤重新配置。如果在任何给定步骤中有 \(k\) 个非空闲 \(x_i\)，那么我们分配每个线程处理大约 \(k/p\) 个 \(x_i\) 位置。

### 11.3.2 另一种方法

与上述自底向上的方法不同，我们可以只用一层自顶向下地进行，如下所示。如前面所见，自然的方法是将向量分成块，在每个块上运行算法，并以某种方式组合结果：

- (a) 将 \( x_i \) 分成 \( p \) 个块，每个块的大小大约为 \( n/p \)。
- (b) 让每个线程计算其块的前缀扫描。
- (c) 计算各块右端点的前缀扫描。（实际上，我们只需要前 \( p-1 \) 个。）
- (d) 让每个线程根据步骤 (c) 的结果调整其自身的前缀扫描。

以下是这种方法的伪代码。设 Ti 表示线程 i。

```
break the array into p blocks
parallel for i = 0, ..., p-1
  Ti does scan of block i, resulting in Si
  form new array A of rightmost elements of each Si
  do a prefix scan on A
  parallel for i = 1, ..., p-1
    Ti adds Gi to each element of block i+1
```

例如，假设我们有数组

- 2 25 26 8 50 3 1 11 7 9 29 10





希望计算前缀和扫描，即累积和。假设我们有三个线程。我们将数据分成三个部分，

```
2 25 26 8 | 50 3 1 11 | 7 9 29 10
```

然后对每个部分应用扫描：

```
2 27 53 61 | 50 53 54 65 | 7 16 45 55
```

但我们仍然没有整个数组的扫描。例如，那个 50 应该是 61+50 = 111，而 53 应该是 61+53 = 114。换句话说，61 必须加到第二部分 (50,53,54,65) 上，而 61+65 = 126 必须加到第三部分 (7,16,45,55) 上。这就是最后一步，得到

```
2 27 53 61 | 111 114 115 126 | 133 142 171 181
```

## 11.4 并行前缀扫描的实现

上述伪代码易于实现，我们确实将在下面的示例中这样做。但值得注意的是，并行前缀扫描已经在各种库中实现，包括：

- MPI 标准实际上包含内置的并行前缀函数，MPI_Scan()。为 ⊗ 运算符提供了多种选择，例如最大值、最小值、求和和乘积。

- CUDA 或 OpenMP/TBB 的 Thrust 库包含 inclusive_scan() 和 exclusive_scan() 函数。我们将在第 11.6 节中看到一个示例。

- TBB 本身提供 parallel_scan() 函数。

- CUDPP (CUDA 数据并行原语库) 包包含用于排序和其他操作的 CUDA 函数，其中许多基于并行扫描。

其中一些相当复杂，但提供了广泛的通用性。

请注意，前缀扫描通常是 O(n) 操作。因此，第 2.9 节的讨论表明，通信开销可能是一个大问题。库的可用性并不一定意味着它们在您的应用程序或平台上能很好地工作。

## 11.5 使用 OpenMP 的并行 cumsum()

在这里，我们将编写 C++ 代码，使用 OpenMP 进行累积和的并行计算。该代码将通过 Rcpp 从 R 调用。

```
// parallel analog of cumsum(), using OMP

#include <Rcpp.h>
#include <omp.h>

// input vector x, number of desired threads nth
RcppExport SEXP ompcumsum(SEXP x, SEXP nth)
{
    Rcpp::NumericVector xa(x);
    int nx = xa.size();

    // cumulative sums vector
    double csms[nx];

    // set number of threads, and allocate adjustment
    // values vector; INTEGER is a SEXP construct
    int nthreads = INTEGER(nth)[0];
    omp_set_num_threads(nthreads);
    // space to store the block endpoint sums
    double adj[nthreads - 1];

    int chunksize = nx / nthreads;

    // output vector
    Rcpp::NumericVector csout(nx);

#pragma omp parallel
{
    int me = omp_get_thread_num();
    int mystart = me * chunksize;
    int myend = mystart + chunksize - 1;
    if (me == nthreads-1) myend = nx - 1;
    int i;

    // do cumulative sums for my chunk
    double sum = 0;
    for (i = mystart; i <= myend; i++) {
        sum += xa[i];
        csms[i] = sum;
    }
    // find adjustment values
    //
    // first, make sure all the chunk cumsum
    // are ready
    //#pragma omp barrier
    // only one thread need compute and
    // accumulate the right-hand endpoints
    #pragma omp single
    {
        adj[0] = csms[chunksize - 1];
        if (nthreads > 2)
            for (i = 1; i < nthreads - 1; i++) {
                adj[i] = adj[i - 1] + csms[(i + 1)*chunksize - 1];
            }
    }
    // implied barrier at the end of any
    // 'single' pragma

    // do my adjustments
    double myadj;
    if (me == 0) myadj = 0;
    else myadj = adj[me - 1];
    for (i = mystart; i <= myend; i++)
        csout[i] = csms[i] + myadj;
}
// implied barrier at the end of any
// 'parallel' pragma
return csout;
}
```

该代码是我们之前学习的 OpenMP 原则的直接应用。编译和运行如第 5.5.5 节所示。请注意，在 R 调用中必须为 nth 使用 as.integer()，例如：

```
.Call("ompcumsum", x, as.integer(2))
```

### 11.5.1 栈大小限制

在上述代码中，考虑那些看似无害的行，

```
double csms[nx];
...
Rcpp :: NumericVector csout(nx);
```

回顾第 4.1.2 节的讨论，关于局部变量通常如何存储在内存中：每个线程被分配称为栈的内存空间，线程的局部变量存储在其中。在上面的示例中，csms 和 csout 就是这样的变量。

这意味着操作系统通常会限制栈的大小。由于我们的累积和代码通常将在非常大的向量上运行（否则串行版本 R 的 cumsum() 就足够快了），我们存在耗尽栈空间的风险，导致执行错误。

典型的操作系统允许您以各种方式更改默认栈大小。这将在下一节中完成。然而，这引发了一个问题：我们是否想遵循 R 不产生副作用的基本哲学。在我们的设置中，如果我们愿意违反这条非正式规则，我们可以编写上述代码，使 csout 成为 opmcumsum() 的参数之一，而不是其返回值。只要我们的实际 csout 是顶级变量，即在 > 命令行级别设置，它就不会在栈上，因此不会导致栈问题。

### 11.5.2 让我们试一下

我从 C shell 运行了这段代码，首先设置了超过 40 亿字节的大栈空间，以容纳对长度为 5 亿的数组进行累积和计算：

```
% limit stacksize 4000m
```

在 bash shell 中，我会使用 ulimit，例如

```
% ulimit -s 4000000
```

或者，在任何系统上，我都可以将栈大小设置为 gcc 的参数之一。

我在本书前言中描述的 16 核机器上尝试了 2 到 16 个核心，每次相隔 2 个。为了减少采样变化，我在每个核心数值下执行了

![](img/190ef0eade46da319b6cb80785075a77_266_0.png)

图 11.1: OMP 累积和运行时间

三次运行。结果如图 11.1 所示。

对于这个特定的样本大小，增加更多核心大约在 8 个核心时提高速度，之后没有改善。

相比之下，R 的 cumsum() 在三次运行中的中位时间为 10.553。因此，即使是 2 个核心也产生了超过 2 倍的加速比，反映了我们纯粹在 C++ 级别工作的事实。

## 11.6 示例：移动平均

移动平均定义如下。给定输入 $x_1, ..., x_n$ 和窗口宽度 $w$，输出为 $a_w, ..., a_n$，其中

```
a_i = \frac{x_{i-w+1} + ... + x_i}{w} (11.19)
```

目标是在时间 i（i = w, ..., n）时回答“最近的趋势是什么？”这个问题。

### 11.6.1 Rth 代码

Rth 包含函数 rthma() 以并行方式计算移动平均，使用从 Thrust 示例包改编的算法。以下是 C++ 代码，即文件 rthma.cpp 的内容：

```
// Rth interface to Thrust moving-average example ,
// // simple_moving_average.cu in
// github.com/thrust/thrust/blob/master/examples/
// C++ code adapted from example in Thrust docs

#include <thrust/device_vector.h>
#include <thrust/scan.h>
#include <thrust/transform.h>
#include <thrust/functional.h>
#include <thrust/sequence.h>
#include <Rcpp.h>
#include "backend.h" // from Rth

// update function , to calculate current moving
// average value from the previous one
struct minus_and_divide :
public thrust :: binary_function<double , double ,
double >
{
double w;
minus_and_divide(double w) : w(w) {}
__host__ __device__
double operator ()(const double& a,
const double& b) const
{
return (a - b) / w;
}};

// computes moving averages from x of window width w
RcppExport SEXP rthma(SEXP x, SEXP w, SEXP nthreads)
{
Rcpp :: NumericVector xa(x);
int wa = INTEGER(w)[0];

#if RTH_OMP
omp_set_num_threads(INTEGER(nthreads));
#elif RTH_TBB
	bb::task_scheduler_init init(INTEGER(nthreads));
#endif

// set up device vector and copy xa to it
thrust::device_vector<double> dx(xa.begin(),
	xa.end());

int xas = xa.size();
if (xas < wa)
	return 0;

// allocate device storage for cumulative sums,
// and compute them
thrust::device_vector<double>
	csums(xa.size() + 1);
thrust::exclusive_scan(dx.begin(), dx.end(),
	csums.begin());
// need one more sum at (actually past) the end
csums[xas] = xa[xas - 1] + csums[xas - 1];

// compute moving averages from cumulative sums
Rcpp::NumericVector xb(xas - wa + 1);
thrust::transform(csums.begin() + wa, csums.end(),
	csums.begin(), xb.begin(),
	minus_and_divide<double>(wa));

return xb;
}
```

### 11.6.2 算法

同样以 $x_i$ 作为输入，它首先使用 Thrust 函数 `exclusive_scan()` 计算累积和 $c_i$：

```
thrust :: exclusive_scan(dx.begin(), dx.end(),
	csums.begin());
```




这里 **dx** 包含设备（GPU 或 OpenMP/TBB）上的 \(x_i\) 的副本，而 **csums** 将包含我们的累积和 \(c_i\)。

由于 (11.19) 的分子是

```
\(x_{i-w+1} + ... + x_i = c_i - c_{i-w}\) (11.20)
```

然后我们只需计算这些差值 \(c_i - c_{i-w}\) 并除以 \(w\)。

为此，我们使用 Thrust 的 **transform()** 函数：

```
thrust::transform(csums.begin() + wa, csums.end(), csums.begin(), xb.begin(), minus_and_divide(double(wa)));
```

顾名思义，**transform()** 接受一个或多个输入，应用用户指定的变换，并将结果写入输出向量。可以看到，前两个参数首先是左移 \(w\) 位的 \(c_i\)，然后是 \(c_i\) 本身。仿函数计算 (11.20) 中的值并除以 \(w\)：

```
struct minus_and_divide : public thrust::binary_function<double, double, double> { double w; minus_and_divide(double w) : w(w) {} __host__ __device__ double operator()(const double& a, const double& b) { return (a - b) / w; } };
```

### 11.6.3 性能

我再次在 16 核多核机器上运行了代码。由于该机器的超线程度为 2（第 1.4.5.2 节），它可能继续通过 32 个线程提供加速。对于每个线程数，实验首先运行 R 包 **caTools** 中的函数 **runmean()**（“运行均值”，即移动平均），以建立基准运行时间：

```
> n <- 1500000000
```

![](img/190ef0eade46da319b6cb80785075a77_270_0.png)

图 11.2：Rthma 运行时间

```
> x <- runif(n)
> system.time(runmean(x,10))
   user  system elapsed
39.326   15.925   55.334
```

然后我针对不同数量的核心运行了 `rthma()`。请注意，我必须在 OpenMP 和 TBB 之间做出选择，并首先选择了前者。查看图 11.2 中的结果。

同样，由于使用了 C++，即使只使用单个核心，与使用 `runmean()` 相比，我们也已经获得了性能提升。

随着核心数量的增加，我们获得了适度的改进，直到大约 12 个核心。之后性能趋于平稳，可能会出现一些下降，例如如图 2.2 所示。更彻底的研究需要在每个核心数值下进行多次运行时间测试。

那么 TBB 呢？使用 TBB 后端运行 `rthma()`，并允许 TBB 为我们选择核心数量，我的运行时间为 34.233 秒，略好于最佳 OpenMP 时间。

此外，我在 GPU 上尝试了它。由于 GPU 的内存限制，测试用例较小。以下是结果：

```
> n <- 250000000; x <- runif(n);
> system.time(runmean(x,10));
user   system  elapsed
6.972   3.440   10.449
> system.time(.Call("rthma",x,as.integer(10),
as.integer(-1)))
user   system  elapsed
2.628   0.724   3.583
```

这大约是三倍的加速，非常不错，尽管与 GPU 中大量核心数量不成正比。推测这里的通信开销是一个非常大的限制因素。

### 11.6.4 使用 Lambda 函数

如果你有一个允许 C++11 Lambda 函数的编译器，那么如果你使用 Thrust、TBB 或任何使用仿函数的东西，这些可以让你的生活变得简单得多。让我们看看这如何与上面的 C++ 函数 rthma() 一起使用（向下滚动到“已更改代码”）。

```
#include <thrust/device_vector.h>
#include <thrust/scan.h>
#include <thrust/transform.h>
#include <thrust/functional.h>
#include <thrust/sequence.h>
#include <Rcpp.h>
#include "backend.h" // from Rth

// struct minus_and_divide now deleted

RcppExport SEXP rthma(SEXP x, SEXP w, SEXP nthreads)
{
  Rcpp::NumericVector xa(x);
  int wa = INTEGER(w)[0];
  #if RTH_OMP
  omp_set_num_threads(INT(nthreads));
  #elif RTH_TBB
  tbb::task_scheduler_init init(INT(nthreads));
  #endif
  thrust::device_vector<double> dx(xa.begin(),
xa.end());
int xas = xa.size();
if (xas < wa) return 0;
thrust::device_vector<double>
csums(xa.size() + 1);
thrust::exclusive_scan(dx.begin(), dx.end(),
csums.begin());
csums[xas] = xa[xas-1] + csums[xas-1];
Rcpp::NumericVector xb(xas - wa + 1);
// changed code
thrust::transform(csums.begin() + wa, csums.end(),
csums.begin(), xb.begin(),
// lambda function
[=](double& a, double& b) { return ((a-b)/wa);
});
return xb;
}
```

这一行到底发生了什么

```
[=](double& a, double& b) { return ((a-b)/wa); });
```

我们在这里创建一个函数对象，就像在早期版本中在结构体内使用 operator() 表示法所做的那样。但在这里，我们是在当场这样做，作为 thrust::transform() 的一个参数。这类似于 R 中匿名函数的概念。详细信息如下：

- [=] 中的括号告诉编译器，一个函数对象即将开始。（= 符号将很快解释。）
- 函数 rthma() 中的局部变量 wa 被视为我们 Lambda 函数的“全局”变量，因此可以访问它，而无需将 wa 作为参数传递给该函数。（这也类似于 R 的情况。）我们说 wa 被该函数捕获。
- = 表示我们希望按值使用 wa，即仅使用其值，而不是我们希望引用的指针。如果是后者（具有更改所指向位置的能力），我们会使用 & 而不是 =。
- 这里 a 和 b 是普通参数。

## 11.6 示例：移动平均

这一切比使用仿函数要清晰和整洁得多！

顺便说一句，在使用 g++ 进行编译时，我确实需要添加 -std=c++11 编译器标志才能使用 Lambda 函数。

# 第 12 章

# 并行矩阵运算

矩阵是 R 语言中的核心类型之一，以至于甚至有一本名为 *使用 R 进行矩阵代数实践* (Hrishikesh Vinod, World Scientific, 2011) 的整本书。近年来，矩阵的应用范围已扩展，从回归分析和主成分等传统领域扩展到图像处理和社交网络中随机图的分析。

在现代应用中，矩阵通常非常大，拥有数万行甚至更多的尺寸很常见。因此，对并行矩阵算法有巨大需求，这是本章的主题。

可供 R 程序员使用的并行矩阵软件数不胜数。例如，对于 GPU，有 R 包 `gputools`、`gmatrix`（这个尤其值得注意，因为它使我们能够遵循“就地留存”原则，第 2.5.2 节）、`MAGMA` 等等。事实上，越来越多的此类软件正在开发中。另请参见 PLASMA 和 `HPLAR`，以及 `pbdDMAT`。

因此，本章无法全面介绍 R 中并行线性代数的所有内容。此外，在某些特殊情况下，库并不完全满足我们的需求。因此，我们的介绍将主要包括基本的一般原则，并附带一些库的示例。示例中库的选择将主要基于安装和使用的便捷性。

## 12.1 分块矩阵

并行处理当然依赖于找到一种分区待完成工作的方法。在矩阵算法的情况下，这通常通过将矩阵分为块来完成，这些块如今通常称为瓦片（tiles）。

例如，设

```
A = \left( \begin{matrix} 1 & 5 & 12 \\ 0 & 3 & 6 \\ 4 & 8 & 2 \end{matrix} \right) \quad (12.1)
```

和

```
B = \left( \begin{matrix} 0 & 2 & 5 \\ 0 & 9 & 10 \\ 1 & 1 & 2 \end{matrix} \right), \quad (12.2)
```

使得

```
C = AB = \left( \begin{matrix} 12 & 59 & 79 \\ 6 & 33 & 42 \\ 2 & 82 & 104 \end{matrix} \right). \quad (12.3)
```

我们可以将 A 分块为

```
A = \left( \begin{matrix} A_{11} & A_{12} \\ A_{21} & A_{22} \end{matrix} \right), \quad (12.4)
```

其中

```
A_{11} = \left( \begin{matrix} 1 & 5 \\ 0 & 3 \end{matrix} \right), \quad (12.5)
```

```
A_{12} = \left( \begin{matrix} 12 \\ 6 \end{matrix} \right), \quad (12.6)
```

```
A_{21} = ( 4 \quad 8 ) \quad (12.7)
```


和

\( A_{22} = \left( \begin{array}{ c } 2 \end{array} \right) \).

同样，我们将 B 和 C 划分为与 A 大小兼容的块（“兼容”将在稍后解释），

\( B = \left( \begin{array}{ c c } B_{11} & B_{12} \\ B_{21} & B_{22} \end{array} \right) \)

和

\( C = \left( \begin{array}{ c c } C_{11} & C_{12} \\ C_{21} & C_{22} \end{array} \right) ,\)

例如

\( B_{21} = \left( \begin{array}{ c c } 1 & 1 \end{array} \right) \).

关键点是，如果我们假设这些子矩阵是数字，矩阵乘法仍然有效。矩阵 A、B 和 C 都将被视为 "2 x 2" 大小，在这种情况下，我们将有例如

\( C_{11} = A_{11}B_{11} + A_{12}B_{21},\)

（在右边的表达式中，我们仍然将 \(A_{11}\) 等视为矩阵，尽管我们是通过假设它们是数字来得到这个方程的。）

读者应该验证这作为矩阵确实是正确的，即，右边的计算确实产生一个等于 \(C_{11}\) 的矩阵。现在你可以看到需要什么样的兼容性了。例如，\(B_{11}\) 中的行数必须与 \(A_{11}\) 中的列数匹配，等等。

## 12.2 示例：Snowdoop 方法

假设我们希望计算矩阵乘积 \(AB\)。在 Snowdoop 上下文中，乘数 \(A\) 可能存储在各个节点的分块中。或者，另一种情况可能是我们希望使用 GPU，但 \(A\) 太大无法装入 GPU 的内存。在这种情况下，我们同样可能希望以分块形式处理 A。请注意，这是分块（tiling）的一个特例。在这里，我们将看到如何处理这个问题，以 GPU 情况为例进行说明。

考虑计算乘积 $Ax$，其中 $A$ 是矩阵，$x$ 是一个合适的向量。假设 $A$ 太大无法装入我们的 GPU。我们的策略很简单：将 $A$ 分解为行块，用 $x$ 乘以 $A$ 的每个块，并将结果连接起来得到 $Ax$，就像我们在第 1.4.4 节中所做的那样。代码同样简单，例如使用 **gputools**（第 6.7.1 节）：

```r
# GPUTiling.R
biggpuax <- function(a,x,ntiles)
{
  require(parallel)
  require(gputools)
  nr <- nrow(a)
  y <- vector(length=nr)
  tilesize <- floor(nr / ntiles)
  for (i in 1:ntiles) {
    tilebegin <- (i-1) * tilesize + 1
    tileend <- i * tilesize
    if (i == ntiles) tileend <- nr
    tile <- tilebegin:tileend
    y[tile] <- gpuMatMult(a[tile,,drop=FALSE],x)
  }
  y
}
```

请注意，在此（单）GPU 上下文中，虽然块内的工作是并行完成的，但块之间仍然是串行的。此外，我们还会产生 CPU 和 GPU 之间通信的开销。这可能会阻碍我们实现加速的努力。

另一方面，如果我们有多个 GPU，或者我们处于 Snowdoop 环境中，这种分区可能会带来好处。

## 12.3 并行矩阵乘法

由于许多并行矩阵算法都依赖于矩阵乘法，一个核心问题是如何并行化该操作，推广上一节中的分块方法。

由于乘法是“尴尬地并行”的，人们起初可能会认为高效地实现它很容易。然而，正如我们将看到的，任何平台上都存在严重的开销问题。

用 AB 表示我们想要的乘积。为了简单起见，假设要相乘的每个矩阵的维度都是 n x n。用 p 表示“进程”的数量，例如共享内存线程或消息传递节点。

### 12.3.1 消息传递系统上的乘法

第 1.4.4 节和第 12.2 节展示了如何在 snow 中并行化矩阵-向量乘积计算，方法是将矩阵行分解为块，然后利用矩阵的分块特性。矩阵-矩阵乘积的计算可以以同样的方式进行。但还有更复杂的方法可用。

#### 12.3.1.1 分布式存储

回顾将文件分解为块的概念，例如 Hadoop 分布式文件系统。消息传递环境中的典型算法假设乘积 AB 中的矩阵 A 和 B 在集群的节点之间以分布式方式存储，并且乘积也将以分布式方式存储。

除了正式的 MapReduce 环境外，这种情况可能出于多种原因发生：

- 应用程序的性质使得每个节点只拥有 A 和 B 的一部分是自然的。
- 一个节点，例如节点 0，最初包含所有 A 和 B，但为了节省网络通信时间，它只将这些矩阵的部分发送给每个节点。
- 整个矩阵无法装入各个节点的可用内存中。

#### 12.3.1.2 福克斯算法

为了便于说明，让我们假设 √p 可以整除 n，并将每个矩阵分割为大小为 √p × √p 的块。每个矩阵将被分成 m 行和 m 列的块，其中 m = n / √p。

考虑负责计算乘积 C 的块 (i,j) 的节点，它按以下方式计算：

$C_{ij} = A_{i1}B_{1j} + A_{i2}B_{2j} + ... + A_{ii}B_{ij} + ... + A_{i,m}B_{m,j}$ (12.13)

在这里（仅在本节中）将行和列从 0 而不是 1 开始编号会很方便，因为代码使用基于该设置的 mod 运算符。现在将 (12.13) 重新排列，将 $A_{ii}$ 放在第一位：

$A_{ii}B_{ij} + A_{i,i+1}B_{i+1,j} + ... + A_{i,m-1}B_{m-1,j} + A_{i0}B_{0j} + A_{i1}B_{1j} + ... + A_{i,i-1}B_{i-1,j}$ (12.14)

然后算法如下。正在处理 $C_{ij}$ 计算的节点执行以下操作（与其他正在处理其自身 i 和 j 值的节点并行）：

```
iup = i+1 mod m;
idown = i-1 mod m;
for (k = 0; k < m; k++) {
    km = (i+k) mod m;
    broadcast(A[i,km]) to all nodes handling row i of C;
    C[i,j] = C[i,j] + A[i,km]*B[km,j]
    send B[km,j] to the node handling C(idown,j)
    receive new B[km+1 mod m,j] from the node
    handling C[iup,j]
}
```

主要思想是让各种计算节点反复相互交换子矩阵，时间安排得使得一个节点在“准时”收到其计算所需的子矩阵。

该算法可以以显而易见的方式调整以适应非方阵等情况。

#### 12.3.1.3 开销问题

在集群环境中，网络通信的常规开销问题是核心。

这里有很多机会重叠计算和通信，这是解决通信问题的最佳方式。（回顾 *延迟隐藏* 的概念，第 2.5 节。）

显然，该算法最适合于我们在 *网状* 拓扑中具有 PE（第 2.5.1.2 节）的环境，这意味着每个 PE 连接到其“北”、“南”、“东”和“西”邻居，或者类似的结构，甚至是环形网。例如，MPI 广播操作结合其高级通信器功能，可以真正利用这一点。

### 12.3.2 多核机器上的乘法

由于串行形式的矩阵乘法由嵌套循环组成，在 OpenMP 中并行化该操作的一种自然方式是通过 **for** pragma，例如

```cpp
// nrowsa is the number of rows of A etc .
#pragma omp parallel for
for (i = 0; i < nrowsa; i++)
  for (j = 0; j < ncolsb; j++) {
    sum = 0;
    for (k = 0; k < ncolsa; k++)
      sum += a[i][k] * b[k][j];
    c[i][j] = sum;
  }
```

这并行化了外层循环。用 _p_ 表示线程的数量。由于该循环中的每个 i 值处理 _A_ 的一行，我们在这里所做的是将矩阵分解为 _A_ 的 _p_ 组行。一个线程计算 _A_ 的一行与 _B_ 的全部乘积，这成为 _C_ 的相应行。

不过，请注意，根据第 122 页的讨论，我们知道这些行组不一定是“块”；给定线程处理的 _A_ 的行可能不是连续的。我们稍后将回到这一点。

#### 12.3.2.1 开销问题

首先，必须考虑缓存效应。（读者可能希望在继续之前回顾第 2.3.1 节和第 5.8 节。）暂时假设我们纯粹在 C/C++ 中工作，它使用行优先存储。





当我们执行上面最内层（“k”）循环时，我们正在遍历 A 的一行和 B 的一列。因此，A 和 C 的空间局部性相当好，但 B 的局部性较差。R 当然使用列主序存储，但同样的考虑因素也适用。

此外，如前所述，任何给定线程执行的行可能不连续，这又会不利地影响空间局部性。我们可能希望通过使用第 5.3 节中介绍的分块参数来补救这一点，例如。

我们无法在所有地方都获得良好的局部性，因此我们可以保持现状，但还有其他考虑因素。一个问题是任务粒度。如前所述，例如在第 5.3 节中，如果任务大小过大，我们在计算接近结束时可能会面临负载不均衡的风险。如果我们只对 A 进行分块，可能难以设置足够小的任务大小。

因此，高效的共享内存软件通常还会并行化上述 A 和 C 的列上的工作，这样我们不仅并行化上面的“i”循环，还并行化“j”循环。在 OpenMP 中，可以使用 collapse 子句。例如，

```
#pragma omp for collapse (2)
```

意思是，“并行化接下来的 2 个嵌套循环。”

还有另一个问题——拥有对齐的数据对象。嗯，你可不想要未对齐的数据，对吧？但说真的，这确实是个大问题，如下所示。

设 r 为矩阵 A 在内存中起始的内存地址。如果 r 不是缓存块大小（例如 64 字节）的倍数，那么 A 将从某个内存块的中间开始。假设矩阵 B 的一部分也在该块中。那么我们可能会遇到第 5.8 节中讨论的伪共享问题。这可能会显著拖累性能。我们可能可以让编译器为我们对齐对象，或者我们可以简单地在 A 的开头放置一些“填充”零，以便 A 的“真实”部分从 64 的倍数地址开始。

如你所见，良好的并行计算有时需要进行一些底层调整。

### 12.3.3 GPU 上的矩阵乘法

再次考虑矩阵乘积 AB = C。鉴于 CUDA 在使用大量线程时往往效果更好，一个自然的选择是让每个线程计算乘积 _C_ 的一个元素，如下所示：

```c
__global__ void matmul(float *a, float *b, float *c,
                       int nrowsa,int ncolsa,int ncolsb)
{
  int k, i, j; float sum;
  // this thread will compute c[i][j]; the values of
  // i and j will be determined according to thread
  // and block ID (not shown)
  sum = 0;
  for (k = 0; k < ncolsa; k++)
    // add a[i,k] * b[k,j] to sum
    sum += a[i*ncolsa+k] * b[k*ncolsb+j];
  // assign to c[i,j]
  c[i*ncolsb+j] = sum;
}
```

这应该能产生良好的加速比。但我们可以做得更好，好得多，如下面所述。

#### 12.3.3.1 开销问题

与 GPU 上的典型情况一样，内存问题是核心。首先，如果要相乘的矩阵尚未位于“设备”（即 GPU 内存）中，则必须将其复制到那里，从而导致延迟。

其次，请再次注意，大型矩阵可能无法放入 GPU 内存。在这种情况下，我们必须采用分块，如第 12.2 节所述（除了 GPU 计算本身进行的任何分块之外），这意味着我们将多次承担复制开销。

另一个内存问题是步长（第 3.11 节）。在多核机器和 GPU 上编程之间的一个重大区别是，在后者中，通常可以获得关于硬件结构的高度详细信息，例如 GPU 内存交错因子。在为最大性能调整我们的算法时，我们希望设计一个使所有存储体都保持忙碌的步长。

最后，还有 GPU 共享内存的问题。请记住，这个名称具有误导性；实际上，这种内存是程序员管理的缓存。¹ 必须编写代码将数据在 GPU 全局内存和共享内存之间复制，以利用后者的速度。

例如，以下是 Prof. Richard Edgar 在一次演讲中展示的 CUDA 矩阵乘法代码片段：

```c
for (int a = aBegin, b = bBegin; a <= aEnd; a += aStep, b += bStep) {
  __shared__ float As[BLOCK_SIZE][BLOCK_SIZE];
  __shared__ float Bs[BLOCK_SIZE][BLOCK_SIZE];
  // Load matrices from global memory to shared memory
  // Each thread loads one element of each sub-matrix
  As[ty][tx] = A[a + (dc.wA * ty) + tx];
  Bs[ty][tx] = B[b + (dc.wB * ty) + tx];
}
```

这里 A 和 B 位于 GPU 全局内存中，我们将它们的块复制到共享内存数组 As 和 Bs 中。由于代码的设计使得 As 和 Bs 在执行的某个期间被频繁访问，因此承担复制延迟以利用快速共享内存是值得的。

幸运的是，CUBLAS 库的作者已经为你处理了所有这类问题。他们编写了非常精细的手工调优代码以实现良好性能，充分利用 GPU 共享内存等等。

## 12.4 BLAS 库

### 12.4.1 概述

BLAS 是 Basic Linear Algebra Subprograms 的缩写，是一个执行非常低级操作（例如矩阵加法和乘法）的函数库。如下面将讨论的那样，有多种 BLAS 实现，它们都（在不同程度上）针对良好的缓存行为和其他良好性能进行了定制。

R 使用“原生” BLAS，即 CBLAS，例如它是 Ubuntu Linux 的标准组件。但是，可以从源代码构建 R 以包含自己喜欢的 BLAS，或者使每次运行 R 时都能动态选择 BLAS。

2. 相同或类似的代码在 NVIDIA CUDA Samples 网站上有完整版本。

因此，即使在普通的串行计算中，例如 R 的 %*% 运算符，矩阵操作的速度也可能因你构建 R 所使用的 BLAS 版本而异。

在我们这里的并行计算背景下，特别感兴趣的一个 BLAS 版本是 OpenBLAS，它是一个多线程版本，可以在多核机器上带来性能提升，并且还包含各种效率改进，即使在串行情况下也能大大提高性能。我们将在第 12.5 节中更仔细地研究它。

如所述，还有 CUBLAS，它是针对 NVIDIA GPU 的 BLAS 版本，高度针对该平台进行了定制。许多 R 包，例如 gputools 和 gmatrix，都使用这个库，当然你也可以编写自己的特殊用途 R 接口来连接它，例如使用 Rcpp 将其与 R 接口。

对于消息传递系统（集群或多核），有 PBLAS，它设计为在 MPI 之上运行。MAGMA 库及其 R 接口 magma 旨在在混合平台上获得良好性能，即同时拥有 GPU 的多核系统。

BLAS 库还构成了执行更高级矩阵操作（例如矩阵求逆和特征值计算）的库的基础。LAPACK 是此目的广泛使用的包，ScaLAPACK 用于 PBLAS 也是如此。

## 12.5 示例：OpenBLAS 的性能

OpenBLAS 相对较新，它接手了一个已停止的项目 GotoBLAS。其长期前景尚不清楚，但它确实看起来非常有前景。

对于下面的计时实验，我只是将默认 BLAS 切换到了 OpenBLAS。这需要设置一些文件权限，由于我运行在一台我没有 root 权限的机器上，我安装了自己的 R 副本，位于目录 /home/matloff/MyR311 中。（我必须使用 --with-shared-blas 选项构建 R。）我还下载并构建了 OpenBLAS，将其安装在 /home/matloff/MyOpenBLAS 中。然后我需要通过符号链接替换 R 标准 BLAS 库，如下所示。

我进入目录 /home/matloff/MyR311/lib/R/lib 并执行了以下操作

```
$ mv libRblas.so libRblas.so.SAVE
$ ln -s /home/matloff/MyOpenBLAS/lib/libopenblas.so \
libRblas.so
```

因此，现在每当我运行 R 时，它加载的是 OpenBLAS 而不是默认 BLAS。

OpenBLAS 是一个多线程应用程序。它不使用 OpenMP 来管理线程，但确实允许使用 OpenMP 环境变量设置线程数，例如在 **bash** shell 中，

```
$ export OMP_NUM_THREADS=2
```

如果未设置线程数，OpenBLAS 将使用所有可用内核。³ 不过，请注意，这可能不是最优的，正如我们稍后将看到的。

3. 如果机器具有超线程（第 1.4.5.2 节），“内核”的数量将是内核数量与超线程程度的乘积。

重要的是，我所要做的就是这些。从那时起，如果我想并行计算矩阵乘积 AB，我只需使用普通的 R 语法：

```
> c <- a %*% b
```

我在本书前言中描述的 16 核机器上，对大小为 5000 × 5000 的随机矩阵运行了 1、2、4、6、8、10、12、14 和 16 个核心的缩放操作。让我们看看图 12.1 中的计时。尽管存在相当大的采样变异性，我们需要进行多次运行才能得到更平滑的图表，但结果很明确：我们实现了线性加速（例如，将核心数量加倍大约会将运行时间减半），直到大约六个核心，之后收益递减（如果是正收益的话）。

请注意，并非所有多核系统都相同，就资源共享方式而言，例如在核心组内。例如，多个核心可能共享一个缓存。因此，很难预测对于任何给定应用程序和任何给定硬件平台，“收益递减”效应将在什么时候出现。

数值算法的性能不仅仅关乎速度；我们还必须考虑准确性。OpenBLAS 的速度不仅来自利用多个内核，还来自对代码的各种调整，从而实现非常高的优化程度。因此，可以想象一个开发团队如此痴迷于速度，以至于他们可能在数值准确性方面走捷径。因此，后者是一个合理关切的主题。

我进行了一项简短的实验来调查这一点。我生成了 p × p 相关矩阵，所有变量对的相关系数均为 ρ，使用如下代码

```r
covrho <- function(p, rho) {
m <- diag(p)
```





![](img/190ef0eade46da319b6cb80785075a77_287_0.png)

## 图 12.1: OpenBLAS 运行时间

```
m[row(m) != col(m)] <- rho
m
}
```

所选应用是特征值计算，使用 R 的 eigen() 函数。我在 16 核机器上运行了此代码，该机器的超线程度为 2，且未指定线程数，因此 OpenBLAS 可能使用了 32 个线程。

首先，再做一次计时：当 p = 2500 且 rho = 0.95 时，OpenBLAS 轻松击败了 R 的标准 BLAS，耗时 12.101 秒，而标准 BLAS 为 57.407 秒。

现在，进行准确性测试：根据我博客读者 Mad (Data) Scientist 的建议，我首先设置了一个 R 参数，以在输出中显示 20 位小数：

```
options(digits = 20)
```

对于原生 R，报告的主特征值为 2375.050000000147338，而 OpenBLAS 给出的值为 2375.049999999991087。相对差异约为 $10^{-14}$，对于这样一个病态矩阵来说，这似乎相当不错。$^4$ 当然，我们不知道哪个报告的特征值更接近“真实”值。

不言而喻，如果你正在使用 OpenBLAS 并且已经使用了机器上的所有核心，那么同时使用 OpenMP 之类的技术可能不会带来收益。

## 12.6 示例：图连通性

设 $n$ 表示图中的顶点数量。与之前一样，定义图的*邻接矩阵* $A$ 为 $n \times n$ 矩阵，其元素 $(i, j)$ 等于 1（如果存在连接顶点 $i$ 和 $j$ 的边，即 $i$ 和 $j$ 是“相邻”的），否则为 0。设 $R^{(k)}$ 表示由 1 和 0 组成的矩阵，其中元素 $(i, j)$ 为 1 表示我们可以在 $k$ 步内从 $i$ 到达 $j$。（注意，$k$ 是上标，而不是指数。）

此外，我们的主要目标是计算相应的*可达矩阵* $R$，其 $(i, j)$ 元素为 1 或 0，取决于是否可以从 $i$ 通过某条多步路径到达 $j$。特别是，我们有兴趣确定图是否**连通**，这意味着每个顶点最终都能到达其他每个顶点，当且仅当 R 由全 1 组成时成立。让我们考虑 $R^{(k)}$ 和 $R$ 之间的关系。

### 12.6.1 分析

首先，请注意

\( R = b(\sum_{k=1}^{n-1} R^{(k)}) \) (12.15)

其中 b() 执行布尔运算，将非零数字变为 1，并保持 0 为 0。

$^4$该术语意味着矩阵的微小变化可能导致输出的大幅变化，在此例中是主特征值。在这种情况下，舍入误差可能非常严重。

因此，如果我们计算所有的 \(R^{(k)}\)，那么我们就得到了 \(R\)。但我们可以采用一个技巧来避免全部求出它们。

为了理解这一点，假设存在从顶点 8 到顶点 3 的 16 步路径。如果图是*有向*的，即 \(A\) 不是对称的，那么可能不存在从顶点 3 出发最终返回该节点的路径。如果是这样，则

\(R_{83}^{(16)} = 1\) (12.16)

但

\(R_{83}^{(k)} = 0, k > 16\) (12.17)

因此，看起来我们确实需要计算所有的 \(R^{(k)}\)。但实际上我们可以避免这一点，即先对图进行微小修改：我们从每个顶点到其自身添加人工“边”。在矩阵术语中，这意味着将 \(A\) 的对角元素设置为 1。

现在，在上面的示例中，我们有

\(R_{83}^{(k)} = 1, k \ge 16\) (12.18)

因为在第 16 步之后，我们可以继续从顶点 3 到其自身 \(k - 16\) 次。

这为我们节省了大量工作——我们只需计算 \(R^{(n-1)}\)。那么，如何做到这一点呢？我们还需要最后一个要素：

\(R^{(k)} = b(A^k)\) (12.19)

为什么这是正确的？例如，考虑尝试在两步内从顶点 2 到达顶点 7。可能性如下：

- 从 2 到 1，然后从 1 到 7，或
- 从 2 到 2，然后从 2 到 7，或
- 从 2 到 3，然后从 3 到 7，或
- ...

但这意味着

$R_{27}^{(2)} = b(a_{21}a_{17} + a_{22}a_{27} + a_{23}a_{37} + ...)$ (12.20)

关键点在于，这里传递给 b() 的参数是 $(A^2)_{27}$，从而验证了 (12.19)。

因此，原始的图连通性问题归结为矩阵幂问题。我们只需计算 $A^{n-1}$（然后应用 b()）。

### 12.6.2 “对数技巧”

此外，我们还可以使用“对数技巧”来节省那里的计算量。假设我们想要某个矩阵 $B$ 的 16 次幂。我们可以对其平方，得到 $B^2$，然后再平方，得到 $B^4$。再进行两次平方，就能得到 $B^8$ 和 $B^{16}$。这样只需四次矩阵乘法运算，而不是 15 次。一般来说，对于幂 $2^m$，我们需要 $m$ 个步骤。

在我们的图连通性设置中，我们需要幂 $n-1$，但我们不妨追求幂

$2^{\lceil \log_2 n - 1 \rceil}$ (12.21)

### 12.6.3 并行计算

任何用于矩阵乘法的并行工具都可用于计算矩阵幂，例如 OpenBLAS 或 GPU。此外，下一节将介绍我的 CRAN 包 matpow，可用于促进该过程。

顺便说一句，本书的一位内部审稿人提出了以下问题：矩阵 $A$ 很可能可以对角化，即，可以找到一个矩阵 C，使得

$A = C^{-1}DC$ (12.22)

其中 $D$ 是一个对角矩阵，其元素是 $A$ 的特征值（附录 A）。然后

$A^k = C^{-1}D^kC$ (12.23)

矩阵 \( D^k \) 很容易计算。因此，如果有人有一种寻找矩阵特征值的并行方法（这也会给出 \( C \)），那么这将是计算 \( A^k \) 的另一种并行方法。

然而，特征值的求解并非一种容易并行化的操作。而且，在我们的图连通性应用中，我们需要精确数字，没有舍入误差。

实际上，计算特征值的一种方法确实涉及矩阵幂。

### 12.6.4 matpow 包

我与 Jack Norman 共同开发的矩阵幂计算包 **matpow**，在 CRAN 上发布，能够实现灵活、方便的矩阵幂计算。

#### 12.6.4.1 特性

**matpow** 包在两个重要方面具有灵活性：

- 可以指定用户提供的 **回调** 函数，从而能够在每次迭代结束时执行特定于应用程序的操作。例如，如果有人正在使用幂法求解特征值，可以在每次迭代后检查收敛性，如果已达到收敛，则结束迭代过程。
- 可以容纳任何类型的矩阵类/乘法类型——内置的 R "matrix" 类、GPU 乘法等等。这意味着我们可以轻松并行化矩阵幂的计算。

## 12.7 求解线性方程组

假设我们有一组方程

```
\( a_{i1}x_1 + \dots + a_{i,n}x_n = b_i, \ i = 1, \dots, n, \quad (12.24) \)
```

其中 \( x_i \) 是要求解的未知数。此类系统在数据科学中经常出现，例如在线性回归分析、最大似然估计的计算等方面。

如您所知，此系统可以紧凑地表示为

$Ax = b, \qquad (12.25)$

其中 \(A\) 是 \(n \times n\) 矩阵，元素为 \(a_{ij}\)，而 \(x\) 和 \(b\) 是 \(n \times 1\) 向量，元素为 \(b_i\)。

原则上，我们可以通过计算 \(A^{-1}b\) 来简单地找到 \(x\)。然而，我们需要考虑数值精度以及我们的方法在多大程度上是“尴尬并行”（或不是）等方面。

### 12.7.1 经典方法：高斯消元法和 LU 分解

通过将列向量 \(b\) 附加到 \(A\) 的右侧，形成 \(n \times (n + 1)\) 矩阵 \(C = (A|b)\)。然后我们对 \(C\) 的行进行操作，最基本版本的顺序情况伪代码如下

```
for ii = 1 to n
    divide row ii by c[ii][ii]
    for r = 1 to n, r != ii
        replace row r by row r - c[r][ii] times row ii
```

在上述伪代码的除法操作中，\(c_{ii}\) 可能为 0 或接近 0。在这种情况下，会执行一个主元操作（未在伪代码中显示）：首先将该行与下方的另一行交换。

这将 \(C\) 转换为简化行阶梯形，其中 \(A\) 现在是单位矩阵 \(I\)，而 \(b\) 现在是我们的解向量 \(x\)。（如果进行了任何主元操作，我们必须将 \(b\) 重新排列为原始顺序。）

一个重要的变体是仅转换为行阶梯形。这意味着 \(C\) 最终变为上三角形式，所有 \(i > j\) 的元素 \(c_{ij}\) 为 0，且所有对角元素均等于 1。伪代码如下：

```
for ii = 1 to n
    divide row ii by c[ii][ii]
    for r = ii+1 to n // vacuous if r = n-1
        replace row r by row r - c[r][ii] times row ii
```

这对应于一组新的方程，



c11x1 + c11x1 + c22x2 + ... + c1,nxn = b1
c11x1 + c22x2 + ... + c1,nxn = b1
c22x2 + ... + c2,nxn = b2
...
cn,nxn = bn

我们然后通过回代法求得 $x_i$：

```
x[n] = b[n] / c[n,n]
for i = n-1 downto 1
x[i] =
(b[i]-c[i][n-1]*x[n-1]-...-c[i][i+1]*x[i+1])/c[i][i]
```

求行阶梯形与著名的LU分解相关，它将A写为

$A = LU$

其中L和U分别是下三角矩阵和上三角矩阵。可以通过回代法求得L和U的逆，然后得到

$A^{-1} = U^{-1}L^{-1}$ (12.26)

目前，R为其solve()函数使用这种方法，（由用户选择）要么求解Ax = b，要么直接求得A$^{-1}$。

总的来说，行阶梯形应该能为我们节省一些工作，因为我们不必像在简化行阶梯形中那样反复处理矩阵的上部行。

使用主元时，两种形式的数值稳定性都很好。但并行性如何呢？在简化行阶梯形中这很容易，因为我们可以静态地将一组行分配给每个线程。但在行阶梯形中，随着时间的推移，需要处理的行越来越少，这使得让所有线程保持忙碌变得更加困难。

### 12.7.2 雅可比算法

可以将(12.24)改写为

\(x_i = \frac{1}{a_{ii}}[b_i - (a_{i1}x_1 + ... + a_{i,i-1}x_{i-1} + a_{i,i+1}x_{i+1} + ... + a_{i,n}x_n)], i = 1, ..., n.\) (12.27)

这暗示了求解方程的一种自然迭代算法：我们从初始猜测开始，例如，对所有i令\(x_i = b_i\)。在第\(k^{次}\)迭代时，我们将第\(k^{次}\)猜测代入(12.27)的右侧，从而得到第\((k+1)^{次}\)猜测。我们继续迭代，直到连续猜测之间的差异足够小以表明收敛。

如果A的每个对角元素的绝对值大于其所在行中其他元素绝对值之和，则该算法保证收敛。但如果我们的初始猜测接近x的真实值，它也应该工作良好。

最后一个条件可能看起来不现实，但在数据科学中，我们有许多迭代算法在每次迭代时都需要矩阵求逆（或等价操作），例如R中的广义线性模型（glm）、多参数最大似然估计等等。雅可比方法在此处可能适用于从一次迭代到下一次迭代更新矩阵逆。

#### 12.7.2.1 并行化

并行化此算法很容易：只需将每个进程分配给处理\(x = (x_0, x_1, ..., x_{n-1})\)的一部分。请注意，这意味着每个进程必须确保在每次迭代后，所有其他进程都能获得其部分的新值。

为了并行化此算法，请注意，在矩阵术语中，(12.27)可以表示为

\(x^{(k+1)} = D^{-1}(b - Ox^{(k)})\) (12.28)

其中D是由A的对角元素组成的对角矩阵（因此其逆只是由这些元素的倒数组成的对角矩阵），O是通过将A的对角元素替换为0得到的方阵，而\(x^{(i)}\)是我们在第\(i^{次}\)迭代中对x的猜测。这将问题归约为矩阵乘法，因此我们可以通过利用并行矩阵乘法的方法来并行化雅可比算法。

### 12.7.3 示例：R/gputools中的雅可比算法实现

下面是使用`gputools`的R代码：

```
jcb <- function(a,b,eps) {
n <- length(b)
d <- diag(a) # a vector, not a matrix
tmp <- diag(d) # a matrix, not a vector
o <- a - diag(d)
di <- 1/d
x <- b # initial guess, could be better
repeat {
 oldx <- x
 tmp <- gpuMatMult(o,x)
 tmp <- b - tmp
 x <- di * tmp # elementwise multiplication
 if (sum(abs(x-oldx)) < n * eps) return(x)
}
}
```

### 12.7.4 QR分解

著名的*QR分解*将我们的矩阵*A*分解为

\( A = QR \)

其中*Q*和*R*分别是正交矩阵和上三角矩阵（第A.5节）。由于其数值稳定性和串行速度，这是线性回归和特征值问题的首选方法；根据计算的量，在某些问题中，其时间复杂度为*O*(*n*<sup>2</sup>)，例如，而不是像高斯消元法那样为*O*(*n*<sup>3</sup>)。

然而，它很难并行化。尽管如此，它是**gputools**中函数`gpuSolve()`所使用的方法，这是基础R中`solve()`的类似物。

### 12.7.5 一些计时结果

如前所述，R的solve()函数使用LU分解。使用OpenBLAS作为BLAS库，以不同数量的线程运行了计时实验。为了比较，solve()使用R的内置BLAS以及gputools中的gpuSolve()函数运行。使用了上述描述的同一台具有2个超线程度的四核机器。

以下是针对随机4000 x 4000矩阵的结果：

| 平台 | 时间 |
|---|---|
| 内置 BLAS | 107.408 |
| GPU | 78.061 |
| OpenBLAS, 1 个线程 | 6.612 |
| OpenBLAS, 2 个线程 | 3.593 |
| OpenBLAS, 4 个线程 | 2.087 |
| OpenBLAS, 6 个线程 | 2.493 |
| OpenBLAS, 8 个线程 | 2.993 |

这相当惊人！OpenBLAS不仅在此处是明显的冠军，而且它尤其超越了GPU。后者确实比原生R好得多，但远远达不到OpenBLAS所能提供的水平——即使只使用一个线程。GPU对于尴尬地并行问题非常宝贵，但在其他问题上获得显著收益却很难。

同样有趣的是线程数量方面的模式。超过四个线程后，性能下降。在未在此处显示的重复试验中证实了这一模式。这并不太令人惊讶，因为机器上只有四个实际核心，尽管每个核心都有一定有限的能力一次运行两个线程。为了探究这一想法，这些实验在16核机器上运行，同样具有2个超线程度。性能再次似乎在大约16个核心处饱和。

## 12.8 稀疏矩阵

如前所述，在许多线性代数的并行处理应用中，矩阵可以非常大，甚至拥有数百万行或列。然而，在许多此类情况下，矩阵的大部分由0组成。这在数据科学应用中非常常见。一个很好的例子是市场篮子数据。假设我们有n笔交易，在每笔交易中，消费者从供应商出售的s个商品中购买一个或多个商品。输入文件中的n条记录中的每一条都由购买的商品列表组成，每个商品由1到s范围内的ID编码。

对于各种统计/机器学习方法，我们可能希望将此数据转换为一个n x s矩阵，填充0和1。第i行第j列中的1将表示商品j是交易i中购买的商品之一。

如果每笔交易平均有v个商品，那么矩阵元素中v/s的比例将是1。这个数字通常很小，因此我们的矩阵确实是稀疏的。

为了节省内存，可以将稀疏矩阵以压缩形式存储，仅存储非零元素。稀疏矩阵大致分为两类。在第一类中，矩阵在相同的已知位置都有0。例如，在三对角矩阵中，唯一的非零元素要么在对角线上，要么在对角线正下方或正上方的次对角线上，所有其他元素都保证为0，例如

| 2 | 0 | 0 | 0 | 0 |
|---|---|---|---|---|
| 1 | 1 | 8 | 0 | 0 |
| 0 | 1 | 5 | 8 | 0 |
| 0 | 0 | 0 | 8 | 8 |
| 0 | 0 | 0 | 3 | 5 |

处理此类矩阵的代码可以基于此知识来访问非零元素。

在第二类中，我们的代码处理的每个矩阵通常会在不同的“随机”位置具有其非零条目，如市场篮子示例所示。已经开发出许多方法来存储无定形稀疏矩阵，例如压缩稀疏行格式，我们将在此C结构体中对其进行编码，以具体说明，表示一个m x n矩阵A，具有k个非零条目：

```
struct {
  int m,n; // numbers of rows and columns of A
  // the nonzero values of A, in row-major order
  float *vals;
  int *cols; // vals[i] is in column cols[i] in A; length k
  int *rowplaces; // rowplaces[i] is the index in vals for
  // the first nonzero element of row i in A
  // (but the last element is k)
}
```




由于我们使用 C 语言来表达，行和列索引将从 0 开始。

对于 (12.29) 中的矩阵（如果我们不利用其三对角特性，而只是将其视为无定形矩阵）：

- m,n: 5,5
- avals: 2,1,1,8,1,5,8,8,8,3,5
- cols: 0,0,1,2,1,2,3,3,4,3,4
- rowplaces: 0,1,4,7,9,11

例如，查看 rowplaces 中的 4。它位于该数组的位置 2，这意味着 avals 中的第 4 个元素——即第三个 1——是 A 矩阵第 2 行中的第一个非零元素。查看矩阵，你会发现这是正确的。

对稀疏矩阵 A 进行并行操作可以采用常规方式，例如将 A 的行分成若干块。不过，请注意，可能存在负载均衡问题，这可以用我们之前采用过的方法来解决。

请注意，大型稀疏矩阵可能根本不需要并行计算，因为计算时间取决于非零元素的数量，串行处理可能也能应付。另一方面，请记住，如果我们相乘稀疏矩阵，结果可能 不会 是稀疏的，尤其是在进行多次累积乘积（例如矩阵幂）之后。

一如既往，应首先寻找优秀的库。例如，有 PSBLAS，这是针对稀疏矩阵的 BLAS 版本，运行在 MPI 之上。对于 GPU，则有 CUSP 库。

# 第 13 章

# 固有统计方法：子集方法

本书反复强调的一个主题是，加速 embarrassingly parallel（EP）应用很容易，但其余应用可能颇具挑战。幸运的是，存在将许多非 EP 统计问题转换为等价或合理替代的 EP 问题的方法。

我称之为软件炼金术。本章将介绍此类方法，重点介绍一种特定方法：分块平均法（Chunk Averaging，CA）。还将简要概述另外两种方法。

让我们设定一些符号。掌握“典型矩形数据矩阵”的概念会很有帮助，即 n 行（也就是 n 个观测值）和 p 列（也就是 p 个变量）。另外，假设我们正在估计一个总体参数 $\theta$，可能是向量值的。我们对完整数据集的估计量记为 $\hat{\theta}$，我们通常将其称为“全估计量”。

## 13.1 分块平均法

自 1999 年以来，各位作者以专门形式探讨过 CA。此处介绍的一般形式改编自我自己的研究《软件炼金术：将复杂的统计计算转换为 embarrassingly parallel 的计算》，Norman Matloff，http://arxiv.org/abs/1409.5827

CA 非常简单：假设 \(\widehat{\theta}\) 是通过对我们的数据应用函数 g() 生成的。例如，g() 可以是 R 的 glm() 函数，用于计算逻辑回归中估计系数的向量。那么，CA 的步骤如下：

- (a) 将数据分成 r 个行块。前 \(k = n/r\) 个观测值构成第一个块，接下来的 \(k\) 个观测值构成第二个块，依此类推。
- (b) 对每个块应用 g()。
- (c) 对步骤 (b) 中得到的 \(r\) 个结果求平均，从而得到我们对 \(\theta\) 的 CA 估计量 \(\widetilde{\theta}\)。

请注意，g() 的结果通常是一个向量，因此我们在步骤 (c) 中对向量求平均。

如果 \(n\) 不能被 \(r\) 整除，我们可以采用加权平均，权重与块大小成正比。具体来说，设 \(n_i\) 表示块 \(i\) 的大小，\(\widehat{\theta}_i\) 为该块上对 \(\theta\) 的估计。那么 CA 估计量为

\(\widetilde{\theta} = \sum_{i=1}^r \frac{n_i}{n} \widehat{\theta}_i\) (13.1)

假设观测值是独立同分布（i.i.d.）的。那么各块也是 i.i.d. 的，因此还可以获得标准误，或者更一般地说，估计协方差矩阵。设 \(V_i\) 为块 \(i\) 的该矩阵（从 g() 的输出中获得）。那么 \(\widehat{\theta}\) 的估计协方差矩阵为

\(\sum_{i=1}^r (\frac{n_i}{n})^2 V_i\) (13.2)

像统计学中的许多程序一样，这个方法具有一个调参参数：\(r$，即组的数量。

### 13.1.1 渐近等价性

分块当然是一种历史悠久的并行化方法，如本书所述。但 CA 与众不同之处在于它本质上是统计方法，其有效性源于 CA 估计量 \(\tilde{\theta}\) 在统计上等价于全估计量 \(\hat{\theta}\)。

可以轻松证明，如果数据是 i.i.d. 且全估计量是渐近多元正态的，那么 CA 方法同样会产生一个渐近多元正态估计量。最重要的是，分块估计量与原始未分块估计量具有相同的渐近协方差矩阵。

这一最后结论，加上步骤 (b) 是一个 embarrassingly parallel 操作的事实，意味着 CA 确实执行了软件炼金术——它将一个非 EP 问题转换为统计上等价的 EP 问题。

### 13.1.2 O(·) 分析

假设计算 \(\tilde{\theta}\) 所需的工作量为 \(O(n^c)$，例如我们的相互外链示例（第 2.9 节）中的 \(O(n^2)$ 数值。如果 \(r$ 个块并行处理，CA 将一个 \(O(n^c)$ 问题的时间复杂度降低到大约 \(O(n^c/r)$，用于统计上等价的问题；而与 \(r$ 成线性的加速仅将时间降低到 \(O(n^c/r)$。

如果 \(c > 1$，那么 CA 获得的加速度大于 r 的线性，这被称为 *超线性*。这是通用并行处理领域的一个术语。当这种情况普遍发生时，效果的大小通常较小，归因于缓存效应之类的因素。但在我们的统计语境中，超线性将很常见，通常伴有非常大的加速效果。

顺便说一句，类似的分析表明，即使在串行情况下（块逐个处理），CA 也可以实现加速。此时的时间为 \(r O(\frac{n^c}{r}) = O(\frac{n^c}{r^{c-1}})$。因此，对于 \(c > 1$，CA 即使在单处理器环境下也可能比全估计量更快。

还要注意，即使在 EP 环境下，CA 也可能有所帮助。假设我们的函数 g() 是现有软件包的一部分。即使底层算法是 EP 的，为并行化而重新编码也可能是一项繁琐的工作。CA 然后为我们提供了一种快速、简单的方法来利用估计量的 EP 特性。这将在第 13.1.4.3 节中说明。

不过，对于某些应用，我们的加速可能更为有限。如第 3.4.1 节所讨论，线性（或非线性但仍为参数）回归模型会带来挑战。我们将在本节后面看到一个示例。

### 13.1.3 代码

对 CA 进行编码是对 (13.1) 和 (13.2) 的直接实现。它作为我 CRAN 包 **partools** 中的 ca() 函数提供。

### 13.1.4 计时实验

让我们看看几个示例中的加速情况。

#### 13.1.4.1 示例：分位数回归

在此，我使用了来自 CRAN 的 **quantreg** 包进行模拟实验。有 m 个预测变量，服从 i.i.d. U(0,1)，响应变量由以下公式生成

$Y = X_1 + ... + X_m + 0.2 U$

其中 U 同样服从 U(0,1) 分布。样本量 n 为 25000 和 50000，m = 75。在本书前言中描述的机器上，尝试了多达 32 个线程。

如图 13.1 所示，结果非常有启发性。获得了显著的加速，尤其是在 n = 50000 的情况下，收益呈超线性。一旦超过 16 个线程，似乎就没有性能提升，甚至可能出现一些下降。请记住，这台机器有 16 个核心，尽管超线程程度为 2，因此超过 16 个线程后仍有性能提升的潜力，但在此应用中未观察到这种情况。

#### 13.1.4.2 示例：逻辑模型

此处的数据集是加州大学欧文分校机器学习库中著名的森林地表覆盖数据。这里有七种不同的地表覆盖类型，协变量包括正午山坡遮荫等。目标是基于对协变量的遥感来预测地表覆盖类型。此处分析的数据子集中有 500000 个观测值。

计时实验涉及基于前 10 个协变量预测覆盖类型 1。以下是完整数据集的代码和计时结果：1




![](img/190ef0eade46da319b6cb80785075a77_303_0.png)

图 13.1: CA 性能，分位数回归

```r
> forest <- read.csv("covtype.data")
# dummy for Type 1
forest <- cbind(as.integer(forest[,55]==1),forest)
> forest <- as.matrix(forest)
> nrf <- nrow(forest)
> forest <- forest[sample(1:nrf,nrf,replace=F),]
> system.time(gl <- glm(forest[,1] ~ forest[,2:11],
+                       family=binomial()))
user  system elapsed
40.174  1.754  41.977
```

现在将这 41.977 秒的时间与前面提到的 16 核机器上运行 CA 所得时间进行比较，线程数分别为 2、4、8、12 和 16，

![](img/190ef0eade46da319b6cb80785075a77_304_0.png)

图 13.2: CA 性能，森林数据

如图 13.2 所示。加速比起初是线性的，然后变得不那么显著，但仍然相当不错，尤其是考虑到前面提到的因素。

但是准确性如何呢？理论告诉我们，CA 估计量在统计上与完全估计量等价，但这基于渐近理论。（不过应当指出，即使完全估计量也基于渐近理论，因为 glm() 本身也是如此）。让我们看看这里效果如何。表 13.1 显示了不同核心数下第一个预测变量的估计系数值（1 核再次表示完全估计量的情况）：

这种一致性非常出色，即使对于最小的分块大小也是如此。

| 核心数 | \(\hat{\beta}_1\) |
|---|---|
| 1 | 0.006424 |
| 2 | 0.006424 |
| 4 | 0.006424 |
| 8 | 0.006426 |
| 12 | 0.006427 |
| 16 | 0.006427 |

表 13.1: 系数估计

#### 13.1.4.3 示例：估计风险函数

对于具有密度 \(f\) 和累积分布函数 \(F\) 的连续分布，*风险函数*定义为

\(h(t) = \frac{f(t)}{1 - F(t)}\)

CRAN 上的 **muhaz** 包为审查数据或未审查数据提供 \(h\) 的非参数估计。提供了多种方法，此处使用的方法采用基于核的密度估计，并进行局部带宽确定。细节远超本书范围，但可以将其视为直方图，其 bin 宽度各不相同，任何特定 bin 的宽度由该区域密度函数的估计特征确定。撇开技术细节不谈，关键点在于 (a) 需要进行大量计算，以及 (b) 计算是 embarrassingly parallel 的（在此处的未审查情况下）。

乍一看，人们可能会猜测，由于此过程是 embarrassingly parallel 的，我们不需要 CA。毕竟，后一种方法旨在将非 EP 问题转换为 EP 问题——那么为什么要在已经是 EP 的问题上使用它呢？答案是便利性。重写 **muhaz** 包以进行并行计算可能非常不方便。相比之下，如果我们将 CA 应用于 **muhaz**，我们可以在无需任何重新编码的情况下获得 EP 速度。

那么，让我们看看它效果如何。使用的数据集是另一个著名的数据集，航班延误数据，位于 http://stat-computing.org/dataexpo/2009/the-data.html。风险函数是在变量 DepDelay（出发延误）上估计的。首先从数据中删除了 NA 值。以下是完全估计器的结果：

```
> x <- read.csv("2008.500k.csv", header=T)
> depdelay <- x$DepDelay
> depdelay <- depdelay[!is.na(depdelay)]
> library(muhaz)
> system.time(mhout <- muhaz(depdelay))
user system elapsed
95.365 0.220 95.612
```

然后尝试了 CA，使用 8 个节点：

```
> library(parallel)
> cls <- makeCluster(8)
> clusterCall(cls, function() library(muhaz))
...
> source("~/ChunkAveraging.R")
> system.time(
+ mhoutca <- ca(cls, depdelay ,
+ ovf=function(zchunk, muhaz(zchunk)$haz, est[20] ,
+ estf=function(estoutchunk) estoutchunk)
+ )
user system elapsed
0.244 0.020 14.418
```

结果不错，几乎提升了七倍速度。

### 13.1.5 非 i.i.d. 设置

如前所述，CA 的有用性源于 \(\tilde{\theta}\) 和 \(\hat{\theta}\) 的统计等价性。而这又源于我们数据的 i.i.d. 性质。其他设置呢？

i.i.d. 假设是大多数统计学的核心。人们很少看到关于该假设对日常数据分析影响的讨论，但对于 CA 来说，提出这一点有一个重要原因。对于许多数据集，物理存储以某种方式进行了排序。

例如，假设在某个数据集中，有一个变量是性别，包含 5000 名男性和 5000 名女性。数据文件可能被安排为前 5000 条记录是男性，后 5000 条记录是女性的数据。假设 \( r = 2 \)。那么第一个分块的分布与第二个不同，即分块不是同分布的，CA 理论不成立。

因此，如果分析人员知道或怀疑数据的排列以某种方式有序，他/她应该首先对 \( n \) 条记录应用随机置换。如果矩阵 \(\mathbf{x}\) 包含原始数据，则可以运行，例如

```
x <- x[sample(1:n, n, replace=FALSE), ]
```

## 13.2 小袋自助法

这个引人入胜的方法，即 _小袋自助法_（BLB），在《面向海量数据的可扩展自助法》（A Scalable Bootstrap for Massive Data，A. Kleiner, A. Talwalkar, P. Sarkar, M.I. Jordan, Journal of the Royal Statistical Society, Series B, 2013）中有所描述。据我所知，没有公开可用的代码实现 BLB，这里只将介绍该过程的概述。（假设读者对 _自助_ 方法有一定了解。）

在 BLB 中，人们也像 CA 方法一样查看数据的分块，但分块是随机选择的。我们选择 \( s \) 个大小为 \( b \) 的分块。对于每个分块，我们应用标准自助法，抽取 \( r \) 个（有放回）大小为 \( b \) 的样本。然后对所有分块求平均。与 CA 一样，作者证明，对于 i.i.d. 数据，BLB 产生一个与 \(\hat{\theta}\) 渐近等价的估计量。

BLB 有三个调参数：\( b \)、\( s \) 和 \( r \)。上述论文包含了如何选择这些参数值的建议。

## 13.3 变量子集

考虑回归或分类设置。我们不再子集化 _观测值_，即数据矩阵的行，而是可以考虑子集化 _预测变量_，即矩阵的列。这被称为 _提升_ 的一种形式。

比如说，我们有 50 个预测变量，希望使用逻辑回归模型通过 R 的 `glm()` 函数对二元结果 \( Y \) 进行预测。我们不再对所有 50 个预测变量进行一次 `glm()` 调用，然后将结果应用于未来遇到的任何新数据来预测 \( Y\) 值，而是可以随机选择 \( k \) 对预测变量，并对每对预测变量应用 glm()。然后对于每个未来数据点，我们将为该点生成 k 个预测，并简单地使用多数规则来预测新的 Y 值。例如，如果我们的 k 个预测中大多数猜测新的 Y 为 1，那么这就是我们的总体猜测。我们不再只使用预测变量对，还可以使用三元组，或者一般来说，为每个小模型使用 m 个预测变量。

通常提出这种方法的动机是 Richard Bellman 的维度灾难概念，它断言在非常高维（即具有非常大数量的预测变量）时，预测变得异常困难。我们试图通过结合许多预测来规避这一问题，每个预测都在低维空间中。

然而，在我们这里的上下文中，可以将上述提升方法视为并行化操作的一种方式。以线性回归分析为例，有 p 个预测变量。如第 3.4.1 节所讨论，对于固定样本量，所需工作量为 O(p^2) 或 O(p^3)，具体取决于所使用的数值方法。这种时间复杂度随 p 增长超过线性，因此提升可能节省计算时间。这一点尤其正确，因为我们并行拟合 k 个模型，这是一个 embarrassingly parallel 的设置。

请注意，与 CA 和 BLB 方法不同，提升不会产生统计等价的估计量。但它确实为我们节省了时间（并且根据倾向性，可能减少过拟合的机会）。

此方法有两个调参数：k 和 m。





# 附录 A
# 矩阵代数复习

本书假设读者已经修过线性代数课程（或自学过，这始终是更好的方法）。本附录旨在复习基本的矩阵代数，或为缺乏此背景的读者提供快速介绍。

## A.1 术语和符号

一个 **矩阵** 是数字的矩形数组。一个 **向量** 是只有一行（一个 **行向量**）或只有一列（一个 **列向量**）的矩阵。

表达式 "矩阵的 (i,j) 元素" 将指其在第 i 行第 j 列的元素。

请注意以下约定：

- 大写字母，例如 A 和 X，将用于表示矩阵和向量。
- 带下标的小写字母，例如 $a_{2,15}$ 和 $x_8$，将用于表示它们的元素。
- 带下标的大写字母，例如 $A_{13}$，将用于表示子矩阵和子向量。

如果 A 是 **方阵**，即行数和列数相等的矩阵（均为 n），则其 **对角元** 为 $a_{ii}$，i = 1,...,n。

### A.1.1 矩阵加法和乘法

- 对于两个具有相同行数和相同列数的矩阵，加法按元素定义，例如：

```
\begin{pmatrix} 1 & 5 \\ 0 & 3 \\ 4 & 8 \end{pmatrix} + \begin{pmatrix} 6 & 2 \\ 0 & 1 \\ 4 & 0 \end{pmatrix} = \begin{pmatrix} 7 & 7 \\ 0 & 4 \\ 8 & 8 \end{pmatrix}
```

- 矩阵与 **标量**（即一个数）的乘法也按元素定义，例如：

```
0.4 \begin{pmatrix} 7 & 7 \\ 0 & 4 \\ 8 & 8 \end{pmatrix} = \begin{pmatrix} 2.8 & 2.8 \\ 0 & 1.6 \\ 3.2 & 3.2 \end{pmatrix}
```

- 等长向量 X 和 Y 的 **内积** 或 **点积** 定义为

```
\sum_{k=1}^n x_k y_k
```

- 矩阵 A 和 B 的乘积在 B 的行数等于 A 的列数时定义（此时 A 和 B 被称为 **可乘**）。在这种情况下，乘积 C 的 (i,j) 元素定义为

```
c_{ij} = \sum_{k=1}^n a_{ik} b_{kj}
```

例如，

![](img/190ef0eade46da319b6cb80785075a77_311_0.png)

将 \(c_{ij}\) 可视化为 A 的第 i 行与 B 的第 j 列的内积是有帮助的，例如如下所示（以粗体表示）：

![](img/190ef0eade46da319b6cb80785075a77_311_1.png)

- 矩阵乘法满足结合律和分配律，但一般来说不满足交换律：

```
A(BC) = (AB)C
```

```
A(B + C) = AB + AC
```

```
AB \neq BA
```

## A.2 矩阵转置

- 矩阵 A 的转置，记作 A' 或 A^T，是通过交换 A 的行和列得到的，例如：

![](img/190ef0eade46da319b6cb80785075a77_311_2.png)

- 如果 A + B 有定义，则

```
(A + B)' = A' + B'
```

- 如果 A 和 B 可乘，则

```
(AB)' = B'A'
```

## A.3 线性无关

等长向量 $X_1,...,X_k$ 被称为 **线性无关**，如果不可能有
$$a_1 X_1 + ... + a_k X_k = 0$$ (A.14)
除非所有的 $a_i$ 都是 0。

## A.4 行列式

设 $A$ 为一个 $n \times n$ 矩阵。$A$ 的行列式 det(A) 的定义涉及一个包含排列的抽象公式。此处将省略该公式，转而采用以下计算方法。

设 $A_{-(i,j)}$ 表示通过删除 $A$ 的第 $i$ 行和第 $j$ 列得到的子矩阵。那么行列式可以沿 $A$ 的第 $k$ 行递归计算为

$$det(A) = \sum_{m=1}^n (-1)^{k+m} det(A_{-(k,m)})$$ (A.15)

其中

$$det \begin{pmatrix} s & t \\ u & v \end{pmatrix} = sv - tu$$ (A.16)

一般来说，行列式主要具有理论意义，但它们常常可以澄清对概念的理解。

## A.5 矩阵逆

- 大小为 $n$ 的 **单位矩阵** $I$ 在所有对角元上为 1，在所有非对角元上为 0。它具有这样的性质：只要这些乘积有定义，就有 $AI = A$ 和 $IA = A$。
- 如果 $A$ 是方阵且 $AB = I$，则 $B$ 被称为 $A$ 的 **逆矩阵**，记作 $A^{-1}$。此时 $BA = I$ 也成立。
- \( A^{-1} \) 存在当且仅当其行（或列）线性无关。
- \( A^{-1} \) 存在当且仅当 \( det(A) \neq 0 \)。
- 如果 \( A \) 和 \( B \) 是方阵、可乘且可逆，则 \( AB \) 也可逆，并且

```
\( (AB)^{-1} = B^{-1}A^{-1} \) (A.17)
```

如果矩阵 \( U \) 的每一行都有范数 1 且两两正交，即它们的内积为 0，则称 \( U \) 为 **正交矩阵**。因此 \( U \) 具有 \( UU^T = I \) 的性质，即 \( U^{-1} = U \)。

三角矩阵的逆可以通过一种称为 **回代** 的方法轻松得到。

通常不直接计算矩阵逆。一种常见的替代方法是 **QR 分解**：对于矩阵 \( A \)，计算矩阵 Q 和 R 使得 \( A = QR \)，其中 \( Q \) 是正交矩阵，\( R \) 是上三角矩阵。

如果 \( A \) 是方阵且可逆，则 \( A^{-1} \) 容易求得：

```
\( A^{-1} = (QR)^{-1} = R^{-1}Q' \) (A.18)
```

不过，在某些情况下，\( A \) 是更复杂系统的一部分，且不会显式计算逆矩阵。

## A.6 特征值和特征向量

设 \( A \) 为方阵。\(^1\)

- 标量 \( \lambda \) 和非零向量 \( X \) 若满足

```
\( AX = \lambda X \) (A.19)
```

分别称为 \( A \) 的 **特征值** 和 **特征向量**。

- 如果 A 是对称实矩阵，则它可对角化，即存在正交矩阵 U 使得

$$U'AU = D$$ (A.20)

对于一个对角矩阵 D。D 的元素是 A 的特征值，U 的列是 A 的特征向量。

A.20 的另一个充分条件是 A 的特征值互不相同。在这种情况下，U 不一定是正交矩阵。

顺便说一句，后一个充分条件表明，“大多数”方阵都是可对角化的，如果我们将其元素视为连续随机变量。在这种情况下，出现重复特征值的概率为 0。

## A.7 R 中的矩阵代数

R 编程语言具有广泛的矩阵代数功能，将在此介绍。顺便说一句，R 使用列优先顺序。

线性代数向量可以作为 R 向量，或作为一行或一列的矩阵形成。

```
> # constructing matrices
> a <- rbind (1:3 ,10:12)
> a
     [,1] [,2] [,3]
[1,]    1    2    3
[2,]   10   11   12
> b <- matrix (1:9 ,ncol=3)
> b
     [,1] [,2] [,3]
[1,]    1    4    7
[2,]    2    5    8
[3,]    3    6    9
# multiplication , etc.
> c <- a %*% b; c + matrix(c(1,-1,0,0,3,8),nrow=2)
     [,1] [,2] [,3]
[1,]   15   32   53
[2,]   67  167  274
> c %%c(1,5,6) # note 2 different c's
[,1]
[1,] 474
> # transpose , inverse
> t(a) # transpose
[,1] [,2]
[1,] 1 10
[2,] 2 11
[3,] 3 12
```

```
> u <- matrix(runif(9), nrow=3)
> u
[,1] [,2] [,3]
[1,] 0.08446154 0.86335270 0.6962092
[2,] 0.31174324 0.35352138 0.7310355
[3,] 0.56182226 0.02375487 0.2950227
```

```
> uinv
[,1] [,2] [,3]
[1,] 0.5818482 -1.594123 2.576995
[2,] 2.1333965 -2.451237 1.039415
[3,] -1.2798127 3.233115 -1.601586
```

```
> u %*% uinv # note roundoff error
[,1] [,2] [,3]
[1,] 1.000000e+00 -1.680513e-16 -2.283330e-16
[2,] 6.651580e-17 1.000000e+00 4.412703e-17
[3,] 2.287667e-17 -3.539920e-17 1.000000e+00
```

```
> # eigenvalues and eigenvectors
> eigen(u)
$values
[1] 1.2456220+0.0000000i -0.2563082+0.2329172i
-0.2563082-0.2329172i
```

```
$vectors
[,1] [,2]
[1,] -0.6901599+0i -0.6537478+0.0000000i
-0.6537478+0.0000000i
[2,] -0.5874584+0i -0.1989163-0.3827132i
-0.1989163+0.3827132i
[3,] -0.4225778+0i 0.5666579+0.2558820i
0.5666579-0.2558820i
```

```
> # diagonal matrices (off-diagonals 0)
> diag(3)
[,1] [,2] [,3]
[1,] 1 0 0
[2,] 0 1 0
```





[3, ] 0 0 1
> diag((c(5, 12, 13)))
[,1] [,2] [,3]
[1,] 5 0 0
[2,] 0 12 0
[3,] 0 0 13

# 附录 B

# R 快速入门

这里介绍了 R 数据/统计编程语言的快速入门。更多学习资源列于 http://heather.cs.ucdavis.edu/~matloff/r.html。

R 语法与 C 相似。它是面向对象的（在封装、多态以及万物皆对象的意义上），也是一种函数式语言（即，几乎没有副作用，每个操作都是函数调用，等等）。

## B.1 对应关系

| 特性 | C/C++ | R |
|---|---|---|
| 赋值 | = | <- (或 =) |
| 数组术语 | array | vector, matrix, array |
| 下标 | 从 0 开始 | 从 1 开始 |
| 数组表示法 | m[2][3] | m[2,3] |
| 二维数组存储 | 行优先顺序 | 列优先顺序 |
| 混合容器 | struct | list |
| 返回机制 | return | return() 或最后一个值 |
| 逻辑值 | true, false | TRUE, FALSE |
| 模块组合 | include, link | library() |
| 运行方式 | 批处理 | 交互式, 批处理 |

## B.2 启动 R

要启动 R，只需在终端窗口中输入 "R"。在 Windows 机器上，你可能有一个可以点击的 R 图标。

如果你更喜欢从 IDE 运行，可以考虑用于 Emacs 的 ESS、用于 Eclipse 的 StatET 或 RStudio，它们都是开源的。ESS 是“硬核程序员”类型的最爱，而色彩丰富、易于使用的 RStudio 则深受大众欢迎。如果你已经是 Eclipse 用户，StatET 将正是你所需要的。

R 通常以交互模式运行，以 > 作为提示符。除此之外，这使得尝试小实验来学习变得容易；记住我的口号：“有疑问，就试试看！”

## B.3 第一个示例编程会话

下面是一个带注释的 R 会话，用于介绍概念。我在另一个窗口中打开了一个文本编辑器，不断修改代码，然后通过 R 的 `source()` 命令加载它。文件 **odd.R** 的原始内容如下：

```
oddcount <- function(x) {
  k <- 0 # assign 0 to k
  for (n in x) {
    if (n %% 2 == 1) k <- k+1 # %% is mod operator
  }
  return(k)
}
```

顺便说一句，我们也可以将最后一条语句简单地写为

k

因为 R 函数中最后计算的值会自动返回。

下面显示了 R 会话。你可以在跟进时亲自输入，一路上尝试自己的小实验。¹

```
> source("odd.R") # load code from the given file
```

¹此文件的源代码位于 http://heather.cs.ucdavis.edu/~matloff/MiscPL/R/MiscIntro.tex。你可以下载该文件，并从中复制/粘贴文本。

```
> ls() # what objects do we have?
[1] "oddcount"
# what kind of object is oddcount?
> class(oddcount)
[1] "function"
# while in interactive mode, not inside a function,
# can print any object by typing its name; otherwise
# use print(), e.g. print(x+y)
> oddcount # a function is an object, so can print
function(x) {
k <- 0 # assign 0 to k
for (n in x) {
if (n %% 2 == 1) k <- k+1 # %% is mod operator
}
return(k)
}
```

```
# test oddcount(), but some traits of vectors first
> y <- c(5,12,13,8,88) # c() is concatenate
> y
[1] 5 12 13 8 88
> y[2] # R subscripts begin at 1, not 0
[1] 12
> y[2:4] # extract elements 2, 3 and 4 of y
[1] 12 13 8
> y[c(1,3:5)] # elements 1, 3, 4 and 5
[1] 5 13 8 88
> oddcount(y) # should report 2 odd numbers
[1] 2
```

```
# change code (in the other window) to vectorize
# the count operation for much faster execution
> source("odd.R")
> oddcount
function(x) {
x1 <- (x %% 2 == 1)
# x1 a vector of TRUEs and FALSEs
x2 <- x[x1]
# x2 has elements of x that were TRUE in x1
return(length(x2))
}
```

```
# try it on subset of y, elements 2 through 3
> oddcount(y[2:3])
[1] 1
> # try it on subset of y, elements 2, 4 and 5
> oddcount(y[c(2,4,5)])
[1] 0
```

```
# further compactify the code
> source("odd.R")
> oddcount
function(x) {
length(x[x %% 2 == 1])
} # last value computed is auto returned
> oddcount(y) # test it
[1] 2
```

```
# and even more compactification, making use of the
# fact that TRUE and FALSE are treated as 1 and 0
> oddcount <- function(x) sum(x %% 2 == 1)
# make sure you understand the steps that that
# involves: x is a vector, and thus x %% 2 is a
# new vector, the result of applying the mod 2
# operation to every element of x; then
# x %% 2 == 1 applies the == 1 operation to each
# element of that result, yielding a new vector
# of TRUE and FALSE values; sum() then adds them
# (as 1s and 0s)
```

```
# we can also determine which elements are odd
> which(y %% 2 == 1)
[1] 1 3
```

```
# now have ftn return odd count AND the odd
# numbers themselves, using the R list type
> source("odd.R")
> oddcount
function(x) {
x1 <- x[x %% 2 == 1]
return(list(odds=x1, numodds=length(x1)))
}
# R's list type can contain any type; components
# delineated by $
> oddcount(y)
$odds
[1] 5 13

$numodds
[1] 2
```

```
# save the output in ocy, which will be a list
> ocy <- oddcount(y)
$odds
[1] 5 13

$numodds
[1] 2
```

```
> ocy$odds
[1] 5 13
```

```
> ocy[[1]]
[1] 5 13
```

```
# can get list elements using [[]] instead of $
> ocy[[2]]
[1] 2
```

注意 R 函数 function() 的作用是生成函数！因此使用了赋值。例如，上面会话结束时 odd.R 的样子如下：

```
oddcount <- function(x) {
    x1 <- x[x %% 2 == 1]
    return(list (odds=x1, numodds=length (x1)))
}
```

我们创建了一些代码，然后使用 function() 创建了一个函数对象，并将其赋值给 oddcount。

注意我们最终将函数 oddcount() 向量化了。这意味着利用 R 基于向量、函数式语言的特性，使用 R 的内置函数而不是循环。这将场景从解释型 R 切换到 C 级别，速度可能会大幅提升。

例如：

```
# 100000 random numbers from the interval (0,1)
> x <- runif(1000000)
> system.time(sum(x))
user  system elapsed
0.008   0.000   0.006
> system.time({s <- 0;
for (i in 1:1000000) s <- s + x[i]})
user  system elapsed
2.776   0.004   2.859
```

## B.4 第二个示例编程会话

矩阵是向量的一种特殊情况，带有附加类属性，即行数和列数。

```
# rowbind() function combines rows of matrices;
# there's a cbind() for columns too
> ml <- rbind(1:2,c(5,8))
> ml
   [,1] [,2]
[1,]    1    2
[2,]    5    8
> rbind(ml,c(6,-1))
   [,1] [,2]
[1,]    1    2
[2,]    5    8
[3,]    6   -1
# form matrix from 1,2,3,4,5,6, in 2 rows;
# R uses column-major storage
> m2 <- matrix(1:6,nrow=2)
> m2
   [,1] [,2] [,3]
[1,]    1    3    5
[2,]    2    4    6
> ncol(m2)
[1] 3
> nrow(m2)
[1] 2
> m2[2,3] # extract element in row 2, col 3
[1] 6
# get submatrix of m2, cols 2 and 3, any row
> m3 <- m2[,2:3]
> m3
   [,1] [,2]
[1,] 3 5
[2,] 4 6
> ml * m3 # elementwise multiplication
   [,1] [,2]
[1,] 3 10
[2,] 20 48
> 2.5 * m3 # scalar multiplication (but see below)
   [,1] [,2]
[1,] 7.5 12.5
[2,] 10.0 15.0
> ml %*% m3 # linear algebra matrix multiplication
   [,1] [,2]
[1,] 11 17
[2,] 47 73
```

```
# matrices are special cases of vectors ,
# so can treat them as vectors
> sum(ml)
[1] 16
> ifelse(m2 %% 3 == 1,0,m2) # (see below)
   [,1] [,2] [,3]
[1,] 0 3 5
[2,] 2 0 6
```

上面的“标量乘法”可能并不完全是你所想的，即使结果看起来是这样。理由如下：

在 R 中，标量并不真正存在；它们只是单元素向量。然而，R 通常使用回收（即复制）来使向量大小匹配。在上面计算表达式 2.5 * m3 的示例中，数字 2.5 被回收到矩阵

![](img/190ef0eade46da319b6cb80785075a77_323_0.png)

中，以便与 m3 进行（逐元素）乘法。

ifelse() 函数是向量化的另一个示例。其调用形式为

```
ifelse(boolean expression1, expression2, expression3)
```



所有三个向量表达式必须长度相同，尽管R会通过回收机制使某些向量变长。该操作将返回一个相同长度的向量（如果涉及矩阵，则结果也具有相同的形状）。结果的每个元素将被设置为vectorexpression2或vectorexpression3中的对应元素，具体取决于vectorexpression1中对应元素是TRUE还是FALSE。

在上面的示例中，

```
> ifelse (m2 %%3 == 1 ,0,m2) # (see below)
```

表达式 m2 %%3 == 1 的求值结果为布尔矩阵

| T | F | F |
|---|---|---|
| F | T | F |

（TRUE和FALSE可以缩写为T和F。）

0被回收到矩阵

| 0 | 0 | 0 |
|---|---|---|
| 0 | 0 | 0 |

而vectorexpression3（即m2）求值结果为其自身。

## B.5 第三个示例编程会话

这次，我们关注向量和矩阵。

```
> m <- rbind (1:3 , c (5,12,13))
> m
   [,1] [,2] [,3]
[1,]    1    2    3
[2,]    5   12   13
> t(m) # transpose
   [,1] [,2]
[1,]    1    5
[2,]    2   12
[3,]    3   13
> ma <- m[,1:2]
> ma
   [,1] [,2]
[1,] 1 2
[2,] 5 12
> rep(1,2) # "repeat," make multiple copies
[1] 1 1
> ma %*% rep(1,2) # matrix multiply
[,1]
[1,] 3
[2,] 17
> solve(ma,c(3,17)) # solve linear system
[1] 1 1
> solve(ma) # matrix inverse
[,1] [,2]
[1,] 6.0 -1.0
[2,] -2.5 0.5
```

## B.6 R列表类型

在向量之后，R列表类型是最重要的R结构。列表类似于向量，但其组件通常为混合类型。

### B.6.1 基础

以下是示例用法：

```
> g <- list( x = 4:6, s = "abc")
> g
$x
[1] 4 5 6
$s
[1] "abc"
> g$x # can reference by component name
[1] 4 5 6
> g$s
[1] "abc"
# can reference by index, but note double brackets
> g[[1]]
[1] 4 5 6
> g[[2]]
[1] "abc"
> for (i in 1:length(g)) print(g[[i]])
[1] 4 5 6
[1] "abc"
```

### B.6.2 Reduce()函数

人们常需要以某种方式组合列表中的元素。一种方法是使用Reduce()：

```
> x <- list(4:6,c(1,6,8))
> x
[[1]]
[1] 4 5 6
[[2]]
[1] 1 6 8
> sum(x)
Error in sum(x) : invalid 'type' (list) of argument
> Reduce(sum,x)
[1] 30
```

这里Reduce()累积地将R的sum()应用于x。当然，你也可以将其与自己编写的函数一起使用。

继续上面的示例：

```
> Reduce(c,x)
[1] 4 5 6 1 6 8
```

### B.6.3 S3类

R是一种面向对象（以及函数式）语言。它具有两种类型的类，S3和S4。这里我将介绍S3。

S3对象只是一个列表，附加了一个作为属性的类名：

```
> j <- list(name="Joe", salary=55000, union=T)
> class(j) <- "employee"
> m <- list(name="Joe", salary=55000, union=F)
> class(m) <- "employee"
```

现在我们有两个名为"employee"的类的对象。请注意引号。

我们可以编写类泛型函数：

```
> print.employee <- function(wrk) {
+     cat(wrk$name, "\n")
+     cat("salary ",wrk$salary ,"\n")
+     cat("union member",wrk$union ,"\n")
+ }
> print(j)
Joe
salary 55000
union member TRUE
> j
Joe
salary 55000
union member TRUE
```

刚才发生了什么？嗯，R中的print()是一个泛型函数，意味着它只是针对特定类的函数的占位符。当我们上面打印j时，R解释器搜索了print.employee()函数，我们确实创建了它，因此执行了它。如果没有这个，R将使用之前用于R列表的print函数：

```
# remove the function, to see what happens with print
> rm(print.employee)
> j
$name
[1] "Joe"

$salary
[1] 55000

$union
[1] TRUE

attr(,"class")
[1] "employee"
```

### B.6.4 实用工具

他人编写的R函数（例如在base R或CRAN用户贡献代码仓库中）通常返回类对象。例如，列表中嵌套列表很常见。在许多情况下，这些对象非常复杂，且文档不够详尽。为了探索对象的内容——即使是你自己编写的对象——以下是一些实用工具：

- names(): 返回列表的名称。
- str(): 显示每个组件的前几个元素。
- summary(): 通用函数。类x的作者可以编写特定于x的版本，即summary(x)，以打印重要部分；否则默认将打印一些基本信息。

例如：

```
> z <- list( a = runif(50),
b = list( u=sample(1:100,25) , v="blue sky" ))
> z
$a
[1] 0.301676229 0.679918518 0.208713522 0.510032893
0.405027042 0.412388038
[7] 0.900498602 0.119936222 0.154996457 0.251126218
0.928304164 0.979945937
[13] 0.902377363 0.94183898 0.027964137 0.992137908
0.207571134 0.049504986
[19] 0.02011899 0.564024424 0.247162004 0.730086786
0.530251779 0.562163986
[25] 0.360718988 0.392522242 0.830468427 0.883086752
0.009853107 0.148819125
[31] 0.381143870 0.027740959 0.173798926 0.338813042
0.371025885 0.417984331
[37] 0.777219084 0.588650413 0.916212011 0.181104510
0.377617399 0.856198893
[43] 0.629269146 0.921698394 0.878412398 0.771662408
0.595483477 0.940457376
[49] 0.228829858 0.700500359
$b
$b$u
[1] 33 67 32 76 29  3 42 54 97 41 57 87 36 92 81
31 78 12 85 73 26 44
86 40 43
$b$v
[1] "blue sky"
> names(z)
[1] "a" "b"
> str(z)
List of 2
 $ a: num [1:50] 0.302 0.68 0.209 0.51 0.405 ...
 $ b: List of 2
  ..$ u: int [1:25] 33 67 32 76 29 3 42 54 97 41 ...
  ..$ v: chr "blue sky"
> names(z$b)
[1] "u" "v"
> summary(z)
```

| | 长度 | 类 | 模式 |
|---|---|---|---|
| a | 50 | -none- | numeric |
| b | 2 | -none- | list |

## B.7 在R中调试

R内置的调试工具debug()可用但相当原始。以下是一些替代方案：

- RStudio IDE内置了调试工具。
- 对于Emacs用户，有ess-tracebug。
- Eclipse上的StatET IDE for R有一个不错的调试工具。它适用于所有主要平台，但安装可能比较棘手。
- 我自己的调试工具debugR功能全面且易于安装，但目前仅限于Linux、Mac和其他Unix系列系统。参见 http://heather.cs.ucdavis.edu/debugR.html。

# 附录C

# 面向R程序员的C语言入门

C语言相当复杂，C++则更加复杂。本附录的目的是让熟悉R的人初步具备阅读C语言的能力。

## C.0.1 示例程序

```c
// Learn.c
// inputs 5 numbers from the keyboard,
// squares and prints them
// include definitions needed for standard I/O
#include <stdio.h>
// function to square the elements of an array x,
// of length n, in-place; both arguments are of
// integer
int sqr(int *x, int n) {
    // allocate space for an integer i
    int i;
    // for loop, i=0,1,2,...,n-1
    for (i = 0; i < n; i++)
        x[i] = x[i] * x[i];
}
```

```c
int main() {
// allocate space for an array y of 10
// integers, and a single integer i
int y[10], i;
for (i = 0; i < 5; i++)
// input y[i]
scanf("%d",&y[i]);
sqrt(y,10); // call the function
for (i = 0; i < 5; i++)
printf("%d\n",y[i]);
}
```

以下是使用gcc编译器的编译和示例运行：

```
$ gcc -g Learn.c
$ ./a.out
5 12 13 8 88
25
144
169
64
7744
```

## C.0.2 分析

注释解释了大部分要点，但有几点需要详细阐述。首先，考虑第20行。每个C程序（或其他可执行二进制程序）都必须有一个main()函数，执行将从这里开始。

如在第23行和其他地方所见，每个变量都需要声明，这意味着我们必须请求编译器为其分配空间。由于C语言中数组索引从0开始，这意味着我们需要设置y[0]到y[9]。编译器还需要知道变量的类型，在这里是整数。

scanf()函数有两个参数，这里的第一个是字符串"%d"，它定义了格式。这里我们指定读取一个整数（'d'指"十进制数"）。

在第二个参数中，事情变得更微妙，我们看到了C和R之间一个主要的哲学差异。R以（通常）不允许副作用为傲，这意味着在R中无法更改



一个参数。例如，R 调用 sort(x) 并不会改变 x。那 C 呢？

从技术上讲，C 也不允许直接修改参数。但关键在于，C 允许——并且大量使用——指针变量。例如，请看下面的代码：

```
int u;
int *v = &u;
*v = 8;
```

&u 中的与号表示该表达式求得的是 u 的内存地址。v 中的星号告诉编译器，我们打算让 v 存放一个内存地址。最后，这一行

```
*v = 8;
```

表示，“将 8 放入 v 所指向的任意内存位置。”这意味着 u 现在将包含 8！

现在我们可以看到那个 scanf() 调用中发生了什么。让我们这样重写它：

```
int *z = &y[i];
scanf("%d", z);
```

我们正在告诉编译器生成机器代码，将从键盘读取的值放置到 z 所指向的内存位置——即，将值放入 y[i]。虽然绕了一圈，但事情就是这样运作的。在第 29 行不需要这样做，因为我们并没有修改 y[i]。

同样的原理在第 12 行和第 17 行中也在起作用。在前者中，我们声明 x 是一个指针变量。但这与第 27 行如何协调？为什么后者不写类似 &y 的东西？原因是数组变量被视为指针。简单的表达式 y（没有下标）实际上意味着 &y[0]。

如果你对此感到困难，可以这样安慰自己：指针是迷惑初学者 C 程序员（尤其是计算机科学专业的学生！）的最难概念之一。坚持下去——你很快就会习惯的。

## C.1 C++

当面向对象编程浪潮兴起时，C 世界中的许多人希望 C 也能支持面向对象编程。因此，出现了 C++（最初称为“带类的 C”）。

读者可参考网络和书籍中关于 C++ 的任何优秀教程。但这里提供一个非常简要的概述，只是让读者对其中涉及的内容有个大致了解。

C++ 类结构在很大程度上类似于 R 的 S4。我们使用关键字 new 创建新的类实例，这很像我们在 R 中调用 new() 来创建 S4 类对象的方式。

与 S4 类似，C++ 类通常包含方法，即特定于该类定义的函数。例如，在本书的 Rcpp 代码中，我们有时会看到表达式 Rcpp::wrap，意思是 Rcpp 类中的 wrap() 函数。

C++ 延续了 C 对指针的强调。例如，一个重要的关键字是 this。当从类实例的某个方法中调用时，它是指向该实例的指针。

## Statistics

> ……一本详尽且易读的并行计算指南——适用于各个学科的研究人员和学生。……一本“必备”参考书……
>
> ——David E. Giles，维多利亚大学

> 这是一本我会使用的书，既作为参考，也用于教学。例子很有说服力，表述方式直接将读者从概念带到可运行的代码。
>
> ——Michael Kane，耶鲁大学

《面向数据科学的并行计算：R、C++ 和 CUDA 示例》是最早专注于数据科学中并行数据结构、算法、软件工具和应用的并行计算图书之一。它不仅包含经典的“n 个观测值，p 个变量”矩阵格式的示例，还包含时间序列、网络图模型以及数据科学中常见的众多其他结构的示例。本书还讨论了跨越多种硬件类型且可从多种编程语言使用的软件包。

## Features

- 侧重于数据科学领域的应用，包括统计学、数据挖掘和机器学习
- 讨论数据科学中常见的结构，例如网络数据模型
- 贯穿始终强调一般原则，例如避免降低并行程序速度的因素
- 涵盖主要的计算平台类型：多核、集群和图形处理单元（GPU）
- 解释 Thrust 包如何简化多核机器和 GPU 的编程，并使相同代码可在任一平台上使用
- 在作者的网页上提供示例代码

Norman Matloff 博士是加州大学戴维斯分校的计算机科学教授，也是统计学系的创始成员之一。他是一名统计顾问，曾是数据库软件开发人员。他获得了加州大学洛杉矶分校的纯数学博士学位。

