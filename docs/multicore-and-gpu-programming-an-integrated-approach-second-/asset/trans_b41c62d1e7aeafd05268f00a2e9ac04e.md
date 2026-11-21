

- [54] S. Suresh, Cui Run, Hyoung Joong Kim, Thomas G. Robertazzi, Young-II Kim, 主从范式中的二阶计算负载调度, IEEE Transactions on Aerospace and Electronic Systems 48 (1) (2012年1月) 780–793.
- [55] Herb Sutter, 消除伪共享, https://www.drdobbs.com/parallel/eliminate-false-sharing/217502006, 2009年5月. (2020年9月访问).
- [56] Bharadwaj Veeravalli, Gerasimos Barlas, 大规模网络系统的分布式多元检索策略, Springer, ISBN 0-387-28873-2, 2006.
- [57] Bharadwaj Veeravalli, D. Ghose, V. Mani, T.G. Robertazzi, 并行和分布式系统中可分割负载调度, IEEE Computer Society Press, 洛斯阿拉米托斯, 加利福尼亚, 1996.
- [58] Bharadwaj Veeravalli, Li Xiaolin, Ko Chi Chung, 基于可分割负载分析的总线网络上计算机视觉和图像处理数据的高效分区与调度, Image and Vision Computing 18 (11) (1999) 919–938.
- [59] Sivakumar Viswanathan, Bharadwaj Veeravalli, Thomas G. Robertazzi, 大规模计算集群/网格系统的资源感知分布式调度策略, IEEE Transactions on Parallel and Distributed Systems 18 (10) (2007年10月) 1450–1461.
- [60] Vasily Volkov, 低占用率下的更好性能, https://www.nvidia.com/content/GTC-2010/pdfs/2238_GTC2010.pdf, 2010年9月. (2020年9月访问).
- [61] Vasily Volkov, GPU上的延迟隐藏理解, 博士论文, 加州大学伯克利分校EECS系, 2016年8月, http://www.eecs.berkeley.edu/Pubs/TechRpts/2016/EECS-2016-143.html. (2020年9月访问).
- [62] George Wells, 协调语言：与Linda一起回到未来, 在: WCAT’05论文集, 2005, 第87–98页.
- [63] Anthony Williams, C++并发编程实战：实用多线程, 第1版, Manning, ISBN 9781933988771, 2012.
- [64] Yang Yang, Henri Casanova, Maciej Drozdowski, Marcin Lawenda, Arnaud Legrand, 多轮可分割负载调度的复杂性, 技术报告6096, INRIA, 2007年1月.
- [65] Jerry Zhao, Jelena Pjesivac-Grbovic, MapReduce：编程模型与实践, 教程, http://static.googleusercontent.com/media/research.google.com/en//archive/papers/mapreduce-sigmetrics09-tutorial.pdf, 2009. (2020年9月访问).

## Introduction

### 本章你将学习：

- 了解计算机设计的当前趋势及其对软件开发的影响。
- 学习如何根据Flynn的分类法对计算机进行分类。
- 学习用于评估多核/并行性能的基本工具，即加速比和效率。
- 学习测量和报告性能的正确实验程序。
- 学习Amdahl定律和Gustafson-Barsis定律并应用它们来预测并行程序的性能。

## 1.1 多核机器时代

自20世纪80年代以来，数字计算机一直是我们经历的许多技术和科学进步的基石。其信息处理速度呈指数级增长，这一现象最初由摩尔在20世纪70年代观察到，并由如今著名的——但被误称为——“定律”所表达，使我们能够解决越来越复杂的问题。

令人惊讶的是，摩尔定律至今仍在描述行业趋势，但有一个科普文章容易忽略的小澄清：呈指数级增长的是晶体管数量，而不是运行速度！摩尔“定律”的图示如图1.1所示。

![](img/3bb2d26f75394d1c5a3c31f11b290faf_29_0.png)

图1.1 CPU晶体管数量与推出年份的对数图。

1 绘图数据源自 https://en.wikipedia.org/wiki/Transistor_count。

这是一个容易犯的错误，因为晶体管数量的增加伴随着电路微型化所容纳的工作频率（也称为“时钟”）的飞跃。然而，时钟频率的提高导致发热增加。芯片设计师通过降低电子电路的工作电压（目前低至1.29 V）来应对，但这不足以解决问题。这不可避免地停止了时钟频率的提升，自2000年代中期以来，时钟频率一直保持在2–5 GHz范围内。

因此，满足更多计算能力需求的唯一途径是将更多计算逻辑、更多计算核心集成到芯片内部。自2001年IBM推出第一款双核单芯片（Power 4）以来，已发布大量多核芯片，包括拥有大量核心的同质芯片（如64核Tilera TILE64，²）和异质芯片（如Cell BE，它为包括索尼Playstation 3（PS3）在内的多种设备提供动力）。

这些芯片是20世纪90年代中期至晚期多插槽平台（即每个CPU位于单独芯片上的机器）的自然演进。然而，出乎意料的是GPGPU计算的出现，即使用图形处理单元（GPU）进行通用计算的范式。虽然单个GPU核心与当代CPU核心相比性能不足，但GPU拥有数百或数千个核心的大规模并行架构，由高带宽、高速RAM“供电”。其结果是计算速度提高了几个数量级！

在能源资源日益枯竭的世界中，GPGPU还提供了额外的显著优势：它提供了更出色的GFlop/Watt性能，即每消耗一个能量单位可以完成更多的计算。这在服务器和云基础设施领域尤其关键，因为CPU在其运行寿命内消耗的能量可能远高于其实际价格。

GPGPU技术被视为一种颠覆性技术，这一点在多个层面上都成立：它使得解决当代单核甚至多核CPU技术无法企及的问题成为可能，但也要求新的软件设计和开发工具与技术。预计在不久的将来，将需要数百万个线程来掌控下一代高性能计算硬件的计算能力！

多核芯片为我们提供的所有性能并非毫无代价：它需要对算法进行显式重新设计，而这些算法传统上基于单个确定性步骤序列运行。

## 1.2 并行机器分类法

利用多种资源从当代计算技术中榨取更多性能的探索并非新事物。它始于20世纪60年代初，因此找到描述并行机器架构特征的方法变得至关重要。Michael Flynn于1966年引入了计算机架构分类法，其中机器根据其能同时处理的数据项数量以及能同时执行的不同指令数量进行分类。这两个标准的答案可以是单一或多个，这意味着它们的组合可能产生四种可能的结果：

- 单指令单数据（SISD）：一种简单的顺序机器，一次执行一条指令，处理单个数据项。令人惊讶的是，绝大多数当代CPU都不属于此类。即使是当今的微控制器也提供多核配置。它们的每个核心都可以被视为SISD机器。
- 单指令多数据（SIMD）：每条指令应用于一组数据项的机器。向量处理器是最早遵循此范式的机器。GPU在NVIDIA的流式多处理器（SM）级别或AMD的SIMD单元级别也遵循这种设计。
- 多指令单数据（MISD）：这种配置似乎是个奇特之处。如何将多条指令应用于同一数据项？在正常情况下这说不通。但是，当系统需要容错时（军事或航空航天应用符合此描述），数据可以由多台机器处理，并基于多数原则做出决策。
- 多指令多数据（MIMD）：最通用的机器类别。包括GPU在内的多核机器遵循此范式。GPU由一组SM/SIMD单元组成，每个单元可以执行自己的程序。因此，虽然每个SM是SIMD机器，但集体而言它们表现为MIMD机器。

