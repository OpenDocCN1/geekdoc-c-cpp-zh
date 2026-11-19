# 优化与半微分微积分入门指南 (MPS-SIAM 优化系列)





## 致 Francis 和 Guillaume

![](img/5414775b3c1dab235750c9da1042cf00_4_0.png)

## 前言

### 一个伟大而美丽的学科

优化是指寻找、刻画和计算相对于*可行点集*的函数的*极小值*和/或*极大值*。

其早期步骤与微积分和数学分析交织在一起。微积分的最初思想以及计算极小值和极大值的规则可归功于1638年的费马。该语境下的导数概念由莱布尼茨和牛顿在近五十年后引入。因此，费马为代数函数极值所得的条件实际上被推广为f'(x) = 0的形式。随着对多元可微函数以及定义在希尔伯特空间和拓扑向量空间上的可微函数概念的引入，费马法则依然有效。优化的重要领域之一是*变分法*，它处理*泛函*（即函数的函数）的最小化/最大化。它也与*经典分析*和*泛函分析*的发展交织在一起。

但是，优化不仅仅是数学分析。运筹学、工程、管理、经济学、计算机科学和统计学中的许多决策问题被表述为数学规划，要求在约束条件下对目标函数进行最大化或最小化。此类规划1通常具有特殊结构：线性、二次、凸、非线性、半定、动态、整数、随机规划等。这是更多理论和高效算法的来源，用于计算解。随着越来越强大的计算机变得更易于访问，更大规模、更复杂的问题得以解决，从而创造了对高效计算机软件来求解*大规模系统*的需求。

为了列举一些里程碑，乘数法则的现代形式可追溯到拉格朗日2在其开创性的*《解析力学》*中于1788年提出，而*最速下降法*则源自高斯3。用于求解线性规划4问题的单纯形算法由

1此语境下的术语*规划*不指计算机编程。相反，该术语源自美国军队使用该术语来指代拟议的训练和后勤计划，这些是丹齐格当时正在研究的问题。
2约瑟夫·路易·拉格朗日伯爵（意大利语：朱塞佩·多维科·拉格朗吉亚）（1736–1813）。
3约翰·卡尔·弗里德里希·高斯（1777–1855）。
4大部分理论由列昂尼德·维塔利耶维奇·坎托罗维奇（1912–1986）于1939年引入（L. V. KANTOROVICH [1, 2]）。





乔治·丹齐格$^5$和对偶理论均由约翰·冯·诺依曼$^6$于1947年发展。不等式约束问题的必要条件最早发表于威廉·卡鲁什1939年的硕士论文中，尽管它们是在哈罗德·W·库恩和阿尔伯特·W·塔克1951年的一篇开创性会议论文之后才闻名的。

## 本书的目标读者与目的

本书旨在作为数学、物理、工程、经济学及其他具有数学分析和线性代数基础知识的本科生一学期课程的教材。它有意仅限于属于有限维空间的变量的优化问题。这就是我们所说的 _有限维优化_。它提供了较为浅显的阐述，将与变分法相关的泛函分析技术问题推迟到研究生阶段。有用的背景材料已添加到第一章末尾，以使本书自包含。本书也可用于一年级研究生课程，或作为其他教材的伴读。

由于限于一学期，必须做出取舍。本书涵盖了优化的经典主题，强调半微分微积分，同时保持在本科生可理解的水平。在编写本书过程中，一些材料被添加到了原始讲义中。对于一学期的基础课程，以黑色三角形 $\blacktriangleright$ 开头的章节和小节可以跳过。本书的结构使得基础课程只需要非常基础的分析概念以及易于非数学家作为其初等一维微积分扩展理解的 Hadamard 半微分。添加的材料使本书更加有趣，并提供了与 _凸分析_ 以及在较小程度上与 _次微分_ 的联系。然而，本书并不声称要涵盖一切。添加的材料在数学上并不更困难，因为它仅在下半微分和上半微分的定义中涉及更多的 _下极限_ 和 _上极限_，但对于基础本科课程来说可能过多。

作为不可微优化的初步介绍，_半微分_ 已被优先于 _次微分_$^7$，后者需要良好的集合值分析掌握。重点将放在 Hadamard 半可微$^8$ 函数上，其产生的半微分微积分保留了经典微积分的所有良好特性，包括经典的链式法则。连续凸函数和半凸函数是 Hadamard 半可微的，并且可以获得关于参数的极值半微分的显式表达式。因此，它对大多数不可微优化问题（包括半凸或半凹问题）效果良好。Hadamard 半微分微积分确实扩展到定义在微分流形和群上的函数，这些函数自然出现在关于形状或几何$^9$的优化问题中。

$^5$乔治·伯纳德·丹齐格（1914–2005）（G. B. DANTZIG [1, 3]）。
$^6$约翰·冯·诺依曼（1903–1957）。
$^7$关于基于次微分和广义梯度的有限维优化的处理，读者可参阅 R. T. ROCKAFELLAR [1] 和 F. H. CLARKE [2] 的开创性著作，以及 J. M. BORWEIN 和 A. S. LEWIS [1] 的较新著作。
$^8$Hadamard 意义下的微分可追溯至20世纪初。我们将回溯到 J. HADAMARD [2] 1923 年和 M. FRÉCHET [3] 1937 年的原始论文。
$^9$读者可参阅 M. C. DELFOR 和 J.-P. ZOLÉSIO [1] 的著作。

本书采用定义、定理和详细证明的数学风格编写。不必通读所有证明，但认为将所有证明都收录在本书中很重要。每一章都包含大量示例和练习，以阐明并更好地理解学科材料。此外，附录 B 提供了所有练习的答案。这大大扩展了示例集并丰富了本书的理论内容。更多练习以及各个领域的应用示例可以在其他书籍中找到，例如 S. BOYD 和 L. VANDENBERGHE [1] 以及 F. BONNANS [1] 的著作。

历史评论和里程碑的目的主要是将学科置于视野中并将其定位于时间轴上。

## 编号与引用系统

方程、定理、引理、推论、定义、示例和注释的编号按章进行。当需要引用另一章时，后面总是跟着“第X章”和章号。例如，“第2章定理7.4(i)中的方程(7.5)”或“第3章第5节中的定理5.2”。定理、引理和推论的文本为斜体；定义、示例和注释的文本为正常字形，并以方形 □ 结束。这使得可以美观地强调某些词，尤其是在定义中。参考文献按作者字母顺序排列。对于每位作者或合著者组，都有从 [1] 开始的方括号编号。对单作者条目的引用形式为 J. HADAMARD [2]，对多合著者条目的引用形式为 H. W. KUHN 和 A. W. TUCKER [1]。某些章节中使用了带框的公式或陈述，用于两个不同的目的。首先，它们强调某些重要的定义、结果或恒等式；其次，在某些定理、引理或推论的长证明中，它们隔离出关键的中间结果，这些结果将有助于更轻松地跟随证明的后续步骤。

## 致谢

本书基于安德烈·马尼蒂乌斯（乔治·梅森大学）于1975年在蒙特利尔大学创建的一门本科课程，他编写了第一套讲义。作者于1984年重组并修改了该课程及其内容，本书是其演变的产物。

作者感谢评审员以及 MOS-SIAM 优化系列主编 Thomas Liebling 提出的非常有建设性的意见，同时也不忘那些贡献无价的学生。

米歇尔·德尔富尔

蒙特利尔，2011年5月16日

![](img/5414775b3c1dab235750c9da1042cf00_14_0.png)

## 第1章 简介

### 1 极小值与极大值

第一个目标是寻找使目标函数达到极值（最小值或最大值）的可行点存在的最弱条件。这将需要连续性、紧致性和凸性等概念，以及它们对半连续性、有界下截面或上截面和准凸性等较弱概念的松弛。当可行点集由可微约束函数指定时，对必要最优性条件进行对偶化自然导致引入拉格朗日乘数和拉格朗日函数，其未知数的数量增加了与每个约束函数相关的乘数数量。

第二个目标是表征达到极值的点。在大多数问题中，这要求目标函数可微，并且可行点集由也是可微的函数指定。否则，仍然可以通过转向半可微等较弱概念，并使用切触锥对可行点集进行局部近似，来获得极值点的表征。特别是，连续凸函数是半可微的。因此，在可行点的凸集上，连续凸目标函数的最小值可以通过使用半微分完全表征。当目标函数不是凸函数时，使用上半微分或下半微分等更弱的概念，也可以获得相当一般的必要最优性条件。

由于很少能够显式求解表征极值的方程，因此使用数值方法是自然而然的。这是一个广泛的活动领域，受到越来越强大的计算机的可用性和访问的强烈刺激。





### 2 变分法及其衍生分支

本节资料来源为 B. van Brunt，¹ J. Ferguson，² 以及 Wikipedia：变分法与优化（数学）。

微积分的最初思想以及求极小值和极大值的规则³似乎可以追溯到 1638 年的费马⁴。普遍认为，导数概念归功于 1684 年发表的莱布尼茨⁵ 以及在较长时间内发表的牛顿⁷。⁸ 因此，费马为代数函数极值所得的条件实际上已推广为 f′(x) = 0 的形式。随着雅各比引入多变量可微函数的概念，以及在希尔伯特空间和拓扑向量空间上定义的可微函数，费马和莱布尼茨的法则依然有效。三个世纪以来，它在优化理论、变分法和最优控制理论的语境中被应用、证明、调整和推广。

变分法处理泛函（即函数的函数）的最小化/最大化。此类问题最简单的例子是寻找两点之间最短曲线。在没有约束的情况下，解是两点之间的直线。然而，当曲线被约束在空间中的某个曲面上时，解就不那么明显，也不一定唯一。这样的解称为测地线。光学中的费马原理说明了此类问题：光线沿着两点之间光程最短的路径传播，光程取决于物理介质的材料。力学中同一性质的概念是最小作用原理。几个重要问题涉及多变量函数。例如，拉普拉斯方程边值问题的解满足狄利克莱原理。

根据一些历史学家的说法，变分法始于 1696 年约翰·伯努利的最速降线问题。它立即引起了雅各布·伯努利和洛皮塔尔侯爵的注意，但欧勒是第一个发展这一学科的人。他的贡献始于 1733 年，正是他的《变分法原理》为这门学科命名。1744 年，欧勒出版了他的里程碑式著作《寻找具有最大或最小性质曲线的方法，或最广义意义下等周问题的解》。⁹ 1744 年在科学院和 1746 年在普鲁士科学院宣读的两篇论文中，莫波特伊宣称了最小作用原理。

- 1. Bruce van Brunt, 《变分法》。Springer-Verlag, New York, 2004.
- 2. James Ferguson, 《变分法及其应用历史简述》，维多利亚大学，加拿大 2008 (arXiv:math/0402357).
- 3. 《寻找极大值和极小值的直接方法》，1638（参见 P. de Fermat [1]）。
- 4. 皮埃尔·德·费马 (1601–1665)。
- 5. 戈特弗里德·威廉·莱布尼茨 (1646–1716)。
- 6. 《寻找极大值和极小值及其切线的新方法，不受分数或无理数量限制，以及一种针对这些的非凡微积分类型》，载于《学术期刊》，1684 年，该期刊创刊于两年前的莱比锡。
- 7. 艾萨克·牛顿爵士 (1643–1728)。
- 8. 《流数法》完成于 1671 年，发表于 1736 年，以及《自然哲学的数学原理》，常被称为《原理》，1687 年和 1726 年（第三版）。
- 9. 《发现具有最大或最小性质曲线的方法，或最广义意义下等周问题的解》。

拉格朗日对该理论做出了广泛贡献，勒让德¹⁰ 于 1786 年奠定了极大值和极小值特征的基础。在他的开创性著作《解析力学》¹¹ 中，拉格朗日总结了自牛顿以来古典力学领域的所有工作。¹² 正是在这本书中，他以现代形式清晰地表达了乘数规则。

19 世纪，几位数学家为这一事业做出了贡献，但也许本世纪最重要的工作是魏尔特拉斯从 1870 年开始的研究。他是第一个给出最小值存在充分条件的完全正确证明的人。他关于该理论的著名课程具有划时代的意义，可以断言他是第一个将其建立在坚实无可置疑的基础上的人。1900 年公布的第 20 和第 23 个希尔伯特问题推动了进一步的发展。在 20 世纪，诺特、托内利、勒贝格和阿达马等人做出了重要贡献。莫尔斯将变分法应用于现在称为莫尔斯理论的领域。庞特里亚金、洛克福拉尔和克拉克为最优控制理论（变分法的推广）开发了新的数学工具。

在几何设计和形状优化问题中，建模、优化或控制变量不再是标量或函数的向量，而是几何对象的形状。¹³ 在这一类问题中，例如存在*高原问题*。该问题由拉格朗日于 1760 年提出，但以约瑟夫·高原命名，他对肥皂膜感兴趣，大约在 1873 年。¹⁴ 它包括在空间中寻找给定边界形状的最小面积曲面。这样的曲面在实验上容易找到，但其数学解释极其复杂。在这类问题中，我们还遇到几个识别问题，例如从二维或三维扫描材料或生物（生物特征）对象中重建和处理图像。另一个领域是*图像增强*，例如在*超大望远镜*项目中。为了处理非参数化几何对象，需要非线性和非凸空间以及*形状微积分*。

### 3 图书内容

第 2 章专门讨论实值函数极小点的存在性。引入了下半连续和上半连续的自然概念以及几种凸性概念，以放宽经典魏尔特拉斯定理（针对最小值情况）的条件。还包括一些*凸分析*的要素，例如*芬切尔-莱杰德变换*的概念、*原问题与对偶问题*以及*芬切尔对偶定理*，以及*埃克兰变分原理*及其一些后果。

第 3 章首先回顾一元和多元函数的可微性。引入了半微分的概念，特别是阿达马半微分的概念。与经典的加托¹⁵ 和弗雷切微分建立了联系。发展了一种扩展经典微积分的半微分微积分。在此框架下，有限多个阿达马半可微函数的下包络和上包络的阿达马半微分存在，且阿达马半可微函数复合的链式法则依然有效。此外，凸连续函数以及更一般的半凸函数都是阿达马半可微的。半微分的上和下概念也与半凸函数相关联。最后，我们给出了一个关于参数相关极值半可微性的相当一般的定理。它被应用于得到二次函数极值的阿达马次微分的显式表达式。本章引入的微分和半微分在最后一节中进行了总结和比较。

第 4 章侧重于通过目标函数的半可微性或微分来表征无约束或有约束极值的最优性条件。它首先考虑无约束的二阶可微函数及几个示例。特别关注对称矩阵最小和最大特征值这一典型示例。借助第 3 章的一般定理，给出了它们阿达马半微分的显式表达式。随后是可微凸目标函数和可接受点凸集的必要充分最优性条件。它特化于线性子空间、仿射子空间和原点处的凸锥。最后，给出了任意凸目标函数和任意约束集的必要充分条件，用下半微分表示。

本章第二部分给出了局部最小值的一般必要最优性条件，使用目标函数的上阿达马半可微性和可接受方向的布利扎尼切触锥。值得注意的是，如此简单的概念足以涵盖大多数所谓的不可微优化。通过引入对偶锥的概念，对该条件进行了对偶化。然后将双重必要最优性条件应用于线性规划问题，其中约束由仿射函数上的有限个等式和不等式指定。在此基础上，引入了拉格朗日函数及其与两人零和博弈以及第 2 章中芬切尔原问题和对偶问题的联系。为下一章做准备，给出了法尔卡斯引理的一般形式。这些构造和结果被扩展到二次规划问题和弗雷切可微目标函数。在本章末尾，对涉及集值函数的次微分优化进行了初步介绍。

第 5 章专门讨论可微优化，其中可接受点集由有限个可微约束函数指定。通过使用双重必要最优性条件，我们恢复了等式约束的拉格朗日乘数定理、不等式约束的卡鲁什-库恩-塔克定理，以及等式和不等式混合情况的一般定理。

### 4 经典分析中的一些背景材料

本节汇总了其他章节所需的一些经典分析基本要素的紧凑摘要。它们来自多个来源（例如，W. H. FLEMING [1]、W. RUDIN [1] 或 L. SCHWARTZ [1] 等）。微积分将在第 3 章中从头开始完整讲解，不需要任何先决知识。所需的各种凸性概念将在每个章节中介绍，但读者也可参考专业书籍，例如 F. A. VALENTINE [1]、R. T. ROCKAFELLAR [1]、L. D. BERKOVITZ [1]、S. R. LAY [1]、H. TUY [1]、S. BOYD 和 L. VANDENBERGHE [1]。





#### 4.1 最小上界和最大下界

Let \(\mathbb{R}\) denote the set of real numbers and let \(|x|\) denote the *absolute value* of \(x\). The following notation will be used for positive and strictly positive real numbers

\(\mathbb{R}_+ \stackrel{\text{def}}{=} \{x \in \mathbb{R} : x \ge 0\} \quad \text{and} \quad \mathbb{R}_{++} \stackrel{\text{def}}{=} \{x \in \mathbb{R} : x > 0\}\)

and the notation \(\overline{\mathbb{R}} = \mathbb{R} \cup \{ \pm \infty \}\) for the *extended real numbers*.

### Definition 4.1.

Let \(\emptyset \neq A \subset \mathbb{R}\).

- (a) \(b^0 \in \mathbb{R}\) is a *least upper bound* of *A* if
  - (i) \(b^0\) is an upper bound of *A* and
  - (ii) for all upper bounds *M* of *A*, we have \(b^0 \le M\).

The least upper bound \(b^0\) of *A* is unique and is denoted sup *A*. If *A* is not bounded above, set sup \(A = +\infty\).

- (b) \(b_0 \in \mathbb{R}\) is a *greatest lower bound* of *A* if
  - (i) \(b_0\) is a lower bound of *A* and
  - (ii) for all lower bounds *m* of *A*, we have \(b_0 \ge m\).

The greatest lower bound \(b_0\) of *A* is unique and is denoted inf *A*. If *A* is not bounded below, set inf \(A = -\infty\).

### Remark 4.1.

- (i) When \(A \neq \emptyset\), we always have \(-\infty \le \inf A \le \sup A \le +\infty\). By definition, \(\sup A \in \mathbb{R}\) if and only if *A* is bounded above and \(\inf A \in \mathbb{R}\) if and only if *A* is bounded below.

- (ii) When \(A = \emptyset\), we write by convention sup \(A = -\infty\) and inf \(A = +\infty\). At first sight it might be shocking to have sup *A* < inf *A*, but, from a mathematical point of view, it is the right choice since sup *A* < inf *A* if and only if \(A = \emptyset\) or, equivalently, sup \(A \ge \inf A\) if and only if \(A \neq \emptyset\).

We shall often use the following equivalent conditions.

### THEOREM 4.1.

Let \(\emptyset \neq A \subset \mathbb{R}\).

- (a) \(b^0\) is the least upper bound of *A* if and only if
  - (i) \(b^0\) is an upper bound of *A* and
  - (ii') for all *M* such that \(b^0 > M\), there exists \(x_0 \in A\) such that \(b^0 \ge x_0 > M\).

- (b) \(b_0\) is the greatest lower bound of *A* if and only if
  - (i) \(b_0\) is a lower bound of *A* and
  - (ii') for all *m* such that \(b_0 < m\), there exists \(x_0 \in A\) such that \(b_0 \le x_0 < m\).

- (c) sup \(A = +\infty\) if and only if, for all \(M \in \mathbb{R}\), there exists \(x_0 \in A\) such that \(x_0 > M\).

- (d) inf \(A = -\infty\) if and only if, for all \(m \in \mathbb{R}\), there exists \(x_0 \in A\) such that \(x_0 < m\).

#### 4.2 Euclidean Space

Most results in this book remain true in general vector spaces of functions and in groups of transformations of infinite dimension. In this book the scope is limited to vector spaces of finite dimension that will be identified with the Cartesian product \(\mathbb{R}^n\). For instance, such spaces include the space of all polynomials of degree less than or equal to \(n-1, n \ge 1\), an integer. In this section, we recall some definitions, notions, and theorems from Classical Analysis.

### 4.2.1 Cartesian Product, Balls, and Continuity

Given an integer \(n \ge 1\), let

\(\mathbb{R}^n = \underbrace{\mathbb{R} \times \cdots \times \mathbb{R}}_{n \text{ times}}\) (4.1)

be the Cartesian product of dimension \(n\) with the following notation:

an element \( x = (x_1, \dots, x_n) \in \mathbb{R}^n \) or in vectorial form \(\vec{x} = \begin{bmatrix} x_1 \\ \vdots \\ x_n \end{bmatrix}\) \
the norm \(\|x\|^e = \left[ \sum_{i=1}^n x_i^2 \right]^{1/2}\) and the inner product \( x \cdot y = \sum_{i=1}^n x_i y_i \). (4.2)

The norm will be simply written \(\|x\|\) when no confusion arises and the arrow on top of the vector \(\vec{x}\) will be often dropped. When \(n=1\), \(\|x\|_{\mathbb{R}}^e\) coincides with the absolute value \(|x|\). \(\mathbb{R}^n\) with the scalar multiplication and the addition

\(\forall \alpha \in \mathbb{R}, x \in \mathbb{R}^n, \quad \alpha x \stackrel{\text{def}}{=} (\alpha x_1, \dots, \alpha x_n) \\
\forall x, y \in \mathbb{R}^n, \quad x + y \stackrel{\text{def}}{=} (x_1 + y_1, \dots, x_n + y_n)\)

is a vector space on \(\mathbb{R}\) of dimension \(n\).

### Definition 4.2.

The canonical orthonormal basis of \(\mathbb{R}^n\) is the set \(\{e_i^n \in \mathbb{R}^n : 1 \le i \le n\}\) defined by

\((e_i^n)_j \stackrel{\text{def}}{=} \delta_{ij}, \quad \delta_{ij} \stackrel{\text{def}}{=} \begin{cases} 1, & \text{if } i = j \\ 0, & \text{if } i \neq j, \end{cases}\)

that is,

\(e_1^n = (1, 0, 0, \dots, 0, 0), \quad e_2^n = (0, 1, 0, \dots, 0, 0), \quad \dots, \quad e_n^n = (0, 0, 0, \dots, 0, 1).\)

In particular, \(e_i^n \cdot e_j^n = \delta_{ij}\).

When no confusion arises, we simply write \(\{e_i\}\) without the superscript \(n\).

A Euclidean space is a vector space \( E \) that can be identified with \( \mathbb{R}^n \) via a linear bijection for some integer \( n \ge 1 \). For instance, we can identify with \( \mathbb{R}^n \) the space \( P^{n-1}[0, 1] \) of polynomials of order less than or equal to \( n - 1 \) on the interval \( [0, 1] \):

\( p \mapsto (p(0), p'(0), \dots, p^{(n-1)}(0)) : P^{n-1}[0, 1] \to \mathbb{R}^n \)
\( (p_0, p_1, \dots, p_{n-1}) \mapsto p \stackrel{\text{def}}{=} \sum_{i=0}^{n-1} p_i \frac{x^i}{i!} : \mathbb{R}^n \to P^{n-1}[0, 1] \).

### 4.2.2 Open, Closed, and Compact Sets

The notions open and closed sets in \( \mathbb{R}^n \) can be defined starting from balls.

Ball at \( x \) of radius \( r > 0 \):

open \( B_r(x) = \{y \in \mathbb{R}^n : \|y - x\| < r\} \)
closed \( \overline{B_r}(x) = \{y \in \mathbb{R}^n : \|y - x\| \le r\} \).

Unit ball at 0:

open \( B = \{y \in \mathbb{R}^n : \|y\| < 1\} \), closed \( \overline{B} = \{y \in \mathbb{R}^n : \|y\| \le 1\} \).

Punched open ball at \( x \):

\( B'_r(x) = \{y \in \mathbb{R}^n : 0 < \|y - x\| < r\} \).

### Definition 4.3.

Let \( U \subset \mathbb{R}^n \).

- (i) \( a \in \mathbb{R}^n \) is an interior point of \( U \), if there exists \( r > 0 \) such that \( B_r(a) \subset U \).
- (ii) The interior of \( U \) is the set of all interior points of \( U \). It will be denoted by int \( U \). By definition int \( U \subset U \).
- (iii) \( V(x) \) is a neighborhood of \( x \) if there exists \( r > 0 \) such that \( B_r(x) \subset V(x) \).
- (iv) \( A \) is an open subset of \( \mathbb{R}^n \) if for all \( x \in A \), there exists a neighborhood \( V(x) \) of \( x \) such that \( V(x) \subset A \).
- (v) The family \( \mathcal{T} \) of all open sets in \( \mathbb{R}^n \) is called the topology on \( \mathbb{R}^n \) generated by the norm.

The topology \( \mathcal{T} \) of \( \mathbb{R}^n \) is equal to the family of all finite intersections and arbitrary unions of open balls in \( \mathbb{R}^n \).

### Definition 4.4.

- (i) A sequence \( \{x_n\} \) in \( \mathbb{R}^n \) is convergent if there exists a point \( x \in \mathbb{R}^n \) such that

  \( \forall \epsilon > 0, \exists N, \forall n > N, \quad \|x_n - x\|_{\mathbb{R}^n} < \epsilon \).

  The point \( x \) is unique and called the limit point of \( \{x_n\} \).

- (ii) \(\{x_n\}\) in \(\mathbb{R}^n\) is a *Cauchy sequence* if \(\forall \varepsilon > 0, \exists N, \forall n, m > N, \quad \|x_n - x_m\|_{\mathbb{R}^n} < \varepsilon\). \(\square\)

A convergent sequence is a Cauchy sequence. All Cauchy sequences in \(\mathbb{R}^n\) are convergent to points in \(\mathbb{R}^n\). We say that the space \(\mathbb{R}^n\) is *complete* for the topology \(\mathcal{T}\). The notions of *limit point* and *closed set* can be specified in several ways. We do it via the notions of accumulation point and isolated point.

### Definition 4.5.

Let \( U \) be a subset of \(\mathbb{R}^n\).

- (i) \( a \in U \) is an *isolated point* of \( U \) if there exists \( r > 0 \) such that \( B'_r(a) \cap U = \varnothing \).
- (ii) \( a \in \mathbb{R}^n \) is an *accumulation point* of \( U \) if \( B'_r(a) \cap U \neq \varnothing \) for all \( r > 0 \). \(\square\)

### Definition 4.6.

- (i) \( a \in \mathbb{R}^n \) is a *limit point* of \( U \) if \( B_r(a) \cap U \neq \varnothing \) for all \( r > 0 \).
- (ii) The *closure* of \( U \) is the set of all limit points of \( U \). It will be denoted \(\overline{U}\).
- (iii) \( F \) is a *closed set* if it contains all its limit points. \(\square\)

### Remark 4.2.

- (i) Equivalently, \( x \) is a *limit point* of \( U \), if, for all neighborhoods \( V(x) \) of \( x \), \( V(x) \cap U \neq \varnothing \).
- (ii) The closure of \( U \) is equal to the union of all its isolated and accumulation points. Hence \( U \subset \overline{U} \).
- (iii) The only subsets of \(\mathbb{R}^n\) that are both open and closed are \(\varnothing\) and \(\mathbb{R}^n\). \(\square\)

### Definition 4.7.

Let \( A \) and \( B \) be two subsets of \(\mathbb{R}^n\).

- (i) \( A \backslash B \stackrel{\text{def}}{=} \{x \in A : x \notin B\} \). When \( A = \mathbb{R}^n \), we write \(\complement B\) or \(\mathbb{R}^n \backslash B\) and say that \(\complement B\) is the *complement* of \( B \) in \(\mathbb{R}^n\).
- (ii) The *boundary* of \( U \subset \mathbb{R}^n \) is defined as \(\overline{U} \cap \overline{\complement U}\). It will be denoted \(\partial U\). \(\square\)

It is easy to check that \(\partial U = \overline{U} \backslash \text{int} U\), \(\overline{U} = \text{int} U \cup \partial U\), and \(\overline{\complement U} = \complement \text{int} U \cup \partial U\).

### Definition 4.8.

- (i) A family \(\{G_\alpha\}\) of open subsets of \(\mathbb{R}^n\) is an *open cover* of \( X \subset \mathbb{R}^n \) if \( X \subset \cup_\alpha G_\alpha \).
- (ii) A nonempty subset \( K \) of \(\mathbb{R}^n\) is said to be *compact* if each open covering \(\{G_\alpha\}\) of \( K \) has a finite subcover \(\{G_{\alpha_i} : 1 \le i \le k\}\). \(\square\)

### Theorem 4.2 (Heine–Borel).

Let \(\varnothing \neq U \subset \mathbb{R}^n\). \(U\) is compact if and only if \(U\) is closed and *bounded*.





在赋范向量空间 \( E \) 中，\( E \) 的紧子集 \( U \) 是闭且有界的，但反之一般不成立，除非在有限维赋范向量空间中。

**定理 4.3** (Bolzano–Weierstrass). 如果 \( U \) 是度量空间中紧集 \( K \) 的无限子集，则 \( U \) 在 \( K \) 中有一个极限点。\(^{18}\) \(^{19}\)

作为该定理的推论，我们有以下有用结果。

**定理 4.4.** 设 \( K, \emptyset \neq K \subset \mathbb{R}^n \) 为紧集。\( K \) 中的任何序列 \(\{x_n\}\) 都有一个收敛子序列 \(\{x_{n_k}\}\) 收敛到 \( K \) 的一点 \( x \)：

\(\exists \{x_{n_k}\} \text{ and } \exists x \in K \text{ such that } x_{n_k} \to x \in K.\)

#### 4.3 函数

### 4.3.1 定义与约定

设 \( n \ge 1 \) 和 \( m \ge 1 \) 为两个整数，\( f : D_f \to \mathbb{R}^m \) 为定义在 \( \mathbb{R}^n \) 的一个定义域 \( D_f \) 上的函数。由于总是可以将函数的定义从其初始定义域 \( D_f \) 任意扩展到整个 \( \mathbb{R}^n \)，我们采用以下约定。

**约定 4.1.** 本书中所有函数 \( f : D_f \subset \mathbb{R}^n \to \mathbb{R}^m \) 的定义域均为 \( D_f = \mathbb{R}^n \)。

**定义 4.9.** (i) 实变量的实值函数是函数 \( f : \mathbb{R} \to \mathbb{R} \)，多元实变量的实值函数是函数 \( f : \mathbb{R}^n \to \mathbb{R}, n \ge 2 \)。
(ii) 向量函数是某些 \( m \ge 2 \) 的函数 \( f : \mathbb{R}^n \to \mathbb{R}^m \)。

**定义 4.10.** 设 \( n \ge 1 \) 和 \( m \ge 1 \) 为两个整数。记

\(\{e_j^m \in \mathbb{R}^m : 1 \le j \le m\} \text{ and } \{e_i^n \in \mathbb{R}^n : 1 \le i \le n\}\)

分别为与 \( \mathbb{R}^m \) 和 \( \mathbb{R}^n \) 相关的标准正交基。

(i) 函数 \( A : \mathbb{R}^n \to \mathbb{R}^m \) 是线性的，如果

\(\forall x, y \in \mathbb{R}^n, \forall \alpha, \beta \in \mathbb{R}, \quad A(\alpha x + \beta y) = \alpha A(x) + \beta A(y). \quad (4.3)\)

(ii) 按照约定，与 \( A \) 相关的 \( m \times n \) 矩阵 \(\{A_{ij}\}\) 也将记作 \( A \)：

\(A_{ij} \stackrel{\text{def}}{=} e_i^m \cdot A e_j^n, \quad Ax \cdot y = \sum_{i=1}^m \sum_{j=1}^n A_{ij} x_j y_i. \quad (4.4)\)

### 4.3.2 函数的连续性

**定义 4.11.**
设 \( f : \mathbb{R}^n \to \mathbb{R}^m \)，其中 \( n \ge 1 \) 和 \( m \ge 1 \) 为两个整数。函数 \( f \) 在 \( x \in \mathbb{R}^n \) 处连续，如果 \( \forall \epsilon > 0, \exists \delta(x) > 0 \) 使得

\( \forall y \text{ 使得 } \|y - x\|_{\mathbb{R}^n} < \delta(x), \quad \|f(y) - f(x)\|_{\mathbb{R}^m} < \epsilon. \)

函数 \( f \) 在 \( U \subset \mathbb{R}^n \) 上连续，如果它在 \( U \) 的每一点处都连续。

函数 \( f : \mathbb{R}^n \to \mathbb{R}^m \) 的连续性概念可以用开球来定义。确实，该定义涉及 \( \mathbb{R}^m \) 中的开球 \( B_\epsilon(f(x)) \) 和 \( \mathbb{R}^n \) 中的开球 \( B_{\delta(x)}(x) \)。条件变为：对于每个半径 \( \epsilon > 0 \) 的开球 \( B_\epsilon(f(x)) \)，存在 \( \mathbb{R}^n \) 中的一个开球 \( B_{\delta(x)}(x) \)，使得 \( B_{\delta(x)}(x) \subset f^{-1}(B_\epsilon(f(x))) \)。这给出了以下用邻域表述的等价准则。

**定理 4.5.** 设 \( f : \mathbb{R}^n \to \mathbb{R}^m \)，其中 \( n \ge 1 \) 和 \( m \ge 1 \) 为两个整数。函数 \( f \) 在 \( x \in \mathbb{R}^n \) 处连续，当且仅当对于 \( \mathbb{R}^m \) 中 \( f(x) \) 的每个邻域 \( W \)，\( f^{-1}[W] \) 是 \( \mathbb{R}^n \) 中 \( x \) 的一个邻域。

**证明.** 对于 \( f(x) \) 的任何邻域 \( W \)，存在 \( \epsilon > 0 \) 使得 \( B_\epsilon(f(x)) \subset W \)。如果 \( f \) 在 \( x \) 处连续，则按定义，存在 \( \delta(x) > 0 \) 使得 \( B_{\delta(x)}(x) \subset f^{-1}(B_\epsilon(f(x))) \)。由于 \( f^{-1}(B_\epsilon(f(x))) \subset f^{-1}[W] \)，按定义 \( f^{-1}(B_\epsilon(f(x))) \) 确实是 \( x \) 的一个邻域。反之，对于所有 \( \epsilon > 0 \)，开球 \( B_\epsilon(f(x)) \) 是 \( f(x) \) 的一个邻域。那么 \( f^{-1}(B_\epsilon(f(x))) \) 是 \( x \) 的一个邻域。因此存在半径 \( \delta(x) > 0 \) 的开球 \( B_{\delta(x)}(x) \)，使得 \( B_{\delta(x)}(x) \subset f^{-1}(B_\epsilon(f(x))) \)。由此我们得到 \( f \) 在 \( x \) 处连续性的 \( \epsilon \)-\( \delta \) 定义。

**定理 4.6.** 线性函数 \( A : \mathbb{R}^n \to \mathbb{R}^m \) 在 \( \mathbb{R}^n \) 上连续。

**证明.** 只需对线性函数 \( A : \mathbb{R}^n \to \mathbb{R} \) 证明即可。\( \mathbb{R}^n \) 中的任何点 \( x = (x_1, \dots, x_n) \) 可以写成

\( x = \sum_{i=1}^n x_i e_i \)

并且，根据 \( A \) 的线性，

\( Ax = \sum_{i=1}^n x_i A e_i = x \cdot g, \quad g \stackrel{\text{def}}{=} \begin{bmatrix} A e_1 \\ \vdots \\ A e_n \end{bmatrix} . \)

向量 \( g \) 是唯一的。对于任何 \( \epsilon > 0 \)，取 \( \delta = \epsilon / (\|g\| + 1) \)。那么，

\( \forall y, \|y - x\| < \delta \implies \|Ay - Ax\| = \|A(y - x)\| \le \|g\| \cdot \|y - x\| \le \|g\| \|y - x\| < \|g\| \delta = \frac{\|g\|}{\|g\| + 1} \epsilon < \epsilon. \)

因此，\( A \) 在 \( \mathbb{R}^n \) 上连续。

![](img/5414775b3c1dab235750c9da1042cf00_24_0.png)

## 第2章
存在性、凸性与凸化

### 1 引言

在本章中，\(\mathbb{R}^n\) 将是赋有第1章标量积和范数(4.2)的笛卡尔积，\(f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}\) 为目标函数，\(U\) 为 \(\mathbb{R}^n\) 的非空子集。

魏尔斯特拉斯定理为 \(U\) 和 \(f\) 提供了条件，使得 \(U\) 中存在同时达到下确界 \(\inf f(U)\) 和上确界 \(\sup f(U)\) 的点：\(U\) 的紧性和 \(f\) 在 \(U\) 上的连续性。事实上，只需考虑最小化问题，因为最大化问题可以通过最小化目标函数的负值来得到。通过将分析限制在下确界上，目标函数类可以扩大到函数 \(f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}\)，且 \(U\) 上的连续性可以放宽为更弱的下半连续性概念，该概念包含许多不连续函数。当 \(U\) 闭但无界时，无穷远处的增长条件将完善结果。在没有紧性的情况下，我们还给出了Ekeland变分原理及其一些推论，例如Takakusa存在定理和Caristi不动点定理。所有结果在有限维向量空间中成立，基本思想和构造可推广到函数空间。

本章最后部分专门讨论凸性，它在最小化问题的背景下起着特殊作用。如果除了存在性之外，\(f\) 的凸性是严格的，那么最小化点是唯一的。对于凸目标函数，所有局部下确界都是全局的，因此相等。这表明应对目标函数进行凸化，并寻找凸化函数的下确界，而不是原始函数的全局下确界（原始函数可能有多个局部下确界）。这引出了Legendre、Fenchel和Rockafellar的工作，Fenchel-Legendre变换的引入，原问题和对偶问题，以及将在第4章中在线性和二次规划背景下再次讨论的Fenchel对偶定理。

### 2 魏尔斯特拉斯存在定理

\(\inf f(U)\) 有限这一事实并不能保证存在 \(U\) 中的一点 \(\alpha\) 使得 \(f(\alpha) = \inf f(U)\)，如下例所示。

### 例 2.1.

设 \( U = \mathbb{R} \)，并考虑函数

\( f(x) = 1 \text{ if } x \le 0 \text{ and } f(x) = x \text{ if } x > 0 \)

其中 \( \inf f(U) = 0 \) 且对于所有 \( x \in U = \mathbb{R} \)，\( f(x) \neq 0 \)。

将在稍后作为定理5.1证明的魏尔斯特拉斯定理在优化中是基本的。它给出了 \(U\) 和 \(f\) 关于在 \(U\) 中存在极小化点和极大化点的充分条件。

### 定理 2.1 (Weierstrass).

设 \( U \) 为 \(\mathbb{R}^n\) 的紧非空子集，\( f : U \to \mathbb{R} \) 为在 \(U\) 上连续的实值函数，

- (i) \( \exists x \in U \text{ 使得 } f(x) = \sup_{x \in U} f(x) \),
- (ii) \( \exists x \in U \text{ 使得 } f(x) = \inf_{x \in U} f(x) \).

但这稍微太强了，因为它同时给出了极小化点和极大化点的存在性。确实，没有必要同时寻求这两类点的存在性，因为上确界总可以表述为函数负值的下确界，反之亦然：\( \sup f(U) = -\inf -f(U) \)。寻找 \(f\) 在 \(U\) 中存在极小化点的条件就足够了。这样做，可以削弱连续性假设，显然对于图2.1的分段连续函数来说，连续性不是必需的，这些函数在 \([0, 1]\) 的一点处达到最小值。注意，在不连续点，我们选择给函数赋较小值而不是较大值，后者不会导致极小化点的存在。

![](img/5414775b3c1dab235750c9da1042cf00_25_0.png)

图2.1. 在 \([0, 1]\) 中具有极小化点的不连续函数。

### 3 扩展值函数的极值

\(\inf f(U)\) 和 \(\sup f(U)\) 已为实值函数定义，即 \( f(U) \subset \mathbb{R} \)。当集合 \( f(U) \) 下无界时，\(\inf f(U) = -\infty\)，当 \( f(U) \) 上无界时，\(\sup f(U) = +\infty\)（参见第1章的定义4.1和注释4.1）。





扩展实值目标函数隐含地具有有效域的想法归功于 R. T. Rockafellar$^3$ 和 J. J. Moreau$^4$。为了考虑可能在某些点上等于 $+\infty$ 或 $-\infty$ 的函数 $f : \mathbb{R}^n \to \overline{\mathbb{R}} = \mathbb{R} \cup \{ \pm \infty \}$，必须扩展 $\inf f(U)$ 和 $\sup f(U)$ 的定义。

#### 定义 3.1.

令 $f : \mathbb{R}^n \to \overline{\mathbb{R}}$ 且 $U \subset \mathbb{R}^n$。

- (i) 将 $f$ 的有效域关联起来

\(\text{dom } f \stackrel{\text{def}}{=} \left\{ x \in \mathbb{R}^n : -\infty < f(x) < +\infty \right\}. \quad (3.1)\)

它也将简单地称为 $f$ 的*域*。

- (ii) $f$ 相对于 $U$ 的下确界定义如下：

\(\inf f(U) \stackrel{\text{def}}{=} \begin{cases} +\infty, & \text{if } U = \varnothing, \\ \inf f(U), & \text{if } U \neq \varnothing \text{ and } f(U) \subset \mathbb{R}, \\ +\infty, & \text{if } U \neq \varnothing \text{ and } \forall x \in U, f(x) = +\infty, \\ -\infty, & \text{if } \exists x \in U \text{ such that } f(x) = -\infty. \end{cases}\)

我们还将使用记号 $\inf_{x \in U} f(x)$。

$f$ 相对于 $U$ 的上确界定义如下：

\(\sup f(U) \stackrel{\text{def}}{=} \begin{cases} -\infty, & \text{if } U = \varnothing, \\ \sup f(U), & \text{if } U \neq \varnothing \text{ and } f(U) \subset \mathbb{R}, \\ -\infty, & \text{if } U \neq \varnothing \text{ and } \forall x \in U, f(x) = -\infty, \\ +\infty, & \text{if } \exists x \in U \text{ such that } f(x) = +\infty. \end{cases}\)

我们还将使用记号 $\sup_{x \in U} f(x)$。

下确界和上确界构成了 $f$ 在 $U$ 上的*极值*集合。

- (iii) 当存在 $a \in U$ 使得 $f(a) = \inf f(U)$ 时，称 $f$ 在 $U$ 的某点达到其*最小值*，并记作：

\(\min f(U) \text{ or } \min_{x \in U} f(x).\)

$f$ 在 $U$ 中的所有极小点集合记为

\(\text{argmin } f(U) \stackrel{\text{def}}{=} \{a \in U : f(a) = \inf f(U)\}.\) (3.2)

当存在 $b \in U$ 使得 $f(b) = \sup f(U)$ 时，称 $f$ 在 $U$ 的某点达到其*最大值*，并记作

\(\max f(U) \text{ or } \max_{x \in U} f(x).\)

$f$ 在 $U$ 中的所有极大点集合记为

\(\text{argmax } f(U) \stackrel{\text{def}}{=} \{b \in U : f(b) = \sup f(U)\}.\) (3.3)

有了上述扩展，$\sup f(U)$ 仍可被替换为 $-\inf(-f(U))$，反之亦然，如下一个定理所示。

## 定理 3.1. 设 $f : \mathbb{R}^n \to \mathbb{R} \cup \{\pm \infty\}$ 且 $U \subseteq \mathbb{R}^n$。

\(\sup f(U) = -\inf(-f(U)) \text{ and } \text{argmax } f(U) = \text{argmin}(-f(U)).\) (3.4)

证明。若 $U = \varnothing$，则 $f(U) = \varnothing$。按惯例，$\sup f(U) = -\infty$ 且 $\inf(-f)(U) = +\infty$。故 $\sup f(U) = -\infty = -\inf(-f(U))$。

现在假设 $U \neq \varnothing$。首先排除平凡情况。若存在 $x \in U$ 使得 $f(x) = +\infty$，则 $\sup f(U) = +\infty$，$-f(x) = -\infty$，且 $\inf -f(U) = -\infty$。第二种情况是对所有 $x \in U$ 均有 $f(x) = -\infty$，这意味着 $\sup f(U) = -\infty$，且对所有 $x \in U$，$-f(x) = +\infty$ 且 $\inf -f(U) = +\infty$。

最后一种情况是 $U \neq \varnothing$ 且 $f : \mathbb{R}^n \to \mathbb{R} \cup \{-\infty\}$，且存在 $x \in U$ 使得 $f(x) > -\infty$。因此 $\sup f(U) > -\infty$。

(i) 假设 $b^0 = \sup f(U) \in \mathbb{R}$。根据第 1 章定义 4.1，$b^0$ 是一个上界，即对所有 $x \in U$ 有 $f(x) \le b^0$，且 $f(U)$ 的所有上界 $M$ 均满足 $b^0 \le M$。因此对所有 $x \in U$ 有 $-f(x) \ge -b^0$，且 $-b^0$ 是 $-f(U) = \{-f(x) : x \in U\}$ 的一个下界。设 $m$ 为 $-f(U)$ 的一个下界。则 $-m$ 是 $f(U)$ 的一个上界，且由于 $b^0$ 是最小上界，故 $b^0 \le -m$。因此 $-b^0 \ge m$，且 $-b^0$ 是 $-f(U)$ 的最大下界。这得出 $\inf -f(U) = -b^0 = -\sup f(U)$ 以及 $\inf -f(U) = b^0 = \sup f(U)$。

(ii) 根据第 1 章备注 4.1 的惯例，情况 $b^0 = \sup f(U) = +\infty$ 对应于 $f(U)$ 无上界。因此，存在序列 $(x_n) \subset U$ 使得 $f(x_n) \to +\infty$。这意味着 $-f(x_n) \to -\infty$，因此集合 $-f(U)$ 无下界。按惯例，$\inf -f(U) = -\infty$ 且 $\sup f(U) = +\infty = -\inf -f(U)$。

引入取值为 $\pm \infty$ 的目标函数，使得可以通过引入新函数将 $f$ 相对于 $U$ 的下确界替换为对整个 $\mathbb{R}^n$ 的下确界：

\( x \mapsto f_U(x) \stackrel{\text{def}}{=} \begin{cases} f(x), & \text{if } x \in U \\ +\infty, & \text{if } x \in \mathbb{R}^n \setminus U \end{cases} : \mathbb{R}^n \to \mathbb{R} \cup \{\pm \infty\}.\) (3.5)

## 定理 3.2. 设 $U, \varnothing \neq U \subset \mathbb{R}^n$ 且 $f : \mathbb{R}^n \to \mathbb{R} \cup \{\pm \infty\}$。则 $\inf f(U) = \inf f_U(U) = \inf f_U(\mathbb{R}^n)$ 且 $\operatorname{argmin} f(U) = U \cap \operatorname{argmin} f_U(\mathbb{R}^n)$。

若此外 $\inf f(U) < +\infty$，则 $\operatorname{argmin} f(U) = \operatorname{argmin} f_U(\mathbb{R}^n)$。

证明。按定义，对所有 $x \in \mathbb{R}^n$ 有 $f(x) \le f_U(x)$，且 $\inf f(U) = \inf f_U(U) \ge \inf f_U(\mathbb{R}^n)$。

若 $\inf f_U(\mathbb{R}^n) = +\infty$，则平等显然成立。若 $m \stackrel{\text{def}}{=} \inf f_U(\mathbb{R}^n) \in \mathbb{R}$，则对所有 $n \in \mathbb{N}$，存在 $x_n \in \mathbb{R}^n$ 使得 $m + \frac{1}{n} > f_U(x_n) \ge m$。

由于 $f_U(x_n)$ 有限，故 $x_n \in U$ 且 $f_U(x_n) = f(x_n)$。因此 $\inf f(U) \ge m > f(x_n) - \frac{1}{n} \ge \inf f(U) - \frac{1}{n}$。

令 $n \to \infty$，得等式。

由于 $\inf f(U) = \inf f_U(U) = \inf f_U(\mathbb{R}^n)$ 且 $U \subset \mathbb{R}^n$，故 $\operatorname{argmin} f(U) = \operatorname{argmin} f_U(U) \subset \operatorname{argmin} f_U(\mathbb{R}^n)$。若此外 $\inf f(U) < +\infty$，则按 $f_U$ 的定义，$\operatorname{argmin} f_U(\mathbb{R}^n) \subset \operatorname{argmin} f_U(U) = \operatorname{argmin} f(U)$。

## 备注 3.1. 对于上确界，通过考虑函数 $f^U(x) \stackrel{\text{def}}{=} \begin{cases} f(x), & \text{if } x \in U \\ -\infty, & \text{if } x \in \mathbb{R}^n \setminus U \end{cases} = -(-f)_U(x)$ 将 $f$ 扩展为 $-\infty$。

对于下确界，有两种平凡情况：(i) 存在 $x \in U$ 使得 $f(x) = -\infty$，这导致 $\inf f_U(\mathbb{R}^n) = \inf f(U) = -\infty$ 且 $x \in \operatorname{argmin} f(U)$；(ii) 对所有 $x \in U$ 有 $f(x) = +\infty$，这导致 $\inf f_U(\mathbb{R}^n) = \inf f(U) = +\infty$ 且 $\operatorname{argmin} f(U) = U$。

为了排除下确界的情况 (i) 和 (ii)，我们引入了下确界的正则函数概念，这是凸函数正则函数概念的自然推广（参见 R. T. Rockafellar [1]）。$f$ 的上确界的正则函数的对偶概念是通过考虑 $-f$ 的下确界的正则函数得到的。

## 定义 3.2. 设 $f : \mathbb{R}^n \to \mathbb{R} \cup \{\pm \infty\}$。

- (i) 称 $f$ 为下确界正则，如果
  - (a) 对所有 $x \in \mathbb{R}^n$，$f(x) > -\infty$ 且
  - (b) 存在 $x \in \mathbb{R}^n$ 使得 $f(x) < +\infty$。

这等价于 $f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ 且 $\text{dom } f \neq \emptyset$。

- (ii) 称 $f$ 为上确界正则，如果
  - (a) 对所有 $x \in \mathbb{R}^n$，$f(x) < +\infty$ 且
  - (b) 存在 $x \in \mathbb{R}^n$ 使得 $f(x) > -\infty$。

这等价于 $f : \mathbb{R}^n \to \mathbb{R} \cup \{-\infty\}$ 且 $\text{dom } f \neq \emptyset$。

当不会引起混淆时，我们将简单地说该函数是正则的。

另一种平凡情况发生在 $\text{dom } f$ 是单点集时；即函数 $f$ 仅在一点处取有限值。

### 4 下半连续与上半连续

为了考虑不连续函数的下确界，我们通过将连续性分解为两个较弱的概念来削弱连续性的概念。

回顾，实值函数 $f : \mathbb{R}^n \to \mathbb{R}$ 在 $a \in \mathbb{R}^n$ 处连续，当且仅当

\( \forall \epsilon > 0, \exists \delta > 0 \text{ such that } \forall x \in B_\delta(a), |f(x) - f(a)| < \epsilon. \) (4.1)

半径为 $\delta > 0$ 的开球 $B_\delta(a)$ 是 $a$ 的一个邻域。令 $V(a) = B_\delta(a)$，对 $f$ 的条件产生以下两个条件：

\( \forall x \in V(a), -\epsilon < f(x) - f(a) \Rightarrow f(a) - \epsilon < f(x) \)
\( \forall x \in V(a), f(x) - f(a) < \epsilon \Rightarrow f(x) < f(a) + \epsilon. \) (4.2)

第一个条件表示 $f(a)$ 低于 $x \to a$ 时 $f(x)$ 的所有极限点，而第二个条件表示 $f(a)$ 高于它们，从而得到连续性分解为下半连续性和上半连续性。

## 定义 4.1。

- (i) $f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ 在 $a \in \mathbb{R}^n$ 处下半连续，当且仅当

  \( \forall h < f(a), \exists \text{ a neighborhood } V(a) \text{ of } a \text{ such that } \forall x \in V(a), h < f(x). \) (4.3)

  若 $f$ 在 $U \subset \mathbb{R}^n$ 的每一点处均下半连续，则称 $f$ 在 $U$ 上下半连续。按惯例，恒等于 $-\infty$ 的函数是下半连续的。

- (ii) $f : \mathbb{R}^n \to \mathbb{R} \cup \{-\infty\}$ 在 $a \in \mathbb{R}^n$ 处上半连续，当且仅当

  \( \forall k > f(a), \exists \text{ a neighborhood } V(a) \text{ of } a \text{ such that } \forall x \in V(a), k > f(x). \) (4.4)

  若 $f$ 在 $U \subset \mathbb{R}^n$ 的每一点处均上半连续，则称 $f$ 在 $U$ 上上半连续。按惯例，恒等于 $+\infty$ 的函数是上半连续的。

简而言之，我们将用 lsc 表示下半连续，用 usc 表示上半连续。




图 2.1 中的函数在 ]0, 1[ 上是下半连续（lsc）的。恒等于 $+\infty$ 的函数是 lsc 的，恒等于 $-\infty$ 的函数在 $\mathbb{R}^n$ 上是 usc 的。如前所述，函数 $f : \mathbb{R}^n \to \mathbb{R}$ 在点 $a \in \mathbb{R}^n$ 处的连续性定义（4.1）等价于两个条件（4.2）：第一个条件是在 $a$ 处的下半连续性，其中 $h = f(a) - \varepsilon < f(a)$；第二个条件是在 $a$ 处的上半连续性，其中 $k = f(a) + \varepsilon > f(a)$。

关于下确界和上确界，其中 $\sup f(U) = -\inf -f(U)$，$f$ 在 $x$ 处是 usc 当且仅当 $-f$ 在 $x$ 处是 lsc。因此，只需研究 lsc 函数的性质即可。

## 定理 4.1.

- (i) $f : \mathbb{R}^n \to \mathbb{R} \cup \{-\infty\}$ 在 $x$ 处是 usc 当且仅当 $-f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ 在 $x$ 处是 lsc。
- (ii) $f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ 在 $x$ 处是 lsc 当且仅当 $-f : \mathbb{R}^n \to \mathbb{R} \cup \{-\infty\}$ 在 $x$ 处是 usc。

**证明。** 由于 $f : \mathbb{R}^n \to \mathbb{R} \cup \{-\infty\}$，则 $-f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$。给定 $h < -f(x)$，则 $f(x) < -h$。由于 $f$ 在 $x$ 处是 usc，存在 $x$ 的一个邻域 $V(x)$，使得对所有 $y \in V(x)$，有 $f(y) < -h$。因此，对所有 $y \in V(x)$，有 $-f(y) > h$。按定义，$-f$ 在 $x$ 处是 lsc。逆命题的证明类似。

利用约定 $(+\infty) + (+\infty) = +\infty$，对所有 $a \in \mathbb{R}$ 有 $(+\infty) + a = +\infty$，以及对所有不等于 $0$ 的 $a \in \mathbb{R}$ 有 $(+\infty)a = (a/\|a\|)\infty$，可以轻松验证 lsc 函数的以下性质（参见练习 10.1 至 10.4）。

## 定理 4.2.

- (i) 对所有在 $a \in \mathbb{R}^n$ 处是 lsc 的 $f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ 和 $g : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$，函数

\[
(f + g)(x) \stackrel{\text{def}}{=} f(x) + g(x), \quad \forall x \in \mathbb{R}^n,
\]

在 $a$ 处是 lsc。

- (ii) 对所有 $\lambda \ge 0$ 和在 $a \in \mathbb{R}^n$ 处是 lsc 的 $f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$，函数

\[
(\lambda f)(x) \stackrel{\text{def}}{=} \begin{cases} \lambda f(x), & \text{if } \lambda > 0 \\ 0, & \text{if } \lambda = 0 \end{cases}, \quad \forall x \in \mathbb{R}^n,
\]

在 $a$ 处是 lsc。

- (iii) 给定一个函数族 $\{f_\alpha\}_{\alpha \in A}$（其中 $A$ 是可能为无限的索引集），函数 $f_\alpha : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ 在 $a \in \mathbb{R}^n$ 处是 lsc，则上包络

\[
\sup_{\alpha \in A} f_\alpha(x) \stackrel{\text{def}}{=} \sup_{\alpha \in A} f_\alpha(x), \quad x \in \mathbb{R}^n,
\]

在 $a \in \mathbb{R}^n$ 处是 lsc。

- (iv) 给定一个有限函数族 $f_i : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$，$1 \le i \le m$，在 $a \in \mathbb{R}^n$ 处是 lsc，则下包络

\[
\min_{1 \le i \le m} f_i(x) \stackrel{\text{def}}{=} \min_{1 \le i \le m} f_i(x), \quad x \in \mathbb{R}^n,
\]

在 $a \in \mathbb{R}^n$ 处是 lsc。

- (v) 给定一个函数 $f : \mathbb{R}^n \to \mathbb{R}$ 和一个点 $a \in \mathbb{R}^n$，
  \[
  f \text{ is continuous at } a \Longleftrightarrow f \text{ is lsc and usc at } a.
  \]

- (vi) 给定一个线性映射 $A : \mathbb{R}^m \to \mathbb{R}^n$ 和一个在 $Ax$ 处是 lsc 的函数 $f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$，则
  \[
  f \circ A : \mathbb{R}^m \to \mathbb{R} \cup \{+\infty\} \text{ is lsc at } x.
  \]

性质 (iv) 对于无限多个 lsc 函数的下包络不一定成立，如下例所示。

## 示例 4.1.

对每个整数 $k \ge 1$，定义连续函数

\[
f_k(x) \stackrel{\text{def}}{=} \left\{ \begin{array}{ l l }
1, & \text{if } x \in [0, 1], \\
1 - k(x - 1), & \text{if } x \in [1, 1 + 1/k], \\
0, & \text{if } x \in [1 + 1/k, 2].
\end{array} \right.
\]

可以轻松验证

\[
\inf_{k \geq 1} f_k(x) = \left\{ \begin{array}{ l l }
1, & \text{if } x \in [0, 1], \\
0, & \text{if } x \in ]1, 2].
\end{array} \right.
\]

在 $x = 1$ 处是 usc 但不是 lsc。

下半连续性（分别，上半连续性）也可以用下极限（分别，上极限）来刻画。

## 定义 4.2.

给定一个函数 $f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$（分别，$f : \mathbb{R}^n \to \mathbb{R} \cup \{-\infty\}$），

\[
\liminf_{x \rightarrow a} f(x) \stackrel{\text{def}}{=} \sup_{\varepsilon > 0} \inf_{x \neq a,\ \|x - a\| < \varepsilon} f(x) \quad \left( \text{resp., } \limsup_{x \rightarrow a} f(x) \stackrel{\text{def}}{=} \inf_{\varepsilon > 0} \sup_{x \neq a,\ \|x - a\| < \varepsilon} f(x) \right).
\]

## 定理 4.3.

$f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$（分别，$f : \mathbb{R}^n \to \mathbb{R} \cup \{-\infty\}$）在 $a$ 处是 lsc（分别，usc）当且仅当

\[
\liminf_{x \rightarrow a} f(x) \geq f(a) \quad \left( \text{resp., } \limsup_{x \rightarrow a} f(x) \leq f(a) \right).
\]

**证明。** ($\Rightarrow$) 如果 $f$ 在 $a$ 处是 lsc，则对所有 $h < f(a)$，存在 $a$ 的一个邻域 $V(a)$，使得对所有 $x \in V(a)$，有 $f(x) > h$。由于 $V(a)$ 是 $a$ 的邻域，存在一个球 $B_\varepsilon(a)$，$\varepsilon > 0$，使得 $B_\varepsilon(a) \subset V(a)$ 且

\[
\forall x \in B_\varepsilon(a), \quad f(x) > h \Rightarrow \inf_{x \in B_\varepsilon(a),\ x \neq a} f(x) \geq h \Rightarrow \sup_{\varepsilon > 0} \inf_{x \in B_\varepsilon(a),\ x \neq a} f(x) \geq h.
\]

由于该不等式对所有 $h < f(a)$ 成立，令 $h$ 趋近于 $f(a)$，可得

\[
\liminf_{x \rightarrow a} f(x) \geq f(a).
\]

($\Leftarrow$) 对所有满足 $f(a) > h$ 的 $h$，根据假设，

\[
\liminf_{x \to a} f(x) = \sup_{\epsilon > 0} \left[ \inf_{\substack{x \in B_\epsilon(a) \ x \neq a}} f(x) \right] \ge f(a) > h.
\]

根据上确界的定义，对于该 $h$，存在 $\epsilon > 0$ 使得

\[
\sup_{\epsilon > 0} \left[ \inf_{\substack{x \in B_\epsilon(a) \ x \neq a}} f(x) \right] \ge \inf_{\substack{x \in B_\epsilon(a) \ x \neq a}} f(x) > h \implies \forall x \in B_\epsilon(a), f(x) > h.
\]

由于 $B_\epsilon(a)$ 是 $a$ 的邻域，$f$ 在 $a$ 处是 lsc。

作为推论，我们有关于上图的以下刻画。

## 引理 4.1.

$f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ 在 $\mathbb{R}^n$ 上是 lsc 当且仅当 $f$ 的上图，

\[
\text{epi } f \stackrel{\text{def}}{=} \{ (x, \mu) \in \mathbb{R}^n \times \mathbb{R} : x \in \text{dom } f \text{ and } \mu \ge f(x) \}, \tag{4.5}
\]

在 $\mathbb{R}^n \times \mathbb{R}$ 中是闭集。上图 $\text{epi } f$ 非空当且仅当 $\text{dom } f \neq \emptyset$，即当 $f$ 对于下确界是适当的时。

## 注记 4.1.

lsc 函数的有效定义域 $\text{dom } f$ 不一定是闭集，如函数 $f(x) = 1/|x|$（当 $x \neq 0$）和 $+\infty$（当 $x = 0$）的例子所示，其中 $\text{dom } f = \mathbb{R} \setminus \{0\}$。

**证明。** 如果 $f$ 在 $\mathbb{R}^n$ 上是 lsc，考虑一个柯西序列 $(x_n, \mu_n) \in \text{epi } f$。按定义，$\mu_n \ge f(x_n)$ 且存在 $(x, \mu) \in \mathbb{R}^n \times \mathbb{R}$ 使得 $x_n \to x$ 和 $\mu_n \to \mu$。由于 $f$ 在 $\mathbb{R}^n$ 上是 lsc，

\[
\mu = \lim \mu_n = \liminf_{n \to \infty} \mu_n \ge \liminf_{n \to \infty} f(x_n) \ge f(x)
\]

且 $(x, \mu) \in \text{epi } f$。因此，$f$ 的上图在 $\mathbb{R}^n \times \mathbb{R}$ 中是闭集。反之，假设 $\text{epi } f$ 在 $\mathbb{R}^n \times \mathbb{R}$ 中是闭集。令 $x \in \mathbb{R}^n$ 且 $h < f(x)$。则点 $(x, h) \notin \text{epi } f$。因此，存在一个邻域 $W(x, h)$ 使得 $W(x, h) \cap \text{epi } f = \emptyset$。特别是，存在 $x$ 的一个邻域 $V(x)$ 使得 $V(x) \times \{h\} \subset W(x, h)$，因此对所有 $y \in V(x)$，有 $f(y) > h$，且 $f$ 在 $\mathbb{R}^n$ 上是 lsc。

我们现在给出几个关于下半连续性的刻画，为证明定理 5.1 做准备。

## 引理 4.2.

$f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ 在 $a \in \mathbb{R}^n$ 处是 lsc 当且仅当

\[
\forall h < f(a), \quad G_h \stackrel{\text{def}}{=} \{ x \in \mathbb{R}^n : f(x) > h \} \tag{4.6}
\]

是 $a$ 的一个邻域（参见图 2.2）。

**证明。** 证明直接来自定义。

![](img/5414775b3c1dab235750c9da1042cf00_33_0.png)

## 引理 4.3.

令 $f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$。以下条件等价：
(i) $f$ 在 $\mathbb{R}^n$ 上是 lsc；
(ii) 对所有 $k \in \mathbb{R}$，$G_k = \{x \in \mathbb{R}^n : f(x) > k\}$ 在 $\mathbb{R}^n$ 中是开集；
(iii) 对所有 $k \in \mathbb{R}$，$F_k = \{x \in \mathbb{R}^n : f(x) \le k\}$ 在 $\mathbb{R}^n$ 中是闭集。

**证明。** (i) $\Rightarrow$ (ii)。如果 $G_k = \varnothing$，则 $G_k$ 是开集。如果 $G_k \neq \varnothing$，则对所有 $a \in G_k$，有 $f(a) > k$，且由于 $f$ 在 $a$ 处是 lsc，存在 $a$ 的一个邻域 $V(a)$ 使得
$\forall x \in V(a), \quad f(x) > k \quad \Rightarrow \quad V(a) \subset G_k$。
因此 $a \in \text{int } G_k$ 且 $G_k$ 是开集。
(ii) $\Rightarrow$ (i)。按定义，$\mathbb{R}^n = \cup_{k \in \mathbb{R}} G_k$ 且对每个 $a \in \mathbb{R}^n$，存在 $k \in \mathbb{R}$ 使得 $k < f(a)$。特别是，$a \in G_k \neq \varnothing$。由于根据假设 $G_k$ 是开集，$G_k$ 是 $a$ 的一个邻域。最后，按 $G_k$ 的定义，对所有 $x \in G_k$，有 $f(x) > k$。选取 $V(a) = G_k$ 且始终按定义，$f$ 在 $a$ 处是 lsc，因此在 $\mathbb{R}^n$ 上是 lsc。
(ii) $\Leftarrow$ (iii) 显而易见。

要将上述引理用于仅在 $\mathbb{R}^n$ 的子集 $U$ 上（关于 $U$ 上的相对拓扑）是 lsc 的函数 $f : U \to \mathbb{R} \cup \{+\infty\}$，需要以下引理。

## 引理 4.4.

令 $U, \varnothing \neq U \subset \mathbb{R}^n$ 为闭集，并令 $f : U \to \mathbb{R} \cup \{+\infty\}$ 关于 $U$ 上的相对拓扑是 lsc。函数 $f_U$ 在 $\mathbb{R}^n$ 上是 lsc。

**证明。** 给定 $a \in \mathbb{R}^n \setminus U$，$f_U$ 在 $\mathbb{R}^n \setminus U$ 上是 lsc。确实，$V(a) = \mathbb{R}^n \setminus U$ 是一个包含 $a$ 的非空开集，因为 $U$ 是闭集。因此它是 $a$ 的一个邻域。对所有 $h < f(a) = +\infty$，
$\forall x \in V(a), \quad h < +\infty = f(x)$


并且，根据定义，\( f_U \) 在 \( \mathbb{R}^n \setminus U \) 上是下半连续的。对于所有 \( a \in U \)，\( f_U(a) = f(a) \) 且 \( f \) 在 \( U \) 上是下半连续的。因此存在 \( a \) 在 \( \mathbb{R}^n \) 中的一个邻域 \( V(a) \)，使得

\( \forall x \in V(a) \cap U, \quad h < f(x) \implies \forall x \in V(a), \quad h < f(x) \le f_U(x), \)

因为，根据构造，\( f_U(x) = +\infty \) 在 \( \mathbb{R}^n \setminus U \) 中。所以 \( f_U \) 也在 \( U \) 上是下半连续的。

## 示例 4.2.

闭子集 \( U \) 的指示函数在 \( \mathbb{R}^n \) 中，

\( I_U(x) \stackrel{\text{def}}{=} \begin{cases} 0, & \text{if } x \in U, \\ +\infty, & \text{if } x \notin U, \end{cases} \)

在 \( \mathbb{R}^n \) 上是下半连续的。事实上，对于函数 \( x \mapsto f(x) = 0 : \mathbb{R}^n \to \mathbb{R} \)，有 \( I_U = f_U \)。

为完成本节，我们引入函数 \( f \) 的“下半连续壳” \( \text{cl } f \)，采用 R. T. ROCKAFELLAR [1] 的术语，它对应于 J. EKELAND 和 R. TEMAM [1] 中 \( f \) 的下半连续正则化。

## 定义 4.3.

(i) 函数 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) 的下半连续正则化定义为所有小于等于 \( f \) 的下半连续函数的上包络：

\( \text{cl } f(x) \stackrel{\text{def}}{=} \sup_{g \text{ lsc and } g \le f \text{ on } \mathbb{R}^n} g(x). \quad (4.7) \)

如果存在 \( g \) 在 \( \mathbb{R}^n \) 上下半连续且 \( g \le f \) 在 \( \mathbb{R}^n \) 上，则 \( \text{cl } f \) 在 \( \mathbb{R}^n \) 上是下半连续的。否则，按约定设 \( \text{cl } f(x) = -\infty \)。

(ii) 函数 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{-\infty\} \) 的上半连续正则化定义为所有大于等于 \( f \) 的上半连续函数的下包络：

\( \text{cl usc } f(x) \stackrel{\text{def}}{=} \inf_{g \text{ usc and } g \ge f \text{ on } \mathbb{R}^n} g(x). \quad (4.8) \)

如果存在 \( g \) 在 \( \mathbb{R}^n \) 上上半连续且 \( f \le g \) 在 \( \mathbb{R}^n \) 上，则 \( \text{cl usc } f \) 在 \( \mathbb{R}^n \) 上是上半连续的。否则，按约定设 \( \text{cl usc } f(x) = +\infty \)。

注意，上半连续正则化的定义等价于 \( \text{cl usc } f = -\text{cl } (-f) \)。

### 5 在 U 中存在极小值点

#### 5.1 U 为紧集

我们现在可以通过将下确界问题与上确界问题分开，来削弱魏尔斯特拉斯定理（定理 2.1）的假设。

### 定理 5.1.

设 \( U, \emptyset \neq U \subset \mathbb{R}^n \) 为紧集。

(i) 如果 \( f : U \to \mathbb{R} \cup \{+\infty\} \) 在 \( U \) 上是下半连续的，则

\( \exists a \in U \text{ 使得 } f(a) = \inf f(U). \) (5.1)

如果 \( U \cap \text{dom } f \neq \emptyset \)，则 \( \inf f(U) \in \mathbb{R} \)。

(ii) 如果 \( f : U \to \mathbb{R} \cup \{-\infty\} \) 在 \( U \) 上是上半连续的，则

\( \exists b \in U \text{ 使得 } f(b) = \sup f(U). \) (5.2)

如果 \( U \cap \text{dom } f \neq \emptyset \)，则 \( \sup f(U) \in \mathbb{R} \)。

由于 \( U \) 是紧集，它是闭集，并且根据引理 4.4，\( f_U \) 在 \( \mathbb{R}^n \) 上是下半连续的，且不改变下确界，因为根据定理 3.2，\( \inf f(U) = \inf f_U(\mathbb{R}^n) \)。因此，我们可以使用一个下半连续函数 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \)。类似地，对于在闭集 \( U \) 上上半连续的 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{-\infty\} \)，备注 3.1 中公式 (3.6) 定义的函数 \( f^U \) 在 \( \mathbb{R}^n \) 上是上半连续的。

**定理 5.1 的证明。** 设 \( m = \inf f(U) \)。由于 \( U \) 是紧集，它是闭集。根据引理 4.4，与 \( f \) 相关的由 (3.5) 定义的函数 \( f_U \) 在 \( \mathbb{R}^n \) 上是下半连续的，并且根据定理 3.2，我们有 \( m = \inf f(U) = \inf f_U(U) = \inf f_U(\mathbb{R}^n) \)。

如果 \( m = +\infty \)，则 \( f \) 在 \( U \) 上恒等于 \( +\infty \)，且 \( U \) 的所有点都是极小值点。如果 \( m < +\infty \)，则对于所有实数 \( k > m \)，集合 \( F_k = \{x \in U : f(x) \le k\} = \{x \in \mathbb{R}^n : f_U(x) \le k\} \) 根据 \( f_U \) 在 \( \mathbb{R}^n \) 上的下半连续性（引理 4.3）是闭集。它也是非空的，因为根据下确界的定义，对于所有满足 \( m < k \) 的 \( k \)，存在 \( f(x) \in f(U) \) 使得 \( m = \inf f(U) \le f(x) < k \)。

由于 \( U \) 是紧集，闭子集 \( F_k \subset U \) 也是紧集。根据 \( F_k \) 的定义，\( m < k_1 \le k_2 \implies F_{k_1} \subset F_{k_2} \)，因此任何有限个集合 \( F_k \) 的族都有非空交集。

我们声称 \( \cap_{k>m} F_k \neq \emptyset \)。反证法，如果交集为空，则对于任何 \( K > m \)，\( F_K \cap \big[\cap_{m<k<K} F_k\big] = \emptyset \implies F_K \subset \mathbb{C}\big[\cap_{k>m} F_k\big] = \bigcup_{k>m} \mathbb{C}F_k \)。

因此，\( \{\mathbb{C}F_k : m < k \text{ 且 } k \neq K\} \) 是紧集 \( F_K \) 的一个开覆盖。所以，存在 \( F_K \) 的一个有限子覆盖：\( F_K \subset \bigcup_{j=1}^m \mathbb{C}F_{k_j} = \mathbb{C}\big[\cap_{j=1}^m F_{k_j}\big] \implies F_K \cap F_{k_1} \cap \cdots \cap F_{k_m} = \emptyset \)。

这与非空有限交集性质矛盾。所以任何点 \( a \in \cap_{k>m} F_k \subset U \) 属于 \( U \)，且 \( \forall k > m, f(a) \le k \implies f(a) \le m = \inf_{x \in U} f(x) \le f(a) \)。

因此 \( a \in U \) 是一个极小值点，且极小值点集 \( \text{argmin } f(U) = \cap_{k>m} F_k \)。

![](img/5414775b3c1dab235750c9da1042cf00_36_0.png)

一般来说，即使 \( f \) 是下半连续的，在 \( U \) 上的下确界也不能替换为在 \( \bar{U} \) 上的下确界。我们只有

\( \inf f(U) \ge \inf f(\bar{U}) \)

如下例所示。

### 示例 5.1（参见图 2.3）。

考虑 \( U = [-1, 1] \setminus \{0\} \) 和下半连续函数

\( f(x) = \begin{cases} 1, & \text{if } x \neq 0, \\ 0, & \text{if } x = 0. \end{cases} \)

则 \( \bar{U} = [-1, 1] \) 且

\( \inf f(U) = 1 > 0 = \inf f(\bar{U}). \)

函数 \( f \) 在 0 处不是上半连续的，因为对于 \( 1/2 > 0 = f(0) \)，集合

\( \{ x \in [-1, 1] : f(x) < 1/2 \} = \{0\} \)

不是 0 的一个邻域。

然而，我们有以下充分条件。

### 定理 5.2.

设 \( U, \emptyset \neq U \subset \mathbb{R}^n \) 且 \( f : \mathbb{R}^n \to \overline{\mathbb{R}} \) 在 \( \bar{U} \) 上是上半连续的。则

\( \inf f(U) = \inf f(\bar{U}). \)

**证明.** 由于 \( U \subset \bar{U} \)，我们有

\( \inf f(\bar{U}) \le \inf f(U). \)

由于 \( U \neq \emptyset \)，\( \inf f(\bar{U}) \) 和 \( \inf f(U) \) 都有上界。

如果 \( \inf f(U) = -\infty \)，则 \( \inf f(\bar{U}) = -\infty \) 且等式成立。如果 \( \inf f(U) \) 是有限的，假设

\( \inf f(\bar{U}) < \inf f(U). \)

根据 \( \inf f(\overline{U}) \) 的定义，存在 \( x_0 \in \overline{U} \) 使得

\( \inf f(\overline{U}) \le f(x_0) < \inf f(U). \)

由于 \( f \) 是上半连续的，存在 \( x_0 \) 的一个邻域 \( V(x_0) \) 使得

\( \forall x \in V(x_0), \quad f(x) < \inf f(U). \)

但是 \( x_0 \in \overline{U} \) 是 \( U \) 的一个极限点，且 \( V(x_0) \cap U \neq \varnothing \)。因此，存在 \( u \in U \) 使得 \( f(u) < \inf f(U) \)。这与 \( \inf f(U) \) 的定义矛盾。

#### 5.2 \( U \) 为闭集但不一定有界

根据定理 5.1，图 2.1 中的函数在 \( \mathbb{R} \) 的紧子集 \( U = [0, 1] \) 上至少有一个极小值点。然而，以目前的形式，该定理有些限制，因为它不适用于以下简单示例：

\( \inf f(\mathbb{R}^n), \quad f(x) \stackrel{\text{def}}{=} \|x\|^2, \quad x \in \mathbb{R}^n. \)

困难在于，由于 \( \mathbb{R}^n \) 不是有界的，所以它不是紧集。

#### 备注 5.1.

通读定理的证明，可以清楚地看出 \( U \) 的紧性并非真正必要。由于 \( U \) 的闭子集族 \( \{F_k : k > m\} \) 是一个“递增序列”

\( F_{k_1} \subset F_{k_2} \subset U, \quad \forall k_2 \ge k_1 > m, \)

那么，对于每个 \( \bar{k} > m \)，\( \bigcap_{k \ge \bar{k}} F_k = F_{\bar{k}} \)。因此，只需找到某个 \( \bar{k} \in \mathbb{R} \)，使得下截集 \( F_{\bar{k}} = \{x \in U : f(x) \le \bar{k}\} \) 非空且有界（因此紧\(^5\)），而无需对 \( U \) 做假设。

#### 定义 5.1.

设 \( U, \varnothing \neq U \subset \mathbb{R}^n \).

- (i) \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) 在 \( U \) 中有界下截集，如果存在 \( k \in \mathbb{R} \) 使得下截集

\( F_k = \{x \in U : f(x) \le k\} \quad (5.3) \)

非空且有界。

- (ii) \( f : \mathbb{R}^n \to \mathbb{R} \cup \{-\infty\} \) 在 \( U \) 中有界上截集，如果存在 \( k \in \mathbb{R} \) 使得上截集

\( F_k = \{x \in U : f(x) \ge k\} \quad (5.4) \)

非空且有界。

\(^5\)在有限维中，一个集合是紧集当且仅当它是闭且有界的（由海涅-博雷尔定理，第 1 章定理 4.2）。





当 \( U \) 是 \( \mathbb{R}^n \) 的非空紧子集（即有界且闭集）时，任何关于下确界适当的函数 \( f \) 在 \( U \) 上都有有界下截集。

## 定理 5.3

设 \( U, \emptyset \neq U \subset \mathbb{R}^n \) 为闭集。

- (i) 若 \( f : U \to \mathbb{R} \cup \{+\infty\} \) 在 \( U \) 上为下半连续（lsc）且在 \( U \) 上有有界下截集，则

  \(\exists a \in U \text{ 使得 } f(a) = \inf_{x \in U} f(x) \in \mathbb{R}.\) (5.5)

- (ii) 若 \( f : U \to \mathbb{R} \cup \{-\infty\} \) 在 \( U \) 上为上半连续（usc）且在 \( U \) 上有有界上截集，则

  \(\exists b \in U \text{ 使得 } f(b) = \sup_{x \in U} f(x) \in \mathbb{R}.\) (5.6)

## 示例 5.2（距离函数）

设 \( U, \emptyset \neq U \subset \mathbb{R}^n \) 为闭集。给定 \( x \in \mathbb{R}^n \)，存在 \( \hat{x} \in U \) 使得

\( d_U(x) \stackrel{\text{def}}{=} \inf_{y \in U} \|x - y\| = \|x - \hat{x}\| \) (5.7)

且

\(\forall x_1, x_2 \in \mathbb{R}^n, \quad |d_U(x_2) - d_U(x_1)| \le \|x_2 - x_1\|.\) (5.8)

为证明此点，考虑下确界

\(\inf_{y \in U} f(y), \quad f(y) \stackrel{\text{def}}{=} \|y - x\|^2.\)

函数 \( f \) 是连续的，因此在 \( \mathbb{R}^n \) 上是下半连续的。对任意 \( y_0 \in U \) 和 \( k = \|y_0 - x\|^2 \)，下截集

\( F_k \stackrel{\text{def}}{=} \left\{ y \in U : \|y - x\|^2 \le \|y_0 - x\|^2 \right\} \)

非空，因为 \( y_0 \in F_k \)，且有界，因为

\(\forall y \in F_k, \quad \|y\| \le \|x\| + \|y - x\| \le \|x\| + \|y_0 - x\| \le \|x\| + \sqrt{k}.\)

\( f \) 在 \( U \) 上有有界下截集。由定理 5.3(i)，存在极小值点 \( \hat{x} \in U \)。对所有 \( y \in U \),

\(\begin{aligned} \|x_2 - y\| \le \|x_1 - y\| + \|x_2 - x_1\| \Rightarrow \inf_{y \in U} \|x_2 - y\| \le \inf_{y \in U} \|x_1 - y\| + \|x_2 - x_1\| \\ \Rightarrow \forall x_1, x_2 \in \mathbb{R}^n, \quad d_U(x_2) - d_U(x_1) \le \|x_2 - x_1\|. \end{aligned}\)

通过交换 \( x_1 \) 和 \( x_2 \) 的角色，得到 \( |d_U(x_2) - d_U(x_1)| \le \|x_2 - x_1\| \)。

## 示例 5.3（距离函数）

设 \( U, \emptyset \neq U \subset \mathbb{R}^n \)（不一定是闭集）且 \( x \in \mathbb{R}^n \)。如同前一示例，定义

\( d_U(x) \stackrel{\text{def}}{=} \inf_{y \in U} \|x - y\| \) (5.9)

由于 \( U \subset \overline{U} \)，则 \( d_U(x) \ge d_{\overline{U}}(x) \)。然而，由于函数 \( y \mapsto \|y - x\| \) 是连续的，它是上半连续的，并由定理 5.2，\( d_U(x) = d_{\overline{U}}(x) \)。

### 5.3 无穷处的增长性质

确保函数在无界 \( U \) 上有有界下截集的一个简单条件是：当 \( \|x\| \) 的范数趋于无穷大时，函数趋于 \( +\infty \)。

### 定义 5.2

设 \( U, \varnothing \neq U \subset \mathbb{R}^n \) 在 \( \mathbb{R}^n \) 中为无界。函数 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) 在 \( U \) 中具有 *增长性质*，如果

\(\lim_{x \in U, \|x\| \to \infty} f(x) = +\infty.\)

### 定理 5.4

设 \( U, \varnothing \neq U \subset \mathbb{R}^n \) 为无界。若 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) 在 \( U \) 中具有 *增长性质*，则它在 \( U \) 中有非空下截集。

证明。我们证明存在 \( k \in \mathbb{R} \) 使得下截集 \( F_k = \{x \in U : f(x) \le k\} \) 非空且有界。由定义，\( U = \cup_{k \in \mathbb{R}} F_k \)，且由于 \( U \neq \varnothing \)，存在 \( k \in \mathbb{R} \) 使得 \( F_k \neq \varnothing \)。由增长性质，

\(\exists R(k) > 0 \text{ 使得 } \forall x \in U \text{ 且 } \|x\| > R(k), \quad f(x) > k.\)

因此，

\(F_k = \{x \in U : f(x) \le k\} \subset \{x \in U : \|x\| \le R(k)\}\)

且 \( F_k \) 非空且有界。

考虑几个通用示例。

### 示例 5.4

函数 \( f(x) = |x| \) 和 \( f(x) = x^2 \) 在 \( \mathbb{R} \) 中具有增长性质。

### 示例 5.5

函数 \( f(x) = x - b \) 在 \( \mathbb{R} \) 中不具有增长性质。取正整数序列 \( x_n = -n \)，\( n \to \infty \)。

### 示例 5.6

函数 \( f(x) = \sin x + (1+x)^2 \) 在 \( \mathbb{R} \) 中具有增长性质。确实，

\( f(x) \ge -1 + (1+x)^2 = x^2 - 2x \to +\infty \)

当 \( |x| \to \infty \) 时。

### 示例 5.7

考虑函数

\( f(x_1, x_2) = (x_1 + x_2)^2. \)

\( f \) 在 \( \mathbb{R}^2 \) 中不具有增长性质：取序列 \( ((n, -n)) \)，\( n \ge 1 \),

\( f(n, -n) = (n - n)^2 = 0 \neq +\infty. \)

然而，\( f \) 在

\( U = \{(x_1, 0) : x_1 \in \mathbb{R}\} \)

中具有增长性质，因为

\( f(x) = x_1^2 \to +\infty \)

当 \( |x_1| \) 在 \( U \) 中趋于 \( +\infty \) 时。

## 定理 5.5

给定 \( a \in \mathbb{R}^n \)，函数 \( x \mapsto f(x) = \|x - a\|^p, p \ge 1 \)，在 \( \mathbb{R}^n \) 中具有增长性质。

### 证明

对所有 \( x \neq 0 \),

\( f(x) = \|x\|^p \left\| \frac{x}{\|x\|} - \frac{a}{\|x\|} \right\|^p. \)

当 \( \|x\| \to \infty \) 时，项

\( \left\| \frac{x}{\|x\|} - \frac{a}{\|x\|} \right\| \)

趋于 1，其 \( p \) 次幂也趋于 1。对 \( p \ge 1 \)，当 \( \|x\| \) 趋于 \( +\infty \) 时，\( \|x\|^p \to +\infty \)。\( f(x) \) 的极限是两个极限的乘积。

在下一个示例中，我们使用以下技术结果。回顾，若 \( A^T = A \)，则 \( n \times n \) 矩阵为对称矩阵，其中 \( A^T \) 表示矩阵 \( A \) 的转置。

### 定义 5.3

对称矩阵 \( A \) 是正定的（resp., 半正定的），如果

\( \forall x \in \mathbb{R}^n, x \neq 0, (Ax) \cdot x > 0 \text{ (resp., } \forall x \in \mathbb{R}^n, (Ax) \cdot x \ge 0). \)

该性质将记作 \( A > 0 \) (resp., \( A \ge 0 \))。

### 引理 5.1

对称矩阵 \( A \) 是正定的，当且仅当

\( \exists \alpha > 0, \forall x \in \mathbb{R}^n, (Ax) \cdot x \ge \alpha \|x\|^2. \)

若 \( A > 0 \)，则逆矩阵 \( A^{-1} \) 存在。

### 证明

(<=) 若存在 \( \alpha > 0 \) 使得对所有 \( x \in \mathbb{R}^n \) 有 \( (Ax) \cdot x \ge \alpha \|x\|^2 \)，则

\( \forall x \in \mathbb{R}^n, x \neq 0, (Ax) \cdot x \ge \alpha \|x\|^2 > 0 \)

且 \( A > 0 \)。

(=>) 反之，若 \( A > 0 \)，则

\( \forall x \in \mathbb{R}^n, (Ax) \cdot x \ge 0. \)

假设不存在 \( \alpha > 0 \) 使得

\( \forall x \in \mathbb{R}^n, (Ax) \cdot x \ge \alpha \|x\|^2. \)

那么对每个整数 \( k > 0 \)，存在 \( x_k \) 使得

\( 0 \le Ax_k \cdot x_k < \frac{1}{k} \|x_k\|^2 \Rightarrow x_k \neq 0. \)

记号 \( A \) 既用于线性映射 \( A : \mathbb{R}^m \to \mathbb{R}^m \)，也用于其关联的 \( m \times n \) 矩阵。同样，记号 \( A^T \) 既用于线性映射 \( A^T : \mathbb{R}^m \to \mathbb{R}^n \)，也用于其关联的 \( n \times m \) 矩阵。

两边除以 \( \|x_k\|^2 \) 得

\[ 0 \le A \frac{x_k}{\|x_k\|} \cdot \frac{x_k}{\|x_k\|} < \frac{1}{k} \Rightarrow \lim_{k \to \infty} A \frac{x_k}{\|x_k\|} \cdot \frac{x_k}{\|x_k\|} = 0. \]

点 \( s_k = x_k / \|x_k\| \) 属于球面 \( S = \{x \in \mathbb{R}^n : \|x\| = 1\} \)，该球面在 \( \mathbb{R}^n \) 中是紧集。由 Bolzano-Weierstrass 定理（见第 1 章，定理 4.4），\(\{s_k\}\) 存在子序列 \(\{s_{k_l}\}\) 收敛到 \( S \) 上的一点 \( s \)：

\[ \exists s, \|s\| = 1 \text{ 使得 } 0 = \lim_{l \to \infty} A s_{k_l} \cdot s_{k_l} = A s \cdot s. \]

因此，

\[ \exists s \neq 0 \text{ 使得 } As \cdot s = 0 \Longrightarrow A \not> 0. \]

这与假设 \( A > 0 \) 矛盾，从而证明了结果。要证明 \( A \) 可逆，只需验证在 \( A > 0 \) 假设下，线性映射 \( A : \mathbb{R}^n \to \mathbb{R}^n \) 是单射，即 \( Ax = 0 \) 蕴含 \( x = 0 \)。由前一结果易见，

\[ Ax = 0 \Rightarrow 0 = Ax \cdot x \ge \alpha \|x\|^2 \Rightarrow x = 0. \quad \square \]

## 示例 5.8

设 \( A > 0 \) 为 \( n \times n \) 对称矩阵。与 \( A \) 和 \( b \in \mathbb{R}^n \) 关联如下实值函数：

\[ f(x) = \frac{1}{2}(Ax) \cdot x + b \cdot x, \quad x \in \mathbb{R}^n. \]

由引理 5.1 作用于 \( A \)，存在 \( \alpha > 0 \) 使得

\[ \forall x \in \mathbb{R}^n, \quad Ax \cdot x \ge \alpha \|x\|^2 \]

且

\[ f(x) = \frac{1}{2}(Ax) \cdot x + b \cdot x \quad \Longrightarrow \quad f(x) \ge \frac{1}{2}\alpha \|x\|^2 - \|b\| \|x\|. \]

函数 \( f \) 在 \( \mathbb{R}^n \) 中具有增长性质。由于 \( f \) 是多项式，它是连续的，且因为 \( U = \mathbb{R}^n \) 是闭集，存在极小值点。\(\square\)

## 5.4 极小值点集的一些性质

回顾，在定理 5.1 的证明中，关于函数 \( f \) 相对于 \( U \) 的下确界，极小值点集 \( \text{argmin } f(U) \) 由

\[ \text{argmin } f(U) = \bigcap_{k > m} F_k, \text{ 其中 } m = \inf f(U) \text{ 且 } F_k = \{x \in U : f(x) \le k\}. \]

给出。因此，\( \text{argmin } f(U) \) 的若干性质可从 \( F_k \) 的性质中得到。

若将向量 \( v \in \mathbb{R}^n \) 视为 \( n \times 1 \) 矩阵，则乘积 \( (Ax) \cdot x \) 可改写为三个矩阵的乘积 \( x^t Ax \)，而 \( b \cdot x \) 可写为两个矩阵的乘积 \( b^t x \)。




**定理 5.6.** 设 $U, \emptyset \neq U \subset \mathbb{R}^n$ 为闭集，且 $f : U \to \mathbb{R} \cup \{+\infty\}$ 在 $U$ 上为下半连续（lsc）。则 $\text{argmin } f(U)$ 是闭集（可能为空）。此外，若 $f$ 在 $U$ 上有有界下截集，则 $\text{argmin } f(U)$ 是紧集且非空。

**证明.** 由于 $U$ 是闭集且 $f$ 是下半连续的，(5.3) 中的下截集 $\{F_k\}$ 是闭集，且 $\text{argmin } f(U)$ 作为闭集的交集也是闭集。此外，若 $f$ 有有界下截集（存在 $k_0$ 使得 $F_{k_0}$ 非空且有界），则闭集 $F_{k_0}$ 是紧集。因此，极小点集 $\text{argmin } f(U) = \bigcap_{k>m} F_k \subset F_{k_0}$ 作为紧集 $F_{k_0}$ 的闭子集是紧集。\(\square\)

**示例 5.9.** 回到 $U, \emptyset \neq U \subset \mathbb{R}^n$ 的示例 5.2 和 5.3。给定 $x \in \mathbb{R}^n$，已证得 $d_U(x) = d_U^*(x)$ 且存在 \(\bar{x} \in \overline{U}\) 使得 \(d_U^*(x) \overset{\text{def}}{=} \inf_{y \in \overline{U}} \|x - y\| = \|x - \bar{x}\|.\) (5.10)

为建立该结果，我们考虑了连续函数 $f$ 在 $\overline{U}$ 上的距离平方下确界 \(\inf_{y \in U} f(y), \quad f(y) \overset{\text{def}}{=} \|y - x\|^2$，其中 $f$ 在 $\overline{U}$ 上有有界下截集。根据定理 5.6，$\text{argmin } f(\overline{U})$ 非空且紧。$\text{argmin } f(\overline{U})$ 的点是 $x$ 在 $\overline{U}$ 上的投影。记该集合为 $\Pi_U(x)$。若 $x \in \overline{U}$，则 $\Pi_U(x) = \{x\}$ 是单点集。\(\square\)

## 6 ▶ 埃克兰变分原理

埃克兰变分原理$^8$ 于 1974 年提出（I. EKELAND [1]），是在缺乏紧性时获得近似极小点存在性的基本工具。其主要影响在于函数空间的语境中。本节给出了有限维版本及其一些推广。

**定理 6.1.** 设 $f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}, \text{dom } f \neq \emptyset$ 为下半连续且下有界函数。则对任意 $\varepsilon > 0$，存在 $x_\varepsilon$ 使得 \(\inf_{x \in \mathbb{R}^n} f(x) \le f(x_\varepsilon) < \inf_{x \in \mathbb{R}^n} f(x) + \varepsilon\) (6.1)

且对任意 $\eta > 0$，存在 $y$ 使得 \(\|y - x_\varepsilon\| < \eta, \quad f(y) \le f(x_\varepsilon) - \frac{\varepsilon}{\eta} \|y - x_\varepsilon\|.\) (6.2)

且 \(\forall x \in \mathbb{R}^n, x \neq y, \quad f(y) < f(x) + \frac{\varepsilon}{\eta} \|y - x\|.\) (6.3)

$^8$Ivar Ekeland (1944- ).

这意味着，若 \( f(x_\epsilon) > \inf f(\mathbb{R}^n) \)，则在 $x_\epsilon$ 的任意邻域中，存在一点 $y$ 使得 \( f(y) < f(x_\epsilon) \)。

**证明.** 在定理假设下，下确界有限，且对任意 \( \varepsilon > 0 \)，存在 \( x_\epsilon \in \text{dom } f \) 使得

\(\inf_{x \in \mathbb{R}^n} f(x) \le f(x_\epsilon) < \inf_{x \in \mathbb{R}^n} f(x) + \varepsilon\)

故 \( f(x_\epsilon) \) 也是有限的。给定 \( \eta > 0 \)，考虑新的下半连续函数

\( g_{\varepsilon/\eta}(y) \stackrel{\text{def}}{=} f(y) + \frac{\varepsilon}{\eta} \|y - x_\epsilon\|. \)

下截集

\( S \stackrel{\text{def}}{=} \{z \in \mathbb{R}^n : g_{\varepsilon/\eta}(z) \le f(x_\epsilon) \} \)

非空，因为 \( x_\epsilon \in S \)，且有界，因为

\( f(z) + \frac{\varepsilon}{\eta} \|z - x_\epsilon\| \le f(x_\epsilon) \)

\(\Rightarrow \inf_{x \in \mathbb{R}^n} f(x) + \frac{\varepsilon}{\eta} \|z - x_\epsilon\| \le f(z) + \frac{\varepsilon}{\eta} \|z - x_\epsilon\| \le f(x_\epsilon)\)

\(\Rightarrow \frac{\varepsilon}{\eta} \|z - x_\epsilon\| \le f(x_\epsilon) - \inf_{x \in \mathbb{R}^n} f(x)\)

且 \( f(x_\epsilon) - \inf_{x \in \mathbb{R}^n} f(x) \ge 0 \) 是有限的。根据定理 5.3(i)，极小点集 \(\text{argmin } g_{\varepsilon/\eta}\) 非空，且根据定理 5.6，它是紧集。由于 $f$ 是下半连续的，根据定理 5.1，存在 \( y \in \text{argmin } g_{\varepsilon/\eta} \) 使得

\( f(y) = \inf_{z \in \text{argmin } g_{\varepsilon/\eta}} f(z) \)

\(\forall x \in \mathbb{R}^n, \quad f(y) + \frac{\varepsilon}{\eta} \|y - x_\epsilon\| \le f(x) + \frac{\varepsilon}{\eta} \|x - x_\epsilon\|.\)

当 \( x = x_\epsilon \) 时，

\( f(y) + \frac{\varepsilon}{\eta} \|y - x_\epsilon\| \le f(x_\epsilon) \Rightarrow f(y) \le f(x_\epsilon) - \frac{\varepsilon}{\eta} \|y - x_\epsilon\| \)

且由 $x_\epsilon$ 的定义，

\( f(y) + \frac{\varepsilon}{\eta} \|y - x_\epsilon\| \le f(x_\epsilon) < \inf_{x \in \mathbb{R}^n} f(x) + \varepsilon \le f(y) + \varepsilon \Rightarrow \|y - x_\epsilon\| < \eta. \)

考虑新函数

\( g(z) \stackrel{\text{def}}{=} f(z) + \frac{\varepsilon}{\eta} \|z - y\|. \tag{6.4} \)

9源自 J. M. Borwein 和 A. S. Lewis [1, Thm. 7.1.2, pp. 153–154] 的证明。

按定义，\(\inf_{z \in \mathbb{R}^p} g(z) \le f(y)\) 且

\[
\forall z \in \mathbb{R}^p, \quad f(z) + \frac{\varepsilon}{\eta} \|z - x_\varepsilon\| \le f(z) + \frac{\varepsilon}{\eta} \|z - y\| + \frac{\varepsilon}{\eta} \|y - x_\varepsilon\|
\]

\[
\Rightarrow f(y) + \frac{\varepsilon}{\eta} \|y - x_\varepsilon\| = \inf_{z \in \mathbb{R}^p} \left[ f(z) + \frac{\varepsilon}{\eta} \|z - x_\varepsilon\| \right]
\]

\[
\le \inf_{z \in \mathbb{R}^p} \left[ f(z) + \frac{\varepsilon}{\eta} \|z - y\| \right] + \frac{\varepsilon}{\eta} \|y - x_\varepsilon\|
\]

\[
\Rightarrow f(y) \le \inf_{z \in \mathbb{R}^p} \left[ f(z) + \frac{\varepsilon}{\eta} \|z - y\| \right] \le f(y) \quad \Rightarrow \quad f(y) = \inf_{z \in \mathbb{R}^p} \left[ f(z) + \frac{\varepsilon}{\eta} \|z - y\| \right].
\]

为完成证明，仍需表明 $y$ 是 $g$ 的唯一极小点。由构造可知，$y$ 是 $f$ 在 \(\argmin g_{\varepsilon/\eta}\) 上的全局极小点。因此，对所有 \(y' \in \argmin g_{\varepsilon/\eta}, y' \neq y\)，

\[
f(y) \le f(y') < f(y') + \frac{\varepsilon}{\eta} \|y' - y\|
\]

且对 \(y' \notin \argmin g_{\varepsilon/\eta}\)，

\[
f(y) + \frac{\varepsilon}{\eta} \|y - x_\varepsilon\| < f(y') + \frac{\varepsilon}{\eta} \|y' - x_\varepsilon\| \le f(y') + \frac{\varepsilon}{\eta} \|y' - y\| + \frac{\varepsilon}{\eta} \|y - x_\varepsilon\|
\]

\[
\Rightarrow \forall y' \notin \argmin g_{\varepsilon/\eta}, \quad f(y) < f(y') + \frac{\varepsilon}{\eta} \|y' - y\|.
\]

结合两个不等式，

\[
\forall y' \in \mathbb{R}^p, y' \neq y, \quad f(y) < f(y') + \frac{\varepsilon}{\eta} \|y' - y\|
\]

且 $y$ 是 $g$ 的唯一极小点。

埃克兰变分原理有许多有趣的推广。

**定理 6.6** (W. Takahashi [1] 存在性定理). 设 \(f : \mathbb{R}^p \to \mathbb{R} \cup \{+\infty\}, \text{dom } f \neq \emptyset\) 为下半连续且下有界函数。假设存在 \(c > 0\)，使得对每个满足 \(f(x) > \inf f(\mathbb{R}^p)\) 的 $x$，

\[
\exists z \neq x \text{ such that } f(z) \le f(x) - c \|z - x\|. \tag{6.5}
\]

则 $f$ 在 \(\mathbb{R}^p\) 上有极小点。

**证明.** 仅需对函数 \(f(x)/c\) 证明该定理，这等价于取 \(c = 1\)。反证法，假设对所有 $x$，\(f(x) > \inf f(\mathbb{R}^p)\)。根据定理假设，

\[
\exists z_x \neq x \text{ such that } f(z_x) < f(x) - \|z_x - x\|.
\]

但根据埃克兰变分原理，存在 $y$ 使得

\[
\forall x \in \mathbb{R}^p, x \neq y, \quad f(y) < f(x) + \|y - x\|
\]

（在定理中取 \(\varepsilon = 1/n\) 和 \(\eta = 1\)）。由于 \(z_y \neq y\)，

\[
f(y) < f(z_y) + \|y - z_y\| \text{ 且 } f(z_y) \le f(y) - \|z_y - y\|.
\]

这产生矛盾。

上述两个定理彼此密切相关，也与以下不动点定理相关。

**定理 6.3** (J. Caristi [1] 的不动点定理).$^{10}$ 设 $F : \mathbb{R}^n \to \mathbb{R}^n$。若存在下半连续且下有界的函数 $f : \mathbb{R}^n \to \mathbb{R}$ 使得

\[
\forall x \in \mathbb{R}^n, \quad \|x - F(x)\| \le f(x) - f(F(x)), \tag{6.6}
\]

则 $F$ 有不动点。

**证明.** 根据定理 6.1 取 \(\epsilon/\eta = 1\)，存在 $y$ 使得

\[
\forall x \in \mathbb{R}^n, x \neq y, \quad f(y) < f(x) + \|x - y\|.
\]

若 $F(y) \neq y$，则

\[
f(y) < f(F(y)) + \|F(y) - y\| \implies f(y) - f(F(y)) < \|F(y) - y\|.
\]

但根据假设，$f(y) - f(F(y)) \ge \|y - F(y)\|$，这产生矛盾。故 $F(y) = y$，且 $y$ 是 $F$ 的不动点。

**示例 6.1.**
对于收缩映射 $F$，

\[
\exists k, 0 < k < 1, \text{ 使得对所有 } x, y \in \mathbb{R}^n, \quad \|F(y) - F(x)\| \le k \|y - x\|,
\]

选取函数

\[
f(x) \stackrel{\text{def}}{=} \|x - F(x)\| / (1 - k)
\]

该函数连续且下界为 0。则

\[
\begin{aligned}
\forall x \in \mathbb{R}^n, \quad \|x - F(x)\| &= (1 - k) f(x) = f(x) - k f(x) \\
\forall x \in \mathbb{R}^n, \quad f(F(x)) &= \frac{\|F(x) - F(F(x))\|}{1 - k} \le \frac{k}{1 - k} \|x - F(x)\| = k f(x) \\
\implies \forall x \in \mathbb{R}^n, \quad \|x - F(x)\| &= (1 - k) f(x) = f(x) - k f(x) \le f(x) - f(F(x)).
\end{aligned}
\]

卡里斯蒂定理的假设得到验证。这就是班赫不动点定理。

## 7 凸性、准凸性、严格凸性与唯一性

### 7.1 凸性与凹性

将引入不同的凸性概念来讨论 $\arg\min f(U)$ 的凸性和极小点的唯一性。对于上确界，其对偶概念是凹性。至于


对于 lsc 函数，将凸性概念扩展到取值在 \(\mathbb{R} \cup \{+\infty\}\) 的函数是有利的。

## 定义 7.1.

- (i) 如果对于 \(\forall \lambda \in [0, 1], \forall x, y \in U\) 都有 \(\lambda x + (1 - \lambda)y \in U\)，则称 \(\mathbb{R}^n\) 的子集 \(U\) 为 *凸*。

By convention, \(\varnothing\) is convex.

- (ii) 设 \(U, \varnothing \neq U \subset \mathbb{R}^n\) 为凸集。若对于 \(\forall \lambda \in [0, 1], \forall x, y \in U\) 都有 \(f(\lambda x + (1 - \lambda)y) \leq \lambda f(x) + (1 - \lambda)f(y)\)，则称函数 \(f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}\) 在 \(U\) 上 *凸*。

with the convention \((+\infty) + (+\infty) = +\infty\), \((+\infty) + a = +\infty\) for all \(a \in \mathbb{R}\), and \((+\infty)a = (a/\|a\|)\infty\) for all \(a \in \mathbb{R}\) not equal to 0.

- (iii) 设 \(U, \varnothing \neq U \subset \mathbb{R}^n\) 为凸集。若 \(-f\) 在 \(U\) 上凸，则称函数 \(f : \mathbb{R}^n \to \mathbb{R} \cup \{-\infty\}\) 在 \(U\) 上 *凹*（参见图 2.4）。

- (iv) 按照惯例，恒等于 \(-\infty\) 或 \(+\infty\) 的函数既是凸的也是凹的。

![](img/5414775b3c1dab235750c9da1042cf00_46_0.png)

**图 2.4.** *凸函数和凹函数.*

The indicator function \(I_U\) and the distance function \(d_U\) for which \((d_U)_U = I_U\) are, respectively, related to the convexity of \(U\) and its closure.

## **定理 7.1.** 设 \(U \subset \mathbb{R}^n\).

- (i) 凸集 \(U\) 的内部 int \(U\) 和闭包 \(\overline{U}\) 都是凸的。

- (ii) 集合 \(U\) 是凸的当且仅当 \(I_U\) 是凸的。

- (iii) 集合 \(\overline{U}\) 是凸的当且仅当 \(d_U\) 是凸的。

- (iv) 设 \(\{U_\alpha\}_{\alpha \in A}\) 是 \(\mathbb{R}^n\) 的一个凸子集族，其中索引集 \(A\) 任意且不一定有限。则 \(U = \cap_{\alpha \in A} U_\alpha\) 是凸的。

- (v) *设 U 为满足* int \(U \neq \varnothing\) *的凸集。则* int \(\overline{U} = \overline{U}\) *。*

## 证明.

(i) 若 $U = \varnothing$，则按照惯例 \(\overline{\varnothing} = \varnothing\) 是凸的。若 \(x, y \in \overline{U}\)，则存在序列 \(\{x_n\} \subset U\) 和 \(\{y_n\} \subset U\)，使得 \(x_n \to x\) 且 \(y_n \to y\)。由 \(U\) 的凸性，对所有 \(\lambda \in [0, 1]\),

$U \ni \lambda x_n + (1 - \lambda)y_n \to \lambda x + (1 - \lambda)y.$

Thus \(\lambda x + (1 - \lambda)y \in \overline{U}\) and \(\overline{U}\) is convex.

If int $U = \varnothing$, then it is convex by convention. For $x, y \in \text{int } U$, there exists $B_\epsilon(x)$ and $B_\delta(y)$ such that $B_\epsilon(x) \subset U$ and $B_\delta(y) \subset U$ and, for all $\lambda \in [0, 1]$,

$\lambda x + (1 - \lambda)y \in \lambda B_\epsilon(x) + (1 - \lambda)B_\delta(y).$

But,

$\lambda x + (1 - \lambda)y \in B_{\min\{\epsilon, \delta\}}(\lambda x + (1 - \lambda)y) \subset \lambda B_\epsilon(x) + (1 - \lambda)B_\delta(y) \subset U$

and $\lambda x + (1 - \lambda)y \in \text{int } U.$

(ii) 若 \(U \neq \varnothing\)，则 \(I_U\) 恒等于 \(+\infty\)，按照惯例它是凸的。若 \(U \neq \varnothing\) 是凸的，则对所有 \(x, y \in U\) 和 \(\lambda \in [0, 1]\), \(\lambda x + (1 - \lambda)y \in U\) 且

$I_U(\lambda x + (1 - \lambda)y) = 0 = \lambda I_U(x) + (1 - \lambda)I_U(y) = 0.$

If either $x$ or $y$ is not in $U$, then either $I_U(x)$ or $I_U(y)$ is $+\infty$ and $\lambda I_U(x) + (1 - \lambda)I_U(y) = +\infty$, so that

$I_U(\lambda x + (1 - \lambda)y) \leq +\infty = \lambda I_U(x) + (1 - \lambda)I_U(y).$

Hence $I_U$ is convex.

Conversely, if $I_U$ is identically $+\infty$, then $U = \varnothing$ which is convex by convention. Otherwise, for all $x, y \in U$ and $\lambda \in [0, 1]$,

$0 \leq I_U(\lambda x + (1 - \lambda)y) \leq \lambda I_U(x) + (1 - \lambda)I_U(y) = 0$

and $\lambda x + (1 - \lambda)y \in U$. Hence the convexity of $U$.

(iii) 按照惯例，\(U = \varnothing\) 意味着 \(d_U(x) = -\infty\)，这也是按照惯例是凸的。对于 \(U \neq \varnothing\)。给定 \(\mathbb{R}^n\) 中的 \(x\) 和 \(y\)，存在 \(\overline{U}\) 中的 \(\bar{x}\) 和 \(\bar{y}\)，使得 \(d_U(x) = |x - \bar{x}|\) 且 \(d_U(y) = |y - \bar{y}|\)。由 \(\overline{U}\) 的凸性，对所有 \(0 \leq \lambda \leq 1\), \(\lambda \bar{x} + (1 - \lambda)\bar{y} \in \overline{U}\) 且

\(d_U(\lambda x + (1 - \lambda)y) \leq \|\lambda x + (1 - \lambda)y - (\lambda \bar{x} + (1 - \lambda)\bar{y})\| \leq \|\lambda x - \bar{x}\| + (1 - \lambda)\|y - \bar{y}\| = \lambda d_U(x) + (1 - \lambda)d_U(y)\)

and \(d_U\) is convex in \(\mathbb{R}^n\).

Conversely, if \(d_U(x) = -\infty\) for some \(x\), then, by convention, \(U = \varnothing\) which is convex, also by convention. If \(d_U\) is finite and \(d_U\) is convex, then

\(\forall \lambda \in [0, 1], \forall x, y \in \overline{U}. \quad d_U(\lambda x + (1 - \lambda)y) \leq \lambda d_U(x) + (1 - \lambda)d_U(y).\)

But $x$ and $y$ in \(\overline{U}\) imply that \(d_U(x) = d_U(y) = 0\) and hence

\(\forall \lambda \in [0, 1], \quad d_U(\lambda x + (1-\lambda)y) = 0.\)

Thus \(\lambda x + (1-\lambda)y \in \overline{U}\) and \(\overline{U}\) is convex.

(iv) 若 \(U\) 为空，则按定义 \(U\) 是凸的。若 \(U\) 非空，取

\(x \text{ and } y \in U = \cap_{\alpha \in A} U_\alpha \Rightarrow \forall \alpha \in A, \quad x \in U_\alpha, y \in U_\alpha.\)

For all $\lambda \in [0, 1]$ and by convexity of $U_\alpha$，

\(\forall \alpha \in A, \quad \lambda x + (1-\lambda)y \in U_\alpha \Rightarrow \lambda x + (1-\lambda)y \in \cap_{\alpha \in A} U_\alpha = U.\)

(v) 由于 int \(U \neq \varnothing\)，取一点 \(x \in \text{int } U\)。由凸性，对所有 \(y \in \partial U\)，线段 \([x, y] = \{\lambda x + (1-\lambda)y : 0 \le \lambda \le 1\}\) 属于 \(\overline{U}\) 且 \([x, y] = \{\lambda x + (1-\lambda)y : 0 < \lambda \le 1\} \subset \text{int } U\)。因此存在 \(\text{int } U\) 中的数列 \(y_n = x + (y-x)/(n+1)\) 趋于 \(y\)。故得证。

The following definitions will also be useful.

## 定义 7.2.

Let $U, \varnothing \neq U \subset \mathbb{R}^n$.

- (i) \(U\) 的凸包是包含 \(U\) 的 \(\mathbb{R}^n\) 的所有凸子集的交集。它记作 \(\text{co } U\).

- (ii) \(U\) 的闭凸包是包含 \(U\) 的 \(\mathbb{R}^n\) 的所有闭凸子集的交集。它记作 \(\overline{\text{co }} U\).

## 定理 7.2.

设 \(U, \varnothing \neq U \subset \mathbb{R}^n\).

- (i) \(\text{co } U\) 是凸的，且

\(\text{co } U = \left\{ \sum_{i=1}^k \lambda_i x_i : \sum_{i=1}^k \lambda_i = 1, x_i \in U, 0 \le \lambda_i \le 1, k \ge 1 \right\}.\) (7.1)

- (ii) \(\overline{\text{co }} U\) 是闭的且凸的，且

\(\overline{\text{co }} U = \overline{\text{co } U} = \text{co } \overline{U}.\) (7.2)

## 证明.

(i) 由定理 7.1(iv)，\(\text{co } U\) 作为凸集的交集是凸的。记 \(C\) 为 (7.1) 的右边。由于 \(C\) 是包含 \(U\) 的凸集，故 \(U \subset \text{co } U \subset C\)。取 \(U\) 元素的所有凸组合，得到完全包含在 \(\text{co } U\) 中的 \(C\)，故 \(\text{co } U = C\).

- (ii) 由定理 7.1(iv) 以及闭集族的交集是闭的这一事实。

The convexity of $f$ on a convex $U$ can also be characterized in terms of the convexity of $f_U$ or of its epigraph \(\text{epi } f_U\) as in the case when $f$ is lsc (see Lemma 4.1).

## 引理 7.1. (i) 若 \(f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}\) 在 \(\mathbb{R}^n\) 上凸，则 \(\text{dom } f\) 是凸的且 \(f\) 在 \(\text{dom } f\) 上凸。(ii) 若 \(f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}\) 在 \(\mathbb{R}^n\) 的凸子集 \(U\) 上凸，则 \(f_U\) 在 \(\mathbb{R}^n\) 上凸，\(\text{dom } f_U = U \cap \text{dom } f\) 是凸的，且 \(f_U\) 在 \(\text{dom } f\) 上凸。

**Proof.** (i) 对 \(x, y \in \text{dom } f\) 的任意凸组合，\(f(x) < +\infty\) 且 \(f(y) < +\infty\)，\(f(\lambda x + (1 - \lambda)y) \le \lambda f(x) + (1 - \lambda)f(y) < +\infty\)，\(\lambda x + (1 - \lambda)y \in \text{dom } f\). Thence, \(\text{dom } f\) is convex, and by definition, \(f : \text{dom } f \to \mathbb{R}\) is convex. (ii) By definition, \(\text{dom } f_U = U \cap \text{dom } f\) and as \(f_U(x) = +\infty\) outside of $U$, $f_U$ is convex on \(\mathbb{R}^n\). Finally, from part (i), \(\text{dom } f_U\) is convex.

## 定理 7.3. 设 \(U, \emptyset \neq U \subset \mathbb{R}^n\) 为凸集且 \(f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}\)。以下条件等价：

- (i) \(f\) 在 \(U\) 上凸；
- (ii) \(f_U\) 在 \(\mathbb{R}^n\) 上凸；
- (iii) epi \(f_U\) 在 \(\mathbb{R}^n \times \mathbb{R}\) 上凸。

**Proof.** (i) \(\Rightarrow\) (ii) 由引理 7.1(ii). (ii) \(\Rightarrow\) (iii) 由引理 7.1(i)，\(\text{dom } f_U\) 是凸的且 \(f_U : \text{dom } f_U \to \mathbb{R}\) 是凸的。For all \((x, \mu_x)\) and \((y, \mu_y)\) in epi \(f_U\), \(\mu_x \ge f(x)\) and \(\mu_y \ge f(y)\) and hence \(x, y \in \text{dom } f_U\). Given \(\lambda \in [0, 1]\), consider their convex combination \(\lambda(x, \mu_x) + (1 - \lambda)(y, \mu_y) = (\lambda x + (1 - \lambda)y, \lambda \mu_x + (1 - \lambda)\mu_y)\). By construction and convexity of \(f_U\), \(\lambda \mu_x + (1 - \lambda)\mu_y \ge \lambda f(x) + (1 - \lambda)f(y) \ge f(\lambda x + (1 - \lambda)y)\). Therefore, \(f(\lambda x + (1 - \lambda)y) < +\infty\), \(\lambda x + (1 - \lambda)y \in \text{dom } f_U \subset U\), and \(\lambda(x, \mu_x) + (1 - \lambda)(y, \mu_y) \in \text{epi } f_U\). So epi \(f_U\) is convex on \(\mathbb{R}^n \times \mathbb{R}\). (iii) \(\Rightarrow\) (i) By definition of \(f_U\), \(\text{dom } f_U \subset U\) and \(f_U = f\) in \(\text{dom } f_U\). Therefore, for all \(x, y \in \text{dom } f_U\), the pairs \((x, f(x))\) and \((y, f(y))\) belong to epi \(f_U\). As epi \(f_U\) is convex, \(\forall \lambda \in [0, 1]\), \(\lambda(x, f(x)) + (1 - \lambda)(y, f(y)) \in \text{epi } f_U \Rightarrow (\lambda x + (1 - \lambda)y, \lambda f(x) + (1 - \lambda)f(y)) \in \text{epi } f_U \Rightarrow \lambda f(x) + (1 - \lambda)f(y) \ge f(\lambda x + (1 - \lambda)y)\). Thence, as \(f_U(x + (1 - \lambda)y) < +\infty\), we get \(\lambda x + (1 - \lambda)y \in \text{dom } f_U\) and the convexity of \(\text{dom } f_U\). Finally, \(f_U(x + (1 - \lambda)y) = f(x + (1 - \lambda)y)\) yields \(\lambda f(x) + (1 - \lambda)f(y) \ge f(x + (1 - \lambda)y)\) and the convexity of the function \(f\) in \(\text{dom } f_U\). The convexity of \(f_U\) on the convex subset \(U \supset \text{dom } f\) is a consequence of Lemma 7.1(i). Finally, as \(f_U = f\) on \(U\), \(f\) is convex on \(U\).

Except for functions whose domain is a singleton, the convexity of a function forces its liminf to be less than or equal to its value at each point of its effective domain.

## 引理 7.2. 设 \(f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}\)，\(\text{dom } f \neq \emptyset\)，为凸函数。

- (i) 若 \(\text{dom } f = \{x_0\}\) 是单点，

\(\liminf_{y \to x} f(y) = +\infty = f(x) \text{ if } x \neq x_0 \text{ and } \liminf_{y \to x} f(y) = +\infty > f(x_0). \quad (7.3)\)





(ii) 如果 $\text{dom } f$ 不是单点集，

\[\forall x \in \mathbb{R}^n, \quad \liminf_{y \in \text{dom } f \to x} f(y) = \liminf_{y \to x} f(y) \le f(x), \quad (7.4)\]

这里的下极限是指 $\text{dom } f$ 中趋于 $x$ 的元素 $y \neq x$。

证明。若 $x \notin \text{dom } f$，则 $f(x) = +\infty$ 且 $\liminf_{y \to x} f(y) \le +\infty = f(x)$。

- (i) 若 $\text{dom } f = \{x_0\}$ 为单点集，根据下极限的定义，

\[\lim_{y \to x_0, y \in B_\epsilon^c(x_0)} f(y) = +\infty\]

因为对于 $y \neq x_0$，有 $f(y) = +\infty$。

- (ii) 若 $\text{dom } f$ 不是单点集且 $x \in \text{dom } f$，则存在 $y_0 \in \text{dom } f$ 且 $y_0 \neq x$，并且根据 $f$ 与 $\text{dom } f$ 的凸性，对所有 $0 < t < 1$，有 $x + t(y_0 - x) \in \text{dom } f$ 且 $x + t(y_0 - x) \neq x$，且

\[\begin{aligned} f(x + t(y_0 - x)) \le f(x) + t[f(y_0) - f(x)] \implies \liminf_{t \to 0} f(x + t(y_0 - x)) \le f(x) \\ \implies \liminf_{y \to x} f(y) \le \liminf_{t \to 0} f(x + t(y_0 - x)) \le f(x). \end{aligned}\]

此外，

\[\begin{aligned} \inf_{y \in B_\epsilon^c(x)} f(y) = \inf_{y \in B_\epsilon^c(x) \cap \text{dom } f} f(y) \\ \implies \liminf_{y \to x} f(y) = \lim_{\epsilon \searrow 0} \inf_{y \in B_\epsilon^c(x) \cap \text{dom } f} f(y) = \liminf_{y \in \text{dom } f \to x} f(y). \end{aligned}\]

如同下半连续函数（参见定理 4.2），凸函数在若干函数运算下仍保持凸性。

### 定理 7.4. 设 $U, \emptyset \neq U \subset \mathbb{R}^n$ 为凸集。

- (i) (詹森不等式)$^{11}$ 若 $f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ 在 $U$ 上为凸函数，则

\[\forall m \ge 1, \quad f\left(\sum_{i=1}^m \lambda_i x_i\right) \le \sum_{i=1}^m \lambda_i f(x_i) \quad (7.5)\]

对于 $U$ 中所有标量族 $\{\lambda_i \in ]0, 1] : 1 \le i \le m, \sum_{i=1}^m \lambda_i = 1\}$ 与点 $\{x_i : 1 \le i \le m\}$ 成立。

- (ii) 对于所有在 $U$ 上为凸函数的 $f, g : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$，函数

\[(f + g)(x) \stackrel{\text{def}}{=} f(x) + g(x), \quad \forall x \in U,\]

在 $U$ 上为凸函数。

- (iii) 对于所有 \(\lambda \ge 0\) 与所有在 \(U\) 上为凸函数的 \(f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}\)，函数

\[(\lambda f)(x) \stackrel{\text{def}}{=} \begin{cases} \lambda f(x), & \text{if } \lambda > 0 \\ 0, & \text{if } \lambda = 0 \end{cases}, \quad \forall x \in \mathbb{R}^n,\]

在 \(U\) 上为凸函数。

- (iv) 给定一个函数族 \(\{f_a\}_{a \in A}$（其中 \(A\) 为可能为无穷的索引集），其中 \(f_a : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ 在 \(U$ 上为凸函数，其上包络

\[\left\{ \sup_{a \in A} f_a \right\}(x) \stackrel{\text{def}}{=} \sup_{a \in A} f_a(x), \quad x \in \mathbb{R}^n,\]

在 \(U$ 上为凸函数。

- (v) 给定在 \(U$ 上为凸函数的 \(f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$，函数

\[f_U(x) \stackrel{\text{def}}{=} \begin{cases} f(x), & \text{if } x \in U \\ +\infty, & \text{if } x \in \mathbb{R}^n \setminus U \end{cases}\]

已在 (3.5) 中定义，在 \(\mathbb{R}^n$ 上为凸函数。

### 注释 7.1. 上述运算也可通过将凸函数扩展为 \(f_U$ 到 \(\mathbb{R}^n$，应用于定义在不同凸集上的凸函数。例如，对于在凸集 \(U_i$ 上为凸函数的 \(f^i : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$，\(i=1,2$，函数

\(\left[ f_{U_1}^1 + f_{U_2}^2 \right](x) \stackrel{\text{def}}{=} \begin{cases} f^1(x) + f^2(x), & \text{if } x \in U_1 \cap U_2 \\ +\infty, & \text{if } x \in \mathbb{R}^n \setminus (U_1 \cap U_2) \end{cases} = (f^1 + f^2)_{U_1 \cap U_2}(x)\)

在 \(\mathbb{R}^n$ 上为凸函数。

### 定理 7.4 的证明. (i) 利用归纳法。当 \(m=1$ 和 \(m=2$ 时成立（根据凸性定义）。假设对 \(m=k$ 成立。对于 \(m=k+1$ 考虑

\(f\left( \sum_{i=1}^{k+1} \lambda_i x_i \right), \quad x_i \in U \text{ and } \lambda_i \in ]0,1], 1 \le i \le k+1, \sum_{i=1}^{k+1} \lambda_i = 1.\)

令

\(\lambda = \sum_{j=0}^k \lambda_i > 0 \implies \lambda_{k+1} = 1 - \lambda \ge 0.\)

取

\(\mu_j \stackrel{\text{def}}{=} \lambda_j / \lambda, \quad 0 \le j \le k.\)

则

\(\sum_{j=0}^k \mu_j = 1, \mu_j \ge 0 \implies f\left(\sum_{j=0}^k \mu_j x_j\right) \le \sum_{j=0}^k \mu_j f(x_j).\)

此外

\(\sum_{j=0}^{k+1} \lambda_j x_j = \lambda \sum_{j=0}^k \mu_j x_j + (1-\lambda)x_{k+1}\)

并根据 \(f$ 的凸性

\(f\left(\sum_{j=0}^{k+1} \lambda_j x_j\right) \le \lambda f\left(\sum_{j=0}^k \mu_j x_j\right) + (1-\lambda)f(x_{k+1})\)
\(\le \lambda \sum_{j=0}^k \mu_j f(x_j) + (1-\lambda)f(x_{k+1}) \le \sum_{j=0}^{k+1} \lambda_j f(x_j).\)

证明完成。

(ii) 至 (iv) 为习题。

当 $U$ 为凸集且 $f$ 在 $U$ 上为凸函数时，易见下截面 $F_k$，$k > \inf f(U)$，为凸集：对所有 $\lambda \in [0,1]$ 与 $F_k$ 中的所有点对 $x$ 和 $y$，

\(f(x) \le k \text{ and } f(y) \le k \implies f(\lambda x + (1-\lambda)y) \le \lambda f(x) + (1-\lambda)f(y) \le k.\) (7.6)

根据定理 7.1(iv)，任意凸集族的交集为凸集，故 $\arg\min f(U)$ 为凸集。

### 定理 7.5. 若 $U \subset \mathbb{R}^n$ 为凸集且 $f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ 在 $U$ 上为凸函数，则集合 $\arg\min f(U)$ 为凸集。

## 7.2 准凸性

回顾我们在 (7.6) 中所做的，凸性的概念可能过于严格。事实上，要证得对所有 \(k \in \mathbb{R}$，集合

\(\{x \in U : f(x) \le k\}\)

为凸集。但要得到该性质，只需

\(\forall x, y \in U \text{ such that } f(x) \le k \text{ and } f(y) \le k\)

该性质

\(\forall \lambda \in [0,1], f(\lambda x + (1-\lambda)y) \le k\)

得到验证。这引出了限制性更弱的准凸性概念。

![](img/5414775b3c1dab235750c9da1042cf00_53_0.png)

\[
f(x) \stackrel{\text{def}}{=} \begin{cases} \|x\|, & \text{if } x \neq 0 \\ 1, & \text{if } x = 0 \end{cases}
\]

图 2.5. 一个非凸的准凸函数示例。

### 定义 7.3. \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) 在凸集 \( U \subset \mathbb{R}^n \) 上称为准凸函数，若
\( \forall \lambda \in ]0, 1[, \forall x, y \in U, f(\lambda x + (1-\lambda)y) \leq \max(f(x), f(y)). \)

### 注释 7.2. 定义在凸集上的凸函数是准凸函数，但逆命题不成立，如图 2.5 中的准凸函数所示。

定理 7.5 推广如下。

### 定理 7.6. 若 \( U \subset \mathbb{R}^n \) 为凸集且 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ 在 \(U$ 上为准凸函数，则 \(\text{argmin } f(U)$ 为凸集。

## 7.3 严格凸性与唯一性

### 定义 7.4. 设 \( U, \emptyset \neq U \subset \mathbb{R}^n$ 为凸集。

- (i) 函数 \( f : \mathbb{R}^n \to \mathbb{R} \) 在 \( U$ 上称为严格凸函数，若
\( \forall \lambda \in ]0, 1[, \forall x, y \in U, x \neq y, f(\lambda x + (1-\lambda)y) < \lambda f(x) + (1-\lambda)f(y). \)

- (ii) 函数 \( f : \mathbb{R}^n \to \mathbb{R} \) 在 \( U$ 上称为强凸函数，若它在 \(U$ 上为凸函数且
\( \exists \beta > 0 \text{ such that } \forall x, y \in U, f\left(\frac{x+y}{2}\right) \leq \frac{1}{2}f(x) + \frac{1}{2}f(y) - \frac{1}{4}\beta \|x-y\|^2. \)

该定义仅限于函数 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$，因为函数 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ 的严格凸性概念将蕴含 \( U \subset \text{dom } f \)。

### 注释 7.3. 在定义 7.4 的第 (ii) 部分中，隐式引入了较弱的 *中点凸性* 概念。$

易验证以下蕴含关系：

强凸 \(\Rightarrow\) 严格凸 \(\Rightarrow\) 凸 \(\Rightarrow\) 准凸

但逆命题不成立。

### 示例 7.1. 函数 \(f(x) = x$ 在 \(\mathbb{R}$ 上为凸函数但不是严格凸函数。

### 示例 7.2. 函数 \(f(x) = e^{-x}$ 在 \(\mathbb{R}_+$ 上为严格凸函数但不是强凸函数。考虑表达式

\(F(x,y) \stackrel{\text{def}}{=} \frac{\frac{1}{2}f(x) + \frac{1}{2}f(y) - f(\frac{x+y}{2})}{\frac{1}{4}\|x-y\|^2}.\)

根据定义，若存在 \(\delta > 0$ 使得

\(\forall x, y \in \mathbb{R}_+, \quad F(x,y) \ge \delta.\)

为证明 \(f(x) = e^{-x}$ 在 \(\mathbb{R}_+$ 上不是强凸函数，取 \((x,y) = (a, a+1)$，\(a > 0$。这给出

\(F(a, a+1) = \frac{\frac{1}{2}[e^{-a} + e^{-(a+1)}] - e^{-(\frac{2a+1}{2})}}{\frac{1}{4}} = 2(e^{-a} + e^{-(a+1)} - 2e^{-(a+\frac{1}{2})})\)

\(= 2e^{-a}(1 + e^{-1} - 2e^{-\frac{1}{2}}) = 2e^{-a}(1 - e^{-\frac{1}{2}})^2,\)

且 \(\lim_{a \to 0} F(a, a+1) = 0$。因此，对所有 \(\delta > 0$，

\(\exists a > 0, \text{ such that } F(a, a+1) = 2e^{-a}(1 - e^{-\frac{1}{2}})^2 < \delta.\)

因此，在 \(\mathbb{R}_+$ 上不存在使强凸性成立的 \(\delta > 0$。

我们有关于极小化点唯一性的以下条件。

### 定理 7.7. 给定在非空凸集 \(U \subset \mathbb{R}^n$ 上的严格凸函数 \(f : \mathbb{R}^n \to \mathbb{R}$，则 \(\text{argmin} f(U)$ 要么为空，要么为单点集。

$^{13}$ 函数 \(f : \mathbb{R}^n \to \mathbb{R}$ 在凸集 \(U$ 上称为中点凸函数，若 \(\forall x, y \in U. \quad f\left(\frac{x+y}{2}\right) \le \frac{f(x) + f(y)}{2}.\)

该条件仅比凸性稍弱。例如，一个中点凸的实值勒贝格可测函数将是凸函数（西尔宾斯基定理，见 William F. Donoghue, *分布与傅里叶变换*, 纯粹与应用数学 vol 32, Elsevier 1969, 第 12 页）。特别是，一个连续的中点凸函数将是凸函数。





证明。假设 \(\text{argmin} f(U) \neq \emptyset\) 不是单点集。设 \(a_1\) 和 \(a_2\) 属于 \(U\) 是 \(f\) 在 \(U\) 上的两个极小点。由于 \(U\) 的凸性和 \(f\) 在 \(U\) 上的严格凸性，

\[ a = \frac{1}{2}(a_1 + a_2) \in U \Rightarrow f(a) < \frac{1}{2}f(a_1) + \frac{1}{2}f(a_2) = \inf_{x \in U} f(x). \]

这与下确界的定义矛盾。

### 例 7.3.

回到例 5.2 和例 5.9。设 \(U, \emptyset \neq U \subset \mathbb{R}^n\) 为凸闭集。给定 \(x \in \mathbb{R}^n\)，已经证明存在 \(\hat{x} \in U\) 使得

\[ d_U(x) \stackrel{\text{def}}{=} \inf_{y \in U} \|x - y\| = \|x - \hat{x}\|. \] (7.7)

为了建立这一点，我们考虑了极小化问题

\[ \inf_{y \in U} f(y), \quad f(y) \stackrel{\text{def}}{=} \|y - x\|^2. \]

函数 \(f\) 在 \(\mathbb{R}^n\) 上是严格凸且甚至强凸的，且 \(U\) 是凸集。根据定理 7.7，\(\Pi_U(x) = \text{argmin} f(U)\) 是单点集。\(x\) 在闭凸集 \(U\) 上的投影是唯一的，将其记为 \(p_U(x)\)。

从这个例子中，我们将得到以下严格分离定理。14

### 定理 7.8.

设 \(U, \emptyset \neq U \subset \mathbb{R}^n\) 为闭凸集。

- (i) \(x\) 在 \(U\) 上的投影 \(p_U(x)\) 是唯一的，且映射

\[ x \mapsto p_U(x): \mathbb{R}^n \to U \subset \mathbb{R}^n \] (7.8)

定义良好。

- (ii) 如果 \(x \notin U\)，则

\[ \forall y \in U, \quad -\frac{p_U(x) - x}{\|p_U(x) - x\|} \cdot x \ge -\frac{p_U(x) - x}{\|p_U(x) - x\|} \cdot y + \|p_U(x) - x\| \]

且单位法向量 \(n = -(p_U(x) - x)/\|p_U(x) - x\|\) 的超平面严格分离 \(x\) 和 \(U\)。

证明。(i) 设 \(x_1, x_2 \in U\) 且 \(\lambda \in [0, 1]\)。计算

\[ \begin{aligned} \|\lambda x_1 + (1-\lambda)x_2 - x\|^2 &= \|\lambda(x_1 - x) + (1-\lambda)(x_2 - x)\|^2 \\ &= \lambda \|x_1 - x\|^2 + \|(1-\lambda)(x_2 - x)\|^2 + 2\lambda(1-\lambda)(x_1 - x) \cdot (x_2 - x) \\ &= \lambda \|x_1 - x\|^2 + (1-\lambda)\|x_2 - x\|^2 \\ &= (\lambda^2 - \lambda)\|x_1 - x\|^2 + ((1-\lambda)^2 - (1-\lambda))\|x_2 - x\|^2 + 2\lambda(1-\lambda)(x_1 - x) \cdot (x_2 - x) \\ &= -\lambda(1 - \lambda)\|x_1 - x\|^2. \end{aligned} \]

14将集合用超平面分离的问题至少可以追溯到保罗·柯希伯格（Paul Kirchberger，1878–1945）在 1902 年的工作。将“分离超平面”替换为“分离球面”的问题最早由弗雷德里克·阿尔伯特·瓦伦丁（Frederick Albert Valentine）在 1964 年提出。S. R. Lay [1] 中关于柯希伯格型定理的章节非常精彩地涵盖了这一问题及相关主题，包括用直篱笆分隔静止的羊。

对于 \(\lambda \in ]0, 1[\) 且 \(x_1 \neq x_2\)，最后一行严格为正，函数 \(\|x\|^2\) 确实是严格凸的。通过设定 \(\lambda = 1/2\)，它也是强凸的：

\(\left\| \frac{x_1 + x_2}{2} - x \right\|^2 = \frac{1}{2} \|x_1 - x\|^2 + \frac{1}{2} \|x_2 - x\|^2 - \frac{1}{4} \|x_1 - x_2\|^2,\)

这对应于定义中选择 \(\delta = 1\)。

(ii) 根据部分 (i)，存在唯一的 \(\hat{x} \in U\) 使得对所有 \(y \in U\) 有 \(\|y - x\|^2 \ge \|\hat{x} - x\|^2\)。由于 \(U\) 是凸集，对所有 \(y\) 和 \(\varepsilon \in ]0, 1]\)，\(\varepsilon y + (1 - \varepsilon)\hat{x} \in U\)，且

\(\begin{aligned} \|\varepsilon y + (1 - \varepsilon)\hat{x} - x\|^2 - \|\hat{x} - x\|^2 \\ = \|\hat{x} - x + \varepsilon(y - \hat{x})\|^2 - \|\hat{x} - x\|^2 = 2\varepsilon (y - \hat{x}) \cdot (\hat{x} - x) + \varepsilon^2 \|y - \hat{x}\|^2 \\ \Rightarrow \frac{2\varepsilon (y - \hat{x}) \cdot (\hat{x} - x) + \varepsilon^2 \|y - \hat{x}\|^2}{2\varepsilon} \ge 0. \end{aligned}\)

当 \(\varepsilon\) 趋于 0 时取极限，

\(\forall y \in U, \quad (y - \hat{x}) \cdot (\hat{x} - x) \ge 0\)

或

\(\forall y \in U, \quad (y - x) \cdot (\hat{x} - x) - \|\hat{x} - x\|^2 \ge 0.\)

如果 \(x \notin U\)，则 \(\|\hat{x} - x\| > 0\)。因此我们可以选择 \(n = -(\hat{x} - x) / \|\hat{x} - x\|\),

\(\forall y \in U, \quad -(y - x) \cdot n - \|\hat{x} - x\| \ge 0 \Rightarrow \forall y \in U, \quad -n \cdot x \ge n \cdot y + \|\hat{x} - x\|\)

且单位法向量 \(n\) 的超平面严格分离 \(x\) 和 \(U\)。

## 8 线性和仿射子空间及相对内部

### 8.1 定义

首先回顾以下定义。

**定义 8.1.** (i) \(\mathbb{R}^n\) 的一个子集 \(S\) 是 \(\mathbb{R}^n\) 的 *线性子空间*，如果

\(\forall \alpha, \beta \in \mathbb{R}, \forall x, y \in S, \quad \alpha x + \beta y \in S.\)

(ii) \(\mathbb{R}^n\) 的一个子集 \(A\) 是 \(\mathbb{R}^n\) 的 *仿射子空间*，如果

\(\forall \alpha \in \mathbb{R}, \forall x, y \in A, \quad \alpha x + (1 - \alpha)y \in A.\)

\(\mathbb{R}^n\) 的线性子空间 \(S\) 是闭集且包含原点，因为 \(0 = x + (-1)x \in S\)。如果说 \(S\) 由 \(S\) 中在 \(\mathbb{R}^n\) 上线性无关的 \(k\) 个向量 \(v_1, v_2, \dots, v_k\) 生成，则称 \(S\) 的 *维数* 为 \(k\)；即，

\(\forall x \in S, \exists \text{ 唯一序列 } \alpha_1, \dots, \alpha_k \in \mathbb{R}, \quad x = \alpha_1 v_1 + \cdots + \alpha_k v_k.\)

\(\mathbb{R}^n\) 的子集 \(U\) 由 \(\mathbb{R}^n\) 的向量 \(a\) 平移定义为

\( U + a \stackrel{\text{def}}{=} \{x + a : x \in U\}.\) (8.3)

由于加法的交换律，我们也得到记法的交换性

\( a + U \stackrel{\text{def}}{=} \{a + x : x \in U\} = U + a \)
\( U - a \stackrel{\text{def}}{=} \{x - a : x \in U\} = \{-a + x : x \in U\} = -a + U. \)

\(\mathbb{R}^n\) 子集 \(U\) 的正交集为

\( U^\perp \stackrel{\text{def}}{=} \{y \in \mathbb{R}^n : y \cdot x = 0, \forall x \in U\}.\) (8.4)

它是 \(\mathbb{R}^n\) 的一个线性（闭）子空间。当 \(U = S\)，其中 \(S\) 是 \(\mathbb{R}^n\) 的线性子空间时，我们说 \(S^\perp\) 是 \(S\) 的正交补。

仿射子空间是唯一线性子空间的平移。

### 定理 8.1. (i) 给定 \(\mathbb{R}^n\) 的一个仿射子空间 \(A\)，存在 \(\mathbb{R}^n\) 的唯一线性子空间 \(S\) 使得

\( \forall a \in A, \quad A = a + S. \)

特别是，\(A\) 是闭凸集。

(ii) 设 \(\{A_\beta\}_{\beta \in B}\) 是 \(\mathbb{R}^n\) 的仿射子空间族，其中索引集 \(B\) 任意且不一定有限。则 \(\cap_{\beta \in B} A_\beta\) 是一个仿射子空间。

**证明.**

(i) 将 \(a \in A\) 与集合 \(S = A - a\) 关联。对任何 \(\alpha \in \mathbb{R}\) 和 \(x \in S\)，存在 \(x_a\) 使得 \(x = x_A - a\) 且 \(\alpha x = \alpha(x_A - a) + (1 - \alpha)(a - a) = \alpha x_A + (1 - \alpha)a - a \in S\)。对任何 \(x, y \in S\)，存在 \(A\) 中的 \(x_A\) 和 \(y_A\) 使得 \(x = x_A - a\) 且 \(y = y_A - a\)。则

\( \frac{1}{2}(x + y) = \left( \frac{1}{2}x_A + \left( 1 - \frac{1}{2} \right) y_A \right) - a \in S \Rightarrow x + y = 2\left[ \frac{1}{2}(x + y) \right] \in S. \)

所以对 \(\mathbb{R}\) 中的 \(\alpha\) 和 \(\beta\) 以及 \(S\) 中的 \(x\) 和 \(y\)，\(\alpha x \in S\) 且 \(\beta y \in S\)，它们的和 \(\alpha x + \beta y \in S\)。因此，\(S\) 是线性子空间。

还需证明子空间 \(S = A - a\) 与 \(a \in A\) 的选择无关。

考虑另一点 \(a' \in A\) 及其线性子空间 \(S' \stackrel{\text{def}}{=} A - \{a'\}\)。则

\( \forall x' \in S' = A - \{a'\}, \exists x'_A \in A \text{ 使得 } x' = x'_A - a' \)
\( \Rightarrow x' = \underbrace{x'_A - a}_{\in S} + \underbrace{(-1)(a' - a)}_{\in S} \in S \Rightarrow S' \subset S \)

反之亦然

\( \forall x \in S = A - \{a\}, \exists x_A \in A \text{ 使得 } x = x_A - a \)
\( \Rightarrow x = \underbrace{x_A - a'}_{\in S} + \underbrace{(-1)(a - a')}_{\in S} \in S \Rightarrow S \subset S'. \)

所以线性子空间是唯一的，且对所有 \(a \in A\)，\(S = A - a\)。

(ii) 与凸集的定理 7.1(iv) 的证明相同。





### 定义 8.2.

设 \( U \subset \mathbb{R}^n, U \neq \emptyset \).

- (i) aff \( (U) \) 是包含 \( U \) 的 \( \mathbb{R}^n \) 的所有仿射子空间的交集。

- (ii) \( U \) 的相对内部是

\[
\text{ri}(U) \stackrel{\text{def}}{=} \{x \in \mathbb{R}^n : \exists \epsilon > 0 \text{ such that } B_\epsilon(x) \cap \text{aff}(U) \subset U \}.
\]

这意味着 \(\text{ri}(U) \subset U\).

如果 \( U = \{x\} \) 是单点集，则 \( U = \text{aff}(U) = \text{ri}(U) \).

## 8.2 凸函数的定义域

根据引理 7.1，凸函数的定义域 dom \( f \) 是凸集，并且包含在包含它的 \( \mathbb{R}^n \) 的最小仿射子空间中。以下引理将在后面使用。

### 引理 8.1.

设 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) 是一个凸函数。

- (i) dom \( f \) 和 ri(dom \( f \)) 是凸集。

- (ii) ri(dom \( f \)) \(\neq \emptyset\) 当且仅当 dom \( f \neq \emptyset \).

- (iii) 如果 dom \( f \neq \emptyset \)，则 \(\overline{\text{ri(dom } f)} = \overline{\text{dom } f}\).

证明. (i) 根据引理 7.1(i)，dom \( f \) 是凸集。根据定理 7.1(i)，应用于 aff(dom \( f \))，ri(dom \( f \)) 也是凸集。

(ii) 如果 dom \( f \) 是单点集，则 ri(dom \( f \)) = dom \( f \neq \emptyset \). 如果 aff(dom \( f \)) 的维数大于或等于一，则，根据 dom \( f \) 的凸性，\( U \) 包含一个非空开线段，该线段包含在 ri(dom \( f \)) 中。

(iii) 根据部分 (ii)，\(\emptyset \neq \text{ri(dom } f) \subset \text{aff(dom } f)\). 因此，根据 dom \( f \) 的凸性和定理 7.1(v)，ri(dom \( f \)) = dom \( f \).

### 引理 8.2.

设 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \)，dom \( f \neq \emptyset \)，是一个凸函数。用 S(dom \( f \)) 表示与 aff(dom \( f \)) 相关联的 \( \mathbb{R}^n \) 的唯一线性子空间，并用 \( m \) 表示 S(dom \( f \)) 的维数。

- (i) 给定 \( x \in \text{dom } f \)，存在 \(\{x_1, \dots, x_m\} \subset \text{dom } f\)，使得向量集 \(\{x_i - x : i = 1, \dots, m\}\) 是线性无关的，并且构成 S(dom \( f \)) 的一组基。

- (ii) 函数

\[
y \mapsto f_x(y) \stackrel{\text{def}}{=} f(y+x) - f(x) : \text{S(dom } f) \to \mathbb{R} \tag{8.5}
\]

是凸函数，其定义域为 dom \( f_x = \text{dom } f - x \)，且 ri(dom \( f \)) \(\neq \emptyset\).

证明. (i) 鉴于定理 8.1，aff(dom \( f \)) = \( x + \text{S(dom } f)\). 设 \( m \) 为线性子空间 S(dom \( f \)) 的维数。因此，

\[
S(\text{dom } f) = \text{aff(dom } f) - x
\]

\[
= \{ \alpha(a-x) + (1-\alpha)(b-x) : \forall a, b \in \text{dom } f \text{ and } \forall \alpha \in \mathbb{R} \},
\]

并且存在形式为 $a - x, a \in \text{dom } f$ 的 $m$ 个线性无关向量的集合，它们生成 $S(\text{dom } f)$. (ii) 按定义，并且观察到如果 $\text{dom } f \neq \emptyset$，则 $\text{ri}(\text{dom } f) \neq \emptyset$.

在研究定义域非空的凸函数时，使用 $f$ 可能有利，因为 $\text{dom } f$ 在子空间 $S(\text{dom } f)$ 中具有非空内部。

## 9 凸化与 Fenchel-Legendre 变换

### 9.1 作为仿射函数上包络的闭凸函数

闭凸函数是良好的函数，它们自然地与任意目标函数的下确界结合出现，如我们将在 9.4 节中看到。

![](img/5414775b3c1dab235750c9da1042cf00_59_0.png)

**图 2.6.** 凸函数示例：$f$（非下半连续）、$\text{cl } f$ 和 $g$（下半连续）。

### 定理 9.1.

设 $f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ 是凸且下半连续的。

- (i) $\text{dom } f$ 和 $\text{ri}(\text{dom } f)$ 是 \( \mathbb{R}^n \) 的凸子集，且 \(\text{epi } f\) 是 \( \mathbb{R}^n \times \mathbb{R} \) 的闭凸子集。

- (ii) 如果 \(\text{dom } f\) 不是单点集，则

\[
\forall x \in \mathbb{R}^n, \quad \liminf_{y \to x} f(y) = f(x). \tag{9.1}
\]

注意！图 2.6 的第二个一维示例具有误导性。在维度大于或等于 2 时，(9.1) 中的下极限不能被简单极限取代，如下例所示。

### 示例 9.1.

考虑定义在 $\mathbb{R}^2$ 上的以下凸函数（图 2.7）：

\[
f(x, y) \stackrel{\text{def}}{=} \begin{cases} x^2/y, & y > 0 \\ 0, & (x, y) = (0, 0) \\ +\infty, & (x, 0), x \neq 0 \\ +\infty, & y < 0. \end{cases} \tag{9.2}
\]

定义域为 dom f = {(x, y) : y > 0} \cup \{(0,0)\}，对所有 (x, y)，f(x, y) \ge 0，并且

\[
\lim_{n \to \infty} f(1/n, 1/n) = \lim_{n \to \infty} 1/n \to 0 \quad \Rightarrow \quad \liminf_{(x,y) \to (0,0)} = \liminf_{(x,y) \in \text{dom } f \to (0,0)} = 0
\]

\[
\lim_{n \to \infty} f(1/n, 1/n^3) = \lim_{n \to \infty} n \to +\infty \quad \Rightarrow \quad \limsup_{(x,y) \to (0,0)} = \limsup_{(x,y) \in \text{dom } f \to (0,0)} = +\infty.
\]

图 2.7 显示了 y \ge \varepsilon > 0 时的函数，但当 \varepsilon 趋于零时，抛物线围绕 z 轴闭合。

![](img/5414775b3c1dab235750c9da1042cf00_60_0.png)

图 2.7. 函数 f(x, y) = x^2 / y，当 y \ge \varepsilon > 0 和某个很小的 \varepsilon 时。

定理 9.1 的证明. (i) 根据引理 8.1(i)，dom f 和 ri(dom f) 是凸集。根据定理 7.3 和引理 4.1，epi f 是凸且闭的。

(ii) 对于一个下半连续函数，我们已经知道根据定理 4.3，

\[
\forall x \in \mathbb{R}^n, \liminf_{y \to x} f(y) \ge f(x). \quad (9.3)
\]

如果 dom f 不是单点集，根据引理 7.2，

\[
\liminf_{y \to x} f(y) \le f(x).
\]

并且我们从 (9.3) 得到 (9.1).

下一个定理建立了函数 f 的下半连续凸性与被 f 支配的仿射函数的上包络之间的密切联系。

### 定理 9.2 (R. T. ROCKAFELLAR [1, Thm. 12.1, p. 102]).

设 A 为形式为

\[
\ell(x) = a \cdot x + b, \quad a \in \mathbb{R}^n \text{ and } b \in \mathbb{R}. \tag{9.4}
\]

的所有仿射函数 \(\ell : \mathbb{R}^n \to \mathbb{R}\) 的集合。

如果 f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}，\text{dom } f \neq \varnothing，\text{dom } f 是凸且下半连续的，则

\[
f(x) = \sup_{\substack{\ell \in A \\ \ell \le f \text{ on } \mathbb{R}^n}} \ell(x) = \sup_{a \in \mathbb{R}^n} \left\{ a \cdot x - \sup_{y \in \mathbb{R}^n} [y \cdot a - f(y)] \right\}, \quad x \in \mathbb{R}^n. \tag{9.5}
\]

底层几何解释是，闭凸集是包含它的所有半空间的交集，这是汉-巴拿赫定理的直接后果。这里给出了一个直接证明，它将需要以下一般结果（定理 9.3），该结果将在定理 9.2 的证明之后立即证明。其使用闭凸集的 *距离函数*（见示例 7.3）的证明对于有限值函数是直接的。然而，当函数取值 \(+\infty\) 时，上图的“切向垂直超平面”不够。有必要表明可以构造一个略微偏离垂直方向倾斜的超平面（见图 2.8），以便在上图下方生成一个仿射函数。\(^{15}\)

![](img/5414775b3c1dab235750c9da1042cf00_61_0.png)

**图 2.8.** 情况 \(y \in \text{dom } f\)（左）和 \(y \notin \text{dom } f\)（右）。

### 定理 9.3.

设 \(f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}\)，\(\text{dom } f \neq \emptyset\)，是凸且下半连续的。那么，对于所有 \((y, \mu) \notin \text{epi } f\)，存在形式为 \(\ell(x) = \mu + a \cdot (y - x)\)，\(a \in \mathbb{R}^n\) 的仿射函数，使得对于所有 \(x \in \mathbb{R}^n\)，\(f(x) \ge \ell(x)\).

**定理 9.2 的证明.** 定义

\[
\hat{f}(x) \stackrel{\text{def}}{=} \sup_{\substack{\ell \in \mathcal{A} \\ \ell \le f \text{ on } \mathbb{R}^n}} \ell(x), \quad x \in \mathbb{R}^n. \tag{9.6}
\]

作为凸下半连续函数的上包络，\(\hat{f}\) 是凸且下半连续的，且 \(\hat{f}(x) \le f(x)\). 对于每个 \(y \in \mathbb{R}^n\)，存在一个单调递增序列 \(\{\mu_n\}\)，\(\mu_n < f(y)\)，使得 \(\mu_n \to f(y)\). 由于 \((y, \mu_n) \notin \text{epi } f\)，根据定理 9.3，存在 \(\ell_n \in \mathcal{A}\)，使得 \(\ell_n(y) = \mu_n\) 且对于所有 \(x\)，\(f(x) \ge \ell_n(x)\). 取极限

\[
\ell_n(y) \le \hat{f}(y) \le f(y) \Rightarrow f(y) = \lim_{n \to \infty} \ell_n(y) \le \hat{f}(y) \le f(y)
\]


且 $\hat{f}(y) = f(y)$。由于每个 $\ell \in \mathcal{A}$ 都形式为 $\ell(x) = a \cdot x + b$，我们得到

$$\hat{f}(x) = \sup_{\substack{a \in \mathbb{R}^n \\ \forall y \in \mathbb{R}^n, x \cdot y + b \le f(y)}} a \cdot x + b = \sup_{a \in \mathbb{R}^n} \left\{ a \cdot x + \inf_{y \in \mathbb{R}^n} [f(y) - a \cdot y] \right\}$$

由于

$$\forall y \in \mathbb{R}^n, \quad a \cdot y + b \le f(y) \quad \Rightarrow \quad b \le \inf_{y \in \mathbb{R}^n} [f(y) - a \cdot y] = - \sup_{y \in \mathbb{R}^n} [a \cdot y - f(y)].$$

这给出了表达式 (9.5)。

定理 9.3 的证明。(i) 若 $f$ 恒等于 $+\infty$，取常函数 $\ell(x) = \mu$。

(ii) 若 $f$ 不恒等于 $+\infty$，则 epi $f \neq \emptyset$。由于假设 $f$ 是凸的且下半连续，epi $f$ 是凸的、闭的且非空。目标函数

$$(x, \lambda) \mapsto J(x, \lambda) \stackrel{\text{def}}{=} \|x - y\|^2 + |\lambda - \mu|^2 : \mathbb{R}^n \times \mathbb{R} \to \mathbb{R} \quad (9.7)$$

是连续的，具有增长性质，且是严格凸的。因此存在唯一点 $(\hat{x}, \hat{\lambda}) \in \text{epi } f$，使得 $J(\hat{x}, \hat{\lambda}) = \inf J(\text{epi } f)$。由凸性可知，对于 $\varepsilon \in ]0, 1[$ 和 $(x, \lambda) \in \text{epi } f$，有 $(\hat{x}, \hat{\lambda}) + \varepsilon(x - \hat{x}, \lambda - \hat{\lambda}) \in \text{epi } f$ 且

$$\frac{J((\hat{x}, \hat{\lambda}) + \varepsilon(x - \hat{x}, \lambda - \hat{\lambda})) - J(\hat{x}, \hat{\lambda})}{\varepsilon} \ge 0.$$

由 $J$ 的表达式可知，该商化简为

$$\frac{\|\hat{x} + \varepsilon(x - \hat{x}) - y\|^2 + |\hat{\lambda} + \varepsilon(\lambda - \hat{\lambda}) - \mu|^2 - \|\hat{x} - y\|^2 - |\hat{\lambda} - \mu|^2}{\varepsilon}$$ $$= (2(\hat{x} - y) + \varepsilon(x - \hat{x})) \cdot (x - \hat{x}) + (2(\hat{\lambda} - \mu) + \varepsilon(\lambda - \hat{\lambda}))(\lambda - \hat{\lambda}).$$

令 $\varepsilon \to 0$。因此，存在 $\hat{x} \in \text{dom } f$ 使得 $\hat{\lambda} \ge f(\hat{x})$ 且

$$(\hat{x} - y) \cdot (x - \hat{x}) + (\hat{\lambda} - \mu)(\lambda - \hat{\lambda}) \ge 0, \quad \forall (x, \lambda) \in \text{epi } f. \quad (9.8)$$

取 $(x, \lambda) = (\hat{x}, \hat{\lambda} + 1)$，得 $\hat{\lambda} \ge \mu$。有两种情况：$\hat{\lambda} > \mu$ 和 $\hat{\lambda} = \mu$。

若 $\hat{\lambda} > \mu$，取 $(x, \lambda) = (\hat{x}, f(\hat{x}))$，得不等式 $(\hat{\lambda} - \mu)(f(\hat{x}) - \hat{\lambda}) \ge 0$，这蕴含 $f(\hat{x}) \ge \hat{\lambda} \ge f(\hat{x})$ 且 $\hat{\lambda} = f(\hat{x})$。最后，对所有 $x \in \text{dom } f$，

$$f(x) \ge f(\hat{x}) + \frac{1}{f(\hat{x}) - \mu} (\hat{x} - y) \cdot (\hat{x} - x). \quad (9.9)$$

但

$$f(\hat{x}) + \frac{1}{f(\hat{x}) - \mu} (\hat{x} - y) \cdot (\hat{x} - x) = \mu + \frac{\|f(\hat{x}) - \mu\|^2 + \|\hat{x} - y\|^2}{f(\hat{x}) - \mu} + \frac{1}{f(\hat{x}) - \mu} (\hat{x} - y) \cdot (\hat{x} - x). \quad (9.10)$$

取

$$\ell(x) \stackrel{\text{def}}{=} \mu + \frac{1}{f(\hat{x}) - \mu} (\hat{x} - y) \cdot (\hat{x} - x) \quad (9.11)$$

我们得到 $f(y) = \mu$，对所有 $x \in \text{dom } f$ 有 $f(x) \ge \ell(x)$，更不用说，对所有 $x \in \mathbb{R}^n \setminus \text{dom } f$ 也成立，因为 $f(x) = +\infty$。

第二种情况是 $\hat{\lambda} = \mu$。若 $y \in \text{dom } f$，则 $f(y) < +\infty$，由 (9.8) 得

$$(\hat{x} - y) \cdot (y - \hat{x}) \ge 0 \quad (9.12)$$

故 $\hat{x} = y$，这导致矛盾 $(\hat{x}, y) = (y, y)$。因此 $f(y) = +\infty$。在此情况下，变分不等式 (9.12) 不能直接给出函数 $\ell$。得到它需要图 2.8 右侧的辅助构造。对每个 $\alpha < f(\hat{x})$，关联点 $(y, \alpha) \notin \text{epi } f$，对于该点存在唯一点 $(\hat{x}_\alpha, \hat{\lambda}_\alpha) \in \text{epi } f$ 使得 $\hat{\lambda}_\alpha \ge f(\hat{x}_\alpha)$ 且

$$(\hat{x}_\alpha - y) \cdot (x - \hat{x}_\alpha) + (\hat{\lambda}_\alpha - \alpha)(\lambda - \hat{\lambda}_\alpha) \ge 0, \quad \forall (x, \lambda) \in \text{epi } f. \quad (9.13)$$

同前，取 $(x, \lambda) = (\hat{x}_\alpha, \hat{\lambda}_\alpha + 1)$ 得 $\hat{\lambda}_\alpha \ge \alpha$。若 $\hat{x}_\alpha = \hat{x}$，则由 (9.13) 及不等式 (9.12)（取 $x = \hat{x}_\alpha$）得

$$\begin{aligned} 0 \le (\hat{x}_\alpha - y) \cdot (\hat{x} - \hat{x}_\alpha) &= -\|\hat{x}_\alpha - \hat{x}\|^2 + (\hat{x} - y) \cdot (\hat{x} - \hat{x}_\alpha) \\ \Rightarrow \|\hat{x}_\alpha - \hat{x}\|^2 \le (\hat{x} - y) \cdot (\hat{x} - \hat{x}_\alpha) \le 0 \Rightarrow \hat{x}_\alpha = \hat{x}. \end{aligned}$$

于是得到矛盾 $(\hat{x}, \alpha) = (\hat{x}_\alpha, \hat{\lambda}_\alpha) \in \text{epi } f$，因为 $\alpha < f(\hat{x})$。

总结。当 $\hat{\lambda} = \mu$ 时，有 $f(y) = +\infty$，且对所有 $\alpha < f(\hat{x})$ 得到严格不等式 $\hat{\lambda}_\alpha > \alpha$。用类似之前的论证，$\hat{\lambda}_\alpha = f(\hat{x}_\alpha)$。此外，在 (9.13) 中取 $(x, \lambda) = (\hat{x}, f(\hat{x}))$ 得 $f(\hat{x}) \ge f(\hat{x}_\alpha)$，因为

$$\begin{aligned} 0 \le (\hat{x}_\alpha - y) \cdot (\hat{x} - \hat{x}_\alpha) + (f(\hat{x}_\alpha) - \alpha)(f(\hat{x}) - f(\hat{x}_\alpha)) \\ = -\|\hat{x} - \hat{x}_\alpha\|^2 + (\hat{x} - y) \cdot (\hat{x} - \hat{x}_\alpha) + (f(\hat{x}_\alpha) - \alpha)(f(\hat{x}) - f(\hat{x}_\alpha)) \\ \Rightarrow (f(\hat{x}_\alpha) - \alpha)(f(\hat{x}) - f(\hat{x}_\alpha)) \ge \|\hat{x} - \hat{x}_\alpha\|^2 + (\hat{x} - y) \cdot (\hat{x} - \hat{x}_\alpha) \ge 0 \\ \Rightarrow f(\hat{x}) - f(\hat{x}_\alpha) \ge 0 \end{aligned}$$

由不等式 (9.12)（取 $x = \hat{x}_\alpha$）可知。然后，由 (9.13) 对所有 $x \in \text{dom } f$，

$$f(x) \ge f(\hat{x}_\alpha) + \frac{(\hat{x}_\alpha - y) \cdot (\hat{x}_\alpha - x)}{f(\hat{x}_\alpha) - \alpha} = f(\hat{x}_\alpha) + \frac{\|\hat{x}_\alpha - y\|^2}{f(\hat{x}_\alpha) - \alpha} + \frac{(\hat{x}_\alpha - y) \cdot (y - x)}{f(\hat{x}_\alpha) - \alpha}.$$

但

$$f(\hat{x}_\alpha) + \frac{\|\hat{x}_\alpha - y\|^2}{f(\hat{x}_\alpha) - \alpha} + \frac{(\hat{x}_\alpha - y) \cdot (y - x)}{f(\hat{x}_\alpha) - \alpha} = \alpha + \frac{|f(\hat{x}_\alpha) - \alpha|^2 + \|\hat{x}_\alpha - y\|^2}{f(\hat{x}_\alpha) - \alpha} + \frac{(\hat{x}_\alpha - y) \cdot (y - x)}{f(\hat{x}_\alpha) - \alpha}.$$

若存在 $\alpha < f(\hat{x})$ 使得

$$\alpha + \frac{|f(\hat{x}_\alpha) - \alpha|^2 + \|\hat{x}_\alpha - y\|^2}{f(\hat{x}_\alpha) - \alpha} \ge \mu,$$

取

$$\ell(x) \stackrel{\text{def}}{=} \mu + \frac{(\hat{x}_\alpha - y) \cdot (y - x)}{f(\hat{x}_\alpha) - \alpha}$$

以使对所有 $x$ 有 $f(x) \ge \ell(x)$ 且 $\ell(y) = \mu$。

最后，用反证法。假设对所有 $\alpha < f(\hat{x})$，有

$$\alpha + \frac{|f(\hat{x}_\alpha) - \alpha|^2 + \|\hat{x}_\alpha - y\|^2}{f(\hat{x}_\alpha) - \alpha} < \mu.$$

回顾 $f(\hat{x}) \ge f(\hat{x}_\alpha)$，我们得到以下不等式：

$$0 \le |f(\hat{x}_\alpha) - \alpha|^2 + \|\hat{x}_\alpha - y\|^2 < (\mu - \alpha)(f(\hat{x}_\alpha) - \alpha) \le (\mu - \alpha)(f(\hat{x}) - \alpha)$$

因为 $\mu - \alpha = (\mu - \hat{\lambda}) + (\hat{\lambda} - f(\hat{x})) + (f(\hat{x}) - \alpha) > 0$。当 $\alpha \to f(\hat{x})$ 时，这给出

$$(\hat{x}_\alpha, f(\hat{x}_\alpha)) \to (y, f(\hat{x})) \notin \text{epi } f.$$

由于 $(\hat{x}_\alpha, f(\hat{x}_\alpha)) \in \text{epi } f$，这与 epi $f$ 是闭集的事实相矛盾。

## 9.2 Fenchel-Legendre 变换

定理 9.2 中的表达式 (9.5) 展示了物理和力学中一个著名的变换，它与优化中的对偶性相关。

### 定义 9.1。

$f : \mathbb{R}^n \to \overline{\mathbb{R}}$ 的 Fenchel-Legendre 变换 16 17 是函数

$$x^* \mapsto f^*(x^*) \stackrel{\text{def}}{=} \sup_{y \in \mathbb{R}^n} \{ y \cdot x^* - f(y) \} : \mathbb{R}^n \to \overline{\mathbb{R}}$$

Fenchel-Legendre 双变换是函数

```
$x^{**} \mapsto f^{**}(x^{**}) \stackrel{\text{def}}{=} (f^*)^*(x^{**}) = \sup_{x^* \in \mathbb{R}^n} \{x^* \cdot x^{**} - f^*(x^*)\} : \mathbb{R}^n \to \overline{\mathbb{R}}.$ (9.20)
```

R. T. ROCKAFELLAR [1, 第 5 章] 使用术语 *共轭函数* 来表示凸函数 $f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ 的变换 $f^*$。

根据定理 9.2，当 $f$ 为凸 lsc 时，很容易看出 $f = f^{**}$。

回顾变换和双变换的一些主要属性对于不一定是凸和 lsc 的函数是有用的。

## 定理 9.4.

设 $f : \mathbb{R}^n \to \overline{\mathbb{R}}$。

- (i) 若 $f \equiv +\infty$，则 $f^* \equiv -\infty$ 且 $f^{**} \equiv +\infty$。
- (ii) 若存在 $\hat{x} \in \mathbb{R}^n$ 使得 $f(\hat{x}) < +\infty$，则 $f^* : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ 且 $f^*$ 为 *凸 lsc*。
- (iii) 若存在 $\hat{y} \in \mathbb{R}^n$ 使得 $f(\hat{y}) = -\infty$，则 $f^* \equiv +\infty$ 且 $f^{**} \equiv -\infty$。
- (iv) 若 $f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ 为凸 lsc，则 $f^{**} = f$。$f^* : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ 为凸 lsc，且

```
$\text{ri}(\text{dom } f) \neq \emptyset \Leftrightarrow \text{dom } f \neq \emptyset \Leftrightarrow \text{dom } f^* \neq \emptyset \Leftrightarrow \text{ri}(\text{dom } f^*) \neq \emptyset.$
```

证明。若 $f$ 为凸 lsc，则根据定理 9.2，$f^{**} = f$ 且 $\text{dom } f^{**} = \text{dom } f$。

- (i) 按定义。
- (ii) 由于存在 $\hat{x} \in \mathbb{R}^n$ 使得 $f(\hat{x}) < +\infty$，我们有

```
$\forall p \in \mathbb{R}^n, \quad f^*(p) = \sup_{x \in \mathbb{R}^n} p \cdot x - f(x) \ge p \cdot \hat{x} - f(\hat{x}) > -\infty$
```

且 $f^* : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$。关于凸性，根据定义，对所有 $\lambda \in ]0, 1[$，

```
$(\lambda x_1^* + (1-\lambda)x_2^*) \cdot x - f(x) = \lambda \left(x_1^* \cdot x - f(x)\right) + (1-\lambda) \left(x_2^* \cdot x - f(x)\right)$
$\le \lambda f^*(x_1^*) + (1-\lambda) f^*(x_2^*)$
$\Rightarrow f^*(\lambda x_1^* + (1-\lambda)x_2^*) \le \lambda f^*(x_1^*) + (1-\lambda) f^*(x_2^*)$
```

因为 $f^*(x^*)$ 要么是有限的，要么是 $+\infty$。因此 $f^*$ 是凸的。

要建立在 $p \in \mathbb{R}^n$ 处的下半连续性，取 $h < f^*(p)$。由于 $f^*(p) > -\infty$，根据上确界的定义，存在 $\hat{x} \in \mathbb{R}^n$ 使得

```
$f^*(p) \ge \hat{x} \cdot p - f(\hat{x}) > h.$
```

若 $\hat{x} \neq 0$，则

```
$f^*(q) \ge \hat{x} \cdot q - f(\hat{x}) = \hat{x} \cdot (q-p) + \hat{x} \cdot p - f(\hat{x}) \ge -\|q-p\| \|\hat{x}\| + \hat{x} \cdot p - f(\hat{x}) > h$
```

对所有 \( q \in B_r(p) \)，其中

\[ \varepsilon = \frac{\hat{x} \cdot p - f(\hat{x}) - h}{\|\hat{x}\|}. \]

若 \(\hat{x} = 0\)，我们可以取 \(V(p) = \mathbb{R}^n\)，因为 \(-f(0) > h\) 且对所有 \(q \in \mathbb{R}^n\)，\(f^*(q) \ge q \cdot 0 - f(0) = -f(0) > h\)。因此 \(f^*\) 在 \(\mathbb{R}^n\) 上是 lsc 的。

- (iii) 若存在 \(\bar{y} \in \mathbb{R}^n\) 使得 \(f(\bar{y}) = -\infty\)，则对所有 \(p\)，\(f^*(p) \ge p \cdot \bar{y} - f(\bar{y}) = +\infty\) 且 \(f^*\) 恒等于 \(+\infty\)。
- (iv) 来自引理 8.1(i) 的两端定义域相对内部的等价性。因此只需证明定义域的等价性。若 \(f\) 为凸 lsc，则 \(f^{**} = f\) 且 \(\text{dom } f^{**} = \text{dom } f\)。由第 (ii) 部分，若 \(\text{dom } f \neq \emptyset\)，则 \(f^* : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}\) 且 \(f^*\) 为凸 lsc。若 \(\text{dom } f^* = \emptyset\)，则对所有 \(x^* \in \mathbb{R}^n\)，

\[ y \cdot x^* - f^*(x^*) = -\infty \Rightarrow f(y) = f^{**}(y) = -\infty \]

这与 \(f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}\) 的事实矛盾。逆命题的证明同样适用，将 \(f\) 替换为 \(f^*\)，因为 \(f^* : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}\) 且 \(f^*\) 为凸 lsc。因此 \(\text{dom } f^{**} \neq \emptyset\)，且由于 \(f^{**} = f\)，\(\text{dom } f \neq \emptyset\)。

## 示例 9.2（练习 10.10）。

对于 \(f(x) = a \cdot x + b\)，

\[ f^*(x^*) = \begin{cases} -b, & \text{if } x^* = a \\ +\infty, & \text{if } x^* \neq a \end{cases} \quad \text{and} \quad f^{**}(x) = a \cdot x + b = f(x). \]

对于 \(f(x) = \|x\|\)，

\[ f^*(x^*) = \begin{cases} 0, & \text{if } \|x^*\| \le 1 \\ +\infty, & \text{if } \|x^*\| > 1 \end{cases} \quad \text{and} \quad f^{**}(x) = \|x\| = f(x). \]

对于凹函数 \(x \mapsto f(x) = -x^2\)，有 \(f^* \equiv +\infty\) 且 \(f^{**} \equiv -\infty\)。对于函数 \(x \mapsto f(x) = \sin x\)，有 \(f^*(0) = 1\)，对 \(p \neq 0\) 有 \(f^*(p) = +\infty\)，且 \(f^{**} \equiv -1\)。

## 示例 9.3（练习 10.11）。

对于正半定矩阵 \(A\) 及 \(f(x) = \frac{1}{2}(Ax) \cdot x + b \cdot x\)，

\[ \begin{cases} f^*(Ay + b) = \frac{1}{2}(Ay) \cdot y, & \forall y \in \mathbb{R}^n \\ f^*(x^*) = +\infty, & \forall x^* \notin \text{Im } A + b \end{cases} \]

且 \(\text{dom } f^* = b + A\mathbb{R}^n\)。\(f^*\) 定义良好，因为对于满足 \(Ay_1 + b = x^* = Ay_2 + b\) 的 \(y_1, y_2\)，有 \(y_2 - y_1 \in \text{Ker } A\) 且 \(Ay_1 \cdot y_1 = Ay_2 \cdot y_1 = Ay_1 \cdot Ay_2 = y_2 \cdot Ay_2\)。等价地，

\[ f^*(x^*) = \left\{ \begin{array}{ll} \sup_{y \in \mathbb{R}^n, Ay + b = x^*} \frac{1}{2}(Ay) \cdot y, & \text{if } x^* \in b + A\mathbb{R}^n \\ +\infty, & \text{if } x^* \notin b + A\mathbb{R}^n. \end{array} \right. \]

若 \(A\) 为正定矩阵，则 \(A\) 可逆，\(\text{Im } A + b = \mathbb{R}^n\)，且

\[ f^*(x^*) = \frac{1}{2}(A^{-1}(x^* - b)) \cdot (x^* - b), \quad \forall x^* \in \mathbb{R}^n. \]

## 示例 9.4。

对于 \( f(x) = \|x\|^p/p, 1 < p < \infty \)，

```
\( f^*(x^*) = \frac{1}{q}\|x^*\|^q, \frac{1}{q} + \frac{1}{p} = 1, \text{ and } f^{**}(x) = \frac{1}{p}\|x\|^p = f(x). \)
```

对于指数函数 \( f(x) = \beta e^{a x}, \beta > 0, a > 0 \)，

```
\( f^* (x^*) = \begin{cases} \frac{x^*}{a} \left( \ln \frac{x^*}{\beta a} - 1 \right), & \text{if } x^* > 0 \\ 0, & \text{if } x^* = 0 \\ +\infty, & \text{if } x^* < 0. \end{cases} \)
```

## 示例 9.5。

对于 \( f(x) = \|x-a\|, a \in \mathbb{R}^n \)，

```
\( f^*(x^*) = x^* \cdot a + I_{\overline{B}(0)}(x^*). \quad (9.21) \)
```

考虑估计

```
\( x^* \cdot x - \|x-a\| = x^* \cdot a + x^* \cdot (x-a) - \|x-a\| \le x^* \cdot a + (\|x^*\| - 1)\|x-a\|. \)
```

若 \( \|x^*\| \le 1 \)，则在 \( x=a \) 处取得的对 \( x \) 的上确界为 0；若 \( \|x^*\| > 1 \)，则对 \( x \) 的上确界为 \( +\infty \)。这得出上述表达式。

## 示例 9.6（练习 10.12）。

给定两个正规函数 \( f, g : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \)，它们的次卷积定义为

```
\( (f \square g)(x) \stackrel{\text{def}}{=} \inf_{y \in \mathbb{R}^n} [f(x-y) + g(y)] \quad (9.22) \)
```

其 Fenchel-Legendre 变换由以下给出

```
\( (f \square g)^* = f^* + g^*. \quad (9.23) \)
```

此外，若 \( f \) 和 \( g \) 为凸函数，则 \( f \square g \) 为凸函数。对于 \( f(x) = \|x\|_{\mathbb{R}^n} \) 和 \( g = I_U \)（非空集合 \( U \subset \mathbb{R}^n \) 的指示函数），\( f \square g = d_U \)，即到 \( U \) 的距离函数。因此，若 \( U \) 为凸集，则 \( I_U \) 和 \( d_U \) 为凸函数。

## 示例 9.7（练习 10.13）。

- (i) 设 \( B : \mathbb{R}^n \to \mathbb{R}^m \) 为线性映射，\( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \)，并定义边际值函数

```
\( (Bf)(y) \stackrel{\text{def}}{=} \begin{cases} \inf_{x \in \mathbb{R}^n} \{f(x) : Bx = y\}, & \text{if } y \in \text{Im } B \\ +\infty, & \text{if } y \notin \text{Im } B. \end{cases} \quad (9.24) \)
```

其 Fenchel-Legendre 变换为 \( (Bf)^* = f^* \circ B^\top \)，且若 \( f \) 为凸函数，则 \( Bf \) 为凸函数。



(ii) 设 \( A : \mathbb{R}^m \to \mathbb{R}^n \) 为线性映射，\( g : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \)。直接计算得出

\[
(g \circ A)^*(y^*) = \sup_{y \in \mathbb{R}^m} \{ y^* \cdot y - g(Ay) \},
\]

\[
(A^T g)^*(y^*) = \begin{cases} \inf_{x \in \mathbb{R}^n} \{ g^T(x) : A^T x = y^* \}, & \text{if } y^* \in \text{Im } A^T \\ +\infty, & \text{if } y^* \notin \text{Im } A^T. \end{cases}
\]

一般而言，\( (g \circ A)^* \neq A^T g^* \)。然而，根据第(i)部分，我们有

\[
(g^{**} \circ A)^* = (A^T g^*)^{**}
\]

并且，当 \( g \) 为凸函数时，我们得到公式

\[
(cl \, g \circ A)^* = cl \, (A^T g^*)
\]

（参见 R. T. ROCKAFELLAR [1, p. 38, Thm. 16.1, p. 142]）。

## 9.3 下半连续凸化与 Fenchel-Legendre 二重变换

### 定义 9.2.

函数 \( f : \mathbb{R}^n \to \overline{\mathbb{R}} \) 的下半连续凸化定义如下：

- (i) 如果 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) 且存在 \( \mathbb{R}^n \) 上的下半连续凸函数 \( g \)，使得在 \( \mathbb{R}^n \) 上 \( g \le f \)，定义

\[
\overline{\text{co}} \, f(x) \stackrel{\text{def}}{=} \sup_{\substack{g : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \\ g \, \text{convex lsc on} \, \mathbb{R}^n \\ g \le f \, \text{on} \, \mathbb{R}^n}} g(x), \quad x \in \mathbb{R}^n; \quad (9.25)
\]

- (ii) 否则，对所有 \( x \in \mathbb{R}^n \)，令 \( \overline{\text{co}} \, f(x) \stackrel{\text{def}}{=} -\infty^{20} \)。

在情况(i)中，我们说 \( f \) 是可下半连续凸化的。

我们有以下性质。

### 定理 9.5. 设 \( f : \mathbb{R}^n \to \overline{\mathbb{R}} \)。

- (i) 如果 \( f \equiv +\infty \)，则 \( f^* \equiv -\infty \) 且

\[
\forall x \in \mathbb{R}^n, \quad \overline{\text{co}} \, f(x) = \sup_{\substack{\ell \in \mathcal{A} \\ \ell \le f \, \text{on} \, \mathbb{R}^n}} \ell(x) = f^{**}(x) = +\infty. \quad (9.26)
\]

- (ii) 如果 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \)，\( \text{dom } f \neq \emptyset \)，且存在 \( \ell \in \mathcal{A} \) 使得对所有 \( x \in \mathbb{R}^n \) 有 \( \ell(x) \le f(x) \)，则 \( f^* : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) 是下半连续凸函数，且

\[
\forall x \in \mathbb{R}^n, \quad \overline{\text{co}} \, f(x) = \sup_{\substack{\ell \in \mathcal{A} \\ \ell \le f \, \text{on} \, \mathbb{R}^n}} \ell(x) = f^{**}(x). \quad (9.27)
\]

20 回顾，按照惯例，恒等于 \( -\infty \) 的函数是下半连续凸函数。

- (iii) 如果存在 \(\tilde{x} \in \mathbb{R}^n\) 使得 \(f(\tilde{x}) = -\infty\)，或者对于每个 \(\ell \in \mathcal{A}\)，都存在 \(\tilde{x} \in \mathbb{R}^n\) 使得 \(\ell(\tilde{x}) > f(\tilde{x})\)，则对所有 \(p \in \mathbb{R}^n\) 有 \(f^*(p) = +\infty\) *并且*

\[
\forall x \in \mathbb{R}^n, \quad f^{**}(x) = -\infty = \overline{\text{co}} f(x). \quad (9.28)
\]

- (iv) 如果 \(f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}\) 是凸且下半连续的，则

\[
\forall x \in \mathbb{R}^n, \quad f(x) = \overline{\text{co}} f(x) = \sup_{\substack{\ell \in \mathcal{A} \\ \ell \le f \text{ on } \mathbb{R}^n}} \ell(x) = f^{**}(x). \quad (9.29)
\]

### 推论 1.

- (i) 对于任何函数 \(^{21} f : \mathbb{R}^n \to \overline{\mathbb{R}}\)，我们有

\[
\overline{\text{co}} f = f^{**} \quad \text{and} \quad f^* = (\overline{\text{co}} f)^*. \quad (9.30)
\]

- (ii) \(f : \mathbb{R}^n \to \overline{\mathbb{R}}\) 是可下半连续凸化的，当且仅当存在 \(\ell \in \mathcal{A}\) 使得对所有 \(x \in \mathbb{R}^n\) 有 \(\ell(x) \le f(x)\)。在这种情况下，\(f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}\) 且

\[
\overline{\text{co}} f(x) = \sup_{\substack{\ell \in \mathcal{A} \\ \ell \le f \text{ on } \mathbb{R}^n}} \ell(x) = f^{**}(x). \quad (9.31)
\]

Fenchel-Legendre 二重变换有效地构造了函数 \(f\) 的下半连续凸化。特别是，所有下有界的函数 \(f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}\) 都是可下半连续凸化的。然而，Fenchel-Legendre 变换不区分函数 \(f\) 及其下半连续凸化 \(\overline{\text{co}} f\)。

定理 9.5 的证明. (i) 如果 \(f\) 恒等于 \(+\infty\)，则 \(f^*\) 恒等于 \(-\infty\)，\(f^{**}\) 恒等于 \(+\infty\)。而且，

\[
\overline{\text{co}} f(x) = \sup_{\substack{g: \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \\ g \text{ convex and lsc on } \mathbb{R}^n \\ g \le f \text{ on } \mathbb{R}^n}} g(x) \ge \sup_{\substack{\ell \in \mathcal{A} \\ \ell \le f \text{ on } \mathbb{R}^n}} \ell(x) = f^{**}(x) = +\infty,
\]

从而得出该恒等式。

(ii) 根据定理 9.4(i)。还剩下证明该恒等式。根据 \(\overline{\text{co}} \overline{\text{co}} f(x)\) 的定义以及定理 9.5 第(ii)部分，我们知道

\[
\overline{\text{co}} f(x) = \sup_{\substack{g: \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \\ g \text{ convex and lsc on } \mathbb{R}^n \\ g \le f \text{ on } \mathbb{R}^n}} g(x) \ge \sup_{\substack{\ell \in \mathcal{A} \\ \ell \le f \text{ on } \mathbb{R}^n}} \ell(x) = f^{**}(x)
\]

因为 \(\ell \in \mathcal{A}\) 是下半连续凸函数。反之，根据定理 9.2，我们知道对于所有下半连续凸函数 \(g\)，都有

\[
\forall x \in \mathbb{R}^n, \quad g(x) = \overline{\text{co}} g(x) = \sup_{\substack{\ell \in \mathcal{A} \\ \ell \le g \text{ on } \mathbb{R}^n}} \ell(x) \quad (9.32)
\]

\[
\Rightarrow \overline{\text{co}} f(x) = \sup_{\substack{g: \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \\ g \text{ convex and lsc on } \mathbb{R}^n \\ g \le f \text{ on } \mathbb{R}^n}} \sup_{\substack{\ell \in \mathcal{A} \\ \ell \le g \text{ on } \mathbb{R}^n}} \ell(x) = \sup_{\substack{\ell \in \mathcal{A} \\ \ell \le f \text{ on } \mathbb{R}^n}} \ell(x) \quad (9.33)
\]

- (iii) 在第一种情况下，如果存在 \(\tilde{x}\) 使得 \(f(\tilde{x}) = -\infty\)，则对所有 \(p\)

\[
f^*(p) \ge p \cdot \tilde{x} - f(\tilde{x}) = +\infty.
\]

在第二种情况下，对于所有 \(\ell \in \mathcal{A}\)，都存在 \(\tilde{x} \in \mathbb{R}^n\) 使得 \(\ell(\tilde{x}) > f(\tilde{x})\)。令 \(p \in \mathbb{R}^n\)。对每个 \(n \to \infty\)，考虑函数 \(\ell_n(x) = -n + p \cdot x\)。因此，存在 \(x_n\) 使得 \(\ell_n(x_n) = -n + p \cdot x_n > f(x_n)\)。于是

\[
f^*(p) \ge p \cdot x_n - f(x_n) > p \cdot x_n - (-n + p \cdot x_n) = n \to +\infty.
\]

- (iv) 根据定理 9.3。

推论 1 的证明. (i) 第一个恒等式源自定理 9.5。至于第二个，\(f^* = (f^*)^{**}\) 因为 \(f^*\) 是下半连续凸函数，且

\[
f^* = (f^*)^{***} = (f^{**})^* = (\overline{\text{co}} f)^*.
\]

- (ii) 如果 \(f\) 是可下半连续凸化的，则存在下半连续凸函数 \(g\) 使得 \(g \le f\)。但是，根据定理 9.2，存在 \(\ell \in \mathcal{A}\) 使得 \(\ell \le g\)。因此，存在 \(\ell \in \mathcal{A}\) 使得 \(\ell \le f\)。反之，如果存在 \(\ell \in \mathcal{A}\) 使得 \(\ell \le f\)，则 \(f\) 是可下半连续凸化的，因为 \(\ell\) 是下半连续凸函数。

指示函数的 Fenchel-Legendre 二重变换稍后将发挥重要作用。

### 示例 9.8. 考虑非空集合 \(U\) 的指示函数：

\[
I_U(x) \stackrel{\text{def}}{=} \begin{cases} 0, & \text{if } x \in U, \\ +\infty, & \text{if } x \notin U. \end{cases}
\]

按定义，\(I_U\) 的 Fenchel-Legendre 变换为

\[
(I_U)^*(x^*) = \sup_{x \in \mathbb{R}^n} x^* \cdot x - I_U(x) = \sup_{x \in U} x^* \cdot x,
\]

其中函数

\[
x^* \mapsto \sigma_U(x^*) \stackrel{\text{def}}{=} \sup_{x \in U} x^* \cdot x : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \quad (9.34)
\]

称为 \(U\) 的支撑函数。

我们现在证明 \((I_U)^{**} = I_{\overline{\text{co}} U}\) 且 \(\sigma_U = \sigma_{\overline{\text{co}} U}\)。按定义，\(\sigma_U \le \sigma_{\text{co}} U \le \sigma_{\overline{\text{co}} U}\)。给定 \(x^*\)，点 \(x, y \in U\)，以及 \(0 \le \lambda \le 1\)，

\[
\begin{aligned} \Rightarrow x^* \cdot (\lambda x + (1-\lambda)y) &= \lambda x^* \cdot x + (1-\lambda)x^* \cdot y \\ \Rightarrow x^* \cdot (\lambda x + (1-\lambda)y) \le \lambda \sup_{x \in U} x^* \cdot x + (1-\lambda) \sup_{y \in U} x^* \cdot y &= \sigma_U(x^*) \\ \Rightarrow \sup_{z \in \text{co} U} x^* \cdot z \le \sigma_U(x^*) \Rightarrow \sigma_{\text{co} U} \le \sigma_U. \end{aligned}
\]




同样，给定 \( x \in \overline{co}(U) \)，存在 \( \{x_n\} \subset co U \) 使得 \( x_n \to x \) 且
\( x^* \cdot x = x^* \cdot x_n + x^* \cdot (x - x_n) \le \sigma_{co U}(x^*) + x^* \cdot (x - x_n) \)

当 \( n \to \infty \) 时，\( x^* \cdot (x - x_n) \to 0 \) 且
\( x^* \cdot x \le \sigma_{co U}(x^*) \Rightarrow \sigma_{\overline{co} U}(x^*) \le \sigma_{co U}(x^*) \le \sigma_U(x^*) \Rightarrow \sigma_{\overline{co} U} = \sigma_{co U} = \sigma_U \).

由于 \( \overline{co} U \) 根据定理 7.2 是闭凸集，由引理 4.4 和示例 4.2，\( \mathbb{R}^n \) 的闭子集 \( \overline{co} U \) 的指示函数 \( I_{\overline{co} U} \) 在 \( \mathbb{R}^n \) 上是下半连续的，且根据定理 7.1，它是凸的。鉴于此，\( (I_{\overline{co} U})^{**} = I_{\overline{co} U} \) 且
\( (I_U)^* = \sigma_U = \sigma_{\overline{co} U} = (I_{\overline{co} U})^* \Rightarrow (I_U)^{**} = (I_{\overline{co} U})^{**} = I_{\overline{co} U} \).

### 示例 9.9（\( d_U \) 的 Fenchel-Legendre 变换）。

根据距离函数 \( d_U \) 的定义，

\( d_U^*(x^*) = \sup_{x \in \mathbb{R}^n} x^* \cdot x - d_U(x) = \sup_{x \in \mathbb{R}^n} [x^* \cdot x - \inf_{p \in U} \|x - p\|] \)
\( = \sup_{x \in \mathbb{R}^n} \sup_{p \in U} x^* \cdot x - \|x - p\| \)
\( = \sup_{p \in U} \sup_{x \in \mathbb{R}^n} x^* \cdot p + x^* \cdot (x - p) - \|x - p\| \)
\( = \sup_{p \in U} x^* \cdot p + \sup_{x \in \mathbb{R}^n} [x^* \cdot (x - p) - \|x - p\|] \)
\( = \sup_{p \in U} x^* \cdot p + \sup_{x \in \mathbb{R}^n} [x^* \cdot x - \|x\|] = \sigma_U(x^*) + I_{\overline{B_1(0)}}(x^*) \).

函数 \( d_U \) 和 \( I_U \) 在 \( \overline{U} \) 上均为零，且 Fenchel-Legendre 变换在 \( \overline{B_1(0)} \) 上重合。根据前一示例，\( \sigma_U = \sigma_{\overline{co} U} \)，因此

\( d_U^*(x^*) = \sigma_U(x^*) + I_{\overline{B_1(0)}}(x^*) = \sigma_{\overline{co} U}(x^*) + I_{\overline{B_1(0)}}(x^*) = d_{\overline{co} U}^*(x^*) \)
\( \Rightarrow d_U^{**} = d_{\overline{co} U}^{**} \text{ 且 } d_U^{**} = d_{\overline{co} U} \).

因此，我们对指示函数有相同的模式。二重变换给出了 \( U \) 的闭凸包。

## 9.4 目标函数及其 lsc 凸化函数的下确界

一般来说，具有一个全局下确界的目标函数可能有多个局部下确界，而凸函数只有一个下确界（既是局部的也是全局的）。如果对函数进行凸化并考虑凸化函数的下确界，我们便能得到初始函数的全局下确界。为此，首先与 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) 和 \( U \subset \mathbb{R}^n \) 关联函数

\( f_U(x) = \begin{cases} f(x), & \text{如果 } x \in U \\ +\infty, & \text{如果 } x \in \mathbb{R}^n \setminus U \end{cases} = f(x) + I_U(x) \quad (9.35) \)

如在 (3.5) 中定义。由定理 3.2 可得

\(\inf f(U) = \inf f_U(\mathbb{R}^n).\)

然后，我们对函数 \(f_U\) 进行 lsc 凸化。

### 定理 9.6. 对于任何函数 \(f : \mathbb{R}^n \to \overline{\mathbb{R}}\) 和 \(U, \emptyset \neq U \subset \mathbb{R}^n\),

\(\inf f(U) = \inf f_U(\mathbb{R}^n) = \inf (f_U)^{**}(\mathbb{R}^n) = -f_U^*(0).\) (9.36)

函数 \(L(x, x^*) = x^* \cdot x - f_U^*(x^*)\) 在 \(x\) 中是 lsc 凸的，在 \(x^*\) 中是 usc 凹的，且

\(\sup_{x^* \in \mathbb{R}^n} \inf_{x \in \mathbb{R}^n} [x^* \cdot x - f_U^*(x^*)] = -f_U^*(0) = \inf_{x \in \mathbb{R}^n} \sup_{x^* \in \mathbb{R}^n} [x^* \cdot x - f_U^*(x^*)].\) (9.37)

证明。我们已经知道 \(\inf f(U) = \inf f_U(\mathbb{R}^n) = -f_U^*(0)\)，且由定理 9.5 的推论 1 可知 \(\overline{co} f_U = (f_U)^{**}\)。还需要证明

\(\inf f_U(\mathbb{R}^n) = \inf \overline{co} f_U(\mathbb{R}^n)\) (9.38)

以建立等式链 (9.36)。按定义，对于所有 \(x \in \mathbb{R}^n\)，\(\overline{co} f_U(x) \le f_U(x)\) 且 \(\inf \overline{co} f_U(\mathbb{R}^n) \le \inf f_U(\mathbb{R}^n)\)。如果 \(\inf f_U(\mathbb{R}^n) = +\infty\)，则对所有 \(x\) 有 \(f_U(x) = +\infty\)，\(\overline{co} f_U(x) = co f_U(x) = +\infty\)，且 (9.38) 得到验证。如果 \(-\infty < m = \inf f_U(\mathbb{R}^n) < +\infty\)，则对所有 \(x \in \mathbb{R}^n\) 有 \(m = \inf f_U(\mathbb{R}^n) \le f_U(x)\) 且 \(f_U : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}\)。由于常数函数 \(m\) 属于 \(A\)，根据定理 9.5(ii) 对所有 \(x\) 有 \(m \le \overline{co} f_U(x)\)，我们得到 \(\inf f_U(\mathbb{R}^n) \le \inf f_U(\mathbb{R}^n) \le \inf f_U(\mathbb{R}^n)\)，且 (9.38) 得到验证。如果 \(\inf f_U(\mathbb{R}^n) = -\infty\)，则 \(\inf \overline{co} f_U(\mathbb{R}^n) \le \inf f_U(\mathbb{R}^n) = -\infty\)，且 (9.38) 得到验证。

\(L(x, x^*)\) 的性质是显而易见的。按 \((f_U)^{**}\) 的定义，

\(-f_U^*(0) = \inf (f_U)^{**}(\mathbb{R}^n) = \inf_{x \in \mathbb{R}^n} \sup_{x^* \in \mathbb{R}^n} [x^* \cdot x - f_U^*(x^*)]\)

这得出了 (9.37) 的后半部分。对于 sup-inf 我们有

\(\inf_{x \in \mathbb{R}^n} [x^* \cdot x - f_U^*(x^*)] = \begin{cases} -\infty, & \text{如果 } x^* \neq 0, \\ -f_U^*(0), & \text{如果 } x^* = 0 \end{cases} \implies \sup_{x^* \in \mathbb{R}^n} \inf_{x \in \mathbb{R}^n} [x^* \cdot x - f_U^*(x^*)] = -f_U^*(0)\)

这得出了 (9.37) 的前半部分。\(\square\)

## 9.5 原问题与对偶问题及 Fenchel 对偶性定理

我们在定理 9.6 中看到，对于任何 \(f : \mathbb{R}^n \to \overline{\mathbb{R}}\) 和 \(U, \emptyset \neq U \subset \mathbb{R}^n\),

\(\inf f(U) = \inf f_U(\mathbb{R}^n) = -f_U^*(0).\)

函数 \(f_U\) 是函数 \(f : \mathbb{R}^n \to \overline{\mathbb{R}}\) 的一个特例，对于这类函数，

\(\inf f(\mathbb{R}^n) = -f^*(0)\) (9.39)

按变换的定义。如果 $f_U$ 写成如下形式

$$f_U = f + I_U, \quad I_U(x) \stackrel{\text{定义}}{=} \begin{cases} 0, & \text{如果 } x \in U \\ +\infty, & \text{如果 } x \notin U, \end{cases}$$

其中 $I_U$ 是 $U$ 的指示函数，则

$$\inf f_U(\mathbb{R}^n) = \inf(f + I_U)(\mathbb{R}^n) = -(f + I_U)^*(0),$$

但最好能将右侧表示为 $f^*$ 和 $I_U^*$ 的函数，而不是 $(f + I_U)^*$。

考虑 $f: \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}, \text{dom } f \neq \varnothing$ 和第二个函数 $g: \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}, \text{dom } g \neq \varnothing$。在这些假设下，$f^*, g^*: \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ 以及和 $f(x) + g(x)$ 和 $g^*(x^*) + f^*(-x^*)$ 都定义良好。特别是，

$$\begin{aligned} -f(x) - g(x) &= [x^* \cdot x - g(x)] + [-x^* \cdot x - f(x)] \le g^*(x^*) + f^*(-x^*) \ \Rightarrow (f + g)^*(0) \le g^*(x^*) + f^*(-x^*) \ \Rightarrow \inf_{x \in \mathbb{R}^n} [f(x) + g(x)] = -(f + g)^*(0) \ge -g^*(x^*) - f^*(-x^*) \ \Rightarrow \inf_{x \in \mathbb{R}^n} [f(x) + g(x)] \ge \sup_{x^* \in \mathbb{R}^n} [-g^*(x^*) - f^*(-x^*)] \end{aligned}$$

利用由定理 9.6 可知的 $-(f + g)^*(0) = \inf_{x \in \mathbb{R}^n} [f(x) + g(x)]$ 这一事实。

### 定理 9.7（Fenchel 原问题与对偶问题）。设 $f, g: \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ 满足 $\text{dom } f \neq \varnothing$ 和 $\text{dom } g \neq \varnothing$。

- (i) 所谓的原问题与对偶问题的关系如下：

$$ \underbrace{\inf_{x \in \mathbb{R}^n} [f(x) + g(x)]}_{\text{原问题}} \ge \underbrace{\sup_{x^* \in \mathbb{R}^n} [-g^*(x^*) - f^*(-x^*)]}_{\text{对偶问题}} $$

更精确地说，

$$\begin{aligned} \inf_{x \in \mathbb{R}^n} (f + g)^{**}(x) &= \inf_{x \in \mathbb{R}^n} [f(x) + g(x)] \\ \inf_{x \in \mathbb{R}^n} [f(x) + g(x)] &\ge \inf_{x \in \mathbb{R}^n} [g^{**}(x) + f^{**}(x)] \ge \sup_{x^* \in \mathbb{R}^n} [-g^*(x^*) - f^*(-x^*)]. \end{aligned}$$

- (ii) 如果在 (9.42) 中取等号，则

$$ \inf_{x \in \mathbb{R}^n} (f + g)^{**}(x) = \inf_{x \in \mathbb{R}^n} [f(x) + g(x)] = \inf_{x \in \mathbb{R}^n} [g^{**}(x) + f^{**}(x)]. $$

不等式 (9.42) 的左侧称为 *原问题值*，右侧称为 *对偶值*。当不等式严格时，我们说存在 *对偶间隙*。需要注意的是，对于 *原问题*，

$$ \inf_{x \in \mathbb{R}^n} [f(x) + g(x)], $$



两个函数的和 f + g 不一定是下半连续凸，而对于对偶问题，

```
\sup_{x \in \mathbb{R}^n} [-g^*(x^*) - f^*(-x^*)] = - \inf_{x \in \mathbb{R}^n} [g^{**}(x) + f^{**}(-x)], \quad \text{lsc convex} \quad (9.45)
```

和 g^*(x*) + f^*(-x*) 是下半连续凸。因此，如果 g^* 和 f^* 易于计算，且原问题的最优值等于对偶问题的最优值，则原问题的下确界可以由两个下半连续凸函数之和的下确界得到。

Proof. (i) 从前面的讨论出发，但应用于 g** 而非 g，

```
\inf_{x \in \mathbb{R}^n} [g^{**}(x) + f^{**}(x)] \ge \sup_{x^* \in \mathbb{R}^n} [-g^*(x^*) - f^*(-x^*)],
```

因为 g* = (g**)*。而且，由于 g** <= g 且 f** <= f，

```
\inf_{x \in \mathbb{R}^n} (f + g)^{**}(x) = \inf_{x \in \mathbb{R}^n} [f(x) + g(x)] \ge \inf_{x \in \mathbb{R}^n} [g^{**}(x) + f^{**}(x)]. \quad (9.46)
```

(ii) 由于 g* = (g**)* 且 f* = (f**)*，由对 g** 和 f** 应用部分 (i) 得，

```
\sup_{x \in \mathbb{R}^n} [-g^*(x^*) - f^*(-x^*)] = \sup_{x^* \in \mathbb{R}^n} [-(g^{**})^*(x^*) - (f^{**})^*(-x^*)]
\le \inf_{x \in \mathbb{R}^n} [g^{**}(x) + f^{**}(x)].
```

当 (9.42) 中取等号时，将上述最后不等式与不等式 (9.46) 结合，可得恒等式 (9.43)。

由于 Fenchel-Legendre 变换不区分函数 g 及其下半连续凸化 g**，对偶问题最多只能给出以下下半连续凸问题的解：

```
\inf_{x \in \mathbb{R}^n} [g^{**}(x) + f^{**}(x)], \quad (9.47)
```

它如部分 (i) 所示介于原问题和对偶问题之间。当 (9.42) 中取等号时，它们全部相等。

例如，取 g = 0，此时若 x* = 0 则 g^*(x*) = 0，若 x* != 0 则 g^*(x*) = +infinity。这给出

```
-f^*(-x^*) - g^*(x^*) = \begin{cases} -f^*(0), & \text{if } x^* = 0 \\ -\infty, & \text{if } x^* \neq 0 \end{cases}
```

```
\Rightarrow \sup_{x^* \in \mathbb{R}^n} [-f^*(-x^*) - g^*(x^*)] = -f^*(0) = \inf_{x \in \mathbb{R}^n} f(x) = \inf_{x \in \mathbb{R}^n} [f(x) + g(x)],
```

因为，根据 f^* 的定义，inf_{x \in \mathbb{R}^n} f(x) = -f^*(0)。在这种情况下，对于 g = 0 且 g* 非恒等于零的函数，在 (9.41) 中取等号！恒等于零的函数无非就是 R^n 上的指示函数 I_{R^n}。

规律现在已清晰。给定 g = I_U，即非空闭凸集 U 的指示函数，以及在 U 上待最小化的目标函数 f : R^n -> R，我们有

```
\inf f(U) = \inf_{x \in \mathbb{R}^n} [f(x) + I_U(x)].
```

\( I_U \) 的 Fenchel–Legendre 变换是 \( U \) 的支持函数：

\(\sigma_U(x^*) \stackrel{\text{def}}{=} I_U^*(x^*) = \sup_{x \in \mathbb{R}^n} [x^* \cdot x - I_U(x)] = \sup_{x \in U} x^* \cdot x \quad (9.48)\)

\(\inf_{x \in \mathbb{R}^n} [f(x) + I_U(x)] \leq \sup_{x^* \in \mathbb{R}^n} [-f^*(-x^*) - \sigma_U(x^*)] = -\inf_{x^* \in \mathbb{R}^n} [f^*(-x^*) + \sigma_U(x^*)].\)

对形式为 \( f+g \) 的函数（其中 \( f \) 和 \( g \) 为关于下确界的适当凸函数）的系统研究导出了 Fenchel 对偶定理，该定理给出了 (9.42) 中取等号的充分条件。显然，要取等号，必须满足

\(\text{either } \dom f \cap \dom g \neq \varnothing \text{ or } \dom g^* \cap (-\dom f^*) \neq \varnothing \quad (9.49)\)

要取等号，因为 \(\dom f \cap \dom g = \varnothing\) 和 \(\dom g^* \cap (-\dom f^*) = \varnothing\) 蕴含

\(+\infty = \inf_{x \in \mathbb{R}^n} [f(x) + g(x)] > -\inf_{x^* \in \mathbb{R}^n} [g^*(x^*) + f^*(-x^*)] = -\infty.\)

但条件 (9.49) 可以加强以得到充分条件。

## Theorem 9.8. 设 \( f, g : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) 为定义域分别满足 \(\operatorname{dom} f \neq \varnothing\) 和 \(\operatorname{dom} g \neq \varnothing\) 的凸函数。则

\(\inf_{x \in \mathbb{R}^n} [f(x) + g(x)] = -\inf_{x^* \in \mathbb{R}^n} [g^*(x^*) + f^*(-x^*)] \quad (9.50)\)

当

- (a) 要么 \(\ri(\dom f) \cap \ri(\dom g) \neq \varnothing\)，
- (b) 或者 \( f \) 和 \( g \) 为下半连续且 \(\ri(\dom g^*) \cap \ri(-\dom f^*) \neq \varnothing\)，

其中 \(\ri\) 是 \(\mathbb{R}^n\) 子集 \( X \) 的相对内部。

因此，对于凸函数 \( g : \mathbb{R}^n \to \mathbb{R} \)（\(\dom f = \mathbb{R}^n\)）以及满足 \(\ri(\dom f) \neq \varnothing\) 的凸函数 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \)，条件 (a) 得到满足。例如，\( f \) 可以是 \(\mathbb{R}^n\) 非空凸子集 \( U \) 的指示函数。

通过引入函数 \(\gamma(x) = -f(-x)\)（其 \(\dom \gamma = \dom f\)，而非 \( f \)），可以得到一个更具对称性的公式，但代价是需要额外的定义：

\(\gamma_*(x^*) \stackrel{\text{def}}{=} \inf_{x \in \mathbb{R}^n} [x^* \cdot x - \gamma(x)] \quad (9.51)\)

切勿与 \(\gamma^*\) 混淆。容易验证

\(f^*(-x^*) = \sup_{x \in \mathbb{R}^n} [-x^* \cdot x - f(x)] = \sup_{x \in \mathbb{R}^n} [-x^* \cdot x + \gamma(x)] = -\inf_{x \in \mathbb{R}^n} [x^* \cdot x - \gamma(x)]\)

\(\Rightarrow \gamma_*(x^*) = -f^*(-x^*)\) 且 \(\dom \gamma_* = -\dom f^*\)。

在对 g 和 f = -gamma 的初始假设下，我们得到

```
\inf_{x \in \mathbb{R}^n} [g(x) - \gamma(x)] \ge \sup_{x^* \in \mathbb{R}^n} [\gamma_*(x^*) - g^*(x^*)] \quad (9.52)
```

然而，这既不增加问题的内容，也无助于求解。这更多是审美和形式主义的问题。

## 定理 9.9. 设 \(g : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}\) 为关于下确界的适当凸函数，\(\gamma : \mathbb{R}^n \to \mathbb{R} \cup \{-\infty\}\) 为关于上确界的适当凹函数。则

```
\inf_{x \in \mathbb{R}^n} [g(x) - \gamma(x)] = \sup_{x^* \in \mathbb{R}^n} [\gamma_*(x^*) - g^*(x^*)] = -\inf_{x^* \in \mathbb{R}^n} [g^*(x^*) - \gamma_*(x^*)] \quad (9.53)
```

当

- (a) 要么 ri(dom g) ∩ ri(dom gamma) ≠ ∅，
- (b) 或者 g 为下半连续，gamma 为上半连续，且 ri(dom g^*) ∩ ri(dom gamma_*) ≠ ∅，

其中 ri X 是 R^n 子集 X 的相对内部。

## 10 练习

### 练习 10.1.

设 f, g : R^n -> R U {+infty} 为在 R^n 点 a 处下半连续的两个函数。证明以下函数在 a 处下半连续：

- (i) (f+g)(x) 定义为 f(x) + g(x)；以及 (ii) 对任意 alpha >= 0，(alpha f)(x) 定义为 alpha f(x)。

### 练习 10.2.

给定 f : R^n -> R，证明 f 在 a 处连续当且仅当 f 在 a 处既下半连续又上半连续。

### 练习 10.3.

设 f : R^n -> R U {+infty} 和 g : R^n -> R U {+infty} 为在 a 处的两个下半连续函数。证明函数

```
(f \wedge g)(x) \stackrel{\text{def}}{=} \inf \{f(x), g(x)\}
```

在 a 处下半连续。

### 练习 10.4.

设 {f_alpha}_{alpha in A}，f_alpha : R^n -> R U {+infty}，为一族函数，其中索引集 A 可能为无限集。其上包络定义为

```
f(x) \stackrel{\text{def}}{=} \sup_{\alpha \in A} f_\alpha(x), \, x \in \mathbb{R}^n.
```

若对 A 中每个 alpha，f_alpha 在 R^n 的 x0 处下半连续，证明 f 在 x0 处下半连续。

### 练习 10.5.

考虑以下函数：

```
f(x) \stackrel{\text{def}}{=} \begin{cases} 0, & \text{if x is rational} \\ 1, & \text{if x is irrational.} \end{cases}
```

证明 \( f \) 在每个有理数点处下半连续但不上半连续；证明 \( f \) 在每个无理数点处上半连续但不下半连续。

### 练习 10.6.

考虑一个下半连续函数 \( f : \mathbb{R}^n \to \mathbb{R} \)。在以下每种情况下，证明或给出反例。

- (i) 函数 \( f(x)^2 \) 在 \( \mathbb{R}^n \) 上是否下半连续？
- (ii) 函数 \( e^{f(x)} \) 在 \( \mathbb{R}^n \) 上是否下半连续？
- (iii) 函数 \( e^{-f(x)} \) 在 \( \mathbb{R}^n \) 上是否上半连续？
- (iv) 函数（此处 \( n=1 \)）
  \( F(x) \stackrel{\text{def}}{=} \begin{cases} f(x), & \text{if } x \ge 0 \\ 0, & \text{if } x < 0 \end{cases} \)
  在 \( \mathbb{R} \) 上是否下半连续？

### 练习 10.7.

考虑函数

\( f(x) = |x|^{17} - x + 3x^2, \quad x \in \mathbb{R} \).

- (i) \( f \) 在 \( \mathbb{R} \) 上是否存在极小点？若存在，请提供证明的要素。
- (ii) 假设 \( f \) 在 \( \mathbb{R} \) 上存在极小点，证明它们为正或零（\( x \ge 0 \)）。

### 练习 10.8.

设 \( A \) 为一个 \( n \times n \) 矩阵，\( b \) 为 \( \mathbb{R}^n \) 中的向量。定义函数

\( f(x) \stackrel{\text{def}}{=} \frac{1}{2} A x \cdot x + b \cdot x, \quad x \in \mathbb{R}^n \).

- (i) 给出 \( A \) 和 \( b \) 的必要充分条件，使得 \( f \) 在 \( \mathbb{R}^n \) 上凸。
- (ii) 给出 \( A \) 和 \( b \) 的必要充分条件，使得 \( f \) 在 \( \mathbb{R}^n \) 上有唯一极小点。
- (iii) 给出 \( A \) 和 \( b \) 的必要充分条件，使得 \( f \) 在 \( \mathbb{R}^n \) 上有极小点。
- (iv) 与以下矩阵 \( A \) 和向量 \( b \) 关联的函数 \( f \) 是否在 \( \mathbb{R}^2 \) 上凸：
  \( A = \begin{bmatrix} 3 & 1 \\ -1 & 2 \end{bmatrix}, b = \begin{bmatrix} -2 \\ 1 \end{bmatrix} \quad \text{和} \quad A = \begin{bmatrix} 2 & 4 \\ 4 & 1 \end{bmatrix}, b = \begin{bmatrix} -1 \\ 1 \end{bmatrix}? \)





### 练习 10.9.

设 \( A \) 为一个对称的 \( n \times n \) 正定矩阵，\( b \) 为 \( \mathbb{R}^n \) 中的一个向量。证明函数
\[ f(x) \stackrel{\text{def}}{=} \frac{1}{2} A x \cdot x + b \cdot x, \quad x \in \mathbb{R}^n \]
在 \( \mathbb{R}^n \) 上是强凸的。

### 练习 10.10.

求出并证明下列函数的 Fenchel–Legendre 变换：(i) \( f(x) = a \cdot x + b \),
\[ f^*(x^*) = \begin{cases} -b, & \text{if } x^* = a \\ +\infty, & \text{if } x^* \neq a \end{cases} \quad \text{且} \quad f^{**}(x) = a \cdot x + b = f(x); \]
以及 (ii) \( f(x) = \|x\| \),
\[ f^*(x^*) = \begin{cases} 0, & \text{if } \|x^*\| \le 1 \\ +\infty, & \text{if } \|x^*\| > 1 \end{cases} \quad \text{且} \quad f^{**}(x) = \|x\| = f(x). \]

### 练习 10.11.

考虑函数
\[ f(x) \stackrel{\text{def}}{=} \frac{1}{2} A x \cdot x + b \cdot x, \]
其中 \( A \) 是一个 \( n \times n \) 对称矩阵，\( b \in \mathbb{R}^n \)。求出并证明当 \( A \) 为 (i) 正定和 (ii) 半正定时的 Fenchel–Legendre 变换。

### 练习 10.12.

两个函数 \( f, g : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) 的下卷积定义为
\[ (f \square g) \stackrel{\text{def}}{=} \inf_{y \in \mathbb{R}^n} [f(x - y) + g(y)]. \tag{10.1} \]

- (i) 求 \( f \square g \) 的 Fenchel–Legendre 变换。
- (ii) 证明若 \( f \) 和 \( g \) 都是凸的，则 \( f \square g \) 是凸的。
- (iii) 计算 \( f(x) = \|x\|_{\mathbb{R}^n} \) 和 \( g = I_U \)（非空集合 \( U \subset \mathbb{R}^n \) 的指示函数）的 \( f \square g \)。

### 练习 10.13.

- (i) 设 \( B : \mathbb{R}^m \to \mathbb{R}^n \) 为一个线性映射，\( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \)，并定义 *边际值函数*
  \[ (Bf)(y) \stackrel{\text{def}}{=} \begin{cases} \inf_{x \in \mathbb{R}^n} \{ f(x) : Bx = y \}, & \text{if } y \in \text{Im } B \\ +\infty, & \text{if } y \notin \text{Im } B. \end{cases} \tag{10.2} \]
  证明 \( (Bf)^* = f^* \circ B^T \)，且若 \( f \) 是凸的，则 \( Bf \) 和 \( (Bf)^* \) 都是凸的。

- (ii) 设 \( A : \mathbb{R}^m \to \mathbb{R}^n \) 为一个线性映射，\( g : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \)。证明
  \[ (g^{**} \circ A)^* = (A^T g^{**})^{**} \]
  且当 \( g \) 为凸函数时，得到公式
  \[ (cl g \circ A)^* = cl (A^T g^*) \]
  （参见 R. T. ROCKAFELLAR [1, p. 38, Thm. 16.1, p. 142]）。

![](img/5414775b3c1dab235750c9da1042cf00_80_0.png)

## 第 3 章
### 半可微性、可微性、连续性与凸性

### 1 引言

据一些历史学家所述，微分学或无穷小微积分非常早就隐含存在了。例如，数学家兼天文学家阿利耶波多（Aryabhata，476–550 公元）在 499 公元使用了无穷小的概念，并将一个天文学问题表示为基本微分方程的形式。1 对另一些历史学家而言，微分学是在 17 世纪发明的。

接受这一第二种观点，微分学的最初思想以及计算函数极值的规则可追溯至皮埃尔·德·费马（Pierre de Fermat）2 在 1638 年。他发展了一种称为 maximis et minimis 的方法，用于确定各种曲线的极大值、极小值和切线，该方法等价于微分。3 关于函数、导数和积分概念的思想在整个 17 世纪得到发展。普遍认为，导数概念归功于莱布尼茨（Leibniz）4 和牛顿（Newton）。5 费马关于函数极值的规则随后事实上被概括为 f′(x) = 0 的形式。它被用于 1691 年罗尔（Rolle）6 定理的证明，进而导致 1696 年洛必达（l’Hôpital）7 法则。

1 George G. Joseph, 《孔雀的顶峰》（The Crest of the Peacock），普林斯顿大学出版社（2000），第 298–300 页。
2 皮埃尔·德·费马（Pierre de Fermat，1601–1665）。
3 首次写于 1638 年给梅森（Mersenne，当时正与众多科学家通信，笛卡尔去世时他排第二）的一封信，该方法的第一个印刷版本可见于埃里贡（Herigone）所著《数学曲线补编》（Supplementum Curvis Mathematicis）第五卷（1642），直至 1679 年才出现在《各种数学著作》（Variia opera mathematica）中，标题为《寻求极大极小值方法》（Methodus ad disquirendam Maximin et Minimam），随后是《曲线切线论》（De tangentibus linearum curvarum）。
4 戈特弗里德·威廉·莱布尼茨（Gottfried Wilhelm Leibniz，1646–1716）。
5 艾萨克·牛顿爵士（Sir Isaac Newton，1643–1726）。
6 米歇尔·罗尔（Michel Rolle，1652–1719）。
7 吉约姆·弗朗索瓦·安托万·洛必达（Guillaume François Antoine de l’Hôpital，1661–1704）。

牛顿主要论著^8 的出版花费了许多年，而莱布尼茨率先出版（Nova methodus，^9 1684 年），整个学科随后因两位微积分发明者之间的优先权争议而蒙受污点。

> "在早期微积分中，使用无穷小量被认为不严谨，并受到许多作者的激烈批评，最著名的是米歇尔·罗尔和伯克利主教。伯克利主教在其 1734 年的著作 *《分析家》* 中著名地将无穷小量描述为“消失量的幽灵”。包括麦克劳林在内的几位数学家试图证明使用无穷小量的合理性，但直到 150 年后，由于柯西和魏尔特拉斯的工作，人们终于找到了避免仅仅“无穷小量概念”的方法，从而使微分学和积分学的基础变得坚实。在柯西的著作中，我们发现了一种多样的基础方法谱系，包括用无穷小量定义连续性，以及在微分定义中对 $(\epsilon, \delta)$-极限定义的一种（有些不精确）原型。在魏尔特拉斯的工作中，极限概念被形式化，无穷小量被消除。在魏尔特拉斯工作之后，基于极限而非无穷小量来构建微积分最终变得普遍。魏尔特拉斯形式化的这种方法被称为标准微积分。非正式地，“无穷小微积分”这一名称通常用来指代魏尔特拉斯的方法"（参见 Wikipedia，无穷小微积分)。

要表征多元光滑函数的极值，经典概念是由弗雷歇（Fréchet）推广到函数空间（因此是无穷维空间）的 *全微分*。然而，优化中的重要函数类并不以这种意义 *可微*。事实上，表征极值的第一个自然概念是极值点处的 *方向导数*。在本章中，我们将回到 *第一变分* 和 *微分* 的较古老概念，这些概念将被放宽为半可微函数的较弱概念。

尽管如此，方向导数或半导数的存在并不能保证全微分或简单梯度（关于方向的线性）的存在。我们将看到，伽托半微分（或第一变分）不足以保持全微分的基本性质，例如函数的连续性和函数复合的链式法则。正是哈达马德意义上的更强半微分，才能在保持这两个性质的同时扩展经典可微函数的家族，并向微积分中添加新的函数运算，这些运算将构成 *半微分微积分*。例如，有限（以及在某些情况下无限）个哈达马德半可微函数族的下包络和上包络是哈达马德半可微的。还将证明，在优化中起核心作用的连续凸函数（如我们在第 2 章中所见）是哈达马德半可微的。

8 《流形法》（The Method of Fluxions）完成于 1671 年，出版于 1736 年，以及 *自然哲学的数学原理（*Philosophiae Naturalis Principia Mathematica*）*，常被称为 *《原理》（*Principia*）*，1687 年和 1726 年（第三版）。9 《极大极小值及其切线的新方法，不涉及分数或无理数量，也不为这些构造某种微积分种类》（*Nova methodus pro maximis et minimis, itique tangentibus, qua nec fractas nec irrationales quantitates moratur, et fingere illis calculi genus*），发表于《学术期刊》（*Acta Eruditorum*，1684 年），该期刊于两年前在莱比锡创办。





本章重点介绍可微和半可微实值及向量值函数及其相关半微分微积分的性质。第2节回顾单实变量的实值函数。第2.2至2.4节回顾经典结果。

第3节讨论多实变量的实值函数。半微分和Hadamard半微分的概念被引入，追溯到当时的关注点，通过J. HADAMARD [2]于1923年和M. FRÉCHET [3]于1937年的论文。它们将用于充分表征经典可微分概念，这些概念将与Gateaux、Hadamard和Fréchet的名字相关联。

第3.5节集中讨论Lipschitz连续函数，对于这类函数，半可微的存在性意味着更强的Hadamard半可微的存在性。然而，这并不完全令人满意。例如，第2章例5.2中的距离函数$d_Y$在$\mathbb{R}^n$上是一致Lipschitz的。当$U$为凸集时，它是Hadamard半可微的，但对于糟糕的集合$U$，这种半可微性在某些点可能不存在！然而，由于$d_Y$是Lipschitz的，其微分商是有界的，且下极限和上极限都是有限数。在不深入云端、也不抛弃半微分概念的前提下，我们被引导通过在定义中将极限替换为下极限和上极限，来引入下半微分和上半微分的概念。这一想法使得可以放松Lipschitz函数的其他可微分概念。因此，Clarke$^{10}$于1975年开发的上半微分，以*广义方向导数*之名，放松了较旧的严格可微性概念。Clarke意义下的下半微分和上半微分被加入到半微分概念的集合中，这些概念将在第6节总结，并在第4章在必要最优性条件的背景下进行比较。一般来说，两个下半微分或上半微分的复合函数不适用经典链式法则，但将提供较弱的几何形式的链式法则。本节通过回顾$C^{(1)}$类和$C^{(p)}$类函数来结束。

第4节首先讨论方向可微凸函数的表征。随后通过半微分进行表征。还表明，凸函数在其定义域的内部点处是Hadamard半可微且连续的。在边界点处，Hadamard半微分被下Hadamard半可微性所取代。本节通过引入局部Lipschitz且在其定义域内部每一点都是Hadamard半可微的半凸函数和半凹函数来结束。

第5节探讨依赖于一组参数的下确界或上确界的半可微性这一重要问题。这类问题的一个例子是柱子抗屈曲剖面的最优设计，这是对称矩阵最小或最大特征值对参数依赖的一个特例。另一个例子是力学中关于定义机械部件形状的设计参数的*服从度*$^{11}$的下确界或上确界。

### 2 实变量的实值函数

在研究多实变量的实值函数之前，先考虑单实变量的函数（参见图3.1）。

### **定义 2.1.**

设\( f : \mathbb{R} \to \mathbb{R} \)为一个实变量的实值函数。

- (i) 若极限存在且为有限，则称函数\( f \)在\( x \in \mathbb{R} \)处从右可微（右可微）：

  \[
  \lim_{t \searrow 0^+} \frac{f(x+t) - f(x)}{t}
  \]
  (2.1)

  其中，\(\lim_{t \searrow 0^+}\)表示\( t $以严格正值趋向于0。该极限将记作\( df(x; +1) \)或\( df(x; 1) \)。

  若成立，则称\( f \)在\( x \in \mathbb{R} \)处从右连续（右连续）：

  \[
  \lim_{t \searrow 0^+} f(x+t) = f(x)
  \]
  (2.2)

- (ii) 若极限存在且为有限，则称函数\( f \)在\( x \in \mathbb{R} \)处从左可微（左可微）\(^{12}\)：

  \[
  \lim_{t \searrow 0^+} \frac{f(x-t) - f(x)}{t}
  \]
  (2.3)

  该极限将记作\( df(x; -1) \)。

  若成立，则称\( f \)在\( x \in \mathbb{R} \)处从左连续（左连续）：

  \[
  \lim_{t \searrow 0^+} f(x-t) = f(x)
  \]
  (2.4)

- (iii) 若极限存在且为有限，则称函数\( f \)在\( x \in \mathbb{R} \)处可微：

  \[
  \lim_{t \to 0} \frac{f(x+t) - f(x)}{t}
  \]
  (2.5)

  其中，\(\lim_{t \to 0}\)表示\( t \in \mathbb{R} $趋向于0。它将记作\( f'(x) \)、\( df(x)dx \)或\( f^{(1)}(x) \)。

在\( x \)处的右导数和左导数的概念，即我们稍后将在分别方向\( +1 \)和\( -1 \)上称之为\( x \)处的半微分的概念。右微分和左微分是Dini\(^{13}\)微分的特例，我们将在定义3.9中看到。

### **注释 2.1.**

若\( f \)在\( x \in \mathbb{R} \)处右可微，则具有正齐次性：

\[
\forall \alpha \ge 0, \quad df(x; \alpha t) \stackrel{\text{def}}{=} \lim_{t \searrow 0^+} \frac{f(x + \alpha t) - f(x)}{t} = \alpha df(x; +1), \quad df(x; 0) = 0; \quad (2.6)
\]

类似地，若\( f \)在\( x \in \mathbb{R} \)处左可微，则具有正齐次性：

\[
\forall \alpha \ge 0, \quad df(x; -\alpha t) \stackrel{\text{def}}{=} \lim_{t \searrow 0^+} \frac{f(x - \alpha t) - f(x)}{t} = \alpha df(x; -1), \quad df(x; 0) = 0. \quad (2.7)
\]

![](img/5414775b3c1dab235750c9da1042cf00_84_0.png)

图3.1. 右可微和左可微的示例。

很容易验证，如果$f$在$x$处可微，则

\( f'(x) = df(x;+1) = -df(x;-1) \)
\(\Rightarrow \forall \alpha \ge 0, \quad df(x;-\alpha t) \stackrel{\text{def}}{=} \lim_{t \to 0} \frac{f(x-\alpha t) - f(x)}{t} = \alpha df(x;-1) = -\alpha f'(x)\)

并且我们有齐次性

\(\forall \alpha \in \mathbb{R}, \quad df(x;\alpha v) \stackrel{\text{def}}{=} \lim_{t \to 0} \frac{f(x+\alpha t) - f(x)}{t} = \alpha df(x;+1) = \alpha f'(x).\)

因此，如果$f$在$x \in \mathbb{R}$处可微，正齐次性结合条件

\( df(x;-1) = -df(x;1),\)

意味着映射

\( v \mapsto df(x;v) \stackrel{\text{def}}{=} \lim_{t \searrow 0^+} \frac{f(x+tv) - f(x)}{t} : \mathbb{R} \to \mathbb{R} \)

是齐次的，因此是线性且连续的：

\(\forall \alpha, \beta \in \mathbb{R} \text{ and } \forall v, w \in \mathbb{R}, \quad df(x;\alpha v + \beta w) = \alpha df(x;v) + \beta df(x;w). \quad \square\)

### 2.1 连续性与可微性

### 定理 2.1.

如果$f$在点$x \in \mathbb{R}$处右（分别，左）可微，则$f$在$x$处右（分别，左）连续。如果$f$在$x$处可微，则$f$在$x$处连续。

证明。仅需从右可微性证明右连续性。根据右导数的定义，对于所有$\epsilon > 0$，存在$\delta(\epsilon) > 0$，使得

\(\forall t, 0 < t < \delta(x), \quad \left| \frac{f(x+t) - f(x)}{t} - df(x;1) \right| < \epsilon.\)

这意味着\(|f(x+t) - f(x)| < t (|df(x;1)| + \epsilon).\)

数值$c(x, \epsilon) = |df(x;1)| + \epsilon > 0$仅依赖于$x$和$\epsilon$。选择

\(\delta'(x) = \min \left\{ \delta(x), \frac{\epsilon}{c(x, \epsilon)} \right\} > 0,\)

则\(0 < t < \delta'(x)$蕴含\(|f(x+t) - f(x)| < t c(x, \epsilon) < \epsilon\)，进而得出$f$的右连续性，因为$\epsilon / (c(x, \epsilon)) \le 1$。

一般来说，函数的导数不一定是连续的，如下例所示。

### 例 2.1.

考虑函数

\(f(x) = \left\{ \begin{array}{ll} x^2 \sin \frac{1}{x}, & x \neq 0, \\ 0, & x = 0, \end{array} \right.\)

对于$x \neq 0$，该函数可微：

\(f'(x) = 2x \sin \frac{1}{x} - \cos \frac{1}{x}, \quad x \neq 0.\)

对于$x = 0$，回到微分商的定义

\(\left| \frac{f(t) - f(0)}{t} \right| = 0 = \left| t \sin \frac{1}{t} \right| \le |t|, \quad t \neq 0;\)

令\(t \to 0\)，很容易看出极限存在且$f'(0) = 0$。因此，$f$在$\mathbb{R}$上处处可微，但$f'$不是连续函数，因为$\cos(1/t)$当$t$趋向于0时不收敛。不存在右极限或左极限，但

\(\liminf_{x \to 0} f'(x) = -1 \quad \text{and} \quad \limsup_{x \to 0} f'(x) = +1,\)

并且，由于$f'(0) = 0$，$f'$既不是下半连续也不是上半连续。

本例表明，一个在每一点都可微的函数，其导数可以是某些点不连续的函数。然而，这并不意味着任何函数都可以是处处可微连续函数的导数。这类函数在开区间上的导数与开区间上连续函数共享一个重要性质：它经过所有中间点（第2.3节，定理2.5）。





#### 2.2 均值定理

有了导数的概念，就很容易恢复费马法则。

定理 2.2（费马法则）。设 \( f : [a; b] \to \mathbb{R} \)，\( a < b \)。假设 \( f \) 在 \( x \in ]a; b[\) 处有一个局部最大值；也就是说，

$$
\begin{cases} \exists \text{ a neighborhood } V(x) \text{ of } x \text{ in } ]a; b[ \text{ such that } \\ f(x) \ge f(y), \quad \forall y \in V(x). \end{cases} \quad (2.13)
$$

如果 \( f \) 在 \( x \) 处可导，则

$$
f'(x) = 0. \quad (2.14)
$$

证明。由于 \( x \) 是 \( [a, b] \) 的内点，选取 \( \delta > 0 \) 使得 \( ]a, b[ \supset V(x) \supset I_\delta = ]x - \delta, x + \delta[ \)。因此，

$$
\forall y \in I_\delta, f(y) \le f(x).
$$

对于 \( t, 0 < t < \delta \)，有 \( f(x - t) \le f(x) \)，这意味着

$$
\frac{f(x - t) - f(x)}{t} \le 0 \Rightarrow df(x; -1) \le 0
$$

因为 \( f \) 在 \( x \) 处可导；同样，\( f(x + t) \le f(x) \) 意味着

$$
\frac{f(x + t) - f(x)}{t} \le 0 \Rightarrow df(x; +1) \le 0.
$$

但是，由于 \( f \) 在 \( x \) 处可导，我们有 \( 0 \ge df(x; -1) = -df(x; +1) \ge 0 \)，因此 \( f'(x) = df(x; +1) = 0 \)。

下一个定理是涉及两个函数的均值定理的推广形式。

定理 2.3。设 \( f \) 和 \( g \) 是 \( [a, b] \) 上的两个连续函数，且在 \( ]a, b[ \) 上可导。则

$$
\exists x \in ]a, b[ \text{ such that } [f(b) - f(a)]g'(x) = [g(b) - g(a)]f'(x). \quad (2.15)
$$

证明。定义

$$
h(t) \stackrel{\text{def}}{=} [f(b) - f(a)]g(t) - [g(b) - g(a)]f(t), a \le t \le b.
$$

不难看出 \( h \) 在 \( [a, b] \) 上连续，在 \( ]a, b[ \) 上可导，并且

$$
h(a) = f(b)g(a) - f(a)g(b) = h(b).
$$

要证明该定理，只需证明存在某点 \( x \in ]a, b[ \) 使得 \( h'(x) = 0 \)。如果 \( h \) 是常数，则对所有 \( x \in ]a, b[ \) 都成立。如果存在某 \( t \in ]a, b[ \) 使得 \( h(t) > h(a) \)，令 \( x \) 为 \( [a, b] \) 上 \( h \) 取得最大值的点。由于 \( f \) 在紧区间 \( [a, b] \) 上连续，根据魏尔斯特拉斯定理，该点存在。由于 \( h(a) = h(b) \)，点 \( x \) 属于开区间 \( ]a, b[\)，并且根据费马法则 \( h'(x) = 0 \)。如果存在某 \( t \in ]a, b] \) 使得 \( h(t) < h(a) \)，则重复相同的论证，选取 \( [a, b] \) 上 \( -h \) 取得最大值的点作为 \( x \)。

均值定理现在是前一个定理的推论。

### 定理 2.4。设 $f$ 在 $[a, b]$ 上连续，并在 $]a, b[$ 上处处可导。则存在一点 $x \in ]a, b[$ 使得

$$
f(b) - f(a) = (b - a)f'(x). \quad (2.16)
$$

证明。在前一个定理中令 $g(x) = x$。

#### 2.3 处处可导函数的导数性质

回到例 2.1 的背景下提出的问题，该例表明一般来说，可导函数的导数不一定连续。它仍然保留了开区间上连续函数的以下性质。

### 定理 2.5（W. RUDIN [1, Thm. 5.8, p. 92]）。设 $f : \mathbb{R} \to \mathbb{R}$ 在 $[a, b]$ 上可导。给定 $\lambda$ 使得

$$
f'(a) < \lambda < f'(b) \text{ (resp., } f'(a) > \lambda > f'(b)\text{)}, \quad (2.17)
$$

则存在一点 $x \in ]a, b[$ 使得 $f'(x) = \lambda$。

![](img/5414775b3c1dab235750c9da1042cf00_87_0.png)

图 3.2. 由函数 $\alpha$ 和 $\beta$ 确定的区域。

证明（参见图 3.2 了解 $\alpha$ 和 $\beta$ 的定义）。令 $c = (a + b)/2$。如果 $a \le t \le c$，定义 $\alpha(t) = a$；$\beta(t) = 2t - a$。如果 $c \le t \le b$，定义 $\alpha(t) = 2t - b$，$\beta(t) = b$。那么在 $]a, b[$ 上有 $a \le \alpha(t) < \beta(t) \le b$。函数

$$
g(t) = \frac{f(\beta(t)) - f(\alpha(t))}{\beta(t) - \alpha(t)}, \quad a < t < b,
$$

在 $]a, b[$ 上定义良好且连续。此外，当 $t \to a$ 时 $g(t) \to f'(a)$，当 $t \to b$ 时 $g(t) \to f'(b)$。由于连续集合 $]a, b[$ 在连续函数 $g$ 下的像 $g(]a, b[)$ 是连通的，因此存在某 $t_0 \in [a, b]$ 使得 \( g(t_0) = \lambda \)。固定 $t_0$。根据对 $f$ 应用定理 2.4，存在一点 $x$ 使得 \( \alpha(t_0) < x < \beta(t_0) \) 且 \( f(\beta(t_0)) - f(\alpha(t_0)) = (\beta(t_0) - \alpha(t_0)) f'(x) \)。因此，根据 $g$ 的定义，\( f'(x) = g(t_0) \) 且 \( f'(x) = \lambda \)。

回顾一下，如果 \( f \) 在点 \( x \) 处不连续，且右极限 \( f(x+) \) 和左极限 \( f(x-) \) 存在且不相等，则称 \( f \) 在 \( x \) 处有第一类间断点。否则，该间断点为第二类。定理 2.5 表明，在 \( [a, b] \) 上可导函数的导数不能有第一类间断点。

#### 2.4 泰勒公式

当 \( f \) 在一个区间上有导数 \( f' \)，且 \( f' \) 在同一区间上也有导数时，这个第二导数将记作 \( f^{(2)} \)。类似地，记 \( f^{(n)} \) 为 \( f \) 的 \( n \) 阶导数，\( n \ge 1 \)。

为了在点 \( x \) 处存在 \( f^{(n)}(x) \)，有必要 \( f^{(n-1)} \) 在 \( x \) 的某个邻域内存在，有必要 \( f^{(n-1)} \) 在 \( x \) 的某个邻域内存在并且在该点可导（因此连续）。由于 \( f^{(n-1)} \) 必须在 \( x \) 的某个邻域内存在，\( f^{(n-2)} \) 必须在该邻域内存在并且可导，……我们可以一直上溯到 \( f \)。因此，在 \( [a, b] \) 上存在 \( f^{(n)} \) 的函数是这样的函数：\( f \) 及其直到 \( n-1 \) 阶的导数在 \( [a, b] \) 上连续且可导。

### 定理 2.6（泰勒公式）。

设 \( f : [a, b] \to \mathbb{R} \)，并假设对于某个整数 \( n \ge 1 \)，\( f^{(n)} \) 在 \( ]a, b[ \) 上存在。给定 \( x, a < x < b \)，定义 \( (n-1) \) 阶多项式

$$
P_x(y) \stackrel{\text{def}}{=} \sum_{k=0}^{n-1} \frac{f^{(k)}(x)}{k!} (y - x)^k, \quad a < y < b. \quad (2.18)
$$

对于任何 \( y \neq x, a < y < b \)，存在 \( \theta, 0 < \theta < 1 \)，使得

$$
f(y) = P_x(y) + \frac{f^{(n)}(x + \theta(y - x))}{n!} (y - x)^n. \quad (2.19)
$$

证明。如果 \( y > x \)，令 \( M \) 为由恒等式隐式定义的实数

$$
f(y) = P_x(y) + M(y - x)^n.
$$

定义

$$
g(t) \stackrel{\text{def}}{=} f(t) - P_x(t) - M(t - x)^n, \quad a < t < b.
$$

剩下的就是证明存在 \( z \in ]x, y[ \) 使得 \( n!M = f^{(n)}(z) \)，这将给出 \( \theta = (z - x)/(y - x) \in ]0, 1[ \)。根据 \( g \) 和 \( P_x \) 的定义，

$$
g^{(n)}(t) = f^{(n)}(t) - n!M, \quad a < t < b
$$

因为 \( P_x^{(k)} = 0 \) 在 \( ]a, b[ \) 中。因此，这等价于证明存在某 \( z \in ]x, y[ \) 使得 \( g^{(n)}(z) = 0 \)。根据 \( P_x \) 的定义，

$$
P_x^{(k)}(x) = f^{(k)}(x), \quad 0 \le k \le n - 1,
$$

因此

$$
g(x) = g'(x) = \cdots = g^{(n-1)}(x) = 0.
$$

根据 \( M \) 的选择，我们也有 \( g(y) = 0 \)。根据定理 2.4，存在 \( x_1 \in ]x, y[ \) 使得 \( 0 = g(y) - g(x) = (y - x)g'(x_1) \)。由于 \( g'(x_1) = 0 \)，我们得出结论存在 \( x_2 \in ]x, x_1[ \) 使得 \( g^{(2)}(x_2) = 0 \)。重复 \( n \) 次，我们得到存在 \( x_n \in ]x, x_{n-1}[ \) 使得 \( g^{(n)}(x_n) = 0 \)。由于 \( x_n \in ]x, x_{n-1}[ \subset ]x, y[ \)，选取 \( z = x_n \)，这完成了 \( y > x \) 的证明。如果 \( y < x \)，令 \(\tilde{f}(t) = f(-t)\)，\(-b < t < -a\)，并对 \(-y > -x\) 应用前一个结果。

### 3 多元实变量的实值函数

### 3.1 通过微分的几何方法

将前一节的结果扩展到单个实变量的向量值函数 \(t \mapsto h(t) : \mathbb{R} \to \mathbb{R}^n\) 是简单直接的。导数 \(h'(t)\) 以及在 \(t\) 处的右导数 \(dh(t; +1)\) 和左导数 \(dh(t; -1)\) 的定义方式相同，但微分商的收敛发生在空间 \(\mathbb{R}^n\) 中，而不是分量分量地进行。

对于多元实变量函数 \(f : \mathbb{R}^n \to \mathbb{R}\)，情况则截然不同。文献中最古老的概念是 *微分* 的概念。例如，对于两个变量的函数 \(f(x, y)\)，推理是基于变量 \(x\) 和 \(y\) 的变化 \(\Delta x\) 和 \(\Delta y\) 所导致的函数 \(f\) 的 *增量* 或 *变化量* \(\Delta f(x, y)\)。

\(\Delta f(x, y) = \frac{\Delta f(x, y)}{\Delta x} \Delta x + \frac{\Delta f(x, y)}{\Delta y} \Delta y.\)

假设当 \(\Delta x\) 和 \(\Delta y\) 趋于零时，商

\(\frac{\Delta f(x, y)}{\Delta x} \to \frac{\partial f}{\partial x}(x, y) \text{ and } \frac{\Delta f(x, y)}{\Delta y} \to \frac{\partial f}{\partial y}(x, y)\)

在 \(\mathbb{R}\) 中收敛，微分正式写为

\(df(x, y) = \frac{\partial f}{\partial x}(x, y)dx + \frac{\partial f}{\partial y}(x, y)dy \quad (3.1)\)

这构成了沿 \(x\) 和 \(y\) 轴方向偏导数概念的基础，

但是，对于 J. Hadamard [15] [2] 在 1923 年来说，这个表达式只是一个 *操作符号*：

“等式 (3.1) 的含义是什么？也就是说，如果 \(x, y\) 以及因此 \(g = f(x, y)\) 表示为某个辅助变量 \(t\) 的函数，那么无论这些表达式是什么，我们都有

\(\frac{dg}{dt} = \frac{dg}{dx}\frac{dx}{dt} + \frac{dg}{dy}\frac{dy}{dt}. \quad (3.2)\)





等式（3.1）的独特含义即是如此。无论自变量作为另外两个变量的函数如何表达，等式（3.2）都成立，t被消去。微分符号的无价优势正在于无需指定我们视为自变量的变量是什么。16

这段引文赋予微分概念以精确含义。考虑辅助实变量t的向量函数

$$
t \mapsto h(t) \stackrel{\text{def}}{=} (x(t), y(t)) : \mathbb{R} \to \mathbb{R}^2 \quad (3.3)
$$

以及f和h的复合函数g

$$
t \mapsto g(t) \stackrel{\text{def}}{=} f(h(t)) = f(x(t), y(t)) : \mathbb{R} \to \mathbb{R}.
$$

向量函数$h(t) = (x(t), y(t))$将t作为参数，在$\mathbb{R}^2$中定义了一条路径或轨迹。假设（不失一般性）$h(0) = (x, y)$，则轨迹经过点$(x(0), y(0)) = (x, y)$，该点处的切向量为$(x'(0), y'(0))$。在$(x, y)$处的微分存在，当且仅当存在一个线性映射$L : \mathbb{R}^2 \to \mathbb{R}$，使得对于所有经过$(x, y)$的路径$h$，都有$g'(0) = L(h'(0))$。请注意，映射$L$依赖于$(x, y)$，但与路径$h$的选择无关。这就是我们所说的几何观点。它可以很容易地推广到在流形上定义的函数，方法是选择位于该流形上的路径。

如果将路径限制为经过$(x, y)$的直线，则在$(x, y)$处沿方向$(v, w)$得到较弱的方向导数概念，其方法是选择形式为

$$
t \mapsto h(t) \stackrel{\text{def}}{=} (x + tv, y + tw) : \mathbb{R} \to \mathbb{R}^2 \quad (3.4)
$$

的路径，从而得到$t \to g(t) = f(h(t)) = f(x + tv, y + tw) : \mathbb{R} \to \mathbb{R}$。此时等式（3.2）变为

$$
\frac{dg}{dt}(0) = \frac{d(f \circ h)}{dt}(0) = \frac{\partial f}{\partial x}(h(0))v + \frac{\partial f}{\partial y}(h(0))w = \begin{bmatrix} \frac{\partial f}{\partial x}(h(0)) \\ \frac{\partial f}{\partial y}(h(0)) \end{bmatrix} \cdot \begin{bmatrix} v \\ w \end{bmatrix}.
$$

令$L(v, w)$表示该恒等式的右边，并注意它是一个标量积。因此，函数$L : \mathbb{R}^2 \to \mathbb{R}$关于方向$(v, w)$是线性的：对于所有$\alpha, \beta \in \mathbb{R}$以及所有$(v_1, w_1), (v_2, w_2) \in \mathbb{R}^2$，

$$
L(\alpha v_1 + \beta v_2, \alpha w_1 + \beta w_2) = \alpha L(v_1, w_1) + \beta L(v_2, w_2).
$$

从阿达马的引文中保留两个要点：(a) 恒等式（3.2）必须对所有路径$h(t) = (x(t), y(t))$成立，而不仅仅是沿直线；(b) 微分必须关于切向量$h'(0) = (x'(0), y'(0))$是线性的。

我们现在给出两个例子来说明这些考虑。

### 示例 3.1.

令$f(x, y) = x^2 + 2y^2$。很容易验证

$$
\frac{dg}{dt}(0) = 2x x'(0) + 4y y'(0) = \begin{bmatrix} 2x \end{bmatrix} \cdot \begin{bmatrix} x'(0) \\ y'(0) \end{bmatrix}
$$

对于所有由（3.3）给出且满足$h(0) = (x, y)$的路径$h(t) = (x(t), y(t))$均成立。$\square$

### 示例 3.2.

令

$$
f(x, y) \stackrel{\text{def}}{=} \frac{x^3}{x^2 + y^2}, \text{ if } (x, y) \neq (0, 0), \quad f(0, 0) \stackrel{\text{def}}{=} 0. \quad (3.5)
$$

函数$f$在平面上的每一点（包括$(0,0)$）处都是连续的，并且对于所有由（3.3）给出且满足$h(0) = (x, y)$的路径$h$，我们有

$$
\frac{dg}{dt}(0) = \frac{x'(0)^3}{x'(0)^2 + y'(0)^2}.
$$

将路径特化为通过$(x, y) = (0, 0)$沿方向$(v, w)$的直线，

$$
t \mapsto h(t) \stackrel{\text{def}}{=} (tv, tw): \mathbb{R} \to \mathbb{R}^2,
$$

考虑复合函数

$$
g(t) \stackrel{\text{def}}{=} f(h(t)) = \frac{(tv)^3}{(tv)^2 + (tw)^2} = t^2 \frac{v^3}{v^2 + w^2} \Rightarrow \frac{dg}{dt}(0) = \frac{v^3}{v^2 + w^2}.
$$

请注意，映射$(v, w) \mapsto L(v, w) = g'(0): \mathbb{R}^2 \to \mathbb{R}$是定义明确的，并且与路径的选择无关，但它在$(v, w)$中不是线性的。尽管偏导数

$$
\frac{\partial f}{\partial x}(0,0) = 1 \quad \text{and} \quad \frac{\partial f}{\partial y}(0,0) = 0
$$

存在，我们仍得到这一结果。因此，我们本应期望恒等式（3.2）

$$
\frac{dg}{dt}(0) = \begin{bmatrix} \frac{\partial f}{\partial x}(0,0) \\ \frac{\partial f}{\partial y}(0,0) \end{bmatrix} \cdot \begin{bmatrix} \frac{dx}{dt}(0) \\ \frac{dy}{dt}(0) \end{bmatrix} = \begin{bmatrix} \frac{\partial f}{\partial x}(0,0) \\ \frac{\partial f}{\partial y}(0,0) \end{bmatrix} \cdot \begin{bmatrix} v \\ w \end{bmatrix} = \begin{bmatrix} 1 \\ 0 \end{bmatrix} \cdot \begin{bmatrix} v \\ w \end{bmatrix} = v \neq \frac{v^3}{v^2 + w^2}
$$

在$w \neq 0$且$v \neq 0$时成立。然而，缺失的只是线性性质。$\square$

第二个例子清楚地说明，在大于一的维度中使用微分概念，并不总能得到一维导数和高维梯度的等价物。习惯上说第二个例子中的函数在$(x, y)$处不可微，即使存在与通过$(x, y)$的路径无关的微分。因此，有必要仔细审视微分概念，并确定在保持微积分基本要素的前提下，它可以放宽到何种程度。

#### 3.2 半微分、微分、梯度与偏导数

本节所采用的优先方法是变分法中的第一变分法，与前一节的几何方法相对。我们从半微分和微分的概念开始。然后，我们将在下一节将它们与前一节的几何微分概念联系起来。在该语境下将出现几位名字：卡尔·魏尔斯特拉斯（Karl Weierstrass，1815–1897），他很可能是第一个给出多元函数微分正确定义的人；奥托·施托尔茨（Otto Stolz，1842–1905）；詹姆斯·皮尔庞特（James Pierpont，1866–1938）；威廉·亨利·杨（William Henry Young，1863–1942）；雅克·阿达马（Jacques Hadamard，1865–1963）；莫里斯·弗雷歇（Maurice Fréchet，1873–1973）；勒内·加托（René Gateaux，1889–1914）；以及保罗·列维（Paul Lévy，1886–1971），他在加托去世后，于第一次世界大战（1914–1918）初期出版了加托的著作。

### 3.2.1 定义

令$f : \mathbb{R}^n \to \mathbb{R}$。从一点$x$和一个方向$^{18} v \in \mathbb{R}^n$出发，我们可以考虑变量$t$的新实值函数

$$
t \mapsto g(t) \stackrel{\text{def}}{=} f(x + tv) : \mathbb{R} \to \mathbb{R} \quad (3.6)
$$

关于实变量$t$，从而回到第2节的框架和条件。然而，还需要一些更强的定义，这些定义将涉及$f$对$t$和$v$两者的变化。

### 定义 3.1.

令$f : \mathbb{R}^n \to \mathbb{R}$，$x \in \mathbb{R}^n$，且令$v \in \mathbb{R}^n$为一个方向。

(i) 如果下述极限存在，则称$f$在点$x$处沿方向$v$半可微：

$$
\lim_{t \searrow 0^+} \frac{f(x+tv) - f(x)}{t}. \quad (3.7)
$$

当极限（3.7）存在时，将其记作$df(x; v)$。根据定义，我们得到$df(x; 0) = 0$以及正齐次性

$$
\forall \alpha \ge 0, \quad df(x; \alpha v) \text{ 存在且 } df(x; \alpha v) = \alpha df(x; v).
$$

- 如果对于所有$v \in \mathbb{R}^n$，$df(x; v)$都存在，则称$f$在点$x$处半可微。
- 如果半微分$df(x; v)$在所有方向$v \in \mathbb{R}^n$中都存在，且映射

  $$
  v \mapsto df(x)(v) \stackrel{\text{def}}{=} df(x; v) : \mathbb{R}^n \to \mathbb{R} \quad (3.8)
  $$

  是线性$^{20}$。
- (ii) 如果下述极限存在，则称$f$在点$x$处沿方向$v$阿达马半可微$^{21}$：

  $$
  \lim_{t\to0^+, w\to v} \frac{f(x + tw) - f(x)}{t} \quad (3.9)
  $$

  当极限（3.9）存在时，将其记作$d_H f(x; v)$。根据定义，我们有$d_H f(x; v) = df(x; v)$。
- 如果对于所有$v \in \mathbb{R}^n$，$d_H f(x; v)$都存在，则称$f$在点$x$处阿达马半可微。
- 如果半微分$d_H f(x; v)$在所有方向$v \in \mathbb{R}^n$中都存在，且映射

  $$
  v \mapsto d_H f(x)(v) \stackrel{\text{def}}{=} d_H f(x; v) : \mathbb{R}^n \to \mathbb{R} \quad (3.10)
  $$

  则称$f$在点$x$处阿达马可微。根据定义，如果$d_H f(x; v)$存在，则$df(x; v)$存在且$d_H f(x; v) = df(x; v)$。然而，即使$df(x; 0)$总是存在且等于$0$，$d_H f(x; 0)$也不总是存在，如示例3.6（图3.5）所示。

### 注释 3.1.

在定义3.1中，检查当$w \to v$且$t \searrow 0$时极限的存在性，等价于使用所有收敛于$v$和$0$的序列$\{w_n\}$和$\{t_n > 0\}$。例如，$df(x; v)$存在，当且仅当存在$q \in \mathbb{R}$，使得对于所有序列$\{t_n > 0\}$，$t_n \to 0$，以及$\{w_n\}$，$w_n \to v$，

$$
\frac{f(x + t_n w_n) - f(x)}{t_n} \to q.
$$

### 示例 3.3.

考虑$\mathbb{R}^n$中$x$的范数$\|x\| = \sqrt{x \cdot x}$的平方$f(x) = \|x\|^2$。它在$\mathbb{R}^n$上是连续的。对于所有$w \to v$以及趋于$0$的$t > 0$，



$$
\frac{f(x+tw)-f(x)}{t} = \frac{\|x+tw\|^2 - \|x\|^2}{t} = \frac{(2x+tw) \cdot tw}{t} = (2x+tw) \cdot w \to 2x \cdot v
$$

由数量积的连续性可知。因此，对所有 $x$ 和所有 $v$，$d_H f(x; v)$ 存在，
$$
d_H f(x; v) = 2x \cdot v,
$$
且由于 $v \mapsto d_H f(x; v)$ 关于 $v$ 是线性$^{22}$，故它是 Hadamard 可微的。

![](img/5414775b3c1dab235750c9da1042cf00_94_0.png)

图 3.3. 函数 $f(x) = |x|$ 在 $x = 0$ 邻域内的图像，其中 $n = 1$。

第二个例子是范数，它在 0 处是 Hadamard 半可微的，但关于方向 $v$ 不是线性的。

示例 3.4 (图 3.3). 考虑 $x$ 在 $\mathbb{R}^n$ 上的范数 $f(x) = \|x\| = \sqrt{x \cdot x}$。它在 $\mathbb{R}^n$ 上连续。首先考虑 $x \neq 0$ 的情况。对所有 $w \to v$ 和 $t > 0$，

$$
\frac{f(x+tw)-f(x)}{t} = \frac{\|x+tw\| - \|x\|}{t} = \frac{\|x+tw\|^2 - \|x\|^2}{t} \frac{1}{\|x+tw\| + \|x\|}
$$
$$
\to 2x \cdot v \frac{1}{2\|x\|} = \frac{x}{\|x\|} \cdot v
$$

由范数的连续性可知。因此，$d_H f(x; v)$ 存在，

$d_H f(x; v) = \frac{x}{\|x\|} \cdot v,$

并且由于 $d_H f(x; v)$ 关于 $v$ 是线性的，范数在每一点 $x \neq 0$ 处都是 Hadamard 可微的。我们现在证明 $f$ 在 $x = 0$ 处有一个关于 $v$ 不是线性的 Hadamard 半微分。确实，对所有 $w \to v$ 和 $t > 0$，

$$
\frac{f(0+tw)-f(0)}{t} = \frac{\|tw\|}{t} = \frac{t}{t} \|w\| = \|w\| \to \|v\|
$$

由范数的连续性可知。因此，$d_H f(0; v)$ 存在，

$d_H f(0; v) = \|v\|,$

对所有方向 $v$，但映射 $v \mapsto d_H f(0; v)$ 不是线性的。

我们现在通过引入方向导数的概念及其偏导数的特例来完善定义。

$^{22}$参见第 1 章定义 4.10。

## 定义 3.2.

设 \( f : \mathbb{R}^n \to \mathbb{R}, x \in \mathbb{R}^n \)，且 \( v \in \mathbb{R}^n \) 为一个方向。

- (i) 如果以下极限存在，则称 \( f \) 在点 \( x \) 处沿方向 \( v \) 有导数：

  \[ \lim_{t \to 0} \frac{f(x+tv) - f(x)}{t}. \] (3.11)

  按定义，我们得到 \( df(x; -v) = -df(x; v) \) 以及齐次性 \(\forall a \in \mathbb{R}, \quad df(x; av) \text{ 存在且 } df(x; av) = a \, df(x; v).\)

- (ii) 设 \(\{e_i : 1 \le i \le n\}, (e_j)_i = \delta_{ij}\) 为 \(\mathbb{R}^n\) 中的标准正交基。如果对每个 \(i\)，\( f \) 在 \( x \) 处沿方向 \( e_i\) 可微；即，\(\lim_{t \to 0} \frac{f(x+te_i) - f(x)}{t}\) 存在，则称 \( f \) 在 \( x \) 处有偏导数。

  \[ \lim_{t \to 0} \frac{f(x+te_i) - f(x)}{t} \text{ 存在.} \]

  该极限记作 \(\partial_i f(x)\) 或 \(\partial f / \partial x_i(x)\)。按定义，\(\partial_i f(x) = df(x; e_i)\) 且函数 \( a \mapsto df(x; ae_i) : \mathbb{R} \to \mathbb{R} \) 是齐次的。

方向导数这一中介概念的兴趣有限，因为它掩盖了更基本的半可微概念，而且尚未是 Gateaux 微分。

#### 3.2.2 示例与反例

考虑一系列示例以充分理解前面定义之间的差异是有用的：

- (i) 一般来说，具有偏导数的连续函数可能在所有方向 \( v \in \mathbb{R}^n \) 上都不是半可微的（参见示例 3.5）；
- (ii) \( df(x; 0) \) 总是存在且 \( df(x; 0) = 0 \)，但 \( d_H f(x; 0) \) 不一定存在（参见示例 3.6 和定理 3.7，该定理将证明当 \( d_H f(x; 0) \) 存在时，函数 \( f \) 在 \( x \) 处连续）；
- (iii) \( d f(x; v) \) 可以在所有方向上存在，而 \( d_H f(x; v) \) 不存在（参见示例 3.6）。
- (iv) \( d_H f(x; v) \) 可以在所有方向上存在，而映射 \( v \mapsto d_H f(x; v) \) 不是线性的（示例 3.7 与已在 3.1 节中介绍的示例 3.2 相同）。

此外，

| | | | |
|---|---|---|---|
| \( f \) 在 \( x \) 处 Hadamard 可微 | \(\Rightarrow\) | \(\Leftarrow\) (示例 3.5) | |
| \(\Psi\) (反例 3.6) | | | |
| \( f \) 在 \( x \) 处 Gateaux 可微 | \(\nLeftarrow\) (示例 3.6) | \(\Leftarrow\) (示例 3.5) | \( f \) 在 \( x \) 处连续 |
| \(\Psi\) (反例 3.7) | | | |
| \( f \) 在 \( x \) 处所有方向可微 | \(\nLeftarrow\) (示例 3.6) | \(\Leftarrow\) (示例 3.5) | |

一般来说，逆命题不成立，这将在示例中展示。

![](img/5414775b3c1dab235750c9da1042cf00_96_0.png)

图 3.4. 示例 3.5。

第一个例子是一个在 (0,0) 处具有偏导数且连续，但在所有方向上都不是 Gateaux 半可微的函数。

## 示例 3.5 (图 3.4). 考虑函数 \( f : \mathbb{R}^2 \to \mathbb{R} \):

\[ f(x,y) = \begin{cases} (xy)^{1/3}, & \text{if } xy \ge 0 \\ -|xy|^{1/3}, & \text{if } xy < 0. \end{cases} \]

它在 \(\mathbb{R}^2\) 上连续。计算其在 (0,0) 处沿方向 \( v = (v_1, v_2) \) 的方向导数。对 \( v_1 v_2 \ge 0 \) 和 \( t > 0 \),

\[ \frac{f(0+tv) - f(0)}{t} = \frac{(tv_1 tv_2)^{1/3}}{t} = \frac{1}{t^{1/3}} (v_1 v_2)^{1/3}, \]

且对 \( v_1 v_2 < 0 \),

\[ \frac{f(0+tv) - f(0)}{t} = -\frac{|tv_1 tv_2|^{1/3}}{t} = \frac{1}{t^{1/3}} |v_1 v_2|^{1/3}. \]

差商当且仅当 \( v_1 v_2 = 0 \) 时收敛。因此，

\[ df((0,0); (v_1, v_2)) = 0 \quad \text{if } v_1 v_2 = 0 \]

且对 \(v_1 v_2 \neq 0\) 不存在。事实上，在条件 \(v_1 v_2 = 0\) 下，我们有

\[ \lim_{t \to 0} \frac{f(0+tv) - f(0)}{t} = 0, \]

即，一个半微分甚至是一个方向导数。

特化到 \(\mathbb{R}^2\) 的标准正交基 \(e_1 = (1, 0)\) 和 \(e_2 = (0, 1)\)，我们得到

\[ \frac{\partial f}{\partial x_1}(0,0) = df((0,0); e_1) = 0 \text{ 且 } \frac{\partial f}{\partial x_2}(0,0) = df((0,0); e_2) = 0, \]

其中 \(\frac{\partial f}{\partial x_1}(0,0)\) 和 \(\frac{\partial f}{\partial x_2}(0,0)\) 是 \(f\) 在 \((0,0)\) 处的偏导数。这个例子表明，对于方向 \((v_1, v_2), v_1 v_2 \neq 0\)，半微分 \(df((0,0); v_1, v_2)\) 不存在，因此不等于

\[ \left( \frac{\partial f}{\partial x_1}(0,0), \frac{\partial f}{\partial x_2}(0,0) \right) \cdot (v_1, v_2). \]

第二个例子既丰富又重要。该函数不连续且 Gateaux 可微，但在 \((0,0)\) 处不是 Hadamard 半可微的。特别是，\(d_H f(x; 0)\) 不存在，即使 \(df(x; 0)\) 存在且 \(df(x; 0) = 0\)。

## 示例 3.6 (图 3.5).

考虑函数 \(f : \mathbb{R}^2 \to \mathbb{R}\) 定义为

\[ f(x, y) \stackrel{\text{def}}{=} \begin{cases} \frac{x^6}{(y-x^2)^2 + x^8}, & \text{if } (x, y) \neq (0,0) \\ 0, & \text{if } (x, y) = (0,0). \end{cases} \]

它在 \(x = (0,0)\) 处是方向可微的，甚至是 Gateaux 可微的，但在 \((0,0)\) 处沿方向 \((0,0)\) 和 \((1,0)\) 不是 Hadamard 半可微的，且 \(f\) 在 \((0,0)\) 处不连续。

首先计算 \(f\) 在 \((0,0)\) 处的方向导数。对 \(v = (v_1, v_2) \neq (0,0)\)，考虑以下两种情况：\(v_2 = 0\) 和 \(v_2 \neq 0\)。如果 \(v_2 = 0\) 且 \(v_1 \neq 0\),

\[ \frac{f(tv_1, 0) - f(0,0)}{t} = \frac{1}{t} \frac{(tv_1)^6}{t - (0 - (tv_1)^2)^2 + (tv_1)^8} = \frac{1}{t} \frac{(tv_1)^6}{t^4 + (tv_1)^8} = t \frac{v_1^6}{1 + (tv_1)^4} \]

并且当 \(t\) 趋向于 0 时，

\[ df((0,0); (v_1, v_2)) = 0. \]

如果 \(v_2 \neq 0\),

\[ \frac{f(tv_1, tv_2) - f(0,0)}{t} = \frac{1}{t} \frac{(tv_1)^6}{t (tv_2 - (tv_1)^2)^2 + (tv_1)^8} = t^3 \frac{v_1^6}{(v_2 - t v_1^2)^2 + t^6 v_1^8} \]

![](img/5414775b3c1dab235750c9da1042cf00_98_0.png)

图 3.5. 示例 3.6 和 3.8 在对数坐标下。

并且当 \( t \) 趋向于 0 时，

\[ df((0,0);(v_1,v_2)) = 0 \text{ if } v_2 \neq 0. \]

因此，

\[ \forall v = (v_1, v_2) \in \mathbb{R}^2, \quad df((0,0);(v_1, v_2)) = 0, \]

映射 \( (v_1, v_2) \mapsto df((0,0);(v_1, v_2)) : \mathbb{R}^2 \to \mathbb{R} \) 是线性的，且 \( f \) 是 Gateaux 可微的。

为了证明 \( d_H f((0,0);(0,0)) \) 不存在，选择以下数列：

\[ t_n = \frac{1}{n} \searrow 0 \text{ 且 } w_n = \left(\frac{1}{n}, \frac{1}{n^3}\right) \to (0,0) \text{ 当 } n \to +\infty. \]

考虑商

\[ q_n \stackrel{\text{def}}{=} \frac{f((0,0)+t_n w_n) - f(0,0)}{t_n}. \]

当 \( n \to \infty \) 时，

\[ q_n = \frac{(\frac{1}{n})^6}{\frac{1}{n}(\frac{1}{n})^8} = n^5 \to +\infty \]

且 \( d_H f((0,0);(0,0)) \) 不存在。同样容易看出，通过路径 \( (\alpha, \alpha^2) \) 当 \( \alpha \) 趋向于 0 时，\( f \) 在 \( x = (0,0) \) 处不连续：

\[ |f(\alpha, \alpha^2) - f(0,0)| = \left| \frac{\alpha^6}{\alpha^8} \right| = \frac{1}{\alpha^2} \to +\infty \text{ 当 } \alpha \to 0. \]





要证明 \( d_H f((0,0);(1,0)) \) 不存在，需对两个不同的序列 \( (w_n, t_n) \to (v, 0) \) 计算差商，并表明两个极限不同。首先选取

\( w_n = (1,0), \forall n \text{ and } t_n = \frac{1}{n}, \forall n \)

\( \frac{f(t_n w_n) - f(0,0)}{\frac{1}{n}} = \frac{1}{\frac{1}{n}} \frac{(\frac{1}{n})^6}{(\frac{1}{n})^4 + (\frac{1}{n})^8} = \frac{(\frac{1}{n})}{1 + (\frac{1}{n})^4} \to 0. \)

然后选取

\( w_n = \left( \frac{1}{n}, 1 \right), \forall n \text{ and } t_n = \frac{1}{n}, \forall n \)

\( \frac{f(t_n w_n) - f(0,0)}{\frac{1}{n}} = \frac{1}{\frac{1}{n}} \frac{(\frac{1}{n})^6}{(\frac{1}{n})^2 + 1} = n^3 \to +\infty. \)

最后一个例子与3.1节中已介绍的示例3.2相同。它是一个连续的Hadamard半可微函数，但关于方向不是线性的。

### 示例 3.7.

考虑函数

\( f(x,y) = \left\{ \begin{array}{ l l } \frac{x^3}{x^2+y^2} & \text{if } (x,y) \neq (0,0) \\ 0, & \text{if } (x,y) = (0,0). \end{array} \right. \)

不难看出它在 \( (0,0) \) 处连续：

\( \left| \frac{x^3}{x^2+y^2} \right| = |x| \left| \frac{x^2}{x^2+y^2} \right| \le |x| \to 0 \text{ as } (x,y) \to (0,0). \)

对于 \( v = (v_1, v_2) \neq 0 \) 和 \( w = (w_1, w_2) \to v = (v_1, v_2) \),

\( \frac{f(tw) - f(0)}{t} = \frac{1}{t} \frac{(tw_1)^3}{(tw_1)^2 + (tw_2)^2} = \frac{w_1^3}{w_1^2 + w_2^2} = f(w_1, w_2) \to f(v_1, v_2) = \frac{v_1^3}{v_1^2 + v_2^2} \)

并且必然有

\( \forall v \in \mathbb{R}^2, \quad d_H f(0;v) = \left\{ \begin{array}{ l l } \frac{v_1^3}{v_1^2+v_2^2}, & \text{if } (v_1, v_2) \neq (0,0) \\ 0, & \text{if } (v_1, v_2) = (0,0) \end{array} \right. = f(v_1, v_2). \)

因此 \( f \) 不是Gateaux可微的，因为 \( v \mapsto d_H f(0;v) \) 不是线性的。

#### 3.2.3 梯度

令 \( \{e_i : 1 \le i \le n\}, (e_i)_j = \delta_{ij}, \) 为 \( \mathbb{R}^n \) 中的标准正交基。任何元素 \( x = (x_1, \dots, x_n) \in \mathbb{R}^n \) 都可写成 \( x = \sum_{i=1}^n x_i e_i \) 的形式，内积为

\( x \cdot y \stackrel{\text{def}}{=} \sum_{i=1}^n x_i y_i. \)

![](img/5414775b3c1dab235750c9da1042cf00_100_0.png)

同样，任何方向 \(v = (v_1, ..., v_n) \in \mathbb{R}^n\) 都可写成

\(v = \sum_{i=1}^n v_i e_i \quad \text{and} \quad v_i = v \cdot e_i.\)

由于 \(f\) 在 \(x\) 处是Gateaux可微的，映射 \(v \mapsto df(x; v) : \mathbb{R}^n \to \mathbb{R}\) 是线性的。因此，

\(df(x; v) = df\left(x; \sum_{i=1}^n v_i e_i\right) = \sum_{i=1}^n v_i df(x; e_i) = g(x) \cdot v,\)

其中

\(g(x) \stackrel{\text{def}}{=} \sum_{i=1}^n df(x; e_i) e_i \in \mathbb{R}^n.\)

向量 \(g(x)\) 是唯一的。确实，如果存在 \(\mathbb{R}^n\) 中的 \(g_1\) 和 \(g_2\) 使得

\(\forall v \in \mathbb{R}^n, \quad g_1 \cdot v = df(x; v) = g_2 \cdot v,\)

则对于所有 \(v \in \mathbb{R}^n\) 都有 \((g_1 - g_2) \cdot v = 0\)，从而 \(g_1 = g_2\)。

### 定义 3.3

设 \(f : \mathbb{R}^n \to \mathbb{R}\) 在 \(x \in \mathbb{R}^n\) 处是Gateaux可微的。\(f\) 在 \(x\) 处的梯度是 \(\mathbb{R}^n\) 中的唯一向量 \(\nabla f(x)\)，使得

\(\forall v \in \mathbb{R}^n, \quad \nabla f(x) \cdot v = df(x; v). \quad (3.13)\)

特别是，

\(\nabla f(x) = \sum_{i=1}^n \partial_i f(x)e_i,\)

其中 \(\partial_i f(x) = df(x; e_i)\) 是 \(f\) 在 \(x\) 处沿 \(e_i\) 方向的偏导数。

示例3.5表明，即使偏导数存在，梯度也可能不存在，更不用说半微分 \(df(x; v)\) 在某些方向 \(v\) 上可能不存在了。

#### 3.2.4 Fréchet微分

在本节中，我们转向分析当代书籍中通常出现的微分概念。出于术语原因，它将被称为Fréchet可微性。在有限维下，它等价于Hadamard可微性，后者更容易刻画，并可扩展到没有度量结构的无穷维拓扑向量空间。

### 定义 3.4.

\(f : \mathbb{R}^n \to \mathbb{R}\) 在 \(x \in \mathbb{R}^n\) 处是Fréchet可微的\(^{23}\)，如果存在一个线性\(^{24}\)映射 \(L(x) : \mathbb{R}^n \to \mathbb{R}\) 使得

\[
\lim_{v \to 0} \frac{f(x+v) - f(x) - L(x)v}{\|v\|} = 0. \tag{3.14}
\]

### 注释 3.2.

该定义最初由M. FRÉCHET [1]于1911年在泛函（即函数的函数）的背景下提出。但是，在有限维下，他的定义等价于O. Stolz\(^{25}\)在1893年、J. Pierpont\(^{26}\)在1905年以及W. H. Young\(^{27}\)在1908–1909年使用的早期全微分概念：

> “事实上，一个等价定义已由M. W. H. YOUNG [1, p. 157], [2, p. 21]于1908年给出，此外，他还明确阐述了其后果。”（译自M. FRÉCHET [2]）\(^{28}\)

> “但是，我注意到这个定义已经出现在Stolz, Grundzüge der Differential und Integral-Rechnung, t. I, p. 133，以及James Pierpont, The theory of functions of real variables, t. I, p. 268中。但是，是W. H. Young首先在他的小书《微积分基本定理》和若干回忆录中真正展示了所有优点。”（译自M. FRÉCHET [3]）

根据V. M. TIMOFIOV [1]，“多元函数的导数和微分的正确定义由K. Weierstrass在19世纪八十年代的讲座中给出。这些讲座在本世纪（20世纪）三十年代出版。多维情况下导数的正确定义也出现在本世纪初的一些德语和英语教科书（Scholz, Young）中，在Weierstrass的影响下。”他没有提供更具体的参考文献，但两人都曾在德国长期逗留期间与Weierstrass有过联系。

不难看出，在x处Fréchet可微的函数在x处也是Gateaux可微的，并且

\(df(x; v) = L(x)v, \forall v \in \mathbb{R}^n.\)

确实，当v = 0时结果成立，因为df(x; 0) = 0 = L(x)0。对于v \neq 0和t > 0，

\(tv \to 0 \text{ as } t \searrow 0.\)

由于f在x处是Fréchet可微的，

\[
\lim_{t \searrow 0} \frac{f(x+tv) - f(x) - L(x)(tv)}{\|tv\|} = 0.
\]

由于t > 0且v \neq 0，消去\|v\|并将表达式改写为

\[
\lim_{t \searrow 0} \left| \frac{f(x+tv) - f(x)}{t} - L(x)v \right| = 0
\]

这就是f在x处沿v方向的半微分df(x; v)，因此

\(df(x; v) = \lim_{t \searrow 0} \frac{f(x+tv) - f(x)}{t} = L(x)v.\)

这正是f在x处沿v方向的半微分的定义。由于映射L(x): \mathbb{R}^n \to \mathbb{R}是线性的，f在x处是Gateaux可微的，并且根据定义3.3的梯度，

\(\forall v \in \mathbb{R}^n, \nabla f(x) \cdot v = df(x; v) = L(x)v.\)

下一个例子表明，在x处Gateaux可微的函数f不一定在x处是Fréchet可微的，甚至不一定在x处连续。

### 示例 3.8.

回到示例3.6中定义的函数f : \mathbb{R}^2 \to \mathbb{R}：

\[
f(x, y) = \begin{cases} \frac{x^6}{(y-x^2)^2 + x^8}, & \text{if } (x,y) \neq (0,0) \\ 0, & \text{if } (x,y) = (0,0). \end{cases}
\]

示例3.6表明，对于所有\((v_1,v_2)\)都有\(df((0,0);(v_1,v_2)) = 0\)，\(f\)在\((0,0)\)处是Gateaux可微的，且\(f\)在\((0,0)\)处不连续。我们现在表明\(f\)在\((0,0)\)处不是Fréchet可微的。

\(v(\alpha) = (\alpha, \alpha^2), \quad \alpha \neq 0.\)

当\(\alpha\)趋于0时，\(v(\alpha)\)趋于\((0,0)\)。计算Fréchet差商

\[
q(\alpha) \stackrel{\text{def}}{=} \frac{f(\alpha, \alpha^2) - f(0,0) - df((0,0); (\alpha, \alpha^2))}{\|(\alpha, \alpha^2)\|}
= \frac{1}{\alpha^3} \frac{1}{(1+\alpha^2)^\frac{1}{2}} \to +\infty \text{ as } \alpha \to 0.
\]

根据定义，函数\(f\)在\((0,0)\)处不是Fréchet可微的。

下一个定理在Fréchet可微性和Hadamard可微性之间架起了桥梁。

### 定理 3.1.

设\(x \in \mathbb{R}^n\)和\(f : \mathbb{R}^n \to \mathbb{R}\)。以下条件等价：

- (i) \(f\)在\(x\)处是Fréchet可微的；
- (ii) \(f\)在\(x\)处是Hadamard可微的。

在维度\(n = 1\)中，Fréchet、Hadamard和Gateaux可微性在\(x\)处重合，并对应于定义2.1(ii)中\(x\)处的导数。

证明。(i) \(\Rightarrow\) (ii)。考虑差商

\[
q(t, w) \stackrel{\text{def}}{=} \frac{df(x + tw) - f(x)}{t}
\]

当\(w \to v\)且\(t \searrow 0\)时。我们有\(h(t, w) \stackrel{\text{def}}{=} tw \to 0\)，因为\(w \to v\)且\(t \searrow 0\)。那么

\[
q(t, w) = Q(h(t, w))\|w\| + L(x)w,
\]

其中

\[
Q(h) \stackrel{\text{def}}{=} \frac{f(x+h) - f(x) - L(x)h}{\|h\|} \text{ if } h \neq 0 \text{ and } Q(0) \stackrel{\text{def}}{=} 0. \tag{3.15}
\]

由于\(f\)在\(x\)处是Fréchet可微的且\(h(t, w) = tw \to 0\)，\(Q(h(t, w)) \to 0\)。此外，由于\(L(x)\)的连续性，当\(w \to v\)时，\(L(x)w \to L(x)v\)。因此，

\[
\lim_{\substack{t \to 0^+ \\ w \to v}} q(t, w) = L(x)v,
\]

\(d_H f(x; v)\)存在，且\(d_H f(x; v) = L(x)v\)关于\(v\)是线性的（且连续的）。

(ii) \(\Rightarrow\) (i) 由于\(f\)是Hadamard可微的，\(d_H f(x; v)\)对所有\(v\)都存在，且映射\(v \mapsto L(x)v \stackrel{\text{def}}{=} d_H f(x; v)\)是线性的。令

\[
\overline{Q} \stackrel{\text{def}}{=} \limsup_{\|h\| \to 0} |Q(h)|,
\]

存在一个序列\(\{h_n\}\)，\(0 \neq h_n \to 0\)，使得\(|Q(h_n)|\)收敛于\(\overline{Q} \in [0, \infty]\)。





由于 \( \{ h/\|h\| : \forall h \in \mathbb{R}^n, h \neq 0 \} \) 是 \( \mathbb{R}^n \) 中半径为 1 的紧球面 \( S \)，因此存在子序列 \( \{h_{n_k}\} \) 和一点 \( v \in S \)，使得

\[
w_{n_k} \stackrel{\text{def}}{=} \frac{h_{n_k}}{\|h_{n_k}\|} \to v \in S.
\]

由于 \( h \neq 0 \),

\[
Q(h) = Q\left(\|h\| \frac{h}{\|h\|}\right) = \frac{f\left(x + \|h\| \frac{h}{\|h\|}\right) - f(x)}{\|h\|} - L(x) \frac{h}{\|h\|}.
\]

由于 \( d_H f(x; v) \) 存在且 \( L(x)w_{n_k} \to L(x)v = d_H f(x; v) \)，选取趋于 0 的子序列 \( t_{n_k} = \|h_{n_k}\| \)，我们得到

\[
\begin{aligned}
Q(h_{n_k}) &= \frac{f(x + t_{n_k} w_{n_k}) - f(x)}{t_{n_k}} - L(x)w_{n_k} \\
&\to d_H f(x; v) - L(x)v = d_H f(x; v) - d_H f(x; v) = 0 \\
&\Rightarrow |Q(h_{n_k})| \to 0 \text{ and } \overline{Q} = \limsup_{h \to 0} |Q(h)| = 0.
\end{aligned}
\]

由于 \( |Q(h)| \ge 0 \) 且上极限 \( \overline{Q} \) 等于零，上极限等于极限，商 \( Q(h) \) 的极限存在且当 \( h \) 趋于 0 时为 0。根据定义，\( f \) 在 \( x \) 处是 Fréchet 可微的。

### 3.3 Hadamard 微分与半微分

通过使用定义 3.1(ii) 中的术语 *Hadamard 可微性*，我们稍微有点“作弊”了。这更多地适用于第 3.1 节引用中微分的几何概念，即 Hadamard 意义下的原始微分，而定义 3.1(ii) 的第 (ii) 部分仅仅是一个等价刻画，这可以从下面定理的第 (ii) 部分中 (a) 和 (c) 的等价性看出。

### 定理 3.2. 设 \( f : \mathbb{R}^n \to \mathbb{R} \) 且 \( x \in \mathbb{R}^n \)。

- (i) 给定方向 \( v \in \mathbb{R}^n \)，以下条件等价：
  - (a) \( d_H f(x; v) \) 存在；
  - (b) 存在 \( g(x, v) \in \mathbb{R} \)，使得对于所有路径 \( h : [0, \infty) \to \mathbb{R}^n \)（其中 \( h(0) = x \) 且 \( dh(0; +1) = v \)），\( d(f \circ h)(0; +1) \) 存在且 \( d(f \circ h)(0; +1) = g(x, v) \)。
- (ii) 以下条件等价：
  - (a) \( f \) 在 \( x \) 处是 Hadamard 可微的；
  - (b) 存在线性映射 \( L(x) : \mathbb{R}^n \to \mathbb{R} \)，使得对于所有路径 \( h : \mathbb{R} \to \mathbb{R}^n \)（其中 \( h(0) = x \) 且 \( dh(0; +1) \) 存在），\( d(f \circ h)(0; +1) \) 存在且
    \[
    d(f \circ h)(0; +1) = L(x)dh(0; +1); \quad (3.16)
    \]
  - (c) 存在线性映射 \( L(x) : \mathbb{R}^n \to \mathbb{R} \)，使得对于所有路径 \( h : \mathbb{R} \to \mathbb{R}^n \)（其中 \( h(0) = x \) 且 \( h'(0) \) 存在），\( (f \circ h)'(0) \) 存在且
    \[
    (f \circ h)'(0) = L(x)h'(0). \quad (3.17)
    \]

_证明._ 只需证明第 (i) 部分中 (a) 和 (b) 的等价性。第 (ii) 部分中 (a) 和 (b) 的等价性是第 (i) 部分的推论。要完成证明，还需证明第 (ii) 部分中 (b) 和 (c) 的等价性。

第 (i) 部分 (a) \(\Rightarrow\) (b). 由于 \( dh(0; +1) \) 存在，对于任何趋于 0 的序列 \( \{t_n > 0\} \)，我们有

\[
u_n \stackrel{\text{def}}{=} \frac{h(t_n) - h(0)}{t_n} \to dh(0; +1) = v.
\]

但是，由于 \( d_H f(x; v) \) 存在，对于所有序列 \( \{t_n > 0\}, t_n \searrow 0, w_n \to v \)，我们有

\[
\frac{f(h(t_n)) - f(h(0))}{t_n} = \frac{f(x + t_n w_n) - f(x)}{t_n} \to d_H f(x; v),
\]

且 \( d(f \circ h)(0; +1) = d_H f(x; v) \) 存在，我们可以选取 \( g(x, v) = d_H f(x; v) \)。

(b) \(\Rightarrow\) (a). 反证法。假设存在序列 \( w_n \to v \) 和 \( \{t_n > 0\}, t_n \searrow 0 \)，使得差商序列

\[
q_n \stackrel{\text{def}}{=} \frac{f(x + t_n w_n) - f(x)}{t_n}
\]

不收敛于 \( g(x, v) \)。因此，存在 \( n > 0 \)，使得对于所有 \( k \ge 1 \)，存在 \( n_k \ge k \)，使得 \( |q_{n_k} - g(x, v)| \ge \eta \)。为简化记号，用 \( (t_n, w_n) \) 表示子序列 \( (t_{n_k}, w_{n_k}) \)。

构造如下新的子序列 \( (t_{n_k}, w_{n_k}) \)。令 \( n_1 \) 为第一个满足 \( t_n \le 1 \) 的 \( n \ge 1 \)。令 \( n_2 \) 为第一个满足 \( t_n \le t_{n_1}/2 \) 的 \( n > n_1 \)。在第 \( k+1 \) 步，令 \( n_{k+1} \) 为第一个满足 \( t_n \le t_{n_k}/2 \) 的 \( n > n_k \)。根据构造，\( n_k > n_{k+1} \) 且 \( t_{n_{k+1}} \le t_{n_k}/2 < t_{n_k} \)。子序列 \( \{(t_{n_k}, w_{n_k})\} \) 满足 \( \{t_{n_k}\} \) 严格单调递减至 0 且 \( w_{n_k} \to v \)。因此，我们可以不失一般性地假设，对于初始序列 \( (t_n, w_n) \)，序列 \( \{t_n\} \) 是严格单调递减的。由于 \( \{w_n\} \) 收敛，存在常数 \( c \)，使得对所有 \( n \) 都有 \( |w_n| \le c \)。对于所有 \( \varepsilon > 0 \)，存在 \( N \)，使得

\[
\forall n > N, \quad \|w_n - v\| < \varepsilon \quad \text{and} \quad t_n < \varepsilon/c.
\]

定义函数 \( h : [0, \infty) \to \mathbb{R}^n \) 如下：

\[
h(t) \stackrel{\text{def}}{=} \begin{cases} x + tv, & \text{if } t \le 0 \\ x + t w_n, & \text{if } t_n \le t < t_{n-1}, \ n \ge 2, \\ x + t w_1, & \text{if } t \ge t_1. \end{cases}
\]

向量函数 \( h \) 在 \( t=0 \) 处连续。确实，它从左连续，因为当 \( t < 0 \) 趋于 0 时，\( h(t) = x + tv \to x = h(0) \)。从右侧看，对于 \( \delta = t_{N+1} > 0 \) 和 \( 0 < t < \delta \)，存在 \( n > N + 1 \) 使得 \( t_n \le t < t_{n-1} \)，因此

\[
\|h(t) - h(0)\| = t \|w_n\| < t_{n-1} \|w_n\| < (\varepsilon/c)c = \varepsilon
\]

且 \( h \) 在 0 处从右连续。

对于右导数，对于 \(\delta = t_{N+1} > 0\) 和 \(0 < t < \delta\)，存在 \(n > N + 1\) 使得 \(t_n \le t < t_{n-1}\) 且

\[
\left\| \frac{h(t) - h(0)}{t} - v \right\| = \|w_n - v\| < \varepsilon
\]

且 \(dh(0; +1) = v\)。对于左导数，我们有 \(dh(0; -1) = -v\)，\(-dh(0; -1) = v = dh(0; +1)\)，并且实际上导数存在且 \(h'(0) = v\)。但是，根据假设，对于这样的函数 \(h\)，\(d(f \circ h)(0; +1)\) 存在且等于 \(g(x, v)\)。另一方面，根据函数 \(h\) 的构造，

\[
q_n = \frac{f(x + t_n w_n) - f(x)}{t_n} = \frac{f(h(t_n)) - f(h(0))}{t_n} \to d(f \circ h)(0; +1) = g(x, v).
\]

这与我们最初的假设 \(q_n \nrightarrow g(x, v)\) 矛盾。

第 (ii) 部分 (b) \(\Rightarrow\) (c). 设 \(h\) 满足 \(h(0) = x\) 且 \(h'(0)\) 存在。那么，

\[
dh(0; +1) = h'(0) = -dh(0; -1)
\]

和从 (b)，

\[
d(f \circ h)(0; +1) = L(x)dh(0; +1) = L(x)h'(0). \quad (3.18)
\]

函数 \(\tilde{h}(t) \stackrel{\text{def}}{=} h(-t)\) 满足 \(\tilde{h}(0) = x\) 且 \(\tilde{h}'(0) = -h'(0)\)。由 (b)，

\[
d(f \circ \tilde{h})(0; +1) = L(x)d\tilde{h}(0; +1) = -L(x)h'(0). \quad (3.19)
\]

因此，

\[
\lim_{t \searrow 0} \frac{f(h(0-t)) - f(h(0))}{t} = \lim_{t \searrow 0} \frac{f(\tilde{h}(t)) - f(\tilde{h}(0))}{t} = -L(x)h'(0)
\]
\[
\Rightarrow d(f \circ h)(0; -1) \text{ 存在且 } d(f \circ h)(0; -1) = -L(x)h'(0) = -d(f \circ h)(0; +1).
\]

所以我们有导数 \((f \circ h)'(0)\) 的存在且 \((f \circ h)'(0) = L(x)h'(0)\)。

(c) \(\Rightarrow\) (b). 设 \(h\) 满足 \(h(0) = x\) 且 \(dh(0; +1)\) 存在。构造新函数 \(\tilde{h} : \mathbb{R} \to \mathbb{R}^n\) 如下：

\[
\tilde{h}(t) \stackrel{\text{def}}{=} \begin{cases} h(t), & \text{if } t \ge 0 \\ h(0) - t dh(0; +1), & \text{if } t < 0. \end{cases}
\]

很容易验证 \(\tilde{h}(0) = h(0) = x\) 且

\[
d\tilde{h}(0; +1) = dh(0; +1) \text{ 且 } d\tilde{h}(0; -1) = -dh(0; +1)
\]
\[
\Rightarrow \tilde{h}'(0) \text{ 存在且 } \tilde{h}'(0) = dh(0; +1).
\]

对于部分 (c),

\[
d(f \circ \tilde{h})(0; +1) = (f \circ \tilde{h})'(0) = L(x)\tilde{h}'(0) = L(x)dh(0; +1).
\]

但是对于 $t > 0$，

\[
\frac{f(h(t)) - f(\tilde{h}(0))}{t} = \frac{f(h(0+t)) - f(h(0))}{t} \Rightarrow d(f \circ \tilde{h})(0; +1) = d(f \circ h)(0; +1)
\]
\[
\Rightarrow d(f \circ h)(0; +1) = L(x)dh(0; +1)
\]

且 (c) 成立。

摘自 M. Fréchet [3] 于 1937 年发表的题为“Sur la notion de différentielle”的论文摘要

作者表明 Stolz-Young$^{31}$ 的全微分等价于 Hadamard 的定义（定理 3.2 (ii) (c)）。另一方面，当后者扩展到泛函时，它比作者的定义更一般……$^{32}$

因为它适用于无度量的函数空间（无穷维）。在同一篇论文中，M. Fréchet [3, p. 239] 提出了以下定义。

### 定义 3.5 (Fréchet 提出的概念). 函数 $f : \mathbb{R}^n \to \mathbb{R}$ 在 \( x \in \mathbb{R}^n \) 处 *可微* 是指存在函数 \( g(x) : \mathbb{R}^n \to \mathbb{R} \)，使得对所有 \( h : \mathbb{R} \to \mathbb{R}^n \)（其中 \( h(0) = x \) 且 \( h'(0) \) 存在），都有

\[
(f \circ h)'(0) = g(x)h'(0). \quad (3.20)
\]

根据定理 3.2(i)，定义 3.5 蕴含 (b)，进而蕴含 (a)，由此可知该函数是 Hadamard 半可微的；即，对于所有 \(v \in \mathbb{R}^n\)，半微分 \( d_H f(x; v) \) 存在。

通过使用 \(h(0)\) 和 \((f \circ h)'(0)\) 而不是 \(dh(0; +1)\) 和 \(d(f \circ h)(0; +1)\)，Fréchet 丢失了一些 Hadamard 半可微函数（按定义 3.1(ii) 的意义），例如 \(\mathbb{R}^n\) 上在 \(x=0\) 处的范数 \(f(x) = \|x\|\)，因为差商

\[
\frac{\|0 + t_n v_n\| - \|0\|}{t_n} = \frac{|t_n|}{t_n} \|v_n\|
\] (3.21)

不收敛，当 \(v_n \to v\) 且 \(t_n \to 0\) 时（序列 \(|t_n|/t_n\) 有收敛于 1 和 -1 的子序列）。确实需要使用正数序列 \(\{t_n\}\) 才能得到差商的收敛

\[ d_H f(0; v) = \lim_{\substack{t_n \to 0 \ v_n \to v \ t_n > 0}} \frac{|t_n|}{t_n} \|v_n\| = \lim_{v_n \to v} \|v_n\| = \|v\|.
\]

因此，定义 3.5 比定义 3.1(ii) 中的 \(d_H f(x; v)\) 稍强一些。然而，它非常引人注目，因为，除了使用半导数 \(dh(0; +1)\) 和 \(d(f \circ h)(0; +1)\) 而不是 \(h'(0)\) 和 \((f \circ h)'(0)\) 之外，他引入了一种不可微的无穷小微积分。我们



shall see that such functions retain two important properties of differentiable functions: they are continuous at x (Theorem 3.7) and the chain rule is applicable to the composition (Theorem 3.4).

Unfortunately, yielding to criticisms, he does not push this new notion further.

> "But as was pointed out by Mr Paul Lévy, such a definition is not sufficient, since a differentiable function in that sense could lose important properties of the differential of simple functions and in particular property (3) (the linearity). Such is, for instance, the case for the function

$$f(x, y) = x \sqrt{\frac{x^2}{x^2 + y^2}} \text{ for } (x,y) \neq (0,0) \text{ with } f(0,0) = 0.$$ (3.22)

(M. FRÉCHET [3, p. 239])

33. From the French: “Mais comme l’a fait observer M. Paul Lévy, telle définition n’est pas suffisante, car une fonction différentiable à ce sens peut perdre d’importantes propriétés de la définition des fonctions simples et en particulier la propriété (3) (la linéarité). Tel est, par exemple, le cas pour la fonction

$$f(x, y) = x \sqrt{\frac{x^2}{x^2 + y^2}} \text{ pour } (x,y) \neq (0,0) \text{ avec } f(0,0) = 0.$$ (3.22)

(M. FRÉCHET [3, p. 239])

Indeed, it is readily checked that for (v, w) \neq (0, 0),

$$d_H f((0,0); (v,w)) = \lim_{(t_n, v_n, w_n) \to (0, v, w)} \frac{f(t_n v_n, t_n w_n) - f(0,0)}{t_n} = v \sqrt{\frac{v^2}{v^2 + w^2}}$$

is not linear in (v, w). Far from discarding this new notion, his example shows that such functions exist.

Definition 3.1(i) of the semidifferential df(x; v) and of the differential can be found in the posthumous work 34 of R. GATEAUX [6, 7] published in 1919 and 1922 up to the difference that he is using directional derivatives in Definition 3.2, where the variable t goes to 0, rather than the semidifferential where the variable t goes to 0 by positive values as U. DINI [1] was already doing in 1878. This notion would have been inspired to him during a visit to V. Volterra 35 in the early times of the calculus of variations.

Definition 3.1(ii) of the Hadamard semidifferential d_H f(x; v) and of the differential can be found in J.-P. PENOT [1, p. 250] in 1978 under the name M-semidifferentiability and M-differentiability. He attributes M-differentiability to A. D. MICHAL [1] in 1938 for infinite-dimensional spaces. A. D. MICHAL [1] makes the connection between his M-differentiability and what he calls the M-H-differentiability that is nothing but the geometric version of the Hadamard differential in infinite dimension (see part (c) of Theorem 3.2(ii)) that Fréchet had already introduced and promoted in his 1937 paper. A. D. MICHAL [1]

34. Nous adoptons maintenant au Calcul fonctionnel la notion de variation, qui nous rendra les services que rend la différentielle totale dans la théorie des fonctions d’un nombre fini de variables. $\delta F(\xi) = [\frac{d}{dt} F(x + t.h)]_{t=0}$ (see R. GATEAUX [7 page 3]).

“... Considérons U(z + t.z₁). Supposons que $[\frac{d}{dt} U(z + t.z_1)]_{t=0}$ existe quelque soit t₁. On l'appelle la variation première de U au point z : $\delta U(z, t_1)$. C'est une fonction de z et t₁ qu'on suppose habituellement linéaire, en chaque point z ; par rapport à t₁ (see R. GATEAUX [6 page 11]).

35. Vito Volterra (1860-1940).

A. D. MICHAL [1] also introduces the equivalent in infinite dimension of the semidifferential of Definition 3.5 that Fréchet had proposed in 1937.

However, as pointed out in (3.21), the norm is not semidifferentiable according to the definitions of the semidifferential introduced by Fréchet and Michal, but it becomes semidifferentiable for the slightly weaker definition introduced by Penot (our Definition 3.1(ii) of \(d_H f(x; v)\)). 36 Keeping all this in mind, we have opted for the terminology Hadamard semidifferential rather than M-semidifferential or Penot semidifferential.

### 3.4 Operations on Semidifferentiable Functions

### 3.4.1 Algebraic Operations, Lower and Upper Envelopes

Theorem 3.3. Let \(x \in \mathbb{R}^n\) be a point and \(v \in \mathbb{R}^n\) be a direction.

(i) Let \(f, g : \mathbb{R}^n \to \mathbb{R}\) be such that \(df(x; v)\) and \(dg(x; v)\) exist. Then

\(d(f + g)(x; v) = df(x; v) + dg(x; v)\) (3.23)

\(d(fg)(x; v) = df(x; v)g(x) + f(x)dg(x; v)\) (3.24)

by defining

\((f + g)(x) \stackrel{\text{def}}{=} f(x) + g(x), \quad \forall x \in \mathbb{R}^n\) (3.25)

\((fg)(x) \stackrel{\text{def}}{=} f(x)g(x), \quad \forall x \in \mathbb{R}^n.\) (3.26)

If \(\alpha \in \mathbb{R}\), then

\(d(\alpha f)(x; v) = \alpha df(x; v)\)

by defining

\((\alpha f)(x) \stackrel{\text{def}}{=} \alpha f(x).\)

(ii) Let \(I\) be a finite set of indices, \(\{f_i : i \in I\}, f_i : \mathbb{R}^n \to \mathbb{R}\), a family of functions such that \(df_i(x; v)\) exists, and the upper envelope

\(h(x) \stackrel{\text{def}}{=} \max_{i \in I} f_i(x), \quad x \in \mathbb{R}^n.\) (3.27)

Then

\(dh(x; v) = \max_{i \in I(x)} df_i(x; v), \text{ where } I(x) \stackrel{\text{def}}{=} \{i \in I : f_i(x) = h(x)\}.\) (3.28)

Similarly, for the lower envelope

\(k(x) \stackrel{\text{def}}{=} \min_{i \in I} f_i(x), \quad x \in \mathbb{R}^n\) (3.29)

we have

\(dk(x; v) = \min_{i \in J(x)} df_i(x; v), \text{ where } J(x) \stackrel{\text{def}}{=} \{i \in I : f_i(x) = k(x)\}.\) (3.30)

### Corollary 1. Under the assumptions of Theorem 3.3, all the operations are verified for Hadamard semidifferentiable functions.

Proof. (i) By definition. (ii) It is sufficient to prove the result for two functions \(f_1\) and \(f_2\) \[ h_1(x) = \max\{f_1(x), f_2(x)\}. \]

From this, we can go to three functions by letting \[ h_2(x) = \max\{h_1(x), f_3(x)\} = \max\{f_i(x) | 1 \le i \le 3\}, \]

and so on. Then, repeat the construction for a finite number of functions. We distinguish three cases (see Figures 3.7 and 3.8):

![](img/5414775b3c1dab235750c9da1042cf00_110_0.png)

Figure 3.7. Upper envelope of two functions.

![](img/5414775b3c1dab235750c9da1042cf00_110_1.png)

Figure 3.8. Upper envelope of three functions.

- (a) \( f_1(x) = f_2(x) \), (b) \( \underline{f_1}(x) > \underline{f_2}(x) \), (c) \( \underline{f_1}(x) < \underline{f_2}(x) \).

- (a) \( \underline{f_1}(x) = \underline{f_2}(x) \). On a \( h_1(x) = f_1(x) = f_2(x) \). For \( t > 0 \),

\[ \frac{h_1(x+tv) - h_1(x)}{t} = \max \left\{ \frac{f_1(x+tv) - h_1(x)}{t}, \frac{f_2(x+tv) - h_1(x)}{t} \right\} = \max \left\{ \frac{f_1(x+tv) - f_1(x)}{t}, \frac{f_2(x+tv) - f_2(x)}{t} \right\}. \]

As both limits exist,
\[ dh(x; v) = \max\{df_1(x; v), df_2(x; v)\}. \]

- (b) \( \underline{f_1}(x) > \underline{f_2}(x) \). Then \( h_1(x) = f_1(x) \) and, by continuity of \( f_1(x+tv) \) and \( f_2(x+tv) \) with respect to \( t > 0 \), there exists \( \bar{t} > 0 \) such that \( f_1(x+tv) > f_2(x+tv) \), \( \forall 0 < t < \bar{t} \).

Then, for \( 0 < t < \bar{t} \),
\[ \frac{h_1(x+tv) - h_1(x)}{t} = \frac{f_1(x+tv) - f_1(x)}{t} \to df_1(x; v). \]

- (c) \( \underline{f_1}(x) < \underline{f_2}(x) \). Repeat (b) by interchanging the indices. \(\square\)

This key theorem better motivates the introduction of semidifferentials. Indeed, the classical notion of differential fails when applied to the max of two (however smooth) functions at points where both functions are "active" and it becomes necessary to weaken the notion of differential to the one of semidifferential.

### 3.4.2 Chain Rule for the Composition of Functions

One important option in a good differential calculus is the chain rule for the composition \( h \) of two functions: \( f : \mathbb{R}^n \to \mathbb{R}^m \) and \( g : \mathbb{R}^m \to \mathbb{R}^p \), where \( m \) and \( n \) are positive integers,

```
\(\mathbb{R}^m \xrightarrow{g} \mathbb{R}^n \xrightarrow{f} \mathbb{R} \qquad \qquad \left| \frac{\partial h}{\partial x_j}(x) = \sum_{k=1}^n \frac{\partial f}{\partial y_k}(g(x)) \frac{\partial g_k}{\partial x_j}(x), 1 \le j \le m. \right.\)
\( x \mapsto h(x) \stackrel{def}{=} f(g(x)) : \mathbb{R}^m \to \mathbb{R}, \)
```

An analogous result holds for semidifferentials: given \( v = \sum_{j=1}^m v_j e_j \),

```
\(\sum_{j=1}^m \frac{\partial h}{\partial x_j}(x) v_j = \sum_{j=1}^m \sum_{k=1}^n \frac{\partial f}{\partial y_k}(g(x)) \frac{\partial g_k}{\partial x_j}(x) v_j = \sum_{k=1}^n \frac{\partial f}{\partial y_k}(g(x)) \sum_{j=1}^m \frac{\partial g_k}{\partial x_j}(x) v_j\)
\(\Rightarrow dh(x; v) = \sum_{k=1}^n \frac{\partial f}{\partial y_k}(g(x)) dg_k(x; v) = df \left( g(x); \sum_{k=1}^n dg_k(x; v) e_k \right)\)
\(\Rightarrow dh(x; v) = df (g(x); dg(x; v)),\)
```

where \( g = (g_1, \dots, g_n) \) and \( dg(x; v) = (dg_1(x; v), \dots, dg_n(x; v)) \) is the extension of the notion of semidifferential to vector-valued functions \( g : \mathbb{R}^m \to \mathbb{R}^p \).





## Definition 3.6.

设 \( m \ge 1, n \ge 1 \) 为两个整数，\( g : \mathbb{R}^m \to \mathbb{R}^n \) 为一个向量值函数，\( x \in \mathbb{R}^m \) 为一个点，\( v \in \mathbb{R}^m \) 为一个方向。

- (i) g 在 x 处沿方向 v 是（盖托）半可微的，如果
  
  $$ \lim_{t \to 0} \frac{g(x+tv) - g(x)}{t} \text{ exists in } \mathbb{R}^n. $$

- (ii) g 在 x 处沿方向 v 是阿达马半可微的，如果
  
  $$ \lim_{\substack{t \to 0 \\ w \to v}} \frac{g(x+tw) - g(x)}{t} \text{ exists in } \mathbb{R}^n. $$

- (iii) g 在 x 处是盖托可微的，如果对所有 \( v \in \mathbb{R}^m \) dg(x; v) 存在，且映射
  
  $$ v \mapsto dg(x; v) : \mathbb{R}^m \to \mathbb{R}^n $$
  
  是线性的。定义线性映射
  
  $$ v \mapsto Dg(x)v \stackrel{\text{def}}{=} dg(x; v) : \mathbb{R}^m \to \mathbb{R}^n $$

  该映射将被称为 g 在 x 处的雅可比映射$^{37}$。

上面的定义等同于对向量函数 \( g = (g_1, \dots, g_n) : \mathbb{R}^m \to \mathbb{R}^n \) 的每个分量 \( g_i(x) = g(x) \cdot e_i^n, 1 \le i \le n \) 应用实值函数的定义。

## Definition 3.7.

设 \( m \ge 1, n \ge 1 \) 为两个整数，\( g : \mathbb{R}^m \to \mathbb{R}^n \) 为一个向量值函数，\( x \in \mathbb{R}^m \) 为一个点，\( v \in \mathbb{R}^m \) 为一个方向。

- (i) g 在 x 处沿方向 v 是（盖托）半可微的，如果对每个分量 \( g_i \)，\( dg_i(x; v) \) 存在。

- (ii) g 在 x 处沿方向 v 是阿达马半可微的，如果对每个分量 \( g_i \)，\( dg_i(x; v) \) 存在。

- (iii) g 在 x 处是盖托可微的，如果 g 的每个分量 \( g_i \) 在 x 处都是盖托可微的。映射
  
  $$ v \mapsto Dg(x)v \stackrel{\text{def}}{=} \sum_{i=1}^n dg_i(x; v) e_i^n : \mathbb{R}^m \to \mathbb{R}^n $$

  称为 g 在 x 处的雅可比映射，相关的 \( n \times m \) 矩阵

  \( Dg(x)_{ij} \stackrel{\text{def}}{=} dg_i(x; e_j^m), \quad 1 \le i \le n, 1 \le j \le m, \)

  称为雅可比矩阵，其中 \( \{e_j^m : j = 1, \dots, m\} \) 和 \( \{e_i^n : i = 1, \dots, n\} \) 分别是 \( \mathbb{R}^m \) 和 \( \mathbb{R}^n \) 中的标准正交归一基。

## Remark 3.3.

当 \( m = n \) 时，矩阵 \( Dg(x) \) 行列式的绝对值称为 g 在 x 处的 *雅可比*。

## Theorem 3.4 (两个函数复合的半微分).

设 \( n \ge 1 \) 和 \( m \ge 1 \) 为两个整数，\( g: \mathbb{R}^m \to \mathbb{R}^n \) 和 \( f: \mathbb{R}^n \to \mathbb{R} \) 为两个函数，\( x \) 为 \( \mathbb{R}^m \) 中的一点，\( v \) 为 \( \mathbb{R}^m \) 中的一个方向。考虑复合 \( (f \circ g)(x) = f(g(x)) \)。假设 (a) \( dg(x; v) \) 在 \( \mathbb{R}^n \) 中存在，(b) \( df(g(x); dg(x; v)) \) 在 \( \mathbb{R} \) 中存在。

那么，

- (i) \( d(f \circ g)(x; v) \) 存在且 
  \( d(f \circ g)(x; v) = d_H f(g(x); dg(x; v)); \) (3.31)

- (ii) 如果此外 \( d_H g(x; v) \) 存在，则 \( d_H(f \circ g)(x; v) \) 存在且 
  \( d_H(f \circ g)(x; v) = d_H f(g(x); d_H g(x; v)). \) (3.32)

## Corollary 1.

如果此外 \( f \) 在 \( g(x) \) 处是盖托可微的且 \( g \) 在 x 处是盖托可微的，那么$^{38}$ 
\( \forall v \in \mathbb{R}^m, \quad \nabla(f \circ g)(x) \cdot v = \nabla f(g(x)) \cdot Dg(x) \cdot v. \) (3.33)

结果也可以写成矩阵形式

\( \underbrace{\nabla(f \circ g)(x)}_{m \times 1} = \underbrace{[Dg(x)]^\top}_{m \times n} \underbrace{\nabla f(g(x))}_{n \times 1}, \) (3.34)

其中 \( Dg(x) \) 是 \( g: \mathbb{R}^m \to \mathbb{R}^n \) 的雅可比 \( m \times n \) 矩阵，

\( [Dg(x)]_{ij} = \partial_j g_i(x), \quad 1 \le i \le n, \quad 1 \le j \le m, \) (3.35)

且 \( \nabla f(g(x)) \) 被视为列向量或 \( n \times 1 \) 矩阵。如果 \( \nabla f(g(x)) \) 被视为行向量或 \( 1 \times n \) 矩阵，则公式形式为

\( \underbrace{\nabla(f \circ g)(x)}_{1 \times m} = \underbrace{\nabla f(g(x))}_{1 \times n} \underbrace{Dg(x)}_{n \times m} \)

## Remark 3.4.

定理 3.4 扩展到两个向量值函数 \( g: \mathbb{R}^m \to \mathbb{R}^n \) 和 \( f: \mathbb{R}^n \to \mathbb{R}^p \) 的复合 \( h \)，其中 \( m, n, \) 和 \( p \) 为正整数，
\( \mathbb{R}^m \xrightarrow{g} \mathbb{R}^n \xrightarrow{f} \mathbb{R}^p, \quad x \mapsto h(x) \stackrel{\text{def}}{=} f(g(x)): \mathbb{R}^m \to \mathbb{R}^p \)
\( dh(x; v) = df(g(x); dg(x; v)) \)

在假设 \(d_H f(g(x); dg(x; v))\) 在 \(\mathbb{R}^p\) 中存在的前提下。当函数是阿达马可微时，

\(\frac{\partial h_i}{\partial x_j} = \sum_{k=1}^n \frac{\partial f_i}{\partial y_k}(g(x)) \frac{\partial g_k}{\partial x_j}(x), \quad 1 \le i \le p, 1 \le j \le m,\)

\(Dh(x) = Df(g(x)) Dg(x).\)

同样，可以考虑有限个函数的复合。例如，三个阿达马半可微函数 \(g_1 \circ g_2 \circ g_3\) 的复合的阿达马半微分由

\(d_H(g_1 \circ g_2 \circ g_3)(x; v) = d_H g_1(g_2(g_3(x)); d_H g_2(g_3(x); d_H g_3(x; v))).\)

给出。

这一切都扩展到张量。

定理 3.4 的证明。(i) 对于 \(t > 0\)，考虑差商的极限

\(q(t) \stackrel{\text{def}}{=} \frac{1}{t} [f(g(x+tv)) - f(g(x))].\)

项 \(f(g(x+tv))\) 可以写成

\(g(x+tv) = g(x) + t \frac{g(x+tv) - g(x)}{t} = g(x) + t v(t)\)

通过引入函数

\(v(t) \stackrel{\text{def}}{=} \frac{g(x+tv) - g(x)}{t}.\)

根据 \(dg(x; v)\) 存在的假设，

\(v(t) \to Dg(x; v) \text{ as } t \searrow 0^+.\)

差商现在形式为

\(q(t) = \frac{1}{t} [f(g(x) + t v(t)) - f(g(x))].\)

根据 \(d_H f(g(x); dg(x; v))\) 的定义和存在性，极限存在且

\(\lim_{t \searrow 0^+} q(t) = d_H f(g(x); dg(x; v)).\)

(ii) 对于 \(t > 0\) 和 \(w \in \mathbb{R}^m\)，考虑差商

\(q(t, w) \stackrel{\text{def}}{=} \frac{1}{t} [f(g(x+tw)) - f(g(x))].\)

项 \(f(g(x+tw))\) 可以改写为形式

\(g(x+tw) = g(x) + t \frac{g(x+tw) - g(x)}{t} = g(x) + t v(t, w)\)

通过引入函数

\( v(t, w) \stackrel{\text{def}}{=} \frac{g(x+tw)-g(x)}{t} \).

但是，根据假设，\( d_H g(x; v) \) 存在且

\( v(t, w) \rightarrow d_H g(x; v) \text{ as } t \searrow 0^+ \text{ and } w \rightarrow v. \)

差商现在形式为

\( q(t, w) = \frac{1}{t} [f(g(x) + t v(t, w)) - f(g(x))]. \)

根据 \( d_H f(g(x); d_H g(x; v)) \) 的定义和存在性，极限存在且

\( \lim_{\substack{t \searrow 0^+ \\ w \rightarrow v}} q(t, w) = d_H f(g(x); d_H g(x; v)). \)

## Remark 3.5.

重要的是要回忆，半微分 \( d_H f(x; v) \) 在 \( v \) 中不一定是线性的，如函数 \( f(x) = \|x\| \) 所示，对于该函数 \( d_H f(0; v) = \|v\| \)。

较弱的假设 \( dg(x; v) \) 和 \( df(g(x); dg(x; v)) \) 存在不足以证明定理。证明关键使用了更强的假设，即 \( d_H f(g(x); dg(x; v)) \) 也存在。这通过盖托可微函数 \( f \) 和无穷可微函数 \( g^{39} \) 的复合 \( f \circ g \) 的一个例子来说明。复合 \( f \circ g \) 在 0 处对任何方向 \( v \neq 0 \) 都不是盖托可微的，甚至不是盖托半可微的。

## Example 3.9.

考虑函数

\( f : \mathbb{R}^2 \rightarrow \mathbb{R}, f(x,y) = \frac{x^6}{(y-x^2)^2 + x^8} \text{ if } (x, y) \neq (0, 0) \text{ and } f(0, 0) = 0 \quad g : \mathbb{R} \rightarrow \mathbb{R}^2, g(x) = \begin{bmatrix} x \\ x^2 \end{bmatrix}. \)

我们在示例 3.6 中已看到 \( f \) 在 \( (0, 0) \) 处是盖托可微的且

\( \nabla f(0, 0) = \begin{bmatrix} 0 \\ 0 \end{bmatrix}. \)

很容易看出 \( g \) 在 \( \mathbb{R} \) 上是无穷连续可微的或 \( C^{(\infty)} \) 类，且相关的雅可比矩阵是

\( Dg(x) = \begin{bmatrix} 1 \\ 2x \end{bmatrix}. \)

f 和 g 的复合由下式给出：

\( h(x) = f(g(x)) = \begin{cases} 1/x^2, & \text{if } x \neq 0 \\ 0, & \text{if } x = 0. \end{cases} \)





应用链式法则，我们得到
\[
h'(0) = [Dg(0)]^T \nabla f(g(0)) = [1 \quad 0] \begin{bmatrix} 0 \\ 0 \end{bmatrix} = 0.
\]
然而，这个结果是错误的，因为复合函数 $h(x) = f(g(x))$ 作为实变量 $x$ 的实值函数，在 0 处既不连续，也不右连续或左连续。因此，它在 $x = 0$ 处沿任何方向 $u \neq 0$ 都不是（Gateaux）半可微的。这说明 $f$ 的 Gateaux 可微性是不够的。需要 $f$ 在 $(0,0)$ 处具有 Hadamard 半可微性或可微性。

### 3.5 利普希茨函数

### 3.5.1 定义及其 Hadamard 半微分

### 定义 3.8.

设 $f : \mathbb{R}^n \to \mathbb{R}$。

- (i) 若存在 $c(x) > 0$ 和 $x$ 的一个邻域 $V(x)$，使得
  \[
  \forall y, z \in V(x), \quad |f(z) - f(y)| \le c(x) \|z - y\|,
  \]
  则称 $f$ 在 $x$ 处是利普希茨的。

- (ii) 若对每个 $x \in U$，都存在 $c(x) > 0$ 和 $x$ 的一个邻域 $V(x)$，使得
  \[
  \forall y, z \in V(x) \cap U, \quad |f(z) - f(y)| \le c(x) \|z - y\|,
  \]
  则称 $f$ 在 $\mathbb{R}^n$ 的子集 $U$ 上是局部利普希茨的。

- (iii) 若存在 $c(U) > 0$ 使得
  \[
  \forall y, z \in U, \quad |f(z) - f(y)| \le c(U) \|z - y\|,
  \]
  则称 $f$ 在 $\mathbb{R}^n$ 的子集 $U$ 上是利普希茨的。

### 例 3.10.

范数 $f(x) = \|x\|$ 在 $\mathbb{R}^n$ 上是利普希茨的，因为

\[
\forall y, z \in \mathbb{R}^n, \quad |f(y) - f(z)| = |\|y\| - \|z\|| \le \|y - z\|,
\]

利普希茨常数为 $c(\mathbb{R}^n) = 1$。函数 $f(x) = \|x\|^2$ 在 $\mathbb{R}^n$ 上是局部利普希茨的，因为对所有 $x \in \mathbb{R}^n, r > 0$，

\[
\forall y, z \in B_r(x), \quad |f(y) - f(z)| = \left| \|y\|^2 - \|z\|^2 \right| \le \|y+z\| \|y-z\| \le 2(r + \|x\|)\|y - z\|,
\]

局部常数为 $c(x) = 2(r + \|x\|)$。

### 定理 3.5. 设 $f : \mathbb{R}^n \to \mathbb{R}$ 在 $x \in \mathbb{R}^n$ 处是利普希茨的。

- (i) 若 $df(x; v)$ 存在，则 $d_H f(x; v)$ 存在。特别是，$d_H f(x; 0)$ 存在。

- (ii) 若对所有 $v \in \mathbb{R}^n$，$df(x; v)$ 都存在，则对所有 $v \in \mathbb{R}^n$，$d_H f(x; v)$ 都存在，且
  \[
  \forall v, w \in \mathbb{R}^n, \quad |d_H f(x; v) - d_H f(x; w)| \le c(x) \|v - w\|, \quad (3.36)
  \]

其中 $c(x)$ 是定义 3.8(i) 中与 $x$ 的邻域 $V(x)$ 相关的利普希茨常数。

证明. (i) 考虑任意收敛于 \(v\) 的序列 \(\{w_n\}\)，\(t > 0\)，以及差商
\[
\frac{f(x+tw_n)-f(x)}{t} = \frac{f(x+tw_n)-f(x+tv)}{t} + \frac{f(x+tv)-f(x)}{t}.
\]

根据假设，当 \(t \searrow 0\) 时，第二项趋于 \(df(x; v)\)。由于 $f$ 在 $x$ 处是利普希茨的，
\[
\exists c(x), \forall y, z \in V(x), \quad |f(y) - f(z)| \le c(x)\|y - z\|
\]

第一项的绝对值可估计为：
\[
\left| \frac{f(x+tw_n)-f(x+tv)}{t} \right| \le c(x)\|w_n - v\| \to 0 \text{ 当 } n \to \infty.
\]

由于极限 0 与序列 \(w_n \to v\) 的选择无关，根据 Hadamard 半导数的定义，\(d_H f(x; v)\) 存在，且
\[
d_H f(x; v) = df(x; v), \quad \forall v \in \mathbb{R}^n.
\]

对于 \(v=0\)，\(d_H f(x; 0) = 0\) 始终存在。因此，\(d_H f(x; 0)\) 存在。

(ii) 对所有 \(v, w \in \mathbb{R}^n\) 和足够小的 \(t > 0\)，\(x + tv\) 和 \(x + tw\) 属于 \(V(x)\)，且
\[
\left| \frac{f(x+tv)-f(x)}{t} - \frac{f(x+tw)-f(x)}{t} \right| \le c(x)\|v - w\|.
\]

当 $t$ 趋于零时，$|d_H f(x; v) - d_H f(x; w)| = |df(x; v) - df(x; w)| \le c(x)\|v - w\|.$

### 例 3.11.

由于范数 \(f(x) = \|x\|\) 在 \(\mathbb{R}^n\) 上是利普希茨的且 \(df(x; v)\) 存在，因此 \(d_H f(x; v)\) 也存在。

#### 3.5.2 Dini 和 Hadamard 上下半微分

为了得到 \(d_H f(x; v)\) 的存在性，\(df(x; v)\) 的存在是必要的。一般来说，对于任意利普希茨函数，这并不成立。例如，对于凸集 \(U\)，\(d_H d_U(x; v)\) 存在，因为 \(d_U\) 是凸的且在 \(\mathbb{R}^n\) 上一致利普希茨，但对于糟糕的集 \(U\)，半微分在某些点可能不存在。然而，由于 $f$ 在 $x$ 处是利普希茨的，差商
\[
\left| \frac{f(x+tv)-f(x)}{t} \right| \le c(x)\|v\|
\]

在 $t$ 趋于零时是有界的，且下极限和上极限存在且有限。事实上，这样的极限存在于更大的函数类中。

### 定义 3.9.

- (i) 给定函数 \(f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}\) 和 \(x \in \text{dom } f\)，
  \[
  \underline{d} f(x; v) \stackrel{\text{def}}{=} \liminf_{t \searrow 0^+} \frac{f(x+tv)-f(x)}{t}
  \]
  称为 Dini 下半微分。

- (ii) 给定函数 $f : \mathbb{R}^n \to \mathbb{R} \cup \{-\infty\}$ 和 $x \in \text{dom } f$，
  \[
  \overline{d} f(x; v) \stackrel{\text{def}}{=} \limsup_{t \searrow 0^+, w \to v} \frac{f(x+tv) - f(x)}{t}
  \]
  称为 Dini 上半微分。

根据定义，$\overline{d} f(x; v) = -d(-f)(x; v)$，因此研究下半概念即可得到上半概念的性质。

事实上，当 $f$ 在 $x$ 处是利普希茨的时，我们甚至能得到更强的结果，因为差商

\[
\left| \frac{f(x+tw) - f(x)}{t} \right| \le c(x) (\|v\| + \|w - v\|)
\]

在 $t \to 0$ 且 $w \to v$ 时也是有界的。

### 定义 3.10.

- (i) 给定函数 $f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ 和 $x \in \text{dom } f$，
  \[
  \underline{d}_H f(x; v) \stackrel{\text{def}}{=} \liminf_{\substack{w \to v \\ t \searrow 0^+}} \frac{f(x+tw) - f(x)}{t}
  \]
  称为 Hadamard 下半微分。

- (ii) 给定函数 $f : \mathbb{R}^n \to \mathbb{R} \cup \{-\infty\}$ 和 $x \in \text{dom } f$，
  \[
  \overline{d}_H f(x; v) \stackrel{\text{def}}{=} \limsup_{\substack{w \to v \\ t \searrow 0^+}} \frac{f(x+tv) - f(x)}{t}
  \]
  称为 Hadamard 上半微分。

同样，上半概念可从下半概念得到，因为

\[
\overline{d}_H f(x; v) = -\underline{d}_H (-f)(x; v). \tag{3.37}
\]

当 $f$ 在 $x$ 处是利普希茨的时，Dini 和 Hadamard 概念重合，且半微分是有限的。这与之前的下半连续和上半连续等概念一致。

#### 3.5.3 Clarke 上下半微分

利普希茨函数是 F. H. CLARKE [1] 在 1973 年引入另一种半微分的动机之一。他考虑了差商

\[
\frac{f(y+tv) - f(y)}{t} .
\]

对于在 $x$ 处的利普希茨函数，当 $t \searrow 0$ 且 $y \to x$ 时，该差商有界，

\[
\left| \frac{f(y+tv) - f(y)}{t} \right| \le c(x) \|v\|,
\]

且下极限和上极限均存在且有限。这里，仅 $x \in \text{dom } f$ 不足以使差商 $f(y+tv) - f(y)$ 在 $x$ 的邻域内有意义，这可以从第 2 章例 9.1 中的凸函数在其有效域上的点 $(0, 0)$ 处看出。

### 定义 3.11.

设 $f : \mathbb{R}^n \to \mathbb{R}$ 在 $x$ 处是利普希茨的，且 $v \in \mathbb{R}^n$ 为一个方向。$^{42}$

- (i) $f$ 在 $x$ 处沿方向 $v$ 的 Clarke 上半微分为$^{43}$
  \[
  \bar{d}_c f(x; v) \stackrel{\text{def}}{=} \limsup_{\substack{y \to x \\ t \searrow 0}} \frac{f(y+tv) - f(y)}{t}.
  \] (3.38)

- (ii) $f$ 在 $x$ 处沿方向 $v$ 的 Clarke 下半微分为$^{44}$
  \[
  \underline{d}_c f(x; v) \stackrel{\text{def}}{=} \liminf_{\substack{y \to x \\ t \searrow 0}} \frac{f(y+tv) - f(y)}{t}.
  \] (3.39)

同样，下半概念可从上半概念得到，因为
\[
\underline{d}_c f(x; v) = -\bar{d}_c(-f)(x; v).
\] (3.40)

对于在 $x$ 处的利普希茨函数，上下 Clarke 半导数是 $x$ 处严格可微性$^{45}$ 概念的松弛，本书不会使用该概念。

$^{42}$对于函数 $f : \mathbb{R}^n \to \mathbb{R}$，在 $x$ 处利普希茨的定义要求 $f$ 在 $x$ 的邻域内有限，即 $x \in \text{int}(\text{dom } f)$。
$^{43}$F. H. Clarke [2, p. 10] 中的广义方向导数。
$^{44}$P. Cannarsa 和 C. Sinestrari [1, Dfn. 3.11.1, p. 54] 中的广义下导数。
$^{45}$函数 $f$ 若在 $x$ 处利普希茨，且存在线性算子 $L(x) : \mathbb{R}^n \to \mathbb{R}^n$ 使得对所有 $v \in \mathbb{R}^n$，
\[
\exists L(x) : \mathbb{R}^n \to \mathbb{R}^n \text{ linear such that } \forall v \in \mathbb{R}^n, \lim_{\substack{y \to x \\ t \searrow 0}} \frac{f(y+tv) - f(y)}{t} = L(x)(v).
\] (3.41)

则称 $f$ 在 $x$ 处严格可微（参见，例如，J. M. Borwein 和 A. S. Lewis [1, p. 112]）。

它比 Fréchet 可微性更强，如下面的函数示例所示：

\[
f(x) \stackrel{\text{def}}{=} x^2 \sin(1/x), x \neq 0, \text{且 } f(0) = 0.
\]

它在 $x \neq 0$ 处显然可微。在 $x = 0$ 处，对于 $v \neq 0$ 考虑差商

\[
\frac{f(x+tv) - f(0)}{t} = \frac{(tv)^2 \sin(1/tv) - 0}{t} = tv^2 \sin(1/(tv)) \to 0.
\]

它在 $x = 0$ 处不是严格可微的。取 $v = 1$ 和点序列 $y_n = 1/[(n + 1/2)\pi] \to 0$ 以及 $t_n = 1/[(n + 1/2)\pi] - 1/[(n + 3/2)\pi] \searrow 0$。那么 $(f(y_n + t_n v) - f(y_n))/t_n$ 在 $n \to \infty$ 时振荡趋向 $\pm 1/\pi$。





## 注释 3.6.

我们将在第 4.4 节中看到，当 Hadamard 半微分存在时，定义 3.9、3.10 和 3.11 中的六个概念中的五个可以重合：对于半凸函数，

\[
\forall x \in \text{dom } f, \quad d f(x; v) = d_H f(x; v) = \overline{d}_C f(x; v) = \limsup_{\substack{t \to 0^+ \\ y \to x}} \frac{f(y + tv) - f(y)}{t} \tag{3.42}
\]

和对于半凹函数，

\[
\forall x \in \text{dom } f, \quad d f(x; v) = d_H f(x; v) = \underline{d}_C f(x; v) = \liminf_{\substack{t \to 0^+ \\ y \to x}} \frac{f(y + tv) - f(y)}{t} \tag{3.43}
\]

一般来说，$d_H f(x; v)$ 的存在并不意味着 $\underline{d}_C f(x; v) = d_H f(x; v) = \overline{d}_C f(x; v)$，如下例所示。考虑 $\mathbb{R}$ 上的函数 $f(x) = |x|$。我们知道 $d_H f(0; v) = |v|$。选择方向 $v = 1$ 和序列 $y_n = (-1)^n / n$ 及 $t_n = 1/n$。微分商

\[
\frac{|y_n + t_n v| - |y_n|}{t_n} = (-1)^n
\]

当 $n \to \infty$ 时在 $+1$ 和 $-1$ 之间振荡，并且

\[
\underline{d}_C f(0; 1) = -1 < d_H f(0; 1) = |1| = 1 = \overline{d}_C f(0; 1). \quad \square
\]

#### 3.5.4 上下次微分的性质

下一个定理给出了 Lipschitz 函数上述半微分的性质和关系。

### 定理 3.6. 设 $f : \mathbb{R}^n \to \mathbb{R}$ 在 $x \in \mathbb{R}^n$ 处是 Lipschitz 的。

- (i) 对于所有 $v \in \mathbb{R}^n$，
  \[
  \underline{d}_C f(x; v) \le \underline{d}_H f(x; v) = \underline{d} f(x; v) \le \overline{d} f(x; v) = \overline{d}_H f(x; v) \le \overline{d}_C f(x; v). \tag{3.44}
  \]

- (ii) $d_H f(x; 0)$ 存在且 $d_C f(x; 0) = d_H f(x; 0) = \overline{d}_C f(x; 0) = 0$。

- (iii) 映射 $v \mapsto \underline{d}_C f(x; v)$、$v \mapsto d_H f(x; v)$、$v \mapsto \overline{d}_H f(x; v)$ 和 $v \mapsto \overline{d}_C f(x; v)$ 是正齐次的，并且对于所有 $v, w \in \mathbb{R}^n$，
  \[
  |\underline{d}_C f(x; w) - \underline{d}_C f(x; v)| \le c(x) \|w - v\| \tag{3.45}
  \]
  \[
  |\underline{d}_H f(x; w) - \underline{d}_H f(x; v)| \le c(x) \|w - v\| \tag{3.46}
  \]
  \[
  |\overline{d}_H f(x; w) - \overline{d}_H f(x; v)| \le c(x) \|w - v\| \tag{3.47}
  \]
  \[
  |\overline{d}_C f(x; w) - \overline{d}_C f(x; v)| \le c(x) \|w - v\|. \tag{3.48}
  \]

此外，$v \mapsto \underline{d}_C f(x; v)$ 是上可加的，

\[
\forall v, w \in \mathbb{R}^n, \quad \underline{d}_C f(x; v + w) \ge \underline{d}_C f(x; v) + \underline{d}_C f(x; w), \tag{3.49}
\]

且 $v \mapsto \overline{d}_C f(x; v)$ 是下可加的，

\[
\forall v, w \in \mathbb{R}^n, \quad \overline{d}_C f(x; v + w) \le \overline{d}_C f(x; v) + \overline{d}_C f(x; w). \tag{3.50}
\]

证明。

- (i) 首先我们证明 (3.44) 中的最后一个不等式。由于 \( f \) 在 \( x \) 处是 Lipschitz 的，\(\overline{d}_C f(x; v)\) 和 \(\underline{d}_H f(x; v)\) 存在，且根据定理 3.5，$d_H f(x; 0)$ 存在并等于 0。因此，存在序列 $\{t_n\}, t_n > 0$ 和 $\{w_n\}, w_n \neq v$，使得 $t_n \searrow 0, w_n \to v$，并且

  \[
  \overline{d}_H f(x; v) = \limsup_{\substack{y \to x \\ y \neq x}} \frac{f(y + tv) - f(y)}{t} = \lim_{n \to \infty} \frac{f(x + t_n w_n) - f(x)}{t_n}.
  \]

  考虑微分商

  \[
  \frac{f(x + t_n w_n) - f(x)}{t_n} = \frac{f(x + t_n(w_n - v) + t_n v) - f(x + t_n(w_n - v))}{t_n} + \frac{f(x + t_n(w_n - v)) - f(x)}{t_n}.
  \]

  由于 $w_n - v \to 0$ 且 $y_n = x + t_n(w_n - v) \to x$，我们有

  \[
  \lim_{n \to \infty} \frac{f(x + t_n(w_n - v)) - f(x)}{t_n} = d_H f(x; 0) = 0
  \]
  \[
  \limsup_{n \to \infty} \frac{f(x + t_n(w_n - v) + t_n v) - f(x + t_n(w_n - v))}{t_n} \le \overline{d}_C f(x; v)
  \]
  \[
  \Rightarrow \overline{d}_H f(x; v) \le \overline{d}_C f(x; v).
  \]

  至于 (3.44) 中的第一个不等式，将上述结果应用于 $-f$，因为它也是 Lipschitz 的：

  \[
  \overline{d}_H(-f)(x; v) \le \overline{d}_C(-f)(x; v)
  \]
  \[
  \Rightarrow \underline{d}_C f(x; v) = -\overline{d}_C(-f)(x; v) \le -\overline{d}_H(-f)(x; v) = \underline{d}_H f(x; v).
  \]

- (ii) 由部分 (i) 得出。

- (iii) 仅需给出上概念的证明。确实，对于 $\alpha > 0$ 和 $v, w \in \mathbb{R}^n$，

  \[
  \underline{d}_H f(x; \alpha v) = -\overline{d}_H(-f)(x; \alpha v) = -\alpha \overline{d}_H(-f)(x; v) = \alpha \underline{d}_H f(x; v)
  \]

  \[
  |\overline{d}_H f(x; w) - \underline{d}_H f(x; v)| = |-\overline{d}_H(-f)(x; w) + \overline{d}_H(-f)(x; v)| \le c(x) \|w - v\|.
  \]

  对于 $\overline{d}_H f(x; \alpha v)$，考虑微分商

  \[
  q(t, w) = \frac{f(x + tw) - f(x)}{t}, \quad t > 0, w \in \mathbb{R}^n.
  \]

  对于 $\alpha > 0$，$q(t, \alpha w) = \alpha q(\alpha t, w)$ 且

  \[
  \limsup_{\substack{t \searrow 0 \\ w \to v}} q(t, \alpha w) = \alpha \limsup_{\substack{t \searrow 0 \\ w \to v}} q(\alpha t, w) = \alpha \limsup_{\substack{t \searrow 0 \\ w \to v}} q(t, w).
  \]

  给定 $w_1 \to v_1, w_1 \neq v_1$ 和 $w_2 \to v_2, w_2 \neq v_2$，

  \[
  q(t, w_2) = q(t, w_1) + \frac{f(x + tw_2) - f(x + tw_1)}{t} \le q(t, w_1) + c(x) \|w_2 - w_1\|.
  \]

  对于 $\varepsilon > 0, 0 < t < \varepsilon, \|w_1 - v_1\| < \varepsilon$ 和 $\|w_2 - v_2\| < \varepsilon$，我们有

  \[
  q(t, w_2) \le q(t, w_1) + c(x)(\|v_2 - v_1\| + 2\varepsilon)
  \]
  \[
  \sup_{0 < t < \varepsilon, 0 < \|w_2 - v_2\| < \varepsilon} q(t, w_2) \le \sup_{0 < t < \varepsilon, 0 < \|w_1 - v_1\| < \varepsilon} (q(t, w_1) + c(x)(\|v_2 - v_1\| + 2\varepsilon))
  \]
  \[
  \limsup_{\varepsilon \searrow 0} \sup_{0 < t < \varepsilon, 0 < \|w_2 - v_2\| < \varepsilon} q(t, w_2) \le \limsup_{\varepsilon \searrow 0} \sup_{0 < t < \varepsilon, 0 < \|w_1 - v_1\| < \varepsilon} q(t, w_1) + c(x)\|v_2 - v_1\|
  \]
  \[
  \overline{d}_H f(x; v_2) \le \overline{d}_H f(x; v_1) + c(x)\|v_2 - v_1\|.
  \]

  由于 $v_1$ 和 $v_2$ 的角色可以互换，

  \[
  |\overline{d}_H f(x; v_2) - \overline{d}_H f(x; v_1)| \le c(x)\|v_2 - v_1\|.
  \]

  对于 $\overline{d}_C f(x; \alpha v)$，考虑微分商

  \[
  q(t, v, y) = \frac{f(y + tv) - f(y)}{t}, \quad t > 0, y \in \mathbb{R}^n.
  \]

  对于 $\alpha > 0$，$q(t, \alpha v, y) = \alpha q(\alpha t, v, y)$ 且

  \[
  \limsup_{y \to x} \sup_{t \to 0} q(t, \alpha v, y) = \alpha \limsup_{y \to x} \sup_{t \to 0} q(\alpha t, v, y) = \alpha \limsup_{y \to x} \sup_{t \to 0} q(t, v, y).
  \]

  给定 $v_1, v_2 \in \mathbb{R}^n$，对于足够小的 $t > 0$ 和足够接近 $x$ 的 $y \neq x$，使得 $y + tv_1$ 和 $y + tv_2$ 属于 $V(x)$，

  \[
  q(t, v_2, y) = q(t, v_1, y) + \frac{f(y + tv_2) - f(y + tv_1)}{t} \le q(t, v_1, y) + c(x)\|v_2 - v_1\|.
  \]

  对于 $\varepsilon > 0, 0 < t < \varepsilon$ 和 $\|y - x\| < \varepsilon$，我们有

  \[
  q(t, v_2, y) \le q(t, v_1, y) + c(x)\|v_2 - v_1\|
  \]
  \[
  \sup_{0 < t < \varepsilon, 0 < \|y - x\| < \varepsilon} q(t, v_2, y) \le \sup_{0 < t < \varepsilon, 0 < \|y - x\| < \varepsilon} q(t, v_1, y) + c(x)\|v_2 - v_1\|
  \]
  \[
  \limsup_{\varepsilon \searrow 0} \sup_{0 < t < \varepsilon, 0 < \|y - x\| < \varepsilon} q(t, v_2, y) \le \limsup_{\varepsilon \searrow 0} \sup_{0 < t < \varepsilon, 0 < \|y - x\| < \varepsilon} q(t, v_1, y) + c(x)\|v_2 - v_1\|
  \]
  \[
  \overline{d}_C f(x; v_2) \le \overline{d}_C f(x; v_1) + c(x)\|v_2 - v_1\|.
  \]

  由于 $v_1$ 和 $v_2$ 的角色可以互换，

  \[
  |\overline{d}_C f(x; v_2) - \overline{d}_C f(x; v_1)| \le c(x)\|v_2 - v_1\|.
  \]

  最后，给定 $v_1, v_2 \in \mathbb{R}^n$，对于足够小的 $t > 0$ 和足够接近 $x$ 的 $y \neq x$，使得 $y + tv_1$、$y + tv_2$ 和 $y + t(v_1 + v_2)$ 属于 $V(x)$，

  \[
  q(t, v_1 + v_2, y) = q(t, v_2, y + tv_1) + q(t, v_1, y)
  \]
  \[
  \limsup_{y \to x} q(t, v_2 + v_1, y) \le \limsup_{y \to x} q(t, v_2, y + tv_1) + \limsup_{y \to x} q(t, v_1, y)
  \]
  \[
  = \limsup_{y \to x} q(t, v_2, y) + \limsup_{y \to x} q(t, v_1, y)
  \]
  \[
  \Rightarrow \overline{d}_C f(x; v_2 + v_1) \le \overline{d}_C f(x; v_2) + \overline{d}_C f(x; v_1).
  \]

对于范数 $f(x) = \|x\|$（它是凸且 Lipschitz 的），更一般地，对于半凸函数，$^{46}$ 恒等式 $d_H f(x;v) = \bar{d}_C f(x;v)$ 成立。对于具有该性质的函数，可使用良好的半微分微积分和链式法则，且映射 $v \mapsto d_H f(x;v)$ 是凸且一致 Lipschitz 的。但对于任意 Lipschitz 函数，这不一定成立。使用涉及上极限或下极限的上或下半微分会显著削弱与 Hadamard 半可微函数相关的良好半微分微积分。例如，基本函数运算采用以下形式：

\[
\bar{d}_C(f+g)(x;v) \le \bar{d}_C f(x;v) + \bar{d}_C g(x;v)
\]
\[
\bar{d}_C(f \vee g)(x;v) \le \bar{d}_C f(x;v) \vee \bar{d}_C g(x;v),
\]

其中 $(f \vee g)(x) = \max\{f(x), g(x)\}$。一般来说，上半可微函数的复合函数不满足经典链式法则，$^{47}$ 且仅可使用较弱的几何形式。$^{48}$

在实践中，半微分及其相关微积分的选择可能很重要。它应足够一般以有效处理手头的问题，但又不能过于一般，以尽可能保留经典微积分的诸多特征。关于此主题，阅读 Maurice Fréchet 关于 Paul Lévy 提出的微分概念的论述很有趣：

> ...最后，M. Paul Lévy 的定义不一定满足复合函数定理，更为一般，但正因如此，或许过于一般。...$^{49}$

### 3.6 连续性、Hadamard 半微分和 Fréchet 微分

在维度 $n=1$ 中，Fréchet 和 Gateaux 微分重合，并对应于定义 2.1(iii) 中的通常导数，且根据定理 2.1，此类函数是连续的。

示例 3.8 表明，在维度 $n \ge 2$ 中，Gateaux 可微函数不一定是连续的。因此，并非半微分的线性导致了函数的连续性。示例 3.7 考虑了一个连续函数，它是 *Hadamard 半可微的*，但不是 Gateaux 可微的（即，$d_H f(x)$ 关于 $v$ 不是线性的）。正是为了保持函数的连续性，才引入了更强的 Fréchet 微分概念。

根据定理 3.1，函数必须是 Hadamard 半可微的才能使其 Fréchet 可微并因此连续。结果表明，仅 $d_H f(x;0)$ 的存在就足以保证 $f$ 在 $x$ 处连续。





定理 3.7. 设 \( f : \mathbb{R}^n \to \mathbb{R} \). 若 \( d_H f(x;0) \) 在 \( x \) 处存在，则 \( f \) 在 \( x \) 处连续。此外，对于任意 \( \alpha \in (0, 1) \) 和任意 \( \epsilon > 0 \)，\(\exists \delta > 0 \) 使得 \(\forall y \in B_\delta(x)\)，\(\frac{|f(y) - f(x)|}{\|y - x\|^\alpha} < \epsilon\).

推论 1. 若 \( f : \mathbb{R}^n \to \mathbb{R} \) 在 \( x \) 处 Fréchet 可微，则 \( f \) 在 \( x \) 处连续。

证明. 若 \( d_H f(x;0) \) 存在，则 \( d_H f(x;0) = df(x;0) = 0 \). 对于所有满足 \( y \neq x \) 的 \( y \)，\(\frac{|f(y) - f(x)|}{\|y - x\|^\alpha} = \left| \frac{f\left( x + \|y - x\|^\alpha \frac{y - x}{\|y - x\|^\alpha} \right) - f(x)}{\|y - x\|^\alpha} - 0 \right|\).

由于 \( d_H f(x;0) = 0 \)，当 \( y \to x \) 时，\( t = \|y - x\|^\alpha \to 0 \) 且 \( w = \frac{y - x}{\|y - x\|^\alpha} = \|y - x\|^{1-\alpha} \frac{y - x}{\|y - x\|} \to 0 \)（当 \( y \to x \) 时）\(\Rightarrow \lim_{y \to x} \frac{f\left( x + \|y - x\|^\alpha \frac{y - x}{\|y - x\|^\alpha} \right) - f(x)}{\|y - x\|^\alpha} - d_H f(x;0) = 0 \).

因此，对于所有 \( \epsilon > 0 \)，存在 \( \delta > 0 \) 使得 \(\forall y \in B_\delta(x)\)，\(\frac{|f(y) - f(x)|}{\|y - x\|^\alpha} = \left| \frac{f\left( x + \|y - x\|^\alpha \frac{y - x}{\|y - x\|^\alpha} \right) - f(x)}{\|y - x\|^\alpha} - 0 \right| < \epsilon \).

特别地，这得出了 \( f \) 在 \( x \) 处的连续性。

将定理 3.7 与定理 3.5 进行比较很有趣，定理 3.5 说如果 \( f \) 在 \( x \) 处利普希茨\(^{30}\)，则 \( d_H f(x;0) \) 存在。

### 3.7 多元函数的均值定理

定理 3.8. 设 \( f : \mathbb{R}^n \to \mathbb{R} \)，\( x \in \mathbb{R}^n \)，且 \( v \in \mathbb{R}^n \). 若函数 \( t \mapsto g(t) \stackrel{\text{def}}{=} f(x+tv) \) 在 \( [0, 1] \) 上连续且在 \( ]0, 1[ \) 上可微，则 \(\exists \alpha \in ]0, 1[\) 使得 \( f(x+v) = f(x) + df(x + \alpha v; v) \).

证明. 只需注意到对于 \( t \in ]0, 1[ \)，\( g'(t) = df(x + tv; v) \).

确实，根据 \( g'(t) \) 在点 \( 0 = t < 1 \) 处的定义：对于足够小的 \( |s| \)，\(\frac{g(t+s) - g(t)}{s} = \frac{f(x + (t+s)v) - f(x + tv)}{s} = \frac{f((x + tv) + sv) - f(x + tv)}{s} \to df(x + tv; v)\) 当 \( s \to 0 \).

为完成证明，只需对 \( g(t) = f(x+tv) \) 应用均值定理（定理 2.4）：存在 \( \alpha \in ]0, 1[\) 使得 \( g(1) = g(0) + g'(\alpha) \).

\(^{30}\)这对应于 \( \alpha = 1 \).

以下推论（推论 1 和 2）及备注 3.7 摘自 W. RUDIN [1].

### 推论 1. 若 $f$ 在凸开集 $U \subset \mathbb{R}^n$ 上 Gateaux 可微，且

\(\exists c \ge 0 \text{ 使得 } \forall x \in U, \quad \|\nabla f(x)\| \le c,\) (3.52)

则 $f$ 在 $U$ 上是利普希茨的，

\(|f(y) - f(x)| \le c\|y - x\|, \quad \forall x, y \in U,\) (3.53)

且 $f$ 在 $U$ 上 Fréchet 可微。

证明. 根据均值定理（定理 2.4），取 $v = y - x$，存在 $\alpha = \alpha(y) \in ]0, 1[$ 使得

\(f(y) - f(x) = df(x + \alpha(y - x); y - x) = \nabla f(x + \alpha(y - x)) \cdot (y - x).\)

由柯西不等式，

\(|f(y) - f(x)| \le \|\nabla f(x + \alpha(y - x))\| \|y - x\| \le c\|y - x\|.\)

由于 $f$ 是 Gateaux 可微且利普希茨的，则根据定理 3.5 它是 Hadamard 半可微，且根据定理 3.1 它是 Fréchet 可微。

### 推论 2. 设 $f : \mathbb{R}^n \to \mathbb{R}$ 在 $\mathbb{R}^n$ 的连通开非空子集 $U$ 上 Gateaux 可微。若

\(\forall x \in U, \quad \nabla f(x) = 0,\) (3.54)

则 $f(x)$ 在 $U$ 上为常数。

证明. 由于 $U \neq \varnothing$，选取一点 $x_0 \in U$ 并定义 $U_1 = \{x \in U : f(x) = f(x_0)\}$. 按定义，$U_1 \neq \varnothing$. 令 $x \in U_1$. 由于 $U$ 是开集，存在 $r > 0$ 使得 $B_r(x) \subset U$. 对开凸集 $B_r(x)$ 取 $c = 0$ 应用推论 1，得到

\(\forall y \in B_r(x), \quad f(y) = f(x) = f(x_0).\)

故 $B_r(x) \subset U_1$. 这表明 $U_1$ 是 $\mathbb{R}^n$ 的一个开子集. 考虑关于 $U$ 的补集

\(U \backslash U_1 \stackrel{\text{def}}{=} \{x \in U : f(x) \neq f(x_0)\}.\)

对于每一点 $x_1 \in U \backslash U_1$，存在 $r > 0$ 使得 $B_r(x_1) \subset U$，且按同样的论证，对所有 $x \in B_r(x_1)$ 有 $f(x) = f(x_1) \neq f(x_0)$. 故 $B_r(x_1) \subset U \backslash U_1$ 且 $U \backslash U_1$ 是开集.

若 $U \backslash U_1 \neq \varnothing$，则 $U$ 是两个不相交开集 $U_1$ 和 $U \backslash U_1$ 的并集. 但这不可能，因为 $U$ 是连通的. 因此，$U \backslash U_1 = \varnothing$ 且 $U = U_1$.

### 备注 3.7.

H. WHITNEY [1] 给出了一个凸集 $U \subset \mathbb{R}^2$ 和一个可微函数 $f$ 的例子，使得对所有 $(x, y) \in U$ 有 $\nabla f(x, y) = 0$，但 $f(x, y)$ 在 $U$ 上不是常数。该集没有内点。

推论 1 似乎与例子 3.8 相矛盾，该例子中函数 \(f(x, y)\) 在点 \((0, 0)\) 处 Gateaux 可微，但在该点不连续。确实，函数 \(f(x, y)\) 不仅在 \((0, 0)\) 处 Gateaux 可微，而且在 \(\mathbb{R}^2\) 的每一点都 Gateaux 可微。然而，函数及其梯度在 \((0, 0)\) 周围的任何开球 \(B_\delta(0, 0)\)，\(\delta > 0\) 内都不是有界的。很容易验证，对于 \((x, y) \neq (0, 0)\)，

\(\frac{\partial f}{\partial y} = - \frac{2x^6(y-x^2)}{[(y-x^2)^2+x^8]^2}, \quad \frac{\partial f}{\partial x} = 2x^5 \frac{(y-x^2)(3y-x^2)-x^8}{[(y-x^2)^2+x^8]^2}.\)

取 \(y = x^2, x \neq 0\)，

\(\frac{\partial f}{\partial y}(x, x^2) = 0, \quad \frac{\partial f}{\partial x}(x, x^2) = - \frac{2}{x^3}\)

且当 \(x\) 趋近于 \(0\) 时，\(\nabla f(x, x^2)\) 不是有界的。

### 3.8 \(C^0\) 类和 \(C^1\) 类函数

当 \(f\) 在 \(x\) 处 Gateaux（resp. Fréchet）可微时，我们已经看到梯度可以用 \(f\) 在 \(x\) 处的偏导数表示。一般来说，逆命题不成立，因为所有方向上的方向导数存在不足以得到 Gateaux（和 Fréchet）可微性。然而，当对偏导数施加适当的连续性条件时，函数变为 Fréchet 可微，且梯度完全由偏导数确定。证明的主要结构借鉴自 W. RUDIN [1].

**定义 3.12.** 设 \(f : \mathbb{R}^n \to \mathbb{R}\)，\(U \subset \mathbb{R}^n\) 为开集，且 \(\{e_i\}_{i=1}^n\) 为 \(\mathbb{R}^n\) 的标准正交基。

- (i) 若 \(f\) 在 \(U\) 上连续，则称 \(f\) 在 \(U\) 上为 \(C^0\) 类。

- (ii) 若偏导数 \(\partial_i f(x)\)，\(1 \le i \le n\)，存在且在 \(U\) 上连续，则称 \(f\) 在 \(U\) 上为 \(C^{(1)}\) 类。

上述定义推广到向量值函数。

**定理 3.9.** 设 \(f : \mathbb{R}^n \to \mathbb{R}\) 且 \(\{e_i\}_{i=1}^n\) 为 \(\mathbb{R}^n\) 的标准正交基。

- (i) 若 \(f\) 在 \(x\) 的一个邻域上有偏导数 \(\partial_i f\)，\(i = 1, ..., n\)，且在 \(x\) 处连续，则 \(f\) 在 \(x\) 处 Fréchet 可微（因而也连续）且
  \(\forall v \in \mathbb{R}^n, \quad L(x)v = \sum_{i=1}^n df(x; e_i) v_i, \quad \nabla f(x) = \sum_{i=1}^n df(x; e_i) e_i.\)

- (ii) 若 \(f\) 在 \(\mathbb{R}^n\) 的开子集 \(U\) 上有偏导数 \(\partial_i f\)，\(i = 1, ..., n\)，且在 \(U\) 上连续，则 \(f\) 在 \(U\) 上 Fréchet 可微（因而也在 \(U\) 上连续）且对所有 \(y \in U\)，
  \(\forall v \in \mathbb{R}^n, \quad L(y)v = \sum_{i=1}^n \partial_i f(y) e_i \cdot v, \quad \nabla f(y) = \sum_{i=1}^n \partial_i f(y) e_i.\)

且映射
\[
y \mapsto \nabla f(y) : U \to \mathbb{R}^n \text{ 且 } (y, w) \mapsto df(y; w) : U \times \mathbb{R}^n \to \mathbb{R} \quad (3.55)
\]
是连续的。

### 推论 1. 若 $f$ 在开集 $U$ 上为 \(C^{(1)}\) 类，则 $f$ 在 $U$ 上 Fréchet 可微，因而也在 $U$ 上为 \(C^{(0)}\) 类。此外，\(\nabla f\) 在 $U$ 上为 \(C^{(0)}\) 类。

**定理 3.9 的证明.** (i) 只需证明 $f$ 在 $x$ 处 Fréchet 可微。连续性由定理 3.7 得出，其他性质来自 Gateaux 和 Fréchet 微分定义之后的评论。为证明 $f$ Fréchet 可微，我们证明 $f$ 是 Hadamard 半可微且 $d_H f(x; v)$ 关于 $v$ 线性，并应用定理 3.1。

$\mathbb{R}^n$ 的任意元素 $v = (v_1, ..., v_n)$ 可写为

\[
v = \sum_{i=1}^n v_i e_i.
\]

对于 $x$ 邻域 $V(x)$ 中的每个 $y$，定义线性映射

\[
v \mapsto L(y)v \stackrel{\text{def}}{=} \sum_{i=1}^n \partial_i f(y) v_i : \mathbb{R}^n \to \mathbb{R}.
\]

固定 $v \in \mathbb{R}^n$ 并考虑数列 $w_k \to v$ 和 $t_k \searrow 0$. 存在 $N$ 使得

\[
\forall k > N, \quad x + t_k w_k \in V(x).
\]

定义以下点：

\[
x_k^0 \stackrel{\text{def}}{=} x, \quad x_k^i \stackrel{\text{def}}{=} x_k^{i-1} + t_k(w_k)_i e_i, \quad 1 \le i \le n.
\]

我们想证明差商减去 $L(x)v$，

\[
q_k \stackrel{\text{def}}{=} \frac{f(x + t_k w_k) - f(x)}{t_k} - L(x)v,
\]

当 $k$ 趋于无穷大时趋于 0。该差可改写为

\[
q_k = \sum_{i=1}^n \frac{f(x_k^i) - f(x_k^{i-1})}{t_k} - \partial_i f(x) v_i.
\]

由于 $f$ 在 $V(x)$ 的每一点沿方向 $e_i$ 可微，函数 $g_i(\alpha) = f(x^{i-1} + \alpha t_k(w_k)_i e_i)$ 在 $[0, 1]$ 上连续且在 \(]0, 1[\) 上可微。根据均值定理（定理 3.8），

\[
\exists \alpha_k^i \in ]0, 1[, \quad f(x_k^i) - f(x_k^{i-1}) = df(x_k^{i-1} + \alpha_k^i t_k(w_k)_i e_i; t_k(w_k)_i e_i) = t_k(w_k)_i \partial_i f(x_k^{i-1} + \alpha_k^i t_k(w_k)_i e_i)
\]



由齐次性，最后

$$
\frac{f(x_k^i) - f(x_k^{i-1})}{t_k} = (w_k - v)_i \partial_i f(x_k^{i-1} + a_k^i t_k(w_k)e_i) + v_i \partial_i f(x_k^{i-1} + a_k^i t_k(w_k)e_i)
\frac{f(x_k^i) - f(x_k^{i-1})}{t_k} - \partial_i f(x) v_i = (w_k - v)_i \partial_i f(x_k^{i-1} + a_k^i t_k(w_k)e_i)
+ v_i \left[ \partial_i f(x_k^{i-1} + a_k^i t_k(w_k)e_i) - \partial_i f(x) \right].
$$

但是，按构造，对所有 i，

$$
\|x_k^{i-1} + a_k^i t_k(w_k)e_i - x\| = \left\| \sum_{j=1}^{i-1} (x_k^j - x_k^{j-1}) + a_k^i t_k(w_k)e_i \right\|
= \left\| \sum_{j=1}^{i-1} t_k(w_k)_j e_j + a_k^i t_k(w_k)_i e_i \right\| = t_k \left\{ \sum_{j=1}^{i-1} |(w_k)_j|^2 + |a_k^i(w_k)_i|^2 \right\}^{1/2}
\le t_k \left\{ \sum_{j=1}^i |(w_k)_j|^2 \right\}^{1/2} \le t_k \left\{ \sum_{j=1}^n |(w_k)_j|^2 \right\}^{1/2} = t_k \|w_k\|
$$

当 \(w_k \to v\) 且 \(t_k \searrow 0\) 时，上式趋于零；又因为 \(\partial_i f(y)\) 在 \(x\) 处连续，\(\partial_i f(x_k^{i-1} + a_k^i t_k(w_k)e_i) \to \partial_i f(x)\)，且 \(q_k\) 随 \(k\) 趋于无穷大而趋于零。我们已证明，对所有 \(v \in \mathbb{R}^n\)，\(df(y; v) = L(x; v)\)，根据 \(L(x)\) 的定义，它关于 \(v\) 是线性的。这证明了 \(f\) 在 \(x\) 处是 Fréchet 可微的。

(ii) 对 U 的结果可从部分 (i) 在 x 处的结果得出。还需证明映射 (3.55) 的连续性。由于梯度 \(\nabla f(y)\) 的表达式为

$$
\nabla f(y) = \sum_{i=1}^n df(y; e_i)e_i.
$$

它在 U 上连续，因为它是 n 个在 U 上连续的函数之和（基于对偏导数 \(\partial_i f(y) = df(y; e_i)\) 的假设）。由于 f 在 U 上是 Fréchet 可微的，对 U 中的所有 y，

$$
\forall w \in \mathbb{R}^n, \quad df(y; w) = \nabla f(y) \cdot w = L(y)w.
$$

给定 \(U \times \mathbb{R}^n\) 中任意一对 (x, v) 和另一对 (y, w)，估计差值

$$
df(y; w) - df(x; v) = df(y; w) - df(x; w) + df(x; w) - df(x; v)
\Rightarrow |df(y; w) - df(x; v)| \le \|\nabla f(y) - \nabla f(x)\| \cdot \|w\| + \|\nabla f(x)\| \|w - v\|.
$$

由于 x 固定，存在常数 c > 0，使得 \(\|\nabla f(x)\| \le c\)，且对所有 \(\varepsilon > 0\) 以及所有满足 \(\|w - v\| \le \varepsilon/(2c)\) 的 w，有

$$
\|\nabla f(x)\| \|w - v\| \le \varepsilon/2 \text{ and } \|w\| \le \|v\| + \varepsilon/(2c).
$$

现在，由于 U 上 n 个偏导数的连续性，存在 \(\delta(x) > 0\)，使得
$$
\|y - x\| < \delta(x) \Rightarrow \left\{ \sum_{j=1}^n [\partial_j f(y) - \partial_j f(x)]^2 \right\}^{1/2} \le \frac{\epsilon}{2(\|v\| + \epsilon/(2c))} \Rightarrow \|Jf(y) - \nabla f(x)\| \|w\| \le \epsilon/2.
$$

最后，对所有 \(\epsilon > 0\)，存在 \(\delta' = \min\{\delta(x), \epsilon/(2c)\}\)，使得
$$
\|y - x\| < \delta' \text{ and } \|w - v\| \le \delta' \Rightarrow |df(y; w) - df(x; v)| \le \epsilon
$$

因此，当 \((y, w)\) 趋向于 \((x, v)\) 时，具有连续性。

如果 f 和 g 是同一开集 U 上的 \(C^{(1)}\) 类函数，则和 \((f+g)(x) = f(x) + g(x)\) 在 U 上也是 \(C^{(1)}\) 类。同样，积 \((fg)(x) = f(x)g(x)\) 利用性质
$$
\partial_i(fg) = (\partial_i f)g + f(\partial_i g), \quad 1 \le i \le n.
$$

两个 \(C^{(1)}\) 类函数的复合也是 \(C^{(1)}\) 类。确实，如果 \(f = \psi \circ g\)，其中 \(g: U \to \mathbb{R} (U \subset \mathbb{R}^n)\) 且 \(\psi: \mathbb{R} \to \mathbb{R}\)，则
$$
\partial_i f = (\psi' \circ g)\partial_i g, \quad \text{on } \psi' = \frac{d\psi}{dx}.
$$

### 3.9 $C^{(p)}$ 类函数与黑塞矩阵

二阶及高阶半微分按与一阶相同的方式定义。

### 定义 3.13.

设 \(f: \mathbb{R}^n \to \mathbb{R}\)，\(x \in \mathbb{R}^n\)，且 \(v\) 和 \(w\) 是 \(\mathbb{R}^n\) 中的两个方向。假设在 x 的一个邻域 \(V(x)\) 上对所有 y，\(df(y; v)\) 存在。如果极限
$$
\lim_{t \searrow 0} \frac{df(x + tw; v) - df(x; v)}{t}
$$
存在。该极限记作 \(d^2 f(x; v; w)\)。

一般来说，方向 $(v, w)$ 的顺序很重要。

### 定理 3.10.

如果 \(f: \mathbb{R}^n \to \mathbb{R}\) 在 x 的一个邻域 \(V(x)\) 上是 Gateaux 可微的，且 \(\nabla f(y)\) 在 x 处是 Gateaux 可微的，则映射
$$
(v, w) \mapsto d^2 f(x; v; w): \mathbb{R}^n \times \mathbb{R}^n \to \mathbb{R} \quad (3.56)
$$
是双线性的；即，

$$
\forall v \in \mathbb{R}^n, w \mapsto d^2 f(x; v; w): \mathbb{R}^n \to \mathbb{R} \text{ is linear;} \quad (3.57)
$$

$$
\forall w \in \mathbb{R}^n, v \mapsto d^2 f(x; v; w): \mathbb{R}^n \to \mathbb{R} \text{ is linear:} \quad (3.58)
$$

而且，存在唯一的线性映射
$$
Hf(x): \mathbb{R}^n \to \mathbb{R}^n \text{ such that } \forall v, w \in \mathbb{R}^n, d^2 f(x; v; w) = Hf(x)w \cdot v. \quad (3.59)
$$

任何方向对 \(v = (v_1, \dots, v_n)\) 和 \(w = (w_1, \dots, w_n)\) 可表示为
$$
v = \sum_{i=1}^n v_i e_i, \quad w = \sum_{i=1}^n w_i e_i,
$$
基于标准正交基 \(\{e_i\}_{i=1}^n\)。在定理 3.10 的假设下，映射 \((v, w) \mapsto d^2 f(x; v, w) : \mathbb{R}^n \times \mathbb{R}^n \to \mathbb{R}\) 是双线性的。因此，
$$
d^2 f(x; v; w) = d^2 f \left( x ; \sum_{i=1}^n v_i e_i ; \sum_{j=1}^n w_j e_j \right) = \sum_{i=1}^n \sum_{j=1}^n d^2 f(x; e_i; e_j) v_i w_j.
$$

元素 \(d^2 f(x; e_i; e_j)\) 是与线性映射 \(Hf(x) : \mathbb{R}^n \to \mathbb{R}^n\) 相关联的矩阵的元素。鉴于该定理及上述说明，我们现在引入以下定义。

### 定义 3.14.

假设定理 3.10 的条件成立。

- (i) f 在 x 处的 *黑塞*31 是线性映射 \(Hf(x) : \mathbb{R}^n \to \mathbb{R}^n\)，由 (3.59) 定义。

- (ii) f 在 x 处的 *黑塞矩阵* 是 \(n \times n\) 矩阵，其元素为
$$
Hf(x)_{ij} \stackrel{\text{def}}{=} d^2 f(x; e_i; e_j)
$$
相对于 \(\mathbb{R}^n\) 的标准正交基 \(\{e_i\}_{i=1}^n\)。

相同的记号 \(Hf(x)\) 将用于该映射及其关联矩阵。

### 定理 3.10 的证明

根据假设，对所有 \(y \in V(x)\)，f 在 y 处是 Gateaux 可微的，且
$$
df(y; v) = \nabla f(y) \cdot v
$$
并且，由于 \(\nabla f\) 在 x 处是 Gateaux 可微的，
$$
d\nabla f(x; v) = D(\nabla f)(x) v,
$$
其中 \(D(\nabla f)(x) : \mathbb{R}^n \to \mathbb{R}^n\) 是与向量函数 \(y \mapsto \nabla f(y)\) 相关联的 Jacobian（线性）映射。

对 \(\mathbb{R}^n\) 中的 v 和 w 以及 t > 0，考虑商
$$
\frac{d f(x + tw; v) - d f(x; v)}{t} = \frac{\nabla f(x + tw) - \nabla f(x)}{t} \cdot v,
$$
当 \(t \to 0\) 时，
$$
\frac{\nabla f(x + tw) - \nabla f(x)}{t} \to D(\nabla f)(x) w
$$
$$
\frac{d f(x + tw; v) - d f(x; v)}{t} = \frac{\nabla f(x + tw) - \nabla f(x)}{t} \cdot v \to D(\nabla f)(x) w \cdot v
$$
$$
\Rightarrow d^2 f(x; v; w) = D(\nabla f)(x) w \cdot v.
$$

因此，我们得到双线性性，且线性映射 \(Hf(x)\) 与线性映射 \(D(\nabla f)(x)\) 重合。

我们强调，黑塞矩阵的定义与向量函数 \(F : \mathbb{R}^n \to \mathbb{R}^n\) 的 Jacobian 矩阵 \(DF\) 的定义是兼容的。确实，
$$
DF(x)_{ij} \stackrel{\text{def}}{=} \frac{\partial F_i}{\partial x_j}(x),
$$
其中 \(F_i\) 是函数 F 的第 i 个分量。取 \(F = \nabla f\)，我们得到
$$
D(\nabla f(x))_{ij} = \frac{\partial}{\partial x_j} \left( \frac{\partial f(x)}{\partial x_i} \right) = d^2 f(x; e_i; e_j) = Hf(x)_{ij}.
$$

我们将使用记号 \(\partial_i^2 f(x)\)。

高阶偏导数按与二阶导数相同的方式定义。
$$
\frac{\partial^m f(x)}{\partial x_{i_m} \dots \partial x_{i_1}} = d^m f(x; e_{i_1}; \dots ; e_{i_m}). \quad (3.60)
$$

我们将使用记号 \(\partial_{i_m \dots i_1}^m f(x)\)。

### 定义 3.15.

设 \(f : \mathbb{R}^n \to \mathbb{R}\) 且 U 是 \(\mathbb{R}^n\) 的一个开子集。如果 f 的所有 p 阶偏导数存在且在 U 上连续，则称函数 f 在 U 上是 \(C^{(p)}\) 类。

根据前面的结果（参见定理 3.9 的推论 1），很容易看出，U 上的 \(C^{(p)}\) 类函数在 U 上也是 \(C^{(p-1)}\) 类，以此类推。

二阶微分将对刻画可微函数的凸性及其极小化点具有重要意义。一般来说，黑塞矩阵不是对称的，但对于 \(C^{(2)}\) 类函数，它是对称的。

### 定理 3.11.

设 \(f : \mathbb{R}^n \to \mathbb{R}\)。设 \(V(x)\) 是 x 的一个邻域，使得
$$
\forall y \in V(x), \forall v \in \mathbb{R}^n, \quad d^2 f(y; v) \text{ exists} \quad (3.61)
$$
$$
\forall y \in V(x), \forall v, w \in \mathbb{R}^n, \quad d^2 f(y; v; w) \text{ exists.} \quad (3.62)
$$
如果对所有 \(v\) 和 \(w\) 在 \(\mathbb{R}^n\) 中的映射
$$
y \mapsto d^2 f(y; v; w) : V(x) \to \mathbb{R} \text{ is continuous at } x, \quad (3.63)
$$
则
$$
\forall v, w \in \mathbb{R}^n, \quad d^2 f(x; v; w) = d^2 f(x; w; v). \quad (3.64)
$$

### 推论 1.

设 \(\{e_i\}_{i=1}^n\) 是 \(\mathbb{R}^n\) 的标准正交基。\(f : \mathbb{R}^n \to \mathbb{R}\)，且 U 是 \(\mathbb{R}^n\) 的一个开子集。假设 f 在 U 上有偏导数 \(\partial_i f\)，且每个 \(\partial_i f\) 在 U 上也有偏导数 \(\partial_j(\partial_i f)\)。如果对每一对 i 和 j，映射
$$
y \mapsto \partial_j(\partial_i f(y)) : U \to \mathbb{R} \text{ is continuous,} \quad (3.65)
$$



那么 $f$ 在 $U$ 上属于 $C^{(2)}$ 类，

\(\forall y \in U, \forall v, w \in \mathbb{R}^n, d^2 f(y; v; w) = d^2 f(y; w; v), \quad \partial_j(\partial_i f(y)) = \partial_i(\partial_j f(y)), \quad (3.66)\)

且 Hessian 矩阵 $Hf(y)$ 是对称的。

定理 3.11 的证明。定义

\(C_{s,t} \stackrel{\text{def}}{=} f(x+sv+tw) - f(x+sv) - f(x+tw) + f(x).\)

我们给出 $C_{s,t}$ 的两种不同表达式。对于足够小的 $s>0$ 和 $t>0$，$x, x+sv, x+sv+tw$ 均在 $U$ 中。我们有

\(C_{s,t} = g(x+tw) - g(x), \quad \text{where} \quad g(z) \stackrel{\text{def}}{=} f(z+sv) - f(z).\)

根据泰勒定理（定理 2.6），利用一阶展开，存在 $\alpha_1 \in ]0, 1[$ 使得

\(C_{s,t} = dg(x + \alpha_1 tw; tw).\)

根据 $g$ 的定义，该恒等式可以改写为关于 $df$ 的函数：

\(C_{s,t} = df(x + \alpha_1 tw + sv; tw) - df(x + \alpha_1 tw; tw).\)

再次应用泰勒定理（定理 2.6）得到一个 $\alpha_2 \in ]0, 1[$：

\(C_{s,t} = d^2 f(x + \alpha_1 tw + \alpha_2 sv; tw, sv) = st \, d^2 f(x + \alpha_1 tw + \alpha_2 sv; w, v)\)

利用正齐次性。以类似方式，交换 $s$ 和 $t$ 的角色，我们得到

\(\exists \alpha_3, \alpha_4 \in ]0, 1[, \quad C_{s,t} = st \, d^2 f(x + \alpha_3 tw + \alpha_4 sv; v; w).\)

因此，

\(d^2 f(x + \alpha_1 tw + \alpha_2 sv; w, v) = d^2 f(x + \alpha_3 tw + \alpha_4 sv; v, w).\)

当 $s \to 0$ 且 $t \to 0$ 时，根据 $d^2 f$ 的连续性，我们得到 $d^2 f(x; w; v) = d^2 f(x; v; w).$

### 4 凸函数与半凸函数

回顾第 2 章第 7.1 和 7.4 定义：$\mathbb{R}^n$ 的凸子集 $U$ 以及在凸集 $U$ 上的凸函数和严格凸函数 $f : \mathbb{R}^n \to \overline{\mathbb{R}}$。

### 4.1 方向可微凸函数

**定理 4.1.** 设 $U \subset \mathbb{R}^n$ 是 $\mathbb{R}^n$ 的凸开子集，$f : \mathbb{R}^n \to \overline{\mathbb{R}}$ 在 $U$ 上方向可微$^{52}$。

$^{52}$ 按照定义 3.1(iii) 的意义，即对于所有 $v \in \mathbb{R}^n$，微分商的极限

\(\lim_{t \to 0} \frac{f(x+tv) - f(x)}{t}\)

当 $t \to 0$ 时存在。该条件等价于：对于所有 $v \in \mathbb{R}^n$，$df(x; v)$ 存在且 $df(x; -v) = -df(x; v)$。

- (i) $f$ 在 $U$ 上凸当且仅当

\(\forall x, y \in U, \quad f(y) \ge f(x) + df(x; y-x). \quad (4.1)\)

- (ii) 此外，若 $f$ 在 $U$ 上加托可微，则 $f$ 在 $U$ 上凸当且仅当

\(\forall x, y \in U, \quad f(y) \ge f(x) + \nabla f(x) \cdot (y-x). \quad (4.2)\)

证明。(i) ($\Rightarrow$) 对于所有 $\lambda \in ]0, 1[$，

\( f(\lambda y + (1-\lambda)x) \le \lambda f(y) + (1-\lambda)f(x) \)
\(\Rightarrow f(x + \lambda(y-x)) - f(x) \le \lambda(f(y) - f(x))$.

两边除以 $\lambda > 0$ 并令 $\lambda \to 0$，我们得到

\( df(x; y-x) \le f(y) - f(x) \).

($\Leftarrow$) 反之，对 $\lambda \in ]0, 1[$ 和 $x, y \in U$ 两次应用条件 (4.1)：

\( f(x) \ge f(x + \lambda(y-x)) + df(x + \lambda(y-x); -\lambda(y-x)) \)
\( f(y) \ge f(x + \lambda(y-x)) + df(x + \lambda(y-x); (1-\lambda)(y-x)) \).

将第一个不等式乘以 $1-\lambda$，第二个乘以 $\lambda$。相加它们。由于 $U$ 是凸集，$x + \lambda(y-x) \in U$，且根据齐次性，$df(x + \lambda(y-x); -(y-x)) = -df(x + \lambda(y-x); y-x)$。这得出

\( (1-\lambda)f(x) + \lambda f(y) \ge f(x + \lambda(y-x)) \)

以及 $f$ 在 $U$ 上的凸性。

(ii) 由于 $f$ 是加托可微的，其梯度存在且 $df(x; v) = \nabla f(x) \cdot v$。将其代入部分 (i) 的表达式中。

**定理 4.2.** 设 $U \subset \mathbb{R}^n$ 是 $\mathbb{R}^n$ 的凸开子集，$f : \mathbb{R}^n \to \mathbb{R}$ 在 $U$ 上方向可微。

- (i) $f$ 在 $U$ 上严格凸当且仅当

\(\forall x, y \in U, \quad x \neq y, \quad f(y) > f(x) + df(x; y-x). \quad (4.3)\)

- (ii) 此外，若 $f$ 在 $U$ 上加托可微，则 $f$ 在 $U$ 上严格凸当且仅当

\(\forall x, y \in U, \quad x \neq y, \quad f(y) > f(x) + \nabla f(x) \cdot (y-x). \quad (4.4)\)

证明。(i) 若 $f$ 在 $U$ 上严格凸，则由定理 4.1 得到 (4.1)。因此，对于 $U$ 中所有满足 $x \neq y$ 且 $t \in ]0, 1[$ 的 $x$ 和 $y$，

\( df(x; t(y-x)) \le f(x + t(y-x)) - f(x). \)

根据正齐次性，$tdf(x; y-x) = df(x; t(y-x))$。由于 $f$ 是严格凸的，$f(x + t(y-x)) - f(x) = f((1-t)x + ty) - f(x) < (1-t)f(x) + tf(y) - f(x) = t[f(y) - f(x)] \Rightarrow tdf(x; (y-x)) < t[f(y) - f(x)]$。

两边同时除以 $t$，我们得到 (4.3)。逆命题的证明与定理 4.1 相同，但需令 $\lambda \in ]0, 1[$ 且 $x \neq y$。

(ii) 由于 $f$ 是加托可微的，其梯度存在且 $df(x; v) = \nabla f(x) \cdot v$。代入部分 (i)。

对于下一个定理，回顾第 2 章的定义 5.3。

**定义 4.1.** 一个对称矩阵 $A$ 称为 *正定*（分别，*半正定*）如果 $\forall x \in \mathbb{R}^n, x \neq 0, (Ax) \cdot x > 0$（分别，$\forall x \in \mathbb{R}^n, (Ax) \cdot x \ge 0$）。

该性质将记作 $A > 0$（分别，$A \ge 0$）。

**定理 4.3.** 设 $U \subset \mathbb{R}^n$ 为开凸集，$f : \mathbb{R}^n \to \mathbb{R}$ 在 $U$ 上属于 $C^{(2)}$ 类。

- (i) $f$ 在 $U$ 上凸当且仅当对所有 $y \in U$ 有 $Hf(y) \ge 0$。
- (ii) 若存在 $x \in U$ 使得 $Hf(x) > 0$，则存在 $x$ 的一个凸邻域 $V(x)$，使得 $f$ 在 $V(x)$ 上严格凸。

**注 4.1.** 定理 4.3 部分 (ii) 的逆命题不成立。确实，考虑定义在 $\mathbb{R}$ 上的函数 $f(x) = x^4$。其二阶导数由 $f^{(2)}(x) = 12x^2$ 给出。在 $x = 0$ 处，$f$ 为零，即使 $f$ 在 $x = 0$ 的任何邻域上都是严格凸的。

定理 4.3 的证明。我们再次使用泰勒定理（定理 2.6）应用于函数 $g(t) = f(x + t(y-x))$。对于 $U$ 上的所有 $x, y$，存在 $\alpha \in ]0, 1[$ 使得 $f(y) = f(x) + \nabla f(x) \cdot (y-x) + \frac{1}{2} Hf(x + \alpha(y-x))(y-x) \cdot (y-x)$。

- (i) 若 $f$ 在 $U$ 上凸，由定理 4.1，$0 \le f(y) - f(x) - \nabla f(x) \cdot (y-x) = \frac{1}{2} Hf(x + \alpha(y-x))(y-x) \cdot (y-x)$。

但是，由于 $U$ 是开集，存在 $r > 0$ 使得 $B_r(x) \subset U$。因此，$Hf(x + rb)b \cdot b \ge 0, \forall b \in B_1(0)$。

由于 $f$ 属于 $C^{(2)}$ 类且 $\|rb\| < r$，当 $r \to 0$ 时，$Hf(x)b \cdot b \ge 0, \forall b \in B_1(0) \Rightarrow \forall v \in \mathbb{R}^n, Hf(x)v \cdot v \ge 0$ 且对所有 $x \in U$ 有 \( Hf(x) \ge 0 \)。反之，对于所有 $x, y \in U$，存在 \(\alpha \in ]0, 1[\) 使得
\( f(y) - f(x) - \nabla f(x) \cdot (y - x) = \frac{1}{2} Hf(x + \alpha(y - x))(y - x) \cdot (y - x) \ge 0 \)
因为 \( x + \alpha(y - x) \in U \) 且根据假设 \( Hf(x + \alpha(y - x)) \ge 0 \)。根据定理 4.1，函数 \( f \) 于是凸。

- (ii) 若对某些 $x \in U$ 有 $Hf(x) > 0$，则根据连续性，存在 $r > 0$ 使得
\( \overline{B_r(x)} \subset U \) 且 \(\forall y \in B_r(x), Hf(y) > 0\)。

现在在 \( B_r(x) \) 中使用泰勒定理（定理 2.6）。那么，对于所有 \( y, z \in B_r(x) \)，\( y \neq z \)，存在 \(\alpha \in ]0, 1[\) 使得
\( f(y) - f(z) - \nabla f(z) \cdot (y - z) = \frac{1}{2} Hf(z + \alpha(y - z))(y - z) \cdot (y - z) > 0 \)
因为 \( z + \alpha(y - z) \in B_r(x) \) 且根据假设 \( Hf(z + \alpha(y - z)) > 0 \)。因此，对于所有 \( y, z \in B_r(x) \)，\( y \neq z \)，
\( f(y) - f(z) - \nabla f(z) \cdot (y - z) > 0 \)
且根据定理 4.2，$f$ 在 \( B_r(x) \) 上严格凸。

#### 4.2 凸函数的半可微性与连续性

凸函数是研究最多的函数族之一。一般来说，紧凸集 \( U \) 上的凸函数不一定连续，也不一定在 \( U \) 的所有点都有半微分，如图 3.9 所示，对应于示例 4.1 中的两个函数的图像。

![](img/5414775b3c1dab235750c9da1042cf00_135_0.png)

图 3.9. 示例 4.1 中在 \([0, 1]\) 上的两个凸函数 \( g_1 \) 和 \( g_2 \)。

### 示例 4.1.

考虑以下凸不连续函数 \( g_1 : [0, 2] \to \mathbb{R} \)：

\( g_1(x) \stackrel{\text{def}}{=} \begin{cases} 3/2, & \text{if } x = 0 \\ 1 - 1/x, & \text{if } 0 < x < 2 \\ 1, & \text{if } x = 2. \end{cases} \)

可以轻易验证 \( dg_1(0; 1) = -\infty \) 且 \( dg_1(2; -1) = -\infty \)。





现在考虑连续凸函数 \( g_2 : [0, 2] \to \mathbb{R} \):

\[ g_2(x) \stackrel{\text{def}}{=} 1 - \sqrt{1 - (x-1)^2}. \quad (4.4) \]

同样，很容易验证 \( dg_2(0; 1) = -\infty \) 和 \( dg_2(2; -1) = -\infty \)。

然而，在集合 \( U \) 的边界处会出现问题，定理 4.4 将表明，定义在点 \( x \) 的凸邻域上的凸函数 \( f \) 在 \( x \) 处是半可微的。此外，如果 \( f \) 在 \( x \) 处连续，则 \( f \) 在 \( x \) 处是 Hadamard 半可微的（参见定理 4.7）。最后，定理 4.8 将表明，在有限维中，定义在凸集 \( U \) 上的凸函数在其内部 \( \text{int } U \) 上是连续的。基于半微分的存在性及其相关条件，对凸函数的完备刻画将在定理 4.5 中给出。

## 4.2.1 凸性与半可微性

**定理 4.4.** 设 \( f : \mathbb{R}^n \to \mathbb{R} \) 在点 \( x \in \mathbb{R}^n \) 的凸邻域 \( V(x) \) 上是凸的。则 \( df(x; v) \) 对所有方向 \( v \in \mathbb{R}^n \) 都存在，且

\[ \forall v \in \mathbb{R}^n, \quad df(x; v) + df(x; -v) \ge 0. \quad (4.5) \]

_证明._ (i) _存在性._ 给定 \( v \in \mathbb{R}^n \)，存在 \( \alpha_0, 0 < \alpha_0 < 1 \)，使得 \( x - \alpha v \in V(x), 0 < \alpha \le \alpha_0 \)，且存在 \( \theta_0, 0 < \theta_0 < 1 \)，使得 \( x + \theta v \in V(x), 0 < \theta \le \theta_0 \)。固定 \( \alpha, 0 < \alpha \le \alpha_0 \)。我们首先证明

\[ \forall \theta, \quad 0 < \theta < \theta_0, \quad \frac{f(x) - f(x - \alpha v)}{\alpha} \le \frac{f(x + \theta v) - f(x)}{\theta}. \quad (4.6) \]

确实，\( x \) 可以表示为

\[ x = \frac{\alpha}{\alpha + \theta}(x + \theta v) + \frac{\theta}{\alpha + \theta}(x - \alpha v) \]

并且，根据凸性，

\[ f(x) \le \frac{\alpha}{\alpha + \theta}f(x + \theta v) + \frac{\theta}{\alpha + \theta}f(x - \alpha v) \]

或者，通过变形，

\[ \frac{\theta}{\theta + \alpha}[f(x) - f(x - \alpha v)] \le \frac{\alpha}{\theta + \alpha}[f(x + \theta v) - f(x)] \]

因此我们得到 (4.6)。定义

\[ \varphi(\theta) \stackrel{\text{def}}{=} \frac{f(x + \theta v) - f(x)}{\theta}, \quad 0 < \theta < \theta_0, \]

并证明 \( \varphi \) 是单调递增的。对于所有 \( \theta_1 \) 和 \( \theta_2, 0 < \theta_1 < \theta_2 < \theta_0 \),

\[ f(x + \theta_1 v) - f(x) = f\left( \frac{\theta_1}{\theta_2}(x + \theta_2 v) + \left( 1 - \frac{\theta_1}{\theta_2} \right) x \right) - f(x) \]
\[ \le \frac{\theta_1}{\theta_2}f(x + \theta_2 v) + \left( 1 - \frac{\theta_1}{\theta_2} \right) f(x) - f(x) \le \frac{\theta_1}{\theta_2}[f(x + \theta_2 v) - f(x)] \]
\[ \Rightarrow \varphi(\theta_1) \le \varphi(\theta_2). \]

由于函数 \(\varphi(\theta)\) 在 \(\theta \in [0, \theta_0]\) 上单调递增且有下界，当 \(\theta\) 趋近于 0 时极限存在。根据定义，它与半微分 \(df(x; v)\) 重合。

- (ii) 给定 \(v \in \mathbb{R}^n\)，存在 \( \alpha_0, 0 < \alpha_0 < 1 \)，使得

\[ \frac{f(x) - f(x - \alpha v)}{\alpha} \le df(x; v), \quad 0 < \alpha \le \alpha_0 \]

根据部分 (i)，对于所有 \(v \in \mathbb{R}^n\)，\(df(x; v)\) 和 \(df(x; -v)\) 都存在。令 \(\alpha\) 趋近于 0，我们得到

\[ -df(x; -v) = - \lim_{\alpha \searrow 0} \frac{f(x - \alpha v) - f(x)}{\alpha} \le df(x; v) \]

以及不等式 \(df(x; -v) + df(x; v) \ge 0\)。

**推论 1.** 如果 \(f : \mathbb{R}^n \to \mathbb{R}\) 在 \(\mathbb{R}^n\) 上是凸的，则对于所有 \(v \in \mathbb{R}^n\) 和所有 \(x \in \mathbb{R}^n\),

\[ f(x) - f(x - v) \le -df(x; -v) \le df(x; v) \le f(x + v) - f(x). \quad (4.7) \]

本定理是凸函数完备刻画的第一步，也是对定理 4.2 条件的放宽。

**定理 4.5.** 设 \(U \subset \mathbb{R}^n\) 为开凸集，\(f : \mathbb{R}^n \to \mathbb{R}\)。则 \(f\) 在 \(U\) 上是凸的（resp. 严格凸的），当且仅当满足以下条件：

- (a) \(\forall x \in U, \forall v \in \mathbb{R}^n, df(x; v)\) 存在；
- (b) \(\forall x \in U, \forall v \in \mathbb{R}^n, df(x; v) + df(x; -v) \ge 0\)；
- (c) \(\forall x, y \in U, f(y) \ge f(x) + df(x; y - x)\)
  (resp. \(\forall x, y \in U, x \neq y, f(y) > f(x) + df(x; y - x).\))

**证明.** (\(\Rightarrow\)) 如果 \(f\) 是凸的，则条件 (a) 和 (b) 由定理 4.4 在开凸集 \(U\) 的所有点上得到验证。至于条件 (c)，设 \(x\) 和 \(y\) 为 \(U\) 中的两点，\(\theta, 0 < \theta \le 1\)。由于 \(f\) 在 \(U\) 上是凸的，

\[ f(\theta y + (1 - \theta)x) \le \theta f(y) + (1 - \theta)f(x) \]
\[ \Rightarrow f(x + \theta(y - x)) - f(x) \le \theta[f(y) - f(x)]. \]

通过两边除以 \(\theta\) 并令 \(\theta\) 趋近于 0，我们得到

\[ df(x; y - x) \le f(y) - f(x). \]

当 \(f\) 是严格凸的时，选取 \(x \neq y\) 和 \(\theta, 0 < \theta < 1\)。则

\[ df(x; y - x) = \frac{1}{\theta} df(x; \theta(y - x)) \le \frac{1}{\theta} [f(x + \theta(y - x)) - f(x)]. \]

但是

\[ f(x + \theta(y - x)) = f(\theta y + (1 - \theta)x) < \theta f(y) + (1 - \theta)f(x) \]
\[ \Rightarrow df(x; y - x) \le \frac{1}{\theta} [f(x + \theta(y - x)) - f(x)] < \frac{1}{\theta} (\theta f(y) - f(x)) = f(y) - f(x). \]

(\(\Rightarrow\)) 将 (c) 中的不等式分别应用于 \(x\) 与 \(x + \theta(y - x)\)，以及 \(y\) 与 \(x + \theta(y - x)\)，其中 \(\theta \in [0, 1]\)：

\[ f(x) \ge f(x + \theta(y - x)) + df(x + \theta(y - x); -\theta(y - x)) \]
\[ f(y) \ge f(x + \theta(y - x)) + df(x + \theta(y - x); (1 - \theta)(y - x)). \]

将第一个不等式乘以 \(1 - \theta\)，第二个不等式乘以 \(\theta\)，然后相加：

\[ (1 - \theta)f(x) + \theta f(y) \ge f(x + \theta(y - x)) + (1 - \theta)df(x + \theta(y - x); -(y - x)) + \theta(1 - \theta)df(x + \theta(y - x); y - x). \]

利用 (b)，我们得到

\[ f(\theta y + (1 - \theta)x) \le \theta f(y) + (1 - \theta)f(x). \]

在严格凸的情况下，\(y \neq x\) 和 \(\theta \in [0, 1]\) 蕴含 \(x \neq y\) 且 \(y \neq x + \theta(y - x)\)。

上述步骤可以采用严格不等式重复进行。

**定理 4.6.** 设 \(U \subset \mathbb{R}^n\) 为开凸集，\(f : \mathbb{R}^n \to \mathbb{R}\) 在 \(U\) 上是凸的。对于每个 \(x \in U\)，函数

\[ v \mapsto df(x; v) : \mathbb{R}^n \to \mathbb{R} \quad (4.8) \]

是正齐次的、凸的和次可加的；即，

\[ \forall v, w \in \mathbb{R}^n, \quad df(x; v + w) \le df(x; v) + df(x; w). \quad (4.9) \]

**证明.** 我们想要证明，对于所有 \(\alpha, 0 \le \alpha \le 1\) 和 \(v, w \in \mathbb{R}^n\),

\[ df(x; \alpha v + (1 - \alpha)w) \le \alpha df(x; v) + (1 - \alpha)df(x; w). \]

由于 \(x \in U\) 且 \(U\) 是开凸集，

\[ \exists \theta_0, 0 < \theta_0 < 1, \text{ such that } \forall \theta, 0 < \theta \le \theta_0, x + \theta v \in U \text{ and } x + \theta w \in U \]
\[ \Rightarrow \forall 0 \le \alpha \le 1, x + \theta(\alpha v + (1 - \alpha)w) = \alpha(x + \theta v) + (1 - \alpha)(x + \theta w) \in U \]

并且根据 \(f\) 的凸性，

\[ f(x + \theta(\alpha v + (1 - \alpha)w)) = f(\alpha[x + \theta v] + (1 - \alpha)[x + \theta w]) \]
\[ \le \alpha f(x + \theta v) + (1 - \alpha)f(x + \theta w) \]
\[ \Rightarrow [f(x + \theta(\alpha v + (1 - \alpha)w)) - f(x)] / \theta \le \alpha[f(x + \theta v) - f(x)] + (1 - \alpha)[f(x + \theta w) - f(x)]. \]

两边除以 \(\theta\) 并令 \(\theta\) 趋近于 0，我们得到

\[ df(x; \alpha v + (1 - \alpha)w) \le \alpha df(x; v) + (1 - \alpha)df(x; w). \]

结合正齐次性和凸性，

\[ df(x; v + w) = df(x; 1/2 v + 1/2 2w) \]
\[ \le 1/2 df(x; 2v) + 1/2 df(x; 2w) = df(x; v) + df(x; w), \]

我们得到次可加性。

##### 4.2.2 凸性与连续性

凸集 \(U\) 中凸函数的概念自然扩展到不一定是凸的集合 \(U\)。

**定义 4.2.** \(f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}\) 在 \(U \subset \mathbb{R}^n\) 上是局部凸的，如果 \(f\) 在 \(U\) 的所有凸子集 \(V\) 上都是凸的。如果 \(-f\) 在 \(U\) 上是局部凸的，则称 \(f\) 在 \(U \subset \mathbb{R}^n\) 上是局部凹的。

**定理 4.7.** 设 \(f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}\) 在 \(\mathbb{R}^n\) 中一点 \(x\) 的一个邻域上是局部凸的。以下条件等价：

- (i) \(f\) 在 \(x\) 的某个邻域上有上界。
- (ii) 存在 \(x\) 的一个邻域 \(W(x)\) 和一个常数 \(c(x) > 0\)，使得
  \[ \forall y \in W(x), \forall v, w \in \mathbb{R}^n, |df(y; w) - df(y; v)| \le c(x) \|w - v\|. \quad (4.10) \]
- (iii) \(f\) 在 \(x\) 处是 Lipschitz 连续的；即，存在 \(c(x) > 0\) 和 \(x\) 的一个邻域 \(W(x)\)，使得
  \[ \forall y, z \in W(x), |f(y) - f(z)| \le c(x) \|y - z\|. \]
- (iv) \(f\) 在 \(x\) 的一个邻域上是 Hadamard 半可微的。
- (v) \(d_H f(x; 0)\) 存在。
- (vi) \(f\) 在 \(x\) 处连续。

**证明.** (i) \(\Rightarrow\) (ii) 根据假设，存在 \(x\) 的一个邻域 \(V(x)\) 和一个常数 \(d(x) \in \mathbb{R}\)，使得
\[ \forall y \in U, \quad f(y) \le d(x) \]

并且由于 \(V(x)\) 是 \(x\) 的一个邻域，存在 \(\eta > 0\) 使得 \(B_{2\eta}(x) \subset V(x)\)。选取 \(c(x) = d(x) - f(x)\)。根据前面的讨论，\(c(x) \ge 0\)。我们得到

\[ \forall z \in B_{2\eta}(x), \quad f(z) - f(x) \le c(x). \quad (4.11) \]

根据 \(f\) 在 \(B_{2\eta}(x)\) 上的凸性以及定理 4.5 的性质 (c),

\[ df(x; z - x) \le f(z) - f(x) \le c(x), \quad \Rightarrow \forall y \in B_{2\eta}(0), \quad df(x; y) \le c(x). \quad (4.12) \]

对于所有 \(w \in \mathbb{R}^n, w \neq 0\)，\(\eta w / \|w\| \in B_{2\eta}(0)\) 且

\[ df\left(x; \eta \frac{w}{\|w\|}\right) \le c(x). \]

由于 \(v \mapsto df(x; v)\) 是正齐次的，

\[ \forall w \in \mathbb{R}^n, \quad df(x; w) \le \frac{c(x)}{\eta} \|w\|. \quad (4.13) \]





由于$f$的凸性及定理4.4，

$$-df(x; w) \le df(x; -w) \le \frac{c(x)}{\eta} \|-w\| = \frac{c(x)}{\eta} \|w\|$$

并且，将此最后不等式与不等式(4.13)结合，我们得到

$$\boxed{\forall w \in \mathbb{R}^n, \quad |df(x; w)| \le \frac{c(x)}{\eta} \|w\|.}$$ (4.14)

但我们想要更多。始终基于$f$的凸性，我们从定理4.6中的(4.9)得到$v \mapsto df(x; v)$是次可加的。因此，对于所有在$\mathbb{R}^n$中的$v$和$w$，

$$df(x; w) - df(x; v) = df(x; v + w - v) - df(x; v) \le df(x; v) + df(x; w - v) - df(x; v) = df(x; w - v).$$

然后，使用不等式(4.14)，我们得到

$$df(x; w) - df(x; v) \le df(x; w - v) \le |df(x; w - v)| \le \frac{c(x)}{\eta} \|w - v\|.$$

通过重复此论证并交换$v$和$w$的角色，我们得到

$$\forall v, w \in \mathbb{R}^n, \quad |df(x; w) - df(x; v)| \le \frac{c(x)}{\eta} \|w - v\|.$$

我们已在$x$处证明了结果。我们现在将其扩展到$x$的一个邻域。始终基于$f$的凸性及定理4.5的性质(b)，我们从(4.12)和(4.13)得到，对于所有$z \in B_\eta(x)$，

$$f(x) - f(z) \le -df(x; z - x) \le df(x; x - z) \le \frac{c(x)}{\eta} \|x - z\| \le c(x).$$

因此，通过将此不等式与不等式(4.11)结合，

$$\boxed{\forall y \in B_\eta(x), \quad |f(y) - f(x)| \le c(x).}$$

通过将$x$替换为某个$y \in B_\eta(x)$来重复证明。确实，对于$z \in B_\eta(y)$，我们得到$z \in B_{2\eta}(x)$且

$$f(z) - f(y) \le \underbrace{f(z) - f(x)}_{\le c(x)} + \underbrace{f(y) - f(x)}_{\le c(x)} \le 2c(x)$$

并且$\bar{f}$在$y$的邻域$B_\eta(y)$上由常数$d(y) = f(y) + 2c(x)$上有界。因此，我们回到了之前的条件，用$y$代替$x$，用$2c(x)$代替$c(x)$，并用$B_\eta(y)$代替$B_{2\eta}(x)$。通过与上面相同的技术步骤，我们最终得到对于所有$y \in B_\eta(x)$，

$$\forall v, w \in \mathbb{R}^n, \quad |df(y; w) - df(y; v)| \le \frac{2c(x)}{\eta/2} \|w - v\| = \frac{4c(x)}{\eta} \|w - v\|.$$

选择邻域$W(x) = B_\eta(x)$。

(ii) => (iii)。根据定义，$df(y; 0) = 0$且由(4.10)，

\(\forall y \in W(x), \forall w \in \mathbb{R}^n, |df(y; w)| = |df(y; w) - 0| \le c(x) \|w\|.\)

由于$W(x)$是$x$的一个邻域，存在\(\eta > 0\)使得\(B_\eta(x) \subset W(x)\)。由此，对于$y_1$和$y_2 \in B_\eta(x)$，

\(f(y_2) - f(y_1) \le -df(y_2; y_1 - y_2) \le df(y_2; y_2 - y_1) \le c(x) \|y_2 - y_1\|.\)

通过交换$y_1$和$y_2$的角色，我们得到

\(\forall y_1, y_2 \in B_\eta(x), |f(y_2) - f(y_1)| \le c(x) \|y_2 - y_1\|.\)

因此，函数$f$在$x$处是Lipschitz的。

(iii) => (iv) 根据定义，存在\(\eta > 0\)和$c(x) > 0$使得

\(B_\eta(x) \subset W(x) \text{ and } \forall y, z \in B_\eta(x), |f(y) - f(z)| \le c(x) \|y - z\|.\)

对于所有$y \in B_\eta(x)$，存在\(\epsilon > 0\)使得\(B_\epsilon(y) \subset B_\eta(x)\)。然后

\(\forall z_1, z_2 \in B_\epsilon(x), |f(z_2) - f(z_1)| \le c(x) \|z_2 - z_1\|\)

并且$f$在\(B_\eta(x)\)上是Lipschitz的和凸的。因此，由于$f$在\(B_\eta(x)\)上是凸的，对于所有\(v \in \mathbb{R}^n\)，半微分$df(y; v)$存在，并且由于$f$在\(B_\eta(x)\)上是Lipschitz的，根据定理3.5，半微分$df(y; v)$存在。因此，我们得到结果，取$W(x) = B_\eta(x)$。

- (iv) => (v) 通过在$x$处取$v = 0$显而易见。
- (v) => (vi) 根据定理3.7。
- (vi) => (i) 如果$f$在$x$处连续，那么

\(\forall \epsilon > 0, \exists \eta > 0, \forall y, \|y - x\| < \eta, |f(y) - f(x)| < \epsilon\)

并且，对于$x$邻域$W(x) = B_\eta(x)$中的$y$，$f(y) \le |f(y)| \le |f(x)| + \epsilon$。因此，函数$f$在$x$的一个邻域$W(x)$上是有界的。

由于我们已证明连续凸函数是Hadamard半可微的，我们通过证明凸集$U$上的凸函数在$U$的内部连续来完成本节。我们需要以下引理。

## 引理4.1. 给定$x$处半径为\(\eta > 0\)的开球\(B_\eta(x)\)，存在\(B_\eta(x)\)中的$x_0, x_1, ..., x_n$和\(\epsilon > 0\)使得

\(B_\epsilon(x) \subset M \stackrel{\text{def}}{=} \left\{ \sum_{i=0}^n \lambda_i x_i : \lambda_i \ge 0, 0 \le i \le n, \sum_{i=0}^n \lambda_i = 1 \right\}.\) (4.15)

**证明。** 由于\(B_\eta(x)\)是\(\mathbb{R}^n$中$x$的一个邻域，在\(B_\eta(x)\)中选择$x_1, ..., x_n$使得方向$x_1 - x, x_2 - x, ..., x_n - x$线性无关，并且使得

\(\|x_i - x\| = \eta / 2n, 1 \le i \le n.\)

并且选择

\(x_0 \stackrel{\text{def}}{=} x - \sum_{i=1}^n (x_i - x).\) (4.16)

很容易验证

$\|x_0 - x\| \le \eta / 2 \Rightarrow x_0 \in B_\eta(x).$

此外，根据$M$的定义，

$x = \sum_{i=0}^n \frac{1}{n+1} x_i \in M.$

我们想要证明

$\exists \epsilon > 0 \text{ such that } B_\epsilon(x) \subset M.$ (4.17)

我们用反证法。如果(4.17)不成立，那么

$\forall m \ge 1, \exists x_m \text{ such that } \|x_m - x\| = 1/m \text{ and } x_m \notin M.$

由于按构造，$M$是一个闭凸集，我们可以应用第2章的分离定理（定理7.8(ii)）来分离$x_m$和$M$：

$\exists p_m, \|p_m\| = 1, \text{ such that } \forall y \in M, p_m \cdot y \le p_m \cdot x_m.$ (4.18)

当$m$趋于无穷时，$x_m$趋于$x$。但是序列$\{p_m\}$属于半径为一的紧球。因此，存在$\{p_m\}$的一个子序列（$\{p_m\}$的一个子序列）和一个点$p$，$\|p\| = 1$，使得$p_{m_k} \to p$，$k \to \infty$。通过对子序列在不等式(4.18)中取极限，当$k$趋于无穷时，我们得到

$\exists p, \|p\| = 1, p \cdot y \le p \cdot x, \forall y \in M.$ (4.19)

特别是，对于$i$，$1 \le i \le n$，$x_i \in M$且

$p \cdot (x_i - x) \le 0, 1 \le i \le n.$ (4.20)

根据$M$的定义和不等式(4.19)，

$p \cdot \left( \sum_{i=0}^n \lambda_i x_i \right) \le p \cdot x, \forall \lambda_i \ge 0, 0 \le i \le n, \sum_{i=0}^n \lambda_i = 1 \Rightarrow p \cdot \left( \sum_{i=0}^n \lambda_i (x_i - x) \right) \le 0, \forall \lambda_i \ge 0, 0 \le i \le n, \sum_{i=0}^n \lambda_i = 1.$ (4.21)

通过隔离$x_0$，

$p \cdot \left( \sum_{i=0}^n \lambda_i (x_i - x) \right) = p \cdot (\lambda_0 (x_0 - x)) + p \cdot \left( \sum_{i=1}^n \lambda_i (x_i - x) \right)$

并且，根据$x_0$的定义，

$p \cdot \left( \sum_{i=0}^n \lambda_i (x_i - x) \right) = p \cdot \left( -\lambda_0 \sum_{i=1}^n (x_i - x) \right) + p \cdot \left( \sum_{i=1}^n \lambda_i (x_i - x) \right) = p \cdot \left( \sum_{i=1}^n (\lambda_i - \lambda_0)(x_i - x) \right) = p \cdot \left( \sum_{i=0}^n (\lambda_i - \lambda_0)(x_i - x) \right).$

那么(4.21)变为

$$p \cdot \left[ \sum_{i=0}^n (\lambda_i - \lambda_0)(x_i - x) \right] \le 0, \forall \lambda_i \ge 0, 0 \le i \le n, \sum_{i=0}^n \lambda_i = 1. \quad (4.22)$$

给定$i$，$1 \le i \le n$，选择

$$\lambda_0 = \frac{1+1/2n}{1+n} > 0, \quad \lambda_i = \frac{1}{2(n+1)} > 0 \quad \text{and} \quad \lambda_j = \lambda_0, j \ne i, 1 \le j \le n.$$

很容易检查

$$\sum_{j=0}^n \lambda_j = n\lambda_0 + \lambda_i = \frac{1+2n}{2(1+n)} + \frac{1}{2(1+n)} = 1.$$

通过在(4.22)中代入，我们得到

$$0 \ge p \cdot (\lambda_i - \lambda_0)(x_i - x) = -\frac{1}{2n} p \cdot (x_i - x) \Rightarrow p \cdot (x_i - x) \ge 0.$$

因此，由(4.20)，

$$p \cdot (x_i - x) \le 0 \quad \text{and} \quad p \cdot (x_i - x) \ge 0 \Rightarrow p \cdot (x_i - x) = 0.$$

由于$n$个向量$x_1 - x, ..., x_n - x$线性无关，任何\(y \in \mathbb{R}^n\)都可以表示为这$n$个向量的线性组合。那么

$$p \cdot y = 0, \forall y \in \mathbb{R}^n \Rightarrow p = 0$$

这与\(\|p\| = 1$的事实矛盾。因此，断言(4.17)成立。

## 定理4.8. 一个函数\(f : \mathbb{R}^n \to \mathbb{R}$，在\(U \subset \mathbb{R}^n$上局部凸，在\(U\)的内部\(\text{int } U\)上局部Lipschitz且Hadamard半可微。

**证明。** 对于\(U$上的局部凸函数和内部点\(x \in U\)，存在开球\(B_r(x) \subset U\)，在其上\(f\)是凸的。因此，只需在凸集\(U$上对凸函数证明该定理即可。如果\(\text{int } U \ne \emptyset\)，那么对于所有\(x \in \text{int } U\)，存在\(\eta > 0\)使得\(B_\eta(x) \subset \text{int } U\)。根据引理4.1，存在\(B_\eta(x)\)中的\(x_0, x_1, ..., x_n\)和\(\epsilon > 0\)使得\(B_\epsilon(x) \subset M\)。因此，集合\(M\)是\(x\)的一个邻域。为了证明\(f\)在\(x$处的连续性，我们表明\(f\)在\(M$上有上界，并应用定理4.7（(i)和(v)的等价性）。根据第2章定理7.4(i)中的Jensen不等式(7.5)，对于凸函数\(f\)，

$$f \left( \sum_{i=0}^n \lambda_i x_i \right) \le \sum_{i=0}^n \lambda_i f(x_i), \forall \lambda_i \ge 0, 0 \le i \le n, \sum_{i=0}^n \lambda_i = 1.$$

因此，

$$\forall y \in M, f(y) \le \max\{f(x_i) : 0 \le i \le n\} < +\infty$$

并且\(f$在\(M$上有上界。连续性和Hadamard半可微性现在由定理4.7得出。





#### 4.3 域边界点处的下哈达马德半微分

第 4.2 节较为完整地阐述了凸函数 \( f \) 在其定义域 \( \text{dom } f \) 内部点的性质。然而，对于极小值问题，极小值点很可能出现在包含于 \( \text{dom } f \) 的边界 \( \partial(\text{dom } f) \) 的某一部分上，在该部分上半微分 \( df(x; v) \) 不存在（参见第 2 章第 9.1 示例，其中极小值点 \( (0, 0) \in \text{dom } f \cap \partial(\text{dom } f) \)）。

当 \( \text{int}(\text{dom } f) = \emptyset \) 时，第 4.2 节中得到的凸函数 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) 的性质，可通过将函数 \( f \) 视为在 \( \text{aff}(\text{dom } f) \) 上而非在 \( \mathbb{R}^n \) 上的函数，自然地从 \( \mathbb{R}^n \) 中 \( \text{dom } f \) 的内部点扩展到 \( \text{aff}(\text{dom } f) \) 中 \( \text{dom } f \) 的相对内部点 \( \text{ri}(\text{dom } f) \)。回顾，根据第 2 章第 8.2 节（定义 8.2 和引理 8.2），我们可以与 \( f \) 关联如下函数

$$
y \mapsto f_x(y) \stackrel{\text{def}}{=} f(y+x) - f(x) : S(\text{dom } f) \to \mathbb{R} \tag{4.23}
$$

该函数是凸的，其定义域为 \( \text{dom } f_x = \text{dom } f - x \)，其中 \( S(\text{dom } f) = \text{aff}(\text{dom } f) - x \) 是与 \( \text{aff}(\text{dom } f) \) 关联的线性子空间。若 \( \text{dom } f \neq \emptyset \) 不是单点集，则 \( \text{ri}(\text{dom } f) \) 是仿射子空间 \( \text{aff}(\text{dom } f) \) 中的凸开集，前述结果可直接推广至该情形。我们摘录几个性质。

### 定理 4.9.

设 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) 为一个定义域 \( \text{dom } f \neq \emptyset\) 且不是单点集的凸函数。

- (i) 对于每个 \( x \in \text{ri}(\text{dom } f) \),

$$
\liminf_{y \to x} f(y) = \lim_{y \in \text{dom } f \to x} f(y) = f(x). \tag{4.24}
$$

- (ii) 对于每个 \( x \in \text{ri}(\text{dom } f) \)，\( df(x; v) \) 在所有方向 \( v \in S(\text{dom } f) \) 中都存在，且

$$
\forall v \in S(\text{dom } f), \quad df(x; v) + df(x; -v) \ge 0 \tag{4.25}
$$

$$
\forall x, y \in \text{ri}(\text{dom } f), \quad f(y) \ge f(x) + df(x; y - x). \tag{4.26}
$$

函数

$$
v \mapsto df(x; v) : S(\text{dom } f) \to \mathbb{R} \tag{4.27}
$$

是正齐次的、凸的、次可加的和利普希茨的。

尽管此结果有趣，极小值点仍可能出现在边界 \( \partial(\text{dom } f) \) 上而非相对内部 \( \text{ri}(\text{dom } f) \) 上。此外，最好避免在子空间 \( S(\text{dom } f) \) 中处理相对内部和方向。

为绕过良好半微分 \( df_H(x; v) \) 略显过于严格（因为它在 \( \text{dom } f \) 的边界点处不存在）这一事实，我们转而采用下半概念 \( d_f f(x; v) \)，它更适合我们的目的，因为作为下极限，它在每个点 \( x \in \text{dom } f \) 处总是存在，且可以是有限或无限的。这可以通过计算第 2 章第 9.1 示例中函数在 \( \text{dom } f \cap \partial(\text{dom } f) \) 的点 (0,0) 处的 \( d_f f((0,0); (x,y)) \) 很容易看出，此时 \( d_H f((0,0); (x,y)) \) 不存在，但对于所有 \( (x,y) \in \text{dom } f \)，\( d_H f((0,0); (x,y)) = 0 \)。

下一个定理推广了定理 4.1 的重要性质 (4.1)。

### 定理 4.10.

设 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) 为凸函数，\( \text{dom } f \neq \emptyset \)。

- (i) 对于每个 \( x \in \text{dom } f \)，\( \forall y \in \mathbb{R}^n, d_H f(x; y - x) \le f(y) - f(x) \) (4.28)

除非 \( \text{dom } f = \{x\} \) 且 \( y = x \)，此时 \( d_H f(x; 0) = +\infty > 0 \)。

- (ii) 对于每个 \( x \in \text{ri}(\text{dom } f) \) 和所有 \( v \in S(\text{dom } f) \),

$$
d_H f(x; v) = \lim_{\substack{t \downarrow 0 \\ w \in S(\text{dom } f) \to v}} \frac{f(x + tw) - f(x)}{t} \tag{4.29}
$$

是有限的。

证明。(i) 对于 \( y \in \mathbb{R}^n, 0 < t < 1 \) 和 \( z \neq y \)，根据 \( f \) 的凸性，

$$
\frac{f(x + t(z - x)) - f(x)}{t} \le f(z) - f(x).
$$

若 \( y = x \)，则 \( \|x + t(z - x)) - x\| = \|t(z - x)\| > 0 \)；若 \( y \neq x \)，则 \( (x + t(z - x)) - x\| \ge t\|y - x\| - t\|z - y\| \)，当 \( z \to y \) 时该表达式严格大于零。因此，当 \( t \to 0 \) 且 \( z \to y \) 时，\( x + t(z - x) \neq x \) 且

$$
d_H f(x; y - x) = \liminf_{\substack{t \downarrow 0 \\ z \to y, z \to x}} \frac{f(x + t(z - x)) - f(x)}{t} \le \liminf_{z \to y} f(z) - f(x).
$$

根据第 2 章第 7.2 引理，\( \liminf_{z \to y} f(z) \le f(y) \)，除非 \( \text{dom } f = \{x\} \) 且 \( y = x \)。

- (ii) 由前一节得出，当 \( f \) 限制在 \( \text{aff}(\text{dom } f) \) 上时。

#### 4.4 半凸函数与哈达马德半可微性

为了使本书与当前的现代研究保持一致，我们通过引入半凹函数来完善本节关于凸性的内容，半凹函数在汉密尔顿-雅可比方程的研究和最优控制问题中起着关键作用（例如，参见 P. CANNARSA 和 C. SINESTRARI 的书 [1]）。与凹性概念的情况一样，若 \(-f\) 是半凹的，则函数是半凹的，反之亦然。结果表明，半凸函数是哈达马德半可微的。此外，半凸函数的哈达马德半可微性与第 3.5 节简要介绍的广义方向导数 (3.38) 一致。

以最简单的形式，函数 \( f : \mathbb{R}^n \to \mathbb{R} \) 在 \( \mathbb{R}^n \) 的凸子集 \( U \) 上是半凸的，如果存在常数 \( c > 0 \) 使得 \( f(x + c\|x\|^2 \) 在 \( U \) 上是凸的。这意味着，对于所有 \( x, y \in U \) 和所有 \( \lambda \in [0, 1] \),

$$
f(\lambda x + (1 - \lambda)y) - \lambda f(x) - (1 - \lambda)f(y) \le \lambda(1 - \lambda)c\|x - y\|^2. \tag{4.30}
$$

若 \( f \) 在 \( \mathbb{R}^n \) 上连续且半凸，则函数

$$
f_c(x) \stackrel{\text{def}}{=} f(x) + c\|x\|^2 \tag{4.31}
$$

在 \( \mathbb{R}^n \) 上是凸且连续的。因此 \( f(x) = f_c(x) - c\|x\|^2 \) 是两个凸连续函数的差。特别是，\( f \) 在所有点 \( x \) 和所有方向 \( v \) 上都是哈达马德半可微的：

$$
d_H f(x; v) = d_H f_c(x; v) - 2c \cdot x \cdot v.
$$

当 \( U \) 不一定是凸集时，我们说 \( f : \mathbb{R}^n \to \mathbb{R} \) 在 \( U \) 上是 *局部半凸* 的，如果存在常数 \( c > 0 \) 使得 \( f(x) + c\|x\|^2 \) 在 \( U \) 的所有凸子集 \( V \) 上都是凸的，如定义 4.2 所述。*半凹性* 和 *局部半凹性* 是通过在半凸性和局部半凸性的定义中将 \( f \) 替换为 \(-f\) 得到的。与半凸情况一样，半凹函数也是两个凸函数的差。

上述定义可以以多种方式削弱以适应特定目的。例如，范数的平方可以替换为范数：\( f \) 在凸集 \( U \) 上是半凸的，如果存在常数 \( c > 0 \) 使得 \( f(x) + c\|x\| \) 在 \( U \) 上是凸的。我们得到一个与 (4.30) 类似的不等式：

$$
\begin{aligned}
f(\lambda x + (1-\lambda)y) - \lambda f(x) - (1-\lambda)f(y)
&\le c [\lambda\|x\| + (1-\lambda)\|y\|] - \|\lambda x + (1-\lambda)y\| \\
&\le c [\lambda(\|x\| - \|\lambda x + (1-\lambda)y\|) + (1-\lambda)(\|y\| - \|\lambda x + (1-\lambda)y\|)] \\
&\le c [\lambda\|x\| - \|\lambda x + (1-\lambda)y\|] + (1-\lambda)\|y\| - \|\lambda x + (1-\lambda)y\|] \\
&\le 2\lambda(1-\lambda)c \|x - y\|.
\end{aligned}
$$

若 \( f \) 在 \( \mathbb{R}^n \) 上连续且半凸，则函数

$$
f_c(x) \stackrel{\text{def}}{=} f(x) + c\|x\| \tag{4.32}
$$

在 \( \mathbb{R}^n \) 上是凸且连续的。因此 \( f(x) = f_c(x) - c\|x\| \) 又是两个凸连续函数的差。特别是，\( f \) 在所有点 \( x \) 和所有方向 \( v \) 上都是哈达马德半可微的，

$$
d_H f(x; v) = d_H f_c(x; v) - d_H n(x; v), \text{ where } n(x) \stackrel{\text{def}}{=} \|x\|,
$$

因为范数是哈达马德半可微的。

半凸函数的定义在文献中已被推广如下（例如，参见 P. CANNARSA 和 C. SINESTRARI [1]）。

### 定义 4.3.

设 \( f : \mathbb{R}^n \to \overline{\mathbb{R}} \) 和 \( U \subset \mathbb{R}^n \)。

- (i) \( f \) 在 \( U \) 上是半凸的，如果存在一个非递减函数\(^{53} \omega : \mathbb{R}_+ \to \mathbb{R}_+ \)，使得当 \( \rho \to 0 \) 时 \( o(\rho) \to 0\) 且

\(^{53}\) P. CANNARSA 和 C. SINESTRARI [1] 定义中额外要求 \( \omega : \mathbb{R}_+ \to \mathbb{R}_+ \) 上半连续的条件已被舍弃，因为它是多余的。如果出于某种原因该属性变得必要，只需用其通常的正则化替换 \( \omega \)

$$
\text{cl usc } \omega(x) \stackrel{\text{def}}{=} \inf_{\substack{y \to x \\ \omega(y) \le \omega(x) \\ \omega \text{ usc on } \mathbb{R}_+}} \tag{4.33}
$$

（参见第 2 章定义 4.3(ii)）。它保留了非递减性、在 0 处的连续性以及 \( \omega \) 的半凸性质 (4.34)，因为根据定义，\( \omega \le \text{cl usc } \omega \)。





f(\lambda x + (1-\lambda)y) \le \lambda f(x) + (1-\lambda)f(y) + \lambda(1-\lambda)\omega(\|x - y\|)\|x - y\| \quad (4.34)

对所有 \(x, y \in U\) 使得线段 \([x, y]\) 包含在 \(U\) 中。

- (ii) 若 \(-f\) 在 \(U\) 上半凸，则 \(f\) 在 \(U\) 上半凹。

局部凸（分别，凹）函数是 \(\omega = 0\) 时的半凸（分别，半凹）函数的特例，下一定理是定理 4.8 的推广。

## 定理 4.11.
设 \(U \subset \mathbb{R}^n\), \(\text{int } U \neq \emptyset\), 且 \(f : \mathbb{R}^n \to \mathbb{R}\) 在 \(U\) 上半凸。

- (i) 对每个 \(x \in \text{int } U\) 和所有 \(v \in \mathbb{R}^n\), \(d f(x; v)\) 存在且有限，且 \(d f(x; v) + d f(x; -v) \ge 0\).

- (ii) 对每个 \(x \in \text{int } U\), 存在 \(r > 0\) 使得 \(f\) 在 \(B_r(x)\) 上是利普希茨连续的，对所有 \(v \in \mathbb{R}^n\), \(d_H f(x; v)\) 存在，且 \(\forall u, w \in \mathbb{R}^n, |d_H f(x; v) - d_H f(x; w)| \le c(x, r)\|v - w\|, \quad (4.35)\) 其中 \(c(x, r)\) 是 \(f\) 在 \(B_r(x)\) 上的利普希茨常数。

- (iii) 对每个 \(x \in \text{int } U\) 和所有 \(v \in \mathbb{R}^n\), \(\overline{d}_C f(x; v) = d_H f(x; v)\).

- (iv) 令 \(x \in U \cap \partial U\). 若存在 \(y \in U, y \neq x\) 使得 \([x, y] \subset U\), 则 \(\liminf_{z \to x} f(z) \le f(x). \quad (4.36)\)

对所有 \(y \in U, y \neq x\) 使得 \([x, y] \subset U\), 有 \(\underline{d}_H f(x; y - x) \le f(y) - f(x) + o(\|y - x\|)\|y - x\|. \quad (4.37)\)

- (v) (链式法则) 若 \(g : \mathbb{R}^m \to \mathbb{R}^n\)，其中 \(m \ge 1\) 为整数，满足 \(d_H g(y; w)\) 存在且 \(g(y) \in \text{int } U\)，则 \(d_H(f \circ g)(y; w) = d_H f(g(y); d_H g(y; w)); \quad (4.38)\)

若 \(x \in \text{int } U\) 且 \(h : \mathbb{R} \to \mathbb{R}^m\) 满足 \(d_H h(f(x); d_H f(x; v))\) 存在，则 \(d_H(h \circ f)(x; v) = d_H h(f(x); d_H f(x; v)). \quad (4.39)\)

## 推论 1.
若定理 4.11 中的半凸性假设被 \(f\) 在 \(\text{int } U\) 上的半凹性所取代，则结论保持不变，除了在 (iii) 中 \(d_H f(x; v) = \underline{d}_C f(x; v) = \liminf_{t \searrow 0} \frac{f(y + tv) - f(y)}{t} \quad (4.40)\)

以及在 (iv) 中 (4.36) 和 (4.37) 被 \(\limsup_{z \to x} f(z) \ge f(x) \quad (4.41)\)

\(\overline{d}_H f(x; y - x) \ge f(y) - f(x) - o(\|y - x\|)\|y - x\|. \quad (4.42)\)

证明. 由于 \( x \in \text{int} U \)，存在 \( R > 0 \) 和以 \( x \) 为中心、直径为 \( L \) 的闭立方体 \( Q \) 使得 \( B_{2R}(x) \subset Q \subset U \)。

(i) 给定 \( v \in \mathbb{R}^n \)，存在 \( \theta_0, 0 < \theta_0 < 1 \) 使得 \( x + \theta v \in B_{2R}(x), 0 < \theta \le \theta_0 \)，且存在 \( \alpha_0, 0 < \alpha_0 < 1 \) 使得 \( x - \alpha v \in B_{2R}(x), 0 < \alpha \le \alpha_0 \)。因此，\( x \) 可写成凸组合：

\[
x = \frac{\theta}{\alpha + \theta}(x - \alpha v) + \frac{\alpha}{\alpha + \theta}(x + \theta v)
\Rightarrow f(x) - \frac{\theta}{\alpha + \theta}f(x - \alpha v) - \frac{\alpha}{\alpha + \theta}f(x + \theta v)
\le \frac{\theta}{\alpha + \theta}\frac{\alpha}{\alpha + \theta}\omega((\alpha + \theta)\|v\|)(\alpha + \theta)\|v\| = \theta \frac{\omega((\alpha + \theta)\|v\|)}{(\alpha + \theta)}\|v\|.
\]

最后这个不等式可改写为

\[
\frac{f(x) - f(x - \alpha v)}{\alpha} \le \frac{f(x + \theta v) - f(x)}{\theta} + \omega((\alpha + \theta)\|v\|)\|v\|
\Rightarrow \frac{f(x) - f(x - \alpha v)}{\alpha} \le \liminf_{\theta \searrow 0} \frac{f(x + \theta v) - f(x)}{\theta} + \omega(2\alpha \|v\|)\|v\|, \quad (4.43)
\]

因为 \( \omega \) 是单调递增的，且当 \( \theta \to 0 \) 时，对于足够小的 \( \theta \) 有 \( 0 < \theta < \alpha \)。所以，下极限从下方有界。对所有 \( \theta_1 \) 和 \( \theta_2, 0 < \theta_1 < \theta_2 < \theta_0 \)，使用半凸函数的定义，

\[
f(x + \theta_1 v) - f(x) = f\left(\frac{\theta_1}{\theta_2}(x + \theta_2 v) + \left(1 - \frac{\theta_1}{\theta_2}\right)x\right) - f(x)
\le \frac{\theta_1}{\theta_2}f(x + \theta_2 v) + \left(1 - \frac{\theta_1}{\theta_2}\right)f(x) - f(x) + \frac{\theta_1}{\theta_2}\left(1 - \frac{\theta_1}{\theta_2}\right)\omega(\theta_2\|v\|)\theta_2\|v\|
\le \theta_1 \frac{f(x + \theta_2 v) - f(x)}{\theta_2} + \theta_1 \left(1 - \frac{\theta_1}{\theta_2}\right)\omega(\theta_2\|v\|)\|v\|
\]

两边同时除以 \( \theta_1 \)，

\[
\frac{f(x + \theta_1 v) - f(x)}{\theta_1} \le \frac{f(x + \theta_2 v) - f(x)}{\theta_2} + \left(1 - \frac{\theta_1}{\theta_2}\right)\omega(\theta_2\|v\|)\|v\|
\Rightarrow \limsup_{\theta_1 \searrow 0} \frac{f(x + \theta_1 v) - f(x)}{\theta_1} \le \frac{f(x + \theta_2 v) - f(x)}{\theta_2} + \omega(\theta_2\|v\|)\|v\| \quad (4.44)
\]

且下极限和上极限从上方有界。由于下极限从下方有界，两者都有界。现在，在 (4.44) 中对 \( \theta_2 \to 0 \) 取下极限，

\[
\limsup_{\theta_1 \searrow 0} \frac{f(x + \theta_1 v) - f(x)}{\theta_1} \le \liminf_{\theta_2 \searrow 0} \frac{f(x + \theta_2 v) - f(x)}{\theta_2} + 0,
\]

因为，根据假设，当 \( \theta_2 \to 0 \) 时 \( \omega(\theta_2\|v\|) \to 0 \)。因此，对所有 \( v \in \mathbb{R}^n \), \( df(x; v) \) 存在且有限。

最后，回到 (4.43)，对 \(\alpha \to 0\) 取极限，

$$
\lim_{\alpha \searrow 0} \frac{f(x) - f(x - \alpha v)}{\alpha} \le \lim_{\theta \searrow 0} \frac{f(x + \theta v) - f(x)}{\theta} + \lim_{\alpha \searrow 0} \omega(2\alpha \|v\|) \|v\|,
$$

$$
\Rightarrow -df(x; -v) \le df(x; v) + 0 \Rightarrow df(x; -v) + df(x; v) \ge 0,
$$

因为，根据假设，当 \(\alpha \to 0\) 时 \(\omega(2\alpha\|v\|) \to 0\)。

(ii) 我们首先证明 \(f\) 在 \(B_R(x)\) 上上下有界。对于上界，记 \(Q\) 的 \(2^n\) 个顶点为 \(x_1, x_2, \dots, x_{2^n}\)。令

$$
M_0 \stackrel{\text{def}}{=} \max\{f(x_i) : 1 \le i \le 2^n\}.
$$

对于 \(Q\) 的两个相邻顶点 \(x_i\) 和 \(x_j\)，使用半凸性恒等式 (4.34)，

$$
\begin{aligned}
f(\lambda x_i + (1 - \lambda)x_j) - \lambda f(x_i) - (1 - \lambda)f(x_j) \\
\le \lambda(1 - \lambda)\omega(\|x_i - x_j\|)\|x_i - x_j\| \le M_0 + o(w)\frac{L}{4}.
\end{aligned}
\tag{4.45}
$$

这表明 \(f\) 在 \(Q\) 的一维面上从上方有界。通过取位于不同一维面上的任意两点的凸组合来重复该过程，得到 \(f(z) \le M_0 + o(w)L/4 + o(w)L/4 + o(w)L/4 = M_0 + o(w)L/2\)。迭代该过程 \(n\) 次，我们得到存在常数 \(M\) 使得对所有 \(z \in Q\) 有 \(f(z) \le M\)。

对于下界，由于 \(\overline{B_{2R}(x)} \subset Q\)，在 \(\overline{B_{2R}(x)}\) 中 \(f(z) \le M\)。对任意 \(z \in \overline{B_{2R}(x)}\)，

$$
x = \frac{\|z - x\|}{2R + \|z - x\|} \left( x - 2R \frac{z - x}{\|z - x\|} \right) + \frac{2R}{2R + \|z - x\|} z.
$$

使用半凸性恒等式 (4.34)，

$$
\begin{aligned}
f(x) - \frac{\|z - x\|}{2R + \|z - x\|} f \left( x - 2R \frac{z - x}{\|z - x\|} \right) - \frac{2R}{2R + \|z - x\|} f(z) \\
\le \frac{\|z - x\|}{2R + \|z - x\|} \frac{2R}{2R + \|z - x\|} \omega(2R + \|z - x\|)(2R + \|z - x\|).
\end{aligned}
$$

重排各项后，对任意 \(z \in \overline{B_{2R}(x)}\)，

$$
\begin{aligned}
f(z) \ge \frac{2R + \|z - x\|}{2R} f(x) - \frac{\|z - x\|}{2R} f \left( x - 2R \frac{z - x}{\|z - x\|} \right) \\
- \frac{\|z - x\|}{2R} \omega(2R + \|z - x\|) \\
\ge -2 |f(x)| - |M| - 2R\omega(4R).
\end{aligned}
$$

所以 \(f\) 在 \(\overline{B_{2R}(x)}\) 中从下方由 \(m = -2|f(x)| - |M| - 2R\omega(4R)\) 有界，从上方由 \(M\) 有界。

现在取 \(B_R(x)\) 中任意两个不同的点 \(y\) 和 \(z\)。存在 \(y'\) 和 \(z'\) 在过 \(y\) 和 \(z\) 的直线上，使得 \(\|y' - x\| = 2R\)，\(\|z' - x\| = 2R\)，并且四个点按 \(y'\), \(y\), \(z\), \(z'\) 的顺序出现在该直线上：

$$
\|y' - z\| = \|y' - y\| + \|y - z\| \text{ and } \|y - z'\| = \|y - z\| + \|z - z'\|
$$

$$
\Rightarrow \|y' - y\| \ge R \text{ and } \|z - z'\| \ge R.
$$



这意味着 y 是 y' 和 z 的凸组合，而 z 是 y 和 z' 的凸组合：

```
y = \frac{\|y - z\|}{\|y' - y\| + \|y - z\|} y' + \frac{\|y' - y\|}{\|y' - y\| + \|y - z\|} z

z = \frac{\|z - z'\|}{\|y - z\| + \|z - z'\|} y + \frac{\|y - z\|}{\|y - z\| + \|z - z'\|} z'.
```

使用与第一个凸组合相关的半凸性不等式 (4.34)，

```
f(y) - \frac{\|y - z\|}{\|y' - y\| + \|y - z\|} f(y') - \frac{\|y' - y\|}{\|y' - y\| + \|y - z\|} f(z)
\le \frac{\|y' - y\|}{\|y - z\|} \frac{\|y' - y\|}{\|y' - y\| + \|y - z\|} \omega(\|y' - z\|)\|y' - z\|
\le \frac{\|y - z\| + \|y' - y\|}{\|y' - y\| + \|y - z\|} \omega(\|y' - z\|)
\Rightarrow \frac{\|y - z\|}{\|y' - y\| + \|y - z\|} (f(y) - f(y')) + \frac{\|y' - y\|}{\|y' - y\| + \|y - z\|} (f(y) - f(z))
\le \frac{\|y - z\| + \|y' - y\|}{\|y' - y\| + \|y - z\|} \omega(\|y' - z\|)
\Rightarrow \frac{f(y) - f(y')}{\|y' - y\|} + \frac{f(y) - f(z)}{\|y - z\|} \le \omega(\|y' - z\|)
\Rightarrow \frac{f(y) - f(z)}{\|y - z\|} \le \omega(\|y' - z\|) - \frac{f(y) - f(y')}{\|y' - y\|} \le \omega(3R) + \frac{M - m}{R}.
```

同样，对于第二个凸组合，

```
\frac{f(z) - f(y)}{\|y - z\|} + \frac{f(z) - f(z')}{\|z - z'\|} \le \omega(\|y - z'\|)
\Rightarrow \frac{f(y) - f(z)}{\|y - z\|} \ge -\omega(\|y - z'\|) + \frac{f(z) - f(z')}{\|z - z'\|} \ge -\omega(3R) - \frac{M - m}{R}.
```

最后，对于所有 y, z \in B_R(x)，

```
|f(y) - f(z)| \le \left( \omega(3R) + \frac{M - m}{R} \right) \|y - z\|.
```

d_H f(x; v) 的存在性以及恒等式 d_H f(x; v) = df(x; v) 现在是针对 Lipschitz 函数的部分 (i) 和定理 3.5 的直接结果。

(ii) 由部分 (ii) 可知，d_H f(x; v) 存在，并且由于 f 在 B_R(x) 上是局部 Lipschitz 的，\bar{d}_C f(x; v) 存在。根据定义，

```
\bar{d}_C f(x; v) = \limsup_{t \searrow 0 \atop t \searrow 0} \frac{f(y + tv) - f(y)}{t} \ge \limsup_{t \searrow 0} \frac{f(x + tv) - f(x)}{t} = df(x; v).
```

还需要证明另一方向的不等式。给定 v \neq 0，选择 \rho > 0 使得 \rho < \min\{R/(1 + \|v\|), 1\} 这样对于所有 \theta，0 < \theta \le \rho，以及 y \in B_\rho(x)，

```
\|y + \theta v - x\| \le \|y - x\| + \theta \|v\| < \rho + \rho \|v\| < R \Rightarrow y + \theta v \in B_R(x).
```

与证明部分 (i) 时使用的相同技术，对于所有 \(\theta, 0 < \theta < \rho < 1\)，
\[
\frac{f(y+\theta v)-f(y)}{\theta} \le \frac{f(y+\rho v)-f(y)}{\rho} + \left(1-\frac{\theta}{\rho}\right) \omega(\rho\|v\|)\|v\|
\]
\[
\le \frac{f(y+\rho v)-f(y)}{\rho} + \omega(\rho\|v\|)\|v\|.
\]

由于在 \(B_R(x)\) 上的 Lipschitz 连续性，
\[
\frac{f(x+\rho v)-f(x)}{\rho} \ge \frac{f(y+\rho v)-f(y)}{\rho} - \frac{2c}{\rho}\|y-x\|,
\]

其中 \(c\) 是 f 在 \(B_R(x)\) 上的 Lipschitz 常数。结合上述两个不等式：对于所有 \(y \in B_\rho(x)\) 和 \(0 < \theta \le \rho\)，
\[
\frac{f(x+\rho v)-f(x)}{\rho} \ge \frac{f(y+\theta v)-f(y)}{\theta} - \omega(\rho\|v\|)\|v\| - \frac{2c}{\rho}\|y-x\|.
\]

选择任意 \(\varepsilon\) 使得 \(0 < \varepsilon < 2c\)。然后对于任何 \(\delta, 0 < \delta < \varepsilon \rho / (2c)\)，我们有 \(\delta < \rho\) 且
\[
\frac{f(x+\rho v)-f(x)}{\rho} \ge \sup_{\substack{|y-x|<\varepsilon \\ 0<\theta<\delta}} \frac{f(y+\theta v)-f(y)}{\theta} - \omega(\rho\|v\|)\|v\| - \varepsilon
\]
\[
\Rightarrow \lim_{\delta \searrow 0} \frac{f(x+\rho v)-f(x)}{\rho} \ge \lim_{\delta \searrow 0} \sup_{\substack{|y-x|<\varepsilon \\ 0<\theta<\delta}} \frac{f(y+\theta v)-f(y)}{\theta} - \varepsilon.
\]

由于两个极限都存在，通过让 \(\varepsilon\) 趋于零，
\[
df(x; v) = \lim_{\delta \searrow 0} \frac{f(x+\rho v)-f(x)}{\rho} \ge \limsup_{\delta \searrow 0} \frac{f(y+\delta v)-f(y)}{\delta} = \overline{d}_C f(x; v).
\]

(iv) 根据半凸性性质，对于 \(0 < t < 1\)
\[
f(x+t(y-x))-f(x) \le t[f(y)-f(x)+(1-t)\omega(\|y-x\|)\|y-x\|]
\]
\[
\liminf_{y \to x} f(y)-f(x) \le \liminf_{y \to x} f(x+t(y-x))-f(x)
\]
\[
\le \liminf_{y \to x} t[f(y)-f(x)+(1-t)\omega(\|y-x\|)\|y-x\|] = 0.
\]

同样根据半凸性性质，对于 \(0 < t < 1\)，
\[
\frac{f(x+t(y-x))-f(x)}{t} \le f(y)-f(x)+(1-t)\omega(\|y-x\|)\|y-x\|
\]
\[
\underline{d}_H f(x; y-x) \le \liminf_{t \searrow 0} \frac{f(x+t(y-x))-f(x)}{t}
\]
\[
\le \liminf_{t \searrow 0} f(y)-f(x)+(1-t)\omega(\|y-x\|)\|y-x\|
\]
\[
= f(y)-f(x)+\omega(\|y-x\|)\|y-x\|.
\]

(v) 根据定理 3.4(ii)。\(\square\)

### **注释 4.2.**

部分 (i)、(ii) 以及 (iii) 的最后部分的证明遵循 P. Cannarsa 和 C. Sinestrari [1, Thm. 3.2.1, 第 55 页，以及 Thm. 2.1.7, 第 33 页] 的证明。部分 (iv) 适用于在 P. Cannarsa 和 C. Sinestrari [1, Thm. 2.1.12, 第 37 页] 的假设下与 *f* 的前后复合。

### 5 参数化极值的半微分

本节讨论了依赖于一组参数的下确界（下包络）或上确界（上包络）的半可微性这一重要问题。我们已经在定理 3.3(ii) 中见过有限函数族的下包络和上包络的规则。现在我们将其推广到无限函数族，代价是做出一些假设。

适合这种表述的一个问题是 J. L. Lagrange [1] 于 1770 年提出并后来由 T. Clausen [1] 在 1849 年研究的柱子最优形状问题。它包括寻找垂直柱子的最佳轮廓以防止屈曲。这是最早的最优设计问题之一。自 Lagrange 以来，许多作者提出了解决方案，但直到 1992 年 S. J. Cox 和 M. L. Overton [1] 才使用广义梯度给出了完整的理论和数值解。其他与柱子相关的问题已在 S. J. Cox [1, 2] 和 S. J. Cox 与 C. M. McCarthy [1] 的一系列论文中重新探讨。这个问题也可以通过使用 Hadamard 半微分来解决（参见 M. C. Delfour 和 J.-P. Zolésio [1] 的章节）。本节给出的定理和显式公式可以直接应用于求取离散版本的 *Euler 屈曲载荷* 的 Hadamard 半微分，它只不过是一个取决于柱子形状参数的特征值。

本节关于参数化对称矩阵最小和最大特征值的半微分的专门化内容将在第 4 章第 2.2 节中给出。

#### 5.1 关于参数的下确界的半微分

首先，我们介绍一个简单但重要的定理，它将用于求取下确界半微分的公式。通过与另一个属性（例如下确界关于参数的 Lipschitz 连续性）相结合，它得出了下确界更强的 Hadamard 半微分。

考虑函数

$G: [0, \tau] \times X \to \overline{\mathbb{R}}$ (5.1)

对于某些 \(\tau > 0\) 和 \(\mathbb{R}^n\) 的某个子集 \(X\)。对于 \([0, \tau]\) 中的每个 \(t\)，定义

$g(t) \stackrel{\text{def}}{=} \inf \{G(t, x) : x \in X\} \quad \text{and} \quad X(t) \stackrel{\text{def}}{=} \{x \in X : G(t, x) = g(t)\}$. (5.2)

目标是找到极限存在性和表征的条件

$dg(0) \stackrel{\text{def}}{=} \lim_{\substack{\searrow \\ t \searrow 0}} \frac{g(t) - g(0)}{t}$ (5.3)

当对于所有 \(t, 0 \le t \le \tau\)，\(X(t)\) 非空时。

当 \(X(t) = \{x'\}\) 是单子集，\(0 \le t \le \tau\)，并且 \(x\) 的半导数

```
\(\dot{x} = \lim_{\tau \downarrow 0} \frac{x' - x^0}{\tau}\) (5.4)
```

已知时，在函数 \(G(t, x)\) 关于 \(t\) 和 \(x\) 具有一定可微性的条件下，很容易得到 \(dg(0)\)。但当 \(x\) 不易获得或集合 \(X(t)\) 不是单子集时，这种直接方法会失效或变得非常复杂。在本节中，我们提出一个给出 \(dg(0)\) 显式表达式的定理。其独创性在于，\(x'\) 的可微性被替换为集合值函数 \(X(t)\) 的序列半连续性假设以及函数 \(G(t, x)\) 关于参数 \(t\) 的偏导数的半连续性假设。换句话说，这种技术不需要了解关于 \(t\) 的最小化元素 \(x'\) 的导数。

### **定理 5.1.** 设 \(X\) 是 \(\mathbb{R}^n\) 的非空子集，设 \(\tau > 0\)，并设 \(G: [0, \tau] \times X \to \mathbb{R}\)。假设满足以下条件：

- (H1) 对于所有 \(t, 0 \le t < \tau, X(t) \neq \varnothing\);

- (H2) 在每个属于 \(\bigcup_{t \in ]0, \tau]} X(t)\) 的 \(x\) 处，
  \[
  \left\{\begin{array}{ c }
  \partial_t G(t, x) \stackrel{\text{def}}{=} \lim_{s \to 0} \frac{G(s, x) - G(t, x)}{s} \text{ 在每个 } t, 0 < t < \tau \text{ 处存在}, \\
  \partial_t G(0, x) \stackrel{\text{def}}{=} \lim_{s \downarrow 0} \frac{G(s, x) - G(0, x)}{s} \text{ 存在};
  \end{array}\right.
  \]

- (H3) 对于任何序列 \(\{t_n\} \subset ]0, \tau[\)，\(t_n \to t_0 = 0\)，存在 \(x^0 \in X(0)\) 和一个子序列 \(\{t_{n_k}\}\)，对于该子序列存在 \(x_{n_k} \in X(t_{n_k})\) 使得
  - (i) \(x_{n_k} \to x^0\) 且
  - (ii) \(\liminf_{k \to \infty} \partial_t G(t, x_{n_k}) \ge \partial_t G(0, x^0)\);

- (H4) 在每个属于 \(X(0)\) 的 \(x\) 处，
  \[
  \limsup_{t \searrow 0} \partial_t G(t, x) \le \partial_t G(0, x).
  \]

那么存在 \(x^0 \in X(0)\) 使得

```
\( dg(0) = \lim_{t \searrow 0} \frac{g(t) - g(0)}{t} = \inf_{x \in X(0)} \partial_t G(0, x) = \partial_t G(0, x^0). \) (5.5)
```

当 \(X(0)\) 是单子集 \(\{x_0\}\) 时，\(dg(0) = \partial_t G(0, x_0)\)。

### **注释 5.1.**

在文献中，条件 (H3)(i) 被称为集合值函数的序列半连续性。它可以用上 Painlevé–Kuratowski 极限的概念以更优美的方式表达：给定一个序列 \(\{t_n\}\)，使得当 \(n \to \infty\) 时 \(t_n \searrow 0\)，

```
\(\text{Lim sup}_{t_n \searrow 0} X(t_n) \stackrel{\text{def}}{=} \left\{ x \in X : \liminf_{t_n \searrow 0} d_{X(t_n)}(x) = 0 \right\}\) (5.6)
```





（例如，参见 J.-P. AUBIN 和 H. FRANKOWSKA [1, Dfn. 1.1.1 及脚注，第 17 页] 和 R. T. ROCKAFELLAR 和 R. J.-B. WETS [1]）。条件 (H3) (i) 等价于以下条件：

\(\forall \{t_n\} \text{ such that } t_n \searrow 0, \quad X(0) \cap \limsup_{t_n \searrow 0} X(t_n) \neq \varnothing. \quad (5.7)\)

确实，如果条件 (H3) (i) 得到验证，那么对于 \(x_0 \in X(0)\) 和子序列

\(0 \le d_{X(t_{n_k})}(x_0) \le \|x_0 - x_{n_k}\| \to 0 \implies \liminf_{k \to \infty} d_{X(t_{n_k})}(x_0) = 0\)
\(\implies x_0 \in \limsup_{k \to \infty} X(t_{n_k}).\)

反之，如果 \(x_0 \in X(0) \cap \limsup_{t_n \searrow 0} X(t_n)\),

\(\exists \{t_{n_k}\} \text{ such that } \lim_{k \to \infty} d_{X(t_{n_k})}(x_0) = \liminf_{t_n \searrow 0} d_{X(t_n)}(x_0) = 0.\)

因此，对于每个 \(k\)，存在 \(k' \ge k\) 使得

\(d_{X(t_{n_{k'}})}(x_0) < 1/k \text{ and } \exists x_{n_{k'}} \text{ such that } \|x_0 - x_{n_{k'}}\| - d_{X(t_{n_{k'}})}(x_0) < 1/k,\)

\(\|x_0 - x_{n_{k'}}\| < 2/k, \text{ and } x_{n_{k'}} \to x_0 \text{ as } k \to \infty.\)

### 注释 5.2.

本定理，特别是性质 (5.5) 的最后部分，扩展了 B. LEMAIRE [1, Thm. 2.1, 第 38 页] 于 1970 年的先前结果，其中假设了集合 X 的序紧性。它还完成并扩展了 J.-P. ZOLÉSIO [1] 于 1979 年的论文中的定理 1 以及 J.-P. ZOLÉSIO [2] 于 1980 年在 NATO 高等研究所提出的关于最小特征值半微分性的特定应用。关于广义梯度框架内的类似定理，读者可参阅 F. H. CLARKE [2, sec. 2.8, 第 85–95 页] 于 1983 年的著作。

**定理 5.1 的证明。** (i) 我们首先建立差商的上界和下界

\(\frac{\Delta g(t)}{t}, \quad \Delta g(t) \stackrel{\text{def}}{=} g(t) - g(0).\)

在 \(X(0)\) 中任选 \(x_0\)，在 \(X(t)\) 中任选 \(x_t\)。那么，根据定义，

\(G(t, x_t) = g(t) \le G(t, x_0),\)
\(-G(0, x_t) \le -g(0) = -G(0, x_0).\)

将上述两个不等式相加得到

\(G(t, x_t) - G(0, x_t) \le \Delta g(t) \le G(t, x_0) - G(0, x_0).\)

根据假设 (H2)，存在 \(\theta_t, 0 < \theta_t < 1\) 和 \(\alpha_t, 0 < \alpha_t < 1\)，使得

\(G(t, x_t) - G(0, x_t) = t \partial_t G(\theta_t t, x_t),\)
\(G(t, x_0) - G(0, x_0) = t \partial_t G(\alpha_t t, x_0),\)

并且通过除以 \(t > 0\),

\(\partial_t G(\theta_t t, x_t) \le \frac{\Delta g(t)}{t} \le \partial_t G(\alpha_t t, x_0). \tag{5.8}\)

(ii) 考虑差商的下极限和上极限:

\(\underline{d}g(0) = \liminf_{t \to 0} \frac{\Delta g(t)}{t}, \quad \overline{d}g(0) = \limsup_{t \to 0} \frac{\Delta g(t)}{t}.\)

存在一个序列 \(\{t_n : 0 < t_n \le \bar{t}\}, t_n \to 0\)，使得

\(\lim_{n \to \infty} \frac{\Delta g(t_n)}{t_n} = \underline{d}g(0).\)

根据假设 (H3)，存在 \(x^0 \in X(0)\) 和 \(\{t_n\}\) 的一个子序列 \(\{t_{n_k}\}\)，对于该子序列存在 \(x_{n_k} \in X(t_{n_k})\) 使得 \(x_{n_k} \to x^0\) 在 \(\mathcal{T}_X\) 中且

\(\liminf_{k \to \infty} \partial_t G(t, x_{n_k}) \ge \partial_t G(0, x^0).\)

因此，从估计 (5.8) 的第一部分，对于 \(t = t_{n_k}\)，我们有

\(\partial_t G(\theta_{t_{n_k}} t_{n_k}, x_{n_k}) \le \frac{\Delta g(t_{n_k})}{t_{n_k}}\)

和

\(\partial_t G(0, x^0) \le \liminf_{k \to \infty} \partial_t G(\theta_{t_{n_k}} t_{n_k}, x_{n_k}) \le \lim_{k \to \infty} \frac{\Delta g(t_{n_k})}{t_{n_k}} = \underline{d}g(0).\)

因此，

\(\exists x^0 \in X(0), \quad \partial_t G(0, x^0) \le \underline{d}g(0),\)

并且

\(\inf_{x \in X(0)} \partial_t G(0, x) \le \partial_t G(0, x^0) \le \underline{d}g(0). \tag{5.9}\)

从 (5.8) 的第二部分和假设 (H4)，我们还得到

\(\forall x \in X(0), \quad \partial_t G(0, x) \ge \overline{d}g(0) \implies \overline{d}g(0) \le \inf_{x \in X(0)} \partial_t G(0, x). \tag{5.10}\)

并且必然

\(\inf_{x \in X(0)} \partial_t G(0, x) = \underline{d}g(0) = \overline{d}g(0) = \inf_{x \in X(0)} \partial_t G(0, x).\)

特别是，从 (5.9) 和 (5.10),

\(\partial_t G(0, x^0) = \underline{d}g(0) = \inf_{x \in X(0)} \partial_t G(0, x)\)

并且 \(x^0\) 是 \(\partial_t G(0, \cdot)\) 的一个极小点。\(\square\)

#### 5.2 参数化二次函数的下确界

给定一个 \(n \times n\) 对称矩阵 \(A\)，一个向量 \(a \in \mathbb{R}^n\)，以及 \(\mathbb{R}^n\) 的一个非空子集 \(E\)，考虑由 \(A\) 和 \(a\) 参数化的下确界，

\(f(A, a) \stackrel{\text{def}}{=} \inf_{x \in E} Ax \cdot x + a \cdot x,\) (5.11)

以及极小点集合

\(X(0) \stackrel{\text{def}}{=} \{x \in E : Ax \cdot x + a \cdot x = f(A, a)\}.\) (5.12)

设 \(B\) 为另一个 \(n \times n\) 对称矩阵，\(b \in \mathbb{R}^n\)，且 \(t \ge 0\)。考虑扰动问题

\(f(A + tB, a + tb) = \inf_{x \in E} [A + tB]x \cdot x + [a + tb] \cdot x\) (5.13)

以及相关的极小点集合

\(X(t) \stackrel{\text{def}}{=} \{x \in E : [A + tB]x \cdot x + [a + tb] \cdot x = f(A + tB, a + tb)\}.\) (5.14)

第一步，使用定理 5.1 来找到半微分的表达式

\(df(A; a, B, b) \stackrel{\text{def}}{=} \lim_{t \searrow 0} \frac{f(A + tB, a + tb) - f(A, a)}{t}\) (5.15)

当极限存在时。第二步，我们证明 \(f\) 是 Lipschitz 连续的，并得出结论 \(f\) 是 Hadamard 半可微的。

### 定理 5.2.

设 \(\text{Sym}_n\) 为所有对称 \(n \times n\) 矩阵构成的向量空间，配备矩阵范数

\(\|A\| \stackrel{\text{def}}{=} \sup_{x \neq 0} \frac{\|Ax\|}{\|x\|}.\)

假设 \(E\) 非空且紧致。

- (i) 函数 \((A, a) \mapsto f(A, a) : \text{Sym}_n \times \mathbb{R}^n \to \mathbb{R}\) 是凹的且 Lipschitz 连续的：
- \(\forall A, B \in \text{Sym}_n, \forall a, b, \quad |f(B, b) - f(A, a)| \le \|B - A\| + \|b - a\|.\)

- (ii) 对于所有 \(A, B \in \text{Sym}_n\) 和 \(a, b \in \mathbb{R}^n\)

\(d_H f(A; a, B, b) \stackrel{\text{def}}{=} \lim_{(W, b) \to (B, b)} \frac{f(A + tW, a + tb) - f(A, a)}{t} = \min_{x \in X(A, a)} Bx \cdot x + b \cdot x = \min_{x \in E(A, a)} x \otimes x : B + b \cdot x,\) (5.16)

其中 \(E(A, a) \stackrel{\text{def}}{=} \{x \in X : Ax \cdot x + a \cdot x = f(A, a)\},\)

\((x \otimes y)_{ij} \stackrel{\text{def}}{=} x_i y_j\) (5.17)

是 $x$ 和 $y$ 的张量积，并且

\(X \cdot Y \stackrel{\text{def}}{=} \sum_{1 \le i,j \le n} X_{ij} Y_{ij} \quad (5.18)\)

是两个矩阵的双内积。（注意 $x \otimes x$ 是一个半正定矩阵，其迹等于 \(\|x\|^2\)。）

- (iii) 设映射 \(\bar{p} \mapsto A(\bar{p}) : \mathbb{R}^k \to \text{Sym}_n\) 和 \(\bar{p} \mapsto \alpha(\bar{p}) : \mathbb{R}^k \to \mathbb{R}^n\) 在 \(\bar{p}\) 处是 Hadamard 半可微的。考虑函数

\(\bar{p} \mapsto \ell(\bar{p}) \stackrel{\text{def}}{=} f(A(\bar{p}), \alpha(\bar{p})) : \mathbb{R}^k \to \mathbb{R}. \quad (5.19)\)

那么对于 \(\tilde{v} \in \mathbb{R}^k\),

\(d_H \ell(\bar{p}; \tilde{v}) = d_H f(A(\bar{p}), \alpha(\bar{p}); d_H A(\bar{p}; \tilde{v}), d_H \alpha(\bar{p}; \tilde{v}))\)
\(= \min_{x \in E(A(\bar{p}), \alpha(\bar{p}))} x \otimes x : d_H A(\bar{p}; \tilde{v}) + x \cdot d_H \alpha(\bar{p}; \tilde{v}).\)

### 注释 5.3.

公式 (5.16) 对 $f(A,a)$ 的不可微性给出了完整描述。当 $E(A,a)$ 不是单元素集时，随着方向 $(B,b)$ 的变化，$E(A,a)$ 中实现 \(B \cdot x + b \cdot x\) 下确界的对会发生变化，从而导致映射 \((B,b) \mapsto d_H f(A,a; B,b)\) 的非线性。

### 注释 5.4.

该定理对上确界也成立，只需做相应的明显修改。结论中的凹性变为凸性，极小值变为极大值。

证明。(i) 对于所有 \(\alpha, 0 < \alpha < 1, (A,a), (B,b)\)，以及 \(x \in E\),

\([\alpha A + (1-\alpha)B]x \cdot x + [\alpha a + (1-\alpha)b] \cdot x\)
\(= \alpha [Ax \cdot x + a \cdot x] + (1-\alpha) [Bx \cdot x + b \cdot x]\)
\(\ge \alpha \inf_{x \in E} [Ax \cdot x + a \cdot x] + (1-\alpha) \inf_{x \in E} [Bx \cdot x + b \cdot x]\)
\(\Rightarrow f(\alpha A + (1-\alpha)B, \alpha a + (1-\alpha)b) \ge \alpha f(A,a) + (1-\alpha) f(B,b)\)

并且该函数是凹的。对于 \((A,a)\) 和 \((B,b)\),

\(Ax \cdot x + a \cdot x = (A-B)x \cdot x + (a-b)x + Bx \cdot x + b \cdot x\)
\(\Rightarrow Ax \cdot x + a \cdot x \ge -\|A-B\|\|x\|^2 - \|a-b\|\|x\| + Bx \cdot x + b \cdot x\)
\(\Rightarrow \inf_{x \in E} Ax \cdot x + a \cdot x \ge -c^2 \|A-B\| - c\|a-b\| + \inf_{x \in E} Bx \cdot x + b \cdot x\)
\(\Rightarrow f(B,b) - f(A,a) \le c^2 \|A-B\| + c\|a-b\|,\)

因为紧致集合 \(E\) 中元素的范数被某个常数 \(c\) 所界定。通过交换 \((A,a)\) 和 \((B,b)\) 的角色，我们得到 \(f(A,a) - f(B,b) \le c^2 \|A-B\| + c\|a-b\|\) 和 \(|f(B,b) - f(A,a)| \le c^2 \|A-B\| + c\|a-b\|.\)





(ii) 我们只需证明

\[
df(A,a;B,b) = \min_{x \in E(A,a)} Bx \cdot x + b \cdot x. \tag{5.20}
\]

Then, from the Lipschitz continuity of \(f(A,a)\) (see Theorem 3.5 in Chapter 3),

\[
d_H f(A,a;B,b) = \min_{x \in E(A,a)} Bx \cdot x + b \cdot x.
\]

So, choose \(X = E\) and the function

\[
G(t,x) \stackrel{\text{def}}{=} [A + tB]x \cdot x + [a + tb] \cdot x, \quad \partial_t G(t,x) = Bx \cdot x + b \cdot x, \tag{5.21}
\]
\[
g(t) = f(A + tB, a + tb) \tag{5.22}
\]

and check the assumptions of Theorem 5.1. Assumption (H1) is verified by the Weierstrass theorem since the function \(G(t,x)\) is continuous on \(x\) and \(X = E\) is compact. Since \(\partial_t G(t,x) = Bx \cdot x + b \cdot x\) is independent of \(t\), assumptions (H2) and (H4) are verified. For any sequence \(\{t_n\}, t_n \to 0\), pick arbitrary points \(x_n \in X(t_n)\). Finally, since \(X\) is compact and \(X(t_n) \subset X\), there exists a subsequence \(\{x_{n_k}\}\) and a point \(x_0 \in X\) such that \(x_{n_k} \to x_0\) and \(t_{n_k} \to 0\). In particular, (H3) (ii) is verified since \(Bx_{n_k} \cdot x_{n_k} + b \cdot x_{n_k} \to Bx_0 \cdot x_0 + b \cdot x_0\). It remains to show that \(x_0 \in X(0)\). For each \(k\) and any \(x^0 \in X(0)\),

\[
\begin{aligned}
f(A + t_{n_k}B, a + t_{n_k}b) &= [A + t_{n_k}B]x_{n_k} \cdot x_{n_k} + [a + t_{n_k}b] \cdot x_{n_k} \\
&\le [A + t_{n_k}B]x^0 \cdot x^0 + [a + t_{n_k}b] \cdot x^0.
\end{aligned}
\]

By going to the limit,

\[
\begin{aligned}
Ax_0 \cdot x_0 + a \cdot x_0
&= \lim_{k \to \infty} [A + t_{n_k}B]x_{n_k} \cdot x_{n_k} + [a + t_{n_k}b] \cdot x_{n_k} \\
&\le \lim_{k \to \infty} [A + t_{n_k}B]x^0 \cdot x^0 + [a + t_{n_k}b] \cdot x^0 = Ax^0 \cdot x^0 + a \cdot x^0 = f(A,a) \\
&\Rightarrow \exists x_0 \in X, \text{ such that } Ax_0 \cdot x_0 + a \cdot x_0 \le f(A,a).
\end{aligned}
\]

As \(f(A,a)\) is the infimum, \(x_0 \in X(0)\) and the conclusions of Theorem 5.1 apply.

(iii) The formula follows from the chain rule for Hadamard semidifferentiable functions of Theorem 5.2.

Theorem 5.2 assumes that the set \(E\) is compact, but its conclusions hold under other sets of assumptions. As a second example involving a quadratic function over \(\mathbb{R}^n\), we shall need the following result that anticipates on Chapter 5.

## Lemma 5.1.

Let \(A\) be an \(n \times n\) positive definite matrix and \(a \in \mathbb{R}^n\). The problem

\[
\inf_{x \in \mathbb{R}^n} q(x), \quad q(x) \stackrel{\text{def}}{=} Ax \cdot x + a \cdot x \tag{5.23}
\]

has a unique minimizer \(\hat{x}\) that is the solution of the equation

\[
2A\hat{x} + a = 0. \tag{5.24}
\]

Proof. From Chapter 2, \(q\) has the growth property in \(\mathbb{R}^n\) from Lemma 5.1 and Example 5.8. So, it has a nonempty lower section in \(\mathbb{R}^n\) by Theorem 5.4. Finally, since \(q\) is continuous as a polynomial function and \(U = \mathbb{R}^n\) is closed, there exists a minimizer \(x\) by Theorem 5.3. By Taylor's theorem (Theorem 2.6) applied to the function \(g(t) = q(\hat{x} + t(x - \hat{x}))\), \(x \in \mathbb{R}^n\), there exists \(\alpha \in ]0, 1[\) such that \(g(1) = g(0) + g'(0) + \frac{1}{2}g''(\alpha)\). But \(g'(0) = (2A\hat{x} + a) \cdot (x - \hat{x})\) and \(g''(\alpha) = 2A(x - \hat{x}) \cdot (x - \hat{x})\). Therefore,

\[
q(x) = q(\hat{x}) + (2A\hat{x} + a) \cdot (x - \hat{x}) + A(x - \hat{x}) \cdot (x - \hat{x}).
\]

In particular, for all \(t > 0\),

\[
0 \le q(\hat{x} \pm t(x - \hat{x})) - q(\hat{x}) = \pm t(2A\hat{x} + a) \cdot (x - \hat{x}) + t^2 A(x - \hat{x}) \cdot (x - \hat{x})
\]

\[
\Rightarrow 0 \le \frac{q(\hat{x} \pm t(x - \hat{x})) - q(\hat{x})}{t} = \pm (2A\hat{x} + a) \cdot (x - \hat{x}) + tA(x - \hat{x}) \cdot (x - \hat{x}).
\]

By letting \(t\) go to zero, \(\pm (2A\hat{x} + a) \cdot (x - \hat{x}) \ge 0\) and hence \((2A\hat{x} + a) \cdot (x - \hat{x}) = 0\) for all \(x \in \mathbb{R}^n\). Thus, \(2A\hat{x} + a = 0\). Since \(A\) is positive definite, the solution \(\hat{x} = -\frac{1}{2}A^{-1}a\) is unique.

## Theorem 5.3.

Assume that \(A\) is a symmetric \(n \times n\) positive definite matrix.

- (i) There exists \(r > 0\) such that the map \((A', a') \mapsto f(A', a'): B_r(A) \times B_r(a) \to \mathbb{R}\) is well defined, concave, and Lipschitzian.

- (ii) The function \(f\) is Hadamard differentiable at \((A, a)\). For all \(B \in \mathrm{Sym}_n\) and \(b \in \mathbb{R}^n\),

\[
d_H f(A, a; B, b) \stackrel{\text{def}}{=} \lim_{\substack{(W,u) \to (B,b) \\ t \downarrow 0}} \frac{f(A + tW, a + tu) - f(A, a)}{t}
\]

\[
= B x_0 \cdot x_0 + b \cdot x_0, \tag{5.25}
\]

where \(x_0 \in \mathbb{R}^n\) is the unique solution of the equation \(2Ax_0 + a = 0\).

- (iii) Let the maps \(\bar{p} \mapsto (A_{\bar{p}}, a_{\bar{p}}): \mathbb{R}^k \to \mathrm{Sym}_n\), and \(\bar{p} \mapsto a_{\bar{p}}(\bar{p}): \mathbb{R}^k \to \mathbb{R}^n\) be Hadamard semi-differentiable at \(\bar{p}\) and assume that \(A_{\bar{p}}(\bar{p})\) is positive definite. Consider the function

\[
\bar{p} \mapsto \ell(\bar{p}) \stackrel{\text{def}}{=} f(A(\bar{p}), a(\bar{p})): \mathbb{R}^k \to \mathbb{R}. \tag{5.26}
\]

Then for \(\bar{v} \in \mathbb{R}^k\),

\[
d_H \ell(\bar{p}; \bar{v}) = d_H f(A(\bar{p}), a(\bar{p}); d_H A(\bar{p}; \bar{v}), d_H a(\bar{p}; \bar{v}))
\]

\[
= d_H A(\bar{p}; \bar{v}) x_0 \cdot x_0 + d_H a(\bar{p}; \bar{v}) \cdot x_0,
\]

where \(x_0 \in \mathbb{R}^n\) is the unique solution of the equation \(2A(\bar{p})x_0 + a(\bar{p}) = 0\).

Proof. The proof is similar to the one of Theorem 5.2 with the following changes. Since \(A\) is positive definite, there exists \(\alpha > 0\) such that for all \(x \in \mathbb{R}^n\), \(Ax \cdot x \ge \alpha \|x\|^2\). Therefore, for \(A' \in \mathrm{Sym}_n\),

\[
\begin{aligned}
A'x \cdot x &= Ax \cdot x + (A' - A)x \cdot x \\
&\Rightarrow A'x \cdot x \ge Ax \cdot x - \|A' - A\| \|x\|^2 \ge (\alpha - \|A' - A\|) \|x\|^2 > (\alpha / 2) \|x\|^2
\end{aligned}
\]

for all \(A'\) such that \(\|A' - A\| < \alpha/2\), that is, for all \(A'\) in the ball \(B_{\alpha/2}(A)\) of radius \(\alpha/2\) in \(A\). So, for all \(A' \in B_{\alpha/2}(A)\) and \(a' \in \mathbb{R}^n\), the infimum of the quadratic function \(A'x \cdot x + a' \cdot x\) has a unique minimizer \(x' \in \mathbb{R}^n\) that is the unique solution of \(2A'x + a' = 0\). So the map \((A', a') \mapsto f(A', a') : B_{\alpha/2}(A) \times \mathbb{R}^n \to \mathbb{R}\) is well defined. Moreover, for all \(a' \in B_{\alpha/2}(a)\),

\[
\begin{aligned}
2\alpha \|x'\|^2 &\le 2A'x' \cdot x' = -a' \cdot x' \le \|a'\| \|x'\| \\
\Rightarrow \|x'\| &\le \frac{1}{2\alpha} \|a'\| \le \frac{1}{2\alpha} (\|a\| + \|a - a'\|) < k \stackrel{\text{def}}{=} \frac{1}{2\alpha} \left( \|a\| + \frac{\alpha}{2} \right). \tag{5.27}
\end{aligned}
\]

Define \(X = \mathbb{R}^n\) and \(G(t,x) = [A + tB]x \cdot x + [a + tb] \cdot x\), where \(\tau > 0\) is chosen such that \(\tau \|B\| < \alpha/2\) in order to have \(A + tB \in B_{\alpha/2}(A)\) for all \(t, 0 \le t \le \tau\). As a result, \(X(t) = \{x_t\}\) is a singleton, the unique solution of the equation \(2[A + tB]x + [a + tb] = 0\).

- (i) For all \(\alpha, 0 < \alpha < 1\), \((A_1, a_1)\), \((A_2, a_2)\), and \(x \in E\),

\[
\begin{aligned}
[\alpha A_1 + (1 - \alpha)A_2]x \cdot x + [\alpha a_1 + (1 - \alpha)a_2] \cdot x \\
&= \alpha [A_1 x \cdot x + a_1 \cdot x] + (1 - \alpha) [A_2 x \cdot x + a_2 \cdot x] \\
&\ge \alpha \inf_{x \in E} [A_1 x \cdot x + a_1 \cdot x] + (1 - \alpha) \inf_{x \in E} [A_2 x \cdot x + a_2 \cdot x] \\
&\Rightarrow f(\alpha(A_1, a_1) + (1 - \alpha)(A_2, a_2)) \ge \alpha f(A_1, a_1) + (1 - \alpha) f(A_2, a_2)
\end{aligned}
\]

and the function is concave.

For \((B, b)\) and \((C, c)\) in \(B_{\alpha/2}(A) \times B_{\alpha/2}(a)\),

\[
\begin{aligned}
Bx \cdot x + b \cdot x &= (B - C)x \cdot x + (b - c) \cdot x + Cx \cdot x + c \cdot x \\
\Rightarrow Bx \cdot x + b \cdot x &\ge - \|B - C\| \|x\|^2 - \|b - c\| \|x\| + Cx \cdot x + c \cdot x \\
\Rightarrow Bx \cdot x + b \cdot x &\ge - \|B - C\| \|x\|^2 - \|b - c\| \|x\| + \inf_{x \in E} Cx \cdot x + c \cdot x.
\end{aligned}
\]

If \(x_B\) is the minimizing element for the infimum \(f(B, b)\), then

\[
\begin{aligned}
f(B, b) &= Bx_B \cdot x_B + b \cdot x_B \ge - \|B - C\| \|x_B\|^2 - \|b - c\| \|x_B\| + \inf_{x \in E} Cx \cdot x + c \cdot x \\
\Rightarrow f(C, c) - f(B, b) &\le \|x_B\|^2 \|B - C\| + \|x_B\| \|b - c\|.
\end{aligned}
\]

But from (5.27), \(\|x_B\| < k\) and

\[
f(C, c) - f(B, b) \le k^2 \|B - C\| + k \|b - c\|.
\]

By interchanging the roles of \((B, b)\) and \((C, c)\), we get \(f(B, b) - f(C, c) \le k^2 \|B - C\| + k \|c - b\|\) and \(|f(B, b) - f(C, c)| \le k^2 \|B - C\| + k \|c - b\|\).

- (ii) The proof is the same as the one of Theorem 5.2 by observing that all the \(X(t)\)'s, \(0 \le t \le \tau\), are contained in the compact ball \(\overline{B}_k(0)\). In addition, \(d_H f(A, a; B, b)\) is linear in \((B, b)\) since \(X(0)\) is a singleton. So \(f\) is Hadamard and Fréchet differentiable in \((A, a)\).

- (iii) The formula follows from the chain rule for Hadamard semidifferentiable functions of Theorem 3.4.





### 6 半可微性与可微性总结

本节总结了本章中介绍的各种半微分和微分。基本概念是半微分 \(df(x; v)\) 和更强的阿达马半微分 \(d_H f(x; v)\)，后者起着核心作用，因为经典微积分的法则对该类函数仍然有效。对 \(v\) 具有线性性时，分别得到加托微分和阿达马微分，以及梯度的概念。

![](img/5414775b3c1dab235750c9da1042cf00_161_0.png)

阿达马半可微性具有等价的路径几何刻画。

![](img/5414775b3c1dab235750c9da1042cf00_161_1.png)

阿达马可微性与弗雷谢可微性一致，并且也具有等价的路径几何刻画。

![](img/5414775b3c1dab235750c9da1042cf00_161_2.png)

上述概念足以解决大多数实际感兴趣的问题。

对于任意函数 \(f : \mathbb{R}^n \to \overline{\mathbb{R}}, \text{dom } f \neq \emptyset\)，将极限替换为下极限和上极限（两者均可取 \(+\infty\) 或 \(-\infty\)），每个半微分都分裂为两个。

$$\underline{d} f(x; v) \stackrel{\text{def}}{=} \liminf_{\substack{\lambda \searrow 0 \\ t \searrow 0}} \frac{f(x+tv) - f(x)}{t}$$
迪尼下半微分
在 \(x \in \text{dom } f\) 处沿方向 \(v\)

$$\underline{d}_H f(x; v) \stackrel{\text{def}}{=} \liminf_{\substack{\lambda \searrow 0 \\ w \to v}} \frac{f(x+tw) - f(x)}{t}$$
阿达马下半微分
在 \(x \in \text{dom } f\) 处沿方向 \(v\)

$$\overline{d} f(x; v) \stackrel{\text{def}}{=} \limsup_{\substack{\lambda \searrow 0 \\ t \searrow 0}} \frac{f(x+tv) - f(x)}{t}$$
迪尼上半微分
在 \(x \in \text{dom } f\) 处沿方向 \(v\)

$$\overline{d}_H f(x; v) \stackrel{\text{def}}{=} \limsup_{\substack{\lambda \searrow 0 \\ w \to v}} \frac{f(x+tw) - f(x)}{t}$$
阿达马上半微分
在 \(x \in \text{dom } f\) 处沿方向 \(v\)

$$\underline{d}_H f(x; v) \leqslant \underline{d} f(x; v) \leqslant \overline{d} f(x; v) \leqslant \overline{d}_H f(x; v).$$

接下来的两个概念要求函数 \(f : \mathbb{R}^n \to \overline{\mathbb{R}}\) 不仅在点 \(x \in \text{dom } f\) 处有限，而且在 \(f\) 的某个邻域 \(V(x)\) 内也有限，以便使 \(f(y+tv) - f(y)\) 形式的项有意义，即 \(y \in \text{int}(\text{dom } f)\)。

$$\underline{d}_C f(x; v) \stackrel{\text{def}}{=} \liminf_{\substack{\lambda \searrow 0 \\ y \to x \\ y \in V(x)}} \frac{f(y+tv) - f(y)}{t}$$
克拉克下半微分
在 \(x \in \text{dom } f\) 处沿方向 \(v\)

$$\overline{d}_C f(x; v) \stackrel{\text{def}}{=} \limsup_{\substack{\lambda \searrow 0 \\ y \to x \\ y \in V(x)}} \frac{f(y+tv) - f(y)}{t}$$
克拉克上半微分
在 \(x \in \text{dom } f\) 处沿方向 \(v\)

当 \(f\) 在 \(x \in \text{dom } f\) 处是 Lipschitz 连续时，六个下/上半微分是有限的，并且

$$\underline{d}_C f(x; v) \leqslant \underline{d}_H f(x; v) \leqslant \underline{d} f(x; v) \leqslant \overline{d} f(x; v) \leqslant \overline{d}_H f(x; v) \leqslant \overline{d}_C f(x; v).$$

最后，我们还包含了方向导数的中间概念：

$$\lim_{t \to 0} \frac{f(x+tv) - f(x)}{t}$$
\(f\) 在 \(x\) 处沿方向 \(v\) 有导数

这意义有限，因为它掩盖了更基本的半微分概念，而且还不是加托微分。

### 7 练习

### 练习 7.1。
证明函数（见图 3.10）

$$f(x, y) \stackrel{\text{def}}{=} \begin{cases} \frac{xy^2}{x^2 + y^4}, & \text{if } x \neq 0 \\ 0, & \text{if } x = 0 \end{cases}$$

![](img/5414775b3c1dab235750c9da1042cf00_163_0.png)

图 3.10. 练习 7.1 的函数。

在 $(x, y) = (0, 0)$ 处是方向可微的，但在 $(x, y) = (0, 0)$ 处既不是加托可微也不是连续的。注意以下性质：

$x < 0 \Rightarrow f(x, y) \le 0 \quad \text{and} \quad x > 0 \Rightarrow f(x, y) \ge 0$  
$f(-x, -y) = -f(x, y) \quad \text{and} \quad f(x, -y) = f(x, y).$

### 练习 7.2。

设 $A : \mathbb{R}^n \to \mathbb{R}^n$ 为线性算子（或一个 $n \times n$ 矩阵），$b \in \mathbb{R}^n$（或一个 $n$ 维向量）。定义  
$f(x) \stackrel{\text{def}}{=} \frac{1}{2}(Ax) \cdot x + b \cdot x, \quad x \in \mathbb{R}^n.$

- (i) 计算 $df(x; v)$（或梯度 $\nabla f(x)$）以及 $d^2 f(x; v; w)$（或黑森矩阵 $Hf(x)$）。  
- (ii) 给出关于 $A, b$ 使 $f$ 为凸函数的必要充分条件。  
- (iii) 给出关于 $A, b$ 使 $f$ 为严格凸函数的必要充分条件。  
- (iv) 与以下矩阵和向量关联的函数 $f$ 是否为凸函数？  
- (a) $A = \begin{bmatrix} 3 & 1 \\ -1 & 2 \end{bmatrix}, b = \begin{bmatrix} -2 \\ 1 \end{bmatrix}$，以及 (b) $A = \begin{bmatrix} 2 & 4 \\ 4 & 1 \end{bmatrix}, b = \begin{bmatrix} 1 \\ 1 \end{bmatrix}$。

### 练习 7.3。

设 $f(x) = |x|^n, x \in \mathbb{R}, n \ge 1$ 为整数。

- (i) 确定使 $f$ 在 $\mathbb{R}$ 上可微的 $n$ 值。
- (ii) 给出 $f$ 在 $x=0$ 处的方向导数作为 $n \ge 1$ 的函数（如果存在）。否则，给出半微分。
- (iii) 确定使 $f$ 在 $\mathbb{R}$ 上为凸函数的 $n \ge 1$ 值。

### 练习 7.4。

给定整数 $n \ge 1$，定义函数 $f : \mathbb{R}^n \to \mathbb{R}$：

$f(x) \stackrel{\text{def}}{=} \sum_{i=1}^n |x_i|.$

- (i) 证明函数 $f$ 在 $\mathbb{R}^n$ 上是凸的且是 Lipschitz 连续的，并给出其半微分 $df(x; u)$ 的表达式。
- (ii) 对于 $n=2$，在点 $x = (1, 1), (0, 1), (1, 0), (0, 0)$ 处计算 $df(x; u)$ 作为 $v = (v_1, v_2)$ 的函数。在哪些情况下 $f$ 是加托可微的？

### 练习 7.5。

证明函数 $f(x) = \sin x + (1 + x)^2$ 在区间 $[0, 1]$ 上是凸的。

![](img/5414775b3c1dab235750c9da1042cf00_165_0.png)

## 第 4 章
最优性条件

### 1 引言

本章介绍了若干一般最优性条件，以刻画关于 $\mathbb{R}^n$ 的子集 $U$ 上半可微或可微目标函数 $f$ 的局部极小值和全局极小值。首先考虑无约束可微情况，包括对称矩阵的最小特征值和最大特征值等几个示例。最后一个示例用于说明关于参数的下确界半可微性的一般定理。然后分别考虑凸 $U$ 和任意 $U$ 的情况。当 $U$ 和 $f$ 都是凸的时，给出必要充分的最优性条件。当 $U$ 为任意集时，需要引入可行方向的切触锥来局部近似 $U$，并得到一个必要的最优性条件。需要一些关于锥和对偶锥的技术结果。将给出由有限个仿射函数约束所指定的集合 $U$ 的对偶锥的刻画。它们将在第 5 章中用于处理等式约束（拉格朗日乘数定理）、不等式约束（卡鲁什-库恩-塔克定理）以及混合锥。

本章结构如下。第 2 节专门讨论 $C^2$ 类目标函数的无约束情况，包含几个示例。特别关注对称矩阵最小特征值和最大特征值的通用示例。当特征值不是单重时，利用第 3 章第 5 节的定理 5.2，给出了其关于参数的半微分的显式表达式。

对于抽象约束集 $U$，我们分两步进行，同时将目标函数的可微性放宽为第 3 章中引入的半可微性形式之一。首先在第 3 节中考虑凸 $U$ 的情况。第 3.2 节给出了凸加托可微目标函数的必要充分条件，第 3.3 节给出了半可微目标函数的条件。最后，第 3.4 节利用下半可微性给出了任意凸函数的必要充分条件。

为处理任意 $U$ 的情况做准备，第 4 节引入了可行方向的概念，即 $U$ 的半切线，它们生成 $U$ 的切触锥。这些锥的性质在第 4.2 节和第 4.3 节中进行研究。第 5 节引入了正交性、转置和对偶锥的概念。





第6节给出了针对任意集合U的目标函数上Hadamard半微分的必要最优性条件。它也可以表示为可行方向切触锥到与目标函数相关的锥的包含形式。该最优性条件导出了第6.2节中这些锥的对偶上的对偶必要最优性条件。它将在第5章中用于可微情况以及凸情况。第7节专门针对由线性等式或不等式约束指定的集合，对于这些集合，切触锥及其对偶的完备刻画是可得的。对偶锥用拉格朗日乘数给出。这被应用于线性规划问题以及Farkas引理的推广。在此节点，引入了拉格朗日函数及其与两人零和博弈以及第2章中Fenchel原问题和对偶问题的联系。构造和结果在7.6节中扩展到二次规划问题，在7.7节中扩展到Fréchet可微目标函数。既考虑了凸二次目标函数，也考虑了非凸二次目标函数。为结束本章，第8节非常简要地概括了另一种观点：通过非单值而是集值函数的次微分来刻画极小化点。

### 2 无约束可微优化

所谓无约束，是指极小化点出现在U的内部点（即，由U指定的“约束”不活跃）。在这种情况下，仅涉及函数及其导数的局部性质，我们得到了费马法则，即f的梯度在U中对应于局部下确界的点处为零。极小化点可能出现在U边界上的一般情况（即，由U指定的“约束”活跃）将在本章后面研究。必要最优性条件将在第5章中专门应用于由有限个等式和不等式约束刻画的集合U。黑塞矩阵的符号将通过区分最小值、最大值或其他情况来完成局部极值的刻画。

#### 2.1 一些基本结果和示例

本节使用梯度和黑塞矩阵给出了局部和全局极小化点的主要刻画。考虑函数 \(f : \mathbb{R}^n \to \mathbb{R}\) 在 \(\mathbb{R}^n\) 的开放子集 \(U\) 上的下确界 \(\inf f(U)\)。该结果将通过将 \(f\) 替换为 \(-f\) 并考虑下确界 \(\inf -f(U)\) 而应用于上确界 \(\sup f(U)\)。

**定义 2.1.** 设 \(U\)，\(\emptyset \neq U \subset \mathbb{R}^n\)。

- (i) \(f : \mathbb{R}^n \to \mathbb{R}\) 在 U 上有 *全局最小值* 如果

\(\exists x \in U \text{ 使得 } \forall y \in U, \ f(x) \le f(y). \quad (2.1)\)

- (ii) \(f : \mathbb{R}^n \to \mathbb{R}\) 在 U 上有 *局部最小值* 如果存在 \(x \in U\) 和 \(x\) 的一个邻域 \(V(x)\) 使得

\(\forall y \in U \cap V(x), \quad f(x) \le f(y),\) (2.2)

即，\(x\) 是 \(U \cap V(x)\) 上的全局最小值。

下面的定理给出了局部最小值存在的条件。对于二次函数，它们成为必要且充分条件。

### 定理 2.1.

设 \(U, \emptyset \neq U \subset \mathbb{R}^n\) 为开集，且 \(f : \mathbb{R}^n \to \mathbb{R}\) 在 \(U\) 上为 \(C^{(2)}\)。

- (i) 如果 \(f\) 在 \(U\) 上有局部最小值，则 \(\exists x \in U, \quad \nabla f(x) = 0 \quad \text{且} \quad Hf(x) \ge 0.\) (2.3)

- (ii) 如果 \(\exists x \in U \quad \text{使得} \quad \nabla f(x) = 0\) 并且存在 \(x\) 的一个凸邻域 \(V(x) \subset U\) 使得 \(\forall y \in V(x), \quad Hf(y) \ge 0.\) (2.4) 则 \(f\) 在 \(x\) 处有一个最小值，该值在 \(V(x)\) 上是全局的，在 \(U\) 上是局部的。

- (iii) 如果 \(\exists x \in U, \quad \nabla f(x) = 0 \quad \text{且} \quad Hf(x) > 0,\) (2.5) 则 \(x\) 是 \(f\) 在 \(U\) 上的局部极小化点，并且存在 \(x\) 的一个邻域 \(V(x)\)，其中 \(x\) 是 \(f\) 的唯一全局最小值。

**证明.** (i) 如果 \(x\) 是 \(f\) 在 \(U\) 上的局部极小化点，则存在 \(r > 0\) 使得 \(B_r(x) \subset U \quad \text{且} \quad \forall y \in B_r(x), \quad f(y) \ge f(x).\)

对于任意 \(y \in B_r(x)\) 和 \(t \in ]0, 1[\)，\(x + t(y - x) \in B_r(x)\) 且 \(f(x + t(y - x)) \ge f(x).\) (2.6)

考虑新函数 \(g(t) = f(x + t(y - x))\)。对于所有 \(y \in B_r(x)\)，\(|t| < 1\) 且 \(|s| < 1\)，点 \(x + s(y - x)\) 和 \(x + t(y - x)\) 属于 \(B_r(x)\)，且当 \(s \neq t\) 时，
\[
\frac{g(s) - g(t)}{s - t} = \frac{f(x + s(y - x)) - f(x + t(y - x))}{s - t}
\]
\[
= \frac{f(x + t(y - x) + (s - t)(y - x)) - f(x + t(y - x))}{s - t}.
\]

由于 \(f\) 在 \(U\) 上为 \(C^{(1)}\) 类，\(f\) 在 \(x + t(y - x)\) 沿方向 \(y - x\) 的半微分存在，且
\[
 g'(t) = \lim_{(s-t) \to 0, s \neq t} \frac{g(s) - g(t)}{s - t}
\]
\[
= \lim_{(s-t) \to 0, s \neq t} \frac{f(x + t(y - x) + (s - t)(y - x)) - f(x + t(y - x))}{s - t}
\]
\[
= df(x + t(y - x), y - x) = \nabla f(x + t(y - x)) \cdot (y - x).
\]

由于 \(f\) 为 \(C^{(2)}\) 类，通过同样的过程我们得到
\[
g^{(2)}(t) = d^2f(x + t(y - x); y - x; y - x) = Hf(x + t(y - x))(y - x) \cdot (y - x).
\]

因此，由 (2.6) 对于 \(t > 0\)，
\[
\frac{g(t) - g(0)}{t} = \frac{f(x + t(y - x)) - f(x)}{t} \ge 0
\]
\[
\Rightarrow g'(0) = \lim_{t \searrow 0} \frac{g(t) - g(0)}{t} \ge 0 \Rightarrow df(x; y - x) = \nabla f(x) \cdot (y - x) \ge 0
\]
从而
\(\forall y \in B_r(x), \quad \nabla f(x) \cdot (y - x) \ge 0.\)

对于所有 \(v \in \mathbb{R}^n, v \neq 0\)，以及
\(y = x \pm \frac{r}{2} \frac{v}{\|v\|} \in B_r(x) \Rightarrow \pm \frac{r}{2\|v\|} \nabla f(x) \cdot v \ge 0 \Rightarrow \forall v \in \mathbb{R}^n, \nabla f(x) \cdot v = 0\)
从而 \(\nabla f(x) = 0\)。根据泰勒定理（定理 2.6），对于所有 \(y \in B_r(x)\)，存在 \(\alpha \in ]0, 1[\) 使得
\[
g(1) = g(0) + g'(0) + \frac{1}{2} g^{(2)}(\alpha).
\]
使用表达式
\[
g^{(2)}(\alpha) = d^2f(x + \alpha(y - x); y - x; y - x) = Hf(x + \alpha(y - x))(y - x) \cdot (y - x),
\]
我们得到
\[
f(y) = f(x) + \nabla f(x) \cdot (y - x) + \frac{1}{2} Hf(x + \alpha(y - x))(y - x) \cdot (y - x).
\]
使用 \(B_r(x)\) 上的不等式 \(f(y) \ge f(x)\) 和 \(\nabla f(x) = 0\)，我们得到
\[
\forall y \in B_r(x), \quad Hf(x + \alpha(y - x))(y - x) \cdot (y - x) \ge 0.
\]
对于 \(\mathbb{R}^n\) 中的所有 \(v \neq 0\)，将 \(y = x + rv/(2\|v\|)\) 代入上述不等式得到
\[
\forall 0 \neq v \in \mathbb{R}^n, \quad Hf\left(x + \alpha \frac{r}{2\|v\|} v\right) \frac{v}{\|v\|} \cdot \frac{v}{\|v\|} \ge 0
\]
\[
\Rightarrow \forall v \in \mathbb{R}^n, \quad Hf\left(x + \alpha \frac{r}{2\|v\|} v\right) v \cdot v \ge 0.
\]
由于 \(Hf\) 在 \(x\) 处连续，令 \(r\) 趋于 0，我们得到对于所有 \(v \in \mathbb{R}^n, Hf(x)v \cdot v \ge 0\)，且黑塞矩阵 \(Hf(x)\) 是半正定的。

(ii) 仅需如同部分 (i) 中那样使用泰勒定理（定理 2.6）。对于所有 \(y \in V(x)\)，存在 \(\alpha \in ]0, 1[\) 使得
\[
f(y) = f(x) + \nabla f(x) \cdot (y - x) + \frac{1}{2} Hf(x + \alpha(y - x))(y - x) \cdot (y - x).
\]
但 \(\nabla f(x) = 0\)，并且由于 \(V(x)\) 是凸集，\(x + \alpha(y-x) \in V(x)\) 且根据假设，\(Hf(x + \alpha(y-x)) \ge 0\) 是半正定的。这得出
\[
f(y) \ge f(x), \quad \forall y \in V(x) \subset U.
\]
点 \(x \in U\) 是 \(f\) 在 \(V(x)\) 上的全局极小化点，在 \(U\) 上是局部极小化点。

(iii) 确实，如果 \(Hf(x) > 0\)，那么由于 \(f\) 为 \(C^{(2)}\) 类，黑塞矩阵 \(Hf\) 是连续的，并且存在开球 \(B_r(x) \subset U\) 使得
\[
\forall y \in B_r(x), \quad Hf(y) > 0.
\]
由于 \(\nabla f(x) = 0\) 且条件 (2.4) 在 \(B_r(x)\) 上得到验证，\(x\) 是 \(B_r(x)\) 上的全局最小值。此外，对于所有 \(y \in B_r(x)\)，\(y \neq x\)，存在 \(\alpha \in ]0, 1[\) 使得
\[
f(y) = f(x) + \nabla f(x) \cdot (y-x) + \frac{1}{2} Hf(x + \alpha(y-x))(y-x) \cdot (y-x)
\]
\[
\Longrightarrow \forall y \in B_r(x) \text{ 使得 } y \neq x, \quad f(y) > f(x).
\]
这证明了在 \(B_r(x)\) 中的唯一性。

定理 2.1 的条件对于二次函数是必要且充分的。

### 定理 2.2.

考虑二次函数
\[
f(x) \stackrel{\text{def}}{=} \frac{1}{2} A x \cdot x + b \cdot x + c \quad (2.7)
\]
其中 \(A \in \mathbb{R}^n\) 为 \(n \times n\) 对称矩阵，\(c \in \mathbb{R}\)。

- (i) \(f\) 在 \(\mathbb{R}^n\) 上有极小化点当且仅当
\[
\exists x \in \mathbb{R}^n \text{ 使得 } \nabla f(x) = Ax + b = 0 \text{ 且 } A \ge 0. \quad (2.8)
\]

- (ii) \(f\) 在 \(\mathbb{R}^n\) 上存在唯一极小化点当且仅当 \(A > 0\)。

**证明.** (i) 该条件由定理 2.1(i) 是必要的，由定理 2.1(ii) 是充分的，因为在邻域 \(V(x) = \mathbb{R}^n\) 中 \(Hf(x) = A = Hf(x) \ge 0\)。

(ii) 根据部分 (i)，存在极小化点 \(x \in \mathbb{R}^n\) 当且仅当 \(Ax + b = 0\) 且 \(A \ge 0\)。如果 \(A > 0\)，则 \(A \ge 0\)，\(A\) 可逆，并且对于所有 \(b\)，方程 \(Ax + b = 0\) 有唯一解 \(x = -A^{-1}b\)。反之，根据泰勒定理，利用 \(Hf(x) = A\) 这一事实，我们有精确展开式
\[
f(y) - f(x) = \nabla f(x) \cdot (y-x) + \frac{1}{2} A(y-x) \cdot (y-x).
\]
如果 \(x\) 是唯一极小化点，则 \(\nabla f(x) = 0\) 且
\[
\forall y \neq x, \quad 0 < f(y) - f(x) = \nabla f(x) \cdot (y-x) + \frac{1}{2} A(y-x) \cdot (y-x) = \frac{1}{2} A(y-x) \cdot (y-x).
\]
通过选择 \(y = x + z\) 对于任意 \(z \neq 0\)，我们得到
\[
\forall z \neq 0, \quad 0 < f(x+z) - f(x) = \frac{1}{2} Az \cdot z \Rightarrow A > 0.
\]





## Example 2.1.

Consider the function \(x \mapsto f(x) = x_1^2 + x_2^2 - 2x_1x_2 : \mathbb{R}^2 \to \mathbb{R}\). It is continuous on the closed set \(U = \mathbb{R}^2\), but it does not have a bounded lower section. So, to prove existence we must proceed directly. It is readily seen that \(f(x) = (x_1 - x_2)^2 \ge 0\) and that \(0\) is the greatest lower bound of \(f\) on \(\mathbb{R}^2\) that is achieved on the set of points

\[
M(f) = \{(x_1, x_2) : x_1 = x_2\}.
\]

We now recover that result directly from part (iii) of the previous theorem. \(f\) is \(C^2(\mathbb{R}^2)\) since \(f\) is a polynomial function. Its gradient and Hessian matrix are

\[
\nabla f(x) = \left( \frac{\partial f}{\partial x_1}(x), \frac{\partial f}{\partial x_2}(x) \right) = (2x_1 - 2x_2, 2x_2 - 2x_1)
\]

\[
Hf(x) = \begin{bmatrix} \frac{\partial^2 f}{\partial x_1^2}(x) & \frac{\partial^2 f}{\partial x_2 \partial x_1}(x) \\ \frac{\partial^2 f}{\partial x_1 \partial x_2}(x) & \frac{\partial^2 f}{\partial x_2^2}(x) \end{bmatrix} = \begin{bmatrix} 2 & -2 \\ -2 & 2 \end{bmatrix}.
\]

The gradient is zero at the points

\[
2x_1 - 2x_2 = 0 \text{ and } 2x_2 - 2x_1 = 0 \Rightarrow x_1 = x_2.
\]

The Hessian matrix is constant and positive semidefinite:

\[
\begin{pmatrix} 2 & -2 \\ -2 & 2 \end{pmatrix} \begin{bmatrix} v_1 \\ v_2 \end{bmatrix} \cdot \begin{bmatrix} v_1 \\ v_2 \end{bmatrix} = 2(v_1 - v_2)v_1 - 2(v_1 - v_2)v_2 = 2(v_1 - v_2)^2 \ge 0.
\]

Therefore, \(Hf(x) \succeq 0\) for all \(x \in \mathbb{R}^2\). By Theorem 2.1(ii) with \(V(x) = \mathbb{R}^2\), each point of \(M(f)\) is a global minimizer of \(f\) on \(\mathbb{R}^2\). This result can also be obtained directly from Theorem 2.2(i).

## Example 2.2.

Consider the function \(f : \mathbb{R}^2 \to \mathbb{R}\):

\[
f(x_1, x_2) \stackrel{\text{def}}{=} 16x_1^2 + (x_2 - 4)^2.
\]

It is \(C^2(\mathbb{R}^2)\) since it is polynomial and \(U = \mathbb{R}^2\) is closed. It also has a bounded lower section. Choosing \(f(0, 3) = 1\),

\[
(0, 3) \in F_1 \stackrel{\text{def}}{=} \{(x_1, x_2) \in \mathbb{R}^2 : 16x_1^2 + (x_2 - 4)^2 \le 1\} \neq \varnothing
\]

\[
\Rightarrow 4|x_1| \le 1 \text{ and } |x_2 - 4| \le 1 \Rightarrow |x_1| \le 1/4 \text{ and } |x_2| \le 5.
\]

So there are global minimizers on \(\mathbb{R}^2\). Compute

\[
\nabla f(x) = (32x_1, 2(x_2 - 4)) \text{ and } Hf(x) = \begin{bmatrix} 32 & 0 \\ 0 & 2 \end{bmatrix}.
\]

The Hessian matrix is constant positive definite. The gradient is zero for \(x_1 = 0\) and \(x_2 = 4\). So the global minimizer \(x = (0, 4)\) is unique by Theorem 2.2(ii).

## Example 2.3 (Rosenbrock Function [H. H. ROSENBROCK [1] function]).

Consider the nonconvex function (see Figure 4.1)

\[
(x_1,x_2) \mapsto f(x_1,x_2) \stackrel{\text{def}}{=} 100(x_2-x_1^2)^2+(1-x_1)^2 : \mathbb{R}^2 \to \mathbb{R}.
\]

The interest in this example is the occurrence of a steep narrow canyon along the parabola \(x_2 = x_1^2\) that creates a challenge for numerical methods.

![](img/5414775b3c1dab235750c9da1042cf00_171_0.png)

**Figure 4.1.** Banana-shaped level sets of the Rosenbrock function at 0.25, 1, 4, 9, 16.

It is of class \(C^{(2)}\) on \(\mathbb{R}^2\) since it is polynomial. It also has a bounded lower section.

To see this consider the lower section

\[
F_1 \stackrel{\text{def}}{=} \{(x_1, x_2) \in \mathbb{R}^2 : 100(x_2 - x_1^2)^2 + (1 - x_1)^2 \le 1\}.
\]

\(F_1 \neq \varnothing\) since \((0, 0) \in F_1\) and for any \((x_1, x_2) \in F_1\),

\[
|1 - x_1| \le 1 \text{ and } 10|x_2 - x_1^2| \le 1 \Rightarrow |x_1| \le 2 \text{ and } 10|x_2| \le 41.
\]

By Theorem 5.3(i) of Chapter 2, there are global minimizers on \(\mathbb{R}^2\). To find them, compute \(\nabla f(x)\) and \(Hf(x)\):

\[
\nabla f(x) = \begin{bmatrix} 200(x_2 - x_1^2)(-2x_1) - 2(1 - x_1) \\ 200(x_2 - x_1^2) \end{bmatrix}
\]

\[
Hf(x) = \begin{bmatrix} -400x_2 + 1200x_1^2 + 2 & -400x_1 \\ -400x_1 & 200 \end{bmatrix}.
\]

The zeros of the gradient are solution of the system

\[
200(x_2 - x_1^2)(-2x_1) - 2(1 - x_1) = 0
\]

\[
200(x_2 - x_1^2) = 0.
\]

From the second identity \(x_2 = x_1^2\) and from the first one (by using \(x_2 = x_1^2\)), \(x_1 = 1\) and we get only the point \((x_1, x_2) = (1, 1)\). Compute \(Hf\) on \((1, 1)\).

\[
Hf(1, 1) = \begin{bmatrix} 802 & -400 \\ -400 & 200 \end{bmatrix}.
\]

and check the positive definiteness of \(Hf(1, 1)\). Indeed

\[
Hf(1, 1)v \cdot v = 802v_1^2 - 800v_1v_2 + 200v_2^2 = 200 \left[ v_2^2 - 4v_1v_2 + \frac{802}{200}v_1^2 \right]
\]

\[
= 200[(v_2 - 2v_1)^2 - 4v_1^2 + 4.01v_1^2] = 200[(v_2 - 2v_1)^2 + 0.01v_1^2] \ge 0.
\]

Therefore, \(Hf(1, 1) \succeq 0\). To show that \(Hf(1, 1) \succ 0\), it remains to show that

\[
Hf(1, 1)v \cdot v = 0 \Rightarrow v = 0.
\]

Here, \(Hf(1, 1)v \cdot v = 0\) implies

\[
(v_2 - 2v_1)^2 = 0 \text{ and } v_1^2 = 0 \Rightarrow v_1 = 0 \text{ and } v_2 = 2v_1 \Rightarrow v = 0.
\]

Finally, \(Hf(1, 1) \succ 0\) and \((1, 1)\) is the unique local minimizer of \(f\). Since we have already established the existence of global minimizers of \(f\) and that the point \((1, 1)\) is the unique point satisfying the conditions \(\nabla f(1, 1) = 0\) and \(Hf(1, 1) \succeq 0\), it is the unique global minimizer of \(f\) on \(\mathbb{R}^2\).

## Example 2.4 (Piecewise polynomial approximation of functions).

This is a simple example of a large system where conditions (2.3) of Theorem 2.1 are difficult to check. Let \(0 = x_0 < x_1 < \cdots < x_i < x_{i+1} < \cdots < x_n = 1\) be a partition of the interval [0,1]. For simplicity, consider the uniform partition \(x_i = x_0 + i/n, 0 \le i \le n\). Denote by \(I_i = [x_{i-1}, x_i]\) the subintervals created by this partition. Denote by \(P^1(I_i)\) the set of all polynomials of order less than or equal to one on \(I_i, 1 \le i \le n\), and by

\[
P_n^1(0, 1) \stackrel{\text{def}}{=} \{f \in C^0([0, 1]) : f(x)|_{I_i} \in P^1(I_i), i = 1, \dots, n\}
\]

the space of continuous functions on [0, 1] that are \(P^1(I_i)\) on each subinterval of the partition \(\{x_i\}\) of [0, 1].

Consider the following approximation problem: find \(p \in P_n^1(0, 1)\) that minimizes

\[
\frac{1}{2} \int_0^1 |p(x) - g(x)|^2 dx
\]

for a large \(n\) (for instance \(n > 1000\)) and a function \(g \in C^0([0, 1])\).

![](img/5414775b3c1dab235750c9da1042cf00_173_0.png)

Figure 4.2. Basis functions \((\phi_0, \dots, \phi_i, \dots, \phi_n)\) of \(P_n^1(0, 1)\).

Associate with \(P_n^1(0, 1)\) the basis functions \((\phi_i)\) associated with each point \(x_i, 0 \le i \le n\), of the partition \(\{I_i\}\) of the interval [0, 1] (see Figure 4.2):

\[
\phi_0(x) \stackrel{\text{def}}{=} \begin{cases} 1 - n(x - x_0), & \text{if } x \in [x_0, x_1] \\ 0, & \text{otherwise} \end{cases}
\]

\[
\phi_i(x) \stackrel{\text{def}}{=} \begin{cases} 1 + n(x - x_i), & \text{if } x \in [x_{i-1}, x_i] \\ 1 - n(x - x_i), & \text{if } x \in [x_i, x_{i+1}] \\ 0, & \text{otherwise} \end{cases}, 1 < i < n,
\]

\[
\phi_n(x) \stackrel{\text{def}}{=} \begin{cases} 1 + n(x - x_n), & \text{if } x \in [x_{n-1}, x_n] \\ 0, & \text{otherwise.} \end{cases}
\]

At any point \(x \in [0, 1]\),

\[
\sum_{i=0}^n \phi_i(x) = 1
\]

and each element \( p \in P_n^1(0, 1) \) can be expressed in the form

\[
p(x) = \sum_{i=0}^n p(x_i)\phi_i(x);
\]

that is, all elements of \( P_n^1(0, 1) \) are of the general form

\[
p(x) = \sum_{i=0}^n p_i \phi_i(x)
\]

for vectors \(\bar{p} = (p_0, ..., p_n) \in \mathbb{R}^{n+1}\). There is a bijection

\[
\bar{p} = (p_0, \dots, p_n) \in \mathbb{R}^{n+1} \mapsto p(x) = \sum_{i=0}^n p_i \phi_i(x) : \mathbb{R}^{n+1} \to P_n^1(0, 1)
\]

\[
p \mapsto (p(x_0),...,p(x_n)) : P_n^1(0, 1) \to \mathbb{R}^{n+1}.
\]

Therefore, the objective function

\[
J(\bar{p}) \stackrel{\text{def}}{=} \frac{1}{2} \int_0^1 \left( \sum_{i=0}^n p_i \phi_i(x) - g(x) \right)^2 \, dx
\]

is defined and continuous on \(\mathbb{R}^{n+1}\). Then for each \( j \),

\[
\frac{\partial J}{\partial p_j}(\bar{p}) = \int_0^1 \left( \sum_{i=0}^n p_i \phi_i(x) - g(x) \right) \phi_j(x) \, dx.
\]

It is easy to check that

\[
\nabla J(\bar{p}) = A\bar{p} - \bar{g} \text{ and } H(\bar{p}) = A,
\]

where the matrix \( A \) is of dimension \( n+1 \) and tridiagonal (that is, the elements of \( A \) are nonzero on the diagonal and on the two adjacent diagonals):

\[
A = \left[ \begin{array}{ c c c c c c c }
a_{0,0} & a_{0,1} & 0 & 0 & 0 & \dots & 0 \\
a_{1,0} & a_{1,1} & a_{1,2} & 0 & \ddots & \dots & 0 \\
0 & a_{2,1} & a_{2,2} & a_{2,3} & \ddots & \dots & 0 \\
0 & \ddots & \ddots & \ddots & \ddots & \ddots & 0 \\
0 & \ddots & \ddots & a_{n-1, n-2} & a_{n-1, n-1} & a_{n-1, n} & \\
0 & 0 & \dots & 0 & a_{n, n-1} & a_{n, n} & 
\end{array} \right].
\]

(2.9)



非零元素由以下表达式给出：

$$a_{0,0} = \int_{x_0}^{x_1} |\phi_0(x)|^2 dx, \quad a_{0,1} = \int_{x_0}^{x_1} \phi_0(x)\phi_1(x) dx,$$
$$a_{i-1,i} = \int_{x_{i-1}}^{x_i} \phi_{i-1}(x)\phi_i(x) dx$$
$$a_{i,i} = \int_{x_{i-1}}^{x_{i+1}} |\phi_i(x)|^2 dx, \quad 1 < i < n,$$
$$a_{i,i+1} = \int_{x_i}^{x_{i+1}} \phi_{i+1}(x)\phi_i(x) dx$$
$$a_{n,n-1} = \int_{x_{n-1}}^{x_n} \phi_{n-1}(x)\phi_n(x) dx, \quad a_{n,n} = \int_{x_{n-1}}^{x_n} |\phi_n(x)|^2 dx.$$

向量 \(\vec{g}\) 的分量为

$$g_0 = \int_{x_0}^{x_1} g(x)\phi_0(x) dx, \quad g_n = \int_{x_{n-1}}^{x_n} g(x)\phi_n(x) dx,$$
$$g_i = \int_{x_{i-1}}^{x_{i+1}} g(x)\phi_i(x) dx, \quad 0 < i < n.$$

大矩阵 (2.9) 的正定性证明留给读者作为练习（参见练习 9.1）。因此，方程 \(A\vec{p} = \vec{g}\) 有唯一解。\(\square\)

### 示例 2.5（伪逆）

给定一个线性映射 \(A : \mathbb{R}^n \to \mathbb{R}^m\)（或一个 \(m \times n\) 矩阵）和一个点 \(c \in \mathbb{R}^m\)，方程

$$Ax = c \tag{2.10}$$

若且仅当 \(c \in \text{Im } A\) 时，方程有解 \(\hat{x} \in \mathbb{R}^n\)。现在考虑极小化问题

$$\inf_{x \in \mathbb{R}^n} f(x), \quad f(x) \stackrel{\text{def}}{=} \|Ax - c\|_{\mathbb{R}^m}^2. \tag{2.11}$$

它是二次的，并且根据定理 2.2(i)，若且仅当存在解 \(\hat{x}\) 时

$$\nabla f(\hat{x}) = 2A^T(A\hat{x} - c) = 0 \quad \text{and} \quad A^T A \succeq 0. \tag{2.12}$$

第二个条件始终成立，因为

$$\forall v \in \mathbb{R}^n, \quad A^T A v \cdot v = \|Av\|_{\mathbb{R}^m}^2 \geq 0$$

并且第一个条件若且仅当成立

$$\exists \hat{x} \text{ such that } (A^T A)\hat{x} = A^T c.$$

由于 \(\text{Im}(A^T A) = \text{Im} A^T\)，该方程始终有解。一般来说，解 \(\hat{x}\) 不唯一，但 \(A\hat{x}\) 是唯一的。如果 \(A\) 是单射的，则 \(n \times n\) 矩阵 \(A^T A\) 可逆，并且存在唯一解 \(\hat{x} = (A^T A)^{-1} A^T c\)。线性映射 \(A^+ = (A^T A)^{-1} A^T : \mathbb{R}^m \to \mathbb{R}^n\) 被称为 \(A\) 的（Moore-Penrose）伪逆或广义逆，且 \(A^+ A = I\)。但是，一般来说，\(f(x) \neq 0\)，即 \(Ax \neq c\)。

另一种方法，即所谓的 Tikhonov 正则化，是考虑某些 \(\epsilon > 0\) 的以下正则化问题：

\(\inf_{x \in \mathbb{R}^n} f(x) + \epsilon \|x\|_2^2, \quad f(x) \stackrel{\text{def}}{=} \|Ax - c\|_2^2.\) (2.13)

它是二次的，并且根据定理 2.2(ii)，若且仅当矩阵 \(A^T A + \epsilon I\) 正定时，存在唯一解 \(\hat{x}_\epsilon\)。这一点得到验证，因为

\(\forall x, \quad (A^T A + \epsilon I)x \cdot x \ge \epsilon \|x\|_2^2.\) (2.14)

因此，以下方程有唯一解 \(\hat{x}_\epsilon\)：

\(\nabla f(\hat{x}_\epsilon) + 2\epsilon \hat{x}_\epsilon = 2 A^T (A \hat{x}_\epsilon - c) + 2\epsilon \hat{x}_\epsilon = 0 \implies x_\epsilon = [A^T A + \epsilon I]^{-1} A^T c.\)

通过将方程 \((A^T A + \epsilon I) \hat{x}_\epsilon = A^T c\) 与 \(\hat{x}_\epsilon\) 取内积，我们得到以下估计：

\(\|A \hat{x}_\epsilon\|^2 + \epsilon \|\hat{x}_\epsilon\|^2 = c \cdot A \hat{x}_\epsilon \le \|c\| \|A \hat{x}_\epsilon\| \implies \|A \hat{x}_\epsilon\| \le \|c\| \text{ and } \epsilon \|\hat{x}_\epsilon\|^2 \le \|c\|^2.\)

因此，存在一个序列 \(\epsilon_n \searrow 0\) 和一个点 \(y \in \mathbb{R}^n\)，使得当 \(n \to \infty\) 时 \(A x_{\epsilon_n} \to A y\) 且 \(\epsilon_n \hat{x}_{\epsilon_n} \to 0\)。回到 \(\hat{x}_{\epsilon_n}\) 的方程，

\(0 = (A^T A + \epsilon_n I) \hat{x}_{\epsilon_n} - A^T c \to A^T A y - A^T c\)

并且 \(y\) 确实是初始极小化问题的解，因为

\(\forall z \in \mathbb{R}^n, \quad \|A \hat{x}_{\epsilon_n} - c\|^2 \le \|A \hat{x}_{\epsilon_n} - c\|^2 + \epsilon_n \|\hat{x}_{\epsilon_n}\|^2 \le \|A z - c\|^2 + \epsilon_n \|z\|^2 \implies \forall z \in \mathbb{R}^n, \quad \|A y - c\|^2 \le \|A z - c\|^2.\)

如果 \([A^T A]^{-1}\) 存在，则当 \(\epsilon\) 趋于零时，\([A^T A + \epsilon I]^{-1} A^T \to A^+\)。

#### 2.2 对称矩阵的最小和最大特征值

设 \(A\) 为一个对称的 \(n \times n\) 矩阵。它的特征值是满足 \(\det[A - \lambda I] = 0\) 的实数 \(\lambda\)。用 \(\sigma(A)\) 表示 \(A\) 的特征值集合。等价地，

\(\lambda \in \sigma(A) \iff \exists x_\lambda \neq 0 \text{ such that } [A - \lambda I] x_\lambda = 0.\) (2.15)

非零解 \(x_\lambda\) 被称为一个 *特征向量*。对应于 \(\lambda \in \sigma(A)\) 的 *特征空间* 定义为

\(E(\lambda) \stackrel{\text{def}}{=} \{x \in \mathbb{R}^n : [A - \lambda I] x = 0\}.\) (2.16)

它是 \(\mathbb{R}^n\) 的一个线性子空间，包含所有特征向量加上 0。

定义函数

$$x \mapsto f(x) \stackrel{\text{def}}{=} \frac{Ax \cdot x}{\|x\|^2} : \mathbb{R}^n \setminus \{0\} \to \mathbb{R}$$ (2.17)

也称为 *Rayleigh 商*。$^3$ 这个函数是 $C^\infty(\mathbb{R}^n \setminus \{0\})$ 的，并且在任何点 $x \neq 0$ 处，

$$\begin{aligned} \frac{1}{2} df(x; v) &= \frac{Ax \cdot v \|x\|^2 - x \cdot v Ax \cdot x}{\|x\|^4} \\ &= \frac{1}{\|x\|} \left( A \left[ \frac{x}{\|x\|} \cdot v - \frac{x}{\|x\|} \cdot v A \frac{x}{\|x\|} \cdot \frac{x}{\|x\|} \right] \right) \\ &= \frac{1}{\|x\|} \left( [A - f(x)I] \frac{x}{\|x\|} \right) \cdot v \end{aligned}$$

$$\exists x \neq 0 \text{ such that } \nabla f(x) = 0 \iff \exists x \neq 0 \text{ such that } [A - f(x)I]x = 0.$$

因此，对于任何非零的 \(x_* \in E(\lambda)\)，有 \(f(x_*) = \lambda\) 且 \(\nabla f(x_*) = 0\)。反之，如果存在 \(x \neq 0\) 使得 \(\nabla f(x) = 0\)，则 \(f(x)\) 是 \(A\) 的一个特征值。

考虑问题

$$\inf_{0 \neq x \in \mathbb{R}^n} f(x) \text{ and } \sup_{0 \neq x \in \mathbb{R}^n} f(x).$$ (2.18)

注意

$$\forall x \neq 0, f(x) = A \frac{x}{\|x\|} \cdot \frac{x}{\|x\|} = f\left( \frac{x}{\|x\|} \right).$$

因此，

$$\inf_{0 \neq x \in \mathbb{R}^n} f(x) = \inf_{x \in S} Ax \cdot x \text{ and } \sup_{0 \neq x \in \mathbb{R}^n} f(x) = \sup_{x \in S} Ax \cdot x,$$

其中 \(S = \{x \in \mathbb{R}^n : \|x\| = 1\}\) 是 \(\mathbb{R}^n\) 中的紧致单位球面。根据魏尔斯特拉斯定理，存在 \(x_* \in \mathbb{R}^n\) 使得 \(\|x_*\| = 1\) 且

$$\lambda_* \stackrel{\text{def}}{=} \inf_{x \in S} Ax \cdot x = Ax_* \cdot x_* = \frac{Ax_* \cdot x_*}{\|x_*\|^2} = \inf_{0 \neq x \in \mathbb{R}^n} \frac{Ax \cdot x}{\|x\|^2}$$ (2.19)

并且存在 \(x^* \in \mathbb{R}^n\) 使得 \(\|x^*\| = 1\) 且

$$\lambda^* \stackrel{\text{def}}{=} \sup_{x \in S} Ax \cdot x = Ax^* \cdot x^* = \frac{Ax^* \cdot x^*}{\|x^*\|^2} = \sup_{0 \neq x \in \mathbb{R}^n} \frac{Ax \cdot x}{\|x\|^2}.$$ (2.20)

解集为

$$E_* \stackrel{\text{def}}{=} \{y \in \mathbb{R}^n \setminus \{0\} : f(y) = \inf_{0 \neq x \in \mathbb{R}^n} f(x)\}$$ (2.21)

$$E^* \stackrel{\text{def}}{=} \{y \in \mathbb{R}^n \setminus \{0\} : f(y) = \sup_{0 \neq x \in \mathbb{R}^n} f(x)\}.$$ (2.22)

由于函数 \( f \) 在开集 \( \mathbb{R}^n \setminus \{0\} \) 上是 \( C^{(2)} \) 类，定理 2.1(i) 的条件 (2.3) 给出了 \( f \) 的极小化点和极大化点的以下刻画：

\(\forall x \in E_*, \quad \nabla f(x) = 0 \quad \text{and} \quad Hf(x) \ge 0 \quad \Rightarrow \quad E(\lambda_*) = E_* \cup \{0\}.\)
\(\forall x \in E^*, \quad \nabla f(x) = 0 \quad \text{and} \quad Hf(x) \le 0 \quad \Rightarrow \quad E(\lambda^*) = E^* \cup \{0\}.\)

因此，对于任何特征值 \(\lambda \in \sigma(A)\)，都有 \(\lambda_* \le \lambda \le \lambda^*\)。这引发了一个有趣的问题。由于 \(\nabla f(x_\lambda) = 0\)，当 \(\lambda_* < \lambda < \lambda^*\) 时，\(x_\lambda\) 是 \(f\) 的局部最小值还是局部最大值？为了检验这一点，我们计算黑森矩阵：

\(\frac{1}{2} \frac{d^2}{dt^2} f(x; v; w) = \frac{1}{\|x\|^8} \left\{ \|x\|^4 \left[ Av \cdot v \|x\|^2 + Ax \cdot v 2x \cdot w - w \cdot v Ax \cdot x - x \cdot v 2Ax \cdot w \right] \right.\)
\(\left. - 2 \|x\|^2 x \cdot w \left[ Ax \cdot v \|x\|^2 - x \cdot v Ax \cdot x \right] \right\}.\)

对于 \( w=v \) 以及满足 \(\nabla f(x) = 0\) 的 \( x \)，有 \( Ax = f(x)x\) 且

\(\frac{1}{2} \frac{d^2}{dt^2} f(x; v; v) = \frac{1}{\|x\|^6} \{ \|x\|^2 [ Av \cdot v \|x\|^2 - v \cdot v Ax \cdot x ] - 2x \cdot v \left[ Ax \cdot v \|x\|^2 - x \cdot v Ax \cdot x \right] \}\)
\(= \frac{1}{\|x\|^2} \{ Av \cdot v - f(x) \|v\|^2 \}^2\)
\(\Rightarrow \frac{\|x\|^2}{2} Hf(x)v \cdot v = Av \cdot v - (f(x)) \|v\|^2\)
\(\Rightarrow \forall v \neq 0, \quad \frac{\|x\|^2}{2} Hf(x)v \cdot v = Av \cdot v - f(x)\|v\|^2.\)

特别是，对于我们的 \(\lambda_*\)，\(\lambda_* < \lambda < \lambda^*\)，以及满足 \(\nabla f(x_\lambda) = 0\) 的 \(x_\lambda \neq 0\)，我们得到

\(\text{with } v = x_*, \quad \frac{\|x_\lambda\|^2}{2} Hf(x_\lambda) x_* \cdot x_* = (f(x_*) - f(x_\lambda)) \|x_*\|^2 < 0 \quad (2.23)\)
\(\text{with } v = x^*, \quad \frac{\|x_\lambda\|^2}{2} Hf(x_\lambda) x^* \cdot x^* = (f(x^*) - f(x_\lambda)) \|x^*\|^2 > 0 \quad (2.24)\)

并且 \(x_\lambda\) 既不是 \(f\) 的局部最小值也不是局部最大值。

#### 2.3 最小特征值的 Hadamard 半微分

在本节中，我们应用第 3 章第 5 节的结果来计算对称矩阵最小特征值相对于一组参数的 Hadamard 半微分（另见第 3 章第 5 节的注释 5.2）。





回顾第 2.2 节，对于一个 \( n \times n \) 对称矩阵，\( A \) 的最小特征值由以下给出

\(\lambda(A) \stackrel{\text{def}}{=} \inf_{x \in S} A x \cdot x\) (2.25)

和极小化点由以下给出

\(X(0) \stackrel{\text{def}}{=} \{x \in S : [A - \lambda(A)I]x = 0\} \neq \emptyset.\) (2.26)

设 \( B \) 为另一个 \( n \times n \) 对称矩阵，且 \( t \ge 0\)。根据前面的结果，问题

\(\lambda(A + tB) = \inf_{x \in S} [A + tB]x \cdot x\) (2.27)

也具有以下给出的极小化点

\(X(t) \stackrel{\text{def}}{=} \{x \in S : [(A + tB) - \lambda(A + tB)I]x = 0\} \neq \emptyset.\) (2.28)

我们首先使用定理 5.1 来证明极限的存在性

\(d\lambda(A; B) \stackrel{\text{def}}{=} \lim_{t \searrow 0} \frac{\lambda(A + tB) - \lambda(A)}{t}\) (2.29)

并明确计算其表达式。接下来我们表明 \(\lambda(A)\) 是 Lipschitz 且凹的，并得出结论 \(\lambda(A)\) 是 Hadamard 半可微的。

### **定理 2.3.** 设 \(\text{Sym}_n\) 为所有对称 \( n \times n \) 矩阵组成的向量空间，并赋予矩阵范数

\(\|A\| \stackrel{\text{def}}{=} \sup_{x \neq 0} \frac{\|Ax\|}{\|x\|}.\)

- (i) 函数 \( A \mapsto \lambda(A) : \text{Sym}_n \to \mathbb{R} \) 是凹且 Lipschitz 连续的：

\(\forall A, B \in \text{Sym}_n, \quad |\lambda(B) - \lambda(A)| \le \|B - A\|.\)

- (ii) 对所有 \( A, B \in \text{Sym}_n\),

\(d_H \lambda(A; B) \stackrel{\text{def}}{=} \lim_{W \to B \atop t \searrow 0} \frac{\lambda(A + tW) - \lambda(A)}{t}\)
\(= \min_{x \in X(0)} B x \cdot x = \min_{x \in X(0)} x \otimes x \cdot B,\) (2.30)

其中 \(X(0) = \{x \in S : [A - \lambda(A)I]x = 0\}\)，并且

\((x \otimes y)_{ij} = x_i y_j, i, j = 1, \dots, n, \text{ and } X \cdot Y = \sum_{1 \le i, j \le n} X_{ij} Y_{ij}\)

分别表示两个向量 \(x\) 和 \(y\) 的张量积 \(x \otimes y\) 以及两个矩阵 \(X\) 和 \(Y\) 的双内积 \(X \cdot Y\)。

(iii) 如果 \(\lambda(A)\) 是单的，即其相关特征子空间的维数为一，则 \(\lambda(A)\) 是 Hadamard 和 Fréchet 可微的，并且

\(d_H \lambda(A; B) = Bx \cdot x = x \otimes x \cdot B, \quad \forall x \in X(0).\) (2.31)

（注意 \(x \otimes x\) 是迹等于一的正半定矩阵。）

(iv) 设映射 \(\bar{p} \mapsto \Lambda(\bar{p}) : \mathbb{R}^k \to \text{Sym}_n\) 是 Hadamard 半可微的，并考虑函数

\(\bar{p} \mapsto \ell(\bar{p}) \stackrel{\text{def}}{=} \lambda(A(\bar{p})) : \mathbb{R}^k \to \mathbb{R}.\) (2.32)

则

\(d_H \ell(\bar{p}; \bar{v}) = d_H \lambda(A(\bar{p}); d_H \Lambda(\bar{p}; \bar{v})) = \inf_{x \in E(\bar{p})} x \otimes x \cdot d_H \Lambda(\bar{p}; \bar{v}),\)

其中 \(E(\bar{p})\) 是与 \(\lambda(A(\bar{p}))\) 相关的单位特征向量。

**注 2.1.** 公式 (2.30) 对 \(\lambda(A)\) 的不可微性给出了完整描述。当 \(\lambda(A)\) 不为单时，其相关特征子空间的维数至少为二。因此，随着方向 \(B\) 的变化，使 \(Bx \cdot x\) 达到下确界的特征向量也会发生变化，从而导致映射 \(B \mapsto d_H \lambda(A; B)\) 的非线性。

**注 2.2.** 对于矩阵的最大特征值，该定理也成立，只需做相应的明显修改。结论中的凹性变为凸性，最小值变为最大值。

**证明.** (i)-(ii) 来自第 3 章定理 5.2(i) 和 (ii)。
(iii) 当 \(\lambda(A)\) 为单时，\(X(0) = \{\pm x_0\}\)，且 \(Bx_0 \cdot x_0 = B(-x_0) \cdot (-x_0)\)（或 \(x_0 \otimes x_0 = (-x_0) \otimes (-x_0)\)），因此可以舍去下确界，映射 \(B \mapsto Bx_0 \cdot x_0 = x_0 \otimes x_0 \cdot B : \text{Sym}_n \to \mathbb{R}\) 是线性的。
(iv) 来自第 3 章定理 5.2(iii)。

### 3 \(U\) 凸的最优性条件

第 3.2 节给出了 Gateaux 可微凸函数的必要充分最优性条件，第 3.3 节给出了不一定是凸的半可微函数的必要最优性条件。最后，第 3.4 节使用下半微分给出了任意凸函数的必要充分条件。

#### 3.1 锥

在第 2 章第 8 节的线性和仿射子空间之后，第三个重要的凸集是原点处的锥。当 \(U\) 由若干仿射等式指定时，\(U\) 是一个仿射子空间。当 \(U\) 由仿射不等式指定时，\(U\) 是原点处一个锥的平移。点 \(x \in U\) 处的可行方向集合也将是原点处的一个锥。

### 定义 3.1。

- (i) \( C \subset \mathbb{R}^n \) 是原点处的锥，如果

\(\forall \lambda > 0, \forall x \in C, \quad \lambda x \in C.\) (3.1)

- (ii) \( C \subset \mathbb{R}^n \) 是原点处的凸锥，如果 C 是原点处的锥且 C 是凸的。\(\square\)

原点处锥的几个示例见图 4.3、4.4 和 4.5。

![](img/5414775b3c1dab235750c9da1042cf00_181_0.png)

![](img/5414775b3c1dab235750c9da1042cf00_181_1.png)

![](img/5414775b3c1dab235750c9da1042cf00_181_2.png)

### **定理 3.1.** $U \subset \mathbb{R}^n$ 是凸锥（原点处）当且仅当

$\forall \lambda > 0, \forall x \in U, \lambda x \in U$ (3.2)

$\forall x_1, x_2 \in U, x_1 + x_2 \in U.$ (3.3)

证明. ($\Rightarrow$) 按锥的定义，有 (3.2)。由凸性，

\(\forall x_1, x_2 \in U, \frac{1}{2}x_1 + \frac{1}{2}x_2 \in U\)

并且由 (3.2),

\(x_1 + x_2 = 2 \left( \frac{1}{2}x_1 + \frac{1}{2}x_2 \right) \in U.\)

($\Leftarrow$) 由 (3.2)，U 是一个锥。对于 U 中的所有 $x_1$ 和 $x_2$ 以及 $\lambda \in ]0, 1[$，

\(\lambda x_1 \in U\) 和 \((1 - \lambda)x_2 \in U.\)

使用 (3.3)，我们最终得到

\(\lambda x_1 + (1 - \lambda)x_2 \in U.\)

按定义，U 是凸的，进而也是凸锥。

#### 3.2 凸 Gateaux 可微目标函数

现在可以完全刻画凸集 U 上凸 Gateaux 可微函数的最小值。该条件将进一步特化到线性和仿射子空间以及原点处的凸锥。

### **定理 3.2.** 设 $\emptyset \neq U \subset \mathbb{R}^n$ 是凸集，且 $f : \mathbb{R}^n \to \mathbb{R}$ 在 U 上是凸且 Gateaux 可微的。f 在 U 中存在极小化点当且仅当

\(\exists x \in U \text{ such that } \forall y \in U, \nabla f(x) \cdot (y - x) \ge 0.\) (3.4)

由于 U 是 $\mathbb{R}^n$ 的凸子集，条件 (3.4) 意味着 U 包含在由以下定义的闭半空间中（见图 4.6）

\(\{y \in \mathbb{R}^n : \nabla f(x) \cdot (y - x) \ge 0\}.\)

证明. 如果条件 (3.4) 得到验证，那么根据第 3 章定理 4.1，对于凸 Gateaux 可微函数，

\(\forall y \in U, f(y) - f(x) \ge \nabla f(x) \cdot (y - x) \ge 0 \Rightarrow \forall y \in U, f(y) \ge f(x).\)

所以点 $x \in U$ 相对于 U 极小化 f。反之，如果存在 $x \in U$ 在 U 中极小化 f，那么，由 f 的凸性，对于所有 $y \in U$ 和 $t \in ]0, 1]$，

\(f(x + t(y - x)) - f(x) \ge 0 \Rightarrow \frac{f(x + t(y - x)) - f(x)}{t} \ge 0\) (3.5)

并且由于 f 是 Gateaux 可微的，取极限，

\(\nabla f(x) \cdot (y - x) = df(x; y - x) = \lim_{t \searrow 0} \frac{f(x + t(y - x)) - f(x)}{t} \ge 0\) (3.6)

这完成了证明。

![](img/5414775b3c1dab235750c9da1042cf00_183_0.png)

图 4.6. 凸集 U 与通过 $x \in U$ 的 f 的水平集相切。

### 推论 1. 设定理 3.2 的假设成立。

- (i) 如果 $U = S$ 是线性子空间，则条件 (3.4) 等价于

\[
\exists x \in S \text{ such that } \forall y \in S, \quad \nabla f(x) \cdot y = 0. \tag{3.7}
\]

特别是，$\nabla f(x) \in S^\perp$。

- (ii) 如果 $U = A$ 是仿射子空间，则条件 (3.4) 等价于

\[
\exists x \in A \text{ such that } \forall y \in A, \quad \nabla f(x) \cdot (y - x) = 0 \tag{3.8}
\]

或等价地，等价于

\[
\exists x \in A \text{ such that } \forall y \in S, \quad \nabla f(x) \cdot y = 0, \tag{3.9}
\]

其中 $S$ 是与仿射子空间 $A$ 相关的线性子空间。特别是，$\nabla f(x) \in S^\perp$（见图 4.7）。

- (iii) 如果 $U = C$ 是原点处的凸锥，则条件 (3.4) 等价于

\[
\exists x \in C \text{ such that } \nabla f(x) \cdot x = 0 \text{ and } \forall y \in C, \quad \nabla f(x) \cdot y \ge 0. \tag{3.10}
\]

**注 3.1.**

等式 (3.7) 必须对每个 $y \in S$ 成立，它是变分方程的原型，这里意味着 $\nabla f(x) \in S^\perp$，而不一定是方程 $\nabla f(x) = 0$。因此，变分方程是方程的一种较弱形式。类似地，不等式 (3.10) 必须对每个 $y \in C$ 成立，被称为变分不等式。变分不等式这一术语会更合适，但英语中不存在 "inequation" 这个词。





![](img/5414775b3c1dab235750c9da1042cf00_184_0.png)

图 4.7. 仿射子空间 A 或线性子空间 S 与 f 的水平集相切。

证明。(i) 若 U = S 为线性子空间，则对所有 y ∈ S，有 x + y ∈ S。将其代入 (3.4)，得

∀y ∈ S, ±∇f(x) · y ≥ 0 ⇒ ∇f(x) · y = 0.

反之，有

∇f(x) · x = 0 and ∀y ∈ S, ∇f(x) · y = 0 ⇒ ∀y ∈ S, ∇f(x) · (y - x) = 0 ≥ 0.

(ii) 由于 U = A 为仿射子空间，对所有 y ∈ A 和 α ∈ ℝ，有 αy + (1 - α)x ∈ A 且

α∇f(x) · (y - x) = ∇f(x) · (αy + (1 - α)x - x) ≥ 0

这蕴含 ∇f(x) · (y - x) = 0 对所有 y ∈ A 成立。由于 A 是仿射的，根据第 2 章定理 8.1，S = A - x 是线性子空间，且对所有 s ∈ S，∇f(x) · s = 0。因此，∇f(x) ∈ S⊥。反之，S = A - x 且对所有 y ∈ A，∇f(x) · (y - x) = 0 ≥ 0.

(iii) 若 U = C 为原点处的凸锥，则对所有 y ∈ C，有 x + y ∈ C 且

∀y ∈ C, ∇f(x) · y ≥ 0.

取 y = 2x 和 y = x/2，得

∇f(x) · (2x - x) ≥ 0 and ∇f(x) · (x/2 - x) ≥ 0 ⇒ ∇f(x) · x = 0.

反之，

∀y ∈ C, ∇f(x) · y ≥ 0 and ∇f(x) · x = 0 ⇒ ∀y ∈ C, ∇f(x) · (y - x) ≥ 0.

证明完毕。

### 注释 3.2.

当 U 由以下给出时

{x ∈ ℝ^n : g_j(x) ≤ 0, 1 ≤ j ≤ m}

对于凸（且连续）函数 $g_j : \mathbb{R}^n \to \mathbb{R}, 1 \le j \le m$，则 $U$ 是凸（且闭）集。此外，若目标函数 $f$ 满足定理 3.2 的假设，则条件 (3.4) 是必要且充分的。

从推论的第 (i) 部分，我们得到关于二次目标函数的一个有用的必要充分条件，从而补全了定理 2.2(i)。

### 定理 3.3. 考虑二次函数

$$f(x) \stackrel{\text{def}}{=} \frac{1}{2} Ax \cdot x + b \cdot x + c$$ (3.11)

其中 $A$ 为 $n \times n$ 对称矩阵，$b \in \mathbb{R}^n$，$c \in \mathbb{R}$。以下条件等价：

- (a) $\exists \tilde{x} \in \mathbb{R}^n, f(\tilde{x}) = \inf_{x \in \mathbb{R}^n} f(x)$, (3.12)
- (b) $\inf_{x \in \mathbb{R}^n} f(x) > -\infty$, (3.13)
- (c) $\exists \tilde{x} \in \mathbb{R}^n$ 使得 $A\tilde{x} + b = 0$ 且 $\forall v \in \mathbb{R}^n, Av \cdot v \ge 0$. (3.14) (3.15)

条件 (3.14) 等价于

$$\forall y \in \text{Ker } A, b \cdot y = 0.$$ (3.16)

条件 (3.15) 等价于 $f$ 在 $\mathbb{R}^n$ 上的凸性。

证明。由推论 2.2(i)，(a) $\Longleftrightarrow$ (c)。显然 (c) $\Rightarrow$ (a) $\Rightarrow$ (b)。要证明 (b) $\Rightarrow$ (c)，我们采用反证法。

若 (3.14) 不成立，则 $b \notin \text{Im } A$。由于 $A$ 的像是 $\mathbb{R}^n$ 的线性子空间，故它是闭集。由推论 1 的第 (i) 部分，存在 $\tilde{x} \in \mathbb{R}^n$ 使得

$$0 < \|A\tilde{x} + b\|^2 = \inf_{x \in \mathbb{R}^n} \|Ax + b\|^2$$

$$\forall x \in \mathbb{R}^n, (A\tilde{x} + b) \cdot Ax = 0 \Rightarrow A\tilde{x} + b \in [\text{Im } A]^\perp.$$

取 $n \in \mathbb{N}$，令 $x_n = -n(A\tilde{x} + b)$：

$$f(x_n) = c - n b \cdot (A\tilde{x} + b) + \frac{n^2}{2} A(A\tilde{x} + b) \cdot (A\tilde{x} + b) \underbrace{}_{\in [\text{Im } A]^\perp} = 0$$

$$\Rightarrow f(x_n) = c - n b \cdot (A\tilde{x} + b) = c - n \|A\tilde{x} + b\|^2 \to -\infty$$

当 $n \to +\infty$ 时，因为 $A\tilde{x} + b \neq 0$，这与条件 (3.13) 矛盾。

若条件 (3.15) 不成立，则存在 $w \neq 0$ 使得 $Aw \cdot w < 0$。对每个 $n \in \mathbb{N}$，令 $x_n \doteq \tilde{x} + nw$。那么，当 $n$ 趋于无穷时，

$$f(x_n) = \frac{1}{2} A x_n \cdot x_n + b \cdot x_n + c = f(\tilde{x}) + n(A\tilde{x} + b) \cdot w + \frac{n^2}{2} Aw \cdot w \to -\infty$$

因为 $Aw \cdot w$ 严格为负。这个矛盾得出 (3.15)。

由于 Im A 是闭集，条件 (3.14) 等价于

$$b \in \text{Im } A = (\text{Ker } A)^\perp \Rightarrow \forall w \in \text{Ker } A, \ b \cdot w = 0.$$

最后，根据第 3 章定理 4.3(i)，条件 (3.15) 等价于 $f$ 在 $\mathbb{R}^n$ 上的凸性。

### 例 3.1 (U = S，线性子空间)。

考虑目标函数

$$f(x_1, x_2, x_3) = \frac{1}{2} \left[ (x_1 - 1)^2 + (x_2 - 2)^2 + (x_3 - 3)^2 \right]$$

关于集合进行最小化

$$U = \{(x_1, x_2, x_3) : x_1 + x_2 + x_3 = 0\}.$$

$U$ 是 $\mathbb{R}^3$ 的线性子空间。由于 $f$ 是多项式，它是无穷可微的，其梯度和黑塞矩阵由以下给出

$$\nabla f(x) = \begin{bmatrix} x_1 - 1 \\ x_2 - 2 \\ x_3 - 3 \end{bmatrix} \text{ and } Hf(x) = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}.$$

函数 $f$ 在 $\mathbb{R}^3$ 上是严格凸的（参见第 3 章习题 7.2）。由推论 1(i)，$f$ 关于 $U$ 的极小值点 $x = (x_1, x_2, x_3)$（若存在）由以下特征刻画

$$x_1 + x_2 + x_3 = 0$$

以及

$$\begin{cases} \forall y = (y_1, y_2, y_3) \text{ such that } y_1 + y_2 + y_3 = 0 \\ \nabla f(x) \cdot y = (x_1 - 1)y_1 + (x_2 - 2)y_2 + (x_3 - 3)y_3 = 0. \end{cases}$$

通过消去 $x_3$ 和 $y_3$，该条件变为

$$\forall y_1, y_2 \in \mathbb{R}, \quad (x_1 - 1)y_1 + (x_2 - 2)y_2 + (x_1 + x_2 + 3)(y_1 + y_2) = 0.$$

通过因式分解，得

$$\forall y_1, y_2 \in \mathbb{R}, \quad (2x_1 + x_2 + 2)y_1 + (2x_2 + x_1 + 1)y_2 = 0$$

$$\Rightarrow \quad 2x_1 + x_2 + 2 = 0 \text{ and } 2x_2 + x_1 + 1 = 0$$

$$\Rightarrow \quad x_1 = -1, x_2 = 0 \text{ and } x_3 = -x_1 - x_2 = 1.$$

### 例 3.2 (U = A，仿射子空间)。

考虑目标函数

$$f(x_1, x_2, x_3) = \frac{1}{2} \left[ x_1^2 + x_2^2 + x_3^2 \right]$$

$$A = \{(x_1, x_2, x_3) : x_1 + 2x_2 + 3x_3 = 4\}.$$

容易验证 $A$ 是 $\mathbb{R}^3$ 的仿射子空间，且相关的线性子空间是 $S = \{(y_1, y_2, y_3) : y_1 + 2y_2 + 3y_3 = 0\}$。由于 $f$ 是多项式，它是无穷可微的，其梯度和黑塞矩阵由以下给出

$$\nabla f(x) = \begin{bmatrix} x_1 \\ x_2 \\ x_3 \end{bmatrix} \text{ and } Hf(x) = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}.$$

函数 $f$ 在 $\mathbb{R}^3$ 中是严格凸的（参见第 3 章习题 7.2）。由推论 1(ii)，$f$ 关于 $A$ 的所有极小值点 $x = (x_1, x_2, x_3)$（若存在）由以下特征刻画

$$x_1 + 2x_2 + 3x_3 = 4$$

以及

$$\begin{cases} \forall y = (y_1, y_2, y_3) \text{ such that } y_1 + 2y_2 + 3y_3 = 0 \\ \nabla f(x) \cdot y = x_1 y_1 + x_2 y_2 + x_3 y_3 = 0. \end{cases}$$

通过消去 $x_3$ 和 $y_3$，这些条件变为

$$\forall y_1, y_2 \in \mathbb{R}, \quad x_1 y_1 + x_2 y_2 + \frac{1}{9}(4 - x_1 - 2x_2)(-y_1 - 2y_2) = 0.$$

通过因式分解，得

$$\forall y_1, y_2 \in \mathbb{R}, \quad [x_1 - \frac{1}{9}(4 - x_1 - 2x_2)] y_1 + [x_2 - \frac{2}{9}(4 - x_1 - 2x_2)] y_2 = 0$$

$$\Rightarrow x_1 - \frac{1}{9}(4 - x_1 - 2x_2) = 0 \text{ and } x_2 - \frac{2}{9}(4 - x_1 - 2x_2) = 0$$

$$\Rightarrow x_1 - \frac{4}{9} + \frac{1}{9}x_1 + \frac{2}{9}x_2 = 0 \text{ and } x_2 - \frac{8}{9} + \frac{2}{9}x_1 + \frac{4}{9}x_2 = 0$$

$$\Rightarrow -2 + 5x_1 + x_2 = 0 \text{ and } -8 + 2x_1 + 13x_2 = 0$$

$$\Rightarrow x_1 = \frac{2}{7}, \quad x_2 = \frac{4}{7}, \quad x_3 = \frac{6}{7}.$$

### 例 3.3 ($U = C$，原点处的闭凸锥)。

考虑目标函数 $f$ 和锥 $C$：

$$f(x) \stackrel{\text{def}}{=} 2x_1^2 + 4x_2^2 - x_1 - x_2$$ (3.17)

$$C \stackrel{\text{def}}{=} \{(x_1, x_2) \in \mathbb{R}^2 : x_1 \ge 0 \text{ and } x_2 \ge 0\}.$$ (3.18)

由于 $f$ 是多项式，它是无穷可微的，其梯度和黑塞矩阵由以下给出

$$\nabla f(x) = \begin{bmatrix} 4x_1 - 1 \\ 8x_2 - 1 \end{bmatrix} \text{ and } Hf(x) = \begin{bmatrix} 4 & 0 \\ 0 & 8 \end{bmatrix}.$$ (3.19)

函数 $f$ 在 $\mathbb{R}^2$ 上是严格凸的。容易看出集合 $C$ 是原点处的闭凸锥。然后由推论 1(iii)，

$$x_1 \ge 0, \quad x_2 \ge 0$$ (3.20)

$$(4x_1 - 1)x_1 + (8x_2 - 1)x_2 = 0$$ (3.21)

$$\forall y_1 \ge 0, \forall y_2 \ge 0, \quad (4x_1 - 1)y_1 + (8x_2 - 1)y_2 \ge 0.$$ (3.22)





## 示例 3.4（等式和不等式的混合情况）。

考虑目标函数

$f(x_1, x_2, x_3) \stackrel{\text{def}}{=} \frac{1}{2} \left[ x_1^2 + x_2^2 + x_3^2 \right]$

$U \stackrel{\text{def}}{=} \{ (x_1, x_2, x_3) : 3x_1 + 2x_2 + x_3 = 4 \text{ 且 } x_1 \le 0 \}.$

由于 $f$ 是多项式，它是无限可微的，其梯度和黑塞矩阵由以下给出

\(\nabla f(x) = \begin{bmatrix} x_1 \ x_2 \ x_3 \end{bmatrix} \text{ 且 } Hf(x) = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}.\) (3.25)

函数 $f$ 在 $\mathbb{R}^3$ 上则是严格凸的。很容易检查集合 $U$ 是闭集且为凸集。因此，相对于 $U$ 的 $f$ 的所有极小点 $x = (x_1, x_2, x_3)$（如果存在）由以下特征描述

$3x_1 + 2x_2 + x_3 = 4 \text{ 且 } x_1 \le 0$

且 {

\(\forall y = (y_1, y_2, y_3) \text{ 满足 } 3y_1 + 2y_2 + y_3 = 4 \text{ 且 } y_1 \le 0,\)
\(\nabla f(x) \cdot (y - x) = x_1(y_1 - x_1) + x_2(y_2 - x_2) + x_3(y_3 - x_3) \ge 0.\)

通过消去 $x_3$ 和 $y_3$，该条件变为：对所有 $y_1 \le 0$ 和所有 $y_2 \in \mathbb{R}$，

$x_1(y_1 - x_1) + x_2(y_2 - x_2) - (4 - 3x_1 - 2x_2)(3y_1 - x_1) + 2(y_2 - x_2)) \ge 0.$

通过因式分解，我们得到对所有 $y_1 \le 0$ 和所有 $y_2 \in \mathbb{R}$，

$[x_1 - 3(4 - 3x_1 - 2x_2)](y_1 - x_1) + [x_2 - 2(4 - 3x_1 - 2x_2)](y_2 - x_2) \ge 0$
$[10x_1 + 6x_2 - 12](y_1 - x_1) + [5x_2 + 6x_1 - 8](y_2 - x_2) \ge 0.$

由于 $y_2$ 是无约束变量，最后这个不等式可以解耦。这意味着

```
5x_2 + 6x_1 - 8 = 0
10x_1 + 6x_2 - 12 \le 0
[10x_1 + 6x_2 - 12]x_1 = 0 \text{ and } x_1 \le 0.
```

要么 $x_1 = 0$ 且由第一个方程得 $5x_2 = 8$，要么 $(x_1, x_2)$ 是方程组的解

```
\begin{bmatrix} 6 & 5 \\ 10 & 6 \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \end{bmatrix} = \begin{bmatrix} 8 \\ 12 \end{bmatrix} \Rightarrow x_1 = \frac{6}{7}, x_2 = \frac{4}{7}.
```

由于 $x_1 \le 0$，这个最后的解不可接受。剩下的最后一个是 $(x_1, x_2) = (0, 8/5)$，对于该点条件

```
10x_1 + 6x_2 - 12 = 6 \times 8/5 - 12 = 12(4/5 - 1) \le 0
```

得到验证。此外，$x_3 = 4 - 3x_1 - 2x_2 = 4 - 2 \times 8/5 = 4/5$。

### 3.3 半可微目标函数

我们现在刻画半可微函数的极小值。该条件对于凸集上的凸函数是必要且充分的。当 $f$ 不是凸函数时，$f$ 的水平集不是凸集，但我们仍然通过极小值得到集合 $U$ 与 $f$ 的水平集的切性，如图 4.8 所示。

### 定理 3.4. 设 $U, \varnothing \neq U \subset \mathbb{R}^n$，并设 $f : \mathbb{R}^n \to \mathbb{R}$ 为一个函数，使得对 $U$ 中所有 $x$ 和 $y$，$df(x; y - x)$ 存在，

- (i) 如果 $f$ 在 $U$ 上有极小值点，则

```
\exists x \in U, \forall y \in U, \quad df(x; y - x) \ge 0. \quad (3.26)
```

![](img/5414775b3c1dab235750c9da1042cf00_189_0.png)

图 4.8. 集合 $U$ 在 $x \in U$ 处与函数 $f$ 的水平集的切性。

(ii) 如果存在 \( x \in U \) 使得 (3.26) 成立，并且存在 $x$ 的一个邻域 \( V(x) \) 使得 $f$ 在 \( U \cap V(x) \) 上是凸的，则
\(\forall y \in V(x) \cap U, \quad f(y) \ge f(x), \quad (3.27)\)
也就是说，$x$ 是 $f$ 在 $U$ 上的一个局部极小值点。

证明。(i) 如果 $f$ 在 $x \in U$ 处有局部极小值，则存在半径为 $\epsilon$ ($0 < \epsilon \le 1$) 的球 $B_\epsilon(x) = \{y \in \mathbb{R}^n : \|y-x\| < \epsilon\}$，使得
\(\forall y \in U \cap B_\epsilon(x), \quad f(y) \ge f(x).\)

给定 \( y \in U \)，选择 \( \bar{t} = \min\{\epsilon / (2\|y-x\|), 1\} \)，使得对所有 \( t \)，\( 0 < t < \bar{t} \)，我们有 \( ty + (1-t)x \in U \cap B_\epsilon(x) \)。因此，
\(\forall t \in ]0, \bar{t}], \quad f(x + t(y-x)) - f(x) = f(ty + (1-t)x) - f(x) \ge 0.\)

两边除以 \( t > 0 \)，对所有 \( y \in U \)，
\(\forall t \text{ 满足 } 0 < t \le \bar{t}, \quad \frac{f(x + t(y-x)) - f(x)}{t} \ge 0\)
并令 \( t \to 0\)，
\(\forall y \in U, \quad df(x; y-x) \ge 0.\)

(ii) 由于 $f$ 在 \( U \cap V(x) \) 上是凸的，
\(\forall y \in U \cap V(x), \forall t \in ]0, 1] \quad f(y + (1-t)x) \le t f(y) + (1-t)f(x)\)
并且由于 $f$ 在 $x$ 处沿方向 $y-x$ 半可微，
\( f(x + t(y-x)) - f(x) \le t[f(y) - f(x)] \Rightarrow df(x; y-x) \le f(y) - f(x).\)

因此，如果 (3.26) 成立，则
\(\forall y \in U \cap V(x), \quad f(y) - f(x) \ge df(x; y-x) \ge 0\)
且 $x$ 是 $f$ 在 $U$ 上的局部极小值点。

### 3.4 任意凸目标函数

回顾，我们可以为函数 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) 和集合 \( U \) 关联函数 \( f_U \)，使得
\(\inf f(U) = \inf f_U(\mathbb{R}^n) \quad \text{且} \quad \text{argmin } f(U) = \text{argmin } f_U(\mathbb{R}^n). \quad (3.28)\)

如果 \(\text{dom } f_U = \emptyset\)，则
\( f(x) = +\infty \text{ 在 } U \text{ 上} \quad \text{且} \quad \text{argmin } f(U) = U. \quad (3.29)\)

如果 \(\text{dom } f_U \neq \emptyset\)，则
\(\text{argmin } f(U) = \text{argmin } f_U(\mathbb{R}^n) \subset \text{dom } f_U = U \cap \text{dom } f, \quad (3.30)\)
但 \(\text{argmin } f(U)\) 可能为空。

### 定理 3.5. 设 $f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$, dom $f \neq \emptyset$，且 $U, \emptyset \neq U \subset \mathbb{R}^n$ 为凸集。以下条件等价：

- (i) 存在 $x \in U \cap \text{dom } f$ 使得
  $$f(x) = \inf f(U);$$ (3.31)

- (ii) 存在 $x \in U \cap \text{dom } f$ 使得
  $$\forall y \in U, \quad d f(x; y - x) \ge 0;$$ (3.32)

- (iii) 存在 $x \in \text{dom } f_U$ 使得
  $$\forall y \in U, \quad d f_U(x; y - x) \ge 0.$$ (3.33)

证明。(i) $\Rightarrow$ (ii) 由于 $x$ 是极小值点且 $f$ 和 $U$ 都是凸的，对每个 $y \in U$ 和所有 $0 < t < 1$，$x + t(y - x) \in U$ 且
$$0 \le \frac{f(x + t(y - x)) - f(x)}{t}$$
$$\Rightarrow 0 \le \liminf_{t \downarrow 0} \frac{f(x + t(y - x)) - f(x)}{t} = df(x; y - x).$$
(ii) $\Rightarrow$ (iii) 按 $f_U$ 的定义，有 $f_U \ge f$。由于 dom $f_U = U \cap \text{dom } f$，在 $x \in U \cap \text{dom } f$ 处，$f_U(x) = f(x)$ 且 $d f_U(x; y - x) \ge d f(x; y - x) \ge 0$。
(iii) $\Rightarrow$ (i) 对于 $x \in \text{dom } f_U$，所有 $y \in U$，以及所有 $0 < t < 1$，由 $f_U$ 的凸性可得，
$$\frac{f_U(x + t(y - x)) - f_U(x)}{t} \le f_U(y) - f_U(x)$$
$$\Rightarrow f_U(y) - f_U(x) \ge \liminf_{t \downarrow 0} \frac{f_U(x + t(y - x)) - f_U(x)}{t} = d f_U(x; y - x) \ge 0$$
$$\Rightarrow \forall y \in U, \quad f_U(y) - f_U(x) \ge 0.$$
由于 dom $f_U = U \cap \text{dom } f$，$f_U = f$ 在 $U$ 上，且对所有 $y \in U$，$f(y) \ge f(x)$。因此，点 $x \in U \cap \text{dom } f$ 是相对于 $U$ 的 $f$ 的一个极小值点。

### 示例 3.5。

考虑第 2 章示例 9.1 中的凸下半连续函数：当 $y > 0$ 时 $f(x, y) = x^2/y$，$f(0, 0) = 0$，其余处 $f(x, y) = +\infty$。我们已表明其定义域 dom $f = \{(x, y) : x \in \mathbb{R} \text{ 且 } y > 0\} \cup \{(0, 0)\}$ 由内部点 $\{(x, y) : x \in \mathbb{R} \text{ 且 } y > 0\}$ 和边界点 $(0, 0)$ 组成。因此，dom $f$ 既不是开集也不是闭集，$f$ 在内部点处是利普希茨连续的，但在 $(0,0)$ 处不是利普希茨连续的。

很容易检查，$f$ 在 $\mathbb{R}^2$ 上的极小值点集合为 argmin $f(\mathbb{R}^2) = \{(0, y) : y \ge 0\}$。由于 $f$ 在 dom $f$ 的内部点处是 Fréchet 可微的，
$$\forall y > 0, \quad \nabla f(x, y) = \begin{bmatrix} \frac{x}{y^2} \\ -\frac{x}{y^2} \end{bmatrix} \Rightarrow \forall y > 0, \quad \nabla f(0, y) = \begin{bmatrix} 0 \\ 0 \end{bmatrix}$$
$$\Rightarrow \forall y > 0, \forall (x', y'), \quad d f(0, y; (x', y') - (0, y)) = \nabla f(0, y) \cdot (x', y' - y) = 0$



并且，根据第(ii)部分，点集 {(0, y) : y > 0} 是极小点。对于形式为 (x, y)、x ≠ 0、y > 0 的其他内部点，我们有方向 (x, 2y) ∈ dom f，

```
\(\forall y > 0, x \neq 0, \quad \underline{d}f(x;y);(x,2y)-(x,y)) = -\frac{x^2}{y} < 0,\)
```

并且，根据第(ii)部分，点集 {(x, y) : x ≠ 0 且 y > 0} 不是极小点。在边界点 (0, 0) 处，根据定义，

```
\(\underline{d}f((0,0);(0,0)) = df((0,0);(0,0)) = 0.\)
```

另一方面，对于所有 (x, y) ∈ dom f 且 (x, y) ≠ (0, 0)，我们有 y > 0。因此，对于 t > 0，(0, 0) + t(x, y) ∈ dom f，(t x, t y) ≠ (0, 0)，且 t y > 0。微分商则由以下给出

```
\(\frac{f((0,0)+t(x,y))-f(0,0)}{t} = \frac{1}{t}\frac{(tx)^2}{ty} = \frac{x^2}{y} \Rightarrow \underline{d}f((0,0);(y-0,x-0)) \ge 0.\)
```

因此，

```
\(\forall(x,y) \in \text{dom } f, \quad \underline{d}f((0,0);(y-0,x-0)) \ge 0\)
```

并且条件(ii)在 (0, 0) 处得到验证。最后，定理3.5第(ii)部分的条件给出 argmin f(ℝ²) = {(0, y) : y ≥ 0}。

### 4 可接受方向与U的切触锥

#### 4.1 可接受方向集或半切线

为了获得任意U的必要最优性条件，我们需要在点 x ∈ U 处对U进行局部近似。它将采用U在其边界点处的半切线集的形式。确实，考虑一个连通集U和f相对于U的局部极小点 x ∈ U：存在x的一个邻域 V(x)，使得对于所有 y ∈ U ∩ V(x) 都有 f(y) ≥ f(x)。每条包含在 U ∩ V(x) 中的路径或轨迹 t ↦ h(t) : [0, t₀) → ℝⁿ 以

![](img/5414775b3c1dab235750c9da1042cf00_192_0.png)

图 4.9. U中路径 h(t) 在点 h(0) = x 处的半切线 dh(0;+1)。

在 \( h(0) = x \) 处将验证 \( f(h(t)) \ge f(h(0)) = f(x) \)。如果 \( f \) 在 \( h(0) = x \) 处是Fréchet可微的，且路径在 \( t = 0^+ \) 处是半可微的，即 \( dh(0; +1) \) 存在，那么

```
\( 0 \le \lim_{t \searrow 0} \frac{f(h(t)) - f(h(0))}{t} \Big|_{t=0^+} = d(f \circ h)(0; +1) = \nabla f(x) \cdot dh(0; +1) \)
```

根据复合函数的链式法则。因此，\( f \) 的梯度与所有轨迹 \( h \) 在 \( U \cap V(x) \) 中在 \( t = 0^+ \) 处的半切线 \( dh(0; +1) \) 的标量积为正或零。通过引入路径的新参数化 \( h_\lambda(t) = h(\lambda t) \)（某些 \( \lambda > 0 \)），可以增加或减少沿路径 \( h \) 的速度大小。我们得到 \( dh_\lambda(0; +1) = \lambda dh(0; +1) \)，从而得到路径 \( h \) 在 \( x \) 处的整个半直线。这在 \( x \) 处对集合 \( U \) 生成一个半切线锥。以下定义将切触锥的概念扩展到任意集合 \( U \)（不一定连通）。

### 定义 4.1

令 \( U \subset \mathbb{R}^n \) 且 \( x \in \overline{U} \)。

- (i) \( h \in \mathbb{R}^n \) 是U在 \( x \) 处的*可接受方向*（或U在 \( x \) 处的*半切线*），如果存在一个序列 \( (t_n > 0) \)，当 \( n \to \infty \) 时 \( t_n \searrow 0 \)，使得

```
\( \forall n, \exists x_n \in U \text{ such that } \lim_{n \to \infty} \frac{x_n - x}{t_n} = h. \quad (4.1) \)
```

- (ii) 用 \( T_U(x) \) 表示U在 \( x \) 处的所有可接受方向的集合。

点 \( x \notin \overline{U} \) 的情况无关紧要，因为 \( x \) 到 \( \overline{U} \) 的距离严格为正，且 \( T_U(x) \) 将为空。

### 注释 4.1

如果存在一个函数 \( t \mapsto x(t) : [0, t_0) \to U \)，\( t_0 > 0 \)，使得 \( x(0) = x \) 且 \( dx(0; +1) = h \)，那么 \( h \in T_U(x) \)。确实，根据假设，

```
\( \lim_{t \searrow 0} \frac{x(t) - x}{t} = h. \quad (4.2) \)
```

只需选择序列 \( t_n = t_0 / (2n) \) 和 \( x_n = x(t_0 / (2n)) \) 即可。

### 示例 4.1

定义4.1将可接受方向的概念扩展到不连通或没有内部的集合 \( U \)。例如，考虑集合

```
\( U \stackrel{\text{def}}{=} \left\{ x_n \in \mathbb{R}^2 : x_n \stackrel{\text{def}}{=} \left( \frac{1}{n}, \frac{1}{n^2} \right), \forall n \in \mathbb{N}, n \ge 1 \right\} \)
```

该集合在 \( x_0 = (0, 0) \) 处有一个极限点。而且，$\overline{U} = \{x_0\} \cup U$。对于每个 $n \ge 1$，$T_U(x_n) = \{(0,0)\}$，因为 $x_n$ 是U的一个孤立点，当邻域大小趋于零时，只有路径 $h(t) = x_0$ 保留在U中。但是，对于累积点 $x_0$，通过选择 $t_n = \|x_n\| = \sqrt{1/n^2 + 1/n^4}$（趋于零），我们得到

```
$$
\frac{x_n - x_0}{t_n} = \frac{(\frac{1}{n}, \frac{1}{n^2}) - (0,0)}{\sqrt{\frac{1}{n^2} + \frac{1}{n^4}}} = \frac{(1, \frac{1}{n})}{\sqrt{1 + \frac{1}{n^2}}} \to (1, 0).
$$
```

接下来，对于所有 $\lambda > 0$ 选择 $t_n^k = \lambda t_n$，我们得到由 $(1,0)$ 生成的一条半直线，根据定义，它属于 $T_U(0,0)$。

我们总是有 $0 \in T_U(x)$，对于序列 $t_n = 1/n$ 和 $x_n = x$。对于U内部 $\text{int } U$ 中的点，

```
$$
\boxed{\forall x \in \text{int } U, \quad T_U(x) = \mathbb{R}^n.}
$$ (4.3)
```

因为 $x \in \text{int } U$，存在 $r > 0$ 使得 $B_r(x) \subset U$。对于 $0 \neq h \in \mathbb{R}^n$，选择 $t_0 > 0$ 使得 $t_0 |h| < r$，并且对于 $n \ge 1$，令 $t_n = t_0/n$ 和 $x_n = x + t_n h$。因此，

```
$$
|x_n - x| - t_n|h| = t_0 |h|/n < r \quad \Rightarrow \quad x_n \in B_r(x) \subset U
$$ $$
\left| \frac{x_n - x}{t_n} - h \right| = 0 \quad \Rightarrow \quad h \in T_U(x).
$$
```

因此，$T_U(x) = \mathbb{R}^n$，特别是，$T_{\mathbb{R}^n}(x) = \mathbb{R}^n$。

作为结果，如果 $T_U(x) \neq \mathbb{R}^n$，那么 $x \in \partial U$，即U的边界。但是，存在诸如图4.10这样的例子，其中对于边界点有 $T_U(x) = \mathbb{R}^n$。图4.11、4.12、4.13和4.14显示了不同选择的U和点 $x \in \partial U$ 的 $T_U(x)$。

当 $U = A$ 是 $\mathbb{R}^n$ 的一个仿射子空间时，存在一个唯一的线性子空间 $S$，使得对于所有 $x \in A$，都有 $A = x + S$。因此，对于所有 $h \in S$ 和 $t > 0$，$x(t) = x + th \in A$，$(x(t) - x)/t = h \in T_A(x)$，且 $S \subset T_A(x)$。反之，对于 $h \in T_A(x)$，存在 $x_n \in A$ 和 $t_n \downarrow 0$ 使得 $(x_n - x)/t_n \to h$。但是 $x_n - x \in A - x = S$ 且 $1/t_n(x_n - x) \in S$。在极限中，$h \in \overline{S} = S$ 且 $T_A(x) \subset S$。总之，对于 $\mathbb{R}^n$ 中仿射子空间 $A$ 的所有点 $x$，都有 $T_A(x) = A - x = S$。

![](img/5414775b3c1dab235750c9da1042cf00_194_0.png)

**图 4.10.** $x \in \partial U$ 处的尖点：$U$ 和 $T_U(x)$。

![](img/5414775b3c1dab235750c9da1042cf00_195_0.png)

![](img/5414775b3c1dab235750c9da1042cf00_195_1.png)

![](img/5414775b3c1dab235750c9da1042cf00_195_2.png)

![](img/5414775b3c1dab235750c9da1042cf00_196_0.png)

图 4.14. 第四个示例：\( U \) 和 \( T_U(x) \)。

#### 4.2 切触锥 \( T_U(x) \) 和 \( S_U(x) \) 的性质

我们现在给出 \( T_U(x) \) 的性质。

### 定理 4.1.

令 \( \emptyset \neq U \subset \mathbb{R}^n \) 且 \( x \in \overline{U} \)。

- (i) \( T_U(x) \) 是0处的一个闭锥，且

\( T_U(x) = \left\{ h \in \mathbb{R}^n : \liminf_{t \searrow 0} \frac{d_U(x+th)}{t} = 0 \right\} \subset S_U(x), \quad (4.4) \)

其中

\( S_U(x) \stackrel{\text{def}}{=} \text{closure } \{ \lambda(y-x) : \forall \lambda > 0, \forall y \in U \} = \overline{\mathbb{R}^+(U-x)} \quad (4.5) \)

且 \( \mathbb{R}^+ \stackrel{\text{def}}{=} \{ \lambda \in \mathbb{R} : \lambda > 0 \} \)。

- (ii) \( \overline{T_U}(x) = T_U(x) \) 且 \( \overline{S_U}(x) = S_U(x) \)。

- (iii) 如果 \( U \) 是凸的，那么 \( T_U(x) \) 是凸的，且

\( T_U(x) = S_U(x). \quad (4.6) \)

证明。(i) 给定 \( \lambda > 0 \) 和 \( h \in T_U(x) \)，我们要证明 \( \lambda h \in T_U(x) \)。根据 \( T_U(x) \) 的定义，存在一个序列 \( \{t_n > 0, t_n \searrow 0 \text{ 当 } n \to \infty \text{ 时，使得} \)

\( \forall n, \exists x_n \in U \text{ 且 } \lim_{n \to \infty} \frac{x_n - x}{t_n} = h. \)

选择 \( \bar{t}_n = t_n / \lambda > 0 \) 和 \( \bar{x}_n = x_n \)。根据构造，\( \bar{x}_n \in U \) 且

\( \frac{\bar{x}_n - x}{\bar{t}_n} = \frac{x_n - x}{t_n / \lambda} = \lambda \left[ \frac{x_n - x}{t_n} \right]. \)

取极限，我们得到

\( \bar{t}_n \to 0 \text{ 且 } \lim_{n \to \infty} \frac{\bar{x}_n - x}{\bar{t}_n} = \lambda \lim_{n \to \infty} \left[ \frac{x_n - x}{t_n} \right] = \lambda h. \)

根据定义，\( \lambda h \in T_U(x) \) 且 \( T_U(x) \) 是0处的一个锥。





对所有 $t > 0$，$y \in U$，以及 $h \in T_U(x)$，
$$
\frac{\|y - x - th\|}{t} \ge \frac{d_U(x + th)}{t} \ge 0.
$$

由于 $h \in T_U(x)$，存在数列 $t_n \searrow 0$ 和 $\{y_n\} \subset U$，使得 $(y_n - x)/t_n \to h$。因此，对于任意 $\varepsilon > 0$ 和 $\rho > 0$，存在 $t_n$（其中 $0 < t_n < \rho$）和 $y_n \in U$，使得
$$
\varepsilon > \left\| \frac{y_n - x}{t_n} - h \right\| \ge \inf_{0 < \varepsilon' < \rho} \inf_{y \in U} \left\| \frac{y - x - th}{t} \right\| = \inf_{0 < \varepsilon' < \rho} \frac{d_U(x + th)}{t} \ge 0
$$
$$
\Rightarrow \forall \varepsilon > 0, \forall \rho > 0, \quad 0 \le \inf_{0 < \varepsilon' < \rho} \frac{d_U(x + th)}{t} < \varepsilon
$$
$$
\Rightarrow \forall \varepsilon > 0, \quad 0 \le \liminf_{\rho \searrow 0} \frac{d_U(x + th)}{t} = \inf \sup_{\rho > 0, 0 < t < \rho} \frac{d_U(x + th)}{t} < \varepsilon
$$

且下极限为 0。反之，考虑满足以下条件的 $h$：
$$
0 = \liminf_{\rho \searrow 0} \frac{d_U(x + th)}{t} = \liminf_{\rho \searrow 0} \inf_{0 < t < \rho, y \in U} \left\| \frac{y - x - th}{t} \right\|
$$

并构造如下数列：取 $0 < \rho_1 < 1$，使得
$$
\inf_{0 < \varepsilon' < \rho_1} \inf_{y \in U} \left\| \frac{y - x - th}{t} \right\| < \frac{1}{2^2}.
$$

在第 $n$ 步，取 $0 < \rho_n < 1/n$，使得
$$
\inf_{0 < \varepsilon' < \rho_n} \inf_{y \in U} \left\| \frac{y - x - th}{t} \right\| < \frac{1}{2^{n+1}}.
$$

对每个 $n$，关联点 $t_n$（其中 $0 < t_n < \rho_n$）和 $y_n \in U$，使得
$$
\inf_{0 < \varepsilon' < \rho_n} \inf_{y \in U} \left\| \frac{y - x - th}{t} \right\| \le \left\| \frac{y_n - x - t_n h}{t_n} \right\| \le \inf_{0 < \varepsilon' < \rho_n} \left\| \frac{y - x - th}{t} \right\| + \frac{1}{2^{n+1}}
$$
$$
\Rightarrow \left\| \frac{y_n - x}{t_n} - h \right\| < \frac{1}{2^{n+1}} + \frac{1}{2^{n+1}} = \frac{1}{2^n} \text{ and } 0 < t_n < 1/n.
$$

因此，根据定义，$h \in T_U(x)$。要证明 $T_U(x)$ 是闭集，考虑 $T_U(x)$ 闭包中的 $h$ 并证明 $h \in T_U(x)$。设 $\{h_n\} \subset T_U(x)$ 为满足 $h_n \to h$ 和
$$
\liminf_{\rho \searrow 0} \frac{d_U(x + th_n)}{t} = 0.
$$

的数列。但是，由于 $d_U$ 是 Lipschitz 常数为 1，
$$
0 \le \frac{d_U(x + th)}{t} \le \frac{d_U(x + th_n)}{t} + \frac{\|d_U(x + th) - d_U(x + th_n)\|}{t}
$$
$$
\le \frac{d_U(x + th_n)}{t} + \|h - h_n\|
$$
$$
\Rightarrow 0 \le \liminf_{\rho \searrow 0} \frac{d_U(x + th)}{t} \le \liminf_{\rho \searrow 0} \frac{d_U(x + th_n)}{t} + \|h - h_n\| = \|h - h_n\|.
$$

所以，当 $n$ 趋于无穷大时，下极限为 0 且 $h \in T_U(x)$。

性质 (4.4) 根据元素 $h \in T_U(x)$ 的定义成立：存在数列 $\{t_m > 0 : m \ge 1\}$，使得当 $m$ 趋于无穷大时 $t_m \to 0$，并且对于每个 $m$，存在点 $x_m \in U$ 使得

$$
\frac{x_m - x}{t_m} \to h \Rightarrow \frac{1}{t_m}(x_m - x) \in \mathbb{R}^+(U-x) \Rightarrow h \in S_U(x) = \overline{\mathbb{R}^+(U-x)}
$$

且必然有 $T_U(x) \subset S_U(x)$。

(ii) 根据定义，$U \subset \overline{U}$ 蕴含 $T_U(x) \subset T_{\overline{U}}(x)$ 和 $S_U(x) \subset S_{\overline{U}}(x)$。设 $h \in T_{\overline{U}}(x)$。对于每个 $m \ge 1$，存在数列 $t_m$（其中 $0 < t_m < 1/m$）和 $y_m \in \overline{U}$，使得

$$
\left\| \frac{y_m - x}{t_m} - h \right\| < 1/(2m).
$$

由于 $y_m \in \overline{U}$，存在 $x_m \in U$ 使得

$$
\|x_m - y_m\| < t_m / (2m).
$$

因此我们构造了数列 $\{t_m\}$（其中 $0 < t_m < 1/m$）和 $\{x_m\} \subset U$，使得

$$
\forall m \ge 1, \left\| \frac{x_m - x}{t_m} - h \right\| \le \left\| \frac{y_m - x}{t_m} - h \right\| + \left\| \frac{y_m - x_m}{t_m} \right\| < 1/m.
$$

因此，$h \in T_U(x)$ 且 $T_{\overline{U}}(x) \subset T_U(x)$。对于另一个锥，只需注意 $\mathbb{R}^+(U-x) \subset \mathbb{R}^+(\overline{U}-x) \subset \mathbb{R}^+(\overline{U}-x)$。

(iii) 根据第 2 章定理 7.1(i)，$\mathbb{R}^n$ 的凸子集的闭包是凸的。结合部分 (i)，现在只需证明当 $U$ 为凸集时，对于任意 $x \in \overline{U}$（根据第 2 章定理 7.1(i)，$\overline{U}$ 为凸集），有 $S_U(x) \subset T_U(x)$。我们进行如下构造。对于每个 $y \in U$ 和 $\lambda > 0$，取 $t_0 = \min\{1, \lambda^{-1}\}$，并对每个 $t \in ]0, t_0]$，令 $x(t) = x + t\lambda(y-x)$。由于 $0 < t\lambda < 1$ 且 $\overline{U}$ 为凸集，故 $x(t) = (1-t\lambda)x + t\lambda y \in \overline{U}$。最后，

$$
\frac{x(t) - x}{t} = \lambda(y-x) \text{ (independent of } t\text{).}
$$

根据注解 4.1，对于所有 $\lambda > 0$ 和 $y \in U$，有 $\lambda(y-x) \in T_U(x)$。因此，

$$
\mathbb{R}^+(U-x) = \{\lambda(y-x) : \lambda > 0, y \in U\} \subset T_{\overline{U}}(x) = T_U(x)
$$

根据部分 (ii)。将此结果与部分 (i) 的结果结合，得到

$$
\mathbb{R}^+(U-x) \subset T_U(x) \subset \overline{\mathbb{R}^+(U-x)} = S_U(x)
$$

并且，始终根据部分 (i)，$T_U(x)$ 是闭集，故得到

$$
\overline{\mathbb{R}^+(U-x)} \subset T_U(x) \subset \overline{\mathbb{R}^+(U-x)} \Rightarrow T_U(x) = S_U(x).
$$

我们还知道根据部分 (i)，$T_U(x)$ 是原点处的闭锥。还需证明它是凸的。这等价于证明 $C = \mathbb{R}^+(U-x)$ 是凸的，因为 $S_U(x)$ 是 $C$ 的闭包，而凸集的闭包也是凸的（根据第 2 章定理 7.1(i)）。

回到定理 3.1，$C$ 满足第一个条件。确实，对于所有 $\lambda > 0$ 和 $s \in C$，存在 $\alpha > 0$ 和 $y \in U$ 使得 $s = \alpha(y - x)$。对于 $\lambda > 0$，这意味着 $\lambda s = \lambda \alpha(y - x) = (\lambda \alpha)(y - x) \in \mathbb{R}^+(U - x) = C$。至于第二个条件，我们必须证明对于 C 中的所有 $y_1$ 和 $y_2$，它们的和属于 C。存在 $\lambda_1 > 0, \lambda_2 > 0$ 和 $x_1, x_2 \in U$ 使得 $y_1 = \lambda_1(x_1 - x)$ 和 $y_2 = \lambda_2(x_2 - x)$。由于 $\lambda_1 + \lambda_2 > 0$，则根据 U 的凸性，

$$
y_1 + y_2 = \lambda_1(x_1 - x) + \lambda_2(x_2 - x)
$$
$$
= (\lambda_1 + \lambda_2) \left[ \frac{\lambda_1}{\lambda_1 + \lambda_2} x_1 + \frac{\lambda_2}{\lambda_1 + \lambda_2} x_2 - x \right] \in \mathbb{R}^+(U - x).
$$

根据定理 3.1，$C$ 是凸的，且其闭包 $S_U(x)$ 也是凸的。$\square$

### 4.3 Clarke 切锥及其他切锥

Bouligand 锥不是在必要最优性条件语境下可使用的唯一近似锥。关于此类锥的相当完整的描述可见 J.-P. AUBIN 和 H. FRANKOWSKA 的著作 [1, Chap. 4]。例如，Clarke 切锥

$$
C_U(x) \stackrel{\text{def}}{=} \left\{ h \in \mathbb{R}^n : \limsup_{\substack{\lambda \searrow 0 \ x' \in \overline{U} \to x}} \frac{d_U(x' + th)}{t} = 0 \right\},
$$
(4.7)

中间锥或邻近锥

$$
T_U^b(x) \stackrel{\text{def}}{=} \left\{ h \in \mathbb{R}^n : \lim_{\lambda \searrow 0} \frac{d_U(x + th)}{t} = 0 \right\},
$$
(4.8)

以及 Dubovitskii–Miliutin 锥$^7$

$$
D_U(x) \stackrel{\text{def}}{=} \{ h \in \mathbb{R}^n : \exists B_\epsilon(h), \epsilon > 0, \forall k \in B_\epsilon(h) \text{ and } \forall 0 < t < \epsilon, \ x + tk \in U \}
$$
$$
\Rightarrow \forall x \in \text{int } U, \quad D_U(x) = \mathbb{R}^n \quad \text{and} \quad \forall x \in \partial U, \quad D_U(x) = \overline{\text{co}} T_U(x).
$$

所以 $D_U(x)$ 是一个开锥且 $D_U(x) \subset T_U^b(x) \subset T_U(x)$。

### 定理 4.2. 设 $U \subset \mathbb{R}^n$ 非空且 $x \in \overline{U}$。

- (i) $C_U(x)$、$T_U^b(x)$ 和 $T_U(x)$ 是原点处的闭锥，且

  $$
  C_U(x) \subset T_U^b(x) \subset T_U(x).
  $$
  (4.9)

  此外，$C_{\overline{U}}(x) = C_U(x)$，$T_{\overline{U}}^b(x) = T_U^b(x)$，且 $T_{\overline{U}}(x) = T_U(x)$。

- (ii) $C_U(x)$ 是原点处的闭凸锥。

- (iii) 若 U 为凸集，则 $C_U(x) = T_U^b(x) = T_U(x)$。





**证明.** (i) 由定义可知，\(T_U^p(x) \subset T_U(x)\)。令 \(h \in C_U(x)\)。由于对 \(x' \in \overline{U}\) 有 \(d_U(x') = 0\)，

```
\limsup_{\substack{t \downarrow 0 \\ x' \in \overline{U} \to x \\ x' \notin U \to x}} \frac{d_U(x' + th) - d_U(x')}{t} = \limsup_{\substack{t \downarrow 0 \\ x' \notin U \to x \\ x' \in \overline{U} \to x}} \frac{d_U(x' + th)}{t} = 0
```

并且，由于函数 \(d_U\) 为正，

```
0 = \limsup_{\substack{t \downarrow 0 \\ x' \in \overline{U} \to x \\ x' \notin U \to x}} \frac{d_U(x' + th) - d_U(x')}{t} \ge \liminf_{\substack{t \downarrow 0 \\ x' \notin U \to x \\ x' \in \overline{U} \to x}} \frac{d_U(x' + th) - d_U(x')}{t} \ge 0
\Rightarrow \lim_{\substack{t \downarrow 0 \\ x' \in \overline{U} \to x \\ x' \notin U \to x}} \frac{d_U(x' + th) - d_U(x')}{t} = 0.
```

在 \(C_U(x)\) 的定义中，limsup 可以替换为 lim。而且，由于 \(x \in \overline{U}\)，

```
0 = \limsup_{\substack{t \downarrow 0 \\ x' \in \overline{U} \to x}} \frac{d_U(x' + th) - d_U(x')}{t} \ge \limsup_{\substack{t \downarrow 0 \\ x' \notin U \to x}} \frac{d_U(x + th) - d_U(x)}{t}
\liminf_{\substack{t \downarrow 0 \\ x' \notin U \to x}} \frac{d_U(x + th) - d_U(x)}{t} \ge \liminf_{\substack{t \downarrow 0 \\ x' \notin U \to x \\ x' \in \overline{U} \to x}} \frac{d_U(x' + th) - d_U(x')}{t} = 0
\Rightarrow dd_U(x; h) = \lim_{\substack{t \downarrow 0 \\ x' \in \overline{U} \to x}} \frac{d_U(x' + th) - d_U(x)}{t} = 0.
```

我们已经证明 \(T_U(x)\) 是 0 处的闭锥。证明与 \(T_U^p(x)\) 和 \(C_U(x)\) 的证明基本相同。它们是 0 处的锥，因为 lim 和 limsup 具有正齐次性，并且它们是闭集，因为 \(d_U\) 是一致 Lipschitz 连续的。

(ii) 对于 \(h, k \in C_U(x)\) 和 \(\lambda \in ]0, 1[\)，以及 \(x' \to x, t \searrow 0\)，

```
0 \le \frac{d_U(x' + t(\lambda h + (1-\lambda)k)) - d_U(x')}{t}
\le \frac{d_U(x' + t\lambda h + t(1-\lambda)k) - d_U(x' + t\lambda h)}{t} + \frac{d_U(x' + t\lambda h) - d_U(x')}{t}.
```

由于 \(t\lambda \searrow 0\) 和 \(t(1-\lambda) \searrow 0\)，

```
0 \le \frac{d_U(x' + t(\lambda h + (1-\lambda)k)) - d_U(x')}{t}
\le (1-\lambda) \frac{d_U(x' + t\lambda h + t(1-\lambda)k) - d_U(x' + t\lambda h)}{t(1-\lambda)} + \lambda \frac{d_U(x' + t\lambda h) - d_U(x')}{t\lambda}.
```

作变量变换后取 limsup，
\[\Rightarrow 0 \le \limsup_{\substack{t \searrow 0 \\ x' \in \overline{U} \to x}} \frac{d_U(x' + t(\lambda h + (1-\lambda)k)) - d_U(x')}{t}
\le (1-\lambda) \limsup_{\substack{t \searrow 0 \\ x' \in \overline{U} \to x}} \frac{d_U(x' + t\lambda h + t(1-\lambda)k) - d_U(x' + t\lambda h)}{t(1-\lambda)}
+ \lambda \limsup_{\substack{t \searrow 0 \\ x' \in \overline{U} \to x}} \frac{d_U(x' + t\lambda h) - d_U(x')}{t\lambda}.\)

在右侧取任意 \(x' \to x\)，
\[0 \le \limsup_{\substack{t \searrow 0 \\ x' \in \overline{U} \to x}} \frac{d_U(x' + t(\lambda h + (1-\lambda)k)) - d_U(x')}{t}
\le (1-\lambda) \limsup_{\substack{t \searrow 0 \\ x' \in \overline{U} \to x}} \frac{d_U(x' + tk) - d_U(x')}{t} + \lambda \limsup_{\substack{t \searrow 0 \\ x' \in \overline{U} \to x}} \frac{d_U(x' + th) - d_U(x')}{t} = 0,\)

因此，\(C_U(x)\) 是凸集。

(iii) 鉴于定理 4.1(i)，只需证明 \(\mathbb{R}^+(U - x) \subset C_U(x)\)。由此及 \(C_U(x)\) 是闭集的事实，
\[\overline{\mathbb{R}^+(U - x)} \subset C_U(x) \subset S_U(x) = \overline{\mathbb{R}^+(U - x)}.\)

给定 \(h \in \mathbb{R}^+(U - x)\)，存在 \(y \in U\) 和 \(\tau > 0\) 使得 \(h = (y - x)/\tau\)。则 \(y = x + \tau h \in \overline{U}\)，且由于 \(\overline{U}\) 是凸集，
\[\forall t \in [0, \tau], \quad x + th = \left(1 - \frac{t}{\tau}\right)x + \frac{t}{\tau}(x + \tau h) \in \overline{U}.\)

对于任意序列 \(\{x_n\} \subset \overline{U}, x_n \to x\) 和 \(t_n \searrow 0\)，
\[x_n + t_n h = \underbrace{\left(1 - \frac{t_n}{\tau}\right)x_n + \frac{t_n}{\tau}y + t_n \frac{x_n - x}{\tau}}_{y_n \in \overline{U}}.\)

利用 \(d_U\) 是 Lipschitz 连续且 \(d_U(y_n) = 0\) 的事实，
\[0 \le \frac{d_U(x_n + t_n h)}{t_n} \le \frac{d_U(y_n)}{t_n} + \left\| \frac{x_n - x}{\tau} \right\| = \left\| \frac{x_n - x}{\tau} \right\| \to 0\)

且 \(h \in C_U(x)\)。

### 5 正交、转置与对偶锥

#### 5.1 正交与转置

回顾 \(\mathbb{R}^n\) 子集 \(U\) 的正交集的定义（见第 2 章 (8.4)）：

$$U^\perp \stackrel{\text{def}}{=} \{ y \in \mathbb{R}^n \text{ such that } y \cdot x = 0, \forall x \in U \}.$$

我们有一组初步性质。

**定理 5.1.** 设 \(U \subset \mathbb{R}^n\)。

- (i) \(U^\perp\) 是 \(\mathbb{R}^n\) 的线性子空间，且 \(U \subset (U^\perp)^\perp\)。
- (ii) 对于任意 \(U_1 \subset U_2\)，有 \(U_2^\perp \subset U_1^\perp\)。
- (iii) \(U^\perp = (\text{span } U)^\perp\)。
- (iv) 若 \(U = S\) 为 \(\mathbb{R}^n\) 的非空线性子空间，则
  $$(S^\perp)^\perp = S.$$
- (v) 对任意 \(U \subset \mathbb{R}^n\)，\((U^\perp)^\perp = \text{span } U\)。

**证明.** (i) 确实，对所有 \(x \in U\) 和所有 \(y_1, y_2 \in U^\perp\) 及 \(\alpha, \beta \in \mathbb{R}\)，

$$(\alpha y_1 + \beta y_2) \cdot x = \alpha y_1 \cdot x + \beta y_2 \cdot x = 0$$

且 \(\alpha y_1 + \beta y_2 \in U^\perp\)。令 \(x \in U\)。由 \(U^\perp\) 的定义，对所有 \(y \in U^\perp\)，有 \(y \cdot x = 0\)。但由 \((U^\perp)^\perp\) 的定义，\(x \in (U^\perp)^\perp\) 且 \(U \subset (U^\perp)^\perp\)。

(ii) 对所有 \(h \in U_2^\perp\)，对所有 \(x \in U_2\) 有 \(h \cdot x = 0\)。由于 \(U_1 \subset U_2\)，得 \(h \in U_1^\perp\)。

(iii) 由于 \(U \subset \text{span } U\)，由 (ii) 得 \((\text{span } U)^\perp \subset U^\perp\)。反之，考虑 \(U\) 中两个元素 \(x, y\) 的线性组合 \(\alpha x + \beta y\)。我们有

$$\forall h \in U^\perp, \quad h \cdot (\alpha x + \beta y) = \alpha h \cdot x + \beta h \cdot y = \alpha 0 + \beta 0 = 0$$

且 \(h \in (\text{span } U)^\perp\)。

(iv) 由部分 (i) 可知 \(S \subset (S^\perp)^\perp\)。一般来说，逆命题不成立，但对线性子空间成立。给定任意 \(z \in (S^\perp)^\perp\)，考虑以下极小化问题：

$$\inf_{x \in S} f(x), \quad f(x) \stackrel{\text{def}}{=} \frac{1}{2} \| x - z \|^2.$$

该问题在 \(S\) 中有解 \(x_0\)。确实，\(f\) 在无穷处具有增长性质（定理 5.5，第 2 章）。因此它在 \(S\) 中具有紧下截集（定理 5.4，第 2 章）。最后，\(f\) 在 \(\mathbb{R}^n\) 上也是连续的，且 \(S\) 在 \(\mathbb{R}^n\) 中是闭集。然后，由定理 3.1，存在极小化点 \(x_0 \in S\)。我们现在证明 \(x_0 = z\)。由于 \(f\) 是凸的（其黑森矩阵是单位矩阵）且在 \(\mathbb{R}^n\) 上为 \(C^{(1)}\) 类。由定理 3.2 的推论 1 (i)，极小化点 \(x_0\) 由 (3.7) 完全刻画：

$$0 = \nabla f(x_0) \cdot h = (x_0 - z) \cdot h, \quad \forall h \in S. \quad (5.1)$$

因此，\(x_0 - z \in S^\perp\)。由于 \(x_0 \in S\) 且按假设 \(z \in (S^\perp)^\perp\)，我们有

\((x_0 - z) \cdot x_0 = 0 \quad \text{and} \quad (x_0 - z) \cdot z = 0 \implies \|x_0 - z\|^2 = 0.\)

因此，\(z = x_0 \in S\) 且 \((S^\perp)^\perp \subset S\)。证明完成。

(v) 由部分 (iii) 和 (iv) 得出。

考虑线性映射 \(A : \mathbb{R}^n \rightarrow \mathbb{R}^m\)（可由一个 \(m \times n\) 矩阵表示）。记 Im \(A\) 和 Ker \(A\) 分别为 \(A\) 的像和核。

\(\text{Im } A \stackrel{\text{def}}{=} \{ y \in \mathbb{R}^m : \exists x \in \mathbb{R}^n \text{ such that } Ax = y \} \subset \mathbb{R}^m \quad (5.2)\)

\(\text{Ker } A \stackrel{\text{def}}{=} \{ x \in \mathbb{R}^n : Ax = 0 \} \subset \mathbb{R}^n. \quad (5.3)\)

集合 Ker \(A\) 由 \(A\) 的连续性为闭集且是线性子空间；集合 Im \(A\) 由线性性及 \(\mathbb{R}^n\) 有限维的事实为闭集。

定义 \(A : \mathbb{R}^n \rightarrow \mathbb{R}^m\) 的转置或伴随映射 \(A^T : \mathbb{R}^m \rightarrow \mathbb{R}^n\) 如下。对所有 \(y \in \mathbb{R}^m\)，映射 \(x \mapsto y \cdot Ax : \mathbb{R}^n \rightarrow \mathbb{R}\) 是线性的。因此，存在唯一向量 \(a(y) \in \mathbb{R}^n\) 使得

\(\forall x \in \mathbb{R}^n, \quad a(y) \cdot x = y \cdot Ax\)

这诱导了一个映射

\(y \mapsto A^T y \stackrel{\text{def}}{=} a(y) : \mathbb{R}^m \rightarrow \mathbb{R}^n.\)

它是线性的。确实，对所有 \(\alpha, \beta \in \mathbb{R}\) 和 \(y_1, y_2 \in \mathbb{R}^m\)，我们有

\(\begin{aligned} \forall x \in \mathbb{R}^n, \quad a(\alpha y_1 + \beta y_2) \cdot x &= (\alpha y_1 + \beta y_2) \cdot Ax = \alpha y_1 \cdot Ax + \beta y_2 \cdot Ax \ &= a(\alpha y_1) \cdot x + \beta a(y_2) \cdot x \ &= (\alpha a(y_1) + \beta a(y_2)) \cdot x \ \implies a(\alpha y_1 + \beta y_2) &= \alpha a(y_1) + \beta a(y_2). \end{aligned}\)

由构造，\(A^T\) 满足恒等式

\(\forall x \in \mathbb{R}^n, y \in \mathbb{R}^m, \quad y \cdot Ax = A^T y \cdot x. \quad (5.4)\)

若 \(A_{ij} = A e_i^n \cdot e_j^m\) 是 \(A\) 在 \(\mathbb{R}^n\) 和 \(\mathbb{R}^m\) 的标准正交基 \((e_i^n : 1 \le i \le n)\) 和 \((e_j^m : 1 \le j \le m)\) 下关联的 \(n \times m\) 矩阵，则 \(A^T\) 关联的 \(m \times n\) 矩阵由 \((A^T)_{ij} = A_{ji}\) 给出。

### 定理 5.2. 设 \(A : \mathbb{R}^n \rightarrow \mathbb{R}^m\) 为线性。

- (i) 则

\((A^T)^T = A \quad (5.5)\)

\([\text{Im } A]^\perp = \text{Ker}(A^T) \quad (5.6)\)

\([\text{Ker } A]^\perp = \text{Im}(A^T). \quad (5.7)\)

- (ii) (闭)凸集 \(U\) 的像 \(AU\) 是 (闭)凸集；0 处的 (闭)锥 \(U\) 的像 \(AU\) 是 0 处的 (闭)锥。





证明。(i) (a) 对于所有 $x \in \mathbb{R}^n$ 和 $y \in \mathbb{R}^m$，

$Ax \cdot y = x \cdot A^\top y = (A^\top)^\top x \cdot y.$

因此，

\(\forall y \in \mathbb{R}^m, \ Ax \cdot y = (A^\top)^\top x \cdot y, \ \Rightarrow \forall x \in \mathbb{R}^n, \ Ax = (A^\top)^\top x, \ \Rightarrow A = (A^\top)^\top.\)

(b) 根据定义，

$[Im A]^\perp = \{ y \in \mathbb{R}^m : Ax \cdot y = 0, \ \forall x \in \mathbb{R}^n \}.$

但是

$0 = Ax \cdot y = x \cdot A^\top y, \ \forall x \in \mathbb{R}^n \ \Rightarrow A^\top y = 0 \ \Rightarrow y \in \text{Ker } A^\top.$

反之，

$y \in \text{Ker } A^\top \ \Rightarrow A^\top y = 0 \ \Rightarrow \forall x \in \mathbb{R}^n, \ x \cdot A^\top y = 0$

且

$0 = x \cdot A^\top y = Ax \cdot y, \ \forall x \in \mathbb{R}^n \ \Rightarrow y \in [Im A]^\perp.$

(c) 通过将 (5.6) 中的 $A$ 替换为 $A^\top$ 并使用恒等式 (5.5)，

$[Im A^\top]^\perp = \text{Ker } (A^\top)^\top = \text{Ker } A \ \Rightarrow ([Im A^\top]^\perp)^\perp = (\text{Ker } A)^\perp.$

最后，根据定理 5.1，由于 $Im A^\top$ 是线性子空间 $(Im A^\top)^{\perp \perp} = Im A^\top.$

(ii) 根据线性性质，凸（锥）的像是凸（锥）。对于闭集，为每个 $x \in \mathbb{R}^n$ 引入 *等价类* $[x] = x + \text{Ker } A$ 的 *商空间* $\mathbb{R}^n / \text{Ker } A$。由于 $A$ 是线性的，$A[x] = A(x + \text{Ker } A) = \{Ax\}$ 且映射

$[x] \mapsto \tilde{A}[x] \stackrel{\text{def}}{=} Ax : \mathbb{R}^n / \text{Ker } A \to \text{Im } A$

定义良好、线性且双射。因此，$\tilde{A}$ 和 $\tilde{A}^{-1}$ 是连续的，任何闭集 $[U]$ 的像是闭集。由于 $AU = \tilde{A}[U]$，$AU$ 是闭集。$\square$

### 5.2 对偶锥

我们现在通过仅要求正性而非等于零来削弱正交性的概念。

#### 定义 5.1。

令 $U \subset \mathbb{R}^n$。

- (i) 与 $U$ 关联的集合

$U^* \stackrel{\text{def}}{=} \{ y \in \mathbb{R}^n : y \cdot x \ge 0, \ \forall x \in U \}.$ (5.8)

如果 $U = \varnothing$，则 $U^* = \mathbb{R}^n$。集合 $U^*$ 将被称为 $U$ 的对偶。$\square$

- (ii) 定义 $U$ 的 *双对偶* $U^{**}$ 为 $(U^*)^*$。$\square$

集合 \( U^* \) 证明是 $\mathbb{R}^n$ 中的一个闭凸锥。因此，即使 $U$ 在 $\mathbb{R}^n$ 中不是一个锥，我们也将称 \( U^* \) 为 $U$ 的对偶锥。\( U^* \) 的对偶 \( U^{**} \) 将被称为 $U$ 的双对偶锥。

### 定理 5.3。

给定 \( U \subseteq \mathbb{R}^n \)，集合 \( U^* \) 是 $\mathbb{R}^n$ 中的一个闭凸锥。

**证明。** 我们首先证明对于所有 \( \lambda > 0 \) 和 \( h \in U^* \)，\( \lambda h \in U^* \)。确实，根据定义，
\( h \cdot x \ge 0, \forall x \in U \text{ and } \lambda > 0 \Rightarrow (\lambda h) \cdot x = \lambda h \cdot x \ge 0. \)
因此，\( U^* \) 是 $\mathbb{R}^n$ 中的一个锥。要证明凸性，使用定理 3.1。只需验证 (3.3) 成立。对于 \( U^* \) 中的所有 \( h_1 \) 和 \( h_2 \)，
\( (h_1 + h_2) \cdot x = h_1 \cdot x + h_2 \cdot x \ge 0, \forall x \in U \)
因为每一项对于所有 \( x \in U \) 都是正的。最后，要证明 \( U^* \) 是闭的，我们表明 \( U^* \) 的所有极限点 \( h \) 都属于 \( U^* \)。确实，如果
\( \exists \{h_n\} \subset U^* \text{ such that } h_n \to h, \)
那么，根据内积的连续性，对于 \( U \) 中的所有 x，
\( 0 \le h_n \cdot x \to h \cdot x \Rightarrow \forall x \in U, \ h \cdot x \ge 0. \)
这证明了 \( U^* \) 是闭的，并完成了证明。

### 示例 5.1。

令 \( U = \mathbb{R}^n \)。根据定义，\( h \in (\mathbb{R}^n)^* \) 当且仅当
\( \forall x \in \mathbb{R}^n, \ h \cdot x \ge 0 \Rightarrow h \cdot (\pm x) \ge 0 \Rightarrow \pm h \cdot x \ge 0 \Rightarrow h \cdot x = 0. \)
由于这对所有 \( x \in \mathbb{R}^n \) 都成立，\( h = 0 \) 且 \( (\mathbb{R}^n)^* = \{0\} \)。

### 示例 5.2。

令 \( U = B_r(0) \)，其中 \( r > 0 \)。根据定义，\( h \in B_r(0)^* \) 当且仅当
\( \forall x \in B_r(0), \ h \cdot x \ge 0 \Rightarrow h \cdot (\pm x) \ge 0 \Rightarrow \pm h \cdot x \ge 0 \Rightarrow h \cdot x = 0. \)
此外，对于所有 \( 0 \neq x \in \mathbb{R}^n \)，
\( \frac{r}{2\|x\|}x \in B_r(0) \text{ and } h \cdot \left( \frac{r}{2\|x\|}x \right) = 0 \Rightarrow \forall x \in \mathbb{R}^n, \ h \cdot x = 0 \)
并且必然 \( h = 0 \) 且 \( B_r(0)^* = \{0\} \)。

### 示例 5.3。

令 \( U = \{(x,y) : y \ge 0\} \)。根据定义，\( h = (x^*, y^*) \in U^* \) 当且仅当
\( \forall x \in \mathbb{R}, \forall y \ge 0, \ x^*x + y^*y \ge 0 \)
\( \Rightarrow \forall x \in \mathbb{R}, \ x^*x \ge 0 \text{ and } \forall y \ge 0, \ y^*y \ge 0 \Rightarrow x^* = 0 \text{ and } y^* \ge 0. \)
反之，如果 \( x^* = 0 \) 且 \( y^* \ge 0 \)，那么对于所有 \( x \in \mathbb{R} \) 和所有 \( y \ge 0 \)，
\( x^*x + y^*y = y^*y \ge 0 \Rightarrow (x^*, y^*) \in U^* \)
且 \( U^* = \{(x^*, y^*) : y^* \ge 0 \text{ 且 } x^* = 0\} \)。

### 示例 5.4。

令 $U = \{(x, y) : x \ge 0 \text{ 且 } y \ge 0\}$。根据定义，$(x^*, y^*) \in U^*$ 当且仅当

$\forall x \ge 0, \forall y \ge 0, \quad x^* x + y^* y \ge 0$

$\Rightarrow \forall x \ge 0, \quad x^* x \ge 0 \text{ and } \forall y \ge 0, \quad y^* y \ge 0 \Rightarrow x^* \ge 0 \text{ and } y^* \ge 0.$

反之，如果 $x^* \ge 0$ 且 $y^* \ge 0$，那么对于所有 $x \ge 0$ 和所有 $y \ge 0$，

$x^* x + y^* y \ge 0 \Rightarrow (x^*, y^*) \in U^*$

且 $U^* = \{(x^*, y^*) : y^* \ge 0 \text{ 且 } x^* \ge 0\} = U.$

我们将需要以下性质。

### 定理 5.4。

(i) 对于 $\mathbb{R}^n$ 的任何子集 $U_1$ 和 $U_2$，

$U_1 \subset U_2 \Rightarrow U_2^* \subset U_1^*.$ (5.9)

(ii) 给定 $U \subset \mathbb{R}^n$，

$(\overline{U})^* = U^*, \quad (\mathbb{R}^+ U)^* = U^*, \quad (\text{co } U)^* = U^*, \quad (\overline{\mathbb{R}^+ \text{co } U})^* = U^*,$ (5.10)

其中 co $U$ 是 $U$ 的凸包：

$\text{co } U \stackrel{\text{def}}{=} \{ \lambda x + (1 - \lambda) y : \forall x, y \in U, \lambda \in [0, 1] \}.$ (5.11)

### 注释 5.1。

给定 $U \subset \mathbb{R}^n$ 使得 $0 \in \text{int } U$，则 $U^* = \{0\}$。确实，存在一个球 $B_r(0) \subset U$。因此，根据示例 5.2，$U^* \subset B_r(0)^* = \{0\}$。

### 定理 5.4 的证明。

(i) 对于所有 $h \in U_2^*$，

$h \cdot x \ge 0, \quad \forall x \in U_2$

并且由于 $U_1 \subset U_2$，

$h \cdot x \ge 0, \quad \forall x \in U_1 \quad \Rightarrow \quad h \in U_1^*.$

(ii) (a) $((\overline{U})^* = U^*)$ 根据部分 (i)，$U \subset \overline{U}$ 蕴含 $(\overline{U})^* \subset U^*$。如果 $h \in U^*$ 且 $x \in \overline{U}$，那么存在一个序列 $\{x_n\} \subset U$ 使得 $x_n \to x$。由于 $h \in U^*$，那么

$h \cdot x_n \ge 0, \quad \forall n,$

并且，根据标量积的连续性，取极限，

$h \cdot x \ge 0 \quad \Rightarrow \forall h \in U^*, \quad h \cdot x \ge 0, \quad \forall x \in \overline{U} \quad \Rightarrow h \in \overline{U}^*.$

(b) ($U^* = (\mathbb{R}^+ U)^*$) 根据部分 (i)，$U \subset \mathbb{R}^+ U$ 蕴含 $(\mathbb{R}^+ U)^* \subset U^*$。给定 $h \in U^*$，对于所有 $x \in U$ 和 $\lambda > 0$，

$h \cdot (\lambda x) = \lambda h \cdot x \ge 0 \quad \Rightarrow h \in (\mathbb{R}^+ U)^*.$

(c) ($U^* = (co U)^*$) 根据部分 (i)，$U \subset co U$ 蕴含 $(co U)^* \subset U^*$。给定 $x^* \in U^*$，对于 $U$ 中的所有 $x$ 和 $y$ 以及 $\lambda \in [0, 1]$，

$x^* \cdot (\lambda x + (1 - \lambda)y) = \lambda x^* \cdot x + (1 - \lambda)x^* \cdot y \ge 0 \Rightarrow x^* \in (co U)^*.$

从前三个恒等式，我们得到第四个

$(\overline{\mathbb{R}^+ co U})^* = (\mathbb{R}^+ co U)^* = (co U)^* = U^*.$

对偶性不区分 $\mathbb{R}^n$ 的子集 $U$ 与由 $U$ 在 $\mathbb{R}^n$ 中生成的闭凸锥。

### 定理 5.5。

(i) 对于任何 $U \subset \mathbb{R}^n$，$U \subset (U^*)^*$ 并且如果 $U = C$，$\mathbb{R}^n$ 中的一个非空闭凸锥，那么

$C = (C^*)^*.$ (5.12)

对于所有 $U \subset \mathbb{R}^n$，

$(U^*)^* = \overline{\mathbb{R}^+ co U}.$ (5.13)

(ii) 令 $U_1 \subset \mathbb{R}^n$ 并令 $U_2$ 为 $\mathbb{R}^n$ 中的一个闭凸锥。那么

$U_1 \subset U_2 \Longleftrightarrow U_2^* \subset U_1^*.$ (5.14)

证明。(i) 如果 $x \in U$，那么根据 $U^*` 的定义，

$\forall x^* \in U^*, x^* \cdot x \ge 0 \Rightarrow x \in (U^*)^* \Rightarrow U \subset (U^*)^*.$

现在假设 $U = C`，$\mathbb{R}^n` 中的一个闭凸锥。给定 $z \in (C^*)^*`，考虑以下极小化问题：

$\inf_{x \in C} f(x), f(x) \stackrel{\text{def}}{=} \frac{1}{2} \| x - z \|^2.$

这个问题在 $x_0 \in C` 处有唯一解。确实，$f` 是连续的且 $C` 是闭凸集。此外，$f` 在无穷处具有增长性质（第 2 章定理 5.5）。因此它在 $C` 中具有有界下截面（第 2 章定理 5.4）。然后根据第 2 章定理 5.3，存在一个极小化点 $x_0 \in C`。由于 $f` 在 $\mathbb{R}^n` 上是 $C^2` 类且其黑森矩阵是单位矩阵，$f` 是严格凸的且 $x_0 \in C` 是唯一的。此外，由于 $C` 是 $\mathbb{R}^n` 中的一个闭凸锥，极小化点 $x_0 \in C` 由定理 3.2 的推论 1(iii) 中的 (3.10) 完全刻画：

$\nabla f(x_0) \cdot x_0 = (x_0 - z) \cdot x_0 = 0 \text{ and } \forall x \in C, \nabla f(x_0) \cdot x - (x_0 - z) \cdot x \ge 0.$ (5.15)

我们现在证明 $x_0 = z`。根据 $C^*` 的定义，(5.15) 中的第二个不等式蕴含

$(x_0 - z) \in C^*.$ (5.16)

另一方面，从 (5.15) 中的第一个等式，

$\| x_0 - z \|^2 = (x_0 - z) \cdot x_0 - (x_0 - z) \cdot z = -(x_0 - z) \cdot z$ (5.17)




由于 \( z \in (C^*)^* \) 且 \( (x_0 - z) \in C^* \),

\( (x_0 - z) \cdot z \ge 0 \Rightarrow \|x_0 - z\|^2 \le 0 \Rightarrow z = x_0 \in C. \) (5.18)

因此，\( (C^*)^* \subset C \)，这完成了 (i) 第一部分的证明。

最后，由定理 5.4 中 (5.10) 的最后一个恒等式，\( (\mathbb{R}^+ \text{co } U)^* = U^* \)，并且由于 \( \overline{\mathbb{R}^+ \text{co } U} \) 是 \( \mathbb{R}^n \) 中的一个闭凸锥，\( (U^*)^* = ((\overline{\mathbb{R}^+ \text{co } U})^*)^* = \overline{\mathbb{R}^+ \text{co } U} \)。

(ii) 这是 (i) 的推论，因为 \( (U_1^*)^* \supset U_1, (U_2^*)^* = U_2 \)，并且

\( U_1 \subset U_2 \Rightarrow U_2^* \subset U_1^* \Rightarrow U_1 \subset (U_1^*)^* \subset (U_2^*)^* = U_2 \Rightarrow U_1 \subset U_2. \) (5.19)

根据定理 5.4(i)。

作为对偶锥之前定理的一个应用，考虑由一个线性等式或不等式约束指定的集合 \( U \)。

### 定理 5.6。

- (i) 如果 \( S \) 是 \( \mathbb{R}^n \) 的一个线性子空间，则 \( S^* = S^\perp \)，其中

\( S^\perp = \{h \in \mathbb{R}^n : h \cdot x = 0, \forall x \in S\}.\) (5.20)

- (ii) 给定 \( a \in \mathbb{R}^n \)，考虑 \( \mathbb{R}^n \) 中的凸锥

\( U_1 = \{x \in \mathbb{R}^n : a \cdot x = 0\}, U_2 = \{x \in \mathbb{R}^n : a \cdot x \ge 0\}, U_3 = \{x \in \mathbb{R}^n : a \cdot x > 0\}.\) (5.21)

对偶锥由以下给出

\( U_1^* = \{\lambda a : \lambda \in \mathbb{R}\}, U_2^* = \{\lambda a : \lambda \ge 0\}, U_3^* = \begin{cases} U_2^*, & \text{if } a \neq 0 \\ \mathbb{R}^n, & \text{if } a = 0 \end{cases} \) (5.22)

（根据定义，它们是 \( \mathbb{R}^n \) 中的闭凸锥）。

证明。(i) 按 \( S^* \) 的定义，\( S^\perp \subset S^* \)。对所有 \( h \in S^* \),

\( h \cdot x \ge 0, \quad \forall x \in S. \)

由于 \( S \) 是线性子空间，\( -x \in S \) 且

\( -(h \cdot x) = h \cdot (-x) \ge 0, \quad \forall x \in S. \)

通过结合这两个不等式，我们得到

\( h \cdot x = 0, \quad \forall x \in S \quad \Rightarrow \quad h \in S^\perp \quad \Rightarrow \quad S^\perp = S^*. \)

(ii) 对于 \( U_1 \)，根据 (i) 我们有 \( U_1^* = U_1^\perp \)，因为 \( U_1 \) 是线性子空间。引入线性映射 \( x \mapsto Ax = a \cdot x : \mathbb{R}^n \to \mathbb{R} \)。注意 \( U_1 = \text{Ker } A \)，并且根据定理 5.2，

\( U_1^\perp = [\text{Ker } A]^\perp = \text{Im } A^\top. \)

这里，转置映射 \( A^\top : \mathbb{R} \to \mathbb{R}^n \) 很容易表征：

\(\forall x \in \mathbb{R}^n, \forall \lambda \in \mathbb{R}, \quad A^\top \lambda \cdot x = \lambda A x = \lambda(a \cdot x) = (\lambda a) \cdot x \Rightarrow A^\top \lambda = \lambda a \Rightarrow \text{Im } A^\top = \{ \lambda a : \lambda \in \mathbb{R} \}.\)

对于 \( U_2 \)，观察到 \( U_1 \subset U_2 \) 并且根据定理 5.4(i)，\( U_2^* \subset U_1^* = \{ \lambda a : \lambda \in \mathbb{R} \} \)。如果 \( a = 0 \)，则 \( U_2^* = \{0\} \)。如果 \( a \neq 0 \)，则对所有 \( h \in U_2^* \)，存在 \( \lambda \in \mathbb{R} \) 使得 \( h = \lambda a \) 且

\(h \cdot x = (\lambda a) \cdot x = \lambda(a \cdot x) \ge 0, \quad \forall x \in U_2.\)

特别是，由于 \( 0 \neq a \in U_2 \)，取 \( x = a \)，我们有 \( \lambda \|a\|^2 \ge 0 \)，因此 \( \lambda \ge 0 \)。反之，如果 \( h = \lambda a \) 对于 \( \lambda \ge 0 \)

\(\forall x \text{ such that } a \cdot x \ge 0\)

并且我们有

\((\lambda a) \cdot x = \lambda(a \cdot x) \ge 0 \Rightarrow \lambda a \in U_2^*.\)

对于 \( U_3 \)，我们有两种情况：

\(a = 0 \Rightarrow U_3 = \varnothing \Rightarrow U_3^* = \mathbb{R}^n\)

或

\(a \neq 0 \Rightarrow \overline{U_3} = U_2 \Rightarrow U_3^* = (\overline{U_3})^* = U_2^*.\)

因此，结果根据定理 5.4(ii) 得出。

### 6 对于任意集合 U 的必要最优性条件

#### 6.1 必要最优性条件

我们现在转向对任意集合 \( U \) 中局部最小化点 \( x \in U \) 的表征，该集合将在点 \( x \) 处由布利冈锥 \( T_U(x) \) 近似。我们分两步进行：首先考虑阿达马尔半可微目标函数，然后考虑一般函数。

#### 6.1.1 阿达马尔半可微目标函数

现在看到布利冈锥 \( T_U(x) \) 与目标函数 \( f \) 的阿达马尔半微分 \( d_H f(x; v) \) 在 \( f \) 在 \( U \) 上的局部最小化点 \( x \) 的上下文中具有自然的互补性，这非常引人注目。

**定理 6.1.** 设 \(\varnothing \neq U \subset \mathbb{R}^n, f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}, \text{且 } x \in U \cap \text{dom } f \text{ 是 } f \text{ 关于 } U \text{ 的一个局部最小化点}.\)

- (i) 如果 \( f \) 在 \( x \) 处是阿达马尔半可微的，则

\(\forall h \in T_U(x), \quad d_H f(x; h) \ge 0 \quad (6.1)\)

或者，等价地，

\(T_U(x) \subset C_f(x) \stackrel{\text{def}}{=} \{ h \in \mathbb{R}^n : \underline{d}_H f(x; h) \ge 0 \}. \quad (6.2)\)

- (ii) 如果 \( f \) 在 \( x \) 处是弗雷歇（阿达马尔）可微的，则

\(\forall h \in T_U(x), \quad \nabla f(x) \cdot h \ge 0,\)

或者，等价地，

\(T_U(x) \subset C_f(x) = \{h \in \mathbb{R}^n : \nabla f(x) \cdot h \ge 0\}.\)

如果 \( x \in \text{int } U \)，则 \( T_U(x) = \mathbb{R}^n \) 且条件 (6.4) 简化为

\(\nabla f(x) = 0.\)

锥 \( T_U(x) \) 可以被 \( C_U(x) \)、\( T_U^b(x) \) 或 \( D_U(x) \) 替代。一般来说，它们会产生较弱的必要最优性条件。

**注释 6.1.** 由于 \( T_U(x) \)、\( C_U(x) \)、\( T_U^b(x) \) 和 \( D_U(x) \) 是 \( \mathbb{R}^n \) 中的锥，集合 \( C_f(x) \) 也是 \( \mathbb{R}^n \) 中的一个锥。我们将在 6.2 节和第 5 章中看到如何使用对偶锥的概念来获得拉格朗日乘数定理和卡鲁什-库恩-塔克定理，以及同时等式和不等式约束的混合情况。

**定理 6.1 的证明.** (i) 设 \( h \in T_U(x) \)。根据定义 4.1，存在序列 \(\{t_n > 0\}\)，当 \( n \to \infty \) 时 \( t_n \searrow 0 \)，以及 \(\{x_n\} \subset U\)，使得

\(\lim_{n \to \infty} \frac{x_n - x}{t_n} = h.\)

由于 \( x \) 是 \( f \) 在 \( U \) 上的局部最小化点，存在 \( x \) 的一个邻域，因此存在半径 \( \eta > 0 \) 的球 \( B_\eta(x) \)，使得

\(\forall y \in U \cap B_\eta(x), \quad f(y) \ge f(x).\)

由于 \( x_n \) 收敛到 \( x \)，存在 \( N > 0 \) 使得

\(\forall n \ge N, \quad x_n \in U \cap B_\eta(x) \quad \Rightarrow \quad \forall n \ge N, \quad f(x_n) \ge f(x).\)

但是

\(\frac{f(x + t_n \frac{x_n - x}{t_n}) - f(x)}{t_n} = \frac{f(x_n) - f(x)}{t_n} \ge 0\)

并且由于 \( (x_n - x)/t_n \to h \) 当 \( t_n \searrow 0 \) 且 \( d_H f(x; h) \) 存在，我们得到

\(d_H f(x; h) = \lim_{n \to \infty} \frac{f(x + t_n \frac{x_n - x}{t_n}) - f(x)}{t_n} \ge 0.\)

- (ii) 根据第 3 章定理 3.1 的等价性，弗雷歇可微函数是阿达马尔可微的。

最后，考虑到 \( C_U(x) \subset T_U^b(x) \subset T_U(x) \) 且 \( D_U(x) \subset C_U^b(x) \subset T_U(x) \)（参见 4.3 节），锥 \( T_U(x) \) 可以在定理 6.1 中被 \( C_U(x) \)、\( T_U^b(x) \) 或 \( D_U(x) \) 替代，以产生较弱的必要最优性条件。

#### 6.1.2 一般目标函数

**定理 6.2.** 设 \(\emptyset \neq U \subset \mathbb{R}^n, f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}, \text{且 } x \in U \cap \text{dom } f \text{ 是 } f \text{ 关于 } U \text{ 的一个局部最小化点}.\)

- (i) 如果 \( x \) 不是 \( U \) 的孤立点，则

\(\forall h \in T_U(x), \quad \overline{d}_H f(x; h) \ge 0 \tag{6.6}\)

或者，等价地，

\(T_U(x) \subset C_f(x) \stackrel{\text{def}}{=} \{h \in \mathbb{R}^n : \overline{d}_H f(x; h) \ge 0\}. \tag{6.7}\)

- (ii) 如果 \( f \) 在 \( x \in \text{int } (\text{dom } f) \) 处是利普希茨的，则

\(\forall h \in T_U(x), \quad \overline{d}_C f(x; h) \ge \overline{d}_H f(x; h) \ge 0. \tag{6.8}\)

- (iii) 如果 \( f \) 是半凸的且 \( x \in \text{int } (\text{dom } f) \)，则

\(\forall h \in T_U(x), \quad \overline{d}_C f(x; h) = d_H f(x; h) \ge 0. \tag{6.9}\)

锥 \( T_U(x) \) 可以被 \( C_U(x) \)、\( T_U^0(x) \) 或 \( D_U(x) \) 替代。一般来说，它们会产生较弱的必要最优性条件。

**注释 6.2.** 一般来说，对于 \( x \in U \cap \text{dom } f \) 和 \( y \in U \),

\(\overline{d}_H f(x; y - x) \le \underline{d} f(x; y - x) \le \overline{d} f(x; y - x) \le \overline{d}_H f(x; y - x).\)

当 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}, \text{dom } f \neq \emptyset \) 是凸函数时，有两种情况。如果 \( x \in \text{int } (\text{dom } f) \)，我们从定理 6.2 的部分 (ii) 得到，

\(\underline{d} f(x; y - x) = \overline{d}_H f(x; y - x) = \overline{d}_H f(x; y - x) \ge 0.\)

因此，根据定理 3.5 的蕴含 (ii) \(\Rightarrow\) (i)，我们的必要最优性条件也是充分的。然而，对于所有 \( x \in \partial(\text{dom } f) \cap \text{dom } f \)，我们有

\(\overline{d}_H f(x; y - x) = +\infty > 0,\)

因此，定理 6.2 部分 (i) 的条件由 \( U \cap \partial(\text{dom } f) \cap \text{dom } f \) 的所有点验证，但它们不一定都是最小化点。部分 (i) 的条件确实是必要的，但不总是充分的。其背后的解释是，通过使用点 \( x \) 处 \( U \) 的局部近似 \( T_U(x) \)，无法要求与半微分一样多。有必要从 \(\overline{d}_H f(x; y - x)\) 到 \(\overline{d}_H f(x; y - x)\)，如定理证明所示。

**定理 6.2 的证明.** (i) 注意，如果 \( x \) 是 \( U \) 的孤立点，则 \( T_U(x) \) 将是 \(\{0\}\)。设 \( h \in T_U(x) \)。根据定义 4.1，存在序列 \(\{t_n > 0\}, t_n \searrow 0\) 当 \( n \to \infty \)，以及 \(\{x_n\} \subset U\)，使得

\(\lim_{n \to \infty} \frac{x_n - x}{t_n} = h.\)




### 6.2 对偶必要最优性条件

由定理 6.1 或 6.2，必要最优性条件可写为

$$T_U(x) \subset C_f(x)$$ (6.10)

这蕴含了对偶必要最优性条件

$$C_f(x)^* \subset T_U(x)^*$$ (6.11)

在对偶锥上（定理 5.4）。而且，我们知道如果 \( C_f(x) \) 是 0 处的闭凸锥，则必要条件 (6.10) 等价于对偶条件 (6.11)（定理 5.5(ii)）。因此，一般来说，对偶条件会比 *原始* 条件 (6.10) 弱，因为它等价于较弱的条件

\( T_U(x) \subset T_U(x)^{**} \subset C_f(x)^{**} = \overline{\text{co}} C_f(x). \) (6.12)

不幸的是，\( C_f(x) \) 不总是 0 处的闭凸锥。

### **引理 6.1.**

- (i) \( C_f(x) \) 是 0 处的一个锥。

- (ii) 如果对每个 \( v \in \mathbb{R}^n \) 半微分 \( d_H f(x; v) \) 存在，则映射 \( v \mapsto d_H f(x; v) \) 是连续的，且 \( C_f(x) \) 是 0 处的闭锥。

**证明.** (i) 由于

\( \forall \alpha > 0, \quad \overline{d}_H f(x; \alpha v) = \alpha \overline{d}_H f(x; v) \ge 0, \)

\( C_f(x) \) 是 0 处的一个锥。

(ii) 要证明 \( C_f(x) \) 是闭的，只需证明所有柯西序列 \( \{v_n\} \subset C_f(x) \) 在 \( C_f(x) \) 中收敛。设 \( v \) 为序列 \( \{v_n\} \) 在 \( \mathbb{R}^n \) 中的极限。由于根据假设 \( d_H f(x; v) \) 存在，按定义可得

\( d_H f(x; v) = \lim_{\substack{t \searrow 0 \\ v_n \to v}} \frac{f(x + tv_n) - f(x)}{t} = \lim_{\substack{t \searrow 0 \\ v_n \to v, n \to \infty}} \frac{f(x + tv_n) - f(x)}{t} = \lim_{v_n \to v} d_H f(x; v_n). \)

因此，映射 \( v \mapsto d_H f(x; v) \) 是连续的。但是，由于对所有 \( n \) 均有 \( d_H f(x; v_n) \ge 0 \)，取极限可得 \( d_H f(x; v) \ge 0 \) 且 \( v \in C_f(x) \)。所以，锥 \( C_f(x) \) 是闭的。

我们总结一下观察结果。

### **定理 6.3.** 设 \( U \subset \mathbb{R}^n \)，\( x \in U \)，且 \( f : \mathbb{R}^n \to \mathbb{R} \)。

- (i) \( T_U(x) \subset C_f(x) \Rightarrow C_f(x)^* \subset T_U(x)^* \Rightarrow T_U(x) \subset C_f(x)^{**} = \overline{\text{co}} C_f(x). \)

- (ii) 如果 \( C_f(x) \) 是 0 处的闭凸锥（特别是，当 \( f \) 在 \( x \) 处 Fréchet 可微，或当 \( f \) 在 \( x \) 的某个邻域上是凹函数时成立），则

\( T_U(x) \subset C_f(x) \iff C_f(x)^* \subset T_U(x)^*. \)

- (iii) 当 \( f \) 在 \( x \) 处 Fréchet 可微时，\( C_f(x) \) 是 0 处的闭凸锥（实际上是一个闭半空间），且

\( C_f(x)^* = \{ \lambda \nabla f(x) : \forall \lambda \ge 0 \}. \)

必要最优性条件 (6.10) 等价于

\( \{ \lambda \nabla f(x) : \forall \lambda \ge 0 \} \subset T_U(x)^* \) (6.13)

或简单地

\( \nabla f(x) \in T_U(x)^*. \) (6.14)

如果 \( x \in \text{int } U \)，则条件 (6.14) 蕴含 \( \forall \nabla f(x) = 0 \)。

### **注 6.3.**

需谨慎，如图 4.14 所示，一般来说

$T_U(x) \subset \text{co } T_U(x) \subseteq T_{\text{co } U}(x).$

这蕴含

$C_f(x^*) \supset T_U(x^*) = (\text{co } T_U(x))^* \supseteq T_{\text{co } U}(x)^*.$

因此，通过对 \( T_U(x) \) 进行凸化，我们仍然得到一个对偶条件 \( C_f(x^*) \supset (\text{co } T_U(x))^* \)，但如果试图对 \( U \) 进行凸化，关系方向就错了，因为一般来说 \( C_f(x^*) \not\supset T_{\text{co } U}(x)^*. \)

**Proof.**
- (i) 由定理 5.4，\( U_1 \subset U_2 \) 蕴含 \( U_2^* \subset U_1^* \)，进而蕴含 \( U_1^{**} \subset U_2^{**} \)，进而蕴含 \( U_1 \subset U_2^{**} = \overline{\text{co } U_2} \).
- (ii) 由定理 5.5(ii)，如果 \( U_2 \) 是 0 处的闭凸锥，则 \( U_1 \subset U_2 \) 等价于 \( U_2^* \subset U_1^* \).
- (iii) 当 \( f \) 在 \( x \) 处 Fréchet 可微时，\( df(x; v) = \nabla f(x) \cdot v \)，\( C_f(x) = \{ h \in \mathbb{R}^n : \nabla f(x) \cdot h \ge 0 \} \) 是 0 处的闭凸锥，且由定理 5.6 可知 \( C_f(x)^* = \{ \lambda \nabla f(x) : \lambda \ge 0 \} \). 如果存在 \( r > 0 \) 使得 \( B_r(x_0) \subset U \)，则 \( \mathbb{R}^n = T_{B_r(x_0)}(x) \subset T_U(x_0) \) 且 \( T_U(x_0)^* = \{0\} \). 因此，\( \nabla f(x_0) = 0 \).

不难看出，是 \( f\) 而非 \( U\) 决定原始和对偶必要最优性条件是否等价。因此，刻画使得 \( C_f(x) \) 为 0 处闭凸锥的函数 \( f \) 将是有趣的。

回顾由定理 4.2 可知 \( C_U(x) \) 是 0 处的闭凸锥且 \( C_U(x) \subset T_U(x) \)，由定理 6.1 或 6.2(i) 可得 \( C_U(x) \subset T_U(x) \subset C_f(x) \)。这给出了较弱的必要最优性条件

$C_U(x) \subset C_f(x) \Rightarrow C_f(x)^* \subset C_U(x)^*.$ (6.15)

### 7 仿相等与仿不等约束

#### 7.1 $T_U(x)$ 的刻画

作为刻画 \( T_U(x) \) 的对偶的第一步，考虑 \( U \) 由有限个等式或不等式类型的仿射约束定义的情况是有用的。

设 \( n \ge 1, m \ge 1 \)，和 \( k \ge 1 \) 为整数，\( a_1, a_2, \dots, a_m, b_1, b_2, \dots, b_k \) 为 \( \mathbb{R}^n \) 的向量，\( \alpha_1, \alpha_2, \dots, \alpha_m, \beta_1, \beta_2, \dots, \beta_k \) 为实数。考虑闭凸集

$U \stackrel{\text{def}}{=} \left\{ x \in \mathbb{R}^n : \begin{array}{l} a_i \cdot x \le \alpha_i, 1 \le i \le m \\ b_j \cdot x = \beta_j, 1 \le j \le k \end{array} \right\}$ (7.1)

和活跃不等式约束的索引集

$I(x) \stackrel{\text{def}}{=} \{ i : 1 \le i \le m \text{ and } a_i \cdot x = \alpha_i \}.$ (7.2)

其余索引对应非活跃约束。我们称 \( U \) 为多面凸集，因为它是有限个闭半空间的交集，通过将每个等式约束表示为两个不等式来实现。

### **定理 7.1.** 设 \( U \) 和 \( I(x) \) 如 (7.1) 和 (7.2) 所规定。那么，对每个 \( x \in U \)，

$$ T_U(x) = \left\{ h \in \mathbb{R}^n : \begin{array}{ll} a_i \cdot h \le 0, & i \in I(x) \\ b_j \cdot h = 0, & 1 \le j \le k \end{array} \right\} \quad (7.3) $$

是 0 处的闭凸锥。

Proof. (i) 如果 \( h \in T_U(x) \)，则存在序列 \( \{x_n\} \subset U \) 和 \( \epsilon_n \searrow 0 \) 使得 \( (x_n - x)/\epsilon_n \to h \). 因此，由于对所有 \( i \in I(x) \) 均有 \( a_i \cdot x = \alpha_i \),

$$ 0 = \alpha_i - a_i \cdot x \ge a_i \cdot x_n - a_i \cdot x = a_i \cdot (x_n - x), \quad \forall i \in I(x) $$
$$ 0 = \beta_j - b_j \cdot x = b_j \cdot x_n - b_j \cdot x = b_j \cdot (x_n - x), \quad \forall j, 1 \le j \le k. $$

将上述不等式两边同时除以 \( \epsilon_n > 0 \)，不等式方向不变：

$$ \begin{cases} 0 \ge a_i \cdot \frac{x_n - x}{\epsilon_n}, & \forall i \in I(x) \\ 0 = b_j \cdot \frac{x_n - x}{\epsilon_n}, & \forall j, 1 \le j \le k \end{cases} \implies \begin{cases} 0 \ge a_i \cdot h, & \forall i \in I(x) \\ 0 = b_j \cdot h, & \forall j, 1 \le j \le k \end{cases} $$

(ii) 记 \( U_0 \) 为恒等式 (7.3) 的右侧。对 \( h \in U_0 \)，考虑路径 \( x(\epsilon) = x + \epsilon h, \epsilon > 0 \). 由于 \( h = (x(\epsilon) - x)/\epsilon \)，只需证明当 \( \epsilon \) 足够小时，\( x(\epsilon) \in U \). 对 \( i \notin I(x) \)，有 \( a_i \cdot x < \alpha_i \) 且

$$ \alpha \stackrel{\text{def}}{=} \sup_{1 \le i \le m, i \notin I(x)} a_i \cdot x - \alpha_i < 0, \quad c \stackrel{\text{def}}{=} 1 + \sup_{1 \le i \le m, i \notin I(x)} \|a_i\|. $$

对 \( \epsilon_0 = |\alpha| / (2c(\|h\| + 1)) \) 和 \( 0 < \epsilon < \epsilon_0 \),

$$ \forall i \notin I(x), \quad a_i \cdot x(\epsilon) - \alpha_i = a_i \cdot x - \alpha_i + \epsilon a_i \cdot h $$
$$ < \alpha + \epsilon \|a_i\| \|h\| \le \alpha + \epsilon c \|h\| $$
$$ < \alpha + \frac{|\alpha|}{2c(\|h\| + 1)} c \|h\| \le \frac{\alpha}{2} < 0 $$
$$ \forall i \in I(x), \quad a_i \cdot x(\epsilon) - \alpha_i = a_i \cdot x - \alpha_i + \epsilon a_i \cdot h \le 0 $$
$$ \forall j, \quad b_j \cdot x(\epsilon) - \beta_j = b_j \cdot x - \beta_j + \epsilon b_j \cdot h = 0. $$

因此，当 \( \epsilon < \epsilon_0 \) 时，\( x(\epsilon) \in U \).

#### 7.2 线性约束的对偶锥

我们在定理 7.1 中已看到，与由仿射等式或不等式指定的 \( U \) 相关的锥 \( T_U(x) \) 是由线性等式或不等式刻画的 0 处闭凸锥。因此，为了刻画 \( T_U(x)^* \)，现在只需刻画由线性等式或不等式指定的集合 \( U \) 的对偶锥 \( U^* \).

设 \( m \ge 1 \) 为整数，\( \{a_1, ..., a_m\} \) 为 \( \mathbb{R}^n \) 中的向量序列。考虑以下由有限个线性等式和不等式约束指定的集合：

$$ U_0 \stackrel{\text{def}}{=} \{ x \in \mathbb{R}^n : a_j \cdot x = 0, j = 1, ..., m \}, \quad (7.4) $$
$$ U_+ \stackrel{\text{def}}{=} \{ x \in \mathbb{R}^n : a_j \cdot x \ge 0, j = 1, ..., m \}. \quad (7.5) $$





很容易验证 \( U_0 \) 是线性子空间，且 \( U_+ \) 是 \(\mathbb{R}^n\) 中的闭凸锥。令 \(\{e^j : 1 \le j \le m\}\) 为 \(\mathbb{R}^m\) 中的标准正交基，并回顾，对于所有 \( y = (y_1, \dots, y_m) \in \mathbb{R}^m \),

\( y = \sum_{j=1}^m y_j e^j \quad \text{and} \quad y \cdot e^j = y_j, \quad j=1, \dots, m. \)

考虑线性映射 \( A : \mathbb{R}^n \to \mathbb{R}^m \):

\(\boxed{x \mapsto Ax \stackrel{\text{def}}{=} \sum_{j=1}^m (a_j \cdot x) e^j.}\) (7.6)

令 \( A^\top : \mathbb{R}^m \to \mathbb{R}^n \) 为其伴随映射：对于所有 \(\lambda \in \mathbb{R}^m\) 和 \( x \in \mathbb{R}^n \),

\( A^\top \lambda \cdot x = \lambda \cdot Ax = \lambda \cdot \sum_{j=1}^m (a_j \cdot x) e^j = \sum_{j=1}^m \lambda \cdot e^j (a_j \cdot x) = \left[ \sum_{j=1}^m (\lambda \cdot e^j) a_j \right] \cdot x \)
\(\Rightarrow \forall \lambda = (\lambda_1, \dots, \lambda_m) \in \mathbb{R}^m, \quad \boxed{A^\top \lambda = \sum_{j=1}^m \lambda \cdot e^j a_j = \sum_{j=1}^m \lambda_j a_j.}\) (7.7)

很容易验证

\(\boxed{U_0 = \text{Ker } A.}\)

在另一种情况下，在 \(\mathbb{R}^m\) 中引入 *正锥*

\(\boxed{\mathbb{R}_+^m \stackrel{\text{def}}{=} \{y = (y_1, \dots, y_m) \in \mathbb{R}^m : y_j \ge 0, \quad 1 \le j \le m\}.}\) (7.8)

此定义完全等价于

\(\mathbb{R}_+^m = \left\{ \sum_{j=1}^m \lambda_j e^j : \lambda_j \ge 0, \quad 1 \le j \le m \right\}.\) (7.9)

利用由 (7.6) 定义的 \( A : \mathbb{R}^n \to \mathbb{R}^m \)，我们得到

\(\boxed{\forall j, 1 \le j \le m, \quad a_j = A^\top e^j} \quad \text{and} \quad \boxed{U_+ = \{x \in \mathbb{R}^n : Ax \in \mathbb{R}_+^m\}.}\)

因为

\( Ax \in \mathbb{R}_+^m \Rightarrow \forall j, x \cdot a_j = x \cdot A^\top e_j^m = Ax \cdot e_j^m \ge 0 \Rightarrow x \in U_+ \)
\( x \in U_+ \Rightarrow \forall j, Ax \cdot e_j^m = x \cdot A^\top e_j^m = x \cdot a_j \ge 0 \Rightarrow Ax \in \mathbb{R}_+^m. \)

## 定理 7.2. 设 \(m \ge 1\) 和 \(n \ge 1\) 为两个整数，\(\{a_1, ..., a_m\}\) 为 \(\mathbb{R}^n\) 中向量的一个序列。

- (i) 集合
  
  $$U_0 \stackrel{\text{def}}{=} \{x \in \mathbb{R}^n : a_j \cdot x = 0, j=1, ..., m\}$$ (7.10)
  
  是 \(\mathbb{R}^n\) 的线性子空间，其对偶为
  
  $$U_0^* = \left\{ \sum_{j=1}^m \lambda_j a_j : \lambda_j \in \mathbb{R}, j=1, ..., m \right\}.$$ (7.11)

- (ii) 集合
  
  $$U_+ \stackrel{\text{def}}{=} \{x \in \mathbb{R}^n : a_j \cdot x \ge 0, j=1, ..., m\}$$ (7.12)
  
  是 \(\mathbb{R}^n\) 中的闭凸锥，其对偶为
  
  $$U_+^* = \left\{ \sum_{j=1}^m \lambda_j a_j : \lambda_j \ge 0, j=1, ..., m \right\}.$$ (7.13)

- (iii) 设 \(\mathbb{R}_+^m\) 为由 (7.8) 定义的 \(\mathbb{R}^m\) 中的正锥，\(A: \mathbb{R}^n \to \mathbb{R}^m\) 为线性映射。则 \((\text{Ker } A)^* = \text{Im } A^\top\)，且 \(U_+\) 的对偶 \(U_+^*\) 由
  
  $$U_+ \stackrel{\text{def}}{=} \{x \in \mathbb{R}^n : Ax \in \mathbb{R}_+^m\}$$ (7.14)
  
  给出为
  
  $$U_+^* = \left\{ A^\top y : y \in \mathbb{R}_+^m \right\} = A^\top \mathbb{R}_+^m.$$ (7.15)
  
  等价地，通过选择 \(a_j = A^\top e_j^m, 1 \le j \le m\)，\(U_+\) 和 \(U_+^*\) 分别由 (7.12) 和 (7.13) 给出。

证明. (i) 利用由序列 \(\{a_1, ..., a_m\}\) 构造的在 (7.6) 中定义的线性映射 \(A\)，我们已经表明 \(U_0 = \text{Ker } A\)。根据定理 5.6(i) 和 5.2，我们有 \(U_0^* = U_0^{\perp \perp} = \text{Im } A^\top\)。从 \(A^\top\) 的刻画 (7.7) 中，我们得到

$$U_0^* = \text{Im } A^\top = \left\{ \sum_{j=1}^m \lambda_j a_j : \lambda_j \in \mathbb{R}, j=1, ..., m \right\}.$$

(ii) 利用 \(A\)，集合 \(U_+\) 由 (7.14) 给出。此外，根据 (7.9)，

$$\mathbb{R}_+^m = \left\{ \sum_{j=1}^m \lambda_j e_j^m : \lambda_j \ge 0, 1 \le j \le m \right\}$$

\(\begin{aligned} A^\top \mathbb{R}_+^m = \left\{ \sum_{j=1}^m \lambda_j A^\top e_j^m : \lambda_j \ge 0, 1 \le j \le m \right\} \\ = \left\{ \sum_{j=1}^m \lambda_j a_j : \lambda_j \ge 0, 1 \le j \le m \right\} . \end{aligned}\)

因此，只需对任意线性映射 \(A : \mathbb{R}^n \to \mathbb{R}^m\) 证明部分 (iii)。

(ii) 我们首先证明 \(A^\top \mathbb{R}_+^m \subset U_+^*\)。对于 \(h \in A^\top \mathbb{R}_+^m\)，存在 \(\lambda \in \mathbb{R}_+^m\) 使得 \(h = A^\top \lambda\)。对于 \(U_+\) 中的所有 \(x\)，我们有 \(Ax \cdot e_j^m \ge 0, j, 1 \le j \le m\)。则

\(\forall x \in U_+, \quad h \cdot x = A^\top \lambda \cdot x = \lambda \cdot Ax = \sum_{j=1}^m \underbrace{\lambda_j}_{\ge 0} \underbrace{Ax \cdot e_j^m}_{\ge 0} \ge 0.\)

然后，根据双锥的定义，\(h \in U_+^*\) 且 \(A^\top \mathbb{R}_+^m \subset U_+^*\)。

要证明 \(U_+^* \subset A^\top \mathbb{R}_+^m\)，我们首先表明 \((A^\top \mathbb{R}_+^m)^* \subset U_+\)，并且由于 \(A^\top \mathbb{R}_+^m\) 根据定理 5.2 是 \(\mathbb{R}^n\) 中的闭凸锥，根据定理 5.4(i) 和 5.5(i)，我们得到

\((A^\top \mathbb{R}_+^m)^* \subset U_+ \quad \Rightarrow \quad U_+^* \subset ((A^\top \mathbb{R}_+^m)^*)^* = A^\top \mathbb{R}_+^m.\)

这与 \(U_+^* \supset A^\top \mathbb{R}_+^m\) 结合，得出 \(U_+^* = A^\top \mathbb{R}_+^m\)。因此，我们现在证明 \((A^\top \mathbb{R}_+^m)^* \subset U_+\)。设 \(h \in (A^\top \mathbb{R}_+^m)^*\)。对于每个 \(j, 1 \le j \le m\)，\(e_j^m \in \mathbb{R}_+^m\) 且 \(A^\top e_j^m \in A^\top \mathbb{R}_+^m\)，因此

\(\forall j, \quad A h \cdot e_j^m = h \cdot A^\top e_j^m \ge 0 \quad \Rightarrow \quad \forall j, \quad A h \cdot e_j^m \ge 0 \quad \Rightarrow \quad h \in U_+,\)

且 \((A^\top \mathbb{R}_+^m)^* \supset U_+\)。

现在考虑由有限个线性等式和不等式指定的 \(U\)：

\(U \stackrel{\text{def}}{=} \{ x \in \mathbb{R}^n : a_i \cdot x \le 0, 1 \le i \le m \text{ and } b_j \cdot x = 0, 1 \le j \le k \},\)

其中 \(\{a_i : 1 \le i \le m\}\) 和 \(\{b_j : 1 \le j \le k\}\) 是 \(\mathbb{R}^n\) 中向量的序列。如同在定理 5.5 的上下文中一样，引入矩阵 \(A (m \times n)\) 和 \(B (k \times n)\)：

\(A_{ij} = (a_j)_i, 1 \le i \le m, 1 \le j \le n, \text{ and } B_{ij} = (b_j)_i, 1 \le i \le k, 1 \le j \le n,\)

以及利用 \(\mathbb{R}^m\) 和 \(\mathbb{R}^n\) 的标准正交基 \(\{e_i^m\}\) 和 \(\{e_j^k\}\) 的线性映射 \(A : \mathbb{R}^n \to \mathbb{R}^m\) 和 \(B : \mathbb{R}^n \to \mathbb{R}^k\)（参见定理 7.2 之前的 7.6）。集合 \(U\) 可以重写为

\(U = \{ x \in \mathbb{R}^n : -Ax \in \mathbb{R}_+^m \text{ and } Bx = 0 \}.\)

## 定理 7.3. 设 \(m \ge 1, n \ge 1\)，和 \(k \ge 1\) 为三个整数，\(\{a_1, \dots, a_m\}\) 和 \(\{b_1, \dots, b_k\}\) 为 \(\mathbb{R}^n\) 中两个向量序列。

(i) 集合

\(U \stackrel{\text{def}}{=} \{ x \in \mathbb{R}^n : a_j \cdot x \le 0, 1 \le i \le m, \text{ and } b_j \cdot x = 0, 1 \le j \le k \} \quad (7.16)\)

是 \(\mathbb{R}^n\) 中的闭凸锥，其对偶 \(U^*\) 由

$$ U^* = \left\{ -\sum_{i=1}^m \lambda_i a_i + \sum_{j=1}^k \mu_j b_j : \lambda_i \ge 0, 1 \le i \le m, \mu_j \in \mathbb{R}, 1 \le j \le k \right\}. \quad (7.17) $$

给出。

(ii) 给定由 (7.8) 定义的 \(\mathbb{R}^m\) 中的正锥 \(\mathbb{R}_+^m\) 和两个线性映射 \(A: \mathbb{R}^n \to \mathbb{R}^m\) 及 \(B: \mathbb{R}^n \to \mathbb{R}^k\)，由

$$ U \stackrel{\text{def}}{=} \{ x \in \mathbb{R}^n : -Ax \in \mathbb{R}_+^m \text{ and } Bx = 0 \} \quad (7.18) $$

给出的 \(U\) 的对偶 \(U^*\) 由

$$ U^* = \left\{ -A^\top \lambda + B^\top \mu : \lambda \in \mathbb{R}_+^m, \mu \in \mathbb{R}^k \right\}. \quad (7.19) $$

给出。

等价地，通过选择 \(a_i = A^\top e_i^m, 1 \le i \le m\) 和 \(b_j = B^\top e_j^k, 1 \le j \le k\)，\(U\) 和 \(U^*\) 分别由 (7.16) 和 (7.17) 给出。

证明. (i) \(U\) 可以重写为形式

$$ U = \left\{ x \in \mathbb{R}^n : \begin{array}{l} a_i \cdot x \le 0, 1 \le i \le m, \text{ and} \\ b_j \cdot x \le 0 \text{ and } -b_j \cdot x \le 0, 1 \le j \le k \end{array} \right\}. $$

根据定理 7.2(ii),

$$ \begin{aligned} U^* = \left\{ \begin{array}{l} -\sum_{i=1}^m \lambda_i a_i + \sum_{j=1}^k (\lambda_j^+ - \lambda_j^-) b_j : \lambda_i \ge 0, 1 \le i \le m \\ \lambda_j^+ \ge 0, 1 \le j \le k \\ \lambda_j^- \ge 0, 1 \le j \le k \end{array} \right\} \\ = \left\{ -\sum_{i=1}^m \lambda_i a_i + \sum_{j=1}^k \mu_j b_j : \begin{array}{l} \lambda_i \ge 0, 1 \le i \le m \\ \mu_j \in \mathbb{R}, 1 \le j \le k \end{array} \right\}. \end{aligned} $$

(ii) 由于我们已经有 \(-Ax \in \mathbb{R}_+^m\)，将条件 \(Bx = 0\) 重写为两个不等式条件：

$$ Bx \in \mathbb{R}_+^k \text{ and } -Bx \in \mathbb{R}_+^k. $$

引入新的线性映射

$$ x \mapsto Cx \stackrel{\text{def}}{=} (-Ax, Bx, -Bx) : \mathbb{R}^n \to \mathbb{R}^m \times \mathbb{R}^k \times \mathbb{R}^k $$

其转置为

$$ (\lambda, \xi, \zeta) \mapsto C^\top (\lambda, \xi, \zeta) = -A^\top \lambda + B^\top \xi - B^\top \zeta : \mathbb{R}^m \times \mathbb{R}^k \times \mathbb{R}^k \to \mathbb{R}^n. \quad (7.20) $$

现在只需对集合

$$ U = \left\{ x \in \mathbb{R}^n : Cx \in \mathbb{R}_+^m \times \mathbb{R}_+^k \times \mathbb{R}_+^k \right\} $$

引用定理 7.2(ii)。





得到

\( U^* = \left\{ -A^\top \lambda + B^\top \xi - B^\top \zeta : \lambda \in \mathbb{R}_+^m \text{ and } \xi, \zeta \in \mathbb{R}_+^k \right\} . \)

但是

\( \left\{ \xi - \zeta : \xi, \zeta \in \mathbb{R}_+^k \right\} = \mathbb{R}^k \)

最后

\( U^* = \left\{ -A^\top \lambda + B^\top \mu : \lambda \in \mathbb{R}_+^m, \text{ and } \mu \in \mathbb{R}^k \right\} . \)

### 7.3 线性规划问题

设 \( n \ge 1, m \ge 1 \)，和 \( k \ge 1 \) 为三个整数，设 \( q, a_1, a_2, \dots, a_m, b_1, b_2, \dots, b_k \) 为 \( \mathbb{R}^n \) 中的向量，并设 \( \alpha_1, \alpha_2, \dots, \alpha_m, \beta_1, \beta_2, \dots, \beta_k \) 为标量。作为最后两节所发展材料的直接应用，考虑以下 *线性规划*（LP）问题：

\( \inf_{x \in U} f(x), \quad f(x) \stackrel{\text{def}}{=} q \cdot x, \quad U \stackrel{\text{def}}{=} \left\{ x \in \mathbb{R}^n : \begin{array}{l} a_i \cdot x \le \alpha_i, 1 \le i \le m \\ b_j \cdot x = \beta_j, 1 \le j \le k \end{array} \right\} , \quad (7.21) \)

其中 \( U \) 由仿射函数上的有限个等式或不等式约束指定。若 \( U \neq \varnothing \)，则问题为 *可行*；若 \( U = \varnothing \)，则问题为 *不可行*。

目标函数 \( f \) 在 \( \mathbb{R}^n \) 上是凸的。集合 \( U \) 是闭集且为凸集。因此，定理 3.2 的必要充分条件 (3.4) 得出

\( \exists x \in U \text{ such that } q \cdot (y - x) \ge 0 \text{ for all } y \in U . \quad (7.22) \)

在此情况下，它等价于

\( \exists x \in U \text{ such that } q \cdot h \ge 0 \text{ for all } h \in T_U(x) \text{ or } q \in T_U(x)^* . \)

对于仿射约束，锥 \( T_U(x) \) 已由定理 7.1 的 (7.3) 刻画：对每个 \( x \in U \),

\( T_U(x) = \left\{ h \in \mathbb{R}^n : \begin{array}{l} a_i \cdot h \le 0, i \in I(x) \\ b_j \cdot h = 0, 1 \le j \le k \end{array} \right\} , \quad (7.23) \)

where

\( I(x) \stackrel{\text{def}}{=} \{ i : 1 \le i \le m \text{ and } a_i \cdot x = \alpha_i \} \quad (7.24) \)

是 *活跃约束* 的索引集合。

9 From L. D. BERKOWITZ [1]: "For a brief account of the origin and early days of linear programming by a pioneer in the field, see G. B. DANTZIG [4]."

10 Some authors use the terminology *consistent* (see, for instance, L. D. BERKOVITZ [1, p. 180]).

### 定理 7.4. 设 U 和 q 如 (7.21) 所指定。

(i) 问题 (7.21) 在 U 上存在极小点的必要充分条件是

\(\exists x \in U \text{ such that } q \in T_U(x)^*,\)

\(T_U(x)^* = \left\{ - \sum_{i \in I(x)} \lambda_i a_i - \sum_{j=1}^k \mu_j b_j : \begin{array}{l} \lambda_i \ge 0, i \in I(x) \\ \mu_j \in \mathbb{R}, 1 \le j \le k \end{array} \right\}\)

\(= \left\{ - \sum_{i=1}^m \lambda_i a_i - \sum_{j=1}^k \mu_j b_j : \begin{array}{l} \lambda_i \ge 0, \lambda_i(a_i \cdot x - \alpha_i) = 0 \\ a_i \cdot x - \alpha_i \le 0, 1 \le i \le m \\ \mu_j \in \mathbb{R}, 1 \le j \le k \end{array} \right\}.\)

(ii) 必要充分条件 (7.25) 等价于存在 \(x \in \mathbb{R}^n\)、\(\lambda = (\lambda_1, \dots, \lambda_m) \in \mathbb{R}^m\) 和 \(\mu = (\mu_1, \dots, \mu_k) \in \mathbb{R}^k\)，使得

\(\lambda_i \ge 0, \quad a_i \cdot x - \alpha_i \le 0, \quad \lambda_i (a_i \cdot x - \alpha_i) = 0, \quad 1 \le i \le m,\)

\(b_j \cdot x = \beta_j, \quad 1 \le j \le k,\)

\(q + \sum_{i=1}^m \lambda_i a_i + \sum_{j=1}^k \mu_j b_j = 0.\)

Proof. (i) 根据第 3.3 节定理 3.4、定理 6.3(ii) 的对偶条件、定理 7.1 中 \(T_U(x)\) 的刻画以及定理 7.3 的公式 (7.17)。\(T_U(x)^*\) 的第二个表达式是通过对 \(i \notin I(x)\) 取 \(\lambda_i = 0\) 得到的，即当 \(a_i \cdot x - \alpha_i < 0\) 时。这样，条件 \(i \in I(x)\) 可以替换为对所有 \(i, 1 \le i \le m\) 的 \(\lambda_i (a_i \cdot x - \alpha_i) = 0\)。

(ii) 由部分 (i) 得出。

将向量族 \(\{a_i\}\) 和 \(\{b_j\}\) 与线性映射关联起来将很方便：

\(x \mapsto Ax \stackrel{\text{def}}{=} \sum_{i=1}^m (a_i \cdot x) e_i^m : \mathbb{R}^n \to \mathbb{R}^m, x \mapsto Bx \stackrel{\text{def}}{=} \sum_{j=1}^k (b_j \cdot x) e_j^k : \mathbb{R}^n \to \mathbb{R}^k\)

\(\Rightarrow A^T \lambda = \sum_{i=1}^m \lambda_i a_i \text{ 且 } B^T \mu = \sum_{j=1}^k \mu_j b_j\)

并且，与 \(\{a_i\}\) 和 \(\{b_j\}\) 一起，向量

\(\alpha = (\alpha_1, \dots, \alpha_m) \in \mathbb{R}^m \text{ 和 } \beta = (\beta_1, \dots, \beta_k) \in \mathbb{R}^k.\)

参数向量 \((\lambda, \mu)\) 自然地从对偶锥 \(T_U(x)\) 的刻画中产生。它们证明是与约束集 \(U\) 相关的拉格朗日乘数。因此，用 \(T_U(x)\) 表示的抽象必要充分条件变成了用约束函数表示的显式条件。

一般来说，对于任意函数 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \)，引入函数 \( L : \mathbb{R}^n \times \mathbb{R}_+^m \times \mathbb{R}^k \to \mathbb{R} 是自然的，定义为

\( L(x, \lambda, \mu) \stackrel{\text{def}}{=} f(x) + (Ax - \alpha) \cdot \lambda + (Bx - \beta) \cdot \mu. \quad (7.31) \)

函数 \( L \) 称为问题的 *拉格朗日函数*。可以轻易验证

\(\sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) = \begin{cases} f(x), & \text{if } x \in U \\ +\infty, & \text{if } x \notin U \end{cases} \quad (7.32)\)
\(\Rightarrow v_+ \stackrel{\text{def}}{=} \inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) = \inf_{x \in U} f(x). \quad (7.33)\)

通过增加变量的数量，我们现在有一个从 \(\mathbb{R}^n\) 到 \(\mathbb{R} \cup \{+\infty\}\) 的新函数 (7.32)，定义域为 \( U \)，在整个 \(\mathbb{R}^n\) 上而非 \( U \) 上求最小值。这个函数正是第 2 章中引入的函数 \( f_U = f + I_U \)，其中 \( I_U \) 是 \( U \) 的指示函数：

\( f(x) + I_U(x) = \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) \)
\( = f(x) + \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} [(Ax - \alpha) \cdot \lambda + (Bx - \beta) \cdot \mu]. \)

很容易验证

\( I_U(x) = \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} [(Ax - \alpha) \cdot \lambda + (Bx - \beta) \cdot \mu]. \quad (7.34) \)

在博弈论术语中，*inf sup* 是博弈的 *上值*，相关问题是上问题，而

\(\sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) \quad (7.35)\)

是博弈的 *下值*，相关问题是 *下问题*。这种术语源于这样一个事实：我们总是有不等式

\( v_- \stackrel{\text{def}}{=} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) \le v_+ \stackrel{\text{def}}{=} \inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu). \quad (7.36) \)

极小点的存在直接与拉格朗日函数的 *鞍点* 概念相关：存在 \((\hat{x}, \hat{\lambda}, \hat{\mu}) \in \mathbb{R}^n \times \mathbb{R}_+^m \times \mathbb{R}^k\)，使得

\(\forall x \in \mathbb{R}^n, \forall (\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k, \quad L(\hat{x}, \lambda, \mu) \le L(\hat{x}, \hat{\lambda}, \hat{\mu}) \le L(x, \hat{\lambda}, \hat{\mu}). \quad (7.37) \)

博弈论的一般框架将在第 7.4 节中介绍，以及其与第 7.5 节中 Fenchel 原问题和对偶问题的联系。我们将看到，上问题与 Fenchel 原问题重合，下问题与 Fenchel 对偶问题重合。




在线性规划中，下层问题被称为 *拉格朗奇对偶问题*，不等式 (7.36) 被称为 *弱对偶性质*。这种术语具有误导性，因为该不等式始终成立。它并非某些特定博弈所享有的“数学性质”。inf sup 与 sup inf 之间的差值被称为 *对偶间隙*。当在 (7.36) 中取等号时，我们说 *强对偶性* 成立。但等号并不一定意味着鞍点的存在！

该函数

```
\((\lambda, \mu) \mapsto g(\lambda, \mu) \stackrel{\text{def}}{=} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) : \mathbb{R}_+^m \times \mathbb{R}^k \to \mathbb{R} \cup \{+\infty\}\)
```

被称为 *拉格朗奇对偶函数*。如果 dom f \(\neq \emptyset\)，\(g : \mathbb{R}_+^m \times \mathbb{R}^k \to \mathbb{R} \cup \{-\infty\}\)。*拉格朗奇对偶问题* 包含最大化此函数。由于该函数

```
\(L(x, \lambda, \mu) = q \cdot x + (Ax - \alpha) \cdot \lambda + (Bx - \beta) \cdot \mu\)
```

在 x 中是线性的且无约束，其下确界由以下给出

```
\(g(\lambda, \mu) = \inf_{x \in \mathbb{R}^n} q \cdot x + (Ax - \alpha) \cdot \lambda + (Bx - \beta) \cdot \mu = \begin{cases} -\alpha \cdot \lambda - \beta \cdot \mu, & \text{if } q + A^\top \lambda + B^\top \mu = 0 \\ -\infty, & \text{if } q + A^\top \lambda + B^\top \mu \neq 0, \end{cases}\)
```

```
\(\text{dom } g = \left\{ (\lambda, \mu) \in \mathbb{R}^m \times \mathbb{R}^k : \begin{bmatrix} A^\top \\ B^\top \end{bmatrix} \begin{bmatrix} \lambda \\ \mu \end{bmatrix} = -q, -\lambda_i \le 0, 1 \le i \le m \right\}.\)
```

这得出了对偶最大化问题

```
\(\sup_{(\lambda, \mu) \in V} - \begin{bmatrix} \alpha \\ \beta \end{bmatrix} \cdot \begin{bmatrix} \lambda \\ \mu \end{bmatrix}, \quad V \stackrel{\text{def}}{=} \left\{ (\lambda, \mu) \in \mathbb{R}^m \times \mathbb{R}^k : \begin{bmatrix} A^\top \\ B^\top \end{bmatrix} \begin{bmatrix} \lambda \\ \mu \end{bmatrix} = -q, -\lambda_i \le 0, 1 \le i \le m \right\},\)
```

其中，根据 V 的定义，

```
\(\sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) = \sup_{(\lambda, \mu) \in V} - \begin{bmatrix} \alpha \\ \beta \end{bmatrix} \cdot \begin{bmatrix} \lambda \\ \mu \end{bmatrix}.\)
```

当 \(V \neq \emptyset\) 时，对偶问题是可行的；否则它是不可行的。它与初始最小化问题具有相同的形式，但它是受仿射不等式和等式约束的线性目标函数的最大化。为了使原问题看起来更像对偶问题，我们可以引入松弛变量向量 \(y \in \mathbb{R}_+^m\)：

```
\(\begin{aligned} -(Ax - \alpha) \in \mathbb{R}_+^m &\Longleftrightarrow y \in \mathbb{R}_+^m, \quad Ax - \alpha + y = 0 \\ Bx - \beta = 0 &\Longleftrightarrow Bx - \beta = 0. \end{aligned}\)
```

因此我们可以按如下方式重写约束和线性目标函数：

```
\(\inf_{(x,y)\in \hat{U}} \begin{bmatrix} q \\ 0 \end{bmatrix} \cdot \begin{bmatrix} x \\ y \end{bmatrix}\)

\(\hat{U} \stackrel{\text{def}}{=} \left\{ (x,y) \in \mathbb{R}^n \times \mathbb{R}^m : \begin{bmatrix} A & I \\ B & 0 \end{bmatrix} \begin{bmatrix} x \\ y \end{bmatrix} = \begin{bmatrix} \alpha \\ \beta \end{bmatrix}, -y_i \le 0, 1 \le i \le m \right\}.\)
(7.44)
```

这意味着通过引入额外变量并将等式转换为不等式及其反过来，有两种方式来写 LP 问题（参见练习 9.6）。有些表述比其他表述更有趣。我们给出 L. D. Berkovitz [1, pp. 139-145] 的术语。以下记法将有助于在两个向量 \(x, y \in \mathbb{R}^n\) 之间写出分量不等式：

```
\(x \ge y \iff x_i \ge y_i, 1 \le i \le n \iff x - y \in \mathbb{R}^n_+\) (7.45)

\(x \le y \iff x_i \le y_i, 1 \le i \le n \iff y - x \in \mathbb{R}^n_+\) (7.46)

\(x > y \iff x_i > y_i, 1 \le i \le n \text{ and } x < y \iff x_i < y_i, 1 \le i \le n.\) (7.47)
```

### 定义 7.1

设 \(x, b \in \mathbb{R}^n\)，\(c \in \mathbb{R}^m\)，且 \(A\) 为一个 \(m \times n\) 矩阵。

- (i) 标准形式（SLP）的 LP 问题给出如下

```
\(\text{minimize} \ -b \cdot x\)
\(\text{subject to } Ax \le c \text{ and } x \ge 0.\)
(7.48)
```

- (ii) 规范形式（CLP）的 LP 问题给出如下

```
\(\text{minimize} \ -b \cdot x\)
\(\text{subject to } Ax = c \text{ and } x \ge 0.\)
(7.49)
```

- (iii) 不等式形式（LPI）的 LP 问题给出如下

```
\(\text{minimize} \ -b \cdot x\)
\(\text{subject to } Ax \le c.\)
(7.50)
```

例如，*单纯形法* 应用于 CLP。至于 SLP，它提供了对偶问题的以下更对称的表达式：

```
\(\text{maximize} \ -c \cdot \lambda\)
\(\text{subject to } A^\top \lambda \ge b \text{ and } \lambda \ge 0.\)
(7.51)
```

我们将原-对偶问题与博弈论的收益矩阵关联起来

```
\(P \stackrel{\text{def}}{=} \begin{bmatrix} 0 & A^\top & -b \\ -A & 0 & c \\ b^\top & -c^\top & 0 \end{bmatrix}\)
(7.52)
```

它是斜对称的：$P + P^\top = 0$。鞍点方程可以写成

```
\begin{bmatrix} 0 & A^\top & -b \\ -A & 0 & c \\ b^\top & -c^\top & 0 \end{bmatrix} \begin{bmatrix} x \\ \lambda \\ 1 \end{bmatrix} \ge 0 \quad \text{and} \quad x \ge 0 \quad \lambda \ge 0.
```

因此 LP 与对称矩阵博弈之间存在联系。11 对于一个 $(n+m+1) \times (n+m+1)$ 斜对称矩阵 $G$，其基本定理是存在 $(\hat{x}, \hat{\lambda}, \hat{t}) \in \mathbb{R}^n \times \mathbb{R}^m \times \mathbb{R}$ 使得

```
G \begin{bmatrix} \hat{x} \\ \hat{\lambda} \\ \hat{t} \end{bmatrix} \ge 0, \begin{bmatrix} \hat{x} \\ \hat{\lambda} \\ \hat{t} \end{bmatrix} \ge 0, \text{and } \sum_{i=1}^m \hat{\lambda}_i + \sum_{j=1}^n \hat{x}_j + \hat{t} = 1.
```

当应用于与 LP 问题相关的矩阵时，我们得到

```
\begin{bmatrix} 0 & A^\top & -b \\ -A & 0 & c \\ b^\top & -c^\top & 0 \end{bmatrix} \begin{bmatrix} \hat{x} \\ \hat{\lambda} \\ \hat{t} \end{bmatrix} \ge 0, \begin{bmatrix} \hat{x} \\ \hat{\lambda} \\ \hat{t} \end{bmatrix} \ge 0, \text{and } \sum_{i=1}^m \hat{\lambda}_i + \sum_{j=1}^n \hat{x}_j + \hat{t} = 1.
```

通过将第一行与 $\hat{t}\hat{x}$ 取内积、将第二行与 $\hat{t}\hat{\lambda}$ 取内积并相加，我们得到 $\hat{t}(b \cdot x - c \cdot \lambda) = 0$。G. B. DANTZIG [4] 表明：

- (a) $\hat{t}(b \cdot x - c \cdot \lambda) = 0$;
- (b) 如果 $\hat{t} > 0$，则 $(\hat{t}^{-1}\hat{x}, \hat{t}^{-1}\hat{\lambda})$ 分别是原-对偶 LP 问题的最优解；
- (c) 如果 $b \cdot x - c \cdot \lambda > 0$，则原问题或对偶问题之一不可行（因此两者都没有最优解）。

I. ADLER [1] 指出，$\hat{t} = 0$ 且 $b \cdot x - c \cdot \lambda = 0$ 的情况缺失。根据他的摘要：“1951 年，G. B. DANTZIG [2] 表明线性规划与两人零和博弈的等价性。然而，在描述他从线性规划到零和博弈的归约时，他指出存在一种他的归约不适用的情况。这也导致了博弈论最小值定理与线性规划强对偶性定理之间关系的证明不完整。在本注释中，我们填补了这些空白。”

下一个定理将线性规划问题与我们刚刚为拉格朗日引入的概念联系起来。其证明将被跳过，因为它基本上与将在 7.6 节定理 7.12 中给出的 *二次规划* 问题的证明相同。

### 定理 7.5

考虑原问题和对偶问题，其中 f、U、g 和 V 分别由 (7.21) 和 (7.41) 指定，拉格朗日 $L(x, \lambda, \mu)$ 由 (7.31) 指定。则

原问题 $\inf_{x \in U} q \cdot x = \inf_{\lambda \in \mathbb{R}^m} \sup_{(\lambda, \mu) \in \mathbb{R}^m \times \mathbb{R}^k} L(x, \lambda, \mu)$，

对偶问题 $\sup_{(\lambda, \mu) \in V} - \begin{bmatrix} \alpha \\ \beta \end{bmatrix} \cdot \begin{bmatrix} \lambda \\ \mu \end{bmatrix} = \sup_{(\lambda, \mu) \in \mathbb{R}^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu)$，

$\inf_{x \in U} q \cdot x \ge \sup_{(\lambda, \mu) \in V} - \begin{bmatrix} \alpha \\ \beta \end{bmatrix} \cdot \begin{bmatrix} \lambda \\ \mu \end{bmatrix}.$ (7.53)

- (i) 如果 $U \neq \varnothing$（原问题可行），则 $\inf f(U) < +\infty$，并且我们有强对偶性

  $\inf_{x \in U} q \cdot x = \sup_{(\lambda, \mu) \in \mathbb{R}^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) = \inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}^m \times \mathbb{R}^k} L(x, \lambda, \mu),$ (7.54)

  并且存在两种情况：

  - (a) 如果 $-q \notin A^\top \mathbb{R}^m_+ + B^\top \mathbb{R}^k$（对偶问题不可行，$V = \varnothing$），

    $\sup_{(\lambda, \mu) \in \mathbb{R}^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) = \inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}^m \times \mathbb{R}^k} L(x, \lambda, \mu) = -\infty;$

  - (b) 如果 $-q \in A^\top \mathbb{R}^m_+ + B^\top \mathbb{R}^k$（对偶问题可行，$V \neq \varnothing$），则存在 $\hat{x} \in U$ 和 $(\hat{\lambda}, \hat{\mu}) \in \mathbb{R}^m_+ \times \mathbb{R}^k$ 使得

    $\forall x \in \mathbb{R}^n, \forall (\lambda, \mu) \in \mathbb{R}^m_+ \times \mathbb{R}^k, L(\hat{x}, \lambda, \mu) \le L(\hat{x}, \hat{\lambda}, \hat{\mu}) \le L(x, \hat{\lambda}, \hat{\mu}),$ (7.55)

    并且 $(\hat{x}, \hat{\lambda}, \hat{\mu})$ 是定理 7.4(ii) 中系统 (7.27) 的一个解。

    在情况 (a) 中，$U$ 是无界的。

- (ii) 如果 $U = \varnothing$（原问题不可行），$\inf_{x \in U} q \cdot x = +\infty$，并且我们有两种情况：

  - (c) 如果 $-q \notin A^\top \mathbb{R}^m_+ + B^\top \mathbb{R}^k$（对偶问题不可行，$V = \varnothing$），

    $-\infty = \sup_{(\lambda, \mu) \in \mathbb{R}^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) < \inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}^m \times \mathbb{R}^k} L(x, \lambda, \mu) = +\infty;$

  - (d) 如果 $-q \in A^\top \mathbb{R}^m_+ + B^\top \mathbb{R}^k$（对偶问题可行，$V \neq \varnothing$），我们有强对偶性

    $\sup_{(\lambda, \mu) \in \mathbb{R}^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) = \inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}^m \times \mathbb{R}^k} L(x, \lambda, \mu) = +\infty.$

    在情况 (d) 中，$V$ 是无界的。



以下简单示例说明了情况 (a) 到 (d)，采用如下记号：$X = \mathbb{R}^n$，$Y = \mathbb{R}_+^m \times \mathbb{R}^k$，$S$ 为鞍点集合，
$$
X_0 = \left\{ x_0 \in \mathbb{R}^n : \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x_0, \lambda, \mu) = \inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) \right\},
$$
$$
Y_0 = \left\{ (\lambda_0, \mu_0) \in \mathbb{R}_+^m \times \mathbb{R}^k : \inf_{x \in \mathbb{R}^n} L(x, \lambda_0, \mu_0) = \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) \right\},
$$
$$
v^+ = \inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu), \quad \text{和} \quad v^- = \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu).
$$

### 示例 7.1 (情况 (a) : $v^* = v^+ = -\infty$).

考虑以下一维问题：

$$
\left\{ \begin{aligned} \text{最小化} \quad & x \\ \text{受约束于} \quad & x \le 0. \end{aligned} \right.
$$

$X = \mathbb{R}$，$Y = \mathbb{R}_+$，$X_0 = \emptyset$，$Y_0 = \mathbb{R}_+$，且 $S = \emptyset$。$\square$

### 示例 7.2 (情况 (b) : $v^* = v^+ = 0$).

考虑以下一维问题：

$$
\left\{ \begin{aligned} \text{最小化} \quad & x \\ \text{受约束于} \quad & x = 0. \end{aligned} \right.
$$

$X = \mathbb{R}$，$Y = \mathbb{R}$，$X_0 = \{0\}$，$Y_0 = \{-1\}$，且 $S = \{(0, -1)\}$。$\square$

### 示例 7.3 (情况 (c) : $-\infty = v^* < v^+ = +\infty$).

考虑以下二维问题：

$$
\left\{ \begin{aligned} \text{最小化} \quad & x_1 + x_2 \\ \text{受约束于} \quad & \begin{cases} x_1 - x_2 = 1 \\ -x_1 + x_2 = 2. \end{cases} \end{aligned} \right.
$$

$X = X_0 = \mathbb{R}^2$，且 $Y = Y_0 = \mathbb{R}^2$，$S = \emptyset$。$\square$

### 示例 7.4 (情况 (d) : $v^* = v^+ = +\infty$).

考虑以下二维问题：

$$
\left\{ \begin{aligned} \text{最小化} \quad & x_1 - x_2 \\ \text{受约束于} \quad & \begin{cases} x_1 - x_2 = 1 \\ -x_1 + x_2 = 2. \end{cases} \end{aligned} \right.
$$

$X = \mathbb{R}^2$，$Y = \mathbb{R}^2$，$X_0 = \mathbb{R}^2$，$Y_0 = \emptyset$，且 $S = \emptyset$。$\square$

对于原始 LP 最小化问题

$$
\begin{cases} \text{最小化 } -b \cdot x \\ \text{受约束于 } Ax \le c \text{ 且 } x \ge 0, \end{cases} \quad (7.56)
$$

$$
U \stackrel{\text{定义}}{=} \{ x \in \mathbb{R}^n : Ax \le c \text{ 且 } x \ge 0 \}, \quad (7.57)
$$

其对偶最大化问题

$$
\begin{cases} \text{最大化 } -c \cdot \lambda \\ \text{受约束于 } A^\top \lambda \ge b \text{ 且 } \lambda \ge 0, \end{cases} \quad (7.58)
$$

$$
V \stackrel{\text{定义}}{=} \{ \lambda \in \mathbb{R}^m : A^\top \lambda \ge b \text{ 且 } \lambda \ge 0 \}, \quad (7.59)
$$

以及拉格朗日函数

$$
(x, \lambda, \lambda_+) \mapsto L(x, \lambda, \lambda_+) = -b \cdot x + \lambda \cdot (Ax - c) - \lambda_+ \cdot x : \mathbb{R}^n \times \mathbb{R}^m_+ \times \mathbb{R}^n_+ \rightarrow \mathbb{R}
$$

或者，以其更紧凑的形式，

$$
(x, \lambda) \mapsto L(x, \lambda) = -b \cdot x + \lambda \cdot (Ax - c) : \mathbb{R}^n_+ \times \mathbb{R}^m_+ \rightarrow \mathbb{R}, \quad (7.60)
$$

我们恢复并细化了四种情况。

- (i) 如果 \( U \neq \varnothing \)，即 \( c \in \mathbb{R}^m_+ + A \mathbb{R}^n_+ \)（原始可行），则

  - (a) 如果 \( -b \notin -A^\top \mathbb{R}^m_+ + \mathbb{R}^n_+ \)（对偶不可行，\( V = \varnothing \)），

    $$
    v^- = v^+ = -\infty;
    $$

  - (b) 如果 \( -b \in -A^\top \mathbb{R}^m_+ + \mathbb{R}^n_+ \)（对偶可行，\( V \neq \varnothing \)），则存在鞍点 \( (\hat{x}, \hat{\lambda}, \hat{\lambda}_+) \in \mathbb{R}^n \times \mathbb{R}^m \times \mathbb{R}^n_+ \) 且

    $$
    v^- = 0 = v^+. \quad (7.61)
    $$

- (ii) 如果 \( U = \varnothing \)，即 \( c \notin \mathbb{R}^m_+ + A \mathbb{R}^n_+ \)（原始不可行），则

  - (c) 如果 \( -b \notin -A^\top \mathbb{R}^m_+ + \mathbb{R}^n_+ \)（对偶不可行，\( V = \varnothing \)），

    $$
    -\infty = v^- < v^+ = +\infty;
    $$

  - (d) 如果 \( -b \in -A^\top \mathbb{R}^m_+ + \mathbb{R}^n_+ \)（对偶可行，\( V \neq \varnothing \)），

    $$
    v^- = v^+ = +\infty.
    $$

在情况 (a) 中 \( U \) 是无界的，在情况 (d) 中 \( V \) 是无界的。

### 7.4 两人零和博弈的一些要素

7.3 节定理 7.5 中为 LP 问题引入拉格朗日乘数和拉格朗日函数，为存在仿射约束的优化问题提供了一种替代方法。

将与函数 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \)，\(\text{dom } f \neq \varnothing\)，以及在 (7.21) 中定义的集合 \( U \) 关联的 *拉格朗日函数*

$$
(x, \lambda, \mu) \mapsto L(x, \lambda, \mu) : \mathbb{R}^n \times \mathbb{R}^m \times \mathbb{R}^k \to \mathbb{R} \cup \{+\infty\}
$$
$$
L(x, \lambda, \mu) \stackrel{\text{定义}}{=} f(x) + \sum_{i=1}^m \lambda_i [a_i \cdot x - \alpha_i] + \sum_{j=1}^k \mu_j [b_j \cdot x - \beta_j], \quad (7.62)
$$

其中 \(\lambda = (\lambda_1, \dots, \lambda_m)\) 且 \(\mu = (\mu_1, \dots, \mu_k)\)。仿射约束的集合 \( U \) 是闭凸集（可能为空）。不难看出原始问题可以写成如下形式

$$
\inf f(U) = \inf_{x \in U} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu), \quad (7.63)
$$

因为任何 \( x \notin U \) 都会使 sup 等于 \( +\infty \)。如果 \( U \cap \text{dom } f = \varnothing \)，则 sup 始终为 \( +\infty \) 且 \(\inf f(U) = +\infty\)，这与我们在第 2 章定义 3.1(ii) 中的约定一致；如果 \( U \cap \text{dom } f \neq \varnothing \)，则 \(\inf f(U) < +\infty\)。

我们可以将此问题视为一个两人零和博弈。*第一个玩家*希望使用策略 \( x \in U \) 来最小化 *效用函数* \( L(x, \lambda, \mu) *，第二个玩家希望使用策略 \( (\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k \) 来最小化 *效用函数* \( -L(x, \lambda, \mu) *。这解释了这一术语。

此类博弈已由 Émile Borel 研究。\(^{12}\) 博弈论的现代时代始于 1928 年 John von Neumann 对零和博弈最小化定理的陈述和证明，\(^{13}\) 随后是 J. VON NEUMANN 和 O. MORGENSTERN [1] 在 1944 年出版的有影响力的著作。在博弈论中，*极值*被几种平衡概念所取代。LP 中定理 7.5(i)(b) 出现的是 J. F. NASH [1]\(^{14}\) 于 1951 年引入的概念。LP 与两人零和博弈的等价性由 G. B. DANTZIG [2]\(^{15}\) 在 1951 年证明。

与此类博弈相关的以下标准记号：

### 定义 7.2.

将与函数 \( G : X \times Y \to \mathbb{R} \) 关联的以下记号：

$$
v^+ \stackrel{\text{定义}}{=} \inf_{x \in X} \sup_{y \in Y} G(x, y), \quad X_0 \stackrel{\text{定义}}{=} \left\{ x \in X : \sup_{y \in Y} G(x, y) = v^+ \right\}, \quad (7.64)
$$
$$
v^- \stackrel{\text{定义}}{=} \sup_{y \in Y} \inf_{x \in X} G(x, y), \quad Y_0 \stackrel{\text{定义}}{=} \left\{ y \in Y : \inf_{x \in X} G(x, y) = v^- \right\}. \quad (7.65)
$$

- (i) 如果 \(v^+\) 是有限的，则该博弈有上值；如果 \(v^-\) 是有限的，则该博弈有下值；如果它既有下值又有上值且 \(v^+ = v^-\)，则该博弈有值。

- (ii) 如果存在 \((\hat{x}, \hat{y}) \in X \times Y\) 使得
  \(\forall x \in X, \forall y \in Y, \quad G(\hat{x}, y) \le G(\hat{x}, \hat{y}) \le G(x, \hat{y}).\) (7.66)

  \(G\) 的所有鞍点集合将记为 \(S\)。

### 定理 7.6.

设 \(G : X \times Y \to \bar{\mathbb{R}}\)。

- (i) _不等式_ \(v^- \le v^+\) _始终成立，且_
  \(\forall(x_0, y_0) \in X_0 \times Y_0, \quad v^- \le G(x_0, y_0) \le v^+.\) (7.67)

- (ii) _我们总有_ \(S \subset X_0 \times Y_0\) _且，如果_ \(S \neq \emptyset\) _，_ \(v^- = v^+\)。

- (iii) _如果_ \(v^- = v^+\) _，则_ \(X_0 \times Y_0 \subset S\)。

- (iv) _如果_ \(X_0 \times Y_0 \neq \emptyset\) _，则_
  \(v^- = v^+ \iff S = X_0 \times Y_0\) (7.68)
  \(v^- < v^+ \iff S = \emptyset.\) (7.69)

  _如果_ \(X_0 \times Y_0 = \emptyset\) _，_\(^\text{16}\) 则 \(S = \emptyset\)。

### 注释 7.1.

情况 \(X_0 \neq \emptyset\)、\(v^- < v^+\) 且 \(S = \emptyset\) 可能发生。考虑集合 \(X = Y = \mathbb{R}_+ = \{x \in \mathbb{R} : x \ge 0\}\) 和函数 \(G(x, y) = y - x\)：

$$
\inf_{y \in Y} y - x = -\infty \text{ 且 } v^- = \sup_{y \in Y} \inf_{x \in X} y - x = -\infty \Rightarrow Y_0 = Y = \mathbb{R}_+
$$
$$
\sup_{y \in Y} y - x = +\infty \text{ 且 } v^+ = \inf_{x \in X} \sup_{y \in Y} y - x = +\infty \Rightarrow X_0 = X = \mathbb{R}_+.
$$

_证明._ (i) 根据下确界的定义 \(\inf_{x \in X} G(x, y) \le G(x, y)\)，
\(\sup_{\inf_{y \in Y}} G(x, y) \le \sup_{y \in Y} G(x, y) \Rightarrow v^- = \sup_{\inf_{y \in Y}} G(x, y) \le \inf_{x \in X} \sup_{y \in Y} G(x, y) = v^+.\)

如果 \(X_0 \times Y_0 = \emptyset\)，则无需证明。如果存在 \(x_0 \in X_0\) 和 \(y_0 \in Y_0\)，则根据 \(X_0\) 和 \(Y_0\) 的定义，

\(\inf_{x \in X} G(x, y_0) \le G(x_0, y_0) \le \sup_{y \in Y} G(x_0, y)\)
\(\Rightarrow v^- = \sup_{\inf_{y \in Y}} G(x, y) = \inf_{x \in X} G(x, y_0) \le G(x_0, y_0) \le \sup_{y \in Y} G(x_0, y) = \sup_{\inf_{y \in Y}} G(x_0, y) = \inf_{x \in X} \sup_{y \in Y} G(x, y) = v^+\)
\(\Rightarrow v^- = \inf_{x \in X} G(x, y_0) \le G(x_0, y_0) \le \sup_{y \in Y} G(x_0, y) = v^+.\) (7.70)

\(^\text{16}\) \(X_0 \times Y_0 = \emptyset\) 意味着 \(X_0 = \emptyset\)，或 \(Y_0 = \emptyset\)，或两者均为空。




(ii) 如果 \( S = \varnothing \)，则 \( S = \varnothing \times X_0 \times Y_0 \)。如果存在 \( (x_0, y_0) \in S \)，则
\[
v^+ = \inf_{x \in X} \sup_{y \in Y} G(x, y) \le \sup_{y \in Y} G(x_0, y) \le G(x_0, y_0)
\]
\[
G(x_0, y_0) \le \inf_{x \in X} G(x, y_0) \le \sup_{y \in Y} \inf_{x \in X} G(x, y) = v^- \le v^+
\]
\[
\Rightarrow v^+ = \sup_{y \in Y} G(x_0, y) = G(x_0, y_0) = \inf_{x \in X} G(x, y_0) = v^- ,
\]

and, by the definitions of \( X_0 \) and \( Y_0 \), \( (x_0, y_0) \in X_0 \times Y_0 \). Hence \( S \subset X_0 \times Y_0 \)

(iii) 如果 \( X_0 \times Y_0 = \varnothing \)，由 (ii) 可得 \( S = \varnothing \)。如果 \( X_0 \times Y_0 \neq \varnothing \) 且 \( v^+ = v^- \)，则对所有 \( (x_0, y_0) \in X_0 \times Y_0 \)，
\[
G(x_0, y_0) \le \sup_{y \in Y} G(x_0, y) = v^+ = v^- = \inf_{x \in X} G(x, y_0) \le G(x_0, y_0)
\]
\[
\Rightarrow \sup_{y \in Y} G(x_0, y) = G(x_0, y_0) = \inf_{x \in X} G(x, y_0)
\]
\[
\Rightarrow \forall x \in X, \forall y \in Y, \quad G(x_0, y) \le G(x_0, y_0) \le G(x, y_0)
\]

and \( (x_0, y_0) \) is a saddle point of \( G \) and \( X_0 \times Y_0 \subset S \).

(iv) From (i), (ii), and (iii). \(\square\)

## 定理 7.7. 设 \( G : \mathbb{R}^N \times \mathbb{R}^N \to \mathbb{R} \)，\( N \ge 1 \) 为整数，且 \( X \subset \mathbb{R}^n \) 和 \( Y \subset \mathbb{R}^N \) 为两个非空凸集，满足以下假设：

- (a) 对每个 \( y \in Y \)，\( x \mapsto G(x, y) \) 在 \( \mathbb{R}^n \) 上半可微且在 \( X \) 上凸；
- (b) 对每个 \( x \in X \)，\( y \mapsto G(x, y) \) 在 \( \mathbb{R}^N \) 上半可微且在 \( Y \) 上凹。

则以下等价：

- (i) \( G \) 在 \( X \times Y \) 上有一个鞍点：存在 \( (\hat{x}, \hat{y}) \in X \times Y \)，使得
  \[
  \forall x \in X, \forall y \in Y, \quad G(\hat{x}, y) \le G(\hat{x}, \hat{y}) \le G(x, \hat{y}); \quad (7.71)
  \]

- (ii) 存在 \( (\hat{x}, \hat{y}) \in X \times Y \)，使得
  \[
  \forall x \in X, dG(\hat{x}, \hat{y}; x - \hat{x}, 0) \ge 0 \text{ 且 } \forall y \in Y, dG(\hat{x}, \hat{y}; 0, y - \hat{y}) \le 0. \quad (7.72)
  \]

证明. (i) \(\Rightarrow\) (ii). 如果 \( (\hat{x}, \hat{y}) \in X \times Y \) 是 \( G \) 在 \( X \times Y \) 上的鞍点，则
\[
-\inf_{y \in Y} G(\hat{x}, y) = \sup_{y \in Y} G(\hat{x}, y) = G(\hat{x}, \hat{y}) = \inf_{x \in X} G(x, \hat{y}).
\]

由于映射 \( x \mapsto G(x, \hat{y}) \) 在 \( \mathbb{R}^n \) 上半可微且在 \( X \) 上凸，
\[
\forall x \in X, \quad dG(\hat{x}, \hat{y}; x - \hat{x}, 0) \ge 0
\]

由定理 3.4 或其推广版定理 3.5。类似地，由于映射 \( y \mapsto -G(\hat{x}, y) \) 在 \( \mathbb{R}^N \) 上半可微且在 \( Y \) 上凸，
\[
\forall y \in Y, \quad -dG(\hat{x}, \hat{y}; 0, y - \hat{y}) \le 0
\]

由同一定理。

(ii) \(\Rightarrow\) (i) 给定一个在凸集 \(U\) 上凸的半可微函数，
\(\forall \varepsilon, 0 < \varepsilon < 1, \forall x, y \in U, f(x + \varepsilon(y - x)) \leq f(x) + \varepsilon[f(y) - f(x)]\)
\(\Rightarrow \frac{f(x + \varepsilon(y - x)) - f(x)}{\varepsilon} \leq [f(y) - f(x)] \Rightarrow df(x; y - x) \leq f(y) - f(x)\)
\(\forall x, y \in U, f(y) \geq f(x) + df(x; y - x).\)

因此，对所有 \(x \in X\)，
\(G(\hat{x}, \hat{y}) \geq G(\hat{x}, \hat{y}) + dG(\hat{x}, \hat{y}; x - \hat{x}, 0) \geq G(\hat{x}, \hat{y})\)

对所有 \(y \in Y\)，
\(-G(\hat{x}, y) \geq -G(\hat{x}, \hat{y}) - dG(\hat{x}, \hat{y}; 0, y - \hat{y}) \geq -G(\hat{x}, \hat{y}).\)

由上述两个不等式，
\(\forall (x, y) \in X \times Y, G(\hat{x}, y) \leq G(\hat{x}, \hat{y}) \leq G(x, \hat{y})\)

且按定义，\((\hat{x}, \hat{y})\) 是 \(G\) 在 \(X \times Y\) 上的鞍点。

### 7.5 Fenchel 原问题与对偶问题及拉格朗日

如在 (7.63) 中所见，与 inf sup 问题一致的原问题与博弈的上值概念相关；sup inf 问题
\[
\sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) \quad (7.73)
\]
与博弈的下值相关。一般地，
\[
\sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) \leq \inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu). \quad (7.74)
\]

对于 LP 问题，如在定理 7.5 中所见，当 \(U \neq \varnothing\) 时，两个值相等。当它们有限时，存在鞍点；当它们等于 \(-\infty\) 时，对应于无界且无最小化解的 \(U\)；当它们等于 \(+\infty\) 时，\(U\) 为空且问题无可行解。

回顾我们在 (7.34) 中已证明
\[
I_U(x) = \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} [(Ax - \alpha) \cdot \lambda + (Bx - \beta) \cdot \mu] \quad (7.75)
\]
并且
\[
\sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) = q \cdot x + I_U(x)
\]
\[
\Rightarrow \inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) = \inf_{x \in \mathbb{R}^n} q \cdot x + I_U(x)
\]
\[
= - \sup_{x \in \mathbb{R}^n} -q \cdot x - I_U(x) = -I_U^*(-q).
\]

根据第 2 章示例 9.2，\(f(x) = q \cdot x\) 的 Fenchel–Legendre 变换为
\[
f^*(x^*) = \begin{cases} 0, & \text{if } x^* = q, \\ +\infty, & \text{if } x^* \neq q. \end{cases}
\]

因此，对于 \(U \neq \varnothing\)，
\[
\inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) = -I_U^*(-q)
\]
\[
= - \inf_{x^* \in \mathbb{R}^n} [f^*(-x^*) + I_U^*(x^*)]
\]
\[
\Rightarrow \inf_{x \in \mathbb{R}^n} [f(x) + I_U(x)] = - \inf_{x^* \in \mathbb{R}^n} [f^*(-x^*) + I_U^*(x^*)]
\]

我们认识到这是第 2 章的 Fenchel 原问题与对偶问题。假设 \(U \neq \varnothing\) 是必要的。否则，我们将有 \(I_U^*(x^*) = -\infty\)，且对于 \(x^* \neq -q\)，和 \(f^*(-x^*) + I_U^*(x^*) = +\infty + (-\infty)\) 将是不确定的。

为了将定理 7.5 的结果与第 2 章定理 9.7 的 Fenchel 原问题与对偶问题\(^{17}\) 联系起来，我们现在用拉格朗日乘数来表示指示函数 \(I_U\) 及其 Fenchel–Legendre 变换。幸运的是，这作为定理 7.5(i) 的推论得出。

### 定理 7.8. 设 \(U\) 由 (7.21) 给定。如果 \(U \neq \varnothing\)，则支撑函数 \(\sigma_U = I_U^* : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}\) 由以下给出

\[
\sigma_U(x^*) = \inf_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \sup_{x \in \mathbb{R}^n} \tilde{\ell}(x, \lambda, \mu) = \sup_{x \in \mathbb{R}^n} \inf_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \tilde{\ell}(x, \lambda, \mu)
\]
\[
= \begin{cases} 
\inf_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k,\ x^* = A^T \lambda + B^T \mu} (\alpha \cdot \lambda + \beta \cdot \mu), & \text{if } x^* \in A^T \mathbb{R}_+^m + B^T \mathbb{R}^k \\ 
+\infty, & \text{if } x^* \notin A^T \mathbb{R}_+^m + B^T \mathbb{R}^k 
\end{cases} \quad (7.76)
\]
\[
\tilde{\ell}(x, \lambda, \mu) =^{\text{def}} x^* \cdot x - (Ax - \alpha) \cdot \lambda - (Bx - \beta) \cdot \mu \quad (7.77)
\]
\[
\text{dom } \sigma_U = A^T \mathbb{R}_+^m + B^T \mathbb{R}^k. \quad (7.78)
\]

如果 \(x^* \in A^T \mathbb{R}_+^m + B^T \mathbb{R}^k\)，则存在 \(\hat{x} \in U\) 和 \((\hat{\lambda}, \hat{\mu}) \in \mathbb{R}_+^m \times \mathbb{R}^k\)，使得
\[
\forall x \in \mathbb{R}^n, \forall (\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k, \quad \tilde{\ell}(x, \hat{\lambda}, \hat{\mu}) \leq \tilde{\ell}(\hat{x}, \hat{\lambda}, \hat{\mu}) \leq \tilde{\ell}(\hat{x}, \lambda, \mu), \quad (7.79)
\]
\[
\sigma_U(x^*) = \tilde{\ell}(\hat{x}, \hat{\lambda}, \hat{\mu}). \quad (7.80)
\]

证明. 这是一个针对上确界而非下确界的 LP 问题。在上确界的情况下，
\[
\sigma_U(x^*) = \sup_{x \in U} x^* \cdot x = - \inf_{x \in U} (-x^*) \cdot x
\]
结果由定理 7.5(i) 与 \(q = -x^*\) 得出。





我们现在可以将拉格朗日与芬切尔公式联系起来，适用于更大一类函数。

## **定理 7.9.** 设 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \)，\(\text{dom } f \neq \emptyset\)，\( U \neq \emptyset \) 为 (7.21) 中定义的集合，且 \( L \) 为拉格朗日函数 (7.62)。

- (i) \( L \) 的上问题与芬切尔原问题重合

```
\(\inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) = \inf f(U) = \inf_{x \in \mathbb{R}^n} [f(x) + I_U(x)],\) (7.81)

\(I_U(x) = \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} (Ax - \alpha) \cdot \lambda + (Bx - \beta) \cdot \mu.\) (7.82)
```

- (ii) \( L \) 的下问题与芬切尔对偶问题重合

```
\(\sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) = - \inf_{x^* \in \mathbb{R}^n} [f^*(-x^*) + I_U^*(x^*)],\) (7.83)

\(I_U^*(x^*) = \left\{ \begin{array}{ll} \inf_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} (\alpha \cdot \lambda + \beta \cdot \mu), & \text{if } x^* \in A^\top \mathbb{R}_+^m + B^\top \mathbb{R}^k \\ \text{+}\infty, & \text{if } x^* \notin A^\top \mathbb{R}_+^m + B^\top \mathbb{R}^k \end{array} \right.\) (7.84)
```

其中 \( f^* \) 是 \( f \) 的芬切尔-勒格朗日变换。

## **注 7.2.** 在第 2 章的定理 9.7 和 9.8 中取 \( g = I_U \) 和 \( f = f \)。

**证明.** (i) 对于 \( x \notin U \cap \text{dom } f \)，其值等于 \( +\infty \)；而对于 \( x \in U \cap \text{dom } f \)，其值被零界定。只有当某个 \( i \) 满足 \( a_i \cdot x - \alpha_i < 0 \) 时，它才可能不是负数，此时我们取 \( \lambda_i = 0 \)。因此 \( g = I_U \)。

(ii) 通过直接计算，

```
\( f(x) + (Ax - \alpha) \cdot \lambda + (Bx - \beta) \cdot \mu = - [\alpha \cdot \lambda + \beta \cdot \mu] + \left[ A^\top \lambda + B^\top \mu \cdot x - f(x) \right]. \)
```

因此，

```
\(\inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) = - [\alpha \cdot \lambda + \beta \cdot \mu] - \sup_{x \in \mathbb{R}^n} \left\{ - \left[ A^\top \lambda + B^\top \mu \right] \cdot x - f(x) \right\}\)

\(= - [\alpha \cdot \lambda + \beta \cdot \mu] - f^* \left( - A^\top \lambda - B^\top \mu \right).\)
```

由定理 7.8，我们识别出 \( I_U^* \)：

```
\(\sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu)\)

\(= \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \left\{ - [\alpha \cdot \lambda + \beta \cdot \mu] - f^* \left( - A^\top \lambda - B^\top \mu \right) \right\}\)

= - \inf_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \left[ \alpha \cdot \lambda + \beta \cdot \mu + f^* \left( -A^\top \lambda - B^\top \mu \right) \right]
= - \inf_{x^* \in A^\top \mathbb{R}_+^m + B^\top \mathbb{R}^k} \left[ \inf_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k \atop x^* = A^\top \lambda + B^\top \mu} (\alpha \cdot \lambda + \beta \cdot \mu) + f^*(-x^*) \right]
= - \inf_{x^* \in \text{dom } I_U^*} \left[ I_U^*(x^*) + f^*(-x^*) \right] = - \inf_{x^* \in \mathbb{R}^n} \left[ I_U^*(x^*) + f^*(-x^*) \right],
```

因为当 \( x^* \notin \text{dom } I_U^* \) 时 \( I_U^*(x^*) = +\infty \)，且 \( \text{dom } I_U^* = A^\top \mathbb{R}_+^m + B^\top \mathbb{R}^k \)。\(\square\)

### 7.6 二次规划问题

线性规划问题的结果很容易推广到具有二次目标函数的情形，其中 \( U \) 由仿射函数上的有限个等式或不等式约束指定。

设 \( n \ge 1, m \ge 1, \text{且 } k \ge 1 \) 为三个整数。\( a_1, a_2, \dots, a_m, b_1, b_2, \dots, b_k \) 为 \( \mathbb{R}^n \) 中的向量，\( \alpha_1, \alpha_2, \dots, \alpha_m, \beta_1, \beta_2, \dots, \beta_k \) 为标量。设 \( A \) 和 \( B \) 为 (7.28) 中引入的矩阵，\( \alpha \) 和 \( \beta \) 为向量。考虑以下 *二次规划* (QP) 问题：

\(\inf_{x \in U} f(x), f(x) \stackrel{\text{def}}{=} \frac{1}{2} Qx \cdot x + q \cdot x, U \stackrel{\text{def}}{=} \{ x \in \mathbb{R}^n : Ax \le \alpha \text{ and } Bx = \beta \} \quad (7.85)\)

其中 \( Q \) 为对称 \( n \times n \) 矩阵，\( q \in \mathbb{R}^n \)。

#### 7.6.1 Frank-Wolfe 定理

M. Frank 和 P. Wolfe 于 1956 年提出的首个基本结果\(^{18}\)[1] 将定理 3.3 推广到多面体凸域。在该文中，作者引入了 *缩减梯度法*，这是一种用于 QP 的迭代算法。他们证明，在非空凸多面体域上最小化二次函数时，只有两种情况：要么 \( U \) 中存在极小点，要么下确界为 \( -\infty \)。一般而言，对于凸目标函数这并不成立。事实上，相对于 \( U = \{ x \in \mathbb{R} : x \ge 0 \} \)，\( f(x) = e^x \) 的下确界 \( \inf f(U) \) 等于 0，但极小点集合 \( \text{argmin } f(U) \) 为空。

**定理 7.10.** 设 \( U \) 和 \( f \) 如 (7.85) 所指定，其中 \( q \in \mathbb{R}^n \) 且 \( Q \) 为对称矩阵。则

\( U \neq \emptyset \text{ and } \inf f(U) > -\infty \iff \exists \hat{x} \in U \text{ such that } f(\hat{x}) = \inf f(U). \)

因此，若 \( U \neq \emptyset \) 且 \( \text{argmin } f(U) = \emptyset \)，则 \( \inf f(U) = -\infty \)。

证明. 由于每个等式约束 \( b_j \cdot x - \beta_j = 0 \) 等价于两个不等式约束 \( b_j \cdot x - \beta_j \le 0 \) 和 \( -b_j \cdot x + \beta_j \le 0 \)，我们可以不失一般性地证明

\(^{18}\)我们给出了 E. Blum 和 W. Oettli [1] 对一般情况的更长但更初等的证明。对于凸情况，参见 L. Collatz 和 W. Wetterling [1] 于 1966 年通过拉格朗日乘数法给出的证明。洛塔尔·科拉茨 (1910–1990)。玛格丽特·约瑟芬·斯特劳斯·弗兰克。菲利普·沃尔夫。

该定理仅针对不等式约束：\(Ax - \alpha \le 0\)。我们还引入一些记号：\(I = \{1, ..., m\}\)，\(g_i(x) = a_i \cdot x - \alpha_i\)。由于 \(U \neq \emptyset\)，选取一点 \(x_0 \in U\)，并对每个 \(\rho \ge 0\) 定义：

\(U_\rho \stackrel{\text{def}}{=} \{x \in U : \|x - x_0\| \le \rho\}, \quad m(\rho) \stackrel{\text{def}}{=} \inf f(U_\rho), \quad m \stackrel{\text{def}}{=} \inf f(U), \quad S_\rho \stackrel{\text{def}}{=} \{x \in U_\rho : f(x) = m(\rho)\}.\)

由于 \(U_\rho\) 非空且紧，\(f\) 在 \(U_\rho\) 上取得最小值，且截面 \(S_\rho\) 也非空且紧。因此，存在 \(S_\rho\) 中范数最小的 \(x_\rho\)：

\(x_\rho \in U_\rho, \quad \|x_\rho\| = \inf_{x \in S_\rho} \|x\| \text{ and } f(x_\rho) = m(\rho).\)

证明分两步进行。

- (i) 我们首先证明以下性质：

(P) \(\quad \exists \bar{\rho} > 0 \text{ such that } \forall \rho > \bar{\rho}, \quad \|x_\rho\| < \rho. \quad (7.86)\)

若 (P) 不成立，则

\(\forall n \ge 1, \exists \rho_n > n \text{ such that } \|x_{\rho_n}\| = n.\)

为简化记号，我们将用 \(x_n\) 代替 \(x_{\rho_n}\)。按构造，\(x_n \in U\) 且对每个 \(i\) 有 \(g_i(x_n) \le 0\)。令

\(I_0 \stackrel{\text{def}}{=} \left\{ i \in I : \limsup_{n \to \infty} g_i(x_n) = 0 \right\}.\)

对于其余下标 \(i\)，有 \(\limsup_{n \to \infty} g_i(x_n) < 0\)。因此，存在 \(\varepsilon > 0\) 使得

\(\forall i \in I \setminus I_0, \quad \limsup_{n \to \infty} g_i(x_n) \le -\varepsilon.\)

由于 \(\|x_n\|/n = 1\)，存在 \(\|s\| = 1\) 的 \(s\) 以及一个子序列（仍标记为 \(\{x_n\}\)），使得

\(s_n \stackrel{\text{def}}{=} \frac{x_n}{n} \to s \text{ and for all } i, g_i(x_n) \to \limsup_{n \to \infty} g_i(x_n) \text{ as } n \to \infty.\)

我们有

\(\forall i \in I_0, \quad g_i(x_n) = n a_i \cdot s_n - \alpha_i \to 0 \Rightarrow a_i \cdot s = 0 \quad \forall i \in I \setminus I_0, \quad \lim_{n \to \infty} (n a_i \cdot s_n - \alpha_i) \le -\varepsilon \Rightarrow a_i \cdot s \le 0,\)

另一方面，

\(m(\rho_n) = f(x_n) = f(n s_n) = \frac{n^2}{2} Q s_n \cdot s_n + n q \cdot s_n \to m \Rightarrow Q s \cdot s = 0\)

因为 \(m\) 是有限的。





现在考虑形式为 \(x_n + \lambda s, \lambda \ge 0\) 的点。我们有

\(\forall i \in I, \quad g_i(x_n + \lambda s) = g_i(x_n) + \lambda a_i \cdot s \le 0 \Rightarrow \forall \lambda \ge 0, x_n + \lambda s \in U\)

因为对所有 \(i\) 都有 \(a_i \cdot s \le 0\)。由于 \(f\) 是二次函数且 \(Qs \cdot s = 0\),

\(f(x_n + \lambda s) = f(x_n) + (Qx_n + q) \cdot (\lambda s) + \frac{\lambda^2}{2} Qs \cdot s = f(x_n) + \lambda (Qx_n + q) \cdot s.\)

如果 \((Qx_n + q) \cdot s < 0\), 我们可以在 \(U\) 中构造序列 \(\{x_n + ks : k \ge 1\}\) 使得 \(\lim_{k \to \infty} f(x_n + ks) = -\infty\), 这将与下确界 \(m\) 的有限性假设相矛盾。因此

\(\forall \lambda \ge 0, \forall n, \quad (Qx_n + q) \cdot s \ge 0.\)

现在考虑形式为 \(x_n - \lambda s, \lambda \ge 0\) 的点，这些点不一定属于 \(U_{\bar{\rho}_n}\)。我们有

\(\forall i \in I_0, \quad g_i(x_n - \lambda s) = g_i(x_n) - \lambda a_i \cdot s = g_i(x_n) \le 0, \quad \forall i \in I \backslash I_0, \quad g_i(x_n - \lambda s) = g_i(x_n) - \lambda a_i \cdot s \le -\varepsilon + \lambda \|a_i\|.\)

因此，当

\(0 \le \lambda < \delta \stackrel{\text{def}}{=} \min_{1 \le i \le m} \{(1 + \|a_i\|)^{-1}\}.\)

时，\(x_n - \lambda s \in U\)。

最后，

\(\|x_n - \lambda s\|^2 = \|x_n\|^2 - 2\lambda x_n \cdot s + \lambda^2 \|s\|^2 = \|x_n\|^2 - \lambda (2x_n \cdot s - \lambda).\)

由于 \(x_n/n \to s\) 且 \(\|s\| = 1\), 存在 \(\bar{n}\) 使得

\(\forall n > \bar{n}, \quad \left\| s - \frac{x_n}{n} \right\|^2 < 1 \Rightarrow 2 x_n \cdot s > n \Rightarrow \forall n > \bar{n}, \quad \forall 0 < \lambda < n, \quad \|x_n - \lambda s\| < \|x_n\| = n \Rightarrow \forall 0 < \lambda < n, \forall n > \bar{n}, \quad \|x_n - \lambda s\| < \|x_n\| = n.\)

最后

\(\forall 0 < \lambda \stackrel{\text{def}}{=} \min(\delta_1, \bar{n}), \forall n > \bar{n}, \quad x_n - \lambda s \in U_{\bar{\rho}_n}.\)

由于 \(Qs \cdot s = 0\) 且对所有 \(n \ge 1\) 和 \(\lambda \ge 0\) 都有 \((Qx_n + q) \cdot s \ge 0\), 我们有

\(f(x_n - \lambda s) = f(x_n) + (Qx_n + q) \cdot (-\lambda s) = f(x_n) - \lambda (Qx_n + q) \cdot s \le f(x_n)\)

并且对于 \(0 < \lambda < \delta\) 和 \(n > \bar{n}\),

\(x_n - \lambda s \in U_{\bar{\rho}_n} \quad \text{且} \quad \|x_n - \lambda s\| < \|x_n\| = n.\)

由于 \(x_n \in U_{\rho_n}\) 是相对于 \(U_{\rho_n}\) 的 \(f\) 的极小化点，我们有

\(f(x_n - \lambda s) = f(x_n) = m(\rho_n).\)

另一方面，我们知道 \(x_n\) 是 \(S_{\rho_n} = \{x \in U_{\rho_n} : f(x) = m(\rho_n)\}\) 中范数最小的一点。我们得到了一个矛盾，因为我们已经构造了点 \(x_n - \lambda s \in S_{\rho_n}\) 使得 \(\|x_n - \lambda s\| < \|x_n\|\)。这个矛盾完成了证明的第一部分。

(ii) 我们现在证明性质 (P) 蕴含存在一个 \(\rho\) 使得 \(m(\rho) = m\)，这从以下事实得出存在性：

\(x_\rho \in U \text{ 且 } f(x_\rho) = \inf f(U_\rho) = m(\rho) = m = \inf f(U).\)

由于函数 \(\rho \mapsto m(\rho)\) 是单调非增的并趋于有限极限 \(m\)，我们可以找到 \(\bar{\rho} < \rho_1\) 使得 \(m(\rho_1) > m(\rho_2)\)。根据性质 (P)，\(\|x_{\rho_2}\| < \rho_2\)，并且由于 \(m(\rho_1) > m(\rho_2)\)，我们得到 \(\rho_1 < \|x_{\rho_1}\|\)。选择 \(\rho_3 \in ]\rho_1, \rho_2[\)，这意味着 \(\rho_1 < \rho_3 = \|x_{\rho_3}\| \le \rho_2\)。这产生了以下两个性质：(a) \(\|x_{\rho_3}\| < \rho_3 = \|x_{\rho_2}\|\) 因为 \(\bar{\rho} < \rho_3\)，以及 (b) \(f(x_{\rho_3}) \le f(x_{\rho_1})\) 因为 \(\rho_2 > \rho_3\)。

如果 \(f(x_{\rho_2}) = f(x_{\rho_1})\)，那么 \(x_{\rho_3} \in U_{\rho_2}\) 因为 \(\|x_{\rho_3}\| < \rho_3 = \|x_{\rho_2}\| < \rho_2\)，且不等式 \(\|x_{\rho_3}\| < \|x_{\rho_2}\|\) 与以下事实相矛盾：按定义，\(x_{\rho_2}\) 是 \(S_{\rho_2}\) 中范数最小的元素。因此，\(f(x_{\rho_2}) < f(x_{\rho_1})\)。由于 \(\|x_{\rho_3}\| < \rho_3 = \|x_{\rho_2}\|\)，我们有 \(x_{\rho_2} \in U_{\rho_3}\) 并得到矛盾

\(x_{\rho_2} \in U_{\rho_1}, \quad f(x_{\rho_2}) < f(x_{\rho_1}) = \inf f(U_{\rho_3}).\)

这个最终矛盾完成了证明。

#### 7.6.2 非凸目标函数

如果矩阵 \(Q\) 在 \(\mathbb{R}^n\) 上是半正定的，则 \(f\) 是凸的，如 LP 的情况（其中 \(Q = 0\)），但一般来说，\(f\) 不是凸的。当矩阵 \(Q\) 在 \(\mathbb{R}^n\) 的所有点上都不是半正定时，存在 \(y \in \mathbb{R}^n\) 使得 \(Qy \cdot y < 0\) 并且必然有

\(\forall \lambda \in \mathbb{R}^n, \quad \inf_{x \in \mathbb{R}^n} L(x, \lambda) = -\infty \Rightarrow \sup_{(\lambda, \mu) \in \mathbb{R}^n \times \mathbb{R}^+} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) = -\infty,\)

\(L(x, \lambda, \mu) \stackrel{\text{def}}{=} \frac{1}{2} Qx \cdot x + q \cdot x + \lambda \cdot [Ax - \alpha] + \mu \cdot [Bx - \beta].\)

因此我们不能使用对偶性或与拉格朗日相关的鞍点理论。至于原问题，根据定理 7.10，

\(\inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}^n \times \mathbb{R}^+} L(x, \lambda, \mu) = \inf f(U) = \begin{cases} \inf f(U) < +\infty, & \text{if } U \neq \emptyset \\ +\infty, & \text{if } U = \emptyset. \end{cases}\)

困难在于，凸情况下的必要充分条件（\(Q\) 半正定）现在只是必要条件，并且还需要第二个条件才能在 \(U\) 中得到极小化解的存在。

在本节中，我们考虑二次函数 (7.85)，针对 \(n \times n\) 对称矩阵 \(Q\)，但只有等式约束。与 LP 的情况一样，我们得到了比经典拉格朗日乘数定理更强的条件。这个问题出现在 Stokes 方程的离散化中，其中矩阵 \( B \) 与散度算子的离散化相关（参见 M. Fortin 和 Z. Mghazli 的论文 [1, 2]）。\(Q\) 在 Ker \(B\) 上的严格正性对于构造混合有限元方案至关重要（参见练习 5.7）。不等式情况将对应于通过对流体速度的散度施加正性或负性约束而产生的膨胀或收缩流体。以下定理推广了定理 3.3。

### 定理 7.11（参见第 2 章示例 9.7 的边际函数）。设 \( q \in \mathbb{R}^n \)，\( Q \) 为 \( n \times n \) 对称矩阵，\( f \) 由 (7.85) 指定，并且

\( U \stackrel{\text{def}}{=} \{x \in \mathbb{R}^n : Bx = \beta \} \quad (7.87) \)

对于某个向量 \( \beta \in \mathbb{R}^m \) 和某个 \( m \times n \) 矩阵 \( B \)。

- (i) \(f\) 在 \(U\) 上存在极小化点当且仅当存在 \((\hat{x}, \hat{\lambda}) \in \mathbb{R}^n \times \mathbb{R}^m\) 使得

- (a) \(\begin{bmatrix} Q & B^\top \\ B & 0 \end{bmatrix} \begin{bmatrix} \hat{x} \\ \hat{\lambda} \end{bmatrix} = \begin{bmatrix} -q \\ \beta \end{bmatrix}\)，(b) \(\forall h \in \text{Ker } B, \ Qh \cdot h \ge 0\)。

- (ii) \(f\) 在 \(U\) 上存在唯一极小化点当且仅当存在 \((\hat{x}, \hat{\lambda}) \in \mathbb{R}^n \times \mathbb{R}^m\) 使得

- (a) \(\begin{bmatrix} Q & B^\top \\ B & 0 \end{bmatrix} \begin{bmatrix} \hat{x} \\ \hat{\lambda} \end{bmatrix} = \begin{bmatrix} -q \\ \beta \end{bmatrix}\)，(b) \(\forall h \in \text{Ker } B, h \neq 0, \ Qh \cdot h > 0\)。

证明。(i) 如果 \( \hat{x} \in U \) 是极小化点，那么对所有 \( x \in U \) 都有 \( f(x) - f(\hat{x}) \ge 0 \)。由于 \( f \) 是二次函数，

\( f(x) - f(\hat{x}) = (Q\hat{x} + q) \cdot (x - \hat{x}) + \frac{1}{2} Q(x - \hat{x}) \cdot (x - \hat{x}). \quad (7.88) \)

对于 \( t > 0 \) 和 \( h \in \text{Ker } B \)，\( \hat{x} \pm th \in U \) 因为 \( B(\hat{x} \pm th) = B\hat{x} \pm tBh = \beta \)。代入上式并除以 \( t > 0 \),

\( 0 \le \pm(Q\hat{x} + q) \cdot h + \frac{t}{2} Qh \cdot h. \)

令 \( t \) 趋于零，

\(\forall h \in \text{Ker } B, \quad 0 \le \pm(Q\hat{x} + q) \cdot h \quad \Rightarrow \quad \forall h \in \text{Ker } B, \quad (Q\hat{x} + q) \cdot h = 0\)
\(\Rightarrow Q\hat{x} + q \in (\text{Ker } B)^\perp = \text{Im } B^\top \quad \Rightarrow \exists \hat{\lambda} \in \mathbb{R}^m \text{ such that } Q\hat{x} + B^\top \hat{\lambda} = -q.\)

第二个方程 \( B\hat{x} = \beta \) 是由于 \( \hat{x} \in U \) 而得出的。至于条件 (b)，对于每个 \( h \in \text{Ker } B \)，\( x = \hat{x} + h \in U \)。代入 (7.88),

\(\forall h \in \text{Ker } B, \quad 0 \le (Q\hat{x} + q) \cdot h + \frac{1}{2} Qh \cdot h = \frac{1}{2} Qh \cdot h. \quad (7.89)\)





反之，由于对于 \( x \in U, x - \hat{x} \in \text{Ker } B \) 以及

\( Q\hat{x} + B^\top \hat{\lambda} = q \Rightarrow Q\hat{x} + q = -B^\top \hat{\lambda} \in \text{Im } B^\top = (\text{Ker } B)^\perp, \)

我们得到 \( (Q\hat{x} + q) \cdot (x - \hat{x}) = 0 \)。回到 (7.88)，对于所有 \( x \in U \),

\( f(x) - f(\hat{x}) = (Q\hat{x} + q) \cdot (x - \hat{x}) + \frac{1}{2} Q(x - \hat{x}) \cdot (x - \hat{x}) = \frac{1}{2} Q(x - \hat{x}) \cdot (x - \hat{x}) \ge 0 \)

由条件 (b)。

(ii) 证明相同，但使用严格不等式（参见练习 9.7）。

#### 7.6.3 凸目标函数

当 \( n \times n \) 对称矩阵 \( Q \) 为正半定时，目标函数 \( f \) 是凸的，我们可以使用定理 3.2 的必要充分条件 (3.4)，这给出了

\( \exists x \in U \text{ such that } (Qx + q) \cdot (y - x) \ge 0 \text{ for all } y \in U, \quad (7.90) \)

这等价于

\( \exists x \in U \text{ such that } (Qx + q) \cdot h \ge 0 \text{ for all } h \in T_U(x) \text{ or } Qx + q \in T_U(x)^*. \)

拉格朗日函数由下式给出

\( L(x, \lambda, \mu) \stackrel{\text{def}}{=} \frac{1}{2} Qx \cdot x + q \cdot x + (Ax - \alpha) \cdot \lambda + (Bx - \beta) \cdot \mu. \quad (7.91) \)

\( f \) 的 Fenchel–Legendre 变换（第 2 章示例 9.3）为

\( f^*(x^*) = \begin{cases} \sup_{y \in \mathbb{R}^n, Qy + q = x^*} \frac{1}{2} Qy \cdot y, & \text{if } x^* \in q + Q\mathbb{R}^n \\ +\infty, & \text{if } x^* \notin q + Q\mathbb{R}^n \end{cases} \)
\( \text{dom } f^* = q + Q\mathbb{R}^n. \)

根据定理 7.9(ii)，\( I_U \) 的 Fenchel–Legendre 变换为

\( I_U^*(x^*) = \begin{cases} \inf_{(x, \lambda, \mu) \in \mathbb{R}^n \times \mathbb{R}^m \times \mathbb{R}^k} (\alpha \cdot \lambda + \beta \cdot \mu), & \text{if } x^* \in A^\top \mathbb{R}_+^m + B^\top \mathbb{R}^k \\ +\infty, & \text{if } x^* \notin A^\top \mathbb{R}_+^m + B^\top \mathbb{R}^k \end{cases} \)
\( \text{dom } I_U^* = A^\top \mathbb{R}_+^m + B^\top \mathbb{R}^k. \quad (7.92) \)

Fenchel 对偶问题（与对偶拉格朗日问题重合）由下式给出

\( \text{maximize } -\alpha \cdot \lambda - \beta \cdot \mu - \frac{1}{2} Qx \cdot x \)
\( \text{subject to } A^\top \lambda + B^\top \mu + Qx = -q \text{ and } \lambda \ge 0, \quad (7.93) \)

\( V \stackrel{\text{def}}{=} \left\{ (x, \lambda, \mu) \in \mathbb{R}^n \times \mathbb{R}^m \times \mathbb{R}^k : A^\top \lambda + B^\top \mu + Qx = -q \text{ and } \lambda \ge 0 \right\}. \quad (7.94) \)

对偶问题可行当且仅当存在 $(x, \lambda, \mu) \in \mathbb{R}^n \times \mathbb{R}_+^m \times \mathbb{R}^k$ 使得 $A^\top \lambda + B^\top \mu + Qx = -q$；否则，它不可行。最后，由于 $U$ 是闭凸集且 $f$ 在定义域 $\text{dom } f = \mathbb{R}^n$ 上连续，$I_U$ 是凸下半连续的，且 $f$ 和 $I_U$ 都是凸下半连续的。根据 Fenchel 对偶性定理（第 2 章定理 9.8），如果 $U \neq \emptyset$ 或 $V \neq \emptyset$，则存在强对偶性。

与 LP 一样，QP 问题可以写成多种等价形式。

## 定义 7.3。

设 $x, b \in \mathbb{R}^n$，$c \in \mathbb{R}^m$，$Q \succeq 0$ 为 $n \times n$ 对称矩阵，且 $A$ 为 $m \times n$ 矩阵。

- (i) 标准形式（SQP）的 QP 问题如下

minimize $-b \cdot x + \frac{1}{2} Qx \cdot x$
subject to $Ax \le c$ and $x \ge 0$.
(7.95)

- (ii) 规范形式（CQP）的 QP 问题如下

minimize $-b \cdot x + \frac{1}{2} Qx \cdot x$
subject to $Ax = c$ and $x \ge 0$.
(7.96)

- (iii) 不等式形式（IQP）的 QP 问题如下

minimize $-b \cdot x + \frac{1}{2} Qx \cdot x$
subject to $Ax \le c$.
(7.97)

## 定理 7.12。

设 $U$ 和 $f$ 如 (7.85) 所指定，其中 $q \in \mathbb{R}^n$ 且 $Q \succeq 0$。

- (i) 问题 (7.85) 在 $U$ 上存在极小点的必要充分条件是

\( \exists x \in U \text{ such that } Qx + q \in T_U(x)^*,\) (7.98)

\(T_U(x)^* = \left\{ - \sum_{i \in I(x)} \lambda_i a_i - \sum_{j=1}^k \mu_j b_j : \forall \lambda_i \ge 0, i \in I(x) \forall \mu_j \in \mathbb{R}, 1 \le j \le k \right\}.\) (7.99)

- (ii) 必要充分条件 (7.98) 等价于存在 $\hat{x} \in \mathbb{R}^n$、$\hat{\lambda} = (\hat{\lambda}_1, \dots, \hat{\lambda}_m) \in \mathbb{R}^m$ 和 $\hat{\mu} = (\hat{\mu}_1, \dots, \hat{\mu}_k) \in \mathbb{R}^k$，使得

\( \hat{\lambda}_i \ge 0, \quad a_i \cdot \hat{x} - \alpha_i \le 0, \quad \hat{\lambda}_i (a_i \cdot \hat{x} - \alpha_i) = 0, \quad 1 \le i \le m,\)
\( b_j \cdot \hat{x} = \beta_j, \quad 1 \le j \le k,\)
\( Q\hat{x} + q + \sum_{i=1}^m \hat{\lambda}_i a_i + \sum_{j=1}^k \hat{\mu}_j b_j = 0.\) (7.100)

此外，$(\hat{x}, \hat{\lambda}, \hat{\mu}) \in \mathbb{R}^n \times \mathbb{R}_+^m \times \mathbb{R}^k$ 是拉格朗日函数 $L$ 的鞍点：

\(\forall x \in \mathbb{R}^n, \forall (\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k, L(\hat{x}, \lambda, \mu) \le L(\hat{x}, \hat{\lambda}, \hat{\mu}) \le L(x, \hat{\lambda}, \hat{\mu}). \quad (7.101)\)

- (iii) 如果 \(U \neq \varnothing\)（原问题可行），\(\inf_{x \in U} f(x) < +\infty\)，且存在强对偶性

\(\inf_{x \in U} f(x) = \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) = \inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu). \quad (7.102)\)

存在两种情况：

- (a) 如果 \(-q \notin A^\top \mathbb{R}_+^m + B^\top \mathbb{R}^k + Q\mathbb{R}^n\)（对偶问题不可行，\(V = \varnothing\)），

\(\sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) = \inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) = -\infty\)

- (b) 如果 \(-q \in A^\top \mathbb{R}_+^m + B^\top \mathbb{R}^k + Q\mathbb{R}^n\)（对偶问题可行，\(V = \varnothing\)），则

\(-\infty < \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) = \inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) < +\infty\)

并且拉格朗日函数有一个鞍点 \((\hat{x}, \hat{\lambda}, \hat{\mu}) \in \mathbb{R}^n \times \mathbb{R}_+^m \times \mathbb{R}^k\)，它是部分 (ii) 中系统 (7.100) 的解。

如果 \(U = \varnothing\)（原问题不可行），\(\inf_{x \in U} f(x) = +\infty\) 且存在两种情况：

- (c) 对于 \(-q \notin A^\top \mathbb{R}_+^m + B^\top \mathbb{R}^k + Q\mathbb{R}^n\)（对偶问题不可行，\(V = \varnothing\)），

\(-\infty = \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) < \inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) = +\infty;\)

- (d) 对于 \(-q \in A^\top \mathbb{R}_+^m + B^\top \mathbb{R}^k + Q\mathbb{R}^n\)（对偶问题可行，\(V \neq \varnothing\)），我们有强对偶性

\(\sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) = \inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) = +\infty\)

并且 \(V\) 是无界的。

证明。(i) 由于 \(f\) 和 \(U\) 都是凸的，定理 6.3(iii) 的双必要最优条件 \(\nabla f(\hat{x}) \in T_U(\hat{x})^*\) 变为必要充分条件。此外，对于仿射约束，双锥 \(T_U(\hat{x})^*\) 由定理 7.4 的 (7.26) 给出。

(ii) 由部分 (i)，使用定理 7.4 中的第二种表征 (7.26)。由于拉格朗日函数是二次的，对于所有 \((x, \lambda, \mu) \in \mathbb{R}^n \times \mathbb{R}_+^m \times \mathbb{R}^k\)

\(L(x, \lambda, \mu) = L(\hat{x}, \hat{\lambda}, \hat{\mu}) + (\underbrace{Q\hat{x} + q + A^\top \hat{\lambda} + B^\top \hat{\mu}}_{=0})^\top \cdot (x - \hat{x})\)
\(+ (\underbrace{A\hat{x} - \alpha}_{ \le 0}) \cdot (\lambda - \hat{\lambda}) + (\underbrace{B\hat{x} - \beta}_{=0}) \cdot (\mu - \hat{\mu}) + \frac{1}{2} \underbrace{Q(x - \hat{x}) \cdot (x - \hat{x})}_{\ge 0}\)
\(= L(\hat{x}, \hat{\lambda}, \hat{\mu}) + (\underbrace{A\hat{x} - \alpha}_{ \le 0}) \cdot \underbrace{\lambda}_{\ge 0} + \frac{1}{2} \underbrace{Q(x - \hat{x}) \cdot (x - \hat{x})}_{\ge 0}.\)




因此

\[
\forall x \in \mathbb{R}^n, \quad L(x, \hat{\lambda}, \hat{\mu}) = L(\hat{x}, \hat{\lambda}, \hat{\mu}) + \frac{1}{2} \underbrace{Q(x - \hat{x}) \cdot (x - \hat{x})}_{\ge 0} \ge L(\hat{x}, \hat{\lambda}, \hat{\mu})
\]
\[
\forall (\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k, \quad L(\hat{x}, \lambda, \mu) = L(\hat{x}, \hat{\lambda}, \hat{\mu}) + \underbrace{(A\hat{x} - \alpha) \cdot \lambda}_{\le 0} + \underbrace{\dots}_{\ge 0} \le L(\hat{x}, \hat{\lambda}, \hat{\mu})
\]
\[
\Rightarrow \forall (x, \lambda, \mu) \in \mathbb{R}^n \times \mathbb{R}_+^m \times \mathbb{R}^k, \quad L(\hat{x}, \lambda, \mu) \le L(\hat{x}, \hat{\lambda}, \hat{\mu}) \le L(x, \hat{\lambda}, \hat{\mu})
\]

和 \((\hat{x}, \hat{\lambda}, \hat{\mu})\) 是 \(L\) 的鞍点。反之，如果 \(U \neq \emptyset\) 且 \((\hat{x}, \hat{\lambda}, \hat{\mu})\) 是 \(L\) 的鞍点，鞍点方程得出 \(\hat{x} \in U\) 且

\[
f(\hat{x}) = L(\hat{x}, \hat{\lambda}, \hat{\mu}) = \inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) = \inf_{x \in U} f(x).
\]

(iii) 一般来说，对于 \(x \in \mathbb{R}^n\),

\[
\sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) = \begin{cases} f(x), & \text{如果 } x \in U \\ +\infty, & \text{如果 } x \notin U \end{cases}
\]
\[
\Rightarrow \inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) = \inf_{x \in U} f(x)
\]

当 \(U \neq \emptyset\) 时为有限，当 \(U = \emptyset\) 时为 \(+\infty\)。

如果 \(U \neq \emptyset\)，则对于所有 \((\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k\),

\[
\inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) \le \inf_{x \in U} L(x, \lambda, \mu) \le \inf_{x \in U} \sup_{x' \in U} L(x', \lambda, \mu) = \inf_{x \in U} f(x) < +\infty
\]
\[
\Rightarrow \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) \le \inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) < +\infty. \quad (7.103)
\]

考虑原点处的闭凸锥：\(C \stackrel{\text{定义}}{=} A^T \mathbb{R}_+^m + B^T \mathbb{R}^k + Q \mathbb{R}^n\)。如果 \(-q \notin C\)，则存在 \((\hat{\lambda}, \hat{\mu}, \hat{x}) \in \mathbb{R}_+^m \times \mathbb{R}^k \times \mathbb{R}^n\)，它是 \(\|q + A^T \hat{\lambda} + B^T \hat{\mu} + Q \hat{x}\|^2\) 相对于 \((\lambda, \mu, x) \in \mathbb{R}_+^m \times \mathbb{R}^k \times \mathbb{R}^n\) 的一个最小化器。从推论 1(iii) 到定理 3.2

\[
\forall (\lambda, \mu, x) \in \mathbb{R}_+^m \times \mathbb{R}^k \times \mathbb{R}^n, \quad (q + A^T \hat{\lambda} + B^T \hat{\mu} + Q \hat{x}) \cdot (A^T \lambda + B^T \mu + Q x) \ge 0
\]
\[
(q + A^T \hat{\lambda} + B^T \hat{\mu} + Q \hat{x}) \cdot (A^T \hat{\lambda} + B^T \hat{\mu} + Q \hat{x}) = 0 \quad (7.104)
\]

\[
\Rightarrow \begin{cases} B [q + A^T \hat{\lambda} + B^T \hat{\mu} + Q \hat{x}] = 0, \\ Q [q + A^T \hat{\lambda} + B^T \hat{\mu} + Q \hat{x}] = 0, \\ \text{且 } A [q + A^T \hat{\lambda} + B^T \hat{\mu} + Q \hat{x}] \in \mathbb{R}_+^m \end{cases} \quad (7.105)
\]

\[
\Rightarrow \forall n \in \mathbb{N}, \quad z_n \stackrel{\text{定义}}{=} n(q + A^T \bar{\lambda} + B^T \bar{\mu} + Q \bar{x}) \in \mathbb{R}_+^n \cap \text{核 } B \cap \text{核 } Q.
\]

由于 \(U \neq \emptyset\)，任选 \(\bar{x} \in U\) 并考虑点 \(x_n = \bar{x} - z_n\)。则

\[
a_i \cdot (\bar{x} - z_n) \le \alpha_i, \quad b_j \cdot (\bar{x} - z_n) = \beta_j, \quad \text{且 } Qx_n = Q\bar{x} \Rightarrow \forall n, \quad x_n \in U.
\]

利用恒等式 (7.104)，我们得到一个序列 \(\{x_n\} \subset U\)，使得

\[
\begin{aligned}
f(x_n) - f(\tilde{x}) &= (Q\tilde{x} + q) \cdot (x_n - \tilde{x}) + \frac{1}{2} Q(x_n - \tilde{x}) \cdot (x_n - \tilde{x}) \\
&= -n(Q\tilde{x} + q) \cdot (q + A^T \tilde{\lambda} + B^T \tilde{\mu} + Q\tilde{x}) \\
&+ n^2 \frac{1}{2} Q(q + A^T \tilde{\lambda} + B^T \tilde{\mu} + Q\tilde{x}) \cdot (q + A^T \tilde{\lambda} + B^T \tilde{\mu} + Q\tilde{x}) \\
&= -n q \cdot (q + A^T \tilde{\lambda} + B^T \tilde{\mu} + Q\tilde{x}) + n \tilde{x} \cdot \underbrace{Q(q + A^T \tilde{\lambda} + B^T \tilde{\mu} + Q\tilde{x})}_{=0} \\
&= -n \| q + A^T \tilde{\lambda} + B^T \tilde{\mu} + Q\tilde{x} \|^2 \\
&+ n \underbrace{(A^T \tilde{\lambda} + B^T \tilde{\mu} + Q\tilde{x}) \cdot (q + A^T \tilde{\lambda} + B^T \tilde{\mu} + Q\tilde{x})}_{=0}.
\end{aligned}
\]

由于 \(-q \notin C\)，\(q + A^T \tilde{\lambda} + B^T \tilde{\mu} + Q \tilde{x} \neq 0\) 且
\[
f(x_n) = f(\tilde{x}) = -n \| q + A^T \tilde{\lambda} + B^T \tilde{\mu} + Q \tilde{x} \|^2 \to -\infty
\]

当 \(n\) 趋于无穷大时。因此，\(q \notin C\) 意味着
\[
\sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) = \inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) = \inf_{x \in U} f(x) = -\infty;
\]

每个成员都等于 \(-\infty\)。

如果 \(-q \notin C\)，考虑函数 \(x \mapsto L(x, \lambda, \mu) = f(x) + (Ax - \alpha) \cdot \lambda + (Bx - \beta) \cdot \mu\)。由于 \(L\) 关于 \(x\) 是二次的，且其关于 \(x\) 的黑森矩阵为 \(Q \succeq 0\)，根据定理 2.2(i)，存在 \(x_{min} \in \mathbb{R}^n\) 的最小化器当且仅当 \(L\) 关于 \(x\) 的梯度为零，即 \(q + Qx_{min} + A^T \lambda + B^T \mu = 0\)。根据假设，存在 \((\tilde{\lambda}, \tilde{\mu}, \tilde{x}) \in \mathbb{R}_+^m \times \mathbb{R}^k \times \mathbb{R}^n\) 使得 \(-q = Q \tilde{x} + A^T \tilde{\lambda} + B^T \tilde{\mu}\) 且

\[
-\infty < -\frac{1}{2} Q \tilde{x} \cdot \tilde{x} - \tilde{\alpha} \cdot \tilde{\mu} = \beta = \inf_{x \in \mathbb{R}^n} L(x, \tilde{\lambda}, \tilde{\mu}) = \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu).
\]

对于 \((\tilde{\lambda}, \tilde{\mu})\)，最小化器 \(\tilde{x}\) 至核 \(Q\) 的一个元素是唯一的。确实，\(Q \tilde{x}_1 + A^T \tilde{\lambda} + B^T \tilde{\mu} = -q = Q \tilde{x}_2 + A^T \tilde{\lambda} + B^T \tilde{\mu}\) 意味着 \(\tilde{x}_2 - \tilde{x}_1 \in \text{核 } Q\)，并且，由于 \(Q\) 的对称性，\(Q \tilde{x}_2 \cdot \tilde{x}_2 = Q \tilde{x}_1 \cdot \tilde{x}_1 = Q \tilde{x}_1 \cdot \tilde{x}_1\)。对于那些不存在 \(x \in \mathbb{R}^n\) 使得 \(A^T \lambda + B^T \mu + Qx = -q\) 的 \((\lambda, \mu)\)，
\[
-\infty = \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu).
\]

因此，我们得到
\[
\begin{aligned}
-\infty &< \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) = \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) \le \inf f(x) < +\infty \\
&\Rightarrow Q \tilde{x} + A^T \lambda + B^T \mu = -q \\
&\Rightarrow -\infty < \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) = \inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) < +\infty.
\end{aligned}
\]

根据定理 7.10，由于 \( U \neq \emptyset\) 且 \(\inf f(U) > -\infty\)，存在 \(U\) 中的一个最小化器 \(\hat{x}\)，并且，根据部分 (ii)，存在一个鞍点。在两种情况下，都获得了强对偶性。

最后我们考虑 \( U = \emptyset\) 的情况，此时 \(\inf_{x \in U} f(x) = +\infty\)。如果 \(-q \notin C\)，那么，对于所有 \((x, \lambda, \mu) \in \mathbb{R}^n \times \mathbb{R}_+^m \times \mathbb{R}^k\)，\(\nabla_x L(x, \lambda, \mu) = q + Qx + A^\top \lambda + B^\top \mu \neq 0\) 并且，根据定理 3.3，

\[
\forall(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k, \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) = -\infty \Rightarrow \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) = -\infty.
\]

如果 \(-q \in C\)，则存在 \((\hat{x}, \hat{\lambda}, \hat{\mu}) \in \mathbb{R}^n \times \mathbb{R}_+^m \times \mathbb{R}^k\) 使得 \(\nabla_x L(\hat{x}, \hat{\lambda}, \hat{\mu}) = q + Q\hat{x} + A^\top \hat{\lambda} + B^\top \hat{\mu} = 0\) 且 \(H_L(\hat{x}, \hat{\lambda}, \hat{\mu}) = Q \succeq 0\)（因为 \(L\) 关于 \(x\) 是二次的）。根据定理 3.3，\(\hat{x} \in \mathbb{R}^n\) 是 \(L(x, \hat{\lambda}, \hat{\mu})\) 的一个最小化器，且

\[
-\infty < L(\hat{x}, \hat{\lambda}, \hat{\mu}) = \inf_{x \in \mathbb{R}^n} L(x, \hat{\lambda}, \hat{\mu}) = -\alpha \cdot \hat{\lambda} - \beta \cdot \hat{\mu} - \frac{1}{2} Q\hat{x} \cdot \hat{x},
\]

（如前所述，\(\hat{x}\) 至核 \(Q\) 的一个元素是唯一的。）由于 \(L\) 是二次的，其泰勒展开式给出

\[
\begin{aligned}
L(x, \lambda, \mu) &= L(\hat{x}, \hat{\lambda}, \hat{\mu}) + \underbrace{(Q\hat{x} + q + A^\top \hat{\lambda} + B^\top \hat{\mu}) \cdot (x - \hat{x})}_{=0} \\
&\quad + (A\hat{x} - \alpha) \cdot (\lambda - \hat{\lambda}) + (B\hat{x} - \beta) \cdot (\mu - \hat{\mu}) + \underbrace{\frac{1}{2} Q(x - \hat{x}) \cdot (x - \hat{x})}_{\succeq 0} \\
&\ge L(\hat{x}, \hat{\lambda}, \hat{\mu}) + (A\hat{x} - \alpha) \cdot (\lambda - \hat{\lambda}) + (B\hat{x} - \beta) \cdot (\mu - \hat{\mu}) \\
\Rightarrow \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) &\ge L(\hat{x}, \hat{\lambda}, \hat{\mu}) + (A\hat{x} - \alpha) \cdot (\lambda - \hat{\lambda}) + (B\hat{x} - \beta) \cdot (\mu - \hat{\mu}).
\end{aligned}
\]

由于 \(U = \emptyset\)，要么存在某个 \(j\) 使得 \(b_j \cdot \hat{x} - \hat{\beta}_j \neq 0\)，要么存在某个 \(i\) 使得 \(a_i \cdot \hat{x} - \hat{\alpha}_i > 0\)。在第一种情况下，选择以下序列：对于 \(n \ge 1\)

\[
\lambda_i^n = 0, \quad 1 \le i \le m, \quad \mu_j^n = \hat{\mu}_j + n(b_j \cdot \hat{x} - \hat{\beta}_j) \quad \text{且} \quad \mu_{j'}^n = 0, \quad j' \neq j
\]

\[
\Rightarrow \inf_{x \in \mathbb{R}^n} L(x, \lambda^n, \mu^n) \ge L(\hat{x}, \hat{\lambda}, \hat{\mu}) + n(b_j \cdot \hat{x} - \hat{\beta}_j)^2 \to +\infty.
\]

在第二种情况下，选择以下序列：对于 \(n \ge 1\)

\[
\mu_j^n = 0, \quad 1 \le j \le k, \quad \lambda_i^n = \hat{\lambda}_i + n(a_i \cdot \hat{x} - \hat{\alpha}_i) \quad \text{且} \quad \lambda_{i'}^n = 0, \quad i' \neq i
\]

\[
\Rightarrow \inf_{x \in \mathbb{R}^n} L(x, \lambda^n, \mu^n) \ge L(\hat{x}, \hat{\lambda}, \hat{\mu}) + n(a_i \cdot \hat{x} - \hat{\alpha}_i)^2 \to +\infty.
\]

因此，

\[
+\infty = \lim_{n \to +\infty} \inf_{x \in \mathbb{R}^n} L(x, \lambda^n, \mu^n) \le \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu).
\]




### 7.7 Fréchet 可微分目标函数

条件 (7.27) 是将在第 5 章针对非线性约束给出的拉格朗日乘数定理和卡鲁什–库恩–塔克定理的必要条件的原型。事实上，当目标函数 $f$ 是 Fréchet 可微分且约束函数是仿射的时，我们得到必要条件。

### 定理 7.13. 设 $U$ 如 (7.21) 所指定，$f : \mathbb{R}^n \to \mathbb{R}$。如果 $x$ 是 $f$ 在 $U$ 中的局部最小化点，且 $f$ 在 $x$ 处是 Fréchet 可微分的，则存在 $\lambda = (\lambda_1, ..., \lambda_m) \in \mathbb{R}^m$ 和 $\mu = (\mu_1, ..., \mu_k) \in \mathbb{R}^k$，使得

\begin{aligned}
\lambda_i \ge 0, \quad a_i \cdot x - \alpha_i \le 0, \quad \lambda_i(a_i \cdot x - \alpha_i) = 0, \quad 1 \le i \le m, \\
b_j \cdot h = 0, \quad 1 \le j \le k, \\
\nabla f(x) + \sum_{i=1}^m \lambda_i a_i + \sum_{j=1}^k \mu_j b_j = 0.
\end{aligned}

我们将在第 5 章看到，对于非仿射约束，$a_i$ 和 $b_j$ 将被相应约束函数的梯度所取代。

### 7.8 Farkas 引理及其扩展

对于由 (7.21) 指定的 $U$ 和 $q \in \mathbb{R}^n$，我们已看到以下三个条件的等价性：

\[ T_U(x) \subset \{x \in \mathbb{R}^n : q \cdot x \ge 0\} \Longleftrightarrow \{ \lambda_0 q : \lambda_0 \ge 0 \} \subset T_U(x)^* \Longleftrightarrow q \in T_U(x)^*. \]

这种等价性是 J. Farkas [1] 引理的扩展，可通过将切触锥 $T_U(x)$ 替换为 0 处的以下闭凸锥来获得：

\[ V \overset{\text{def}}{=} \left\{ x \in \mathbb{R}^n : \begin{array}{l} a_i \cdot x \le 0, \quad 1 \le i \le m \\ b_j \cdot x = 0, \quad 1 \le j \le k \end{array} \right\}, \]

### 引理 7.1. 给定 $q \in \mathbb{R}^n$ 和在 (7.107) 中定义的集合 $V$，以下三个条件等价：

\[ V \subset \{x \in \mathbb{R}^n : q \cdot x \ge 0\} \Longleftrightarrow \{ \lambda_0 q : \lambda_0 \ge 0 \} \subset V^* \Longleftrightarrow q \in V^*. \]

**证明.** 由定理 5.6(ii)，$C^* = \{ \lambda_0 q : \lambda_0 \ge 0 \}$。因此，如果 $C^* \subset V^*$，则对于 $\lambda_0 = 1$，有 $q \in V^*$。反之，如果 $q \in V^*$，则对于所有 $\lambda_0 \ge 0$，有 $\lambda_0 q \in V^*$，因为 $V^*$ 是 0 处的一个锥。因此，我们得到了最后两个等价性。至于前两个等价性，由于 $V$ 和 $C = \{x \in \mathbb{R}^n : q \cdot x \ge 0\}$ 都是 0 处的闭凸锥，根据定理 5.5(ii)，$V \subset C$ 当且仅当 $C^* \subset V^*$。

这给出了 Farkas 引理在有限个线性等式和不等式情况下的扩展。

### 引理 7.2. 设 $n \ge 1, m \ge 1, \text{且 } k \ge 1$ 为三个整数，且 $q, a_1, a_2, \dots, a_m, b_1, b_2, \dots, b_k$ 为 $\mathbb{R}^n$ 中的向量。以下条件等价：

- (i) \[ \left\{ x \in \mathbb{R}^n : \begin{array}{l} a_i \cdot x \le 0, 1 \le i \le m \\ b_j \cdot x = 0, 1 \le j \le k \end{array} \right\} \subset \left\{ x \in \mathbb{R}^n : q \cdot x \ge 0 \right\} \]
- (ii) \[ \{\lambda_0 q : \forall \lambda_0 \ge 0\} \subset \left\{ -\sum_{i=1}^m \lambda_i a_i - \sum_{j=1}^k \mu_j b_j : \begin{array}{l} \forall \lambda_i \ge 0, 1 \le i \le m, \\ \forall \mu_j \in \mathbb{R}, 1 \le j \le k, \end{array} \right\} \]
- (iii) \[ \exists \lambda_i \ge 0, 1 \le i \le m, \exists \mu_j \in \mathbb{R}, 1 \le j \le k, q + \sum_{i=1}^m \lambda_i a_i + \sum_{j=1}^k \mu_j b_j = 0. \]

### 8 通过次微分窥探最优性

在结束本章之前，我们非常简要地描述用次微分方法来表征最小化点。

如前面所见，函数在 $\mathbb{R}^n$ 子集上的局部下确界总可以重新表述为函数 $f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ 在 $\mathbb{R}^n$ 上的局部下确界：存在 $\hat{x}$ 和 $\hat{x}$ 的一个邻域 $V(\hat{x})$，使得

$\forall x \in V(\hat{x}), f(x) \ge f(\hat{x}).$

### 定义 8.1.

设 $f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ 且 $x \in \text{dom } f$。

- (i) $h \in \mathbb{R}^n$ 是 $f$ 在 $x$ 处的一个次梯度，如果存在 $x$ 的一个邻域 $V(x)$，使得 $\forall y \in V(x), f(y) - f(x) \ge h \cdot (y - x).$

$f$ 在 $x$ 处的所有次梯度的集合记为 $\partial f(x)$，并将被称为 $f$ 在 $x$ 处的*次微分*。$^{20}$

- (ii) $h \in \mathbb{R}^n$ 是 $f$ 在 $x$ 处的一个全局次梯度，如果 $\forall y \in \mathbb{R}^n, f(y) - f(x) \ge h \cdot (y - x).$

$f$ 在 $x$ 处的所有次梯度的集合记为 $\partial_{global} f(x)$，并将被称为 $f$ 在 $x$ 处的*全局次微分*。

按照惯例，对于所有 $x \notin \text{dom } f$，有 $\partial f(x) = \varnothing$ 和 $\partial_{global} f(x) = \varnothing$。

很容易验证两个次微分都是凸集，且 $\partial_{global} f(x)$ 是闭集。我们立即得到以下平凡的表征。

### 定理 8.1. 设函数 $f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}, \text{dom } f \neq \varnothing$。

- (i) $f$ 具有局部最小化点当且仅当存在 $\hat{x}$ 使得 $0 \in \partial f(\hat{x})$。
- (ii) $f$ 具有全局最小化点当且仅当存在 $\hat{x}$ 使得 $0 \in \partial_{global} f(\hat{x})$。

当 $f$ 是凸函数时，局部下确界与全局下确界重合，且 $\partial_{global} f(x) = \partial f(x)$，次微分可以轻易表征。

### 定理 8.2. 设 $f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$, dom $f \neq \emptyset$ 为凸函数。

- (i) 如果 $x \in \text{dom } f$，
  
  \(\partial f(x) = \{ h \in \mathbb{R}^n : \forall y \in \mathbb{R}^n, \underline{d} f(x, y-x) \ge h \cdot (y-x) \}.\) (8.1)

- (ii) 如果 $x \in \text{int}(\text{dom } f)$，对于所有 $v \in \mathbb{R}^n$，$d_H(x; v) = \overline{d}_C f(x; v)$ 且
  
  \(\partial f(x) = \{ h \in \mathbb{R}^n : \forall v \in \mathbb{R}^n, d_H f(x, v) \ge h \cdot v \}.\) (8.2)

这给出了次微分背后的一般思想。我们现在专门针对 Lipschitz 函数，并引用 F. H. Clarke [2, Props. 2.1.1 and 2.1.2, pp. 25–27] 中关于次微分的几个基本性质。这完成了第 3 章中关于 Lipschitz 函数的 Hadamard 半微分的定理 3.5(i) 和第 3.5.3 节。

### 定理 8.3. 设 $f : \mathbb{R}^n \to \mathbb{R}$ 在 $x$ 处是 Lipschitz 的，Lipschitz 常数为 $c(x)$。

- (i) 函数 $v \mapsto \overline{d}_C f(x; v) : \mathbb{R}^n \to \mathbb{R}$ 定义良好，正齐次且次可加，并且满足
  
  \(\forall v \in \mathbb{R}^n, \quad |\overline{d}_C f(x; v)| \le c(x) \|v\|.\) (8.3)

- (ii) 函数 $(x, v) \mapsto \overline{d}_C f(x; v)$ 是上半连续的。

- (iii) $\overline{d}_C f(x; -v) = \overline{d}_C (-f)(x; v)$.

考虑到凸函数的 $\partial f(x)$ 表征，我们引入一个更弱的次微分，它更适合 Lipschitz 函数。

### 定义 8.2. 设 $f : \mathbb{R}^n \to \mathbb{R}$ 在 $x$ 处是 Lipschitz 的，Lipschitz 常数为 $c(x)$。$f$ 在 $x$ 处的次微分是集合

\(\partial_C f(x) \stackrel{\text{def}}{=} \{ h \in \mathbb{R}^n : \overline{d}_C f(x; v) \ge h \cdot v \text{ for all } v \in \mathbb{R}^n \}.\) (8.4)

回顾第 3 章第 4.4 节定理 4.11，对于半凸函数，$\overline{d}_C f(x; v) = d_H f(x; v)$。因此，对于该类函数，半微分和次微分的优点可以结合。

### 定理 8.4. 设 $f : \mathbb{R}^n \to \mathbb{R}$ 在 $x$ 处是 Lipschitz 的，Lipschitz 常数为 $c(x)$。

- (i) $\partial_C f(x)$ 非空、凸、紧，并且
  
  \(\forall h \in \partial_C f(x), \quad \|h\| \le c(x).\) (8.5)

21 见第 3 章定义 3.8(i)。

- (ii) 对于每个 \( v \in \mathbb{R}^n \)，
  \(\overline{d}_C f(x; v) = \max\{h \cdot v : h \in \partial_C f(x)\}.\) (8.6)

与一般情况一样，函数 \(f\) 的一个局部最小化点 \(\bar{x}\) 将满足条件 \(0 \in \partial_C f(\bar{x})\)。因此，我们不再处理作为函数的半微分 $d_\Gamma f(x; v)$，而是处理作为凸紧集的次微分 $\partial_C f(x)$。*次微分演算*将涉及集值函数、集族的 lim、liminf 和 limsup（例如，参见 J.-P. AUBIN 和 H. FRANKOWSKA [1]），但系统阐述超出了本书的目标。在次微分（集值）演算中，基本函数运算采用以下形式：

\(\partial_C(f+g)(x) \subset \partial_C f(x) + \partial_C g(x)\)
\(\partial_C(f \vee g)(x) \subset \overline{\text{co}} (\partial_C f(x) \cup \partial_C g(x))\)
\(\partial_C(fg)(x) \subset g(x)\partial_C f(x) + f(x)\partial_C g(x).\)

### 9 练习

### 练习 9.1.
证明矩阵 (2.9) 是正定的。\(\square\)

### 练习 9.2.
考虑函数
\(f(x_1, x_2) = (x_1 + 1)^2 + (x_2 - 2)^2.\)

求 \(f\) 相对于集合
\(U = \{(x_1, x_2) : x_1 \ge 0 \text{ and } x_2 \ge 0\}.\)

的最小化点。证明。\(\square\)

### 练习 9.3.
考虑函数
\(f(x_1, x_2) \stackrel{\text{def}}{=} \frac{1}{2} \left[ (x_1 - 1)^2 + (x_2 + 2)^2 \right] + \frac{1}{2} x_1 x_2\) (9.1)

相对于集合进行最小化
\(U \stackrel{\text{def}}{=} \{(x_1, x_2) : x_1 \ge 0 \text{ and } x_2 \ge 0\}.\) (9.2)

求最小化点。证明。\(\square\)

### 练习 9.4.
设 \(P^1[0, 1]\) 为从 \([0, 1]\) 到 \(\mathbb{R}\) 的次数小于或等于 1 的多项式集合；即，
\(p(x) = ax + b, \quad \forall a \in \mathbb{R}, \quad \forall b \in \mathbb{R}.\)





考虑函数

$$
f(p) \stackrel{\text{def}}{=} \int_0^1 \left(p(x) - (2x - 1)^2\right)^2 \, dx.
$$

刻画并求出相对于集合使 \(f\) 极小的多项式

$$
U \stackrel{\text{def}}{=} \{p \in P^1[0, 1] : \forall x \in [0, 1], p(x) \ge 0\}.
$$

提示：证明 \(b_0(x) = 1 - x\) 和 \(b_1(x) = x\) 是 \(P^1[0, 1]\) 的基函数，并且

$$
U = \{p_0 b_0 + p_1 b_1 : \forall p_0 \ge 0 \text{ and } \forall p_1 \ge 0\}.
$$

然后证明 \(U\) 是 \(P^1[0,1]\) 中的凸锥。

## 练习 9.5.

计算 \(\mathbb{R}^2\) 以下子集的对偶锥。

- (i) \(U_1 = \{(x, y) \in \mathbb{R}^2 : x = 0 \text{ and } y \ge 0\}\)
- (ii) \(U_2 = \{(x, y) \in \mathbb{R}^2 : x + 5y \ge 0 \text{ and } 2x + 3y \le 0\}\)
- (iii) \(U_3 = \{(x, y) \in \mathbb{R}^2 : 2x + y \ge 0 \text{ and } 10x + 5y \le 0\}\)
- (iv) \(U_4 = \{(x, y) \in \mathbb{R}^2 : x + y = 0 \text{ and } 2x + 3y \ge 0\}\)
- (v) \(U_5 = \{(1, 2), (3, 1)\}.\)

## 练习 9.6.

通过使用松弛变量和/或额外变量，并将不等式转换为等式及反之，证明定义 7.1 中线性规划的标准形式、规范形式和不等式形式的等价性。

## 练习 9.7.

设 \(Q\) 为一个 \(n \times n\) 对称矩阵，\(B\) 为一个 \(m \times n (m \le n)\) 矩阵。设 \(a \in \mathbb{R}^n\) 和 \(b \in \mathbb{R}^m\) 为两个向量。考虑函数

$$
f(x) = \frac{1}{2} Qx \cdot x - a \cdot x, \quad (9.3)
$$

约束集

$$
U = \{x \in \mathbb{R}^n : Bx = b\}, \quad (9.4)
$$

以及极小化问题

$$
\inf \{f(x) : x \in U\}. \quad (9.5)
$$

(i) 证明向量 \(\hat{x} \in \mathbb{R}^n\) 是问题 (9.5) 的唯一解，当且仅当存在向量 \(\hat{\lambda} \in \mathbb{R}^m\) 使得

$$
\begin{cases} Q\hat{x} + B^\top \hat{\lambda} = a \\ B\hat{x} = b \end{cases} \quad (9.6)
$$

$$
\forall h \in \text{Ker } B, h \neq 0, \quad Qh \cdot h \ge 0. \quad (9.7)
$$

(ii) 证明如果矩阵 \(B\) 的秩为 \(m\) 且矩阵 \(Q\) 正定，那么对于所有 \(a\) 和 \(b\)，问题 (9.5) 总是存在唯一解。

(iii) 假设矩阵 \(B\) 的秩为 \(m\) 且 \(Q\) 正定。给出解 \(\hat{x}\) 关于数据 \(a, B\) 和 \(b\) 的表达式 [证明 \(BQ^{-1}B^T\) 可逆并消去 \(\hat{\lambda}\)]。

(iv) （参见第 2 章示例 9.7 中的边际函数。）假设矩阵 \(B\) 的秩为 \(m\) 且 \(Q\) 正定。记 \(\hat{x}(b)\) 为对应于 \(b\) 的 (9.5) 的解，并定义新函数

$g(b) = f(\hat{x}(b))$.

证明

$\nabla g(b) = -\hat{\lambda}(b)$,

其中 \(\hat{\lambda}(b)\) 是第 (i) 部分中的向量 \(\hat{\lambda}\) [将 \((\hat{x}(b), \hat{\lambda}(b))\) 作为 \(B, Q, b\) 和 \(a\) 的函数计算，并使用链式法则得到复合函数 \(f(\hat{x}(b))\) 的半微分]。

![](img/5414775b3c1dab235750c9da1042cf00_252_0.png)

## 第 5 章 可微分约束优化

### 1 约束问题

相对于 \(U\) 的目标函数 \( f : \mathbb{R}^n \to \mathbb{R} \) 的一个局部极小化点 \( x \in U \)，且 \( f \) 在 \( x \) 处是 Fréchet 可微的，满足第 4 章定理 6.1(ii) 中的 *必要最优条件* (6.4)：

\( T_U(x) \subset C_f(x) \stackrel{\text{def}}{=} \{h \in \mathbb{R}^n : \nabla f(x) \cdot h \ge 0\}.\)

它等价于第 4 章定理 6.3(iii) 中的 *对偶最优条件* (6.14)：

\( \nabla f(x) \in T_U(x)^*.\)

锥 \( T_U(x) \) 及其对偶 \( T_U(x)^* \) 将需要被刻画。在本章中，我们考虑由有限个等式和/或不等式约束通过函数（称为 *约束函数*）指定的集合 \( U \)，这些函数在 \( x \in U \) 处是 Fréchet 可微的，或在 \( x \) 的邻域内属于 \( C^{(1)} \) 类。这将需要刻画锥 \( T_U(x) \) 及其对偶 \( T_U(x)^* \)。第 2 节研究由等式约束指定的 \( U \) 的情况

\( U \stackrel{\text{def}}{=} \{x \in \mathbb{R}^n : g_j(x) = 0, 1 \le j \le m\},\)

对于 \( m \) 个函数

\( g_j : \mathbb{R}^n \to \mathbb{R}, 1 \le j \le m.\)

这导致了 *拉格朗日乘数定理*。第 3 节将考虑由不等式约束给出的 \( U \)：

\( U \stackrel{\text{def}}{=} \{x \in \mathbb{R}^n : g_j(x) \le 0, 1 \le j \le m\},\)

其中 \( g_j \) 是 (1.4) 中的函数。这导致了 *Karush–Kuhn–Tucker 定理*。最后，第 4 节将考虑由等式和不等式约束同时指定的集合 \( U \)。

#### 2 等式约束：拉格朗日乘数定理

###### 2.1 可行方向切触锥

考虑集合

\( U \stackrel{\text{def}}{=} \{x \in \mathbb{R}^n : g_j(x) = 0, \quad 1 \le j \le m \} \quad (2.1) \)

由 \( m \) 个函数 \( g_j : \mathbb{R}^n \rightarrow \mathbb{R}, 1 \le j \le m \) 指定。目标是证明，对于在 \( x \) 邻域内属于 \( C^{(1)} \) 类的 \( g_j \) 以及关于向量函数 \( g = (g_1, \dots, g_m) : \mathbb{R}^n \rightarrow \mathbb{R}^m \) 在点 \( x_0 \in U \) 处的雅可比矩阵的假设，

\( T_U(x_0) = \{h \in \mathbb{R}^n : \nabla g_j(x_0) \cdot h = 0, \quad 1 \le j \le m \}. \quad (2.2) \)

因此，根据第 4 章定理 7.2(ii)，对偶锥为

\( T_U(x_0)^* = \left\{ \sum_{j=1}^m \lambda_j \nabla g_j(x_0) : \forall \lambda_j \in \mathbb{R}, \quad \forall j = 1, \dots, m \right\}. \quad (2.3) \)

使用对偶必要最优条件 (1.2)，

\( \exists (\lambda_1, \dots, \lambda_m) \in \mathbb{R}^m \text{ such that } \nabla f(x_0) + \sum_{j=1}^m \lambda_j \nabla g_j(x_0) = 0. \quad (2.4) \)

这是拉格朗日乘数定理的主要结论。

证明的核心元素是 (2.2)，将在合理假设下建立。恒等式 (2.2) 单向证明较容易。

**引理 2.1。** 设 \( x_0 \in \mathbb{R}^n \)，\( g_j : \mathbb{R}^n \rightarrow \mathbb{R}, 1 \le j \le m \)，并且

\( U_0 \stackrel{\text{def}}{=} \{x \in \mathbb{R}^n : g_j(x) = g_j(x_0), \quad 1 \le j \le m \}. \)

- (i) 如果 \( g_j \)’s 在 \( x_0 \) 处是 Hadamard 半可微的，那么

\( T_{U_0}(x_0) \subset \{h \in \mathbb{R}^n : d_H g_j(x_0; h) = 0, \quad 1 \le j \le m \}. \quad (2.5) \)

- (ii) 如果 \( g_j \)’s 在 \( x_0 \) 处是 Fréchet 可微的，那么

\( T_{U_0}(x_0) \subset \{h \in \mathbb{R}^n : \nabla g_j(x_0) \cdot h = 0, \quad 1 \le j \le m \}. \quad (2.6) \)

**证明。** 根据 \( U_0 \) 在 \( x_0 \) 处的可行方向 \( h \) 的定义，存在序列 \( \{t_n > 0\} \)，当 \( n \rightarrow \infty \) 时 \( t_n \searrow 0 \)，使得

\( \forall n, \exists x_n \in U_0, \text{ and } \lim_{n \rightarrow \infty} \frac{x_n - x_0}{t_n} = h. \)

(i) 由于 \(x_n \in U_0, g_j(x_n) = g_j(x_0), 1 \le j \le m\)，我们可以写成

\(d_H g_j(x_0; h) = \frac{g_j(x_n) - g_j(x_0)}{t_n} - \left( \frac{g_j(x_n) - g_j(x_0)}{t_n} - d_H g_j(x_0; h) \right)\)

\(= - \left( \frac{g_j\left(x_0 + t_n \frac{x_n - x_0}{t_n}\right) - g_j(x_0)}{t_n} - d_H g_j(x_0; h) \right).\)

由于 \((x_n - x_0)/t_n \to h\) 且 \(g_j\) 在 \(x_0\) 处是 Hadamard 半可微的，右边趋于零，且 \(d_H g_j(x_0; h) = 0\)。

(ii) 由 (i) 可知，因为 \(d_H g_j(x_0; h) = \nabla g_j(x_0) \cdot h\)。

当 \(g\) 是仿射的，即 \(g(x) = Bx - b\)，其中 \(B\) 为 \(m \times n\) 矩阵，\(b \in \mathbb{R}^m\) 为向量时，锥 \(T_U(x)\) 已由第 4 章定理 7.1 的表达式 (7.3) 刻画：

\(T_U(x) = \{h \in \mathbb{R}^n : Bh = 0\} = \text{Ker } B\)

且 (2.2) 中取等号。存在 \(x_0 \in U\) 使得 \(f\) 极小的必要最优条件变为

\(\exists x_0 \in U \text{ such that } \nabla f(x_0) \in (\text{Ker } B)^* = (\text{Ker } B)^\perp = \text{Im } B^\top.\)

这等价于

\(\exists x_0 \in \mathbb{R}^n, \exists \lambda \in \mathbb{R}^m \text{ such that } \left\{ \begin{array}{l} \nabla f(x_0) + B^\top \lambda = 0 \\ B x_0 = b. \end{array} \right.\)

我们将稍后看到，这个条件比我们将从拉格朗日乘数定理中得到的条件稍强。它不要求 \(D g(x_0) = B\) 是满射或具有最大秩。

对于一般非线性向量函数 \(g\)，要在另一方向上证明 (2.2) 更困难，我们将求助于下一节将回顾的隐函数定理。

##### 2.2 雅可比矩阵和隐函数定理

将函数序列 \(g_j : \mathbb{R}^n \to \mathbb{R}, 1 \le j \le m\) 与向量值函数

\(x \mapsto g(x) \stackrel{\text{def}}{=} (g_1(x), \dots, g_m(x)) = \sum_{j=1}^m g_j(x) e_j^m : \mathbb{R}^n \to \mathbb{R}^m,\)

识别是方便的，其中 \(\{e_j^m : 1 \le j \le m\}\) 是 \(\mathbb{R}^m\) 中的标准正交基。我们在第 3 章第 5 节中见过实值和向量值函数的各种半微分和微分概念，以及 *雅可比映射* 和 *雅可比矩阵* 的概念（参见第 3 章定义 3.7）。我们为向量值函数 \(g : \mathbb{R}^n \to \mathbb{R}^m\) 完善定义。





### 定义 2.1.

g 在 x 处是 Fréchet 可微的，如果每个 $g_i$ 在 x 处都是 Fréchet 可微的。

### 注释 2.1.

该定义完全等价于

- (i) 对所有 $v \in \mathbb{R}^n$，$d_H g(x; v)$ 在 $\mathbb{R}^m$ 中存在，且
- (ii) 映射 $v \mapsto d_H g(x; v): \mathbb{R}^n \to \mathbb{R}^m$ 是线性的。

当 g 在 x 处是 Fréchet 可微时，映射

```
$v \mapsto Dg(x)v \stackrel{\text{def}}{=} dg_H(x; v): \mathbb{R}^n \to \mathbb{R}^m$
```

是线性的。通过引入 $\mathbb{R}^m$ 的标准正交基 $\{e_i^m: 1 \le i \le m\}$ 和 $\mathbb{R}^n$ 的标准正交基 $\{e_j^n: 1 \le j \le n\}$，$g$ 的第 $i$ 个分量对 $x$ 的第 $j$ 个分量的偏导数由下式给出

```
$\partial_j g_i(x) = e_i^m \cdot Dg(x)e_j^n, \quad 1 \le i \le m, 1 \le j \le n.$
```

我们还将使用记号 $\partial g_i / \partial x_j(x)$。很容易验证

```
$v = \sum_{j=1}^n v_j e_j^n \mapsto Dg(x)v = \sum_{i=1}^m [Dg(x)v]_i e_i^m = \sum_{i=1}^m \left[ \sum_{j=1}^n \partial_j g_i(x) v_j \right] e_i^m.$ (2.7)
```

定义与 $Dg(x)$ 关联的 $g$ 分量的一阶偏导数的雅可比矩阵 $[Dg(x)]$：

```
$[Dg(x)]_{ij} \stackrel{\text{def}}{=} [Dg(x)e_j^n]_i$, that is, $[Dg(x)] = \begin{bmatrix} \frac{\partial g_1}{\partial x_1}(x) & \dots & \frac{\partial g_1}{\partial x_n}(x) \\ \frac{\partial g_2}{\partial x_1}(x) & \ddots & \frac{\partial g_2}{\partial x_n}(x) \\ \vdots & \ddots & \vdots \\ \frac{\partial g_m}{\partial x_1}(x) & \dots & \frac{\partial g_m}{\partial x_n}(x) \end{bmatrix}$ (2.8)
```

这是一个 $m \times n$ 矩阵。为求简洁，我们将使用相同的记号 $Dg(x)$ 来表示第 3 章定义 3.7 中的雅可比映射和 (2.8) 中的雅可比矩阵 $[Dg(x)]$。

### 定义 2.2.

给定开集 $\Omega \subset \mathbb{R}^n$，如果 g 的每个分量 $g_i$ 在 $\Omega$ 上都是 $C^1(\Omega)$ 类，则称函数 g 在 $\Omega$ 上是 $C^1(\Omega)$ 类。

### 定义 2.3.

当 g 在 $x_0$ 处是 Gateaux 可微时，如果映射 $Dg(x_0): \mathbb{R}^n \to \mathbb{R}^m$ 是满射$^1$（或等价地，雅可比矩阵具有最大秩 $m$），则称 $x_0$ 是 g 的正则点。否则，我们称 $x_0$ 是 g 的奇点。

$^1$我们也说 g 在点 $x_0$ 处是下沉映射。

### 注释 2.2.

为了使映射 $g : \mathbb{R}^n \to \mathbb{R}^m$ 具有正则点，必须满足 $n \ge m$。在 $m = 1$ 的情况下，点 $x_0$ 是正则点当且仅当 $\nabla g(x_0) \neq 0$。

最后，回顾隐函数定理（参见附录 A 中的定理 2.1 及其证明）。

### 定理 2.1（隐函数定理）。

设 $g : \mathbb{R}^n \to \mathbb{R}^m$ 在正则点 $x_0 \in \mathbb{R}^n$ 的一个邻域内是 $C^{(1)}$ 类，即 $Dg(x_0)$ 是满射。那么，对于每个 $h \in \mathbb{R}^n$，存在 $t_0 > 0$ 和一个 $C^{(1)}$ 类的函数 $x : [-t_0, t_0] \to \mathbb{R}^n$，使得

```
\begin{cases} x(0) = x_0 \\ x'(0) = h \quad \text{and} \quad g(x(t)) = g(x_0) + t Dg(x_0)h, \quad -t_0 < t < t_0. \end{cases} \quad (2.9)
```

### 2.3 拉格朗日乘数定理

我们现在使用定理 2.1 来完成 2.1 节中的引理 2.1。

### 引理 2.2.

设 $x_0 \in \mathbb{R}^n$，$g_j : \mathbb{R}^n \to \mathbb{R}, 1 \le j \le m$，是在 $x_0$ 邻域内 $C^{(1)}$ 类的函数，并定义集合

```
$U_0 \stackrel{\text{def}}{=} \{ x \in \mathbb{R}^n : g_j(x) = g_j(x_0), 1 \le j \le m \}.$
```

- (i) 如果 $x_0$ 是 g 的正则点，则

```
$T_{U_0}(x_0) = \{ h : Dg(x_0)h = 0 \} = \{ h : \nabla g_j(x_0) \cdot h = 0, 1 \le j \le m \}.$ (2.10)
```

- (ii) 如果 $x_0 \in \mathbb{R}^n$ 是 g 的奇点，则存在 $\lambda = (\lambda_1, ..., \lambda_m) \neq (0, ..., 0)$，使得

```
$Dg(x_0)^\top \lambda = \sum_{j=1}^m \lambda_j \nabla g_j(x_0) = 0.$ (2.11)
```

**证明。** (i) (2.10) 的右边等于 $Dg(x_0)$ 的核。根据引理 2.1，$T_{U_0}(x_0) \subset \text{Ker } Dg(x_0)$。我们现在证明任何 $h \in \text{Ker } Dg(x_0)$ 都是可接受方向。由于 $x_0$ 是正则点，根据定理 2.1，

```
$\exists \theta > 0, \exists x : ]-t_0, t_0[ \to \mathbb{R}^n$ of class $C^{(1)}$ such that $x(0) = x_0, x'(0) = h, \text{ and } g(x(t)) = g(x_0) + t Dg(x_0)h, \quad -t_0 < t < t_0.$
```

因此，如果 $h \in \text{Ker } Dg(x_0)$，则 $Dg(x_0)h = 0$，

```
$\forall t \in ]-t_0, t_0[, \quad g(x(t)) = g(x_0) \Rightarrow x(t) \in U_0$
```

和

```
$\lim_{t \to 0} \frac{x(t) - x(0)}{t} = x'(0) = h.$
```

根据 $T_{U_0}(x_0)$ 元素的定义，$h \in T_{U_0}(x_0)$ 且 $\text{Ker } Dg(x_0) \subset T_{U_0}(x_0)$。

(ii) 当 $x_0$ 是 g 的奇点时，映射 $Dg(x_0)$ 不是满射，且存在 $\lambda = (\lambda_1, \dots, \lambda_m) \neq (0, \dots, 0)$，使得

$\forall h \in \mathbb{R}^n, \quad (\lambda_1, \dots, \lambda_m) \cdot Dg(x_0)h = 0 \implies \sum_{j=1}^m \lambda_j \nabla g_j(x_0) = 0,$

或等价地 $Dg(x_0)^\top \lambda = 0$。

我们现在给出主定理的几个版本。

### 定理 2.2（拉格朗日乘数定理）。

设 \(f : \mathbb{R}^n \to \mathbb{R}\) 和

\(U \stackrel{\text{def}}{=} \{x \in \mathbb{R}^n : g_j(x) = 0, \quad 1 \le j \le m\}\)

由函数 \(g_j : \mathbb{R}^n \to \mathbb{R}, 1 \le j \le m\) 指定。假设

- (a) $f$ 在 $x_0 \in U$ 处相对于 $U$ 有局部最小值，

- (b) $f$ 在 $x_0$ 处是 Fréchet 可微的，

- (c) $g_j : \mathbb{R}^n \to \mathbb{R}, 1 \le j \le m$，在 $x_0$ 的一个邻域内是 $C^{(1)}$ 类。

那么，我们有以下性质。

- (i) 如果 $x_0$ 是 g 的正则点，则存在 $\lambda \in \mathbb{R}^m$，使得

\(\nabla f(x_0) + Dg(x_0)^\top \lambda = 0 \quad \text{and} \quad g(x_0) = 0.\)

- (ii) 如果 $x_0$ 是 g 的奇点，则存在 $0 \neq \lambda \in \mathbb{R}^m$，使得

\(Dg(x_0)^\top \lambda = 0 \quad \text{and} \quad g(x_0) = 0.\)

- (iii) 存在 $(\lambda_0, (\lambda_1, \dots, \lambda_m)) \in \mathbb{R} \times \mathbb{R}^m$，不全为零，使得 $\lambda_0 \ge 0$ 且

\(\lambda_0 \nabla f(x_0) + Dg(x_0)^\top \lambda = 0 \quad \text{and} \quad g(x_0) = 0.\)

- (iv) 存在 $\lambda_0 \ge 0$ 和 $(\lambda_1, \dots, \lambda_m) \in \mathbb{R}^m$，不全为零，使得

\(\lambda_0 \nabla f(x_0) + \sum_{j=1}^m \lambda_j \nabla g_j(x_0) = 0 \quad \text{and} \quad g_j(x_0) = 0, \quad 1 \le j \le m.\)

或等价地，

\(\frac{\partial L}{\partial x_i}(x_0, \lambda) = 0, \quad 1 \le i \le n, \text{ and } \frac{\partial L}{\partial \lambda_j}(x_0, \lambda) = 0, \quad 1 \le j \le m,\)

通过引入拉格朗日函数

\(L(x, \lambda) \stackrel{\text{def}}{=} \lambda_0 f(x) + \sum_{j=1}^m \lambda_j g_j(x)\)

对于 $x \in \mathbb{R}^n$ 和 $\lambda = (\lambda_0, \lambda_1, \dots, \lambda_m) \in \mathbb{R} \times \mathbb{R}^m$。

- (v) 部分 (i)-(iv) 的条件也在 $U$ 中使 $f$ 相对于 $U$ 达到局部最大值的点 $x_0$ 处得到验证。

### 注释 2.3.

如定理 2.2 部分 (v) 所述，其应用不仅产生局部最小值，也产生局部最大值。因此条件 $\lambda_0 \ge 0$ 是人为的。确实，通过将 (2.16) 中的第一个方程乘以 $-1$ 并引入新乘数 $\mu_i = -\lambda_i$，我们得到存在不全为零的乘数，使得 $\mu_0 \le 0$。这将对应于 $f$ 相对于 $U$ 的局部最大化点 $x_0 \in U$。

**证明。** (i) 根据第 4 章定理 6.3(ii)，如果 $f$ 在 $f$ 的局部最小化点 $x_0 \in U$ 的一个邻域内是 Fréchet 可微的，则必要条件 $\nabla f(x_0) \in T_U(x_0)^*$ (2.19) 得到验证。由于 $x_0 \in U$ 是 $g = (g_1, ..., g_m)$ 的正则点，则 $g(x_0) = 0$，并且我们从引理 2.2(i) 的恒等式 (2.10) 得到，$T_U(x_0) = \text{Ker } Dg(x_0) = \{h : \nabla g_j(x_0) \cdot h = 0, 1 \le j \le m\}.$ (2.20)

因此，根据第 4 章定理 7.2(i) 中对偶锥的刻画，$T_U(x_0)^* = \text{Ker } Dg(x_0)^* = \text{Ker } Dg(x_0)^\top = \text{Im } Dg(x_0)^\top$。因此，存在 $\alpha \in \mathbb{R}^m, \alpha \neq 0$，使得 $\nabla f(x_0) - Dg(x_0)^\top \alpha = 0.$ 

选择 $\lambda = -\alpha$ 以得到 (2.13) 中的第一个恒等式。由于 $x_0 \in U, g(x_0) = 0$，我们得到 (2.15) 中的第二个恒等式。 (ii) 如果 $x_0$ 是 g 的奇点，根据引理 2.2(ii)，存在 $\lambda = (\lambda_1, ..., \lambda_m) \neq (0, ..., 0)$，使得 $Dg(x_0)^\top \lambda = 0.$ 

(iii) 将 (i) 与恒等式 (2.15) 中的 $\lambda_0 = 1$ 结合，并将 (ii) 与恒等式 (2.15) 中的 $\lambda_0 = 0$ 结合。 (iv) 我们通过使用 $Dg(x_0)^\top$ 的显式表达式来显式化部分 (iii) 中的恒等式 (2.15)：$\forall \lambda = (\lambda_1, ..., \lambda_m) \in \mathbb{R}^m, \quad Dg(x_0)^\top \lambda = \sum_{j=1}^m \lambda_j \nabla g_j(x_0).$

(v) 如果 $x_0 \in U$ 是 $f$ 在 $U$ 中的局部最大化点，则只需将 $f$ 替换为 $-f$ 即可回到局部最小化点的情况。例如，根据部分 (iii)，存在 $\lambda_0 \ge 0$ 和 $(\lambda_1, ..., \lambda_m) \in \mathbb{R}^m$，不全为零，使得 $-\lambda_0 \nabla f(x_0) + \sum_{j=1}^m \lambda_j \nabla g_j(x_0) = 0$ 且 $g_j(x_0) = 0, 1 \le j \le m.$ (2.21)

两边乘以 $-1$，$\lambda_0 \nabla f(x_0) + \sum_{j=1}^m (-\lambda_j) \nabla g_j(x_0) = 0$ 且 $g_j(x_0) = 0, 1 \le j \le m.$ (2.22)

因此，对于局部最大化点，部分 (iii) 的条件（针对局部最小化点）通过乘数 $\lambda'_0 = \lambda_0 \ge 0$ 和 $\lambda'_j = -\lambda_j \in \mathbb{R}, 1 \le j \le m$ 得到验证。





## 注 2.4.

需要注意的是，当 \(x_0\) 是 \(g\) 的正则点时，我们总可以取 \(\lambda_0 = 1\)。还需注意，定理的条件对于 \(U\) 中 \(g\) 的奇点始终成立，无论它们是否对应 \(f\) 在 \(U\) 内的局部极小值或极大值。

## 例 2.1.

考虑目标函数 \(f : \mathbb{R}^2 \rightarrow \mathbb{R}\) 和约束函数 \(g : \mathbb{R}^2 \rightarrow \mathbb{R}\)，属于 \(C^{(1)}\) 类：

\(x = (x_1, x_2) \mapsto f(x) \stackrel{\text{def}}{=} x_1(1+x_2) \text{ and } x = (x_1, x_2) \mapsto g(x) \stackrel{\text{def}}{=} x_1 + x_2^2,\)

\(U \stackrel{\text{def}}{=} \{x = (x_1, x_2) : g(x) = 0\} \quad L(x, \lambda) = \lambda_0 f(x) + \lambda_1 g(x).\)

梯度 \(\nabla g(x)\) 为

\(\frac{\partial g}{\partial x_1}(x) = 1, \frac{\partial g}{\partial x_2}(x) = 2x_2 \text{ and } \nabla g(x) \cdot v = \begin{bmatrix} 1 \\ 2x_2 \end{bmatrix} \cdot \begin{bmatrix} v_1 \\ v_2 \end{bmatrix}\)

而映射 \(v \mapsto \nabla g(x) \cdot v : \mathbb{R}^2 \rightarrow \mathbb{R}\) 是满射，因为

\(\forall x = (x_1, x_2), \quad \nabla g(x) = \begin{bmatrix} 1 \\ 2x_2 \end{bmatrix} \neq \begin{bmatrix} 0 \\ 0 \end{bmatrix}.\)

因此我们可以取 \(\lambda_0 = 1\) 并应用拉格朗日乘数定理：

\(L(x, \lambda) = f(x) + \lambda_1 g(x) = x_1(1+x_2) + \lambda_1(x_1 + x_2^2)\)

\(\begin{cases} \frac{\partial L}{\partial x_1}(x, \lambda) = (1+x_2) + \lambda_1 = 0, \quad \frac{\partial L}{\partial x_2}(x, \lambda) = x_1 + 2\lambda_1 x_2 = 0 \\ \frac{\partial L}{\partial \lambda_1}(x, \lambda) = x_1 + x_2^2 = 0. \end{cases}\)

由此得

\(\lambda_1 = -(1+x_2) \Rightarrow x_1 = 2x_2(1+x_2) \Rightarrow 2x_2(1+x_2) + x_2^2 = 0 \Rightarrow 3x_2^2 + 2x_2 = 0 \Rightarrow x_2 = 0 \text{ or } x_2 = -2/3.\)

局部极小值的两个候选点为

\(\begin{cases} a = (0,0), \quad b = (-\frac{4}{9}, -\frac{2}{3}) \\ f(a) = 0, \quad f(b) = -\frac{25}{27}. \end{cases}\)

全局极小值的潜在候选点是 \(a\)。然而，此刻我们无法得出结论，因为拉格朗日乘数法同时给出局部极小点和极大点。

进一步深入分析，利用约束消去 \(f(x_1, x_2)\) 中的变量 \(x_1\)，得到一个单变量实函数

\(h(x_2) = f(-x_2^2, x_2) = -x_2^2(1+x_2)\)

在 \(\mathbb{R}\) 上求极小。不难看出

\(h(x_2) \to -\infty \text{ when } x_2 \to +\infty\)
\(h(x_2) \to +\infty \text{ when } x_2 \to -\infty.\)

因此，不存在有限的全局极小值或极大值。由于 \(h\) 属于 \(C^{(2)}\) 类，局部极小值和极大值的表征如下：

| 极小值 | 极大值 |
| :--- | :--- |
| \(\frac{dh}{dx_2}(x_2) = 0\) | \(\frac{dh}{dx_2}(x_2) = 0\) |
| \(\frac{d^2h}{dx_2^2}(x_2) \ge 0\) | \(\frac{d^2h}{dx_2^2}(x_2) \le 0.\) |

得到，

![](img/5414775b3c1dab235750c9da1042cf00_260_0.png)

**图 5.1.** 函数 \(y = h(x)\)。

\(\frac{dh}{dx_2}(x_2) = -x_2(2+3x_2), \frac{d^2h}{dx_2^2}(x_2) = -2(3x_2+1)\)

以及

局部极小值 \(x_2^* = - \frac{2}{3}; \frac{d^2h}{dx_2^2}(x_2^*) = +2\)
局部极大值 \(x_2^* = 0, \frac{d^2h}{dx_2^2}(x_2^*) = -2.\)

确实，不难看出

\(\frac{d^2h}{dx_2^2}(x_2) = \left\{ \begin{array}{ll} > 0, & x_2 < -\frac{1}{3} \\ = 0, & x_2 = -\frac{1}{3} \\ < 0, & x_2 > -\frac{1}{3} \end{array} \right.\)

## 例 2.2.

考虑 \(C^{(1)}\) 类的目标函数和约束函数 \(f, g : \mathbb{R}^n \to \mathbb{R}\)

\(f(x) = a \cdot x, a \in \mathbb{R}^n\) and \(g(x) = \|x\|^2 - 1\)

以及极大化问题

\(\sup_{x \in \mathbb{R}^n \atop g(x)=0} f(x) \text{ or } \sup_{x \in U} f(x) \text{ or } \inf_{x \in U} -f(x), \quad U \stackrel{\text{def}}{=} \{x \in \mathbb{R}^n : g(x) = 0\}.\)

我们将 \(f \to -f\) 变换回极小化问题。由于 \(f\) 是连续的，且集合 \(U\) 是半径为一的紧致球面，根据魏尔斯特拉斯定理，在 \(U\) 中至少存在一个极小点和一个极大点。

约束 \(g(x) = 0\) 的所有点都是 \(g\) 的正则点，因为

\(\nabla g(x) = 2x \neq 0 \text{ for } 0 = g(x) = \|x\|^2 - 1\)

并且我们可以取 \(\lambda_0 = 1\)：

\(0 = -\nabla f(x) + \lambda \nabla g(x) = -a + 2\lambda x \text{ and } \|x\|^2 = 1.\)

若 \(a = 0\)，则对 \(U\) 中所有点都有 \(f(x) = 0\)，这些点既是全局极小点也是全局极大点。若 \(a \neq 0\)，则

\(0 \neq \|a\| = 2|\lambda| \|x\| = 2|\lambda| \Rightarrow \lambda \neq 0\)

\(x = \frac{1}{2\lambda} a \Rightarrow x = \pm \frac{a}{\|a\|} \Rightarrow f(a/\|a\|) = \|a\| \text{ and } f(-a/\|a\|) = -\|a\|.\)

观察到

\(|f(x)| = |a \cdot x| \le \|a\| \|x\| \text{ by Schwartz's inequality } \Rightarrow \forall x \text{ such that } \|x\| = 1, |f(x)| \le \|a\|.\)

我们得出结论

\(x = -\frac{a}{\|a\|} \text{ minimizes } f(x) \text{ for } \|x\|^2 = 1\)

\(x = \frac{a}{\|a\|} \text{ maximizes } f(x) \text{ for } \|x\|^2 = 1.\)

## 例 2.3.

考虑约束函数

\[ g(x, y) = (x^2 + y^2 - 1)^2. \]

则

\[ \nabla g(x, y) = 2(x^2 + y^2 - 1) \begin{bmatrix} 2x \\ 2y \end{bmatrix} \]

且对所有

\[ (x, y) \in U \stackrel{\text{def}}{=} \{(x, y) : g(x, y) = 0\} \]

有

\[ \forall (x, y) \in U, \quad \nabla g(x, y) = 0, \]

且 \( U \) 中没有一点是 \( g \) 的正则点。给定任意目标函数 \( f \)，拉格朗日乘数定理的结论对约束集 \( U \) 中的所有点均成立。因此，对约束进行平方运算不会提供关于 \( f \) 的局部极小点或极大点的任何信息。

## 例 2.4.

求原点 (0, 0) 到椭圆的最短距离和最远距离

\[ U = \left\{ x = (x_1, x_2) \in \mathbb{R}^2 : g(x) \stackrel{\text{def}}{=} 5x_1^2 + 4x_1x_2 + x_2^2 - 10 = 0 \right\}, \]

将目标函数选为原点到 \( x \) 的距离的平方，

\[ f(x) = \|x\|^2, \]

其中 \( x \) 受方程约束

\[ g(x) = Ax \cdot x - 10 = 0 \text{ where } A = \begin{bmatrix} 5 & 2 \\ 2 & 1 \end{bmatrix} \]

使其位于椭圆上。

存在性：函数 \( f \) 是连续的。\( U \) 是有界的，因此是紧致的。确实，

\[ 10 = 5x_1^2 + 4x_1x_2 + x_2^2 = (x_2 + 2x_1)^2 + x_1^2 \Rightarrow |x_1| \le \sqrt{10} \text{ and } |x_2| \le 3\sqrt{10}. \]

### \( g \) 的正则点：

\[ \nabla g(x) = 2Ax \]

若 \( 2Ax \neq 0 \)，则 \( x \) 是正则点。

特别地，任意一点 \( x \in U \) 满足 \( 2Ax \cdot x = 20 \) 且 \( Ax \neq 0 \)。因此，约束 \( g \) 的所有点都是正则点。

拉格朗日乘数定理：

\[ \nabla f(x) + \lambda \nabla g(x) = 0 \Rightarrow 2x + 2\lambda Ax = 0 \Rightarrow [I + \lambda A]x = 0 \\ Ax \cdot x - 10 = 0. \]

则

\[ f(x) = \|x\|^2 = -\lambda Ax \cdot x - 10\lambda \]

其中

\[ [I + \lambda A]x = 0, Ax \cdot x = 10. \tag{2.23} \]

由于 \(A\) 可逆，解 \(x=0\) 不属于 \(U\)。因此我们寻找 \(x \neq 0\) 使得 \([I + \lambda A]x = 0\) 的点。这只有在以下情况时才可能：

\[ \det(I + \lambda A) = 0 \]

\[ \begin{vmatrix} 1+5\lambda & 2\lambda \\ 2\lambda & 1+\lambda \end{vmatrix} = (1+5\lambda)(1+\lambda) - 4\lambda^2 = 0 \Rightarrow \lambda = -3 \pm 2\sqrt{2}. \]

由于函数 \(f\) 连续且 \(U\) 紧致，全局极小值和全局极大值存在：

最大值 \(\lambda = -3 - 2\sqrt{2}, f(x) = 10(3+2\sqrt{2}) \simeq 58.28, \text{distance} \simeq 7.63\)
最小值 \(\lambda = -3 + 2\sqrt{2}, f(x) = 10(3-2\sqrt{2}) \simeq 1.72, \text{distance} \simeq 1.31.\)

为计算对应的点 \(x_1\) 和 \(x_2\)，使用恒等式 (2.23)，

\[ 2\lambda x_1 + (1+\lambda)x_2 = 0, \]

并代入

\[ x_1 = -\frac{(1+\lambda)}{2\lambda}x_2 \]

到约束函数中。问题归约为求方程的解 \(x_2\)：

\[ \left[5\left(\frac{1+\lambda}{2\lambda}\right)^2 - 4\left(\frac{1+\lambda}{2\lambda}\right) + 1\right]x_2^2 = 10 \Rightarrow \frac{\lambda^2 + 2\lambda + 5}{4\lambda^2}x_2^2 = 10. \]

因此，在每种情况下，我们都有关于原点对称的两个解，这对于椭圆来说是可以预料到的。

## 例 2.5.

求圆 \(C\) 与直线 \(L\) 之间的最小距离：

\[ C \stackrel{\text{def}}{=} \{(x_1, y_1) \in \mathbb{R}^2 : x_1^2 + y_1^2 = 1\}. \quad L \stackrel{\text{def}}{=} \{(x_2, y_2) \in \mathbb{R}^2 : x_2 + y_2 = 5\}. \]

将目标函数选为距离的平方

\[ f(x_1, y_1, x_2, y_2) \stackrel{\text{def}}{=} (x_1 - x_2)^2 + (y_1 - y_2)^2 \]

在点 \((x_1, y_1) \in C\) 和 \((x_2, y_2) \in L\) 之间。

是否存在极小点？约束集

\[ U \stackrel{\text{def}}{=} \{(x_1, y_1, x_2, y_2) \in \mathbb{R}^4 : (x_1, y_1) \in C \text{ and } (x_2, y_2) \in L\} \]





不是紧集。然而，可以证明函数 \( f \) 在 \( U \) 中具有有限下截。确实，选择点

```
\(\bar{x} = (\bar{x}_1, \bar{x}_2, \bar{x}_3, \bar{x}_4) = (1, 0, 0, 5) \in U \Rightarrow f(\bar{x}) = (1-0)^2 + (0-5)^2 = 26.\)
```

由构造可知，这个下截

```
\( U_{26} = \{x \in U : f(x) \le 26\} \ni (1, 0, 0, 5) \)
```

非空。按定义，

```
\( x_1^2 + y_1^2 = 1. \)
```

而且，

```
\( (x_2^2 + y_2^2)^{1/2} \le [(x_2 - x_1)^2 + (y_2 - y_1)^2]^{1/2} + (x_1^2 + y_1^2)^{1/2} \le (26)^{1/2} + 1 \le 7 \Rightarrow x_1^2 + y_1^2 + x_2^2 + y_2^2 \le 1 + 49 = 50. \)
```

集合 \( U_{26} \) 非空（由构造可知）且有界。连续函数 \( f \) 具有紧下截。根据第2章定理5.3，我们得出 \( f \) 在 \( U \) 中具有全局最小化点。

约束函数为

```
\( g_1(x_1, y_1, x_2, y_2) = x_1^2 + y_1^2 - 1 = 0 \quad g_2(x_1, y_1, x_2, y_2) = x_2 + y_2 - 5 = 0 \)
```

### 正则点：

```
\( x \mapsto Dg(x) = Dg(x_1, y_1, x_2, y_2) = \begin{bmatrix} 2x_1 & 2y_1 & 0 & 0 \\ 0 & 0 & 1 & 1 \end{bmatrix} : \mathbb{R}^4 \to \mathbb{R}^2 \)
```

当 \( (x_1, y_1) \neq (0, 0) \) 时，\( Dg \) 是满射。由于 \( (0, 0, x_2, y_2) \) 不在第一个约束中，\( U \) 的所有点都是正则点：

### \( f \) 的梯度：

```
\( \nabla f(x) = \nabla f(x_1, y_1, x_2, y_2) = \begin{bmatrix} 2(x_1 - x_2) \\ 2(y_1 - y_2) \\ -2(x_1 - x_2) \\ -2(y_1 - y_2) \end{bmatrix} . \)
```

### 计算：

```
\(\nabla f + \lambda_1 \nabla g_1 + \lambda_2 \nabla g_2 = 0 \quad 2(x_1 - x_2) + \lambda_1 2x_1 = 0 \quad (2.24) \quad 2(y_1 - y_2) + \lambda_1 2y_1 = 0 \quad (2.25) \quad -2(x_1 - x_2) + \lambda_2 = 0 \quad (2.26) \quad -2(y_1 - y_2) + \lambda_2 = 0 \quad (2.27)\)
```

以及约束

```
\( x_1^2 + y_1^2 - 1 = 0 \quad (2.28) \quad x_2 + y_2 - 5 = 0. \quad (2.29) \)
```

如果 \(\lambda_1 = 0\)，由(2.24)和(2.26)再由(2.25)和(2.27)可得

\(\begin{aligned} 0 &= 2(x_1 - x_2) = \lambda_2 = 2(y_1 - y_2) \Rightarrow x_1 = x_2 \text{ 且 } y_1 = y_2 = 5 - x_2 = 5 - x_1 \\ &\left| \begin{aligned} 1 &= x_1^2 + y_1^2 = x_1^2 + (5-x_1)^2 = x_1^2 + x_1^2 - 10x_1 + 25 \\ \Rightarrow 1 &= 2\left[x_1^2 - 5x_1 + \frac{25}{2}\right] = 2\left[\left(x_1 - \frac{5}{2}\right)^2 - \frac{25}{4} + \frac{25}{2}\right] \\ \Rightarrow 1 &= 2\left[\left(x_1 - \frac{5}{2}\right)^2 + \frac{25}{4}\right] \ge \frac{25}{2} \end{aligned} \right. \end{aligned}\)

最后得到矛盾。由于 \(\lambda_1 \neq 0\)，将(2.24)与(2.26)相加，(2.25)与(2.27)相加，现在得到

\(\begin{cases} 2\lambda_1 x_1 + \lambda_2 = 0 \\ 2\lambda_1 y_1 + \lambda_2 = 0 \end{cases} \Rightarrow y_1 = x_1.\)

由(2.24)和(2.25)，

\((1 + \lambda_1)x_1 = x_2 \text{ 且 } (1 + \lambda_1)y_1 = y_2 \Rightarrow y_2 = x_2. \quad (2.30)\)

因此，

\(x_1 = y_1 \Rightarrow x_1 = y_1 = \pm \frac{\sqrt{2}}{2} \text{ 由 (2.28)}\)
\(x_2 = y_2 \Rightarrow x_2 = y_2 = \frac{5}{2} \text{ 由 (2.29)}\)

并且有两种情况：要么

\(x_1 = y_1 = \frac{\sqrt{2}}{2}, \quad x_2 = y_2 = \frac{5}{2}, \quad f = 2\left(\frac{5 - \sqrt{2}}{2}\right)^2 \Rightarrow \text{距离} = \frac{5\sqrt{2} - 2}{2}\)

或

\(x_1 = y_1 = -\frac{\sqrt{2}}{2}, \quad x_2 = y_2 = \frac{5}{2}, \quad f = 2\left(\frac{5 + \sqrt{2}}{2}\right)^2 \Rightarrow \text{距离} = \frac{5\sqrt{2} + 2}{2}.\)

拉格朗日乘数定理给出两个局部极小值候选点。由于我们知道存在全局最小化点，它由以下点实现

\(x_1 = y_1 = \frac{\sqrt{2}}{2}, \quad x_2 = y_2 = \frac{5}{2} \text{ 且 } f = 2\left(\frac{5 - \sqrt{2}}{2}\right)^2 \Rightarrow \text{距离} = \frac{5\sqrt{2} - 2}{2}.\)

另一个解既不是局部极小值也不是局部极大值。

### 示例 2.6。

考虑 \(n \ge 1\) 座能源工厂。工厂 \(i\) 以产出功率 \(p_i\)（单位：瓦特）为函数，以成本 \(c_i(p_i)\) 生产 \(p_i\) 瓦特。成本 \(c_i = c_i(p_i)\) 是产量 \(p_i\) 的函数（见图5.2）。设 \(P\) 为总需求（单位：瓦特）。在实践中，曲线 \(c_i\) 是单调递增的。我们寻求一个产量分配 \((p_1, ..., p_n)\)，以精好满足全球需求 \(P\)，即，

```
$g(p) \stackrel{\text{def}}{=} P - \sum_{i=1}^n p_i = 0$
```

![](img/5414775b3c1dab235750c9da1042cf00_266_0.png)

图5.2. 产出功率 \(p_i\) 的函数形式的生产成本 \(c_i(p_i)\)。

同时最小化总生产成本

```
$f(p_1, ..., p_n) \stackrel{\text{def}}{=} \sum_{i=1}^n c_i(p_i).$
```

与此问题相关的拉格朗日函数为

```
$L(p, \lambda) = \lambda_0 \sum_{i=1}^n c_i(p_i) + \lambda_1 \left( P - \sum_{i=1}^n p_i \right).$
```

不难看出，约束集 \(U\) 的所有点都是 \(g\) 的正则点，因为

```
$\nabla g(p) = \begin{bmatrix} -1 \\ \vdots \\ -1 \end{bmatrix} \neq 0 \quad \text{for } p \in U.$
```

因此我们可以取 \(\lambda_0 = 1\)：

```
$\frac{\partial L}{\partial p_i} = \frac{dc_i}{dp_i}(p_i) - \lambda_1 = 0 \Rightarrow \lambda_1 = \frac{dc_i}{dp_i}(p_i), \quad 1 \le i \le n.$
```

最小化成本的必要条件是

```
$\lambda_1 = \frac{dc_1}{dp_1}(p_1) = \frac{dc_2}{dp_2}(p_2) = \cdots = \frac{dc_n}{dp_n}(p_n).$
```

在实践中，曲线 \(c_i(p_i)\) 和 \(dc_i/dp_i\) 是已知的。因此我们将 \(n\) 条曲线 \(dc_i/dp_i\) 画在同一张图上（见图5.3）。给定一个水平 \(\lambda_1\)，计算每个 \(i\) 的 \(p_i\)。然后调整 \(\lambda_1\) 的值（水平），使得和 \(\sum_{i=1}^n p_i\) 等于 \(P\)。

![](img/5414775b3c1dab235750c9da1042cf00_267_0.png)

图5.3. 以 \(\lambda_1\) 为函数确定产出功率 \( p_i \)。

### 3 不等式约束：Karush–Kuhn–Tucker 定理

现在考虑由不等式约束指定的 \( U \)：

\( U \triangleq \{ x \in \mathbb{R}^n : g_j(x) \le 0, \quad 1 \le j \le m \} . \) (3.1)

对于 \( x \in U \)，令

\( I(x) \triangleq \{ j : 1 \le j \le m \text{ 且 } g_j(x) = 0 \} \) (3.2)

为活跃约束（\( g_j(x) = 0 \)）的索引集合。其他索引对应非活跃约束（\( g_j(x) < 0 \)）。

与等式约束类似，如果 \( f \) 在点 \( x_0 \) 处是Fréchet可微的，且 \( x_0 \) 在 \( U \) 上实现 \( f \) 的局部最小值，根据第4章定理6.3(iii)，对偶必要最优性条件等价于

\( \nabla f(x_0) = T_U(x_0)^* . \) (3.3)

因此，我们首先刻画 \( T_U(x_0) \)。

**引理 3.1.** 给定函数 \( g_j : \mathbb{R}^n \to \mathbb{R}, 1 \le j \le m \)，考虑由(3.1)给出的约束集 \( U \) 以及 \( x_0 \in U \)。假设函数 \( g_j \) 在 \( x_0 \) 处是Fréchet可微的，并引入锥

\( C \triangleq \{ h \in \mathbb{R}^n : \forall j \in I(x_0), \nabla g_j(x_0) \cdot h < 0 \} , \) (3.4)

其中 \( I(x_0) \) 是 \( x_0 \) 处活跃约束的索引集合(3.2)。

- (i) 那么
  \( C \subset T_U(x_0) \subset \{ h \in \mathbb{R}^n : \forall j \in I(x_0), \nabla g_j(x_0) \cdot h \le 0 \} . \) (3.5)

- (ii) 如果 \( C \neq \varnothing \) 或 \( I(x_0) = \varnothing \)，那么
  \( \overline{C} = T_U(x_0) = \{ h \in \mathbb{R}^n : \forall j \in I(x_0), \nabla g_j(x_0) \cdot h \le 0 \} . \) (3.6)

(iii) 如果 \( C = \varnothing \) 且 \( I(x_0) \neq \varnothing \)，则存在 \(\{\lambda_j\}_{j \in I(x_0)}, \lambda_j \ge 0\)，不全为零，使得

\(\sum_{j \in I(x_0)} \lambda_j \nabla g_j(x_0) = 0.\) (3.7)

**注释 3.1.**

从引理 3.1第(i)部分的证明可以清楚地看出

\(\{ h \in \mathbb{R}^n : \forall j \in I(x_0), d_H g_j(x_0; h) < 0 \} \subset T_U(x_0)\)
\(T_U(x_0) \subset [ \{ h \in \mathbb{R}^n : \forall j \in I(x_0), d_H g_j(x_0; h) \le 0 \} ]\)

在较弱的假设下，即 \( g_j \) 仅在 \( x_0 \) 处Hadamard半可微。然而，这似乎不足以证明第(ii)和(iii)部分。

**证明.** 我们首先证明 \( T_U(x_0) = T_V(x_0) \)，其中

\( V \stackrel{\text{def}}{=} \{ x \in \mathbb{R}^n : \forall j \in I(x_0), g_j(x) \le g_j(x_0) \}\)

并用 \( T_V(x_0) \) 代替 \( T_U(x_0) \) 来证明该引理。确实，由于对所有 \( j \in I(x_0) \) 有 \( g_j(x_0) = 0 \)，故 \( U \subset V \) 且 \( T_U(x_0) \subset T_V(x_0) \)。在另一方向上，对于所有 \( j \notin I(x_0) \)，有 \( g_j(x_0) < 0 \)。由于 \( g_j \) 在 \( x_0 \) 处是Fréchet可微的，它们在 \( x_0 \) 处连续。因此，存在 \( r > 0 \) 使得

\( B_r(x_0) \subset \{ x \in \mathbb{R}^n : g_j(x) < 0, 1 \le j \le m, j \notin I(x_0) \} .\)

按定义，对于所有 \( h \in T_V(x_0) \)，

\(\exists \{t_n > 0\}, t_n \searrow 0, \exists \{x_n\} \subset V, \lim_{n \to \infty} \frac{x_n - x_0}{t_n} = h.\)

由于 \( x_n \to x_0 \)，存在 \( N \) 使得对于所有 \( n > N \)，\( x_n \in B_r(x_0) \)，因此 \( x_n \in B_r(x_0) \cap V \)。对于 \( n > N \)，我们有

\(\begin{cases} g_j(x_n) \le g_j(x_0) = 0, & \text{对于 } j \in I(x_0), \\ g_j(x_n) < 0, & \text{对于 } j \notin I(x_0), \end{cases}\)

这意味着 \( x_n \in U \)，\( h \in T_U(x_0) \)，且 \( T_V(x_0) \subset T_U(x_0) \)。因此我们可以在证明中用 \( V \) 代替 \( U \)。

(i) 当 \( I(x_0) = \varnothing \) 时，\( V = \mathbb{R}^n \)，\( T_V(x_0) = \mathbb{R}^n \)，而且(3.5)的右边是 \( \mathbb{R}^n \)。对于 \( I(x_0) \neq \varnothing \)，设 \( h \in T_V(x_0) \)。那么，根据 \( T_V(x_0) \) 的定义，

\(\exists \{t_n > 0\}, t_n \searrow 0, \exists \{x_n\} \subset V, \lim_{n \to \infty} \frac{x_n - x_0}{t_n} = h.\)

根据 \( V \) 的定义，对于所有 \( j \in I(x_0) \)，\( g_j(x_n) - g_j(x_0) \le 0 \) 且

\(\nabla g_j(x_0) \cdot h = \frac{g_j(x_n) - g_j(x_0)}{t_n} - \left[ \frac{g_j(x_n) - g_j(x_0)}{t_n} - \nabla g_j(x_0) \cdot h \right]\)
\(\le - \left[ \frac{g_j \left( x_0 + t_n \frac{x_n - x_0}{t_n} \right) - g_j(x_0)}{t_n} - \nabla g_j(x_0) \cdot h \right] .\)





由于 \( g_j \) 在 \( x_0 \) 处是 Fréchet (Hadamard) 可微的，且 \( (x_n - x_0)/t_n \to h \)，右边趋于零，且 \(\forall j \in I(x_0), \nabla g_j(x_0) \cdot h \le 0.\)

因此，关系 (3.5) 的第二部分已得到验证。

还剩下要证明 \( C \subset T_V(x_0) \)。若 \( C = \varnothing \)，则无需证明。否则，对所有 \( h \in C \)，对所有 \( j \in I(x_0) \) 均有 \( \nabla g_j(x_0) \cdot h < 0 \)，且 \(\alpha \stackrel{\text{def}}{=} \sup_{j \in I(x_0)} \nabla g_j(x_0) \cdot h < 0.\)

与 \( h \) 关联的轨迹为 \( x(t) = x_0 + th \)。由于每个 \( g_j \) 在 \( x_0 \) 处均为 Fréchet (Hadamard) 可微，故存在 \( \delta > 0 \)，使得对所有 \( 0 < t < \delta \)，\(\forall j \in I(x_0), \left| \frac{g_j(x_0 + th) - g_j(x_0)}{t} - \nabla g_j(x_0) \cdot h \right| < -\frac{\alpha}{2}.\)

因此，对 \( 0 < t < \delta \)，\( g_j(x(t)) - g_j(x_0) = t \nabla g_j(x_0) \cdot h + t \left[ \frac{g_j(x(t)) - g_j(x_0)}{t} - \nabla g_j(x_0) \cdot h \right] < t \alpha - t \frac{\alpha}{2} = t \frac{\alpha}{2} < 0 \Rightarrow \forall 0 < t < \delta, x(t) \in V \text{ 且 } \frac{x(t) - x_0}{t} = h \Rightarrow h \in T_V(x_0)\)

且 \( C \subset T_V(x_0) \).

(ii) 若 \( I(x_0) = \varnothing \)，我们在 (i) 中已看到 \( T_V(x_0) = \mathbb{R}^n \)。此外，按定义，\( C = \mathbb{R}^n \)。因此，恒等式 (3.6) 得到验证。对 \( I(x_0) \neq \varnothing \) 及每个 \( j \in I(x_0) \)，定义 \( C_j \stackrel{\text{def}}{=} \{ h \in \mathbb{R}^n : \nabla g_j(x_0) \cdot h < 0 \}.\)

由于按假设 \( C \neq \varnothing \)，存在 \( h^* \in \mathbb{R}^n \)，使得对所有 \( j \in I(x_0) \)，\( h^* \in C_j \Rightarrow \nabla g_j(x_0) \cdot h^* < 0 \) 且 \( \nabla g_j(x_0) \neq 0.\)

因此，\( C_j \neq \varnothing \)，因为 \( -\nabla g_j(x_0) \in C_j \)，且 \(\overline{C_j} = \{ h \in \mathbb{R}^n : \nabla g_j(x_0) \cdot h \le 0 \}.\)

我们现在证明 \(\bigcap_{j \in I(x_0)} \overline{C_j} \subset \bigcap_{j \in I(x_0)} C_j = \overline{C}.\) (3.8)

由此，我们将能从 (i) 部分的 (3.5) 以及 \( T_V(x_0) \) 是闭集这一事实得出结论：\( C = \bigcap_{j \in I(x_0)} C_j \subset T_V(x_0) \subset \bigcap_{j \in I(x_0)} \overline{C_j} \Rightarrow \bigcap_{j \in I(x_0)} \overline{C_j} \subset \overline{C} \subset T_V(x_0) \subset \bigcap_{j \in I(x_0)} \overline{C_j},\)

从而恒等式 (3.6)。

确实，对所有 \( h \in \bigcap_{j \in I(x_0)} \overline{C_j} \)，我们有

\( h \in \bigcap_{j \in I(x_0)} \overline{C_j} \Rightarrow \forall j \in I(x_0), \nabla g_j(x_0) \cdot h \le 0. \)

与 h 关联的序列为

\( h_n = h + \frac{1}{n} h^* \to h, \quad n \ge 1. \)

很容易验证，对每个 \( n \ge 1 \) 和每个 \( j \in I(x_0) \)，

\(\begin{aligned} \nabla g_j(x_0) \cdot h_n &= \nabla g_j(x_0) \cdot h + \frac{1}{n} \nabla g_j(x_0) \cdot h^* < \nabla g_j(x_0) \cdot h \le 0 \\ \Rightarrow \nabla g_j(x_0) \cdot h_n < 0 \Rightarrow h_n \in C_j \\ \Rightarrow h_n \in \bigcap_{j \in I(x_0)} C_j \Rightarrow h_n \to h \in \overline{\bigcap_{j \in I(x_0)} C_j}. \end{aligned}\)

这完成了 (ii) 部分的证明。

(iii) 若存在索引 \( j \in I(x_0) \) 使得 \( \nabla g_j(x_0) = 0 \)，则取 \( \lambda_j = 1 \) 和 \( \lambda_{j'} = 0 \) (\( j' \neq j \))，结果即成立。还剩下要处理的情况是：对所有 \( j \in I(x_0) \)，\( \nabla g_j(x_0) \neq 0 \)。在 (ii) 部分的证明中，我们已看到，在这种情况下，对所有 \( j \in I(x_0) \)，\( C_j \neq \varnothing \)。将集合 \( C_j \)，\( j \in I(x_0) \)，按索引从 1 到 \( r \) 的递增顺序重新标记。若 \( \bigcap_{j=1}^r C_j = \varnothing \)，则转至 \( \bigcap_{j=2}^r C_j \)。若该交集为空，则转至 \( \bigcap_{j=3}^r C_j \)。令 s 为第一个使得

\( \bigcap_{j=s}^r C_j = \varnothing \text{ 且 } K \stackrel{\text{def}}{=} \bigcap_{j=s+1}^r C_j \neq \varnothing \Rightarrow K \cap C_s = \varnothing. \)

的索引。

该索引 s 存在，因为 \( C_j \neq \varnothing \)，\( 1 \le j \le r \)，且对 \( j = r \)，

\( \bigcap_{j=r}^r C_j = C_r \neq \varnothing. \)

因此 \( K \in \mathbb{R}^n \backslash C_s \)，或者更明确地，

\(\{ h \in \mathbb{R}^n : \nabla g_j(x_0) \cdot h < 0, s+1 \le j \le r \} \subset \{ h \in \mathbb{R}^n : \nabla g_s(x_0) \cdot h \ge 0 \}.\) (3.9)

由于

\( K = \bigcap_{j=s+1}^r C_j \neq \varnothing, \)

我们从 (ii) 部分的证明中知道

\( \overline{K} = \{ h \in \mathbb{R}^n : \nabla g_j(x_0) \cdot h \le 0, s+1 \le j \le r \} \)

且由定理 5.4(ii) 可知 \( \overline{K}^* = K^* \)。然后，对 (3.9) 两边取对偶，得到

\(\{ h \in \mathbb{R}^n : \nabla g_s(x_0) \cdot h \ge 0 \}^* \subset K^* = \overline{K}^*\)

或

\(\{h \in \mathbb{R}^n : \nabla g_s(x_0) \cdot h \ge 0\}^* \subset \{h \in \mathbb{R}^n : -\nabla g_j(x_0) \cdot h \ge 0, s+1 \le j \le r\}^*.\)

但我们已在第 4 章的定理 5.6(ii) 和 7.2(ii) 中刻画了那些对偶锥。因此，

\(\{\lambda_s \nabla g_s(x_0) : \forall \lambda_s \ge 0\} \subset \left\{ \sum_{j=s+1}^r \lambda_j (-\nabla g_j(x_0)) : \forall \lambda_j \ge 0, s+1 \le j \le r \right\}.\)

因此，对 \( \lambda_r = 1 \)，存在 \( \lambda_{s+1} \ge 0, \dots, \lambda_r \ge 0 \)，使得

\( \nabla g_s(x_0) = \sum_{j=s+1}^r \lambda_j (-\nabla g_j(x_0)). \)

通过对所有 \( j \notin I(x_0) \) 取 \( \lambda_j = 0 \)，我们最终得到 (3.7)，其中 \( \lambda_s = 1 \)。这完成了 (iii) 部分的证明。

一般来说，当 \( C = \varnothing \) 时，引理 3.1(i) 中 (3.5) 的三个集合各不相同，如下一个示例所示。

## 示例 3.1.

考虑以下约束函数 \( g_1, g_2 : \mathbb{R}^2 \to \mathbb{R} \) 和集合 \( U \): 

\( g_1(x) \stackrel{\text{def}}{=} -x_1, \quad g_2(x) \stackrel{\text{def}}{=} -x_2, \quad g_3(x) = -(1-x_1)^3 + x_2 \)  
\( U \stackrel{\text{def}}{=} \left\{ x = (x_1, x_2) \in \mathbb{R}^2 : \begin{matrix} -x_1 \le 0, -x_2 \le 0, \\ -(1-x_1)^3 + x_2 \le 0 \end{matrix} \right\}.\)

观察到 \( x_2 \ge 0 \) 蕴含 \( (1-x_1)^3 \ge x_2 \ge 0 \) 且 \( 1-x_1 \ge 0 \)。因此得到 \( 0 \le x_1 \le 1 \) 和 \( 0 \le x_2 \le 1 \)。在点 \( x_0 = (1, 0) \) 处，我们有 \( I(1,0) = \{2, 3\} \) 且

\( \nabla g_1(1,0) = (-1, 0), \quad \nabla g_2(1,0) = (0, -1), \quad \nabla g_3(1,0) = (0, 1). \)

那么，\( C = C_2 \cap C_3 \) 且

\( C_2 \cap C_3 = \{h \in \mathbb{R}^2 : \nabla g_2(1,0) \cdot h < 0 \text{ 且 } \nabla g_3(1,0) \cdot h < 0\} = \varnothing \)  
\( \overline{C_2} \cap \overline{C_3} = \{h \in \mathbb{R}^2 : \nabla g_2(1,0) \cdot h \le 0 \text{ 且 } \nabla g_3(1,0) \cdot h \le 0\} \)  
\( = \{(h_1, 0) : h_1 \in \mathbb{R}\}.\) (3.10)

确实，(3.10) 右边的两个半微分给出

\( \nabla g_2(1,0) \cdot h = \begin{bmatrix} 0 \\ -1 \end{bmatrix} \cdot \begin{bmatrix} h_1 \\ h_2 \end{bmatrix} = -h_2, \quad \nabla g_3(1,0) \cdot h = \begin{bmatrix} 0 \\ 1 \end{bmatrix} \cdot \begin{bmatrix} h_1 \\ h_2 \end{bmatrix} = h_2. \)

这得出 \( C_2 \cap C_3 = \varnothing \) 且对 \( \overline{C_2} \cap \overline{C_3} \) 有 \( h_2 = 0 \)。还可以证明

\( T_U(1,0) = \{(h_1, 0) : h_1 \le 0\}.\) (3.11)

![](img/5414775b3c1dab235750c9da1042cf00_272_0.png)

图 5.4. 示例 3.1 中的区域 U。

确实，我们知道 \( T_U(1,0) \) 的元素形式为 \( (h_1, 0) \)，其中 \( h_1 \in \mathbb{R} \)。我们首先证明若 \( h_1 \le 0 \)，则 \( (h_1, 0) \in T_U(1,0) \)，其次证明若 \( h_1 > 0 \)，则 \( (h_1, 0) \notin T_U(1,0) \)。对 \( h_1 = 0 \)，\( (0,0) \in T_U(1,0) \)。对 \( h_1 < 0 \)，取 \( t_0 = -1/h_1 \)，并对 \( 0 < t < t_0 \) 定义 \( x(t) = (1,0) + t(h_1, 0) \)。按构造，\( 0 = 1 + t_0 h_1 < 1 + t h_1 < 1 \)，故 \( x(t) \in U \)。因此，

\( \frac{x(t) - (1,0)}{t} = (h_1, 0) \Rightarrow (h_1, 0) \in T_U(1,0). \)

最后，通过反证法，若 \( h_1 > 0 \) 且 \( (h_1, 0) \in T_U(1,0) \)，则

\( \exists \{t_n > 0\}, t_n \searrow 0, \exists \{x_n\} \subset U, \lim_{n \to \infty} \frac{x_n - (1,0)}{t_n} = (h_1, 0). \)

因此，存在 \( N \)，使得对所有 \( n > N \),

\( \left\| \frac{x_n - (1,0)}{t_n} - (h_1, 0) \right\| < \frac{h_1}{2}. \)

特别是，对所有 \( n > N \),

\( \left| \frac{(x_n)_1 - 1}{t_n} - h_1 \right| < \frac{h_1}{2} \Rightarrow -\frac{h_1}{2} < \frac{(x_n)_1 - 1}{t_n} - h_1 \Rightarrow \frac{h_1}{2} < \frac{(x_n)_1 - 1}{t_n} \le 0, \)

因为 \( (x_n)_1 \le 1 \)。这产生了矛盾并证明了 (3.11)。这个简单的例子表明，一般来说，(3.5) 中出现的三个集合均不相同。

我们稍后将看到，只有当引理 3.1 的性质 (3.5) 得到验证时，Karush-Kuhn-Tucker 定理才能给出关于局部极小值的信息。我们现在引入一些术语。





## 定义 3.1.

给定函数 $g_j : \mathbb{R}^n \to \mathbb{R}, 1 \le j \le m$，令 $U$ 由 (3.1) 定义。假设函数 $g_j$ 在点 $x_0 \in U$ 处 Fréchet 可微。我们说在 $x_0$ 处存在约束资格，如果

$$
T_U(x_0) = \left\{ h \in \mathbb{R}^n : \forall i \in I(x_0), \nabla g_i(x_0) \cdot h \le 0 \right\}, \tag{3.12}
$$

其中 $I(x_0)$ 是 $x_0$ 处活跃约束索引的集合 (3.2)。

如我们在引理 3.1 中所见，条件 $C \neq \emptyset$ 蕴含约束的资格。在 $C = \emptyset$ 的情况下，问题仍然悬而未决。

## 定理 3.1 (Karush-Kuhn-Tucker).

令 $f : \mathbb{R}^n \to \mathbb{R}$ 为目标函数，

$$
U \stackrel{\text{def}}{=} \{ x \in \mathbb{R}^n : g_j(x) \le 0, \ 1 \le j \le m \} \tag{3.13}
$$

由函数 $g_j : \mathbb{R}^n \to \mathbb{R}, 1 \le j \le m$ 指定的集合，以及

$$
I(x) \stackrel{\text{def}}{=} \{ j : 1 \le j \le m \text{ and } g_j(x) = 0 \} \tag{3.14)
$$

$x$ 处活跃约束索引的集合。假设

- (a) $f$ 在 $x_0 \in U$ 处相对于 $U$ 具有局部最小值，
- (b) $f$ 在 $x_0$ 处 Fréchet 可微，
- (c) 函数 $g_j : \mathbb{R}^n \to \mathbb{R}, 1 \le j \le m$，在 $x_0$ 处 Fréchet 可微。

那么，以下条件成立。

- (i) 如果在 $x_0$ 处存在约束资格（参见定义 3.1），则存在 \((\lambda_1, \dots, \lambda_m) \in \mathbb{R}^m\) 使得

$$
\lambda_j \ge 0, \quad g_j(x_0) \le 0, \quad \lambda_j g_j(x_0) = 0, \quad 1 \le j \le m, \tag{3.15}
$$

$$
\nabla f(x_0) + \sum_{j=1}^m \lambda_j \nabla g_j(x_0) = 0. \tag{3.16)
$$

- (ii) 如果在 $x_0$ 处不存在约束资格，则存在实数 \((\lambda_1, \dots, \lambda_m) \in \mathbb{R}^m\)，不全为零，使得

$$
\lambda_j \ge 0, \quad g_j(x_0) \le 0, \quad \lambda_j g_j(x_0) = 0, \quad 1 \le j \le m, \tag{3.17)
$$

$$
\sum_{j=1}^m \lambda_j \nabla g_j(x_0) = 0. \tag{3.18)
$$

- (iii) 存在 \(\lambda_0, (\lambda_1, \dots, \lambda_m) \in \mathbb{R} \times \mathbb{R}^m\)，不全为零，使得

$$
\lambda_0 \ge 0, \quad \lambda_j \ge 0, \quad g_j(x_0) \le 0, \quad \lambda_j g_j(x_0) = 0, \quad 1 \le j \le m, \tag{3.19)
$$

$$
\lambda_0 \nabla f(x_0) + \sum_{j=1}^m \lambda_j \nabla g_j(x_0) = 0. \tag{3.20)
$$

- (iv) 通过引入拉格朗日函数

$$
L(x, \lambda) \stackrel{\text{def}}{=} f(x) + \sum_{j=1}^m \lambda_j g_j(x), \tag{3.21)
$$

存在 \((\lambda_0, (\lambda_1, \dots, \lambda_m)) \in \mathbb{R} \times \mathbb{R}^m$，不全为零，使得

$$
\lambda_0 \ge 0, \quad \lambda_j \ge 0, \quad \frac{\partial L}{\partial x_j}(x_0, \lambda) \le 0, \quad \lambda_j \frac{\partial L}{\partial x_j}(x_0, \lambda) = 0, \quad 1 \le j \le m, \tag{3.22)
$$

$$
\frac{\partial L}{\partial x_i}(x_0, \lambda) = 0, \quad 1 \le i \le n. \tag{3.23)
$$

证明. (i) 由于 $x_0 \in U$ 是 $f$ 在 $U$ 中的局部最小化点，

$$
\nabla f(x_0) \in T_U(x_0)^*.
$$

由于我们在 $x_0$ 处有约束资格，

$$
T_U(x_0) = \left\{ h \in \mathbb{R}^n : -\nabla g_j(x_0) \cdot h \ge 0, \forall j \in I(x_0) \right\}.
$$

根据第 4 章定理 7.2(ii)，$T_U(x_0)$ 的对偶为

$$
T_U(x_0)^* = \left\{ \sum_{j \in I(x_0)} -\lambda_j \nabla g_j(x_0) : \lambda_j \ge 0, \forall j \in I(x_0) \right\}.
$$

所以存在 $\{\lambda_j\}_{j \in I(x_0)}$，$\lambda_j \ge 0$，使得

$$
\nabla f(x_0) + \sum_{j \in I(x_0)} \lambda_j \nabla g_j(x_0) = 0.
$$

由于对所有 $j \in I(x_0)$ 有 $g_j(x_0) = 0$，故 $\lambda_j g_j(x_0) = 0$。对于 $j \notin I(x_0)$，取 $\lambda_j = 0$。因此，性质 (3.15) 和 (3.16) 成立。

(ii) 当约束不满足资格时，则由引理 3.1(ii)，$C = \varnothing$ 且 $I(x_0) \neq \varnothing$。由引理 3.1(iii)，存在 $\{\lambda_j\}_{j \in I(x_0)}$，$\lambda_j \ge 0$，不全为零，使得

$$
\sum_{j \in I(x_0)} \lambda_j \nabla g_j(x_0) = 0. \tag{3.24}
$$

由于对所有 $j \in I(x_0)$ 有 $g_j(x_0) = 0$，故 $\lambda_j g_j(x_0) = 0$。对于 $j \notin I(x_0)$，取 $\lambda_j = 0$。因此，性质 (3.17) 和 (3.18) 成立。

(iii) 如果我们有约束资格，则由部分 (i) 我们可以取 $\lambda_0 = 1$。如果我们没有约束资格，则由部分 (ii) 取 $\lambda_0 = 0$，但我们知道存在至少一个 $\lambda_j$，$1 \le j \le m$，使得 $\lambda_j > 0$。

(iv) 这是重写部分 (iii) 条件的另一种方式。

约束资格的假设 (3.12) 允许将 $\lambda_0 = 1$ 作为 $\nabla f(x_0)$ 的系数，从而减少乘数的搜索。然而，约束资格的失败并不妨碍选择 $\lambda_0 = 1$，如下一个例子所示。

## 示例 3.2.

考虑目标函数

$$
f(x_1, x_2) \stackrel{\text{def}}{=} (x_1 - 1)^2 + x_2^2
$$

以及由示例 3.1 的三个约束函数指定的集合 $U$：

$$
g_1(x) = -x_1, \quad g_2(x) = -x_2, \quad g_3(x) = -(x_1)^3 + x_2
$$

$$
U = \{(x_1, x_2) : g_1(x) \le 0, \ g_2(x) \le 0, \ g_3(x) \le 0\}.
$$

我们已经看到，在 $(1, 0) \in U$ 处不存在约束资格，因为

$$
T_U(1, 0) = \{(h_1, 0) : \forall h_1 \ge 0\}
$$

$$
\left\{ h \in \mathbb{R}^2 : \nabla g_2(1, 0) \cdot h \le 0 \text{ and } \nabla g_3(1, 0) \cdot h \le 0 \right\} = \{(h_1, 0) : \forall h_1 \in \mathbb{R}\}.
$$

通过选择 $\lambda_1 = 0$、$\lambda_2 = 1$ 和 $\lambda_3 = 1$，很容易验证

$$
\lambda_1 \nabla g_1(1, 0) + \lambda_2 \nabla g_2(1, 0) + \lambda_3 \nabla g_3(1, 0) = 0 \begin{bmatrix} -1 \\ 0 \end{bmatrix} + 1 \begin{bmatrix} 0 \\ -1 \end{bmatrix} + 1 \begin{bmatrix} 0 \\ 1 \end{bmatrix} = 0.
$$

然而，

$$
\nabla f(x_1, x_2) = 2(x_1 - 1, x_2) \Rightarrow \nabla f(1, 0) = (0, 0)
$$

并且我们可以选择 $\lambda_0 = 1$，这产生

$$
\nabla f(1, 0) + \lambda_1 \nabla g_1(1, 0) + \lambda_2 \nabla g_2(1, 0) + \lambda_3 \nabla g_3(1, 0) = 0.
$$

由于约束资格 (3.12) 允许选择 $\lambda_0 = 1$，因此寻找获得它的简单充分条件很有趣。下一个定理给出了三个这样的条件。第一个条件只不过是 $C \neq \emptyset$，另外两个条件蕴含 $C \neq \emptyset$。

## 定理 3.2.

给定函数 $g_j : \mathbb{R}^n \to \mathbb{R}, 1 \le j \le m$，令 $U$ 由 (3.1) 定义。假设函数 $g_j$ 在点 $x_0 \in U$ 处 Fréchet 可微。那么，引理 3.1 中的条件 $C \neq \emptyset$ 和约束资格的条件 (3.12) 成立，如果以下任一条件成立。

- (i) 存在 $h^* \in \mathbb{R}^n$ 使得 $\forall j, 1 \le j \le m, \nabla g_j(x_0) \cdot h^* < 0$。 (3.25)

- (ii) (Slater 条件) 函数 $g_j, 1 \le j \le m$ 是凸的，且 $\exists x^* \in \mathbb{R}^n$ 使得 $\forall j, 1 \le j \le m, g_j(x^*) < 0$。 (3.26)

- (iii) 点 $x_0$ 是 $g = (g_1, \dots, g_m)$ 的正则点。

证明. (i) 由于该性质对所有 $j, 1 \le j \le m$ 成立，它对所有 $I(x_0)$ 成立，并且由引理 3.1(ii)，$C \neq \varnothing$，其中 C 在 (3.4) 中定义。

(ii) 对所有 $j \in I(x)$，$g_j(x_0) = 0$。由 $g_j$ 的凸性，根据第 3 章定理 4.1，我们有

$$
g_j(x^*) \ge g_j(x_0) + \nabla g_j(x_0) \cdot (x^* - x_0) = \nabla g_j(x_0) \cdot (x^* - x_0)
$$

和

$$
\forall j \in I(x), \quad 0 > g_j(x^*) \ge \nabla g_j(x_0) \cdot (x^* - x_0), \quad \Rightarrow h \stackrel{\text{def}}{=} x^* - x_0 \in C.
$$

因此 $C \neq \varnothing$，且由引理 3.1(ii) 约束满足资格。

(iii) 由于 $x_0$ 是 $g$ 的正则点，$Dg(x_0) : \mathbb{R}^n \to \mathbb{R}^m$ 是满射。所以存在 $h \in \mathbb{R}^n$ 使得

$$
Dg(x_0)h = -\begin{bmatrix} 1 \\ \vdots \\ 1 \end{bmatrix} \Rightarrow \forall j, 1 \le j \le m, \quad \nabla g_j(x_0) \cdot h = -1 < 0 \Rightarrow C \neq \varnothing.
$$

结论由部分 (i) 得出。

## 示例 3.3.

求点 $(5,3) \in \mathbb{R}^2$ 到集合

$$
U \stackrel{\text{def}}{=} \{(x_1, x_2) \in \mathbb{R}^2 : x_2 \le 0, \quad x_1 + 1 \le 0 \text{ and } x_1 + x_2 \le -2 \}
$$

（参见图 5.5）的最小距离。目标函数是距离

$$
\sqrt{(x_1 - 5)^2 + (x_2 - 3)^2}
$$

![](img/5414775b3c1dab235750c9da1042cf00_276_0.png)

图 5.5. 示例 3.3 的约束集合 U。





具有与距离平方相同的极小点

$$f(x) = \frac{1}{2}[(x_1 - 5)^2 + (x_2 - 3)^2]$$

相对于 $U$。由于 $f$ 是连续的，在无穷处具有增长性质，且 $U$ 是闭集，因此存在全局最小值。令

$g_1(x) = x_2, \quad g_2(x) = x_1 + 1, \quad g_3(x) = x_1 + x_2 + 2$

其中

$U = \bigcap_{j=1}^3 \{x : g_j(x) \le 0\}.$

由于所有函数都是可微的，甚至是 $C^{(1)}$ 的，我们满足 Karush–Kuhn–Tucker 定理（定理 3.1）的应用条件：存在 $\lambda_j \ge 0, 0 \le j \le 3$，且不全为零，使得

$0 = \lambda_1 g_1(x) = \lambda_1 x_2, \qquad x_2 \le 0$
$0 = \lambda_2 g_2(x) = \lambda_2 (x_1 + 1), \qquad x_1 + 1 \le 0$
$0 = \lambda_3 g_3(x) = \lambda_3 (x_1 + x_2 + 2), \qquad x_1 + x_2 + 2 \le 0,$

且

$\lambda_0 \nabla f(x) + \sum_{j=1}^3 \lambda_j \nabla g_j(x) = 0.$

最后一个恒等式等价于

$\lambda_0(x_1 - 5) + \lambda_2 + \lambda_3 = 0$
$\lambda_0(x_2 - 3) + \lambda_1 + \lambda_3 = 0.$

我们先测试 $\lambda_0 = 0$ 的值。在这种情况下，我们将有

$0 \le \lambda_1 = \lambda_2 = -\lambda_3 \le 0 \Rightarrow \lambda_1 = \lambda_2 = \lambda_3 = 0$

这会导致矛盾。令 $\lambda_0 = 1$。

如果 $x_2 = 0$，则 $x_1 \le -2$，这意味着

$x_1 + 1 \le -1 \Rightarrow \lambda_2 = 0.$

剩下

$\lambda_1 \ge 0, \lambda_3(x_1 + 2) = 0, x_1 + 2 \le 0, x_1 - 5 + \lambda_3 = 0, -3 + \lambda_1 + \lambda_3 = 0.$

如果 $\lambda_3 = 0$，则 $x_1 = 5$ 且 $\lambda_1 = 3$。但条件 $x_1 \le -2$ 被违反。如果 $\lambda_3 > 0$，则 $x_1 = -2$ 且

$\lambda_3 = 7, \lambda_1 = 3 - \lambda_3 = 3 - 7 = -4 < 0$

这个解不可接受。因此，通过消元法，\(x_2 < 0\) 且 \(\lambda_1 = 0\)。我们得到

\(x_2 < 0, \lambda_2(x_1 + 1) = 0, x_1 + 1 \le 0, \lambda_3(x_1 + x_2 + 2) = 0,\)
\(x_1 + x_2 + 2 \le 0, x_1 - 5 + \lambda_2 + \lambda_3 = 0, x_2 - 3 + \lambda_3 = 0.\)

如果 \(\lambda_3 = 0\)，则 \(x_2 = 3\)，这与 \(x_2 < 0\) 以及 \(\lambda_3 = 0\) 的假设矛盾。因此，\(\lambda_3 > 0\) 且必然有

\(x_1 + x_2 + 2 = 0.\) (3.27)

如果 \(\lambda_2 = 0\)，则

\(x_1 - 5 + \lambda_3 = 0 \text{ 且 } x_2 - 3 + \lambda_3 = 0 \Rightarrow x_1 + x_2 - 8 + 2\lambda_3 = 0\)

将其与 (3.27) 结合，得到

\(-2 - 8 + 2\lambda_3 = 0 \Rightarrow \lambda_3 = 5\)

\(\Rightarrow x_2 = 3 - \lambda_3 = 3 - 5 = -2, x_1 = 5 - \lambda_3 = 0.\)

不幸的是，

\(x_1 + 1 = 1 > 0 \text{ 而 } x_1 + 1 \le 0.\)

所以 \(\lambda_2 > 0\) 且 \(x_1 = -1\)。然后，由于 \(\lambda_3 > 0\),

\(x_1 + x_2 + 2 = 0 \Rightarrow x_2 = -1.\)

可以检查 \(\lambda_3 = 4\) 且 \(\lambda_2 = 2 (\lambda_1 = 0)\) 并且

\(x_1 = -1, x_2 = -1.\)

因此约束 \(g_1(x) = x_2 \le 0\) 是非活跃的。

由于约束函数是线性或仿射的，且目标函数是二次且严格凸的，根据第 4 章定理 7.12(ii)，\(\lambda_0 = 1$ 时的必要条件也是充分条件。\(\square\)

### 示例 3.4.

求

\(f(x, y) = \frac{1}{2}[(x - 2)^2 + (y - 1)^2]\)

相对于集合

\(U = \{(x, y) \in \mathbb{R}^2 : x^2 \le y \le x \}\)

的最小值（参见图 5.6）。

定义约束函数

\(g_1(x, y) = x^2 - y \text{ 且 } g_2(x, y) = y - x.\)

集合 U 是有界的。确实，对于 \((x, y) \in U\),

\(0 \le x^2 \le y \le x \Rightarrow x^2 \le x \Rightarrow 0 \le x(1 - x)\)

\(0 \le x(1 - x) \Rightarrow 0 \le x \le 1 \Rightarrow 0 \le x^2 \le y \le x \le 1 \Rightarrow 0 \le y \le 1\)

![](img/5414775b3c1dab235750c9da1042cf00_279_0.png)

图 5.6. 示例 3.4 的约束集 U。

并且 U 是有界的。它也是闭集（因此是紧集），因为它由涉及连续函数 $g_1$ 和 $g_2$ 的两个不等式指定。由于 $f$ 是连续的且 $U$ 是紧集，因此在 $U$ 中存在全局极小点。由于所有函数在 $\mathbb{R}^2$ 上都是 $C^{(1)}$ 的，我们可以应用 Karush–Kuhn–Tucker 定理（定理 3.1）：

$$
\begin{aligned}
&\exists \lambda_0 \ge 0, \lambda_1 \ge 0, \lambda_2 \ge 0, \lambda_0 + \lambda_1 + \lambda_2 > 0 \text{ 使得 } \\
&\lambda_1(x^2 - y) = 0, \lambda_1 \ge 0, x^2 - y \le 0 \\
&\lambda_2(y - x) = 0, \lambda_2 \ge 0, y - x \le 0 \\
&\lambda_0(x - 2) + 2\lambda_1 x - \lambda_2 = 0 \\
&\lambda_0(y - 1) - \lambda_1 + \lambda_2 = 0.
\end{aligned}
$$

如果 $\lambda_0 = 0$，前两个方程给出 $\lambda_1 = \lambda_2 = 0$（因为 $\lambda_1 + \lambda_2 > 0$）和 $x = 1/2$。而且，由于 $\lambda_1 > 0$ 且 $\lambda_2 > 0$，我们得到

$$
x^2 = y \text{ 且 } y = x \Rightarrow \frac{1}{4} = \frac{1}{2},
$$

这是一个矛盾。因此，我们可以取 $\lambda_0 = 1$。

如果 $\lambda_2 = 0$，则从最后两个方程得到

$$
x = \frac{2}{1 + 2\lambda_1} \text{ 且 } y = 1 + \lambda_1.
$$

但是

$$
x^2 \le y \text{ 且 } y \le x \Rightarrow x^2 \le x \Rightarrow 0 \le x \le 1
$$

和

$$
x^2 \le y \le x \Rightarrow 0 \le y \le 1.
$$

由此，

$$1 + \lambda_1 = y \le 1 \text{ 且 } \lambda_1 \ge 0 \Rightarrow \lambda_1 = 0$$
$$\Rightarrow y = 1, x = 2 > 1$$

由于 $x \le 1$，这是不可能的。所以我们必须取

$$\lambda_2 > 0 \Rightarrow y = x.$$

如果 $\lambda_1 = 0$，我们有

$$x = 2 + \lambda_2, y = 1 - \lambda_2.$$

但是

$$\lambda_2 \ge 0 \Rightarrow x = 2 + \lambda_2 > 1$$

这是不可能的。因此，

$$\lambda_1 > 0 \text{ 且 } y = x^2.$$

然后

$$x^2 = x \Rightarrow x = 0 \text{ 或 } 1 \Rightarrow (x, y) = (0, 0) \text{ 或 } (1, 1).$$

代入方程

$$x - 2 + 2\lambda_1 x - \lambda_2 = 0, \lambda_1 > 0, \lambda_2 > 0,$$
$$y - 1 - \lambda_1 + \lambda_2 = 0.$$

对于 (0,0)，我们得到

$$-2 - \lambda_2 = 0, -1 - \lambda_1 + \lambda_2 = 0 \implies \lambda_2 = -2 < 0.$$

对于 (1, 1)，我们得到

$$1 - 2 + 2\lambda_1 - \lambda_2 = 0$$
$$1 - 1 - \lambda_1 + \lambda_2 = 0 \Rightarrow \lambda_1 = \lambda_2 = 1 > 0.$$

最后，解为

$$\lambda_0 = \lambda_1 = \lambda_2 = 1, x = y = 1.$$

由于连续函数 $f$ 在紧集 $U$ 上的 $U$ 中具有全局极小点，它将是 (1, 1)，即唯一满足定理条件的点。

### 注 3.2 (Slater 条件)

Slater 条件本可用于示例 3.3 和 3.4。在示例 3.3 中，约束函数是线性的，因此是凸的，点 $(x_1, x_2) = (-10, -10)$ 是内部点。在示例 3.4 中，约束函数 $g_2$ 是线性的。约束函数 $g_1$ 是凸的，作为一个凸函数和一个线性函数的和。还可以检查

$$x^2 \le y \le x \Rightarrow 0 \le x \le 1.$$

取

$$x = \frac{1}{2} \Rightarrow \frac{1}{4} \le y \le \frac{1}{2}$$

我们可以选择内部点

$$y = \frac{1}{3} \Rightarrow \frac{1}{2} = x > y = \frac{1}{3}, \frac{1}{4} = x^2 < y = \frac{1}{3}.$$

在这两种情况下，Slater 条件本可被使用。

### 4 同时等式和不等式约束

在最后两节中，我们分别考虑了等式约束和不等式约束的情况。我们现在转向混合情况，并推广拉格朗日定理和 Karush–Kuhn–Tucker 定理。

设 \(n, m, k \ge 1\) 为三个整数，\(f : \mathbb{R}^n \to \mathbb{R}\) 为目标函数，且

\(U \stackrel{\text{def}}{=} \left\{ x \in \mathbb{R}^n : \begin{array}{l} g_i(x) \le 0, 1 \le i \le m \\ q_j(x) = 0, 1 \le j \le k \end{array} \right\}\) (4.1)

为由从 \(\mathbb{R}^n\) 到 \(\mathbb{R}\) 的函数 \(g_1, \dots, g_m\) 和 \(q_1, \dots, q_k\) 指定的约束集。一种可能性是用不等式重写集合 \(U\)，

\(U \stackrel{\text{def}}{=} \left\{ x \in \mathbb{R}^n : \begin{array}{l} g_i(x) \le 0, 1 \le i \le m \\ q_j(x) \le 0 \text{ 且 } -q_j(x) \le 0, 1 \le j \le k \end{array} \right\},\)

并应用 Karush–Kuhn–Tucker 定理（定理 3.1）。因此，假设 \(f\) 和函数 \(g_1, \dots, g_m\) 及 \(q_1, \dots, q_k\) 在 \(x_0 \in U\) 处是 Fréchet 可微的，其中 \(x_0\) 是 \(f\) 相对于 \(U\) 的局部极小点。那么存在

\(\lambda_0 \in \mathbb{R}, (\lambda_1, \dots, \lambda_m) \in \mathbb{R}^m, (\lambda_1^+, \dots, \lambda_k^+) \in \mathbb{R}^k, (\lambda_1^-, \dots, \lambda_k^-) \in \mathbb{R}^k\) (4.2)

且不全为零，使得

\(\begin{cases} \lambda_0 \ge 0, \forall i, 1 \le i \le m, \lambda_i \ge 0, g_i(x_0) \le 0, \lambda_i g_i(x_0) = 0, \\ \forall j, 1 \le j \le k, \left\{ \begin{array}{l} \lambda_j^+ \ge 0, -q_j(x_0) \le 0, \lambda_j^+ q_j(x_0) = 0, \\ \lambda_j^- \ge 0, -q_j(x_0) \le 0, \lambda_j^- (-q_j(x_0)) = 0, \end{array} \right. \end{cases}\) (4.3)

\(\lambda_0 \nabla f(x_0) + \sum_{i=1}^m \lambda_i \nabla g_i(x_0) + \sum_{j=1}^k (\lambda_j^+ - \lambda_j^-) \nabla q_j(x_0) = 0.\) (4.4)

但是，这个必要条件在 \(U\) 中的每个点 \(x_0\) 处都成立，无论 \(x_0\) 是否是局部极小点。换句话说，对于每个点 \(x_0 \in U\)，我们可以找到不全为零的乘数，使得条件 (4.3) 和 (4.4) 成立：选择 \(\lambda_0 = 0, \lambda_i = 0, 1 \le i \le m, \lambda_j^+ = 1 = \lambda_j^-, 1 \le j \le k\)，得到

\(\forall i, 1 \le i \le m, g_i(x_0) \le 0, \forall j, 1 \le j \le k, q_j(x_0) = 0,\) (4.5)
\(0 \nabla f(x_0) + \sum_{i=1}^m 0 \nabla g_i(x_0) + \sum_{j=1}^k (1-1) \nabla q_j(x_0) = 0\)

剩余条件 (4.5) 对于 \(U\) 中的所有点 \(x_0\) 都成立。有了这种乘数选择，条件 (4.3)-(4.4) 对于 \(U\) 中的所有点都成立。因此，应用 Karush–Kuhn–Tucker 定理对局部极小点没有提供任何信息。

为了将前面的定理推广到混合情况，我们需要推广引理 3.1 和定义 3.1 中的约束正则性概念，并使用第 4 章定理 7.3。最终定理的证明与定理 3.1 的证明类似。





## 记号 4.1

在以下内容中，为方便起见，我们将通过引入如下记号来全局处理 $k$ 个等式约束：

$$x \mapsto g_{m+1}(x) \stackrel{\text{def}}{=} (q_1(x), ..., q_k(x)) = \sum_{j=1}^k q_j(x)e_j^k : \mathbb{R}^n \to \mathbb{R}^k$$

$$\lambda_{m+1} \stackrel{\text{def}}{=} (\mu_1, ..., \mu_k) = \sum_{j=1}^k \mu_j e_j^k \in \mathbb{R}^k.$$

以下恒等式将用于使表达式更紧凑，并简化引理和定理的证明。

按定义，利用上述记号，内积给出

$$\lambda_{m+1} \cdot g_{m+1}(x) = \sum_{j=1}^k \mu_j q_j(x)$$

并且，对所有方向 $h \in \mathbb{R}^n$，

$$\lambda_{m+1} \cdot (Dg_{m+1}(x)h) = \sum_{j=1}^k \mu_j \nabla q_j(x) \cdot h \Rightarrow Dg_{m+1}(x)^\top \lambda_{m+1} = \sum_{j=1}^k \mu_j \nabla q_j(x).$$

我们还具有等价关系，

$$Dg_{m+1}(x)h = 0 \iff \nabla q_j(x) \cdot h = 0, \forall j, 1 \le j \le k. \quad (4.6)$$

## 引理 4.1。

设 $m \ge 1, n \ge 1, \text{且 } k \ge 1$ 为三个整数，$g_i : \mathbb{R}^n \to \mathbb{R}, 1 \le i \le m, g_{m+1} = (q_1, ..., q_k) : \mathbb{R}^n \to \mathbb{R}^k,$

$$U \stackrel{\text{def}}{=} \{x \in \mathbb{R}^n : g_i(x) \le 0, 1 \le i \le m, \text{and } g_{m+1}(x) = 0\} \quad (4.7)$$

作为约束集，且 $x_0 \in U$。假设 $g_1, ..., g_m$ 在 $x_0$ 处可 Fréchet 微分，且 $q_1, ..., q_k$ 在 $x_0$ 的一个邻域上属于 $C^1$ 类。定义锥

$$C^0 \stackrel{\text{def}}{=} \{h \in \mathbb{R}^n : \forall i \in I(x_0), \nabla g_i(x_0) \cdot h < 0, Dg_{m+1}(x_0)h = 0\}, \quad (4.8)$$

其中 $I(x_0)$ 是活跃约束 $\{g_i\}$ 的索引集合 (3.2)。

- (i) 则

$$T_U(x_0) \subset \{h \in \mathbb{R}^n : \forall i \in I(x_0), \nabla g_i(x_0) \cdot h \le 0, Dg_{m+1}(x_0)h = 0\}. \quad (4.9)$$

- (ii) 若 $x_0$ 是 $g_{m+1}$ 的正则点，且 $C^0 \neq \emptyset$ 或 $I(x_0) = \emptyset$ 之一成立，则

$$\overline{C^0} = T_U(x_0) = \{h \in \mathbb{R}^n : \forall i \in I(x_0), \nabla g_i(x_0) \cdot h \le 0, Dg_{m+1}(x_0)h = 0\}. \quad (4.10)$$

- (iii) 若 $x_0$ 是 $g_{m+1}$ 的奇点，或若 $C^0 = \emptyset$ 且 $I(x_0) \neq \emptyset$，则存在 \(\{\lambda_i\}_{i \in I(x_0)}, \lambda_i \ge 0\) 和 \(\{\mu_j\}_{j=1...k}, \mu_j \in \mathbb{R}\)，且不全为零，使得

\[\sum_{i \in I(x_0)} \lambda_i \nabla g_i(x_0) + \sum_{j=1}^k \mu_j \nabla q_j(x_0) = 0. \tag{4.11}\]

一般来说，

\[C^0 \supset T_U(x_0) \subset \{ h \in \mathbb{R}^n : \forall i \in I(x_0), \nabla g_i(x_0) \cdot h \le 0, Dg_{m+1}(x_0)h = 0 \} .\]

## 注释 4.1。

从第 (i) 部分的证明中不难看出，

\[\{ h \in \mathbb{R}^n : \forall j \in I(x_0), d_H g_j(x_0; h) < 0, Dg_{m+1}(x_0)h = 0 \} \subset T_U(x_0)\]
\[T_U(x_0) \subset \{ h \in \mathbb{R}^n : \forall j \in I(x_0), d_H g_j(x_0; h) \le 0, Dg_{m+1}(x_0)h = 0 \}\]

在较弱的假设下，即 $g_j$ 仅在 $x_0$ 处 Hadamard 半可微分。然而，这似乎不足以证明第 (ii) 和 (iii) 部分。

### 证明。

首先我们证明 \(T_U(x_0) = T_V(x_0)\)，其中

\[V \stackrel{\text{def}}{=} \{ x \in \mathbb{R}^n : g_{m+1}(x) = g_{m+1}(x_0) \text{ and } \forall i \in I(x_0), g_i(x) \le g_i(x_0) \} ,\]

并且我们用 \(T_V(x_0)\) 代替 \(T_U(x_0)\) 来证明该引理。确实，对所有 \(i \notin I(x_0)\)，有 \(g_i(x_0) < 0\)。由于 $g_i$ 在 $x_0$ 处可 Fréchet 微分，它们在 $x_0$ 处连续，且存在半径 \(r > 0\) 的球 \(B_r(x_0)\) 使得

\[B_r(x_0) \subset \{ x \in \mathbb{R}^n : g_i(x) < 0, 1 \le i \le m, i \notin I(x_0) \} .\]

从 \(U\) 到 \(V\)，我们只保留活跃约束。我们首先证明 \(U \cap B_r(x_0) = V \cap B_r(x_0)\)，继而 \(T_U(x_0) = T_V(x_0)\)。确实，按定义，\(U \subset V\)，故 \(U \cap B_r(x_0) \subset V \cap B_r(x_0)\) 且 \(T_U(x_0) \subset T_V(x_0)\)。反之，对 \(x \in V \cap B_r(x_0)\)，对所有 \(j \in I(x_0)\) 有 \(g_j(x) \le g_j(x_0) = 0\)，且对所有 \(j \notin I(x_0)\)，因 \(x \in B_r(x_0)\) 有 \(g_j(x) < 0\)。因此，\(x\) 属于 \(U\)，更何況属于 \(U \cap B_r(x_0)\)。按定义，对 \(h \in T_V(x_0)\)，

\[\exists \{t_n > 0\}, t_n \searrow 0, \text{ such that } \forall n, \exists x_n \in V, \lim_{n \to \infty} \frac{x_n - x_0}{t_n} = h .\]

由于 \(x_n \to x_0\)，存在 \(N\) 使得对所有 \(n > N\) 有 \(x_n \in B_r(x_0)\)，故 \(x_n \in B_r(x_0) \cap V = B_r(x_0) \cap U \subset U\)。因此，始终按定义，\(h \in T_U(x_0)\) 且 \(T_V(x_0) \subset T_U(x_0)\)。所以我们可以用 \(T_V(x_0)\) 代替 \(T_U(x_0)\) 来证明该引理。

- (i) 当 \(I(x_0) = \emptyset\) 时，\(V = \{ x \in \mathbb{R}^n : g_{m+1}(x) = g_{m+1}(x_0) \}\)，由引理 2.1 可知 \(T_V(x_0) \subset \text{Ker } Dg_{m+1}(x_0)\)，另一方面，(4.9) 的右边等于 \(\text{Ker } Dg_{m+1}(x_0)\)。对 \(I(x_0) \neq \emptyset\) 且 \(h \in T_V(x_0)\)，

\[\exists \{t_n > 0\}, t_n \searrow 0, \text{ such that } \forall n, \exists x_n \in V, \lim_{n \to \infty} \frac{x_n - x_0}{t_n} = h .\]

按 \(V\) 的定义，

\[\forall i \in I(x_0), g_i(x_n) - g_i(x_0) \le 0\]

和

\(\nabla g_i(x_0) \cdot h = \frac{g_i(x_n) - g_i(x_0)}{t_n} - \left[ \frac{g_i(x_n) - g_i(x_0)}{t_n} - \nabla g_i(x_0) \cdot h \right]\)
\(\le - \left[ - \frac{g_i\left(x_0 + t_n \frac{x_n - x_0}{t_n}\right) - g_i(x_0)}{t_n} - \nabla g_i(x_0) \cdot h \right].\)

由于 $g_i$ 在 $x_0$ 处可 Fréchet (Hadamard) 微分，且 \((x_n - x_0)/t_n \to h\)，右边趋于零，且

\(\forall i \in I(x_0), \quad \nabla g_i(x_0) \cdot h \le 0.\)

现在，在某个阶之后，$x_n$ 属于邻域 \(V\) 且

\(g_{m+1}(x_n) = g_{m+1}(x_0) = 0.\)

但是函数 $q_j$ 在 $x_0$ 的一个邻域上属于 $C^1$ 类。由第 3 章定理 3.8，存在 \(\sigma_j \in ]0, 1[\) 使得

\(0 = q_j(x_n) - q_j(x_0) = \nabla q_j(x_0 + \sigma_j(x_n - x_0)) \cdot (x_n - x_0).\)

两边除以 \(t_n > 0\) 并取极限，

\(0 = \nabla q_j(x_0) \cdot h \Rightarrow Dg_{m+1}(x_0)h = 0.\)

这确立了包含关系 (4.9)。

- (ii) 对 \(I(x_0) = \varnothing\)，由于 $x_0$ 是 $g_{m+1}$ 的正则点，由引理 2.2 可知 \(T_V(x_0) = \text{Ker } Dg_{m+1}(x_0)\)，另一方面，(4.10) 的右边等于 \(\text{Ker } Dg_{m+1}(x_0)\)。这在本情形下证明了 (4.10)。

对 \(I(x_0) \neq \varnothing\) 且 \(C^0 \neq \varnothing\)，我们首先证明 \(C^0 \subset T_V(x_0)\)。对 \(h \in C^0\)，

\(\forall i \in I(x_0), \nabla g_i(x_0) \cdot h < 0, \text{and } Dg_{m+1}(x_0)h = 0\)

(故 \(h \neq 0\))。由于函数 $q_j$ 在 $x_0$ 的一个邻域上属于 $C^1$ 类，且 $x_0$ 是 $g_{m+1}$ 的正则点，由定理 2.1 可知

\(\exists \beta > 0, \exists x : ]-\beta, \beta[ \to \mathbb{R}^n, x(0) = x_0, x'(0) = h,\)
\(g_{m+1}(x(t)) = g_{m+1}(x_0) + tDg_{m+1}(x_0)h = 0,\)

其中 $x$ 属于 $C^1$ 类。要证明当 $t$ 趋于零时 $x(t) \in V$，还需证明当 $t$ 趋于零时，对所有 $i \in I(x_0)$ 有 $g_i(x(t)) \le g_i(x_0)$。由于 $h \in C^0$，

\(\alpha \stackrel{\text{def}}{=} \max_{i \in I(x_0)} \nabla g_i(x) \cdot h < 0.\)

考虑商式

\(\frac{g_i(x(t)) - g_i(x_0)}{t} = \nabla g_i(x_0) \cdot h + \left[ \frac{g_i(x(t)) - g_i(x_0)}{t} - \nabla g_i(x_0) \cdot h \right]\)

\(\le \max_{i \in I(x_0)} \nabla g_i(x_0) \cdot h + \max_{i \in I(x_0)} \left| \frac{g_i(x(t)) - g_i(x_0)}{t} - \nabla g_i(x_0) \cdot h \right|.\)

由于 $g_i$ 在 $x_0$ 处可 Fréchet (Hadamard) 微分，且 $(x(t) - x_0)/t \to h$，存在 $\beta_1, 0 < \beta_1 \le \beta$ 使得
\[\forall t, 0 < t < \beta_1, \max_{i \in I(x_0)} \left| \frac{g_i(x_0 + \frac{x(t)-x_0}{t}) - g_i(x_0)}{t} - \nabla g_i(x_0) \cdot h \right| < -\frac{\alpha}{2}.\]

按 $\alpha$ 的定义，对所有 $t, 0 < t < \beta_1$，
\[\forall i \in I(x_0), \frac{g_i(x(t)) - g_i(x_0)}{t} < \alpha - \frac{\alpha}{2} = \frac{\alpha}{2} < 0\]

并且，由于 $t > 0$，对所有 $i \in I(x_0)$ 有 $g_i(x(t)) - g_i(x_0) < 0$，且 \(h \in T_V(x_0)\)。这证明了 \(C^0 \subset T_V(x_0)\)。

现在对每个 \(i \in I(x_0)\)，定义
\[C_i^0 \stackrel{\text{def}}{=} \{ h \in \mathbb{R}^n : \nabla g_i(x_0) \cdot h < 0 \text{ and } Dg_{m+1}(x_0)h = 0 \} = \{ h \in \text{Ker } Dg_{m+1}(x_0) : \nabla g_i(x_0) \cdot h < 0 \}.\]

由于假设 \(C^0 \neq \varnothing\)，则
\[\exists h^* \in \mathbb{R}^n \text{ such that } \forall i \in I(x_0), \nabla g_i(x_0) \cdot h^* < 0 \text{ and } Dg_{m+1}(x_0)h^* = 0.\]

由于对每个 \(i \in I(x_0)\)，\(C_i^0 \neq \varnothing\)，我们得到 \(\nabla g_i(x_0) \neq 0\) 且
\[\overline{C_i^0} = \{ h \in \mathbb{R}^n : \nabla g_i(x_0) \cdot h \le 0 \text{ and } Dg_{m+1}(x_0)h = 0 \}.\]

我们现在证明
\[\bigcap_{i \in I(x_0)} \overline{C_i^0} \subset \bigcap_{i \in I(x_0)} C_i^0 = \overline{C^0}.\]

对所有 \(h \in \cap_{i \in I(x_0)} \overline{C_i^0}\)，按定义，
\[\forall i \in I(x_0), \nabla g_i(x_0) \cdot h \le 0 \text{ and } Dg_{m+1}(x_0)h = 0.\]

对每个 \(n \ge 1\)，定义
\[h_n \stackrel{\text{def}}{=} h + \frac{1}{n}h^* \to h\]

这给出
\[\begin{aligned}
Dg_{m+1}(x_0)h_n &= Dg_{m+1}(x_0)h + \frac{1}{n}Dg_{m+1}(x_0)h^* = 0 \\
\nabla g_i(x_0) \cdot h_n &= \nabla g_i(x_0) \cdot h + \frac{1}{n}\nabla g_i(x_0) \cdot h^* < \nabla g_i(x_0) \cdot h \le 0 \\
\Rightarrow h_n \in \bigcap_{i \in I(x_0)} C_i^0 &\Rightarrow h_n \to h \in \bigcap_{i \in I(x_0)} \overline{C_i^0}.
\end{aligned}\]





最后，从第一部分可知，由于 \(C^0 \subset T_V(x_0)\) 且 \(T_V(x_0)\) 是闭集，

$$
\bigcap_{i \in I(x_0)} \overline{C_i^0} \subset \overline{\bigcap_{i \in I(x_0)} C_i^0} \subset T_V(x_0) \subset \bigcap_{i \in I(x_0)} \overline{C_i^0} \implies T_V(x_0) = \bigcap_{i \in I(x_0)} \overline{C_i^0}.
$$

这完成了论证。

(iii) 如果 \(x_0\) 是 \(g_{m+1}\) 的奇点，则 \(Dg_{m+1}(x_0): \mathbb{R}^n \to \mathbb{R}^k\) 不是满射，且存在 \(\lambda_{m+1} \in \mathbb{R}^k, \lambda_{m+1} \neq 0\)，使得 \(Dg_{m+1}(x_0)^\top \lambda_{m+1} = 0\)；也就是说，存在 \(\mu_1, \dots, \mu_k \in \mathbb{R}\)，不全为零，使得

$$
\sum_{j=1}^k \mu_j \nabla q_j(x_0) = 0.
$$

通过对所有 \(i \in I(x_0)\) 取 \(\lambda_i = 0\)，结果随即得出。

如果 \(x_0 \in U\) 是 \(g_{m+1}\) 的正则点，则 \(I(x_0) \neq \emptyset\) 且 \(C^0 \neq \emptyset\)。假设存在索引 \(i \in I(x_0)\)，使得 \(\nabla g_i(x_0) \in [\text{Ker } Dg_{m+1}(x_0)]^\perp\)，或者说，\(\nabla g_i(x_0) \in \text{Im}[Dg_{m+1}(x_0)^\top]\)。那么，存在 \(\lambda_{m+1} = -(\mu_1, \dots, \mu_k) \in \mathbb{R}^k\)，使得

$$
\nabla g_i(x_0) = [Dg_{m+1}(x_0)]^\top \lambda_{m+1} = -\sum_{j=1}^k \mu_j \nabla q_j(x_0)
$$
$$
\implies \nabla g_i(x_0) + \sum_{j=1}^k \mu_j \nabla q_j(x_0) = 0.
$$

通过取 \(\lambda_i = 1\) 和 \(\lambda_{i'} = 0\)（\(i' \neq i\)），该引理成立。

最后一种情况是当 \(x_0\) 是 \(g_{m+1}\) 的正则点，\(I(x_0) \neq \emptyset\)，对所有 \(i \in I(x_0)\)，\(\nabla g_i(x_0) \notin \text{Ker } Dg_{m+1}(x_0)^\perp\)，且 \(C^0 = \emptyset\)。因此，我们回到了引理 3.1 (iii) 的证明，其中锥 \(C_i^0\) 满足

$$
\forall i \in I(x_0), C_i^0 \neq \emptyset \quad \text{and} \quad C^0 = \bigcap_{i \in I(x_0)} C_i^0 = \emptyset \quad (4.12)
$$

而不是锥 \(C_i = \{h \in \mathbb{R}^n : \nabla g_i(x_0) \cdot h < 0\}\)，其中线性子空间 \(\text{Ker } Dg_{m+1}(x_0)\) 现在扮演 \(\mathbb{R}^n\) 的角色。最后，由于 \(\text{Ker } Dg_{m+1}(x_0)\) 是线性子空间，我们很容易得到，如果 \(\nabla g_i(x_0) \notin \text{Ker } Dg_{m+1}(x_0)^\perp\)，则 \(C_i^0 \neq \emptyset\)，\(\nabla g_i(x_0) \neq 0\)，且

$$
\overline{C_i^0} = \{h \in \text{Ker } Dg_{m+1}(x_0) : \nabla g_i(x_0) \cdot h \leq 0\}.
$$

将集合 \(C_i^0\)（\(i \in I(x_0)\)）按索引递增顺序从 1 到 \(r\) 重新标记，其中 \(r\) 是 \(I(x_0)\) 中元素的总数。如果 \(\cap_{i=2}^r C_i^0 = \emptyset\)，则转到 \(\cap_{i=3}^r C_i^0\)。如果这个最后的交集为空，则转到 \(\cap_{i=4}^r C_i^0\)。设 \(s\) 为第一个使得

$$
\cap_{i=s}^r C_i^0 = \emptyset \quad \text{and} \quad K^0 \stackrel{\text{def}}{=} \cap_{i=s+1}^r C_i^0 \neq \emptyset \Rightarrow K^0 \cap C_s^0 = \emptyset.
$$

这个索引 \(s\) 存在，因为 \(C_i^0 \neq \emptyset\)（\(1 \leq i \leq r\)），且对于 \(i = r\)，

$$
\cap_{i=r}^r C_i^0 = C_r^0 \neq \emptyset.
$$

那么，我们得到 \( K^0 \subset \text{Ker } Dg_{m+1}(x_0)^T C_s^0 \)，或者显式地，

$$
\{h \in \text{Ker } Dg_{m+1}(x_0) : \nabla g_i(x_0) \cdot h < 0, s+1 \le i \le r\} \subset \{h \in \text{Ker } Dg_{m+1}(x_0) : \nabla g_s(x_0) \cdot h \ge 0\}. \tag{4.13}
$$

由于 \( x_0 \) 是 \( g_{m+1} \) 的正则点，且

$$
K^0 = \cap_{i=s+1}^r C_i^0 \neq \emptyset,
$$

我们根据部分 (ii) 的证明知道

$$
\overline{K^0} = \{h \in \text{Ker } Dg_{m+1}(x_0) : \nabla g_j(x_0) \cdot h \le 0, s+1 \le j \le r\}
$$

以及根据第 4 章定理 5.4(ii)，\( (\overline{K^0})^* = (K^0)^* \)。然后，通过取包含关系 (4.13) 的对偶，我们得到

$$
\{h \in \text{Ker } Dg_{m+1}(x_0) : \nabla g_s(x_0) \cdot h \ge 0\}^* \subset (K^0)^* = (\overline{K^0})^*
$$

或者

$$
\{h \in \text{Ker } Dg_{m+1}(x_0) : \nabla g_s(x_0) \cdot h \ge 0\}^* \subset \{h \in \text{Ker } Dg_{m+1}(x_0) : -\nabla g_j(x_0) \cdot h \ge 0, s+1 \le j \le r\}^*.
$$

但是对偶锥已知来自第 4 章定理 7.3，因此

$$
\left\{ \lambda_s \nabla g_s(x_0) + [Dg_{m+1}(x_0)]^T \lambda_{m+1} : \forall \lambda_s \ge 0 \text{ and } \forall \lambda_{m+1} \in \mathbb{R}^k \right\} \subset \left\{ \sum_{j=s+1}^r \lambda_j (-\nabla g_j(x_0)) + [Dg_{m+1}(x_0)]^T \lambda'_{m+1} : \forall \lambda_j \ge 0, s+1 \le j \le r \text{ and } \forall \lambda'_{m+1} \in \mathbb{R}^k \right\}.
$$

因此，对于 \( \lambda_s = 1 \)，存在 \( \lambda_{s+1} \ge 0, \dots, \lambda_r \ge 0 \) 和 \( (\mu_1, \dots, \mu_k) = \lambda_{m+1} - \lambda'_{m+1} \in \mathbb{R}^k \)，使得

$$
\nabla g_s(x_0) + \sum_{i=s+1}^r \lambda_i \nabla g_i(x_0) + \sum_{j=1}^k \mu_j \nabla q_j(x_0) = 0.
$$

通过取 \( \lambda_1 = \dots = \lambda_{s-1} = 0 \)，我们最终得到恒等式 (4.11)，其中 \( \lambda_s = 1 \)，这完成了部分 (iii) 的证明。

我们稍后将看到，只有当引理 4.1 的性质 (4.10) 得到验证时，Karush-Kuhn-Tucker 定理的推广才能给出关于局部极小点的信息。与不等式的情况一样，我们引入以下术语。

### 定义 4.1（约束的资格条件）。

设 \( m \ge 1, n \ge 1 \)，和 \( k \ge 1 \) 为三个整数。\( U \) 为由实值函数 \( g_i : \mathbb{R}^n \to \mathbb{R}, 1 \le i \le m \) 和向量值函数 \( g_{m+1} = (q_1, \dots, q_k) : \mathbb{R}^n \to \mathbb{R}^k \) 指定的 (4.7) 中的约束集。假设函数 \( g_1, \dots, g_m \) 在

### 4. 同时等式和不等式约束

一点 \(x_0 \in U\) 是 Fréchet 可微的，并且 \(q_1, \dots, q_k\) 在 \(x_0\) 的一个邻域上是 \(C^{(1)}\) 类的。我们说在 \(x_0\) 处具有约束资格条件，如果

$$
T_U(x_0) = \{h \in \mathbb{R}^n : \forall i \in I(x_0), \nabla g_i(x_0) \cdot h \le 0, Dg_{m+1}(x_0)h = 0\}, \quad (4.14)
$$

其中 \(I(x_0)\) 是 (3.2) 中在 \(x_0\) 处活跃约束 \(g_i\) 的索引集。

如我们在引理 4.1 中所见，当 \(x_0\) 是 \(g_{m+1}\) 的正则点且 \(C^0 \neq \emptyset\) 时，我们具有约束资格条件。在其他情况下，该问题尚未解决。

### 定理 4.1。

设 \(f : \mathbb{R}^n \to \mathbb{R}\) 为目标函数，并令

$$
U \stackrel{\text{def}}{=} \left\{ x \in \mathbb{R}^n \begin{array}{l} g_i(x) \le 0, 1 \le i \le m \ q_j(x) = 0, 1 \le j \le k \end{array} \right\} \quad (4.15)
$$

为由函数 \(g_i : \mathbb{R}^n \to \mathbb{R}, 1 \le i \le m\) 和 \(q_j : \mathbb{R}^n \to \mathbb{R}, 1 \le j \le k\) 指定的约束集。

假设

- (a) $f$ 在 $x_0 \in U$ 处相对于 $U$ 具有局部最小值，
- (b) $f$ 在 $x_0$ 处是 Fréchet 可微的，
- (c) 函数 \( g_i : \mathbb{R}^n \to \mathbb{R}, 1 \le i \le m \) 在 \( x_0 \) 处是 Fréchet 可微的，并且函数 \( q_j : \mathbb{R}^n \to \mathbb{R}, 1 \le j \le k \) 在 \( x_0 \) 的一个邻域上是 \( C^{(1)} \) 类的。

那么，我们有以下性质。

- (i) 如果我们在 \(x_0\) 处具有约束资格条件，则存在 \((\lambda_1, ..., \lambda_m) \in \mathbb{R}^m\) 和 \((\mu_1, ..., \mu_k) \in \mathbb{R}^k\)，使得

$$
\begin{cases} 
\lambda_i \ge 0, g_i(x_0) \le 0, \lambda_i g_i(x_0) = 0, 1 \le i \le m, \\ 
q_j(x_0) = 0, 1 \le j \le k, \\ 
\nabla f(x_0) + \sum_{i=1}^m \lambda_i \nabla g_i(x_0) + \sum_{j=1}^k \mu_j \nabla q_j(x_0) = 0. 
\end{cases} \quad (4.16) \quad (4.17)
$$

- (ii) 如果我们在 \(x_0\) 处不具有约束资格条件，则存在 \((\lambda_1, ..., \lambda_m) \in \mathbb{R}^m\) 和 \((\mu_1, ..., \mu_k) \in \mathbb{R}^k\)，不全为零，使得

$$
\begin{cases} 
\lambda_i \ge 0, g_i(x_0) \le 0, \lambda_i g_i(x_0) = 0, 1 \le i \le m, \\ 
q_j(x_0) = 0, 1 \le j \le k, \\ 
\sum_{i=1}^m \lambda_i \nabla g_i(x_0) + \sum_{j=1}^k \mu_j \nabla q_j(x_0) = 0. 
\end{cases} \quad (4.18) \quad (4.19)
$$

- (iii) 存在 \(\lambda_0 \in \mathbb{R}, (\lambda_1, ..., \lambda_m) \in \mathbb{R}^m\)，和 \((\mu_1, ..., \mu_k) \in \mathbb{R}^k\)，不全为零，使得

$$
\begin{cases} 
\lambda_0 \ge 0, \lambda_i \ge 0, g_i(x_0) \le 0, \lambda_i g_i(x_0) = 0, 1 \le i \le m, \\ 
q_j(x_0) = 0, 1 \le j \le k, \\ 
\lambda_0 \nabla f(x_0) + \sum_{i=1}^m \lambda_i \nabla g_i(x_0) + \sum_{j=1}^k \mu_j \nabla q_j(x_0) = 0. 
\end{cases} \quad (4.20) \quad (4.21)





### (iv) 通过引入拉格朗日函数

$$
L(x, \lambda, \mu) \stackrel{\text{def}}{=} \lambda_0 f(x) + \sum_{i=1}^m \lambda_i g_i(x) + \sum_{j=1}^k \mu_j q_j(x), \quad (4.22)
$$

存在 \(\lambda_0 \in \mathbb{R}, (\lambda_1, \dots, \lambda_m) \in \mathbb{R}^m, \text{ 且 } (\mu_1, \dots, \mu_k) \in \mathbb{R}^k\)，不全为零，使得

$$
\begin{cases} \lambda_0 \ge 0, \\ \lambda_j \ge 0, \frac{\partial L}{\partial \lambda_j}(x_0, \lambda, \mu) \le 0, \lambda_j \frac{\partial L}{\partial \lambda_j}(x_0, \lambda, \mu) = 0, \quad 1 \le j \le m, \end{cases} \quad (4.23)
$$

$$
\frac{\partial L}{\partial \mu_j}(x_0, \lambda, \mu) = 0, \quad 1 \le j \le k, \quad \frac{\partial L}{\partial x_i}(x_0, \lambda, \mu) = 0, \quad 1 \le i \le n. \quad (4.24)
$$

证明。(i) 由于 \(x_0 \in U\) 是相对于 \(U\) 的 \(f\) 的局部最小化点，
\(\nabla f(x_0) \in T_U(x_0)^*.\)

由于我们在 \(x_0\) 处有约束资格条件，

$$
T_U(x_0) = \left\{ h \in \mathbb{R}^n : \begin{array}{l} \nabla g_i(x_0) \cdot h = 0, \quad i \in I(x_0) \\ \text{且 } \nabla q_j(x_0) \cdot h = 0, \quad 1 \le j \le k \end{array} \right\}.
$$

根据第4章第7.3定理，\(T_U(x_0)\) 的对偶由以下给出

$$
T_U(x_0)^* = \left\{ \sum_{i \in I(x_0)} -\lambda_i \nabla g_i(x_0) + \sum_{j=1}^k -\mu_j \nabla q_j(x_0) : \begin{array}{l} \forall \lambda_i \ge 0, 1 \le i \le m \\ \forall \mu_j \in \mathbb{R}, 1 \le j \le k \end{array} \right\}.
$$

所以，存在 \(\{\lambda_i\}_{i \in I(x_0)}, \lambda_i \ge 0\)，和 \((\mu_1, \dots, \mu_k) \in \mathbb{R}^k\) 使得

$$
\nabla f(x_0) + \sum_{i \in I(x_0)} \lambda_i \nabla g_i(x_0) + \sum_{j=1}^k \mu_j \nabla q_j(x_0) = 0.
$$

由于对所有 \(i \in I(x_0)\) 有 \(g_i(x_0) = 0\)，我们有 \(\lambda_i g_i(x_0) = 0\)。对于 \(i \notin I(x_0)\)，取 \(\lambda_i = 0\)。因此，性质 (4.16) 和 (4.17)。

(ii) 当我们没有约束资格条件时，则由引理 4.1(ii)，\(C_0 = \emptyset\) 且 \(I(x_0) \neq \emptyset\)，或者点 \(x_0\) 不是 \(g_{m+1}\) 的正则点，且由引理 4.1(iii)，存在 \(\{\lambda_i\}_{i \in I(x_0)}, \lambda_i \ge 0\)，和 \((\mu_1, \dots, \mu_k) \in \mathbb{R}^k\)，不全为零，使得

$$
\sum_{i \in I(x_0)} \lambda_i \nabla g_i(x_0) + \sum_{j=1}^k \mu_j \nabla q_j(x_0) = 0. \quad (4.25)
$$

由于对所有 \(j \in I(x_0)\) 有 \(g_j(x_0) = 0\)，我们有 \(\lambda_j g_j(x_0) = 0\)。对于 \(j \notin I(x_0)\)，取 \(\lambda_j = 0\)。因此，性质 (4.18) 和 (4.19)。

(iii) 如果我们有约束资格条件，则由部分 (i) 可知我们可以取 \(\lambda_0 = 1\)。如果我们没有约束资格条件，则使用部分 (ii) 与 \(\lambda_0 = 0\)，但是，在这种情况下，我们知道存在至少一个 \(\lambda_i, 1 \le i \le m\)，或一个 \(\mu_j, 1 \le j \le k\)，不为零。这完成了论证。

(iv) 这是部分 (ii) 的直接改写。

同样，当我们有约束资格条件 (4.14) 时，我们总可以取 \(\lambda_0 = 0\)。如同定理 3.2 中，有充分条件来检查该条件。

### 定理 4.2. 设 \(m \ge 1, n \ge 1, \text{ 且 } k \ge 1\) 为三个整数，设

$$
U \stackrel{\text{def}}{=} \left\{ \begin{array}{l} g_i(x) \le 0, 1 \le i \le m \\ q_j(x) = 0, 1 \le j \le k \end{array} \right\} \quad (4.26)
$$

为由函数 \(g_i : \mathbb{R}^n \to \mathbb{R}, 1 \le i \le m, \text{ 且 } g_{m+1} = (q_1, ..., q_k) : \mathbb{R}^n \to \mathbb{R}^k\) 指定的约束集。假设函数 \(g_1, ..., g_m\) 在点 \(x_0 \in U\) 处是 Fréchet 可微的，且函数 \(q_1, ..., q_k\) 在 \(x_0\) 的一个邻域上是 \(C^{(1)}\) 类。

如果以下任一条件成立，则在 \(x_0\) 处约束资格条件 (4.14) 得到验证。

- (i) 点 \(x_0\) 是 \(g_{m+1}\) 的正则点，且存在 \(h^* \in \mathbb{R}^n\) 使得 \(\forall i, 1 \le i \le m, \nabla g_i(x_0) \cdot h^* < 0, \text{ 且 } Dg_{m+1}(x_0)h^* = 0.\) (4.27)

- (ii) 点 \(x_0\) 是 \(g_{m+1}\) 的正则点，函数 \(g_i, i \in I(x_0)\) 是凸的，且存在 \(x^* \in \mathbb{R}^n\) 使得 \(\forall i, 1 \le i \le m, g_i(x^*) < 0, \text{ 且 } Dg_{m+1}(x_0)(x^* - x_0) = 0.\) (4.28)

- (iii) 点 \(x_0\) 是映射 \(g(x) \stackrel{\text{def}}{=} (g_1(x), ..., g_m(x), q_1(x), ..., q_k(x)) = \sum_{i=1}^m g_i(x)e_i^{m+k} + \sum_{j=1}^k q_j(x)e_{m+j}^{m+k}\) (4.29) 的正则点

其中 \(\{e_k^{m+k}\}_{k=1}^{m+k}\) 是 \(\mathbb{R}^{m+k}\) 的标准正交基。

证明。(i) 由于该性质对所有 \(i, 1 \le i \le m\) 成立，因此对所有 \(I(x_0)\) 成立。因此，由引理 4.1(ii)，\(C^0 \neq \emptyset\).

(ii) 对所有 \(i \in I(x_0), g_i(x_0) = 0\)。由 \(g_i\) 的凸性，\(g_i(x^*) \ge g_i(x_0) + \nabla g_i(x_0) \cdot (x^* - x_0)\)

且

\(\forall i \in I(x_0), \quad 0 > g_i(x^*) \ge \nabla g_i(x_0) \cdot (x^* - x_0).\)

由于，根据假设，我们也有 \(Dg_{m+1}(x_0)(x^* - x_0) = 0\)，方向 \(x^* - x_0\) 属于 \(C^0\)，因此 \(C^0 \neq \emptyset\)。由引理 4.1(ii)，约束条件是合格的。

(iii) 由于 \(x_0\) 是 \(g\) 的正则点，\(Dg(x_0) : \mathbb{R}^n \to \mathbb{R}^{m+k}\) 是满射。所以存在 \(h \in \mathbb{R}^n\) 使得

$$
Dg(x_0)h = ((-1, ..., -1, 0, ..., 0)) \Rightarrow \begin{cases} \forall i, 1 \le i \le m, \quad \nabla g_i(x_0) \cdot h = -1 < 0 \\ \forall 1 \le j \le k, \quad \nabla q_j(x_0) \cdot h = 0 \end{cases}
$$

因此 \(C^0 \neq \emptyset\)。同样，结论由部分 (i) 得出。

### 示例 4.1.

求

$$
f(x_1, x_2, x_3) \stackrel{\text{def}}{=} x_1^2 + 2x_2^2 + 4x_3^2
$$

相对于

$$
U \stackrel{\text{def}}{=} \left\{ (x_1, x_2, x_3) : \begin{array}{l} x_i \ge 0, \ 1 \le i \le 3 \\ x_1 + x_2 + x_3 = 1 \end{array} \right\}.
$$

的最小值。

由于 \(f\) 是连续的且 \(U\) 是紧集，\(0 \le x_i \le 1, 1 \le i \le 3\)，因此存在最小化点。引入约束函数

$$
g_i(x) = -x_i, \quad 1 \le i \le 3
$$

$$
g_4(x) = x_1 + x_2 + x_3 - 1.
$$

所有函数 \(f, g_1, \dots, g_4\) 在 \(\mathbb{R}^3\) 上都是 \(C^{(1)}\)，且 \(U_4\) 的点是 \(g_4\) 的正则点，因为

$$
\nabla g_4(x) = (1, 1, 1) \neq (0, 0, 0)
$$

且 \(h \mapsto \nabla g_4(x) \cdot h\) 对所有 \(x \in \mathbb{R}^3\) 都是满射。另一方面，很容易检查集合

$$
\{ h \in \mathbb{R}^3 : \nabla g_i(x) \cdot h < 0, \ i = 1, 2, 3, \text{ 且 } \nabla g_4(x) \cdot h = 0 \}
$$

对所有 \(x \in \mathbb{R}^3\) 都是空集，因为

$$
\nabla g_i(x) \cdot h = -h_i, \quad 1 \le i \le 3, \quad \text{且} \quad \nabla g_4(x) \cdot h = h_1 + h_2 + h_3
$$

将意味着

$$
h_i > 0, \ i = 1, 2, 3, \quad \text{且} \quad h_1 + h_2 + h_3 = 0
$$

这是不可能的。所以，定理 4.2 的条件 (ii) 不适用。此外，在维度 3 中，对于具有 4 个分量且只有 3 个变量的向量函数，没有正则点。定理 4.2 的条件 (i) 也不适用。

因此，我们对 \(\lambda_0\) 没有先验信息。由定理 4.1(iii)，

$$
\exists (\lambda_0, \lambda_1, \lambda_2, \lambda_3, \lambda_4) \neq (0, 0, 0, 0, 0)
$$

使得 \(\lambda_0 \ge 0, \lambda_i \ge 0, i = 1, 2, 3, \lambda_4 \in \mathbb{R}\)，

$$
\lambda_i x_i = 0 \quad \text{且} \quad x_j \ge 0, \quad 1 \le i \le 3 \tag{4.30}
$$

$$
x_1 + x_2 + x_3 = 1 \tag{4.31}
$$

$$
\lambda_0 \nabla f(x) + \sum_{i=1}^4 \lambda_i \nabla g_i(x) = 0.
$$

最后一个方程归约为

$$
\lambda_0(2x_1, 4x_2, 8x_3) - (\lambda_1, \lambda_2, \lambda_3) + \lambda_4(1, 1, 1) = 0. \tag{4.32}
$$

如果 \(\lambda_0 = 0\)，则由 (4.32)，

$$
\lambda_1 = \lambda_2 = \lambda_3 = \lambda_4
$$

且由 (4.30)，

$$
0 = \sum_{i=1}^3 \lambda_i x_i = \lambda_4(x_1 + x_2 + x_3) = \lambda_4 \Rightarrow \lambda_4 = 0.
$$

所以所有乘数都是零，这与定理的结论矛盾。因此，我们可以取 \(\lambda_0 = 1\)。将方程 (4.32) 与 \(x = (x_1, x_2, x_3)\) 作内积

$$
2x_1^2 + 4x_2^2 + 8x_3^2 - \lambda_1 x_1 - \lambda_2 x_2 - \lambda_3 x_3 + \lambda_4(x_1 + x_2 + x_3) = 0.
$$

但是，由 (4.30) 和 (4.31)，

$$
2(x_1^2 + 2x_2^2 + 4x_3^2) + \lambda_4 = 0.
$$

我们得出两个结论：

$$
f(x_1, x_2, x_3) = x_1^2 + 2x_2^2 + 4x_3^2 = -\lambda_4 / 2,
$$

且由于

$$
x_1 + x_2 + x_3 = 1, \quad x_1^2 + 2x_2^2 + 4x_3^2 > 0 \implies \lambda_4 < 0.
$$

现在，由 (4.32)，如果某个 \(i\) 的 \(x_i = 0\)，则 \(\lambda_i = \lambda_4 < 0\)；这与定理的结论矛盾，该结论说 \(\lambda_i \ge 0\)。所以

$$
\forall i = 1, 2, 3, \quad x_i > 0 \text{ 且 } \lambda_i = 0 \text{ (由 (4.30))}.
$$

因此，由 (4.32)，

$$
x_1 = -\lambda_4 / 2, \quad x_2 = -\lambda_4 / 4, \quad x_3 = -\lambda_4 / 8.
$$

最后，由 (4.31)，

$$
1 = x_1 + x_2 + x_3 = -\frac{\lambda_4}{8}[4 + 2 + 1] = -\frac{7}{8}\lambda_4 \Rightarrow \lambda_4 = -\frac{8}{7}
$$

且

$$
x_1 = \frac{4}{7}, \quad x_2 = \frac{2}{7}, \quad x_3 = \frac{1}{7}, \quad -\frac{\lambda_4}{2} = \frac{4}{7};
$$

所以，函数 \(f\) 相对于 \(U\) 的最小值是 \(4/7\)，最小化点是 \(x = (4/7, 2/7, 1/7)\)。

由于约束函数是线性或仿射的，且目标函数是二次且严格凸的，根据第4章第4.12(ii)定理，\(\lambda_0 = 1\) 的必要条件也是充分条件。

### 示例 4.2.

为了表明 \(n \ge 1\)，

$$
\left( \prod_{i=1}^n x_i \right)^{1/n} \le \frac{1}{n} \sum_{i=1}^n x_i, \quad \forall x_i \ge 0, \quad i = 1, \dots, n. \quad (4.33)
$$




选择目标函数

$$f(x) = \prod_{i=1}^n x_i \tag{4.34}$$

和约束函数

$$g_i(x) \stackrel{\text{def}}{=} -x_i, 1 \le i \le n, \text{and } g_{n+1}(x) \stackrel{\text{def}}{=} \sum_{i=1}^n x_i - a \tag{4.35}$$

对于给定的 $a > 0$。

函数 $f$ 是连续的，集合

$$U = \{x \in \mathbb{R}^n : g_i(x) \le 0, 1 \le i \le n, \text{and } g_{n+1}(x) = 0\}$$

是紧集（$0 \le x_i \le a$）。因此，在 $U$ 中存在 $f$ 的极大化点，同时也是 $-f$ 在 $U$ 中的极小化点。所有函数 $f, g_1, \dots, g_n, g_{n+1}$ 在 $\mathbb{R}^n$ 上都是 $C^1$ 类的。如同在示例 4.1 中，可以轻松验证

$$\nabla g_{n+1}(x) = (1, 1, \dots, 1)$$

并且 $U$ 中的所有点都是 $g_{n+1}$ 的正则点。直接应用定理 4.1(iii)：

$$\exists(\lambda_0, \lambda_1, \dots, \lambda_{n+1}) \neq (0, \dots, 0) \in \mathbb{R} \times \mathbb{R}^n \times \mathbb{R} \tag{4.36}$$

使得 $\lambda_0 \ge 0, \lambda_i \ge 0, 1 \le i \le n, \lambda_{n+1} \in \mathbb{R}$，

$$\lambda_i x_i = 0, x_i \ge 0, 1 \le i \le n, \tag{4.37}$$

$$\sum_{i=1}^n x_i = a \tag{4.38}$$

和

$$-\lambda_0 \nabla f(x) + \sum_{i=1}^{n+1} \lambda_i \nabla g_i(x) = 0$$

或

$$-\lambda_0 \prod_{j=1, j \neq i}^n x_j + \lambda_i + \lambda_{n+1} = 0, 1 \le i \le n. \tag{4.39}$$

若 $\lambda_0 = 0$，

$$\lambda_i = \lambda_{n+1}, 1 \le i \le n$$

由 (4.37) 得，

$$0 = \sum_{i=1}^n \lambda_i x_i = \lambda_{n+1} \sum_{i=1}^n x_i = \lambda_{n+1} a \Rightarrow \lambda_{n+1} = 0.$$

因此所有乘数都为零，这与定理的结论矛盾。因此我们可以取 $\lambda_0 = 1$。将 (4.39) 两边乘以 $x_i$ 并对 $i$ 求和，

$$-n \prod_{j=1}^n x_j - \sum_{i=1}^n \lambda_i x_i + \lambda_{n+1} \sum_{i=1}^n x_i = 0,$$

由 (4.37) 和 (4.38) 得，

$$-n \prod_{j=1}^n x_j + \lambda_{n+1} a = 0 \implies \prod_{j=1}^n x_j = \frac{a}{n} \lambda_{n+1} \tag{4.40}$$

$$\implies \lambda_{n+1} = \frac{n}{a} \prod_{j=1}^n x_j \ge 0. \tag{4.41}$$

将 (4.39) 两边乘以 $x_i$ 并利用恒等式 (4.41)，可得

$$-\prod_{j=1}^n x_j + \lambda_i x_i + \left[ \frac{n}{a} \prod_{j=1}^n x_j \right] x_i = 0 \implies \prod_{j=1}^n x_j \left[ \frac{n}{a} x_i - 1 \right] = 0, \forall i = 1, \dots, n.$$

因此，必须考虑两种情况

$$f(x) = \prod_{j=1}^n x_j \neq 0 \implies x_i = \frac{a}{n}, 1 \le i \le n, \implies f(x) = \left( \frac{a}{n} \right)^n > 0$$

和

$$f(x) = \prod_{j=1}^n x_j = 0 \text{ (至少有一个 } x_j \text{ 为零).}$$

由于我们寻求 $f$ 的全局最大值，最后一种情况可以舍去。只剩下一种可能，

$$x_i = \frac{a}{n} > 0, 1 \le i \le n, \text{ 且 } f(x) = \left( \frac{a}{n} \right)^n > 0,$$

这就是 $f$ 所期望的全局最大值。

现在回到我们最初的问题。若

$$\sum_{i=1}^n x_i = 0 \text{ with } \forall i, x_i \ge 0,$$

那么，对所有 $i, x_i = 0$，且

$$0 = \prod_{i=1}^n x_i = \left[ \frac{1}{n} \sum_{i=1}^n x_i \right]^n \implies \left[ \prod_{i=1}^n x_i \right]^{\frac{1}{n}} = \frac{1}{n} \sum_{i=1}^n x_i.$$

若

$$\sum_{i=1}^n x_i = a > 0, \forall i, x_i \ge 0,$$

那么我们已证明

$$\prod_{i=1}^n x_i \le \left[ \frac{1}{n} \sum_{i=1}^n x_i \right]^n \implies \left[ \prod_{i=1}^n x_i \right]^{\frac{1}{n}} \le \frac{1}{n} \sum_{i=1}^n x_i.$$

这完成了 (4.33) 的证明。

### 示例 4.3。

两座发电厂生产电力的成本分别为 \(c_1(p_1)\) 和 \(c_2(p_2)$（成本 $c_i(p_i)$ 以 K\$ 表示，功率 $p_i \ge 0$ 以 MW 表示）：

$$c_1(p_1) = \begin{cases} 2, & 0 \le p_1 \le 1 \\ 2 + (p_1 - 1)^2, & p_1 > 1 \end{cases}, c_2(p_2) = \begin{cases} 1, & 0 \le p_2 \le 2 \\ 1 + 2(p_2 - 2)^2, & p_2 > 2 \end{cases}.$$

请注意，无论发电厂是否生产，都与之关联有一个初始成本。单位为

$$1 \, \text{MW} = 1\,000\,000 \, \text{Watts}, \quad 1 \, \text{K\$} = 1\,000\$. $$

目标是分配生产量 \(p_1 \ge 0$ 和 \(p_2 \ge 0$ 以满足总需求 $P \ge 0$ MW，同时最小化生产成本之和

$$f(p_1, p_2) \stackrel{\text{def}}{=} c_1(p_1) + c_2(p_2).$$

由于 $p_1 \ge 0, p_2 \ge 0$，且 $p_1 + p_2 = P \ge 0$，我们有 $0 \le p_1 \le P$ 和 $0 \le p_2 \le P$，集合

$$U \stackrel{\text{def}}{=} \{(p_1, p_2) : 0 \le p_1, 0 \le p_2, p_1 + p_2 = P\}$$

是紧集。由于目标函数 $f(p_1, p_2)$ 是连续的，极小化问题

$$\inf_{(p_1, p_2) \in U} f(p_1, p_2)$$

存在全局极小化点。

引入约束函数

$$g_1(p_1, p_2) = -p_1 \le 0, \quad g_2(p_1, p_2) = -p_2 \le 0, \quad g_3(p_1, p_2) = P - p_1 - p_2 = 0.$$

由于所有这些函数以及函数 $c_1$ 和 $c_2$ 都是 $C^1$ 类，定理 4.1(iii) 可与拉格朗日函数一起使用

$$L(p_1, p_2, \lambda_0, \lambda_1, \lambda_2, \mu) \stackrel{\text{def}}{=} \lambda_0[c_1(p_1) + c_2(p_2)] - \lambda_1 p_1 - \lambda_2 p_2 + \mu [P - p_1 - p_2].$$

存在不全为零的乘数，使得

$$p_1 \ge 0, \lambda_1 \ge 0, p_1 \lambda_1 = 0$$
$$p_2 \ge 0, \lambda_2 \ge 0, p_2 \lambda_2 = 0$$
$$p_1 + p_2 = P$$
$$\lambda_0 \frac{dc_1}{dp_1}(p_1) - \lambda_1 - \mu = 0$$
$$\lambda_0 \frac{dc_2}{dp_2}(p_2) - \lambda_2 - \mu = 0.$$

若 $\lambda_0 = 0$，则

$$\lambda_1 = \lambda_2 = -\mu \neq 0 \Rightarrow \lambda_1 > 0 \text{ and } \lambda_2 > 0.$$

这得出 $p_1 = 0 = p_2$，因此 $P = 0$。对于 $P > 0$，我们得到矛盾。

因此，当 $P > 0$ 时，我们可以取 $\lambda_0 = 1$，系统变为

$$p_1 \ge 0, \lambda_1 \ge 0, p_1 \lambda_1 = 0 \quad (4.42)$$
$$p_2 \ge 0, \lambda_2 \ge 0, p_2 \lambda_2 = 0 \quad (4.43)$$
$$p_1 + p_2 = P \quad (4.44)$$
$$\frac{dc_1}{dp_1}(p_1) - \lambda_1 - \mu = 0 \quad (4.45)$$
$$\frac{dc_2}{dp_2}(p_2) - \lambda_2 - \mu = 0. \quad (4.46)$$

将 (4.45) 两边乘以 $p_1$，将 (4.46) 两边乘以 $p_2$：

$$p_1 \frac{dc_1}{dp_1}(p_1) - p_1 \lambda_1 - p_1 \mu = 0$$
$$p_2 \frac{dc_2}{dp_2}(p_2) - p_2 \lambda_2 - p_2 \mu = 0$$
$$\Rightarrow p_1 \frac{dc_1}{dp_1}(p_1) + p_2 \frac{dc_2}{dp_2}(p_2) = P \mu.$$

此时，请注意函数 $c_1$ 和 $c_2$ 的导数非负：

$$\frac{dc_1}{dp_1}(p_1) = \begin{cases} 0, & 0 \le p_1 \le 1 \\ 2(p_1 - 1), & p_1 > 1 \end{cases}, \frac{dc_2}{dp_2}(p_2) = \begin{cases} 0, & 0 \le p_2 \le 2 \\ 4(p_2 - 2), & p_2 > 2 \end{cases}.$$

因此，

$$\mu \ge 0, p_1 \frac{dc_1}{dp_1}(p_1) \ge 0, p_2 \frac{dc_2}{dp_2}(p_2) \ge 0.$$

因此，我们有四种情况需要考虑：

- (a) \(p_1 \frac{dc_1}{dp_1}(p_1) > 0\), \(p_2 \frac{dc_2}{dp_2}(p_2) > 0\)
- (b) \(p_1 \frac{dc_1}{dp_1}(p_1) = 0\), \(p_2 \frac{dc_2}{dp_2}(p_2) > 0\)
- (c) \(p_1 \frac{dc_1}{dp_1}(p_1) > 0\), \(p_2 \frac{dc_2}{dp_2}(p_2) = 0\)
- (d) \(p_1 \frac{dc_1}{dp_1}(p_1) = 0\), \(p_2 \frac{dc_2}{dp_2}(p_2) = 0\)

情况 (a)。

$$p_1 \frac{dc_1}{dp_1}(p_1) > 0$$
$$p_2 \frac{dc_2}{dp_2}(p_2) > 0 \Rightarrow \mu > 0$$
$$p_1 > 1$$
$$p_2 > 2$$
$$\lambda_1 = 0$$
$$\lambda_2 = 0$$
$$2(p_1 - 1) - \mu = 0$$
$$4(p_2 - 2) - \mu = 0$$
$$p_1 = 1 + \frac{\mu}{2}$$
$$p_2 = 2 + \frac{\mu}{4}$$
$$P = p_1 + p_2 = 3 + \frac{3}{4}\mu > 3$$
$$0 < \mu = \frac{4}{3}(P - 3) \Rightarrow P > 3 \text{ and } \begin{cases} p_1 = 1 + \frac{2}{3}(P - 3) \\ p_2 = 2 + \frac{4}{3}(P - 3). \end{cases}$$

情况 (b)。

$$p_1 \frac{dc_1}{dp_1}(p_1) = 0 \qquad p_2 \frac{dc_2}{dp_2}(p_2) > 0 \Rightarrow \mu > 0$$
$$0 \le p_1 \le 1 \qquad p_2 > 2$$
$$\frac{dc_1}{dp_1}(p_1) = 0 \qquad \lambda_2 = 0$$
$$-\lambda_1 - \mu = 0 \qquad 4(p_2 - 2) - \mu = 0$$
$$0 > -\mu = \lambda_1 \ge 0 \qquad p_2 - 2 > 0$$
$$\Rightarrow \text{矛盾.}$$

情况 (c)。

$$p_1 \frac{dc_1}{dp_1}(p_1) > 0 \qquad p_2 \frac{dc_2}{dp_2}(p_2) = 0 \Rightarrow \mu > 0$$
$$p_1 > 1 \qquad 0 \le p_2 \le 2$$
$$\lambda_1 = 0 \qquad \frac{dc_2}{dp_2}(p_2) = 0$$
$$2(p_1 - 1) - \mu = 0 \qquad -\lambda_2 - \mu = 0$$
$$p_1 - 1 > 0 \qquad 0 > -\mu = \lambda_2 \ge 0$$
$$\Rightarrow \text{矛盾.}$$

情况 (d)。

$$p_1 \frac{dc_1}{dp_1}(p_1) = 0 \qquad p_2 \frac{dc_2}{dp_2}(p_2) = 0 \Rightarrow \mu = 0$$
$$0 \le p_1 \le 1 \qquad 0 \le p_2 \le 2 \Rightarrow P = p_1 + p_2 \le 1 + 2 = 3$$
$$\frac{dc_1}{dp_1}(p_1) = 0 \qquad \frac{dc_2}{dp_2}(p_2) = 0$$
$$-\lambda_1 - \mu = 0 \qquad -\lambda_2 - \mu = 0 \Rightarrow \lambda_1 = \lambda_2 = -\mu = 0.$$

情况 (d) 与情况 (a) 类似，即 $0 < P \le 3$。在这种情况下，目标函数是常数，等于 $1 + 2 = 3$。当 $P = 3$ 时，解是唯一的，即 $p_1 = 1$ 和 $p_2 = 2$，但对于 $0 < P < 3$，任何满足 $0 \le p_1 \le 1$ 和 $0 \le p_2 \le 2$ 且 $p_1 + p_2 = P$ 的组合都是极小化点。

由于约束函数是线性或仿射的，根据第 4 章定理 7.13，我们有更强的必要条件，取 $\lambda_0 = 1$。

### 5 练习

### 练习 5.1。

求下列函数的全局极小值

$$f(x) = x_1 + (x_2 - 1)^2$$


with respect to the set

$U = \{x = (x_1, x_2) \in \mathbb{R}^2 : g(x) = x_1^2 = 0\}$

by using the Lagrange multipliers theorem. If this is not possible or if it provides no information, use the method of your choice.

## 练习 5.2.

Find the maximum and the minimum of the function

$f(x, y, z) = -4xy - z^2$

with respect to the set

$U = \{(x, y, z) : x^2 + y^2 + z^2 = 1\}$

if they exist.

## 练习 5.3.

Consider the parabola $P$ and the line $L$:

$P \stackrel{\text{def}}{=} \{(x_1, y_1) : y_1 = 2x_1^2\}, \quad L \stackrel{\text{def}}{=} \{(x_2, y_2) : y_2 = -1 + x_2\}$.

- (i) First prove the existence of a solution to the problem of finding the shortest distance between $P$ and $L$.

- (ii) Find the points of $P$ and $L$ that achieve that distance and compute that distance.

## 练习 5.4.

- (i) Find the local minima of the function

$f(x) = (x_1 - 3)^2 + (x_2 - 4)^2$

with respect to the constraint

$U_0 = \{(x_1, x_2) \in \mathbb{R}^2 : x_1^2 + x_2^2 \le 1\}$.

- (ii) Introduce the extra variable $x_3$ and transform the constraint $U_0$ into

$U_1 = \{(x_1, x_2, x_3) \in \mathbb{R}^3 : x_1^2 + x_2^2 + x_3^2 = 1\}$.

Find the local minima of the function

$f(x_1, x_2, x_3) = (x_1 - 3)^2 + (x_2 - 4)^2$

with respect to $U_1$.

- (iii) What can you conclude by comparing the results of (i) and (ii)?

## 练习 5.5.

Find the local minima of the function

\( f(x) = 2x_1^2 + x_2^2 - 2x_1 + 4x_2, \quad x = (x_1, x_2) \in \mathbb{R}^2 \)

with respect to

\( U_0 = \mathbb{R}^2, \)
\( U_1 = \left\{ (x_1, x_2) \in \mathbb{R}^2 : g(x_1, x_2) = 1 - x_1^2 + x_2 \le 0 \right\}, \)
\( U_2 = \left\{ (x_1, x_2) \mid x_1 \ge 0, \ x_2 \ge 0 \right\}. \)

## 练习 5.6.

Find the minimizers of the function

\( f(x) = |x|^5 - 5x \)

with respect to the set

\( U = \left\{ x \in \mathbb{R} : g(x) = x^2 - 8x + 15 \le 0 \right\}. \)

## 练习 5.7.

Let \( A \) be a positive definite symmetric \( 2 \times 2 \) matrix, \( b \) a vector of \( \mathbb{R}^2 \) of norm 1, and \( c \in \mathbb{R} \) a scalar. Define the ellipse \( E \) and the line \( L \):

\( E \stackrel{\text{def}}{=} \left\{ x = \begin{bmatrix} x_1 \\ x_2 \end{bmatrix} : Ax \cdot x \le 1 \right\}, \quad L \stackrel{\text{def}}{=} \left\{ y = \begin{bmatrix} y_1 \\ y_2 \end{bmatrix} : b \cdot y = c \right\}. \quad (5.1) \)

![](img/5414775b3c1dab235750c9da1042cf00_299_0.png)

**Figure 5.7.** The ellipse \( E \) and the line \( L \) as a function of \( c \).

(i) Prove that there exist points $(x, y) \in E \times L$ that minimize the distance $\|x - y\|$ between $E$ and $L$.

(ii) Prove that, if $E \cap L = \emptyset$, the minimizing points are given by the expressions

$x = \frac{c}{|c|} \frac{1}{\sqrt{A^{-1}b \cdot b}} A^{-1}b \in E \quad \text{and} \quad y = x + \frac{c}{|c|} \left( |c| - \sqrt{A^{-1}b \cdot b} \right) b \in L,$

that $|c| > \sqrt{A^{-1}b \cdot b}$, and that the minimum distance is given by

$\|x - y\| = |c| - \sqrt{A^{-1}b \cdot b}.$

Figure 5.7 shows the ellipse and the line for the parameters

$A = \begin{bmatrix} 5 & 2 \\ 2 & 1 \end{bmatrix}, \quad b = \frac{1}{\sqrt{5}} \begin{bmatrix} 2 \\ 1 \end{bmatrix}, \quad c = \frac{4}{\sqrt{5}}$

$A^{-1} = \begin{bmatrix} 1 & -2 \\ -2 & 5 \end{bmatrix}, \quad A^{-1}b \cdot b = \frac{1}{5}, \quad \sqrt{A^{-1}b \cdot b} = \frac{1}{\sqrt{5}}$

$\hat{x} = \begin{bmatrix} 0 \\ 1 \end{bmatrix}, \quad \hat{y} = \hat{x} + \frac{3}{5} \begin{bmatrix} 2 \\ 1 \end{bmatrix} = \frac{2}{5} \begin{bmatrix} 3 \\ 4 \end{bmatrix}, \quad \|\hat{y} - \hat{x}\| = \frac{3}{5}\sqrt{5}$

and the two cases $c = \pm 1/\sqrt{5}$ when the line is tangent to the ellipse.

## 附录 A. 反函数定理与隐函数定理

### 1 反函数定理

Given an arbitrary function \( g : \mathbb{R}^n \to \mathbb{R}^m \) and \( y \in \mathbb{R}^m \), consider the problem of finding \( x \in \mathbb{R}^n \) such that

\( g(x) = y, \) (1.1)

that is, the inverse image of \( g^{-1}\{y\} \) of \( y \). This amounts to *solving equation* (1.1). If we now consider equation (1.1) for all \( y \), it is possible that, for each \( y \), equation (1.1) has a unique solution \( x = x(y) \). In that case, starting with the solution of equation (1.1), we can define the function \( y \mapsto h(y) = x(y) \) of \( y \). This function is called the *implicit function* defined by equation (1.1). It is characterized by the property

\( g(h(y)) = y. \) (1.2)

Naturally, such good conditions seldom occur. It might happen that for some values of \( y \), there are no solution \( x \), and that, for other values of \( y \), there are several solutions \( x \), even an infinity. The special case of interest to us is the following: assuming that we have a solution of equation (1.1), that is, for \( y = y_0 \), there exists \( x = x_0 \) such that \( y_0 = g(x_0) \). Our objective is to find out if for points sufficiently close to \( y_0 \), equation (1.1) has a unique solution near \( x_0 \). Under those conditions we indeed define an implicit function \( x = h(y) \) from the equation at *least in a neighborhood* of \( (x_0, y_0) \). The geometrical interpretation is simple. The equation

\( g(x) - y = 0 \)

defines a manifold in \( \mathbb{R}^n \times \mathbb{R}^m \), and we want to express this curve in the usual resolved form by computing \( x \) as a function of \( y \), in a neighborhood of the point \( (x_0, y_0) \).

**Theorem 1.1 (Inverse function theorem).** Let \( g : \mathbb{R}^n \to \mathbb{R}^n \) be a function of class \( C^{(1)} \) on a neighborhood \( W \) of a regular point \( x_0 \) of \( g \) so that \( g(x_0) = y_0 \). Then

- (i) *there exist open subsets* \( U \) *and* \( V \) *of* \( \mathbb{R}^n \) *such that* \( x_0 \in U, y_0 \in V \) *and a function g bijective from* \( U \) *to* \( V \), *that is, g injective on* \( U \) *and* \( g(U) = V \).

6 Cf. for instance W. Rudin [1, Thm. 9.17, p. 193].

- (ii) If \( g^{-1} \) is the inverse function of \( g \) (it exists according to (i)) defined on \( V \) by \( g^{-1}(g(x)) = x, \quad x \in U, \quad (1.3) \)

then \( g^{-1} \) is of class \( C^{(1)} \) on \( V \) and \( Dg^{-1}(y) = [Dg(g^{-1}(y))]^{-1} \) or in the more compact form

\( Dg^{-1} = [Dg]^{-1} \circ g^{-1} \text{ on } V. \)

Proof. See, for instance, W. RUDIN [1, Thm. 9.17, p. 193].

Remark 1.1. It can also be shown that, under the assumptions of Theorem 1.1, \( g^{-1} \) is of class \( C^{(k)}, k \ge 2 \), if \( g \) is of class \( C^{(k)} \).

### 2 隐函数定理

There are several versions of the implicit function theorem (see, for instance, A. DONTCHEV and R. T. ROCKAFELLAR [1]). This section gives a version suited for our purposes directly from the inverse function theorem.

**Theorem 2.1 (Implicit function theorem).** Let \( g : \mathbb{R}^n \to \mathbb{R}^m \) be a function of class \( C^{(1)} \) in a neighborhood of a regular point \( x_0 \) (that is, \( Dg(x_0) \) is surjective). Then, for all \( h \in \mathbb{R}^n \), there exist \( t_0 > 0 \) and a function \( x : ]-t_0, t_0[ \to \mathbb{R}^n \) of class \( C^{(1)} \) such that

\(\begin{cases} x(0) = x_0 \\ x'(0) = h \end{cases} \text{ and } g(x(t)) = g(x_0) + t Dg(x_0)h, \quad -t_0 < t < t_0. \quad (2.1)\)

Proof. Given \( \alpha \in \mathbb{R}^m \) and \( t \in \mathbb{R} \), define the function \( \gamma : \mathbb{R} \times \mathbb{R}^m \to \mathbb{R}^m \) as

\(\gamma(t, \alpha) \stackrel{\text{def}}{=} g \left( x_0 + \sum_{j=1}^m \alpha_j \nabla g_j(x_0) + th \right) - g(x_0) - t Dg(x_0)h. \quad (2.2)\)

Recall that

\( Dg(x_0)^\top \alpha = \sum_{j=1}^m \alpha_j \nabla g_j(x_0). \quad (2.3) \)

By construction, \( \gamma(0, 0) = 0 \) and

\( D_\alpha \gamma(t, \alpha) = Dg(x_0 + Dg(x_0)^\top \alpha + th) Dg(x_0)^\top, \quad D_t \gamma(0, 0) = Dg(x_0) Dg(x_0)^\top. \)

Finally, the matrix \( g'(x_0)g'(x_0)^\top \) associated with \( Dg(x_0)Dg(x_0)^\top \) is positive definite (and hence invertible and of maximal rank \( m \)),

\( g'(x_0)g'(x_0)^\top > 0, \)

since \( Dg(x_0) \) is surjective and hence \( Dg(x_0)^\top \) is injective. It can also be checked that \( (t, \alpha) \mapsto \gamma(t, \alpha) \) is of class \( C^{(1)} \).





### 定义

\[
G(t, \alpha) \stackrel{\text{def}}{=} (t, y(t, \alpha)). \quad (2.4)
\]

它是将 $\mathbb{R} \times \mathbb{R}^m$ 映射到自身的一个变换，使得

\[
G(0,0) = (0,0)
\]

其雅可比矩阵为

\[
G'(0,0) = \begin{bmatrix} 1 & 0 & \cdots & 0 \\ 0 & & & \\ \vdots & & Dg(x_0)Dg(x_0)^\top & \\ 0 & & & \end{bmatrix}.
\]

根据前面的考察，$G'(0,0)$ 是可逆的（因此是满秩的），且线性变换 $DG(0,0)$ 也是可逆的（因此是满射的）。所以，定理 1.1 的应用条件得到满足：

\[
\exists N = ]-\epsilon, \epsilon[, \epsilon > 0, \text{以及一个球 } V = B_r(0), r > 0
\]

使得 $G$ 有一个逆映射

\[
G^{-1} : G(N \times V) \to N \times V
\]

属于 $C^{(1)}$ 类，并且

\[
\forall (t, \alpha) \in N \times V, \quad G^{-1}(G(t, \alpha)) = (t, \alpha).
\]

由于

\[
G(0,0) = (0,0),
\]

则 $G(N \times V)$ 是 $(0,0)$ 的一个邻域。因此，对于所有满足 $|t| < \epsilon$ 的 $t$，

\[
\exists x(t) \in V \text{ 使得 } (t, \alpha(t)) = G^{-1}(t, 0) \text{ 且 } \alpha(0) = 0. \quad (2.5)
\]

由于 $G^{-1}$ 属于 $C^{(1)}$ 类，我们得出函数 $\alpha$ 从 $N$ 到 $\mathbb{R}^m$ 属于 $C^{(1)}$ 类。

### 定义

\[
x(t) \stackrel{\text{def}}{=} x_0 + Dg(x_0)^\top \alpha(t) + th \Rightarrow x(0) = x_0
\]

并注意 $x$ 从 $N$ 到 $\mathbb{R}^n$ 属于 $C^{(1)}$ 类。此外，

\[
x'(t) = Dg(x_0)^\top \alpha'(t) + h \Rightarrow x'(0) = Dg(x_0)^\top \alpha'(0) + h.
\]

我们还由 (2.5) 和 (2.4) 得到

\[
0 = y(t, \alpha(t)) = g(x(t)) - g(x_0) - t Dg(x_0)h
\]

这得出恒等式 (2.1)。此外，

\[
0 = \frac{d}{dt} y(t, \alpha(t)) = Dg(x(t))x'(t) - Dg(x_0)h = Dg(x(t))[Dg(x_0)^\top \alpha'(t) + h] - Dg(x_0)h = Dg(x(t))Dg(x_0)^\top \alpha'(t) + [Dg(x(t)) - Dg(x_0)]h.
\]

令 $t$ 趋于 0，我们得到

\[
0 = Dg(x_0)Dg(x_0)^\top \alpha'(0) \Rightarrow \alpha'(0) = 0 \Rightarrow x'(0) = h.
\]

## 附录 B. 习题答案

### 1 第 2 章习题

### 习题 10.1

设 \( f, g : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) 为在点 \( a \in \mathbb{R}^n \) 处下半连续（lsc）的两个函数。证明以下函数在 \( a \) 处下半连续：

(i) \( (f+g)(x) \stackrel{\text{def}}{=} f(x) + g(x) \) 以及 (ii) \( \forall \alpha \ge 0, (\alpha f)(x) \stackrel{\text{def}}{=} \alpha f(x) \).

答. (i) 要证明

\[
\forall h \in \mathbb{R} \text{ 使得 } h < (f+g)(a) = f(a) + g(a)
\]

存在 \( a \) 的一个邻域 \( V(a) \) 使得

\[
\forall x \in V(a), \quad h < (f+g)(x) = f(x) + g(x).
\]

考虑几种情况。

若 \( f(a) < +\infty \) 且 \( g(a) < +\infty \)，由于 \( f(a) + g(a) > h \)，取

\[
h_1 = f(a) - \frac{f(a) + g(a) - h}{2} < f(a)
\]

\[
h_2 = g(a) - \frac{f(a) + g(a) - h}{2} < g(a)
\]

使得 \( h_1 + h_2 = h \)。根据 \( f \) 和 \( g \) 在 \( a \) 处下半连续的假设，

\[
\exists V_1(a) \text{ 是 } a \text{ 的邻域，使得 } \forall x \in V_1(a), f(x) > h_1
\]

\[
\exists V_2(a) \text{ 是 } a \text{ 的邻域，使得 } \forall x \in V_2(a), g(x) > h_2.
\]

但 \( V(a) = V_1(a) \cap V_2(a) \) 也是 \( a \) 的一个邻域，并且

\[
\forall x \in V(a), \quad (f+g)(x) = f(x) + g(x) > h_1 + h_2 = h.
\]

这表明 \( (f+g) \) 在 \( a \) 处下半连续。

若 \( f(a) = +\infty \) 或 \( g(a) = +\infty \)。假设 \( f(a) = +\infty \)。由于 \( g : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \)，存在 \( h_1 \) 使得 \( h_1 < g(a) \)，并且由于 \( g \) 在 \( a \) 处下半连续，存在 \( V_g(a) \) 使得 \( \forall x \in V_g(a), h_1 < g(x) \)。

由于 \( h - h_1 \in \mathbb{R} \)，我们得到 \( h - h_1 < +\infty = f(a) \)。由于 \( f \) 在 \( a \) 处下半连续，存在 \( V_f(a) \) 使得 \( \forall x \in V_f(a), h - h_1 < f(x) \)。

因此，对于所有 \( x \in V_g(a) \cap V_f(a) \),

\[
h = (h - h_1) + h_1 < f(x) + g(x)
\]

且 \( f + g \) 在 \( a \) 处下半连续。

(ii) 若 \( h = 0 \)，按约定，\( (\alpha f)(x) = \alpha f(x) = 0 \) 对所有 \( x \in \mathbb{R}^n \) 成立。对于每个满足 \( h < \alpha f(a) = 0 \) 的 \( h \in \mathbb{R} \)，集合 \( V = \{x : h < \alpha f(x) = 0\} = \mathbb{R}^n \) 是 \( a \) 的一个邻域，且 \( \alpha f \) 在 \( a \) 处显然下半连续。对于 \( \alpha > 0 \)，令 \( h \in \mathbb{R} \) 使得 \( h < (\alpha f)(a) = \alpha f(a) \)。

那么 \( f(a) > h/\alpha \)。由于 \( f \) 在 \( a \) 处下半连续，存在 \( a \) 的一个邻域 \( V(a) \) 使得 \( \forall x \in V(a), h/\alpha < f(x) \Rightarrow \forall x \in V(a), h < \alpha f(x) = (\alpha f)(x) \)。

因此 \( \alpha f \) 在 \( a \) 处下半连续。

### 习题 10.2

给定 \( f : \mathbb{R}^n \to \mathbb{R} \)，证明 \( f \) 在 \( a \) 处连续当且仅当 \( f \) 在 \( a \) 处下半连续且上半连续。

答. (\(\Rightarrow\)) 根据 \( f : \mathbb{R}^n \to \mathbb{R} \) 的假设，我们有 \( f(a) \in \mathbb{R} \)。我们首先证明 \( f \) 在 \( a \) 处下半连续。令 \( h \) 使得 \( h < f(a) \)。取

\[
\varepsilon \stackrel{\text{def}}{=} \frac{f(a) - h}{2} > 0.
\]

根据连续性，存在 \( \delta > 0 \) 使得对于所有 \( x \)，若 \( \|x - a\| < \delta \)，则有 \( |f(x) - f(a)| < \varepsilon \)

\[
\Rightarrow f(a) - \varepsilon < f(x) \Rightarrow f(x) > f(a) - \varepsilon = \frac{f(a) + h}{2} > h.
\]

接下来，我们证明 \( f \) 在 \( a \) 处上半连续。对于所有满足 \( k > f(a) \) 的 \( k \)，取

\[
\varepsilon \stackrel{\text{def}}{=} \frac{k - f(a)}{2} > 0.
\]

根据连续性，存在 \( \delta > 0 \) 使得对于所有 \( x \)，若 \( \|x - a\| < \delta \)，则有 \( |f(x) - f(a)| < \varepsilon \)

\[
\Rightarrow f(x) < f(a) + \varepsilon \Rightarrow f(x) < f(a) + \varepsilon = \frac{f(a) + k}{2} < k.
\]

(\(\Leftarrow\)) 对于 \( \epsilon > 0 \)，取 \( h = f(a) - \epsilon < f(a) \) 和 \( k = f(a) + \epsilon > f(a) \)。那么，由于 \( f \) 在 \( a \) 处下半连续且上半连续，

\[
\exists V_1(a) \text{ 是 } a \text{ 的邻域，使得 } \forall x \in V_1(a), f(x) > f(a) - \epsilon
\]

\[
\exists V_2(a) \text{ 是 } a \text{ 的邻域，使得 } \forall x \in V_2(a), f(x) < f(a) + \epsilon.
\]

因此，\( V(a) = V_1(a) \cap V_2(a) \) 是 \( a \) 的一个邻域，并且

\[
\forall x \in \overline{V_1(a) \cap V_2(a)}, \, -\epsilon < f(x) - f(a) < \epsilon \implies |f(x) - f(a)| < \epsilon,
\]

这证明了 \( f \) 在 \( a \) 处的连续性。

### 习题 10.3

设 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) 和 \( g : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) 为在 \( a \) 处下半连续的两个函数。证明函数

\[
(f \wedge g)(x) \stackrel{\text{def}}{=} \inf \{f(x), g(x)\}
\]

在 \( a \) 处下半连续。

答. 取 \( h \in \mathbb{R} \) 使得

\[
h < (f \wedge g)(a) = \inf \{f(a), g(a)\}.
\]

则 \( h < f(a) \) 且 \( h < g(a) \)。由于 \( f \) 在 \( a \) 处下半连续且 \( g \) 在 \( a \) 处下半连续，

\[
\exists V_1, \text{ 是 } a \text{ 的一个邻域，使得 } \forall x \in V_1, h < f(x)
\]

\[
\exists V_2, \text{ 是 } a \text{ 的一个邻域，使得 } \forall x \in V_2, h < g(x)
\]

并且我们得到

\[
\forall x \in V = V_1 \cap V_2, \, (f \wedge g)(x) = \inf \{f(x), g(x)\} > h.
\]

由于 \( V = V_1 \cap V_2 \) 是 \( a \) 的一个邻域，\( (f \wedge g) \) 在 \( a \) 处下半连续。

### 习题 10.4

设 \( \{f_\alpha\}_{\alpha \in A}, f_\alpha : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) 为一个函数族，其中索引集 \( A \) 可能是无限的。其上包络定义为

\[
f(x) \stackrel{\text{def}}{=} \sup_{\alpha \in A} f_\alpha(x), x \in \mathbb{R}^n.
\]

如果对于每个 \( \alpha \in A \)，\( f_\alpha \) 在 \( x_0 \in \mathbb{R}^n \) 处下半连续，证明 \( f \) 在 \( x_0 \) 处下半连续。

答. 对于每个满足

\[
h < f(x_0) = \sup_{\alpha \in A} f_\alpha(x_0),
\]

的 \( h \in \mathbb{R} \)，根据上确界的定义，存在 \( \alpha_1 \in A \) 使得

\[
h < f_{\alpha_1}(x_0) \le f(x_0).
\]

但 \( f_{\alpha_1} \) 在 \( x_0 \) 处下半连续，并且存在 \( x_0 \) 的一个邻域 \( V \) 使得

\[
\forall x \in V, \ h < f_{\alpha_1}(x) \le \sup_{\alpha \in A} f_\alpha(x) = f(x) \Rightarrow f \text{ 在 } x_0 \text{ 处下半连续}.
\]

### 习题 10.5

考虑以下函数：

\[
f(x) \stackrel{\text{def}}{=} \begin{cases} 0, & \text{如果 } x \text{ 是有理数} \\ 1, & \text{如果 } x \text{ 是无理数.} \end{cases}
\]

证明 \( f \) 在每个有理数点处下半连续且不是上半连续；证明 \( f \) 在每个无理数点处上半连续且不是下半连续。

答：

设 \( \mathbb{Q} \) 为 \( \mathbb{R} \) 中的有理数集。

- (i) 在每个 \( a \in \mathbb{Q} \) 处，\( f(a) = 0 \)。令 \( h < f(a) = 0 \)。对于所有 \( y \in \mathbb{R} \)，\( f(y) \ge 0 > h \)，我们可以取 \( V(a) = \mathbb{R} \) 作为 \( a \) 的一个邻域。因此 \( f \) 在 \( \mathbb{Q} \) 的每个点处下半连续。由于无理数在 \( \mathbb{R} \) 中稠密，对于每个 \( \delta > 0 \)，\( B_\delta(a) \cap (\mathbb{R} \setminus \mathbb{Q}) \neq \varnothing \)，因此对于 \( b \in B_\delta(a) \cap (\mathbb{R} \setminus \mathbb{Q}) \)，我们有 \( |f(b) - f(a)| = 1 \)，其中 \( B_\delta(a) = ]a - \delta, a + \delta[ \)。因此，函数 \( f \) 在 \( a \) 处不连续，且由于 \( f \) 下半连续，它不是上半连续。

- (ii) 在每个 \( a \in \mathbb{R} \setminus \mathbb{Q} \) 处，\( f(a) = 1 \)。令 \( k > f(a) = 1 \)。在每个 \( y \in \mathbb{R} \) 处，\( f(y) \le 1 < k \)，我们可以取 \( V(a) = \mathbb{R} \) 作为 \( a \) 的一个邻域。因此 \( f \) 在 \( \mathbb{R} \setminus \mathbb{Q} \) 的每个点处上半连续。由于有理数在 \( \mathbb{R} \) 中稠密，对于所有 \( \delta > 0 \)，\( B_\delta(a) \cap \mathbb{Q} \neq \varnothing \)，因此对于 \( b \in B_\delta(a) \cap \mathbb{Q} \)，我们有 \( |f(b) - f(a)| = 1 \)，其中 \( B_\delta(a) = ]a - \delta, a + \delta[ \)。因此，函数 \( f \) 在 \( a \) 处不连续，且由于 \( f \) 上半连续，它不是下半连续。

### 习题 10.6

考虑一个下半连续函数 \( f : \mathbb{R}^n \to \mathbb{R} \)。在以下每种情况下，证明或给出反例。

- (i) 函数 \( f(x)^2 \) 在 \( \mathbb{R}^n \) 上是否下半连续？

- (ii) 函数 \( e^{f(x)} \) 在 \( \mathbb{R}^n \) 上是否下半连续？

- (iii) 函数 \( e^{-f(x)} \) 在 \( \mathbb{R}^n \) 上是否上半连续？

- (iv) 函数（这里 \( n = 1 \)）

\[
F(x) \stackrel{\text{def}}{=} \begin{cases} f(x), & \text{如果 } x \ge 0 \\ 0, & \text{如果 } x < 0 \end{cases}
\]

在 \( \mathbb{R} \) 上是否下半连续？




答。

(i) 不。事实上，只需考虑以下 lsc 函数 \( f : \mathbb{R} \to \mathbb{R} \)：

```
\( f(x) \stackrel{\text{def}}{=} \begin{cases} 0, & x \in \mathbb{R} \setminus \{0\} \\ -1, & x = 0 \end{cases} \)
```

其平方是 usc 但不是 lsc：

```
\( f(x)^2 \stackrel{\text{def}}{=} \begin{cases} 0, & x \in \mathbb{R} \setminus \{0\} \\ 1, & x = 0. \end{cases} \)
```

按定义，函数 \( f \) 在开集 \( \mathbb{R} \setminus \{0\} \) 上是常数；因此它在那里是连续的。在 \( x = 0 \) 处，对于所有 \( h < f(0) = -1 \)，我们有对于所有 \( x \in \mathbb{R} \)，\( h < -1 \le f(x) \)。选取邻域 \( V(0) = \mathbb{R} \)，\( f \) 在 0 处是 lsc。以类似方式，\( f(x)^2 \) 在开集 \( \mathbb{R} \setminus \{0\} \) 上是连续的。然而，它在 0 处不是 lsc，因为对于 \( h = 1/2 > -1 = f(0)^2 \)，我们有对于所有 \( x \neq 0 \)，\( h = 1/2 \neq 0 = f(x) \)。

(ii) 是的。要证明这一点，在每一点 \( x \in \mathbb{R}^n \) 和对于所有 \( k > e^{-f(x)} \)，存在 \( x \) 的一个邻域 \( V(x) \)，使得对于所有 \( y \in V(x) \)，\( k > e^{-f(y)} \)。由于函数 log 是严格单调递增的，且 \( k > e^{-f(x)} > 0 \)，我们得到 \( \log k > -f(x) \) 或 \( -\log k < f(x) \)。由于 \( f \) 在 \( x \) 处是 lsc，存在 \( x \) 的一个邻域 \( V(x) \)，使得

```
\( \forall y \in V(x), \quad -\log k < f(y). \)
```

如上所述，\( \log k > -f(y) \)，并且，由于指数函数 \( t \mapsto e^t : \mathbb{R} \to \mathbb{R} \) 是严格单调递增的，顺便提一下，我们得到

```
\( \forall y \in V(x), \quad k = e^{\log k} > e^{-f(x)} \)
```

并且，按定义，\( e^{-f(x)} \) 在 x 处是 usc。

(iii) 定义 \( F(x) = e^{-f(x)} \) 并注意 \( F(x) > 0 \)。在每一点 \( a \in \mathbb{R}^n \)，

```
\( \forall k \text{ such that } k > F(a) \implies \log k > \log F(a) = -f(a), \)
```

因为 log 函数是严格递增的。由于 \( -f \) 是 usc，存在一个邻域 \( V(a) \)，使得

```
\( \forall x \in V(a), \quad \log k > \log F(x) = -f(x) \implies k > F(x), \)
```

因为指数函数 \( x \mapsto e^x \) 也是严格递增的。因此，\( F \) 在 \( a \) 处是 usc。

(iv) 按定义，函数 \( F \) 在 \( \mathbb{R} \setminus \{0\} \) 上是 lsc。由于 \( F(0) = f(0) \)，它在 \( x = 0 \) 处是 lsc 当且仅当 \( f(0) \le 0 \)。

## Exercise 10.7

考虑函数

```
\( f(x) = |x|^{17} - x + 3x^2, \quad x \in \mathbb{R}. \)
```

- (i) 在 \( \mathbb{R} \) 中是否存在 \( f \) 的极小点？如果是，请提供证明的要素。

- (ii) 假设 \( f \) 在 \( \mathbb{R} \) 上有极小点，证明它们是正的或零的（\( x \ge 0 \)）。

答。(i) \( f \) 在 \( \mathbb{R} \) 上的极小点的存在。首先，\( f \) 是连续的：

| 条件 | 表达式 |
| :--- | :--- |
| \( x < 0 \) | \( f(x) = \text{多项式之和} \) |
| \( x > 0 \) | \( f(x) = \text{多项式之和} \) |
| 当 \( x = 0 \) 时 | \( \lim_{x \to 0^+} f(x) = 0 = f(0) = 0 = \lim_{x \to 0^-} f(x) \) |

其次，\( \mathbb{R} \) 是闭集。最后，\( f \) 在无穷处具有增长性质：

\( \frac{f(x)}{|x|} = \frac{|x|^{17} - x + 3x^2}{|x|} \ge |x|^{16} - 1 + 3|x| \to +\infty \text{ 当 } |x| \to +\infty \)。

因此，\( f \) 具有有界下截集。根据第 2 章定理 5.3(i)，

\( \exists a \in \mathbb{R} \text{ 使得 } f(a) = \inf_{x \in \mathbb{R}} f(x) \)。

- (ii) 极小点 \( x^* \) 满足 \( x^* \ge 0 \)。如果 \( x^* < 0 \)，则

\( f(x^*) = |x^*|^{17} - x^* + 3|x^*|^2 = |x^*|^{17} + |x^*| + 3|x^*|^2 > 0 \)。

但 \( f(0) = 0 \)，这与 \( f \) 在 \( x = x^* \) 处的极小性矛盾。由于全局极小点确实存在，我们必然有 \( x^* \ge 0 \)。

另一种证明。对于每个 \( x < 0 \)，

\( f(-x) = |-x|^{17} - (-x) + 3(-x)^2 = |x|^{17} + x + 3x^2 = f(x) + 2x < f(x) \)。

对于每个点 \( x < 0 \)，关联点 \( -x > 0 \)，使得 \( f(-x) < f(x) \)。因此，没有一点 \( x < 0 \) 可以是全局极小点，必然有 \( x^* \ge 0 \)。\(\square\)

## Exercise 10.8

设 \( A \) 是一个 \( n \times n \) 矩阵，\( b \) 是 \( \mathbb{R}^n \) 中的一个向量。定义函数

\( f(x) \stackrel{\text{def}}{=} \frac{1}{2} A x \cdot x + b \cdot x, \quad x \in \mathbb{R}^n \)。

- (i) 给出 \( A \) 和 \( b \) 的必要且充分条件，使得 \( f \) 在 \( \mathbb{R}^n \) 上是凸的。

- (ii) 给出 \( A \) 和 \( b \) 的必要且充分条件，使得 \( f \) 在 \( \mathbb{R}^n \) 上有唯一的极小点。

- (iii) 给出 \( A \) 和 \( b \) 的必要且充分条件，使得 \( f \) 在 \( \mathbb{R}^n \) 上有极小点。

- (iv) 与以下矩阵 \( A \) 和向量 \( b \) 关联的函数 \( f \) 是否在 \( \mathbb{R}^2 \) 上是凸的：
  - \( A = \begin{bmatrix} 3 & 1 \\ -1 & 2 \end{bmatrix}, b = \begin{bmatrix} -2 \\ 1 \end{bmatrix} \text{ 和 } A = \begin{bmatrix} 2 & 4 \\ 4 & 1 \end{bmatrix}, b = \begin{bmatrix} -1 \\ 1 \end{bmatrix} \)？

答。首先注意，矩阵 \( A \) 可以被其对称化矩阵 \( (A + A^\top)/2 \) 替换而不改变函数 \( f \)。因此，为了证明的目的，可以假设 \( A \) 是对称的。

(i) 按定义，\( f \) 是凸的，当且仅当对于所有 \(\lambda \in [0, 1]\) 和所有 \( x, y \in \mathbb{R}^n \)，

\(f(\lambda x + (1-\lambda)y) - \lambda f(x) - (1-\lambda)f(y) \le 0.\)

由于项 \( b \cdot x \) 关于变量 \( x \) 是线性的，它消失了，\( f \) 上的条件等价于 \( A \) 上的以下条件：

\(f(\lambda x + (1-\lambda)y) - \lambda f(x) - (1-\lambda)f(y)\)
\(= A(\lambda x + (1-\lambda)y) \cdot (\lambda x + (1-\lambda)y) - \lambda(Ax) \cdot x - (1-\lambda)(Ay) \cdot y\)
\(= (\lambda^2 - \lambda)Ax \cdot x + [(1-\lambda)^2 - (1-\lambda)]Ay \cdot y + 2\lambda(1-\lambda)Ax \cdot y\)
\(= -\lambda(1-\lambda)[Ax \cdot x + Ay \cdot y - 2Ax \cdot y]\)
\(= -\lambda(1-\lambda)A(x-y) \cdot (x-y) \le 0.\)

由于不等式

\(-\lambda(1-\lambda)A(x-y) \cdot (x-y) \le 0\)

必须对所有 \(\lambda \in [0, 1]\) 和所有 \( x, y \in \mathbb{R}^n \) 成立。取 \(\lambda = 1/2\) 和 \( y = 0 \)，我们得到

\(\forall x \in \mathbb{R}^n, \quad Ax \cdot x \ge 0\)

且 \( A \ge 0 \) 是半正定的。线性项 \( b \cdot x \) 上没有条件。反之，如果 \( A \ge 0 \) 是半正定的，那么，根据前面的计算，

\(f(\lambda x + (1-\lambda)y) - \lambda f(x) - (1-\lambda)f(y) = -\lambda(1-\lambda)A(x-y) \cdot (x-y) \le 0\)

且 \( f \) 是凸的。

(ii) 如果存在唯一极小点 \(\hat{x}\)，那么

\(\forall x \neq \hat{x}, \quad 0 < f(x) - f(\hat{x})\)
\(= \frac{1}{2} [Ax \cdot x - A\hat{x} \cdot \hat{x}] + b \cdot (x - \hat{x})\)
\(= A \frac{x + \hat{x}}{2} \cdot (x - \hat{x}) + b \cdot (x - \hat{x}).\)

关联与 \( h \neq 0 \) 的点 \( x = \hat{x} \pm 2h \neq \hat{x} \)：

\(0 < A(\hat{x} + h) \cdot (+2h) + b \cdot (+2h) = 2Ah \cdot h + 2 [A\hat{x} \cdot h + b \cdot h]\)
\(0 < A(\hat{x} - h) \cdot (-2h) + b \cdot (-2h) = 2Ah \cdot h - 2 [A\hat{x} \cdot h + b \cdot h].\)

将两个不等式相加，我们得到

\(\forall h \neq 0, \quad Ah \cdot h > 0\)

且 \( A \) 是正定的。反之，\( f \) 是连续的，因为它是多项式，\( \mathbb{R}^n \) 是闭集。此外，\( f \) 在无穷处具有增长性质，因为根据第 2 章引理 5.1，存在 \( \alpha > 0 \) 使得 \( Ax \cdot x \ge \alpha \|x\|^2 \)：

\(\frac{f(x)}{\|x\|} \ge \frac{\alpha}{2} \|x\| - \|b\| \to \infty \text{ 当 } \|x\| \to \infty.\)

因此，根据第 2 章定理 5.3(i)，存在极小点。至于唯一性，只需观察根据部分 (i)，\( f \) 不仅是凸的，而且是严格凸的，因为根据前面的计算，对于所有 \( \lambda \in ]0, 1[\) 和 \( x \neq y \)，

\( f(\lambda x + (1-\lambda)y) - \lambda f(x) - (1-\lambda)f(y) = -\lambda(1-\lambda)A(x-y) \cdot (x-y) < 0. \)

- (iii) 如果存在极小点 \( \hat{x} \)，那么

\(\forall x, \quad 0 \le f(x) - f(\hat{x}) = A \frac{x + \hat{x}}{2} \cdot (x - \hat{x}) + b \cdot (x - \hat{x}).\)

关联与 \( h \in \mathbb{R}^n \) 的点 \( x = \hat{x} \pm 2h \)。

\(\begin{aligned} 0 &\le 2Ah \cdot h + 2(A\hat{x} + b) \cdot h \\ 0 &\le 2Ah \cdot h - 2(A\hat{x} + b) \cdot h \end{aligned}\)

将两个不等式相加，我们得到

\(\forall h, \quad Ah \cdot h \ge 0\)

且 \( A \) 是半正定的。再次使用 \( x = \hat{x} \pm 2h \) 和 \( t > 0 \)，将两个表达式除以 \( 2t \)：

\(\begin{aligned} 0 &< A(\hat{x} + th) \cdot (+h) + b \cdot (+h) \\ 0 &< A(\hat{x} - th) \cdot (-h) + b \cdot (-h) \end{aligned}\)

当 \( t \) 趋于 0 时，

\(\forall h \in \mathbb{R}^n, \quad 0 \le \pm (A\hat{x} + b) \cdot h \implies A\hat{x} + b = 0.\)

反之，假设 \( A \ge 0 \) 且存在 \( \hat{x} \) 使得 \( A\hat{x} + b = 0 \)。根据部分 (ii) 的计算，对于所有 \( x \)，

\(\begin{aligned} f(x) - f(\hat{x}) &= A \frac{x + \hat{x}}{2} \cdot (x - \hat{x}) + b \cdot (x - \hat{x}) \\ &= (A\hat{x} + b) \cdot (x - \hat{x}) + \frac{1}{2} A(x - \hat{x}) \cdot (x - \hat{x}) \ge 0 \end{aligned}\)

且 \( \hat{x} \) 是 \( f \) 的一个极小点。

- (iv) 为了证明 \( f \) 的凸性，使用 \( A \) 的对称化矩阵：

\( A = \begin{bmatrix} 3 & 1 \\ -1 & 2 \end{bmatrix}, \quad \frac{A + A^T}{2} = \begin{bmatrix} 3 & 0 \\ 0 & 2 \end{bmatrix} > 0. \)




那么 $f$ 是凸的，甚至是严格凸的。至于第二种情况，由于对称化矩阵
$$
A = \begin{bmatrix} 2 & 4 \\ 4 & 1 \end{bmatrix}, \quad \frac{A + A^T}{2} = \begin{bmatrix} 2 & 4 \\ 4 & 1 \end{bmatrix}
$$

不是对角矩阵，考虑二次型
$$
\frac{A + A^T}{2} \cdot v = 2v_1^2 + 8v_1v_2 + v_2^2
$$
$$
= (v_2 + 4v_1)^2 - 16v_1^2 + 2v_1^2
$$
$$
= (v_2 + 4v_1)^2 - 14v_1^2
$$

当 $v_2 + 4v_1 = 0$ 且 $v_1 \neq 0$ 时，$\frac{A+A^T}{2} \nsucccurlyeq 0$，（只需取 $v_1 = 1$ 和 $v_2 = -4$ 即可）。因此，相关函数 $f$ 不是凸的。$\square$

## 练习 10.9

设 $A$ 是一个对称的 $n \times n$ 正定矩阵，$b$ 是 $\mathbb{R}^n$ 中的一个向量。证明函数
$$
f(x) \stackrel{\text{def}}{=} \frac{1}{2} A x \cdot x + b \cdot x, \quad x \in \mathbb{R}^n
$$
在 $\mathbb{R}^n$ 上是强凸的。

答。由于 $A$ 是正定的，根据第 2 章引理 5.1，存在 $\alpha > 0$ 使得对所有 $v \in \mathbb{R}^n$，$Av \cdot v \ge \alpha \|v\|^2$。函数 $f$ 根据前一练习的第 (i) 部分是凸的。此外，根据前一次计算，取 $\lambda = 1/2$，
$$
f\left(\frac{x+y}{2}\right) - \frac{1}{2}f(x) - \frac{1}{2}f(y) = -\frac{1}{4} A(x-y) \cdot (x-y) \le -\frac{\alpha}{4} \|x-y\|^2
$$
且 $f$ 是强凸的。$\square$

## 练习 10.10

求并证明以下函数的 Fenchel–Legendre 变换：(i) $f(x) = a \cdot x + b$，
$$
f^*(x^*) = \begin{cases} -b, & \text{若 } x^* = a \\ +\infty, & \text{若 } x^* \neq a \end{cases} \quad \text{且} \quad f^{**}(x) = a \cdot x + b = f(x);
$$
以及 (ii) $f(x) = \|x\|$，
$$
f^*(x^*) = \begin{cases} 0, & \text{若 } \|x^*\| \le 1 \\ +\infty, & \text{若 } \|x^*\| > 1 \end{cases} \quad \text{且} \quad f^{**}(x) = \|x\| = f(x).
$$

答。(i) 给定 $x^*$ 和 $x$，
$$
x^* \cdot x - (a \cdot x + b) = (x^* - a) \cdot x - b
$$
$$
\Rightarrow f^*(x^*) = \sup_{x \in \mathbb{R}^n} x^* \cdot x - (a \cdot x + b) = \begin{cases} -b, & \text{若 } x^* = a \\ +\infty, & \text{若 } x^* \neq a. \end{cases}
$$

于是
$$
x \cdot x^* - f^*(x^*) = \begin{cases} x \cdot a + b, & \text{若 } x^* = a \\ -\infty, & \text{若 } x^* \neq a. \end{cases}
$$
$$
\Rightarrow f^{**}(x) = \sup_{x^* \in \mathbb{R}^n} x \cdot x^* - f^*(x^*) = x \cdot a + b.
$$

(ii) 对于 $f(x) = \|x\|$ 和 $x^*$，考虑表达式 $x^* \cdot x - \|x\|$。当 $\|x^*\| \le 1$ 时，
$$
x^* \cdot x - \|x\| \le \|x^*\| \|x\| - \|x\| \le \|x\| - \|x\| = 0 \Rightarrow \sup_{x \in \mathbb{R}^n} x^* \cdot x - \|x\| \le 0
$$

且 $x^* = x/\|x\|$ 取得最大值 0。若 $\|x^*\| > 1$，选取序列 $x_n = n x^*/\|x^*\|$：
$$
x^* \cdot x_n - \|x_n\| = x^* \cdot n \frac{x^*}{\|x^*\|} - n = n (\|x^*\| - 1) \to +\infty
$$
$$
\Rightarrow f^*(x^*) = \sup_{x \in \mathbb{R}^n} x^* \cdot x - \|x\| = +\infty
$$
$$
\Rightarrow f^*(x^*) = \begin{cases} 0, & \text{若 } \|x^*\| \le 1 \\ +\infty, & \text{若 } \|x^*\| > 1. \end{cases}
$$

于是，
$$
f^{**}(x) = x \cdot x^* - f^*(x^*) = \begin{cases} x \cdot x^*, & \text{若 } \|x^*\| \le 1 \\ -\infty, & \text{若 } \|x^*\| > 1 \end{cases}
$$
$$
f^{**}(x) = \sup_{x^* \in \mathbb{R}^n} x \cdot x^* - f^*(x^*) = \sup_{x \in \mathbb{R}^n, \|x^*\| \le 1} x \cdot x^* = \|x\| = f(x).
$$

## 练习 10.11

考虑函数
$$
f(x) \stackrel{\text{def}}{=} \frac{1}{2} A x \cdot x + b \cdot x,
$$
其中 $A$ 是一个 $n \times n$ 对称矩阵，$b \in \mathbb{R}^n$。求并证明当 $A$ 为 (i) 正定和 (ii) 半正定时的 Fenchel–Legendre 变换。

答。(i) 按定义，
$$
f^*(x^*) = \sup_{x \in \mathbb{R}^n} x^* \cdot x - \left( \frac{1}{2} A x \cdot x + b \cdot x \right) = - \inf_{x \in \mathbb{R}^n} \left( \frac{1}{2} A x \cdot x + (b - x^*) \cdot x \right).
$$

对于 $A > 0$，我们在第 2 章练习 10.8(ii) 和 (iii) 中已证明，存在唯一解 $\hat{x}$ 满足方程 $A\hat{x} + b - x^* = 0$。由于 $A$ 可逆，$\hat{x} = -A^{-1}(b - x^*)$，且
$$
f^*(x^*) = \frac{1}{2} A^{-1}(x^* - b) \cdot (x^* - b).
$$

(ii) 若 $A \ge 0$，我们在练习 10.8(ii) 中已看到，$\hat{x}$ 为极小点的充要条件是 $\hat{x}$ 满足方程 $A\hat{x} + b - x^* = 0$，即属于集合
$$
A^{-1}(x^* - b) \stackrel{\text{def}}{=} \{z \in \mathbb{R}^n : Az + b - x^* = 0\}.
$$

因此，对所有形式为 $x^* = Ay + b$ 的 $x^*$，
$$
\inf_{x \in \mathbb{R}^n} \left( \frac{1}{2} A x \cdot x + (b - x^*) \cdot x \right) = -\frac{1}{2} (Ay) \cdot y, \quad \forall y \in \mathbb{R}^n
$$
$$
\Rightarrow f^*(Ay + b) = \frac{1}{2} (Ay) \cdot y, \quad \forall y \in \mathbb{R}^n.
$$

不难看出该函数定义良好。事实上，若存在 $y_1$ 和 $y_2$ 使得 $Ay_1 + b = x^* = Ay_2 + b$，则 $Ay_1 = Ay_2$，且由 $A$ 的对称性，
$$
f^*(Ay_1 + b) = \frac{1}{2} (Ay_1) \cdot y_1 = \frac{1}{2} (Ay_2) \cdot y_1 = \frac{1}{2} y_2 \cdot Ay_1 = \frac{1}{2} y_2 \cdot Ay_2 = f^*(Ay_2 + b).
$$

若 $A^{-1}(x^* - b) = \varnothing$，即 $b - x^* \notin \text{Im } A = [\text{Ker } A^\top]^\perp = [\text{Ker } A]^\perp$，令 $p$ 为 $b - x^*$ 在线性子空间 Ker A 上的投影，它是极小化问题
$$
\inf_{z \in \text{Ker } A} \|z - (b - x^*)\|^2
$$
的一个解。

解的存在性源于该函数连续且在无穷远处具有增长性质，且 $U = \text{Ker } A$ 是闭集。极小点 $p \in \text{Ker } A$ 是唯一的，因为该函数在凸集 Ker A 上是严格凸的。此外，对所有 $z \in \text{Ker } A$，
$$
0 \le \|z - (b - x^*)\|^2 - \|p - (b - x^*)\|^2 = (z + p - 2(b - x^*)) \cdot (z - p).
$$

将上述不等式中代入 $z = p \pm th$，其中 $t > 0$ 且 $h \in \text{Ker } A$，两边除以 $t$，
$$
0 \le 2(p \pm th - (b - x^*)) \cdot (\pm h).
$$

当 $t \to 0$ 时，
$$
0 \le \pm (p - (b - x^*)) \cdot h \Rightarrow \forall h \in \text{Ker } A, \quad (p - (b - x^*)) \cdot h = 0. \quad (1.1)
$$

由于 $b - x^* \notin [\text{Ker } A]^\perp$，上述不等式得出 $p \neq 0$。现在，选取序列 $x_n = -np$，此时 $Ax_n = -nAp = 0$。由恒等式 (1.1) 取 $h = p$，得
$$
\frac{1}{2} A x_n \cdot x_n + (b - x^*) \cdot x_n = -n(b - x^*) \cdot p = -n \|p\|^2 \to -\infty
$$
$$
\Rightarrow \inf_{x \in \mathbb{R}^n} \left( \frac{1}{2} A x \cdot x + (b - x^*) \cdot x \right) = -\infty.
$$

我们得出结论，
$$
f^*(x^*) = - \inf_{x \in \mathbb{R}^n} \left( \frac{1}{2} A x \cdot x + (b - x^*) \cdot x \right) = +\infty
$$

对所有满足 $A^{-1}(x^* - b) = \varnothing$ 的 $x^*$ 成立。

总结，
$$
f^*(Ay + b) = \frac{1}{2} (Ay) \cdot y, \quad \forall y \in \mathbb{R}^n
$$
$$
f^*(x^*) = +\infty, \quad \forall x^* \notin \text{Im } A + b.
$$

对于二重变换，
$$
f^{**}(x) = \sup_{x^* \in \mathbb{R}^n} x \cdot x^* - f^*(x^*) = \sup_{y \in \mathbb{R}^n} x \cdot (Ay + b) - \frac{1}{2} (Ay) \cdot y = \frac{1}{2} (Ax) \cdot x + b \cdot x.
$$

## 练习 10.12

两个正规函数 $f, g : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ 的下卷积定义为
$$
(f \square g)(x) \stackrel{\text{def}}{=} \inf_{y \in \mathbb{R}^n} [f(x-y) + g(y)]. \tag{1.2}
$$

- (i) 求 $f \square g$ 的 Fenchel–Legendre 变换。
- (ii) 证明若 $f$ 和 $g$ 都是凸的，则 $f \square g$ 是凸的。
- (iii) 计算 $f(x) = \|x\|_{\mathbb{R}^n}$ 与 $g = I_U$（非空集合 $U \subset \mathbb{R}^n$ 的指示函数）的 $f \square g$。

答。(i) 这只是重写问题。确实，
$$
(f \square g)^*(x^*) \stackrel{\text{def}}{=} \sup_x \left( x^* \cdot x - \inf_y [f(x-y) + g(y)] \right)
$$
$$
= \sup_x \sup_y [x^* \cdot x - f(x-y) - g(y)]
$$
$$
= \sup_x \sup_y [x^* \cdot (x-y) - f(x-y) + x^* \cdot y - g(y)]
$$
$$
= \sup_y \left( x^* \cdot y - g(y) + \sup_x [x^* \cdot (x-y) - f(x-y)] \right)
$$
$$
= \sup_y \left( x^* \cdot y - g(y) + \sup_x [x^* \cdot x - f(x)] \right) = g^*(x^*) + f^*(x^*).
$$




- (ii) 对于偶 $(x, \xi)$，$\lambda \in ]0, 1[$，以及偶 $(y, \eta)$，

$(f \square g)(\lambda x + (1 - \lambda)\xi) \le f(\lambda x + (1 - \lambda)\xi - (\lambda y + (1 - \lambda)\eta)) + g(\lambda y + (1 - \lambda)\eta) \le f(\lambda(x-y) + (1-\lambda)(\xi-\eta)) + g(\lambda y + (1 - \lambda)\eta) \le \lambda f(x - y) + (1 - \lambda)f(\xi - \eta) + \lambda g(y) + (1 - \lambda)g(\eta) \le \lambda [f(x - y) + g(y)] + (1 - \lambda)[f(\xi - \eta) + g(\eta)] \le \lambda \inf_y [f(x - y) + g(y)] + (1 - \lambda) \inf_\eta [f(\xi - \eta) + g(\eta)] = \lambda (f \square g)(x) + (1 - \lambda)(f \square g)(\xi)$.

- (iii) 计算

$\inf_{y \in \mathbb{R}^n} (\|x - y\| - I_U(y)) = \inf_{y \in U} \|x - y\| = d_U(x)$,

其中 $d_U(x)$ 是从 $x$ 到 $U$ 的距离函数。现在

$I_U^*(x^*) = \sup_{x \in U} x^* \cdot x$

且对于范数 $n(x) = \|x\|$。

$n^*(x^*) = \sup_x x^* \cdot x - \|x\| \le (\|x^*\| - 1) \|x\| \Rightarrow n^*(x^*) = \begin{cases} 0, & \text{if } \|x^*\| \le 1 \\ +\infty, & \text{if } \|x^*\| > 1 \end{cases} = I_{\overline{B_1(0)}}(x^*) \Rightarrow (n \square I_U)^*(x^*) = \sup_{x \in U} x^* \cdot x + I_{\overline{B_1(0)}}(x^*)$.

### 练习 10.13

- (i) 设 $B : \mathbb{R}^n \to \mathbb{R}^m$ 为线性映射，$f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$，并定义 _边际值函数_

$(Bf)(y) \stackrel{\text{def}}{=} \begin{cases} \inf_{x \in \mathbb{R}^n} \{ f(x) : Bx = y \}, & \text{if } y \in \text{Im } B \\ +\infty, & \text{if } y \notin \text{Im } B. \end{cases}$ (1.3)

证明 $(Bf)^* = f^* \circ B^\top$，并且若 $f$ 为凸函数，则 $Bf$ 和 $(Bf)^*$ 均为凸函数。

- (ii) 设 $A : \mathbb{R}^m \to \mathbb{R}^n$ 为线性映射，$g : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$。证明

$(g^{**} \circ A)^* = (A^\top g^*)^{**}$

且当 $g$ 为凸函数时，得到公式

$(cl \ g \circ A)^* = cl (A^\top g^*)$

（参见 R. T. ROCKAFELLAR [1, p. 38, Thm. 16.1, p. 142]。）

**答案。** (i) 按定义，\( Bf : \mathbb{R}^m \to \mathbb{R} \) 且对于 \( y^* \in \mathbb{R}^m \),
\[
\begin{aligned}
(Bf)^*(y^*) &= \sup_{y \in \mathbb{R}^m} \begin{cases} y^* \cdot y - \inf_{x \in \mathbb{R}^n} \{f(x) : Bx = y\}, & \text{if } y \in \text{Im } B \\ y^* \cdot y - \infty, & \text{if } y \notin \text{Im } B \end{cases} \\
&= \sup_{y \in \text{Im } B} \left( y^* \cdot y - \inf_{x \in \mathbb{R}^n, Bx = y} f(x) \right) \\
&= \sup_{y \in \text{Im } B} \sup_{x \in \mathbb{R}^n, Bx = y} (y^* \cdot y - f(x)) = \sup_{x \in \mathbb{R}^n} \sup_{y \in \text{Im } B, y = Bx} (y^* \cdot Bx - f(x)) \\
&= \sup_{x \in \mathbb{R}^n} \left( B^\top y^* \cdot x - f(x) \right) = f^*(B^\top y^*) = (f^* \circ B^\top)(y^*).
\end{aligned}
\]

假设 $f$ 为凸函数。设 $y_1, y_2 \in \text{Im } B$ 且 $x_1, x_2 \in \mathbb{R}^n$ 满足 $Bx_1 = y_1$ 和 $Bx_2 = y_2$。对所有 $\lambda \in ]0, 1[$，$B(\lambda x_1 + (1 - \lambda)x_2) = \lambda Bx_1 + (1 - \lambda)Bx_2 = \lambda y_1 + (1 - \lambda)y_2$ 且
\[
\begin{aligned}
(Bf)(\lambda y_1 + (1 - \lambda)y_2) \le f(\lambda x_1 + (1 - \lambda)x_2) \le \lambda f(x_1) + (1 - \lambda)f(x_2) \\
(Bf)(\lambda y_1 + (1 - \lambda)y_2) \le \inf_{x \in \mathbb{R}^n, Bx_1=y_1} f(x) + (1 - \lambda) \inf_{x \in \mathbb{R}^n, Bx_2=y_2} f(x_2)
\end{aligned}
\]

且 $Bf$ 在线性子空间 $\text{Im } B$ 上为凸函数。由于 $Bf$ 在外部取 $+\infty$，故 $Bf$ 在 $\mathbb{R}^m$ 上为凸函数。

(iii) 对于 $g : \mathbb{R}^n \to \mathbb{R}$ 和 $A : \mathbb{R}^m \to \mathbb{R}^n$，$g \circ A : \mathbb{R}^m \to \mathbb{R}$，快速计算得出
\[
(g \circ A)^*(y^*) = \sup_{y \in \mathbb{R}^n} \{y^* \cdot y - g(Ay)\},
\]
\[
(A^\top g^*)(y^*) = \begin{cases} \inf_{x \in \mathbb{R}^n} \{g^*(x) : A^\top x = y^*\}, & \text{if } y^* \in \text{Im } A^\top \\ +\infty, & \text{if } y^* \notin \text{Im } A^\top. \end{cases}
\]

一般来说，$(g \circ A)^* \neq A^\top g^*$。通过在部分 (i) 中代入 $f = g^*$ 和 $B = A^\top$，$A^\top g^*$ 为凸函数且
\[
\begin{aligned}
(g^{**} \circ A) = (g^*)^* \circ (A^\top)^\top &= (A^\top g^*)^* \\
\Rightarrow (g^{**} \circ A)^* &= \left[ (g^*)^* \circ (A^\top)^\top \right]^* = (A^\top g^*)^{**}.
\end{aligned}
\]

若 $g$ 为凸函数，则 $g^{**} = cl \ g$ 且 $(A^\top g^*)^{**} = cl (A^\top g^*)$，由此得出 R. T. ROCKAFELLAR [1, p. 38, Thm. 16.1, p. 142] 的公式：
\[
(cl \ g \circ A)^* = cl (A^\top g^*).
\]

## 2 第 3 章练习

### 练习 7.1

证明函数（参见第 3 章图 3.10）

\( f(x, y) \stackrel{\text{def}}{=} \left\{ \begin{array}{ l l } \frac{xy^2}{x^2 + y^4}, & \text{if } x \neq 0 \\ 0, & \text{if } x = 0 \end{array} \right. \)

在 $(x, y) = (0, 0)$ 处方向可微，但在 $(x, y) = (0, 0)$ 处既不是 Gateaux 可微也不是连续。注意以下性质：

\( x < 0 \Rightarrow f(x, y) \le 0 \quad \text{and} \quad x > 0 \Rightarrow f(x, y) \ge 0 \quad f(-x, -y) = -f(x, y) \quad \text{and} \quad f(x, -y) = f(x, y) \)

**答案。** 按定义，

\( f(x_1, x_2) = \frac{x_1 x_2^2}{x_1^2 + x_2^4} \text{ if } x_1 \neq 0, \quad f(0, x_2) = 0 \)

且对于所有 $t \neq 0$，微分商由下式给出

\( g(t) = \frac{f(tv) - f(0)}{t} = \left\{ \begin{array}{ l l } 0, & \text{if } v_1 = 0 \\ \frac{tv_1(tv_2)^2 / t}{(tv_1)^2 + (tv_2)^4}, & \text{if } v_1 \neq 0. \end{array} \right. \)

因此，

\( df(0; v) = 0 \text{ if } v_1 = 0. \)

若 $v_1 \neq 0$，

\( g(t) = \frac{v_1 v_2^2}{v_1^2 + t^2 v_2^4} \rightarrow \frac{v_2^2}{v_1} \text{ as } t \rightarrow 0 \Rightarrow df(0; v) = \frac{v_2^2}{v_1}. \)

函数 $f$ 在 $(0, 0)$ 处所有方向均可微。然而，它在 0 处不是 Gateaux 可微的，因为对于 $v_1 \neq 0$，

\( (v_1, v_2) \mapsto df(0, v) = v_2^2 / v_1 \)

不是线性的。

要证明 $f$ 在 $(0, 0)$ 处不连续，只需沿曲线 $x_1 = x_2^2$、$x_2 \neq 0$ 且 $x_2 \to 0$ 考察。事实上

\( f(x_2^2, x_2) = \frac{x_2^4}{x_2^4 + x_2^4} = \frac{1}{2} \neq 0 = f(0, 0). \)

### 练习 7.2

设 $A : \mathbb{R}^n \to \mathbb{R}^n$ 为线性映射（或一个 $n \times n$ 矩阵）且 $b \in \mathbb{R}^n$。定义

$f(x) \stackrel{\text{def}}{=} \frac{1}{2} (Ax) \cdot x + b \cdot x, \quad x \in \mathbb{R}^n.$

- (i) 计算 $df(x; v)$（或 $\nabla f(x)$）以及 $d^2 f(x; v; v)$（或 $Hf(x)$）。

- (ii) 给出关于 $A, b$ 使 $f$ 为凸函数的必要充分条件。

- (iii) 给出关于 $A, b$ 使 $f$ 为严格凸函数的必要充分条件。

- (iv) 与以下矩阵和向量关联的函数 $f$ 是否为凸函数？

- (a) $A = \begin{bmatrix} 3 & 1 \\ -1 & 2 \end{bmatrix}, b = \begin{bmatrix} -2 \\ -1 \end{bmatrix}$，以及 (b) $A = \begin{bmatrix} 2 & 4 \\ 4 & 1 \end{bmatrix}, b = \begin{bmatrix} 1 \\ 1 \end{bmatrix}$。

**答案。** (i) 计算 $f$ 的方向导数：对于 $t > 0$，

$q(t) = \frac{f(x+tv) - f(x)}{t}$

$= \left( \frac{1}{2} (A(x+tv) \cdot (x+tv) - (Ax) \cdot x) + [b \cdot (x+tv) - b \cdot x] \right) / t$

$= \frac{1}{2} (Ax \cdot x + Ax \cdot (tv) + A(tv) \cdot x + A(tv) \cdot (tv) - Ax \cdot x) / t + b \cdot v$

$= \frac{1}{2} (Ax \cdot v + Av \cdot x + t Av \cdot v) + b \cdot v$

且当 $t$ 趋于 0 时，

$df(x; v) = \frac{1}{2} (Ax \cdot v + Av \cdot x) + b \cdot v.$

不难看出映射

$v \mapsto df(x; v)$

是线性的，且若 $A^\top$ 表示 $A$ 的转置矩阵，

$A = (a_{ij}), \quad A^\top = (a_{ji}),$

则

$df(x; v) = \left( \frac{1}{2} (A + A^\top) x + b \right) \cdot v.$

因此，梯度为

$\nabla f(x) = \frac{1}{2} [A + A^\top] x + b.$

对于二阶半微分，考虑微分商

$p(t) \stackrel{\text{def}}{=} \frac{df(x+tw; v) - df(x; v)}{t}$ (2.1)

$= \frac{1}{t} \left\{ \left( \frac{1}{2} [A + A^\top] (x+tw) + b \right) \cdot v - \left( \frac{1}{2} [A + A^\top] x + b \right) \cdot v \right\}$ (2.2)

$= \left( \frac{1}{2} (A + A^\top) w \right) \cdot v$ (2.3)




且

d^2 f(x; v; w) = \left( \frac{1}{2} [A + A^\top] w \right) \cdot v.

黑森矩阵为

Hf(x) = \frac{1}{2} [A + A^\top].

因此，根据第3章第3.11定理的推论1，f在 R^n 上也是 C^{(2)} 类。

由于函数 f 是 C^{(2)}，我们可以使用第3章第2.6定理。由于 Hf 是常数矩阵，对于所有 x, y \in R^n，

f(y) = f(x) + \nabla f(x) \cdot (y - x) + \frac{1}{4} [A + A^\top] \cdot (y - x).

由此得出

f(y) - f(x) - \nabla f(x) \cdot (y - x) = \frac{1}{4} [A + A^\top] (y - x) \cdot (y - x).

根据第3章第4.1(ii)定理，

- f \text{ 是凸的} \iff \forall x, y \in \mathbb{R}^n, f(y) - f(x) - \nabla f(x) \cdot (y - x) \ge 0
- \iff \forall x, y \in \mathbb{R}^n, [A + A^\top] (y - x) \cdot (y - x) \ge 0
- \iff \forall y \in \mathbb{R}^n, [A + A^\top] y \cdot y \ge 0
- \iff [A + A^\top] \ge 0.

- (iii) 根据第3章第4.2(ii)定理，当且仅当对于所有 x \neq y，f 是严格凸的，

f(y) - f(x) - \nabla f(x) \cdot (y - x) > 0.

根据(ii)部分末尾的计算，这等价于 [A + A^\top] > 0.

- (iv) 检查 f 的凸性只需考虑 A + A^\top：

A = \begin{bmatrix} 3 & 1 \\ -1 & 2 \end{bmatrix}, \quad \frac{A + A^\top}{2} = \begin{bmatrix} 3 & 0 \\ 0 & 2 \end{bmatrix} > 0 \Rightarrow f \text{ 凸}.

对于第二个矩阵

A = \begin{bmatrix} 2 & 4 \\ 4 & 1 \end{bmatrix}, \quad \frac{A + A^\top}{2} = \begin{bmatrix} 2 & 4 \\ 4 & 1 \end{bmatrix}.

相关的双线性形式为

\frac{A + A^\top}{2} v \cdot v = 2v_1^2 + 8v_1v_2 + v_2^2 = (v_2 + 4v_1)^2 - 16v_1^2 + 2v_1^2 = (v_2 + 4v_1)^2 - 14v_1^2.

因此，当 v_2 + 4v_1 = 0 且 v_1 \neq 0 时，\frac{A + A^\top}{2} \ngeq 0（只需取 v_1 = 1 和 v_2 = -4 即可）。所以，相关函数 f 不是凸的。

## 练习 7.3

设 \( f(x) = |x|^n \)，其中 \( x \in \mathbb{R} \)，\( n \ge 1 \) 为整数。

- (i) 确定 \( f \) 在 \( \mathbb{R} \) 上可导的 \( n \) 的取值。

- (ii) 若存在，给出 \( f \) 在 \( x=0 \) 处的方向导数作为 \( n \ge 1 \) 的函数。否则，给出半微分。

- (iii) 确定 \( f \) 在 \( \mathbb{R} \) 上凸的 \( n \ge 1 \) 的取值。

答。(i) 函数 \( f \) 在 \( ]0, \infty[ \) 上是 \( C^{(\infty)} \) 类，即无限可导，且

\(\forall x > 0, f(x) = x^n, \frac{df}{dx}(x) = nx^{n-1}.\)

同样，\( f \) 在 \( ]-\infty, 0[ \) 上是 \( C^{(\infty)} \) 类，且

\(\forall x < 0, f(x) = (-x)^n, \frac{df}{dx}(x) = -n(-x)^{n-1}.\)

在 \( x=0 \) 处可能出现问题：确实商

\( q(t) = \frac{f(tv) - f(0)}{t} = \frac{|tv|^n}{t} = (\text{sign } t)|t|^{n-1}|v|^n. \)

对于 \( n \ge 2 \),

\(\lim_{t \to 0} q(t) = 0, \text{ 且 } v \mapsto df(0; v) = 0\)

是线性的，且 \( f \) 在 0 处是 Gateaux 可导的。对于 \( n=1 \)，差商的极限不存在，因为当 \( t \) 以正值或负值趋向 0 时，它趋向不同的值：

\(\lim_{t \to 0, t > 0} q(t) = |v|, \lim_{t \to 0, t < 0} q(t) = -|v|.\)

因此，对于 \( n=1 \)，\( f \) 在 0 处不是 Gateaux 可导的，更不用说 Fréchet 可导了。

由于在一维空间中导数和 Gateaux 微分重合，\( f \) 对于 \( n \ge 2 \) 在 \( \mathbb{R} \) 上处处可导，且

\(\frac{df}{dx}(x) = nx|x|^{n-2}, \forall x \in \mathbb{R}.\)

(ii) 根据部分 (i)，对于 \( n \ge 2 \)，对所有 \( x \in \mathbb{R} \),

\(\frac{df}{dx}(x) = \left\{ \begin{array}{ll} nx^{n-1}, & x \ge 0 \\ -n(-x)^{n-1}, & x < 0 \end{array} \right. = nx|x|^{n-2}.\)

对于 \( n=1 \)，在 \( x=0 \) 处的半微分为

\( df(0; v) = \lim_{t \to 0, t > 0} \frac{f(tv) - f(0)}{t} = \lim_{t \to 0, t > 0} \frac{|tv|}{t} = |v| \)

和

$df(x; v) = \begin{cases} \frac{x}{|x|}v, & \text{if } x \neq 0 \\ |v|, & \text{if } x = 0. \end{cases}$

(iii) 对于 \(n=1\)，\(f(x) = |x|\)。由于 \(f\) 在 0 处不可导，使用凸函数的定义：

\(\forall x, y \in \mathbb{R}, \forall \lambda \in [0, 1], \quad |\lambda x + (1 - \lambda)y| \leq |\lambda x| + |(1 - \lambda)y| = \lambda|x| + (1 - \lambda)|y|.\)

对于 \(n=2\),

\(f(x) = x^2, \quad \frac{df}{dx}(x) = 2x \text{ 且 } \frac{d^2f}{dx^2}(x) = 2 > 0,\)

\(f\) 是 \(C^{(2)}\) 类且二阶导数为正。因此，它是凸的。对于 \(n \geq 3\)，我们有

\(x > 0, \qquad \frac{d^2f}{dx^2}(x) = n(n-1)x^{n-2}\)
\(x < 0, \qquad \frac{d^2f}{dx^2}(x) = n(n-1)(-x)^{n-2}.\)

在 \(x=0\) 处，对于 \(t > 0\),

\(\frac{df(0 + tw; v) - df(0; v)}{t} = \frac{n tw |tw|^{n-2}}{t} = |t|^{n-2} n w |w|^{n-2} \to 0\)

且 \((v, w) \mapsto d^2f(0; v; w) = 0\) 确实是双线性的且 \(d^2f/dx^2(0) = 0\)。因此，

\(\forall n \geq 3, \forall x \in \mathbb{R}, \quad \frac{d^2f}{dx^2}(x) = n(n-1)|x|^{n-2} \geq 0\)

并且，根据前面的论证，该公式对 \(n=2\) 也成立。对于 \(n \geq 2\)，函数 \(f\) 在 \(\mathbb{R}\) 上是 \(C^{(2)}\) 类，且由于二阶导数为正，\(f\) 在 \(\mathbb{R}\) 上是凸的。该计算可以通过观察 \(f\) 的导数 \(f'(x) = nx|x|^{n-2}\) 是两个半可导函数的乘积：\(nx\) 和 \(|x|^{n-2}\) 来进行。确实

\(df'(x; v) = nv|x|^{n-2} + nx \begin{cases} (n-2)x^{n-3}v, & x > 0 \\ 0, & x = 0 \\ -(n-2)(-x)^{n-3}v, & x < 0 \end{cases}\)
\(= nv|x|^{n-2} + n(n-2) \begin{cases} x^{n-2}v, & x > 0 \\ 0, & x = 0 \\ -(-x)^{n-2}v, & x < 0 \end{cases}\)
\(= nv|x|^{n-2} + n(n-2)|x|^{n-2}v = n(n-1)|x|^{n-2}v\)

并且，由于它对 \(v\) 是线性的，\(f'\) 是 Gâteaux 可导的，二阶导数存在，且 \(f''(x) = n(n-1)|x|^{n-2} \geq 0\)。

## 练习 7.4

给定整数 \( n \ge 1 \)，定义函数 \( f : \mathbb{R}^n \to \mathbb{R} \):

\( f(x) \stackrel{\text{def}}{=} \sum_{i=1}^n |x_i|. \) (2.4)

- (i) 证明函数 \( f \) 在 \( \mathbb{R}^n \) 上是凸的且 Lipschitz 连续，并给出其半微分 \( df(x; v) \) 的表达式。

- (ii) 对于 \( n = 2 \)，计算点 \( x = (1, 1), (0, 1), (1, 0), (0, 0) \) 处的 \( df(x; v) \)，作为 \( v = (v_1, v_2) \) 的函数。在哪些情况下 \( f \) 是 Gateaux 可导的？

答：(i) 函数 \( f \) 是 \( n \) 个函数 \( f_i(x) = |x_i| \) 的和。因此，只需证明每个函数 \( f_i \) 在 \( \mathbb{R}^n \) 上是凸的且 Lipschitz 连续，并且其半微分存在，因为有限和保持这三个性质。对于绝对值，

\( ||y_1| - |x_1|| \le |y_1 - x_1| \le \left\{ \sum_{i=1}^n |y_i - x_i|^2 \right\}^{1/2} = \|y - x\| \)

且 \( f_i \) 在 \( \mathbb{R}^n \) 上是 Lipschitz 连续的；对于所有 \( \lambda \in [0, 1] \) 和 \( x, y \in \mathbb{R}^n \),

\( |(\lambda x + (1 - \lambda)y)_i| \le |\lambda x_i| + |(1 - \lambda)y_i| = \lambda |x_i| + (1 - \lambda)|y_i| \)

且 \( f_i \) 是凸的。对于半微分，考虑 \( t > 0 \)、\( x \) 和 \( v \) 的差商：

\( \frac{|x_i + tv_i| - |x_i|}{t} \to \begin{cases} \frac{x_i}{|x_i|} v_i, & \text{if } x_i \neq 0 \\ |v_i|, & \text{if } x_i = 0 \end{cases} \)
\( \Rightarrow df(x; v) = \sum_{i=1}^n \begin{cases} \frac{x_i}{|x_i|} v_i, & \text{if } x_i \neq 0 \\ |v_i|, & \text{if } x_i = 0. \end{cases} \)

- (ii) 对于 \( n = 2 \),

\( df(x; v) = \begin{cases} \frac{x_1}{|x_1|} v_1, & \text{if } x_1 \neq 0 \\ |v_1|, & \text{if } x_1 = 0 \end{cases} + \begin{cases} \frac{x_2}{|x_2|} v_2, & \text{if } x_2 \neq 0 \\ |v_2|, & \text{if } x_2 = 0. \end{cases} \)

特别是，

\( df((1, 1); (v_1, v_2)) = v_1 + v_2. \)
\( df((0, 1); (v_1, v_2)) = |v_1| + v_2. \)
\( df((1, 0); (v_1, v_2)) = v_1 + |v_2|. \)
\( df((0, 0); (v_1, v_2)) = |v_1| + |v_2|. \)

- (iii) 根据部分 (i)，\( f \) 在 \( x = (x_1, ..., x_n) \) 处是 Gateaux 可导的，当且仅当所有 \( i \) 的 \( x_i \neq 0 \)。

## 练习 7.5

证明函数 \( f(x) = \sin x + (1+x)^2 \) 在区间 \([0, 1]\) 上是凸的。

答。该函数在 \( \mathbb{R} \) 上是 \( C^2(\mathbb{R}) \) 类，且对于所有 \( x \in \mathbb{R} \),

```
\(\frac{df}{dx}(x) = \cos x + 2(1+x) \quad \frac{d^2f}{dx^2}(x) = -\sin x + 2 \ge 1.\)
```

因此，它在 \( \mathbb{R} \) 上是凸的，且其在 \([0, 1]\) 上的限制也是凸的。

## 第4章的3道练习

### 练习 9.1

证明第4章中的矩阵 (2.9) 是正定的。

答。目标函数是

```
\(J(\tilde{p}) \stackrel{\text{def}}{=} \frac{1}{2} \int_0^1 \left( \sum_{i=0}^n p_i \phi_i(x) - g(x) \right)^2 dx.\)
```

半微分是

```
\(dJ(\tilde{p}; \tilde{v}) = \int_0^1 \left( \sum_{i=0}^n p_i \phi_i(x) - g(x) \right) \left( \sum_{j=0}^n \phi_j(x) v_j \right) dx\)
```

二阶半微分是

```
\(A \tilde{w} \cdot \tilde{v} = d^2 J(\tilde{p}; \tilde{v}; \tilde{w}) = \int_0^1 \left( \sum_{i=0}^n w_i \phi_i(x) \right) \left( \sum_{j=0}^n v_j \phi_j(x) \right) dx.\)
```

容易验证

```
\(\nabla J(\tilde{p}) = A\tilde{p} - \tilde{g} \text{ 且 } H(\tilde{p}) = A,\)
```

其中矩阵 \( A \) 的维度为 \( n+1 \) 且为三对角矩阵（即，\( A \) 的元素在对角线及其两侧相邻对角线上非零）

```
\(A = \begin{bmatrix} a_{0,0} & a_{0,1} & 0 & 0 & \dots & 0 & 0 \\ a_{1,0} & a_{1,1} & a_{1,2} & 0 & \dots & 0 & 0 \\ 0 & a_{2,1} & a_{2,2} & a_{2,3} & \dots & 0 & 0 \\ 0 & \ddots & \ddots & \ddots & \ddots & \ddots & 0 \\ 0 & \ddots & \ddots & a_{n-1, n-2} & a_{n-1, n-1} & a_{n-1, n} & 0 \\ 0 & 0 & \dots & 0 & a_{n, n-1} & a_{n, n} \end{bmatrix} \quad \tilde{g} = \begin{bmatrix} \int_{x_0}^{x_1} g(x)\phi_0(x) dx \\ \vdots \\ \int_{x_{i-1}}^{x_{i+1}} g(x)\phi_i(x) dx \\ \vdots \\ \int_{x_{n-1}}^{x_n} g(x)\phi_n(x) dx \end{bmatrix}.\)
```





回到二阶半微分，取 $w = v$，

$$A\vec{v} \cdot \vec{v} = d^2 J(\vec{p}; \vec{v}, \vec{v}) = \int_0^1 \left( \sum_{j=0}^n v_j \phi_j(x) \right)^2 dx \ge 0$$

且矩阵 $A$ 在 $\mathbb{R}^n$ 上是半正定的。若 $A\vec{v} \cdot \vec{v} = 0$，则对所有 $x \in [0, 1]$，

$$\sum_{j=0}^n v_j \phi_j(x) = 0 \quad \text{and} \quad \nabla v_i = \sum_{j=0}^n v_j \phi_j(x_i) = 0$$

通过选择基函数 $\{\phi_i\}$，且 $\vec{v} = 0$。因此，$A$ 是正定的。这种方法比直接证明 $A$ 的正定性要简单得多。

## 练习 9.2

考虑函数

$$f(x_1, x_2) = (x_1 + 1)^2 + (x_2 - 2)^2.$$

求 $f$ 关于集合的极小化点

$$U = \{(x_1, x_2) : x_1 \ge 0 \text{ and } x_2 \ge 0\}.$$

证明。

答。$f$ 是严格凸函数，因为其黑森矩阵是正定的：

$$\frac{1}{2} \nabla f(x_1, x_2) = \begin{bmatrix} x_1 + 1 \\ x_2 - 2 \end{bmatrix}, \quad \frac{1}{2} Hf(x_1, x_2) = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix} > 0.$$

集合 $U$ 是原点处的闭凸锥。因此，由于 $f$ 是连续的（多项式），在无穷处具有增长性质，并且在闭凸集 $U$ 上是严格凸的，所以存在唯一的极小化点。

在凸情况下，我们知道极小化点存在的充要条件由第4章定理3.2的推论1(iii)给出：

$$x \in U, \quad \nabla f(x) \cdot x = 0 \text{ and for all } y \in U, \nabla f(x) \cdot y \ge 0 \quad (3.1)$$

这得出

$$x_1 \ge 0, \quad x_2 \ge 0, \quad (x_1 + 1)x_1 + (x_2 - 2)x_2 = 0 \quad (3.2)$$
$$
\forall y_1 \ge 0, y_2 \ge 0, \quad (x_1 + 1)y_1 + (x_2 - 2)y_2 \ge 0. \quad (3.3)$$

令 $y_1 = 0$ 且 $y_2 \ge 0$，再令 $y_1 \ge 0$ 且 $y_2 = 0$，我们得到

$$
\begin{cases} x_1 \ge 0 & x_1 + 1 \ge 0 \quad (x_1 + 1)x_1 = 0 \\ x_2 \ge 0 & x_2 - 2 \ge 0 \quad (x_2 - 2)x_2 = 0 \end{cases}
$$
$$
\Rightarrow \begin{cases} x_1 \ge 0 & x_1 + 1 \ge 0 \quad x_1 = -1 \text{ or } x_1 = 0 \\ x_2 \ge 0 & x_2 - 2 \ge 0 \quad x_2 = 2 \text{ or } x_2 = 0. \end{cases}
$$

解 $x_1 = -1$ 和 $x_2 = 0$ 违反了两个不等式中的一个。剩下的唯一候选是 $(x_1, x_2) = (0, 2)$，它满足所有不等式。

## 练习 9.3

考虑函数

$f(x_1, x_2) \stackrel{\text{def}}{=} \frac{1}{2} \left[ (x_1 - 1)^2 + (x_2 + 2)^2 \right] + \frac{1}{2} x_1 x_2 \quad (3.4)$

求关于集合的极小值

$U \stackrel{\text{def}}{=} \{ (x_1, x_2) : x_1 \ge 0 \text{ and } x_2 \ge 0 \} . \quad (3.5)$

求极小化点。证明。

答。$f$ 是严格凸函数，因为其黑森矩阵是正定的：

$\frac{1}{2} \nabla f(x_1, x_2) = \begin{bmatrix} x_1 - 1 + \frac{1}{2} x_2 \\ x_2 + 2 + \frac{1}{2} x_1 \end{bmatrix} \text{ and } \frac{1}{2} H f(x_1, x_2) = \begin{bmatrix} 1 & \frac{1}{2} \\ \frac{1}{2} & 1 \end{bmatrix} > 0 .$

集合 $U$ 是原点处的闭凸锥。因此，由于 $f$ 是连续的（多项式），在无穷处具有增长性质，并且在闭凸锥 $U$ 上是严格凸的，所以存在唯一的极小化点。在凸情况下，我们知道极小化点存在的充要条件是（参见第4章定理3.2的推论1(iii)）

$\exists x \in U, \quad \nabla f(x) \cdot x = 0 \text{ and for all } y \in U, \nabla f(x) \cdot y \ge 0 \quad (3.6)$

这得出

$x_1 \ge 0, \quad x_2 \ge 0, \quad \left( x_1 - 1 + \frac{1}{2} x_2 \right) x_1 + \left( x_2 + 2 + \frac{1}{2} x_1 \right) x_2 = 0 \quad (3.7)$

$\forall y_1 \ge 0, y_2 \ge 0, \quad \left( x_1 - 1 + \frac{1}{2} x_2 \right) y_1 + \left( x_2 + 2 + \frac{1}{2} x_1 \right) y_2 \ge 0 . \quad (3.8)$

选择 $y_1 = 0$ 且 $y_2 \ge 0$，再选择 $y_1 \ge 0$ 且 $y_2 = 0$，我们得到

$\begin{cases} x_1 \ge 0 & x_1 - 1 + \frac{1}{2} x_2 \ge 0 & \left( x_1 - 1 + \frac{1}{2} x_2 \right) x_1 = 0 \\ x_2 \ge 0 & x_2 + 2 + \frac{1}{2} x_1 \ge 0 & \left( x_2 + 2 + \frac{1}{2} x_1 \right) x_2 = 0 \end{cases} \quad (3.9)$

$\Rightarrow \begin{cases} x_1 \ge 0 & x_1 - 1 + \frac{1}{2} x_2 \ge 0 & x_1 + \frac{1}{2} x_2 = 1 \text{ or } x_1 = 0 \\ x_2 \ge 0 & x_2 + 2 + \frac{1}{2} x_1 \ge 0 & x_2 + \frac{1}{2} x_1 = -2 \text{ or } x_2 = 0 . \end{cases} \quad (3.10)$

解 $(x_1, x_2) = (0, 0)$ 违反了第一行的第二个不等式。解 $(x_1, x_2) = (0, -2)$ 也违反了第一行的第二个不等式。因此，$x_1 > 0$ 且 $x_1 + \frac{1}{2} x_2 = 1$。若 $x_2 > 0$，则我们得到无约束情况下的方程组

$\begin{bmatrix} 1 & \frac{1}{2} \\ \frac{1}{2} & 1 \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \end{bmatrix} = \begin{bmatrix} 1 \\ -2 \end{bmatrix} \Rightarrow \begin{bmatrix} x_1 \\ x_2 \end{bmatrix} = \begin{bmatrix} \frac{8}{3} \\ -2 - \frac{4}{3} \end{bmatrix} .$

其中 $x_2$ 违反了条件 $x_2 \ge 0$。只剩下

\(x_1 - 1 + \frac{1}{2}x_2 = 0 \text{ and } x_2 = 0 \Rightarrow (x_1, x_2) = (1, 0)\)

它满足所有不等式。

## 练习 9.4

令 \(P^1[0, 1]\) 为从 \([0, 1]\) 到 \(\mathbb{R}\) 的次数小于或等于1的多项式集合；即，

\(p(x) = ax + b, \quad \forall a \in \mathbb{R}, \quad \forall b \in \mathbb{R}.\)

考虑函数

\(f(p) \stackrel{\text{def}}{=} \int_0^1 \left( p(x) - (2x - 1)^2 \right)^2 dx.\)

刻画并求出关于集合使 \(f\) 取极小值的多项式

\(U \stackrel{\text{def}}{=} \{ p \in P^1[0, 1] : \forall x \in [0, 1], p(x) \ge 0 \}.\)

提示：证明 \(b_0(x) = 1 - x\) 和 \(b_1(x) = x\) 是 \(P^1[0, 1]$ 的基函数，且

\(U = \{ p_0 b_0 + p_1 b_1 : \forall p_0 \ge 0 \text{ and } \forall p_1 \ge 0 \}.\)

然后证明 \(U\) 是原点处的凸锥。

答。(i) 考虑映射

\((p_0, p_1) \mapsto \Lambda(p_0, p_1) \stackrel{\text{def}}{=} p_0 b_0 + p_1 b_1 : \mathbb{R}^2 \to P^1[0, 1].\)

它是定义良好的，因为 \((p_0 b_0 + p_1 b_1)(x) = p_0(1-x) + p_1 x\) 是 \(P^1[0, 1]$ 的一个元素。反之，函数 \(p \mapsto (p(0), p(1)) : P^1[0, 1] \to \mathbb{R}^2\) 是定义良好的。每个 \(p \in P^1[0, 1]$ 都形式为 \(p(x) = a + bx\)，其中 \(p(0) = a\)，\(p(1) = a + b\)。因此，\(p(x) = p(0) + (p(1) - p(0))x = p(0)(1-x) + p(1)x\) 且

\(\Lambda(p(0), p(1)) \stackrel{\text{def}}{=} p(0)b_0 + p(1)b_1 = p.\)

映射 \(\Lambda\) 是满射。最后，它也是单射。由于 \(\Lambda\) 是线性的，只需证明 \(\Lambda p = 0 \Rightarrow p = 0$。事实上，这意味着 \((p(0), p(1)) = (0, 0)$，且由于 \(p(x) = p(0)(1-x) + p(1)x$，我们得到 \(p = 0$.

定义新函数和新集合

\((p_0, p_1) \mapsto \tilde{f}(p_0, p_1) \stackrel{\text{def}}{=} f(\Lambda(p_0, p_1)) : \mathbb{R}^2 \to \mathbb{R} \quad \text{and} \quad \tilde{U} \stackrel{\text{def}}{=} \Lambda^{-1} U.\)

不难看出 \(\tilde{U} = C \stackrel{\text{def}}{=} \{(p_0, p_1) : p_0 \ge 0, p_1 \ge 0\}$。事实上，根据 \(\Lambda$ 的定义，\(\Lambda^{-1} U \subset C$。反之，对于 \((p_0, p_1) \in C$，\(\Lambda(p_0, p_1)(x) = p_0(1-x) + p_1 x \ge 0$，故 \(\Lambda C \subset U$.

目标函数变为

\(\hat{f}(p_0, p_1) = f(p_0 b_0(x) + p_1 b_1(x))\)
\(= \int_0^1 [p_0 b_0(x) + p_1 b_1(x) - (2x - 1)^3]^2 dx\)
\(= \int_0^1 [p_0^2 b_0(x)^2 + p_1^2 b_1(x)^2 + 2 p_0 p_1 b_0(x) b_1(x)\)
\(- (2x - 1)^6 - 2(2x - 1)^3 (p_0 b_0(x) + p_1 b_1(x))] dx\)

\(\hat{f}(p_0, p_1) = p_0^2 \int_0^1 b_0(x)^2 dx + p_1^2 \int_0^1 b_1(x)^2 dx + 2 p_0 p_1 \int_0^1 b_0(x) b_1(x) dx\)
\(- 2 p_0 \int_0^1 (2x - 1)^3 b_0(x) dx - 2 p_1 \int_0^1 (2x - 1)^3 b_1(x) dx\)
\(- \int_0^1 (2x - 1)^6 dx.\)

它是关于变量 \((a, b)$ 的二次函数，可以用一个对称矩阵 \(A$，一个向量 \(d \in \mathbb{R}^2$ 和一个常数 \(c$ 表示：

\(\hat{f}(p_0, p_1) = (A [p_0; p_1] + d) \cdot [p_0; p_1] + c,\)

其中

\(A = \begin{bmatrix} \int_0^1 b_0(x)^2 dx, & \int_0^1 b_0(x) b_1(x) dx \\ \int_0^1 b_0(x) b_1(x) dx, & \int_0^1 b_1(x)^2 dx \end{bmatrix}, \quad d = \begin{bmatrix} -2 \int_0^1 (2x - 1)^3 b_0(x) dx \\ -2 \int_0^1 (2x - 1)^3 b_1(x) dx \end{bmatrix}\)

\(c = - \int_0^1 (2x - 1)^6 dx.\)

计算 \(A$ 和 \(d$ 得到

\(A = \frac{1}{6} \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}, \quad d = \frac{1}{5} \begin{bmatrix} 1 \\ -1 \end{bmatrix}.\)

因此，问题归约为

\(\inf_{(p_0, p_1) \in \mathbb{R}^2} \hat{f}(p_0, p_1), \quad \hat{f}(p_0, p_1) = (A [p_0; p_1] + d) \cdot [p_0; p_1],\)

其中常数 \(c$ 可以舍去。
函数 \(\hat{f}$ 在 \(\mathbb{R}^2$ 上是 \(C^{(2)}$ 类的，且

\(\nabla \hat{f}(p_0, p_1) = 2 A (p_0, p_1) + d = \frac{1}{3} \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix} \begin{bmatrix} p_0 \\ p_1 \end{bmatrix} + \frac{1}{5} \begin{bmatrix} 1 \\ -1 \end{bmatrix}\)

\(H \hat{f}(p_0, p_1) = \frac{1}{3} \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}.\)

不难看出矩阵 \(H \hat{f}$ 在 \(\mathbb{R}^2$ 上是正定的。





(ii) 初始问题归约为

$$ \inf_{(a,b) \in C} \left( A \begin{bmatrix} a \\ b \end{bmatrix} + d \right) \cdot \begin{bmatrix} a \\ b \end{bmatrix}. $$

函数 $f$ 是连续的，在无穷处具有增长性质，且 $C$ 是闭集。因此，在 $C$ 中存在极小化点，并且由于 $f$ 是严格凸的，极小化点是唯一的。

由于我们处于可微凸情况下，极小化点由以下系统完全刻画：

$$ a \ge 0, \quad b \ge 0, \quad \left( 2A \begin{bmatrix} a \\ b \end{bmatrix} + d \right) \cdot \begin{bmatrix} a \\ b \end{bmatrix} = 0 \quad (3.11) $$

$$ \forall a' \ge 0, b' \ge 0, \quad \left( 2A \begin{bmatrix} a \\ b \end{bmatrix} + d \right) \cdot \begin{bmatrix} a' \\ b' \end{bmatrix} \ge 0. \quad (3.12) $$

代入 $A$ 和 $b$，

$$ a \ge 0, \quad b \ge 0, \quad \left( \frac{1}{3} \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix} \begin{bmatrix} a \\ b \end{bmatrix} - \frac{1}{5} \begin{bmatrix} -1 \\ -1 \end{bmatrix} \right) \cdot \begin{bmatrix} a \\ b \end{bmatrix} = 0 \quad (3.13) $$

$$ \forall a' \ge 0, b' \ge 0, \quad \left( \frac{1}{3} \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix} \begin{bmatrix} a \\ b \end{bmatrix} - \frac{1}{5} \begin{bmatrix} -1 \\ -1 \end{bmatrix} \right) \cdot \begin{bmatrix} a' \\ b' \end{bmatrix} \ge 0. \quad (3.14) $$

最后，

$$ a \ge 0, \quad \left[ \frac{1}{3}(2a+b) + \frac{1}{5} \right] a = 0, \quad \frac{1}{3}(2a+b) + \frac{1}{5} \ge 0 \quad (3.15) $$

$$ b \ge 0, \quad \left[ \frac{1}{3}(a+2b) - \frac{1}{5} \right] b = 0, \quad \frac{1}{3}(a+2b) - \frac{1}{5} \ge 0. \quad (3.16) $$

有四种可能性。情况 $a > 0$ 且 $b > 0$ 不可接受，因为我们已经看到 $a = -3/5$ 且 $b = 3/5$。如果 $b = 0$，则由不等式

$$ \frac{1}{3}(a+2b) - \frac{1}{5} \ge 0 \Rightarrow a \ge \frac{3}{5} > 0 \Rightarrow \frac{1}{3}(2a+b) + \frac{1}{5} = 0 \Rightarrow a = -\frac{3}{10} \not\ge 0. $$

剩下的是 $b > 0$ 且 $a = 0$，此时

$$ \frac{1}{3}(a+2b) = \frac{1}{3}(2b) = \frac{1}{5} \Rightarrow b = \frac{3}{10}. $$

因此，极小化多项式是

$$ p(x) = \frac{3}{10} x. $$

## Exercise 9.5

计算以下 \(\mathbb{R}^2\) 子集的对偶锥。

- (i) \(U_1 = \{(x, y) \in \mathbb{R}^2 : x = 0 \text{ 且 } y \ge 0\}\)
- (ii) \(U_2 = \{(x, y) \in \mathbb{R}^2 : x + 5y \ge 0 \text{ 且 } 2x + 3y \le 0\}\)
- (iii) \(U_3 = \{(x, y) \in \mathbb{R}^2 : 2x + y \ge 0 \text{ 且 } 10x + 5y \le 0\}\)
- (iv) \(U_4 = \{(x, y) \in \mathbb{R}^2 : x + y = 0 \text{ 且 } 2x + 3y \ge 0\}\)
- (v) \(U_5 = \{(1, 2), (3, 1)\}\)。

答。(i) 将 \(U_1\) 写成以下通用形式很有用：

$$
\begin{aligned}
U_1 &= \{(x, y) \in \mathbb{R}^2 : x = 0 \text{ 且 } y \ge 0\} \\
&= \{(x, y) \in \mathbb{R}^2 : \begin{bmatrix} 1 \\ 0 \end{bmatrix} \cdot \begin{bmatrix} x \\ y \end{bmatrix} = 0 \text{ 且 } \begin{bmatrix} 0 \\ -1 \end{bmatrix} \cdot \begin{bmatrix} x \\ y \end{bmatrix} \le 0\} .
\end{aligned}
$$

根据第4章定理7.2，

$$
U_1^* = \left\{ \lambda_1 \begin{bmatrix} 1 \\ 0 \end{bmatrix} + \lambda_2 \begin{bmatrix} 0 \\ -1 \end{bmatrix} : \lambda_1 \in \mathbb{R} \text{ 且 } \lambda_2 \ge 0 \right\} .
$$

为了完成练习，通过引入变量将 \(U_1^*\) 表示为等式和不等式约束的形式

$$
\begin{bmatrix} y_1 \\ y_2 \end{bmatrix} \stackrel{\text{定义}}{=} \lambda_1 \begin{bmatrix} 1 \\ 0 \end{bmatrix} - \lambda_2 \begin{bmatrix} 0 \\ -1 \end{bmatrix} = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix} \begin{bmatrix} \lambda_1 \\ \lambda_2 \end{bmatrix} \Rightarrow \begin{bmatrix} y_1 \\ y_2 \end{bmatrix} = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix} \begin{bmatrix} y_1 \\ y_2 \end{bmatrix} = \begin{bmatrix} \lambda_1 \\ \lambda_2 \end{bmatrix} \in \mathbb{R} \quad \begin{bmatrix} y_1 \\ y_2 \end{bmatrix} \ge 0
$$

这得到

$$
U_1^* = \{(y_1, y_2) : y_1 \in \mathbb{R}, y_2 \ge 0\} .
$$

- (ii) 将 \(U_2\) 表示为形式

$$
U_2 = \left\{ (x, y) \in \mathbb{R}^2 : \begin{bmatrix} 1 \\ 5 \end{bmatrix} \cdot \begin{bmatrix} x \\ y \end{bmatrix} \ge 0 \text{ 且 } \begin{bmatrix} -2 \\ -3 \end{bmatrix} \cdot \begin{bmatrix} x \\ y \end{bmatrix} \ge 0 \right\} .
$$

根据第4章定理7.2，

$$
U_2^* = \left\{ \lambda_1 \begin{bmatrix} 1 \\ 5 \end{bmatrix} + \lambda_2 \begin{bmatrix} -2 \\ -3 \end{bmatrix} : \lambda_1 \ge 0 \text{ 且 } \lambda_2 \ge 0 \right\} .
$$

这一刻画可以用以下新变量表示：

$$
\begin{bmatrix} y_1 \\ y_2 \end{bmatrix} \stackrel{\text{定义}}{=} \begin{bmatrix} 1 & -2 \\ 5 & -3 \end{bmatrix} \begin{bmatrix} \lambda_1 \\ \lambda_2 \end{bmatrix} \Rightarrow \begin{bmatrix} \lambda_1 \\ \lambda_2 \end{bmatrix} = \frac{1}{7} \begin{bmatrix} -3 & -2 \\ -5 & -1 \end{bmatrix} \begin{bmatrix} y_1 \\ y_2 \end{bmatrix} = \begin{bmatrix} -3y_1 + 2y_2 \\ -5y_1 + y_2 \end{bmatrix} \ge 0
$$

$$
U_2^* = \{(y_1, y_2) : -3y_1 + 2y_2 \ge 0 \text{ 且 } -5y_1 + y_2 \ge 0\} .
$$

- (iii) \( U_3 = \{(x,y) \in \mathbb{R}^2 : 2x + y \ge 0 \text{ 且 } 10x + 5y \le 0 \} \)

\( (1) \ 2x + y \ge 0 \text{ 且 } 10x + 5y \le 0 \Longrightarrow (2) \ 2x + y \le 0 \)
\( (1) \text{ 且 } (2) \quad 2x + y = 0 \)
\(\Rightarrow U_3 = \left\{ (x,y) \in \mathbb{R}^2 : \begin{bmatrix} 2 \\ 1 \end{bmatrix} \begin{bmatrix} x \\ y \end{bmatrix} = 0 \right\} \).

根据第4章定理7.2，
\( U_3^* = \left\{ \lambda_1 \begin{bmatrix} 2 \\ 1 \end{bmatrix} : \lambda_1 \in \mathbb{R} \right\} = \{(y_1, y_2) : y_1 - 2y_2 = 0\} \).

- (iv) 根据第4章定理7.2，
\( U_4 = \{(x,y) \in \mathbb{R}^2 : x + y = 0 \text{ 且 } 2x + 3y \ge 0 \} \)
\( = \{(x,y) \in \mathbb{R}^2 : \begin{bmatrix} 1 \\ 1 \end{bmatrix} \begin{bmatrix} x \\ y \end{bmatrix} = 0 \text{ 且 } \begin{bmatrix} 2 \\ 3 \end{bmatrix} \begin{bmatrix} x \\ y \end{bmatrix} \ge 0 \} \)
\( U_4^* = \left\{ \lambda_1 \begin{bmatrix} 1 \\ 1 \end{bmatrix} + \lambda_2 \begin{bmatrix} 2 \\ 3 \end{bmatrix} : \lambda_1 \in \mathbb{R}, \lambda_2 \ge 0 \right\} = \left\{ \begin{bmatrix} 1 & 2 \\ 1 & 3 \end{bmatrix} \begin{bmatrix} \lambda_1 \\ \lambda_2 \end{bmatrix} : \lambda_1 \in \mathbb{R}, \lambda_2 \ge 0 \right\} \).

再次引入新变量

$$
\begin{bmatrix} y_1 \\ y_2 \end{bmatrix} \stackrel{\text{定义}}{=} \begin{bmatrix} 1 & 2 \\ 1 & 3 \end{bmatrix} \begin{bmatrix} \lambda_1 \\ \lambda_2 \end{bmatrix} \Rightarrow \begin{bmatrix} \lambda_1 \\ \lambda_2 \end{bmatrix} = \begin{bmatrix} 3 & -2 \\ -1 & 1 \end{bmatrix} \begin{bmatrix} y_1 \\ y_2 \end{bmatrix} = \begin{bmatrix} 3y_1 - 2y_2 \\ -y_1 + y_2 \end{bmatrix}.
$$

由于 \( 3y_1 - 2y_2 = \lambda_1 \in \mathbb{R} \)，此约束非活跃。唯一剩余的约束是 \( -y_1 + y_2 = \lambda_2 \ge 0 \)。因此，
\( U_4^* = \{(y_1, y_2) : -y_1 + y_2 \ge 0\} \).

- (v) \( U_5 = \{(1,2), (3,1)\} \). 根据 \( U_5^* \) 的定义。

\( U_5^* = \{(y_1, y_2) : y_1 + 2y_2 \ge 0, \ 3y_1 + y_2 \ge 0\} \).

## Exercise 9.6

通过使用松弛变量和/或额外变量，并将不等式转换为等式及其逆转换，证明第4章定义7.1中线性规划的标准型、规范型和不等式形式的等价性。

答。(i) (SLP) \(\Rightarrow\) (CLP) 标准形式(SLP)的线性规划问题(LP)给定为

\(\text{最小化 } -b \cdot x\)
\(\text{受约束于 } Ax \le c, \ x \ge 0.\)

引入松弛变量 $y \in \mathbb{R}_+^m$ 将不等式 $Ax \preceq c$ 转换为等式

$$
\begin{aligned}
\text{最小化 } &- \begin{bmatrix} b \\ 0 \end{bmatrix}^T \begin{bmatrix} x \\ y \end{bmatrix} \\
\text{受约束于 } &\begin{bmatrix} A & I \end{bmatrix} \begin{bmatrix} x \\ y \end{bmatrix} = c, \quad \begin{bmatrix} x \\ y \end{bmatrix} \succeq \begin{bmatrix} 0 \\ 0 \end{bmatrix}. \quad (3.18)
\end{aligned}
$$

(ii) (CLP) \(\Rightarrow\) (LPI) 规范形式(CLP)的线性规划问题(LP)给定为

$$
\begin{aligned}
\text{最小化 } &-b \cdot x \\
\text{受约束于 } &Ax = c, \quad x \ge 0. \quad (3.19)
\end{aligned}
$$

将 $Ax = c$ 分割为两个不等式 $Ax \succeq c$ 和 $-Ax \succeq -c$ 并向上述两个不等式添加不等式 $-x \le 0$ 以得到

$$
\begin{aligned}
\text{最小化 } &-b \cdot x \\
\text{受约束于 } &\begin{bmatrix} A \\ -A \\ -I \end{bmatrix} x \le \begin{bmatrix} c \\ -c \\ 0 \end{bmatrix}. \quad (3.20)
\end{aligned}
$$

(iii) (LPI) \(\Rightarrow\) (SLP) 不等式形式(LPI)的线性规划问题(LP)给定为

$$
\begin{aligned}
\text{最小化 } &-b \cdot x \\
\text{受约束于 } &Ax \preceq c. \quad (3.21)
\end{aligned}
$$

任何实数都可以写成两个正数之差。因此引入向量 $x^+ \in \mathbb{R}_+^n$ 和 $x^- \in \mathbb{R}_+^n$ 并将 $x$ 替换为 $x^+ - x^-$ 以得到

$$
\begin{aligned}
\text{最小化 } &- \begin{bmatrix} b \\ -b \end{bmatrix}^T \begin{bmatrix} x^+ \\ x^- \end{bmatrix} \\
\text{受约束于 } &\begin{bmatrix} A & -A \end{bmatrix} \begin{bmatrix} x^+ \\ x^- \end{bmatrix} \le c, \quad \begin{bmatrix} x^+ \\ x^- \end{bmatrix} \ge \begin{bmatrix} 0 \\ 0 \end{bmatrix}. \quad (3.22)
\end{aligned}
$$

## Exercise 9.7

设 $Q$ 为一个 $n \times n$ 对称矩阵，$B$ 为一个 $m \times n$ ($m \le n$) 矩阵。设 $a \in \mathbb{R}^n$ 和 $b \in \mathbb{R}^m$ 为两个向量。考虑函数

$$
f(x) = \frac{1}{2} Qx \cdot x - a \cdot x, \quad (3.23)
$$

约束集

$$
U = \{x \in \mathbb{R}^n : Bx = b\}, \quad (3.24)
$$

和最小化问题

$$
\inf \{f(x) : x \in U\}. \quad (3.25)
$$





- (i) 证明向量 \(\hat{x}\) 在 \(\mathbb{R}^n\) 中是问题 (3.25) 的唯一解，当且仅当存在向量 \(\hat{\lambda}\) 在 \(\mathbb{R}^m\) 中，使得

```
\(\left\{\begin{array}{ c }
Q\hat{x} + B^\top \hat{\lambda} = a \\
B\hat{x} = b
\end{array}\right.\)
```

```
\(\forall x \in \text{Ker } B, x \neq 0, \quad Qx \cdot x > 0.\)
```

- (ii) 证明如果矩阵 \(B\) 的秩为 \(m\) 且矩阵 \(Q\) 为正定，则对于所有 \(a\) 和 \(b\)，问题 (3.25) 总是存在唯一解。

- (iii) 假设矩阵 \(B\) 的秩为 \(m\) 且 \(Q\) 为正定。给出解 \(\hat{x}\) 关于数据 \(Q, a, B,\) 和 \(b\) 的表达式 [证明 \(BQ^{-1}B^\top\) 可逆并消去 \(\hat{\lambda}\)]。

- (iv) 假设矩阵 \(B\) 的秩为 \(m\) 且 \(Q\) 为正定。记 \(\hat{x}(b)\) 为与 \(b\) 对应的 (3.25) 的解，并定义新函数

```
\(g(b) = f(\hat{x}(b)).\)
```

证明

```
\(\nabla g(b) = -\hat{\lambda}(b),\)
```

其中 \(\hat{\lambda}(b)\) 是部分 (i) 中的向量 \(\hat{\lambda}\) [计算 \((\hat{x}(b), \hat{\lambda}(b))\) 作为 \(B, Q, b,\) 和 \(a\) 的函数，并使用链式法则得到复合 \(f(\hat{x}(b))\) 的半微分]。

答。

- (i) 如果 \(\hat{x} \in U\) 是 \(f\) 在 \(U\) 中的唯一极小点，则

```
\(\forall x \in U, x \neq \hat{x} \quad f(x) > f(\hat{x}).\)
```

由于 \(Q\) 是对称的，

```
\(\forall x \in U, \quad f(x) - f(\hat{x}) = Q \frac{x + \hat{x}}{2} \cdot (x - \hat{x}) - a(x - \hat{x})\)
\(= (Q\hat{x} - a) \cdot (x - \hat{x}) + \frac{1}{2} Q(x - \hat{x}) \cdot (x - \hat{x}) \geq 0.\)
```

给定 \(h \in \text{Ker } B\) 和 \(t > 0\),

```
\(B(\hat{x} \pm th) = B\hat{x} \pm tBh = b \Rightarrow \hat{x} \pm th \in U\)
```

且对于所有 \(t > 0\),

```
\(0 \leq (Q\hat{x} - a) \cdot (\pm th) + \frac{1}{2} Q(\pm th) \cdot (\pm th) = \pm t(Q\hat{x} - a) \cdot h + \frac{1}{2} t^2 Qh \cdot h.\)
```

两边同时除以 \(t > 0\),

```
\(0 \leq \pm (Q\hat{x} - a) \cdot h + \frac{1}{2} t Qh \cdot h\)
```

并令 \(t\) 趋于 0，我们得到以下正交条件：

\(0 \le \pm(Q\hat{x} - a) \cdot h \Rightarrow (Q\hat{x} - a) \cdot h = 0, \quad \forall h \in \text{Ker } B. \quad (3.31)\)

对于 \(h \in \text{Ker } B, h \neq 0\)，和 \(t > 0\)，\(x = \hat{x} + th \neq \hat{x}\)。将其代回 (3.28),

\(\forall h \in \text{Ker } B, h \neq 0, \quad 0 < f(x) - f(\hat{x}) = (Q\hat{x} - a) \cdot h + \frac{1}{2} Qh \cdot h \quad (3.32)\)

\(\forall h \in \text{Ker } B, h \neq 0, \quad 0 < \frac{1}{2} Qh \cdot h \quad (3.33)\)

这得出了 Q 在 Ker B 上的严格正性条件。最后，条件 (3.31) 意味着 \(Q\hat{x} - a \in [\text{Ker } B]^\perp = \text{Im } B^T\)。因此，存在 \(\hat{\lambda} \in \mathbb{R}^m\) 使得

\(Q\hat{x} - a + B^T\hat{\lambda} = 0 \quad \text{and} \quad B\hat{x} = b,\)

因为 \(\hat{x} \in U\)。

反之，设 \(\hat{x}\) 和 \(\hat{\lambda}\) 是系统 (3.26) 的解。由第二个方程，\(\hat{x} \in U\)。根据前面的计算：对于所有 \(x \in U\),

\(f(x) - f(\hat{x}) = (Q\hat{x} - a) \cdot (x - \hat{x}) + \frac{1}{2} Q(x - \hat{x}) \cdot (x - \hat{x}).\)

但 \(x - \hat{x} \in \text{Ker } B\) 因为 \(B(x - \hat{x}) = b - b = 0\)。根据第一个条件 (3.26)，\(Q\hat{x} - a = -B^T\lambda\)，我们得到 \(Q(x - \hat{x}) \cdot (x - \hat{x}) = -B^T\lambda \cdot (x - \hat{x}) = -\lambda \cdot B(x - \hat{x}) = 0\) 且

\(f(x) - f(\hat{x}) = (Q\hat{x} - a) \cdot (x - \hat{x}) + \frac{1}{2} Q(x - \hat{x}) \cdot (x - \hat{x})\)

\(= \frac{1}{2} Q(x - \hat{x}) \cdot (x - \hat{x}).\)

根据条件 (3.27)，对于 \(x \neq \hat{x}\)，第二项严格为正，且

\(f(x) - f(\hat{x}) = \frac{1}{2} Q(x - \hat{x}) \cdot (x - \hat{x}) > 0.\)

因此，点 \(\hat{x} \in U\) 是 \(f\) 在 \(U\) 中的唯一极小点。

- (ii) 矩阵 \((n+m) \times (n+m)\)

\(\mathcal{A} \stackrel{\text{def}}{=} \begin{bmatrix} Q & B^T \\ B & 0 \end{bmatrix}\)

是对称的。它可逆当且仅当它是单射的，即，如果

\(\begin{bmatrix} Q & B^T \\ B & 0 \end{bmatrix} \begin{bmatrix} x \\ \lambda \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix} \Rightarrow x = 0 \text{ and } \lambda = 0.\)

那么，由于 \(Bx = 0\)，\(x \in \text{Ker } B\)，且 \(Qx + B^T\lambda = 0\),

\(0 = (Qx + B^T\lambda) \cdot x = Qx \cdot x + B^T\lambda \cdot x = Qx \cdot x + \lambda \cdot Bx = Qx \cdot x.\)

由于 \(Q\) 是正定的，存在 \(\beta > 0\) 使得

```
\(\forall x \in \mathbb{R}^n, \quad Qx \cdot x \ge \beta \|x\|^2,\)
```

且 \(x = 0\)。最后，剩下的最后一个方程是 \(B^\top \lambda = 0\)。由于 \(B\) 是满射的，其转置是单射的，且 \(\lambda = 0\)。这意味着无论向量 \(a\) 和 \(b\) 是什么，最小化问题在 \(U\) 中总是有唯一解。

- (iii) 从第一个方程开始，解出 \(\hat{x}\)。然后，将 \(\hat{x}\) 的表达式代入第二个方程，以得到关于 \(\hat{\lambda}\) 的方程：

```
\(\begin{aligned} Q\hat{x} + B^\top \hat{\lambda} &= a \Rightarrow \hat{x} = Q^{-1}[a - B^\top \hat{\lambda}] \\ B \left[ Q^{-1}(a - B^\top \hat{\lambda}) \right] &= b \Rightarrow \left[ B Q^{-1} B^\top \right] \hat{\lambda} = B Q^{-1} a - b. \end{aligned}\)
```

新矩阵 \(B Q^{-1} B^\top\) 维度为 \(m \times m\)，它可逆当且仅当它是单射的，即，\([B Q^{-1} B^\top] \hat{x} = 0\) 蕴含 \(\hat{x} = 0\)。可以轻松验证

```
\([B Q^{-1} B^\top] \hat{x} = 0 \Rightarrow [B Q^{-1} B^\top] \hat{x} \cdot \hat{x} = 0 \Rightarrow Q^{-1} B^\top \hat{x} \cdot B^\top \hat{x} = 0.\)
```

由于 \(Q\) 是正定的，

```
\(\begin{aligned} 0 &= Q^{-1} B^\top \hat{x} \cdot B^\top \hat{x} = (Q^{-1} B^\top \hat{x}) \cdot Q(Q^{-1} B^\top \hat{x}) \ge \beta \|Q^{-1} B^\top \hat{x}\|^2 \\ \Rightarrow Q^{-1} B^\top \hat{x} &= 0 \Rightarrow B^\top \hat{x} = 0 \Rightarrow \hat{x} = 0, \end{aligned}\)
```

因为 \(Q^{-1}\) 是双射的，且由于 \(B\) 是满射的，\(B^\top\) 是单射的。因此，最终

```
\(\begin{aligned} \hat{\lambda} &= [B Q^{-1} B^\top]^{-1} (B Q^{-1} a - b) \\ Q\hat{x} &= a - B^\top \hat{\lambda} = a - B^\top \left[ B Q^{-1} B^\top \right]^{-1} (B Q^{-1} a - b) \\ \hat{x} &= Q^{-1} a - Q^{-1} B^\top \left[ B Q^{-1} B^\top \right]^{-1} (B Q^{-1} a - b). \end{aligned}\)
```

- (iv) 我们在 (iii) 部分中看到，极小点由以下表达式给出

```
\(\begin{aligned} \hat{x}(b) &= Q^{-1} a - Q^{-1} B^\top \left[ B Q^{-1} B^\top \right]^{-1} (B Q^{-1} a - b) \\ \hat{\lambda}(b) &= \left[ B Q^{-1} B^\top \right]^{-1} (B Q^{-1} a - b), \end{aligned}\)
```

其中符号表示 \((\hat{x}(b), \hat{\lambda}(b))\) 是 \(b\) 的函数。注意 \(\hat{x}(b)\) 是 \(b\) 的仿射函数，它是 Fréchet 可微的，其在 \(b\) 处沿 \(b'\) 方向的半微分由以下给出

```
\(d_b \hat{x}(b; b') = Q^{-1} B^\top \left[ B Q^{-1} B^\top \right]^{-1} b'.\)
```

作为 \(b\) 的函数的 \(\inf f(U)\) 则由函数给出

```
\(g(b) = f(\hat{x}(b)) = \frac{1}{2} Q\hat{x}(b) \cdot \hat{x}(b) - a \cdot \hat{x}(b).\)
```

函数 \( f \) 是二次的，因此是 Fréchet 可微的。其在 \( x \) 处沿 \( x' \) 方向的半微分是

\( d_H f(x; x') = [Qx - a] \cdot x'. \)

复合函数 \( g = f \circ \hat{x} \) 在 \( b \) 处沿 \( b' \) 方向的半微分由对 \( f \) 和 \(\hat{x}\) 的半微分应用链式法则给出：

\(\begin{aligned} d_H g(b; b') &= d_H f(\hat{x}(b); d_H \hat{x}(b; b')) \\ &= \left( Q \hat{x}(b) - a \right) \cdot \left( Q^{-1} B^T \left[ B Q^{-1} B^T \right]^{-1} b' \right) \\ &= \left( \left[ B Q^{-1} B^T \right]^{-1} B Q^{-1} \left[ Q \hat{x}(b) - a \right] \right) \cdot b'. \end{aligned}\)

但是，请回顾，来自最优性系统的第一个方程，\( Q \hat{x}(b) + B^T \hat{\lambda}(b) = a \)。代入后，这给出

\(\begin{aligned} d_H g(b; b') &= \left( \left[ B Q^{-1} B^T \right]^{-1} B Q^{-1} \left[ Q \hat{x}(b) - a \right] \right) \cdot b' \\ &= \left( \left[ B Q^{-1} B^T \right]^{-1} \left[ - B Q^{-1} B^T \hat{\lambda}(b) \right] \right) \cdot b' = - \hat{\lambda}(b) \cdot b' \\ \Rightarrow \nabla g(b) = -\hat{\lambda}(b) \end{aligned}\)

因为半微分关于方向是线性的，因此是 Fréchet (Hadamard) 可微的。

## 第 5 章 4 个练习

### 练习 5.1

求
\( f(x) = x_1 + (x_2 - 1)^2 \)

的全局极小值，相对于集合
\( U = \{ x = (x_1, x_2) \in \mathbb{R}^2 : g(x) = x_1^2 = 0 \} \)

使用拉格朗日乘数定理。如果不可能或无法提供任何信息，请使用你选择的方法。

答。函数 \( f \) 和 \( g \) 在 \(\mathbb{R}^2\) 中是 \( C^0 \) 的，且
\( \nabla f(x) = (1, 2(x_2 - 1)), \quad \nabla g(x) = (2x_1, 0). \)

\( U \) 中的没有一点是 \( g \) 的正则点：
\( \forall x = (0, x_2), \quad \nabla g(0, x_2) = 0. \)

拉格朗日乘数定理无法提供任何信息。





然而，在 $f$ 中代入 $x_1 = 0$，
$$f(x) = (x_2 - 1)^2 \ge 0 \Rightarrow \inf_{x \in U} f(x) = \inf_{x_2 \in \mathbb{R}} f(0, x_2) = 0$$

且 $x_2 = 1$，即 $x = (0, 1)$ 是全局最小化点。由于集合 $U$ 是线性子空间且目标函数是凸函数，我们可以使用第 4 章定理 3.2 的推论 1 中关于最小化点存在性的必要充分条件：

$$x \in U \text{ 对 } \forall y \in U, \nabla f(x) \cdot y = 0 \Rightarrow x = (0, x_2) \text{ 对 } \forall y_2 \in \mathbb{R}, (x_2 - 1)y_2 = 0, \Rightarrow x_2 = 1.$$

## 练习 5.2

求函数

$$f(x, y, z) = -4xy - z^2$$

关于集合

$$U = \{ (x, y, z) : x^2 + y^2 + z^2 = 1 \},$$

的最大值和最小值（若存在）。

答案。(i) 这是一个通用问题。给定一个对称的 \(n \times n\) 矩阵 \(A\)，考虑约束最小化问题

$$\inf_{x \in U} f(x), f(x) \stackrel{\text{def}}{=} \frac{1}{2} Ax \cdot x, U \stackrel{\text{def}}{=} \{ x : \|x\|^2 = 1 \}.$$

函数 \(f\) 在紧致单位球面 \(U\) 上连续。因此，根据第 2 章的魏尔斯特拉斯定理（定理 2.1），存在全局最小化点和最大化点。给定函数 \(g(x) = \|x\|^2 - 1\)，约束变为 \(g(x) = 0\)，即等式约束。\(f\) 和 \(g\) 均为 \(C^{(1)}\) 类，且

$$\nabla g(x) = 2x \neq 0 \text{ 对 } x \in U$$

因为 \(\|x\| = 1\)。\(U\) 的所有点都是 \(g\) 的正则点。拉格朗日乘数定理（第 5 章定理 2.2）可在 \(\lambda_0 = 1\) 时应用：存在 \(\hat{\lambda} \in \mathbb{R}\) 使得

$$\nabla f(x) + \lambda \nabla g(x) = 0 \text{ 且 } g(x) = 0.$$

代入后，条件变为

$$[A + 2\lambda I]x = Ax + 2\lambda x = 0 \text{ 且 } \|x\|^2 = 1. \quad (4.1)$$

条件 (4.1) 表示乘数 \(\lambda\) 是下式的解

$$\det[A + 2\lambda I] = 0.$$

这意味着 $-2\lambda$ 是矩阵 $A$ 的一个特征值。而且，不难看出

$$Ax + 2\lambda x = 0 \Rightarrow f(x) = \frac{1}{2} Ax \cdot x = -\lambda x \cdot x = -\lambda \|x\|^2 = -\lambda \tag{4.2}$$

且局部最小值等于 $-\lambda$。因此，无需计算与矩阵 $A + 2\lambda I$ 的特征值相关的特征向量 $\vec{x}$ 即可求得 $f$ 的局部极值。

在本例中，我们得到（指定矩阵 A 时注意乘数因子 2 !!）

$$
\frac{1}{2}A = \begin{bmatrix} 0 & -2 & 0 \\ -2 & 0 & 0 \\ 0 & 0 & -1 \end{bmatrix} \text{ 且 } A + 2\lambda I = 2 \begin{bmatrix} \lambda & -2 & 0 \\ -2 & \lambda & 0 \\ 0 & 0 & \lambda - 1 \end{bmatrix}.$$

去掉 2 后，条件变为

$$
0 = \det \begin{bmatrix} \lambda & -2 & 0 \\ -2 & \lambda & 0 \\ 0 & 0 & \lambda - 1 \end{bmatrix} = \lambda^2(\lambda - 1) - 4(\lambda - 1) = (\lambda - 1)(\lambda^2 - 4)$$

$$
\Rightarrow \lambda = -2, 1, 2 \Rightarrow f(\tilde{x}) = 2, -1, \text{或 } -2.$$

因此，最小值为 $-2$，最大值为 $+2$，分别对应 $\lambda = 2$ 和 $\lambda = -2$，此时存在至少一个范数为 1 的向量 $\tilde{x}$。$\square$

## 练习 5.3

考虑抛物线 $P$ 和直线 $L$：

$$
P \stackrel{\text{def}}{=} \{(x_1, y_1) : y_1 = 2x_1^2 \}, \quad L \stackrel{\text{def}}{=} \{(x_2, y_2) : y_2 = -1 + x_2 \}.$$

- (i) 首先证明求 $P$ 与 $L$ 之间最短距离问题的解的存在性。

- (ii) 求实现该距离的 $P$ 和 $L$ 上的点，并计算该距离。

答案。(i) 可行点集合为

$$
U \stackrel{\text{def}}{=} \{(x_1, x_2, y_2) \in \mathbb{R}^4 : (x_1, y_1) \in P \text{ 且 } (x_2, y_2) \in L \} \tag{4.3}$$

目标函数为

$$
f(x_1, y_1, x_2, y_2) \stackrel{\text{def}}{=} (x_2 - x_1)^2 + (y_2 - y_1)^2 \tag{4.4}$$

它等于点 $(x_1, y_1) \in P$ 与点 $(x_2, y_2) \in L$ 之间距离的平方。

函数 $f$ 为 $C^\infty$ 类。证明最小化点存在性的困难在于闭集 $U$ 无界，且函数 $f$ 在无穷远处不具有增长性质。因此，我们证明 $f$ 在 $U$ 上具有有界下切集：

$$
\exists c \in \mathbb{R} \text{ 使得 } S \stackrel{\text{def}}{=} \{u \in U : f(u) \le c\} \tag{4.5} \text{ 非空且有界。}
$$

然后，最小化点的存在性由第 2 章定理 5.3 得出。从点 $(x_1, y_1, x_2, y_2) = (0, 0, 0, -1) \in U$ 开始，此时 $f(0, 0, 0, -1) = 1$，下切集为

S = \{(x_1, y_1, x_2, y_2) \in U : f(x_1, y_1, x_2, y_2) \le 1\}. \quad (4.6)

由构造可知，$(0, 0, 0, -1) \in S$ 且 $S \neq \emptyset$。还需证明有界性。对任意 $(x_1, y_1, x_2, y_2) \in S$，

$(x_2 - x_1)^2 + (y_2 - y_1)^2 \le 1, \quad y_1 = 2x_1^2 \text{ 且 } y_2 = x_2 - 1 \Rightarrow |x_1 + 2x_1^2 + 1| \le |x_1 - x_2| + |2x_1^2 + 1 - x_2| = |x_1 - x_2| + |y_1 - y_2| \le \sqrt{2} \Rightarrow 2 \left[ \left( x_1 + \frac{1}{4} \right)^2 + \frac{7}{16} \right] = |x_1 + 2x_1^2 + 1| \le \sqrt{2} \Rightarrow \left( x_1 + \frac{1}{4} \right)^2 + \frac{7}{16} \le \frac{\sqrt{2}}{2} \Rightarrow \left( x_1 + \frac{1}{4} \right)^2 \le \frac{9}{16} \Rightarrow \left| x_1 + \frac{1}{4} \right| \le \frac{3}{4} \Rightarrow |x_1| \le 1 \text{ 且 } |y_1| = 2x_1^2 \le 2.$

利用点对 $(x_1, y_1)$ 有界这一事实，得到

$$
\left[ x_2^2 + y_2^2 \right]^{1/2} \le \left[ (x_2 - x_1)^2 + (y_2 - y_1)^2 \right]^{1/2} + \left[ x_1^2 + y_1^2 \right]^{1/2} \le 1 + \sqrt{1^2 + 2^2}
$$

点对 $(x_2, y_2)$ 也有界。因此，下切集 $S$ 有界，最小化点存在。

### (ii) 引入约束函数。

g_1(x_1, y_1, x_2, y_2) \stackrel{\text{def}}{=} 2x_1^2 - y_1 \quad \text{且} \quad g_2(x_1, y_1, x_2, y_2) \stackrel{\text{def}}{=} y_2 - x_2 + 1, \quad (4.7)

满足拉格朗日乘数定理的应用条件：最小化点存在，且函数 $f, g_1$ 和 $g_2$ 均为 $C^\infty$ 类。

检查 $U$ 的点是否为向量函数 $g = (g_1, g_2)$ 的正则点总是个好主意。雅可比矩阵为

DG(x) = \begin{bmatrix} 4x_1 & -1 & 0 & 0 \\ 0 & 0 & -1 & 1 \end{bmatrix}.

对任意 $y = (y_1, y_2) \in \mathbb{R}^2$，选取 $z = (0, -y_1, 0, y_2)$，此时 $DG(x)z = (y_1, y_2)$。因此 $\mathbb{R}^n$ 的所有点都是 $g$ 的正则点。

在 $\lambda_0 = 1$ 时引入拉格朗日函数：

L(u, \lambda) \stackrel{\text{def}}{=} f(u) + \lambda_1 g_1(u) + \lambda_2 g_2(u). \quad (4.8)

若 $u \in U$ 为局部最小化点，则存在 $(\lambda_1, \lambda_2)$ 使得

\nabla f(u) + \lambda_1 \nabla g_1(u) + \lambda_2 \nabla g_2(u) = 0, \quad g_1(u) = 0 \text{ 且 } g_2(u) = 0.

这给出以下方程组：

$$
\begin{aligned}
2(x_1 - x_2) + 4\lambda_1 x_1 &= 0 \tag{4.9} \\
2(y_1 - y_2) - \lambda_1 &= 0 \tag{4.10} \\
2(x_2 - x_1) - \lambda_2 &= 0 \tag{4.11} \\
2(y_2 - y_1) + \lambda_2 &= 0 \tag{4.12} \\
2x_1^2 - y_1 &= 0 \tag{4.13} \\
y_2 - x_2 + 1 &= 0. \tag{4.14}
\end{aligned}
$$

由 (4.9) 和 (4.10)，以及 (4.10)-(4.12)，得

$$
\begin{aligned}
2\lambda_1 x_1 &= x_2 - x_1 = \frac{\lambda_2}{2} \tag{4.15} \\
\frac{\lambda_1}{2} = y_1 - y_2 = \frac{\lambda_2}{2} = x_2 - x_1 &\Rightarrow \boxed{\lambda_1 = \lambda_2.} \tag{4.16}
\end{aligned}
$$

若 $\lambda_1 = \lambda_2 = 0$，则由 (4.15)-(4.16) 得 $x_2 = x_1$ 且 $y_2 = y_1$。由 (4.13) 和 (4.14) 得

$2x_1^2 = y_1 \text{ 且 } x_1 - y_1 - 1 = 0 \Rightarrow 2x_1^2 - x_1 + 1 = 0.$

但这种情况不可能发生，因为最后一个方程无实数解。因此，$\lambda_1 = \lambda_2 \neq 0$，由 (4.15) 得

$2\lambda_1 x_1 = \frac{\lambda_2}{2} \Rightarrow \boxed{x_1 = \frac{1}{4}} \text{ 且 } y_1 = 2x_1^2 = \frac{1}{8}.$

由 (4.16) 得

$y_1 - y_2 = x_2 - x_1 \Rightarrow \frac{1}{8} - y_2 = x_2 - \frac{1}{4} \Rightarrow \boxed{y_2 + x_2 - \frac{3}{8} = 0}.$

最后，剩下两个方程

$y_2 - x_2 + 1 = 0 \text{ 且 } y_2 + x_2 - \frac{3}{8} = 0 \Rightarrow y_2 = -\frac{5}{16} \text{ 且 } x_2 = y_2 + 1 = \frac{11}{16}.$

因此，最小化点是唯一的：

$(x_1, y_1) = \left(\frac{1}{4}, \frac{1}{8}\right) \text{ 且 } (x_2, y_2) = \left(\frac{11}{16}, -\frac{5}{16}\right).$

计算下确界

$$
\begin{aligned}
f(x_1, y_1, x_2, y_2) &= (x_2 - x_1)^2 + (y_2 - y_1)^2 = 2(x_2 - x_1)^2 \\
&= 2 \left| \frac{11}{16} - \frac{4}{16} \right|^2 = 2 \left| \frac{7}{16} \right|^2
\end{aligned}
$$

$\text{最小距离} = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2} = \frac{7}{16}\sqrt{2}.$





## 练习 5.4

### (i)
求函数的局部极小值
\( f(x) = (x_1 - 3)^2 + (x_2 - 4)^2 \)
在约束条件下
\( U_0 = \left\{ (x_1, x_2) \in \mathbb{R}^2 : x_1^2 + x_2^2 \le 1 \right\} \)。

### (ii)
引入额外变量 \( x_3 \) 并将约束 \( U_0 \) 转换为
\( U_1 = \left\{ (x_1, x_2, x_3) \in \mathbb{R}^3 : x_1^2 + x_2^2 + x_3^2 = 1 \right\} \)。

求函数的局部极小值
\( f(x_1, x_2, x_3) = (x_1 - 3)^2 + (x_2 - 4)^2 \)

关于 \( U_1 \)。

### (iii)
通过比较 (i) 和 (ii) 的结果，你可以得出什么结论？

### Answer. (i)
函数 \( f \) 在 \( \mathbb{R}^2 \) 上是多项式，因此是连续的。约束集是闭的且有界的。所以，根据魏尔斯特拉斯定理（第 2 章定理 2.1），\( f \) 在 \( U_0 \) 上存在极小化点和极大化点。

由于 \( f \) 是 Fréchet 可微的，且约束函数

\( g(x_1, x_2) \stackrel{\text{def}}{=} x_1^2 + x_2^2 - 1 \)

属于 \( C^1 \) 类，极小化点满足卡鲁什-库恩-塔克定理（第 5 章定理 3.1）的条件。约束函数是凸的，且第 5 章定理 3.2(ii) 中的斯莱特条件在点 \( (0,0) \) 处得到验证：

\( g(0,0) = -1 < 0 \)。

我们可以取 \( \lambda_0 = 1 \)。这给出了以下等式和不等式系统：存在 \( \lambda \) 使得

\[
\begin{aligned}
\lambda &\ge 0, & x_1^2 + x_2^2 - 1 &\le 0, & \lambda (x_1^2 + x_2^2 - 1) &= 0 \\
2(x_1 - 3) + 2\lambda x_1 &= 0 \\
2(x_2 - 4) + 2\lambda x_2 &= 0.
\end{aligned}
\] (4.17)

当 \( \lambda = 0 \) 时，对 \( (x_1, x_2) = (3, 4) \) 违反约束 \( x_1^2 + x_2^2 - 1 \le 0 \)。因此，\( \lambda > 0 \) 且 \( x_1^2 + x_2^2 = 1 \)。我们得到

\( (1 + \lambda)x_1 = 3 \quad \text{且} \quad (1 + \lambda)x_2 = 4 \)

\( \Rightarrow (1 + \lambda)^2 [x_1^2 + x_2^2] = 3^2 + 4^2 = 5^2 \Rightarrow |1 + \lambda| = 5 \)。

由于 \( \lambda > 0 \)，我们有 \( 1 + \lambda > 0 \) 且 \( \lambda = 4 \)。因此，\( (x_1, x_2) = (3/5, 4/5) \)。

### (ii)
函数 \( f_1(x_1, x_2, x_3) = (x_1 - 3)^2 + (x_2 - 4)^2 \) 作为 \( \mathbb{R}^3 \) 上的多项式函数是连续的。集合 \( U_1 \) 是 \( \mathbb{R}^3 \) 中的紧致单位球面。根据魏尔斯特拉斯定理，\( f \) 在 \( U_1 \) 上存在全局极小化点和全局极大化点。

由于 \( f_1 \) 是 Fréchet 可微的，且约束函数

\( g_1(x_1, x_2, x_3) \stackrel{\text{def}}{=} x_1^2 + x_2^2 + x_3^2 - 1 \)

属于 \( C^1 \) 类，极小化点满足拉格朗日乘数定理的条件。\( U_1 \) 的所有点都是 \( g_1 \) 的正则点，因为

\( \forall x_1, x_2, x_3 \in U_1, \quad \nabla g_1(x_1, x_2, x_3) = 2(x_1, x_2, x_3) \neq (0, 0, 0). \)

因此我们可以选择 \( \lambda_0 = 1 \)。这给出了以下方程组：存在 \( \lambda \in \mathbb{R} \) 使得

\( x_1^2 + x_2^2 + x_3^2 - 1 = 0 \)
\( 2(x_1 - 3) + 2\lambda x_1 = 0 \)
\( 2(x_2 - 4) + 2\lambda x_2 = 0 \)
\( 2\lambda x_3 = 0. \)

如果我们选择 \( \lambda = 0 \)，则 \( (x_1, x_2, x_3) = (3, 4, x_3) \) 违反约束。由此我们得出 \( \lambda \neq 0 \) 且 \( x_3 = 0 \)。我们得到

\( (1 + \lambda)x_1 = 3 \text{ 且 } (1 + \lambda)x_2 = 4 \)
\( \Rightarrow (1 + \lambda)^2 [x_1^2 + x_2^2 + x_3^2] = 3^2 + 4^2 = 5^2 \Rightarrow |1 + \lambda| = 5. \)

如果 \( \lambda > 0 \)，则 \( 1 + \lambda > 0 \) 且 \( \lambda = 4 \)。因此 \( (x_1, x_2, x_3) = (3/5, 4/5, 0) \) 且

\( f_1(3/5, 4/5, 0) = (3/5 - 3)^2 + (4/5 - 4)^2 \)
\( = (12/5)^2 + (16/5)^2 = (4/5)^2 [3^2 + 4^2] = 16. \)

如果 \( \lambda < 0 \)，则 \( 1 + \lambda < 0 \) 且 \( \lambda = -6 \)。因此 \( (x_1, x_2, x_3) = (-3/5, -4/5, 0) \) 且

\( f_1(-3/5, -4/5, 0) = (-3/5 - 3)^2 + (-4/5 - 4)^2 \)
\( = (18/5)^2 + (24/5)^2 = (6/5)^2 [3^2 + 4^2] = 36. \)

由于全局极小化点和全局极大化点的存在性，第一个点是极小化点，第二个点是极大化点。

### (iii)
观察到两个问题在 \( \mathbb{R}^2 \) 中给出相同的极小化点。变量 \( x_3 \) 被称为松弛变量。当约束函数为正时，其引入将需要卡鲁什-库恩-塔克定理的不等式约束转变为需要拉格朗日乘数定理的等式约束，但它在解中引入了局部极大值。

## 练习 5.5

求函数的局部极小值

\( f(x) = 2x_1^2 + x_2^2 - 2x_1 + 4x_2, \quad x = (x_1, x_2) \in \mathbb{R}^2 \)

关于

\( U_0 = \mathbb{R}^2, \)
\( U_1 = \left\{ (x_1,x_2) \in \mathbb{R}^2 : g(x_1,x_2) = 1 - x_1^2 + x_2 \leq 0 \right\}, \)
\( U_2 = \left\{ (x_1,x_2) \mid x_1 \geq 0, x_2 \geq 0 \right\}. \)

### Answer. (i)
函数 \( f \) 是连续的，因为它是多项式。它在无穷远处具有增长性质：

\( f(x) = 2x_1^2 + x_2^2 - 2x_1 + 4x_2 \geq x_1^2 + x_2^2 - \left[ \sqrt{2x_1^2 + 4^2} \right]^{1/2} \left[ \sqrt{x_1^2 + x_2^2} \right]^{1/2} \geq \|x\|^2 - 5\|x\| \to \infty \)

当 \( \|x\| \to \infty \) 时。根据第 2 章定理 5.4，\( f \) 的下级集有界。由于 \( U_0, U_1 \) 和 \( U_2 \) 都是闭集，根据第 2 章定理 5.3(i)，存在全局极小化点。

函数 \( f \) 是二次的且无限可微：

\( \nabla f(x) = \begin{bmatrix} 4x_1 - 2 \\ 2x_2 + 4 \end{bmatrix} \text{ 且 } Hf(x) = \begin{bmatrix} 4 & 0 \\ 0 & 2 \end{bmatrix} > 0. \)

由于其黑森矩阵是正定的，\( f \) 在 \( \mathbb{R}^2 \) 上是严格凸的。

根据第 4 章定理 2.2，在 \( U_0 = \mathbb{R}^2 \) 中存在唯一的极小化点，它是以下方程的解：

\( \nabla f(x) = 0 \Rightarrow \begin{bmatrix} 4x_1 - 2 \\ 2x_2 + 4 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix} \Rightarrow x_1 = \frac{1}{2} \text{ 且 } x_2 = -2. \)

对于 \( U_1 \)，我们有一个不等式约束，并应用卡鲁什-库恩-塔克定理（第 5 章定理 3.1）。存在 \( \lambda_0 \geq 0 \) 和 \( \lambda \geq 0 \)，且不全为零，使得

\( \lambda_0 \nabla f(x) + \lambda \nabla g(x) = 0, \quad g(x) \leq 0, \quad \lambda g(x) = 0 \)
\( \lambda_0 \begin{bmatrix} 4x_1 - 2 \\ 2x_2 + 4 \end{bmatrix} + \lambda \begin{bmatrix} -2x_1 \\ 1 \end{bmatrix} = 0, \quad 1 - x_1^2 + x_2 \leq 0, \quad \lambda (1 - x_1^2 + x_2) = 0. \)

如果 \( \lambda_0 = 0 \)，从第二行我们得到矛盾 \( \lambda = 0 \)。因此我们可以取 \( \lambda_0 = 1 \)。结果为，

\( x_2 = -\frac{1}{2}(\lambda + 4) \text{ 且 } (2 - \lambda)x_1 = 1 \)

这意味着 \( x_2 \leq -2 \)。不等式

\( 1 - x_1^2 + x_2 \leq 1 - x_1^2 - 2 = -x_1^2 - 1 \leq -1 \text{ 因此 } \lambda = 0 \)

来自最后一个等式。我们得到 \( x_1 = 1/2 \) 和 \( x_2 = -2 \)。因此，约束是非活跃的。

至于最后一种情况，\( U_2 \) 是 0 处的凸锥且 \( f \) 是凸的。因此，我们可以应用第 4 章定理 2.2 的推论 1(iii)：

\( x \in U_2, \quad \nabla f(x) \cdot x = 0, \quad \forall y \in U_2, \nabla f(x) \cdot y \geq 0. \)

这转化为

\( x_1 \ge 0, x_2 \ge 0, \begin{bmatrix} 4x_1 - 2 \\ 2x_2 + 4 \end{bmatrix} \cdot \begin{bmatrix} x_1 \\ x_2 \end{bmatrix} = 0 \)
\( \forall y_1 \ge 0 \text{ 且 } \forall y_2 \ge 0, \begin{bmatrix} 4x_1 - 2 \\ 2x_2 + 4 \end{bmatrix} \cdot \begin{bmatrix} y_1 \\ y_2 \end{bmatrix} \ge 0. \)

令 \( y_2 = 0 \) 然后 \( y_1 = 0 \) 以得到

\( x_1 \ge 0, 4x_1 - 2 \ge 0, x_1(4x_1 - 2) = 0 \)
\( x_2 \ge 0, 2x_2 + 4 \ge 0, x_2(2x_2 + 4) = 0. \)

如果 \( x_1 = 0 \)，第一行中的第二个不等式被违反。因此，\( 4x_1 - 2 = 0 \) 且 \( x_1 = 1/2 \)。如果 \( 2x_2 + 4 = 0 \)，则 \( x_2 < 0 \)，且不等式 \( x_2 \ge 0 \) 被违反。最终 \( x_2 = 0 \)。

## 练习 5.6

求函数的极小化点

\( f(x) = |x|^5 - 5x \)

关于集合

\( U = \{ x \in \mathbb{R} : g(x) = x^2 - 8x + 15 \le 0 \}. \)

### Answer.
函数 \( f \) 是连续的，集合 \( U \) 是闭集。此外，

\( x^2 - 8x + 15 = (x - 4)^2 - 16 + 15 = (x - 4)^2 - 1. \)

很容易看出 \( 4 \in U \) 且 \( U \) 是有界的，因为对于 \( U \) 中的所有 \( x \),

\( (x - 4)^2 - 1 = x^2 - 8x + 15 \le 0 \Rightarrow |x - 4|^2 \le 1 \Rightarrow |x| \le 5. \)

\( U \) 是紧致的，根据魏尔斯特拉斯定理（第 2 章定理 2.1），存在全局极小化点和全局极大化点。

我们在第 3 章练习 7.3 中已经看到，\( f \) 至少是两次可微的，且当 \( n = 5 \) 时，

\( \forall x \in \mathbb{R}, \frac{df}{dx}(x) = 5x|x|^3, \frac{d^2f}{dx^2}(x) = 20|x|^2 \ge 0. \)

因此，函数 \( f \) 在 \( \mathbb{R} \) 上是凸的且属于 \( C^2 \) 类。函数 \( g \) 在 \( \mathbb{R} \) 上是凸的且属于 \( C^\infty \) 类。因此，由函数 \( g \) 指定的集合 \( U \) 是凸且紧致的。

第 3 章定理 3.2(iii) 中的斯莱特条件在点 \( x = 4 \) 处得到验证，其中 \( g(4) = -1 < 0 \)。因此，我们可以在第 5 章卡鲁什-库恩-塔克定理（定理 3.1）中取 \( \lambda_0 = 1 \)。

我们得到以下方程组：存在 \( \lambda \) 使得

\( \lambda \ge 0, (x - 4)^2 - 1 \le 0, \lambda [(x - 4)^2 - 1] = 0, 5x|x|^3 + 2\lambda(x - 4) = 0. \)

如果 \( \lambda = 0 \)，则 \( 5x|x|^3 = 0 \)，\( x = 0 \)，且条件 \( (x - 4)^2 - 1 \le 0 \) 被违反。因此，\( \lambda > 0 \) 且 \( (x - 4)^2 - 1 = 0 \)，这给出 \( x = 3 \) 或 \( x = 5 \)。对于 \( x = 5 \)，条件 \( 5x|x|^3 + 2\lambda(x - 4) = 0 \) 被违反，因为 \( \lambda > 0 \) 且 \( 5x|x|^3 + 2\lambda \ge 2\lambda > 0 \)。因此，极小化点是 \( x = 3 \)。





## 练习 5.7

设 \( A \) 为正定对称 \( 2 \times 2 \) 矩阵，\( b \) 为范数为 1 的 \( \mathbb{R}^2 \) 向量，\( c \in \mathbb{R} \) 为标量。定义椭圆 \( E \) 和直线 \( L \)：

\( E \stackrel{\text{def}}{=} \left\{ x = \begin{bmatrix} x_1 \\ x_2 \end{bmatrix} : Ax \cdot x \le 1 \right\}, \quad L \stackrel{\text{def}}{=} \left\{ y = \begin{bmatrix} y_1 \\ y_2 \end{bmatrix} : b \cdot y = c \right\}. \) (4.19)

- (i) 证明存在点 \( (x, y) \in E \times L \)，使得 \( E \) 与 \( L \) 之间的距离 \( \|x - y\| \) 取得最小值。

- (ii) 证明，若 \( E \cap L = \varnothing \)，则最小化点由下式给出

  \( x = \frac{c}{|c|} \frac{1}{\sqrt{A^{-1}b \cdot b}} A^{-1}b \in E \quad \text{and} \quad y = x + \frac{c}{|c|} \left( |c| - \sqrt{A^{-1}b \cdot b} \right) b \in L, \)

  且 \( |c| > \sqrt{A^{-1}b \cdot b} \)，最小距离由下式给出

  \( \|x - y\| = |c| - \sqrt{A^{-1}b \cdot b}. \)

答。(i) 选取椭圆 \( E \) 上一点 \( x \) 与直线 \( L \) 上一点 \( y \) 之间距离的平方作为目标函数：

\( f(x, y) \stackrel{\text{def}}{=} \|x - y\|^2 = |x_1 - y_1|^2 + |x_2 - y_2|^2. \) (4.20)

它是连续的。由约束条件给出的集合

\( U \stackrel{\text{def}}{=} \left\{ (x, y) \in \mathbb{R}^2 \times \mathbb{R}^2 : g_1(x, y) \stackrel{\text{def}}{=} Ax \cdot x - 1 \le 0 \text{ and } g_2(x, y) \stackrel{\text{def}}{=} b \cdot y - c = 0 \right\} \)

是闭集，因为它由连续函数定义，但不是有界集。

幸运的是，函数 \( f \) 相对于 \( U \) 具有有界下截面。确实，选取 \( f(0, cb) = c^2 \) 和下截面 \( U_c = \{(x, y) \in U : f(x, y) \le c^2 \} \neq \varnothing \)。由于 \( A \) 是正定的，存在 \( \alpha > 0 \) 使得 \( \alpha \|x\|^2 \le Ax \cdot x \le 1 \)。因此，\( \|y\| \le \|y - x\| + \|x\| \le |c| + 1/\sqrt{\alpha} \) 且 \( U_c \) 是有界的。综上所述，\( f \) 在 \( U \) 中存在极小点。

(ii) 我们现在对混合情况使用第 5 章定理 4.1。存在 \( \lambda_0 \ge 0, \lambda \ge 0 \) 和 \( \mu \in \mathbb{R} \)，不全为零，使得

\( 2\lambda_0(x - y) + 2\lambda Ax = 0 \quad \text{and} \quad 2\lambda_0(y - x) + \mu b = 0 \)
\( \lambda \ge 0, Ax \cdot x \le 1, \lambda(Ax \cdot x - 1) = 0 \quad \text{and} \quad b \cdot y = c. \) (4.21)

若 \( \lambda_0 = 0 \)，则

\( \lambda Ax = 0 \Rightarrow 0 = \lambda Ax = 0 \cdot x = \lambda \)
\( \mu b = 0 \text{ and } \|b\| = 1 \Rightarrow \mu = 0 \)

这与至少一个乘数不为零的事实矛盾。因此令 \( \lambda_0 = 1 \)。

若 \(\mu = 0\)，则 \(x = y\) 且存在交点 \(E \cap L \neq \varnothing\)。若 \(\mu \neq 0\)，则 \(x \neq y\)，无交点，且 \(2\lambda Ax + \mu b = 0\) 蕴含 \(\lambda > 0\) 以及

\(x = -\frac{\mu}{2\lambda} A^{-1}b, \quad Ax \cdot x = 1, \quad b \cdot y = c \Rightarrow \left| \frac{\mu}{2\lambda} \right| = \frac{1}{\sqrt{A^{-1}b \cdot b}}.\)

回到 (4.21)

\([2(x-y) + 2\lambda Ax] \cdot x = 0\)
\([2(y-x) + \mu b] \cdot y = 0\)
\(\Rightarrow \begin{cases} 2\|x-y\|^2 + 2\lambda + \mu c = 0 \\ \frac{\|x-y\|^2}{2\lambda} + 1 + \frac{\mu}{2\lambda} c = 0 \\ \Rightarrow 1 < -\frac{\mu}{2\lambda} c \Rightarrow c \neq 0 \end{cases}\)

由于 \(\|x - y\| > 0\)。特别是，我们得到关键条件

\(1 < -\frac{\mu}{2\lambda} c = \left| \frac{\mu}{2\lambda} \right| |c| \Rightarrow |c| > \sqrt{A^{-1}b \cdot b}\)
\(cx = -c \frac{\mu}{2\lambda} A^{-1}b = |c| \left| \frac{\mu}{2\lambda} \right| A^{-1}b \Rightarrow \boxed{x = \frac{c}{|c|} \frac{1}{\sqrt{A^{-1}b \cdot b}} A^{-1}b}\)

因此，由于 \(|c| > \sqrt{A^{-1}b \cdot b}\)，我们得到

\(y = x - \frac{\mu}{2} \Rightarrow c = b \cdot y = b \cdot x - \frac{\mu}{2} = \frac{c}{|c|} \sqrt{A^{-1}b \cdot b} - \frac{\mu}{2}\)
\(\Rightarrow \frac{\mu}{2} = c - \frac{c}{|c|} \sqrt{A^{-1}b \cdot b} = \frac{c}{|c|} [c - \sqrt{A^{-1}b \cdot b}]\)
\(\Rightarrow \|y - x\| = \left| \frac{\mu}{2} \right| = |c| - \sqrt{A^{-1}b \cdot b} > 0\)
\(y = \frac{c}{|c|} \left[ \frac{1}{\sqrt{A^{-1}b \cdot b}} A^{-1}b + \left( |c| - \sqrt{A^{-1}b \cdot b} \right) b \right].\)

若 \(|c| \le \sqrt{A^{-1}b \cdot b}\)，则 \(\mu = 0\)，存在交点 \(E \cap L \neq \varnothing\)，且 \(\|y - x\| = 0\).

## 参考文献

- I. ADLER
  [1], 线性规划问题与零和博弈的等价性,
  http://www.optimization-online.org, 2010年6月.

- P. ALART, O. MAISONNEUVE, and R. T. ROCKAFELLAR
  [1], 非光滑力学与分析：理论与数值进展, Springer-Verlag, Berlin, 2006.

- J.-P. AUBIN and A. CELLINA
  [1], 微分包络, Springer-Verlag, Berlin, 1984.

- J.-P. AUBIN and H. FRANKOWSKA
  [1], 集合值分析, Birkhäuser, Boston, 1990.

- M. BARBUT, B. LOCKER, L. MAZILAK, and P. PRIOURET
  [1], 保罗·列维 - 莫里斯·弗雷歇五十年数学通信（107封信件）, Birkhäuser, Boston, 1990.

- A. BASTIANI
  [1], 无穷维可微应用与可微流形, J. Analyse Math. 13 (1964), 1–114.

- L. D. BERKOVITZ
  [1], R^n 中的凸性与优化, Pure and Applied Mathematics (New York). Wiley-Interscience [John Wiley & Sons], New York, 2002.

- G. BEVERIDGE and R. SCHECHTER
  [1], 优化：理论与实践, McGraw-Hill Book Co., New York, 1970.

- E. BLUM and W. OETTLI
  [1], 二次规划存在性定理的直接证明, Operations Research 20, No. 1 (1972), 165–167.

- F. BONNANS
  [1], 连续优化, Dunod, Paris, 2006.

- F. BONNANS and A. SHAPIRO
  [1], 优化问题的扰动分析, Springer Series in Operations Research, Springer-Verlag, New York, 2000.

- É. BOREL
  [1]. 概率论及其应用论纲。随机游戏的应用，与让·维尔合作撰写, Gauthier-Villars, Paris, 1938.

- J. M. BORWEIN and A. S. LEWIS
  [1]. 凸分析与非线性优化。理论与实例, CMS（加拿大数学学会）数学丛书，第 3 卷, Springer-Verlag, New York, 2000.

- G. BOULIGAND
  [1]. 无超极点曲面, Ann. Soc. Polon. Math. 9 (1930), 32–41.
  [2]. 直接无穷小几何导论, Gauthier-Villars, Paris, 1932.

- S. BOYD and L. VANDENBERGHE
  [1]. 凸优化, Cambridge University Press, Cambridge, 2004.

- P. CANNARSA and C. SINESTRARI
  [1]. 半凹函数、汉密尔顿-雅可比方程与最优控制, 非线性微分方程及其应用进展，第 58 卷, Birkhäuser Boston, Boston, 2004.

- J. CARISTI
  [1]. 满足内向条件的映射定点定理, Trans. Amer. Math. Soc. 215 (1976), 241–251.

- J. CARISTI and W. A. KIRK
  [1]. 几何定点理论与内向条件，载于“度量与线性空间的几何（密歇根州立大学会议论文集，东兰辛，密歇根州，1974）”，第 74–83 页, 数学讲义，第 490 卷, Springer, Berlin, 1975.

- F. H. CLARKE
  [1]. 最优控制与变分法中非光滑问题的必要条件, 华盛顿大学博士论文, 1973.
  [2]. 优化与非光滑分析, John Wiley and Sons, New York, Chichester, Brisbane, Toronto, Singapore, 1983.

- T. CLAUSEN
  [1]. 建筑柱的形式，载于“数学与天文学文集” I (1849–1853), 279–284.

- L. COLLAZ and W. WETTERLING
  [1]. 优化问题，（德文）海德堡手册，第 15 卷. Springer-Verlag, Berlin-New York 1966（第二版 1971）。P. Wadsack 英文翻译。优化问题。应用数学科学，第 17 卷, Springer-Verlag, New York-Heidelberg, 1975.

- S. J. COX
  [1]. 理想柱的形状, Math. Intelligencer (1) 14 (1992), 16–24.
  [2]. 多重特征值处的广义梯度, J. Funct. Anal. (1) 133 (1995), 30–40.





## S. J. Cox, B. Kawohl and P. X. Uhlig

- [1], *导体的最优绝缘*, J. Optim. Theory Appl. (2) **100** (1999), 253–263.

## S. J. Cox and C. M. McCarthy

- [1], *最高柱的形状*, SIAM J. Math. Anal. (3) **29** (1998), 547–554.

## S. J. Cox and M. L. Overton

- [1], *抗屈曲柱的最优设计*, SIAM J. Math. Anal. (2) **23** (1992), 287–325.

## G. B. Dantzig

- [1], *线性结构中的规划*, U. S. Air Force Comptroller, USAF, Washington, D.C., 1948.
- [2], *规划问题与博弈问题等价性证明*, 载于“生产与分配的活动分析”, T. C. Koopmans (编), John Wiley & Sons, New York, 1951.
- [3], *线性函数在线性不等式约束下的极大化*, 载于“生产与分配的活动分析”, T. C. Koopmans (编), John Wiley & Sons, New York, 1951, 第 339–347 页.
- [4], *线性规划及其扩展*, Princeton University Press, 普林斯顿, 1963.

## M. C. Delfour and J.-P. Zolésio

- [1], *形状与几何：度量、分析、微积分与优化*, SIAM 设计与控制前沿系列, SIAM, 费城, PA, 2011, 第二版.

## V. F. Demyanov and A. M. Rubinov

- [1], *构造非光滑分析*, Peter Lang Verlag, 纽约, 1995.

## U. Dini

- [1], *实变量函数理论基础*, 比萨 T. Nistri, 1878（实变量函数理论基础）（德文译本：*实变量函数理论基础*, Teubner, 1892）.

## A. Dontchev and R. T. Rockafellar

- [1], *隐函数与解映射：变分分析视角*, Springer 数学专著系列. Springer, 多德雷赫特, 2009.

## A. Ja. Dubovitskii and A. A. Milyutin

- [1], *带约束的极值问题*, (俄语) Ž. Vyčisl. Mat. i Mat. Fiz. **5** (1965), 395–453.

## M. Durea

- [1], *受扰向量均衡问题近似解的存在性与稳定性*, 数学分析及其应用杂志 **333**, 第 2 期 (2007), 1165–1179.

## I. Ekeland

- [1], *变分原理*, 数学分析及其应用杂志 **47**, 第 2 期 (1974), 324–353.
- [2], 非凸极小化问题, 美国数学学会公报 1 (1979), 443–474.

## I. EKELAND and R. TEMAM

- [1], 凸分析与变分问题, Dunod Gauthier-Villars, 巴黎, 1974. 英文译本：凸分析与变分问题, North-Holland Publishing Co., 阿姆斯特丹-牛津; American Elsevier Publishing Co., 纽约, 1976（修订重印, SIAM, 费城, 1999）.

## L. EULER

- [1], 寻找具有极大或极小性质曲线的方法，或以最广义意义接受的等周问题的解, 1744 [具有极大或极小性质曲线发现方法，或以最广义意义接受的等周问题的解]. Opera Omnia: 第 1 系列, 第 24 卷 (1952), 1–308.

## J. FARKAS

- [1], 关于简单不等式理论, 纯粹与应用数学杂志 124 (1902), 1–27.

## W. FENCHEL

- [1], 关于共轭凸函数, 加拿大数学杂志 1 (1949), 73–77.
- [2], 凸锥、集合与函数, 油印讲义, 普林斯顿大学, 普林斯顿, NJ, 1951.
- [3], 关于凸集与极性的注释, Lunds Univ. Mat. Sem. (增刊) (1952), 82–89.
- [4], 关于具有规定水平逼近性的凸函数, Math. Z. 63 (1956), 496–506.

## W. FENCHEL and T. BONNESSEN

- [1], 凸体理论, 数学及其边缘结果, 第 3 卷. 柏林. Julius Springer 出版社, 1931.
- [2], 凸体理论, Chelsea Publishing Co., 布朗克斯, 纽约, 1971.
- [3], 凸体理论, Springer-Verlag, 柏林, 1974.
- [4], 凸体理论, L. Boron, C. Christenson 和 B. Smith (编), BCS Associates, 莫斯科, 爱达荷州, 1987.

## J. FERGUSON

- [1], 变分法及其应用简史, 维多利亚大学, 加拿大, 2004 (arXiv:math/0402357).

## P. DE FERMAT

- [1], 寻找极大与极小的方法, Varia opera mathematica, 1679. (该方法最初于 1638 年写信给梅森，该方法的首次印刷出版出现在赫里贡撰写的《Supplementum Curvas Mathematici》第五卷 (1642) 中，并于 1679 年出现在费马的 Varia opera mathematica 中，标题为 Methodus ad disquirendam maximam et minima，随后是 De tangentibus linearum curvarum)。拉丁文电子版：http://fr.wikipedia.org/wiki/Œuvres_de_Fermat_-_Livre_I_-_Maxima_et_Minima.
- [2], 曲线切线, Varia opera mathematica, 1679.

## W. H. FLEMING

- [1], 多元函数, Addison-Wesley, 里丁, 马萨诸塞州, 1965.

## M. FORTIN and Z. MGHAZI

- [1], 斯托克斯问题混合单元分析. I. 一般结果 (法语) [斯托克斯问题混合单元分析. I. 一般结果], Numer. Math. 62 (1992), 149–160.
- [2], 斯托克斯问题混合单元分析. II. 构造与误差估计 (法语) [斯托克斯问题混合单元分析. II. 构造与误差估计], Numer. Math. 62 (1992), 第 2 期, 161–188.

## M. FRANK and P. WOLFE

- [1], 二次规划算法, Naval Res. Log. Quart. 3 (1956), 95–110.

## M. FRÉCHET

- [1], 关于全微分概念, Nouv. Ann. Math. 12 (1912), 385–403 及 433–449.
- [2], 一般分析中的微分概念. Ann. C. R. Norm. XLII (1925), 293–323.
- [3], 关于微分概念. 纯粹与应用数学杂志 16 (1937), 233–250.

## R. GATEAUX

- [1], 关于连续泛函的表示, Rend. Acc. Linc. 22-2 (1913), 646–648.
- [2], 关于连续泛函与解析泛函, Comptes rendus de l'academie des sciences (Paris) 157 (1913), 325–327.
- [3], 关于连续泛函的表示, Rend. Acc. Linc. 23-1 (1914), 310–315.
- [4], 关于逼近的整阶泛函, Rend. Acc. Linc. 23-1 (1914), 405–408.
- [5], 满足闭合条件的连续泛函表示, Rend. Acc. Linc. 23-1 (1914), 481–486.
- [6], 关于函数域中的积分概念与势理论, Bulletin de la Société Mathématique de France 47 (1919), 47–67 (随后是 P. Lévy 的注释 67–70).
- [7], 无穷多自变量的函数, Bulletin de la Société Mathématique de France 47 (1919), 70–96.
- [8], 关于泛函计算的各种问题, Bulletin de la Société Mathématique de France 50 (1922), 1–37.

## I. V. GIRSANOV

- [1], 极值问题数学理论讲座, Springer-Verlag, 纽约, 1974.

## J. HADAMARD

- [1], 变分法讲义. 第 I 卷, Hermann, 巴黎, 1910.
- [2], 教学中的微分概念, Scripta Univ. Ab. Bib., Heliosolymitanarum, 耶路撒冷, 1923. 载于《数学公报》19, 第 236 期 (1955), 341–342.

## G. HADLEY

- [1], 非线性与动态规划, Addison–Wesley 出版公司, 里丁, 马萨诸塞州, 1964.

## M. R. HESTENES

- [1], 优化理论：有限维情况, J. Wiley–Interscience, 纽约, 1975.

## M. R. HESTENES AND E. STIEFEL

- [1], 求解线性系统的共轭梯度方法, J. Res. Natl. Bur. Stand. 49 (1952), 409–436.

## M. INTRIGILATOR

- [1], 数学优化与经济理论, Prentice–Hall, 埃格尔伍德克利夫斯, NJ, 1971.

## A. D. IOFFE

- [1], 度量正则性与次微分微积分, (俄语) Uspekhi Mat. Nauk 55 (2000), 第 3 期 (333), 103–162; 译文见 Russian Math. Surveys 55 (2000), 第 3 期, 501–558.

## A. D. IOFFE AND V. M. TIKHOMIROV

- [1], 极值问题理论, (俄语) 非线性分析及其应用系列, Izdat. “Nauka”, 莫斯科, 1974. Karol Makowski 英文译本：极值问题理论, 数学及其应用研究, 6. North–Holland Publishing Co., 阿姆斯特丹–纽约, 1979.

## G. G. JOSEPH

- [1], 孔雀的冠冕, Princeton University Press, 普林斯顿, NJ, 2000, 第 298–300 页.

## L. V. KANTOROVICH

- [1], 生产组织与计划的数学方法, 列宁格勒国立大学出版社, 列宁格勒, 俄罗斯, 1939.
- [2], 求解某些类极值问题的新方法, Doklady Akad Sci USSR 28 (1940), 211–214.

## W. KARUSH

- [1], 多元函数在不等式为侧条件下的极小值, 硕士论文, 芝加哥大学, 1939.

## J. KOWALIK AND M. OSBORNE

- [1], 无约束优化问题方法, American Elsevier Publishing Co., 纽约, 1968.

## H. W. KUHN AND A. W. TUCKER

- [1], 非线性规划, 载于“第二届伯克利数理统计与概率研讨会论文集”, J. Neyman (编), University of California Press, 伯克利, CA, 1951, 第 481–492 页.





- [2]. 约翰·冯·诺伊曼在博弈论和数学经济学方面的工作，《美国数学学会公报》64，第3期，第2部分（1958），100–122.

## J. L. LAGRANGE

- [1]. 论柱子的形状，收录于《都灵杂集 V.》，123，1770–1773.

- [2]. 解析力学，Courcier，巴黎，1788（剑桥大学出版社再版，2009）.

## S. R. LAY

- [1]. 凸集及其应用，J. Wiley & Sons，纽约，1982（献给 F. A. Valentine 的书）.

## A.-M. LEGENDRE

- [1]. 关于在变分法中区分极大值和极小值的方法的回忆录，[在变分法中区分极大值和极小值的方法]，收录于《皇家科学院史》，1786年，数学与物理回忆录，巴黎，1786年，第7–37页.

## G. W. LEIBNIZ

- [1]. 关于极大值、极小值及切线的新方法，该方法不涉及分数或无理数量，并为这类计算提供了一种卓越的演算类型，《Acta Eruditorum》，1684 [关于极大值和极小值及其切线的新方法，不限于分数或无理数表达式，以及针对这些的一种卓越演算类型].

## B. LEMAIRE

- [1]. 最小-最大问题及其在由线性偏微分方程控制的系统最优控制中的应用，蒙彼利埃大学国家博士论文，法国蒙彼利埃，1970.

## D. G. LUENBERGER

- [1]. 线性与非线性规划导论，Addison-Wesley，马萨诸塞州雷丁，安大略省唐米尔斯，1973；线性和非线性规划，第2版，Addison-Wesley，马萨诸塞州雷丁，安大略省唐米尔斯，1984.

- [2]. 向量空间方法优化，Wiley，纽约，1969.

## O. MANGASARIAN

- [1]. 非线性规划，McGraw–Hill 图书公司，纽约，1969.

## L. MAZLIAK

- [1]. 高等师范学院的幽灵。勒内·加托的生、死与命运，投稿至《数学史》（高等师范学院的幽灵。勒内·加托的生、死与命运，巴黎皮埃尔和玛丽·居里大学，法国，2007）.

- [2]. 私人通信.

## L. MAZLIAK and R. TAZZIOLI

- [1]. 战争中的数学家。伏尔泰拉及其一战期间的法国同事，《阿基米德：科学技术史与哲学新研究》，22，Springer，纽约，2009.

## A. D. MICHAL

- [1]. 线性拓扑空间中的微积分，《美国国家科学院院刊》24（1938），340–342.

## A. A. MILUTIN

- [1]. 获取极值必要条件的一般方案及最优控制问题，（俄语）《数学遗产》25，第5期（155）（1970），110–116.

## B. S. MORDUKHOVICH

- [1]. 变分分析与广义微分。I. 基本理论，《数学基础原理》，第330卷，Springer-Verlag，柏林，2006.

- [2]. 变分分析与广义微分。II. 应用，《数学基础原理》，第331卷，Springer-Verlag，柏林，2006.

## M. NAGUMO

- [1]. 关于常微分方程积分曲线的位置，《日本物理数学学会会刊》24（1942），551–559.

## J. F. NASH

- [1]. 非合作博弈，《数学年鉴》（第2系列）54（1951），286–295.

## I. NEWTON

- [1]. 流数法与无穷级数法，Henry Woodfall，伦敦，1736（写于1671年）.

- [2]. 《自然哲学的数学原理》，1687年和1726年（第三版）[《自然哲学的数学原理》]，定义 [定义]，第 I-11 页：运动公理或定律 [运动公理或定律]，第 12-25 页：论物体运动：第一卷 [论物体运动：第一卷]，第 26-235 页：论物体运动：第二卷 [论物体运动：第二卷]，第 236-400 页：论世界体系：第三卷 [论世界体系：第三卷]，第 401-510 页.

## J. M. ORTEGA and W. C. RHEINBOLDT

- [1]. 多元非线性方程的迭代解法，《应用数学经典》，第30卷，SIAM，费城，2000.

## J.-P. PEINOT

- [1]. 次微分微积分与优化，《泛函分析杂志》27（1978），248–276.

## J. PIERPONT

- [1]. 实变量函数论，第I卷。Ginn and Company，波士顿，纽约，芝加哥，伦敦，亚特兰大，达拉斯，哥伦布，旧金山，1905.

- [2]. 实变量函数论，第II卷。Ginn and Company，波士顿，纽约，芝加哥，伦敦，1912.

## J. A. PLATEAU

- [1]. 仅受分子力作用的液体的实验与理论静力学，Gauthier-Villars，巴黎，1873.

## E. POLAK

- [1]. 优化中的计算方法，Academic Press，纽约，1972.

- [2]. 优化：算法与一致近似，《应用数学科学》，Springer，纽约，1997.

## B.T. POLYAK

- [1]. 优化导论，优化软件公司出版部，纽约，1987.

## R. T. ROCKAFELLAR

- [1]. 凸分析，普林斯顿大学出版社，新泽西州普林斯顿，1972.

## R. T. ROCKAFELLAR and R. J.-B. WETS

- [1]. 变分分析，《数学基础原理》，第317卷，Springer，柏林，1998.

## H. H. ROSENBROCK

- [1]. 寻找函数最大值或最小值的自动方法，《英国计算机杂志》3，（1960），175–184.

## W. RUDIN

- [1]. 数学分析原理，McGraw–Hill，纽约，1964.

## D. L. RUSSELL

- [1]. 优化理论，W.A. Benjamin，纽约，1970.

## L. SCHWARTZ

- [1]. 分析教程，Hermann，巴黎，1967.

## F. SEVERI

- [1]. 关于无穷小拓扑的一些问题，《波兰数学学会年刊》9（1930），97–108.

## J. STOER and C. WITZGALL

- [1]. 有限维中的凸性与优化，第1卷，Springer-Verlag，纽约，1970.

## O. STOLZ

- [1]. 微分与积分计算基础，I，B. G. Teubner，莱比锡，1893（康奈尔大学图书馆典藏）.

## W. TAKAHASHI

- [1]. 推广多值映射不动点定理的存在性定理，收录于《不动点理论与应用（马赛，1989）》，M. Thera 和 J. Baillon 编，第 397–406 页，Pitman 数学研究笔记系列，第 252 卷，Longman Sci. Tech.，哈洛，1991.

## V. M. THOMOROV

- [1]. 极值理论要素，鹿特丹伊拉斯谟大学计量经济学研究所，1997.

## H. TUY

- [1]. 凸分析与全局优化，Kluwer Academic Publishers，多德雷赫特，1998.

## F. A. VALENTINE

- [1]. 凸集，McGraw-Hill，纽约，1964.

## B. VAN BRUNT

- [1]. 变分法，Springer-Verlag，纽约，2004.

## J. VON NEUMANN

- [1]. 论策略博弈理论，《数学年刊》100（1）（1928），295–320。英文翻译：“策略博弈理论”，收录于《博弈论贡献》，第4卷，A. W. Tucker 和 R. D. Luce 编（1959），第 13–42 页.

## J. VON NEUMANN and O. MORGENSTERN

- [1]. 博弈论与经济行为，普林斯顿大学出版社，新泽西州普林斯顿，1944.

## K. WEIERSTRASS

- [1]. 数学著作。剩余卷。论文 I。Mayer & Müller，柏林 1894；第二卷。论文 II。Mayer & Müller，柏林 1895；第三卷。论文 III。Mayer & Müller，柏林 1903.

- [2]. 数学著作。第四卷。关于阿贝尔超越函数理论的讲义。Mayer & Müller，柏林 1902.

- [3]. 数学著作。第七卷。变分法讲义。Akademische Verlagsgesellschaft M. B. H.，莱比锡，1927.

## J. D. WESTON

- [1]. 度量完备性的刻画，《美国数学学会会刊》64（1977），第1期，186–188.

## H. WHITNEY

- [1]. 在临界点连通集上非恒定的函数，《杜克数学杂志》1，第4期（1935），514–517.

## W. H. YOUNG

- [1]. 论微分，《伦敦数学学会会刊》，第2系列，7（1909），157.

- [2]. 微积分基本定理，剑桥大学出版社，剑桥，1910.

## W. ZANGWILL

- [1]. 非线性规划——统一方法，Prentice-Hall，新泽西州恩格尔伍德克利夫斯，1969.

## J.-P. ZOLÉSIO

- [1]. 通过变形识别域，法国尼斯大学国家博士论文，1979.

- [2]. 重复特征值的半导数，收录于《分布式参数结构优化》，第 II 卷（爱荷华城，爱荷华州，1980），E. J. Haug 和 J. Céa 编，第 1457–1473 页，北约先进研究所系列 E：应用科学，50，Sijthoff and Nordhoff，阿尔芬 aan den Rijn，1981（Nijhoff，海牙）.




## 符号索引

- A > 0, 27
- A ≥ 0, 27
- A^T, 191
- aff (U), 45
- argmin, 14
- argmin, 14
- B, 7
- B̄, 7
- B'(x), 7
- B_r(x), 7
- C, 256
- C^0, 271
- Cl B, 8
- C f(x), 197, 199
- cl f(x), 21
- cl usc f(x), 21
- co f, 55
- co U, 35
- co U, 35
- Cp(x), 187
- d̄ f(x; v), 106
- d̄ f(x; v), 106
- ∂ f(x), 235
- θ_global f(x), 235
- d f(x; v), 79
- d f(x; +1), 70
- d f(x; -1), 70
- d^2 f(x; v), 116
- d_H f(x; v), 80
- Dg, 99
- d_H λ(A; B), 167
- dom f, 13
- Du(x), 187
- ∂ U, 8
- d_U, 25, 29, 42, 58
- e_i^#, 6
- epi f, 19
- f*, 51
- f**, 52
- f_U, 14, 20, 36, 38, 58
- f_U', 15
- ∇ f, 87
- H f(x), 117
- I(x), 60, 202, 256
- Im A, 191
- ≥, 212
- ≤, 212
- >, 212
- <, 212
- inf, 5
- inf_{i \in I} f_i, 17
- inf f(U), 13
- int f(U), 13
- int U, 7
- I_U(x), 21, 57
- Ker A, 191
- λ(A), 167
- lsc, 16
- max f(U), 14
- min f(U), 13
- P^{n-1}[0,1], 7
- p_U, 42
- R, 5
- R_+, 5, 204
- R^+, 5, 184
- $\overline{\mathbb{R}}$, 5
- $\mathbb{R}_{++}^n$, 204
- $\mathbb{R}^n$, 6
- $\mathbb{R}^n \setminus B$, 8
- sup, 5
- $\sup_{U \in \mathcal{A}} f_\omega$, 17
- $\sup f(U)$, 13
- $\sigma_U$, 57
- $S_U(x)$, 184
- Sym$_n$, 167
- $T_U^*(x)$, 187
- $T_U(x)$, 181
- $U^*$, 192
- $U^{**}$, 192
- $\overline{U}$, 8
- $U^\perp$, 190
- $(U^\perp)^\perp$, 190
- usc, 16
- $V(x)$, 7
- $X \cdot Y$, 167
- $x \cdot y$, 6

## 索引

- admissible direction, 181
- affine
  - constraints, 202
  - subspace, 43
- basis
  - canonical orthonormal, 6
- bounded
  - lower section, 24
  - upper section, 24
- Carist’s fixed point theorem, 32
- Cauchy sequence, 8
- class
  - C^(0), 113
  - C^(1), 113
  - C^(∞), 102
  - C^(ω), 118
- cone, 169
  - bidual, 192
  - Bouligand, 181
  - Clarke, 187
  - dual, 192
  - Dubovitskiĭ–Milyutin, 187
  - intermediate, 187
- continuous
  - from the left, 70
  - from the right, 70
  - function, 10
- differentiable, 70
  - from the left, 70
  - from the right, 70
- directional derivative, 82
- double inner product, 144, 167
- effective domain, 13
- eigenvalue, 164, 167
- Ekeland’s variational principle, 29
- epigraph, 19
- existence theorem
  - Takahashi, 31
  - Weierstrass, 12
- extremum, 13
- Fenchel primal and dual problems, 60
- Fenchel–Legendre
  - bitransform, 52
  - transform, 51
- Fermat’s rule, 73
- Fréchet
  - differentiable, 88
- function
  - concave, 33
  - conjugate, 52
  - continuous, 10
  - convention, 9
  - convex, 33
  - distance, 58
  - indicator, 21, 58, 60, 61
  - linear, 9
    - associated matrix, 9
  - lower semicontinuous, 16
  - midpoint convex, 41
  - piecewise polynomial, 161
  - proper
  - infimum, 15
  - supremum, 16
- quasiconvex, 39
- real-valued, 9
- Rosenbrock, 159
- semiconcave, 107, 133
- semiconvex, 107, 133
- semidifferentiable, 80
- strictly convex, 40
- strongly convex, 40
- support, 57, 62, 221
- upper semicontinuous, 16
- vector, 9
- game
  - lower value, 218
  - payoff matrix, 212
  - saddle point, 218
  - upper value, 218
  - value, 218
- Gateaux
  - differentiable, 80, 244
- generalized
  - directional derivative, 106, 132
  - lower directional derivative, 106
- gradient, 87
- growth property, 26
- Hadamard
  - differentiable, 80
  - semidifferentiable, 80
- Hessian, 117
- matrix, 117
- homogeneity, 71
- positive, 70
- implicit function theorem, 245
- indices of active constraints, 202, 256
- infimum, 13
- Jacobian, 99, 100
- map, 243
- mapping, 99
- matrix, 99
- lim inf, 18
- lim sup, 18
- linear
  - adjoint map, 191
  - programming, 208
    - canonical form, 212, 229
    - dual problem, 211
    - feasible, 208, 211
    - inequality form, 212, 229
    - infeasible, 208, 211
    - standard form, 212
  - subspace, 43
- transposed map, 191
- Lipschitzian
  - at x, 103, 236
  - locally, 103
  - on U, 103
- locally
  - concave function, 126
  - convex function, 126
  - Lipschitzian, 103
  - lower envelope, 17, 96
  - lower section, 24
  - lower semicontinuous (lsc), 16
  - lsc convexifiable, 55
  - lsc convexification, 55
  - lsc regularization, 21
- lower semidifferential
  - Clarke, 106
  - Dini, 104
  - Hadamard, 105
- matrix
  - positive definite, 27
  - positive semidefinite, 27
  - symmetric, 27
  - transpose, 27
- maximum, 14
- minimum, 13
  - global, 154
  - local, 154
- neighborhood, 7
- partial derivative, 82
- point
  - accumulation, 8
  - interior, 7
  - isolated, 8
  - limit, 7, 8
  - polyhedral, 202, 223
  - pseudoverse, 163
- quadratic
  - programming, 223
    - dual problem, 228
    - feasible, 229
    - infeasible, 229
    - standard form, 229
- qualification of the constraints, 262, 277, 279
- quasiconvexity, 39
- semiconcave function, 107, 133
- semiconvex function, 132
- semidifferentiable, 80
- semidifferentials
  - Dini, 70
- separation theorem, 42
- set
  - closed, 8
  - closure, 8
  - compact, 8
  - complement, 8
  - convex, 33
  - interior, 7
  - open, 7
- slack variable, 211
- Slater's condition, 264
- subdifferential, 235
  - global, 235
- subgradient, 235
- supremum, 13
- tensor product, 144, 167
- topology, 7
- upper envelope, 17, 47, 96
- upper section, 24
- upper semicontinuous (usc), 16
- usc regularization, 21
- upper semidifferential
  - Clarke, 106
  - Dini, 105
  - Hadamard, 105
- vector function
  - class C^(1), 244
  - Fréchet differentiable, 244
  - Gâteaux differentiable, 99, 244
  - Hadamard semidifferentiable, 99
  - regular point, 244
  - semidifferentiable, 99
