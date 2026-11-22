# 并行编程：概念与实践






![](img/060e94bd0995d0022741c9074160fafb_0_0.png)


![](img/060e94bd0995d0022741c9074160fafb_0_1.png)

**贝尔特·施密特**
信息学研究所
Staudingerweg 9
55128 美因茨
德国

**何尔赫·冈萨雷斯-多明格斯**
计算机体系结构小组
拉科鲁尼亚大学
Edificio área científica (Office 3.08), Campus de Elviña
15071，拉科鲁尼亚
西班牙

**克里斯蒂安·洪特**
信息学研究所
Staudingerweg 9
55128 美因茨
德国

**莫里茨·施拉尔布**
数据中心
美因茨古腾堡大学
德国
Anselm-Franz-von-Bentzel-Weg 12
55128 美因茨
德国


![](img/060e94bd0995d0022741c9074160fafb_4_0.png)


## 前言

并行无处不在。如今，任何现代 CPU 至少包含两个核心，而有些 CPU 拥有超过 50 个处理单元。在包含多个 CPU 的更大系统（如服务器节点、集群和超级计算机）上，可用的并行程度更高。因此，能够高效、有效地编程这些类型的系统，是科学家、工程师和程序员的基本愿望。本书的主题是并行编程领域的全面介绍，旨在满足这一需求。我们的书基于 C++11 线程 API、开放多处理（OpenMP）、统一计算设备架构（CUDA）、消息传递接口（MPI）和统一并行 C++（UPC++），教授共享内存和分布式内存架构的实用并行编程，以及必要的理论背景。我们包含了大量基于 C++ 编程语言最新 C++11 和 C++14 方言的编程示例。

本书面向“并行编程”或“高性能计算”课程的参与者，这些课程在大多数大学的计算机科学或计算机工程专业高年级本科或研究生阶段开设。此外，它也适合其他学科的计算机科学辅修本科生，以及来自相关领域（如研究科学家、数据分析师或研发工程师）的专业人士。理解本书内容的先决条件包括一些用 C/C++ 编写顺序代码的经验以及基本的数学知识。

遵循高性能计算与自然科学历史共生的优良传统，我们基于从基本线性代数例程到机器学习算法和物理模拟，以及计算机科学中的传统算法等现实生活应用来介绍并行概念。编写正确且高效的代码是每个程序员的关键技能。因此，我们专注于算法的实际实现和性能评估。尽管如此，算法的理论特性也进行了深入讨论。每章都包含一组额外的编程练习，可以在随本书分发的 Web 框架中解决。**自动代码评估系统（SAUCE）** 提供基于 Web 的测试环境，用于提交解决方案并在课堂环境中进行后续评估；唯一的先决条件是支持 HTML5 的 Web 浏览器，允许在讲座中嵌入交互式编程练习。SAUCE 作为 Docker 镜像分发，可从 https://parallelprogrammingbook.org 下载。

本网站作为相关内容的中心，例如安装说明、勘误表列表和补充材料（如讲义幻灯片和教师选定练习的解答）。

如果您是希望学习某些编程技术的学生或专业人士，我们建议您最初阅读前三章，了解并行编程基础、理论模型和硬件架构。随后，您可以深入学习 C++11 多线程、OpenMP、CUDA 或 MPI 的入门章节，这些章节大多独立成章。高级 C++11 多线程、高级 CUDA 和 UPC++ 章节基于前一章的技术，因此不应孤立阅读。

如果您是讲师，我们建议一套包含 14 场讲座的课程，主要涵盖入门章节中的应用。您可以从讨论第一章基础知识的讲座开始，包括使用超立方体进行并行求和及其分析、定义加速比、并行化效率和成本等基本指标，以及讨论排名指标。第二讲可以介绍 PRAM、网络拓扑、弱规模和强规模。如果您打算稍后更详细地讨论 CUDA，可以花更多时间在 PRAM 上；如果您专注于 CPU，可以强调硬件架构。可以花两到三场讲座分别教授 C++11 线程 API、CUDA 和 MPI 的基础知识。OpenMP 可以在一到两场讲座中讨论。剩余的讲座可以用于讨论多线程、CUDA 或基于 PGAS 的 UPC++ 语言的高级章节内容。

另一种方法是将内容分为两门课程，侧重于讲座中的结对编程。您可以从一门基于 CPU 的并行编程课程开始，涵盖前三章中的选定主题。因此，可以详细教授 C++11 线程、OpenMP 和 MPI。第二门课程将侧重于高级并行方法，包括广泛的 CUDA 编程，结合（CUDA 感知的）MPI 和/或基于 PGAS 的 UPC++。

祝您阅读本书愉快。发挥创造力，探索代码！最后，我们很乐意听取您的任何反馈，以便我们能够改进所提供的任何材料。





## Acknowledgments

This book would not have been possible without the contributions of many people.

Initially, we would like to thank the anonymous and few non-anonymous reviewers who commented on our book proposal and the final draft: Eduardo Cesar Galobardes, Ahmad Al-Khasawneh, and Mohammad Olaiwat.

Moreover, we would like to thank our colleagues who thoroughly peer-reviewed the chapters and provided essential feedback: André Müller for his valuable advice on C++ programming, Robin Kobus for being a tough code reviewer, Felix Kallenborn for his steady proofreading sessions, Daniel Jünger for constantly complaining about the CUDA chapter, as well as Stefan Endler and Elmar Schömer for their suggestions.

Additionally, we would like to thank the staff of Morgan Kaufmann and Elsevier who coordinated the making of this book. In particular we would like to mention Nate McFadden.

Finally, we would like to thank our spouses and children for their ongoing support and patience during the countless hours we could not spend with them.

## INTRODUCTION

### Abstract

In the recent past, teaching and learning of parallel programming has become increasingly important due to the ubiquity of parallel processors in portable devices, workstations, and compute clusters. Stagnating single-threaded performance of modern CPUs requires future computer scientists and engineers to write highly parallelized code in order to fully utilize the compute capabilities of current hardware architectures. The design of parallel algorithms, however, can be challenging especially for inexperienced students due to common pitfalls such as race conditions when concurrently accessing shared resources, defective communication patterns causing deadlocks, or the non-trivial task of efficiently scaling an application over the whole number of available compute units. Hence, acquiring parallel programming skills is nowadays an important part of many undergraduate and graduate curricula. More importantly, education of concurrent concepts is not limited to the field of High Performance Computing (HPC). The emergence of deep learning and big data lectures requires teachers and students to adopt HPC as an integral part of their knowledge domain. An understanding of basic concepts is indispensable for acquiring a deep understanding of fundamental parallelization techniques. The goal of this chapter is to provide an overview of introductory concepts and terminologies in parallel computing. We start with learning about speedup, efficiency, cost, scalability, and the computation-to-communication ratio by analyzing a simple yet instructive example for summing up numbers using a varying number of processors. We get to know about the two most important parallel architectures: distributed memory systems and shared memory systems. Designing efficient parallel programs requires a lot of experience and we will study a number of typical considerations for this process such as problem partitioning strategies, communication patterns, synchronization, and load balancing. We end this chapter with learning about current and past supercomputers and their historical and upcoming architectural trends.

### Keywords

Parallelism, Speedup, Parallelization, Efficiency, Scalability, Reduction, Computation-to-communication ratio, Distributed memory, Shared memory, Partitioning, Communication, Synchronization, Load balancing, Task parallelism, Prefix sum, Deep learning, Top500

### CONTENTS

- 1.1 Motivational Example and Its Analysis ........................ 2
- The General Case and the Computation-to-Communication Ratio ........ 8
- 1.2 Parallelism Basics ............................................ 10
- Distributed Memory Systems ........................................ 10
- Shared Memory Systems ............................................. 11
- Considerations When Designing Parallel Programs .................... 13
- 1.3 HPC Trends and Rankings ............................................ 16
- 1.4 Additional Exercises .................................................... 18

### 1.1 MOTIVATIONAL EXAMPLE AND ITS ANALYSIS

In this section we learn about some basic concepts and terminologies. They are important for analyzing parallel algorithms or programs in order to understand their behavior. We use a simple example for summing up numbers using an increasing number of processors in order to explain and apply the following concepts:

- **Speedup.** You have designed a parallel algorithm or written a parallel code. Now you want to know how much faster it is than your sequential approach; i.e., you want to know the speedup. The speedup ($S$) is usually measured or calculated for almost every parallel code or algorithm and is simply defined as the quotient of the time taken using a single processor ($T(1)$) over the time measured using $p$ processors ($T(p)$) (see Eq. (1.1)).

  $$S = \frac{T(1)}{T(p)} \quad (1.1)$$

- **Efficiency and cost.** The best speedup you can usually expect is a *linear speedup*; i.e., the maximal speedup you can achieve with $p$ processors or cores is $p$ (although there are exceptions to this, which are referred to as *super-linear speedups*). Thus, you want to relate the speedup to the number of utilized processors or cores. The *Efficiency* $E$ measures exactly that by dividing $S$ by $P$ (see Eq. (1.2)); i.e., linear speedup would then be expressed by a value close to 100%. The cost $C$ is similar but relates the runtime $T(p)$ (instead of the speedup) to the number of utilized processors (or cores) by multiplying $T(p)$ and $p$ (see Eq. (1.3)).

  $$E = \frac{S}{p} = \frac{T(1)}{T(p) \times p} \quad (1.2)$$

  $$C = T(p) \times p \quad (1.3)$$

- **Scalability.** Often we do not only want to measure the efficiency for one particular number of processors or cores but for a varying number; e.g. $P = 1, 2, 4, 8, 16, 32, 64, 128$, etc. This is called *scalability analysis* and indicates the behavior of a parallel program when the number of processors increases. Besides varying the number of processors, the input data size is another parameter that you might want to vary when executing your code. Thus, there are two types of scalability: *strong scalability* and *weak scalability*. In the case of strong scalability we measure efficiencies for a varying number of processors and keep the input data size fixed. In contrast, weak scalability shows the behavior of our parallel code for varying both the number of processors and the input data size; i.e. when doubling the number of processors we also double the input data size.

- **Computation-to-communication ratio.** This is another important metric influencing the achievable scalability of a parallel implementation. It can be defined as the time spent calculating divided by the time spent communicating messages between processors. A higher ratio often leads to improved speedups and efficiencies.

The example we now want to look at is a simple summation; i.e., given an array A of n numbers we want to compute $\sum_{i=0}^{n-1} A[i]$. We parallelize this problem using an array of processing elements (PEs). We make the following (not necessarily realistic) assumptions:

- Computation. Each PE can add two numbers stored in its local memory in one time unit.
- Communication. A PE can send data from its local memory to the local memory of any other PE in three time units (independent of the size of the data).
- Input and output. At the beginning of the program the whole input array A is stored in PE #0. At the end the result should be gathered in PE #0.
- Synchronization. All PEs operate in lock-step manner; i.e. they can either compute, communicate, or be idle. Thus, it is not possible to overlap computation and communication on this architecture.

Speedup is relative. Therefore, we need to establish the runtime of a sequential program first. The sequential program simply uses a single processor (e.g. PE #0) and adds the n numbers using n - 1 additions in n - 1 time units; i.e. T(1, n) = n - 1. In the following we illustrate our parallel algorithm for varying p, where p denotes the number of utilized PEs. We further assume that n is a power of 2; i.e., n = 2^k for a positive integer k.

- p = 2, PE #0 sends half of its array to PE #1 (takes three time units). Both PEs then compute the sum of their respective n/2 numbers (takes time n/2 - 1). PE #1 sends its partial sum back to PE #0 (takes time 3). PE #0 adds the two partial sums (takes time 1). The overall required runtime is T(2, n) = 3 + n/2 - 1 + 3 + 1 = n/2 + 3. Fig. 1.1 illustrates the computation for n = 1024 = 2^10, which has a runtime of T(2, 1024) = 3 + 511 + 3 + 1 = 518. This is significantly faster than the sequential runtime. We can calculate the speedup for this case as T(1, 1024) / T(2, 1024) = 1023/518 = 1.975. This is very close to the optimum of 2 and corresponds to an efficiency of 98.75% calculated dividing the speedup by the number of utilized PEs; i.e. 1.975/2.

- p = 4, PE #0 sends half of the input data to PE #1 (takes time 3). Afterwards PE #0 and PE #1 each send a quarter of the input data to PE #2 and PE #3 respectively (takes time 3). All four PEs then compute the sum of their respective n/4 numbers in parallel (takes time n/4 - 1). PE #2 and PE #3 send their partial sums to PE #0 and PE #1, respectively (takes time 3). PE #0 and PE #1 add their respective partial sums (takes time 1). PE #1 then sends its partial sum to PE #0 (takes time 3). Finally, PE #0 adds the two partial sums (takes time 1). The overall required runtime is T(4, n) = 3 + 3 + n/4 - 1 + 3 + 3 + 1 + 3 + 1 = n/4 + 13. Fig. 1.2 illustrates the computation for n = 1024 = 2^10, which has a runtime of T(4, 1024) = 3 + 3 + 255 + 3 + 3 + 1 + 3 + 1 = 269. We can again calculate the speedup for this case as T(1, 1024) / T(4, 1024) = 1023/269 = 3.803 resulting in an efficiency of 95.07%. Even though this value is also close to 100%, it is slightly reduced in comparison to p = 2. The reduction is caused by the additional communication overhead required for the larger number of processors.

- p = 8, PE #0 sends half of its array to PE #1 (takes time 3). PE #0 and PE #1 then each send a quarter of the input data to PE #2 and PE #3 (takes time 3). Afterwards, PE #0, PE #1, PE #2, and PE #3 each send a 1/8 of the input data to PE #4, PE #5, PE #6, and PE #7 (takes again time 3). Fig. 1.3 illustrates the three initial data distribution steps for n = 1024 = 2^10. All eight PEs then compute the sum of their respective n/8 numbers (takes time n/8 - 1). PE #4, PE #5, PE #6, and PE #7 send their partial sums to PE #0, PE #1, PE #2, and PE #3, respectively (takes time 3).





![](img/060e94bd0995d0022741c9074160fafb_11_0.png)

**FIGURE 1.1** 对 p = 2 个 PE 求 n = 1024 个数的和：(A) 初始时 PE #0 在本地存储整个输入数据；(B) PE #0 将一半输入发送给 PE #1（耗时 3）；(C) 每个 PE 对其 512 个数求和（耗时 511）；(D) PE #1 将其部分和发回 PE #0（耗时 3）；(E) 为完成计算，PE #0 将两个部分相加（耗时 1）。因此，总运行时间为 T(2, 1024) = 3 + 511 + 3 + 1 = 518。

随后，PE #0、PE #1、PE #2 和 PE #3 分别相加各自的部分和（耗时 1）。PE #2 和 PE #3 然后分别将其部分和发送给 PE #0 和 PE #1（耗时 3）。PE #0 和 PE #1 分别相加各自的部分和（耗时 1）。PE #1 然后将其部分和发送给 PE #0（耗时 3）。最后，PE #0 将两个部分相加（耗时 1）。所需的总运行时间为 T(8, n) = 3 + 3 + 3 + n / 8 − 1 + 3 + 1 + 3 + 1。对于 n = 1024 = 2^10 的计算，运行时间为 T(8, 1024) = 3 + 3 + 3 + 127 + 1 + 3 + 1 + 3 + 1 + 1 = 148。此例的加速比为 T(1, 1024) / T(8, 1024) = 1023 / 148 = 6.91，效率为 86%。效率下降同样是由更多处理器所需的额外通信开销引起的。

我们现在能够用更一般的方式分析并行求和算法的运行时间，使用 p = 2^q 个 PE 和 n = 2^k 个输入数：

- 数据分布时间：3 x q。
- 计算局部和：n/p - 1 = 2^{k-q} - 1。
- 收集部分结果：3 x q。
- 相加部分结果：q。

![](img/060e94bd0995d0022741c9074160fafb_12_0.png)

**FIGURE 1.2**
在 p = 4 个 PE 上对 n = 1024 个数求和：(A) 初始时 PE #0 在其本地内存中存储整个输入；(B) PE #0 将一半输入发送给 PE #1（耗时 3）；(C) PE #0 和 PE #1 将一半数据分别发送给 PE #2 和 PE #3（耗时 3）；(D) 每个 PE 对其 256 个数求和（耗时 255）；(E) PE #2 和 PE #3 分别将其部分和发送给 PE #0 和 PE #1（耗时 3）。随后，PE #0 和 PE #1 分别相加各自的部分和（耗时 1）；(F) PE #1 将其部分和发送给 PE #0（耗时 3），然后通过相加它们来完成计算（耗时 1）。因此，总运行时间为 \(T(4, 1024) = 3 + 3 + 255 + 3 + 1 + 3 + 1 = 269\)。

![](img/060e94bd0995d0022741c9074160fafb_13_0.png)

FIGURE 1.3 对于 n = 1024 和 p = 8 的初始数据分布步骤：(A) 初始时 PE #0 在其本地内存中存储整个输入并将一半输入发送给 PE #1；(B) PE #0 和 PE #1 将其（剩余）数据的一半分别发送给 PE #2 和 PE #3；(C) PE #0、PE #1、PE #2 和 PE #3 各自将其（剩余）输入数据的一半分别发送给 PE #4、PE #5、PE #6 和 PE #7。

因此，我们得到运行时间的以下公式：

```
T(p, n) = T(2^q, 2^k) = 3q + 2^{k-q} - 1 + 3q + q = 2^{k-q} - 1 + 7q. (1.4)
```

图 1.4 显示了我们并行算法在 n = 1024 且 p 从 1 到 512 时的运行时间、加速比、代价和效率。这种运行时间分析（保持输入大小不变并缩放 PE 数量）称为强可扩展性分析。我们可以看到，效率

![](img/060e94bd0995d0022741c9074160fafb_14_0.png)

FIGURE 1.4
强可扩展性分析：在不同数量的 PE（从 1 到 512）上对 n = 1024 个数求和的并行求和算法的运行时间、加速比、代价和效率。

当 PE 数量较少时（即 p << n），效率较高，但当 PE 数量较多时（即 p ≈ n），效率较低。这种行为也可以从公式 (1.4) 推导出来：对于 p << n 的情况，有 2^(k-q) >> 7q（即计算项占主导），而对于 p ≈ n 的情况，有 2^(k-q) << 7q（即通信时间项占主导）。因此，我们可以得出结论，我们的算法不具有强可扩展性。

现在，我们想稍微改变一下分析，不仅增加 PE 数量，同时还增加输入数据大小。这称为弱可扩展性分析。图 1.5 显示了我们算法在 n 从 1024 到 524,288 且 p 从 1 到 512 时的加速比和效率。我们可以看到，即使在 PE 数量较多时，效率也保持较高（接近 100%）。这种行为同样可以从公式 (1.4) 推导出来：由于 n 和 p 按相同比例缩放，与计算时间相关的项对于不同 PE 数量是常数（即在图 1.5 中 2^(k-q) = 1024），而与通信相关的项（7q = 7 x log(p)）仅以对数速率增长。因此，我们可以得出结论，我们的算法具有弱可扩展性。

弱可扩展性和强可扩展性这两个术语也与并行计算中的两个著名定律相关：Amdahl’s law 和 Gustafsson’s law，我们将在第 2 章中更详细地讨论。

![](img/060e94bd0995d0022741c9074160fafb_15_0.png)

FIGURE 1.5 弱可扩展性分析：在 p 个 PE 上对 n = 1024 × p 个数求和的并行求和算法的加速比和效率（p 从 1 到 512）。

## 一般情况和计算-通信比

一般来说，设 \( \alpha > 0 \) 为执行一次加法所需的时间，\( \beta > 0 \) 为通信一堆数字所需的时间。请注意，我们之前选择了 \( \alpha = 1 \) 和 \( \beta = 3 \)。那么运行时间的一般公式由以下给出：

```
\( T_{\alpha, \beta}(2^q, 2^k) = \beta q + \alpha(2^{k-q} - 1) + \beta q + \alpha q = 2\beta q + \alpha(2^{k-q} - 1 + q) \quad . \quad (1.5) \)
```

加速比定义为串行运行时间和并行运行时间的商：

```
\( S_{\alpha, \beta}(2^q, 2^k) = \frac{T_{\alpha, \beta}(2^0, 2^k)}{T_{\alpha, \beta}(2^q, 2^k)} = \frac{\alpha(2^k - 1)}{2\beta q + \alpha(2^{k-q} - 1 + q)} \quad . \quad (1.6) \)
```

对于我们的示例，我们将 *计算-通信比* 定义为 \( \gamma = \frac{\alpha}{\beta} \)。如果我们计算 \( \gamma \to 0 \) 对于 \( q > 0 \) 的极限，则加速比趋于零：

```
\( S_{\gamma}(2^q, 2^k) = \frac{\gamma(2^k - 1)}{2q + \gamma(2^{k-q} - 1 + q)} \text{ and } \lim_{\gamma \to 0} S_{\gamma}(2^q, 2^k) = 0 \quad . \quad (1.7) \)
```

\( S_{\gamma}(2^q, 2^k) \) 对 \( \gamma \) 的一阶导数（对于固定的 \( q \) 和 \( k \）始终为正，即如果我们增加通信时间（降低 \( \gamma \) 的值），加速比是单调递减的。设 \( k > q > 0 \)，\( A(k) = 2^k - 1 > 0 \)，和 \( B(q, k) = 2^{k-q} - 1 + q > 0 \)；那么我们可以简单地应用商法则：

```
\( \frac{d}{d\gamma} S_{\gamma}(2^q, 2^k) = \frac{d}{d\gamma} \frac{\gamma A(k)}{2q + \gamma B(q, k)} = \frac{2q A(k)}{(2q + \gamma B(q, k))^2} > 0 \quad . \quad (1.8) \)
```

因此，降低计算-通信比会降低加速比，与所使用的计算单元数量 \( p = 2^q > 1 \) 无关——这一观察对于大多数并行算法都成立。将加速比 \( S_{\gamma}(2^q, 2^k) \) 解释为 \( q \) 的函数，其在

![](img/060e94bd0995d0022741c9074160fafb_16_0.png)

**FIGURE 1.6**
对于不同数量的计算单元 \( p = 2^q \)、不同的计算-通信比 \( \gamma \) 以及固定数量 \( n = 2^{10} \) 的处理数字（强缩放），加速比的函数依赖 \( F(\gamma, q) = S_\gamma(p, n) \)。粗线表示最优加速比 \( S_\gamma(p(\gamma), n) \) 的点，其中 \( p(\gamma) = \frac{\gamma \ln 2}{\gamma + \ln 2} n \)。

\( p = \frac{\gamma \ln 2}{\gamma + \ln 2} n \)，因为

```
\(\frac{\mathrm{d}}{\mathrm{d}q} S_\gamma \left( 2^q, 2^k \right) = \frac{\mathrm{d}}{\mathrm{d}q} \frac{\gamma A(k)}{2q + \gamma \left( 2^{k-q} - 1 + q \right)}\)
\( = \frac{\gamma A(k) \left( 2 - \gamma 2^{k-q} \ln 2 + \gamma \right)}{\left( 2q + \gamma \left( 2^{k-q} - 1 + q \right) \right)^2} \stackrel{!}{=} 0\)
(1.9)
```

因此 \( 2 + \gamma - \gamma 2^{k-q} \ln 2 \Leftrightarrow 0 \Leftrightarrow 2^q = \frac{\gamma \ln 2}{2 + \gamma} 2^k \)。

对于 \( \gamma = \frac{1}{3} \) 和 \( n = 1024 \)，如我们的玩具模型中，我们得到大约 \( p \approx 100 \) 个计算单元以获得最优加速比。此外，我们观察到通信时间越长，应使用的计算单元越少。对于固定数量的 \( n = 2^{10} = 1024 \) 个数字，加速比的函数依赖 \( F(\gamma, q) := S_\gamma(2^q, 2^{10}) \) 在图 1.6 中绘制。

最后，让我们从我们在一般分析中看到的内容中得出一些主要结论：

- 1. 加速比取决于所用计算单元的数量和计算-通信比，对于固定数量的数字。
- 通常，使用的计算单元越多，加速比增加，直到达到一个局部最大值。但是，如果使用了太多单元，它会减少。





- 最优加速比取决于计算与通信比。通信耗时越长，应使用的单元数越少。

- 2. 对于固定数量的数字，并行化效率取决于所用计算单元的数量和计算与通信比。它是所用计算单元数量和计算与通信比的单调函数。

### 1.2 并行基础

### 分布式内存系统

在上一节的并行求和算法中，每个 PE 只能访问其自身的本地内存。访问存储在另一个 PE 内存中的数据需要通过显式通信步骤来实现。这种类型的并行计算机架构称为分布式内存系统。图 1.7(A) 说明了其一般设计。所有 CPU（或节点或 PE）通过互连网络连接。每个 CPU 只能对存储在其本地内存中的数据进行操作。远程数据访问需要通过互连网络上的消息传递显式实现。例如，从 CPU 1 向 CPU 2 发送数据的点对点通信可以由 CPU 1 调用函数将其本地内存中的数据发送到 CPU 2，以及 CPU 2 调用函数从 CPU 1 接收数据并将其存储在其本地内存中来实现。在集体通信操作中，一组中的所有 CPU 都可以参与。示例包括将数据从一个 CPU 广播到所有其他 CPU，或计算存储在每个 CPU 中的变量的全局和（或另一种关联归约操作，例如最小值或乘积）。

互连网络是分布式内存系统的重要架构因素。它通常通过点对点链路或交换网络实现。标准网络协议（如 Infiniband 或 Ethernet）常用于实现通信任务。网络拓扑决定了该架构在许多应用中的可扩展性。在第 3 章中，我们将研究一些典型拓扑，并从图论概念（如度、二分宽度和直径）方面讨论其特性。分布式内存系统的突出示例包括计算集群和片上网络（NOC）架构。

您将在第 9 章（MPI）和第 10 章（UPC++）中详细了解分布式内存系统的编程语言。消息传递接口（MPI）可以说是分布式内存系统上并行编程最流行的语言。MPI 在启动时创建（固定数量的）进程（例如每个计算节点或 CPU 一个进程）。每个进程只能访问其本地内存。两个进程之间的数据交换可以使用（版本的）MPI_Send 和 MPI_Recv 命令实现，而进程组之间的数据通信可以通过集体通信函数（如 MPI_Bcast、MPI_Reduce、MPI_Gather 或 MPI_Scatter）实现。

从这一基本描述中，我们已经可以推断出数据分区，即进程之间的数据分布，是编程分布式内存系统的关键问题。图 1.7(B) 显示了将 8 × 8 矩阵分区到四个进程上的情况：每个进程存储一个 4 × 4 子矩阵。现在让我们假设我们想在此矩阵上实现一个模板代码，其中每个数组元素需要通过访问其左、上、下和右邻居（即 5 点模板）来更新。在这种情况下

![](img/060e94bd0995d0022741c9074160fafb_18_0.png)

图 1.7 (A) 分布式内存系统的一般设计；(B) 将 8 × 8 矩阵分区到四个进程（P0、P1、P2、P3）上以实现 5 点模板代码的分布式内存分区。访问相邻单元需要进程对之间发送和接收数据。

每个进程都需要分配额外内存，以存储从另一个进程接收的额外行和额外列。此外，它还需要向另一个进程发送一行和一列。我们将在第 9 章中更详细地了解许多此类典型数据分布及其相关的通信模式。

分区全局地址空间（PGAS）是开发分布式内存系统程序的另一种流行方法。它通过使用逻辑上分区的全局地址空间，将分布式内存编程与共享内存概念相结合。其中一部分是每个进程本地的。因此，共享内存空间的部分与特定进程具有亲和性，从而利用引用局部性。PGAS 模型是 UPC++ 的基础，我们将在第 10 章中学习它。

### 共享内存系统

这引出了共享内存系统，即第二种重要的并行计算机架构类型。图 1.8 说明了其一般设计。所有 CPU（或核心）可以通过共享总线或交叉开关访问公共内存空间。此类系统的突出示例是现代多核 CPU 工作站，其中所有核心共享相同的主内存。除了共享主内存外，每个核心通常还包含较小的本地内存（例如一级缓存），以减少对主内存的昂贵访问（称为冯·诺依曼瓶颈）。为了保证正确性，存储在（可写）本地缓存中的值必须与存储在共享内存中的值保持一致。这称为缓存一致性，并在第 3 章中更详细地解释。现代多核系统支持缓存一致性，通常也被称为缓存一致非统一访问架构（ccNUMA）。

![](img/060e94bd0995d0022741c9074160fafb_19_0.png)

图 1.8 (A) 共享内存系统的一般设计；(B) 两个线程正在向共享数组 A 的同一位置写入，导致竞态条件。

共享内存系统的编程将在第 4 章（C++ 多线程）、第 6 章（OpenMP）和第 7 章（CUDA）中详细学习。并行性通常通过在系统上启动并发运行的线程来创建。数据交换通常由线程从共享内存位置读取和写入来实现。因此，多个线程同时处理相同的数据，程序员需要明智地实现线程之间所需的协调。特别是，应避免竞态条件。当两个线程同时访问共享变量（没有任何锁定或同步）时，可能会发生竞态条件，这可能导致意外结果（参见图 1.8）。许多可用于避免竞态条件的编程技术（如互斥锁、条件变量、原子操作）将在第 4 章中讨论。

您将在第 4 章中了解如何使用 C++11 线程在多核 CPU 上实现多线程程序。程序通常以运行单个线程的一个进程启动。主线程创建若干个从线程，这些从线程随后加入主线程以终止。每个线程可以定义自己的局部变量，但也可以访问共享变量。与进程创建相比，线程创建要轻量得多且更快。因此，线程通常在程序执行期间动态创建和终止。表 1.1 显示，在典型的 Intel CPU 上，线程和进程之间的初始化开销时间差可能超过两个数量级。

表 1.1 在使用 Visual Studio 的 Intel i5 CPU 上，创建线程与创建进程之间的初始化开销差异。

| 函数调用 | 时间 |
|---|---|
| CreateProcess(..) | 12.76 ms |
| CreateThread(..) | 0.037 ms |

OpenMP 是基于半自动并行化的多线程编程的另一种方法（第 6 章）。OpenMP 提供应用程序编程接口（API），以简化基于 *pragma* 的多线程编程。Pragma 是编译器可用于生成多线程代码的预处理器指令。因此，使用 OpenMP 并行化顺序代码时，程序员通常只需用合适的 pragma 对代码进行注释。尽管如此，实现高效且可扩展的实现仍可能需要深入的知识。

程序中使用的线程数量可以从少量（例如，在多核 CPU 上每个核心使用一两个线程）到数千甚至数百万。这种大规模多线程用于现代加速器架构。我们将在第 7 章学习 CUDA 编程语言，以便为 GPU 编写高效的大规模并行代码。

## 设计并行程序时的注意事项

假设给定一个需要并行化的问题或顺序代码。无论您可能使用的特定架构或编程语言如何，在设计并行解决方案时，需要考虑一些典型问题：

- * **分区**：给定问题需要分解为若干部分。有不同的方法来实现这一点。分区方案的重要示例包括数据并行性、任务并行性和模型并行性。
- * **通信**：所选的分区方案决定了进程或线程之间所需通信的数量和类型。
- * **同步**：为了以适当的方式进行协作，线程或进程可能需要同步。
- * **负载均衡**：工作量需要在线程或进程之间均匀分配，以平衡负载并最小化空闲时间。

首先想到的通常是并行性的潜在来源。例如，给定一个包含 for 循环的顺序代码，其中迭代步骤 $i$ 的结果取决于迭代步骤 $i-1$。在存在这种循环携带的数据依赖的情况下，寻找并行性看起来很困难，但并非不可能。

考虑由以下循环组成的前缀和情况：

```
for (i=1; i<n; i++) A[i] = A[i] + A[i-1]
```

并行化前缀和计算的一种可能方法首先执行数据分区，其中输入数组 $A$ 平均分配给 $p$ 个核心。然后每个核心并行计算其局部数组的前缀和。随后，取每个局部数组的最右侧值以形成大小为 $p$ 的数组 $B$，并对其计算另一个前缀和。这可以在 $\log_2(p)$ 步骤中并行完成。每个



![](img/060e94bd0995d0022741c9074160fafb_21_0.png)

图 1.9 使用四个处理器进行并行前缀计算，每个处理器被分配输入数组的五个元素。步骤 1：每个处理器内的局部求和；步骤 2：仅使用每个局部数组的最右侧值进行前缀和计算；步骤 3：将步骤 2 中计算的值从左邻居添加到每个局部数组元素。

然后，核心将 B 的相应值并行添加到其局部数组的每个元素，以计算总前缀和。此概念在图 1.9 中得到说明。确实，并行前缀计算（不仅用于求和，也用于其他二元结合运算符）是设计并行算法时的重要构建模块，我们将在第 2 章中更详细地分析其理论效率。

从迄今讨论的例子可以清楚地看出，分区策略的选择对并行算法设计至关重要。数据并行性将数据分布到不同的处理器或核心上，这些处理器或核心随后可以对其分配的数据进行操作。一个例子是在分布式内存系统上实现模板代码时的矩阵域分解，如图 1.7 所示。所选的分区方案还决定了任务之间所需的通信内容。有些数据并行算法甚至是尴尬地并行，可以独立地对其分配的数据进行操作；例如，在图像分类任务中，不同的图像可以分配给不同的处理器，这些处理器随后可以独立地并行分类每个图像（参见图 1.10）。其他分区方案更复杂，需要大量的任务间通信。再次考虑图 1.7 中所示的模板代码。这种分区需要处理器对之间的通信方案，其中分配的子矩阵的整个列或行需要发送到另一个进程。

在实现数据并行算法时，有时需要在进程或线程之间执行同步。例如，使用多个线程实现所述的并行前缀计算可能需要在算法的不同阶段之间进行屏障同步，以保证所需数据可用于后续阶段。使用 MPI 实现的模板代码可能需要一个同步步骤，以保证在分配的子矩阵的边界值可以更新之前，所需的行和列已从邻近进程接收。

![](img/060e94bd0995d0022741c9074160fafb_22_0.png)

**图 1.10** 三元分类器的设计，其中每个输入图像被分类为包含猫、狗或人类。数据并行方法在每个处理器或核心上针对不同的图像运行完整的分类器。任务并行方法在每个处理器或核心上针对所有图像运行不同的二元分类器，然后合并每个图像的结果。

另一方面，任务并行性（或功能分解）将不同的操作分配给处理器或核心，然后在（相同的）数据上执行这些操作。考虑图 1.10 中所示的三元图像分类任务，其中每个输入图像使用三个相应的二元分类器被分类为包含猫、狗或人类。在任务并行方法中，不同的二元分类器（狗、猫、人类）被分配给不同的进程（假设为 P0、P1 和 P2）。然后每个进程使用分配的分类器对每个图像进行分类。在计算结束时，每个图像的三个二元分类结果被发送到单个处理器（例如 P0）并合并。请注意，在此示例中，可以并行运行的任务数量限制为三个。因此，为了向大量处理器扩展，任务并行性可能需要与数据并行性相结合。

将工作均匀分配给处理器或核心称为负载均衡。假设人类的二元分类器比狗和猫的分类器更复杂。在这种情况下，在任务并行方法中，进程 P2（分配了人类分类器）所需时间比其他两个进程更长。结果，计算结束时的合并操作需要等待 P2 完成，而 P0 和 P1 处于空闲运行状态，导致负载不平衡，从而限制了可实现的加速比。可以应用动态调度策略以实现更好的负载均衡。例如，在数据并行方法中，输入图像可以分为若干批次。一旦进程完成了其分配批次的分类，调度器就会动态分配一个新批次。

通过训练具有大量层数（称为深度学习）的神经网络，计算机现在能够在大量图像分类任务中超越人类（超人性能）。然而，训练此类神经网络模型计算密集度很高，因为它们需要使用大量图像进行训练。因此，计算集群通常配备大量大规模并行 GPU 来完成此任务，以减少相关运行时间。然而，复杂神经网络的大小通常可能超过单个 GPU 的主内存。因此，一种数据并行方法——即在每个 GPU 上使用相同的模型但使用不同的图像进行训练——

![](img/060e94bd0995d0022741c9074160fafb_23_0.png)

**图 1.11** 模型并行性：具有四层的全连接神经网络被分区到四个 GPU 中。

并不总是有效。因此，一种称为模型并行性的不同分区策略可用于在多个 GPU 上实现深度学习。这种方法将神经网络的权重均匀地分割到各个 GPU 中（参见图 1.11）。然后每个 GPU 只需要存储和处理模型的一部分。然而，所有 GPU 需要在给定的图像集上合作训练此模型。每一层之后生成的分布式输出向量需要在每个 GPU 中汇集，然后才能进行下一层的计算（即需要通信和同步）。

### 1.3 HPC 趋势与排名

目前世界上最快的计算机是什么？这始终是一个备受关注的问题，并且有许多项目定期创建超级计算机排名。此类排名为识别 HPC 中的历史趋势和新发展提供了宝贵的来源。或许最著名的一个是 TOP500（top500.org）项目，该项目自 1993 年以来每半年发布一次。在此列表中，超级计算机根据其最大 LINPACK 性能进行排名。该基准测试以每秒十亿次浮点运算（GFlop/s）为单位，衡量 HPC 系统求解稠密线性方程组（A · x = b）的浮点性能。

图 1.12 显示了自 1993 年以来每次发布中排名第一的系统、排名第 500 的系统以及列表中所有 500 个系统的性能总和和平均值的历史性能。性能以指数速率增长：1993 年最快的系统——连接机 CM5/1024——的 LINPACK 性能为 59.7 GFlop/s，而 2016 年最快的机器——神威·太湖之光——可达到 93,014,600 GFlop/s！这相当于性能提升了六个数量级以上。

在早期，性能改进通常可归因于新处理器单线程性能的提升。然而，自二十一世纪第一个十年以来

![](img/060e94bd0995d0022741c9074160fafb_24_0.png)

图 1.12
自 1993 年以来 TOP500 中超级计算机性能的增长（以最大 LINPACK 性能为单位，单位为 GFlop/s）。

单线程 CPU 性能已停滞不前（例如，2004 年 Intel 取消了其最新的单核开发工作，转而采用多核设计）。因此，随后的性能改进主要可归因于并行性的大幅增加，这从核心总数中可见一斑：连接机 CM5/1024 仅包含 1024 个核心，而神威·太湖之光总共包含超过 1000 万个核心。

然而，不惜一切代价追求性能增长并非可持续的解决方案，因为超级计算机不仅昂贵，而且消耗大量电力；例如，神威·太湖之光的功耗超过 15 MW。因此，Green500 列表通过按所实现 LINPACK 性能的每瓦特浮点运算次数（Flop/s-per-Watt）对超级计算机性能进行排名，来考虑 HPC 系统的能效比。使用加速器架构（也称为异构计算）已成为实现最佳能效比的重要趋势。截至 2016 年 11 月，Green500 列表中前十名系统的大多数在每个节点内使用 CUDA 支持的 GPU 或 Xeon Phi 作为加速器。近未来可能出现的另一个趋势是新异构架构的使用增加。这种方法在同一芯片上集成不同类型的核心——神威·太湖之光节点中使用的 SW26010 芯片就是这种架构的一个示例。

编写可扩展到当前超级计算机上可用的大量核心的代码非常具有挑战性。目前 TOP500 排名中的系统通常包含多个层次的并行性。因此，代码通常需要使用多种语言的混合组合来编写（参见图 1.13）：



![](img/060e94bd0995d0022741c9074160fafb_25_0.png)

图 1.13 异构 HPC 系统及其相关并行编程语言示例。

- 节点级并行化：需要为分布式内存机器模型实现算法，例如使用 MPI（在第 9 章中详细学习）或 UPC++（在第 10 章中详细学习）。
- 节点内并行化：通常基于共享内存系统（多核 CPU）的语言，例如 C++ 多线程（在第 4 章中详细学习）或 OpenMP（在第 6 章中详细学习）。
- 加速器级并行化：将部分计算卸载到加速器，例如使用 CUDA 等语言的大规模并行 GPU（在第 7 章中详细学习）。

### 1.4 附加练习

- 1. 分析第 1.1 节中介绍的并行求和算法的加速比和效率，假设 n = 2048 个数字，每个 PE 可以在一毫秒内将两个数字相加，每个 PE 可以在 2 + m/1024 毫秒内将 m 个数字发送到另一个 PE。将 PE 数量从 1 变化到 1024，使用 2 的幂。
- 2. 考虑图 1.9 中介绍的并行前缀计算算法。描述该并行算法在共享内存机器上的一般工作方式，使用大小为 n = 2^k 的输入数组和 n/4 个核心。实现的加速比有多高？
- 3. 直方图的计算是图像处理中的常见操作。直方图仅计算给定图像中每个灰度值出现的次数。考虑一个大小为 n x n 的二维输入灰度图像 I。其直方图（初始化为全零）可以按以下方式顺序计算：

```
for (i=0; i<n; i++)
    for (j=0; j<n; j++)
        histogram[I[i,j]]++
```

讨论并行计算图像直方图的以下两种分区策略的优缺点：

- a. 直方图槽在处理器之间进行分区。
- b. 输入图像在处理器之间进行分区。

- 4. 另一个著名的 HPC 排名是 Graph500 项目。研究网站 www.graph500.org 并回答以下问题：

- a. 使用的基准是什么，性能如何衡量？
- b. 顶级系统的测量性能和规格是什么？
- c. 与前述 TOP500 项目相比，有哪些优缺点？

- 5. 在黑板上写下 1 到 1000 之间的所有质数。每一步，你可以擦除黑板上的两个数字（例如 x 和 y），并在擦除的两个数字的位置写上数字 x + y + x * y。重复此过程，直到只剩下一个数字（称为 Q）。在所有可能的数字组合中，Q 的最小值是多少？假设我们已经预先计算了 1 到 1000 之间的 n 个质数。此外，我们使用第三方库来处理任意长整数¹，因此不需要担心整数溢出问题。

- (i) 证明运算 x ○ y := x + y + x * y 具有交换律和结合律。
- (ii) 利用 (i) 的结果，如何高效地并行化此算法？
- (iii) 研究该算法在 p 个处理器上的运行时间。讨论结果。

## 2 理论背景

### 摘要

本书中并行编程教学与学习的方法基于实际示例。尽管如此，在开始实际编程之前，首先本章学习若干重要的理论概念非常重要。我们从 PRAM 模型开始，这是一种抽象的共享内存机器模型。它可以被视为一种理想化的计算模型，并经常用于设计并行算法。这些理论设计通常会对实际并行实现产生影响（例如，高效的 PRAM 算法通常也是 CUDA 线程块级别上最有效的算法）。我们从成本角度分析几种流行的 PRAM 算法，并研究一些成本最优 PRAM 算法的设计。随后，我们学习分布式内存系统和网络架构的一些典型拓扑。我们从图论概念（度、双切宽度和直径）来比较它们的特性。所使用的拓扑会影响处理器之间通信实现的效率，例如 MPI 中的集体通信操作。阿姆达尔定律和古斯塔夫森定律可以说是并行计算中两个最著名的定律。它们可以用于推导并行程序可实现加速比的上限。我们将这两个定律作为更一般的加速比公式的特例来研究。本章以 Foster 的并行算法设计方法论结束。它对于探索和比较分布式内存架构的可能并行化方法特别有用。

### 关键词

PRAM, 并行归约, 前缀扫描, 网络拓扑, 度, 直径, 双切宽度, 线性数组, 网格, 二叉树, 超立方体, 阿姆达尔定律, 古斯塔夫森定律, 强规模化, 弱规模化, 缩放加速比, 等效效率分析, Foster 方法论, 并行算法设计, 雅可比迭代

### 目录

| 节 | 页码 |
|---------|------|
| 2.1 PRAM | 22 |
| PRAM 变体 | 23 |
| PRAM 上的并行前缀计算 | 24 |
| PRAM 上的稀疏数组压缩 | 26 |
| 2.2 网络拓扑 | 27 |
| 2.3 阿姆达尔定律和古斯塔夫森定律 | 31 |
| 2.4 Foster 的并行算法设计方法论 | 37 |
| 2.5 附加练习 | 41 |
| 参考文献 | 45 |

![](img/060e94bd0995d0022741c9074160fafb_28_0.png)

图 2.1 PRAM 的重要特征：n 个处理器 P0, ..., Pn-1 连接到全局共享内存 M，任何内存位置都可以从任何处理器在常数时间内统一访问。处理器之间的通信可以通过读写全局可访问的共享内存来实现。

### 2.1 PRAM

与其在特定并行架构上实现（复杂的）算法，不如先退后一步，独立于特定架构或编程语言探索算法的可能来源和局限性。对于此类探索，使用理论计算模型是有益的。在此背景下，最流行的模型之一是并行随机访问机（PRAM）模型。PRAM 可以被视为一种理想化的共享内存架构，它不考虑真实计算机系统的许多特性，例如缓慢且不规则的内存访问时间、同步开销、缓存等。因此，在设计 PRAM 算法时，我们可以专注于最佳的并行算法设计，而不是如何避免某些特定的技术限制。最优 PRAM 算法的渐近运行时间通常可以作为实际机器上实现的下限。此外，我们通常可以将 PRAM 设计中使用的技术转移到实际的并行实现中。例如，大规模并行 CUDA 支持 GPU 上归并排序算法的首个实现 [6]，利用了 PRAM 上并行归并算法的关键洞察。

图 2.1 显示了 PRAM 的一些一般特征。它由 n 个相同的处理器 Pi（i = 0, ..., n - 1）组成，以锁步方式运行。在每个步骤中，每个处理器执行包含三个阶段的指令周期：

- 读取阶段：每个处理器可以同时从（不同的）共享内存单元读取单个数据项并将其存储在本地寄存器中。
- 计算阶段：每个处理器可以对其本地数据执行基本操作，随后将结果存储在寄存器中。
- 写入阶段：每个处理器可以同时将数据项写入共享内存单元，其中独占写入 PRAM 变体仅允许写入不同的单元，而并发写入 PRAM 变体还允许处理器写入同一位置（竞争条件）。

三阶段 PRAM 指令同步执行。应当注意，PRAM 中的通信需要通过读写共享内存来实现。这种内存可以以统一的方式访问；即，每个处理器都可以访问任何内存位置



![](img/060e94bd0995d0022741c9074160fafb_29_0.png)

图 2.2 PRAM 上从/到共享内存读/写的四种不同变体。

in unit (constant) time. This makes it more powerful than real shared memory machines in which accesses to (a large) shared memory is usually non-uniform and much slower compared to performing computation on registers. The PRAM can therefore be regarded as an idealized model of a shared memory machine; e.g. we cannot expect that a solution for a real parallel machine is more efficient than an optimal PRAM algorithm.

在单位（常数）时间内完成。这使其比真实的共享内存机器更强大，在真实机器中，对（大型）共享内存的访问通常是非统一的，并且比在寄存器上执行计算要慢得多。因此，PRAM 可以被视为共享内存机器的理想化模型；例如，我们不能期望真实并行机器的解决方案比最优 PRAM 算法更高效。

### PRAM VARIANTS

## PRAM 变体

You might already have noticed that conflicts can occur when processors read or write to the same shared memory cell during the same instruction cycle. In order to resolve such conflicts, several types of PRAM variants have been defined which differ in the way how data in shared memory can be read/written: only exclusively or also concurrently. Fig. 2.2 illustrates the four possible combinations: ER (exclusive read), CR (concurrent read), EW (exclusive write), and CW (concurrent write). We now describe the three most popular variants the EREW PRAM, the CREW PRAM, and the CRCW PRAM.

您可能已经注意到，当处理器在同一指令周期内读取或写入同一共享内存单元时，可能会发生冲突。为了解决此类冲突，已经定义了几种 PRAM 变体，它们在共享内存中的数据如何读/写方面有所不同：仅独占或也并发。图 2.2 说明了四种可能的组合：ER（独占读）、CR（并发读）、EW（独占写）和 CW（并发写）。我们现在描述三种最流行的变体：EREW PRAM、CREW PRAM 和 CRCW PRAM。

- Exclusive Read Exclusive Write (EREW): No two processors are allowed to read or write to the same shared memory cell during any cycle.

- 独占读独占写 (EREW)：在任何周期内，不允许两个处理器读取或写入同一共享内存单元。

- Concurrent Read Exclusive Write (CREW): Several processors may read data from the same shared memory cell simultaneously. Still, different processors are not allowed to write to the same shared memory cell.

- 并发读独占写 (CREW)：多个处理器可以同时从同一共享内存单元读取数据。但是，不同处理器不允许写入同一共享内存单元。

- Concurrent Read Concurrent Write (CRCW): Both simultaneous reads and writes to the same shared memory cell are allowed in this variant. In case of a simultaneous write (analogous to a race condition) we need to further specify which value will actually be stored. Four common approaches to deal with the situation where two (or more) processors attempt to write to the same memory location during the same clock cycle are:

- 并发读并发写 (CRCW)：在此变体中，允许对同一共享内存单元进行同时读取和写入。在发生同时写入（类似于竞态条件）的情况下，我们需要进一步指定哪个值将实际存储。处理两个（或多个）处理器在同一时钟周期内尝试写入同一内存位置的情况的四种常见方法是：
  - 1. Priority CW: Processors have been assigned distinct priorities and the one with the highest priority succeeds writing its value.
  - 1. 优先 CW：处理器被分配了不同的优先级，优先级最高的处理器成功写入其值。
  - 2. Arbitrary CW: A randomly chosen processor succeeds writing its value.
  - 2. 任意 CW：随机选择的处理器成功写入其值。
  - 3. Common CW: If the values are all equal, then this common value is written; otherwise, the memory location is unchanged.
  - 3. 共同 CW：如果所有值都相等，则写入此共同值；否则，内存位置保持不变。
  - 4. Combining CW: All values to be written are combined into a single value by means of an associative binary operations such as sum, product, minimum, or logical AND.
  - 4. 组合 CW：所有要写入的值通过结合二元运算（如求和、乘积、最小值或逻辑 AND）组合成一个单一值。

Obviously, the CRCW PRAM is the most powerful and the EREW PRAM the least powerful variant.

显然，CRCW PRAM 是最强大的变体，而 EREW PRAM 是最弱的变体。

We consider a uniform-access model, where every PRAM instruction cycle can be performed in constant time. A parallel reduction where n values stored in shared memory should be accumulated in a single value can be (somewhat unrealistically) performed with only a single instruction (i.e. in constant time O(1)) on a Combining CRCW PRAM using n processors. However, on a EREW or CREW PRAM this would require ⌈log(n)⌉ + 1 instructions. Furthermore, broadcasting a single value stored in a register of a single processor to all n processors requires only constant time (O(1)) on a CREW or CRCW PRAM while it requires logarithmic time (O(log(n))) on an EREW PRAM.

我们考虑统一访问模型，其中每个 PRAM 指令周期都可以在常数时间内完成。将存储在共享内存中的 n 个值累积为单个值的并行归约可以（有些不现实地）在 Combining CRCW PRAM 上使用 n 个处理器仅通过一条指令（即常数时间 O(1)）完成。但是，在 EREW 或 CREW PRAM 上这将需要 ⌈log(n)⌉ + 1 条指令。此外，将单个处理器寄存器中存储的单个值广播到所有 n 个处理器在 CREW 或 CRCW PRAM 上只需要常数时间（O(1)），而在 EREW PRAM 上则需要对数时间（O(log(n))）。

## PARALLEL PREFIX COMPUTATION ON A PRAM

## PRAM 上的并行前缀计算

We now want to design and analyze an algorithm for a PRAM with exclusive write access (i.e. an EREW or a CREW PRAM) for computing a prefix sum (or scan) of a given array of n numbers. Parallel prefix sums are an important building block with many applications. We already looked at it briefly in Section 1.2. A sequential algorithm consists of simple loop:

我们现在要为具有独占写访问权限的 PRAM（即 EREW 或 CREW PRAM）设计和分析一个算法，用于计算给定 n 个数字数组的前缀和（或扫描）。并行前缀和是具有许多应用的重要构建块。我们在 1.2 节中已简要介绍过。顺序算法由一个简单的循环组成：

```
for (i=1; i<n; i++) A[i] = A[i] + A[i-1];
```

The corresponding computational complexity of this problem is obviously linear or O(n) when expressed in terms of asymptotic notation. Our goal is to design a cost-optimal PRAM algorithm for prefix summation; i.e., an algorithm where the cost C(n) = T(n, p) x p is linear in n. T(n, p) denotes the time required for n input numbers and p processors.

以渐近表示法表示，此问题的相应计算复杂度显然是线性的或 O(n)。我们的目标是设计一个成本最优的 PRAM 算法用于前缀求和；即，成本 C(n) = T(n, p) × p 与 n 成线性的算法。T(n, p) 表示 n 个输入数字和 p 个处理器所需的时间。

Our first approach uses p = n processors and is based on a recursive doubling technique as illustrated in Fig. 2.3. From the pseudo-code given in Listing 2.1, we can easily see that ⌈log2(n)⌉ iterations are required. This leads to a cost of C(n) = T(n, p) x p = O(log(n)) x O(n x log(n)).

我们的第一种方法使用 p = n 个处理器，并基于递归倍增技术，如图 2.3 所示。从清单 2.1 给出的伪代码中，我们可以轻松看出需要 ⌈log2(n)⌉ 次迭代。这导致成本 C(n) = T(n, p) × p = O(log(n)) × O(n × log(n))。

```
for { j=0; j<n; j++} do.in.parallel {
   reg.j = A[j];
}
// sequential outer loop
for (i=0; i<ceil(log(n)); i++) do
   // parallel inner loop performed by Processor j
   for { j=pow(2,i); j<n; j += pow(2,i)} do.in.parallel {
      reg.j = A[j-pow(2,i)]; // perform computation
      A[j] = reg.j; // write result to shared memory
   }
```

Listing 2.1: Parallel prefix summation of an array A of size n stored in shared memory on an EREW PRAM with n processors.

清单 2.1：在具有 n 个处理器的 EREW PRAM 的共享内存中，对大小为 n 的数组 A 进行并行前缀求和。

![](img/060e94bd0995d0022741c9074160fafb_31_0.png)

FIGURE 2.3
Parallel prefix summation of an array A of size 8 on a PRAM with eight processors in three iteration steps based on recursive doubling.

图 2.3
基于递归倍增，在具有八个处理器的 PRAM 上，在三个迭代步骤中对大小为 8 的数组 A 进行并行前缀求和。

Our first approach is therefore not cost-optimal. How can we improve it? In order to reduce the cost from log-linear to linear, we either need to (asymptotically) lower the runtime or the number of processors. Since reducing the former is difficult, we simply reduce the number of utilized processors from \(p = n\) to \(p = \frac{n}{\log_2(n)}\). With this reduced number of processors we now design a PRAM algorithm with logarithmic number of steps in three stages as follows:

因此，我们的第一种方法不是成本最优的。我们如何改进它？为了将成本从对数线性降低到线性，我们需要（渐近地）降低运行时间或处理器数量。由于降低前者很困难，我们只需将使用的处理器数量从 \(p = n\) 减少到 \(p = \frac{n}{\log_2(n)}\)。使用此减少的处理器数量，我们现在按以下三个阶段设计一个具有对数步骤数的 PRAM 算法：

- 1. Partition the \(n\) input values into chunks of size \(\log_2(n)\). Each processor computes local prefix sums of the values in one chunk in parallel (takes time \(\mathcal{O}(\log n)\)).
- 1. 将 \(n\) 个输入值分区为大小为 \(\log_2(n)\) 的块。每个处理器并行计算一个块中值的局部前缀和（耗时 \(\mathcal{O}(\log n)\)）。
- 2. Perform the old non-cost-optimal prefix sum algorithm on the \(\frac{n}{\log_2(n)}\) partial results (takes time \(\mathcal{O}(\log(n/\log n))\)).
- 2. 在 \(\frac{n}{\log_2(n)}\) 个部分结果上执行旧的非成本最优前缀和算法（耗时 \(\mathcal{O}(\log(n/\log n))\)）。
- 3. Each processor adds the value computed in Stage 2 by its left neighbor to all values of its chunk (takes time \(\mathcal{O}(\log(n))\)).
- 3. 每个处理器将其左邻在第 2 阶段计算的值添加到其块中的所有值（耗时 \(\mathcal{O}(\log(n))\)）。

This approach has actually already been discussed in Section 1.2 and is illustrated in Fig. 1.9. We further provide the algorithmic details in Listing 2.2. For the sake of simplicity we assume in Listing 2.2 that \(n\) is a power of 2 (\(n = 2^k\)) and therefore \(p = \frac{n}{k}\). We have further removed the explicit copying to local registers (as in Listing 2.1), which we now implicitly assume in each step. Since each of the three registers in Listing 2.2 can be performed in logarithmic time, our second approach leads to a cost of \(C(n) = T(n, p) \times p = \mathcal{O}(\log(n)) \times \mathcal{O}(\frac{n}{\log n}) = \mathcal{O}(n)\), which is cost-optimal.

此方法实际上已在 1.2 节中讨论过，并在图 1.9 中说明。我们在清单 2.2 中进一步提供了算法细节。为简单起见，我们在清单 2.2 中假设 \(n\) 是 2 的幂（\(n = 2^k\)），因此 \(p = \frac{n}{k}\)。我们还删除了显式复制到本地寄存器（如清单 2.1 中所示），现在我们在每个步骤中隐式假设这一点。由于清单 2.2 中的每个寄存器都可以在对数时间内完成，我们的第二种方法导致成本 \(C(n) = T(n, p) \times p = \mathcal{O}(\log(n)) \times \mathcal{O}(\frac{n}{\log n}) = \mathcal{O}(n)\)，这是成本最优的。

```
1 //Stage 1: each Processor i computes a local
2 //prefix sum of a subarray of size n/p = log(n) = k
3 for (i=0; i<n; i+= n/p) do.in.parallel
4     for (j=1; j<k; j++)
5         A[i+j] = A[i+j] + A[i+j-1];
//Stage 2: Prefix sum computation using only the rightmost value
// of each subarray which takes O(log(n/k)) steps
for (i=0; i<log(n/k); i++) {
    for (j = pow(2,i); j<n/k; j += pow(2,i)) do.in.parallel
        A[j][k-1] = A[(j-pow(2,i))][k-1];
}
//Step 3: each Processor i adds the value computed in Step 2 by
//Processor i-1 to each subarray element except for the last one
for (i=1; i<n/k; i++) do.in.parallel
    for (j=0; j<k-1; j++)
        A[i][j] = A[i][j] + A[i-1][k-1];
```

Listing 2.2: Parallel prefix summation of an array A of size n on an EREW PRAM. The number of processors is n/k and we assume that n is a power of 2 (2^k).

清单 2.2：在 EREW PRAM 上对大小为 n 的数组 A 进行并行前缀求和。处理器数量为 n/k，我们假设 n 是 2 的幂（2^k）。

## SPARSE ARRAY COMPACTION ON A PRAM

## PRAM 上的稀疏数组压缩

Parallel prefix computations can be used as a primitive for the efficient implementation of a variety of applications. We are discussing one such example now: array compaction. Assume you have a one-dimensional array A where the majority of entries are zero. In this case we can represent the array in a more memory-efficient way by only storing the values of the non-zero entries (in an array V) and their corresponding coordinates (in an array C). An example is shown in Fig. 2.4.

并行前缀计算可用作高效实现各种应用的原语。我们现在讨论其中一个示例：数组压缩。假设您有一个一维数组 A，其中大多数条目为零。在这种情况下，我们可以通过仅存储非零条目的值（在数组 V 中）及其对应的坐标（在数组 C 中）以更内存高效的方式表示数组。图 2.4 显示了一个示例。

A sequential algorithm can simply iterate over the elements of A from left to right and incrementally build V and C in time linear in n. We can now build a cost-optimal PRAM algorithm using p = n/log(n) processors by using our parallel prefix approach as follows:

顺序算法可以简单地从左到右遍历 A 的元素，并在线性时间内逐步构建 V 和 C。我们现在可以使用 p = n/log(n) 个处理器，通过我们的并行前缀方法构建一个成本最优的 PRAM 算法，具体如下：

- 1. We generate a temporary array (tmp) with tmp[i] = 1 if A[i] != 0 and tmp[i] = 0 otherwise. We then perform a parallel prefix summation on tmp. For each non-zero element of A, the respective value stored in tmp now contains the destination address for that element in V.
- 1. 我们生成一个临时数组（tmp），如果 A[i] != 0 则 tmp[i] = 1，否则 tmp[i] = 0。然后我们对 tmp 执行并行前缀求和。对于 A 中的每个非零元素，tmp 中存储的相应值现在包含该元素在 V 中的目标地址。
- 2. We write the non-zero elements of A to V using the addresses generated by the parallel prefix summation. The respective coordinates can be written to C in a similar way.
- 2. 我们使用并行前缀求和生成的地址将 A 的非零元素写入 V。相应的坐标可以以类似的方式写入 C。

Fig. 2.5 illustrates this process for creating V using an example. Again, using p = n/log(n) processors each step be accomplished in logarithmic time leading to a cost-optimal solution: C(n, T) = T(n, p) x p = θ(log(n)) x θ(n/log(n)) = θ(n).

图 2.5 通过示例说明了创建 V 的此过程。同样，使用 p = n/log(n) 个处理器，每个步骤都可以在对数时间内完成，从而得到一个成本最优的解决方案：C(n, T) = T(n, p) × p = θ(log(n)) × θ(n/log(n)) = θ(n)。

In summary, we can conclude that the PRAM can be used as a theoretical model to explore potential sources of parallelism for a variety of algorithms and compare their efficiency. Many of the techniques explored on the PRAM have also high relevance for practical implementations. For example, Satish et al. [6] have followed prior work on merging pairs of sorted sequences in parallel for the PRAM model for designing an efficient merge-sort implementation for massively parallel GPUs using CUDA. We have also included the merging of sorted sequences on a PRAM as an exercise in Section 2.5. Furthermore, a vast amount of various PRAM algorithms can be found in literature; see e.g. in [5]. Besides the PRAM many other models for parallel computations have been proposed, such as the BSP (Bulk-Synchronous Parallel) model [7].

总结，我们可以得出结论：PRAM 可以用作理论模型，以探索各种算法的潜在并行性来源并比较其效率。在 PRAM 上探索的许多技术对实际实现也具有高度相关性。例如，Satish 等人 [6] 遵循了针对 PRAM 模型并行合并排序序列对的先前工作，为使用 CUDA 为大规模并行 GPU 设计高效的归并排序实现。我们还在 2.5 节中将 PRAM 上排序序列的合并作为练习包含在内。此外，文献中可以找到大量各种 PRAM 算法；例如，参见 [5]。除了 PRAM，还提出了许多其他并行计算模型，例如 BSP（批量同步并行）模型 [7]。





![](img/060e94bd0995d0022741c9074160fafb_33_0.png)

**图 2.4**
将大小为 16 的稀疏数组 A 压缩为两个较小的数组：V（值）和 C（坐标）的示例。

![](img/060e94bd0995d0022741c9074160fafb_33_1.png)

**图 2.5**
在具有四个处理器的 PRAM 上，将大小为 16 的稀疏数组 A 的值压缩到数组 V 中的示例。

### 2.2 网络拓扑

互连网络是并行计算机系统的重要架构因素。两种主要的网络类型是_共享_和_交换_。共享网络的一个突出示例是总线（如传统以太网），它一次最多只能通信一个消息。与交换网络相比，这通常限制了其可扩展性，交换网络能够在不同节点对之间同时传输多个消息。因此，高性能分布式内存架构中的互连网络通常实现为交换网络，允许处理器之间进行快速点对点通信。特定的_网络拓扑_是确定并行计算机架构可扩展性和性能的关键因素。

我们将研究一些典型的交换网络拓扑，并从图论概念的角度比较它们的特性。我们将网络表示为一个连通图，其顶点代表节点（这些可能是交换机或处理器），边代表通信链路。它们可以分为_直接_和_间接_网络。在直接网络中，所有节点都连接有处理器，即处理器之间存在直接连接。另一方面，间接网络还包含仅用于路由的中间节点。

我们将使用以下三个特性来比较不同网络拓扑的特性：

- **度：** 网络的_度_（deg）是任何节点的最大邻居数。

- **直径：** 网络的_直径_（diam）是任意两节点之间所有最短路径中最长路径的长度。

![](img/060e94bd0995d0022741c9074160fafb_34_0.png)

**图 2.6** (A) 具有八个节点的线性数组 L8：每个节点最多有两个邻居，即 deg(L8) = 2。(B) 最长距离在 P0 和 P7 之间，导致直径为 7。(C) 移除 P3 和 P4 之间的链路将 L8 断开为两个大小相等的半部，即 bw(L8) = 1。

- **双切宽度：** 网络的双切宽度（bw）是将网络断开为两个大小相等的半部所需移除的最小边数（或链路数）。在节点数为奇数的情况下，一个半部可以多包含一个节点。

互连网络的设计通常是在许多*矛盾要求*之间进行权衡。使用我们刚刚定义的三个特性，我们可以制定以下三个理想属性。

- **常度：** 网络的度应该是常数；即，它应该与网络大小无关。此属性将允许网络扩展到大量节点，而无需添加过多的连接。

- **低直径：** 为了支持任意两处理器之间的高效通信，直径应尽可能小。

- **高双切宽度：** 双切宽度识别网络的潜在瓶颈，并影响其内部带宽。低双切宽度会减慢许多集体通信操作，从而严重限制应用程序的性能。然而，实现高双切宽度可能需要非恒定的网络度。

我们考虑的第一个拓扑是具有 n 个节点 P0, ..., Pn-1 的**线性数组**，记为 Ln。节点 Pi（0 < i < n - 1）连接到其左邻居 Pi-1 和右邻居 Pi+1，因此度为 2；即 deg(Ln) = 2。任意两节点之间的最长距离在最左节点 P0 和最右节点 Pn-1 之间。它们之间通信的数据需要遍历 n - 1 个链路，因此 diam(Ln) = n - 1。最后，双切宽度为 1（bw(Ln) = 1），因为只需移除 P(n/2 - 1) 和 P(n/2) 之间的链路即可将 Ln 分割为两个不连通的半部。图 2.6 以 L8 为例进行说明。

通过增加线性数组的维度，可以在保持常度的同时改善双切宽度和直径。在**二维网格**中，n 个节点排列在大小为 n = k x k 的（通常为正方形）网格中，记为 $M_{k,k}$。为简化起见，我们进一步假设 k 为偶数。我们在图 2.7 中说明了 k = 4 时的这种拓扑。可以看出，每个节点连接到

![](img/060e94bd0995d0022741c9074160fafb_35_0.png)

**图 2.7**
大小为 4 x 4 的二维网格（$M_{4,4}$）。每个节点最多有四个邻居，即 deg($M_{4,4}$) = 4。最长距离例如在 $P_{0,0}$ 和 $P_{3,3}$ 之间，导致直径为 6。移除节点第二列和第三列之间（或第二行和第三行之间）的所有链路将 $M_{4,4}$ 断开为两个大小相等的半部，即 bw($M_{4,4}$) = 4。

最多四个其他节点；即 deg($M_{k,k}$) = 4。因此，度与实际网格大小无关——这是我们制定的理想网络属性之一。一对节点之间的最长距离发生在从左上角到右下角或从右上角到左下角节点之间。这需要遍历 2(k - 1) 条边，导致 diam($M_{k,k}$) = 2(k - 1) = 2($\sqrt{n}$ - 1)——与线性数组相比有显著改进。为了将 $M_{k,k}$ 分割为两个大小相等的不连通半部，我们需要移除至少 k 条边；例如，连接两行中间行的所有边或连接两列中间列的所有边。因此，bw($M_{k,k}$) = k = $\sqrt{n}$，这远大于线性数组的双切宽度。

网格的一个常用扩展是环形网。例如，2D 环形网 $T_{k,k}$ 通过添加环绕边来扩展 $M_{k,k}$，以直接连接每行的左节点和每行的右节点，以及每列的底部节点和每列的顶部节点。与相同大小的 2D 网格相比，这将直径和双切宽度降低 2 倍，同时将度保持在 4。3D 网格 $M_{k,k,k}$ 在 2D 网格的基础上增加另一个维度。它的度为 6，直径为 3(k - 1) = 3($\sqrt[3]{n}$ - 1)，双切宽度为 $k^2 = n^{2/3}$。3D 环形网以类似于 2D 情况的方式进一步扩展 3D 网格。3D 环形网具有许多理想特性，例如常度、相对较低的直径和相对较高的双切宽度。因此，它已被用作许多 Top500 超级计算机中的互连网络，包括 IBM 的 Blue Gene/L 和 Blue Gene/P，以及 Cray XT3。

如果我们想进一步降低网络直径，可以使用基于树的结构。例如，在深度为 d 的二叉树中，记为 $BT_d$，n = 2^d - 1 个节点按深度为 d 的完全二叉树排列，如图 2.8 所示（d = 3）。每个节点（根节点和叶节点除外）连接到其父节点和两个子节点，导致度为 3；即 deg($BT_d$) = 3。$BT_d$ 中的最长距离发生在从树左半部的叶节点到右半部的叶节点之间，这需要先向上到根节点（d - 1 个链路），然后再向下（d - 1 个链路）；即 diam($BT_d$) = 2(d - 1) = 2$\log_2(n + 1)$。因此，度是常数，直径较低（关于节点数的对数）——这是两个理想属性。然而，二叉树的缺点是

![](img/060e94bd0995d0022741c9074160fafb_36_0.png)

**图 2.8**
深度为 3 的二叉树（BT3）。每个节点最多有三个邻居；即 deg(BT3) = 3。最长距离例如在 P3 和 P6 之间，导致直径为 4。移除与根相邻的单个链路将树断开为两个（几乎）大小相等的半部；即 bw(BT3) = 1。

拓扑的缺点是其极低的双切宽度：只需移除与根相关的单个链路，就可以将网络分割为两个不连通的组件，节点数不同；即 bw($BT_d$) = 1。这一缺点在胖树网络拓扑中得到了解决，方法是在层次结构顶部附近引入更多链路；即，这些链路比层次结构更下方的链路更“粗”，从而改善双切宽度。胖树的一种变体是超树网络，将在第 2.5 节的练习中讨论。胖树互连网络被用于许多超级计算机，包括天河二号和地球模拟器。

维度为 d（d >= 1）的超立方体网络，记为 Qd，可以表示为一个具有 n = 2^d 个节点的图，每个顶点标记为不同的长度为 d 的比特串。此外，当且仅当关联的比特串在恰好一个比特上不同时，两个顶点才相连。图 2.9 以 Q4 为例。显然，每个节点恰好连接到 d 个其他节点，因为关联比特串中的 d 个比特都可以翻转；即 deg(Qd) = d = $\log_2(n)$。两个节点之间的最长距离发生在两个关联比特串在每个位置上都不同时（即汉明距离为 d 的两个比特串）。在这种情况下，需要 d 次比特翻转才能将一个比特串转换为另一个，这对应于在网络中遍历 d 个链路；因此 diam(Qd) = d = $\log_2(n)$。移除所有以标签 0 开头的节点和所有以标签 1 开头的节点之间的链路，将 Qd 断开为两个大小相等的半部。由于每个标记为 $0x_1...x_{n-1}$ 的节点恰好连接到一个以标签 1 开头的其他节点（$1x_1...x_{n-1}$），因此 bw(Qd) = $2^{d-1}$ = n/2。总体而言，超立方体在我们迄今研究的网络中具有最高的双切宽度（关于节点数呈线性）。此外，直径非常低（关于节点数呈对数）。其缺点是非恒定度。每个节点所需的链路数是网络大小的（对数）函数，这使得难以扩展到大量节点。因此，超立方体拓扑已被用于一些早期的消息传递机器，但未出现在当前的最先进的超级计算机中。

我们在表 2.1 中使用渐近符号总结了所讨论网络拓扑的特性，以节点数为准。除了这些拓扑之外，还有许多其他拓扑，其中一些将在第 2.5 节的练习中讨论。此外，还可以使用其他特性和属性来描述网络拓扑，例如最大边（链路）长度、节点间平均距离或容错能力。总之，互连网络的设计通常是一个



![](img/060e94bd0995d0022741c9074160fafb_37_0.png)

**FIGURE 2.9**
A 4-dimensional hypercube ($Q_4$). Each node has exactly four neighbors; i.e. deg($Q_4$) = 4. The longest distance is, for example, between the node labeled 0000 and the one labeled 1111, leading to a diameter of 4. Removing all links between the nodes starting with label 0 and all nodes starting with 1 disconnects $H_4$ into two equal-sized halves; i.e. bw($Q_4$) = 8.

| 拓扑 | 度 | 直径 | 双切宽度 |
| :--- | :--- | :--- | :--- |
| Linear Array | $\mathcal{O}(1)$ | $\mathcal{O}(n)$ | $\mathcal{O}(1)$ |
| 2D Mesh/Torus | $\mathcal{O}(1)$ | $\mathcal{O}(\sqrt{n})$ | $\mathcal{O}(\sqrt{n})$ |
| 3D Mesh/Torus | $\mathcal{O}(1)$ | $\mathcal{O}(\sqrt[3]{n})$ | $\mathcal{O}(n^{2/3})$ |
| Binary Tree | $\mathcal{O}(1)$ | $\mathcal{O}(\log(n))$ | $\mathcal{O}(1)$ |
| Hypercube | $\mathcal{O}(\log(n))$ | $\mathcal{O}(\log(n))$ | $\mathcal{O}(n)$ |

trade-off between various contradictory requirements (such as a high bisection width and a constant degree). Thus, there is no single ideal network topology but the different topologies have their advantages and disadvantages.

### 2.3 阿姆达尔定律与古斯塔夫森定律

We will now learn about a theoretical method to derive an upper bound on the achievable speedup when parallelizing a given sequential program. It can be used in advance to any actual parallelization in order to analyze whether the effort might be worth it. The method requires that the execution time of the program could be split into two parts:

- $T_{ser}$: the part of the program that does not benefit from parallelization (think of this part as either being inherently sequential or as the part has not been parallelized).
- $T_{par}$: the part of the program that can benefit from parallelization.

The runtime of the sequential program $T(1)$ running on a single processor is simply the sum of these two parts:

```
$T(1) = T_{ser} + T_{par} .$ (2.1)
```

We further assume that the best possible speedup we can achieve is linear (i.e., super-linear speedups that might occur in practice for example due to caching effects are not considered by this method). Thus, the parallelizable fraction can run $p$ times faster on $p$ processors in the best case while the serial fraction remains unchanged. This leads to the lower bound for the runtime on $p$ processors $T(p)$:

```
$T(p) \ge T_{ser} + \frac{T_{par}}{p} .$ (2.2)
```

By dividing $T(1)$ by $T(p)$ this then results in an upper bound for the achievable speedup $S(p)$ using $p$ processors:

```
$S(p) = \frac{T(1)}{T(p)} \le \frac{T_{ser} + T_{par}}{T_{ser} + \frac{T_{par}}{p}} .$ (2.3)
```

Instead of using the absolute runtimes ($T_{ser}$ and $T_{par}$), we will now use their fraction. Let $f$ denote the fraction of $T_{ser}$ relative to $T_1$; i.e. $T_{ser} = f \cdot T(1)$. Then $1 - f$ is the fraction of $T_{par}$ relative to $T_1$; i.e. $T_{par} = (1 - f) \cdot T(1)$. Obviously, $f$ is a number between 0 and 1 ($0 \le f \le 1$).

```
$T_{ser} = f \cdot T(1) \text{ and } T_{par} = (1 - f) \cdot T(1) \quad (0 \le f \le 1)$
```

Substituting this into Eq. (2.3) results in an upper bound for the speedup that only depends on $f$ and $p$:

```
$S(p) = \frac{T(1)}{T(p)} \le \frac{T_{ser} + T_{par}}{T_{ser} + \frac{T_{par}}{p}} = \frac{f \cdot T(1) + (1 - f) \cdot T(1)}{f \cdot T(1) + \frac{(1 - f)T(1)}{p}} = \frac{f + (1 - f)}{f + \frac{(1 - f)}{p}} = \frac{1}{f + \frac{(1 - f)}{p}} .$ (2.4)
```

Eq. (2.4) is known as Amdahl's law [1]. By knowing $f$, we can use it to predict the theoretically achievable speedup when using multiple processors. This situation is further illustrated in Fig. 2.10. Here are two typical examples of applying Amdahl's law:

- **Example 1:** 95% of a program's execution time occurs inside a loop that we want to parallelize. What is the maximum speedup we can expect from a parallel version of our program executed on six processors?

```
$S(6) \le \frac{1}{0.05 + \frac{(0.95)}{6}} = 4.8$
```

![](img/060e94bd0995d0022741c9074160fafb_39_0.png)

FIGURE 2.10 Illustration of Amdahl's law for establishing an upper bound for the speedup with constant problem size.

- Example 2: 10% of a program's execution time is spent within inherently sequential code. What is the limit to the speedup achievable by a parallel version of the program?

```
S(\infty) \le \lim_{p \to \infty} \frac{1}{0.1 + \frac{(0.9)}{p}} = 10
```

A well-known limitation of Amdahl's law is that it only applies in situations where the problem size is constant and the number of processors varies (strong scalability– a concept we already discussed in Section 1.1). However, when using more processors, we may also use larger problem sizes (similar to the concept of weak scalability– also discussed in Section 1.1). In this case the time spent in the parallelizable part ($T_{par}$) may grow faster in comparison to the non-parallelized part $T_{ser}$. In order to also incorporate such scenarios in the calculation of the achievable speedup (also called scaled speedup), we now derive a more general law which allows for scaling of these two parts with respect to the problem complexity:

- $\alpha$: scaling function of the part of the program that does not benefit from parallelization with respect to the complexity of the problem size.
- $\beta$: scaling function of the part of the program that benefits from parallelization with respect to the complexity of the problem size.

Using these two scaling functions, we decompose the sequential runtime under consideration of scaling over the problem size complexity:

```
$T_{alg}(1) = \alpha \cdot T_{ser} + \beta \cdot T_{par} = \alpha \cdot f \cdot T(1) + \beta \cdot (1 - f) \cdot T(1) . \quad (2.5)$
```

By dividing $T_{\alpha\beta}(1)$ by $T_{\alpha\beta}(p)$ this then results in a **scaled upper bound** for the achievable speedup $S_{\alpha\beta}(p)$ using $p$ processors:

$S_{\alpha\beta}(p) = \frac{T_{\alpha\beta}(1)}{T_{\alpha\beta}(p)} \le \frac{\alpha \cdot f \cdot T(1) + \beta \cdot (1-f) \cdot T(1)}{\alpha \cdot f \cdot T(1) + \frac{\beta(1-f) \cdot T(1)}{p}} = \frac{\alpha \cdot f + \beta \cdot (1-f)}{\alpha \cdot f + \frac{\beta(1-f)}{p}}$. (2.6)

Since we are mainly interested in the ratio of the two problem size scaling functions, we define:

- $\gamma = \frac{\beta}{\alpha}$: ratio of the problem complexity scaling between the parallelizable part and the non-parallelizable part.

We now reformulate Eq. (2.6) in terms of $\gamma$:

$S_{\gamma}(p) \le \frac{f + \gamma \cdot (1-f)}{f + \frac{\gamma(1-f)}{p}}$. (2.7)

By using different functions for $\gamma$ in terms of the number of $p$ yields the following special cases:

- 1. $\gamma = 1$ (i.e. $\alpha = \beta$): The ratio is constant and thus this special case is exactly **Amdahl's law** (see Eq. (2.4)).
- 2. $\gamma = p$ (e.g. $\alpha = 1; \beta = p$): The parallelizable grows linear in $p$ while the non-parallelizable part remains constant. This special case is known as **Gustafson's law** [4] and is shown here:

$S(p) \le f + p \cdot (1-f) = p + f \cdot (1-p)$. (2.8)

- 3. $\gamma$ is any other function depending on $p$.

Gustafson's law is further illustrated in Fig. 2.11. By knowing $f$, we can use it to predict the theoretically achievable speedup using multiple processors when the parallelizable part scales linearly with the problem size while the serial part remains constant.

Here are two typical examples for applying our derived generalized scaling law.

- **Example 1:** Suppose we have a parallel program that is 15% serial and 85% linearly parallelizable for a given problem size. Assume that the (absolute) serial time does not grow as the problem size is scaled.

  - (i) How much speedup can we achieve if we use 50 processors without scaling the problem?

  $S_{\gamma=1}(50) \le \frac{f + \gamma \cdot (1-f)}{f + \frac{\gamma(1-f)}{p}} = \frac{1}{0.15 + \frac{0.85}{50}} = 5.99$

  - (ii) Suppose we scale up the problem size by a factor of 100. How much speedup could we achieve with 50 processors?

  $S_{\gamma=100}(50) \le \frac{f + \gamma \cdot (1-f)}{f + \frac{\gamma(1-f)}{p}} = \frac{0.15 + 100 \cdot 0.85}{0.15 + \frac{100 \cdot 0.85}{50}} = 46.03$





![](img/060e94bd0995d0022741c9074160fafb_41_0.png)

**图 2.11** Gustafson 定律的示意图，用于确定缩放加速比的上界。

- **示例 2：** 假设你想要编写一个程序，该程序应在 128 个处理器上实现 100 的加速比。

(i) 在强可扩展性假设下，要实现该加速比，程序的最大串行分数是多少？
我们从 Amdahl 定律入手，然后按如下方式隔离 _f_：

```
100 = \frac{1}{f + \frac{(1-f)}{128}} = \frac{128}{128 \cdot f + 1 - f} = \frac{128}{127 \cdot f + 1} \implies f = \frac{0.28}{127} = 0.0022 .
```

因此，在强缩放场景中，你的程序只有不到 1% 可以是串行的！

(ii) 在弱可扩展性假设下（比率 \(\gamma\) 线性缩放），要实现该加速比，程序的最大串行分数是多少？
我们现在从 Gustafson 定律入手，然后按如下方式隔离 _f_：

```
100 = 128 + f \cdot (1 - 128) = 128 - 127 \cdot f \implies f = \frac{28}{127} = 0.22 .
```

因此，在此弱缩放场景中，可以是串行的比例要高得多！

最后，我们分析不同 _f_ 值下，缩放加速比的上界 \(S_p(\gamma)\) 如何随 _p_ 和 \(\gamma\) 变化。由于 \(\gamma = 1\) 对应 Amdahl 定律，\(\gamma = p\) 对应 Gustafson 定律，我们选择合适的参数化 \(\gamma(p, \delta) = p^\delta\) 来建模 \(\gamma\) 对 _p_ 程度的依赖。现在选择 \(\delta = 0\) 对应 \(\gamma = 1\)，\(\delta = 1\) 对应 \(\gamma = p\)。缩放加速比的结果表达式为

![](img/060e94bd0995d0022741c9074160fafb_42_0.png)

![](img/060e94bd0995d0022741c9074160fafb_42_1.png)

**图 2.12** 参数化为 $\gamma = p^\delta$ 的缩放加速比 $S_\gamma(p)$ 的函数依赖关系。参数 $\delta$ 从区间 $[0, 1]$ 中采样，其中 $\delta = 0$ 对应 Amdahl 定律，$\delta = 1$ 对应 Gustafson 定律。串行分数固定为 $f = 0.1$（上图）和 $f = 0.5$（下图）。显然，$f$ 值越小，可扩展性越好。

及效率如下所示：

```
$$S_{\gamma=p^\delta}(p) = \frac{f + (1-f) \cdot p^\delta}{f + (1-f) \cdot p^{\delta-1}} \, , \quad E_{\gamma=p^\delta}(p) = \frac{f + (1-f) \cdot p^\delta}{p \cdot f + (1-f) \cdot p^\delta} \, .$$ (2.9)
```

如我们所见，对于 \(\delta \le 0\) 的情况，缩放加速比要么受 1 限制，要么受 1/f 限制，因为

```
$$\lim_{p \to \infty} \left. \frac{f + (1-f) \cdot p^\delta}{f + (1-f) \cdot p^{\delta-1}} \right|_{\delta=0} = \frac{f}{f} \quad \text{and} \quad \lim_{p \to \infty} \left. \frac{f + (1-f) \cdot p^\delta}{p \cdot f + (1-f) \cdot p^{\delta-1}} \right|_{\delta=0} = \frac{1}{f} \, .$$ (2.10)
```

相比之下，对于任何 \(\delta > 0\)，$S_{\gamma=p^\delta}(p)$ 都是无界的，也就是说，只要输入缩放函数 \(\gamma(p)\) 对 \(p\) 具有单调依赖，我们通过增加处理单元的数量就可以产生几乎任意的加速比。图 2.12 说明了不同串行分数 \(f = 0.1\) 和 \(f = 0.5\) 的上述行为。此外，在 Gustafson 情况下（\(\delta = 1\)），当 \(p \to \infty\) 时，**并行效率** \(E_{\gamma=p^\delta}(p)\) 趋向于 \((1-f)\)；而对于 Amdahl 定律（\(\delta = 0\)），它会完全消失，如图 2.13 所示。一般来说，人们可能会对所使用的处理单元数量 \(p\) 对效率函数其余参数（在本例中为 \(\gamma\) 或 \(\delta\)）的依赖关系感兴趣。具体来说，如何为具有已知时间复杂度的给定算法选择合适的缩放方案，以便在增加 \(p\) 值的同时保持高并行效率，这一点非常重要。能够保证恒定效率的参数（在本例中为 \(p\) 和 \(\delta\)）的线性参数化称为**等效率线**。从数学上讲，我们感兴趣的是所有产生相同效率的元组 \((p, \delta)\)。不幸的是，在一般情况下，计算解析解并不直接。可以通过局部应用隐函数定理来获得数值解。图 2.13 显示了相应的

![](img/060e94bd0995d0022741c9074160fafb_43_0.png)

**图 2.13** 参数化为 \(\gamma = p^\delta\) 的缩放效率 \(E_{\gamma=p^\delta}(p) = S_\gamma(p)/p\) 的函数依赖关系。参数 \(\delta\) 从区间 [0, 1] 中采样，其中 \(\delta = 0\) 对应 Amdahl 定律，\(\delta = 1\) 对应 Gustafson 定律。\(p-\delta\) 平面中的六条曲线是 \(E_{\gamma=p^\delta}(p)\) 的投影等效率线。显然，当增加处理单元数量 \(p\) 时，为了保持效率，我们必须显著提高缩放比率 \(\gamma = p^\delta\) 的函数依赖程度 \(\delta\)。

我们广义缩放定律的图中 \(p-\delta\) 平面上的等效率线。显然，对于 \(p\) 的增加值，我们总是需要增加参数 \(\delta\) 以保持并行化效率。通俗地说，如果我们想在使用更多处理单元的同时保持相同的效率，问题的可并行部分必须增长。

Amdahl 定律和 Gustafson 定律都忽略了通信对程序运行时间的影响。感兴趣的读者可以参考 Grama 等人 [3]，该文提出了一种更通用的等效率分析模型。我们在第 2.5 节中包含了一个练习，要求你计算给定并行系统（Jacobi 迭代）的等效率函数（即保持效率不变的问题规模缩放），同时考虑计算时间和通信时间。

### 2.4 福斯特的并行算法设计方法论

假设你得到了一个有趣的问题或一个需要并行化的串行程序。这是一项具有挑战性的任务，因为没有单一的已知配方可以将任何问题或串行程序转换为高效的并行程序。更糟糕的是，通常存在多种不同的可能并行解决方案。为了解决并行化问题，我们已经在第 1.2 节中讨论了几条准则，在设计并行解决方案时可以考虑这些准则：

- 分区
- 通信

![](img/060e94bd0995d0022741c9074160fafb_44_0.png)

**图 2.14** 福斯特并行算法设计方法论的示意图。(i) 首先将给定问题分区为大量小任务。(ii) 然后通过链接相应任务来指定任务之间的通信。(iii) 将小任务聚合为大任务。在此情况下，同一列中的所有任务被合并，从而减少了与左右邻居的通信开销。(iv) 最后，将任务映射到处理器上以减少总执行时间。在此示例中，六个任务被映射到三个处理器上，以实现良好的（静态）负载平衡。

- 同步
- 负载均衡

但是，我们究竟应该如何应用这些准则，以及按什么顺序？为了以系统的方式探索可能的并行解决方案，Ian Foster 提出了一种**并行算法设计方法论** [2]。它由四个阶段组成，可以用首字母缩写词 **PCAM**（分区、通信、聚合、映射）来描述，如图 2.14 所示。前两个阶段旨在发现（细粒度）并行性，而其余两个阶段则专注于最大化数据局部性并在处理器之间划分工作负载。

- **阶段 1：分区。** 在此第一阶段，我们希望通过将问题分区（或分解）为小任务来识别潜在的并行性来源。我们已经在第 1.2 节中了解了两种替代分区策略：域分解和功能分解。在域分解方法中，我们首先确定数据的适当分区方案，然后处理相关的计算。在功能分解方法中，此顺序颠倒：我们首先分解计算，然后处理相关的数据。通过对同一问题应用替代分区策略，我们通常会得到不同的并行解决方案。由于我们希望在此阶段识别尽可能多的并行性，我们通常旨在最大化识别出的任务数量（称为**细粒度并行性**）。请注意，数据并行性（域分解）通常比任务并行性（功能分解）具有更细的粒度。





- 第 2 阶段：通信。在此阶段，我们希望确定第 1 阶段识别的任务之间所需的通信。我们将两个任务之间必须传输的数据指定为链接这些任务的通道。在通道上，一个任务可以发送消息，另一个任务可以接收。在实践中，我们会遇到许多不同的通信模式，例如本地或全局、结构化或非结构化、静态或动态、同步或异步。例如，在具有本地通信的域分解中，每个任务需要与一小组相邻任务通信以执行计算，而在具有全局通信的域分解中，每个任务需要与所有其他任务通信。

- 第 3 阶段：聚合。在第三阶段，我们希望通过将多个小任务合并为较大的任务来提高第 1 阶段和第 2 阶段设计的粒度。在第 1 阶段和第 2 阶段开发的细粒度并行设计，在直接在实际机器（如分布式内存架构）上实现时，可能实际上并不高效。原因在于，使用不同进程（或线程）并行执行大量小任务可能会因通信开销而效率极低。为了减少此类开销，将多个小任务聚合为同一处理器上的单个较大任务可能有益。这通常可以改善数据局部性，从而减少任务之间需要通信的数据量。

- 第 4 阶段：映射。在第四阶段，我们希望将任务映射到处理器上以执行（例如，通过调度到计算集群处理器上的进程）。映射过程通常旨在：(i) 通过将交互频繁的任务分配给同一处理器来最小化处理器之间的通信，(ii) 通过将任务分配给可以并行执行的不同处理器来实现并发，以及 (iii) 平衡处理器之间的工作负载。映射有时可以很简单。例如，在任务数量固定且均衡且具有结构化本地/全局通信的算法中，可以将任务映射为使处理器间通信最小化。然而，在更复杂的场景中，例如每个任务的工作量可变、非结构化通信模式或动态任务创建的算法，高效映射策略的创建更具挑战性。示例包括许多静态和动态负载均衡方法的变体，例如基于并行分支定界搜索的优化问题。

接下来，我们研究将 Foster 的方法论应用于作用于二维数组 data(i, j)（也称为 Jacobi 迭代）的栅格代码计算，其中 data(i, j) 中的每个值都由其四个邻居的平均值更新，如 Eq. (2.11) 所示。此更新规则以迭代方式应用，以计算一系列矩阵 data(i, j)，其中 t = 1, ..., T。

在将 PCAM 方法应用于此问题时，我们首先为每个矩阵元素定义一个细粒度并行任务，然后定义它们之间的通信，如 Fig. 2.15(A) 所示。随后将这些细粒度任务聚合为粗粒度任务。我们现在分析并比较此步骤的两种不同聚合方案：

```
data_{i+1}(i, j) \leftarrow \frac{data(i-1, j) + data(i+1, j) + data(i, j-1) + data(i, j+1)}{4}. \quad (2.11)
```

- 方法 1：Fig. 2.15(B) 将同一行中的所有任务聚合。生成的较大任务通过将 Fig. 2.15(C) 中的几个相邻行（任务）组合起来映射到处理器上。

![](img/060e94bd0995d0022741c9074160fafb_46_0.png)

FIGURE 2.15 Jacobi 迭代的两种不同聚合方案。我们从相同的分区和通信模式 (A) 开始。方法 1 沿同一行聚合所有任务 (B)，然后将其中几个映射到处理器 (C)。方法 2 聚合一个任务的方形网格 (D)，然后将其中几个映射到处理器 (E)。

- 方法 2：Fig. 2.15(D) 将方形网格中的多个任务聚合。生成的较大任务通过将 Fig. 2.15(E) 中矩形内的几个相邻方块（任务）组合起来映射到处理器上。

请注意，本示例中的映射步骤很简单，因为本示例具有固定数量的等大小任务和结构化本地通信。我们现在比较两种方法的通信复杂度。在两个处理器之间发送 n 字节所需的时间由 Eq. (2.12) 指定，其中 s 表示通信的延迟（或启动时间），r 表示可用带宽的倒数。

```
T_comm(n) = s + r · n (2.12)
```

使用 p 个处理器，Eq. (2.12) 对于方法 1 产生两个处理器之间 2(s + r · n) 的通信时间，而对于方法 2 则产生 4(s + r(n/p))。因此，对于大量处理器，聚合/映射方法 2 更优，因为所需的通信时间随 p 的增大而减少，而对于方法 1 则保持不变。

我们在练习部分 2.5 中包含了两个应用 Foster 并行算法方法论的更多示例，用于矩阵链排序问题和从市场篮子交易中计算频繁项集。

| K | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 6 | 7 | |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| V | v₁ | v₁ | v₂ | v₃ | v₄ | v₅ | v₆ | v₇ | v₈ | v₉ | v₁₀ | v₁₁ | v₁₂ | v₁₃ | v₁₄ | v₁₅ |

FIGURE 2.16
存储在 K 和 V 中的 16 个键值对条目的示例。

| K | 1 | 2 | 3 | 4 | 5 | 6 | 7 | | | | | | | | | | |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| P | 0 | 4 | 7 | 9 | 10 | 14 | 15 | | | | | | | | | | |
| V | v₉ | v₁ | v₂ | v₃ | v₁ | v₅ | v₆ | v₇ | v₈ | v₉ | v₁₀ | v₁₁ | v₁₂ | v₁₃ | v₁₄ | v₁₅ |

FIGURE 2.17
使用唯一键对 K 和 V 进行压缩表示。

### 2.5 附加练习

- **1. 使用 CREW PRAM 进行矩阵乘法。** 设 \( A, B \in \mathbb{R}^{n \times n} \) 为两个方阵，\( C = A \cdot B \) 为它们的矩阵乘积，其坐标表示为
  - \( C_{ij} := \sum_{k=0}^{n-1} A_{ik} \cdot B_{kj} \text{ for all } i, j \in \{0, \dots, n-1\} \)。
  - 设计一个 CREW PRAM 算法，使用 \( O(n^3) \) 个处理器和 \( O(n^3) \) 个内存来在对数时间内计算矩阵 \( C \)。
  - (i) 给出计算 \( n \) 为 2 的幂时所需结果的伪代码。
  - (ii) 如果 \( n \) 不是 2 的幂，给出一个简单的解决方案。渐近复杂度是否受影响？
  - (iii) 你的解决方案是否成本最优？如果不是，请使其成本最优。

- **2. 压缩已排序键值对数组。** 设 \( K = (k_i)_i \) 和 \( V = (v_i)_i \) 为两个数组，每个长度为 \( n = 2^m \)，其中 \( m > 0 \) 为某个自然数。此外，假设 \( K \) 中的键已经排序，使得 \( k_0 \le k_1 \le \dots \le k_{n-1} \)，但不一定唯一，即可能出现两个相等的键 \( k_i = k_j \)（\( i \neq j \)）。示例见 Fig. 2.16。
  - 键数组 \( K \) 可以压缩为仅包含唯一键的新键数组 \( \tilde{K} \)。为了考虑多个值的出现，需要计算另一个索引数组 \( P = (p_i)_i \)，存储属于键 \( k_i \in K \) 的值 \( v_i \in V \) 的第一个位置 \( p_j = i \)（参见 Fig. 2.17）。
  - 设计一个基于 CREW PRAM 的高效并行算法，使用 \( n \) 个处理器。你的实现是否成本高效？讨论内存消耗。证明你的观点。

- **3. 使用 CREW PRAM 进行全对全比较。** 假设有两个由 \( m \) 个实值向量组成的序列 \( A := (a^{(0)}, a^{(1)}, \dots, a^{(m-1)}) \) 和 \( B := (b^{(0)}, b^{(1)}, \dots, b^{(m-1)}) \)，其中对于所有 \( 0 \le i < m \)，\( a^{(i)} \in \mathbb{R}^d \) 和 \( b^{(j)} \in \mathbb{R}^d \)。每个 \( a^{(i)} \) 和 \( b^{(j)} \) 的第 \( k \) 个坐标分别表示为 \( a_k^{(i)} \) 和 \( b_k^{(j)} \)。在以下内容中，全对距离矩阵 \( C_{ij} \)


应使用欧氏距离度量（ED）计算：

\( C_{ij} := ED(a^{(i)}, b^{(j)}) = \sqrt{\sum_{k=0}^{n-1} (a_k^{(i)} - b_k^{(j)})^2} \text{ 对所有 } i, j \in \{0, \dots, m-1\} . \)

设计一个 CREW PRAM 算法，使用 \( O(m^2 \cdot n) \) 个处理器，每个处理器使用常量内存，在 \( O(\log n) \) 时间内计算矩阵 \( C \)。

- (i) 给出计算结果所需的伪代码，前提是 \( n \) 是 2 的幂。你能让它适用于任意维度 \( n \) 吗？
- (ii) 从加速比、效率和成本角度分析你的算法。
- (iii) 使用 \( O(m^2 \frac{n}{\log n}) \) 个处理器重复上述分析。

### 4. PRAM 二分查找。

著名的顺序二分查找算法用于在包含 \( n \) 个数字的有序数组 \( A[] \) 中搜索元素 \( x \)，其工作原理如下：

- 将 \( x \) 与 \( A \) 的中间值进行比较。
- 如果相等，则返回在 \( A \) 中识别出的元素的索引，并且过程停止。
- 否则，如果 \( x \) 更大，则丢弃 \( A \) 的下半部分，并递归地在 \( A \) 的上半部分继续搜索。
- 否则，如果 \( x \) 更小，则丢弃 \( A \) 的上半部分，并递归地在 \( A \) 的下半部分继续搜索。

- (i) 在使用 \( n \) 个处理器的 CRCW PRAM 上设计二分查找的并行版本。你的解决方案是成本最优的吗？
- (ii) 在使用 \( N < n \) 个处理器的 CRCW PRAM 上设计二分查找的并行版本。分析你的算法的运行时间。

### 5. PRAM 上的归并。

考虑合并两个长度分别为 \( m \) 和 \( n \) 的有序数字数组 \( A \) 和 \( B \) 的问题。在使用 \( \log(n+m) \) 个处理器的 CREW PRAM 上设计一个并行归并算法。你的算法的时间复杂度是多少？

### 6. De Bruijn 图。

\( r \) 维 De Bruijn 图包含 \( 2^r \) 个节点和 \( 2^{r+1} \) 条有向边。每个节点对应一个唯一的 \( r \) 位二进制数 \( u_1 u_2 \dots u_r \)。从每个节点 \( u_1 u_2 \dots u_r \) 到节点 \( u_2 \dots u_r 0 \) 和 \( u_2 \dots u_r 1 \) 都有一条有向边。

- (i) 画一个三维 De Bruijn 图。
- (ii) \( r \) 维 De Bruijn 图的直径是多少？请证明你的答案。

### 7. 超树网络。

多台并行机器已采用超树网络拓扑作为互连。度为 \( k \) 且深度为 \( d \) 的超树可以描述为一个完全自上而下的 \( k \) 叉树（前视图）和一个深度为 \( d \) 的完全自下而上二叉树（侧视图）的组合。图 2.18 显示了 \( k=3 \) 和 \( d=2 \) 的示例。确定度为 \( k \) 且深度为 \( d \) 的超树的度、直径和二分宽度。

### 8. 蝴蝶网络。

阶为 \( k \) 的蝴蝶网络由 \( (k+1)2^k \) 个节点组成，排列在 \( k+1 \) 个层级中，每个层级包含 \( n=2^k \) 个节点。我们现在为每个节点分配一个唯一的标签 \( [i, j] \)，其中 \( i=0, \dots, k \) 且 \( j=0, \dots, n-1 \)。我们按以下方式连接节点：

- 每个节点 \( [i, j] \) 都连接到 \( [i+1, j] \)，适用于所有 \( i \in \{0, \dots, k-1\} \) 和 \( j \in \{0, \dots, n-1\} \)。
- 每个节点 \( [i, j] \) 都连接到 \( [i + 1, (j + 2^{(k-i-1)}) \bmod 2^k] \)，适用于所有 \( i \in \{0, \dots, k-1\} \) 和 \( j \in \{0, \dots, n-1\} \)。

- (i) 画一个阶为 3 的蝴蝶网络。
- (ii) 阶为 \( k \) 的蝴蝶网络的直径和二分宽度是多少？请证明你的答案。
- (iii) 查找 FFT（快速傅里叶变换）算法。解释蝴蝶网络如何用于高效计算大小为 \( n \) 的输入信号的 FFT。

![](img/060e94bd0995d0022741c9074160fafb_49_0.png)

**图 2.18** 度为 \( k = 3 \) 且深度为 \( d = 2 \) 的超树的前视图 (A)、侧视图 (B) 和完整拓扑。

### 9. 超立方体上的前缀和。

设计一个并行算法，在 \( d \) 维超立方体上计算给定数组 \( A \)（包含 \( n = 2^d \) 个数字）的前缀和。在算法开始时，每个处理器应存储 \( A \) 的恰好一个元素，在算法结束时，每个处理器应存储结果前缀数组的一个元素。分析你的算法的运行时间。

### 10. Amdahl 定律与 Gustafson 定律。

假设你想并行化一个给定的顺序程序，并在十六个处理器上实现至少 10 的加速比。在考虑以下情况时，该程序的最大串行分数是多少：

- (i) Amdahl 定律。
- (ii) Gustafson 定律。

### 11. 更一般的缩放。

假设你已实现一个顺序程序的并行版本，具有以下缩放特性：

- (i) 程序固有的顺序部分运行时间为 \( (2500 + n) \) ms，其中 \( n \) 是问题规模。
- (ii) 程序可并行部分的运行时间为 \( n^2 \) ms。

计算该程序在问题规模 \( n = 10,000 \) 时可实现的最大加速比。

### 12. Jacobi 迭代的等效率分析。

在等效率分析中，我们关心问题规模 \( n \) 需要增加多少，以便在处理器数量 \( p（即处理器数）增加时保持并行化效率。考虑 \( n \times n \) 数组的 Jacobi 迭代以及图 2.15(C) 和图 2.15(E) 中讨论的两种并行化方法。

- (i) 将每种方法的运行时间指定为 \( T_{\text{comp}} + T_{\text{comm}} \)（其中 \( T_{\text{comp}} \) 表示计算时间，\( T_{\text{comm}} \) 表示通信时间），作为 \( n \) 和 \( p \) 的函数。
- (ii) 确定两种方法的等效率函数（即，为保持效率不变所需的问题规模缩放）。哪种并行化方案的扩展性更好？

| ID | 购买的物品 |
|:---|:---|
| 1: | {Laptop, Monitor, Cable} |
| 2: | {Printer, Tablet, Monitor} |
| 3: | {Laptop, Tablet, Cable} |
| 4: | {Laptop, Tablet, Monitor, Cable} |
| 5: | {Laptop, Cable} |
| 6: | {Laptop, Tablet, Monitor} |
| 7: | {Printer, Tablet} |
| 8: | {Laptop, Tablet, Monitor, Cable} |
| 9: | {Printer, Tablet, Cable} |
| 10: | {Laptop, Monitor, Cable} |

| 1 项物品 | 2 项物品 | 3 项物品 |
|:---|:---|:---|
| (Laptop) 7 | (Laptop, Tablet) | (Laptop, Monitor, Cable) 4 |
| | {Tablet} 4 | |
| {Tablet} 7 | (Laptop, Cable) 6 | |
| | {Monitor} 6 | |
| {Monitor} 6 | (Tablet, Monitor) 4 | |
| | {Cable} 4 | |
| {Cable} 7 | (Tablet, Cable) 4 | |
| | {Monitor, Cable} 4 | |
| | (Laptop, Monitor) 5 | |

图 2.19 从给定的 10 笔市场篮子交易数据库中计算得到的项集频率示例。

### 13. 矩阵链排序问题的并行设计。

考虑一系列二维矩阵。矩阵链排序问题（MCOP）的目标是找到乘以这些矩阵的最高效顺序。

例如，给定三个矩阵 M1、M2 和 M3，其大小分别为 20 x 50、50 x 8 和 8 x 80，计算其乘积有两种可能的顺序：(i) (M1 x M2) x M3 和 (ii) M1 x (M2 x M3)。然而，这些顺序所需的算术运算次数不同：(i) 需要 (20 . 50 . 8) + (20 . 8 . 80) = 12,800 次运算，而 (ii) 需要 (50 . 8 . 80) + (20 . 50 . 80) = 112,000 次运算。显然，第一种顺序更高效。

一般来说，给定 \( n \) 个矩阵 \( M_i \)，其大小为 \( d(i-1) \times d_i \)，其中 \( i \in \{1, \dots, n\} \)，以下递归关系定义了动态规划矩阵 \( F[i, j] \)。

```
F[i, j] = { 0 if i = j
          { min(i<=k<j){F[i, k] + F[k + 1, j] + d(i-1) * dk * dj} if i < j
```

\( F[i, j] \)（\( i \le j \)）中存储的值等于计算矩阵乘积 \( M_i \times \dots \times M_j \) 的最优顺序所需的运算次数（成本）。因此，总体最小成本存储在 \( F[1, n] \) 中。

- (i) 计算四个大小分别为 35 x 40、40 x 20、20 x 10 和 10 x 15 的矩阵的动态规划矩阵。
- (ii) 使用 Foster 方法为 MCOP 设计一个并行算法。你的算法的运行时间是多少？

### 14. 项集频率的并行设计。

数据挖掘中的一项重要任务是从给定的事务数据库中计算项集的频率（例如，用于学习关联规则）。图 2.19 使用市场篮子交易举例说明。使用 Foster 方法


to design two parallel algorithms for computing itemset frequencies from a given transaction database and compare them.

### 参考文献

- [1] Gene M. Amdahl. 单处理器方法在实现大规模计算能力方面的有效性，载于：1967年4月18–20日春季联合计算机会议论文集，ACM，1967年，第483–485页。
- [2] Ian Foster. 设计与构建并行程序，第191卷，Addison Wesley Publishing Company，Reading，1995年。
- [3] Ananth Grama, Anshul Gupta, Vipin Kumar. 同效函数：并行算法与架构的可扩展性度量，1993年。
- [4] John L. Gustafson. 对Amdahl定律的重新评估，ACM通讯 31 (5) (1988) 532–533。
- [5] Joseph Jájá. 并行算法导论，第17卷，Addison-Wesley，Reading，1992年。
- [6] Nadathur Satish, Mark J. Harris, Michael Garland. 为多核GPU设计高效排序算法，载于：第23届IEEE并行与分布处理国际研讨会，IPDPS 2009，意大利罗马，2009年5月23–29日，2009年，第1–10页。
- [7] Leslie G. Valiant. 并行计算的桥接模型，ACM通讯 33 (8) (1990) 103–111。

## 3 现代架构

3

### 摘要

在过去几十年中，每一代发布处理器的单核性能提升一直是应用程序运行时间改进的主要贡献者。如今，单线程CPU性能已停滞不前，现代CPU的性能改进主要归因于核心数量的增加。然而，充分利用现代架构在许多情况下不仅需要精巧的并行算法设计，还需要了解现代架构特性。一个重要示例是内存系统。现代微处理器处理数据的速度远快于从主内存读取数据的速度——这被称为_von Neumann瓶颈_。因此，许多程序受限于内存访问而非实际计算。在本章中，您将了解内存层次结构，其中位于CPU和主内存之间的高速缓存层次结构旨在缓解von Neumann瓶颈。因此，从（并行）程序员的角度来看，了解基于缓存的内存子系统的结构和运作至关重要。这反过来可以使程序有效利用可用的内存系统。在具有多个共享/本地缓存级别的多核系统中，情况变得更加复杂，需要考虑缓存一致性和数据伪共享。除了核心数量的稳步增长外，现代架构还包含若干与提高计算性能相关的架构特性。一个突出的示例是基于SIMD（_单指令多数据流_）概念的细粒度并行性——这意味着可以使用单条指令同时处理多个值。我们将学习SIMD并行性的基础知识以及Flynn的计算机架构分类法。常见微处理器通过向量寄存器支持SIMD并行性。您将学习使用内联函数在标准CPU上对算法进行向量化。向量化代码的设计通常需要诸如数据布局转换等高级技术。

### 关键词

CPU, 缓存, von Neumann瓶颈, 内存受限, 带宽, 延迟, 矩阵乘法, 主内存, 计算受限, 缓存算法, 缓存命中, 缓存未命中, 缓存一致性, 伪共享, 预取, SIMD, MIMD, 向量化, Flynn的分类法, 指令级并行

### 目录

- 3.1 内存层次结构 .................................... 48
  - von Neumann瓶颈 ................................ 48
  - 缓存内存 .............................................. 49
  - 缓存算法 ........................................ 51
  - 优化缓存访问 ............................. 52
    - 缓存一致性 .................................................... 55
    - 伪共享 ........................................................ 57
    - 同时多线程与预取 .................... 57
    - 展望 .............................................................. 58
- 3.2 并行级别 .......................................... 58
  - Flynn的分类法 .................................................... 58
  - SIMD概念 ........................................................ 60
  - 常见微处理器上的向量化 ........................... 61
  - AoS和SoA .......................................................... 64
  - 展望 .............................................................. 71
- 3.3 附加练习 ........................................... 71
  - 参考文献 ........................................................... 75

### 3.1 内存层次结构

#### von Neumann瓶颈

在经典的von Neumann架构中，处理器（CPU）通过总线与主内存连接，如图3.1所示。在早期的计算机系统中，访问主内存和计算的时间相当平衡。然而，在过去几十年中，速度增长远快于主内存访问速度，导致显著的性能差距。CPU计算速度与主内存（DRAM）速度之间的这种差异通常被称为**von Neumann瓶颈**。

让我们通过一个示例来演示这一点。考虑一个具有8个核心和3 GHz时钟频率的CPU。此外，假设每个核心在每个时钟周期内可以执行16个双精度浮点运算（Flop）。这将产生3 GHz x 8 x 16 = 384 GFlop/s的峰值计算性能。CPU连接到一个峰值内存传输速率为51.2 GB/s的DRAM模块。我们希望建立该系统计算存储在主内存中包含n个双精度数字的两个向量u和v的点积时的性能上限：

```
double dotp = 0.0;
for (int i = 0; i < n; i++)
    dotp += u[i] * v[i];
```

我们进一步假设两个向量的长度n = 2^20足够大。由于循环的每次迭代中执行两个操作（一次乘法和一次加法），因此总共有2 * n = 2^21个Flops需要计算。此外，两个向量必须从主内存传输到CPU。因此，总共需要传输2^31 x 8 B = 16 GB的数据。根据我们的系统规格，可以按如下方式确定计算和数据传输所需的最短时间：

- **计算：** t_comp = 2^21 GFlop/s / 384 GFlop/s = 5.2 ms
- **数据传输：** t_mem = 16 GB / 51.2 GB/s = 312.5 ms

如果重叠计算和数据传输，可以推导出总执行时间的下限：
t_exec >= max(t_comp, t_mem) = max(5.2 ms, 312.5 ms) = 312.5 ms. (3.1)

![](img/060e94bd0995d0022741c9074160fafb_54_0.png)

### 图3.1
经典von Neumann架构的基本结构。

![](img/060e94bd0995d0022741c9074160fafb_54_1.png)

### 图3.2
带有单个缓存的CPU的基本结构。

数据传输时间明显占主导地位。请注意，每个矩阵元素仅使用一次，没有数据重用。因此，点积计算是内存受限的。可实现性能的相应上限可以计算为……这意味着仅能访问可用峰值性能的不到2%。

为了克服von Neumann瓶颈，计算机架构师对经典架构引入了许多扩展。其中之一是在CPU和主内存之间添加一种称为缓存的高速内存。现代CPU通常包含三级缓存层次结构（L1、L2、L3），而当前支持CUDA的GPU包含两级。容量与速度之间存在通常的权衡，例如L1缓存虽小但速度快，而L3缓存虽大但速度慢。此外，缓存可以是单个核心私有的，也可以在多个核心之间共享。在以下内容中，我们将进一步了解缓存的工作原理，并研究一些有效利用缓存的程序。

#### 缓存内存

缓存是添加在CPU和主内存之间的高速内存。与主内存相比，它具有显著更高的带宽和更低的延迟。然而，其容量要小得多。如图3.2所示，CPU不再直接连接到主内存。所有加载和存储操作都必须经过缓存。此外，CPU和缓存之间有专用连接以实现快速通信。缓存通常与CPU核心集成在同一芯片上。

让我们再次看一个示例，以演示引入的缓存内存的潜在好处。考虑相同的8核3 GHz CPU，其峰值性能为384 GFlop/s，和



与前一个示例一样，主存峰值带宽为 51.2 GB/s。我们的系统现在还额外包含一个（共享）缓存，容量为 512 KB。我们进一步假设缓存速度非常快，所有 CPU 核心都可以在一个时钟周期内访问它；即它以寄存器速度运行。我们希望建立该系统计算矩阵乘积 W = U x V 的性能上界，其中所有矩阵的形状均为 n x n，且 n = 128：

```
for (int i = 0; i < n; i++)
    for (int j = 0; j < n; j++) {
        double dotp = 0.0;
        for (int k = 0; k < n; k++)
            dotp += U[i][k] * V[k][j];
        W[i][j] = dotp;
    }
```

本示例中的矩阵维度相当小，每个矩阵的数据量为 128 x 128 x 8 B = 128 KB（假设为双精度数字）。因此，所有三个矩阵（3 x 128 KB = 384 KB）都可以放入缓存（512 KB）中。因此，我们可以在开始时一次性将输入矩阵 U 和 V 从主存传输到缓存，并在结束时将输出矩阵 W 从缓存传输到主存。在计算过程中，所有矩阵数据都将驻留在缓存中，而无需任何主存传输。对于矩阵 W 中的每个 n^2 值，都需要计算一个包含 2 * n 次操作的标量积，总共需要执行 2 * n^3 = 2 * 128^3 = 2^22 Flops。根据系统规格，我们可以按如下方式确定计算和数据传输所需的最短时间：

- 计算：$t_{comp} = \frac{2^{22} \text{ Flop}}{384 \text{ GFlop/s}} = 10.4 \text{ \textmu s}$
- 数据传输：$t_{mem} = \frac{384 \text{ KB}}{51.2 \text{ GB/s}} = 7.5 \text{ \textmu s}$

由于使用了缓存内存，我们现在能够在输出矩阵中计算 n 个不同的标量积时重复使用输入矩阵的每个元素。因此，计算时间现在比数据传输时间更长。矩阵乘法因此受计算限制。假设本示例中计算和通信没有重叠，我们建立总执行时间的下界：

$t_{exec} \ge t_{comp} + t_{mem} = 10.4 \text{ \textmu s} + 7.5 \text{ \textmu s} = 17.9 \text{ \textmu s}.$ (3.2)

可实现性能的相应最大上界可计算为 $\frac{2^{22} \text{ Flop}}{17.9 \text{ \textmu s}} = 223 \text{ GFlop/s}$。这几乎占可用峰值性能的 60%——与我们之前的示例相比提高了一个数量级。高度优化的实现——例如 BLAS 库 [1] 中的通用矩阵乘法（GEMM）——甚至可以接近现代 CPU 的峰值性能的 100%。

然而，本示例有一个主要局限性：我们假设所有数据都能放入缓存。在大多数情况下，实际情况并非如此。因此，我们需要考虑如果矩阵大于缓存的有限大小时应该如何处理。在这种情况下，需要一套合适的策略来确定程序执行期间哪些数据应放入缓存以及哪些数据应从缓存中驱逐。这将在下一小节中讨论。

#### 缓存算法

缓存内存是一种无需用户显式管理的资源。相反，缓存由一组缓存替换策略（也称为 *缓存算法*）管理，这些策略决定程序执行期间哪些数据存储在缓存中。为了既具成本效益又高效，缓存通常比主存小几个数量级（例如，通常有几 KB 的 L1 缓存和几 MB 的 L3 缓存，而主存则有许多 GB 甚至几 TB）。因此，我们当前正在处理的数据集（工作集）在许多应用中很容易超过缓存容量。为了处理这一限制，需要缓存算法来解决以下问题：

- 我们从主存加载哪些数据，并在缓存的哪个位置存储它们？
- 如果缓存已满，我们驱逐哪些数据？

如果 CPU 在程序执行期间请求一个数据项，首先会确定它是否已经存储在缓存中。如果是，则可以通过从缓存读取来处理该请求，而无需进行耗时的主存传输。这称为 **缓存命中**。否则，我们会发生 **缓存未命中**。缓存算法旨在优化 **命中率**：即导致缓存命中的数据请求百分比。其设计遵循两个原则：

- **空间局部性。** 许多算法访问具有高空间局部性的连续内存位置中的数据。请考虑以下代码片段，用于确定大小为 n 的数组 a 的最大值（其中 a[] 的元素是连续存储的）：

```
for (int i = 0; i < n; i++)
    maximum = max(a[i], maximum);
```

假设缓存最初为空。在第一次迭代中，请求值 a[0]，导致缓存未命中。因此，需要从主存加载它。系统不会只请求一个值，而是会加载整个 **缓存行**，其中包含来自相邻地址的值。假设典型的缓存行大小为 64 B 且为双精度浮点值，这意味着连续的八个值 a[0]、a[1]、a[2]、a[3]、a[4]、a[5]、a[6] 和 a[7] 会被加载到缓存中。接下来的七次迭代将导致缓存命中。随后的迭代请求 a[8]，再次导致缓存未命中，以此类推。总的来说，由于利用了空间局部性，我们示例中的命中率高达 87.5%。

- **时间局部性。** 缓存由固定大小（例如 64 B）的若干块（缓存行）组织而成。缓存映射策略决定主存中特定条目的副本将存储在缓存的哪个位置。在直接映射缓存中，主存中的每个块只能存储在一个缓存行中。尽管这种操作模式易于实现，但通常会导致较高的未命中率。在二路组相联缓存中，主存中的每个块可以存储在两个可能的缓存行之一中（如图 3.3 所示）。为了决定选择两个可能位置中的哪一个，通常使用的一种策略基于时间局部性，称为最近最少使用（LRU）。LRU 只需驱逐最近最少访问的条目。从直接映射缓存切换到二路组相联缓存可以显著提高命中率 [2]。二路组相联缓存的一种推广称为全相联缓存。在

![](img/060e94bd0995d0022741c9074160fafb_57_0.png)

这种方法中，替换策略可以自由选择任何缓存行来保存来自主存的副本。尽管命中率可能会进一步提高，但实现全相联缓存相关的成本通常过高。因此，在实践中，通常优先采用 n = 2、4 或 8 的 n 路组相联缓存设计。

#### 优化缓存访问

我们刚刚了解了缓存的工作原理。现在，我们将运用所学知识，以矩阵乘法为例来提高给定（顺序）程序的性能。

```
#include <iostream>
#include <cstdint>
#include <vector>
#include "../../include/hpc_helpers.hpp"

int main() {
    // matrix shapes
    const uint64_t m = 1 << 13;
    const uint64_t n = 1 << 13;
    const uint64_t l = 1 << 13;

    TIMERSTART(init)
    // sum_k A_ik * B_kj = C_ij
    std::vector<float> A (m * l, 0); // m x l
    std::vector<float> B (l * n, 0); // l x n
    std::vector<float> C (m * n, 0); // m x n
    TIMERSTOP(init)
21 TIMERSTART(naive.mult)
22 for (uint64_t i = 0; i < m; i++)
23 for (uint64_t j = 0; j < n; j++) {
24 float acc = 0;
25 for (uint64_t k = 0; k < l; k++)
26 acc += A[i*l+k]*B[k*n+j];
27 C[i*n+j] = acc;
28 }
29 TIMERSTOP(naive.mult)
30
31 TIMERSTART(transpose_and.mult)
32 TIMERSTART(transpose)
33 for (uint64_t k = 0; k < l; k++)
34 for (uint64_t j = 0; j < n; j++)
35 Bt[j*l+k] = B[k*n+j];
36 TIMERSTOP(transpose)
37
38 TIMERSTART(transpose.mult)
39 for (uint64_t i = 0; i < m; i++)
40 for (uint64_t j = 0; j < n; j++) {
41 float acc = 0;
42 for (uint64_t k = 0; k < l; k++)
43 acc += A[i*l+k]*Bt[j*l+k];
44 C[i*n+j] = acc;
45 }
46 TIMERSTOP(transpose.mult)
47 TIMERSTOP(transpose_and.mult)
48
49
50
51 }
```

清单 3.1：矩阵乘法的两种不同实现：朴素实现和转置-乘法实现。

清单 3.1 展示了一个用于矩阵乘法 A . B = C 的 C++ 程序，矩阵维度分别为 m x l、l x n 和 m x n。三个矩阵均以行主序存储在线性数组中。第一组 for 循环以直观但朴素的方式实现了矩阵乘法。研究索引 k 的内层循环中的访问模式表明，A 的元素是连续访问的。然而，矩阵 B 的访问并不表现出多少空间局部性：在访问第 k 行第 j 列的值后，后续迭代访问的是第 k + 1 行第 j 列的值。这些值在主存中实际上相隔 l x sizeof(float) 个字节地址。因此，它们不会存储在同一缓存行中。访问存储在同一缓存行中的值（例如 B 中第 k 行第 j + 1 列的值）将在 l 个迭代步骤后才会发生。如果 l 足够大（例如，如我们示例中的 l = 2^13），则相应的缓存行早已从 L1 缓存中被驱逐。这导致 l 取较大值时命中率较低。这种情况在图 3.4 的左侧中得到说明。

清单 3.1 的后续部分以不同的方式实现了矩阵乘法。首先，使用一个额外的临时数组 Bt[] 来存储转置矩阵 B^T。最后一组 for 循环将 A 与 B^T 相乘。由于应用了转置，数组 A[] 和



![](img/060e94bd0995d0022741c9074160fafb_59_0.png)

**图 3.4** 天真实现中数组 B[]（左侧）和转置乘法实现中数组 Bt[]（右侧）在遍历变量 k 的内层循环和遍历变量 j 的外层循环内的访问模式。当前迭代步骤中，同一缓存行（假设缓存行可容纳四个 float 值）内的矩阵单元由粗体矩形边框标注。

Bt[] 现在可以使用了。这使得整个计算过程都具有较高的命中率。Bt[] 的访问模式如图 3.4 右侧所示。

在 Intel i7-6800K CPU 上使用矩阵维度 m = n = l = 2^13 运行我们的程序，实际执行产生以下输出：

```
# elapsed time (init): 0.164688s
# elapsed time (naive_mult): 559.46s
# elapsed time (transpose): 0.752526s
# elapsed time (transpose_mult): 497.911s
# elapsed time (transpose_and_mult): 498.663s
```

首先，请注意，每个矩阵的大小（2^13 × 2^13 × sizeof(float) B = 256 MB）超过了可用缓存容量。因此，我们预计在天真实现中访问数组 B[] 时的缓存命中率较低。我们的 CPU 缓存行大小为 64 B。因此，系统在主内存读取访问期间可以加载 16 个 float 值。这使得在转置乘法中访问 Bt[] 时的缓存命中率为 93.75%。转置矩阵 B 的开销可以忽略不计（但需要额外的内存空间）。转置乘法（包括转置）相对于天真实现所实现的加速比高达 11.1。使用较小的 l 值实际上可以提高天真方法的命中率。为 m = n = 2^13 和 l = 2^8 运行我们的程序，输出如下：

```
# elapsed time (init): 0.0944191s
# elapsed time (naive_mult): 28.0118s
# elapsed time (transpose): 0.0133463s
# elapsed time (transpose_mult): 12.9108s
# elapsed time (transpose_and_mult): 12.9242s
```

我们可以看到，转置程序相对于天真程序的加速比已降低到 2.2 倍。如我们上面所讨论的，访问存储在同一缓存行中的值（例如存储在 _B_ 的第 _k_ 行和第 _j_ + 1 列的值）将在 _1_ 个迭代步骤后发生。在 _l_ 维较小的情况下，该值可能仍然缓存（因为在此期间被逐出的缓存行较少），从而相比于使用较大 _l_ 值的执行获得更高的命中率。
总之，我们通过一种相对简单的优化缓存访问的代码转换，实现了显著的加速。

#### 缓存一致性

迄今为止，我们只讨论了从主内存和缓存读取数据。那写入呢？假设我们想要覆盖一个已缓存的值。仅修改缓存值会导致缓存中存储的副本与主内存中保留的原始值之间出现 _不一致性_。为保证缓存与主内存之间的 _一致性_，主要使用两种写策略：

- **写直达**：如果我们要写入数据已缓存的主内存地址，则关联的缓存行以及主内存中的原始地址都会被修改。在后续操作中，该缓存行可以被逐出而不会产生任何不一致。该策略的缺点是，过多的写入会减慢程序速度，因为每次写入操作都会导致主内存访问。

- **写回**：在此操作模式下，主内存地址不会立即修改。相反，仅修改关联的缓存行并将其标记为 _脏_。仅当脏缓存行被逐出时，存储的数据才会写入主内存。

在多核 CPU 系统中，情况变得更加复杂。现代多核芯片通常包含多个缓存级别，每个核心都有一个私有的（即非共享的）（小而快）低级缓存，例如 L1 缓存，但所有核心共享一个共同的（大而慢）高级缓存，例如 L2 缓存，如图 3.5 所示。由于每个核心都有私有缓存，现在可能存在共享数据的多个副本。例如，一个副本存储在核心 0 的 L1 缓存中，另一个副本存储在核心 1 的 L1 缓存中，此外还有存储在主内存中的副本。如果核心 0 现在使用写直达或写回策略向关联缓存行写入，则仅更新核心 0 的 L1 缓存中的值，而不更新核心 1 的 L1 缓存中的值，从而导致缓存不一致。这意味着缓存存储了单个地址位置的不同值。图 3.6 说明了缓存不一致的一个简单示例。

不一致的缓存值在执行并行程序时可能产生不良影响。因此，并行架构需要确保缓存一致性。这意味着需要一种机制，将对数据某个本地副本所做的更改传播到系统中的其他副本。一种可能的实现是更新系统中所有核心的私有缓存。不幸的是，为不同核心的缓存提供直接访问将极其缓慢——尤其是对于大量核心而言。另一种方法可以只是使所有其他核心中包含修改数据副本的缓存行失效。随后对无效缓存行的引用将需要从主内存重新加载该缓存行。已提出各种协议来在并行

![](img/060e94bd0995d0022741c9074160fafb_61_0.png)

图 3.5 具有两个核心和两个缓存级别的 CPU 芯片示意图：一个私有 L1 缓存和一个共享 L2 缓存。

![](img/060e94bd0995d0022741c9074160fafb_61_1.png)

图 3.6 缓存不一致示例：(A) 变量 y 存储在（共享）主内存中。它已经被核心 0 和核心 1 分别在其各自的私有缓存中缓存。核心 1 现在执行指令：y=y*6；从其私有缓存中的副本读取 y 的值 2。(B) 核心 1 现在已完成执行并将结果 (8) 存储在其私有缓存中。同时，核心 0 执行指令 y=y*2；从其私有缓存中的副本读取 y 的值 2。(C) 核心 0 现在已完成执行并将结果 (4) 存储在其私有缓存中。同时，核心 1 将先前指令的结果 (8) 写入 y 的主内存位置。(D) 核心 0 将先前指令的结果 (4) 写入 y 的主内存位置。由于两个缓存为同一变量存储不同的值，因此存在缓存不一致。

系统，例如现代多核 CPU。一个突出的示例是 MESI 协议，它使用四种可能的状态来标记缓存行：Modified(M)、Exclusive(E)、Shared(S) 和 Invalid(I)。有关此类协议的更多细节超出了本书的范围，但可以在文献中找到，例如 [3]。

#### 伪共享

我们已经了解到，缓存被分割为若干缓存行，每行可容纳多个值（例如，64 B 长的缓存行可容纳 16 个 float 数字）。缓存一致性协议通常在缓存行级别工作；即，如果一个核心修改了单个值，所有关联的缓存行（在核心本身以及其他核心中）都将作为整体失效。让我们现在想象一种情况：多个核心同时操作存储在同一主内存地址区域（适合放入单个缓存行）中的不同数据项。任何写入操作现在不仅会使写入核心中的相应缓存行失效，还会使其他核心中的缓存行失效。这反过来意味着，这些其他核心需要再次从（缓慢的）主内存读取所需数据，即使实际所需的数据项并未由它们修改。这被称为伪共享（也称为缓存行乒乓）的工件。它可能导致严重的性能下降。

我们将在 4.3 节中更详细地讨论伪共享。目前，请考虑一个简单的 128 位打包数据结构示例，它适合放入可容纳两个整数的缓存行中：

```c
struct pack_t {
    uint64_t ying;
    uint64_t yang;
    pack_t() : ying(0), yang(0) {}
};
```

清单 4.12 包含递增两个整数 ying 和 yang 的串行代码，以及使用两个线程独立递增每个整数的并行代码。测量执行时间表明，多线程代码运行速度慢大约六倍。这清楚地表明了伪共享可能导致的性能下降潜力。

因此，对程序员的一个有用指导是，在并行使用多个线程时，避免过度更新存储在同一缓存行中的条目。此外，将中间结果存储在寄存器而不是缓存中通常也很有帮助。

#### 同时多线程与预取

如果数据未缓存（例如，由于算法中数据复用不足），则仍必须从缓慢的主内存传输。在现代 CPU（和 GPU）架构中，此类访问会产生非常高的延迟，通常为几百个时钟周期。现代架构利用同时多线程（SMT）和硬件预取方法来隐藏此类延迟。

SMT 在同一核心上同时执行多个线程，这些线程需要共享可用资源。如果其中一个线程因为需要等待从主内存请求的数据而停滞，系统可以调度另一个线程在已加载的数据上执行计算。因此，通过线程复用，内存请求的服务可以与计算重叠。这意味着系统需要能够在线程之间快速切换。当前 Intel CPU



实现一种称为*超线程*的双向SMT。此外，现代支持CUDA的GPU每个SM（流式多处理器）执行大量线程，我们将在7.2节中更详细地研究。

预取可以应用于预先知道处理器将需要哪些数据的情况。在这种情况下，相应的数据可以在实际需要之前从主内存加载，然后存储在缓存中。然后，可以通过对已加载数据的计算来重叠此数据传输。一旦需要预取的数据，相应的请求可以由缓存来服务（缓存命中）。因此，在某些情况下，预取对于隐藏主内存访问延迟是有益的。预取可以由程序员显式实现（软件预取）或自动实现（硬件预取）。

#### 展望

您可以在本书的多个章节中应用所获得的内存系统知识。4.3节、5.3节和6.3节在多核CPU上使用多线程C++和OpenMP的缓存。此外，第7章广泛地在支持CUDA的GPU上应用内存优化，例如在7.2节、7.3节和7.4节中。

此外，我们将在整本书中在不同架构上使用数据传输和计算重叠作为一个重要概念。示例包括使用CUDA在6.3节中对多个GPU进行通信和计算交错，以及使用MPI在9.6节中对分布式内存架构的多个节点进行重叠。

### 3.2 并行级别

我们已将内存层次结构作为现代架构的重要特征进行了讨论，以解决处理器和内存之间传输数据的冯·诺依曼瓶颈。此外，现代微处理器（如CPU和GPU）还包含多个并行级别，以提高其计算性能。

### 弗林分类法

一种常用且确立的不同类型并行性的分类是弗林分类法[4]。它根据指令流和数据流识别四类架构：

- **SISD** (*单指令单数据*) 指的是传统的冯·诺依曼架构，其中单个顺序处理单元（PE）对单个数据流进行操作。
- **SIMD** (*单指令多数据*) 同时对多个数据项执行相同的操作。
- **MIMD** (*多指令多数据*) 使用多个PE在不同数据流上执行不同的指令。
- **MISD** (*多指令单数据*) 使用多个PE在单个数据流上执行不同的指令。这种并行性不太常见，但可以在流水线架构中找到，例如收缩阵列[10]。

![](img/060e94bd0995d0022741c9074160fafb_64_0.png)

图3.7 弗林分类法根据指令流和数据流的数量将计算机架构分为四类：SISD、MISD、SIMD和MIMD。

我们在图3.7中进一步说明了弗林分类法。现代CPU和GPU包含许多利用不同并行级别的特性。

- 多核。现代微处理器通过包含多个核心（或流式多处理器）来使用MIMD并行性，这些核心可以异步和独立地执行线程。您将在第4章、第6章和第7章中了解在CPU和GPU上进行多线程执行编程。
- 矢量单元。现代架构通过在每个核心中包含基于SIMD的矢量单元来利用数据级并行性。矢量单元可以同时对多个数据项执行矢量指令；例如，512位矢量单元可以并行执行16对单精度浮点数的加法。
- 指令级并行性。当前处理器通过指令的流水线和超标量执行进一步利用指令级并行性（ILP）。流水线重叠多个指令的不同阶段的执行，例如指令获取、指令解码和寄存器获取、执行、内存访问和寄存器写回。在超标量并行性中，使用多个执行单元同时执行多个（独立）指令。为了利用超标量并行性，系统可以通过乱序执行（OOE）对执行指令进行重新排序。在此背景下，一个重要的考虑因素是数据依赖性，例如，如果两个指令相互依赖，则不应并行执行。有关ILP的更多详细信息，我们将感兴趣的读者参考亨内西和帕特森 [5]或杜布瓦、安纳瓦拉姆和斯特罗姆斯特罗姆 [3]的教科书。

![](img/060e94bd0995d0022741c9074160fafb_65_0.png)

图3.8 SIMD架构示例，执行数据并行减法指令以减去两个向量u和v，其中每个ALU保存每个向量的一个元素。

### SIMD概念

SIMD架构通过在每个时钟周期向所有可用的PE或ALU（算术逻辑单元）发出相同的指令来利用数据并行性。因此，它们只需要一个（集中式）控制单元来分发指令。这通常简化了PE的设计，因为它们不需要任何额外的程序控制逻辑。

让我们考虑一个简单的示例。我们希望将以下用于两个向量u和v逐元素减法的顺序循环映射到SIMD机器上：

```
for (i = 0; i < n; i++)
    w[i] = u[i] - v[i];
```

显然，循环的所有迭代都是独立且规则的。因此，它很容易SIMD化。考虑图3.8所示的在单个控制单元下运行的n个ALU。在这种情况下，ALUi（0 <= i < n）可以首先将值u[i]和v[i]加载到内部寄存器U和V中，然后简单地并行执行减法指令U - V来计算值w[i]。

然而，并非所有算法都是SIMD友好的。示例包括内循环中包含条件语句的任务。例如，让我们在之前的示例中引入一个if-then-else语句：

```
for (i = 0; i < n; i++)
    if (u[i] > 0)
        w[i] = u[i] - v[i];
    else
        w[i] = u[i] + v[i];
```

为了将包含条件语句的for循环映射到SIMD架构，我们现在允许ALU空闲（除了执行控制单元广播的指令之外）。使用此新功能，我们可以分三个阶段实现上述if-then-else语句（如图3.9所示）：

![](img/060e94bd0995d0022741c9074160fafb_66_0.png)

图3.9 SIMD架构示例，执行条件语句：如果u值为正则减去两个数组u和v的相应值，否则将它们相加。

- 1. 每个ALU将其寄存器U与0进行比较并设置相应的大于标志。
- 2. 指令U – V由所有ALU执行，但结果仅由标志已设置的ALU存储在W中。
- 3. 指令U + V由所有ALU执行，但结果仅由标志未设置的ALU存储在W中。

总体而言，频繁使用条件语句会显著降低SIMD系统的性能。在我们上面的示例中，SIMD效率为50%，因为平均一半的ALU处于空闲状态。在嵌套条件语句的情况下，效率会进一步降低；例如，双重嵌套if-then-else语句的效率为25%。

许多早期的大规模并行机器基于SIMD概念，例如Thinking Machines的CM-1/CM-2和MasPar MP-1/MP-2 [8]。当今的微处理器通常以较小的规模包含SIMD并行性。例如，每个CPU核心通常包含一个可以并行操作多个数据项的矢量单元（我们将在下一小节中讨论）。在支持CUDA的GPU中，所谓warp内的所有线程以SIMD方式运行，您将在7.2节中更详细地了解。

### 常见微处理器上的矢量化

x86 CPU上对SIMD操作的支持始于1997年，当时引入了MMX（多媒体扩展 – Intel）和3DNow!（AMD）技术，通过包含64位宽（矢量）寄存器，可以对打包数据类型（如两个32位整数、四个16位整数或四个8位整数）进行算术运算。多年来，这些矢量寄存器的尺寸进一步增加，SSE（流式SIMD扩展 – 于1999年推出）添加了128位宽寄存器和支持对打包整数以及浮点数进行操作的指令。矢量寄存器长度进一步增加到2011年AVX（高级矢量扩展）的256位和2015年AVX-512的512位。





![](img/060e94bd0995d0022741c9074160fafb_67_0.png)

**图 3.10** 两个各持有八个单精度（32位）浮点数的AVX寄存器的并行加法。这八个条目中的每一个也称为矢量通道。

利用可用矢量寄存器计算能力的一种方法是使用 **内置函数**。Intrinsics 由汇编编写的函数¹和数据类型定义组成，可用于 C 和 C++ 源代码中。例如，两个 256 位 AVX 寄存器可以按如下方式相加。

```cpp
... __m256 a, b, c; // declare AVX registers
... // initialize a and b
c = _mm256_add_ps(a, b); // c[0:8] = a[0:8] + b[0:8]
```

__m256 数据类型的变量表示一个长度为 256 位、持有八个 32 位浮点值的 AVX 寄存器。AVX 内置函数 _mm256_add_ps 按 8 路 SIMD 方式执行加法，如图 3.10 所示。其他数据类型和算术运算也存在类似的内置函数。以下示例基于 AVX2 技术（Haswell 微架构中引入的 AVX 指令集的扩展）和单精度浮点数。通过替换相应的内置函数、数据类型和偏移量，所应用的技术可以轻松迁移到其他技术和数据格式。例如，对于 AVX-512 技术，使用 __m512 数据类型和 _mm512_add_ps 内置函数将添加 16 个单精度浮点数，或使用 __m512d_add_ps 添加 8 个双精度浮点数。可用内置函数的完整概述随 Intel C++ Compiler 参考 [7] 提供。

在清单 3.1 中，我们展示了一个用于矩阵乘法 \(A \times B = C\) 的 C++ 程序，分别使用矩阵维度 \(m \times l\)、\(l \times k\) 和 \(m \times n\)。我们的运行时间比较表明，转置乘法（包括转置）相对于朴素实现的加速比最高可达一个数量级。我们现在希望通过基于 256 位寄存器的 AVX2 实现 SIMD 向量化，进一步提升标准 CPU 上转置矩阵乘法的运行时间。

```cpp
#include <cstdint> // uint32_t
#include <iostream> // std::cout
#include <immintrin.h> // AVX intrinsics
```

¹请注意，并非所有内置函数都直接映射到单条汇编指令，但可以使用多条汇编指令实现。尽管如此，内置函数通常提供可靠的高性能实现。

```cpp
void plain_tmm(float * A,
float * B,
float * C,
uint64_t M,
uint64_t L,
uint64_t N) {

for (uint64_t i = 0; i < M; i++) {
for (uint64_t j = 0; j < N; j++) {
float accum = float(0);
for (uint64_t k = 0; k < L; k++) {
accum += A[i*L+k]*B[j*L+k];
}
C[i*M+j] = accum;
}
}
}

void avx2_tmm(float * A,
float * B,
float * C,
uint64_t M,
uint64_t L,
uint64_t N) {
for (uint64_t i = 0; i < M; i++) {
for (uint64_t j = 0; j < N; j++) {
__m256 X = _mm256_setzero_ps();
for (uint64_t k = 0; k < L; k += 8) {
const __m256 AV = _mm256_load_ps(A+i*L+k);
const __m256 BV = _mm256_load_ps(B+j*L+k);
X = _mm256_fmadd_ps(AV, BV, X);
}
C[i*M+j] = hsum_avx(X);
}
}
}
```

清单 3.2：两个用于转置矩阵乘法的 C++ 函数：plain_tmm（顺序非向量化版本）和 avx2_tmm（AVX2 向量化版本）。

清单 3.2 展示了两个用于转置矩阵乘法计算的 C++ 函数：plain_tmm 是一种简单的顺序非向量化实现，而 avx2_tmm 是一个 AVX2 向量化实现。我们首先需要包含 immintrin.h 头文件，以构建使用内置函数的应用程序。内层循环计算 A 的第 i 行和 B 的第 j 行的标量积。向量化函数同时对 A 和 B 中的八个值进行操作，而其非向量化对照体仅对单个元素进行操作。命令 _mm256_load_ps(A+i*L+k) 和 _mm256_load_ps(B+j*L+k) 从矩阵 A 和 B^T 中加载八个连续的单精度浮点数到 256 位寄存器 AV 和 BV 中。请注意，此内置函数仅从对齐内存地址加载数据。因此，我们需要保证两个矩阵实际上已分配在 32 字节边界上。这可以例如通过 _mm_malloc 命令实现：

![](img/060e94bd0995d0022741c9074160fafb_69_0.png)

**图 3.11** 清单 3.2 内层循环中使用的 _mm256_fmadd_ps(AV,BV,X) 内置函数示意图。

```cpp
auto A = static_cast<float*>(_mm_malloc((M+L)*sizeof(float), 32));
auto B = static_cast<float*>(_mm_malloc((N+L)*sizeof(float), 32));
```

然后，内置函数 _mm256_fmadd_ps(AV,BV,X) 将 AV 的八个浮点数与 BV 的八个浮点数相乘，并将每个乘积加到向量 X 中存储的值上（如图 3.11 所示）。内层循环结束时，X 存储八个部分标量积。然后通过调用用户定义的函数 hsum_avx(X)（其实现留作第 3.3 节的练习）对这八个值进行水平求和，以生成完整的标量积。

在 Intel i7-6800K CPU 上使用矩阵维度 m = 1024, l = 2048, n = 4096 实际运行我们的程序，产生以下运行时间：

```
# elapsed time (plain_tmm): 2.12992
# elapsed time (avx2_tmm): 2.133s
```

因此，我们的 AVX2 版本相对于非向量化实现实现了约 5.8 倍的加速比，清楚地展示了在标准 CPU 上进行 SIMD 计算的优势。到目前为止，仅使用了 CPU 的一个核心。因此，可以采用多线程基于 MIMD 并行性进一步减少运行时间。例如，在我们的超线程 6 核 i7-6800K CPU 上使用 12 个线程并行化 avx2_tmm 函数的外层循环，将运行时间缩短了 6.7 倍：

```
# elapsed time (avx2_tmm_multi): 0.317763s
```

总之，如果考虑数据布局转换、向量化和多线程，我们可以在消费级 CPU 上相对于朴素基准实现实现两个数量级的总体加速比。请注意，函数 avx2_tmm_multi 的实现使用 OpenMP 进行多线程，您将在第 6 章详细了解。

## AOS 和 SOA

为了利用 SIMD 并行性的能力，通常需要修改所用数据结构的布局。在本小节中，我们研究存储序列记录的两种不同方式，其中每条记录由（固定）数量的元素组成：

![](img/060e94bd0995d0022741c9074160fafb_70_0.png)

**图 3.12** 八个 3D 向量集合的 AoS 和 SoA 内存布局比较：(x0, y0, z0), ..., (x7, y7, z7)。

- **AOS（结构数组）** 仅将记录连续存储在单个数组中。
- **SOA（数组结构）** 为每个维度使用一个数组。每个数组仅存储关联元素维度的值。

作为案例研究，我们使用一组 n 个实值 3D 向量（即每个向量具有 x、y 和 z 坐标）来比较 AoS 和 SoA 的 SIMD 友好性。相应的 AoS 定义如下：

```cpp
auto xyz = new float[3*n];
```

相应的 SoA 定义如下：

```cpp
auto x = new float[n];
auto y = new float[n];
auto z = new float[n];
```

图 3.12 说明了 3D 向量集合的 AoS 和 SoA 内存布局。

我们现在想要归一化每个向量；即，我们想要将每个向量 ui = (xi, yi, zi) 映射为

$$\hat{v}_i = \frac{v_i}{||v_i||} = \left( \frac{x_i}{\rho_i}, \frac{y_i}{\rho_i}, \frac{z_i}{\rho_i} \right) \text{ where } \rho_i = \sqrt{x_i^2 + y_i^2 + z_i^2} . \quad (3.3)$$

向量归一化是计算机图形学和计算几何中的常见操作。使用上述定义的在数组 xyz 中以 AoS 数据布局存储的 n 个 3D 向量，可以通过以下函数 plain_ao_s_norm 以简单的非向量化方式顺序执行此操作。

```cpp
void plain_ao_s_norm(float * xyz, uint64_t length) {
    for (uint64_t i = 0; i < 3*length; i += 3) {
        const float x = xyz[i+0];
        const float y = xyz[i+1];
        const float z = xyz[i+2];
```





float irho = 1.0f/std::sqrt(x*x+y*y+z*z);

xyz[i+0] *= irho;
xyz[i+1] *= irho;
xyz[i+2] *= irho;
}
}

不幸的是，基于 AoS 格式的 3D 向量归一化向量化效率相对较低，原因如下：

- 1. 矢量寄存器无法被完全占用；例如，对于 128 位寄存器和单精度浮点数，单个向量仅占用四个可用向量车道中的三个。
- 2. 求平方和（用于 plain_aoa_norm 中 irho 的计算）需要在相邻（水平）车道之间进行操作，从而仅得到一个用于逆平方根计算的值。
- 3. 扩展到更长的向量寄存器变得越来越低效。

相反，当 3D 向量以 SoA 格式存储时，SIMD 并行化更高效。以下函数 avx_soa_norm 使用三个数组 x、y 和 z 将 n 个向量存储在 SoA 数据布局中，以使用 AVX2 寄存器实现归一化。

```
void avx_soa_norm(float * x, float * y, float * z,
                  uint64_t length) {
    for (uint64_t i = 0; i < length; i += 8) {
        // aligned loads
        __m256 X = _mm256_load_ps(x+i);
        __m256 Y = _mm256_load_ps(y+i);
        __m256 Z = _mm256_load_ps(z+i);

        // R <- X*X+Y*Y+Z*Z
        __m256 R = _mm256_fmadd_ps(X, X,
                                   _mm256_fmadd_ps(Y, Y,
                                                   _mm256_mul_ps (Z, Z)));

        // R <- 1/sqrt(R)
        R = _mm256_rsqrt_ps(R);

        // aligned stores
        _mm256_store_ps(x+i, _mm256_mul_ps(X, R));
        _mm256_store_ps(y+i, _mm256_mul_ps(Y, R));
        _mm256_store_ps(z+i, _mm256_mul_ps(Z, R));
    }
}
```

在每次循环迭代中，八个向量会同时被归一化。这得益于 SoA 布局，其中数组 x[]、y[] 和 z[] 的每个车道存储向量的对应坐标，如图 3.12 所示，从而实现高效的 SIMD 实现。

![](img/060e94bd0995d0022741c9074160fafb_72_0.png)

**图 3.13** 将八个 3D 向量：(x0, y0, z0, ...)、(x7, y7, z7) 从 AoS 格式转置为使用 256 位寄存器的 SoA 格式。指示的寄存器名称对应于清单 3.3 中使用的变量。上半部分将向量元素加载到寄存器 M03、M14 和 M25 中。下半部分执行五次混洗操作，将向量存储到 256 位寄存器 x、y 和 z 中。每次混洗操作的指示编号对应于清单 3.3 中使用的混洗内部函数的顺序。

然而，某些应用程序仍然倾向于将其几何数据排列在紧凑的 AoS 格式中，因为其他操作可能受益于更紧密打包的向量。尽管如此，我们仍希望利用高效的基于 SoA 的 SIMD 代码。在这种情况下，使用 256 位寄存器的一种可能解决方案可按以下方式工作：

- 1. 使用三个 256 位寄存器，将存储在 AoS 格式中的八个连续 3D 向量转置为 SoA 格式。
- 2. 使用 SoA 格式执行向量化的 SIMD 计算。
- 3. 将结果从 SoA 格式转置回 AoS 格式。

AoS 和 SoA 之间的数据转置需要对值进行排列。一种可能的实现如图 3.13 所示。为了使用 AVX2 实现从 AoS 到 SoA 的图示数据重排，我们将利用以下三个内部函数：

- _mm256_shuffle_ps( __m256 m1, __m256 m2, const int sel): 根据存储在 sel 中的两个 4 位值（即四个 0 到 3 之间的数字）从 m1 和 m2 中选择元素，以放置在输出向量中。输出向量的前两个元素根据 sel 的前两个位对从 m1 的前四个元素中选择。第三和第四个元素根据 sel 的第三和第四个位对从 m2 的前四个元素中选择。输出向量中的第五到第八个元素以类似方式选择，但从 m1 和 m2 的第五到第八个元素中选择。例如，图 3.13 中的混洗操作“2”可以通过以下方式实现：

```
YZ = _mm256_shuffle_ps(M03, M14, _MM_SHUFFLE(1, 0, 2, 1));
```

其中，值 1 和 2 从 M03 的下半部分选择元素（即 y0、z0）和从上半部分选择 y4、z4，值 0 和 1 从 M14 的下半部分选择元素（即 y1、z1）和从上半部分选择 y5、z5。这些元素随后在 Y2 中组合，形成向量 (y0, z0, y1, z1, y4, z4, y5, z5)。

- __m256 _mm256_castps128_ps256(__m128 a): 将 128 位向量类型转换为 256 位向量。输出向量的下半部分包含源向量的值，上半部分未定义。
- __m256 _mm256_insertf128_ps(__m256 a, __m128 b, int offset): 根据偏移量将 128 位向量插入到 256 位向量中。例如，当将两个 128 位向量 M[0] 和 M[3]（分别存储元素 x0、y0、z0、x1 和 x4、y4、z4、x5）加载到单个 256 位 AVX 寄存器时，M03 可以通过以下方式完成：

```
M03 = _mm256_castps128_ps256(M[0]);
M03 = _mm256_insertf128_ps(M03 , M[3] , 1);
```

```
#include <random> // prng
#include <cstdint> // uint32_t
#include <cfloat> // std::cout
#include <immintrin.h> // AVX intrinsics

// timers distributed with this book
#include ".../../../include/hpc_helpers.hpp"

void aos_init(float * xyz, uint64_t length) {
  std::mt19937 engine(42);
  std::uniform_real_distribution<float> density(-1, 1);
  for (uint64_t i = 0; i < 3*length; i++) xyz[i] = density(engine);
}

void avx_aoa_norm(float * xyz, uint64_t length) {
  for (uint64_t i = 0; i < 3*length; i += 3*8) {
    // registers: NOTE: M is an SSE pointer (length 4)
    __m128 * M = (__m128 *) (xyz+i);
    __m256 M03, M14, M25;
    // load lower halves
    M03 = _mm256_castps128_ps256(M[0]);
    M14 = _mm256_castps128_ps256(M[1]);
    M25 = _mm256_castps128_ps256(M[2]);

    // load upper half halves
    M03 = _mm256_insertf128_ps(M03, M[3], 1);
    M14 = _mm256_insertf128_ps(M14, M[4], 1);
    M25 = _mm256_insertf128_ps(M25, M[5], 1);

    // everyday I'm shuffling...
    __m256 XY = _mm256_shuffle_ps(M14, M25,
        _MM_SHUFFLE(2,1,3,2));
    __m256 YZ = _mm256_shuffle_ps(M03, M14,
        _MM_SHUFFLE(1,0,2,1));
    __m256 X = _mm256_shuffle_ps(M03, M14,
        _MM_SHUFFLE(2,0,3,0));
    __m256 Y = _mm256_shuffle_ps(YZ , XY ,
        _MM_SHUFFLE(3,1,2,0));
    __m256 Z = _mm256_shuffle_ps(YZ , M25,
        _MM_SHUFFLE(3,0,3,1));

    // ========================================================================
    // SoA computation
    // ========================================================================

    // R = X*X + Y*Y + Z*Z
    __m256 R = _mm256_fmadd_ps(X, X,
        _mm256_fmadd_ps(Y, Y,
        _mm256_mul_ps (Z, Z)));

    // R = 1/sqrt(R)
    R = _mm256_rsqrt_ps(R);

    // normalize vectors
    X = _mm256_mul_ps(X, R);
    Y = _mm256_mul_ps(Y, R);
    Z = _mm256_mul_ps(Z, R);

    // ========================================================================
    // SOA2AoS: XXXXXX YYYYYY ZZZZZZZZ -> XYZXYZXYZXYZXYZXYZ
    // ========================================================================

    // everyday I'm shuffling...
    __m256 RXY = _mm256_shuffle_ps(X,Y,
        _MM_SHUFFLE(2,0,2,0));
    __m256 RYZ = _mm256_shuffle_ps(Y,Z,
        _MM_SHUFFLE(3,1,3,1));
    __m256 RZX = _mm256_shuffle_ps(Z,X,
        _MM_SHUFFLE(3,2,0,2));
    __m256 R03 = _mm256_shuffle_ps(RXY, RZX,
        _MM_SHUFFLE(2,0,2,0));
    __m256 R14 = _mm256_shuffle_ps(RYZ, RXY,
        _MM_SHUFFLE(3,1,2,0));
    __m256 R25 = _mm256_shuffle_ps(RZX, RYZ,
        _MM_SHUFFLE(3,1,3,1));
    // store in AoS (6x6x24)
    M[0] = _mm256_castps256_ps128(R03);
    M[1] = _mm256_castps256_ps128(R14);
    M[2] = _mm256_castps256_ps128(R25);
    M[3] = _mm256_extractf128_ps(R03, 1);
    M[4] = _mm256_extractf128_ps(R14, 1);
    M[5] = _mm256_extractf128_ps(R25, 1);
  }
}
int main () {
  const uint64_t num_vectors = 1UL << 28;
  const uint64_t num_bytes = 3*num_vectors*sizeof(float);
  auto xyz = static_cast<float*>(_mm_malloc(num_bytes , 32));
  aos_init(xyz, num_vectors);
  TIMERSTART(avx_aoa_normalize)
  avx_aoa_norm(xyz, num_vectors);
  TIMERSTOP(avx_aoa_normalize)
  _mm_free(xyz);
}
```

清单 3.3：通过即时转置为 SoA 格式并对结果进行逆转置，对存储在 AoS 格式中的 3D 向量数组进行向量化归一化。

使用转置到 SoA 格式对存储在 AoS 格式中的 3D 向量数组进行向量化归一化的代码如清单 3.3 所示。我们的解决方案一次转置八个后续 3D 向量。相应的函数 avx_aoa_norm 包含三个阶段：AoS2SoA、SoA 计算和 SoA2AoS。AoS2SoA 阶段首先使用上述内部函数 __mm256_castps256_ps128 和 __mm256_insertf128_ps，将四个后续向量元素的对加载到三个 256 位寄存器中，如图 3.13 上半部分所示。随后，我们应用五个 __mm256_shuffle_ps 操作来实现向量元素所需的混洗，如图 3.13 下半部分所示。然后可以按我们之前研究过的方式进行高效向量化的 SoA 计算。由于结果存储在 SoA 中，需要将其转置回 AoS 格式。这是由函数 SoA2AoS 部分中的六个相应混洗操作执行的。

在 Intel i7-6800K CPU 上使用 n = 2^28 个向量实际执行我们的 AVX 程序和相应的纯 AoS 程序，产生以下运行时间：

```
# elapsed time (plain_aoa_normalize): 0.718698s
# elapsed time (avx_aoa_normalize): 0.327667s
```

可以看出，尽管存在转置开销，向量化实现仍可实现约 2.2 的加速比。




## 展望

在本小节中，我们了解到数据布局及相关变换对于发挥 SIMD 处理的威力至关重要。进一步的示例包括栅格代码 [6] 和分子动力学模拟 [9]。我们还将一维 Jacobi 栅格的数据布局变换作为第 3.3 节的一个练习予以包含。

为了实现更高的性能，向量内建函数可以与多线程代码混合使用。我们将在第 6.5 节学习如何将 AVX 与 OpenMP 结合，以实现高效的 softmax 回归分类器。

除了使用内建函数之外，更多高级语言结构在 SIMD 编程中变得越来越流行。一个示例是 OpenMP 的 SIMD pragma，我们将在第 6.7 节了解它。此外，在第 8.1 节中学习的 CUDA 中的 warp 内建函数也基于 SIMD 概念。

### 3.3 附加练习

### 1. 卷积性能。

考虑一个主频为 2.5 GHz 的单核 CPU，每个时钟周期可执行八次单精度浮点运算。该 CPU 连接到一个峰值内存传输速率为 25.6 GB/s 的 DRAM 模块。它拥有一个大小为 256 KB、运行速度与寄存器相同的缓存。我们希望计算存储在主内存中的大小为 n x n 的二维图像 I 与大小为 (2k + 1) x (2k + 1) 的掩码 M 的卷积；即，我们希望计算一个大小为 n x n 的图像 C，使得

$C[x][y] = \sum_{i=-k}^k \sum_{j=-k}^k I[x+i][y+j] \times M[k-i][k-j] \text{ for all } 0 \le x, y \le n - 1.$

在上述方程中，如果 x + i < 0 或 x + i >= n 或 y + j < 0 或 y + j >= n，则设置 I[x + i][y + j] = 0。

- (i) 建立该系统计算大小为 256 x 256 的实值图像 I 与大小为 1 x 1 的掩码 M 的卷积时可实现性能的上界。

- (ii) 对于大小为 5 x 5 的掩码 M 执行相同操作。

- (iii) 如果 I 大得多于缓存，什么缓存策略比较好？

### 2. 缓存行与向量化。

考虑一个缓存行长度为 L = sizeof(float)*16 的 CPU，以及两个大小为 float^{N x N} 的方阵 A 和 B，每个矩阵的长度均为 N = 1024。在以下内容中，我们希望通过对所有 i, j ∈ {0, ..., N - 1} 的条目 C_ij = A_ij + B_ij 进行按索引处理来计算 C = A + B。

- (i) 计算函数 row_wise_add 中的总缓存未命中数：

```c
// row-major-order addition
void row_wise_add(float * A, float * B,
                  float * C, size_t N) {
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++)
            C[i*N+j] = A[i*N+j] + B[i*N+j];
}
```

- (ii) 对函数 col_wise_add 做同样的操作，并将结果与 (i) 进行比较。你认为哪个函数运行更快，为什么？

```c
// col-major-order addition
void col_wise_add(float * A, float * B,
                 float * C, size_t N) {
    for (int j = 0; j < N; j++)
        for (int i = 0; i < N; i++)
            C[i+N*j] = A[i+N*j] + B[i+N*j];
}
```

- (iii) 使用内建函数 _mm256_load_ps，您可以一次从对齐数组中加载八个 float 值并将其存储在局部变量 __m256 tmp 中。等效函数 _mm256_store_ps 用于将 tmp 写回原始数组。找出两个 __m256 类型变量相加的适当命令。之后，实现 row_wise_add 的 AVX 向量化变体。

- (iv) 比较 (i)-(iii) 中获得的运行时间。它们是否符合您的预期？

### 3. 分块矩阵乘法。

我们再次考虑矩阵乘法 A = B = C，使用的矩阵维度分别为 m x l、l x n 和 m x n。我们在本章中了解到，直接实现由于缓存未命中而性能不佳：

```c
void mat_mult_naive(float * A, float * B, float * C,
                    size_t m, size_t l, size_t n) {
    for (uint64_t i = 0; i < m; i++)
        for (uint64_t j = 0; j < n; j++) {
            float accum = 0;
            for (uint64_t k = 0; k < l; k++)
                accum += A[i*l+k] * B[k*n+j];
            C[i*n+j] = accum;
        }
}
```

减少缓存未命中的一种方法是将矩阵 A 和 B 分割为小的矩形块。两个此类块的乘法可以在缓存中执行，从而利用数据复用和空间局部性。将 mat_mult_naive 函数修改为分块矩阵乘法的缓存友好型实现。

### 4. 伪共享、加速比与效率。

再次考虑两个方阵 C = A + B 的加法。我们希望并行利用 P 个处理器。了解第 4.1 节中介绍的 C++ 线程模型的基础知识。

- (i) false_sharing.cpp 中的函数 false_sharing_add 生成 P 个线程，并为每个线程调用方法 add_interleaved 来计算总和。详细解释为什么会发生伪共享。相关摘录如下：

```cpp
// adds entries (threadID, threadID+P, ...)
void add_interleaved(float * A, float * B, float * C,
                     size_t N, size_t P, size_t ID) {
    for (int i = 0; i < N; i++)
        for (int j = ID; j < N; j += P)
            C[i*N+j] = A[i*N+j] + B[i*N+j];
}
```

```cpp
// spawns P threads and calls add_interleaved
// for each threadID
```

```cpp
void false_sharing_add(float * A, float * B, float * C,
                       size_t N, size_t P) {
    std::thread threads[P];
    for (int i = 0; i < P; i++)
        threads[i] = std::thread(add_interleaved,
                                 A, B, C, N, P, i);
    for (int i = 0; i < P; i++)
        threads[i].join();
}
```

- (ii) 编写一个新函数 coalesced_mem_add，仅使用合并内存访问，以大小为 N/p 的批次计算和 C = A + B。

- (iii) 测量 p ∈ {1, ..., P} 的不同值下的执行时间。计算随使用处理器数量 p 变化的加速比和效率。如果将 + 假设为单次浮点运算，您能获得多少 GFlop/s？讨论结果。

- (iv) 此任务为可选：使用向量化来改进获得的运行时间。

### 5. 用于最大值归约的循环展开。

以下（顺序）函数计算给定浮点数数组的最大值：

```cpp
float plain_max(float * data,
                uint64_t length) {
    float max = -INFINITY;
    for (uint64_t i = 0; i < length; i++)
        max = std::max(max, data[i]);
    return max;
}
```

函数 plain_max_unroll_2 和 plain_max_unroll_4 执行相同的计算，但分别将循环展开 2 倍和 4 倍：

```cpp
float plain_max_unroll_2(float * data,
                         uint64_t length) {
    float max_0 = -INFINITY;
    float max_1 = -INFINITY;

    for (uint64_t i = 0; i < length; i += 2) {
        max_0 = std::max(max_0, data[i+0]);
        max_1 = std::max(max_1, data[i+1]);
    }

    return std::max(max_0, max_1);
}

float plain_max_unroll_4(float * data,
    uint64_t length) {
    float max_0 = -INFINITY;
    float max_1 = -INFINITY;
    float max_2 = -INFINITY;
    float max_3 = -INFINITY;

    for (uint64_t i = 0; i < length; i += 4) {
        max_0 = std::max(max_0, data[i+0]);
        max_1 = std::max(max_1, data[i+1]);
        max_2 = std::max(max_2, data[i+2]);
        max_3 = std::max(max_3, data[i+3]);
    }

    return std::max(max_0, std::max(max_1, std::max(max_2, max_3)));
}
```

在 Intel i7-6800K CPU 上使用大小为 2^28 的向量执行这些函数会产生以下运行时间：

```
# elapsed time (plain_max): 0.230299s
# elapsed time (plain_max_unroll_2): 0.116835s
# elapsed time (plain_max_unroll_4): 0.0856038s
```

解释为什么展开后的函数快得多。

### 6. SIMD 中的横向求和。

我们在清单 3.2 中的转置矩阵乘法实现包含函数调用 hsum_avx(x)，用于对存储在 256 位寄存器 x 中的所有八个向量元素求和。请使用（AVX 和 SSE 的组合）内建函数提供 hsum_avx(x) 的实现。

### 7. 内建函数命名规范。

内建函数的命名（例如 _mm256_set_pd 或 _mm512_sll_epi32）起初可能有点令人困惑。请以一种方式描述内建函数的命名规范，使得仅通过查看其名称就能轻松（大约）判断该内建函数的作用。

### 8. 向量化的一维 Jacobi 栅格。

Jacobi 迭代是一种具有多种应用的重要方法。简单的一维 Jacobi 3 点栅格可以通过以下代码片段实现：


```cpp
for (uint64_t t = 0; t < T; t++) {
    for (uint64_t i = 1; i < N-1; i++) {
        B[i] = 0.33*(A[i-1] + A[i] + A[i+1]);
        for (uint64_t i = 1; i < N-1; i++)
            A[i] = B[i];
    }
}
```

第一个内层循环执行实际的模板计算，而第二个内层循环只是将输出数组复制到输入数组中，以供后续迭代使用。

- (i) 分析顺序代码中的数据依赖关系。
- (ii) 提出一种*数据布局变换*，以实现高效的向量化实现。
- (iii) 你的向量化实现需要哪些内置函数？

## 参考文献

- [1] L. Susan Blackford 等人，基本线性代数子程序更新集 (BLAS)，ACM 计算机数学软件事务 28 (2) (2002) 135–151。
- [2] Ulrich Drepper，每个程序员都应该了解的内存知识，http://people.redhat.com/drepper/cpumemory.pdf，2007。
- [3] Michel Dubois, Murali Annavaram, Per Stenström，并行计算机组织与设计，剑桥大学出版社，2012。
- [4] Michael J. Flynn，某些计算机组织及其有效性，IEEE 计算机汇刊 100 (9) (1972) 948–960。
- [5] John L. Hennessy, David A. Patterson，计算机体系结构：定量方法，Elsevier，2011。
- [6] Tom Henretty 等人，面向短向量 SIMD 架构的模板编译器，载于：第 27 届国际 ACM 超级计算机会议论文集，ACM，2013，第 13–24 页。
- [7] Intel，Intel C++ 编译器 17.0 开发者指南与参考，https://software.intel.com/en-us/intel-cplusplus-compiler-17-0-user-and-reference-guide（访问日期：10/24/2016）。
- [8] Neil B. MacDonald，SIMD 并行系统概述——AMT DAP、Thinking Machines CM-200 和 MasPar MP-1，并行计算研讨会，巴基斯坦伊斯兰堡 Quaid-i-Azam 大学，1992 年 4 月 26 日至 30 日，Cescere，1992。
- [9] Simon J. Pennycook 等人，使用 Intel® Xeon® 处理器和 Intel® Xeon Phi 协处理器探索分子动力学中的 SIMD，载于：2013 年 IEEE 第 27 届国际并行与分布式处理研讨会 (IPDPS)，IEEE，2013，第 1085–1097 页。
- [10] Patrice Quinton, Yves Robert，收缩算法与架构，Prentice Hall，1991。

## 4 C++11 多线程

### 摘要

在过去十年中，由于基于硅的半导体存在难以克服的架构限制，现代 CPU 的单核性能一直停滞不前。一方面，制造工艺从几微米缩小到几纳米（缩小了三个数量级）的历史性进程在未来无法以任意速度继续。这可以用纳米尺度物理学所依据的量子力学中出现的去定域化效应来解释。另一方面，集成电路的功耗对电压呈平方依赖，对频率呈线性依赖。因此，从能耗角度来看，显著提高 CPU 频率是不可行的。因此，我们不能指望单线程程序在未来硬件上运行得更快，除非考虑对多个处理单元进行并行化。可以说，免费的午餐已经结束了。未来的运行时间改进必须通过使用多个处理单元来实现。历史上，已有多个基于 C 和 C++ 的库支持多个 CPU 核心上的多线程。POSIX 线程（简称 PThreads）在 Linux/UNIX 世界中占据主导地位数十年。某些 Windows 版本曾提供 POSIX 兼容层，但在较新的 Windows 版本中已被弃用，转而采用 Microsoft 自家的线程 API。Intel 的线程构建块（TBB）是另一种流行的实现。这种异构的软件环境使得在 C 或 C++ 中编写平台可移植的代码变得困难。随着 C++11 及其新颖线程 API 的发布，终于可以在 C++ 中编写平台无关的代码，该代码既得到 Linux/UNIX 世界的编译器支持，也得到 Windows 生态系统的支持，而无需依赖 Intel TBB 等第三方库。因此，本章关于多线程的方法基于现代 C++11 和 C++14 方言。

### 关键词

多线程, C++, C++11, 线程生成, 竞态条件, Promise, Future, 死锁, 任务并行, 异步任务, 静态调度, 矩阵向量乘法, 线程分布, 闭包, 伪共享, 缓存行, 负载均衡, 动态调度, 互斥锁, 条件变量

### 目录

- 4.1 多线程简介（Hello World） .................................................................... 78
- 多线程与多进程的区别 ............................................................ 78
- 线程生成与加入 .................................................................................................... 79
- 我们的第一个多线程程序 ................................................................................................ 81
- 4.2 处理返回值（斐波那契数列） .................................................................... 83
- 传统方式 ................................................................................................................... 83
- 使用 Promise 和 Future 的现代方式 ............................................................................ 85
- 异步方式 .................................................................... 90
- 4.3 基于静态分布的调度（矩阵向量乘法） ............ 92
- 顺序程序 .................................................................... 93
- 线程的块分布 ........................................................... 97
- 线程的循环分布 .......................................................... 100
- 伪共享 ................................................................................. 101
- 线程的块-循环分布 ................................................... 104
- 4.4 处理负载不均（全对距离矩阵） ............................ 106
- 静态调度 .............................................................................. 109
- 动态块-循环分布 ..................................................... 112
- 4.5 使用条件变量信号线程（乒乓球） ......................... 115
- 模拟一个睡觉的学生 ............................................................... 116
- 使用条件变量玩乒乓球 ........................................... 118
- 使用 Future 和 Promise 进行一次性同步 ................................ 119
- 4.6 对隐式可枚举集进行并行化（线程池） .................... 122
- 隐式可枚举集 ................................................................ 122
- 线程池的用例 ............................................................... 123
- 简单线程池实现 .................................................... 126
- 4.7 附加练习 .................................................................... 131
- 参考文献 ...................................................................................... 133

### 4.1 多线程简介（Hello World）

在本章中，你将学习如何使用 C++ 编程语言的现代 C++11 和 C++14 方言编写多线程程序。这包括基于简单并行计算模式的基本应用、异步任务并行，以及使用高级同步和线程间信号技术的示例。

### 多线程与多进程的区别

在开始编码之前，让我们简要总结多线程的基本概念，并讨论其与一种称为多进程的相关范式之间的差异。多线程和多进程范式在硬件层面上的历史区别可以总结如下：

- 多进程通过将程序并行化到多个计算单元（例如 CPU 核心）来利用不同 CPU 核心的冗余资源（如寄存器和算术逻辑单元 ALU）以加速计算。
- 多线程共享单个核心或多个核心的硬件资源（如缓存和 RAM），以避免未使用资源的空闲。

上述两个定义并非互斥，这往往是混淆的主要原因。多线程程序可以但不一定需要利用不同的 CPU 核心，因此视情况而定，也可能符合多进程的定义。此外，多进程并未明确排除使用共享资源，因此可以在多线程场景中实现，但也可能采用通过套接字进行的重量级进程间通信，或



消息传递接口。更复杂的是，一些作者专门使用术语（硬件）线程，用于CPU核心为每个线程表现出冗余处理流水线的情况，以及超线程，由Intel创造，当一个核心有能力基于复杂调度策略在同一处理流水线中处理独立任务时。

从编程角度来看，好消息是我们不必关心这些技术细节，因为现代操作系统（OS）将在同一CPU核心上执行的硬件线程和超线程，以及不同CPU核心上的线程，一视同仁。例如，Xeon E5-2683 v4 CPU提供16个具有超线程能力的物理核心，操作系统将其视为32个独立核心。这并不意味着我们可以期望32倍的加速比，但在编程期间我们不需要人为区分硬件线程和超线程。

## 产生与连接线程

系统进程的主线程可以产生任意数量的软件线程。甚至可以在已产生的线程内部递归地产生线程。实际并发运行的线程数量应调整为大致与系统的物理核心数量匹配，因为如果线程数量超过可用核心数量，操作系统可能会使用昂贵的上下文切换来串行化其执行。这种行为称为超额订阅，应予以避免以防止性能下降。

所有线程共享父系统进程的资源，即，它们可以访问相同的内存空间。这很有利，因为线程可以以低延迟产生，并受益于使用共享寄存器和数组进行轻量级线程间通信。线程的缺点是，一个线程可以轻易窥探另一个线程的数据。例如，假设我们想要编程一个支持独立标签页的网络浏览器。当为不同标签页使用线程时，恶意网站或插件可能访问另一个标签页的敏感信息，甚至导致整个应用程序崩溃。因此，应该使用具有独立内存空间的独立系统进程来实现安全关键型应用程序，如流行的Google Chrome浏览器所做的那样。总而言之，线程是一种轻量级共享内存机制，用于在单个系统进程的内存空间内进行并发执行，与在分布式内存上运行并通过套接字等重量级通道通信的独立系统进程形成对比。基于进程的并行化方法在第9章（介绍消息传递接口MPI）和第10章（处理统一并行C++）中详细讨论。

在产生若干线程后，你可能会问如何以适当的方式终止它们。主线程的指令流与已产生线程中完成的工作独立地继续，直到我们到达主函数的末尾。为了确保所有已产生的线程都已完成工作，我们必须在主进程中等待它们。这是通过调用join来完成的。或者，可以分离线程，即，主进程在终止时杀死它们而不等待它们。后者需要谨慎对待，因为我们无法保证分离的线程已完成其工作。在最坏的情况下，你可能会得到部分写入的文件或通过网络发送的不完整消息。总而言之，我们需要关注四件事：

- 1. 每个线程只能被连接或分离一次。
- 2. 已分离的线程不能被连接，反之亦然。

![](img/060e94bd0995d0022741c9074160fafb_84_0.png)

图4.1 多线程程序的示例工作流程。首先，我们产生一个线程d并立即将其分离。该线程执行一些工作，直到在程序结束时被终止（4）。其次，五个线程t_i被并发产生以处理一些数据。第三，主线程通过连接它们来等待它们完成。第四，我们到达程序的末尾，导致主线程和所有分离线程终止。代码、数据和文件句柄在各自的作用域内被所有线程共享。

- 3. 已连接或已分离的线程不能被重复使用。
- 4. 所有线程必须在其声明的作用域内被连接或分离。

忽略上述规则可能导致程序提前终止。关于最后一条规则，你必须意识到，在离开线程声明的作用域时，不会隐式地连接或分离线程。图4.1展示了执行线程产生、连接和分离的典型工作流程。

关于分离线程，最后做一个说明。在实践中，没有非平凡同步的分离线程缺乏良好的用例。一些作者认为[4]，线程应该始终被分离，因为沿着所有可能的执行路径跟踪它们以最终连接它们可能很困难。支持分离线程的另一个论点是，非分离线程由操作系统保持活动，直到有人连接它们，这可能会使性能分析复杂化。然而，本书中的示例专门产生固定数量的线程，这些线程易于跟踪和连接。没有任何同步的分离线程场景的实际用例是，一个线程在运行时监控我们的应用程序，并偶尔将一些输出写入日志文件。尽管如此，我们将不得不处理可能不完整的日志条目，这些条目必须由错误感知的解析器稍后处理。简而言之，天真地使用分离线程实际上将你的问题委托给了其他人——在最坏的情况下：未来的你。在两种情况下，无论是可连接线程还是分离线程，程序员都必须

## 我们的第一个多线程程序

让我们开始编码。清单4.1中的Hello World示例产生四个线程，每个线程向命令行打印一条问候消息。

```
1 #include <cstdint> // uint64_t
2 #include <vector> // std::vector
3 #include <thread> // std::thread
4
5 // this function will be called by the threads (should be void)
6 void say_hello(uint64_t id) {
7 std::cout << "Hello from thread: " << id << std::endl;
8 }
9
10 // this runs in the master thread
11 int main(int argc, char *argv[]) {
12
13 const uint64_t num_threads = 4;
14 std::vector<std::thread> threads;
15
16 // for all threads
17 for (uint64_t id = 0; id < num_threads; id++)
18 // emplace the argument object in vector threads
19 // using argument forwarding, this avoids unnecessary
20 // move operations to the vector after thread creation
21 threads.emplace_back(
22 // call say_hello with argument id
23 say_hello, id
24 );
25
26 // join each thread at the end
27 for (auto& thread: threads)
28 thread.join();
29 }
```

清单4.1：使用四个线程的多线程Hello World示例。

上述源代码很简单。最初，我们为线程句柄预留一些内存。在我们的示例中，这是通过标准库中的空std::vector来完成的，它维护std::thread对象（见第14行）。随后，我们产生num_threads个线程，每个线程执行带有参数id的方法say_hello（第21–24行），并随后将它们存储在向量threads中。或者，我们可以使用向量threads的成员函数push_back隐式地移动线程对象：

```
threads.push_back(std::thread(say_hello, id));
```

我们需要显式存储线程句柄，以便能够在第28行的连接阶段第二次访问它们。该程序可以使用符合C++11标准的编译器（此处为GCC 5.4.0）在命令行上编译：

```
g++ -O2 -std=c++11 -pthread hello_world.cpp -o hello_world
```

编译器标志-O2激活标准代码优化，-std=c++11启用对C++11的支持，-pthread添加基于PThreads库的多线程支持。值得注意的是，Linux/Unix生态系统中的C++11多线程API只是传统PThreads库的包装器。因此，我们可以编写符合现代C++标准的代码而不牺牲性能。我们的程序的输出是四条问候消息，打印顺序可能是随机的：

```
Hello from thread: 3
Hello from thread: 1
Hello from thread: 0
Hello from thread: 2
```

最后，让我们简要讨论所使用的数据结构和方法。线程句柄也可以存储在传统动态数组中：

```
std::thread * threads = new std::thread[num_threads];
```

它必须在程序结束时使用delete [] threads;手动释放。std::vector的一个优点是，当离开关联作用域时，其析构函数会自动被调用，从而免除了我们手动释放内存以避免内存泄漏的负担。std::thread类的构造函数接受任意数量的参数。第一个参数对应被调用的函数，该函数应返回void，因为std::thread没有提供直接访问返回值的机制。其余参数枚举被调用函数的参数。请注意，我们必须显式指定函数模板的潜在模板参数，因为它们无法在编译时从参数列表自动推断。假设我们实现了一个函数模板say_hello<>，它接受任意整数类型作为线程标识符：

```
template <typename index_t>
void say_hello(index_t id) {
    std::cout << " Hello from thread: " << id << std::endl;
}
```

say_hello的模板参数现在必须在线程启动时显式指定：

```
std::thread my_thread_handle(say_hello<uint64_t>, id);
```

在第28行的最后一个循环中，我们连接所有已产生的线程。线程对象的正确数据类型自动确定。这是通过auto关键字实现的，它从右侧的容器对象std::vector<std::thread> threads推断相应的元素类型（std::thread）。由于std::thread类型的对象是移动-only（即不可复制）的，我们必须使用引用类型auto&。尽管如此，线程可以使用std::move移动，如下所示：

```
std::thread yang(some_function);
auto ying = std::move(yang);
ying.join();
```

请注意，在从yang移动到ying之后，我们不能再安全地访问yang。天真的复制auto ying = yang;会导致编译时失败。然而，声明引用auto& ying = yang;是允许的操作。在后一种情况下，ying和yang引用同一个对象。常量引用const auto& ying = yang;不建议，因为join不是std::thread的const成员函数。





### 4.2 处理返回值（斐波那契序列）

线程可以执行带有任意参数和返回值的函数。然而，线程对象并未提供直接访问返回值的方式。这种行为在我们的 Hello World 示例中可能是可以接受的，但它将我们的代码限制在“发射即遗忘”场景中，即我们启动一定数量的线程来执行某些工作而不提供任何反馈。本节讨论了适用于带有返回值的函数的不同方法。为简单起见，我们选择了一个基本的标量函数，它迭代计算第 n 个斐波那契数。斐波那契数列由隐式方程递归定义

$$a_n = a_{n-1} + a_{n-2} \quad \text{带初始条件} \quad a_0 = 0, a_1 = 1 \quad .$$ (4.1)

该序列从 $n = 0$ 开始逐步求值，产生众所周知的系列 (0, 1, 1, 2, 3, 5, 8, 13, ...)。序列的单个项 $a_n$ 可以基于平方-乘法方法在 $\mathcal{O}(\log(n))$ 时间内更高效地计算，甚至在使用浮点运算时可达 $\mathcal{O}(1)$。斐波那契数及其密切相关的*黄金比例* $\phi = \lim_{n \to \infty} \frac{a_n}{a_{n-1}} = \frac{1+\sqrt{5}}{2}$ 在信息学和通用科学中无处不在。它们可用于构建哈希函数、分析 AVL 树平衡，同时也影响了建筑、艺术和音乐。用 C++ 语言编写的相应线性时间模板如清单 4.2 所示。

```cpp
template <
    typename value_t,
    typename index_t>
value_t fibo(
    value_t n) {
    // initial conditions
    value_t a_0 = 0;
    value_t a_1 = 1;

    // iteratively compute the sequence
    for (index_t index = 0; index < n; index++) {
        const value_t tmp = a_0; a_0 = a_1; a_1 += tmp;
    }

    return a_0;
}
```

清单 4.2：迭代计算第 n 个斐波那契数的基本函数模板。

接下来，我们通过为每个数字生成一个线程并随后将结果传回主线程，来并发计算斐波那契数。

### 传统方式

C 语言编程中的传统错误处理模型将函数的返回值保留给错误代码。一个示例是 `main` 函数，它返回一个整数以指示是否成功或不成功终止。因此，其他计算量通常通过参数列表中的指针传递，并在函数体内部进行操作。类似的方法适用于线程调用的函数：我们只需传递指向结果值的指针，并将计算值写入相关地址。相应的实现如清单 4.3 所示。

```cpp
#include <iostream> // std::cout
#include <cstdint> // uint64_t
#include <vector> // std::vector
#include <thread> // std::thread

template <
typename value_t,
typename Index_t>
void fibo(
value_t n,
value_t & result) {
value_t a_0 = 0;
value_t a_1 = 1;

for (index_t index = 0; index < n; index++) {
const value_t tmp = a_0; a_0 = a_1; a_1 += tmp;
}

*result = a_0;
}

// this runs in the master thread
int main(int argc, char *argv[]) {
const uint64_t num_threads = 32;
std::vector<std::thread> threads;

// allocate num_threads many result values
std::vector<uint64_t> results(num_threads, 0);

for (uint64_t id = 0; id < num_threads; id++) {
threads.emplace_back(
// specify template parameters and arguments
fibo<uint64_t, uint64_t>, id, &results[id])
}

// join the threads
for (auto& thread: threads)
thread.join();

// print the result
for (const auto result: results)
std::cout << result << std::endl;
}
```

清单 4.3：以传统方式传递返回值。

让我们讨论源代码。首先，我们在第 30 行声明一个 std::vector 来为 num_threads 个元素预留存储空间。其次，在生成线程期间传递向量中每个元素的地址（参见第 35 行）。最后，我们在 fibo 函数中用计算结果（第 20 行）调整指针地址处存储的值（第 11 行）。

请注意，在多线程场景中，由于所有线程共享同一内存空间，因此通过指针进行通信是可能的。尽管如此，你必须注意一个潜在的陷阱：第一个 for 循环（第 38 行）中通过指针传递的内存必须在线程执行期间保持持久。相比之下，在第一个 for 循环体内（第 33 行）定义的变量或对象会在每次迭代后立即销毁，因为我们离开了其作用域。因此，线程可能会在已释放的内存上操作，导致段错误。此外，我们必须确保在线程执行期间不从主线程中更改结果值，以避免潜在的竞争条件。总之，你必须保证在线程中操作的对象在执行期间保持存在，并且共享资源上没有数据竞争。

### 使用 Promise 和 Future 的现代方式

C++11 提供了一种专门为适应异步执行特性而设计的返回值传递机制。程序员可以定义所谓的 promise，这些 promise 将在未来被满足。这是通过一对绑定对象 s = (p, f) 实现的，其中 p 是状态 s 的可写视图（即 promise），可以将其设置为特定值。此信号步骤只能完成一次，因此称为“满足 promise”。对象 f（即 future）是状态 s 的可读视图，可以在 promise 发出信号后访问。因此，我们在 promise p 和 future f 之间建立了因果依赖关系，这可以作为生成的线程与调用主线程之间的同步机制。整个工作流程可以描述如下：

- 1. 我们通过首先为特定数据类型 T 声明一个 promise p 来创建状态 s = (p, f)，使用 `std::promise<T> p;`，随后通过 `std::future<T> f = p.get_future();` 获取相关的 future。
- 2. promise p 作为右值引用通过 `std::promise<T>&& p` 传递给被调用函数的签名。因此，p 必须使用 `std::move()` 从主线程移动到生成的线程。
- 3. promise p 在生成的线程体内通过使用 `p.set_value(some_value);` 设置相应值来满足。
- 4. 最后，我们可以在主线程中使用 `f.get()` 读取 future f。主线程会阻塞其执行，直到 f 被 p 发出信号。

请记住，状态 s = (p, f) 在生成的线程和主线程之间建立了非平凡的关系，因为两者共享同一对象 s 的不同视图 p 和 f。因此，当你尝试读取 future f 而从不满足 promise p 时，可能会导致程序死锁（参见图 4.2）。使用 promise 和 future 的斐波那契示例的相应实现如清单 4.4 所示。请注意，promise 和 future 定义在 future 头文件中。

```cpp
#include <iostream> // std::cout
#include <cstdint> // uint64_t
#include <vector> // std::vector
```

![](img/060e94bd0995d0022741c9074160fafb_90_0.png)

图 4.2 使用 promise 及其关联 future 同步两个线程。

```cpp
#include <thread> // std::thread
#include <future> // std::promise/future

template <
typename value_t,
typename Index_t>
void fibo(
value_t n,
std::promise<value_t>&& result) { // <- pass promise

value_t a_0 = 0;
value_t a_1 = 1;
for (index_t index = 0; index < n; index++) {
const value_t tmp = a_0; a_0 = a_1; a_1 += tmp;
}
result.set_value(a_0); // <- fulfill promise
}

int main(int argc, char *argv[]) {
const uint64_t num_threads = 32;
std::vector<std::thread> threads;
// storage for futures
std::vector<std::future<uint64_t>> results;
```





```cpp
// for each thread
for (uint64_t id = 0; id < num_threads; id++) {

    // define a promise and store the associated future
    std::promise<uint64_t> promise;
    results.emplace_back(promise.get_future());

    // emplace the spawned thread
    threads.emplace_back(
        // move the promise to the spawned thread
        // note that promise is now moved elsewhere
        // and cannot be accessed safely anymore
        fibo_wait64_t, uint64_t, id, std::move(promise)
    );
}

// read the futures resulting in synchronization of threads
// up to the point where promises are fulfilled
for (auto& result: results) {
    std::cout << result.get() << std::endl;
}

// this is mandatory since threads have to be either
// joined or detached at the end of our program
for (auto& thread: threads)
    thread.join();
}
```

## 清单 4.4: 使用 promise 和 future 传递返回值。

这段代码与清单 4.3 中传统的指针传递方式相似。首先，在第 30 行，我们为 num-threads 个 future 预留存储空间。其次，在第一个 for 循环体内为每个线程创建状态 s = (p, f)（参见第 36–37 行）。随后，将关联的 promise 作为值引用移动到生成的线程中。请注意，第 44 行之后 promise 将不再处于有效状态，因此无法再安全访问。第三，在 fibo 函数体内（第 21 行）通过将 promise 设置为计算值 a_0 来完成结果。第四，在主线程中（第 51 行）通过调用 get() 读取 future。主线程会等待所有 future 被触发，从而强制同步直到 promise 被完成为止。更准确地说，线程的同步顺序与读取 future 的顺序完全一致。最后，程序结束时所有线程必须要么 join，要么 detach。在第一种情况下，会建立第二个屏障，等待所有线程终止。相比之下，在程序结束时 detach 线程并不能保证所有线程在完成 promise 后已处理完潜在工作。不过，在此处 detach 是一个可行的选择，因为函数 fibo 在完成 promise 后不再执行任何工作（参见第 21 行）。

此机制可应用于向主线程传递一个或多个值的函数。在多变量情况下，你可以直接在参数列表中传递多个 promise。不过，当只返回单个值时，上述方法似乎有些不便。幸运的是，C++11 提供了一种机制，可将函数转换为任务，并由相应的 future 对象处理返回值。future 头文件提供了 std::packaged_task 函数，可方便地构建任务对象。假设我们想要创建一个任务，该任务映射一个布尔函数 comp，用于判断某个浮点数 float value 是否小于给定的整数阈值 int64_t threshold：

```cpp
bool comp(float value, int64_t threshold) {
    return value < threshold;
}
```

任务现在可以以简单直接的方式创建和使用：

```cpp
// create the task and assign future
std::packaged_task<bool(float, int64_t)> task(comp);
auto future = task.get_future();

// call the task with arguments
task(value, threshold); // WARNING: this is sequential!

// access future object (either true or false)
std::cout << future.get() << std::endl;
```

所述方法的一个缺点是，你必须在 std::packaged_task 的模板参数中硬编码被调用函数的签名，而且这还会影响参数的类型。如果你想在同一个容器类中存储多个封装不同函数且参数不同的任务，这可能会成为问题。如果所有任务都具有相同的签名 void task(void)，与所分配的函数无关，那将更加方便。这可以通过清单 4.5 中所示的自制任务工厂函数模板来实现。

```cpp
#include <iostream>
#include <future>

template <
    typename Func,        // <-- type of function func
    typename... Args,     // <-- type of arguments arg0,arg1,...
    typename R            // <-- type of func(Args...): -> R
>
auto make_task(Func&& func,
    Args& ... args) -> std::packaged_task<R(void)> {
    // basically build an auxiliary function aux(void)
    // without arguments returning func(arg0,arg1,...)
    auto aux = std::bind(std::forward<Func>(func),
                         std::forward<Args>(args)...);

    // create a task wrapping the auxiliary function:
    // task() executes aux(void) := func(arg0,arg1,...)
    auto task = std::packaged_task<R(void)>(aux);

    // the return value of aux(void) is assigned to a
    // future object accessible via task.get_future()
    return task;
}
```

## 清单 4.5: 自制任务工厂函数模板。

函数模板 make_task 的第一个模板参数 Func 指定函数 func 的类型。第二个参数 ... Args 是可变参数，即我们可以传递零个或多个参数 args。args 左侧的三个点 ...（参见第 10 行）表示参数被打包（解释为单个实体）。相比之下，args 右侧的三个点 ...（参见第 15 行）表示参数被逐个解包。请不要被此记法弄混淆，可变参数模板只是向函数传递任意数量参数的一种花哨方式。¹ 例如，表达式 func(args...) 指的是前面示例中的 comp(value, threshold)。接下来，在第 14 行，我们创建一个辅助函数 aux，它使用 std::bind 来求值 func(args...)。请注意，aux 按设计不接受任何参数。之后，在第 19 行创建任务，并在第 23 行最终返回它。现在可以按如下方式使用任务工厂：

```cpp
// create the task and assign future
auto task = make_task(comp, value, threshold);
auto future = task.get_future();

// call the task with NO arguments
task(); // WARNING: this is sequential!

// alternatively spawn a thread and detach it
// std::thread thread(std::move(task)); thread.detach();

// access future object (either true or false)
std::cout << future.get() << std::endl;
```

诚然，源代码的可读性已显著提高。我们稍后将使用自定义的 make_task 工厂来实现一个维护任务队列的线程池。不过，它在我们的斐波那契示例中也很有用，该示例现在可以以清晰简单的方式编写（参见清单 4.6）。

```cpp
#include <iostream> // std::cout
#include <cstdint> // uint64_t
#include <vector> // std::vector
#include <thread> // std::thread
#include <future> // std::packaged_task

// fill in custom make_task factory here

// traditional signature of fibo without syntactic noise
uint64_t fibo(uint64_t n) {

uint64_t a_0 = 0;
uint64_t a_1 = 1;

for (uint64_t index = 0; index < n; index++) {
    const uint64_t tmp = a_0; a_0 = a_1; a_1 += tmp;
}
    return a_0;
}
int main(int argc, char *argv[]) {
    const uint64_t num_threads = 32;
    // storage for threads and futures
    std::vector<std::thread> threads;
    std::vector<std::future<uint64_t>> results;
    // creates tasks, store futures and spawn threads
    for (uint64_t id = 0; id < num_threads; id++) {
        auto task = make_task(fibo, id);
        results.emplace_back(std::get<0>(task));
        threads.emplace_back(std::move(task));
    }
    for (auto& result: results)
        std::cout << result.get() << std::endl;
    for (auto& thread: threads)
        thread.detach();
}
```

## 清单 4.6: 使用 packaged task 传递返回值。

## 异步方式

C++11 提供了另一种开箱即用的机制，即 std::async，它类似于我们的 make_task 工厂，用于方便地创建任务对象。std::async 命令使用专用线程或调用的主线程异步执行任务。任务创建和相应 future 的分配简单如下：

```cpp
auto future = std::async(fibo, id);
```

不幸的是，std::async 命令需要谨慎对待，因为尽管语法简单，但其行为可能非常反直觉。让我们简要列举与其使用相关的几个严重陷阱：

- 对 std::async 的天真调用不一定意味着会生成一个新线程。执行可能由调用线程执行。
- 如果不通过 future.get() 访问相应的 future，任务的执行可能会被无限期延迟。
- 如果不注意相应 future 的作用域，不同任务的执行可能会被串行化。

乍一看，这听起来相当糟糕。然而，上述每个问题都可以以简单直接的方式解决。首先，如果未另行指定，std::async 使用默认启动策略，其行为取决于实现。因此，被调用的函数（在本例中为 fibo）可能


在主线程上执行，也在派生的线程上随时执行。我们只能保证任务是异步执行的。这并不意味着它一定会被执行。从数学角度讲，我们只能依赖这样一个事实：两个或多个已发出的任务在执行顺序上是可交换的（如果被执行的话）。幸运的是，我们可以通过显式指定两种可能的启动策略之一来改变此行为：

- std::launch::async 会派生一个线程并立即执行任务。
- std::launch::deferred 以惰性求值方式在调用（同一）线程上执行任务，即在首次通过 get() 访问 future 时执行。

后者在我们想要委派一些计算任务而又事先不知道哪个结果会先被用到时可能很有用。这种行为在高性能计算环境中是徒劳的，因为在该环境中我们希望并发地利用所有可用 CPU 核心的全部计算能力。显然，在这种情况下我们应该使用 std::launch::async 策略。该策略可以作为第一个参数传递给 std::async 的重载变体：

```
auto future = std::async(std::launch::async, fibo, id);
```

相比之下，如果我们不通过 future.get() 访问 future，以下任务可能会被无限期推迟；因为惰性求值是按需执行的：

```
auto future = std::async(std::launch::deferred, fibo, id);
```

即使使用强制创建新线程的 std::launch::async 策略，我们仍可能遇到由隐式同步引起的串行化。特别是，当 future 的析构函数被调用时，任务会被同步。这发生在我们离开其声明作用域时。因此，以下代码将已发出的任务串行化：

```
for (uint64_t id = 0; id < num_threads; id++) {
    auto future = std::async(std::launch::async, fibo, id);
} // < here, the destructor of future is called
```

请注意，以下代码片段也是如此：

```
for (uint64_t id = 0; id < num_threads; id++)
    std::async(std::launch::async, fibo, id);
```

防止这种行为的唯一方法是在 for 循环体之外存储 futures。因此，对于没有返回值的方法，不建议使用 std::async，除非你打算浪费内存来存储仅产生 void 的 future 对象。我们的斐波那契示例可以使用上述技术重写如下：

```
1 #include <iostream> // std::cout
2 #include <cstdint> // uint64_t
3 #include <vector> // std::vector
4 #include <future> // std::async
5
6 // traditional signature of fibo without syntactic noise
7 uint64_t fibo(uint64_t n) {
8     uint64_t a_0 = 0;
9     uint64_t a_1 = 1;
10
11     for (uint64_t index = 0; index < n; index++) {
12         const uint64_t tmp = a_0; a_0 = a_1; a_1 += tmp;
13     }
14
15     return a_0;
16 }
17
18 int main(int argc, char *argv[]) {
19
20     const uint64_t num_threads = 32;
21     std::vector<std::future<uint64_t>> results;
22
23     // for each thread
24     for (uint64_t id = 0; id < num_threads; id++)
25         // directly emplace the future
26         results.emplace_back(
27             std::async(
28                 std::launch::async, fibo, id
29             )
30         );
31
32     // synchronization of spawned threads
33     for (auto& result: results)
34         std::cout << result.get() << std::endl;
35 }
```

## 列表 4.7：使用 std::async 传递返回值。

你可能已经注意到，无需为 std::thread 对象提供存储，因为它们完全隐藏在 std::async 的实现内部。

### 4.3 基于静态分布的调度（矩阵向量乘法）

在本节中，你将学习如何在任务数量远多于可用 CPU 核心数量的情况下，静态地调度 for 循环。特别是，我们将研究静态块分布、循环分布和块循环分布。此外，我们将讨论如何以优雅的方式向线程传递多个参数。这可以通过利用匿名函数（即所谓的 *lambda 表达式*）的捕获机制来实现。这些技术通过稠密矩阵向量积（DMV）来演示，DMV 是线性代数中的常见操作，在信息学和自然科学中有多种应用。值得注意的是，DMV 是神经网络、softmax 回归和离散马尔可夫链中的基本构建块。自然科学中的示例包括坐标系的线性变换、量子力学状态有限维近似的传播，以及一般线性系统的建模。

设 \( A \in \mathbb{R}^{m \times n} \) 为形状为 \( m \times n \) 的实值矩阵，\( x \in \mathbb{R}^n \) 为 n 维向量；那么 \( A \) 将 \( x \) 从 n 维向量空间线性映射到 m 维向量空间（即平行线被映射为平行线）。\( A \) 的元素将表示为 \( A_{ij} \)，其中索引 \( i \) 枚举行，\( j \) 指其列。乘积 \( b := A \cdot x \) 可以按坐标形式写成如下：

对 \( j \) 的求和可以针对每个固定索引 \( i \) 独立评估，从而总共进行 \( m \cdot n \) 次加法。因此，建议按由 \( i \) 枚举的 \( \mathcal{O}(m) \) 外层索引并行化矩阵向量积。另一种方法是使用经过 \( \mathcal{O}(\log(m)) \) 步的并行归约来并行化对 \( j \) 的内层求和。然而，后者在每个归约步骤后都涉及非平凡的同步，这会不必要地使本示例复杂化。

### 顺序程序

让我们先写下顺序程序。矩阵 \( A \) 和向量 \( x \) 与 \( b \) 存储在线性内存中。这里我们选择 `std::vector` 容器来存储这些值。列表 4.8 显示了相应的顺序源代码：

```
1 #include <iostream>        // std::cout
2 #include <cstdint>         // uint64_t
3 #include <vector>          // std::vector
4 #include <thread>          // std::thread (not used yet)
5
6 #include "..//include/hpc_helpers.hpp" // custom timers
7
8 // initialize A as Lower triangular matrix
// simulating prefix summation and vector x
// with consecutive values (0, 1, 2, 3, ...)
template <
  typename value_t,
  typename index_t>
void init(
  std::vector<value_t>& A,
  std::vector<value_t>& x,
  index_t m,
  index_t n) {
  for (index_t row = 0; row < m; row++)
    for (index_t col = 0; col < n; col++)
      A[row*n+col] = row == col ? 1 : 0;

  for (index_t col = 0; col < n; col++)
    x[col] = col;
}

// the sequential matrix vector product
template <
  typename value_t,
  typename index_t>
void sequentialMult(
  std::vector<value_t>& A,
  std::vector<value_t>& x,
  std::vector<value_t>& b,
  index_t m,
  index_t n) {
  for (index_t row = 0; row < m; row++) {
    value_t accu = value_t(0);
    for (index_t col = 0; col < n; col++)
      accu += A[row*n+col]*x[col];
    b[row] = accu;
  }
}

int main(int argc, char* argv[]) {
  const uint64_t n = 1000 << 15;
  const uint64_t m = 1000 << 15;
  TIMERSTART(overall)
  std::vector<uint64_t> A(m*n);
  std::vector<uint64_t> x(n);
  std::vector<uint64_t> b(m);
  TIMERSTOP(alloc)
  TIMERSTART(init)
  init(A, x, m, n);
  TIMERSTOP(init)
  TIMERSTART(mult)
  sequentialMult(A, x, b, m, n);
  TIMERSTOP(mult)
  TIMERSTOP(overall)
  // check if summation is correct
  for (uint64_t index = 0; index < m; index++)
    if (b[index] != index*(index+1)/2)
      std::cout << "error at position "
        << index << std::endl;
}
```

## 列表 4.8：顺序矩阵向量乘法

让我们讨论一下源代码。首先，我们从标准库中包含必要的头文件，以及随本书发布的用于方便时间测量的自定义 hpc_helpers.hpp 头文件。第 11 行的函数模板 init 在对角线下方用 1 填充矩阵 A，其他位置用 0 填充，以模拟前缀求和。向量 x = (0, 1, 2, ...) 用递增整数初始化。因此，我们期望 b = A · x 的条目 b_i 为从零到 i 的部分和。其次，第 29 行的函数模板 sequential_mult 通过连续计算 A 的第 i 行与向量 x 的标量积来处理实际的矩阵向量积。第三，我们在 main 函数中为矩阵 A 和向量 x 与 b 分配存储空间（参见第 55 行）。之后，我们使用 init 在第 61 行对它们进行初始化，最后在第 65 行执行矩阵向量积。该程序可以通过命令行调用以下命令编译：

```
g++ -O2 -std=c++11 matrix_vector.cpp -o matrix_vector
```

并在 Xeon E5-2683 v4 CPU 上执行时产生以下输出：

- # 耗时 (alloc): 2.74034s
- # 耗时 (init): 1.31006s
- # 耗时 (mult): 1.2569s
- # 耗时 (overall): 5.30746s

初始化阶段和乘法步骤运行时间相同，因为它们具有相同的理论时间复杂度 O(m · n)。然而，初始分配（参见第 55–57 行）似乎相当昂贵。这可以由 std::vector 的默认行为解释，其分配器通过调用构造函数或在普通旧数据类型的情况下设置默认值来初始化所有条目。然而，在我们的情况中，这完全没有必要，因为我们无论如何都会在 init 中初始化内存。不幸的是，除非你实现一个自定义分配器类，否则没有简单的方法来修复这个问题，但这远远超出了本书的范围。或者，你可以为普通旧数据类型编写一个类模板 no_init_t<T>，它包装所有运算符但将构造函数留空，如列表 4.9 的第 13 行所示。请注意，no_init_t 包装器是 hpc_helpers.hpp 头文件的一部分，并且必须在启用 C++14 支持的情况下编译。

```
#include <type_traits> // std::is_fundamental, ...

template<class T>
class no_init_t {
public:
  // check whether it is a fundamental numeric type
  static_assert(std::is_fundamental<T>::value &&
    std::is_arithmetic<T>::value,
    "must be a fundamental, numeric type");
  // do nothing
  constexpr no_init_t() noexcept { /* HERE WE DO NOTHING! */ }
  // convertible from a T
  constexpr no_init_t(T const v) noexcept: v_(v) {}
  // act as a T in all conversion contexts
  constexpr operator T () const noexcept { return v_; }
};
```




```
20	// negation on a value-level and bit-level
21	constexpr no_init_t& operator - () noexcept {
22	v_ = -v_; return *this;
23	}
24	
25	constexpr no_init_t& operator ~ () noexcept {
26	v_ = ~v_; return *this;
27	}
28	
29	// increment/decrement operators
30	constexpr no_init_t& operator ++ () noexcept {
31	v_++; return *this;
32	}
33	
34	constexpr no_init_t& operator ++ (int) noexcept {
35	v_++; return *this;
36	}
37	
38	constexpr no_init_t& operator -- () noexcept {
39	v_--; return *this;
40	}
41	
42	constexpr no_init_t& operator -- (int) noexcept {
43	v_--; return *this;
44	}
45	
46	// assignment operators
47	constexpr no_init_t& operator += (T v) noexcept {
48	v_ += v; return *this;
49	}
50	
51	constexpr no_init_t& operator -= (T v) noexcept {
52	v_ -= v; return *this;
53	}
54	
55	constexpr no_init_t& operator *= (T v) noexcept {
56	v_ *= v; return *this;
57	}
58	
59	constexpr no_init_t& operator /= (T v) noexcept {
60	v_ /= v; return *this;
61	}
62	
63	// bitwise assignment operators
64	constexpr no_init_t& operator &= (T v) noexcept {
65	v_ &= v; return *this;
66	}
67	
68	constexpr no_init_t& operator |= (T v) noexcept {
69	v_ |= v; return *this;
70	}
71	constexpr no_init_t& operator <<= (T v) noexcept {
72	}
73	private:
74	    T v_;
75	};
```

清单 4.9: 面向旧式数据类型的包装器类模板。

随后，您需要使用 no_init<uint64_t> 包装数据类型 uint64_t。

```
std::vector<no_init<uint64_t>> A(n*n);
std::vector<no_init<uint64_t>> x(n);
std::vector<no_init<uint64_t>> b(n);
```

并按如下方式使用 C++14 支持重新编译程序：

```
g++ -O2 -std=c++14 matrix_vector.cpp -o matrix_vector
```

相应的运行时间现在大幅减少，因为我们不再在初始化上花费双倍时间。分配现在基本上是免费的，初始化完全在 init 中执行：

```
# elapsed time (alloc): 1.80896e-05s
# elapsed time (init): 2.88586s
# elapsed time (mult): 1.29033s
# elapsed time (overall): 4.17636s
```

另一个可行的选项是使用动态数组而不是 vector。

```
uint64_t * A = new uint64_t[m*n];
```

它可以用 std::unique_ptr 包装，以避免手动释放内存。总之，您需要意识到标准库容器对象内存分配期间存在相当大的初始化开销。

## 线程的块分布

在实现了 DMV 的串行版本后，我们现在可以进行其并行化。如前所述，建议并行化矩阵 A 的各行 a_i 与向量 x 的个别标量积 b_i = (a_i|x)。与前一节中斐波那契示例不同，当时我们并发处理了少量任务，现在我们必须处理更高级别的并行性，因为行数 m = 2^15 = 32,768 显著高于可用 CPU 核心的数量。天真地生成 2^15 个线程会导致过度超额订阅，迫使操作系统使用昂贵的上下文切换对线程执行进行时间片切换。如果我们限制自己通过迭代生成少量线程来以小批量处理行，就可以避免这种情况。尽管如此，所述计算模式将在具有 p = 8 个 CPU 核心的机器上连续生成 m/p = 4096 组 p = 8 个线程，这涉及不可忽略的线程创建开销。

更好的方法是一次性生成 p 个线程，每个线程处理 m/p 行。如果 m 不是 p 的精确倍数（即 m%p != 0），每个线程至少应计算 ⌊m/p⌋ 个任务。我们定义

| 线程 0 | 线程 1 | ... | 线程 p - 1 |
|---|---|---|---|
| 0, 1, 2, 3 | 4, 5, 6, 7 | ... | m - 4, m - 3, m - 2, m - 1 |

图 4.3 静态块分布示例，为每个 p 个线程分配 c = 4 个连续任务，以便并发处理 p · c = m 个总任务。

分块大小为 c = ⌈m/p⌉。后者可以使用纯整数运算，通过以下用于安全整数除法的闭式表达式来表示：

SDIV(x, y) = ⌈(x + y - 1) / y⌉ ≥ x / y for all x, y ∈ ℝ⁺ . (4.3)

SDIV 宏在 hpc.helper.hpp 头文件中定义。此时，我们可以选择不同的分配策略，将矩阵 A 的 c 行分发给一个线程。一个明显的选择是在单个线程中计算 c 个连续行。这种模式称为具有分块大小 c = m / 4 的线程静态块分布。

在开始编码之前，让我们简要讨论一下必须传递给线程的参数。显然，我们应该传递矩阵 A 以及向量 x 和 b 及其对应的形状。此外，我们必须传递线程标识符 id。分块大小 c 以及相应分块的第一个和最后一个任务标识符，可以作为线程标识符 id、总线程数 p 和每个线程中矩阵形状 m × n 的函数即时计算。尽管如此，完整的参数列表 A、x、b、m、n、p 和 id 冗长得令人痛苦，导致代码几乎不可读。值得注意的是，线程标识符 id 是唯一必须显式按值传递的参数，因为它对每个线程都不同——其余参数可以作为引用传递或在共享作用域中访问。后者可以通过全局声明 A、x、b、m、n、p 来实现，但这从软件工程角度来看是不利的。或者，我们可以利用匿名函数（即闭包或 lambda）的捕获机制，以优雅的方式传递引用。例如，让我们声明一个名为 add_one 的 lambda 表达式，它递增给定的值 uint64_t v：

```cpp
auto add_one = [] (const uint64_t& v) { return v+1; };
```

匿名函数 add_one 可以在其声明作用域内像任何其他传统函数一样调用，例如 auto two = add_one(1)。值得注意的是，我们不能直接在 lambda 函数体（花括号内）中访问外部作用域中声明的变量或对象，即，以下代码片段会导致编译时错误：

```cpp
uint64_t w = 1;
// ERROR: w is not declared within the body of add_w!
auto add_w = [] (const uint64_t& v) { return v*w; };
```

可以使用 lambda 的捕获机制解决此问题。我们可以在尖括号内指定一个变量或对象列表，它们按值（=）或按引用（&）传递给闭包。

```
uint64_t w = 1; // w will be accessed inside lambdas

// capture w by value
auto add_w_0 = [w] (const uint64_t& v) { return v+w; };

// capture w by reference
auto add_w_1 = [&w] (const uint64_t& v) { return v+w; };

// capture everything accessed in add_w_2 by reference
auto add_w_2 = [&] (const uint64_t& v) { return v+w; };

// capture everything accessed in add_w_3 by value
auto add_w_3 = [=] (const uint64_t& v) { return v+w; };
```

在 DMV 的情况下，按引用自动捕获作用域（如 add_w_2 中所实现）是一个可行的选项：我们将线程标识符 id 作为 const 引用传递给参数，并通过在引用级别捕获整个作用域来无缝转移其余变量。请注意，按值捕获整个作用域（如 add_w_3 中所实现）不是一个可行的选项，因为它会对巨大的矩阵 A 执行冗余副本，并且还会将结果写入 b 的副本中，该副本无法在主线程的作用域中访问。使用静态块分布的并发 DMV 的最终实现出人意料地简单：

```
1 template <
2 typename value_t,
3 typename index_t>
4 void block_parallel_mult(
5 std::vector<value_t>& A,
6 std::vector<value_t>& x,
7 std::vector<value_t>& b,
8 index_t m,
9 index_t n,
10 index_t num_threads=8) {
11 // this function is called by the threads
12 auto block = [&] (const index_t& id) -> void {
13 // ^- capture whole scope by reference
14 // compute chunk size, lower and upper task id
15 const index_t chunk = SDIV(m, num_threads);
16 const index_t lower = id*chunk;
17 const index_t upper = std::min(lower+chunk, m);
18 // only computes rows between lower and upper
19 for(index_t row = lower; row < upper; row++) {
20 value_t accum = value_t(0);
21 for (index_t col = 0; col < n; col++)
22 accum += A[row*n+col]*x[col];
23 b[row] = accum;
24 }
25 };
26 // business as usual
```



```
31 std::vector<std::thread> threads;
32
33 for (index_t id = 0; id < num_threads; id++)
34     threads.emplace_back(block, id);
35
36 for (auto& t : threads)
37     t.join();
38 }
```

清单 4.10: 使用静态块分布的 DMV 模板。

让我们讨论一下代码。第 13 行中的闭包块对一组连续的行执行 DMV。由于 block 通过引用（通过 [&]）捕获整个作用域，我们可以访问变量和向量而无需显式传递它们。一个例外是线程标识符 id，它必须稍后作为参数传递，因为它在第 13 行尚未声明。在闭包内，我们首先使用安全整数除法计算块大小（第 17 行）。其次，我们继续计算初始行 lower（第 18 行）和相应的上界行（不包含）。请注意，如果 upper 超过最后一个块中的总行数，我们必须对其进行裁剪（第 19 行），因为 chunk 是 n/p 的高估。随后在 for 循环（第 22-27 行）中执行部分矩阵向量乘积。其余代码片段很简单：我们生成 num_threads 个线程调用闭包块，随后等待它们结束。请注意，由于锁定同步，此处分离不是可行的选项。块并行乘法在 Xeon E5-2683 v4 CPU 上使用八个线程执行时大约需要 230 ms。这对应于大约 5.6 的加速比和约 70% 的并行化效率。

## 线程的循环分布

或者，我们可以选择一种不同的线程分布，其中 c 个任务使用步长 p 分配给 p 个线程中的每一个。例如，线程 0 将连续处理任务 0、任务 p、任务 2p，依此类推。一般来说，线程 id 处理列表（任务 id、任务 id + p、任务 id + 2p，...），直到耗尽可用任务列表。按照这种循环方式，该分布模式称为线程的静态循环分布。图 4.4 可视化了所述的分配策略。

使用循环分布的闭包 DMV 的相应实现显示在清单 4.11 中。值得注意的是，代码变得更加简单，因为我们不需要显式计算块大小及其相关变量 lower 和 upper。行的循环分配完全由闭包中的第一个 for 循环处理，适用于任意数量的线程和行。所提供的并行化速度与块循环变体相同（≈ 230 ms，使用八个线程）。

```
template <
    typename value_t,
    typename Index_t>
    void cyclic_parallel_mult(
        std::vector<value_t>& A,
        std::vector<value_t>& x,
        std::vector<value_t>& b,
        index_t m,
```

| 线程 | 0 | 1 | 2 | ... | p-1 | 0 | 1 | 2 | ... | p-1 | ... |
| 任务 | 0 | 1 | 2 | ... | p-1 | p | p+1 | p+2 | ... | 2p-1 | ... |

**图 4.4** 使用步长 p 的循环方式为每个线程分配 c 个任务的静态循环分布示例。

```
index_t n,
index_t num_threads=8) {
// this function is called by the threads
auto cyclic = [&] (const index_t& id) -> void {
// indices are incremented with a stride of p
for (index_t row = id; row < m; row += num_threads) {
value_t accum = value_t(0);
for (index_t col = 0; col < n; col++)
accum += A[row*n+col] * x[col];
b[row] = accum;
}
};
// business as usual
std::vector<std::thread> threads;
for (index_t id = 0; id < num_threads; id++)
threads.emplace_back(cyclic, id);
for (auto& thread : threads)
thread.join();
}
```

清单 4.11: 使用静态循环分布的 DMV 模板。

## 伪共享

循环索引方案比块分布更容易实现，且速度相同。不过，我们必须注意一个常见陷阱。假设我们按如下方式实现闭包 cyclic：

```
// WARNING: This code fragment is suboptimal
auto cyclic = [&] (const index_t& id) -> void {
for (index_t row = id; row < m; row += num_threads) {
// initialize result vector to zero
b[row] = 0;
// directly accumulate in b[row]
for (index_t col = 0; col < n; col++)
    b[row] += A[row*n+col]*x[col];
};
```

乍一看，代码看起来等效，并且确实计算出正确的结果。与原始循环闭包的唯一区别是，我们将标量积的贡献直接累积到结果向量 b 中，而不声明专用寄存器 accum 来缓存中间结果。你可能会争辩说，这不应过度影响性能，因为现代 CPU 提供了旨在最大限度减少对附加 RAM 实际访问的复杂缓存策略。然而，在缓存分布的特定情况下，这一假设可能是错误的。

假设我们使用两个或多个线程执行循环 DMV，这些线程运行在同一 CPU 的不同核心上，每个核心都有自己的缓存层次结构，由低延迟片上内存实现，其速度比附加的片外 RAM 快几个数量级（且更昂贵 [2]）。为简化起见，我们进一步假设每个 CPU 核心只具有一个缓存级别（省略潜在的 L2 和 L3 缓存）。所有核心的缓存在整个 CPU 上都是一致的，即核心可以使用合适的缓存一致性协议相互将缓存条目标记为脏。将更改的缓存条目相互传播到对等缓存对于确保核心 A 不会重用之前被另一个核心 B 修改的过时值至关重要。因此，脏缓存条目必须在被核心 B 更新后，由核心 A 从慢速片外 RAM 重新加载。简而言之，如果至少一个核心修改了其关联缓存中驻留的值，随后该值从对等缓存读取，那么更新后的值必须通过慢速 RAM 进行通信。

理论上，使用循环 DMV 时永远不会发生这种情况，因为对 b[row] 的所有写入和读取操作都没有数据竞争，即每个线程专门操作自己的行列表。不过，出于性能考虑，缓存条目在实践中不是单独更新的，而是以若干字节的块形式更新。这些缓存行在现代 Intel CPU 上长度为 64 字节。因此，整个内存区域被标记为脏，这可能会使邻近值失效，尽管它们从未在对等缓存中被修改。

在我们的 DMV 实现中，结果向量 b 的类型为 uint64_t，占用八字节内存。因此，b 的 64/8 = 8 个连续条目驻留在同一缓存行中，尽管它们被八个不同的线程频繁访问。这种共享缓存行的过度失效在文献中称为伪共享。伪共享可能会极大地影响程序的运行时间。例如，对于 m = 8 行和 n = 2^27 列的循环 DMV，没有伪共享时大约需要 240 ms，有伪共享时大约需要 290 ms。这是超过 20% 的性能下降。

让我们用一个简短的代码片段来总结这一观察，该片段在最小示例中演示了伪共享：我们独立递增两个存储在结构体中的整数 xing 和 yang（参见清单 4.12）。请注意，使用 volatile 关键字（第 15 行和第 25 行）避免了对第 17 行、第 28 行和第 33 行的 for 循环的优化。如果不使用 volatile，编译器会简单地将 for 循环替换为 xing += 1 << 30; 和 yang += 1 << 30;。请注意，C++ 中的 volatile 关键字与 Java 编程语言中的目的和功能完全不同。特别是，它不保证对内存的原子访问或无竞争条件访问。

```
#include "..//include/hpc_helpers.hpp" // timers
#include <thread> // std::thread

// this is a 128-bit packed data structure that fits
// into a cache line of 64 bytes holding two integers
struct pack_t {
    uint64_t xing;
    uint64_t yang;
    pack_t() : xing(0), yang(0) {}
};

// sequentially increment the integers
void sequential_increment(
    volatile pack_t& pack) {
    for (uint64_t index = 0; index < 1UL << 30; index++) {
        pack.xing++;
        pack.yang++;
    }
}

// use one thread for each member of the packed data type
void false_sharing_increment(
    volatile pack_t& pack) {
    auto eval_xing = [&pack] () -> void {
        for (uint64_t index = 0; index < 1UL << 30; index++)
            pack.xing++;
    };

    auto eval_yang = [&pack] () -> void {
        for (uint64_t index = 0; index < 1UL << 30; index++)
            pack.yang++;
    };

    std::thread xing_thread(eval_xing);
    std::thread yang_thread(eval_yang);
    xing_thread.join();
    yang_thread.join();
}

int main(int argc, char* argv[]) {
    pack_t seq_pack;
    TIMERSTART(sequential_increment)
    sequential_increment(seq_pack);
    TIMERSTOP(sequential_increment)

    std::cout << seq_pack.xing << " " <<
```



```
<< seq_pack_yang << std::endl;
pack_t par_pack;
TIMERSTART(false_sharing_increment.increment)
false_sharing_increment(par_pack);
TIMERSTOP(false_sharing_increment.increment)
std::cout << par_pack.ying << " - "
          << par_pack.yang << std::endl;
}
```

清单 4.12：伪共享的最小示例。

相应程序的输出显示，使用伪共享时运行时间显著增加：

```
# elapsed time (sequential_increment): 0.542641s
1073741824 1073741824
# elapsed time (parallel_increment): 3.26746s
1073741824 1073741824
```

总之，请确保在并行使用多个线程时避免过度更新存储在同一缓存行中的条目。此外，尝试将中间结果缓存在寄存器中，以减少对缓存实体的更新频率，如在循环和块闭包中使用辅助变量 accum 所示。

## 线程的块循环分布

块分布和循环分布可以组合成所谓的块循环分布。这种方法为每个 p 个线程分配一个固定的 c 个任务块，由每个线程顺序处理。这样，我们最初分配 s := p * c 个任务进行并行处理。如果在第一轮中无法耗尽总共 m 个任务，即 m > s，我们只需以步长 s 重复上述过程。通俗地说，我们对固定长度 c 的块采用循环分布（参见图 4.5）。纯块分布和循环分布可以被视为块循环变体的特例。如果每个块选择一个元素，则 c = 1 的块循环分布对应于纯循环分布。相比之下，选择 c = ⌊m/p⌋ 实现了纯块分布。

参数 c 可用于调整分布的所需属性。在需要隐式负载均衡的许多异构任务的情况下，较小的 c 值是有益的，如下一节所示。但是，如果选择的 c 太小，则生成的内存访问模式可能表现出次优的缓存行为，甚至出现伪共享。相比之下，较高的 c 值对应于缓存友好的访问模式，但可能导致执行时间变化很大的异构任务出现负载不平衡。一个合理的折衷方案如下：我们选择 c 以覆盖一个完整的缓存行，即 32 位数据类型的 c = 16，64 位数据类型的 c = 8。结果，我们可以保证缓存友好的访问模式，同时提供高粒度的并行性，以避免潜在的负载不平衡。块循环 DMV 的相应实现如清单 4.13 所示。

| 线程 0 | 线程 1 | ... | 线程 p-1 | 线程 0 | 线程 1 | ... | ... | ... | ... | ... | ... |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1 | 2 | 3 | ... | s-2 | s-1 | s | s+1 | s+2 | s+3 | ... |

图 4.5 静态块循环分布示例，为每个线程分配 c = 2 个任务。块以循环方式执行，步长为 s = p · c。

```
template <
typename value_t,
typename index_t>
void block_cyclic_parallel_mult(
    std::vector<value_t>& A,
    std::vector<value_t>& b,
    std::vector<value_t>& c,
    index_t m,
    index_t n,
    index_t num_threads=8,
    index_t chunk_size=64/sizeof(value_t)) {
    // this function is called by the threads
    auto block_cyclic = [b] (const index_t& id) -> void {
        // precompute offset and stride
        const index_t offset = id*chunk_size;
        const index_t stride = num_threads*chunk_size;
        // for each block of size chunk_size in cyclic order
        for (index_t lower = offset; lower < m; lower += stride) {
            // compute the upper border of the block (exclusive)
            const index_t upper = std::min(lower+chunk_size, m);
            // for each row in the block
            for (index_t row = lower; row < upper; row++) {
                // accumulate the contributions
                value_t accum = value_t(0);
                for (index_t col = 0; col < n; col++)
                    accum += A[row+n*col]*b[col];
                b[row] = accum;
            }
        }
    };
    // business as usual
    std::vector<std::thread> threads;
    for (index_t id = 0; id < num_threads; id++)
        threads.emplace_back(block_cyclic, id);

    for (auto& thread : threads)
        thread.join();
}
```

清单 4.13：使用静态块循环分布的 DMV 模板。

块的枚举在外层 for 循环（第 21 行）中完成，使用步长为 s = p · c 的循环索引方案。对块中条目的访问在第二个 for 循环（第 27 行）中实现，步长为 1。第 31 行的最后一个 for 循环计算固定 row 值的标量积贡献。总之，块循环分布是最通用但也是源代码中最冗长的解决方案。有人可能会开玩笑说，除了并行硬件编程之外，高性能计算实际上是正确索引的艺术。

### 4.4 处理负载不平衡（全对距离矩阵）

上一节中的静态分布之所以被称为静态，是因为任务到线程的分配模式在程序启动时就已预先确定。这意味着我们事先仔细分析了问题，随后选择了合适的线程分布。如果处理某个任务所需的时间变化很大，这可能会变得困难。少数线程仍在处理其对应的任务块而其他线程已完成计算的情况称为负载不平衡。本节将向您展示如何使用静态和动态线程分布来平衡严重偏斜的工作分布。在我们的示例中，我们计算 MNIST 数据集 [3] 的全对距离矩阵。MNIST 包含 65,000 个手写数字，存储为形状为 28 × 28 的灰度图像，标签范围从零到九。图 4.6 描绘了 20 个典型样本。为我们的目的，我们将 m = 65,000 个图像中的每一个解释为具有 n = 784 个强度值的普通向量。假设我们将图像存储在形状为 m × n 的数据矩阵 Dij = x(i)j 中，其中 i 表示 m 个图像索引，索引 j 枚举每个图像的 n 个像素。

数据挖掘和机器学习中的常见任务是受监督分类和无监督聚类。众多分类算法，例如 k-近邻分类器（kNN）和支持向量机（SVM），以及 DBSCAN 和谱聚类等聚类算法，都依赖于全对距离信息。具体来说，我们关心所有实例对组合之间的距离/相似度 Δij = d(x(i), x(j))，其中所有 i, j ∈ {0, ..., m − 1}。使用的距离/相似度测度 d : Rn × Rn → R 可能是由 Lp-范数家族诱导的传统度量，如欧氏距离或曼哈顿距离，也可以由任何对实例对分配相似性概念的对称二元函数实现。后者的示例包括标量积、皮尔逊或斯皮尔曼相关系数等相关性测度以及互信息。此外，形状为 m × m 的矩阵 Δ 可用于构建 SVM 的核。流行示例包括线性核 Kij = (x(i) x(j)) 或基于径向基函数的核 Kij = exp(−1/(2σ^2) ||x(i) − x(j)||^2)。简而言之，有许多应用依赖于全对距离信息。

从理论角度来看，我们需要计算 R^n 中向量之间的 m^2 个距离/相似度分数。假设计算单个分数值需要 O(n) 时间，我们需要花费

![](img/060e94bd0995d0022741c9074160fafb_111_0.png)

图 4.6 MNIST 数据集中 20 个示例样本，该数据集包含 65,000 个手写数字。形状为 28 × 28 的图像作为普通向量嵌入到 ℝ^784 中。

渐进地需要 O(m^2 · n) 次操作来计算整个全对距离矩阵 Δ。请注意，其对角线以上的所有条目都由其对角线以下的对应条目确定，因为



$\Delta$ 是用于对称距离/相似度度量 $d(\cdot, \cdot)$ 的对称矩阵：
\(\Delta_{ii'} = d(x^{(i)}, x^{(i')}) = d(x^{(i')}, x^{(i)}) = \Delta_{i'i}\) 对所有 \(i, i' \in \{0, \dots, m-1\}\) 成立。(4.4)

因此，只需专门计算 \(\Delta$ 的下三角部分，随后将计算出的条目复制到对角线上方对应的位置即可。为简单起见，我们假设 \(d(\cdot, \cdot)$ 实现为平方欧氏距离：
\(d(x^{(i)}, x^{(i')}) := \|x^{(i)} - x^{(i')}\|^2 = \sum_{j=0}^{n-1} (D_{ij} - D_{i'j})^2\) . (4.5)

计算平方欧氏距离的全对距离矩阵的相应源代码如清单 4.14 所示。

```cpp
#include <iostream>       // std::cout
#include <cstdint>        // uint64_t
#include <vector>         // std::vector
#include <thread>         // std::thread (not used yet)
#include ".../include/hpc/helpers.hpp" // timers, no_init_t
#include ".../include/binary_10.hpp"   // load_binary
template <
    typename Index_t,
    typename value_t>
void sequential_all_pairs(
    std::vector<value_t>& mnist,
    std::vector<value_t>& all_pair,
    index_t rows,
    index_t cols) {
    // for all entries below the diagonal (i>l)
    for (index_t i = 0; i < rows; i++) {
        for (index_t l = 0; l < i; l++) {
            // compute squared Euclidean distance
            value_t accum = value_t(0);
            for (index_t j = 0; j < cols; j++) {
                value_t residue = mnist[i*cols+j] - mnist[l*cols+j];
                accum += residue*residue;
            }
            // write Dist(i,l)' = Dist(l,i)' = dist(i, i')
            all_pair[l*rows+i] = all_pair[i*rows+l] = accum;
        }
    }
}
int main() {
    // used data types
    typedef no_init< float> value_t;
    typedef uint64_t index_t;

    // number of images and pixels
    const index_t rows = 65000;
    const index_t cols = 28*28;

    // load MNIST data from binary file
    TIMERSTART(load_data.from_disk)
    std::vector<value_t> mist(rows*cols);
    load_binary(mist.data(), rows, cols,
    "./Data/Mnist/65000-28.32.32.bin");
    TIMERSTOP(load_data.from_disk)

    // compute all-pairs distance matrix
    TIMERSTART(compute_distances)
    std::vector<value_t> all_pairs(rows*rows);
    sequential_all_pairs(mist, all_pairs, rows, cols);
    TIMERSTOP(compute_distances)
}
```

### 清单 4.14: 全对距离矩阵的顺序计算。

让我们来讨论源代码。首先，我们在 main 函数中声明数据矩阵的形状（第 42–43 行），随后将 MNIST 数据集从磁盘加载到向量 mist 中（第 47–49 行）。其次，我们为全对距离矩阵预留内存并调用顺序函数来计算所有成对距离（第 54–55 行）。第三，我们为所有索引组合 \(i' \le i$（第 17–18 行）计算平方欧氏距离（第 22–27 行），最后将贡献写入全对距离矩阵（第 30 行）。该代码可以使用符合 C++14 标准的编译器编译：

```
g++ -O2 -std=c++14 -pthread all_pair.cpp -o all_pair
```

\(\Delta$ 的 \(65,000^2 \approx 4 \cdot 10^9$ 个条目在 Xeon E5-2683 v4 CPU 的单个核心上大约需要 30 分钟来计算。这花费了相当多的时间。使用对 \(\Delta$ 的行进行静态分布的简单并行化是可以设想的。然而，由于 \(\Delta$ 的对称性，在第 \(i$ 行中我们只需计算 \(i+1$ 个条目，而不是由 \(m$ 个条目组成的整行。不同行之间这种不均匀的工作分布可能导致次优调度。我们将在下文讨论使用线程静态和动态分布的不同并行化方法。

## 静态调度

纯块分布或具有大块大小的块循环分布等静态分布不适合此任务。设 \(T(i) = \alpha \cdot (i+1)$ 为计算第 \(i$ 行所需的时间，其中 \(\alpha > 0$ 为某个正常数，并且 \(0 \le t_0 < m - c$ 为线程在一个块中要处理的第一行，\(c > 0$ 为相应的块大小，那么计算整个块的总时间对 \(c$ 具有二阶依赖性，对 \(c$ 具有一阶依赖性，以及对乘积 \(i_0 \cdot c$ 具有依赖性，因为

F(i_0, c) := \sum_{l=0}^{c-1} T(i_0 + l) = \sum_{l=0}^{i_0+c-1} T(l) - \sum_{l=0}^{i_0-1} T(l) = a \left( \sum_{l=0}^{i_0+c-1} l - \sum_{l=0}^{i_0-1} l + c \right) = \frac{a(c + 2i_0 \cdot c + c^2)}{2}. (4.6)

这里我们使用了众所周知的等式 \(\sum_{l=0}^{k-1} l = \frac{k(k+1)}{2}$ 来得到 \(F(i_0, c)$ 的最终表达式。如果我们将块大小 \(c$ 设置为一个小常数，例如 2，即循环分布的情况（\(c = 1$），那么我们得到的总工作量 \(F(i_0, c)$ 与块标识符（其本身是 \(i_0$ 的线性函数）成线性比例。混合项 \(i_0 \cdot c$ 的影响随块大小增加而增大，即随着 \(c$ 值的增大，负载不平衡会加剧。最坏的情况是纯块分布，其中块大小最大（\(c = m/p$）。因此，我们应尽可能选择较小的 \(c$，以便大致使每个块的执行时间相等（参见图 4.7）。总之，在解决负载不平衡问题时，建议采用具有小块大小的静态调度。清单 4.15 显示了使用块循环分布的全对矩阵计算的并行实现。

![](img/060e94bd0995d0022741c9074160fafb_114_0.png)

图 4.7 三个线程使用块大小为 2 的块循环分布，作用于 12 x 12 全对距离矩阵。右侧的数字对应于块中距离度量计算的数量。

```cpp
template <
typename Index_t,
typename value_t>
void parallel_all_pairs(
std::vector<value_t>& mnist,
std::vector<value_t>& all_pair,
index_t rows,
index_t cols,
index_t num_threads=64,
index_t chunk_size=64/sizeof(value_t)) {

auto block_cyclic = [&] (const index_t& id) -> void {
// precondition offset and stride
const index_t off = id*chunk_size;
const index_t str = num_threads*chunk_size;

// for each block of size chunk in cyclic order
// for(index_t lower = off; lower < rows; lower += str) {
for (index_t i = off; i < rows; i += str) {
// compute the upper border of the block (exclusive)
const index_t upper = std::min(i+chunk_size, rows);

// for all entries below the diagonal
for (index_t i_row = i; i_row < upper; i_row++) {
for (index_t l = 0; l <= i_row; l++) {
// compute squared Euclidean distance
value_t accum = value_t(0);
for (index_t j = 0 ; j < cols; j++) {
value_t residue = mnist[i_row*cols+j] - mnist[l*cols+j];
accum += residue*residue;
}

// write Delta[i_row,l] = Delta[l,i_row]
all_pair[l*rows+i_row] = all_pair[i_row*rows+l] = accum;
} }
} };
};

// business as usual
std::vector<std::thread> threads;

for (index_t id = 0; id < num_threads; id++)
threads.emplace_back(block_cyclic, id);

for (auto& thread : threads)
thread.join();
}
```

### 清单 4.15: 使用静态块循环分布的全对矩阵模板。

在双路 Xeon E5-2683 v4 CPU（2 × 16 物理核心 + 超线程）上使用 64 个软件线程执行时，我们获得了以下取决于块大小 \(c$ 的执行时间和加速比（10 次运行的平均值）。前一小节中的顺序基准实现计算结果花费了 30 分钟。

| 块大小 c | 1 | 4 | 16 | 64 | 256 | 1024 |
|---|---|---|---|---|---|---|
| 时间 (s) | 44.6 | 45.0 | 45.6 | 49.9 | 57.0 | 78.5 |
| 加速比 | 40.5 | 40.0 | 39.5 | 36.1 | 31.6 | 22.9 |

实验验证了我们的理论考虑：增大块大小会导致更高程度的负载不平衡，从而导致更长的总执行时间。最坏情况 \(c = 1024$ 近似于纯块分布，其中 \(c = \lceil 65,000 / 64 \rceil = 1016$。

## 动态块循环分布

如上文所示，具有小块大小的静态调度对于大致平衡偏斜的工作分布很有用。然而，这种方法并不适用于任何情况。在上述示例中，我们基本上作弊了，因为我们事先知道了每个任务的显式时间依赖性 \(T(i)$，并且还可以利用块中执行的工作 \(F(i_0, c)$ 关于块位置 \(i_0$ 的单调性。具体来说，我们依赖于这样一个事实：两个相邻的块处理时间大约相同。一般来说，\(T(i)$ 因此 \(F(i_0, c)$ 可以是任何函数，其对枚举任务的索引可能具有指数依赖性。如果我们无法在程序启动时可靠地估计任务的运行时间，情况会更糟。

分支定界算法，如旅行商问题（TSP）、背包问题以及其他使用回溯方法的穷举约束图搜索算法，可以分解为执行时间高度变化的独立任务。其他示例包括对数据库或 Web 服务等连接媒体的事务，这些事务可能表现出高度变化的响应时间（某些查询比其他查询困难得多）。让我们用一个简单的玩具模型来演示这一点。假设我们需要使用两个处理器处理四个任务 a、b、A、B。小写任务比大写任务小十倍，即 \(T(A) = T(B) = 10 \cdot T(a) = 10 \cdot T(b) = 10$ 秒。最优调度将把任务 {A, a} 分配给线程 0，将 {B, b} 分配给线程 1，从而得到总并行运行时间为 11 秒。尽管如此，我们也可能得到最坏情况调度，例如 {a, b} 和 {A, B}，计算需要 20 秒。不幸的是，我们无法使用静态分布排除这种调度，因为我们对任务没有先验信息，即在程序启动时它们对我们来说是不可区分的。我们可以使用贪心按需分配策略来解决这个问题。假设线程 0 开始处理任务 A，线程 1 从 b 开始。在 1 秒内处理完 b 后，线程 1 没有工作可做，并贪婪地选择下一个任务：假设是 a。当线程 0 仍在计算 A 时，线程 1 随后选择剩余任务 B。生成的最坏情况按需调度 {A} 和 {b, a, B} 仅需 12 秒即可完成，与静态最坏情况调度的 20 秒形成对比。

运行时任务分配称为动态调度，可以按任务基础或如前面所示在块级别上实现。前者可以被视为后者在 \(c = 1$ 时的特例。关于静态分布中块大小的相同观察也适用于动态分布。对于高度偏斜的工作分布，较小的块大小更有利。请注意，即使事先知道任务的执行时间，确定最优调度也是固有的难题。因此，动态分配策略仅仅是改进静态调度的启发式方法。





在以下内容中，我们将改进用于计算全对矩阵 $\Delta$ 的静态块循环方法，以动态选择行块，直至耗尽所有行列表。这是通过全局可访问的变量 `global_lower` 实现的，它表示当前正在处理的块的第一行。每当一个线程没有工作可做时，它会读取 `global_lower` 的值，随后将其增加块大小 $c$，最后处理该块的相应行。如果 `global_lower` 大于或等于待处理行数 $m$，则所有线程终止。但是，我们必须意识到全局变量在所有线程之间共享，这可能导致在按 $c$ 增加时出现竞态条件。因此，我们必须确保对 `global_lower` 的访问是互斥的，以保证结果正确。

C++11 提供了一种机制，以互斥方式将临界区的执行限制在某个线程中：即所谓的 **互斥量**。互斥量可以由特定线程锁定，即后续代码片段只能由发出请求的线程执行，直到互斥量被释放。在被锁定期间，互斥量不能被其他线程锁定或解锁，其他线程必须等待其释放，从而导致线程的隐式同步。通俗地说，互斥量用于在并行上下文中将某些代码部分串行化，以确保对共享信息的安全操作。互斥量在 mutex 头文件中定义。基本上，你所要做的就是定义一个全局可访问的互斥量并在线程中使用它：

```cpp
#include <mutex>
std::mutex mutex;

// to be called by threads
void some_function(...) {
    mutex.lock();
    // this region is only processed by one thread at a time
    mutex.unlock();
} // this region is processed in parallel
```

请注意，你应始终解锁已锁定的互斥量以避免死锁。C++11 提供了一个方便的包装器 `std::lock_guard`，它锁定特定作用域并在离开时自动处理释放：

```cpp
#include <mutex>
std::mutex mutex;

// to be called by threads
void some_function(...) {
    {
    // here we acquire the lock
    std::lock_guard<std::mutex> lock_guard(mutex);
    // this region is locked by the mutex
    } // <- here we release the lock
} // this region is processed in parallel
```

清单 4.16 展示了如何为块实现动态分配策略。我们从第 15–16 行中互斥量和共享全局计数器 `global_lower` 的声明开始。在此处定义两者至关重要，以便能够在第 18 行由闭包 `dynamic_block_cyclic` 捕获它们。在 lambda 内部，我们在 while 循环（第 24 行）中迭代探测值 `lower`（它编码了待处理块的第一个索引），直到不再有块为止。`lower` 的实际值从全局计数器 `global_lower`（第 29 行）逐步读取，随后在锁定作用域（第 27–32 行）内按 $c$ 增加（第 30 行）。闭包的其余部分与前一小节中的静态变体几乎相同。唯一的例外是闭包 `dynamic_block_cyclic` 的参数中缺少线程标识符 `id`，它不再需要（第 18 行和第 60 行）。

```cpp
#include <mutex> // std::mutex, std::lock_guard

template <
    typename index_t,
    typename value_t>
void dynamic_block_cyclic(
    std::vector<value_t>& mnist,
    std::vector<value_t>& all_pair,
    index_t rows,
    index_t num_threads=64,
    index_t chunk_size=64/sizeof(value_t)) {
    // declare mutex and current lower index
    std::mutex mutex;
    index_t global_lower = 0;

    auto dynamic_block_cyclic = [&] () -> void {
        // assume we have not done anything
        index_t lower = 0;

        // while there are still rows to compute
        while (lower < rows) {
            // update lower row with global lower row
            {
                std::lock_guard<std::mutex> lock_guard(mutex);
                lower = global_lower;
                global_lower += chunk_size;
            } // here we release the lock

            // compute the upper border of the block (exclusive)
            const index_t upper = std::min(lower+chunk_size, rows);

            // for all entries below the diagonal (i>j)
            for (index_t i = lower; i < upper; i++) {
                for (index_t j = 0; j < i; j++) {
                    // compute squared Euclidean distance
                    value_t accum = 0;
                    for (index_t k = 0; k < cols; k++) {
                        value_t residue = mnist[i*cols+k] - mnist[j*cols+k];
                        accum += residue * residue;
                    }
                    // write Delta[i][j] = Delta[j][i]
                    all_pair[i*rows+j] = all_pair[j*rows+i] = accum;
                }
            }
        };
    // business as usual
    std::vector<std::thread> threads;
    for (index_t id = 0; id < num_threads; id++)
        threads.emplace_back(dynamic_block_cyclic);
    for (auto& thread : threads)
        thread.join();
}
```

清单 4.16：使用动态块循环分布的全对矩阵模板。

在双路至强 Xeon E5-2683 v4 CPU（2 x 16 物理核心 + 超线程）上使用 64 个软件线程执行时，我们根据块大小 $c$ 获得了以下执行时间和加速比（10 次运行的平均值）。前一小节中的顺序基线实现计算结果耗时 30 分钟。静态块循环分布的结果取自前一小节。

| 模式 | 块大小 c | 1 | 4 | 16 | 64 | 256 | 1024 |
|---|---|---|---|---|---|---|---|
| 静态 | 时间（秒） | 44.6 | 45.0 | 45.6 | 49.9 | 57.0 | 78.5 |
| | 加速比 | 40.5 | 40.0 | 39.5 | 36.1 | 31.6 | 22.9 |
| 动态 | 时间（秒） | 43.6 | 43.6 | 43.9 | 46.3 | 53.8 | 77.6 |
| | 加速比 | 41.3 | 41.3 | 41.0 | 38.9 | 33.5 | 23.2 |

显然，将块动态分配给线程对所有块大小配置都有利。此外，我们再次观察到，在处理负载分布严重偏斜的任务时，小块大小更有利。

### 4.5 使用条件变量对线程进行信号传递（乒乓）

到目前为止，我们采用了竞速到休眠策略，该策略充分利用所有生成的线程，直到它们各自的任务完成。竞速到休眠方法通常被认为在能耗方面是最高效的计算模式，因为理论上终止的线程不消耗任何能量。尽管如此，有时由于线程间依赖，有必要让已经生成的线程休眠。例如，考虑一系列相互依赖的任务，它们无法继续计算，直到某个任务完成其工作。前一节中的动态调度是一个典型用例，线程必须等待全局计数器变量的增加。然而，所展示的动态调度在等待互斥量期间让所有线程保持忙碌。在实践中，浪费宝贵的计算资源在一个除了等待其他线程之外什么也不做的线程上是不可取的。因此，我们对一种机制感兴趣，该机制允许以简单的方式让线程休眠，随后向其发送信号以唤醒。C++11 提供了一种简单的机制来实现这一点：即所谓的条件变量。

### 建模一个休眠的学生

在继续实际实现条件变量之前，让我们先做一个初步说明。条件变量这个名称在某种程度上具有误导性，因为它暗示条件变量始终处于明确定义的状态。实际上，我们将看到，仅靠条件变量无法用于传达程序的状态，因为可能会发生线程的虚假唤醒。让我们用一个现实世界的例子来演示这种行为。假设你有一个真正烦人的闹钟，设置在早上 7 点。你可以肯定，如果它响了，你就会醒来，因此可以开始吃早餐。然而，你有可能在早上 6 点意外地太早醒来。因此，醒来并不能保证已经过了早上 7 点。区分你是准时醒来还是太早醒来的唯一方法是查看时钟的显示屏，它告诉你正确的时间。换句话说，你需要另一种状态中编码的独立信息来排除虚假唤醒。在发生虚假唤醒的情况下，你会重新入睡并重复上述程序，直到确定是吃早餐的时间。这正是条件变量的工作方式：它们可以被视为一种远程信号机制，保证线程在收到信号时准备好工作。检查是否真的到了工作时间，必须借助独立状态（通常是另一个共享变量）来完成。你可能会问，为什么虚假唤醒被允许，而没有从编程语言中排除。在实践中，一些架构出于性能原因实现了虚假行为，而另一些则没有。因此，我们必须考虑到这种可能性，以便编写跨平台可移植的正确代码。

信号线程的典型工作流程如下：

- 信号线程必须使用 `mutex.lock()` 或通过 `std::lock_guard` 或 `std::unique_lock` 等作用域包装器来获取互斥量。
- 在持有锁期间，修改共享状态并执行进一步的固有顺序工作（例如向命令行打印）。
- 锁要么通过 `mutex.unlock()` 显式释放，要么通过离开 `std::lock_guard` 或 `std::unique_lock` 的作用域隐式释放。
- 实际的信号传递通过条件变量 `cv` 使用 `cv.notify_one()` 为单个线程，或使用 `cv.notify_all()` 为所有线程执行。

等待接收信号的线程的工作流程如下：



- 1. 等待线程必须使用与信号阶段相同的互斥量来获取 std::unique_lock。请注意，此处不能使用 std::lock_guard。

- 2. 在持有锁期间，使用上述条件变量调用 cv.wait()、cv.wait_for() 或 wait_until() 中的任意一个。锁会自动释放，以确保其他线程可以再次获取互斥量。

- 3. 在以下情况下：(i) 条件变量 cv 被通知，(ii) cv.wait() 或 cv.wait_for() 的超时过期，或 (iii) 发生虚假唤醒，线程将被唤醒，并重新获取锁。此时，我们需要检查全局共享状态是指示继续执行，还是再次等待（休眠）。

主线程发出信号唤醒的休眠线程的示例实现如清单 4.17 所示。首先，我们在第 12-14 行定义互斥量、条件变量和全局共享状态。随后，我们生成一个线程，该线程迭代探测全局变量 time_for_breakfast 是否为 true，随后进入休眠。因此，由于共享状态的值不正确，虚假唤醒将导致另一轮等待。请注意，如果我们借助闭包指定谓词（如第 29-30 行所示），可以避免循环。最后，我们在主线程中修改共享状态（第 42 行）并通知等待线程。

```
#include <iostream> // std::cout
#include <thread> // std::thread
#include <mutex> // std::mutex
#include <chrono> // std::this_thread::sleep_for
#include <condition_variable> // std::condition_variable

// convenient time formats (C++14 required)
using namespace std::chrono::literals;

int main() {

std::mutex mutex;
std::condition_variable cv;
bool time_for_breakfast = false; // globally shared state

// to be called by thread
auto student = [&]() -> void {

{ // this is the scope of the lock
std::unique_lock<std::mutex> uniqueLock(mutex);

// check the globally shared state
while (!time_for_breakfast) {
// lock is released during wait
cv.wait(uniqueLock);
}

// alternatively, you can specify the
// predicate directly using a closure
// cv.wait(uniqueLock,
// [&](){ return time_for_breakfast; });
} // lock is finally released
std::cout << "Time to make some coffee!" << std::endl;
};
// create the waiting thread and wait for 2 s
std::thread my_thread(student);
std::this_thread::sleep_for(2s);

{
    // prepare the alarm clock
    std::lock_guard<std::mutex> lock_guard(mutex);
    time_for_breakfast = true;
} // here the lock is released

// ring the alarm clock
cv.notify_one();

// wait until breakfast is finished
my_thread.join();
}
```

清单 4.17：早晨向休眠的学生发出信号。

## 使用条件变量玩乒乓球

接下来，我们编写一个简单的程序，由两个线程组成，它们相互向命令行写入“ping”和“pong”。当线程 0 向 std::cout 写入“ping”时，线程 1 仍在休眠，等待线程 0 发出信号以执行“pong”。线程 0 写入“ping”后，会修改一个共享的二进制变量，指示程序处于“pong”状态，随后使用条件变量向线程 1 发出信号，最后进入休眠。上述过程以互换角色的方式重复，直到达到固定的迭代次数或遇到另一个用户定义的终止条件。为简单起见，我们忽略终止条件，让程序永久运行。

相应的代码如清单 4.18 所示。其结构非常简单：我们定义两个闭包，ping（第 16 行）和 pong（第 33 行），由两个独立线程执行（第 50–53 行）。指示程序处于 ping 阶段还是 pong 阶段的全局二进制状态编码在第 14 行的变量 is_ping 中。两个线程都在等待循环中使用 cv.wait 等待另一个线程执行其打印语句，并配合一个检查谓词的闭包（第 21 行和第 38 行）。请注意，在本示例中，通知被移至锁定作用域，以避免源代码中不必要的杂乱。

```
#include <iostream>    // std::cout
#include <thread>      // std::thread
#include <mutex>       // std::mutex
#include <chrono>      // std::this_thread::sleep_for
#include <condition_variable> // std::condition_variable

// convenient time formats (C++14 required)
using namespace std::chrono::literals;

int main() {
std::mutex mutex;
std::condition_variable cv;

bool is_ping = true; // globally shared state

auto ping = [&] () -> void {
  while (true) {

    // wait to be signaled
    std::unique_lock<std::mutex> unique_lock(mutex);
    cv.wait(unique_lock, [&](){return is_ping;});

    // print "ping" to the command line
    std::this_thread::sleep_for(1s);
    std::cout << "ping" << std::endl;

    // alter state and notify other thread
    is_ping = !is_ping;
    cv.notify_one();
  }
}

auto pong = [&] () -> void {
  while (true) {

    // wait to be signaled
    std::unique_lock<std::mutex> unique_lock(mutex);
    cv.wait(unique_lock, [&](){return !is_ping;});

    // print "pong" to the command line
    std::this_thread::sleep_for(1s);
    std::cout << "pong" << std::endl;

    // alter state and notify other thread
    is_ping = !is_ping;
    cv.notify_one();
  }
}

std::thread ping_thread(ping);
std::thread pong_thread(pong);
ping_thread.join();
pong_thread.join();
}
```

清单 4.18：使用条件变量玩乒乓球。

## 使用 future 和 promise 进行一次性同步

当许多线程执行非平凡或重复的同步模式时，条件变量非常有用。后者的一个例子是我们的乒乓球应用程序，其中两个线程重复使用一个条件变量进行潜在的无限信号步骤。如果我们的目标仅像介绍性闹钟示例中那样一次性向一个或多个线程发送信号，那么定义条件变量、另一个独立的全局状态、对调用线程的通知，以及在锁定作用域中随后使用 cv.wait 进行探测的开销似乎有点过大。通过使用 future 和 promise，所谓的一次性同步场景的源代码量可以大幅减少。该技术最初由 Scott Meyers [4] 提出，利用 future f 及其对应的 promise p 的同步属性，如第 4.2 节所述。

为了展示这种方法的优势，我们重新实现本节开头的闹钟示例。通信模式的工作流程很简单：

- 1. 我们将任意类型的 future f（为简单起见假设为 std::future<void>）传递给模拟休眠学生的函数。

- 2. future f 在函数体开头立即通过调用 f.get() 进行访问。

- 3. 对应的 promise p 在主线程中通过 p.set_value() 写入任意值来完成。实际值无关紧要。

发出信号的主线程与休眠学生之间的同步是通过 f.get() 对 future 值的访问实现的，该访问会阻塞直到通过 p.set_value() 完成对应的 promise。所述方法的实现很简单，无需进一步解释。

```
#include <iostream> // std::cout
#include <thread> // std::thread
#include <future> // std::future
#include <chrono> // std::this_thread::sleep_for

// convenient time formats (C++14 required)
using namespace std::chrono::literals;

int main() {
// create pair (future, promise)
std::promise<void> promise;
auto future = promise.get_future();

// to be called by thread
auto student = [&] () -> void {
future.get(); // blocks until fulfilling promise
std::cout << "Time to make coffee!" << std::endl;
};

// create the waiting thread and wait for 2s
std::thread my_thread(student);
std::this_thread::sleep_for(2s);

// ring the alarm clock
promise.set_value();
}
```



```
// wait until breakfast is finished
my_thread.join();
}
```

## 清单 4.19：清晨唤醒一名沉睡学生的信号

所述方法仅适用于一个线程向另一个线程发送信号的情况，因为 future 只能读取一次。幸运的是，我们可以采用变通方法，以便一次性向多个线程发送信号。所谓的 _共享 future_ 可用于将某个值广播给多个线程。从概念上讲，共享 future 在首次访问时被视作传统 future。后续访问仅返回首次访问得到的原始值，即从这一点开始，共享 future 表现得像一个常量。在实践中，所有参与的线程都尝试并发访问共享 future，谁在完成 promise 后首先成功，谁就触发同步。唤醒多名学生就像下面这样简单：

```
#include <iostream> // std::cout
#include <thread> // std::thread
#include <future> // std::future
#include <chrono> // std::this_thread::sleep_for

// convenient time formats (C++14 required)
using namespace std::chrono_literals;

int main() {
// create pair (future, promise)
std::promise<void> promise;
auto shared_future = promise.get_future().share();

// to be called by one or more threads
auto students = [&]() -> void {
// blocks until fulfilling promise
shared_future.get();
std::cout << "Time to make coffee!" << std::endl;
};

// create the waiting thread and wait for 2s
std::thread my_thread(students);
std::thread my_thread(students);
std::this_thread::sleep_for(2s);
std::this_thread::sleep_for(2s);

// get up lazy folks!
promise.set_value();

// wait until breakfast is finished
my_thread.join();
my_thread.join();
}
```

## 清单 4.20：清晨唤醒多名沉睡学生的信号

### 4.6 对隐式可枚举集进行并行化（线程池）

我们已在第 4.4 节中讨论了如何应对负载不平衡。相应的设置假设待处理任务存储在线性数据结构中。我们还表明，动态调度通常优于静态调度，且单体式纯块方法可能导致严重偏斜的负载分布。迄今所介绍实现的一个局限性是假设待处理任务的数量事先已知。

### 隐式可枚举集

某些算法会遍历非线性拓扑，其任务数量可能事先未知。例如，考虑一个事先未知的有向无环图（DAG），它用于建模任务之间的依赖关系。如果整个图能装入内存，我们可以通过确定 DAG 的合适拓扑排序，将顶点（任务）集重写为可迭代处理的作业列表。请注意，如 [1] 所示，这可以通过基于广度优先搜索的算法在顶点数量 $|V|$ 和边数 $|E|$ 的线性时间（$O(|V| + |E|)$）内完成。尽管如此，由于两个主要局限性，此预处理步骤并不总是适用：

- 1. DAG 无法装入工作站的 RAM，且从磁盘分批增量加载它在实际中不可行。
- 2. 我们没有任何显式枚举与任务关联的顶点的封闭式数学表达式。

后者这一局限性乍看之下颇具理论意味，但实际上在现实生活中很容易找到具有代表性的例子。让我们来玩一局流行的 Boggle 游戏。任务是在 4×4 的 A 到 Z 字母网格中找出所有位于连通路径上的英文单词。路径可从 16 个网格单元中的任意一个开始，并可在水平、垂直和对角线方向延伸，且不重复访问任何单元。图 4.8 展示了一个示例性的 Boggle 配置及其一种有效解“THREAD”。其他解还包括“JOB”、“READ”和“HAT”。假设有人向我们提供了一个二元判定标准，用于判断某个字符串是否为英文单词，并要求我们找出所有可能的解。有人可能会认为这个任务很简单：你只需将所有可实现的路径及其关联字符串通过上述判定函数映射到二元集合 {0, 1} 上即可。

此问题的难点在于确定符合 Boggle 规则的所有可实现路径的集合。解决此问题的一个可行方法是通过递归生成解候选项来隐式枚举状态空间。假设我们从第一行第三个单元格（“T”）开始搜索，并生成五个有效扩展（“TB”、“TA”、“TO”、“TZ”和“TH”），而一般情况下共有八个潜在扩展。请注意，向上的三个扩展是不可能的，因为单元格“T”位于边界。因此，我们可以递归地扩展这五个候选解，直到找不到更多扩展为止。每条有效路径都必须检查其是否对应一个有效的英文单词。有效路径的总数只有在遍历完所有可能性后才能确定。因此，事先确定调度是困难的。

另一个现实世界的例子是 Web 服务器。任何时候都可能请求任意数量的网页。此外，回答查询所需的时间可能会根据请求的操作而大幅变化。

![](img/060e94bd0995d0022741c9074160fafb_127_0.png)

图 4.8
一个带有一个有效解的示例性 Boggle 网格。

同样，在程序启动时无法对待处理任务数量提供合理的事先估计。为解决此问题，一种天真的方法是为每个传入请求生成一个新线程，这会导致线程过度超额订阅，从而显著损害性能。在最坏情况下，用户可能通过提交大量无用请求，故意发起拒绝服务（DOS）攻击来使我们的工作站停滞。一种实用的变通方法是使用线程池，它维护固定数量的线程来增量处理任务列表。请注意，可以通过为任务添加时间戳来避免 DOS 攻击：在预定义的时间跨度内未被处理的请求将被简单丢弃。

### 线程池的用例

在本节中，我们实现一个线程池，用于维护带有任意返回值和参数的任务列表，理由有二。首先，C++11 和 C++14 均未提供开箱即用的线程池，因此无论如何都需要在前述示例中重新实现它。其次，一个正常工作的线程池具有非平凡的同步和信号机制，非常适合在教育环境中演示条件变量以及 future 和 promise 的优势。所提实现深受 Jakob Progsch 和 Václav Zeman 的线程池库 [5] 启发，并经过重写，侧重于可读性和教育清晰度。一个典型用例是在线性拓扑的数据结构中增量提交任务（参见清单 4.21）。在这里，我们使用 for 循环遍历线性数据结构。在每次迭代中，通过 .enqueue(square, task) 将任务提交给线程池 TP（参见第 19 行）。相应的 future 会立即存储在全局可访问的数组 futures 中（参见第 15 行），随后在最后的 for 循环（第 24-25 行）中访问。图 4.9 可视化了所述工作流。请注意，线性拓扑也可以使用前几节讨论的动态调度技术来处理。

```
1 #include <iostream>
2 #include "threadpool.hpp" // the to be written pool
3
4 ThreadPool TP(8); // 8 threads in a pool
```

![](img/060e94bd0995d0022741c9074160fafb_128_0.png)

图 4.9
一个示例性线程池正在执行八个线程，其中线程 T3 处于空闲状态。随后，T3 从任务队列中移除一个新任务并执行它。相关 future 在任务终止后通过完成相应的 promise 来同步。

```
int main() {
    // function to be processed by threads
    auto square = [](const uint64_t x) {
        return x*x;
    };

    // more tasks than threads in the pool
    const uint64_t num_tasks = 32;
    std::vector<std::future<uint64_t>> futures;
    std::vector<std::thread> threads;

    // enqueue the tasks in a linear fashion
    for (uint64_t task = 0; task < num_tasks; task++) {
        auto future = TP.enqueue(square, task);
        futures.emplace_back(std::move(future));
    }

    // wait for the results
    for (auto& future : futures) {
        std::cout << future.get() << std::endl;
    }
}
```

## 清单 4.21：线程池：在线性拓扑上运行的示例用法

一个使用树拓扑的更复杂示例在清单 4.22 中给出。在这里，我们使用先序枚举递归遍历一棵完全二叉树（参见图 4.10）。第 18 行中的闭包 traverse 会为左子节点和右子节点递归调用自身，直到满足某个终止条件（参见第 19 行）。在第 22 行，为每个隐式枚举的节点向线程池提交一个作业。最后，在主函数末尾的第 35–36 行访问 future。请注意，这种递归遍历可用于确定 Boggle 游戏的所有解。唯一的区别在于一个更复杂的遍历闭包，它用于生成路径的可能扩展。

```
#include <iostream>
#include "threadpool.hpp" // the to be written pool

ThreadPool TP(8); // 8 threads in a pool
```





![](img/060e94bd0995d0022741c9074160fafb_129_0.png)

### 图 4.10

包含 n = 13 个节点的完全二叉树示例。如果索引为 k 的节点既没有左子节点 (2k + 1) 也没有右子节点 (2k + 2)，则将其定义为叶节点。因此，如果 k >= n，递归终止。

```cpp
5 int main () {
6
7 // function to be processed by threads
8 auto square = [](const uint64_t x) {
9 return x*x;
10 };
11 };
12
13 const uint64_t num_nodes = 32;
14 std::vector<std::future<uint64_t>> futures;
15
16 // preorder binary tree traversal
17 typedef std::function<void(uint64_t)> traverse_t;
18 traverse_t traverse = [] (uint64_t node) {
19 if (node < num_nodes) {
20
21 // submit the job
22 auto future = TP.enqueue(square, node);
23 futures.emplace_back(std::move(future));
24
25 // traverse a complete binary tree
26 traverse(2*node+1); // left child
27 traverse(2*node+2); // right child
28 }
29 };
30
31 // start at the root node
32 traverse(0);
33
34 // get the results
35 for (auto& future : futures)
36 std::cout << future.get() << std::endl;
37 }
```

清单 4.22：线程池：使用树拓扑的示例用法。

## 简单线程池实现

让我们开始编码。我们将线程池设计为仅头文件库，以避免不便的库链接。初始代码片段如清单 4.23 所示。

```cpp
#ifndef THREADPOOL_HPP
#define THREADPOOL_HPP

#include <cstdint>
#include <future>
#include <vector>
#include <queue>
#include <thread>
#include <mutex>
#include <condition_variable>

class ThreadPool {
private:
    // storage for threads and tasks
    std::vector<std::thread> threads;
    std::queue<std::function<void()>> tasks;

    // primitives for signaling
    std::mutex mutex;
    std::condition_variable cv;

    // the state of the thread pool
    bool stop_pool;
    uint32_t active_threads;
    const uint32_t capacity;
};
```

清单 4.23：线程池：初始源代码片段。

首先，在第 4–10 行中，我们包含所有必要的头文件，提供显式整数类型、future、容器类、线程、互斥量和条件变量。注意，第 1–2 行中的包含保护确保我们的线程池头文件只能被包含一次。其次，我们将类 ThreadPool 的基本原语声明为私有成员变量。向量 threads 维护线程，队列 tasks 存储待处理的任务。此外，互斥量 mutex 和条件变量 cv 将用于向空闲线程发送信号。最后，我们声明一个布尔变量 stop_pool，指示线程池是否仍在运行，一个无符号 32 位整数用于活动线程数，以及另一个用于可执行线程的最大数量。现在我们可以继续定义清单 4.24 中的三个私有辅助函数（模板）。

```cpp
// custom task factory
template <
    typename Func,
    typename... Args,
    typename Rtrn=typename std::result_of<Func(Args...)>::type>
auto make_task(
    Func && func,
    Args &... args) -> std::packaged_task<Rtrn(void)> {
    auto aux = std::bind(std::forward<Func>(func),
                         std::forward<Args>(args)...);

    return std::packaged_task<Rtrn(void)>(aux);
}

// will be executed before execution of a task
void before_task_hook() {
    active_threads++;
}

// will be executed after execution of a task
void after_task_hook() {
    active_threads--;
}
```

清单 4.24：线程池：私有辅助函数。

任务工厂模板 make_task（第 29–41 行）已在 4.2 节的清单 4.5 中介绍过。它从具有任意签名的函数创建一个打包任务。相应函数的返回值可以通过关联的 future 对象访问。两个辅助函数，即第 44–46 行的 before_task_hook 和第 49–51 行的 after_task_hook，指定了在提交的任务执行前后要执行的操作。在我们的情况中，我们只是递增和递减 active_threads 成员变量。我们将稍后使用这些钩子来实现线程间工作共享的非阻塞机制。清单 4.25 中的类 ThreadPool 的公共构造函数包含了大部分调度逻辑。

```cpp
public:
ThreadPool(
    uint64_t capacity) : // pool is running
    stop_pool(false), // no work to be done
    active_threads(0),
    capacity(capacity) { // remember size
}

// this function is executed by the threads
auto wait_loop = [this] () -> void {
}

// wait forever
while (true) {
    // this is a placeholder task
    std::function<void(void)> task;
}

// lock this section for waiting
{ // std::unique_lock<std::mutex>
    std::unique_lock<std::mutex> unique_lock(mutex);
    // actions must be performed on
    // wake-up if (i) the thread pool
    // has been stopped, or (ii) there
    // are still tasks to processed
    auto predicate = [this] () -> bool {
        return (stop_pool ||
                !tasks.empty());
    };
    // wait to be waken up on
    // aforementioned conditions
    cv.wait(unique_lock, predicate);
    // exit if thread pool stopped
    if (stop_pool && tasks.empty())
        return;
    // else extract task from queue
    task = std::move(tasks.front());
    tasks.pop();
    before_task_hook();
    // here we release the lock
    // execute the task in parallel
    task();
    {
        // adjust the thread counter
        std::lock_guard<std::mutex> lock_guard(mutex);
        after_task_hook();
        // here we release the lock
    }
};
// initially spawn capacity many threads
for (uint64_t id = 0; id < capacity; id++)
    threads.emplace_back(wait_loop);
}
```

清单 4.25：线程池：构造函数。

首先，在第 55–57 行中初始化成员变量 stop_pool、active_threads 和 capacity。其次，我们在第 60 行定义了由线程池中每个线程执行的核心等待循环（闭包）。每个线程在无限循环中（第 63 行）使用上述互斥量和条件变量探测是否收到唤醒信号（第 83 行）。第 76 行中的二元谓词确保不会发生虚假唤醒。线程在两种情况下需要执行工作：(i) 线程池收到停止信号，或 (ii) 队列中仍有待处理的任务。第 87 行中的条件在线程池已停止且任务队列为空时终止线程。相比之下，如果队列中仍有任务，我们将从队列中移除一个任务，随后执行辅助函数 before_task_hook。整个等待过程必须由 std::unique_lock 包围，原因有二：(i) 执行第 83 行中的条件等待需要锁；(ii) 队列不是线程安全的，即在移除任务时必须排除竞态条件。第三，实际任务在不持有锁的情况下执行（第 97 行）。相比之下，将任务执行移至锁的作用域内会导致待处理作业的隐式串行化。第四，我们在锁定作用域中执行辅助函数 after_task_hook，以确保变量 active_threads 的无竞态条件递减。最后，我们生成 capacity 个线程并将其存储在向量 threads 中。清单 4.26 中的析构函数执行停止线程池所需的步骤。

```cpp
~ThreadPool() {
    { // acquire a scoped lock

    std::lock_guard<std::mutex> lock_guard(mutex);

    // and subsequently alter
    // the global state to stop
    stop_pool = true;
    } // here we release the lock

    // signal all threads
    cv.notify_all();

    // finally join all threads
    for (auto& thread : threads)
    thread.join();
}
```

清单 4.26：线程池：析构函数。

首先，在第 114 行获取作用域锁，以便安全地操作共享全局状态 stop_pool，我们现在将其设置为 true。其次，我们通知线程池中的所有线程唤醒。构造函数中的相应逻辑处理是立即停止线程，还是在终止前处理队列中剩余的任务。最后，通过连接所有线程来强制执行全屏障。因此，如果所有线程都执行了第 88 行中的 return 语句，析构函数将终止。最后，我们需要实现清单 4.27 中的 enqueue 函数模板。

```cpp
template <
    typename Func,
    typename ... Args,
    typename Rtrn=typename std::result_of<Func(Args...)>::type>
auto enqueue(
    Func&& f,
    Args&& ... args) -> std::future<Rtrn> {
    // create the task, get the future
    // and wrap task in a shared pointer
    auto task = make_task(f, args...);
    auto future = task.get_future();
    auto task_ptr = std::make_shared<decltype(task)>(std::move(task));

    { // lock the scope
    std::lock_guard<std::mutex>
```



```
lock_guard(mutex);
// you cannot reuse pool after being stopped
if(stop_pool)
    throw std::runtime_error(
        "enqueue on stopped ThreadPool"
    );
// wrap the task in a generic void
// function void -> void
auto payload = [task(ptr) ] -> void {
    // basically call task
    task.ptr->operator()();
};
// append the task to the queue
tasks.emplace(payload);
}
// tell one thread to wake-up
cv.notify_one();
return future;
}
};
// this #endif belongs to the include guard in Lines 1-2
#endif
```

### 列表 4.27：线程池：入队任务。

enqueue 函数模板是可变参数的，即它接受一个带有任意数量参数 args 的函数 func。第三个模板参数用于确定 make_task 的返回值类型，即 std::future<Rtn>，其中 Rtn 是 func 的返回值类型。因此，你可以使用同一个线程池对象来处理返回值类型不同的任务。

首先，我们使用自定义的 make_task 工厂创建一个打包任务，并将关联的 future 对象赋给变量 future（第 139–140 行）。其次，我们在第 141 行使用共享指针包装打包任务，因为我们不想自己处理内存释放。此外，共享指针保证了任务对象在使用期间的持久性，即使它离开其声明作用域。第三，我们获取一个 std::unique_lock 以将批量任务负载存储到任务队列 tasks 中（第 162 行）。第 156 行中的 lambda 表达式 payload 使用闭包包装打包任务，以便存储返回值类型任意的任务。注意，如果线程池已停止，则不应允许入队（第 149 行）。第四，我们释放锁并通知一个线程唤醒。最后，我们返回与打包任务关联的 future。

最后，让我们讨论一下成员变量 active_threads。你可能已经注意到，我们实际上不需要统计活动线程的数量，因为我们在调度逻辑中根本没有用到它。因此，你可以直接删除它及其对应的辅助函数 before_task_hook 和 after_task_hook。然而，我们将在下一章中看到，活动线程的数量可以用于实现一种工作共享方法，其中池中的线程可以递归地向池提交任务，以将工作分配给空闲线程。

### 4.7 附加练习

- 1. 提供一个现实世界中的示例，其中在单个 CPU 核心上执行多个线程仍然有益。

- 2. 考虑两个方阵 A、B，\(\in \mathbb{R}^{n \times n}\)，宽度均为 n = 1024。接下来，我们希望通过逐索引相加条目 C\(_{ij}\) = A\(_{ij}\) + B\(_{ij}\)（对所有 i, j \(\in \{0, ..., n - 1\}\)）来计算它们的和 C = A + B。实现一个并行程序，使用 p 个线程来计算 C 的条目。尝试不同的静态线程分布模式。

- 3. 欧黎曼 Zeta 函数 \(\zeta(s) = \sum_{i=1}^{\infty} n^{-s}\) 常用于自然科学，特别是在应用统计学和卡西米尔效应的量子场论描述的重整化过程中。\(^2\) 在实数域上计算 \(\zeta(s)\) 的另一种公式如下所示：

\(\zeta(s) = 2^s \cdot \lim_{k \to \infty} \sum_{i=1}^k \sum_{j=1}^k \frac{(-1)^{j+1}}{(i+j)^s} .\)

因此，如果我们省略前面的极限，就可以近似计算 \(\zeta(s)\) 直到次数 k。以下代码片段实现了这一想法：

```
double Riemann_Zeta(double s, uint64_t k) {
    double result = 0.0;
    for (uint64_t i = 1; i < k; i++)
        for (uint64_t j = 1; j < k; j++)
            result += (2*((i&1)-1)/pow(i+j, s));
    return result+pow(2, s);
}
```

单次调用 Riemann_Zeta 的渐近时间复杂度显然是 O(k\(^2\))。现在让我们研究近似质量如何取决于参数 k。我们计算所有 k \(\in \{0, ..., n - 1\}\) 对应的 Riemann_Zeta(x, k) 值，并将结果写入长度为 n 的向量 x 中：

```
for (uint64_t k = 0; k < n; k++)
    X[k] = Riemann_Zeta(2, k); // pi^2/6
```

- a. 使用 C++11 线程并行化此循环。是否存在数据依赖或共享变量？

2参见 http://en.wikipedia.org/wiki/Casimir_effect.

- b. 讨论不同线程分布模式下的负载均衡。

- c. 用实验结果验证你的理论假设。

- 4. 查看以下代码片段：

```
#include <iostream>
#include <thread>

int main () {
    auto child = [] () -> void {
        std::cout << "child" << std::endl;
    };

    std::thread thread(child);
    thread.detach();

    std::cout << "parent" << std::endl;
}
```

在大多数情况下，程序的输出仅为 "parent"，因为我们在子闭包中的打印语句之前就到达了 main 函数的末尾。然而，使用 thread.join(); 而不是 thread.detach(); 会导致输出 "child" 后跟 "parent"。现在假设，我们必须使用条件变量实现自己的 join 方法。我们将按以下步骤进行：

- a. 我们引入一个全局布尔变量 done = false。此外，我们需要一个互斥量 m 和一个条件变量 c。

- b. 在子中的打印语句之后，我们在加锁作用域中设置 done = true，随后通知条件变量 c。

- c. 我们的自定义 join 方法在加锁作用域中执行条件等待，只要 done == false。

实现上述自定义 join 方法。尝试不同的实现：试验显式锁定互斥量和作用域锁。

- 5. 修改上述练习。现在使用第 4.5 节中描述的一次性同步实现自定义 join 方法。

- 6. C++11 线程不支持配置优先级。但是，我们可以通过 std::thread::native_handle() 访问底层 POSIX 线程。实现一个简单的程序，允许通过操作相关的 POSIX 线程来操纵 C++11 线程优先级。在进行更改之前，使用一次性同步或条件等待来挂起线程。

- 7. 回顾第 4.4 节中介绍的用于计算全对距离矩阵的动态调度块循环分布。所提方案从第零行开始动态地逐个选取固定大小的块。以这样的方式反转索引方案，使调度从矩阵底部包含最长行的块开始。你是否观察到运行时间的改进？解释结果。

## 参考文献

- [1] Thomas H. Cormen 等人。《算法导论》，第 3 版，MIT 出版社，2009 年。ISBN: 0262033844, 9780262033848.
- [2] Ulrich Drepper. 每个程序员都应该了解的内存知识。http://people.redhat.com/drepper/cpumemory.pdf。2007 年。
- [3] Yann LeCun, Corinna Cortes, Christopher J.C. Burges. 手写数字 MNIST 数据库。http://yann.lecun.com/exdb/mnist/（访问日期：01/12/2016）。
- [4] Scott Meyers. 《现代 C++ 设计概要：42 条具体改进 C++11 和 C++14 使用方法的方式》，第 1 版。O'Reilly Media, Inc.，2014 年。ISBN: 1491903996, 9781491903995.
- [5] Jakob Progsch. 一个简单的 C++11 线程池。https://github.com/progschj/ThreadPool（访问日期：01/12/2017）。
- [6] Bjarne Stroustrup. 《C++ 程序设计语言》，第 4 版。Addison-Wesley Professional，2013 年。ISBN: 0321563840, 9780321563842.

## 5 高级 C++11 多线程

### 摘要

上一章介绍了使用 C++11 线程 API 的多线程基本概念，从基本的生成和连接方法开始，到基于互斥量和条件变量的非平凡同步结束。然而，应用程序性能的主要瓶颈通常是由对共享资源的竞争引起的。在基于互斥量的编程中，所有参与的线程通常都试图并行获取同一个锁，这对于递增/递减或单个标量值更新等轻量级操作而言，实际上将程序串行化。幸运的是，现代 CPU 提供了专用命令，允许对标量数据类型高效地执行不可中断的读-修改-写操作（即所谓的原子操作）。在本章中，你将学习如何通过强制执行无竞态条件的代码来提高应用程序的性能，而无需处理基于锁方法的开销。

### 关键词

C++11, 多线程, 原子操作, 互斥量, 并行归约, 比较并交换循环, 自定义原子函数, 线程池, 树遍历, 图搜索, 背包问题, 获取, 释放, 内存屏障

### 目录

| 节 | 页码 |
|---------|------|
| 5.1 无锁编程（原子操作，比较并交换） | 136 |
| 原子计数 | 136 |
| 非基本原子数据类型 | 138 |
| 使用比较并交换的并行最大值归约 | 140 |
| 任意原子操作 | 142 |
| ABA 问题 | 146 |
| 5.2 工作窃取线程池（树遍历） | 147 |
| 工作窃取线程池的用例 | 147 |
| 工作共享的实现 | 149 |
| 5.3 并行图搜索（二进制背包问题） | 151 |
| 二进制背包问题 | 152 |
| 顺序实现 | 153 |
| 并行实现 | 158 |
| 5.4 展望 | 160 |
| 5.5 附加练习 | 162 |
| 参考文献 | 164 |





### 5.1 无锁编程（原子操作，比较并交换）

到目前为止，我们实现的算法要么基于无竞态条件的访问模式（如稠密矩阵向量乘法），要么通过在临界区中锁定互斥量来解决对共享资源的并发访问，就像我们在线程池库中实现的那样。然而，锁很慢：如果我们向上一章的线程池实现中提交大量轻量级任务，就会观察到由于基于锁的调度逻辑导致的CPU利用率不足，该逻辑实际上将整个程序串行化。因此，只有当实际任务的计算时间显著长于线程池相关的调度逻辑时，才能忽略动态调度的影响。

### 原子计数

解决锁导致CPU利用率不足的一个实用方法是重新设计算法，使其不依赖互斥量。不幸的是，并不总是可以将实现重写为完全没有竞态条件。例如，我们线程池实现的任务队列由所有线程并行操作，因此我们必须在插入和删除任务时强制串行执行。然而，本章中我们已经看到一些示例（参见第4.4节），其中单个计数器变量由所有线程并发操作。整数递增是一个轻量级操作，因此为这样一条基本指令获取昂贵的锁是不合理的。

为解决这一问题，C++11引入了原子数据类型，这些类型可以在并发上下文中安全操作，而无需获取耗时的锁。请注意，atomic一词源于古希腊关于原子不可分割的假设。现代处理单元（如CPU和支持CUDA的GPU）提供了针对32位和64位整数类型进行原子操作的高效硬件级指令。此外，具有x86_64指令集的CPU还支持对由8、16或128位组成的数据类型进行原子操作。这些硬件指令允许对单个变量进行原子递增/递减，或对两个变量进行不间断的原子交换。

让我们验证使用互斥量和原子操作对变量进行并发递增时的执行时间差异。清单5.1显示了相应的代码片段。第16–24行中的闭包lock_count实现了传统方法，其中计数器变量在锁定作用域内操作以排除竞态条件。相比之下，第26–32行中的闭包atomic_count使用原子数据类型std::atomic<uint64_t>执行并发递增。原子类型在C++11提供的atomic头文件中定义（第5行）。值得注意的是，第二个闭包看起来更自然，因为它看起来完全像串行代码。

```
#include <iostream>
#include <cstdint>
#include <vector>
#include <thread>
#include <atomic> // atomic data types
#include <mutex>
#include "./../include/hpc.helpers.hpp"

int main() {
    std::mutex mutex;
    std::vector<std::thread> threads;
    const uint64_t num_threads = 10;
    const uint64_t num_iters = 100'000'000; // C++14 syntax

    auto lock_count = [
        [&] (volatile uint64_t& counter,
             const uint64_t id) -> void {
            for (uint64_t i = id; i < num_iters; i += num_threads) {
                std::lock_guard<std::mutex> lock_guard(mutex);
                (counter)++;
            }
        }
    ];

    auto atomic_count = [
        [&] (volatile std::atomic<uint64_t>* counter,
             const uint64_t id) -> void {
            for (uint64_t i = id; i < num_iters; i += num_threads)
                (counter)++;
        }
    ];

    TIMERSTART(mutex.multithreaded)
    uint64_t counter = 0;
    threads.clear();
    for (uint64_t id = 0; id < num_threads; id++)
        threads.emplace_back(lock_count, &counter, id);
    for (auto& thread : threads)
        thread.join();
    TIMERSTOP(mutex.multithreaded)

    TIMERSTART(atomic.multithreaded)
    std::atomic<uint64_t> atomic_counter(0);
    threads.clear();
    for (uint64_t id = 0; id < num_threads; id++)
        threads.emplace_back(atomic_count, &atomic_counter, id);
    for (auto& thread : threads)
        thread.join();
    TIMERSTOP(atomic.multithreaded)

    std::cout << counter << " " << atomic_counter << std::endl;
}
```

清单5.1：无竞态条件的计数。

该代码可以在符合C++14标准的编译器上使用`-atomic`标志编译：

```
g++ -O2 -std=c++14 -pthread -latomic \\
 atomic_count.cpp -o atomic_count
```

在Xeon E5-2683 v4 CPU上使用10个线程执行时，我们得到以下执行时间：

```
# elapsed time (mutex_multithreaded): 16.0775s
# elapsed time (atomic_multithreaded): 2.25695s
1000000000 1000000000
```

我们可以看到，使用原子操作比使用互斥量和锁的传统方法高效约七倍。此外，原子实现的代码更简单，同时计算出相同的结果。

### 非基本原子数据类型

C++11支持多种通用整数数据类型，位宽为8、16、32或64位[3]。此外，可以使用相同宽度的结构体在x86-64架构上定义具有硬件支持的128位原子操作。有趣的是，我们甚至可以用`std::atomic<T>`包装不同长度的结构体和对象。在这种情况下，编译器将这些对象形式上视为原子，但依赖于使用昂贵的锁进行并发操作。因此，原子接口允许在同一API范围内统一且无竞态条件地处理对象。结果是，即使底层硬件不支持相应的数据类型，您的代码仍然保持正确。

清单5.2展示了如何定义长度为24、32、48、64、80和128位的原子结构体。请注意，成员函数`is_lock_free()`可用于确定相应数据类型的操作是通过原子操作还是互斥量完成的。

```
1 #include <iostream>
2 #include <atomic>
3 
4 template <
5 typename x_value_t,
6 typename y_value_t,
7 typename z_value_t>
8 struct state {
9 
10 x_value_t x;
11 y_value_t y;
12 z_value_t z;
13 
14 // NOTE: no non-default constructor allowed
15 
16 };
17 
18 template <
19 typename R,
20 typename S,
21 typename T>
22 void status() { } // report size and if lock-free
typedef std::atomic<state_t<5, 5>> atomic_state_t;

std::cout << sizeof(atomic_state_t) << "\t"
<< atomic_state_t().is_lock_free() << std::endl;
}

int main () {
std::cout << "size:lock_free?" << std::endl;

// Let us have a look at the properties of distinct types
status<uint8_t, uint8_t, uint8_t>(); // 24 bit mutex
status<uint16_t, uint16_t, uint8_t>(); // 32 bit atomic
status<uint16_t, uint16_t, uint8_t>(); // 40 bit mutex
status<uint32_t, uint32_t, uint16_t>(); // 80 bit mutex
status<uint64_t, uint32_t, uint32_t>(); // 128 bit atomic
}
```

清单5.2：128位原子数据类型概览。

程序的输出表明，32位、64位和128位结构体是具有硬件支持的原子操作，即它们是无锁的。24位、48位和80位结构体不是无锁的。在后一种情况下，程序员必须决定是否以适当的方式对齐基于锁的原子操作，使其适合更宽的真正原子数据类型，从而受益于硬件支持。或者，可以选择一种更内存高效的实现，使用昂贵的锁。

最后，让我们做一个重要说明：将由`std::atomic<>`包装的结构体和对象不允许有构造函数。相比之下，基本数据类型可以像往常一样初始化。如果必须对成员变量进行显式初始化，您仍然可以实现一个自定义成员函数，该函数必须在将对象传递给`std::atomic`之前在要包装的对象上调用：

```
// instantiate object, initialize it and
// subsequently declare atomic type
T my_object;
my_object.init(arguments); // you have to implement init!
std::atomic<T> my_atomic_object;

// the assignment operator is equivalent
// to: my_atomic_object.store(my_object)
my_atomic_object = my_object;

// access a member variable after loading atomically
std::cout << my_atomic_object.load().member << std::endl;
```

从概念上讲，您应该将原子操作视为一段连续存储的字节，可以不间断地加载和存储。请注意，直接作用于原子的递增运算符仅针对通用整数类型提供。





## 使用比较并交换实现的原子并行最大归约

如前所述，只有在对原子变量的并发操作以不可中断的原子步骤完成时，我们才能假设程序计算出正确的结果。特别是，这意味着如果发出多个操作，可能会得到错误的结果。例如，以下代码片段是不正确的，因为我们无法保证递增是在最新状态上执行的：

```
// WARNING: this code fragment computes
// incorrect results
std::atomic<uint64_t> atomic {0};

{ // two or more threads perform this
  // equivalent to value=atomic.load()
  value = atomic; // 1st operation

  // increment the integer
  value++; // 2nd operation

  //equivalent to atomic.store(value)
  atomic = value; // 3rd operation
}
```

相比之下，简单调用 `atomic<c++>;` 是正确的，因为加载、递增和存储是在单个操作中完成的。不幸的是，原子类型仅提供有限的一组预定义操作：通用整数原子类型支持递增/递减（`operator++`/`operator--`），以及值级和位级的基本赋值，如 `operator+=`、`operator-=`、`operator&=`、`operator|=` 和 `operator^=`。最大值或最小值等常见操作并未开箱即用支持。乍看之下，这似乎是一个严格的限制；然而，我们将看到几乎可以以原子方式实现每个函数。

每个 C++11 原子数据类型都提供比较并交换（CAS）操作，可用于实现任意赋值。相应的方法是 `compare_exchange_strong()` 或 `compare_exchange_weak()`。后者效率更高，但可能会像条件等待一样遭遇虚假失败，而前者则保证非虚假行为。请注意，在大多数情况下，我们需要在循环中检查某次交换是否成功，因此更高效的弱变体通常是更好的选择。原子 `std::atomic<>` 的相应 CAS 操作接受两个参数：

- 1. 对预期存储在 `atomic` 中的值的引用，以及
- 2. 在 `atomic.load() == expected` 的约束下，将被存储在 `atomic` 中的值：

```
atomic.compare_exchange_weak(T& expected, T desired);
```

CAS 以原子方式且不中断地执行以下三个步骤：

- 1. 将给定的 `expected` 值与 `atomic` 中存储的值进行比较。
- 2. 如果 `expected` 和 `atomic` 中存储的两个值相等，则将 `atomic` 设置为给定的 `desired` 值，否则将 `atomic` 中实际存储的值写入 `expected`。
- 3. 如果步骤 2 中的交换成功，则返回 `true`，否则返回 `false`。

通俗地说，我们可以通过 `expected` 值提供对预期状态的感知，从而排除对过时状态的操作。如果我们的假设被证明是错误的，则不会执行交换。在这种情况下，我们必须显式处理错误，例如使用新的假设 `expected`（现在对应于 `atomic` 中实际存储的值）重复整个过程。请注意，弱变体即使在交换条件实际满足的情况下也可能虚假失败。因此，CAS 操作应始终在循环中执行。此规则的唯一例外是仅当单个线程使用 `compare_exchange_strong` 操作原子时。清单 5.3 展示了如何以原子方式并行计算序列的最大值。

```
1 #include <iostream>
2 #include <cstdint>
3 #include <vector>
4 #include <thread>
5 #include <atomic>
6 #include "./../include/hpc_helpers.hpp"
7
8 int main() {
9     std::vector<std::thread> threads;
10    const uint64_t num_threads = 10;
11    const uint64_t num_iters = 100'000'000;
12
13    // WARNING: this closure produces incorrect results
14    auto false_max =
15        [&](volatile std::atomic<uint64_t>* counter,
16            const uint64_t id) -> void {
17    for (uint64_t i = id; i < num_iters; i += num_threads)
18        if (i > *counter)
19            *counter = i;
20    };
21
22    // Using a compare and swap-loop for correct results
23    auto correct_max =
24        [&](volatile std::atomic<uint64_t>* counter,
25            const uint64_t id) -> void {
26    for (uint64_t i = id; i < num_iters; i += num_threads) {
27        auto previous = counter->load();
28        while (previous < i &&
29               !counter->compare_exchange_weak(previous, i)) {}
30    }
31    };
32
33    TIMER_START(incorrect_max)
34    std::atomic<uint64_t> false_counter(0);
35    threads.clear();
36 }
for (uint64_t id = 0; id < num_threads; id++)
    threads.emplace_back(false_max, false_counter, id);
for (auto& thread : threads)
    thread.join();

TIMERSTOP(incorrect_max)

TIMERSTART(correct_max)
std::atomic<uint64_t> correct_counter(0);
threads.clear();
for (uint64_t id = 0; id < num_threads; id++)
    threads.emplace_back(correct_max, &correct_counter, id);
for (auto& thread : threads)
    thread.join();

TIMERSTOP(correct_max)

std::cout << false_counter << " - "
          << correct_counter << std::endl;
}
```

清单 5.3：以原子方式确定序列的最大值。

第 15–22 行的闭包 `false_max` 偶尔会计算出错误的结果，因为第 20 行的条件和第 21 行的原子存储是两个独立操作。因此，两个或多个线程可能在随机顺序下执行赋值之前读取了相同的值。计算出的值往往小于预期结果 999,999,999。相比之下，第 25–34 行的闭包 `correct_max` 使用 CAS 循环计算出正确结果。

## 任意原子操作

在本小节中，我们实现了两种在日常编程中非常有用的原子赋值操作。第一种操作以原子方式从 `atomic` 中存储的值和另一个变量 `operand` 计算出新值（通过给定函数），随后检查是否满足某个谓词。假设我们想要计算仅限于偶数子集的序列的最大值。因此，函数是最大值映射，谓词用于检查结果是否为偶数。清单 5.4 显示了相应的代码片段。

```
#include <iostream>
#include <cstdint>
#include <vector>
#include <thread>
#include <atomic>
#include "../../include/hpc/helpers.hpp"

template <
typename atomic_t,
typename value_t,
typename func_t,
typename predicate_t>
value_t binary_atomic(
    atomic_t& atomic,
    const value_t& operand,
    func_t function,
    predicate_t predicate
{
    value_t expect = atomic.load();
    value_t target;

    do
    {
        // compute preliminary new value
        target = function(expect, operand);

        // immediately return if not fulfilling
        // the given constraint for a valid result
        if (!predicate(target))
            return expect;
    }
    // try to atomically swap new and old values
    while (!atomic.compare_exchange_weak(expect, target));

    // either new value if successful or the old
    // value for unsuccessful swap attempts
    // in both cases it corresponds to atomic.load()
    return expect;
}

int main()
{
    std::vector<std::thread> threads;
    const uint64_t num_threads = 10;
    const uint64_t num_iters = 100'000'000;

    auto even_max =
        [&] (volatile std::atomic<uint64_t>* counter,
             const uint64_t id) -> void
    {
        auto func = [] (const std::atomic<uint64_t>& lhs,
                        const uint64_t rhs) {
            return lhs > rhs ? lhs : rhs;
        };

        auto pred = [] (const std::atomic<uint64_t> val) {
            return val % 2 == 0;
        };

        for (uint64_t i = id; i < num_iters; i += num_threads)
            binary_atomic(*counter, i, func, pred);
    };

    TIMERSTART(even_max);
    std::atomic<uint64_t> even_counter{0};
    for (uint64_t id = 0; id < num_threads; id++)
        threads.emplace_back(even_max, &even_counter, id);
```



for (auto& thread : threads)
    thread.join();
TIMERSTOP(even_max);
}
// 999999998 - the biggest even number < 10^9
std::cout << even_counter << std::endl;
}

### 清单 5.4：基于二进制条件的任意原子操作。

让我们来谈谈代码。函数模板 binary_atomic（第 8–38 行）将所述方法推广到任意函数和谓词。首先，我们加载原子变量中存储的实际值，并声明一个用于所需目标值的变量（第 19–20 行）。其次，在第 24 行计算我们期望值和操作数的函数值。第三，如果计算出的函数值不满足给定约束，我们立即终止交换尝试（第 28–29 行）。否则，我们迭代尝试用新值交换旧值（第 32 行）。如果交换不成功，我们执行循环的另一次迭代，直到成功或违反约束。形式为

```
predicate(atomic, operand) ? f_true(atomic, operand) :
    f_false(atomic, operand);
```

的三元条件原子赋值也可以通过 CAS 循环实现。在偶数最大值的情况下，谓词指的是布尔表达式 operand > atomic && operand % 2 == 0，函数 f_true 简单地返回 operand，而 f_false 返回原子变量中存储的值。清单 5.5 显示了相应的代码片段。请注意，此实现比第一个稍慢，因为如果不满足约束，我们会重写旧值。

```
#include <iostream>
#include <cstdint>
#include <atomic>
#include <thread>
#include <atomic>
#include "../../include/hpc_helpers.hpp"
template <
    typename atomic_t,
    typename value_t,
    typename func_t,
    typename func_t,
    typename predicate_t>
value_t ternary_atomic(
    atomic_t& atomic,
    const value_t& operand,
    func_t pos_function,
    func_t neg_function,
    predicate_t predicate) {
value_t expect = atomic.load();
value_t target;

do {
  // ternary block: pred ? pos_function : neg_function
  if (predicate(expect, operand))
    target = pos_function(expect, operand);
  else
    target = neg_function(expect, operand);

  // try to atomically swap new and old values
} while (atomic.compare_exchange_weak(expect, target));

// either new value if successful or the old
// value for unsuccessful swap attempts
// in both cases it corresponds to atomic.load()
return expect;
}

int main() {
  std::vector<std::thread> threads;
  const uint64_t num_threads = 10;
  const uint64_t num_iters = 100'000'000;

  auto even_max = num_threads - 1;

  [&] (volatile std::atomic<int64_t>& counter,
      const auto& id) -> void {
    auto pos_func = [] (const auto& lhs,
                        const auto& rhs) {
      return lhs;
    };

    auto neg_func = [] (const auto& lhs,
                        const auto& rhs) {
      return rhs;
    };

    auto pred = [] (const auto& lhs,
                    const auto& rhs) {
      return lhs > rhs && lhs % 2 == 0;
    };

    for(uint64_t i = id; i < num_iters; i += num_threads)
      ternary_atomic(++counter, 1, pos_func, neg_func, pred);
  };

  TIMERSTART(even_max)
  std::atomic<int64_t> even_counter(0);
  for (uint64_t id = 0; id < num_threads; id++)
    threads.emplace_back(even_max, &even_counter, id);
  for (auto& thread : threads)
    thread.join();
}

76 TIMERSTOP(even_max)
77
78 std::cout << even_counter << std::endl;
79 }
```

### 清单 5.5：基于三元条件的任意原子操作。

显然，我们可以用几行代码表达带有非平凡约束的复杂原子函数。最后请允许我补充一点：本节主要关注整数类型，但只要你能在位级将其表示为整数，就可以将此方法扩展到任何其他数据类型。例如，你可以通过在结构体中存储两个 64 位整数来设计一个 128 位的高精度浮点数据类型。随后，相关的加法、减法、乘法、除法、平方根等运算必须由你使用 CAS 循环来实现。有兴趣的读者可参阅 [2]，以了解关于双栈技术用于近似高精度浮点值的详细讨论。

## ABA 问题

原子操作既快速又通用。然而，与基于互斥锁的锁相比，它们有一个小缺点。如果两个或多个线程尝试获取锁，我们可以确定每个线程在终止后最终都会获取它。因此，每个线程都对数据进行了修改。使用 CAS 循环时情况不一定如此。假设我们想要实现原子取反：将零改写为一，反之亦然。在此背景下，可能出现以下情况：

- 1. 线程 0 读取值为 0 的原子变量，并尝试将其改为 1，但尚未执行 CAS。
- 2. 线程 1 读取值为 0 的原子变量，并成功将其改为 1。
- 3. 线程 1 读取值为 1 的原子变量，并成功将其改为 0。
- 4. 线程 0 最终执行 CAS 并成功，因为原子变量处于预期的状态 0。

在第 4 阶段，线程 0 无法区分它是改变了第 1 阶段的状态还是第 3 阶段的状态。第 4 阶段的 CAS 对第 2 阶段和第 3 阶段进行的更改是“盲”的。因此，该状态不能用于同步目的。相比之下，基于锁的方法会在第 1 阶段和第 4 阶段不间断地执行，因为线程 1 无法在中间获取锁。

这一观察在文献中被称为“ABA 问题”。幸运的是，可以通过引入专门的计数器变量来解决此问题，该变量原子地计算状态被修改的次数。然而，有效载荷及其对应的计数器必须打包到单个原子数据类型中。一个合理的选择如下：我们将二进制有效载荷编码在整数的最高有效位中，并使用剩余位进行计数。然而，在设计高效的无锁数据结构（如动态数组 [1] 和并发哈希映射 [4]）时，ABA 问题仍然是一个关键挑战。

### 5.2 工作共享线程池（树遍历）

本节讨论线程间的工作共享方法。假设我们有一个线程池，其中固定容量为 c > 1 的空闲线程，如第 4.6 节所述。随后，我们提交一个由单个线程执行的任务。因此，除非有人提交新作业，否则我们池的利用率仍然保持在 1/c 的低水平。为了提高资源利用率，可以采用以下调度策略：每个执行任务的线程（最初为一个）将其部分工作负载与其他空闲线程共享，只要活动线程数小于容量 c。在以下内容中，我们扩展了第 4.6 节中的自定义线程池实现，以支持线程间的动态工作重新分配。

## 工作共享线程池的用例

在开始编码之前，让我们先看一个典型用例。假设我们想要使用递归方案遍历二叉树，如清单 5.6 所示。在每个节点，我们执行一些计算密集型操作。

```
#include <iostream>
#include <cstdint>
#include "../include/hpc_helpers.hpp"
void waste_cycles(uint64_t num_cycles) {
    volatile uint64_t counter = 0;
    for (uint64_t i = 0; i < num_cycles; i++)
        counter++;
}
void traverse(uint64_t node, uint64_t num_nodes) {
    if (node < num_nodes) {
        // do some work
        waste_cycles(1e15);
        // visit your children more often!
        traverse(2*node+1, num_nodes);
        traverse(2*node+2, num_nodes);
    }
}
int main() {
    TIMERSTART(traverse)
    traverse(0, 1<<20);
    TIMERSTOP(traverse)
}
```

### 清单 5.6：使用递归的顺序树遍历。

让我们来谈谈代码。递归函数 traverse 通过为左子节点（2 · node + 1）和右子节点（2 · node + 2）递归调用自身，隐式地枚举树的 num_nodes 个节点，直到到达叶子。此外，我们通过在 for 循环中浪费周期来模拟计算密集型任务。请注意，关键字 volatile 防止编译器执行（诚然非常高效的）替换 counter += num_cycles;（第 8–9 行）。最后，我们在 main 函数中为树的根节点调用 traverse。工作共享并行实现可以类似于清单 5.7 所示的代码来实现。

```
#include <cstdlib>
#include <cstdint>
#include "threadpool.hpp"
#include "../include/hpc_helpers.hpp"

ThreadPool TP(8); // 8 threads do the job

void waste_cycles(uint64_t num_cycles) {
    volatile uint64_t counter = 0;
    for (uint64_t i = 0; i < num_cycles; i++)
        counter++;
}

void traverse(uint64_t node, uint64_t num_nodes) {
    if (node < num_nodes) {
        // do some work
        waste_cycles(1e15);

        // try to execute the left branch using
        // a potentially idling thread
        TP.spawn(traverse, 2*node+1, num_nodes);

        // execute the right branch sequentially
        traverse(2*node+2, num_nodes);
    }
}

int main() {
    TIMERSTART(traverse)
    TP.spawn(traverse, 0, 1<<20);
    TP.wait_and_stop();
    TIMERSTOP(traverse)
}
```

### 清单 5.7：使用递归工作共享方案的并行树遍历。

代码与顺序版本几乎相同。唯一的区别是，我们尝试将左分支的计算委托给池中的另一个线程，即，在每个节点我们都可能



将工作一分为二，直到没有空闲线程为止。最后，我们仅将根节点提交给线程池，以启动并行计算。

这种工作共享线程池的实际实现，在使用八个线程的Xeon E5-2683 v4 CPU上，大约用11秒完成整棵树的并发遍历。相比之下，串行版本大约运行90秒。因此，我们通过对代码仅做微小修改，就观察到了线性加速比。

## 工作共享的实现

在本小节中，我们讨论如何扩展第4.6节中的线程池。如果你之前未读过该节，我们强烈建议重新阅读讨论过的代码示例，因为我们只展示实现工作共享所需的源代码修改部分。

让我们从线程池的成员变量开始。首先，每次尝试委派工作时，我们都必须查询存储在active_threads中的已执行任务数量，并将其与线程池的容量进行比较。这必须在没有竞态条件的情况下完成，因此我们要么使用慢速锁保护变量active_threads的读取，要么改用高效的原子类型。显然的选择是后者。其次，我们需要另一个条件变量cv_wait，用于同步线程池最终的wait_and_stop()调用。这是必要的，因为我们的spawn方法不返回用于同步的相应future对象。因此，wait_and_stop()确保所有已提交到线程池的任务都已终止。清单5.8展示了讨论过的修改。

```
#ifndef THREAD_POOL_HPP
#define THREAD_POOL_HPP

#include <cstdint>
#include <future>
#include <vector>
#include <queue>
#include <thread>
#include <mutex>
#include <atomic>     // do not forget to include this
#include <condition_variable>

class ThreadPool {
private:
    // storage for threads and tasks
    std::vector<std::thread> threads;
    std::queue<std::function<void()>> tasks;

    // primitives for signaling
    std::mutex mutex;
    std::condition_variable cv, cv_wait; // another cv

    // the state of the thread, pool
    bool stop_pool;
    std::atomic<uint32_t> active_threads; // now atomic
    const uint32_t capacity;
};
```

清单5.8：我们工作共享线程池的初始部分。

修改很简单：在第10行包含atomic头文件，在第27行将变量active_threads改写为原子类型，最后在第23行添加另一个条件变量。

此时，我们需要确保当所有任务都完成计算时，能正确地向线程池的wait_and_stop()方法发出信号。为此，在每次成功执行任务后，我们检查任务队列是否为空，并且是否没有正在运行的线程在执行任务。清单5.9展示了函数after_task_hook()中必要的修改。请注意，整个函数已被锁包围，因此我们不需要再获取另一个锁。

```
1 // will be executed after execution of a task
2 void after_task_hook() {
3 active_threads--;
4
5 // this synchronization step is new
6 if (active_threads == 0 && tasks.empty()) {
7 stop_pool = true;
8 cv_wait.notify_one();
9 }
10 }
```

清单5.9：任务执行后钩子的修改。

wait_and_stop()的实现很简单：我们在条件变量cv_wait上执行条件等待（参见清单5.10）。该方法会阻塞主线程，直到所有任务完成。这一步很重要，以避免我们立即到达main函数的末尾，否则会导致调用线程池的析构函数。

```
1 // public member function
2 void wait_and_stop() {
3
4 // wait for pool being set to stop
5 std::unique_lock<std::mutex> unique_lock(mutex);
6
7 auto predicate = [&] () -> bool {
8 return stop_pool;
9 };
10
11 cv_wait.wait(unique_lock, predicate);
12 }
```

清单5.10：线程池同步的新函数。

最后，我们必须实现spawn方法，该方法将工作委派给其他空闲线程。清单5.11展示了相应的代码片段。

```
1 // public member function template
2 template <
3 typename       Func,
4 typename ...   Args>
5 void spawn(
6 Func &&        func,
7 Args &&...     args) {
8
9 if (active_threads < capacity) // enqueue if idling
10     enqueue(func, args...); // process sequentially
11 else
12     func(args...);
13 }
```

清单5.11：委派工作的新函数。

可变参数函数模板spawn接受一个带有任意数量参数args的函数func。首先，我们使用原子变量active_threads检查活动线程数是否小于线程池的容量。如果我们得出结论认为仍有空闲线程，则通过enqueue向队列提交一个新任务。否则，我们在调用线程中顺序执行该任务。

请注意，这段代码有一个小缺陷。考虑两个线程在发出enqueue之前短时间内依次执行查询if (active_threads < capacity)。在这种情况下，如果只有一个空闲线程，则两个任务中只有一个能被处理，另一个将进入任务队列而不会立即被处理。尽管如此，这种行为不会影响线程池的正确性。一个严格的解决方法是使用双重检查锁定模式（Double-Checked Locking Pattern, DCLP），即先原子地检查约束，然后在成功的情况下在锁定作用域内重复检查并与enqueue一起执行。从历史上看，由于之前的C++标准缺乏内存模型，DCLP在C++11发布前一直被视为有缺陷的反模式。感兴趣的读者可参阅[5]以获取该主题的详细概述。

### 5.3 并行图搜索（二进制背包问题）

如果并行代码表现出线性加速比，即加速比与所用处理单元数量相同，则被认为是高效的。在理论上，线性加速比是我们可能实现的最佳加速比。然而，我们有时会遇到由更好的缓存特性引起的超线性加速比。例如，如果我们处理大矩阵的本地副本，由于处理数据的局部性更好，可能会从更多缓存命中中受益。另一个例子是双插槽CPU，与单个CPU相比，它提供了双倍的缓存。这些超线性加速比的出现可以通过克服相应硬件架构的资源限制来解释。

然而，如本节所示，我们甚至可能在不克服资源限制的情况下遇到虚假的超线性加速比。表现出这种行为的一类代表性算法是分支定界算法，它们在确定全局最优解的同时递归生成解候选。旅行商问题和二进制背包问题是流行的例子，在这些问题中，通过递归遍历隐式可枚举解候选的空间，从所有可能状态的集合中确定全局最优状态。在本节中，我们专注于背包问题。

表5.1 一个容量约束为c = 200的背包问题示例，包含按价值密度排序的n = 4个物品。在2^4 = 16个解候选中，最优解J* = {1, 2}的累积价值为196，重量为185，不包括物品0，尽管它是单位重量最有价值的物品。

| 物品 | 价值 | 重量 | 价值密度 |
| :--- | :--- | :--- | :--- |
| 0 | 97 | 91 | 1.06593 |
| 1 | 98 | 92 | 1.06522 |
| 2 | 98 | 93 | 1.05376 |
| 3 | 92 | 91 | 1.01099 |

### 二进制背包问题

二进制背包问题是一个优化任务，小偷试图将最多n个对象h ∈ {0, ..., n − 1}（价值为V[h]，重量为W[h]）装入容量有限的背包中。对于每个对象h，小偷可以决定是否拿走它或留下它。目标是在不违反容量约束的前提下，最大化所选对象的累积价值。从数学上讲，我们感兴趣的是在所有索引子集J ⊆ I := {0, ..., n − 1}中，找到最优子集J* ⊆ I，使得

```
J* := argmax_{J ⊆ I} ∑_{j ∈ J} V[j] subject to: ∑_{j ∈ J} W[j] ≤ c . (5.1)
```

示例见表5.1。
对于仅为整数重量的情况，存在一个伪多项式算法，它借助动态规划在O(n · c)时间和空间内解决这个NP完全问题。然而，我们希望使用分支定界算法来确定最优解，该算法递归探索完整的状态空间。显然，填充背包有2^n种不同的可能性。我们的程序应能装入最多n = 32个对象，以便我们可以将容器状态存储在无符号整数变量中。此外，我们希望在另一个无符号整数中记住对象的最优累积值（全局上界）。因此，全局状态和累积值可以打包成一个64位宽的原子整数。使用CAS循环，我们可以以无锁方式并发更新全局状态。

状态空间可以表示为一棵二叉树（参见图5.1）。在每个层级h < n，我们决定要么选取物品h，要么将其留下。在每个节点，我们必须计算候选项的新累积价值和重量，然后将其与容量c和全局状态global_state进行比较。如果候选项的累积重量超过容量限制，则可以安全地剪枝该状态及其对应的子树，因为不可能从中生成有效解。此外，我们通过过度乐观地估计未来状态的价值，在每个节点定义一个局部上界。假设初始索引集按某种方式排序，使得相关的价值密度不递增，即

```
V[0]/W[0] ≥ V[1]/W[1] ≥ ... ≥ V[h]/W[h] ≥ ... ≥ V[n-1]/W[n-1] . (5.2)
```



![](img/060e94bd0995d0022741c9074160fafb_156_0.png)

图 5.1 以二叉树表示的状态空间可视化。我们从根节点开始，依次决定是否选取物品 0（右分支）或将其舍弃（左分支）。满二叉树底部的每个叶节点都对应一个可能的解候选。

在高度为 h 的节点处，我们可以通过贪心地选取下一个价值密度最高的连续物品，直到超过容量，从而对最终候选的累积值进行上界估计。由于我们放宽（忽略）了容量约束，这个上界必须大于最优解。如果这个上界的值小于全局下界（最初由一个有效解生成），我们可以安全地剪枝该候选及其对应的子树，因为不可能创建出累积值高于全局状态值的解候选。

## 顺序实现

让我们开始编码。清单 5.12 展示了我们程序的头部。最初，我们定义了两个辅助结构体：`generic_tuple_t`（第 6–22 行）用于存储值和重量的对（`V [h], W [h]`），而 `state_t`（第 24–38 行）由全局迄今观察到的最佳值和编码选取物品的相应二进制掩码组成。请注意，`state_t` 稍后将被 `std::atomic` 包装，因此我们不允许实现构造函数。此外，为了方便，我们缩写了使用的数据类型（第 41–45 行），随后声明了全局状态、背包容量、物品数量以及用于存储值和重量的向量（第 48–51 行）。

```
1 #include <algorithm> // std::sort
2 #include <iostream> // std::cout
3 #include <vector> // std::vector
4 #include <random> // std::uniform_int_distribution
5
6 template <
7     typename value_t_,
8     typename weight_t_>
9 struct generic_tuple_t {
10        value_t_ value;
11        weight_t_ weight;
12 };
13
14 // expose types
15 typedef value_t_ value_t;
16 typedef weight_t_ weight_t;
17
generic_tuple_t(
    value_t value,
    weight_t weight) : value(value),
                      weight(weight) {}
};
template <
    typename bmask_t,
    typename value_t>
struct state_t {
    bmask_t bmask = 0;
    value_t value = 0;
    // expose template parameters
    typedef bmask_t bmask_t;
    typedef value_t value_t;
    // non-default constructors are not allowed
    // when wrapped with std::atomic<state_t>
};
// shortcuts for convenience
typedef uint64_t index_t;
typedef uint32_t bmask_t;
typedef uint32_t value_t;
typedef uint32_t weight_t;
typedef generic_tuple_t<value_t, weight_t> tuple_t;
// the global state encoding the mask and value
state_t<bmask_t, value_t> global_state;
const value_t capacity(1500);
const index_t num_items(32);
std::vector<tuple_t> tuples;
```

清单 5.12：背包代码的初始部分。

现在我们可以继续进行清单 5.13 中元组 (V[h], W[h]) 的初始化。我们从 80 到 99（包含）的范围内均匀整数分布中采样 n 对值和重量。这是通过标准库中的梅森旋转伪随机数生成器完成的（第 14-20 行）。最后，元组在第 23-28 行根据公式 (5.2) 进行排序，使得值与重量的商不递增。

```
// initializes Knapsack problem
template <
    typename tuple_t,
    typename index_t>
void populate_list(
    std::vector<tuple_t>& tuples,
    index_t num_entries) {
    // recover the types stored in tuple_t
    typedef typename tuple_t::value_t value_t;
    typedef typename tuple_t::weight_t weight_t;
    // <C++11 random number generator
    std::mt19937 engine(0); // mersenne twister
    std::uniform_int_distribution<value_t> r_v_w(80, 100);
    std::uniform_int_distribution<value_t> r_h_w(80, 100);
#endif
    // generate pairs of values and weights
    for (index_t index = 0; index < num_entries; index++)
        tuples.emplace_back(r_v_w(engine), r_h_w(engine));
    // sort two pairs by value/weight density
    auto predicate = [] (const auto& lhs,
                         const auto& rhs) -> bool {
        return lhs.value * rhs.weight > rhs.value * lhs.weight;
    };
    std::sort(tuples.begin(), tuples.end(), predicate);
}
```

清单 5.13：值和重量的初始化。

二叉树的遍历逻辑如清单 5.14 所示。让我们从解释核心方法 traverse（第 115–147 行）开始。首先，我们在第 125 行确定高度位置处二进制掩码中的相应位。如果该位设置为 1，我们将关联物品装入背包。因此，我们需要调整元组中存储的收获的值和重量（第 126–127 行）。如果我们超过了背包的容量，可以终止递归候选生成，因为我们无法从当前状态生成进一步的有效解（第 130–131 行）。否则，我们找到了一个有效解，随后在第 134 行使用第 81–92 行中的辅助方法 sequential_update 与全局状态进行比较。它将我们当前的解候选与最佳全局解进行比较，并在有改进时执行更新。

下一步是可选的，但它可能显著加快二叉树的遍历（在我们的情况中快了一个数量级）。我们计算背包问题的一个放宽解，它通过从位置 height+1 开始贪心地装入物品直到超过容量，从而高估了收获的实际可实现值（第 94–113 行）。计算出的值 dantzig_bound(height+1, tuple) 很可能过高，因为它假设我们可以将分数物品装入背包。尽管如此，你可以利用这种高估来排除可能的解候选，如果其值小于最佳观察到的全局解的值。请注意，由于我们在初始化步骤中已经根据价值密度对元组进行了排序，因此可以用一个简单的 for 循环实现贪心装入策略。

traverse 方法的最后部分（第 143–147 行）递归生成两个新的解候选：一个选取位置 height+1 处的物品，另一个将其舍弃。如果所有新的解候选都被第 134 行的全局界、第 139–149 行的局部界剪枝，或者我们已到达二叉树的叶节点，则遍历例程终止。最坏情况下的遍历需要探测所有 2^n 个物品组合。

```
template <
    typename tuple_t,
    typename bmask_t>
void sequential_update(
    tuple_t t,
    bmask_t bmask) {
    if (global_state.value < t.value) {
        global_state.value = t.value;
        global_state.bmask = bmask;
    }
}
template <
    typename index_t,
    typename tuple_t>
typename tuple_t::value_t dantzig_bound(
    index_t height,
    tuple_t tuple) {
    auto predicate = [&] (const index_t& i) {
        return i < num_items &&
               tuple.weight < capacity;
    };
    // greedily pack items until backpack full
    for (index_t i = height; predicate(i); i++) {
        tuple.value += tuples[i].value;
        tuple.weight += tuples[i].weight;
    }
    return tuple.value;
}
template <
    typename index_t,
    typename tuple_t,
    typename bmask_t>
void traverse(
    index_t height, // height of the binary tree
    tuple_t tuple, // weight and value up to height
    bmask_t bmask) { // binary mask up to height
    // check whether item packed or not
    const bool bit = (bmask >> height) % 2;
    tuple.weight += bit * tuples[height].weight;
    tuple.value += bit * tuples[height].value;

    // check versus maximum capacity
    if (tuple.weight > capacity)
        return; // my backpack is full

    // update global lower bound if needed
    sequential_update(tuple, bmask);
    //
    // calculate local Dantzig upper bound
    // and compare with global upper bound
    auto bsf = global_state.value;
    if (dantzig_bound(height + 1, tuple) < bsf)
        return;
    //
    // if everything was fine generate new candidates
    if (height + 1 < num_items) {
        traverse(height + 1, tuple, bmask | (1 << (height + 1)));
        traverse(height + 1, tuple, bmask);
    }
}
```

清单 5.14：解空间的递归遍历。

最后，我们在 main 函数中实现实际计算。相应的代码片段如清单 5.15 所示。首先，我们在第 151 行使用上述辅助函数 init_tuples 初始化元组。其次，我们在第 154–155 行对根节点下方的左分支和右分支执行两次递归遍历：一次选取第一个物品，另一次将其舍弃。第 160–165 行的其余代码报告最优值，并使用整数 bmask 的二进制分解打印二进制掩码。

```
int main() {
    // initialize tuples with random values
    init_tuples(tuples, num_items);
    //
    // traverse left and right branch
    traverse(0, tuple_t(0, 0), 0);
    traverse(0, tuple_t(0, 0), 1);
    //
    std::cout << "value " << global_state.value << std::endl;
    auto bmask = global_state.bmask;
    for (index_t i = 0; i < num_items; i++) {
        std::cout << bmask % 2 << "";
        bmask >>= 1;
    }
    std::cout << std::endl;
}
```

清单 5.15：背包程序的 main 函数。

在 Xeon E5-2683 v4 CPU 上执行的顺序程序在大约 2.4 秒内获得最优解：

```
value 1571
111111111111110001000100000000
```





请注意，如果移除第138-140行中的可选局部边界，计算相同结果需要超过22秒。所讨论的技术也适用于旅行商问题：全局状态存储当前最短有效巡回路线的长度以及已访问城市的序列。

## 并行实现

描述的算法并行化很简单。令 p = 2^(h+1) 为某个整数 h ≥ 0 时可用的处理单元数量，那么我们可以使用专用线程并发处理二叉树第 h 层中的每个节点及其关联分支。例如，设 h = 0，那么我们可以使用 p = 2 个线程独立计算根节点下方的左分支和右分支。此外，前一节中提出的工作共享策略也是可行的：我们将节点的左分支委派给线程池中空闲的线程。不幸的是，线程池相对昂贵的调度逻辑会掩盖上述轻量级遍历方案中工作共享的好处。

此外，我们还必须检查代码中是否存在潜在的竞态条件。二进制掩码 bmask 以及相应的累积值和权重元组均仅按值复制。因此，我们可以排除在递归调用分支期间对共享资源的并发访问。尽管如此，全局状态仍会被不同线程同时更新，这可能导致结果不正确。因此，第48行中的结构体 global_state 应由 std::atomic 包装：

```
std::atomic<state<bmask_t, value_t>> global_state;
```

我们还必须修改第81–92行中的辅助函数 sequential_update，以支持基于CAS循环的无锁更新（参见清单5.16）。

```
template <
typename tuple_t,
typename bmask_t,
void atomic_update(
tuple_t& tuple,
bmask_t& bmask
) {

typedef typename tuple_t::value_t value_t;

auto g_state = global_state.load();
auto l_value = tuple.value;
state<bmask_t, value_t> target;

do {
// exit if solution is not optimal
if (g_state.value > l_value)
return;

// return the desired target
target.value = l_value;
target.bmask = bmask;
}
} while (!global_state.compare_exchange_weak(g_state, target));
}
```

清单5.16：全局状态的无锁更新。

首先，全局状态的副本被原子地存储在变量 g_state 中。其次，如果当前解的累积值高于全局解，我们会连续尝试原子地交换本地状态 target（由 bmask 和 tuple.value 组成）与全局状态。最后，我们使用前一节中的线程池来计算根节点下方的两个分支（参见清单5.17）。

```
#include "threadpool.hpp"

int main () {
    ThreadPool TP(2); // 2 threads are sufficient

    // initialize tuples with random values
    init_tuples(tuples, num_items);

    // traverse left and right branch
    TP.spawn(traverse_index, tuple, tuple, bmask, >,
        0, tuple(0, 0), 0);
    TP.spawn(traverse_index, tuple, tuple, bmask, >,
        0, tuple(0, 0), 1);

    // wait for all tasks to be finished
    TP.wait_and_stop();

    // report the final solution
    auto g_state = global_state.load();
    std::cout << "value " << g_state.value << std::endl;

    auto bmask = g_state.bmask;
    for (index_t i = 0; i < num_items; i++) {
        std::cout << bmask % 2 << " ";
        bmask >>= 1;
    }
    std::cout << std::endl;
}
```

清单5.17：用于背包问题并发计算的主函数。

在Xeon E5-2683 v4 CPU上使用两个线程运行的并行程序在不到0.6秒内获得最优解：

> value 1571
> 11111111111111110001000100000000

这有些令人惊讶，因为单线程实现计算相同结果大约需要2.4秒：这比我们使用两个线程的并发版本慢四倍。观察到的4倍超线性加速比可以由并行实现的并发遍历方案来解释。

从根节点开始，串行版本在遍历右分支（选取物品0）之前，被迫先在左分支（不选物品0）中找到一个合理的解。然而，物品0具有最高的价值密度，因此在遍历左分支期间，全局状态很可能存储一个次优解。结果，局部Dantzig边界几乎没有剪枝能力，即我们不太可能在树的早期层级排除解候选者。相比之下，并发遍历方案并行探索二叉树。当线程0在左分支中观察到相同的次优解时，线程1同时在右分支中发现高质量解。结果，全局状态在几个步骤内存储了一个近乎最优的解，该解可用于过度剪枝左分支中较差的解。通俗地说，并发遍历是深度优先搜索和广度优先搜索的一种非平凡混合，与使用纯深度优先搜索方案的传统串行算法相比，它允许更有效地剪枝解候选者。

这一观察可以推广到其他为了找到最优解而穷举探测候选者的算法。当两个或多个线程共享一个可被利用以排除大部分状态空间的全局状态时，就会出现这种虚假的超线性加速现象。一个平凡的例子是在图中并发搜索节点。如果一个线程发现具有所需属性的节点，它可以通过原子地写入布尔变量 is_found=true 来简单地通知其他线程停止。

你可能会争辩说，我们实际上并未观察到任何超线性加速，因为至少存在一个串行算法，它以与并发算法完全相同的顺序遍历数据结构。我们甚至可以找到一个总步骤数少于并发实现的串行算法。事实上，我们可以通过交换串行算法主函数中的两个遍历调用，来消除我们背包实现中显著加速的神秘性。

### 5.4 展望

既然本章即将结束，我们想提及一些未详细讨论的事项。C++11方言的多线程API通常被认为是该版本的主要贡献。原子函数被视为一种花哨的额外功能，它允许以无锁方式实现平台无关的应用程序。然而，后者实际上是根本贡献，因为原子操作在不同硬件架构上的行为可能大相径庭。C++11原子保证的不仅仅是每个读-修改-写操作不被中断这一简单事实。它们还隐含了必须在每个配备相应C++11编译器的硬件架构上强制执行的内存顺序约束。例如，某些架构（如ARM）允许重新排序应用程序二进制代码中指定的指令，而Intel CPU则有相对严格的顺序保证。让我们通过一个代码示例来演示这一点：

```
payload_t payload;
std::atomic<uint8_t> flag;
...
payload = some_payload; // set the payload
flag.store(1); // signal others to start
```

这里我们将一个有效载荷结构体的任意实例设置为某个值。这可能是一个视频序列或任何其他由一个或多个线程并行处理的数据。原子变量 flag 被设置为1，以向可能正在等待的线程发出信号，表明它们可以开始计算。在接收方，代码看起来类似于这样：

```
while(!flag.load()); // busy wait
process(payload); // read the payload
```

在两种情况下，天真的编译器都无法看到有效载荷结构体与原子标志之间的任何依赖关系，因此可以安全地假设设置/读取有效载荷是可以互换的。即使编译器在代码生成过程中保持了正确的顺序，ARM CPU也可能重新排序相应的指令，这将导致代码不正确。因此，原子操作必须保证程序的顺序一致性得到保留。C++11通过一个专用的内存模型来实现这一点，该模型在默认设置下表现得如天真所期望，但也可以放宽到不那么严格的行为。虽然对内存模型进行精细调整可能对ARM等弱序架构上的应用性能产生显著影响，但在表现出相对强内存顺序的Intel x64-64 CPU上，这种影响几乎不可察觉。因此，我们省略不同内存排序模式的细节，坚持默认行为：

假设我们获取（锁定）一个互斥量，并在临界区之后立即释放（解锁）它。从性能角度来看，这并不十分明智，但将任何在锁定之前发出的操作移动到临界区内部是完全有效的，除非它破坏了顺序一致性（你不能在不违反依赖关系的情况下将语句 x=1; 移动到 y=x; 之后）：

```
std::mutex mutex;

statement_that_could_be_moved_below();

// ||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
// vvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvv
mutex.lock(); // <-- acquire
// critical code section goes here
mutex.unlock(); // <-- release
// ||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
statement_that_could_be_moved_above();
```

对于任何在解锁之后发出的指令，上述说法均成立：我们可以将其移动到锁定范围内而不会损害程序的正确性。相比之下，不应允许将任何在锁定范围内发出的指令移动到释放操作之下或获取操作之上，因为这将违背互斥量的目的。换言之，获取和释放互斥量都充当单向内存屏障，具有以下属性：

- 1. 在获取操作之后发出的任何内存操作不得移动到获取操作之上。
- 2. 在释放操作之前发出的任何内存操作不得移动到释放操作之下。

上述获取-释放语义也适用于原子操作。在默认内存顺序（std::memory_order_seq_cst）下的原子存储操作表现得像一个释放操作。有效载荷在设置之前被修改


将标志设置为一，因此在释放点必须对其他线程可见。默认内存顺序下的原子加载类似于 acquire：我们可以确保读取有效载荷在加载之后发出。这种行为对于确保正确结果至关重要。因此，对于默认内存顺序，你始终可以假设 (i) 原子存储之前写入的任何内容都不会被移动到存储之后，以及 (ii) 原子加载之后读取的任何内容都不会被移动到加载之前。

总结来说，原子操作不仅仅是不可中断的读-修改-存储指令：在使用默认内存顺序时，它们保证对同一变量的存储和加载之间具有额外的同步属性。尽管如此，C++11 允许放宽这些同步属性，从而能够对内存屏障属性进行精细调整。例如，最弱的内存顺序 std::memory_order_relaxed 去除了任何同步或顺序属性，结果是一个仅保证不中断的存储和加载的普通原子操作。这可能导致具有不可预测同步行为的潜在错误代码。因此，我们强烈建议完全避免使用非默认内存顺序设置，除非你为具有弱内存模型（如 ARM）的硬件架构开发高性能应用程序。

### 5.5 附加练习

- 1. 编写一个高效的并行程序，计算 n 个浮点数数组中的最大元素。首先，将数组划分为大小相等的部分，并对每个片段并发地执行局部最大归约。随后，使用锁或原子操作合并部分结果。比较执行时间。哪种方法性能更好？

- 2. 开放寻址哈希映射是一种数据结构，允许高效地存储和查询键值对（在某些条件下甚至可在常数时间内完成）。在以下内容中，我们假设键和值均为 32 位无符号整数。n 个键和值要么作为结构体数组存储在不同位置，要么作为数组结构体交错存储。为简单起见，我们选择后一种配置（key0, val0, key1, val1, ..., key_{n-1}, val_{n-1}）。所有键均用占位符 \(\theta := 2^{32} - 1\) 初始化，表示相应的槽位为空。键值对 (key, val) 的插入和查询按以下方式完成：

  - a. 我们使用适当的哈希函数对键进行哈希，例如无冲突的 Murmur 哈希整数最终化器。

    ```cpp
    uint32_t fmx32 (uint32_t key){
        key ^= key >> 16;
        key *= 0x85ebca6b;
        key ^= key >> 13;
        key *= 0xc2b2ae35;
        key ^= key >> 16;
        return key;
    }
    ```

    随后计算相应的槽位为 fmx32(key) % n。请注意，取模运算可能会引入冲突，即多个键映射到同一槽位。现有键的值会被覆盖。

  - b. 我们探测相应槽位中的键是否相同或为空占位符，如果成功，则同时写入键和值。否则，我们在邻域中线性探测，查找是否存在相同的键或空槽位。键值对将插入到原始位置旁边的第一个有效槽位中。

  - c. 查询的执行方式类似。我们计算槽位的位置，并向右探测，直到找到所需的键或遇到空占位符。在后一种情况下，我们可以保证该键未存储在哈希映射中。

使用上述线性探测方案实现开放寻址哈希映射的顺序版本。彻底检查你的实现是否存在错误。随后，设计一个基于锁的并行版本，保证插入不存在竞态条件。你能否通过使用多个锁来提高插入性能？最后，实现一个使用 CAS 循环执行插入的无锁版本。从代码复杂度和性能方面比较基于锁和无锁的实现。

- 3. 重新审视上述练习。罗宾汉哈希（RHH）是开放寻址哈希映射的一种略有修改的变体 [6]。我们为每个键值对添加一个额外的计数器，用于存储线性探测阶段执行的跳跃次数。请注意，RHH 也可以与其他探测方案（如二次探测或混沌探测）一起使用。“富”键值-计数三元组在插入过程中执行的跳跃次数少于“穷”三元组。RHH 对探测方案引入了以下修改：每当穷三元组在探测过程中遇到富三元组时，穷三元组将存储在富三元组的位置。随后，探测将继续使用富三元组，直到找到空槽位或更富的三元组。RHH 在较高负载因子（存储元素数量/容量）下表现更好，因为它在插入过程中自动平衡探测长度。

  - a. 你能利用三元组中存储的计数器来加速查询步骤吗？

  - b. 实现一个使用 128 位存储键值-计数三元组的无锁罗宾汉哈希映射。

  - c. 扩展你的实现以支持任意宽度的键、值和计数器，例如键 20 位、值 20 位、计数器 24 位。

- 4. 重新审视第 4.6 节中 Boggle 游戏的规则。在你选择的搜索引擎中查询“英文字典文本文件”以找到包含英文单词的文本文件。随后将单词存储在哈希集 `std::unordered_set<string>` 中，并实现一个常数时间函数 bool `is_word(std::string word)` 用于查询英文单词。按以下步骤进行：

  - a. 实现一个顺序回溯算法，递归枚举 4 × 4 Boggle 棋盘上的所有有效路径。通过传递已访问单元格的二进制掩码来防止单元格被访问两次：16 位整数应足以对整个棋盘进行编码。将有效解存储在专用的字符串向量中。

  - b. 通过为 16 个单元格中的每一个生成一个线程来并行化你的顺序实现。你的代码是否没有竞态条件？如果没有，请使其如此。

  - c. 引入一个存储迄今观察到的最长有效单词的全局状态。使用互斥锁以允许在并发上下文中安全地操作它。你能以无锁方式实现相同的效果吗？

## 参考文献

- [1] Damian Dechev, Peter Pirkelbauer, Bjarne Stroustrup. 无锁动态可调整大小的数组，载于：Marian Momenzadeh, Alexander A. Shvartsman (编)，分布式系统原理：第 10 届国际会议论文集，OPODIS 2006，法国波尔多，2006 年 12 月 12–15 日，Springer Berlin Heidelberg，柏林，海德堡，2006 年，第 142–156 页。
- [2] Yozo Hida, Xiaoye S. Li, David H Bailey. 四重双精度算术：算法、实现与应用，2000 年。
- [3] C++11 标准 (ISO/IEC 14882:2011)。C++ 原子数据类型参考。http://en.cppreference.com/w/cpp/atomic/atomic (访问日期：01/12/2017)。
- [4] Tobias Wrigstad, Peter Sander, Roman Dementiev. 并发哈希表：快速且通用(?)，载于：第 21 届并行编程原理与实践年会论文集，PPoPP '16，ACM，西班牙巴塞罗那，ISBN 978-1-4503-4092-2，2016 年，第 34:1–34:2 页。http://doi.acm.org/10.1145/2851141.2851188。
- [5] Jeff Preshing. C++11 中双重检查锁定已修复，http://preshing.com/20130930/double-checked-locking-is-fixed-in-cpp11 (访问日期：01/12/2016)。
- [6] Sebastian Sylvan. 罗宾汉哈希应作为你的默认哈希表实现，https://www.sebastiansylvan.com/post/robin-hood-hashing-should-be-your-default-hash-table-implementation/ (访问日期：01/12/2016)。

## 摘要

OpenMP 是一种用于 C、C++ 和 Fortran 中平台无关的共享内存并行编程的应用程序编程接口 (API)。它采用半自动并行化方法，允许使用简单的编译器指令来增强顺序代码，这与涉及手动生成、连接和同步线程的 C++11 多线程显式编程模型形成对比。例如，复杂的调度、任务并行性以及循环和归约的便捷并行化可以通过仅添加几行代码来实现。尽管简单，OpenMP 增强的 CPU 代码的并行化效率通常与使用 C++11 线程手工制作的解决方案一样好。因此，OpenMP 非常适合用于研究顺序代码的并行化潜力，或在短时间内加速平凡可并行的算法。尽管针对与显式多线程相同的硬件架构，但它通过提供现成的构建块来简化程序的结构。结果，程序员可以专注于代码的逻辑和抽象问题。

本章将教你如何并行化各种科学应用程序。我们将从使用循环并发处理天然可并行的任务开始。随后，我们将讨论并行归约，它是许多核心算法（如计数、值求和或序列中的极值流式计算）的基本构建块。此外，我们将演示如何使用静态和动态调度来处理由偏斜工作分布引起的负载不平衡。另一个重要方面是针对图和树等隐式可枚举集合的任务并行性。我们将以讨论半自动向量化技术来结束本章。

## 关键词

OpenMP, 编译器指令, Pragma, 竞态条件, 计算与通信比, 同步, 变量共享, 私有化, SPMD, 最近邻分类器, 互斥锁, 原子操作, 静态调度, 动态调度, 块分布, 循环分布, 自定义归约算子, 任务并行性, 树遍历, 向量化, SIMD, 数据依赖, 卸载

## 目录

- 6.1 OpenMP 简介 (Hello World) ........................ 166
- OpenMP 简史 ........................................ 167
- 基础 ............................................................ 167
- 6.2 parallel for 指令 (基本线性代数) ............ 169
- 向量加法 .................................................... 170
- 隐式同步 ........................................... 172
- 变量共享和私有化 ............................... 173




- 声明私有变量 .................................... 173
- 私有化变量的初始化 ....................... 174
- 捕获私有变量 .................................. 175
- 关于变量私有化/共享的最后说明 .............. 175
- 矩阵向量乘法 ................................. 176
- **6.3 基础并归约（最近邻分类器） .................... 179**
- 1-最近邻分类 .......................... 179
- 手写数字 MNIST 数据集 ...................... 180
- 所有对距离计算的理论方面 ........ 180
- 所有对计算的实现 ..................... 182
- 细粒并行化期间出现的问题 ....... 184
- 并行块归约 ............................... 185
- 并行标签预测 ........................... 185
- 性能评估 ...................................... 187
- **6.4 不平衡循环的调度（内积） ........................... 189**
- 由对称性引起的负载不平衡 ........................... 189
- 内积计算的实现 ................. 190
- 性能评估 ...................................... 192
- **6.5 高级归约（Softmax 回归/AXV 归约） ................... 192**
- MNIST 上的 Softmax 回归分类器 .................... 193
- 预测步骤的实现 ....................... 194
- 基于梯度下降的参数优化 ............... 197
- 训练步骤的实现 ......................... 199
- 性能评估 ...................................... 201
- 自定义归约算子 ................................... 202
- 并行归约的理论背景 ................ 202
- 声明自定义并行归约 ........................ 204
- OpenMP 归约的内部机制 ............................ 207
- **6.6 任务并行（树遍历） ........................................ 209**
- 树遍历 .............................................. 209
- 在循环中生成任务 .................................. 212
- **6.7 SIMD 向量化（向量加法） ..................................... 213**
- 数据依赖 ........................................... 215
- 向量化感知函数 ............................... 215
- **6.8 展望 ............................................................ 216**
- **6.9 附加练习 ............................................... 216**
- **参考文献 ........................................................... 223**

### 6.1 OpenMP 简介（Hello World）

OpenMP 是一个用于 C、C++ 和 Fortran 中跨平台共享内存并行编程的应用程序编程接口（API）。作为一种 API，它在底层多线程原语（如第 4 章所述）之上提供了一个高级抽象层。其编程模型和接口可移植到不同的编译器和硬件架构，可扩展到任意数量的 CPU 核心，并在编写紧凑且富有表现力的源代码方面具有灵活性。因此，它适用于各种并行应用程序，执行场景从拥有少数 CPU 核心的桌面 PC 到利用数百个核心的超级计算机计算节点。

## OpenMP 简史

OpenMP API 规范由 OpenMP 架构评审委员会（ARB）制作和发布，该委员会由一组主要的计算机硬件和软件供应商以及主要的并行计算用户设施组成。从历史上看，首先发布的规范是 1997 年 10 月的 OpenMP for Fortran 1.0，随后是 1998 年 10 月的 OpenMP for C and C++ 1.0。C 和 C++ 版本的重要里程碑包括：2002 年 3 月的版本 2.0、2005 年 5 月的版本 2.5、2008 年 5 月的版本 3.0、2011 年 7 月的版本 3.1、2013 年 7 月的版本 4.0，以及 2015 年 11 月的版本 4.5 [2,3]。相应版本的规范可在 OpenMP ARB 的各自网站上公开获取：http://www.openmp.org/specifications。在本章余下部分，我们将 OpenMP 版本 2.0 作为基准，因为它得到大多数编译器的支持：每当引入较新版本的功能时，我们会在文中明确说明。

## 基础

OpenMP 的基本理念是通过使用特殊的类注释编译器指令（即所谓的 pragma）来扩展顺序代码，以向编译器提示如何并行化代码。pragma 可用于利用编译器特定的功能。如果编译器不支持相应的功能，它将简单地忽略该 pragma。请注意，GCC 支持编译器标志 -unknown-pragmas，用于报告代码中未知的 pragma。

只需添加适当的 pragma，即可轻松使用 OpenMP 并行化现有的顺序代码。编写的软件可以使用单线程或多线程进行编译和执行。编译器是否应包含对 OpenMP API 的支持由编译器标志 -fopenmp 指定。如果不带此标志编译代码，我们将得到指定的代码。这种行为允许方便地部署顺序代码，并可选择性地添加对并行执行的支持。

使用的默认线程数通常在运行时确定，等于操作系统看到的逻辑 CPU 核心数。也可以通过设置环境变量 OMP_NUM_THREADS 进行修改。此外，还可以在源代码中使用命令 set_num_threads() 或专用子句进一步指定使用的显式线程数。当前正在执行程序的线程组称为一个线程团。

在本章中，我们将探讨使用 C++11 线程 API 在前一章中已讨论过的多线程程序的并行化潜力。工作流程如下：我们从顺序程序开始，分析数据依赖和竞态条件，最后使用 OpenMP pragma 增强代码。

现在让我们直接开始编码。让我们从一个基本的 hello world 示例开始（参见清单 6.1）。它现在几乎与用 C++ 编写的顺序 hello world 程序相同；唯一的区别是第 5 行中额外的 #pragma omp parallel，它告诉编译器，以下作用域（仅涵盖第 6 行中的打印语句）是并行执行的。

```
#include <iostream>
int main() {
// run the statement after the pragma in all threads
#pragma omp parallel
std::cout << "Hello world!" << std::endl;
}
```

## 清单 6.1：OpenMP hello world。

此代码示例可以使用支持 OpenMP 最高至 4.0 版本的 GCC 5.2 版本进行编译：

```
g++ -O2 -std=c++14 -fopenmp hello_world.cpp -o hello_world
```

运行时，我们会观察到与执行机器上的 CPU 核心数量一样多的 "Hello World" 行。您可以在运行程序之前设置环境变量 OMP_NUM_THREADS 以控制使用的线程数：

```
OMP_NUM_THREADS=2 ./hello_world
Hello world!
Hello world!
Hello world!
```

请注意，输出可能不像本示例那样完全由换行符分隔，因为所有线程都在同时写入标准输出文件描述符，这可能导致输出混乱。

编译器将 #pragma omp parallel 语句转换为新线程团的生成和合并，以及以下作用域中语句的执行。pragma 后面的语句不需要像示例中那样只是一行代码。它也可以是花括号内的结构化代码块。有关线程生成和合并行为的更多详细信息，请参阅第 4 章中的图 4.1。

线程团的大小可以在运行时控制，如我们已经看到，也可以由程序员在编写时控制：将上述示例中的第 5 行更改为 #pragma omp parallel num_threads(2) 将始终创建仅包含两个线程的团，而不考虑其他因素。

如果程序需要知道其 OpenMP 参数（例如默认线程数或线程的固有标识符），可以使用运行时库来收集这些信息。下面列出了一个显示此功能的其他代码示例：

```
#include <iostream>
#include <omp.h>

int main() {
// run the block after the pragma in four threads
#pragma omp parallel num_threads(4)
{
int i = omp_get_thread_num();
int n = omp_get_num_threads();
std::cout << "Hello world from thread " << i << " of " << n << std::endl;
}
}
```

## 清单 6.2：强化版的 OpenMP hello world。

再次，我们使用以下命令编译前述代码片段：

```
g++ -O2 -std=c++14 -fopenmp hello_world.cpp -o hello_world
```




在命令行上执行它

```
./hello_world
Hello world from thread 1 of 4
Hello world from thread 0 of 4
Hello world from thread 2 of 4
Hello world from thread 3 of 4
```

如预期，线程以任意顺序执行。因此，你很可能会观察到乱序或杂乱的输出。请注意，由于本示例中的代码明确需要omp.h头文件中定义的OpenMP库函数，因此在没有OpenMP支持的情况下无法轻松编译。但是，你可以始终使用预处理器宏来掩盖代码中明确依赖OpenMP的部分

```
#if defined(_OPENMP)
#include <omp.h>
#endif

#if defined(_OPENMP)
// code explicitly depending on omp.h
//else
// refactored code not depending on omp.h
#endif
```

因为在激活-fopenmp编译器标志时，宏_OPENMP会自动定义。

### 6.2 parallel for指令（基本线性代数）

工作共享最常见的并发方法之一是循环并行化。使用OpenMP，可以轻松地并行执行没有数据依赖的for循环。在大多数情况下，会使用parallel for指令的复合语句：

```
#pragma omp parallel for
for (...) {
    ...
}
```

但请记住，这只是更显式形式的简写表示法：

```
#pragma omp parallel
{
    #pragma omp for
    for (...) {
        ...
    }
}
```

让我们更详细地讨论上述代码片段。for循环前面的编译器指令#pragma omp for至关重要：如果省略它，每个执行的线程都会独立处理整个for循环。因此，计算将变得冗余，导致没有运行时间改善，甚至性能下降。指令#pragma omp for充当拆分运行时，将n个索引的集合划分为大小约为n/p的块，其中p是使用的线程数。

因此，你在脑海中应该将#pragma omp for视为#pragma omp split_for。这对for循环的语法有重要影响：编译器必须在编译时将总迭代次数确定为封闭数学表达式。因此，我们不允许在for循环体中操作迭代器索引或其边界。由此直接产生进一步限制：

- 1. 循环迭代变量在OpenMP 2.0版本之前必须是整数。从3.0版本开始支持无符号整数。
- 2. 所有线程的循环控制参数必须相同。
- 3. 不允许从循环中分支（goto）退出。这包括使用break的提前退出。

好消息是，如果你的for循环违反上述约束之一，编译器会告诉你。但是，严重依赖for循环内提前退出的算法必须完全重写，以符合并发计算要求。第6.6节介绍了另一种不受这些限制约束的工作共享结构。

最后，我们想要做一个重要说明：OpenMP不会神奇地将你的顺序for循环转换为正确的并行代码。你必须通过理论考虑来确保计算结果不依赖于循环迭代的执行顺序。如果线程之间没有数据依赖，这显然是成立的。总而言之，#pragma omp parallel for执行两个步骤：(i)将for循环索引均匀地拆分为块，以及(ii)随后独立处理每个块，无论结果从顺序角度来看是否正确。请注意，由于OpenMP是一个在共享内存架构上运行的框架，每个线程都可以访问并行作用域之外声明的任何变量或数组。因此，你必须保证你的代码没有竞态条件。

### 向量加法

让我们用向量加法的示例来说明上一小节中的理论考虑。我们计算两个整数值向量z = x + y的和，其中x, y, z ∈ N₀ⁿ，采用坐标表示：

z[i] = x[i] + y[i] for all i ∈ {0, ..., n - 1} . (6.1)

向量x和y用任意值初始化。这里我们选择x[i] = i和y[i] = n - i，使得对于所有i ∈ {0, ..., n - 1}，z[i] = n。此外，我们将三个向量中的每一个都存储在std::vector<uint64_t>容器中。对应的源代码如清单6.3所示。

```
#include <iostream>
#include <cstdint>
#include <vector>
//
// hpc_helpers contains the TIMERSTART and TIMERSTOP macros
// and the no_init template that disables implicit type
// initialization
//
#include "../include/hpc_helpers.hpp"

int main() {
// memory allocation for the three vectors x, y, and z using
// the no_init template as a wrapper for the actual type
TIMERSTART(alloc)
const uint64_t num_entries = 1UL << 30;
std::vector<no_init<uint64_t>> x(num_entries);
std::vector<no_init<uint64_t>> y(num_entries);
std::vector<no_init<uint64_t>> z(num_entries);
TIMERSTOP(alloc)

// manually initialize the input vectors x and y
TIMERSTART(init)
#pragma omp parallel for
for (uint64_t i = 0; i < num_entries; i++) {
x[i] = i;
y[i] = num_entries - i;
}
TIMERSTOP(init)

// compute x + y = z sequentially
TIMERSTART(add_seq)
for (uint64_t i = 0; i < num_entries; i++)
z[i] = x[i] + y[i];
TIMERSTOP(add_seq)

// compute x + y = z in parallel
TIMERSTART(add)
#pragma omp parallel for
for (uint64_t i = 0; i < num_entries; i++)
z[i] = x[i] + y[i];
TIMERSTOP(add)

// check if summation is correct
TIMERSTART(check)
#pragma omp parallel for
for (uint64_t i = 0; i < num_entries; i++)
if (z[i] != i)
std::cout << "error at position "
<< i << " error " << std::endl;
TIMERSTOP(check)
}
```

清单6.3：OpenMP向量加法。

在第8行，我们包含随本书发布的hpc_helpers.hpp头文件。它包含no_init包装器类型，用于禁用std::vector对老式数据类型的隐式变量初始化，如前一章清单4.9所示。这避免了在声明期间对向量进行冗余初始化，以及在我们手工制作的初始化步骤（第23–26行，现在并行执行）期间第二次初始化。宏TIMERSTART和TIMERSTOP也在头文件中定义，方便进行时间测量。

所有三个阶段（初始化（第23–26行）、实际加法计算（第38–39行）和最终检查（第45–48行））都是尴尬地并行的，因为向量的槽之间没有数据依赖。我们在第31–32行中包含了向量和的额外顺序计算。当我们在双路32核心Intel Xeon CPU E5-2683 v4 @ 2.10GHz机器上使用八个线程执行程序时，我们获得以下运行时间：

```
OMP_NUM_THREADS=8 /vector_add
# elapsed time (alloc): 2.4933e-05s
# elapsed time (init): 0.882366s
# elapsed time (add): 0.417046s
# elapsed time (add): 0.681605s
# elapsed time (check): 0.256372s
```

使用八个线程，我们观察到大约5倍的加速比。不幸的是，该程序受内存限制，因为除了单次加法外几乎不执行任何计算。因此，使用更多核心时，我们不能期望显著更高的加速比。64个线程的并行运行时间约为0.45秒，对应大约15%的灾难性并行化效率。一般来说，不建议在大量核心上并行化具有轻量级计算的线性时间算法。但是，我们在本章中也讨论了具有更好计算与内存访问比率的示例。

### 隐式同步

上述代码有一个小缺点：我们在每个#pragma omp parallel for指令开始时生成线程，并在之后将其连接。只需生成一次线程，并在各个阶段之间同步线程即可。许多OpenMP指令（如#pragma omp for）支持隐式同步，即空闲线程在循环体结束时阻塞执行直到完成。

```
#pragma omp parallel
{ /* <-- spawning of threads
#pragma omp for
for (uint64_t i = 0; i < num_entries; i++) {
x[i] = i;
y[i] = num_entries - i;
}
} /* <-- implicit barrier
#pragma omp for
for (uint64_t i = 0; i < num_entries; i++)
z[i] = x[i] + y[i];
} /* <-- another implicit barrier
#pragma omp for
for (uint64_t i = 0; i < num_entries; i++)
if (z[i] != num_entries)
std::cout << "error at position "
<< i << std::endl;
```


} // <- 线程连接

// <- 并行作用域的最终屏障

这种行为可能不利，如果我们想要处理两个或多个不需要相互等待的独立循环。nowait 子句可用于显式移除屏障，通常会带来运行时间的轻微改善：

```
#pragma omp parallel
{
    #pragma omp for nowait
    for (...) { ... }

    // <- here is no barrier

    #pragma omp for
    for (...) { ... }
}
```

## 变量共享与私有化

到目前为止，我们在 #pragma omp parallel 作用域内独占地访问变量和数组元素，且没有出现竞态条件。让我们来看看下面这个程序，它既是有效的 C++ 代码，也是有效的 C99 代码。它将向命令行打印所有 i, j ∈ {0, 1, 2, 3} 的索引组合 (i, j)。

```
#include <stdio.h>

int main () {
    #pragma omp parallel for
    for (int i = 0; i < 4; i++)
        for (int j = 0; j < 4; j++)
            printf("%d %d\n", i, j);
}
```

## 声明私有变量

然而，在 C 语言的 C99 方言中，形式为 int i = 0 的 for 循环迭代器变量的初始声明是被禁止的。相应的程序必须重写为

```
#include <stdio.h>

int main () {
    int i, j; // Must be declared before the loops

    // #pragma omp parallel for produces incorrect
    // results due to race condition on variable j
    for (i = 0; i < 4; i++)
        for (j = 0; j < 4; j++)
            printf("%d %d\n", i, j);
}
```

不幸的是，我们不能简单地在第一个循环前添加 #pragma omp parallel for，因为每个线程现在会并发地操作全局声明的变量 j，而该变量不再是线程局部的。因此，我们必须向编译器提示，每个线程都应该有自己的 j 副本。这可以通过 private 子句实现。相应的指令现在读作

```
#pragma omp parallel for private(j)
```

请注意，你永远不需要关心紧随 #pragma omp for 指令之后的循环的迭代器变量（这里是 i）。全局声明的变量 j 在并行作用域内不会被修改，因为线程操作的是线程局部版本，也就是说，无论其私有化的线程局部变体是否被修改，其值都保持不变。

## 私有化变量的初始化

私有化变量在并行作用域内不会被初始化，因此必须手动赋值，如示例中内层循环的语句 j = 0 所示。否则，你将得到未定义的行为，如下面的示例所示：

```
#include <stdio.h>

int main () {
    int i = 1;

    // each thread declares its own i
    // but leaves it uninitialized
    #pragma omp parallel private(i)
    {
        // WARNING: i is not initialized here!
        printf("%d\n", i); // could be anything
    }
}
```

然而，你可以使用 firstprivate 子句将全局声明变量的值复制到线程局部版本：

```
#include <stdio.h>

int main () {
    int i = 1;

    // each thread declares its own i
    // and sets it to i = 1
    #pragma omp parallel firstprivate(i)
    {
        printf("%d\n", i); // i == 1
    }
}
```

尽管如此，在并行作用域内对私有化线程局部变量的修改仍然会保持全局声明变量不变。

## 捕获私有变量

如果你想要从并行作用域外部访问私有化变量的线程局部值，可以将它们写回到全局声明的辅助数组中。此外，这个示例演示了如何以单程序多数据（SPMD）方式使用 OpenMP，其中每个线程在不同的输入上执行相同的程序（在我们的例子中是线程标识符 j）：

```
#include <omp.h>

int main () {
    // maximum number of threads and auxiliary memory
    const int num = omp_get_max_threads();
    int * aux = new int[num];

    int i = 1; // we pass this via copy by value

    #pragma omp parallel firstprivate(i) num_threads(num)
    {
        // get the thread identifier j
        const int j = omp_get_thread_num();
        i += j; // any arbitrary function f(i, j)
        aux[j] = i; // write i back to global scope
    }

    delete [] aux; // aux stores the values [1, 2, 3, ...]
}
```

我们无法返回私有化变量的唯一值，因为每个线程可能会为其分配不同的值。因此，需要为所选值定义一个标准。请注意，下一节将讨论更复杂的方法，即所谓的归约（reductions），它们会合并所有值。在循环的特殊情况下，我们可以使用 lastprivate 子句返回私有化变量的值。它将最后一次迭代中处理的线程局部变量的当前值复制回全局变量。如果线程局部变量的值不依赖于迭代的执行顺序，则该值是唯一的，例如，当其值仅依赖于迭代索引时。让我们通过一个基本示例来演示这一点：

```
int main () {
    int i;

    #pragma omp parallel for lastprivate(i) num_threads(16)
    for (int j = 0; j < 16; j++)
        i = j;

    // now, i has the value 15 since j == 15 in the last
    // iteration; execution order of threads is irrelevant
}
```

## 关于变量私有化/共享的最后说明

firstprivate 和 lastprivate 子句可以组合使用，以实现将值复制到并行作用域，以及随后将来自最后一次迭代的线程局部值赋给全局变量。尽管所述的值传递机制很方便，但你很可能永远不需要它，因为 C++ 允许在 for 循环头中初始化迭代器变量，这会自动确保线程局部内存分配。此外，从线程局部内存向全局内存传递值应始终以显式方式实现，使用专用内存，例如辅助数组 aux。最后，让我们对变量共享做一些说明：

- 未私有化的变量默认是共享的。然而，冗余的 shared 子句可用于在代码中显式强调这一点。
- 通过提供逗号分隔的列表，可以私有化/共享多个变量，例如 private(i, j)。
- 不建议私有化指向数组的原始指针，因为仅私有化地址本身。此外，private(data.ptr) 会因缺少初始化而导致段错误：请改用 firstprivate。
- 如果你明确需要专用的线程局部数组，只需在并行作用域内分配和释放它们即可。

OpenMP 还可以与其他库的值传递机制结合使用。请随意将 pragma 与 C++11 的 promise 和 future 混合使用，或与 Boost 库提供的无锁数据结构混合使用 [1]。

## 矩阵向量乘法

让我们来看一个稍微高级一些的实际应用，我们在之前关于 C++11 多线程的章节中已经讨论过：稠密矩阵向量乘法（DVM）。设 \( A \in \mathbb{R}^{m \times n} \) 是一个形状为 \( m \times n \) 的实值矩阵，\( x \in \mathbb{R}^n \) 是一个 n 维向量，那么 \( A \) 将 \( x \) 从 n 维向量空间线性映射到 m 维向量空间（即平行线被映射到平行线）。\( A \) 的元素将表示为 \( A_{ij} \)，其中索引 \( i \) 枚举行，\( j \) 引用其列。乘积 \( b := A \cdot x \) 可以按坐标形式写成如下：

\( b_i = \sum_{j=0}^{n-1} A_{ij} \cdot x_j \quad \text{for all } i \in \{0, \dots, m-1\} \quad . \quad (6.2) \)

对 \( j \) 的求和可以针对每个固定索引 \( i \) 独立计算，总共产生 \( m \cdot n \) 次加法。因此，建议按由 \( i \) 枚举的 \( O(m) \) 外层索引并行化矩阵向量积。另一种方法是使用经过 \( O(\log n) \) 步的并行归约来并行化对 \( j \) 的内层求和。然而，后者在每次归约步骤后都涉及非平凡的同步，这会不必要地使本示例复杂化。相应的串行和并行实现如清单 6.4 所示。

```
#include <iostream>
#include <cstdint>
#include <vector>

// hpc_helpers contains the TIMERSTART and TIMERSTOP macros
```



// and the no_init_t template that disables implicit type
// initialization
#include "./Include/hpc.helpers.hpp"

template <typename value_t,
typename Index_t>
void init(std::vector<value_t>& A,
std::vector<value_t>& x,
index_t m,
index_t n) {
for (index_t row = 0; row < m; row++)
for (index_t col = 0; col < n; col++)
A[row * n + col] = row == col ? 1 : 0;

A[row * n + col] += row ? 1 : 0;
for (index_t col = 0; col < n; col++)
x[col] = col;
}

template <typename value_t,
typename Index_t>
void mult(std::vector<value_t>& A,
std::vector<value_t>& x,
std::vector<value_t>& b,
index_t m,
index_t n,
bool parallel) {

#pragma omp parallel for if(parallel)
for (index_t row = 0; row < m; row++) {
value_t accum = value_t(0);
for (index_t col = 0; col < n; col++)
accum += A[row * n + col] * x[col];
}
b[row] = accum;
}
}

int main() {
const uint64_t n = 10UL << 15;
const uint64_t m = 10UL << 15;

TIMERSTART(overall)
// memory allocation for the three vectors x, y, and z
// with the no_init_t template as a wrapper for the actual type
TIMERSTART(alloc)
std::vector<no_init_t<uint64_t>> A(m*n);
std::vector<no_init_t<uint64_t>> x(n);
std::vector<no_init_t<uint64_t>> b(m);
TIMERSTOP(alloc)

// manually initialize the input matrix A and vector x
TIMERSTART(init)
init(A, x, m, n);
TIMERSTART(init)

/* compute A = x + b sequentially three times */
for (uint64_t k = 0; k < 3; k++) {
    TIMERSTART(mult_seq)
    mult(A, x, b, m, n, false);
    TIMERSTOP(mult_seq)
}

/* compute A = x + b in parallel three times */
for (uint64_t k = 0; k < 3; k++) {
    TIMERSTART(mult_par)
    mult(A, x, b, m, n, true);
    TIMERSTOP(mult_par)
}

TIMERSTOP(overall)

// check if last result is correct
for (uint64_t index = 0; index < m; index++)
    if (b[index] != index * (index + 1) / 2)
        std::cout << ">> error at position " << index
                  << ": " << b[index] << " != " << index * (index + 1) / 2 << std::endl;
}
```

### 清单 6.4：OpenMP 矩阵乘法。

让我们讨论一下源代码。首先，我们包含标准库中必要的头文件以及随本书发布的自定义 hpc_helpers.hpp 头文件，用于方便的时间测量。第 12 行的函数模板 init 在对角线以下用 1 填充矩阵 A，其余位置用 0 填充，模拟前缀求和。向量 x = (0, 1, 2, ...) 用递增整数初始化。因此，我们期望 b = A · x 中的条目 b_i 为从零到 i 的部分和。其次，第 27 行的函数模板 sequential_mult 通过连续计算 A 的第 i 行与向量 x 的标量积来处理实际的矩阵向量乘法。第三，我们在 main 函数中为矩阵 A 和向量 x、b 分配存储空间（参见第 51–53 行）。随后，我们使用 init 在第 58 行对它们进行初始化，最后按顺序（第 64 行）和并行（第 70 行）执行矩阵向量乘法。我们运行所有计算变体（顺序和并行）三次，以获得可靠的运行时间。

你可能已经注意到，上述清单中唯一的“并行”代码是第 32 行的编译器指令 #pragma omp parallel for if(parallel)。此外，可以使用接受布尔参数的 if 子句来屏蔽该 pragma。因此，我们可以通过更改第 32 行函数 mult 的最后一个参数 parallel，方便地在顺序执行模式和并行执行模式之间切换。该代码可以由符合 C++14 标准的编译器编译（此处为 GCC 5.2）：

```
g++ -O2 -std=c++14 -fopenmp \
matrix_vector.cpp -o matrix_vector
```

当我们在使用八个线程的双插槽 32 核 Intel Xeon CPU E5-2683 v4 @ 2.10GHz 机器上执行该程序时，获得以下运行时间：

```
OMP_NUM_THREADS=8 ./matrix_vector
```

```
# elapsed time (alloc): 2.3118e-05s
# elapsed time (init): 2.89897s
# elapsed time (mult_seq): 1.2596s
# elapsed time (mult_par): 1.25956s
# elapsed time (mult_seq): 1.24758s
# elapsed time (mult_par): 1.273558s
# elapsed time (mult_par): 0.250817s
# elapsed time (mult_par): 0.249425s
# elapsed time (overall): 7.43739s
```

所得的加速比约为 5，相应的并行化效率为 63%，与第 4.3 节中使用 C++11 线程为 DMV 编写的手工并行代码相当。考虑到我们仅添加了一行代码来实现并行化，这非常值得注意。请注意，类似于向量加法，该算法也是受内存限制的，因此我们不能期望在大量 CPU 核心上获得良好的可扩展性：这是我们将在下一节中解决的问题。

### 6.3 基础并归约（最近邻分类器）

本节展示了如何处理在并行上下文中正确更新共享累加器变量的情况，例如对数组中所有条目进行并发求和。本章后面，我们将概括这种技术，使其适用于任何结合二元归约映射。此外，我们研究了并行化粒度对程序总运行时间的影响。这是通过研究在流行的 MNIST 数据集（由数以万计的手写数字组成）上训练的一最近邻（1NN）分类器的并行性能来实现的。

### 一最近邻分类

一最近邻分类器 [4] 是机器学习领域中最通用的分类器之一。其唯一前提是一个成对距离度量 \(dist(X_{test}^{(i)}, X_{train}^{(j)})\)，用于在两个对象 \(X_{test}^{(i)}\) 和 \(X_{train}^{(j)}\) 之间分配相似性概念。1NN 分类器通常能提供合理的分类准确性且易于实现。分类的目标是通过分配来自标记训练集的最近实例 \(X_{train}^{(j*)}\) 的相应标签 \(Y_{train}^{(j*)}\)，正确预测来自未标记对象测试集的所有对象 \(X_{test}^{(i)}\) 的类标签 \(Y_{train}^{(j)}\)。测试集中固定索引 \(i\) 的标签分配步骤如下：

\(Y_{test}^{(i)} \leftarrow Y_{train}^{(j*)} \text{ where } j^* = \underset{j}{\text{argmin}} dist(X_{test}^{(i)}, X_{train}^{(j)}) \quad . \quad (6.3)\)

通俗地说，你维护一个标记对象的集合，比如说狗和猫，以及一个适当的度量来将它们与其他未标记对象进行比较。如果有人把一只新动物交给你，并问你它是狗还是猫，你只需将其与集合中的每只动物进行比较，并确定最相似的一只：假设它是一只猫。最后，将最近实例的标签分配给未见对象——在我们的例子中，它将被分类为猫。值得注意的是，这种方法允许对猫进行隐式定义，而无需明确说明什么才是猫。相反，我们通过向分类器展示两个类别的代表来学习区分狗和猫的概念。

所述程序具有多项优势。1NN 分类器不需要耗时的训练阶段或对预测步骤进行复杂的数学建模。训练等同于维护一个标记对象的集合并确定一个适当的相似性概念（基本上是免费的）。此外，如果相似性度量没有外部依赖（这是欧氏距离、互相关、互信息等基本度量的情况），我们就不必对参数进行昂贵的网格搜索。

不幸的是，该程序也存在缺点。确定捕捉适当相似性概念的度量并不总是简单直接。然而，我们将看到欧氏距离是近似对齐手写数字的良好选择。另一个缺点是预测/推断步骤的高计算成本。它涉及将待分类对象与训练集中的所有实例进行暴力比较。尽管存在允许加速线性搜索步骤的空间数据结构（例如 Kd-树或过度使用下界），但由于维度灾难 [7]，我们通常无法在运行时间上获得显著改进。请注意，图像的维度相当于像素数量：对于 \(d \gg 10\)，查询空间数据结构通常会退化为线性搜索。因此，在我们的示例中，我们将自己限制为基本线性搜索来评估 Eq. (6.3)。

### 手写数字 MNIST 数据集

接下来，我们在 MNIST 数据集 [6] 的 \(n = 55,000\) 个手写数字训练集上构建一个 1NN 分类器。MNIST 总共包含 65,000 个图像，存储为形状为 \(28 \times 28\) 的灰度数组，标签范围从零到九。其余的 \(m = 10,000\) 个图像用作测试集，用于后续预测和分类性能评估。图 6.1 描绘了二十个典型样本。出于我们的目的，我们将每个图像解释为由 \(d = 784\) 个强度值组成的展平向量。假设我们将训练集中的 \(n\) 个图像存储为形状为 \(n \times d\) 的数据矩阵 \(D_{jk}^{train} = X_{train}^{(j)}[k]\)，其中 \(j\) 表示 \(n\) 个图像索引，索引 \(k\) 枚举每个图像的 \(d\) 个像素。测试集的数据矩阵 \(D_{jk}^{test} = X_{test}^{(i)}[k]\) 形状为 \(m \times d\)，存储 \(m\) 个相同维度的图像。

### 所有对距离计算的理论方面

接下来，我们感兴趣的是使用平方欧氏距离作为相似性度量的形状为 \(m \times n\) 的所有对距离矩阵 \(\Delta\)：

\(\Delta_{ij} = dist(X_{test}^{(i)}, X_{train}^{(j)}) = \sum_{k=0}^{d-1} (X_{test}^{(i)}[k] - X_{train}^{(j)}[k])^2 , \quad (6.4)\)

其中 \(i \in \{0, \dots, m-1\}\) 且 \(j \in \{0, \dots, n-1\}\)。我们观察到，该算法的时间复杂度 \(\mathcal{O}(m \cdot d \cdot n)\) 几乎比其内存复杂度 \(\mathcal{O}(m \cdot n)\) 高出近三个数量级，因为每个图像的像素数 \(d = 784\) 相当高。因此，我们预计该程序的可扩展性将显著优于先前讨论的向量加法和矩阵向量乘法。




![](img/060e94bd0995d0022741c9074160fafb_184_0.png)

**图 6.1** MNIST数据集中的20个示例样本，该数据集包含65,000个手写数字。形状为28 x 28的图像被嵌入为R^784中的普通向量。

示例。此外，如果我们通过按二项式定理展开来重写Eq. (6.4)

```
\(\Delta_{ij} = \sum_{k=0}^{d-1} (X_{\text{test}}^{(i)}[k])^2 - 2 \sum_{k=0}^{d-1} (X_{\text{test}}^{(i)}[k] \cdot X_{\text{main}}^{(j)}[k]) + \sum_{k=0}^{d-1} (X_{\text{main}}^{(j)}[k])^2 . \quad (6.5)\)
```

我们观察到分解为两个自交互项（第一项和最后一项），它们仅依赖于索引 i 或 j，以及第三个混合项（中间项），它同时依赖于 i 和 j，实际上是稠密矩阵-矩阵乘法。因此，将要讨论的并行化技术也可以应用于其他逐步累积的相似度量，例如两个 z-归一化（零均值和单位方差）随机变量 \(x^{(i)}\) 和 \(y^{(j)}\) 的皮尔逊相关系数

```
\(\rho(x^{(i)}, y^{(j)}) = \sum_{k=0}^{d-1} x^{(i)}[k] \cdot y^{(j)}[k] \quad \text{(middle term)} \ ,\)
```

概率向量 \(p^{(i)}\) 和 \(q^{(j)}\) 的交叉熵和Kullback-Leibler散度

```
\(H(p^{(i)}, q^{(j)}) = -\sum_{k=0}^{d-1} p^{(i)}[k] \cdot \log(q^{(j)}[k]) \ ,\)

\(KLD(p^{(i)}||q^{(j)}) = \sum_{k=0}^{d-1} p^{(i)}[k] \cdot \log(p^{(i)}[k]/q^{(j)}[k]) \ ,\)
```

以及固定长度 \(d\) 的字符串对 \(s^{(i)}\) 和 \(t^{(j)}\) 之间的汉明距离

```
\(Ham(s^{(i)}, t^{(j)}) = \sum_{k=0}^{d-1} \left\{ \begin{array}{ll} 0 & \text{if } s^{(i)}[k] == t^{(j)}[k] \\ 1 & \text{else} \end{array} \right. \ .\)
```

上述所有成对度量的共同点在于，它们可以针对固定的索引组合 \((i, j)\) 独立计算。此外，它们的最终值是作为每个 \(k\) 值的各个贡献之和计算的。因此，我们基本上有两种并行化选择：要么对独立索引集合 \((i, j)\) 进行并行化，要么对内部索引 \(k\) 执行并行归约求和。并行化效率取决于数据矩阵 \(m, n, d\) 的维度。在以下内容中，我们将把外层循环的并行化称为“粗粒度”并行化，把内层循环的并行化称为“细粒度”并行化。

## 所有对计算的实现

让我们开始编码。清单 6.5 显示了我们程序的初始代码片段。在开头（第 1–3 行）我们包含提供打印语句、旧式数据类型数值限制以及用于数据存储的向量的标准头文件。我们还包含 hpc_helpers.hpp 头文件（第 8 行）以便进行方便的时间测量，以及 binary_io.hpp（第 11 行），它提供了便于从文件系统读取和写入二进制数据的方法。所有对计算的实现很简单：我们在第 24–25 行循环遍历所有索引组合 \((i, j)\)，最后在第 27 行累加每个维度 \(k\) 的测量贡献。请注意，我们以行主序存储两个数据矩阵 \(D_{ik}^{\text{test}} = X_{ik}^{\text{test}}[k]\) 和 \(D_{jk}^{\text{train}} = X_{jk}^{\text{train}}[k]\)，即枚举 \(d\) 维度的索引 \(k\) 改变线性内存中条目位置的最低有效位。这种访问模式比普通矩阵-矩阵乘法的天真索引顺序更缓存友好

```
\(C_{ij} = \sum_{k=0}^{d-1} A_{ik} \cdot B_{kj} \quad \text{for all } i, j \ ,\)
```

这会导致第二个因子 \(B_{kj}\) 的缓存行为不佳，如第 3.3 节所示。

```
#include <iostream> // std::cout
#include <limits> // std::numeric_limits
#include <vector> // std::vector

// hpc_helpers contains the TIMERSTART and TIMERSTOP macros
// and the no_init template that disables implicit type
// initialization.
#include "./../../include/hpc_helpers.hpp"
// binary_io contains the load_binary function to load
// and store binary data from and to a file
#include "./../../include/binary_io.hpp"

template <typename value_t,
          typename index_t>
void all_vs_all(value_t * test,
                value_t * train,
                value_t * delta,
                index_t * num_test,
                index_t * num_train,
                index_t * num_features,
                bool parallel) {
  #pragma omp parallel for collapse(2) if(parallel)
  for (index_t i = 0; i < num_test; i++) {
    for (index_t j = 0; j < num_train; j++) {
      value_t accum = value_t(0);
      for (index_t k = 0; k < num_features; k++) {
        const value_t residue = test[i * num_features + k]
                              - train[j * num_features + k];
        accum += residue * residue;
      }
      delta[i * num_train + j] = accum;
    }
  }
}
```

## 清单 6.5：OpenMP 最近邻分类：初始代码片段。

在这里，我们选择了一种粗粒度并行化策略，它并发地执行不同索引组合 (i, j) 的计算。相应的编译器指令可以在第 23 行找到。您可能已经注意到，我们引入了一个新的子句 collapse(2) 以进一步指定拆分原语。它将以下两个 for 循环折叠为好像使用超索引 h 写成一个实体：

```
#pragma omp parallel for
for (index_t h = 0; h < num_test*num_train; h++) {
  const index_t i = h / num_test;
  const index_t j = h % num_test;
}
```

如果测试集中的样本数少于 CPU 的现有物理核心数量，这可能会很有用。此时，将天真的指令 #pragma omp parallel for 应用于外层循环将导致由于线程订阅不足而产生的低效并行代码。

## 细粒度并行化过程中出现的问题

或者，我们可以选择一种细粒度并行化方案，它并发地累加残差图像的 d = 784 个像素。不幸的是，我们不能选择以下编译器指令组合，因为它在变量 accum 上引入了竞态条件

```
// CAUTION: this code is erroneous!
for (index_i = 0; index_i < num_test; index_i++)
    for (index_j = 0; j < num_train; j++) {
        value_t accum = some_initial_value;
        #pragma omp parallel for
        for (index_k = 0; k < num_features; k++)
            // introducing a race condition on accum
            accum += some_value;
    }
```

这段代码很可能计算出错误的结果，因为加载-修改-存储操作 accum+=some_value 不是原子的。一种快速且肮脏但低效的补救方法是对 accum 进行原子递增：

```
// CAUTION: this code is correct but inefficient
for (index_i = 0; index_i < num_test; index_i++)
    for (index_j = 0; j < num_train; j++) {
        value_t accum = some_initial_value;
        #pragma omp parallel for
        for (index_k = 0; k < num_features; k++)
            // sanitizing the race condition using atomics
            #pragma omp atomic
            accum += some_value;
    }
```

或者是更慢的基于互斥锁的变体，它实际上将我们的程序串行化

```
// CAUTION: this code is correct but dead-slow
for (index_i = 0; index_i < num_test; index_i++)
    for (index_j = 0; j < num_train; j++) {
        value_t accum = some_initial_value;
        #pragma omp parallel for
        for (index_k = 0; k < num_features; k++) {
            // sanitizing the race condition using locks
            #pragma omp critical
            accum += some_value;
        }
    }
```

从并行角度来看，上述三种解决方案都不令人满意，因为我们要么计算出错误的结果，要么通过增加对共享资源的竞争而显著降低性能：在第二个示例中是原子变量，在第三个示例中是互斥锁。请注意，使用 #pragma omp critical 的基于锁的方法始终适用，而 #pragma omp atomic 只能用于具有专用硬件支持的操作，例如 +=, -=, /=, &=, ^=, |=, <<=, >>=，以及作用于单个标量变量的所有前置/后置递增/递减运算符 ++, -- 的组合。





## 并行块归约

概念上，我们已经知道如何以高效的方式解决竞态条件；即私有化变量。一种可行的计算模式如下：每个线程声明一个线程局部的 accum 变体，并用默认值（加法为零）初始化，随后按顺序独立地对其对应的循环迭代进行求和。因此，每个线程大约添加 n/p 个数，其中 n 是迭代次数，p 表示线程数。最后，我们必须将每个线程计算的部分结果相加，并将总体结果加到全局变量 accum 的当前值之上。OpenMP 提供了一个专门的 reduction 子句来执行所述过程。换句话说，reduction 是 private 子句与默认初始化以及随后的部分结果合并的组合。现在，代码如下所示：

```
for (index_t i = 0; i < num_test; ++i) {
    for (index_t j = 0; j < num_train; ++j) {
        value_t accum = some_initial_value;
        #pragma omp parallel for reduction(+:accum)
        for (index_t k = 0; k < num_features; ++k)
            accum += some_value;
    }
}
```

一般而言，子句 reduction(operator:variable, ...) 接受一个或多个对的列表，每对由归约运算符和相应的变量组成：operator:variable。OpenMP 对常见运算符（如加法（+ 和冗余的 -）、乘法（*）、极值（min 和 max）以及结合位运算和逻辑运算符（&、|、^、&& 和 ||））提供开箱即用的支持。请注意，您甚至可以定义带有单独初始化和复杂成对组合规则的自定义结合运算符。该主题在 OpenMP 高级归约的第 6.5 节中讨论。

## 并行标签预测

既然我们已将所有成对距离信息缓存在矩阵 A 中，就可以继续进行标签分配步骤，该步骤对测试集中每个图像 \(X_{test}^{(j)}\) 计算公式 (6.3)。对于固定索引 i，我们扫描所有 n 个距离分数 \(\Delta_{ij}\)，并确定训练集中最近图像 \(X_{train}^{(j^*)}\) 的索引 \(j^*\)。随后，我们将预测类标签设置为 \(y_{train}^{(j^*)}\)。在我们的情况中，我们将（实际上未知的）真实标签 \(Y_{test}^{(i)}\) 与预测标签进行比较，以估计分类器的质量。分类准确率是一种常用的度量，定义为正确分类对象数量与分类对象总数的商。因此，我们只需并行统计有多少个标签被正确分类，然后除以测试集中的图像数量 m。请注意，MNIST 数据集中 10 个数字类的标签采用 one-hot 编码存储，即每个标签由长度为 10 的二进制向量表示，除一个位置外其他位置均为零。例如，数字 3 编码为 (0, 0, 0, 1, 0, 0, 0, 0, 0, 0)。诚然，这是一种相当低效的内存表示，携带冗余信息：一个简单的标量 3 就足够了。然而，我们实际上需要为本章讨论的另一个分类器使用 one-hot 编码的标签表示，因此我们继续使用它。相应的源代码如清单 6.6 所示。

```
template <typename label_t,
          typename value_t,
          typename index_t>
value_t accuracy(label_t label_test,
                 label_t label_train,
                 value_t delta,
                 index_t num_test,
                 index_t num_train,
                 index_t num_classes,
                 bool parallel) {
    index_t counter = index_t(0);

    #pragma omp parallel for reduction(+:counter) if(parallel)
    for (index_t i = 0; i < num_test; i++) {
        // the initial distance is float::max
        // the initial index j_star is some dummy value
        value_t tsf = std::numeric_limits<value_t>::max();
        index_t jst = std::numeric_limits<index_t>::max();

        // find training sample with smallest distance
        for (index_t j = 0; j < num_train; j++) {
            const value_t value = delta[i*num_train+j];
            if (value < tsf) {
                tsf = value;
                jst = j;
            }
        }

        // compare predicted label with original label
        bool match = true;
        for (index_t k = 0; k < num_classes; k++) {
            match &= label_test[i * num_classes+k] ==
                     label_train[jst*num_classes+k];
        }
        counter += match;
    }
    return value_t(counter)/value_t(num_test);
}
```

## 清单 6.6：OpenMP 最近邻分类：推理步骤。

在此，我们选择了一种粗粒度并行化方法，即增强对测试集中图像的外层循环（参见第 48 行）。最初，我们通过在所有成对距离矩阵 \(\Delta_{ij}\) 的对应行 \(i\) 中搜索最小相似度分数，来确定固定索引 \(i\) 的最近邻索引 \(j^*\)（参见第 57–63 行）。随后，我们比较真实标签和预测标签向量是否相同。从技术上讲，两个内层循环也可以使用细粒度方案进行并行化：第一个循环（第 57 行）是 argmin-归约（OpenMP 没有显式支持），它是 min-归约的小幅修改；第二个循环可以使用指令 #pragma omp parallel for reduction(&&:match) 进行并行化。

## 性能评估

我们程序的主函数结合了两个讨论过的方法 all_vs_all 和 classify（参见清单 6.7）。在内存分配并从磁盘读取图像后（第 93–95 行），我们随后计算所有成对距离矩阵（第 103–107 行），最后执行分类（第 111–116 行）。两个函数都将布尔参数 parallel 作为最后一个参数，该参数在第 38 行从程序的命令行参数中确定。总体分类准确率约为 96.8%，对于 10 类问题来说是一个不错的结果。请注意，一个通过纯粹猜测分配标签的虚拟分类器的准确率将为 10%。

```
```cpp
int main(int argc, char *argv[]) {
/* run parallelized when any command line argument is given
const bool parallel = argc > 1; */
std::cout << "running "
<< (parallel ? "in parallel" : "sequentially")
<< std::endl;
// the shape of the data matrices
const uint64_t num_features = 28*28;
const uint64_t num_classes = 10;
const uint64_t num_entries = 65000;
const uint64_t num_train = 55000;
const uint64_t num_test = num_entries - num_train;
// memory for the data matrices and all-pairs matrix
std::vector<float> input(num_entries*num_features);
std::vector<float> label(num_entries*num_classes);
std::vector<float> delta(num_test*num_train);
// get the images and labels from disk
load_binary(input.data(), input.size(), "./data/X.bin");
load_binary(label.data(), label.size(), "./data/Y.bin");
TIMERSTART(all_vs_all)
const uint64_t inp_off = num_train * num_features;
all_vs_all(input.data() + inp_off,
input.data(),
delta.data(),
num_test, num_train,
num_features, parallel);
TIMERSTOP(all_vs_all)
TIMERSTART(classify)
const uint64_t tbl_off = num_train * num_classes;
auto acc = accuracy(label.data() + tbl_off,
label.data(),
delta.data(),
num_test, num_train,
num_classes, parallel);
TIMERSTOP(classify)
}
// fraction of labels assigned correctly in test set: 0.9677
std::cout << "test accuracy: " << acc << std::endl;
}
```

## 清单 6.7：OpenMP 最近邻分类：主函数。

当我们在双路 32 核 Intel Xeon CPU E5-2683 v4 @ 2.10GHz 机器上使用单线程顺序执行程序时，获得以下运行时间：

```
/INN
running sequentially
# elapsed time (all_vs_all): 446.91s
# elapsed time (classify): 0.735543s
test accuracy: 0.9677
```

显然，运行时间的大部分花费在所有成对距离计算上。分类步骤本身可以忽略不计。因此，我们关注函数 all_vs_all 的不同并行化策略。使用 32 个物理核心和 32 个超线程核心对外层循环进行粗粒度并行化，可实现约 39 倍的加速比，相当于预期线性加速比 32 的 120%。分类步骤无法从并行化中获得同样的收益，因为它严重受内存带宽限制（在数组中进行线性搜索）。

```
/INN parallel
running in parallel
# elapsed time (all_vs_all): 11.4908s
# elapsed time (classify): 0.0514747s
test accuracy: 0.9677
```

相比之下，内层循环的细粒度并行性表现出糟糕的扩展性：

```
for (index_t i = 0; i < num_test; ++i) {
    for (index_t j = 0; j < num_train; ++j) {
        value_t accum = value_t(0);
        #pragma omp parallel for reduction(+:accum)
        for (index_t k = 0; k < num_features; ++k)
            ...
    }
}
```

在这种情况下，矩阵 \(\Delta\) 的计算需要数小时——顺序运行时间退化了一个数量级以上。性能中的这种巨大差异可以解释如下：对索引组合 \((i, j)\) 进行的粗粒度并行化并行执行了 \(m \cdot n = 10,000 \cdot 65,000\) 次顺序归约。相比之下，细粒度变体顺序计算 \(m \cdot n\) 次并行归约。然而，内层循环仅累积 \(d = 784\) 个值，即，在 64 个线程的情况下，每个块仅覆盖 12.25 个索引——也就是说，少于缓存行长度（我们机器上 float 为 16）。除此之外，所有线程在外层循环的每次顺序迭代后都会被生成和合并，这会造成巨大的开销。




让我们总结一下所学内容。OpenMP 支持归约操作，以便通过结合律和交换律的二元运算，实现值的并发且无竞态条件的累加。尽管如此，并行化的粒度必须谨慎选择。否则，即使使用多个线程，我们仍可能遇到性能下降。作为经验法则，我们建议首先针对算法的外层循环进行粗粒度并行化。线程的创建和合并带来的显著开销可能会使细粒度方案在计算上变得不可行，正如我们的示例所示。请注意，对于使用 CUDA 编程语言的 GPU 并行化，情况正好相反，我们将在下一章中看到。

### 6.4 不平衡循环的调度（内积）

测试集和训练集中对象之间的全对距离计算，类似于两个矩阵 A 和 B 的稠密矩阵乘法 C = A . B。有时，人们对单个矩阵 A 的内积 C = A . A^T 感兴趣。得到的乘积 C 是一个具有非负特征值的对称正定矩阵。这种形式的矩阵在自然科学中无处不在，例如经典力学中的惯性张量、微分几何中的格拉米矩阵、随机过程中的协方差矩阵，以及机器学习中非线性支持向量机和其他谱方法（核机器、谱聚类等）的构建。

### 对称性引起的负载不平衡

你可能会认为 C = A . A^T 只是 C = A . B（当 B = A^T 时）的一个特例；然而，得到的矩阵 C 在其元素 C_ij 中表现出对称性，因为 C^T = (A . A^T)^T = A . A^T = C。因此，表达式 C_ij 的下标可以互换而不改变其实际值。结果，只需计算对角线下方或上方（分别对应 i <= j 或 i >= j）的贡献即可。不幸的是，当对外层循环使用简单的 #pragma omp parallel for 指令进行并行化时，这会引入负载不平衡问题。由于 C 的三角结构，有些线程必须计算比其他线程更多的元素。

我们在 4.3 节和 4.4 节中已经讨论过允许平衡严重偏斜工作分布的技术：for 循环的静态和动态调度。具体来说，我们将结果矩阵 C = A . A^T 的 m 行划分为固定块大小 1 <= s <= ceil[m/p] 的批次，随后使用固定数量的线程 p 依次处理 [m/c] 个批次。在静态情况下，预定数量的批次被分配给 p 个线程中的每一个。请注意，静态情况 c = 1 称为循环分配，特例 c = ceil[m/p] 称为块分布。相比之下，动态调度会为未处理的批次连续选择下一个空闲线程。

相应的静态或动态块循环分布方案的实际实现可能既繁琐又容易出错，因为 (i) 一般来说可能不是 p 的倍数，以及 (ii) 在动态调度的情况下需要全局互斥锁或原子变量。结果，你最终会得到使用非平凡索引的嵌套循环（参见清单 4.16），这会大幅降低代码可读性。

好消息是，OpenMP 对静态和动态块循环分布以及一种名为 "guided" 的进一步调度模式提供了开箱即用的支持。此外，你可以选择自动调度 "auto" 或运行时环境的调度 "runtime"。调度模式可简要总结如下：

- static: 所有迭代被分为大约 m/c 个块，每个块执行总共 m 个索引中的 c 个连续迭代。这些块大小为 c 的批次随后以轮询方式（块循环分布）分配给团队中的线程。如果某个线程完成了其分配块的计算，它将处于空闲状态，直到其余线程完成工作。如果未定义，块大小 c 默认为 c ≈ m/p（纯块分布）。

- dynamic: 所有迭代再次被分为大小相等的块，并在有线程等待工作时逐一分发给执行线程。因此，只有当每个线程都在执行其最后一个批次时，才会出现空闲。如果未指定，块大小默认为 1（纯循环分布）。

- guided: 所有迭代被分为大小递减的块（直到用户定义的最小块大小），批次像动态调度一样逐一分发。如果未指定块大小，它默认为 m/p。

- auto: 上述模式之一的调度决策由编译器和/或运行时系统做出。

- runtime: 上述类型之一的调度决策由运行时系统根据环境变量 OMP_SCHEDULE 决定。

静态和动态调度通常足以满足日常使用。带有严重偏斜工作分布的应用中很少使用 guided 模式。最后两种模式在某种程度上违背了显式指定工作分布模式的初衷，因为我们将控制权交给了操作系统或设置环境变量的第三方。因此，我们在示例中专注于前两种调度。OpenMP 中计划循环的语法简单如下

```
#pragma omp for schedule(mode,chunk_size)
```

其中 mode 是上述选项之一，chunk_size 控制批次大小 c。

### 内积计算的实现

让我们开始编写代码。清单 6.8 显示了由头部部分和内积计算函数组成的初始代码片段。

```
#include <iostream> // std::cout
#include <vector> // std::vector

// hpc.helpers contains the TIMERSTART and TIMERSTOP macros
#include "../include/hpc.helpers.hpp"

// binary.10 contains the load_binary function to load
// and store binary data from and to a file
#include "../include/binary.10.hpp>

// we will change this mode later
#define MODE static
template <typename value_t,
typename index_t>
void inner_product(value_t * data,
value_t * delta,
index_t num_entries,
index_t num_features,
bool parallel)
#pragma omp parallel for schedule(MODE) if(parallel)
for (index_t i = 0; i < num_entries; i++)
for (index_t j = 0; j < num_entries; j++) {
value_t accum = value_t(0);
for (index_t k = 0; k < num_features; k++)
accum += data[i*num_features+k] *
data[j*num_features+k];
delta[i*num_entries+j] =
delta[j*num_entries+i] = accum;
}
```

### 清单 6.8：OpenMP 内积：初始代码片段。

为清晰起见，我们在第 11 行定义了调度参数的占位符 MODE。第 21 行中的相应编译器指令触发了内积计算外层循环的并行化。同样，我们使用 if(parallel) 子句在顺序执行和并行执行之间切换。请注意，前一节中的 collapse(2) 子句不能在此处应用，因为 j 上的内层循环范围现在取决于索引 i。最内层 k 循环的累加计算存储在 float* data 中的输入矩阵的第 i 行和第 j 行的标量积。剩余的 main 函数显示在清单 6.9 中。

```
int main(int argc, char* argv[]) {
// run parallelized when any command line argument given
const bool parallel = argc > 1;
std::cout << "running "
<< (parallel ? "in parallel" : "sequentially")
<< std::endl;
// the shape of the data matrix
const uint64_t num_features = 28*28;
const uint64_t num_entries = 60000;
TIMERSTART(alloc)
// memory for the data matrix and inner product matrix
std::vector<float> input(num_entries*num_features);
std::vector<float> delta(num_entries*num_entries);
TIMERSTOP(alloc)
TIMERSTART(read_data)
// get the images from disk
load_binary(input.data(), input.size(), "./data/X.bin");
TIMERSTOP(read_data)
```


## 性能评估

我们在双路32核心Intel Xeon CPU E5-2683 v4 @ 2.10GHz机器上，使用64个线程，针对以下调度模式研究了串行和并行执行时间

- 1. SPB: #define MODE static (静态纯块)
- 2. SPC: #define MODE static,1 (静态纯循环)
- 3. SBC: #define MODE static,32 (c = 32 时的静态块循环)
- 4. DPC: #define MODE dynamic (动态纯循环)
- 5. DBC: #define MODE dynamic,32 (c = 32 时的动态块循环)

串行版本大约需要30分钟来计算所有 (65,000^2+65,000)/2 = 2,112,532,500 个成对内积，针对 d = 784 个像素。使用64个线程的上述调度模式的并行执行时间如下所示：

| 性能 | SPB | SPC | SBC | DPC | DBC |
|---|---|---|---|---|---|
| 时间 (s) | 71.0 | 35.4 | 36.5 | 33.8 | 34.1 |
| 加速比 | 26.4 | 53.9 | 51.3 | 55.4 | 55.0 |

如预期，静态纯块分布表现最差，因为大多数线程已经完成计算，而有些线程仍在处理与外层循环小索引相关的计算密集型块。请注意，动态纯块分布相对于静态分布并无任何优势，因为迭代的分布完全相同（所有迭代在开始时即分发）。相比之下，其余具有小块大小的静态和动态块循环分布速度快近两倍。虽然此处未明确显示，但并行性能会随着块大小的增加而下降，这一点已在第 4.4 节中详细讨论。总之，只需向 for 循环添加一条指令，即可在软件线程数量上实现近乎线性加速比，在物理核心数量上实现超线性加速比。

### 6.5 高级归约（软max回归/AVX归约）

在本节中，我们讨论基于OpenMP 4.0 和 4.5 版本引入的高级归约技术的代码示例。第一种技术是对多个或少数几个归约变量进行并行归约。我们研究了软max回归分类器的并行化潜力，该分类器可同时为成千上万个变量累积其损失函数的梯度。在本节的第二部分，我们重点介绍自定义归约操作的声明。作为示例，我们展示如何将OpenMP与手动向量化技术（如SSE或AVX内联函数）相结合。最后，我们讨论使用OpenMP归约时可能遇到的常见陷阱。

### 基于MNIST的软max回归分类器

在前几节中，我们讨论了最近邻（1NN）分类的并行化潜力：一种基于距离的标签预测方法。其主要缺点是在推理步骤中，对每个m个测试样本都要遍历所有n个训练样本进行耗时的线性搜索。由此产生的渐近复杂度 O(m · n) 在计算成本和内存消耗方面，对于大型图像数据库来说变得难以处理。此外，1NN分类器无法处理训练集中单个样本之间的冗余或特征相关性。因此，无论新实例多么（不）相似，分类器都会随添加到训练集中的样本数量线性增长。

当今，图像分类的最先进解决方案是深度神经网络。它们通常设计为特征提取滤波器和组合层的级联，用于推理这些特征的存在或缺失。例如，如果一只猫有（特征存在）蓬松的三角形耳朵和垂直瞳孔（这些特征），但没有（特征缺失）像狗那样的圆形瞳孔（该特征），那么它就是猫而不是狗。神经网络会自动确定一组判别性特征，并将其出现分布组合成复杂假设。

在本节中，我们设计并实现了一个基本的两层神经网络，它将MNIST数据集中的手写图像馈送到由 d = 28 × 28 = 784 个神经元组成的输入层，并为输出层中的每个 c = 10 个类别确定类激活分数。因此，我们的神经网络是一个非线性函数 fθ，将 m 个向量 x^(i) ∈ R^d 映射到 m 个向量 y^(i) ∈ R^c，其中 θ 是一组可训练参数。设 θ = (W, b) 为形状为 c × d 的稠密矩阵 W 和长度为 c 的偏置稠密向量，则 z^(i) = W · x^(i) + b ∈ R^c 是测试集中 m 个原始输入向量 x^(i) 的缩放和平移变体。得到的向量包含 c 个实数值条目 z^(i)，它们对应于 c 个不同类别标签的集合：

\( z_j^{(i)} = \sum_{k=0}^{d-1} W_{jk} \cdot x_k^{(i)} + b_j \quad \text{for all } i \in \{0, \dots, m-1\}, j \in \{0, \dots, c-1\} \quad (6.10) \)

在以下内容中，我们将向量 z_j^(i) 的第 j 个条目解释为第 i 个输入图像 x^(i) 与第 j 个类别标签相关联的证据。高值对应高证据，反之亦然。MNIST 标签向量 y^(i) 以 one-hot 表示存储类分配信息，即它们在除一个位置外的所有地方都为零。例如，数字 3 编码为 (0, 0, 0, 1, 0, 0, 0, 0, 0, 0)。因此，我们需要一个归一化过程，将证据向量 z^(i) 中的最高值映射为（几乎）1，其余值映射为（几乎）0。这可以使用 softmax 激活函数来完成：

$$ y_j^{(i)} = \text{softmax}(z^{(i)})_j = \frac{\exp(z_j^{(i)} - \mu)}{\sum_{j=0}^{c-1} \exp(z_j^{(i)} - \mu)} \quad \text{for any } \mu \in \mathbb{R} \ . $$

对条目 $z_j^{(i)}$ 进行指数放大并随后归一化，实际上会选择最大值并将其设为一，其余条目接近于零。请注意，softmax 函数的实际值与参数 $\mu$ 的选择无关，但通常将其选为证据分数的最大值，以保证浮点计算的数值稳定性。现在，我们两层神经网络的整体前向传递读作

$$ y_j^{(i)} = \text{softmax}(W \cdot x^{(i)} + b)_j \ . $$

从数学角度来看，我们所要做的就是将输入向量与矩阵 $W$ 相乘，将结果向量平移向量 $b$，最后将结果传递给 softmax 激活函数。从机器学习角度来看，$W$ 和 $b$ 的条目是可训练参数，需要以这样的方式进行调整，使得前向传递的预测值与标签向量的 one-hot 编码一致。暂时，我们假设有人为我们提供了最优参数 $\theta = (W, b)$。稍后，我们将讨论如何自动确定它们的最优值。图 6.2 描绘了我们基本神经网络的图拓扑。

### 预测步骤的实现

推理步骤的实现如清单 6.10 所示。我们在第 1–6 行中包含用于时间测量、从磁盘读取二进制数据和标准导入的常用头文件。softmax_regression 模板为单个输入图像 x 计算前向传递，并将结果写入输出数组 y。最初，我们在第 19–24 行的循环中计算仿射映射 $z = W \cdot x + b$。随后，使用 max-归约（第 30–31 行）确定最大证据 $\max(z_j)$。现在，我们可以在第 34–35 行计算证据向量的指数放大。随后，归一化项 $Z = \sum_j \exp(z_j - \mu)$ 使用 sum-归约在第 38–39 行中处理。最后，通过将各个条目乘以 $1/Z$ 来归一化放大后的证据（参见第 42–43 行）。

```
#include "./include/hpc_helpers.hpp" // timers
#include "./include/binary_10.hpp" // load images

#include <limits> // numerical limits of data types
#include <vector> // std::vector
#include <cmath> // std::max

template <
    typename value_t,
    typename Index_t>
void softmax_regression(
    value_t * input,
```





![](img/060e94bd0995d0022741c9074160fafb_198_0.png)

## 图 6.2

MNIST 分类神经网络拓扑的示意图。x^(i) 的 d = 784 个输入值被转发到下一层，计算中间结果 z^(i) = W * x^(i) + b。随后，计算 softmax 激活 Z^(i) = \sum_j exp(z_j^(i) - \mu) 的归一化，并将其传递到 softmax 层，该层对证据向量 z^(i) 应用逐点归一化。

```
13 value_t * output,
14 value_t * weights,
15 value_t * bias,
16 index_t n_input,
17 index_t n_output
18 ) {
19
20 for (index_t j = 0; j < n_output; j++) {
21 value_t accum = value_t(0);
22 for (index_t k = 0; k < n_input; k++)
23 accum += weights[j*n_input+k]*input[k];
24 output[j] = accum + bias[j];
25 }
26
27 value_t norm = value_t(0);
28 value_t std = numeric_limits<value_t>::lowest();
29
30 // compute mu = max(z_j)
31 for (index_t index = 0; index < n_output; index++)
32 mu = std::max(mu, output[index]);
// compute exp(x[j]-mu)
for (index_t j = 0; j < n_output; j++)
    output[j] = std::exp(output[j]-mu);
// compute Z = sum_j exp(z[j])
for (index_t j = 0; j < n_output; j++)
    norm += output[j];
// compute y_j = exp(z[j])/Z
for (index_t j = 0; j < n_output; j++)
    output[j] /= norm;
}
```

清单 6.10: OpenMP Softmax Regression: 初始部分。

每个 for 循环都可以以细粒度方式并行化，可以使用普通的并发 for 循环（仿射映射、指数放大、归一化）或并归约（max/sum 归约）。然而，对于测试集中的所有 m 个图像，这一推理步骤是尴尬并行的。因此，建议对不同的图像（数据并行性）进行并行化，而不是对推理步骤的计算原语（模型并行性）进行并行化。请注意，预测的类标签可以使用如清单 6.11 所示的 argmax 归约来确定。

```
template <
    typename value_t,
    typename index_t>
index_t argmax(
    value_t * neurons,
    index_t n_units) {
    index_t arg = 0;
    value_t max = std::numeric_limits<value_t>::lowest();
    for (index_t j = 0; j < n_units; j++) {
        const value_t val = neurons[j];
        if (val > max) {
            arg = j;
            max = val;
        }
    }
    return arg;
}
```

清单 6.11: OpenMP Softmax Regression: 读出层的 argmax。

分类准确率的计算与 1NN 分类器中执行的方法类似（参见清单 6.12）。我们对测试集中每个图像 i 预测类标签，并将其与（实际上未知的）真实标签进行比较。此阶段的粗粒度并行化很简单：我们声明一个计数器变量，并通过在外层循环中添加 #pragma omp parallel for reduction(+: counter) 来并发地统计正确预测的标签数量。请注意，在这里使用纯粹的块分布（即默认调度）就足够了，因为所有回归调用计算所需的时间大约相同。

```
template <
typename value_t,
typename index_t>
value_t accuracy(
    value_t * input,
    value_t * label,
    value_t * weights,
    value_t * bias,
    index_t num_entries,
    index_t num_features,
    index_t num_classes) {
    index_t counter = index_t(0);

    #pragma omp parallel for reduction(+: counter)
    for (index_t i = 0; i < num_entries; ++i) {
        value_t output[num_classes];
        const uint64_t input_off = i*num_features;
        const uint64_t label_off = i*num_classes;

        softmax_regression(input+input_off, output, weights,
                           bias, num_features, num_classes);
        counter += argmax(output, num_classes) ==
    argmax(label+label_off, num_classes);
    }
    return value_t(counter)/value_t(num_entries);
}
```

清单 6.12: OpenMP Softmax Regression: 准确率评估。

## 基于梯度下降的参数优化

我们的 softmax 回归分类器的分类性能主要受权重矩阵 $W$ 和偏置向量 $b$ 的选择影响。在以下内容中，我们演示如何以并行方式正确确定合适的参数集 $\theta = (W, b)$。这可以通过基于梯度下降方案迭代更新参数来实现，该方案最小化预测标签和真实标签之间的不匹配。假设 $\vec{y}_i^{(t)}$ 是真实标签条目，$y_j^{(t)}(\theta)$ 表示我们预测标签向量的条目。分类交叉熵 $H(\vec{y}^{(t)}, y^{(t)}(\theta))$ 是一种常用的度量，用于确定两个概率向量之间的一致性。

$H(\vec{y}^{(t)}, y^{(t)}(\theta)) = -\sum_{j=0}^{c-1} \vec{y}_j^{(t)} \cdot \log(y_j^{(t)}(\theta)) \quad \text{for all } i \in \{0, \dots, m-1\} . \quad (6.13)$

上述表达式对于两个相同的标签向量会消失，因为 $1 \cdot \log 1 = 0$ 且 $\lim_{\lambda \to 0} \lambda \cdot \log \lambda = 0$。总损失函数 $L(\theta) = L(W, b)$ 通过对训练集中的输入图像求平均 $n$ 个单独的交叉熵贡献，来衡量取决于参数 $\theta = (W, b)$ 的模型质量。请注意，训练是在训练数据上进行的，推理是在测试数据上进行的。这种区别对于避免信息泄漏至关重要，否则会因过拟合测试数据而导致次优的泛化性能。

$$L(\theta) = \frac{1}{n} \sum_{i=0}^{n-1} H(\hat{y}^{(i)}, y^{(i)}(\theta)) = -\frac{1}{n} \sum_{i=0}^{n-1} \sum_{j=0}^{c-1} \hat{y}_j^{(i)} \cdot \log(y_j^{(i)}(\theta)) \quad . \quad (6.14)$$

我们的目标是最小化非负损失函数 \(L(\theta)\)，因为 \(L(\theta) = 0\) 意味着完美的标签一致性。一种天真的方法是逐步采样大量随机权重矩阵和偏置向量，最后保留观察到的最佳解。一种不那么天真的方法是执行“知情”更新过程，以递归方式略微修改给定的参数对 \(\theta = (W, b)\)。梯度下降是一种基本技术，用于通过迭代将参数 \(\theta \mapsto \theta - \epsilon \nabla L(\theta)\) 沿损失函数梯度 \(\nabla L(\theta)\) 的反方向移动来计算参数的增量更新。对于合适的学习率 \(\epsilon > 0\)，所述更新过程将收敛到损失函数的局部最小值或鞍点，这可能不是全局最优的，但在我们的情况中已经足够。为了简单起见，我们免去您痛苦的梯度计算，并假设最终结果如下：

$$\Delta W_{jk} := \frac{\partial L(W, b)}{\partial W_{jk}} = \frac{1}{n} \sum_{i=0}^{n-1} (\text{softmax}(W \cdot x^{(i)} + b)_j - \hat{y}_j^{(i)}) \cdot x_k^{(i)}$$ $$\Delta b_j := \frac{\partial L(W, b)}{\partial b_j} = \frac{1}{n} \sum_{i=0}^{n-1} (\text{softmax}(W \cdot x^{(i)} + b)_j - \hat{y}_j^{(i)}) \quad (6.15)$$

从计算角度来看，更新过程是对训练集中图像索引 \(i\) 进行的 sum-归约。我们从一个置零的权重矩阵 \(\Delta W\) 和一个置零的偏置向量 \(\Delta b\) 开始，并为每个图像 \(x^{(i)}\) 添加贡献。最后，我们迭代调整权重和偏置直到收敛：

$$W_{jk} \mapsto W_{jk} - \epsilon \Delta W_{jk} \quad \text{and} \quad b_j \mapsto b_j - \epsilon \Delta b_j \quad . \quad (6.16)$$

从并行编程角度来看，我们基本上有两种方法来执行更新：

- 1. 天真的方法是为 \(W\) 的 \(c \times d\) 个条目和 \(b\) 的 \(c\) 个条目中的每一个依次生成一个线程团，随后对图像索引 \(i\) 上的单个变量执行并行归约。结果，我们将生成 \(c \times (d + 1) \times m\) 个线程团，其中 \(w\) 是迭代次数。

- 2. 更好的方法是只生成一次线程团，并对图像索引 \(i\) 上的 \(W\) 执行 \(c \times d\) 个并行归约，对 \(b\) 执行 \(c\) 个并行归约。我们保持同一线程团直到收敛。

后者似乎是显而易见的解决方案。然而，OpenMP 4.0 及更早版本仅支持对少数在编译时必须已知的变量进行并行归约。请记住，您必须在 reduction 子句中逐个指定归约变量。这变得相当不方便


在我们的情况中，对于成千上万个变量也很方便。此外，变量无法使用索引枚举，而这在我们的应用中是强制性的。好消息是，OpenMP 4.5 版本终于支持对包含任意数量归约变量的数组进行并行归约。语法简单如下

```
#pragma omp for reduction(operation:array[lower:length])
```

其中 operation 是预定义或用户定义的归约标识符，array 是指向线性内存的指针，lower 和 length 指定归约期间私有化的索引范围。请注意，所谓的 `array sections` 也支持多维数组，但不幸的是，它们无法与标准库中的容器开箱即用地协作。

## 训练步骤的实现

训练步骤的实现如清单 6.13 所示。在第 110-111 行 为梯度分配内存后，我们立即在第 114 行 生成一个线程团，该线程团在更新所有参数的整个 `num_iters` 迭代过程中保持持久。之后，我们将相应内存覆盖为零（第 118-125 行）。你可能已经注意到第 118 行 中一个新颖的指令 `single`，它告诉编译器仅用一个线程执行以下作用域。如果对只有少数（此处 c = 10）索引的循环进行并行化没有好处，这将非常有用。从第 131 行 开始的循环枚举图像，并增加了归约子句，以支持对 W 中的权重和 b 中的偏置变量进行累积。循环体包含梯度 \(\Delta W\) 和 \(\Delta b\) 的计算。随后在第 164-172 行 中调整参数。最后，我们释放梯度的内存。

```
template <
typename value_t,
typename Index_t>
void train(
value_t * input,
value_t * label,
value_t * weights,
value_t * bias,
index_t num_entries,
index_t num_features,
index_t num_classes,
index_t num_iters=32,
value_t epsilon=1e-1) {

// allocate memory for the gradients
value_t * grad_bias = new value_t[num_classes];
value_t * grad_weights = new value_t[num_features*num_classes];

// spawn the team of threads once
#pragma omp parallel
for (uint64_t iter = 0; iter < num_iters; iter++) {

// zero the gradients
#pragma omp single
for (index_t j = 0; j < num_classes; j++)
grad_bias[j] = value_t(0);

#pragma omp for collapse(2)
for (index_t j = 0; j < num_classes; j++)
for (index_t k = 0; k < num_features; k++)
grad_weights[j * num_features + k] = value_t(0);

// compute softmax contributions
#pragma omp for \
reduction(+:grad_bias[0:num_classes]) \
reduction(+:grad_weights[0:num_classes * num_features])
for (index_t i = 0; i < num_entries; i++) {

const index_t inp_off = i * num_features;
const index_t out_off = i * num_classes;

value_t * output = new value_t[num_classes];
softmax_regression(input + inp_off,
output,
weights,
bias,
num_features,
num_classes);

for (index_t j = 0; j < num_classes; j++) {

const index_t out_ind = out_off + j;
const value_t lbl_res = output[j] * label[out_ind];

grad_bias[j] += lbl_res;

const index_t wgt_off = j * num_features;
for (index_t k = 0; k < num_features; k++) {

const index_t wgt_ind = wgt_off + k;
const index_t inp_ind = inp_off + k;
grad_weights[wgt_ind] += lbl_res * input[inp_ind];
}
}
delete [] output;
}

// adjust bias vector
#pragma omp single
for (index_t j = 0; j < num_classes; j++)
bias[j] = epsilon * grad_bias[j] / num_entries;

// adjust weight matrix
#pragma omp for collapse(2)
for (index_t j = 0; j < num_classes; j++)
for (index_t k = 0; k < num_features; k++)
weights[j * num_features + k] -= epsilon *
grad_weights[j*num_features+k]/num_entries;
}
delete [] grad_bias;
delete [] grad_weights;
}
```

清单 6.13：OpenMP Softmax Regression：并行训练。

## 性能评估

我们的 softmax 回归分类器的主函数如清单 6.14 所示。在从磁盘读取图像和类标签（第 190-191 行）后，我们在无限循环中交替执行作用于前 n = 55,000 张图像的训练步骤和作用于 MNIST 数据集最后 m = 10,000 张图像的准确性评估步骤。

```
int main() {
const uint64_t num_features = 28;
const uint64_t num_classes = 10;
const uint64_t num_entries = 65000;

std::vector<float> input(num_entries*num_features);
std::vector<float> label(num_entries*num_classes);
std::vector<float> weights(num_classes*num_features);
std::vector<float> bias(num_classes);

load_binary(input.data(), input.size(), "./data/X.bin");
load_binary(label.data(), label.size(), "./data/Y.bin");

while(true) {
TIMERSTART(training)
train(input.data(),
label.data(),
weights.data(),
bias.data(),
55000UL,
num_features,
num_classes);
TIMERSTOP(training)
const uint64_t off_inp = 55000*num_features;
const uint64_t off_lbl = 55000*num_classes;
TIMERSTART(accuracy)
auto acc = accuracy(input.data()+off_inp,
label.data()+off_lbl,
weights.data(),
bias.data(),
10000UL,
num_features,
num_classes);
TIMERSTOP(accuracy)
std::cout << "accuracy.test: " << acc << std::endl;
}
}
```

清单 6.14：OpenMP Softmax Regression：主函数。

该代码可以使用符合 OpenMP 4.5 标准的编译器（例如 GCC 6）编译：

```
g++ -O2 -std=c++14 -fopenmp softmax.cpp -o softmax
```

单线程变体（未使用 -fopenmp 标志编译）在双路 32 核 Intel Xeon CPU E5-2683 v4 @ 2.10GHz 上执行，大约需要 23 秒来对 \(n = 55,000\) 张图像进行整个参数集 \(\theta = (W, b)\) 的 32 次更新。相比之下，预测 \(m = 10,000\) 个图像标签所需的时间少于 100 ms。利用 64 个线程的并行版本实现了大约 40 倍的加速比。顺序版本和并行版本都计算出相同的参数集 \((W, b)，分类准确率为 92.5%。

```
# elapsed time (training): 0.589874s
# elapsed time (accuracy): 0.00157976s
accuracy-test: 0.836
...
# elapsed time (training): 0.583625s
# elapsed time (accuracy): 0.00178474s
accuracy-test: 0.9251
...
```

请注意，程序在按下 CTRL+C 后可以在足够多的迭代后停止。

## 自定义归约运算符

OpenMP 2.0 开箱即用地支持对老式平凡数据类型进行诸如加法、乘法和按位运算符等自定义归约映射。OpenMP 3.1 增加了对最小值和最大值归约的进一步支持。这对大多数应用程序来说已经足够。但是，你可能会遇到使用任意精度数据类型或 AVX 向量寄存器的代码。归约变量可能是由 getter 和 setter 函数操作的对象的私有成员。在这种情况下，已经讨论过的 OpenMP 声明都不能用于并行归约。幸运的是，OpenMP 4.0 引入了 declare reduction 指令，允许定义自定义归约运算符。

## 并行归约的理论背景

在深入编程之前，我们需要简要回顾归约运算的数学属性。并行归约可以在不同的图拓扑上执行，例如线性链、二叉树或超立方体。标准教科书示例在高度为 \(k\) 的二叉树中归约 \(n = 2^k\) 个元素，如图 6.3 所示。设 \(\circ \cdot\) 为合并两个值的二元运算；那么八个

![](img/060e94bd0995d0022741c9074160fafb_206_0.png)

**图 6.3**
对大小为 8 的数组进行并行归约的示例。在每个 log<sub>2</sub>(8) = 3 次迭代中，k 我们以 8/2<sup>k+1</sup> 的步幅合并两个值。最终结果存储在位置零。

\(((a_0 \circ a_1) \circ (a_2 \circ a_3)) \circ ((a_4 \circ a_5) \circ (a_6 \circ a_7)) \quad . \quad (6.17)\)

相比之下，顺序归约遍历线性拓扑：

\((((((a_0 \circ a_1) \circ a_2) \circ a_3) \circ a_4) \circ a_5) \circ ... \quad . \quad (6.18)\)

为了确保两种计算方案计算出相同的结果，我们必须保证对于每个三个值 \(a, b, c \in M\) 的选择，它们的组合不依赖于括号的顺序：

\((a \circ b) \circ c = a \circ (b \circ c) \quad \text{对所有 } a, b, c \in M \quad . \quad (6.19)\)

这种数学属性称为结合律。在处理长度不是二的幂的数组上的并行求和归约时，我们通常向上取整到下一个二的幂，并用零填充剩余槽位。从数学上讲，我们需要一个唯一的单位元 \(e\)，使得对于所有 \(a \in M\) 的选择都有 \(a \circ e = e \circ a = a\)。此外，我们假设每两个元素 \(a \circ b\) 的组合又是集合 \(M\) 中的一个元素。由集合 \(M = \{e, ...\}\) 和结合二元运算组成的整个数学结构 \((M, \circ)\) 称为 *幺半群*。总之，在处理幺半群时，并行归约计算出相同的结果。





在实践中，情况更加复杂。虽然带加法的实数集 (R, +) 是一个幺半群，但带加法的双精度浮点数集 (double, +) 不是幺半群。例如，表达式

```
double(double(1UL<<53)+1.0)-double(1UL<<53) // should be 1
```

其结果为零，因为 double 的尾数长度为 52 位。相比之下，(double, max) 是一个幺半群，因为组合仅涉及较大值的复制。为了进一步复杂化问题，OpenMP 支持动态调度，允许重新排序循环迭代。因此，结果应在索引置换下保持不变。结果，OpenMP 仅支持在 *交换* 幺半群上的并行归约，其中对于 M 中每对值都有 $a \circ b = b \circ a$。实际上，我们将在本节稍后展示，即使是静态调度在非交换幺半群上也会计算出错误结果。

## 声明自定义并行归约

让我们开始编码。我们想要实现一个带符号感知的最大归约，它确定有符号整数数组 $v$ 中模最大的元素，同时保留其符号：

```
absmax(v) = v[argmax_{0<=j<n}(|v[j]|)] .
```

例如，absmax([+1, -4]) = -4 且 absmax([+5, -4]) = +5。相关的二元运算既是结合的也是交换的，因为它继承了最大归约的数学属性。

清单 6.15 显示了相应的 OpenMP 实现。

```cpp
#include <iostream>

template <typename value_t>
struct binop {
  constexpr static value_t neutral = 0;

  value_t operator()(
    const value_t& lhs,
    const value_t& rhs) const {

    const value_t ying = std::abs(lhs);
    const value_t yang = std::abs(rhs);

    return ying > yang ? lhs : rhs;
  }
};

int main () {
  const uint64_t num_iters = 1UL << 20;

  int64_t result = binop<int64_t>::neutral;

  #pragma omp declare reduction(custom_op : int64_t : \
    omp_out = binop<int64_t>()(omp_out, omp_in) \
  initializer (omp_priv = binop<int64_t>::neutral)

  #pragma omp parallel for reduction(custom_op:result)
  for (uint64_t i = 0; i < num_iters; i++)
      result = binop<int64_t>()(result, i % 2 ? -i : i);
  std::cout << result << std::endl;
}
```

### 清单 6.15：OpenMP 自定义归约运算符。

首先，我们在第 3–16 行声明一个函子结构体，它由我们幺半群的单位元（e = 0）和二元归约映射 · ◦ 组成。随后，我们在第 22–24 行使用 #pragma omp declare reduction 指令声明用户定义的归约。语法很简单。首先，我们提供操作名称 custom_op，后跟数据类型 int64_t。随后，我们需要提供两个值 op_out 和 op_in 如何组合的实现。之后，我们需要使用 initializer 子句声明幺半群的单位元。第 27 行的循环最终计算了一组符号交替整数上的 absmax 归约。我们还可以像清单 6.16 所示，将 OpenMP 与 AVX 寄存器上的归约混合使用。

```cpp
#include <iostream> // std::cout;
#include <cstdint> // uint64_t
#include <cmath> // INFINITY
#include <random> // random
#include <immintrin.h> // AVX intrinsics

// (__m256, max) monoid
struct avxop {
 __m256 neutral;

avxop() : neutral(_mm256_set1_ps(-INFINITY)) {}

__m256 operator() (
 const __m256 lhs,
 const __m256 rhs) const {
 return _mm256_max_ps(lhs, rhs);
 }
};

// fill data with random numbers
void init(float* data, uint64_t length) {
 std::mt19937 engine(42);
 std::uniform_real_distribution<float> density(-1.0e+28, 1.0e+28);
 for (uint64_t i = 0; i < length; i++)
 data[i] = density(engine);
}

// computes v[0]+v[1]+v[2]+v[3]
inline float hmax_sse3(__m128 v) {
 __m128 shuf = _mm_movehdup_ps(v);
 __m128 maxs = _mm_max_ps(v, shuf);
 maxs = _mm_max_ps(maxs, shuf);
 return _mm_cvtss_f32(maxs);
}
// computes v[0]+v[1]+v[2]+v[3]+...+v[7]
inline float hmax_avx(__m256 v) {
 __m128 lo = _mm256_castps256_ps128(v);
 __m128 hi = _mm256_extractf128_ps(v, 1);
 lo = _mm_max_ps(lo, hi);
 return _mm_max_ss(lo);
}
int main() {
    // allocate memory and fill it with random numbers
    const uint64_t num_entries = 1ULL << 28;
    const uint64_t num_bytes = num_entries * sizeof(float);
    auto data = static_cast<float*>(_mm_malloc(num_bytes, 32));
    init(data, num_entries);
    // declare a max-reduction over AVX registers
    #pragma omp declare reduction(avx_max: __m256 : \
    omp_out = avxop(omp_out, omp_in) \
    initializer(omp_priv = avxop().neutral))
    auto result = avxop().neutral;
    // use our new reduction operation
    #pragma omp parallel for reduction(avx_max:result)
    for (uint64_t i = 0; i < num_entries; i += 8)
        result = avxop()(result, _mm256_load_ps(data+i));
    // horizontal max over resulting register
    std::cout << hmax_avx(result) << std::endl;
    _mm_free(data);
}
```

### 清单 6.16：混合 OpenMP 和 AVX。

首先，我们在第 8–20 行声明带有单位元 \( e = (-\infty, \dots, -\infty) \) 的幺半群，以及一个二元组合器，它垂直确定两个 AVX 寄存器 `lhs` 和 `rhs` 的最大值，即：

\( (\max(lhs[0], rhs[0]), \max(lhs[1], rhs[1]), \dots, \max(lhs[7], rhs[7])) \ . \quad (6.21) \)

相比之下，函数 `hmax_avx`（第 42–46 行）和 `hmax_sse3`（第 33–39 行）计算单个 AVX 或 SSE 寄存器的水平最大值，即所有条目 `m[m[0], m[1], m[2], ...]` 的最大值。有关向量化的更多详细信息，请参阅本书第 3.2 节。第 58–60 行中自定义最大归约的声明只是使用了我们幺半群的运算和单位元。随后，我们以步长 8 遍历数组 data 的条目，再次使用结构体中的运算（参见第 65–67 行）。最终结果是 AVX 寄存器 result 中八个条目的水平最大值。

## OPENMP 归约内部机制

在详细回顾并行归约后，您可能仍然有一些关于 OpenMP 如何实际将顺序代码转换为并行代码的未解问题。特别是，您可能会好奇 OpenMP 如何检测循环体中执行归约的部分。例如，代码示例中经常可以看到此或类似的代码片段：

```cpp
#pragma omp parallel for reduction(+:x)
for (int i = 0; i < n; ++i)
    x -= some_value;
```

您也可以使用 - 作为归约运算符（这实际上与 + 冗余）。但是 OpenMP 如何隔离更新步骤 x -= some_value 呢？令人不安的答案是，OpenMP 根本不检测更新！编译器将 for 循环的主体视为这样：

```cpp
#pragma omp parallel for reduction(+:x)
for (int i = 0; i < n; ++i)
    x = some_expression_involving_x_or_not(x);
```

因此，对 x 的修改也可能隐藏在不透明的函数调用后面。从编译器开发者的角度来看，这是一个可以理解的决定。不幸的是，这意味着您必须确保 x 的所有更新都与归约子句中定义的运算兼容。归约的总体执行流程可以总结如下：

- 1. 创建一组线程并确定每个线程 _j_ 需要执行的迭代集合。
- 2. 每个线程声明归约变量 _x_ 的私有化变体 _x<sub>j</sub>_，并用相应幺半群的单位元 _e_ 初始化。
- 3. 所有线程执行它们的迭代，无论是否以及如何涉及对私有化变量 _x<sub>j</sub>_ 的更新。
- 4. 结果作为（局部）部分结果 _x<sub>j</sub>_ 和全局变量 _x_ 上的顺序归约计算。最后，结果写回 _x_。

让我们用一个虽然无用但有效的 OpenMP 片段来检查该行为：

```cpp
uint64_t x = 5;
#pragma omp parallel for reduction(min:x) num_threads(2)
for (uint64_t i = 0; i < 10; ++i)
    x += 1;
std::cout << x << std::endl;
```

您认为 x 的最终值是多少？让我们逐步评估上述阶段。目前 x 的初始值无关紧要，因为它仅在第 4 阶段被修改。OpenMP 指令未指定显式调度，因此我们可以假设它是 schedule(static)。因此，两个线程的团队将各处理 10/2 = 5 个迭代。随后，每个线程



声明一个用中性元素初始化的私有化变量，该中性元素是最大无符号整数 e = 2^32 - 1。现在，每个线程对其私有化变量执行五次递增，溢出后结果为四。然后将 x 的最终值确定为部分结果 4、4 和全局值 5 中的最小值。因此，整数 4 被打印到命令行。

让我们详细阐述归约映射的交换性。我们之前提到过，由于调度不可预测，我们不能安全地假设迭代是按顺序处理的。此外，第 4 阶段中部分结果的最终归约不一定需要按顺序执行。我们可以使用结合但非交换的归约映射（例如字符串连接）来验证这一点：

```
std::string result ("SIMON SAYS: ");
std::vector<std::string> data {"e", "a", "r", "a", "l", "l",
                               "p", "r", "l", "o", "r", "g",
                               "a", "m", "a", "m", "i", "n",
                               "g", "r", "a", "m", "m", "i",
                               "n", "g", "i", "s", " ", " ",
                               "f", "u", "n", ":", " ", " ",
                               "P", "a", "r", "a", "l", "l",
                               "e", "l", " ", "p", "r", "o",
                               "g", "r", "a", "m", "m", "i",
                               "n", "g", " ", "i", "s", " ",
                               "f", "u", "n", "!"};
```

```
#pragma omp declare reduction(op : std::string : \
                              omp_out = omp_out+omp_in, \
                              initializer (omp_priv_init::string(""))
```

```
#pragma omp parallel for reduction(op:result) num_threads(2)
for (uint64_t i = 0; i < data.size(); i++)
    result = result+data[i];
```

```
std::cout << result << std::endl;
```

我们期望输出为 SIMON SAYS: parallel programming is fun!。但是，如果我们多次运行此程序，偶尔会观察到 SIMON SAYS: amming is fun!parallel progr。显然，即使使用静态调度，部分结果也可能以允许的顺序进行归约。结论是，归约映射的交换性对于 OpenMP 归约是强制性的。

最后，让我们对隐式屏障做一个重要说明：如前所述，OpenMP 允许使用 nowait 子句在循环后移除隐式屏障。在使用并行归约时，这是一种潜在危险的方法，因为归约的最终值必须在第 4 阶段写回到全局变量 x。因此，除非我们使用 #pragma omp barrier 显式声明屏障，否则无法保证 x 具有正确的值：

```
#pragma omp parallel
{
    uint64_t x = 0;
    #pragma omp for reduction(+:x) nowait
    for (uint64_t i = 0; i < 1024; i++)
        x++;
    // x could be anything between 0 and 1024
    #pragma omp barrier
    std::cout << x << std::endl;
}
```

### 6.6 任务并行（树遍历）

到目前为止，所有介绍的 OpenMP 指令都实现了一种相当静态的并行化方法。例如，它们只适用于迭代次数在运行时已知（大多写为 for 循环）的循环，而不适用于递归算法或处理链表（大多写为 while 循环）。为了处理此类用例，存在 OpenMP 任务指令，它们是之前在第 4 章中解释的显式线程控制和执行管理的最接近机制。它们自 OpenMP 3.0 版本 [9] 起可用。

任务基本上是并行执行块，它们会被放入执行队列中，并在当前线程团队有空闲能力时由其调度执行。因此，程序中主要可见的方面是任务生成，而任务执行则在“后台”进行，对程序员隐藏。任务语句必须出现在并行区域内，才能由相应的线程团队实际执行。任务指令本身没有隐式屏障——要么在并行区域末尾有隐式屏障，要么程序员可以使用 #pragma omp taskwait 为当前任务队列设置显式屏障，或者使用更通用的 #pragma omp barrier。

程序员必须注意，任务创建不能意外地在没有意图的情况下并行执行。可以通过将任务生成部分包装在 #pragma omp single [nowait] 子句中来避免这种情况。任务指令还可以包含任何先前已知的数据共享属性，例如 shared、private 和 firstprivate。自 OpenMP 4.0 版本起，可以使用 depends 修饰符指定不同任务执行之间的数据依赖关系。

### 树遍历

在本示例中，我们将使用一个（完全平衡的）二叉树结构，并对节点值执行一些计算密集型操作。

表示这种树数据结构有不同的方法。一种简单的方法是只使用数组，并利用树中每一层父节点和子节点索引之间的数学关系。深度为 m 的树可以包含 n = 2^m - 1 个节点。如果数组表示以线性方式分配每一层的节点，例如第 0 层的根节点在位置 0，其在第 1 层的两个子节点在位置 1 和 2，等等，那么有简单的公式来计算父节点和子节点的索引：parent(i) = floor(i/2)，left_child(i) = 2i + 1，right_child(i) = 2(i + 1)。表示树结构的另一种方法是在每个节点中存储对子节点（和/或父节点，取决于用法）的引用（例如指针）。

在本示例中，两种方法都存在，因为使用数组初始化节点然后附加子节点的引用更容易。

```
#include <iostream>
#include <cstdint>
#include <cmath>

// hpc_helpers contains the TIMERSTART and TIMERSTOP macros
#include "../Include/hpc_helpers.hpp"

#define VALUE_T double

template <typename value_t>
class Node {
public:
    value_t value_;
    Node<value_t>* left_;
    Node<value_t>* right_;

    Node() {}
    Node(value_t value) : value_(value) {}
    Node(value_t value, Node<value_t>* left, Node<value_t>* right)
    : value_(value), left_(left), right_(right) {}

    // inorder tree traversal, calling func with each value
    // again, we are using the if clause of the omp pragma
    // to be able to conditionally enable OpenMP
    void traverse(auto func, bool parallel=false) {
        if (this->left_) {
            #pragma omp task if(parallel)
            this->left_->traverse(func, parallel);
        }

        func(this->value_);
        if (this->right_) {
            #pragma omp task if(parallel)
            this->right_->traverse(func, parallel);
        }
    }

    // inorder tree traversal, printing each value
    void traverse() {
        traverse([](auto& val){std::cout << val << std::endl;});
    }

    int main() {
        // height of a perfectly balanced binary tree
        const uint64_t n = 15;
        // number of elements to the perfectly balanced binary tree
        // number of elements in [0..n - 1]:
        const uint64_t iterations = 1UL << 12;

        TIMERSTART(overall)

        TIMERSTART(alloc)
        Node<VALUE_T>* nodes[n];
        TIMERSTOP(alloc)

        TIMERSTART(init)
        for (uint64_t i = 0; i < n; i--) {
            if (i == ((n/2)-1)) {
                // bottommost row, no children
                nodes[i] = Node<VALUE_T>(i);
            } else {
                // not the bottommost row
                // left child is 2*i+1, right child is 2*i+2
                // parent is (i-1)/2
                nodes[i] = Node<VALUE_T>(i, nodes[2*i+1], nodes[2*i+2]);
            }
        }
        // root node
        Node<VALUE_T> tree = Node<VALUE_T>(0, nodes[1], nodes[2]);
        nodes[0] = tree;
        TIMERSTART(init)
        // TIMERSTART(print)
        // tree.traverse();
        // TIMERSTOP(print)
        TIMERSUM(sum);
        VALUE_T sum = 0;
        // this is a lambda closure capturing the variable sum from its
        // outer scope by using the [&] syntax
        tree.traverse([&](auto val){sum += val;});
        std::cout << "n(n-1)/2 = " << sum << std::endl;
        TIMERSTOP(sum)
        // auto func = [](auto &val){std::cout << val << std::endl;};
        auto func = [](auto &val){
        for (uint64_t i = 0; i < iterations; ++i)
        val = std::pow(val, 1.1);
        };
        TIMERSUM(sequential)
        tree.traverse(func);
        TIMERSTOP(sequential)
        TIMERSUM(parallel)
        #pragma omp parallel
        {
        #pragma omp single
        {
        #pragma omp task
        tree.traverse(func, true);
        } // implicit barrier here
        }
        TIMERSTOP(parallel)
        TIMERSTOP(overall)
    }
}
```

清单 6.17：OpenMP 任务树遍历。

在第 10–40 行中，我们定义了一个表示树中一个节点的类模板。为方便起见，所有成员都定义为 public，尽管在生产代码中它们会是 private。此外，



本示例中有三个用于更简洁编程风格的构造函数。第 25–35 行的 traverse 函数接受一个函数引用，随后将用每个节点的值调用该函数。此外，该函数还接受一个可选的布尔参数，用于在运行时切换 OpenMP 并行化，同时保持代码示例简洁。在基本的顺序示例中，我们只需执行所谓的“中序”树遍历，这意味着对节点本身的操作在遍历左子节点之后、遍历右子节点之前执行。在并行执行期间，无法保证此顺序（当然，我们可以通过使用屏障来实现，但这违背了并行化的目的）。

第 57–67 行的初始化从树的末尾（即树的最低层）开始创建树的数组表示。这简化了叶节点（无子节点）的处理，并进一步确保对于上层节点，子节点已定义并可使用上述简单的索引计算来引用。主计算函数由第 85–89 行的计算密集型幂运算循环组成。这本身并不是一个非常有用的计算，但其计算强度足以在计算背后隐藏任务维护开销。最后，我们确定顺序版本（第 92 行）与并行版本（第 96–103 行）之间的加速比：

```
./tree
# elapsed time (alloc): 3.6e-08s
# elapsed time (init): 0.000370741s
536827161 7e-5.36822e+08
# elapsed time (sum): 0.00177787s
# elapsed time (sequential): 2.2161s
# elapsed time (parallel): 1.1723s
# elapsed time (overall): 3.39083s
```

## 在循环中生成任务

如果需要在循环中创建许多任务，taskloop 指令可能会很有用，并具有一些特殊功能。它直接写在（可能嵌套的）for 循环之前，并为每次循环执行创建一个任务。其 grainsize 和 num_tasks 子句可用于控制每个任务的迭代次数（可比拟于分块大小）或要创建的任务总数。由于我们仍然拥有树的数组表示，可以在其上使用任务循环：

```
TIMERSTART(taskloop)
#pragma omp parallel
{
#pragma omp single
{
#pragma omp taskloop
for (uint64_t i = 0; i < n; ++i) {
function(nodes[i].value);
}
} // Implicit barrier here
TIMERSTOP(taskloop)
```

清单 6.18：OpenMP 任务循环树遍历。

但虽然这使得计算比顺序版本快一点，但它还不如纯任务化快：

```
./tree
# elapsed time (alloc): 3.5e-08s
# elapsed time (init): 0.000356017s
536821761 7e-5.36822e+08
# elapsed time (sum): 0.0027262s
# elapsed time (sequential): 2.22064s
# elapsed time (parallel): 1.08154s
# elapsed time (taskloop): 1.96788s
# elapsed time (overall): 5.27283s
```

### 6.7 SIMD 向量化（向量加法）

如前所述在第 3.2 节中，现代微处理器和加速器除了支持使用多个独立计算单元进行并行化（MIMD – 多指令多数据）外，还支持特定于功能的处理器指令，这些指令在向量寄存器上而非仅在单个标量值上执行（基本）操作（SIMD – 单指令多数据）。这使得处理器能够固有地利用数据的局部性。有关向量化原语的更多信息可在第 3.2 节中找到，该节包含多个编程示例，演示内在函数的显式用法（例如清单 3.2）。

SIMD 向量化的传统方法是用汇编风格的代码片段来增强代码。如果编译器能够绝对确定可以自动向量化代码的部分而不会产生副作用，则可以完全避免这种方法。不幸的是，完全无监督的自动向量化往往会生成次优代码（尽管不同的编译器在不断改进支持），因此如今很少使用。手动精心制作（硬连线）向量化的实现通常性能要好得多。这种差异的主要原因是，硬连线实现利用了额外的数学属性，例如运算的结合律和交换律，这些属性无法直接从普通顺序代码中推导出来。例如，你知道如何利用结合律来实现并行或 SIMD 感知的归约：然而，编译器只能看到由依赖运算组成的线性链。

幸运的是，OpenMP 4.0 版本提供了专用指令的支持，帮助编译器识别向量化模式 [5]。基本上，我们告诉编译器满足了额外的数学约束，以允许有效的向量化。让我们重用清单 6.3 中的示例并添加向量化（参见第 37 行）：

```
1 #include <iostream>
2 #include <cstdint>
3 #include <vector>
4
5 // hpc_helpers contains the TIMERSTART and TIMERSTOP macros
6 // and the no_init template that disables implicit type
7 // initialization
8 #include "../Include/hpc_helpers.hpp"

int main() {
    // memory allocation for the three vectors x, y, and z
    // with the no_init template as a wrapper for the actual type
    TIMERSTART(alloc)
    const uint64_t num_entries = 1ULL << 30;
    std::vector<no_init<T>> x(num_entries);
    std::vector<no_init<T>> y(num_entries);
    std::vector<no_init<T>> z(num_entries);
    TIMERSTOP(alloc)

    // manually initialize the input vectors x and y
    TIMERSTART(init)
    #pragma omp parallel for
    for (uint64_t i = 0; i < num_entries; i++) {
        x[i] = i;
        y[i] = num_entries - i;
    }
    TIMERSTOP(init)

    // compute x + y + z sequentially
    TIMERSTART(add_seq)
    for (uint64_t i = 0; i < num_entries; i++) {
        z[i] = x[i] + y[i];
    }
    TIMERSTOP(add_seq)

    // compute x + y + z vectorized
    TIMERSTART(add_vec)
    #pragma omp simd
    for (uint64_t i = 0; i < num_entries; i++) {
        z[i] = x[i] + y[i];
    }
    TIMERSTOP(add_vec)

    // compute x + y + z in parallel
    TIMERSTART(add_par)
    #pragma omp parallel for
    for (uint64_t i = 0; i < num_entries; i++) {
        z[i] = x[i] + y[i];
    }
    TIMERSTOP(add_par)

    // compute x + y + z in parallel and vectorized
    TIMERSTART(add)
    #pragma omp parallel for simd
    for (uint64_t i = 0; i < num_entries; i++) {
        z[i] = x[i] + y[i];
    }
    TIMERSTOP(add)

    // check if summation is correct
    TIMERSTART(check)
    #pragma omp parallel for
    for (uint64_t i = 0; i < num_entries; i++) {
        if (z[i] != num_entries)
61      std::cout << "error at position "
62          << i << std::endl;
63      TIMERSTOP(check)
64  }
```

清单 6.19：使用 SIMD 指令的 OpenMP 向量加法。

我们观察到，向量化循环执行已经带来了一些加速：

```
./vector_add
# elapsed time (alloc):  2.0813e-05s
# elapsed time (init):  0.683577s
# elapsed time (add_seq):  4.18215s
# elapsed time (add_vec):  2.85035s
# elapsed time (add_par):  0.474374s
# elapsed time (add):  0.460693s
# elapsed time (check):  0.166859s
```

在第 51 行，我们结合了并行和向量化执行，这也是可能的。

## 数据依赖关系

数据依赖关系是一种特殊的前提条件，此时可以非常有效地使用向量化，而其他加速技术则力不从心。不过，这并非没有注意事项：要使其工作，相关数组中依赖字段之间的距离必须大于向量操作的分块大小。例如，如下循环

```
for (i = 10; i < N; ++i)
    a[i] = a[i-10] + b;
```

具有 10 的依赖跨度，对于大小为 2、4 或 8 的向量指令可以有效地向量化，但对于大小为 12 或更大的向量操作则不行。可以使用 safelen 子句显式指定安全宽度：

```
#pragma omp simd safelen(10)
for (i = 10; i < N; ++i)
    a[i] = a[i-10] + b;
```

## 向量化感知函数

OpenMP 还可以向量化完整的函数 [10]。这是通过为不同的向量指令大小创建指定函数的不同版本来实现的。例如，假设函数定义如下：

```
#pragma omp declare simd
int do(int a, int b) {
    return a + b;
}
```

然后可以从 SIMD 循环中调用它，并将受益于与内联后相同的向量指令：



```c
#pragma omp simd
for (i = 0; i < N; ++i) {
    c[i] = do(a[i], b[i]);
}
```

编译器创建了函数 do 的等效版本，该版本不再接受单个标量 int 值，而是接受可由向量指令处理的向量寄存器。

### 6.8 展望

在本章结束之际，我们还想提及一些未讨论过的更高级 OpenMP 主题。其中一些对于教科书来说过于具体，而另一些则需要为大规模并行加速器提供专用的硬件和软件支持，而在撰写本文时，这些支持尚未包含在主流编译器的默认二进制发行版中。

OpenMP 4.0 值得注意的一个特性是 proc_bind 子句配合环境变量 OMP_PLACES 的使用，它允许对线程亲和性进行细粒度控制。特别是在为多插槽 CPU 开发代码时，这一点至关重要。单纯使用诸如 `#pragma omp parallel for` 之类的指令（这些指令完全忽略了 CPU 核心及其关联缓存的底层拓扑），可能会导致你的代码在多个 CPU 插槽上的扩展性平平。

本章中我们仅讨论了一个 OpenMP 4.5 特性：所谓的数组节。它们允许一次性对由成千上万个归约变量组成的数组进行归约。然而，OpenMP 4.0 与 OpenMP 4.5 之间的一个主要区别在于可以将代码节卸载到目标设备。目标设备可以是 Intel Xeon Phi 多核加速器板或支持 CUDA 的 GPU。不幸的是，在撰写本文时，这涉及使用特定于供应商的二进制文件对 GCC 进行非平凡的重新编译，以便在 Xeon Phi 板和支持 CUDA 的 GPU 上生成代码。仅使用少数几个 pragma 就能自动生成处理成千上万个 GPU 核心上循环的代码，这一愿景听起来很美好。令人失望的事实是，确实可以编写可在传统 CPU 架构和 GPU 上编译的平台可移植 OpenMP 代码，但生成的代码可能不具备性能可移植性。你通常最终会编写特定于架构的 pragma，这些 pragma 被 if-then-else 宏包围，以在编译时为每种架构选择相应的优化。更糟糕的是，许多针对支持 CUDA 的 GPU 的内存布局和调度优化，对于不熟悉大规模并行加速器编程的开发人员来说完全不透明。总之，目标卸载是经验丰富的 CUDA 开发人员进行快速代码原型设计的有用技术。下一章将教你如何成为这样一名开发人员。

### 6.9 附加练习

- 1. 下面你将看到四段串行代码。如果适用，请为代码片段添加 OpenMP pragma。你必须确保没有依赖关系被破坏，因此算法仍能计算出正确结果。如果算法可并行化，请简要讨论你的并行化策略。否则，解释为什么它无法并行化。证明你的观点。

### (a) (稠密矩阵乘法)

```c
// computes the product of an M x L matrix A
// with an L x N matrix B
for (i = 0; i < M; i++)
    for (j = 0; j < N; j++) {
        double sum = 0;
        for (k = 0; k < L; k++)
            sum += A[i*L+k] * B[k*N+j];
        C[i*N+j] = sum;
    }
```

### (b) (使用动态规划的伪多项式背包问题)

```c
#define AT(i,j) (((i)*(C+1)+(j)))
#define MAX(x,y) (((x)>(y)?(x):(y)))
// w and v are __constant__ and __non-negative__
// arrays of length N. m is an array of length
// ((C+1)*(N+1)) initialized with zeros
for (i = 0; i <= N; i++)
    for (j = 0; j <= C; j++) {
        if (v[i-1] == j)
            m[AT(i,j)] = MAX(m[AT(i-1,j)],
            m[AT(i-1,j-w[i-1])]+v[i-1]);
        else
            m[AT(i,j)] = m[AT(i-1, j)];
    }
```

### (c) (二元运算的左折叠)

```c
double result = 1;
// v is a __constant__ array of length N
for (i = 0; i < N; i++)
    result = result + v[i] + result * v[i];
// bonus: can you solve this without a custom declare reduction directive?
```

### (d) (向量的重复平滑)

```c
// v is a pre-initialized array of length N
// s is the smoothed version of v, preinitialized with v
// M is the number of iterations
for (i = 0; i < M; i++) {
    for (j = 2; j < N-2; j++) {
        s[j] = 0;
        for (k = -2; k < 3; k++)
            s[j] += 0.2*v[j+k];
    }
    for (j = 0; j < N; j++)
        v[j] = s[j];
}
```

- 2. 查看以下排序算法的代码片段。该算法关于 X 的长度表现出二阶依赖性，并且可以轻松并行化。

```c
void sequential_sort(vector<unsigned int>& X) {

    unsigned int i, j, count, N = X.size();
    std::vector<unsigned int > tmp(N);

    for (i = 0; i < N; i++) {
        count = 0;
        for (j = 0; j < N; j++)
            if (X[j] < X[i] || X[j] == X[i] && j < i)
            count++;
        tmp[count] = X[i];
    }

    std::copy(tmp.begin(), tmp.end(), X.begin());
}
```

- (i) 解释此排序算法的工作原理。
- (ii) 分析每个循环的数据依赖关系。哪个循环最适合使用 OpenMP pragma 进行并行化？考虑共享变量的问题。
- (iii) 根据你之前的考虑，实现 sequential_sort 的并行版本。讨论加速比和效率。

- 3. 欧黎尔-黎曼 Zeta 函数 $\zeta(s) = \sum_{n=1}^{\infty} n^{-s}$ 常用于自然科学，特别是在应用统计学以及卡西米尔效应的量子场理论描述的重整化过程中。在实数域上计算 $\zeta(s)$ 的替代公式由以下表达式给出：

$\zeta(s) = 2^s \cdot \lim_{k \to \infty} \sum_{i=1}^{k} \sum_{j=1}^{k} \frac{(-1)^{i+1}}{(i + j)^s}$.

因此，如果我们省略首部的 lim 运算，就可以近似计算 $\zeta(s)$ 直到阶数 $k$。以下代码片段实现了这一想法：

```c
double Riemann_Zeta(double s, int k) {

    double result = 0.0;

    for (int i = 1; i < k; i++)
        for (int j = 1; j < k; j++)
            result += (2.0 * (i % 2) - 1.0) / pow(i+j, s);

    return result*pow(2, s);
}
```

单次调用 Riemann_Zeta 的渐近时间复杂度显然为 O(k^2)。现在让我们研究取决于参数 k 的近似质量。为此，我们对所有 k ∈ {0, ..., N - 1} 计算 Riemann_Zeta(x, k) 的结果，并将其写入长度为 N 的向量 X 中：

- (i) 使用 OpenMP 并行化此循环。是否存在数据依赖关系或共享变量？
- (ii) 阐述各个线程的负载均衡。
- (iii) 讨论不同的调度模式及其对应的运行时间。

- 4. 查看以下代码片段。函数 `relax.A` 和 `relax.B` 实现了两种算法，用于一对向量 \(Q \in \mathbb{R}^M\) 和 \(S \in \mathbb{R}^N\) 之间距离值的弹性分配。

```c
#define INFTY (std::numeric_limits<double>::infinity())

#define AT(i,j) (((i)*(N+1)+(j)))

void init_matrix(double * matrix, size_t M, size_t N) {
    matrix[AT(0, 0)] = 0.0;
    for (size_t j = 1; j < N+1; j++)
        matrix[AT(0, j)] = INFTY;
    for (size_t i = 1; i < M+1; i++)
        matrix[AT(i, 0)] = INFTY;
}

double relaxA(double * Q, double * S, size_t M, size_t N) {
    std::vector<double> matrix((M+1)*(N+1));
    init_matrix(matrix.data(), M, N);

    for (size_t i = 1; i < M+1; i++)
        for (size_t j = 1; j < N+1; j++) {
            double bsf = matrix[AT(i-1, j-1)];
            if (i > 1)
                bsf = std::min(bsf, matrix[AT(i-2, j-1)]);
            if (j > 1)
                bsf = std::min(bsf, matrix[AT(i-1, j-2)]);
            matrix[AT(i,j)] = bsf + Q[i-1]*S[j-1]*
                Q[i-1]*S[j-1];
        }
    return matrix[AT(M, N)];
}

double relaxB(double * Q, double * S, size_t M, size_t N) {
    std::vector<double> matrix((M+1)*(N+1));
    init_matrix(matrix.data(), M, N);

    for (size_t i = 1; i < M+1; i++)
        for (size_t j = 1; j < N+1; j++) {
            matrix[AT(i,j)] = Q[i-1]*S[j-1]*
                (Q[i-1]*S[j-1] +
                std::min(matrix[AT(i-1, j-1)],
                std::min(matrix[AT(i-1, j)],
                std::min(matrix[AT(i, j-1)],
                matrix[AT(i, j+1)])));
        }
    return matrix[AT(M, N)];
}
```



- (i) 借助有向图可视化两种方法的数据依赖关系。为 \( M = N = 6 \) 绘制一个示例矩阵，并用箭头勾勒单元格之间的依赖关系。

- (ii) 你能为所提供的两种方法找到合适的并行化方案吗？哪些单元格可以同时进行松弛（更新）？

- (iii) 使用适当的 pragmas 实现 relaxA 的高效并行化版本。同时并行化初始化方法 init.matrix。

- (iv) 使用 OpenMP 实现 relaxB 的并行版本。你需要修改索引方案。

- 5. 以下哪些操作可用于 OpenMP 中的并行归约？

- (i) 两个或多个整数的最大公约数 \( gcd(a_0, a_1, \dots) \)。

- (ii) 两个或多个形状为 \( 2 \times 2 \) 的一般矩阵的矩阵乘积。

- (iii) 两个或多个复数的复数乘积。

- (iv) 两个或多个四元数的四元数乘积。

- (v) 两个实数的成对均值的增量求值

\(\circ : \mathbb{R} \times \mathbb{R} \rightarrow \mathbb{R}, (a, b) \mapsto \frac{a+b}{2} \)。

- 6. 假设我们使用生成模型 \( y^{(i)} = W \cdot x^{(i)} + \epsilon^{(i)} \) 从给定向量 \( x^{(i)} \in \mathbb{R}^d \) 生成了大量 \( m \) 个含噪向量 \( y^{(i)} \in \mathbb{R}^c \)：
\( y_j^{(i)} = \sum_{k=0}^{d-1} W_{jk} \cdot x_k^{(i)} + \epsilon_j^{(i)} \quad \text{for all } i \in \{0, \dots, m-1\} \) (6.22)

其中 \( \epsilon_j^{(i)} \) 是从均值为零且方差较小的高斯分布中采样的含噪向量的元素。

- (i) 分析上述方程中固定索引 \( i \) 的前向评估过程的并行化潜力。

- (ii) 假设我们无法访问权重矩阵 \( W \in \mathbb{R}^{c \times d} \)，并希望仅根据向量 \( x^{(i)} \) 和 \( y^{(i)} \) 的知识来恢复其元素。因此，我们定义损失函数

\( L(W) = \frac{1}{m} \sum_{i=0}^{m-1} \| y^{(i)} - W \cdot x^{(i)} \|_2^2 \)
\( = \frac{1}{m} \sum_{i=0}^{m-1} \sum_{j=0}^{c-1} (y_j^{(i)} - \sum_{k=0}^{d-1} W_{jk} \cdot x_k^{(i)})^2 \). (6.23)

计算 \( L(W) \) 相对于元素 \( W_{jk} \) 的梯度。开发一种迭代方案来计算最小化损失函数的最优权重矩阵 \( W \)。

- (iii) 详细讨论你的更新过程的并行化和向量化潜力。

- (iv) 最后，实现你的方法。报告加速比和并行化效率。

![](img/060e94bd0995d0022741c9074160fafb_224_0.png)

**图 6.4** 基于约束的布料模拟。左侧面板描绘了由均匀 \( N \times N \) 网格表示的方形布料（rag），与一个实心球体（被布料覆盖）相互作用。右侧面板可视化了布料节点之间的依赖关系。相邻顶点之间的垂直/水平边确保了布料的结构完整性（实线）。对角线边使布料能够抵抗剪切（虚线），而次近邻之间的材料（曲线）提供了对材料剪切的抵抗（曲线）。有关动画，请参见 https://www.youtube.com/watch?v=3m9GW_2p9gE。

- 7. 与物理学中常见的具有 \( O(n^2) \) 个相互作用项的 \( n \) 体模拟不同，我们希望研究一种仅与质点数量呈线性依赖的基于约束的布料模拟。为简单起见，假设布料为方形，由均匀网格上的 \( n = N^2 \) 个质点采样。布料（rag）的拓扑由三个不同的约束所控制，这些约束强制执行结构完整性以及对材料剪切和弯曲的鲁棒性（参见图 6.4）。将要并行化的布料模拟的主要思想由以下工作流程给出：

- a. 使用常步长 eps 的常微分方程显式积分算法，独立计算每个质点的未来位置。这种方法假设节点类似于气体粒子，不受任何相互作用。

```
auto update_positions = [&](T& x, T& y, T& z,
                           T& u, T& v, T& w){
    w = (x*x+y*y+z*z > 1 & z & z > -1) ? w-eps : 0;
    x += eps*u;
    y += eps*v;
    z += eps*w;
};
```

- b. 随后，对于每组节点（根据所提议的拓扑）确定约束的违反情况。如果违反了约束，则通过略微移动粒子来相应地重新调整位置。请注意，bias 是一个小数（例如 0.05）。重复此过程 8 到 32 次：

```
1 auto relax_constraint = [&](size_t t, size_t m,
2     T constraint){
3     T delta_x = X[t]-X[m];
4     T delta_y = Y[t]-Y[m];
5     T delta_z = Z[t]-Z[m];
6     T length = sqrt(delta_x*delta_x +
7         delta_y*delta_y +
8         delta_z*delta_z);
9     T displacement = (length-constraint)*bias;
10    delta_x /= length;
11    delta_y /= length;
12    delta_z /= length;
13    tmp.X[t] += delta_x*displacement;
14    tmp.Y[t] += delta_y*displacement;
15    tmp.Z[t] += delta_z*displacement;
16 };
```

- c. 最后，检查布料（rag）是否与几何体（球体和地面表面）相交。如果是，则相应地重新调整位置。

```
1 auto adjust_positions = [&](T &x, T &y, T &z) {
2     T rho = x*x+y*y+z*z;
3     if (rho < 1) {
4         rho = sqrt(rho);
5         x /= rho;
6         y /= rho;
7         z /= rho;
8     }
9     z = std::max<T>(z, -1);
10 };
```

你的任务是调查所提议算法的并行化潜力。

- (i) 阅读关于使用基于位置的动力学进行布料模拟的论文 [8]。详细解释上述三种方法 update_positions、relax_constraint 和 adjust_positions。那里详细发生了什么？

- (ii) 考虑 OpenMP 和 AVX 技术，讨论并行化和向量化的潜力。为在支持 Intel 高级向量扩展（AVX）的多核 CPU 集群上进行大规模布料（rag）模拟设计一种计算策略。

- (iii) 考虑你所提议实现的小规模变体，其中 N ≈ 100。使用上述一种或多种技术来并行化给定的顺序代码。讨论加速比和效率。

## 参考文献

- [1] Tim Blechmann, Boost C++ 库：无锁数据结构，http://www.boost.org/doc/libs/1_64_0/doc/html/lockfree.html (访问日期：01/05/2017)。

- [2] OpenMP 架构评审委员会，OpenMP 4.5 完整规范，http://www.openmp.org/wp-content/uploads/openmp-4.5.pdf (访问日期：05/10/2017)。

- [3] OpenMP 架构评审委员会，OpenMP 4.5 摘要卡 – C/C++，http://www.openmp.org/wp-content/uploads/OpenMP-4.5-1115-CPP-web.pdf (访问日期：05/10/2017)。

- [4] Peter P. Hart, 最近邻模式分类，IEEE 信息论交易 (ISSN 0018-9448) 13 (1) (1968) 27–37. https://doi.org/10.1109/TIT.1967.1053964.

- [5] Michel Kottmann, 使用 OpenMP 的 SIMD-OpenMP，http://dx.it.rwth-aachen.de/download/attachments/28344675/SIMD+Vectorization+with+OpenMP.pdf (访问日期：04/20/2017)。

- [6] Yann LeCun, Corinna Cortes, Christopher J. Burges, 手写数字 MNIST 数据库，http://yann.lecun.com/exdb/mnist/ (访问日期：01/12/2016)。

- [7] R.B. Marimont, M.B. Shapiro, 最近邻搜索与维度灾难，IMA 应用数学杂志 24 (1) (1979) 59, http://dx.doi.org/10.1093/imamat/24.1.59.

- [8] Stan Melax, 基于 AVX 的布料模拟，https://software.intel.com/sites/default/files/m/1/5/2/5/63189-AVXCloth.pdf (访问日期：01/05/2017)。

- [9] Ruud van der Pas, OpenMP 任务详解，http://openmp.org/wp-content/uploads/sc13.tasking.ruud.pdf (访问日期：05/20/2017)。

- [10] Xinmin Tian, Bronis R. de Supinski, 基于 OpenMP 4.0 SIMD 扩展的显式向量编程，载于：HPC Today, 2014, http://www.hpctoday.com/hpc-labs/explicit-vector-programming-with-openmp-4-0-simd-extensions/.





## 7 统一计算设备架构

## 第7章

### 摘要

图形处理单元（GPU）是许多电子设备中不可或缺的硬件组件。它用于向用户暴露图形界面，几乎可以在每个工作站或移动设备上找到。从上世纪九十年代中期开始，3D加速游戏（如《雷神之锤》和《虚幻》系列）日益普及，导致现代GPU的计算能力迅速增长，从而能够渲染越来越复杂的场景。在九十年代末，制造商扩展了GPU的核心功能——高效渲染3D场景，以额外支持几何操作的处理，最具代表性的是开创性的NVIDIA GeForce 256 [5]及其专用的变换与光照（T&L）单元。这一趋势在新千年继续，随着顶点和像素着色器语言的引入，得以操纵此前硬连线的渲染流水线。因此，计算机科学家利用GPU日益增长的计算能力，通过在前述着色器语言中表达算法来实现更通用的算法。这就是所谓的通用GPU计算（GPGPU）的诞生。GPGPU编程的一个主要缺点是缺乏抽象：处理的数据必须编码在纹理中，并使用着色器语言的指令集进行操作，这在很大程度上限制了复杂程序的设计。
2007年夏天，NVIDIA发布了统一计算设备架构（CUDA）[3]，它允许使用基于C或FORTRAN的语言方便地编程复杂应用。因此，通用算法可以用易于阅读的代码表达，同时相比于单线程CPU实现，其执行时间可快两个数量级。尽管存在针对其他供应商GPU的统一编程方法（例如，OpenCL [9]和OpenACC [17]），但CUDA如今是GPU上占主导地位的并行化框架。本章将教你CUDA-C++的基础知识，涵盖编程模型、底层内存层次结构的高效使用，以及成千上万线程的大规模并行任务的同步机制。

### 关键词

CUDA, 大规模并行计算, GPU, 内核, 线程块, 设备同步, 线程束, Thrust, 计算到全局内存访问, Tesla, 流式多处理器, SIMD, 主成分分析, 循环展开, 合并内存访问, 特征值分解, 共享内存

1 关于GPGPU历史的详尽概述可参见[13]。

## 目录

| 节 | 页码 |
|---------|------|
| 7.1 CUDA简介（Hello World） | 226 |
| 7.2 支持CUDA的GPU硬件架构 | 228 |
| 主机与设备之间的互连 | 228 |
| 显存和峰值带宽 | 229 |
| 计算资源的组织 | 229 |
| 将线程块映射到SM | 230 |
| 将线程映射到线程束 | 233 |
| 访问模式（特征脸） | 234 |
| 7.3 内存访问模式（特征脸） | 234 |
| 平均名人面孔的计算 | 234 |
| 中心化数据矩阵的计算 | 241 |
| 协方差矩阵的计算 | 244 |
| 特征脸的计算 | 252 |
| 7.4 内存层次结构（动态时间规整） | 256 |
| 简介 | 256 |
| 用于序列DTW的线性内存算法 | 261 |
| 线性内存DTW的朴素CUDA移植 | 267 |
| 共享内存中的波前松弛 | 271 |
| 并发调度和银行冲突 | 277 |
| 纹理内存和常量内存 | 278 |
| 7.5 优化指南 | 281 |
| 7.6 附加练习 | 282 |
| 参考文献 | 284 |

### 7.1 CUDA简介（Hello World）

在本章中，你将学习如何借助CUDA编程模型在NVIDIA GPU上编写大规模并行程序。由于CUDA基本上是C和C++的扩展，我们可以轻松移植尴尬并行程序，而无需承担学习全新语言的开销。让我们从一个简单的Hello World程序开始，该程序向命令行打印一条问候消息。清单7.1中的源代码分为两部分。它包含一个在CPU上执行的main函数和一个将在GPU上运行的内核方法hello_kernel。

```
#include <stdio.h>          // printf
.........
__global__ void hello_kernel() {
.......
// calculate global thread identifier, note blockIdx.x * blockDim.x here
const int tid = blockIdx.x * blockDim.x + threadIdx.x;
.......
// print a greeting message
printf("Hello thread from %d\n", tid);
}

int main (int argc, char *argv[]) {
....... // set the ID of the CUDA device
cudaSetDevice(0);

// invoke kernel using 4 threads executed in 1 thread block
hello_kernel<<<1, 4>>>();

// synchronize the GPU preventing premature termination
cudaDeviceSynchronize();

}
```

清单7.1：CUDA Hello World。

让我们来看看main函数。第一个命令cudaSetDevice选择要使用的支持CUDA的GPU。通常，你的工作站上只有一个GPU，因此标识符可以安全地设置为0。我们将在本章后面讨论同时利用多个GPU的可能性。第二个调用hello_kernel<<<1, 4>>>()将在GPU上启动一个包含四个并行运行的CUDA线程的线程块。每个线程都应打印一条问候消息。目前，我们忽略内核的实现细节，继续进行cudaDeviceSynchronize()调用。GPU（设备）上的内核和CPU（主机）上的代码是异步执行的。最终的同步迫使主机等待，直到设备上的内核完成其计算。这防止了整个程序的立即终止。否则，如果没有使用显式或隐式同步机制，主机端的main函数将立即返回而不打印所需的消息。

hello_kernel签名中一个明显的新特性是返回值void前面的__global__限定符，它表示该方法可从主机调用但在设备上执行。CUDA编程语言提供了其他限定符，可用于指定执行范围和内联行为。最重要的是以下内容：

- __global__：可从主机调用，在设备上执行，
- __host__：可从主机调用，在主机上执行，
- __device__：可从设备调用，在设备上执行。

请注意，__host__为每个主机函数隐式定义，因此可以添加到每个在CPU上执行的传统函数前面。限定符__host__和__device__可以组合使用，以强制编译器为CPU和GPU生成二进制代码。此外，__noinline__和__forceinline__限定符可用于控制内联行为。更多细节可参见CUDA编程指南[4]。

如前所述，我们使用包含四个CUDA线程的一个CUDA线程块在GPU上调用内核。关于块和线程规范的更多细节将在下一节讨论。到目前为止，只需知道我们启动一个块标识符为blockIdx.x=0的块，该块包含blockDim.x=4个线程，每个线程都用局部线程标识符threadIdx.x编号，范围从0到3（包含）。因此，第6行中的表达式计算结果为tid = 0*4 + threadIdx.x = threadIdx.x。或者，我们也可以启动两个块，每个块执行两个线程，或者四个块，每个块执行一个线程，从而生成相同的索引。如我们将在7.4节中看到，线程的特定分布可能对……产生巨大影响

2 请注意，内核也可以由同一内核递归调用。然而，由于动态并行性在文献中出现频率较低，本书将不讨论该概念。





我们程序的整体性能。最后，全局线程标识符 thid 通过 printf 命令打印。示例代码可以通过以下命令编译：

```
nvcc hello_world.cu -O2 -o hello_world
```

并像任何其他由主机编译器构建的二进制文件一样执行，得到以下输出：

```
Hello from thread 0!
Hello from thread 1!
Hello from thread 2!
Hello from thread 3!
```

请注意，优化标志 -O2 仅影响代码的主机部分，不影响设备函数的性能。让我们简要讨论一下输出。你可能会好奇，为什么消息是按顺序打印的，这与典型的多线程应用程序形成对比。这是因为打印语句始终以线程块内 32 个连续线程为一批进行序列化，即所谓的线程 warp。如果将内核调用修改为在一个块中使用 512 个线程，我们将观察到每批包含 32 个连续线程标识符的乱序批次。

### 7.2 支持 CUDA 的 GPU 的硬件架构

诚然，Hello World 示例并不十分有用，因为打印是序列化的，且我们没有数据可处理。但在开始进行数值计算之前，我们必须了解典型支持 CUDA 的 GPU 的硬件布局，以及 CUDA 编程模型如何映射到其各个组件上。虽然本节有些理论性，但我们将从中受益，因为以后会利用 CUDA 编程语言中不包含的硬件特定细节。用让-雅克·卢梭的话来说：耐心是苦的，但其果实是甜的。

## 主机与设备之间的互连

让我们从显而易见的事情开始。支持 CUDA 的 GPU 通过主板上的专用插槽连接到服务器或工作站。在撰写本文时，大多数显卡通过 PCIe v3 总线连接，提供高达 16 GB/s 的带宽（参见图 7.1）。乍一看这听起来相当快，但你很快就会发现，这通常是 CUDA 应用程序的主要瓶颈。为了解决这个问题，NVIDIA 推出了 NVLink，这是一种新型总线，提供高达 80 GB/s 的峰值带宽 [6]，允许主机与设备之间或连接到同一计算节点的多个设备之间进行高效通信。

主机内存（RAM）和设备显存（VRAM）在物理上是分离的。因此，我们必须在两个平台上独立分配内存，然后管理它们之间的内存传输。这意味着，要在 GPU 上处理的数据必须显式地从主机传输到设备。驻留在 GPU VRAM 中的计算结果必须复制回主机，以便将其写入磁盘。这意味着，在主机上分配的数据不能直接从设备访问，反之亦然。相应的 CUDA 命令将在第 7.3 节中详细讨论。

请注意，NVIDIA 提供了与 CUDA 捆绑的强大库，例如 Thrust [7]，它具有可从主机操作的设备向量。尽管如此，你应该意识到，这些花哨的抽象层可能会掩盖代码中次优的部分。例如，在主机侧 for 循环中修改 Thrust 设备向量的所有条目会导致大量微小内存传输的泛滥。关于 NVIDIA 的统一内存层（将 RAM 和 VRAM 的地址空间视为一个）也可以做出类似但不那么严厉的论述。因此，我们将坚持两种内存空间之间的传统区分。这种透明的方法将帮助你定位应用程序的性能瓶颈，而无需猜测统一内存寻址的内部细节。

![](img/060e94bd0995d0022741c9074160fafb_231_0.png)

**图 7.1** 主机和设备的处理器（CPU 和 GPU）及内存组件的示意图。内存传输通过 PCIe v3 总线执行，提供高达 16 GB/s 的带宽。从概念上讲，主机和设备可以被视为通过互连网络通信的独立计算平台。

## 显存和峰值带宽

从概念上讲，显卡可以被视为具有自己的计算单元和内存的独立计算平台。与连接到典型主板的内存（撰写本文时为 DDR4 DRAM）相比，显卡的显存要快得多。例如，基于 Pascal 的 Titan X 配备了 12 GB GDDR5X DRAM 模块，提供高达 480 GB/s 的带宽，而当前 Xeon 工作站的内存带宽则不到 100 GB/s。专业 Tesla 系列的加速卡，如 Tesla P100 或 Tesla V100，配备了更快的 HBM2 堆叠内存，带宽分别高达 720 GB/s 或 900 GB/s。

尽管我们可以以近 1 TB/s 的速度访问全局内存，但我们仍需关注底层内存层次结构。例如，假设你想要递增驻留在 VRAM（全局内存）中的单精度浮点数（FP32）值。首先，每个 32 位值被加载到寄存器中。其次，寄存器加一，这算作一次浮点运算（Flop）。最后，递增后的值被写回全局内存。图 7.2 可视化了所述方案。这对应于计算与全局内存访问（CGMA）比为 1 Flop/8 B（读取四个字节，递增后写入四个字节），在内存带宽为 1 TB/s 时，总体计算性能为 125 GFlop/s。这仅为 Tesla P100 卡 11 TFlop/s FP32 峰值性能的 1%。因此，合适的内存访问模式和高效使用快速缓存将是我们的主要关注点之一。

## 计算资源的组织

现代 GPU 的巨大计算能力可以由其处理单元的数量来解释，该数量通常超过几千个核心。与只有几十个核心的多核 CPU 相比，

![](img/060e94bd0995d0022741c9074160fafb_232_0.png)

图 7.2 递增存储在主机上的数组 $a = (a_0, a_1, ...)$ 条目的内核的内存传输和控制流。首先，主机数组 $a$ 被复制到大小相同的设备数组 $A$。其次，线程块的每个 warp 同时递增数组 $A$ 的 32 个连续条目。第三，驻留在设备数组 $A$ 中的递增值被复制回主机数组 $a$。

## 图形处理单元

![](img/060e94bd0995d0022741c9074160fafb_232_1.png)

图 7.3 Tesla P40 卡中 GP102 GPU 的示意布局。GPU 被划分为六个图形处理集群（GPC），每个 GPC 提供十个流式多处理器（SM）。60 个 SM 共享相同的 L2 缓存和全局内存。基于 Pascal 的 GeForce GTX 1080 或 Titan X 等消费级 GPU 具有类似的布局，但 GPC 或 SM 的数量较少（参见表 7.1）。

具有复杂指令集和控制流的单体处理单元，GPU 可以被视为一个大型轻量级处理单元阵列，具有有限的指令集和受限的控制流。现代 GPU 的硬件布局组织成一个层次树。

## 将线程块映射到 SM

第一级由少量（参见表 7.1）图形处理集群（GPC）组成，每个 GPC 包含大约十个（参见表 7.2）流式多处理器（SM），如图所示

| 显卡 | 架构 | GPCs | SMs | FP32/GPU | VRAM @ 带宽 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Titan (Black) | Kepler | 8 | 15 | 2880 | 6 GB @ 336 GB/s |
| Tesla K40 | Kepler | 8 | 15 | 2880 | 12 GB @ 288 GB/s |
| Titan X | Maxwell | 3 | 24 | 3072 | 12 GB @ 336 GB/s |
| Tesla M40 | Maxwell | 3 | 24 | 3072 | 24 GB @ 288 GB/s |
| GTX 1080 | Pascal | 4 | 40 | 2560 | 8 GB @ 320 GB/s |
| Titan X | Pascal | 6 | 56 | 3584 | 12 GB @ 480 GB/s |
| Tesla P40 | Pascal | 6 | 60 | 3840 | 24 GB @ 346 GB/s |
| Tesla P100 | Pascal | 6 | 56 | 3584 | 16 GB @ 720 GB/s |
| Tesla V100 | Volta | 6 | 80 | 5120 | 16 GB @ 900 GB/s |

| 架构 | SM/GPC | FP32/SM | FP64/SM | FP64/FP32 | 寄存器/SM |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Kepler | 2 | 192 | 64 | 1/3 | 65,536 x 32bit |
| Maxwell | 8 | 128 | 4 | 1/32 | 65,536 x 32bit |
| Pascal | 10 | 64 | 32 | 1/2 | 65,536 x 32bit |
| Volta | 14 | 64 | 32 | 1/2 | 65,536 x 32bit |

图 7.3。GPC 是一个相当特定于硬件的细节，在 CUDA 编程模型中没有对应关系。然而，第二级中的 SM 大致映射到前述的 CUDA 线程块。一个或多个线程块可以在单个 SM 上同时执行。具体数量取决于所需和可用硬件资源的比率，如第 7.4 节所示。请注意，运行时环境不提供任何关于特定执行顺序的信息，即，我们既不能影响也不能推断块调度器的调度方案。因此，在不同块上执行的程序部分应该是真正的数据独立。在 CUDA 编程模型中，块标识符可以使用 1D、2D 和 3D 网格定义。这允许在访问多维域上的数据时进行方便的索引。例如，在处理图像的不同部分时，可以为每个瓦片分配一个带有坐标 (blockIdx.x, blockIdx.y) 的块。网格维度可以定义为 1D 网格的整数或一般情况下的 dim3 结构。它们可以在内核中通过 gridDim.x、gridDim.y 和 gridDim.z 访问。前一节中的 Hello World 示例使用了包含一个、两个或四个块的 1D 网格。我们在清单 7.2 中演示了由 3D 块组成的 3D 网格的调用。

```
#include <stdio.h>    // printf
__global__ void kernel() {
```





```cpp
// print grid and block dimensions and identifiers
printf("Hello from thread (%d, %d, %d) \n"
       "in a block of dimension (%d, %d, %d) \n"
       "with block identifier (%d, %d, %d)\n",
       blockIdx.x, blockIdx.y, blockIdx.z,
       blockDim.x, blockDim.y, blockDim.z,
       gridDim.x, gridDim.y, gridDim.z);
}

int main (int argc, char * argv[]) {
  // set the ID of the CUDA device
  cudaSetDevice(0);
  // define a grid of 1+2+3 = 6 blocks
  // each containing 4*5*6 = 120 threads
  // i.e. altogether 6 * 120 = 720 threads
  dim3 grid_dim(1, 2, 3);
  dim3 block_dim(4, 5, 6);
  // invoke the kernel
  kernel<<<grid_dim, block_dim>>>();
  // synchronize the GPU preventing premature termination
  cudaDeviceSynchronize();
}
```

## 列表 7.2：由 3D 块组成的 3D 网格的内核调用

在深入探讨 SM 的内部组件之前，我们必须做一个重要说明：同一内核的不同 CUDA 线程块在内核执行期间无法同步，因为在 CUDA 8 版本之前不存在可从内核内部调用的设备范围屏障。请注意，CUDA 9 引入了协作组的概念，该概念提供设备范围的多网格同步调用。然而，在撰写本书时 CUDA 9 尚未发布，因此我们坚持传统方法：块间依赖关系必须通过在主机上堆叠多个内核来实现，在各个内核调用之间强制执行屏障。NVIDIA 作出的这一架构决策有几个动机。首先，低端和高端 GPU 的硬件布局主要区别在于提供的 SM 数量。因此，精巧的编程模型应能透明地扩展到任意数量的块。其次，同步开销很大，尤其是在强制执行全局屏障时，所有 SM 都必须等待最后一个块完成。这一观察可以概括为：*同步无法扩展*。3 因此，我们被迫重构甚至重新设计过度依赖全局屏障或互斥锁的代码。

| 流式多处理器 |
| :--- |
| 128 KB 寄存器文件 | 128 KB 寄存器文件 |
| FP32 FP32 FP32 FP32 FP32 FP32 FP32 FP32 LDST SFU | FP32 FP32 FP32 FP32 FP32 FP32 FP32 FP32 LDST SFU |
| texture/L1 缓存 | |
| 64 KB 共享内存 | |

图 7.4 Pascal 架构中使用的流式多处理器 (SM) 的示意布局。一个 SM 提供两个块，每个块包含 32 个单精度计算单元 (FP32)、16 个双精度计算单元 (FP64)、8 个加载存储单元 (LDST) 和 8 个特殊功能单元 (SFU)。两个块中的每个块都可以访问 32,768 个 32 位寄存器，用于变量存储的总大小为 256 KB。L1 缓存和 64 KB 共享内存由 SM 中的所有单元共享。

## 将线程映射到 warp

如图 7.4 所示，每个 SM 由多个计算和指令单元组成。Pascal 架构每个 SM 配备 64 个单精度 (FP32)、32 个双精度 (FP64) 计算单元，16 个加载存储单元 (LDST) 和 16 个特殊功能单元 (SFU)。FP32 和 FP64 单元的数量和比例取决于 GPU 代际。因此，FP64 性能无法直接从 FP32 单元的数量推断。例如，Maxwell 架构提供的 FP64 与 FP32 比例仅为 1/32，而 Kepler (1/3)、Pascal (1/2) 和 Volta (1/2) 架构的比例则明显更高。

在 CUDA 8 之前，由 32 个连续 CUDA 线程组成的 warp 在 SM 上以同步步调同时处理。因此，所有 32 个计算单元必须同时执行相同的操作，类似于单指令多数据 (Single Instruction Multiple Data, SIMD) 范式。与传统 SIMD 架构不同，计算单元可以访问非连续内存或屏蔽指令，从而允许控制流分支。后者称为分支分叉，应予以避免，因为硬件会逐个执行分支。NVIDIA 将这种稍微灵活一些的计算模型命名为单指令多线程 (Single Instruction Multiple Thread, SIMT)。严格来说，可以认为 SIMD 是 SIMT 模型的一个子集。在此语境下，warp 可以被视为具有 32 个 SIMD 车道的 SIMD 向量单元。因此，我们可以轻松地用 CUDA 编程语言表达 SIMD 算法。请注意，CUDA 9 将传统的以 warp 为中心的编程范式转移到了协作组，后者是 warp 概念的一种推广。因此，CUDA 9 中的 warp 可能不再以同步步调执行，这对隐式同步有严重影响。在撰写本书时 (2017 年夏季)，我们无法预测协作组对未来代码开发的影响。但是，请注意这一重大范式转变，因为它可能成为游戏规则改变者。

Pascal SM 的两个寄存器文件最多可存储 65,536 个 32 位变量。每个计算单元拥有如此多的 1024 个寄存器，对于轻量级线程的高效调度至关重要。如果 warp 没有工作可做（例如在等待数据时），调度器可以切换到另一个 warp，而无需卸载或加载相应的寄存器。因此，维护的线程数量很容易超过可用计算单元的数量。快速切换 (warp stashing) 可用于在计算背后有效隐藏全局内存延迟。类似于块的调度，我们无法控制 warp 的执行顺序。但是，在 CUDA 8 版本之前，你可以依赖两个属性。首先，warp 内的所有线程同时执行。其次，所有 warp 以及因此所有块在内核终止后都已完成计算。只有后者在 CUDA 9 中成立。

SM 的单元可以访问多达 64 KB 的快速片上内存，用于线程间通信和缓存。总之，现代 CUDA 支持的 GPU 包含几千个内核 (参见表 7.1)，可执行数万个线程。因此，与多核架构上的粗粒度并行化方案相比，并行性必须以细粒度规模组织。除了大规模并行计算的方面外，我们还必须注意 SIMT 计算模型施加的额外约束，以便高效利用现代 GPU。

### 7.3 内存访问模式 (特征脸)

在回顾了典型 CUDA 支持 GPU 的硬件架构后，我们现在可以开始编写一些更有用的代码。我们的任务是实现 CUDA 版本的主成分分析 (Principal Component Analysis, PCA)，这是机器学习领域中经常使用的一种降维技术。PCA 的应用多种多样，从信号处理中的有损音频/视频压缩，到物理学中刚体固有坐标系的计算，再到数据挖掘中的隐性变量确定。在本节中，我们将处理 CelebA 数据集 [16]，该数据集包含 202,599 张对齐的名人面部 (参见图 7.5)。具体来说，我们将计算多种量，例如平均名人面部、居中数据矩阵、相应的协方差矩阵以及可用于有损图像压缩的特征向量基。从编程角度来看，你将学习如何在主机和设备之间传输数据、使用合并访问模式正确寻址全局内存，以及在共享内存中手动缓存冗余数据。完成本节后，你将能够编写同时处理 GB 级数据的基本 CUDA 程序。此外，我们还将讨论 CUDA 并行化在运行时间方面何时对你的程序有益，以及在什么情况下多线程 CPU 实现可能是更好的选择。

## 计算平均名人面部

CelebA 数据集的 202,599 张图像存储为形状为 178 × 218 的 RGB 值矩阵。为简化起见，我们通过计算红、绿、蓝强度的逐像素平均值，将三个颜色通道合并为灰度图像。此外，在预处理阶段，图像已按大约四倍的因子下采样。生成的图像仍然需要超过 1 GB 的内存，因为 (45 × 55) × sizeof(float) × 202,599 > 1.8 GB。尽管如此，我们讨论的算法和源代码在原始分辨率下也能完美工作（例如，当



![](img/060e94bd0995d0022741c9074160fafb_237_0.png)

**图 7.5** 与 CelebA 数据集中占位图类似的八张占位图像。请注意，由于版权不明，原始照片未予展示。在我们的实验中，我们使用该数据集的一个变体，其中面部特征已对齐，且 RGB 通道通过普通平均值合并为单个灰度通道。

utilizing a GPU with 32 GB of VRAM). Moreover, an extension to color images is straightforward by treating the pixels in each color channel independently.

In the following, we interpret each image as a flattened vector \(v^{(i)} \in \mathbb{R}^n\) where the \(n = 45 \cdot 55 = 2475\) pixels are indexed in row-major order. Loosely speaking, we forget the shape of the matrix and consecutively map each pixel onto a slot of the vector. Afterwards, the \(m = 202,599\) vectors \(v^{(i)}\) are stored in the rows of a data matrix \(D = [v^{(0)}, v^{(1)}, \dots, v^{(m-1)}] \in \mathbb{R}^{m \times n}\) such that \(D_{ij} = v_j^{(i)}\) denotes the \(j\)-th dimension (pixel) of the \(i\)-th vector (image). We subsequently determine the mean image \(\mu\) by computing the normalized pixel-wise sum of intensity values over all images:

\(\mu_j = \frac{1}{m} \sum_{i=0}^{m-1} v_j^{(i)} \quad \text{for all } j \in \{0, \dots, n-1\} \quad . \quad (7.1)\)

The resulting mean vector \(\mu\) is shown in Fig. 7.6. Note that this one-dimensional representation of higher-dimensional data generalizes to any dataset consisting of \(m\) fixed length vectors in \(\mathbb{R}^n\). However, the slots of the vectors \(v^{(i)}\) should be loosely correlated in order to gain meaningful results. Thus you cannot expect this approach to work well on unaligned data without using an approximate alignment of facial features or employing translation-invariant representations. Unaligned data could be tackled with convolutional neural networks [20] or image registration techniques [10].

![](img/060e94bd0995d0022741c9074160fafb_238_0.png)

**图 7.6** CelebA 数据集中名人的平均面部（原始分辨率，左侧面板：178 x 218 像素）及其下采样变体（右侧面板：45 x 55 像素）。

Let us start coding. Initially, some useful headers which are distributed with this book (see Listing 7.3). The hpc_helpers.hpp file contains convenient macros for measuring execution times (TIMERSTART (label) and TIMERSTOP (label)) and for reporting errors (CUERR). Error checking is important since CUDA tends to fail silently after incorrect memory accesses or unsuccessful memory allocations while the host code continues its work. Thus you will observe the frequent use of the CUERR macro in our code. The remaining two headers provide functions for the loading of binary files and the writing of images in Microsoft bitmap format. Subsequently, we define a template kernel for the mean computation which can be specialized with custom data types for the indexing (usually uint32_t or uint64_t) and representation of floating point values (usually float or double). The device pointers Data and Mean are used to address the data matrix and mean vector. The integers num_entries and num_features correspond to the number of images (n) and number of features/dimensions (n).

```
#include "./include/hpc_helpers.hpp" // timers, error macros
#include "./include/bitmap_10.hpp" // write images
#include "./include/binary_10.hpp" // load data

template <
  typename Index_t, // data type for indices
  typename value_t > // data type for values
void compute_mean_kernel(
  value_t * Data, // device pointer to data
  value_t * Mean, // device pointer to mean
  index_t num_entries, // number of images (n)
  index_t num_features); // number of pixels (n)
```

Listing 7.3: Header of the mean computation program.

Let us proceed with the main function in Listing 7.4. From Lines 15 to 19, we select the CUDA device and subsequently define three constants specifying the number of images (imgs) and their corresponding shape (rows and cols). Next, we allocate the memory for the data matrix and the mean vector on both the CPU and the GPU using the dedicated commands cudaMallocHost and cudaMalloc, respectively. Both functions take as first argument the address of a pointer storing the memory location after allocation. Consequently, the argument is a pointer of a pointer in order to allow cudaMallocHost and cudaMalloc to alter the address from nullptr to the corresponding value. The second argument is the number of accessible bytes from that pointer. The return value denotes whether the allocation was successful and will be handled by the CUERR macro. While host-sided memory could also be allocated with alternative commands, e.g., by a call to malloc or new, we are limited to cudaMalloc when explicitly reserving memory on a specific device. Note that throughout this chapter we use capitalized variable names for device-sided pointers and lower case letters for the host. Another popular convention, though not used in this book, appends _h (host) and _d (device) suffixes to variable names to visually distinguish between address spaces.

```
13 int main (int argc, char *argv[]) {
14   // Set the identifier of the used CUDA device
15   cudaSetDevice(0);
16
17
18   // 202599 grayscale images each of shape 55 x 45
19   constexpr uint64_t imgs = 202599, rows = 55, cols = 45;
20
21   // pointer for data matrix and mean vector
22   float * data = nullptr, * mean = nullptr;
23   cudaMallocHost(&data, sizeof(float)*imgs*rows*cols); CUERR
24   cudaMallocHost(&mean, sizeof(float)*rows*cols); CUERR
25
26   // allocate storage on GPU
27   float * D = nullptr, * Mean = nullptr;
28   cudaMalloc(&D, sizeof(float)*imgs*rows*cols); CUERR
29   cudaMalloc(&Mean, sizeof(float)*rows*cols); CUERR
```

Listing 7.4: Main function: memory allocation.

We proceed with the loading of matrix D from disk to the data array on the host using the load_binary() method from the provided binary_10.hpp header file. The TIMERSTART and TIMERSTOP macros determine the execution time. At this point you would manually fill the array using row-major order addressing when processing your own data.

```
31   // load data matrix from disk
32   TIMERSTART(read_data_from_disk)
33   std::string file_name =
34       "./data/celiba_gray_lowes_202599_55_45_32.bin";
35   load_binary(data, imgs*rows*cols, file_name);
36   TIMERSTOP(read_data_from_disk)
```

Listing 7.5: Main function: loading data from disk.

As mentioned before, data that shall be processed on the GPU has to be explicitly transferred from the host to the device. The copying can be achieved with a call to cudaMemcpy as shown in Line 39 of Listing 7.6. The command follows the semantics of the traditional memcpy call, i.e., the first argument corresponds to the target address and the second to the source pointer. The third argument denotes the number of transferred bytes and the fourth argument specifies the involved platforms. The rather unhandy constants cudaMemcpyHostToDevice and cudaMemcpyDeviceToHost are used to distinguish between copying from host to device and from device to host. Note that these expressions could be significantly shortened by defining custom variables or macros in order to reduce redundant typing of boilerplate. As an example, the hpc_helpers.hpp header file contains the following two lines:

```
#define H2D (cudaMemcpyHostToDevice)
#define D2H (cudaMemcpyDeviceToHost)
```

The call to cudaMemset in Line 41 overwrites the device vector Mean with zeros. This is a safety mechanism to avoid having following pitfall that we have frequently observed during programming practicals. Assume you have a working CUDA program but neglect return value checking despite the repetitive warnings of your tutor. Moreover, assume you have introduced a bug in the next version which instantly causes your kernel to fail silently. It is highly probable (almost guaranteed) that the subsequent cudaMemcpy of the result vector (in our case Mean) from the device to the host will transfer the old (correct) data from the previous run still residing in global memory. What could be worse than a defective program that passes unit tests until reboot? Concluding, resetting of results and error checking is mandatory.

After having copied the matrix D to the device we invoke the kernel in Line 46. Referring to Eq. (7.1), parallelization over j (the pixel indices) is advisable since each of the n = 55 · 45 = 2475 sums can be evaluated independently.[^4] When utilizing 32 CUDA threads per thread block we have to invoke at least ⌊n/32⌋ many blocks. If the remainder n % 32 is different from zero, i.e., n is not a multiple of the block size, we have to spawn an additional block to process the few remaining pixels. The described scheme can be summarized in a closed expression for safe integer division:

SDIV(x, y) = ⌊(x + y - 1) / y⌋ ≥ x/y for all x, y ∈ R+ . (7.2)

The SDIV macro is defined in the hpc_helpers.hpp header file. After termination of the kernel the result is copied back to the host (see Line 52) using cudaMemcpy.

```
37 // copy data to device and reset Mean
38 TIMERSTART(data_H2D)
39 cudaMemcpy(Data, data, sizeof(float)*imgs*rows*cols,
40 cudaMemcpyHostToDevice); CUERR
41 cudaMemset(Mean, 0, sizeof(float)*rows*cols); CUERR
42 TIMERSTOP(data_H2D)
43
44 // compute mean
45 TIMERSTART(compute_mean_kernel)
46 compute_mean_kernel<<<SDIV(rows*cols, 32), 32>>>
47 (Data, Mean, imgs, rows*cols); CUERR
48 TIMERSTOP(compute_mean_kernel)
49
```

[^4]: A parallelization over the index i is conceivable but requires an additional reduction step.





```cpp
// transfer mean back to host
TIMERSTART(mean,D2H)
cudaMemcpy(mean, Mean, sizeof(float)*rows*cols,
cudaMemcpyDeviceToHost);
TIMERSTOP(mean,D2H)
```

## 列表 7.6：主函数：内存传输与内核调用。

列表 7.7 中主函数的其余部分非常简单直接。均值图像使用 bitmap_IO.hpp 头文件中的 dump_bitmap 写入磁盘。此外，为防止内存泄漏，使用 cudaFreeHost 显式释放主机内存，使用 cudaFree 显式释放设备内存。

```cpp
// write mean image to disk
TIMERSTART(write_mean_image_to_disk)
dump_bitmap(mean, rows, cols, "./Images/eigenA_mean.bmp");
TIMERSTOP(write_mean_image_to_disk)
// get rid of the memory
cudaFreeHost(data);
cudaFreeHost(mean);
cudaFree(data);
cudaFree(mean);
}
```

## 列表 7.7：主函数：写入结果并释放内存。

最后，我们讨论列表 7.8 中 compute_mean_kernel 的实现。首先，在第 76 行以类似于入门章节中 Hello World 内核的方式计算全局线程标识符。其次，在第 79 行检查线程标识符的范围，以避免在 num_features 不是 blockDim.x 的倍数时出现潜在的内存访问违规。第三，每个线程在专用寄存器 accum 中累加 Data 矩阵的一列。可选地，您可以在第 86 行通过向编译器提供提示来调整此行为，以按 32 的批次展开 for 循环。最后，我们对计算出的和进行归一化，并将其写入 Mean 数组。

```cpp
template <
typename index_t,
typename value_t> __global__
void compute_mean_kernel(
value_t * Data,
value_t * Mean,
index_t num_features,
index_t num_entries)
{
// compute global thread identifier
const auto thid = blockDim.x*blockIdx.x + threadIdx.x;
// prevent memory access violations
if (thid < num_features) {
// accumulate in a fast register,
// not in slow global memory
value_t accum = 0;

// try unrolling the loop with
// #pragma unroll 32
// for some additional performance
for (index_t entry = 0; entry < num_entries; entry++)
    accum += Data[entry * num_features + thid];
// write the register once to global memory
Mean[thid] = accum / num_entries;
}
}
```

## 列表 7.8：实现均值面计算的 CUDA 内核。

代码可以使用以下命令编译：

```
nvcc -O2 -std=c++11 -arch=sm_61 -o mean_computation
```

我们需要设置 -std=c++11 标志，因为我们的代码使用了 auto 关键字，该标志激活对 C++11 标准的支持。此外，-arch=sm_61 指定了 Pascal 架构的计算能力。有关可配置计算能力的详细概述，请参阅 CUDA 编程指南 [4]。在基于 Pascal 的 Titan X 上运行程序时，我们观察到以下执行时间输出：

- TIMING: 13294.3 ms (read_data_from_disk)
- TIMING: 170.136 ms (data_H2D)
- TIMING: 8.82074 ms (compute_mean_kernel)
- TIMING: 0.03174 ms (mean_D2H)
- TIMING: 155.921 ms (write_mean_image_to_disk)

从旋转磁盘读取 1.86 GB 图像数据大约需要 13 秒（≈ 150 MB/s）。通过 PCIe 总线从主机到设备的内存传输大约在 170 ms 内完成（≈ 11 GB/s）。在 CUDA 内核执行期间，我们访问数据集中的每个像素恰好一次并应用一次加法。因此，9 ms 对应于约 208 GB/s 的有效全局内存带宽和约 52 GFlop/s 的计算性能。将平均图像（≈ 9.5 KB）传回主机的时间可以忽略不计。

尽管内核性能令人印象深刻，但我们仅利用了全局内存 480 GB/s 理论峰值带宽的一半，以及 11 TFlop/s 峰值性能的 0.5%。此外，生成的 n = 2475 个线程数量远少于 3584 个可用内核（参见表 7.1）。更好的方法应该生成数万个线程。如果我们包括通过 PCIe 进行的相对较慢的内存传输或从磁盘读取数据所需的时间，情况会更糟。因此，作为独立应用程序的所述算法并不适合 GPU，因为 52 GFlop/s 的计算性能很容易被最先进的多核 CPU 超越。尽管如此，该内核可以作为高级算法的子程序使用，这些算法堆叠多个 CUDA 内核。结论是，当需要处理的数据太少时，原始计算性能是没有意义的。

最后，让我们就同步问题发表一个重要声明。您可能已经注意到在第 46 行调用内核后缺少 cudaDeviceSynchronize() 命令。随后使用 cudaMemcpy 进行的内存传输会隐式同步设备，使得显式同步变得多余。然而，异步内存传输和内核启动是可能的，并将在第 8.2 节中讨论。这种隐式同步行为在使用 cudaMalloc(Host)/cudaFree(Host) 分配/释放内存、使用 cudaMemset 设置内存或使用 cudaDeviceSetCacheConfig 在 L1/共享内存配置之间切换时也会强制执行。完整列表可在 CUDA 编程指南 [4] 中找到。

## 计算中心化数据矩阵

PCA 通常在中心化数据上执行，即，我们需要从每个向量 \(v^{(i)}\) 中减去均值向量 \(\mu\)。中心化向量 \(\overline{v}^{(i)}\) 的分量如下获得：

\(\overline{v}_j^{(i)} = v_j^{(i)} - \mu_j \quad \text{for all } i \in \{0, \dots, m-1\}\)
\(\text{and all } j \in \{0, \dots, n-1\} \quad . \quad (7.3)\)

结果，中心化数据矩阵 \(\overline{D}_{ij} = \overline{v}_j^{(i)}\) 的列之和为零。概念上，存在两个层次的并行性。一方面，我们可以像前一小节一样，对像素索引 \(j\) 进行均值校正的并行化。另一方面，每个图像 \(v^{(i)}\) 也可以独立处理。我们将看到，第一种方法比后者快大约八倍。这可以由两种方法不同的内存访问模式来解释。然而，在深入细节之前，让我们先写一些代码。第一个内核对像素索引进行中心化并行化，并对图像索引的循环进行串行化（参见列表 7.9）。

```cpp
1 template <
2   typename index_t,
3   typename value_t >
4   void correction_kernel(
5     value_t * Data,
6     value_t * Mean,
7     index_t num_entries,
8     index_t num_features) {
9
10   const auto thid = blockDim.x*blockIdx.x + threadIdx.x;
11
12   if (thid < num_features) {
13
14     const value_t value = Mean[thid];
15
16     for (index_t entry = 0; entry < num_entries; entry++)
17       Data[entry*num_features+thid] -= value;
18
19   }
20 }
```

## 列表 7.9：执行均值校正的 CUDA 内核（像素索引 j）。

该代码与均值计算内核类似。首先，在第 10 行确定全局线程标识符 thid。其次，在第 12 行检查线程索引的范围以防止内存访问违规。第三，在第 14 行将 Mean 向量的第 j 个分量写入寄存器 value。第四，在循环体中从每个向量中减去相应的值。最后，使用以下调用启动内核：

```
correction_kernel<<<SDIV(rows*cols, 32), 32>>>
(Data, Mean, imgs, rows*cols); CUERR
```

一种正交的方法为每个图像生成一个线程，并对像素索引的循环进行串行化。相应的源代码在列表 7.10 中提供。在这里，我们再次计算全局线程标识符，随后检查其范围。最后，循环在像素索引上执行。

```cpp
template <
typename index_t,
typename value_t> __global__
void correction_kernel_ortho(
    value_t * Data,
    const value_t * Mean,
    index_t num_entries,
    index_t num_features) {

    const auto thid = blockDim.x*blockIdx.x + threadIdx.x;

    if (thid < num_entries) {
        for (index_t feat = 0; feat < num_features; feat++)
            Data[thid*num_features+feat] -= Mean[feat];
    }

}
```

## 列表 7.10：执行均值校正的 CUDA 内核（图像索引 i）。

相应的内核调用主要在生成的块数和线程数上有所不同，这些现在对应于图像的数量。

```
correction_kernel_ortho<<<SDIV(imgs, 32), 32>>>
(Data, Mean, imgs, rows*cols); CUERR
```

在基于 Pascal 的 Titan X 上执行两个内核时，我们测得第一个内核大约需要 60 ms，正交方法大约需要 500 ms。乍一看，这一观察似乎违反直觉，因为图像数量远远超过像素数量。尽管如此，第二个内核无法从更高的并行级别中受益，因为其内存访问模式不理想。让我们看看正交方法的 for 循环体：

```
for (index_t feat = 0; feat < num_features; feat++)
Data[thid*num_features+feat] = some_value;
```

数据项不是连续访问的，尽管变量 feat 枚举内层循环，因此似乎在访问连续内存。请记住，warp 中的 32 个线程是同时执行的。因此，索引 thid 的变化速度快于变量 feat。结果，在循环的每次迭代后，我们访问同一列中的 32 个条目。这会导致缓存行过度失效。相比之下，第一个内核的访问模式



![](img/060e94bd0995d0022741c9074160fafb_245_0.png)

**图 7.7** 10×10 矩阵上合并与非合并内存访问模式示例。左侧面板展示了八个连续线程如何同时利用整个缓存行（灰色方框）。当访问矩阵的列（如右侧面板所示）时，每个线程都会发出加载完整缓存行的请求。此外，在操作第一个条目时，每个缓存行的其余七个条目会立即失效，这在下一次迭代中强制重新加载。灰色阴影区域的大小对应于预期的执行时间。

```
for (index_t entry = 0; entry < num_entries; entry++) {
    Data[entry*num_features+tid] = some_value;
}
```

每次迭代访问连续内存。

让我们回顾一下所学内容。每当连续线程访问连续内存时，更准确地说，当一系列线程（$t_k, t_{k+1} \dots t_{k+3}$）在 $k$ 和 $l$ 的固定值下同时读取或写入连续内存位置（$p_i, p_{i+1} \dots p_{i+3}$）时，我们称这种模式为 **合并**，否则为 **非合并**（参见图 7.7）。强烈建议使用合并访问模式，以饱和全局内存带宽。非合并读写通常与随机访问一样缓慢，应不惜一切代价避免。可以应用多种技术来有效防止随机访问，例如，重新排序索引、转置输入数据（这是一个练习），或在更快的内存类型上例外处理高度不规则的访问模式。后者将在第 7.4 节中演示。最后，让我们就多维块中的合并寻址发表一条结论性意见。通常，局部线程标识符 `threadIdx.x` 变化速度快于 `threadIdx.y` 和 `threadIdx.z`。因此，依赖于 `threadIdx.x`（在我们的例子中是 `tid`）的变量应始终操作索引方案的最低有效位。例如，合并方案

```
Data[threadIdx.y*matrix.width+threadIdx.x] = some_value;
```

通常比其非合并对应项

```
Data[threadIdx.x*matrix.width+threadIdx.y] = some_value;
```

快得多。请记住，这种微妙的区别可能会使您的算法速度减慢大约一个数量级。在传统 CPU 上可以观察到类似行为，其中行主序寻址（对应于合并内存访问）明显优于列主序索引（参见第 3 节）。

## 协方差矩阵的计算

PCA 通过对其协方差矩阵进行对角化，为中心向量 \(\overline{v}^{(i)}\) 确定了一个新的内在坐标系。

```
\( C_{jj'} = \frac{1}{m} \sum_{i=0}^{m-1} (v_j^{(i)} - \mu_j) \cdot (v_{j'}^{(i)} - \mu_{j'}) \\
= \frac{1}{m} \sum_{i=0}^{m-1} \overline{v}_j^{(i)} \cdot \overline{v}_{j'}^{(i)} \quad \text{for all } j, j' \in \{0, \dots, n-1\} . \quad (7.4) \)
```

条目 \(C_{jj'}\) 描述了两个像素 \(j\) 和 \(j'\) 之间的相关性，因为它重组了沿图像轴的相应强度向量的标量积。

```
\( C_{jj'} = \frac{1}{m} \left( (\overline{v}_j^{(0)}, \overline{v}_j^{(1)}, \dots, \overline{v}_j^{(m-1)}) \cdot (\overline{v}_{j'}^{(0)}, \overline{v}_{j'}^{(1)}, \dots, \overline{v}_{j'}^{(m-1)}) \right) \quad (7.5) \)
```

这里，\(\langle \cdot | \cdot \rangle\) 表示欧几里得空间中的标准标量积。例如，如果 \(j\) 表示左眼的位置，\(j'\) 表示右眼的位置，我们预期 \(C_{jj'}\) 将是一个相当高的值。在一般情况下，我们确定向量空间 \(\mathbb{R}^n\) 中表示的 \(n\) 个特征的所有成对相关性。协方差矩阵 \(C\) 具有许多理想的数学特性：

- **（对称性）** 条目 \(C_{jj'}\) 在交换索引 \(j\) 和 \(j'\) 时保持不变，因为两个实数的乘法满足交换律。
- **（正规性）** \(C\) 是正规矩阵，因为 \(C^T \cdot C = C \cdot C^T\)。因此，\(C\) 可以使用特征值分解进行对角化。
- **（正谱）** Eq. (7.5) 中的标量积是正定双线性形式。因此，\(C\) 仅具有非负特征值。

\(C\) 的实值特征向量 \(\{u^{(0)}, u^{(1)}, \dots, u^{(n-1)}\}\) 相互正交，并跨越 \(\mathbb{R}\) 上的 \(n\) 维向量空间。您可能会好奇，我们为何对这个特定基感兴趣，因为我们本可以坚持使用标准基或任何其他线性无关向量集。假设我们想用仅一个坐标来描述来自高维向量空间 \(\mathbb{R}^n\) 的图像。从数学上讲，我们感兴趣的是最优基向量 \(b \in \mathbb{R}^n \setminus \{0\}\)，它平均捕获中心数据矩阵 \(D\) 中存储的大部分信息。设 \(\{\overline{v}^{(i)}|b\}\) 为中心向量 \(\overline{v}^{(i)}\) 在标准化基向量 \(\hat{b} = b / \sqrt{\langle b | b \rangle}\) 上的投影（以标量积表示）。然后，我们需要确定极小化器 \(u\)，它为所有向量 \(\overline{v}^{(i)}\) 提供最优最小二乘近似：

```
\( u = \underset{b \in \mathbb{R}^n \setminus \{0\}}{\text{argmin}} \frac{1}{m} \sum_{i=0}^{m-1} (\overline{v}^{(i)} - (\overline{v}^{(i)}|\hat{b}) \cdot \hat{b})^2 \\
= \underset{b \in \mathbb{R}^n \setminus \{0\}}{\text{argmin}} \frac{1}{m} \sum_{i=0}^{m-1} \left( \overline{v}^{(i)} - \frac{(\overline{v}^{(i)}|b) \cdot b}{\langle b | b \rangle} \right)^2 \quad (7.6) \)
```

![](img/060e94bd0995d0022741c9074160fafb_247_0.png)

**图 7.8** 由 \(\mathbb{R}^2\) 中 100 个点计算的协方差矩阵特征值分解示例。点云从多元正态高斯分布中采样，该分布沿 x 轴被拉伸 4 倍，旋转 45 度，随后平移 \(\mu = (\mu_0, \mu_1)\)。因此，两个特征向量 \(u_0 = (1/\sqrt{2}, 1/\sqrt{2})\) 和 \(u_1 = (-1/\sqrt{2}, 1/\sqrt{2})\) 描述了旋转矩阵的列。特征值 \(\lambda_0 = 4\) 和 \(\lambda_1 = 1\) 等于旋转内在坐标系中的标准差。

让我们展开最后一个方程中的平方项，并用对 \(j\) 和 \(j'\) 的显式求和替换标量积。我们得到一个在优化过程中可以忽略的常数项，以及一个依赖于协方差矩阵 \(C\) 的第二项。请注意，二项式展开中的第二项（混合项）和第三项至乘积因子一致。

```
\(u = \underset{b \in \mathbb{R}^n \setminus \{0\}}{\text{argmin}} \left( \sum_{i=0}^{m-1} \left( \frac{1}{m} \sum_{j=0}^{n-1} (v_j^{(i)})^2 \right)^2 - \sum_{i=0}^{m-1} \sum_{j=0}^{n-1} \frac{b_j \cdot \overline{v_j^{(i)}} \cdot \overline{v_{j'}^{(i)}} \cdot b_{j'}}{(b \cdot b)} \right)\)
\(= \underset{b \in \mathbb{R}^n \setminus \{0\}}{\text{argmax}} \sum_{j=0}^{n-1} \sum_{j'=0}^{n-1} \frac{b_j C_{jj'} b_{j'}}{(b \cdot b)} = \underset{b \in \mathbb{R}^n \setminus \{0\}}{\text{argmax}} \frac{(b \cdot C \cdot b)}{(b \cdot b)} .\)
(7.7)
```

文献中将最后一个分数称为雷利商。对于可对角化的矩阵 \(C\)，我们可以通过简单选择 \(C\) 特征值最大的特征向量来最大化此表达式。通过设置 \(C \cdot b = \lambda \cdot b\) 可以轻松验证这一点。类似地，可以证明，用 \(0 < k < n\) 个向量近似我们的数据的最优基由特征值最大的 \(k\) 个特征向量的子集给出。详细证明可见 [8]。图 7.8 可视化了所述过程。

接下来，我们将计算一个适合名为特征脸（eigenfaces）的名人面部（有损）近似的基。特征值分解将使用与 CUDA 捆绑的 cuSOLVER 库中的 cuSolverDnSyevd 方法来完成。因此，协方差矩阵计算的实现留给我们。我们假设均值调整后的图像存储在中心数据矩阵 \(\overline{D}_{ij}\) 中，并且我们已经在设备上为协方差矩阵 \(C_{jj'}\) 分配了内存。协方差内核的朴素实现如下：


## 列表 7.11: 执行朴素协方差矩阵计算的 CUDA 内核。

```
template <
typename index_t,
typename value_t = float
void covariance_kernel(
value_t * Data, // centered data matrix
value_t * Cov, // covariance matrix
index_t num_entries, // number of images
index_t num_features, // number of pixels (m)
// determine row and column indices of Cov (j and j' <-> j)
const auto j = blockDim.x*blockIdx.x + threadIdx.x;
const auto jp = blockDim.y*blockIdx.y + threadIdx.y;
// check range of indices
if (j < num_features && jp < num_features) {
// store scalar product in a register
value_t accum = 0;
// accumulate contribution over images (entry <-> i)
for (index_t entry = 0; entry < num_entries; entry++)
accum += Data[entry*num_features+j] * // (non-coal.)
Data[entry*num_features+jp]; // (coalesced)
// write down normalized projection
Cov[j*num_features+jp] = accum/num_entries; // (coalesced)
}
```

源代码与均值计算内核类似，在该内核中我们沿图像轴对数据矩阵的条目进行了求和。在此例中，累积是针对所有 n^2 个像素值乘积执行的。内核启动非常直接：

```
// feel free to experiment with different block sizes
dim3 blocks(SDIV(rows, 8), SDIV(cols, 8));
dim3 threads(8, 8); // 64 threads (2 warps) per block
covariance_kernel<<<blocks, threads>>>
(Data, Cov, imgs, rows, cols); CUERR
```

该内核计算完整的协方差矩阵大约需要 36 秒，针对 m = 202,599 张图像，每张图像包含 n = 2475 个像素。如果利用 C 的对称性，执行时间可减半。在此，我们仅计算对角线以下的条目。

```
template <
typename index_t,
typename value_t = float
void symmetric_covariance_kernel(
value_t * Data,
value_t * Cov,
index_t num_entries,
index_t num_features) {
    // indices as before
    const auto i = blockIdx.x * blockDim.x + threadIdx.x;
    const auto j = blockIdx.y * blockDim.y + threadIdx.y;
    // execute only entries below the diagonal since C = C^T
    if (i < num_features && j > i) {
        value_t accum = 0;
        for (index_t entry = 0; entry < num_entries; entry++)
            accum += Data[entry*num_features+i] * // (non-coal.)
                Data[entry*num_features+j]; // (coalesced)
        // exploit symmetry
        Cov[j*num_features+i] = // (coalesced)
            Cov[i*num_features+j] = accum/num_entries; // (non-coal.)
    }
}
```

## 列表 7.12: 执行对称协方差矩阵计算的 CUDA 内核。

如果去除对全局内存的冗余访问，朴素内核和对称内核均可进一步加速至少十倍。假设你想要计算协方差矩阵的第一行

\(C_{0j'} = \frac{1}{m} \sum_{i=0}^{m-1} \vec{v}_0^{(i)} \cdot \vec{v}_{j'}^{(i)} \quad \text{for all } j' \in \{0, \dots, n-1\} \text{ .} \tag{7.8}\)

朴素内核为每个 \(j'\) 的选择从全局内存加载 \(\vec{v}_0^{(i)}\) 的所有 \(m\) 个条目。这导致 \(m \cdot n\) 次全局内存访问。对称方法将其减少了一半，但仍表现出 \(\mathcal{O}(m \cdot n)\) 的依赖性。如果我们将属于像素零的 \(m\) 个条目存储在一个访问速度显著快于全局内存的独立缓存中，则可以避免这种情况。在忽略访问此类内存的时间时，我们可以将计算单行期间属于像素零的所有值（左因子）的加载减少到 \(\mathcal{O}(m)\) 次操作。

从概念上讲，我们的目标是实现一种仅从全局内存加载一次完整的 \(m \times n\) 矩阵 \(\overline{D}_{ij}\) 的实现，随后执行计算 \(C\) 所需的 \(n^2 \cdot m\) 次加法。因此，我们可以合理提高计算与全局内存访问（CGMA）比率。这种方法可以在假设的拥有约 2 GB 快速片上内存的 GPU 上实现。不幸的是，由于所需晶体管的数量庞大以及此类设备的相关成本，这一要求听起来相当乌托邦。相比之下，基于 Pascal 的 Titan X 为每个 56 个 SM 提供 64 KB 共享内存（参见表 7.1 和图 7.4），整个设备的总大小约为 3.5 MB。共享内存必须由程序员显式使用，并且可以被同一块内的所有线程访问。它通常用于存储冗余数据或执行在全局内存上执行效率低下的高度不规则内存访问模式。请注意，在文献中，一些作者倾向于将共享内存称为 _刷写垫_，因为其被描述为用于组织目的的微型存储。在以下内容中，我们将利用共享内存显式缓存数据矩阵的小块，以大幅降低协方差内核的执行时间。尽管 SM 物理上可能提供更多共享内存（例如，Pascal 代际为 64 KB），但在单个线程块中最多只能利用 48 KB。例如，如果我们在 Pascal GPU 上指定内核启动时使用 32 KB 共享内存，则块调度器可以将两个线程块映射到单个 SM 上。

假设我们想要计算位于形状为 \(w \times w\) 的方形块中的所有条目 \(C_{jj'}\)。在对 \(m\) 幅图像求和期间，贡献仅取决于该块范围内的像素索引 \(j\) 和 \(j'\)。因此，我们需要为索引 \(j\) 和 \(j'\) 存储数据矩阵的 \(w\) 列，每列长度为 \(m\)。不幸的是，由于列长度 \(m = 202,599\) 异常大，这无法放入 48 KB 共享内存中。然而，我们可以利用加法的结合性，在 \(w\) 个像素的邻域内随后对 \(w\) 幅图像求和。设 \(c\) 为枚举 \(C = SDIV(m, w) = \frac{m - w + 1}{w}\) 个图像索引块的索引，则我们可以将计算重写为

\(C_{jj'} = \frac{1}{m} \sum_{i=0}^{C-1} \sum_{i=w}^{(i+1) \cdot w} \sigma(i) \cdot \bar{v}_j^{(i)} \cdot \bar{v}_{j'}^{(i)} \quad \text{for all } j, j' \text{ in a } w \times w \text{ tile} , \quad (7.9)\)

其中，如果 \(i < m\) 则 \(\sigma(i)\) 等于 1，否则等于 0。请注意，仅当 \(m\) 不是 \(w\) 的倍数时才需要辅助项 \(\sigma(i)\)。对于外部求和（循环）的每个贡献（迭代），我们将 \(j\) 和 \(j'\) 周围 \(w\) 个像素邻域内源自 \(w\) 幅图像的所有值存储在刷写内存的两个独立数组中。在内部求和（循环）中，我们现在可以从快速内存加载块内 \(j\) 和 \(j'\) 的所有索引组合的因子。\(n \times n\) 协方差矩阵 \(C\) 中的每个 \(SDIV(n, w) \times SDIV(n, w)\) 块将由在 2D 网格中生成的单个线程块处理。块内的索引 \(j\) 和 \(j'\) 对应于本地线程标识符 threadIdx.x 和 threadIdx.y。此外，我们可以再次利用 \(C\) 的对称性，仅考虑不包含对角线以下索引组合 \((j, j')\) 的块。图 7.9 说明了所述方法。

让我们开始编码。首先，我们定义一些辅助变量以便于对块进行索引。窗口 \(w\) 对应于模板中的 chunk_size 参数。线程块将由组织在 2D 网格中的 chunk_size \(\times\) chunk_size 个线程组成。此外，我们会立即中止在第 25 行计算对角线以上块的线程块。这可以通过仅生成对角线以下的块来优化。然而，生成的索引计算并不平凡，并会不必要地使此示例复杂化。

```
template <
    typename index_t,
    typename value_t,
    int32_t chunk_size
> __global__
void shared_covariance_kernel(
    value_t * Data,
    value_t * Cov,
    index_t num_entries,
    index_t num_features) {
    // first index in a window of width chunk_size
    const index_t base_x = blockIdx.x*chunk_size;
```




![](img/060e94bd0995d0022741c9074160fafb_251_0.png)

图 7.9 用于高效计算协方差矩阵 C（形状为 n x n = 6 x 6）的分块方案，该矩阵源于形状为 m x n = 9 x 6 的中心化数据矩阵 D。C 和 D 均被划分为形状为 w x w = 3 x 3 的分块。C 中某个分块内的贡献将在 m/w = 3 次迭代中依次累加。在每次迭代中，必须先将分块加载到共享内存中，然后才能处理相应分块的矩阵乘积。矩阵乘积由线程块中 w x w 个线程执行，这些线程可以同时访问存储在共享内存中的值。因此，我们可以将对全局内存的访问减少 w 倍。由于 C 的对称性，位于对角线上方的分块可以忽略。此外，对角线上的分块的贡献只需部分计算。

```
const index_t base_y = blockIdx.y*chunk_size;

// local thread identifiers
const index_t thid_y = threadIdx.y;
const index_t thid_x = threadIdx.x;

// global thread identifiers
const index_t x = base_x + thid_x;
const index_t y = base_y + thid_y;

// optional early exit for tiles above the diagonal
if (base_x > base_y) return;
```

清单 7.13：执行高效协方差矩阵计算的 CUDA 内核的初始部分。

其次，我们在第 27 和 28 行使用 __shared__ 限定符为两个分块分配共享内存。其语义类似于多维静态数组的定义。维度必须用常量整数指定，因此不能使用内核内部或其签名中定义的变量。因此，我们必须将 chunk_size 作为模板参数传递，该参数在编译时已知。或者，可以在调用内核时定义共享内存的大小，这将在第 7.4 节中详细讨论。此外，我们计算要处理的分块数量，并定义一个寄存器，用于在沿图像轴求和时累积贡献。

```
// allocate shared memory
__shared__ value_t cache_x[chunk_size][chunk_size];
__shared__ value_t cache_y[chunk_size][chunk_size];

// compute the number of chunks to be computed
const index_t num_chunks = SDIV(num_entries, chunk_size);

// accumulated value of scalar product
value_t accu = 0;
```

清单 7.14：执行高效协方差矩阵计算的 CUDA 内核中共享内存的分配。

在开始累加贡献之前，我们必须从中心化数据矩阵 \(\tilde{D}\) 加载相应部分到共享内存中。在每个图像分块中，我们使用局部线程标识符 \(thid.y = threadIdx.y\) 枚举数据矩阵的行（索引 \(i\)）。该局部索引需要通过偏移量 \(chunk \cdot chunk\_size\) 进行调整，如第 39 行所示，以确定全局行标识符。列索引（\(j\) 和 \(j'\)）由 \(thid.x = threadIdx.x\) 表示，并分别通过偏移量 \(base\_x\) 和 \(base\_y\) 移位，以选择正确的分块（参见第 40 和 41 行）。随后，我们检查全局标识符是否在有效范围内（参见第 44–46 行）。辅助变量 \(valid\_row\)、\(valid\_col\_x\) 和 \(valid\_col\_y\) 用于在后续步骤中进行掩码处理，以防图像数量 \(m\) 或像素数量 \(n\) 不是窗口大小 \(w\) 的倍数。

```
// for each chunk
for (index_t chunk = 0; chunk < num_chunks; chunk++) {
    // assign thread IDs to row and columns
    const index_t row = thid.y + chunk*chunk_size;
    const index_t col_x = thid.x + base_x;
    const index_t col_y = thid.x + base_y;

    // check if valid row or column indices
    const bool valid_row = row < num_entries;
    const bool valid_col_x = col_x < num_features;
    const bool valid_col_y = col_y < num_features;
```

清单 7.15：执行高效协方差矩阵计算的 CUDA 内核中主循环的开始。

在定义好索引所需的变量后，我们现在可以将分块从全局内存加载到快速共享内存中。这通过简单的赋值完成，如第 53–55 行所示。上述辅助变量用于防止恶意内存访问。超出 \(m\) 和 \(n\) 范围的条目将填充为零，这不会影响最终结果。请注意，我们在访问共享内存的左侧使用局部线程标识符，而在读取全局内存的右侧使用全局标识符。随后，我们必须通过在第 60 行调用 __syncthreads() 来确保块中所有线程都已完成加载。在我们的例子中，我们生成了一个形状为 8 x 8 的 2D 块，即两个 warp（2 x 32 个线程）可能并行执行，因此必须显式同步。这一点至关重要，以防止一个 warp 在执行时继续前进，而另一个 warp 仍在加载数据。仅包含一个 warp 的线程块始终是同步的，因此调用 __syncthreads() 是多余的。请注意，此屏障仅影响线程块内的线程。跨 GPU 所有线程的设备范围屏障必须通过终止整个内核或使用基于原子的同步方案来强制执行（参见第 8.1 节）。

```
// fill shared memory with tiles where thid.y
// enumerates image identifiers (entries) and
// thid.x denotes feature coordinates (pixels).
// cache_x corresponds to x and cache_y to y
// where (x,y) is the pixel coordinate in the
// covariance matrix.
cache_x[thid.y][thid.x] = valid_row && valid_col_x ? D[row * num_features + col_x] : 0;
cache_y[thid.y][thid.x] = valid_row && valid_col_y ? D[row * num_features + col_y] : 0;
// this is needed to ensure that all threads
// have finished writing to shared memory
__syncthreads();
```

清单 7.16：执行高效协方差矩阵计算的 CUDA 内核中从全局内存到共享内存的复制。

此时，我们已将两个分块存储在共享内存中。部分标量积现在通过对像素维度的简单循环计算（参见第 66 行）。同样，我们可以利用对称性并放弃第 63 和 75 行中对角线上方的条目。这仅影响协方差矩阵对角线上的分块（参见图 7.9 中的灰色十字）。第 71 行中第二次调用 __syncthreads() 强制执行块范围的屏障，以防止下一次迭代过早执行。最后，归一化的结果在第 76 行写入协方差矩阵，适用于对角线下方的条目及其对角线上方的对称对应项。

```
// optional early exit
if (x > y) {
  // here we actually evaluate the scalar product
  for (index_t k = 0; k < chunk_size; k++) {
    accu += cache_y[k][thid.x] * cache_x[k][thid.x];
  }
  // this is needed to ensure that shared memory can
  // safely be overwritten again in the next iteration
  __syncthreads();
} // end for-loop over chunk entries
// Since Cov[x,y] = Cov[y,x] we only compute one entry
if (y < num_features && x == y)
    Cov[y*num_features+x] =
    Cov[x*num_features+y] = accu/num_entries;
}
```

清单 7.17：执行高效协方差矩阵计算的 CUDA 内核中的主计算。

所描述的内核在基于 Pascal 的 Titan X 上仅用 980 ms 计算整个协方差矩阵，而仅在全局内存上运行的对称化朴素内核需要 18 s。这种约 18 倍的显著加速是由共享内存中冗余条目的缓存引起的。理论上，在从全局内存读取一次数据矩阵的 w 列后，我们可以重复使用它们。因此，如果增加窗口参数，加速比应该单调增长。然而，每个块使用的共享内存量也会影响执行时间。第 7.4 节将详细讨论此主题。

## 特征脸计算

在确定协方差矩阵后，我们可以计算特征向量集合 {u^(0), ..., u^(n-1)} 和特征值谱 {lambda_0, ..., lambda_{n-1}}。这是使用 cuSOLVER 库提供的奇异值分解（SVD）例程 cuSolverDnSgesvd 完成的，cuSOLVER 库随 CUDA 一起提供。请注意，对于正定对称矩阵，SVD 和特征值分解可以互换使用。SVD 将一般 m x n 矩阵 D 分解为三个矩阵 U（在 R^(m x m) 中）、Sigma（在 R^(m x n) 中）和 V^T（在 R^(n x n) 中）的乘积。

D_bar = U . Sigma . V^T .

其中 U 和 V^T 均为正交线性映射，即 U . U^T = I_m x m 和 V^T . V = I_n x n。奇异值矩阵 Sigma 除对角线外处处为零。可以轻松证明，C = D_bar^T . D_bar 的特征值分解可以通过 SVD 得到：

D_bar^T . D_bar = (U . Sigma . V^T)^T . (U . Sigma . V^T)
= V . (Sigma^T . (U^T . U) . Sigma) . V^T = V . Sigma^2 . V^T .

然而，我们不是对巨大的中心化数据矩阵 D_bar 计算代价高昂的 SVD，而是将其直接应用于更小的协方差矩阵 C。回顾 C 是对称的（C = C^T），因此我们观察到 U = V，因为

C = U . Sigma . V^T = V . Sigma . U^T = C^T => C = U . Sigma . U^T = V . Sigma . V^T ,

这就是协方差矩阵的特征值分解。请注意，这并非严格的数学证明，但对于编程书籍而言已足够。我们还可以利用 SVD 返回的特征向量按其特征值大小排序这一事实，在本例中，这些特征值与存储在 Sigma 中的奇异值一致。因此，第一个特征向量捕获了中心化数据矩阵 D_bar 中存储的大部分方差，依此类推。图 7.10 描绘了 CelebA 数据集的前 16 个特征向量。





![](img/060e94bd0995d0022741c9074160fafb_255_0.png)

### 图 7.10
前 16 个特征向量（$v^{(0)}, \dots, v^{(15)}$）各自形状为 55 x 45，由存储在 Celeba 数据集中的居中图像的协方差矩阵 C 计算得到。这些图像按其对应特征值的大小降序排列（行主序索引）。由于这些特征向量与人脸高度相似，因此非常适合用于名人照片的有损压缩。此外，可以观察到，前几个特征脸编码了典型人脸的低频结构，而索引较高的特征脸则在高频域中重建面部特征。请注意，特征向量可以用任何非零标量进行缩放，同时保留其数学特性。因此，我们偶尔会观察到负图像。

为简单起见，我们将对 cusolverDnSgesvd 的调用隐藏在 svd.hpp 头文件中定义的设备函数里，该头文件随本书一起分发。

```
svd_device(Cov, U, S, V, height, width);
```

形状为 n x n 的矩阵 Cov、U、V 和 S 必须作为设备指针提供。此外，奇异值的对角矩阵 S 表示为长度为 n 的设备数组。随后，n 个长度为 n 的特征向量存储在矩阵 U 的行中。最后，我们将 U 传输到主机矩阵 eigs，并随后将前 16 个候选项写入磁盘。

```
1 #include "..//include/hpc_helpers.h"
2 #include "..//include/binary_10.hp"
3 #include "..//include/bitmap_10.hp"
4 #include "..//include/svd.hp"
5
6 // definition of previously discussed kernels here
7
8
9 int main(int argc, char **argv[]) {
10 // 1. covariance matrix computation up to here
11 // 2. define and allocate U, S, V as device pointers here
12
13 // 3. call to SVD decomposition using cuSOLVER
14 if(svd_device(Cov, U, S, V, rows*cols, rows*cols)) {
15 std::cout << "Error: svd not successful." << std::endl;
16 }
17 // 4. define host array eigs of shape n x n
18 // 5. transfer eigenface back to host array eigs
19 cudaMemcpy(eigs, U, sizeof(float)*rows*cols*rows*cols,
20 cudaMemcpyDeviceToHost);
21 CUERR
22
23 // 6. write down top-k eigenvectors as images
24 for (uint32_t k = 0; k < 16; k++) {
25 std::string image_name = "images/eigenfaces/celebA.eig";
26 + std::to_string(k) + ".bmp";
27 dump_bitmap(eigs+k*cols, rows, cols, image_name);
28 }
29 // 7. free memory here with cudaFree(Host) as usual
30 }
```

### 清单 7.18：执行 SVD 分解的主函数骨架。

在结束之际，让我们简要讨论一下特征脸的一个有用应用。假设我们想要用仅 k < n 个值来近似 R^n 中的人脸图像 v，而不是存储所有 n 个像素。这可以通过将均值调整后的人脸 v_bar = v - mu 投影到前 k 个特征向量上来实现。图像 v 的新特征表示由 k 个特征（f_0, ..., f_{k-1}）组成：

(f_0, ..., f_i, ..., f_{k-1}) = (<v_bar|u^(0)>, ..., <v_bar|u^(i)>, ..., <v_bar|u^(k-1)>) , (7.13)

![](img/060e94bd0995d0022741c9074160fafb_257_0.png)

### 图 7.11
通过在前 k 个特征脸的基底上展开图像来实现人脸的有损压缩。当使用所有特征向量时，我们可以完美重建原始图像（右下角）。这些图像的采样分辨率为 n = 109 × 89 = 9701 像素。因此，使用 1000 个基向量组装的图像（左下角）对应的压缩比约为 1:10。当仅使用少数特征向量时，Celeba 数据集中的女性偏差非常明显，因为平均图像主导了重建。k = 1000 时的涟漪效应是由面部次优对齐引起的。

其中 \(\langle \cdot | \cdot \rangle\) 表示欧几里得空间中的标准标量积。原始图像 _v_ 的重建非常简单——我们只需在特征向量的基底上展开均值调整后的图像 <o>_v_</o>：

```
\( v = \mu + \overline{v} \approx \mu + \sum_{i=0}^{k-1} f_i \cdot u^{(i)} = \mu + \sum_{i=0}^{k-1} <\overline{v}|u^{(i)}> \cdot u^{(i)} . \quad (7.14) \)
```

请注意，在 _k_ = _n_ 的情况下，我们可以完美重建 _v_，因为我们已将其展开为 _n_ 个线性无关向量（_u_<sup>(0)</sup>, ..., _u_<sup>(_n_-1)</sup>）的完整基底。对于 _k_ < _n_，我们得到原始图像的有损近似（参见图 7.11）。

### 7.4 内存层次结构（动态时间规整）

在上一节中，您学习了如何正确利用内存访问模式和共享内存来显著提高 CUDA 内核的性能。本节更详细地阐述了共享内存的优势和权衡。此外，我们将使用其他类型的内存，即纹理内存和常量内存，以进一步缩短 CUDA 应用程序的执行时间。

在本节中，我们将实现一种用于时间序列数据挖掘领域的时间分辨序列弹性比较算法——即所谓的动态时间规整（DTW）相似度量。在开始编码之前，让我们定义时间序列一词并讨论 DTW 算法。

### 简介

本小节主要用于简要介绍时间序列的弹性匹配，并确定一些重要的符号。如果您已经熟悉该主题，可以随意跳过。

**定义 1**（均匀时间序列）。设 R 为实数集，且 T = {t0, t1, ... tj, ... tn-1} 为 n 个实值、均匀间隔且有序的时间戳的有限序列，即，

t_{j+1} - t_j = const. and t_{j+1} >= t_j for all j in {0, ..., n - 2} , (7.15)

那么，将时间戳映射到实数值 t_j -> S_j 称为实数域上的实值**均匀时间序列**。

时间戳的特定值通常被忽略。稍微滥用符号，n 个时间戳的映射 t_j -> S_j 可以重写为普通向量，通过对索引范围从 0 到 n - 1 的测量值进行枚举：

S = (S_0, S_1, ..., S_j, ..., S_{n-1}) in R^n . (7.16)

此定义可以自然地扩展到 R^d 中的高维值 S_j 或非均匀间隔或连续时间域。但是，为简单起见，我们将自己限制在此简单场景中。

时间序列无处不在。它们几乎可以在任何研究领域找到，例如自然科学、金融或医疗应用。这包括随时间测量的物理量，如电压、压力和速度，以及汇率或股票价格，还有心电图。图 7.12 展示了另外两个日常生活示例。此外，许多其他领域中也可以找到仅表现出离散值的伪时间序列，例如 DNA 或蛋白质序列以及自然语言处理中的字符串。所讨论的概念和技术也适用于这些领域，只需对源代码进行微小修改。实际上，将要讨论的 DTW 波前松弛方案最初是在生物信息学中序列比对算法的并行化过程中应用的。

假设您已将长度固定为 n 的 m 个时间序列 S^{(i)} 存储在 m x n 数据矩阵 D_{ij} = S_j^{(i)} 中，其中 i 表示特定时间序列 S^{(i)} 的标识符，j 枚举其 n 个时间戳。此外，您已测量了另一个长度为 n 的时间序列 Q，并随后希望通过将 Q 与存储的数据进行查询，从数据矩阵中确定最相似的条目 $S^{(i)}$。$Q$ 与数据库条目 $S^{(i)}$ 之间的一种规范相似性概念 $dist(Q, S^{(i)})$ 可以通过计算它们差向量的 $L_p$ 范数来建立：

![](img/060e94bd0995d0022741c9074160fafb_259_0.png)

### 图 7.12
日常生活中时间序列出现的两个示例。左侧面板描绘了 Google Trends 所述的三个科学领域“物理学”、“化学”和“生物学”的搜索兴趣。“数学”和“计算机科学”也可以得到类似的图表。显然，这三个图表高度相关，可用作“大学讲座期间的指示函数”。右侧面板展示了德国宾根莱茵河高水位登记的历史标志。每个标志对应水位时间系列中的一个条目。

$$L_p(Q, S^{(i)}) = \|Q - S^{(i)}\|_p = \sqrt[p]{\sum_{j=0}^{n-1} |Q_j - S_j^{(i)}|^p} \text{ where } p \ge 1 . \quad (7.17)$$

外部参数的常见值为 $p = 2$，即所谓的欧氏距离，或 $p = 1$，即曼哈顿距离，后者通常对噪声和异常值更具鲁棒性。请注意，由于其单调性属性，我们可以安全地省略昂贵的开方计算。

尽管在时间序列数据挖掘中频繁使用基于 $L_p$ 的距离度量，但差异 $Q - S^{(i)}$ 的同步计算将其适用性限制在（近似）对齐的数据上。更准确地说，查询 $Q$ 的每个索引 $j$ 必须映射到主体序列 $S^{(i)}$ 的完全相同的索引。这意味着，我们必须事先知道时间戳的对应关系。不幸的是，在处理运动传感器或音频录音的信号时，情况不一定如此，因为人类倾向于以不同速度执行动作或以不同方式发音口语单词的音节。DTW 通过局部收缩和拉伸时间轴来确定未知的索引对应关系。

例如，考虑单词“exact”的两个语音录音。牛津学习者词典的在线服务 [18] 为美式英语和英式英语规定了相同的发音。但是，提供的录音在音节长度上略有不同。美国说话人



![](img/060e94bd0995d0022741c9074160fafb_260_0.png)

**图 7.13** 来自牛津高阶学习词典在线服务的单词 "exact" 的美式（左侧面板）和英式（中间面板）发音两条语音记录示例。时间序列以约 40,100 Hz 采样，时长约一秒。两条时间序列在初始尖峰处对齐。两个信号的叠加强调了局部相位的差异。

与其英式对应者相比，他在 "a" 上花费的时间更多。图 7.13 可视化了两条语音记录以及两条时间序列的直接比较。显然，两条录音形状相似，但偶尔会相位失配。因此，显然不宜采用刚性的一对一索引映射。修复相位偏移的最简单方法是局部调整时间轴，使两位说话人在每个音节上花费相同的时间。1994 年，Berndt 和 Clifford 将这种时间扭曲机制引入数据挖掘社区 [1]，该机制此前由 Sakoe 和 Chiba 于 1978 年在语音识别领域开发 [19]。图 7.14 说明了针对给定两条语音记录的时间轴局部平移和拉伸的概念。

接下来，我们对时间轴的动态变形进行形式化描述。然而，我们不希望在查询 Q 和主体 S^(i) 的索引集之间允许任意映射，因此施加以下限制。考虑索引域 J = {0, ..., j, ..., n - 1} 和 J' = {0, ..., j', ..., n - 1} 的笛卡尔积，涵盖来自查询主体序列的所有可能时间戳组合

```
\(\mathcal{J} \times \mathcal{J}' = \{(j, j') | j \in \mathcal{J} = \text{dom}(Q) \text{ and } j' \in \mathcal{J}' = \text{dom}(S^{(i)})\} ,\)
```

然后，我们关注一条从节点 (j = 0, j' = 0) 开始并在 (j = n - 1, j' = n - 1) 结束的路径。这意味着两条时间序列的首/末条目相互匹配，从而实现时间序列的全局对齐。在进一步的索引匹配过程中，我们规定从 (0, 0) 开始，必须将索引 j 或 j' 或两者同时加 1，直到最终到达 (n - 1, n - 1)。通俗地说，我们在本地决定是推进查询的时间、主体的时间，还是两者同时推进。因此，查询和主体中的每个索引至少被匹配一次。此外，这种索引的单调映射禁止环路，从而得到一个有向无环图（DAG），其节点集合为 V = {(j, j')}

![](img/060e94bd0995d0022741c9074160fafb_261_0.png)

**图 7.14**
来自牛津高阶学习词典在线服务的单词 "exact" 的美式（左侧面板）和英式（中间面板）发音两条语音记录的相同示例。在右侧面板中，我们局部扩展和收缩了时间轴，以求得最小平方误差意义下的最优对齐。结果，两条语音记录具有直观的对齐。

以及来自集合 \( E \subseteq V \times V \) 的有向边，其中

\( E = \{ ((j, j'), (j+1, j')), ((j, j'), (j, j'+1)), ((j, j'), (j+1, j'+1)) \} . \) (7.19)

时间扭曲路径 \( \gamma \) 是一组节点序列 \( ((0, 0), \dots, (n-1, n-1)) \)，来源于所有与所述边方案兼容的路径集合 \( \Gamma \)。下面我们给出一个定义来总结这一点：

**定义 2.** 设 \( \mathcal{J} := \text{dom}(Q) \) 和 \( \mathcal{J}' := \text{dom}(S^{(0)}) \) 分别为时间序列 \( Q \) 和 \( S^{(0)} \) 的索引集，则元组序列 \( \gamma := ((j_l, j'_l) \in \mathcal{J} \times \mathcal{J}') \) 是单调、连续且有界的时间扭曲路径，当且仅当

\(\min(j_{l+1} - j_l, j'_{l+1} - j'_l) \ge 0 \quad \wedge \quad \max(j_{l+1} - j_l, j'_{l+1} - j'_l) = 1 \quad \text{对所有 } l \in \{0, \dots, |\gamma|-2\} \text{ 成立},\) (7.20)

其中 \( (j_0, j'_0) = (0,0) \) 且 \( (j_{|\gamma|-1}, j'_{|\gamma|-1}) = (|Q|-1, |S^{(0)}|-1) \)。

最后，我们定义一个权重函数，为每条边的入节点（右侧节点）对应值之间的平方距离赋值

\( w: \mathcal{J} \times \mathcal{J}' \to \mathbb{R}_0^+, (j, j') \mapsto w(j, j') = (Q_j - S_{j'}^{(0)})^2 . \) (7.21)

通常，权重函数旨在表达相似性。在我们的情况中，如果组合时间序列条目的差值消失，则权重为零。相比之下，生物信息学领域的比对算法（如 Needleman-Wunsch (NW) 或 Smith-Waterman (SW)）为匹配赋予正/高

![](img/060e94bd0995d0022741c9074160fafb_262_0.png)

**图 7.15** 两个长度为四的时间序列之间 DTW 距离度量优化问题的 DAG 表示示例系列。节点通过水平、垂直和对角边相连，步长为一（连续性）。每条边至少递增一个索引（单调性）。由于 DTW 的有界性质，最优时间扭曲路径（粗体路径）从左上角开始，在右下角单元格结束。

值，而不匹配或插入和删除则为负/小值。因此，DTW 旨在最小化，而 NW 和 SW 旨在最大化权重。总之，DTW 的目标是在所有有效路径 \(\Gamma\) 中找到最优时间扭曲路径 \(\hat{p}\)，以最小化匹配节点沿线的累积权重。

**定义 3** (DTW). 设 \(\Gamma\) 为所有单调、连续且有界的时间扭曲路径的集合。给定权重函数 \(w : \mathcal{J} \times \mathcal{J}' \rightarrow \mathbb{R}_0^+\)，最优时间扭曲路径 \(\hat{p}\) 及其关联度量 \(\hat{d}\) 定义为：

\(\hat{p} := \arg\min_{\gamma \in \Gamma} \sum_{(j,j') \in \gamma} w(j, j') \text{ 且 } \hat{d} := \min_{\gamma \in \Gamma} \sum_{(j,j') \in \gamma} w(j, j') . \quad (7.22)\)

图 7.15 描绘了所述图表示的草图。此优化问题等同于在前述 DAG 中计算最短路径。每个单元格 \((j, j')\) 由一个节点表示，并具有最多三条关联权重 \(w(j, j')\) 的入边。DAG 上的 **单源最短路径** 问题可通过按拓扑顺序对节点进行松弛，在线性时间 \(\mathcal{O}(|V| + |E|)\) 内求解 [2]。幸运的是，我们无需预先计算拓扑排序，因为它通过按字典序枚举单元格而隐式给出。我们可以按行主序依次对单元格进行松弛，而不会违反节点依赖关系（参见图 7.15）。在实践中，计算通过使用大小为 \((|\mathcal{Q}| + 1) \times (|S^{(i)}| + 1) = (n + 1) \times (n + 1)\) 的矩阵的 **动态规划** 实现。相应的松弛方案可递归写为：

```
M[j, j'] = w(j - 1, j' - 1) + min \begin{cases} M[j - 1, j'] \\ M[j, j' - 1] \\ M[j - 1, j' - 1] \end{cases} \text{ where } \begin{cases} M[0,0] = 0 \\ M[0, j'] = \infty \forall j' \ge 1 \\ M[j, 0] = \infty \forall j \ge 1 \end{cases}
```

因此，最终 DTW 度量 $M[|Q|, |S^{(t)}|] = M[m, n]$ 可在 $O(|Q| \cdot |S^{(t)}|) = O(n^2)$ 时间内计算。最优时间扭曲路径 $\hat{p}$ 通过回溯存储在单独矩阵中的前驱信息来确定。$L_p$-范数是一种特例，其中 \(\gamma\) 仅由主对角线上的节点组成。因此，带有欧几里得风格的 DTW 度量对所有长度相同的时间序列 \(Q, S^{(t)}\) 满足不等式 $DTW(Q, S^{(t)}) \le ED(Q, S^{(t)})$。

## 顺序 DTW 的线性内存算法

在回顾理论基础后，我们可以开始编写第一个顺序程序，将查询 $Q$ 与存储在数据矩阵 $D$ 中的 $m$ 个时间序列 $S^{(t)}$ 进行比较。在我们的实验中，我们将处理来自流行的 Cylinder-Bell-Funnel (CBF) 数据集的 $m = 2^{20} = 1,048,576$ 个时间序列，每个长度为 $n = 128$。CBF 是一个由三个特征类组成的合成生成的时间序列集合。各类的生成函数如下 [12]：

```
C(t) := (6 + \eta) \cdot \chi_{[a,b]}(t) + \epsilon(t) \\
B(t) := (6 + \eta) \cdot \chi_{[a,b]}(t) \cdot \frac{b-a}{2} + \epsilon(t) \\
F(t) := (6 + \eta) \cdot \chi_{[a,b]}(t) \cdot \frac{b-a}{2} + \epsilon(t) \\
(7.23)
```

其中 $t \in \{0, ..., 127\}$, $\chi_{[a,b]}$ 为 $[a, b]$ 上的指示函数，$\eta$ 以及 $\epsilon(t)$ 服从标准正态分布 $\mathcal{N}(\mu=0, \sigma=1)$，$\alpha$ 为从区间 [16, 32] 中均匀抽取的整数，而 $b - a$ 为从 [32, 96] 中均匀抽取的整数。因此，CBF 在振幅 ($\eta$) 和测量轴上的时间相关噪声 ($\epsilon(t)$) 以及时间轴上形状支撑的可变长度和位置 ($\chi_{[a,b]}$) 方面表现出合理的变异性。图 7.16 描绘了每个类的一组时间序列。为简单起见，我们在 cbf_generator.hpp 头文件中提供了一个 generate_cbf 方法，用于方便地从 CBF 数据集中采样时间序列。

现在我们实现一个针对支持加法、减法和最小运算的任意数值数据类型的顺序 DTW 版本（参见清单 7.19）。查询和主体作为 value_t 类型的指针传递，其长度由 index_t 类型的参数 num_features 编码。在第 11 行，我们分配前述形状为 $(n + 1) \times (n + 1)$ 的罚金矩阵 $M$。初始化在第 14–16 行完成，即将第一行和第一列的每个条目设置为无穷大，但左上角 $M[0, 0]$ 设置为零。这模拟了图边界处缺失的入边。两个 for 循环按字典序遍历 DAG 的节点 $(j, j') = (\text{row}, \text{col})$。寄存器 diag、above 和 left 存储对角线的累积成本



![](img/060e94bd0995d0022741c9074160fafb_264_0.png)

图 7.16 CBF 数据集中每个类别的三个时间序列示例。注意，幅度、时间噪声和支持度存在不可忽略的变异性。

cell (j - 1, j' - 1), above cell (j - 1, j') and left cell (j, j' - 1) of M. Afterwards, their minimum is added to the weight w(j - 1, j' - 1) = residue * residue of the corresponding node and subsequently stored in M[j, j'] (see Line 33). Recall that this greedy relaxation scheme produces the globally optimal solution on weighted DAGs since it respects the topological sorting [2]. Finally, the lower right corner of the penalty matrix M[n, n] coincides with the measure of the shortest and thus optimal warping path \(\hat{\gamma}\).

```cpp
template <
typename index_t,
typename value_t> __host__...
value_t plain_dt(
value_t * query, // pointer to query
value_t * subject, // pointer to subject
index_t num_features) { // number of time ticks (n)

// allocate the penalty matrix M of shape (m+1) x (n+1)
const index_t lane = num_features+1;
value_t * penalty = new value_t[lane*lane];

// initialize the matrix M
for (index_t index = 1; index < lane; index++)
penalty[index] = penalty[index+lane] = INFINITY;

penalty[0] = 0;

// traverse graph in row-major order
for (index_t row = 1; row < lane; row++) {
    const value_t q_value = query[row-1];

    for (index_t col = 1; col < lane; col++) {
        // determine contribution from incoming edges
        const value_t diag = penalty[(row-1)*lane+col-1];
        const value_t abve = penalty[(row-1)*lane+col];
        const value_t left = penalty[(row-0)*lane+col-1];

        // compute residue between query and subject
        const value_t residue = q_value*subject[col-1];

        // relax node by greedily picking minimal edge
        penalty[row*lane+col] = residue+residue +
            min(diag, min(abve, left));
    }
}

// report the lower right cell and free memory
const value_t result = penalty[lane*lane-1];
delete [] penalty;

return result;
}
```

### 代码清单 7.19：DTW 相似度测度的朴素顺序实现。

The plain DTW function can now be called in parallel using OpenMP or any other threading library. Note that the DTW call remains sequential.

```cpp
#include <omp.h>          // use -Xcompiler="-fopenmp"

template <
    typename index_t,
    typename value_t> __host__ __device__
void host_dt(
    value_t * query,      // pointer to query
    value_t * subject,    // pointer to data matrix
    value_t * dist,       // pointer to distance array
    index_t num_entries,  // number of entries (m)
    index_t num_features) { // number of time ticks (n)

    #pragma omp parallel for
    for (index_t entry = 0; entry < num_entries; entry++) {
        const index_t off = entry*num_features;
        dist[entry] = plain_dt(query, subject+off, num_features);
    }
}
```

### 代码清单 7.20：DTW 相似度测度的朴素多线程实现。

The major drawback of this implementation is the quadratic memory consumption of the cost matrix M. Assume we want to concurrently query a float-valued time series of length n = 128 against m = 2^20 time series then we have to allocate sizeof(float) * (n + 1)^2 ≈ 65 GB of memory. Fortunately, we can modify the quadratic memory algorithm to only use linear memory occupying sizeof(float) * 2 * (n + 1) ≈ 1 GB which easily fits into the RAM of a GPU. This can be achieved as follows. The relaxation of a cell M[i, j] only depends on two cells (diagonal and above) from the previous row and on one cell (left) in the same row. Thus it is sufficient to store merely two rows each of length n + 1 and subsequently interleave them using a cyclic indexing scheme.

```cpp
template <
typename index_t,
typename value_t> __host__...
value_t dtw(
value_t * query, // pointer to query
value_t * subject, // pointer to subject
index_t num_features) // number of time ticks (n)

// allocate two rows of the penalty matrix of shape 2 x (n+1)
const index_t lane = num_features+1;
value_t * penalty = new value_t[2*lane];

// Initialization is slightly different to the quadratic case
for (index_t index = 0; index < lane; index++)
penalty[index+1] = INFINITY;
penalty[0] = 0;

// traverse the graph in topologically sorted order
for (index_t row = 1; row < lane; ++row) {
// here we have to compute cyclic indices {0,1,0,1,0,...}
const value_t q_value = query[row-1];
const index_t target_row = row & 1;
const index_t source_row = target_row;
// this is crucial to reset the zero from row zero to inf
if (row == 2)
penalty[target_row*lane] = INFINITY;

// now everything as usual
for (index_t col = 1; col < lane; col++) {
// cyclic indices for the score matrix
const value_t diag = penalty[source_row*lane+col-1];
const value_t abve = penalty[source_row*lane+col];
const value_t left = penalty[target_row*lane+col-1];
penalty[target_row*lane+col] = min(diag, abve, left) + q_value;
// traditional indices for the time series
const value_t t_residue = q_value-subject[col-1];

// relax the cell
penalty[target_row*lane+col] = residue+residue +
min(diag,
    min(abve, left));
}
}
// here we have to compute the index of the last row
const index_t last_row = num_features & 1;
const value_t result = penalty[last_row*lane+num_features];
delete [] penalty;
return result;
}
```

### 代码清单 7.21：DTW 相似度测度的线性内存实现。

At this point, we can call the host_dtw method in the main function. The corresponding code snippet is shown in Listing 7.22. First, we allocate host-sided memory for the storage of the time series data and the distance vector dist in Lines 20–23. Second, we generate m = 2^20 database entries each of length n = 128 in Line 32 using the generate_cbf method defined in the header file cbf_generator.hpp. For the sake of simplicity, we have chosen Q = S^(0) in this example. Hence, we pass the data pointer as first argument which is reserved for the query and, as expected, again as second argument which corresponds to the database. The array label_t stores the class labels being either 0 (Cylinder), 1 (Bell), or 2 (Funnel). They were used later for a simple consistency check. Third, we compute all DTW distances using a call to host_dtw in Line 32. Finally, we print some distance scores and clean up the memory.

```cpp
#include "./../include/cbf_generator.hpp" // generate_cbf
#include "./../include/hpc_helpers.hpp" // timers

// define the used data types
typedef uint64_t index_t;
typedef uint8_t label_t;
typedef float value_t;

int main () {
// the shape of the data matrix
constexpr index_t num_features = 128;
constexpr index_t num_entries = 1UL << 20;

// small letters for host arrays
value_t * data = nullptr, * dist = nullptr;
label_t * labels = nullptr; // C,B,F encoded as 0,1,2

// malloc memory
cudaMallocHost(&data, sizeof(value_t)*num_features); CUERR
cudaMallocHost(&dist, sizeof(value_t)*num_entries); CUERR
cudaMallocHost(&labels, sizeof(label_t)*num_entries); CUERR

// create CBF data set on host
TIMERSTART(generate_data)
generate_cbf(data, labels, num_entries, num_features);
TIMERSTOP(generate_data)

// here we use the first time series of data as query
TIMERSTART(DTW_openmp)
host_dtw(data, data, dist, num_entries, num_features);
TIMERSTOP(DTW_openmp)

// let us print some distance values
for (index_t index = 0; index < 9; index++)
    std::cout << index_t(labels[index]) << " " <<
        dist[index] << std::endl;

// get rid of the memory
cudaFreeHost(labels);
CUERR
cudaFreeHost(data);
CUERR
cudaFreeHost(dist);
CUERR
}
```

### 代码清单 7.22：一对多 DTW 计算的主机实现。

When executing this program on a dual socket Intel Xeon E5-2683 v4 (2.1 GHz) CPU we need roughly 92 seconds to sequentially compute the 2^20 DTW scores using only the master thread. The multithreaded variant which harnesses all 2 x 16 physical cores scales almost linearly resulting in approximately 2.9 seconds execution time. The program’s output shows the first nine computed distance scores (right column) with their corresponding class labels (left column). As expected, the distance between the query Q = S^(0) and the first database entry S^(0) vanishes. Moreover, we observe that the DTW distance to other Cylinder instances (0) is significantly smaller than to Bell (1) and Funnel (2) entries.

TIMING: 901.758 ms (generate_data)
TIMING: 2894.01 ms (DTW_openmp)

| | |
|---|---|
| 0 | 0 |
| 1 | 175.457 |
| 2 | 319.968 |
| 0 | 6.07271 |
| 1 | 156.446 |
| 2 | 781.143 |
| 0 | 181.9647 |
| 1 | 157.522 |
| 2 | 179.027 |

A common performance metric for dynamic programming-based alignment algorithms is the number of cell updates per second (CUPS). In our case, we have relaxed 128^2 cells in each of the 2^20 score matrices which results in 190 MCUPS for the sequential version using a single core and 6 GCUPS for the multithreaded variant harnessing all cores of two Xeon CPUs. In the following, we will develop a CUDA parallelization that performs at 34 GCUPS on a single Pascal-based Titan X GPU.





## 线性内存 DTW 的简单 CUDA 移植

假设我们已经将主机端的数据库数据从主机复制到适当的设备数组 Data，并进一步为设备端的距离向量 Dist 分配了内存。一种明显的并行化策略是每个 CUDA 线程计算一个 DTW 分数。因此，当采用上述线性内存方案时，我们需要在每个线程中分配分数矩阵的 2 · (n + 1) 个单元。概念上，我们已经知道四种用户可修改的内存：

- 全局内存：我们可以将辅助数组 Cache 传递给内核，该数组驻留在 GPU 的全局内存中，以存储分数矩阵。
- 局部内存：同样的效果可以通过在内核体内定义静态数组（即所谓的局部内存）来实现。
- 共享内存：或者，我们可以预留暂存内存以获益于更快的访问时间。不幸的是，我们不得不处理其较小的尺寸。
- 寄存器：每个 SM 中合理数量的寄存器可用于存储分数矩阵。然而，如何在 for 循环中枚举它们并不明显。

在本小节中，你将学习如何采用前两种策略。此外，我们将展示，在大多数情况下，对局部内存的访问与对全局内存的交错访问重合，这一事实在 CUDA 程序员中惊人地鲜为人知。详细地，我们将研究另一个关于合并和非合并内存访问模式的示例，这些模式现在隐藏在 CUDA 编程语言的原语之后。

让我们开始编码。清单 7.23 中内核的签名很简单：我们传递长度为 n 的队列的设备指针、形状为 m x n 的主题数据库、长度为 m 的距离向量，以及形状为 m x 2 · (n + 1) 的辅助内存 Cache。之后，我们计算全局线程标识符 thid，它枚举数据库中的时间序列，并确定索引偏移量 base，用于寻址每个主题序列的第一个时间刻。常量 lane 为方便起见而定义，以简化索引方案。

```cpp
template <
    typename Index_t,
    typename value_t> __global__
void DTW_naive_kernel(
    value_t * Query,    // pointer to the query
    value_t * Subject,  // pointer to the database
    value_t * Dist,     // pointer to the distance
    value_t * Cache,    // auxiliary memory for matrices
    index_t num_entries, // number of time series (m)
    index_t num_features) { // number of time ticks (n)
    // compute global thread identifier, lane length and offset
    const index_t thid = blockIdx.x*blockDim.x+threadIdx.x;
    const index_t lane = num_features;
    const index_t base = thid*num_features;
```

清单 7.23：利用外部内存的简单 DTW 内核中线程标识符的识别。

此时，我们需要检查线程标识符 thid 是否在允许的索引范围内。其余代码与清单 7.21 中主机端线性内存实现几乎相同。唯一的区别是缺少内存释放以及内核末尾的距离赋值。

```cpp
16 // prevent malicious memory accesses
17 if (thid < num_entries) {
18
19 // set penalty to the correct position in memory
20 value_t * penalty = Cache + thid*2*lane;
21
22 // init penalty matrix
23 penalty[0] = 0;
24 for (index_t index = 0; index < lane; index++)
25 penalty[index+1] = INFINITY;
26
27 // relax the graph in topologically sorted order
28 for (index_t row = 1; row < lane; row++) {
29 const value_t q_value = Query[row-1];
30 const index_t target_row = row & 1;
31 const index_t source_row = target_row ^ 1;
32
33 if (row == 2)
34 penalty[target_row*lane] = INFINITY;
35
36 for (index_t col = 1; col < lane; col++) {
37 const index_t src_off = source_row*lane;
38 const index_t trg_off = target_row*lane;
39
40 const value_t diag = penalty[src_off+col-1];
41 const value_t above = penalty[src_off+col];
42 const value_t left = penalty[trg_off+col-1];
43
44 const value_t s_value = Subject[base+col];
45 const value_t residue = q_value - s_value;
46
47 penalty[target_row*lane+col] = residue * residue
48 + min(diag,
49 min(above, left));
50 }
51 }
52
53 // write down the result
54 const index_t last_row = num_features & 1;
55 Dist[thid] = penalty[last_row*lane+num_features];
56 }
57 }
```

清单 7.24：利用外部内存的简单 DTW 内核中的主要计算。

该内核可以从主函数中按如下方式调用：

```cpp
const uint64_t threads = 32;
DTW_naive_kernel<<<SDIV(num_entries, threads), threads>>>
(Data, Data, Dist, Cache, num_entries, num_features);
```

该内核在基于 Pascal 的 Titan X 上的运行时间大约为 30 秒。这比上一小节中的串行计算快三倍。尽管如此，它的性能比利用双路至强 CPU 所有 2 x 16 个核心的多线程变体差十倍。实际上，这是由次优内存访问模式引起的。

另一种方法是使用在内核内定义的静态数组，即所谓的局部内存。该内核的签名与前一个类似，区别在于我们不需要传递数组 Cache。辅助内存现在按每个线程的基础在内核内定义，如清单 7.25 第 20 行所示。每个 CUDA 线程可以访问其自身的分数矩阵 penalty 实例。类似于在内核内定义共享内存，数组的大小必须在编译时已知。这可以通过将时间刻数作为额外的模板参数 const_num_features 传递来实现（参见第 4 行）。

```cpp
template <
typename index_t,
typename value_t,
index_t const num_features>
void DTW_naive_kernel(
value_t const * Query, // pointer to the query
value_t * Subject, // pointer to the database
value_t * Dist, // pointer to the distance
index_t num_entries, // number of time series (m)
index_t num_features) { // number of time ticks (n)
// compute global thread identifier, lane length and offset
const index_t thid = blockIdx.x*blockDim.x+threadIdx.x;
const index_t lane = num_features;
const index_t base = thid*num_features;
if (thid < num_entries) {
// define penalty matrix as thread-local memory
value_t penalty[2][num_features+1];
// fill in here the initialization and the relaxation
// steps from the previous kernel (Lines 22--53)
// write down the result
const index_t last_row = num_features & 1;
Dist[thid] = penalty[last_row][lane];
}
}
```

清单 7.25：利用线程局部内存的简单 DTW 内核。

相应的内核调用还在单个尖括号中指定了数据类型和 num_features 作为编译时常量：

```cpp
const uint64_t threads = 32;
DTW::static_kernel<uint64_t, float, num_features>
<<<SDIV(num_entries, threads), threads>>>
(Data, Data, Dist, num_entries, num_features);
```

令人惊讶的是，该内核仅在 2.7 秒后终止，与多线程 CPU 实现不相上下。但是，我们如何解释运行时间中超过一个数量级的巨大差异呢？要回答这个问题，我们必须了解 CUDA 如何维护局部内存。一些程序员错误地声称，局部内存中的数组始终存储在快速寄存器中，因此内存访问必须显著更快。然而，一个全面的答案更为复杂。如果数组大小合理，CUDA 可能会将在内核内定义的数组分配给寄存器，但倾向于将长数组（如我们的情况）放在普通全局内存中。验证分配给寄存器的唯一方法是仔细检查 PTX ISA 指令——即 CUDA 等效的汇编代码。然而，对 PTX ISA 的详尽介绍远远超出了本书的范围，因此为了简单起见，我们假设局部内存驻留在全局内存中。因此，执行时间的巨大差异是由其他原因引起的。

当存储在全局内存中时，局部内存的布局与我们使用数组 Cache 对辅助内存进行简单别名的方式不同。在简单情况下，我们分数矩阵的两行以大小为 c := 2 · (n + 1) 的块存储。考虑在初始化期间同时访问分数矩阵 penalty[0] 的左上角条目的情况。一个 warp 中的 32 个线程并发地写入相隔 c 个槽位的内存位置。因此，在访问分数矩阵的条目时，我们无法从缓存中获益。相比之下，局部内存表现出一种交错条目的不同布局，即，所有左上角条目 penalty[0] 都存储在内存的连续位置中，后跟所有条目 penalty[1]，依此类推。这种合并访问模式导致显著更快的执行时间，因为我们可以充分利用全局内存的缓存。因此，描述局部内存特征的更好术语将是线程局部交错全局内存。我们可以通过更改辅助数组 cache 的寻址方式轻松验证这一点。这可以通过定义一个索引变换 iota 来实现，它类似于模板内存重新排序内存访问（参见清单 7.26 第 19 行）。

```cpp
template <
typename index_t,
typename value_t> __global__
void DTW::interleaved_kernel(
value_t * Query,
value_t * Subject,
value_t * Distance,
value_t * Cache,
index_t num_entries,
index_t num_features) {
    // compute global thread identifier, lane length and offset
    const index_t thid = blockDim.x*blockIdx.x+threadIdx.x;
    const index_t lane = num_features;
    const index_t base = thid*num_features;
    // define lambda for local index transposition
    // resulting in a coalesced memory access pattern
```



| | 0 | 1 | 2 | ... | c-1 |
|---|---|---|---|---|---|
| 0 | 0 | 1 | 2 | ... | c-1 |
| 0 | 1 | 2 | ... | c-1 |
| 0 | 1 | 2 | ... | c-1 |
| ... | ... | ... | ... | ... |
| 0 | 1 | 2 | ... | c-1 |

| | 0 | 0 | 0 | ... | 0 |
|---|---|---|---|---|---|
| 0 | 0 | 0 | ... | 0 |
| 1 | 1 | 1 | ... | 1 |
| 2 | 2 | 2 | ... | 2 |
| ... | ... | ... | ... | ... |
| c-1 | c-1 | c-1 | ... | c-1 |

图 7.17
基于块的朴素方法的得分矩阵内存布局，该方法使用驻留在全局内存中的辅助数组 Cache（左侧）以及局部内存采用的交错变体（右侧）。后者在 c = 2 · (n + 1) 个单元（两条车道）的松弛过程中保证合并访问。灰色阴影单元由 warp 中的所有线程同时访问。

```
auto iota = [&] (const index_t&, index_t)
    {return index.num_entries*thid;};

if (thid < num_entries) {
    // set penalty to Cache without offset
    value_t * penalty = Cache;

    // fill in initialization and relaxation from
    // DTW_naive_kernel (Lines 22-57) and substitute
    // penalty(i) with penalty(iota(i))

    }
}
}
```

清单 7.26：利用交错全局内存的朴素 DTW 内核。

该内核的运行速度与采用局部内存的静态内核相同。总而言之，我们的核心观点是：对于长数组，局部内存与使用交错寻址的设备内存一致。因此，它具有与全局内存相同的高延迟和低内存带宽。（参见图 7.17）

## 共享内存中的波前松弛

共享内存可用于大幅加速内存受限算法的计算，如我们在第 7.7.7 节中已经看到的那样。共享内存是块局部内存，与线程局部的局部内存相对。因此，我们需要稍微修改索引方案，因为 CUDA 线程块内的所有线程共享相同的内存。清单 7.27 展示了相应内核的实现。第 17 行中的内存分配与我们在第 7.7 节中的先前方法略有不同。extern 限定符允许在内核启动期间指定数组大小，从而免除了通过模板参数传递常量整数的负担。此外，我们使用局部线程标识符 threadIdx.x 而不是全局线程标识符 tid 来调整得分矩阵 penalty 的偏移量（参见第 22 行）。

```
template <
    typename index_t,
    typename value_t> __global__
void DTW_shared_kernel(
    value_t * Query,    // pointer to the query
    value_t * Database, // pointer to the database
    value_t * Dist,     // pointer to the distance
    index_t num_entries, // number of time series (n)
    index_t num_features, // number of time ticks (n)
) {
    // compute global thread identifier, lane length and offset
    const index_t tid = blockIdx.x*blockDim.x+threadIdx.x;
    const index_t lane = num_features+1;
    const index_t base = tid*num_features;
    // define array in shared memory with externally defined size
    extern __shared__ value_t cache[];
    if (tid < num_entries) {
        // set penalty to the correct position in memory
        value_t * penalty = cache + threadIdx.x*(2*lane);
        // init penalty matrix
        penalty[0] = 0;
        for (index_t index = 0; index < lane; index++)
            penalty[index+1] = INFINITY;
        // relax graph in topologically sorted order
        for (index_t row = 1; row < lane; row++) {
            const value_t q_value = Query[row-1];
            const index_t target_row = row & 1;
            const index_t source_row = target_row;
            if (row == 2)
                penalty[target_row*lane] = INFINITY;
            for (index_t col = 1; col < lane; col++) {
                const index_t src_off = source_row*lane;
                const index_t trg_off = target_row*lane;
                const value_t diag = penalty[src_off+col-1];
                const value_t above = penalty[src_off+col-0];
                const value_t left = penalty[trg_off+col-1];
                const value_t s_value = Sub[base+col-1];
                const value_t residue = q_value - s_value;
                penalty[target_row*lane+col] = residue + min(diag,
                    min(above, left));
            }
        }
        const index_t last_row = num_features & 1;
        Dist[tid] = penalty[last_row*lane*num_features];
    }
}
```

清单 7.27：利用共享内存的朴素 DTW 内核。

相应的内核调用使用三个尖括号中的第三个参数指定预留共享内存的大小（以字节为单位）：

```cpp
uint64_t threads = 32;
uint64_t sh_mem = 2*(num_features+1)*threads+sizeof(float);
DTW_shared_kernel<uint64_t, float><<<SDIV(num_entries, threads), threads, sh_mem>>>
(Data, Data, Dist, num_entries, num_features);
```

该内核在基于 Pascal 的 Titan X 上运行时大约在 630 ms 后终止，相较于局部内存实现实现了大约四倍的加速。不幸的是，使用共享内存带来了一项重大限制。在处理明显更长的时间序列时，我们无法使用此方法。在我们的示例中，sh_mem 的大小为 2 · (n + 1) · blockDim.x · sizeof(float) = 2 · (128 + 1) · 32 · 4 ≈ 32.25 KB，即它符合每个块允许的 48 KB 共享内存限制，但对于 n = 192，我们将超过此值。

为克服此限制，可以采用一种不同的并行化技术——即所谓的波形松弛方案。无论是使用全局、局部还是共享内存的朴素方法，都采用粗粒度并行化方案，每个线程处理一个 DTW 得分。相比之下，波形松弛基于细粒度并行化策略，其中一个 CUDA 线程块计算一个 DTW 得分。因此，每个块剩下的共享内存显著更多，从而允许计算更长的时间序列。此外，我们可以在线程块内使用多个 warp。一个缺点是，我们既无法控制也无法推断块内线程的执行顺序，以尊重图结构中的单元依赖关系。波前松弛以一种方式重新排序单元更新，使得所有线程同时处理得分矩阵的独立条目。仔细观察图 7.15 可知，我们可以并发松弛位于惩罚矩阵同一条次对角线（左下到右上）上的所有节点，而不会破坏依赖关系。2 · n - 1 条次对角线可以逐条更新，因为一个条目仅依赖于前两条对角线车道中存储的三个条目。图 7.18 可视化了所述访问方案。不幸的是，波前松弛的内存和计算开销略高于传统方法。我们需要存储三条长度为 (n + 1) 的车道，而不是两条，而且松弛单元的数量 (2 · n + 1) · (n + 1) = 2 · n^2 + 3 · n + 1 几乎是朴素方案的两倍，后者仅更新 (n + 1)^2 = n^2 + 2 · n + 1 个单元。尽管如此，我们将观察到所述策略与朴素方法相比具有很强的竞争力。

![](img/060e94bd0995d0022741c9074160fafb_276_0.png)

图 7.18 波前松弛的一个示例，针对 (n + 1) x (n + 1) = 4 x 4 得分矩阵。次对角线（左下到右上）上的单元可以并发更新，而不会违反图结构中的依赖关系。为实现此目的，传统的按行和列（j, j'）枚举的索引方案必须重写，以通过索引 k 寻址 2 * n + 1 条次对角线。每条次对角线中的 n 个条目由不同的线程 q 处理。所述方案可以通过循环顺序访问三条连续的次对角线，在线性内存中实现。

让我们开始编码。清单 7.28 展示了 DTW 算法的内核签名和初始化阶段。首先，我们定义块标识符 blid，它枚举主题序列（每个块一个 DTW 得分），以及局部线程标识符 tid，它用于在第 12-13 行寻址对角线上的单元。其次，定义常量 lane 以便于索引，并调整偏移量 base 以使用块标识符而不是全局线程标识符（参见第 16-17 行）。第三，我们使用 extern 和 __shared__ 关键字预留三条共享内存车道（参见第 20 行）。共享内存的大小将稍后作为内核启动参数指定。随后，车道被初始化为无穷大，除了第一个条目（左上角单元）设置为零（参见第 20-31 行）。最后，我们在第 34 行使用块级屏障同步线程块内的所有线程。此步骤至关重要，因为我们希望确保在继续进行得分矩阵松弛之前，所有线程都已完成初始化。请注意，当使用 32 个或更少线程时，对 __syncthreads() 的调用是多余的，因为在 CUDA 8 之前，warp 内的所有线程始终是同步的。从 CUDA 9 及其新的协作组范式开始，这不再保证。因此，我们强烈建议在未来代码中始终显式同步线程！

```
template <
typename Index_t,
typename value_t> __global__
```





```cpp
void DTW_wavefront_kernel(
    value_t * Query, // pointer to the query
    value_t * Subject, // pointer to the database
    value_t * Dist, // pointer to the distance
    index_t num_entries, // number of time series (m)
    index_t num_features) // number of time ticks (n)
{
    // compute block and local thread identifier
    const index_t blid = blockIdx.x;
    const index_t thid = threadIdx.x;

    // calculate lane length and time series offset
    const index_t lane = num_features;
    const index_t base = blid * num_features;

    // define score matrix in shared memory
    extern __shared__ value_t cache[];
    value_t * penalty = cache;

    // initialization score matrix with infinity
    for (index_t l = thid; l < lane; l += blockDim.x) {
        penalty[0 * lane + l] = INFINITY;
        penalty[1 * lane + l] = INFINITY;
        penalty[2 * lane + l] = INFINITY;
    }

    // upper left corner set to zero
    penalty[0 * lane + 0] = 0;

    // force all threads within a block to synchronize
    __syncthreads();
}
```

清单 7.28: 利用共享内存初始化波前DTW内核。

此时，我们可以开始放松得分矩阵。2*(n + 1) – 1 条对角线车道使用索引 k 进行枚举。接下来，需要计算循环车道索引：当前车道 k%3 表示为 target_row，前一行 (k – 1)%3 表示为 source_row，再前一行 (k – 2)%3 表示为 before_row。建议使用三元条件语句（ ? ）( : ），因为它减少了取模运算的次数，并且可以轻松由编译器优化。通过将 target_row 的初始化移到外层循环之外，可以进一步减少昂贵的取模运算次数。第 47 行的内层循环使用长度为 blockDim.x 的块循环分布，以索引 l 枚举单元。循环体包含四个步骤。首先，在第 50–51 行计算传统索引 (j, j')，以便在后续阶段访问时间序列条目。其次，确定索引组合 (k, l) 是否对应得分矩阵中的有效位置 (j, j')（参见第 54 行）。第三，如果单元位于得分矩阵内部，则确定索引组合 (j, j') 的残差值；否则将其设置为无穷大。第四，对角线内的单元使用图 7.18 所示的访问模式并发更新。第 73 行的块屏障确保在进入下一条对角线之前，车道内的所有单元都已更新。最后，我们将得分矩阵右下角单元中存储的结果写下来（参见第 77 行）。

```cpp
// relax diagonals
for (index_t k = 2; k < 2 * lane - 1; k++) {
  // compute cyclic lane indices
  const index_t target_row = k % 3;
  const index_t before_row = target_row == 2 ? 0 :
                             target_row + 1;
  const index_t source_row = before_row == 2 ? 0 :
                             before_row + 1;

  // each thread updates one cell
  for (index_t l = thid; l < lane; l += blockDim.x) {
    // compute traditional indices (j, j') from (k, l)
    const index_t j = k - l;
    const index_t jp = l;

    // determine if indices are outside of score matrix
    const bool outside = k < l || j == 0 || j >= lane;

    // compute the residue Q(.,l-1) - S'((i,l)) - j'(-1)
    const value_t residue = outside ? INFINITY :
                            Query[j - 1] - Subject[base + j - 1];

    // concurrently relax the cell
    const index_t bfr_off = before_row * lane;
    const index_t src_off = source_row * lane;
    const index_t trg_off = target_row * lane;

    penalty[trg_off + l] = outside ? INFINITY :
                           residue + min(penalty[bfr_off + l - 1],
                                         min(penalty[src_off + l - 1],
                                               penalty[src_off + l]));
  }

  // force all threads within a block to synchronize
  __syncthreads();
}

const index_t last_diag = (2 * num_features) % 3;
dist[blid] = penalty[last_diag * lane + num_features - 1];
}
```

清单 7.29: 利用共享内存的波前DTW内核中的主计算。

内核调用需要修改，为每个数据库条目生成一个线程块。此外，我们还需要调整共享内存大小。

```cpp
uint64_t threads = 32;
uint64_t sh_mem = 3 * (num_features + 1) * sizeof(float);
DTW_wavefront_kernel<<<num_entries, threads, sh_mem>>>
    (Data, Data, Dist, num_entries, num_features);
```

由于放松单元的数量增加，940 ms 的执行时间高于朴素内核的 630 ms。然而，该内核现在可以处理长度为 n = 4095 的时间序列，而朴素内核的最大长度限制为 n = 191。

## 并发调度与银行冲突

在对波前内核进行进一步优化之前，让我们简要分析一下测得的执行时间。尽管波前内核更新的单元数量是双倍，但它仅比使用共享内存的朴素内核慢 1.5 倍。通常，很难确定导致预估运行时间偏差的一个明确原因，因为现代 GPU 是复杂的动态系统，无法用简单的性能模型来描述。然而，我们可以根据频繁的观察做出合理的推测。

例如，我们知道，如果块调度器提供了足够的执行资源，它可能会将多个线程块分配到同一个 SM 上。朴素内核需要大约 33 KB 的共享内存来存储每个处理的 32 个时间序列的两条长度为 129 的车道。因此，共享内存少于 66 KB 的 SM 无法同时处理两个块。Pascal 架构每个 SM 仅具有 64 KB 的共享内存，而某些 Maxwell GPU（例如 GM200）则提供高达 96 KB。因此，如果超过物理提供内存的一半，我们可能会遇到大约两倍的性能损失。可以通过以下方式验证这个理论模型。从一个完全不使用共享内存的内核开始，我们通过 extern __shared__ dummy[] 在内核中定义一个共享内存数组。现在我们可以测量不同共享内存大小下内核的执行时间。如果增加暂存内存的数量，内核的性能将单调下降。波前内核占用的共享内存少于 2 KB，允许在同一个 SM 上并发执行多达 24 个块。由于这种更高的并行度，我们预计运行时间会减少。

适当的内存访问模式是共享内存性能的另一个方面。自 Fermi 架构发布以来，暂存内存被组织为 32 个内存银行，以块循环方式分配给其条目，即，对位置 k 处存储的四字节字的读写由内存银行 k%32 处理。因此，如果 warp 中两个或多个线程访问同一个银行，内存访问将被串行化，导致性能下降。例外情况是 warp 中所有线程都访问同一个共享内存地址，这通过广播高效处理。例如，考虑使用四字节银行宽度处理存储在共享内存中的八字节字（例如 int64_t 或 double）的情况。线程 0 从内存银行零加载低四字节，从内存银行一加载高位部分。类似地，线程 1 从内存银行二和三加载，依此类推。在同一个 warp 中，线程 16 也使用内存银行零和一，从而导致所谓的银行冲突。幸运的是，从 Kepler 架构开始，我们可以通过 cudaDeviceSetSharedMemConfig() 在整个设备上或通过 cudaFuncSetSharedMemConfig() 在每个内核基础上重新配置内存银行的宽度为四或八，使用以下参数：

- cudaSharedMemBankSizeDefault (使用设备默认值)
- cudaSharedMemBankSizeFourByte (4 B)
- cudaSharedMemBankSizeEightByte (8 B)




为了解决这个问题。请注意，在Kepler之前，编写处理八字节字的无银行冲突算法是不可能的。采用共享内存的朴素DTW内核以c = 2的偏移量存储分数矩阵的两个车道。(128+1) * 2 = 258个条目。因此，我们以步长为2访问内存银行，因为线程0对M[0, 0]条目使用内存银行(0+c)%32 = 0，线程1使用内存银行(1 + c)%32 = 3，依此类推。相比之下，波前内核同时访问共享内存中的连续条目，避免任何银行冲突。总之，波前内核具有更小的共享内存占用，这允许在同一SM上并发执行多个线程块，并且进一步采用更好的内存访问模式。

调整共享内存的另一种可能性也不应不予提及。CUDA允许减少手动维护的共享内存以支持L1缓存，两者共享芯片上的相同晶体管。可以使用cudaDeviceSetCacheConfig()全局配置scratchpad到L1的比率，或使用cudaFuncSetCacheConfig()在每个内核级别配置。首选比率（scratchpad / L1）的可能参数如下：

- cudaFuncCachePreferNone (使用设备默认值)
- cudaFuncCachePreferShared (48 KB / 16 KB)
- cudaFuncCachePreferL1 (16 KB / 48 KB)
- cudaFuncCachePreferEqual (32 KB / 32 KB)

请注意，如果指定的比率无法实现共享内存的大小，CUDA会忽略您的配置。这种优化级别很少影响整体性能，因此不建议在程序早期开发阶段使用它。关于银行冲突也可以做出类似的说明。一般来说，设计无银行冲突算法是可取的，但这并不保证能产生最优代码。例如，如果我们转置朴素内核的共享内存布局（类似于局部内存）以避免银行冲突，我们最终会得到一个更慢的实现。

## 纹理内存和常量内存

我们现在优化波前内核，以利用CUDA支持GPU的高级缓存机制来超越朴素变体。由于其原始目的，GPU专门用于高效处理图形。场景渲染的一个重要方面是纹理的线性、双线性和三线性（重新）插值。从编程角度来看，纹理可以描述为表现出空间局部性属性的多维数组。例如，2D纹理T的纹理元素（texel）应在两个维度上高效访问，即，读取条目T[i, j]、T[i, j + 1]和T[i + 1, j]的延迟应大约相同，因为它们在邻域中编码相似的视觉特征。然而，我们已经知道T[i, j]和T[i, j + 1]很可能位于同一缓存行中，而T[i, j]和T[i + 1, j]则存储得相距较远。针对这一点，CUDA支持的GPU提供了基于硬件的纹理插值机制，利用智能缓存策略。此外，纹理可以在分数纹素位置使用基于硬件的双线性插值进行评估，或自动将强度值映射到归一化区间[0, 1]。虽然在我们的示例中未使用，但这两个特性都可以用于在插值任务中节省一些Flop/s。DTW的波前实现可以从纹理内存中受益，因为我们在遍历对角线时以随机顺序访问查询和主体。

纹理在编译时定义，可以在运行时绑定到数组。请注意，CUDA在数组和线性内存之间做出了微妙的区别——在本章中，我们将线性内存和数组这两个术语混用。更多细节可以在CUDA编程指南[4]中找到。绑定到线性内存的允许纹素最大数量在1D情况下为2^27，在2D情况下为65,000^2，在3D情况下为4096^3。在以下内容中，我们将把1D纹理绑定到存储在数组`float * Data`中的主体数据库。首先，我们必须将纹理本身声明为静态全局变量：

```
texture<float, 1, cudaReadModeElementType> tSubject;
```

一般来说，`texture<DataType, Type, ReadMode>`的模板参数指定如下：

- DataType: 基本32位类型，例如`float`或`int`
- Type: 维度，可以是1、2或3（可选：默认值=1）
- ReadMode: 模式，可以是`cudaReadModeElementType`（原样传递数据）或`cudaReadModeNormalizedFloat`（将整数类型映射到区间[0, 1]）（可选：默认值=`cudaReadModeElementType`）

在文档主体中声明后，我们现在可以在主函数中使用以下方式在运行时绑定纹理：

```
cudaBindTexture(0, tSubject, Data, sizeof(float)*num_entries*num_features);
```

第一个参数是类型`size_t *`的指针，存储我们忽略的偏移量。其余参数指定声明的纹理对象、指向线性内存的地址及其相应的字节大小。请注意，在我们的示例中，我们在数据库中存储了`m = 2^20`个时间序列，每个长度为`n = 128 = 2^7`，正好得到2^27个纹素。纹理可以通过调用`cudaUnbindTexture()`来解绑。波前内核的签名略有修改：我们只需删除指向`Subject`的指针，因为纹理对象在整个设备上可见。

```
template <
    typename index_t,
    typename value_t> __global__
void DTW_wavefront_tex_kernel(
    value_t * Query, // pointer to the query
    value_t * Dist, // pointer to the distance
    index_t num_entries, // number of time series (m)
    index_t num_features) // number of time ticks (n)
{
    // basically the wavefront kernel with the exception
    // that we substitute the expression in Line 58
    // (Subject[base+j-1]) with tex1Dfetch(tSubject, base+j-1)
}
```

清单7.30：利用纹理内存的波前DTW内核。

最后，我们必须修改波前内核的主体（第58行），通过`tex1Dfetch(tSubject, base+j-1)`访问主体数据库中的条目，而不是使用`Subject[base+j-1]`。内核调用与非优化波前内核相同，只是缺少参数`Subject`。运行时间测量显示，使用纹理内存将运行时间从940 ms降低到900 ms。对于n = 128，这种4%的运行时间改进相当微不足道。然而，对于更高的n值，如[1]所示，我们可以获得合理的改进。此外，这种优化基本上是免费的，因为它只依赖于源代码的微小修改：从技术上讲，甚至不需要删除指向Subject的指针，因为它无论如何都已定义。

如果采用所谓的常量内存，可以追求更强大的缓存策略。CUDA支持的GPU提供了在全局内存中存储最多48 KB的高度缓存只读存储的可能性。由于其大小较小，我们只能存储有限数量的信息，这些信息可以在内核执行期间在整个设备上访问。典型用例包括分发运行时常量，这些常量指定算法的特征，例如Lp-范数的指数或弹性匹配算法中的间隙惩罚。实际上，CUDA使用常量内存将内核参数广播到所有线程块。在我们的实验中，我们将缓存长度为n = 128的查询，因为它被每个线程块频繁访问。

类似于纹理内存，常量内存必须在编译时全局声明，并且可以在运行时更改。在我们的示例中，我们在程序的include部分之后直接声明内存：

```
__constant__ float cQuery[12*1024];
```

不幸的是，我们必须在编译时知道大小，因此我们决定取最大值。如果我们确定不想处理更长的查询，我们可以将大小硬编码为n = 128。随后，我们必须将查询（在这里对应主体数据库中的第一个时间序列）从设备数组`float * Data`复制到主函数中的cQuery：

```
cudaMemcpyToSymbol(cQuery, Data, sizeof(value_t)*num_features);
```

原始波前内核的最终修改很简单：我们只需将对Query[j - 1]的访问替换为cQuery[j - 1]。请注意，类似于纹理内存，我们不必将cQuery作为内核参数传递，因为它在整个设备上可见

```
template <
    typename index_t,
    typename value_t> __global__
void DTWwavefront_const_kernel(
    value_t * Subject,        // pointer to the subject
    value_t * Query,          // pointer to the distance
    index_t num_entries,      // number of time series (m)
    index_t num_features) {   // number of time ticks (n)
    // basically the wavefront kernel with the exception
    // that we substitute the expression in Line 58
    // Query[j - 1] with cQuery[j - 1]
}
```

清单7.31：利用常量内存的波前DTW内核。

内核调用与非优化波前内核相同，只是缺少参数Query。相应的内核运行时间仅为510 ms，而非优化变体为940 ms，仅通过源代码的微小修改就实现了近乎双倍的性能。




我们甚至可以比简单的共享内存方法（执行时间为 640 ms）快出近 20%。请注意，我们可以在同一个内核中结合使用常量内存和纹理内存；然而，运行时间的减少几乎难以察觉。总之，使用常量内存的波前内核明显快于所有基于简单松弛方案的前述内核，并且进一步支持处理相当长的查询。

### 7.5 OPTIMIZATION GUIDELINES

本节简要总结了优化方法和执行时间，以便得出可能帮助你优化代码的一般规则。此外，我们还讨论了本示例未涵盖的其他可能优化技术。主要的核心观点是，一切都关乎高效的内存利用。GPU 提供了大量的 FLOPs，然而，如果我们忽略附加内存的特性，就无法从中获益。因此，我们必须确保计算单元有任务可执行，并在等待数据时不浪费其潜力。这可以总结如下：

> "Computation in vacuum is futile."
> "真空中的计算是徒劳的。"

从 CPU 上执行时间约为 90 秒的顺序算法开始，我们观察到，在 32 个 CPU 核心上采用简单的粗粒度任务并行化方案几乎可以线性扩展。然而，当直接将算法移植到 GPU 时，由于非合并内存访问模式，我们观察到性能下降了大约一个数量级。然而，如果我们重新组织内存布局，使用局部内存或全局内存中的转置索引方案来允许合并内存访问，我们就可以实现可比的性能。此外，通过为评分矩阵使用共享内存，我们可以显著加快内核速度。

> "Ensure your access pattern is coalesced. If not – make it so."
> "确保你的访问模式是合并的。如果不是——那就使其合并。"

由于共享内存大小较小，其使用带来了严格的限制。可以通过使用细粒度并行化策略来解决这一问题，该策略将任务分配给整个线程块，而不是为每个任务使用一个线程。这种方法可能会显著减少算法的共享内存占用，但其缺点在于我们必须并行化任务本身。不幸的是，这需要像波前内核中所示那样对源代码进行完全重构。此外，细粒度并行化方案可能并不明显，或者在最坏的情况下完全未知。因此，必须花费相当的时间来发现核心算法中细粒度并行化的潜力。

> "Fine-grained parallelization is better than coarse-grained parallelization."
> "细粒度并行化优于粗粒度并行化。"

我们采用了高级缓存策略，通过为频繁访问的数据使用纹理内存或常量内存来进一步提升性能。我们观察到，如果在整个设备上反复读取相同的数据，常量内存是值得使用的。纹理内存可以用于利用数据访问的空间局部性，然而，只有当我们利用高维纹理的硬件插值功能时，才能期望运行时间有合理的改进。

请注意，本书仅涵盖了可用内存类型的一小部分。其他类型（如表面内存、分层纹理或 CUDA 数组）在 CUDA 编程指南 [4] 中有文档记录。我们强烈建议定期阅读提供的文档，因为每个 GPU 世代都会引入可能显著加速你算法的新指令。

> "Do not rely on theoretical approximations – experiment with novel techniques."
> "不要依赖理论近似——尝试新技术。"

最后，让我们指出，我们可以通过使用每个 SM 中大量的寄存器来存储评分矩阵，而不是使用共享内存，从而进一步优化波前内核。弹性匹配算法的最先进实现实际上会在寄存器中展开多个次对角线的松弛，从而实现更快的执行时间 [15]。类似地，下一章将向你展示如何在 warp 中高效地在线程之间共享信息，而无需共享内存。

### 7.6 ADDITIONAL EXERCISES

- 1. 编写一个 CUDA 程序，计算存储在主机数组 `float * x` 和 `float * y` 中的两个向量 $x, y \in \mathbb{R}^n$ 的和。将相应内核和内存传输的执行时间与在单个 CPU 核心上运行的顺序程序进行比较。你的 CUDA 并行化有益吗？

- 2. 设 $x = (x_0, x_1, x_2, x_3) \in \mathbb{R}^4$ 为四维空间中的任意向量，相应地
  $$v = \begin{pmatrix} x^{(0)}, \dots, x^{(n-1)} \end{pmatrix} = \begin{pmatrix} (x_0^{(0)}, \dots, x_3^{(0)}), \dots, (x_0^{(n-1)}, \dots, x_3^{(n-1)}) \end{pmatrix} \in \mathbb{R}^{4n}$$
  为 $n \in \mathbb{N}$ 个向量的数组。我们的目标是分别归一化每个向量 $x^{(k)}$：
  $$\hat{x}: \mathbb{R}^4 \to S^3 \subset \mathbb{R}^4, x \mapsto \hat{x} := \frac{x}{\sqrt{x_0^2 + x_1^2 + x_2^2 + x_3^2}} \text{ 使得 } \|\hat{x}\| = 1 .$$

  在实践中，向量数组 $v$ 由长度为 $4 \cdot n$ 的 `float` 数组给出。此任务的一个重要应用是将 Hamilton 四元数归一化为单模，以表示三维欧几里得空间中的旋转。在以下内容中，我们将使用 $n$ 个 CUDA 线程来完成此任务。你的实现应使用多个块，并适用于任意数量的向量 $n$。

  - (i) 编写一个简单的 CUDA 内核，使用 $n$ 个线程归一化 $n$ 个向量。

  - (ii) 做同样的事情，但将输入数组 `float * v` 视为结构体数组 `float4 * V`。为此，使用 `float4` 数据类型一次读取四个值。运行时间是否受影响？

  - (iii) 在 CUDA 文档中查找数学函数 `rsqrt` 和 `rsqrtf`。你可以使用它们来加速你的实现吗？

  - (iv) 提出另一种优化，实现它并测量运行时间。为这个专用任务使用 GPU 是否有益？证明你的观点。

- 3. 设 $A, B \in \mathbb{R}^{n \times n}$ 为两个可以通过转置相互映射的方阵，即 $A = B^T$，在坐标中显式表示为：
  $$A_{ij} = B_{ji}^T = B_{ji} \quad \text{对所有 } i, j \in \{0, \dots, n-1\} \text{ 成立} .$$
  假设 $A$ 和 $B$ 适合存储在全局内存中，那么我们可以根据 $A$ 计算 $B$ 或反之。我们的目标是使用 $\mathcal{O}(n^2)$ 个 CUDA 线程将 $A$ 的转置版本存储在 $B$ 中。你的实现应使用多个块，并适用于任意矩阵长度 $n$。

  - (i) 编写一个简单的 CUDA 内核，在二维网格中使用 $n^2$ 个线程转置 $A$。

  - (ii) 设 TILE $\in \{1, 2, 4, 8, 16\}$ 为 $A$ 中子矩阵的长度，且 $n = \text{TILE} \cdot k$ 对某些 $k \in \mathbb{N}$ 成立。编写一个 CUDA 内核，使用 $n^2/\text{TILE}^2$ 个线程，使得一个线程转置具有 TILE$^2$ 个条目的子矩阵。你的实现应适用于上述所有 TILE 选项。哪个变体性能最好？解释你的观察。

  - (iii) 假设 TILE = 4，即一个 tile 有 16 个条目。使用四个 float4 结构体在 CUDA 线程中存储 16 个条目。之后，使用六次 float 值交换转置存储在四个 float4 结构体中的 $4 \times 4$ 子矩阵。最后，使用四次 float4 结构体写入将转置的子矩阵写入 $B$ 的相应部分。用草图可视化索引方案。

  测量三种所述实现的执行时间。哪一个性能最好？解释你的观察。

- 4. 重新审视 Listing 7.13 中用于高效计算协方差矩阵的基于共享内存的内核。

Listing 7.13.

$$C_{jj'} = \frac{1}{m} \sum_{i=0}^{m-1} \overline{D}_{ij}^{(i)} \cdot \overline{D}_{ij'}^{(i)} = \frac{1}{m} \sum_{i=0}^{m-1} \overline{D}_{ji}^T \cdot \overline{D}_{ij'} \quad \text{对所有 } j, j' \in \{0, \dots, n-1\} \text{ 成立} .$$

调整代码，使其适用于两个任意形状矩阵 $A$ 和 $B$ 的乘法，使得 $C = A \cdot B$。讨论涉及矩阵的内存布局。你能保证对 $A$ 和 $B$ 都进行合并访问吗？

- 5. 背包问题描述了一个优化任务，其中小偷试图将 $n$ 个对象 $i \in \{0, \dots, n-1\}$（价值为 $V[i]$，重量为 $W[i]$）装入容量有限的容器 $c$ 中。对于每个对象 $i$，小偷可以决定是否拿走它或将其留下。目标是在不违反容量约束的情况下最大化所选对象的累积价值。从数学上讲，我们感兴趣的是在所有子集 $\mathcal{J} \subseteq \mathcal{I} := \{0, \dots, n-1\}$ 中找到最优子集 $\mathcal{J}^* \subseteq \mathcal{I}$，使得

$$\mathcal{J}^* := \text{argmax}_{\mathcal{J} \subseteq \mathcal{I}} \sum_{j \in \mathcal{J}} V[j] \quad \text{受限于：} \quad \sum_{j \in \mathcal{J}} W[j] \le c \text{ .}$$

对于仅整数重量，存在一种伪多项式算法，它借助动态规划在 $\mathcal{O}(n \cdot c)$ 时间和空间内解决这个 NP-完全问题。为此，一个大小为 $(n+1) \times (c+1)$ 的矩阵 $M$ 被初始化为零，并使用以下代码逐步松弛：

```c
unsigned int M[n+1][c+1]; // filled with zeros
M[0][i], M[n][i]; // weights
for (size_t i = 1; i < n+1; i++) {
    for (size_t j = 0; j < c+1; j++) {
        if (M[i-1] == j)
            M[i][j] = max(M[i-1][j], M[i-1][j-W[i-1]]+V[i-1]);
        else
            M[i][j] = M[i-1][j];
    }
}
```





最优累积值存储在 M[n, c] 中。我们的目标是使用多个线程块编写高效的 CUDA 并行化。

- (i) 讨论矩阵 M 中各个条目之间的依赖关系。哪些单元格可以独立更新？是否存在全局屏障？如果是，如何在 CUDA 支持的 GPU 上强制执行全局同步？
- (ii) 实现你提出的方法。使用共享、常量或纹理内存是否有益？对多种实现进行基准测试并创建适当的图表。
- (iii) 上述算法的渐近时间复杂度和内存消耗为 O(N · C)。利用你在 (i) 中的考虑，提供一个仅使用 O(C) 个单元来计算结果的线性内存算法。实现你的方法。

## REFERENCES

## 参考文献

- [1] Donald J. Berndt, James Clifford, 使用动态时间规整在时间序列中查找模式，载于：KDD Workshop，1994 年，第 359–370 页。
- [2] Thomas H. Cormen 等，算法导论，第 3 版，MIT 出版社，2009 年。
- [3] NVIDIA 公司，CUDA，并行编程和计算平台，https://developer.nvidia.com/cuda-zone（访问日期：10/12/2015）。
- [4] NVIDIA 公司，CUDA 编程指南版本 8.0，http://docs.nvidia.com/cuda/cuda-c-programming-guide/，2016 年（访问日期：09/25/2016）。
- [5] NVIDIA 公司，GeForce 256，世界上第一款 GPU，http://www.nvidia.com/page/geforce256.html（访问日期：10/12/2015）。
- [6] NVIDIA 公司，NVLink 高速互连：应用性能（白皮书），http://www.nvidia.com/object/nvlink.html，2014 年（访问日期：09/25/2016）。
- [7] NVIDIA 公司，Thrust 并行算法和数据结构库，https://developer.nvidia.com/thrust（访问日期：10/12/2015）。
- [8] Richard O. Duda, Peter E. Hart, David G. Stork, 模式分类，第 2 版，Wiley-Interscience，ISBN 0471056693，2000 年。
- [9] Khronos 组，OpenCL，异构系统并行编程的开放标准，https://www.khronos.org/opencl/（访问日期：10/12/2015）。
- [10] 转译成像组，NiftyReg：使用 CUDA 进行医学图像配准，http://cmictig.cs.ucl.ac.uk/wiki/index.php/NiftyReg（访问日期：10/12/2015）。
- [11] C. Hundt, B. Schmidt, E. Schömer，流式时间序列数据中子序列的 CUDA 加速排列，载于：2014 年第 43 届国际并行处理会议，2014 年，第 10–19 页。
- [12] Mohammed Waleed Kadous，学习多变量时间序列的可理解描述，载于：Ivan Bratko, Saso Dzeroski (编)，第 16 届国际机器学习会议 (ICML-99) 论文集，Morgan Kaufmann，1999 年，第 454–463 页。
- [13] David B. Kirk, Wen-mei W. Hwu，编程大规模并行处理器：实践方法，第 2 版，Morgan Kaufmann 出版社，旧金山，CA，美国，2013 年。
- [14] Jeff Larkin, James Bayer，比较 OpenACC 2.5 和 OpenMP 4.5，载于：NVIDIA GPU 技术大会，2016 年，http://on-demand.gputechconf.com/gtc/2016/presentation/s6101-jeff-larkin-bayer-comparing-open-acc-openmp.pdf（访问日期：10/12/2016）。
- [15] Yongchao Liu, Bertil Schmidt，CUSHAW2-GPU：使用 GPU 计算实现更快的带间隙短读比对，IEEE Design & Test 31 (1) (2014) 31–39，http://dx.doi.org/10.1109/MDAT.2013.2284198。
- [16] Ziwei Liu 等，野外深度学习面部属性，载于：国际计算机视觉会议 (ICCV) 论文集，2015 年，http://mmlab.ie.cuhk.edu.hk/projects/CelebA.html（访问日期：09/25/2016）。
- [17] OpenACC 组织，OpenACC，加速器指令，http://www.openacc.org/（访问日期：10/12/2015）。
- [18] Oxford Learner's Dictionaries：单词 'exact' 的词条，http://www.oxfordlearnersdictionaries.com/definition/english/exact_1（访问日期：10/12/2015）。
- [19] H. Sakoe, S. Chiba，口语单词识别的动态规划算法优化，IEEE 语音、语音和信号处理交易 26 (1) (1978) 43–49，http://dx.doi.org/10.1109/TASSP.1978.1163053。
- [20] Christian Szegedy 等，使用卷积进行更深入的学习，载于：IEEE 计算机视觉和模式识别会议论文集，2015 年，第 1–9 页。

## 8 高级 CUDA 编程

## 8 高级 CUDA 编程

## Abstract

## 摘要

在最近的过去，CUDA 已成为编程大规模并行加速器的主要框架。NVIDIA 估计 2016 年 CUDA 安装数量将超过一百万。此外，随着深度学习的兴起，这一数字预计在可预见的未来将以指数级速度增长。因此，广泛的 CUDA 知识是高性能计算领域每个程序员的基本追求。上一章重点介绍了基本编程模型和现代 GPU 的内存层次结构。我们已经看到，正确的内存利用是获得高效代码的关键。虽然上一章的示例侧重于线程级实现，但我们现在研究 warp 级并行化和原子函数的高效使用。这两种技术结合可实现进一步的代码优化。此外，我们使用流讨论了单 GPU 和多 GPU 场景中通信和计算的重叠。我们以简要讨论 CUDA 9 及其新特性作为本章的结尾。

## Keywords

## 关键词

CUDA, GPU, Warp 内置函数, 原子操作, Z-归一化, 比较并交换循环, 并行前缀扫描, 多 GPU, CUDA 流, 异步内存传输, 动态并行, CUDA 感知 MPI

## CONTENTS

## 目录

- 8.1 Warp 内置函数和原子操作（并行归约） ........................ 288
- 分段并行归约 .................................................................... 288
- 全局并行归约 ........................................................................... 292
- 任意原子操作 ........................................................................ 294
- 展望 ..................................................................................................... 295
- 8.2 利用多个 GPU 和流（牛顿迭代） ............................ 296
- 牛顿迭代 ...................................................................................... 296
- 利用多个 GPU ............................................................................ 299
- 交错通信和计算 ........................................................................ 302
- 多个 GPU 上的流式计算 ........................................................ 305
- 8.3 展望 ................................................................................................ 307
- 统一内存 ............................................................................................ 307
- 动态并行 ..................................................................................... 308
- 协作组 ...................................................................................... 308
- Tensor Core ................................................................................................ 309
- GPU 集群上的分布式计算 ........................................................ 309
- 8.4 附加练习 .................................................... 309
- 参考文献 .................................................................... 312

### 8.1 WARP INTRINSICS AND ATOMIC OPERATIONS (PARALLEL REDUCTION)

### 8.1 Warp 内置函数和原子操作（并行归约）

Up to this point, we have used registers to exclusively store state variables such as indices or intermediate values. This section shows you how to use the enormous amount of registers per SM as data storage. Historically, registers have been designed as thread-local memory that can exclusively be manipulated in the scope of a single thread. Since 32 threads within a warp are concurrently executed in lock-step manner, one might want to share information between them. The traditional approach would employ shared memory for inter-thread communication. Starting from the Kepler generation, CUDA introduced so-called warp intrinsics to achieve the same. They offer two advantages: firstly, they communicate more efficiently and secondly we can save valuable space in shared memory which can be now used to cache other quantities. Another important technique allowing for the concurrent access of memory without race-conditions is the use of atomic operations. Throughout the rest of this section we will demonstrate both techniques in detail.

到目前为止，我们一直使用寄存器专门存储状态变量，例如索引或中间值。本节将向您展示如何将每个 SM 中大量的寄存器用作数据存储。从历史上看，寄存器被设计为线程本地内存，只能在单个线程的范围内操作。由于 warp 中的 32 个线程以同步步调并发执行，人们可能希望在它们之间共享信息。传统的方法将使用共享内存进行线程间通信。从 Kepler 架构开始，CUDA 引入了所谓的 warp 内置函数来实现同样的目的。它们提供两个优势：首先，它们通信更高效；其次，我们可以节省宝贵的共享内存空间，这些空间现在可以用于缓存其他量。另一种允许在没有竞争条件的情况下并发访问内存的重要技术是使用原子操作。在本节的其余部分，我们将详细演示这两种技术。

### SEGMENTED PARALLEL REDUCTION

### 分段并行归约

In the following, we develop a simple algorithm for parallel reduction based on warp intrinsics. Assume you want to process a data matrix \( D_{ij} = S_j^{(i)} \) storing \( m \) one-dimensional time series of fixed length \( n \). The index \( i \) enumerates the time series and \( j \) denotes the time ticks. A popular preprocessing technique in the field of time series data mining is \( z \)-normalization which adjusts the mean and variance of each sequence

\( z(S_j^{(i)}) = \frac{S_j^{(i)} - \mu^{(i)}}{\sigma^{(i)}} \) . (8.1)

where \( \mu^{(i)} \) and \( \sigma^{(i)} \) are the individual means and standard deviations of each of the \( m \) time series. Note that a similar technique is applied during batch normalization of deep neural networks [12]. Afterwards, each time series has vanishing mean and unit variance. Z-normalization is usually applied to remove offsets and variability in amplitudes in order to allow robust classification in a subsequent phase. A traditional fine-grained parallelization approach would process one time series per thread block. The corresponding sums could be evaluated in shared memory using parallel reduction

\( \mu^{(i)} = \frac{1}{n} \sum_{j=0}^{n-1} S_j^{(i)} \text{ and } \sigma^{(i)} = \sqrt{\frac{1}{n-1} \sum_{j=0}^{n-1} (S_j^{(i)} - \mu^{(i)})^2} \) . (8.2)

Note that a coarse-grained parallelization scheme where each thread processes one time series is also conceivable. However, you would have to transpose the data matrix to guarantee coalesced memory accesses. Here, we can achieve the same without transposition. For the sake of simplicity, assume that \( n = 32 \) such that we can process all time ticks within a single warp. Our to be implemented algorithm can be split into four phases:

在以下内容中，我们将基于 warp 内置函数开发一个简单的并行归约算法。假设您想要处理一个数据矩阵 \( D_{ij} = S_j^{(i)} \)，该矩阵存储了 \( m \) 个固定长度 \( n \) 的一维时间序列。索引 \( i \) 枚举时间序列，\( j \) 表示时间点。时间序列数据挖掘领域中一种流行的预处理技术是 \( z \)-归一化，它调整每个序列的均值和方差

\( z(S_j^{(i)}) = \frac{S_j^{(i)} - \mu^{(i)}}{\sigma^{(i)}} \) . (8.1)

其中 \( \mu^{(i)} \) 和 \( \sigma^{(i)} \) 分别是每个 \( m \) 个时间序列的个体均值和标准差。请注意，类似的技术在深度神经网络的批量归一化 [12] 中也有应用。之后，每个时间序列都具有消失的均值和单位方差。Z-归一化通常用于消除偏移和幅度变异性，以便在后续阶段允许强健的分类。传统的细粒并行化方法将每个线程块处理一个时间序列。相应的求和可以在共享内存中使用并行归约进行评估

\( \mu^{(i)} = \frac{1}{n} \sum_{j=0}^{n-1} S_j^{(i)} \text{ and } \sigma^{(i)} = \sqrt{\frac{1}{n-1} \sum_{j=0}^{n-1} (S_j^{(i)} - \mu^{(i)})^2} \) . (8.2)

请注意，每个线程处理一个时间序列的粗粒并行化方案也是可以设想的。但是，您将不得不转置数据矩阵以保证合并的内存访问。在这里，我们可以在不转置的情况下实现相同的效果。为简单起见，假设 \( n = 32 \)，这样我们可以在单个 warp 中处理所有时间点。我们要实现的算法可以分为四个阶段：



![](img/060e94bd0995d0022741c9074160fafb_290_0.png)

图 8.1
在大小为 8 的 warp 中进行并归约的示例。在每个 log2(8) = 3 次迭代 k 中，我们将步长为 8/2^(k+1) 的两个值合并。最终结果存储在线程 0 的寄存器中。

- 1. warp 中的每个线程 j 将其对应的值 $S_j^{(i)}$ 加载到寄存器中。
- 2. 对寄存器执行全归约以计算平均值 $\mu^{(i)}$。
- 3. 在寄存器中再次执行全归约以计算 $\sigma^{(i)}$。
- 4. 最后，对寄存器中的每个条目进行归一化并将其写回全局内存。

步骤 2 和 3 利用所谓的 warp 内置函数来完成，这些函数允许在 warp 内高效共享寄存器。最初，我们将使用传统的并归约方案实现全归约原语，随后如图 8.1 所示将结果广播到 warp 中的所有线程。之后，我们将采用另一种方法，直接在所有线程中累积结果。

在 CUDA 8 之前，步进访问可以通过 shuffle-down 指令 __shfl_down() 实现，该指令由 Kepler 架构引入。此 CUDA 8 内置操作接受三个参数：第一个对应所使用的寄存器，第二个表示步长，第三个指定长度最多为 32 的 warp 大小（可选）。

```
// CUDA 8 shuffle down
T __shfl_down(T var, unsigned int delta, int width=32)
```

请注意，从 CUDA 9 开始，内置命令 __shfl_down() 已被弃用，并由 __shfl_down_sync() 取代，因为 warp 中的线程不再隐式同步。

```
// CUDA 9 shuffle down
T __shfl_down_sync(unsigned int mask, // <- the mask is new
T var, unsigned int delta, int width=32)
```

新参数 unsigned int mask 以二进制表示形式对 warp 中参与的线程进行编码（0xFFFFFFFF 表示所有线程）。这允许使用 warp 的任意子集，而 CUDA 8 则仅限于 width 个连续线程，其中 width ∈ {1, 2, 4, 8, 16, 32}。以下封装函数同时兼容 CUDA 8 和 CUDA 9：

```
template <typename T>
__my_warp_shfl_down(T var, unsigned int delta) {
    #if defined(CUDART_VERSION) && CUDART_VERSION >= 9000
    return __shfl_down_sync(0xFFFFFFFF, var, delta, 32);
    #else
    return __shfl_down(var, delta, 32);
    #endif
}
```

另一个 shuffle 内置函数可用于读取某个线程 srcLane 的值：

```
template <typename T>
__my_warp_shfl(T var, int srcLane) {
    #if defined(CUDART_VERSION) && CUDART_VERSION >= 9000
    return __shfl_sync(0xFFFFFFFF, var, srcLane, 32);
    #else
    return __shfl(var, srcLane, 32);
    #endif
}
```

假设我们已经提供了一个指向数据矩阵 Data 的设备端指针，该矩阵使用 generate_cbf() 填充了长度 n = 32 的 CBF 数据集的实例，如清单 7.22 的主函数所示。然后我们可以按如下方式计算均值 μ<sup>(i)</sup> 的总和：

```
template <
typename index_t,
typename value_t> __global__
void znorm_kernel(
    value_t * Subject, // pointer to the subject
    index_t num_entries, // number of time series (n)
    index_t num_features) { // number of time ticks (n)
    // get thread and block identifiers
    const index_t bid = blockIdx.x;
    const index_t tid = threadIdx.x;
    const index_t base = bid*num_features;
    // 1. coalesced load of entries
    value_t v = Subject[base+tid];
    value_t x = v; // copy for later usage
    // 2a. perform a warp reduction (sum stored in thread zero)
    for (index_t offset = num_features/2; offset > 0; offset /= 2)
        x = __my_warp_shfl_down(x, offset);
    // 2b. perform the first broadcast
    value_t mu = my_warp_shfl(x, 0)/num_features;
```

清单 8.1：Z-归一化内核中的初始化。

for 循环通过使用 my_warp_shfl_down() 获取上述条目来执行并归约。在第二阶段，我们通过 my_warp_shfl() 将最终总和广播回上部条目，该函数读取线程 0 的寄存器。现在我们可以继续计算方差。这里，我们采用相同的方法，但计算的是平方残差的总和。最后，我们执行归一化并将结果写回全局内存。

```
// define the square residues
value_t y = (v-mu)*(v-mu);
// 3a. perform a warp reduction (sum stored in thread zero)
for (index_t offset = num_features/2; offset > 0; offset /= 2)
    y = my_warp_shfl_down(y, offset);
// 3b. perform the second broadcast
value_t var = my_warp_shfl(y, 0)/(num_features-1);
// 4. write result back
Subject[base+tid] = (v-mu)*cuda_rsqrt(var);
}
```

清单 8.2：Z-归一化内核中的主计算。

对 cuda_rsqrt 的调用映射到 rsqrt 的单精度或双精度变体——这是一种用于逆平方根的高效指令。通常，您可以定义重载函数，以允许将 C++ 模板与某些 CUDA 调用的 C 签名混合。

```
// __forceinline __device__
double cuda_rsqrt(const double& value) {
    return rsqrt(value);
}
// __forceinline __device__
float cuda_rsqrt(const float& value) {
    return rsqrtf(value);
}
```

清单 8.3：将 C 风格函数映射到模板化 C++。

请注意，我们可以通过使用 CUDA 8/9 指令 __shfl_xor()/__shfl_xor_sync() 来完全消除广播阶段 2b 和 3b，而无需调用上述的 __shfl_down()/__shfl_down_sync() 指令，如文献 [9] 所示。在处理更长的时间序列时，可以应用进一步的优化技术。一种明显的方法是在每个 warp 中对不同寄存器进行多个归约的堆叠。基本上，我们采用了类似的技术，在一个 warp 中同时计算均值和方差。然而，在我们的实验中，这两个归约相互依赖——一般情况会交错多个独立的归约，以便从指令并行性中获益。此外，我们可以每个块使用多个 warp 以提高 SMs 的线程占用率。不幸的是，在这种情况下，我们必须使用共享内存来在不同 warp 之间传递部分结果。

## 全局并归约

有时，人们需要累积一个巨大的数组，而不是独立地归约许多短数组。在这种情况下，我们可以采用类似的方法：最初在所有线程块中计算部分归约，随后合并结果。为此，我们基本上有两种选择。一方面，可以将部分结果存储在驻留于全局内存的辅助数组 value_t * Aux 中，随后在辅助内存上递归调用同一个内核，直到将所有贡献累积到单个内存位置。例如，在归约由 32 个线程组成的 32 个块时，我们会将块的 32 个部分结果存储在 Aux 中，随后使用一个线程块执行另一次并归约。另一方面，可以将部分贡献并发地写入单个内存位置。不幸的是，这会在存储最终结果的内存位置上引入竞态条件。

如果我们使用原子操作来保证正确结果，则可以解决此问题。CUDA 编程语言提供了一组广泛的原子指令，例如 AtomicAdd()、AtomicSub()、AtomicMin() 和 AtomicMax() [4]。上述所有命令的第一个参数均为指向全局或共享内存的指针，第二个参数为相应的值。

接下来，我们将计算大小为 length 的数组 value_t * Input 中所有条目的总和，随后使用原子操作将最终结果存储在 value_t * Output 中。该算法的工作流程包含三个阶段：

- 1. 将 Input 的所有条目加载到寄存器中。
- 2. 由单个 warp 组成的每个块执行 warp 归约。
- 3. 最后，每个 warp 将其部分结果原子地添加到 Output。

相应的实现非常直接（参见清单 8.4）。

```
template <
typename index_t,
typename value_t,
index_t warp_size=32> __global__
void global_reduction_kernel(
    value_t * Input, // pointer to the data
    value_t * Output, // pointer to the result
    index_t length) // number of entries
{
    // get thread and block identifiers
    const index_t thid = threadIdx.x;
    const index_t bid = blockIdx.x;
    const index_t base = blockDim.x;
    // store entries in registers
    value_t x = 0;
    if (base+thid < length)
        x = Input[base+thid];
    // do the Kepler shuffle
    for (index_t offset = warp_size/2; offset > 0; offset /= 2)
        x += my_warp_shfl_down(x, offset);
}
```





```cpp
// write down result
if (thid == 0)
    atomicAdd(Output, x);
}
```

清单 8.4：全局归约内核。

该内核的缺点在于每个块仅利用 32 个线程，并且还需要启动相当数量的 SDIV(length, 32) 个块。一种可适用于任意数量块及每块 warp 的解决方案可按如下实现：

- 1. 我们启动固定数量的块，每个块包含固定数量的 warp。
- 2. 所有 warp 从 Input 读取其值到寄存器中。如果 warp 用完，我们只需以循环方式读取多个值并累加，直到耗尽 length。
- 3. 每个 warp 执行并行归约，随后将最终结果原子地累加到 Output 中。

相应的源代码如清单 8.5 所示。

```cpp
template <
typename index_t,
typename value_t,
index_t warp_size=32> __global__
void static_reduction_kernel(
value_t * Input, // pointer to the data
value_t * Output, // pointer to the result
index_t length) // number of entries (n)
)
// get global thread identifier

const index_t thid = blockDim.x*blockIdx.x+threadIdx.x;

// here we store the result
value_t accum = value_t(0);

// block-cyclic summation over all spawned blocks
for (index_t i = thid; i < length; i += blockDim.x*gridDim.x)
accum += Input[i];

// reduce all values within a warp
for (index_t offset = warp_size/2; offset > 0; offset /= 2)
accum += my_warp.shfl_down(accum, offset, warp_size);

// first thread of every warp writes result
if (thid % 32 == 0)
atomicAdd(Output, accum);
}
```

清单 8.5：使用多个 warp 的全局归约内核。

需注意，所呈现的实现方法需谨慎对待。若将模板参数 value_t 选为 int32_t 或 uint32_t 等整型数据类型，则存储在 Output 中的结果始终相同，与 warp 的执行顺序无关。然而，使用 float 或 double 等浮点数据类型时，我们不能依赖加法的结合律，因为对于一般的 a、b 和 c，(a + b) + c != a + (b + c)。因此，浮点数值的数值稳定求和需要多花一些精力 [14]。

## 任意原子操作

尽管 CUDA 提供了一套全面的原子指令 [4]，但你可能会遇到需要使用不支持的操作来原子更新值的情况。假设我们定义如下结合二元运算

o : R x R, (x, y) -> x o y := x + y + x . (8.3)

随后你会在 CUDA 文档中拼命寻找原子 o 赋值。坏消息是你找不到它。好消息是，只要数据类型能放入 64 位内存中，你就可以自行实现几乎所有原子操作。这可以通过比较并交换（CAS）指令来实现，该指令可不间断地原子执行以下三个操作。

- 1. 将给定的期望值 expectation 与内存中存储的源值 source 进行比较。
- 2. 如果 expectation 和 source 两个值一致，则将 source 设置为给定的目标值 target，否则不执行任何操作。
- 3. 如果步骤 2 中的交换成功，则返回目标值 target，否则返回源值 source。

步骤 3 中的返回值可改写为三元条件语句：(expected == source) ? target : source。从概念上讲，CAS 尝试在满足我们对源位置假设的前提下交换两个值。但如何利用它来原子更新值呢？我们必须考虑到我们的期望可能是错误的，即另一个线程已更改源位置，因此交换将（并且理应）失败。我们可能需要更新期望并重新应用 CAS 操作。因此，CAS 始终需在循环中执行，直到最终成功，或者我们也可因某个条件违规而取消尝试。为演示后者，让我们人为地将 Eq. (8.3) 中的二元运算扩展为仅在 0 <= x o y < 10 时应用。总而言之，我们的目标是实现自定义函数 atomicUpdateResultBoundedByTen()。

CUDA 编程语言为三种基本整型数据类型 value_t ∈ {int, unsigned int, unsigned long long int} 提供了 CAS 原语：

```cpp
value_t atomicCAS(value_t * source_address,
    value_t expected,
    value_t target)
```

不幸的是，我们必须将任何其他能放入 32 位或 64 位的数据类型在指针层面强制转换为上述三种类型之一（即使是现代的 int32_t、uint32_t 和 uint64_t 等效类型）。例如，你可以通过 int x = (int*)(&y) 在字节级将 float y 重新解释为 int x，反之亦然。至此，我们可以实现 atomicUpdateResultBoundedByTen() 函数。为简单起见，我们假设 value_t 为基本整型。

```cpp
1 __device__ __forceinline__
2 int atomicUpdateResultBoundedByTen(
3 int* address,
4 int value) {
5
6 // get the source value stored at address
7 int source = *address, expected;
8
9 do {
10 // we expect source
11 expected = source;
12
13 // compute our custom binary operation
14 int target = expected + value;
15
16 // check the constraint
17 if (target < 0 || target >= 10)
18 return source;
19
20 // try to swap the values
21 source = atomicCAS(address, expected, target);
22
23 // expected = source on success
24 } while (expected != source);
25
26 return source;
27 }
```

清单 8.6：自定义原子操作。

循环通过 source 逐步更新 expected（第 11 行），并用 address 处存储的值更新 source 本身（第 21 行），直到满足我们的假设并交换了值（第 24 行），或者违反了约束（第 17 行）。总而言之，每个原子函数都可以用 CAS 循环来表示。

## 展望

我们已了解到，warp 内置函数和原子操作是强大的工具，使我们能够编写简洁且高效的代码。一般来说，它们可用于加速 GPU 上的许多传统算法（数量远多于本书讨论范围）。尽管如此，我们想提及一些值得注意的示例：讨论过的 DTW（见第 7.4 节）波前松弛方案（存储三条对角线）可针对长度不超过 32 的时间序列在寄存器中实现。此外，我们可以使用 warp 内混洗设计 Bitonic Sort 排序网络或选择网络等。其他示例包括短长度快速傅里叶变换（FFT）、分段和全局前缀扫描 [15] 或 warp 聚合 [1]。此外，原子操作可用于动态分配块标识符以按其生成顺序枚举块 [11]。这可用于建模线程块之间的依赖关系。在计算前缀扫描期间，类似方法用于实现块间同步，而无需终止内核 [15]。

最后，让我们列出一系列大量使用上述技术的有用库。Thrust [10] 是随 CUDA 捆绑的高级库，为 GPU 提供了前缀扫描、归约、直方图和排序算法等高效并行原语。它模仿 STL 向量的接口，因此对缺乏经验的用户来说门槛较低。CUDA Unbound (CUB) [2] 是一个更高效的低级库，提供高度可配置的设备级、块级和 warp 级并行原语，并针对多个 GPU 世代分别优化。此外，CUB 是仅头文件库，可轻松集成到现有项目中。使用随 CUDA 工具包捆绑的 cuFFT 库 [6] 可以单精度和双精度计算任意长度的快速傅里叶变换。其他值得注意的示例还包括 cuBLAS [3]、cuRAND [7]、cuDNN [5] 和 cuSOLVER [8]。总而言之，在尝试重复造轮子之前，强烈建议先搜索是否已有现成库。这些库通常文档齐全、针对当前 GPU 世代优化并经过广泛测试，因此非常适合用于生产代码。

### 8.2 利用多个 GPU 和流（牛顿迭代）

迄今为止，我们一直使用单个 GPU 执行内核。在本节中，你将学习如何同时利用连接到同一计算节点的多个 GPU 加速卡。此外，我们将讨论如何通过交错内存传输和内核执行，将慢速 PCIe 总线上的通信隐藏在计算之后。最后，我们将结合这两种技术，充分利用多 GPU 单节点工作站的巨大计算资源。

### 牛顿迭代

为演示多 GPU 上流式计算的优势，我们需要一个计算密集型且很少访问全局内存的内核。这类内核的一个良好代表是任意可微函数零点的迭代不动点计算。为简单起见，我们选择使用牛顿迭代法计算某个值的平方根。设 \( f : \mathbb{R} \to \mathbb{R}, x \mapsto f(x) \) 为可微函数，对所有 \( x \) 均有 \( f'(x) \neq 0 \)，且 \( x_0 \) 为 \( f(x) = 0 \) 的初始（不一定很好）猜测，则递归应用

```
\( x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)} \) (8.4)
```

可得到零点的更好近似。请注意，\( f(x) = 0 \) 可能有多个解，例如在研究高次多项式时——此方法仅计算其中一个可能的解。Eq. (8.4) 的推导、其几何解释以及关于收敛速度和数值稳定性的进一步分析可在任何关于单变量分析的基础教材中找到。在我们的情况中，我们希望确定给定值 \( \alpha \) 的正平方根。因此，我们的目标是求解




\( f(x) = x^2 - \alpha = 0 \) (8.5)

在定义域 \(\mathbb{R}^+ = (0, \infty)\) 上。第一个导数 \(f(x)' = 2 \cdot x\) 在整个定义域上均大于零，因此 Eq. (8.4) 中的商始终定义良好。若将该函数代入迭代格式，我们得到一个简单的递推公式

\( x_{n+1} = x_n - \frac{x_n^2 - \alpha}{2 \cdot x_n} = \frac{1}{2} \left( x_n + \frac{\alpha}{x_n} \right) \). (8.6)

需要注意的是，对于 \(x_0\) 和 \(\alpha\) 的正值，所有连续值 \(x_n\) 均为正，因此我们在 \(\mathbb{R}^+\) 上计算出唯一解。故可在初始化步骤中设置 \(x_0 = \alpha\)。迭代通常持续到两个连续结果 \(x_n\) 和 \(x_{n+1}\) 在某个误差阈值内一致，或在浮点数值上重合。在我们的情况中，我们采用正交方法，对固定次数的迭代执行更新过程。

```cpp
template <
    typename Index_t,
    typename value_t,
    index_t num_iters=256> __global__
void square_root_kernel(
    value_t * Data,
    Index_t length) {
    const index_t tid = blockDim.x*blockIdx.x+threadIdx.x;
    for (index_t i = tid; i < length; i += blockDim.x*gridDim.x){
        value_t value = Data[i];
        value_t root = value;
        #pragma unroll 32
        for (index_t iter = 0; iter < num_iters && value; iter++)
            root = 0.5*(root+value/root);
        Data[i] = root;
    }
}
```

### 清单 8.7: 基于牛顿迭代的平方根内核。

需要注意的是，由于存在快速的 `sqrt()` 调用以及相当多的迭代次数，这种方法效率较低。不过，我们可以轻松修改 `num_iters` 参数以在实验中调整执行时间。此外，可能存在非平凡任务，例如求解无法用 \(x\) 显式表达的方程 \(f(x) = x \cdot \exp(x) - \alpha = 0\)。在此情况下，CUDA 不提供用于高效计算兰勃特 W 函数 \(x = W(\alpha)\) 的专用指令。该内核可从主函数中调用。我们还添加了计时器，以便比较内核的执行时间与内存传输所需的时间。

```cpp
#include "../include/hpc_helpers.hpp"

int main() {
	typedef float	 value_t;
	typedef uint64_t index_t;

	const index_t length = 1UL << 30;

	value_t * data = nullptr, * Data = nullptr;

	cudaMallocHost(&data, sizeof(value_t)*length); CUERR
	cudaMalloc(&Data, sizeof(value_t)*length); CUERR

	for (index_t index = 0; index < length; index++)
		data[index] = index;

	TIMERSTART(overall)
	TIMERSTART(host_to_device)
	cudaMemcpy(Data, data, sizeof(value_t)*length,
		cudaMemcpyHostToDevice); CUERR
	TIMERSTOP(host_to_device)

	TIMERSTART(square_root_kernel)
	square_root_kernel<<<1024, 1024>>>(Data, length); CUERR
	TIMERSTOP(square_root_kernel)

	TIMERSTART(device_to_host)
	cudaMemcpy(data, Data, sizeof(value_t)*length,
		cudaMemcpyDeviceToHost); CUERR
	TIMERSTOP(device_to_host)
	TIMERSTOP(overall)

	for (index_t index = 0; index < 10; index++)
		std::cout << index << " " << data[index] << std::endl;

	cudaFreeHost(data); CUERR
	cudaFree(Data); CUERR
}
```

### 清单 8.8: 牛顿迭代的主函数。

在单个基于 Pascal 的 Titan X 上执行时，我们得到以下输出：

- TIMING: 357.873 ms (host_to_device)
- TIMING: 1346.27 ms (square_root_kernel)
- TIMING: 325.595 ms (device_to_host)
- TIMING: 2029.82 ms (overall)

将存储在 data 中的 4 GB 单精度浮点值通过 PCIe 总线从主机复制到设备（以及反之）大约需要 350 ms（≈ 11.4 GB/s）。内核本身运行约 1300 ms，因此内存传输和计算的总时间约为两秒。总之，我们在计算上花费的时间大约是内存传输时间的两倍。

## 利用多个 GPU

本小节演示了如何将前述任务分布到同一工作站连接的多个 GPU 上。需要注意的是，在本节剩余部分中，我们将仅修改主函数，保持内核不变。我们可以通过简单地将设备数组 Data 分割为大小为 length/num_gpus 的块来重复使用相同的内核。可用的 CUDA 支持 GPU 的数量可以通过以下两个主机端命令确定

```cpp
int num_gpus;
cudaGetDeviceCount(&num_gpus);
```

如果你想显式屏蔽某些 GPU，可以在终端中设置环境变量 CUDA_VISIBLE_DEVICES。例如，在具有四个 GPU 的工作站上，CUDA_VISIBLE_DEVICES=0,2 将屏蔽设备 1 和 3。如果你使用 Tensorflow 等第三方库，并希望排除渲染桌面的 GPU，以避免 GUI 偶尔冻结，这可能会很有用。在 CUDA 应用程序中，我们可以使用 cudaSetDevice() 选择当前使用的设备，该函数接受 0 到 num_gpus-1 之间的整数参数。值得注意的是，此命令不是像状态机中那样全局选择所用 GPU 的硬件开关；cudaSetDevice() 在当前定义的作用域内起作用，并且是线程安全的。因此，内存分配和内核启动在该作用域的生命周期内绑定到所选设备。此时，我们可以选择收集附加设备的信息，例如提供的 VRAM、SM 数量或时钟频率，以便设计适当的数据分布模式。

可以按以下方式实现

```cpp
cudaDeviceProp property;
cudaGetDeviceProperties(&property, gpu);
```

其中 gpu 是枚举设备的整数。cudaDeviceProp 结构体存储有用的成员变量，例如 VRAM 大小 (size_t totalGlobalMem)、SM 数量 (int multiProcessorCount) 或 GPU 频率 (int clockRate) [4]。在我们的实验中，我们使用两个配备 12 GB VRAM 的基于 Pascal 的 Titan X GPU。因此，我们可以安全地假设两个设备都能存储大小为 4 GB 的 data 数组，并且表现出相同的峰值性能。此外，我们假设 data 的长度是连接的 GPU 数量的倍数。在以下内容中，我们将把主机数组 data 分割为大小为 length/num_gpus 的块，在不同的 GPU 上分配相同长度的 num_gpus 个设备数组，将部分数组复制到相应的设备，启动在每个部分设备数组上运行的内核，最后将结果复制回主机。

```cpp
#include "../include/hpc_helpers.hpp"

int main() {

  typedef float value_t;
  typedef uint64_t index_t;

  const index_t length = 1UL << 30;

  // get number of GPUs
  int num_gpus;
  cudaGetDeviceCount(&num_gpus);
  const index_t batch_size = length/num_gpus;

  value_t * data = nullptr, * Data[num_gpus];

  cudaMallocHost(&data, sizeof(value_t)*length); CUERR

  // for each GPU allocate partial data array
  for (index_t gpu = 0; gpu < num_gpus; gpu++) {
    cudaSetDevice(gpu);
    cudaMalloc(&Data[gpu], sizeof(value_t)*batch_size); CUERR
  }

  for (index_t index = 0; index < length; index++)
    data[index] = index;

  TIMERSTART(overall)
  // for each gpu copy partial array to GPUs
  for (index_t gpu = 0; gpu < num_gpus; gpu++) {
    const index_t offset = gpu*batch_size;
    cudaSetDevice(gpu); CUERR
    cudaMemcpy(Data[gpu], data+offset,
               sizeof(value_t)*batch_size,
               cudaMemcpyHostToDevice); CUERR
  }

  // for each gpu execute the kernel on partial array
  for (index_t gpu = 0; gpu < num_gpus; gpu++) {
    cudaSetDevice(gpu); CUERR
    square_root_kernel<<<1024, 1024>>>
    (Data[gpu], batch_size); CUERR
  }

  // for each gpu copy results back
  for (index_t gpu = 0; gpu < num_gpus; gpu++) {
    const index_t offset = gpu*batch_size;
    cudaSetDevice(gpu); CUERR
    cudaMemcpy(data+offset, Data[gpu],
               sizeof(value_t)*batch_size,
               cudaMemcpyDeviceToHost); CUERR
  }
  TIMERSTOP(overall)

  // some output of the result

  // free memory for host and each of the devices
  cudaFreeHost(data); CUERR
  for (index_t gpu = 0; gpu < num_gpus; gpu++) {
    cudaSetDevice(gpu); CUERR
    cudaFree(Data[gpu]); CUERR
  }
}
```





![](img/060e94bd0995d0022741c9074160fafb_302_0.png)

## FIGURE 8.2

在单个GPU上执行任务以及在两个GPU上并发执行的示意时序。在后一种情况下，通过将内核执行时间减半，我们可以节省总执行时间的六分之一。请注意，内存传输所需时间相同，因为它们共享PCIe总线的相同带宽。

![](img/060e94bd0995d0022741c9074160fafb_302_1.png)

## FIGURE 8.3

在单个GPU上执行任务以及在两个GPU上并发执行的示意时序。在后一种情况下，通过合并内存传输和内核启动的for循环，我们可以节省三分之一。

```
cudaSetDevice(gpu);
cudaFree(Data[gpu]);
}
}
```

## Listing 8.9: 使用多个GPU的牛顿迭代主函数。

当使用两个基于Pascal架构的Titan X设备时，程序中与GPU相关的部分（第28行至第53行），包括内存传输和内核启动，在1400 ms后终止。这略多于单GPU变体2000 ms总执行时间的一半。尽管如此，我们可以如下解释400 ms的差异：两个GPU都会阻塞顺序指令流，直到各自的内存传输完成，因此我们只能将单GPU内核执行时间1300 ms减半，从而导致大约650 ms用于计算，750 ms用于内存传输（参见图8.2）。因此，我们预期当使用三个或更多设备时，这种方法的扩展性会更差。请注意，通过合并到设备的内存传输（第30行）和内核启动（第39行）的for循环，我们可以将多GPU方法的总执行时间略微降低到1200 ms。图8.3描绘了相应的时序。

![](img/060e94bd0995d0022741c9074160fafb_303_0.png)

## FIGURE 8.4

在默认零流（Stream 0）中执行任务以及使用两个流（Stream A和B）交错执行内存传输（H2D: device to host, D2H: to device）和内核启动的示意时序。在后一种情况下，通过将通信隐藏在计算之后，我们可以节省总执行时间的三分之一。

## 交错通信与计算

本小节讨论了一种使用CUDA流显著降低单个GPU上square_root_kernel执行时间的替代方法。流的主要思想基于这样一个事实：我们可以交错缓慢的PCIe传输和快速的内核执行。因此，在将一部分数据传输到设备后，我们可以开始计算，而另一部分数据仍在被复制。在理想情况下，我们可以将可感知的内存传输减少到将第一个块复制到设备以及将最后一个块复制到主机。剩余的内存传输在计算期间执行，因此不影响总执行时间。不幸的是，只有当内核执行时间与内存传输处于同一数量级时，这种方法才有益。请注意，出于教育目的，我们从一开始就选择了一个计算密集型内核。图8.4描绘了使用两个CUDA流的示例。

在讨论用户定义流的使用之前，让我们简要回顾一下CUDA的默认行为。如果我们不显式指定用户定义流，内存传输和内核启动将在默认零流中执行。零流的行为符合预期：多个排队的内核按顺序执行，不重叠，并与显式全局屏障（cudaDeviceSynchronize()）或隐式定义的屏障（例如cudaMallocHost()、cudaMemset()和cudaMemcpy()）同步。这种顺序行为的唯一例外是主机代码的执行，它不会被异步内核调用阻塞。总之，零流以严格的串行方式组织我们程序的工作流。因此，传统的内核调用等同于在零流中的内核调用（由三个尖括号中的第四个参数指定）：

```
kernel <<<num_blocks, num_threads, sh_mem>>> (args);
kernel <<<num_blocks, num_threads, sh_mem, 0>>> (args);
```

相比之下，在不同用户定义流中启动的内核独立运行，因此它们彼此不同步，也不与零流中的内核同步。结果，我们可以异步生成多个内核，每个使用自己的流，它们在GPU上并行执行。用户定义流可以按如下方式声明：假设我们想要创建num_streams个流，则可以简单定义一个cudaStream_t类型的数组，并随后通过以下方式初始化它：

```
cudaStream_t streams[num_streams];
for (int streamID = 0; streamID < num_streams; streamID++)
cudaStreamCreate(&streams[streamID]);
```

应在程序结束时使用cudaStreamDestroy销毁流：

```
for (int streamID = 0; streamID < num_streams; streamID++)
cudaStreamDestroy(streams[streamID]);
```

在不同流中异步调用多个内核非常简单：

```
for (int streamID = 0; streamID < num_streams; streamID++)
kernel <<<num_blocks, num_threads,
sh_mem, streams[streamID]>>> (args);
```

在同一流中堆叠的多个内核启动行为与往常一样：它们按顺序执行，不重叠。此外，我们可以使用cudaStreamSynchronize(stream[streamID])与主机代码同步某个流，或者通过调用cudaDeviceSynchronize()来强制执行影响所有用户定义流和零流的全局屏障。此外，CUDA具有一个复杂的事件系统，可用于建模流之间的复杂依赖关系[4]。最后，我们需要讨论内存传输，这些传输现在在其他内核执行计算时进行。不幸的是，我们不能使用传统的cudaMemcpy()调用，因为它会在整个设备上强制执行一个全局屏障。因此，我们必须使用cudaMemcpyAsync()，它接受与cudaMemcpy()完全相同的参数，唯一的区别是一个额外的参数指定使用的流：

```
cudaMemcpyAsync(target_ptr, source_ptr, size_in_bytes,
transfer_mode, streams[streamID]);
```

如预期，同一流中的异步副本按顺序堆叠并与内核调用同步。只有一个重要限制：主机内存应使用cudaMallocHost分配为固定内存，以避免交换到磁盘。撰写本文时，不建议将与new或malloc分配的主机内存与流结合使用。请注意，CUDA还提供异步MemsetAsync()命令。不幸的是，不存在可从主机调用的设备内存分配异步例程。因此，我们必须在程序一开始就分配设备内存。

让我们开始编码。Listing 8.10中我们程序的工作流很简单。我们将主机数组value_t * data分割为大小为length/num_streams的块，随后将每个批次异步传输到设备（第34行）。之后，我们启动在各自对应的块上运行的num_streams个内核（第40行）。最后，我们再次使用流分块将结果复制回主机（第44行）。为求简单，代码假设数组Data的长度是流数量的倍数。

```
1 #include "../include/hpc_helpers.hpp"
2
3 int main (int argc, char * argv[]) {
4
5   typedef float value_t;
6   typedef uint64_t index_t;
7
8  const index_t length = 1UL << 30;
9
10 // get number of streams as command line argument
11 const index_t num_streams = atoi(argv[1]);
12 const index_t batch_size = length/num_streams;
13
14 // create streams
15 cudaStream_t streams[num_streams];
16 for (index_t streamID = 0; streamID < num_streams; streamID++)
17 cudaStreamCreate(streams+streamID); CUERR
18
19 value_t * data = nullptr, * Data = nullptr;
20
21 cudaMallocHost(data, sizeof(value_t)*length); CUERR
22 cudaMalloc (&Data, sizeof(value_t)*length); CUERR
23
24 for (index_t index = 0; index < length; index++)
25 data[index] = index;
26
27 TIMERSTART(overall)
28 for (index_t streamID = 0; streamID < num_streams; streamID++){
29 // compute global offset to local chunk
30 const index_t offset = streamID*batch_size;
31
32 // copy the data to the device using streams
33 cudaMemcpyAsync(Data+offset, data+offset,
34 sizeof(value_t)*batch_size,
35 cudaMemcpyHostToDevice,
36 streams[streamID]); CUERR
37
38 // launch the kernel on each chunk
39 square_root_kernel<<<1024, 1024, 0, streams[streamID]>>>
40 (Data+offset, batch_size); CUERR
41
42 // copy the data back in chunks
43 cudaMemcpyAsync(data+offset, Data+offset,
44 sizeof(value_t)*batch_size,
45 cudaMemcpyDeviceToHost,
46 streams[streamID]); CUERR
47 }
48
49 // synchronize all streams at once
50 cudaDeviceSynchronize();
51 TIMERSTOP(overall)
52
53 // some output of the result
54
55 // destroy the streams
56 for (index_t streamID = 0; streamID < num_streams; streamID++)
57 cudaStreamDestroy(streams[streamID]); CUERR
58


```





```
// get rid of the memory
cudaFreeHost(data);
cudaFree(data);
}
```

### 列表 8.10: 使用 CUDA 流的牛顿迭代主函数.

When executed on a Pascal-based Titan X, we measure the following runtimes depending on the number of used streams:

| 流数 | 1 | 2 | 4 | 8 | 16 | 32 | 64 |
|---|---|---|---|---|---|---|---|
| 时间 (ms) | 2030 | 1860 | 1770 | 1560 | 1450 | 1390 | 1350 |

显然，通过将缓慢的 PCIe 传输隐藏在计算之后，我们几乎可以将整体执行时间完全降低到内核的纯执行时间（1500 ms）。值得注意的是，带流的单 GPU 版本甚至比前一小节中朴素的非流式多 GPU 变体（1400 ms）还要快。

## 多 GPU 上的带流计算

让我们回顾一下我们所看到的内容：

- 1. 通过利用多个 GPU，可以缩短内核的执行时间。
- 2. 内存传输可以通过使用流高效地隐藏。

显然，我们应该结合这两种技术，以高效利用所有连接 GPU 的计算能力。我们将对 列表 8.10 中显示的代码进行调整，使每个 GPU 使用 num_streams 个流，每个流处理大小为 length/(num_gpus*num_streams) 的一个分块。我们再次为简单起见假设 length 是分块大小的倍数。

```
#include "../include/hpc_helpers.hpp"

int main(int argc, char *argv[]) {
    typedef float value_t;
    typedef uint64_t index_t;

    const index_t length = 1UL << 30;
    const index_t num_streams = atoi(argv[1]);

    int num_gpus;
    cudaGetDeviceCount(&num_gpus);
    const index_t batch_size = length/(num_gpus*num_streams);

    value_t * data = nullptr; value_t * Data[num_gpus];
    cudaStream_t streams[num_gpus][num_streams];

    cudaMallocHost(&data, sizeof(value_t)*length); CUERR
    // malloc memory and create streams
for (index_t gpu=0; gpu<num_gpus; gpu++) {
    cudaSetDevice(gpu);
    cudaMalloc((void**)&Data[gpu],
               sizeof(value_t)*batch_size*num_streams); CUERR
    for (index_t streamID=0; streamID<num_streams; streamID++) {
        cudaStreamCreate(&streams[gpu][streamID]); CUERR
    }
}
for (index_t index = 0; index < length; index++) {
    data[index] = index;
}
// asynchronous transfers and launches
TIMERSTART(overall)
for (index_t gpu=0; gpu<num_gpus; gpu++) {
    const index_t t_off = streamID*batch_size;
    cudaSetDevice(gpu); CUERR
    for (index_t streamID=0; streamID<num_streams; streamID++) {
        const index_t loc_off = streamID*batch_size;
        const index_t glob_off = loc_off+offset;
        cudaMemcpyAsync(Data[gpu]+loc_off, data+glob_off,
                          sizeof(value_t)*batch_size,
                          cudaMemcpyHostToDevice,
                          streams[gpu][streamID]); CUERR
    }
    square_root_kernel
        <<<1024, 1024, 0, streams[gpu][streamID]>>
        (Data[gpu]+loc_off, batch_size); CUERR
    cudaMemcpyAsync(data+glob_off, Data[gpu]+loc_off,
                      sizeof(value_t)*batch_size,
                      cudaMemcpyDeviceToHost,
                      streams[gpu][streamID]); CUERR
    }
}
// synchronize all devices
for (index_t gpu=0; gpu<num_gpus; gpu++) {
    cudaSetDevice(gpu); CUERR
    cudaDeviceSynchronize(); CUERR
}
TIMERSTOP(overall)
// some output of the result
// get rid of memory and streams
cudaFreeHost(data); CUERR
for (index_t gpu=0; gpu<num_gpus; gpu++) {
    cudaSetDevice(gpu);
    cudaFree(Data[gpu]); CUERR
}
for (index_t streamID=0; streamID<num_streams; streamID++)
    cudaStreamDestroy(streams[gpu][streamID]); CUERR
}
}
```

### 列表 8.11: 使用多个 GPU 和流的牛顿迭代主函数.

When executed on two Pascal-based Titan X GPUs, we measure the following runtimes depending on the number of used streams per GPU:

| 每个 GPU 的流数 | 1 | 2 | 4 | 8 | 16 | 32 | 64 |
|---|---|---|---|---|---|---|---|
| 时间 (ms) | 1020 | 930 | 880 | 770 | 710 | 690 | 670 |

我们可以将非流式单 GPU 版本的总运行时间从 2000 ms 降低到仅 670 ms，这大约相当于单 GPU 内核纯执行时间（1300 ms）的一半。请注意，即使是单流变体（1020 ms）的性能也优于朴素的非流式多 GPU 版本（1400 ms）。因此，在使用多个 GPU 时，强烈建议使用流。

最后，让我们提及一个用于监控和调试 CUDA 应用程序的有用工具。NVIDIA 可视化分析器 (nvp) 是一个全面的应用程序，允许在用户友好的 GUI 中调查多个 GPU 上的流调度和其他重要性能指标。它可以用于分析和改进应用程序的工作流。

### 8.3 展望

至此，我们的旅程已经结束。如你所观察到的，CUDA 是一个强大的框架，允许在短时间内对大型数据集进行大规模并行计算。值得注意的是，我们通常可以超越最先进的多核 CPU，如第 7.4 节所示，我们在利用多达 32 个硬件线程的双路至强 CPU 上获得了大约六倍的额外加速。然而，速度伴随着复杂性：我们必须正确访问连接的内存，利用本地缓存，并采用 warp 内在函数、原子操作和流等复杂技术，才能获得合理的性能。尽管我们已经涵盖了 CUDA 功能的很大一部分，但仍有一些有用的技术无法在本书范围内详细讨论。

## 统一内存

随着 CUDA 8 的发布，NVIDIA 引入了统一虚拟内存 (UVM) 层，它将主机内存和设备内存的地址空间视为一个：UVM 允许设计完全新的分布模式，尤其是在处理多个 GPU 时。在可预见的未来，我们将看到诸如使用系统范围原子操作分布在多个 GPU 上的无锁哈希映射等新方法。然而，源代码复杂度的降低可能导致难以分析的程序，因为程序员必须定位完全隐藏在语法糖背后的内存瓶颈。例如，以下代码是一个有效的 CUDA 8 程序，在 GPU 上执行，尽管没有显式内存传输：

```
#include <cstdint>
#include <iostream>

__global__ void iota_kernel(float * input, uint64_t size) {
    uint64_t tid = blockIdx.x*blockDim.x+threadIdx.x;
    for (uint64_t i = tid; i < size; i += gridDim.x*blockDim.x)
        input[i] = i;
}

int main () {
    uint64_t size = 1ULL << 20;
    float * input = nullptr;
    cudaMallocHost(&input, sizeof(float)*size);
    iota_kernel<<<1024, 1024>>>(input, size);
    cudaDeviceSynchronize();

    for (uint64_t i = 0; i < 20; ++i)
        std::cout << input[i] << std::endl;
}
```

### 列表 8.12: CUDA 8 中统一寻址示例。

## 动态并行性

本书中讨论的所有示例都在静态线程块网格上执行，该网格必须在内核启动时定义。然而，应用程序可能在按需细化的自适应网格上运行。示例包括流体力学领域中非定常流的积分、快速排序等基本递归应用、Strassen 快速矩阵乘法算法、分形计算或分支定界算法。这种网格的自适应细化可以通过在内核内部递归调用内核来实现。然而，这带来了合理的开销，使得动态并行性 (DP) 在许多情况下不切实际。尽管如此，在处理空间域的递归细化时，仍应考虑 DP。

## 协作组

在 CUDA 8 版本之前，用于完成寄存器项线程内混洗的 warp 内在函数仅限于 32 个连续线程。此外，我们已经了解到，warp 是 CUDA 编程模型中事实上的计算单元，它要么以同步步骤应用 32 条指令，要么使用掩码序列化指令分歧。然而，CUDA 9 版本（2017 年 8 月的候选发布版）引入了线程组织的新范式：所谓的协作组。通俗地说，协作组是用户定义的灵活大小线程团队，提供方便的同步、通信和分区指令。线程组织中的这一范式转变未来可能对大规模并行算法的设计产生重大影响。例如，__syncthreads() 调用既保证线程栅栏，也保证内存栅栏。从 CUDA 9 开始，



warp 内的线程不再保证同步执行（所谓的独立线程调度），因此我们必须重新思考使用共享内存或 warp 内置函数进行块内通信。因此，依赖隐式 warp 同步的传统软件，即所谓的 warp 同步代码，必须重写或添加 `__syncwarp()` 语句。CUDA 9 的新特性包括持久网格和多网格，它们可以跨线程块和不同 GPU 进行同步。这允许为依赖全局屏障的迭代算法（如归约、前缀和或序列比对算法）提供新的计算方案。

## 张量核心

Volta 架构引入了新型计算单元，可实现小型矩阵的超高效乘法：即所谓的张量核心。80 个 SM 中的每个都包含八个张量核心单元，用于计算仿射映射 $D = A \cdot B + C$，其中 $A$ 和 $B$ 是 $4 \times 4$ FP16 矩阵，$C$ 是相同形状的 FP16 或 FP32 矩阵。这种特定操作是深度学习算法中的基本构建块。Tesla V100 卡的 640 个张量核心可提供高达 120 个张量 TFlop/s。因此，配备八张 V100 卡的工作站（如 DGX Volta 盒子）针对该特定任务可执行 960 个张量 TFlop/s。总之，如果您需要加速涉及线性代数的应用且半精度足够（随机优化、概率机器、弱线性分类器集成），您绝对应该研究一下张量核心。

## GPU 集群上的分布式计算

在 CUDA 章节中，我们主要讨论了单 GPU 应用程序，最后一节除外。虽然将内核分布到同一工作站连接的多个 GPU 上很简单，但分布式内存架构中多个计算节点之间的通信要复杂得多。这可以通过将 CUDA 与 MPI（参见第 9 章）等消息传递接口语言或 UPC++（参见第 10 章）等基于 PGAS 的语言交错使用来实现。在此背景下，值得注意的一种技术是 CUDA-aware MPI [13]，它为点对点原语和全局集体操作提供高级封装，允许计算节点之间直接通信，而无需在 PCIe 总线上显式说明内存传输。

### 8.4 附加练习

- 1. 互相关是卷积的一种小修改，它使用权重系数 $g$ 计算信号 $f$ 在局部邻域中的加权平均值。假设 $f$ 和 $g$ 在离散网格上采样，因此可以表示为数组，我们可以按如下方式计算 $f$ 和 $g$ 的互相关 $h$：

```
$h[i] := (f * g)[i] = \sum_{j=0}^{m-1} f[i+j] \cdot g[j] \quad \text{for all } i \in \{0, \dots n-m\}$
```

其中 n 是信号 f 的长度，m 是 g 中存储的权重数量。如果 m <= n，最终结果 h 具有 n - m + 1 个条目。以下假设 n = 2^30 和 m = 2^5。

- (i) 所述计算模式的时间和内存复杂度是多少。

- (ii) 实现一个高效内核，将 g 存储在常量内存中，并在共享内存中进一步计算求和，以避免对全局内存进行冗余访问。不要忘记为由 g 与 f 的重叠引起的光晕值预留存储空间：

![](img/060e94bd0995d0022741c9074160fafb_311_0.png)

- (iii) 互相关也可以通过相应的离散傅里叶变换（DFT）的逐点乘法来计算：

$h = \mathcal{F}^{-1}\{\mathcal{F}(f)^* \cdot \mathcal{F}(g)\} \text{ where } \mathcal{F}(f)[k] = \frac{1}{n} \sum_{i=0}^{n-1} f[i] \cdot \exp(2\pi t \frac{i \cdot k}{n}).$

这里，* 对应复共轭（索引空间中的时间反转），t = \sqrt{-1} 表示方程 t^2 = -1 的虚数解，. 是两个数的逐索引复数乘法。DFT 及其逆变换可以使用所谓的快速傅里叶变换（FFT）在 O(n log2 n) 时间内高效计算。使用 FFT 计算 h 的速度有多快？将您的结果与 (i) 中的理论复杂度进行比较。

- (iv) 使用 NVIDIA 的快速 cuFFT 库实现 (iii) 中讨论的想法。首先，将 g 嵌入长度为 n 的零向量中。其次，计算 f 和 g 的 FFT。第三，使用自定义内核计算逐点乘积。最后，计算结果的逆变换。

- (v) 此任务面向数学读者：证明 (iii) 中的相关定理。首先，证明索引空间中的常数平移会导致傅里叶空间中的常数乘法相位 exp(i phi)。其次，对乘积 F(f)*.F(g) 中的相位因子应用线性索引替换。最后，从方程出发找出逆变换。

- 2. 重新审视清单 7.28 中用于计算动态时间整形相似度的小波内核。以下我们希望进一步探索并行化潜力。

- (i) 不要为主题数据库使用纹理内存，我们可以手动将主题序列缓存在共享内存中，以加速松弛过程中的随机访问。实现此方法。

- (ii) 在更新单元格时，每个线程 ti 需要读取前一个线程 ti-1 已处理的两个条目（左侧和对角线）以及同一线程已处理的一个条目（上方），如图 7.18 所示。为 DTW 实现一个波前内核，该内核使用 warp 内置函数而不是共享内存来进行块内通信。为简单起见，假设时间序列的长度正好为 n = 31。

- 3. Hillis–Steele 扫描是一种用于高效计算前缀和的并行计算方案。它使用 n 个计算单元，在 \( \log_2 n \) 时间内并发计算向量 \( x \in \mathbb{R}^n \) 的包含前缀扫描。相应的 OpenMP 代码如下：

```
#include <cmath> // log
#include <assert.h> // assert
#include <omp.h> // openMP

template <
typename index_t,
typename value_t>
void hillis_steele(
value_t * x,
index_t n) {

// Make sure n is power of 2
assert(!(n & (n-1)) == 0);

// auxiliary memory
value_t * y = new value_t[n];

#pragma omp parallel
for (index_t k = 0; k < std::log(n)/std::log(2); k++) {

// perform Hillis-Steele update
#pragma omp for
for (index_t i = 0; i < n; i++)
if (i >= (1<<k))
y[i] = x[i] + x[i-(1<<k)];
else
y[i] = x[i];

// copy auxiliary memory back to x
#pragma omp for
for (index_t i = 0; i < n; i++)
x[i] = y[i];
}

// free auxiliary memory
delete[] y;
}
```

- (i) 绘制一个草图，可视化外层循环 \( \log_2 n \) 次迭代过程中的计算模式。

- (ii) 使用 warp 混洗实现 warp 扫描。

- (iii) 按以下方式扩展您的实现，以便在块内超过 32 个线程的段上工作。在每个 warp 中独立计算扫描。将每个前缀和的最后一个条目存储在共享内存中，随后在寄存器中确定这些条目上的前缀和。使用上一步的结果调整整体前缀和。

- 4. 设 uint32_t * Data 为长度 n = 2^40 的数组，存储集合 S = {0, ..., 9} 中的数字，uint32_t * Counts 为长度 m = 10 的数组，存储 S 中每个元素的出现次数。

- (i) 实现一个直方图内核，其中每个线程从 Data 读取一个条目并原子地递增 Counts 中对应的槽位。

- (ii) 通过在共享内存中按 CUDA 线程块计算局部直方图，随后使用原子操作合并部分直方图，来改进该内核。

- (iii) 提供一个仅使用寄存器的变体，其中每个线程独立递增 m = 10 个寄存器。随后，存储在寄存器中的计数需要使用 warp 内置函数进行累加。最后，块局部直方图被原子地写入 Counts。

测量执行时间。哪种方法性能最好？

- 5. 重新审视清单 7.13 中用于高效计算协方差矩阵的基于共享内存的内核

$$C_{j,j'} = \frac{1}{m} \sum_{i=0}^{m-1} \vec{v}_j^{(i)} \cdot \vec{v}_{j'}^{(i)} \text{ for all } j, j' \in \{0, \dots, n-1\}$$

显然，由于加法满足结合律，求和可以按索引 i 增量计算。因此，可以先确定一半索引上的 C，随后再加上另一半的贡献。

- (i) 实现一个多 GPU 变体，在不同设备上计算部分协方差矩阵，随后合并部分结果。

- (ii) 相同的方法适用于 CUDA 流。请实现。

- (iii) 提供一个流式多 GPU 变体，以充分发挥 GPU 的计算能力。

- (iv) 编写一个异构实现，此外还利用 CPU 的核心以进一步提高性能。

## 参考文献

- [1] NVIDIA 公司。使用 warp 聚合原子操作进行优化过滤。https://devblogs.nvidia.com/parallelforall/cuda-pro-tip-optimized-filtering-warp-aggregated-atomics/. 2014 (访问于 01/20/2017).
- [2] Duanne Merril。NVIDIA 公司。CUDA unbound。https://github.com/NVlabs/cub. 2017 (访问于 01/20/2017).
- [3] NVIDIA 公司。cuBLAS 库。http://developer.nvidia.com/cublas. 2017 (访问于 01/20/2017).
- [4] NVIDIA 公司。CUDA 编程指南 8.0 版。http://docs.nvidia.com/cuda/cuda-c-programming-guide/. 2016 (访问于 09/25/2016).
- [5] NVIDIA 公司。cuDNN 库。https://developer.nvidia.com/cudnn. 2017 (访问于 01/20/2017).
- [6] NVIDIA 公司。cuFFT 库。https://developer.nvidia.com/cufft. 2017 (访问于 01/20/2017).
- [7] NVIDIA 公司。cuRAND 库。https://developer.nvidia.com/curand. 2017 (访问于 01/20/2017).
- [8] NVIDIA 公司。cuSOLVER 库。https://developer.nvidia.com/cusolver. 2017 (访问于 01/20/2017).
- [9] NVIDIA 公司。Kepler 上的更快并行归约（博客）。https://devblogs.nvidia.com/parallelforall/faster-parallel-reductions-kepler/. 2016 (访问于 09/25/2016).
- [10] NVIDIA 公司。Thrust 并行算法和数据结构库。http://developer.nvidia.com/thrust (访问于 01/12/2015).
- [11] Juan Gomez-Luna 等人。面向多核架构的原地数据滑动算法。载于：并行处理（ICPP），2015 年第 44 届国际会议。2015 年，第 210–219 页。





[12] Sergey Ioffe, Christian Szegedy, 批量归一化：通过减少内部协变量偏移加速深度网络训练，收录于：第32届国际机器学习会议论文集，ICML 2015，法国里尔，2015年7月6-11日，2015年，第448–456页。http://jmlr.org/proceedings/papers/v37/ioffe15.html.

[13] 于利希超级计算中心 (JSC)，CUDA感知MPI，https://www.fz-juelich.de/SharedDocs/Downloads/IAS/JSC/EN/slides/cuda07-cuda-aware-MPI.pdf，2016年，访问日期：01/20/2017.

[14] W. Kahan，实践：关于减少截断错误的进一步评论，ACM通讯 (ISSN 0001-0782) 8 (1) (1965年1月) 40–48页。http://doi.acm.org/10.1145/363707.363723，http://doi.acm.org/10.1145/363707.363723.

[15] Yonghui Wu，Google的神经机翻译系统：弥合人类与机器翻译之间的差距，CoRR，2016年。http://arxiv.org/abs/1604.04815.

## 9 消息传递接口

## 摘要

到目前为止，我们已学习如何在多核和多核（GPU）系统上为共享内存架构开发并行代码。然而，如第一章所述，许多HPC系统（如集群或超级计算机）由多个通过网络互连的计算节点组成。每个节点包含自己的内存以及多个核心和/或加速器，其计算能力可以利用前几章介绍的技术来发挥。然而，我们需要额外的编程模型来在同一程序中处理多个节点。分布式内存系统最常见的编程模型是消息传递。消息传递接口（MPI）已确立为事实标准，因为它基于MPI论坛的共识，该论坛有超过40个参与组织，包括供应商、研究人员、软件库开发人员和用户。MPI为消息传递提供了一个可移植、高效且灵活的标准。本章的目标是教你如何根据MPI标准使用C++开发并行程序。本章介绍的代码示例涵盖了新MPI程序员最有用的主题：点对点通信（阻塞和非阻塞）、集体通信、派生数据类型以及用于复杂通信的虚拟拓扑。

## 关键词

MPI，消息传递接口，分布式内存，集群计算，SPMD，双向通信，死锁，非阻塞通信，集体通信，屏障，广播，分散，聚集

## 目录

- 9.1 MPI简介 .................................................... 316
- 9.2 基本概念（Hello World） ........................................... 318
- 9.3 点对点通信（乒乓） ........................... 319
- 9.4 非阻塞通信（进程环中的乒乓） ..... 322
- 9.5 集体通信（素数计数） .......................................... 325
- 9.6 计算与通信重叠（雅可比迭代） ..... 331
- 9.7 派生数据类型（带子矩阵分散的矩阵乘法） ... 341
- 9.8 复杂通信子（使用SUMMA的矩阵乘法） ........ 348
- 9.9 展望 .................................................................... 356
- 9.10 附加练习 .................................................... 357
- 参考文献 ....................................................................... 363

![](img/060e94bd0995d0022741c9074160fafb_316_0.png)

图 9.1
传统分布式内存系统的抽象，每个节点一个CPU和一个内存模块。

### 9.1 MPI简介

1990年代之前，为不同的并行架构编写并行应用程序是一项困难且繁琐的任务。尽管许多库可以促进并行应用程序的构建，但没有标准化且被接受的方法。一些并行程序员意识到，这些库中的大多数都使用相同的消息传递模型，只有微小的差异。因此，他们决定共同努力，以指定一个允许程序员编写可移植到不同并行架构的应用程序的通用接口。这一群人，称为MPI论坛，于1994年完成了第一个接口规范（MPI-1）[7]。撰写时的最新MPI版本（v3.1）[8]于2015年6月发布。尽管还有其他消息传递方法，如并行虚拟机（PVM）[15]，但MPI在HPC社区中如今非常流行，以至于已确立为事实标准。

请注意，MPI只是一个接口定义，已由多个开发者为不同架构实现。如今存在大量实现，其例程或函数可以直接从C、C++和Fortran代码中调用。MPI实现的一些示例是开源的MPICH [19]和OpenMPI [20]，以及由供应商（如Intel [23]、IBM [4]或HP [17]）开发的商业版本。任何遵循MPI接口的并行代码都应该适用于上述所有实现，但性能可能会有所不同 [2, 21]。例如，供应商实现通常针对其机器进行优化。

MPI遵循SPMD风格，即将工作负载分割为在多个处理器上执行的不同任务。最初，MPI是为当时流行的分布式内存架构设计的。图9.1说明了这些传统系统的特点，即多个CPU连接到网络，每个CPU一个内存模块。并行MPI程序由多个带有关联本地内存的进程组成。从传统观点来看，每个进程关联一个核心。进程间的通信通过使用发送和接收例程，通过互连网络进行。

随着架构趋势的变化，当今大多数集群包含通过网络互连形成混合分布式内存/共享内存系统的共享内存节点，如图9.2所示。现代集群甚至可以包括连接到节点的多核加速器。如今，MPI实现能够在同一机器上生成多个进程。但是，为了提高性能，许多并行应用程序使用上述混合方法：

![](img/060e94bd0995d0022741c9074160fafb_317_0.png)

图 9.2
现代分布式内存系统的抽象，每个节点多个CPU和一个内存模块。

每个节点一个MPI进程，该进程调用多线程[3, 10]或CUDA [1, 13]函数，以充分利用每个节点中现有CPU和加速器卡的计算能力。

编译和执行MPI程序的命令可能因所使用的实现而异。例如，OpenMPI使用mpic++命令来编译用C++语言编写的代码。使用mpirun命令执行我们的程序，并与标志-np一起使用以指定进程数。整个执行过程中进程数保持不变。进程根据用户在配置文件中指定的内容映射到不同的节点。如果任何进程失败，整个应用程序会在错误状态下过早停止。1 接下来，您将学习编译和执行OpenMPI中MPI Hello World程序所需的命令（假设我们可以通过网络文件系统访问编译后的二进制文件，因此不需要手动将它们复制到所有节点）。

```
mpic++ -o hello hello.cpp
mpirun -np 4 ./hello
```

本章介绍了MPI的主要功能，MPI是计算集群并行编程最流行的接口。类似于前几章，我们从第9.2节的一个简单Hello World程序开始，以演示基本设置并解释通信子的概念。我们继续在第9.3节和第9.4节中分别描述执行阻塞和非阻塞点对点通信（发送和接收）的例程，使用两种乒乓通信模式的变体。集体通信例程用于在一个通信子的所有进程之间通信数据，在第9.5节的一个计算素数数量的示例中介绍。集体通信例程的进一步示例贯穿全章。第9.6节介绍了两个并行雅可比迭代版本，分别使用非重叠和重叠通信模式，以演示后一种技术带来的性能改进。最后两个部分涉及矩阵乘法的并行算法。在第9.7节中，派生数据类型用于促进矩阵的分布和最终收集。此外，在第9.8节中引入了复杂通信子，以实现SUMMA的通信模式。

1 注意，可以部署诸如检查点扩展openmpi-checkpoint或dmtcp工具等高级技术，以允许从故障停止中恢复。





### 9.2 基本概念（Hello World）

```cpp
#include "mpi.h"

int main (int argc, char *argv[]){
    // Initialize MPI
    MPI::Init(argc, argv);

    // Get the number of processes
    int numMPs = MPI::COMM_WORLD.Get_size();

    // Get the ID of the process
    int myId = MPI::COMM_WORLD.Get_rank();

    // Every process prints Hello
    std::cout << "Process " << myId << " of " << numMPs << " Hello, world!" << std::endl;

    // Terminate MPI
    MPI::Finalize();
    return 0;
}
```

代码清单 9.1: MPI Hello World.

我们从代码清单 9.1 开始 MPI 编程之旅，这是一个广受欢迎的 Hello World 版本，有助于我们解释接口的一些基本特性。首先，必须包含头文件 mpi.h 才能编译 MPI 代码。在 main() 函数中，所有进程在 MPI 初始化（MPI::Init()）之前完全独立。从这一点开始，进程可以协作、发送/接收消息或同步，直到达到 MPI::Finalize()。最终化会释放 MPI 保留的所有资源。本示例中进一步介绍了两个关键概念：

- **通信器.** MPI 使用通信器对象来定义哪些进程集合可以相互通信。MPI::Comm 是抽象基通信器类，封装了所有 MPI 通信器共有的功能。目前，我们使用预定义对象 MPI::COMM_WORLD，它由执行期间启动的所有 MPI 进程组成。通信器中包含的进程总数可以通过方法 Get_size() 获得。

- **等级.** 在通信器中，每个进程在初始化时由系统分配自己的唯一整数标识符。等级是连续的，从零开始，并可以通过方法 get_rank() 获得。

这是一段简单的代码，涉及的进程之间没有任何通信。每个进程只打印一条消息。由于我们无法控制哪个进程先到达 std::cout 命令，因此不同执行的打印语句顺序各不相同。可能的输出如下：

```
Process 3 of 4: Hello, world!
Process 0 of 4: Hello, world!
Process 1 of 4: Hello, world!
Process 2 of 4: Hello, world!
```

![](img/060e94bd0995d0022741c9074160fafb_319_0.png)

图 9.3
参与乒乓通信方案的进程对。

### 9.3 点对点通信（乒乓）

前一节解释的概念使我们能够开发 MPI 程序，其中不同进程的任务完全独立，因为它们不需要交换信息。不幸的是，大多数应用程序无法如此轻松地划分工作负载，并且依赖于进程之间的通信。传统的 MPI 通信风格是双向的，即源进程和目标进程必须通过发送和接收方法进行同步。

进程对之间的乒乓通信，有时也称为心跳或保活消息，用于介绍点对点通信的概念。假设我们将偶数个进程分组，如图 9.3 所示：(0, 1)、(2, 3)、(4, 5) 等。计算从配对左侧进程向右侧进程发送一条消息（ping）开始。一旦右侧进程接收到 ping，它会立即返回一个 pong。乒乓迭代次数应在程序的命令行参数中指定。为简单起见，消息仅包含一个表示当前迭代编号的整数。

代码清单 9.2 显示了程序的第一部分，包含我们已经熟悉的概念：

- 1. MPI 的初始化
- 2. 获取进程数量和等级的信息
- 3. 从命令行参数解析迭代次数
- 4. 检查进程数量是否为 2 的倍数

如果任何参数不满足上述约束，我们将调用例程 Abort()，它会对指定 COMM_WORLD 通信器中的所有进程任务做出“尽力尝试”终止。它通常通过向所有进程发送 SIGTERM 来实现。以下是与初始部分相关的代码：

```cpp
#include <stdlib.h>
#include "mpi.h"

int main (int argc, char *argv[]){
  /* Initialize MPI */
  MPI_Init(&argc,&argv);
  // Get the number of processes
  int numMPI = MPI::COMM_WORLD.Get_size();
  // Get the ID of the process
  int myID = MPI::COMM_WORLD.Get_rank();
if(argc < 2){
    // Only the first process prints the output message
    if(myID){
        std::cout << "ERROR: The syntax of the program is ./ping-pong num_ping_pong" << std::endl;
        MPI::COMM_WORLD.Abort(1);
    }
}
if(numMPI % 2 != 0){
    // Only the first process prints the output message
    if(myID){
        std::cout << "ERROR: The number of processes must be a "
        "multiple of 2" << std::endl;
        MPI::COMM_WORLD.Abort(1);
    }
}
int num_ping_pong = atoi(argv[1]);
int ping_pong_count = 0;
```

代码清单 9.2: 乒乓程序的初始部分。

此时，我们可以开始发送 ping 和 pong 消息。MPI 中的传统通信方案是双向的，源进程和目标进程都必须在代码中指明它们是通信的一部分。源进程中的发送过程涉及将数据存储到缓冲区，并通知通信设备（通常是网络）可以开始通信。该设备负责将消息路由到正确位置。但是，目标进程仍需通过接收例程确认它想要接收数据。一旦发生这种情况，数据就可以传输，两个进程都可以继续工作。这种方法称为阻塞通信，因为两个进程在通信完成之前都不会继续。我们首先解释这种模式，因为它是函数 Send 和 Receive 的默认行为。非阻塞通信模式将在第 9.4 节中介绍。发送和接收的 C++ 调用如下：

- void Send(const void* buf, int count, const Datatype& datatype, int dest, int tag)
- void Recv(void* buf, int count, const Datatype& datatype, int source, int tag)

第一个参数指定数据缓冲区，第二个参数指示参与通信的元素数量。第三个参数表示一个 MPI::Datatype，用于描述缓冲区中元素的类型。MPI 提供多种基本数据类型，例如 MPI::INT、MPI::FLOAT、MPI::DOUBLE。此外，开发人员可以定义更复杂的类型，如第 9.7 节所述。Send 传输确切数量的元素，Recv 最多接收 count 个元素。其余参数分别指定发送/接收进程的等级和消息的标记。假设同一进程需要向同一目标发送多种不同类型的消息。与其通过额外消息来区分所有这些消息，MPI 允许发送方和接收方另外指定附加到消息上的消息 ID（称为标记）。当目标进程只请求带有特定标记编号的消息时，带有不同标记的消息将由网络缓冲，直到发布相应的接收。一般来说，请注意，为了完成通信，Send 和 Recv 必须匹配。这意味着，涉及进程的等级必须正确指定，大小约束必须满足，标记必须一致。回到我们的示例，每个 ping 和 pong 消息只包含一个表示当前迭代步骤整数编码值的元素。因此，我们已经拥有了调用中要指定的参数的几乎所有信息。代码清单 9.3 显示了如何确定每对的伙伴标识符：

```cpp
int partner_id;
bool odd = myID%2;
if(odd){
  partner_id = myID-1;
} else {
  partner_id = myID+1;
}
```

代码清单 9.3: 乒乓程序中成对 ID 的计算。

如果进程的等级是偶数（myID % 2 == 0），则可以通过将其值加一来获取伙伴 ID。如果进程是奇数，则伙伴是前一个进程。我们用代码清单 9.4 完成程序。等级为偶数的进程开始向各自的伙伴发送 ping 消息，并等待接收 pong。奇数进程的行为相反：它们等待 ping，一旦接收到 ping，就向各自的伙伴发送 pong。

```cpp
while(ping_pong_count < num_ping_pong){
  // First receive the ping and then send the pong
  ping_pong_count++;
  if(odd){
    MPI::COMM_WORLD.Recv(&ping_pong_count, 1, MPI::INT,
                         partner_id, 0);
    MPI::COMM_WORLD.Send(&ping_pong_count, 1, MPI::INT,
                         partner_id, 0);
  } else {
    MPI::COMM_WORLD.Send(&ping_pong_count, 1, MPI::INT,
                         partner_id, 0);
    MPI::COMM_WORLD.Recv(&ping_pong_count, 1, MPI::INT,
                         partner_id, 0);
  }
}
// Terminate MPI
MPI::Finalize();
```

代码清单 9.4: 乒乓程序中的消息。





![](img/060e94bd0995d0022741c9074160fafb_322_0.png)

图 9.4 有序进程环上乒乓消息的抽象。

### 9.4 非阻塞通信（进程环中的乒乓）

我们已将函数 Send() 作为发起点对点通信的例程示例进行介绍。这是基本的阻塞发送操作，在不同系统上可能有不同的实现。虽然我们在上一节中提到它是一个阻塞例程，但这是一个过于简化的说法。正式定义指出，它仅在发送任务的应用程序缓冲区可供重用后才返回。MPI 标准允许使用系统缓冲区，但不一定要求这样做。某些实现可能使用同步发送（Ssend()）来实现基本的阻塞发送，其中进程实际上会被阻塞，直到目标进程开始接收消息。因此，虽然 Recv() 始终是阻塞的，但 Send() 通常仅对大消息是阻塞的。

阻塞通信可能导致进程之间出现死锁。死锁被定义为一种特定条件：两个或多个进程各自在等待对方释放资源，或者超过两个进程在循环链中等待资源。我们使用清单 9.5 中所示的代码（乒乓程序的一个变体）来说明这种情况。我们不是将进程分组成对进行通信，而是如图 9.4 所示，将它们结构化为一个有序环。在这种情况下，我们需要知道通信的前一个和下一个进程的编号。对于几乎任何进程 i，下一个进程的等级为 i + 1。唯一的例外是进程 numP - 1，其下一个进程是 0。确定前一个进程的方法类似：除了进程 0 以外，所有情况均为 i - 1，而进程 0 的前驱是 numP - 1。这里我们展示新乒乓程序的初步版本：

```
1 #include <stdio.h>
2
3 #include "mpi.h"
4
5 int main( int argc, char *argv[]){
6 /* Initialize MPI */
7 MPI::Init(argc,argv);
8
/* Get the number of processes
9 // Get the ID of the process
10 int myID=MPI::COMM_WORLD.Get_rank();
11
12 if(argc < 2){
13 // Only the first process prints the output message
14 if(myID){
15 std::cout << "ERROR: The syntax of the program is ping-pong num_ping-pong" << std::endl;
16 MPI::COMM_WORLD.Abort(1);
17 }
18
19 int num_ping_pong = atoi(argv[1]);
20 int ping_pong_count = 0;
21 int next_id = myID+1, prev_id=myID-1;
22 if(next_id == numP)
23 next_id = 0;
24
25 if(prev_id < 0)
26 prev_id = numP-1;
27 while(ping_pong_count < num_ping_pong){
28 ping_pong_count++;
29
30 // Send the ping
31 MPI::COMM_WORLD.Send(&ping_pong_count,1,MPI::INT,next_id,0);
32
33 // Wait and receive the ping
34 MPI::COMM_WORLD.Recv(&ping_pong_count,1,MPI::INT,prev_id,0);
35
36 // Send the pong
37 MPI::COMM_WORLD.Send(&ping_pong_count,1,MPI::INT,prev_id,0);
38
39 // Wait and receive the pong
40 MPI::COMM_WORLD.Recv(&ping_pong_count,1,MPI::INT,next_id,0);
41
42 // Terminate MPI
43 MPI::Finalize();
44 }
```

清单 9.5：带阻塞通信的进程环乒乓模拟。

不幸的是，这段代码会生成一系列循环的 Send() 调用。令人惊讶的是，上述代码在许多场景下实际上不会发生死锁。如前所述，虽然 Send() 是一个阻塞调用，但 MPI 规范指出，该例程会阻塞直到发送缓冲区可以被回收，即当网络可以缓冲消息时。如果消息最终无法被网络缓冲，它们将阻塞直到发布了匹配的接收操作。在我们的例子中，消息足够小，几乎所有网络都能够缓冲它们。然而，如果消息更大且无法被网络缓冲会发生什么呢？一般来说，由于网络特性可能非常不同，依赖缓冲容量不是一种好的做法。防止意外死锁的一个解决方案是使用非阻塞通信调用：

- MPI::Request Isend(const void* buf, int count, const Datatype& datatype, int dest, int tag)
- MPI::Request Recv(void* buf, int count, const Datatype& datatype, int source, int tag)

与基本的 Send() 和 Recv() 调用相比，语法的唯一区别是非阻塞例程返回 MPI::Request 类的一个对象。该对象包含有关消息状态的信息。Isend() 和 Irecv() 都会立即返回而不阻塞计算，我们必须与 MPI::Request 对象交互以同步消息。MPI 提供两种方法来同步非阻塞通信。首先，wait() 方法（在 MPI::Request 类中）会阻塞计算，直到消息已发送或接收。此外，Test() 返回一个布尔值，指示操作是否完成，但永远不会阻塞进程。

我们修改了清单 9.5 的循环，使其现在使用非阻塞通信例程。由于 Isend() 不阻塞计算，因此所有进程都停留在 Send() 例程中被阻塞的风险不存在。以下代码是安全的，不会发生死锁：

```
#include <stdlib.h>
#include "mpi.h"

int main( int argc, char *argv[]){
  // Initialize MPI
  MPI::Init(argc, argv);

  // Get the number of processes
  int numProcs=MPI::COMM_WORLD.Get_size();
  // Get the ID of the process
  int myId=MPI::COMM_WORLD.Get_rank();

  if(argc < 2){
    // Only the first process prints the output message
    if(myId==0)
      std::cout << "ERROR: The syntax of the program is mpi-ping-pong <number of pongs>" << std::endl;
    MPI::COMM_WORLD.Abort(1);
  }

  int num_ping_pong = atoi(argv[1]);
  int ping_pong_count = 0;
  int next_id = myId+1, prev_id=myId-1;

  if(next_id == numProcs)
    next_id = 0;

  if(prev_id < 0)
    prev_id = numProcs-1;

  MPI::Request rq_send, rq_recv;

  while(ping_pong_count < num_ping_pong){
    // First receive the ping and then send the pong
    ping_pong_count++;

    rq_send = MPI::COMM_WORLD.Isend(&ping_pong_count, 1, MPI::INT,
    next_id, 0);
    rq_recv = MPI::COMM_WORLD.Irecv(&ping_pong_count, 1, MPI::INT,
    prev_id, 0);
    rq_recv.Wait();

    rq_send = MPI::COMM_WORLD.Isend(&ping_pong_count, 1, MPI::INT,
    prev_id, 0);
    rq_recv = MPI::COMM_WORLD.Irecv(&ping_pong_count, 1, MPI::INT,
    next_id, 0);
    rq_recv.Wait();
  }

  // Terminate MPI:
  MPI::Finalize();
}
```

清单 9.6：带非阻塞通信的进程环乒乓模拟。

请注意，仅将 Send() 方法替换为相应的 Isend() 就可以解决死锁情况。我们还修改了接收函数，以提供使用 Irecv() 的示例。除了避免意外死锁外，非阻塞通信通常用于重叠计算和通信，这将在第 9.6 节中解释。

### 9.5 集体通信（计算素数）

大多数通信模式都可以使用已经解释的点对点通信来设计。然而，MPI 提供了一组用于涉及某个通信域中所有进程的通信模式的例程，即所谓的集体通信。使用集体通信的两个主要优势是：

- 减少编程工作量。我们可以重用 MPI 开发者已经实现的代码，而不是为复杂的通信模式编写手工制作的版本。
- 性能优化，因为实现通常是高效的，尤其是针对特定架构进行优化时 [14,22]。

一个新程序被用作说明 MPI 中集体通信的示例。我们使用并行编程来确定 0 到某个上界 n 之间的素数总数。n 的值作为命令行参数提供给程序。朴素素数搜索的顺序参考代码如下：

```
int totalPrimes = 0;
bool prime;
for(int i=2; i<=n; i++){
prime = true;
for(int j=2; j<i; j++){
if((i%j) == 0){
prime = false;
```


break;
}
}
totalPrimes += prime;
}

外层循环对 2 到 n 之间的所有数字进行暴力枚举（0 和 1 不是素数）。对于每个数字 i，我们判断它是否是 j 的倍数。如果存在这样的倍数，则结束对 i 的探测，因为它显然不是素数。如果未找到除数，即 i 是素数，则将变量 totalPrimes 加 1。

并行程序的开头与之前的示例非常相似（参见清单 9.7）：MPI 初始化和相关参数的解析。不过，我们引入了一点修改。只有进程 0 从标准输入读取数字 n，因此在开始计算之前，我们需要将其发送到其他进程。请注意，此示例是人为构造的，因为所有进程实际上都可以访问 MPI 程序的参数。然而，它有助于解释如何高效地将相同数据从一个进程发送到其他进程。因此，初始化部分如下：

```
#include <stdlib.h>
#include "mpi.h"

int main (int argc, char *argv[]){
    // Initialize MPI
    MPI::Init(argc,argv);

    // Get the number of processes
    int numProcs = MPI::COMM_WORLD.Get_size();
    // Get the ID of the process
    int myId=MPI::COMM_WORLD.Get_rank();

    if(argc < 2){
        // Only the first process prints the output message
        if(!myId)
            std::cout << "ERROR: The syntax of the program is ./primes n"
            << std::endl;
        MPI::COMM_WORLD.Abort(1);
    }

    int n;
    if(!myId)
        n = atoi(argv[1]);

    // Barrier to synchronize the processes before measuring time
    MPI::COMM_WORLD.Barrier();

    // Measure the current time
    double start = MPI::Wtime();
```

### 清单 9.7 统计素数个数的程序初始部分

前面的代码中包含了两个需要进一步说明的新 MPI 方法。`MPI::Wtime()` 是一个以 double 类型返回当前时间的方法。它用于测量程序的执行时间。然而，在并行程序中，希望所有进程在同一时刻开始测量执行时间。这就是我们在代码中包含该方法的原因。

![](img/060e94bd0995d0022741c9074160fafb_327_0.png)

### 图 9.5 从进程 0 广播一个元素

代码中的 `Barrier()`。这是 MPI 中可用的最简单的集体通信操作，用于同步指定通信域中的进程：在所有进程都到达屏障之前，没有进程可以继续执行。

计时器正确初始化后，我们广播上界 n 的值，即将其从进程 0 发送到指定通信域中的所有其他进程，如图 9.5 所示。`Bcast()` 是另一种集体通信操作，因为通信域中的所有进程都参与其中。当然，同样的效果也可以通过简单的点对点通信实现：

```
if(myId)
for(i=1; i<numP; i++)
MPI::COMM_WORLD.Send(&n, 1, MPI::INT, i, 0);
else
MPI::COMM_WORLD.Recv(&n, 1, MPI::INT, 0, 0);
```

不过，通过使用 MPI 实现为常见集体通信（如前所述的广播）提供的方法，可以减少编程工作量。此外，这些方法通常比我们的临时实现获得更好的性能，因为它们通常采用树或其他针对底层互连网络特性和拓扑优化的通信模式设计。广播方法的语法如下：

- `void Bcast(void* buffer, int count, const MPI::Datatype& datatype, int root)`

该例程必须由通信域中的所有进程调用。大多数参数已在讨论点对点通信的章节中解释过。唯一的新参数是 root：它指定持有数据的源进程。尽管根进程和接收进程执行不同的任务，但它们都调用相同的方法。当根进程（在我们的示例中，即进程 0）调用 `Bcast()` 时，数据会发送到所有其他进程。当接收进程调用 `Bcast()` 时，来自根进程的数据会被复制到其局部变量中。当所有进程都接收到数据时，广播完成。如果同一通信域中的某个接收进程未参与广播（即在源代码中未声明参与），将发生死锁。我们包含清单 9.8 中的片段来执行广播代码并检查 n 的值是否正确。

```
// Send the value of n to all processes
MPI::COMM_WORLD.Bcast(&n, 1, MPI::INT, 0);

if (n < 1) {
// Only the first process prints the output message
if(!myId)
std::cout << "ERROR: The parameter 'n' must be higher than 0"
<< std::endl;
MPI::COMM_WORLD.Abort(1);
}
```

### 清单 9.8：将上界广播到所有进程

既然 n 对所有进程都可用，我们可以开始统计素数了。我们划分工作负载，使每个进程探测不同的整数，即将外层循环中的元素 i 分发给各个进程。具体来说，我们采用循环分发方式，数字逐个分配给不同的进程。如清单 9.9 所示，在循环语法中包含变量 myId 和 numP，使每个进程可以处理多个 i 值。

```
// Perform the computation of the number of primes
// between 0 and n in parallel
int myCount = 0;
int total;
bool prime;

// Each process analyzes only part of the numbers below n
// The distribution is cyclic for better workload balance
for(int i = 2+myId; i < n; i += 1+numP){
prime = true;
for(int j = 2; j < j*j; j++){
if((i%j) == 0){
prime = false;
break;
}
}
myCount += prime;
}
```

### 清单 9.9：计算素数个数

在程序的这一点，每个进程在 myCount 中累积了不同的值，该值表示在其特定索引范围内找到的素数个数。素数总数是所有进程中存储的 myCount 值之和。类似于广播，我们可以将所有进程的 myCount 值发送到进程 0，最后以顺序方式将这些值相加来执行此求和操作：

```
if(!myId){
    total = myCount;
    for(int i=1; i<numP; i++){
        MPI::COMM_WORLD.Recv(&myCount, 1, MPI::INT, i, 0);
        total += myCount;
    }
}
else
    MPI::COMM_WORLD.Send(&myCount, 1, MPI::INT, 0, 0);
```

这是使用点对点通信实现归约的一种正确但低效的方法。一个重要的缺点是，目标进程的代码要求有序接收。假设进程 2 比进程 1 早几秒发送消息。高效的无序实现会利用这些秒数，用进程 2 的值更新变量 total。然而，在之前的实现中，total 必须先用进程 1 的值更新，然后再用进程 2 的值，依此类推。我们现在修改之前的归约实现，以支持无序更新：

```
MPI::Status status;
if(!myId){
    total = myCount;
    for(int i=1; i<numP; i++){
        MPI::COMM_WORLD.Recv(&myCount, 1, MPI::INT,
                             MPI::ANY_SOURCE, 0, status);
        total += myCount;
    }
}
else {
    MPI::COMM_WORLD.Send(&myCount, 1, MPI::INT, 0, 0);
}
```

只需在 root 值中指定 `MPI::ANY_SOURCE`，目标进程在收到一条消息后就会立即更新 total。不论哪个进程先发送都无关紧要。`MPI::ANY_TAG` 为 tag 参数提供了类似的功能。此外，我们可以在 `Recv()` 中指定 `MPI::Status` 类的一个对象，该对象包含 `Get_source()`、`Get_tag()` 和 `Get_error()` 方法，用于获取消息状态的信息。

一般来说，使用专门为此类操作设计的集体通信 `Reduce()` 更高效（见图 9.6）。MPI 归约集体通信的语法如下：

- `void Reduce(const void* sendbuf, void* recvbuf, int count, const MPI::Datatype& datatype, const MPI::Op& op, int root)`

唯一需要解释的参数是 op，它表示归约期间将执行的操作。在我们的程序中，需要使用加法（`MPI::SUM`），但 MPI 还定义了其他操作，例如乘法、逻辑与/或、最小值/最大值等。此外，我们可以使用用户定义的自定义操作。请注意，确保自定义操作是结合映射；否则，结果可能不正确。我们程序的其余部分（清单 9.10）包括：


![](img/060e94bd0995d0022741c9074160fafb_330_0.png)

## 图 9.6 归约到进程 0。

- 1. 用于归约的集体通信
- 2. 最终时间的度量
- 3. 打印结果
- 4. MPI 终结化

```
// Reduce the partial counts into 'total' in the Process 0
MPI::COMM_WORLD.Reduce(&myCount, &total, 1,
MPI::INT, MPI::SUM, 0);

// Measure the current time
double end = MPI::Wtime();

if(!myId) {
    std::cout << total << " primes between 1 and "
    << n << std::endl;
    std::cout << "Time with " << nprc << " processes: "
    << end-start << " seconds" << std::endl;
}
// Terminate MPI
MPI::Finalize();
```

## 清单 9.10：每个进程获得的素数归约。

本节介绍的程序使用了三种常见的阻塞集体通信（Barrier()、Bcast() 和 Reduce()）作为代表性示例。尽管后续章节的程序将使用更多示例，我们还是想简要列出一些有用的 MPI 集体通信。

- Allreduce()。归约与广播的组合，使输出对所有进程均可用。
- Scatter()。将根进程中可用的数据块拆分，并将不同片段发送到每个进程。
- Gather()。从不同进程发送数据并将其汇总到根进程中。
- Allgather()。类似于 Gather()，但输出汇总到所有进程的缓冲区中。
- Alltoall()。所有进程将数据散发到所有进程。

此外，这些例程还存在用于非阻塞通信的变体，以及每个进程的可变块大小。有关这些集体通信的更多信息可在 MPI 手册中找到。

### 9.6 重叠计算与通信（雅可比迭代）

科学应用中的一项常见任务是在带有狄利克雷边界条件的矩形域 \(\Omega\) 上迭代计算泊松方程 \(\Delta\phi(p) = f(p)\) 的稳态解，其中边界 \(\partial\Omega\) 上所有点 \(p\) 均满足 \(\phi(p) = g(p)\)。二阶导数之和

```
\Delta = \sum_{k=0}^{d-1} \frac{\partial^2}{\partial x_k^2} = \frac{\partial^2}{\partial x_1^2} + \dots + \frac{\partial^2}{\partial x_{d-1}^2}
```

在欧几里得空间中称为拉普拉斯算子，并局部测量定义在 \(d\) 维域上的实值函数 \(\phi\) 的曲率程度。通俗地说，如果将线性映射 \(\Delta\) 替换为矩阵 \(A\)，并将函数 \(\phi\) 和 \(f\) 替换为向量 \(x\) 和 \(b\)，则问题简化为求解给定 \(A\) 和 \(b\) 的方程 \(A \cdot x = b\) 的解。我们将看到，在 \(A = \Delta\) 的特殊情况下，可以通过在 \(\phi\) 的离散表示上反复对局部补丁求平均来计算解。

所提出的算法属于所谓的模板代码或张量卷积算法\(^2\) 的更广泛类别，该类算法分别对矩阵或更高维数组（张量）迭代应用小型掩码（模板）。为简单起见，我们将维度固定为 \(d = 2\)，即 \(\phi\) 可解释为连续图像，因此其离散版本为具有有限形状 rows \(\times\) cols 的矩阵数据。此外，我们将非齐次项 \(f\) 设为零。然而，非零 \(f\) 的推导很简单，留给读者作为练习。

使用正步长 \(h\) 的有限差分法对拉普拉斯算子 \(\Delta\) 的离散近似如下：

```
(\Delta \phi)(x, y) \approx \frac{\phi(x+h, y) + \phi(x-h, y) + \phi(x, y+h) + \phi(x, y-h) - 4 \cdot \phi(x, y)}{h^2}
```

由于按构造 $\Delta\phi = 0$，我们可以求解 $\phi(x, y)$ 的方程。进一步设置 $h = 1$ 作为单位步长，如果我们想用索引元组 $(i, j)$ 枚举网格顶点，这是一个合理的选择。$^3$ 因此，连续图像 $\phi$ 的矩阵表示数据上的离散更新规则由像素 $(i, j) \in \Omega \setminus \partial\Omega$ 的 4-邻域的普通平均值给出：

data[i, j] ← (data[i + 1, j] + data[i - 1, j] + data[i, j + 1] + data[i, j - 1]) / 4 .

由于每个元组 $(i, j)$ 都可以独立更新，并且由于需要大量网格顶点才能对连续域进行良好的近似，张量卷积算法通常被并行化 [6,18]。更新步骤在固有的顺序循环中重复，直到矩阵收敛。图 9.7 说明了任意矩阵的所谓雅可比算法。

接下来，您可以看到使用两个数组（data 和 buffer）的单个雅可比迭代步骤的顺序代码，形状为 rows x cols。第一个数组存储矩阵数据，第二个数组是用于更新值的辅助数组。

```
for(int i=1; i<rows-1; i++)
    for(int j=1; j<cols-1; j++)
    // calculate discrete Laplacian by averaging 4-neighborhood
    buff[i*cols+j] = 0.25*(data[(i+1)*cols+j]+data[(i-1)*cols+j]+
                               data[i*cols+j+1]+data[i*cols+j-1]);
    // this copy could be avoided by swapping pointers
    memcpy(data, buff, rows*cols*sizeof(float));
```

data 和 buffer 中存储的值之间的平方残差之和将在我们的示例中用作收敛度量：

```
float error = 0.0;
for(int i=1; i<rows-1; i++)
    for(int j=1; j<cols-1; j++)
        // determine difference between "data" and "buff"
        error += (data[i*cols+j]-buff[i*cols+j])*
                 (data[i*cols+j]-buff[i*cols+j]);
```

我们的雅可比迭代并行版本使用 1D 块分布，如图 9.8 所示。矩阵的形状以及收敛阈值均作为程序参数给出。为简单起见，我们假设行数必须是进程数的倍数。清单 9.11 显示了参数和矩阵的初始化。只有进程 0 调用函数 readInput 来初始化矩阵（可以实现为从文件读取，或临时生成矩阵）。

```
#include <stdlib.h>
#include <stdio.h>
#include <iostream>
```

3 这里通过忽略图像域与矩阵形状之间的仿射变换，抑制了方程中的不必要噪声。

![](img/060e94bd0995d0022741c9074160fafb_333_0.png)

## 图 9.7
对左上角输入矩阵重复应用更新步骤。

```
#include <string.h>
#include "mpi.h"

int main (int argc, char *argv[]){
    // Initialize MPI
    MPI::Init(argc, argv);

   int numprocs=MPI::COMM_WORLD.Get_size();
   // Get the ID of the process
   int myID=MPI::COMM_WORLD.Get_rank();
```

![](img/060e94bd0995d0022741c9074160fafb_334_0.png)

## 图 9.8 使用三个进程的 1D 分布示例。矩阵的行使用块方法分布。

```
   if(argc < 4){
   // Only the first process prints the output message
   if(myID)
   std::cout << "ERROR: The syntax of the program is jacobi rows cols errThreshold" << std::endl;
   MPI::COMM_WORLD.Abort(1);
   }

   int rows = atoi(argv[1]); int cols = atoi(argv[2]);
   float errThres = atof(argv[3]);

   if((rows < 1) || (cols < 1)){
   // Only the first process prints the output message
   if(myID)
   std::cout << "ERROR: The number of rows and columns must be higher than 0" << std::endl;
   MPI::COMM_WORLD.Abort(1);
   }

   if(rows%numprocs){
   // Only the first process prints the output message
   if(myID)
   std::cout << "ERROR: The number of rows must be multiple of the number of processes" << std::endl;
   MPI::COMM_WORLD.Abort(1);
   }

   float *data;

   // Only one process reads the data of the initial matrix
   if(!myID){
   data = new float[rows*cols];
   readInput(rows, cols, data);
   }
}
```

![](img/060e94bd0995d0022741c9074160fafb_335_0.png)

## 图 9.9 从进程 0 散发数组。

```
MPI::COMM_WORLD.Abort(1);


}

float *data;

// Only one process reads the data of the initial matrix
if(!myID){
data = new float[rows*cols];
readInput(rows, cols, data);
}
```

## 清单 9.11：并行雅可比迭代的变量和矩阵初始化。

下一步是将矩阵分布到各个进程中。我们使用集体通信 Scatter()，如第 9.5 节所述，它将根进程中可用的数据块拆分，并将不同片段发送到每个进程。其行为如图 9.9 所示，语法为：

- Scatter(const void* sendbuf, int sendcount,
  const MPI::Datatype& sendtype, void* recvbuf, int recvcount,
  const MPI::Datatype& recvtype, int root)

除了指定根进程的参数外，我们还必须为源进程和目标进程各指定三个参数：数据的源/目标缓冲区、数据类型和元素数量。请注意，sendcount 是进程接收的元素数量，而不是散发数组的长度。清单 9.12 展示了如何使用 Scatter() 集体通信分布如图 9.8 所示的矩阵。此代码片段还包括计时器和辅助数组 buff 的初始化。





```cpp
// The computation is divided by rows
int myRows = nrows/numP;

MPI::COMM_WORLD.Barrier();

// Measure the current time
double start = MPI::Wtime();

// Arrays for the chunk of data to work
float *myData = new float[myRows*cols];
float *buff = new float[myRows*cols];

// Scatter the input matrix
MPI::COMM_WORLD.Scatter(data, myRows*cols, MPI::FLOAT, myData,
                        myRows*cols, MPI::FLOAT, 0);
memcpy(buff, myData, myRows*cols*sizeof(float));
```

### 清单 9.12：使用 1D 块分布散布矩阵。

此时，各进程几乎拥有在第一次迭代中最初更新行所需的所有值。例如，在图 9.8 中，进程 1 拥有更新第 5 行和第 6 行（即其中央行）所需的所有信息，但暂时无法更新第 4 行和第 7 行。然而，为了更新其边界行，各进程需要其他进程中存储的行的值。在我们的示例中，进程 1 需要第 3 行（存储在进程 0 中）来更新第 4 行，还需要第 8 行（存储在进程 2 中）来更新第 7 行。因此，我们需要在每次迭代开始时在各进程之间共享边界行。

基于这些假设，雅可比迭代步骤在清单 9.13 所列的 while 循环体中实现。在发送和接收边界行后，每个进程执行单元的更新，随后计算其局部误差。迭代以一种称为 Allreduce() 的归约集体操作的扩展版本结束，该操作将所有进程中的局部误差之和存储起来。请注意，这种全局误差的归约与广播的组合对于避免可能由 while 循环中检查条件的混合求值引起的死锁至关重要。

```cpp
float error = errThres+1.0;
float myError;

// Buffers to receive the boundary rows
float *prevRow = new float[cols];
float *nextRow = new float[cols];

while(error > errThres){
    if(myId > 0){
        // Send the first row to the previous process
        MPI::COMM_WORLD.Send(myData, cols, MPI::FLOAT, myId-1, 0);
    }
    if(myId < numP-1){
        // Receive the next row from the next process
        MPI::COMM_WORLD.Recv(nextRow, cols, MPI::FLOAT, myId+1, 0);
        // Send the last row to the next process
        MPI::COMM_WORLD.Send(&myData[(myRows-1)*cols], cols,
                             MPI::FLOAT, myId+1, 0);
    }
    if(myId > 0)
    {
        // Receive the previous row from the previous process
        MPI::COMM_WORLD.Recv(prevRow, cols, MPI::FLOAT, myId-1, 0);
    }
    // Update the first row
    if((myId > 0) && (myRows>1))
    {
        for(int j=1; j<=cols; j++)
            buff[j] = 0.25*(myData[cols+j]+myData[j-1]+
                            myData[j+1]+prevRow[j]);
        myData[j]=prevRow[j];
    }
    // Update the main block
    for(int i=1; i<myRows-1; i++)
        for(int j=1; j<=cols; j++)
            // calculate discrete Laplacian by average 4-neighborhood
            buff[i*cols+j]=
            0.25*(myData[(i+1)*cols+j]+myData[i*cols+j-1]+
                  myData[i*cols+j+1]+myData[(i-1)*cols+j]);
    // Update the last row
    if((myId < numP-1) && (myRows > 1))
    {
        for(int j=1; j<=cols; j++)
            buff[(myRows-1)*cols+j] =
            0.25*(nextRow[j]+myData[(myRows-1)*cols+j-1]+
                  myData[(myRows-1)*cols+j+1]+myData[(myRows-2)*cols+j]);
    }
    // Calculate the error of the block
    myError = 0.0;
    for(int i=0; i<myRows; i++)
        for(int j=1; j<=cols; j++)
            // determine difference between 'data' and 'buff'
            myError += (myData[i*cols+j]-buff[i*cols+j])*
                       (myData[i*cols+j]-buff[i*cols+j]);
    }
    memcpy(myData, buff, myRows*cols*sizeof(float));
    // Sum the error of all the processes
    // Output is stored in the variable 'error' of all processes
    MPI::COMM_WORLD.Allreduce(&myError, &error, 1, MPI::FLOAT,
                              MPI::SUM);
}
```

### 清单 9.13：并行雅可比迭代。

一旦矩阵收敛，所有进程都必须将其矩阵的最终部分发送到根进程，以便打印结果。此操作使用 Gather() 集体操作执行，其行为与 Scatter() 相反（参见图 9.10）。

![](img/060e94bd0995d0022741c9074160fafb_338_0.png)

### 图 9.10
将数组收集到进程 0。

```cpp
Gather(const void* sendbuf, int sendcount,
       const MPI::Datatype& sendtype, void* recvbuf,
       int recvcount, const MPI::Datatype& recvtype, int root)
```

收集和打印结果（调用外部函数 printOutput()、测量执行时间和 MPI 终止包含在清单 9.14 中。

```cpp
// Only Process 0 writes
// Gather the final matrix to the memory of Process 0
MPI::COMM_WORLD.Gather(myData, myRows*cols, MPI::FLOAT, data,
                       myRows*cols, MPI::FLOAT, 0);
// Measure the current time
double end = MPI::Wtime();
if(myId == 0) {
    std::cout << "Time with " << numP << " processes: "
              << end-start << " seconds " << std::endl;
    printOutput(rows, cols, data);
    delete [] data;
}
delete [] myData;
delete [] buff;
delete [] prevRow;
delete [] nextRow;

// Terminate MPI
MPI_Finalize();
}
```

### 清单 9.14：使用 1D 块分布收集矩阵。

不幸的是，所述的并行化方案存在性能问题：所有进程必须等待通信完成后才能更新行。然而，每个进程中的大部分计算（即更新所有内部行）与通信无关，因为我们只访问存储在同一进程中的行。

我们能否通过在消息仍在传输时更新内部行来重叠通信和计算？答案是肯定的。重叠是一种常用的技术，用于提高 MPI 程序的性能 [5,12]。

清单 9.15 展示了如何通过使用第 9.4 节中介绍的非阻塞通信来重叠计算和通信，从而修改所提出的算法。与之前的版本类似，每次迭代都从通信开始。然而，现在我们使用 Isend() 和 Irecv() 而不是它们的阻塞对应项。因此，进程可以在消息通信期间更新其内部行。在更新边界行之前，我们使用 MPI::Request 类中定义的 Wait() 方法等待通信完成。

```cpp
float error = errThres+1.0;
float myError;
// Buffers to receive the boundary rows
float *prevRow = new float[cols];
float *nextRow = new float[cols];
MPI::Request request[4];
while(error > errThres){
    if(myId > 0){
        // Send the first row to the previous process
        request[0] = MPI::COMM_WORLD.Isend(myData, cols, MPI::FLOAT,
                                           myId-1, 0);
        // Receive the previous row from the previous process
        request[1] = MPI::COMM_WORLD.Irecv(prevRow, cols, MPI::FLOAT,
                                           myId-1, 0);
    }
    if(myId < numP-1){
        // Send the last row to the next process
        request[2] = MPI::COMM_WORLD.Isend(&myData[(myRows-1)*cols],
                                           cols, MPI::FLOAT, myId+1, 0);
        // Receive the next row from the next process
        request[3] = MPI::COMM_WORLD.Irecv(nextRow, cols,
                                           MPI::FLOAT, myId+1, 0);
    }
    // Update the main block
    for(int i=1; i<myRows-1; i++)
        for(int j=1; j<cols-1; j++)
            // Discrete Laplacian by averaging 4-neighborhood
            buff[i*cols+j] =
            0.25*(myData[(i+1)*cols+j]+myData[(i-1)*cols+j]+
                  myData[i*cols+j+1]+myData[i*cols+j-1]);
    // Update the first row
    if(myId > 0)
    {
        request[1].Wait();
        if(myRows > 1)
            for(int j=1; j<cols-1; j++)
            {
                buff[j] = 0.25*(myData[cols+j]+myData[j-1]+
                                myData[j+1]+prevRow[j]);
            }
    }
    // Update the last row
    if(myId < numP-1)
    {
        request[3].Wait();
        if(myRows > 1)
            for(int j=1; j<cols-1; j++)
            {
                buff[(myRows-1)*cols+j] =
                0.25*(myData[(myRows-1)*cols+j-1]+
                      myData[(myRows-1)*cols+j+1]+myData[(myRows-2)*cols+j]);
            }
    }
    memcpy(myData, buff, myRows*cols*sizeof(float));
    // Sum the error of all the processes
    // Output is stored in the variable 'error' of all processes
    MPI::COMM_WORLD.Allreduce(&myError, &error, 1, MPI::FLOAT,
                              MPI::SUM);
}
```

### 清单 9.15：带有非阻塞通信的并行雅可比迭代。

为了测试非阻塞通信是否有用，我们在一台配备四个 16 核 AMD Opteron 6272 处理器（即 64 个 2.10 GHz 核心）的系统上运行了我们的阻塞版本和非阻塞版本。图 9.11 显示了两段代码计算 4096 × 4096 浮点数矩阵（强规模化）且误差阈值为 0.1 时的加速比。对于少量进程，加速比几乎相同，因为块足够大，以至于每次迭代步骤的计算时间远长于通信时间。因此，隐藏通信时间不影响性能。然而，在 64 个进程上，非阻塞通信的实现要好得多。在这种情况下，每次迭代步骤中的通信时间和计算时间更加相似（因为块更小）。因此，隐藏通信时间对性能有很大影响。请注意，由于通信需求高，阻塞方法在 64 个进程上无法扩展。





![](img/060e94bd0995d0022741c9074160fafb_341_0.png)

图 9.11 带阻塞和非阻塞通信的 Jacobi 并行化在 64 核系统上的性能。矩阵维度为 4096 x 4096，误差阈值为 0.1。

### 9.7 派生数据类型（带子矩阵散射的矩阵乘法）

如前几节所示，所有通信例程（包括点对点和集体通信）都有 MPI::Datatype 类的参数来指定数据类型。迄今为止，我们始终使用预定义的 MPI 类型，如 MPI::INT 或 MPI::FLOAT，这使我们可以发送内存中连续的相同类型数据。

但是，如果我们想要发送内存中非连续的数据，该怎么办？是否应该为每个连续块创建一条消息（这会带来发送多条小消息的性能劣势）？如果我们想要发送不同类型的数据，又该怎么办？使用预定义的数据类型作为构建块，MPI 允许程序员使用一系列 MPI 方法定义自己的派生类型。

MPI 中有三种派生数据类型。这些方法是扩展 MPI::Datatype 的任何类的一部分：

- MPI::Datatype Create_contiguous(int count)。它创建一个新数据类型，定义为另一种现有类型的 count 个连续元素。
- MPI::Datatype Create_vector(int count, int blocklength, int stride)。它可用于引用等间距、固定大小的数据块。每个块只是旧数据类型的 blocklength 个元素的简单串联，块之间的间距 stride 是旧数据类型范围的倍数，用于跳过。数据类型中的块数由 count 指定。
- MPI::Datatype Create_struct(int count, const int array_of_blocklengths[], const MPI::Aint array_of_displacements[], const MPI_Datatype array_of_types[])。这是更通用的数据类型。它允许在非连续块中复制旧类型。但是，块大小和步幅可以不同。

我们将在缩放矩阵乘积 $\alpha \cdot A \cdot B = C$ 的并行实现中使用这三种派生数据类型，其中 A、B 和 C 分别是维度为 m x k、k x n 和 m x n 的矩阵。此外，$\alpha$ 是一个用于缩放矩阵乘积的浮点数。

每个进程负责 C 的一个 2D 列块。我们分发 A 的行和 B 的列，使每个进程都拥有计算其 C 块所需的行和列。图 9.12 说明了九个进程的这种分发示例。为简单起见，m 和 n 必须都是进程数的倍数。

![](img/060e94bd0995d0022741c9074160fafb_342_0.png)

在这种情况下，矩阵的形状以及标量 $\alpha$ 的值由进程 0 从配置文件中读取，随后广播到所有进程。如清单 9.16 所示，我们首先设计一个结构体 params 来存储参数。MPI 初始化后，我们创建一个 MPI 结构体数据类型（paramsType）以仅用一条消息发送这些参数。请注意，我们还在变量 dimGrid 中保存进程网格的维度，并检查是否可以创建一个方形网格（第 24 行）。

数据类型的创建包含两个步骤。首先，我们使用适当的 create_struct() 例程声明它。第一个参数指定我们的结构体有两个块。因此，其他参数必须是两个条目的数组，每个块一个。填充块长度（3, 1）及其数据类型（MPI::INT, MPI::FLOAT）很简单。但是，确定位移或偏移量不那么明显。虽然我们知道第一个块没有位移（值为 0），但我们需要 Get_extent() 例程（它提供 MPI 数据类型的大小）来指示第二个块的位移。定义数据类型后，必须使用 Commit() 方法确认类型的创建。清单 9.16 以进程 0 广播结构体、检查维度以及初始化矩阵结束（使用从输入文件读取矩阵值的函数）。

```
#include <stdlib.h>
#include <stdio.h>
#include <iostream>
#include <string.h>
#include <math.h>
#include "mpi.h"

struct params
{
  int m, k, n;
  float alpha;
};

int main (int argc, char *argv[]){
  // Initialize MPI
  MPI::Init(argc, argv);

  // Get the number of processes
  int numProcs=MPI::COMM_WORLD.Get_size();
  int gridDim = sqrt(numProcs);

  // Get the ID of the process
  int myId=MPI::COMM_WORLD.Get_rank();

  if(gridDim*gridDim != numProcs)
    // Only the first process prints the output message
    if(!myId)
      std::cout << "ERROR: the number of processes must be square"
                << std::endl;

  MPI::COMM_WORLD.Abort(1);

  // Arguments for the datatype
  params p;
  int blockLengths[2] = {3, 1};
  MPI::Aint lb, extent;
  MPI::INT.Get_extent(lb, extent);
  MPI::Aint disp[2] = {0, 3*extent};
  MPI::Datatype types[2] = {MPI::INT, MPI::FLOAT};

  // Create the datatype for the parameters
  MPI::Datatype paramsType =
    MPI::INT.Create_struct(2, blockLengths, disp, types);
  paramsType.Commit();

  // Process 0 reads the parameters from a configuration file
  if(!myId)
    readParams(p);

  MPI::COMM_WORLD.Barrier();
  double start = MPI::Wtime();

  // Broadcast of all the parameters using one message
  MPI::COMM_WORLD.Bcast(&p, 1, paramsType, 0);

  if((p.m < 1) || (p.k < 1) || (p.n < 1)){
    // Only the first process prints the output message
    if(!myId)
      std::cout << "ERROR: 'm', 'k' and 'n' must be higher than 0"
                << std::endl;

    MPI::COMM_WORLD.Abort(1);
  }

  if((p.m % gridDim) || (p.n % gridDim)){
    // Only the first process prints the output message
    if(!myId)
      std::cout << "ERROR: 'm', 'n' must be multiple of the grid dimensions."
                << std::endl;

    MPI::COMM_WORLD.Abort(1);
  }

  float *A, *B, *C, *myA, *myB, *myC;
  // Only one process reads the data from the files
  if(!myId){
    A = new float[p.m * p.k];
    B = new float[p.k * p.n];
    readInput(p.m, p.k, p.n, A, B);
  }
}
```

清单 9.16：并行矩阵乘法中变量的初始化与广播。

由于只有进程 0 初始化了矩阵，我们必须在进程之间分发必要的片段。请注意，图 9.12 说明了我们如何为乘积分发矩阵的示例。在我们的示例中，由于网格维度为 3 x 3，每个块的行数和列数分别为 k/3 = 3 和 n/3 = 4。清单 9.17 的前两行展示了如何确定 A 和 C 每个块的行数（blockRows）以及 B 和 C 每个块的列数（blockCols）。

清单 9.17 继续介绍 A 的行分发。由于 C++ 中矩阵的元素是按行连续存储的，我们可以使用派生数据类型“contiguous”来表示一行块。在数据类型的声明中（第 86–87 行），我们只需指定元素数量，即每个块的行数（blockRows）乘以每行的长度（k）。Commit() 之后，进程 0 将相应的行块发送到所有进程，这些进程将其存储在辅助数组 myA 中。

这个派生数据类型的简单示例展示了 Create_contiguous() 命令的实用性。然而，本示例中 A 的行分发本可以通过简单地发送 blockRows * k 个 MPI::FLOAT 来完成。尽管如此，Create_contiguous() 对于从现有基本数据类型或程序员定义的派生类型定义串联类型很有用。

```
int blockRows = p.m/gridDim;
int blockCols = p.n/gridDim;
MPI::Request req;
// Create the datatype for a block of rows of A
MPI::Datatype rowType =
MPI::FLOAT.Create_contiguous(blockRows*p.k);
rowType.Commit();
// Send the rows of A that needs each process
if(!myId){
  for(int i=0; i<gridDim; i++)
    for(int j=0; j<gridDim; j++)
      req = MPI::COMM_WORLD.Isend(&A[i * blockRows * p.k], 1, rowType, i * gridDim + j, 0);
}
myA = new float[blockRows*p.k];
MPI::COMM_WORLD.Recv(myA, 1, rowType, 0, 0);
```

清单 9.17 进程间 A 的行分发。

清单 9.18 展示了进程间 B 的列分发。前几行专门用于创建新数据类型。在这种情况下，列块的元素在内存中不是连续的，因此我们使用 Create_vector()。图 9.13 说明了在创建列块数据类型时 Create_vector() 参数的含义。count 是块数，即矩阵行数。块长度之前已在 blockCols 中计算。stride 指示每个块第一个位置之间的元素数量，即行长度（B 中的 n）。

调用 Commit() 后，进程 0 仅用每个进程一条消息发送相应的列。块在原始矩阵中不是连续的。因此，如果没有新数据类型，我们每个进程需要 k 条包含 blockCols 个浮点数的消息，增加了代码的复杂性和运行时间。关于 Recv()，我们希望将与每个进程关联的元素连续存储在 myB 中。我们无法使用 colsType 实现这一点，因为它会在块之间留下空步幅。因此，我们在 Recv() 中指示要保存 k * blockCols 个浮点数值。

迄今为止，参与同一点对点通信的所有发送和接收调用都使用相同的数据类型。然而，如本示例所示，这并非强制性的（有时甚至不宜如此）。传输的字节数必须在发送和接收的约束下一致，但元素可以用不同的类型表示。

```
// Create the datatype for a block of columns of B
MPI::Datatype colsType =
```


![](img/060e94bd0995d0022741c9074160fafb_346_0.png)

图 9.13
用于设计列块数据类型的 Create_vector() 参数表示。在此示例中，每个块包含四列。

```cpp
102 MPI::FLOAT.Create_vector(p, blockCols, p, n);
103 colstype.Commit();
104
105 // Send the columns of B that needs each process
106 if(myId)
107 {
108 for(int i=0; i<gridDim; i++)
109 {
110 for(int j=0; j<gridDim; j++)
111 {
112 myB = new float[p*blockCols];
113 MPI::COMM_WORLD.Recv(myB, p*blockCols, MPI::FLOAT, 0, 0);
```

清单 9.18: 进程间 B 矩阵列的分布。

一旦所有进程都接收到所需的 A 矩阵行和 B 矩阵列，它们就会计算存储在数组 myC 中的部分矩阵乘积。清单 9.19 显示了程序的相应部分：

```cpp
114 // Array for the chunk of data to work
115 myC = new float[blockRows*blockCols];
116
117 // The multiplication of the submatrices
118 for(int i=0; i<blockRows; i++)
119 for(int j=0; j<blockCols; j++)
120 {
121 myC[i*blockCols+j] = 0.0;
122 for(int k=0; k<p; k++)
123 myC[i*blockCols+j] += p_alpha*A[i*p+k]*myB[k*blockCols+j];
124 }
```

清单 9.19: 每个进程上的部分乘法。

![](img/060e94bd0995d0022741c9074160fafb_347_0.png)

图 9.14
用于设计二维块数据类型的 Create_vector() 参数表示。在此示例中，每个块包含三行四列。

在每个节点上完成矩阵乘积的部分计算后，必须将存储在进程 0 中的矩阵 C 的最终结果收集起来。然而，我们遇到了一个问题：辅助矩阵 myC 的连续行并未存储在 C 的连续位置中。回到图 9.12 的示例，在底部矩阵中可以看到，进程 0 中 C 的二维块的第一行和第二行在 C 中必须相隔八个元素（进程 1 和 2 中块的第一行）。在清单 9.20 中，部分结果使用预定义类型 MPI::FLOAT 发送到进程 0，因为 myC 中的值是连续存储的。然而，使用 Create_vector() 设计了一种新的数据类型 block2DType，以便仅通过一次 Recv() 调用存储二维块的值。使用 colsType 时的唯一区别是 count 的正确选择（使用 nRows 而非 k）。图 9.14 说明了向量类型参数的含义。程序通过释放数组和数据类型（使用 Free() 例程）结束。

```cpp
// Only Process 0 writes
// Gather the final matrix to the memory of Process 0
// Create the datatype for a block of columns
MPI::Datatype block2DType =
MPI::FLOAT.Create_vector(blockRows,
blockCols, p, n);
block2DType.Commit();

if (myId) {
C = new float[p*m*p*n];
}

for(int i=0; i<blockRows; i++)
memcpy(&C[i*p*n], &myC[i*blockCols],
blockCols*sizeof(float));

for(int i=0; i<gridDim; i++)
for(int j=0; j<gridDim; j++)
if(i | j)
MPI::COMM_WORLD.Recv(&C[i+blockRows*p*n+j+blockCols],
1, block2DType, i * gridDim + j, 0);
145 } else
146 MPI::COMM_WORLD.Send(myC, blockRows*blockCols,
147 MPI::FLOAT, 0, 0);
148
149 // Measure the current time and print by Process 0
150 double end = MPI::Wtime();
151
152 if(!myId){
153 std::cout << "Time with " << numP << " processes: "
154 << "end_start = " << seconds << std::endl;
155 printOutput(p, m, p, n, C);
156 delete [] A;
157 delete [] B;
158 delete [] C;
159
160 }
161 // Delete the types and arrays
162 rowsType.Free();
163 colsType.Free();
164 block2DType.Free();
165 delete [] myType;
166
167 delete [] myA;
168 delete [] myB;
169 delete [] myC;
170
171 // Terminate MPI
172 MPI::Finalize();
173 }
```

清单 9.20: 进程间 B 矩阵列的分布。

### 9.8 复杂通信子（使用 SUMMA 的矩阵乘法）

前一节所介绍算法的一个缺点在于，A 和 B 的某些数据被冗余存储。例如，第一行块被复制到进程 0、1 和 2 中（参见图 9.12）。集群中的内存并非无限。因此，在乘以大规模矩阵时，我们必须减少内存开销。此外，如果复制数据，初始数据分布的代价会更高。在本节中，我们将使用可扩展通用矩阵乘法算法（SUMMA）[9] 作为示例，这是一种并行算法，其中三个矩阵在进程间分布且没有冗余。

图 9.15 显示了三个矩阵如何分区以及每个块关联的进程。与前一节相比，这种分布的优势在于，任何矩阵的单个元素都不会在多个进程中复制。然而，计算部分乘积所需的并非所有数据都存储在进程的本地内存中。例如，进程 0 计算 C00 块。因此，它需要使用存储在其本地

![](img/060e94bd0995d0022741c9074160fafb_349_0.png)

图 9.15 SUMMA 算法中涉及的三个矩阵分布示例：A（左）· B（底）= C（右）。我们使用九个进程，维度为：m = 9，k = 6，n = 12。

内存中的因子，但还需要执行 A01 · B10 和 A02 · B20。然而，子矩阵 A01、A02、B10 和 B20 不存储在进程 0 的本地内存中。同样，进程 1 计算贡献 C01 = A00 · B01 + A01 · B11 + A02 · B21，但涉及的四个块（A00、A02、B11 和 B21）存储在其他进程中。

SUMMA 通过沿进程二维网格的行和列进行广播调用来实现通信，以分发块。计算在 √numP 次迭代的循环中执行。在每次迭代中，每行中的一个进程将其块 Aij 广播到同一行的其他进程。同样，块 Bij 沿网格的列进行广播。图 9.16、9.17 和 9.18 使用九个进程在 3 x 3 网格上说明了此过程。在每次迭代步骤中，相关进程乘以接收到的 A 和 B 块，随后将贡献累积到其对应的 C 块中。例如，进程 0 在连续迭代中乘以块对 (A00, B00)、(A01, B10) 和 (A02, B20)。循环结束时，预期结果 A00 · B00 + A01 · B02 + A02 · B20 存储在块 C00 中。

清单 9.21 显示了我们 MPI SUMMA 实现的第一部分。所有概念在前面的章节中已解释。MPI 初始化后，所有进程都从程序的命令行参数中获取矩阵维度（第 28–30 行）。代码继续进行参数检查：进程可以结构化为平方二维网格（第 34–41 行），矩阵维度是网格维度的倍数（第 43–51 行），且矩阵维度非零（第 53–60 行）。如果所有参数满足所述约束，进程 0 从

![](img/060e94bd0995d0022741c9074160fafb_350_0.png)

图 9.16 SUMMA 在 3 x 3 网格上第一次迭代的广播方案。

![](img/060e94bd0995d0022741c9074160fafb_350_1.png)

图 9.17 SUMMA 在 3 x 3 网格上第二次迭代的广播方案。

文件中读取输入矩阵（第 65–71 行），并使用新数据类型分发二维块，如前一节所述（第 73–112 行）。

```cpp
#include <stdlib.h>
#include <stdio.h>
#include <iostream>
#include <string.h>
#include <math.h>
```

![](img/060e94bd0995d0022741c9074160fafb_351_0.png)

图 9.18 SUMMA 在 3 x 3 网格上第三次迭代的广播方案。

```cpp
6 #include "mpi.h"
7
8 int main (int argc, char *argv[]){
9 /* Initialize MPI */
10
11 MPI::Init(argc,argv);
12
13 // Get the number of processes
14 int numP=MPI::COMM_WORLD.Get_size();
15
16 // Get the ID of the process
17 int myId=MPI::COMM_WORLD.Get_rank();
18
19 if(argc < 4) {
20 // Only the first process prints the output message
21 if(!myId){
22 std::cout <<
23 "ERROR: The syntax of the program is ./summa m k n"
24 << std::endl;
25 }
26 MPI::COMM_WORLD.Abort(1);
27 }
28
29 int m = atoi(argv[1]);
30 int k = atoi(argv[2]);
31 int n = atoi(argv[3]);
32
33 int gridDim = sqrt(numP);
34 // Check if a square grid could be created
if(gridDim * gridDim != numP) {
```





```cpp
// Only the first process prints the output message
if(!myId)
    std::cout << "ERROR: The number of processes must be square"
              << std::endl;

MPI::COMM_WORLD.Abort(1);
}

if((m % gridDim) | (n % gridDim) | (k % gridDim)){
// Only the first process prints the output message
if(!myId)
    std::cout
    << "ERROR: 'm', 'k' and 'n' must be multiple of sqrt(nump)"
    << std::endl;
MPI::COMM_WORLD.Abort(1);
}

if((m < 1) || (n < 1) || (k < 1)){
// Only the first process prints the output message
if(!myId)
    std::cout << "ERROR: 'm', 'k' and 'n' must be higher than 0"
              << std::endl;
MPI::COMM_WORLD.Abort(1);
}
}

float *A, *B, *C;

// Only one process reads the data from the files
if(!myId){
    A = new float[m*k];
    readInput(m, k, A);
    B = new float[k*n];
    readInput(k, n, B);
    C = new float[m*n];
}

// The computation is divided by 2D blocks
int blockRowsA = m/gridDim;
int blockRowsB = k/gridDim;
int blockColsB = n/gridDim;

// Create the datatypes of the blocks
MPI::Datatype blockType = MPI::FLOAT.Create_vector(blockRowsA,
                                                   blockRowsB, k);
MPI::Datatype blockBType = MPI::FLOAT.Create_vector(blockRowsB,
                                                    blockColsB, n);
MPI::Datatype blockCType = MPI::FLOAT.Create_vector(blockRowsA,
                                                    blockColsB, n);
blockType.Commit(); blockBType.Commit(); blockCType.Commit();

float* myA = new float[blockRowsA*blockColsB];
float* myB = new float[blockRowsB*blockColsB];
float* myC = new float[blockRowsA*blockColsB]();
float* bufA = new float[blockRowsA*blockColsB];
float* bufB = new float[blockRowsB*blockColsB];

// Measure the current time
MPI::COMM_WORLD.Barrier();
double start = MPI::Wtime();

// Request req;
MPI::Request req;
// Scatter A and B
if(!myId){
    for(int i=0; i<gridDim; i++)
        for(int j=0; j<gridDim; j++){
            req = MPI::COMM_WORLD.Isend(&A[i*blockRowsA + j*blockRowsB],
                                        1, blockType, i*gridDim+j, 0);
            req = MPI::COMM_WORLD.Isend(&B[i*blockRowsB + j*blockColsB],
                                        1, blockType, i*gridDim+i, 0);
        }
}
MPI::COMM_WORLD.Recv(myA, blockRowsA*blockColsB,
                     MPI::FLOAT, 0, 0);
MPI::COMM_WORLD.Recv(myB, blockRowsB*blockColsB,
                     MPI::FLOAT, 0, 0);
```

## 清单 9.21：SUMMA 中矩阵的初始化与分发。

矩阵分发后，我们可以启动 SUMMA 循环。每次迭代都需要对网格的行和列进行一次广播。我们不能直接使用第 9.5 节中介绍的广播，因为我们不需要将每个块发送给所有进程，而只需发送给所有进程的一个子集。到目前为止，我们只了解包含所有进程的通用通信子 MPI::COMM_WORLD。但是，MPI 提供了 Split() 例程，用于基于现有通信子创建新的通信子子集。

- Split(int color, int key)。它返回一个是先前通信子子集的新通信子。color 标识进程所包含的子集。key 指示进程在通信子中的等级。

表 9.1 列出了将 COMM_WORLD 中的进程划分为模拟所讨论通信方案的通信子所需的值。每个通信子都通过简单调用 Split() 创建，如清单 9.22 所示。

```cpp
// Create the communicators
MPI::Intercomm rowComm = MPI::COMM_WORLD.Split(myId/gridDim,
                                              myId%gridDim);
MPI::Intercomm colComm = MPI::COMM_WORLD.Split(myId%gridDim,
                                              myId/gridDim);
```

## 清单 9.22：通信子的创建。

| 进程 ↓ | 行通信子颜色 | 行通信子键 | 列通信子颜色 | 列通信子键 |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 | 0 |
| 2 | 0 | 2 | 2 | 0 |
| 3 | 1 | 0 | 0 | 1 |
| 4 | 1 | 1 | 1 | 1 |
| 5 | 1 | 2 | 2 | 1 |
| 6 | 2 | 0 | 0 | 2 |
| 7 | 2 | 1 | 1 | 2 |
| 8 | 2 | 2 | 2 | 2 |

清单 9.23 显示了主 SUMMA 循环。得益于新的通信子，每次迭代的广播只需两行代码（第 129–130 行）。在通信相应块后，每个进程使用相应的乘积更新块 Cij 的值（第 133–137 行）。

```cpp
// The main loop
for(int i=0; i<gridDim; i++){
    // The owners of the block to use copy it to the buffer
    if(myId/gridDim == i){
        memcpy(bufA, myA, blockRowsA*blockColsB*sizeof(float));
    }
    if(myId%gridDim == i){
        memcpy(bufB, myB, blockRowsB*blockColsB*sizeof(float));
    }
    // Broadcast along the communicators
    rowComm.Bcast(bufA, blockRowsA*blockRowsB, MPI::FLOAT, i);
    colComm.Bcast(bufB, blockRowsB*blockColsB, MPI::FLOAT, i);
    // The multiplication of the submatrices
    for(int i=0; i<blockRowsA; i++){
        for(int j=0; j<blockColsB; j++){
            for(int l=0; l<blockColsB; l++){
                myC[i*blockColsB+j] += bufA[i*blockColsB+l] *
                                       bufB[l*blockColsB+j];
            }
        }
    }
}
```

最后，必须将 C 的块发送到进程 0，以便它可以打印输出。程序的其余部分（清单 9.24）与前一节中显示的矩阵乘法结束部分类似。

```cpp
// Only Process 0 writes
// Gather the final matrix to the memory of Process 0
if(myId == 0)
{
    for(int i=0; i<blockRowsA; ++i)
        memcpy(&C[i*n+j], &myC[i*blockColsB],
               blockColsB*sizeof(float));

    for(int i=0; i<gridDim; i++)
        for(int j=0; j<gridDim; j++)
        {
            if(i != j)
                MPI::COMM_WORLD.Recv(&C[i*blockRowsA*n+j*blockColsB],
                                     1, blockType, i, gridDim*j, 0);
            else
                MPI::COMM_WORLD.Send(myC, blockRowsA*blockColsB,
                                     MPI::FLOAT, 0, 0);
        }

    // Measure the current time
    double end = MPI::Wtime();

    if(myId == 0)
        std::cout << " Time with " << num << " processes: "
                  << end-start << " seconds" << std::endl;
    printOutput(m, n, C);
    delete [] A;
    delete [] B;
    delete [] C;
}

MPI::COMM_WORLD.Barrier();

delete [] myA;
delete [] myB;
delete [] myC;
delete [] bufA;
delete [] bufB;

// Terminate MPI
MPI::Finalize();
return 0;
}
```

## 清单 9.24：MPI SUMMA 的结束。

我们对两种提出的矩阵乘法 MPI 实现（矩阵散射和 SUMMA）进行了性能比较。结果表明，SUMMA 是更好的选择，因为我们使用了更少的内存，并且还获得了更好的运行时间。有利于 SUMMA 的这一优势可以由其更优的数据分发方案来解释。第一种算法中矩阵散射的数据复制使得通信更加昂贵。此外，由于 SUMMA 中的块更小，我们还通过更好地利用 CPU 缓存提高了计算性能（参见图 9.19）。

![](img/060e94bd0995d0022741c9074160fafb_356_0.png)

图 9.19 在具有 64 个核心的系统上，使用矩阵散射和 SUMMA 的矩阵乘法算法性能比较。三个矩阵的形状固定为 8192 x 8192。

虽然 Split() 是最常用的通信子创建函数，但还有其他替代方案。例如，Dup() 创建原始通信子的副本。此外，我们可以使用 MPI::Group 类来关联多个进程，并随后使用它们创建一个组。包含通信子中所有进程的组可通过 Get_group() 获得。相反的函数，即使用组中的所有进程创建一个通信子，是 MPI::Intercomm::Create。使用基本 Split() 和 Dup() 例程无法创建的通信子的构建过程包括创建所需的 MPI::Group，然后调用 Create()。组分配的内存通过 Free() 释放。存在多个用于操作组的例程：

- Union()。通过组合两个原始组的所有进程来生成一个组。
- Intersection()。以两个组作为输入，并创建一个新组，其中包含同时包含在两个原始组中的进程。
- Difference()。创建一个组，其中包含第一个输入组中包含但第二个输入组中不包含的进程。
- Incl()。它接收一个组和一个等级列表作为输入。新组包括原始组中等级包含在列表中的进程。
- Excl()。与前一个类似，但新组包括原始组中的所有进程，除了列表中的进程。

### 9.9 展望

本章未涉及 MPI 标准 v3.1 [8] 中包含的其他功能，例如非阻塞集体例程和并行 I/O 例程。自该版本以来，MPI 中包含的另一项重要改进是远程内存访问（RMA）或单边通信。但是，我们建议读者在读完本书之前跳过此主题，因为 MPI 的



![](img/060e94bd0995d0022741c9074160fafb_357_0.png)

**图 9.20**
在区间 [-1, 1] × [-1, 1] 中均匀绘制 n = 50 个随机样本，对内接面积 A(D) 和 A(S) 进行近似。

单向通信调用 [8] 是 PGAS 语言（如 UPC++）中可用的远程副本的改编，将在下一章中详细说明。

### 9.10 附加练习

- 1. 设 S 为边长 l = 2 的实心正方形，D 为半径 r = 1 的实心圆盘，两者均以原点 (0, 0) 为中心。它们内接面积的商与 \(\pi\) 成正比，因为
  \[
  Q = \frac{A(D)}{A(S)} = \frac{\pi \cdot r^2}{l^2} = \frac{\pi}{4}.
  \]

  因此，可以通过在 S 中均匀绘制 n 个随机样本时落入 D 的点数比例来确定 \(\pi\) 的合理近似值。在极限 \(n \rightarrow \infty\) 下，我们重构内接面积 A(D) 和 A(S)（参见图 9.20）。使用 MPI 实现所述的蒙特卡洛算法，其中每个进程绘制 \(\frac{n}{\text{n\_processes}}\) 个样本。

- 2. Allreduce 是一个 MPI 集体通信操作，它执行归约并将结果额外广播到所有进程。实现一个函数，仅使用进程环中的 send 和 recv 例程来达到相同效果，如图 9.4 所示。具体来说，针对操作 MPI_SUM 和数据类型 MPI_INT 设计归约，作用于长度为 n 的数组，符合调用：MPI::COMM_WORLD.Allreduce(myA, n, MPI::INT, MPI::SUM)。

- 3. 复数 c = x + i \cdot y \in C（其中 x, y \in R）属于曼德尔布罗特集，当且仅当递归定义的复数序列 z_{n+1} = z_n^2 + c（初始条件 z_0 = 0）收敛，即 lim_{n->\infty} z_n 存在（一个有限值）。无需证明，可以表明每个平方半径 |c|^2 = x^2 + y^2 > 4 的复数 c 都会生成一个发散序列。因此我们

![](img/060e94bd0995d0022741c9074160fafb_358_0.png)

图 9.21 曼德尔布罗特集（黑色区域），每轴采样 1920 个点。

通过固定迭代次数后半径 |c| 小于 2 的所有复数 c 的集合来近似曼德尔布罗特集。它可以表示为一幅 2D 图像，其中 x 和 y 坐标分别表示复数的实部和虚部（参见图 9.21）。实现一个 MPI 程序，计算定义域 [-2, 1] × [-1.5, 1.5] 上曼德尔布罗特集的近似值，输入为每轴的样本数。

  - a. 使用静态分布分发像素（每个进程分配相同数量的像素）。
  - b. 测量程序的可扩展性。静态分布有哪些缺点？
  - c. 使用主从方式提高可扩展性。提示：在主进程中使用 Recv() MPI::ANY_SOURCE。

- 4. 标准集体通信例程是阻塞的。然而，其中一些也有非阻塞对应物，例如非阻塞广播：

  ```
  MPI::Request Ibcast(void *buffer, int count,
  MPI::Datatype & type, int root);
  ```

  类似于 Isend() 和 Irecv()，它们可以与 Wait() 和 Test() 结合使用。通过重叠计算和通信来提高第 9.8 节中介绍的 SUMMA 算法的性能。在进程执行第 k 次迭代的部分矩阵乘积之前，启动下一次迭代 k + 1 所需块的广播。提示：使用 MPI 的 C 接口中的 MPI_Ibcast()。

- 5. 如第 9.1 节所述，许多现代计算集群由多个节点组成，每个节点提供多个 CPU 核心。使用 MPI 进行节点间通信和 OpenMP 进行共享内存计算的混合实现通常比纯 MPI 方法获得更好的性能。

![](img/060e94bd0995d0022741c9074160fafb_359_0.png)

图 9.22 泊松方程求解示例。第一个面板说明了两个带正电的氢原子和一个带负电的氧原子在每个两个水分子（灰色剪影）中的分布 $f$。第二个面板描绘了相应的电势 $\phi$。最后一个面板提供了嵌入 3D 空间中的 $\phi$ 图，以便更好地可视化。

开发一个混合 OpenMP/MPI SUMMA 实现，其中每个进程使用 $n$ 个线程来并行化部分矩阵乘积。

- 6. 由于 GPU 越来越流行，HPC 中出现了一种趋势，即将支持 CUDA 的加速器连接到现代集群的计算节点。这些集群也称为异构平台。开发一个混合 CUDA/MPI SUMMA 实现，其中部分矩阵乘积使用 cuBLAS 库或手写 CUDA 内核并行执行。提示：许多 MPI 实现可以配置为 CUDA 感知。或者，您可以交错 CUDA 特定的内存拷贝和 MPI 提供的集体通信。

- 7. 设 $\Delta\phi(p) = f(p)$ 为带有非齐次项 $f(p) \neq 0$ 的泊松方程，类似于关于雅各比迭代的章节（参见图 9.22）。

  - a. 推导图像矩阵数据的相应更新规则：

    ```
    data[i, j] $\longleftarrow$ \frac{data[i + 1, j] + data[i - 1, j]}{4} + \frac{data[i, j + 1] + data[i, j - 1] - rho[i, j]}{4}
    ```

    其中 rho 是与 data 形状相同的 $f$ 的离散版本。

  - b. 设计一个 MPI 算法，将矩阵数据分布在二维瓦片网格上。利用派生数据类型在相邻块之间高效通信列。

  - c. 比较采用一维瓦片分布的算法与您新颖的二维分区在合理进程数下的运行时间。您能否用理论思想支持您的实验测量？

- 8. Smith-Waterman 算法用于生物信息学中对长度为 $m$ 和 $n$ 的一对蛋白质或核苷酸序列 [16] 进行比对（成对序列比对）。该算法包含两个主要步骤：

  - 松弛步骤：松弛二维评分矩阵表。给出了一个顺序参考代码如下：

    ```
    1 int n, m; // specified by the user
    2
    3 // char arrays of length n and n
    4 char *seq0 = readSeq0(m);
    5 char * seq1 = readSeq1(n);
    6
    7 // the relaxation table
    8 int * table = new int[(n+1)*(n+1)];
    9
    10 // initialization of borders with zeros
    11 for (int i = 0; i < n+1; ++) {
    12 table[i*(n+1)] = 0;
    13 for (int j = 1; j < n+1; j++)
    14 table[j] = 0;
    15
    16 // start the relaxation
    17 for (int i = 1; i < n+1; ++) {
    18
    19 // get i-1 th symbol in sequence 0
    20 char symB0 = seq0[i-1];
    21
    22 for (int j = 1; j < n+1; j++) {
    23 // get j-1 th symbol in sequence 1
    24 char symB1 = seq1[j-1];
    25
    26 // get diagonal upper and left entry
    27 int diag = table[(i-1)*(n+1)+j-1];
    28 int above = table[(i-1)*(n+1)+j];
    29 int left = table[i*(n+1)+j-1];
    30
    31 // here we use a simplified scoring scheme
    32 int score = (symB0 == symB1) ? 1 : -1;
    33
    34 // determine the best predecessor
    35 int contribution = score + max(diag,
    36 max(above, left));
    37
    38 // update the cell: values cannot be negative
    39 table[i*(n+1)+j] = max(contribution, 0);
    40 }
    41 }
    42
    43 // proceed with finding the greatest score value in table
    44 // ...
    45
    46 // free resource
    47 // ...
    ```

    列表 9.25：Smith–Waterman 参考代码。

  - 回溯：确定最优（可能非唯一）的比对路径

    松弛步骤在计算上比回溯步骤（O(max(n, m))）更具挑战性（O(m · n)）。因此我们专注于松弛的并行化。编写一个 MPI 程序，对两个给定序列的评分表进行松弛。该程序将分布表的列，使每个进程负责计算一列块的值。为简单起见，假设序列长度是进程数的倍数。

    优化 MPI 代码的一些提示：

    - 请注意，进程 p 需要进程 p − 1 的最后一列的值。如果进程 p 等待进程 p − 1 完成其整列的计算，计算将被串行化。应不惜一切代价避免这种情况。因此，在列片段完成松弛后立即以片段形式发送列。
    - 建议使用派生数据类型。
    - 使用非阻塞例程发送列，以重叠计算和通信。

- 9. Cannon's 算法 [11] 是 SUMMA 的替代方案，用于在进程间不复制数据的情况下进行矩阵乘法。它基于移动部分块。使用 MPI 实现该算法。在实现中使用行和列的通信子。

  - a. 查找并理解顺序算法。
  - b. 使用 MPI 设计 Cannon's 算法的高效实现。提示：使用与 SUMMA 中相同的通信子和派生数据类型。

- 10. k-Means 是一种流行的数据挖掘算法，用于将 d 维中的 n 个实值数据点 x 分组为 k 个簇。假设点存储在形状为 n x d 的数据矩阵 D 中。通常应用 Lloyd 算法来确定目标函数的近似解：

  ```
  min_{[C_i]} \sum_{l=0}^{k-1} \sum_{x \in C_i} (x - m_l)^2 \quad \text{with} \quad m_l = \frac{1}{|C_i|} \sum_{x \in C_i} x
  ```

  其中 l 枚举簇 C_l，m_l 表示通过对每个簇内数据点进行普通平均得到的中心。该算法可以分为两个步骤，直到收敛（即簇不再变化）之前反复交错进行。

  - 分配步骤：对于每个数据点 x，我们计算相应的簇索引 l = argmin_i(x - m_l)^2，即，在欧氏距离下通过暴力枚举所有簇索引 0 <= l < k 来确定离 x 最近的簇中心。这可以在 O(n) 时间内完成。
  - 更新步骤：在为每个数据点 x 计算相应的簇索引 l（即 x \in C_l）后，我们通过普通平均在线性时间内更新簇中心 m_l。

  总之，如果 \tau 是 Lloyd 算法的迭代次数，则其总体时间复杂度为 O(\tau \cdot n)。不幸的是，k-Means 只能用于分离球形簇，因为使用的



![](img/060e94bd0995d0022741c9074160fafb_362_0.png)

图 9.23 对两个数据集进行聚类，每个数据集包含两个簇，每个簇有 100 个数据点。k-Means 在球形高斯分布上能计算出正确结果（左上），但无法预测非线性可分圆上的簇（左下）。然而，核 k-Means（右侧图表）使用径向基函数核矩阵 K(x, y) = exp(-0.5 * (x - y)^2) 在两个数据集上都能预测出正确的簇。圆可以在更高维特征空间中解开（只需将内圆移出 x-y 平面）。

欧氏距离度量（参见图 9.23）。可以使用所描述算法的核化变体来克服这一缺点。假设我们可以通过某个函数 phi 将数据点 x 映射到 phi(x)，进入高维（可能是无限维）空间，那么簇可能可以由平面分离。核 k-Means 的关键思想是在特征空间而非数据域中应用 k-Means。将特征映射和中心点的方程代入目标函数

```
min_{C_i} sum_{k=0}^{k-1} sum_{x in C_k} (phi(x) - 1/|C_i| sum_{y in C_i} phi(y))^2
= min_{C_i} sum_{k=0}^{k-1} sum_{x in C_k} (phi(x)^2 - 2/|C_i| sum_{y in C_i} phi(x) * phi(y) + 1/|C_i|^2 sum_{y,z in C_i} phi(y) * phi(z))
```

整个表达式可以完全用特征空间中的标量积 K(x, y) := phi(x) * phi(y) 来重写。令人惊讶的是，如果有人提供一个有效的（对称且正定）核矩阵 K，形状为 n x n，我们甚至不需要知道特征映射 phi。4

4. 注意，选择 phi(x) = x, K(x, y) = x * y 是传统 k-Means 的特例。

- a. 分析核 k-Means 的时间和内存需求。
- b. 如果有人提供一个函数来即时计算 K 的条目，例如 K(x, y) = exp(-(x - y)^2)，你能降低内存占用吗？使用 MPI 中的多个进程实现此想法。
- c. 核矩阵 K 可能非常大，具体取决于点的数量 n。为分布式内存架构设计一个通信模式，以便高效计算簇分配。在 MPI 中编写一个高效实现，通过将 K 分布到多个计算节点来实现最小数据冗余。注意，你只知道 K，phi 未知。

## REFERENCES

- [1] Tejaswi Agarawal, Michela Becchi, 针对 CPU-GPU 集群的混合 MPI-CUDA 基准测试套件设计，载于：第 25 届并行架构与编译技术国际会议（PACT’ 14）论文集，埃德蒙顿，加拿大，2014.
- [2] Ahmed BuHnaib, Mohamedin Siddal, Jalal Al-Jalali, 使用 Intel MPI 基准测试（IMB）评估 Infiniband Nehalem Linux 集群上的 MPI 实现，载于：春季仿真多会议（SpringSim’ 10）论文集，奥兰多，佛罗里达州，美国，2010.
- [3] Martin J. Choberka, David W. Walker, 多核集群上 MPI/OpenMP 应用的性能分析，计算科学国际期刊 1 (5) (2010) 168–174.
- [4] IBM Platform Computing, IBM Platform MPI 主页，http://www-03.ibm.com/systems/platformcomputing/products/mpi/（访问日期：08/20/2015）.
- [5] Anthony Danalis 等，用于通信-计算重叠的并行代码转换，载于：ACM/IEEE 超级计算会议（SC’05）论文集，西雅图，华盛顿州，美国，2005.
- [6] Hikmet Durasi 等，高阶栅格计算的多级并行化框架，载于：第 15 届 Euro-Par 会议（Euro-Par’09）论文集，代尔夫特，荷兰，2009.
- [7] 消息传递接口论坛，MPI：消息传递接口标准，报告，田纳西大学，诺克斯维尔，田纳西州，1994. http://www.mpi-forum.org/docs/mpi-101/mpi.txt（访问日期：08/20/2015）.
- [8] 消息传递接口论坛，MPI：消息传递接口标准版本 3.1，报告，田纳西大学，诺克斯维尔，田纳西州，2015 年 6 月. http://www.mpi-forum.org/docs/mpi-3.1/mpi31-report.pdf（访问日期：08/20/2015）.
- [9] Robert A. van de Geijn, Jerrell Watts, SUMMA：可扩展通用矩阵乘法算法，并发与计算：实践与经验 9 (4) (1997) 255–274.
- [10] Haojing Jia 等，在多核并行系统上使用 MPI 和 OpenMP 进行高性能计算，并行计算 37 (7) (2011) 362–376.
- [11] H. T. Kung, Robert Shelton, 并行矩阵乘法的广义 Cannon 算法，载于：第 11 届超级计算国际会议，ICS ’97，维也纳，奥地利，1997.
- [12] G. Lu, T. Abdelrahman, 工作站网络多处理器上的计算-通信重叠，载于：并行与分布处理技术与应用国际会议（PDPTA ’98）论文集，拉斯维加斯，内华达州，美国，1998.
- [13] Yongchao Liu, Bertil Schmidt, Douglas L. Maskell, DecGPU：使用 CUDA 和 MPI 在大规模并行图形处理单元上进行分布式错误校正，BMC 生物信息学 12 (85) (2011).
- [14] Amith R. Mamidala 等，现代多核集群上的 MPI 集体操作：性能优化和通信开销，载于：第 8 届集群计算与网格国际研讨会（CCGRID’08）论文集，里昂，法国，2008.
- [15] PVM 项目成员，并行虚拟机（PVM）主页，http://www.csm.ornl.gov/pvm/（访问日期：08/20/2015）.
- [16] Saul B. Needleman, Christian D. Wunsch, 一种适用于搜索两种蛋白质氨基酸序列相似性的通用方法，分子生物学杂志 48 (3) (1970) 443–453.
- [17] 惠普，HP ProLiant 系统的 MPI，https://h20392.www2.hp.com/portal/swdepot/displayProductInfo.do?productNumber=MPSW（访问日期：08/20/2015）.
- [18] Jonathan Peruso, Srinivasan Parthasarathy, 调整 GPU 以加速基于栅格的计算内核，用于大规模天气模型的开发，载于：国际联合会议论文集，计算。第 17 届 ACM SIGPLAN 并行编程原理与实践研讨会（PPoPP’12），新奥尔良，路易斯安那州，美国，2012.
- [19] MPICH 团队，MPICH 主页，https://www.mpich.org/（访问日期：08/20/2015）.
- [20] OpenMPI 团队，Open MPI：开源高性能计算主页。http://www.open-mpi.org/（访问日期：08/20/2015）.
- [21] Rajeev Thakura, William Gropp, 用于评估多线程 MPI 通信性能的测试套件，并行计算 35 (12) (2009) 608–617.
- [22] Bibo Tu 等，多核集群上 MPI 集体操作的性能分析与优化，超级计算机期刊 60 (1) (2012) 141–162.
- [23] Intel，开发者专区，Intel MPI 库主页。https://software.intel.com/en-us/intel-mpi-library/（访问日期：06/20/2015）.

## 10 统一并行 C++

## 10

### 摘要

虽然 MPI 通常用于分布式内存系统上的并行编程，但分区全局地址空间（PGAS）方法正在为编程现代多核 CPU 集群而受到关注。它们具有混合内存抽象特性：分布式内存被视为在节点之间分区的共享内存，以简化编程。在本章中，您将了解统一并行 C++（UPC++），这是一个基于库的 C++ 扩展，结合了 PGAS 和面向对象范式的优势。
本章包含的示例将帮助您了解 PGAS 语言的主要特性，以及它们如何简化为集群和超级计算机编程并行源代码的任务。特别是，我们研究了涉及内存亲和性、私有化、远程内存访问、异步复制和锁的 UPC++ 示例。

### 关键词

分区全局地址空间，PGAS，分布式内存，集群计算，统一并行 C++，UPC++，内存亲和性，远程内存，共享数组，指针私有化，单向通信

### 目录

- 10.1 PGAS 和 UPC++ 简介 .................................................... 365
- 10.2 基本概念（Hello World） ............................................................ 368
- 10.3 内存亲和性和私有化（向量更新） ................................ 368
- 10.4 全局指针和集体操作（字母计数） .................................... 375
- 10.5 锁（图像直方图） ............................................................ 382
- 10.6 远程函数调用（曼德布罗特集） ...................................... 387
- 10.7 附加练习 ........................................................................ 394
- 参考文献 ............................................................................................ 397

### 10.1 PGAS 和 UPC++ 简介

如前一章所述，为了在混合共享和分布式内存的现代架构上提高性能，多种应用倾向于采用混合 MPI+OpenMP 方法。开发此类混合并行代码可能具有挑战性，因为程序员必须了解两种方法的特性和性能问题。一种替代方法是提高


使用 PGAS 范式是实现现代集群和超级计算机可编程性（而不牺牲性能和可移植性）的方法。PGAS 是一种并行编程模型，结合了您在前面章节中了解过的传统消息传递和共享内存模型的优势。PGAS 语言向程序员暴露一个全局共享地址空间，该空间在进程之间逻辑划分，因此每个进程都与共享内存的一部分相关联或具有亲和性。PGAS 语言明确暴露内存访问时间的非均匀性：对本地数据（即特定处理器具有亲和性的地址空间部分）的操作远快于对远程数据（即处理器没有亲和性的任何共享地址空间部分）的操作。这种方法的一些吸引人的特点是：

- 全局共享地址空间有助于并行程序的开发，允许所有进程直接读写远程数据，并避免消息传递范式中容易出错的数据移动 [9,5]。
- 对共享内存的访问允许开发高效的单向通信，其性能可优于传统的双向通信，因为一个进程可以直接读写远程内存，而无需远程核心上进程的显式配合 [1,7]。
- 与共享内存范式相比，通过考虑数据亲和性可以提高代码性能，因为通常访问远程数据的开销远大于访问本地数据的开销。
- PGAS 语言提供了一种可用于整个系统的编程模型，而不必依赖于必须结合使用的两种不同编程模型（如混合 OpenMP+MPI 方案）。因此，PGAS 语言旨在使用统一的编程模型提供与混合方法相同的性能。

PGAS 语言的示例包括统一并行 C（UPC）[14,13]、协同数组 Fortran（CAF，包含在 Fortran 98 规范中）[4]、Titanium [10]、Chapel [2]、X10 [15] 和 Fortress [8]。UPC++ [16] 是一种基于 UPC 的无编译器方法，它使用 C++ 模板和运行时库来提供 PGAS 功能（参见图 10.1）。由于它是一个 C++ 库，我们只需要一个 C++ 编译器来简化安装过程（无需专用编译器）。此外，这种无编译器的理念有助于在不同平台之间获得更好的可移植性、与其他并行语言扩展更灵活的互操作性，以及显著节省开发和维护成本（可编程性）。

UPC++ 的执行模型是 SPMD，每个独立执行单元称为线程，可以实现为 OS 进程或 Pthread。UPC++ 线程的数量在程序执行期间固定不变。在 UPC++（以及通常所有 PGAS 方法）中，存在一个所有线程都可访问的全局地址空间（参见图 10.2）。该空间在所有线程之间逻辑划分。每个线程都与内存的一个片段相关联或呈现 *亲和性*。当将此内存模型转换为实际的分布式内存系统时，UPC++ 运行时保证内存驻留在与具有亲和性的线程相同的节点上，因此我们知道对这部分内存的访问速度相对较快。使用没有亲和性的地址进行访问可能需要额外的通信，因此耗时更长。

![](img/060e94bd0995d0022741c9074160fafb_367_0.png)

**图 10.1**
UPC++ 软件栈。

![](img/060e94bd0995d0022741c9074160fafb_367_1.png)

**图 10.2**
PGAS 语言中内存模型的抽象。

撰写本书时，UPC++ 是一个新颖的库，其安装和执行机制取决于系统的硬件和软件。我们建议遵循 UPC++ 社区的指南以获取最新信息 [12]。

关于如何设置 UPC++ 代码的基本思想在第 10.2 节中介绍。我们继续在第 10.3 节中描述如何高效地使用全局分区内存，其中使用共享数组和指针私有化的概念来开发并行向量更新例程。第 10.4 节介绍了用于高效管理内存模型的其他功能，例如全局指针和集体操作，作为并行统计文本中字母出现次数的代码的一部分。第 10.5 节介绍了 UPC++ 锁，并将其用于并行图像直方图。最后，第 10.6 节使用远程函数调用来加速曼德尔布罗特集的绘制。

### 10.2 基本概念（Hello World）

```
#include <upcxx.hpp>

int main (int argc, char *argv[]){
  // Initialize UPC++
  upcxx::init(argc, argv);

  // Get the number of threads
  int numUpcxx=upcxx::rankn();

  // Get the ID of the thread
  int myId=upcxx::myrank();

  // Every thread prints Hello
  std::cout << "Thread " << myId << " of " << numUpcxx << ": Hello, world!" << std::endl;

  // Terminate UPC++
  upcxx::finalize();
  return 0;
}
```

清单 10.1：UPC++ Hello World。

如本书惯例，您将从 *你好，世界* 的相应版本开始学习 UPC++ 编程，如清单 10.1 所示。这个简单的代码与 MPI 变体类似（参见第 9.1 节），只是用这个新库的特定语法替换了例程。首先，必须包含头文件 `upcxx.h`，以便可以使用 UPCXX 例程。在 `main()` 函数中，`upcxx::init()` 例程会派生线程，这些线程可以一直使用，直到通过 `upcxx::finalize()` 将其合并。

与该代码的 MPI 变体相比的一个概念区别是，UPC++ 不使用通信器。因此，通过 `upcxx::myrank()` 和 `upcxx::rank()` 获得的标识符和线程总数始终与执行中的线程总数相关。清单 10.1 的可能输出为：

- 线程 3/4：Hello, world!
- 线程 1/4：Hello, world!
- 线程 0/4：Hello, world!
- 线程 2/4：Hello, world!

### 10.3 内存亲和性与私有化（向量更新）

既然我们知道如何创建第一个 UPC++ 程序，让我们继续展示如何在线程之间分布数据和任务。首先，我们介绍本地和远程的概念。根据图 10.2 所示的抽象，共享全局地址空间在线程之间逻辑划分。我们将线程 *i* 的 *远程内存* 定义为与线程 i 没有亲和性的子空间。此外，线程 i 的本地内存定义为与其具有亲和性的子空间。请注意，与 MPI 不同，本地不等于私有，即任何线程都可以直接读取其他线程本地内存中的数据，而无需显式调用通信例程。全局地址空间是 UPC++ 创建的逻辑抽象，但它不直接对应任何特定的并行硬件。同一个 UPC++ 程序可以在不同的并行架构上运行（无论是共享内存还是分布式内存系统）。运行时只是将全局地址空间的不同部分映射到底层硬件内存。例如，在共享内存系统上工作时，全局内存将在线程之间对称划分。在这种情况下，访问远程内存和本地内存的性能相似，因为所有数据都存储在同一内存模块上。相比之下，当 UPC++ 程序在分布式内存系统上执行时，每个节点都有自己的内存模块，逻辑全局空间汇集了整个系统的内存，每个分区对应每个节点的内存模块。在这种情况下，本地内存映射到执行线程的节点的模块上（因此，共享内存访问可能需要从其他节点传输数据，速度会显著变慢，因为它们需要网络通信。但是，这种通信不会影响 UPC++ 的可编程性，因为它们直接由运行时系统执行，并且复杂性对程序员是隐藏的。

```
#include <upcxx.h>
int main (int argc, char *argv[]){
  // Initialize UPC++
  upcxx::init(argc, &argv);
  // Private C++ array
  float p[3];
  // Shared UPC++ arrays
  upcxx::shared_array<float, 3> a(18);
  upcxx::shared_array<float, 3> b(18);
  float *privc = (float *) &upcxx::myrank()[1];
  // Terminate UPC++
  upcxx::finalize();
  return 0;
}
```

清单 10.2：UPC++ 中的数组定义。

清单 10.2 说明了在 UPC++ 全局地址空间中分配内存的不同方式。首先，在第 8 行声明一个传统的 C++ 数组 p，这将在不同子空间中创建该数组的私有副本。如图 10.3 所示，数据在内存的不同部分中复制（每个线程一份副本）。每个线程都有指向其数组开头的自己的指针，线程只能访问分配在具有亲和性的部分中的内存。我们也可以使用 C++ 动态内存分配方法获得相同的结果（例如，使用 new[] 函数）。但是，我们知道并行工作通常需要在线程之间分布数据，而不是复制数据。UPC++ 共享数组是表示分布数据的有用结构。创建共享数组时，必须指定数据类型和块因子（即每个块的长度），如同 C++


![](img/060e94bd0995d0022741c9074160fafb_370_0.png)

## 图 10.3 UPC++ 中数组的不同示例。

template parameters. For instance, array a has 18 elements, divided into three contiguous elements per block. The first three elements are allocated in the part of the global memory with affinity to Thread 0; the fourth, fifth, and sixth elements in the part with affinity to Thread 1, and so on. The assignment is round-robin, i.e., after allocating one block in the part with affinity to the last thread, the next block is allocated in the portion of memory local to the first thread. The default block factor is one, i.e., pure cyclic distribution of data, as used in array c in Line 12. Note that when working with shared arrays no data is replicated and all threads can use the same pointer to access the same array.

Thanks to shared arrays we can easily work with distributed data as we only need to know the global pointer. On the contrary, in MPI we need to know in which private memory the data resides and translate from global to local indices. Furthermore, in UPC++ all threads can directly access any part of the array to implement remote memory accesses. Fig. 10.4 illustrates the UPC++ behavior to access shared arrays. The complexity of remote accesses is hidden to the users, which simplifies the programming task.

Before we study the example for this section, we want to remark that we can also use traditional C++ pointers to access local data allocated in a shared array. An example is the pointer privC in Listing 10.2. Each thread has its own copy of privC accessing different parts of the shared array c. For instance, Thread 0's privC is initialized to c[0], while for Thread 1 it points to c[1]. This private pointer iterates only through the data stored in the part of the global address space with affinity to the thread owner. For instance, the next element pointed by privC in Thread 0 is c[4] (privC[1] == c[4]) instead of c[1] (it has affinity to Thread 1). The mechanism of using traditional C++ pointers to access data of shared arrays is called privatization. We must be careful and not initialize private pointers to parts of global memory without affinity (e.g., privC = c[0] in all threads). Privatization forces us to pay attention to data with affinities and to work with local indices (similarly to MPI), increasing programming complexity. However, as C++ pointers do not need to save information about block factor and memory affinities, pointer arithmetic is simpler and performance usually increases.

![](img/060e94bd0995d0022741c9074160fafb_371_0.png)

## 图 10.4 UPC++ 访问共享数组的行为。

We use vector update (sometimes called AXPY) in this section as the example to show how to exploit global address space to distribute data and workload among threads. This numerical routine receives as input two vectors x and y of length n, as well as a scalar value α, and it updates all the elements i of vector y (0 ≤ i < n) as follows:

```
for (i=0; i<n; i++) y[i] = alpha * x[i] + y[i];
```

As the computation cost of each element i is the same, the workload can be distributed among threads so that each one processes the same number of elements. Even though different types of distribution could be used, it is important to maximize memory affinity. For example, consider a block-cyclic distribution where each block has two elements and the vector length is a multiple of two. Fig. 10.5 illustrates an example with three threads, arrays of length 10, and each thread computing the elements with affinity.

As previously mentioned, UPC++ shared arrays are useful structures to represent distributed data, as blocks are allocated into different memory parts. Listing 10.3 shows the initialization of the shared arrays used for the AXPY routine. This code starts with the initialization of the UPC++ environment (Line 6), the extraction of the number of threads and the id (Lines 7 and 8), and the parameter checking (Lines 10 to 35). The two shared arrays are created in Lines 38 and 39 by specifying that blocks have two floats (in the template) and the total size of the array (in parenthesis) is n, previously received as parameter. In the loop between Lines 47 and 52 each thread initializes the elements with affinity within the arrays.

![](img/060e94bd0995d0022741c9074160fafb_372_0.png)

## 图 10.5

Abstraction of a block-cyclic workload distribution with block factor 2 when AXPY is executed with three threads and the vector length is 10.

```
#include <upcxx.h>
#include <Timer.h>

int main (int argc, char *argv[]){
// Initialize UPC++
upcxx::init(argc, &argv);
int n = upcxx::rank();
int myid = upcxx::myrank();

if(argc < 3){
// Only the first process prints the output message
if(!myid)
std::cout << "ERROR: The syntax of the program is
./axpy n alpha" << std::endl;
exit(1);
}

int n = atoi(argv[1]);
float alpha = atof(argv[2]);

if(n < 1){
// Only the first process prints the output message
if(!myid)
std::cout << "ERROR: 'n' must be higher than 0"
<< std::endl;
exit(1);
}

if(n%2){
// Only the first process prints the output message
if(!myid)
std::cout << "ERROR: The blocks (of size 2) must
be complete" << std::endl;
exit(1);
}

// Declare the shared arrays
upcxx::shared_array<float, 2> x(n);
upcxx::shared_array<float, 2> y(n);

// To measure time
upcxx::timer t;
upcxx::barrier();
t.start();

// Initialize arrays
for(int i=2*myid; i<n; i+=2*numT){
    x[i] = i;
    y[i] = numT;
    x[i+1] = i+1;
    y[i+1] = numT;
}
}
```

## 清单 10.3: AXPY 向量的初始化。

This code also introduces the UPC++ class to measure time: timer. It is included in the file timer.h and provides the methods start(), stop() and reset() to control the timer, as well as methods to output the measured time in different units (from seconds to nanoseconds). In order to correctly measure performance we need to synchronize all threads before starting the timer (Line 44). This is done in Line 43 by barrier(), a simple UPC++ collective. More UPC++ collectives will be presented in the next section.

Once the vectors are initialized, the computation of the AXPY routine itself shown in Listing 10.4 is straightforward. Threads do not need to calculate their local indices as they can directly traverse the whole shared vector with a simple for-loop (Line 54). Each thread starts discarding those elements with affinity to previous threads and pointing to the first element with affinity (2 *myid). In each iteration it calculates the values for two elements and then proceeds to the next block that belongs to it by jumping over the blocks of the other threads (stride 2 * numT). The program finishes by stopping the timer (Line 60) after the corresponding barrier and with one thread writing the output into a file and printing

```
// Compute AXPY with block factor 2
for(int i=2*myid; i<n; i+=2*numT){
    y[i] += alpha*x[i];
    y[i+1] += alpha*x[i+1];
}

upcxx::barrier();
t.stop();

if(myid){
    std::cout << " Time with " << numT << " processes: "
              << t.secs() << " seconds" << std::endl;
}
printOutput(n, y);
```

## 清单 10.4: AXPY 的数值计算。

Note that all memory accesses during the iterations of the loop (Lines 55 and 56) are performed to local memory or memory with affinity. This is beneficial in terms of performance as we can guarantee

![](img/060e94bd0995d0022741c9074160fafb_374_0.png)

## 图 10.6 AXPY 在三个线程上执行且向量长度为 10 时，低效工作负载分布的抽象。数组的块因子为 2，而工作负载使用纯循环方法（块因子 1）进行分布。远程访问在椭圆中突出显示。

that threads are mapped to cores with direct access to these memory addresses. Nevertheless, the variation of the main loop presented in Listing 10.5 is completely valid although it requires several remote accesses. In this case the workload among threads (Line 54) follows a pure cyclic distribution (block factor 1), which is different from the data distribution of the shared array (block factor 2). Although the vector y written into the output file (function printOutput() ) is the same in Listings 10.4 and 10.5, the latter will be slower because threads might require network communication to access these remote data. Fig. 10.6 illustrates the problem of using different distributions for data and workload, where three of the ten calculations require two remote accesses. As an example, we have executed these two versions in a cluster with InfiniBand network using only two nodes and one UPC++ thread per node and the second version is almost two times slower.

```
```cpp
// Compute AXPY with block factor 1
for(int i=myid; i<n; i+=numT){
  y[i] += alpha*x[i];
}

upcxx::barrier();
t.stop();
if(!myid){
  std::cout << " Time with " << numT << " processes: "
            << t.secs() << " seconds" << std::endl;
  printOutput(n, y);
}
```
```

## 清单 10.5: 使用多次远程访问的 AXPY 数值计算。

Listing 10.6 shows a similar computation but using private pointers to access the memory fragment with affinity. As the shared arrays are declared with block factor 2, the private pointers initially point at position 2 * myid, i.e., the first element with affinity (see Lines 54 and 55). Then each thread only has to consecutively access all the elements within its local memory with the loop of Line 58. Private pointers will never access addresses without affinity. Additionally, performance increases thanks to the lower complexity of C++ traditional pointers compared to shared arrays. In fact, in the previously mentioned scenario with two nodes and one thread per node the code with privatization (Listing 10.6) is five times faster than the original AXPY version (Listing 10.4).





```cpp
// Private pointers
float *privx = (float *) &(myId*2);
float *privy = (float *) &myId[2];

// Compute AXPY with private pointers
for(int i=0; i<myBlocks2; i++){
privx[i] = alpha*privx[i];
}

upcxx::barrier();
t.stop();
if(myId == 0)
std::cout << "Time with " << numT << " processes: "
<< t.secs() << " seconds" << std::endl;
printOutput(n, y);
}
```

### 清单 10.6: 使用私有化进行 AXPY 的数值计算.

### 10.4 全局指针与集体操作（字母计数）

在上一节中，我们了解到 shared_array 结构是在全局地址空间内分布数据的一种简便方法。然而，关于块因子有两个重要限制：它必须对所有块相同，并且必须在编译时已知。假设我们希望以纯块方式分布一个数组（即，每个线程只有一个连续元素块），并且数组大小 n 通过参数指定。此类数组的块因子应为 n/num_threads。然而，由于这不是编译时已知的常量，我们无法将其用作 shared_array 结构的模板参数。

如何在 UPC++ 中使用动态块因子分布数据？可以通过全局指针（global_ptr 结构）实现。这些指针可以分配和访问全局地址空间中任何部分的内存。因此，我们可以为分布数组的每个块使用一个全局指针。每个全局指针可以通过独立调用方法 allocate(int rank, size_t bytes) 来动态分配内存（rank 是与存储数据的内存子空间具有亲和性的线程，bytes 是分配大小），因此每个块可以有不同的大小，并且该大小可以在运行时指定。请注意，UPC++ 例程 allocate() 允许远程内存分配（即，一个线程可以分配与任何其他线程具有亲和性的内存）。在其他 PGAS 语言（如 UPC）中这是不可能的。一旦内存不再使用，我们应该调用函数 deallocate() 来释放它。

我们通过一个 UPC++ 程序来说明如何使用全局指针创建分布数组，该程序统计文本中字母出现的次数。我们以纯块方式分布文本，即块大小相等且每个线程一个块。每个线程统计其对应文本片段中字母的出现次数。将部分计数相加以计算最终结果。要查找的字母和文本长度作为命令行参数指定。为简单起见，我们假设文本长度必须是线程数的倍数。输入文本通过辅助函数 readText() 从文件中读取。

```cpp
#include <upcxx.h>

int main (int argc, char *argv[]){
    // Initialize UPC++
    upcxx::init(argc, &argv);

    int numT = upcxx::rank();
    int myId = upcxx::myrank();

    if(argc < 3){
    // Only the first thread prints the output message
    if(!MYTHREAD)
    std::cout << "ERROR: The syntax of is ./letter l n"
    << std::endl;
    exit(1);
    }

    char l = argv[1];
    int n = atoi(argv[2]);

    if(n < 0){
    // Only the first thread prints the output message
    if(!myId)
    std::cout << "ERROR: 'n' must be higher than 0" << std::endl;
    exit(1);
    }

    if(!numT){
    // Only the first thread prints the output message
    if(!myId)
    std::cout << "ERROR: 'n' must be a multiple of the number of
    threads" << std::endl;
    exit(1);
    }

    // Create the array of global pointers
    upcxx::shared_array<upcxx::global_ptr<char>> p(numT);

    // Each thread allocates the memory of its subspace
    int blockFactor = n/numT;
    p[myId] = upcxx::allocate(myId, blockFactor*sizeof(char));

    // Thread 0 must wait until all threads have allocated memory
    upcxx::barrier();

    // Thread 0 reads the text and copies the fragments
    if(!myId){
    char *text = new char[n];
    readText(n, text);
    }
    for(int i=0; i<numT; i++)
upcxx::copy<char>(&text[blockFactor * i], p[i], blockFactor);
delete text;
}
// Threads must wait until Thread 0 has copied all the fragments
upcxx::barrier();
```

### 清单 10.7: 并行字母计数的结构初始化。

检查参数后，我们声明将帮助表示分布文本的结构。首先，在第 37 行中声明一个全局指针的共享数组 p。由于输入文本将使用每个线程一个块的方式分布，因此我们需要 numT 个全局指针（每个块一个）。由于未为 p 结构指定特定的块因子，指针在全局地址空间的各个部分之间循环分布。每个线程使用映射到具有亲和性内存的指针（p[myId]）在其子空间中动态分配内存。这在第 41 行中之前描述的 allocate() 函数中完成。

一旦所有线程在其本地内存中分配了块，线程 0 将使用全局指针复制输入的相应片段。第 44 行中的 barrier() 是必要的，以确保在块用作复制目标之前已全部分配。然后，由线程 0 读取输入（为简单起见，我们未包含 readText() 函数的代码），并将文本部分复制到相应的内存块中。对于每个块，我们决定不使用 for 循环直接逐个赋值元素，因为当内存模块位于集群的不同节点时，这可能导致多条小消息拥塞网络。相反，我们使用函数 copy<T>(T *src, T *dst, size_t count) 一次从 src 复制 count 个 T 类型元素的完整块到 dst（参见第 52 行）。每个块执行一次复制。另一次 barrier() 调用（第 58 行）保证输入文本已分布。然后每个线程统计其分配片段中字母出现的次数。

```cpp
// Privatize the pointer
int myNumOcc = 0;
char *myText = (char *) p[myId];
// Check whether it is really local
if(p[myId].is_local())
std::cout << "Thread " << myId << " not accessing local memory"
<< std::endl;
// Find the local occurrences
for(int i=0; i<blockFactor; i++)
if(myText[i] == l)
myNumOcc++;
// Put the local occurrences accessible to all threads
upcxx::shared_array<int> occs(numT);
occs[myId] = myNumOcc;
// All threads must have put accessible the local occurrences
upcxx::barrier();
if(!myId){
    int numOcc = myNumOcc;
    for(int i=1; i<numOcc; i++)
        numOcc += occs[i];
    std::cout << "Letter " << l << " found " << numOcc
              << " in the text " << std::endl;
}
// Deallocate the local memory
upcxx::deallocate(p[myId]);
// Terminate UPC++
upcxx::finalize();
return 0;
}
```

### 清单 10.8: 并行字母计数的主计算。

每个线程执行的计算如清单 10.8 所示。我们使用上一节解释的私有化方法来提高性能。每个线程仅使用标准 C++ 指针 myText 访问存储在其本地内存中的文本片段。请注意，我们必须显式指示强制转换以将全局指针转换为标准指针，如第 61 行所示。我们知道传统 C++ 指针仅访问本地内存，因此在第 69 行至第 71 行的循环中不需要考虑数据亲和性。

我们使用每个线程一个整数的共享数组（参见第 74 行）来保存所有线程的部分结果。一旦某个线程完成其本地计数，它就会将其部分结果放入位置 myId，该位置始终在本地内存中，因为该数组的块因子为 1（纯循环分布）。第 78 行的 barrier() 保证所有线程已完成工作且所有部分结果均已写入，因此线程 0 可以添加所有部分结果（第 82–83 行的循环）并打印字母计数。程序以内存释放（第 90 行）和 UPC++ 终结（第 93 行）结束。

清单 10.8 介绍了全局指针提供的一种对 UPC++ 程序员特别感兴趣的附加方法。具体来说，第 64 行中出现的方法 .local() 指示全局指针的地址是否对线程是本地的。它可以用于保证仅执行本地访问。

此版本的并行字母计数程序使用 copy() 方法进行阻塞式批量复制。尽管如此，我们也可以使用非阻塞复制，允许 CPU 在网络完成远程复制时继续工作。这样可以重叠计算和数据复制以减少总运行时间。非阻塞数据复制方法的语法如下：

- upcxx::async_copy<T> (T *src, T *dst, size_t count,
  upcxx::event e);

其中 src 和 dst 分别是指向源地址和目标地址的指针（类型为 T）。count 指定要复制的元素数量，最后一个参数是指向类型为 event 的结构的指针。





由 UPC++ 提供，用于同步先前事件的计算，例如非阻塞数据副本或异步函数（我们将在第 10.6 节中学习）。该结构提供两种同步方法：

- wait() 阻止线程执行，直到事件完成。
- test() 如果任务已完成则返回 1，如果仍在处理中则返回 0。它等效于方法 async_curry()。

我们将在并行字母计数中使用非阻塞副本和事件，以优化文本在全局地址空间不同部分之间的分布。线程 0 不会一次性读取输入文本，而是会逐片段读取。此外，它会将当前片段的复制与从输入文件读取下一个片段重叠起来。为此使用 async_copy() 和 event 的方法在清单 10.9 的第 49–62 行中所示。由于最后一个片段的复制与任何后续读取都不重叠，因此它使用阻塞 copy() 执行（参见第 65 行）。

```cpp
int main(int argc, char *argv[]){
// Initialize UPC++
upcxx::init(argc, &argv);

int numT = upcxx::ranks();
int myid = upcxx::myrank();

if(argc < 3){
// Only the first process prints the output message
if(!myid)
std::cout << "ERROR: The syntax of is ./letter l n"
<< std::endl;
exit(1);
}

char l = argv[1];
int n = atoi(argv[2]);

if(n < 0){
// Only the first process prints the output message
if(!myid)
std::cout << "ERROR: 'n' must be higher than 0" << std::endl;
exit(1);
}

if(n%numT){
// Only the first process prints the output message
if(!myid)
std::cout << "ERROR: 'n' must multiple of the number of
processes" << std::endl;
exit(1);
}

// Create the array of global pointers
upcxx::shared_array<upcxx::global_ptr<char>> p(numT);
// Each thread allocates the memory of its subspace
int blockFactor = n/numT;
p[myid] = upcxx::allocate(myid, blockFactor*sizeof(char));
// Thread 0 reads the text and copies the fragments
if(!myid){
    char *text = new char[blockFactor];
    char *text2 = new char[blockFactor];
    upcxx::event e;
    readText(blockFactor, text);
    for(int i=0; i<numT-1; i++){
        upcxx::async_copy<char>(
            {text, p[i], blockFactor, &e});
    }
    // Overlap the copy with reading the next fragment
    // We cannot use text for the next fragment before it is sent
    readText(blockFactor, text2);
    char *aux = text;
    text = text2;
    text2 = aux;
    // The previous copy must have finished to reuse its buffer
    e.wait();
}
// The last copy does not overlap
upcxx::copy<char>(text, p[numT-1], blockFactor);
delete[] text;
delete[] text2;
}
// Threads must wait until Thread 0 has copied all the fragments
upcxx::barrier();
```

清单 10.9: 带有非阻塞数据副本的并行字母计数的结构初始化。

一旦数据分布得到优化，我们现在将专注于最终结果的求和。与其强迫线程 0 遍历共享数组（涉及 numT – 1 次远程访问），不如使用 UPC++ 提供的集体例程。如第 9.5 节已学，集体例程是实现涉及所有线程的常见数据复制模式的例程。集体例程的主要优点是可用性更高（因为我们不需要自己实现这些模式）和性能改进（因为提供的实现通常很高效，尤其是针对特定架构优化时 [6,11]）。可用的 UPC++ 集体例程如下：

- barrier(): 所有线程阻塞执行，直到所有线程都到达代码中的该点。
- bcast(void *src, void *dst, size_t nbytes, uint32_t root). 存储在根线程的 src 中的大小为 nbytes 的数据将复制到所有线程中 dst 指向的内存地址。
- gather(void *src, void *dst, size_t nbytes, uint32_t root). 每个线程中 src 处的大小为 nbytes 的数据将汇总到根线程的 dst 所寻址的空间中。
- allgather(void *src, void *dst, size_t nbytes). 与 gather() 相同，但输出将复制到所有线程。
- alltoall(void *src, void *dst, size_t nbytes). 所有线程中 src 处的 nbytes 数据将分散到所有线程中，输出将写入 dst 指向的内存。
- reduce<T>(T *src, T *dst, size_t count, uint32_t root, upcxx_op_t op, upcxx_datatype_t dt) 对所有线程中 src 处的 count 个类型为 dt 的元素执行操作 op。输出将写入根线程的 dst 所指向的内存中。可用的 UPC++ 操作和数据类型在 upcxx_types.h 中指定。

清单 10.10 的第 89 行展示了如何使用 reduce() 集体例程，以便线程 0 可以获取文本中字母的总出现次数。

```cpp
// Privatize the pointer
int myNumCcc = 0;
char *mytext = (char *)(upcxx::global_ptr<char>) p[myid];

// Check whether it is really local
if((upcxx::global_ptr<char>) p[myid]).is_local())
std::cout << "Thread " << myid << " not accessing local memory"
<< std::endl;

// Find the local occurrences
for(int i=0; i<blockFactor; i++)
if(mytext[i] == l)
myNumCcc++;

// Reduce number of occurrences
int numCcc;
upcxx::reduce(&myNumCcc, &numCcc, 1, 0, UPCXX_SUM, UPCXX_INT);

if(myid)
std::cout << "Letter " << l << " found " << numCcc
<< " in the text " << std::endl;

// Deallocate the local memory
upcxx::deallocate<char>(p[myid]);

// Terminate UPC++
upcxx::finalize();
return 0;
}
```

清单 10.10: 使用归约集体例程获取最终结果的并行字母计数中的主计算。

![](img/060e94bd0995d0022741c9074160fafb_382_0.png)

图 10.7 使用三个线程按行分布图像块的示例。

### 10.5 锁（图像直方图统计）

在 UPC++ 中，同步对全局内存的访问非常重要，以避免竞争条件（即，两个线程同时修改同一元素）。我们已解释 barrier() 和 event 作为同步线程计算的基本 UPC++ 功能。但是，我们如何确保只有一个线程在读取/写入某些变量？UPC++ 从 OpenMP 继承了一种机制：shared_lock。shared_lock 是一个包含一位的结构，该位确定其当前状态，即它是正在使用（锁定）还是未使用（未锁定），以及一个整数以指示在锁定时的线程持有者。当一个线程获取锁时，在锁释放之前，没有其他线程可以进入随后的代码部分。因此，UPC++ 保证临界区一次只能由一个线程执行。特别是，UPC++ shared_lock 提供了以下用于同步的方法：

- void lock(). 发出请求的线程尝试获取锁。如果锁是打开的，线程获取它并成为新所有者。否则，线程等待直到锁可用。
- void unlock(). 发出请求的线程释放锁并使其可供其他线程使用。
- int trylock(). 线程尝试获取锁但不等待直到它可用。成功时返回 1，否则返回 0。
- int is_locked() 如果线程是持有者则返回 1，否则返回 0，但不尝试获取锁。

我们将使用基于 UPC++ 的图像直方图统计作为锁有用的并行应用示例。该程序读取灰度图像（0 到 255 范围内的整数的二维矩阵）并统计图像中每个灰度级的像素数量。直方图统计常用于图像处理应用程序。我们的程序通过命令行接收图像的尺寸作为输入，并采用如图 10.7 所示的按行块分布。为简单起见，我们假设行数是线程数的倍数。

除了读取输入和打印输出的函数（为简单起见未显示）之外，整个程序列于清单 10.11 中。它首先声明稍后将使用的 shared_lock（第 3 行），初始化 UPC++（第 7 行），检查通过命令行获得的参数



（第 12 行到第 45 行）并将输入图像分发到各个线程中（第 47 行到第 85 行）。数据分发通过非阻塞拷贝执行，如前一节中针对优化后的并行字母计数代码所述。

```
1 #include <upcxx.h>
2
3 upcxx::shared_lock l;
4
5 int main (int argc, char *argv[]){
6 // Initialize UPC++
7 upcxx::init(argc, argv);
8
9 int numT = upcxx::ranks();
10 int myId = upcxx::myrank();
11
12 if(argc < 3){
13 // Only the first thread prints the output message
14 if(myId==0)
15 std::cout << "ERROR: The syntax of the program is
16 ./histo rows cols" << std::endl;
17 exit(1);
18 }
19
20 int rows = atoi(argv[1]);
21 int cols = atoi(argv[2]);
22
23 if(rows < 0){
24 // Only the first thread prints the output message
25 if(myId)
26 std::cout << "ERROR: 'rows' must be higher than 0"
27 << std::endl;
28 exit(1);
29 }
30
31 if(cols < 0){
32 // Only the first thread prints the output message
33 if(myId)
34 std::cout << "ERROR: 'cols' must be higher than 0"
35 << std::endl;
36 exit(1);
37 }
38
39 if(rows%numT){
40 // Only the first thread prints the output message
41 if(myId)
42 std::cout << "ERROR: 'n' must multiple of the number
43 of threads" << std::endl;
44 exit(1);
45 }
46
47 // Create the array of global pointers
48 upcxx::shared_array<upcxx::global_ptr<int> > p(numT);
49 // Each thread allocates the memory of its subspace
50
51 int blockRows = rows/numT;
52 p[myId] = upcxx::allocate(myId, blockRows*cols*sizeof(int));
53
54 // Thread 0 reads the image and copies the fragments
55 if(!myId){
56 block = new int[blockRows*cols];
57 int *block2 = new int[blockRows*cols];
58 upcxx::event e;
59
60 readImage(blockRows, cols, block);
61
62 for(int i=0; i<numT-1; i++){
63 upcxx::async_copy(&block[0], p[i], blockRows*cols, &e);
64 // Overlap the copy with reading the next fragment
65 // We cannot use "block" for the next fragment because
66 // it has not been sent yet
67
68 readImage(blockRows, cols, block2);
69
70 // The previous copy must have finished to reuse its buffer
71 e.wait();
72 int aux = block;
73 block = block2;
74 block2 = aux;
75 }
76
77 // The last copy does not overlap
78 upcxx::copy(&block[0], p[numT-1], blockRows*cols);
79
80 delete block;
81 delete block2;
82 }
83
84 // Threads must wait until Thread 0 has copied the fragments
85 upcxx::barrier();
86
87 // Privatize the pointer
88 int *myImage = (int *) p[myId];
89
90 // Check whether it is really local
91 if(!p[myId].is_local())
92 std::cout << "Thread " << myId << " not accessing"
93 std::cout << "local memory" << std::endl;
94
95 // Declare the histogram
96 upcxx::shared_array<int> histogram(256);
97 for(int i=myId; i<256; i+=numT)
98 histogram[i] = 0;
99
100 // Threads must wait until the histogram has been initialized
101 upcxx::barrier();
102
103 // Examine the local image
104 for(int i=0; i<blockRows*cols; i++){
105 // Close the lock to access the shared array
106 l.lock();
107
108 histogram[myImage[i]] = histogram[myImage[i]]+1;
109
110 // Open the lock again
111 l.unlock();
112 }
113
114 // All threads must have finished their local computation
115 upcxx::barrier();
116
117 if(!myId){
118 printHistogram(histogram);
119 // Deallocate the local memory
120 // Deallocate the local memory
121 upcxx::deallocate<int>(p[myId]);
122 // Terminate UPC++
123 upcxx::finalize();
124 return 0;
125 }
126 }
```

### 列表 10.11：并行 UPC++ 直方图统计。

真正的并行直方图统计从第 87 行开始，通过私有化分布式图像，使每个线程都使用标准 C++ 指针 myImage 来访问输入的局部片段。在第 91 行使用 is_local() 方法检查内存是否真正为本地内存后，存储直方图的 256 元素共享数组在第 96 行声明，并在第 97 行和第 98 行的循环中初始化为 0。遍历部分图像以进行直方图统计的循环位于第 104 行到第 112 行之间。每个线程检查自己的像素，每次找到对应的像素值时就递增相应的直方图索引。然而，问题在于，两个线程可能在本地找到相同的像素值，并尝试同时递增直方图的同一个元素，这会产生竞态条件。因此，其中一个操作的结果可能会丢失。因此，使用锁 l 来保护直方图的更新，在变量更新前后分别调用 lock() 和 unlock() 方法。

第 101 行的 barrier() 是必要的，以确保在开始更新直方图值之前，直方图已完全初始化为 0。在此示例中，我们对直方图数组使用循环数组（即块因子为 1）。由于访问取决于图像的值，不存在能保证对任何图像都获得更高比例本地访问的块因子。

此实现存在一个简单但严重的问题。只有一个锁，所有线程都必须使用它，即使两个线程正在尝试更新直方图中的不同条目，尽管这两个操作本可以并行执行。为解决此问题并实现更高的并行度，我们可以使用与直方图条目数量相同数量的锁。这样，每个直方图条目都单独受到控制。

列表 10.12 显示了优化程序的修改部分（初始化、参数检查和数据分发与列表 10.11 类似）。我们还应声明一个所有线程都可访问的共享锁数组，如下所示：

- upcxx::shared_array<upcxx::shared_lock> locks;

```
// Initialize the locks
locks.init(256);
for(int i=myId; i<256; i+=numT)
    new (locks[i].raw_ptr()) upcxx::shared_lock(myId);
// Threads must wait until all locks and
// histogram have been initialized
upcxx::barrier();
// Examine the local image
for(int i=0; i<blockRows*cols; i++){
    // Close the lock to access the shared array
    locks[myImage[i]].lock();
    histogram[myImage[i]] = histogram[myImage[i]]+1;
    // Open the lock again
    locks[myImage[i]].unlock();
}
// All threads must have finished their local computation
upcxx::barrier();
if(!myId)
    printHistogram(histogram);
// Deallocate the local memory
upcxx::deallocate<int>(p[myId]);
// Terminate UPC++
upcxx::finalize();
return 0;
```

### 列表 10.12：使用多个锁的并行 UPC++ 直方图统计。

因此，每个线程仅在另一个线程同时访问同一直方图槽时才会在第 111 行阻塞。

我们还使用此代码来展示如何动态分配共享数组。到目前为止，我们始终在编译时指定元素数量来使用共享数组（例如，参见列表 10.11 的第 96 行）。但是，我们也可以仅声明它，并在必要时使用 init() 方法分配内存（参见第 101 行）。此外，如果共享数组的数据类型是指针，我们可以使用 raw_pointer() 方法获取 UPC++ shared_array 结构体后面的标准 C++ 数组，然后动态分配指针，如第 103 行对 shared_lock 指针所做的那样。

### 10.6 远程函数调用（曼德尔布罗特集）

本章研究的另一项重要 UPC++ 特性是使用 async() 宏进行远程函数调用。与其他 PGAS 语言（如 UPC）相比，这是一项新功能。UPC++ 中的异步运行时任务为以可独立执行的方式封装远程矩阵元素的批量更新提供了强大的策略。UPC++ 允许应用程序程序员显式指定批量数据移动和自定义更新逻辑，然后将后者卸载到目标上执行（确保一致性保证、最大化数据局部性、利用已知优化等）。用户可以使用以下语法启动异步远程函数调用：

- future<T> f = async(place)(function, args...)

其中 place 指定将使用参数 args 调用 function 的线程。UPC++ async() 调用可选择返回一个 future 对象，以后可通过 future.get() 检索远程函数调用的返回值。

此外，UPC++ 提供了一种指定任务之间动态依赖关系的机制：使用已介绍的 event 类进行事件驱动执行（参见第 10.4 节）。用户可以将 async() 操作注册到事件中，以便在任务完成后发出信号。一个事件可以由一个或多个 async() 操作发出信号，并用作启动后续 async 操作的前提条件。我们现在来看一些示例：

- async(place, event *e)(task1, args...)
- async_after(place, event *after)(task2, args...)

在第一种情况下，task1 将在任务池推进（使用 advance() 方法）后立即启动，我们可以使用事件 e 的 wait() 和 test() 方法（参见第 10.4 节）来控制任务是否完成。在第二行中，我们指定 task2 必须在与事件 after 关联的先前任务完成后启动。

本节研究曼德尔布罗特集的并行计算。已知，某个复数 c = x + i·y ∈ C（其中 x, y ∈ R）属于曼德尔布罗特集，当且仅当递归定义的复数序列 z_{n+1} = z_n^2 + c（初始条件 z_0 = 0）收敛，即 lim_{n -> infinity} z_n 存在（是一个有限值）。无需证明，可以表明每个平方半径 |c|^2 = x^2 + y^2 > 4 的复数 c 都会生成一个发散序列。因此，我们可以通过固定迭代次数后半径 |c| 小于 2 的所有复数 c 的集合来近似曼德尔布罗特集。如果将图像的每个像素映射到一个复数（坐标 x 和 y 分别为实部和虚部），我们只需通过迭代公式检查它是否属于该集合，如果属于，则将像素着色为黑色。由于迭代可能永远不会终止，我们限制了迭代次数。列表 10.13 显示了返回某个像素迭代次数的函数。





![](img/060e94bd0995d0022741c9074160fafb_388_0.png)

## 图 10.8 每轴采样 1920 个样点的曼德尔布罗特集（黑色区域）

(i, j) in an image of size rows x cols using maxIter as maximum number of iterations. It returns 0 if the pixel does belong to the set. Fig. 10.8 shows an example.

```
int mandel(int i, int j, int rows, int cols, int maxIter){
    float zReal = 0.0, zImag = 0.0, cReal, cImag, temp, lengthsq;

    cReal = -2.0 + 4.0 * i / cols;
    cImag = -1.0 + 2.0 * j / rows;
    int k = 0;

    do { // Iterate for pixel color
        temp = zReal * zReal - zImag * zImag + cReal;
        zImag = 2.0 * zReal * zImag + cImag;
        zReal = temp;
        lengthsq = zReal * zReal + zImag * zImag;
        k++;
    } while (lengthsq < 4.0 && k < maxIter);

    if (k == maxIter)
        return 0;

    return k;
}
```

## 清单 10.13：获取像素曼德尔布罗特值的函数

我们介绍的用 UPC++ 实现这些集合并行绘制的第一种方法很简单：仅按行以纯块分布方式将图像像素静态地划分给各线程（第一个 \(\frac{rows}{num\_threads}\) 行由线程 0 计算，接下来的 \(\frac{rows}{num\_threads}\) 行块由线程 1 计算，以此类推）。如清单 10.14 所示。我们从开头到第 53 行开始进行常见的初始化和参数检查。请注意，与本书惯例一样，为简单起见，我们要求行数是线程数的倍数。

```
#include <upcxx.h>
int main(int argc, char *argv[]){
    // Initialize UPC++
    upcxx::init(argc, &argv);

    int numT = upcxx::ranks();
    int myid = upcxx::myrank();
    if (argc < 4) {
        // Only the first process prints the output message
        if (!myid) {
            std::cout << "ERROR: The syntax of the program is ./mandel rows cols maxIter" << std::endl;
            exit(1);
        }
    }

    int rows = atoi(argv[1]);
    int cols = atoi(argv[2]);
    int maxIter = atoi(argv[3]);
    if (rows < 0) {
        // Only the first process prints the output message
        if (!myid) {
            std::cout << "ERROR: 'rows' must be higher than 0" << std::endl;
            exit(1);
        }
    }
    if (cols < 0) {
        // Only the first process prints the output message
        if (!myid) {
            std::cout << "ERROR: 'cols' must be higher than 0" << std::endl;
            exit(1);
        }
    }
    if (maxIter < 0) {
        // Only the first process prints the output message
        if (!myid) {
            std::cout << "ERROR: 'maxIter' must be higher than 0" << std::endl;
            exit(1);
        }
    }
    if (rows % numT) {
        // Only the first process prints the output message
        if (!myid) {
            std::cout << "ERROR: 'rows' must multiple of the number of processes" << std::endl;
            exit(1);
        }
    }
    // Output array
    int blockRows = rows / numT;
    int myImage[blockRows][cols];
    upcxx::shared<upcxx::global_ptr<int>> outImage;
    // Only the owner allocates the array to gather the output
    if (!myid) {
        outImage.put(upcxx::allocate(0, rows * cols * sizeof(int)));
    }
    // To guarantee that memory is allocated
    upcxx::barrier();
    // Mandel computation of the block of rows
    for (int i = 0; i < blockRows; i++)
        for (int j = 0; j < cols; j++)
            myImage[i][j] = mandel(i + myid * blockRows, j, rows, cols, maxIter);
    // Copy the partial result
    upcxx::copy<int>(myImage, (upcxx::global_ptr<int>) &outImage.get()[myid * blockRows * cols], blockRows * cols);
    // All threads must have finished their local computation
    upcxx::barrier();
    if (!myid) {
        printMandel((int *) outImage.get(), rows, cols);
        // Deallocate the local memory
        upcxx::deallocate<int>(outImage.get());
    }
    // Terminate UPC++
    upcxx::finalize();
    return 0;
}
```

## 清单 10.14：按行块分布并行生成曼德尔布罗特集

下一步是创建一个结构，让线程可以保存每个像素的结果。我们不再使用 shared_array，而是展示如何将整个图像分配在仅一个线程（本例中为线程 0）的子空间中，并使其对所有线程可见。我们已经知道，全局指针可用于在所需子空间中动态分配内存。但是，如果我们直接在代码中声明 outImage，将会创建此全局指针的不同实例。当线程 0 在第 62 行分配内存时，只有该线程的实例会指向新分配的空间。可以通过将此指针声明为共享变量（shared_var）来解决此问题，如第 58 行所示。所有线程共享此变量的唯一实例，一个线程所做的修改对其他线程可见。使用 get() 和 put() 方法读写共享变量的值。必须考虑到需要同步对此共享变量的访问，以避免竞争条件。此代码在第 66 行使用 barrier() 来解决此问题，以确保在其他线程想要向 outImage 写入之前，内存已被分配。

在第 69 到 72 行之间，每个线程计算其关联像素的迭代次数，并最初将结果保存在局部数组 myImage 中。然后，每个线程使用一个忙碌的 copy() 方法将部分图像复制到 outImage 的相应位置。一旦所有线程都复制了其部分结果（第 80 行的 barrier()），线程 0 打印输出（第 83 行）并释放其子空间中先前为 outImage 分配的内存（第 85 行）。

在这种方法中，所有线程分析相同数量的行。由于行的计算成本各不相同，这可能导致工作负载不平衡。查看清单 10.13 的函数，我们可以看到，属于曼德尔布罗特集的点必须重复执行 maxIter 次。否则，只需要进行查找收敛水平的迭代。存在这样的场景：一个线程分析的属于曼德尔布罗特集的点比其他线程多，因此其工作负载会更低。这会导致平行资源利用率降低，因为有些线程完成计算（处于空闲状态），而其他线程仍在工作。

我们使用主从方法解决此问题，其中线程 0（主线程）将工作分配给其他线程（从线程）。它最初给每个从线程分配一行。一旦从线程完成计算，主线程会给它分配另一行，直到整个集合都被计算完毕。清单 10.15 显示了曼德尔布罗特集并行计算的主从变体。代码的开头与前一版本相似（初始化和参数检查）。主要区别在于，我们需要创建一个分析一行的函数，该函数将通过 async() 从主线程在从线程中远程调用。此函数为 mandelRow（第 9–23 行）。在该函数中使用的数组和变量必须在 main() 函数之外全局声明。一方面，outImage 的声明与前一版本相同。另一方面，我们在第 7 行创建一个共享数组 busyTh 以标识哪个线程正忙。一旦某个线程完成分配给它的行的计算，它会指示自己处于空闲状态（第 22 行）。

```
#include <upcxx.h>
// Output array
upcxx::shared_var<upcxx::global_ptr<int>> outImage;
// Array to know the busy threads
upcxx::shared_array<bool> busyTh;
void mandelRow(int iterRow, int th, int rows, int cols,
            int maxIter){
    int rowRes[cols];

    for (int j = 0; j < cols; j++) {
        rowRes[j] = mandel(iterRow, j, rows, cols, maxIter);
    }

    // Copy the partial result
    upcxx::copy<int>(rowRes, (upcxx::global_ptr<int>) &outImage.get()[iterRow * cols], cols);

    busyTh[th] = false;
}

int main(int argc, char *argv[]){
    // Initialize UPC++
    upcxx::init(argc, &argv);

    int numT = upcxx::ranks();
    int myId = upcxx::myrank();

    if (numT == 1) {
        std::cout << "ERROR: More than 1 thread is required for this master-slave approach" << std::endl;
        exit(1);
    }

    if (argc < 4) {
        // Only the first process prints the output message
        if (!myId) {
            std::cout << "ERROR: The syntax of the program is ./mandel rows cols maxIter" << std::endl;
            exit(1);
        }
    }

    int rows = atoi(argv[1]);
    int cols = atoi(argv[2]);
    int maxIter = atoi(argv[3]);

    if (rows < 0) {
        // Only the first process prints the output message
        if (!myId) {
            std::cout << "ERROR: 'rows' must be higher than 0" << std::endl;
            exit(1);
        }
    }

    if (cols < 0) {
        // Only the first process prints the output message
        if (!myId) {
            std::cout << "ERROR: 'cols' must be higher than 0" << std::endl;
            exit(1);
        }
    }
    if (maxIter < 0) {



```
69 if(myid)
70   std::cout << "ERROR: 'maxIter' must be higher than 0"
71   << std::endl;
72   exit(1);
73 }
74
75 if(rows%numT){  // Only the first process prints the output message
76   if(myid)
77     std::cout << "ERROR: 'n' must multiple of the number of"
78                << " processes" << std::endl;
79   exit(1);
80 }
81
82 // Initialize the lazy array
83 // All elements with affinity to Thread 0
84 busyTh.init(numT);
85 busyTh[myid] = false;
86
87 // To guarantee that busyTh is initialized
88 upcxx::barrier();
89
90 // Thread 0 is the master
91 if(!myid){
92   outImage.put(upcxx::allocate(0, rows*cols*sizeof(int)));
93   int nextTh = 1;
94
95   // While there are more rows
96   for(int i=0; i<rows; i++){
97     // Check whether any thread has finished
98     while(busyTh[nextTh])
99       nextTh++;
100     if(nextTh == numT){
101       nextTh = 1;
102     }
103


104
105     busyTh[nextTh] = true;
106
107     upcxx::async(nextTh)(mandelRow, i, nextTh, rows, cols,
108                        maxIter);
109     upcxx::advance();
110   }
111

112   // Wait for the last row of each thread
113 upcxx::async_wait();
114

115   printMandel(outImage.get(), rows, cols);
116   // Deallocate the local memory
117   upcxx::deallocate<int*>(outImage.get());
118 }
119
120 // Terminate UPC++
120

upcxx::finalize();
return 0;
}
```

## 清单 10.15: 使用主从方式并行生成 Mandelbrot 集

主函数从第 83 行开始修改。首先，busyTh 被初始化，指示所有线程均处于空闲状态（第 85 和 86 行），并且线程 0（主线程）为输出图像在其子空间中分配内存（第 93 行）。然后，主线程在从第 97 行开始的循环中分配不同的行。该循环首先检查哪个是第一个空闲的从线程（第 99–104 行）。一旦选定了计算该行的线程，主线程就在 busyTh 数组中将其标记为忙碌（第 105 行），创建远程任务（第 107 行），并在任务池中推进以便任务开始（第 109 行）。最后，当所有任务都执行完毕后，它写入输出（第 115 行）并释放内存（第 117 行）。

### 10.7 附加练习

- 1. 设 A 为维度为 m × n 的矩阵，x 为长度为 n 的向量。使用 UPC++ 并行计算长度为 m 的向量 y，使得 y = A x。结果向量的值必须为：yi = \sum_{j=0}^{n-1} A_{i,j} \times x_j。
  - a. 将矩阵 A 的行和 x 的元素分布到全局内存空间的不同部分中。对 y 应用合适的分布，以尽量减少远程访问。
  - b. 将矩阵 A 的行分布到全局内存的不同部分中，并复制向量 x。对 y 应用合适的分布，以尽量减少远程访问。
  - c. 将矩阵 A 的列分布到全局内存的不同部分中。对向量 x 和 y 都应用合适的分布，以尽量减少远程访问。您可能需要归约操作才能获得良好的性能结果。
- 测量并讨论三个版本的性能。

- 2. 对元素数组进行排序是多种应用中的常见任务。存在多种排序列表的算法，各有优缺点。最广泛使用和研究的算法之一是归并排序，它遵循分治方法，步骤如下：
  - a. 将长度为 n 的未排序列表分为 n/p 个长度为 p 的片段。
  - b. 独立地对各片段进行排序。
  - c. 将片段两两合并，以获得大小为 2 × p 的已排序片段。迭代执行合并，直到获得最终的已排序列表。

图 10.9 展示了一个并行 UPC++ 归并排序算法的示例，该算法将列表的不同片段映射到全局内存的不同部分。某些线程必须对每个片段进行排序，以尽量减少远程内存访问。

![](img/060e94bd0995d0022741c9074160fafb_395_0.png)

- 3. 多种生物信息学算法处理 DNA 读段，即一系列碱基，可具有四种值：腺嘌呤、鸟嘌呤、胞嘧啶和胸腺嘧啶。这些值通常分别用字母“A”、“C”、“G”和“T”表示。开发一个并行 UPC++ 算法，统计 DNA 序列中每种碱基出现的次数。您的代码可以基于第 10.4 节中介绍的并行字母计数。您应该只对整个输入序列进行一次迭代（单遍算法）。

- 4. DNA 到 RNA 的转录是指将 DNA 序列翻译成 RNA，以便从细胞核到细胞质创建蛋白质。RNA 序列与 DNA 序列长度相同，但具有以下转换：A 到 U；C 到 G；G 到 C；以及 T 到 A。开发一个 UPC++ 程序，其中每个线程读取非常长的 DNA 序列的一个片段，并且它们协作将序列翻译成相应的 RNA 序列。每个线程仅处理其读取的片段。

- 5. N-皇后问题是计算机科学中的一个经典问题，因其有趣的计算行为、深度优先搜索和回溯，以及其处理时间以非多项式（NP）速率增长的事实而闻名。因此，随着问题规模的增长，执行时间以更加戏剧性的速度增长。基于国际象棋游戏，问题描述有众多变体。我们要求您开发一个并行 UPC++ 程序，旨在找到在 N × N 棋盘上放置 N 个皇后的所有解，使得没有任何皇后能够捕获另一个。由于皇后是最灵活的棋子，可以水平、垂直和对角线方向移动，这意味着不能将两个皇后放在同一行、同一列或同一条对角线上。图 10.10 使用 4 × 4 棋盘的简单示例展示了 N-皇后问题中的计算流程。算法首先将第一个皇后放在第一行的第一列，然后沿同一行、同一列或同一条对角线遮盖所有方框。然后我们尝试将第二个皇后放在第二行的第一个空位上。放置第二个皇后后，很明显棋盘上无法再放置更多皇后；因此，这条路径被放弃，我们不得不回溯到第一行第二列放置了皇后的位置。算法继续进行，最终很明显只有两个有效解，即四个皇后都可以安全放置的解。随着问题规模的增加，搜索 N-皇后可以在同一棋盘上共存的所有可能方式所需的迭代次数会急剧增长。幸运的是，N-皇后问题非常适合并行化。这是因为 N-皇后问题是一个树搜索问题，其中子树彼此独立，因此可以分布到多个线程中。开发一个并行 UPC++ 程序，为任意棋盘尺寸（通过命令行指示）解决 N-皇后问题。将第一行的元素分布到 UPC++ 线程中，使得每个线程针对第一行已放置皇后且列已分配的情况执行顺序问题。您应该表示当前状态中存在的约束（灰色

![](img/060e94bd0995d0022741c9074160fafb_396_0.png)

图 10.10 4 × 4 棋盘上 N-皇后问题顺序解的示例。黑色圆圈代表皇后。白色和灰色方块分别代表新皇后的合法和非法位置。前进运动由实线箭头表示，而回溯运动由虚线箭头表示。

方块）存在于当前状态中。您可以使用数据结构以二进制格式表示它们（0 表示合法位置，1 表示非法位置）。

- 6. 开发一个 UPC++ 程序，模拟称为 *就餐哲学家* [3] 的经典问题，其中每个线程代表一位哲学家。图 10.11 说明了该问题的情况。若干哲学家坐在餐桌旁，吃短餐并思考，两人之间有一把叉子。但是，每位哲学家需要两把叉子才能进食。每位哲学家思考一段随机时间，直到饥饿，然后尝试拿起两把叉子，一把来自左侧，一把来自右侧，以开始进餐。如果成功，他或她开始进食。如果没有拿到任何叉子，他或她继续尝试。如果只拿到一把叉子，他或她将其放回。当所有哲学家都进食了特定次数时（此次数可通过命令行指定），程序结束。

- 7. 当前的下一代测序技术经常生成重复或近重复的读段，这些读段（取决于应用场景）不提供任何有趣的生物学信息，但会增加下游分析的内存需求和计算时间。





![](img/060e94bd0995d0022741c9074160fafb_397_0.png)

### 图 10.11
四个线程的哲学家问题示意图。

- a. 实现一个 UPC++ 并行程序，它将接收一组 DNA 序列（由字母 A、C、G、T 组成的字符串）作为输入，并提供同一组序列但删除重复序列。

- b. 扩展上述代码以丢弃近似重复序列。它将通过命令行接收允许的错配数量。如果两个序列中不同的 DNA 碱基（即字符串字符）的数量小于或等于允许的错配数量，则认为这两个序列是近似重复的（因此，必须丢弃其中一个）。

- 8. UPC++ 可以与 CUDA 一起使用，以利用集群中同一节点或不同节点上的多个 GPU。开发一段整合 UPC++ 和 CUDA 的代码，以在多个 GPU 上完成以下矩阵乘法：C = A · B + C，其中 m × k、k × n 和 m × n 分别是矩阵 A、B 和 C 的维度。注意 m、n 和 k 不需要相等。

## REFERENCES

- [1] Christian Bell 等，利用单边通信和重叠优化带宽受限问题，收录于：第 20 届 IEEE 国际并行与分布处理研讨会论文集 (IPDPS’06)，希腊罗得岛，2006。
- [2] Cray Chapel 组，Chapel 并行编程语言，http://chapel.cray.com/ (访问日期：08/20/2016)。
- [3] Edsger W. Dijkstra，顺序进程的层次排序，Acta Informatica 1 (1971) 115–138。
- [4] GCC 开发者，CAF wiki，https://gcc.gnu.org/wiki/CAfortran (访问日期：08/20/2016)。
- [5] Jorge González-Domínguez 等，基于 UPCBLAS 的 Cholesky 和 LU 求解器的设计与性能问题，收录于：第 10 届并行与分布处理应用国际研讨会论文集 (ISPA’ 12)，西班牙莱加内斯，2012。
- [6] Amit R. Manandhar 等，现代多核集群上的 MPI 集体通信：性能优化与通信特性，收录于：第 5 届集群计算与网格国际研讨会论文集 (CCGRID’ 08)，法国里昂，2008。
- [7] Kajesh Nadisuddi 等，分区全局地址空间编程模型的集体通信调优，Parallel Computing 37 (9) (2011) 576–591。
- [8] Khronos 项目，OpenCL 1.2，https://projectkhronos.org/opencl/ (访问日期：08/20/2016)。
- [9] Carlos Teijeiro 等，利用课堂研究评估 UPC 可编程性，收录于：第 3 届分区全局地址空间研讨会论文集 (PGAS’09)，美国弗吉尼亚州阿什本，2009。
- [10] Titanium 开发者，Titanium 项目网页，http://titanium.cs.berkeley.edu/ (访问日期：08/20/2016)。
- [11] Bibo Tu 等，多核集群上 MPI 集体操作的性能分析与优化，超级计算机期刊 60 (1) (2012) 141–162。
- [12] UPC++ 社区，UPC++ wiki，http://bitbucket.org/upcxx/upcxx/wiki/Home (访问日期：08/20/2016)。
- [13] UPC 联盟，UPC 语言与库规范，v1.3 报告，劳伦斯伯克利国家实验室，2013 年 11 月，http://upc.gwu.edu/publications/upc-spec-1.3.pdf (访问日期：09/20/2016)。
- [14] W. Carlson 等，UPC 与语言规范简介，IDA 计算科学中心，1999。
- [15] X10 开发者，X10：大规模高生产力编程，http://x10-lang.org/ (访问日期：08/20/2016)。
- [16] Yili Zheng 等，UPC++：C++ 的 PGAS 扩展，收录于：第 28 届 IEEE 国际并行与分布处理研讨会论文集 (IPDPS'14)，美国亚利桑那州凤凰城，2014。

## Index

### A
- ABA 问题, 146
- 加速器, 216
- 获取, 160
- 获取-释放语义, 160
- 聚集, 39
- Allgather(), 331
- Allreduce(), 331
- Alltoall(), 331
- ALUs, 参见 算术逻辑单元
- 阿姆达尔定律, 31, 32, 43
- AoS, 64
- AoS 到 SoA 的重排, 67, 70
- API, 参见 应用程序编程接口
- 应用程序编程接口, 12, 165, 166
- 算术逻辑单元, 78
- 结构体数组, 64
- 联想缓存, 51
- 关联性, 203, 220
- 异步内存传输, 303
- 异步任务, 90
- 原子计数, 136
- 原子操作, 136, 184, 288
- 原子操作, 135, 136, 146
- AVX, 61, 206
- AVX 寄存器, 62, 207
- AXPY, 371

### B
- 回溯, 163
- 带宽, 40, 49
- 存储体冲突, 277
- 屏障, 327, 373, 377, 391
- 批量归一化, 288
- 偏置向量, 197
- 二进制背包问题, 151, 152
- 二元操作, 202
- 二分查找, 42
- 二叉树, 29
- 二分宽度, 28
  - 高, 28
- 块分布, 97, 189
- 块因子, 369
- 块循环分布, 104, 189
- 阻塞通信, 320, 322, 378
- 分支分叉, 61, 233
- 广播, 327, 343, 353, 354
- 广播方案, 350, 351
- 蝴蝶网络, 42

### C
- 缓存算法, 51
- 缓存一致性, 55
- 缓存命中, 51
- 缓存命中率, 51
- 缓存不一致性, 55, 56
- 缓存行, 55, 102
- 缓存内存, 49, 51
- 缓存未命中, 51
- 缓存未命中率, 49
- 缓存, 39
- 同类相食, 361
- 类别交叉熵, 198
- CelebA 数据集, 234
- 每秒单元更新数, 266
- 分类准确率, 185, 196
- 闭包, 98
- 布料模拟, 221
- 集群, 316
- 合并内存访问, 243, 270
- 粗粒度并行, 273
- 集体通信, 325, 331, 373, 380
- 通信, 3, 13, 39
  - 阻塞, 320, 322
- 通信时间, 7, 8, 37, 340
- 通信, 318, 353
  - 复杂, 548
- 通信循环, 202
- 计算-交换循环, 140, 294
- 编译器指令, 167
- 计算, 3, 48, 50
  - all-laps, 182
  - 重叠, 331
  - 流式, 305
- 计算与通信比, 8, 172
- 计算受限, 50
- 统一计算设备架构, 225, 226
- 计算到全局内存访问, 229, 247
- 并发读独占写, 23
- 条件变量, 116
- 常数度, 28
- 常量内存, 280
- 卷积, 71, 309
- 协作组, 232, 233, 274
- 成本, 2
- 计数排序, 218
- CRCW PRAM, 23
- CREW, 参见 并发读独占写
- CREW PRAM, 23, 41
- 互相关, 309
- CUDA, 参见 统一计算设备架构
- CUDA 网格, 231
- CUDA 内核, 226
- CUDA 流, 302
- CUDA 线程, 227
- CUDA 线程块, 227
- CUDA 感知 MPI, 309
- CUDA 兼容 GPU, 227, 228, 299
- CUDA 支持 GPU, 228
- CUPS, 参见 每秒单元更新数
- 自定义原子函数, 142
- 自定义归约操作符, 202
- 循环分布, 100, 189
  - 静态, 100

### D
- DAG, 参见 有向无环图
- 数据依赖, 215
- 数据传输, 48, 50
- DCLP, 参见 双重检查锁定模式
- De Bruijn 图, 42
- 死锁, 85, 322
- 度, 27
  - 超边的度, 42
- 稠密矩阵向量乘积, 92, 176
- 设备, 227
- 设备掩码, 299
- 设备指针, 236, 254
- 设备同步, 227, 232
- 设备范围屏障, 232
- DFTs, 参见 离散傅里叶变换
- 直径, 27
  - 低, 28
- Difference(), 356
- 有向无环图, 122, 258
- 离散傅里叶变换, 310
- 分布式内存, 10
- 分布式内存架构, 316, 369
- 分布式内存系统, 10
- DMV, 参见 稠密矩阵向量乘积
- 点积, 49
- 双重检查锁定模式, 151
- DP, 参见 动态并行
- DTW, 参见 动态时间规整
- 动态并行, 308
- 动态规划, 283
- 动态调度, 112, 189
- 动态时间规整, 256

### E
- 效率, 2
- 特征脸, 234, 245
- 特征值分解, 244
- 弹性匹配, 219, 256
- EREW, 参见 独占读独占写
- EREW PRAM, 23
- 错误检查, 238
- 欧几里得距离, 180
  - 平方, 108, 109, 180
- 事件, 378, 379, 387
- Exc(), 356
- 独占读独占写, 23

### F
- 伪共享, 57, 101
- 快速傅里叶变换, 43, 309
- 胖树, 30
- FFT, 参见 快速傅里叶变换
- 斐波那契数列, 83
- 细粒度并行, 273
- Flop, 48
- Flynn 分类法, 58
- Foster 方法论, 37
- 频繁项集, 44
- 融合乘加, 64
- Future, 85, 120

### G
- Gather(), 331
- 收集, 337
- 全局地址空间, 369
- 全局内存, 229, 267
- 全局指针, 375, 390
- GPCs, 参见 图形处理集群
- Gpus
  - 现代, 225, 229, 230, 234, 277, 287
  - 单个, 15, 296, 301, 302
- GPU 块, 301
- 梯度下降, 197
- 梯度, 193, 198, 199, 220
- 图, 19, 27, 30, 122, 160, 165, 257, 261, 359
- 图形处理集群, 230
- Green 500, 17
- 组, 356
- 古斯塔夫森定律, 31, 34, 43

### H
- 哈希映射, 162
  - 开放寻址, 162
- Hello World 程序, 226, 317, 318
- 直方图, 18
- 水平归约, 74
- 主机, 227
- 混合系统, 316
- 超立方体, 30, 43
- 超线程网络, 30, 42

### I
- ILP, 参见 指令级并行
- 隐式同步, 172, 240
- Inc(), 356
- 独立线程调度, 309
- 内积, 49, 189
- 输入, 3
- 输入文本, 375
- 指令级并行, 60
- 互连网络, 10, 27
- 插值, 278
- Intersection(), 356
- 内置函数, 62
- 等效效率分析, 37, 43

### J
- 雅各比迭代, 39

### K
- k-Means, 361
- 内核 k-means, 362
- 内核启动, 246, 302
- 背包问题, 152, 217, 283

### L
- Lambda 表达式, 98
- 延迟, 40, 49
- 启动策略, 91
- 惰性求值, 91
- 最近最少使用, 51
- 局限性, 33, 50, 122, 273, 303, 375
- 线性阵列, 28
- 线性回归, 220
- LINPACK, 16
- 负载均衡, 13, 106, 189
- 负载不均衡, 106, 189
- 负载不均衡, 267, 368, 373, 374, 377, 385
- 锁, 382
- 锁展开, 239
- 有损压缩, 253

### M
- 主内存, 50
- 曼德布罗特集, 358, 387
- 映射, 39
- 主节点, 391, 394
- 主线程, 394
- 主从, 391
- 主-工作, 391
- 矩阵链顺序问题, 44
- 矩阵乘法, 50, 62, 189, 216
  - 分块, 72
- 矩阵缩放, 355
- 矩阵转置, 282
- 矩阵向量乘法, 92, 176
- MCOP, 参见 矩阵链顺序问题
- 均值图像, 239
- 均值向量, 236, 237
- 内存亲和性, 366, 368, 373, 375
- 内存分配, 237
- 内存屏障, 161
- 内存受限, 49
- 内存泄漏, 82
- 内存顺序, 160
- 内存持久性, 85
- 内存传输, 237
- 合并, 42
- 网格, 28, 42
- 消息传递接口, 315
- MIMD, 参见 多指令多数据
- MISD, 参见 多指令单数据
- MNIST, 106, 193
- 模型并行, 16





- 幺半群, 204
- MPI, 见 消息传递接口
- 多GPU, 299
- 多指令多数据, 58
- 多指令单数据, 58
- 多线程程序, 78, 80
- 多线程, 78
- 互斥锁, 113, 138, 184

- N
- N皇后问题, 395
- 朴素方法, 193, 198, 273
- 最近邻分类器, 179
- 网络拓扑, 27
- 牛顿迭代, 296
- 非阻塞通信, 323, 339, 378, 379, 383
- NVLink, 228

- O
- 一次性同步, 119
- OpenMP, 165, 166
- 输出, 3
- 超额订阅, 79, 97

- P
- 封装任务, 88
- 并行算法设计, 37
- 并行代码, 151, 178
- 并行效率, 36
- 并行图搜索, 151
- 并行前缀计算, 14, 26
- 并行前缀扫描, 24, 296, 311
- 并行随机访问机器, 22
- 并行归约, 3, 24, 140, 179, 185, 199, 292, 296
- 并行运行时, 8
- 并行性, 12
- 并行化效率, 2
- 分区全局地址空间, 365, 366, 368
- 分区, 13, 38
- PCA, 见 主成分分析
- PE, 见 处理单元
- 性能改进, 16, 17, 47
- 外围组件互连快速通道, 228
- PGAS, 见 分区全局地址空间
- Ping, 118
- Ping-Pong, 319
- 点对点通信, 319, 327
- 指针私有化, 370, 374, 378, 385

- Pong, 118
- 基于位置的动力学, 221
- 预处理指令, 167
- PRAM, 见 并行随机访问机器
- PRAM变体, 23
- 预取, 57
- 前缀和, 43
- 主成分分析, 234
- 私有化, 173
- 处理单元, 3
- Promise, 85, 120

- R
- 竞态条件, 85, 170, 382, 385, 391
- 秩, 318
- 归约, 329, 336, 381
- 冗余初始化, 95
- 寄存器, 229, 234, 267
- 释放, 160
- 远程函数调用, 387
- 远程内存, 368, 374
- 远程内存访问, 356, 369
- 返回值传递, 83
- RHH, 见 罗宾哈希
- 黎曼, 131, 218
- RMA, 见 远程内存访问
- 罗宾哈希, 163

- S
- 安全整数除法, 98, 238
- 可扩展性, 2
  - 强可扩展性, 2
  - 弱可扩展性, 2
- 可扩展通用矩阵乘法算法, 348
- 缩放加速比, 33, 36
- Scatter(), 331
- 散射, 335
- 调度
  - 动态, 116, 122
  - 静态, 301, 302
  - 已调度, 112
- 刮板存储器, 247
- 串行算法, 24, 26
- 串行程序, 93
- 串行参考代码, 325, 360
- SFU, 见 特殊函数单元
- 共享数组, 369, 375, 378, 391
- 共享future, 121
- 共享内存, 11, 247, 267, 271, 316, 369
- 共享变量, 391
- SIMD, 58, 213
- SIMD, 见 单指令多数据
- SIMD通道, 215, 233
- SIMT, 见 单指令多线程
- 同时多线程, 57
- 单指令多数据, 58, 213, 233
- 单指令多线程, 233
- 单指令单数据, 58
- 奇异值分解, 252
- SISD, 见 单指令单数据
- 从节点, 391
- SM, 见 流式多处理器
- SMT, 见 同时多线程
- SoA, 64
- SoA到AoS重排, 67, 70
- Softmax分类, 193
- 稀疏数组压缩, 26
- 稀疏矩阵向量单元, 233
- 加速比, 2
- SPMD, 175, 316, 366
- 静态分布, 106
- 静态调度, 92, 189
- 流式多处理器, 230
- 强缩放, 33
- 结构数组, 64
- SUMMA, 见 可扩展通用矩阵乘法算法
- 求和, 4
- 神威·太湖之光, 16, 17
- 同步, 13
- T, 321
- 目标卸载, 216
- 任务并行, 15, 88, 209
- 团队, 167
- 张量核心, 309
- Tesla, 229
- 纹理内存, 278
- 线程分离, 79

- 线程连接, 79
- 线程池, 122, 147
- 线程生成, 79
- Thrust, 228
- 时间序列, 256
- TOP500, 16
- 环形网络, 29
- 旅行商问题, 112
- 树遍历, 147, 209
- TSP, 见 旅行商问题
- 双向通信, 319, 320
- U
- 统一并行C++, 365, 366
- 统一虚拟内存, 229, 307
- 均匀时间序列, 256
- Union(), 356
- 用户定义流, 302
- UVM, 见 统一虚拟内存
- V
- 变量捕获, 98
- 变量共享, 173
- 可变参数模板, 89
- 向量加法, 170
- 向量通道, 62
- 向量归一化, 65, 282
- 向量单元, 58, 59
- 向量更新, 371
- 向量化, 58, 213
- 冯·诺依曼架构, 48
- 冯·诺依曼瓶颈, 48
- W
- Warp, 228
- Warp内置函数, 288
- 变形路径, 260
- 波前松弛, 273
- 弱缩放, 33
- Z
- Z-归一化, 288

## 并行编程

### 概念与实践

BERTIL SCHMIDT | JORGE GONZÁLEZ-DOMÍNGUEZ
CHRISTIAN HUNDT | MORITZ SCHARB

并行性如今无处不在。大多数现代CPU至少包含两个核心——有些有50个或更多。更大的系统（如服务器节点、集群和超级计算机）中包含多个CPU，可提供更多的并行性。当今计算中并行性的普遍性，使得理解并行系统及如何高效编程成为任何计算机科学家或工程师的必备技能。《并行编程：概念与实践》通过提供全面的并行编程入门来满足这一需求。它通过讨论一般并行性概念，同时教授共享内存和分布式内存架构的实用编程技能，来实现这一目标。作者开源的自动代码评估系统提供了对并行计算资源的便捷访问，使本书特别适合课堂教学。

### 特性

- 基于C++11线程API、开放多处理（OpenMP）、计算统一设备架构（CUDA）、消息传递接口（MPI）和统一并行C++（UPC++），涵盖共享和分布式内存架构的实用并行编程。
- 包含大量可使用自动代码评估工具（System for Automated Code Evaluation，SAUCE）求解的实用并行编程练习。该工具让读者有机会在Web浏览器中编程，并立即获得其程序有效性和正确性的反馈。
- 采用基于示例的教学方法，以增强对关键概念的理解。

### 关于作者

Bertil Schmidt 是德国美因茨约翰内斯·古腾堡大学并行与分布式架构讲席教授（终身正教授）。此前，他曾是新加坡南洋理工大学和新南威尔士大学（UNSW）的教职人员。

Jorge González-Domínguez 是西班牙拉科鲁尼亚大学计算机架构组的助理教授。他广泛从事利用多线程、CUDA、MPI和UPC++方法开发利用高性能计算资源的算法和应用。

Christian Hundt 是德国美因茨约翰内斯·古腾堡大学并行与分布式架构组的博士后研究员。

Moritz Scharb 获得德国达姆施塔特大学计算机科学硕士学位。他目前在德国美因茨约翰内斯·古腾堡大学数据中心担任云工程师。

