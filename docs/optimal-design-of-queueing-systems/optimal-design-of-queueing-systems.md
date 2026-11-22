# 排队系统最优设计





## Preface

What began a long time ago as a comprehensive book on optimization of queueing systems has evolved into two books: this one on optimal design and a subsequent book (still in the works) on optimal control of queueing systems.

In this setting, “design” refers to setting the parameters of a queueing system (such as arrival rates and service rates) before putting it into operation. By contrast, in “control” problems the parameters are control variables in the sense that they can be varied dynamically in response to changes in the state of the system.

The distinction between design and control, admittedly, can be somewhat artificial. But the available material had outgrown the confines of a single book and I decided that this was as good a way as any of making a division.

Why look at design models? In principle, of course, one can always do better by allowing the values of the decision variables to depend on the state of the system, but in practice this is frequently an unattainable goal. For example, in modern communication networks, real-time information about the buffer contents at the various nodes (routers/switches) of the network would, in principle, help us to make good real-time decisions about the routing of messages or packets. But such information is rarely available to a centralized controller in time to make decisions that are useful for the network as a whole. Even if it were available, the combinatorial complexity of the decision problem makes it impossible to solve even approximately in the time available. (The essential difficulty with such systems is that the time scale on which the system state is evolving is comparable to, or shorter than, the time scale on which information can be obtained and calculations of optimal policies can be made.) For these and other reasons, those in the business of analyzing, designing, and operating communication networks have turned their attention more and more to flow control, in which quantities such as arrival (e.g., packet-generation) rates and service (e.g., transmission) rates are computed as time averages over periods during which they may be reasonably expected to be constant (e.g., peak and off-peak hours) and models are used to suggest how these rates can be controlled to achieve certain objectives. Since this sort of decision process involves making decisions about rates (time averages) and not the behavior of individual messages/packets, it falls under the category of what I call a design problem. Indeed, many of the models, techniques, and results discussed in this book were inspired by research on flow and routing control that has been reported in the literature on communication networks.

Of course, flow control is still decision variables can change their values in response to changes in the state of the system, but the states in question are typically at a higher level, involving congestion averages taken over time scales that are much longer than the time scale on which such congestion measures as queue lengths and waiting times are evolving at individual service facilities. For this reason, I believe that flow control belongs under the broad heading of design of queueing systems.

I have chosen to frame the issues in the general setting of a queueing system, rather than specific applications such as communication networks, vehicular traffic flow, supply chains, etc. I believe strongly that this is the most appropriate and effective way to produce applicable research. It is a belief that is consistent with the philosophy of the founders of operations research, who had the foresight to see that it is the underlying structure of a system, not the physical manifestation of that structure, that is important when it comes to building and applying mathematical models.

Unfortunately, recent trends have run counter to this philosophy, as more and more research is done within a particular application discipline and is published in the journals of that discipline, using the jargon of that discipline. The result has been compartmentalization of useful research. Important results are sometimes rediscovered in, say, the communication and computer science communities, which have been well known for decades in, say, the traffic-flow community.

I blame the research funding agencies, in part, for this trend. With all the best intentions of directing funding toward "applications" rather than "theory," they have conditioned researchers to write grant proposals and papers which purport to deal with specific applications. These proposals and papers may begin with a detailed description of a particular application within which congestion occurs, in order to establish the credibility of the authors within the appropriate research community. When the mathematical model is introduced, however, it often turns out to be the M/M/1 queue or some other old, familiar queueing model, disguised by the use of a notation and terminology specific to the discipline in which the application occurs.

Another of my basic philosophies has been to present the various models in a unified notation and terminology and, as much as possible, in a unified analytical framework. In keeping with my belief (expressed above) that queueing theory, rather than any one or several of its applications, provides the appropriate modeling basis for this field, it is natural that I should have adopted the notation and terminology of queueing theory. Providing a unified analytical framework was a more difficult task. In the literature optimal design problems for queueing systems have been solved by a wide variety of analytical techniques, including classical calculus, nonlinear programming, discrete optimization, and sample-path analysis. My desire for unity, together with space constraints, led me to restrict my attention to problems that can be solved for the most part by classical calculus, with some ventures into elementary nonlinear programming to deal with constraints on the design variables. A side benefit of this self-imposed limitation has been that, although the book is mathematically rigorous (I have not shied away from stating results as theorems and giving complete proofs), it should be accessible to anyone with a good undergraduate education in mathematics who is also familiar with elementary queueing theory. The downside is that I have had to omit several interesting areas of queueing design, such as those involving discrete decision variables (e.g., the number of servers) and several interesting and powerful analytical techniques, such as sample-path analysis. (I plan to include many of these topics in my queueing control book, however, since they are relevant also in that context.)

The emphasis in the book is primarily on qualitative rather than quantitative insights. A recurring theme is the comparison between optimal designs resulting from different objectives. An example is the (by-now-classical) result that the individually optimal arrival rate is typically larger than the socially optimal arrival rate.* This is a result of the fact that individual customers, acting in self-interest, neglect to consider the _external effect_ of their decision to enter a service facility: the cost of increased congestion which their decision imposes on other users (see, e.g., Section 1.2.4 of Chapter 1). As a general principle, this concept is well known in welfare economics. Indeed, a major theme of the research on queueing design has been to bring into the language of queueing theory some of the important issues and qualitative results from economics and game theory (the Nash equilibrium being another example). As a consequence this book may seem to many readers more like an economics treatise than an operations research text. This is intentional. I have always felt that students and practitioners would benefit from an infusion of basic economic theory in their education in operations research, especially in queueing theory.

Much of the research reported in this book originated in vehicular traffic-flow theory and some of it pre-dates the introduction of optimization into queueing theory in the 1960s. Modeling traffic flow in road networks has been done mainly in the context of what someone in operations research might call a “minimum-cost multi-commodity flow problem on a network with nonlinear costs”. As such, it may be construed as a subtopic in nonlinear programming. An emphasis in this branch of traffic-flow theory has been on computational techniques and results. Chapters 7 and 8 of this book, which deal with networks of queues, draw heavily on the research on traffic-flow networks (using the language and specific models from queueing theory for the behavior of individual links/facilities) but with an emphasis on qualitative properties of optimal solutions, rather than quantitative computational methods.

Although models for optimal design of queueing systems (using my broad definition) have proliferated in the four decades since the field began, I was surprised at how often I found myself developing new results because I could not find what I wanted in the literature. Perhaps I did not look hard enough. If I missed and/or unintentionally duplicated any relevant research, I ask for-

> * But see Section 7.4.4 of Chapter 7 for a counterexample.





创造它的人们的宽容。关于排队设计的研究激增，加上各个拥有自己的研究社群、专业学会、会议和期刊的不同应用领域的爆炸式增长，使得跟上所有重要研究变得非常困难。我努力过，但可能并未完全做到。

关于本书组织的说明：我尽量减少正文中参考文献的使用，排队理论和优化领域“经典”结果的参考文献除外。关于排队模型和最优设计结果的参考文献通常列在章末注释（章节的最后一部分）中，同时附上书中未涵盖材料的指引。

## 致谢

我要感谢伦敦Chapman Hall和CRC Press的编辑们，感谢他们在我撰写本书多年来的支持与耐心。我特别想感谢Fred Hillier，是他四十多年前将我引入排队系统优化领域。我谨感谢以下机构的同事，他们曾在该机构让我讲授课程或举办研讨会，内容涵盖本书材料：康奈尔大学（尤其是Uma Prabhu）、奥胡斯大学（尤其是Niels Knudsen和Søren Glud Johansen）、北卡罗来纳州立大学（尤其是Salah Elmaghraby）、丹麦技术大学、剑桥大学（尤其是Peter Whittle、Frank Kelly和Richard Weber），以及INRIA Sophia Antipolis（尤其是François Baccelli和Eitan Altman）。UNC-CH统计学与运筹学系的同事（尤其是Vidhyadhar Kulkarni和George Fishman）提供了有益意见，对此我深表感谢。我特别感谢与我合作研究排队系统最优设计的研究生（尤其是Tuell Green和Christopher Rump），以及Yoram Gilboa，他教会我如何使用MATLAB®来制作本书中的图表。最后，我的妻子Carolyn值得特别感谢，她找到了鼓励、耐心以及（在适当的时候）催促的恰当组合，帮助我完成这个项目。

## 设计模型简介

与“经典”排队理论中的描述性模型一样，最优设计模型可根据到达率、服务率、到达间隔时间和服务时间分布以及排队规则等参数进行分类。此外，研究中的排队系统可能是一个包含多个设施和/或多类客户的网络，在这种情况下，还必须指定各类客户在不同设施之间流动的性质。

区分最优设计模型与传统描述性模型的关键在于：某些参数受决策控制，且该决策在明确考虑经济因素的前提下做出，以决策者的偏好为指导原则。因此，设计模型的基本独特组成部分如下：

- 1. 决策变量，
- 2. 收益与成本，以及
- 3. 目标。

决策变量可包括例如各服务设施的到达率、服务率和排队规则。典型的收益和成本包括客户获得服务的奖励、客户等待服务时产生的等待成本，以及设施提供服务的成本。这些收益和成本可汇总到目标函数中，目标函数量化了隐含的权衡。例如，提高服务率会减少客户等待时间（从而降低等待成本），但会增加服务成本。目标函数的性质还取决于时间范围（有限或无限）、是否存在折现，以及决策者的身份（例如，设施操作员、单个客户或所有客户的集体）。

本章的目标是快速介绍设计模型的这些基本组成部分。我们将说明不同奖励和成本结构的影响、不同目标函数所捕捉的权衡，以及将不同决策变量组合在一个模型中的影响。为将重点集中于这些问题，我们仅使用最简单的描述性排队模型——主要是经典的M/M/1模型。进一步将关注范围限定在无折现的无限时域问题，我们将能够利用这些模型的著名稳态结果，推导出（在大多数情况下）以决策变量表示的目标函数的解析表达式。这将使我们能够使用简单而熟悉的微积分工具进行优化。后续章节将详细阐述本章介绍的每个模型，放宽分布假设，并考虑更一般的成本和奖励结构以及目标函数。这些更一般的模型将需要更复杂的分析工具，包括线性和非线性规划以及博弈论。

本章以两个排队系统最优设计的简单示例开始（第1.1节和第1.2节）。两个示例均是在具有线性成本/奖励结构的孤立M/M/1排队系统的背景下进行，其目标是在稳态下最小化预期总成本或最大化单位时间的预期净收益。在第一个示例中，决策变量是服务率；在第二个示例中，决策变量是到达率。简单的概率和成本结构使得可以使用经典微积分推导设计变量最优值的解析表达式。

接下来的三个节将讨论多个设计参数为决策变量的问题。在第1.3节中，我们考虑到达率和服务率均为决策变量的情况。在此，基于微积分的简单分析失效，因为目标函数不是共同凹的，因此一阶最优性条件无法确定最优解。（这将是我们研究最优设计模型时的一个反复主题，我们将在后续章节中详细探讨。）第1.4节重新探讨第1.2节的问题——寻找最优到达率——但现在是在一个包含两类客户的系统中，每类客户都有自己的奖励、等待成本和到达率（决策变量）。同样，目标函数不是共同凹的，一阶最优性条件无法确定最优到达率。事实上，一阶条件的唯一内部解是目标函数的鞍点，并且被两个边界解严格支配，在这两个边界解中，只有一类客户具有正到达率。最后，在第1.5节中，我们考虑最简单的网络——一个并行排队系统，其中每个到达的客户必须被路由到几个独立设施中的一个，每个设施都有自己的排队系统。

在开始之前，最后说一句。在设计问题中，决策变量的值一旦选定，就不能随时间或系统状态的变化（例如，存在的客户数量）而变化。设计问题也被称为静态控制问题，与动态控制问题形成对比，在动态控制问题中，决策变量可以根据观察到的系统状态在不同时间取不同值。在文献中，静态控制问题有时被称为开环控制问题，而动态控制问题被称为闭环控制问题。我们将简单地使用“设计”来指代前者，使用“控制”来指代后者类型的问题。

### 1.1 最优服务率

考虑一个到达率为\(\lambda\)、服务率为\(\mu\)的M/M/1排队系统。也就是说，客户按照参数为\(\lambda\)的泊松过程到达。有一个服务器，按照先进先出（FIFO）排队规则一次服务一个客户。服务时间与到达过程独立，且服从均值为\(\mu^{-1}\)的指数分布，彼此独立同分布。假设\(\lambda\)是固定的，但\(\mu\)是决策变量。

#### 示例

- 1. 工厂中的机器中心：我们应安装多快的机器？
- 2. 通信系统：通信信道的传输速率应为多少（例如，以比特/秒计）？

#### 性能指标与权衡

典型的性能指标包括系统中（或排队中）的客户数量以及客户在系统中（或排队中）的等待时间。如果系统运行较长时间，我们可能会关心系统中客户数量、等待时间等的长期平均值或预期稳态值。所有这些都是拥塞程度的指标。随着\(\mu\)的增加，拥塞程度（通过任何这些指标衡量）都会降低。（当然，这一特性并非M/M/1系统所独有。）因此，为了最小化拥塞，我们应选择尽可能大的\(\mu\)值（例如，\(\mu = \infty\)，如果\(\mu\)没有有限上界的话）。但在所有实际系统中，提高服务率都需要付出代价。因此，随着\(\mu\)的增加，降低拥塞程度与提高服务提供成本之间存在权衡。捕捉这种权衡的一种方法是考虑一个具有线性成本的简单模型。

#### 1.1.1 具有线性服务成本和等待成本的简单模型

假设存在两种成本：

- (i) 服务成本率，\(c\)（单位时间单位服务率的成本）；以及
- (ii) 等待成本率 \(h\)（单位时间系统中每个客户的成本）。

换句话说，(i) 如果我们选择服务率\(\mu\)，则每单位时间支付服务成本 \(c \cdot \mu\)；(ii) 在系统中花费 \(t\) 时间单位的客户产生 \(h \cdot t\) 货币单位的等待成本，或者等价地，当系统中有 \(i\) 个客户时，系统每单位时间产生 \(h \cdot i\) 货币单位的等待成本。假设我们的目标是最小化单位时间的长期平均成本。根据描述性排队理论（或连续时间马尔可夫链的一般理论）的标准结果，如果稳态存在（当且仅当 \(\mu > \lambda\) 时成立），则单位时间的长期平均成本等于预期稳态成本。否则，单位时间的长期平均成本等于 \(\infty\)。因此，不失一般性，让我们假设 \(\mu > \lambda\)。





![](img/704c4163085b3594b6cf3b05535f948a_16_0.png)

图 1.1 总成本作为服务率的函数

令 C(μ) 表示选择服务率 μ 时的单位时间预期稳态总成本。则

```
C(μ) = c · μ + h · L(μ) ,
```

其中 L(μ) 是系统中的预期稳态客户数。对于 FIFO M/M/1 队列，众所周知（见，例如，Gross and Harris [79]）：

```
L(μ) = λW(μ) = λ / (μ - λ) , (1.1)
```

其中 W(μ) 是系统中的预期稳态等待时间。* 因此我们的优化问题形式为：

```
min C(μ) = c · μ + h · ( λ / (μ - λ) ) . (1.2)
```

注意

```
C''(μ) = 2hλ / (μ - λ)^3 > 0 , for all μ > λ ,
```

因此 C(μ) 在 μ ∈ (λ, ∞) 上是凸的。而且，当 μ ↓ λ 和 μ ↑ ∞ 时，C(μ) → ∞。（参见图 1.1。）因此，我们可以通过对 C(μ) 求导并令导数等于零来求解此问题：

```
C'(μ) = c - hλ / (μ - λ)^2 = 0 . (1.3)
```

* 表达式 (1.1) 更一般地适用于任何不使用客户服务时间信息的工作守恒队列规程。参见，例如，El-Taha and Stidham [60]。

这给出了服务率唯一最优值的以下表达式，记为 \(\mu^*\)：

\(\mu^* = \lambda + \sqrt{\frac{\lambda h}{c}}.\) (1.4)

因此目标函数的最优值由以下给出

\(C(\mu^*) = c \left( \lambda + \sqrt{\lambda h/c} \right) + \lambda h / \sqrt{\lambda h/c} = c\lambda + \sqrt{\lambda hc} + \sqrt{\lambda hc}.\)

该表达式有以下解释。项 \(c \cdot \lambda\) 表示提供最低可能服务水平（即 \(\mu = \lambda\)）的固定成本。接下来的两项——均等于 \(\sqrt{\lambda hc}\)——分别表示与最优“盈余”服务水平 \(\mu^* - \lambda\) 相关的服务成本和等待成本。注意，最优解将 *可变成本* 平均分配给服务成本和等待成本。

更明确地说，如果用 *盈余服务率* \(\tilde{\mu} := \mu - \lambda\) 作为决策变量以等价形式重新表述问题，并从目标函数中移除固定成本项 \(c\lambda\)，则新的目标函数（记为 \(\tilde{C}(\tilde{\mu})\)) 采用以下形式

\(\tilde{C}(\tilde{\mu}) = c\tilde{\mu} + h\lambda/\tilde{\mu}.\) (1.5)

\(\tilde{\mu}\) 的最优值由以下给出

\(\tilde{\mu}^* = \sqrt{\frac{\lambda h}{c}},\)

目标函数的最优值由以下给出

\(\tilde{C}(\tilde{\mu}^*) = c\sqrt{\lambda h/c} + \lambda h/\sqrt{\lambda h/c} = \sqrt{\lambda hc} + \sqrt{\lambda hc}.\)

正是目标函数 (1.5) 的特殊结构——一个与决策变量成正比的项与一个与其倒数成正比的项之和——导致了最优解使两项相等的性质，这一性质在一般最小化两项成本之和时当然并不成立。最优性的一般条件（参见方程 (1.3)）是第一项的 *边际增加* 应等于第二项的 *边际减少*，而不是两项本身相等。只是在此情况下，当前者成立时后者也恰好成立。

熟悉库存理论的读者会注意到目标函数 (1.5) 与经典经济批量问题中的目标函数在结构上的等价性，以及 \(\tilde{\mu}^*\) 公式与经济批量公式之间由此产生的相似性。

#### 1.1.2 扩展与练习

- 1. 服务率约束。假设服务率被限制在一个区间内，\(\mu \in [\underline{\mu}, \bar{\mu}]\)。在此情况下刻画最优服务率 \(\mu^*\)。对于 \(\mu\) 的可行值为离散值的情况也做同样的处理：\(\mu \in \{\mu_1, \mu_2, \dots, \mu_m\}\)。

- 2. 非线性等待成本。假设在上述模型中，客户的等待成本是该客户在系统中花费时间的非线性函数：若系统时间等于 \(t\)，则为 \(h \cdot t^a\)，其中 \(a > 0\)。（注意，当 \(a < 1\) 时，等待成本 \(h \cdot t^a\) 关于 \(t\) 是凹的，而当 \(a > 1\) 时，它关于 \(t\) 是凸的。）建立并求解选择 \(\mu\) 以最小化单位时间预期稳态总成本 \(C(\mu)\) 的问题。对于 \(a\) 的哪些值，\(C(\mu)\) 关于 \(\mu\) 是凸的？

- 3. 一般服务时间分布。考虑 M/GI/1 模型，其中通用服务时间 \(S\) 的均值为 \(E[S] = 1/\mu\)，二阶矩为 \(E[S^2] = 2\beta/\mu^2\)，其中 \(\beta \ge 1/2\) 是给定常数，\(\mu\) 是决策变量。（因此服务时间的变异系数由 \(\sqrt{var(S)}/E[S] = \sqrt{2\beta - 1}\) 给出，这是固定的。）在此情况下，Pollaczek-Khintchine 公式给出

\(W(\mu) = \frac{1}{\mu} + \frac{\lambda\beta}{\mu(\mu - \lambda)}.\)

建立确定最优服务率 \(\mu^*\) 的问题，采用线性等待成本率。对于 \(\beta\) 的哪些值，\(C(\mu)\) 是凸的？如果可能，用参数 \(\lambda, c, h,\) 和 \(\beta\) 找出 \(\mu^*\) 的闭式表达式。（容易的情况是 \(\beta = 1\)（例如，指数分布服务时间）和 \(\beta = 1/2\)（常数服务时间，\(S \equiv 1/\mu\)）。）

### 1.2 最优到达率

现在考虑一个 FIFO M/M/1 队列，其中服务率 \(\mu\) 固定，到达率 \(\lambda\) 是决策变量。

### 示例

- 1. 机加工中心：进入在制品缓冲区的进料件（或子组件）应以何种速率 \(\lambda\) 接收？

- 2. 通信系统：消息（或分组）应以何种速率 \(\lambda\) 接入通信信道前的缓冲区？

### 性能指标与权衡

随着 \(\lambda\) 增加，吞吐量（单位时间服务的作业数）增加。（当 \(\lambda < \mu\) 时，吞吐量等于 \(\lambda\)；当 \(\lambda \ge \mu\) 时，吞吐量等于 \(\mu\)。）这显然是一件“好事”。另一方面，随着 \(\lambda\) 增加，拥塞也增加，这同样显然是一件“坏事”。再次，一个简单的线性模型提供了一种捕捉两项性能指标之间权衡的方法。

### 1.2.1 具有确定性回报和线性等待成本的简单模型

假设每个进入的客户有确定性回报 \( r\)，并且（如同前一模型中）每个客户的等待成本在系统中按单位时间费率 \( h\) 线性计算。令 \( B(\lambda) \) 表示单位时间预期稳态净收益。则

```
\( B(\lambda) = \lambda \cdot r - h \cdot L(\lambda) , \quad (1.6) \)
```

其中 \( L(\lambda) \) 是系统中客户的稳态预期数量，表示为到达率 \( \lambda \) 的函数。与前一节一样，我们有 \( L(\lambda) = \lambda W(\lambda) \)，其中 \( W(\lambda) \) 是系统中的稳态预期等待时间，并且（假设先进先出 (FIFO) 队列规程）\( W(\lambda) \) 由以下给出

```
\( W(\lambda) = \frac{1}{\mu - \lambda} , \quad 0 \le \lambda < \mu , \)
```

当 \(\lambda \ge \mu\) 时，\(W(\lambda) = \infty\)。同样，根据描述性排队论的标准结果，如果稳态存在（当且仅当 \(\lambda < \mu\) 时成立），则长期平均成本等于预期稳态成本。否则，长期平均成本等于 \(\infty\)。因此，不失一般性，我们假设 \(\lambda < \mu\)。

对于 \( M/M/1 \) 模型，问题因此采用以下形式：

```
\( \max_{\{\lambda \in [0, \mu)\} } r \cdot \lambda - h \cdot \left( \frac{\lambda}{\mu - \lambda} \right) . \quad (1.7) \)
```

约束 \(\lambda \ge 0\) 的存在使得此问题比前一节的示例更复杂。由于当 \(\lambda \uparrow \mu\) 时 \(B(\lambda) \to -\infty\)，我们无需关心可行区域的上限。但必须考虑到最大值可能出现在下限 \(\lambda = 0\) 处的可能性。

令 \(\lambda^*\) 表示最优到达率。注意

```
\( B''(\lambda) = \frac{-2h\mu}{(\mu - \lambda)^3} < 0 , \quad \text{for all } \lambda < \mu , \)
```

因此 \(B(\lambda)\) 在 \(0 \le \lambda < \mu\) 上是严格凹函数且可微。因此其最大值要么出现在 \(\lambda = 0\)（如果 \(B'(0) \le 0\)），要么出现在唯一的 \(\lambda > 0\) 处，使得 \(B'(\lambda) = 0\)（如果 \(B'(0) > 0\)）。

然后从 (1.6) 可知，\(\lambda^*\) 是 \([0, \mu)\) 中以下条件的唯一解：

- - (情况 1) \(\lambda = 0\)，如果 \(r \le hL'(0)\)；（1.8）
- - (情况 2) \(r = hL'(\lambda)\)，如果 \(r > hL'(0)\)。（1.9）

现在对于 \( M/M/1 \) 队列，

```
\( L'(\lambda) = \frac{\mu}{(\mu - \lambda)^2} , \)
```

因此，如果 \(r \le h/\mu\)，则 \(B'(0) \le 0\)；如果 \(r > h/\mu\)，则 \(B'(0) > 0\)。所以

```
(Case 1) \( \quad \lambda^* = 0 , \quad \text{if } r \le h/\mu ; \)
```




![](img/704c4163085b3594b6cf3b05535f948a_20_0.png)

### 图 1.2 最优到达率，情况 1：\( r \le h/\mu \)

![](img/704c4163085b3594b6cf3b05535f948a_20_1.png)

### 图 1.3 最优到达率，情况 2：\( r > h/\mu \)

(情况 2) \( \lambda^* = \mu - \sqrt{\mu h/r}, \quad \text{if } r > h/\mu ; \)

图 1.2 和 图 1.3 分别说明了这两种情况。

由于 \( \mu - \sqrt{\mu h/r} > 0\) 当且仅当 \( r > h/\mu \)，我们可以将情况 1 和 情况 2 合并如下：

\( \lambda^* = \left( \mu - \sqrt{\mu h/r} \right)^+ ,\)

其中 $x^+ := \max\{x, 0\}$。请注意，在情况 1 中，我们有 $h/\mu \ge r$；也就是说，即使是立即进入服务的客户，其预期等待成本也至少等于奖励。因此，直观上很明显 $\lambda^* = 0$：没有经济动机接纳任何客户。如果 $r > h/\mu$，那么最优做法是分配 $\lambda$，使得剩余容量 $\mu - \lambda$ 等于 $\mu h / r$ 的平方根。

#### 1.2.2 扩展与练习

- 1. 到达率约束。假设 $\lambda$ 的可行取值集为区间 $[\underline{\lambda}, \overline{\lambda}]$，其中 $0 \le \underline{\lambda} < \overline{\lambda} \le \infty$。问题现在采用以下形式：

  $$ \max_{\{\lambda \in [\underline{\lambda}, \overline{\lambda}]\}} \{ \lambda - r - h L(\lambda) \} . $$ (1.10)

  由于 \( B(\lambda) = -\infty \) 对于 \( \lambda \ge \mu$，我们可以将问题改写为等价形式

  $$ \max_{\{\lambda \in [\underline{\lambda}, \min\{\overline{\lambda}, \mu\}]\}} \left\{ \lambda - r - h \left( \frac{\lambda}{\mu - \lambda} \right) \right\} . $$ (1.11)

  （请注意，当 \( \overline{\lambda} \ge \mu$ 时，可行区域缩减为 \( [\underline{\lambda}, \mu) \)。）为此问题表征最优到达率 \( \lambda^* \)。

- 2. 一般服务时间分布。考虑一个 M/GI/1 模型，其中通用服务时间 \( S \) 的均值为 \( E[S] = 1/\mu$，二阶矩为 \( E[S^2] = 2\beta/\mu^2$，其中给定的 \( \beta \ge 1/2 \)。Pollaczek-Khintchine 公式给出

  $$ W(\lambda) = \frac{1}{\mu} + \frac{\lambda \beta}{\mu(\mu - \lambda)} . $$

  建立确定奖励和线性等待成本下确定最优到达率 \( \lambda^* \) 的问题。证明 \( \lambda^* \) 同样由 (1.8) 和 (1.9) 表征，并利用此结果推导 \( \lambda^* \) 的显式表达式，用参数 \( \mu \)、\( \beta \)、r 和 h 表示。

#### 1.2.3 最优到达率的上界

请注意

\( B(\lambda) = \lambda r - h \lambda W(\lambda) = \lambda(r - h W(\lambda)) , \) (1.12)

因此，对于满足 \( r > h W(\lambda) \) 的正值 \( \lambda \)，有 \( B(\lambda) > 0 \)；对于满足 \( r \le h W(\lambda) \) 的 \( \lambda \)，有 \( B(\lambda) \le 0 \)。如果 \( r \le h W(0) \)，则对于所有 \( \lambda \in [0, \mu) \)，都有 \( r \le h W(\lambda) \)，因为 \( W(\cdot) \) 是递增函数。在这种情况下，\( \lambda^* = 0 \)。否则，我们可以在不损失最优性的前提下，将关注点限制在满足 \( r > h W(\lambda) \) 的 \( \lambda$ 值上。在 M/M/1 情况下，\( W(\lambda) = 1/(\mu - \lambda) \)，因此 \( r \le h W(0) \) 当且仅当 \( r \le h/\mu \)。此外，\( r = h W(\lambda) \) 当且仅当 \( \lambda = \mu - h/r \)。这些观察促使我们做出如下定义。

定义 $\bar{\lambda}$ 如下：

(情况 1) \(\quad \bar{\lambda} = 0, \quad \text{if } r \le h/\mu; \quad (1.13)\)
(情况 2) \(\quad \bar{\lambda} = \mu - h/r, \quad \text{if } r > h/\mu; \quad (1.14)\)

由于对于 \(0 \le \lambda \le \bar{\lambda}$ 有 \(B(\lambda) \ge 0$，而对于 \(\bar{\lambda} < \lambda < \mu$ 有 \(B(\lambda) \le 0$，因此 \(\bar{\lambda}$ 是 \(\lambda^*$ 的一个上界。此外，在某些语境下，\(\lambda$ 可以被解释为 *个体最优*（或 *均衡*）到达率，如我们即将看到。

#### 1.2.4 社会最优与个体最优

在讨论绩效指标和权衡时，我们一直隐含地假设决策者是排队设施的运营商，其关注点既包括最大化吞吐量，也包括最小化拥堵。我们的奖励/成本模型假设，每个进入的客户为设施带来收益 \(r$，并且系统中每个客户每单位时间给设施带来成本 \(h$。在本节中，我们提供了关于决策者可能是谁的替代可能性。但首先，我们必须解决另一个问题。

我们还一直隐含地假设，决策者（无论是谁）都可以从区间 \([0, \mu)$ 中自由选择到达率 \(\lambda$。这种选择如何实现？以下是一种可能性。

假设潜在客户按照平均速率 \(\Lambda (\Lambda \ge \mu)$ 的泊松过程到达。一个潜在客户以概率 $a$ 加入（或被接受），并以概率 $1 - a$ 退缩（或被拒绝）。连续客户的接受/拒绝决策相互独立，也与系统中的客户数量无关。也就是说，在做出接受/拒绝决策之前，无法观察队列的内容。因此，客户按照平均速率 \(\lambda = a\Lambda$ 的泊松到达过程进入系统。此外，当到达率等于 \(\lambda$ 时，一个以概率 $a$ 进入的客户获得的预期净收益等于

\(a(r - hW(\lambda)) + (1 - a)0 = a(r - hW(\lambda)) .\)

† 请注意，假设 \(\Lambda \ge \mu$ 确保了 \(\lambda$ 的可行区域为区间 \([0, \mu)$，这与我们最初的表述一致。

现在让我们考虑另一种可能性：决策者是客户本身，而不是设施运营商。我们将在接下来的两个小节中讨论这种可能性。

##### 1.2.4.1 社会最优到达率

假设现在收益和成本归属于个体客户，而决策者代表所有客户的集体。在这种情况下，决策者的一个合理目标是最大化所有客户集体每单位时间获得的预期净收益：\(B(\lambda) = \lambda(r - hW(\lambda))$。这正是我们一直在考虑的目标函数。在此背景下，我们对 \(\lambda$ 选择的概率解释仍然成立。也就是说，决策者代表所有客户的集体行动，以概率 \(a = \lambda/\Lambda$ 接纳每个潜在到达。

最优到达率 \(\lambda^*$ 现在可以被解释为社会最优，因为它最大化了社会福利，即所有客户集体每单位时间获得的预期净收益，也就是 \(B(\lambda)$。为强调这种解释，我们今后将使用 "\(\lambda^*$" 而非 "\(\lambda^{**}$"。因此，在 M/M/1 情况下，社会最优到达率由以下公式给出：

\(\lambda^* = (\mu - \sqrt{\mu h/r})^+ . \quad (1.15)\)

系统控制器通过以概率 \(a^* := \lambda^*/\Lambda$ 接纳每个潜在到达，并以概率 \(1 - a^*$ 拒绝，来实现 \(\lambda^*$。

##### 1.2.4.2 与个体最优到达率的比较

将 \(\lambda^*$ 解释为社会最优到达率，这引出了以下问题：社会最优到达率与个体最优到达率相比如何？后者是指当每个潜在到达出于自身利益决定是否加入时所产生的到达率。

假设（如上所述）潜在客户按照到达率 \(\Lambda (\Lambda \ge \mu)$ 的泊松过程到达，并且每个客户以概率 $a$ 加入系统，以概率 $1-a$ 退缩。当到达率为 \(\lambda$ 时，每个进入系统的客户获得净收益 \(r - hW(\lambda)$。退缩的客户一无所获。与设计（静态控制）模型的情况一致，我们假设决策（\(a = 0, 1$）必须在不知道系统实际状态（例如，在场客户数量）的情况下做出。

然而，现在选择 \(a$ 的标准完全是自私的：每个客户只关心最大化其自身的预期净收益。由于单个个体的行为对系统到达率 \(\lambda$ 的影响可以忽略不计，每个潜在客户都可以将 \(\lambda$ 视为给定。对于给定的 \(\lambda$，个体优化客户寻求通过适当选择 \(a$（\(0 \le a \le 1$）来最大化其预期净收益，

\(a(r - hW(\lambda)) + (1-a) \cdot 0 \quad ,\)

因此，如果 \(r > hW(\lambda)$，客户将以概率 \(a = 1$ 加入；如果 \(r < hW(\lambda)$，客户将以概率 \(a = 0$ 加入；如果 \(r = hW(\lambda)$，客户对所有 \(a$（\(0 \le a \le 1$）都无所谓。

受纳什均衡概念的启发，我们定义一个 *个体最优*（或 *均衡*）到达率 \(\lambda^*$（及相关加入概率 \(a^* = \lambda^*/\Lambda$），其特征是：没有任何试图最大化自身预期净收益的个体客户有动机单方面偏离 \(\lambda^*$（\(a^*$）。根据上述观察，如果 \(r \le hW(0)$（情况 1），则 \(\lambda^* = 0$（\(a^* = 0$）；而如果 \(r > hW(0)$（情况 2），则 \(\lambda^* = a^*\Lambda$ 是 \(\lambda \in (0, \mu)$ 的（唯一）值，使得

\(r = hW(\lambda) . \quad (1.16)\)

要理解这一点，首先请注意，在情况 1 中，选择 a 的预期净收益



正加入概率，$a > 0$，为 $a(r - hW(0))$，其小于或等于零，加入概率 $a^c = \lambda^X / A = 0$ 的预期净收益为零。因此，在情况 1 中，客户没有动机单方面偏离 $a^c = 0$。在情况 2 中，由于 $r - hW(\lambda^c) = 0$，预期净收益为

$$
a(r - hW(\lambda^c)) + (1 - a) \cdot 0 = 0,
$$

因此不依赖于加入概率。于是，客户对所有加入概率 $0 \le a \le 1$ 都无偏好，因此再次没有动机偏离 $a^c = \lambda^X / A$。

由于在 $M/M/1$ 情况下 $W(\lambda) = 1/(\mu - \lambda)$，我们看到个体最优到达率 $\lambda^c$ 与由 (1.13) 和 (1.14) 定义的 $\lambda$ 重合。但我们已证明 $\lambda^s = \lambda^X \le \lambda^c$。换句话说，社会最优到达率 $\lambda^s$ 小于或等于个体最优到达率 $\lambda^c$。

以下定理总结了这些结果：

**定理 1.1** 社会最优到达率不大于个体最优到达率：$\lambda^s \le \lambda^c$。此外，若 $r \le h/\mu$，则 $\lambda^s = \lambda^c = 0$；若 $r > h/\mu$，则 $0 < \lambda^s < \lambda^c$。

回顾我们上面的论证将显示，这一性质不仅限于 $M/M/1$ 系统，实际上相当普遍。事实上，该定理对任何系统（例如，$GI/GI/1$ 排队系统）都成立，只要满足以下条件：

- $W(\lambda)$ 在 $0 \le \lambda < \mu$ 范围内严格单调递增；
- 当 $\lambda \uparrow \mu$ 时，$W(\lambda) \uparrow \infty$；
- $W(0) = 1/\mu$。

#### 1.2.5 内部效应和外部效应

假设 $r > h/\mu$。由 (1.12) 可得

$$
B'(\lambda) = r - [h - W(\lambda) + h \cdot \lambda W'(\lambda)],
$$

且 $\lambda^s$ 通过令 $h \cdot W(\lambda) + h \cdot \lambda W'(\lambda)$ 等于 $r$ 来确定，而（参见 (1.16)）$\lambda^c$ 通过令 $h \cdot W(\lambda)$ 等于 $r$ 来确定。我们可以将 $h \cdot W(\lambda)$ 解释为到达率边际增加的*内部效应*，并将 $h \cdot \lambda W'(\lambda)$ 解释为*外部效应*。量 $h \cdot W(\lambda)$ 是到达率为 $\lambda$ 时加入的边际客户的等待成本。它是“内部”的，因为这是仅由客户自身承担的成本。另一方面，量 $h \cdot \lambda W'(\lambda)$ 是由于到达率边际增加而所有客户承担的等待成本的边际增加。它对于边际加入客户来说是“外部”的，因为这是该客户不承担的成本。$\lambda^s \le \lambda^c$ 的事实（即，出于自身利益行事的客户加入系统的频率高于社会最优水平）归因于个体优化客户未能考虑其进入决策的外部效应。$\lambda^c$ 的公式仅考虑了进入决策的内部效应，即客户自身的等待成本 \( hW(\lambda) \)。相比之下，$\lambda^*$ 的公式同时考虑了内部效应 \( hW(\lambda) \) 和外部效应 \( h\lambda W'(\lambda) \)。

因此，可以通过向每个进入的客户收取等于外部效应 \( h\lambda W'(\lambda) \) 的费用或拥堵税，诱导个体优化客户以社会最优的方式行事。这样一来，到达控制可以去中心化，即每个个体客户可以自行做出决策。（再次注意，这些结果对任何 \( W(\lambda) \) 是满足条件 (1)-(3) 的良定义函数的系统都成立。有关进一步分析和推广，请参见第 2 章。）

### 1.3 最优到达率和服务率

现在让我们考虑一个 \( M/M/1 \) 排队系统，其中到达率 \( \lambda \) 和服务率 \( \mu \) 都是决策变量。我们将使用一种奖励/成本模型，结合前两节模型的特点。每个进入客户有奖励 \( r \)，系统中每个客户每单位时间有等待成本 \( h \)，每单位服务率每单位时间有服务成本 \( c \)。目标函数（需最大化）是单位时间的稳态预期净收益 \( B(\lambda, \mu) \)，即，

$$
B(\lambda, \mu) = r\lambda - h \cdot L(\lambda, \mu) - c \cdot \mu, \quad 0 \le \lambda < \mu,
$$

且 \( B(0, 0) = 0 \)。（注意 \( B(\lambda, \mu) \) 在 \( (0, 0) \) 处不连续。）若 \( c \ge r \)，则显然最优解为 \( \lambda^* = \mu^* = 0 \)，净收益 \( B(0, 0) = 0 \)，因为对于所有 \( 0 \le \lambda < \mu \) 都有 \( B(\lambda, \mu) < 0 \)。此后我们假设 \( c < r \)，在此情况下可以排除点 \( (0, 0) \) 并将关注范围限制在区域 \( \{(\lambda, \mu) : 0 \le \lambda < \mu \} \)，因为该区域包含使 \( B(\lambda, \mu) > 0 \) 的 \( (\lambda, \mu) \) 对。注意 \( B(\lambda, \mu) \) 在该区域内是连续可微的。

遵循前两节的程序，让我们使用一阶最优性条件来尝试确定最优对 \( (\lambda^*, \mu^*) \)。对 \( B(\lambda, \mu) \) 分别对 \( \lambda \) 和 \( \mu \) 求导并令导数等于零，得到方程，

$$
\frac{\partial}{\partial \lambda} B(\lambda, \mu) = r - h \cdot \frac{\partial}{\partial \lambda} L(\lambda, \mu) = 0,
$$

$$
\frac{\partial}{\partial \mu} B(\lambda, \mu) = -h \cdot \frac{\partial}{\partial \mu} L(\lambda, \mu) - c = 0.
$$

由于 \( L(\lambda, \mu) = \lambda / (\mu - \lambda) \)，对于 \( 0 \le \lambda < \mu \)，有

$$
\frac{\partial}{\partial \lambda} L(\lambda, \mu) = \frac{\mu}{(\mu - \lambda)^2}, \qquad \frac{\partial}{\partial \mu} L(\lambda, \mu) = \frac{-\lambda}{(\mu - \lambda)^2},
$$

由此得到关于 \( \lambda \) 和 \( \mu \) 的以下两个联立方程，

$$
\frac{h \cdot \mu}{(\mu - \lambda)^2} = r, \qquad \frac{h \cdot \lambda}{(\mu - \lambda)^2} = c,
$$

其唯一解为

$$
\lambda = \frac{h \cdot c}{(r - c)^2}, \qquad \mu = \frac{h \cdot r}{(r - c)^2}. \tag{1.17}
$$

注意，由于 $c < r$，该解是可行的（即 $\lambda < \mu$）。

总而言之，在假设 $c < r$ 下，我们已确定可行区域（$0 < \lambda < \mu$）中满足一阶最优性条件的唯一内部点。这必定是最优解。毕竟，我们只是将前两节的两个模型和分析结合起来，其中 $\mu$ 和 $\lambda$ 分别是决策变量，并在过程中验证了我们的目标函数 $B(\lambda, \mu)$ 在 $\lambda$ 上是凹的且在 $\mu$ 上也是凹的。然而，我们未验证在 $(\lambda, \mu)$ 上的联合凹性。如果没有联合凹性，我们无法确定一阶最优性条件的解是局部（更不用说全局）极大值。

事实上，$B(\lambda, \mu)$ 在 $(\lambda, \mu)$ 上不是联合凹的，因为 $L(\lambda, \mu) = \lambda / (\mu - \lambda)$ 不是联合凸的。为检验联合凸性，我们必须计算

$$
\Delta := \left( \frac{\partial^2 L}{\partial \lambda^2} \right) \left( \frac{\partial^2 L}{\partial \mu^2} \right) - \left( \frac{\partial^2 L}{\partial \lambda \partial \mu} \right)^2
$$

并检查 $\Delta$ 是否非负。由于

$$
\frac{\partial^2 L}{\partial \lambda^2} = \frac{2\mu}{(\mu - \lambda)^3}, \qquad
\frac{\partial^2 L}{\partial \mu^2} = \frac{2\lambda}{(\mu - \lambda)^3}, \qquad
\frac{\partial^2 L}{\partial \lambda \partial \mu} = \frac{-(\lambda + \mu)}{(\mu - \lambda)^3},
$$

我们有

$$
\begin{aligned}
\Delta &= \left( \frac{2\mu}{(\mu - \lambda)^3} \right) \left( \frac{2\lambda}{(\mu - \lambda)^3} \right) - \left( \frac{-(\lambda + \mu)}{(\mu - \lambda)^3} \right)^2 \\
&= \frac{1}{(\mu - \lambda)^6} [4\mu\lambda - (\lambda^2 + 2\lambda\mu + \mu^2)] \\
&= \frac{1}{(\mu - \lambda)^6} [-(\lambda^2 - 2\lambda\mu + \mu^2)] \\
&= \frac{1}{(\mu - \lambda)^6} [-(\mu - \lambda)^2] \\
&= \frac{-1}{(\mu - \lambda)^4} < 0
\end{aligned}
$$

因此 $L(\lambda, \mu)$ 不是联合凸的，故 $B(\lambda, \mu)$ 在 $(\lambda, \mu)$ 上不是联合凹的。





由一阶条件确定的驻点 (1.17) 不一定能产生全局最大净收益。为了获得更深入的了解，让我们在此驻点处评估 \(B(\lambda, \mu)\)。将 (1.17) 中的表达式代入 \(B(\lambda, \mu)\) 的公式并化简，我们得到（化简后）

\(\displaystyle B(\lambda, \mu) = -\frac{h \cdot c}{r - c} < 0 = B(0, 0).\)

所提解实际上产生了负净收益！因此它被点 (0, 0)（不采取任何行动）所支配，并且我们知道当 c < r 时，我们可以做得比那更好。

为了看好多少，让我们从略有不同的角度审视问题。按常规定义流量强度 \(\rho\) 为 \(\rho := \lambda / \mu\)，并将净收益重写为 \(\lambda\) 和 \(\rho\) 的函数：

\(\displaystyle \tilde{B}(\lambda, \rho) := r \cdot \lambda - \frac{h \cdot \rho}{1 - \rho} - \frac{c \cdot \lambda}{\rho}.\)

现在固定一个 \(\rho\) 的值，使得

\(\displaystyle \frac{c}{r} < \rho < 1.\)

那么我们有

\(\displaystyle \tilde{B}(\lambda, \rho) = \lambda \cdot (r - \frac{c}{\rho}) - \frac{h \cdot \rho}{1 - \rho}.\)

第二项是常数，第一项为正，并且通过选择足够大的 \(\lambda\) 可以使其任意大。因此，当 \(\lambda \to \infty\) 时 \(B(\lambda, \rho) \to \infty\)，因而该问题没有有限最优解。相反，通过明智地选择 \(\lambda\) 和 \(\mu\) 的大值，可以获得任意大的净收益。

当然，这些观察对我们模型的现实性提出了严肃的问题。我们将在以后（在第5章中）解决这些问题。与此同时，我们需要理解基于寻找一阶最优性条件解的方法哪里出了问题。

如我们所见，该模型中的净收益函数不是共同凹的，因为它包含一个与 \(L(\lambda, \mu)\) 成比例的拥塞成本项，\(L(\lambda, \mu)\) 是系统中预期稳态客户数量，且不是共同凸的。这个拥塞成本项可以写成

\(\displaystyle h \cdot L(\lambda, \mu) = \lambda(h \cdot W(\lambda, \mu)),\)

其中 \(W(\lambda, \mu)\) 是客户在系统中的预期稳态等待时间。换句话说，我们有一个单位时间的拥塞成本，形式如下

(no. customers arriving per unit time) \(\times\) (congestion cost per customer).

虽然每个客户的拥塞成本（在此例中，\(h/(\mu - \lambda)\)）是共同凸的，但乘以 \(\lambda\) 的结果是破坏了这种共同凸性。

正如我们在后面章节中将看到的，这种拥塞成本及其相关的非共同凸性并非异常，实际上在排队优化模型中很典型。因此，在应用基于一阶最优性方程的经典经济分析时必须非常小心。仅仅假设参数值使得可行域内部存在一个有限最优解（然后必须满足一阶条件，因为它们是内部极大值的必要条件）是不够的。我们在当前示例中已经看到，无论参数值如何，可能不存在这样的内部最优解。此外，可能存在一个容易识别的一阶条件解，人们倾向于将其视为最优，但实际上可能远非最优。

文献中包含大量这类错误的示例，数量令人惊讶。

### 1.4 双类系统的最优到达率

现在假设我们有一个M/M/1队列，其中有两类客户。服务率 \(\mu\) 是固定的，但两类客户的到达率（记为 \(\lambda_1\) 和 \(\lambda_2\)）是决策变量。客户按到达顺序服务，不论类别，因此系统中预期稳态等待时间对两类客户相同，并且是总到达率 \(\lambda := \lambda_1 + \lambda_2\) 的函数 \(W(\lambda)\)。回顾在M/M/1情况下，\(W(\lambda)\) 由以下给出

\(W(\lambda) = \frac{1}{\mu - \lambda}, \lambda < \mu; W(\lambda) = \infty, \lambda \ge \mu. \quad (1.18)\)

我们将假设一个类似于第1.2节的奖励/成本模型，但具有类依赖的奖励和等待成本率。具体来说，每进入一名类别 \(i\) 的客户有一个奖励 \(r_i\)，系统中每名类别 \(i\) 客户每单位时间有一个等待成本 \(h_i\)。目标是最大化单位时间的预期稳态净收益：

\(\max_{\{\lambda_1, \lambda_2\}} B(\lambda_1, \lambda_2) = r_1\lambda_1 + r_2\lambda_2 - (\lambda_1 h_1 + \lambda_2 h_2)W(\lambda)\)
\(\text{s.t. } \lambda_1 + \lambda_2 = \lambda\)
\(\lambda_1 \ge 0, \lambda_2 \ge 0\)

如在第1.2节考虑的单类模型中，如果所有奖励和成本都归客户所有，则该优化问题的解 \((\lambda_1^*, \lambda_2^*)\) 将是 _社会最优的_，即最大化所有客户集体累积的总净收益。此外，如果类别 \(i\) 的潜在客户按照平均速率 \(\Lambda_i \ge \mu\) 的泊松过程到达，则可以通过以概率 \(a_i^* = \lambda_i^*/\Lambda_i\) 接纳每个类别-\(i\) 的到达来实现社会最优分配。

以下Karush-Kuhn-Tucker (KKT)一阶条件对于 \((\lambda_1, \lambda_2, \lambda)\) 在这个问题上是最优的是 _必要的_（例如，参见 Bazaraa et al. [16]）：

\( r_i = h_i W(\lambda) + \delta \text{ and } \lambda_i > 0 \quad (1.19) \)
\(\text{or } r_i \le h_i W(\lambda) + \delta \text{ and } \lambda_i = 0 \quad (1.20)\)

for \( i = 1, 2 \)，和

\(\lambda = \lambda_1 + \lambda_2 \quad (1.21)\)
\(\delta = (\lambda_1 h_1 + \lambda_2 h_2) W'(\lambda) \quad (1.22)\)

现在从个体优化的角度考虑这个系统。假设向每个进入的客户收取固定的任意过路费 \(\delta\)。每个类别 \(i\) 的客户将 \(W(\lambda)\) 视为给定，并选择加入的概率 \(a_i\) 以最大化

\( a_i \cdot (r_i - h_i W(\lambda) - \delta) + (1 - a_i) \cdot 0, a_i \in [0, 1] \)

换句话说，加入的类别-\(i\) 客户获得净收益 \(r_i - h_i W(\lambda)\)，减去为使用设施支付的过路费 \(\delta\)。放弃的客户不获得（也不支付）任何东西。那么很容易看出，满足方程 (1.19) 和 (1.20) 的到达率 \(\lambda_i = a_i \cdot \Lambda_i\) 对两类客户都是个体最优的。此外，对于给定的过路费 \(\delta\)，(1.19)、(1.20) 和 (1.21) 的解是一个纳什均衡。

如预期，方程 (1.22) 表明社会最优过路费就是 _外部效应_，按常规定义，它是由于流量 \(\lambda\) 边际增加而导致的总延迟成本的边际增加。通过收取这种社会最优过路费，系统运营商可以诱导个体优化的客户以社会最优的方式行事，从而使纳什均衡分配与社会最优分配 \( (\lambda_1^*, \lambda_2^*, \lambda^*) \) 重合（参见第1.2节）。

### 1.4.1 最优性条件的解：M/M/1情况

现在让我们使用M/M/1系统中 \(W(\lambda)\) 的显式表达式 (1.18) 来检查 $KKT$ 条件解的性质。寻找流量社会最优分配的问题采取以下形式

\(\max_{\{\lambda_1, \lambda_2\}} r_1 \lambda_1 - \frac{h_1 \lambda_1}{\mu - \lambda_1 - \lambda_2} + r_2 \lambda_2 - \frac{h_2 \lambda_2}{\mu - \lambda_1 - \lambda_2}\)
\(\text{s.t. } \lambda_1 + \lambda_2 < \mu\)
\(\lambda_1 \ge 0, \lambda_2 \ge 0\)

不失一般性，我们可以假设 \(\mu = 1\)。（等价地，以服务率 \(\mu\) 的分数为单位衡量流量。）令 \( a := r_1/h_1, b := r_2/h_2, c := h_1/h_2 \)。那么上述问题的等价形式为

\(\max_{\{\lambda_1, \lambda_2\}} c \left( a \lambda_1 - \frac{\lambda_1}{1 - \lambda_1 - \lambda_2} \right) + b \lambda_2 - \frac{\lambda_2}{1 - \lambda_1 - \lambda_2} \quad (1.23)\)
\(\text{s.t. } \lambda_1 + \lambda_2 < 1\)



$\lambda_1 \ge 0, \lambda_2 \ge 0$

对于内部最优解，必须对 \(i = 1, 2\) 满足方程 (1.19)。这些方程的唯一解由下式给出

$$
\begin{aligned}
\tilde{\lambda}_1 &= \frac{b(c-1)}{(ca-b)^2} - \frac{1}{c-1} \\
\tilde{\lambda}_2 &= \frac{c}{c-1} - \frac{ca-1}{(ca-b)^2}
\end{aligned}
$$

可以证明，若参数满足以下条件，则该点对 \((\tilde{\lambda}_1, \tilde{\lambda}_2)\) 是一个内部点 \((\tilde{\lambda}_1 > 0, \tilde{\lambda}_2 > 0, \tilde{\lambda}_1 + \tilde{\lambda}_2 < 1)\)：

- \(b > a > 1\) ;
- \(c > \frac{b-1}{a-1}\) ;
- \(a < \frac{(ca-b)^2}{(c-1)^2} < b\) .

因此，对于参数满足这些条件的 M/M/1 系统，我们已经确立了一阶最优性条件具有一个唯一的内部点解。这一结果诱使我们得出结论：该解确实是最优的。但是，第 1.3 节中的模型——其中最优性条件的唯一内部点解被证明是非最优的——应当作为一个警示，让我们更加谨慎行事。问题仍然存在：KKT 条件是否存在其他非内部点解，以及其中是否有一个能产生更高的目标函数值。换句话说：KKT 条件对于我们问题的最优解来说，是否既是充分条件也是必要条件？

#### 1.4.2 KKT 条件是否充分？

为了回答这个问题，让我们回到问题的原始形式。目标函数采用以下形式（在从等式约束中代入 \(\lambda\) 之后），

\(B(\lambda_1, \lambda_2) = r_1 \lambda_1 + r_2 \lambda_2 - f(\lambda_1, \lambda_2) ,\)

其中 \(f(\lambda_1, \lambda_2) := (\lambda_1 h_1 + \lambda_2 h_2) W(\lambda_1, \lambda_2)\)。也就是说，\(f(\lambda_1, \lambda_2)\) 是以 \(\lambda_1\) 和 \(\lambda_2\) 为函数表示的单位时间总延迟成本。若 \(B(\lambda_1, \lambda_2)\) 在 \((\lambda_1, \lambda_2)\) 上是共同凹的，则 KKT 条件对于社会最优性是充分的，这当且仅当 \(f(\lambda_1, \lambda_2)\) 在 \((\lambda_1, \lambda_2)\) 上是共同凸的时成立。可以轻易验证，\(f(\lambda_1, \lambda_2)\) 在 \(\lambda_1\) 上是凸的，且在 \(\lambda_2\) 上是共同凸的。为了检验共同凸性，我们计算

$$
\Delta := \left( \frac{\partial^2 f}{\partial \lambda_1^2} \right) \left( \frac{\partial^2 f}{\partial \lambda_2^2} \right) - \left( \frac{\partial^2 f}{\partial \lambda_1 \partial \lambda_2} \right)^2
$$

并发现 \(\Delta = -((h_1 - h_2)W'(\lambda_1 + \lambda_2))^2\)，除非 \(h_1 = h_2\)，否则该值严格为负，也就是说，除非客户类别在对延迟的敏感性上是同质的。因此，\(f(\lambda_1, \lambda_2)\) 通常不是 \(\lambda_1\) 和 \(\lambda_2\) 的共同凸函数。事实上，如果客户类别是异质的，即 \(h_1 \neq h_2\)，则共同凸性条件在可行域的每一点都失效。由此可知，除非 \(h_1 = h_2\)，否则 \(B(\lambda_1, \lambda_2)\) 不是共同凹的。

### 备注 1

请注意，在证明 \(f(\lambda_1, \lambda_2)\) 的非凹性时，我们并未使用 \(W(\lambda)\) 的特定函数形式 (1.18)。我们所使用的唯一性质是：每个客户的延迟 \(W(\lambda)\) 是流量之和的一个递增、凸且可微的函数；且每个类别 \(i\) 的单位时间延迟成本是流量 \(\lambda_i\) 与每个客户的延迟成本 \(h_i W(\lambda)\) 的乘积。所有这些性质都很弱，适用于许多排队模型，而不仅仅是 \(M/M/1\) 案例。如在第 4 章和第 5 章中将看到的，非凸性是在设计具有多个决策变量的排队模型时广泛遇到的现象。

目标函数 \(B(\lambda_1, \lambda_2)\) 的非凹性使人怀疑，一阶 KKT 条件 (1.19)–(1.22) 可能不足以保证最优分配。特别是，这些条件的一个内部点解——如前一小节中找到的那个——可能不是最优的。让我们现在来审视这个问题。首先观察，这样的解必须位于直线 \(\lambda_1 + \lambda_2 = \lambda\) 上，其中 \(\lambda\) 满足

$$
r_1 - h_1 W(\lambda) = r_2 - h_2 W(\lambda) \quad . \quad (1.24)
$$

沿着这条直线，总流量 \(\lambda\) 和净收益 \(B(\lambda_1, \lambda_2)\) 均为常数：设 \(B(\lambda_1, \lambda_2) = B\)。特别是，这条直线上的两个端点，即 \((\lambda, 0)\) 和 \((0, \lambda)\)，共享这个净收益；也就是说，

$$
B(\lambda_1, 0) = B(0, \lambda) = B \quad .
$$

但是

$$
B(\lambda, 0) \le B(\lambda_1^*, 0) \quad ,
$$
$$
B(0, \lambda) \le B(0, \lambda_2^*) \quad ,
$$

其中 \(\lambda_i^*\) 是当仅类别 \(i\) 接收正流量时分配给类别 \(i\) 的最优流量 (\(i = 1, 2\))。

由此可见，一阶 KKT 条件的任何内部解都被 *两个* 最优单类分配所支配。换句话说，系统通过将所有流量分配给单一类别（*无论哪个类别*），所获得的净收益至少与使用满足一阶条件的内部分配一样多！

我们的下一个观察涉及外部效应、拥堵费和均衡性质。首先请注意，向每个用户收取等于外部效应的通行费 \(\delta\)（每单位流量），即，

$$
\delta = (\lambda_1 h_1 + \lambda_2 h_2) W'(\lambda_1 + \lambda_2) \quad ,
$$

这使得 \((\tilde{\lambda}_1, \tilde{\lambda}_2)\) 成为个体优化客户的纳什均衡：假设所有其他客户不做任何改变，任何类别的客户都没有动机偏离该分配。因此，我们看到，即使收取“正确”的通行费（即等于外部效应的通行费），也不能确定客户会被引导至社会最优的流量分配。相反，得到的分配，即使是纳什均衡，也可能被两个最优单类分配所支配。

因此，当客户类别在对拥堵的敏感性上存在异质性时，我们有一个边际成本定价（即基于一阶最优性条件的定价）陷阱的戏剧性例子。

作为一个例子，让我们回到第 1.4.1 节的 \(M/M/1\) 示例。设 \(a = 4\)，\(b = 9\)，\(c = 4\)。在这种情况下，一阶条件的解为
\(\tilde{\lambda}_1 = 0.218 ; \tilde{\lambda}_2 = 0.354 .\)

最优单用户流量分配为 \(\lambda_1^* = 0.500\) 和 \(\lambda_2^* = 0.667\)。这三个流量分配的目标函数值为：

| 表达式 | 值 |
| :--- | :--- |
| \(B(\tilde{\lambda}_1, \tilde{\lambda}_2)\) | 3.81 |
| \(B(\lambda_1^*, 0)\) | 4.00 |
| \(B(0, \lambda_2^*)\) | 4.00 |

由此，我们得到了上述一般结果的一个例证：内部点均衡流量分配被两个最优单用户分配所支配。

对于本例，图 1.4 和图 1.5 分别展示了净收益函数 \(B(\lambda_1, \lambda_2)\) 的响应面等值线图和图像。

![](img/704c4163085b3594b6cf3b05535f948a_32_0.png)

图 1.4 净收益：等值线图

![](img/704c4163085b3594b6cf3b05535f948a_33_0.png)

### 1.5 并行队列的最优到达率

现在让我们考虑 \( n \) 个独立的 \( M/M/1 \) 队列，服务率为 \(\mu_j\)，到达率为 \(\lambda_j\)，\(j = 1, ..., n\)。假设 \(\mu_j\) 是固定的，而 \(\lambda_j\) 是设计变量。我们的目标是在系统总到达率应等于固定值 \(\lambda\) 的约束下，最小化系统中客户的稳态期望数量。因此，问题采用以下形式

$$
\begin{aligned}
\min \quad & \sum_{j=1}^n \frac{\lambda_j}{\mu_j - \lambda_j} \\
\text{s.t.} \quad & \sum_{j=1}^n \lambda_j = \lambda \\
& 0 \le \lambda_j < \mu_j, \ j = 1, ..., n .
\end{aligned}
$$

我们可以这样解释这个问题。假设客户按照平均到达率为 \(\lambda\) 的泊松过程到达系统。我们必须决定如何将这个到达过程分配给 \( n \) 个并行的指数服务器，每个服务器都有自己的队列。这种分配是概率性地进行的，与系统的状态和过去历史无关。也就是说，每个到达的客户以概率 \(a_j = \lambda_j / \lambda\) 被发送到队列 \(j\)，因此到达队列 \(j\) 的到达过程是平均到达率为 \(\lambda_j\) 的泊松过程。

我们将使用拉格朗日乘数来消除总到达率的约束。拉格朗日问题是：

$$
\begin{aligned}
\min \quad & \sum_{j=1}^n \frac{\lambda_j}{\mu_j - \lambda_j} - \alpha \sum_{j=1}^n \lambda_j \\
\text{s.t.} \quad & 0 \le \lambda_j < \mu_j, \ j = 1, ..., n .
\end{aligned}
$$





解由参数 $\alpha$ 参数化，$\alpha$ 可解释为每单位时间、每单位到达率的归属奖励。问题 (1.26) 是可分的，因此我们可以分别对每个设施最小化目标函数。对于设施 $j$，问题采用第 1.2 节的单设施到达率优化问题的形式，其中 $r = \alpha, h = 1$。解为：

$$\lambda_j = \lambda_j^*(\alpha) := (\mu_j - \sqrt{\mu_j/\alpha})^+, \quad j = 1, \dots, n. \tag{1.27}$$

如果选择 $\alpha$ 使得 $\sum_{j=1}^n \lambda_j^*(\alpha) = \lambda$，则该解对原问题最优。

因此，最优分配满足以下条件（$j = 1, \dots, n$）：

$$L'_j(\lambda_j) = \frac{\mu_j}{(\mu_j - \lambda_j)^2} = \alpha, \text{ if } \lambda_j > 0, \quad (1.28)$$
$$L'_j(\lambda_j) = \frac{1}{\mu_j} \ge \alpha, \text{ if } \lambda_j = 0, \quad (1.29)$$

其中 $\alpha$ 满足 $\sum_{j=1}^n \lambda_j = \lambda$。

这些结果可以用来图形化地求解原问题 (1.25)。首先，将每个 $\lambda_j^*(\alpha)$ 作为 $\alpha$ 的函数绘制出来，如图 1.6 所示。定义

$$\lambda^*(\alpha) := \sum_{j=1}^n \lambda_j^*(\alpha),$$

因此 $\lambda^*(\alpha)$ 是问题 (1.26) 对应拉格朗日乘数 $\alpha$ 的最优解中的总到达率。现在，我们可以通过从垂直轴在水平 $\lambda$ 处画一条水平线并找到其与 $\lambda^*(\alpha)$ 图像的交点，然后画一条垂直线到 $\alpha$ 轴，从而为特定值的 $\lambda$ 求得原问题的最优解。当这条线与 $\lambda_j^*(\alpha)$ 的图像相交时，我们得到 $\lambda_j^* = \lambda_j^*(\alpha)$，即总到达率为 $\lambda$ 的原问题中 $\lambda_j$ 的最优值。

我们可以通过以下方式推导出 $\lambda_j^*$ 关于参数 $\lambda$（记为 $\lambda_j^*(\lambda), j = 1, \dots, n$）的显式解。首先，对 $\mu_j$ 排序，使得 $\mu_1 \ge \mu_2 \ge \cdots \ge \mu_n$。从 (1.27) 可以看出，$\lambda^*(\alpha)$ 是 $\alpha$ 的连续、严格递增函数，适用于 $\alpha \ge \mu_1^{-1}$。因此，在此范围内，$\lambda^*(\alpha)$ 具有反函数，我们将其记为 $\alpha(\lambda)$。我们分别在由 $\mu_1^{-1} \le \alpha \le \mu_2^{-1}, \mu_2^{-1} \le \alpha \le \mu_3^{-1}, \dots$ 诱导的区间上求解 $\alpha(\lambda)$。特别是，对于 $\mu_1^{-1} \le \alpha \le \mu_2^{-1}$，

$$\lambda_1^*(\alpha) = \mu_1 - \sqrt{\mu_1/\alpha},$$
$$\lambda_j^*(\alpha) = 0, \quad j = 2, \dots, n.$$

因此，在此范围内 $\lambda_1^*(\alpha) = \lambda$，所以

$$\sqrt{\frac{1}{\alpha}} = \frac{\mu_1 - \lambda}{\sqrt{\mu_1}}, \tag{1.30}$$

![](img/704c4163085b3594b6cf3b05535f948a_35_0.png)

图 1.6 并行队列到达控制：参数化社会最优解

因此

\(\lambda_1^*(\lambda) = \mu_1 - \frac{\sqrt{\mu_1}}{\sqrt{\mu_1}}(\mu_1 - \lambda) = \lambda.\)

但由 (1.30) 可知，$\mu_1^{-1} \le \alpha \le \mu_2^{-1}$ 当且仅当 \(0 \le \lambda \le \mu_1 - \sqrt{\mu_1 \mu_2}\)。

总结，对于 \(r_1 := 0 \le \lambda \le r_2 := \lambda^* := \mu_1 - \sqrt{\mu_1 \mu_2}\)，我们有

\(\lambda_1^*(\lambda) = \lambda,\)
\(\lambda_j^*(\lambda) = 0, j = 2, \dots, n.\)

继续此论证，我们可以推导出 $\lambda_j^*(\lambda), j = 1, \dots, n$ 的一般解形式。一般地，定义 \(r_k := \sum_{i=1}^k (\mu_i - \sqrt{\mu_i \mu_k}), k = 1, \dots, n, r_{n+1} := \sum_{i=1}^n \mu_i\)。那么，对于 $k = 1, \dots, n$，如果 $r_k \le \lambda \le r_{k+1}$，

\(\lambda_j^*(\lambda) = \mu_j - \left( \frac{\sqrt{\mu_j}}{\sum_{i=1}^k \sqrt{\mu_i}} \right) \left( \sum_{i=1}^k \mu_i - \lambda \right), j = 1, \dots, k,\)
\(= 0, j = k+1, \dots, n.\)

注意，每个 $\lambda_j^*$ 在 $\lambda$ 中是分段线性的。图 1.7 给出了典型的示例。注意，一旦 $\lambda_j^*(\lambda)$ 为正，其增长率在 $\lambda$ 中是非递增的（因此 $\lambda_j^*(\lambda)$ 在 $\lambda \ge r_j$ 中是凹的），并且对于固定的 $\lambda$，$\lambda_j^*(\lambda)$ 的增长率在 $j$ 中是非递减的。

## 个体最优分配

上述分配假设将总“需求” $\lambda$ 分配给各个设施，是按照系统范围内的

![](img/704c4163085b3594b6cf3b05535f948a_36_0.png)

图 1.7 并行队列到达控制：显式社会最优解

目标，即最小化每单位时间的总等待率：$\sum_{j=1}^n L_j(\lambda_j) = \sum_{j=1}^n \lambda_j / (\mu_j - \lambda_j)$。另一种等价的看待此问题的方式是，想象每个到达的客户有概率 $a_j = \lambda_j / \lambda$ 加入设施 $j, j = 1, \dots, n$，其中 $a_j$ 由（全能的系统设计师）选择，以最小化任意客户的稳态预期等待时间：

$$\sum_{j=1}^n \left( \frac{\lambda_j}{\lambda} \right) \left( \frac{1}{\mu_j - \lambda_j} \right) = \frac{1}{\lambda} \sum_{j=1}^n L_j(\lambda_j)$$

现在让我们从希望最小化其预期等待时间的单个客户的角度来考虑分配 $(\lambda_1, \dots, \lambda_n)$（等价地，一组加入概率 $(a_1, \dots, a_n)$）。在所讨论的分配下，到达的客户以概率 $a_j = \lambda_j / \lambda$ 选择设施 $j$；条件是加入设施 $j$，预期等待时间为 $(\mu_j - \lambda_j)^{-1}$。（与设计模型中总是如此一样，我们假设给定分配相关的固定平均服务率 $\mu_j$ 和到达率 $\lambda_j$ 是已知的，且系统处于稳态，但每个设施的客户确切数量无法观察。）因此，客户的无条件预期等待时间为 $\sum_{j=1}^n a_j (\mu_j - \lambda_j)^{-1}$。如常，如果没有客户出于自身利益有动机单方面偏离该分配，则我们称分配 $(\lambda_1, \dots, \lambda_n)$（或一组加入概率 $(a_1, \dots, a_n)$）为*个体最优*。当且仅当对于所有满足 $\lambda_j > 0$ 和 $\lambda_k > 0$ 的 $j, k$，有 $(\mu_j - \lambda_j)^{-1} = (\mu_k - \lambda_k)^{-1}$，且如果 $\lambda_j > 0$ 和 $\lambda_k = 0$，则有 $(\mu_j - \lambda_j)^{-1} \le \mu_k^{-1}$ 时，才会发生这种情况。否则，例如，如果对于某些满足 $\lambda_j > 0$ 的 $j, k$ 有 $(\mu_j - \lambda_j)^{-1} > (\mu_k - \lambda_k)^{-1}$，则到达的客户可以通过将加入设施 \(j\) 的概率设为 \(a_j := 0\) 并将加入设施 \(k\) 的概率设为 \(a_k := a_k + a_j\)，而不是 \(a_j = \lambda_j/\lambda\) 和 \(a_k = \lambda_k/\lambda\)，从而严格降低其预期等待时间。

![](img/704c4163085b3594b6cf3b05535f948a_37_0.png)

图 1.8 并行队列到达控制：参数化个体最优解

换句话说，个体最优分配满足以下条件，对于 \(j = 1, \dots, n\)：

$$W_j(\lambda_j) = \frac{1}{\mu_j - \lambda_j} = \alpha, \text{ if } \lambda_j > 0 ; \quad (1.31)$$
$$W_j(\lambda_j) = \frac{1}{\mu_j} \ge \alpha, \text{ if } \lambda_j = 0 ; \quad (1.32)$$

其中 \(\alpha > 0\) 满足 \(\sum_{j=1}^n \lambda_j = \lambda\)。

我们希望将这种分配，记为 \(\lambda_j^*(\alpha)\)，或 \(\lambda_j^0(\lambda)\)，与社会最优分配，\(\lambda_j^*(\alpha)\)，或 \(\lambda_j^0(\lambda)\) 进行比较。首先，从 (1.31) 和 (1.28) 可以看出，个体最优分配使所有开放设施 \(j\) 的 _平均成本_ \(1/(\mu_j - \lambda_j)\)（内部效应）相等，而社会最优分配使所有开放设施 \(j\) 的 _边际成本_ \(\mu_j/(\mu_j - \lambda_j)^2 = 1/(\mu_j - \lambda_j) + \lambda_j/(\mu_j - \lambda_j)^2\)（内部加外部效应）相等。

用 \(\alpha\) 表示，个体最优分配可以写为

\(\lambda_j^*(\alpha) = (\mu_j - 1/\alpha)^+, \quad j = 1, \dots, n .\)

图 1.8 说明了 \(\lambda_j^*(\alpha)\) 的行为，假设 \(\mu_1 \ge \mu_2 \ge \cdots \ge \mu_n\)。现在必须选择 \(\alpha\) 使得 $\sum_{j=1}^n \lambda_j^*(\alpha) = \lambda$，以求得 $\lambda_j^*(\alpha), j = 1, \dots, n$。这可以以与社会最优分配相同的方式完成。（细节留给读者。）一般地，定义 \(s_k := \sum_{i=1}^k (\mu_i - \mu_k)\)，\(k = 1, \dots, n\)，\(s_{n+1} := \sum_{i=1}^n \mu_i\)。那么个体最优分配如下



![](img/704c4163085b3594b6cf3b05535f948a_38_0.png)

图 1.9 到达控制至并行队列：显式个体最优解

如下：对于 \( k = 1, \dots, n \)，若 \( s_k \le \lambda \le s_{k+1} \)，则

```
\(\lambda_j^*(\lambda) = \mu_j - [\sum_{i=1}^k \mu_i - \lambda]/k, \ j = 1, \dots, k, \\
= 0, \ j = k + 1, \dots, n .\)
```

图 1.9 说明了个体最优设施到达率作为总到达率函数的行为。请注意，正的 \(\lambda_j^*(\lambda)\) 在 \(\lambda\) 中是分段线性的，且斜率不递增。在此情况下，所有正的 \(\lambda_j^*(\lambda)\) 的斜率相等。

在图 1.10 中，个体最优分配与社会最优分配叠加，以供比较。作为一般观察，我们可以说，个体最优分配比社会最优分配向更快（更慢）的服务器分配更多（更少）客户。更具体地说，对于图 1.10 中的示例，个体最优分配始终比社会最优分配向设施 1（最快的设施）分配更多到达，向设施 3（最慢的设施）分配更少到达。随着 \(\lambda\) 的增加，与社会最优分配相比，在个体最优分配中，设施 2 先接收更少，然后更多的到达。因此，在轻量交通中，设施 2 扮演“更慢”服务器的角色，在重量交通中扮演“更快”服务器的角色。

### 1.6 尾注

在过去四十年中，有许多调查论文和书籍讨论了队列的最优控制，包括 Sobel [181]，

![](img/704c4163085b3594b6cf3b05535f948a_39_0.png)

图 1.10 到达控制至并行队列：社会和个体最优解的比较

Stidham 和 Prabhu [191]、Crabill、Gross 和 Magazine [46]、Serfozo [174]、Stidham [184]、[185]、[186]、Kitaev 和 Rykov [111] 以及 Hassin 和 Haviv [86]。最优设计在这些参考文献中的一些被涉及，但据我所知，本书是第一本提供队列最优设计全面处理的著作。

## 第 1.1 节

本节的模型和结果由 Hillier [93] 在一篇开创性论文中引入。事实上，排队系统优化（无论是设计还是控制）作为合法研究主题的出现，很大程度上要归功于 Hillier 及其在斯坦福大学运筹学专业的博士生，始于 20 世纪 60 年代中期。

## 第 1.2 节

Edelson 和 Hildebrand [59] 引入了本节的基本模型。他们比较了社会最优过路费与设施最优过路费，即最大化过路费收集者（例如，设施运营商）收入的过路费。他们表明，当所有客户从加入并接受服务中获得相同的奖励 r 时，两者相等。当客户是异质的——即，奖励是一个随机变量 R 时，设施最优过路费（到达率）通常大于（小于）社会最优过路费（到达率）（见第 2 章）。

## 第 1.3 节

令人惊讶的是，我找不到任何考虑完全相同模型的已发表参考文献。本节的材料大部分取自我关于排队系统优化课程的课堂笔记，我自 20 世纪 70 年代初以来以各种版本教授过该课程。Dewan 和 Mendelson [54] 考虑了到达率和服务率联合选择的模型，但仅限于异质奖励。他们只考察了必要一阶最优性条件的解，而没有考虑这些条件可能不充分的可能性。（在他们提出的示例中，这些条件碰巧始终充分。）Stidham [187] 考虑了与 Dewan 和 Mendelson [54] 基本相同的模型，并指出目标函数可能不是共同凹的，以及由此导致的一阶条件不充分。

## 第 1.4 节

本节的模型和结果主要来自 Stidham [189]，该文考虑了多类排队网络的更一般模型。第 4 章扩展了本节的材料，第 8 章考虑了扩展到网络的情况。

## 第 1.5 节

该模型在一篇未发表的论文（Stidham [182]）中引入，随后由 Bell 和 Stidham [18] 阐述和扩展。我们将在第 6 章回到并行队列的话题。

## 单类队列中的最优到达率

本章研究的模型是入门章节第 1.2 节中引入的模型的推广。我们在那里观察到，具有确定性奖励和线性等待成本的最优到达率模型的许多显著特征并不取决于系统是否处于稳态的 M/M/1 排队系统。例如，对于满足以下条件的任何排队系统，个体最优到达率 \(\lambda^*\) 是社会最优到达率 \(\lambda_s\) 的上界：

- 1. \(W(\lambda)\) 在 \(0 \le \lambda < \mu\) 中严格递增；
- 2. 当 \(\lambda \uparrow \mu\) 时，\(W(\lambda) \uparrow \infty\)；
- 3. \(W(0) = 1/\mu\)。

此外，进入系统的个体优化客户应被收取等于外部效应的过路费，以使其行为对整个系统最优。

当放松系统处于稳态且所有进入客户获得相同奖励 \(r\) 并在系统中以相同的恒定费率 \(h\) 产生等待成本的假设时，诸如此类的属性在多大程度上仍然成立？我们将在本章中解决这些问题以及许多其他问题。

### 2.1 具有通用效用和成本函数的模型

我们考虑一个在有限或无限时间间隔内运行的服务设施。在此阶段，我们不指定特定的排队模型（我们稍后将考虑具体示例），而是倾向于用一般术语描述系统，将结构和随机假设降至最低。

基本要素包括：

- 到达率 \(\lambda\) – 期间内单位时间进入系统的客户平均数量（决策变量）；
- 期间内单位时间的平均（总）效用 \(U(\lambda)\)；
- 期间内每个客户的平均等待成本 \(G(\lambda)\)；
- 每个进入客户支付的入场费或过路费 \(\delta\)。

“平均”一词的含义取决于具体的模型上下文。例如，它可能指样本路径时间平均值或（在无限时间周期的情况下）稳态随机变量的期望。现在更详细地讨论这些要素。

到达率 \(\lambda\) 衡量感兴趣期间内单位时间到达并加入系统的客户平均数量。如所示，\(\lambda\) 是决策变量。\(\lambda\) 的可行值集合表示为 \(A\)。我们的默认假设是 \(A = [0, \infty)\)。对模型和结果进行修改以允许更一般的可行集通常很简单，留给读者。

为了捕捉更高吞吐量的好处，有一个效用函数 \(U(\lambda)\)，它衡量作为到达率 \(\lambda\) 函数的单位时间平均总价值。例如，在考虑每个进入客户确定性奖励 \(r\) 的第 1.2 节模型中，\(U(\lambda) = r \cdot \lambda\)，因此效用函数是线性的。我们的默认假设是 \(U(\lambda)\) 在 \(\lambda \ge 0\) 上是非递减、可微和凹的。我们允许 \(U(0) = \infty\)。在第 2.3 节中，我们展示当存在潜在到达客户的更新过程（速率 \(\Lambda < \infty\)）并遵循概率性加入规则时，这种形式的值函数如何产生。我们可以通过定义 \(\lambda > \Lambda\) 时 \(U(\lambda) = U(\Lambda)\) 来容纳 \(\lambda\) 的有限上界 \(\Lambda\)。但此定义可能与可微性假设不兼容，除非 \(U'(\Lambda) = 0\)。稍后（在第 2.2 节）我们将研究放松 \(U(\lambda)\) 满足的一些正则性条件（包括可微性）的影响。

与吞吐量的好处相平衡的是客户因在系统中花费的时间而产生的成本。对于给定的 \(\lambda\)，\(G(\lambda)\) 表示一项工作的平均等待成本，对感兴趣期间内到达的所有客户取平均。我们的默认假设是 \(G(\lambda)\) 在 \(\lambda \ge 0\) 上取值于 \([0, \infty]\) 且严格递增和可微。我们允许 \(G(\lambda)\) 等于 \(\infty\)，以便容纳例如服务速率为 \(\mu\) 的单服务器队列，通常在 \(\lambda \ge \mu\) 时有 \(G(\lambda) = \infty\)。此约定使得在我们的公式中无需明确包含约束 \(\lambda < \mu\)。

例如，在无限时间周期的情况下，可能有

\(\displaystyle G(\lambda) = \mathbf{E}[h(\mathbf{W}(\lambda))], \quad (2.1)\)

其中 \(h(t)\) 是在系统中花费时间长度 \(t\) 的工作产生的等待成本，而对于每个 \(\lambda \ge 0\)，\(\mathbf{W}(\lambda)\) 是由 \(\lambda\) 诱导的排队系统中系统内的稳态随机等待时间。在线性等待成本 \(h(t) = h \cdot t\) 的情况下，

\(\displaystyle G(\lambda) = h \cdot \mathbf{W}(\lambda),\)

其中 \(W(\lambda) := \mathbf{E}[\mathbf{W}(\lambda)]\)。对于第 1 章第 1.2 节中考虑的处于稳态的 \(M/M/1\) 队列示例，我们有

\(\displaystyle G(\lambda) = \frac{h}{\mu - \lambda}.\)

令 \(H(\lambda) = \lambda G(\lambda)\)。那么 \(H(\lambda)\) 是系统单位时间产生的平均成本的度量，因为它等于单位时间到达的客户平均数量与平均等待



每位客户的成本。* 我们假设 \( H(\lambda) \) 是 \( \lambda \ge 0 \) 的凸函数。（注意，假设 \( G(\lambda) \) 是严格递增且可微的，这意味着 \( H(\lambda) \) 也是严格递增且可微的。）

这些性质在排队论文献中都很弱且常见。\( H(\lambda) \) 为凸函数的充分条件是 \( G(\lambda) \) 为凸函数，这仅仅是假设每位客户的等待边际成本不会随着到达率增加而减少。这一性质在我们的标准示例中成立：一个具有线性等待成本和 \( FIFO \) 排队规则的 \( M/M/1 \) 排队系统。

### 备注 1

客户可能对损失敏感，而不是（或除了）延迟。（这种情况可能出现在具有有限缓冲区的系统中，其中到达的客户发现缓冲区已满时会丢失。）在这种情况下，\( G(\lambda) \) 可能衡量由于缓冲区溢出导致客户丢失所产生的成本。在特殊情况下 \( G(\lambda) = h \cdot P(\lambda) \)，\( P(\lambda) \) 可能衡量客户丢失的稳态概率（或丢失客户的比例），而 \( h \) 是客户对此类损失的敏感度。尽管在讨论本模型时我们将继续提及“延迟敏感度”或“等待成本”，读者应牢记，结果也适用于其他拥塞度量，例如损失。

除了承担等待成本 \( G(\lambda) \) 之外，进入的客户可能还需要支付入场费（或通行费）\( \delta \)。在本模型中，通行费与等待成本之和构成了入场的 *全价*，我们通常用 \( \pi \) 表示，或在固定 \( \delta \) 时用 \( \pi(\lambda) \) 以强调其对 \( \lambda \) 的依赖。因此我们有

\( \pi(\lambda) = \delta + G(\lambda) \)。

### 备注 2

入场全价的概念在许多到达率选择模型中都很常见，正如我们将看到的那样。在更复杂的系统中，例如一组并行设施（第6章）或排队网络（第7章和第8章），全价的推导更为复杂，因为它可能涉及备选设施或路径之间的选择。但到达率选择问题的分析基本上与本章考虑的单设施、单类模型相同。因此，我们将在一个通用框架中发展本模型的大部分理论，这将使我们的结果能够在后续章节中无需不必要的重复即可迁移到更复杂的模型。当我们在这个通用框架下运行时，我们将简单地假设 \( \pi = \pi(\lambda) \) 是 \( \lambda \) 的给定严格递增且可微函数。

* 在排队术语中，关系 – 单位时间等待成本 =（到达率）\(\times\)（每位客户的等待成本）– 是 \( H = \lambda G \) 的特例；是 \( L = \lambda W \) 的推广，（在弱假设下成立。（参见 El-Taha 和 Stidham [60]，第6章。在线性等待成本的情况下，它直接从 \( L = \lambda W \) 本身得出。）

如前所述，到达率 \( \lambda \) 是一个决策变量。决策问题的解取决于谁在做决策。决策可以由单个客户做出，每个客户只关心自己的净效用（个体最优），也可以由系统操作员做出，系统操作员可能有兴趣最大化所有客户的总净效用（社会最优）或最大化利润（设施最优）。

### 2.1.1 个体最优（均衡）到达率

我们首先从只关心自身净效用并希望最大化该效用的到达客户的角度来考虑决策问题（个体最优）。假设我们已知入场全价 \(\pi(\lambda)\) 作为 \(\lambda \ge 0\) 的函数。我们假设 \(\pi(\cdot)\) 是严格递增且可微的。

对于入场全价的特定值 \(\pi\)，一位只关心最大化自身净效用的到达客户，如果加入所获得的价值超过 \(\pi\)，则会加入；如果低于 \(\pi\)，则会放弃；如果等于 \(\pi\)，则在加入和放弃之间无所谓。边际效用 \(U'(\lambda)\) 可以解释为当到达率为 \(\lambda\) 时边际用户所获得的价值。（有关此解释的更多讨论和动机，请参见下文。）在个体最优到达率下，边际用户在加入和放弃之间无所谓，因此

```
\(U'(\lambda) = \pi, \quad (2.2)\)
```

如果该方程在 \(A = [0, \infty)\) 中有解。如果 \(U'(0) < \pi\)，则 (2.2) 在 \(A\) 中无解；在这种情况下，没有用户有任何加入的动机，我们设定 \(\lambda = 0\)。如果 \(U'(0) \ge \pi\)，由于 \(U'(\lambda)\) 在 \(\lambda\) 中是连续且非递增的，则 (2.2) 在 \(A\) 中有解。（我们假设 \(\lim_{\lambda \to \infty} U'(\lambda) < \pi\)，以避免平凡情况。）因此，对于固定价格 \(\pi\)，个体最优到达率由以下方程表征：

```
\(U'(\lambda) \le \pi, \text{ and } \lambda \ge 0 \quad (2.3)\)
\(U'(\lambda) = \pi, \text{ if } \lambda > 0 \quad (2.4)\)
```

现在，如果 \(\pi = \pi(\lambda)\) 对于满足这些条件的 \(\lambda\) 值成立，则系统处于均衡状态：单方面行动的个体优化客户将没有任何偏离其当前行为的动机。在这种情况下，我们有

```
\(U'(\lambda) \le \pi(\lambda), \text{ and } \lambda \ge 0 \quad (2.5)\)
\(U'(\lambda) = \pi(\lambda), \text{ if } \lambda > 0 \quad (2.6)\)
```

这些是均衡条件，它们唯一定义了个体最优到达率，我们将用 \(\lambda^*\) 表示。（为了避免平凡情况，我们假设 \(\lim_{\lambda \to \infty} U'(\lambda) < \lim_{\lambda \to \infty} \pi(\lambda)\)。）由于 \(\pi(\lambda)\) 是严格递增且连续的，均衡条件因此有唯一解。

等价的均衡条件如下：

```
\(\pi(\lambda) - U'(\lambda) \ge 0\)
\(\lambda \ge 0\)
```

![](img/704c4163085b3594b6cf3b05535f948a_45_0.png)

图 2.1 均衡到达率的表征

```
$\lambda(\pi(\lambda) - U'(\lambda)) = 0$
```

请注意，等式约束采用互补松弛条件的形式。这种均衡条件的形式将有助于比较个体优化与社会优化。

在本例中，即 \(\pi(\lambda) = \delta + G(\lambda)\)，均衡条件 (2.5) 和 (2.6) 采用以下形式

```
$U'(\lambda) \le \delta + G(\lambda) \text{ , and } \lambda \ge 0$ (2.7)
$U'(\lambda) = \delta + G(\lambda) \text{ , if } \lambda > 0$ (2.8)
```

图 2.1 说明了均衡条件 (2.8) 的解的情况。等价的均衡条件如下：

```
$\delta + G(\lambda) - U'(\lambda) \ge 0$
$\lambda \ge 0$
$\lambda(\delta + G(\lambda) - U'(\lambda)) = 0$
```

请注意，如果 $U'(0) = \infty$，则均衡条件简化为单一方程，

```
$U'(\lambda) = \delta + G(\lambda)$ 。
```

在这种情况下，个体最优到达率 \(\lambda^*\) 是该方程的唯一解，且 \(\lambda^* > 0\)。

我们通过将边际效用等同于进入系统的全价来表征正个体最优到达率。以下是对该定义的非正式动机。（关于纳什均衡的正式论证载于第2.3节的概率加入规则中。）

假设当前到达率为 \(\lambda\)，必须决定是否将其增加到 \(\lambda + \Delta\)。从流量增量 \(\Delta\) 的角度来考虑这一决策。该流量增量将产生每单位时间的额外价值 $U(\lambda + \Delta) - U(\lambda)$。另一方面，流量增量将支付每单位时间大约等于 $\Delta \cdot \pi$ 的价格。因此，只有当

$U(\lambda + \Delta) - U(\lambda) \ge \Delta \cdot \pi .$

时，该流量增量将自身加入总流量才有利可图。

从这个角度看，流量增量将继续加入总流量，直到达到均衡，即无所谓点，此时

$U(\lambda + \Delta) - U(\lambda) = \Delta \cdot \pi .$

将等式两边除以 \(\Delta\) 并令 \(\Delta \to 0\)，得到 (2.2)。

当然，这种表征取决于这样一个假设：关于增加流量的决策基于流量增量的收益和成本，而不考虑增量对现有流量 \(\lambda\) 所产生成本的影响。正是这种影响——_外部效应_——必须被考虑，才能找到从总流量角度（即所有客户集体的角度）最优的到达率。我们将在下一小节中关注这种 _社会最优_ 流量。

### 2.1.2 社会最优到达率

现在考虑系统操作员的决策问题，其希望选择一个到达率，以最大化所有客户集体每单位时间获得的平均净收益。我们称这样的到达率为 _社会最优_。该问题的表述如下：

$$\max_{\lambda \ge 0} \mathcal{U}(\lambda) := U(\lambda) - \lambda G(\lambda) \quad (2.9)$$

（由于通行费仅是转移费用，它不出现在社会最优的目标函数中。）

内部极大值的一阶必要条件为：

$$U'(\lambda) = G(\lambda) + \lambda G'(\lambda) \quad (2.10)$$

令 \(\lambda^*\) 表示该问题的最优到达率。假设的 \(U(\lambda)\) 的凹性和 \(H(\lambda) = \lambda G(\lambda)\) 的凸性意味着，如果 \(U'(0) < G(0)\)，则最大净收益发生在 \(\lambda^* = 0\)。否则，\(\lambda^*\) 是一阶必要条件 (2.10) 的解，且 \(\lambda^* \ge 0\)。

现在假设设施操作员希望通过收取通行费并允许作为个体优化者的到达客户决定是否进入系统来实现社会最优到达率。





在这种情况下，由 (2.7) 和 (2.10) 可得

$$
\delta^* = \lambda G'(\lambda^*) . \qquad (2.11)
$$

也就是说，最优通行费等于外部效应。如果系统运营商向进入的客户收取通行费 \(\delta^*\)，则 \(\lambda^* = \lambda^e\)：个体最优到达率也是社会最优的。

注意，通过要求 \(G(0) < U'(0)\)，可以保证 (2.10) 在 \(A = [0, \infty)\) 上存在（唯一）解，因此约束 \(\lambda \ge 0\) 可以有效地被忽略。特别是，如果 \(U'(0) = \infty\)，则属于这种情况。

#### 2.1.3 设施最优到达率

现在考虑从设施运营商的角度来看待系统，其目标是设定一个通行费 \(\delta\) 以最大化其收入。我们称这种通行费（及其相关的到达率）为设施最优。假设到达的客户是个体优化者，为通行费选择一个值 \(\delta\) 将导致一个到达率 \(\lambda\)，该到达率（唯一地）满足均衡条件，

$$
\begin{aligned}
U'(\lambda) &\le \delta + G(\lambda) , \text{且 } \lambda \ge 0 \\
U'(\lambda) &= \delta + G(\lambda) , \text{如果 } \lambda > 0 ,
\end{aligned}
$$

或等价地，

$$
\begin{aligned}
\lambda(\delta + G(\lambda) - U'(\lambda)) &= 0 \\
\delta + G(\lambda) - U'(\lambda) &\ge 0 \\
\lambda &\ge 0
\end{aligned}
$$

因此，设施优化问题可以写成如下形式：

$$
\begin{aligned}
\max_{\{\delta, \lambda\}} &\quad \lambda \delta \\
\text{s.t.} &\quad \lambda(\delta + G(\lambda) - U'(\lambda)) = 0 \\
&\quad \delta + G(\lambda) - U'(\lambda) \ge 0 \\
&\quad \lambda \ge 0
\end{aligned}
$$

从目标函数中减去项 \(\lambda(\delta + G(\lambda) - U'(\lambda))\)（根据第一个约束该项等于零）并化简，得到以下等价表述：

$$
\begin{aligned}
\max_{\{\delta, \lambda\}} &\quad \lambda U'(\lambda) - \lambda G(\lambda) \\
\text{s.t.} &\quad \delta \ge U'(\lambda) - G(\lambda) \\
&\quad \delta = U'(\lambda) - G(\lambda) , \text{如果 } \lambda > 0 \\
&\quad \lambda \ge 0
\end{aligned}
$$

为了避免技术困难，我们暂时假设 \(\lim_{\lambda \to 0} \lambda U'(\lambda) = 0\)。

（关于这一点的进一步讨论见下文。）

现在，前两个约束仅用于在给定 \(\lambda\) 时定义 \(\delta\)（非唯一地）。因此，只需求解以下仅以 \(\lambda\) 为决策变量的问题：

$$
\max_{\{\lambda \ge 0\}} \hat{\mathcal{U}}(\lambda) := \lambda U'(\lambda) - \lambda G(\lambda) ,
$$

然后选择 \(\delta\) 以满足

$$
\begin{aligned}
\delta &\ge U'(\lambda) - G(\lambda) \\
\delta &= U'(\lambda) - G(\lambda) , \text{如果 } \lambda > 0 .
\end{aligned}
$$

现在，如果 \(G(0) \ge U'(0)\)，则对于所有 \(\lambda > 0\)，都有 \(G(\lambda) > U'(\lambda)\)。在这种情况下，设施最优到达率 \(\lambda^I\) 等于零（连同个体最优到达率 \(\lambda^*\) 和社会最优到达率 \(\lambda^s\) 也等于零）。另一方面，如果 \(G(0) < U'(0)\)，则 \(\lambda\) 取正值并为此问题最优的一阶必要条件是

$$
U'(\lambda) + \lambda U''(\lambda) - G(\lambda) - \lambda G'(\lambda) = 0 . \tag{2.12}
$$

**注释 3** 注意，设施优化的目标函数 \(\hat{\mathcal{U}}(\lambda) = \lambda U'(\lambda) - \lambda G(\lambda)\) 与社会优化的目标函数形式相同，但使用了修改后的效用函数 \(\hat{U}(\lambda) := \lambda U'(\lambda)\)。这一观察表明，我们可以直接将社会优化分析的结果应用于设施优化问题（至少在技术假设 \(\lim_{\lambda \to 0} \lambda U'(\lambda) = 0\) 下）。然而，一个关键的区别是，修改后的效用函数 \(\hat{U}(\lambda)\) 不一定是凹的（正如我们刚才观察到的）。事实上，它甚至不一定是非递减的（见第 2.1.3.5 节）。因此，要将设施最优问题视为社会最优问题的特例，我们首先需要扩展后者的表述和分析，以允许既不凹也不非递减的效用函数。然而，我们更愿意直接处理设施优化问题，而不是这样做。

回顾，我们允许 \(U'(0) = \infty\)。在这种情况下，\(\lambda U'(\lambda)\) 在 \(\lambda = 0\) 处未定义。然而，目标函数 \(\hat{\mathcal{U}}(\lambda) = \lambda U'(\lambda) - \lambda G(\lambda)\) 在 \(\lambda = 0\) 处唯一合理的取值是零，因为 \(\lambda = 0\) 对应于设施运营商决定根本不运营设施的情况。事实上，正是为了确保目标函数在 \(\lambda = 0\) 处的连续性，我们才做出了上述技术假设 \(\lim_{\lambda \to 0} \lambda U'(\lambda) = 0\)。然而，其他极限也是可能的，包括 \(\lim_{\lambda \to 0} \lambda U'(\lambda) = \kappa, 0 < \kappa < \infty\)。（当我们在第 2.3.3 节再次回到设施最优性话题时，将详细考虑这种情况。）

让我们简要地逐一考虑这些可能性。

**情况 1。** 假设当 \(\lambda \to 0\) 时，\(\lambda U'(\lambda) \to 0\)。那么最大化 \(\hat{\mathcal{U}}(\lambda)\) 的 \(\lambda\) 值可能是 \(\lambda = 0\)。当且仅当对于所有 \(\lambda > 0\) 都有 \(\hat{\mathcal{U}}(\lambda) \le 0 = \hat{\mathcal{U}}(0)\) 时，才会发生这种情况（这当且仅当 \(U'(0) \le G(0)\) 时成立）。如果不是这种情况，则最大值将出现在正值的 \(\lambda\) 处，该值必须满足一阶必要条件 (2.12)。如上所述，如果 \(\lambda U'(\lambda)\) 不是凹的，则该方程可能有多个解，其中一些是局部极大值或极小值，且只有一个可以是全局最大值。

**情况 2。** 假设当 \(\lambda \to 0\) 时，\(\lambda U'(\lambda) \to \kappa\)，其中 \(0 < \kappa < \infty\)。在这种情况下，\(\hat{\mathcal{U}}(\lambda)\) 在 \(\lambda = 0\) 处存在不连续点，因为（按惯例）\(\hat{\mathcal{U}}(0) = 0\)，而 \(\hat{\mathcal{U}}(0+) = \kappa > 0\)。现在最大值不能再出现在 \(\lambda = 0\) 处，但可能出现在 \(\lambda = 0+\) 处。更准确地说，如果对于所有 \(\lambda > 0\) 都有 \(\hat{\mathcal{U}}(\lambda) < \kappa\)，则 \(\sup_{\lambda > 0} \hat{\mathcal{U}}(\lambda) = \kappa\)，但这个上确界未被达到。相反，设施运营商可以通过选择任意小的正到达率 \(\lambda\) 来获得任意接近 \(\kappa\) 的利润。我们将使用记号 \(\lambda^f = 0+\) 作为这一属性的简写。另一方面，如果存在一个正值的 \(\lambda\) 使得 \(\hat{\mathcal{U}}(\lambda) \ge \kappa\)，则（如同情况 1 中一样）最大化的（正值）\(\lambda\) 是一阶必要条件 (2.12) 的解。

**情况 3。** 假设 \(\lim_{\lambda \to 0} \lambda U'(\lambda) = \infty\)。在这种情况下，设施优化问题具有无界的目标函数 \(\hat{\mathcal{U}}(\lambda)\)，当 \(\lambda\) 趋近于零时，该函数趋近于 \(\infty\)。换句话说，利润最大化的设施运营商可以通过收取任意大的通行费来获得任意大的利润，从而导致任意小的到达率。因此，我们再次有 \(\lambda^f = 0+\)。请注意，相比之下，个体和社会最优到达率 \(\lambda^e\) 和 \(\lambda^s\) 仍然存在且为正，相关的目标函数值仍然是有限的。在第 2.3.3 节中，我们将在概率性加入规则的背景下分析设施优化，在那里我们可以对属性 \(\lim_{\lambda \to 0} \lambda U'(\lambda) = \infty\) 给出行为解释。

### 2.1.3.1 设施最优与社会最优到达率的比较

\(\lambda^f\) 与社会最优到达率 \(\lambda^s\) 之间有什么关系？以下定理表明 \(\lambda^f \le \lambda^s\)。换句话说，只关心最大化从通行费中获得收入的设施运营商，将选择一个导致加入系统的客户数量少于从所有客户总福利角度来看最优的通行费。这一结果是 \(U(\lambda)\) 凹性的直接结果，并与福利经济学的经典结果一致。

这一结果的证明依赖于以下引理，该引理本身也具有独立的兴趣。（在本节中，除非另有说明，我们将再次假设 \(\lim_{\lambda \to \infty} \lambda U'(\lambda) = 0\)。）

**引理 2.1** 设 \(d(\lambda) := U(\lambda) - \lambda U'(\lambda), \lambda \ge 0\)。函数 \(d(\lambda)\) 在 \(\lambda \ge 0\) 上是非递减的，当且仅当 \(U(\lambda)\) 在 \(\lambda \ge 0\) 上是凹的。

**证明** 对 \(d(\lambda)\) 求导得到
\(d'(\lambda) = U'(\lambda) - U'(\lambda) - \lambda U''(\lambda) = -\lambda U''(\lambda).\)

由于 \(\lambda \ge 0\)，我们得出结论：\(d'(\lambda) \ge 0\) 当且仅当 \(U''(\lambda) \le 0\)。





**定理 2.2** 设施最优到达率由社会最优到达率上界约束：\(\lambda^f \le \lambda^s\)。若 \(U'(0) - G(0) \le 0\)，则 \(\lambda^s = \lambda^f = 0\)。若 \(U'(0) - G(0) > 0\)，则 \(0 < \lambda^f \le \lambda^s\)。若 \(U(\lambda)\) 为严格凹函数，则不等式严格成立。

**证明** 首先考虑 \(U'(0) - G(0) \le 0\) 的情况。在此情况下 \(\lambda^s = 0\)（参见第 2.1.2 节）。令 \(\psi(\lambda) := U'(\lambda) - G(\lambda) - \lambda G'(\lambda)\)，并注意到 \(\psi(0) = U'(0) - G(0) \le 0\)。但 \(\psi(\lambda)\) 在 \(\lambda\) 中是非递增的，且对所有 \(\lambda \ge 0\) 均有 \(\lambda U''(\lambda) \le 0\)。因此，对所有 \(\lambda \ge 0\) 均有 \(\tilde{U}'(\lambda) = U'(\lambda) - G(\lambda) - \lambda G'(\lambda) + \lambda U''(\lambda) = \psi(\lambda) + \lambda U''(\lambda) \le 0\)。由此可见，\(\tilde{U}(\lambda)\) 在 \(\lambda \ge 0\) 中是非递增的，因此在 \(\lambda = 0\) 处取得最大值。换言之，\(\lambda^f = 0\)。现在考虑 \(U'(0) - G(0) > 0\) 的情况。在此情况下 \(\lambda^s > 0\) 且是 \(\psi(\lambda) = 0\) 的唯一解。但 \(\lambda^f\) 也为正（因为 \(\lambda^f = 0\) 仅当 \(U'(0) - G(0) \le 0\)），因此是 \(\psi(\lambda) = -\lambda U''(\lambda) \ge 0\) 的一个解。（当然，可能存在多个这样的解。）由于 \(\psi(\lambda)\) 是非递增的且 \(\psi(\lambda^s) = 0\)，我们得出 \(0 < \lambda^f \le \lambda^s\)。若 \(U(\lambda)\) 为严格凹函数，则对所有 \(\lambda > 0\) 均有 \(-\lambda U''(\lambda) > 0\)，这意味着 \(\lambda^f < \lambda^s\)。

**备注 4** 令 \(f(1, \lambda) := U(\lambda)\)，\(f(2, \lambda) := \lambda U'(\lambda)\)。也就是说，\(f(1, \lambda)\) 和 \(f(2, \lambda)\) 分别是社会优化和设施优化的（总）效用函数。则 \(d(\lambda) = U(\lambda) - \lambda U'(\lambda) = f(1, \lambda) - f(2, \lambda)\)，而（引理 2.1 中的）条件 \(d(\lambda)\) 为非递减，等价于函数 \(f(i, \lambda)\) 在 \((i, \lambda)\) 中的 *次模性*。接着，根据次模性的基本性质（参见，例如，Topkis [193]、Heyman 和 Sobel [92]），\(\lambda\) 的极大值是 \(i\) 的非递增函数；换言之，社会最优到达率大于设施最优到达率。这一性质（正如我们已指出的）是福利经济学中的熟悉结果，因此通过引理 2.1 可视其为 \(U(\cdot)\) 凹性的基本且直接的推论。

我们现在给出效用函数 \(U(\lambda)\) 的条件和示例，使得函数 \(\lambda U''(\lambda)\) 为凹函数。凹性条件是二阶导数非正，即，\(\frac{d^2}{d\lambda^2} \lambda U''(\lambda) = 2U''(\lambda) + \lambda U'''(\lambda) \le 0, \text{ for all } \lambda \in [0, \Lambda]. \quad (2.13)\) 让我们现在考虑一些示例。

### 2.1.3.2 示例 1：对数效用函数

假设 \(U(\lambda) = a \ln(1 + b\lambda)\)，其中 \(a > 0, b > 0\)。则 \(U(0) = 0\)，且对 \(\lambda > 0\) 有 \(U'(\lambda) = ab(1 + b\lambda)^{-1} > 0\)，

```
U''(\lambda) = -ab^2(1+b\lambda)^{-2} < 0 ,
U'''(\lambda) = 2ab^3(1+b\lambda)^{-3} > 0 .
```

因此 \(U(\lambda)\) 为非负、严格递增且严格凹函数，从而满足我们对效用函数的一般要求。此外，

```
\frac{d^2}{d\lambda^2} \lambda U'(\lambda) = -2ab^2(1+b\lambda)^{-2} + 2ab^3\lambda(1+b\lambda)^{-3}
= -2ab^2(1+b\lambda)^{-3} < 0 ,
```

因此条件 (2.13) 得到满足，故在本示例中 \(\lambda U'(\lambda)\) 始终（严格）为凹函数。

### 2.1.3.3 示例 2：幂效用函数

假设 \( U(\lambda) = a\lambda^b \)，其中 \( a > 0, 0 < b < 1 \)。则 \( U(0) = 0 \)，且对 \( \lambda > 0 \) 有

```
U'(\lambda) = ab\lambda^{b-1} > 0 ,
U''(\lambda) = ab(b-1)\lambda^{b-2} < 0 ,
U'''(\lambda) = ab(b-1)(b-2)\lambda^{b-3} > 0 .
```

因此 \( U(\lambda) \) 为非负、严格递增且严格凹函数，从而满足我们对效用函数的一般要求。此外，

```
\frac{d^2}{d\lambda^2} \lambda U'(\lambda) = 2ab(b-1)\lambda^{b-2} + \lambda ab(b-1)(b-2)\lambda^{b-3}
= ab(b-1)\lambda^{b-2}(2 + b\lambda - 2)
= ab^2(b-1)\lambda^{b-2} < 0 ,
```

因此条件 (2.13) 得到满足，故在本示例中 \(\lambda U'(\lambda)\) 始终（严格）为凹函数。注意，在本示例中 \( U'(0) = \infty \)，但 \(\lim_{\lambda \to 0} \lambda U'(\lambda) = 0 \)。

### 2.1.3.4 示例 3：指数效用函数

假设 \( U(\lambda) = a(1 - e^{-b\lambda}) \)，其中 \( a > 0, b > 0 \)。则 \( U(0) = 0 \)，且对 \( \lambda > 0 \) 有

```
U'(\lambda) = abe^{-b\lambda} > 0 ,
U''(\lambda) = -ab^2e^{-b\lambda} < 0 ,
U'''(\lambda) = ab^3e^{-b\lambda} > 0 .
```

因此 \( U(\lambda) \) 为非负、严格递增且严格凹函数，从而满足我们对效用函数的一般要求。在此情况下，

```
\frac{d^2}{d\lambda^2} \lambda U'(\lambda) = -2ab^2e^{-b\lambda} + ab^3\lambda e^{-b\lambda}
= ab^2e^{-b\lambda}(-2 + b\lambda) ,
```

![](img/704c4163085b3594b6cf3b05535f948a_52_0.png)

图 2.2 函数 $U'(\lambda)$ 的图像

当 \(\lambda < 2b^{-1}\) 时为负，当 \(\lambda > 2b^{-1}\) 时为正。因此 \(\lambda U''(\lambda)\) 在区间 \([0, 2b^{-1}]\) 上为（严格）凹函数，在区间 \([2b^{-1}, \infty)\) 上为严格凸函数。若 \(\lambda\) 的可行取值集为 \([0, \Lambda]\) 且 \(\Lambda \le 2b^{-1}\)，则条件 (2.13) 得到满足；否则不满足。特别是，若 \(\lambda = \infty\)，即 \(\lambda\) 无有限上界，则条件 (2.13) 不满足，且 \(\lambda U''(\lambda)\) 在 \(\lambda \in [0, \Lambda]\) 中不为凹函数。

### 2.1.3.5 具有多个局部极大值的示例

当效用函数 \(U(\lambda)\) 不满足 \(\lambda U''(\lambda)\) 为凹函数的条件时，设施优化的目标函数也可能不是凹函数。因此，一阶最优性条件可能没有唯一解，且可能存在多个局部极大值。

为了说明可能发生的定性情况，假设 \(U'(\lambda)\) 采用“平滑阶梯函数”的形式，如图 2.2 所示。在此情况下，图 2.3 说明了函数 \(\lambda U''(\lambda)\) 的形式。因此，利润最大化设施运营商的目标函数 \(\lambda U''(\lambda) - \lambda G(\lambda)\) 的图像类似于图 2.4。在本示例中，目标函数有两个局部极大值和一个局部极小值，每个都是最优性必要条件的解，

```
$U'(\lambda) + \lambda U''(\lambda) - G(\lambda) - \lambda G'(\lambda) = 0$ .
```

注意，在此情况下 \(\lambda U''(\lambda)\) 不仅不是凹函数，而且不是非递减的。

![](img/704c4163085b3594b6cf3b05535f948a_53_0.png)

图 2.3 函数 \(\lambda U'(\lambda)\) 的图像

![](img/704c4163085b3594b6cf3b05535f948a_53_1.png)

图 2.4 目标函数图像：\(\lambda U'(\lambda) - \lambda G(\lambda)\)

正如我们将看到的，当到达的客户在服务价值上倾向于异质时，这种情况特别可能发生。极端情况是客户属于有限个类别，同一类别的客户共享相同的值，而不同类别的值互不相同。在此情况下，图 2.2 中所示的平滑阶梯函数 \(U'(\lambda)\) 被实际阶梯函数所取代。由于 \(U'(\cdot)\) 的这种形式违反了我们关于 \(U(\cdot)\) 可微的假设，我们尚未具备处理该模型的工具。因此，我们将在将模型推广以允许不连续的 \(U'(\cdot)\)（在下一节中）并引入基于概率加入规则的行为模型（在第 2.3 节中）之后，再次拾起这一主题，多类别模型在此背景下更为自然地契合。

### 2.2 基本模型的推广

在本节中，我们考察放宽上一节所考虑的基本模型的一些假设的影响。

### 2.2.1 不可微效用函数

假设效用函数 \( U(\lambda) \) 是凹函数但不可微。由 \( U(\lambda) \) 的凹性可知，导数 \( U'(\lambda) \) 在 \([0, \infty)\) 上几乎处处存在。此外，\( U(\lambda) \) 在所有点 \(\lambda \in [0, \infty)\) 处都有右导数和左导数。我们可以通过令 \( U'(\lambda) \) 表示 \(\lambda\) 处的右导数，将 \( U'(\lambda) \) 的定义扩展到所有 \(\lambda \in [0, \infty)\)。由于 \( U(\lambda) \) 是凹函数，\( U'(\lambda) \) 是 \(\lambda\) 的非递增函数，且为 \( RCLL \)（右连续且有左极限）。\( U(\lambda) \) 的左导数是 \( U'(\lambda) \) 的左极限，记为 \( U'(\lambda-) \)，且有

```
\( U'(\lambda-) \ge U'(\lambda), \quad \lambda \in [0, \infty) ,\)
```

在 \( U(\lambda) \) 可微的所有点处取等号。

图 2.5 说明了函数 \( U'(\lambda) \) 在极端情况下的行为，即 \( U(\lambda) \) 为分段常数（即阶梯函数）。正如我们将看到的（参见下文第 2.3.4 节），这种情况对应于到达的客户属于有限个类别，同一类别的客户共享相同的值，而不同类别的值互不相同。

现在考虑在此推广环境下，个体最优到达率的定义如何变化。同样，我们的直觉基于将 \( U'(\lambda) \) 解释为当到达率为 \(\lambda\) 时边际用户获得的效用。假设全价等于 \(\pi\)。只要这种边际效用大于 \(\pi\)，就有增加 \(\lambda\) 的动机。因此，在推广环境下，与特定全价 \(\pi\) 相关的个体最优到达率由以下条件表征：

```
\( U'(\lambda-) \ge \pi \ge U'(\lambda) . \quad (2.14)\)
```





![](img/704c4163085b3594b6cf3b05535f948a_55_0.png)

图 2.5 函数 $U'(\lambda)$ 的图像

(注意，当个体最优费率等于零的情况通过定义 $U'(0-) := \infty$ 来处理)。如果 $\pi = \pi(\lambda)$ 对于满足这些条件的某个 $\lambda$ 值成立，则系统处于平衡状态：单方面行动的任何个体优化客户都没有动机偏离其当前行为。在这种情况下，我们有

> $U'(\lambda-) \ge \pi(\lambda) \ge U'(\lambda) .$ (2.15)

这是平衡条件，它唯一地定义了个体最优到达率 $\lambda^*$。平衡条件有唯一解，因为 $\pi(\lambda)$ 是严格递增且连续的。(为避免平凡情况，再次假设 $\lim_{\lambda \to \infty} U'(\lambda) < \lim_{\lambda \to \infty} \pi(\lambda)$。) 图 2.6 和 2.7 说明了可能性。

#### 2.2.2 到达率上限

现在假设 $\lambda$ 的可行集形式为 $A = [0, \Lambda]$，其中 $\Lambda < \infty$。正如我们在定义效用函数 $U(\cdot)$ 之后的评论中所建议的，我们可以通过定义 $U(\lambda) = U(\Lambda)$ (等价地，$U'(\lambda) = 0$) 对于 $\lambda \ge \Lambda$ 来容纳 $\lambda$ 的有限上限，代价可能是违反 $U(\cdot)$ 可微的假设。既然我们有处理不可微 $U(\cdot)$ 的机制，我们可以在不需要额外条件的情况下使用这种方法。特别是，我们看到系统处于平衡状态

![](img/704c4163085b3594b6cf3b05535f948a_56_0.png)

图 2.6 平衡到达率。情况 1：$U'(\lambda-) > \pi(\lambda) > U'(\lambda)$

![](img/704c4163085b3594b6cf3b05535f948a_56_1.png)

图 2.7 平衡到达率。情况 2：$U'(\lambda-) = \pi(\lambda) = U'(\lambda)$

当且仅当 \(\lambda^* = \Lambda\) 时

\(U'(\Lambda-) \ge \pi(\Lambda) \ge U'(\Lambda) = 0 .\) (2.16)

### 2.3 带概率加入规则的 GI/GI/1 排队系统

在本节中，我们考虑一般模型的一个特例，在该特例中，我们能够对流量的个体最优分配给出精确的行为解释。这种解释基于这样一个假设：我们有具有异质效用（随机奖励）的个体优化客户。客户表现得像非合作博弈中的参与者，我们表明个体最优到达率（如第 2.1.1 节所定义）实际上是该博弈（唯一）纳什均衡对应的到达率。

我们首先对客户的行为进行非正式描述。稍后，我们将给出更正式的阐述。

我们假设存在一个固定速率 \(\Lambda\) 的 *潜在* 到达客户流。每个潜在客户可以选择加入系统或弃队。加入系统的客户构成 *实际* 到达客户（或者更简单地说，*到达*）。每个潜在到达客户都有一个相关的奖励，如果它加入系统并接受服务，将获得该奖励。

客户是自我优化的。然而，在决定是否加入之前，他们无法观察系统的拥堵情况。因此，在进入之前，他们不知道实际的完整入场价格。我们假设客户对入场价格 \(\pi\) 形成一个估计或预测 \(\tilde{\pi}\)，并基于这个预测价格做出加入/弃队决定。(我们将稍后讨论形成此预测的可能机制。) 寻求最大化其净收益的潜在到达客户，如果其奖励超过预测价格 \(\tilde{\pi}\)，则有动机加入系统。如果其奖励低于预测价格，则客户在加入和弃队之间无所谓。由此产生的实际（或入场）速率 \(\lambda\) 将是 \(\Lambda\) 与进入系统的潜在到达客户比例的乘积。

预测价格 \(\tilde{\pi}\) 是 *个体最优* 的（即纳什均衡），当且仅当没有客户有动机单方面偏离基于 \(\tilde{\pi}\) 的加入/弃队决定。当且仅当 \(\tilde{\pi} = \pi = \pi(\lambda)\) 时，即预测价格等于实际价格，才会发生这种情况。

以下是系统的正式描述。考虑一个单服务器排队设施。客户按照先进先出（FIFO）排队规则服务，服务时间作为通用随机变量 \(S\) 的独立同分布（i.i.d.）分布。服务速率为 \(\mu := (\mathbf{E}[S])^{-1}\)。潜在到达按照速率 \(\Lambda\) 的更新过程发生。假设每个潜在到达客户对进入系统赋予一定价值，并且连续客户的价值是独立同分布的随机变量，分布函数为 \(F(r) = P\{\mathbf{R} \le r\}, r \ge 0\)。因此，通用随机变量 \(\mathbf{R}\) 代表与任意潜在到达客户相关的价值（或奖励）。该奖励在客户潜在到达的瞬间才变得已知（实现），在此之前不知道。

具有实现奖励 \( r \) 的客户可以选择加入系统（并获得 \( r \)）或弃队（一无所获）。我们假设，具有奖励 \( r \) 的客户（称为类型-\( r \) 客户）以概率 \( p(r) \) 加入系统，其中 \( p(r), r \ge 0 \) 是一个可测函数。这些加入概率是决策变量。决策可以由客户自身做出（个体最优：见第 2.3.1 节），由代表所有客户集体的代理人做出（社会最优：见第 2.3.2 节），或由系统操作者做出（设施最优：见第 2.3.3 节）。在每种情况下，目标函数都是相关决策者的适当函数，如下文将变得清晰。

给定加入规则，\(\{p(r), r \ge 0\}\)，潜在到达客户进入的无条件概率为 \(\int_0^\infty p(r) dF(r)\)。结果是，客户按照平均速率的更新过程进入系统

\(\lambda = \Lambda \int_0^\infty p(r) dF(r) . \quad (2.17)\)

我们称 \(\lambda\) 为实际到达率或简称为到达率。每单位时间获得的总价值或效用为

\(U = \Lambda \int_0^\infty r p(r) dF(r) .\)

与此获得的价值相平衡的是客户必须为使用系统支付的（完整）入场价格，\(\pi\)。在本章考虑的模型中，完整的入场价格是入场费和等待成本之和，等待成本是 \(\lambda\) 的函数。然而，目前，我们将在一般表述的背景下发展我们的结果，其中 \(\pi\) 是 \(\lambda\) 的任意函数：

\(\pi = \pi(\lambda) .\)

（除非另有说明，我们假设 \(\pi(\lambda)\) 在 \(\lambda \ge 0\) 上是连续且严格递增的。）这将有助于我们使用本节的结果来分析后续章节中将考虑的更复杂的模型。稍后我们将回到特例，\(\pi = \delta + G(\lambda)\) 并更详细地发展此情况。

在概率加入规则，\(p(r), r \ge 0\) 中，我们将特别关注 *概率奖励阈值* 规则。此类规则由阈值 \(x\) 和概率 \(p\) 表征，使得类型-\(r\) 客户将进入：

- 如果 \(r < x\) ，则以概率 \(p(r) = 0\) 进入；
- 如果 \(r = x\) ，则以概率 \(p(r) = p\) 进入；
- 如果 \(r > x\) ，则以概率 \(p(r) = 1\) 进入。

规则 \((x, p)\) 关联的加入速率由以下公式给出

\(\lambda = \Lambda [\bar{F}(x) + p(\bar{F}(x-) - \bar{F}(x))] , \quad (2.18)\)

其中 \(\bar{F}(x) := 1 - F(x)\)。请注意，不同的加入规则可以具有相同的关联加入速率。例如，如果 \(\bar{F}(x) = \bar{F}(x+h)\)，则加入规则 \((x, 0)\) 和 \((x+h, 0)\) 都具有关联加入速率 \(\lambda\)，其中

\(\lambda = \Lambda[\bar{F}(x)] = \Lambda[\bar{F}(x+h)]\) 。

类似地，如果 \(\bar{F}(x-) = \bar{F}(x)\)（即，\(\bar{F}\) 在 \(x\) 处连续），则所有形式为 \((x, p)\) 的加入规则都具有相同的加入速率，\(\lambda = \Lambda\bar{F}(x)\)。在这两个例子中，要点是：对于任何或所有 \(r \in B\)（其中 \(B\) 是 \(F\)-测度为零的集合），更改加入概率 \(p(r)\) 对到达率没有影响。

### 2.3.1 个体最优

我们首先从个体优化客户的角度考虑系统。也就是说，我们假设每个到达客户都会决定是否进入，并且该决定仅基于客户加入后产生的奖励和成本。在博弈论的语言中，客户是参与者，每个参与者的决策采取随机策略的形式，即客户加入系统的概率。我们假设所有客户对系统参数拥有相同的信息。因此，所有类型-\(r\) 客户都将遵循相同的策略；也就是说，每个客户都将选择相同的概率，\(p(r)\)，进入系统。由于可能存在不可数无限多种类型的客户（每个 \(r \in [0, \infty)\) 对应一种），我们有一个有时被称为非原子博弈的示例。

因此，由此产生的策略集，\(\{p(r), r \ge 0\}\)，构成了如上定义的概率加入规则，其关联到达率 \(\lambda\) 由 (2.17) 给出。入场所支付的完整价格，\(\pi(\lambda)\)，是 \(\lambda\) 的给定连续且严格递增函数。因此，使用随机策略 \(p(r)\) 的类型-\(r\) 客户的收益（预期净收益）为

\(p(r)(r - \pi(\lambda)) \)。

再次借用博弈论的语言，如果没有任何参与者有动机偏离其策略（假设所有其他参与者继续遵循其策略），则加入规则（策略集）被称为纳什均衡。因此，加入规则，\(\{p(r), r \ge 0\}\)，是纳什均衡的当且仅当条件是：没有任何类型 \(r\) 的客户能够通过选择不同于 \(p(r)\) 的到达概率来增加其收益，假设到达率保持等于 \(\lambda\)。

现在，由于所有客户对系统拥有相同的信息，他们都将对进入系统后将支付的价格形成相同的估计或预测，记为 \(\hat{\tau}\)。由于类型-\(r\) 客户的目标是最大化其预期净收益，基于 \(\hat{\tau}\) 的加入规则将是概率奖励阈值规则，\((x, p)\)，其中 \(x = \hat{\tau}\) 且 \(0 \le p \le 1\)。也就是说，类型-\(r\) 客户将加入

- i. 如果 \(r < \hat{\tau}\) ，则以概率 \(p(r) = 0\) 加入；




- ii. 以概率 \(p(r) = p\)，如果 \(r = \hat{r}\)；
- iii. 以概率 \(p(r) = 1\)，如果 \(r > \hat{r}\)。

与此加入规则相关的到达率为

\[
\lambda = \Lambda[F(\hat{\pi}) + p(F(\hat{\pi}-) - F(\hat{\pi}))] . \tag{2.19}
\]

由此可见，一个加入规则当且仅当它是概率奖励阈值规则 \((\hat{r}, p)\)，且入场价格的预测与实际价格一致，即 \(\hat{r} = \pi(\lambda)\)（其中 \(\lambda\) 由 (2.19) 给出）时，才是纳什均衡。要理解这一点，首先考虑 \(r > \hat{r} = \pi(\lambda)\) 的类型-\(r\) 客户的情况。此类客户的建议策略是 \(p(r) = 1\)，其预期净收益等于 \(r - \pi(\lambda) > 0\)。如果此客户偏离该策略，选择以 \(0 \le p < 1\) 的概率加入，则其预期净收益将等于

\[
p(r - \pi(\lambda)) < r - \pi(\lambda) ,
\]

即，一个严格更小的预期净收益。因此，此类客户没有动机偏离其当前策略。反之，如果此类客户遵循 \(p(r) < 1\) 的策略 \(p(r)\)，它会发现通过以概率一加入可以增加其预期净收益。类似的论证表明，\(r < \hat{r} = \pi(\lambda)\) 的类型-\(r\) 客户若偏离建议策略（即 \(p(r) = 0\)），也将获得严格更小的预期净收益。现在考虑预期净收益等于 \(r - \pi(\lambda) = 0\) 的类型-\(r\) 客户。此类客户目前以概率 \(p\) 加入，\(0 \le p \le 1\)。偏离该策略不会改变预期净收益：它仍将为零。因此，此类客户也没有动机偏离其当前策略。\(^\dagger\)

这些结果在以下定理中总结。

### 定理 2.3
加入规则 \(\{p(r), r \ge 0\}\) 当且仅当是概率奖励阈值规则 \((\hat{r}, p)\) 时才是纳什均衡，且满足

\[
\lambda = \Lambda[F(\hat{\pi}) + p(F(\hat{\pi}-) - F(\hat{\pi}))]
\]
\[
\hat{r} = \pi(\lambda) .
\]

满足这些方程的到达率 \(\lambda\) 称为 _个体最优_（或 _均衡_）到达率。

为了将这些结果与第 2.1.1 节推导的结果联系起来，我们首先定义互补累积分布函数 \(\bar{F}\) 的逆函数如下：

\[
\bar{F}^{-1}(y) := \sup\{x : \bar{F}(x) > y\} , \quad 0 \le y \le 1 .
\]

请注意，\(\bar{F}^{-1}(y)\) 是 \(y \in [0, 1]\) 的一个非增右连续函数，其值域为 \([0, \infty]\)。以下引理是直接的。

\(^\dagger\) 它也没有动机 _不_ 偏离。出于这个原因，人们可能会将这样的加入规则称为弱纳什均衡。

### 引理 2.4
*以下命题等价：*

\[
y = \bar{F}(x) + p(\bar{F}(x-) - \bar{F}(x)), \quad 0 \le p \le 1
\]

\[
\bar{F}^{-1}(y-) \ge x \ge \bar{F}^{-1}(y).
\]

根据此引理和定理 2.3，我们得到个体最优到达率的以下等价表征。

### 定理 2.5
*到达率* \(\lambda\) *是个体最优到达率当且仅当*

\[
\bar{F}^{-1}\left(\frac{\lambda}{\Lambda}-\right) \ge \pi(\lambda) \ge \bar{F}^{-1}\left(\frac{\lambda}{\Lambda}\right). \quad (2.20)
\]

回顾在上一节中，我们根据效用函数的导数提供了个体最优到达率的一个表征。下一个引理提供了两种表征之间的联系，并表明它们实际上是等价的。

### 引理 2.6
*对于所有概率奖励阈值规则，* \((x, p)\)*，效用* \(U\) *仅是相关到达率的函数，*

\[
\lambda = \Lambda[\bar{F}(x) + p(\bar{F}(x-) - \bar{F}(x))] , \quad (2.21)
\]

并由以下公式给出

\[
U = U(\lambda) := \int_0^\lambda \bar{F}^{-1}\left(\frac{\nu}{\Lambda}\right) d\nu . \quad (2.22)
\]

**证明** （请注意 (2.21) 只是 (2.18)，我们在此重新书写以方便。）首先观察，对于任何概率奖励阈值规则 \((x, p)\)，\(U\) 与 \(p\) 无关，并由以下公式给出

\[
U = \lambda x + \Lambda \int_x^\infty \bar{F}(r) dr . \quad (2.23)
\]

要理解这一点，首先注意

\[
\begin{aligned}
U &= \Lambda \int_0^\infty r p(r) dF(r) \\
&= \Lambda \left[ p \cdot x (\bar{F}(x-) - \bar{F}(x)) + \int_{x+}^\infty r dF(r) \right] .
\end{aligned}
\]

假设 \(F(x-) \neq F(x)\)。将 (2.21) 关于 \(\lambda\) 和 \(x\) 求解 \(p\) 得到

\[
p = \frac{\lambda - \Lambda \bar{F}(x)}{\Lambda(\bar{F}(x-) - \bar{F}(x))} .
\]

将 \(p\) 的此表达式代入上述 \(U\) 的方程中，我们得到

\[
\begin{aligned}
U &= (\lambda - \Lambda \bar{F}(x))x + \Lambda \int_{x+}^\infty r dF(r) \\
&= \lambda x + \Lambda \int_x^\infty (r-x) dF(r) \\
&= \lambda x + \Lambda \int_x^\infty \bar{F}(r) dr .
\end{aligned}
\]

![](img/704c4163085b3594b6cf3b05535f948a_62_0.png)

图 2.8 \( U(\lambda) \) 作为积分的图形解释：情况 1

另一方面，如果 \( \bar{F}(x-) = \bar{F}(x) \)，则 \( \lambda = \Lambda \bar{F}(x) \) 且

\[
U = \Lambda \int_x^\infty r dF(r)
= \Lambda \left( x \bar{F}(x) + \int_x^\infty (r-x) dF(r) \right)
= \lambda x + \Lambda \int_x^\infty \bar{F}(r) dr .
\]

但是，对于任何 \( \lambda \in [0, \Lambda] \)，通过变量代换可得

\[
\lambda x + \Lambda \int_x^\infty \bar{F}(r) dr = \int_0^\lambda \bar{F}^{-1}(v/\Lambda) dv = U(\lambda) , \quad (2.24)
\]

其中 \( x \) 是任意阈值，使得对于某些 \( p \) (2.21) 成立。因此，\( U\) 仅依赖于 \(\lambda\) 并由 (2.22) 给出。这完成了引理的证明。

图 2.8 和 2.9 说明了 (2.24) 在极端情况下的情形，其中 \( U'(\lambda) \) 是分段常数，这对应于离散奖励分布（参见第 2.3.4 节）。

### 定理 2.7
概率奖励阈值规则 \( (x, p) \) 是个体最优加入规则，当且仅当其相关到达率（由 (2.21) 给出）满足条件

\[
U'(\lambda-) \ge \pi(\lambda) \ge U'(\lambda) . \quad (2.25)
\]

![](img/704c4163085b3594b6cf3b05535f948a_63_0.png)

图 2.9 \( U(\lambda) \) 作为积分的图形解释：情况 2

**证明** 回顾上一节，\( U'(\lambda) \) 被定义为 \( U(\lambda) \) 的右导数，对于所有 \( \lambda \in [0, \Lambda] \) 都存在，前提是 \( U(\lambda) \) 是凹的。在当前情境中，\( U(\lambda) \) 由 (2.22) 给出，凹性源于 \( \bar{F}^{-1}(\nu/\Lambda) \) 在 \(\nu\) 中是非增的。此外，

\[
U'(\lambda) = \bar{F}^{-1}\left(\frac{\lambda}{\Lambda}\right)
\]
\[
U'(\lambda-) = \bar{F}^{-1}\left(\frac{\lambda}{\Lambda}-\right).
\]

但是我们在定理 2.5 中表明，\(\lambda\) 是个体最优到达率当且仅当

\[
\bar{F}^{-1}\left(\frac{\lambda}{\Lambda}-\right) \ge \pi(\lambda) \ge \bar{F}^{-1}\left(\frac{\lambda}{\Lambda}\right).
\]

由此可见，\(\lambda\) 是个体最优到达率当且仅当 (2.25) 成立。

#### 2.3.2 社会最优性

回顾社会优化问题的形式为，

\[
\max_{\{\lambda \ge 0\}} \mathcal{U}(\lambda) = U(\lambda) - \lambda G(\lambda) .
\]

社会最优到达率 \(\lambda^*\) 是 \(KKT\) 条件的唯一解，

\[
G(\lambda) + \lambda G'(\lambda) - U'(\lambda) \ge 0
\]
\[
\lambda \ge 0
\]
\[
\lambda(G(\lambda) + \lambda G'(\lambda) - U'(\lambda)) = 0 .
\]

当我们放松 \(U(\lambda)\) 可微的假设时，可以将这些条件改写为等价形式

\[
U'(\lambda-) \ge \pi(\lambda) \ge U'(\lambda) ,
\]

其中，在社会最优性的情况下，

\[
\pi(\lambda) = G(\lambda) + \lambda G'(\lambda) .
\]

因此，正如我们所观察到的，社会最优到达率 \(\lambda^*\) 可以通过向客户（即个体优化者）收取过路费来诱导，

\[
\delta^* = \lambda^* G'(\lambda^*) .
\]

我们已表明（参见定理 2.3 和 2.7），给定过路费 \(\delta\) 对应的个体最优到达率的另一种表征是

\[
\bar{F}^{-1}\left(\frac{\lambda}{\Lambda}-\right) \ge \pi(\lambda) \ge \bar{F}^{-1}\left(\frac{\lambda}{\Lambda}\right),
\]

或等价地，

\[
\lambda = \Lambda[F(\tilde{\pi}) + p(F(\tilde{\pi}-) - F(\tilde{\pi}))]
\]
\[
\tilde{\pi} = \pi(\lambda)
\]

对于某些 \(0 \le p \le 1\)，其中 \(\pi(\lambda) = \delta + G(\lambda)\)。由此可见，社会最优到达率 \(\lambda^*\) 满足以下条件：

\[
\lambda = \Lambda[F(\tilde{\pi}) + p(F(\tilde{\pi}-) - F(\tilde{\pi}))]
\]
\[
\tilde{\pi} = G(\lambda) + \lambda G'(\lambda) .
\]

在奖励分布 \(F\) 连续的情况下，这些条件简化为

\[
\lambda = \Lambda F'(G(\lambda) + \lambda G'(\lambda)) .
\]

#### 2.3.3 设施最优性

回顾设施优化问题的一种可能表述如下：

\[
\max_{(\lambda \ge 0)} \tilde{U}(\lambda) = \lambda(U'(\lambda) - G(\lambda)) .
\]

设施最优到达率 \(\lambda^*\) 是 \(KKT\) 条件的一个解（不一定唯一），

\[
G(\lambda) + \lambda G'(\lambda) - U'(\lambda) - \lambda U''(\lambda) \ge 0





\(\lambda \ge 0\)
\(\lambda(G(\lambda) + \lambda G'(\lambda) - U'(\lambda) - \lambda U''(\lambda)) = 0 .\)

(假设 \(U(\lambda)\) 的一阶和二阶导数存在)。最优性条件可以等价地写为

\(U'(\lambda-) \ge \pi(\lambda) \ge U(\lambda) ,\)

其中，在设施最优的情况下，

\(\pi(\lambda) = -\lambda U''(\lambda) + G(\lambda) + \lambda G'(\lambda) .\)

因此，正如我们所观察到的，设施最优到达率 \(\lambda^f\) 可以通过向客户（他们是个体优化者）收取过路费来诱导，

\(\delta^f = -\lambda^f U''(\lambda^f) + \lambda^f G'(\lambda^f) .\)

我们已经表明（参见定理 2.3 和 2.7），给定过路费 \(\delta\) 对应的个体最优到达率的另一种表征是

\(\bar{F}^{-1} \left( \frac{\lambda}{\Lambda} \right) \ge \pi(\lambda) \ge \bar{F}^{-1} \left( \frac{\lambda}{\Lambda} \right) ,\)

或者等价地，

\(\lambda = \Lambda [\bar{F}(\tilde{\pi}) + p(\bar{F}(\tilde{\pi}-) - \bar{F}(\tilde{\pi}))]\)
\(\tilde{\pi} = \pi(\lambda)\)

对于某些 \(0 \le p \le 1\)，其中 \(\pi(\lambda) = \delta + G(\lambda)\)。由此可见，设施最优到达率 \(\lambda^f\) 满足以下条件：

\(\lambda = \Lambda [\bar{F}(\tilde{\pi}) + p(\bar{F}(\tilde{\pi}-) - \bar{F}(\tilde{\pi}))]\)
\(\tilde{\pi} = -\lambda U''(\lambda) + G(\lambda) + \lambda G'(\lambda) .\)

在连续奖励分布 \(F\) 的情况下，这些条件简化为

\(\lambda = \Lambda \bar{F}(-\lambda U''(\lambda) + G(\lambda) + \lambda G'(\lambda)) .\)

##### 2.3.3.1 重尾奖励

在第 2.1.3 节中我们指出，当 \(\lambda \to 0\) 时 \(\lambda U'(\lambda) \to \kappa\)，其中 \(0 < \kappa \le \infty\)，设施最优到达率可能为 \(\lambda^f = 0+\)。也就是说，\(\tilde{\mathcal{U}}(\lambda)\) 的最大值可能不被达到，而是我们有

\(\lim_{\lambda \to 0+} \tilde{\mathcal{U}}(\lambda) = \kappa .\)

特别是，当 \(\lambda \to \infty\) 时 \(\lambda U'(\lambda) \to \kappa\)，该问题具有无界目标函数，并且可以通过收取任意大的过路费来获得任意大的利润，从而导致任意小的到达率。

这种情况在带有概率性加入规则的 \(GI/GI/1\) 排队系统中可能如何出现？首先观察到，我们可以将利润最大化设施运营商的问题替代地表述为选择一个全价 \(\pi\) 以最大化利润 \(\lambda(\pi - G(\lambda))\)，其中 \(\lambda\) 满足均衡方程 \(U'(\lambda) = \pi\)。（相应的过路费是 \(\bar{\iota} = \pi - G(\lambda)\)。）在带有概率性加入规则的 \(GI/GI/1\) 排队系统中，我们有 \(U'(\lambda) = \bar{F}^{-1}(\lambda/\Lambda)\)。在假设奖励分布函数 \(F(x)\) 连续且严格递增的前提下，均衡方程 \(U'(\lambda) = \pi\) 等价于

\(\lambda = \Lambda \bar{F}(\pi).\)

因此，设施优化的目标函数可以重写为

\(\Lambda \bar{F}(\pi)(\pi - G(\Lambda \bar{F}(\pi))).\)

由此可见，条件 \(\lim_{\lambda \to 0} \lambda U'(\lambda) = \kappa\) 等价于

\(\lim_{x \to \infty} x \bar{F}(x) = \kappa.\) (2.26)

注意，当 \(\kappa > 0\) 时，(2.26) 意味着当 \(x \to \infty\) 时 \(\bar{F}(x) \sim \kappa x^{-1}\)，这进一步意味着奖励分布函数 \(F\) 具有无限均值。

分布函数 \(F\) 满足 (2.26) 的一个必要（但不充分）条件是它具有 *重尾*。

### 定义

设 \(\mathbf{X}\) 为非负随机变量，其分布函数为 \(F(x) = P\{\mathbf{X} \le x\}\)，\(x \ge 0\)。分布 \(F\)（或随机变量 \(X\)）被认为具有 *重尾*，如果

\(\mathrm{E}\left[e^{\nu \mathbf{X}}\right] = \int_0^\infty e^{\nu x} dF(x) = \infty,\)

对于所有 \(\nu > 0\)。

由于对于所有 \(x \ge 0\) 都有 \(\int_x^\infty e^{\nu y} dF(y) \ge e^{\nu x} \bar{F}(x)\)，我们可以看出 (2.26) 意味着 \(F\) 具有重尾。

### 示例 1

考虑一个帕累托奖励分布，其中

\(\bar{F}(x) = \left(\frac{\kappa}{\kappa + x}\right)^\alpha, x \ge 0,\)

其中 \(\alpha > 0, \kappa > 0\)。很容易验证

\[
\lim_{x \to \infty} x \bar{F}(x) = \begin{cases} \infty, & \text{if } \alpha < 1 \\ \kappa, & \text{if } \alpha = 1 \\ 0, & \text{if } \alpha > 1 \end{cases}.
\]

因此，特别是我们可以得出结论：当 \(\alpha < 1\) 时，当 \(\lambda \to 0\) 时 \(\lambda U'(\lambda) \to \infty\)。因此，在这种情况下，\(\lambda\) 的设施最优值为 \(\lambda^f = 0+\)。也就是说，设施运营商可以通过选择任意小（但为正）的到达率来获得任意大的利润。

### 示例 2

考虑一个奖励分布 \(F\)，其尾部在 \(\infty\) 处具有指数 \(-\alpha\) 的 *正则变化*（记作 \(F \in \mathcal{R}_{-\alpha}\)）；也就是说，

\(\lim_{x \to \infty} \frac{F(tx)}{F(x)} = t^{-\alpha}, t > 0,\)

其中 \(0 < \alpha < 1\)。可以证明

\[
\lim_{x \to \infty} x \bar{F}(x) = \infty .
\]

由此可见，当 \(\lambda \to 0\) 时 \(\lambda U''(\lambda) \to \infty\)，因此同样，\(\lambda\) 的设施最优值为 \(\lambda^f = 0+\)。

在帕累托奖励分布的情况下，详细考察函数 \(\lambda U'(\lambda)\) 的行为是很有趣的。由于 \(F(x)\) 在 \(x \ge 0\) 上连续且严格递减，我们对所有 \(\lambda \in [0, \Lambda]\) 都有 \(U'(\lambda) = \bar{F}^{-1}(\lambda/\Lambda)\)，其中 \(\Lambda\) 是潜在客户的到达率。我们可以通过求解方程来轻松显式地计算 \(\bar{F}^{-1}(y)\)

以 \(y\) 表示 \(x\)，得到

\[
x = \bar{F}^{-1}(y) = \kappa(y^{-\beta} - 1) ,
\]

其中 \(\beta := \alpha^{-1}\)。因此，

\[
\lambda U'(\lambda) = \kappa \lambda \left[ \left( \frac{\Lambda}{\lambda} \right)^\beta - 1 \right] .
\]

为了检查 \(\lambda U'(\lambda)\) 是否非递减和/或凹，我们计算其一阶和二阶导数：

\[
\frac{d}{d\lambda} (\lambda U'(\lambda)) = U'(\lambda) + \lambda U''(\lambda)
\]
\[
= -\kappa \left[ (\beta - 1) \left( \frac{\Lambda}{\lambda} \right)^\beta + 1 \right]
\]
\[
\frac{d^2}{d\lambda^2} (\lambda U'(\lambda)) = \left( \frac{\kappa(\beta-1)\beta}{\Lambda} \right) \left( \frac{\Lambda}{\lambda} \right)^{\beta+1} .
\]

由此可见，当 \(\beta > 1\)（即当 \(\alpha < 1\)）时，函数 \(\lambda U'(\lambda)\) 既非非递减也非凹。事实上，它在其整个定义域 \(\lambda \in [0, \Lambda]\) 上是 *严格递减且严格凸* 的。图 2.10 说明了 \(\kappa = 1\)、\(\alpha = 1/2\) 且 \(\Lambda = 400\) 的帕累托奖励分布情况下 \(\lambda U'(\lambda)\) 的行为。

由于 \(\lambda G(\lambda)\) 在 \(\lambda\) 中是非递减的，因此目标函数

\[
\tilde{\mathcal{U}}(\lambda) = \lambda U'(\lambda) - \lambda G(\lambda) ,
\]

在设施优化中，当 \(\alpha < 1\) 时，在 \(\lambda \in [0, \Lambda]\) 上是严格递减的。因此，在这种情况下，不仅 \(\lambda^f = 0+\)，而且 \(\tilde{\mathcal{U}}(\lambda)\) 在 \((0, \Lambda]\) 中没有局部最大值。图 2.11 显示了在稳态 \(M/M/1\) 排队系统中 \(\tilde{\mathcal{U}}(\lambda)\) 的图形，其中 \(\Lambda = 400, \mu = 450\)，线性等待成本 \(h = 500\)，以及 \(\kappa = 1\) 和 \(\alpha = 1/2\) 的帕累托奖励分布。

![](img/704c4163085b3594b6cf3b05535f948a_68_0.png)

图 2.10 \(\lambda U'(\lambda)\) 的图：帕累托奖励分布（\(\alpha < 1\)）

![](img/704c4163085b3594b6cf3b05535f948a_68_1.png)

图 2.11 \(\tilde{\mathcal{U}}(\lambda)\) 的图：带有帕累托奖励分布的 \(M/M/1\) 排队系统（\(\alpha < 1\)）

![](img/704c4163085b3594b6cf3b05535f948a_69_0.png)

图 2.12 \(\lambda U'(\lambda)\) 的图：帕累托奖励分布（\(\alpha > 1\)）

另一方面，当 \(\beta < 1 (\alpha > 1)\) 时：

- 当 \(0 \le \lambda \le \lambda_0\) 时，\(\lambda U'(\lambda)\) 是凹且非递减的；
- 当 \(\lambda_0 \le \lambda \le \Lambda\) 时，\(\lambda U''(\lambda)\) 是凹且非递增的；

其中

\(\lambda_0 := \Lambda(1-\beta)^{1/\beta} = \Lambda \left(\frac{\alpha-1}{\alpha}\right)^\alpha .\)

图 2.12 说明了 \(\kappa = 50\)、\(\alpha = 2\) 且 \(\Lambda = 400\) 的帕累托奖励分布情况下 \(\lambda U'(\lambda)\) 的行为。在这种情况下，我们有 \(\lambda_0 = 100\)。

由于 \(H(\lambda) = \lambda G(\lambda)\) 是凸的（根据假设），当 \(\beta < 1 (\alpha > 1)\) 时，目标函数 \(\tilde{\mathcal{U}}(\lambda) = \lambda U'(\lambda) - \lambda G(\lambda)\) 是凹的。因此，设施最优到达率 \(\lambda^f\) 是一阶最优性条件的唯一解，

\(U'(\lambda) + \lambda U''(\lambda) = G(\lambda) + \lambda G'(\lambda) ,\)

在这种情况下，这归约为

\(\kappa \left[ (1-\beta) \left(\frac{\lambda}{\Lambda}\right)^\beta - 1 \right] = G(\lambda) + \lambda G'(\lambda) .\)

注意，当 \(\lambda \ge \lambda_0\) 时 \(\tilde{\mathcal{U}}(\lambda)\) 是递减的，因此 \(\lambda^f \le \lambda_0\)。这一性质的一个有趣含义是，我们对设施最优到达率有一个上界，它完全独立于等待成本函数 \(G(\lambda)\)。特别是，即使在没有拥塞效应的系统中或



![](img/704c4163085b3594b6cf3b05535f948a_70_0.png)

图 2.13 \(\tilde{\mathcal{U}}(\lambda)\) 的图像：带有帕累托奖励分布的 M/M/1 排队系统（\(\alpha > 1\)）

在一个客户对拥堵完全不敏感的系统中，利润最大化的设施运营商总是会将到达率设置在 \(\lambda_0\) 或以下。换句话说，服务奖励低于某个阈值的客户将始终被拒绝服务，无论等待成本函数如何。

图 2.13 显示了在稳态 M/M/1 排队系统中 \(\tilde{\mathcal{U}}(\lambda)\) 的图像，其中 \(\Lambda = 400, \mu = 450\)，线性等待成本 \(h = 500\)，以及帕累托奖励分布 \(\kappa = 50\) 和 \(\alpha = 2\)。

这些结果有何意义？当然，在现实世界中，具有无限支撑（更不用说重尾）的奖励分布是不存在的。但重尾分布可以是捕捉极端情况的一种有用方法，至少作为第一近似。让我们考虑一个设施，它服务于一群客户，其服务奖励遵循满足以下条件的重尾分布 \(F\)：

\(\lim_{x \to \infty} x F(x) = \infty .\)

这种奖励分布具有这样的特性：对于人口的一小部分（如果你愿意，可以称之为*精英*客户），所提供的服务价值远大于其余人口。面对这种情况，利润最大化的设施运营商会发现，通过收取极高的入场费，有可能赚取极大的利润，从而将服务限制在精英客户，并拒绝为其他所有人服务。结果，客户连续进入系统的时间间隔将非常大，但当精英客户到达并被接纳时所获得的奖励将足以补偿这个长间隔。更形象地说，设施运营商会发现，通过为像沃伦·巴菲特和比尔·盖茨这样的人保留服务而忽略我们其余的人，利润将最大化。

我们留给读者来决定这个模型是否是现实世界中服务设施行为的现实近似。值得注意的是，帕累托分布由威尔弗雷多·帕累托（Pareto [153]）在二十世纪初引入，作为工业化社会人口收入观察分布的模型。现代经济学家已确认，收入分布继续呈现重尾趋势。如果进一步做出（无害的？）假设——即从服务中获得的效用与收入成正比——那么我们就有了经验证实，该现象，

$$\lim_{x \to \infty} x P(x) \to \kappa, 0 < \kappa \le \infty,$$

在现实世界中至少是合理的。

#### 2.3.4 离散奖励分布：多个奖励类别

离散奖励分布反映了到达客户在服务价值方面明显异质的情况。极端情况是它们属于有限数量的类别，同一类别的客户共享相同的值，不同类别的值各不相同。

多类排队是一个重要的研究课题，值得单独成章（参见第 4 章）。当类别在延迟成本和服务价值方面都异质时，分析会复杂得多，需要单独处理。特别是，考虑优先排队规则是合适的，其中对延迟更敏感的客户类别将获得优先服务。我们将在第 4 章详细讨论这些问题。

但当不同类别的客户在延迟成本方面是同质的，并且排队规则是 FIFO（或者更一般地说，与类别无关）时，我们可以使用本章开发的技术，将系统视为单类排队通用模型的一个特例，并选择一个适当的值函数 \(U(\lambda)\)。

我们首先重新考虑具有分段线性凹形非递减效用函数 \(U(\lambda)\) 的模型（在上面的第 2.2.1 节中介绍），展示这种效用函数如何从多类 GI/GI/1 排队系统中产生。

设 \(r_1 < r_2 < ... < r_m, 0 = \nu_{m+1} < \nu_m < \nu_{m-1} < ... < \nu_1\)，并假设 \(U(\lambda)\) 采用以下（分段线性）形式：

```
U(\lambda) = r_m \lambda, 0 \le \lambda \le \nu_m
U(\lambda) = U(\nu_m) + r_{m-1}(\lambda - \nu_m), \nu_m \le \lambda \le \nu_{m-1}
:
```

![](img/704c4163085b3594b6cf3b05535f948a_72_0.png)

图 2.14 三类示例的 \(U(\lambda)\)

U(\lambda) = U(\nu_2) + r_1(\lambda - \nu_2), \nu_2 \le \lambda \le \nu_1
U(\lambda) = U(\nu_1) = \sum_{i=1}^m r_i(\nu_i - \nu_{i+1}), \nu_1 \le \lambda.

图 2.14 说明了 \(U\) 的图像。在断点 \(\nu_{i+1}\) 和 \(\nu_i\) 之间，可以通过接纳奖励为 \(r_i\) 的客户（类-$i$ 客户）来增加 \(\lambda\)。类 $i$ 的客户以速率 \(\Lambda_i = \nu_i - \nu_{i+1}\) 到达（其中 \(\nu_{m+1} = 0\)）。当此类客户的供应耗尽时（即，当 \(\lambda\) 达到断点 \(\nu_i = \Lambda_m + \dots + \Lambda_i\) 时），要进一步增加 \(\lambda\)，就必须接纳下一个较低奖励 \(r_{i-1}\) 的客户（类-$(i-1)$ 客户）。

如图 2.14 的图像清楚地所示，效用函数 \(U\) 对应于到达率 \(\lambda\) 的边际效用是分段常数的情况。相应的边际效用函数 \(U'(\lambda)\) 由以下给出：

```
U'(\lambda) = r_m, 0 \le \lambda < \nu_m
U'(\lambda) = r_{m-1}, \nu_m \le \lambda < \nu_{m-1}
\(\vdots\)
U'(\lambda) = r_1, \nu_2 \le \lambda < \nu_1
U'(\lambda) = 0, \nu_1 \le \lambda.
```

\(U'(\lambda)\) 的图像如图 2.15 所示。

根据第 2.3 节的分析，\(U''(\lambda) = \tilde{F}^{-1}(\lambda/\Lambda)\)，其中研究的系统是具有离散奖励分布的 $GI/GI/1$ 排队系统，

![](img/704c4163085b3594b6cf3b05535f948a_73_0.png)

图 2.15 三类示例的 \(U'(\lambda)\)

由以下给出的 \(F(x) = P\{R \le x\}\)

```
F(x) = 0, 0 <= x < r1
F(x) = p1, r1 <= x < r2
F(x) = p1 + p2, r2 <= x < r3
\(\vdots\)
F(x) = p1 + p2 + ... + p_{m-1}, r_{m-1} <= x < r_m
F(x) = p1 + p2 + ... + p_{m-1} + p_m = 1, r_m <= x
```

这里 \(\Lambda = \nu_1\) 且

```
p_i = P{R = r_i} = \frac{\Lambda_i}{\Lambda} = \frac{\nu_i - \nu_{i+1}}{\nu_1}, i = 1, ..., m.
```

这种奖励分布对应于以下情况：潜在客户以速率 \(\Lambda\) 到达，连续客户的奖励是独立同分布的，且潜在客户奖励等于 \(r_i\)（即属于类别 i）的概率为 \(p_i\)。当潜在到达来自参数为 \(\Lambda\) 的泊松过程（M/GI/1 排队）时，另一种解释是类别 i 的潜在客户来自参数为 \(\Lambda_i\) 的泊松过程，i = 1, ..., m，并且这些泊松过程相互独立。

在离散奖励分布的情况下，最优到达率是什么样子？在个体最优的情况下，我们已经观察到，均衡条件可以写成以下任一等价形式：

```
U'(\lambda-) \ge \pi(\lambda) \ge U'(\lambda) ,
```

或者等价地，

```
\lambda = \Lambda[\tilde{F}(\tilde{\pi}) + p\tilde{F}(\tilde{\pi}-) - \tilde{F}(\tilde{\pi})]
\tilde{\pi} = \pi(\lambda)
```

对于某些 \(0 \le p \le 1\)，其中 \(\pi(\lambda) = \delta + G(\lambda)\)。在离散奖励分布的情况下，这些等价条件当且仅当

```
r_{i+1} > \pi(\lambda) \ge r_i , \quad (2.27)
```

```
\lambda = \sum_{k=i+1}^m \Lambda_k + p \cdot \Lambda_i , \quad (2.28)
```

对于某些 \(i \in \{1, 2, ..., m\}\) 和 \(0 \le p \le 1\)。换句话说，在均衡状态下，\(r_k > \pi(\lambda)\) 的类别 k 的客户（在此情况下为类别 \(m, m-1, ..., i+1\)）以概率 1 加入，\(r_k = \pi(\lambda)\) 的类别 k 的客户（在此可能为类别 i）以概率 \(p\) 加入，\(0 \le p \le 1\)，而 \(r_k < \pi(\lambda)\) 的类别 k 的客户（在此情况下为类别 \(i-1, ..., 1\)）以概率 0 加入。

通过适当选择 \(\pi(\lambda)\)，我们得到个体最优或社会最优解。如果

```
\pi(\lambda) = G(\lambda) + \delta ,
```

那么均衡条件（2.27）、（2.28）的解对于给定的过路费 \(\delta\) 是个体最优的。如果

```
\pi(\lambda) = G(\lambda) + \lambda G'(\lambda) ,
```

那么均衡条件（2.27）、（2.28）的解是社会最优的。

现在考虑设施优化。回顾一下，对于可微分效用函数 \(U(\lambda)\)，正的设施最优到达率是以下方程的解，

```
U'(\lambda) + \lambda U''(\lambda) = G(\lambda) + \lambda G'(\lambda) .
```

因此，通过将全价 \(\pi(\lambda)\) 设置为 \(G(\lambda) + \lambda G'(\lambda) - \lambda U''(\lambda)\) 并收取过路费 \(\delta = \pi(\lambda) - G(\lambda) = \lambda G'(\lambda) - \lambda U''(\lambda)，可以诱导个体优化客户表现出设施最优行为。然而，在离散奖励分布的情况下，\(U''(\lambda)\) 不存在，因此这种方法行不通。因此，需要一种不同的方法。

首先注意，设施最优到达率是以下优化问题的解：

```
\max_{\{\lambda \ge 0\}} \tilde{\mathcal{U}}(\lambda) = \lambda(U'(\lambda) - G(\lambda)) .
```

在离散奖励分布的情况下，函数 \(\lambda U'(\lambda)\) 采用图 2.16 所示的形式。

在这个示例（情况 1）中，目标函数 \(\tilde{\mathcal{U}}(\lambda)\) 采用图 2.17 所示的形式。（对于这个示例，我们假设服务



![](img/704c4163085b3594b6cf3b05535f948a_75_0.png)

图 2.16 三类示例的 \(\lambda^{f\prime}(\lambda)\)

该设施是一个稳态的 \(M/M/1\) 排队系统，其中 \(\mu = 450\)，线性等待成本函数的 \(h = 1000\))。设施最优到达率为 \(\lambda^f = \nu_2 = \Lambda_3 + \Lambda_2\)，这对应于接收所有3类和2类客户，同时拒绝所有1类客户。这是通过收取设施最优通行费来实现，

\(\delta^f = r_2 - G(\lambda),\)

从而得到全价，

\(\pi(\lambda) = G(\lambda) + \delta^f = r_2.\)

因此，设施最优到达率 \(\lambda^f\) 满足均衡方程 (2.27) 和 (2.28)，对应于这种通行费选择和全价 \(\pi(\lambda)\)，其中 \(p = 1\)。

设施最优到达率的另一种可能性（情况2）在图 2.18 中有所说明，其中参数 \(\nu_i, i = 1, 2, 3\) 被略微扰动。（其他参数 \(-r_i, i = 1, 2, 3\)、\(\mu\) 和 \(h\) 保持不变。）在这种情况下，设施最优到达率为 \(\lambda^f = \nu_2 + p \cdot \Lambda_1 = \Lambda_3 + \Lambda_2 + p \cdot \Lambda_1\)，这对应于接收所有3类和2类客户，同时以概率 \(p\) 接收每个1类客户，其中 \(0 < p < 1\)。这是通过收取设施最优通行费来实现，

\(\delta^f = r_1 - G(\lambda),\)

从而得到全价，

\(\pi(\lambda) = G(\lambda) + \delta^f = r_1.\)

![](img/704c4163085b3594b6cf3b05535f948a_76_0.png)

图 2.17 三类示例（情况1）的 \(\check{\mathcal{U}}(\lambda)\)

![](img/704c4163085b3594b6cf3b05535f948a_76_1.png)

图 2.18 三类示例（情况2）的 \(\check{\mathcal{U}}(\lambda)\)

![](img/704c4163085b3594b6cf3b05535f948a_77_0.png)

图 2.19 三类示例的 $\mathcal{U}_i(\lambda), i=1,2,3$

因此，设施最优到达率 $\lambda^f$ 满足均衡方程 (2.27) 和 (2.28)，对应于这种通行费选择和全价 $\pi(\lambda)$，其中 $0 < p < 1$。

请注意，在情况1和情况2中，目标函数 \(\mathcal{U}(\lambda)\) 有三个局部极大值：两个位于断点 \(\nu_3\) 和 \(\nu_2\) 处，另一个严格位于断点 \(\nu_2\) 和 \(\nu_1\) 之间。一般来说，具有离散奖励分布的设施优化问题将在 \(\nu_m, \nu_{m-1}, \dots, \nu_{i+1}\) 处以及某些 \(\lambda \in (\nu_{i+1}, \nu_i]\) 处（对某些 \(i \in M\)）具有局部极大值。如果不在每个点上评估目标函数，就无法确定这些局部极大值中哪一个是全局最大值。

**备注 5** 另一种看待离散奖励分布情况的方法是首先考虑净效用函数 \(\mathcal{U}_i(\lambda)\)，针对的是所有客户都属于单一类别 \(i\) 且 \(\lambda\) 没有上界的问题。即，

```
$\mathcal{U}_i(\lambda) := r_i \cdot \lambda - \lambda G(\lambda)$ .
```

（这是社会优化和设施优化的目标函数，因为奖励是确定性的。）对于我们一直在考虑的三类示例，函数 \(\mathcal{U}_i(\lambda), i=1,2,3\) 显示在图 2.19 中。显然，当类 \(m\) 的到达率没有上界时，最优解将只接收类 \(m\) 的客户（因为 \(r_m > r_i, i \neq m\)）。在这种情况下，\(\lambda\) 的最优值将是具有确定性奖励（线性效用函数）问题的最优到达率（首先在第1章第1.2节中考虑），其中 \(r = r_m\)，即下式的唯一解：

```
$r_m = G(\lambda) + \lambda G'(\lambda)$
```

（假设 \(r_m \ge G(0)\)）。引入每个类别 \(i\) 到达率的上界 \(\Lambda_i\) 会创建断点 \(\nu_i = \sum_{k=1}^m \Lambda_k\)，在该点处，设施优化的净效用函数 \(\tilde{U}(\lambda)\) 会从 \(\mathcal{U}_i(\lambda)\) 的图像“下降”到 \(\mathcal{U}_{i-1}(\lambda)\)。正如我们在三类示例中所见，断点的位置决定了哪个局部极大值将是全局最大值。

##### 2.3.4.1 奖励类别的无限数量

我们可以将此模型扩展到具有无限数量类别的离散奖励分布。也就是说，奖励 \(R\) 具有概率质量函数 \(p_i := \mathbf{P}\{R = r_i\}\)，其中 \(0 < r_1 < r_2 < \dots < r_m < \dots\) 且 \(\sum_{i=1}^\infty p_i = 1\)。

在这种情况下，特别感兴趣的是具有重尾的离散奖励分布。我们将从彼得和保罗分布开始，该分布基于圣彼得堡悖论（参见 Embrechts et al. [61]）。模型如下。彼得抛掷一枚公平的硬币。如果第一个正面出现在第 \(k\) 次抛掷，那么彼得支付保罗 \(2^k\) 美元。由于第一个正面出现在第 \(k\) 次抛掷的概率为 \(2^{-k}, k = 1, 2, \dots\)，支付给保罗的金额的累积分布函数为 \(F(x) = \sum_{k: 2^k \le x} 2^{-k}\)。假设我们将此作为排队模型中进入客户所获得奖励的累积分布函数。那么对于 \(x = 2^n\)，我们有

```
2^n \bar{F}(2^n) = 2^n \left( 1 - \sum_{k=1}^n 2^{-k} \right)
= 2^n 2^{-n} = 1,
```

对所有 \(n \ge 1\) 成立，因此，更进一步，\(\lim_{n \to \infty} 2^n \bar{F}(2^n) = 1\)。还要注意，对于所有 \(2^n \le x < 2^{n+1}\)，我们有 \(x \bar{F}(x) = x 2^{-n}\)，因此 \(\lim_{x \to 2^{n+1}} x \bar{F}(x) = 2\)。由此可得

```
\liminf_{x \to \infty} x \bar{F}(x) = 1, \quad \limsup_{x \to \infty} x \bar{F}(x) = 2.
```

通过对第一个正面出现在第 \(n\) 次试验时保罗所获得奖励进行适当修改，我们可以构造 \(x \bar{F}(x)\) 具有各种有限非零极限的示例，以及极限为 0 或 \(\infty\) 的示例。

示例 1 假设 \(r_n = 2^{n+k}\) 且（如前）\(p_n = \mathbf{P}\{R = r_n\} = 2^{-n}, n \ge 1\)，其中 \(k\) 是正整数。那么对于所有 \(n \ge 1\)，\(2^{n+k} \bar{F}(2^{n+k}) = 2^{n+k} 2^{-n} = 2^k\)。在这种情况下，对于所有 \(2^{n+k} \le x < 2^{n+1+k}\)，我们有 \(x \bar{F}(x) = x 2^{-n}\)，因此 \(\lim_{x \to 2^{n+1+k}} x \bar{F}(x) = 2^{k+1}\)。由此可得

```
\liminf_{x \to \infty} x \bar{F}(x) = 2^k, \qquad \limsup_{x \to \infty} x \bar{F}(x) = 2^{k+1}.
```

![](img/704c4163085b3594b6cf3b05535f948a_79_0.png)

图 2.20 示例3的 \(\lambda U'(\lambda)\)

**示例 2** 假设 \(r_n = 2^{n/2}\) 且（如前）\(p_n = P\{R = r_n\} = 2^{-n}, n \ge 1\)。那么对于所有 \(n \ge 1\)，\(2^{n/2} \bar{F}(2^{n/2}) = 2^{n/2} 2^{-n} = 2^{-n/2}\)。在这种情况下，对于所有 \(2^{n/2} \le x < 2^{(n+1)/2}\)，我们有 \(x \bar{F}(x) = x 2^{-n}\)，因此 \(\lim_{x \uparrow 2^{(n+1)/2}} x \bar{F}(x) = 2^{-(n-1)/2}\)。由此可得

$$ \limsup_{x \to \infty} x \bar{F}(x) = \lim_{n \to \infty} 2^{-(n-1)/2} = 0 . $$

**示例 3** 假设 \(r_n = 2^{2n}\) 且（如前）\(p_n = P\{R = r_n\} = 2^{-n}, n \ge 1\)。那么对于所有 \(n \ge 1\)，\(2^n \bar{F}(2^{2n}) = 2^{2n} 2^{-n} = 2^n\)。在这种情况下，对于所有 \(2^{2n} \le x < 2^{2(n+1)}\)，我们有 \(x \bar{F}(x) = x 2^{-n}\)，因此 \(\lim_{x \uparrow 2^{2(n+1)}} x \bar{F}(x) = 2^{n+2}\)。由此可得

$$ \liminf_{x \to \infty} x \bar{F}(x) = \lim_{n \to \infty} 2^n = \infty . $$

图 2.20 说明了示例3中函数 \(\lambda U'(\lambda)\) 的行为，其中 \(\Lambda = 1024\)。在此示例中，目标函数 \(\dot{U}(\lambda)\) 采用图 2.21 所示的形式。（在此示例中，我们假设服务设施是一个稳态的 \(M/M/1\) 排队系统，其中 \(\mu = 1200\) 和线性等待成本函数的 \(h = 1200\)。）

特别是，示例3提供了另一个例子，其中 \(F\) 具有重尾且 \(\lim_{x \to \infty} x\bar{F}(x) = \infty\)。

![](img/704c4163085b3594b6cf3b05535f948a_80_0.png)

图 2.21 示例3的 \(\bar{U}(\lambda)\)

### 2.4 服务价值的均匀分布：稳定性

在本节中，我们考虑一个系统，其中服务价值具有均匀分布 \(F(r) = r/a, 0 \le r \le a, F(r) = 1, r > a\)。在这种情况下，\(U'(\lambda) = a(1 - \lambda/\Lambda), 0 \le \lambda \le \Lambda\)。服务设施是一个具有线性延迟成本的 \(M/M/1\) 排队系统。

个体最优到达率 \(\lambda^e\) 满足

\(U'(\lambda) = G(\lambda) + \delta,\)

在此情况下简化为

\(a(1 - \lambda/\Lambda) = h/(\mu - \lambda) + \delta, \quad (2.29)\)

其中 \(\delta\) 是入场收取的通行费。（我们假设 \(\delta + h/\mu < a\)。否则，没有客户有动机加入系统。）由于 \(a(1 - \lambda/\Lambda)\) 在 \(\lambda\) 中严格递减，而 \(h/(\mu - \lambda)\) 在 \(\lambda\) 中严格递增，\(\lambda^e\) 是 (2.29) 在 \([0, \mu)\) 中的唯一解。我们可以将 \(S(\lambda) := \delta \cdot h/(\mu - \lambda)\) 和 \(D(\lambda) := a(1 - \lambda/\Lambda)\) 分别解释为供给曲线和需求曲线，因此 \(\lambda^e\) 是供给曲线和需求曲线的交点，如图 2.22 所示。我们可以使用 (2.29) 来推导 \(\lambda^e\) 关于问题参数的显式表达式。首先我们注意到 (2.29) 等价于

\(a'(1 - \lambda/\Lambda') = h/(\mu - \lambda), \quad (2.30)\)

其中 \(a' := a - \delta\)，且 \(\Lambda' := [(a - \delta)/a]\Lambda\)。因此 \(\lambda^e\) 是二次方程的一个根

\(a'(\Lambda' - \lambda)(\mu - \lambda) = h\Lambda'.\)





![](img/704c4163085b3594b6cf3b05535f948a_81_0.png)

图 2.22 供给与需求曲线：均匀价值分布

该方程的两个根为

$$
\lambda = (\Lambda' + \mu \pm [(\Lambda' + \mu)^2 - 4\Lambda'(\mu h/a')^{1/2}]^{1/2})/2.
$$

由于 $\lambda^e < \mu$，所需的根是带负号的那个。即，

$$
\lambda^e = (\Lambda' + \mu - [(\Lambda' + \mu)^2 - 4\Lambda'(\mu h/a')^{1/2}]^{1/2})/2. \quad (2.31)
$$

#### 2.4.1 平衡到达率的稳定性

在经济理论中，供需均衡可能是稳定的，也可能是不稳定的。粗略地说，如果系统在受到扰动后倾向于回到均衡状态，则该均衡是稳定的。为了在当前语境下对稳定性和不稳定性给出精确解释，让我们考虑我们问题的动态版本。服务率 $\mu$ 与之前一样固定，但现在系统在一系列时间段上运行，标记为 $n = 0, 1, ...$。在第 $n$ 期间，到达率固定在某个特定值 $\lambda_n$，并且假设每个时间段持续足够长的时间，使系统能够达到稳态（近似）。到达率 $\lambda_n$ 在第 $n$ 期间使每位客户产生的成本等于 $h/(\mu - \lambda_n) + \delta$。客户对这一感知成本做出集体反应，通过调整下一期间的到达率，使该成本与单位时间获得的边际价值相等。即，$\lambda_{n+1}$ 是方程 $a'(1 - \lambda_{n+1}/\Lambda') = h/(\mu - \lambda_n) + \delta$ 在 $[0, \mu)$ 上的唯一解，或者等价地，

$$
a'(1 - \lambda_{n+1}/\Lambda') = h/(\mu - \lambda_n). \quad (2.32)
$$

![](img/704c4163085b3594b6cf3b05535f948a_82_0.png)

图 2.23 一个不稳定均衡

如果 \(\lambda_{n+1} = \lambda_n\)，则 \(\lambda_n = \lambda^*\)，并且个体最优到达率已达到。否则，该过程重复自身，将 $n$ 替换为 $n + 1$。如果对于每个初始值 \(\lambda_0, 0 \le \lambda_0 \le \lambda^*\)，当 \(n \rightarrow \infty\) 时 \(\lambda_n \rightarrow \lambda^*\)，那么我们称个体最优到达率 \(\lambda^*\) 是稳定的。否则，它被称为 *不稳定的*。（在经济理论和动态系统理论中，我们的稳定性定义对应于 *全局稳定性*。相比之下，*局部稳定性*将指仅当 \(\lambda_0\) 在 $\lambda^*$ 的某个邻域内时才发生收敛的情况。然而，我们的下一个结果表明，$\lambda_n$ 对某些 $\lambda_0$ 收敛到 $\lambda^*$ 当且仅当它对每个 $\lambda_0, 0 \le \lambda_0 \le \Lambda$ 收敛到 $\lambda^*$。也就是说，对于我们的问题，局部稳定性和全局稳定性是一致的。）

下一个定理在 Stidham [187] 中得到证明。

### 定理 2.8 个体最优到达率 $\lambda^*$ 是稳定的当且仅当 $\mu > \Lambda' = [(a - \delta)/a]\Lambda$。

因此，对于任何初始值 $\lambda_0$，当 $\mu < \Lambda'$ 时，序列 $\{\lambda_n, n \ge 0\}$ 发散（图 2.23），而当 $\mu > \Lambda'$ 时，序列 $\{\lambda_n, n \ge 0\}$ 收敛到 $\lambda^*$，如图 2.24 所示。图 2.23 和 2.24 的“蜘蛛网”图在微观经济理论中很常见，但这种分析并不常应用于排队模型。

定理 2.8 的一个应用是，如果服务能力 $\mu$ 相对于“调整后”的最大到达率 $\Lambda' = [(a - \delta)/a]\Lambda$ 过低，服务设施可能没有稳定的个体最优到达率。换句话说，特定的服务能力 $\mu$ 可能在过路费 $\delta$ 较高时产生稳定的个体最优到达率，但在较低时则不会。

在迄今为止的讨论中，我们允许过路费 $\delta$ 是任意的（受

![](img/704c4163085b3594b6cf3b05535f948a_83_0.png)

图 2.24 收敛到稳定均衡

条件 $\delta + h/\mu < a$）。然而，在社会优化问题中，系统运营商的目标是最大化净收益，

\(U(\lambda) - h\lambda/(\mu - \lambda)\)

在 $0 \le \lambda < \mu, \lambda \le \Lambda$ 上。在内部极大值的情况下，通过将过路费设置为等于外部效应（参见方程 (2.11)）来实现此目标，

\(\delta^* = h\lambda^*/(\mu - \lambda^*)^2, \quad (2.33)\)

其中 $\lambda^*$，即社会最优到达率，是最优性条件 (2.10) 的唯一解，在此情况下简化为

\(a(1 - \lambda/\Lambda) = h\mu/(\mu - \lambda)^2 . \quad (2.34)\)

我们想看看当 $\delta = \delta^*$ 时，稳态的必要且充分条件 $\mu > \lambda^*$ 是否满足。下一个定理也在 Stidham [187] 中得到证明。

### 定理 2.9 最优到达率 $\lambda^*$ 是带有 $\delta = \delta^* = h\lambda^*/(\mu - \lambda^*)^2$ 的稳定均衡，当且仅当 $\mu > [\Lambda + (h\Lambda/a)^{1/2}]/2$。

回顾我们已假设 $h/\mu < a$，以确保 $\lambda^* > 0$。假设 $\lambda \le h/a$。那么由于 $\mu > h/a$，我们有 $\mu > [\Lambda + (h\Lambda/a)^{1/2}]/2$ (> $\Lambda$)，因此 $\lambda^*$ 是一个稳定均衡。现在假设 $\Lambda > h/a$。那么 $\mu > [\Lambda + (h\Lambda/a)^{1/2}]/2$ 意味着 $\mu > h/a$；也就是说，稳态条件比 $\lambda^* > 0$ 的条件更强。在这种情况下，如果

\(h/a < \mu \le [\Lambda + (h\Lambda/a)^{1/2}]/2 ,\)

那么最优到达率 $\lambda^*$ 严格为正，但与 $\delta = \delta^*$ 形成不稳定均衡。

### 2.5 功率准则

我们提出了一个以净收益为最大化目标的模型，认为这个目标是捕捉吞吐量与延迟（等待时间）之间权衡的合理机制。作为替代方案，考虑以下绩效指标（待最大化）：

\(P(\lambda) := \frac{\lambda}{W(\lambda)}.\) (2.35)

我们称 \(P(\lambda)\) 为功率。注意，$P(\lambda)$ 是收益（吞吐量 $\lambda$）与成本（等待时间 $W(\lambda)$）的比率。收益成本比经常被提出作为调和冲突目标的决策工具，但其使用并非没有争议和陷阱。（参见下面的注释 7。）

让功率准则的最优到达率用 $\lambda^p$ 表示。即，$\lambda^p$ 求解以下问题：

\(\max_{\{\lambda: 0 \le \lambda < \mu\}} P(\lambda) .\) (2.36)

假设 $W(\lambda)$ 是可微的，并满足条件 (1) - (3)，我们在此重复以方便参考：

- 1. $W(\lambda)$ 在 $0 \le \lambda < \mu$ 上严格递增；
- 2. 当 $\lambda \uparrow \mu$ 时，$W(\lambda) \uparrow \infty$；
- 3. $W(0) = 1/\mu$。

由于对于所有 $0 < \lambda < \mu$ 都有 $P(\lambda) > 0$，并且当 $\lambda \to 0$ 和 $\lambda \to \mu$ 时 $P(\lambda) \to 0$，最优解总是位于可行域的内部：$0 < \lambda^p < \mu$。当然，内部解的必要条件是当 $\lambda = \lambda^p$ 时 $P'(\lambda) = 0$。由于

\(P'(\lambda) = \frac{W(\lambda) - \lambda W'(\lambda)}{(W(\lambda))^2} ,\)

$P'(\lambda) = 0$ 当且仅当

\(W(\lambda) - \lambda W'(\lambda) = 0 .\) (2.37)

### 注释 6

根据方程 (2.37)，对于线性等待成本函数 $G(\lambda) = h \cdot W(\lambda)$，最大功率在 _外部效应_ 等于 _内部效应_ 的点处达到。虽然这一特性很有趣，但其经济意义尚不清楚。

最优性必要条件的等价形式是

\(\frac{W(\lambda)}{\lambda} = W'(\lambda) ;\)

即，单位流量的平均等待时间等于边际等待时间。这一事实也很清楚，因为既然 $\lambda_p$ 最大化 $P(\lambda) = \lambda/W(\lambda)$，它也最小化 $W(\lambda)/\lambda$，即单位到达率的平均等待成本。

最大功率的必要条件也是充分条件吗？如果 $P(\lambda)$ 是凹的，那么答案是“是”。然而，如果没有对 $W(\lambda)$ 的额外条件，我们不能得出 $P(\lambda)$ 是凹的结论。（在 M/GI/1 排队模型的特殊情况下，它是凹的，其中

\(W(\lambda) = \frac{1}{\mu} + \frac{\lambda \beta}{\mu(\mu - \lambda)}\) , where \(\beta := \frac{\mathbf{E}[S^2]}{2(\mathbf{E}[S])^2}\) 。

参见本节末尾的练习 1。）

虽然 $P(\lambda)$ 一般不是凹的，但如果我们做出额外假设 $W(\lambda)$ 是严格凸的，我们可以证明 $P(\lambda)$ 是单峰的，这意味着必要条件 (2.37) 有一个唯一解，并且实际上是最大功率的充分条件。

### 定理 2.10 假设 $W(\lambda)$ 是可微的、严格凸的，并满足条件 _(1) – (3)_。那么 $\lambda^*$ 是 $[0, \mu)$ 上 _最优性条件_ _(2.37)_ 的唯一解。

**证明** 我们已经观察到 $\lambda^*$ 必须满足 (2.37)。为了验证 $P(\lambda)$ 的单峰性，注意 $W(\lambda)$ 的严格凸性意味着 $P'(\lambda)$ 的分子，即 $W(\lambda) - \lambda W'(\lambda)$，在 $\lambda$ 上严格递减。因此，当 $\lambda < \lambda^*$ 时 $P'(\lambda) > 0$，当 $\lambda = \lambda^*$ 时 $P'(\lambda) = 0$，当 $\lambda > \lambda^*$ 时 $P'(\lambda) < 0$。因此，当 $\lambda < \lambda^*$ 时 $P(\lambda)$ 严格递增，当 $\lambda > \lambda^*$ 时严格递减；也就是说，$P(\lambda)$ 是单峰的，其最大化器 $\lambda^*$ 因此是 (2.37) 的唯一解。

$W(\lambda)$ 严格凸的假设在许多排队模型中都满足，包括 M/GI/1 排队模型。（参见本节末尾的练习 2。）

图 2.25 图形地说明了这些事实。既然 $\lambda^*$ 最大化 $\lambda/W(\lambda)$，它也最小化 $W(\lambda)/\lambda$，这是连接原点与 $W(\lambda)$ 图上点 $(\lambda, W(\lambda))$ 的弦的斜率。但是，当弦与 $W(\lambda)$ 的图相切时，即当 $W'(\lambda)|_{\lambda=\alpha} = W(\alpha)/\alpha$ 时，该斜率在 $\lambda \in [0, \mu)$ 上被最小化。（在图 2.25 中，$\alpha := \min_{\lambda \in [0, \mu)} W(\lambda)/\lambda = 1/P(\lambda^*)$。）

将功率准则规定的到达率 $\lambda^p$ 与基于确定性奖励和线性等待成本模型的系统最优和个体最优到达率 $\lambda^*$ 和 $\lambda^c$ 进行比较是很有趣的。特别是，对于 M/M/1 排队模型，注意 $\lambda^p = \mu/2$，因此 $\lambda^p = \lambda^* = \mu - \sqrt{\mu h/r}$ 当且仅当 $h/r = \mu/4$，且 $\lambda^p = \lambda^c = \mu - h/r$ 当且仅当 $h/r = \mu/2$。

### 注释 7 功率准则采用 _收益成本比_ 的形式。在经济理论中，众所周知，最大化收益与成本的比率可能导致在某些问题情境下与直觉和常识不一致的决策。特别是，当像在当前



![](img/704c4163085b3594b6cf3b05535f948a_86_0.png)

context, the benefits and costs do not accrue to the same entity. Note that \(\lambda\) is a measure of benefit (per unit time) to the system operator or (in the case of social optimality) to the collective of all customers, whereas \(W(\lambda)\) is a cost incurred by *each* customer. By contrast, a benefit-cost ratio in which both benefit and cost are measured per unit time and accrue to the same entity would be
\[\frac{\text{throughput per unit time}}{\text{waiting cost per unit time}} = \frac{\lambda}{L(\lambda)} = \frac{\lambda}{\lambda W(\lambda)} = \frac{1}{W(\lambda)}\)
which is maximized by setting \(\lambda = 0\): a not-very-interesting result.

### 2.5.0.1 练习

- 1. 证明在稳态 \(M/GI/1\) 排队中，\(P(\lambda)\) 严格凹。
- 2. 证明在稳态 \(M/GI/1\) 排队中，\(W(\lambda)\) 严格凸。

#### 2.5.1 广义功率准则

功率的定义（2.35）意味着吞吐量与延迟之间存在特定的权衡。然而，不同的系统运营商对吞吐量和延迟的相对敏感度可能不同。为了适应此类差异，多位作者提出了广义功率准则，其中原始功率定义被替换为

\[P(\lambda) := \frac{\lambda^\alpha}{W(\lambda)} . \quad (2.38)\]

此处参数 \(\alpha > 0\) 是权重因子，系统管理员可利用它在吞吐量与平均等待时间之间实现所需的权衡。

与特例 \(\alpha = 1\)（已在上文讨论）一样，对所有 \(0 < \lambda < \mu\) 均有 \(P(\lambda) > 0\)，且当 \(\lambda \to 0\) 和 \(\lambda \to \mu\) 时，\(P(\lambda) \to 0\)。因此，最优解始终位于可行域内部：\(0 < \lambda^p < \mu\)。内部解的必要条件是 \(\lambda = \lambda^p\) 时 \(P'(\lambda) = 0\)。由于

\[P'(\lambda) = \frac{\lambda^{\alpha-1}}{(W(\lambda))^2} \left( \alpha W(\lambda) - \lambda W'(\lambda) \right) ,\]

\(P'(\lambda) = 0\) 当且仅当

\[\alpha W(\lambda) - \lambda W'(\lambda) = 0 . \quad (2.39)\]

**备注 8** 对于线性等待成本函数 \(G(\lambda) = h \cdot W(\lambda)\)，最大广义功率在外部效应等于 \(\alpha\) 倍内部效应的点处取得。因此，在广义功率准则中选择参数 \(\alpha\)，实际上就是在为线性等待成本函数的情况选择外部效应与内部效应的比率。

同样，我们想知道必要条件（2.37）在何时也是充分条件。请注意，若 \(W(\lambda)\) 为凸函数且 \(\alpha < 1\)，则 \(\alpha W(\lambda) - \lambda W'(\lambda)\) 在 \(\lambda\) 中严格递减，因此（2.37）有唯一解 \(\lambda = \lambda^p\)。然而，当 \(\alpha > 1\) 时，除非对 \(W(\lambda)\) 作进一步假设，否则无法确立充分性。

例如，考虑服务速率为 \(\mu\) 的 \(M/M/1\) 排队的特例，此时

\[P(\lambda) = \lambda^\alpha (\mu - \lambda) ,\]

因此

\[P'(\lambda) = \lambda^{\alpha-1} \left( \alpha \mu - (\alpha + 1)\lambda \right) ,\]

故必要条件 \(P'(\lambda) = 0\) 有唯一解

\[\lambda = \left( \frac{\alpha}{\alpha + 1} \right) \mu , \quad (2.40)\]

这 *事实上* 即为最优到达率 \(\lambda^p\)。请注意，在此特例中，无论 \(\alpha\) 取何值，必要条件始终有唯一解，尽管除非 \(\alpha \le 1\)，否则 \(P(\lambda)\) 并非凹函数。

#### 2.5.2 广义功率准则作为净收益准则的特例

请注意，最大化（2.38）定义的 \(P(\lambda)\) 等价于最大化

\[\ln(P(\lambda)) = \alpha \ln(\lambda) - \ln(W(\lambda)) . \quad (2.41)\]

该目标函数符合我们净收益模型的一般形式，采用对数效用函数

\[U(\lambda) = \alpha \ln(\lambda) , \tag{2.42}\]

以及单位时间等待成本

\[H(\lambda) = \lambda G(\lambda) = \ln(W(\lambda)) . \tag{2.43}\]

因此，每位客户的等待成本形式为

\[G(\lambda) = \frac{\ln(W(\lambda))}{\lambda} .\]

由于 \(\ln(\cdot)\) 是凹函数、递增且可微的，因此（2.42）定义的效用函数满足我们的默认条件。等待成本函数 \(G(\lambda) = H(\lambda)/\lambda\) 的默认假设是其可微且严格递增。当且仅当

\[\ln(W(\lambda)) < \frac{\lambda W'(\lambda)}{W(\lambda)} , \lambda \ge 0 . \tag{2.44}\]

时，此结论才成立。因此，在条件（2.44）下，（广义）功率准则完全可以被视为我们净收益准则的特例。

然而，请注意，假设 \(H(\lambda) = \lambda G(\lambda)\) 为凸函数——我们在净收益模型的许多结果中需要此假设——未必成立。\(H(\lambda) = \ln(W(\lambda))\) 的凸性等价于 \(W(\lambda)\) 的对数凸性——这是比 \(W(\lambda)\) 仅具凸性更强的性质。例如，再次考虑服务速率为 \(\mu\) 的 \(M/M/1\) 排队，此时

\[\ln(W(\lambda)) = \ln((\mu - \lambda)^{-1}) = -\ln(\mu - \lambda) ,\]

在 \(\lambda\) 中为凸函数。

请注意，由于 \(H(0) = 0\)，\(H(\lambda)\) 的凸性（即 \(W(\lambda)\) 的严格对数凸性）意味着 \(G(\lambda) = H(\lambda)/\lambda\) 严格递增，亦即条件（2.44）成立。

因此，若 \(W(\lambda)\) 为对数凸函数，则净收益最大化问题的所有默认假设均成立：（2.41）等价于功率最大化问题。剩下的问题：

从净收益准则的角度来看，功率准则所隐含的特定效用函数和等待成本函数（参见（2.42）和（2.43））有多现实？

当然，要求对数效用函数非常具体，但它确实满足我们对效用函数的默认假设。然而，假设 \(H(\lambda) = \ln(W(\lambda))\) 相当限制。请注意，这意味着 \(G(\lambda) = f(W(\lambda), \lambda)\)，其中

\[f(w, \lambda) := \frac{\ln w}{\lambda} , w > 0 , 0 < \lambda < \mu .\]

因此，对于固定的 \(\lambda\)，客户对延迟的敏感度仅取决于其平均等待时间 \(W(\lambda)\)。等待时间的高阶矩无关紧要。此外，随着平均等待时间增加，边际敏感度降低（因为对数是凹函数）。最后，对于固定的 \(w\)，随着 \(\lambda\) 增加，对延迟的敏感度降低。同样，这些假设相当限制，甚至违反直觉。

我们的结论是，在采用功率准则之前，应当意识到其在标准效用理论视角下所具有的非传统行为含义。

### 2.6 竞标优先权

考虑个体优化问题的以下变体。个体优化客户不再支付固定过路费 \(\delta\) 进入系统，而是向系统控制器提交竞标，并按竞标大小的递减顺序接受服务。本节考虑该模型的一个特例。

我们考虑一个稳态 \(M/M/1\) 排队，服务速率为 \(\mu\)，线性效用函数 \(U(\lambda) = r - \lambda\)，以及线性等待成本，其中 \(h = \text{在系统中等待的单位时间成本}\)。也就是说，每个加入的客户获得固定奖励 \(r\)，并在系统中以每单位时间 \(h\) 的速率承担等待成本。然而，现在决定加入的客户可以提供付款以购买优先权。加入的客户将排在所有付款较小的客户之前，包括正在服务的客户。也就是说，当付款更高的客户加入时，正在服务的客户会被抢占。被抢占客户的服务将在系统中不再有付款更大的客户的下一时间点从中断处恢复。如常，我们假设到达的客户无法观察系统状态（即，系统中存在的客户数量及其付款情况），而是根据对系统参数 \(\mu, r, \text{和 } h\) 的了解来做出加入和付款决策。

我们将刻画个体最优加入概率及其相关的付款分布，并将由此产生的到达率与社会最优到达率 \(\lambda^*\) 进行比较。如前所述，\(\lambda^*\) 最大化社会福利，即单位时间的总体预期净收益 \(B(\lambda) = \lambda(r - hW(\lambda))\)。如同先前讨论的拥堵过路费一样，客户的付款仅作为转移支付；设施运营商收取付款，然后将其平均重新分配给所有潜在到达者。因此，它们对社会福利没有影响。另请注意，由于服务时间分布为指数分布，系统中每位客户的剩余服务时间具有相同的（指数）分布。因此，服务顺序对 \(W(\lambda)\)（即所有加入客户在系统中的平均等待时间）没有影响，其因此由

\( W(\lambda) = \frac{1}{\mu - \lambda} ,\)

给出，如同先进先出队列规则的情况。为简化分析，让我们



假设 $r > h/\mu$，因此 $\lambda^*$ 是 $[0, \mu)$ 中一阶最优条件 $B'(\lambda) = 0$ 的（唯一）解，或者说，

$$r = h(W(\lambda) + \lambda W'(\lambda)) = \frac{h\mu}{(\mu - \lambda)^2}.$$ (2.45)

现在令 $a$ 表示加入概率，$\{F(x), x \ge 0\}$ 表示加入客户提供的付款的累积分布函数。暂且假设 $F(0) = 0$，且 $F(x)$ 在区间 $[0, x_{max})$ 上是连续且严格递增的，其中 $x_{max} > 0$ 且 $F(x_{max}) = 1$。（事实证明，这些假设没有损失一般性，正如我们稍后将看到的。）

我们寻求一个个体最优对 $(a, F(x), x \ge 0)$。首先，对于给定的（任意）到达率 $\lambda$，我们将考虑加入系统的客户的均衡行为。纳什均衡的主导属性——即没有客户有动机单方面偏离——要求所有此类客户的预期净收益应相同。令 $W_z(\lambda)$ 表示加入并支付 $x$ 的客户在系统中的预期等待时间。此类客户的预期净收益为 $r - (x + hW_z(\lambda))$。因此，对于某个常数 $K$，

$$r - (x + hW_z(\lambda)) = K, \quad \text{for all } x \in [0, x_{max}].$$ (2.46)

特别是，

$$r - hW_0(\lambda) = K.$$ (2.47)

现在让我们计算 $W_0(\lambda)$。回顾 $\lambda$ 是客户加入系统的速率。首先注意，支付零费用的加入客户会排在队尾，并一直待到其服务完成。（假设 $F(0) = 0$ 确保了另一位客户提供零付款的概率为零。）如果它加入时有 $n$ 位客户在场，那么其在系统中的等待时间分布为 $n+1$ 个忙碌期之和，这些忙碌期由每位 $n$ 位客户的服务期间以及其自身服务期间的到达产生。这些忙碌期的每一个预期持续时间为 $1/(\mu - \lambda)$，而到达时在场客户的预期数量（使用 PASTA）为 $L(\lambda) = \lambda/(\mu - \lambda)$。因此，

$$W_0(\lambda) = \left(\frac{\lambda}{\mu - \lambda} + 1\right) \frac{1}{\mu - \lambda} = \frac{\mu}{(\mu - \lambda)^2}.$$ (2.48)

为了推导 $x_{max}$ 和 $F(x)$，首先注意 (2.46)、(2.47) 和 (2.48) 蕴含

$$W_z(\lambda) = W_0(\lambda) - \frac{x}{h} = \frac{\mu}{(\mu - \lambda)^2} - \frac{x}{h}.$$ (2.49)

特别是，支付 $z = h\mu/(\mu - \lambda)^2 - 1/\mu$ 的客户等待时间为 $W_z(\lambda) = 1/\mu$ 时间单位。但是，无论其付款多少，加入客户必须至少等待 $1/\mu$ 时间单位，因为这是其预期服务时间。因此，没有客户会有动机支付超过此金额，我们得出

$$
x_{max} = h \left( \frac{\mu}{(\mu - \lambda)^2} - \frac{1}{\mu} \right) . \quad (2.50)
$$

（请注意，这只是支付零费用的客户在队列中花费时间的成本，即通过进行正付款可以节省的最大等待成本。）

现在，我们用于推导 \(W_0(\lambda)\) 显式表达式的相同论证可以应用于得出

$$
W_x(\lambda) = \frac{\mu}{(\mu - \lambda(1 - F(x)))^2} , \quad (2.51)
$$

对于任意到达率 \(\lambda\) 和付款分布 \(F(x)\)。这是因为支付 $x$ 的客户必须等待所有在场且支付超过 $x$ 的客户，以及在其服务期间所有支付超过 $x$ 的到达所产生的忙碌期。此类客户的到达率为 $\lambda(1 - F(x))$。由此 (2.51) 和 (2.49) 得出

$$
\begin{aligned}
\lambda(1 - F(x)) &= \mu - \sqrt{\frac{\mu}{W_x(\lambda)}} \\
&= \mu - \sqrt{\frac{h\mu}{\frac{h\mu}{(\mu - \lambda)^2} - x}} .
\end{aligned} \quad (2.52)
$$

现在让我们将注意力转向 $\lambda^*$，即 $\lambda$ 的均衡值。为了使所有客户（无论是加入还是不加入）达到纳什均衡，我们必须有 $K=0$，因为不加入的客户的净收益为零。因此，由 (2.47) 可知 $\lambda^*$ 必须满足

$$
r = hW_0(\lambda) .
$$

由此结果以及方程 (2.45) 和 (2.48) 可知 $\lambda^* = \lambda^e$。我们得出结论，个体客户，在拥有支付抢占式优先权的选项后，若任其自行决定，将达到社会最优到达率。这一结果与没有优先付款的系统中发生的情况形成鲜明对比，在该系统中，个体最优到达率严格大于社会最优到达率，并且有必要征收拥堵费以诱导客户表现最优。

以下是对此结果的直观解释。由 (2.46) 可知 $\lambda^*$ 满足

$$
x + hW_x(\lambda^e) = hW_0(\lambda^e) , \text{ for all } x \in [0, x_{max}] . \quad (2.53)
$$

现在，由于支付零费用的客户会排在队尾并一直待到其服务完成，因此该客户不会对其他客户造成外部影响（以额外等待成本的形式）。也就是说，它承担了其加入决策的全部社会成本（内部成本加外部影响）。另一方面，由于服务时间服从指数分布且队列规则为抢占式恢复，服务顺序对社会福利没有影响。因此，每位加入客户造成的社会成本与其付款无关，因而等于 $hW_0(\lambda)$。现在，支付 $x$ 的客户等待 $W_x(\lambda)$ 时间单位，其产生的成本贡献 $hW_x(\lambda)$ 给社会成本。差值 $h[W_0(\lambda) - W_x(\lambda)]$ 表示该客户对其他客户施加的外部影响。但 (2.53) 蕴含该表达式等于 $x$，因此在均衡中，每位加入客户支付的金额正好等于其外部影响，这解释了为什么客户的个体优化行为是社会最优的。

### 2.6.1 优先付款分布的显式解

方程 (2.52) 给出了当到达率等于 $\lambda$ 时优先付款均衡分布的显式表达式。如果到达率也处于均衡状态——即 $\lambda = \lambda^* = \lambda^e$——则由 (2.45) 和 (2.52) 可知 $F(x) \equiv \tilde{F}(x)$，且

\(\tilde{F}(x) = \frac{\sqrt{\frac{h\mu}{r-x}} - \sqrt{\frac{h\mu}{r}}}{\mu - \sqrt{\frac{h\mu}{r}}}, x \in [0, x_{max}] .\) (2.54)

请注意 $\tilde{F}(0) = 0$ 且 $\tilde{F}(x)$ 在 $[0, x_{max}]$ 上是连续且严格递增的（正如我们所假设的）。此外，由方程 (2.50) 和 (2.45) 可知 $x_{max} = r - h/\mu$。

均衡出价分布 $\tilde{F}(x)$ 在图 2.26 中绘制，适用于 $r = 50, h = 1, \mu = 1$ 的情况。值得注意的是，大约 80% 的出价在最大出价 $x_{max}$ 的 20% 范围内。

### 2.7 尾注

## 第 2.1 节

本节介绍的到达率选择基本模型是第 1 章第 1.2 节中讨论的具有确定性奖励和线性等待成本的简单 $M/M/1$ 模型的推广。

效用（或价值）作为到达率的凹函数的假设贯穿于排队优化文献。Mendelson [143] 为公司中的计算机设施开发了一个排队模型，其中该设施对公司的总价值被假设为单位时间内到达（并处理）的作业数量的凹函数。（另见 Dewan 和 Mendelson [54] 以及 Stidham [187]。）Mendelson 引用 Sharpe [176] 作为计算机设施模型中这一假设的来源。递减边际效用（即凹效用函数）也是经典决策理论和微观经济学中的标准假设。在通信网络模型中，通常假设每个用户或应用



![](img/704c4163085b3594b6cf3b05535f948a_93_0.png)

## 图 2.26 平衡出价分布图

其效用函数在其分配带宽方面是凹的（即，每单位时间传输的消息/数据包/字节数）。Shenker [179] 使用术语 *弹性需求* 来指代此类用户或应用。另见 Kelly [105]。（但请注意，此处的“弹性”与古典微观经济学中的含义不同。）

个人优化与社会优化之间的区别，是由 Naor [151] 在一篇开创性论文中引入的，该论文研究了具有确定性回报和线性等待成本的 M/M/1 排队系统的控制问题。如第 1 章尾注所述，Edelson 和 Hildebrand [59] 在设计环境下研究了同一模型，并表明社会最优到达率与设施最优到达率一致。然而，他们并未明确比较个人优化与社会优化。Stidham [185] 进行了此比较，并给出了外部效应的显式表达式。据我所知，关于一般凹效用函数的设施最优到达率及其与社会最优到达率的比较的材料是新的。

### 第 2.3 节

在排队控制模型中，潜在到达客户具有独立同分布（i.i.d.）随机回报的假设由 Miller [147] 和 Cramer [47] 提出，并由 Lippman [132]、Lippman 和 Stidham [131]、Stidham [183] 以及 Johansen 和 Stidham [100] 扩展。在设计模型的背景下，随机回报的历史较短。Dewan 和 Mendelson [144] 指出了凹效用（价值）函数与随机回报之间的联系，前提是对回报分布施加限制性假设。本节将其扩展到一般回报分布的内容是新的。

据我所知，关于重尾回报分布及其对设施优化影响的分析此前未在文献中出现过。

关于重尾的一个良好参考文献是 Embrechts 等人 [61]。我们对重尾分布的定义与他们的一致；文献中还有其他定义。

有关尾部呈规则变化的分布 \(F\) 满足 \(\lim_{x \to \infty} x \bar{F}(x) = \infty\) 的证明（示例 2），请参见 [61] 第 568 页的提议 A3.8。

关于 Peter and Paul 分布的参考文献，请参见 Embrechts 等人 [61]。

### 第 2.4 节

本节材料基于 Stidham [187]。

### 第 2.5 节

Kleinrock [114] 引入了 *功率* 的概念，作为通信系统中吞吐量与延迟之间权衡的度量。功率和广义功率在通信文献中继续广受欢迎。

### 第 2.6 节

本节的模型和结果源自 Hassin [85]，并补充了 Stidham [188] 的材料。

## 动态自适应算法：稳定性与混沌

本章专注于在单设施、单类排队系统中寻找平衡或最优到达率和价格的动态算法。我们在第 2 章中介绍了这一主题，在那里提出了一种在离散时间点调整到达率的简单动态算法，并表明它要么收敛到平衡到达率（*稳定性*），要么发散（*不稳定性*），具体取决于模型中经济和结构参数的取值。在本章中，我们将扩展这一主题，并考虑离散时间和连续时间中的各种动态算法。

在介绍基本模型（第 3.1 节）后，我们扩展（在第 3.2 节）第 2 章的离散时间动态系统算法，以允许 *自适应预期*，即客户基于当前价格和先前预测的凸组合来预测未来价格。我们给出了平衡流量分配局部和全局稳定性的条件。我们表明，当平衡不稳定时，该算法可能导致混沌行为。也就是说，价格和到达率可以遵循非周期轨道，这些轨道看起来完全是随机的。第 3.2.1 节介绍了关于多周期模型中价格和到达率序列的稳定性、不稳定性和混沌行为的基本结果。这些结果中的大部分是将动态系统理论中的定理应用于我们的模型。然后，这些结果在第 3.2.2 节中以均匀价值分布的稳态 M/GI/1 排队系统为例进行了说明。我们展示了系统稳定、不稳定或表现出混沌行为的参数取值范围，并给出了一个数值示例（一个 M/M/1 排队系统）。我们在第 3.2.3 节总结了基本离散时间动态模型的结果。

在第 3.3 节中，我们简要讨论了离散时间算法的变体，其中客户预测未来到达率而非价格，和/或预测基于当前到达率而非价格。

第 3.4 节和第 3.5 节介绍并分析了连续时间动态自适应算法，其中价格或到达率根据微分方程而非差分方程连续演变。在这里，我们使用动态系统理论中的 Lyapunov 函数概念，表明这些算法收敛到平衡价格或到达率，与系统参数的取值无关。特别是，混沌行为是不可能的。

### 3.1 基本模型

我们的基本模型是在第 2 章中介绍的单设施模型。为方便起见，我们在此总结模型要素。我们考虑由以下要素定义的服务设施：

- 到达率 \(\lambda\) – 实际进入系统的客户平均每单位时间数量（决策变量）；
- 到达率为 \(\lambda\) 时每单位时间获得的（总）效用 \(U(\lambda)\)；
- 每位客户的平均等待成本 \(G(\lambda)\)；
- 每位进入客户支付的入场费或过路费 \(\delta\)。

\(\lambda\) 的可行取值集记为 \(A\)。我们的默认假设是 \(A = [0, \infty)\)。效用函数 \(U(\lambda)\) 在 \(\lambda \in A\) 上严格递增、可微且严格凹。等待成本函数 \(G(\lambda)\) 在 \([0, \infty]\) 上取值，并在 \(\lambda \in A\) 上单调递增且可微。过路费与等待成本之和构成入场的 *全价*：\(\pi = \delta + G(\lambda)\)。

我们的主要兴趣在于假设给定的固定过路费（或在某些情况下为时变过路费）下，个体优化客户的平衡到达率和平衡全价。通常，我们可以通过假设设施运营商可以设定过路费以实现这些目标，将我们的结果扩展到社会和设施最优性。

客户是自我优化的。一名潜在到达客户若寻求最大化其净收益，当其服务价值超过入场价格时，有动机加入系统。然而，客户在决定是否加入之前无法观察系统中的拥堵情况。因此，他们在进入之前不知道等待成本 \(G(\lambda)\)，也不知道入场价格 \(\pi = \delta + G(\lambda)\)。我们假设客户会对入场价格 \(\pi\) 形成一个估计或预测 \(\hat{\pi}\)，并基于此预测价格做出加入/放弃决定。（我们将稍后讨论形成此预测的可能机制。）因此，潜在到达客户加入系统的充要条件是其服务价值超过预测价格 \(\hat{\pi}\)。

因此，由此产生的到达率，记为 \(\lambda(\hat{\pi})\)，是在 \([0, \infty)\) 中满足以下条件的唯一解，

```
\(U'(\lambda) \le \hat{\pi},\)
\(U'(\lambda) = \hat{\pi}, \text{ if } \lambda > 0 .\)
```

因此，加入客户实际经历的全价为 \(\pi = \delta + G(\lambda(\hat{\pi}))\)。如果 \(\hat{\pi} = \pi\)——即预测价格等于实际价格——那么 \(\pi\) 是一个纳什均衡（针对个体优化客户），因为没有客户有动机单方面偏离预测 \(\hat{\pi} = \pi\)（及其基于此的加入/放弃决定）。

因此，平衡价格（记为 \(\pi^e\)）满足以下方程

```
\(\pi^e = \delta + G(\lambda(\pi^e)) . \quad (3.1)\)
```





### 3.2 离散时间动态自适应模型

For \(\lambda = \lambda(\pi^e)\), we therefore have (by the definition of \(\lambda(\tilde{\pi})\))

```
U'(\lambda) \le \delta + G(\lambda) , \qquad (3.2)
U'(\lambda) = \delta + G(\lambda) , \text{ if } \lambda > 0 . \qquad (3.3)
```

It follows that \(\lambda(\pi^e) = \lambda^e\), the unique solution to the equilibrium equations for an individually optimal arrival rate (cf. Section 2.1.1 of Chapter 2).

Now, following the approach introduced in Chapter 2, we consider a dynamic model in which the service facility operates over a succession of discrete time periods labeled \(n = 0, 1, \dots\) . Let \(\hat{\pi}^{(n)}\) denote the predicted price for period \(n\), \(n = 0, 1, \dots\) . The resulting arrival rate in period \(n\) is given by \(\lambda^{(n)} = \lambda(\hat{\pi}^{(n)})\). The arrival rate \(\lambda^{(n)}\) in turn induces the actual price \(\pi^{(n)} = \delta + G(\lambda^{(n)})\). Observing this price, the customers then collectively form a prediction \(\hat{\pi}^{(n+1)}\) of the price in the next period, \(\pi^{(n+1)}\), using a convex combination of the current price \(\pi^{(n)}\) and the previous estimate \(\hat{\pi}^{(n)}\), viz.

```
\tilde{\pi}^{(n+1)} = (1 - \omega)\tilde{\pi}^{(n)} + \omega \pi^{(n)}, \qquad (3.4)
```

where \(\omega \in (0, 1]\).

The prediction (3.4) is an exponential-smoothing forecast of \(\pi^{(n+1)}\), based on past prices \(\pi_0, \dots, \pi^{(n)}\), under what is known as *adaptive expectations* in the economics literature. In the boundary case, \(\omega = 1\), we have \(\hat{\pi}^{(n+1)} = \pi^{(n)}\) and hence

```
\lambda^{(n+1)} = \lambda(\pi^{(n)}) = \lambda(\delta + G(\lambda^{(n)})) ,
```

which is the general form of the difference equation governing the dynamic model that we studied in Chapter 2. This is generally referred to as *static expectations* in the economics literature. In the general case of adaptive expectations (\(\omega \in (0, 1]\)) we shall find it more convenient to work with a recursion in the predicted prices such as (3.4) than with a recursion in the arrival rates.

### Remark 1

The static-expectations model is naive in several regards. For one it assumes that each customer ignores the presence of others acting in the same manner. During periods when arrivals are frequent, customers predict that the high waiting cost will persist and thus they tend to elect not to enter during the next period, producing a period of low utilization with a corresponding low waiting cost. This then triggers a surge of arrivals in the subsequent period as customers overreact to the low price. Since there is no learning process involved, this pattern tends to repeat itself in periodic swings about the equilibrium.

In an attempt to rectify these shortcomings, the adaptive expectations model allows customers to learn from and correct for past errors. By rewriting (3.4) as

```
\hat{\pi}^{(n+1)} - \hat{\pi}^{(n)} = \omega(\pi^{(n)} - \hat{\pi}^{(n)}) , \quad (3.5)
```

one readily sees the dampening effect that adjustments have on the observed prediction error \(\pi^{(n)} - \hat{\pi}^{(n)}\) in period \(n\). As we shall see later, however, this quantitative dampening may be accompanied by a qualitative *destabilization*, in which the swings about the equilibrium are wildly erratic and apparently random *(chaotic)*.

- The material in this section is taken from Rump and Stidham [170], in which one may find proofs of the results, which are quite technical. The reader who is interested in a brief verbal summary of the results is referred to Section 3.2.3.

Since each successive forecast, \(\hat{\pi}^{(n)}\), seeks to predict the price, \(\pi^{(n)} = \delta + G(\lambda(\hat{\pi}^{(n)}))\), we can view this dynamic pricing process as an equilibrium-seeking pricing algorithm governed by the first-order nonlinear difference equation,

```
\hat{\pi}^{(n+1)} = \hat{\Pi}(\hat{\pi}^{(n)}) , \quad (3.6)
```

where

```
\hat{\Pi}(\hat{\pi}) := (1 - \omega)\hat{\pi} + \omega H\Pi(\hat{\pi}) , \quad (3.7)
```

```
H\Pi(\hat{\pi}) := \delta + G(\lambda(\hat{\pi})) . \quad (3.8)
```

Consider a fixed point solution of the map \(\hat{\Pi}(\cdot)\), that is, a value of \(\hat{\pi}\) such that

```
\hat{\pi} = \hat{\Pi}(\hat{\pi}) .
```

It follows from (3.7) and (3.8) that

```
\hat{\pi} = \hat{\Pi}(\hat{\pi}) = \delta + G(\lambda(\hat{\pi})) ,
```

that is, \(\hat{\pi}\) is also a fixed point of the map \(\Pi(\cdot)\) and, by (3.1), an equilibrium price, that is, \(\hat{\pi} = \pi^*\). Note that \(\Pi(\hat{\pi})\) is nonincreasing, since we have assumed that \(U'(\lambda)\) is nondecreasing and \(G(\cdot)\) is nondecreasing. Thus, the equilibrium price, \(\pi^*\), is the unique fixed point of both \(\hat{\Pi}\) and \(\Pi\).

Returning to the dynamic algorithm, observe that, based on the comparison between the value of service and the prediction \(\hat{\pi}^{(n)}\) of the price in period \(n\), the customers adjust their service demand (arrival rate) for that period. The quantity of service demanded, that is, the resulting arrival rate \(\lambda^{(n)}\) is given by

Here \(D^{-1}(\cdot) := \lambda(\cdot)\) may be interpreted as the inverse demand curve from standard economic theory. Using this relation we can rewrite the price during period \(n\) as a function of the predicted price for period \(n\) as follows:

```
\pi^{(n)} = \delta + G(\lambda(\hat{\pi}^{(n)})) = S(D^{-1}(\pi^{(n)})) , \quad (3.9)
```

where \(S(\cdot) := \delta + G(\cdot)\) may be interpreted as the supply curve. When the system is in economic equilibrium, the predicted and actual prices coincide, so that

```
\pi^{(n)} = S(D^{-1}(\pi^{(n)})) ,
```

or, equivalently,

```
S^{-1}(\pi^{(n)}) = D^{-1}(\pi^{(n)}) .
```

That is, supply equals demand.

### Remark 2

Note that the behavior of the service facility is demand driven by the customers’ decisions, as opposed to the production markets frequently analyzed in the economic literature, which are supply driven. In a supply-driven market the quantity supplied to the market \(S^{-1}(\hat{\pi}^{(n)})\) is based on the supplier’s price predictions \(\hat{\pi}^{(n)}\). This quantity then determines demand, and the price set by the market, \(\pi^{(n)} = D(S^{-1}(\hat{\pi}^{(n)}))\), is the marginal value at the demand level.

#### 3.2.1 Stability, Instability, and Chaos

We now study the asymptotic behavior of the dynamical system (3.6) about the unique fixed-point equilibrium. In particular, we seek to develop conditions for equilibrium stability, i.e., asymptotic convergence of the algorithm to the equilibrium. More precisely, the equilibrium price, \(\pi^e\), is called locally stable (or simply stable) if \(\hat{\pi}^{(n)} \to \pi^e\) for all \(\hat{\pi}^{(0)}\) in a neighborhood of \(\pi^e\). It is called globally stable if the algorithm converges for all starting prices, \(\hat{\pi}^{(0)}\). We shall also study the dynamics about an unstable equilibrium, i.e., the behavior of the algorithm when it diverges.

In this section and the immediately following section, we shall focus attention on single-server queues in which the waiting cost (and other induced measures) depend on an additional service-capacity parameter, \(\mu\). In applications to classical queueing models, such as the \(M/GI/1\) queue operating in steady state (cf. the model in Section 3.2.2), \(\mu\) is the service rate of the single server (the reciprocal of the average service time). To denote explicitly the dependence on \(\mu\), we shall often append \(\mu\) as a subscript to the economic and structural measures and write, for example, \(G_{\mu}(\cdot)\), \(\Pi_{\mu}(\cdot)\), \(\Pi_{\mu}^e(\cdot)\), \(\pi_{\mu}^e\), and \(\bar{\pi}_\mu\).

We shall restrict our attention to the special case where the utility function, \(U(\lambda)\), is induced by a probabilistic reward-threshold joining rule on the part of customers with i.i.d. service values with distribution function, \(F(r) = P\{R \le r\}, r \ge 0\). (See Section 2.3 of Chapter 2.)

We make the following assumptions:

- for each fixed \(\mu > 0\), \(G_{\mu}(\lambda)\) is strictly increasing in \(\lambda \in [0, \mu)\), \(G_{\mu}(0) > 0\), \(\lim_{\lambda \uparrow \mu} G_{\mu}(\lambda) = \infty\), and \(G_{\mu}(\lambda) = \infty\) for \(\lambda \ge \mu\);
- for each fixed \(\lambda \ge 0\), \(G_{\mu}(\lambda)\) is strictly decreasing in \(\mu > \lambda\);
- \(G_{\mu}(\cdot, \cdot) \in C^3\) as a function of \((\lambda, \mu)\) for \(0 \le \lambda < \mu\);
- \(F\) is strictly increasing and \(F \in C^3\) in its support, \(\mathcal{R} = [d, a]\).

These assumptions are satisfied, for example, in the steady-state \(M/GI/1\) model with linear waiting cost which we introduce in the following section. (The last two assumptions are not required for all our results, but are imposed here to avoid technicalities and simplify the exposition.)

### Theorem 3.1

A noninterior price equilibrium, \(\pi_{\mu}^e \notin (d, a)\), is globally stable.




此外，在第一步之后，全局收敛到均衡是单调的。

鉴于此结果，我们今后将关注内部均衡的情况，\(\pi_\mu^* \in (d, A)\)。我们做出两个假设以确保这种情况。为了使 \(\pi_\mu^* < a\)，我们要求 \(\delta + G_\mu(0) < a\)。（也就是说，至少有一些客户有加入设施的动机。）这意味着 \(\delta < a\)，并对允许的服务速率施加一个下界 \(\underline{\mu}\)，因为 \(G_\mu(\lambda)\) 在 \(\mu\) 中是递减的。（如果最大服务值 \(a\) 是无限的，则 \(\underline{\mu} := 0\)。）同样，为了使 \(\pi_\mu^* > d\)，我们要求 \(\delta + G_\mu(A) > d\)，以便动机不会大到所有潜在到达者都决定加入。对于 \(\delta < d\) 和 \(\mu > A\)，这一要求对允许的服务能力施加一个上界 \(\bar{\mu}\)，因为 \(G_\mu(A)\) 在 \(\mu\) 中是递减的。否则，不需要这个上界，我们令 \(\bar{\mu} = \infty\).

## Theorem 3.2
存在一个 \(\mu_g \ge 0\)，使得如果 \(\mu > \mu_g\)，那么 \(\pi_\mu^*\) 在静态和自适应预期（\(\omega \in (0, 1)\)）下都是全局稳定均衡。

## Remark 3
这是一个充分条件。它并不意味着当 \(\mu < \mu_g\) 时均衡不稳定。它仍然可能是稳定的，但不是全局稳定。

从现在起，我们将关注算法（3.6）在内部均衡附近的局部行为。众所周知，如果 \(|\frac{\partial}{\partial \pi} \Pi_\mu(\pi_\mu^*)| < 1\)（\(|\frac{\partial}{\partial \pi} \Pi_\mu(\pi_\mu^*)| > 1\)），则均衡局部稳定（不稳定）。\(\Pi_\mu(\pi)\) 的非递增性质保证了对所有 \(\pi\) 都有 \(\frac{\partial}{\partial \pi} \Pi_\mu(\pi) < 1\)，从而得出以下结果。

## Theorem 3.3
令 \(v := \frac{\partial}{\partial \pi} \Pi_\mu(\pi_\mu^*)\)。

- 如果 \(v > (\omega - 2)/\omega\)，则均衡 \(\pi_\mu^*\) 稳定。
- 如果 \(v < (\omega - 2)/\omega\)，则 \(\pi_\mu^*\) 不稳定。
- 如果 \(v = (\omega - 2)/\omega\)，则检验无结论。

有趣的是，随着平滑系数 \(\omega\) 的减小，稳定区域的大小会增加。当 \(\omega = 1\) 时，稳定区域最小。换句话说，静态预期下的稳定性意味着自适应预期下的稳定性，但反之不成立。因此，在静态预期下不稳定的均衡，在自适应预期下可能是稳定的。

我们现在将注意力转向不稳定区域。从稳定到不稳定的转变发生在参数值 \(\hat{\mu}\) 处，称为分叉值，此时定理 3.3 中的稳定性检验无结论。

## Remark 4
如备注 3 所示，定理 3.2 中找到的 \(\mu_g\) 不一定是分叉值。在第 2 章研究的 \(\omega = 1\) 的 \(M/M/1\) 示例中情况并非如此。在该模型中，存在一个单一的分叉值 \(\hat{\mu}\)，且当且仅当 \(\mu > \hat{\mu}\) 时均衡全局稳定。

以下定理部分消除了关于这些分叉值处均衡稳定性的不确定性，该定理使用了所谓的施瓦西导数：

$$ \sigma := -2 \frac{\partial^3}{\partial \pi^3} \hat{\Pi}_\mu(\pi_\mu^e) - 3 \left( \frac{\partial^2}{\partial \pi^2} \hat{\Pi}_\mu(\pi_\mu^e) \right)^2 . $$

## Theorem 3.4
假设 $\frac{\partial}{\partial \pi} \hat{\Pi}_\mu(\pi_\mu^e) = -1$，即 $\frac{\partial}{\partial \pi} \Pi_\mu(\pi_\mu^e) = (\omega - 2)/\omega$。

- 如果 $\sigma < 0$，则均衡 \(\pi_\mu^e\) 稳定。
- 如果 $\sigma > 0$，则 \(\pi_\mu^e\) 不稳定。

令 \(\pi_\mu^e\) 表示与分叉值 \(\hat{\mu}\) 对应的映射 \(\hat{\Pi}_\mu\) 的不动点均衡。点 \((\pi_\mu^e, \hat{\mu})\) 称为分叉点，因为稳定均衡通常会在那里“分裂”。更正式地说，该映射通常会发生周期倍增，稳定性从均衡不动点 \(\pi_\mu^e\)（周期一）传递到一对周期二点 \(\pi_\mu^{(1)} < \pi_\mu^e\) 和 \(\pi_\mu^{(2)} > \pi_\mu^e\)，其中 \(\hat{\Pi}_\mu(\pi_\mu^{(1)}) = \pi_\mu^{(2)}\) 且 \(\hat{\Pi}_\mu(\pi_\mu^{(2)}) = \pi_\mu^{(1)}\)。换句话说，均衡 \(\pi_\mu^e\) 变得不稳定，过程在二重复合 \(\hat{\Pi}_\mu^2 = \hat{\Pi}_\mu \circ \hat{\Pi}_\mu\) 的两个稳定不动点之间循环。周期倍增分叉的精确性质取决于施瓦西导数以及 \(\eta := \frac{\partial \hat{\Pi}_\mu}{\partial \mu} \frac{\partial^2 \hat{\Pi}_\mu}{\partial \pi^2} + 2 \frac{\partial^2 \hat{\Pi}_\mu}{\partial \pi \partial \mu}\)，如下一个定理所规定：

## Theorem 3.5
如果分叉点 \((\pi_\mu^e, \hat{\mu})\) 满足 \(\eta \neq 0\) 和 \(\sigma \neq 0\)，则它是一个周期倍增分叉。当 \(\eta > 0\) 且 \(\sigma < 0\) 时，当 \(\mu\) 位于 \(\hat{\mu}\) 的邻域内时，我们有以下行为：均衡 \(\pi_\mu^e\) 在 \(\mu \ge \hat{\mu}\) 时稳定，并在 \(\mu < \hat{\mu}\) 时变得不稳定，此时出现一组稳定的周期二点循环。反转 \(\eta\) 的符号会反转均衡的稳定性，而反转 \(\sigma\) 的符号会反转周期二循环的稳定性。此外，仅反转 \(\eta\) 或 \(\sigma\) 中的一个符号会反转循环所在的 \(\mu\) 的一侧。

如定理 3.5 所述，\(\hat{\Pi}_\mu^2(\pi)\) 出现的周期二不动点 \(\pi_\mu^{(1)}\) 和 \(\pi_\mu^{(2)}\) 仅在 \(\mu\) 位于 \(\hat{\mu}\) 邻域内时才稳定。在该邻域之外，周期二点本身作为映射 \(\hat{\Pi}_\mu^2(\pi)\) 的不动点，也可能在 \(|(\partial/\partial \pi) \hat{\Pi}_\mu^2(\pi)| = 1\) 时发生周期倍增分叉。链式法则意味着两个点必须同时分叉，因为 \(\hat{\Pi}_\mu^2(\pi)\) 在每个点处的斜率为 \((\partial/\partial \pi) \hat{\Pi}_\mu^2(\pi_\mu^{(1)}) = (\partial/\partial \pi) \hat{\Pi}_\mu^2(\pi_\mu^{(2)}) = (\partial/\partial \pi) \hat{\Pi}_\mu(\pi_\mu^{(1)}) \cdot (\partial/\partial \pi) \hat{\Pi}_\mu(\pi_\mu^{(2)})\)。

由于映射 \(\hat{\Pi}_\mu(\cdot)\) 在静态预期（\(\omega = 1\)）下是非递增的，因此在这种设置下不可能发生这种额外的分叉。事实上，在这种情况下唯一可能的不稳定行为是发散或周期-2循环。我们可以通过不失一般性地选择一个初始预测价格 \(\hat{\pi}^{(0)} > \pi_\mu^e\) 来轻易看出这一点。单调性意味着 \(\hat{\pi}^{(1)} = P(\hat{\pi}^{(0)}) < P(\pi_\mu^e) = \pi_\mu^e\) 且 \(\hat{\pi}^{(2)} = P(\hat{\pi}^{(1)}) > P(\pi_\mu^e) = \pi_\mu^e\)。归纳法则表明，收敛、2-循环或发散仅取决于 \(\hat{\pi}^{(2)} < \hat{\pi}^{(0)}\)、\(\hat{\pi}^{(2)} = \hat{\pi}^{(0)}\) 或 \(\hat{\pi}^{(2)} > \hat{\pi}^{(0)}\) 中哪一种成立。由于静态预期下的这种有限行为，我们在本章中专注于自适应预期模型，其中 \(\omega \in (0, 1)\)。

这种新分叉的性质将再次由定理 3.5 决定，如果满足定理 3.5 的条件，则将 \(\hat{\Pi}_\mu\) 替换为 \(\hat{\Pi}_\mu^2\)，以前稳定的两个循环的每个分支都将变得不稳定并分裂为两个新的稳定分支，从而创建一个稳定的四循环。一般来说，这种周期倍增场景可以在 \(\mu\) 的一个范围内无限继续下去，创建价格预测遵循周期 \(2^n\)（\(n = 0, 1, \dots\)）的稳定循环的区域。

通常，在参数 \(\mu\) 的周期倍增分叉点序列的极限点处，价格预测将开始以非周期的方式振荡，这是所谓的*确定性混沌*的一个明显迹象。事实上，任意阶 \(k\)（包括非周期循环）的周期循环将变得可见。在较弱的意义上，存在这样的任意阶 \(k\)（包括非周期循环）的循环，尽管可能不是吸引的，被称为*李/约克混沌*。这样的混沌映射表现出*对初始条件的敏感依赖*，即 (i) 每个非周期轨迹会任意接近每个其他轨迹但最终必须移开，以及 (ii) 每个非周期循环最终必须远离任何周期循环。李/约克混沌的条件仅依赖于存在一组迭代 \(\pi_0, \pi_1 = \hat{\Pi}_\mu(\pi_0), \pi_2 = \hat{\Pi}_\mu(\pi_1)\) 和 \(\pi_3 = \hat{\Pi}_\mu(\pi_2)\)，满足 \(\pi_2 < \pi_1 < \pi_0 \le \pi_3\)（或 \(\pi_2 > \pi_1 > \pi_0 \ge \pi_3\)）。对于线性等待成本和有界服务值的情况，我们可以为我们的模型形成以下李/约克定理。

李/约克混沌的条件仅依赖于存在一组迭代 \(\pi_0, \pi_1 = \hat{\Pi}_\mu(\pi_0), \pi_2 = \hat{\Pi}_\mu(\pi_1)\) 和 \(\pi_3 = \hat{\Pi}_\mu(\pi_2)\)，满足 \(\pi_2 < \pi_1 < \pi_0 \le \pi_3\)（或 \(\pi_2 > \pi_1 > \pi_0 \ge \pi_3\)）。对于线性等待成本和有界服务值的情况，我们可以为我们的模型形成以下李/约克定理。

## Theorem 3.6
假设服务值上界为 \(a < \infty\) 且等待成本为线性，即 \(G_p(\lambda) = hW_p(\lambda)\)。如果平均延迟（排队等待时间）\(D_p(\lambda) = W_p(\lambda) - 1/\mu\) 满足

\(D_p(\lambda_2) \ge (\varpi + 1)(\underline{\mu}^{-1} - \mu^{-1}), \quad (3.10)\)

则在自适应预期下存在李/约克混沌，其中 \(\varpi := (1 + (1 - \omega)^2)/(1 - \omega) > 2\)，\(\lambda_2 := \Lambda F(a - \omega h(\underline{\mu}^{-1} - \mu^{-1}))\) 且 \(\underline{\mu} := h/(a - d)\)。

定理 3.6 中李/约克条件的形式激发了以下观察。

## Remark 5
对于特定的服务能力 \(\mu\)，当客户作业大小有足够的变异性时，存在李/约克混沌。这是因为系统中的平均排队时间随服务时间的变异性增加而增加。

## Remark 6
李/约克混沌的存在取决于客户价值分布 \(F(\cdot)\) 的形状。左偏分布，即更多客户获得接近 \(a\) 的高回报而非接近 \(d\) 的低回报，比均匀分布更容易产生混沌。这是因为，


对于特定的价格预测 \(\hat{\pi}_2\)，比均匀情况下更大比例的客户将具有超过 \(\hat{\pi}_2\) 的值。因此，得到的到达率 \(\lambda_2 = \Lambda F(\hat{\pi}_2)\) 和相关的预期排队延迟都将更大。出于同样的原因，均匀分布比右偏分布更频繁地实现混沌。

周期倍增通向混沌的路径已被证明普遍存在于各种一维不可逆映射中，这些映射通常被称为“一般二次”，因为它们具有一个临界点和一个负的施瓦西导数。在我们的自适应预期模型中，映射 \(\Pi_\mu(\hat{\pi})\) 通常包含一个最小值。这是由于 \(\Pi_\mu(\hat{\pi})\) 在 \(\hat{\pi}\) 中是递减的，但渐近于 \(\pi + h W_\mu(0)\)。因此，随着 \(\hat{\pi}\) 的增加，递增线性项 \((1 - \omega)\hat{\pi}\) 在映射 \(\hat{\Pi}(\cdot)\) 中变得占主导地位。因此，我们预期一般来说我们的模型将表现出通向混沌状态的周期倍增行为。

在下一节中，我们将研究具有均匀值分布的 M/GI/1 排队模型。在此环境下，我们将探讨本节涵盖的问题，即，均衡稳定性、均衡分叉以及 Li/Yorke 混沌的产生。

#### 3.2.2 示例：M/GI/1 排队

在本节中，我们考虑一群具有线性等待成本函数且服务值在区间 \([d, a]\) 上均匀分布的客户。潜在到达来自平均速率 \(\Lambda\) 的泊松过程。因此，对于价格预测 \(\hat{\pi}\)，客户按照平均速率 \(\lambda\) 的泊松过程进入系统，由

```
\(\lambda = \Lambda F(\hat{\pi}) = \left\{ \begin{array}{ll} \Lambda & , 0 \le \hat{\pi} \le d \\ \Lambda(a - \hat{\pi})/(a - d) & , d \le \hat{\pi} \le a \\ 0 & , \hat{\pi} \ge a \end{array} \right. \quad (3.11)\)
```

对于特例 \(\hat{\pi} = \delta\)，将得到的到达率表示为 \(\Lambda' := \Lambda(a - \delta)/(a - d)\)。客户服务需求的大小是独立同分布的随机变量，服从 \(S\) 分布，其一阶和二阶矩分别为 \(E[S] = 1\) 和 \(E[S^2] = 2\beta\)，其中 \(\beta \ge 1/2\) 是给定参数。换句话说，不失一般性，我们以平均需求为单位来衡量工作需求。为了记号的简洁性，我们经常使用替代参数 \(\beta' := 1 - \beta \le 1/2\) 来捕捉这些请求的变化。如果 \(\lambda < \mu\)，则该设施在稳态下表现为 M/GI/1 排队。换句话说，在我们的动态系统模型中，我们假设到达率在每个时间段内保持固定，并且一个时间段持续足够长的时间以使系统达到稳态（近似）。

根据 Pollaczek-Khintchine 公式，系统和队列中的平均等待时间分别为，

```
\(W_\mu(\lambda) = (\mu - \beta'\lambda)[\mu(\mu - \lambda)]^{-1}, \quad \text{and} \quad (3.12)\)
```

$D_\mu(\lambda) = (1 - \beta')\lambda[\mu(\mu - \lambda)]^{-1}. \quad (3.13)$

当 \(\mu \le \lambda \le \Lambda\) 时，预期延迟为无穷大，这对应于价格预测 \(\le \bar{c} := F^{-1}(\mu/\Lambda) = a - (a - d)\mu/\Lambda\)。

内部均衡到达率 \(\lambda = \lambda_\mu^e \in (0, \Lambda)\) 满足均衡方程 (3.3)，该方程现在采用形式

\(a - (a - d)\lambda/\Lambda = \delta + h(\mu - \beta'\lambda)[\mu(\mu - \lambda)]^{-1}.\)

通过两边减去 \(\delta\) 并除以 \(a - \delta > 0\)，这变为

\(1 - \lambda/\Lambda' = \underline{\mu}(\mu - \beta'\lambda)[\mu(\mu - \lambda)]^{-1}.\)

因此，\(\lambda_\mu^e\) 是二次方程 \((\Lambda' - \lambda)(\mu - \lambda) = \Lambda'(\mu\underline{\mu}^{-1})(\mu - \beta'\lambda)\) 的一个根，我们将其重写为

\(\lambda^2 + (\kappa_\mu - 2\mu)\lambda + \Lambda'(\mu - \underline{\mu}) = 0, \quad (3.14)\)

其中

\(\kappa_\mu := \mu - \Lambda' + \beta'\Lambda'(\mu\underline{\mu}^{-1}).\)

(3.14) 的两个根为 \(\lambda = (2\mu - \kappa_\mu \pm [\kappa_\mu^2 + 4\tau]^{1/2})/2\)，其中 \(\tau := (1 - \beta')\Lambda'\mu > 0\)。由于 \(\lambda_\mu^e < \mu\)，所需的根是较小的那个，即，

\(\lambda_\mu^e = (2\mu - \kappa_\mu - [\kappa_\mu^2 + 4\tau]^{1/2})/2. \quad (3.15)\)

然后给出了以均衡到达率 (3.15) 表示的均衡价格表达式

\(\pi_\mu^e = F^{-1}(\lambda_\mu^e/\Lambda) = a - (a - d)\lambda_\mu^e/\Lambda. \quad (3.16)\)

##### 3.2.2.1 稳定性

对于均匀奖励分布 \(F(\cdot)\)，定理 3.3 中的（充分）稳定性条件采用形式

\((\omega - 2)/\omega < \frac{\partial}{\partial \lambda} \Pi_\mu(\pi_\mu^e) = h\Lambda F'(\pi_\mu^e) \frac{\partial}{\partial \lambda} W_\mu(\lambda_\mu^e) = -\Lambda' \frac{\mu}{\Lambda} \frac{\partial}{\partial \lambda} W_\mu(\lambda_\mu^e). \quad (3.17)\)

在分叉点，(3.17) 中的不等式被等式取代，产生方程

\(\omega \Lambda' \underline{\mu} \frac{\partial}{\partial \lambda} W_\mu(\lambda_\mu^e) = 2 - \omega. \quad (3.18)\)

我们现在研究定理 3.4 的条件，以确定分叉点的行为，即当 (3.18) 满足时。根据定理 3.4 的条件，以下结果表明分叉点是一个稳定均衡。

**Lemma 3.7** 在分叉点处，施瓦西导数为负。

根据定理 3.3 和 3.4，我们对 M/GI/1 环境有以下必要且充分的稳定性条件：

\((\mu - \lambda_\mu^*)^2 \ge \tau\omega / (2 - \omega). \tag{3.19}\)

条件 (3.19) 对于 \(\lambda_\mu^* < \mu\) 成立，当且仅当

\(\lambda_\mu^* \le \mu - [\tau\omega / (2 - \omega)]^{1/2}. \tag{3.20}\)

使用稳定性条件 (3.20) 中 \(\lambda_\mu^*\) 的闭式表达式 (3.15)，我们得到以下结果。

**Lemma 3.8** 均衡 \(\lambda_\mu^*\) 稳定，当且仅当 \(\kappa_\mu \ge \kappa\)，其中

\(\kappa := -2(1 - \omega)\tau / [\omega((2 - \omega))]^{1/2} < 0.\)

现在使用 Lemma 3.8 来建立入场费 \(\delta\) 的稳定性阈值。

**Theorem 3.9** 对于具有均匀服务值分布和线性等待成本的 M/GI/1 排队，内部均衡 (3.16) 稳定，当且仅当 \(\delta \ge \tilde{\delta}\)，其中

\(\tilde{\delta} := a - (\mu - \kappa)/\Lambda'' - \beta'h/\mu < a ,\)

其中 \(\Lambda'' := \Lambda/(a - d)\)。

由于 \(\mu > 0\)，Lemma 3.8 的稳定性条件 \(\kappa_\mu \ge \kappa\) 可以写成 \(\mu/\mu_\mu \ge \mu_\kappa\)，或者简单地作为二次条件 \(\hat{\phi}(\mu) \ge 0\)，其中 \(\hat{\phi}(\mu) := \mu^2 - (N' + \kappa)\mu + \beta'\Lambda'\mu\)。如果 \(\hat{\phi}(\mu)\) 存在实值根，则分叉值由

\(\hat{\mu}_\pm := (N' + \kappa \pm [(N' + \kappa)^2 - 4\beta'\Lambda'\mu]^{1/2})/2. \tag{3.21}\)

\(\hat{\phi}(\mu)\) 的凸性则意味着 \(\hat{\phi}(\mu) \ge 0\) 当且仅当 \(\mu \le \hat{\mu}_-\) 或 \(\mu \ge \hat{\mu}_+\)，从而提供了关于服务容量 \(\mu\) 的以下必要且充分的稳定性条件。

**Theorem 3.10** 对于具有均匀服务值分布和线性等待成本的 M/GI/1 排队，内部均衡 (3.16) 稳定，当且仅当 \(\mu \notin (\hat{\mu}_-, \hat{\mu}_+)\)。

##### 3.2.2.2 周期倍增

我们现在希望刻画这些分叉点附近的行为。在自适应预期下，我们想知道是否会在分叉点发生周期倍增，从而产生一个稳定的 2-循环。

**Lemma 3.11** 分叉值 \(\hat{\mu}_- < \hat{\mu}_+\) 满足

- 1. \(\hat{\mu}_-^2 < \beta'N'\mu < \hat{\mu}_+^2\).
- 2. \(\frac{\partial}{\partial\mu} \lambda_\mu^*|_{\mu=\hat{\mu}_-} > 1 \text{ 且 } \frac{\partial}{\partial\mu} \lambda_\mu^*|_{\mu=\hat{\mu}_+} < 1\).





**定理 3.12** 对于服务值服从均匀分布且等待成本为线性的 M/GI/1 排队系统，分叉值 \(\tilde{\mu}_- < \tilde{\mu}_+\) 是超临界周期倍增分叉点。

##### 3.2.2.3 混沌动力学

在自适应预期下，超临界周期倍增最终会导致如下结果所指定的 Li/Yorke 混沌区域。

**定理 3.13** 令 \(\varpi = (1 + (1 - \omega)^2)/(1 - \omega)\)，定义 \(\tilde{\mu}_+ := (\varpi \Lambda'/2)(1 \pm \varphi^{1/2}(\omega))\)，其中 \(\varphi(\omega) := 1 - (s/(\varpi(\varpi + \beta')(\varpi + 1))^{-1})\) 且 \(s := 4\mu/\Lambda'\)。那么，服务速率 \(\mu\) 在区间 \([\tilde{\mu}_-, \tilde{\mu}_+]\) 内会在内部平衡点附近诱导 Li/Yorke 混沌。

我们现在来考察这种混沌区域存在的可能性。Li/Yorke 容量 \(\tilde{\mu}_\pm\) 为实值当且仅当 \(\varphi(\omega) \ge 0\)。代入 \(\varpi = (1 + (1 - \omega)^2)/(1 - \omega)\) 得

\(\varphi(\omega) = 1 - (s/(\omega)(\omega^2 - (2 + \beta')\omega + (2 + \beta'))/(\omega^2 - 3\omega + 3).\)

由于对所有 \(\omega\) 均有 \(\omega^2 - 3\omega + 3 > 0\)，条件 \(\varphi(\omega) \ge 0\) 等价于 \(\tilde{\varphi}(\omega) \ge 0\)，其中

\(\begin{aligned} \tilde{\varphi}(\omega) &:= \omega(\omega^2 - 3\omega + 3)\varphi(\omega) \\ &= \omega^3 - (3 + s)\omega^2 + (3 + (2 + \beta')s)\omega - (2 + \beta')s. \end{aligned}\)

函数 \(\tilde{\varphi}(\omega)\) 在区间 \([0, 1]\) 上连续，取值为 \(\tilde{\varphi}(0) = -(2 + \beta')s\)、\(\tilde{\varphi}(s) = (1 - \beta')s(1 - s)\) 和 \(\tilde{\varphi}(1) = 1 - s\)。此外，\(\tilde{\varphi}(\omega)\) 在 \([0, 1]\) 上是凹函数，因为 \(\tilde{\varphi}''(\omega) = -2(s + 3(1 - \omega)) < 0\)，这是由于 \(\omega < 1 < 1 + s/3\) 这一事实所致。

当 \(\beta' > -2\)（即服务请求变化较小）时，只要 \(s < 1\)，对于足够大的 \(\omega\) 就有 \(\tilde{\mu}_\pm \in \mathbb{R}\)。要理解原因，请注意 \(\tilde{\varphi}(0) < 0\) 而 \(\tilde{\varphi}(s), \tilde{\varphi}(1) > 0\)。因此，\(\tilde{\varphi}(\omega)\) 存在一个根 \(\omega_s \in (0, s)\)，使得当 \(\omega \in (0, \omega_s)\) 时 \(\tilde{\mu}_\pm \notin \mathbb{R}\)，而当 \(\omega \in [\omega_s, 1)\) 时 \(\tilde{\mu}_\pm \in \mathbb{R}\)。

当 \(\beta' \le -2\)（即服务请求变化较大）时，有 \(\tilde{\varphi}(0) \ge 0\)。在等号成立的情况下，\(\tilde{\varphi}(\omega)\) 在 0 处递增，因为 \(\tilde{\varphi}'(0) = 3 - 2(3 + \beta')s = 3 > 0\)。否则，\(\beta' < -2\) 给出 \(\tilde{\varphi}(0) > 0\)。无论哪种情况，连续性都保证对于所有足够小的 \(\omega > 0\) 均有 \(\tilde{\varphi}(\omega) \ge 0\)。当 \(s \le 1\) 时，有 \(\tilde{\varphi}(1) \ge 0\)，因此凹性保证对整个区间 \(\omega \in (0, 1)\) 均有 \(\tilde{\varphi}(\omega) \ge 0\)，即 \(\tilde{\mu}_\pm \in \mathbb{R}\)。否则，\(s > 1\) 意味着 \(\tilde{\varphi}(1) < 0\)，因此存在 \(0 < \omega_s < 1\) 使得当 \(\omega \in (0, \omega_s]\) 时 \(\tilde{\mu}_\pm \in \mathbb{R}\)，而当 \(\omega \in (\omega_s, 1)\) 时 \(\tilde{\mu}_\pm \notin \mathbb{R}\)。

**备注 7** 从系统管理角度来看，值得注意的是，当 \(s < 1\) 时可能出现的混沌行为，在展开 \(s\) 后对应于低准入费用 \(\delta < \delta\)，其中 \(\delta := a - (2/\Lambda)h(a - d)^{1/2}\)。因此，征收更高的费用会降低混沌的可能性。事实上，当 \(\delta \ge \delta\)，即 \(s \ge 1\) 时，当作业变异性较小时，我们可以保证对所有 \(\omega \in (0, 1)\) 均不存在混沌的可能性。具体来说，假设 \(\beta \le 2\)，即 \(\beta' \ge 0\)。现在，如果 \(s \ge 1\)，则根据凹性以及 \(\tilde{\varphi}(1) = \beta's \ge 0\) 这一事实，\(\tilde{\varphi}(\omega)\) 在 \(\omega \in (0, 1)\) 上递增。因此，对于所有 \(\omega \in (0, 1)\)，均有 \(\tilde{\varphi}(\omega) < \tilde{\varphi}(1) = 1 - s \le 0\)。

![](img/704c4163085b3594b6cf3b05535f948a_107_0.png)

图 3.1 周期倍增分叉

##### 3.2.2.4 稳定性、分叉与混沌：一个示例

本节说明了在自适应预期下价格/到达率动态的渐近行为。为简单起见，我们考虑 $M/M/1$ 排队系统的情况（$\beta = 2$）。由于 \(\beta' = 0\)，(3.21) 中的较小值 \(\tilde{\mu}_- = 0 < \mu\) 可以忽略。剩余的分叉值 \(\tilde{\mu}_+\) 由下式给出

$$\tilde{\mu}_+ = \Lambda' + \kappa - \Lambda' - 2(1 - \omega)[\Lambda' \mu / (\omega(2 - \omega))]^{1/2} \le \Lambda' < \Lambda. \quad (3.22)$$

显然，如果 \(\Lambda' \le \mu\)，则对于所有服务能力 \(\mu > 0\)，平衡点均稳定。因此，我们将注意力限制在更有趣的 \(\Lambda' > \mu\) 情况下。

为说明价格的渐近行为，我们通过分别设置 \(h = 1\) 和 \(\Lambda = 1\) 来重新缩放成本和时间单位，并将客户价值的下限和上限分别选为 \(d = 2\) 和 \(a = 5\)。我们还令 \(\omega = 0.7\)。

图 3.1 中的分叉图显示了在服务速率 \(\mu\) 范围内的吸引价格值 \(\hat{x}\)。该分叉图通过在从 0.2 到 \(\Lambda = 1\) 的离散化区间内对 200 个固定服务速率进行映射 \(\tilde{H}_\mu\) 的迭代构建而成。在每个固定服务速率下，绘制的点是在 5000 次迭代的暂态期之后经历的价格序列。

如预期，当容量 \(\mu\) 至少为 \(\mu_a \approx 0.97\) 时，价格收敛到单一点，即稳定平衡 \(\pi^*_\mu\)。当 \(\mu\) 降至 \(\tilde{\mu}_+\) 以下时，平衡点发生周期倍增分叉。对于略低于 \(\tilde{\mu}_+\) 的容量 \(\mu\)，价格在稳定的 2-循环之间交替。在 \(\mu = 0.86\) 附近，我们看到 2-循环分裂为 4-循环，随后又在 \(\mu = 0.82\) 附近分裂为 8-循环。随着服务速率参数进一步降低，随后出现周期倍增级联。Li/Yorke 混沌带从 \(\mu \le \tilde{\mu}_a \approx 0.65\) 开始，并持续到 \(\mu\) 降至 \(\tilde{\mu}_- \approx 0.28\) 以下。请注意，在 \(\mu \ge \tilde{\mu}_-\) 时，该混沌区域左侧存在稳定周期-3 价格的大窗口。这样的 3-循环的存在是混沌映射的一个众所周知的标志 [130]。

![](img/704c4163085b3594b6cf3b05535f948a_108_0.png)

图 3.2 混沌蛛网图

就到达率而言，图 3.1 揭示了以下二分法：位于 \(\bar{\pi} = a\) 下方的点对应于正到达率，而位于上方的点则表示没有到达。回顾定理 3.1，违反假设 \(\mu > \bar{\mu}\) 会产生一个稳定的非内部到达率平衡 \(\lambda_\mu^e = 0\)，这由 \(\mu \le \bar{\mu} = 1/4\) 时 \(a\) 上方的单一价格曲线所指示。

现在考虑特定的服务容量 \(\mu = 2/3\)，它正好位于 Li/Yorke 混沌区间之外。该容量产生 \(\kappa_\mu = \mu - \Lambda' = -2/3\) 和 \(\tau = \Lambda'_\mu = 1/3\)，分别通过 (3.15) 和 (3.16) 得到到达率平衡 \(\lambda_\mu^e = 1/3\) 和相应的价格平衡 \(\pi_\mu^e = 4\)。

图 3.2 描绘了当 \(\mu = 2/3\) 时关于该平衡 \(\pi_\mu^e = 4\) 的经济蛛网图。蛛网图通过恒等映射 \(I(\cdot)\) 将 \(\pi^{(n+1)}\) 反射回 \(\pi^{(n)}\)-轴，从而将每个价格迭代 \(\pi^{(n)}\) 与其映射 \(\pi^{(n+1)} = \bar{\Pi}_\mu(\pi^{(n)})\) 连接起来。初始暂态行为已被移除，但价格迭代的演化尚未稳定为小阶循环。狂野的轨迹表现出可以描述为明显的“混沌蛛网”的现象。

为说明这种行为如何影响到达率过程，图 3.3 显示了在容量 \(\mu = 2/3\) 下从 100,000 个价格迭代序列确定的到达率直方图。到达率区间 \((0, \mu)\) 被划分为 200 个子区间，以显示过程访问整个区域的频率。低阶周期到达倾向于仅填充几个子区间，这与图 3.3 中观察到的密集分布不同。一个大尖峰，接近 40%


![](img/704c4163085b3594b6cf3b05535f948a_109_0.png)

## 图 3.3 到达率分布

在所有迭代中，出现在 \(\lambda = 0\) 处。这对应于在 \(\mu = 2/3$ 时，图 3.1 分叉图中价格频繁跃升至最大奖励 \(a\) 以上的情况。

#### 3.2.3 结果摘要

我们考察了一种用于自我优化客户的简单输入定价机制的动态行为，这些客户使用某服务设施。在均衡价格和到达率下，服务的边际价值等于价格：即入场费与客户等待成本之和。我们使用了第 2 章第 2.4.1 节离散时间动态系统模型的一个变体，其中客户基于其先前的拥堵经验来决定未来的加入/放弃行为。与该模型不同，在该模型中客户期望（预测）下一期的价格与当前期相同，我们采用了经济理论中的*自适应预期*模型，其中下一期的价格预测是当前期预测价格与实际观察价格的凸组合。这一简单的预测构成了基于所有先前观察价格的指数平滑预测。

该问题被表述为由映射 \(\Pi_\mu(\cdot)\) 所支配的动态系统，该映射将当前期的（预测）价格映射到下一期的（预测）价格。（这里参数 \(\mu\) 是服务能力的度量。）均衡价格 \(\pi_e^*\) 是该映射的唯一固定点。如果价格序列（映射 \(\Pi_\mu(\cdot)\) 的迭代）从每个可能的初始价格（从 \(\pi_e^*$ 邻域内的每个初始价格）收敛到均衡，则均衡价格是全局（局部）稳定的。

在此背景下，我们表明存在一组服务能力，它们会产生不稳定性，即系统在受到扰动后不会返回均衡。我们已经确立，与使用自适应预期相比，使用静态预期会产生更大的不稳定区域。

这意味着，在静态预期下的稳定性确保了在自适应预期下的稳定性。

在自适应预期下，振荡幅度的固有阻尼伴随着不稳定区域内非常不同的行为。在静态预期下，稳定性的丧失涉及立即且完全的去稳定化，其中到达率会发散到涉及空闲和/或满载系统的极端周期。然而，在自适应预期下，均衡稳定性的初始丧失伴随着围绕均衡出现一个小的稳定 2-周期。

在动态系统文献中，在从均衡稳定性转变为不稳定性的点上出现稳定 2-周期的现象称为周期倍增分叉。随着参数 \(\mu$ 的收敛序列值的变化，这种周期倍增可能会继续，稳定性传递到 2-周期，然后是 4-周期，然后是 8-周期，等等，最终导致混沌行为模式，其中价格轨迹是非周期的且看起来完全随机。

将注意力集中在具有均匀价值分布的 \(M/GI/1$ 模型上，我们表明均衡确实会经历周期倍增分叉，并可能在李和 Yorke 的意义上变得混沌。也就是说，每个非周期价格轨迹都会任意接近每个其他轨迹，但最终必须远离。因此，系统表现出*对初始条件的敏感依赖*。因此，在自适应预期下的定量稳定也伴随着定性去稳定，其特征是围绕均衡的看似随机波动。从服务设施管理者的角度来看，我们表明将入场费提高到阈值以上可以减少甚至消除这种混沌不稳定性的存在。我们还确立了入场费的另一个阈值，一旦超过，即可确保均衡的稳定性。

放宽客户价值分布均匀性的假设后，我们根据定理 3.6 确定，这种混沌行为的可能性随着作业大小的变化以及服务价值分布的负偏度而增加。后一结果意味着，对于两个客户价值上界相同的价值分布，向更高服务价值倾斜更大的分布更有可能产生混沌行为。

### 3.3 离散时间动态算法：变体

在本节中，我们描述了在第 3.2 节中介绍和研究的离散时间算法的一些变体。

回顾在第 3.2 节的模型中，个体优化的客户会形成对入场价格 \(\pi = G(\lambda) + \delta$ 的估计或预测 \(\tilde{\pi}$，并基于此预测价格做出加入/放弃决定。潜在到达客户如果且仅当其服务价值超过预测价格 \(\tilde{\pi}$ 时才会加入系统。由此产生的到达率等于 \(\Lambda \bar{F}(\tilde{\pi})$。如果 \(\tilde{\pi} = \pi$（等价地，如果 \(\Lambda \hat{F}(\hat{\pi}) = \lambda$），则系统处于均衡状态，\(\lambda$ 是个体最优到达率。

在第 3.2 节中介绍的离散时间算法中，预测价格按照差分方程依次更新，

\(\hat{\pi}^{(n+1)} = (1 - \omega)\hat{\pi}^{(n)} + \omega \pi^{(n)},\quad (3.23)\)

其中 \(\pi^{(n)} = G(\lambda^{(n)}) + \delta$ 和 \(\lambda^{(n)} = \Lambda(\hat{\pi}^{(n)})^\dagger$。差分方程 (3.23) 体现了对先前预测价格的指数平滑。

作为 (3.23) 的替代方案，可以考虑对到达率预测（而非价格）进行指数平滑。设 \(\hat{\lambda}^{(n)}$ 表示算法第 \(n$ 步的到达率预测，\(n = 0, 1, ...$，并假设预测到达率按照差分方程依次更新，

\(\hat{\lambda}^{(n+1)} = (1 - \omega)\hat{\lambda}^{(n)} + \omega \lambda^{(n)},\quad (3.24)\)

其中再次 \(\lambda^{(n)} = \lambda(\hat{\pi}^{(n)})$，但现在 \(\hat{\pi}^{(n)} = G(\hat{\lambda}^{(n)}) + \delta$。

（在极端情况下，当 \(\omega = 1$ 时，我们有

\(\hat{\lambda}^{(n+1)} = \lambda^{(n)} = \lambda(\hat{\pi}^{(n)}) = \lambda(G(\hat{\lambda}^{(n)}) + \delta),$

并且此变体等同于在第 3.2 节中介绍的原始算法。）

请注意，在此版本的算法中，第 \(n$ 阶段包括以下步骤：

- 1. 给定第 \(n$ 阶段的预测到达率，计算预测价格：\(\hat{\pi}^{(n)} = G(\hat{\lambda}^{(n)}) + \delta$；
- 2. 给定预测价格，计算实际到达率：\(\lambda^{(n)} = \lambda(\hat{\pi}^{(n)})$；
- 3. 基于第 \(n$ 阶段的预测和实际到达率，通过平滑计算第 \(n+1$ 阶段的预测到达率。

相比之下，在原始版本的算法中，第 \(n$ 阶段包括以下步骤：

- 1. 给定第 \(n$ 阶段的预测价格，计算实际到达率：\(\lambda^{(n)} = \lambda(\hat{\pi}^{(n)})$；
- 2. 给定实际到达率，计算实际价格：\(\pi^{(n)} = G(\lambda^{(n)}) + \delta$；
- 3. 基于第 \(n$ 阶段的预测和实际价格，通过平滑计算第 \(n+1$ 阶段的预测价格。

在两个版本中，预测价格决定客户的加入行为，因此也决定第 \(n$ 阶段的实际到达率。区别在于预测价格的计算方式：在原始版本中，直接通过平滑计算

^\dagger 回顾，\(\lambda(\hat{\pi})$ 被定义为均衡条件 \(U'(\lambda) = \hat{\pi}$ 的唯一解。在效用函数 \(U(\lambda)$ 由以 \(\Lambda$ 速率到达且以概率 \(\hat{F}(\hat{\pi})$ 加入的潜在到达者生成的情况下，我们有 \(\lambda(\hat{\pi}) = \Lambda \hat{F}(\hat{\pi})$。




版本，而在第二个版本中则是间接地通过基于预测到达率的预测价格来实现，该到达率是通过平滑计算得出的。当然，在极端情况下 \(\omega = 1\)（无平滑）时，两个版本是等价的。

在每个变体中，变量（价格或到达率）的预测是通过平滑该变量实际值与预测值之间的差异来形成的。在原始版本中，

\(\hat{\pi}^{(n+1)} - \hat{\pi}^{(n)} = \omega(\pi^{(n)} - \hat{\pi}^{(n)}) .\) (3.25)

在第二个版本中，

\(\hat{\lambda}^{(n+1)} - \hat{\lambda}^{(n)} = \omega(\lambda^{(n)} - \hat{\lambda}^{(n)}) .\) (3.26)

例如，在原始版本中，平滑的效果是根据实际价格大于（小于）预测价格的幅度，按比例增加（减少）预测价格，第二个版本也是类似（将价格替换为到达率）。

另一种选择是让预测价格的变化与预测到达率和实际到达率之间的差异成正比：

\(\hat{\pi}^{(n+1)} - \hat{\pi}^{(n)} = \omega(\hat{\lambda}^{(n)} - \lambda^{(n)}) ,\) (3.27)

在这里，

\(\hat{\pi}^{(n)} = G(\hat{\lambda}^{(n)}) + \delta ,\)
\(\lambda^{(n)} = \lambda(\hat{\pi}^{(n)}) .\)

也就是说，\(\lambda^{(n)}\)（实际到达率）是由预测价格 \(\hat{\pi}^{(n)}\) 产生的到达率，而 \(\hat{\lambda}^{(n)}\)（预测到达率）是能产生等于预测价格 \(\hat{\pi}^{(n)}\) 的价格的唯一 \(\lambda\) 值。换句话说，它是与价格预测 \(\hat{\pi}^{(n)}\) 一致（从个体优化角度看）的到达率。

注意，在这种平滑中，如果第 \(n\) 阶段的实际到达率小于（大于）预测到达率，则预测价格在第 \(n+1\) 阶段会增加（减少）。这与价格和到达率之间的反向关系一致。

同样，也可以让预测到达率的变化与预测价格和实际价格之间的差异成正比：

\(\hat{\lambda}^{(n+1)} - \hat{\lambda}^{(n)} = \omega(\hat{\pi}^{(n)} - \pi^{(n)}) ,\) (3.28)

在这里，

\(\pi^{(n)} = G(\hat{\lambda}^{(n)}) + \delta ,\)
\(\hat{\lambda}^{(n)} = \lambda(\hat{\pi}^{(n)}) .\)

也就是说，\(\pi^{(n)}\)（实际价格）是由预测到达率 \(\hat{\lambda}^{(n)}\) 产生的价格（在此设置中，这是第 \(n\) 阶段个体优化客户选择的到达率），而 \(\hat{\pi}^{(n)}\) 是能产生等于预测到达率 \(\hat{\lambda}^{(n)}\) 的到达率的唯一 \(\pi\) 值。换句话说，它是与客户选择 \(\lambda = \lambda^{(n)}\) 一致（从个体优化角度看）的价格。

与前一个变体类似，如果第 \(n\) 阶段的实际价格小于（大于）预测价格，则预测到达率在第 \(n+1\) 阶段会增加（减少）。

注意，(3.28) 等价于

\(\hat{\lambda}^{(n+1)} - \lambda^{(n)} = \omega \left( U'(\hat{\lambda}^{(n)}) - [G(\hat{\lambda}^{(n)}) + \delta] \right), \quad (3.29)\)

因为 \(U'(\hat{\lambda}^{(n)}) = \bar{\pi}^{(n)}\)。因此我们可以看到，在这个变体中，如果第 \(n\) 阶段的边际价值大于（小于）全价，则预测到达率在第 \(n+1\) 阶段会增加（减少），换句话说，如果需求曲线 \(D(\lambda) = U'(\lambda)\) 在 \(\lambda = \hat{\lambda}^{(n)}\) 处位于供给曲线 \(S(\lambda) = G(\lambda) + \delta\) 之上（之下）。

### 3.4 连续时间动态自适应算法

在本章迄今讨论的动态算法中，（预测的）到达率和价格在离散时间点发生变化，其演化由差分方程控制。正如我们所指出的，此类算法可以为用户在与队列长度和等待时间演化的时间尺度显著更长的时间尺度上对系统参数（如到达率和通行费）做出决策的系统提供模型。特别是，它们可能是系统在相继调整系统参数之间达到稳态（至少近似）的适当模型。

相比之下，当参数调整可以与拥塞度量的演化发生在相同的时间尺度上时，连续时间动态算法可能是合适的。它们是本节的主题。

我们假设与离散时间算法讨论中的相同基本模型，并在此为读者方便起见进行回顾。到达率 \(\lambda\) 是决策变量，\(\lambda\) 的可行区域是给定集合 \(A \subseteq [0, \infty)\)。除非另有说明，我们假设 \(A = [0, \infty)\)。存在一个效用函数 \(U(\lambda)\)，它衡量进入客户作为到达率 \(\lambda\) 的函数所获得的平均单位时间总价值。

对于给定的 \(\lambda\)，\(G(\lambda)\) 表示作业的平均等待成本。除了承担等待成本 \(G(\lambda)\) 之外，进入的客户可能还需要支付入场费（或通行费）\(\delta\)。通行费和等待成本之和 \(-\delta + G(\lambda)\) 构成了入场的全价。

与往常一样，我们的基本模型将假设个体优化客户。社会最优或设施最优解可以通过向进入客户收取适当的通行费来实现。回顾个体最优解的纳什均衡条件：

\(U'(\lambda) \le G(\lambda) + \delta ; \quad (3.30)\)
\(U'(\lambda) = G(\lambda) + \delta, \text{ if } \lambda > 0 . \quad (3.31)\)

现在假设到达率和通行费随连续时间演化。令 \(\lambda(t)\) 表示时间 \(t \ge 0\) 时的到达率。令 \(\delta(t)\) 表示时间 \(t \ge 0\) 时每个进入客户收取的通行费。令 \(\omega\) 为正常数。考虑微分方程

\(\frac{d}{dt}\lambda(t) = \omega \left( U'(\lambda(t)) - [G(\lambda(t)) + \delta(t)] \right). \quad (3.32)\)

我们对 (3.32) 的解释如下。设施运营商对每个进入客户收取通行费 \(\delta(t)\)。方程 (3.32) 对应于一种速率控制算法，其中流量根据进入系统的边际效用与全价（等待成本加通行费）之间的当前差异按比例进行调整。如果该差异为正（即，边际效用超过全价），则增加流量；如果为负，则减少流量。（如果 \(\lambda(t)\) 的当前值为零，则在后一种情况下，理解为速率控制算法将此流量保持为零，而不是进一步降低并使其为负。）

因此，合理地推测，只要 \(\delta(t) \to \delta\)，该算法就会收敛到满足纳什均衡条件 (3.30)、(3.31) 的 \(\lambda\) 值。

注意，连续时间动态算法的这个版本是离散时间算法第四个变体（参见 (3.29)）的连续时间类比，由差分方程控制，

\(\hat{\lambda}^{(n+1)} - \hat{\lambda}^{(n)} = \omega \left( U'(\hat{\lambda}^{(n)}) - [G(\hat{\lambda}^{(n)}) + \delta] \right),\)

然而，在连续时间设置中，我们允许通行费随时间变化，并消除了到达率上的“帽子”，尽管将 \(\lambda(t)\) 视为预测到达率是近似的，因为它是均衡到达率的预测（或估计）。

连续时间情况下动态算法的稳定性分析在分析和结果方面都与离散时间情况有些不同。特别是，我们将看到，与离散时间情况相反，连续时间中不可能发生混沌行为。

算法的具体行为取决于我们如何选择通行费 \(\delta(t)\)。如果 \(\delta(t) = \delta\)（固定通行费），我们将看到算法收敛到与固定通行费 \(\delta\) 相关的个体最优到达率。如果我们选择 \(\delta(t)\) 等于时间 \(t\) 的外部效应，算法将（不出所料地）收敛到社会最优到达率。最后，我们表明，当 \(\delta(t)\) 等于设施最优通行费的动态对应物时，算法收敛到设施优化问题最优性条件的一个解。然而，在这种情况下，由于最优性条件可能有多个解，算法可能不会收敛到设施优化问题的全局最优解。

我们将首先考虑社会优化的情况，因为个体优化和设施优化的情况都将通过


利用与具有变换效用或等待成本函数的社会优化问题的等价性。

#### 3.4.1 随时间变化的通行费算法：社会最优性

考虑带有

```
\(\delta(t) = \lambda(t)G'(\lambda(t)) .\) (3.33)
```

的微分方程（3.32）。

即，

```
\(\frac{d}{dt}\lambda(t) = \omega \left( U'(\lambda(t)) - [G(\lambda(t)) + \lambda(t)G'(\lambda(t))] \right) .\) (3.34)
```

在此情况下，通行费 \(\delta(t)\) 等于时刻 t 系统中流量的外部效应，因此时刻 t 的全价等于等待的边际成本。结果，微分方程右边与边际效用与等待边际成本之差成正比。在对应于该微分方程的动态系统的（正）稳态点处，该差值等于零，这正是（正）社会最优到达率的必要且充分条件。因此，我们可以合理地推测，该动态系统将收敛到社会最优到达率。

要正式证明此结果，令 \(\mathcal{U}(\lambda) := U(\lambda) - \lambda G'(\lambda)\)，即当到达率等于 \(\lambda\) 时的单位时间净效用。我们有

```
\(\mathcal{U}'(\lambda) = U'(\lambda) - [G(\lambda) + \lambda G'(\lambda)] .\) (3.35)
```

考虑 \(\mathcal{U}(\lambda(t))\)，其中 \(\lambda(t)\) 满足微分方程（3.32），且 \(\delta(t)\) 由（3.33）给出。由（3.35）、（3.32）和（3.33）可得

```
\(\frac{d}{dt}\mathcal{U}(\lambda(t)) = \mathcal{U}'(\lambda(t)) \cdot \frac{d}{dt}\lambda(t) = \omega \left( U'(\lambda(t)) - [G(\lambda(t)) + \lambda G'(\lambda(t))] \right)^2 ,\)
```

由此可知，除非最后一行括号内的量等于零，即除非 \(\lambda(t)\) 是一阶条件的解，否则 \(\mathcal{U}(\lambda(t))\) 随时间严格递增。因此，该算法收敛（伴随严格递增的总效用）到一阶条件的唯一解，如前所述，该解即为社会最优到达率（也是在收取社会最优通行费时个体优化客户的纳什均衡）。

该算法的实际实现要求系统运营商能够了解足够多的客户等待成本函数，以便对外部效应做出合理的近似。

有关该算法扩展到多类排队网络的内容，请参见第 8 章。

#### 3.4.2 固定通行费算法：个体最优性

考虑由微分方程（3.32）控制的动态系统，但现在假设对每个进入客户收取的通行费是一个固定量 \(\delta\)。微分方程现在为

\(\frac{d}{dt}\lambda(t) = \omega(U'(\lambda(t)) - [G(\lambda(t)) + \delta]) \quad (3.36)\)

如前所述，该系统的一个稳态点 \(\lambda\)（满足（3.30）、（3.31））是在对进入客户收取通行费 \(\delta\) 时个体优化客户的纳什均衡。事实上，它是与通行费 \(\delta\) 对应的唯一纳什均衡，且动态算法（3.36）全局收敛到该均衡。

为证明后两个断言，定义一个新的净效用函数 \(\hat{U}\)，如下：

\(\hat{U}(\lambda) := U(\lambda) - \int_0^\lambda (G(v) + \delta) dv.\)

在我们的假设下，很容易看出 \(\hat{U}(\lambda)\) 在 \(\lambda\) 中是凹的。（事实上，等待成本函数 \(G(\lambda)\) 不必是凸的，只需是非递减的。）因此，\(\hat{U}(\lambda)\) 具有一个唯一的全局最大值，即 \(KKT\) 条件的唯一解。但在此情况下，\(KKT\) 条件等价于上述纳什均衡条件。

新的净效用函数 \(\hat{U}(\cdot)\) 是由微分方程（3.36）控制的动态系统的 Lyapunov 函数，可通过以下论证看出。考虑 \(\hat{U}(\lambda(t))\)，其中 \(\lambda(t)\) 满足微分方程（3.36）。我们有

\(\frac{d}{dt}\hat{U}(\lambda(t)) = U'(\lambda(t)) \cdot \frac{d}{dt}\lambda(t)\)
\(= \omega(U'(\lambda(t)) - [G(\lambda(t)) + \delta])^2\)

由此可知，除非最后一行括号内的量等于零，即除非 \(\lambda(t)\) 是一阶条件的解，否则 \(\hat{U}(\lambda(t))\) 随时间严格递增。因此，该算法收敛（伴随严格递增的总效用）到一阶条件的唯一解，如前所述，该解是在收取固定通行费 \(\delta\) 时个体优化客户的纳什均衡。

我们还表明，算法收敛到的稳态点最大化了总变换效用 \(\hat{U}(\lambda)\)。但该目标函数没有明显的经济解释。

当然，如果在每个资源上将固定通行费设置为问题（\(P\)）全局最优流量分配时该资源上的外部效应，那么算法全局收敛到的纳什均衡将是全局最优流量分配。但实现该算法版本要求系统管理者知道全局最优流量分配及其相关外部效应。在许多（如果不是大多数）应用中，这可能是一个不现实的假设。相比之下，基于系统*当前使用*相关外部效应的随时间变化通行费算法可以在无需预先知道最优解的情况下实现。

#### 3.4.3 随时间变化的通行费算法：设施最优性

考虑带有

\(\delta(t) = \lambda(t)G'(\lambda(t)) - \lambda(t)U''(\lambda(t)) . \quad (3.37)\)

的微分方程（3.32）。

将 \(\delta(t)\) 代入（3.32）得到微分方程

\(\frac{d}{dt}\lambda(t) = \omega(U'(\lambda(t)) - [G(\lambda(t)) + \lambda(t)G'(\lambda(t)) - \lambda(t)U''(\lambda(t))]) . \quad (3.38)\)

在该系统的正稳态点 \(\lambda > 0\) 处，我们有

\(U'(\lambda) + \lambda U''(\lambda) - [G(\lambda) + \lambda G'(\lambda)] = 0 , \quad (3.39)\)

这是 \(\lambda > 0\) 为设施最优到达率的必要 KKT 条件（参见第 2 章中的方程（2.12））。为证明由微分方程（3.38）定义的动态算法收敛到这样的稳态点，我们将再次利用第 2 章备注 3 中指出的设施优化问题与具有修改效用函数 \(\tilde{U}(\lambda) := \lambda U'(\lambda)\) 的社会优化问题之间的等价性。对于这个变换后的社会优化问题，相关的动态算法由微分方程控制

\(\frac{d}{dt}\lambda(t) = \omega\left(\tilde{U}'(\lambda(t)) - [G(\lambda(t)) + \lambda(t)G'(\lambda(t))]\right) , \quad (3.40)\)

这与微分方程（3.38）等价。定义一个新的净效用函数 \(\tilde{U}_\lambda\)，如下：

\(\tilde{U}(\lambda) := \tilde{U}(\lambda) - \lambda G(\lambda) .\)

注意

\(\tilde{U}'(\lambda) = \tilde{U}'(\lambda) - G(\lambda) + \lambda G'(\lambda)\)
\(= U'(\lambda) + \lambda U''(\lambda) - G(\lambda) + \lambda G'(\lambda) . \quad (3.41)\)

函数 \(\tilde{U}(\cdot)\) 是由微分方程（3.40）控制的动态系统的 Lyapunov 函数，可通过以下论证看出。考虑 \(\tilde{U}(\lambda(t))\)，其中 \(\lambda(t)\) 满足微分方程（3.38）。我们有

\(\frac{d}{dt}\tilde{U}(\lambda(t)) = \tilde{U}'(\lambda(t)) \cdot \frac{d}{dt}\lambda(t)\)
\(= \omega(U'(\lambda(t)) + \lambda(t)U''(\lambda(t)) - [G(\lambda(t)) + \lambda(t)G'(\lambda(t))])^2 ,\)

由此可知，除非最后一行括号内的量等于零，即除非 \(\lambda(t)\) 是设施最优到达率必要条件（3.39）的解，否则 \(\tilde{U}(\lambda(t))\) 随时间严格递增。因此，该算法收敛（伴随严格递增的总效用）到（3.39）的一个解（如前所述，该解是在收取通行费 \(\delta = \lambda G'(\lambda) - \lambda U''(\lambda)\) 时个体优化客户的纳什均衡）。然而，由于修改后的效用函数 \(\tilde{U}(\lambda)\) 不必是凹的（如我们所观察到的），算法收敛到的（3.39）的解不一定是设施优化问题的全局最优解。





### 3.5 连续时间动态算法：变体

与离散时间情况一样，我们可以通过选择（i）到达率或价格是否根据微分方程演变，以及（ii）微分方程右侧是否涉及到达率差异或价格差异，来构建连续时间动态算法的变体。为说明起见，我们将考虑其中一种变体，并将其他变体的分析留给读者。

考虑第3.3节离散时间模型第二种变体的连续时间类比，其中预测到达率 \(\hat{\lambda}^{(n)}\) 在离散阶段 \(n = 0, 1, \dots\) 通过对先前预测和实际到达率进行平滑来更新。控制差分方程为 (3.26)。在连续时间中，该差分方程由以下微分方程取代：

\(\frac{d}{dt}\lambda(t) = \omega \left( \Lambda \bar{F}(G(\lambda(t)) + \delta(t)) - \lambda(t) \right) .\) (3.42)

（我们在此及此后本节假设，效用函数由以速率 \(\Lambda\) 到达、随机回报服从分布函数 \(F(\cdot)\) 的潜在客户生成。）与离散时间情况一样，微分方程右侧括号内的量是时间 \(t\) 时实际到达率与预测到达率之差。如果该差为正（负），则时间 \(t\) 时预测到达率的增加率为正（负）。

要将此算法应用于个体优化情况，我们取 \(\delta(t) = \delta\)，其中 \(\delta\) 为给定的固定通行费。对于社会优化情况，我们取 \(\delta(t) = \lambda(t)G'(\lambda(t))\) —— 时间 \(t\) 的外部效应。

这种连续时间动态算法的变体是否收敛，如果收敛，是否收敛到适当的值（例如，个体优化情况下的唯一纳什均衡，社会优化情况下 \(\mathcal{U}(\lambda)\) 的唯一全局最大值）？对这两个问题的答案都是“是”，如下述论证所示。

利用恒等式 \(\lambda = \Lambda F(U'(\lambda))\)，我们可以将微分方程 (3.42) 改写为等价形式为

\(\frac{d}{dt}\lambda(t) = \omega \left( \Lambda \bar{F}(G(\lambda(t)) + \delta(t)) - \Lambda F(U'(\lambda(t))) \right) .\) (3.43)

由于 \(\bar{F}(\cdot)\) 严格递减且连续，可得

\(\frac{d}{dt}\lambda(t) \left\{ \begin{array}{c} > \\ = \\ < \end{array} \right. 0 \Leftrightarrow U'(\lambda(t)) - [G(\lambda(t)) + \delta(t)] \left\{ \begin{array}{c} > \\ = \\ < \end{array} \right. 0 .\)

现在考虑社会优化情况，其中 \(\delta(t) = \lambda(t)G'(\lambda(t))\)。（个体优化情况的论证类似。）回顾净效用函数，

\(\mathcal{U}(\lambda) = U(\lambda) - \lambda G(\lambda) ,\)

其一阶导数由以下给出

\(\mathcal{U}'(\lambda) = U'(\lambda) - G(\lambda) - \lambda G'(\lambda)\).

考虑 \(\mathcal{U}(\lambda(t))\)，其中 \(\lambda(t)\) 满足微分方程 (3.43)。我们有

\(\begin{aligned} \frac{d}{dt}\mathcal{U}(\lambda(t)) &= \mathcal{U}'(\lambda(t)) \cdot \frac{d}{dt}\lambda(t) \\ &= \left( U'(\lambda(t)) - [G(\lambda(t)) + \lambda(t)G'(\lambda(t))] \right) \cdot \left( \frac{d}{dt}\lambda(t) \right) \\ &= \left( U'(\lambda(t)) - [G(\lambda(t)) + \delta(t)] \right) \cdot \left( \frac{d}{dt}\lambda(t) \right) . \end{aligned}\)

但上述论证表明，该方程最后一行右侧第一个括号内的量分别为 \(>0, =0, <0\)，当且仅当第二个括号内的量为 \(>0, =0, <0\)。因此，该方程右侧对所有 \(t\) 都严格为正（即，\(\mathcal{U}(\lambda(t))\) 随时间严格递增），除非其等于零，在这种情况下 \(\lambda(t)\) 是一阶条件的解。由此可知，该算法收敛（净效用严格递增）到社会优化一阶条件的唯一解。

固定通行费 \(\delta\)（个体优化）情况下的论证使用变换后的净效用函数 \(\tilde{\mathcal{U}}(\cdot)\)（参见第3.4.2节），并沿类似思路进行。我们将填充细节留给读者。

### 3.6 尾注

### 第 3.2 节

如前所述，本节材料摘自 Rump 和 Stidham [170]，其中可找到结果的证明。关于指数平滑的背景，参见 Bails 和 Peppers [10]。自适应预期在 Carter 和 Maddock [31] 中有更详尽的讨论。这种客户行为模型比第2章和通信网络文献中大多数流量控制研究中的模型（参见 [97, 22, 30, 24, 25, 57, 56, 26, 58, 200, 119, 187, 70, 71]）更一般且更不近视，后者使用 \(\omega = 1\) 假设客户具有静态预期。关于经济学中经典供给驱动模型的讨论，参见，例如，Chiarella [39]。

### 第 3.2.1 节

遵循 Friedman 和 Landsberg [70]，如果假设线性等待成本和有限回报（\(a < \infty\)），则不难证明，只要容量足够，均衡在自适应预期下将全局稳定。然而，这些假设使得该结果相当薄弱，正如我们刚刚在定理3.1中确立的那样，一般来说容量 \(\mu > \underline{\mu}\) 就足够了。

对于这种特殊情况，Stidham [187] 和 Friedman 与 Landsberg [70] 研究了在静态预期下到达率 \(\lambda^{(n)} = \Lambda F(\hat{\pi}^{(n)})\) 的动态：$\tilde{\pi}_n = \pi^{(n-1)} = \pi + h W_p(\lambda^{(n-1)})$。在这种情况下，$\lambda^{(n)} = T_\mu(\lambda^{(n-1)})$，其中 $T_\mu(\Lambda) := \Lambda F(\pi + h W_p(\Lambda))$。Friedman 和 Landsberg [70] 表明存在一个 $\mu_g$，使得对于 $\mu > \mu_g$ 和所有 $\lambda \in (0, \Lambda F(0)]$，都有 $|(\partial/\partial \lambda) T_\mu(\lambda)| < 1$。这意味着 $T_\mu(\lambda)$ 是一个压缩映射，因此只要容量 \(\mu\) 足够，均衡到达率就是全局稳定的。（我们假设，对于所有 \(\lambda \ge 0\)，都存在一个 \(\mu\) 使得 \(h(\partial/\partial \lambda) W_p(\lambda) \le \varepsilon\)。）

参见 Sandfur [172] 了解均衡稳定（不稳定）的证明，条件是 $|\frac{\partial}{\partial \lambda} H_\mu(\pi_g^*)| < 1$（$|\frac{\partial}{\partial \lambda} H_\mu(\pi_g^*)| > 1$）。定理3.4的证明见 Sandfur [172]，定理4.6。定理3.5的证明见 Lorenz [133]。

关于混沌的正式定义，我们将读者引向 Devaney [53]、[133] 和 [172]，这些都是该主题的优秀入门读物。

排队系统中的混沌行为是文献中直到最近才被涉及的话题。Chase、Serrano 和 Ramadge [33] 分析了在满载下运行的多类确定性流体模型。他们考察了切换到达模型和切换服务器模型。对于前一种模型，在阈值策略下运行（当队列水平低于阈值时，将进入流量切换到队列），他们通过将切换时点嵌入的过程作为离散时间动态系统进行分析，表明混沌可能发生。Whitt [198] 研究了确定性多类排队网络，并表明各节点队列长度的演化表现出对初始条件敏感的行为——混沌系统的一个特征。本节的模型与这两篇论文都不同，因为它允许随机排队过程，但我们关注的是动态输入定价机制的稳定性或混沌，而非排队过程本身。然而，由于我们假设客户对拥塞的自适应响应基于平均等待，我们能够将多期定价问题表述为确定性动态系统。

Masuda 和 Whang [141] 研究了Jackson排队网络，并分析了具有自适应预期（指数平滑）的离散时间动态定价算法（以及其他自适应算法）的稳定性区域。他们的论文可以被视为将本节的 $M/M/1$ 模型扩展到排队网络。然而，他们没有考虑不稳定区域中混沌行为的可能性。

### 第 3.4.1 节

在动态系统理论的语言中（参见，例如，Perko [156]），由 (3.32)-(3.33) 定义的动态系统是一个梯度系统（参见 [156] 第176页的定义3），而 $\mathcal{U}$ 是相关的Lyapunov函数。Kelly 等人 [109] 为互联网模型引入了该算法的一个推广，该模型可被解释为多类排队网络。[109] 的算法可被视为互联网中使用的 $TCP/IP$ 协议的简化抽象（参见 Jacobsen [96]）。关于单类和多类排队网络的扩展，参见第7章和第8章。





## 多类队列中的最优到达率

为多类队列选择到达率是第 1 章介绍的主题之一。通过一个包含两个类的简单示例，我们看到社会优化的目标函数可能有多个局部最大值，这可能会使寻找实现这些到达率的最优到达率和通行费（入场费）的过程变得复杂。在本章中，我们回到这个主题并更详细地审视它。我们首先介绍多类队列的一般模型，然后考虑几种特殊情况，具体取决于等待成本的结构以及用于选择服务哪个类的队列规则。具体来说，我们考虑 FIFO 规则和静态优先级规则。

我们考虑熟悉的最优性准则——个体最优、社会最优和设施最优——以及一个新的准则：类个体性。我们展示了如何通过收取适当的入场费或通行费，将由个体优化客户生成的均衡解转换为社会、类或设施最优解。我们还研究了在离散时间和连续时间下，针对自适应客户行为的各种动态算法中均衡解的稳定性。

我们的结果表明，以下问题的答案——(1) 一阶最优性条件是否有唯一解？以及 (2) 动态算法是否稳定？——相当复杂地取决于模型假设。

### 4.1 一般多类模型：制定

我们的模型是第 2 章中所介绍模型的多类推广，其中到达率是决策变量。在这里，必须为多个客户类中的每一个选择到达率。仅包含两个类的特殊情况在第 1 章第 1.4 节中介绍过。

与我们在第 2 章中发展单类模型的方式一样，我们从模型的抽象制定开始，该模型由到达率、入场费以及具有指定属性的效用函数和等待成本函数定义。然后我们介绍具体的随机模型（例如，稳态下的 M/GI/1 队列），这些模型实例化了这些属性。

我们考虑一个为 m 个不同类别的客户提供服务的设施，这些类别标记为 \(i \in M\)，其中 \(M := \{1, 2, ..., m\}\)。类-\(i\) 作业以平均到达率 \(\lambda_i\) 到达。类到达率是决策变量。\(\lambda_i\) 的可行值集合表示为 \(A_i\)。我们的默认假设是 \(A_i = [0, \infty)\)，\(i \in M\)。与单类模型一样，对我们的模型和结果进行修改以允许更一般的可行集通常是简单的。

我们假设类 \(i\) 每单位时间获得的总效用是 \(\lambda_i\) 的一个函数 \(U_i(\lambda_i)\)。我们的默认假设是 \(U_i(\lambda_i)\) 在 \(\lambda_i \in A_i\) 中是非递减、可微和凹的。在第 2 章中，我们展示了当这些假设（特别是可微性）被放宽时，理论需要如何修改。我们还展示了当存在潜在到达客户的泊松过程并遵循概率性加入规则时，这种形式的值函数如何产生。我们不需要在此重复此分析，因为它适用于分别考虑的每个类。

与吞吐量的好处相平衡的是客户在系统中花费的时间所造成的成本。对于给定的到达率向量 \(\boldsymbol{\lambda} = (\lambda_i, i \in M)\)，令 \(G_i(\boldsymbol{\lambda})\) 表示类-\(i\) 客户的平均等待成本，对问题期间到达的所有类-\(i\) 客户进行平均。我们的默认假设是 \(G_i(\boldsymbol{\lambda})\) 取值在 \([0, \infty]\) 中，在 \(\lambda_i \in A_i\) 中是可微且严格递增的，并在 \(\lambda_k \ge 0, k \neq i\) 中是可微且非递减的。我们将详细考虑的一个特殊情况是线性等待成本的情况，其中 \(G_i(\boldsymbol{\lambda}) = h_i W_i(\boldsymbol{\lambda})\)，其中 \(W_i(\boldsymbol{\lambda})\) 是当到达率向量为 \(\boldsymbol{\lambda}\) 时类-\(i\) 客户在系统中的平均等待时间，而 \(h_i > 0\) 是类-\(i\) 客户在系统中每单位时间的成本。

为了完全的一般性，我们已允许类-\(i\) 的等待成本取决于所有到达率。在后续章节中处理的特殊情况中，这种依赖有时仅通过所有类或类子集的到达率之和体现。

最后，我们假设每个加入系统的类-\(i\) 客户都要收取入场费或通行费 \(\delta_i\)。通行费和等待成本之和构成了类 \(i\) 的*全价*入场费，我们通常用 \(\pi_i\) 表示，或者在希望强调其对固定 \(\delta_i\) 的 \(\boldsymbol{\lambda}\) 依赖性时用 \(\pi_i(\boldsymbol{\lambda})\) 表示。因此我们有

\(\pi_i(\boldsymbol{\lambda}) = \delta_i + G_i(\boldsymbol{\lambda}) \).

在分析各种最优性准则之前，我们考虑一些满足我们基本假设的随机模型示例。这些模型的详细发展和分析将在后续章节中进行。

#### 4.1.1 示例：具有线性等待成本的 M/GI/1 队列

为了明确概念，让我们考虑一个随机排队模型，其稳态行为实例化了我们一般模型的属性。该模型是一个多类 \(M/GI/1\) 队列。

假设类 \(i\) (\(i \in M\)) 的客户按照平均到达率 \(\lambda_i\) 的泊松过程到达，其中参数 \(\lambda_i\) 是一个决策变量，从集合 \(A_i = [0, \infty)\) 中选择。类间到达时间和服务时间相互独立。具体来说，类 \(i\) 的第 \(n\) 个到达客户带来随机量的工作 ($S_i^{(n)}$)，其中 $S_i^{(1)}, S_i^{(2)}, \dots$ 相互独立且同分布为一个通用随机变量 $S_i$。单服务器以单位速率确定性地执行工作。因此，类-$i$ 作业的服务时间分布为 $S_i$。设 $S_i$ 的均值和二阶矩分别为 $\mathbb{E}[S_i] = 1/\mu_i$ 和 $\mathbb{E}[S_i^2] = 2\beta_i/\mu_i^2, \beta_i \ge 1/2$。

##### 4.1.1.1 FIFO 队列规则

假设客户按到达顺序一次一个地服务，不中断（先进先出或 FIFO 队列规则）。令 \(D(\lambda)\) 表示该系统的稳态预期延迟（排队等待时间）。由于队列规则不根据类别区分作业，稳态预期延迟对所有类别都相同。

Pollaczek-Khintchine 公式给出

\(D(\lambda) = \frac{\sum_{k \in M} \lambda_k \beta_k / \mu_k^2}{1 - \sum_{k \in M} \lambda_k / \mu_k}, \quad (4.1)\)

受稳定性条件约束，

\(\sum_{k \in M} \lambda_k / \mu_k < 1 . \quad (4.2)\)

当此条件不成立时，\(D(\lambda) = \infty\)。

令 \(W_i(\lambda)\) 表示类-\(i\) 作业在稳态下在系统中的预期等待时间。那么（同样受 (4.2) 约束）

\(\begin{aligned} W_i(\lambda) &= D(\lambda) + \frac{1}{\mu_i} \\ &= \frac{\sum_{k \in M} \lambda_k \beta_k / \mu_k^2}{1 - \sum_{k \in M} \lambda_k / \mu_k} + \frac{1}{\mu_i} . \end{aligned}\)

由此可知，类-\(i\) 的等待成本函数 \(G_i(\lambda)\) 由以下给出

\(\begin{aligned} G_i(\lambda) &= h_i W_i(\lambda) \\ &= h_i \left( \frac{1}{\mu_i} + \frac{\sum_{k \in M} \lambda_k \beta_k / \mu_k^2}{1 - \sum_{k \in M} \lambda_k / \mu_k} \right) , \end{aligned} \quad (4.3)\)

如果 (4.2) 不成立，则 \(G_i(\lambda) = \infty\)。

可以轻松验证，以这种方式定义的 \(G_i(\lambda)\) 满足我们的基本假设；也就是说，\(G_i(\lambda)\) 在 \(\lambda_i \ge 0\) 中是可微且严格递增的，并在 \(\lambda_k \ge 0, k \neq i\) 中是可微且非递减的（实际上，严格递增）。

在服务时间与类别无关的特殊情况下，均值为 \(1/\mu\)，二阶矩为 \(2\beta/\mu^2\)，稳态预期延迟仅取决于总到达率 \(\lambda = \sum_{k \in M} \lambda_k\)，并由以下给出

\(D(\lambda) = \frac{\lambda \beta}{\mu(\mu - \lambda)} , \quad (4.4)\)



这（当然）与单类 $M/GI/1$ 排队系统中的稳态预期延迟一致。系统中的稳态预期等待时间也仅取决于总到达率 $\lambda$，并由以下公式给出

```
W(\lambda) = \frac{\lambda \beta}{\mu(\mu - \lambda)} + \frac{1}{\mu} .
```

由此可知，类别 $i$ 的等待成本函数仅取决于 $\lambda$，并由以下公式给出

```
G_i(\lambda) = h_i W(\lambda) = h_i \left( \frac{\lambda \beta}{\mu(\mu - \lambda)} + \frac{1}{\mu} \right) . \quad (4.5)
```

##### 4.1.1.2 非抢占式优先级队列规则

假设顾客按类别顺序服务，类别 1 获得最高优先级，类别 2 获得次高优先级，依此类推。当顾客到达空闲系统时，该顾客立即进入服务。服务完成时，队列中最高优先级类别的顾客立即进入服务。顾客的服务一旦开始，永远不会被中断。（没有抢占。）

在此情况下，类别 $i$ 的稳态预期延迟（排队等待时间），记为 $D_i(\lambda)$，由以下公式给出

```
D_i(\lambda) = \frac{\sum_{k=1}^m \lambda_k \beta_k / \mu_k^2}{(1 - \sum_{k=1}^{i-1} \lambda_k / \mu_k)(1 - \sum_{k=1}^i \lambda_k / \mu_k)} , \quad (4.6)
```

需满足稳定性条件，

```
\sum_{k=1}^i \lambda_k / \mu_k < 1 . \quad (4.7)
```

当该条件不成立时，$D_i(\lambda) = \infty$。类别 $i$ 在系统中的稳态预期等待时间由以下公式给出

```
W_i(\lambda) = D_i(\lambda) + \frac{1}{\mu_i} . \quad (4.8)
```

由此可知，类别 $i$ 的等待成本函数 $G_i(\lambda)$ 由以下公式给出

```
G_i(\lambda) = h_i W_i(\lambda) = h_i \left( \frac{\sum_{k=1}^m \lambda_k \beta_k / \mu_k^2}{(1 - \sum_{k=1}^{i-1} \lambda_k / \mu_k)(1 - \sum_{k=1}^i \lambda_k / \mu_k)} + \frac{1}{\mu_i} \right) , \quad (4.9)
```

当 (4.7) 成立时成立，当 (4.7) 不成立时 $G_i(\lambda) = \infty$。

可以轻松验证以这种方式定义的 $G_i(\lambda)$ 满足我们的基本假设；即，$G_i(\lambda)$ 在 $\lambda_i \ge 0$ 处可微且严格递增，在 $\lambda_k \ge 0, k \neq i$ 处可微且非递减。

##### 4.1.1.3 抢占式恢复优先级队列规则

假设顾客按类别顺序服务，类别 1 获得最高优先级，类别 2 获得次高优先级，依此类推。当顾客到达空闲系统时，该顾客立即进入服务。服务完成时，队列中最高优先级类别的顾客立即进入服务。如果在低优先级顾客正在服务时有高优先级顾客到达，则该服务被中断，高优先级顾客立即进入服务。在系统中不再有高优先级顾客的下一时刻，低优先级顾客的服务将从中断处恢复。

在此情况下，稳态预期延迟（排队等待时间）\(D_i(\lambda)\) 仅通过 \(\lambda\) 的前 \(i\) 个分量依赖于 \(\lambda\)，并由以下公式给出

\(D_i(\lambda) = \frac{\sum_{k=1}^i \lambda_k \beta_k / \mu_k^2}{(1 - \sum_{k=1}^{i-1} \lambda_k / \mu_k)(1 - \sum_{k=1}^i \lambda_k / \mu_k)},\)

当 (4.7) 成立时成立，当 (4.7) 不成立时 \(D_i(\lambda) = \infty\)。在此上下文中，延迟定义为首次进入服务前在排队中的等待时间。类别 \(i\) 在系统中的稳态预期等待时间由以下公式给出

\(W_i(\lambda) = D_i(\lambda) + \frac{(\sum_{k=1}^{i-1} \rho_k)(1/\mu_i)}{1 - \sum_{k=1}^{i-1} \rho_k} + \frac{1}{\mu_i}.\)

该表达式中的第二项是首次进入服务后在排队中的预期等待时间，由抢占引起。第三项是服务中的预期时间。第二项和第三项之和，即，

\(\frac{1/\mu_i}{1 - \sum_{k=1}^{i-1} \rho_k},\)

构成预期完成时间，其中完成时间定义为从首次进入服务到服务完成的时间。类别 \(i\) 的等待成本函数 \(G_i(\lambda)\) 由以下公式给出

\(G_i(\lambda) = h_i W_i(\lambda)\)

当 (4.7) 成立时成立，当 (4.7) 不成立时 \(G_i(\lambda) = \infty\)。

同样，可以轻松验证以这种方式定义的 \(G_i(\lambda)\) 满足我们的基本假设；即，$G_i(\lambda)$ 在 $\lambda_i \ge 0$ 处可微且严格递增，在 $\lambda_k \ge 0, k \neq i$ 处可微且非递减。

### 4.2 一般多类模型：最优解

与我们之前的模型一样，决策问题的解取决于谁在做决策。在多类情况下，决策可以由单个顾客做出，每个顾客仅关心自身的净效用（个体最优），由代表整个类别的代理人做出（类别最优），或由系统操作员做出，系统操作员可能有兴趣最大化所有顾客的总净效用（*社会最优*）或最大化利润（*设施最优*）。请注意，类别最优是一个新概念，适用于多类系统。类别最优介于个体最优和社会最优之间，因为类别代理人考虑了其类别内部的交互作用（包括外部效应），但不考虑与其他类别的交互作用。

通常，我们将有兴趣了解设施操作员是否以及如何选择通行费值，以诱导个体优化顾客以符合社会或设施最优的方式行为。一般来说，通行费可以（并且需要）是类别相关的。类别相关的通行费假设收取通行费的设施操作员能够可靠地识别到达顾客属于哪个类别。

#### 4.2.1 个体最优到达率

现在回到一般模型，让我们从仅关心自身净效用（并希望最大化该效用，即个体最优）的类别 \(i\) 到达顾客的角度考虑决策问题。假设给定完整入场价格 \(\pi_i(\lambda)\)，作为 \(\lambda \ge 0\) 的函数。我们假设 \(\pi_i(\cdot)\) 取值在 \([0, \infty]\) 之间，并且对于每一组固定的 \(\lambda_k \ge 0, k \neq i\)，\(\pi_i(\cdot)\) 在 \(\lambda_i \ge 0\) 处可微且严格递增。（在本章的单设施模型中，\(\pi_i(\lambda) = \delta_i + G_i(\lambda)\)，即类别 \(i\) 的通行费与等待成本之和。但是，遵循我们通常的方法，我们将首先在更一般的环境中发展理论，其中完整价格 \(\pi_i(\lambda)\) 保持未指定。这种一般性在我们处理第 8 章中的多类排队网络时将很有用。）

我们对类别 \(i\) 顾客个体最优的分析与第 2 章中单类模型的分析相平行。对于完整入场价格的特定值 \(\pi_i\)，仅关心最大化自身净效用的类别 \(i\) 到达顾客，如果加入所获得的价值超过 \(\pi_i\) 则会加入，如果低于 \(\pi_i\) 则会放弃，如果等于 \(\pi_i\) 则在加入和放弃之间无所谓。边际效用 \(U'_i(\lambda_i)\) 表示当类别 \(i\) 的到达率等于 \(\lambda_i\) 时，边际类别 \(i\) 用户所获得的价值。在个体最优到达率下，边际用户在加入和放弃之间无所谓，因此

```
\(U'_i(\lambda_i) = \pi_i, \quad (4.13)\)
```

如果该方程在 \(A_i = [0, \infty)\) 中有解。如果 \(U'_i(0) < \pi_i\)，则 (4.13) 在 \(A_i = [0, \infty)\) 中无解：在这种情况下，没有用户有任何加入的动机，我们设置 \(\lambda_i = 0\)。如果 \(U'_i(0) \ge \pi_i\)，则由于 \(U'_i(\lambda_i)\) 在 \(\lambda_i\) 中是连续且非递增的，(4.13) 在 \(A_i = [0, \infty)\) 中有解。（为了避免平凡情况，我们将假设 \(\lim_{\lambda \to \infty} U'_i(\lambda) < \pi_i\)。）因此，对于固定价格 \(\pi_i\)，类别 \(i\) 的个体最优到达率由以下条件表征：

```
\(U'_i(\lambda_i) \le \pi_i,\)
\(U'_i(\lambda_i) = \pi_i, \text{ if } \lambda_i > 0.\)
```




现在假设 $\pi_i = \pi_i(\lambda)$ 对于 $\lambda = (\lambda_1, \dots, \lambda_i, \dots, \lambda_m)$，其中 $\lambda_i$ 对每个类 $i \in M$ 满足这些条件。此时系统处于均衡状态：任何单方面行动的个体优化客户都没有动机偏离其当前行为。在这种情况下，$\lambda = (\lambda_i, i \in M)$ 对每个类 $i \in M$ 满足以下条件：

$$
U'_i(\lambda_i) \le \pi_i(\lambda) \qquad (4.14)
$$

$$
U'_i(\lambda_i) = \pi_i(\lambda) \text{, if } \lambda_i > 0 \qquad (4.15)
$$

这些是必须由个体最优到达率向量满足的均衡条件，我们将其表示为

$$
\lambda^e = (\lambda_i^e; i \in M) .
$$

等价的均衡条件如下：

$$
\pi_i(\lambda) - U'_i(\lambda_i) \ge 0, \text{ for all } i \in M ,
$$

$$
\lambda_i \ge 0, \text{ for all } i \in M ,
$$

$$
\lambda_i(\pi_i(\lambda) - U'_i(\lambda_i)) = 0 , \text{ for all } i \in M .
$$

注意，等式约束采用互补松弛条件的形式。这种均衡条件的形式将有助于比较个体优化与社会优化及设施优化。

##### 4.2.1.1 个体最优解的存在性与唯一性

现在让我们关注 $\pi_i(\lambda) = G_i(\lambda) + \delta_i, i \in M$ 的情况。个体最优到达率向量 $\lambda^e$ 满足的均衡条件现在变为

$$
U'_i(\lambda_i) \le G_i(\lambda) + \delta_i \qquad (4.16)
$$

$$
U'_i(\lambda_i) = G_i(\lambda) + \delta_i , \text{ if } \lambda_i > 0 \qquad (4.17)
$$

对所有 $i \in M$ 成立。在温和的技术假设下，我们可以证明这些均衡条件存在唯一解。

### 假设 1

存在一个紧致多面凸集 $\bar{A} \subseteq A := \prod_{i \in M} A_i$，使得

- 1. 对所有 $i \in M$ 和 $\lambda \in \bar{A}$，$G_i(\lambda) < \infty$；
- 2. 对所有 $i \in M$，对所有 $\lambda \in A - \bar{A}$，$U'_i(\lambda_i) < G_i(\lambda) + \delta_i$。

### 定理 4.1
在假设 1 下，均衡条件 (4.16)、(4.17) 存在唯一解，该解刻画了个体最优到达率向量 $\lambda^e$。

本定理的证明推迟到下一节，因为它依赖于构建一个与个体优化问题等价的类优化问题。

#### 4.2.2 类最优到达率

我们现在从每个类的管理者角度考虑该问题。类 $i$ 的类管理者关注的是类 $i$ 作业单位时间获得的净收益 $B_i(\lambda)$ 的最大化，其中

$$
B_i(\lambda) := U_i(\lambda_i) - \lambda_i(G_i(\lambda) + \delta_i) . \quad (4.18)
$$

给定其他参与者的固定策略（即固定的到达率值 $\lambda_k, k \neq i$），类 $i$ 管理者的最优策略因此是选择一个 $\lambda_i$ 值，使得

$$
\lambda_i = \arg \max_{\lambda_i (\ge 0)} B_i(\lambda_1, \dots, \lambda_i, \dots, \lambda_m) =: \Gamma_i(\lambda) .
$$

（注意 $\Gamma_i(\lambda)$ 仅通过 $k \neq i$ 依赖于 $\lambda = (\lambda_1, \dots, \lambda_i, \dots, \lambda_m)$。）令 $\lambda^* = (\lambda_1^*, \dots, \lambda_m^*)$ 表示这个 $m$ 人博弈的纳什均衡，即没有参与者有动机单方面偏离其当前策略的向量 $\lambda$。因此，

$$
\lambda_i^* = \Gamma_i(\lambda^*) , \quad i \in M .
$$

因此，纳什均衡 $\lambda^*$ 是不动点方程

$$
\lambda = \Gamma(\lambda) ,
$$

的解，其中 $\Gamma(\lambda) := (\Gamma_1(\lambda), \dots, \Gamma_m(\lambda))$ 。

对每个 $i \in M$，以下 $KKT$ 条件是 $\lambda_i$ 最大化 $B_i(\lambda)$ 的必要条件，其中 $\lambda_k$ 对 $k \neq i$ 固定：

$$
U_i'(\lambda_i) \le G_i(\lambda) + \lambda_i \frac{\partial}{\partial \lambda_i} G_i(\lambda) + \delta_i , \quad (4.19)
$$

$$
U_i'(\lambda_i) = G_i(\lambda) + \lambda_i \frac{\partial}{\partial \lambda_i} G_i(\lambda) + \delta_i , \quad \text{if } \lambda_i > 0 . \quad (4.20)
$$

因此，为了使分配 $\lambda = (\lambda_i, i \in M)$ 成为类最优，(4.19) 和 (4.20) 必须对所有 $i \in M$ 同时成立。

##### 4.2.2.1 类最优解的存在性与唯一性

在温和的技术假设下，我们可以证明 $KKT$ 条件 (4.19) 和 (4.20) 存在唯一解，因此算子 $\Gamma(\cdot)$ 存在唯一不动点——即唯一的类最优解。

### 假设 2
存在一个紧致凸集 $\tilde{A} \subseteq A = \prod_{i \in M} A_i$，使得

- 1. 对所有 $i \in M$ 和 $\lambda \in \tilde{A}$，$G_i(\lambda) < \infty$；
- 2. 对所有 $\lambda \in A$，存在一个 $\lambda' = (\lambda'_k, k \in M) \in \tilde{A}$，使得对所有 $i \in M$ 都有 $B_i(\lambda') \ge B_i(\lambda)$。

对所有 $i \in M$ 和所有 $\lambda$，令 $H_i(\lambda) := \lambda G_i(\lambda)$ 。

### 假设 3
对所有 $i \in M$，$H_i(\boldsymbol{\lambda})$ 是 $\lambda_i$ 的凸函数，对于每组固定的 $\lambda_k, k \neq i$ 的值，使得 $\boldsymbol{\lambda} = (\lambda_k, k \in M) \in \bar{A}$。

假设 2 确保在不损失最优性的前提下，寻找类最优解可以限制在紧致凸集 $\bar{A}$ 中（其中净收益回报函数 $B_i(\boldsymbol{\lambda})$ 都是有限值的）。因此，类优化问题的均衡解是一个点 $\boldsymbol{\lambda}^* \in \bar{A}$，使得

$$
B_i(\boldsymbol{\lambda}^*) = \max_{\{\lambda_i\}} \{ B_i(\lambda_1^*, \dots, \lambda_i, \dots, \lambda_m^*) | (\lambda_1^*, \dots, \lambda_i, \dots, \lambda_m^*) \in \bar{A} \} , \quad i \in M . \quad (4.21)
$$

假设 3 确保 $B_i(\boldsymbol{\lambda})$ 在 $\boldsymbol{\lambda}$ 中是连续的，在 $\lambda_i$ 中是凹的，对于每组固定的 $\lambda_j, j \neq i$ 的值，使得 $\boldsymbol{\lambda} = (\lambda_1, \dots, \lambda_i, \dots, \lambda_m) \in \bar{A}$。

##### 4.2.2.2 示例：具有线性等待成本和 FIFO 队列纪律的 M/GI/1 排队系统

在此示例中，我们有

$$
G_i(\boldsymbol{\lambda}) = h_i W_i(\boldsymbol{\lambda})
$$

$$
= h_i \left( \frac{1}{\mu_i} + \frac{\sum_{k \in M} \lambda_k \beta_k / \mu_k^2}{1 - \sum_{k \in M} \lambda_k / \mu_k} \right)
$$

（参见第 4.1.1.1 节中的公式 (4.3)）。

### 练习 1
证明在这种情况下，$G_i(\boldsymbol{\lambda})$ 关于 $\lambda_i$ 是凸的且单调非递减的，对于每组固定的 $\lambda_k, k \neq i$ 的值，并且因此假设 3 成立。

### 练习 2
假设对所有 $i \in M$，当 $\lambda_i \to \infty$ 时 $U_i(\lambda_i) \to 0$。证明假设 2 成立。

在假设 2 和 3 下，受约束的净收益优化问题集 (4.21) 满足凹 $m$ 人非合作博弈的一般假设（参见 Rosen [161]）。[161] 的定理 1 然后确立了类优化问题均衡解的存在性。

仍需证明均衡点是唯一的。由于博弈中每个参与者的策略空间现在可能通过约束 $\boldsymbol{\lambda} \in \bar{A}$ 依赖于其他参与者的策略，因此所有参与者的同时策略空间 $\bar{A}$ 是 Rosen 所称的 _耦合约束集_。在具有耦合约束集的凹 $m$ 人博弈的一般情况下，满足 $KKT$ 条件的非负乘数通常是不相关的。乘数可以归一化，从而产生更受限制的 _归一化均衡_ 概念，该概念取决于归一化权重（参见 Rosen [161]）。一般来说，只能证明每组给定权重对应的归一化均衡点的唯一性。

为了避免对均衡点唯一性的这一限制，我们需要稍微加强假设 2。




**假设 4** 存在一个紧致多面凸集，$\bar{A} \subseteq A := \prod_{i \in M} A_i$，使得

- 1. 对所有 $i \in M$ 和 $\lambda \in \bar{A}$，$G_i(\lambda) < \infty$；
- 2. 对每个 $\lambda \in A$，存在一个 $\lambda' = (\lambda'_k, k \in M) \in \bar{A}$，其中定义 $\bar{A}$ 的约束中仅（可能）部分非负性约束为活跃约束，且对所有 $i \in M$ 满足 $B_i(\lambda') \ge B_i(\lambda)$。

假设 4 中第 (2) 项加强要求的效果在于，不仅确保存在一个位于紧致凸集 $\bar{A}$ 中的类优化问题均衡解 $\lambda^*$，而且上述限制于归一化均衡点的要求也不是必须的。例如，在单服务器以速率 $\mu$ 工作的排队模型中满足假设 4，其中 $G_i(\lambda) \uparrow \infty$ 当 $\lambda \uparrow \mu$。由于（稳定性）约束 $\sum_{k \in M} \lambda_k = \lambda < \mu$ 在均衡时永远不会成为约束，因此确保每个玩家在此约束处互补松弛的 $m$ 个乘数在最优时必须全部等于零。这消除了耦合问题以及均衡对归一化权重的任何依赖。

遵循 Rosen [161]，我们为每个非负权重向量 $\omega$（$\omega_i \ge 0, i \in M$）定义收益函数的加权和 $\sum_{i \in M} \omega_i B_i(\lambda)$。然后我们定义 _伪梯度_ $\mathbf{g}(\lambda, \omega)$，其分量为 $g_i(\lambda, \omega) = \omega_i \frac{\partial}{\partial \lambda_i} B_i(\lambda), i \in M$。因此，伪梯度的雅可比矩阵 $\mathbf{g}'(\lambda, \omega)$ 的 $ij$ 分量为

$$
g'_{ij}(\lambda, \omega) = \begin{cases} -\omega_i \psi_i & , i \neq j \\ -\omega_i(\psi_i + \eta_i) & , i = j \end{cases}
$$

其中

$$
\psi_i := \frac{\partial}{\partial \lambda_i} G_i(\lambda) + \lambda_i \frac{\partial^2}{\partial \lambda_i^2} G_i(\lambda) > 0,
$$

以及

$$
\eta_i := \frac{\partial}{\partial \lambda_i} G_i(\lambda) - U''_i(\lambda_i) > 0.
$$

为了建立均衡的唯一性，通过 Rosen [161] 的定理 2 和 6，只需证明对于某些 $\omega > 0$，$\mathbf{g}'(\lambda, \omega) + (\mathbf{g}'(\lambda, \omega))^T$ 是负定的。因此，只需证明对于某些 $\omega > 0$，$\mathbf{g}'(\lambda, \omega)$ 是负定的。取 $\omega_i = \psi_i^{-1}$ 得

$$
-g'(\lambda, \omega) = \begin{pmatrix} \frac{\psi_1 + \eta_1}{\psi_1} & 1 & \dots & 1 \\ 1 & \frac{\psi_2 + \eta_2}{\psi_2} & \dots & 1 \\ \vdots & \vdots & \ddots & \vdots \\ 1 & 1 & \dots & \frac{\psi_m + \eta_m}{\psi_m} \end{pmatrix},
$$

它显然是对称正定的。因此 $\mathbf{g}'(\lambda, \omega)$ 是负定的。

这些论证提供了以下一般存在性和唯一性结果。

##### 4.2.2.3 定理 4.1 的证明

如在第 4.2.1.1 节中承诺的，我们也可以通过构建一个等价的类优化问题，利用此结果来建立在假设 1 下个体最优解的存在性和唯一性。

假设假设 1 成立。对于 \(\lambda = (\lambda_i, i \in M)\) 和 \(i \in M\)，定义

\[
\hat{H}_i(\lambda) := \int_0^{\lambda_i} G_i(\lambda_1, ..., \nu_i, ..., \lambda_m) d\nu_i ,
\]
\[
\hat{B}_i(\lambda) := U_i(\lambda_i) - (\hat{H}_i(\lambda) + \lambda_i \delta_i) .
\]

因此，\(\hat{B}_i(\lambda)\) 可以解释为当类 \(i\) 的单位时间等待成本为 \(\hat{H}_i(\lambda)\) 而非 \(H_i(\lambda) = \lambda_i G_i(\lambda)\) 时，类 \(i\) 的单位时间净收益。由于 \(G_i(\lambda)\) 在 \(\lambda_i\) 中是递增的，因此对于每组固定的 \(\lambda_j, j \neq i\)，\(\hat{H}_i(\lambda)\) 在 \(\lambda_i\) 中是凸的。因此，假设 3 在将 \(H_i\) 替换为 \(\hat{H}_i\) 后成立。由此可知，对于每组固定的 \(\lambda_j, j \neq i\)，\(\hat{B}_i(\lambda)\) 在 \(\lambda_i\) 中是凹的。但假设 1 (2) 意味着

\[
\frac{\partial}{\partial \lambda_i} \hat{B}_i(\lambda) = U'_i(\lambda_i) - (G_i(\lambda) + \delta_i) < 0 ,
\]

对所有 \(\lambda \in A - \tilde{A}\) 成立。这反过来意味着，在将 \(B_i\) 替换为 \(\hat{B}_i\) 后，假设 4 (2) 成立。由于假设 1 (1) 与假设 4 (1) 一致，根据定理 4.2，存在一个针对将 \(H_i\) 替换为 \(\hat{H}_i\) 的类优化问题均衡条件的唯一解。但该类优化问题的均衡条件与个体最优问题的均衡条件一致。因此，存在一个针对个体最优问题均衡条件的唯一解。这完成了定理 4.1 的证明。

##### 4.2.2.4 类最优解与个体最优解的比较

通过观察个体优化和类优化的最优性条件，可知，如果在个体优化问题中对进入类 \(i\) 客户收取的过路费等于

\[
\delta_i^c := \lambda_i^C \frac{\partial}{\partial \lambda_i} G_i(\lambda^C) + \delta_i ,
\]

则个体最优解也将是带有过路费 \(\delta_i, i \in M\) 的类优化问题的最优解。

类 \( i \) 的额外过路费仅仅是对其他类 \( i\) 客户施加的外部效应——即类 \( i\) 所有现有流量因类 \( i\) 流量边际增加而产生的总等待成本的边际增加（在类最优流量分配 \(\lambda^C\) 处评估）。通过这种方式，个体优化的客户被迫考虑其决策对同类其他成员的影响（当然，不包括其他类别的成员）。由于 \( G_i(\lambda) \) 在 \( \lambda_i \) 中是递增的，外部效应是非负的（如果 \( \lambda_i^* > 0 \) 则为正），因此如果 \( \lambda_i^* > 0 \)，则 \( \delta_i^c \ge \delta_i > 0 \)。

#### 4.2.3 社会最优到达率

考虑一个流量分配，\( \lambda = (\lambda_i, i \in M) \)。类 \( i \) 的单位时间净收益为

\( B_i(\lambda) = U_i(\lambda_i) - \lambda_i G_i(\lambda) . \quad (4.22) \)

到达率的社会最优分配 \( \lambda^* = (\lambda_i^*, i \in M) \) 被定义为最大化所有类别总净收益的分配。因此，可以通过求解以下优化问题来找到它：

\( (\mathbf{P}) \quad \max_{(\lambda_i \ge 0, i \in M)} \mathcal{U}(\lambda) := \sum_{i \in M} U_i(\lambda_i) - \sum_{i \in M} \lambda_i G_i(\lambda) \quad \text{s.t.} \quad \lambda_i \ge 0, \quad i \in M . \)

（由于过路费仅为转移费用，它们不出现在社会最优性的目标函数中。）

到达率的社会最优分配 \( \lambda^* = (\lambda_i^*, i \in M) \) 必须满足以下 **KKT** 条件，这些条件是问题 **(P)** 最优解所必需的：对所有 \( i \in M \)，

\( U'_i(\lambda_i) \le G_i(\lambda) + \sum_{k \in M} \lambda_k \frac{\partial}{\partial \lambda_i} G_k(\lambda) ; \quad (4.23) \)
\( U'_i(\lambda_i) = G_i(\lambda) + \sum_{k \in M} \lambda_k \frac{\partial}{\partial \lambda_i} G_k(\lambda) , \text{if } \lambda_i > 0 . \quad (4.24) \)

##### 4.2.3.1 社会最优解与无过路费个体最优解的比较

将这些方程与个体最优解的均衡条件进行比较，我们发现，如果对进入的类 \( i \) 客户收取过路费

\( \delta_i^* := \sum_{k \in M} \lambda_k^* \frac{\partial}{\partial \lambda_i} G_k(\lambda^*) . \)

则个体最优到达率也将是社会最优的。

如预期，类 \( i \) 的社会最优过路费仅仅是 *外部效应*——即类 \( i \) 流量边际增加（在社会最优流量分配 \( \lambda^* \) 处评估）所导致的所有现有流量总等待成本的边际增加。通过在每个资源上收取这种社会最优过路费，设施运营商可以诱导个体优化的类别以社会最优的方式行为，从而使个体最优性的纳什均衡流量分配与社会最优解重合。

**备注 1** 对于这个一般模型，其中等待成本函数 \( G_k(\lambda) \) 及其偏导数可能取决于整个向量 \( \lambda = \)



(\(\lambda_i, i \in M\))，社会最优通行费通常将取决于类别。稍后（参见第 4.4 节），我们将考虑一种特殊情况，其中每个 \(G_k(\lambda)\) 仅通过总到达率 \(\lambda = \sum_{i \in M} \lambda_i\) 依赖于 \(\lambda\)。在这种情况下，社会最优通行费不取决于类别。

由于对于所有 \(k \neq i\)，\(G_k(\lambda)\) 在 \(\lambda_i\) 中是非递减的，且 \(G_i(\lambda)\) 在 \(\lambda_i\) 中是严格递增的，外部效应是非负的（如果 \(\lambda_i^* > 0\) 则为正），因此 \(\delta_i \ge 0\)（如果 \(\lambda_i^* > 0\) 则 \(\delta_i > 0\)）。

这些观察有助于比较社会最优解与不征收通行费时的个体最优分配。由于 \(U_i'(\cdot)\) 是非递增的（由 \(U_i(\cdot)\) 的凹性得出），我们有以下定理。

**定理 4.3** 假设 \(\delta_i = 0\)，\(i \in M\)，并令 \(\lambda_i^*, i \in M\) 为相应的个体最优到达率。那么对于每个类别 \(i\)，\(\lambda_i^* \le \lambda_i^o\)。如果 \(U_i'(\cdot)\) 是严格递减的且 \(\lambda_i^* > 0\)，则不等式是严格的。

##### 4.2.3.2 社会最优与类最优解的比较

通过比较社会优化和类优化的最优性条件，可知，如果在类优化问题中对进入类别-\(i\) 客户收取的通行费为

```
\(\delta_i = \sum_{k \in M} \lambda_k^* \frac{\partial}{\partial \lambda_i} G_k(\lambda^*) - \lambda_i^* \frac{\partial}{\partial \lambda_i} G_i(\lambda^*) .\)
```

由于进入类别-\(i\) 的客户已经被收取了类别-\(i\) 的外部效应，

```
\(\lambda_i^* \frac{\partial}{\partial \lambda_i} G_i(\lambda^*) ,\)
```

在类最优分配中，我们必须首先用社会最优分配中的类别-\(i\) 外部效应替换这一项，然后加上社会最优分配中对其他类别的外部效应。

##### 4.2.3.3 社会最优解的存在性与唯一性

KKT 条件对于到达率向量是否既是充分条件也是必要条件才能达到社会最优？如果不是，这些条件可能有多个解，其中通常只有一个会是社会最优分配。

根据一般理论，我们知道如果目标函数在 \(\lambda = (\lambda_i, i \in M)\) 中是凹的，则 KKT 条件是充分的。由于效用项 \(\sum_{i \in M} U_i(\lambda_i)\) 在 \(\lambda\) 中是凹的，如果等待成本项 \(\sum_{i \in M} \lambda_i G_i(\lambda)\) 在 \(\lambda\) 中是凸的，则目标函数将是凹的。

然而，我们将发现，我们的模型容易出现异常，其原因是类别-\(i\) 的单位时间等待成本 \(H_i(\lambda) = \lambda_i G_i(\lambda)\) 可能在 \(\lambda\) 中不是凸的，即使 \(G_i(\lambda)\) 是凸的。在这种情况下，目标函数可能在 \(\lambda = (\lambda_i, i \in M)\) 中不是共同凹的。（相比之下，在第 2 章中考虑的单类模型中，目标函数是

#### 4.2.4 设施最优到达率

现在从设施运营商的角度考虑系统，其目标是选择类别相关的通行费 \(\delta_i, i \in M\)，以最大化收入。假设到达的客户是个体优化者，为每个类别 \(i\) 选择通行费 \(\delta_i\) 将导致到达率向量 \(\Lambda = (\lambda_i, i \in M)\)，该向量满足平衡条件（\(i \in M\)）：

```
\(\begin{aligned} \lambda_i(\delta_i + G_i(\Lambda) - U'_i(\lambda_i)) &= 0, \\ \delta_i + G_i(\Lambda) - U'_i(\lambda_i) \ge 0, \\ \lambda_i \ge 0. \end{aligned}\)
```

因此，追求收入最大化的设施运营商寻求 \(\delta_i, i \in M\) 的值，以求解以下优化问题：

```
\(\begin{aligned} \max_{\{\delta_i, \lambda_i \in M\}} & \sum_{i \in M} \lambda_i \delta_i, \\ \text{s.t. } & \lambda_i(\delta_i + G_i(\Lambda) - U'_i(\lambda_i)) = 0, \quad i \in M, \\ & \delta_i + G_i(\Lambda) - U'_i(\lambda_i) \ge 0, \quad i \in M, \\ & \lambda_i \ge 0, \quad i \in M. \end{aligned}\)
```

从目标函数中减去 \(\sum_{i \in M} \lambda_i (\delta_i + G_i(\Lambda) - U'_i(\lambda_i))\)（根据第一组约束条件，其等于零）并简化，得到以下等价表述：

```
\(\begin{aligned} \max_{\{\delta_i, \lambda_i \in M\}} & \sum_{i \in M} \lambda_i (U'_i(\lambda_i) - G_i(\Lambda)) \\ \text{s.t. } & \delta_i \ge U'_i(\lambda_i) - G_i(\Lambda), \quad i \in M \\ & \delta_i = U'_i(\lambda_i) - G_i(\Lambda), \quad \text{if } \lambda_i > 0, \quad i \in M, \\ & \lambda_i \ge 0, \quad i \in M. \end{aligned}\)
```

与单类模型一样（参见第 2 章），我们暂时假设 \(\lim_{\lambda_i \to 0} \lambda_i U'_i(\lambda_i) = 0, i \in M\)。（关于这一点的进一步讨论，请参见下文第 4.2.4.1 节。）

现在，前两组约束条件仅用于在给定 \(\lambda_i, i \in M\) 时定义 \(\delta_i\)（非唯一）。因此，只需求解以下问题，其中 \(\lambda_i, i \in M\) 作为唯一的决策变量，

```
\(\max_{\{\lambda_i \ge 0, i \in M\}} \sum_{i \in M} \lambda_i (U'_i(\lambda_i) - G_i(\Lambda)),\)
```

然后选择 \(\delta_i, i \in M\)，以满足

```
\(\begin{aligned} \delta_i \ge U'_i(\lambda_i) - G_i(\Lambda), \quad i \in M, \\ \delta_i = U'_i(\lambda_i) - G_i(\Lambda), \quad \text{if } \lambda_i > 0, \quad i \in M. \end{aligned}\)
```

令 \(\lambda^f = (\lambda_1^f, \dots, \lambda_m^f)\) 表示设施最优的到达率分配。向量 \(\lambda\) 满足以下最优性的必要 KKT 条件：

\(U'_i(\lambda_i) + \lambda_i U''_i(\lambda_i) \le G_i(\lambda) + \sum_{j \in M} \lambda_j \frac{\partial}{\partial \lambda_i} G_j(\lambda) ; \quad (4.25)\)

\(U'_i(\lambda_i) + \lambda_i U''_i(\lambda_i) = G_i(\lambda) + \sum_{j \in M} \lambda_j \frac{\partial}{\partial \lambda_i} G_j(\lambda) \text{ if } \lambda_i > 0 , \quad (4.26)\)

对于所有 \(i = 1, \dots, m\)。

因此，类别 \(i\) 的设施最优通行费由以下公式给出

\(\delta_i^f = \sum_{j \in M} \lambda_j^f \frac{\partial}{\partial \lambda_i} G_j(\lambda^f) - \lambda_i^f U'_i(\lambda_i^f) , \quad i \in M .\)

与单一设施模型一样（参见第 2 章），请注意，设施优化问题采用与社会优化问题相同的形式，但针对每个类别 \(i \in M\) 使用了修改后的效用函数 \(\bar{U}_i(\lambda_i) := \lambda_i U_i(\lambda_i)\)。但是，如在第 2 章中所述，修改后的效用函数 \(\bar{U}_i(\lambda_i)\) 可能不是凹的，甚至可能不是非递减的。因此，在这种情况下，与社会最优问题相反，即使类别-\(i\) 的单位时间等待成本 \(H_i(\lambda) = \lambda_i G_i(\lambda)\) 在 \(\lambda\) 中是凸的，目标函数的凹性也可能失效。

由于设施优化的目标函数可能不是凹的，必要条件 (4.25) 和 (4.26) 可能不足以使到达率向量 \(\lambda = (\lambda_i, i \in M)\) 在全局上是设施最优的。条件 (4.25) 和 (4.26) 可能有多个解，包括局部最大值、局部最小值或鞍点。

##### 4.2.4.1 重尾奖励

现在我们考虑如果放宽技术假设 \(\lim_{\lambda_i \to 0} \lambda_i U''(\lambda_i) = 0\) 会发生什么。基本上，第 2 章第 2.1.3 节和 2.3.3 节的分析可以几乎不加修改地应用于多类模型。

特别是，假设对于某些类别 \(i \in M\)，\(\lim_{\lambda_i \to 0} \lambda_i U'_i(\lambda_i) = \kappa_i\)，其中 \(0 < \kappa_i \le \infty\)。（与单类模型一样，如果 \(\lim_{x \to \infty} x F_i(x) = \kappa_i\)，则会出现这种情况，其中 \(F_i(x) := P\{R_i > x\}\) 且 \(R_i\) 是加入系统的类别-\(i\) 客户收到的随机奖励。回想一下，这意味着 \(F(\cdot)\) 具有重尾：参见第 2 章第 2.3.3 节。）

考虑 \(\kappa_i = \infty\) 的情况。在这种情况下，对于任何固定的 \(\lambda_k, k \neq i\) 值，追求利润最大化的设施运营商可以通过为 \(\lambda_i\) 选择任意小的值来获得任意大的利润 \(\bar{U}(\lambda)\)，这相当于为类别 \(i\) 选择任意大的通行费 \(\delta_i\)。要理解这一点，请回顾

\(\bar{U}(\lambda) = \sum_{k \in M} \lambda_k U'_k(\lambda_k) - \sum_{k \in M} \lambda_k G_k(\lambda) .\)

现在 \(G_i(\lambda)\) 在 \(\lambda_i\) 中是严格递增的，而 \(G_k(\lambda)\) 在 \(\lambda_i\) 中对于所有



$k \neq i$. 因此，单位时间总等待成本 $\sum_{k \neq i} \lambda_k G_k(\lambda)$ 在 $\lambda_i \to 0$ 时严格递减。与此同时，和 $\sum_{k \neq i} \lambda_k U'_k(\lambda_k)$ 保持不变，但 $\lambda_i U'_i(\lambda_i) \to \infty$ 当 $\lambda_i \to 0$。因此，当 $\lambda_i \to 0$ 且 $\lambda_k, k \neq i$ 保持固定时，$U(\lambda) \to \infty$。

请注意，如果存在若干类 $i$ 满足 $\lim_{\lambda_i \to 0} \lambda_i U'_i(\lambda_i) = \infty$，则设施运营商可以针对每一类此类类别采用此策略。

### 4.3 多类模型：动态算法

我们现在将注意力转向将动态自适应算法应用于多类排队设施。我们在第 3 章中在单类排队设施的背景下介绍了动态自适应算法。将这些算法扩展到多类设施涉及许多复杂性，但基本概念几乎不变地延续下来。我们将只考虑连续时间算法，将离散时间算法扩展到多类模型的工作留给读者。

#### 4.3.1 连续时间动态算法

像往常一样，我们的起点是具有个体优化客户的基本模型。随后，可以通过向进入的客户收取适当的过路费来实现类起始、社会最优或设施最优解。

回顾个体最优解的平衡条件（$i \in M$）：
\( U'_i(\lambda_i) \le G_i(\lambda) + \delta_i ; \) (4.27)
\( U'_i(\lambda_i) = G_i(\lambda) + \delta_i , \text{ 如果 } \lambda_i > 0 . \) (4.28)

现在假设到达率和过路费随连续时间演变。对于每个 \( i \in M \)，令 \( \lambda_i(t) \) 表示类 \( i \) 的到达率，\( \delta_i(t) \) 表示在时间 \( t \ge 0 \) 时向每个进入的类 \( i \) 客户收取的过路费。令 \( \omega_i \) 为正常数。时间 \( t \) 的到达率向量为 \( \lambda(t) = (\lambda_i(t), i \in M) \)。考虑微分方程组

\( \frac{d}{dt}\lambda_i(t) = \omega_i [U'_i(\lambda_i(t)) - [G_i(\lambda(t)) + \delta_i(t)]] , \quad i \in M . \) (4.29)

我们对 (4.29) 的解释如下。设施运营商在时间 \( t \) 时向每个进入的类 \( i \) 客户收取过路费 \( \delta_i(t) \)。方程 (4.29) 对应于一种速率控制算法，其中每个类 \( i \) 的到达率按类 \( i \) 进入系统的边际效用与全价（等待成本加过路费）之间当前差值的比例进行调整。如果该差值为正（即，如果边际效用超过全价），则增加流量；如果为负，则减少流量。（像往常一样，如果 \( \lambda_i(t) \) 的当前值为零且微分方程右边为负，则理解为速率控制算法将此流量保持为零，而不是进一步降低并使其为负。）

因此，合理地推测，该算法将收敛到满足纳什均衡条件 (4.27)、(4.28) 的 \(\lambda = (\lambda_i, i \in M)\) 值，前提是对每个 \(i \in M\) 有 \(\delta_i(t) \to \delta_i\)。算法的具体行为取决于我们如何选择过路费 \(\delta_i(t), i \in M\)。如果 \(\delta_i(t) = \delta_i, i \in M\)（固定过路费），则算法收敛到与固定过路费 \(\delta_i, i \in M\) 相关的个体最优到达率向量 \(\lambda^*\)。另一方面，如果我们将 \(\delta_i(t)\) 选择为类最优、社会最优或设施最优的相应过路费，则算法（不出所料）分别收敛到类最优、社会最优或设施最优的到达率向量。这些断言将在接下来的四个节中证明，使用在第 4.2 节中建立的最优解性质。

##### 4.3.1.1 固定过路费算法：个体最优

考虑由微分方程 (4.29) 控制的动态系统，但现在假设向每个进入的类 \(i\) 客户收取的过路费是一个固定量 \(\delta_i, i \in M\)。微分方程组现在为

\( \frac{d}{dt}\lambda_i(t) = \omega_i(U'_i(\lambda_i(t)) - [G_i(\lambda(t)) + \delta_i]), \quad i \in M . \quad (4.30) \)

该系统的一个驻点 \(\lambda\)，其中每个微分方程 (4.30) 的右边等于零（或者如果 \(\lambda_i = 0\) 则小于或等于零），满足 (4.27)、(4.28)，因此当向进入的类 \(i\) 客户收取过路费 \(\delta_i, i \in M\) 时，它是个体优化客户的纳什均衡。根据定理 4.1，在假设 1 下，该均衡解是唯一的。

请回顾，我们通过构建与个体优化问题具有相同最优条件的类优化问题来证明定理 4.1。同样的构造使我们能够得出结论：动态算法 (4.30) 全局收敛到个体优化问题的唯一均衡解。（在下一节中，我们将在类优化问题中证明全局收敛。）因此，我们有以下定理。

> **定理 4.4** 在假设 1 下，动态算法 (4.30) 全局收敛到平衡条件 (4.14)、(4.15) 的唯一解，这些条件表征了个体最优到达率向量 \(\lambda^*\)。

##### 4.3.1.2 时变过路费算法：类最优

考虑由微分方程 (4.29) 控制的动态系统，并假设向每个进入的类 \(i\) 客户收取时变过路费

\( \delta_i(t) = \frac{\partial}{\partial \lambda_i} G_i(\lambda(t)) + \delta_i , \quad i \in M \)

其中 \(\delta_i, i \in M\) 为给定的固定过路费。微分方程组现在为

\( \frac{d}{dt}\lambda_i(t) = \omega_i \left[ U'_i(\lambda_i(t)) - [G_i(\lambda(t)) + \frac{\partial}{\partial \lambda_i} G_i(\lambda(t)) + \delta_i] \right], i \in M . \quad (4.31) \)

请回顾，根据定理 4.2，在假设 3 和 4 下存在唯一的类最优解，它满足平衡条件 (4.19) 和 (4.20)。使用方程 (4.18)，我们可以将这些条件等价地重写为

\( \frac{\partial}{\partial \lambda_i} B_i(\lambda) \le 0 , \quad (4.32) \)

\( \frac{\partial}{\partial \lambda_i} B_i(\lambda) = 0 . \text{如果 } \lambda_i > 0 \quad (4.33) \)

我们同样可以将动态系统 (4.31) 等价地重写为

\( \frac{d}{dt}\lambda_i(t) = \omega_i \cdot \frac{\partial}{\partial \lambda_i} B_i(\lambda(t)) , i \in M . \quad (4.34) \)

根据 Rosen [161] 的定理 9，我们得到以下结果。

**定理 4.5** 在假设 3 和 4 下，动态算法 (4.34) 全局收敛到平衡条件 (4.32)、(4.33) 的唯一解，这些条件表征了类最优到达率向量 $\lambda^*$。

##### 4.3.1.3 时变过路费算法：社会最优

考虑由微分方程 (4.29) 控制的动态系统，并假设现在向每个进入的类 $i$ 客户收取时变过路费

\( \delta_i(t) = \sum_{k \in M} \frac{\partial}{\partial \lambda_i} G_k(\lambda(t)) , \quad (4.35) \)

$i \in M$. 微分方程组现在为

\( \frac{d}{dt}\lambda_i(t) = \omega_i \left[ U'_i(\lambda_i(t)) - [G_i(\lambda(t)) + \sum_{k \in M} \frac{\partial}{\partial \lambda_i} G_k(\lambda(t))] \right] , i \in M . \quad (4.36) \)

在此版本的动态算法中，过路费 $\delta_i(t)$（由 (4.35) 给出）等于类-$i$ 流量的总外部效应：即由于 $\lambda_i$ 边际增加而导致所有类中所有现有流量的总等待成本的边际增加。

在此情况下，该算法的稳定性分析与单类模型中的社会最优情况类似（参见第 3 章第 3.4.1 节），但重要区别在于现在可能存在多个算法可收敛的点。请回顾多类模型中社会最优的目标函数：

\( \mathcal{U}(\lambda) = \sum_{i \in M} U_i(\lambda_i) - \sum_{i \in M} \lambda_i G_i(\lambda) .\)





我们有 ($i \in M$)

```
\frac{\partial}{\partial \lambda_i} \mathcal{U}(\lambda) = U'_i(\lambda_i) - [G_i(\lambda) + \sum_{k \in M} \frac{\partial}{\partial \lambda_i} G_k(\lambda)] . \quad (4.37)
```

现在考虑 $\mathcal{U}(\lambda(t))$，其中 $\lambda(t) := (\lambda_i(t), i \in M)$ 且 $\lambda_i(t)$ 满足微分方程组 (4.36)。由 (4.36) 和 (4.37) 可得

```
\frac{d}{dt} \mathcal{U}(\lambda(t)) = \sum_{i \in M} \frac{\partial}{\partial \lambda_i} \mathcal{U}(\lambda(t)) \cdot \frac{d}{dt} \lambda_i(t)
= \sum_{i \in M} \omega_i \left[ U'_i(\lambda_i(t)) - [G_i(\lambda(t)) + \sum_{k \in M} \frac{\partial}{\partial \lambda_i} G_k(\lambda(t))] \right]^2 ,
```

由此可见，除非最后一行括号内的量对所有 $i \in M$ 均等于零，即除非 $\lambda(t)$ 是 $KKT$ 条件的一个解，否则 $\mathcal{U}(\lambda(t))$ 随时间严格递增。由此可知，该算法收敛（总效用严格递增）到 $KKT$ 条件的一个解。我们观察到，一般来说可能存在多个这样的解，每个解都是在收取适当通行费时单独优化的客户的纳什均衡。所趋近的均衡取决于起点。我们将在后续章节中看到几个这种现象的例子。

##### 4.3.1.4 随时间变化的通行费算法：设施最优

为简化论述，我们现在假设对于所有 $i \in M$，当 $\lambda_i \to 0$ 时有 $\lambda_i U'_i(\lambda_i) \to 0$。当此条件不满足时，对以下分析所需的修改是简单直接的。

考虑由微分方程 (4.29) 所控制的动态系统，并假设现在每个进入的 $i$ 类客户被收取一个随时间变化的通行费

```
\delta_i(t) = \sum_{k \in M} \lambda_k(t) \frac{\partial}{\partial \lambda_i} G_k(\lambda(t)) - \lambda_i U''_i(\lambda_i(t)) , \quad (4.38)
```

$i \in M$。微分方程组现在为

```
\frac{d}{dt} \lambda_i(t) = \omega_i (U'_i(\lambda_i(t)) + \lambda_i(t) U''_i(\lambda_i(t))
- [G_i(\lambda(t)) + \sum_{k \in M} \lambda_k(t) \frac{\partial}{\partial \lambda_i} G_k(\lambda(t))] , \quad i \in M . \quad (4.39)
```

在这个系统的驻点 $\lambda$ 处，每个微分方程 (4.39) 的右边等于零（或者，如果 $\lambda_i = 0$，则小于或等于零）。即，

```
U'_i(\lambda_i) + \lambda_i U''_i(\lambda_i) - [G_i(\lambda) + \sum_{k \in M} \lambda_k \frac{\partial}{\partial \lambda_i} G_k(\lambda)] \leq 0 ,
```

```
U'_i(\lambda_i) + \lambda_i U''_i(\lambda_i) - [G_i(\lambda) + \sum_{k \in M} \lambda_k \frac{\partial}{\partial \lambda_i} G_k(\lambda)] = 0, \text{ if } \lambda_i > 0,
```

$i \in M$。这些是设施最优解 $\lambda^*$ 的必要 KKT 条件（参见 (4.25)、(4.26)）。

为了证明由微分方程 (4.39) 定义的动态算法收敛到这样的驻点，我们将再次利用第 2 章备注 3 中指出的等价性，即设施优化问题与具有修改效用函数 $\tilde{U}_i(\lambda_i) := \lambda_i U'_i(\lambda_i)$、$i \in M$ 的社会优化问题之间的等价性。对于这个变换后的社会优化问题，相关的动态算法由微分方程组控制，

```
\frac{d}{dt}\lambda_i(t) = \omega_i \left( \tilde{U}'_i(\lambda_i(t)) - [G_i(\lambda(t)) + \sum_{k \in M} \lambda_k(t) \frac{\partial}{\partial \lambda_i} G_k(\lambda(t))] \right) , \quad (4.40)
```

$i \in M$，这与系统 (4.39) 等价。定义一个新的净效用函数 $\tilde{U}$，如下：

```
\tilde{U}(\lambda) := \sum_{k \in M} (\tilde{U}_k(\lambda_k) - \lambda_k G_k(\lambda)) .
```

请注意

```
\frac{\partial}{\partial \lambda_i} \tilde{U}(\lambda) = \tilde{U}'_i(\lambda_i) - [G_i(\lambda) + \sum_{k \in M} \lambda_k \frac{\partial}{\partial \lambda_i} G_k(\lambda)] = U'_i(\lambda_i) + \lambda_i U''_i(\lambda_i) - [G_i(\lambda) + \sum_{k \in M} \lambda_k \frac{\partial}{\partial \lambda_i} G_k(\lambda)] , \quad (4.41)
```

$i \in M$。函数 $\tilde{U}(\cdot)$ 是由微分方程 (4.40) 控制的动态系统的 Lyapunov 函数，如下面的论证所示。考虑 $\tilde{U}(\lambda(t))$，其中 $\lambda(t)$ 满足微分方程 (4.40)。我们有

```
\frac{d}{dt} \tilde{U}(\lambda(t)) = \sum_{i \in M} \frac{\partial}{\partial \lambda_i} \tilde{U}(\lambda(t)) \cdot \frac{d}{dt} \lambda_i(t) = \sum_{i \in M} \omega_i \left( \tilde{U}'_i(\lambda_i(t)) - [G_i(\lambda(t)) + \sum_{k \in M} \lambda_k(t) \frac{\partial}{\partial \lambda_i} G_k(\lambda(t))] \right)^2 ,
```

由此可见，除非最后一行括号内的量等于零（或者，如果对于所有 $i \in M$ 都有 $\lambda_i(t) = 0$，则小于或等于零），即除非 $\lambda(t)$ 是 KKT 条件的一个解，否则 $\tilde{U}(\lambda(t))$ 随时间严格递增。由此可知，该算法收敛（总效用严格递增）到 KKT 条件的一个解。与社会优化问题一样，一般来说可能存在多个这样的解，每个解都是在收取适当通行费时单独优化的客户的纳什均衡，当

### 4.4 取决于总到达率的等待成本

现在我们考虑一般模型的一个特例，其中每个类的等待成本仅通过总到达率 $\lambda = \sum_{i \in M} \lambda_i$ 依赖于向量 $\lambda = (\lambda_i, i \in M)$。在这种情况下，我们可以在各种最优性标准下的分配结构及其之间的关系方面说出更多内容。

假设 $G_i(\boldsymbol{\lambda}) = G_i(\lambda)$，其中 $\lambda = \sum_{k \in M} \lambda_k$ 且 $G_i(\lambda)$ 在标量变量 $\lambda$ 上是严格递增且可微的。（这里我们稍微滥用符号，对两个函数都使用相同的符号 "\(G_i$"。）

考虑 4.1.1 节中介绍的具有线性等待成本的 M/GI/1 排队示例。当排队规则为 FIFO 且服务时间与类无关（均值为 $1/\mu$）时，我们指出 $i$ 类客户的等待成本函数仅取决于总到达率 $\lambda$ 并由 (4.5) 给出，我们在此为方便起见重新写出（$i \in M$）：

\(G_i(\lambda) = h_i \left( \frac{1}{\mu} + \frac{\lambda \beta}{\mu(\mu - \lambda)} \right). \quad (4.42)\)

在指数服务时间分布（M/M/1 排队）的特例中，我们有 $\beta = 1$，因此

\(G_i(\lambda) = h_i \left( \frac{1}{\mu - \lambda} \right), i \in M. \quad (4.43)\)

这个表达式对于具有处理器共享分布的 M/GI/1 排队也成立。

我们将在下面关于最优流量分配和动态算法的讨论中频繁使用这些示例。

#### 4.4.1 个体最优

个体最优到达率向量 $\lambda^*$ 满足的平衡条件现在采用以下形式

\(U'_i(\lambda_i) \le G_i(\lambda) + \delta_i, \quad (4.44)\)

\(U'_i(\lambda_i) = G_i(\lambda) + \delta_i, \text{ if } \lambda_i > 0 \quad (4.45)\)

对所有 $i \in M$ 成立，其中 $\lambda = \sum_{k \in M} \lambda_k$。

由于所考虑的模型是我们一般模型的一个特例（参见 4.2.1 节），我们知道在假设 1 下存在唯一的个体最优分配。

**假设 5** 对所有 $i \in M$，当 $\lambda \to \infty$ 时，$G_i(\lambda) \to \infty$。

**练习 3** 证明，如果假设 5 成立，则假设 1 对于仅取决于总到达率的等待成本的模型成立。

请注意，假设 5 在具有线性等待成本和 FIFO 规则的 M/GI/1 排队示例中成立。（参见 4.1.1.1 节。）

#### 4.4.2 类最优

回顾，在类优化的情况下，$i$ 类的经理关注的是最大化每单位时间 $i$ 类工作获得的净收益 $B_i(\boldsymbol{\lambda})$，其形式现在为

\(B_i(\boldsymbol{\lambda}) = U_i(\lambda_i) - \lambda_i(G_i(\lambda) + \delta_i). \quad (4.46)\)

其中 $\lambda = \sum_{k \in M} \lambda_k$。给定固定的到达率 $\lambda_k, k \neq i$，$i$ 类经理的最优策略是选择一个 $\lambda_i$ 值，使得

\(\lambda_i = \arg \max_{(\lambda_i \ge 0)} \{ U_i(\lambda_i) - \lambda_i(G_i(\lambda_i + \bar{\lambda}_i) + \delta_i) \}, \quad (4.47)\)

其中

\(\bar{\lambda}_i := \sum_{k \neq i} \lambda_k = \lambda - \lambda_i .\)

对于每个 $i \in M$，以下 KKT 条件是 $\lambda_i$ 最大化 $B_i(\boldsymbol{\lambda})$（当 $k \neq i$ 时 $\lambda_k$ 固定）所必需的：

- $U'_i(\lambda_i) \le G_i(\lambda_i + \bar{\lambda}_i) + \delta_i + \lambda_i G'_i(\lambda_i + \bar{\lambda}_i) \quad (4.48)$
- $U'_i(\lambda_i) = G_i(\lambda_i + \bar{\lambda}_i) + \delta_i + \lambda_i G'_i(\lambda_i + \bar{\lambda}_i), \quad \text{if } \lambda_i > 0 \quad (4.49)$

因此，为了使分配 $\boldsymbol{\lambda} = (\lambda_i, i \in M)$ 为类最优，(4.48) 和 (4.49) 必须对所有 $i \in M$ 同时成立。

我们将做出以下假设。

### 假设 6

- 1. 对所有 $i \in M$，当 $\lambda \to \infty$ 时，$G_i(\lambda) \to \infty$。
- 2. 对所有 $i \in M$，$\quad 2G'_i(\lambda) + \lambda_i G''_i(\lambda) \ge 0,$ 对所有 $\boldsymbol{\lambda} \in A = \prod_{i \in M} A_i$ 成立。

假设 6 (1) 蕴含假设 4。假设 6 (2) 蕴含 $H_i(\boldsymbol{\lambda}) = \lambda_i G_i(\lambda)$ 是 $\lambda_i$ 的凸函数，对于每组固定的 $\lambda_k, k \neq i$ 值，其中 $\lambda = \sum_{k \in M} \lambda_k$。因此假设 3 成立。（请注意，为了使假设 6 (2) 成立，只需 $G_i(\cdot)$ 为凸函数，这是具有线性等待成本和 FIFO 规则的 M/GI/1 排队示例中的情况。）

因此，作为定理 4.2 的推论，我们有以下定理。

### 定理 4.6 在假设 6 下，对于等待成本取决于总到达率的模型，存在唯一的类最优分配 $\boldsymbol{\lambda}^*$。





在 \(\delta_i = 0\) 的情况下，请注意，类 \(i\) 的优化问题采用与单类问题的社会优化问题相同的形式，该单类问题的（可变）到达率为 \(\lambda_i\)，效用函数为 \(U_i(\lambda_i)\)，等待成本函数为 \(G_i(\lambda_i)\)，其中

\(\tilde{G}_i(\lambda_i) := G_i(\lambda_i + \bar{\lambda}_i).\)

#### 4.4.3 社会最优性

社会优化问题现在采用以下形式：

\(\max_{\{\lambda_i, \lambda_i \in M\}} \mathcal{U}(\lambda) := \sum_{i \in M} U_i(\lambda_i) - \sum_{i \in M} \lambda_i G_i(\lambda)\)
\(\text{s.t.} \quad \sum_{i \in M} \lambda_i = \lambda; \lambda_i \ge 0, i \in M.\)

到达率的社会最优分配 \(\lambda^* = (\lambda_i^*, i \in M)\) 必须满足以下 KKT 条件，这些条件是该优化问题最优解所必需的：

\(U_i'(\lambda_i) \le G_i(\lambda) + \sum_{k \in M} \lambda_k G_k'(\lambda),\) (4.50)
\(U_i'(\lambda_i) = G_i(\lambda) + \sum_{k \in M} \lambda_k G_k'(\lambda), \text{ if } \lambda_i > 0,\) (4.51)

\(i \in M\), where

\(\lambda = \sum_{k \in M} \lambda_k.\)

将这些条件与个体最优解的条件进行比较，我们发现，如果对每个进入的客户（无论其类别如何）收取社会最优过路费，个体优化的客户可能会被诱导以社会最优的方式行为，

\(\delta^* := \sum_{k \in M} \lambda_k^* G_k'(\lambda^*).\)

其中 \(i \in M\)，且 \(\lambda^* = \sum_{k \in M} \lambda_k^*\)。通常，类 \(i\) 的社会最优过路费等于 \(\lambda_i\) 边际增加对所有类别当前流量相关的单位时间总等待成本的外部影响。但现在，由于等待成本仅取决于总到达率，这一外部影响——即社会最优过路费——与类别无关。

##### 4.4.3.1 目标函数的非凹性

在我们对一般模型的讨论中，我们指出，尽管其组成部分具有凸性/凹性特性，但社会优化问题的目标函数在 \(\lambda = (\lambda_i, i \in M)\) 中可能不是共同凹的。因此，KKT 条件可能有多个解，其中一些是局部极大值、局部极小值或鞍点。在我们正在考虑的特殊情况下，即等待成本仅取决于总到达率的情况下，人们可能希望此问题不会出现。然而，正如我们将看到的，即使在这个更简单的模型中，单位时间总等待成本也通常不是在 \(\lambda\) 中共同凸的，即使每个类-\(i\) 等待成本函数 \(G_i(\lambda)\) 在 \(\lambda\) 中是凸的。因此，社会优化的目标函数可能无法共同凹。

为了了解可能发生的情况，请考虑一个包含两个类别的系统。（扩展到两个以上类别很简单。）在这种情况下，社会优化的目标函数采用以下形式，

\(\mathcal{U}(\lambda_1, \lambda_2) = U_1(\lambda_1) + U_2(\lambda_2) - f(\lambda_1, \lambda_2),\)

其中 \(f(\lambda_1, \lambda_2) := \lambda_1 G_1(\lambda_1 + \lambda_2) + \lambda_2 G_2(\lambda_1 + \lambda_2)\)。也就是说，\(f(\lambda_1, \lambda_2)\) 是作为两个流 \(\lambda_1\) 和 \(\lambda_2\) 的函数表示的单位时间总等待成本。

让我们假设 \(G_i(\lambda)\) 在 \(\lambda\) 中是凸的，并且当 \(\lambda \to \infty\) 时 \(G_i(\lambda) \to \infty\)，\(i = 1, 2\)（例如，在具有线性到达成本和 FIFO 排队规则的 \(M/GI/1\) 排队中就是这种情况）。那么，假设 5 和假设 6 均成立。我们已经表明，在这种情况下，个体优化和类优化问题都有唯一解，但，正如我们将立即看到的，社会优化问题可能没有。

作为假设的 \(G_i(\cdot)\)（\(i = 1, 2\)）的凸性的结果，组合等待成本函数 \(f(\lambda_1, \lambda_2)\) 在 \(\lambda_1\) 中是凸的，在 \(\lambda_2\) 中也是凸的。为了检查共同凸性，我们计算

\(\Delta := \left( \frac{\partial^2 f}{\partial \lambda_1^2} \right) \left( \frac{\partial^2 f}{\partial \lambda_2^2} \right) - \left( \frac{\partial^2 f}{\partial \lambda_1 \partial \lambda_2} \right)^2\)

并检查 \(\Delta\) 是否非负。现在

\(\frac{\partial^2 f}{\partial \lambda_1^2} = 2A + C, \quad \frac{\partial^2 f}{\partial \lambda_2^2} = 2B + C, \quad \frac{\partial^2 f}{\partial \lambda_1 \lambda_2} = A + B + C,\)

其中

\(A := G'_1(\lambda_1 + \lambda_2) ; \quad B := G'_2(\lambda_1 + \lambda_2) ; \quad C := \lambda_1 G''_1(\lambda_1 + \lambda_2) + \lambda_2 G''_2(\lambda_1 + \lambda_2) .\)

由此可得

\(\Delta = (2A + C)(2B + C) - (A + B + C)^2\)
\(= 4AB + 2(A + B)C + C^2 - (A + B)^2 - 2(A + B)C - C^2\)
\(= 4AB - A^2 - 2AB - B^2\)
\(= -(A - B)^2,\)

除非 \(A = B\)，即 \(G'_1(\lambda_1 + \lambda_2) = G'_2(\lambda_1 + \lambda_2)\)，否则上式严格为负。因此，\(f(\lambda_1, \lambda_2)\) 通常不是 \(\lambda_1\) 和 \(\lambda_2\) 的共同凸函数。

在等待成本为线性的系统的特殊情况下，我们有 \(G_i(\cdot) = b_i \cdot W(\cdot)\)，其中 \(W(\lambda)\) 是客户（无论其类别如何）在系统中的预期等待时间。在这种情况下，我们看到 \(\Delta = -((b_1 - b_2)W'(\lambda_1 + \lambda_2))^2,\)

除非 \(b_1 = b_2\)，即各类别对延迟的敏感度相同，否则上式严格为负。如果各类别具有异质性，即 \(b_1 \neq b_2\)，则在可行区域的 _每个_ 点上共同凸性条件均不成立（参见第 1 章第 1.4.2 节）。

请注意，我们所假设的唯一属性是：每个类别的每客户等待成本是流量之和的一个递增、凸且可微函数，并且每个类别的单位时间等待成本是流量（单位时间到达的客户数量）与每客户等待成本的乘积。所有这些属性在文献中都很弱且常见。假设每个 \( G_i(\cdot) \) 都是凸的，仅仅是假设每个类别的等待边际成本不会随着总流量的增加而减少。正如我们所观察到的，这一属性在我们的规范示例中成立：具有线性等待成本和 FIFO 排队规则的 \( M/GI/1 \) 排队。在排队论中，关系——单位时间等待成本 \(\equiv\)（到达率）\(\times\)（每客户等待成本）——是 \( H = \lambda G \) 的一个特例，后者是 \( L = \lambda W \) 的推广，在弱假设下成立。（参见 El-Taha 和 Stidham [60]，第 6 章。在线性等待成本的情况下，这直接从 \( L = \lambda W \) 本身得出。）

正如我们所指出的，等待成本函数的非凸性可能导致社会优化问题的目标函数无法共同凹。在线性效用函数的情况下，这种失败是直接且普遍的：社会最优性的目标函数始终是非凹的。由于它们在文献中受到广泛关注，并且会导致类别主导，我们将在下面的第 4.5 节详细研究线性效用函数。

通常，当社会最优性的目标函数不是共同凹的时，KKT（必要）条件可能不足以保证社会最优分配。这些条件可能有多个解，其中一些可能是鞍点或局部极小值，而不是局部极大值，更不用说全局极大值了。通常，目标函数的共同凹性取决于 \( U_i(\lambda_i) \) 函数“有多严格地凹”。第 4.6 节展示了具有共同凹性和不具有共同凹性的值函数示例，所有这些都在具有线性等待成本函数的 \( M/M/1 \) 排队的背景下。

#### 4.4.4 设施最优性

现在从设施运营商的角度考虑系统，其目标是选择类别相关的过路费 \( \delta_i, i \in M \)，以最大化收入。

与一般模型一样，我们可以通过求解以下问题来找到设施最优到达率，其中 \( \lambda_i, i \in M \) 作为唯一的决策变量，

\[
\max_{\{\lambda_i \ge 0, i \in M\}} \sum_{i \in M} \lambda_i \left( U_i^c(\lambda_i) - G_i \sum_{k \in M} \lambda_k \right),
\]




然后选择 \(\delta_i, i \in M\)，以满足

```
\(\delta_i \ge U'_i(\lambda_i) - G_i(\sum_{k \in M} \lambda_k), \quad i \in M,\)

\(\delta_i = U'_i(\lambda_i) - G_i(\sum_{k \in M} \lambda_k), \quad \text{if } \lambda_i > 0, \quad i \in M.\)
```

令 \(\lambda^f = (\lambda_1^f, \dots, \lambda_m^f)\) 表示到达率的设施最优分配。向量 \(\lambda\) 满足以下最优性的必要 KKT 条件：

```
\(U'_i(\lambda_i) + \lambda_i U''_i(\lambda_i) \le G_i(\lambda) + \sum_{j \in M} \lambda_j G'_j(\lambda) ; \quad (4.52)\)

\(U'_i(\lambda_i) + \lambda_i U''_i(\lambda_i) = G_i(\lambda) + \sum_{j \in M} \lambda_j G'_j(\lambda) \quad \text{if } \lambda_i > 0 ; \quad (4.53)\)

\(\sum_{k \in M} \lambda_k = \lambda , \quad (4.54)\)
```

对所有 \(i \in M\) 成立。因此，类 \(i\) 的设施最优通行费由以下公式给出：

```
\(\delta_i^f = \sum_{k \in M} \lambda_k^f G'_k(\sum_{k \in M} \lambda_k^f) - \lambda_i^f U''_i(\lambda_i^f) ,\)
```

对所有 \(i \in M\) 成立。

与本章的一般模型一样，该问题的目标函数在 \(\lambda\) 中可能不是凹的，即使在 \(U_i(\lambda_i)\) 是凹的（运行）假设下也是如此，因为 \(\lambda_i U_i'(\lambda_i)\) 可能不是凹的。因此，在这种情况下，与社会最优问题形成对比，即使类-\(i\) 的单位时间等待成本 \(H_i(\lambda) = \lambda_i G_i(\lambda)\) 在 \(\lambda\) 中是共同凹的，目标函数的凹性也可能失效。

由于设施优化的目标函数可能不是凹的，必要条件 (4.52)、(4.53) 和 (4.54) 可能不足以保证到达率向量 \(\lambda = (\lambda_i, i \in M)\) 在全局最优。这些条件可能有多个解，包括局部极大值、局部极小值或鞍点。

### 4.5 线性效用函数：类主导

在本节中，我们将花些时间讨论线性效用函数的“极端”情况，主要是在前一节讨论的等待成本取决于总到达率的模型背景下。我们这样做不仅是因为线性效用函数在文献中已被广泛考虑，还因为目标函数缺乏共同凹性的后果在这种情况下最为显著。具体来说，结果表明，在个人和社会最优性下，最优分配表现出类主导性——即，一个类具有正到达率，而所有其他类的到达率均为零。（类最优分配通常不具有类主导性。）

那么假设每个类的效用函数为线性：

```
\(U_i(\lambda_i) = r_i \lambda_i, \quad i \in M . \quad (4.55)\)
```

我们假设 \(r_1 > r_2 > \cdots > r_m\)。进入的类 \(i\) 客户需缴纳通行费 \(\delta_i\)，该费用可能高于 \(\delta_m\)。

关于等待成本函数，我们主要将注意力限制在前一节的模型中。也就是说，我们假设每个类 \(i \in M\) 都有一个一般（可微、非递减且凸）的等待成本函数 \(G_i(\lambda)\)，它取决于总到达率 \(\lambda = \sum_{i \in M} \lambda_i\)。回顾一下，这些假设的一个实例是稳态 \(M/GI/1\) 排队系统，具有线性等待成本和类独立服务时间，并在 FIFO 排队规则下运行。

我们还考虑该模型的一个变体，具有类相关服务时间，在该变体中，等待成本不仅取决于总到达率，但个人最优、社会最优和设施最优分配仍然表现出类主导性。（参见第 4.5.5 节。）

#### 4.5.1 个人最优到达率

当效用函数采用 (4.55) 的形式时，分配 \(\lambda = (\lambda_i, i \in M)\) 将是个人优化客户的纳什均衡，当且仅当

```
\(r_i \le G_i(\lambda) + \delta_i\)
\(r_i = G_i(\lambda) + \delta_i, \text{ if } \lambda_i > 0 ,\)
```

对所有 \(i \in M\) 成立，其中 \(\lambda = \sum_{i \in M} \lambda_i\)。因此，为了使两个类（例如 \(i = 1\) 和 \(i = 2\)）具有正到达率，必须有

```
\(r_1 = G_1(\lambda) + \delta_1 , \quad (4.56)\)
```

```
\(r_2 = G_2(\lambda) + \delta_2 . \quad (4.57)\)
```

请注意，如果对于特定的 \(\lambda\) 值，(4.56) 和 (4.57) 都成立，那么任何满足 \(\lambda_1 + \lambda_2 = \lambda\)、\(\lambda_1 \ge 0\)、\(\lambda_2 \ge 0\) 的分配 \((\lambda_1, \lambda_2)\) 都将是个人最优的。

在什么情况下，我们可以期望存在一个正的 \(\lambda\) 值同时满足 (4.56) 和 (4.57)？首先请注意，对于任意的 \(\lambda\) 值，如果我们可以自由选择通行费 \(\delta_1\) 和 \(\delta_2\)，并且允许它们是类相关的，那么我们可以选择它们，使得对于该 \(\lambda\) 值，(4.56) 和 (4.57) 都成立。（设置 \(\delta_1 = r_1 - G_1(\lambda)\) 和 \(\delta_2 = r_2 - G_2(\lambda)\)。）另一方面，如果 \(\delta_1\) 和 \(\delta_2\) 是给定的，那么为了使 (4.56) 和 (4.57) 都成立，我们必须能够找到一个 \(\lambda\) 值，使得

```
\(G_1(\lambda) = r_1 - \delta_1 ,\)
\(G_2(\lambda) = r_2 - \delta_2 ,\)
```

这通常是不可能的。例如，在线性等待成本函数的情况下 - \( G_i(\lambda) = h_i \cdot W(\lambda) \) - 为了使这成为可能，我们必须有

\( (r_1 - \delta_1)/h_1 = (r_2 - \delta_2)/h_2 = W(\lambda) . \)

因此我们可以看出，当效用函数为线性且通行费是给定的（特别是当两个通行费均为零）时，在个人最优分配中，多个类具有正到达率是一种“罕见事件”。普遍的情况是存在类主导性，即，一个类具有正到达率，而所有其他类的到达率均为零。事实上，即使 (4.56) 和 (4.57) 都成立，仍然存在一个类主导解，例如，\( \lambda_1 = \lambda_2 = 0\)。（请回顾，在这种情况下，直线 \( \lambda_1 + \lambda_2 = \lambda \) 上的任何非负分配，包括两个端点，都是个人最优的。）

总结一下：在线性效用函数的情况下，个人优化问题总是存在一个类主导解。主导类 \( i \) 和相关的到达率 \(\lambda\) 由以下条件表征：

\( r_i = G_i(\lambda) + \delta_i , \quad r_k \le G_k(\lambda) + \delta_k , \text{ for all } k \ne i . \)

##### 4.5.1.1 线性等待成本

在线性等待成本的情况下 - \( G_i(\lambda) = h_i \cdot W(\lambda), i \in M \) - 我们有

\( (r_i - \delta_i)/h_i = \max_{\{k \in M\}} \{(r_k - \delta_k)/h_k\} , \)

并且 \(\lambda\) 是以下方程的解

\( W(\lambda) = (r_i - \delta_i)/h_i . \)

当所有通行费均为零时，我们有

\( r_i/h_i = \max_{\{k \in M\}} \{r_k/h_k\} , \)

并且

\( W(\lambda) = r_i/h_i . \)

也就是说，主导类是每单位等待成本率获得的回报最大的类。

#### 4.5.2 类最优到达率

请回顾，在类优化的情况下，类 \( i \) 的经理关注的是最大化类 \( i \) 作业每单位时间获得的净收益 \( B_i(\lambda) \)，其形式现在为

\( B_i(\lambda) = \lambda_i(r_i - G_i(\lambda) - \delta_i) , \quad (4.58) \)

其中 \(\lambda = \sum_{k \in M} \lambda_k\)。不失一般性，我们在此假设对于所有 \(i \in M\)，\(\delta_i = 0\)。（为了容纳非零通行费，在整个分析中只需将 \(r_i\) 替换为 \(r_i - \delta_i\)。）

给定到达率 \(\lambda_k, k \neq i\) 的固定值，因此类 \(i\) 经理的最优策略是选择一个 \(\lambda_i\) 值，使得

\(\lambda_i = \arg \max_{(\lambda_i \ge 0)} \{ \lambda_i (r_i - G_i(\lambda_i + \bar{\lambda}_i)) \} , \quad (4.59)\)

其中

\(\bar{\lambda}_i := \sum_{k \neq i} \lambda_k = \lambda - \lambda_i .\)

对于每个 \(i \in M\)，以下 KKT 条件是 \(\lambda_i\) 最大化 \(B_i(\lambda)\) 所必需的，其中 \(k \neq i\) 时 \(\lambda_k\) 固定：

\(r_i \le G_i(\lambda_i + \bar{\lambda}_i) + \lambda_i G'_i(\lambda_i + \bar{\lambda}_i) , \quad (4.60)\)
\(r_i = G_i(\lambda_i + \bar{\lambda}_i) + \lambda_i G'_i(\lambda_i + \bar{\lambda}_i), \text{ if } \lambda_i > 0 . \quad (4.61)\)

因此，为了使分配 \(\lambda = (\lambda_i, i \in M)\) 成为类最优，(4.60) 和 (4.61) 必须对所有 \(i \in M\) 同时成立。

在本节中，我们将把注意力集中在具有线性等待成本和 FIFO 规则的 \(M/GI/1\) 排队系统的特殊情况上。我们还将假设服务时间是类独立的。因此，我们做出以下假设：

### 假设 7

- 1. 每个类的效用函数为线性：\(U_i(\lambda_i) = r_i \cdot \lambda_i, i \in M\)，其中 \(r_1 > r_2 > \cdots > r_m\)；
- 2. 排队规则为 FIFO，
- 3. 设施作为稳态 \(M/GI/1\) 排队系统运行，服务时间分布为类独立，均值 \(\mathbf{E}[S] = 1/\mu\) 和二阶矩 \(\mathbf{E}[S^2] = 2\beta/\mu^2\)；
- 4. 每个类 \(i\) 的等待成本函数是系统中预期（稳态）等待时间的线性函数，其中 \(h_i =\) 每单位时间等待成本，\(i \in M\)。

我们已经知道（参见第 4.4.2 节），在这种情况下假设 6 得到满足，因此存在一个唯一的类最优分配 \(\lambda^* = (\lambda_1^*, \dots, \lambda_m^*)\)。在假设 7 下，我们将能够推导出类最优到达率的闭式表达式。

令 \(W(\lambda)\) 表示当 \(\lambda = \sum_{k \in M} \lambda_k\)（即总到达率）时系统中的预期稳态等待时间。（假设 7 的 (2) 和 (3) 意味着系统中的预期稳态等待时间与类无关，仅取决于总到达率 \(\lambda\)。）根据 Pollaczek-Khintchine 公式，我们有

\(W(\lambda) = \frac{1}{\mu} + \frac{\lambda \beta}{\mu(\mu - \lambda)} ,\)


= \frac{\mu - \beta'\lambda}{\mu(\mu - \lambda)}, \quad (4.62)

for \(0 \le \lambda < \mu\), where \(\beta' := 1 - \beta\). 根据假设 7 (4)，\(G_i(\lambda) = h_i W(\lambda)\)，\(i \in M\)。结合假设 7 (1)，这意味着类 \(i\) 的单位时间净收益由以下公式给出

\(B_i(\lambda) = r_i \lambda - \lambda_i h_i W(\lambda) , \quad (4.63)\)

其中 \(W(\lambda)\) 由 (4.62) 给出。

如前所述，在假设 7 下，存在唯一的类最优解 \(\mathbf{X}^* = (X_1^*, \dots, X_M^*)*，因此它是必要条件 (4.19)、(4.20)、\(i \in M\) 的唯一解。在这种情况下，这些条件采用以下形式（\(i \in M\)）：

\(r_i \le h_i(W(\lambda) + \lambda_i W'(\lambda)) \quad (4.64)\)

\(r_i = h_i(W(\lambda) + \lambda_i W'(\lambda)) \quad , \text{if } \lambda_i > 0 , \quad (4.65)\)

其中 \(\lambda = \sum_{i \in M} \lambda_i\)。

我们将关注内部解的情况，\(\lambda_i^* > 0\)，\(i \in M\)。对于每个 \(i \in M\)，令 \(\mu_i := \mu - \sum_{k \neq i} \lambda_k\)。注意，\(\mu_i\) 可以解释为在向每个类 \(k\)（\(k \neq i\)）分配流量 \(\lambda_k\) 后，类 \(i\) 剩余的服务能力。还要注意，对于所有 \(i \in M\)，\(\mu_i - \lambda_i = \mu - \lambda\)。因此，对于每个 \(i \in M\)，有

\(\begin{aligned} W(\lambda) + \lambda_i W'(\lambda) &= \frac{\mu - \beta'\lambda}{\mu(\mu - \lambda)} + \frac{(1 - \beta')\lambda_i}{(\mu - \lambda)^2} \\ &= \frac{(\mu - \beta'\lambda)(\mu - \lambda) + (1 - \beta')\mu\lambda_i}{\mu(\mu - \lambda)^2} \\ &= \frac{((1 - \beta')\mu + \beta'\mu_i - \beta'\lambda)(\mu_i - \lambda_i) + (1 - \beta')\mu\lambda_i}{\mu(\mu_i - \lambda_i)^2} \\ &= \frac{\beta'\lambda_i^2 - 2\beta'\mu_i\lambda_i + ((1 - \beta')\mu + \beta'\mu_i)\lambda_i}{\mu(\mu_i - \lambda_i)^2} . \end{aligned}\)

将此表达式代入 (4.65) 得到平衡条件

\(h_i(\beta'\lambda_i^2 - 2\beta'\mu_i\lambda_i + ((1 - \beta')\mu + \beta'\mu_i)\lambda_i) = r_i\mu(\mu_i - \lambda_i)^2 \quad , i \in M . \quad (4.66)\)

合并同类项，(4.66) 化简为

\(h_i(1 - \beta')\mu\mu_i = (r_i\mu - h_i\beta')(\mu_i - \lambda_i)^2 \quad , i \in M .\)

由于 \(r_i\mu - h_i\beta' > 0\) 由假设 7 中的 \(r_i\mu > h_i\) 以及 \(\beta' \le 1/2\) 这一事实得出，我们除以这个正量，得到关于 m 个未知数的以下非线性方程组：

\(\nu_i \mu_i = (\mu_i - \lambda_i)^2 \quad , i \in M , \quad (4.67)\)

其中 \(\nu_i := (h_i(1-\beta')\mu/(r_i\mu - h_i\beta')) > 0\)，\(i \in M\)。求解 (4.67) 得 \(\lambda_i\) 为

\(\lambda_i = \mu_i - \sqrt{\nu_i \mu_i} \quad , i \in M . \quad (4.68)\)

注意，\(\lambda_i\) 的这个表达式与单类情况下社会最优到达率的表达式形式相同（参见），

\(\lambda^* = \mu - \sqrt{\nu \mu} ,\)

且在 \(m=1\) 时退化为该表达式。多类情况下的关键区别在于，(4.68) 不给出 \(\lambda_i\) 的显式表达式，因为参数 \(\mu_i\) 依赖于 \(\lambda_j\)（\(j \neq i\)）。

为求解非线性系统 (4.67) 中的 \(\lambda_i\)（\(i \in M\)），首先注意，由于对于所有 \(i \in M\) 都有 \(\mu_i - \lambda_i = \mu - \lambda\)，我们可以将 (4.67) 改写为

\(\nu_i \mu_i = \nu^2 , i \in M ,\) (4.69)

其中未知数 \(\nu = \mu - \lambda\) 可以解释为整个系统的“过剩”能力。重写这些方程并将其与定义 \(\nu\) 的方程结合，得到关于 \(m+1\) 个未知数 \(\lambda_1, \dots, \lambda_m, \nu\) 的以下 \(m+1\) 个方程组：

\(\mu - \sum_{k \neq i} \lambda_k = \nu^2 \nu_i^{-1} , i \in M\) (4.70)

\(\mu - \sum_{k \in M} \lambda_k = \nu\) (4.71)

方程 (4.70) 的第 i 个方程与方程 (4.71) 共同给出

\(\nu^2 \nu_i^{-1} = \mu - \sum_{k \neq i} \lambda_k = \nu + \lambda_i ,\)

由此我们得到关于 \(\nu\) 的 \(\lambda_i\) 表达式如下：

\(\lambda_i = \nu^2 \nu_i^{-1} - \nu , i \in M .\) (4.72)

对 \(m\) 个方程 (4.70) 求和得到二次方程，

\(\nu^2 \sum_{k \in M} \nu_k^{-1} - (m-1)\nu - \mu = 0\)

求解该方程得到 \(\nu\) 的以下显式表达式：

\(\nu = \left( 2 \sum_{k \in M} \nu_k^{-1} \right)^{-1} \left( m - 1 + \left[ (m-1)^2 + 4\mu \sum_{k \in M} \nu_k^{-1} \right]^{1/2} \right) .\) (4.73)

回顾，在求解方程 (4.65) 时我们假设存在内部解。为确保 (4.72) 得到 \(\lambda_i > 0\)（\(i \in M\)），我们要求对于所有 \(i \in M\) 都有 \(\nu_i < \nu\)。

##### 4.5.2.1 连续时间动态算法

考虑第 4.3.1.2 节中讨论的连续时间动态算法。对于本节考虑的模型，控制该算法的微分方程采用以下形式，

\(\frac{d}{dt}\lambda_i(t) = \omega_i (r_i - h_i [W_i(\lambda(t)) + \lambda_i(t)W'(\lambda(t))]), \ i \in M .\)

其中 \(\lambda(t) = \sum_{k \in M} \lambda_k(t)\)。由于该模型满足假设 6，我们知道动态算法全局收敛到唯一的类最优分配 \(\lambda^**，其显式形式我们刚刚推导出。

##### 4.5.2.2 离散时间动态算法

我们现在考虑一种离散时间动态算法。具体来说，我们将研究一种在离散阶段 \(n = 0, 1, \dots\) 上运行的松弛序列算法（参见第 3 章第 3.2 节）。在每个阶段 \(n\)，类管理人员轮流（按顺序）更新其流量控制策略。顺序不是唯一的，任何序列都足够，只要在每个步骤中保持相同。在某个特定类调整其策略后，其新流量率的值会广播给所有其他类。序列中的下一个类然后继续更新其策略。

在序列算法的步骤 \(n+1 \ge 1\) 中，类 \(i\) 的最佳回复策略由以下公式给出

\(\nu_i^{(n)} := \arg \max_{\lambda \ge 0} B_i(\lambda_1^{(n+1)}, \dots, \lambda_{i-1}^{(n+1)}, \lambda_i, \lambda_{i+1}^{(n)}, \dots, \lambda_m^{(n)}), \ i \in M ,\)

使用任意（可接受）的初始策略向量 \(\lambda^{(0)} = (\lambda_1^{(0)}, \dots, \lambda_m^{(0)})\)。然而，我们假设每个类管理人员使用松弛更新，即前一策略 \(\lambda_i^{(n)}\) 与最佳回复策略 \(\nu_i^{(n)}\) 的线性组合，具体为，

\(\lambda_i^{(n+1)} = (1 - \omega)\lambda_i^{(n)} + \omega \nu_i^{(n)}, \quad (4.74)\)

其中 \(\omega\) 是任意（非负）松弛参数。

注意，当 \(\omega = 1\) 时没有松弛，该过程退化为最佳回复。\(\omega < 1\)（\(\omega > 1\)）的情况称为欠松弛（过松弛）。还要注意，当 \(m = 1\) 时，该过程退化为第 3 章中引入的单类离散时间算法的变体之一（参见第 3.3 节中的方程 (3.24)）。

为研究序列离散时间算法的渐近行为，我们首先重新审视类 \(i\) 的平衡寻求行为。回顾，类 \(i\) 管理人员在给定其他类的到达率 \(\lambda_k\)（\(k \neq i\)）的情况下，将寻求最大化类 \(i\) 的净收益。得到的到达率 \(\lambda_i\) 由以下公式给出

\(\lambda_i = \mu_i - \sqrt{\nu_i \mu_i} ,\)

其中 \(\mu_i = \mu - \sum_{k \neq i} \lambda_k\)（参见方程 (4.68)）。也就是说，在知道其他类的策略 \(\lambda_k\)（\(k \neq i\)）的情况下，类 \(i\) 的最佳回复由非线性映射 \(\Gamma_i(\lambda) = \mu_i - (\nu_i \mu_i)^{1/2}\) 给出。

为分析非线性系统 \(\Gamma(\lambda) = (\Gamma_1(\lambda), \dots, \Gamma_m(\lambda))\)，我们将使用李雅普诺夫第一法，即检查差分方程系统 \(\lambda^{(n+1)} = \Gamma(\lambda^{(n)})\) 的平衡不动点 \(\lambda^c\) 附近系统的线性化近似。\(\Gamma(\lambda)\) 的 \(m \times m\) 雅可比矩阵的元素为

\(\frac{\partial}{\partial \lambda_j} \Gamma_i(\lambda) = \begin{cases} -1 + (1/2)(\nu_i/\mu_i)^{1/2}, & i=j \\ 0, & i \neq j \end{cases}\)

在平衡时，方程 (4.69) 成立，因此雅可比矩阵由以下公式给出

\(J = \begin{pmatrix} 0 & -\eta_1 & \cdots & -\eta_1 \\ -\eta_2 & 0 & \cdots & -\eta_2 \\ \vdots & \vdots & \ddots & \vdots \\ -\eta_m & -\eta_m & \cdots & 0 \end{pmatrix},\)

其中 \(\eta_i := 1 - (1/2)(\nu_i/\nu) \in (\frac{1}{2}, 1)\)，\(i \in M\)。

定义从平衡点出发的扰动向量 \(y^{(n)} := \lambda^{(n)} - \lambda^c\)，得到线性化不动点方程 \(y = Jy\)。该矩阵方程可以改写为等价线性方程组 \(By = 0\)，其中 \(B := I - J\)。考虑等价变换系统 \(\overline{B}y = 0\) 也将很方便，其中

\(\overline{B} := \Delta^{-1} B = \begin{pmatrix} \eta_1^{-1} & 1 & \cdots & 1 \\ 1 & \eta_2^{-1} & \cdots & 1 \\ \vdots & \vdots & \ddots & \vdots \\ 1 & 1 & \cdots & \eta_m^{-1} \end{pmatrix},\)

其中 \(\Delta := \text{diag}(\eta_1, \dots, \eta_m)\)。显然，\(\overline{B}\) 是对称正定的。

这个线性化系统将控制扰动 \(y\) 在较小时的行为，从而确定原始非线性系统在平衡点局部邻域内的行为。因此，松弛序列算法在平衡点局部邻域内的行为可以用我们的线性化扰动系统近似为

\(y^{(n+1)} = (1-\omega)y^{(n)} + \omega[J^l y^{(n+1)} + J^u y^{(n)}]\)
\(= \omega J^l y^{(n+1)} + [(1-\omega)I + \omega J^u]y^{(n)},\)

其中 \(J^l\) 和 \(J^u\) 分别是 \(J\) 的下三角矩阵和上三角矩阵。这个近似算法对应于高斯-赛德尔矩阵迭代过程 \(y^{(n+1)} = G_\omega y^{(n)}\)，用于求解线性方程组（参见，例如，Varga [194]）。这里高斯-赛德尔矩阵由以下公式给出

\(G_\omega = (I - \omega J^l)^{-1} [(1-\omega)I + \omega J^u],\)

它源于系统矩阵 \(B = I - J\) 的分裂，由以下公式给出

\(B = M_\omega - N_\omega,\)

其中非奇异矩阵 \(M_\omega := \frac{1}{\omega}I - J^l\) 和 \(N_\omega := \frac{1-\omega}{\omega}I + J^u\)。





##### 4.5.2.3 离散时间动态算法：与功率最大化的等价性

此处我们指出，关于类最优平衡的局部稳定性，净收益最大化模型在功率准则下具有等价对应物（参见第2章第2.5节），该对应物在电信文献中已得到广泛研究。对于多类模型，类 \( i \) 的（广义）功率形式为

\( P_i(\lambda) := \frac{\lambda_i^{\alpha_i}}{W(\lambda)}, \)

\( i \in M \)，且（如常）\( \lambda = \sum_{k \in M} \lambda_k \)。在功率准则下，类 \( i \) 管理者的目标是在给定 \( \lambda_k, k \neq i \) 的值下，选择 \( \lambda_i \ge 0 \) 以最大化 \( P_i(\lambda) \)。此处，参数 \( \alpha_i > 0 \) 是一个权重因子，类 \( i \) 管理者可使用它以在吞吐量和平均等待时间之间实现所需的权衡。

对于服务率为 \( \mu \) 的 M/M/1 排队系统，我们有

\(\begin{aligned} P_i(\lambda) &= \lambda_i^{\alpha_i}(\mu - \lambda) \\ &= \lambda_i^{\alpha_i}(\mu_i - \lambda_i), \end{aligned}\)

其中 \( \lambda = \sum_{k \in M} \lambda_k \) 且 \( \mu_i = \mu - \sum_{k \neq i} \lambda_k \)。类 \( i \) 的管理者选择 \( \lambda_i \) 以在给定 \( \lambda_k, k \neq i \)（等价地，给定 \( \mu_i \)）的情况下最大化 \( P_i(\lambda) \)。该问题与第2章第2.5.1节中考虑的单类功率最大化问题采用相同形式。在给定 \( \mu_i \) 的情况下，\( \lambda_i \) 最大化 \( P_i(\lambda) \) 的必要条件是

\( \frac{\partial}{\partial \lambda_i} P(\lambda) = \lambda_i^{\alpha_i - 1} (\alpha_i (\mu_i - \lambda_i) - \lambda_i) = 0, \)

其唯一解为，

\( \lambda_i = \left( \frac{\alpha_i}{\alpha_i + 1} \right) \mu_i. \) (4.75)

在功率准则下的类最优解中，该关系必须对所有 \( i \in M \) 同时成立。由于 \( \mu_i = \mu - \sum_{k \neq i} \lambda_k \)，我们有以下线性方程组：

\( \lambda_i + \left( \frac{\alpha_i}{\alpha_i + 1} \right) \sum_{k \neq i} \lambda_k = \left( \frac{\alpha_i}{\alpha_i + 1} \right) \mu_i, \ i \in M. \)

用矩阵-向量术语，该系统可写为 \( P\lambda = b \)，其中

\( P := \begin{pmatrix} 1 & \frac{\alpha_1}{\alpha_1+1} & \cdots & \frac{\alpha_1}{\alpha_1+1} \\ \frac{\alpha_2}{\alpha_2+1} & 1 & \cdots & \frac{\alpha_2}{\alpha_2+1} \\ \vdots & \vdots & \ddots & \vdots \\ \frac{\alpha_m}{\alpha_m+1} & \frac{\alpha_m}{\alpha_m+1} & \cdots & 1 \end{pmatrix} \text{ and } b := \begin{pmatrix} \frac{\alpha_1}{\alpha_1+1} \\ \frac{\alpha_2}{\alpha_2+1} \\ \vdots \\ \frac{\alpha_m}{\alpha_m+1} \end{pmatrix} \mu. \)

由于系统是线性的，在平衡点的局部邻域内无需进行线性化。这为建立全局收敛结果提供了机会。

通过代换 \(\eta_i = \alpha_i/(1+\alpha_i)\)，净收益准则下线性化系统矩阵 \(B\) 的函数形式与功率准则下的系统矩阵 \(P\) 相同。利用净收益准则下 \(\eta_i = 1 - (1/2)(\alpha_i/(\nu)) \in (\frac{1}{2}, 1)\) 这一事实，我们看到上述代换将净收益问题的线性化版本归约为功率问题的一个实例，其中 \(\alpha_i = \eta_i/(1-\eta_i) = (\eta_i^{-1}-1)^{-1} > 1\)。由于求解这些系统的矩阵迭代算法（特别是标准和松弛高斯-赛德尔及雅可比技术）仅仅是系统矩阵的分裂，因此每个系统的行为相同。因此，在功率准则下且对所有 \( i \in M \) 均有 \( \alpha_i > 1 \) 的 \( M/M/1 \) 系统的全局行为，等价于在具有线性等待成本和固定奖励的净收益准则下的 \( M/GI/1 \) 系统的局部行为。我们在此指出，为我们的净收益问题推导的额外结果（特别是为松弛算法开发的结果）在功率准则下具有等价对应物。

##### 4.5.2.4 离散时间动态算法：松弛顺序版本的收敛性

现在我们考察在第4.5.2.2节中开发的松弛顺序算法的渐近行为。由于收敛性取决于松弛高斯-赛德尔矩阵 \(\overline{G}_\omega\) 的谱半径，我们引用文献[194]中的定理3.5，该定理确立了 \(\rho(\overline{G}_\omega) \ge |1 - \omega|\)。因此，当 \(|1 - \omega| \ge 1\) 时松弛顺序算法发散，这使我们能够将注意力限制在 \(0 < \omega < 2\) 的情况。

### 定理 4.7 对于所有 \( m \ge 1 \)，参数 \( 0 < \omega < 2 \) 的松弛顺序算法局部收敛于内部纳什平衡 \(\mathbf{X}^*\)。

证明 我们将张和杜利杰里斯[200]中的证明扩展到松弛算法。具有非奇异 \(\overline{M}_\omega = \Delta^{-1}\mathbf{M}_\omega\) 和 \(\overline{N}_\omega = \Delta^{-1}\mathbf{N}_\omega\) 的松弛高斯-赛德尔分裂 \(\overline{B} = \overline{M}_\omega - \overline{N}_\omega\) 定义了相应的松弛高斯-赛德尔矩阵

```
\(\overline{G}_\omega = (\overline{M}_\omega)^{-1} \overline{N}_\omega = (\overline{M}_\omega)^{-1} (\overline{M}_\omega - \overline{B})\)
\(= I - (\overline{M}_\omega)^{-1} \overline{B} = I - (\Delta^{-1} \mathbf{M}_\omega)^{-1} \Delta^{-1} \mathbf{B} = I - (\mathbf{M}_\omega)^{-1} \mathbf{B}\)
\(= (\mathbf{M}_\omega)^{-1} (\mathbf{M}_\omega - \mathbf{B}) = (\mathbf{M}_\omega)^{-1} \mathbf{N}_\omega = \mathbf{G}_\omega\) .
```

由于 \(\omega \overline{M}_\omega = \Delta^{-1}(I - \omega J^T)\) 是非奇异的，且 \(\overline{B}\) 对所有 \(\omega\) 均为对称正定，根据 Varga [194] 中的定理 3.6，\(\rho(\overline{G}_\omega) = \rho(\mathbf{G}_\omega) < 1\) 得证。因此，对于所有 \( m \ge 1 \) 均存在收敛性。

#### 4.5.3 社会最优到达率

社会优化问题现在采用以下形式：

$$
\max_{\{\lambda, \lambda_i, i \in M\}} \mathcal{U}(\boldsymbol{\lambda}) = \sum_{i \in M} \lambda_i (r_i - h_i G_i(\lambda))
$$
s.t. $$
\sum_{i \in M} \lambda_i = \lambda
$$
$$
\lambda_i \ge 0, \quad i \in M
$$

为了不失一般性，我们再次考虑两类的情况：\(M = \{1, 2\}\)。在此情况下，社会优化问题可写为如下形式：

$$
\max_{(\lambda, \lambda_1, \lambda_2)} \mathcal{U}(\lambda_1, \lambda_2) = r_1 \lambda_1 - \lambda_1 h_1 G_1(\lambda) + r_2 \lambda_2 - \lambda_2 h_2 G_2(\lambda)
$$
s.t. $$
\lambda_1 + \lambda_2 = \lambda, \quad \lambda_1 \ge 0, \quad \lambda_2 \ge 0.
$$

假设在最优流量分配下总流量等于 \(\lambda\)。具有该总流量值的所有点 \((\lambda_1, \lambda_2)\) 的轨迹即为直线，

\(\lambda_1 + \lambda_2 = \lambda.\)

因此，最优流量分配必须求解以下“背包”问题：

$$
\max_{(\lambda_1, \lambda_2)} (r_1 - G_1(\lambda))\lambda_1 + (r_2 - G_2(\lambda))\lambda_2
$$
s.t. $$
\lambda_1 + \lambda_2 = \lambda
$$
$$
\lambda_1 \ge 0, \quad \lambda_2 \ge 0.
$$

由于目标函数和约束均为线性（回顾 \(\lambda\) 是固定的），该问题的最优解将位于极点，其中 \(\lambda_1\) 或 \(\lambda_2\) 等于 \(\lambda\)，另一变量等于零。因此，社会最优流量分配将表现出类主导性。

进一步的观察如下。考虑直线 \(\lambda_1 + \lambda_2 = \lambda\)，其中 \(\lambda\) 被选择使得

\(r_1 - G_1(\lambda) = r_2 - G_2(\lambda).\) (4.76)

沿着这条直线，总流量 \(\lambda\) 和总净效用 \(\mathcal{U}(\lambda_1, \lambda_2)\) 均为常数：\(\mathcal{U}(\lambda_1, \lambda_2) = u\)。特别是，这条直线上的两个极点 \((\lambda, 0)\) 和 \((0, \lambda)\) 共享该净效用；即，

\(\mathcal{U}(\lambda, 0) = \mathcal{U}(0, \lambda) = u.\)

但是

$$
\mathcal{U}(\lambda, 0) \le \mathcal{U}(\lambda_1^*, 0), \\
\mathcal{U}(0, \lambda) \le \mathcal{U}(0, \lambda_2^*),
$$


where \(\lambda_i^*\) 是仅当类 \(i\) 接收正流量时分配给类 \(i\) 的最优流量。因此我们看到，沿直线 \(\lambda_1 + \lambda_2 = \lambda\) 的所有流量分配，当 \(\lambda\) 满足 (4.76) 时，都受到两个最优单类分配的支配。我们将在下文使用此结果。

**备注 2** 当然，我们的示例是特殊的，因为类效用函数 \(U_i(\lambda_i)\) 是线性的。如前所述，如果 \(U_i(\lambda_i)\) 是“足够严格凹的”，这可能会覆盖等待成本的非凸性并使内部点最优。但即便如此，人们也必须警惕一阶条件的多个解，其中一些解将是目标函数的驻点或局部最大值。我们将在下文第 4.6 节中给出几个具有非线性效用函数的示例。

仍有一个问题：如果存在，一阶条件的内部点解有何意义？由于涉及的所有函数都是可微的，我们知道一阶条件对于内部点在社会上最优是*必要*的。但目标函数的非凹性意味着它们可能不充分。

对于我们的示例，结果表明，一阶条件不仅不充分，而且这些条件的内部点解的净效用总不大于*每个*最优单类分配 \((\lambda_1^*, 0)\) 和 \((0, \lambda_2^*)\) 的净效用。要看清这一点，请写出内部点最优的一阶必要条件：

```
\frac{\partial}{\partial \lambda_1} \mathcal{U}(\lambda_1, \lambda_2) = r_1 - G_1(\lambda_1 + \lambda_2) - [\lambda_1 G'_1(\lambda_1 + \lambda_2) + \lambda_2 G'_2(\lambda_1 + \lambda_2)]
= 0 ;
\frac{\partial}{\partial \lambda_2} \mathcal{U}(\lambda_1, \lambda_2) = r_2 - G_2(\lambda_1 + \lambda_2) - [\lambda_1 G'_1(\lambda_1 + \lambda_2) + \lambda_2 G'_2(\lambda_1 + \lambda_2)]
= 0 .
```

设 \((\tilde{\lambda}_1, \tilde{\lambda}_2)\) 为这些条件的一个解，并假设 \(\tilde{\lambda}_1 > 0\)、\(\tilde{\lambda}_2 > 0\) 且 \(\tilde{\lambda}_1 + \tilde{\lambda}_2 < 1\)。由此可得：

```
r_1 - G_1(\tilde{\lambda}_1 + \tilde{\lambda}_2) = r_2 - G_2(\tilde{\lambda}_1 + \tilde{\lambda}_2) ,
```

因此，一阶条件的内部解必须位于直线 \(\tilde{\lambda}_1 + \tilde{\lambda}_2 = \tilde{\lambda}\) 上，其中 \(\tilde{\lambda}\) 满足方程

```
r_1 - G_1(\tilde{\lambda}) = r_2 - G_2(\tilde{\lambda}) .
```

也就是说，一阶条件的内部解必须位于由 (4.76) 定义的直线上，其中 \(\lambda = \tilde{\lambda}\)。因此（参见上文讨论）

```
\mathcal{U}(\tilde{\lambda}_1, \tilde{\lambda}_2) \le \mathcal{U}(\lambda_1^*, 0) ,
\mathcal{U}(\tilde{\lambda}_1, \tilde{\lambda}_2) \le \mathcal{U}(0, \lambda_2^*) .
```

也就是说，一阶条件的任何内部解都受到*两个*最优单类分配的支配。换句话说，无论哪个类，系统通过将所有流量分配给单一类所获得的净效用，都大于使用满足一阶条件的内部分配！

最后一个观察涉及外部效应、拥堵费和均衡解。请注意，向每个进入的客户（无论其类别）收取费用 $\delta$，其中

```
$\delta = \tilde{\lambda}_1 G'_1(\tilde{\lambda}_1 + \tilde{\lambda}_2) + \tilde{\lambda}_2 G'_2(\tilde{\lambda}_1 + \tilde{\lambda}_2)$ ,
```

这使得 \((\tilde{\lambda}_1, \tilde{\lambda}_2)\) 成为个体优化客户的纳什均衡：没有客户有动机偏离其进入或不进入的选择，假设没有其他客户做出改变。（这是真的，因为每个流量 \(\lambda_i\) 都满足相应的一阶条件，而一阶条件对于 \(\lambda_i\) 在其他变量固定时达到目标函数的最大值是充分的，这是由于目标函数在 \(\lambda_i\) 中的凹性。）因此，我们看到，即使收取“正确”的费用（即等于外部效应的费用），系统也不能确定个体优化的客户会被引导至社会最优的流量分配。相反，生成的分配，即使是纳什均衡，也可能受到两个最优单类分配的支配。

因此，当各类别对拥堵的敏感性不同时，我们有一个边际成本分配陷阱的戏剧性示例。

#### 4.5.4 设施最优到达率

对于有兴趣通过收取费用来最大化其收入的设施运营商来说，问题现在采取以下形式（经过通常的变换：参见第 4.4.4 节）：

```
max_{(\lambda_i, i \in M)} \sum_{i \in M} \lambda_i (r_i - G_i(\lambda))
s.t. \sum_{k \in M} \lambda_k = \lambda
\lambda_i \ge 0, \ i \in M .
```

此优化问题与社会优化问题相同。因此，在类效用函数为线性的情况下，设施最优和社会最优的到达率及费用一致。

我们也可以从第 4.2.4 节的观察中推导出这种等价性，即具有类效用函数 \(U_i(\lambda_i)\) 的设施优化问题等价于具有类效用函数 \(U_i(\lambda_i) := \lambda_i U'_i(\lambda_i)\) 的社会优化问题。当 \(U_i(\lambda_i) = r_i \cdot \lambda_i\) 时，我们有 \(U_i(\lambda_i) = \lambda_i \cdot r_i = U_i(\lambda_i)\)。

#### 4.5.5 推广：类依赖服务率

我们现在研究我们一直用来说明结果的 M/GI/1 模型的一个推广。我们考虑一个具有 FIFO 排队规则、线性等待成本和类依赖服务率的 M/GI/1 排队系统。尽管在此模型中，平均等待时间不再仅取决于总到达率，但等待成本函数的形式在类效用函数为线性时仍会导致类支配。我们将通过上面用于等效服务率情况的论证的一个变体来证明这一点（参见第 4.5.3 节）。

回顾，此模型中类 \(i\) 的等待成本函数采用以下形式（参见第 4.1.1 节中的方程 (4.3)）：

```
\( G_i(\lambda) = h_i W_i(\lambda) \)
\( = h_i \left( \frac{1}{\mu_i} + D(\lambda) \right) \) (4.77)
where
\( D(\lambda) = \frac{\sum_{k \in M} \lambda_k \mu_k / \mu_k^2}{1 - \sum_{k \in M} \lambda_k / \mu_k} . \) (4.78)
```

##### 4.5.5.1 个体最优到达率

我们将证明，对于此模型的个体优化问题总是存在一个类支配解。事实上，只要 \(G_i(\lambda)\) 由公式 (4.77) 给出且不依赖于 \(D(\lambda)\) 的特定形式，我们的论证就成立。关键属性是 \(D(\lambda)\) 是类独立的（这是我们假设排队规则为 FIFO 的结果）。

当效用函数采用线性形式 (4.55) 且等待成本函数由 (4.77) 给出时，分配 \(\lambda = (\lambda_i, i \in M)\) 将是个体优化客户的纳什均衡，当且仅当

```
\( r_i \le h_i / \mu_i + h_i D(\lambda) + \delta_i \)
\( r_i = h_i / \mu_i + h_i D(\lambda) + \delta_i \ , \text{if } \lambda_i > 0 \ , \)
```

因此，为了在两个类（例如 \(i = 1\) 和 \(i = 2\)）中获得正到达率，我们必须有

```
\( r_1 = h_1 / \mu_1 + h_1 D(\lambda) + \delta_1 \ , \) (4.79)
\( r_2 = h_2 / \mu_2 + h_2 D(\lambda) + \delta_2 \ . \) (4.80)
```

在什么情况下，我们可以期望存在一个到达向量 \(\lambda\)，使得 (4.79) 和 (4.80) 都成立？首先请注意，对于任意满足以下条件的 \(\lambda\)

```
\( h_i D(\lambda) \le r_i - h_i / \mu_i \ , \ i = 1, 2 \ , \)
```

如果我们可以自由选择费用 \(\delta_1\) 和 \(\delta_2\)，并且允许它们是类依赖的，那么我们可以选择它们，使得对于该 \(\lambda\) 值，(4.79) 和 (4.80) 都成立。（设置 \(\delta_1 = r_1 - h_1 / \mu_1 - h_1 D(\lambda)\) 和 \(\delta_2 = r_2 - h_2 / \mu_2 - h_2 D(\lambda)\)。）

另一方面，如果 \(\delta_1\) 和 \(\delta_2\) 已给出，为了使 (4.56) 和 (4.57) 都成立，我们必须能够找到一个 \(\lambda\) 值，使得

```
\( D(\lambda) = (r_1 - h_1 / \mu_1 - \delta_1) / h_1 \ , \)
\( D(\lambda) = (r_2 - h_2 / \mu_2 - \delta_2) / h_2 \ , \)
```



仅在以下情况时才可能发生

$(r_1 - h_1/\mu_1 - \delta_1)/h_1 = (r_2 - h_2/\mu_2 - \delta_2)/h_2 . \quad (4.81)$

由此可见，在个体最优分配中，多于一个类别具有正到达率的情况是一种“罕见事件”，前提是效用函数为线性且通行费已给定（特别是，当两个通行费均为零时）。普遍的情况是存在类别主导：单一类别具有正到达率，而所有其他类别的到达率均为零。事实上，即使 (4.79) 和 (4.80) 都成立，只要存在一个仅有一个正 $\lambda_i$ 的 $\lambda$ 使得 (4.81) 成立，则仍然存在一个类别主导的解。（例如，当 $D(\lambda)$ 由 (4.78) 给出时，这总是成立。）

总结：对于具有类别相关服务率、FIFO 纪律、线性效用函数和线性等待成本函数的 M/GI/1 模型，个体优化问题总是存在一个类别主导的解。主导类别 $i$ 及其关联的到达率向量 $\lambda$ 由以下条件表征：

$D(\lambda) = (r_i - h_i/\mu_i - \delta_i)/h_i$  
$= \min_{k \in M} (r_k - h_k/\mu_k - \delta_k)/h_k$

其中 $\lambda = (0, ..., \lambda_i^*, ..., 0)$，$\lambda_i^*$ 是仅包含类别-$i$ 客户的单类系统的个体最优到达率。（我们将称其为 _i_-系统。）

在我们考虑的 M/GI/1 模型中（其中 $D(\lambda)$ 由 (4.78) 给出），到达率为 $\lambda$ 的 _i_-系统的排队预期等待时间由 Pollaczek-Khintchine 公式给出：

$D_i(\lambda) = \frac{\lambda \beta_i / \mu_i^2}{1 - \lambda / \mu_i} .$

在此情况下，$D(\lambda) = D_i(\lambda_i^*)$，且 $\lambda_i^*$ 是以下方程的唯一解：

$r_i = h_i \left( \frac{1}{\mu_i} + \frac{\lambda 2 \beta_i / \mu_i^2}{2(1 - \lambda / \mu_i)} \right) + \delta_i . \quad (4.82)$

##### 4.5.5.2 社会最优到达率

与以往在社会最优性分析中一样，我们将关注点限制在两类系统中（不失一般性）。对于 $m=2$，社会优化的目标函数为：

$\mathcal{U}(\lambda) = r_1 \lambda_1 - \lambda_1 G_1(\lambda) + r_2 \lambda_2 - \lambda_2 G_2(\lambda)$  
$= r_1 \lambda_1 - \lambda_1 h_1 / \mu_1 - \lambda_1 h_1 D(\lambda) +$  
$r_2 \lambda_2 - \lambda_2 h_2 / \mu_2 - \lambda_2 h_2 D(\lambda) .$

假设在社会最优流量分配下 \(D(\lambda) = w$。因此，社会最优流量分配必须求解以下问题：

```
\(\max_{\{\lambda_1, \lambda_2\}} r_1 \lambda_1 - h_1 \lambda_1 / \mu_1 + r_2 \lambda_2 - h_2 \lambda_2 / \mu_2 - (\lambda_1 h_1 + \lambda_2 h_2) w\)
\(\text{s.t.}\)
\(\frac{\lambda_1 2 \beta_1 / \mu_1^2 + \lambda_2 2 \beta_2 / \mu_2^2}{2(1 - \lambda_1 / \mu_1 - \lambda_2 / \mu_2)} = w\)
\(\lambda_1 \ge 0, \lambda_2 \ge 0 .\)
```

通过将等式两边乘以分式表达式的分母并进行化简，约束可以重写为线性约束，从而得到以下等价优化问题（一个“背包”问题）：

```
\(\max_{\{\lambda_1, \lambda_2\}} (r_1 - h_1 / \mu_1 - h_1 w) \lambda_1 + (r_2 - h_2 / \mu_2 - h_2 w) \lambda_2\)
\(\text{s.t.}\)
\((2 \beta_1 / \mu_1^2 + 2w / \mu_1) \lambda_1 + (2 \beta_2 / \mu_2^2 + 2w / \mu_2) \lambda_2 = 2w\)
\(\lambda_1 \ge 0, \lambda_2 \ge 0 .\)
```

由于目标函数和约束均为线性（回顾 \(w$ 是固定的），解将位于极点，其中 \(\lambda_1$ 或 \(\lambda_2$ 之一等于零。

因此，在社会最优解中，一个类别将占主导地位并具有正流量，而所有其他类别的流量均为零。

## 处理器共享队列纪律

现在假设队列纪律为处理器共享。也就是说，当系统中有 \(n$ 个客户时，每个客户获得服务器处理速率的 \(1/n$。在这种情况下，客户在系统中的预期等待时间与其服务时间成正比，比例常数等于 \((1 - \rho)^{-1}$，其中 \(\rho$ 是整体流量强度：

```
\(\rho = \lambda E[S]\)
\(= \sum_{i \in M} \lambda_i / \mu_i .\)
```

因此，类别-\(i$ 客户在系统中的预期等待时间 \(W_i(\lambda)$ 由以下公式给出：

```
\(W_i(\lambda) = \frac{1 / \mu_i}{1 - \sum_{i \in M} \lambda_i / \mu_i}\)
```

社会优化的目标函数现在采用以下形式：

```
\(\mathcal{U}(\lambda) = \sum_{i \in M} U_i(\lambda_i) - \sum_{i \in M} \lambda_i G_i(\lambda)\)
\(= \sum_{i \in M} U_i(\lambda_i) - \sum_{i \in M} \frac{\lambda_i h_i / \mu_i}{1 - \sum_{i \in M} \lambda_i / \mu_i}\)
```

现在令 \(\rho_i := \lambda_i / \mu_i$，即类别 \(i$ 的流量强度。将上述 \(\mathcal{U}(\lambda)$ 表达式代入，我们得到

\(\mathcal{U}(\lambda) = \sum_{i \in M} \tilde{U}_i(\rho_i) - \sum_{i \in M} \frac{\rho_i h_i}{1 - \sum_{i \in M} \rho_i},\)

其中 \(\tilde{U}_i(\rho_i) := U_i(\rho_i \mu_i)$。请注意，将 \(\mathcal{U}(\cdot)$ 视为 \((\rho_1, \dots, \rho_n)$ 的函数时，它与等待时间仅取决于总流量 \(\lambda = \sum_{i \in M} \lambda_i$ 的模型中的目标函数（视为 \((\lambda_i, i \in M)$ 的函数）采用完全相同的形式。因此，我们可以应用第 4.4 节的分析，将 \(\lambda_i$ 替换为 \(\rho_i$ 以获得类似结果。特别是，当每个类别 \(i$ 的修正效用函数在 \(\rho_i$ 中为线性时，

\(\tilde{U}_i(\rho_i) = \alpha_i \rho_i,\tag{4.83}\)

假设如此，我们观察到的相同极端形式的类别主导也将出现。请注意，(4.83) 成立当且仅当

\(U_i(\lambda) = (\alpha_i / \mu_i) \lambda_i .\)

#### 4.5.6 寻找最优单类分配

一旦知道类别主导成立，下一步就是找出确定在每个最优性标准下哪个类别占主导地位的条件。我们将看到，社会最优性下的主导顺序可能与个体最优性下的不同。而且，差异可能是极端的：社会（和设施）最优性下的主导顺序可能是个体最优性下顺序的逆序。

在本节中，我们假设不收取通行费：所有 \(i \in M$ 的 \(\delta_i = 0$。

我们将使用 \(M/GI/1$ 排队的一个特例（具有 \(FIFO$ 队列纪律、线性等待成本和类别相关服务时间）来说明这些观点。在这种情况下（参见第 4.5.5 节中的方程 (4.77) 和 (4.78)），类别-\(i$ 客户的等待成本由以下公式给出：

\(G_i(\lambda) = h_i W_i(\lambda) = h_i \left( \frac{1}{\mu_i} + D(\lambda) \right) = h_i \left( \frac{1}{\mu_i} + \frac{\sum_{k \in M} \lambda_k b_k / \mu_k^2}{1 - \sum_{k \in M} \lambda_k / \mu_k} \right) .\)

在第 4.5.5 节中，我们表明在这个系统中，个体和社会优化都存在类别主导。

我们将考虑一种特例，即类别 \(k$ 的服务时间呈指数分布，第一阶和第二阶矩分别为 \(1/\mu_k$ 和 \(2/\mu_k^2$；也就是说，\(\beta_k = 1, k \in M$。在这种情况下，无条件服务时间具有超指数分布，第一阶和第二阶矩分别为

```
\(\mathbb{E}[\boldsymbol{S}] = \sum_{k \in M} \frac{\lambda_k}{\mu_k},\)
\(\mathbb{E}[\boldsymbol{S}^2] = \sum_{k \in M} \frac{2\lambda_k}{\mu_k^2},\)
```

分别。

当类别 \(i$ 占主导地位且到达率为 \(\lambda$ 时，系统作为一个单类 \(M/M/1$ 排队运行，到达率为 \(\lambda$，服务率为 \(\mu_i$（即 _i_-系统）。令 \(\mathcal{U}_i(\lambda)$ 表示该系统的净效用函数。则

```
\(\mathcal{U}_i(\lambda) = r_i \lambda - \frac{h_i \lambda}{\mu_i - \lambda}.\)
```

请回顾，在个体和社会优化下，类别 \(i$ 具有正到达率当且仅当 \(r_i > h_i / \mu$，或者等价地，

\(\frac{r_i}{h_i} > \frac{1}{\mu_i} \quad (4.84)\)

因此，不失一般性，我们假设 (4.84) 对所有 \(i \in M$ 都成立。

类别 \(i$ 的个体最优单类分配为

```
\(\chi_i^i = \mu_i - \frac{h_i}{r_i}.\)
```

对于零通行费的情况，根据第 4.5.5 节的结果，在个体最优性下类别 \(i$ 占主导地位于类别 \(k$ 当且仅当

\(\frac{r_i}{h_i} - 1/\mu_i \ge \frac{r_k}{h_k} - 1/\mu_k \quad (4.85)\)

现在考虑社会最优性下的单类分配。这是通过比较各种单类分配下的社会优化目标函数值来找到的。类别 \(i$ 的社会最优单类分配为

```
\(\lambda_i^* = \mu_i - \sqrt{\frac{\mu_i h_i}{r_i}}.\)
```

将 \(\lambda = \lambda_i^*$ 代入上述 \(\mathcal{U}_i(\lambda)$ 表达式，得到

```
\(\begin{aligned}
\mathcal{U}_i(\lambda_i^*) &= r_i \mu_i - \sqrt{\mu_i h_i r_i} - \frac{h_i \left( \mu_i - \sqrt{\frac{\mu_i h_i}{r_i}} \right)}{\sqrt{\frac{\mu_i h_i}{r_i}}} \\
&= r_i \mu_i - 2 \sqrt{\mu_i h_i r_i} + h_i \\
&= \mu_i \left( r_i - 2 \sqrt{\frac{h_i r_i}{\mu_i}} + \frac{h_i}{\mu_i} \right) \\
&= \left( \sqrt{\mu_i r_i} - \sqrt{h_i} \right)^2 .
\end{aligned}$
```




我们看到，在社会最优性下，类 $i$ 支配类 $k$ 当且仅当

\(\sqrt{\mu_i r_i} - \sqrt{h_i} > \sqrt{\mu_k r_k} - \sqrt{h_k}.\) (4.86)

将其与个体最优性的支配准则 (4.85) 进行比较。*当然* 地，可能存在这样的情况：在个体优化下类 $i$ 支配类 $k$，但在社会优化下情况正好相反。

为具体说明这一现象，让我们考虑服务速率相等的特殊情况：$\mu_i = \mu$ 对所有 $i \in M$ 成立。类 $i$ 的个体最优单类分配现在为

\(\lambda_i^e = \mu - \frac{h_i}{r_i}.\)

在个体最优性下，类 $i$ 支配类 $k$ 当且仅当

\(\frac{r_i}{h_i} \ge \frac{r_k}{h_k}.\) (4.87)

请注意，这当且仅当 $\lambda_i^e \ge \lambda_k^e$ 时成立。也就是说，在个体最优性下，个体最优到达速率最大的类支配该设施。

现在考虑社会最优性下的单类分配。类 $i$ 的社会最优单类分配现在为

\(\lambda_i^* = \mu - \sqrt{\frac{\mu h_i}{r_i}}.\)

将 $\lambda = \lambda_i^*$ 代入上述 $\mathcal{U}_i(\lambda)$ 表达式中，得到

\(\mathcal{U}_i(\lambda) = \mu \left( \sqrt{r_i} - \sqrt{\frac{h_i}{\mu}} \right)^2 .\)

为记号方便，令 $\alpha_i := \sqrt{r_i}, \beta_i := \sqrt{h_i/\mu}$。我们看到，在社会最优性下，类 $i$ 支配类 $k$ 当且仅当

\(\alpha_i - \beta_i > \alpha_k - \beta_k .\) (4.88)

将其与个体最优性的支配准则 (4.87) 进行比较，后者可改写为

\(\frac{\alpha_i}{\beta_i} > \frac{\alpha_k}{\beta_k} .\) (4.89)

从这些结果可以清楚地看出，可能存在这样的情况：在个体优化下类 $i$ 可能支配类 $k$，但在社会优化下类 $k$ 支配类 $i$。图 4.1 图形地说明了这种情况如何发生。

**备注 3** 本节的结果也适用于采用处理器共享服务规则的 $M/GI/1$ 排队系统，因为该系统的预期稳态等待时间公式与采用先进先出规则的 $M/M/1$ 排队系统的公式一致。

![](img/704c4163085b3594b6cf3b05535f948a_165_0.png)

图 4.1 个体和社会优化的类支配区域

### 4.6 不同效用函数的示例

我们现在回到一般（凹、非递减）类效用函数的情况，以通过示例探讨类效用函数的线性或非线性对我们模型经济特性的影响。我们关注社会最优性，因为（如我们所见）社会优化的目标函数可能不是共同凹的，因此可能存在多个局部最优解，这是因为目标函数中的等待成分不是共同凹的。当类效用函数为线性时，目标函数从来不是共同凹的，在 4.5 节中我们表明这会导致类支配。我们还观察到，如果类效用函数是非线性的且“足够”严格凹，那么尽管等待成分不是共同凸的，目标函数仍可能是共同凹的。这一观察是我们在本节中考虑各种非线性、严格凹类效用函数示例的动机。

我们的示例将表明，非线性和线性效用函数都可能出现多个局部最优解以及动态速率控制算法的非全局收敛。我们将使用具有先进先出队列规则的 M/M/1 排队系统、相等服务速率（\(\mu_k = \mu, i \in M\)）和线性等待成本函数作为展示这些特性的载体。和往常一样，我们将注意力限制在 \(m = 2\) 的情况上。不失一般性，我们假设 \(\mu = 1\)。（这相当于选择时间单位。）

**备注 4** 本节的结果也适用于采用处理器共享服务规则的 M/GI/1 排队系统，因为该系统的预期稳态等待时间公式与采用先进先出规则的 M/M/1 排队系统的公式一致。

对于我们考虑的示例，寻找社会最优流量分配的问题形式如下：

max {\(\lambda_1, \lambda_2\)} \(\mathcal{U}(\lambda_1, \lambda_2) = U_1(\lambda_1) - \frac{h_1 \lambda_1}{1 - \lambda_1 - \lambda_2} + U_2(\lambda_2) - \frac{h_2 \lambda_2}{1 - \lambda_1 - \lambda_2}\)
s.t. \(\lambda_1 + \lambda_2 < 1, \lambda_1 \ge 0, \lambda_2 \ge 0.\)

除了线性效用函数外，我们还将考虑经济学文献中研究较多的几种非线性凹效用函数，即：

- 1. 平方根效用函数 - \(U_i(\lambda_i) = r_i \lambda_i + s_i \sqrt{\lambda_i}\)，其中 \(r_i \ge 0, s_i \ge 0, i = 1, 2;\)
- 2. 对数效用函数 - \(U_i(\lambda_i) = r_i \log(1 + \alpha_i \lambda_i)\)，其中 \(\alpha_i > 0, i = 1, 2;\)
- 3. 二次效用函数 - \(U_i(\lambda_i) = r_i \lambda_i - s_i \lambda_i^2\)，其中 \(r_i \ge 0, s_i \ge 0, i = 1, 2.\)

我们给出如下示例：

- 1. \(\mathcal{U}\) 非凹，且 \(KKT\) 条件存在单一内部解，该解为鞍点，并被两个单类最优解所支配，如线性情况所示；
- 2. \(\mathcal{U}\) 非凹，但单类最优解之一是 \(KKT\) 条件的唯一解；
- 3. \(\mathcal{U}\) 凹，且 \(KKT\) 条件存在唯一解，该解是 \(\mathcal{U}\) 的内部全局最大值。

#### 4.6.1 线性效用函数

假设 \(U_i(\lambda_i) = r_i \lambda_i\)，其中 \(r_i \ge 0, i = 1, 2\)。根据 4.5.3 节的分析，我们知道在这种情况下目标函数 \(\mathcal{U}(\lambda_1, \lambda_2)\) 从来不是共同凹的。此外，我们已经表明（参见 4.5 节），如果 \((\lambda_1, \lambda_2)\) 是 \(KKT\) 条件的内部点解，则 \(\mathcal{U}(\lambda_1, \lambda_2) \le \mathcal{U}(\lambda_1^*, 0)\) 且 \(\mathcal{U}(\lambda_1, \lambda_2) \le \mathcal{U}(0, \lambda_2^*)\)，其中 \(\lambda_i^*\) 是当仅用户 $i$ 接收正流量时分配给用户 $i$ 的最优流量。也就是说，一阶条件的内部解被两个最优单用户分配所支配。我们现在将证明 \(KKT\) 条件最多有一个内部点解，并且它是目标函数的鞍点。

社会优化问题形式如下：

max {\(\lambda_1, \lambda_2\)} \(r_1 \lambda_1 - \frac{h_1 \lambda_1}{1 - \lambda_1 - \lambda_2} + r_2 \lambda_2 - \frac{h_2 \lambda_2}{1 - \lambda_1 - \lambda_2}\)
s.t. \(\lambda_1 + \lambda_2 < 1\)
\(\lambda_1 \ge 0, \lambda_2 \ge 0.\)

令 \( a := r_1/h_1, 2\beta := r_2/h_2, c := h_1/h_2 \)。则上述问题的等价形式为

\(\max_{(\lambda_1, \lambda_2)} c \left( a\lambda_1 - \frac{\lambda_1}{1-\lambda_1-\lambda_2} \right) + 2\beta\lambda_2 - \frac{\lambda_2}{1-\lambda_1-\lambda_2} \quad (4.90)\)
s.t. \(\lambda_1 + \lambda_2 < 1\)
\(\lambda_1 \ge 0, \lambda_2 \ge 0.\)

一阶条件的唯一解由以下公式给出：

\(\bar{\lambda}_1 = \frac{b(c-1)}{(ca-b)^2} - \frac{1}{c-1};\)
\(\bar{\lambda}_2 = \frac{c}{c-1} - \frac{ca(c-1)}{(ca-b)^2}.\)

可以证明，如果参数满足以下条件，则点 \((\bar{\lambda}_1, \bar{\lambda}_2)\) 是内部点（\(\bar{\lambda}_1 > 0, \bar{\lambda}_2 > 0, \bar{\lambda}_1 + \bar{\lambda}_2 < 1\)）：

- - \( b > a > 1 \);
- - \( c > \frac{b-1}{a-1} \);
- - \( a < \frac{(ca-b)^2}{(c-1)^2} < b \).

作为满足这些条件的示例，取 \( a=4, b=9 \) 和 \( c=4 \)。在这种情况下，一阶条件的解为

\(\bar{\lambda}_1 = 0.218; \bar{\lambda}_2 = 0.354.\)

最优单用户流量分配为 \(\lambda_1^* = 0.500\) 和 \(\lambda_2^* = 0.667\)。这三个流量分配的目标函数值为：

\(\mathcal{U}(\bar{\lambda}_1, \bar{\lambda}_2) = 3.81;\)
\(\mathcal{U}(\lambda_1^*, 0) = 4.00;\)
\(\mathcal{U}(0, \lambda_2^*) = 4.00.\)

因此，我们对 4.5 节推导的一般结果有了一个说明：内部点均衡流量分配被两个最优单用户分配所支配。动态算法的轨迹将收敛到 \((\lambda_1^*, 0)\) 或 \((0, \lambda_2^*)$，具体取决于起始点。

对于刚才给出的示例，其中 \( r_1=16, r_2=9, h_1=4, h_2=1 \)，图 4.2 和图 4.3 分别展示了响应面 \(\mathcal{U}(\lambda_1, \lambda_2)\) 的等高线图和图形。

图 4.4 展示了另一个线性效用函数示例的响应面图。在这个示例中，类 2 的单位流量价值（\( r_2=12 \)) 远低于类 1（\( r_1=64 \)），但对延迟完全不敏感（\( h_2=0 \)），而类 1 具有正的延迟敏感性（\( h_1=9 \)）。请注意，两个局部最大值对应的目标函数值存在显著差异：\(\mathcal{U}(\bar{\lambda}_1, 0) = 25, \mathcal{U}(0, \lambda_2^*) = 12\)。而且，



![](img/704c4163085b3594b6cf3b05535f948a_168_0.png)

图 4.2 线性效用函数：U(λ1, λ2) = 16λ1 - 4λ1/(1 - λ1 - λ2) + 9λ2 - λ2/(1 - λ1 - λ2)

![](img/704c4163085b3594b6cf3b05535f948a_168_1.png)

图 4.3 线性效用函数：U(λ1, λ2) = 16λ1 - 4λ1/(1 - λ1 - λ2) + 9λ2 - λ2/(1 - λ1 - λ2)

如果起点接近 (0, λ2*)，动态算法将收敛到 (0, λ2*)，损失超过在全局最大值 (λ1*, 0) 处可获得的潜在效用的 50%。

作为本例的全局应用，考虑一个包含两类流量的通信网络：实时高价值音频/视频流量必须快速传送（类 1）以及文件传输，其内在价值显著较低但紧迫性可忽略（类 2）。我们的结果表明，如果系统以类 2 流量为主，那么它将在这种状态下变成“被困”：实时流量永远无法立足，尽管如果实时流量为主，整个系统（在总效用方面）将会“处境更好”。关于非线性效用的类似示例见下一节。

#### 4.6.2 平方根效用函数

> (注：本节示例的图表可参见本章末尾的 4.9 节。)

现在假设 \(U_i(\lambda_i) = r_i\lambda_i + s_i\sqrt{\lambda_i}\)，其中 \(r_i \ge 0, s_i \ge 0, i = 1, 2\)。当 \(s_i > 0\) 时，\(U_i(\lambda_i)\) 是严格凹函数，且 \(U'_i(0) = +\infty\)。但即使在这些条件下，动态算法也可能存在多个局部最大值和非全局收敛。在图 4.7 所示的示例中，用户 2 对其流量的重视程度再次低于用户 1（\(r_2 = 15, s_2 = 0\) 对 \(r_1 = 64, s_1 = 8\)），但对延迟不敏感（\(h_2 = 0\)），而用户 1 具有正的延迟敏感性（\(h_1 = 9\)）。与之前线性效用函数的示例一样，我们看到 \(\mathcal{U}(\lambda_1^*, \lambda_2^*)\) 显著大于 \(\mathcal{U}(0, \lambda_2^*)\)，但如果起点接近 \((0, \lambda_2^*)\)，动态算法将收敛到 \((0, \lambda_2^*)\) 而不是全局最大值 \((\lambda_1^*, \lambda_2^*)\)。

图 4.8 提供了一个相反情况的示例：\(\mathcal{U}(0, \lambda_2^*)\) 显著大于 \(\mathcal{U}(\lambda_1^*, 0)\)。在图 4.9 所示的示例中，两个值更加接近，但目标函数 \(\mathcal{U}\) 仍然是非凹的，最优性条件存在一个鞍点内部解。最后，图 4.10 说明了一个目标函数共同凹的示例，最优性条件的一个内部解是唯一的全局最大值。

#### 4.6.3 对数效用函数

(注：本节示例的图表可参见本章末尾的 4.9 节。)

现在假设 \(U_i(\lambda_i) = r_i \log(1 + \lambda_i)\)，其中 \(r_i > 0, i = 1, 2\)。图 4.11 和 4.12 说明了 \(\mathcal{U}\) 为非凹且最优性条件存在鞍点内部解的示例。在图 4.13 所示的示例中，\(\mathcal{U}\) 仍然是非凹的，但最优性条件存在唯一解，即 \((0, \lambda_2^*)\)，这是全局最大值。最后，图 4.14 说明了一个目标函数共同凹的示例，最优性条件的一个内部解是唯一的全局最大值。

#### 4.6.4 二次效用函数

(注：本节示例的图表可参见本章末尾的 4.9 节。)

假设 \(U_i(\lambda_i) = r_i \lambda_i - s_i \lambda_i^2\)，其中 \(r_i \ge 0, s_i \ge 0, i = 1, 2\)。图 4.15 说明了一个 \(\mathcal{U}\) 为非凹的示例，最优性方程的一个内部解是鞍点，且在 \((\lambda_1^*, 0)\) 和 \((0, \lambda_2^*)\) 处有两个局部最大值。

### 4.7 带优先级的多类队列

在本节中，我们继续研究多类模型，但现在各类别按照（严格）优先级规则服务，而不是按 FIFO 顺序。同样，必须为多个类别的客户选择到达率，这些类别可能对服务赋予不同的价值，并对延迟具有不同的敏感性。然而，现在等待时间（无论是在队列中还是在系统中）取决于类别（以及生效的优先级规则）。

和往常一样，我们的起点是 4.2 节中引入的一般模型。共有 \(m\) 类客户，标记为 \(i = 1, 2, ..., m\)。类 \(i\) 每单位时间获得总效用 \(U_i(\lambda_i)\)，其中 \(\lambda_i\) 是类 \(i\) 的到达率，是一个决策变量，从可行集 \(A_i = [0, \infty)\) 中选择。我们假设 \(U_i(\lambda_i)\) 在 \(\lambda_i \ge 0\) 时是非递减、可微且凹的。类 \(i\) 客户的平均等待成本是 \(G_i(\lambda)\)，其中 \(\lambda = (\lambda_i, i \in M)\)。类 \(i\) 每单位时间产生的平均等待成本是 \(H_i(\lambda) = \lambda_i G_i(\lambda)\)。此外，每个被接纳进入系统的类 \(i\) 客户需支付入场费或过路费 \(\delta_i\)。

决策可以由单个客户（个体最优）、由代表整个类别的代理（类最优），或由系统运营商做出，系统运营商可能有兴趣最大化利润（设施最优）或最大化所有客户的总净效用（社会最优）。

在本节中，我们将关注这样一种情况：在每个类别中，一个作业的等待成本是该类别作业平均等待时间的线性函数。即，

$G_i(\lambda) = h_i W_i(\lambda) , \quad i \in M ,$

其中 \(W_i(\lambda)\) 是类 \(i\) 客户在系统中的平均等待时间。因此，类 \(i\) 每单位时间的净效用为

\(U_i(\lambda_i) = h_i \lambda_i W_i(\lambda) . \quad (4.91)\)

\(W_i(\lambda)\) 的精确形式取决于模型的随机假设和队列规则（例如，非抢占式或抢占恢复式）。

我们将关注一个处于稳态的 \(M/GI/1\) 模型，其中类 1 具有最高优先级，类 2 具有次高优先级，依此类推。我们在 4.1.1 节中介绍了该模型。类 \(i\) 客户的服务时间的第一阶和第二阶矩分别为 \(1/\mu_i\) 和 \(2\beta_i/\mu_i^2\)。

在非抢占式规则的情况下，我们有（参见 (4.8)）

\(W_i(\lambda) = \frac{\sum_{k=1}^m \lambda_k \beta_k / \mu_k^2}{(1 - \sum_{k=1}^{i-1} \lambda_k / \mu_k)(1 - \sum_{k=1}^i \lambda_k / \mu_k)} + \frac{1}{\mu_i} , \quad (4.92)\)

需满足稳态稳定性条件，

\(\sum_{k=1}^i \lambda_k / \mu_k < 1 . \quad (4.93)\)

当该条件不成立时，\(W_i(\lambda) = \infty\)。

在抢占恢复式规则的情况下，我们有（参见 (4.11)）

\(W_i(\lambda) = \frac{\sum_{k=1}^i \lambda_k \beta_k / \mu_k^2}{(1 - \sum_{k=1}^{i-1} \lambda_k / \mu_k)(1 - \sum_{k=1}^i \lambda_k / \mu_k)} + \frac{1/\mu_i}{1 - \sum_{k=1}^{i-1} \lambda_k / \mu_k} , \quad (4.94)\)

当 (4.93) 成立时，若 (4.93) 不成立则 \(W_i(\lambda) = \infty\)。

#### 4.7.1 个体最优到达率

个体最优到达率向量 \(\lambda^*\) 满足的均衡条件采取如下形式：

\(U'_i(\lambda) \le h_i (W_i(\lambda) + \delta_i) \quad (4.95)\)
\(U'_i(\lambda) = h_i (W_i(\lambda) + \delta_i) , \quad \text{if } \lambda_i > 0 \quad (4.96)\)

对所有 \(i \in M\) 成立。这里 \(W_i(\lambda)\) 在非抢占式队列规则下由 (4.92) 给出，若规则为抢占恢复式则由 (4.94) 给出，前提是稳定性条件 (4.93) 成立，否则 \(W_i(\lambda) = \infty\)。

要证明均衡条件 (4.95) 和 (4.96) 存在唯一解，从而存在唯一的个体最优解，只需证明假设 1 成立。我们将此作为练习留给读者。





**练习 4** 证明对于当前模型，假设 1 成立，适用于非抢占式和抢占-恢复式队列规则。

因此，作为定理 4.1 的推论，我们有以下定理。

**定理 4.8** (4.95)、(4.96) 存在唯一解，因此对于线性等待成本的 M/GI/1 模型，存在唯一的个体最优到达率向量 \(\lambda^*\)，适用于非抢占式和抢占-恢复式队列规则。

#### 4.7.2 类最优到达率

我们现在从每个类别的管理者角度考虑这个问题。类别 \(i\) 的管理者关注于最大化类别 \(i\) 作业每单位时间获得的净收益 \(B_i(\lambda_i)\)。在此情况下，\(B_i(\lambda)\) 由以下给出

\(B_i(\lambda_i) = U_i(\lambda_i) - \lambda_i(h_i(W_i(\lambda) + \delta_i)). \quad (4.97)\)

给定固定的到达率 \(\lambda_k, k \neq i\)，类别 \(i\) 管理者的最优策略因此是选择一个 \(\lambda_i\) 的值，使得

\(\lambda_i = \arg \max_{\{\lambda_i \ge 0\}} B_i(\lambda_1, \dots, \lambda_i, \dots, \lambda_m) \ . \quad (4.98)\)

类优化问题的纳什均衡 \(\lambda^*\) 是一个向量 \(\lambda = (\lambda_1, \dots, \lambda_i, \dots, \lambda_m)\)，它同时对每个 \(i \in M\) 满足 (4.98)。

对于每个 \(i \in M\)，以下 *KKT* 条件是 \(\lambda_i\) 最大化 \(B_i(\lambda)\) 的必要条件，其中 \(k \neq i\) 时 \(\lambda_k\) 固定：

\(U'_i(\lambda_i) \le h_i \left( W_i(\lambda) + \lambda_i \frac{\partial}{\partial \lambda_i} W_i(\lambda) \right) + \delta_i \ ; \quad (4.99)\)

\(U'_i(\lambda_i) = h_i \left( W_i(\lambda) + \lambda_i \frac{\partial}{\partial \lambda_i} W_i(\lambda) \right) + \delta_i \ , \text{if } \lambda_i > 0 \ . \quad (4.100)\)

因此，为了使分配 \(\lambda = (\lambda_i, i \in M)\) 为类最优，(4.99) 和 (4.100) 必须对所有 \(i \in M\) 同时成立。

##### 4.7.2.1 类最优解的存在性与唯一性

要证明 *KKT* 条件 (4.99) 和 (4.100) 存在唯一解，因此存在唯一的类最优解，只需证明假设 3 和 假设 4 成立。我们将此作为练习留给读者。

**练习 5** 证明在这种情况下，对于每组固定的 \(\lambda_k, k \neq i\) 的值，\(G_i(\lambda)\) 在 \(\lambda_i\) 上是凸且非递减的，适用于非抢占式和抢占-恢复式队列规则，并且因此假设 3 成立。

**练习 6** 假设对于所有 \(i \in M\)，当 \(\lambda_i \to \infty\) 时 \(U_i(\lambda_i) \to 0\)。证明假设 4 成立，适用于非抢占式和抢占-恢复式队列规则。（提示：取

\(\hat{A} = \{ \lambda : \lambda_k \ge 0, k \in M ; \sum_{k \in M} \lambda_k / \mu_k \le 1 \} .\)

通过对 \(i = 1, 2, ..., m\) 进行归纳，证明任何可行的 \(\lambda\) 都可以被 \(\lambda' \in \hat{A}\) 替换，使得 \(\sum_{k=1}^i \lambda_k / \mu_k < 1\) 且 \(B_i(\lambda') \le B_i(\lambda)\)。

因此，作为定理 4.2 的推论，我们有以下定理。

**定理 4.9** (4.99) 和 (4.100) 存在唯一解，因此对于线性等待成本的 M/GI/1 模型，存在唯一的类最优分配 \(\lambda^*\)，适用于非抢占式和抢占-恢复式队列规则。

##### 4.7.2.2 抢占-恢复式规则的进一步结果

为简化后续讨论，我们假设对于所有 \(i \in M\)，\(\delta_i = 0\)。（否则，定义一个新的效用函数 \(\tilde{U}_i(\lambda_i) := U_i(\lambda_i) - \lambda_i \delta_i\)，并使用 \(\tilde{U}_i\) 代替 \(U_i\)。）具有抢占-恢复优先级的 M/GI/1 模型的一个显著特征是，类别 \(i\) 的等待时间仅取决于类别 \(k = 1, 2, ..., i\) 的到达率。因此，可以通过按顺序 \(k = 1, 2, ..., m\) 求解一系列单类优化问题来找到类最优解。

要理解这一点，从类别 1 开始，注意类别 1 的管理者寻求选择 \(\lambda_1\) 以最大化

\(\begin{aligned} B_1(\lambda) &= U_1(\lambda_1) - \lambda_1 h_1 W_1(\lambda) \\ &= U_1(\lambda_1) - \lambda_1 h_1 \left( \frac{\lambda_1 \beta_1 / \mu_1^2}{1 - \lambda_1 / \mu_1} + \frac{1}{\mu_1} \right) , \end{aligned}\)

其中 \(\lambda = (\lambda_i, i \in M)\)，且 \(\lambda_2, ..., \lambda_m\) 固定。但是，从上述表达式可以看出，在这种情况下 \(B_1(\lambda)\) 与 \(\lambda_2, ..., \lambda_m\) 无关，并采用了仅包含类别 1 客户的单类 M/GI/1 队列社会优化问题中的净收益形式。（参见第 2 章。）因此，\(\lambda_1^*\) 是该问题的最优到达率值。

现在，在 \(\lambda_1 = \lambda_1^*\) 时，类别 2 的管理者寻求最大化

\(\begin{aligned} B_2(\lambda) &= U_2(\lambda_2) - \lambda_2 h_2 W_2(\lambda) \\ &= U_2(\lambda_2) - \lambda_2 h_2 \left( \frac{\lambda_1 \beta_1 / \mu_1^2 + \lambda_2 \beta_2 / \mu_2^2}{(1 - \lambda_1 / \mu_1)(1 - \lambda_1 / \mu_1 - \lambda_2 / \mu_2)} + \frac{1/\mu_2}{1 - \lambda_1 / \mu_1} \right) \\ &= U_2(\lambda_2) - \lambda_2 \left( \frac{h_2}{1 - \lambda_1 / \mu_1} \right) \left( \frac{\lambda_1 \beta_1 / \mu_1^2 + \lambda_2 \beta_2 / \mu_2^2}{1 - \lambda_1 / \mu_1 - \lambda_2 / \mu_2} + \frac{1}{\mu_2} \right) , \end{aligned}\)

其中 \(\lambda = (\lambda_1, \lambda_2, ..., \lambda_m)\)，且 \(\lambda_3, ..., \lambda_m\) 固定。这里 \(B_2(\lambda)\) 的表达式与 \(\lambda_3, ..., \lambda_m\) 无关。因此，类别 2 的管理者面临一个单变量优化问题，而不是一系列此类问题，每个固定值集合 \(\lambda_k, k \neq i\) 对应一个问题。

按照这种方式继续，我们看到每个类别 \(i\) 的管理者可以将 \(\lambda_k, k = 1, \dots, i-1\) 的值视为给定，并等于每个相关类别的类最优值，忽略 \(i+1, \dots, m\)，选择 \(\lambda_i\) 以最大化

\(B_i(\lambda) = U_i(\lambda_i) - \lambda_i h_i W_i(\lambda)\)
\(= U_i(\lambda_i) - \lambda_i h_i \left( \frac{\sum_{k=1}^{i-1} \lambda_k \beta_k / \mu_k^2}{(1 - \sum_{k=1}^{i-1} \lambda_k / \mu_k)(1 - \sum_{k=1}^{i} \lambda_k / \mu_k)} + \frac{1/\mu_i}{1 - \sum_{k=1}^{i} \lambda_k / \mu_k} \right),\)

#### 4.7.3 社会最优到达率

通常，类别的社会最优到达率分配 \(\lambda^* = (\lambda_i^*, i \in M)\) 被定义为最大化所有类别总净收益的分配。因此，可以通过求解以下优化问题来找到它：

\(\max_{\{\lambda_i, i \in M\}} U(\lambda) := \sum_{i \in M} U_i(\lambda_i) - \sum_{i \in M} \lambda_i h_i W_i(\lambda)\)
\(\text{s.t.} \quad \lambda_i \ge 0, \quad i \in M.\)

这里，如果稳定性条件 (4.93) 成立，非抢占情况下 \(W_i(\lambda)\) 由 (4.92) 给出，抢占情况下由 (4.94) 给出，否则 \(W_i(\lambda) = \infty\)。

社会最优到达率分配 \(\lambda^* = (\lambda_i^*, i \in M)\) 满足以下 \(KKT\) 条件，这些是上述最大化问题的必要解：

\(U'_i(\lambda_i) \le h_i \left( W_i(\lambda) + \sum_{k \in M} \lambda_k \frac{\partial}{\partial \lambda_i} W_k(\lambda) \right), \quad (4.101)\)

\(U'_i(\lambda_i) = h_i \left( W_i(\lambda) + \sum_{k \in M} \lambda_k \frac{\partial}{\partial \lambda_i} W_k(\lambda) \right), \text{ if } \lambda_i > 0. \quad (4.102)\)

我们的下一个任务是探讨 \(KKT\) 条件何时既是社会最优目标函数全局最大值的充分条件也是必要条件的问题。与 \(FIFO\) 规则模型一样，这里的一个关键问题是社会最优的目标函数 \(U(\lambda)\) 是否在到达率 \(\lambda = (\lambda_i, i \in M)\) 上共同凹。如果是，那么社会最优到达率向量 \(\lambda^* = (\lambda_1^*, \dots, \lambda_m^*)\) 是 \(KKT\) 一阶最优性条件的唯一解。

由于我们假设效用函数 \(U_i(\lambda_i)\) 都是凹的，因此 \(U(\lambda)\) 在 \(\lambda\) 上共同凹的一个充分条件是总等待成本 \(\sum_{i \in M} \lambda_i h_i W_i(\lambda)\) 在 \(\lambda\) 上共同凸。正如我们将看到的，这是否成立取决于优先级规则的具体结构，



特别是，关于排队学科与等待成本和服务速率参数 \(h_i, \mu_i, i \in M\) 之间的关系。

##### 4.7.3.1 在 \(h\)-\(\mu\) 调度规则下社会最优解的存在性与唯一性

在本节中，我们将分析优先级模型的一些特例，并证明，如果所使用的调度规则（优先级顺序）是 \(h\)-\(\mu\) 规则，则总等待成本函数在 \(\lambda\) 上是共同凸的。根据该规则，各类别按 \(h_i \cdot \mu_i\)（即等待成本和服务速率参数的乘积）的递减顺序服务。* 我们考虑的特例是 (1) 具有非抢占式排队学科的 \(M/GI/1\) 模型，以及 (2) 具有抢占恢复式排队学科的 \(M/M/1\) 模型。

通过数值示例，我们还表明，如果使用的调度规则不是 \(h\)-\(\mu\) 规则，则总等待成本函数可能是非凸的。

与其直接证明 \(h\)-\(\mu\) 规则下总等待成本函数的凸性，我们不如利用基于强守恒定律理论的调度问题 *可实现区域* 方法的原理。在本研究问题中，可实现区域是所有可由可接受调度规则（排队学科）实现的等待时间向量 \((W_1, \dots, W_n)\) 的集合。使用这种方法，我们能够考虑社会优化问题的一个松弛版本，其中调度规则和到达率向量 \(\lambda\) 均为决策变量。然后我们同时表明，\(h\)-\(\mu\) 规则对所有 \(\lambda\) 都是最优的，并且相关的总等待成本函数在 \(\lambda\) 上是共同凸的。

##### 4.7.3.2 社会优化问题的松弛

在本节中，我们引入了社会优化问题的一个松弛版本，其中调度规则是除了到达率向量 \(\lambda = (\lambda_i, i \in M)\) 之外的决策变量。令 \(\Phi\) 表示所有可接受调度规则 \(\phi\) 的集合。可接受的调度规则是 *非预知的*、*非空闲的* 和 *再生的*。

定义 如果在时间 \(t \ge 0\) 处理哪个作业的决定仅取决于在 \([0, t]\) 内到达的作业的到达时间和工作量要求，以及可能之前时间 \(t\) 所做的决定，则该调度规则是 *非预知的*。

定义 如果系统中至少有一个作业时服务器始终忙碌，则该调度规则是 *非空闲的*。

定义 如果关于接下来处理哪个作业的决定不使用任何先前忙碌周期的信息，并且在给定当前忙碌周期内先前到达时刻、工作量要求和决定的相同信息的情况下，与第一个忙碌周期中将做出的决定一致，则调度规则 \(\phi\) 是 *再生的*。

可接受调度规则可能还有其他限制（例如，抢占式或非抢占式），具体取决于问题背景。

暂且考虑一个任意固定的到达率向量 \(\lambda = (\lambda_1, \dots, \lambda_m)\)。令 \(W_i = W_i(\lambda), i \in M\)。当然，\(W_i\) 取决于调度规则 \(\phi \in \Phi\)，在适当的时候我们将写作 \(W_i^\phi\)（或 \(W_i^\phi(\lambda)\)）以强调这种依赖关系。

假设我们可以证明等待时间 \((W_1^\phi, \dots, W_m^\phi), \phi \in \Phi\)，满足约束，

\[
\sum_{i \in M} \rho_i W_i = \alpha_M \quad (4.103)
\]

\[
\sum_{i \in S} \rho_i W_i \ge \alpha_S, S \subset M, \quad (4.104)
\]

其中 \(\rho_i := \lambda_i / \mu_i, i \in M\)，而 \(\alpha_S, S \subseteq M\) 是给定常数。此外，对于每个子集 \(S \subset M\)，假设下界 \(\alpha_S\) 由任何调度规则 \(\phi \in \Phi_S\) 达到，其中 \(\Phi_S\) 是所有对类 \(i \in S\) 相对于类 \(i \notin S\) 给予严格优先权的调度规则的集合。即，

\[
\sum_{i \in S} \rho_i W_i^\phi = \alpha_S, \text{for all } \phi \in \Phi_S, S \subset M. \quad (4.105)
\]

（目前我们将给出满足这些条件的两个示例：具有非抢占式排队学科的 \(M/GI/1\) 模型，以及具有抢占恢复式排队学科的 \(M/M/1\) 模型。）

在这些条件下，研究系统被认为满足 *强守恒定律*（参见附录 A 的第 A.1 节）。满足 (4.103) 和 (4.104) 的所有等待时间向量 \((W_1, \dots, W_m)\) 的集合称为本研究问题的 *可实现区域*。由此可见，定理 A.1 成立，其中 \(x_i = \rho_i W_i, i \in S\)。令 \(c_i = h_i \mu_i\) 并在定理 A.1 中代入 \(c_i\) 和 \(x_i\)，则得到以下推论。

### 推论 4.10

对于固定的到达率向量 \(\lambda\)，假设等待时间向量 \((W_1^\phi(\lambda), \dots, W_m^\phi(\lambda)), \phi \in \Phi\)，满足强守恒定律。那么，单位时间的总等待成本，

\[
\sum_{i \in M} \lambda_i h_i W_i^\phi(\lambda),
\]

在所有调度规则 \(\phi \in \Phi\) 中由 \(h\)-\(\mu\) 规则最小化：即给予类别按 \(h_i \mu_i\) 递减顺序严格优先权的排队学科。也就是说，类别按以下顺序排列，

\[
h_1 \mu_1 \ge h_2 \mu_2 \ge \dots \ge h_m \mu_m.
\]

现在让我们回到原始问题，其中到达率向量 \(\lambda\) 是决策变量，并使用固定的排队学科 \(\phi \in \Phi\)。假设所使用的排队学科 \(\phi\) 是 \(h\)-\(\mu\) 规则。那么，如果对于每个 \(\lambda \in A\) 强守恒定律成立，根据上述结果，单位时间的总等待成本，

\[
\sum_{i \in M} \lambda_i h_i W_i^\phi(\lambda),
\]

等于以下优化问题中目标函数的最优值：

\[
\begin{aligned}
\min_{\{W_i\}} \quad & \sum_{i \in M} \lambda_i h_i W_i \\
\text{s.t.} \quad & \sum_{i \in M} \rho_i W_i = \alpha_M(\lambda) \\
& \sum_{i \in S} \rho_i W_i \ge \alpha_S(\lambda), \quad S \subset M
\end{aligned}
\]

这里 \(\alpha_S(\lambda) = \alpha_S, S \subseteq M\)。（由于该参数对 \(\lambda\) 的依赖）使用恒等式 \(x_i = \rho_i W_i, i \in M\)，我们可以将此优化问题写成等价形式为

\[
\begin{aligned}
\min_{\{x_i\}} \quad & \sum_{i \in M} (h_i \mu_i) x_i \\
\text{s.t.} \quad & \sum_{i \in S} x_i \ge \alpha_S(\lambda), \quad S \subseteq M
\end{aligned}
\]

（请注意，我们将 \(S = M\) 的等式约束替换为不等式。这种进一步的松弛不会损失最优性，因为目标函数和约束中的所有系数均非负，并且我们是在最小化。）

因此，要证明 \(\sum_{i \in M} \lambda_i h_i W_i^\phi(\lambda)\) 是 \(\lambda\) 的共同凸函数，只需证明上述线性规划（LP）问题中目标函数的最优值是参数 \(\lambda\) 的共同凸函数。我们在以下引理中建立这一结果，条件是对于每个子集 \(S \subseteq M\)，\(\alpha_S(\lambda)\) 在 \(\lambda\) 中是凸的。

首先，一些记号。令 \(x = (x_1, \dots, x_m)\)，并且对于每个 \(\lambda \in A = \prod_{i \in M} A_i\)，令 \(x^*(\lambda) = (x_1^*(\lambda), \dots, x_m^*(\lambda))\) 表示在上述 LP 中达到最小值的 \(x\) 的一个值。令 \(f(\lambda) := \sum_{i \in M} (h_i \mu_i) x_i^*(\lambda)\)。也就是说，\(f(\lambda)\) 是目标函数的最小值，表示为到达率向量 \(\lambda\) 的函数。

### 引理 4.11

假设对于所有 \(S \subseteq M\)，\(\alpha_S(\lambda)\) 在 \(\lambda\) 中是凸的。那么 \(f(\lambda)\) 是 \(\lambda \in A\) 的共同凸函数。

证明。令 \(\lambda^1 \in A, \lambda^2 \in A\)，并令 \(0 < \nu < 1\)。首先，我们表明点 \(x = \nu x^*(\lambda^1) + (1 - \nu) x^*(\lambda^2)\) 是可行的，即当 \(\lambda = \nu \lambda^1 + (1 - \nu) \lambda^2\) 时，它满足 LP 的约束。由于 \(x^*(\lambda^k)\) 是 \(\lambda = \lambda^k\) 时 LP 的最优解，



我们有
$$ \sum_{i \in S} x_i^\dagger(\lambda^k) \ge \alpha_S(\lambda^k), S \subseteq M, $$
其中 \( k=1,2 \)。因此，对于所有 \( S \subseteq M \)，
$$ \sum_{i \in M} (\nu x_i^\dagger(\lambda^1) + (1-\nu)x_i^\dagger(\lambda^2)) = \nu \sum_{i \in M} x_i^\dagger(\lambda^1) + (1-\nu) \sum_{i \in M} x_i^\dagger(\lambda^2) \\ \ge \nu \alpha_S(\lambda^1) + (1-\nu)\alpha_S(\lambda^2) \\ \ge \alpha_S(\nu \lambda^1 + (1-\nu)\lambda^2), $$
其中最后一个不等式源于 \( \alpha_S(\lambda) \) 的凸性。现在，既然已确立点 \( \boldsymbol{x} = \nu \boldsymbol{x}^\dagger(\lambda^1) + (1-\nu)\boldsymbol{x}^\dagger(\lambda^2) \) 的可行性，我们可以断言
$$ f(\nu \lambda^1 + (1-\nu)\lambda^2) = \sum_{i \in M} (h_i \mu_i) x_i^\dagger(\nu \lambda^1 + (1-\nu)\lambda^2) \\ \le \sum_{i \in M} (h_i \mu_i) (\nu x_i^\dagger(\lambda^1) + (1-\nu)x_i^\dagger(\lambda^2)) \\ = \nu \sum_{i \in M} (h_i \mu_i) x_i^\dagger(\lambda^1) + (1-\nu) \sum_{i \in M} (h_i \mu_i) x_i^\dagger(\lambda^2) \\ = \nu f(\lambda^1) + (1-\nu) f(\lambda^2). $$
因此 \( f(\lambda) \) 在 \( \lambda \) 中是凸的。

上述结果在以下定理中总结。

### 定理 4.12 设 \( \Phi \) 为可接受调度规则的集合。假设

- 对于所有 \( \phi \in \Phi \)，等待时间向量 \( (W_1^\phi(\boldsymbol{\lambda}), \dots, W_m^\phi(\boldsymbol{\lambda})) \) 对每个 \( \boldsymbol{\lambda} \in A \) 满足强守恒定律 (4.103)、(4.104)，且
- \( \alpha_S(\lambda) \) 在 \( \lambda \in A \) 中是凸的，对于所有 \( S \subseteq M \)。

现在令 \( \phi \in \Phi \) 表示 h-\(\mu\) 规则。那么总等待成本函数，
$$ \sum_{i \in M} \lambda_i h_i W_i^\phi(\boldsymbol{\lambda}), $$
在 \( \boldsymbol{\lambda} \in A \) 中是共同凸的，因此社会优化问题的目标函数，
$$ \mathcal{U}(\boldsymbol{\lambda}) = \sum_{i \in M} U_i(\lambda_i) - \sum_{i \in M} \lambda_i h_i W_i^\phi(\boldsymbol{\lambda}), $$
在 \( \boldsymbol{\lambda} \in A \) 中是共同凹的。在此情况下，KKT 条件 (4.101)、(4.102) 具有唯一解，即社会最优到达率向量 \( \boldsymbol{\lambda}^* = (\lambda_1^*, \dots, \lambda_m^*) \)。

##### 4.7.3.3 应用：具有非抢先优先级规则的 M/GI/1 模型

考虑一个具有严格非抢先优先级规则的多类 M/GI/1 排队系统，其中优先级顺序按照 h-\(\mu\) 规则。设 \( \Phi_m \) 表示所有非预见性、非空闲、再生调度规则的集合，这些规则在每个类内是非抢先的且服务时间独立的。附录 A 第 A.3.2 节表明，对于所有 \(\phi \in \Phi_m\)，向量 \((W_1, ..., W_m)\) 满足强守恒定律，其中

\(W_i = \mathbf{E}[W_i]\)

类 \(i\) (\(i \in M\)) 在系统中的预期稳态等待时间。因此，根据推论 4.10，h-\(\mu\) 规则最小化了单位时间的总等待成本，

\(\sum_{i \in M} \lambda_i h_i W_i^\phi(\lambda),\)

对于所有 \(\phi \in \Phi_m\) 和所有到达率向量 \(\lambda\)。

在此情况下，我们有

\(\alpha_S = \left( \frac{\sum_{i \in S} \rho_i}{1 - \sum_{i \in S} \rho_i} \right) \sum_{i \in M} \frac{\rho_i \beta_i}{\mu_i} + \sum_{i \in S} \frac{\rho_i}{\mu_i}, S \subseteq M .\) (4.106)

为了应用定理 4.12，我们必须验证 \(\alpha_S\) 对所有 \(S \subseteq M\) 在 \(\lambda\) 中是共同凸的。可以轻松验证，尽管 \(\alpha_M\) 在 \(\lambda\) 中是共同凸的，但 \(\alpha_S\) 对任何 \(S \subset M\) 都不是共同凸的。

##### 4.7.3.4 应用：具有抢先恢复规则和指数工作要求的 M/GI/1 模型

考虑一个具有严格抢先恢复优先级规则的多类 M/GI/1 排队系统，其中优先级顺序按照 \(h\)-\(\mu\) 规则。假设每个类的工作要求服从指数分布。设 \(\Phi_m\) 表示所有非预见性、非空闲、再生调度规则的集合，这些规则是抢先恢复的且在每个类内服务时间独立的。附录 A 第 A.4.0.2 节表明，对于所有 \(\phi \in \Phi_m\)，向量 \((W_1, ..., W_m)\) 满足强守恒定律，其中

\(W_i = \mathbf{E}[W_i]\)

类 \(i\) (\(i \in M\)) 在系统中的预期稳态等待时间。因此，根据推论 4.10，h-\(\mu\) 规则最小化了单位时间的总等待成本，

\(\sum_{i \in M} \lambda_i h_i W_i^\phi(\lambda),\)

对于所有 \(\phi \in \Phi_m\) 和所有到达率向量 \(\lambda\)。

在此情况下，我们有

\(\alpha_S = \left( \frac{1}{1 - \sum_{i \in S} \rho_i} \right) \sum_{i \in S} \frac{\rho_i}{\mu_i} S \subseteq M .\) (4.107)

为了应用定理 4.12，我们必须验证 \(\alpha_S\) 对所有 \(S \subseteq M\) 在 \(\lambda\) 中是共同凸的。由于 \((\rho_1, ..., \rho_m)\) 在 \(\lambda\) 中是线性的，只需证明 \(\alpha_S\) 的表达式 (4.107) 在 \((\rho_1, ..., \rho_m)\) 中是共同凸的。对于 \(\mu_i\) 不依赖于 \(i\) 的特殊情况，这很容易完成。因此我们有以下定理。

### 定理 4.13 考虑一个在非抢先 h-\(\mu\) 规则下运行的多类 M/GI/1 排队系统。假设每个类的工作要求服从指数分布，且均值 \(\mu_i^{-1}\) 不依赖于 \(i \in M\)：\(\mu_i = \mu, i \in M\)。那么总等待成本函数，

\(\sum_{i \in M} \lambda_i h_i W_i^\phi(\lambda),\)

在 \(\lambda \in A\) 中是共同凸的，因此社会优化问题的目标函数，

\(\mathcal{U}(\lambda) = \sum_{i \in M} U_i(\lambda_i) - \sum_{i \in M} \lambda_i h_i W_i^\phi(\lambda),\)

在 \(\lambda \in A\) 中是共同凹的。

##### 4.7.3.5 数值示例

我们现在给出几个在优先级规则下运行的多类排队系统的数值示例。我们将专门关注一个具有线性等待成本、抢先恢复规则和指数工作要求的两类 M/GI/1 排队系统。我们假设服务率相等（\(\mu_i = \mu, i \in M\)），因此我们有一个多类 \(M/M/1\) 排队系统。像往常一样，我们将关注 \(m=2\) 的情况。不失一般性，我们假设 \(\mu=1\)。

我们的示例证实了前一节的结果：当使用 h-\(\mu\) 规则时，社会优化的目标函数在 \(\lambda\) 中始终是共同凹的。我们还给出了生效的优先级规则不是 h-\(\mu\) 规则的示例，并表明在这种情况下社会优化的目标函数在 \(\lambda\) 中可能不是共同凹的。

我们将关注线性效用函数的情况。假设 \(U_i(\lambda_i) = r_i \lambda_i\)，其中 \(r_i \ge 0, i = 1, 2\)。

社会优化问题采用以下形式：

$$
\begin{aligned}
\max_{\{\lambda_1, \lambda_2\}} \quad & r_1 \lambda_1 - \frac{h_1 \lambda_1}{1 - \lambda_1} + r_2 \lambda_2 - \frac{h_2 \lambda_2}{(1 - \lambda_1)(1 - \lambda_1 - \lambda_2)} \\
\text{s.t.} \quad & \lambda_1 + \lambda_2 < 1 \\
& \lambda_1 \ge 0, \quad \lambda_2 \ge 0.
\end{aligned}
$$

对于我们的第一个示例，我们将取 \(r_1 = 16, r_2 = 9, h_1 = 4\)，和 \(h_2 = 1\)。图 4.5 显示了响应面 \(\{\mathcal{U}(\lambda_1, \lambda_2), \lambda_1 \ge 0, \lambda_2 \ge 0\}\) 的图形。在此情况下，由于 \(h_1 > h_2\)，h-\(\mu\) 规则生效，图 4.5 证实了我们已从定理 4.13 中知道的内容：目标函数 \(\mathcal{U}(\lambda_1, \lambda_2)\) 在 \(\lambda = (\lambda_1, \lambda_2)\) 中是共同凹的。

将此示例与第 4.6.1 节中介绍的具有相同参数的 \(FIFO\) 示例进行比较。如我们在那里所见（参见图 4.3），在 \(FIFO\) 排队规则下，目标函数 \(\mathcal{U}(\lambda_1, \lambda_2)\) 在 \(\lambda = (\lambda_1, \lambda_2)\) 中不是共同凹的。





![](img/704c4163085b3594b6cf3b05535f948a_181_0.png)

图 4.5 线性效用函数：\(\mathcal{U}(\lambda_1, \lambda_2) = 16\lambda_1 - 4\lambda_1/(1 - \lambda_1) + 9\lambda_2 - \lambda_2/((1 - \lambda_1)(1 - \lambda_1 - \lambda_2))\)

在第二个示例中，我们取 \(r_1 = 4, r_2 = 6, h_1 = .4\)，以及 \(h_2 = 1\)。图 4.6 显示了响应面的图形，\(\{(\mathcal{U}(\lambda_1, \lambda_2), \lambda_1 \ge 0, \lambda_2 \ge 0)\}\)。在此例中，由于 \(h_1 < h_2\)，\(h\)-\(\mu\) 规则不适用，且图 4.5 表明目标函数 \(\{\mathcal{U}(\lambda_1, \lambda_2)\}\) 在 \(\boldsymbol{\lambda} = (\lambda_1, \lambda_2)\) 中不是共同凹的。

![](img/704c4163085b3594b6cf3b05535f948a_181_1.png)

图 4.6 线性效用函数：\(\mathcal{U}(\lambda_1, \lambda_2) = 4\lambda_1 - .4\lambda_1/(1 - \lambda_1) + 6\lambda_2 - \lambda_2/((1 - \lambda_1)(1 - \lambda_1 - \lambda_2))\)

由此可见，若优先级由 h-μ 规则生成，则采用（抢占-恢复）优先级学科会导致共同凹的目标函数（与 FIFO 情况形成对比）。另一方面，若优先级不是由 h-μ 规则生成，则目标函数可能不是共同凹的。

### 4.8 尾注

### 第 4.1.1 节

有关 M/GI/1 排队系统中 FIFO 学科下延迟的公式 (4.1)（即 Pollaczek-Khintchine 公式）、非抢占式优先级排队下延迟的公式 (4.6) 以及抢占-恢复优先级排队下延迟的公式 (4.10) 的推导，请参见 Gross 和 Harris [79]、Kleinrock [113] 或 Heyman 和 Sobel [92]。

### 第 4.2.2.1 节

本节分析基于 Rump 和 Stidham [169, 171]，并采用 Rosen [161] 的方法来建立固定点均衡的存在性和唯一性。该方法依赖于目标函数的凹性和每个类别可行区域的凸性。替代方法使用目标函数的单调性和/或次模性：参见，例如，Tokpik [193]、Yao [199]。

个体最优解和类别最优解的唯一性都在很大程度上取决于模型假设。假设 4 特别关键，因为它确保均衡不会发生在系统容量完全利用的点上。在经典排队模型的背景下，这一假设较为温和。相比之下，道路交通流理论中的模型通常允许充分利用容量。在这种情况下，可能存在多个个体最优均衡和/或多个类别最优均衡。参见，例如，Marcotte 和 Wynter [140]。Sheffi [178] 是道路交通流理论的良好通用参考文献。另请参见 Nagourney [150]，以获得更侧重于均衡和变分不等式的数学处理。

### 第 4.4.3 节

Fridgeirsdottir 和 Akella [68] 在产品组合选择的背景下给出了一个具有非凹目标函数的示例。另请参见 Fridgeirsdottir 和 Chiu [69]，讨论排队模型中等待成本何时是到达率的凸函数。

类别主导现象据称最早由 Balachandran 及其同事在排队理论文献中讨论（参见，例如，Balachandran 和 Schaefer [14]）。

我们模型中的净效用（效用减去等待成本）是 Mackie-Mason 和 Varian [136] 为通信网络模型提出的效用函数的一个特例。[136] 中的分析完全依赖于一个隐含假设，即最优流量分配是一阶最优性条件的内部解。作者没有考虑到该假设可能不成立的事实。事实上，我们的分析表明，在一个重要的模型子类中，该假设从不成立。

### 第 4.5.2 节

本节材料基于 Rump 和 Stidham [169, 171] 以及 Zhang 和 Douligeris [200]。

### 第 4.7.3.4 节

h-μ 规则的最优性是排队理论中历史悠久的民间定理。基于固定优先级稳态 M/M/1 排队系统中预期等待时间的显式解的早期证明见 Cox 和 Smith [45]。Harrison [83]、[82] 将此结果推广到折扣成本的情况。建立索引规则（如 h-μ 规则）最优性的一种特别强大的方法是基于强守恒定律的可实现区域方法（参见本卷附录和 Bertsimas [21] 的综述）。关于调度的最新全面教材，请参见 Pinedo 和 Chao [157]。

Mendelson 和 Whang [144] 考虑 M/M/1 优先级排队系统的最优设计。他们给出了最优价格具有激励兼容性的条件，即特定类别的客户有利于正确声明其类别成员身份。Kim 和 Mannino [110] 将这些结果扩展到 M/GI/1 优先级排队系统。

Argon 和 Ziya [7] 也考虑优先级排队系统的最优设计。在他们的模型中，服务提供商对每个客户的特征了解不完善，这些特征由信号表示。服务提供商使用这些信号为客户确定优先级，目标是最小化等待成本。

### 4.9 FIFO 示例的图表

![](img/704c4163085b3594b6cf3b05535f948a_184_0.png)

图 4.7 平方根效用函数：\(\mathcal{U}(\lambda_1, \lambda_2) = 64\lambda_1 + 8\sqrt{\lambda_1} - 9\lambda_1 / (1 - \lambda_1 - \lambda_2) + 15\lambda_2\)

![](img/704c4163085b3594b6cf3b05535f948a_184_1.png)

图 4.8 平方根效用函数：\(\mathcal{U}(\lambda_1, \lambda_2) = 24\lambda_1 + 8\sqrt{\lambda_1} - 9\lambda_1 / (1 - \lambda_1 - \lambda_2) + 9\lambda_2\)

![](img/704c4163085b3594b6cf3b05535f948a_185_0.png)

图 4.9 平方根效用函数：\(\mathcal{U}(\lambda_1, \lambda_2) = 24\lambda_1 + 8\sqrt{\lambda_1} - 9\lambda_1 / (1 - \lambda_1 - \lambda_2) + 9\lambda_2 - 0.1\lambda_2 / (1 - \lambda_1 - \lambda_2)\)

![](img/704c4163085b3594b6cf3b05535f948a_185_1.png)

图 4.10 平方根效用函数：\(\mathcal{U}(\lambda_1, \lambda_2) = 16\lambda_1 + 16\sqrt{\lambda_1} - 4\lambda_1 / (1 - \lambda_1 - \lambda_2) + 9\lambda_2 + 9\sqrt{\lambda_2 - \lambda_2 / (1 - \lambda_1 - \lambda_2)}\)

![](img/704c4163085b3594b6cf3b05535f948a_186_0.png)

图 4.11 对数效用函数：$\mathcal{U}(\lambda_1, \lambda_2) = 16\log(1 + \lambda_1) - 4\lambda_1/(1 - \lambda_1 - \lambda_2) + 3\lambda_2$

![](img/704c4163085b3594b6cf3b05535f948a_186_1.png)

图 4.12 对数效用函数：$\mathcal{U}(\lambda_1, \lambda_2) = 16\log(1 + \lambda_1) - 4\lambda_1/(1 - \lambda_1 - \lambda_2) + 4\log(1 + \lambda_2) - 0.1\lambda_2/(1 - \lambda_1 - \lambda_2)$

![](img/704c4163085b3594b6cf3b05535f948a_187_0.png)

图 4.13 对数效用函数：\(\mathcal{U}(\lambda_1, \lambda_2) = 16\log(1 + \lambda_1) - 4\lambda_1/(1 - \lambda_1 - \lambda_2) + 9\log(1 + \lambda_2) - 0.1\lambda_2/(1 - \lambda_1 - \lambda_2)\)

![](img/704c4163085b3594b6cf3b05535f948a_187_1.png)

图 4.14 对数效用函数：\(\mathcal{U}(\lambda_1, \lambda_2) = 16\log(1 + \lambda_1) - 2\lambda_1/(1 - \lambda_1 - \lambda_2) + 9\log(1 + \lambda_2) - 0.25\lambda_2/(1 - \lambda_1 - \lambda_2)\)

![](img/704c4163085b3594b6cf3b05535f948a_188_0.png)

图 4.15 二次效用函数：$\mathcal{U}(\lambda_1, \lambda_2) = 75\lambda_1 - \lambda_1^2 - 4\lambda_1/(1 - \lambda_1 - \lambda_2) + 14\lambda_2 - 0.05\lambda_2^2 - 0.5\lambda_2/(1 - \lambda_1 - \lambda_2)$

## 单类排队系统中的最优服务率

在本章中，我们将注意力转向服务率为决策变量的模型。通常是服务设施的运营商能够选择服务率，因此我们通常将决策者和设施运营商视为同一人。这些模型根据到达率是否为决策变量（直接或间接）而有所不同。

在第 5.1 节中，我们介绍了一般模型，其中到达率和服务率都可能是决策变量。该模型可视为第 2 章中选择最优到达率模型的推广（允许可变服务率）。根据第 2 章模型的发展，我们知道，对于任何固定的 \(\mu\) 值，可以通过适当选择入场费或通行费 \(\delta\)，在个体优化客户的环境中实现 \(\lambda$ 的选择。因此，我们模型的另一个版本是系统控制器同时选择服务率和入场费。

有人可能会将选择服务率的问题称为长期问题，并将第 2 章中的最优到达率问题（服务率固定）称为短期问题。做此区分的动机在于，在应用中，调整服务能力的时间尺度通常比调整到达率所需的时间尺度（例如，通过更改入场通行费）长得多。

在后续章节中，我们将根据到达率和/或通行费是固定还是可变，考虑一般模型的不同版本。我们还考虑不同的最优性标准，具体来说，社会最优性，即决策者希望最大化总净效用；以及设施最优性，即设施运营商只关心最大化其自身净利润——即收到的入场费与每单位时间发生的服务成本之间的差额。

首先（在第 5.2 节和 5.3 节中），我们考虑到达率固定且决策者要么是社会最优化者，要么是利润最大化者的模型。然后，我们考虑到达率可变的模型。在这些模型中的第一个（第 5.4 节）中，入场费固定，服务率是决策变量。到达率是给定通行费和服务率下与个体优化客户相关的均衡到达率。同样，解决方案取决于决策者是社会最优化者还是利润最大化者。我们比较这两种解决方案并展示


预期，利润最大化情况下的服务速率更小。此外，由于入场费是固定的，社会最优解通常会表现不如入场费作为决策变量时的社会最优解。

最后（在第 5.5 节中），我们考虑服务速率和入场费均为决策变量的问题。在此情况下，我们同时考虑社会最优和设施最优。我们在第 1 章第 1.3 节中介绍了该模型的一个简单版本，在该版本中我们观察到，社会最优的目标函数关于到达率和服务速率可能不是共同凹的，因此可能存在多个局部最大值。我们将在本节中更详细地研究这一现象。

### 5.1 基本模型

与第 2 章一样，我们考虑一个在有限或无限时间间隔内运行的服务设施。再次，我们不指定特定的排队模型，而是用一般术语描述系统，将结构和随机假设降至最低。基本要素如下：

- 到达率 \(\lambda\) – 单位时间内进入系统的客户平均数量（可能的决策变量）；
- 单位时间的平均总效用，\(U(\lambda)\)；
- 一台单服务器，一次服务一位客户，且在有客户时从不空闲；
- 服务速率 \(\mu\) – 服务器忙碌时单位时间内完成的服务平均数量（决策变量）；
- 每位客户的平均等待成本，\(G(\lambda, \mu)\)；
- 每位进入客户支付的入场费或通行费，\(\delta\)（可能的决策变量）；
- 单位时间的平均服务成本，\(c(\mu)\)。

通常，“平均”一词的含义取决于具体的模型上下文。例如，它可能指样本路径时间平均值，或（在无限时间周期的情况下）稳态随机变量的期望。

到达率 \(\lambda\) 衡量感兴趣期间内单位时间内到达并加入系统的客户平均数量。最初我们将假设 \(\lambda\) 是固定的，但后来我们将考虑 \(\lambda\) 也是决策变量的模型，就像 \(\mu\) 一样。

通常，为了衡量系统拥有更高吞吐量的收益，我们假设存在一个效用函数 \(U(\lambda)\)，它衡量系统作为到达率 \(\lambda\)（\(\lambda \in A\)）的函数所获得的单位时间平均总价值。我们的默认假设是 \(A = [0, \infty)\) 且 \(U(\lambda)\) 在 \(\lambda \in A\) 上是非递减、可微和凹的。

变量 \(\mu\) 衡量服务器忙碌时单位时间内完成的服务平均数量。例如，当服务设施是 GI/GI/1 排队系统时，\(\mu\) 是单服务器的服务速率（预期服务时间的倒数）。在本章中，\(\mu\) 将是一个从可行区域 \(B \subseteq [0, \infty)\) 中选择的决策变量。我们的默认假设是 \(B = [0, \infty)\)。

与吞吐量的收益相平衡的是客户在系统中花费的时间造成的成本。对于给定的 \(\lambda\) 和 \(\mu\)，\(G(\lambda, \mu)\) 表示客户的平均等待成本，对感兴趣期间内到达的所有客户取平均。例如，可能是 \(G(\lambda, \mu) = \text{E}[h(W(\lambda, \mu))]\)，其中 \(h(t)\) 是在系统中花费时间长度 \(t\) 的作业所产生的等待成本，而 \(W(\lambda, \mu)\) 具有由 \(\lambda\) 和 \(\mu\) 诱导的排队系统中系统等待时间的稳态分布。我们将假设 \(G(\lambda, \mu)\) 在 \((\lambda, \mu)\) 上定义良好、有限且可微，\(0 \le \lambda < \mu\)，且当 \(\lambda \ge \mu \ge 0\) 时 \(G(\lambda, \mu) = \infty\)。我们还将假设：

- (i) 对于每个固定的 \(\mu > 0\)，\(G(\lambda, \mu)\) 在 \(\lambda\) 上严格递增，\(0 \le \lambda < \mu\)，且当 \(\lambda \uparrow \mu\) 时 \(G(\lambda, \mu) \to \infty\)；
- (ii) 对于每个固定的 \(\lambda \ge 0\)，\(G(\lambda, \mu)\) 在 \(\mu\) 上严格递减，\(\mu > \lambda\)，且当 \(\mu \downarrow \lambda\) 时 \(G(\lambda, \mu) \to \infty\)。

例如，在稳态下运行且具有线性等待成本 \(h(t) = h \cdot t\) 的 M/M/1 排队系统中，我们有

\(G(\lambda, \mu) = \frac{h}{\mu - \lambda}, 0 \le \lambda < \mu,\)

\(G(\lambda, \mu) = \infty, \lambda \ge \mu \ge 0.\)

在这种情况下，很容易验证 \(G(\lambda, \mu)\) 满足上述假设。

通行费或入场费 \(\delta\) 向每位进入的客户收取。通常，决策者可以通过收取适当的通行费来间接控制到达率，假设客户是个体最优的。

最后，服务成本率 \(c(\mu)\) 衡量以速率 \(\mu\) 运行服务器所关联的单位时间平均成本。我们假设 \(c(\cdot)\) 是 \(\mu \in A \subseteq [0, \infty)\) 上的非递减可微函数，且 \(c(0) = 0\)，当 \(\mu \to \infty\) 时 \(c(\mu) \to \infty\)。我们的默认假设是 \(c(\mu)\) 在 \(\mu \in A\) 上是凸的，但我们也考虑凹服务成本函数的情况（参见第 5.5.2.3 节）。

注释 1 令 \(H(\lambda, \mu) := \lambda G(\lambda, \mu)\)，即单位时间的平均等待成本。根据关于 \(G(\lambda, \mu)\) 的假设，\(G(0, 0) = \infty\)，因此 \(H(0, 0)\) 是不确定的（形式为 \(0 \cdot \infty\)）。确实，由于对于所有 \(0 \le \lambda < \mu\) 都有 \(G(\lambda, \mu) < \infty\)，并且 \(G(\lambda, \mu)\) 随 \(\lambda \downarrow 0\) 而减小，我们有对于所有 \(\mu > 0\)，\(\lim_{\lambda \to 0} H(\lambda, \mu) = 0\)，因此

\(\lim_{\mu \to 0} \lim_{\lambda \to 0} H(\lambda, \mu) = 0.\)

另一方面，由于对于每个固定的 \(\lambda \ge 0\)，\(\lim_{\mu \downarrow \lambda} G(\lambda, \mu) = \infty\)，我们有对于每个固定的 \(\lambda \ge 0\)，\(\lim_{\mu \downarrow \lambda} H(\lambda, \mu) = \infty\)，因此 \(\lim_{\lambda \to 0} \lim_{\mu \downarrow \lambda} H(\lambda, \mu) = \infty\) 。

从经济解释的角度来看，令 \(H(0,0) := 0\) 是合理的，我们将这样做。但请注意，不可避免地，\(H(\lambda, \mu)\) 在 \((0,0)\) 处不连续。确实，\(H(\lambda, \mu)\) 在 \(\{(\lambda, \mu) : 0 \le \lambda < \mu\}\) 中 \((0,0)\) 的每个邻域内都取任意大的值。

这些特性在我们最简单的示例中以图形方式展示——即具有线性等待成本函数的 \(M/M/1\) 排队系统，其中

\(H(\lambda, \mu) = \frac{h\lambda}{\mu - \lambda}, \quad 0 \le \lambda < \mu.\)

在这种情况下，我们可以写 \(H(\lambda, \mu) = f(\lambda/\mu)\)，其中 \(f(\rho) := h\rho/(1 - \rho)\)，\(0 \le \rho < 1\)。对于任何固定的 \(\rho\)，\(0 \le \rho < 1\)，函数 \(H(\lambda, \mu)\) 是常数，并在 \(\lambda\)-\(\mu\) 平面上的直线 \(\mu = \lambda/\rho\) 沿线等于 \(f(\rho)\)。因此，沿着这条直线当 \(\lambda \to 0\) 时 \(H(\lambda, \mu)\) 的极限也等于 \(f(\rho)\)。但是，当 \(\rho\) 从 0 增加到 1 时，\(f(\rho)\) 取 0 到 \(\infty\) 之间的每个值。因此，在 \((0,0)\) 的每个邻域内，\(H(\lambda, \mu)\) 取 0 到 \(\infty\) 之间的每个值。（参见图 5.1。）

![](img/704c4163085b3594b6cf3b05535f948a_192_0.png)

图 5.1 M/M/1 排队系统：\(H(\lambda, \mu)\) 的图形（\(h=1\)）

当然，这一特性不仅限于 \(M/M/1\) 示例，而是适用于任何 \(H(\lambda, \mu) = f(\lambda/\mu)\) 的系统，其中 \(f(\rho)\) 是 \(\rho \in [0,1)\) 上的连续递增函数，且 \(f(0) = 0\)，\(\lim_{\rho \to 1} f(\rho) = \infty\)，并且当 \(\rho \ge 1\) 时 \(f(\rho) = \infty\)。特别是，它适用于许多具有线性等待成本函数且 \(\lambda\) 和 \(\mu\) 是比例因子的排队系统。在这样的系统中，\(H(\lambda, \mu) = h \cdot L(\lambda, \mu)\)，其中 \(L(\lambda, \mu)\) 是系统中客户的平均数量


该系统与时间单位无关。一个例子是GI/GI/1队列，其间到达时间服从分布X（E[X] = 1），服务时间服从分布Y（E[Y] = 1）。

此类系统另一个重要——或许令人惊讶——的性质是，\(H(\lambda, \mu)\)在\((\lambda, \mu)\)中从来不是共凸的，即使\(f(\rho)\)在\(\rho\)中是凸的，并且尽管\(\lambda/\mu\)在\(\lambda\)中是凸的且在\(\mu\)中也是凸的。这一事实（如下文Lemma 5.1所证明）使得当通行费和到达率（以及服务率）均为决策变量时，社会最优解的分析变得复杂（参见第5.5节），因为必要的KKT条件可能有多个解。

### Lemma 5.1
假设\(H(\lambda, \mu) = f(\lambda/\mu)\)，其中\(f(\rho)\)在\(\rho\)上可微、凸且严格递增，\(\rho \in [0, 1)\)。那么\(H(\lambda, \mu)\)在\(\lambda\)上可微、凸且严格递增，在\(\mu\)上可微、凸且严格递减。然而，\(H(\lambda, \mu)\)在\((\lambda, \mu)\)中不是共凸的。

### Proof
令\(g(\lambda, \mu) := \lambda/\mu, 0 \le \lambda < \mu\)。则\(H(\lambda, \mu) = f(g(\lambda, \mu))\)，我们有：

$$
\frac{\partial H}{\partial \lambda} = f' \cdot \frac{\partial g}{\partial \lambda}; \quad \frac{\partial^2 H}{\partial \lambda^2} = f'' \cdot \left( \frac{\partial g}{\partial \lambda} \right)^2 + f' \cdot \frac{\partial^2 g}{\partial \lambda^2};
$$
$$
\frac{\partial H}{\partial \mu} = f' \cdot \frac{\partial g}{\partial \mu}; \quad \frac{\partial^2 H}{\partial \mu^2} = f'' \cdot \left( \frac{\partial g}{\partial \mu} \right)^2 + f' \cdot \frac{\partial^2 g}{\partial \mu^2};
$$
$$
\frac{\partial^2 H}{\partial \lambda \partial \mu} = f'' \cdot \left( \frac{\partial g}{\partial \lambda} \right) \left( \frac{\partial g}{\partial \mu} \right) + f' \cdot \frac{\partial^2 g}{\partial \lambda \partial \mu}
$$

其中

$$
\frac{\partial g}{\partial \lambda} = \frac{1}{\mu} \ge 0, \quad \frac{\partial^2 g}{\partial \lambda^2} = 0
$$
$$
\frac{\partial g}{\partial \mu} = -\frac{\lambda}{\mu^2} \le 0, \quad \frac{\partial^2 g}{\partial \mu^2} = \frac{2\lambda}{\mu^3} \ge 0,
$$
$$
\frac{\partial^2 g}{\partial \lambda \partial \mu} = -\frac{1}{\mu^2}.
$$

因此，\(g(\lambda, \mu) = \lambda/\mu\)在\(\lambda\)中是凸的，在\(\mu\)中也是凸的，但在\((\lambda, \mu)\)中不是共凸的，因为

$$
\left( \frac{\partial^2 g}{\partial \lambda^2} \right) \left( \frac{\partial^2 g}{\partial \mu^2} \right) - \left( \frac{\partial^2 g}{\partial \lambda \partial \mu} \right)^2 = -\frac{1}{\mu^4} < 0. \tag{5.1}
$$

此外，

$$
\frac{\partial H}{\partial \lambda} > 0, \quad \frac{\partial^2 H}{\partial \lambda^2} \ge 0,
$$
$$
\frac{\partial H}{\partial \mu} < 0 \quad \frac{\partial^2 H}{\partial \mu^2} \ge 0.
$$

因此，\(H(\lambda, \mu)\)在\(\lambda\)中严格递增且凸，在\(\mu\)中严格递减且凸。此外，

$$
\Delta := \left( \frac{\partial^2 H}{\partial \lambda^2} \right) \left( \frac{\partial^2 H}{\partial \mu^2} \right) - \left( \frac{\partial^2 H}{\partial \lambda \partial \mu} \right)^2
= \left( f'' \cdot \left( \frac{\partial g}{\partial \lambda} \right)^2 + f' \cdot \frac{\partial^2 g}{\partial \lambda^2} \right) \left( f'' \cdot \left( \frac{\partial g}{\partial \mu} \right)^2 + f' \cdot \frac{\partial^2 g}{\partial \mu^2} \right)
- \left( f'' \cdot \left( \frac{\partial g}{\partial \lambda} \right) \left( \frac{\partial g}{\partial \mu} \right) + f' \cdot \frac{\partial^2 g}{\partial \lambda \partial \mu} \right)^2
= (f'' \cdot f') \left[ \left( \frac{\partial g}{\partial \lambda} \right)^2 \frac{\partial^2 g}{\partial \mu^2} - 2 \left( \frac{\partial g}{\partial \mu} \right) \left( \frac{\partial g}{\partial \lambda} \right) \frac{\partial^2 g}{\partial \lambda \partial \mu} + \frac{\partial^2 g}{\partial \lambda^2} \left( \frac{\partial g}{\partial \mu} \right)^2 \right] +
(f')^2 \left[ \left( \frac{\partial^2 g}{\partial \lambda^2} \right) \left( \frac{\partial^2 g}{\partial \mu^2} \right) - \left( \frac{\partial^2 g}{\partial \lambda \partial \mu} \right)^2 \right] .
$$

括号内的第一项等于零，而第二项等于\(-1/\mu^2 < 0\)（参见(5.1)）。因此，\(H(\lambda, \mu)\)在所有点\((\lambda, \mu), 0 \le \lambda < \mu\)处均不满足共凸性条件。

请注意，正是函数\(g(\lambda, \mu) = \lambda/\mu\)不共凸导致\(H(\lambda, \mu)\)不共凸，无论函数\(f(\rho)\)的性质如何。

### 5.2 固定通行费和固定到达率的模型

本节研究的模型是入门章节第1.1节中引入模型的推广。到达率\(\lambda\)和通行费\(\delta\)均固定（\(\lambda > 0, \delta \ge 0\)），服务率\(\mu\)是决策变量。和往常一样，决策问题的解取决于谁在做决策以及考虑了哪些成本和收益。由于到达率\(\lambda\)固定，所有客户每单位时间获得的总效用\(U(\lambda)\)也固定。因此，相关的经济因素是服务成本率\(c(\mu)\)和等待成本\(G(\lambda, \mu)\)。

### 5.2.1 个体最优性

由于到达率和通行费固定，个体最优性准则在当前情境下不相关。（不过，稍后我们将讨论，固定到达率和固定通行费的情况如何通过适当选择效用函数\(U(\lambda)\)，作为固定通行费和可变到达率且客户个体优化的问题的特例出现。参见第5.4.1节。）

### 5.2.2 社会最优性

当决策准则为社会最优性时，待最小化的目标函数由以下给出

\( C(\mu) := c(\mu) + \lambda G(\lambda, \mu), \mu \ge 0 . \)

也就是说，当选择服务率\(\mu\)时，\(C(\mu)\)衡量每单位时间的预期稳态总成本。在我们的基本凸性和可微性假设下，可知\(C(\mu)\)在\(\mu > \lambda\)处是凸且可微的，并且当\(\mu \downarrow \lambda\)和\(\mu \uparrow \infty\)时，\(C(\mu) \rightarrow \infty\)。因此，一阶最优条件\(C'(\mu) = 0\)是\(\mu\)社会最优的必要且充分条件。换句话说，社会最优服务率\(\mu^*\)是方程在\((\lambda, \infty)\)中的唯一解，到方程

\( C'(\mu) = c'(\mu) + \lambda \frac{\partial}{\partial \mu} G(\lambda, \mu) = 0 . \quad (5.2) \)

### 5.2.2.1 示例：简单线性成本模型

再次考虑第1章第1.1节中引入的简单线性成本模型，其中我们有一个固定到达率\(\lambda\)和可变服务率\(\mu\)的M/M/1队列。在此模型中，服务成本率关于服务率是线性的，

\( c(\mu) = c \cdot \mu, \mu \ge 0 ,\)

每位客户的等待成本关于在系统中花费的时间是线性的，因此

\( G(\lambda, \mu) = \frac{h}{\mu - \lambda}, 0 \le \lambda < \mu . \)

那么

\( C(\mu) = c \cdot \mu + h \cdot \left( \frac{\lambda}{\mu - \lambda} \right) ,\)

优化问题采用以下形式：

\( \min_{\mu > \lambda} C(\mu) = \min_{\mu > \lambda} \left\{ c \cdot \mu + h \cdot \left( \frac{\lambda}{\mu - \lambda} \right) \right\} . \quad (5.3) \)

在此情况下，方程(5.2)采用以下形式，

\( C'(\mu) = c - h \left( \frac{\lambda}{(\mu - \lambda)^2} \right) = 0 . \quad (5.4) \)

这给出了服务率唯一社会最优值\(\mu^*\)的以下表达式：

\( \mu^* = \lambda + \sqrt{\frac{\lambda h}{c}} . \quad (5.5) \)

### 5.2.3 设施最优性

当决策准则为设施最优性时，决策者（设施运营商）希望最大化以下目标函数：

\(\lambda\delta - c(\mu) \).

由于\(\lambda\)和\(\delta\)均固定，设施获得的总收入\(\lambda\delta\)也固定。因此，设施运营商没有动力提高服务率\(\mu\)。事实上，设施运营商可以通过降低\(\mu\)来增加净收入，前提是满足可行性约束\(\mu > \lambda\)。因此，不存在可达到的最优\(\mu\)值。相反，目标函数被\(\lambda\delta\)从上方界定，决策者可以通过选择任意接近\(\lambda\)的\(\mu\)来任意逼近这个上界。

显然，这并不是一个特别有趣或现实的模型，因为它会导致反直觉的行为——这种行为可能导致任意大的等待成本\(\lambda G(\lambda, \mu)\)，因为当\(\mu \downarrow \lambda\)时，\(G(\lambda, \mu) \rightarrow \infty\)。

### 5.3 可变通行费和固定到达率的模型

本节研究的模型具有固定到达率\(\lambda > 0\)和可变通行费\(\delta \ge 0\)。和往常一样，服务率\(\mu\)是决策变量。再次强调，决策问题的解取决于谁在做决策以及考虑了哪些成本和收益。与上一节的模型一样，由于到达率\(\lambda\)固定，所有客户每单位时间获得的总效用\(U(\lambda)\)也固定。因此，相关的经济因素是服务成本率\(c(\mu)\)和等待成本\(G(\lambda, \mu)\)。

### 5.3.1 个体最优性

由于到达率固定，个体最优性准则再次不相关。

### 5.3.2 社会最优性

当决策准则为社会最优性时，待最小化的目标函数由以下给出

\(C(\mu) := c(\mu) + \lambda G(\lambda, \mu) \).

通行费不出现在此目标函数中，因此与社会最优性无关。（有人可能会认为，在这种情况下，决策者应将通行费设为零，因为收取正通行费对所有客户的总体没有经济利益。）因此，上一节的分析仍然适用，社会最优服务率\(\mu^*\)是方程在\((\lambda, \infty)\)中的唯一解，到方程

\(C'(\mu) = c'(\mu) + \lambda \frac{\partial}{\partial \mu} G(\lambda, \mu) = 0 \).





### 5.3.3 设施最优性

When the decision criterion is facility optimality, the decision maker (facility operator) wants to maximize the following objective function:

\(\lambda\delta - c(\mu) \).

Since \(\lambda\) is fixed, the gross revenue, \(\lambda\delta\), can be made arbitrarily large by choosing an arbitrarily large value of \(\delta\). As in the model of the previous section, there is also no incentive for the facility operator to increase the service rate \(\mu\) above its lower bound, \(\lambda\).

Again this is not a particularly interesting or realistic model, since \(G(\lambda, \mu) \uparrow \infty\) as \(\mu \downarrow \lambda\).

### 5.4 固定通行费和可变到达率的模型

The model we study in this section has a variable arrival rate, \(\lambda\), and a fixed toll, \(\delta\). As usual, the service rate \(\mu\) is a decision variable.

### 5.4.1 个体最优性

We now review the characterization of the equilibrium arrival rate, which is the arrival rate induced by individually optimizing customers, for the given fixed toll. (This material has been discussed in more detail in Section 2.1.1 of Chapter 2.)

For a given value of the service rate \(\mu\), the full price of admission, \(\pi(\lambda)\), is given by

\(\pi(\lambda) = \delta + G(\lambda, \mu) \ , \ 0 \le \lambda < \mu \ .\)

Therefore, the equilibrium conditions, (2.5), (2.5), satisfied by the individually optimal arrival rate, \(\lambda^*\), take the form

\(U'(\lambda) \le \delta + G(\lambda, \mu) \ , \text{and } \lambda \ge 0 \ , \quad \text{(5.6)}\)
\(U'(\lambda) = \delta + G(\lambda, \mu) \ , \text{if } \lambda > 0 \ . \quad \text{(5.7)}\)

It follows from our assumptions about \(G(\lambda, \mu)\) that \(\pi(\lambda)\) is strictly increasing and continuous. Therefore the equilibrium conditions have a unique solution, for any given \(\mu\).

We are interested in looking at the problem from the point of view of a decision maker who can choose the service rate \(\mu\). This choice, together with the fixed toll, \(\delta\), determines the value of the equilibrium arrival rate - the solution of equations (5.6) and (5.7). For example, since \(G(\lambda, \mu)\) is a decreasing function of \(\mu\), increasing \(\mu\) will result in an increase in the equilibrium arrival rate.

### 5.4.2 社会最优性

In the case of social optimization with a fixed admission fee \(\delta\), variable arrival rate \(\lambda\), and variable service rate \(\mu\), the problem takes the following form:

\(\begin{aligned} \max_{\{\lambda, \mu\}} & \quad \mathcal{U}(\lambda, \mu) := U(\lambda) - \lambda G(\lambda, \mu) - c(\mu) \\ \text{s.t.} & \quad \delta + G(\lambda, \mu) - U'(\lambda) \ge 0, \\ & \quad \delta + G(\lambda, \mu) - U'(\lambda) = 0, \text{ if } \lambda > 0, \\ & \quad \lambda \ge 0 . \end{aligned}\)

One approach to solving this problem (formally) is to use the constraints to solve for \(\lambda\) in terms of \(\mu\). Let

\(\mu_0 := \inf\{\mu > 0 : U'(0) - G(0, \mu) > \delta\} .\)

We consider two cases.

**Case 1** \(\mu > \mu_0\): We have \(U'(0) - G(0, \mu) > \delta\) and therefore, since \(U'(\lambda) - G(\lambda, \mu)\) is continuous and strictly decreasing in \(\lambda\) and approaches \(-\infty\) as \(\lambda \uparrow \mu\), there exists a unique solution, \(\lambda \in (0, \mu)\), to the equation,

\(U'(\lambda) - G(\lambda, \mu) = \delta .\)

Let \(\lambda(\mu)\) denote this solution.

**Case 2** \(0 \le \mu \le \mu_0\): We have \(U'(0) - G(0, \mu) \le \delta\) and therefore, since \(U'(\lambda) - G(\lambda, \mu)\) is strictly decreasing in \(\lambda\), \(U'(\lambda) - G(\lambda, \mu) < \delta\) for all \(\lambda > 0\). In this case, let \(\lambda(\mu) = 0\).

It is easy to verify that \(\lambda(\mu)\), so defined, uniquely satisfies the constraints of the social optimization problem, for all \(\mu \ge 0\).

Substituting \(\lambda(\mu)\) for \(\lambda\) in the objective function, \(\mathcal{U}(\lambda, \mu)\), for social optimization leads to the following optimization problem, with the single decision variable, \(\mu\):

\(\max_{\substack{\mu \\ (\mu \ge 0)}} \psi(\mu) := \mathcal{U}(\lambda(\mu), \mu) = U(\lambda(\mu)) - \lambda(\mu)G(\lambda(\mu), \mu) - c(\mu) .\)

For \(0 < \mu \le \mu_0\), we have

\(\psi(\mu) = -U(0) - G(0, \mu) - c(\mu) = -c(\mu) \le -c(0) = 0 = \psi(0) .\)

(Recall that, by convention, \(H(\lambda, \mu) = \lambda G(\lambda, \mu)\) equals zero at \(\lambda = \mu = 0\).) Therefore, the maximum of \(\psi(\mu)\) over \(\mu \in [0, \mu_0]\) occurs at \(\mu = 0\), at which \(\psi(\mu) = 0\). It remains to consider the maximum of \(\psi(\mu)\) over \(\mu \in (\mu_0, \infty)\).

Let us therefore consider the problem:

\(\max_{\substack{\mu \\ \mu > \mu_0}} \psi(\mu) = \mathcal{U}(\lambda(\mu), \mu) = U(\lambda(\mu)) - \lambda(\mu)G(\lambda(\mu), \mu) - c(\mu) .\)

Recall that, over the interval \((\mu_0, \infty)\), \(\lambda(\mu)\) is the unique solution, \(0 < \lambda < \mu\), to the equation, \(U'(\lambda(\mu)) - G(\lambda(\mu), \mu) = \delta\). Differentiating \(\psi(\mu)\) with respect to \(\mu\) and setting the derivative equal to zero leads to the following necessary condition for the socially optimal value of \(\mu\) over \((\mu_0, \infty)\)

\(\psi'(\mu) = U'(\lambda(\mu))\lambda'(\mu) - \lambda'(\mu)G(\lambda(\mu), \mu) - \lambda(\mu) \left[ \frac{\partial}{\partial \lambda} G(\lambda(\mu), \mu) \lambda'(\mu) + \frac{\partial}{\partial \mu} G(\lambda(\mu), \mu) \right] - c'(\mu) = 0 .\)

Collecting terms yields

\(\left[ U'(\lambda(\mu)) - G(\lambda(\mu), \mu) - \lambda(\mu) \frac{\partial}{\partial \lambda} G(\lambda(\mu), \mu) \right] \lambda'(\mu) - \lambda(\mu) \frac{\partial}{\partial \mu} G(\lambda(\mu), \mu) - c'(\mu) = 0 .\)

Finally, since \(U'(\lambda(\mu)) - G(\lambda(\mu), \mu) = \delta\), an equivalent form for the optimality condition is

\(\left[ \delta - \lambda(\mu) \frac{\partial}{\partial \lambda} G(\lambda(\mu), \mu) \right] \lambda'(\mu) = \lambda(\mu) \frac{\partial}{\partial \mu} G(\lambda(\mu), \mu) + c'(\mu) . \quad (5.8)\)

We can derive an expression for \(\lambda'(\mu)\) in terms of \(\mu\) and \(\lambda(\mu)\) by differentiating both sides of the equation which defines \(\lambda(\mu)\), namely,

\(U'(\lambda(\mu)) - G(\lambda(\mu), \mu) = \delta ,\)

with respect to \(\mu\). We thus obtain the equation

\(\left[ U''(\lambda(\mu)) - \frac{\partial}{\partial \lambda} G(\lambda(\mu), \mu) \right] \lambda'(\mu) - \frac{\partial}{\partial \mu} G(\lambda(\mu), \mu) = 0 ,\)

which, when solved for \(\lambda'(\mu)\), yields \(\lambda'(\mu) = f(\lambda(\mu), \mu)\) ,

where

\(f(\lambda, \mu) := \frac{ - \frac{\partial}{\partial \mu} G(\lambda, \mu) }{ \frac{\partial}{\partial \lambda} G(\lambda, \mu) - U''(\lambda) } . \quad (5.9)\)

Note that \(f(\lambda, \mu) > 0\), since \(G(\lambda, \mu)\) is increasing in \(\lambda\) and decreasing in \(\mu\) and \(U(\lambda)\) is concave.

From this result and equation (5.8) we see that a socially optimal allocation \((\lambda^*, \mu^*)\), with \(\mu^* > \mu_0\), satisfies the following necessary conditions:

\(\left[ \delta - \lambda \frac{\partial}{\partial \lambda} G(\lambda, \mu) \right] f(\lambda, \mu) = \lambda \frac{\partial}{\partial \mu} G(\lambda, \mu) + c'(\mu) , \quad (5.10)\)

\(U'(\lambda) - G(\lambda, \mu) = \delta . \quad (5.11)\)

From our analysis (in Chapter 2) of the problem of finding the optimal arrival rate for a given \(\mu\), we recognize that the term,

\(\frac{\partial}{\partial \lambda} G(\lambda, \mu) ,\)

represents the external effect incurred when the arrival rate is \(\lambda\). As such, it is the toll that ought to be charged each entering customer in order that individually optimizing customers will enter in a manner that results in an arrival rate that is socially optimal (for that particular value of \(\mu\)). Thus, the term in brackets in equation (5.10),

\(\left[ \delta - \lambda \frac{\partial}{\partial \lambda} G(\lambda, \mu) \right] ,\)

measures the discrepancy between the fixed toll \(\delta\), and the external effect at \((\lambda, \mu)\). On the other hand, the necessary and sufficient condition for \(\mu\) to be socially optimal, for a fixed value of \(\lambda\), is that \(\mu\) satisfy the equation

\(\lambda \frac{\partial}{\partial \mu} G(\lambda, \mu) + c'(\mu) = 0 .\)

But, since \(G(\lambda, \mu)\) and \(c(\mu)\) are both convex in \(\mu\), \(\lambda \frac{\partial}{\partial \mu} G(\lambda, \mu) + c'(\mu) < 0 (= 0, > 0)\) if and only if \(\mu\) is strictly less than (equal to, greater than) the socially optimal value of \(\mu\) associated with \(\lambda\).

Now, from equation (5.10) (and the fact that \(f(\lambda, \mu) > 0\)) we conclude that, at a socially optimal solution \((\lambda^*, \mu^*)\) to the problem with a fixed toll \(\delta\), with \(\mu^* > \mu_0\), the following implications hold:

\(\lambda^* \frac{\partial}{\partial \mu} G(\lambda^*, \mu^*) + c'(\mu^*) \begin{cases} < \\ = \\ > \end{cases} 0 \Longleftrightarrow \delta \begin{cases} < \\ = \\ > \end{cases} \lambda^* \frac{\partial}{\partial \lambda} G(\lambda^*, \mu^*) .\)

From these implications and the above observations, we have the following theorem.

**Theorem 5.2** Suppose \(\mu^* > \mu_0\). Then \(\mu^*\) (the socially optimal value of \(\mu\) for a fixed toll \(\delta\)) is strictly less than (equal to, greater than) the socially optimal value of \(\mu\) with \(\lambda\) fixed at \(\lambda^*\) if and only if the fixed toll \(\delta\) is strictly less than (equal to, greater than) the external effect at \((\lambda^*, \mu^*)\).

For example, if the fixed toll is less than the external effect (in particular, if no toll is charged at all), then the facility operator will select a smaller service rate than would be socially optimal if customers were charged a toll equal to the external effect. As a result, the system will be underutilized from the point of view of social optimization.

On the other hand, when the fixed toll is equal to the external effect, then the optimal solution \((\lambda^*, \mu^*)\) satisfies the necessary conditions for a socially optimal solution to the problem with a variable toll (cf. Section 5.5 below). As we shall see, however, in that problem there may be multiple solutions to the necessary conditions for optimality, only one of which is globally optimal.

An equivalent representation for condition (5.10) may be obtained by substituting for \(f(\lambda, \mu)\) from (5.9) and simplifying:

\((\lambda U''(\lambda) - \delta) \frac{\partial}{\partial \mu} G(\lambda, \mu) = \left( \frac{\partial}{\partial \lambda} G(\lambda, \mu) - U''(\lambda) \right) c'(\mu) . \quad (5.12)\)

We shall find this version useful in the special case of a linear utility function.





##### 5.4.2.1 线性效用函数

考虑线性效用函数的情况：\( U(\lambda) = r \cdot \lambda \)。为避免平凡情况，假设 \( r > \delta \)。在此情况下，\( \mu_0 \) 是方程
\( G(0, \mu) = r - \delta. \)
的唯一解。

首先考虑范围 \( \mu \in (\mu_0, \infty) \) 上的最优解。在此情况下 \( U''(\lambda) = 0 \) 且
\(\lambda'(\mu) = f(\lambda(\mu), \mu) = \left( \begin{matrix} -\frac{\partial}{\partial \mu} G(\lambda(\mu), \mu) \\ \frac{\partial}{\partial \lambda} G(\lambda(\mu), \mu) \end{matrix} \right).\)

因此条件 (5.12) 意味着
\(\delta \lambda'(\mu) = c'(\mu). \) (5.13)

此外，定义 \( \lambda(\mu) \) 的另一个必要条件 (5.11) 意味着
\( G(\lambda(\mu), \mu) = r - \delta. \) (5.14)

（注意此平衡条件在此情况下的有趣含义：每位客户的等待成本在 \( \mu \) 中是常数。）

暂时假设必要条件 (5.13) 和 (5.14) 也是充分条件。（目前我们将展示它们 *不* 充分的例子。）原则上，我们可以求解 (5.14) 以获得 \( \lambda(\mu) \) 的表达式，然后求导并将得到的 \( \lambda'(\mu) \) 表达式代入 (5.13) 并求解 \( \mu^* \)，即 \( \mu \) 的社会最优值。然后可以将此值代入 \( \lambda(\mu) \) 的表达式以找到 \( \lambda^* \)，即 \( \lambda \) 的社会最优值。

**示例** 我们现在在线性等待成本的 \( M/M/1 \) 排队系统的特殊情况下说明这种方法，其中
\( G(\lambda, \mu) = \frac{h}{\mu - \lambda}. \)

在这种情况下（仍然假设 \( \mu > \mu_0 \)），由 (5.14) 可得
\( \lambda(\mu) = \mu - \frac{h}{r - \delta}, \)
因此 \( \lambda'(\mu) = 1 \)。然后由 (5.13) 可知，内部解 \( \mu_0 < \mu^* < \infty \) 满足方程
\( c'(\mu) = \delta. \)

由于 \( c'(\mu) \) 是非递减的，我们有三种情况。

- **情况 1** \( c'(\mu_0) \ge \delta \)。在此情况下，
  \(\psi'(\mu) = \frac{\partial}{\partial \lambda} G(\lambda(\mu), \mu) (\delta - c'(\mu)) \le 0, \quad \text{对所有 } \mu > \mu_0,\)
  因此社会最优的目标函数 \( \psi(\mu) \) 对所有 \( \mu > \mu_0 \) 都是非递增的，所以 \( \mu^* = 0 \)（因此 \( \lambda^* = 0 \)）。

- **情况 2** \( c'(\mu_0) < \delta < \lim_{\mu \to \infty} c'(\mu) \)。在此情况下，存在一个 \( \mu \) 的值，\( \mu_0 < \mu < \infty \)，使得 \( c'(\mu) = \delta \)。（我们可以通过取使得 \( c'(\mu) = \delta \) 的最小 \( \mu \) 值来解决平局。因为效用函数 \( U(\lambda(\mu)) \) 和等待成本函数 \( G(\lambda(\mu), \mu) \) 在 \( \mu \) 中都是常数，所有满足该方程的 \( \mu \) 值都产生相同的社会最优目标函数值。）如果在此 \( \mu \) 值处的目标函数值为正，则该 \( \mu \) 值是最优的。否则，\( \mu^* = 0 \) 并且因此 \( \lambda^* = 0 \) 也是。

- **情况 3。** \( \lim_{\mu \to \infty} c'(\mu) \le \delta \)。在此情况下，
  \(\psi'(\mu) = \frac{\partial}{\partial \lambda} G(\lambda(\mu), \mu)(\delta - c'(\mu)) \ge 0, \text{ 对所有 } \mu \ge 0,\)
  因此社会最优的目标函数 \( \psi(\mu) \) 对所有 \( \mu \ge 0 \) 都是非递减的。如果对于所有足够大的 \( \mu \) 都有 \( c'(\mu) = \delta \)，则令 \( \mu_1 \) 为使得 \( c'(\mu) = \delta \) 的最小 \( \mu \) 值。另一方面，如果对于所有 \( \mu_0 < \mu < \infty \) 都有 \( c'(\mu) < \delta \)，则令 \( \mu_1 := \infty \)。如果 \( \psi(\mu_1) > 0 \)，则 \( \mu^* = \mu_1 \)。否则，\( \mu^* = 0 \) 并且因此 \( \lambda^* = 0 \) 也是。

图 5.2 说明了情况 2，其中 \( c(\mu) = 0.01\mu^2 \)，\( \delta = 1 \)，\( h/(r-\delta) = 20 \)。

![](img/704c4163085b3594b6cf3b05535f948a_202_0.png)

图 5.2 M/M/1 排队系统：\( \psi(\mu) \) 的图像

最后，我们注意到在线性服务成本 \( c(\mu) = c \cdot \mu \) 的情况下，我们有（对于 \( \mu > \mu_0 \)）
\( \psi(\mu) = (\delta - c)\mu - \frac{\delta h}{r - \delta}. \)

因此，只有两种情况。对于 \( c \ge \delta \)，\( \psi(\mu) \) 对 \( \mu > \mu_0 \) 是非递增的，所以 \( \mu^* = 0 \)（因此 \( \lambda^* = 0 \)）。对于 \( c < \delta \)，\( \psi(\mu) \) 对 \( \mu > \mu_0 \) 是严格线性递增的，所以 \( \mu^* = \infty \)（因此 \( \lambda^* = \infty \)）。请注意，绝不会存在内部最优解。

我们现在回到具有线性效用函数的一般模型。如所承诺，我们考虑必要条件 (5.13) 和 (5.14) 在何时对于一对 \( (\lambda(\mu), \mu) \) 来说是社会最优的充分条件。回顾在此情况下，社会最优的目标函数是
\( \psi(\mu) = \lambda(\mu)\delta - c(\mu). \)

因此，我们看到必要条件 (5.13) 将是充分的，如果 \( \lambda(\mu) \) 在 \( \mu > \mu_0 \) 中是凹的，其中 \( \lambda(\mu) \) 由另一个必要条件 (5.14) 唯一确定。（在此情况下，\( \psi(\mu) \) 将是凹的，因此将在 \( \mu > \mu_0 \) 上在 \( \psi'(\mu) = 0 \) 的点处达到其最大值，即 (5.13) 成立的地方。）

为了找到 \( \lambda(\mu) \) 凹的条件，我们将关注等待成本函数 \( G(\lambda, \mu) \) 满足以下假设的情况。

### 假设 1

等待成本函数 \( G(\lambda, \mu) \) 采用形式，
\( G(\lambda, \mu) = g(\lambda|\mu)/\mu, 0 \le \lambda < \mu, \)

其中 \( g(\rho) \) 是 \( \rho \) 的一个递增、连续和凸函数，\( 0 \le \rho \le 1 \)，且 \( g(0) \ge 0 \) 以及 \( \rho > 1 \) 时 \( g(\rho) = \infty \)。

当此假设满足时，单位时间的等待成本 \( H(\lambda, \mu) = \lambda G(\lambda, \mu) \) 仅通过比率 \( \lambda/\mu \) 依赖于 \( \lambda \) 和 \( \mu \)。即，
\( H(\lambda, \mu) = f(\lambda|\mu), \)

其中 \( f(\rho) \) 是 \( 0 \le \rho < 1 \) 的一个递增凸函数，且 \( f(0) = 0 \)。（我们有 \( f(\rho) = \rho g(\rho) \).）我们在本章早些时候观察到（参见第 5.1 节），这一性质对许多具有线性等待成本函数的排队系统成立，其中 \( \lambda \) 和 \( \mu \) 是比例因子，包括 \( M/M/1 \) 排队系统的示例。

**定理 5.3** 假设 \( G(\lambda, \mu) \) 满足假设 1，且 \( 1/g(\rho) \) 在 \( \rho \in [0, 1) \) 中是凹（凸）的。那么 \( \lambda(\mu) \) 在 \( \mu > \mu_0 = (r - \delta)^{-1}g(0) \) 中是凹（凸）的。

**证明** 首先注意，假设 1 意味着
\( \mu > \mu_0 \Leftrightarrow \frac{g(0)}{\mu} < r - \delta \Leftrightarrow \mu > \frac{g(0)}{r - \delta}, \)

因此 \( \mu_0 = (r - \delta)^{-1}g(0) \)。令 \( g^{-1}(x) \) 为 \( g(\rho) \) 的反函数，\( x \ge g(0) \)。由于 \( g(\rho) \) 是严格递增且连续的，\( g^{-1}(x) \) 等于使得 \( g(\rho) = x \) 的唯一 \( \rho \) 值，\( x \ge g(0) \)。对于 \( \mu > \mu_0 \)，\( \lambda(\mu) \) 等于使得 \( G(\lambda, \mu) = r - \delta \) 的唯一 \( \lambda \) 值，等价地，等于使得
\( g(\lambda/\mu) = (r - \delta)\mu. \)
的唯一 \( \lambda \) 值。

因此，
\( \lambda(\mu) = \mu g^{-1}((r - \delta)\mu), \)

对于 \( \mu > \mu_0 \)。由此可得
\( \lambda(\mu) = g^{-1}((r - \delta)\mu) + (r - \delta)\mu \cdot (g^{-1})'((r - \delta)\mu) \)
\( \lambda''(\mu) = (r - \delta) [2(g^{-1})'((r - \delta)\mu) + (r - \delta)\mu \cdot (g^{-1})''((r - \delta)\mu)] \)
\( = (r - \delta) [2(g^{-1})'(x) + x(g^{-1})''(x)] , \)

其中 \( x = (r - \delta)\mu > (r - \delta)\mu_0 = g(0) \)。现在
\( (g^{-1})'(x) = \frac{1}{g'(g^{-1}(x))} ; (g^{-1})''(x) = \frac{-g''(g^{-1}(x))}{(g'(g^{-1}(x)))^3}. \)

因此，
\( (r - \delta)^{-1} \lambda''(\mu) = \frac{2}{g'(g^{-1}(x))} - \frac{xg''(g^{-1}(x))}{(g'(g^{-1}(x)))^3} \)
\( = \frac{2(g'(g^{-1}(x)))^2 - xg''(g^{-1}(x))}{(g'(g^{-1}(x)))^3}. \)

由此可知，\( \lambda(\mu) \) 在 \( \mu > \mu_0 \) 中是凹的当且仅当
\( 2(g'(g^{-1}(x)))^2 \le xg''(g^{-1}(x)), \)

对于所有 \( x = (r - \delta)\mu > (r - \delta)\mu_0 = g(0) \)。但是，当 \( x \) 从 \( g(0) \) 变化到 \( \infty \) 时，\( g^{-1}(x) = \rho \)，其中 \( g(\rho) = x \) 且 \( \rho \) 从 0 变化到 1。因此，\( \lambda(\mu) \) 在 \( \mu > \mu_0 \) 中是凹的当且仅当
\( 2(g'(\rho))^2 \le g(\rho)g''(\rho) , \text{ 对所有 } \rho, 0 \le \rho < 1 \) (5.15)

对于所有 \( \rho, 0 \le \rho < 1 \)。但是，(5.15) 成立当且仅当 \( 1/g(\rho) \) 在 \( \rho \)，\( 0 \le \rho < 1 \) 中是凹的。证明 \( \lambda(\mu) \) 是凸的当且仅当 \( 1/g(\rho) \) 是凸的是对称的。\(\blacksquare\)

由于仿射函数既是凹的也是凸的，我们注意到 \( \lambda(\mu) \) 是 \( \mu \) 的仿射函数当且仅当 \( 1/g(\rho) \) 是 \( \rho \) 的仿射函数。回顾在具有线性等待成本函数的 \( M/M/1 \) 排队系统示例中也是这种情况，其中 \( g(\rho) = h/(1 - \rho) \) 和 \( 1/g(\rho) = (1 - \rho)/h \) 且
\( \lambda(\mu) = \mu - \frac{h}{r - \delta}. \)

当 \( \lambda(\mu) \) 不是凹的时候，社会最优 \( \mu \)，\( \mu > \mu_0 \) 的必要条件，即
\( \lambda'(\mu) = c'(\mu), \)

可能不充分。它可能有多个解，其中一些是局部（非全局）极大值，甚至是局部极小值。

**示例** 假设满足假设 1，其中 \( g(\rho) = a + b\rho, 0 \le \rho \le 1 \)，且 \( g(\rho) = \infty, \rho > 1 \)，其中 \( a > 0, b > 0 \)。假设 \( c(\mu) = c \cdot \mu^2, \mu \ge 0 \)。那么 \( \mu_0 = (r - \delta)^{-1}a \)。令 \( \mu_1 := (r - \delta)^{-1}(a + b) \)。对于 \( \mu \le \mu_0 \)，\( \lambda(\mu) = 0 \)



且 \(\psi(\mu) \le 0 = \psi(0)\)，而对于 \(\mu > \mu_1\)，\(\lambda(\mu) = \mu\) 且 \(\psi(\mu) \le \psi(\mu_1)\)。对于 \(\mu_0 < \mu \le \mu_1\)，\(\lambda(\mu)\) 是以下方程的唯一解：

\(a + b \left( \frac{\lambda}{\mu} \right) = (r - \delta) \mu .\)

因此，

\(\lambda(\mu) = \frac{\mu((r - \delta)\mu - a)}{b} ,\)

它在 \(\mu_0 < \mu \le \mu_1\) 范围内是凸的。因此，对于 \(\mu_0 < \mu \le \mu_1\)，社会优化的目标函数形式为，

\(\psi(\mu) = \frac{\lambda(\mu)\delta - c(\mu)}{\delta(r - \delta)}\)
\(= \left( \frac{\delta(r - \delta)}{b} - c \right) \mu^2 - \left( \frac{a\delta}{b} \right) \mu .\)

我们可以看出，当 \(\delta(r - \delta) \le bc\) 时 \(\psi(\mu)\) 是凹的，而当 \(\delta(r - \delta) > bc\) 时它是（严格）凸的。在后一种情况下，内部最优的必要条件为，

\(2 \left( \frac{\delta(r - \delta)}{b} - c \right) \mu - \left( \frac{a\delta}{b} \right) = 0 ,\)

具有唯一解，

\(\hat{\mu} := \frac{a\delta}{2(\delta(r - \delta) - bc)} .\)

当且仅当 \(\delta(r - \delta) < 2bc\) 时有 \(\hat{\mu} > \mu_0\)，且当且仅当 \((a\delta + 2b)(r - \delta) \ge 2(a + b)c\) 时有 \(\hat{\mu} \le \mu_1\)。

因此，如果

\(bc < \delta(r - \delta) \le 2bc , \text{ and}\)
\((a\delta + 2b)(r - \delta) \ge 2(a + b)bc ,\)

那么 \(\hat{\mu}\) 实际上是 \(\psi(\mu)\) 在 \(\mu \in (\mu_0, \mu_1]\) 上的全局 *最小值*，而非所求的全局最大值。此外，我们有

\(\psi(\hat{\mu}) = -\frac{(a\delta)^2}{4b(\delta(r - \delta) - bc)} < 0 .\)

也就是说，在内部最优必要条件的唯一解处，目标函数实际上严格为负，尽管可能存在一个 \(\mu\) 的区间（即 \((2\hat{\mu}, \mu_1]\)），在该区间上 \(\psi(\mu) > 0\)！当且仅当 \((a + b)c < \delta(r - \delta)\) 时，该区间非空。

综合这些结果，我们可以看出，如果

\((a + b)c < \delta(r - \delta) \le 2bc ,\)

则：

- (i) 内部最优必要条件的唯一解 \(\hat{\mu}\) 实际上是社会优化目标函数 \(\psi(\mu)\) 的全局 *最小值*；
- (ii) 目标函数在 \(\hat{\mu}\) 处取负值；而
- (iii) \(\psi(\mu)\) 在区间 \((a(\delta(r-\delta)-bc)^{-1}, (a+b)(r-\delta)^{-1}]\) 上为正且递增；因此
- (iv) 全局最大值实际上出现在 \(\mu^* = \mu_1 = (a+b)(r-\delta)^{-1}\) 处，且 \(\lambda^* = \lambda(\mu_1) = \mu_1\)。（参见图 5.3。）

![](img/704c4163085b3594b6cf3b05535f948a_206_0.png)

图 5.3 目标函数为凸的示例，\(\mu > \mu_0\)

#### 5.4.3 设施最优性

现在从希望最大化利润的设施运营商角度考虑该问题。同样，入场费 \(\delta\) 固定，服务速率 \(\mu\) 为决策变量。设施以每单位时间收取的费用 \(\lambda\delta\) 的形式获得总收入，并以每单位时间 \(c(\mu)\) 的速率产生服务成本。因此，服务设施的利润为

```
\(\lambda\delta - c(\mu) .\)
```

到达率 \(\lambda\) 是由方程 (5.6) 和 (5.7) 唯一确定的均衡到达率。

请注意，等待成本现在由客户承担，而非直接由决策者（设施运营商）承担。在本章的社会优化模型中，决策者（代表所有客户的集体行动）有动机提高服务速率，以减少所产生的等待成本。现在，提高服务速率的动机来自每单位时间收取的费用增加，而这又是由客户体验到的等待成本下降所导致的到达率增加所带来的。因此，在两种模型中，都是等待成本的下降作为决策者提高服务速率的动机，但在当前模型中，这种等待成本的下降是由设施运营商通过每单位时间收取的费用增加间接体验到的。

因此，利润最大化问题采取以下形式：

```
max {λ, μ} λδ - c(μ)
s.t. δ + G(λ, μ) - U'(λ) ≥ 0 ,
δ + G(λ, μ) - U'(λ) = 0 , if λ > 0 ,
0 ≤ λ < μ .
```

与社会最优的情况一样，我们分别考虑两种情况：0 ≤ μ ≤ μ₀ 和 μ > μ₀，其中 μ₀ = inf{μ > 0 : U'(0) - G(0, μ) > δ}。对于 0 ≤ μ ≤ μ₀，约束的唯一解由 λ = 0 给出。因此，在 μ 的这个取值范围内，最大利润在 μ = 0 处取得，此时利润为零。

在 μ > μ₀ 的范围内，λ 满足约束当且仅当 U'(λ) = δ + G(λ, μ)。因此，当 μ 限制在 (μ₀, ∞) 时，问题具有以下等价形式：

```
max {λ : μ : μ > μ₀} λδ - c(μ)
(F) s.t. U'(λ) - G(λ, μ) = δ ,
0 ≤ λ < μ .
```

沿用社会优化分析中建议的方法，令 λ(μ) 表示与服务速率 μ > μ₀ 相关的均衡方程 U'(λ) = δ + G(λ, μ) 的（唯一）解。那么，对于 μ 的这个取值范围，利润最大化问题可以重写为

```
max {μ > μ₀} λ(μ)δ - c(μ) .
```

因此，设施最优 μ 值（在 μ > μ₀ 范围内）的一阶必要条件为

```
λ'(μ)δ = c'(μ) . (5.16)
```

### 注释 2

请回顾，在线性效用函数 U(λ) = r · λ 的特殊情况下，社会最优的 μ 值也满足此条件。这并不令人惊讶，因为在这种情况下 U(λ) = λU'(λ)，因此社会和设施最优的目标函数一致。由于它们共享相同的约束，

```
U'(λ) - G(λ, μ) = δ ,
```

因此，在这种情况下两个问题是等价的。因此，我们可以应用第 5.4.2.1 节的结果。特别是，那里给出的 λ(μ) 为凹的条件在此也适用，并且在这些条件下，方程 (5.16) 对于设施最优 μ 值既是充分条件也是必要条件。

当效用函数不是线性时，需要采用不同的方法。让我们回到问题 (F)，其中在范围 \(\mu > \mu_0\) 内寻找设施最优对 \((\lambda, \mu)\) 被表述为非线性规划（NLP）。首先请注意，由于 \(U'(\lambda)\) 是非递增的，且 \(G(\lambda, \mu)\) 在 \(\lambda\) 中是非递减的、在 \(\mu\) 中是非递增的，我们可以在不损失最优性的前提下将约束 \(U'(\lambda) - G(\lambda, \mu) = \delta\) 中的 "=" 替换为 "\(\ge\)"。因此，我们可以用以下等价的 NLP 替换问题 (F)：

```
(\mathbf{F}') \quad \max_{\{\lambda, \mu: \mu > \mu_0\}} \lambda \delta - c(\mu) \\
\text{s.t.} \quad U'(\lambda) - G(\lambda, \mu) \ge \delta, \\
\quad \quad \quad 0 \le \lambda < \mu.
```

（对于任何给定的 \(\lambda\) 和 \(\mu\) 值，如果该问题的可行解中约束以严格不等式满足，则总可以将其替换为具有更大的 \(\lambda\) 值和/或更小的 \(\mu\) 值的可行解，从而得到更大的目标函数值。因此，在最优解中，\(\ge\) 约束总是以等号形式满足。）

### 定理 5.4

假设 \(U'(\lambda)\) 在 \(\lambda\) 中是凹的，\(G(\lambda, \mu)\) 在 \((\lambda, \mu)\) 中是共同凸的，且 \(c(\mu)\) 在 \(\mu\) 中是凸的。那么问题 **(F)** 具有一个唯一的全局最大值对 \((\lambda, \mu)\)，它是 KKT 条件的唯一解，

\[
\delta + \alpha \left( U''(\lambda) - \frac{\partial}{\partial \lambda} G(\lambda, \mu) \right) = 0, \\
-c'(\mu) - \alpha \frac{\partial}{\partial \mu} G(\lambda, \mu) = 0, \\
U'(\lambda) - G(\lambda, \mu) - \delta = 0.
\]

### 证明

由于目标函数和 \(\ge\) 约束的左边在 \((\lambda, \mu)\) 中都是共同凹的，因此问题 **(F)'** 具有一个唯一的全局最大值，它是 KKT 条件的唯一解。问题 **(F)** 和 **(F)'** 的等价性意味着不等式 KKT 条件以等号形式满足，从而互补松弛条件成立。

### 注释 3

请注意，本节的结果适用于 \(U'(0) = \infty\) 的效用函数 \(U(\lambda)\)。特别是，由于 \(\delta\) 是固定的，它们适用而无需 \(\lambda U'(\lambda) \to 0\) 当 \(\lambda \to 0\) 这一技术假设。这与第 2 章的设施优化模型形成对比（例如，参见第 2.1.3 节和 2.3.3 节），其中 \(\delta\) 是决策变量。在那里，我们看到，例如，如果 \(\lambda U'(\lambda) \to \infty\)，设施运营商可以通过选择任意接近零的到达率（等价地，选择任意大的过路费）来获得任意大的利润。请回顾，条件 \(\lambda U'(\lambda) \to \infty\) 只有在客户奖励的分布 \(F(x) = P\{R \le x\}\) 具有重尾时才可能发生。





##### 5.4.3.1 社会最优解与设施最优解的比较

我们现在比较固定入场费问题的社会最优解与设施最优解。回顾一下，当我们研究固定服务率和可变入场费（在第 2 章中）系统的社会最优和设施最优到达率时，我们发现社会最优入场费（到达率）始终小于（大于）设施最优入场费（到达率）。这一结果与福利经济学的一般性质一致，即利润最大化导致经济系统的利用率低于从整体福利最大化角度来看的最优水平。我们将看到，在当前情境中，入场费恒定且通过改变服务率来实施控制时，也存在类似现象。

由于在范围 \(0 \le \mu \le \mu_0\) 上，社会优化和设施优化的最优解均出现在 \(\mu = 0\) 处，且两种情况下目标函数值均为零，因此我们将注意力限制在范围 \(\mu > \mu_0\) 上。

首先观察到，在社会优化和设施优化中，对于范围 \(\mu > \mu_0\) 内的任何特定服务率值，相关的到达率均由同一等式确定，

\(U'(\lambda) = \delta + G(\lambda, \mu) \)。

令 \(\lambda(\mu)\) 表示该等式的唯一解，\(\lambda \in [0, \mu)\)，适用于 \(\mu > \mu_0\)。

### Lemma 5.5 \(\lambda(\mu)\) 是 \(\mu > \mu_0\) 的（严格）递增函数。

**Proof** 令 \(\mu_0 < \mu_1 < \mu_2\) 并注意到

\(U'(\lambda(\mu_1)) - G(\lambda(\mu_1), \mu_1) = \delta \)。

由于 \(G(\lambda, \mu)\) 在 \(\mu\) 中是严格递减的，因此

\(U'(\lambda(\mu_1)) - G(\lambda(\mu_1), \mu_2) > \delta \)。

但 \(U(\lambda)\) 是凹函数，且 \(G(\lambda, \mu)\) 在 \(\lambda\) 中是严格递增的。因此 \(U'(\lambda) - G(\lambda, \mu_2)\) 在 \(\lambda\) 中是严格递减的。由于

\(U'(\lambda(\mu_2)) - G(\lambda(\mu_2), \mu_2) = \delta \)，

我们得出结论 \(\lambda(\mu_2) > \lambda(\mu_1)\)。

令 \(\lambda^*\) 和 \(\mu^*\) 分别表示社会最优到达率和服务率，并令 \(\lambda^f\) 和 \(\mu^f\) 分别表示设施最优到达率和服务率。我们将通过选择最大极大化器来解决平局。下面的定理表达了上述提及的这些速率之间的顺序关系。

### Theorem 5.6 在社会最优解中，到达率和服务率均大于设施最优解：\(\lambda^* > \lambda^f\) 且 \(\mu^* > \mu^f\)。

**Proof** 根据 Lemma 5.5，只需证明 \(\mu^* > \mu^f\)。将 \(\lambda(\mu)\) 代入社会优化和设施优化的目标函数中以替代 \(\lambda\)，我们可以将两个问题写成等价形式，即

\(\max_\mu B_s(\mu) := U(\lambda(\mu)) - \lambda(\mu)G(\lambda(\mu), \mu) - c(\mu)\)

和

\(\max_\mu B_f(\mu) := \lambda(\mu)U'(\lambda(\mu)) - \lambda(\mu)G(\lambda(\mu), \mu) - c(\mu) ,\)

分别。现在

\(B_s(\mu) - B_f(\mu) = U(\lambda(\mu)) - \lambda(\mu)U'(\lambda(\mu)) .\)

但根据 Lemma 5.5，\(\lambda(\mu)\) 在 \(\mu\) 中是非递减的，且 \(U(\lambda)\) 的凹性意味着 \(U(\lambda) - \lambda U'(\lambda)\) 在 \(\lambda\) 中是非递减的（参见第 2 章的 Lemma 2.1）。因此 \(B_s(\mu) - B_f(\mu)\) 在 \(\mu\) 中是非递减的。但这意味着 \(\mu^* \ge \mu^f\)。

回顾，社会最优和设施最优的约束条件（即定义 \(\lambda(\mu)\) 的条件）是当服务率为 \(\mu\) 且通行费为 \(\delta\) 时，个体最优到达率的均衡条件：

\(U'(\lambda(\mu)) - G(\lambda(\mu), \mu) = \delta .\) (5.17)

由于该等式右边关于 \(\mu\) 是常数，对两边关于 \(\mu\) 求导可得

\(U''(\lambda(\mu))\lambda'(\mu) - \left[ \frac{\partial}{\partial \lambda} G(\lambda(\mu), \mu) \lambda'(\mu) + \frac{\partial}{\partial \mu} G(\lambda(\mu), \mu) \right] = 0 ,\)

因此

\(U''(\lambda(\mu))\lambda'(\mu) = \frac{\partial}{\partial \lambda} G(\lambda(\mu), \mu) \lambda'(\mu) + \frac{\partial}{\partial \mu} G(\lambda(\mu), \mu) .\) (5.18)

现在，在社会最优的情况下，\(\mu\) 最优性的一阶条件为

\(\frac{d}{d\mu} [U(\lambda(\mu)) - \lambda(\mu)G(\lambda(\mu), \mu) - c(\mu)] = U'(\lambda(\mu))\lambda'(\mu) - \lambda'(\mu)G(\lambda(\mu), \mu) - \lambda(\mu) \left[ \frac{\partial}{\partial \lambda} G(\lambda(\mu), \mu) \lambda'(\mu) + \frac{\partial}{\partial \mu} G(\lambda(\mu), \mu) \right] = 0\)

代入等式 (5.17) 和 (5.18) 并整理项后得到以下等式：

\(\lambda'(\mu) \cdot \delta - c'(\mu) = \lambda(\mu) U''(\lambda(\mu)) \lambda'(\mu) .\)

由于 \(U(\lambda)\) 是凹函数，且 \(\lambda(\mu)\) 非负并在 \(\mu\) 中非递减，该等式右边非正。

在设施最优的情况下，\(\mu\) 最优值满足的等式为

\(\lambda'(\mu) \cdot \delta - c'(\mu) = 0 .\)

这两个等式的左边都表示通行费收集者相对于服务率 \(\mu\) 的边际净收入。我们看到，设施优化者将此边际净收入设为零，而社会优化者将其设为非正数，这符合我们的直觉和先前的结果。在线性效用的情况下，对于所有 \(\lambda \ge 0\) 均有 \(U''(\lambda) = 0\)，因此社会最优服务率与设施最优服务率重合，正如预期。

最后一个观察：根据上述观察和等式 (5.18)，还可得出

\[
\frac{d}{d\mu} G(\lambda(\mu), \mu) = \frac{\partial}{\partial \lambda} G(\lambda(\mu), \mu) \lambda'(\mu) + \frac{\partial}{\partial \mu} G(\lambda(\mu), \mu) \le 0 .
\]

也就是说，随着服务率的增加，每位客户的等待成本不会增加。请注意，这是效用函数凹性的直接结果。如果效用函数是严格凹的，则随着 \(\mu\) 的增加，每位客户的等待成本严格递减。如果效用函数是线性的，则上述不等式被等式取代，因此（如我们已经看到的）随着 \(\mu\) 的增加，每位客户的等待成本保持不变。

### 5.5 可变通行费和可变到达率模型

在本节中，我们考虑一种最优设计模型，其中通行费和到达率（以及服务率）均为设计变量。在前一节的模型中，通行费是固定的，系统设计者只能通过选择服务率来影响到达率。相比之下，在本节中，系统设计者可以自由选择通行费和服务率。通行费和服务率共同通过个体优化客户的均衡条件确定到达率。

### 5.5.1 个体最优性

对于给定的通行费 \(\delta\) 和服务率 \(\mu\)，个体最优到达率 \(\lambda^*\) 唯一满足均衡条件 (5.6) 和 (5.7)，我们在此重新写出以便参考：

\[
U'(\lambda) \le \delta + G(\lambda, \mu) , \\
U'(\lambda) = \delta + G(\lambda, \mu) , \text{ if } \lambda > 0 .
\]

### 5.5.2 社会最优性

社会优化问题的形式为

\[
\max_{\lambda, \mu} \mathcal{U}(\lambda, \mu) := U(\lambda) - \lambda G(\lambda, \mu) - c(\mu) \\
\text{s.t.} \quad 0 \le \lambda < \mu .
\]

极大化对 \((\lambda, \mu)\) 的 KKT 必要条件为：

\[
U'(\lambda) \le G(\lambda, \mu) + \lambda \frac{\partial}{\partial \lambda} G(\lambda, \mu) , \text{ and } \lambda \ge 0 , \quad (5.19)
\]

\[
U'(\lambda) = G(\lambda, \mu) + \lambda \frac{\partial}{\partial \lambda} G(\lambda, \mu), \text{ if } \lambda > 0, \quad (5.20)
\]
\[
c'(\mu) \ge -\lambda \frac{\partial}{\partial \mu} G(\lambda, \mu), \text{ and } \mu \ge 0, \quad (5.21)
\]
\[
c'(\mu) = -\lambda \frac{\partial}{\partial \mu} G(\lambda, \mu), \text{ if } \mu > 0, \quad (5.22)
\]
\[
0 \le \lambda < \mu . \quad (5.23)
\]

### Remark 4 请注意，与 $H(\lambda, \mu)$ 类似，$\frac{\partial}{\partial \mu} H(\lambda, \mu) = \lambda \frac{\partial}{\partial \mu} G(\lambda, \mu)$ 在 \(\lambda = 0, \mu = 0\) 处可能未定义。我们将采用如下约定：

\[
\frac{\partial}{\partial \mu} H(0,0) = \lim_{\mu \to 0} \lim_{\lambda \to 0} \lambda \frac{\partial}{\partial \mu} G(\lambda, \mu) = 0 .
\]

根据此约定，并在默认假设 \(c'(\mu) > 0\) 对所有 \(\mu \ge 0\) 成立的前提下，条件 (5.21) 和 (5.22) 的效果是要求当 \(\lambda = 0\) 时 \(\mu = 0\)。

在内部最大值的情况下，\(0 < \lambda < \mu\)，必要条件简化为：

\[
U'(\lambda) = G(\lambda, \mu) + \lambda \frac{\partial}{\partial \lambda} G(\lambda, \mu) , \quad (5.24)
\]
\[
c'(\mu) = -\lambda \frac{\partial}{\partial \mu} G(\lambda, \mu) . \quad (5.25)
\]

对于任何给定的 \(\mu > 0\)，(5.24) 是 \(\lambda > 0\) 对于该特定 \(\mu\) 社会最优的必要且充分条件（参见第 2 章）。同样，对于任何给定的 \(\lambda > 0\)，(5.25) 是 \(\mu > \lambda\) 对于该特定 \(\lambda\) 社会最优的必要且充分条件（参见本章第 5.2 节）。然而，由于我们已经注意到，函数 \(H(\lambda, \mu) = \lambda G(\lambda, \mu)\) 在 \((\lambda, \mu)\) 中可能不是共同凸的，因此这两个条件合起来可能不足以使对 \((\lambda, \mu)\) 在 \(\lambda\) 和 \(\mu\) 均为变量的问题中社会最优。

像往常一样，我们注意到，通过向个体优化客户收取等于外部效应的通行费，即

\[
\delta^* := \lambda^* \frac{\partial}{\partial \lambda} G(\lambda^*, \mu^*) ,
\]

我们可以诱导客户以满足 \(\lambda^*\) 的必要条件 (5.24) 的速率加入。

### Remark 5 考虑必要条件 (5.24) 和 (5.25) 的一个解 \((\lambda, \mu)\)。对于满足

\[
\frac{\partial}{\partial \lambda} G + \frac{\partial}{\partial \mu} G = 0 , \quad (5.26)
\]

的系统（这包括所有具有线性等待成本的 \(M/M/1\) 系统），根据 (5.24) 和 (5.25) 可得

\[
\delta^* = c'(\mu^*) , \quad (5.27)
\]



也就是说，向客户收取进入费用的最优过路费等于提高服务率的边际成本。

与短期问题一样，通过假设存在一个内部最大值，\(0 < \lambda < \mu\)，人们可以忽略非负性约束，只需寻找内部最大值的必要条件（5.24）和（5.25）的解。然而，在长期问题中，存在内部最大值的假设不再是平凡或容易事先验证的 *a priori*，因为 \(\mu\) 现在也是决策变量。另一个复杂之处在于，一阶必要条件（5.24）和（5.25）通常不充分，即使内部点是最优的。如果 \(H(\lambda, \mu) = \lambda G(\lambda, \mu)\) 在 \((\lambda, \mu)\) 中是共同凸的，它们将是充分的，但正如我们所指出的，这通常不成立。我们将在下面的 5.5.2.1 节中，在具有线性等待成本的 \(M/G/1\) 模型背景下说明这些复杂性。为了分析此及其他示例，我们有时会发现使用长期问题的以下替代公式很方便。

首先观察，对于任何固定的 \(\lambda > 0\) 选择，\(U(\lambda, \mu)\) 的成本分量，即 \(\lambda G(\lambda, \mu) + c(\mu)\)，在 \(\mu\) 中是凸的。因此，我们可以通过对 \(\mu\) 求导并将导数设为零来找到 \(\mu\) 的相关最优值 \(\mu(\lambda)\)。换句话说，\(\mu(\lambda)\) 满足一阶条件（5.25）。对于 \(\lambda = 0\)，我们定义 \(\mu(\lambda) := 0\)。然后，\(\lambda\) 的社会最优值 \(\lambda^*\) 可以通过将 \(\mu(\lambda)\) 代入 \(U(\lambda, \mu)\) 中的 \(\mu\) 并最大化由此产生的 \(\lambda\) 函数来找到，即，\(\phi(\lambda) := U(\lambda, \mu(\lambda)) = U(\lambda) - \lambda G(\lambda, \mu(\lambda)) - c(\mu(\lambda)) \ , \quad (5.28)\) 在 \(\lambda \ge 0\) 上。只要 \(\mu(\lambda)\) 是 \(\lambda\) 的可微函数，内部最大值 \(\lambda^*\) 将满足通过对 \(\phi(\lambda)\) 求导并将导数设为零得到的一阶必要条件：

```
\(\phi'(\lambda) = U'(\lambda) - G(\lambda, \mu(\lambda)) - \lambda \frac{\partial}{\partial \lambda} G(\lambda, \mu(\lambda))\)
\(- \lambda \frac{\partial}{\partial \mu} G(\lambda, \mu(\lambda)) \mu'(\lambda) - c'(\mu(\lambda)) \mu'(\lambda)\)
\(= U'(\lambda) - G(\lambda, \mu(\lambda)) - \lambda \frac{\partial}{\partial \lambda} G(\lambda, \mu(\lambda)) = 0 . \quad (5.29)\)
```

（第二个等式源自（5.25）。）

（5.29）的每个解 \(\lambda\)，连同相关的最优服务率 \(\mu = \mu(\lambda)\)，构成内部最大值的一阶条件（5.24）和（5.25）的一个解。因此，（5.24）和（5.25）存在多个解的问题可以通过检查（5.29）的解来回答。

##### 5.5.2.1 具有非凹目标函数的示例

在本小节中，我们将展示（5.28）中的目标函数 \(\phi(\lambda) = U(\lambda) - \lambda G(\lambda, \mu(\lambda)) - c(\mu(\lambda))\) 通常不是凹的，并且其非凹性可能导致一阶最优性条件有多个解。我们将给出一个示例，其中 \(\phi(\lambda)\) 的成本分量，即 \(C(\lambda) := \lambda G(\lambda, \mu(\lambda)) + c(\mu(\lambda))\)，本身是一个凹函数，因此 \(\phi(\lambda)\) 是两个凹函数的差，因而通常不是凹的，甚至不是单峰的。

我们的示例是一个系统，其中 \(H(\lambda, \mu) = f(\lambda)/\mu\)，其中 \(f(\rho)\) 是 \(\rho \in [0, 1)\) 的连续递增函数，满足 \(f(0) = 0\) 且对于 \(\rho \ge 1\) 有 \(f(\rho) = \infty\)。（参见第 5.1 节中的备注 1。）回想一下，这一性质适用于许多具有线性等待成本函数的排队系统，其中 \(\lambda\) 和 \(\mu\) 是比例因子。在此情况下，我们有 \(H(\lambda, \mu) = \lambda G(\lambda, \mu) = h \mathbf{E}[L(\lambda, \mu)]\)，其中 \(L(\lambda, \mu)\) 具有系统中作业数量的稳态分布。一个示例是具有线性等待成本的 \(M/GI/1\) 排队系统，其中服务器以速率 \(\mu\) 执行工作，客户携带 i.i.d. 的工作量待服务。（参见下面的备注 6。）

我们还假设服务成本函数 \(c(\mu)\) 是线性的：\(c(\mu) = c \cdot \mu, \mu \ge 0\)。因此

\(C(\lambda) = H(\lambda, \mu(\lambda)) + c\mu(\lambda) , \quad (5.30)\)

其中 \(\mu(\lambda)\) 是以下方程的解

\(-\frac{\partial}{\partial \mu} H(\lambda, \mu) = c . \quad (5.31)\)

为了消除并列，我们将假设 \(\mu(\lambda)\) 是最小的此类解。从假设 \(H(\lambda, \mu) = f(\lambda)/\mu\) 出发，可得

\(\frac{\partial}{\partial \lambda} H(\lambda, \mu) + \mu \frac{\partial}{\partial \mu} H(\lambda, \mu) = 0 . \quad (5.32)\)

我们希望证明 \(C^*(\lambda)\) 是非递增的，也就是说，\(C(\lambda)\) 是凹的，其中 \(C(\lambda)\) 由（5.30）给出。现在

$$\begin{aligned} C'(\lambda) &= \frac{\partial}{\partial \lambda} H(\lambda, \mu(\lambda)) \\ &+ \frac{\partial}{\partial \mu} H(\lambda, \mu(\lambda)) \mu'(\lambda) + c \mu'(\lambda) \\ &= \frac{\partial}{\partial \lambda} H(\lambda, \mu(\lambda)) \\ &= - \left( \frac{\mu(\lambda)}{\lambda} \right) \frac{\partial}{\partial \mu} H(\lambda, \mu(\lambda)) \\ &= c \left( \frac{\mu(\lambda)}{\lambda} \right) , \end{aligned}$$

其中第二个和第四个等式源自（5.31），第三个等式源自（5.32）。

因此，只需证明 \(\mu(\lambda)/\lambda\) 在 \(\lambda\) 中是非递增的，或者说，\(\rho(\lambda) := \lambda \mu(\lambda)\) 在 \(\lambda\) 中是非递减的。现在，对于每个 \(\lambda\)，\(\rho(\lambda)\) 是函数 \(f(\rho) + c\lambda/\rho\) 的最小最小化器，可以轻易看出它在 \((\lambda, \rho)\) 中是次模的，因此 \(\rho(\lambda)\) 在 \(\lambda\) 中是非递减的，即所需结果（Topkis [192], Heyman and Sobel [92]）。

![](img/704c4163085b3594b6cf3b05535f948a_215_0.png)

**图 5.4 长期需求和供给曲线**

**备注 6** 在具有线性等待成本的 \(M/GI/1\) 排队系统中，我们有 \(H(\lambda, \mu) = \lambda G(\lambda, \mu) = h \cdot \text{E}[L(\lambda, \mu)] = f(\rho)\)，其中

```
f(\rho) = h \left[ \rho + \frac{\rho^2 \beta}{1 - \rho} \right].
```

这里 \(\beta := \text{E}[\boldsymbol{S}^2]/2\)，其中 \(\boldsymbol{S}\) 是客户带到系统中的通用随机工作量。（我们假设 w.l.o.g. \(\text{E}[\boldsymbol{S}] = 1\)。）

长期问题的边际经济分析表明，我们应将 \(U'(\lambda)\) 解释为需求曲线，将 \(C'(\lambda)\) 解释为服务设施的供给曲线（参见第 2 章第 2.4 节中关于短期问题的分析）。因此，我们看到我们的示例具有向下倾斜的供给曲线。也就是说，如果服务率 \(\mu\) 是设计变量，并且服务（容量）成本是 \(\mu\) 的线性函数，那么在同时考虑等待成本和容量成本时，服务设施相对于不断增加的负载 \(\lambda\) 表现出规模经济。

当需求曲线和供给曲线都向下倾斜时，它们可能在不止一个点相交。也就是说，等式 \(U'(\lambda) = C'(\lambda)\) 可能有多个解。图 5.4 说明了可能发生的情况。

\(\phi'(\lambda) = 0\) 的解是需求曲线（\(U'(\lambda)\) 的图）和供给曲线（\(C'(\lambda)\) 的图）相交的点。在这些点中，有些是目标函数 \(\phi(\lambda)\) 的相对极大值（由方形表示），有些是相对极小值（由圆形表示）。当然，只有一个点可以是 \(\phi(\lambda)\) 所寻求的全局最大值。

应当注意，图 5.4 中与需求曲线相关的价值分布具有双峰密度，这大致对应于两类具有明显不同价值分布的客户的情况。

示例 2 我们现在提供一个简单的具体示例，其中一阶条件要么有多个解，要么最优解位于可行区域的边界上。考虑一个 M/M/1 排队系统，其中潜在客户以固定速率 \(\lambda\) 到达，具有线性等待成本，且客户价值分布在区间 \(S = [d, a]\) 上呈均匀分布，其中 \(0 \le d < a < \infty\)。也就是说，\(F(x) = 0, x < d; F(x) = (x - d)/(a - d), d \le x < a; F(x) = 1, x \ge a\)。在此情况下，可以轻易验证

\(U'(\lambda) = F^{-1}(\lambda|\Lambda) = [d\lambda + \alpha(\Lambda - \lambda)]/\Lambda \quad ,\)

目标函数 \(\phi(\lambda)\) 的成本分量 \(C(\lambda)\) 由以下给出

\(C(\lambda) = h\lambda/(\mu(\lambda) - \lambda) + c\mu(\lambda) \quad , \quad (5.33)\)

其中 \(\mu(\lambda) = \lambda + (\lambda h/c)^{1/2}\)。将 \(\mu(\lambda)\) 代入（5.33）并对 \(\lambda\) 求导，我们得到

\(C'(\lambda) = c + (hc/\lambda)^{1/2} .\)

回想一下，内部最大值的一阶必要条件的解由 \((\lambda, \mu(\lambda))\) 给出，其中 \(\lambda\) 是 \(U'(\lambda) = C'(\lambda)\) 的解，也就是说，需求曲线和供给曲线相交的点。我们考虑两种情况。

### 情况 1：\(d \le c + (hc/\Lambda)^{1/2}\)

在这种情况下，需求曲线和供给曲线在 \([0, \Lambda]\) 中可能完全不相交。如果对于所有 \(0 \le \lambda \le \Lambda\) 都有 \(U'(\lambda) < C'(\lambda)\)，则会发生这种情况，此时 \(\lambda^* = \mu^* = 0\)。否则，方程 \(U'(\lambda) = C'(\lambda)\) 在 \([0, \Lambda]\) 中恰好有两个解，我们将其表示为 \(\lambda^1\) 和 \(\lambda^2\)，其中 \(0 < \lambda^1 < \lambda^2 \le \Lambda\)。这些是 \([0, \Lambda]\) 中需求曲线和供给曲线的两个交点，如图 5.5 所示。

其中较小的 \(\lambda^1\) 是 \(\phi(\lambda)\) 的相对极小值（此时 \(\phi(\lambda) < 0\)）。较大的 \(\lambda^2\) 是相对极大值，当且仅当 \(\phi(\lambda^2) \ge 0\) 时，它才是 \(0 \le \lambda \le \Lambda\) 上的全局最大值 \(\lambda^*\)。（否则，\(\lambda^* = 0\)。）

### 情况 2：\(d > c + (hc/\Lambda)^{1/2}\)

在这种情况下，方程 \(U'(\lambda) = C'(\lambda)\) 在 \([0, \Lambda]\) 中恰好有一个解，我们将其表示为 \(\lambda^1\)，其中 \(0 < \lambda^1 < \Lambda\)。这是 \([0, \Lambda]\) 中需求曲线和供给曲线的唯一交点，如图 5.6 所示。

它是目标函数 \(\phi(\lambda)\) 的相对极小值，并且再次产生负值 \(\phi(\lambda^1) < 0\)。如果 \(\phi(\Lambda) \ge 0\)，则 \(\phi(\lambda)\) 的全局最大值 \(\lambda^*\) 出现在 \(\Lambda\) 处。否则，\(\lambda^* = 0\)。

因此，我们有一个示例，其中唯一解 \((\lambda^1, \mu(\lambda^1))\) 到



![](img/704c4163085b3594b6cf3b05535f948a_217_0.png)

图 5.5 服从均匀分布 $[d, a]$ 的长期需求与供给曲线，情况 1

![](img/704c4163085b3594b6cf3b05535f948a_217_1.png)

图 5.6 服从均匀分布 $[d, a]$ 的长期需求与供给曲线，情况 2

\(f(\lambda,\mu)\) 的内部极大值的一阶必要条件实际上是一个局部极小值，并使目标函数取得负值。所寻求的全局最大值 \((\lambda^*,\mu^*)\) 始终出现在可行域的边界上。

**注释 7.** 请注意，确定性奖励的情况（对应于线性效用函数）是均匀价值分布在 \(d \to a\) 时的极限情况。我们在第 1 章中介绍了这个示例，当时我们关注的是情况 2。在此情况下，供给曲线和需求曲线在可行域内部恰好交于一点，\(\{\lambda : 0 < \lambda < \Lambda\}\)。该点是目标函数 \(\phi(\lambda)\) 的全局最小值。全局最大值出现在某个极端点，\(\lambda = 0\) 或 \(\lambda = \Lambda\)。我们将在下文第 5.5.2.3 节中再次讨论线性效用函数的情况，在那里我们将使用一种替代方法，使我们能够将此结果扩展到凹服务成本函数 \(c(\mu)\)。

在下一小节中，我们将进一步考察 \(d = 0\) 时服从均匀价值分布的 \(M/M/1\) 模型。我们在那里的兴趣在于计算长期问题的最优解 \((\lambda^*,\mu^*)\) 的迭代算法。

##### 5.5.2.2 动态自适应算法

回顾在长期问题中，我们试图找到 \(\lambda\) 的值，记为 \(\lambda^*\)，以在 \(0 \le \lambda \le \Lambda\) 范围内最大化目标函数 \(\phi(\lambda) = U(\lambda) - C(\lambda)\)。内部极大值 \(0 < \lambda^* < \Lambda\) 的一阶必要条件由 \(\phi'(\lambda) = U'(\lambda) - C'(\lambda) = 0\) 给出，在此情况下简化为：

```
\(a(1-\lambda/\Lambda) = c + (ch/\lambda)^{1/2} .\) (5.34)
```

当 \(d = 0\) 时，情况 2 不会发生。如前一节所见，在情况 1 中，该方程在可行域 \(0 \le \lambda \le \Lambda\) 内要么无解，要么有两个解。图 5.7 说明了存在两个解 \(\lambda^1\) 和 \(\lambda^2\) (\(0 < \lambda^1 < \lambda^2 < \Lambda\)) 的情况，即 (5.34) 的两个解。

对于 \(\lambda^*\) 的数值计算，存在多种迭代方案。我们将关注一类利用使用设施的客户寻求均衡行为的方案。为了激励这些方案，我们将再次考虑问题的离散时间动态版本，如我们在短期问题中所做的（参见第 2 章和第 3 章）。

假设系统在一系列时间段内运行，标记为 \(n = 0, 1, ...\)。在时间段 \(n\) 期间，到达率固定为特定值 \(\lambda_n\)，并假设每个时间段持续足够长的时间，使系统能够达到稳态（近似）。在时间段 \(n\) 开始时，系统运营者将服务率固定为

```
\(\mu_n = \mu(\lambda_n) = \lambda_n + (\lambda_n h/c)^{1/2} ;\) (5.35)
```

也就是说，\(\mu_n\) 是与到达率 \(\lambda_n\) 相关联的 \(\mu\) 的最优值。接下来，系统运营者选择一个过路费 \(\delta\) 以在时间段 \(n\) 期间收取入场费。过路费 \(\delta\)、到达率 \(\lambda_n\) 和服务率 \(\mu_n\) 共同使得每位客户在时间段 \(n\) 期间的成本等于 \(h/(\mu_n - \lambda_n) + \delta\)。客户对这一感知成本做出集体反应，通过调整下一时段的到达率，使该成本与单位时间收到的边际价值相等。也就是说，\(\lambda_{n+1}\) 是方程 \(a(1 - \lambda_{n+1}/A) = h/(\mu_n - \lambda_n) + \delta\) 在 \([0, A]\) 中的唯一解。（请注意，该算法对应于第 3 章第 3.3 节中提出的松弛离散时间算法的极端情况 \(\omega = 1\)。这有时被称为 _最佳响应_.）

现在，如果 \((\lambda_n, \mu_n)\) 是最优对 \((\lambda^*, \mu^*)\)，那么最优到达率 \(\lambda_{n+1} = \lambda^*\) 可以通过向进入的客户收取最优过路费 \(\delta = c\) 来诱导（参见注释 5）。因此，系统运营者在每个时间段 \(n\) 设置 \(\delta = c\) 是合理的。于是，\(\lambda_{n+1}\) 是方程

\(a(1 - \lambda_{n+1}/A) = h/(\mu_n - \lambda_n) + c \ . \quad (5.36)\)

在 \([0, A]\) 中的唯一解。

如果 \(\lambda_{n+1} = \lambda_n\)，则由 (5.35) 和 (5.36) 可知，\((\lambda_n, \mu_n)\) 同时满足最优对 \((\lambda^*, \mu^*)\) 的两个一阶条件 (5.24) 和 (5.25)。如果 \(\lambda_{n+1} \neq \lambda_n\)，则将 \(n\) 替换为 \(n+1\) 并重复该过程。

该算法是否收敛？如果是，是否收敛到 (5.34) 的正确解？要回答这些问题，首先考虑情况 \(\lambda^2 < \lambda_0 \le A\)。假设我们处于迭代 \(n \ge 0\)，且 \(\lambda^2 < \lambda_n \le A\)。由于 \(a(1 - \lambda/A)\) 关于 \(\lambda\) 单调不增，且 \(c + (ch/\lambda_n)^{1/2} > a(1 - \lambda_n/A)\)，由 (5.34) 和 (5.35) 可得 \(\lambda^2 < \lambda_{n+1} < \lambda_n\)。因此，序列 \(\lambda_n, n = 0, 1, \dots\) 收敛到一个极限 \(\hat{\lambda} \ge \lambda^2\)。假设 \(\hat{\lambda} > \lambda^2\)。那么，取 \(\lambda_0 = \hat{\lambda}\)，上述在 \(n=0\) 时的论证意味着 \(\lambda^2 < \lambda_1 < \lambda_0\)。现在考虑原始序列，它从上方收敛到 \(\hat{\lambda}\)。通过选择足够大的 \(n\)，我们可以确保 \(\lambda_n\) 任意接近 \(A\)。由于 (5.34) 中出现的函数是连续的，我们得出结论：对于足够大的 \(n\)，\(\lambda_{n+1} < \tilde{\lambda}\)。但这与我们假设的序列 \(\lambda_n, n=0,1,\dots\) 收敛到 \(\lambda > \lambda^2\) 相矛盾。因此，它必须收敛到 \(\lambda^2\)。

类似的论证表明，对于情况 \(\lambda^1 < \lambda_0 < \lambda^2\)，序列 \(\lambda_n, n=0,1,\dots\) 是单调非递减的，并收敛到 \(\lambda^2\)。最后，如果 \(0 < \lambda_0 < \lambda^1\)，则序列 \(\lambda_n, n=0,1,\dots\) 收敛到 0。图 5.8 说明了这些情况中的每一种。

我们描述的算法有两种不同的解释。一方面，我们可以想象这样一种情况：尚未投入运营的设施的设计者希望找到最优服务容量 \(\mu^*\)。设计者了解客户的效用函数 \(U(\lambda)\) 以及等待成本系数 \(h\) 和服务成本系数 \(c\)。然后，该算法可以作为离线迭代技术用于寻找 \(\mu^*\)。另一方面，假设设施设计者（或运营者）不知道客户的效用函数。那么，该算法可以在线自适应地用于寻找 \(\mu^*\)。在此情况下，上述描述的动态场景对系统从一个时段到下一个时段的实际演化提供了粗略描述，其中“时段”是足够长的时间间隔，使得系统能够（近似）达到稳态，并且在此期间到达率和服务率保持不变。

支撑该算法这种解释的一个隐含假设是，设施运营者能够在每个时段开始时调整服务率。也就是说，每当到达率变化时，服务率都可以改变。在实践中，这可能不是一个可行的替代方案。例如，在计算机系统的应用中，更改服务率可能对应于用一台计算机替换另一台计算机。





如果无法如此频繁地更改服务率怎么办？举个极端例子，假设设施运营商为第 \(n\) 期选择了服务率 \(\mu_n\)，经过足够长的时间，在下一次更改服务率的机会到来之前，已达到新的平衡到达率。那么 \(\lambda_{n+1}\) 满足

\[
a(1 - \lambda_{n+1}/\Lambda) = h/(\mu_n - \lambda_{n+1}) + c . \quad (5.37)
\]

也就是说，\(\lambda_{n+1}\) 是与服务率 \(\mu = \mu_n\) 和通行费 \(\delta = c\) 相关的平衡到达率。因此，第 2 章第 2.4.1 节的分析和结果适用。特别是，\(\lambda_{n+1}\) 是稳定平衡的充要条件是 \(\mu_n > [(a - c)/a]\Lambda\)。如果对于某些 \(n\)，\(\lambda_{n+1}\) 不稳定，那么在服务率更改为 \(\mu_n = \mu(\lambda_n)\) 之后，到达率将不会收敛到新的平衡值 \(\lambda_{n+1}\)，因此我们提出的用于寻找最优对 \((\lambda^*, \mu^*)\) 的自适应动态方案将不起作用。

请注意，即使 \(\mu_0 > [(a - c)/a]\Lambda\)，在算法经过多次迭代后，也可能出现 \(\mu_n \le [(a - c)/a]\Lambda\)，导致算法在此次迭代之后无法收敛。例如，如果 \(\lambda^* = \lambda^2\) 且 \(\mu(\lambda^2) \le [(a - c)/a]\Lambda\)，就会出现这种情况。反之，如果 \(\lambda^* = \lambda^2\) 且 \(\mu(\lambda^2) > [(a - c)/a]\Lambda\)，则只要 \(\lambda_0 > \lambda^2\)，算法将始终收敛到 \(\lambda^* = \lambda^2\)。下一个定理（证明见 Stidham [187]）给出了使此成立的充分条件。

### 定理 5.7 假设

\[
a > 2c + (h/2\Lambda)[1 + (1 + 8c\Lambda/h)^{1/2}] . \quad (5.38)
\]

则所提出的修改算法将收敛到 \(\lambda^*\)，前提是 \(\lambda_0 > \lambda^2\)。

### 证明。

根据前面的说明，我们只需证明 \(\mu(\lambda^*) > N' = [(a - c)/a]\Lambda\)。设 \(\delta\) 为方程 \(\mu(\lambda) = \Lambda + (\lambda h/c)^{1/2} = \Lambda'\) 在 \([0, \Lambda']\) 上的唯一解。

也就是说，\(\lambda = \Lambda' - (h/2c)[(1 + 4c\Lambda'/h)^{1/2} - 1]\)。要证明 \(\mu(\lambda^2) > \Lambda'\)，只需证明 \(\lambda^2 > \lambda\)。但如果 \(c + (h/\lambda)^{1/2} < a(1 - \lambda/\Lambda)\)，或者等价地，如果

\((bh/\lambda)^{1/2} < (a'/\Lambda')(\Lambda' - \lambda) = (a'/\Lambda')(\lambda h/c)^{1/2},\)

即如果 \(\lambda/\Lambda' > c/a'\)。代入 \(\lambda\)，经过一些代数运算后，我们得到等价不等式

\(a' > c + (h/2\Lambda')[1 + (1 + 4c\Lambda'/h)^{1/2}] ,\)

这反过来等价于 (5.38)。

### 注释 8

对于长期问题，其中 \(\mu\) 以及 \(\lambda\) 和 \(\delta\) 均为设计变量，我们观察到，社会最优解可能不能由一阶必要（KKT）条件唯一地表征。KKT 条件通常有多个解，其中一些解可能不是相对极大值，并且可能产生负的目标函数值。事实上，我们举了一个例子，其中 KKT 条件有一个唯一的内部解，但实际上是一个带有负目标函数值的相对极小值。在这个例子中，全局最大值出现在可行域的边界上。

以具有线性等待成本且客户服务价值服从均匀分布的 M/M/1 排队模型为例，我们研究了一种用于寻找最优到达率和服务率的动态自适应算法的收敛性。如果每次到达率变化时都可以调整服务率，则该算法始终收敛到目标函数的一个相对极大值。否则，当且当服务率低于与平衡到达率稳定性相关的阈值时，算法将发散。

虽然我们的结果针对的是简单的排队模型，但它们说明了当到达率和服务率均为设计变量时，在服务设施的设计和运营中可能出现的经济行为类型。它们表明，在仅根据内部极大值的一阶必要条件应用经济洞察时需要谨慎。例如，对服务设施的经济分析可能表明到达率处于平衡状态且服务率对该到达率是最优的，然而这一对到达率和服务率甚至可能不是局部最优，更不用说全局最优了。

##### 5.5.2.3 线性效用函数：极点解的最优性

在本节中，我们将注意力限制在效用函数为线性的特殊情况：\(U(\lambda) = r \cdot \lambda\)。在这种情况下，我们能够将上述针对线性服务成本函数的一些结果扩展到凹服务成本函数 \(c(\mu)\)。特别是，我们表明社会最优的目标函数通常不是凹的，并且社会最优对 \((\lambda^*, \mu^*)\) 可能出现在可行域的极点上。社会优化问题现在采用以下形式

```
max \( \mathcal{U}(\lambda, \mu) := r \cdot \lambda - \lambda G(\lambda, \mu) - c(\mu) \)
s.t. \( 0 \le \lambda < \mu \le \bar{\mu} \).
(5.39)
```

请注意，我们假设 \(\mu\) 的可行域为 \([0, \bar{\mu}]\)，其中 \(\bar{\mu} \le \infty\)。我们还做出以下假设。

### 假设 2

服务成本 \(c(\mu)\) 是 \(\mu \in [0, \bar{\mu}]\) 上的一个凹函数，且严格递增、可微。

### 假设 3

单位时间的等待成本 \(H(\lambda, \mu) = \lambda G(\lambda, \mu)\) 采用以下形式

```
\( H(\lambda, \mu) = f(\lambda/\mu) \ ,\)
```

其中 \(f(\rho)\) 是 \(\rho \in [0, 1)\) 上的一个凸函数，且严格递增、可微，满足 \(f(0) = 0\)、\(\lim_{\rho \to 1} f(\rho) = \infty\)，并且当 \(\rho \ge 1\) 时 \(f(\rho) = \infty\)。

请注意，在假设 2 中，我们偏离了默认假设 \(c(\mu)\) 为凸函数的情况。回顾，假设 3 适用于许多具有线性等待成本函数的排队系统，其中 \(\lambda\) 和 \(\mu\) 是比例因子，例如，具有线性等待成本函数的稳态 \(M/GI/1\) 排队系统。（参见第 5.1 节的注释 1。）

对于给定的 \(\mu\) 值，设 \(\lambda(\mu)\) 表示最大化社会优化目标函数 \(\mathcal{U}(\lambda, \mu)\) 的 \(\lambda\) 值。设 \(\mu_0\) 为方程 \(r = G(0, \mu)\) 的唯一解。那么对于 \(0 \le \mu \le \mu_0\)，有 \(\lambda(\mu) = 0\)。对于 \(\mu > \mu_0\)，\(\lambda(\mu)\) 最大化函数 \(r \cdot \lambda - f(\lambda/\mu)\)，因此是最优性条件

```
r = \left(\frac{1}{\mu}\right) f'(\lambda/\mu) \qquad (5.40)
```

的唯一解。

设 \(\psi(\mu) := \mathcal{U}(\lambda(\mu), \mu), \mu \in [0, \bar{\mu}]\)。则
\(\psi(\mu) = r \cdot \lambda(\mu) - f(\lambda(\mu)/\mu) - c(\mu) .\)

下一个定理表明 \(\psi(\mu)\) 不是凹函数。事实上，它是 \(\mu\) 的凸函数，因此在 \(\mu\) 的可行域边界处取得其最大值。

### 定理 5.8

目标函数 \(\psi(\mu) = \mathcal{U}(\lambda(\mu), \mu)\) 在 \(\mu \ge 0\) 上是凸函数。因此，社会最优对 \((\lambda^*, \mu^*)\) 要么是 \((0, 0)\)，要么是 \((\lambda(\bar{\mu}), \bar{\mu})\)。

### 证明

对 \(\psi(\mu)\) 关于 \(\mu\) 求导得到
\[
\begin{aligned}
\psi'(\mu) &= r \cdot \lambda'(\mu) - f'(\lambda/\mu) \left( \frac{\lambda'(\mu)}{\mu} \right) - f'(\lambda/\mu) \left( \frac{-\lambda(\mu)}{\mu^2} \right) - c'(\mu) \\
&= f'(\lambda/\mu) \left( \frac{\lambda(\mu)}{\mu^2} \right) - c'(\mu) \\
&= \left( \frac{\lambda(\mu)}{\mu} \right) r - c'(\mu) .
\end{aligned}
\]

第二个和第三个等号均源自 (5.40)。设 \(\rho(\mu) := \lambda(\mu)/\mu\)。因此有
\(\psi'(\mu) = \rho(\mu) r - c'(\mu) .\)

由 (5.40) 可知，\(\rho(\mu)\) 是方程 \(r\mu = f'(\rho(\mu))\) 的唯一解。

由于 \(f'(\cdot)\) 是非递减的，\(\rho(\mu)\) 在 \(\mu\) 中是非递减的。这一事实，加上 \(c(\mu)\) 是凹函数的假设，意味着 \(\psi'(\mu)\) 在 \(\mu\) 中是非递增的，即 \(\psi(\mu)\) 在 \(\mu\) 中是凸函数。

### 注释 9

需要注意的是，由于 \(\psi(\mu)\) 是 \(\mu\) 的严格凸函数，因此至多存在一个内部点 \(\mu = \tilde{\mu} \in (0, \bar{\mu})\)，使得 \(\psi'(\mu) = 0\)。此时，对 \((\lambda(\tilde{\mu}), \tilde{\mu})\) 将求解社会最优的必要 KKT 条件。但实际上，\(\tilde{\mu}\) 将是 \(\psi(\mu)\) 的全局最小值，而非最大值。不仅如此，社会的目标函数



优化将在 $(\lambda(\bar{\mu}), \bar{\mu})$ 处取负值。我们在第 1 章第 1.3 节中见过这种现象的示例。

上述结果适用于线性效用函数中奖励参数 $r$ 的所有值，但它们需要假设 2 和 3。我们现在表明，在弱假设下，极点解 $(0, 0)$ 对于足够小的 $r$ 始终是最优的。

**假设 4** 服务成本 $c(\mu)$ 满足以下渐近条件：

\(\liminf_{\mu \to \infty} \frac{c(\mu)}{\mu} > 0 . \quad (5.41)\)

假设 4 表示 $c(\mu)$ 渐近地至少线性增长。当 $c(\mu)$ 为凸时，此假设平凡成立。当 $c(\mu)$ 为凹时，它可能成立，但不一定成立。请注意，对 $\mu$ 的有界上界 $\bar{\mu}$ 的情况可以通过对 $\mu > \bar{\mu}$ 设置 $c(\mu) = \infty$ 来处理，这意味着当 $\bar{\mu} < \infty$ 时，假设 4 自动满足。

**定理 5.9** 假设假设 4 成立。则存在 $r_0 > 0$，使得对于 $0 \le r \le r_0$，线性效用函数问题（由 (5.39) 给出）的社会最优到达率和服务率为 \(\lambda^* = \mu^* = 0\)，其中效用函数为 \(U(\lambda) = r \cdot \lambda\)。

**证明** 将参数 $r$ 视为自变量，令 $\mu_0(r)$ 表示以下方程的唯一解：

$r = G(0, \mu) .$

令 $\lambda(\mu)$ 表示与服务率 $\mu$ 对应的社会最优 $\lambda$ 值。则 $\lambda(\mu)$ 是最优性条件的唯一解：

$r \le G(\lambda, \mu) + \lambda \frac{\partial}{\partial \lambda} G(\lambda, \mu) ,$
$r = G(\lambda, \mu) + \lambda \frac{\partial}{\partial \lambda} G(\lambda, \mu) \quad \text{if } \lambda > 0 .$

由于 $G(0, \mu)$ 在 $\mu$ 中严格递减，因此对于 $0 \le \mu < \mu_0(r)$ 有 $\lambda(\mu) = 0$。此外，由于 $\lim_{\mu \to \infty} G(0, \mu) = 0$，我们有

\(\mu_0(r) \to \infty , \quad \text{as } r \to 0 .\)

令 \(\psi(\mu) := \max_{0 \le \lambda < \mu} \{ r \cdot \lambda - \lambda G(\lambda, \mu) - c(\mu) \} = r \cdot \lambda(\mu) - \lambda(\mu) G(\lambda(\mu), \mu) - c(\mu) .\)

对于 $0 \le \mu < \mu_0(r)$，有 $\psi(\mu) = -c(\mu) \le 0$，而对于 $\mu \ge \mu_0(r)$，

\(\psi(\mu) \le r \cdot \mu - c(\mu) .\)

但假设 4 意味着存在一个 $\underline{\mu}$，使得对于所有足够小的 $r$，当 $\mu \ge \underline{\mu}$ 时有 $c(\mu) \ge r \cdot \mu$。现在令 $r_0$ 足够小，使得该条件成立且 \(\mu_0(r_0) \ge \underline{\mu}\)。那么，对于所有 \(0 \le r \le r_0\)，当 \(\mu > 0\) 时都有 \(\psi(\mu) \le 0\)，因此 \(\mu^* = 0\)，进而 \(\lambda^* = \lambda(\mu^*) = 0\)。

#### 5.5.3 设施最优性

现在从希望最大化利润的设施运营商角度考虑该问题。入场费 \(\delta\) 和服务率 \(\mu\) 均为决策变量，到达率由个体优化客户的均衡条件确定。设施以单位时间收取的费用 \(\lambda\delta\) 的形式获得毛收入，并以单位时间 \(c(\mu)\) 的速率产生服务成本。因此，服务设施的利润为 \(\lambda\delta - c(\mu)\)。

给定 \(\delta\) 和 \(\mu \ge 0$，到达率 \(\lambda\) 是由方程 (5.6) 和 (5.7) 唯一确定的个体最优均衡到达率，我们在此为方便重写如下：

```
\(\delta + G(\lambda, \mu) - U'(\lambda) \ge 0\) ,
\(\delta + G(\lambda, \mu) - U'(\lambda) = 0\) , if \(\lambda > 0\) .
```

因此，利润最大化问题采用以下形式：

```
max \(\{\lambda, \mu, \delta\} \quad \mathcal{U}(\lambda, \mu, \delta) := \lambda\delta - c(\mu)\)
s.t. \(\delta + G(\lambda, \mu) - U'(\lambda) \ge 0\) ,
\(\delta + G(\lambda, \mu) - U'(\lambda) = 0\) , if \(\lambda > 0\) ,
\(\mu \ge 0\) , \(0 \le \lambda < \mu\) .
```

令 \(\mu_0 := \inf \{ \mu \ge 0 : U'(0) - G(0, \mu) > 0 \}\)。对于 \(0 \le \mu \le \mu_0\) 和任意 \(\lambda > 0\)，由约束条件可得 \(\delta = U'(\lambda) - G(\lambda, \mu) < U'(0) - G(0, \mu) \le 0\)。因此 \(\lambda \delta < 0\)，对于这样的可行解，有 \(\mathcal{U}(\lambda, \mu, \delta) \le \mathcal{U}(0, \mu, \delta^*) = -c(\mu) < 0 = \mathcal{U}(0, \delta', 0)\)，其中 \(\delta' \ge U'(0) - G(0, \mu)\)。因此，在 \(0 < \mu \le \mu_0\) 范围内，利润最大化的服务率为 \(\mu = 0\)（此时 \(\lambda = 0\)，通行费为 \(\delta'\)）。

接下来需要刻画 \(\mu > \mu_0\) 且 \(\lambda > 0\) 范围内的设施最优解。在此情况下，个体最优均衡约束当且仅当 \(\delta = U'(\lambda) - G(\lambda, \mu)\) 时成立。因此，在此范围内，利润最大化问题采用以下形式：

```
max \(\{\lambda, \mu, \delta\} \quad \mathcal{U}(\lambda, \mu, \delta) = \lambda\delta - c(\mu)\)
s.t. \(U'(\lambda) - G(\lambda, \mu) = \delta\) ,
\(\mu \ge \mu_0\) , \(0 < \lambda < \mu\) .
```

将 \(\delta\) 代入目标函数，得到 \(\mu\) 限制在 \((\mu_0, \infty)\) 时问题的以下等价形式：

```
\(\max_{(\lambda, \mu, \delta)} \lambda U''(\lambda) - \lambda G(\lambda, \mu) - c(\mu)\)
\(\text{s.t. } U'(\lambda) - G(\lambda, \mu) = \delta,\)
\(\mu > \mu_0, \quad 0 < \lambda < \mu.\)
```

由此可见，利润最大化问题采用与社会优化问题完全相同的形式，只是将效用函数 \(U(\lambda)\) 替换为 \(\lambda U''(\lambda)\)。（此时等式约束仅作为通行费 \(\delta\) 的定义。）

我们将设施优化问题的完整分析留给读者，采用上述用于社会优化问题的方法。我们在此指出，设施优化问题不仅面临与社会优化问题相关的所有困难（这些困难由目标函数成本部分 \(\lambda G(\lambda, \mu) + c(\mu)\) 的可能非凸性引起），还面临由 \(\lambda U''(\lambda)\) 的可能非凹性引起的额外复杂性。后者的复杂性在第 2 章中已详细讨论。

不过，值得一提的一点是，\(\lambda \to 0\) 时 \(\lambda U''(\lambda)\) 的行为对设施优化目标函数行为的影响，

```
\(\tilde{\mathcal{U}}(\lambda, \mu) := \lambda U''(\lambda) - \lambda G(\lambda, \mu) - c(\mu).\)
```

对于任何固定的 \(\mu\) 值，\(\lambda\) 值最大化 \(\tilde{\mathcal{U}}(\lambda, \mu)\) 当且仅当它最大化 \(\lambda U''(\lambda) - \lambda G(\lambda, \mu)\)。该问题在第 2 章第 2.1.3 节中已讨论。如果 \(\lambda \to 0\) 时 \(\lambda U''(\lambda) \to 0\)，则寻找最大化值 \(\lambda\) 的过程可以局限于 \(\lambda\) 可行区域的内部，即 \((0, \mu)\)。在此情况下，\(\lambda\) 必须满足一阶必要条件，

```
\(U'(\lambda) + \lambda U''(\lambda) - G(\lambda, \mu) - \lambda G'(\lambda, \mu) = 0.\) (5.42)
```

如上所述，如果 \(\lambda U''(\lambda)\) 不是凹的，则该方程可能有多个解，其中一些是局部极大值或极小值，且只有一个可以是全局最大值。

假设 \(\lambda \to 0\) 时 \(\lambda U''(\lambda) \to \kappa\)，其中 \(0 < \kappa < \infty\)。在此情况下，\(\tilde{\mathcal{U}}(\lambda, \mu)\) 在 \(\lambda = 0\) 处不连续，因为（按惯例）\(\tilde{\mathcal{U}}(0, \mu) = -c(\mu)\)，而 \(\tilde{\mathcal{U}}(0+, \mu) = \kappa - c(\mu) > \tilde{\mathcal{U}}(0, \mu)\)。对于特定的 \(\mu > 0\)，我们必须将 \(\tilde{\mathcal{U}}(0+, \mu)\) 与满足最优性条件 (5.42) 的每个正值 \(\lambda\) 处的 \(\tilde{\mathcal{U}}(\lambda, \mu)\) 进行比较。（再次参见第 2 章第 2.1.3 节。）

最后，假设 \(\lambda \to 0\) 时 \(\lambda U''(\lambda) \to \infty\)。那么，对于任何 \(\mu > 0\)，利润最大化的设施服务运营商可以通过选择任意小的到达率 \(\lambda\)（或等价地，收取任意大的通行费 \(\delta\)）来实现任意大的利润。由于只要 \(\mu > \lambda\)，无论 \(\mu\) 的值如何都可以这样做，因此存在一系列 \(\lambda\) 和 \(\mu\) 的值，其中 \(0 < \lambda < \mu\)，趋近于零，沿着该序列设施运营商可以获得越来越大的利润，且在极限时利润等于 \(\infty\)。





### 5.6 尾注

Dewan 和 Mendelson [54] 在组织内计算机设施模型的背景下，考虑了到达率和服务率的联合选择。他们引入了长期问题（选择服务率）和短期问题（选择到达率）之间的区别。

### 5.2.2 节

如前在第 1 章中所述，最优服务率问题由 Hillier [93] 在稳态 M/M/1 排队系统的确定性奖励和线性等待成本函数背景下提出。最近的参考文献是 George and Harrison [73]，它将最优设计问题的解与相应的最优控制问题的解进行了比较，在该问题中，服务率可以取决于系统中的客户数量。

### 5.4.3 节

关于非线性规划理论的参考文献，参见，例如，Bazaraa 等人 [16]。

### 5.5.2 节

本节内容主要基于 Stidham [187]。Dewan 和 Mendelson [54] 显然是第一个观察到（在线性服务成本函数的背景下）方程 (5.27) 在社会最优解中成立，前提是方程 (5.26) 得到满足。也就是说，向客户收取的最优入场费等于提高服务率的边际成本，Dewan 和 Mendelson 将其称为“分配固定成本”。

### 5.5.2.1 节

关于次模性及其性质的参考文献，参见，例如，Topkis [192] 和 Heyman 和 Sobel [92]。

### 5.5.2.2 节

Masuda 和 Whang [142] 分析了在 Jackson 排队网络中选择最优到达率和服务率的问题。他们的论文可以被视为将本节的 M/M/1 模型扩展到排队网络。

## 多设施排队系统：并行队列

在本章中，我们展示了前几章中介绍的一些模型和技术如何扩展到多设施排队系统：特别是，由一个或多个到达过程供给的并行服务设施组成的系统。此类系统是排队网络的最简单示例，这也将是接下来两章的主题。

我们从（6.1 节）开始，研究一个由 n 个并行设施组成的系统，其中到达率是决策变量。我们所有模型的起点是竞争均衡到达率集合，对于给定的入场费或通行费集合，当客户是个体优化者时会出现这种集合。然后，我们考察设施运营商如何选择通行费以实现各种目标，包括社会最优和设施最优（利润最大化）。对于后一种标准，我们既考察合作情况（设施运营商共同行动以最大化总利润），也考察竞争情况（设施运营商独立行动，各自以最大化相关设施利润为目标）。

下一个主题（6.2 节）涉及服务率为决策变量且到达率固定的情况。最后（6.3 节）我们考虑一个模型，其中到达率（和/或通行费）以及设施的服务率都是决策变量。

### 6.1 最优到达率

在本节中，我们介绍了一个用于选择并行设施系统到达率的通用模型。该模型是第 2 章中引入的通用单设施模型的多设施版本。它也是第 1 章第 1.5 节中引入的简单并行设施模型的推广。本章稍后我们将重新审视此模型以及其他可获得到达率显式解的特殊情况。

与第 1 章第 1.5 节中引入的模型一样，我们考虑一个具有 n 个独立并行队列的系统，具有固定服务率和可变到达率，\(\lambda_j, j \in J := \{1, ..., n\}\)。然而，现在总到达率 \(\lambda = \sum_{j \in J} \lambda_j\) 是一个决策变量，如同第 2 章的单设施模型一样。\(\lambda_j\) 的可行值集合表示为 \(A_j\)。我们的默认假设是 \(A_j = [0, \infty), j \in J\)。当总到达率为 \(\lambda\) 时，系统每单位时间获得效用 \(U(\lambda)\)。如常，我们假设 \(U(\lambda)\) 在 \(\lambda \ge 0\) 时是非递减、可微且凹的。

与第 1 章中引入的并行设施模型不同，每个客户的等待成本可能因设施而异，不再要求是设施等待时间的线性函数。如同第 2 章的通用单设施模型一样，我们假设在每个设施中，每个客户的平均等待成本是该设施到达率的函数。对于给定的到达率 \(\lambda_j\)，设 \(G_j(\lambda_j)\) 表示设施 j 中一个作业的平均等待成本，对问题期间到达的所有客户进行平均。我们对每个 \(G_j(\lambda_j)\) 作出与单设施模型相同的假设；我们在此重复它们以便于参考。

我们假设 \(G_j(\lambda_j)\) 取值在 \([0, \infty]\) 中，并且在 \(\lambda_j \in A_j\) 时是严格递增且可微的。我们允许 \(G_j(\lambda_j)\) 取无穷值，以容纳例如服务率为 \(\mu_j\) 的单服务器系统，在该系统中通常当 \(\lambda_j \ge \mu_j\) 时有 \(G_j(\lambda_j) = \infty\)。

例如，在无限时间周期的情况下，可能有

\(G_j(\lambda_j) = E[h_j(\mathbf{W}_j(\lambda_j))] \quad , \quad (6.1)\)

其中 \(h_j(t)\) 是在设施 j 花费时间长度 t 的作业所发生的等待成本，而对于每个 \(\lambda_j \ge 0\)，\(\mathbf{W}_j(\lambda_j)\) 是由 \(\lambda_j\) 诱导的排队系统中系统内的稳态随机等待时间。

设 \(H_j(\lambda_j) = \lambda_j G_j(\lambda_j)\)：设施 j（\(j \in J\)）每单位时间的平均等待成本。我们假设 \(H_j(\lambda_j)\) 在 \(\lambda_j \ge 0, j \in J\) 时是凸的。

还可能有一项入场费（或通行费）\(\delta_j\)，对每个加入设施 j（\(j \in J\)）的客户收取。

如常，决策问题的解取决于谁在做决策以及使用什么标准。决策可以由个体客户做出，每个客户只关心自己的净效用（个体最优），也可以由客户整体的代理人做出，该代理人可能有兴趣最大化所有客户的总净效用（社会最优），或者由有兴趣最大化利润的系统运营商做出（设施最优）。

### 6.1.1 个体最优到达率

如同单设施模型，一个自然的起点是个体最优到达率的概念。在此情况下（粗略地说），到达率的选择是为了使每个被使用的设施的每单位时间边际效用与全价格（入场费与等待成本之和）相平衡。

将总到达率 \(\lambda\) 的决策与每个设施 j 的到达率 \(\lambda_j\) 的决策分开是有用的。如同单设施模型，总到达率是通过将边际效用与入场全价格 \(\pi(\lambda)\) 相等来找到的。确定 \(\pi(\lambda)\) 的适当值比单设施模型更复杂；我们将稍后处理这个问题。暂时，我们只是假设（如常）\(\pi(\lambda)\) 在 \(\lambda\) 中是严格递增的，并且 \(\lim_{\lambda \to \infty} (U'(\lambda) - \pi(\lambda)) < 0\)。（我们将看到这些属性在当前模型中对 \(\pi(\lambda)\) 成立。）因此，整个系统的均衡到达率 \(\lambda^*\) 满足均衡方程，

\[
U'(\lambda) = \pi(\lambda) ,
\]

如果该方程在 \(A = [0, \infty)\) 中有解。当且仅当 \(U'(0) \ge \pi(0)\) 时才会发生这种情况。如果 \(U'(0) < \pi(0)\)，则没有用户有加入的动机，我们设置 \(\lambda^* := 0\)。如果 \(U'(0) \ge \pi(0)\)，则该方程在 \(A\) 中有唯一解。因此我们有

- \(U'(\lambda) \le \pi(\lambda) , \text{and } \lambda \ge 0 ,\)
- \(U'(\lambda) = \pi(\lambda) , \text{if } \lambda > 0 .\)

这些是唯一确定个体最优到达率 \(\lambda^*\) 的均衡条件。等价的均衡条件如下：

- \(\pi(\lambda) - U'(\lambda) \ge 0 ,\)
- \(\lambda \ge 0 ,\)
- \(\lambda(\pi(\lambda) - U'(\lambda)) = 0 .\)

请注意，如果我们知道全价格函数 \(\pi(\lambda)\)，那么找到总体均衡到达率 \(\lambda^*\) 的过程与单设施模型相同。

仍需展示如何在并行设施的情况下计算 \(\pi(\lambda)\) 以及刻画每个设施 \(j \in J\) 的均衡到达率 \(\lambda_j^*\)。当然，如果 \(\lambda^* = 0\)，则对所有 \(j \in J\) 有 \(\lambda_j^* = 0\)。假设 \(\lambda^* > 0\)，在这种情况下 \(\lambda^*\) 是 \(U'(\lambda) = \pi(\lambda)\) 的唯一解。现在，对于给定的总到达率 \(\lambda\)，让我们考虑加入系统的边际用户的行为。在均衡时，这样的用户将选择前往提供最小全价格的设施，这意味着

\[
\pi(\lambda) = \min_{j \in J} \{ \delta_j + G_j(\lambda_j) \} 。
\]

如果相反，一个价格较大的设施有正流量，那么这样的解不能是均衡，因为有动机将部分流量转移到实现最小价格的设施。因此，\(\lambda_j^* > 0\) 仅当 \(\delta_j + G_j(\lambda_j) = \pi(\lambda)\) 时成立。

我们可以将这些观察总结如下。流量分配 \((\lambda_j, j \in J)\) 是个体最优的（并表示为 \((\lambda_j^*, j \in J)\)），当且仅当

- \(U'(\lambda) \le \pi , \quad (6.2)\)
- \(\lambda(\pi - U'(\lambda)) = 0 , \quad (6.3)\)
- \(\sum_{j \in J} \lambda_j = \lambda , \quad (6.4)\)
- \(G_j(\lambda_j) + \delta_j \ge \pi , j \in J , \quad (6.5)\)
- \(\lambda_j(G_j(\lambda_j) + \delta_j - \pi) = 0 , j \in J , \quad (6.6)\)
- \(\lambda_j \ge 0 , j \in J . \quad (6.7)\)





与条件 (6.2) 和 (6.7) 共同，互补松弛条件 (6.3) 确保要么 (i) 总流量 \(\lambda\) 为正且边际效用 \(U'(\lambda)\) 等于价格 \(\pi\)，要么 (ii) \(\lambda = 0\) 且 \(U'(\lambda) \le \pi\)。与条件 (6.5) 和 (6.7) 共同，互补松弛条件 (6.6) 确保 \(\pi = \min_{j \in J} (\delta_j + G_j(\lambda_j))\) 且只有价格最小的设施具有正流量。请注意，平衡解通常会有多个设施共享最小价格，因此具有正流量。

在继续之前，我们需要回答一个基本问题：平衡条件是否有唯一解？答案是“是的”，我们将通过证明平衡条件是具有凹目标函数和线性约束的相关极大化问题的（必要且充分）最优性条件来验证这一点。极大化问题如下：

\(\max_{\{\lambda, \lambda_j: j \in J\}} U(\lambda) - \sum_{j \in J} \int_0^{\lambda_j} (\delta_j + G_j(v)) dv\)
\(\text{s.t. } \sum_{j \in J} \lambda_j = \lambda,\)
\(\lambda_j \ge 0, j \in J.\)

由于目标函数在 \((\lambda, \lambda_j, j \in J)\) 中是共同凹的，\(KKT\) 条件是该问题全局最大值的必要且充分条件。这些条件有唯一解，并且容易验证它们与个体最优解的平衡条件 (6.2)-(6.7) 相同。

### 6.1.1.1 固定总到达率的个体优化

现在考虑总到达率 \(\lambda\) 固定的情况。到达率的分配 \(\lambda_j, j \in J\)，在约束 \(\sum_{j \in J} \lambda_j = \lambda\) 下，如果每个正到达率设施的全价相同（假设等于 \(\pi\)），且每个零到达率设施的全价至少为 \(\pi\)，则该分配为个体最优。更正式地，作为参数 \(\pi\) 的函数，令 \(\lambda_j^*(\pi), j \in J\) 表示平衡条件的唯一解，

\(\pi \le G_j(\lambda_j) + \delta_j, \lambda_j \ge 0, \quad (6.8)\)
\(\pi = G_j(\lambda_j) + \delta_j, \text{if } \lambda_j > 0. \quad (6.9)\)

如果选择 \(\pi\) 使得约束 \(\sum_{j \in J} \lambda_j^*(\pi) = \lambda\) 得到满足，则到达率 \(\lambda_j^*(\pi), j \in J\) 对于免费个体优化问题将是个体最优的。

请注意，当 \(\pi < G_j(0) + \delta_j\) 时 \(\lambda_j^*(\pi) = 0\)，且对于所有 \(j \in J\)，\(\lambda_j^*(\pi)\) 在 \(\pi \ge G_j(0) + \delta_j\) 时是连续且严格递增的。由此可知，\(\lambda^*(\pi) := \sum_{j \in J} \lambda_j^*(\pi)\) 在 \(\pi \ge \min_{j \in J} \{G_j(0) + \delta_j\}\) 时是连续且严格递增的。因此，固定总到达率 \(\lambda\) 的个体优化问题可以通过参数法求解：增加 \(\pi\) 直到约束 \(\lambda^*(\pi) = \sum_{j \in J} \lambda_j^*(\pi) = \lambda\)（唯一）得到满足。（回顾我们在第 1 章第 1.5 节中对并行稳态 \(M/M/1\) 设施系统（具有线性等待成本和零过路费）的特殊情况使用了这种参数方法。）

**备注 1** 请注意，当总到达率固定时，向每个过路费 \(\delta_j, j \in J\) 加上一个常数不会影响个体最优分配。结果仅是将同一个常数加到 (6.8) 和 (6.9) 的两边。当我们分析固定总到达率下的社会最优和设施最优分配，并考虑通过向个体优化客户收取适当过路费来实现此类分配时，这一观察将相关。（参见第 6.1.2.2 节和第 6.1.3.2 节。）

#### 6.1.2 社会最优到达率

现在让我们从社会优化的角度考虑这个问题。目标是选择系统到达率 \(\lambda\) 和每个设施 \(j \in J\) 的到达率 \(\lambda_j\)，以最大化单位时间的稳态预期净收益（效用减去等待成本）。因此，问题形式如下：

```
\(\begin{aligned} \max_{\{\lambda, \lambda_j: j \in J\}} \quad & U(\lambda) - \sum_{j \in J} \lambda_j G_j(\lambda_j) \\ \text{s.t.} \quad & \sum_{j \in J} \lambda_j = \lambda, \\ & \lambda_j \ge 0, \quad j \in J. \end{aligned} \quad (6.10)\)
```

请注意，入场费 \(\delta_j\) 不出现在社会最优性的目标函数中。这与第 2 章的单设施模型一致，并反映了它们是内部转移费用，我们假设这些费用重新分配给所有客户的集体，因此不影响总净收益。

我们将使用拉格朗日乘数来消除总到达率上的约束。拉格朗日问题如下：

```
\(\begin{aligned} \max_{\{\lambda, \lambda_j: j \in J\}} \quad & U(\lambda) - \sum_{j \in J} \lambda_j G_j(\lambda_j) + \alpha \left( \sum_{j \in J} \lambda_j - \lambda \right) \\ \text{s.t.} \quad & \lambda_j \ge 0, \quad j \in J. \end{aligned} \quad (6.11)\)
```

解由 \(\alpha\) 参数化，可以解释为每单位时间每单位到达率的隐含成本。将目标函数改写为等价形式，

\(U(\lambda) - \alpha \lambda + \sum_{j \in J} \lambda_j (\alpha - G_j(\lambda_j)) \ ,\)

这表明它对于任何固定的 \(\alpha\) 值，在 \(\lambda\) 和 \(\lambda_j, j \in J\) 中是可分的。因此，我们可以分别对系统整体的到达率 \(\lambda\) 和每个设施 \(j\) 的到达率 \(\lambda_j\) 最大化目标函数。

对于系统整体，问题采用单设施到达率优化问题的形式（参见第 2 章），效用函数为 \(U(\lambda)\)，常数等待成本函数为 \(G(\lambda) \equiv \alpha\)。显然，当且仅当 (i) \(\lambda > 0\) 且 \(U'(\lambda) = \alpha\)，或 (ii) \(\lambda = 0\) 且 \(U'(0) \le \alpha\) 时，\(\lambda\) 最大化 \(U(\lambda) - \alpha \lambda\)。

每个设施 \(j\) 的问题也采用单设施到达率优化问题的形式，在此情况下具有线性效用函数 \(\alpha \lambda_j\) 和等待成本函数 \(G_j(\lambda_j)\)。因此，拉格朗日问题的最优 \(\lambda_j\) 具有以下特征：

\(\alpha \le G_j(\lambda_j) + \lambda_j \frac{\partial}{\partial \lambda_j} G_j(\lambda_j), \lambda_j \ge 0,\)
\(\alpha = G_j(\lambda_j) + \lambda_j \frac{\partial}{\partial \lambda_j} G_j(\lambda_j), \text{if } \lambda_j > 0.\)

如果选择 \(\alpha\) 使得约束 \(\sum_{j \in J} \lambda_j = \lambda\) 得到满足，则这些条件的解 \(\lambda_j, j \in J\) 对原问题将是最优的。

因此，我们看到社会最优分配（记为 \(\lambda^*, \lambda_j^*, j \in J\)）由以下（必要且充分）最优性条件表征：

```
U'(\lambda) \le \alpha, \quad (6.12)
\lambda(\alpha - U'(\lambda)) = 0, \quad (6.13)
\sum_{j \in J} \lambda_j = \lambda, \quad (6.14)
G_j(\lambda_j) + \lambda_j \frac{\partial}{\partial \lambda_j} G_j(\lambda_j) - \alpha \ge 0, j \in J, \quad (6.15)
\lambda_j \left( G_j(\lambda_j) + \lambda_j \frac{\partial}{\partial \lambda_j} G_j(\lambda_j) - \alpha \right) = 0, j \in J, \quad (6.16)
\lambda_j \ge 0, j \in J. \quad (6.17)
```

这些是社会优化问题的 KKT 条件。

与单设施模型一样，我们可以将 (6.15) 和 (6.16) 中的项 \(G_j(\lambda_j)\) 解释为设施 \(j\) 到达率 \(\lambda_j\) 边际增加的*内部效应*。它是在到达率为 \(\lambda_j\) 时，“边际”到达客户承担的总等待成本边际增加的部分。同样，我们可以将项 \(\lambda_j \frac{\partial}{\partial \lambda_j} G_j(\lambda_j)\) 解释为*外部效应*：由于到达率 \(\lambda_j\) 的边际增加，所有用户承担的等待成本增加率。

**备注 2** 拉格朗日方法的直观解释可能具有启发性。从设定总到达率 \(\lambda\) 的决策者角度来看，拉格朗日乘数 \(\alpha\) 代表每单位流量支付的价格。相比之下，从设定设施 \(j\) 到达率 \(\lambda_j\) 的决策者角度来看，拉格朗日乘数 \(\alpha\) 代表每单位流量获得的回报。因此，当 \(\alpha\) 从零增加时，满足最优性条件 (6.12) 和 (6.13) 的 \(\lambda\) 值起初将


较大，但呈下降趋势。另一方面，满足最优性条件（6.15）、（6.16）和（6.17）的 \(\lambda_j\) 值起初较小，但呈上升趋势，求和值 \(\sum_{j \in J} \lambda_j\) 亦然。因此，起初我们将有 \(\lambda > \sum_{j \in J} \lambda_j\)。然而，随着 \(\alpha\) 的增加，最终将达到 \(\lambda = \sum_{j \in J} \lambda_j\) 的值。此时，原问题的所有最优性条件都将得到满足。

##### 6.1.2.1 社会最优与免费个体最优解的比较

请注意，社会最优的条件与竞争均衡的条件形式相同。将设施 \(j\) 的入场费 \(\delta_j\) 设置为等于外部效应 \(\lambda_j \frac{\partial}{\partial \lambda_j} G_j(\lambda_j)\)，可使个体最优与社会最优的分配重合：\(\lambda_j^* = \lambda_j^*, j \in J\)。此时，拉格朗日乘数 \(\alpha\) 等于进入系统的每个个体优化客户支付的全价 \(\pi\)。

与单设施模型一样，在个体最优情况下不收取通行费时，我们可以对社会最优与个体最优流量分配之间的关系做出一些强有力的论断。最强的论断涉及两种最优性准则下的总到达率之间的关系。以单设施模型为范例，我们预期社会最优分配中的总到达率将小于不收取通行费的个体最优分配中的总到达率。这确实被证明是正确的。然而，两种分配下特定设施的到达率之间的关系则更为复杂。

为了比较两种准则下的总到达率，再次分别考虑设定总到达率的问题和选择各设施到达率的问题比较方便。从两个问题的最优性条件可以看出，在两种情况下，总到达率都是通过将边际效用等同于价格参数来确定的。在社会最优情况下，方程为

\(U'(\lambda) = \alpha, \quad (6.18)\)

而在个体最优情况下，方程为

\(U'(\lambda) = \pi. \quad (6.19)\)

以下引理将帮助我们建立设施间流量分配问题与选择总到达率问题之间的联系。

**引理 6.1** \(\lambda^* \le \lambda^c\) 当且仅当 \(\alpha \ge \pi\)。\(\lambda^* < \lambda^c\) 当且仅当 \(\alpha > \pi\)。

**证明** 这是 \(U(\lambda)\) 的凹性及其定义方程（6.18）和（6.19）的直接结果。

当然，两个问题的区别在于两个参数 \(\alpha\) 和 \(\pi\) 的计算方式。考察两组最优性条件，我们可以看到

\(\alpha = \min_{\{j \in J\}} \{G_j(\lambda_j) + \lambda_j G'_j(\lambda_j)\}\)
s.t. \(\lambda_j(G_j(\lambda_j) + \lambda_j G'_j(\lambda_j) - \alpha) = 0, \ j \in J,\)
\(\sum_{j \in J} \lambda_j = \lambda,\)
\(\lambda_j \ge 0, \ j \in J,\)

而（在我们现在假设的 \(\delta_j = 0\) 对所有 \(j\) 成立的情况下）

\(\pi = \min_{\{j \in J\}} \{G_j(\lambda_j)\}\)
s.t. \(\lambda_j(G_j(\lambda_j) - \pi) = 0, \ j \in J,\)
\(\sum_{j \in J} \lambda_j = \lambda,\)
\(\lambda_j \ge 0, \ j \in J.\)

对于任何给定的 \(\lambda\) 值，这些表述分别告诉我们如何在社会最优和（免费）个体最优解下，将总到达率 \(\lambda\) 分配到各个设施。

### 备注 3

将固定的总到达量分配给并行设施本身是一个有趣的问题，我们将立即研究它（参见下文 6.1.2.2 节）。我们在第 1 章中介绍了这个问题的一个特例，其中每个设施都是一个 \(M/M/1\) 排队系统，且等待成本函数 \(G_j(\lambda_j)\) 在每个设施上都是相同的线性函数。因此，上述两种表述是该问题的自然推广。

我们现在的目标是证明 \(\alpha \ge \pi\)。请注意，两种表述仅在社会最优表述的目标函数和互补松弛条件中多出一项 \(\lambda_j G'_j(\lambda_j)\)（外部效应）方面有所不同。由于等待成本函数 \(G_j(\lambda_j)\) 是非递减的，这一项始终是非负的。这一观察使得 \(\alpha \ge \pi\) 在直觉上是合理的。

遵循上述直觉，让我们考虑两个固定总到达率 \(\lambda\) 的个体最优分配。第一个分配中的等待成本函数为 \(G_j(\lambda_j), j \in J\)。在第二个分配中，等待成本函数为 \(\tilde{G}_j(\lambda_j), j \in J\)。我们假设对于所有 \(\lambda_j \ge 0, j \in J\)，都有 \(\tilde{G}_j(\lambda_j) \ge G_j(\lambda_j)\)。令 \(\pi(\lambda)\) 表示等待成本函数为 \(G_j(\lambda_j), j \in J\) 的问题的入场全价。前一问题的全价 \(\pi(\lambda)\) 可通过求解以下数学规划问题（记为问题 (P)）来求得：

\(\pi = \min_{\{j \in J\}} \{G_j(\lambda_j)\}\)
(P) s.t. \(\lambda_j(G_j(\lambda_j) - \pi) = 0, \ j \in J,\)
\(\sum_{j \in J} \lambda_j = \lambda, \quad \lambda_j \ge 0, \ j \in J.\)

对于后一问题（记为问题 (\(\tilde{\mathbf{P}}\))），将 \(G_j(\lambda_j)\) 替换为 \(\tilde{G}_j(\lambda_j), j \in J\) 的相同数学规划问题可用于求解 \(\bar{\pi}(\lambda)\)。

### 定理 6.2 对于所有 \(\lambda > 0\)，\(\bar{\pi}(\lambda) \ge \pi(\lambda)\)。

**证明** 证明采用反证法。给定 \(\lambda > 0\)，令 \(\pi := \pi(\lambda)\) 且 \(\bar{\pi} := \bar{\pi}(\lambda)\)。假设 \(\bar{\pi} < \pi\)。令 \(\lambda_j\) 表示问题 (**P**) 解中设施 \(j\) 的到达率，令 \(\tilde{\lambda}_j\) 表示问题 (\(\tilde{\mathbf{P}}\)) 解中设施 \(j\) 的到达率。现在，对于所有 \(j \in J\)，\(\tilde{G}_j(\tilde{\lambda}_j) \ge \bar{\pi}\)，且对于 \(\tilde{\lambda}_j > 0\) 的 \(j\) 取等号。因此，对于所有 \(\tilde{\lambda}_j > 0\) 的 \(j\)，我们有

\(G_j(\tilde{\lambda}_j) = \bar{\pi} < \pi \le G_j(\lambda_j) \le \tilde{G}_j(\lambda_j).\)

由于 \(\tilde{G}_j\) 是非递减函数，可知对于所有 \(\tilde{\lambda}_j > 0\) 的 \(j\)，都有 \(\tilde{\lambda}_j < \lambda_j\)。特别是，这意味着如果 \(\tilde{\lambda}_j > 0\)，则 \(\lambda_j > 0\)，或等价地，\(\mathbf{1}\{\lambda_j > 0\} \ge \mathbf{1}\{\tilde{\lambda}_j > 0\}\)。也就是说，在假设 \(\bar{\pi} < \pi\) 下，在问题 (\(\tilde{\mathbf{P}}\)) 中具有正流量的设施在问题 (**P**) 中也具有正流量。因此，我们有

\(\begin{aligned} \sum_{j \in J} \lambda_j \mathbf{1}\{\tilde{\lambda}_j > 0\} &> \sum_{j \in J} \tilde{\lambda}_j \mathbf{1}\{\tilde{\lambda}_j > 0\} \\ &= \lambda \\ &= \sum_{j \in J} \lambda_j \mathbf{1}\{\lambda_j > 0\} \\ &\ge \sum_{j \in J} \lambda_j \mathbf{1}\{\tilde{\lambda}_j > 0\}, \end{aligned}\)

这产生了矛盾。因此，\(\bar{\pi} \ge \pi\)。

### 备注 4

定理 6.2 是一种单调性结果。它表明，在流量纳什均衡分配下，进入系统的入场全价随每个设施的等待成本函数单调递增。这是一个直觉上合理的属性。毕竟，所有用户都在试图找到系统中成本最低的路径。增加任何特定成本都会导致均衡解中用户所遵循路径的成本增加，这是合理的。然而，正如我们将在第 7 章第 7.4.1 节（布雷斯悖论）中看到，在更一般的网络中，这种单调性属性可能不成立，用户在路径之间进行选择，每条路径可能由一系列设施组成。在这种情况下，网络的拓扑结构可能导致不同客户之间的复杂交互，他们选择的路径可能共享也可能不共享特定设施。如果我们关注的是社会最优分配，那么单调性属性将平凡地成立。然而，客户是自我优化的这一事实，可能导致令人惊讶且不合直觉的行为。




作为Lemma 6.1和Theorem 6.2的结果，我们有以下结论：

### 推论 6.3 \(\lambda^* \le \lambda^e\)

##### 6.1.2.2 固定总到达率下的社会优化

在本节中，我们考虑总到达率\(\lambda\)固定的情况。对于社会优化，目标是选择每个设施\(j \in J\)的到达率\(\lambda_j\)，以最小化单位时间的稳态预期总等待成本，并受限于各设施的到达率之和为\(\lambda\)。因此，问题形式如下：

\(\begin{aligned} \min_{(\lambda_j, j \in J)} & \sum_{j \in J} \lambda_j G_j(\lambda_j) \\ \text{s.t.} & \sum_{j \in J} \lambda_j = \lambda, \\ & \lambda_j \ge 0, \quad j \in J. \end{aligned} \tag{6.20}\)

在第1章中，我们考虑了该模型的特例，其中每个设施都是具有相同线性等待成本函数的\(M/M/1\)排队系统。在这种情况下，等价的目标是最小化系统中稳态预期客户总数。

像往常一样，我们将使用拉格朗日乘数来消除对总到达率的约束。拉格朗日问题如下：

\(\begin{aligned} \min_{(\lambda_j, j \in J)} & \sum_{j \in J} \lambda_j G_j(\lambda_j) - \alpha \left( \sum_{j \in J} \lambda_j - \lambda \right) \\ \text{s.t.} & \lambda_j \ge 0, \quad j \in J. \end{aligned} \tag{6.21}\)

将目标函数改写为等价形式，

\(\sum_{j \in J} \lambda_j(G_j(\lambda_j) - \alpha) + \alpha \lambda,\)

这表明对于任何固定的\(\alpha\)值，目标函数关于\(\lambda_j, j \in J\)是可分的。因此，我们可以分别针对每个设施\(j\)的到达率\(\lambda_j\)来最小化目标函数。

因此，拉格朗日问题中\(\lambda_j\)的最优值具有以下特征：

\(\begin{aligned} \alpha & \le G_j(\lambda_j) + \lambda_j \frac{\partial}{\partial \lambda_j} G_j(\lambda_j), \quad \lambda_j \ge 0, \\ \alpha & = G_j(\lambda_j) + \lambda_j \frac{\partial}{\partial \lambda_j} G_j(\lambda_j), \quad \text{if } \lambda_j > 0. \end{aligned} \tag{6.22} \tag{6.23}\)

令\(\lambda_j^*(\alpha), j \in J\)，表示这些条件的唯一解。如果选择\(\alpha\)使得约束\(\sum_{j \in J} \lambda_j^*(\alpha) = \lambda\)得到满足，则到达率\(\lambda_j^*(\alpha), j \in J\)将是原始社会优化问题的最优解。

##### 6.1.2.3 固定总到达率下社会最优与免费个体最优解的比较

现在考虑零过路费的个体优化问题。在这里，我们将第6.1.1.1节的参数分析应用于\(\delta_j = 0, j \in J\)的特例。（为了便于与社会优化进行比较，我们将参数表示为\(\alpha\)而不是\(\pi\).）令\(\lambda_j^*(\alpha), j \in J\)，表示平衡条件(6.8)和(6.9)的唯一解，这些条件现在形式如下：

\(\alpha \le G_j(\lambda_j^*) : \lambda_j^* \ge 0, \quad (6.24)\)
\(\alpha = G_j(\lambda_j) : \text{if } \lambda_j > 0 . \quad (6.25)\)

如果选择\(\alpha\)使得约束\(\sum_{j \in J} \lambda_j^*(\alpha) = \lambda\)得到满足，则到达率\(\lambda_j^*(\alpha), j \in J\)将是免费个体优化问题的个体最优解。（在平衡状态下，所有正到达率设施的每位客户等待成本相等，所有零到达率设施的等待成本至少如此大。）

以下引理是假设\(G_j(\cdot)\)严格递增的直接结果。

### 引理 6.4 对于\(0 < \alpha \le G_j(0)\)，\(\lambda_j^*(\alpha) = \lambda_j^o(\alpha) = 0\)。对于\(\alpha > G_j(0)\)，\(0 < \lambda_j^*(\alpha) < \lambda_j^o(\alpha)\)。

### 备注 5 \(\lambda_j^*(\alpha)\)和\(\lambda^o(\alpha)\)满足的条件，分别等价于在单设施模型中社会最优和个体最优到达率所满足的条件，其中线性效用函数为\(U(\lambda_j) = \alpha \lambda_j\)，等待成本函数为\(G_j(\lambda_j)\)。因此，引理6.4实际上是第2章中关于单设施系统一般结果的直接后果，即当两者均为正时，社会最优到达率始终小于个体最优到达率。

令\(\alpha^*\)表示使得\(\sum_{j \in J} \lambda^*(\alpha) = \lambda\)的\(\alpha\)值，并令\(\alpha^o\)表示使得\(\sum_{j \in J} \lambda_j^o(\alpha) = \lambda\)的\(\alpha\)值。那么，\(\lambda_j^* = \lambda_j^*(\alpha^*), j \in J\)，和\(\lambda_j^o = \lambda_j^o(\alpha^o), j \in J\)，分别求解了固定到达率\(\lambda\)下的原始社会优化和个体优化问题。

### 引理 6.5 \(\alpha^* > \alpha^o\)。

### 证明 假设\(\alpha^* \le \alpha^o\)。那么，根据(6.22)-(6.23)和(6.24)-(6.25)，\(\lambda_j^* = 0\)蕴含\(\lambda_j^o = 0\)。另一方面，如果\(\lambda_j^* > 0\)，则根据引理6.4，\(\lambda_j^* = \lambda_j^*(\alpha^*) \ge \lambda_j^*(\alpha^o) = \lambda_j^o(\alpha^o)\)。因此，\(\sum_{j \in J} \lambda_j^* - \lambda_j^o\)为正，因为它至少包含一个正项且不包含负项。但这与要求\(\sum_{j \in J} \lambda_j^* = \sum_{j \in J} \lambda_j^o = \lambda\)相矛盾。因此，\(\alpha^* > \alpha^o\)。

### 备注 6 引理6.5中证明的不等式的“弱”版本——即\(\alpha^* \ge \alpha^o\)——是上一节定理6.2的推论。

### 具有线性等待成本的M/GI/1排队系统

我们现在考虑特例，其中每个设施由一个在稳态下运行并具有线性等待成本函数的M/GI/1排队系统组成。具体地，我们假设设施$j$的到达过程是参数为\(\lambda_j, j \in J\)的泊松过程。每个设施的连续服务时间服从一般分布的独立同分布。令\(\boldsymbol{S}_j\)为设施\(j\)的一般服务时间，其中\(\mathbf{E}[\boldsymbol{S}_j] = 1/\mu_j\)和\(\mathbf{E}[\boldsymbol{S}_j^2] = 2\beta/\mu_j^2, j \in J\)。令\(h_j\)表示设施\(j, j \in J\)中每位客户单位时间在系统内等待的成本。进一步假设设施的编号使得\(h_1/\mu_1 \le \cdots \le h_n/\mu_n\)。

设施\(j\)中系统内的预期稳态等待时间为

$$ W_j(\lambda_j) = \frac{1}{\mu_j} + \frac{\lambda_j \beta}{\mu_j(\mu_j - \lambda_j)} . $$ (6.26)

设施\(j\)中每位客户的等待成本由以下给出

$$ G_j(\lambda_j) = h_j \cdot W_j(\lambda_j) . $$ (6.27)

### 备注 7 请注意，我们假设所有\(n\)个设施的服务时间变异系数相同。（它等于\((2\beta - 1)^{1/2}\)。）两种可能的场景可能使这一假设合理：(1) 服务过程的性质使得可以合理地假设所有服务时间分布都来自具有共同变异系数的参数族（例如，指数族）；或(2) 服务器以确定性方式处理“工作”（在设施\(j \in J\)处以速率\(\mu_j\)）：客户需要服务器随机的关注时长，因为他们向服务器提供了随机数量的工作；客户的工作要求期望值为1，方差为\((2\beta - 1)\)。在第1章第1.5节中，我们考虑了并行\(M/M/1\)设施系统，其中共同变异系数的假设自动满足，因为所有指数分布的变异系数都等于1（且\(\beta = 1\)）。

对于该模型，我们有\(\lambda_j^*(\alpha)\)和\(\lambda_j^o(\alpha)\)的以下显式公式：

$$ \lambda_j^*(\alpha) = \left( \mu_j - \mu_j \left[ \frac{\beta}{\beta + \alpha h_j^{-1} \mu_j - 1} \right]^{1/2} \right)^+ $$ (6.28)

$$ \lambda_j^o(\alpha) = \left( \mu_j - \mu_j \left[ \frac{\beta}{\beta + \alpha h_j^{-1} \mu_j - 1} \right] \right)^+ . $$ (6.29)

对于每个\(j \in J\)，定义\(\rho_j^* := \lambda_j^*/\mu_j, \rho_j^o := \lambda_j^o/\mu_j\)。将(6.28)和(6.29)的两边同时除以\(\mu_j\)得出以下结果，该结果用于主定理的证明。

### 引理 6.6 对于\(k > j\),

- (i) \(\lambda_j^* > 0 \Rightarrow \rho_j^* \ge \rho_k^*\)，且仅当\(h_k/\mu_k = h_j/\mu_j\)时取等号，
- (ii) \(\lambda_j^o > 0 \Rightarrow \rho_j^o \ge \rho_k^o\)，且仅当\(h_k/\mu_k = h_j/\mu_j\)时取等号。

也就是说，在两种解下，速度更快的服务器更繁忙。





定理 6.7 如果 $\lambda_j^k \ge \lambda_j^l$，那么对于所有 $k > j$ 都有 $\lambda_k^k \ge \lambda_k^l$。也就是说，编号较低（更快）的服务器在社会最优分配下的到达率比在个人最优分配下更小；编号较高（更慢）的服务器的到达率更大。

**证明。** 假设 $k > j$。首先注意到 $\lambda_j^l = 0$ 且 $\lambda_j^k \ge \lambda_j^l$ 隐含 $\lambda_j^l = 0$，进而根据引理 6.6 得出 $\lambda_k^k = \lambda_k^l = 0$，因此定理成立。现在假设 $\lambda_j^k > 0$ 且 $\lambda_j^l \ge \lambda_k^l$。但是 $\lambda_k^k < \lambda_k^l$。我们将证明这会导致矛盾。首先我们观察到，引理 6.5 和 6.6 隐含 $\lambda_j^k, \lambda_j^l, \lambda_k^k,$ 和 $\lambda_k^l$ 均为正数。从 (6.23) 和 (6.25) 我们有

```
$h_j(W_j(\lambda_j^k) + \lambda_j^k W_j'(\lambda_j^k)) = \alpha^* = h_k(W_k(\lambda_k^k) + \lambda_k^k W_k'(\lambda_k^k))$ , (6.30)
$h_j W_j'(\lambda_j^k) = \alpha^* = h_k W_k'(\lambda_k^k)$ . (6.31)
```

定义

$f(\rho) := \beta\rho / (1 - \rho) , 0 \le \rho < 1$ . (6.32)

注意 $f(\rho)$ 在 $0 \le \rho < 1$ 上是非负的、可微的、严格递增的，且严格凸的。我们还需要 $f(\cdot)$ 的以下性质，它可通过对 (6.32) 求导轻易验证：

```
$\rho f'(\rho) / f(\rho)$ is strictly increasing in $0 \le \rho < 1$ . (6.33)
```

从 (6.26) 得出 $W_i(\lambda_i) = (1 + f(\rho_i)) / \mu_i$ 且 $W_i(\lambda_i) + \lambda_i W_i'(\lambda_i) = (1 + f(\rho_i) + \rho_i f'(\rho_i)) / \mu_i$，其中 $\rho_i = \lambda_i / \mu_i, i \in J$。因此我们可以将 (6.30) 和 (6.31) 重写为等价形式：

```
$(h_j \mu_j^{-1}) (1 + (f(\rho_j^k) + \rho_j^k f'(\rho_j^k))) = \alpha^* = (h_k \mu_k^{-1}) (1 + f(\rho_k^k) + \rho_k^k f'(\rho_k^k))$ (6.34)
$(h_j \mu_j^{-1}) (1 + f(\rho_j^l)) = \alpha^* = (h_k \mu_k^{-1}) (1 + f(\rho_k^l))$ . (6.35)
```

根据假设，$\rho_j^k \ge \rho_j^l$ 且 $\rho_k^k < \rho_k^l$。通过将 (6.35) 从 (6.34) 中减去，并利用 $f(\cdot)$ 严格递增且严格凸的事实，得出

```
$(h_j \mu_j^{-1}) \rho_j^k f'(\rho_j^k) \le \alpha^* - \alpha^* < (h_k \mu_k^{-1}) \rho_k^k f'(\rho_k^k)$ . (6.36)
```

但是 (6.35) 和 $h_j \mu_j^{-1} \le h_k \mu_k^{-1}$ 的事实隐含

```
$(h_j \mu_j^{-1}) f(\rho_j^l) \ge (h_k \mu_k^{-1}) f(\rho_k^l)$ . (6.37)
```

将 (6.36) 除以 (6.37) 得出

```
$\rho_j^k f'(\rho_j^k) / f(\rho_j^k) < \rho_k^k f'(\rho_k^k) / f(\rho_k^k)$ ,
```

由此，利用性质 (6.33)，得出 $\rho_j^k < \rho_k^k$，这与引理 6.6 矛盾。因此 $\rho_j^k \ge \rho_j^l$ 且 $\rho_k^k < \rho_k^l$ 不可能同时为真。我们得出 $\rho_j^k \ge \rho_j^l$ 意味着 $\rho_k^k \ge \rho_k^l$，这是期望的结果。

**备注 8** 注意由 (6.32) 定义的 $f(\rho)$ 等于平均延迟（排队等待时间），以平均服务时间为单位。定理 6.7 仅使用 $\rho f'(\rho) / f(\rho)$ 在 $\rho$ 上非递减这一事实；因此它扩展到任何具有此性质的排队系统。$\rho f'(\rho)/f(\rho)$ 非递减的充分条件是 $f(\rho)$ 是对数凸的。

我们在第 1 章第 1.5 节中研究了并行 M/M/1 设施系统的特例，并图形展示了三个设施示例的个人最优和社会最优到达率。图 1.7、1.9 和 1.10 说明了定理 6.7 预测的行为。

高交通量极限。按定义，社会最优分配的总成本 $C^* := \sum_j \lambda_j^* W_j(\lambda_j^*)$ 低于平衡分配的总成本 $C' := \sum_{j \in J} \lambda_j' W_j(\lambda_j')$。低多少？也就是说，关于比率 $C_e/C_s^*$ 的设施，我们可以说什么？

定理 6.8 假设每个设施在稳态下作为 M/M/1 排队系统运行。假设 $\mu_j = 1, j \in J$。令 $\mu := \sum_{j \in J} \mu_j$。那么

$$\lim_{\lambda \uparrow \mu} C_e/C_s = n\mu / (\sum_{j \in J} \sqrt{\mu_j})^2 \le n.$$

**证明**（参见下面的练习 1。）$\blacksquare$

注意 $C_e/C_s$ 在对称情况下达到其下界 1：$\mu_j = \mu/n, j=1,...,n$。（当然，在这种情况下，个人最优和社会最优分配在所有交通水平上重合：$\lambda_j^* = \lambda_j^* = \lambda/n$）。上界 $n$ 是最小上界，因为它是当 $\epsilon \to 0$ 时 $n\mu / (\sum_{j \in J} \sqrt{\mu_j})^2$ 的极限，适用于（非常不对称）的情况 $\mu_1 = \mu - (n-1)\epsilon, \mu_j = \epsilon, j=2,...,n$。

练习 1 证明定理 6.8。（提示：当 $\lambda \uparrow \mu$ 时，在个人最优和社会最优分配中，所有设施最终都会开放。）

#### 6.1.3 设施最优到达率和通行费

与单设施排队系统的情况一样，人们也可以从设施运营者的角度考虑系统，其目标是设定通行费以最大化其收入。然而，现在我们有多个设施，每个设施可能有自己的运营者。或者可能有一个单一运营者管理（并为所有设施定价）所有设施。自然，得到的到达率取决于哪种情形占主导。我们将前一种情形称为竞争设施，将后一种情形称为合作设施。我们将只考虑合作设施的情况。

### 6.1.3.1 合作设施

假设一个单一运营者（或一组合作运营者）为所有设施 $j \in J$ 设定通行费 $\delta_j$。目标是最大化总利润。我们假设运营设施的成本是固定的。（后来（参见第 6.3.3 节）我们将考察服务率 $\mu_j$ 以及因此设施的运营成本是可变的模型。因此最大化总利润等同于最大化总收入，

```
$\sum_{j \in J} \lambda_j \delta_j$ ,
```

，由进入的客户支付的通行费所得。

假设（像通常一样）到达的客户是个人优化者，任何特定的通行费值 $\delta_j$ 集合都会导致满足平衡条件 (6.2)-(6.7) 的到达率 $\lambda_j$。为了使论述简单，让我们关注总到达率 $\lambda$ 为正的情况。那么平衡条件可以写成以下形式：

```
U'(\lambda) = \pi ,
\sum_{j \in J} \lambda_j = \lambda ,
G_j(\lambda_j) + \delta_j \ge \pi , j \in J
\vdots
\lambda_j(G_j(\lambda_j) + \delta_j - \pi) = 0 , j \in J ,
\lambda_j \ge 0 , j \in J .
```

因此，我们有设施优化问题的以下表述：

```
max_{(\pi, \lambda, \lambda_j, \delta_j, j \in J)} \sum_{j \in J} \lambda_j \delta_j
s.t. \lambda_j(G_j(\lambda_j) + \delta_j - \pi) = 0 , j \in J ,
\delta_j \ge \pi - G_j(\lambda_j) , j \in J ,
\sum_{j \in J} \lambda_j = \lambda ,
U'(\lambda) = \pi ,
\lambda_j \ge 0 , j \in J .
```

将第一组约束（互补松弛条件）对 $j \in J$ 求和，从目标函数中减去这个和（等于零），并简化，得到以下等价问题：

```
max_{(\pi, \lambda, \lambda_j, \delta_j, j \in J)} \sum_{j \in J} \lambda_j (\pi - G_j(\lambda_j))
s.t. \delta_j \ge \pi - G_j(\lambda_j) , j \in J ,
\delta_j = \pi - G_j(\lambda_j) , \text{if } \lambda_j > 0 , j \in J ,
\sum_{j \in J} \lambda_j = \lambda ,
U'(\lambda) = \pi ,
\lambda_j \ge 0 , j \in J .
```

由于通行费 $\delta_j, j \in J$ 不再出现在目标函数中，我们可以先求解以下问题，然后再选择 $\delta_j$，

```
\(\max_{\{\pi, \lambda_j, j \in J\}} \sum_{j \in J} \lambda_j (\pi - G_j(\lambda_j))\)
\(\text{s.t. } \sum_{j \in J} \lambda_j = \lambda,\)
\(U'(\lambda) = \pi,\)
\(\lambda_j \ge 0, j \in J,\)
```

使得

```
\(\delta_j \ge \pi - G_j(\lambda_j), j \in J, \quad (6.38)\)
\(\delta_j = \pi - G_j(\lambda_j), \text{if } \lambda_j > 0, \quad (6.39)\)
```

对于所有 $j \in J$。（注意 (6.38) 和 (6.39) 的解可能不唯一，因为当 $\lambda_j = 0$ 时，$\delta_j$ 可以是任何大于或等于 $\pi - G_j(\lambda_j)$ 的值。）

最后，使用约束 $\sum_{j \in J} \lambda_j = \lambda$，我们可以将最大化问题重写为等价形式：

```
\(\max_{\{\pi, \lambda_j, j \in J\}} \lambda \pi - \sum_{j \in J} \lambda_j G_j(\lambda_j)\)
\((\text{F}) \text{ s.t. } \sum_{j \in J} \lambda_j = \lambda,\)
\(U'(\lambda) = \pi,\)
\(\lambda_j \ge 0, j \in J.\)
```

将目标函数中的 $\pi$ 代入，我们看到问题 (F) 等价于一个社会优化问题，其中效用函数 $U(\lambda)$ 被 $\lambda U'(\lambda)$ 取代（参见第 2 章第 2.1.3 节中单设施设施优化问题的分析）。因此我们可以应用前一节的分析，但需牢记必要的 $KKT$ 条件可能没有唯一解，因为函数 $\lambda U'(\lambda)$ 可能不是凹的。（它也可能不是非递减的。）

我们将在下面的第 6.1.3.3 节中更多地讨论这个问题，但首先我们将考虑总到达率 $\lambda$ 固定的合作设施情况。

### 6.1.3.2 合作设施：固定总到达率

在本小节中，我们考虑总到达率 $\lambda$ 固定的合作设施最优解。问题采取以下形式：

```
\(\max_{\{\pi, \lambda_j, j \in J\}} \sum_{j \in J} \lambda_j \delta_j\)
\(\text{s.t. } \pi \le \delta_j + G_j(\lambda_j), j \in J,\)
```



\pi = \delta_j + G_j(\lambda_j), \text{ if } \lambda_j > 0, j \in J,
\sum_{j \in J} \lambda_j = \lambda,
\lambda_j \ge 0, j \in J.

让我们先考虑 n = 2 的情况。为了使阐述简单，我们假设在最优解中两个设施的到达率均为正。在此情况下，我们可以将问题写为

\max_{\{\pi, \lambda_j, \delta_j=1,2\}} \lambda_1 \delta_1 + \lambda_2 \delta_2
\text{s.t.} \quad \pi = \delta_1 + G_1(\lambda_1),
\pi = \delta_2 + G_2(\lambda_2),
\lambda_1 + \lambda_2 = \lambda,
\lambda_1 \ge 0, \lambda_2 \ge 0.

利用等式约束消去变量 $\pi$ 和 $\lambda_2$，我们得到以下等价表述：

\max_{\{\lambda_1, \delta_j=1,2\}} \lambda_1(\delta_1 - \delta_2) + \lambda \delta_2
\text{s.t.} \quad \delta_1 - \delta_2 = G_2(\lambda - \lambda_1) - G_1(\lambda_1),
\lambda_1 \ge 0.

将 $\delta_1 - \delta_2$ 代入目标函数，得到以下仅以 $\lambda_1$ 和 $\delta_2$ 作为决策变量的表述：

\max_{\{\lambda_1, \delta_2\}} \lambda_1(G_2(\lambda - \lambda_1) - G_1(\lambda_1)) + \lambda \delta_2
\text{s.t.} \quad \lambda_1 \ge 0.

对 $\lambda_1$ 对目标函数求导，得到一阶最优性条件，

G_2(\lambda - \lambda_1) - G_1(\lambda_1) + \lambda_1(-G'_2(\lambda - \lambda_1) - G'_1(\lambda_1)) = 0,

该条件必须由内部最大值满足，$0 < \lambda_1 < \lambda$。（注意，该方程可能有多个解，因为目标函数在 $\lambda_1$ 上不一定是凹的（甚至不一定是单峰的）。）对于给定的 $\delta_2$ 值，设施1应收取的对应通行费 $\delta_1$ 由以下公式给出：

\delta_1 = \delta_2 + G_2(\lambda - \lambda_1) - G_1(\lambda_1). \quad (6.40)

注意，该方程暗示 $\delta_1 > \delta_2$，因为在给定极大化问题的最优解中，$G_2(\lambda - \lambda_1) > G_1(\lambda_1)$。

不过，请回顾，该问题在设施1和2之间是对称的，因此我们也完全可以消去 $\lambda_1$，得到仅以 $\lambda_2$ 和 $\delta_1$ 作为决策变量的等价表述：

\max_{\{\lambda_2, \delta_1\}} \lambda_2(G_1(\lambda - \lambda_2) - G_2(\lambda_2)) + \lambda \delta_1
\text{s.t.} \quad \lambda_2 \ge 0.

对 $\lambda_2$ 对该目标函数求导，得到一阶最优性条件，

G_1(\lambda - \lambda_2) - G_2(\lambda_2) + \lambda_2(-G'_1(\lambda - \lambda_2) - G'_2(\lambda_2)) = 0,

该条件必须由内部最大值满足，$0 < \lambda_2 < \lambda$。对于给定的 $\delta_1$ 值，设施2应收取的对应通行费 $\delta_2$ 由以下公式给出：

\delta_2 = \delta_1 + G_1(\lambda - \lambda_2) - G_2(\lambda_2). \quad (6.41)

但是，根据对称性，在给定极大化问题的最优解中，$G_1(\lambda - \lambda_2) > G_2(\lambda_2)$。因此，$\delta_2 > \delta_1$，这与我们之前得出的 $\delta_1 > \delta_2$ 的结论相矛盾。

我们必须得出结论：不存在一组值 $\lambda_j, \delta_j, j=1,2$，能同时满足 $\lambda_1$ 和 $\lambda_2$ 的两个一阶最优性条件。这里出了什么问题？再次审视问题第一个重构中的目标函数，我们发现还有一个被忽略的项 $\lambda \delta_2$。由于 $\delta_2$ 是决策变量（除 $\lambda_1$ 之外），因此无论 $\lambda_1$ 取何值，通过选择足够大的 $\delta_2$ 值，目标函数都可以变得任意大。（对称地，在第二个重构中，无论 $\lambda_2$ 取何值，通过选择足够大的 $\delta_1$ 值，目标函数也可以变得任意大。）

这告诉我们，在固定 $\lambda$ 的合作设施优化问题中，目标函数实际上是无界的：设施运营商可以通过收取足够高的通行费获得任意大的利润。

请回顾，我们在单个设施的情况中观察到了类似现象，其中到达率固定，而通行费（除服务率外）是可变的。（参见第5章第5.3.3节。）对于任何固定的服务率值，我们在那里观察到，设施运营商可以通过将通行费设为任意大的值来获得任意大的利润。

### 注释 9

得出这一结论的另一种方法是，想象一个动态的、顺序的通行费设定过程，沿用第3章提出的动态系统模型思路。假设服务器1和2轮流调整其通行费，使用上述的一阶最优性条件。也就是说，对于给定的 $\delta_2$ 值，服务器1采用其“最佳回应”并收取通行费

\delta_1 = \delta_2 + G_2(\lambda - \lambda_1) - G_1(\lambda_1) > \delta_2.

然后服务器2调整其通行费，同样遵循其“最佳回应”，得到

\delta_2 = \delta_1 + G_1(\lambda - \lambda_2) - G_2(\lambda_2) > \delta_1.

这一过程无限延续下去，导致一系列严格递增的通行费，趋向于无穷大。重要的是要记住，服务器虽然按顺序行动，但仍在合作。也就是说，每个服务器都在设定其到达率和通行费，以符合最大化所有收取通行费总值的目标。

我们将看到（在第6.1.3.5节），这一结果——即设施通过合作可以获得任意大的利润这一事实——如果设施之间存在竞争，即每个设施只关心最大化自身利润，则不成立。此外，当总到达率 $\lambda$ 不是固定的，而是由最大化一个凹效用函数 $U(\lambda)$ 决定时，这一结果也不普遍成立。稍加思考应该能让读者相信，确实，假设总到达率固定是特殊的，甚至可以说是独特的。这一假设要求需求完全 *无弹性*：无论通行费和/或等待成本多大，系统上的总需求保持不变。从这个角度看，设施通过合作就能“得逞”收取高额通行费，也不足为奇了。

现在，带着这些认识，让我们将注意力转向设施数量超过两个（$n > 2$）的问题。使用与将总到达率可变的问题表述为问题（**问题 P**）相同的分析，我们可以将总到达率固定的问题重新表述为求解以下极大化问题，

\max_{(\pi, \lambda_j, j \in J)} \lambda \pi - \sum_{j \in J} \lambda_j G_j(\lambda_j)
\text{s.t. } \sum_{j \in J} \lambda_j = \lambda,
\quad \lambda_j \ge 0, \quad j \in J,

然后选择 $\delta_j$，使得对所有 $j \in J$ 都满足 (6.38) 和 (6.39)。现在我们看到，无论 $\lambda_j, j \in J$ 取何值，通过选择足够大的 $\pi$ 值，目标函数都可以变得任意大。因此，上面对 n = 2 得到的结果推广到 n > 2。

### 注释 10

事实上，固定总到达率的设施优化问题的无界性在注释1（第6.1.1.1节）中已有预示，在那里我们考虑了个体优化问题。我们在那里观察到，当总到达率固定时，向每个设施的通行费添加相同的常数不会影响各设施的个体最优到达率。根据这一观察，给定 *任意* 一组通行费 $\delta_j, j \in J$（以及相关的个体最优到达率 $\lambda_j, j \in J$，满足 $\sum_{j \in J} \lambda_j = \lambda$），通过向每个通行费添加正常数 $K$，我们可以使设施 $j$ 的收入增加 $\lambda_j K$，总收入增加 $\lambda K$。因此，对于固定总到达率 $\lambda$ 的合作设施优化问题，不可能存在一组有限的最优解 $\delta_j, j \in J$。

现在假设，出于某种原因，我们不能自由选择任意大的 $\pi$ 值。假设相反，我们给定一个固定的 $\pi$ 值，然后希望找到 $\lambda_j, j \in J$ 的值（等价地，通行费 $\delta_j, j \in J$ 的值），以最大化合作服务器收到的总收入。那么根据上述表述（其中 $\pi$ 现在固定，



以及 \(\lambda\)，该问题通过求解 \(\lambda_j, j \in J\) 的值来解决，这些值解决了最小化问题，

min \(\{ \lambda_j, j \in J \} \sum_{j \in J} \lambda_j G_j(\lambda_j)\)
s.t. \(\sum_{j \in J} \lambda_j = \lambda,\)
\(\lambda_j \ge 0, j \in J.\)

但这个最小化问题就是在总到达率固定时，寻找每个设施社会最优到达率的问题，我们已在第 6.1.2 节中求解。回顾，社会最优到达率满足最优性条件，

\(\alpha \le G_j(\lambda_j) + \lambda_j G'_j(\lambda_j), \lambda_j \ge 0,\)
\(\alpha = G_j(\lambda_j) + \lambda_j G'_j(\lambda_j), \text{if } \lambda_j > 0,\)

对所有 \(j \in J\)，其中 \(\alpha\) 的选取使得 \(\sum_{j \in J} \lambda_j = \lambda\)。然后设施最优通行费必须满足 (6.38) 和 (6.39)。请注意，这些通行费与每个设施 \(j\)（当 \(\lambda_j > 0\) 时）的社会最优通行费一致，差异仅为一个常数。具体而言，

\(\delta_j = \pi - \alpha + \lambda_j G'_j(\lambda_j). \quad (6.42)\)

回顾，设施 \(j\) 的社会最优通行费等于外部效应 \(\lambda_j G'_j(\lambda_j)\)。因此，与 \(\pi\) 相关的设施最优通行费等于外部效应加上 \(\pi - \alpha\)。

### 6.1.3.3 合作设施：可变总到达率

现在我们回到总到达率 \(\lambda\) 为变量且效用函数 \(U(\lambda)\) 为（凹形）的问题。回顾，该问题可以通过先求解问题 **(F)**，然后选择通行费 \(\delta_j\) 以使所有 \(j \in J\) 满足 (6.38) 和 (6.39) 来求解。为方便起见，我们在此重写问题 **(F)**：

max \(\{ \pi, \lambda_j, j \in J \} \pi \lambda - \sum_{j \in J} \lambda_j G_j(\lambda_j)\)
(F) s.t. \(\sum_{j \in J} \lambda_j = \lambda,\)
\(U'(\lambda) = \pi,\)
\(\lambda_j \ge 0, j \in J.\)

我们使用拉格朗日法求解问题 **(F)**。为简化起见，我们只考虑 \(\lambda_j > 0, j \in J\) 的情况。分别将拉格朗日乘数 \(\alpha\) 和 \(\beta\) 附加到第一个和第二个约束上，并形成拉格朗日函数：

\(L(\pi, \lambda, \lambda_j, j \in J; \alpha, \beta) := \lambda \pi - \sum_{j \in J} \lambda_j G_j(\lambda_j) + \alpha \left( \sum_{j \in J} \lambda_j - \lambda \right) + \beta(U'(\lambda) - \pi) .\)

对决策变量 \(\lambda_j, j \in J, \lambda\) 和 \(\pi\) 对拉格朗日函数求导，得到以下一阶最优性条件：

\(\frac{\partial L}{\partial \lambda_j} = -G_j(\lambda_j) - \lambda_j G'_j(\lambda_j) + \alpha = 0, j \in J ,\)
\(\frac{\partial L}{\partial \lambda} = \pi + \beta U''(\lambda) = 0 ,\)
\(\frac{\partial L}{\partial \pi} = \lambda - \beta .\)

联合并简化，我们得到

\(G_j(\lambda_j) + \lambda_j G'_j(\lambda_j) = \alpha , j \in J , \quad (6.43)\)
\(\pi + \lambda U''(\lambda) = \alpha . \quad (6.44)\)

连同（定义性）约束

\(\lambda = \sum_{j \in J} \lambda_j ,\)
\(\delta_j = -G_j(\lambda_j) , j \in J ,\)

这些方程构成了 KKT 条件，它们是原问题最优解的必要条件。

请注意，这些方程与固定 \(\lambda\) 问题的最优性条件的区别仅在于：参数 \(\alpha\) 现在必须被选取使得 \(\pi + \lambda U''(\lambda) = \alpha\)，其中 \(\lambda = \sum_{j \in J} \lambda_j\) 是变量，而不是被选取使得后一个约束在 \(\lambda\) 固定时成立。

现在将 \(\lambda\) 视为变量，并令 \(\alpha(\lambda)\) 表示 \(\alpha\) 的值，该值与定义 \(\lambda_j, j \in J\) 的方程 (6.43) 共同得到 \(\sum_{j \in J} \lambda_j = \lambda\)。同样，令 \(\pi(\lambda)\) 表示满足 (6.44) 的 \(\pi\) 值，即，

\(\pi(\lambda) = \alpha(\lambda) + \lambda(-U''(\lambda)) .\)

因此，\(\pi(\lambda)\) 是作为总到达率 \(\lambda\) 函数表示的完整入场价格。

当

\(U'(\lambda) = \pi = \pi(\lambda) , \quad (6.45)\)

设施优化的所有必要条件均得到满足。

请注意，项 \(\lambda(-U''(\lambda))\) 不一定是非递减的。因此，可能存在多个满足 (6.45) 的 \(\lambda\) 值，即最优性必要条件的多个解。此处的情况与我们在第 2 章中对单一设施问题的分析完全相同，我们将读者引向该章，以讨论具有多个最优性条件解的效用函数类以及解唯一的类。

与固定到达率模型一样，我们发现设施最优通行费由以下给出

\(\delta_j = \pi - G_j(\lambda_j) = \pi - \alpha + \lambda_j G'_j(\lambda_j), \quad j \in J,\)

其中我们已使用 (6.43)。然而，现在 \(\pi\) 不再是任意的，必须满足方程 (6.44)。联合这两个方程得到通行费的以下表达式：

\(\delta_j = \lambda(-U''(\lambda)) + \lambda_j G'_j(\lambda_j), \quad j \in J.\)

回顾，设施 \(j\) 的社会最优通行费仅为外部效应 \(\lambda_j G'_j(\lambda_j)\)。与第 2 章单一设施模型一样，我们看到在设施最优情况下，额外的非负项，

\(\lambda(-U''(\lambda)),\)

被加到每个通行费中。

这种对通行费的加成对最优总到达率有什么影响？在社会最优的情况下，与到达率 \(\lambda\) 相关的完整价格由 \(\alpha(\lambda)\) 给出，即使 \(\sum_{j \in J} \lambda_j = \lambda\) 的 \(\alpha\) 值，其中每个 \(\lambda_j\) 都是方程 (6.43) 的解。在设施最优的情况下，与到达率 \(\lambda\) 相关的完整价格由 \(\pi(\lambda) = \alpha(\lambda) + \lambda(-U''(\lambda)) \ge \alpha(\lambda)\) 给出。因此，设施最优的供给曲线均匀地位于社会最优的供给曲线之上，从而可知它与需求曲线（\(U'(\lambda)\) 的图像）在较小的 \(\lambda\) 值处相交。（参见图 6.1。）即，

\(\lambda^* \le \lambda^*.\)

### 6.1.3.4 重尾奖励

如果在多设施环境中，当 \(\lambda \to 0\) 时 \(\lambda U'(\lambda) \to \infty\)，会发生什么情况？回顾，如果奖励分布 \(F(x) = P\{R < x\}\) 具有重尾且当 \(x \to \infty\) 时 \(xF(x) \to \infty\)，则会出现这种情况（参见第 2 章第 2.3.3 节）。在第 2 章的单一设施模型中，我们看到在这种情况下，设施运营商可以通过选择任意小的到达率（等价地，收取任意大的通行费）来获得任意大的利润。

不出所料，在带有合作设施的多设施环境中也是如此。仍需考察当 \(\lambda \to 0\) 时，到达率 \(\lambda\) 如何分配给各个设施。我们将发现，使用到达率 \(\lambda_j, j \in J\) 作为决策变量的设施优化问题公式（即问题 (F)）很方便，我们在此为方便起见重写如下：

\(\begin{aligned} \max_{(\pi, \lambda_j, j \in J)} \quad & \lambda \pi - \sum_{j \in J} \lambda_j G_j(\lambda_j) \\ \text{(F) s.t.} \quad & \sum_{j \in J} \lambda_j = \lambda, \\ & U'(\lambda) = \pi, \end{aligned}\)

\(\lambda_j \ge 0, \quad j \in J.\)

![](img/704c4163085b3594b6cf3b05535f948a_251_0.png)

图 6.1 可变 \(\lambda\) 的 S.O. 和 F.O. 供需曲线对比

现在考虑一个固定的任意 \(\lambda\)。令 \(\pi = U'(\lambda)\)。由于 \(\lambda \pi\) 是固定的，与该 \(\lambda\) 值对应的最优 \(\lambda_j, j \in J\) 将求解以下最小化问题：

\(\min_{\{\lambda_j, j \in J\}} \sum_{j \in J} \lambda_j G_j(\lambda_j)\)
\(\text{s.t. } \sum_{j \in J} \lambda_j = \lambda,\)
\(\lambda_j \ge 0, \quad j \in J.\)

该问题的必要且充分的 KKT 条件为

\(\alpha \le G_j(\lambda_j) + \lambda_j G'(\lambda_j), \quad j \in J,\)
\(\alpha = G_j(\lambda_j) + \lambda_j G'(\lambda_j), \quad \text{if } \lambda_j > 0, \quad j \in J,\)
\(\sum_{j \in J} \lambda_j = \lambda,\)
\(\lambda_j \ge 0, \quad j \in J.\)

假设设施按以下顺序排列

\(G_1(0) < G_2(0) < \cdots < G_n(0).\)

（为简化起见，我们假设严格不等式。允许等式所需的修改是简单明了的，我们留给读者。）





### 定理 6.9

对于足够小的 \(\lambda > 0\)，合作设施最优到达率分配为：\(\lambda_1 = \lambda; \lambda_j = 0, j = 2, 3, ..., n.\)

证明 只需证明该分配在足够小的 \(\lambda\) 下满足上述 KKT 条件。由于 \(G_1(\lambda_1) + \lambda_1 G'_1(\lambda_1)\) 是 \(\lambda_1\) 的连续函数，对于足够小的 \(\lambda\)，我们有 \(\alpha = G_1(\lambda) + \lambda G'_1(\lambda) < G_j(0), j \neq 1\)，因此 \(\alpha = G_1(\lambda_1) + \lambda_1 G'_1(\lambda_1), \alpha < G_j(\lambda_j) + \lambda_j G'_j(\lambda_j), j \neq 1, \sum_{j \in J} \lambda_j = \lambda,\) 其中 \(\lambda_1 = \lambda\) 且 \(\lambda_j = 0, j \neq 1\)。因此 KKT 条件得到满足。

作为该定理的推论，我们有：推论 6.10 假设 \(\lambda U'(\lambda) \to \infty\) 当 \(\lambda \to 0\)。那么合作设施最优解在 \(\lambda \to 0\) 时具有无界的目标函数。最优解包括将总到达率 \(\lambda\) 分配给设施 1（即无流量等待成本 \(G_j(0)\) 最小的设施），然后令 \(\lambda \to 0\)。

##### 6.1.3.5 竞争设施

假设现在每个设施都有一个独立的运营商，该运营商设定该设施的通行费，其目标是最大化该设施的总利润。我们再次假设设施的运营成本是固定的，因此最大化设施 j 的利润等同于最大化来自使用该设施的客户支付的通行费所获得的收入，\(\lambda_j \delta_j,\)。

像往常一样，假设到达的客户是个体优化者，通行费的任何特定值集合 \(\delta_j\) 都将导致满足平衡条件 (6.2)-(6.7) 的到达率 \(\lambda_j\)。与合作设施模型一样，我们将关注总到达率 \(\lambda\) 为正的情况。那么平衡条件可以写成以下形式：

\(U'(\lambda) = \pi, \sum_{j \in J} \lambda_j = \lambda, G_j(\lambda_j) + \delta_j \ge \pi, j \in J, \lambda_j(G_j(\lambda_j) + \delta_j - \pi) = 0, j \in J, \lambda_j \ge 0, j \in J.\)

每个（竞争的）收入最大化设施运营商都寻求找到其设施的通行费值以最大化其收入，以上述平衡条件为约束。我们寻求通行费的纳什均衡解，即一组 \(\delta_j, j \in J\) 的值，使得在每个设施 \(j\) 中，\(\delta_j\) 在假设 \(\delta_k, k \neq j\) 不变的情况下最大化该设施的收入 \(\lambda_j \delta_j\)。换句话说，没有设施运营商可以通过单方面更改其通行费值而获益（即在其设施上实现更大的收入）。

针对特定设施 \(j\)，通行费集合 \(\{\delta_k, k \in J\}\) 满足相对于该设施的纳什均衡特征，如果 \(\delta_j\) 在以上述 i.o. 平衡条件为约束（其中 \(\delta_k, k \neq j\) 固定）的情况下最大化 \(\lambda_j \delta_j\)。也就是说，\(\delta_j\) 在以下问题中取得最大值：

```
max \(\lambda_j \delta_j\)
s.t. \(\pi \le \delta_k + G_k(\lambda_k), k \in J\),
\(\pi = \delta_k + G_k(\lambda_k), \text{if } \lambda_k > 0, k \in J\),
\(\sum_{k \in J} \lambda_k = \lambda\),
\(U'(\lambda) = \pi\),
\(\lambda_k \ge 0, k \in J\),
```

其中 \(\delta_k, k \neq j\) 固定。

在所有到达率均为正的情况下，每个问题 (F_j) 的表述简化。与第 2 章的单设施模型和前一节的合作设施模型一样，我们可以使用约束 \(\pi = \delta_j + G_j(\lambda_j)\) 来在目标函数中替换 \(\delta_j\)。因此，在这种情况下，设施 \(j\) 的优化问题的等价表述如下：

```
max \(\lambda_j(\pi - G_j(\lambda_j))\)
s.t. \(U'(\lambda) = \pi\),
\(\pi = \delta_k + G_k(\lambda_k), k \in J\),
\(\sum_{k \in J} \lambda_k = \lambda\),
```

其中 \(\delta_k, k \neq j\) 固定。

##### 6.1.3.6 竞争设施：固定总到达率

在本小节中，我们考虑固定总到达率 \(\lambda\) 的情况下的竞争设施最优解。

我们将从特例 \(n=2\) 开始分析。为了使论述简单，我们将假设在最优解中两个设施的到达率均为正。在这种情况下，设施 1（\(\delta_2\) 固定）的优化问题形式如下：

```
max
\(\{\pi, \delta_1, \lambda_2\} \quad \lambda_1 \delta_1\)
s.t. \(\pi = \delta_1 + G_1(\lambda_1),\)
\(\quad \pi = \delta_2 + G_2(\lambda_2),\)
\(\quad \lambda_1 + \lambda_2 = \lambda,\)
\(\quad \lambda_1 \ge 0, \lambda_2 \ge 0.\)
```

使用等式约束消去变量 \(\pi\) 和 \(\lambda_2\)，我们得到以下等价表述：

```
max
\(\{\lambda_1, \delta_1\} \quad \lambda_1 \delta_1\)
s.t. \(\delta_1 = \delta_2 + G_2(\lambda - \lambda_1) - G_1(\lambda_1),\)
\(0 \le \lambda_1 \le \lambda.\)
```

使用等式约束在目标函数中替换 \(\delta_1\) 得到

```
max
\(\{\lambda_1\} \quad \lambda_1(\delta_2 + G_2(\lambda - \lambda_1) - G_1(\lambda_1))\)
s.t. \(\delta_1 = \delta_2 + G_2(\lambda - \lambda_1) - G_1(\lambda_1),\)
\(0 \le \lambda_1 \le \lambda.\)
```

等式约束现在仅用于定义 \(\delta_1\)，在优化中可以忽略。

对 \(\lambda_1\) 对目标函数求导，得到 \(\delta_2\) 固定时，\(\lambda_1 \in (0, \lambda)\) 的值对设施 1 最优的以下（必要的一阶）条件：

```
\(\delta_1 = \delta_2 + G_2(\lambda - \lambda_1) - G_1(\lambda_1) = \lambda_1(G'_1(\lambda_1) + G'_2(\lambda - \lambda_1)). \quad (6.46)\)
```

对称地，\(\delta_1\) 固定时，\(\lambda_2 \in (0, \lambda)\) 的值对设施 2 最优的（必要的一阶）条件为：

```
\(\delta_2 = \delta_1 + G_1(\lambda - \lambda_2) - G_2(\lambda_2) = \lambda_2(G'_1(\lambda - \lambda_2) + G'_2(\lambda_2)). \quad (6.47)\)
```

用 \(\lambda_1\) 重写 (6.47) 得到

```
\(\delta_2 = (\lambda - \lambda_1)(G'_1(\lambda_1) + G'_2(\lambda - \lambda_1)).\)
```

并从方程 (6.46) 中减去该方程得到

```
\(\delta_1 - \delta_2 = (2\lambda_1 - \lambda)(G'_1(\lambda_1) + G'_2(\lambda - \lambda_1)).\)
```

但是客户个体最优性的平衡条件意味着

```
\(\delta_1 - \delta_2 = G_2(\lambda - \lambda_1) - G_1(\lambda_1).\)
```

结合这两个方程得到

```
\(G_2(\lambda - \lambda_1) - G_1(\lambda_1) = (2\lambda_1 - \lambda)(G'_1(\lambda_1) + G'_2(\lambda - \lambda_1)). \quad (6.48)\)
```

该方程的解（注意解不一定唯一）是 \(\lambda_1\) 的内部设施最优值的候选解。然后可以使用方程 \(\lambda_1 + \lambda_2 = \lambda\) 找到 \(\lambda_2\) 的设施最优值。

### 备注 11

注意方程 (6.46) 和 (6.47) 也可以结合，得出两个设施的设施最优通行费与到达率之间的以下有趣关系：

```
\(\frac{\delta_1}{\lambda_1} = \frac{\delta_2}{\lambda_2}.\)
```

还要注意，该问题的全价 \(\pi\) 满足以下方程

```
\(\pi = G_1(\lambda_1) + \lambda_1 G'_1(\lambda_1) + \lambda_1 G'_2(\lambda_2),\)
\(\pi = G_2(\lambda_2) + \lambda_2 G'_2(\lambda_2) + \lambda_2 G'_1(\lambda_1).\)
```

设施 1 的通行费有两个组成部分：\(\lambda_1\) 边际增加对该设施等待成本的外部效应 \(\lambda_1 G'_1(\lambda_1)\)，以及第二个组成部分 \(\lambda_1 G'_2(\lambda_2)\)，后者衡量由 \(\lambda_1\) 边际增加引起的设施 2 等待成本的增加。

### 备注 12

让我们再次用决策变量 \(\lambda_1\) 来看设施 1（给定固定值 \(\delta_2\)）的优化问题：

```
\(\max_{\{\lambda_1\}} \lambda_1(\delta_2 + G_2(\lambda - \lambda_1) - G_1(\lambda_1))\)
s.t. \(0 \le \lambda_1 \le \lambda.\)
(6.49)
```

考虑设施 1 的以下“替代”效用函数：

```
\(U_1(\lambda_1) := \int_0^{\lambda_1} (\delta_2 + G_2(\lambda - \nu_1)) d\nu_1, 0 \le \lambda_1 \le \lambda.\)
```

则

```
\(U'_1(\lambda_1) = \delta_2 + G_2(\lambda - \lambda_1), 0 \le \lambda_1 \le \lambda,\)
```

优化问题 (6.49) 可以重写为：

```
\(\max_{\{\lambda_1\}} \lambda_1 U'_1(\lambda_1) - \lambda_1 G_1(\lambda_1)\)
s.t. \(0 \le \lambda_1 \le \lambda.\)
```

由于 \(G_2(\cdot)\) 是非负、非递减且连续的函数，函数 \(U_1(\lambda_1)\) 是非递减、凹且可微的，因此满足效用函数的默认假设。因此，我们可以将设施 1 的优化问题解释为寻找具有一效用函数 \(U_1(\lambda_1)\)、等待成本函数 \(G_1(\lambda_1)\) 和最大到达率 \(\lambda\) 的单个设施的设施最优到达率。正如我们多次指出的那样，这个问题反过来等价于具有变换效用函数 \(\bar{U}_1(\lambda_1) := \lambda_1 U'_1(\lambda_1)\) 的社会优化问题。然而，一般来说，\(\bar{U}_1(\lambda_1)\) 可能既不是非递减的也不是凹的。如果它是凹的，那么在 \(\delta_2\) 固定的情况下，设施 1 优化问题的解是唯一的。由



当然，同样的观察也适用于设施 2 的优化问题，其中 \(\delta_1\) 固定，*mutatis mutandis*。（请注意，即使每个优化问题都有唯一解，仍可能存在多个纳什均衡。）

从动态角度来看竞争性设施优化问题具有启发性。鉴于设施 2 收取的通行费为 \(\delta_2\)，设施 1 的“最佳回应”是选择通行费 \(\delta_1\) 和相应的到达率 \(\lambda_1\) 以最大化其收入。这可以通过求解问题 (6.49) 以获得最优 \(\lambda_1\)，然后令 \(\delta_1\) 等于 \(\lambda_1(G'_1(\lambda_1) + G'_2(\lambda - \lambda_1))\) 来实现。然后，设施 2 对此 \(\delta_1\) 值的最佳回应是通过求解对称优化问题得到 \(\lambda_2\)，并令 \(\delta_2\) 等于 \(\lambda_2(G'_2(\lambda_2) + G'_1(\lambda - \lambda_2))\)。如果得到的 \(\delta_2\) 值等于起始值，则 \((\delta_1, \delta_2)\) 构成竞争性设施优化问题的纳什均衡。如果不相等，原则上可以将此过程作为离散时间动态系统算法的基础，沿第 3 章讨论的思路，分析其收敛性。我们将此作为练习留给读者。

## 示例：具有线性等待成本的 M/M/1 设施。

假设两个设施均为稳态运行的 M/M/1 排队系统，且具有线性等待成本函数：

\(G_j(\lambda_j) = \frac{h_j}{\mu_j - \lambda_j}, \quad j=1,2.\)

我们假设 \(\mu_j > \lambda, j=1,2\)，因此将所有流量分配给任一设施是可行的。首先，我们表明在这种情况下，转换后的替代效用函数 \(\tilde{U}_j(\lambda_j) = \lambda_j U'_j(\lambda_j)\) 是单调递增且凹的，因此每个设施的“最佳回应”最优性条件存在唯一解。仅需考虑设施 1。我们有

\(U'_1(\lambda_1) = \delta_2 + G_2(\lambda - \lambda_1)\)
\(= \delta_2 + \frac{h_2}{\mu_2 - \lambda + \lambda_1},\)

因此

\(\tilde{U}'_1(\lambda_1) = U'_1(\lambda_1) + \lambda_1 U''_1(\lambda_1)\)
\(= \delta_2 + \frac{h_2}{\mu_2 - \lambda + \lambda_1} - \frac{\lambda_1 h_2}{(\mu_2 - \lambda + \lambda_1)^2}\)
\(= \delta_2 + \frac{h_2(\mu_2 - \lambda)}{(\mu_2 - \lambda + \lambda_1)^2} \ge 0.\)

因此 \(\tilde{U}_1(\cdot)\) 是单调递增的。而且，

\[
\begin{aligned}
\tilde{U}''_1(\lambda_1) &= 2U''_1(\lambda_1) + \lambda_1 U'''_1(\lambda_1) \\
&= \frac{-2h_2}{(\mu_2 - \lambda + \lambda_1)^2} + \frac{2h_2 \lambda_1}{(\mu_2 - \lambda + \lambda_1)^3} \\
&= \frac{-2h_2(\mu_2 - \lambda)}{(\mu_2 - \lambda + \lambda_1)^2} \le 0 .
\end{aligned}
\]

因此 \(\tilde{U}_1(\cdot)\) 是凹的。因此，设施 1 对设施 2 的通行费 \(\delta_2\) 的最佳回应是一阶最优性条件的唯一解，在此情况下该条件简化为：

\(\frac{h_1}{(\mu_1 - \lambda_1)^2} - \frac{h_2}{(\mu_2 - \lambda + \lambda_1)^2} = \delta_2 .\)

对称地，设施 2 对设施 1 的通行费 \(\delta_1\) 的最佳回应也同样成立，*mutatis mutandis*。

现在考虑条件 (6.48)，为了使 \((\lambda_1, \lambda_2)\) 成为竞争性设施优化问题的纳什均衡，必须满足该条件。该条件可以重写为对称形式（受 \(\lambda_1 + \lambda_2 = \lambda\) 限制）：

\(G_1(\lambda_1) + (\lambda_1 - \lambda_2)G'_1(\lambda_1) = G_2(\lambda_2) + (\lambda_2 - \lambda_1)G'_2(\lambda_2)\)

对于本示例，该方程变为：

\(\frac{h_1}{\mu_1 - \lambda_1} + \frac{(\lambda_1 - \lambda_2)h_1}{(\mu_1 - \lambda_1)^2} = \frac{h_2}{\mu_2 - \lambda_2} + \frac{(\lambda_2 - \lambda_1)h_2}{(\mu_2 - \lambda_2)^2}\)

令 \(x_1 := \mu_1 - \lambda_1\)，\(x_2 := \mu_2 - \lambda_2\)，\(\mu := \mu_1 + \mu_2\)，\(c := \mu - \lambda\)，且 \(b := \mu_2 - \mu_1\)。不失一般性，假设 \(b \ge 0\)（\(\mu_2 \ge \mu_1\)）。代换并进行代数简化后，我们得到以下等价方程：

\(h_1 \cdot x_2^2(x_2 - b) = h_2 \cdot x_1^2(x_1 + b)\)
\(x_1 + x_2 = c\)

将第一个方程中的 \(x_2\) 替换为 \(c - x_1\) 得到：

\(h_1 \cdot (c - x_1)^2(c - x_1 - b) = h_2 \cdot x_1^2(x_1 + b) .\)

该方程右侧在 \(x_1 \in (0, c)\) 上为正且严格递增。左侧在 \(x_1 \in (0, c - b)\) 上为正，在 \(x_1 \in (c - b, c)\) 上为负；在 \(x_1 \in (0, c - 2b/3)\) 上严格递减，在 \(x_1 \in (c - 2b/3, c)\) 上严格递增。因此，该方程在 \((0, c)\) 内有唯一解，且该解位于区间 \((0, c - b)\) 内。

图 6.2 说明了这一结果。参数为 \(\mu_1 = 400\)，\(\mu_2 = 600\)，\(\lambda = 500\)，\(h_1 = 0.00002\)，\(h_2 = 0.0001\)。（因此，\(c = 500\)，\(b = 200\)。）

现在让我们将注意力转向超过两个设施（\(n > 2\)）的问题，其中设施 \(j\) 的优化问题有以下表述（其中 \(\delta_k, k \neq j\) 固定）：

**(F_j)**
\(\max_{(\delta_j, \lambda_k: k \in J, k \neq j)} \lambda_j \delta_j\)
s.t.
\(\pi = \delta_k + G_k(\lambda_k) , k \in J ,\)
\(\sum_{k \in J} \lambda_k = \lambda .\)

![](img/704c4163085b3594b6cf3b05535f948a_258_0.png)

图 6.2 两个竞争性 M/M/1 设施的纳什均衡

现在，将拉格朗日乘数 \(\beta_k, k \in J\) 附加到涉及 \(\pi\) 的约束上，将拉格朗日乘数 \(\alpha\) 附加到最后一个约束上，并构造拉格朗日函数：

\(L(\delta_j; \lambda_k, k \in J; \pi) = \lambda_j \delta_j - \sum_{k \in J} \beta_k (\pi - \delta_k - G_k(\lambda_k)) - \alpha \left( \sum_{k \in J} \lambda_k - \lambda \right)\)

对决策变量 \(\delta_j, \lambda_k, k \in J\) 和 \(\pi\) 对拉格朗日函数求导，得到以下一阶最优性条件：

\[
\begin{aligned}
\frac{\partial L}{\partial \delta_j} &= \lambda_j + \beta_j = 0, \\
\frac{\partial L}{\partial \lambda_j} &= \delta_j + \beta_j G'_j(\lambda_j) - \alpha = 0, \\
\frac{\partial L}{\partial \lambda_k} &= \beta_k G'_k(\lambda_k) - \alpha = 0, \quad k \neq j, \\
\frac{\partial L}{\partial \pi} &= - \sum_{k \in J} \beta_k = 0.
\end{aligned}
\]

联合并简化，我们得到

\[
\begin{aligned}
\delta_j &= \lambda_j G'_j(\lambda_j) + \alpha, \quad (6.50) \\
\alpha &= \beta_k G'_k(\lambda_k), \quad k \neq j, \quad (6.51) \\
\lambda_j &= \sum_{k \neq j} \beta_k. \quad (6.52)
\end{aligned}
\]

结合约束

\(\lambda = \sum_{k \in J} \lambda_k ,\)
\(\delta_k = \pi - G_k(\lambda_k) , k \in J ,\)

这些方程构成了 *KKT* 条件，这是原问题最优解所必需的。

请注意，作为这些方程的结果，

\(\delta_j = \lambda_j G'_j(\lambda_j) + \beta_k G'_k(\lambda_k) , k \neq j .\)

该方程推广了 \(n=2\) 情况下 \(\delta_j\) 的方程，以及当 \(n=2\) 时 \(\beta_k = \lambda_j\) 的事实（当 \(j=1, k=2\)，以及当 \(j=2, k=1\) 时）。

##### 6.1.3.7 竞争设施：可变总到达率

回顾，在总到达率 \(\lambda\) 可变且效用函数为 \(U(\lambda)\) 的情况下，每个设施 \(j\) 的优化问题可以写成：

**(F_j)**
\(\max_{(\delta_j, \lambda_k, k \in J, \pi)} \lambda_j (\pi - G_j(\lambda_j))\)
s.t. \(\pi = \delta_k + G_k(\lambda_k) , k \in J ,\)
\(\sum_{k \in J} \lambda_k = \lambda ,\)
\(U'(\lambda) = \pi ,\)

其中 \(\delta_k, k \neq j\) 固定。（同样，为简化起见，我们假设所有到达率均为正。）通行费集合 \(\{\delta_k, k \in J\}\) 构成竞争设施运营商的纳什均衡，如果连同一组到达率 \(\lambda_j, j \in J\)、总到达率 \(\lambda\) 和全价 \(\pi\)，它们同时对所有 \(j \in J\) 满足优化问题 \((\mathbf{F}_j)\)。

现在，将拉格朗日乘数 \(\beta_k, k \in J\) 附加到涉及 \(\pi\) 的约束上，将拉格朗日乘数 \(\alpha\) 和 \(\beta\) 附加到最后两个约束上，并构造拉格朗日函数：

\(L(\delta_j, \lambda_k, k \in J, \pi) := \lambda_j \delta_j - \sum_{k \in J} \beta_k (\pi - \delta_k - G_k(\lambda_k))\)
\(- \alpha \left( \sum_{k \in J} \lambda_k - \lambda \right) - \beta (U'(\lambda) - \pi) .\)

对决策变量 \(\delta_j, \lambda_k, k \in J\)、\(\lambda\) 和 \(\pi\) 对拉格朗日函数求导，得到以下一阶最优性条件：

\(\frac{\partial L}{\partial \delta_j} = \lambda_j + \beta_j = 0 ,\)
\(\frac{\partial L}{\partial \lambda_j} = \delta_j + \beta_j G'_j(\lambda_j) - \alpha = 0 ,\)



\(\frac{\partial L}{\partial \lambda_k} = \beta_k G'_k(\lambda_k) - \alpha = 0, \quad k \neq j,\)
\(\frac{\partial L}{\partial \lambda} = \alpha - \beta U''(\lambda) = 0,\)
\(\frac{\partial L}{\partial \pi} = - \sum_{k \in J} \beta_k + \beta = 0.\)

综合并化简，可得

\(\delta_j = \lambda_j G'_j(\lambda_j) + \alpha, \quad (6.53)\)
\(\alpha = \beta_k G'_k(\lambda_k), \quad k \neq j, \quad (6.54)\)
\(\alpha = (-\lambda_j + \sum_{k \neq j} \beta_k) U''(\lambda). \quad (6.55)\)

结合约束条件

\(\lambda = \sum_{k \in J} \lambda_k,\)
\(\delta_k = \pi - G_k(\lambda_k), \quad k \in J,\)

这些方程构成了KKT条件，它是原问题最优解所必需的。

请注意，作为这些方程的结果，

\(\delta_j = \lambda_j G'_j(\lambda_j) + \beta_k G'_k(\lambda_k), \quad k \neq j.\)

这在形式上与固定到达率 \(\lambda\) 的情况相同。区别在于，现在 \(\alpha\) —— 即 \(\beta_k G'_k(\lambda_k), k \neq j\) 的公共值 —— 也必须满足方程

\(\alpha = (-\lambda_j + \sum_{k \neq j} \beta_k) U''(\lambda),\)

而在固定到达率 \(\lambda\) 的情况下，\(\alpha\) 是一个参数，其值被选定以使约束条件 \(\sum_{k \in J} \lambda_k = \lambda\) 得以满足。

##### 6.1.3.8 线性效用函数

现在考虑线性效用函数的特例，\(U(\lambda) = r \cdot \lambda\)。在这种情况下 \(U''(\lambda) \equiv 0\)。因此 \(\alpha = 0\)，最优性条件蕴含 \(\delta_j = \lambda_j G'_j(\lambda_j)\)。因此，在总到达率可变的竞争服务器情况下，设施最优解与社会最优解重合，正如我们在第2章研究的单一设施模型中所见的那样。此外，线性效用函数使问题完全可分，因此每个服务器可以最大化其利润，而无需考虑其他服务器在做什么。

##### 6.1.3.9 重尾回报

在本节中，我们再次考虑当 \(\lambda \to 0\) 时 \(\lambda U'(\lambda) \to \infty\) 会发生什么，但现在是在竞争设施的环境下。

在合作设施的情况下，我们看到设施运营商共同行动可以通过收取任意高的过路费（并且，顺便提一下，将所有流量导向零流量等待成本最小的设施）来获得任意大的总收入。结果是，满足的客户需求比例微乎其微。从先验角度来看，当设施竞争时，是否会出现同样的现象尚不清楚。事实上，经济直觉表明，设施之间的竞争应该导致满足的需求比例显著更大，甚至可能接近社会最优解。然而，我们将看到，情况不一定如此。

回顾一下，一组过路费 \(\{\delta_j, j \in J\}\) 是竞争设施运营商的纳什均衡，如果对于每个 \(j \in J\)，\(\delta_j\) 在以下问题中取得最大值，

```
max_{\{\pi, \delta_j, \lambda_k, k \in J\}} \lambda_j \delta_j
(F_j) \quad s.t. \quad \pi \le \delta_k + G_k(\lambda_k), \quad k \in J,
\pi = \delta_k + G_k(\lambda_k), \quad \text{if } \lambda_k > 0, \quad k \in J,
\sum_{k \in J} \lambda_k = \lambda,
U'(\lambda) = \pi,
\lambda_k \ge 0, \quad k \in J,
```

其中 \(\delta_k, k \neq j\) 固定。

让我们首先关注两个设施的情况。设施1的问题则采取如下形式，

```
max_{\{\lambda_1, \delta_1, \lambda_k, k=1,2\}} \lambda_1 \delta_1
s.t. \quad U'(\lambda) \le \delta_k + G_k(\lambda_k), \quad k=1,2,
U'(\lambda) = \delta_k + G_k(\lambda_k), \quad \text{if } \lambda_k > 0, \quad k=1,2,
\lambda_1 + \lambda_2 = \lambda,
\lambda_k \ge 0, \quad k=1,2,
```

其中 \(\delta_2\) 固定。由于 \(\lambda_1 = 0\) 的解显然是次优的，我们可以使用等式 \(\delta_1 = U'(\lambda) - G_1(\lambda_1)\)，将其代入目标函数中替换 \(\delta_1\)，从而得到等价问题，

```
max_{\{\lambda_k, k=1,2\}} \lambda_1 (U'(\lambda) - G_1(\lambda_1))
s.t. \quad U'(\lambda) \le \delta_2 + G_2(\lambda_2),
U'(\lambda) = \delta_2 + G_2(\lambda_2), \quad \text{if } \lambda_2 > 0,
\lambda_1 + \lambda_2 = \lambda,
\lambda_k \ge 0, \quad k=1,2,
```

其中 \(\delta_2\) 固定且 \(\delta_1 = U'(\lambda) - G_1(\lambda_1)\)。设施2的问题是对称的。

我们首先考虑一个特例，乍一看可能似乎缺乏实际意义：等待成本恒定的情况。

### 定理 6.11

假设当 \(\lambda \downarrow 0\) 时 \(\lambda U'(\lambda) \uparrow \infty\)。假设每个设施的等待成本是恒定的：对于所有 \(\lambda_k \ge 0, k = 1, 2\)，\(G_k(\lambda_k) = G_k(0)\)。那么，每一对满足 \(\delta_1 - \delta_2 = G_2(0) - G_1(0)\) 的过路费 \((\delta_1, \delta_2)\) 都会为竞争设施产生一个纳什均衡。作为结果，存在纳什均衡，其总到达率任意小，且至少有一个设施获得任意大的利润。

### 证明

考虑一对任意的过路费 \((\delta_1, \delta_2)\)，满足 \(\delta_1 - \delta_2 = G_2(0) - G_1(0)\)。设 \(\lambda, \lambda_1, \text{和 } \lambda_2\) 是以下条件的一个解，

$U'(\lambda) = \delta_1 + G_1(0), \qquad (6.56)$
$U'(\lambda) = \delta_2 + G_2(0), \qquad (6.57)$
$\lambda = \lambda_1 + \lambda_2, \qquad (6.58)$
$\lambda_k \ge 0, \qquad k = 1, 2. \qquad (6.59)$

那么我们就有一个个体最优均衡。请注意，\(\lambda\) 是唯一的，但 \(\lambda_1\) 和 \(\lambda_2\) 可以是任何非负数且和为 \(\lambda\)。

我们需要证明，在假设另一设施不改变其过路费的情况下，任何一家设施都没有动机单方面偏离其选择的过路费。显然，任何一家设施都没有动机提高其过路费，因为这会导致所有流量都流向另一家设施。那降低过路费呢？假设设施1将其过路费从 \(\delta_1\) 降低到 \(\delta_1 - \epsilon_1\)，其中 \(\epsilon_1 > 0\)。结果，总到达率将变为 \(\lambda + \epsilon\)，其中 \(\epsilon > 0\)，且所有流量都将流向设施1。新的个体最优均衡将满足条件

$U'(\lambda + \epsilon) = \delta_1 + \epsilon_1 + G_1(0) < \delta_2 + G_2(0) = U'(\lambda),$

其中 \(\lambda_1 = \lambda + \epsilon\) 且 \(\lambda_2 = 0\)。设施1获得的额外利润将是

$(\lambda + \epsilon)[U'(\lambda + \epsilon) - G_1(0)] - \lambda_1(U'(\lambda) - G_1(0)) = (\lambda + \epsilon)U'(\lambda + \epsilon) - \lambda_1 U'(\lambda) - \epsilon G_1(0).$

但是，由于 \((\lambda + \epsilon)[U'(\lambda + \epsilon)]\) 是 \(\epsilon\) 的递减函数，当让 \(\epsilon \to 0\) 时，这种额外利润最大化。因此，设施1会希望选择一个趋于无穷小的 \(\epsilon\)，以在最大化利润的同时捕获所有流量。结果是，在极限情况下，设施1的过路费仍等于 \(\delta_1\)，但现在设施1的到达率为 \(\lambda_1 = \lambda\)。相关的个体最优均衡解仍然满足条件 (6.56)-(6.59)，具有相同的 \(\delta_1, \delta_2\) 和 \(\lambda\) 值，但现在 \(\lambda_1 = \lambda\) 且 \(\lambda_2 = 0\)。

当然，同样的论点也适用于设施2：给定固定的 \(\delta_1\) 值，它将通过选择过路费 \(\delta_2 - \epsilon_2\) 并让 \(\epsilon_2 \to 0\) 来最大化其利润。相关的个体最优均衡解将具有相同的 \(\delta_1, \delta_2\) 和 \(\lambda\) 值，但现在 \(\lambda_1 = 0\) 且 \(\lambda_2 = \lambda\)。$\blacksquare$

也许这种行为在最佳回复离散时间动态算法（参见第3章）的背景下最容易理解，其中设施轮流选择其过路费。结果将是，过路费和总到达



![](img/704c4163085b3594b6cf3b05535f948a_263_0.png)

图 6.3 M/M/1 排队的等待成本函数

速率不变，但到达率对 \((\lambda_1, \lambda_2)\) 将在 \((\lambda, 0)\) 和 \((0, \lambda)\) 之间交替。

当然，在现实世界中，“微小”降低通行费的概念并无任何意义。但每个设施仍有动力将其通行费降低到最小可能的量。结果可能是总到达率随时间“缓慢攀升”，但增长速度在感兴趣的时间尺度上可能非常小且可忽略。我们的理想化模型捕捉了这种行为的极限情况。

此外，在现实的拥塞模型中，假设等待成本是恒定的似乎并无意义。然而，可以想象一种情况：对于足够小的 \(\lambda\)，等待成本是恒定的，并且直到到达率达到某个阈值才开始增加。（确实，存在一些经典排队模型，其中会出现这种属性，例如，一个 \(GI/GI/1\) 排队系统，其中到达间隔时间和服务时间的分布使得 \(P\{T \ge S\} = 1\)，对于参数 \(\lambda\) 的足够小值，其中 \(S\) 和 \(T\) 分别是通用服务时间和通用到达间隔时间。）此外，对于某些排队系统，等待成本函数起初增长非常缓慢（之后增长更快），并且对于相对较小的 \(\lambda\) 值可以很好地用常数近似。一个例子是具有线性等待成本的稳态 \(M/M/1\) 排队系统，其中

```
G_k(\lambda_k) = \frac{h_k}{\mu_k - \lambda_k}, \quad 0 \le \lambda_k < \mu_k .
```

（参见图 6.3。）

## 定理 6.12

假设当 \(\lambda \to 0\) 时 \(\lambda U'(\lambda) \to \infty\)。还假设存在一个 \(\bar{\lambda} > 0\)，使得 \(\lambda U'(\lambda)\) 在 \(\lambda \in (0, \bar{\lambda}]\) 上严格递减。设 \(n\) 为任意正整数。那么对于所有 \(\lambda > 0\)，存在一个 \(\lambda^0 \in (0, \lambda)\)，使得从 \(\lambda^0\) 开始的序列离散时间算法至少需要 \(n\) 次迭代才能达到 \(\lambda\)。

### 证明

设 \(\lambda^0 \in [0, \bar{\lambda}]\) 并令 \(\delta_0^2 := U'(\lambda^0) - G_2(\lambda^0)\)。设 \(\delta_1 := U'(\lambda^0) - G_1(0)\)。则

```
U'(\lambda^0) = \delta_0^2 + G_2(\lambda^0) = \delta_1 + G_1(0) ,
```

因此，\(\lambda_1 = 0\) 和 \(\lambda_2 = \lambda^0\)（其中 \(\lambda = \lambda_1 + \lambda_2\)）构成了对应于给定通行费对 \((\delta_1, \delta_0^2)\) 的个体最优均衡分配。

我们将把序列离散时间算法应用于此起始点，设施 1 在迭代 k=1 时选择新通行费 \(\delta_1\)，设施 2 在迭代 k=2 时选择新通行费 \(\delta_2\)，设施 1 在迭代 k=3 时选择新通行费 \(\delta_1\)，设施 2 在迭代 k=4 时选择新通行费 \(\delta_2\)，以此类推。

在迭代 k=1 时，设施 1 的问题形式如下

```
max_{(\lambda_1, \lambda_2)} \lambda_1(U'(\lambda) - G_1(\lambda_1))

s.t. U'(\lambda) \le \delta_0^2 + G_2(\lambda_2) ,
    U'(\lambda) = \delta_0^2 + G_2(\lambda_2) . \text{ if } \lambda_2 > 0 ,
    \lambda_1 + \lambda_2 = \lambda ,
    \lambda_1 \ge 0, \lambda_2 \ge 0 ,
```

其中 \(\delta_1 = U'(\lambda) - G_1(\lambda_1)\)，且 \(\delta_0^2\) 固定为 \(\delta_0^2 = U'(\lambda^0) - G_2(\lambda^0)\)。（请注意，设施 1 提高其通行费从来都不是最优的，因为在当前解中 \(\lambda_1 = 0\)。因此，我们只关注通行费的降低，或者说 \(\lambda_1\) 的正值。）设 \(\lambda^1\) 为（唯一的）解

```
U'(\lambda) = \delta_0^2 + G_2(0) ,
```

并注意到 \(\lambda^1 > \lambda^0\)。假设 \(\lambda^1 < \bar{\lambda}\)。那么设施 1 选择 \(\lambda_1 = \lambda > \lambda^1\) 是次优的，因为对于任何这样的选择，\(\lambda_2 = 0\)，且 \(\lambda U'(\lambda) - G_1(\lambda_1)\) 在 \(\lambda \in (0, \bar{\lambda}]\) 上严格递减。因此，不失一般性，假设 \(\lambda_1 = \lambda^1\)（其中 \(\lambda_2 = 0\)）最大化了上述问题中的目标函数。（如果不是，则 \(\lambda^1\) 提供了 \(\lambda\) 新值的上界，后续证明仍然适用，*作必要修改后*。）我们有

```
U'(\lambda^1) = \delta_1^1 + G_1(\lambda^1) = \delta_0^2 + G_2(0) .
```

因此，\(\lambda_1 = \lambda^1\) 和 \(\lambda_2 = 0\)（其中 \(\lambda = \lambda_1 + \lambda_2\)）构成了对应于给定通行费对 \((\delta_1^1, \delta_0^2)\) 的个体最优均衡分配。设 \(\eta_1 := G_1(\lambda^1) - G_1(0)\) 和 \(\epsilon_1 := \lambda^1 - \lambda^0\)。至此完成迭代 k=1。

对于迭代 \(k=2\)，设施 1 和设施 2 的角色互换。设施 2 的问题形式如下

```
\(\max_{(\lambda_1, \lambda_2, \lambda)} \quad \lambda_2(U'(\lambda) - G_2(\lambda_2))\)
\(\text{s.t.} \quad U'(\lambda) \le \delta_1^1 + G_1(\lambda_1) ,\)
\(\quad \quad U'(\lambda) = \delta_1^1 + G_1(\lambda_1) \text{ , if } \lambda_1 > 0 ,\)
\(\quad \quad \lambda_1 + \lambda_2 = \lambda ,\)
\(\quad \quad \lambda_1 \ge 0 , \lambda_2 \ge 0 ,\)
```

其中 \(\delta_2 = U'(\lambda) - G_2(\lambda_2)\)，且 \(\delta_1^1\) 固定为 \(\delta_1^1 = U'(\lambda^1) - G_1(\lambda^1)\)。设 \(\lambda^2\) 为（唯一的）解

```
\(U'(\lambda) = \delta_1^1 + G_1(0) ,\)
```

并注意到 \(\lambda^2 > \lambda^1\)。假设 \(\lambda^2 < \bar{\lambda}\)。同样，设施 2 选择 \(\lambda_2 = \lambda > \lambda^2\) 是次优的，因为对于任何这样的选择，\(\lambda_1 = 0\)，且 \(\lambda(U'(\lambda) - G_2(\lambda))\) 在 \(\lambda \in (0, \bar{\lambda})\) 上严格递减。因此，不失一般性，假设 \(\lambda_2 = \lambda^2\)（其中 \(\lambda_1 = 0\)）最大化了上述问题中的目标函数。我们有

```
\(U'(\lambda^2) = \delta_1^1 + G_1(0) = \delta_2^2 + G_2(\lambda^2) ,\)
```

因此，\(\lambda_1 = 0\) 和 \(\lambda_2 = \lambda^2\)（其中 \(\lambda = \lambda_1 + \lambda_2 = \lambda^2\)）构成了对应于给定通行费对 \((\delta_1^1, \delta_2^2)\) 的个体最优均衡分配。设 \(\eta_2 := G_2(\lambda^2) - G_2(0)\) 和 \(\epsilon_2 := \lambda^2 - \lambda^1\)。至此完成迭代 \(k=2\)。

此过程重复进行，直到达到迭代 \(n\)。图 6.4 说明了 \(n=4\) 时算法的迭代过程。

现在假设 \(n\) 是给定的正整数。上述分析表明，如果 \(\lambda^n \in (0, \bar{\lambda}]\)，则序列离散时间动态算法从 \(\lambda^0\) 开始在 \(n\) 步内达到 \(\lambda^n\)，前提是 \(\lambda^0 = \lambda^n - \sum_{k=1}^n \epsilon_k > 0\)。因此，我们需要检查对于给定的 \(n\) 是否 \(\sum_{k=1}^n \epsilon_k < \lambda^n\)。为此，设

```
\(s_k := \frac{U'(\lambda^{k-1}) - U'(\lambda^k)}{\lambda^k - \lambda^{k-1}} ,\)
```

并注意到

```
\(\epsilon_k := \frac{\eta_k}{s_k} \le \frac{G(\lambda^{k-1}) - G(0)}{s_k} ,\)
```

\(k = 1, ..., n\)，其中 \(G(\lambda) := \max \{G_1(\lambda), G_2(\lambda)\}, \lambda \ge 0\)。考虑特定的 \(k, 1 \le k \le n\)。根据均值定理可得

```
\(s_k = -U''(\tilde{\lambda}) ,\)
```

对于某个 \(\tilde{\lambda} \in [\lambda^{k-1}, \lambda^k]\)。但是，根据 \(\lambda U''(\lambda)\) 在 \(\lambda \in (0, \bar{\lambda}]\) 上严格递减的假设，可得

```
\(-U''(\tilde{\lambda}) > U'(\tilde{\lambda})/\tilde{\lambda} \ge U'(\lambda^k)/\lambda^k .\)
```





![](img/704c4163085b3594b6cf3b05535f948a_266_0.png)

图 6.4 离散时间序列算法示意图

结合这些不等式可得

```
\epsilon_k \le \frac{G(\lambda^{k-1}) - G(0)}{s_k}
< \frac{G(\lambda^{k-1}) - G(0)}{U'(\lambda^k)/\lambda^k}
\le \frac{G(\lambda^n) - G(0)}{U'(\lambda^n)/\lambda^n}
```

从而

```
\sum_{k=1}^n \epsilon_k < n \left( \frac{\lambda^n(G(\lambda^n) - G(0))}{U'(\lambda^n)} \right) .
```

因此，$\sum_{k=1}^n \epsilon_k < \lambda^n$ 如果

```
\frac{U'(\lambda^n)}{G(\lambda^n) - G(0)} > n .
```

由于 $U'(\lambda)$ 随 $\lambda \to 0$ 单调递增，而 $G(\lambda) - G(0)$ 单调递减，只要选取 $\lambda^n$ 足够小，就可以保证该不等式成立。

现在令 $\lambda > 0$ 为任意值。为了使算法从 $\lambda^0$ 达到 $\lambda$，它必须首先达到 $\lambda^n = \lambda_0 + \sum_{k=1}^n \epsilon_k$。我们刚刚表明，通过选取 $\lambda^n$ 足够小（这等价于选取 $\lambda_0$ 足够小），这将需要（至少）$n$ 次迭代。因此，从 $\lambda^0$ 达到 $\lambda$ 至少需要 $n$ 次迭代。

### 6.2 最优服务速率

在本节中，我们考虑并行设施，其中设施的服务速率是决策变量，而不是到达率。我们的模型类似于 6.1 节开头介绍的模型，只是现在每个设施的等待成本取决于可变服务速率，并且每个设施的服务速率都有一个关联的服务成本函数。我们的模型也可以看作是第 5 章第 5.2.2 节模型对并行设施的推广。为方便读者，我们在此提供完整模型的自包含描述。

我们考虑一个具有 $n$ 个独立并行设施的系统，具有可变服务速率 $\mu_j$ 和固定到达率 $\lambda_j$，其中 $j \in J := \{1, ..., n\}$。变量 $\mu_j$ 衡量设施 $j$ 忙碌时单位时间内完成的服务平均数量。例如，当服务设施是 $G/G/1/G$ 排队时，$\mu_j$ 是单服务器的服务速率（预期服务时间的倒数）。在本节中，$\mu_j$ 将是一个决策变量，从可行区域 $B_j \subseteq [0, \infty)$ 中选择，$j \in J$。我们的默认假设是 $B_j = [0, \infty)$。

我们假设在每个设施中，每个客户的平均等待成本是该设施服务速率的函数。对于给定的服务速率 $\mu_j$，令 $G_j(\mu_j)$ 表示设施 $j$ 中作业的平均等待成本，对问题期间到达的所有客户进行平均。我们对每个 $G_j(\mu_j)$ 做出与第 5 章单设施模型相同的假设；我们在此重复它们以便于参考。

对于所有 $j \in J$，我们假设 $G_j(\mu_j)$ 在 $\mu_j > \lambda_j$ 时定义良好、有限且关于 $\mu_j$ 可微，且对于 $0 \le \mu_j \le \lambda_j$ 有 $G_j(\mu_j) = \infty$。我们还假设 $G_j(\mu_j)$ 在 $\mu_j > \lambda_j$ 时关于 $\mu_j$ 严格递减，并且当 $\mu_j \downarrow \lambda_j$ 时 $G_j(\mu_j) \to \infty$。

最后，对于每个设施 $j \in J$，存在一个服务成本率 $c_j(\mu_j)$，它衡量以速率 $\mu_j$ 运行设施所关联的单位时间平均成本。我们的默认假设是 $c_j(\cdot)$ 是 $\mu_j \in B_j$ 的一个非递减、凸且可微函数，且 $c_j(0) = 0$，当 $\mu_j \to \infty$ 时 $c_j(\mu_j) \to \infty$，其中 $j \in J$。

与单设施的情况一样，由于到达率是固定的，在当前背景下，个体最优性和设施最优性的标准不相关。

#### 6.2.1 社会最优性

令 $\boldsymbol{\mu} := (\mu_1, ..., \mu_n)$。当决策标准是社会最优性时，要最小化的目标函数由

\( C(\boldsymbol{\mu}) := \sum_{j \in J} \left( c_j(\mu_j) + \lambda_j G_j(\mu_j) \right) \)。

给出。

由于 $C(\boldsymbol{\mu})$ 是可分的，我们可以分别最小化每一项。因此，设施 $j$ 的问题是最小化 $c_j(\mu_j) + \lambda_j G_j(\mu_j)$。该问题在第 5 章中已求解。特别是，可以推断设施 $j$ 的社会最优服务速率 $\mu_j^*$ 是方程

\(c'_j(\mu_j) + \lambda_j \frac{\partial}{\partial \mu_j} G_j(\mu_j) = 0 . \tag{6.60}\)

在 $(\lambda_j, \infty)$ 中的唯一解。

读者可参阅第 5 章第 5.2.2 节以获取更多结果。

##### 6.2.1.1 固定总服务速率

考虑上述问题的一个变体，其中没有服务成本（$c_j(\cdot) \equiv 0, j \in J$），但总服务速率 $\mu = \sum_{j \in J} \mu_j$ 是固定的。那么社会优化问题采用以下形式：

\(\begin{aligned} \min_{\{\mu_j \in J\}} & \sum_{j \in J} \lambda_j G_j(\mu_j) \\ \text{s.t.} & \sum_{j \in J} \mu_j = \mu, \\ & \mu_j > \lambda_j, \quad j \in J. \end{aligned} \tag{6.61}\)

我们可以使用拉格朗日乘数 $\alpha$ 来求解此问题，将等式约束纳入目标函数。拉格朗日最小化问题为：

\(\begin{aligned} \min_{\{\mu_j \in J\}} & \sum_{j \in J} \lambda_j G_j(\mu_j) + \alpha(\sum_{j \in J} \mu_j - \mu) \\ \text{s.t.} & \mu_j > \lambda_j, \quad j \in J. \end{aligned} \tag{6.62}\)

(6.62) 的解由 $\alpha$ 参数化，$\alpha$ 可以解释为每单位时间每单位服务速率的归属成本。令 $\mu_j^*(\alpha)$ 表示队列 $j$ 作为 $\alpha$ 的函数的最优服务速率。如果选择 $\alpha$ 使得 $\sum_{j \in J} \mu_j^*(\alpha) = \mu$，那么我们就解决了原始社会优化问题。问题 (6.62) 是可分的，因此我们可以分别为每个设施最小化目标函数中的各项。这导致 $n$ 个独立的最小化问题，每个都与第 5 章第 5.2.2 节中的单设施示例具有相同的形式，即，

\(\min_{\{\mu_j: \mu_j > \lambda_j\}} \{ \lambda_j G_j(\mu_j) + \alpha \mu_j \} .\)

可以推断 $\mu_j^*(\alpha)$ 是以下最优性条件的唯一解：

\(-\lambda_j \frac{\partial}{\partial \mu_j} G_j(\mu_j) = \alpha . \tag{6.63}\)

##### 6.2.1.2 示例：具有线性等待成本的 M/M/1 排队

我们现在考虑特殊情况，其中每个设施由稳态运行的 M/M/1 排队组成，并具有线性等待成本函数。具体来说，我们假设设施 $j$ 的到达过程是参数为 $\lambda_j, j \in J$ 的泊松过程。每个设施的连续服务时间是独立同分布的，服从参数为 $\mu_j, j \in J$ 的指数分布。令 $h_j$ 表示设施 $j, j \in J$ 中在系统中等待的每个客户单位时间的成本。

设施 $j$ 中每个客户的预期稳态等待成本为

```
$$G_j(\mu_j) = \frac{h_j}{\mu_j - \lambda_j}, \mu_j > \lambda_j, \quad (6.64)$$
```

对于 $0 \le \mu_j \le \lambda_j$ 有 $G_j(\mu_j) = \infty$。在这种情况下，设施 $j$ 的拉格朗日最小化问题采用以下形式

```
$$\min_{\{ \mu_j : \mu_j > \lambda_j \}} \left\{ \frac{\lambda_j h_j}{\mu_j - \lambda_j} + \alpha \mu_j \right\},$$
```

其解为

```
$$\mu_j^* = \mu_j^*(\alpha) = \lambda_j + \sqrt{\lambda_j h_j / \alpha}. \quad (6.65)$$
```

（参见第 1 章第 1.1 节。）现在我们有了 $\mu_j^*(\alpha)$ 作为 $\alpha$ 的函数的显式表达式，可以选择 $\alpha$ 以满足约束 $\sum_{j \in J} \mu_j = \mu$。

```
$$\mu = \sum_{j \in J} \mu_j^*(\alpha) = \sum_{j \in J} \lambda_j + \sqrt{\alpha^{-1}} \sum_{j \in J} \sqrt{\lambda_j h_j}.$$
```

因此，

```
$$\sqrt{\alpha^{-1}} = (\mu - \sum_{j \in J} \lambda_j) / \sum_{j \in J} \sqrt{\lambda_j h_j}.$$
```

将其代入 (6.65)，我们得到

```
$$\mu_j^* = \lambda_j + \left( \frac{\sqrt{\lambda_j h_j}}{\sum_{k \in J} \sqrt{\lambda_k h_k}} \right) \left( \mu - \sum_{k \in J} \lambda_k \right). \quad (6.66)$$
```

我们可以看到，服务速率的最优选择将总过剩服务能力 $\mu - \sum_{k \in J} \lambda_k$ 按各设施到达率与等待成本率乘积的平方根的比例分配给各个设施。

##### 6.2.1.3 推广：开放 Jackson 网络

考虑一个开放 Jackson 网络，由 $n$ 个节点组成，$j \in J$。每个节点 $j$ 由一个单指数服务器组成，平均服务速率为 $\mu_j$。客户从系统外部按照独立的泊松过程到达节点 $j$，其中节点 $j$ 的平均外部到达率为 $\nu_j$。在节点 $j$ 完成服务的客户接下来以概率 $r_{jk}$ 前往节点 $k$，与系统状态和先前访问的节点无关（客户的马尔可夫路由）。对于 $j \in J$，令

```
$$r_{j0} := 1 - \sum_{k=1}^n r_{jk},$$
```

因此 $r_{j0}$ 是客户在节点 $j$ 完成服务后离开系统的概率。假设 $\nu_j$ 和 $r_{jk}$ 使得客户



可以从系统外部到达任何节点，也可以从任何节点离开系统，无论是直接还是通过其他节点的路径间接到达。在这些条件下，交通方程

\(\lambda_j = v_j + \sum_{i=1}^n \lambda_i r_{ij}, \quad j \in J, \quad (6.67)\)

有唯一的正解，\(\{\lambda_j, j \in J\}\)，并且每个节点 \(j\) 在稳态下的行为类似于均匀到达率为 \(\lambda_j\) 和均匀服务率为 \(\mu_j\) 的 M/M/1 排队，前提是 \(\lambda_j < \mu_j, j \in J\)。

因此，节点 \(j\) 的稳态预期客户数由以下公式给出：

\(L_j(\mu_j) := \frac{\lambda_j}{\mu_j - \lambda_j}.\)

因此，关于 \(n\) 个并行排队的最优服务率 \(\mu_j^*\) 的上述所有结果都扩展到开放 Jackson 网络。

### 6.3 最优到达率和服务率

在本节中，我们考虑一个最优设计模型，其中设施 \(j \in J\) 的到达率（或通行费）和服务率都是设计变量。通行费和服务率共同决定了到达率，这是通过个体优化客户的均衡条件来实现的。

我们的模型基本上与第 6.1 节开头介绍的模型相同，但具有额外特征：每个设施的等待成本既取决于可变服务率，也取决于到达率，并且每个设施的服务率都有一个关联的服务成本函数。我们的模型也可以被视为第 5 章第 5.5 节模型对并行设施的推广。为方便读者，我们在此提供完整模型的自包含描述。

我们考虑一个具有 \(n\) 个独立并行设施的系统，具有可变服务率 \(\mu_j\) 和可变到达率 \(\lambda_j, j \in J := \{1, ..., n\}\)。变量 \(\mu_j\) 衡量设施 \(j\) 忙碌时每单位时间完成的平均服务数。例如，当服务设施是 GI/GI/1 排队时，\(\mu_j\) 是单服务器的服务率（预期服务时间的倒数）。在本节中，\(\mu_j\) 将是一个决策变量，从可行区域 \(B_j \subseteq [0, \infty), j \in J\) 中选择。我们的默认假设是 \(B_j = [0, \infty)\)。\(\lambda_j\) 的可行值集合表示为 \(A_j\)。我们的默认假设将是 \(A_j = [0, \mu_j)\)。

当总到达率为 \(\lambda = \sum_{j \in J} \lambda_j\) 时，系统每单位时间获得效用 \(U(\lambda)\)。和往常一样，我们假设 \(U(\lambda)\) 在 \(\lambda \ge 0\) 时是非递减、可微且凹的。

我们假设在每个设施中，每个客户的平均等待成本是该设施到达率和服务率的函数。对于给定的到达率 \(\lambda_j\) 和服务率 \(\mu_j\)，令 \(G_j(\lambda_j, \mu_j)\) 表示设施 \(j\) 中一项工作的平均等待成本，对问题期间到达的所有客户进行平均。我们对每个 \(G_j(\lambda_j, \mu_j)\) 作出与第 5 章单设施模型相同的假设；我们在此重复它们以便于参考。

对于所有 \(j \in J\)，我们假设 \(G_j(\lambda_j, \mu_j)\) 在 \((\lambda_j, \mu_j)\) 上定义良好、有限且可微，\(0 \le \lambda_j < \mu_j\)，且当 \(\lambda_j \ge \mu_j \ge 0\) 时 \(G_j(\lambda_j, \mu_j) = \infty\)。我们还假设：

- (i) 对于每个固定的 \(\mu_j > 0\)，\(G_j(\lambda_j, \mu_j)\) 在 \(\lambda_j\) 上严格递增，\(0 \le \lambda_j < \mu_j\)，并且当 \(\lambda_j \uparrow \mu_j\) 时 \(G_j(\lambda_j, \mu_j) \to \infty\)；
- (ii) 对于每个固定的 \(\lambda_j \ge 0\)，\(G_j(\lambda_j, \mu_j)\) 在 \(\mu_j\) 上严格递减，\(\mu_j > \lambda_j\)，并且当 \(\mu_j \downarrow \lambda_j\) 时 \(G_j(\lambda_j, \mu_j) \to \infty\)。

还可能有一项入场费（或通行费）\(\delta_j\)，对每个加入设施 \(j, j \in J\) 的客户收取。

最后，对于每个设施 \(j \in J\)，都有一个服务成本率 \(c_j(\mu_j)\)，它衡量以速率 \(\mu_j\) 运行设施所关联的平均单位时间成本。我们的默认假设是 \(c_j(\cdot)\) 是 \(\mu_j \in B_j\) 的非递减、凸且可微函数，且 \(c_j(0) = 0\) 以及当 \(\mu_j \to \infty\) 时 \(c_j(\mu_j) \to \infty, j \in J\)。（然而，在第 6.3.2.1 节中，我们也考虑了*凹*服务成本函数的情况。）

和往常一样，决策问题的解取决于谁在做决策以及使用什么标准。决策可以由个体客户做出，每个客户只关心自己的净效用（*个体最优*），也可以由客户整体的代理人做出，该代理人可能有兴趣最大化所有客户的总净效用（*社会最优*），或者由每个设施 \(j\) 的系统运营商做出，该运营商有兴趣最大化该设施的利润（*设施最优*）。

与单设施的情况一样，通行费可以是固定的，也可以是可变的。固定通行费模型的分析是相应单设施模型分析的直接扩展，留给读者。在本节余下部分，我们将假设通行费（以及到达率和服务率）是决策变量。

#### 6.3.1 个体最优

对于给定的通行费 \(\delta_j\) 和服务率 \(\mu_j\)，我们可以应用第 6.1.1 节的分析。回顾，个体最优的流量分配 \(\{\lambda_j^* \in J\}\) 唯一地满足条件 (6.2)-(6.7)。我们将这些条件重新写在下面，其中 \(G_j(\lambda_j)\) 现在写为 \(G_j(\lambda_j, \mu_j)，以指示对服务率的依赖：

\(U'(\lambda) \le \pi, \qquad (6.68)\)
\(\lambda(\pi - U'(\lambda)) = 0, \qquad (6.69)\)
\(\sum_{j \in J} \lambda_j = \lambda, \qquad (6.70)\)
\(G_j(\lambda_j, \mu_j) + \delta_j \ge \pi, j \in J, \qquad (6.71)\)

\(\lambda_j(G_j(\lambda_j, \mu_j) + \delta_j - \pi) = 0, \quad j \in J, \quad (6.72)\)
\(\lambda_j \ge 0, \quad j \in J. \quad (6.73)\)

#### 6.3.2 社会最优

现在从社会优化的角度考虑这个问题。目标是选择每个设施 \(j \in J\) 的到达率 \(\lambda_j\) 和服务率 \(\mu_j\)，以最大化每单位时间的稳态预期净收益（效用减去等待成本和服务成本之和）。因此，问题采取以下形式：

\(\max_{(\lambda, \lambda_j, \mu_j)} \quad U(\lambda) - \sum_{j \in J} (\lambda_j G_j(\lambda_j, \mu_j) + c_j(\mu_j))\)
\(\text{s.t.} \quad \sum_{j \in J} \lambda_j = \lambda,\)
\(0 \le \lambda_j < \mu_j, \quad j \in J. \quad (6.74)\)

我们使用拉格朗日乘数来消除总到达率上的等式约束，从而得到以下拉格朗日最大化问题：

\(\max_{(\lambda, \lambda_j, \mu_j)} \quad U(\lambda) - \sum_{j \in J} (\lambda_j G_j(\lambda_j, \mu_j) + c_j(\mu_j)) + \alpha(\sum_{j \in J} \lambda_j - \lambda) \quad (6.75)\)
\(\text{s.t.} \quad 0 \le \lambda_j \le \mu_j, \quad j \in J.\)

将拉格朗日目标函数重写为等价形式，

\(U(\lambda) - \alpha \lambda + \sum_{j \in J} [\lambda_j (\alpha - G_j(\lambda_j, \mu_j)) - c_j(\mu_j)] ,\)

揭示了对于任何固定的 \(\alpha\) 值，它在 \(\lambda\) 和 \((\lambda_j, \mu_j), j \in J\) 中是可分的。

对于整个系统，目标函数 \(U(\lambda) - \lambda \alpha\) 是单设施到达率优化问题（参见第 2 章）的目标函数，具有效用函数 \(U(\lambda)\) 和常数等待成本函数 \(G(\lambda) \equiv \alpha\)。该问题的必要（且充分）最优性条件为

\(U'(\lambda) \le \alpha, \quad \lambda \ge 0,\)
\(U'(\lambda) = \alpha, \quad \text{if } \lambda > 0 .\)

每个设施 \(j \in J\) 的目标函数是具有线性效用函数 \(\alpha \lambda_j\) 的单设施社会优化问题（具有可变到达率和服务率）的目标函数。该问题的必要最优性条件为

\(\alpha \le G_j(\lambda_j, \mu_j) + \lambda_j \frac{\partial}{\partial \lambda_j} G_j(\lambda_j, \mu_j), \quad \lambda_j \ge 0, \quad j \in J,\)
\(\alpha = G_j(\lambda_j, \mu_j) + \lambda_j \frac{\partial}{\partial \lambda_j} G_j(\lambda_j, \mu_j), \quad \text{if } \lambda_j > 0, \quad j \in J,\)
\(c_j'(\mu_j) = -\lambda_j \frac{\partial}{\partial \mu_j} G_j(\lambda_j, \mu_j), \quad j \in J .\)





在第5章第5.5.2节中，我们看到这些条件通常不足以保证全局最大对 \((\lambda_j, \mu_j)\)，因为目标函数通常不是共同凹的，即使 \(H_j(\lambda_j, \mu_j) = \lambda_j G_j(\lambda_j, \mu_j)\) 在 \(\lambda_j\) 中是凸的且在 \(\mu_j\) 中是凸的，并且 \(c_j(\mu_j)\) 在 \(\mu_j\) 中是凸的（我们的默认假设）。

将系统的最优性条件与每个设施的条件相结合，并添加约束 \(\sum_{j \in J} \lambda_j = \lambda\)，得出以下KKT条件，它们是原问题的必要（但通常不充分）条件：

```
\(\begin{aligned} U'(\lambda) \le \alpha, \lambda \ge 0, \quad (6.76) \\ U'(\lambda) = \alpha, \text{ if } \lambda > 0, \quad (6.77) \\ \lambda = \sum_{j \in J} \lambda_j, \quad (6.78) \\ \alpha \le G_j(\lambda_j, \mu_j) + \lambda_j \frac{\partial}{\partial \lambda_j} G_j(\lambda_j, \mu_j), \lambda_j \ge 0, j \in J, \quad (6.79) \\ \alpha = G_j(\lambda_j, \mu_j) + \lambda_j \frac{\partial}{\partial \lambda_j} G_j(\lambda_j, \mu_j), \text{ if } \lambda_j > 0, j \in J, \quad (6.80) \\ c'(\mu_j) = -\lambda_j \frac{\partial}{\partial \mu_j} G_j(\lambda_j, \mu_j), j \in J. \quad (6.81) \end{aligned}\)
```

与单设施问题一样，由于缺乏共同凹性，仅仅寻找这些条件的解是不够的。需要更仔细的分析。以下示例说明可能出现的复杂情况。

##### 6.3.2.1 示例：线性效用函数

假设效用函数是线性的：\(U(\lambda) = r \cdot \lambda\)。那么原始社会优化问题（6.74）是可分的，目标函数可以分别对每个设施 \(j \in J\) 进行最大化。

我们将遵循第5章第5.5.2.3节中介绍的单设施问题方法。每个设施 \(j\) 的社会优化问题形式如下

```
\(\begin{aligned} \max_{\lambda_j, \mu_j} B_j(\lambda_j, \mu_j) &:= r \cdot \lambda_j - \lambda_j G(\lambda_j, \mu_j) - c_j(\mu_j) \\ \text{s.t.} \quad 0 \le \lambda_j &< \mu_j \le \bar{\mu}_j, \end{aligned}\)
```

其中 \(\bar{\mu}_j \le \infty\)。我们做出以下假设（参见第5章第5.5.2.3节中的假设2和3）。

### 假设 1

在每个设施 \(j\) 中，服务成本 \(c_j(\mu_j)\) 是 \(\mu_j \in [0, \bar{\mu}_j]\) 的一个凹函数，严格递增且可微。

### 假设 2

单位时间的等待成本 \(H_j(\lambda_j, \mu_j) = \lambda_j G(\lambda_j, \mu_j)\) 采用以下形式

```
\(H_j(\lambda_j, \mu_j) = f_j(\lambda_j / \mu_j) ,\)
```

其中 \(f_j(\rho)\) 是 \(\rho \in [0, 1)\) 的一个凸函数，严格递增且可微，满足 \(f_j(0) = 0\)，\(\lim_{\rho \to 1-} f_j(\rho) = \infty\)，并且当 \(\rho \ge 1\) 时 \(f_j(\rho) = \infty\)。

对于给定的 \(\mu_j\) 值，令 \(\lambda_j(\mu_j)\) 表示在约束 \(0 \le \lambda_j < \mu_j\) 下，使设施 \(j\) 的目标函数 \(B_j(\lambda_j, \mu_j)\) 最大化的 \(\lambda_j\) 值。令 \(\mu_{j0}\) 为 \(r = G_j(0, \mu_j)\) 的唯一解。那么对于 \(0 \le \mu_j \le \mu_{j0}\)，有 \(\lambda_j(\mu_j) = 0\)。对于 \(\mu_j > \mu_{j0}\)，\(\lambda_j(\mu_j)\) 最大化凹函数 \(r \cdot \lambda_j - f_j(\lambda_j/\mu_j)\)，因此是最优性条件的一个解，
$$
r = \left(\frac{1}{\mu_j}\right) f'_j(\lambda_j/\mu_j) \ . \quad (6.82)
$$

令 \(\psi_j(\mu_j) := B_j(\lambda_j(\mu_j), \mu_j), \mu_j \ge 0\)。那么
$$
\psi_j(\mu_j) = r \cdot \lambda_j(\mu_j) - f_j(\lambda_j(\mu_j)/\mu_j) - c_j(\mu_j) \ .
$$

根据定理5.8，\(\psi_j(\mu_j)\) 不是凹函数。相反，它是 \(\mu_j\) 的凸函数，因此在 \(\mu_j\) 的可行区域的边界点处取得最大值。因此，设施 \(j\) 的社会最优对 \((\lambda_j^*, \mu_j^*)\) 要么是 \((0, 0)\)，要么是 \((\lambda_j(\bar{\mu}_j), \bar{\mu}_j)\)。由此可见，每个设施要么关闭，要么以最大可能的服务速率运行。

当然，线性效用函数是一种极端情况。当效用函数是严格凹函数时，特定设施 \(j\) 的最优解 \(\mu_j^*\) 可能位于该设施可行区域 \([0, \bar{\mu}_j]\) 的内部点。然而，仍然可能存在必要KKT条件的多个解，其中一些解是社会优化目标函数的相对极小值而非极大值。

##### 6.3.2.2 固定总到达率：设施主导

现在考虑总到达率 \(\lambda\) 固定的社会优化问题。问题现在采用以下形式：
$$
\min_{\{\lambda_j, \mu_j\}} \sum_{j \in J} (\lambda_j G_j(\lambda_j, \mu_j) + c_j(\mu_j))
$$
$$
\text{s.t.} \quad \sum_{j \in J} \lambda_j = \lambda, \quad (6.83)
$$
$$
0 \le \lambda_j \le \lambda, \quad j \in J \ .
$$

（添加冗余约束 \(\lambda_j \le \lambda\) 不会损失最优性。）

我们再次使用拉格朗日乘数来消除总到达率上的等式约束。考虑以下拉格朗日最小化问题：
$$
\min_{\{\lambda_j, \mu_j\}} \sum_{j \in J} (\lambda_j G_j(\lambda_j, \mu_j) + c_j(\mu_j)) - \alpha(\sum_{j \in J} \lambda_j - \lambda) \quad (6.84)
$$
$$
\text{s.t.} \quad 0 \le \lambda_j \le \lambda, \quad \mu_j > \lambda_j, \quad j \in J \ .
$$

可以轻松验证，如果 \(\{\lambda_j, \mu_j, j \in J\}\) 在给定 \(\alpha\) 且 \(\sum_{j \in J} \lambda_j = \lambda\) 时使拉格朗日问题达到最小值，那么 \(\{\lambda_j, \mu_j, j \in J\}\) 对原问题也是最优的。将拉格朗日目标函数改写为等价形式（省略常数项 \(\alpha\)），

\(\sum_{j \in J} [\lambda_j (G_j(\lambda_j, \mu_j) - \alpha) + c_j(\mu_j)],\)

这表明对于任何固定的 \(\alpha\) 值，它在 \(\{\lambda_j, \mu_j\}, j \in J\) 中是可分的。因此，我们可以分别对每个设施 \(j \in J\) 的到达率和服务率 \((\lambda_j, \mu_j)\) 最小化目标函数，受约束 \(0 \le \lambda_j \le \lambda\)。

每个设施 \(j\) 的拉格朗日最小化问题等价于一个具有可变到达率和服务率的单设施社会优化问题，其中具有一个线性效用函数 \(\alpha \lambda_j\)，其目标函数（需最大化）为

\(B_j(\lambda_j, \mu_j; \alpha) := \alpha \lambda_j - \lambda_j G_j(\lambda_j, \mu_j) - c_j(\mu_j).\)

即使在我们的默认假设下，即 \(H_j(\lambda_j, \mu_j) = \lambda_j G_j(\lambda_j, \mu_j)\) 在 \(\lambda_j\) 中是凸的且在 \(\mu_j\) 中是凸的，并且 \(c_j(\mu_j)\) 在 \(\mu_j\) 中是凸的，我们也知道 \(B_j(\lambda_j, \mu_j; \alpha)\) 不一定在 \(\lambda_j\) 和 \(\mu_j\) 中是共同凸的。事实上，当 \(c_j(\mu_j)\) 是线性的（或者更一般地，是凹的）时，最优解可能位于 \((\lambda_j, \mu_j)\) 可行区域的极点。我们在上一节中分析了这个问题，当时对 \(\mu_j\) 而不是 \(\lambda_j\) 设置了上界。基本上同样的分析适用于此，只是现在对 \(\mu_j\) 的上界是隐式的而非显式的。

与上一节一样，我们将采用假设1和假设2。令 \(\mu_{j0}\) 为 \(\alpha = G_j(0, \mu_j)\) 的唯一解。令 \(\mu_{j1}\) 为以下方程的唯一解

\(\alpha = \left( \frac{1}{\mu_j} \right) f'_j(\lambda_j / \mu_j).\)

对于 \(\mu_{j0} < \mu_j < \mu_{j1}\)，令 \(\tilde{\lambda}_j(\mu_j)\) 为以下方程的唯一解

\(\alpha = \left( \frac{1}{\mu_j} \right) f'_j(\lambda_j / \mu_j).\)

令 \(\lambda_j(\mu_j)\) 为在 \(0 \le \lambda_j \le \lambda\) 范围内最大化 \(B_j(\lambda_j, \mu_j; \alpha)\) 的 \(\lambda_j\) 值。那么

\(\lambda_j(\mu_j) := \begin{cases} = 0, & 0 \le \mu_j \le \mu_{j0} \\ := \tilde{\lambda}_j(\mu_j), & \mu_{j0} < \mu_j < \mu_{j1} \\ := \lambda, & \mu_{j1} \le \mu_j \le \infty. \end{cases}\)

现在令 \(\mu_j(\lambda)\) 表示在 \(\mu_j > \lambda\) 范围内最大化 \(B_j(\lambda_j, \mu_j; \alpha)\) 的 \(\mu_j\) 值。令 \(\psi_j(\mu_j) := B_j(\lambda_j(\mu_j), \mu_j; \alpha), 0 \le \mu_j < \infty\)。根据上一节中线性效用函数情况的分析，\(\psi_j(\mu_j)\) 在 \(\mu_j \in [0, \mu_{j1}]\) 上是凸的，因此 \(\psi_j(\mu_j)\) 在此范围内的最大值出现在 \(\mu_j = 0\) 或 \(\mu_j = \mu_j(\lambda)\) 处。

因此我们证明了以下引理。





### 引理 6.13 在假设 1 和 2 下，对于任何 \(\alpha \ge 0\)，设施 \(j\) 的拉格朗日极大化问题的最优对 \((\lambda_j(\alpha), \mu_j(\alpha))$，

$$
\max_{\{\lambda_j, \mu_j\}} B_j(\lambda_j, \mu_j; \alpha) := \alpha \lambda_j - \lambda_j G_j(\lambda_j, \mu_j) - c_j(\mu_j)
\quad \text{s.t.} \quad 0 \le \lambda_j \le \lambda, \quad \mu_j > \lambda_j,
$$

要么是 \((0,0)\)，要么是 \((\lambda, \mu_j(\lambda))$。

其余部分是找到一个 \(\alpha$ 的值，使得这些拉格朗日问题的解共同满足约束 \(\sum_{j \in J} \lambda_j = \lambda$。根据引理 6.13，当且仅当存在某个 \(j \in J$ 使得 \(\lambda_j = \lambda$，且对于 \(k \neq j$ 有 \(\lambda_k = 0$ 时，才会发生这种情况。

因此我们有以下定理。

### 定理 6.14 在假设 1 和 2 下，对于固定总到达率的问题，社会最优的到达率和服务率分配将所有流量分配给一个设施（设施主导）。

哪个设施 \(j$ 占主导地位当然取决于 \(\lambda$ 的值。由于所涉函数的连续性，对于每个设施 \(j$，存在一个（可能为空的）\(\lambda$ 值区间，在该区间内设施 \(j$ 占主导地位。所有此类区间的集合构成了 \(\lambda$ 可能取值区间 \([0, \infty)$ 的一个划分。

以下示例说明了这一现象。

### 示例：具有线性等待和服务成本的 M/M/1 设施。

考虑一个由 \(n$ 个并行设施组成的系统，其中设施 \(j \in J = \{1, \dots, n\}$ 在稳态下作为 \(M/M/1$ 排队系统运行，具有可变到达率 \(\lambda_j$ 和可变服务率 \(\mu_j$。设施 \(j$ 每位客户每单位时间的等待成本为 \(h_j$，因此

$$
G_j(\lambda_j, \mu_j) = \frac{h_j}{\mu_j - \lambda_j}, \quad 0 \le \lambda_j < \mu_j.
$$

每个设施 \(j \in J$ 的服务成本函数是线性的：

$$
c_j(\mu_j) = c_j \cdot \mu_j, \quad \mu_j \ge 0.
$$

我们在第 1 章第 1.3 节中分析了该模型的单设施版本。

对于该模型，设施 \(j$ 的拉格朗日极大化问题形式如下

$$
\max_{\{\lambda_j, \mu_j\}} B_j(\lambda_j, \mu_j; \alpha) := \alpha \cdot \lambda_j - \frac{\lambda_j h_j}{\mu_j - \lambda_j} - c_j \cdot \mu_j
\quad \text{s.t.} \quad 0 \le \lambda_j \le \lambda, \quad \mu_j > \lambda_j.
$$

对于给定的 \(\alpha$，我们有

$$
B_j(\lambda, \mu_j(\lambda); \alpha) = (\alpha - c_j)\lambda - 2\sqrt{\lambda h_j c_j},
$$

由此可得

$$
\lambda_j(\alpha) = \begin{cases} 0 & , \text{if } \alpha \le c_j + 2\sqrt{h_j c_j / \lambda} \\ \lambda & , \text{if } \alpha > c_j + 2\sqrt{h_j c_j / \lambda} \end{cases} .
$$

将 \(\alpha$ 作为 \(\lambda$ 的函数，定义

$$
\alpha_k(\lambda) := c_k + 2\sqrt{h_k c_k / \lambda} , \quad k \in J ,
$$

以及

$$
j(\lambda) := \arg \min_{\{k \in J\}} \alpha_k(\lambda) .
$$

那么，在所有设施 \(k \in J$ 中，设施 \(j = j(\lambda)$ 在被分配总到达率 \(\lambda$ 时达到最小总成本。即，\(C_j(\lambda) = \min_{k \in J} C_k(\lambda)$，其中

$$
C_k(\lambda) := c_k \lambda + 2\sqrt{\lambda h_k c_k} = \lambda \alpha_k(\lambda) , \quad k \in J .
$$

对于给定的 \(\lambda$，令 \(j = j(\lambda)$。社会最优到达率 \(\lambda_k^*, k \in J$ 由以下给出

$$
\lambda_j^* = \lambda ; \quad \lambda_k^* = 0 , k \neq j .
$$

社会最优服务率为

$$
\mu_j^* = \mu_j(\lambda) = \lambda + \sqrt{\lambda h_j / c_j} ; \quad \mu_k^* = 0 , k \neq j .
$$

\(\lambda$ 的值如何影响哪个设施占主导地位？对于特定的 \(\lambda$ 值，设施 \(j$ 占主导地位于设施 \(k$ 当且仅当 \(\alpha_j < \alpha_k$。（注意，此处我们以严格意义限定主导地位。）由此可得

- 1. 如果 \(c_j < c_k$ 且 \(h_j c_j < h_k c_k$，则对于所有 \(\lambda > 0$，设施 \(j$ 占主导地位于设施 \(k$。

- 2. 如果 \(c_j > c_k$ 且 \(h_j c_j < h_k c_k$，则

  当 \(0 < \lambda < 4 \left( \frac{\sqrt{h_k c_k} - \sqrt{h_j c_j}}{c_j - c_k} \right)^2$ 时，设施 \(j$ 占主导地位于设施 \(k$；

  当 \(\lambda > 4 \left( \frac{\sqrt{h_k c_k} - \sqrt{h_j c_j}}{c_j - c_k} \right)^2$ 时，设施 \(k$ 占主导地位于设施 \(j$。

图 6.5 说明了三个并行设施的主导关系，参数如下

| 设施 | c | h |
|----------|---|---|
| 1 | 10 | 90 |
| 2 | 20 | 20 |
| 3 | 30 | 30 |

##### 6.3.2.3 可变总到达率：设施主导

现在让我们回到总到达率 \(\lambda$ 为可变的社会优化问题。在本节中，我们再次做出假设 1 和 2。

![](img/704c4163085b3594b6cf3b05535f948a_278_0.png)

图 6.5 作为 \(\lambda$ 函数的设施主导

回顾该问题的一般形式为：

$$
\max_{(\lambda_j, \mu_j)} \quad U(\lambda) - \sum_{j \in J} (\lambda_j G_j(\lambda_j, \mu_j) + c_j(\mu_j))
$$
$$
\text{s.t.} \quad \sum_{j \in J} \lambda_j = \lambda,
$$
$$
0 \le \lambda_j < \mu_j, \quad j \in J.
$$
(6.85)

现在，对于任何特定的 \(\lambda$ 值（当然包括社会最优值），设施到达率 \(\{\lambda_j, j \in J\}$ 必须在 \(\lambda$ 固定为该值时最大化上述目标函数。也就是说，它们必须是前一节讨论的问题的最优解，该问题形式如下：

$$
\min_{\{\lambda_j, \mu_j\}} \quad \sum_{j \in J} (\lambda_j G_j(\lambda_j, \mu_j) + c_j(\mu_j))
$$
$$
\text{s.t.} \quad \sum_{j \in J} \lambda_j = \lambda,
$$
$$
0 \le \lambda_j \le \lambda, \quad j \in J.
$$
(6.86)

但我们已经表明（参见定理 6.14），该问题的一个最优解表现出设施主导；即，存在某个 \(j \in J$ 使得对于 \(k \neq j$ 有 \(\lambda_j = \lambda_k = 0$。根据上述推理，对于可变总到达率的问题也将如此，因此我们有以下定理。

### 定理 6.15 在假设 1 和 2 下，对于可变总到达率的问题，社会最优的到达率和服务率分配将所有流量分配给一个设施（设施主导）。

考虑一个特定的设施 \(j$。如前一节所观察到的，设施 \(j$ 将在一段（可能为空的）\(\lambda$ 值区间 \([\underline{\lambda}_j, \overline{\lambda}_j]$ 上占主导地位，其中 \(\underline{\lambda}_j \le \overline{\lambda}_j$。在这段区间内，社会优化问题的目标是最大化 \(U(\lambda) - C_j(\lambda)$，其中 \(j \in J$。

$$
C_j(\lambda) := \min_{\mu_j > \lambda} \{ \lambda G_j(\lambda, \mu_j) + c_j(\mu_j) \}, \lambda \ge 0.
$$ (6.87)

由于 \(C_j(\lambda)$ 是凹函数（参见第 6.3.2.1 节），函数 \(U(\lambda) - C_j(\lambda)$ 可能不是凹函数。事实上，当效用函数为线性时，即 \(U(\lambda) = r \cdot \lambda$，它可能是凸函数。因此，\(U(\lambda) - C_j(\lambda)$ 在区间 \([\underline{\lambda}_j, \overline{\lambda}_j]$ 上的最大值可能出现在端点之一，或出现在区间内部满足最优条件

$$
U(\lambda) = C_j'(\lambda) ,
$$

的某点。（可能存在多个这样的点。）

遵循上述观察所暗示的方法，在没有对所涉函数施加额外条件的情况下，没有简单的方法来求解社会优化问题。必须确定每个设施 \(j$ 占主导地位的区间 \([\underline{\lambda}_j, \overline{\lambda}_j]$，然后在每个这样的区间上找到 \(\lambda$ 的最优值，正如我们所指出的，这可能需要比较多个候选解。

另一种方法是首先为每个设施 \(j$ 求解一个单独的优化问题，其中寻求使以下单设施问题中的目标函数达到最大的对 \((\lambda_j, \mu_j)$：

$$
\max_{\lambda_j, \mu_j} \mathcal{U}_j(\lambda_j, \mu_j) := U(\lambda_j) - \lambda_j G_j(\lambda_j, \mu_j) - c_j(\mu_j)
\quad \text{s.t. } 0 \le \lambda_j \le \mu_j .
$$

我们在第 5 章第 5.5.2 节中讨论了此形式的问题。在那里我们看到，必要的 KKT 条件可能存在多个解，因此我们必须比较目标函数 \(\mathcal{U}_j(\lambda_j, \mu_j)$ 在各解处的值，以确定哪一个是全局最优的。

令 \((\lambda_j^*, \mu_j^*)$ 表示上述问题的全局最优对。那么，为了找到多设施问题的社会最优分配 \((\lambda^*, \lambda_k^*, \mu_k^*, k \in J)$，我们必须确定使

$$
\max_{\{j \in J\}} \mathcal{U}_j(\lambda_j^*, \mu_j^*) .
$$

达到最大值的设施 \(j$。这就是主导设施，社会最优解由以下给出

$$
\lambda_j^* = \lambda_j^*, \mu_j^* = \mu_j^* ;
$$
$$
\lambda_k^* = 0, \mu_k^* = 0, k \neq j .
$$

我们再次使用一个简单示例来说明这些观点。

### 示例：具有线性等待和服务成本的 M/M/1 设施。

考虑（再次）一个由 \(n$ 个并行设施组成的系统，其中设施 \(j \in J = \{1, \dots, n\}$ 在稳态下作为 \(M/M/1$ 排队系统运行，具有可变到达



速率，\(\lambda_j\)，以及可变服务速率，\(\mu_j\)。设施 \(j\) 每位客户每单位时间的等待成本为 \(h_j\)，因此

\(G_j(\lambda_j, \mu_j) = \frac{h_j}{\mu_j - \lambda_j}, \quad 0 \le \lambda_j < \mu_j.\)

每个设施 \(j \in J\) 的服务成本函数是线性的：

\(c_j(\mu_j) = c_j \cdot \mu_j, \quad \mu_j \ge 0.\)

对于任何给定的效用函数 \(U(\lambda)\)，由于设施主导性，社会优化问题可以写成

\(\text{max } U(\lambda) - C(\lambda)\)
\(\text{s.t. } \lambda \ge 0\)

其中 \(C(\lambda) := \min_{j \in J} C_j(\lambda)\) 且（参见上文公式 (6.87)）

\(C_j(\lambda) = \min_{(\mu_j)} \{ \lambda G_j(\lambda, \mu_j) + c_j(\mu_j) \}, \quad \lambda \ge 0, \quad j \in J.\)

对于本例，我们有

\(C_j(\lambda) = c_j \cdot \lambda + 2\sqrt{\lambda h_j c_j}, \quad \lambda \ge 0, \quad j \in J.\)

假设效用函数由以下给出

\(U(\lambda) = a\lambda \left( 1 - \frac{\lambda}{2\Lambda} \right), \quad 0 \le \lambda \le \Lambda.\)

请注意，\(U(\lambda)\) 是（严格）递增且（严格）凹的，且

\(U'(\lambda) = a(1 - \lambda/\Lambda),\)

在区间 \([0, \Lambda]\) 上。（回顾，当潜在客户以速率 \(\Lambda\) 到达并遵循概率性加入规则，且奖励服从均匀分布 \(F(r) = r/a, 0 \le r \le a\) 时，会出现此效用函数，此时有 \(U'(\Lambda) = \bar{F}/\Lambda a\)。参见第 2 章第 2.4 节和第 5 章第 5.5.2.1 节。）

与前一节相同的三个设施示例一样，在上述效用函数下，令 \(a = 50, \Lambda = 100\)，我们已在图 6.6 中绘制了函数 \(U(\lambda)\) 和 \(C(\lambda)\) 的图像。请注意，\(C^*(\lambda)\) 在 \(\lambda = 40\) 处存在不连续点，此时主导性从设施 2 转移到设施 1。\(U'(\lambda)\) 和 \(C'(\lambda)\) 图像的交点是内部最优解的候选点。* 在本例中，存在两个这样的点，\(\lambda^1\) 和 \(\lambda^2\)。前者是目标函数的局部最小值，后者是局部最大值。必须将 \(\lambda^2\) 处的目标函数值与 \(\lambda = 0\) 处的值进行比较，以确定全局最大值。

* 更一般地，任何满足 \(U'(\lambda-) - C'(\lambda-) \ge 0 \ge U'(\lambda) - C'(\lambda)\) 的点都是局部最大值，因此是全局最大值的候选点。

![](img/704c4163085b3594b6cf3b05535f948a_281_0.png)

图 6.6 并行设施示例中 \( U'(\lambda) \) 和 \( C'(\lambda) \) 的图像

#### 6.3.3 设施最优性

现在我们从设施运营商的角度考虑系统，其目标是设定服务速率和通行费以最大化其收入。与固定服务速率的情况一样，每个设施可能有自己的运营商（竞争设施），也可能由单一运营商管理所有设施（合作设施）。我们将首先考虑合作设施的情况。

### 6.3.3.1 合作设施

假设单一运营商（或一组合作运营商）为所有设施 \(j \in J\) 设定通行费 \(\delta_j\) 和服务速率 \(\mu_j\)。目标是最大化总利润，

```
\(\sum_{j \in J} [\lambda_j \delta_j - c_j(\mu_j)] ,\)
```

即，进入客户支付的通行费所得收入减去服务成本总和。

假设（如常）到达的客户是个体优化者，任何特定的服务速率 \(\mu_j\) 和通行费 \(\delta_j\) 组合都会导致到达速率 \(\lambda_j\) 满足均衡条件 (6.68)-(6.73)，我们在此以等价形式重写如下：

```
\( U'(\lambda) \le \delta_j + G_j(\lambda_j, \mu_j), \lambda_j \ge 0, j \in J \)
\( U'(\lambda) = \delta_j + G_j(\lambda_j, \mu_j), \text{ if } \lambda_j > 0, j \in J \)
\( \sum_{j \in J} \lambda_j = \lambda \)
```

（这里，为简单起见，我们再次假设 \(\lambda > 0\)。）

使用与第 6.1.3.1 节相同的论证，我们可以证明，寻找设施最优到达速率 \(\lambda_j^*\) 和服务速率 \(\mu_j^*\)，\(j \in J\)，归结为求解以下问题：

```
\(\text{max}_{\{\pi, \lambda_j, \mu_j, j \in J\}} \lambda U'(\lambda) - \sum_{j \in J} (\lambda_j G_j(\lambda_j, \mu_j) + c_j(\mu_j))\)
\(\text{s.t.}\)
\(\sum_{j \in J} \lambda_j = \lambda,\)
\(0 \le \lambda_j < \mu_j, \quad j \in J.\)
```

一组设施最优通行费 \(\delta^*\) 然后必须满足以下条件：

```
\(\delta_j \ge U'(\lambda^f) - G_j(\lambda_j^f, \mu_j^f), \quad j \in J\)
\(U'(\lambda^f) - G_j(\lambda_j^f, \mu_j^f), \quad \text{if } \lambda_j^f > 0, \quad j \in J,\)
```

其中 \(\lambda^f := \sum_{j \in J} \lambda_j^f\)。

上述优化问题等效于一个社会优化问题，其中效用函数 \(U(\lambda)\) 被 \(\lambda U'(\lambda)\) 取代（参见第 2 章第 2.1.3 节中单一设施设施优化问题的分析）。因此，我们可以应用前一节的分析。然而，现在除了等待成本函数 \(\lambda_j G_j(\lambda_j, \mu_j)\) 可能不共同凸之外，我们还必须面对这样一个事实：函数 \(\lambda U'(\lambda)\) 可能不是凹的。（它也可能不是非递减的。）

### 6.3.3.2 合作设施：固定总到达速率

在本小节中，我们考虑固定总到达速率 \(\lambda\) 情况下的合作设施最优解。问题采用以下形式：

```
\(\text{max}_{\{\pi, \lambda_j, \mu_j, j \in J\}} \sum_{j \in J} [\lambda_j \delta_j - c_j(\mu_j)]\)
\(\text{s.t.}\)
\(\pi \le \delta_j + G_j(\lambda_j, \mu_j), \quad j \in J,\)
\(\pi = \delta_j + G_j(\lambda_j, \mu_j), \quad \text{if } \lambda_j > 0, \quad j \in J,\)
\(\sum_{j \in J} \lambda_j = \lambda,\)
\(0 \le \lambda_j < \mu_j, \quad j \in J.\)
```

同样，我们可以将此问题转换为仅以 \(\pi\) 和 \(\lambda_j, \mu_j, j \in J\) 作为决策变量的问题，即：

```
\(\text{max}_{\{\pi, \lambda_j, \mu_j, j \in J\}} \lambda \pi - \sum_{j \in J} [\lambda_j G_j(\lambda_j, \mu_j) - c_j(\mu_j)] \quad (6.88)\)
\(\text{s.t.}\)
\(\sum_{j \in J} \lambda_j = \lambda,\)
\(0 \le \lambda_j < \mu_j, \quad j \in J.\)
```

一组设施最优通行费 \(\delta^f\) 然后必须满足以下条件：

```
\(\delta_j \ge \pi - G_j(\lambda_j^f, \mu_j^f), \quad j \in J, \quad (6.89)\)
\(= \pi - G_j(\lambda_j^f, \mu_j^f), \text{ if } \lambda_j^f > 0, \quad j \in J, \quad (6.90)\)
```

其中 \(\lambda^f := \sum_{j \in J} \lambda_j^f\)。

对于 \(\pi\) 的任何固定值，由于 \(\lambda\) 固定，问题采用以下形式：

```
\(\min_{(\lambda, \mu_j, j \in J)} \sum_{j \in J} [\lambda_j G_j(\lambda_j, \mu_j) + c_j(\mu_j)]\)
\(\text{s.t.} \quad \sum_{j \in J} \lambda_j = \lambda,\)
\(0 \le \lambda_j < \mu_j, \quad j \in J.\)
```

我们请读者参阅第 6.3.2.2 节，其中我们详细研究了此问题。特别是，我们表明（参见定理 6.14），如果假设 1 和 2 成立，那么到达速率和服务速率的最优分配会将所有流量分配给一个设施（_设施主导性_）。请注意，接收所有流量的设施取决于参数 \(\lambda\)，而不取决于 \(\pi\)。

现在让 \(\pi\) 再次成为变量，并考虑设施最大化问题 (6.88)。可以得出，此问题的最优解将所有流量分配给单一设施，该设施不依赖于 \(\pi\) 的值，并且通过允许 \(\pi\) 变得任意大，同时选择通行费 \(\delta_j\) 以满足条件 (6.89) 和 (6.90)，目标函数可以变得任意大。

因此，我们看到，具有固定总到达速率和各设施可变到达及服务速率的设施优化问题，具有我们在固定服务速率的相应问题中（在第 6.1.3.2 节）已经观察到的无界利润特性。然而，现在，对于 \(\pi\) 的每个固定值，到达速率和服务速率的最优分配表现出设施主导性。

### 6.3.3.3 合作设施：可变总到达速率

我们之前曾指出，具有可变总到达速率 \(\lambda\) 的设施优化问题等效于一个社会优化问题，其中效用函数 \(U(\lambda)\) 被 \(\tilde{U}(\lambda) := \lambda U'(\lambda)\) 取代。因此，对该问题的分析结合了单一设施模型分析中使用的技术（参见第 2 章第 1.3 节）来处理 \(\tilde{U}(\lambda)\) 可能不是凹的（甚至不是非递减的）这一事实，以及本章第 6.3.2 节中用于研究具有可变到达及服务速率 \(\lambda_j, \mu_j, j \in J\) 的社会优化问题的技术。我们将详细分析留给读者，但在此指出，（再次）如果假设 1 和 2 成立，那么到达速率和服务速率的最优分配会将所有



流量导向一个设施（*设施主导*）。由于该属性对总到达率 \(\lambda\) 的任何固定值都成立，因此无论 \(U(\lambda)\) 是凹的还是非递减的，该属性都成立。

##### 6.3.3.4 合作设施：重尾回报

与固定服务率的模型一样，我们关心在合作多设施环境中，当 \(\lambda \to 0\) 时 \(U'(\lambda) \to \infty\) 会发生什么。再次，我们期望设施运营商能够通过选择任意小的到达率（等价地，收取任意大的过路费）来获得任意大的利润。但我们也想知道，当 \(\lambda \to 0\) 时，每个设施的到达率和服务率如何变化。

我们将发现，使用到达率 \(\lambda_j\) 和服务率 \(\mu_j\)（\(j \in J\)）作为决策变量的设施优化问题公式很方便：

\[
\begin{aligned}
\max_{(\lambda, \mu_j: j \in J)} \quad & U'(\lambda) - \sum_{j \in J} (\lambda_j G_j(\lambda_j, \mu_j) + c_j(\mu_j)) \\
\text{s.t.} \quad & \sum_{j \in J} \lambda_j = \lambda, \\
& 0 \le \lambda_j < \mu_j, \quad j \in J.
\end{aligned}
\]

现在考虑一个固定的任意 \(\lambda\)。由于 \(\lambda U'(\lambda)\) 是固定的，与该 \(\lambda\) 值对应的最优 \(\lambda_j, j \in J\) 将求解以下最小化问题：

\[
\begin{aligned}
\min_{(\lambda_j, \mu_j: j \in J)} \quad & \sum_{j \in J} (\lambda_j G_j(\lambda_j, \mu_j) + c_j(\mu_j)) \\
\text{s.t.} \quad & \sum_{j \in J} \lambda_j = \lambda, \\
& 0 \le \lambda_j < \mu_j, \quad j \in J.
\end{aligned} \tag{6.91}
\]

同样，我们请读者参考第 6.3.2.2 节，其中我们表明（参见定理 6.14），如果假设 1 和 2 成立，那么到达率和服务率的最优分配会将所有流量分配给一个设施（*设施主导*）。特别是，对于所有足够小的 \(\lambda\)，同一个设施将接收所有流量。不失一般性，假设它是设施 1。因此，当 \(\lambda U'(\lambda) \to \infty\) 时，合作设施运营商可以通过将所有流量导向设施 1 并收取任意大的过路费来获得任意大的利润，符合上述结果。

本论证中使用的设施主导属性对所有到达率 \(\lambda\) 的值都成立，但它需要假设 1 和 2。如果我们只关心足够小的 \(\lambda\) 的设施主导，结果表明，我们可以在弱假设下建立这一结果，遵循与第 5 章第 5.5.2.3 节中使用的方法类似的方法。

### 假设 3

对于所有 \(j \in J\)，服务成本 \(c_j(\mu_j)\) 满足以下渐近条件：

\[
\liminf_{\mu_j \to \infty} \frac{c_j(\mu_j)}{\mu_j} > 0 . \tag{6.92}
\]

正如我们在第 5 章第 5.5.2.3 节中观察到的，假设 3 表示 \(c_j(\mu_j)\) 渐近地至少线性增长。

### 定理 6.16

假设假设 3 成立。那么存在 \(\lambda_0 > 0\)，使得对于 \(0 \le \lambda \le \lambda_0\)，由 (6.91) 给出的固定总到达率 \(\lambda\) 的问题的最优到达率和服务率表现出设施主导。也就是说，对于每个设施 \(j \in J\)，\(\lambda_j = \lambda, \mu_j = \mu_j(\lambda)\)，其中 \(\lambda_k = \mu_k = 0, k \neq j\)。

### 证明

为了求解问题 (6.91)，只需求解以下拉格朗日问题，其中拉格朗日乘数 \(\alpha\) 被选择使得 \(\sum_{j \in J} \lambda_j(\alpha) = \lambda\)：

\[
\begin{aligned}
\min_{(\lambda, \mu), j \in J} \quad & \sum_{j \in J} (\lambda_j G_j(\lambda_j, \mu_j) + c_j(\mu_j) - \alpha \lambda_j) \\
\text{s.t.} \quad & 0 \le \lambda_j < \mu_j, \quad j \in J.
\end{aligned} \tag{6.93}
\]

（这里，\(\lambda_j(\alpha), \mu_j(\alpha), j \in J\)，表示作为参数 \(\alpha\) 的函数的拉格朗日问题 (6.93) 的最优到达率和服务率。）该问题的目标函数是可分的，因此可以分别为每个设施 \(j \in J\) 求解。特定设施 \(j\) 的问题可以写成

\[
\begin{aligned}
\max_{(\lambda, \mu_j)} \quad & \alpha \lambda_j - \lambda_j G_j(\lambda_j, \mu_j) - c_j(\mu_j) \\
\text{s.t.} \quad & 0 \le \lambda_j < \mu_j .
\end{aligned}
\]

请注意，该问题的最优到达率 \(\lambda_j(\alpha)\) 在 \(\alpha\) 中是非递减的。

我们在第 5 章第 5.5.2.3 节中分析了这个问题。从假设 3 和定理 5.9 可以得出，存在 \(\alpha_{0j} > 0\)，使得对于 \(0 \le \alpha \le \alpha_{0j}\)，该问题的社会最优到达率和服务率为 \(\lambda_j = 0\) 和 \(\mu_j = 0\)。现在让我们对设施进行排序，使得

\[
\alpha_{01} < \alpha_{02} < \dots < \alpha_{0n}.
\]

（为简单起见，我们假设严格不等式。允许等式所需的修改是简单直接的，我们留给读者。）那么，对于 \(\alpha_{01} < \alpha \le \alpha_{02}\)，拉格朗日问题 (6.93) 的最优解为

\[
\lambda_1 = \lambda_1(\alpha) > 0 \ , \quad \mu_1 = \mu_1(\alpha) > 0 \ ; \qquad \lambda_k = 0 \ , \quad \mu_k = 0, \ k \neq 1 \ .
\]

由于 \(\lambda_j(\alpha)\) 在 \(\alpha\) 中是非递减的，因此存在 \(\lambda_0 > 0\)，使得对于 \(0 \le \lambda \le \lambda_0\)，使得 \(\sum_{j \in J} \lambda_j(\alpha) = \lambda\) 的 \(\alpha\) 值位于 \((\alpha_{01}, \alpha_{02}]\) 中。因此，对于 \(0 \le \lambda \le \lambda_0\)，该问题的最优解具有 \(\lambda_1 = \lambda, \mu_1 = \mu_1(\lambda)\)，其中 \(\lambda_k = \mu_k = 0, k \neq 1\)。

作为该定理的推论，我们有

### 推论 6.17

假设假设 3 成立且 \(\lambda U'(\lambda) \to \infty\) 当 \(\lambda \to 0\)。那么合作设施最优解的目标函数在 \(\lambda \to 0\) 时无界。最优解包括将总到达率 \(\lambda\) 分配给设施 1（即 \(\alpha_{0j}\) 最小的设施 \(j\)），也就是设置 \(\lambda_1 = \lambda\) 和 \(\mu_1 = \mu_1(\lambda)\)，然后令 \(\lambda \to 0\)。

##### 6.3.3.5 竞争设施

假设现在每个设施都有一个运营商，他设置该设施的服务率和过路费，其目标是最大化该设施的总利润，

\[
\lambda_j \delta_j - c_j(\mu_j) ,
\]

也就是说，使用该设施的客户支付的过路费收入减去服务成本。

像往常一样，假设到达的客户是个体优化者，任何特定的服务率 \(\mu_j\) 和过路费 \(\delta_j, j \in J\) 的值集合都会导致满足平衡条件的到达率 \(\lambda_j\)，

\[
U'(\lambda) \le \delta_j + G_j(\lambda_j, \mu_j), \lambda_j \ge 0, j \in J,
\]
\[
U'(\lambda) = \delta_j + G_j(\lambda_j, \mu_j) , \text{, if } \lambda_j > 0, j \in J,
\]
\[
\sum_{j \in J} \lambda_j = \lambda .
\]

每个（竞争的）收益最大化设施运营商都寻求在其设施上找到最大化其利润的过路费和服务率值，以上述平衡条件为约束。我们寻求过路费的纳什均衡解，即一组 \((\mu_j, \delta_j), j \in J\) 的值，使得在每个设施 \(j\) 上，对 \((\mu_j, \delta_j)\) 在该设施上最大化利润 \(\lambda_j \delta_j - c_j(\mu_j)\)，假设 \((\mu_k, \delta_k), k \neq j\) 不变。换句话说，没有设施运营商可以通过单方面更改其服务率或过路费的值而获益（即，在其设施上实现更大的收入）。

因此，服务率和过路费的集合 \((\mu_k, \delta_k), k \in J\)，相对于该设施满足纳什均衡特征，如果对 \((\mu_j, \delta_j)\) 在以下问题中取得最大值：

\[
\begin{aligned}
(\pi, \lambda, \mu_j, \delta_j, k \in J) \quad & \max \lambda_j \delta_j - c_j(\mu_j) \\
(\mathbf{F}_j) \quad & \text{s.t.} \\
& \pi \le \delta_k + G_k(\lambda_k, \mu_k), k \in J, \\
& \pi = \delta_k + G_k(\lambda_k, \mu_k) , \text{, if } \lambda_k > 0, k \in J, \\
& \sum_{k \in J} \lambda_k = \lambda, \\
& U'(\lambda) = \pi, \\
& 0 \le \lambda_k \le \mu_k, k \in J,
\end{aligned}
\]

其中 \(\mu_k, \delta_k, k \neq j\) 固定。





当所有到达率均为正时，我们可以使用约束 \(\pi = \delta_j + G_j(\lambda_j)\) 来替换目标函数中的 \(\delta_j\)。然后，设施 \(j\) 的优化问题的等价表述如下：

```
\(\begin{aligned}
\max_{\{\pi, \lambda, \mu_j, \delta_j, \lambda_k, k \in J\}} & \quad \lambda_j (\pi - G_j(\lambda_j, \mu_j)) \\
\text{s.t.} & \quad U'(\lambda) = \pi, \\
& \quad \pi = \delta_k + G_k(\lambda_k), \quad k \in J, \\
& \quad \sum_{k \in J} \lambda_k = \lambda,
\end{aligned}\)
(F_j)
```

其中 \(\delta_k, \mu_k, k \neq j\) 固定。在这种情况下，集合 \((\mu_j, \delta_j), j \in J\) 构成了竞争设施运营商的纳什均衡，条件是它们与一组到达率 \(\lambda_j, j \in J\)、总到达率 \(\lambda\) 和全价格 \(\pi\) 一起，同时求解所有 \(j \in J\) 的优化问题 (F_j)。

我们将只考虑总到达率固定的情况。变总到达率的情况分析可以通过结合用于固定总到达率的技术与第 6.1.3.7 节中用于固定服务率和变总到达率情况的技术来进行。我们将此留给读者。

##### 6.3.3.6 竞争设施：固定总到达率

在本小节中，我们考虑固定总到达率 \(\lambda\) 情况下的竞争设施最优解。我们关注所有设施到达率均为正的情况。

我们将从特例 \(n=2\) 开始分析。在这种情况下，设施 1 的优化问题形式如下，

```
\(\begin{aligned}
\max_{\{\pi, \mu_1, \delta_1, \lambda_j, j=1,2\}} & \quad \lambda_1 \delta_1 - c_1(\lambda_1) \\
\text{s.t.} & \quad \pi = \delta_1 + G_1(\lambda_1, \mu_1), \\
& \quad \pi = \delta_2 + G_2(\lambda_2, \mu_2), \\
& \quad \lambda_1 + \lambda_2 = \lambda,
\end{aligned}\)
```

其中 \(\mu_2\) 和 \(\delta_2\) 固定。利用等式约束消去变量 \(\pi\) 和 \(\lambda_2\)，我们得到以下等价表述：

```
\(\begin{aligned}
\max_{\{\lambda_1, \mu_1, \delta_1\}} & \quad \lambda_1 \delta_1 - c_1(\mu_1) \\
\text{s.t.} & \quad \delta_1 = \delta_2 + G_2(\lambda - \lambda_1, \mu_2) - G_1(\lambda_1, \mu_1), \\
& \quad 0 \le \lambda_1 \le \lambda.
\end{aligned}\)
```

利用等式约束在目标函数中替换 \(\delta_1\) 得到

```
\(\begin{aligned}
\max_{\{\lambda_1, \mu_1\}} & \quad \lambda_1 (\delta_2 + G_2(\lambda - \lambda_1, \mu_2) - G_1(\lambda_1, \mu_1)) - c_1(\mu_1) \\
\text{s.t.} & \quad \delta_1 = \delta_2 + G_2(\lambda - \lambda_1, \mu_2) - G_1(\lambda_1, \mu_1), \\
& \quad 0 \le \lambda_1 \le \lambda.
\end{aligned}\)
```

与固定服务率的情况一样（参见第 6.1.3.6 节的备注 12），对于固定的 \(\delta_2\) 和 \(\mu_2\)，我们可以设

\(U'_1(\lambda_1) = \delta_2 + G_2(\lambda - \lambda_1, \mu_2)\)，

并将上述优化问题等价地写成

```
\max_{\{\lambda_1, \mu_1\}} \lambda_1 U'(\lambda_1) - \lambda_1 G_1(\lambda_1, \mu_1) - c_1(\mu_1)
\text{s.t.} \quad 0 \le \lambda_1 \le \lambda,
(6.94)
```

然后使用约束

\(\delta_1 = \delta_2 + G_2(\lambda - \lambda_1, \mu_2) - G_1(\lambda_1, \mu_1)\)，

来定义通行费 \(\delta_1\)。问题 (6.94) 采用了单个设施且变动到达率和服务率的设施优化问题的形式，我们在第 5 章第 5.5.3 节中讨论过。回顾一下，它可能有唯一解，也可能没有唯一解，这取决于

- 转换后的效用函数，
  \(\bar{U}_1(\lambda_1) := \lambda_1 U'(\lambda_1)\)，
  是凹函数；以及
- 成本函数，
  \(C_1(\lambda_1) := \lambda_1 G_1(\lambda_1, \mu_1(\lambda_1)) - c_1(\mu_1(\lambda_1))\)，
  是凸函数。

这里，像往常一样，我们将 \(\mu_1(\lambda_1)\) 定义为求解以下最小化问题的服务率 \(\mu_1\) 的值：

```
\min_{\{\mu_1\}} \lambda_1 G_1(\lambda_1, \mu_1) + c_1(\mu_1)
\text{s.t.} \quad \mu_1 > \lambda_1 .
```

我们在此概述该问题的分析，将细节（以及扩展到多于两个设施的情况）留给读者。

首先，假设 \(\bar{U}_1(\lambda_1)\) 是凹的且 \(C_1(\lambda_1)\) 是凸的。那么问题 (6.94) 的目标函数关于 \(\lambda_1\) 是凹的且具有唯一解。如果对于设施 2 的相应优化问题（固定 \(\delta_1\) 和 \(\mu_1\)）也满足相应的凹/凸条件，那么该问题也具有唯一解。本问题本质上等同于第 6.1.3.6 节中讨论的问题，其中 \(\lambda_1 G_1(\lambda_1)\) 被 \(C_1(\lambda_1)\) 替换，那里进行的分析也可应用于此。

现在假设 \(C_1(\lambda_1)\) 是凹的。回顾，如果 \(c_1(\lambda_1)\) 满足假设 1 且 \(H_1(\lambda_1, \mu_1) = \lambda_1 G_1(\lambda_1, \mu_1)\) 满足假设 2（参见第 6.3.2.1 节），则属此情况。然后，取决于转换后的效用函数 \(\bar{U}_1(\lambda_1)\) 的性质，问题 (6.94) 的目标函数可能有多个局部最大值。特别是，全局最大值可能出现在两个极端点之一：\(\lambda_1 = 0\)（此时 \(\mu_1 = 0\)）或 \(\lambda_1 = \lambda\)（此时 \(\mu_1 = \mu_1(\lambda)\)）。

两个竞争设施的纳什均衡必须同时求解问题 (6.94) 和设施 2 的相应问题（固定 \(\delta_1\) 和 \(\mu_1\)）。如果这两个问题中有一个或两个具有多个局部最大值，那么一般来说可能也存在多个纳什均衡。

### 6.4 尾注

### 第 6.1.2.2 节

本节材料主要基于 Bell 和 Stidham [18]。

### 第 6.2.1.3 节

关于交通方程 (6.67) 成立且具有唯一解的网络的参考，参见，例如，Kelly [103]。

## 单类排队网络

在本章中，我们展示了前几章中介绍的一些模型和技术如何扩展到排队网络。排队网络是一个系统，由若干通过逻辑或物理链路连接的服务设施组成，客户沿这些链路从一个设施移动到另一个设施，在某些情况下会在系统中的替代路径之间进行选择。在前一章中，我们研究了并行排队设施系统，它们是排队网络的最简单示例：系统中的每条路径恰好包含一个设施。正如我们将看到的，这类系统的许多结果无需太多额外努力即可推广到更一般的排队网络。但也存在一些重要差异和新结果。

本章重点研究单类客户的排队网络。多类排队网络是下一章的主题。

### 7.1 基本模型

在第 6 章第 6.1 节中，我们研究了一个模型，用于在一组并行设施中为每个设施 \(j\) 选择到达率 \(\lambda_j\)。假设作业属于单一类别，具有给定的效用函数，但不同设施可能具有不同的延迟成本函数。本章的一般模型是该模型的推广；仍然存在单一类别的作业，但并行设施集被排队网络所取代。

系统的总到达率 \(\lambda\) 是一个决策变量。\(\lambda\) 的可行值集合表示为 \(A\)。我们的默认假设是 \(A = [0, \infty)\)。当总到达率为 \(\lambda\) 时，系统每单位时间获得效用 \(U(\lambda)\)。像往常一样，我们假设 \(U(\lambda)\) 在 \(\lambda \ge 0\) 上是非递减、可微且凹的。系统现在是一个由设施集合 \(J\) 和路由集合 \(R\) 组成的网络。每条路由 \(r \in R\) 由设施的一个子集组成，我们使用符号 \(j \in r\) 表示设施 \(j\) 在路由 \(r\) 上。*

* 对网络的这种抽象描述足够一般，可以涵盖经典的排队网络模型和道路交通网络，以及较新的通信网络模型。在排队网络模型（例如，Jackson 网络）中，每个队列（服务设施）被建模为一个节点，如果节点 \(j\) 的服务可能紧随节点 \(k\) 的服务，则从节点 \(j\) 到节点 \(k\) 有一条有向弧。在通信网络中，节点是链路，弧是路由；在道路交通网络中，节点是交叉路口，弧是链路。作为服务设施，链路首端的节点（路由器/服务器）有一个作业（消息或数据包）队列，等待传输。在道路交通网络中，节点（交叉路口）和链路（交叉路口之间的道路段）都是服务设施，因为它们是拥堵和等待的潜在来源。





每个进入系统的作业必须分配给 \( r \in R \) 中的一条路由。令 \( \lambda_r \) 表示分配给路由 \( r, r \in R \) 的流量。流量 \( \lambda_r, r \in R \) 是决策变量，需满足总流量必须等于 \( \lambda \) 的约束：

```
\(\sum_{r \in R} \lambda_r = \lambda\)
```

与我们之前的许多模型一样，我们假设在每个设施中，每个作业的平均等待成本是该设施处流量（到达率）的函数。每个设施 \( j \) 处的流量 \( \nu_j \) 是所有使用该设施的路由上的流量之和：

```
\(\nu_j = \sum_{r: j \in r} \lambda_r , \quad j \in J .\)
```

令 \( G_j(\nu_j) \) 表示设施 \( j \) 中作业的平均等待成本。我们对每个函数 \( G_j(\nu_j) \) 作出与单设施模型中对 \( G(\lambda) \) 所作相同的假设：即 \( G_j(\nu_j) \) 的值域为 \( [0, \infty] \)，且在 \( \nu_j, 0 \le \nu_j < \infty \) 范围内严格递增且可微。

令 \( H_j(\nu_j) = \nu_j G_j(\nu_j) \) 为设施 \( j, j \in J \) 处的单位时间平均等待成本。我们假设 \( H_j(\nu_j) \) 在 \( \nu_j \ge 0, j \in J \) 范围内是凸的。

给定各设施的流量 \( \nu_j \)，沿特定路由行驶的作业所承担的总等待成本是该路径上各设施产生的等待成本之和：

```
\(\sum_{j \in r} G_j(\nu_j) , \quad r \in R .\)
```

还可能存在对每个使用设施 \( j, j \in J \) 的客户收取的过路费 \( \delta_j \)。在这种情况下，分配给路由 \( r \) 的作业的总成本（全价）由下式给出：

```
\(\sum_{j \in r} (\delta_j + G_j(\nu_j)) .\)
```

与之前用于选择到达率的模型一样，决策问题的解取决于谁在做决策以及使用什么标准。决策可以由单个客户做出，每个客户只关心自身的净效用（*个体最优*），也可以由代表所有客户的代理人做出，该代理人可能有兴趣最大化所有客户的总净效用（*社会最优*），或者由有兴趣最大化利润的系统运营商做出（*设施最优*）。

### 7.2 个体最优到达率和路由

通常，所有最优性标准的自然起点是个体最优（均衡）到达率的概念。在这种情况下（粗略地说），到达率的选择使得每单位时间的边际效用与每条已使用路由上的全价相平衡。

再次，将总到达率 \(\lambda\) 的决策与每条路由 \(r\) 上的流量 \(\lambda_r\) 的决策分开是有用的。与单设施模型（第2章）和并行设施模型（第6章）一样，总到达率是通过将边际效用等于每单位流量的价格来确定的。令 \(\pi\) 表示价格。那么，整个系统的均衡到达率 \(\lambda^*\) 是下式的唯一解：

```
\(U'(\lambda) = \pi, \quad (7.1)\)
```

在区间 \([0, \infty)\) 内，前提是存在这样的解。当且仅当 \(U'(0) \ge \pi\) 时才存在此情况。如果 \(U'(0) < \pi\)，则 \(\lambda^* = 0\)。

下一步是计算全价 \(\pi\)，并在过程中确定每条路由 \(r \in R\) 上的均衡到达率 \(\lambda_r^*\)。当然，如果 \(\lambda^* = 0\)，则对所有 \(r \in R\) 均有 \(\lambda_r^* = 0\)。假设 \(\lambda^* > 0\)，在此情况下 \(U'(\lambda^*) = \pi\)。考虑加入系统的边际用户的行为。在均衡状态下，这样的用户将选择全价最低的路由，这意味着

```
\(\pi = \min_{r \in R} \sum_{j \in r} (\delta_j + G_j(\nu_j))\)
```

如果相反，全价较大的路由接收到正流量，那么这样的解不能是均衡，因为存在将部分流量转移到实现最低价格的路由的动机。因此，\(\lambda_r^* > 0\) 仅当 \(\sum_{j: j \in r} (\delta_j + G_j(\nu_j)) = \pi\) 时成立。

我们可以将这些观察结果总结如下。流量分配 \((\lambda_r, r \in R)\) 是个体最优的（记作 \((\lambda_r^*, r \in R)\)），当且仅当它满足以下方程和不等式组：

```
\(U'(\lambda) \le \pi, \quad (7.2)\)
\(\lambda(\pi - U'(\lambda)) = 0, \quad (7.3)\)
\(\sum_{r \in R} \lambda_r = \lambda, \quad (7.4)\)
```

```
\(\sum_{j: j \in r} (\delta_j + G_j(\nu_j)) \ge \pi, r \in R, \quad (7.5)\)
```

```
\(\lambda_r \left( \sum_{j: j \in r} (\delta_j + G_j(\nu_j)) - \pi \right) = 0, r \in R, \quad (7.6)\)
```

```
\(\sum_{r: j \in r} \lambda_r = \nu_j, j \in J, \quad (7.7)\)
\(\lambda_r \ge 0, r \in R. \quad (7.8)\)
```

该问题的表述本质上与并行设施模型相同，只是现在每个设施被替换为一条路由，该路由可能由多个设施组成。此外，不同路由可能共享同一设施这一事实会导致相互作用，使得问题的求解更加困难，解的性质也更加复杂。

使用与并行设施类似的论证，我们可以建立个体最优分配的均衡条件具有唯一解。与第6章第6.1.1节一样，我们可以证明均衡条件是具有凹目标函数和线性约束的相关极大化问题的（必要且充分）最优性条件。该极大化问题如下：

```
max \( U(\lambda) - \sum_{j \in J} \int_0^{\nu_j} (\delta_j + G_j(\eta)) d\eta \)
s.t. \(\sum_{r \in R} \lambda_r = \lambda,\)
\(\sum_{r: j \in r} \lambda_r = \nu_j,\)
\(\lambda_r \ge 0, r \in R.\)
```

由于目标函数在 \((\lambda, \nu_j, j \in J)\) 中是共同凹的，且约束为线性，因此 $KKT$ 条件是该问题全局最大值的必要且充分条件。这些条件具有唯一解，并且容易验证它们与个体最优解的均衡条件 (6.2)-(6.7) 相同。

### 7.3 社会最优到达率和路由

现在让我们从社会优化的角度考虑这个问题。目标是为每条路由 \(r \in R\) 选择系统到达率 \(\lambda\) 和流量 \(\lambda_r\)，以最大化单位时间的稳态预期净收益（效用减去等待成本）。因此，问题采用以下形式：

```
max \( U(\lambda) - \sum_{r \in R} \lambda_r \sum_{j \in r} G_j(\nu_j) \)
s.t. \(\sum_{r \in R} \lambda_r = \lambda,\)
\(\sum_{r: j \in r} \lambda_r = \nu_j,\)
\(\lambda_r \ge 0, r \in R.\)
```

我们将使用拉格朗日乘数来消除对总到达率的约束。拉格朗日问题如下：

```
max \( U(\lambda) - \sum_{r \in R} \lambda_r \sum_{j \in r} G_j(\nu_j) - \alpha \left( \sum_{r \in R} \lambda_r - \lambda \right) \)
s.t. \(\sum_{r: j \in r} \lambda_r = \nu_j, j \in J,\)
\(\lambda_r \ge 0, r \in R,\)
\(\lambda \ge 0.\)
```

解由 \(\alpha\) 参数化，可以将其解释为每单位到达率每单位时间的隐含成本。将目标函数改写为等价形式，

```
\( U(\lambda) - \alpha\lambda + \sum_{r \in R} \lambda_r \left( \alpha - \sum_{j \in r} G_j(\nu_j) \right) \)
```

可以看出，对于任何固定的 \(\alpha\) 值，它在 \(\lambda\) 和 \(\lambda_j, j=1, \dots, m\) 中是可分的。因此，我们可以分别对整个系统的到达率 \(\lambda\) 和每个设施 \(j\) 的到达率 \(\lambda_j\) 分别最大化目标函数。如果所得解满足连接约束

```
\(\sum_{r \in R} \lambda_r = \lambda,\)
```

则它对原问题最优。

对于整个系统，原问题采用单设施到达率优化问题的形式（参见第2章），效用函数为 \(U(\lambda)\)，常数等待成本函数为 \(G(\lambda) \equiv \alpha\)。即，

```
max \( U(\lambda) - \alpha\lambda \)
s.t. \(\lambda \ge 0.\)
```

我们知道如何求解这个问题，读者可参阅第2章了解详情。例如，如果 \(U(\cdot)\) 可微，则我们知道 \(\lambda\) 最大化 \(U(\lambda) - \alpha\lambda\) 当且仅当以下情况之一成立：

- (i) \(\lambda > 0\) 且 \(U'(\lambda) = \alpha\)，或
- (ii) \(\lambda = 0\) 且 \(U'(0) \le \alpha\) 。

对于每个 \(r \in R\)，拉格朗日问题中 \(\lambda_r\) 的最优值具有以下特征（连同定义约束 \(\nu_j = \sum_{k: j \in k} \lambda_k, j \in J\)）：

```
\(\alpha \le \sum_{j: j \in r} \left( G_j(\nu_j) + \nu_j \frac{\partial}{\partial \nu_j} G_j(\nu_j) \right), \lambda_r \ge 0,\)
\(\alpha = \sum_{j: j \in r} \left( G_j(\nu_j) + \nu_j \frac{\partial}{\partial \nu_j} G_j(\nu_j) \right), \text{if } \lambda_r > 0.\)
```

如上所述，如果选择 \(\alpha\) 使得约束 \(\sum_{r \in R} \lambda_r = \lambda\) 得到满足，则这些条件的解 \(\lambda, \lambda_r, r \in R\) 对原问题最优。

因此，我们看到社会最优分配（记作 \((\lambda^*, \lambda_r^*, r \in R)\)）由以下必要且充分的 KKT 最优性条件表征：

```
\( U'(\lambda) \le \alpha, \quad (7.9) \)
\(\lambda(\alpha - U'(\lambda)) = 0, \quad (7.10) \)
\(\sum_{r \in R} \lambda_r = \lambda, \quad (7.11)\)
```



\[
\sum_{j \in r} (G_j(\nu_j) + \nu_j \frac{\partial}{\partial \nu_j} G_j(\nu_j)) \ge \alpha, r \in R, \quad (7.12)
\]

\[
\lambda_r \left( \sum_{j \in r} (G_j(\nu_j) + \nu_j \frac{\partial}{\partial \nu_j} G_j(\nu_j)) - \alpha \right) = 0, r \in R, \quad (7.13)
\]

\[
\sum_{r: j \in r} \lambda_r = \nu_j, j \in J, \quad (7.14)
\]

\[
\lambda_r \ge 0, r \in R. \quad (7.15)
\]

与单设施模型一样，我们可以将术语 \(G_j(\nu_j)\) 解释为设施 \(j\) 上流量（到达率）\(\nu_j\) 边际增加的*内部效应*。它是在到达率为 \(\nu_j\) 时，由“边际”到达客户承担的总等待成本边际增加的部分。同样，我们可以将术语 \(\nu_j \frac{\partial}{\partial \nu_j} G_j(\nu_j)\) 解释为*外部效应*：即由于到达率 \(\nu_j\) 边际增加而导致所有用户承担的等待成本增加率。通过在每个设施 \(j\) 收取等于外部效应的过路费——即 \(\delta_j = \nu_j \frac{\partial}{\partial \nu_j} G_j(\nu_j)\)——可以使个体最优分配变为社会最优。

同样，固定到达率 \(\lambda\) 的社会优化问题可以表述为一个约束最小化问题：

\[
\min_{\{\lambda_r, r \in R; \nu_j, j \in J\}} \sum_{r \in R} \lambda_r \sum_{j \in r} G_j(\nu_j)
\]

s.t. \(\sum_{r \in R} \lambda_r = \lambda,\)

\(\sum_{r: j \in r} \lambda_r = \nu_j, j \in J,\)

\(\lambda_r \ge 0, r \in R.\)

该问题的必要且充分的 *KKT* 条件为 (7.11)、(7.12)、(7.13)、(7.14) 和 (7.15)。

### 7.4 社会最优与免费个体最优解的比较

在第 2 章和第 6 章的单设施及并联设施模型中，我们能够对社会最优与个体最优流量分配之间的关系做出有力论断，前提是个体最优情况下不收取过路费。特别是，我们可以证明社会最优分配的全价始终高于个体最优分配。作为这一结果的推论，我们发现，对于总到达率可变且效用函数为凹函数的模型，社会最优分配的总到达率始终小于不收取过路费的个体最优分配的总到达率，这既适用于单设施模型，也适用于并联设施模型。

事实上，我们展示了一个更一般的单调性结果：即在个体最优流量分配下，系统的全价随各设施的等待成本函数单调递增。由于社会最优分配可以通过在各设施收取适当的非负过路费，然后假设个体最优分配来实现，因此该结果表明社会最优分配的全价始终高于个体最优分配。

如我们在第 6 章中提到的，这是一个直觉上合理的属性。毕竟，用户都在努力寻找系统中成本最低的路径。似乎合理的是，增加任何特定成本都会导致平均成本上升，即用户在均衡解中应遵循的路径的成本。然而，如我们下文将看到，这种单调性属性在更一般的网络中可能不成立，在这些网络中，用户在不同路径之间进行选择，每条路径可能由一系列设施组成。在这种情况下，网络的拓扑结构可能导致不同客户之间的复杂交互，他们选择的路径可能共享也可能不共享特定设施。

如果我们只关心社会最优分配，那么单调性属性将平凡地成立。社会最优分配的总成本（因此也是平均成本）随各设施的等待成本函数单调变化。此外，对于任何固定的流量分配（特别是社会最优分配），平均成本始终小于边际成本，因为各设施的等待成本函数是凸函数。

然而，客户自我优化的事实可能导致令人惊讶且违反直觉的行为。

为了比较两种准则下的总到达率，再次分别考虑设定总到达率的问题和选择各路径流量的问题是方便的。从两个问题的最优性条件来看，在两种情况下，总到达率都是通过将边际效用等于价格参数来确定的。在社会优化的情况下，方程为

\[
U'(\lambda) = \alpha, \quad (7.16)
\]

而在社会优化的情况下，方程为

\[
U'(\lambda) = \pi. \quad (7.17)
\]

区别当然在于这两个参数 \(\alpha\) 和 \(\pi\) 的计算方式。

请回顾，在由并联设施组成的简单网络（第 6 章）的情况下，我们证明了对于任何给定的 \(\lambda\)，\(\alpha(\lambda) \ge \pi(\lambda)\)，其中 \(\alpha(\lambda)\) 和 \(\pi(\lambda)\) 分别是社会最优分配的边际成本和固定 \(\lambda\) 下个体最优分配的平均成本（全价）。从该不等式以及方程 (7.16) 和 (7.17) 可以得出 \(\lambda^s \le \lambda^e\)。

结果表明，一般单调性结果以及到达率之间的这种关系在更一般的网络中都不一定成立。我们将通过反例来证明这些负面结果，每个反例都使用一个由四个节点组成的相对简单的网络。第一个反例是这样一种情况：某一设施的等待成本增加，导致个体最优流量分配中客户所使用的所有路径上的平均总成本降低。这是文献中称为布雷斯悖论（Braess's Paradox）的一个例子，以最早在此语境下（车辆交通流）发现并展示该悖论的交通工程师命名。在布雷斯的例子（以及我们略有不同的例子）中，结果尤为显著，因为相关设施的成本从零变为无穷大。1

![](img/704c4163085b3594b6cf3b05535f948a_298_0.png)

图 7.1 布雷斯悖论的第一个示例网络

### 7.4.1 布雷斯悖论

考虑图 7.1 中的四节点网络。所有交通（速率为 \(\lambda\)）在节点 1 进入网络，在节点 4 离开网络。有两条路径。路径 1 由链路（设施）1 和 2 组成，路径 2 由链路（设施）3 和 4 组成。链路（设施）上的成本函数如下：

\[
G_1(\nu) = G_4(\nu) = \nu, \nu \ge 0,
\]
\[
G_2(\nu) = G_3(\nu) = 1, \nu \ge 0.
\]

个体最优流量分配将流量 \(\lambda_1\) 和 \(\lambda_2\) 分别分配给路径 1 和路径 2，使得总流量分配为，

\[
\lambda_1 + \lambda_2 = \lambda,
\]

\dagger 实际上，布雷斯悖论通常以以下等价形式表述：向现有网络添加一条零成本链路可能导致每个用户承担的总成本增加。当然，添加这样的链路相当于该链路一直存在，但将其成本从无穷大改为零。

并且每条路径上每个客户的平均总成本相同，

\[
G_1(\lambda_1) + G_2(\lambda_1) = G_3(\lambda_2) + G_4(\lambda_2),
\]

即，

\[
\lambda_1 + 1 = 1 + \lambda_2.
\]

因此，个体最优解为 \(\lambda_1 = \lambda_2 = \lambda/2\)，平均成本为 \(\pi(\lambda) = \lambda/2 + 1\)。不难看出，社会最优分配也是 \(\lambda_1 = \lambda_2 = \lambda/2\)，因为该分配使各路径上的总边际成本相等。即，令 \(\hat{G}_j(\nu) := G_j(\nu) + \nu G'_j(\nu)\)，我们有

或者，等价地，

\[
\hat{G}_1(\lambda_1) + \hat{G}_2(\lambda_1) = \hat{G}_3(\lambda_2) + \hat{G}_4(\lambda_2),
\]
\[
\lambda_1 + \lambda_1 + 1 = 1 + \lambda_2 + \lambda_2.
\]

因此，社会最优分配的边际成本为 \(\alpha(\lambda) = \lambda + 1\)。

**备注 1** 请注意，对于这个网络，我们有 \(\alpha(\lambda) > \pi(\lambda)\)，这符合我们的直觉，即社会最优分配的全价应大于个体最优分配的全价。（所以这不是我们承诺的反驳这一直觉的反例：那将在后面出现。）的确，由于社会最优分配的全价是边际成本，而个体最优分配的全价是平均成本（每个客户），人们很容易得出结论，这一不等式总是成立，因为“众所周知”，当总成本是凸函数时（如本例所示），边际成本总是超过平均成本。但这是一个站不住脚的论证，因为我们在比较一个分配（即社会最优分配）的边际成本与另一个分配（即个体最优分配）的平均成本，而当然，这两个分配通常并不相同。（然而，在这个特定示例中，它们是相同的。）

现在考虑当我们添加一条从节点 2 到节点 3 的链路（设施）时会发生什么。将此链路称为链路 5。结果网络如图 7.2 所示。假设该链路上的成本为零，与流量无关：

\[
G_5(\nu) = 0, \nu \ge 0.
\]

现在从起点到终点有一条额外的路径，按顺序由链路 1、5 和 4 组成。将其称为路径 3。个体最优分配现在取决于 \(\lambda\)。我们考虑三种情况。

### 情况 1：$0 \le \lambda \le 1$

在这种情况下，个体最优分配将所有 \(\lambda\) 单位的流量分配给路径 3；即，\(\lambda_1 = \lambda_2 = 0, \lambda_3 = \lambda\)。平均成本为 \(\bar{\pi}(\lambda) = \lambda + 0 + \lambda = 2\lambda\)。要了解这一点，请注意，该分配为个体最优的必要且充分条件是：

\[
\pi \le G_1(\nu_1) + G_2(\nu_2) = \nu_1 + 1 = \lambda + 1,
\]



![](img/704c4163085b3594b6cf3b05535f948a_300_0.png)

图 7.2 布雷斯悖论的第二个示例网络

\(\pi \le G_3(\nu_3) + G_4(\nu_4) = 1 + \nu_4 = 1 + \lambda, \quad \pi = G_1(\nu_1) + G_5(\nu_5) + G_4(\nu_4) = \nu_1 + 0 + \nu_4 = \lambda + 0 + \lambda = 2\lambda.\)

当且仅当 \(0 \le \lambda \le 1\) 时，这些条件成立。

### 情况 2：\(1 \le \lambda \le 2\)

此情况下的个体最优分配为 \(\lambda_1 = \lambda_2 = \lambda - 1, \lambda_3 = 2 - \lambda\)，平均成本 \(\bar{\pi}(\lambda) = 2\)。要了解这一点，请注意

- \(\nu_1 = \lambda_1 + \lambda_3 = 1,\)
- \(\nu_2 = \lambda_1 = \lambda - 1,\)
- \(\nu_3 = \lambda_2 = \lambda - 1,\)
- \(\nu_4 = \lambda_2 + \lambda_3 = 1,\)
- \(\nu_5 = \lambda_3 = 2 - \lambda.\)

该分配为个体最优所需的必要且充分条件如下所示已得到满足：

\(\pi = G_1(\nu_1) + G_2(\nu_2) = \nu_1 + 1 = 1 + 1 = 2,\)
\(\pi = G_3(\nu_3) + G_4(\nu_4) = 1 + \nu_4 = 1 + 1 = 2,\)
\(\pi = G_1(\nu_1) + G_5(\nu_5) + G_4(\nu_4) = \nu_1 + 0 + \nu_4 = 1 + 0 + 1 = 2.\)

### 情况 3：\(\lambda \ge 2\)

此情况下的个体最优分配为 \(\lambda_1 = \lambda_2 = \lambda/2, \lambda_3 = 0\)。平均成本为 \(\bar{\pi}(\lambda) = \lambda/2 + 1\)。（请注意，此分配与没有链路 5 的网络的个体最优分配一致。）要了解这一点，请注意，该分配为个体最优所需的必要且充分条件为：

```
\pi = G_1(\nu_1) + G_2(\nu_2) = \nu_1 + 1 = \lambda/2 + 1 ,
\pi = G_3(\nu_3) + G_4(\nu_4) = 1 + \nu_4 = \lambda/2 + 1 ,
\pi \le G_1(\nu_1) + G_5(\nu_5) + G_4(\nu_4) = \nu_1 + 0 + \nu_4 = \lambda/2 + 0 + \lambda/2 = \lambda .
```

当且仅当 \(\lambda \ge 2\) 时，这些条件成立。

现在让我们比较包含链路 5 的网络中个体最优分配的平均成本 \(\bar{\pi}(\lambda)\) 与原始网络中个体最优分配的平均成本 \(\pi(\lambda)\)。我们看到

```
\bar{\pi}(\lambda) < \pi(\lambda) , \text{for } 0 \le \lambda < 2/3 ,
\bar{\pi}(\lambda) = \pi(\lambda) , \text{for } \lambda = 2/3 ,
\bar{\pi}(\lambda) > \pi(\lambda) , \text{for } 2/3 < \lambda < 2 ,
\bar{\pi}(\lambda) = \pi(\lambda) , \text{for } \lambda \ge 2 .
```

特别是，对于 \(2/3 < \lambda < 2\)，包含链路 5 的平均成本超过原始网络的平均成本，最大百分比差异（以及最大百分比差异）出现在 \(\lambda = 1\) 处，此时 \(\pi(\lambda) = 3/2\) 且 \(\bar{\pi}(\lambda) = 2\)（相差 33 1/3 %）。

因此，正如所承诺的，我们给出了一个示例：向网络添加一条零成本链路会导致每个用户在个体最优分配下遍历网络的总成本严格增加。‡ 如上所述，因此该示例是对（直觉上）断言的反例，即在任何链路（设施）上增加成本不能降低每个用户在个体最优分配下遍历网络的平均成本。（回想一下，在由单个设施或并行设施组成的系统的特殊情况下，该断言是成立的。）

新网络的社会最优分配如何？特别是，其边际成本是否超过个体最优分配的平均成本？

社会最优分配现在也取决于 \(\lambda\)，我们考虑三种情况。

### 情况 1：\(0 \le \lambda \le 1/2\)

此情况下的社会最优分配将所有 \(\lambda\) 单位的流量分配给路由 3，即 \(\lambda_1 = \lambda_2 = 0\)，\(\lambda_3 = \lambda\)。边际成本为 \(\bar{\alpha}(\lambda) = 2\lambda + 0 + 2\lambda = 4\lambda\)。要了解这一点，请注意，该分配为社会最优所需的必要且充分条件为：

```
\alpha \le 2\nu_1 + 1 = 2\lambda + 1 ,
\alpha \le 1 + 2\nu_4 = 1 + 2\lambda ,
\alpha = 2\nu_1 + 0 + 2\nu_4 = 2\lambda + 0 + 2\lambda = 4\lambda .
```

‡ 布雷斯的原始示例略有不同，且更复杂。我们的示例取自 Correa et al. [45]。

当且仅当 \(0 \le \lambda \le 1/2\) 时，这些条件成立。

### 情况 2：\(1/2 \le \lambda \le 1\)

此情况下的社会最优分配为 \(\lambda_1 = \lambda_2 = \lambda - 1/2, \lambda_3 = 1 - \lambda\)，边际成本 \(\tilde{\alpha}(\lambda) = 2\)。要了解这一点，请注意

```
\nu_1 = \lambda_1 + \lambda_3 = 1/2 ,
\nu_2 = \lambda_1 = \lambda - 1/2 ,
\nu_3 = \lambda_2 = \lambda - 1/2 ,
\nu_4 = \lambda_2 + \lambda_3 = 1/2 ,
\nu_5 = \lambda_3 = 1 - \lambda .
```

该分配为个体最优所需的必要且充分条件如下所示已得到满足：

```
\alpha = 2\nu_1 + 1 = 1 + 1 = 2 ,
\alpha = 1 + 2\nu_4 = 1 + 1 = 2 ,
\alpha = 2\nu_1 + 0 + 2\nu_4 = 1 + 0 + 1 = 2 .
```

### 情况 3：\(\lambda \ge 1\)

此情况下的社会最优分配为：\(\lambda_1 = \lambda_2 = \lambda/2, \lambda_3 = 0\)。边际成本为 \(\tilde{\alpha}(\lambda) = \lambda + 1\)。（请注意，此分配与没有链路 5 的网络的个体最优分配一致。）要了解这一点，请注意，该分配为个体最优所需的必要且充分条件为：

```
\alpha = 2\nu_1 + 1 = \lambda + 1 ,
\alpha = 1 + 2\nu_4 = 1 + \lambda ,
\alpha \le 2\nu_1 + 0 + 2\nu_4 = \lambda + 0 + \lambda = 2\lambda .
```

当且仅当 \(\lambda \ge 1\) 时，这些条件成立。

现在让我们比较包含链路 5 的网络中社会最优分配的边际成本 \(\tilde{\alpha}(\lambda)\) 与原始网络中社会最优分配的边际成本 \(\alpha(\lambda)\)。我们看到

```
\tilde{\alpha}(\lambda) < \alpha(\lambda) , \text{ for } 0 \le \lambda < 1/3 ,
\tilde{\alpha}(\lambda) = \alpha(\lambda) , \text{ for } \lambda = 1/3 ,
\tilde{\alpha}(\lambda) > \alpha(\lambda) , \text{ for } 1/3 < \lambda < 1 ,
\tilde{\alpha}(\lambda) = \alpha(\lambda) , \text{ for } \lambda \ge 1 .
```

特别是，对于 \(1/3 < \lambda < 1\)，包含链路 5 的边际成本超过原始网络的边际成本，最大差异（以及最大百分比差异）出现在 \(\lambda = 1/2\) 处，此时 \(\alpha(\lambda) = 3/2\) 且 \(\tilde{\alpha}(\lambda) = 2\)（相差 33 1/3 %）。

因此，我们给出了一个示例：向网络添加一条零成本链路会导致每个用户在社会最优分配下遍历网络的边际成本严格增加。这一结果与个体最优流量分配的结果相似，同样违反直觉。也就是说，我们给出了对（直觉上）断言的反例，即在任何链路（设施）上增加边际成本不能降低每个用户在社会最优分配下遍历网络的边际成本。（回想一下，在由单个设施或并行设施组成的系统的特殊情况下，该断言是成立的，就像个体最优分配一样。参见第 2 章和第 6 章。）

#### 7.4.2 对可变速率模型中最优到达率的影响

这种令人惊讶的行为对具有可变总到达率 \(\lambda\) 和凹效用函数 \(U(\lambda)\) 的问题有影响。回想一下，对于这个问题，个体最优到达率 \(\lambda^*\) 满足方程

```
\(U'(\lambda) = \pi ,\)
```

其中 \(\pi\) 是入场的全价。对于原始网络，\(\pi = \pi(\lambda)\)，而对于添加了链路 5 的网络，\(\pi = \tilde{\pi}(\lambda)\)。现在假设两个方程

```
\(U'(\lambda) = \pi(\lambda) ,\)
```

和

```
\(U'(\lambda) = \tilde{\pi}(\lambda) ,\)
```

的解都出现在区间 \((2/3, 2)\) 中，在此区间内 \(\tilde{\pi}(\lambda) > \pi(\lambda)\)。分别称这些解为 \(\lambda^*\) 和 \(\tilde{\lambda}^*\)。那么，由于 \(U'(\cdot)\) 是非递增的，且 \(\pi(\lambda)\) 和 \(\tilde{\pi}(\lambda)\) 都是递增的，可得

```
\(\lambda^* > \tilde{\lambda}^* .\)
```

也就是说，当向网络添加零成本链路 5 时，个体最优到达率会下降：向网络增加容量实际上会导致在个体最优流量分配下获得系统服务的客户减少。

现在考虑社会最优到达率 \(\lambda^*\)，它满足方程

```
\(U'(\lambda) = \alpha ,\)
```

其中 \(\alpha\) 是入场的边际成本。对于原始网络，\(\alpha = \alpha(\lambda)\)，而对于添加了链路 5 的网络，\(\alpha = \tilde{\alpha}(\lambda)\)。现在假设两个方程

```
\(U'(\lambda) = \alpha(\lambda) ,\)
```

和

```
\(U'(\lambda) = \tilde{\alpha}(\lambda) ,\)
```

的解都出现在区间 \((1/3, 1)\) 中，在此区间内 \(\tilde{\alpha}(\lambda) > \alpha(\lambda)\)。称这些解为 \(\lambda^*\)



和 \(\hat{\lambda}^*\)，分别。然后，由于 \(U'(\cdot)\) 是非递增的，且 \(\alpha(\lambda)\) 和 \(\bar{\alpha}(\lambda)\) 都是递增的，可得 \(\lambda^* > \hat{\lambda}^*\)。

也就是说，当零成本链路 5 被添加到网络中时，社会最优到达率会下降：向网络添加容量实际上会导致在社会最优流量分配下，获得系统服务的客户更少。

由于本示例中等待成本函数的特殊性质，社会最优分配的边际成本只是个体最优分配平均成本的重新缩放副本：\(\bar{\alpha}(\lambda) = \bar{\pi}(2\lambda)\)。注意，对于所有 \(\lambda \ge 0\)，\(\bar{\alpha}(\lambda) \ge \bar{\pi}(\lambda)\)，除了 \(\lambda = 0\) 和 \(\lambda = 1\) 外，对所有 \(\lambda\) 都成立严格不等式，在这两点处 \(\bar{\alpha}(\lambda) = \bar{\pi}(\lambda)\)。

因此，本示例并非对“民间定理”的反例，该定理认为社会最优解的边际成本始终不小于个体最优解的平均成本，尽管它很接近，因为两者在 \(\lambda = 1\) 处相等。

下一小节使用了我们用来说明 Braess 悖论的网络的一个变体。在本示例中，社会最优解的边际成本实际上严格小于个体最优解的平均成本。对于可变总到达率 \(\lambda\) 和凹效用函数 \(U(\lambda)\) 的情况，这一结果导致了对民间定理的一个反例，该定理认为社会最优到达率永远不会大于个体最优到达率。

#### 7.4.3 具有 \(\alpha(\lambda) < \bar{\alpha}(\lambda)\) 的示例

我们使用与说明 Braess 悖论时所用的相同的四节点图，且存在链路 5。然而，某些链路上的成本函数不同。（参见图 7.3。）具体而言，我们继续假设链路 2 和 3 具有相同的恒定等待成本函数，\(G_2(\nu) = G_3(\nu) = a \cdot \nu, \nu \ge 0\)，

其中 \(a > 0\)。链路 5 上的成本函数现在是一个线性函数，\(G_5(\nu) = d \cdot \nu, \nu \ge 0\)，

其中 \(d > 0\)。链路 1 和 4 再次具有相同的成本函数，但现在 \(G_1(\nu) = G_4(\nu) = f(\nu)\)，

其中 \(f(\cdot)\) 是一个递增的非负函数。目前我们不对 \(f(\cdot)\) 作进一步假设。我们用 \(\tilde{f}(\nu)\) 表示这两条链路上的边际成本。即，\(\tilde{f}(\nu) = f(\nu) + \nu f'(\nu)\)。

因此，五条链路上的边际成本由 \(\tilde{G}_1(\nu) = \tilde{f}(\nu)\) 给出，

![](img/704c4163085b3594b6cf3b05535f948a_305_0.png)

图 7.3 具有 \(\alpha(\lambda) < \pi(\lambda)\) 的示例网络

```
\tilde{G}_2(\nu) = a, \\
\tilde{G}_3(\nu) = a, \\
\tilde{G}_4(\nu) = \tilde{f}(\nu) , \\
\tilde{G}_5(\nu) = 2d\nu .
```

在我们的反例中，我们希望个体最优分配按以下方式将其流量分配给三条路由：\(\lambda_1 = \lambda_2 = \epsilon, \lambda_3 = \lambda - 2\epsilon\)，其中 \(0 < \epsilon < \lambda/2\)。由此可得

```
\nu_1 = \lambda_1 + \lambda_3 = \lambda - \epsilon , \\
\nu_2 = \epsilon , \\
\nu_3 = \epsilon , \\
\nu_4 = \lambda_2 + \lambda_3 = \lambda - \epsilon , \\
\nu_5 = \lambda_3 = \lambda - 2\epsilon .
```

该分配为个体最优的必要且充分条件是：

```
\pi = f(\lambda - \epsilon) + a , \\
\pi = a + f(\lambda - \epsilon) , \\
\pi = 2f(\lambda - \epsilon) + d(\lambda - 2\epsilon) .
```

这些条件成立当且仅当

\(f(\lambda - \epsilon) = a - d\lambda + 2d\epsilon . \qquad (7.18)\)

我们还希望社会最优分配按以下方式将其流量分配给三条路由：\(\lambda_1 = \lambda_2 = \delta, \lambda_3 = \lambda - 2\delta\)，其中 \(0 < \delta < \lambda/2\)。由此可得

\(\nu_1 = \lambda_1 + \lambda_3 = \lambda - \delta ,\)
\(\nu_2 = \delta ,\)
\(\nu_3 = \delta ,\)
\(\nu_4 = \lambda_2 + \lambda_3 = \lambda - \delta ,\)
\(\nu_5 = \lambda_3 = \lambda - 2\delta .\)

该分配为社会最优的必要且充分条件是：

\(\alpha = \tilde{f}(\lambda - \delta) + a ,\)
\(\alpha = a + \tilde{f}(\lambda - \delta) ,\)
\(\alpha = 2\tilde{f}(\lambda - \delta) + 2d(\lambda - 2\delta) .\)

这些条件成立当且仅当

\(\tilde{f}(\lambda - \delta) = a - d\lambda - d(\lambda - 4\delta) .\) (7.19)

在本示例中，我们希望 \(\alpha < \pi\)，这成立当且仅当

\(\tilde{f}(\lambda - \delta) < f(\lambda - \epsilon) .\) (7.20)

由于对于所有 \(\lambda \ge 0\) 都有 \(\tilde{f}(\lambda) \ge f(\lambda)\)，我们可以看出，该不等式的一个必要条件是 \(\delta > \epsilon\)。也就是说，社会最优分配必须在路由 1 和 2 上发送比个体最优分配更多的流量。

因此，只需找到一个函数 \(f(\cdot)\) 和 \(a, d, \lambda, \epsilon\) 及 \(\delta\) 的正值，使其满足 (7.18)、(7.19) 和 (7.20)。显然，一个必要条件是 \(4\delta - 2\epsilon < \lambda\)。

我们现在表明，两个必要条件，

\(4\delta - 2\epsilon < \lambda ,\) (7.21)

和

\(\epsilon < \delta ,\) (7.22)

对于任何给定的满足 (7.20) 的函数 \(f(\lambda)\)，也是存在满足 (7.18) 和 (7.19) 的 \(a, d, \lambda, \epsilon\) 和 \(\delta\) 的正值的充分条件。为此，假设我们给定了 \(\lambda, \delta\) 和 \(\epsilon\) 的值，使得 (7.21)、(7.22) 和 (7.20) 成立。那么，只需证明存在满足以下两个线性方程的正值 \(a\) 和 \(d\)：

\(a - (2\lambda - 2\epsilon)d = f(\lambda - \epsilon) ,\)
\(a - 2(\lambda - 2\delta)d = \tilde{f}(\lambda - \delta) .\)

求解这些方程的解析解很容易，在此过程中我们建设性地证明了（唯一）解的存在：

\(d = (\lambda - 4\delta + 2\epsilon)^{-1}(f(\lambda - \epsilon) - \tilde{f}(\lambda - \delta)) > 0 ,\)
\(a = (\lambda - 4\delta + 2\epsilon)^{-1}(2(\lambda - 2\delta)f(\lambda - \epsilon) - \lambda\tilde{f}(\lambda - \delta)) > 0 .\)

我们还剩下一个最终问题：对于函数 \( f(\cdot) \) 和到达率 \( \lambda \) 的什么条件，才存在满足 (7.21)、(7.22) 和 (7.20) 的 \(\delta\) 和 \(\epsilon\) 值？我们刚刚表明，这些是我们的网络展示所期望的示例（即 \(\alpha(\lambda) < \pi(\lambda)\)）的必要且充分条件。稍加思考就会发现，这成立当且仅当

存在一个 \(\lambda > 0\) 使得 \(\hat{f}(3\lambda/4) < f(\lambda)\)。 (7.23)

该条件对等待成本函数 \( f(\cdot) \) 的形状施加了明确的限制。特别是，请注意，线性函数不满足该条件。然而，有许多现实的等待成本函数确实满足该条件。一个例子是 \( M/M/1 \) 排队的等待成本函数。

**示例 1。** 假设 \( f(\cdot) \) 由以下给出

\( f(\lambda) = \begin{cases} \frac{1}{\mu - \lambda}, & 0 \le \lambda < \mu, \\ \infty, & \lambda \ge \mu, \end{cases} \)

其中 \(\mu\) 是正常数。则

\( \hat{f}(\lambda) = \begin{cases} \frac{\mu}{(\mu - \lambda)^2}, & 0 \le \lambda < \mu, \\ \infty, & \lambda \ge \mu, \end{cases} \)

因此

\( \hat{f}(3\lambda/4) < f(\lambda) \Leftrightarrow \mu(\mu - \lambda) < (\mu - 3\lambda/4)^2 \Leftrightarrow \mu^2 - \lambda\mu < \mu^2 - 3\lambda\mu/2 - 9(\lambda/4)^2/16 \Leftrightarrow \lambda > 8/9 \)。

因此，对于本示例，条件 (7.23) 成立。事实上，它对所有 \(\lambda > 8/9\) 都成立。

**示例 2。** 假设存在一个常数 \(\mu, 0 < \mu < \infty\)，使得

\( f(\lambda) < \infty, 0 \le \lambda < \mu \rightarrow \infty, \text{ as } \lambda \uparrow \mu = \infty, \lambda \ge \mu \)。

设 \(\delta\) 和 \(\epsilon < \delta\) 为正常数，使得 \(4\delta - 2\epsilon < \mu\)。那么存在一个 \(\lambda_0 < \mu\)，使得对于所有 \(\lambda > \lambda_0\)，不等式 (7.21) 和 (7.22) 都成立。具体来说，令 \(\lambda = \lambda_1\) 为以下方程的解

\( f(\lambda - \epsilon) = \hat{f}(\mu - \delta) \),

并取

\( \lambda_0 := \max\{4\delta - 2\epsilon, \lambda_1\} \). (7.24)

那么 \(\lambda > \lambda_0\) 意味着 \(\lambda > 4\delta - 2\epsilon\)，因此 (7.21) 成立，并且

\( f(\lambda - \epsilon) > \hat{f}(\mu - \delta) > \hat{f}(\lambda - \delta) \),

因此 (7.22) 成立。





现在让我们转向比率的最坏情况行为问题
$$
\frac{\pi(\lambda)}{\alpha(\lambda)} = \frac{f(\lambda - \epsilon) + a}{\hat{f}(\lambda - \delta) + a},
$$
并在本示例的上下文中审查此问题。由于对于所有 \(\lambda < \mu\) 都有 \(\hat{f}(\lambda - \delta) < \hat{f}(\mu - \delta)\)，我们得出结论
$$
\frac{\pi(\lambda)}{\alpha(\lambda)} > \frac{f(\lambda - \epsilon) + a}{\hat{f}(\mu - \delta) + a},
$$
并且，由于 \(f(\lambda - \epsilon) \uparrow \infty\) 当 \(\lambda \uparrow \mu\) 时，可得
$$
\frac{\pi(\lambda)}{\alpha(\lambda)} \to \infty, \text{ 当 } \lambda \uparrow \mu.
$$
换句话说，在本示例中，个体最优分配的平均成本与社会最优分配的边际成本之比没有有限上界。

#### 7.4.4 个体最优与社会最优到达率的比较

我们再次转向具有可变总到达率 \(\lambda\) 和凹效用函数 \(U(\lambda)\) 的问题，并探讨我们刚刚给出的示例的含义。回顾，对于此问题，个体最优到达率 \(\lambda^*\) 满足方程
$$
U'(\lambda) = \pi(\lambda),
$$
其中 \(\pi(\lambda)\) 是入场全价，即当到达率为 \(\lambda\) 时，进入系统的客户所承担的平均总等待成本。社会最优到达率 \(\lambda^*\) 满足方程
$$
U'(\lambda) = \alpha(\lambda),
$$
其中 \(\alpha(\lambda)\) 是入场边际比率，即当到达率为 \(\lambda\) 时，所有进入客户所承担的总成本的增长率。

对于 \(f(\lambda) \uparrow \infty\) 当 \(\lambda \uparrow \mu\) 时的情况（参见上面的示例 2），我们已经表明，对于任何给定的 \(\delta\) 和 \(\epsilon\)，使得 \(4\delta - 2\epsilon < \mu\)，对所有 \(\lambda > \lambda_0\) 都有 \(\alpha(\lambda) < \pi(\lambda)\)，其中 \(\lambda_0\) 由 (7.24) 给出。此外，\(\pi(\lambda)/\alpha(\lambda) \to \infty\) 当 \(\lambda \uparrow \mu\)。那么，假设 \(\lambda^*\) 和 \(\lambda^*\) 都位于区间 \((\lambda_0, \mu)\) 中。由于 \(U'(\cdot)\) 是非递增的，而 \(\pi(\lambda)\) 和 \(\alpha(\lambda)\) 都是递增的，可得
$$
\lambda^* > \lambda^*.
$$
也就是说，社会最优到达率实际上 *大于* 个体最优到达率。这与“民间定理”形成了惊人的矛盾，该定理认为社会最优到达率总是小于（或等于）个体最优到达率。

#### 7.4.5 无政府状态的代价

迄今为止，我们对社会最优和免费个体最优流量分配的比较，一直关注社会最优分配的边际成本 \(\alpha(\lambda)\) 和个体最优分配的平均成本（或全价）\(\pi(\lambda)\)，作为到达率 \(\lambda\) 的函数。我们已经表明，违背直觉的是，当一个或多个设施的等待成本 *降低* 时，这些指标中的每一个都可能增加（布雷斯悖论）。我们还展示了一个示例网络，其中对于一系列 \(\lambda\) 值都有 \(\alpha(\lambda) < \pi(\lambda)\)。因此，在具有可变到达率和凹效用函数的问题中，社会最优到达率可能 *大于* 个体最优到达率（同样违背直觉）。

对于固定到达率的问题，我们尚未解决的一个问题是：个体最优分配会有多糟糕（相对于社会最优分配）？更准确地说，个体最优分配的总成本与社会最优分配的总成本之比的最坏情况行为是什么？用更生动的语言来说：什么是“无政府状态的代价”？在此背景下，“无政府状态”意味着让客户自行做出路由选择。

让我们从将固定到达率 \(\lambda\) 的社会优化问题表述为约束最小化问题（在 7.3 节开头介绍）开始：

```
\min_{\{\lambda_r, r \in R; \nu_j \in J\}} \sum_{r \in R} \lambda_r \sum_{j: j \in r} G_j(\nu_j)
\text{s.t.}
\sum_{r \in R} \lambda_r = \lambda, \quad (7.25)
\sum_{r: j \in r} \lambda_r = \nu_j, \quad j \in J, \quad (7.26)
\lambda_r \ge 0, \quad r \in R. \quad (7.27)
```

使用等式约束 (7.26)，我们可以将目标函数重写如下：

$$
\sum_{r \in R} \lambda_r \sum_{j: j \in r} G_j(\nu_j) = \sum_{j \in J} \sum_{r: j \in r} \lambda_r G_j(\nu_j)
= \sum_{j \in J} \nu_j G_j(\nu_j).
$$

令 \(\nu := (\nu_j, j \in J)\)，并定义可行集 \(\mathcal{N}\) 为所有 \(\nu\) 的集合，其中存在一个 \(\lambda = (\lambda_r, r \in R)\)，使得 \(\nu\) 和 \(\lambda\) 满足约束 (7.25)、(7.26) 和 (7.27)。然后，社会优化问题可以用决策变量 \(\nu = (\nu_j, j \in J)\) 重写如下：

$$
\min_{\{\nu \in \mathcal{N}\}} C(\nu) := \sum_{j \in J} \nu_j G_j(\nu_j).
$$

现在让 \(\nu^c = (\nu_j^c, j \in J)\) 表示各路由流量的个体最优分配 \(\lambda^e = (\lambda_r^e, r \in R)\) 对应的设施流量向量。我们希望建立 \(\nu^c\) 的总成本 \(C(\nu^c)\) 的上界，从而能够界定 \(C(\nu^c)\) 与与设施流量的社会最优分配 \(\nu^*\) 相关的最小成本 \(C(\nu^*)\) 之间的百分比差异。以下引理提供了对 \(\nu^c\) 的表征（本身也很有意思），我们将在分析中使用它。

### 引理 7.1

个体最优设施流量向量 \(\nu^c\) 满足变分不等式，
\(\sum_{j \in J} (\nu_j^c - \nu_j) G_j(\nu_j^c) \le 0, \quad (7.28)\)
对所有 \(\nu = (\nu_j, j \in J) \in \mathcal{N}\) 成立。

### 证明

假设系统以个体最优路由流量 \(\lambda^e\) 和设施流量 \(\nu^c\) 运行。那么每个客户以概率选择路由 \(r\)
\(p_r^* := \lambda_r^e / \lambda, r \in R.\)
纳什均衡性质断言，没有任何单个客户有动机单方面偏离这些概率。这意味着所有 \(\lambda_r > 0\) 的路由都是“最短路由”，即它们达到最小值，
\(\min_{r \in R} \sum_{j \in r} G_j(\nu_j^c) = \pi(\lambda).\)
因此，个体最优解的总成本由
\(C(\nu^c) = \lambda \pi(\lambda).\)
给出。纳什均衡性质因此意味着，假设每个设施 \(j\) 的单位流量成本保持等于 \(G_j(\nu_j^c)\)，任何其他路由概率选择 \(\{p_r, r \in R\}\)（因此任何其他设施流量分配 \(\nu\)）都会导致更大的成本，因为它将使用非最短路由。也就是说，对所有 \(\nu \in \mathcal{N}\)，
\(\sum_{j \in J} \nu_j G_j(\nu_j^c) \ge \sum_{j \in J} \nu_j^c G_j(\nu_j^c) = C(\nu^c) = \lambda \pi(\lambda).\)
因此，对所有 \(\nu \in \mathcal{N}\)，
\(\sum_{j \in J} (\nu_j^c - \nu_j) G_j(\nu_j^c) \le 0.\)
此证明的关键洞察在于，个体最优流量分配必须求解原始最小成本问题的线性化，其中设施 \(j\) 的单位流量成本是常数且等于 \(G_j(\nu_j^c)\)。

但是，具有线性成本的最小成本网络流问题的解决方案在于将所有流量发送到单位流量总成本最小的路由上，即“最短”路由。并且我们知道，在个体最优流量分配中，所有正流量的路由都只使用最短路由。

根据引理 7.1，对于任何 \(\nu \in \mathcal{N}$，

$$
\begin{aligned}
C(\nu^*) &= \sum_{j \in J} \nu_j^* G_j(\nu_j^*) \\
&\le \sum_{j \in J} \nu_j G_j(\nu_j^*) \\
&= \sum_{j \in J} \nu_j G_j(\nu_j) + \sum_{j \in J} \nu_j (G_j(\nu_j^*) - G_j(\nu_j)) \\
&= C(\nu) + \sum_{j \in J} \nu_j (G_j(\nu_j^*) - G_j(\nu_j)) ,
\end{aligned}
$$

因此，
\(C(\nu^*) \le C(\nu) + \sum_{j \in J} \nu_j (G_j(\nu_j^*) - G_j(\nu_j)) . \quad (7.29)\)

以下定理展示了如何使用此不等式来界定 \(C(\nu^*)\) 和 \(C(\nu^o)\) 之间的差异。

### 定理 7.2

假设存在一个常数 \(\sigma < 1\)，使得
\(\sum_{j \in J} \nu_j (G_j(\nu_j^o) - G_j(\nu_j)) \le \sigma C(\nu^o) , \quad (7.30)\)
对所有 \(\nu \in \mathcal{N}$ 成立。那么 \(C(\nu^*) \le (1 - \sigma)^{-1} C(\nu^o)\)。

### 证明

对于任何 \(\nu \in \mathcal{N}$，使用 (7.29) 和 (7.30) 我们有

$$
\begin{aligned}
C(\nu^*) \le C(\nu) + \sum_{j \in J} \nu_j (G_j(\nu_j^o) - G_j(\nu_j)) \\
\le C(\nu) + \sigma C(\nu^o) .
\end{aligned}
$$

由于此不等式对所有 \(\nu \in \mathcal{N}$ 成立，它特别对社会最优向量 \(\nu^o$ 成立。因此
\(C(\nu^o) \le C(\nu^o) + \sigma C(\nu^o)\)
从中得出所需结果。

要应用定理 7.2，我们需要找到一个常数 \(\sigma\)，它是 \(\sum_{j \in J} \nu_j (G_j(\nu_j^o) - G_j(\nu_j))\) 与 \(C(\nu^o)\) 之比的上界。以下推论可能有所帮助。

### 推论 7.3

对于每个 \(j \in J\)，假设存在一个常数 \(\sigma_j < 1\)，使得
\(\frac{\nu_j (G_j(\nu_j^o) - G_j(\nu_j))}{\nu_j^* G_j(\nu_j^*)} \le \sigma_j , \quad (7.31)\)
对所有 \(0 \le \nu_j \le \nu_j^*$ 成立。那么 \(\sigma := \max_{j \in J} \sigma_j$ 满足定理 7.2 的条件，因此 \(C(\nu^*) \le (1 - \sigma)^{-1} C(\nu^o)\)。





![](img/704c4163085b3594b6cf3b05535f948a_312_0.png)

图 7.4 定理 7.2 的示意图

**证明** 由于 \(G_j(\cdot)\) 是非递减的，且 (7.31) 对所有 \(0 \le v_j \le v_j^e\) 成立，因此 (7.31) 对所有 \(v_j \ge 0, j \in J\) 成立。因此，它对所有 \(\nu = (\nu_j, j \in J) \in \mathcal{N}\) 成立，因为 \(\mathcal{N} \subset \{ \nu | \nu_j \ge 0, j \in J \}\)。接着可知 (7.30) 对所有 \(\nu \in \mathcal{N}\) 成立，因为
\[ \frac{\sum_{j \in J} \nu_j(G_j(v_j^e) - G_j(v_j))}{C(\nu^e)} = \frac{\sum_{j \in J} \nu_j(G_j(v_j^e) - G_j(v_j))}{\sum_{j \in J} v_j^e G_j(v_j^e)} \le \max_{j \in J} \frac{\nu_j(G_j(v_j^e) - G_j(v_j))}{v_j^e G_j(v_j^e)} . \]

该推论在应用中很有用，此时为每个比率 \(\nu_j(G_j(v_j^e) - G_j(v_j)) / v_j^e G_j(v_j^e)\) 找到单独的上界，比直接找到比率之和的上界更容易。当然，得到的 \(\alpha\) 值通常不会很紧。

图 7.4 说明了对于特定的 \(v_j\) 值（\(0 < v_j < v_j^e\)），\(\nu_j^e G_j(v_j^e)\)（较大矩形的面积）与 \(\nu_j(G_j(v_j^e) - G_j(v_j))\)（较小矩形的面积）之间的关系。在此示例中，等待成本函数 \(G_j(v_j)\) 是严格凸且递增的，且 \(G_j(0) > 0\)。例如，具有线性等待成本函数的稳态 M/M/1 排队即属此情况，其中 \(G_j(v_j) = h_j / (\mu_j - v_j)\)。

### 推论 7.4
假设对于所有设施 \(j \in J\)，\(H_j(v_j) = v_j G_j(v_j)\) 在 \(v_j \ge 0\) 上是严格凸的。那么函数 \(v_j(G_j(v_j^e) - G_j(v_j))\) 在 \(v_j \in [0, v_j^e]\) 上是严格凹的，因此其最大值（记为 \(v_j^*\)）是最优性方程的唯一解，

\( G_j(v_j^*) = G_j(v_j) + v_j G_j'(v_j) . \quad (7.32) \)

由于 \(\sum_{j \in J} v_j(G_j(v_j^*) - G_j(v_j))\) 关于 \(v = (v_j, j \in J)\) 可分，因此比率

\(\frac{\sum_{j \in J} v_j(G_j(v_j^*) - G_j(v_j))}{C(v)},\)

在 \(v = (v_j^*, j \in J)\) 处取得最大值。令

\(\sigma := \frac{\sum_{j \in J} v_j^*(G_j(v_j^e) - G_j(v_j^*))}{C(v^*)} = \frac{\sum_{j \in J} (v_j^*)^2 G_j'(v_j^*)}{C(v^*)}. \quad (7.33)\)

如果 \(\sigma < 1\)，则 \(\sigma\) 满足定理 7.2 的条件，因此 \(C(v^*) \le (1-\sigma)^{-1}C(v^o)\)。

注意，(7.32) 等价于在单个设施中具有社会最优到达率的必要且充分条件，该设施的等待成本函数为 \(G_j(\cdot)\)，线性效用函数的奖励系数为 \(r = G_j(v_j^*)\)。

以下推论结合了推论 7.3 和 7.4。

### 推论 7.5
假设对于所有设施 \(j \in J\)，\(H_j(v_j) = v_j G_j(v_j)\) 在 \(v_j \ge 0\) 上是严格凸的。对于每个 \(j \in J\)，令

\(\sigma_j := \frac{v_j^*(G_j(v_j^e) - G_j(v_j^*))}{v_j^* G_j'(v_j^*)}, \quad (7.34)\)

其中 \(v_j^*\) 是 (7.32) 的唯一解。如果对于所有 \(j \in J\) 都有 \(\sigma_j < 1\)，则 \(\sigma := \max_{j \in J} \sigma_j\) 满足定理 7.2 的条件，因此 \(C(v^*) \le (1-\sigma)^{-1}C(v^o)\)。

如果 \(G_j(v_j)\) 是凸的，\(j \in J\)，则以下推论提供了计算 \(\sigma\) 的另一种方法。

### 推论 7.6
假设对于所有设施 \(j \in J\)，\(G_j(v_j)\) 在 \(v_j \ge 0\) 上是凸的。那么可得

\(\frac{v_j(G_j(v_j^*) - G_j(v_j))}{v_j^* G_j'(v_j^*)} \le \frac{v_j^* G_j'(v_j^*)}{4G_j(v_j^*)} =: \hat{\sigma}_j, \ j \in J .\)

如果对于所有 \(j \in J\) 都有 \(\hat{\sigma}_j < 1\)，则 \(\hat{\sigma} := \max_{j \in J} \{\hat{\sigma}_j\}\) 满足定理 7.2 的条件，因此 \(C(v^*) \le (1-\hat{\sigma})^{-1}C(v^o)\)。

**证明** 由于 \(G_j(\cdot)\) 的凸性，我们有

\(G_j(v_j^*) - G_j(v_j) \le (v_j^* - v_j) G_j'(v_j^*) ,\)

对于所有 \(v_j \in [0, v_j^*]\) 成立。所需结果随后由以下事实得出：

\(v_j(v_j^* - v_j) \le (v_j^*)^2 / 4, \ v_j \in [0, v_j^*] .\)

这个上界，虽然不如之前的那些紧，但具有优势

![](img/704c4163085b3594b6cf3b05535f948a_314_0.png)

图 7.5 线性等待成本函数上界推导的示意图

即它不需要计算 \(v_j^*\), \(j \in J\)。然而，为了使 \(\bar{\sigma}_j < 1\)，函数 \(G_j(v_j)\) 不能“过于凸”。在下面的示例 1 中，我们将此上界应用于线性等待成本函数的情况。

### 示例 1
假设设施的等待成本函数是线性的：$G_j(v_j) = a_j + b_j v_j$，其中 $a_j \ge 0, b_j > 0, j \in J$。图 7.5 说明了在此情况下上界的推导。较小矩形的面积最多为较大矩形面积的四分之一。（这可以直接看出，也可以作为推论 7.6 的应用，利用 $G_j(v_j) \ge b_j v_j = v_j G'_j(v_j)$ 这一事实。）因此，我们可以设置 $\sigma = 1/4$ 并应用定理 7.2 以获得不等式，

```
$C(v^*) \le (1 - \sigma)^{-1} C(v^o) = (4/3) C(v^o)$
```

### 示例 2
假设每个设施在稳态下都表现得像一个具有线性等待成本函数的 M/M/1 排队。那么对于设施 $j \in J$ 我们有

```
$G_j(v_j) = \frac{h_j}{\mu_j - v_j}, 0 \le v_j < \mu_j,$
```

其中 $\mu_j$ 是服务率，$h_j$ 是设施 $j$ 的等待成本系数。在此情况下，\(H_j(v_j) = h_j v_j / (\mu_j - v_j)\)，在 \(0 \le v_j < \mu_j\) 上是严格凸的。从 (7.32) 我们有

```
$v_j^* = \mu_j - \sqrt{\mu_j (\mu_j - v_j^e)}$
```

（注意，等待成本系数 $h_j$ 不出现在此表达式中。）让我们应用推论 7.4。将 $v_j^*$ 代入方程 (7.33) 并化简后得到

```
$$\sigma = \frac{\sum_{j \in J} \left( \sqrt{\mu_j / (\mu_j - v_j^c)} - 1 \right)^2}{\sum_{j \in J} (h_j v_j^c / (\mu_j - v_j^c))}.$$
```

如果 $\sigma < 1$，则定理 7.2 适用，因此 $C(v^*) \le (1 - \sigma)^{-1} C(v^o)$。还要注意，在此情况下，上界 $\sigma$ 是紧的，因为定理 7.2 中的不等式 (7.30) 取等号成立（对于所有 $v_j \ge 0, j \in J$）。

作为替代方案，我们可以应用推论 7.5。将 $v_j^*$ 代入方程 (7.34) 并化简后得到

```
$$\sigma_j = \left( \sqrt{\frac{\mu_j}{v_j^c}} - \sqrt{\frac{\mu_j}{v_j^c} - 1} \right)^2.$$
```

令 \(\rho_j^* := v_j^c / \mu_j, j \in J\)。那么 \(\sigma_j = \phi(\rho_j^*)\)，其中

```
$$\phi(\rho) := \left( \sqrt{\rho^{-1}} - \sqrt{\rho^{-1} - 1} \right)^2 = \frac{2(1 - \sqrt{1 - \rho})}{\rho} - 1.$$
```

注意，\(\phi(\rho)\) 在 \(\rho \in [0, 1)\) 上是严格递增的，并且当 \(\rho \to 1\) 时趋近于 1。令

```
$$\rho^c := \max_{j \in J} \rho_j^c.$$
```

那么

```
$$\sigma := \max_{j \in J} \sigma_j = \phi(\rho^c) \quad (7.35)$$
```

满足定理 7.2 的条件。还要注意，再次，等待成本系数 $h_j, j \in J$ 并未显式出现在此表达式中。然而，设施 $j$ 处的个体最优流量 $v_j^*$ 通常将取决于等待成本系数 $h_j$（以及其他一些或所有设施的等待成本系数 $h_k, k \neq j$）。

方程 (7.35) 的含义是，我们只需在个体最优流量分配下找到具有最大流量强度 $\rho_j^*$ 的设施 $j$，即可找到满足定理 7.2 条件的 $\sigma$ 值。

图 7.6 绘制了 $0 \le \rho < 1$ 时的 $\phi(\rho)$。在表 7.7 中，我们列出了各种 $\rho^c$ 值下的 $\sigma = \phi(\rho^c)$ 值及其对应的 $C(v^*)/C(v^o)$ 上界 $(1 - \sigma)^{-1}$。

如预期，随着 $\rho^c$ 趋近于 1，$C(v^*)/C(v^o)$ 的上界会急剧增加。然而，对于较小的 $\rho^c$ 值，上界给出了更为温和的无政府状态代价估计。例如，当 $\rho^c = 0.30$ 时，免费个体最优（i.o.）分配的成本最多比社会最优（s.o.）分配的成本高 10%；当 $\rho^c = 0.50$ 时，最多高 21%；当 $\rho^c = 0.75$ 时，最多高 50%。即使在 $\rho^c = 0.90$ 时，$C(v^*)$ 也最多只是略大于 $C(v^o)$ 的两倍。





![](img/704c4163085b3594b6cf3b05535f948a_316_0.png)

## 图 7.6 \(\phi(\rho)\) 的图表

| \(\rho^c\) | \(\sigma\) | \((1 - \sigma)^{-1}\) |
|---|---|---|
| 0.10 | 0.0263 | 1.0270 |
| 0.20 | 0.0557 | 1.0590 |
| 0.30 | 0.0889 | 1.0976 |
| 0.40 | 0.1270 | 1.1455 |
| 0.50 | 0.1716 | 1.2071 |
| 0.55 | 0.1970 | 1.2454 |
| 0.60 | 0.2251 | 1.2906 |
| 0.65 | 0.2566 | 1.3452 |
| 0.70 | 0.2922 | 1.4129 |
| 0.75 | 0.3333 | 1.5000 |
| 0.80 | 0.3820 | 1.6180 |
| 0.85 | 0.4417 | 1.7910 |
| 0.90 | 0.5195 | 2.0811 |
| 0.95 | 0.6345 | 2.7361 |
| 0.98 | 0.7522 | 4.0355 |
| 0.99 | 0.8182 | 5.5000 |

## 图 7.7 表：\(\sigma = \phi(\rho^c)\) 和 \((1 - \sigma)^{-1}\) 的值

将这些结果与等待成本为仿射函数的情况进行对比，在这种情况下，上界（较为粗糙，因为它与个体最优率 \(\nu_j^i\) 无关）为 4/3。例如，当 \(\rho^c\) 小于约 0.65 时，\(M/M/1\) 示例（具有严格凹的等待成本函数）的上界小于仿射情况的上界。

当然，本节推导的上界可能相当保守，因为它们与网络拓扑无关。作为极端示例，考虑一个由并行设施组成的网络，每个设施具有相同的等待成本函数。在这种情况下，显然（由对称性可知），个体最优到达率和社会最优到达率重合，因此 \(C(\nu^*) = C(\nu^o)\)，与流量强度的值无关。为了说明在非对称系统中边界可能有多保守，让我们再次考虑 \(n\) 个并行设施网络的特例，这是第 6 章的主题。我们将专注于 \(M/M/1\) 设施。

### 示例 3 并行 M/M/1 设施

考虑一个由 \(n\) 个独立并行设施组成的系统，设施 \(j\) 在稳态下表现为服务率为 \(\mu_j\) 的 \(M/M/1\) 排队系统，\(j \in J\)。有一类客户以固定速率 \(\lambda\) 到达。决策变量是各设施的到达率 \(\nu_j, j \in J\)，其中 \(\sum_{j \in J} \nu_j = \lambda\)。设施 \(j\) 的每位客户等待成本为线性，等待成本系数为 \(h_j$，因此

\(G_j(\nu_j) = \frac{h_j}{\mu_j - \nu_j}, j \in J.\)

在第 6 章的 6.1.2.3 节中，我们分析了 \(h_j = 1, j \in J\) 情况下的比率 \(C(\nu^o)/C(\nu^*)\)，重点研究了重交通情况，即比率在 \(\lambda \rightarrow \mu\) 时的行为，其中 \(\mu = \sum_{j \in J} \mu_j\)（总服务率）。利用设施个体最优和社会最优到达率的显式表达式，我们证明了

\(\lim_{\lambda \uparrow \mu} C(\nu^o)/C(\nu^*) = n\mu / (\sum_{j \in J} \sqrt{\mu_j})^2 \le n,\)

其中 \(n\) 是并行设施的数量。

将此分析扩展到当前模型，可以轻松地证明

\(\frac{C(\nu^o)}{C(\nu^*)} = \frac{\left( \sum_{j \in J} h_j \right) \left( \sum_{j \in J} \mu_j \right) - (\mu - \lambda) \sum_{j \in J} h_j}{\left( \sum_{j \in J} \sqrt{h_j \mu_j} \right)^2 - (\mu - \lambda) \sum_{j \in J} h_j},\)

前提是 \(\lambda\) 足够大，使得所有 \(n\) 个设施都有正的到达率。从这个表达式我们可以看到，比率 \(C(\nu^o)/C(\nu^*)\) 实际上 *随 \(\lambda \rightarrow \mu\) 而减小*，趋近于（有限的）重交通极限，

\(\frac{\left( \sum_{j \in J} h_j \right) \left( \sum_{j \in J} \mu_j \right)}{\left( \sum_{j \in J} \sqrt{h_j \mu_j} \right)^2}.\)

相比之下，上面推导的上界 \((1-\sigma)^{-1}\) 当 \(\lambda \to \mu\) 时趋于无穷大。

让我们更详细地看一下并行设施情况下 \(\sigma\) 的推导。为了保持论述简单，我们再次假设 \(\lambda\) 足够大，使得在个体优化和社会优化下，所有设施都有正的到达率。首先注意，在这种情况下，变分不等式 (7.28) 取等号，即，

$$\sum_{j \in J} (\nu_j^* - \nu_j) G_j(\nu_j^*) = 0, $$

对所有 \(\nu \in \mathcal{N}\) 成立。这是因为

$$\sum_{j \in J} \nu_j = \lambda, \text{ for all } \nu \in \mathcal{N}. $$

因此，(7.29) 也对所有 \(\nu \in \mathcal{N}\) 取等号：

$$C(\nu^*) = C(\nu) + \sum_{j \in J} \nu_j (G_j(\nu_j^*) - G_j(\nu_j)), \text{ for all } \nu \in \mathcal{N}. $$

对于个体最优分配，我们有

$$G_j(\nu_j) = \pi, j \in J, $$

因此 \(C(\nu^*) = \lambda \pi\)。对于在推论 7.4 中推导的上界 \(\sigma\)，我们因此有（使用 (7.33)）

$$\sigma = \frac{\sum_{j \in J} \nu_j^* (G_j(\nu_j^*) - G_j(\nu_j))}{C(\nu^*)} = \frac{\sum_{j \in J} \lambda (\pi - G_j(\nu_j^*))}{\lambda \pi}. $$

由此可见，上界是通过对每个设施 \(j\) 求解一个线性效用的社会优化问题来推导的，其中奖励系数为 \(\pi\)。但是，\(\pi\) 是诱导个体优化客户以速率 \(\nu_j^*\) 加入每个设施 \(j\) 的归因奖励，使得 \(\sum_{j \in J} \nu_j^* = \lambda\)。然而，根据第 6 章的分析，社会优化问题的拉格朗日松弛需要一个归因奖励（拉格朗日乘数）\(\alpha\)，且 \(\alpha\) 严格大于 \(\pi\)。（参见第 6.12.3 节中的引理 6.5。）在社会优化问题中使用 \(\pi\) 而不是 \(\alpha > \pi\) 会导致设施到达率均匀小于个体最优到达率，因此总和严格小于 \(\lambda\)。结果是对 \(C(\nu^*)\) 和 \(C(\nu^o)\) 之间差异的上界，该上界基于对 \(C(\nu^*)\) 的系统性低估。

这种解释说明了为什么在并行 \(M/M/1\) 设施的情况下，比率 \(C(\nu^o)/C(\nu^*)\) 的上界 \((1-\sigma)^{-1}\) 当 \(\lambda \to \mu\) 时趋于无穷大，而比率本身实际上却在减小。

### 7.5 设施最优到达率和路由

排队网络中设施最优到达率和路由的建模与分析，在很大程度上是第 6 章中我们考虑的并行设施情况的直接扩展。我们将考虑合作设施和竞争设施，并专注于模型、技术和结果，以说明从并行设施推广到任意网络时可能发生哪些变化。

#### 7.5.1 合作设施

假设单一运营商（或一组合作运营商）为所有设施 \(j \in J\) 设置通行费 \(\delta_j\)。目标是最大化总利润。我们假设运营设施的成本是固定的。那么最大化总利润等同于最大化总收入，

$$\sum_{j \in J} \nu_j \delta_j,$$

即进入客户支付的通行费所得收入。

通常假设到达的客户是个体优化者，任何特定的通行费值 \(\delta_j, j \in J\) 都会导致到达率 \(\lambda_r, r \in R\)，这些到达率满足平衡条件 (7.2)-(7.5)。为了保持论述简单，我们关注总到达率 \(\lambda\) 为正的情况。那么平衡条件可以写成以下形式：

$$
\begin{aligned} 
U'(\lambda) &= \pi , \\ 
\sum_{r \in R} \lambda_r &= \lambda , \\ 
\sum_{j: j \in r} (\delta_j + G_j(\nu_j)) \ge \pi , r \in R , \\ 
\lambda_r \left( \sum_{j: j \in r} (\delta_j + G_j(\nu_j)) - \pi \right) &= 0 , r \in R , \\ 
\sum_{r: j \in r} \lambda_r &= \nu_j , j \in J , \\ 
\lambda_r \ge 0 , r \in R . 
\end{aligned}
$$

因此，我们有以下设施优化问题的表述：

$$
\begin{aligned} 
\max_{\{x, \lambda, \lambda_r, r \in R, \delta_j, j \in J\}} \sum_{j \in J} \nu_j \delta_j \\ 
\text{s.t. } \lambda_r \left( \sum_{j: j \in r} (\delta_j + G_j(\nu_j)) - \pi \right) &= 0 , r \in R , 
\end{aligned}
$$



$$\sum_{j:j \in r} (\delta_j + G_j(\nu_j)) \ge \pi, r \in R,$$ $$\sum_{r:j \in r} \lambda_r = \nu_j, j \in J,$$ $$\sum_{r \in R} \lambda_r = \lambda,$$ $$U'(\lambda) = \pi,$$ $$\lambda_r \ge 0, r \in R.$$

利用第三组约束，我们可以将目标函数写成等价形式为

$$\sum_{r \in R} \lambda_r \sum_{j:j \in r} \delta_j.$$

对 $r \in R$ 求和第一组约束（互补松弛条件），并从目标函数中减去该和（其等于零），然后化简，得到以下等价问题：

**(F)**
$$
\max_{\{\pi, \lambda_r, r \in R, \delta_j, j \in J\}} \sum_{r \in R} \lambda_r (\pi - \sum_{j:j \in r} G_j(\nu_j))
$$ s.t.
$$
\lambda_r \left( \sum_{j:j \in r} (\delta_j + G_j(\nu_j)) - \pi \right) = 0, r \in R,
$$
$$
\sum_{j:j \in r} (\delta_j + G_j(\nu_j)) \ge \pi, r \in R,
$$
$$
\sum_{r:j \in r} \lambda_r = \nu_j, j \in J,
$$
$$
\sum_{r \in R} \lambda_r = \lambda,
$$
$$
U'(\lambda) = \pi,
$$
$$
\lambda_r \ge 0, r \in R.
$$

现在考虑去掉前两组约束的问题。利用最后一个等式约束从目标函数中消去 $\pi$，我们得到设施优化问题的以下（松弛）版本：

**(F')**
$$
\max_{\{\lambda, \lambda_r, r \in R, \nu_j, j \in J\}} \lambda U'(\lambda) - \sum_{r \in R} \lambda_r \sum_{j:j \in r} G_j(\nu_j)
$$ s.t.
$$
\sum_{r \in R} \lambda_r = \lambda,
$$
$$
\sum_{r:j \in r} \lambda_r = \nu_j,
$$
$$
\lambda_r \ge 0, r \in R.
$$

该问题与社会优化问题（S）形式相同，只是效用函数 \(U(\lambda)\) 被 \(\tilde{U}(\lambda) = \lambda U''(\lambda)\) 所取代。若 \(\tilde{U}(\lambda)\) 为凹函数且非递减，则可将为社会优化问题推导的技术和结果应用于此设施优化问题的松弛版本。若 \(\tilde{U}(\lambda)\) 不是凹函数且非递减，则相同的技术和许多结果仍然适用，但需注意 KKT 条件可能不再具有唯一解（参见第 2 章第 2.1.3 节和第 6 章第 6.1.3 节）。

仍有待考察松弛版本 (F') 与原始版本 (F) 之间的关系。为此，令 \(\xi_r := \sum_{j:j \in r} \delta_j, r \in R\)。即，\(\xi_r\) 是选择路由 \(r\) 的客户支付的总通行费。请注意，问题 (F) 中的前两组约束（变量 \(\delta_j, j \in J\) 唯一出现的地方）可以等价地写成：

```
\(\xi_r \ge \pi - \sum_{j:j \in r} G_j(\nu_j), r \in R; \quad (7.36)\)
\(\xi_r = \pi - \sum_{j:j \in r} G_j(\nu_j), \text{if } \lambda_r > 0, r \in R. \quad (7.37)\)
```

因此，如果我们可以自由独立地选择路由通行费 \(\xi_r\)，则可以先求解松弛问题 (F')，再选择 \(\xi_r\) 以满足 (7.36) 和 (7.37)，从而求解问题 (F)。（这是我们在第 2 章单一设施情形和第 6 章并行设施情形中能够采用的方法。）因此，两个问题的目标函数最优值将相同。

但实际上，我们不能独立地选择路由通行费，因为它们必须满足约束，

```
\(\xi_r = \sum_{j:j \in r} \delta_j, r \in R,\)
```

其中 \(\delta_j \ge 0, j \in J\)。即，必须存在一组非负的设施通行费，使得每条路由上的总通行费等于该路由上所有设施的通行费之和。这是否成立取决于网络的拓扑结构和路由通行费的值，而路由通行费由 (7.36) 和 (7.37)（非唯一地）确定。因此，一般而言，这一要求对路由到达率 \(\lambda_r, r \in R\) 的可行值施加了额外约束。

总结如下：

- 1. 若对路由收取通行费，则可通过求解问题 (F') 得到设施最优的路由到达率 \(\lambda_r, r \in R\)。随后可通过设定 \(\xi_r = U'(\lambda) - \sum_{j:j \in r} G_j(\nu_j), r \in R\) 得到最优路由通行费。所有非负路由到达率对问题 (F') 均可行，因为等式约束仅用于用 \(\lambda_r, r \in R\) 来定义 \(\lambda\) 和 \(\nu_j, j \in J\)。

- 2. 若在设施处收取通行费，则可通过求解问题 **(F)** 得到设施最优的路由到达率 \(\lambda_r, r \in R\) 和通行费 \(\delta_j, j \in J\)。路由到达率对问题 **(F)** 可行的充要条件是它们属于集合

\(\mathcal{L} := \left\{ (\lambda_r, r \in R) : \exists \delta_j, j \in J, \text{ s.t. (7.36) and (7.37) are satisfied } , r \in R \right\}\),
其中 \(\xi_r := \sum_{j: j \in r} \delta_j, r \in R\)；\(\nu_j := \sum_{r: j \in r} \lambda_r, j \in J\)；\(\lambda := \sum_{r \in R} \lambda_r\)；以及
\(\pi := U'(\lambda)\)。

由此可见，一般而言，问题 **(F)** 的目标函数最优值可能小于松弛问题 **(F')** 的目标函数最优值。换句话说，合作设施对每条路由收取通行费总是比对每个设施收取通行费更有利（或至少不会更差）。

##### 7.5.1.1 合作设施：固定总到达率

在本小节中，我们简要考虑固定总到达率 \(\lambda\) 情况下的合作设施最优解。问题形式如下：

\(\begin{aligned}
\max_{\{\pi, \lambda_r, r \in R, \delta_j, j \in J\}} & \sum_{j \in J} \nu_j \delta_j \\
\text{s.t.} \quad & \pi \le \sum_{j: j \in r} (\delta_j + G_j(\nu_j)), \quad r \in R, \\
& \pi = \sum_{j: j \in r} (\delta_j + G_j(\nu_j)), \quad \text{if } \lambda_r > 0, \quad r \in R, \\
& \nu_j = \sum_{r: j \in r} \lambda_r, \quad j \in J, \\
& \sum_{r \in R} \lambda_r = \lambda, \\
& \lambda_j \ge 0, \quad j \in J.
\end{aligned}\)

与我们在第 6 章第 6.1.3.2 节用于并行设施的论证相同，得出相同结论：合作设施可以通过选择任意大的全价 \(\pi\)，然后设定设施通行费使得 \(\sum_{r \in R} \lambda_r = \lambda\)，从而获得任意大的收入。细节留给读者。与并行设施的特殊情况一样，此结果的经济动机显而易见。由于设施在合作，它们充当垄断服务提供商，面对完全无弹性的需求。

##### 7.5.1.2 合作设施：重尾回报

在单类网络中，若 \(\lambda \to 0\) 时 \(\lambda U'(\lambda) \to \infty\)，会发生什么情况？对于并行设施的特殊情况，我们看到设施运营商可以通过选择任意小的到达率（等价地，收取任意大的通行费）并将所有流量导向零流量等待成本 \(G_j(0)\) 最小的设施 \(j\)，从而获得任意大的利润。

利用类似论证，我们可以将此结果推广到任意单类排队网络。再次，我们发现使用以到达率 \(\lambda_r, r \in R\) 作为决策变量的设施优化问题表述很方便。我们将从松弛版本（问题 \((\mathbf{F}')\)）开始，此处为方便起见重新给出：

\(\max_{\{\lambda, \lambda_r, r \in R, \nu_j, j \in J\}} \quad \lambda U'(\lambda) - \sum_{r \in R} \lambda_r \sum_{j \in J^r} G_j(\nu_j)\)
\( (\mathbf{F}') \quad \text{s.t.} \quad \sum_{r \in R} \lambda_r = \lambda,\)
\(\sum_{r: j \in J^r} \lambda_r = \nu_j,\)
\(\lambda_r \ge 0, \quad r \in R.\)

回顾，一般而言，问题 \((\mathbf{F}')\) 的最优解可以通过收取适当的路由通行费 \(\xi_r, r \in R\) 来实现，但不一定通过收取设施通行费 \(\delta_j, j \in J\) 来实现。然而，对于我们所寻求的结果，两种实现方式均可行，正如我们将展示的那样。

考虑一个固定的任意 \(\lambda\)。由于 \(\lambda\) 固定，对应于此 \(\lambda\) 值的最优 \(\lambda_j, j \in J\) 将求解以下最小化问题：

\(\min_{\{\lambda_r, r \in R\}} \quad \sum_{r \in R} \lambda_r \sum_{j \in J^r} G_j(\nu_j)\)
\(\text{s.t.} \quad \sum_{r \in R} \lambda_r = \lambda,\)
\(\sum_{r: j \in J^r} \lambda_r = \nu_j,\)
\(\lambda_r \ge 0, \quad r \in R.\)

该问题的必要且充分的 KKT 条件为：

\(\alpha \le \sum_{j \in J^r} (G_j(\nu_j) + \lambda_r G'_j(\nu_j)) + \sum_{s \neq r} \sum_{j \in J^r \cap J^s} G'_j(\nu_j), r \in R,\)
\(\alpha = \sum_{j \in J^r} (G_j(\nu_j) + \lambda_r G'_j(\nu_j)) + \sum_{s \neq r} \sum_{j \in J^r \cap J^s} G'_j(\nu_j), \text{if } \lambda_r > 0, r \in R,\)
\(\lambda = \sum_{r \in R} \lambda_r; \nu_j = \sum_{r: j \in J^r} \lambda_r, j \in J; \lambda_r \ge 0, r \in R.\)

令 \( G_r(0) := \sum_{j \in J^r} G_j(0), r \in R \)。假设路由按以下顺序排列：

\(\tilde{G}_1(0) < \tilde{G}_r(0), r \neq 1.\)

（为简单起见，我们假设严格不等式。）





定理 7.7 对于足够小的 \(\lambda > 0\)，合作设施最优到达率分配为

\(\lambda_1 = \lambda ; \lambda_r = 0 , r \neq 1 .\)

此外，该分配可以通过在任一设施 \(j \in J\) 上收取通行费 \(\delta_j = U'(\lambda) - \bar{G}_j(\lambda)\)，而在其他各设施上收取零通行费来实现。

证明 只需证明该分配在足够小的 \(\lambda\) 时满足上述 \(KKT\) 条件。对于该特定分配，当满足

\(\alpha = \bar{G}_1(\lambda) + \lambda \bar{G}'_1(\lambda) ,\)

\(\alpha < \bar{G}_r(0) , r \neq 1\)

时，这些条件成立。

由于 \(\bar{G}_1(\lambda) + \lambda \bar{G}'_1(\lambda)\) 是 \(\lambda\) 的连续函数，对于足够小的 \(\lambda\)，有

\(\alpha = \bar{G}_1(\lambda) + \lambda \bar{G}'_1(\lambda) < \bar{G}_r(0) , r \neq 1 ,\)

因此 \(KKT\) 条件得到满足。\(\blacksquare\)

作为该定理的推论，有

**推论 7.8** 假设当 \(\lambda \to 0\) 时 \(U''(\lambda) \to \infty\)。那么，当 \(\lambda \to 0\) 时，合作设施最优解的目标函数无界。最优解包括将总到达率 \(\lambda\) 分配给路由 1（即无流量总等待成本 \(\bar{G}_r(0)\) 最小的路由 \(r\)），然后令 \(\lambda \to 0\)。

#### 7.5.2 竞争设施

假设现在每个设施都有一个独立的运营商，该运营商设定该设施的通行费，其目标是最大化该设施的总利润。同样假设设施运营成本固定，因此最大化设施 \(j\) 的利润等同于最大化其收入，

\(\nu_j \delta_j ,\)

即由使用该设施的客户支付的通行费所得。

假设（如常规）到达的客户是个体优化者，任何特定的通行费取值集合 \(\delta_j, j \in J\) 都会导致路由到达率 \(\lambda_r, r \in R\) 和设施流量 \(\nu_j, j \in J\)，这些取值满足均衡条件 (7.2)-(7.5)。每个（竞争的）收益最大化设施运营商都寻求在其设施上找到一个通行费取值，以最大化其收入，并将均衡条件作为约束。我们寻求通行费的纳什均衡解，即一组 \(\delta_j, j \in J\) 的取值，使得在每个设施 \(j\) 上，\(\delta_j\) 在该设施上最大化收入 \(\nu_j \delta_j\)，并假设 \(\delta_k, k \neq j\) 不变。换句话说，没有设施运营商能够通过单方面改变其通行费取值而获益（即在其设施上获得更大收入）。

聚焦于特定设施 $j$，通行费集合 $\{\delta_k, k \in J\}$ 如果满足以下条件，则相对于该设施满足纳什均衡特征：$\delta_j$ 最大化 \(\nu_j \delta_j\)，并将上述 i.o. 均衡条件作为约束（其中 \(\delta_k, k \neq j\) 固定）。也就是说，\(\delta_j\) 在以下问题中取得最大值：

$$
\begin{aligned}
\max_{\{\pi, \lambda, \delta_r, r \in R, \nu_k, k \in J\}} & \quad \nu_j \delta_j \\
(\mathbf{F}_j) \quad \text{s.t.} \quad & \lambda_r \left( \sum_{k: k \in r} (\delta_k + G_k(\nu_k)) - \pi \right) = 0, \quad r \in R, \\
& \sum_{k: k \in r} (\delta_k + G_k(\nu_k)) \geq \pi, \quad r \in R, \\
& \sum_{r: k \in r} \lambda_r = \nu_k, \quad k \in J, \\
& \sum_{r \in R} \lambda_r = \lambda, \\
& U'(\lambda) = \pi, \\
& \lambda_r \geq 0, \quad r \in R.
\end{aligned}
$$

其中 \(\delta_k, k \neq j\) 固定。与其继续分析此问题的一般形式，不如仅考虑一个特例，以说明一般网络中某些在并行设施情况下不存在的特性。

##### 7.5.2.1 竞争设施：串列队列

单类网络的一个有趣特例是只有一条路由，且该路由包含所有设施 \(j \in J\)。尽管我们的网络模型不区分路由上设施的顺序，我们将此称为串列队列的情况。同样，为保持阐述简单，我们假设到达率 \(\lambda\) 为正。

在总到达率 \(\lambda\) 可变且效用函数为 \(U(\lambda)\) 的情况下，设施 \(j\) 的优化问题可写为：

$$
\begin{aligned}
\max_{\{\delta, \lambda\}} & \quad \lambda \delta_j \\
(\mathbf{F}_j) \quad \text{s.t.} \quad & U'(\lambda) = \sum_{k \in J} (\delta_k + G_k(\lambda)), \\
& \lambda \geq 0,
\end{aligned}
$$

其中 \(\delta_k, k \neq j\) 固定。通行费集合 \(\{\delta_k, k \in J\}\) 构成竞争设施运营商的纳什均衡，当且仅当它们连同总到达率同时满足所有 \(j \in J\) 的优化问题 \((\mathbf{F}_j)\)。

对于每个 \(j \in J\) 且给定 \(\delta_k, k \neq j\)，定义

$$
\bar{G}_j(\lambda) := G_j(\lambda) + \sum_{k \neq j} (\delta_k + G_k(\lambda)) .
$$

则问题 (F_j) 可等价地写为

max_{\{\lambda \ge 0\}} U'(\lambda) - \lambda \tilde{G}_j(\lambda)

其中 \(\delta_k, k \neq j\) 固定且 \(\delta_j = U'(\lambda) - \tilde{G}_j(\lambda)\)。该问题与单个设施的设施优化问题形式相同（参见第2章第2.1.3节）。对于该问题，\(\lambda > 0\) 最优的 KKT 条件为

\(U'(\lambda) + \lambda U''(\lambda) = \tilde{G}_j(\lambda) + \lambda \tilde{G}'_j(\lambda)\)

为了使 \(\lambda\) 和 \(\delta_j, j \in J\) 构成竞争设施运营商的纳什均衡，该条件必须对所有设施 \(j \in J\) 同时成立。特别是，该方程右边必须等于某个与 \(j\) 无关的常数 \(\alpha\)。这意味着

\(\alpha = \sum_{k \neq j} \delta_k + \sum_{k \in J} (G_k(\lambda) + \lambda G'_k(\lambda)), j \in J\)

因此 \(\sum_{k \neq j} \delta_k\) 也必须与 \(j\) 无关。只有当所有设施 \(k \in J\) 的设施通行费 \(\delta_k\) 相同时，这才可能成立。

令 \(\xi := \sum_{k \in J} \delta_k\)，则每个 \(\delta_k = \xi/n\)，其中 \(n\) 为设施总数。因此，串列队列的竞争设施优化问题可以先求解单设施问题，

max_{\{\lambda \ge 0\}} U'(\lambda) - \lambda \tilde{G}(\lambda)

其中 \(\tilde{G}(\lambda) := \sum_{k \in J} G_k(\lambda)\)，然后设定 \(\xi = U'(\lambda) - \tilde{G}(\lambda)\) 和 \(\delta_k = \xi/n, k \in J\)。由此可见，在这种情况下，竞争设施最优解也是合作问题的最优解。（逆命题不成立，因为任何满足 \(\sum_{k \in J} \delta_k = \xi\) 的设施通行费集合 \(\delta_k, k \in J\) 对合作问题都是最优的。）

### 7.6 尾注

## 第 6.1.2.1 节

关于单类网络中最优到达率和路由的早期研究大多由道路交通流理论的研究人员完成。Wardrop [196] 指出了在此背景下社会优化与个体优化的区别。确实，在道路交通流理论中，个体最优的流量分配（交通分配）通常被称为 Wardrop 均衡。一本有影响力的早期参考文献是 Beckmann, McGuire 和 Winsten [17] 的著作。Dafermos 及其同事在一系列以 [50] 开头的论文中开发了社会最优和个体最优流量分配的数值计算算法。有关道路交通网络数学理论的全面论述，参见 Sheffi [178]。电信领域的研究人员认识到，网络中流量分配的一般模型也可应用于通信网络。Bertsekas 和 Gallager [20] 是该领域早期研究的一本优秀全面参考书。有关更近期的参考文献，强调定价，参见 Courcoubetis 和 Weber [44]。有关电信领域博弈模型的全面调查，参见 Altman 等人 [6]。

## 第 7.4.1 节

Braess 的原始论文（德语）是 [28]。关于 Braess 悖论及其影响的英文讨论，参见，例如，Murchland [149]、Frank [67]、Dafermos 和 Nagourney [49] 以及 Cohen 和 Kelly [40]。第 7.4.1 节中的示例网络基于 Correa 等人 [41] 提出的网络。

第 7.4.3 节中的示例表明，社会最优分配的边际成本可能小于个体最优分配的平均成本，据我所知，这是新的。

## 第 7.4.5 节

最早找到个体最优分配与社会最优分配成本差异的界限（且与网络拓扑无关，并且显然最早提出“价格无政府状态”这一术语）的论文由 Roughgarden 和 Tardos 撰写（参见，例如，[163]、[166]、[164]、[165]）。利用变分不等式 (7.28) 推导价格无政府状态不等式 (7.29) 的简单方法取自 Correa 等人 [41]。关于在交通网络分析中使用变分不等式的优秀参考文献是 Nagourney [150]。

Stidham [190] 将并行排队设施的分析扩展到排队网络，并将个体最优成本与社会最优成本之比的重交通行为与 Roughgarden 和 Tardos 的价格无政府状态方法推导的界限进行了比较。

### 第 7.5.2.1 节

Veltman 和 Hassin [195] 考虑了本节讨论模型的一个变体。他们使用“互补产品”这一术语来描述其模型，反映了这样一种性质：一个设施价格的上升往往会减少而非增加另一个设施的需求。





## 排队网络的多类模型

在本章中，我们继续讨论如何将前几章介绍的一些模型和技术扩展到排队网络。我们现在考虑包含多个客户类别的排队网络。

我们的模型是第7章模型的多类推广，在第7章模型中，单类作业的到达率和路由是决策变量。在这里，必须为每个客户类别选择到达率和作业路由。该模型也可以视为第4章引入的多类模型从单一设施到网络的推广。

### 8.1 一般模型

与第7章单类模型的情况一样，我们考虑一个由设施集合 \(J\) 和路由集合 \(R\) 组成的网络。每条路由 \(r \in R\) 由一组设施（或资源）组成，我们使用符号 \(j \in r\) 表示设施 \(j\) 在路由 \(r\) 上。

现在有 \(m\) 个不同的客户类别，标记为 \(i \in M\)，其中 \(M = \{1, 2, ..., m\}\)。令 \(\lambda_i\) 表示类别 \(i\) 的到达率（流量）（一个决策变量），\(i \in M\)。\(\lambda_i\) 的可行值集合表示为 \(A_i\)。我们的默认假设是 \(A_i = [0, \infty)\)，\(i \in M\)。当类别 \(i\) 的到达率为 \(\lambda_i\) 时，类别 \(i\) 每单位时间获得效用 \(U_i(\lambda_i)\)。像往常一样，我们假设 \(U_i(\lambda_i)\) 在 \(\lambda_i \in A_i\) 上是非递减、可微和凹的。

对于每个类别 \(i\)，网络中可能有几条可用路由。类别 \(i\) 的可用路由集合表示为 \(R_i\)（\(R_i \subseteq R\)）。每个进入系统的类别-\(i\) 作业必须分配给一条路由 \(r \in R_i\)。令 \(\lambda_{ir}\) 表示分配给路由 \(r\) 的类别-\(i\) 流量，\(r \in R_i\)。流量 \(\lambda_{ir}\)，\(r \in R_i\)，\(i \in M\)，是决策变量，受约束：对于每个类别 \(i\)，类别-\(i\) 的总流量必须等于 \(\lambda_i\)：

\(\sum_{r \in R_i} \lambda_{ir} = \lambda_i, \ i \in M .\)

令 \(\nu_j\) 表示设施 \(j\) 的总流量：即所有使用该设施的路由上的流量之和。即，

\(\nu_j = \sum_{i \in M} \sum_{r \in R_i: j \in r} \lambda_{ir}, \ j \in J .\)

我们假设在每个设施 \(j\) 上，每个类别的等待成本是该设施总流量 \(\nu_j\) 的函数。令 \(G_{ij}(\nu_j)\) 表示设施 \(j\) 上类别-\(i\) 作业的平均等待成本。我们假设 \(G_{ij}(\nu_j)\) 取值在 \([0, \infty]\) 上，并且在 \(\nu_j, 0 \le \nu_j < \infty\) 上是严格递增和可微的。

**Remark 1** 更一般的模型将允许等待成本函数 \(G_{ij}(\cdot)\) 依赖于向量 \((\lambda_{ir}, i \in M, r \in R_i : j \in r)\)，而不仅仅是依赖于其分量之和 \(\nu_j\)。这样的模型将允许在设施上实行优先级规则和/或类别相关的服务率。具有这些特征的多类单设施系统的分析技术已在第4章中详细开发。这些技术也可以应用于网络环境，但为了保持论述简单，我们在本章中不会这样做，而是将这些推广留给读者。

鉴于各设施上的流量 \(\nu_j\)，类别-\(i\) 作业沿特定路由 \(r\) 所产生的总等待成本是该路由上各设施产生的等待成本之和：

\(\sum_{j \in r} G_{ij}(\nu_j), \quad r \in R_i .\)

还可能有一种过路费 \(\delta_j\)，向每个使用设施 \(j\) 的客户收取，\(j \in J\)，和/或一种过路费 \(\xi_i\)，向每个进入系统的类别-\(i\) 客户收取，\(i \in M\)。在这种情况下，进入系统并使用路由 \(r \in R_i\) 的类别-\(i\) 作业的总成本（全价）由以下公式给出

\(\xi_i + \sum_{j \in r} (\delta_j + G_{ij}(\nu_j)) .\)

**Remark 2** 更一般的模型将允许每个设施的过路费取决于类别，但我们不需要这种普遍性，因为我们将注意力局限于在每个设施上每个类别的等待成本仅取决于该设施总流量的模型。

**Example 1 Linear Waiting Costs** 假设设施 \(j\) 上作业的平均等待时间与类别无关，是 \(j\) 上总流量的一个函数 \(W_j(\nu_j)\)。我们假设 \(W_j(\nu_j)\) 取值在 \([0, \infty]\) 上，并且在 \(\nu_j, 0 \le \nu_j < \infty\) 上是严格递增和可微的。假设类别 \(i\) 的作业如果经历的等待时间等于 \(t, t \ge 0\)，则产生等待成本 \(h_i \cdot t\)。那么

\( G_{ij}(\nu_j) = h_i \cdot W_j(\nu_j), \quad i \in M, \quad j \in J ,\)

类别-\(i\) 作业沿路由 \(r \in R_i\) 所产生的总等待成本由以下公式给出

\( h_i \cdot \sum_{j \in r} W_j(\nu_j) ,\)

\( i \in M \).

作为实现这些假设的排队模型示例，考虑一个稳态运行的FIFO M/M/1设施网络。令 \(\mu_j\) 表示设施 \(j\) 的服务率，\(j \in J\)，并假设每个设施都使用FIFO队列规则。那么

\(W_j(\nu_j) = \frac{1}{\mu_j - \nu_j}, 0 \le \nu_j < \mu_j,\) (8.1)

与 \(W_j(\nu_j) = \infty\) 对于 \(\nu_j \ge \mu_j, j \in J\)。

如前所述，\(W_j(\nu_j)\) 的公式 (8.1) 也适用于每个设施都在处理器共享（PS）或后进先出抢先恢复（LIFO-PR）规则下运行的 M/GI/1 设施网络。

与我们之前用于选择到达率的模型一样，决策问题的解取决于谁在做决策以及使用什么标准。决策可以由只关心自身净效用的个别客户做出（个体最优），由为每个类别关心该类别获得的净收益的代理人做出（类别最优），由关心最大化所有客户总净效用的代理人做出（社会最优），或由关心最大化利润的系统操作员做出（设施最优）。

在考虑一般模型的几个特殊情况之前，我们首先在一般模型的设置下，在效用和等待成本函数的弱条件下，建立了每个最优性标准的解的存在性（以及在某些情况下的唯一性）。我们还表明，前一章中关于无政府状态代价的许多结果，经过适当修改后，也扩展到了一般多类模型。

#### 8.1.1 个体最优到达率

个体最优分配的均衡条件为

\(U'_i(\lambda_i) \le \xi_i + \sum_{j \in r} (G_{ij}(\nu_j) + \delta_j), i \in M, r \in R_i,\) (8.2)
\(U'_i(\lambda_i) = \xi_i + \sum_{j \in r} (G_{ij}(\nu_j) + \delta_j), \text{if } \lambda_{ir} > 0, i \in M, r \in R_i,\) (8.3)
\(\nu_j = \sum_{i \in M} \sum_{r \in R_i: j \in r} \lambda_{ir}, j \in J,\) (8.4)
\(\lambda_i = \sum_{r \in R_i} \lambda_{ir}, i \in M,\) (8.5)
\(\lambda_{ir} \ge 0, i \in M, r \in R_i.\) (8.6)

##### 8.1.1.1 个体最优解的存在性和唯一性

在温和的技术假设下，我们可以证明均衡条件 (8.2)-(8.6) 存在唯一解。

##### 假设 1

存在一个紧凑凸集 $\tilde{A} \subseteq A = \prod_{i \in M} A_i$ 使得

- 1. 对于所有 $i \in M, j \in J$ 以及 $\lambda = (\lambda_{ir}, i \in M, r \in R_i) \in \tilde{A}$，都有 $G_{ij}(\nu_j) < \infty$，
- 2. 对于所有 $i \in M, r \in R_i$ 以及所有 $\lambda \in A - \tilde{A}$，都有 $U'_i(\lambda_i) < \xi_i + \sum_{j: j \in r} (\delta_j + G_{ij}(\nu_j))$，

其中 $\nu_j = \sum_{i \in M} \sum_{r \in R_i: j \in r} \lambda_{ir}, j \in J$。

##### 定理 8.1

在假设 1 下，均衡条件存在唯一解，该解表征了个体最优到达率向量 $\lambda^*$。

该定理的证明推迟到下一节，因为它依赖于构建一个与个体优化问题等价的类别优化问题。

有关满足此假设的示例，请参见下一节的讨论。

#### 8.1.2 类别最优到达率

我们现在从每个类别经理的角度考虑这个问题。类别 \(i\) 的类别经理关注于最大化类别 \(i\) 作业每单位时间获得的净收益 \(B_i(\lambda)\)，其中

\(B_i(\lambda) = U_i(\lambda_i) - \sum_{r \in R_i} \lambda_{ir} \sum_{j: j \in r} (\xi_i + \theta_j + G_{ij}(\nu_j)), \quad i \in M, \quad (8.7)\)

与 \(\lambda_i = \sum_{r \in R_i} \lambda_{ir}, i \in M\)，且 \(\nu_j = \sum_{i \in M} \sum_{r \in R_i: j \in r} \lambda_{ir}, j \in J\)。等价地，我们可以将 \(B_i(\lambda)\) 写为

\(B_i(\lambda) = U_i(\lambda_i) - (\lambda_i \xi_i + \sum_{j \in J} H_{ij}(\lambda)) ,\)

其中

\(H_{ij}(\lambda) := \sum_{r \in R_i: j \in r} \lambda_{ir} (\theta_j + G_{ij}(\nu_j)) . \quad (8.8)\)

也就是说，\(H_{ij}(\lambda)\) 是类别-\(i\) 作业在设施 \(j\) 上每单位时间产生的成本（包括过路费）。

因此，类别 \(i\) 的类别经理的目标是求解以下极大化问题：

\(\max_{\{\lambda_i, \lambda_{ir}, r \in R_i, \nu_j, j \in J\}} \quad U_i(\lambda_i) - (\lambda_i \xi_i + \sum_{j \in J} H_{ij}(\lambda))\)
\((C_i) \quad \text{s.t.} \quad \lambda_i = \sum_{r \in R_i} \lambda_{ir},\)
\(\quad \quad \quad \quad \quad \quad \nu_j = \sum_{k \in M} \sum_{r \in R_k: j \in r} \lambda_{kr}, \quad j \in J,\)
\(\quad \quad \quad \quad \quad \quad \lambda_{ir} \ge 0, \quad r \in R_i,\)



其中 \(\lambda_{ks}, s \in R_k, k \neq i\) 是固定的。若向量 \((\lambda)\) 是各类的纳什均衡，即 \(\lambda\) 同时对每个类 \(i \in M\) 求解了问题 \((C_i)\)，则称其为类最优。

问题 \((C_i)\) 的 KKT 条件（其中 \(H_{ij}(\lambda)\) 由 (8.8) 定义）为：

\[
\begin{aligned}
U_i(\lambda_i) &\le \xi_i + \sum_{j \in J^r} \left[\delta_j + G_{ij}(\nu_j) + \sum_{s \in R_i: j \in s} \lambda_{is} G'_{ij}(\nu_j)\right], \quad r \in R_i,\\
U_i(\lambda_i) &= \xi_i + \sum_{j \in J^r} \left[\delta_j + G_{ij}(\nu_j) + \sum_{s \in R_i: j \in s} \lambda_{is} G'_{ij}(\nu_j)\right],\\
&\quad \text{if } \lambda_{ir} > 0, \quad r \in R_i,\\
\lambda_i &= \sum_{r \in R_i} \lambda_{ir},\\
\nu_j &= \sum_{k \in M} \sum_{s \in R_k: j \in s} \lambda_{ks}, \quad j \in J,\\
\lambda_{ir} &\ge 0, \quad r \in R_i.
\end{aligned}
\]

因此，为了使解为类最优，上述条件必须对所有类 \(i \in M\) 同时成立。注意，类最优解可通过对各设施 \(j (j \in J)\) 上自优化的类-\(i\) 客户额外收取等于

\[
\sum_{s \in R_i: j \in s} \lambda_{is} G'_{ij}(\nu_j),
\]

的过路费来诱导，该过路费是设施 \(j\) 处类-\(i\) 到达率边际增加对仅类-\(i\) 客户产生的外部效应。

##### 8.1.2.1 类最优解的存在性与唯一性

为确定存在唯一类最优分配的条件，我们将采用第 4 章第 4.2.2.1 节所用方法的扩展。需要以下假设：

假设 2 存在一个紧多面凸集 \(\bar{A} \subseteq A := \prod_{i \in M} A_i\)，使得

- 1. 对所有 \(i \in M, j \in J\)，\(G_{ij}(\nu_j) < \infty\)，且 \(\lambda = (\lambda_{ir}, i \in M, r \in R_i) \in \bar{A}\)，其中 \(\nu_j = \sum_{i \in M} \sum_{r \in R_i: j \in r} \lambda_{ir}, j \in J\)；

- 2. 对每个 \(\lambda \in A\)，存在 \(\lambda' = (\lambda'_{ir}, i \in M, r \in R_i) \in \bar{A}\)，在该点中定义 \(\bar{A}\) 的约束中仅（可能）部分非负性约束为活跃约束，且对所有 \(i \in M\) 有 \(B_i(\lambda') \ge B_i(\lambda)\)。

假设 3 对所有 \(i \in M\)，\(\sum_{j \in J} H_{ij}(\lambda)\) 是关于 \((\lambda_{ir}, r \in R_i)\) 的共同凸函数，对每组固定值 \(\lambda_{ks}, s \in R_k, k \neq i\) 且 \(\lambda \in A\) 均成立。

采用与第 4 章第 4.2.2.1 节相同的方法，作为 Rosen [161] 中定理 2 和定理 6 的推论，可以证明以下定理。

### 定理 8.2 在假设 2 和 3 下，类优化问题的解存在并定义了唯一的纳什均衡。

为了了解该定理在多类网络特定示例中的应用，考虑每个设施 \(j\) 在稳态下作为具有 FIFO 纪律和线性等待成本函数的 M/M/1 排队系统运行的情况。在此情形下，\(G_{ij}(v_j) = h_i \cdot W_j(v_j)\)，其中

\[
W_j(v_j) = \frac{1}{\mu_j - v_j}, \quad 0 \le v_j < \mu_j, \quad (8.9)
\]

当 \(v_j \ge \mu_j\) 时 \(W_j(v_j) = \infty\)。给定 \(\epsilon_j\)，其中 \(0 < \epsilon_j < \mu_j, j \in J\)。定义

\[
\hat{A} := \left\{ \Lambda : \nu_j = \sum_{k \in M} \sum_{s \in R_k: j \in s} \lambda_{ks} \le \mu_j - \epsilon_j, j \in J \right\}.
\]

由于 \(\hat{A}\) 由线性不等式定义，它是闭集且为凸集。它是有界的，因为它包含在有界集合

\[
\tilde{A} := \left\{ \Lambda : \sum_{r \in R_k} \lambda_{kr} \le \max_{j \in J} \mu_j, k \in M \right\}.
\]

则假设 2 (1) 成立。由于 \(v_j \uparrow \mu_j\) 时 \(W_j(v_j) \uparrow \infty\)，我们可以选取足够小的 \(\epsilon_j > 0\) 使得假设 2 (2) 成立。最后，由于 \(W_j(\cdot)\) 是凸且递增的，假设 3 成立。

##### 8.1.2.2 定理 8.1 的证明

我们将采用第 4 章第 4.2.2.1 节论证的扩展，构建一个与个体优化问题等价的类优化问题。个体最优解的存在性与唯一性则随之由此类优化问题的解的存在性与唯一性得出。

考虑特定类 \(i\) 和极大化问题，

\[
\begin{aligned}
\max_{\{\lambda_i, \lambda_{ir}, r \in R_i\}} \quad & U_i(\lambda_i) - \left(\lambda_i \epsilon_i + \sum_{j \in J} \int_0^{\nu_j} (\delta_j + G_{ij}(v)) \, dv\right)\\
\text{s.t.} \quad & \lambda_i = \sum_{r \in R_i} \lambda_{ir},\\
& \nu_j = \sum_{k \in M} \sum_{s \in R_k: j \in s} \lambda_{ks}, \quad j \in J,\\
& \lambda_{ir} \ge 0, \quad r \in R_i,
\end{aligned}
\]

其中 \(\lambda_{ks}, s \in R_k, k \neq i\) 是固定的。该问题是类优化问题中问题 \((C_i)\) 的修改版本。具体而言，该问题的目标函数可写为

\[
U_i(\lambda_i) = \left(\lambda_i \xi_i + \sum_{j \in J} H_{ij}(\boldsymbol{\lambda})\right),
\]

其中 \(H_{ij}(\boldsymbol{\lambda})\)（类-\(i\) 作业在设施 \(j\) 上产生的单位时间成本）现在采用形式，

\[
H_{ij}(\boldsymbol{\lambda}) = \int_0^{\nu_j} (\delta_j + G_j(\nu)) \, d\nu.
\]

该问题的 KKT 条件为：

\[
\begin{aligned}
U_i(\lambda_i) &\le \xi_i + \sum_{j \in J} (\delta_j + G_j(\nu_j)), \quad r \in R_i,\\
U_i(\lambda_i) &= \xi_i + \sum_{j \in J} (\delta_j + G_j(\nu_j)), \quad \text{if } \lambda_{ir} > 0, \quad r \in R_i,\\
\lambda_i &= \sum_{r \in R_i} \lambda_{ir},\\
\nu_j &= \sum_{k \in M} \sum_{s \in R_k: j \in s} \lambda_{ks}, \quad j \in J,\\
\lambda_{ir} &\ge 0, \quad r \in R_i.
\end{aligned}
\]

为了使解为类最优（即各类的纳什均衡），上述条件必须对所有类 \(i \in M\) 同时成立。但这当且仅当个体最优解的均衡条件满足时才成立。

假设假设 1 成立。则对于等价类优化问题，假设 2 成立。由于 \(G_j(\cdot)\) 是递增的且 \(\nu_j\) 是 \(\boldsymbol{\lambda}\) 的线性函数，\(H_{ij}(\boldsymbol{\lambda})\) 对于任何固定值 \((\lambda_{ks}, k \in M, s \in R_k)\) 关于 \((\lambda_{ir}, r \in R_i)\) 是共同凸的。因此，假设 3 对等价类优化问题成立，并由定理 8.2 可知等价类优化问题具有唯一纳什均衡。因此，个体最优问题也具有唯一解。定理 8.1 的证明至此完成。

#### 8.1.3 社会最优到达率

社会最优到达率分配 \(\boldsymbol{\lambda}^* = (\lambda_{ir}^*, i \in M, r \in R_i)\) 被定义为最大化所有类总净收益的分配。因此，可通过求解以下优化问题得到：

\[
\begin{aligned}
\max_{\{\lambda, \lambda_{ir}, i \in M, r \in R_i, \nu_j, j \in J\}} \quad & \sum_{i \in M} U_i(\lambda_i) - \sum_{i \in M} \sum_{r \in R_i} \lambda_{ir} \sum_{j \in J^r} G_{ij}(\nu_j)\\
\text{(P)} \quad \text{s.t.} \quad & \nu_j = \sum_{i \in M} \sum_{r \in R_i: j \in r} \lambda_{ir}, \quad j \in J,\\
& \lambda_i = \sum_{r \in R_i} \lambda_{ir}, \quad i \in M,\\
& \lambda_{ir} \ge 0, \quad i \in M, \quad r \in R_i.
\end{aligned}
\]

社会最优到达率分配 \(\lambda^* = (\lambda_i^*, i \in M)\) 必须满足以下 KKT 条件，这些是问题 (P) 最优解的必要条件：

\[
\begin{aligned}
U'_i(\lambda_i) &\le \sum_{j \in J^r} (G_{ij}(\nu_j) + \delta_j), \quad i \in M, \quad r \in R_i, \quad (8.10)\\
U'_i(\lambda_i) &= \sum_{j \in J^r} (G_{ij}(\nu_j) + \delta_j), \quad \text{if } \lambda_{ir} > 0, \quad i \in M, \quad r \in R_i, \quad (8.11)\\
\nu_j &= \sum_{i \in M} \sum_{r \in R_i: j \in r} \lambda_{ir}, \quad j \in J, \quad (8.12)\\
\lambda_i &= \sum_{r \in R_i} \lambda_{ir}, \quad i \in M, \quad (8.13)\\
\delta_j &= \sum_{k \in M} \sum_{r \in R_k} \lambda_{kr} G'_{kj}(\nu_j), \quad j \in J, \quad (8.14)\\
\lambda_{ir} &\ge 0, \quad i \in M, \quad r \in R_i. \quad (8.15)
\end{aligned}
\]

注意，由 (8.14) 给出的 \(\delta_j\) 是设施 \(j\) 处流量边际增加对设施 \(j, j \in J\) 处所有类现有流量的等待成本产生的外部效应。因此，如预期，社会最优分配的 KKT 必要条件与个体最优解（\(\xi_i = 0, i \in M\)）的均衡条件 (8.2)-(8.6) 一致，前提是各设施 \(j\) 收取的过路费 \(\delta_j\) 等于在社会最优分配 \(\lambda^*\) 处评估的外部效应。

在第 4 章中我们已经看到，即使在单设施模型的特殊情况下，总等待成本函数

\[
\sum_{i \in M} \sum_{r \in R_i} \lambda_{ir} \sum_{j \in J^r} G_{ij}(\nu_j),
\]

通常不是关于 \(\lambda = (\lambda_i, i \in M)\) 的共同凸函数，尽管其组分具有凸性性质。因此，问题 (P) 的目标函数关于 \(\lambda\) 可能不是共同凹的，且一阶 KKT 条件可能不足以保证社会最优分配。

在单设施环境中，我们观察到，不同类之间等待成本的异质性导致了总等待成本函数缺乏共同凸性。然而，当各类在等待成本上同质时，单设施问题的总等待成本函数始终是共同凸的。如我们将看到，这一性质也扩展到多类网络模型。（参见下文第 8.4 节。）

#### 8.1.4 设施最优到达率

现在我们从收益最大化设施运营商的角度考虑系统，这些运营商选择设施的过路费。假设



到达的客户是个体优化者，对设施 \(j \in J\) 选择特定的通行费 \(\delta_j\)，将得到一个到达率向量 \(\lambda = (\lambda_{ir}, i \in M, r \in R_i)\)，该向量满足个体最优分配的均衡条件 (8.2)-(8.6)。我们仅考虑合作设施的情况。

##### 8.1.4.1 合作设施

假设单一运营商（或合作设施运营商集体）选择所有设施的通行费。对于这种情况，多类单设施排队系统（参见第 4 章第 4.2.4 节）的设施最优到达率分析可以简单地扩展到具有固定路由的多类排队网络。

因此，收益最大化的运营商寻求求解以下优化问题的 \(\delta_j, j \in J\) 和 \(\xi_i, i \in M\) 的值：

```
\max_{\{\xi_i, \lambda_{ir}, i \in M, r \in R_i, v_j, j \in J\}} \sum_{i \in M} \lambda_i \xi_i + \sum_{j \in J} v_j \delta_j
\text{s.t.}
\lambda_{ir} (U'_i(\lambda_i) - \xi_i - \sum_{j \in r} (\delta_j + G_{ij}(v_j)) = 0, \quad i \in M, r \in R_i ,
U'_i(\lambda_i) \le \xi_i + \sum_{j \in r} (\delta_j + G_{ij}(v_j)), \quad i \in M, r \in R_i ,
\lambda_i = \sum_{r \in R_i} \lambda_{ir}, \quad i \in M ,
v_j = \sum_{i \in M} \sum_{r \in R_i: j \in r} \lambda_{ir}, \quad j \in J ,
\lambda_{ir} \ge 0, \quad i \in M, r \in R_i .
```

对第一个等式约束的左侧关于 \(r \in R_i\) 和 \(i \in M\) 求和，并将该和（等于零）加到目标函数中并重新排列项，我们得到等价的表述，

```
(P)
\max ...
\text{s.t.}
\lambda_i = \sum_{r \in R_i} \lambda_{ir}, \quad i \in M ,
v_j = \sum_{i \in M} \sum_{r \in R_i: j \in r} \lambda_{ir}, \quad j \in J ,
\lambda_{ir} \ge 0, \quad i \in M, r \in R_i ,
```

其中

```
\xi_i + \sum_{j \in r} \delta_j \ge U'_i(\lambda_i) - \sum_{j \in r} G_{ij}(v_j), \quad i \in M, r \in R_i \quad (8.16)
= U'_i(\lambda_i) - \sum_{j \in r} G_{ij}(v_j) ,
```

如果 \(\lambda_{ir} > 0, i \in M, r \in R_i\) (8.17)

我们将立即给出一组满足这些条件的通行费，\(\xi_i, i \in M, \delta_j, j \in J\)。

与单设施模型（参见第 4 章）一样，问题 (F) 与社会优化问题形式相同，但将 \(U_i(\lambda_i)\) 替换为 \(\lambda_i U'(\lambda_i), i \in M\)。

令 \(\lambda' = (\lambda'_{ir}, i \in M, r \in R_i)\) 表示问题 (F) 的一个解。向量 \(\lambda'\) 满足以下最优性的必要 KKT 条件：

```
\(U'_i(\lambda_i) + \lambda_i U''_i(\lambda_i) \le \sum_{j \in r} \left( G_{ij}(\nu_j) + \sum_{k \in M} \sum_{s \in R_k : j \in s} \lambda_{ks} G'_{ks}(\nu_j) \right) ,\)
\(i \in M, r \in R_i,\) (8.18)
```

```
\(U'_i(\lambda_i) + \lambda_i U''_i(\lambda_i) = \sum_{j \in r} \left( G_{ij}(\nu_j) + \sum_{k \in M} \sum_{s \in R_k : j \in s} \lambda_{ks} G'_{ks}(\nu_j) \right) ,\)
\(\text{if } \lambda_{ir} > 0, i \in M, r \in R_i,\) (8.19)
```

```
\(\nu_j = \sum_{i \in M} \sum_{r \in R_i : j \in r} \lambda_{ir}, j \in J,\) (8.20)
\(\lambda_i = \sum_{r \in R_i} \lambda_{ir}, i \in M,\) (8.21)
\(\lambda_{ir} \ge 0, i \in M, r \in R_i.\) (8.22)
```

可以轻松验证，以下通行费满足条件 (8.16) 和 (8.17)：

```
\(\xi^f_i := -\lambda_i U''_i(\lambda_i), i \in M ;\)
\(\delta_j := \sum_{k \in M} \sum_{s \in R_k : j \in s} \lambda_{ks} G'_{ks}(\nu_j), j \in J .\)
```

请注意，设施通行费与社会最优设施通行费一致，类通行费与设施优化下的单设施多类模型相同（参见第 4 章）。

问题 (F) 的目标函数在 \(\lambda\) 中可能不是凹的，即使在 \(U_i(\lambda)\) 是凹的（有效）假设下也是如此，因为 \(\lambda_i U'_i(\lambda_i)\) 可能不是凹的。因此，在这种情况下，与社会最优问题相反，即使对于所有 \(i \in M\) 的类-\(i\) 单位时间等待成本 \(\sum_{r \in R_i} \lambda_{ir} \sum_{j \in J} G_{ij}(\nu_j)\) 在 \(\lambda\) 中是凹的，目标函数的凹性也可能失效。在这种情况下，KKT 条件可能有多个解。

#### 8.1.5 社会最优与免费个体最优解的比较

在我们对单类排队网络的分析中，我们比较了社会最优和免费个体最优分配（参见第 7 章第 7.4 节）。结果中突出的是布雷斯悖论和无政府状态代价。我们用来说明布雷斯悖论的例子，当然在多类排队网络的背景下也是有效的，因为单类网络是多类网络的特例。

我们现在展示无政府状态代价的结果如何扩展到多类网络。

##### 8.1.5.1 无政府状态代价

假设每个类 \(i \in M\) 的总到达率 \(\lambda_i\) 是固定的。与单类网络的情况一样，我们从固定类到达率 \(\lambda_i, i \in M\) 的社会优化问题作为约束最小化问题的表述开始：

```
\begin{aligned}
\min_{\{\lambda_{ir}, i \in M, r \in R_i, \nu_j, j \in J\}} & \sum_{i \in M} \sum_{r \in R_i} \lambda_{ir} \sum_{j \in J} G_{ij}(\nu_j) \\
\text{s.t.} & \sum_{r \in R_i} \lambda_{ir} = \lambda_i, \quad i \in M, \\
& \nu_j = \sum_{i \in M} \sum_{r \in R_i: j \in r} \lambda_{ir}, \\
& \lambda_{ir} \ge 0, \quad i \in M, \quad r \in R_i.
\end{aligned}
```

现在定义

```
\(\nu_{ij} := \sum_{r \in R_i: j \in r} \lambda_{ir}, \quad i \in M, \quad j \in J. \quad (8.23)\)
```

因此，\(\nu_{ij}\) 是设施 \(j\) 的总类流量。（注意，如果没有路由 \(r \in R_i\) 使用设施 \(j\)，则 \(\nu_{ij} = 0\)。）使用此定义，我们可以将上述最小化问题重写为等价形式：

```
\begin{aligned}
\min_{\{\lambda_{ir}, i \in M, r \in R_i, \nu_{ij}, i \in M, j \in J\}} & \sum_{j \in J} \sum_{i \in M} \nu_{ij} G_{ij}(\nu_j) \\
\text{s.t.} & \sum_{r \in R_i} \lambda_{ir} = \lambda_i, \quad i \in M, \quad (8.24) \\
& \nu_{ij} = \sum_{r \in R_i: j \in r} \lambda_{ir}, \quad (8.25) \\
& \lambda_{ir} \ge 0, \quad i \in M, \quad r \in R_i, \quad (8.26)
\end{aligned}
```

其中 \(\nu_j = \sum_{i \in M} \nu_{ij}, j \in J\)。令 \(\nu := (\nu_{ij}, i \in M, j \in J)\)，并定义可行集 \(\mathcal{N}\) 为所有 \(\nu\) 的集合，使得存在 \(\lambda = (\lambda_{ir}, i \in M, r \in R_i)\)，使得 \(\nu\) 和 \(\lambda\) 满足约束 (8.24)、(8.25) 和 (8.26)。（注意此处与第 7 章第 7.4.5 节中 \(\nu\) 和 \(\lambda\) 定义的区别。）然后，社会优化问题可以用决策变量 \(\nu = (\nu_{ij}, i \in M, j \in J)\) 重写为

```
\(\min_{\{\nu \in \mathcal{N}\}} C(\nu) := \sum_{j \in J} \sum_{i \in M} \nu_{ij} G_{ij}(\nu_j),\)
```

其中 \(\nu_j = \sum_{i \in M} \nu_{ij}, j \in J\)。令 \(\nu^* = (\nu_{ij}^*, i \in M, j \in J)\) 表示该问题的解，即社会最优的类-设施流量率向量。

令 \(\nu^e = (\nu_{ij}^e, i \in M, j \in J)\) 表示与各类在各路由上的流量率的个体最优分配 \(\mathbf{X}^e = (X_{ir}^e, i \in M, r \in R_i)\) 对应的类-设施流量率向量。

**引理 8.3** 个体最优设施流量率向量 \(\nu^e\) 满足变分不等式，

\(\sum_{j \in J} \sum_{i \in M} (\nu_{ij}^e - \nu_{ij}) G_{ij}(\nu_{ij}^e) \le 0,\)

对所有 \(\nu = (\nu_{ij}, i \in M, j \in J) \in \mathcal{N}\) 成立。

**证明** 假设系统以个体最优路由流量率 \(\mathbf{X}^e\) 和相应的类-设施流量率 \(\nu^e\) 运行。那么每个类 \(i\) 的客户以概率选择路由 \(r\)，

\(p_{ir}^* := \lambda_{ir}^e / \lambda_i, i \in M, r \in R_i.\)

纳什均衡性质断言，没有任何单个客户有动机单方面偏离这些概率。这意味着，对于每个类 \(i \in M\)，所有 \(\lambda_{ir}^e > 0\) 的路由 \(r \in R_i\) 都是“最短路由”，即它们实现了单位流量的最小成本，

\(\min_{r \in R_i} \sum_{j \in J} G_{ij}(\nu_{ij}^e),\)

当设施 \(j\) 处类-\(i\) 流量的单位成本固定为 \(G_{ij}(\nu_{ij}^e)\) 时。因此，对于每个类 \(i \in M\)，假设每个设施 \(j\) 处类-\(i\) 流量的单位成本保持等于 \(G_{ij}(\nu_{ij}^e)\)，任何其他路由概率选择 \(\{p_{ir}, r \in R_i\}\)（因此也是流量 \(\{\lambda_{ir}, r \in R_i\}\)）都会导致类 \(i\) 更大的成本，因为它将使用非最短路由。因此，对于所有类-\(i\) 流量分配 \(\{\lambda_{ir}, r \in R_i\}\)，

\(\sum_{r \in R_i} \lambda_{ir} \sum_{j \in J} G_{ij}(\nu_{ij}^e) \ge \sum_{r \in R_i} \lambda_{ir}^e \sum_{j \in J} G_{ij}(\nu_{ij}^e).\)

对所有 \(i \in M\) 求和，我们有

\(\sum_{i \in M} \sum_{r \in R_i} \lambda_{ir} \sum_{j \in J} G_{ij}(\nu_{ij}^e) \ge \sum_{i \in M} \sum_{r \in R_i} \lambda_{ir}^e \sum_{j \in J} G_{ij}(\nu_{ij}^e),\)

或者，等价地，使用 (8.23)，

\(\sum_{j \in J} \sum_{i \in M} (\nu_{ij}^e - \nu_{ij}) G_{ij}(\nu_{ij}^e) \le 0.\)

根据引理 8.3，对于任何 \(\nu \in \mathcal{N}\)，

\(C(\nu^e) = \sum_{j \in J} \sum_{i \in M} \nu_{ij}^e G_{ij}(\nu_{ij}^e)\)



\le \sum_{j \in J} \sum_{i \in M} \nu_{ij} G_{ij}(\nu_j^*) = \sum_{j \in J} \sum_{i \in M} \nu_{ij} G_{ij}(\nu_j) + \sum_{j \in J} \sum_{i \in M} \nu_{ij} (G_{ij}(\nu_j^c) - G_{ij}(\nu_j)) = C(\nu) + \sum_{j \in J} \sum_{i \in M} \nu_{ij} (G_{ij}(\nu_j^c) - G_{ij}(\nu_j)) ,

因而

\( C(\nu^c) - C(\nu) \le \sum_{j \in J} \nu_j (\bar{G}_j(\nu_j^c) - \underline{G}_j(\nu_j)) . \) (8.27)

其中

\( \bar{G}_j(v_j) := \max_{i \in M} G_{ij}(v_j) , \underline{G}_j(v_j) := \min_{i \in M} G_{ij}(v_j) , v_j \ge 0 , j \in J . \)

利用线性等待成本函数的示例，我们现在展示如何使用此不等式来界定 \( C(\nu^c) \) 和 \( C(\nu^*) \) 之间的百分比差异。

### 示例 2 线性等待成本（再讨论）。

假设每个设施中每个类的等待成本与该设施的平均等待时间呈线性关系：

\( G_{ij}(v_j) = h_i \cdot W_j(v_j) , i \in M , j \in J . \)

令 \( \bar{h} := \max_{i \in M} h_i, \underline{h} := \min_{i \in M} h_i \)。则

\( \bar{G}_j(v_j) = \bar{h} \cdot W_j(v_j) , \underline{G}_j(v_j) = \underline{h} \cdot W_j(v_j) , j \in J . \)

此外，对于所有 \( \nu \in \mathcal{N} \)，

\( \underline{h} \sum_{j \in J} \nu_j W_j(v_j) \le C(\nu) \le \bar{h} \sum_{j \in J} \nu_j W_j(v_j) . \)

令 \( \tau := \bar{h}/\underline{h} \)。

### Theorem 8.4

假设存在常数 \( \sigma < \tau^{-1} \le 1 \)，使得

\( \max_{j \in J} \sup_{0 \le v_j \le v_j^c} \frac{\nu_j (W_j(v_j^c) - W_j(v_j))}{v_j^* W_j(v_j^c)} \le \sigma . \) (8.28)

则

\( \frac{C(\nu^c)}{C(\nu^*)} \le \frac{\tau}{1 - \tau \sigma} . \)

**证明** 对于任何 \( \nu \in \mathcal{N} \)，使用 (8.27) 和 (8.28)，我们有

\( C(\nu^c) - C(\nu) \le \sum_{j \in J} \nu_j (\bar{G}_j(\nu_j^c) - \underline{G}_j(\nu_j)) \le \sum_{j \in J} \nu_j (W_j(\nu_j^c) - W_j(\nu_j)) \mathbf{1}\{ \nu_j \le \nu_j^c \} + (\bar{h} - \underline{h}) \sum_{j \in J} \nu_j W_j(\nu_j) \)

\(\le \bar{h}\sigma \sum_{j \in J} \nu_j^* W_j(\nu_j^*) + (\bar{h} - \underline{h}) \sum_{j \in J} \nu_j W_j(\nu_j)\)

\(\le (\bar{h} - \underline{h})\sigma C(\nu^*) + ((\bar{h} - \underline{h})/\underline{h}) C(\nu) ,\)

由此可得

\((1-\tau\sigma)C(\nu^*) \le \tau C(\nu) .\)

由于该不等式对所有 \(\nu \in \mathcal{N}\) 成立，它特别对社会最优向量 \(\nu^*\) 成立。因此

\(\frac{C(\nu^*)}{C(\nu^{**})} \le \frac{\tau}{1-\tau\sigma} .\)

第7章第7.4.5节中讨论的用于推导常数 \(\sigma\) 的技术可在此处用于线性等待成本模型的上下文中。当然，定理8.4中的上界仅在 \(\sigma < \tau^{-1}\) 时适用。如果类等待成本系数 \(h_i, i \in \mathcal{M}\) 非常异质——即，如果 \(\tau\) 显著大于一——那么 \(\sigma\) 必须显著小于一。显然，当类不太同质时，该界最有用。

### 8.2 固定路由：最优解

现在假设对于每个类 \(i\)，该类所有作业都使用一条单一的固定路由。为了符号经济，我们将使用索引 \(i\) 同时表示类及其关联的固定路由。特别是，当设施 \(j\) 位于所有类-\(i\) 作业所使用的路由上时，我们将写 \(j \in i\)。现在，对于每个类 \(i\)，唯一需要做出的决策是选择其到达率 \(\lambda_i\)。

设施 \(j\) 的总流量现在由以下给出

\(\nu_j = \sum_{i:j \in i} \lambda_i, \ j \in J . \quad (8.29)\)

给定各设施的总流量 \(\nu_j\)，每个类-\(i\) 作业产生的总等待成本现在由以下给出

\(\sum_{j \in i} G_{ij}(\nu_j) .\)

因此，类 \(i\) 的 *全价* \(\pi_i\) 为

\(\pi_i = \xi_i + \sum_{j \in i} (\delta_j + G_{ij}(\nu_j)) .\)

由于该模型是前一节引入的一般模型的特例，那里关于个体最优解和类最优解的存在性与唯一性的结果仍然适用。

**备注 3** 该模型的一种替代方法是从第4章的多类模型出发，将单一服务设施替换为设施网络。第4章的大部分分析和许多结果适用于这一更一般的设置。事实上，通过为类 \(i\) 适当定义总等待成本函数 \( G_i(\lambda) \) 和总通行费 \( \hat{\delta}_i \)，我们可以将网络模型视为第4章第4.1节中一般多类单设施模型的特例。

\(\hat{G}_i(\lambda) := \sum_{j \in i} G_{ij}(\nu_j) , \quad (8.30)\)

\(\hat{\delta}_i := \xi_i + \sum_{j \in i} \delta_j , \quad (8.31)\)

其中 \( \Lambda = (\lambda_i, i \in M) \) 且 \( \nu_j = \sum_{i:j \in i} \lambda_i, j \in J \)。那么每个进入的类-\(i\) 作业的全价为

\(\pi_i = \hat{\delta}_i + \hat{G}_i(\Lambda) ,\)

这与第4章第4.1节中定义的一般多类单设施模型的全价采用相同的形式。实际上，我们将网络视为一种“超级”设施。之所以可以这样做，是因为第4章第4.1节的单设施模型允许每个类的等待成本取决于整个到达率向量 \( \lambda \)。

#### 8.2.1 个体最优到达率

令 \( \lambda^* = (\lambda_i^*, i \in M) \) 表示个体最优到达率向量。\(\lambda^*\) 满足的均衡条件为：

\( U'_i(\lambda_i) \le \xi_i + \sum_{j \in i} (\delta_j + G_{ij}(\nu_j)) , \quad (8.32) \)

\( U'_i(\lambda_i) = \xi_i + \sum_{j \in i} (\delta_j + G_{ij}(\nu_j)) , \text{ if } \lambda_i > 0 , \quad (8.33) \)

\( \nu_j = \sum_{i:j \in i} \lambda_i , \quad (8.34) \)

\( \lambda_i \ge 0 , \ i \in M . \quad (8.35) \)

如上文所述，只要定理8.1的假设成立，这些条件就有唯一解，因为固定路由模型是一般模型的特例。

#### 8.2.2 类最优到达率

类 \(i\) 的类经理关注最大化类 \(i\) 作业每单位时间获得的净收益 \(B_i(\lambda)\)，其中

$$B_i(\lambda) = U_i(\lambda_i) - \lambda_i \left( \xi_i + \sum_{j \in i} (\delta_j + G_{ij}(\nu_j)) \right), \quad (8.36)$$

\(i \in M\)，其中 \(\nu_j = \sum_{k:j \in k} \lambda_k, j \in J\)。

为了使分配 \(\lambda = (\lambda_i, i \in M)\) 成为类最优，以下必要的KKT条件必须对所有 \(i \in M\) 同时成立。

$$U'_i(\lambda_i) \le \xi_i + \sum_{j:j \in i} (\delta_j + G_{ij}(\nu_j)) + \lambda_i \sum_{j:j \in i} G'_{ij}(\nu_j) , \quad (8.37)$$

$$U'_i(\lambda_i) = \xi_i + \sum_{j:j \in i} (\delta_j + G_{ij}(\nu_j)) + \lambda_i \sum_{j:j \in i} G'_{ij}(\nu_j) \quad \text{if } \lambda_i > 0 , \quad (8.38)$$

$$\nu_j = \sum_{k:j \in k} \lambda_k , j \in J , \quad (8.39)$$

$$\lambda_i \ge 0 , i \in M . \quad (8.40)$$

在定理8.2的假设下，这些条件有唯一解。

#### 8.2.3 社会最优到达率

考虑一个流量分配 \(\lambda = (\lambda_i, i \in M)\)。类 \(i\) 每单位时间的净收益为

$$B_i(\lambda) = U_i(\lambda_i) - \lambda_i \sum_{j \in i} G_{ij}(\nu_j) . \quad (8.41)$$

对各类的社会最优到达率分配 \(\lambda^* = (\lambda_i^*, i \in M)\) 被定义为最大化所有类总净收益的分配。因此，可以通过求解以下优化问题来找到它：

$$(P) \quad \text{s.t.} \quad \nu_j = \sum_{i:j \in i} \lambda_i , j \in J ,$$

$$\lambda_i \ge 0 , i \in M .$$

社会最优到达率分配 \(\lambda^* = (\lambda_i^*, i \in M)\) 必须满足以下KKT条件，这些条件是问题(P)最优解所必需的：

$$U'_i(\lambda_i) \le \sum_{j:j \in i} (G_{ij}(\nu_j) + \delta_j) , \quad (8.42)$$





\( U_i^I(\lambda_i) = \sum_{j:j \in i} (G_{ij}(\nu_j) + \delta_j) \quad \text{如果 } \lambda_i > 0 \quad (8.43) \\
\nu_j = \sum_{i:j \in i} \lambda_i \quad (8.44) \\
\delta_j = \sum_{k:j \in k} \lambda_k G'_{kj}(\nu_j) \quad (8.45) \\
\lambda_i \ge 0 \quad i \in M \quad (8.46) \)

虽然固定路由模型的结构比一般模型更简单，但 KKT 条件仍可能不足以保证问题 (P) 目标函数的全局最大值。事实上，我们已经表明，总等待成本函数，

\(\sum_{i \in M} \lambda_i \sum_{j:j \in i} G_{ij}(\nu_j) ,\)

通常在 \(\lambda = (\lambda_i, i \in M)\) 中不是共同凸的，尽管其组分具有凸性性质，即使是在等待成本仅取决于设施总流量的单设施模型的特殊情况下也是如此（参见第 4 章第 4.4.3 节）。因此，问题 (P) 的目标函数在 \(\lambda\) 中可能不是共同凹的，一阶 KKT 条件可能不足以保证社会最优分配。

#### 8.2.4 设施最优到达率

现在我们从收入最大化设施运营商的角度考虑系统，他们为 \(j \in J\) 的设施选择通行费 \(\delta_j\)，并为每个进入的 \(i \in M\) 类客户选择通行费 \(\xi_i\)。

我们再次只考虑合作设施的情况。

##### 8.2.4.1 合作设施

与一般模型一样，合作设施的设施优化问题可以通过先求解一个到达率优化问题来解决。该问题现在采用以下形式：

(P')
\(\begin{aligned}
\max_{(\lambda_i, i \in M, \nu_j \in J)} \quad & \sum_{i \in M} \lambda_i U^I(\lambda_i) - \sum_{i \in M} \sum_{j:j \in i} G_{ij}(\nu_j) \\
\text{受限于} \quad & \nu_j = \sum_{i:j \in i} \lambda_i \quad j \in J \\
& \lambda_i \ge 0 \quad i \in M
\end{aligned}\)

令 \(\lambda^I = (\lambda_i^I, i \in M)\) 表示问题 (P') 的一个最优解。向量 \(\lambda^I\) 满足以下最优性的必要 KKT 条件：

\( U_i^I(\lambda_i) + \lambda_i U_i^{I'} \le \sum_{j:j \in i} \left( G_{ij}(\nu_j) + \sum_{k:j \in k} \lambda_k G'_{kj}(\nu_j) \right) ,\)

\( i \in M , \quad r \in R_i ,\)

\( U'_i(\lambda_i) + \lambda_i U''_i(\lambda_i) = \sum_{j: j \in \bar{r}} \left( G_{ij}(\nu_j) + \sum_{k: j \in \bar{k}} \lambda_k G'_{kj}(\nu_j) \right) ,\)

如果 \(\lambda_i > 0\) , \quad i \in M ,

\( \nu_j = \sum_{i: i \in \bar{j}} \lambda_i \quad j \in J ,\)

\( \lambda_i \ge 0 \quad i \in M .\)

设施最优通行费由以下给出

\( \xi_i^f = -\lambda_i^f U''(\lambda_i^f) \quad i \in M ,\)
\( \delta_j^f = \sum_{k: j \in \bar{k}} \lambda_k^f G'_{kj}(\nu_j^f) \quad j \in J .\)

再次，设施通行费与社会最优设施通行费一致，类通行费与单设施多类模型中的相同（参见第 6 章）。再次，KKT 条件可能有多个解，既因为总等待成本函数 \(\lambda_i \sum_{j: j \in \bar{i}} G_{ij}(\nu_j)\) 在 \(\lambda\) 中可能不是共同凸的，也因为 \(\lambda_i U''(\lambda_i)\) 在 \(\lambda_i\) 中可能不是凹的，\(i \in M\)。

### 8.3 固定路由：动态自适应算法

我们现在将注意力转向将动态自适应算法应用于具有固定路由的多类网络。这些算法从第 4 章的多类单设施模型的扩展是直接的。我们只考虑连续时间算法。

#### 8.3.1 连续时间动态算法

假设到达率和通行费随连续时间演变。对于每个 \(i \in M\)，令 \(\lambda_i(t)\) 表示时间 \(t\)（\(t \ge 0\)）时类 \(i\) 的到达率。时间 \(t\) 的到达率向量为 \(\lambda(t) = (\lambda_i(t), i \in M)\)。令 \(\delta_j(t)\) 表示时间 \(t\) 时在设施 \(j\) 收取的通行费，\(j \in J\)。令 \(\xi(t)\) 表示时间 \(t\) 时向每个进入的类-\(i\) 客户收取的通行费，\(i \in M\)。令

\(\nu_j(t) = \sum_{i: j \in \bar{i}} \lambda_i(t) \quad t \ge 0 ,\)

时间 \(t\) 时设施 \(j\) 的总流量。令 \(\omega_i\) 为正常数。考虑微分方程组（\(i \in M\)），

\(\frac{d}{dt} \lambda_i(t) = \omega_i \left( U'_i(\lambda_i(t)) - [\xi_i(t) + \sum_{j: j \in \bar{i}} (G_{ij}(\nu_j(t)) + \delta_j(t))] \right) .\)

通常，如果 \(\lambda_i(t)\) 的当前值为零且微分方程右边为负，则理解为算法将流量保持为零，而不是进一步降低。

定义

\(\delta_i(t) := \xi_i(t) + \sum_{j \in \xi^i} \delta_j(t), t \ge 0, i \in M,\)

使得 \(\delta_i(t)\) 成为时间 \(t\) 时向进入的类-\(i\) 客户收取的总通行费。使用定义 (8.30)，我们有

\(\bar{G}_i(\lambda(t)) = \sum_{j \in \xi^i} G_{ij}(\lambda(t)); i \in M, t \ge 0.\)

也就是说，\(\bar{G}_i(\lambda(t))\) 是类-\(i\) 客户在时间 \(t\) 进入时发生的总等待成本。正如我们将立即看到的，我们可以直接将第 4 章第 4.3.1 节开发的连续时间动态算法的结果应用于具有固定路由的多类网络的这个算法，只需分别将 \(\delta_i(t)\) 和 \(G_i(\lambda(t))\) 替换为 \(\delta_i(t)\) 和 \(\bar{G}_i(\lambda(t))\) 即可。

与单设施情况一样，算法的具体行为取决于我们如何选择通行费——在这里，\(\delta_j(t), j \in J,\) 和 \(\xi_i(t), i \in M.\) 如果 \(\delta_j(t) = \delta_j, j \in J,\) 和 \(\xi_i(t) = \xi, i \in M\)（固定通行费），则算法收敛到与固定通行费 \(\delta_j, j \in J,\) 和 \(\xi, i \in M\) 相关的个体最优到达率向量 \(\mathbf{X}^*.\) 另一方面，如果我们选择等于类最优性、社会最优性或设施最优性的适当（随时间变化）值的通行费，则算法（不出所料）分别收敛到类最优、社会最优或设施最优的到达率向量。这些断言在以下四个节中得到证明。

##### 8.3.1.1 固定通行费算法：个体最优性

考虑由微分方程 (8.51) 控制的动态系统，并假设在设施 \(j\) 处处理的每个任务收取的通行费为固定量 \(\delta_j, j \in J,\) 而每个进入的类 \(i\) 任务收取的通行费为固定量 \(\xi_i, i \in M.\) 微分方程组现在为

\(\frac{d}{dt}\lambda_i(t) = \omega_i \left( U'_i(\lambda_i(t)) - [\xi_i + \sum_{j \in \xi^i} (G_{ij}(\nu_j(t)) + \delta_j)] \right), i \in M, \quad (8.52)\)

其中 \(\nu_j(t) = \sum_{k: j \in \xi^k} \lambda_k(t), j \in J.\)

该系统的一个驻点 \(\lambda\)，其中每个微分方程 (8.51) 的右边等于零（或者如果 \(\lambda_i = 0\)，则小于或等于零），满足 (8.32)-(8.35)，因此当进入的类 \(i\) 客户被收取通行费 \(\delta_i = \xi_i + \sum_{j: j \in \xi^i} \delta_j, i \in M\) 时，它是个体优化客户的纳什均衡。

以下定理是第 4 章定理 4.4 的应用。

定理 8.5 在假设 1 下，动态算法 (8.52) 收敛

##### 8.3.1.2 随时间变化通行费算法：类最优性

令 \(\delta_j, j \in J,\) 和 \(\xi_i, i \in M,\) 为给定的固定通行费。考虑由微分方程 (8.51) 控制的动态系统，并假设每个进入的类-\(i\) 任务收取固定通行费 \(\xi_i\)，而每个在设施 \(j\) 处理的类-\(i\) 任务收取随时间变化的通行费

\(\delta_j(t) = G'_{ij}(\nu_j(t)) + \delta_j, \quad i \in M, j \in J.\)

微分方程组现在为（\(i \in M\)）

\(\frac{d}{dt}\lambda_i(t) = \omega_i \left( U'_i(\lambda_i(t)) - \xi_i - \sum_{j \in J} [G'_{ij}(\nu_j(t)) + \delta_j] \right). \quad (8.53)\)

回顾，根据定理 4.2，在假设 2 和 3 下存在唯一的类最优解，它满足均衡条件 (8.37)-(8.40)。使用 \(\delta_i(t)\) 和 \(\hat{G}_i(\lambda(t))\) 的定义，我们可以应用第 4 章的定理 4.5 得出以下定理：

### 定理 8.6

在假设 2 和 3 下，动态算法 (8.51) 全局收敛到均衡条件 (8.37)-(8.40) 的唯一解，该解表征了类最优到达率向量 \(\lambda^*\)。

##### 8.3.1.3 随时间变化通行费算法：社会最优性

考虑由微分方程 (8.51) 控制的动态系统，并假设现在在设施 \(j\) 处处理的每个任务收取随时间变化的通行费，

\(\delta_j(t) = \sum_{k \in J} \lambda_k(t) G'_{kj}(\nu_j(t)), \quad (8.54)\)

\(j \in J\)，而向每个进入的类 \(i\) 客户收取的通行费 \(\xi_i(t)\) 为零，\(i \in M\)。微分方程组现在为（\(i \in M\)）

\(\frac{d}{dt}\lambda_i(t) = \omega_i \left( U'_i(\lambda_i(t)) - \sum_{j \in J} [G_{ij}(\nu_j(t)) + \sum_{k \in J} \lambda_k(t) G'_{kj}(\nu_j(t))] \right). \quad (8.55)\)

其中 \(\nu_j(t) = \sum_{k \in J} \lambda_k(t)\)。

在这个版本的动态算法中，总类-\(i\) 通行费 \(\hat{\xi}_i(t) = \sum_{j \in J} \xi_{ij}(t)\) 是类-\(i\) 流量的整体外部效应：即 \(\lambda_i\) 边际增加导致所有设施 \(j \in i\) 所有类所有现有流量的总等待成本的边际增加。

在这种情况下，算法的稳定性分析与多类单设施模型中的社会最优性分析平行（参见第 4 章第 4.3.1.3 节）。使用定义 \(\bar{G}_i(\lambda) = \sum_{j \in J} \xi_{ij}(\nu_j)\) 作为总类-\(i\)


等待成本，我们可以写出固定路由多类网络模型中社会最优性的目标函数为

$$
\mathcal{U}(\boldsymbol{\lambda}) = \sum_{i \in M} U_i(\lambda_i) - \sum_{i \in M} \lambda_i \hat{G}_i(\boldsymbol{\lambda}) .
$$

因此，根据第4章第4.3.1.3节的分析，该算法收敛（总效用严格递增）到 \(KKT\) 条件的一个解。我们观察到，一般来说可能存在多个这样的解，每个解都是在收取适当通行费时，个体优化客户的纳什均衡。所趋近的均衡取决于起点。

##### 8.3.1.4 时变通行费算法：设施最优性

考虑由微分方程 (8.51) 控制的动态系统，并假设现在每个在设施 \(j\) 处处理的作业都收取时变通行费，

$$
\delta_j(t) = \sum_{k: j \in k} \lambda_k(t) G'_{k_j}(v_j(t)) , \quad (8.56)
$$

\(j \in J\)，其中 \(v_j(t) = \sum_{k: j \in k} \lambda_k(t)\)。此外，每个进入系统的类-\(i\) 作业都收取时变通行费，

$$
\xi_i(t) = -\lambda_i(t) U''(\lambda_i(t)) , \quad i \in M . \quad (8.57)
$$

该系统的微分方程现在为（\(i \in M\)）

$$
\frac{d}{dt} \lambda_i(t) = \omega_i [ U'_i(\lambda_i(t)) - \lambda_i(t) U''_i(\lambda_i(t)) - \sum_{j: i \in j} [ G_{ij}(v_j(t)) + \sum_{k: j \in k} \lambda_k(t) G'_{k_j}(v_j(t)) ] ] . \quad (8.58)
$$

在该系统的正驻点处，我们有

$$
U'_i(\lambda_i) + \lambda_i U''(\lambda_i) - \sum_{j: i \in j} ( G_{ij}(v_j) + \sum_{k: j \in k} \lambda_k G'_{k_j}(v_j) ) = 0 , \quad (8.59)
$$

这些是 \(\boldsymbol{\lambda} = (\lambda_i, i \in M)\) 为设施最优的必要 \(KKT\) 条件。通过类似于第4章中用于单设施多类问题的论证（利用设施优化问题与具有修改效用函数 \(\bar{U}_i(\lambda_i) := \lambda_i U'_i(\lambda_i)\) 的社会优化问题之间的等价性），可以证明由微分方程 (8.58) 定义的动态算法收敛（总效用严格递增）到设施最优分配的 \(KKT\) 条件的一个解。但是，由于修改后的效用函数 \(\bar{U}(\boldsymbol{\lambda})\) 不一定是凹的（如我们所观察到的），算法收敛到的 (3.39) 的解不一定对设施优化问题是 _全局_ 最优的，即使等待成本函数在 \(\boldsymbol{\lambda}\) 中是凹的（如我们已经观察到的，这未必是事实）。

### 8.4 固定路由：同质等待成本

在本节中，我们考虑每个类别都有固定路由的模型，特例为同质等待成本。我们专注于个体优化和社会优化。

假设在设施 \(j\) 处产生的作业平均等待成本为 \(G_j(\nu_j)\)，与类别无关，对所有 \(j \in J\) 成立。对于给定的设施通行费 \(\delta_j, j \in J\) 和类别通行费 \(\epsilon_i, i \in M\)，个体最优分配的均衡条件为

$$
U'_i(\lambda_i) \le \epsilon_i + \sum_{j: j \in \epsilon_i} (\delta_j + G_j(\nu_j)), \quad i \in M,
$$
$$
U'_i(\lambda_i) = \epsilon_i + \sum_{j: j \in \epsilon_i} (\delta_j + G_j(\nu_j)), \quad \text{if } \lambda_i > 0, \quad i \in M,
$$
$$
\nu_j = \sum_{i: j \in \epsilon_i} \lambda_i, \quad j \in J,
$$
$$
\lambda_i \ge 0, \quad i \in M.
$$

社会优化问题的目标函数变为

$$
\mathcal{U}(\lambda) = \sum_{i \in M} U_i(\lambda_i) - \sum_{i \in M} \lambda_i \sum_{j \in \epsilon_i} G_j(\nu_j)
$$
$$
= \sum_{i \in M} U_i(\lambda_i) - \sum_{j \in J} \left( \sum_{i: j \in \epsilon_i} \lambda_i \right) G_j(\nu_j)
$$
$$
= \sum_{i \in M} U_i(\lambda_i) - \sum_{j \in J} \nu_j G_j(\nu_j),
$$

其中

$$
\nu_j = \sum_{i: j \in \epsilon_i} \lambda_i, \quad j \in J.
$$

现在我们做如下假设。

**Assumption 4** 对所有 \( j \in J \)，函数 \( H_j(\nu_j) := \nu_j G_j(\nu_j) \) 在 \( \nu_j \ge 0 \) 上是凸的。

由于 \( \nu_j \) 是 \( \lambda \) 的线性函数，根据此假设，总等待成本函数

$$
\tilde{G}_i(\lambda) = \sum_{j \in J} \nu_j G_j(\nu_j),
$$

在 \( \lambda \) 上是共同凸的，因此 \(\mathcal{U}(\lambda)\) 在 \( \lambda \) 上是共同凹的。

请注意，Assumption 4 在许多排队模型中都满足。例如，当每个设施的等待成本是线性的（\( h_j = \) 设施 \( j \) 每单位时间每个作业的等待成本）且设施 \( j \) 建模为服务率为 \(\mu_j\)、在稳态下运行的 FIFO M/M/1 队列时，我们有

$$
G_j(\nu_j) = \frac{1}{\mu_j - \nu_j}, 0 \le \nu_j < \mu_j ,
$$

当 \(\nu_j \ge \mu_j\) 时 \(G_j(\nu_j) = \infty\)。在这种情况下，\(G_j(\cdot)\) 是凸的，因此 \(H_j(\cdot)\) 是凸的。

因此，当每个设施的等待成本在各类别中是同质的时，社会优化的目标函数是共同凹的，因此具有一个唯一的全局最大值，它是 KKT 条件的唯一解

$$
U'_i(\lambda_i) \le \sum_{j:j \in i} (G_j(\nu_j) + \delta_j)
$$
$$
U'_i(\lambda_i) = \sum_{j:j \in i} (G_j(\nu_j) + \delta_j) , \text{if } \lambda_i > 0 ,
$$

其中 \(j \in J\)

$$
\nu_j = \sum_{i:j \in i} \lambda_i ,
$$
$$
\delta_j = \sum_{k:j \in k} \lambda_k G'_j(\nu_j) .
$$

#### 8.4.1 连续时间动态算法

社会优化的微分方程现在采用形式（\(i \in M\)）：

$$
\frac{d}{dt}\lambda_i(t) = \omega_i \left( U'_i(\lambda_i(t)) - \sum_{j:j \in i} [G_j(\nu_j(t)) + \sum_{k:j \in k} \lambda_k(t) G'_j(\nu_j(t))] \right) , (8.60)
$$

其中 \(\nu_j(t) = \sum_{k:j \in k} \lambda_k(t)\)。

由于社会优化的目标函数现在在 \(\lambda\) 上是凹的，KKT 条件有一个唯一解，它是唯一的全局最大值。因此，该算法收敛（总效用严格递增）到这个唯一解。

### 8.5 可变路由：同质等待成本

在本节中，我们考虑每个类别都有路由选择的模型，特例为同质等待成本。同样，我们专注于个体优化和社会优化。

假设在设施 \(j\) 处产生的作业平均等待成本为 \(G_j(\nu_j)\)，与类别无关，对所有 \(j \in J\) 成立。对于给定的设施通行费 \(\delta_j, j \in J\) 和类别通行费 \(\xi_i, i \in M\)，个体最优分配的均衡条件为：

$$
U'_i(\lambda_i) \le \xi_i + \sum_{j \in J^{i,r}} [\delta_j + G_j(\nu_j)], i \in M, r \in R_i, \quad (8.61)
$$
$$
U'_i(\lambda_i) = \xi_i + \sum_{j \in J^{i,r}} [\delta_j + G_j(\nu_j)], \text{if } \lambda_{ir} > 0, i \in M, r \in R_i, \quad (8.62)
$$
$$
\nu_j = \sum_{i \in M} \sum_{r \in R_i: j \in r} \lambda_{ir}, j \in J, \quad (8.63)
$$
$$
\lambda_i = \sum_{r \in R_i} \lambda_{ir}, i \in M, \quad (8.64)
$$
$$
\lambda_{ir} \ge 0, i \in M, r \in R_i. \quad (8.65)
$$

社会优化问题的目标函数变为

$$
\mathcal{U}(\boldsymbol{\lambda}) = \sum_{i \in M} U_i(\lambda_i) - \sum_{i \in M} \sum_{r \in R_i} \sum_{j \in r} \lambda_{ir} G_j(\nu_j)
$$
$$
= \sum_{i \in M} U_i(\lambda_i) - \sum_{j \in J} (\sum_{i \in M} \sum_{r \in R_i: j \in r} \lambda_{ir}) G_j(\nu_j)
$$
$$
= \sum_{i \in M} U_i(\lambda_i) - \sum_{j \in J} \nu_j G_j(\nu_j).
$$

因此，社会优化问题可以写成：

$$
\max_{\{\boldsymbol{\lambda}, \lambda_{ir} \in R_i, \nu_j, j \in J\}} \mathcal{U}(\boldsymbol{\lambda}) = \sum_{i \in M} U_i(\lambda_i) - \sum_{j \in J} \nu_j G_j(\nu_j)
$$

s.t. \(\nu_j = \sum_{i \in M} \sum_{r \in R_i: j \in r} \lambda_{ir}, j \in J,\)

\(\lambda_i = \sum_{r \in R_i} \lambda_{ir}, i \in M,\)

\(\lambda_{ir} \ge 0, i \in M, r \in R_i.\)

与单类网络的情况一样，让我们做如下假设。

**Assumption 5** 对所有 \( j \in J \)，函数 \( H_j(\nu_j) := \nu_j G_j(\nu_j) \) 在 \( \nu_j \ge 0 \) 上是凸的。

由于 \( \nu_j \) 是 \( \boldsymbol{\lambda} = (\lambda_{ir}, i \in M, r \in R_i) \) 的线性函数，根据此假设，单位总等待成本 \( \sum_{j \in J} \nu_j G_j(\nu_j) \) 在 \( \boldsymbol{\lambda} \) 上是共同凸的，因此 \( \mathcal{U}(\boldsymbol{\lambda}) \) 在 \( \boldsymbol{\lambda} \) 上是共同凹的。

请回顾，Assumption 5 在许多排队模型中都满足。例如，当每个设施的等待成本是线性的（\( h = \) 系统中每单位时间每个作业的等待成本）且设施 \( j \) 建模为服务率为 \(\mu_j\)、在稳态下运行的 FIFO \( M/M/1 \) 队列时，我们有

$$
G_j(\nu_j) = \frac{h}{\mu_j - \nu_j}, 0 \le \nu_j < \mu_j,
$$


当 \(G_j(\nu_j) = \infty\) 对于 \(\nu_j \ge \mu_j\)。在此情况下 \(G_j(\cdot)\) 是凸且非递减的，因此 \(H_j(\cdot)\) 是凸的。因此，当每个设施的等待成本在各类别中是同质的时，社会优化的目标函数是联合凹的，因此具有唯一的全局最大值，这是KKT条件的唯一解

```
\(U'_r(\lambda_r) \le \sum_{j:j \in r} (G_j(\nu_j) + \delta_j), i \in M, r \in R_i, \quad (8.66)\)
\(U'_i(\lambda_i) = \sum_{j:j \in r} (G_j(\nu_j) + \delta_j), \text{ if } \lambda_i > 0, i \in M, r \in R_i, \quad (8.67)\)
\(\nu_j = \sum_{i \in M} \sum_{r: R_i, j \in r} \lambda_{ir}, j \in J, \quad (8.68)\)
\(\lambda_i = \sum_{r \in R_i} \lambda_{ir}, i \in M, \quad (8.69)\)
\(\delta_j = \nu_j G'_j(\nu_j), j \in S, \quad (8.70)\)
\(\lambda_{ir} \ge 0, i \in M, r \in R_i. \quad (8.71)\)
```

#### 8.5.1 无政府状态代价

我们现在展示关于多类网络无政府状态代价的结果（参见第8.1.5.1节）在等待成本同质的特殊情况下如何简化。事实上，正如我们将看到的，第7章中关于单类网络的结果直接扩展到具有同质等待成本的多类网络。

与单类网络的情况一样，我们从固定类别到达率 \(\lambda_i, i \in M\) 的社会优化问题作为约束最小化问题的制定开始：

```
\(\min_{(\lambda_r, r \in R_i, i \in M, \nu_j, j \in J)} \sum_{j \in J} \nu_j G_j(\nu_j)\)
s.t. \(\sum_{r \in R_i} \lambda_{ir} = \lambda_i, i \in M, \quad (8.72)\)
\(\nu_j = \sum_{i \in M} \sum_{r: R_i, j \in r} \lambda_{ir}, j \in J, \quad (8.73)\)
\(\lambda_{ir} \ge 0, i \in M, r \in R_i. \quad (8.74)\)
```

令 \(\nu := (\nu_j, j \in J)\)，并定义可行集 \(\mathcal{N}\) 为所有 \(\nu\) 的集合，对于这些 \(\nu\) 存在一个 \(\lambda = (\lambda_{ir}, i \in M, r \in R_i)\)，使得 \(\nu\) 和 \(\lambda\) 满足约束条件 (8.72)、(8.73) 和 (8.74)。然后，社会优化问题可以用决策变量 \(\nu = (\nu_j, j \in J)\) 重新写成如下形式：

```
\(\min_{\{\nu \in \mathcal{N}\}} C(\nu) := \sum_{j \in J} \nu_j G_j(\nu_j).\)
```

### 8.6 尾注

我们现在将社会优化问题以与单类网络相同的格式表达（参见第7章第7.4.5节）。令 \(\nu^* = (\nu_j^*, j \in J)\) 表示社会最优设施流量向量。

现在，令 \(\nu^* = (\nu_j^*, j \in J)\) 表示对应于各类别在各路径上的流量的个体最优分配 \(\mathbf{X}^* = (X_{r,j}^*, i \in M, r \in R_i)\) 的设施流量向量。用于证明一般多类模型中引理8.3的相同论证，在此特殊情况下导出以下引理：

**引理 8.7.** 个体最优设施流量向量 \(\nu^*\) 满足变分不等式

\(\sum_{j \in J} (\nu_j^* - \nu_j) G_j(\nu_j^*) \le 0 ,\)

对于所有 \(\nu = (\nu_j, j \in J) \in \mathcal{N}\)。

请注意，此变分不等式比一般多类模型中的不等式更简单。事实上，它与第7章中为单类网络推导的变分不等式形式上相同，尽管（如上所述）此处 \(\mathcal{N}\) 的定义不同。

从这一点开始，我们可以使用与第7章中完全相同的论证来建立以下定理：

**定理 8.8.** 假设存在一个常数 \(\sigma < 1\)，使得

\(\max_{j \in J} \sup_{0 \le \nu_j \le \nu_j^*} \frac{\nu_j (G_j(\nu_j^*) - G_j(\nu_j))}{\nu_j^* G_j(\nu_j^*)} \le \sigma . \quad (8.75)\)

那么 \(C(\nu) \le (1 - \sigma)^{-1} C(\nu^*)\)。

第7章第7.4.5节中讨论的用于推导常数 \(\sigma\) 的技术也可以在此环境中使用。

### 第 8.4.1 节

在一系列论文中，[105]、[109]、[106]、[106]、[107]、[108]，Kelly 等人提出了这种动态算法的一个变体，作为通信网络中交通控制自适应定价算法的模型。在他们的模型中，设施是通信网络中节点之间的链路，这些节点充当交换机、路由器。成本函数 \(G_j(\nu_j)\) 可能代表显式等待成本（如我们的模型中），或者它可能执行惩罚函数的角色，旨在“塑形”交通，使链路不会过载。

## 附录 A

### A.1 强守恒定律

在本节中，我们对强守恒定律理论进行了简要概述，该理论为调度问题可实现区域的表征提供了基础。（有关更多详细信息，请参见 [21]。）

强守恒定律理论的抽象环境是一个由 \( m \) 个活动和一组可接受的调度规则 \(\Phi\) 组成的系统。调度规则指定在每个时间点进行哪项活动，这种选择可能取决于系统的当前状态和历史（但不包括未来行为）。在排队系统的应用中，活动通常对应于服务特定类别的客户。可接受调度规则的定义可能涉及在某些时间点对活动选择的一些限制。例如，在排队应用中，我们可能被允许或不允许中断一项服务直到其完成（抢占或非抢占）。在每个时间点，一项活动可能处于开启或关闭状态，我们假设此信息是状态描述的一部分。

在可接受的调度规则中，我们特别感兴趣的是 *严格优先级规则*，这些规则对某些活动给予比其他活动更严格的优先权。更具体地说，对于 \( M = \{1, 2, \dots, m\} \) 的每个排列 \( \psi \)，都有一个严格优先级规则 \( \phi(\psi) \)，它在每个时间点选择当前处于开启状态的所有活动中索引 \(\psi(i)\) 最小的活动 \( i \)。换句话说，\(\psi(i) = 1\) 的类别 \( i \) 优先于所有其他类别，其次是 \(\psi(j) = 2\) 的类别 \( j \)，依此类推。

与每个可接受的调度规则 \(\phi \in \Phi\) 相关联，每项活动 \( j \) 都有一个 *绩效指标* \( x_j^\phi \)。在我们的应用中，\( x_j^\phi \) 通常与系统或队列中类别-\( i \) 客户的平均等待时间成正比。与可接受的调度规则 \(\phi \in \Phi\) 相关联的绩效向量 \(\mathbf{x}^\phi = (x_1^\phi, \dots, x_m^\phi)\) 满足 *强守恒定律*，如果存在与每个活动子集 \( S \subset M = \{1, 2, \dots, m\} \) 相关联的常数 \(\alpha_S\)，使得

\(\sum_{j \in M} x_j^\phi = \alpha_M \text{ for all } \phi \in \Phi ,\)

并且对于所有 \( S \subset M \)，

\(\sum_{j \in S} x_j^\phi \ge \alpha_S \text{ for all } \phi \in \Phi ,\)

```
\sum_{j \in S} x_j^{\phi(\psi)} = \alpha_S \text{ for all } \psi \text{ such that } \{\psi_1, \psi_2, ..., \psi_{|S|}\} = S . \quad \text{(A.3)}
```

换句话说，可接受调度策略的绩效向量被认为满足强守恒定律，如果所有类别上的总绩效在所有可接受调度策略下保持不变，并且任何子集 \(S \subset M\) 中的类别的总绩效由任何给这些作业优先于 \(S^c\) 中类别作业的严格优先级规则最小化。（我们称这样的规则为 \(S\)-规则。）

可实现区域用 \(\mathcal{R}\) 表示，定义如下：

```
\mathcal{R} = \{ \boldsymbol{x} = (x_1, ..., x_m) : \sum_{j \in M} x_j = \alpha_M ; \sum_{j \in S} x_j \ge \alpha_S , \text{ for all } S \subset M \} . \quad \text{(A.4)}
```

请注意，\(\mathcal{R}\) 是 \(m\) 维欧几里得空间中的凸多胞体，由有限个线性不等式定义。

因此，我们看到当守恒定律适用时，来自可接受调度规则 \(\phi\) 的绩效向量 \(\boldsymbol{x}^\phi\) 属于可实现区域 \(\mathcal{R}\)。此外，可以证明，与 \(\{1, 2, ..., m\}\) 的排列 \(\psi\) 对应的严格优先级规则 \(\phi(\psi)\) 的绩效向量构成了 \(\mathcal{R}\) 的极点。

当满足强守恒定律时，以下定理适用。

**定理 A.1** 给定一组满足强守恒定律的绩效向量 \(\{x^\phi : \phi \in \Phi\}\)，形式为

```
\min \left\{ \sum_{j=1}^N c_j x_j^\phi , \phi \in \Phi \right\} \quad \text{(A.5)}
```

的问题的最优解，由将作业类别按成本系数递减顺序分配优先级的严格优先级规则实现。也就是说，严格优先级规则 \(\phi(\psi)\)，其中

```
c_{\psi_1} \ge c_{\psi_2} \ge \dots \ge c_{\psi_N} , \quad \text{(A.6)}
```

在所有 \(\phi \in \Phi\) 中是最优的。

有关证明，请参见，例如，[21]。

### A.2 工作保持调度系统

现在我们开始将此理论应用于排队系统。我们从 \(G/G/1\) 排队开始，即具有一般（不一定是独立同分布）到达间隔时间和服务时间的单服务器系统。

**定义** 工作保持调度系统（WCSS）包括

- (i) 一个双变量随机序列，\(\Theta = \{(\boldsymbol{A}^{(n)}, \boldsymbol{S}^{(n)}), n = 1, 2, ...\}\)，带有给定的概率测度 \(P\)，其中 \(\boldsymbol{A}^{(n)}\) 和 \(\boldsymbol{S}^{(n)}\) 分别是作业 \(n, n \ge 1\) 的到达时刻和工作量要求（\(\boldsymbol{A}^{(0)} = 0\)）；
- (ii) 一台单服务器，一次处理一个客户（以单位速率工作）；




![](img/704c4163085b3594b6cf3b05535f948a_357_0.png)

图 A.1 V(t) 图：系统内工作量

- (iii) 一组 *非预知的* 和 *非空闲的* 调度规则，\(\Phi = \{\phi\}\)。
若调度规则在时间 \(t\) 关于处理哪个作业的决策仅取决于 \(\{(A^{(n)}, S^{(n)}), n = 1, 2, \dots, A(t)\}\)，其中
\(A(t) = \max\{n : A^{(n)} \le t\}\)，以及可能取决于时间 \(t\) 之前的决策，则该规则是 *非预知的*。
若系统中至少有一个作业时服务器始终忙碌，则该规则是 *非空闲的*。

\(\phi \in \Phi\) 中的调度规则可以是抢占式或非抢占式的，其本质属性是支配 \(\Theta\) 的概率度量 \(P\) 对所有调度规则 \(\phi \in \Phi\) 必须相同。也就是说，到达时刻和每个作业所需的工作量必须与调度规则独立。（注意，若某特定调度规则 \(\phi \in \Phi\) 是抢占式的，则为了满足此要求，它必须是抢占恢复式的。）

时间 \(t \ge 0\) 时系统内的工作量，记为 \(V(t)\)，定义为时间 \(t\) 时系统中所有顾客的剩余工作量要求（服务时间）之和。图 A.1 说明了 \(\Theta = \{(A^{(n)}, S^{(n)}), n = 1, 2, \dots\}\) 的某一特定实现下 \(V(t)\) 随时间的演变。在每个到达点 \(A^{(n)}\)，\(V(t)\) 的图形会发生幅度为 \(S^{(n)}\) 的向上跳跃。在这些跳跃之间，只要 \(V(t) > 0\)，\(V(t)\) 的图形就以单位速率下降，因为服务器以单位速率执行工作。因此，支配 \(V(t)\) 演变的概率度量完全由支配 \(\Theta\) 的概率度量 \(P\) 决定，而后者又不依赖于调度规则。因此，\(\{V(t), t \ge 0\}\) 相对于调度规则 \(\phi \in \Phi\) 是不变的，无论是从样本路径演变还是概率意义上。由此可知，极限平均值，

$$\lim_{t \to \infty} t^{-1} \int_0^t V(s) ds ,$$

（当其存在时）也是不变的。当 \(\{V(t), t \ge 0\}\) 是遍历的，即当

$$\lim_{t \to \infty} t^{-1} \int_0^t V(s) ds = E[V] , \text{w.p.1} ,$$

对于适当选择的随机变量 \(V\) 时，则可知期望 \(E[V]\) 也是不变的。例如，当研究中的 WCSS 是一个 \(GI/GI/1\) 排队系统（见下一节）时，所讨论的不变期望即为系统内稳态期望工作量。

顾客（连同其关联的工作）在系统中会经历各种状态。当顾客进入系统时，它进入 *主队列*，并一直停留在那里，直到第一次进入 *服务*。如果允许抢占，则顾客也可能在 *次队列* 中花费时间，次队列由当前不在服务中但已接受过部分服务并至少被抢占一次的顾客组成。（当不允许抢占时，次队列始终为空：\(Y(t) = 0\)，对所有 \(t \ge 0\) 均成立。在此情况下，我们将主队列简称为 *队列*。）

系统内的工作量可以类似地分类。我们可以写

$$V(t) = U(t) + Y(t) + Z(t) , t \ge 0 ,$$

其中 \(U(t)\) 是 *主队列* 中的工作量（所有尚未接受任何服务的等待顾客的工作量要求之和），\(Y(t)\) 是 *次队列中的工作量*（所有已接受过部分服务的等待顾客的剩余工作量要求之和），\(Z(t)\) 是时间 \(t \ge 0\) 时 *服务中的工作量*（正在服务的顾客的剩余工作量）。

此外，当 \(\{U(t), t \ge 0\}, \{Y(t), t \ge 0\}, \text{和 } \{Z(t), t \ge 0\}\) 都是遍历的，即

$$\lim_{t \to \infty} t^{-1} \int_0^t U(s) ds = E[U] , \text{w.p.1} , \\ \lim_{t \to \infty} t^{-1} \int_0^t Y(s) ds = E[Y] , \text{w.p.1} , \\ \lim_{t \to \infty} t^{-1} \int_0^t Z(s) ds = E[Z] , \text{w.p.1} ,$$

则有

$$E[V] = E[U] + E[Y] + E[Z] . \quad (A.7)$$

#### A.2.1 示例：GI/GI/1 排队系统

考虑一个 WCSS，其中到达间隔时间 \(\{A^{(n)} - A^{(n-1)}, n \ge 1\}\) 和工作量要求 \(\{S^{(n)}, n \ge 1\}\) 是相互独立的独立同分布随机变量序列（即 GI/GI/1 排队系统）。设 \(A\) 和 \(S\) 分别具有 \(A^{(n)} - A^{(n-1)}, n \ge 1\) 和 \(S^{(n)}, n \ge 1\) 的共同分布。设 \(\lambda := (E[A])^{-1}\)（到达率），\(\mu := (E[S])^{-1}\)，以及 \(\rho := \lambda/\mu\)。

根据标准样本路径论证和大数强律（参见，例如，El-Taha 和 Stidham [60] 第 6 章），\(\{Z(t), t \ge 0\}\) 是遍历的，并且（w.p.1）

$$\lim_{t \to \infty} t^{-1} \int_0^t Z(s)ds = E[Z] = \lambda E[S]^2 / 2, \text{ w.p.1}, \quad (A.8)$$

这相对于调度规则 \(\phi \in \Phi\) 是不变的。

**定义** 若调度规则 \(\phi\) 关于处理下一个作业的决策不使用任何来自之前忙周期的信息，并且与在当前忙周期中给定相同的之前到达时刻、工作量要求和决策信息时，在第一个忙周期中所做的决策一致，则该调度规则是 *再生的*。

再生调度规则的示例包括严格优先级排队规程，以及先进先出（*FIFO*）、后进先出（*LIFO*）和随机服务顺序（*SIRO*）排队规程。

假设 \(\rho = \lambda E[S] < 1\)。考虑任意再生调度规则 \(\phi \in \Phi\)。随机过程 \(\{U(t)\}\)、\(\{Y(t)\}\) 和 \(\{V(t)\}\) 相对于连续忙期的开始是再生的，且忙周期长度和忙周期内服务的顾客数量均具有有限均值。设 \(U\)、\(Y\) 和 \(V\) 分别具有 \(U(t)\)、\(Y(t)\) 和 \(V(t)\) 的稳态分布。我们有以下定理。

**定理 A.2.** 考虑一个调度规则 \(\phi \in \Phi\) 为再生的 GI/GI/1 WCSS。假设 \(\rho = \lambda E[S] < 1\)。则 \(\{U(t), t \ge 0\}\)、\(\{Y(t), t \ge 0\}\) 和 \(\{V(t), t \ge 0\}\) 均为遍历的，且

$$E[V] = E[U + Y] + \lambda E[S]^2 / 2. \quad (A.9)$$

\(E[V]\) 和 \(E[U + Y]\) 均相对于调度规则 \(\phi \in \Phi\) 是不变的。

**证明** \(E[V]\) 的不变性源于我们拥有一个 WCSS。方程 (A.9) 和 \(E[U + Y]\) 的不变性随后由 (A.7) 和 (A.8) 得出。

由于先进先出排队规程是再生调度规则的一个示例，我们可以为了评估公式 (A.9) 中的不变期望而假设 *FIFO* 规程。假设调度规则是 *FIFO*，并让 \(D^{(n)}\) 表示顾客 \(n, n \ge 1\) 在队列中的延迟（等待时间）。假设 \(\rho < 1\)。则随机过程 \(\{D^{(n)}\}\) 是再生的。设 \(D\) 表示 \(D^{(n)}\) 的稳态版本。由于调度规则是 FIFO，\(D^{(n)}\) 和 \(S^{(n)}\) 是独立的。根据样本路径论证（参见，例如，El-Taha 和 Stidham [60] 第 6 章），可得

\( E[V] = \lambda (E[S]E[D] + E[S^2]/2) = \rho E[D] + \lambda E[S^2]/2 . \) (A.10)

注意，在公式 (A.10) 中，\( E[D] \) 是专门与 FIFO 规程相关的期望延迟。虽然 \( E[V] \)、\( E[S] \) 和 \( E[S^2] \) 在所有再生规则 \(\phi \in \Phi\) 中是不变的，但一般来说 \( E[D] \) 不是不变的。

要使用此公式计算不变量 \( E[V] \)，我们首先必须能够在 FIFO 排队规程下计算期望稳态延迟 \( E[D] \)。当到达过程是泊松过程时，我们可以做到这一点，如下所示。

##### A.2.1.1 M/GI/1 排队系统

回顾在 FIFO 情况下，系统内的工作量 \(V(t)\) 也是时间 \(t\) 的虚拟延迟（队列中的等待时间）。在额外假设到达来自参数为 \(\lambda\) 的泊松过程的情况下，根据 \(PASTA\)（参见 [60] 第 6 章），虚拟实际延迟具有相同的分布，因此 \(E[V] = E[D]\)，这意味着（使用 (A.10)）

\( E[D] = \rho E[D] + \lambda E[S^2]/2 . \)

因此，对于 FIFO 排队规程，

\( E[V] = E[D] = \frac{\lambda E[S^2]}{2(1 - \rho)} . \) (A.11)

（这是 Pollaczek-Khintchine 公式。）因此，我们有定理 A.2 的以下推论。

**推论 A.3** 考虑一个调度规则 \(\phi \in \Phi\) 为再生的 M/GI/1 WCSS。假设 \(\rho = \lambda E[S] < 1\)。则

\( E[V] = \left( \frac{1}{1 - \rho} \right) \frac{\lambda E[S^2]}{2} , \) (A.12)

\( E[U + Y] = \left( \frac{\rho}{1 - \rho} \right) \frac{\lambda E[S^2]}{2} , \) (A.13)

对所有 \(\phi \in \Phi\) 均成立。

注意，尽管 FIFO 规程是非抢占式的，但此结果适用于所有调度规则 \(\phi \in \Phi\)，包括非抢占式、抢占恢复式或两者结合的规则。

回到 GI/GI/1 WCSS 的一般情况，我们现在引入服务时间独立调度规则的概念。

**定义** 若调度规则 \(\phi\) 关于处理下一个作业的决策不使用系统中作业的工作量要求的任何信息，则该调度规则是服务时间独立（STI）的。





服务时间独立调度规则的例子包括先进先出（FIFO）、后进先出（LIFO）和随机服务顺序（SIRO）队列规则。

考虑任意再生且服务时间独立的规则 \(\phi \in \Phi\)。令 \(D^{(n)}\) 表示延迟（主队列中的等待时间），\(n \ge 1\)。假设 \(\rho = \lambda E[S] < 1\)。则随机过程 \(\{D^{(n)}\}\)、\(\{U(t)\}\)、\(\{Y(t)\}\) 和 \(\{V(t)\}\) 相对于连续忙周期的开始是再生的，且忙周期的长度和忙周期内服务的客户数均具有有限均值。令 \(D\)、\(U\)、\(Y\) 和 \(V\) 分别具有 \(D^{(n)}\)、\(U(t)\)、\(Y(t)\) 和 \(V(t)\) 的稳态分布。下面的定理推广了先前针对 FIFO 队列规则给出的结果（参见方程 (A.10) 的证明）。

**Theorem A.4** Consider a GI/GI/1 WCSS in which the scheduling rules \(\phi \in \Phi\) are regenerative and STI. Suppose \(\rho = \lambda E[S] < 1\). Then

\[
E[U] = \lambda E[S]E[D] = \rho E[D], \tag{A.14}
\]

and therefore

\[
E[V] = \rho E[D] + E[Y] + \lambda E[S^2]/2, \tag{A.15}
\]

for all \(\phi \in \Phi\). The quantities \(E[V]\) and \(\rho E[D] + E[Y]\) are invariant over all \(\phi \in \Phi\).

**Proof** Since the scheduling rules \(\phi \in \Phi\) are STI, \(D^{(n)}\) and \(S^{(n)}\) are independent for all \(n \ge 0\), for all \(\phi \in \Phi\), it follows by a sample-path argument (cf., e.g., Chapter 6 of El-Taha and Stidham [60]) that (A.14) and (A.15) hold for all \(\phi \in \Phi\). The invariance of \(E[V]\) has already been established in the more general setting of a WCSS. The invariance of \(\rho E[D] + E[Y]\) follows from (A.15) and the invariance of \(E[V]\) and \(\lambda E[S^2]/2\).

Note that \(E[D]\) and \(E[Y]\) are not in general invariant over \(\phi \in \Phi\), although the quantity \(\rho E[D] + E[Y]\) is.

#### A.2.2 Example: Multi-Class GI/GI/1 Queue

考虑第 A.2.1 节所述的 GI/GI/1 WCSS 示例，其中可接受的调度规则 \(\phi \in \Phi\) 是再生的。现在假设有 \(m\) 类客户，编号为 \(i = 1, ..., m\)。在第 \(n\) 个到达点 \(A^{(n)}\) 处，与系统的状态和历史无关，第 \(n\) 个到达客户属于类 \(i\) 的概率为 \(\lambda_i / \lambda\)，其中 \(\lambda_i > 0\)，\(i \in M = \{1, ..., m\}\)，且 \(\sum_{i \in M} \lambda_i = \lambda\)。令 \(\{S^{(n)}, n \ge 1\}\) 表示类 \(i\)（\(i \in M\)）客户的工作需求序列。我们假设，对于每个 \(i \in M\)，\(\{S^{(n)}, n \ge 1\}\) 是一组独立同分布随机变量的序列，且这些序列在不同类之间相互独立。令 \(S_i\) 具有 \(S_i^{(n)}\)（\(n \ge 1\)）的共同分布函数 \(F_i(t)\)。令 \(\mu_i := (E[S_i])^{-1}\)，\(\rho_i := \lambda_i / \mu_i\)，\(i \in M\)。

The following exercises show that these assumptions are compatible with our general assumptions for a GI/GI/1 WCSS, stated at the beginning of Section A.2.1.

以下练习表明，这些假设与第 A.2.1 节开头所述的 GI/GI/1 WCSS 的一般假设相容。

Exercise 1 Show that the work requirements, \(S^{(n)}, n \ge 1\), of the customers arriving at the time points, \(A^{(n)}, n \ge 1\), are i.i.d., and distributed as a generic random variable \(S\) with distribution function \(F(t)\) given by

\[
F(t) = \sum_{i \in M} \left( \frac{\lambda_i}{\lambda} \right) F_i(t),
\]

and expectation

\[
\mathrm{E}[S] = \sum_{i \in M} \left( \frac{\lambda_i}{\lambda} \right) \mathrm{E}[S_i] = \frac{1}{\lambda} \sum \rho_i. \tag{A.16}
\]

练习 1 证明，在时间点 \(A^{(n)}\)（\(n \ge 1\)）到达的客户的工作需求 \(S^{(n)}\)（\(n \ge 1\)）是独立同分布的，并服从分布函数 \(F(t)\) 给出的通用随机变量 \(S\) 的分布，

以及期望

Exercise 2 Let \(A_i^{(n)}\) denote the time point at which the \(n\)-th customer of class \(i\) arrives, \(n \ge 1, i \in M\) (\(A_i^{(0)} = 0\)). Show that the class-\(i\) interarrival times, \(\{A_i^{(n)} - A_i^{(n-1)}, n \ge 1\}\), are i.i.d., and distributed as a generic random variable \(A_i\) with distribution function, \(G_i(t)\), given by

\[
G_i(t) = \sum_{n=1}^\infty (1 - \lambda_i/\lambda)^{n-1} (\lambda_i/\lambda) P\{A^{(n)} \le t\},
\]

and expectation

\[
\mathrm{E}[A_i] = \sum_{n=1}^\infty (1 - \lambda_i/\lambda)^{n-1} (\lambda_i/\lambda) \mathrm{E}[A^{(n)}]
= \sum_{n=1}^\infty (1 - \lambda_i/\lambda)^{n-1} (\lambda_i/\lambda) (n/\lambda)
= 1/\lambda_i.
\]

练习 2 令 \(A_i^{(n)}\) 表示第 \(i\) 类第 \(n\) 个客户的到达时间点，\(n \ge 1\)，\(i \in M\)（\(A_i^{(0)} = 0\)）。证明第 \(i\) 类的类间到达时间 \(\{A_i^{(n)} - A_i^{(n-1)}, n \ge 1\}\) 是独立同分布的，并服从分布函数 \(G_i(t)\) 给出的通用随机变量 \(A_i\) 的分布，

以及期望

Note that it follows from (A.16) that \(\rho = \lambda \mathrm{E}[S] = \sum_{i \in M} \rho_i\).

注意，由 (A.16) 可知 \(\rho = \lambda \mathrm{E}[S] = \sum_{i \in M} \rho_i\)。

Let \(V_i(t)\), \(U_i(t)\), and \(Y_i(t)\) denote, respectively, the class-\(i\) work in the system at time \(t\), the class-\(i\) work in the primary queue, and the class-\(i\) work in the secondary queue at time \(t, t \ge 0\). Let \(D_i^{(n)}\) denote the delay (waiting time in the primary queue) of the \(n\)-th class-\(i\) customer, \(n \ge 1\). The same expressions, without the arguments \(t\) or \(n\), will denote the corresponding steady-state versions, which are well defined for each scheduling rule \(\phi \in \Phi\), provided \(\rho = \sum_{i \in M} \rho_i < 1\). (These properties follow from the theory of regenerative processes.) The following theorem is a class-by-class analogue of Theorem A.4. The proof is similar.

令 \(V_i(t)\)、\(U_i(t)\) 和 \(Y_i(t)\) 分别表示时间 \(t\)（\(t \ge 0\)）处系统中第 \(i\) 类的工作量、主队列中第 \(i\) 类的工作量和次级队列中第 \(i\) 类的工作量。令 \(D_i^{(n)}\) 表示第 \(n\) 个第 \(i\) 类客户的延迟（主队列中的等待时间），\(n \ge 1\)。相同的表达式（不带参数 \(t\) 或 \(n\)）将表示相应的稳态版本，对于每个调度规则 \(\phi \in \Phi\)，只要 \(\rho = \sum_{i \in M} \rho_i < 1\)，这些版本均定义良好。（这些性质源自再生过程理论。）下面的定理是定理 A.4 的逐类类比。证明类似。

**Theorem A.5** Consider a multiclass GI/GI/1 WCSS in which the scheduling rules \(\phi \in \Phi_m\) are regenerative and service-time independent within each class \(i \in M\). Suppose \(\rho = \sum_{i \in M} \rho_i < 1\). Then

\[
E[U_i] = \rho_i E[D_i], \tag{A.17}
\]

\[
E[V_i] = \rho_i E[D_i] + E[Y_i] + \lambda_i E[S_i^2] / 2, \tag{A.18}
\]

\(i \in M\), for all \(\phi \in \Phi_m\).

定理 A.5 考虑多类 GI/GI/1 WCSS，其中调度规则 \(\phi \in \Phi_m\) 是再生的，且在每个类 \(i \in M\) 内服务时间独立。假设 \(\rho = \sum_{i \in M} \rho_i < 1\)。则

对 \(i \in M\)，对所有 \(\phi \in \Phi_m\) 均成立。

Note that \(\lambda_i E[S_i^2] / 2\) (the expected steady-state class-\(i\) work in service) is invariant, whereas \(E[V_i]\), \(E[U_i]\), \(E[Y_i]\), and \(E[D_i]\) typically depend on the scheduling rule, for each \(i \in M\). Note also that

\[
\sum_{i \in M} \lambda_i E[S_i^2] / 2 = \lambda \sum_{i \in M} \left(\frac{\lambda_i}{\lambda}\right) E[S_i^2] / 2 = \lambda E[S^2] / 2.
\]

Since \(V(t) = \sum_{i \in M} V_i(t)\), \(U(t) = \sum_{i \in M} U_i(t)\), and \(Y(t) = \sum_{i \in M} Y_i(t)\), by summing (A.18) over \(i \in M\) one recovers equation (A.15).

注意，\(\lambda_i E[S_i^2] / 2\)（服务中预期稳态第 \(i\) 类工作量）是不变的，而 \(E[V_i]\)、\(E[U_i]\)、\(E[Y_i]\) 和 \(E[D_i]\) 通常取决于调度规则，对于每个 \(i \in M\) 均如此。还注意到

由于 \(V(t) = \sum_{i \in M} V_i(t)\)、\(U(t) = \sum_{i \in M} U_i(t)\) 和 \(Y(t) = \sum_{i \in M} Y_i(t)\)，通过对 \(i \in M\) 求和 (A.18) 可恢复方程 (A.15)。

### A.3 GI/GI/1 WCSS with Nonpreemptive Scheduling Rules

### A.3 具有非抢占式调度规则的 GI/GI/1 WCSS

Consider again a GI/GI/1 WCSS as defined in Section A.2.1. In this section we focus on nonpreemptive regenerative scheduling rules. As we noted, when the scheduling rule is nonpreemptive, \(Y(t) = 0\) for all \(t \ge 0\). As a result, many of the expressions derived in Section A.2 simplify and stronger invariance results apply.

再次考虑第 A.2.1 节定义的 GI/GI/1 WCSS。本节我们关注非抢占式再生调度规则。如我们所指出，当调度规则是非抢占式时，对于所有 \(t \ge 0\)，\(Y(t) = 0\)。因此，第 A.2 节推导的许多表达式都简化了，并且适用更强的不变性结果。

We begin with the special case of service-time-independent rules.

我们从服务时间独立规则的特殊情况开始。

#### A.3.1 Service-Time-Independent Scheduling Rules

#### A.3.1 服务时间独立调度规则

The following corollary of Theorem A.4 is immediate.

定理 A.4 的以下推论是直接的。

**Corollary A.6** Consider a GI/GI/1 WCSS in which the scheduling rules \(\phi \in \Phi\) are nonpreemptive, regenerative, and STI. Suppose \(\rho = \lambda E[S] < 1\). Then

\[
E[U] = \lambda E[S]E[D] = \rho E[D], \tag{A.19}
\]

and

\[
E[V] = \rho E[D] + \lambda E[S^2] / 2, \tag{A.20}
\]

for all \(\phi \in \Phi\). The expectations \(E[U]\), \(E[V]\) and \(E[D]\) are invariant over all \(\phi \in \Phi\).

推论 A.6 考虑 GI/GI/1 WCSS，其中调度规则 \(\phi \in \Phi\) 是非抢占式、再生且服务时间独立的。假设 \(\rho = \lambda E[S] < 1\)。则

对所有 \(\phi \in \Phi\) 均成立。期望 \(E[U]\)、\(E[V]\) 和 \(E[D]\) 在所有 \(\phi \in \Phi\) 上均不变。

Let \(W^{(n)} = D^{(n)} + S^{(n)}\) denote the waiting time in the system of customer \(n\), \(n \ge 1\). Let \(W\) have the steady-state distribution of \(W^{(n)}\). Then it follows from Corollary A.6 that \(W = D + S\) is also invariant over all \(\phi \in \Phi\).

令 \(W^{(n)} = D^{(n)} + S^{(n)}\) 表示客户 \(n\)（\(n \ge 1\)）在系统中的等待时间。令 \(W\) 具有 \(W^{(n)}\) 的稳态分布。那么，由推论 A.6 可知 \(W = D + S\) 在所有 \(\phi \in \Phi\) 上也是不变的。

##### A.3.1.1 M/GI/1 Queue

##### A.3.1.1 M/GI/1 队列

Now suppose the arrival process is Poisson. Since the FIFO queue discipline is an example of a regenerative STI scheduling rule, we can assume a FIFO discipline for the purpose of evaluating all the invariant expectations in the formula (A.20). For an M/GI/1 WCSS, we have already seen (cf. Corollary A.3) that \(E[V]\) is invariant among all regenerative \(\phi \in \Phi\) and given by (A.12). (Recall that, without the restriction to nonpreemptive STI rules, \(E[U]\) and \(E[D]\) are not in general invariant.) Now, with the additional restriction to nonpreemptive STI scheduling rules, we have the following additional result.

现在假设到达过程是泊松过程。由于 FIFO 队列规则是再生 STI 调度规则的一个示例，我们可以假设 FIFO 规则，以便评估公式 (A.20) 中的所有不变期望。对于 M/GI/1 WCSS，我们已经看到（参见推论 A.3），\(E[V]\) 在所有再生 \(\phi \in \Phi\) 中是不变的，并由 (A.12) 给出。（回顾，如果不限制为非抢占式 STI 规则，\(E[U]\) 和 \(E[D]\) 通常不不变。）现在，在额外限制为非抢占式 STI 调度规则的情况下，我们有以下附加结果。

**Corollary A.7** Consider an M/GI/1 WCSS in which the scheduling rules \(\phi \in \Phi\) are nonpreemptive, regenerative, and STI. Suppose \(\rho = \lambda E[S] < 1\). Then

\[
E[V] = E[D] = \left( \frac{1}{1-\rho} \right) \frac{\lambda E[S^2]}{2}, \tag{A.21}
\]

\[
E[U] = \left( \frac{\rho}{1-\rho} \right) \frac{\lambda E[S^2]}{2}, \tag{A.22}
\]

for all \(\phi \in \Phi\).

推论 A.7 考虑 M/GI/1 WCSS，其中调度规则 \(\phi \in \Phi\) 是非抢占式、再生且服务时间独立的。假设 \(\rho = \lambda E[S] < 1\)。则

对所有 \(\phi \in \Phi\) 均成立。

#### A.3.2 Multi-Class GI/GI/1 WCSS

#### A.3.2 多类 GI/GI/1 WCSS

Consider the multi-class GI/GI/1 WCSS introduced in Section A.2.2. Within the admissible set \(\Phi\), we now restrict attention to nonpreemptive regenerative scheduling rules which are service-time independent (e.g., FIFO) within each class \(i\). The class of all such scheduling rules will be denoted \(\Phi_m\).

考虑第 A.2.2 节引入的多类 GI/GI/1 WCSS。在可接受集合 \(\Phi\) 内，我们现在将注意力限制在非抢占式再生调度规则上，这些规则在每个类 \(i\) 内是服务时间独立的（例如，FIFO）。所有此类调度规则的类将表示为 \(\Phi_m\)。

The following corollary of Theorem A.5 is immediate.

定理 A.5 的以下推论是直接的。

**Corollary A.8** Consider a multiclass GI/GI/1 WCSS in which the scheduling rules \(\phi \in \Phi_m\) are regenerative and nonpreemptive, and service-time independent within each class \(i \in M\). Suppose \(\rho = \sum_{i \in M} \rho_i < 1\). Then

\[
E[U_i] = \rho_i E[D_i], \tag{A.23}
\]

\[
E[V_i] = \rho_i E[D_i] + \lambda_i E[S_i^2]/2, \tag{A.24}
\]

\(i \in M\), for all \(\phi \in \Phi_m\).

推论 A.8 考虑多类 GI/GI/1 WCSS，其中调度规则 \(\phi \in \Phi_m\) 是再生且非抢占式的，并在每个类 \(i \in M\) 内服务时间独立。假设 \(\rho = \sum_{i \in M} \rho_i < 1\)。则

对 \(i \in M\)，对所有 \(\phi \in \Phi_m\) 均成立。

##### A.3.2.1 Conservation Laws for Multi-Class Queues under Nonpreemptive Rules

##### A.3.2.1 非抢占式规则下多类队列的守恒定律

Consider an arbitrary scheduling rule \(\phi \in \Phi_m\). We can write equation (A.24) in equivalent form as

\[
E[V_i] = \rho_i E[D_i] + \rho_i \gamma_i, \tag{A.25}
\]

where \(\gamma_i := E[S_i^2]/2E[S_i]\). Summing both sides of this equation and equation (A.23) over \(i \in M\) and combining the results, we conclude that the vector, \((E[D_1], \dots, E[D_m])\), of expected steady-state delays satisfies the conservation law,

\[
\sum_{i \in M} \rho_i E[D_i] = E[U] = E[V] - \sum_{i \in M} \rho_i \gamma_i, \tag{A.26}
\]

in which the right-hand-side is invariant over \(\phi \in \Phi_m\).

考虑任意调度规则 \(\phi \in \Phi_m\)。我们可以将方程 (A.24) 写成等价形式

其中 \(\gamma_i := E[S_i^2]/2E[S_i]\)。将此方程和方程 (A.23) 的两边对 \(i \in M\) 求和并结合结果，我们得出预期稳态延迟向量 \((E[D_1], \dots, E[D_m])\) 满足守恒定律，

其中右边在 \(\phi \in \Phi_m\) 上是不变的。

Since \(E[W_i] = E[D_i] + E[S_i]\), this leads to the following conservation law satisfied by the vector, \((E[W_1], \dots, E[W_m])\), of expected steady-state waiting times in the system:

\[
\sum_{i \in M} \rho_i E[W_i] = E[U] + \sum_{i \in M} \rho_i E[S_i] = E[V] + \sum_{i \in M} \rho_i \left( \frac{1}{\mu_i} - \gamma_i \right). \tag{A.27}

由于 \(E[W_i] = E[D_i] + E[S_i]\)，这导致了系统中预期稳态等待时间向量 \((E[W_1], \dots, E[W_m])\) 满足的以下守恒定律：





如前所述，在 $M/GI/1$ 情况下，我们可以推导出 $\mathbf{E}[\mathbf{V}]$ 的显式表达式，利用其不变性，因此等于在 FIFO 排队规则下系统中的预期工作量，而后者由 Pollaczek-Khintchine 公式给出。因此，对于 $M/GI/1$ 排队系统，我们有

$$\mathbf{E}[\mathbf{V}] = \frac{\lambda \mathbf{E}[\mathbf{S}^2]}{2(1-\rho)} = \frac{\sum_{i \in M} \rho_i \gamma_i}{1 - \rho},$$

因此，守恒方程 (A.27) 变为

$$\sum_{i \in M} \rho_i \mathbf{E}[\mathbf{W}_i] = \alpha_M := \left( \frac{\rho}{1-\rho} \right) \sum_{i \in M} \rho_i \gamma_i + \sum_{i \in M} \frac{\rho_i}{\mu_i}. \quad \text{(A.28)}$$

最后，在每类工作服务时间服从指数分布的情况下，我们有 $\gamma_i = (\mu_i)^{-1}$，因此

$$\sum_{i \in M} \rho_i \mathbf{E}[\mathbf{W}_i] = \left( \frac{1}{1-\rho} \right) \sum_{i \in M} \frac{\rho_i}{\mu_i}. \quad \text{(A.29)}$$

使用类似的论证，我们还可以推导出一组不等式，针对每个子集 $S \subset M$ 一个，这些不等式必须由向量 $(\mathbf{E}[\mathbf{W}_1], \dots, \mathbf{E}[\mathbf{W}_m])$ 对于任何 $\phi \in \Phi_m$ 满足。推理过程如下。

考虑作业类的一个子集 $S$ ($S \subset M$)。定义 $(t \ge 0)$

$$\mathbf{V}_S(t) := \sum_{i \in S} \mathbf{V}_i(t) \text{，和}$$

$$\mathbf{U}_S(t) := \sum_{i \in S} \mathbf{U}_i(t) \text{。}$$

也就是说，$\mathbf{V}_S(t)$ 是系统中在时间 $t$ ($t \ge 0$) 的总 $S$-工作量，$\mathbf{U}_S(t)$ 是队列中的总 $S$-工作量。现在考虑一个调度规则 $\phi \in \Phi_m$，它对 $S$-作业优于非 $S$-作业给予（非抢占式）优先级，并将这样的调度规则称为 $S$-规则。在所有 $S$-规则的集合中，$\mathbf{V}_S(t)$ 是不变的，因此其稳态期望也是不变的。

$$\mathbf{E}[\mathbf{V}_S] = \sum_{i \in S} \mathbf{E}[\mathbf{V}_i] \text{ 。} \quad \text{(A.30)}$$

此外，在所有调度规则 $\phi \in \Phi_m$ 中，$\mathbf{E}[\mathbf{V}_S]$ 被任何 $S$-规则最小化。因此，在任何调度规则 $\phi \in \Phi_m$ 下，我们有（使用 (A.30) 和 (A.25)）

$$\mathbf{E}[\mathbf{V}_S] = \sum_{i \in S} \rho_i \mathbf{E}[\mathbf{D}_i] + \sum_{i \in S} \rho_i \gamma_i \ge \mathbf{E}_S[\mathbf{V}_S] \quad \text{(A.31)}$$

其中 $\mathbf{E}_S[\mathbf{V}_S]$ 是在任何 $S$-规则下系统中不变的预期稳态 $S$-工作量。另一方面，从 (A.17) 我们有

$$\mathbf{E}[\mathbf{V}_S] = \mathbf{E}[\mathbf{U}_S] + \sum_{i \in S} \rho_i \gamma_i \text{ ，}$$

其中 $\mathbf{E}[\mathbf{U}_S] = \sum_{i \in S} \mathbf{E}[\mathbf{U}_i]$。由于 $\rho_i$ 和 $\gamma_i$，$i \in M$，相对于调度规则是不变的，因此队列中的预期稳态 S-工作量 $\mathrm{E}[U_S]$ 也在所有调度规则 \(\phi \in \Phi_m\) 中被 S-规则最小化，在其下它是不变的。因此我们也有

$$\mathrm{E}[U_S] = \sum_{i \in S} \rho_i E[D_i] \ge \mathrm{E}_S[U_S] = \mathrm{E}_S[V_S] - \sum_{i \in S} \rho_i \gamma_i . \quad \text{(A.32)}$$

其中 $\mathrm{E}_S[U_S]$ 是在任何 S-规则下队列中不变的预期稳态 S-工作量。

由于 $\mathrm{E}_S[U_S]$ 是在任何 S-规则下队列中不变的预期稳态 S-工作量，特别是，它是在按 FIFO 顺序服务 S-作业的某个 S-规则下的队列中的 S-工作量。因此我们有

$$\mathrm{E}_S[U_S] = \rho_S d_S , \quad \text{(A.33)}$$

其中 $\rho_S = \sum_{i \in S} \rho_i$，$d_S$ 是在该特定 S-规则下一个 S-作业的预期稳态延迟。剩下的就是为 $d_S$ 推导一个显式表达式。

在按 FIFO 顺序服务 S-作业的 S-规则下，一个 S-作业的预期虚拟延迟是队列中预期 S-工作量（即 $\rho_S d_S$）与服务中预期总工作量之和，后者等于 $\lambda \mathrm{E}[S^2]/2$。因此，在该 S-规则下一个 S-作业的预期虚拟延迟等于

$$\rho_S d_S + \lambda \mathrm{E}[S^2]/2 .$$

我们现在专门考虑 M/GI/1 系统，因此 PASTA 成立。此时虚拟延迟和实际延迟重合，我们有

$$d_S = \rho_S d_S + \lambda \mathrm{E}[S^2]/2 ,$$

求解 $d_S$ 得

$$d_S = \frac{\lambda \mathrm{E}[S^2]}{2(1-\rho_S)} = \frac{\sum_{i \in S} \rho_i \gamma_i}{1-\rho_S} . \quad \text{(A.34)}$$

结合 (A.32)、(A.33) 和 (A.34)，我们有以下不等式，该不等式由在任何调度规则 \(\phi \in \Phi_m$ 下的预期稳态延迟向量 $(E[D_1], \dots, E[D_m])$ 满足：

$$\sum_{i \in S} \rho_i E[D_i] \ge \left( \frac{\rho_S}{1-\rho_S} \right) \sum_{i \in M} \rho_i \gamma_i . \quad \text{(A.35)}$$

此外，(A.35) 对于 S-规则取等号。

使用关系式 $\mathrm{E}[W_i] = \mathrm{E}[D_i] + 1/\mu_i$ 得到以下不等式，该不等式由在 M/GI/1 系统中，对于所有 $S \subset M$ 和调度规则 \(\phi \in \Phi_m$ 的预期稳态系统等待时间向量 $(\mathrm{E}[W_1], \dots, \mathrm{E}[W_m])$ 满足：

$$\sum_{i \in S} \rho_i \mathrm{E}[W_i] \ge \alpha_S := \left( \frac{\sum_{i \in S} \rho_i}{1 - \sum_{i \in S} \rho_i} \right) \sum_{i \in M} \rho_i \gamma_i + \sum_{i \in S} \frac{\rho_i}{\mu_i} . \quad \text{(A.36)}$$

该不等式对所有 S-规则取等号。最后，在 M/M/1 情况下，我们有 $\gamma_i = (\mu_i)^{-1}$，因此对应于子集 $S$ 的不等式变为

$$\sum_{i \in S} \rho_i \mathrm{E}[W_i] \ge \alpha_S := \left( \frac{\sum_{i \in S} \rho_i}{1 - \sum_{i \in S} \rho_i} \right) \sum_{i \in M} \frac{\rho_i}{\mu_i} + \sum_{i \in S} \frac{\rho_i}{\mu_i} . \quad \text{(A.37)}$$

### 定理 A.9

考虑一个具有 m 个类的 M/GI/1 WCSS。令 \(\Phi_m\) 表示所有调度规则 \(\phi \in \Phi$ 的集合，这些规则是再生的、非抢占式的，并且在每个类 \(i \in M$ 内是 STI 的。然后，在任何 \(\phi \in \Phi_m$ 下，系统中预期稳态等待时间向量 \((E[W_1], \dots, E[W_m])$ 满足线性系统，

$$\sum_{i \in M} \rho_i \mathrm{E}[W_i] = \alpha_M$$
$$\sum_{i \in S} \rho_i \mathrm{E}[W_i] \ge \alpha_S, S \subset M ,$$

其中

$$\alpha_S := \left( \frac{\sum_{i \in S} \rho_i}{1 - \sum_{i \in S} \rho_i} \right) \sum_{i \in M} \rho_i \gamma_i + \sum_{i \in S} \frac{\rho_i}{\mu_i} , S \subseteq M .$$

此外，对应于子集 \(S$ 的约束对于任何 \(S$-规则都取等号，也就是说，对于任何赋予类 \(i \in S$ 中的作业优于类 \(i \notin S$ 中的作业的规则 \(\phi \in \Phi_m$。

换句话说，对于 \(\phi \in \Phi_m$ 成立强守恒律（参见第 A.1 节）。

### A.4 GI/GI/1 排队系统：抢占恢复调度规则

再次考虑第 A.2.1 节定义的 GI/GI/1 WCSS。在本节中，我们关注抢占恢复再生调度规则。第 A.2 节推导的结果在此情况下适用，但如果没有进一步的假设，它们不会导致感兴趣量的显式表达式或守恒律。困难在于评估 $\mathrm{E}[Y]$，即次级队列中的预期稳态工作量。

然而，当每类的工作服务时间服从指数分布时，我们可以通过利用指数分布的无记忆性来绕过这一困难。

#### A.4.0.2 多类排队系统的守恒律

考虑在第 A.2.2 节中引入的多类 GI/GI/1 WCSS。在可接受集 \(\Phi$ 内，我们现在将注意力限制在抢占恢复再生调度规则上，这些规则在每个类 \(i$ 内是服务时间独立的（例如，FIFO）。所有此类调度规则的类将被表示为 \(\Phi_m$。

假设类-$i$ 的工作服务时间服从指数分布。现在，类-$i$ 的预期剩余工作量是 $1/\mu_i$，无论已有多少



作业已接受的服务。因此，系统中稳态类-i 工作量的期望由以下公式给出

\( E[V_i] = \frac{E[L_i]}{\mu_i} = \frac{\lambda_i E[W_i]}{\mu_i} = \rho_i E[W_i], \quad (A.38) \)

其中 \( L_i = \lambda_i W_i \) 是系统中类-i 作业的稳态期望数量。对 \( i \in M \) 求和 (A.38)，我们得到以下守恒定律，

\[
\sum_{i \in M} \rho_i E[W_i] = E[V], \quad (A.39)
\]

其中右边关于 \( \phi \in \Phi_m \) 不变。

当到达流为泊松流时，我们有 \( E[V] \) 的显式表达式，由 (A.11) 给出，其简化为

\[
E[V] = \frac{\sum_{i \in M} \rho_i / \mu_i}{1 - \rho},
\]

当各类的工作服务时间服从指数分布时。在这种情况下，对于任何 \( \phi \in \Phi_m \)，系统中稳态等待时间向量 \( (E[W_1], \dots, E[W_m]) \) 满足守恒定律，

\[
\sum_{i \in M} \rho_i E[W_i] = \frac{\sum_{i \in M} \rho_i / \mu_i}{1 - \rho}. \quad (A.40)
\]

使用类似的论证，我们还可以推导出一组不等式，针对每个子集 \( S \subset M \) 一个，系统中稳态等待时间向量 \( (E[W_1], \dots, E[W_m]) \) 对于任何 \( \phi \in \Phi_m \) 必须满足这些不等式。推理过程如下。

考虑作业类的一个子集 \( S \) (\( S \subset M \))。如同在非抢占规则分析中一样，定义 (\( t \ge 0 \))

\[
V_S(t) := \sum_{i \in S} V_i(t), \quad t \ge 0.
\]

也就是说，\( V_S(t) \) 是时刻 \( t \) (\( t \ge 0 \)) 系统中的总 \( S \)-工作量。现在考虑一个抢占恢复调度规则 \( \phi \in \Phi_m \)，该规则赋予 \( S \)-作业优于非-\( S \)-作业的优先级，并将此类调度规则称为 \( S \)-规则。在所有 \( S \)-规则的集合中，\( V_S(t) \) 是不变的，因此其稳态期望也是不变的，

\[
E[V_S] = \sum_{i \in S} E[V_i]. \quad (A.41)
\]

此外，在所有调度规则 \( \phi \in \Phi_m \) 中，\( E[V_S] \) 由任何 \( S \)-规则最小化。因此，在任何调度规则 \( \phi \in \Phi_m \) 下，我们有（使用 (A.41) 和 (A.38)）

\[
E[V_S] = \sum_{i \in S} \rho_i E[W_i] \ge E_S[V_S] \quad (A.42)
\]

其中 \( E_S[V_S] \) 是在任何 \( S \)-规则下系统中不变的稳态 \( S \)-工作量期望。

对于任何 \( S \)-规则，总 \( S \)-工作量 \( V_S(t) \) 与所有非-\( S \) 作业无关。因此，\( E_S[V_S] \) 也是仅由 \( S \) 作业构成需求的系统中的（不变的）稳态工作量期望。然后，通过在 FIFO 纪律下考虑此类系统，当到达为泊松流时我们得到

\[
E_S[V_S] = \frac{\sum_{i \in S} \rho_i / \mu_i}{1 - \sum_{i \in S} \rho_i} . \quad (A.43)
\]

在当前情况下，即各类工作服务时间服从指数分布时，我们因此从 (A.42) 和 (A.43) 得到，对于每个子集 \( S \subset M \) 和调度规则 \( \phi \in \Phi_m \)，有以下守恒定律：

\[
\sum_{i \in S} \rho_i E[W_i] \ge \frac{\sum_{i \in S} \rho_i / \mu_i}{1 - \sum_{i \in S} \rho_i} . \quad (A.44)
\]

此外，对于每个 \( S \subset M \)，任何 \( S \)-规则都使该不等式取等号。

以下定理总结了这些结果。

### 定理 A.10

考虑一个具有 m 个类的 M/GI/1 WCSS。假设各类的工作服务时间服从指数分布。令 \( \Phi_m \) 表示所有调度规则 \( \phi \in \Phi \) 的集合，这些规则是抢占恢复和再生的，并且在每个类 \( i \in M \) 内是 STI 的。然后，在任何 \( \phi \in \Phi_m \) 下，系统中稳态等待时间向量 \( (E[W_1], \dots, E[W_m]) \) 满足线性方程组，

\[
\sum_{i \in M} \rho_i E[W_i] = \alpha_M
\]

\[
\sum_{i \in S} \rho_i E[W_i] \ge \alpha_S, S \subset M ,
\]

其中

\[
\alpha_S := \left( \frac{1}{1 - \sum_{i \in S} \rho_i} \right) \sum_{i \in S} \frac{\rho_i}{\mu_i}, S \subseteq M .
\]

此外，与子集 S 对应的约束对于任何 \( S \)-规则都取等号，即，对于任何赋予类 \( i \in S \) 中的作业优于类 \( i \notin S \) 中的作业优先级的规则 \( \phi \in \Phi_m \)。

换句话说，对于 \( \phi \in \Phi_m \)，强守恒定律成立（参见第 A.1 节）。

### A.5 尾注

关于守恒定律和调度队列可达区域方法的全面综述，参见 Bertsimas [21]。本附录中的一些材料基于 Green 和 Stidham [78]。

## 参考文献

- [1] P. Afeche 和 H. Mendelson. 具有广义延迟成本结构的排队系统中的定价与优先拍卖. Management Science, 50:869-882, 2004.

- [2] G. Allon 和 A. Federgruen. 分割市场服务行业中的竞争. 技术报告, 哥伦比亚大学商学院 (即将发表于 Management Science), 2004.

- [3] G. Allon 和 A. Federgruen. 服务行业中的竞争. Operations Research, 55:37-55, 2007.

- [4] G. Allon 和 A. Federgruen. 具有通用排队设施的服务竞争. Operations Research, 56:827-849, 2008.

- [5] E. Altman, T. Başar, 和 R. Srikant. 网络中联合流量控制与路由的纳什均衡：大量用户的渐近行为. IEEE Trans. Automatic Control, 47:917-930, 2002.

- [6] E. Altman, T. Boulogne, R. El-Azouzi, T. Jiménez, 和 L. Wynter. 电信网络博弈调查. Computers and Operations Research, 33:286-311, 2006.

- [7] N. Argon 和 S. Ziya. 在客户类型身份信息不完美情况下的优先级分配. 技术报告, 北卡罗来纳大学教堂山分校统计与运筹学系 (即将发表于 Manufacturing and Service Operations Management), 2008.

- [8] M. Armony 和 M. Haviv. 两个服务提供商之间的价格与延迟竞争. European J. Operational Research, 147:32-50, 2003.

- [9] A. Azaron 和 S. Fatemi Ghomi. Jackson 网络中服务率与到达的最优控制. European J. Operational Research, 147:17-31, 2003.

- [10] D. Bails 和 L. Peppers. 商业波动. Prentice Hall, Englewood Cliffs, New Jersey, 1983. 第2版.

- [11] K. Balachandran 和 S. Radhakrishnan. 类主导特性的扩展. Management Science, 40:1353-1360, 1994.

- [12] K. Balachandran 和 S. Radhakrishnan. 拥堵成本、运营效率与管理会计. European J. Operational Research, 89:237-245, 1996.

- [13] K. Balachandran 和 M. Schafer. 在服务设施中基于拥堵近似信息的公共和私有优化. European J. Operational Research, 4:195-202, 1978.

- [14] K. Balachandran 和 M. Schafer. 服务设施中的类主导特性. Econometrica, 47:515-519, 1979.

- [15] K. Balachandran 和 M. Schafer. 通过到达价格对拥堵设施进行管制. Cahiers du C.E.R.O., 21:149-154, 1979.

- [16] M. Bazaraa, H. Sherali, 和 C. Shetty. 非线性规划：理论与算法. John Wiley and Sons, New York, 第3版, 2006.

- [17] M. Beckmann, C. McGuire, 和 C. Winsten. *交通经济学研究*. Yale University Press, New Haven, CT, 1956.

- [18] C. Bell 和 S. Stidham. 客户分配到备用服务器中的个人优化与社会优化. *管理科学*, 29:831–839, 1983.

- [19] D. Bertsekas. *网络优化：连续与离散模型*. Athena Scientific, Nashua, New Hampshire, 1998.

- [20] D. Bertsekas 和 R. Gallager. *数据网络*. Prentice Hall, Englewood Cliffs, New Jersey, 1992. 第2版.

- [21] D. Bertsekas. 排队系统最优控制中的可达区域方法. *排队系统：理论与应用*, 21:337–389, 1996.

- [22] K. Bharath-Kumar 和 J. Jaffe. 面向性能的流量控制新方法. *IEEE 通信杂志*, COM-29(4):427–435, 1981年4月.

- [23] J. Blackwell. *时间广播通信*. Richard Irwin, Homewood, Ill, 1991.

- [24] A. Bovopoulos 和 A. Lazar. 最优流量控制的分布式算法. 在《第25届 Allerton 通信、控制与计算会议论文集》中，第 979–988 页，伊利诺伊大学厄巴纳-香槟分校，1987年10月.

- [25] A. Bovopoulos 和 A. Lazar. 负载平衡的同步和异步迭代算法. 在《第22届信息科学与系统年会论文集》中，Princeton, NJ, 1986年3月.

- [26] A. Bovopoulos 和 A. Lazar. BCMP 网络最优流量控制的异步算法. 技术报告 89-10, 华盛顿大学, St. Louis, MO, 1989年2月.

- [27] R. Bradford. 多服务器排队中的定价、路由与激励兼容性. *欧洲运筹学期刊*, 89:226–236, 1996.

- [28] D. Braess. 关于交通规划中的一个悖论. *企业研究*, 12:258–268, 1968.

- [29] G. Cachon 和 M. Lariviere. 产能选择与分配：战略行为与供应链绩效. *管理科学*, 45:1091–1108, 1999.

- [30] D. Cansever. 网络中流量控制的分布式算法. 在《第25届决策与控制会议论文集》中，Athens, Greece, 1986年12月.

- [31] M. Carter 和 R. Maddock. *理性预期*. MacMillan, London, 1984.

- [32] X. Chao, H. Chen, 和 W. Li. 具有阻塞的串联排队网络的最优控制. *应用数学学报*, 13:425–437, 1997.

- [33] C. Chase, J. Serraro, 和 P. Ramadge. 切换流系统中的周期性与混沌：离散控制连续系统的对比示例. *IEEE 自动控制汇刊*, 38, 1993.

- [34] C. Chau 和 K. Sim. 具有对称成本映射和弹性需求的非原子拥塞博弈中的无政府状态代价. *运筹学通讯*, 31:327–334, 2003.

- [35] D. Chazan 和 W. Miranker. 混沌松弛. *线性代数及其应用*, 2:199–222, 1969.

- [36] H. Chen 和 M. Frank. 客户排队时的垄断定价. *IIE 交易*, 36:569–581, 2004.

- [37] H. Chen 和 Y. Wan. 订制生产企业的价格竞争. *IIE 交易*, 35:817–832, 2003.





## REFERENCES

- [38] H. Chen 和 D. Yao. 具有状态相关容量限制的排队系统最优强度控制. IEEE 自动控制汇刊, 25:459-464, 1990.

- [39] C. Chiarella. 蜘蛛网模型：其不稳定性及混沌的出现. 经济建模, 5:377-384, 1988.

- [40] J. Cohen 和 F. Kelly. 排队网络中拥塞的一个悖论. 应用概率杂志, 27:730-734, 1990.

- [41] J. Correa, A. Schulz, 和 N. Stier-Moses. 最大延迟问题的计算复杂性、公平性和无政府状态代价. 在《整数规划与组合优化》中, 卷 3064, 页 59-73. 斯普林格柏林/海德堡, 2004. 计算机科学讲义.

- [42] J. Correa, A. Schulz, 和 N. Stier-Moses. 有容量网络中的自私路由. 运筹学数学, 29:961-976, 2004.

- [43] J. Correa, A. Schulz, 和 N. Stier-Moses. 拥塞游戏中均衡的低效性. 在 M. Junger 和 V. Kaibel (编) 中, IPCO 2005, LNCS 3509, 页 167-181, 柏林, 2005. 斯普林格出版社.

- [44] C. Courcoubetis 和 R. Weber. 通信网络定价. 威利, 纽约, 2003.

- [45] D.R. Cox 和 W.L. Smith. 排队论. 约翰·威利, 纽约, 1961.

- [46] T. Crabill, D. Gross, 和 M. Magazine. 排队最优设计与控制研究的分类参考文献. 运筹学, 25:219-232, 1977.

- [47] M. Cramer. 指数排队中的最优客户选择. 技术报告 ORC 71-24, 运筹研究中心, 加州大学伯克利分校, 1971.

- [48] S. Dafermos. 交通平衡与变分不等式. 交通科学, 14:42-54, 1980.

- [49] S. Dafermos 和 A. Nagurney. 交通平衡理论中一些悖论. 交通研究, 18B:101-110, 1984.

- [50] S. Dafermos 和 F. Sparrow. 一般网络的交通分配问题. 美国国家标准局研究杂志, 73B:91-118, 1969.

- [51] C. Davidson. 寡头服务行业中的均衡：排队论的一个经济学应用. 商业杂志, 61:347-367, 1988.

- [52] A. De Vanay. 不确定性、等待时间和产能利用率：产品质量的随机理论. 政治经济学杂志, 84:529-541, 1976.

- [53] R. DeVaney. 混沌动力系统导论. 艾迪生-韦斯利, 门洛帕克, 加利福尼亚州, 1989.

- [54] S. DeWan 和 H. Mendelson. 服务设施的用户延迟成本与内部定价. 管理科学, 36:1502-1517, 1990.

- [55] R. Dolan. 优先排队问题的激励机制. 贝尔经济学杂志, 9:421-436, 1978.

- [56] D. Douligeris 和 R. Mazumdar. 具有两类用户的综合环境中流量控制的博弈论方法. 在《计算机网络研讨会论文集》中, 页 214-221, 华盛顿特区, 1988 年 4 月.

- [57] D. Douligeris 和 R. Mazumdar. 综合环境中的用户最优流量控制. 在《印美系统与信号研讨会论文集》中, 印度班加罗尔, 1988 年 1 月.

- [58] D. Douligeris 和 R. Mazumdar. 多尺度电信环境中的高效流量控制. IEEE 论文集-I, 138(6):494-502, 1991 年 12 月.

- [59] N. Edelson 和 D. Hildebrand. 泊松排队过程的拥堵通行费. 计量经济学, 43:81-92, 1975.

- [60] M. El-Taha 和 S. Stidham. 排队系统的样本路径分析. 库尔韦学术出版社, 波士顿, 1998.

- [61] P. Embrechts, C. Klüppelberg, 和 T. Mikosch. 保险与金融中的极端事件建模. 斯普林格, 纽约, 1997.

- [62] M. Feigenbaum. 非线性系统中的普遍行为. Physica, 7D:16-39, 1983.

- [63] S. Floyd. TCP 与显式拥塞通知. ACM 计算机通信评论, 24:10-23, 1994.

- [64] S. Floyd 和 V. Jacobson. 用于拥塞避免的随机早期检测网关. IEEE/ACM 网络汇刊, 1:397-413, 1997.

- [65] G. Foschini. 分组交换网络中重载流量扩散分析与动态路由. 《计算机性能》, 页 499-513, 1977. Chandy, K.M. 和 Reiser, M. (编), 北荷兰.

- [66] G. Foschini 和 J. Salz. 基本动态路由问题与扩散. IEEE 通信汇刊, 26:320-327, 1978.

- [67] M. Frank. Braess 悖论. 数学规划, 20:283-302, 1981.

- [68] K. Fridgierdottir 和 R. Akella. 延迟敏感市场中的产品组合管理. 技术报告, 管理科学与工程系, 斯坦福大学, 2001.

- [69] K. Fridgierdottir 和 S. Chiu. 单服务器排队中预期延迟成本凸性简述. 运筹学, 53:568-570, 2005.

- [70] E. Friedman 和 A. Landsberg. 多类服务设施的短期动态. 运筹学快报, 14:221-229, 1993.

- [71] E. Friedman 和 A. Landsberg. 排队的长期动态：稳定性与混沌. 运筹学快报, 18:185-191, 1996.

- [72] I. Frutos 和 J. Gallego. 多产品垄断：一种排队论方法. 应用经济学, 31:565-576, 1999.

- [73] J. George 和 J.M. Harrison. 可调服务率排队的动态控制. 运筹学, 49:720-731, 2001.

- [74] S. Gilbert 和 Z. Weng. 服务系统中激励效应偏好非合并排队：委托-代理视角. 管理科学, 44:1662-1669, 1998.

- [75] A. Glazer 和 R. Hassin. 排队中稳定的优先权购买. 运筹学快报, 4:285-288, 1985.

- [76] J.-M. Grandmont 和 P. Malgrange. 非线性经济动态：导论. 在 J.-M. Grandmont (编) 中, 《非线性经济动态》, 奥兰多, 1986. 学术出版社.

- [77] W. Grassmann. 经济服务率. 运筹学会杂志, 30:149-155, 1979.

- [78] T. Green 和 S. Stidham. 样本路径守恒定律，及其在排队调度和流体系统中的应用. 排队系统：理论与应用, 36:175-200, 2000.

- [79] D. Gross 和 K. Harris. 排队论基础. 约翰·威利, 纽约, 第 2 版, 1985.

## REFERENCES

- [80] A. Ha. 具有联合生产和拥塞外部性的服务设施的激励兼容定价. 管理科学, 44:1623–1636, 1998.

- [81] A. Ha. 协调客户自选服务要求的排队的最优定价. 管理科学, 47:915–930, 2001.

- [82] J.M. Harrison. 多类排队的动态调度：折扣最优性. 运筹学, 23:270–282, 1975.

- [83] J.M. Harrison. 带折扣线性成本的优先级排队. 运筹学, 23:260–269, 1975.

- [84] R. Hassin. 先来后服务排队的最优性. 计量经济学, 53:201–202, 1985.

- [85] R. Hassin. 排队的分散化管制. 管理科学, 41:163–173, 1995.

- [86] R. Hassin 和 M. Haviv. 排队还是不排队：排队系统中的均衡行为. 库尔韦学术出版社, 波士顿, 马萨诸塞州, 2003.

- [87] R. Hassin 和 M. Haviv. 排队中谁应该获得优先权. 运筹学快报, 34:191–198, 2006.

- [88] R. Hassin, J. Puerto, 和 F. Fernandez. 相对优先级在优化排队系统性能中的应用. 欧洲运筹学杂志, 2008. (即将出版).

- [89] M. Haviv. 处理器共享系统的稳定策略. 欧洲运筹学杂志, 52:103–106, 1991.

- [90] M. Haviv 和 Y. Ritov. 外部性、有形外部性与排队规则. 管理科学, 44:850–858, 1998.

- [91] M. Haviv 和 J. van der Wal. 处理器共享和带相对优先级的排队的均衡策略. 工程与信息科学中的概率, 11:403–412, 1997.

- [92] D. Heyman 和 M. Sobel. 运筹学中的随机模型，第 I 和 II 卷. 麦格劳-希尔图书公司, 纽约, 1982.

- [93] F. Hillier. 排队论在工业问题中的应用. 工业工程杂志, 15:3–8, 1964.

- [94] C. Hommes. 自适应学习与通往混沌之路：蜘蛛网模型的案例. 经济学快报, 36:127–132, 1991.

- [95] J. Jackson. 等待线网络. 运筹学, 5:518–521, 1957.

- [96] V. Jacobson. 拥塞避免与控制. 在《ACM SIGCOMM '88 论文集》中, 页 314–329, 1988.

- [97] J. Jaffe. 流量控制能力是不可判定的. IEEE 通信汇刊, COM-29(9):1301–1306, 1981 年 9 月.

- [98] O. Jahn, R. Möhring, R. Schulz, 和 N. Stier-Moses. 具有拥塞网络中用户约束的交通流系统最优路由. 运筹学, 53:600–616, 2005.

- [99] R. Jensen. 经典混沌. 美国科学家, 75:168–181, 1987.

- [100] S. Johansen 和 S. Stidham. 随机输入-输出系统到达控制. 应用概率进展, 12:972–999, 1980.

- [101] R. Johari 和 J. Tsitsiklis. 网络资源分配博弈中的效率损失. 运筹学数学, 29:407–435, 2004.

- [102] E. Kalai, M. Kamien, 和 M. Rubinovich. 竞争环境中的最优服务速度. 管理科学, 38:1154–1163, 1992.

- [103] F. Kelly. 可逆性与随机网络. 约翰·威利, 奇切斯特, 纽约, 1979.





- [104] F. Kelly. 网络路由. 哲学汇刊·皇家学会, A系列, 337:343-367, 1991.

- [105] F. Kelly. 弹性流量的计费与速率控制. 欧洲电信汇刊, 8:33-37, 1997.

- [106] F. Kelly. 自管理互联网模型. 伦敦皇家学会哲学汇刊, 358:2335-2348, 2000.

- [107] F. Kelly. 互联网的数学建模. 在 B. Enquist 和 W. Schmid (编), 《数学无限：2001及以后》, 第 685-702 页, 柏林, 2001. Springer-Verlag.

- [108] F. Kelly. 端到端拥塞控制的公平性与稳定性. 欧洲控制期刊, 9:159-176, 2003.

- [109] F. Kelly, A. Maulloo, 和 D. Tan. 通信网络中的速率控制：影子价格、比例公平性与稳定性. 运筹学会期刊, 49:237-252, 1998.

- [110] Y. Kim 和 M. Maminno. M/G/1 排队系统的最优兼容激励定价. 运筹学快报, 31:459-461, 2003.

- [111] M. Kitaev 和 V. Rykov. 受控排队系统. CRC Press, 博卡拉顿, 佛罗里达州, 1995.

- [112] L. Kleinrock. 排队位置的最优贿赂. 运筹学, 15:304-318, 1967.

- [113] L. Kleinrock. 排队系统 第 I 和 II 卷. Wiley Intersciences, 纽约, 1975.

- [114] L. Kleinrock. 计算机通信中概率问题的功率与经验法则. 在 国际通信会议论文集, 第 43 卷, 第 1-10 页, 1979.

- [115] N. Kundsen. 具有一般成本-收益结构的多服务器排队系统中的个人与社会优化. 计量经济学, 40:515-528, 1972.

- [116] E. Koenigsberg. 寡头垄断与买方合作社的随机模型：调度员与经纪人建模. 技术报告, 加州大学伯克利分校商学院, 提交给管理科学, 1980.

- [117] E. Koenigsberg. 寡头垄断中的不确定性、产能与市场份额：产品质量的随机理论. 商业期刊, 53:151-164, 1980.

- [118] E. Koenigsberg. 带弃队的排队系统：价格歧视的随机模型. RAIRO, 运筹学研究/运筹学, 19:209-219, 1985.

- [119] Y. Korilis 和 A. Lazar. 为什么流量控制很难：最优性、公平性、部分信息与延迟信息. 在 第 2 届 ORSA 电信会议论文集, 1992.

- [120] Y. Korilis 和 A. Lazar. 非合作最优流量控制中均衡的存在性. 计算机协会期刊, 42:584-613, 1995.

- [121] Y. Korilis, A. Lazar, 和 A. Orda. 非合作路由下的容量分配. IEEE 自动控制汇刊, 42:309-325, 1997.

- [122] Y. Korilis, A. Lazar, 和 A. Orda. 非合作网络中避免 Braess 悖论. 应用概率期刊, 36:211-222, 1999.

- [123] G. Latouche. M/M/1 排队系统中排队拥塞与服务器回报之间的权衡. 欧洲运筹学期刊, 4:203-214, 1978.

- [124] P. Lederer 和 L. Li. 定价、生产、调度与交货时间竞争. 运筹学, 45:407-420, 1997.

- [125] J-W. Lee, R. Mazumdar, 和 N. Shroff. 互联网多类服务的非凸优化与速率控制. IEEE/ACM 网络汇刊, 13:827–840, 2005.

- [126] D. Levhari 和 I. Luski. 双头垄断定价与等待队列. 欧洲经济评论, 11:17–35, 1978.

- [127] L. Li. 交货时间竞争中库存的作用. 管理科学, 38:182–197, 1992.

- [128] L. Li 和 Y. Yee Lee. 竞争环境中的定价与交货时间性能. 管理科学, 40:633–646, 1994.

- [129] S. Li 和 T. Başar. 非合作均衡计算的分布式算法. 自动学报, 23:523–533, 1987.

- [130] T. Li 和 Y. Yorke. 周期三意味着混沌. 美国数学月刊, 82:985–992, 1975.

- [131] S. Lippman 和 S. Stidham. 指数拥塞系统中的个人优化与社会优化. 运筹学, 25:233–247, 1977.

- [132] S. A. Lippman. 在指数排队系统优化中应用一种新装置. 运筹学, 23:687–710, 1975.

- [133] H-W. Lorenz. 非线性动态经济学与混沌运动. Springer-Verlag, 柏林, 1989.

- [134] I. Luski. 双服务器排队系统中的部分均衡. 经济研究评论, 43:519–525, 1976.

- [135] J. MacKie-Mason 和 H. Varian. 互联网定价. 在 B. Kahin 和 J. Keller (编), 公共互联网接入, 新泽西州恩格尔伍德克利夫斯, 1994. Prentice-Hall.

- [136] J. MacKie-Mason 和 H. Varian. 拥塞网络资源定价. IEEE 通信选区期刊, 13:1141–1149, 1995.

- [137] A. Mandelbaum 和 N. Shimkin. 来自不可见排队系统的合理弃队模型. 排队系统：理论与应用, 36:141–173, 2000.

- [138] M. Mandjes. 异构服务需求下的定价策略. 计算机网络, 42:231–249, 2003.

- [139] M. Marchand. 优先级定价. 管理科学, 20:1131–1140, 1974.

- [140] P. Marcotte 和 L. Wynter. 多类网络均衡问题的新视角. 交通科学, 38:282–292, 2004.

- [141] Y. Masuda 和 S. Whang. 网络服务动态定价：均衡与稳定性. 管理科学, 45:587–869, 1999.

- [142] Y. Masuda 和 S. Whang. 分散网络中的容量管理. 管理科学, 48:1628–1634, 2002.

- [143] H. Mendelson. 计算机服务定价：排队效应. 计算机协会通讯, 28:312–21, 1985.

- [144] H. Mendelson 和 S. Whang. M/M/1 排队系统的最优兼容激励优先级定价. 运筹学, 38:870–883, 1990.

- [145] I. Milchtaich. 非原子拥塞游戏中的社会最优与合作. 经济理论期刊, 114:56–87, 2004.

- [146] P. Milgrom 和 J. Roberts. 具有战略互补性的游戏中的合理性、学习与均衡. 计量经济学, 58:1255–1277, 1990.

- [147] B. Miller. 具有多个客户类别的排队奖励系统. 管理科学, 16:234–245, 1969.

- [148] B. Miller 和 A. Buckman. 成本分配与机会成本. 管理科学, 33:26-639, 1987.

- [149] J. Murdoch. 交通流的 Braess 悖论. 交通研究, 4:391-394, 1970.

- [150] A. Nagurney. 网络经济学：变分不等式方法. Kluwer Academic Publisher, 荷兰多德雷赫特, 1993.

- [151] P. Naor. 通过征收过路费调节排队长度. 计量经济学, 37:15-24, 1969.

- [152] A. Orda, N. Rom, 和 N. Shimkin. 多类通信网络中的竞争路由. IEEE/ACM 网络汇刊, 1:614-627, 1993.

- [153] V. Pareto. 政治经济学手册. Giard e Briere, 巴黎, 1909.

- [154] I. Paschalidis 和 Y. Liu. 多服务损失网络中的定价：静态定价、渐近最优性与需求替代效应. IEEE/ACM 网络汇刊, 10:425-438, 2002.

- [155] G. Perakis. 非线性与非对称成本下的无政府状态代价. 在 整数规划与组合优化, 第 3064 卷, 第 46-58 页. Springer Berlin/Heidelberg, 2004. 计算机科学讲义.

- [156] L. Perko. 微分方程与动态系统. Springer-Verlag, 纽约, 2001.

- [157] M. Pinedo 和 X. Chao. 具有制造与服务应用的运营调度. Irwin/McGraw-Hill, 纽约, 1999.

- [158] I. Ping 和 D. Retman. 服务时间竞争. RAND 经济学期刊, 25:619-634, 1994.

- [159] S. Rao 和 E. Peterson. 优先服务的最优定价. 运筹学, 46:46-56, 1998.

- [160] A. Ravid 和 E. Shlifer. 排队中用于额外服务的等待时间利用. 在 运筹学进展. Gordon and Breach Science Publisher, 1971.

- [161] J.B. Rosen. 凹 n 人博弈中均衡点的存在性与唯一性. 计量经济学, 33:520-534, 1965.

- [162] R. Rosenthal. 一类具有纯策略 Nash 均衡的博弈. 国际博弈论期刊, 2:65-67, 1973.

- [163] T. Roughgarden. 无政府状态代价与网络拓扑无关. 在 ACM 计算理论研讨会论文集, 第 34 卷, 第 428-437 页, 2002.

- [164] T. Roughgarden. 自私路由与无政府状态代价. MIT Press, 麻省剑桥, 2005.

- [165] T. Roughgarden. Braess 悖论的严重性：为自私用户设计网络很难. 计算机与系统科学期刊, 72:922-953, 2006.

- [166] T. Roughgarden 和 E. Tardos. 自私路由有多糟糕？ 计算机协会期刊, 49:236-259, 2002.

- [167] M. Rubinovitch. 慢服务器问题. 应用概率期刊, 22:205-213, 1985.

- [168] C. Rump. 拥塞服务系统中资源分配的 Nash 讨价还价方法. 运筹学快报, 2001. 审稿中.

- [169] C. Rump 和 S. Stidham. 组播网络松弛序列流量控制算法的渐近行为. 在 第 35 届 Allerton 通信、控制与计算会议论文集, 第 939-943 页, 伊利诺伊大学厄巴纳-香槟分校, 1995.





- [170] C. Rump 和 S. Stidham. 服务设施中输入定价的稳定性与混沌：对拥堵的自适应客户响应. 管理科学, 44:246-261, 1998.

- [171] C. Rump 和 S. Stidham. 多类服务网络中松弛异步流量控制算法. IIE 事务, 32:873-880, 2000.

- [172] J. Sandefur. 离散动力系统. Clarendon Press, 牛津, 英国, 1990.

- [173] A. Schulz 和 N. Stier-Moses. 交通网络中用户均衡的性能. 在 ACM-SIAM 离散算法研讨会论文集中, 第 14 卷, 第 86-87 页, 巴尔的摩, 马里兰州, 2003.

- [174] R. Serfozo. 随机游走、出生死亡过程和排队系统的最优控制. 应用概率进展, 13:61-83, 1981.

- [175] G. Shanthikumar 和 S. Xu. 多服务器排队系统中渐近最优路由与服务速率分配. 运筹学, 45:464-469, 1997.

- [176] W. Sharpe. 计算机经济学. 哥伦比亚大学出版社, 纽约, 1969.

- [177] G. Shaw. 理性预期. 圣马丁出版社, 纽约, 1984.

- [178] Y. Sheffi. 城市交通网络. 普伦蒂斯霍尔, 惠尔伍德, 新泽西州, 1985.

- [179] S. Shenker. 未来互联网的基本设计问题. IEEE 通信选区期刊, 13:1176-1188, 1995.

- [180] M. Smith. 交通均衡的存在性、唯一性与稳定性. 交通研究, 13B:295-304, 1979.

- [181] M. Sobel. 排队系统的最优运行. 在 A.B. Clarke (编), 排队论中的数学方法, 第 98 卷, 第 145-162 页, 柏林, 1974. Springer-Verlag. 经济学与数学系统讲义.

- [182] S. Stidham. 公共服务设施选址与配置的随机设计模型：第 1 部分. 技术报告, 康奈尔大学工学院环境系统工程系, 1971.

- [183] S. Stidham. GI/M/1 排队系统到达控制的社会与个体最优控制. 管理科学, 24:1598-1610, 1978.

- [184] S. Stidham. 排队系统和排队网络中准入、路由与服务的最优控制：教程综述. 在 ARO 工作坊：后勤研发中的分析与计算问题论文集中, 第 330-377 页, 1984. 乔治·华盛顿大学.

- [185] S. Stidham. 排队系统准入的最优控制. IEEE 自动控制交易, 30:705-713, 1985.

- [186] S. Stidham. 随机网络中的调度、路由与流量控制. 在 W. Fleming 和 P.L. Lions (编), 随机微分系统、随机控制理论与应用, 第 IMA-10 卷, 第 529-561 页, 纽约, 1988. Springer-Verlag.

- [187] S. Stidham. 服务设施定价与产能决策：稳定性与多个局部最优. 管理科学, 38:1121-1139, 1992.

- [188] S. Stidham. 基于竞标优先级的去中心化速率流量控制：均衡条件与稳定性. 在第 35 届 IEEE 决策与控制会议论文集中, 神户, 日本, 第 2917-2920 页, 1996.

- [189] S. Stidham. 异构用户网络中的定价与拥塞管理. IEEE 自动控制交易, 49:976-981, 2004.

- [190] S. Stidham. 单类排队网络中的无政府状态代价. 技术报告, 北卡罗来纳大学教堂山分校统计与运筹研究系, 2009.

- [191] S. Stidham 和 N. Prabhu. 排队系统的最优控制. 在 A.B. Clarke (编), 排队论中的数学方法, 第 98 卷, 第 263–294 页, 柏林, 1974. Springer-Verlag. 经济学与数学系统讲义.

- [192] D. Topkis. 格上次模函数的最小化. 运筹学, 26:305–321, 1978.

- [193] D. Topkis. 非零和 n 人次模博弈中的均衡点. SIAM 控制与优化期刊, 17:773–787, 1979.

- [194] R. Varga. 矩阵迭代分析. 普伦蒂斯霍尔, 惠尔伍德崖, 新泽西州, 2000.

- [195] A. Veltman 和 R. Hassin. 互补产品排队系统中的均衡. 排队系统：理论与应用, 50:325–342, 2005.

- [196] J. Wardrop. 道路交通研究的一些理论方面. 土木工程师学会论文集，第二部分: 1:325–378, 1952.

- [197] D. Whitley. 一维和二维离散动力系统. 伦敦数学学会通报, 15:177–217, 1983.

- [198] W. Whitt. 确定性多类排队网络中的大波动. 管理科学, 39:1020–1028, 1993.

- [199] D. D. Yao. S-模博弈及其排队应用. 排队系统：理论与应用, 21:449–475, 1995.

- [200] Z. Zhang 和 C. Douglis. 组播网络中同步与异步算法的收敛. 在 IEEE INFOCOM '91 论文集中, 第 939–943 页, 巴尔港, 佛罗里达州, 1991.

## Index

- M/GI/1, 6, 9, 61, 73, 74, 83, 87, 91, 93, 109, 110, 112, 129, 132, 133, 135, 137, 143, 146, 148, 150, 152, 153, 159–161, 163, 164, 166–168, 170, 201–203, 211, 227, 319

- M/M/1, 1, 3, 4, 6, 7, 9, 11–13, 16–21, 29, 31, 55, 58, 68, 73, 75–77, 83, 88, 95, 180, 183, 189, 200, 204, 206, 210, 224, 228, 230, 251, 256, 305, 306, 319, 322

- 可实现区域, 163, 343, 344

- 布雷斯悖论, 286, 292, 297, 315, 326

- 混沌, 83, 87, 90, 95
  - 李/约克, 90, 94, 95

- 通信网络, 3, 6, 80, 82, 107, 142, 156, 170, 279, 314, 342

- 凹, 14
  - 共同, 2, 14

- 拥堵, 3, 6, 10, 31, 45, 84, 97, 101, 108, 146, 251, 279

- 控制, 26, 81, 215, 342
  - 闭环, 2
  - 去中心化, 13
  - 动态, 2
  - 流量, 107, 140
  - 开环, 2
  - 速率, 102, 124, 153, 179, 197
  - 静态, 2, 11

- 凸
  - 共同, 14

- 决策者, 10, 46, 177, 179, 184, 185, 194, 222

- 决策变量, 1, 3, 5, 6, 13, 14, 16, 19, 30, 31, 36, 46, 84, 101, 109, 110, 122, 133, 158, 163–165

- 描述性的, 1

- 设计, 1, 81

- 设计模型, 1, 11, 24, 199, 258

- 差分方程, 86

- 动态算法, 69, 83, 109, 126, 206, 234, 244, 250, 334, 342
  - 连续时间, 101, 104, 106, 126, 334, 339
  - 离散时间, 85, 86, 98, 142
  - 稳定性, 69, 83, 87, 91, 92, 95, 97, 102, 109, 126, 142, 210, 253
    - 全局, 83
    - 局部, 83, 142

- 动态系统, 83, 87, 97

- 经济批量, 5

- 均衡, 10, 11, 19, 32, 33, 35, 43, 62, 69, 80, 83, 85, 87, 92, 94, 97, 99, 102
  - 纳什, 11, 17, 34, 48, 78, 84, 101–103, 105, 116, 119, 125, 127, 128, 135, 143, 146, 147, 160, 225, 241, 244, 274, 312, 313, 321, 322, 335, 337

- 预期
  - 自适应, 83, 85, 91, 94, 97, 107
  - 静态, 85, 88, 97, 107

- 指数平滑, 97, 99, 107

- 外部效应, 12, 19, 25, 29, 34, 71, 72, 79, 102, 114, 126, 146, 187, 200, 222, 236, 243, 284, 321, 324, 336

- 设施运营商, 10, 27, 34, 37, 53, 77, 102, 114, 122, 146, 177, 184, 196, 208, 213, 230, 249, 269, 310, 324, 333

- 固定点, 83, 86, 89, 97

- 博弈, 2, 45
  - 非原子, 47
  - 非合作, 45
  - 玩家, 45, 47
  - 策略
    - 纳什均衡, 45, 47
    - 随机, 47

- 重尾, 53, 54, 58, 66, 82, 123, 196, 238, 248, 272, 310

- 重交通, 26, 230, 305

- 间到达时间, 1, 110, 181, 251, 344

- 内部效应, 12, 25, 72, 222, 284

- 加入规则
  - 概率性, 30, 34, 37, 42, 45, 47, 53, 59
  - 奖励阈值, 46, 49

- 拉格朗日乘数, 21, 22, 221, 236, 282, 306

- 拉格朗日函数, 21, 221, 236, 282, 306

- 映射
  - 非线性, 140

- 排队网络, 2, 31, 215, 217, 225, 257, 277
  - 多类, 28, 103, 108, 114, 317, 322, 325, 327, 331, 334, 341
  - 单类, 279, 286, 291, 305, 307, 309, 311, 314

- 目标函数
  - 凸, 4, 6

- 最优性条件
  - 一阶, 2, 13, 18, 40, 102, 103, 109, 145, 171, 242, 246, 267, 294
  - 卡鲁什-库恩-塔克, 16, 17, 52, 104, 116, 130, 154, 162, 181, 196, 209, 220, 232, 283, 311, 321, 326, 332, 337, 341

- 优化
  - 类, 109, 116, 119, 125, 130, 136, 142, 160, 320, 322, 336
  - 设施, 27, 32, 35, 40, 52, 82, 105, 122, 127, 133, 146, 150, 184, 185, 194, 213, 230, 269, 307, 324, 333, 337
  - 个体, 10, 17, 23, 32, 42, 47, 61, 73, 81, 84, 98, 103, 114, 125, 129, 135, 146, 147, 159, 182, 184, 185, 199, 213, 218, 235, 250, 259, 296, 312, 319, 331, 335, 338, 339
  - 社会, 10, 16, 25, 27, 34, 51, 71, 81, 103, 106, 120, 126, 131, 144, 148, 162, 168, 183, 184, 186, 193, 199, 209, 221, 226, 238, 255, 260, 271, 282, 296, 309, 323, 336, 338, 339

- 泊松过程, 3, 10, 11, 16, 21

- 波拉克塞克-辛钦公式, 6, 9

- 幂准则, 72, 82
  - 广义, 74, 82, 142

- 价格, 83, 171
  - 全价, 31, 42, 53, 84, 101, 110, 124, 185, 218, 230, 275, 280, 284, 291, 296, 310, 318, 330

- 无政府状态代价, 297, 303, 315, 319, 327, 341

- 优先级, 59, 109, 158, 170, 171, 318
  - 竞标, 77
  - 非抢占, 112, 166
  - 抢占, 113, 167

- 规划
  - 线性, 2, 165
  - 非线性, 2, 215

- 排队规则, 1, 4, 59, 109, 163, 164
  - FIFO, 3, 7, 45, 59, 77, 109, 111, 137, 147, 150, 153, 162, 168, 170, 347
  - 优先级, 347
  - 工作保持, 4

- 串联排队, 313

- 奖励, 1, 6, 22, 47, 53, 66, 90, 92, 106, 123, 136, 143, 196, 212, 222, 238, 248, 268, 272, 310
  - 连续, 52-54
  - 确定性, 7, 13, 29, 65, 73, 81, 206, 215
  - 离散, 50, 59, 60, 62




## 参考文献

重尾, 53, 54, 58, 66, 82, 123, 196, 238, 248, 272, 310

帕累托, 54, 59

正则变化, 54

道路交通网络, 170, 279, 286, 314

鞍点, 2, 123, 131, 133, 134, 154

服务成本
- 凸, 210
- 凸, 179, 188, 255
- 线性, 13, 190, 202

服务时间, 1, 45, 77, 78, 87, 110, 129, 149, 159, 167, 181, 228, 251, 344, 345, 348, 355

社会福利, 11

驻点, 15

稳态, 1, 3, 6, 13, 15, 21, 29, 55, 67, 71, 74, 77, 83, 91, 101, 109–112, 135, 137, 152, 159, 167, 178, 183, 211, 218, 221, 226, 244, 251, 256, 264, 282, 300, 319, 339

稳定性条件, 111, 118, 159, 162

强守恒定律, 164, 171, 343, 355, 357

通行费, 13, 17, 29, 77, 84, 101, 109, 110, 124, 177, 196, 199, 206, 217, 258, 269, 274, 280, 312, 318, 334
- 类最优, 119
- 拥堵, 13, 19
- 设施最优, 27, 122
- 社会最优, 27, 29, 52, 120, 215, 236, 284, 324

权衡, 1, 6, 74, 82, 142

交通强度, 15, 149, 303

效用, 29, 38, 49, 59, 84, 99, 121, 131, 153, 158, 170, 199, 217, 236, 258, 276, 279, 283, 291, 296, 309, 317, 337
- 凹, 59, 80, 145, 153, 162
- 指数, 39
- 线性, 65, 77, 133, 134, 145, 147, 153, 154, 168, 189, 191, 195, 206, 210, 222, 224, 260, 301, 306
- 对数, 38, 76, 158
- 不可微, 42
- 非线性, 145, 153, 172
- 分段线性, 59

幂, 39

二次, 158

平方根, 157

等待成本, 1, 16, 30, 84, 110, 129, 178, 189, 218, 251, 280, 297, 318, 324
- 凸, 31, 57, 73, 104, 117, 123, 134, 181, 196, 218, 285, 321, 323, 324, 333, 338
- 线性, 3, 6, 7, 13, 29, 30, 55, 75, 80, 81, 87, 90, 93, 107, 110, 117, 129, 135, 147, 179, 191, 202, 210, 215, 228, 244, 256, 300, 300, 318, 322, 329, 338
- 对数凸, 76
- 非线性, 6
