# 奇异性、镜像对称与测距线性西格玛模型（当代数学）









![](img/7f7c40051ee673381f85912431adc094_0_0.png)












## 前言

作为国家科学基金会FRG资助项目（DMS-1564502）支持的活动之一，2018年在犹他州斯诺伯德举办了一所暑期学校，为Gromov-Witten理论和枚举几何一般领域的研究生提供了一系列短期专题课程。我们认为，这将有助于研究生接触到他们可能无法通过本校数学系常规研究生课程获得的广泛高级主题。本卷包含这些短期课程的若干讲义，以及一些关于当前主题的附加论文。

几年前，另一所暑期学校在科罗拉多州举办，对Gromov-Witten理论中更基础的主题进行了广泛的讲解。在科罗拉多州暑期学校成功的基础上，本届暑期学校的重点是捕捉该学科的最新进展，例如准映射和测线性西格玛模型。

Gromov-Witten理论的基本对象是从节曲线 \(C\) 到目标 \(X\)（\(X\) 是Kähler流形或辛流形）的稳定映射 \(f : C \to X\) 的概念。但对于一般目标进行任何计算都非常困难。在过去三十年中，几乎所有已完成的计算都是针对 \(X\) 作为托里克品种中完全交集的情况。最近，有人强烈推动将计算扩展到非阿贝尔目标（如格拉斯曼流形或旗品种）的完全交集。在所有这些情况下，目标 \(X\) 嵌入在形式为GIT商 \(V//_\theta G\) 的环境空间中，其中 \(V\) 是约化群 \(G\) 的一个表示，\(\theta\) 是一个极化。

从经典上讲，当我们改变极化 \(\theta\) 时，商 \(V//_\theta G\) 会经历一种称为 *壁穿越* 的特定双理性变换。在这种情况下，Gromov-Witten理论可以描述为所谓的 *测理论*。1992年，Witten 专门针对这种情况提出了一个物理模型。他将他的模型命名为 *测线性西格玛模型* 或 *GLSM*。在接下来的二十年里，GLSM 在物理学中变得流行，并被许多物理学家研究。回顾起来，令人惊讶的是，它花了这么长时间才进入数学领域。

让我解释一下 GLSM 的基本设置。考虑由以下定义的著名五重三重体

```
\(X_5 = \left\{ [x_0, x_1, x_2, x_3, x_4] \in \mathbb{P}^4 \mid \sum_i x_i^5 = 0 \right\}.\)
```

与 \(\mathbb{P}^4\) 相反，GLSM 的目标是 GIT-商

```
\((\mathbb{C}^5 - (0, 0, 0, 0, 0)) \times \mathbb{C}//\mathbb{C}^* = \mathcal{O}(-5)\)
```

在 \(\mathbb{P}^4\) 上的总空间，连同一个 _超势_

\(W = p \sum_i x_i^5.\)

在此设置中，\(X_5\) 被解释为临界点集

\(\text{Crit}_W = \{x \mid dW_x = 0\}.\)

一般来说，将感兴趣的对象表示为全纯函数的临界点集总是一个好主意。另一个关键成分是 \(\mathbf{R}\)_-电荷_——一个 \(\mathbb{C}^*\)-作用，使得 \(W\) 相对于该作用的次数为一。GLSM 可以看作是由二维量子场理论对上述图景进行量化。

本书中的讲义集解释了 GLSM 的许多要素以及一些相关理论。以下是每篇文章的简短描述，读者可以将其作为指南。

- (1) **Rachel Webb. 准映射及堆栈的若干示例：面向大众的介绍。**
  数学 GLSM 建立在准映射理论之上。本文是准映射的入门，始于允许映射中存在基点的动机。它还包括关于约化群在仿射品种上作用的堆栈商和 GIT 商（作为轨道体）的讨论。主要目标是引入稳定准映射的模空间及其虚循环。文章最后讨论了非阿贝尔目标。

- (2) **Emily Clader. 测线性西格玛模型简介。**
  本文首先讨论轨道体、轨道体线丛和轨道体共体学。它介绍了 _p_-场和 GIT 的变化，并展示了 Gromov–Witten理论和某些其他曲线计数理论如何实现为 GLSM，最后讨论了壁穿越公式。

- (3) **Dustin Ross. 局部化与镜像对称。**
  GLSM 同时包含 Gromov-Witten理论和 FJRW理论作为特例。它们之间的关系由环境 GIT 商的极化变化来描述。本文利用局部化，给出了关于五重体的镜像对称陈述的证明。它介绍了 FJRW理论和 Gromov–Witten理论，展示了如何为这些理论构造 J-函数和 I-函数，然后证明了这两个理论的镜像定理。

- (4) **Wei-Ping Li. 余截局部化与 _p_-场简介。**
  GLSM 有两个激励示例：Chang-Li 的 _p_-场理论和 Clader 的混合模型理论。特别是，Chang-Li 引入了一种称为 _余截局部化_ 的基本技术，源自 Kiem 和 Li，用于在 _p_-场理论中构造虚循环。该技术对 GLSM 也非常重要。本文利用基本示例作为动机和理解构造的手段，对这一主题以及 _p_-场的主题提供了良好的入门介绍。



本文的主要目的是展示如何使用这些技术构造虚基本类。

- (5) **Mark Shoemaker. 通过矩阵分解构造虚类。**

余切局部化技术仅在窄插入或紧支撑型插入的情况下构造虚类。本文通过向量丛零截面的例子，描述了利用2周期复形构造虚类的方法。本文的主要目的是提出一种代数方法构造广插入情况下虚类的构想（解析方法由另一组研究者完成）。本文应作为Shoemaker及其合作者关于虚类代数构造的更高级文章的预备阅读材料。

- (6) **Jeongseok Oh. 2周期复形和虚循的局部化Chern特征。**

本文回顾了通过完备阻碍理论构造虚基本类的方法。它通过局部化Chern特征描述虚基本类，并将五重体的经典虚类与此方式构造的虚类进行比较。

- (7) **Todor Milanov. 奇异性理论与镜像对称。**

本文介绍了Frobenius流形和Givental的R-矩阵。这些主题与GLSM的联系较为间接，但在镜像对称中是必不可少的。它详细阐述了与Fermat超曲面相关的Frobenius流形的构造，包括I-函数、镜像映射以及Frobenius流形上的解析延拓。

其余文章更偏向研究，与GLSM的联系较为松散。它们应能为读者提供该主题的更广阔视角。

- (8) **Ursula Whitcher. 基于Berglund-Hübsch-Krawitz镜像对称计数点。**

本文从另一个角度探讨镜像对称，即考虑有限域上的Calabi-Yau品种及其在此设置下的BHK镜像对称。主要结果是：如果两个多项式在BHK镜像对称下分别与具有相同权重的两个多项式对偶，则它们的zeta函数共享一个公因式。此外，在这种情况下，每个品种上超曲面在阶为q的有限域上的点数模q等价。

- (9) **Honglong Fan 和 Y.P. Lee. 量子Lefschetz主题的变奏。**

本文讨论了若干递推关系，允许通过某个主空间的扭转不变量计算Gromov-Witten不变量，并将计算重新用Givental形式主义表述，以便从Calabi-Yau超曲面的情况扩展到更一般的目标空间。它探讨了通过改变主空间所得到的递推关系。最后，它考虑了超曲面的Gromov-Witten理论为平凡的情况（例如K3曲面），从而获得了环境空间Gromov-Witten理论上的有趣关系。

- (10) **Rongxiao Mi. 极端跃迁与量子D-模。**

本文提出了一个关于两个通过极端跃迁相关的光滑射影品种之间量子D-模关系的猜想。它还给出了支持该猜想的若干类型II极端跃迁示例。

- (11) Chiu-Chu Melissa Liu. 全纯异常方程与扩展全纯异常方程讲座。

本文对全纯异常方程进行了综述，并介绍了扩展全纯异常方程。其中包括关于闭弦和开弦的Gromov-Witten不变量、Teichmüller空间、Hodge丛和Gauss-Manin连接以及各种其他构造的讨论。它以关于各种属和各种标记点数量的Gromov-Witten不变量势函数的镜像对称猜想作为结尾。

Yongbin Ruan Nathan Priddis

## 面向大众的准映射与栈的示例

Rachel Webb

### 摘要

本文介绍了GIT商上的准映射理论，配有直观解释和具体示例，旨在解释准映射$I$-函数的闭式公式。在此过程中，它强调了说明一般栈概念的故事方面。

### 1. 引言

在现代代数几何中，栈无处不在。仅举几例，它们作为群作用下品种的商、轨道曲线的代数类比，以及具有非平凡自同构群的对象的模空间出现。不幸的是，该理论充满技术细节，使新学者难以入门。本文提供了在*GIT商上的准映射*理论中出现的栈的具体示例。准映射本身是Gromov-Witten理论的一个主题，应用范围不断扩大。

本文主要作为准映射的友好入门，同时也是对Fantechi关于栈的简要介绍[16]的“第二课”，带领读者游览“野外”的一些栈示例。作为准映射的入门，本文的目标是展示准映射$I$-函数的闭式公式。在此过程中，我们将以“栈示例”为标题突出说明一般栈概念的示例。我们将始终在$\mathbb{C}$上工作。

### 2. 研究准映射的动机

本文介绍的GIT商上的$\epsilon$-稳准映射理论，由Ciocan-Fontanine、Kim和Maulik在一系列论文[9]、[8]、[7]、[12]和[13]中提出。为了新颖具体的阐述，本文省略了该理论的大部分历史和数学背景，这些背景可在原始论文和综述文章[11]和[22]中找到。

Gromov-Witten理论始于研究从带有$n$个标记点的光滑属-$g$曲线到射影目标空间（例如$\mathbb{P}^n$）的映射。固定次数$d$的此类映射集合构成一个模空间，记为（在此示例中）$\overline{\mathcal{M}}_{g,n}(\mathbb{P}^n, d)$。不幸的是，$\overline{\mathcal{M}}_{g,n}(\mathbb{P}^n, d)$不是紧致的；为了将$\mathbb{P}^n$的Gromov-Witten不变量定义为映射模空间上的积分，我们必须用一个紧化来替换$\mathcal{M}_{g,n}(\mathbb{P}^n, d)$。其中一种紧化是Kontsevich稳定映射的模空间$\overline{\mathcal{M}}_{g,n}(\mathbb{P}^n, d)$。这些稳定映射模空间是Gromov-Witten理论的核心对象。

Kontsevich模空间通过允许源曲线为节曲线来紧化$\mathcal{M}_{g,n}(\mathbb{P}^n, d)$，但还有其他紧化方法。可以通过观察$\mathcal{M}_{g,n}(\mathbb{P}^n, d)$中映射族的可能极限来窥见这些其他方法。令$C$等于带有齐次坐标$[x : y]$且标记点在$[1 : 1]$和$[2 : 1]$处的$\mathbb{P}^1$。定义

(2.1) $\phi : \mathbb{C}^* \times \mathbb{P}^1 \to \mathbb{P}^2 \quad \phi_a(x, y) = [ax^2 : xy : y^2] \text{ for } a \in \mathbb{C}^*$。

这是一个在$\mathcal{M}_{0,2}(\mathbb{P}^2, 2)$中的族，基空间为$\mathbb{C}^*$。为了将其在原点处扩展为$\mathbb{C}$上的平坦族，我们需要定义一个映射$\phi_0$。自然的选择似乎是

(2.2) $\phi_0(s, t) = [0 : x y : y^2]$，

但这在$y = 0$处有一个基点（未定义）。为了恢复在$\overline{\mathcal{M}}_{0,2}(\mathbb{P}^2, 2)$中的极限，我们通过爆破这个基点来解析理性映射$\phi : \mathbb{A}^1 \times \mathbb{P}^1 \dashrightarrow \mathbb{P}^2$（由(2.1)和(2.2)给出），在0处的纤维中添加一条额外的理性曲线。这产生了一个从爆流形到$\mathbb{P}^2$的态射$\tilde{\phi}$，且$\tilde{\phi}_0$的源曲线是两个$\mathbb{P}^1$的副本，在一个节点处粘合。极限映射在每个副本上次数为1。这在图1中描绘。

![](img/7f7c40051ee673381f85912431adc094_12_0.png)

图1. 态射$\tilde{\phi}$从左侧的$\text{Bl}_{a=y=0}\mathbb{A}^1 \times \mathbb{P}^1$映射到右侧的$\mathbb{P}^2$，此处描绘的是$\mathbb{P}^2$中中间坐标非零的图表。不同深浅的灰色显示了该稳定映射族的纤维。$a=0$处的纤维是一个来自节曲线的映射。

然而，如果我们允许基点来紧化$\mathcal{M}_{0,2}(\mathbb{P}^2, 2)$会发生什么？也就是说，如果我们将$\phi_0(x, y) = [0 : x y : y^2]$作为从$\mathbb{P}^1$到$\mathbb{P}^2$的理性映射，作为(2.1)的极限会怎样？确实，这个理性映射是一个稳定准映射，如图2所示。

我们将看到，在合适的定义下，稳定准映射形成一个与Kontsevich模空间行为同样良好的模空间。事实上，准映射的稳定性取决于一个正有理参数$\epsilon$，从而为我们提供了一整套模空间！这一集合具有以下优势：

- (1) 当$\epsilon > 2$时，准映射模空间等于熟悉的Kontsevich模空间，其不变量是Gromov-Witten不变量。

- (2) 当$\epsilon$足够小时，某些准映射不变量（属-0不变量）更容易计算。这些显式不变量的生成函数称为*准映射I-函数*。




![](img/7f7c40051ee673381f85912431adc094_13_0.png)

图 2. 有理映射 \(\phi\) 将左侧的 \(\mathbb{A}^1 \times \mathbb{P}^1\) 映射到右侧的 \(\mathbb{P}^2\)。不同深浅的灰色显示了此准映射族的纤维。特别是，\(a=0\) 处的纤维是次数为 1 且基点长度为 1 的有理映射（参见定义 5.3）。

(3) 可以“跨越墙壁”，关联不同 \(\epsilon\) 值的准映射不变量，从而（粗略地）用准映射 \(I\)-函数表示格罗莫夫-威特不变量。

这些陈述仅为启发式；关于仔细的陈述及其证明，参见 [8] 和 [13]。对于某些靶空间，小 \(\epsilon\) 且 \(g=0\) 的不变量最初由 Givental [18] 研究，而上述 (3) 中计算格罗莫夫-威特不变量的策略最初由 Bertram [3] 采用。

### 3. 代数几何中的商

当约化代数群 \(G\) 作用于仿射品种 \(X\) 时，我们希望取商，得到一个代数对象 \(X/G\)。不幸的是，可能不存在满足商普遍性质的方案 \(X/G\)——如果存在，该方案称为 _范畴商_。即使存在范畴商方案，它可能不具有预期的拓扑（例如，成为 _几何商_）。因此，定义商要么要求我们修改原始数据 \(X\) 和 \(G\)，要么离开方程的范畴。这两种策略都出现在准映射理论中。得到的商分别称为 _几何不变量理论 (GIT) 商_ 和 _栈商_。

我们简要总结 [23] 中关于仿射 \(X\) 且 \(G\) 无核作用时的 GIT 关键定义。固定 \(G\) 的一个特征 \(\theta\)。给定非负整数 \(n\)，若函数 \(f \in \Gamma(X, \mathcal{O}_X)\) 对每个 \(x \in X\) 满足 \(f(g \cdot x) = \theta(g)^n f(x)\)，则称其为权 \(\theta^n\) 的 _相对不变量_。

### DEFINITION 3.1

若存在整数 \(n \ge 1\) 和权 \(\theta^n\) 的相对不变量 \(f\) 使得 \(f(x) \neq 0\)，则点 \(x \in X\) 是 \(\theta\)_-半稳定_。此外，如果轨道 \(G \cdot x\) 的维数等于 \(G\) 的维数，且 \(G\) 在 \(\{y \in X \mid f(y) \neq 0\}\) 上的作用是闭的，则 \(x\) 是 \(\theta\)_-稳定_。

这些定义的要点是，我们得到关于 \(\theta\) 的半稳定点的开放点集 \(X_\theta^{ss}(G) \subset X\)，以及更小的稳定点点集 \(X_\theta^s(G) \subset X_\theta^{ss}(G)\)。我们将 _不稳定点_ 的点集定义为 \(X_\theta^u(G) = X \backslash X_\theta^{ss}(G)\)。集合 \(X_\theta^s(G)\) 和 \(X_\theta^{ss}(G)\) 可通过 [23, Prop 2.5] 计算。我们在此记法中包含群 \(G\)，因为之后我们会改变它；当没有误解风险时，我们将从记法中省略特征和群。在本说明中，我们将假设

- $X_\theta^{ss}(G) = X_\theta^s(G)$ 且该集合非空且光滑
- $G$ 在 $X_\theta^{ss}(G)$ 上自由作用

在这种情况下，GIT 商是光滑品种

$$X //_\theta G := X_\theta^s(G)/G$$

其中右侧定义为范畴商（这是一个定理，即它作为方案存在）。作为拓扑空间，$X //_\theta G\) 是通常的拓扑商 $X_\theta^s(G)/G$。同样，当 \(\theta\) 被理解时，我们将从记法中省略它。在本说明中，我们还将假设 \(X/G\) 是一个射影品种。一般来说，它是在仿射商 \(\text{Spec}(\Gamma(X, \mathcal{O}_X)^G)\) 上的射影品种。

虽然 GIT 商“遗忘”了不稳定点集 \(X^{us}\)，但这些信息在栈商中被保留。在方案 \(S\) 上的栈商 \([X/G]\) 的对象是图式

```
$\mathscr{P} \longrightarrow X$
$\downarrow$
$S$
```

其中 \(\mathscr{P}\) 是一个主 \(G\)-丛（在埃塔拓扑中局部平凡），且 \(\mathscr{P} \to X\) 是一个 \(G\)-等变映射。该范畴中的态射由纤维图给出。

应将 GIT 商 \(X/G\) 视为栈商 \([X/G]\) 的一个开子集。稍后我们将定义到 \(X//_\theta G\) 的准映射为栈商 \([X/G]\) 到某些“稳定”映射。此定义的动机来自上一节和下一个示例。

### Stack 示例 3.2 (GIT vs 栈商)

令 \(\mathbb{C}^*\) 通过

$$\lambda \cdot (x_1, \dots, x_n) = (\lambda x_1, \dots, \lambda x_n).$$

作用于 \(\mathbb{C}^{n+1}\)。若 \(\theta : \mathbb{C}^* \to \mathbb{C}^*\) 为恒等映射，则 \((\mathbb{C}^{n+1})^{ss} = \mathbb{C}^{n+1} \setminus \{0\}\) 且 \(\mathbb{C}^{n+1}//_\theta \mathbb{C}^* = \mathbb{P}^n\)。从方案 \(S\) 到 \(\mathbb{P}^n\) 的映射由 \(S\) 上的线丛 \(\mathcal{L}\) 以及 \(\mathcal{L}\) 的 \(n+1\) 个不同时间消失的截面给出。

另一方面，栈 \([\mathbb{C}^{n+1}/\mathbb{C}^*]\) “记住原点”。按定义，从方案 \(S\) 到 \([\mathbb{C}^{n+1}/\mathbb{C}^*]\) 的映射是 \(S\) 上的主 \(\mathbb{C}^*\)-丛及一个等变映射 \(\mathscr{P} \to \mathbb{C}^{n+1}\)。如示例 4.2 所示，此等变映射等价于 \(\mathscr{P} \times_{\mathbb{C}^*} \mathbb{C}^{n+1} \to S\) 的一个截面，其中 \(\mathcal{L}\) 是与 \(\mathscr{P}\) 关联的线丛。将其与到 \(\mathbb{C}^{n+1}//\mathbb{C}^*\) 的映射数据进行比较，我们发现唯一的区别是现在 \(\mathcal{L}\) 的截面允许同时消失——即，我们允许映射“命中原点”。

我们以一个重要示例结束本节，其中理想的商确实作为方案存在，即某些混合空间。令 \(\mathscr{P} \to S\) 为带有左 \(G\)-作用的主 \(G\)-丛，并令 \(X\) 为仿射 \(G\)-品种。则 \(\mathscr{P} \times X\) 带有由闭点定义的自然 \(G\)-作用

$$g \cdot (p, x) = (gp, gx).$$

我们将混合空间定义为范畴商

$$\mathscr{P} \times_G X := (\mathscr{P} \times X)/G.$$

可以证明范畴商作为方案存在，并且实际上是一个几何商（例如参见 [5, Sec 3] 中的讨论）。它有一个自然映射到 \(\mathscr{P}/G = S\)，闭纤维同构于 \(X\)。特别是，当 \(X\) 是向量空间且 \(G\) 在 \(X\) 上线性作用时，混合空间 \(\mathscr{P} \times_G V\) 是 \(S\) 上向量丛的总空间。

事实上，主 \(GL_r\)-丛与 \(S\) 上秩-\(r\) 向量丛之间存在双射，通过将 \(\mathcal{P}\) 映射到 \(\mathcal{P} \times_G \mathbb{C}^r\) 给出，其中 \(\mathbb{C}^r\) 通过左乘作为 \(GL_r\)-模。我们称 \(\mathcal{P} \times_G \mathbb{C}^r\) 为与 \(\mathcal{P}\) 关联的向量丛，并称 \(\mathcal{P}\) 为 \(\mathcal{P} \times_G \mathbb{C}^r\) 的底层主丛。

### 4. 准映射

本说明将讨论当 \(V\) 为向量空间时到 \(V // G\) 的准映射理论。（原始论文以更一般的形式呈现此理论，允许 \(V\) 为包含在 \(V^{ss}\) 中的带 l.c.i. 奇点的仿射品种。）令 \(V\) 为向量空间，\(G\) 为从左线性作用于 \(V\) 的约化代数群。我们已看到，到 \(\mathbb{P}^2\) 的准映射大致可以说是到 \(\mathbb{P}^2\) 的有理映射，且这样的映射可实现为到栈商 \([\mathbb{C}^3 / \mathbb{C}^*]\) 的映射。这激励了以下定义，它基本上说到 \(V // G\) 的预稳定准映射是到栈商 \([V / G]\) 的映射，该映射恢复一个有理映射。

### DEFINITION 4.1

到 \(V // G\) 的预稳定准映射是数据 \((C, x_1, \dots, x_n, \mathcal{P}, u)\)，其中

- \(C\) 是一个最坏具有节点奇点的曲线，带有标记点 \(x_1, \dots, x_n\)
- \(g: \mathcal{P} \to C\) 是一个带有左 \(G\)-作用的主 \(G\)-丛
- \(u: \mathcal{P} \to V\) 是一个 \(G\)-等变映射，且 \(g(u^{-1}(V^{ss}))\) 是一个有限集，与节点和标记点不相交。

准映射的属是 \(C\) 的属，准映射的次数是 \(\mathcal{P}\) 的次数，即群同态 \(\beta \in \text{Hom}(\chi(G), \mathbb{Z})\)，由

$$\beta(\omega) = \text{deg}_C(\mathcal{P} \times_G \mathbb{C}_\omega)$$

定义，其中 \(\omega \in \chi(G)\) 是 \(G\) 的一个特征，\(\mathbb{C}_\omega\) 是相应的 1 维表示

$$g \cdot z = \omega(g)z \quad \text{对于 } g \in G \text{ 和 } z \in \mathbb{C}_\omega.$$

为了写出准映射的示例，将 \(u\) 替换为 \(\mathcal{P} \times_G V \to C\) 的关联截面是有帮助的，我们通常将其记为 \(u\)。事实上，这是等价数据，如下例所示。

### STACK 示例 4.2 (栈的态射)

若 \(q: \mathcal{P} \to C\) 是主 \(G\)-丛，则等变映射 \(\mathcal{P} \to V\) 与关联向量丛 \(\mathcal{P} \times_G V \to C\) 的截面双射。我将勾勒此双射。

由纤维积的普遍性质，\(\text{Hom}(\mathcal{P}, V)\) 与 \(\text{Sec}(\mathcal{P}, \mathcal{P} \times V)\) 之间存在自然双射，其中 Sec 表示截面空间。令 \(G\) 通过共轭作用于态射，这是一个 \(G\)-等变双射，因此

$$\text{Hom}_G(\mathcal{P}, V) \cong \text{Sec}_G(\mathcal{P}, \mathcal{P} \times V).$$

其中下标 \(G\) 表示 \(G\)-不变部分（特别是，\(\text{Hom}_G(\mathcal{P}, V)\) 是 \(G\)-等变映射的集合）。另一方面，我将勾勒双射

$$\text{Sec}(C, \mathcal{P} \times_G V) \cong \text{Sec}_G(\mathcal{P}, \mathcal{P} \times V)$$

通过将 \(\mathcal{P} \times_G V\) 解释为栈商 \([(\mathcal{P} \times V) / G]\)。按定义，从 \(C\) 到 \(\mathcal{P} \times_G V\) 的映射是 \(C\) 上的主 \(G\)-丛 \(\mathcal{Q}\) 及一个等变映射到



$\mathscr{P} \times V$；说它是一个截面意味着与投影到 $C$ 的复合是恒等映射：

![](img/7f7c40051ee673381f85912431adc094_16_0.png)

诱导的映射 $\mathscr{Q} \to \mathscr{P}$ 是主丛的态射，因此是同构。通过这种方式将 $\mathscr{P}$ 与 $\mathscr{Q}$ 识别后，映射 $\mathscr{Q} \to \mathscr{P} \times V$ 变为一个 $G$-等变截面 $\mathscr{P} \to \mathscr{P} \times V$。读者被邀请找到这种对应关系的逆映射。

### 示例 4.3. 对于两个 GIT 商 $V // G$，我们将把从 $\mathbb{P}^1$ 到 $V // G$ 的所有准映射写成齐次多项式向量。本示例在第 8 节中得到推广。

- (1) 如果 $V = \mathbb{C}^{n+1}$ 且 $G = \mathbb{C}^*$ 作用由 (3.1) 给出，并且 $\theta$ 是 $\mathbb{C}^*$ 的恒等字符，那么 $V^{ss}$ 是 $V \setminus \{0\}$ 且 $V // G$ 是 $\mathbb{P}^n$。到 $\mathbb{P}^n$ 的次数为 $d \in \text{Hom}(\mathbb{Z}, \mathbb{Z}) = \mathbb{Z}$ 且源曲线为 $\mathbb{P}^1$ 的准映射是
  - 一个主 $\mathbb{C}^*$-丛 $\mathscr{P}$，使得 $\text{deg}_{\mathbb{C}^*}(\mathscr{P} \times_{\mathbb{C}^*} \mathbb{C}) = d$。因此 $\mathscr{P}$ 是 $\mathcal{O}_{\mathbb{P}^1}(d)$ 的底层主丛。
  - $\mathscr{P} \times_{\mathbb{C}^*} \mathbb{C}^{n+1}$ 的一个截面。这里 $\mathbb{C}^*$ 在 $\mathbb{C}^{n+1}$ 上的作用由 (3.1) 给出，因此这个向量丛是 $\mathscr{P}$ 的关联丛的 $n+1$ 份拷贝，即 $\mathscr{P} \times_{\mathbb{C}^*} \mathbb{C}^{n+1}$ 等于 $\mathcal{O}(d)^{\oplus n+1}$。
- 因此，到 $\mathbb{P}^n$ 的次数为 $d \in \mathbb{Z}$ 的半稳准映射由一个向量给出
  $(p_1(x, y), p_2(x, y), \dots, p_{n+1}(x, y))$
由不全为零的次数为 $d$ 的齐次多项式组成。特别是 (2.2) 是次数为 2 的半稳准映射。

- (2) 如果 $V = M_{k \times n}$ 是 $\mathbb{C}$ 上的 $k \times n$ 矩阵，且 $G = GL_k$ 通过左乘作用于 $V$，并且 $\theta$ 是行列式字符，那么 $V^{ss}$ 是满秩矩阵且 $V // G$ 是格拉斯曼 $Gr(k, n)$。到 $Gr(k, n)$ 的次数为 $d \in \text{Hom}(\mathbb{Z}, \mathbb{Z}) = \mathbb{Z}$ 且源曲线为 $\mathbb{P}^1$ 的准映射是
  - 在 $\mathbb{P}^1$ 上的一个主 $GL_k$-丛 $\mathscr{P}$，使得 $\text{deg}_\mathbb{Z}(\mathscr{P} \times_{GL_k} \mathbb{C}) = d$。令 $E$ 表示与 $\mathscr{P}$ 关联的向量丛。根据格罗滕迪克关于主丛的分类 [20]，我们有 $E = \oplus_{i=1}^k \mathcal{O}(d_i)$，其中某些 $d_i$ 满足 $\sum_{i=1}^k d_i = d$。
  - $\mathscr{P} \times_{GL_k} M_{k \times n}$ 的一个截面，即 $E^{\oplus n}$ 的一个截面。
- 所以，到 $Gr(k, n)$ 的次数为 $d$ 的半稳准映射由一个多项式矩阵给出
  ```
  (4.1) $[p_{ij}(x, y)]_{1 \le i \le k, 1 \le j \le n}$
  ```
其中 $p_{ij}(x, y)$ 是次数为 $d_i$ 的齐次多项式。因为 $M_{k \times n}^{us}$ 是低秩矩阵，要定义一个半稳准映射，矩阵 (4.1) 必须在有限个点上具有低秩。

### 5. 准映射的稳定性与模空间

仿照格罗莫夫-惯不变量，我们希望将目标 $V // G$ 的准映射不变量定义为某些模空间上的积分。这引出了我们堆栈的第二个例子：准映射的模空间。我们将看到这是一个“主”模空间，包含 $\mathcal{M}_{g,n}(V//G,\beta)$ 及其许多紧化。然后我们将把这些紧化中的一些（主空间的子堆栈）定义为准映射的 c-稳定模空间。

### 堆栈示例 5.1 (半稳准映射的模堆栈). 令 $\mathfrak{M}_{g,n}(V//G,\beta)$ 成为属 $g$、次数 $\beta$ 和 $n$ 个标记点的半稳准映射的模堆栈。在这个范畴中，基 $S$ 上的对象是 $S$ 上的半稳准映射族；即，它们是三元组 $(\mathcal{C}, \bar{\mathcal{P}}, \bar{u})$，其中 $\mathcal{C} \to S$ 是 $S$ 上属 $g$ 节点曲线（不一定稳定）的平坦族，$\mathcal{P} \to \mathcal{C}$ 是一个主 $G$-丛，$\bar{u} : \mathcal{P} \to V$ 是 $G$-等变的，且 $S$ 上的几何纤维是次数为 $\beta$ 的半稳准映射。$\mathfrak{M}_{g,n}(V//G,\beta)(S)$ 中对象之间的同构是一个交换图

![](img/7f7c40051ee673381f85912431adc094_17_0.png)

其中 $\mathcal{C}' \xrightarrow{\sim} \mathcal{C}$ 与到 $S$ 的映射交换，且方格是纤维化的（这样的图是准映射族的同构）。堆栈 $\mathfrak{M}_{g,n}(V//G,\beta)$ 不是德林菲尔德-穆福德堆栈，因为某些半稳准映射具有非自态群。我们看到稳定映射理论中熟悉的“罪魁祸首”：例如，将 $\mathbb{P}^1$ 发送到 $\mathbb{P}^2$ 中一点的次数为 0 的映射在 $\mathbb{P}^1$ 的整个自态群下不变。然而，还有新的例子。例如，$[x^2 : 3x^2 : x^2]$ 定义了从 $\mathbb{P}^1$ 到 $\mathbb{P}^2$ 的次数为 2 的半稳准映射，该映射在 $[x : y] \mapsto [x : ty]$ 下不变。

### 示例 5.2. 让我们找出示例 4.3 中准映射之间的同构。

- (1) 令 $V, G$ 和 $\theta$ 如示例 4.3 第 1 部分。根据该示例，从 $\mathbb{P}^1$ 到 $\mathbb{P}^n$ 的次数为 $d$ 的半稳准映射由一个次数为 $d$ 的齐次多项式向量 $(p_i(x,y))_{i=1}^{n+1}$ 给出。那么一个准映射同构是一个元素 $\alpha \in \text{Aut}(\mathscr{O}(d)) = \mathbb{C}^*$，它将 $(p_i(x,y))$ 发送到 $(\alpha p_i(x,y))$。

- (2) 令 $V, G$ 和 $\theta$ 如示例 4.3 第 2 部分。根据该示例，从 $\mathbb{P}^1$ 到 $Gr(k,n)$ 的次数为 $d$ 的半稳准映射是向量丛 $\oplus_{i=1}^k \mathcal{O}(d_i)$ 的 $n$ 个截面，次数为 $d$，可以用一个 $k \times n$ 多项式矩阵 $(p_{ij}(x,y))$ 表示，其中 $p_{ij}(x,y)$ 是次数为 $d_i = d_{i1}$ 的齐次多项式。那么一个准映射同构是 $\text{Aut}(E) = \text{Hom}(\oplus \mathscr{O}(d_i), \oplus \mathscr{O}(d_i))^*$ 的一个元素 $A$，我们可以将其识别为一个 $k \times k$ 多项式矩阵 $(a_{kl}(x,y))$，其中 $a_{kl}(x,y)$ 是次数为 $d_k - d_l$ 的齐次多项式。这样的同构通过矩阵乘法作用于准映射 $(p_{ij}(x,y))$。（注意，如果 $d_1 \ge d_2 \ge \dots \ge d_k$，那么 $(a_{kl}(x,y))$ 将是分块上三角矩阵。）

出于许多原因，堆栈 $\mathfrak{M}_{g,n}(V//G,\beta)$ 不是定义不变量的合适对象。相反，我们施加一个 *稳定性条件*，它在 $\mathfrak{M}_{g,n}(V//G,\beta)$ 中切出一个真正的分离德林菲尔德-穆福德子堆栈，该子堆栈将 $\mathcal{M}_{g,n}(V//G,\beta)$ 作为开放子集包含。

### 定义 5.3. 令 $(\mathcal{C}, x_1, \dots, x_n, \bar{\mathcal{P}}, \bar{u})$ 成为到 $V//_\theta G$ 的半稳准映射，并令 $L = \mathscr{P} \times_G \mathbb{C}_\theta$。如果该准映射是 c-稳定的，当且仅当

- (1) 对于 $C$ 的每个分量 $C'$，我们有
  $$2g_{C'} - 2 + n_{C'} + \epsilon \deg(L|_{C'}) > 0$$
其中 $g_{C'}$ 是 $C'$ 的属，$n_{C'}$ 是 $C'$ 上的标记点和节点的数量，且
- (2) 对于每个 $x \in C$，我们有
  $$\ell(x) \le 1/\epsilon$$
其中 $\ell(x)$，称为 $x$ 的 *长度*，是 $u(C)$ 与 $\mathscr{P} \times_G V^{ss}$ 的接触阶，且 $u$ 是由 $\bar{u}$ 确定的 $\mathscr{P} \times_G V \to C$ 的截面。关于长度的定义，参见 [9, Def 7.1.1]。对于 $x \in C$，长度 $\ell(x)$ 不为零当且仅当 $u(x)$ 在 $\mathscr{P} \times_G V^{ss}$ 中，在这种情况下我们说 $x$ 是准映射的一个 *基点*。

第一个条件 (1) 有时表述为 "uc($\sum(x_i) \otimes L^i$ is ample." 半稳准映射的一个族是 $\epsilon$-稳定的，如果每个几何纤维都是 $\epsilon$-稳定的。$\epsilon$-稳定准映射的模空间记为 $\overline{\mathcal{M}}^s_{g,n}(V // G, \beta)$。一个 $\epsilon$-稳定准映射只有有限多个自态。因此，模空间 $\overline{\mathcal{M}}^s_{g,n}(V // G, \beta)$ 是德林菲尔德-穆福德堆栈，而不仅仅是 Artin 堆栈。它们还具有其他良好的几何性质，如下面的定理所述。

### 定理 5.4. [9, Thm 7.1.6] 模空间 $\overline{\mathcal{M}}^s_{g,n}(V // G, \beta)$ 是一个 *真正的分离有限类型德林菲尔德-穆福德堆栈*。

如在引言中解释的，这些空间的好处，尤其是在属 0 的情况下，是当 $\epsilon$ 大于 2 时，空间 $\overline{\mathcal{M}}^s_{0,n}(V // G, \beta)$ 是熟悉的空间 $\overline{\mathcal{M}}_{0,n}(V // G, \beta)$。另一方面，当 $\epsilon$ 足够小时，模空间 $\overline{\mathcal{M}}^s_{0,n}(V // G, \beta)$ 不依赖于 $\epsilon$；这被称为 $0$+-稳定准映射模空间。空间 $\overline{\mathcal{M}}^s_{0,n}(V // G, \beta)$ 更“可计算”（参见示例 5.7）。因此，[8] 的壁跨越定理，它在不同 $\epsilon$ 值下翻译 $\overline{\mathcal{M}}^s_{0,n}(V // G, \beta)$ 的不变量，提供了一种将 $V // G$ 的格罗莫夫-惯不变量与更可计算的不变量联系起来的方法。

### 示例 5.5. 在第 2 节中，我们描述了到 $\mathbb{P}^2$ 的准映射族 (2.1) 的两个可能极限。一个极限是稳定映射 $\tilde{\phi}$。因为 $\tilde{\phi}$ 没有基点，它对每个 $\epsilon$ 都满足定义 5.3 中的条件 (2)。然而，在没有标记点的分量上——称其为 $C'$——我们有

$$2g_{C'} - 2 + n_{C'} + \epsilon \deg(L|_{C'}) = -1 + \epsilon,$$

这仅在 $\epsilon > 1$ 时可能。所以这个映射在 $\epsilon > 1$ 时是 $\epsilon$-稳定的。

第二个极限是理性映射 $\phi_0(x,y) = [0 : zy : y^2]$。这个准映射对每个 $\epsilon > 0$ 都满足定义 5.3 中的条件 (1)。然而，我们有 $\ell([1 : 0]) = 1$，所以这个映射仅在 $\epsilon \le 1$ 时是 $\epsilon$-稳定的。

因此，在 $\overline{\mathcal{M}}^s_{g,n}(V // G, \beta)$ 中，族 (2.1) 在 $\epsilon > 1$ 时以稳定映射 $\tilde{\phi}$ 为极限，在 $\epsilon \le 1$ 时以理性映射 $\phi_0$ 为极限。

$\overline{\mathcal{M}}^s_{g,n}(V // G, \beta)$ 的一个变体是 $\epsilon$-稳定准映射 *图空间*。图空间在许多上下文中用于证明壁跨越或镜像定理。特别是，我们将在第 7 节中使用 $g = n = 0$ 和 $\epsilon = 0^+$ 的图模空间来定义 $I$-函数，因此我们现在将用这些参数定义准映射图空间。





## 定义 5.6. 修正 $\mathbb{P}^1$ 的一个“参考副本”并将其记为 $\mathbb{P}^1$。准映射图空间 $QG(V//G, \beta)$ 是栈，其在方案 $S$ 上的对象为预稳准映射 $(\mathcal{C}, \mathscr{P}, \vec{u})$，并附加数据

$\phi : \mathcal{C} \to \mathbb{P}^1$

该数据将 $\mathcal{C} \to S$ 的每个几何纤维限制为同构。两个对象 $(\mathcal{C}, \mathscr{P}, \vec{u}, \phi)$ 和 $(\mathcal{C}', \mathscr{P}', \vec{u}', \phi')$ 在 $QG(V//G, \beta)(S)$ 中的同构是一个交换图

![](img/7f7c40051ee673381f85912431adc094_19_0.png)

使得 $\mathcal{C}' \simeq \mathcal{C}$ 与到 $S$ 的映射交换，且方形是纤维化的。

当 $S$ 为 Spec($\mathbb{C}$) 时，附加数据 $\phi$ 将 $\mathcal{C}$ 实现为 $\mathbb{P}^1$。因此，$QG(V//G, \beta)$ 的闭点与从 $\mathbb{P}^1$ 到 $V//G$ 的准映射一一对应。此外，注意 $\phi$ 防止自同构的存在，因此我们不需要标记点来实现稳定性。根据 [**9**, Thm 7.2.2]，空间 $QG(V//G, d)$ 是有限类型的正规 Deligne-Mumford 栈。在下一个示例中，我们将 $QG(\mathbb{P}^n, d)$ 识别为光滑方案。

## 栈示例 5.7 (由方案表示的模uli栈)。

我们已经看到（示例 4.3），从 $\mathbb{P}^1$ 到 $\mathbb{P}^n$ 的次数为 $d$ 的准映射是 $\Gamma(\mathbb{P}^1, \mathscr{O}(d))^{\oplus n+1}$ 中的非零元素。然而，两个这样的截面定义同构准映射当且仅当它们相差一个复数标量（示例 5.2）。因此，我们天真地期望

$QG(\mathbb{P}^n, d) = \big( \Gamma(\mathbb{P}^1, \mathscr{O}(d)^{\oplus n+1} \setminus \{0\}) / \mathbb{C}^* \cong \mathbb{P}^N,$

其中 $N = dn + d + n$。确实，该空间带有如下的准映射范畴族。在 $\mathbb{P}^N$ 上我们有平凡曲族 $\mathbb{P}^1 \times \mathbb{P}^N$，在该族上有向量丛 $V = \mathscr{O}_{\mathbb{P}^N}(1)^{\oplus n+1} \otimes \mathscr{O}_{\mathbb{P}^1}(d)$。$\mathbb{P}^N \times \mathbb{P}^1$ 的一个元素可写作 $(\sigma, x)$，其中 $\sigma \in \Gamma(\mathbb{P}^1, \mathscr{O}(d)^{\oplus n+1})$ 是两个变量中 $n+1$ 个次数为 $d$ 的齐次多项式组成的向量，且 $\mathbf{x} = (x, y)$。范畴准映射由 $V$ 的截面给出，该截面将 $(\sigma, \mathbf{x})$ 发送到 $\sigma(\mathbf{x})$。

$\mathbb{P}^N$ 上的范畴族定义了一个映射 $F : \mathbb{P}^N \to QG(\mathbb{P}^n, d)$，根据示例 4.3 和 5.2，该映射在闭点上是双射。可以看出 $QG(\mathbb{P}^n, d)$ 是一个光滑代数空间（参见示例 6.1 和 7.1）。由于 $\mathbb{P}^N$ 也是光滑的，因此 $F$ 必须是同构（参见 [**26**, Lem 3.6.2]）。

### 6. 通过完备阻碍理论构造虚拟循类

我们想要定义 $X//G$ 的不变量，它们是在模空间 $\overline{\mathcal{M}}_{g,n}(X//G, \beta)$ 上的积分。但这些空间可能不是光滑的，甚至不是等维的，因此通常的积分定义没有意义。我们需要选择某个类作为（虚拟）基本类，以便定义积分。获得这样的类的一种方法是通过完备阻碍理论和 Behrend-Fantechi [**2**] 的内在法态锥构造。我们将总结他们的构造；有关更彻底但仍然初等的介绍，请参见 [**1**]。

设 \( X \) 是带有映射到 Artin 栈 \( Y \) 的 Deligne-Mumford 栈。我们假设 \( X \) 和 \( Y \) 是分离的且局部有限类型，并且映射 \( X \to Y \) 是 *相对 Deligne-Mumford 类型*，这是一个在我们的示例中始终满足的技术条件。在这种情况下，\( X \) 相对于 \( Y \) 的 *相对余切复形* 是准干涉层导出范畴 \( D^{\le 0}(X) \) 中的某个对象 \( \mathcal{L}_{X/Y}^\bullet \)。\( \mathcal{L}_{X/Y}^\bullet \) 的一个性质是 \( H^0(\mathcal{L}_{X/Y}^\bullet) \) 同构于 Kähler 微分层 \( \Omega_{X/Y}^1 \)。

\( X \) 上的相对完备阻碍理论是一个完备复形 \( E^\bullet \in D^{[-1,0]}(X) \) 和一个态射 \( \phi : E^\bullet \to \mathcal{L}_{X/Y}^\bullet \)，使得 \( h^0(\phi) \) 是同构且 \( h^{-1}(\phi) \) 是满射。从这些数据，Behrend-Fantechi 构造

- 一个相对内在法态锥 \( \mathfrak{C}_{X/Y} \)，它是 $X$ 上的 Artin 栈
- 一个锥栈 \( \mathfrak{C} \to X \)，它通过闭嵌入 \( \mathfrak{C}_{X/Y} \hookrightarrow \mathfrak{C} \) 包含内在法态锥

根据第二点，内在法态锥是 \( \mathfrak{C} \) 的闭子栈；直观地说，由 \( E^\bullet \) 诱导的虚拟类是内在法态锥与 \( \mathfrak{C} \) 的 0-截面的交。符号地，

\( [X]^{\text{vir}} := 0^!_\mathfrak{E}[\mathfrak{C}_{X/Y}] \in A_{\dim Y + k + E^{\bullet - \text{rk}} E^{-1}}(X) \)。

符号 \( 0^!_\mathfrak{E} \) 在 [2] 中定义。完备阻碍理论的一个附带用途是使用以下结果检测栈何时光滑（参见 [2, Prop 7.3]）。

### 示例 6.1. 设 \( X \) 和 \( Y \) 如上所述，并设 \( \phi : E^\bullet \to \mathcal{L}_{X/Y}^\bullet \) 是一个相对完备阻碍理论。如果 \( E^{-1} = 0 \)，则我们说 *阻碍消失*。如果是这种情况，并且此外 \( E^0 \) 是局部自由的，那么 \( h^0(E^\bullet) = E^0 \) 是局部自由的，但 \( h^0(\phi) \) 是同构，因此 \( h^0(\mathcal{L}_{X/Y}^\bullet) = \Omega_{X/Y}^1 \) 是局部自由的且 \( X \to Y \) 是光滑的。在这种情况下，Behrend-Fantechi 的构造返回 \( X \) 的通常基本类；即，\( [X]^{\text{vir}} = [X] \)。

在 \( \overline{\mathcal{M}}_{g,n}^s(V//G, \beta) \) 上有一个自然的相对完备阻碍理论。该栈有一个遗忘映射到属 $g$ 曲线上主 $G$-丛的模uli栈

\( \mu : \overline{\mathcal{M}}_{g,n}^s(V//G, \beta) \to \mathcal{B}\mu_M \)。

该映射通过遗忘准映射数据中的截面给出。

### 定理 6.2. [9, Thm 7.1.6] 在 \( \overline{\mathcal{M}}_{g,n}^s(V//G, \beta) \) 上，设 \( \pi : \mathcal{C} \to \overline{\mathcal{M}}_{g,n}^s(V//G, \beta) \) 为普适曲线，设 \( \mathfrak{P} \) 表示普适主丛，并设 \( q : \mathfrak{P} \times_G V \to \mathcal{C} \) 为相关向量丛，其中 \( T_\rho \) 是该映射的相对切丛。那么复形

\( \left( R^\bullet \pi_* (u^* T_\rho) \right)^\vee \).

是 \( \overline{\mathcal{M}}_{g,n}^s(V//G, \beta) \) 的一个 \( \mu \)-相对完备阻碍理论。

根据 [9]，类似的结果对准映射图空间 \( QG(V//G, \beta) \) 成立。

### 栈示例 6.3 (完备阻碍理论). 我们计算 $QG(\mathbb{P}^n, d)$ 上的相对完备阻碍理论，并表明它恢复了 $\mathbb{P}^N$ 的通常基本类。根据栈示例 5.7，相对完备阻碍理论是复形

\( \left( R^\bullet \pi_* (u^* T_\rho) \right)^\vee = \left( R^\bullet \pi_* (\mathscr{O}_{\mathbb{P}^1}(d) \otimes \mathscr{O}_{\mathbb{P}^1}(1)^{\oplus n+1}) \right)^\vee \)。
其中 $\pi : \mathbb{P}^N \times \mathbb{P}^1 \to \mathbb{P}^N$ 是投影到第一个因子。根据投影公式，这是复形的对偶
$$R^i\pi_*(\mathscr{O}_{\mathscr{P}}(d)) \otimes \mathscr{O}_{\mathbb{P}^N}(1)^{\boxtimes n+1} \to R^i\pi_*(\mathscr{O}_{\mathscr{P}}(d)) \otimes \mathscr{O}_{\mathbb{P}^N}(1)^{\boxtimes n+1}.$$

第二项消失，因此 $\mu$-相对完备阻碍理论是次数 0 中的向量丛 $\mathscr{O}_{\mathbb{P}^N}^{\oplus d+1} \otimes \mathscr{O}_{\mathbb{P}^N}(1)^{\boxtimes n+1} = \mathscr{O}_{\mathbb{P}^N}(1)^{\boxtimes n+1}$。根据示例 6.1，该理论定义的虚拟类是 $\mathbb{P}^N$ 上的通常基本类。

### 7. 准映射 I-函数

对于任何正有理数 $\epsilon$，我们有一个正规分离的 Deligne-Mumford 栈 $\overline{\mathcal{M}}_{0,n}(V // G, \beta)$，带有一个正规阻碍理论。这正是我们需要的，以便将 $V // G$ 的不变量定义为这些空间上的积分。如第 2 节末尾所讨论，当 $\epsilon$ 至少为 2 时，这些不变量等于 Gromov-Witten 不变量。[8] 的镜像定理将这些不变量与图模uli空间 $QG(V // G, \beta)$ 上的定位剩余相关联，用于 $\epsilon = 0^+$ 稳定性参数（参见定义 5.6）。$QG(V // G, \beta)$ 上的剩余由 *准映射 I-函数* 索引。与其他 Gromov-Witten 生成函数相比，I-函数的优势在于它可以用闭式公式写出。本节的目标是将准映射 I-函数定义为索引 $QG(V // G, \beta)$ 上某些定位剩余的形式幂级数。

我们已经知道从 [9, Thm 7.2.2] $QG(V // G, \beta)$ 是一个 Deligne-Mumford 栈，但实际上更多的是：它是一个代数空间。

### 栈示例 7.1 ($QG(V // G, \beta)$ 是代数空间). 根据 [14, Thm 2.2.5]，只需证明该空间中的准映射具有平凡自同构群。基本上，这是因为准映射被要求泛地映射到 $V^s$，并且根据第 2 节的假设，$G$ 在 $V^s$ 上作用具有平凡稳定子群。设 $\sigma : \mathbb{P}^1 \to \mathscr{P} \times_G V$ 是一个准映射，并假设 $\phi$ 是与 $\sigma$ 交换的 $\mathscr{P}$ 的自同构。在 $\mathscr{P}$ 平凡的局部图 $U$ 中，设 $\sigma_U : U \to V$ 和 $\phi_U : U \to G$ 是 $\sigma$ 和 $\phi$ 的坐标表示。那么 $\phi_U(u)\sigma_U(u) = \sigma_U(u)$。

对于 $U$ 中不是基点的每个 $u$，我们知道 $\sigma_U(u) \in V^s$，因此该方程暗示 $\phi_U(u) = 1$ 在 $G$ 中。因此 $\phi_U$ 在 $U$ 的稠密子集上是恒等映射，因此在整个 $U$ 上也是。

为了将 I-函数的系数定义为定位剩余，我们需要在 $QG(V // G, \beta)$ 上有一个 $C^*$-作用。该空间带有如下的 $C^*$ 作用。设 $x_0, x_1$ 是 $\mathbb{P}^1$ 上的齐次坐标，并让 $\mathbb{C}^*$ 按如下方式作用于 $\mathbb{P}^1$：
$$\lambda \cdot [x_0 : x_1] = [\lambda x_0 : x_1], \quad \lambda \in \mathbb{C}^*.$$

这诱导了 $QG(V // G, \beta)$ 上的作用，给出为
$$\lambda(\mathcal{C}, \mathscr{P}, \tilde{u}, \phi) = (\mathcal{C}, \mathscr{P}, \tilde{u}, \lambda \circ \phi).$$

$\mathbb{C}^*$ 的不动点轨迹是 $QG(V // G, \beta)$ 的闭子空间，其在方案 $S$ 上的对象是被作用固定的族。

### 栈示例 7.2 (群作用的不动点轨迹). 固定图准映射的基点是什么？如果在 Spec($\mathbb{C}$) 上的图准映射 $(\mathcal{C}, \mathscr{P}, \tilde{u}, \phi)$ 是 $\mathbb{C}^*$-不动的，那么对于每个 $\lambda \in \mathbb{C}^*$，我们有一个图 (5.1)，其中 $(\mathcal{C}', \mathscr{P}', \tilde{u}', \phi') = (\mathcal{C}, \mathscr{P}, \tilde{u}, \lambda \circ \phi)$ 且 $\phi$ 是同构。那么 (5.1) 中的映射 $\mathcal{C}' \to \mathcal{C}$ 必须是


\(\phi^{-1} \circ \lambda \circ \phi\)。但是 \(\phi^{-1} \circ \lambda \circ \phi\) 必须对每个 \(\lambda\) 固定 \(\tilde{u}_i\) 的基点。这意味着 \(\tilde{u}\) 的基点必须是 \(\phi^{-1}([0:1])\) 或 \(\phi^{-1}([1:0])\)。

我们可以利用这些信息来识别不动点轨迹的分量：这些基点的长度 \(\ell([0:1])\) 和 \(\ell([1:0])\) 在族中是常数，因此指定这些整数即指定了不动点轨迹的一个分量。

如前例所述，\(\mathbb{C}^*\) 作用于 \(QG(V//G, \beta)\) 的不动点轨迹的分量由 \([0:1]\) 和 \([1:0]\) 处基点的长度决定。令 \(F_\beta\) 为所有基点均位于 \([0:1] \in \mathbb{P}^1\) 的分量。该分量有一个自然映射 \(ev_\alpha\) 到 \(V//G\)。

### 堆栈示例 7.3（堆栈的态射）。定义映射 \(ev_\alpha : F_\beta \to V//G\) 如下。令 \((\mathcal{C}, \mathscr{P}, u, \phi)\) 为位于 \(S\) 上的 \(F_\beta\) 的一个对象。回顾示例 4.2，\(\tilde{u}\) 定义了 \(\mathscr{P} \times_G V \to \mathcal{C}\) 的一个截面 \(u\)，因为 \([1:0]\) 不是基点，所以 \(u([1:0])\) 在 \(\mathscr{P} \times_G V^*\) 中。因此定义 \(ev_\alpha\) 将 \((\mathcal{C}, \mathscr{P}, u, \phi)\) 发送到下图中明显的态射 \(S \to V//G\)：

```
P x_G V  <--  P x_G V*  -->  V*/G = V//G
  u |down
S x {[1:0]}  -->  C
```

最后我们可以如下定义 I-函数。\(QG(V//G, \beta)\) 上的 \(\mu\)-相对完备阻碍理论定义了一个 *绝对完备阻碍理论*，它是 \(\mathbb{C}^*\)-等变的。该等变理论的移动部分可用于定义不动点轨迹法范丛的欧勒类，记作 \(ec_-(N_{F_\beta}^{vir})\)。固定部分限制到 \(F_\beta\) 时是 \(F_\beta\) 的一个完备阻碍理论，因此定义了一个虚类 \([F_\beta]^{vir}\)（参见 [6, Sec 3]）。有了这些定义，我们可以将 \(V//G\) 的 I-函数写成一个形式和：我们使用形式符号 \(q^\beta\) 来索引堆栈 \(F_\beta\) 上的局部化残余作为系数。精确地说，

```
(7.1) \( I^{V//G}(z) = 1 + \sum_{\beta \neq 0} q^\beta I^{V//G}_\beta(z) \quad \text{where} \quad I^{V//G}_\beta(z) = (ev_\alpha)_* \left( \frac{[F_\beta]^{vir}}{ec_-(N_{F_\beta}^{vir})} \right). \)
```

0+-稳定准映射的承诺是它们的不变量是可计算的。确实，公式 (7.1) 中的模空间 \(F_\beta\) 由光滑方案表示，如下列定理所述：

### 定理 7.4. 模空间 \(F_\beta\) 是 \(V//G\) 上光滑子变种上的旗范丛的不交并集。

在 [25] 中，这一识别是显式的。证明的策略与示例 5.7 中使用的相同：证明 \(F_\beta\) 是一个光滑代数空间，然后在所需的光滑变种（\(V//G\) 上旗范丛的一个闭子方案）上找到一个赋范族，其几何纤维与由（\(F_\beta\) 的一个分量）参数化的对象双切。该定理可用于推导准映射 I-函数的显式公式，我们将在下一节中写出该公式。

### 示例 7.5. 当目标是格拉斯曼 \(Gr(k, n)\) 时，让我们描述 \(F_\beta\)。回顾示例 4.3，到 \(Gr(k, n)\) 的度-\(d\) 图准映射是向量丛 \(\mathbb{E}_{d,i}(\mathscr{O}(d_i))\) 的 \(n\) 个截面，其中 \(\sum d_i = d\)，可以由一个齐次多项式的 \(k \times n\) 矩阵表示。为方便起见，假设 $d_1 \ge d_2 \ge \dots \ge d_k$。显然，复数 $c_{ij}$ 的满秩矩阵 $(c_{ij}x^j)$ 定义 \(F_\beta\) 的元素。参照示例 5.2，我们看到形式为 \((a_{ij}x^{d_i-d_j})\) 的可逆矩阵定义了 \(F_\beta\) 这一元素集合的同构，其中 $a_{ij}$ 是复数，且当 $d_j > d_i$ 时 $a_{ij} = 0$。由此，人们可能天真地猜测 \(F_\beta\) 有一个由以下给出的分量

$F_{d_1, \dots, d_k} = (M_{k \times n} \setminus \Delta) / U$

其中 \(\Delta \subset M_{k \times n}\) 是秩小于 \(k\) 的矩阵，而 \(U\) 是 \(GL_k\) 的子群，等于块上三角矩阵，其块大小由 \(d_i\) 的重数给出。事实上，这一识别是正确的（参见 [25]）。

### 8. I-函数的一个公式

准映射 I-函数被宣传为格罗莫夫-威特家族中一个更易处理的成员，一个在镜像映射后能恢复格罗莫夫-威特不变量的生成函数，但（据称）具有一个封闭公式。但是，在实践中，如何写出 \(V//G\) 的准映射 I-函数呢？

当 \(G\) 是阿贝尔群时，答案是众所周知的（参见 [17] 或 [7]）。为了处理非阿贝尔群，策略是为 I-函数证明一个 *阿贝尔/非阿贝尔对应*。“阿贝尔/非阿贝尔对应”贯穿于表示理论和几何学；这些结果的基本思想是，如果 \(T\) 是 \(G\) 的极大托鲁斯，则将由 \(G\) 决定的某些数据与由 \(T\) 决定的相应数据联系起来。在我们的情况中，\(G\) 的一个字符 \(\theta\) 限制为 \(T\) 的一个字符，因此人们可以尝试从更容易获得的 \(V//_\theta T\) 的不变量中恢复 \(V//_\theta G\) 的各种不变量（包括 I-函数）。大多数阿贝尔/非阿贝尔对应使用 \(G\) 中 \(T\) 的 *韦尔群* \(W\)，它等于 \(T\) 的正规化子群与托鲁斯 \(T\) 本身的商：\(W = N_G(T)/T\)。

### 示例 8.1. 我们描述 \(\mathbb{P}^1\) 上主丛的一个“阿贝尔/非阿贝尔对应”。令 \(\mathscr{T}\) 为一个主 \(T\)-丛；然后如果我们让 \(T\) 通过左乘作用于 \(G\)，则关联丛 \(\mathscr{T} \times_T G\) 是一个主 \(G\)-丛。存在一个由字符限制诱导的群同态 \(\tau : \text{Hom}(\chi(T), \mathbb{Z}) \to \text{Hom}(\chi(G), \mathbb{Z})\)，如果 \(\mathscr{T}\) 的度为 \(\vec{\beta} \in \text{Hom}(\chi(T), \mathbb{Z})\)，则 \(\mathscr{T} \times_T G\) 的度为 \(\tau(\vec{\beta})\)。此外，\(G\) 中 \(T\) 的韦尔群作用于 \(\text{Hom}(\chi(T), \mathbb{Z})\)。格罗滕迪克的分类定理 [20] 表明，每个主 \(G\)-丛都可以写成某个 \(\mathscr{T}\) 的 \(\mathscr{T} \times_T G\)，并且 \(\mathscr{T} \times_T G\) 的同构类由 \(\text{Hom}(\chi(T), \mathbb{Z})\) 中 \(\vec{\beta}\) 的韦尔轨道决定。

我们可以如下理解 \(V//G\) 的共体学。存在一个定义在 \(A = V^*(G)/T \subset V^*(T)/T\) 上的理性映射 \(p : V//T \dashrightarrow V//G\)。令 \(W\) 表示 \(G\) 中 \(T\) 的韦尔群；那么 \(W\) 作用于 \(A\) 进而作用于 \(H^*(A, \mathbb{Q})\)。一个经典论证表明，\(p^*\) 定义了从 \(H^*(V//G, \mathbb{Q})\) 到 \(H^*(A, \mathbb{Q})^W\) 的一个同构（这可以被视为共体学的一个阿贝尔/非阿贝尔对应 \(^1\)）。这很有用，因为我们可以从 \(T\) 的字符中写出 \(H^*(A, \mathbb{Q})\) 中的显式类：如果 \(\xi \in \chi(T)\)，令 \(L_\xi\) 表示 \(A\) 上的线丛 \(V^*(G) \times_T \mathbb{C}_\xi\)。这给出了一个类 \(c_1(L_\xi)\)，在适当定义下，映射 \(\xi \mapsto c_1(L_\xi)\) 是 \(W\)-等变的。

有了这种语言，我们现在可以写出准映射 $I$-函数的一个公式。因为该公式用 \(V//T\) 的 $I$-函数和韦尔群来表达 \(V//G$ 的 $I$-函数，我们称其为 $I$-函数的阿贝尔/非阿贝尔对应。

### 定理 8.2. [25] 令 \(G\) 为一个约化代数群，令 \(T\) 为 \(G\) 的一个极大托鲁斯。假设 \(G\) 作用于一个向量空间 \(V\)，并且该作用限制到 \(T\) 的权重为 \(\xi_1, \dots, \xi_n \in \chi(T)\)。那么 \(V//G\) 的 \(I\)-函数的系数满足

```
(8.1) \( I_\beta^{V//G}(z) = \sum_{\tilde{\beta} \to \beta} \left( \prod_\alpha \frac{\prod_{k=-\infty}^{\tilde{c}_1(L_\alpha)}(c_1(L_\alpha) + kz)}{\prod_{k=-\infty}^{-\tilde{c}_1(L_\alpha)}(c_1(L_\alpha) + kz)} \right) I_\beta^{V//T}(z) \)
```

其中

```
(8.2) \( I_\beta^{V//T}(z) = \prod_{i=1}^n \frac{\prod_{k=-\infty}^{\tilde{c}_1(L_{\xi_i})}(c_1(L_{\xi_i}) + kz)}{\prod_{k=-\infty}^{\beta(\xi_i)}(c_1(L_{\xi_i}) + kz)} \)
```

对 \(\tau^{-1}(\beta)\) 中所有有效的 \(\tilde{\beta}\) 求和，变量 \(\alpha\) 遍历 \(G\) 的根，且 (8.1) 中的等式是在将两边都拉回到 \(H^*(A, \mathbb{Q})\) 之后的等式。

托鲁斯 \(I\)-函数系数的公式 (8.2) 最初由 Givental 在 [17] 中给出（注意准映射 \(I\)-函数与 Givental 的 \(I\)-函数相差一个指数因子）。定理 8.2 有自然推广到扭转和等变 \(I\)-函数。

该定理的一个应用是大类目标上的量子共体学中的阿贝尔/非阿贝尔对应。确实，对于这些目标，该对应在 [10] 中被归约为小 \(J\)-函数的对应，而 [8] 的壁穿越结果将其转化为定理 8.2 中小 \(I\)-函数的关系。（Gonzalez-Woodward 在 [19] 中使用交集几何证明了一个更一般的量子共体学阿贝尔/非阿贝尔对应定理。）第二个应用由 Kalashnikov [21] 提出，即通过比较它们的量子周期来识别非奇异 Fano 4-重形，这些量子周期由它们的 \(I\)-函数确定（该参考文献还在目标为箭旗多样性时为定理 8.2 提供了一个独立证明）。第三，定理 8.2 的证明非常几何，因此易于转移到 K-理论设置中，为 K-理论 \(I\)-函数提供了一个类似公式。通过为 \(I\)-函数提供显式公式，定理 8.2 应该有助于格罗莫夫-威特理论中示例的计算，并可能导致新关系的发现。

我们以定理 8.2 证明的草图结束本文。

### 定理 8.2 证明草图. 为了计算 (7.1) 中的 \(I\)-函数系数 \(I_\beta^{V//G}(z)\)，关键步骤是识别不动点轨迹 \(F_\beta\)。事实上，\(F_\beta\) 的连通分量由准映射的主丛 \(\mathscr{P}\) 的同构类索引，或者等价地由 \(\tau^{-1}(\beta)\) 中的韦尔轨道索引（参见示例 8.1）。为这些轨道选择代表元 \(\tilde{\beta}_i\)，并令 \(F_{\tilde{\beta}_i}\) 表示相应的不动点轨迹分量。如同我们在示例 7.5 中为格拉斯曼所做的那样，我们可以天真地猜测 \(F_{\tilde{\beta}_i}\) 应该是什么变种。

推广示例 4.3，从 \(\mathbb{P}^1\) 到 \(V//G\) 的准映射可以写成齐次多项式的一个向量。如果它在 \(F_\beta\) 中，那么它在 \([0:1]\) 处有一个唯一的基点，因此我们希望可以选择关于 \(x\) 的多项式

仅此。因此，如果 $T$ 作用于 $V$ 且权重为 $\xi_1, \dots, \xi_n$，定义 $V_{\hat{\beta}}$ 为具有元素的向量空间

$(u_1(x), u_2(x), \dots, u_n(x))$，

其中 $u_j(x)$ 是 $x^{\tilde{\beta}(\xi_i)}$ 的常数倍，如果 $\tilde{\beta}(\xi_i) \ge 0$，否则 $u_j(x)$ 为零。存在一个求值映射 $ev_{\mathbf{u}} : V_{\hat{\beta}} \to V$，将 (8.3) 发送到 $(u_1(1), \dots, u_n(1))$。该映射将 $V_{\hat{\beta}}$ 嵌入为 $V$ 的子空间，其中 $\tilde{\beta}(\xi_i) \ge 0$，这使我们能够将 $V_{\hat{\beta}}$ 与 $V^*(G)$ 相交并得到一个空间 $V_{\hat{\beta}}^s$。我们猜测 $F_{\hat{\beta}}$ 的每个闭点都可以由 $V_{\hat{\beta}}^s$ 的一个点表示。

然而，$V_{\hat{\beta}}^s$ 的不同点可能不表示不同的准映射。推广示例 5.2，$V_{\hat{\beta}}^s$ 中准映射的同构是一个可逆的 $n \times n$ 多项式矩阵 $(a_{ij}(x))_{\xi_i}$，其中如果 $\tilde{\beta}(\xi_i) - \tilde{\beta}(\xi_j)$ 非负，则 $a_{ij}(x)$ 是次数为 $\tilde{\beta}(\xi_i) - \tilde{\beta}(\xi_j)$ 的齐次多项式，否则 $a_{ij}(x) = 0$。令 $P_{\hat{\beta}}$ 表示这个矩阵群；我们还有一个求值映射 $ev_{\mathbf{u}} : P_{\hat{\beta}} \to \text{Aut}(V)$，通过在 1 处求值矩阵得到。事实上，$ev_{\mathbf{u}}$ 的像在 $G$ 中，且 $ev_{\mathbf{u}}$ 将 $P_{\hat{\beta}}$ 与 $G$ 的一个抛物子群识别。

最后我们注意到 $V_{\hat{\beta}}^s / P_{\hat{\beta}}$ 带有带有以下截面的准映射的范畴族：

$$U : \frac{V_{\hat{\beta}}^s \times (\mathbb{C}^2 \setminus \{0\})}{(\mathbf{u}, \mathbf{x}) \sim (A\mathbf{u}, t\mathbf{x})} \longrightarrow \frac{V_{\hat{\beta}}^s \times (\mathbb{C}^2 \setminus \{0\}) \times V}{(\mathbf{u}, \mathbf{x}, \mathbf{v}) \sim (A\mathbf{u}, t\mathbf{x}, [t^{\tilde{\beta}(\xi)}] A(\mathbf{x})\mathbf{v})}$$ $$(\mathbf{u}, \mathbf{x}) \mapsto (\mathbf{u}, \mathbf{x}, \mathbf{u}(\mathbf{x}))$$

其中 $(\mathbf{u}, \mathbf{x}, \mathbf{v})$ 在 $V_{\hat{\beta}}^s \times (\mathbb{C}^2 \setminus \{0\}) \times V$ 中，且 $(A, t) \in P_{\hat{\beta}} \times \mathbb{C}^*$，而 $[t^{\tilde{\beta}(\xi)}]$ 表示对角线为 $(t^{\tilde{\beta}(\xi_1)}, \dots, t^{\tilde{\beta}(\xi_n)})$ 的矩阵。这个矩阵因子保证了这个向量束族的每个几何纤维都是同构类型 $\hat{\beta}$。这个范畴族定义了从 $V_{\hat{\beta}}^s / P_{\hat{\beta}}$ 到 $F_{\hat{\beta}}$ 的一个映射，而定理 8.2 最难的部分是证明这个态射是一个同构。证明利用了 $F_{\hat{\beta}}$ 上的阻塞消失，而且这个栈是光滑的。

从此，定理 8.2 中公式的计算相对简单。求值映射 $V_{\hat{\beta}}^s / P_{\hat{\beta}} \to V // G$（将 $x$ 发送到 1）分解为

$$V_{\hat{\beta}}^s / P_{\hat{\beta}} \xrightarrow{1'} V^s / P_{\hat{\beta}} \xrightarrow{h} V^s / G,$$

其中第一个映射是闭嵌入（回顾 $V_{\hat{\beta}}^s$ 是 $V$ 的子空间），且 $h$ 是一个旗丛（$P_{\hat{\beta}}$ 是 $G$ 的一个抛物子群）。回顾等式 (8.1) 仅在将两边拉回到 $V^*(G)/T$ 后才成立，所以令 $\Psi : V^*(G)/T \to V^*(G)/G$ 为投影。我们计算

$$\Psi^* I_{\hat{\beta}}^{V // G}(z) = \Psi^* \sum_{\hat{\beta}_1} (ev_{\mathbf{u}}^*)_* \frac{[F_{\hat{\beta}_1}]^{vir}}{ec_-(N_{(F_{\hat{\beta}_1})})} = \sum_{\hat{\beta}_1} \Psi^* h_{1*} \frac{1}{ec_-(N_{(F_{\hat{\beta}_1})}^{vir})}$$

其中我们使用了 $[F_{\hat{\beta}}]^{vir} = 1$，因为 $F_{\hat{\beta}}$ 是光滑的且阻塞消失（参见示例 6.1）。

为了计算 $ec_-(N_{(F_{\hat{\beta}})^{vir}})$，我们使用绝对阻塞理论对 $F_{\hat{\beta}}$ 的限制是 $R^\bullet \pi_* \mathcal{F}$，其中 $\mathcal{F}$ 是 $(V_{\hat{\beta}}^s / P_{\hat{\beta}}) \times \mathbb{P}^1$ 上由以下定义的层：

exact sequence

$$0 \to \mathcal{A} \to \mathcal{B} \to \mathcal{F} \to 0$$

其中

$$\mathcal{A} = \frac{V_{\beta_1}^* \times (\mathbb{C}^2 \setminus \{0\}) \times \mathfrak{g}}{(\mathbf{u}, X, X') \sim (A\mathbf{u}, t\mathbf{X}, [t^{\beta_1(i)}]A(\mathbf{u}) \cdot X)} \quad \text{and} \quad \mathcal{B} = \frac{V_{\beta_1}^* \times (\mathbb{C}^2 \setminus \{0\}) \times V}{(\mathbf{u}, x, v) \sim (A\mathbf{u}, t\mathbf{x}, [t^{\beta_1(i)}]A(\mathbf{u}) \cdot v)}.$$

所以 $ec_* (N_{P_{\beta_1}^V}^V)$ 是 $\mathcal{A}$ 和 $\mathcal{B}$ 的推forward的移动部分的某个比率（参见 (8.5)）。我们使用投影公式计算 $i_*$，注意 $V_{\beta_1}^*$ 是 $V^*$ 上丛 $V^* \times (V/\bar{V}_{\beta_1})$ 的范畴截面的零点集。我们使用 Brion [4] 的引理计算 $\Psi h_*$，这引入了关于 Weyl 群的额外求和。经过这些步骤，我们有

(8.5) $$\Psi^* I_\beta^{V/G}(z) = \sum_{\beta} \sum_{W/W_L} \omega \left[ \frac{e^{c_* (V^* \times_T (V/\bar{V}_{\beta_1}))}}{ \prod_{R \in R^+ \backslash R_L} c_1(L_a) } \frac{ec_* (R^0 \pi_* \mathcal{A})^{\text{mov}} ec_* (R^1 \pi_* \mathcal{B})^{\text{mov}}}{ ec_* (R^0 \pi_* \mathcal{B})^{\text{mov}} ec_* (R^1 \pi_* \mathcal{A})^{\text{mov}}} \right]$$

其中 $\mathcal{A}$ 和 $\mathcal{B}$ 现在表示 $V^*(G)/T$ 上的类似丛，而 $L$ 是包含 $T$ 的 $P_{\beta_1}$ 的 Levi 子群，具有根 $R_L$ 和 Weyl 群 $W_L$，且 $R^+$ 是包含在 $P_{\beta_1}$ 中的 $G$ 的 Borel 子群的相反根。

可以检查 $W_L$ 正是 $\beta$ 在 $\text{Hom}(\chi(T), \mathbb{Z})$ 中的稳定子群，并且双重求和和群作用可以简化为对 $\tau^{-1}(\beta)$ 中所有 $\vec{\beta}$ 的单一求和，给出

$$\Psi^* I_\beta^{V/G}(z) = \sum_{\vec{\beta} \to \beta} \frac{e^{c_* (V^* \times_T (V/\bar{V}_{\beta_1}))} ec_* (R^0 \pi_* \mathcal{A})^{\text{mov}} ec_* (R^1 \pi_* \mathcal{B})^{\text{mov}}}{ \prod_{R \in R^+ \backslash R_L} c_1(L_a) ec_* (R^0 \pi_* \mathcal{B})^{\text{mov}} ec_* (R^1 \pi_* \mathcal{A})^{\text{mov}} }.$$

从此，剩下的就是计算欧拉类。人们发现来自 $\mathcal{A}$ 和旗推forward $h_*$ 的类给出了 (8.1) 中的扭曲因子：

$$\frac{ec_* (R^0 \pi_* \mathcal{A})^{\text{mov}}}{\prod_{\alpha \in R^+ \backslash R_L} c_1(L_\alpha) ec_* (R^1 \pi_* \mathcal{A})^{\text{mov}}} = \left( \prod_\alpha \frac{\prod_{k=-\infty}^{\bar{c}_1(L_\alpha)} (c_1(L_\alpha) + kz)}{\prod_{k=-\infty}^{\bar{c}_1(L_\alpha)} (c_1(L_\alpha) + kz)} \right)$$

而来自 $\mathcal{B}$ 和包含推forward $i_*$ 的类给出了 toric $I$-函数：

$$\frac{e(V^* \times_T (V/\bar{V}_{\beta_1}))}{ec_* (R^0 \pi_* \mathcal{B})^{\text{mov}}} = I_\beta^{V//T}(z).$$ \(\square\)

## References

- [1] Luca Battistella, Francesca Carocci, 和 Cristina Manolache, *面向从事数学工作的数学家的虚类*, SIGMA Symmetry Integrability Geom. Methods Appl. **16** (2020), 论文编号 09, 38 页. DOI 10.3842/SIGMA.2020.020. MR 4084288
- [2] K. Behrend 和 B. Fantechi, *内在正常锥*, Invent. Math. **128** (1997), 第 1 期, 45-88. DOI 10.1007/s002220050113. MR 1437495
- [3] Aaron Bertram, *用 torus 作用枚举理性曲线的另一种方法*, Invent. Math. **142** (2000), 第 3 期, 487-512, DOI 10.1007/s002220000004. MR 1804168
- [4] Michel Brion, *旗丛的推forward 和 Todd 类*, Parameter spaces (Warsaw, 1994), Banach Center Publ., vol. 36, Polish Acad. Sci. Inst. Math., Warsaw, 1996, pp. 45-50. MR 1481478
- [5] Michel Brion, *关于纤维丛的自同构群*, Publ. Mat. Urug. **12** (2011), 39-66. MR 3012239
- [6] Hai-Liang Chang, Young-Hoon Kiem, 和 Jun Li, 用于余截局部化虚循环的 torus 局部化和壁穿越, Adv. Math. **308** (2017), 964-986, DOI 10.1016/j.aim.2016.12.019. MR3600080
- [7] Junho Chaan-Fontaine 和 Bumsig Kim, 稳定 toric 准映射的模栈, Adv. Math. **225** (2010), 第 6 期, 3022-3051, DOI 10.1016/j.aim.2010.03.023. MR2729000
- [8] Junho Chaan-Fontaine 和 Bumsig Kim, 属零准映射理论和镜像映射中的壁穿越, Algebr. Geom. **1** (2014), 第 4 期, 400-448, DOI 10.14231/AG-2014-019. MR3272909
- [9] Junho Chaan-Fontaine, Bumsig Kim, 和 Davesh Maulik, 稳定准映射到 GIT 商, J. Geom. Phys. **75** (2014), 17-47, DOI 10.1016/j.geomphys.2013.08.019. MR3126932
- [10] Junho Chaan-Fontaine, Bumsig Kim, 和 Claude Sabbah, 阿贝尔/非阿贝尔对应和 Frobenius 势, Invent. Math. **171** (2008), 第 2 期, 301-343, DOI 10.1007/s00222-007-0092-x. MR2367022
- [11] Junho Chaan-Fontaine, Bumsig Kim, 准映射理论, 国际数学家大会论文集—首尔 2014. 第 II 卷, Kyung Moon Sa, 首尔, 2014, pp. 615-633. MR3728630
- [12] Junho Chaan-Fontaine 和 Bumsig Kim, 大 I-函数, 模理论的发展—京都 2013, Adv. Stud. Pure Math., vol. 69, Math. Soc. Japan, 东京, 2016, pp. 323-347, DOI 10.2969/aspm/09610323. MR3586512
- [13] Junho Chaan-Fontaine 和 Bumsig Kim, 半正目标的高属准映射壁穿越, J. Eur. Math. Soc. (JEMS) **19** (2017), 第 7 期, 2051-2102, DOI 10.4171/JEMS/713. MR3656479
- [14] Brian Conrad, 广义椭圆曲线的算术模, J. Inst. Math. Jussieu **6** (2007), 第 2 期, 209-278, DOI 10.1017/S1474748006000080. MR2316164
- [15] Geir Ellingsrud 和 Stein Arild Strømme, 关于几何商的 Chow 环, Ann. of Math. (2) **130** (1989), 第 1 期, 159-187, DOI 10.2307/1971479. MR1005610
- [16] Barbara Fantechi, 面向大众的栈, 欧洲数学大会, 第 I 卷 (巴塞罗那, 2000), Progr. Math., vol. 201, Birkhäuser, 巴塞尔, 2001, pp. 349-359. MR1905329
- [17] Alexander Givental, toric 完全交集的镜像定理, 拓扑场论、原始形式及相关主题 (京都, 1996), Progr. Math., vol. 160, Birkhäuser Boston, 波士顿, MA, 1998, pp. 141-175. MR1653024
- [18] Alexander B. Givental, 等变 Gromov-Witten 不变量, Internat. Math. Res. Notices **13** (1996), 613-663, DOI 10.1155/S1073792896000414. MR1408320
- [19] Eduardo González 和 Chris Woodward, qde 解的量子 Witten 局部化和阿贝尔化, arXiv:0811.3386, 2016.
- [20] A. Grothendieck, 关于黎曼球面上全纯纤维的分类 (法语), Amer. J. Math. **79** (1957), 121-138, DOI 10.2307/2372388. MR87176
- [21] Eleny-Nicoleta Ionel, Gromov-Witten 理论中的属一枚举不变量, Proc. A. **475** (2019), 20182228, 20180719, 23. MR3964122
- [22] Bumsig Kim, 稳定准映射, Commun. Korean Math. Soc. **27** (2012), 第 3 期, 571-581, DOI 10.4134/CKMS.2012.27.3.571. MR2978724
- [23] A. D. King, 有限维代数表示的模, Quart. J. Math. Oxford Ser. (2) **45** (1994), 第 180 期, 515-530, DOI 10.1093/qmath/45.4.515. MR1315461
- [24] Shaun Martin, 由非阿贝尔群及其极大 torus 的辛商, arXiv:math/0001002v1, 2000 年 1 月.
- [25] Rachel Webb, I-函数的阿贝尔-非阿贝尔对应, arXiv:1804.07786v2, 2018.
- [26] Rachel Webb, 函子性与截面的模，并应用于准映射, 博士论文, 密歇根大学, 2020 年 5 月.





# 测距线性西格玛模型简介

艾米丽·克拉德

摘要。我们描述测距线性西格玛模型（GLSM）的定义，重点关注Fan–Jarvis–Ruan–Witten理论及其推广——混合模型。这些理论通过著名的Landau–Ginzburg/Calabi–Yau（LG/CY）对应关系，与加权射影空间中完全交集的Gromov–Witten理论相关。我们讨论LG/CY对应关系如何赋予GLSM以意义，反之，如何利用GLSM视角在许多情况下证明该对应关系。

这些讲座的目的是阐释测距线性西格玛模型（即GLSM）的定义，它是Gromov–Witten理论以及其他（或许不太熟悉）对象（如Fan–Jarvis–Ruan–Witten（FJRW）理论）的推广。特别是，我们表明，从GLSM视角来看，FJRW理论的定义是Gromov–Witten理论定义的一个完全自然的类比。著名的Landau–Ginzburg/Calabi–Yau对应关系将这两种理论联系起来，并将两者置于GLSM更一般的语境中，暗示了证明该对应关系的一种方法。在最后一讲中，我们讨论属零情况下Landau–Ginzburg/Calabi–Yau对应关系的证明，并提及指向高属证明的正在进行的工作。

## 1. 轨形和Gromov–Witten理论初步

在开始讨论GLSM之前，我们必须回顾关于轨形及其共体论的一些基础知识，以及Gromov–Witten理论和量子共体论的定义。

### 1.1. 什么是轨形？

粗略地说，轨形是局部与欧氏空间开集在有限群作用下的商同胚的空间。更准确地说，与流形定义类似，轨形的定义使用兼容轨形图集的语言。

定义1.1. 设X为拓扑空间。X上的轨形图表由以下部分组成：

- (1) 一个开集 \( U \subseteq X \)；
- (2) 某个 \( n \) 的开集 \( \tilde{U} \subseteq \mathbb{R}^n \)；
- (3) 有限群 $G$ 在 $\tilde{U}$ 上的光滑作用；
- (4) 一个连续的、$G$-不变映射 $\phi : \tilde{U} \to U$，使得诱导映射
  \(\phi : \tilde{U}/G \to U\)
  是一个同胚。

从此，必须规定两个重叠的轨形图表何时兼容。这出人意料地微妙，我们鼓励细心的读者在继续阅读之前先尝试自己写出一个合理的定义。

定义1.2. 我们说一个轨形图表

\(\tilde{V}/H \xrightarrow{\varphi} V \subseteq X\)

是轨形图表

\(\tilde{U}/G \xrightarrow{\phi} U \subseteq X\)

的子图表，如果 \(V \subseteq U\) 且存在群同态 \(\tau : H \to G\) 和光滑嵌入
\(\iota : \tilde{V} \hookrightarrow \tilde{U}\) 使得

- (1) 对所有 \(x \in \tilde{V}\) 和 \(h \in H\)，\(\iota(h \cdot x) = \tau(h) \cdot \iota(x)\)，其中 \(\cdot\) 表示 \(H\) 在 \(\tilde{V}\) 上和 \(G\) 在 \(\tilde{U}\) 上的群作用；
- (2) 对所有 \(x \in \tilde{V}\)，\(\varphi(x) = \tilde{\phi}(\iota(x))\)；
- (3) 对每个 \(x \in \tilde{V}\)，稳定子群 \(H_x\) 与稳定子群 \(G_{\iota(x)}\) 同构。

给定两个轨形图表

\(\tilde{U}_1/G_1 \xrightarrow{\phi_1} U_1 \subseteq X\) 和 \(\tilde{U}_2/G_2 \xrightarrow{\phi_2} U_2 \subseteq X\),

我们说这些图表兼容，如果 \(U_1 \cap U_2\) 的每个点都包含在一个开集 \(U_3\) 中，使得

\(\tilde{U}_3/G_3 \xrightarrow{\phi_3} U_3 \subseteq X\)

是两个原始图表的子图表。

在定义了图表的兼容性后，我们终于可以给出轨形的精确定义。

定义1.3. （光滑）轨形 \(\mathcal{X}\) 是拓扑空间 \(X\) 与一组覆盖 \(X\) 的兼容图表族。

关键点在于，尽管 \(U\) 与 \(\tilde{U}/G\) 同胚，但轨形图表记住的不仅仅是拓扑商 \(\tilde{U}/G\)：它记住了作用的 \(G\)，具体地说，记住了该作用具有各向异性的位置。特别是，轨形图表兼容性的定义意味着每个点 \(x \in X\) 都有一个定义明确的各向异性群（直到同构）。

定义1.4. 设 \(\mathcal{X}\) 为轨形，\(x \in X\)。选择任意轨形图表 \(\phi : \tilde{U}/G \to U\)（其中 \(x \in U\)）和任意 \(\tilde{x} \in \tilde{U}\)（使得 \(\phi(\tilde{x}) = x\)）。那么 \(x\) 的各向异性群（或稳定子群），记作 \(G_x\)，是 \(\tilde{x}\) 在 \(G\) 作用下的稳定子群。

虽然 \(G_x\) 的定义似乎取决于轨形图表和原像 \(\tilde{x}\) 的选择，但在同一轨形图表中选择不同的 \(\tilde{x}\) 会产生同构的稳定子群，因为 \(\tilde{\phi}\) 是 \(G\)-不变的；而选择不同的轨形图表则根据定义1.2的条件(3)产生同构的稳定子群。

非正式地，我们常常将轨形视为流形，其中每个具有非平凡稳定子群的点都标记了该稳定子群。带着这一视角，让我们转向一些轨形的关键示例。

示例1.5. 设循环群 $\mathbb{Z}_n$ 通过 $n$ 次单位根的乘法作用于 $\mathbb{C}$。作为拓扑空间，商 $\mathbb{C}/\mathbb{Z}_n$ 通过映射与 $\mathbb{C}$ 同胚

$$\phi: \mathbb{C}/\mathbb{Z}_n \to \mathbb{C}\\ \phi([z]) = z^n$$

其逆映射为 $z \mapsto [z^{1/n}]$。（这里，我们用 $[\cdot]$ 表示商 $\mathbb{C}/\mathbb{Z}_n$ 中的等价类。）因此，若令 $X = \mathbb{C}$，则在 $X$ 上存在一个由 $\widetilde{U} = \mathbb{C}, G = \mathbb{Z}_n$ 给出的全局轨形图表，以及

$$\widetilde{\phi}: \widetilde{U} \to X\\ \widetilde{\phi}(z) = z^n.$$

我们将得到的轨形记为 $\mathcal{X} = [\mathbb{C}/\mathbb{Z}_n]$。

在 $[\mathbb{C}/\mathbb{Z}_n]$ 中，任何非零元素 $x \in X$ 的各向异性群都是平凡的，而 $0 \in X$ 的各向异性群是 $\mathbb{Z}_n$。因此，人们通常将轨形 $[\mathbb{C}/\mathbb{Z}_n]$ 图形地表示为空间 $X = \mathbb{C}$，并在原点处附加一个群 $\mathbb{Z}_n$ 的副本。

示例1.6. 推广上述示例，设 $M$ 为任意光滑流形，$G$ 为在 $M$ 上光滑作用的有限群。那么存在一个记为 $[M/G]$ 的轨形，其底层拓扑空间为 $X = M/G$。为了构造轨形图表，人们利用这样一个事实：任何 $x \in M$，若 $G$-作用具有各向异性群 $G_x$，则它包含在一个（流形）图表 $U_x \cong \mathbb{R}^k$ 中，且 $U_x$ 在 $G_x$ 作用下不变。轨形图表则由子集 $U_x/G_x \subseteq M/G$ 组成，伴随商映射 $\phi_x: \widetilde{U}_x \to U_x/G_x$ 以及由同胚 $\widetilde{U}_x \cong U_x$ 诱导的 $G_x$ 在 $\widetilde{U}_x$ 上的作用。

任何形式为 $[M/G]$ 的轨形称为**全局商**。一个出人意料地丰富的特例是以下情形。

示例1.7. 如果 $M$ 是一个单点且 $G$ 是任意有限群（在点上以唯一可能的方式作用），我们将得到的全局商轨形记为 $BG$。

另一方面，以下示例对于某些参数 $w_0, \dots, w_n$ 的值，可证明不是全局商：

示例1.8. 设 $\mathbb{C}^*$ 按以下方式作用于 $\mathbb{C}^{n+1}$

$$\lambda \cdot (z_0, \dots, z_n) = (\lambda^{w_0}z_0, \dots, \lambda^{w_n}z_n),$$

其中 $w_0, \dots, w_n$ 为正整数。那么存在一个轨形

$$\mathcal{X} = \mathbb{P}(w_0, \dots, w_n),$$

称为**加权射影空间**，其中 $X$ 是拓扑商

$$X = (\mathbb{C}^{n+1} \setminus \{0\})/\mathbb{C}^*.$$

为了构造轨形图表，首先注意，如同普通射影空间的情况一样，每个 $x \in X$ 都包含在以下子集之一中

$$U_i = \{[z_0, \dots, z_n] \in (\mathbb{C}^{n+1} \setminus \{0\})/\mathbb{C}^* \mid z_i \neq 0\} \subseteq X.$$




然后 $\tilde{U}_i \cong \mathbb{C}^n$，其上的坐标记作 $(z_0, \dots, z_{i-1}, z_{i+1}, \dots, z_n)$，而映射 $\tilde{\phi}_i : \tilde{U}_i \to U_i$ 为

$\tilde{\phi}_i(z_0, \dots, z_{i-1}, z_{i+1}, \dots, z_n) = [z_0 : \cdots : z_{i-1} : 1 : z_{i+1} : \cdots : z_n].$

$w_i$ 次单位根组 $\mu_{w_i}$ 作用于 $\tilde{U}_i$ 如下

$\zeta \cdot (z_0, \dots, z_{i-1}, z_{i+1}, \dots, z_n) = (\zeta^{w_0} z_0, \dots, \zeta^{w_{i-1}} z_{i-1}, \zeta^{w_{i+1}} z_{i+1}, \dots, \zeta^{w_n} z_n),$

可以直接验证，该作用将上述内容变为一个轨形图表。

### 练习 1.9.
考虑 $\mathbb{Z}_2$ 在托鲁斯 $\mathbb{T} = S^1 \times S^1 \subseteq \mathbb{C}^* \times \mathbb{C}^*$ 上的作用，其中 $\mathbb{Z}_2$ 的非平凡元素作用为

$(e^{it_1}, e^{it_2}) \mapsto (e^{-it_1}, e^{-it_2}).$

寻找在 $X = \mathbb{T}/\mathbb{Z}_2$ 上的轨形图表的显式图集。从拓扑上看，$X$ 是什么？

### 练习 1.10.
考虑对称群 $S_3$ 对 $\mathbb{P}^1 \times \mathbb{P}^1 \times \mathbb{P}^1$ 的作用，通过置换三个坐标给出；由此得到的拓扑商是 _对称积_ $X = S^3(\mathbb{P}^1)$。在哪些点上 $S_3$ 的作用有非平凡各向同性，各向同性群是什么？在 $X$ 上找到一个轨形图表的显式图集，并说服自己，从拓扑上看，$X \cong \mathbb{P}^3$。

## 1.2. 轨形向量束与轨形共体学初步。

通常，人们可能将流形上的几何构造适当地推广到轨形上。在定义流形构造的轨形类比时，其哲学是在图表 $\tilde{U}$ 上应用流形构造，并坚持其关于局部群 $G$ 的作用是等变的。

当轨形是全局商时，这一想法最容易表述清楚。例如，在这种情况下，向量束的轨形类比可以定义如下。

### 定义 1.11.
设 $\mathcal{X} = [M/G]$ 为一个全局商轨形。那么 $\mathcal{X}$ 上的一个 _轨形向量束_ 由一个向量束 $\pi : E \to M$ 以及 $G$ 在 $E$ 上的作用组成，该作用将每个 $x \in M$ 上的纤维线性地映射到 $gx$ 上的纤维。$\mathcal{X}$ 上轨形向量束的一个截面是 $\pi$ 的一个截面 $s$，它关于 $E$ 和 $M$ 上的 $G$-作用是等变的。

通过在轨形图表中执行上述构造，该定义可以推广到任意轨形；有关仔细定义，请读者参阅 [2, Section 2.3]。

轨形也有其自身的切触束版本。在全局商情况下，定义如下。

### 定义 1.12.
设 $\mathcal{X} = [M/G]$ 为一个全局商轨形。那么 $\mathcal{X}$ 的 _切触束_，记作 $T\mathcal{X}$，是由普通切触束 $\pi : TM \to M$ 定义的轨形向量束，$G$ 通过其在 $M$ 上的作用的导数在其上作用。

向量束上的典型运算扩展到轨形设置，因此，在定义切触束 $T\mathcal{X}$ 后，可以定义余切触束、其外幂 $\wedge^k T^*\mathcal{X}$ 以及 $\wedge^k T^*\mathcal{X}$ 的截面——即微分 $k$-形式。这导致了轨形 de Rham 共体学 $H_{dR}^*(\mathcal{X})$ 的定义。

不幸的是，然而，轨形 de Rham 共体学的这一定义没有捕获轨形结构的任何信息。更精确地说，有以下定理。

### 定理 1.13 (Satake).
对于任何具有底层拓扑空间 $X$ 的轨形 $\mathcal{X}$，存在同构
$H^*_{dR}(\mathcal{X}) \cong H^*(X;\mathbb{R}).$

例如，$B G$ 的轨形 de Rham 共体学仅仅是一个点的共体学；它看不到群 $G$ 的任何信息。

陈和若安 [5] 提出了摆脱这种不幸局面的方法：首先应定义轨形量子共体学，然后限制其零度部分，以获得真正考虑轨形结构的轨形共体学定义。

在讨论陈-若安的轨形共体学定义之前，我们先回顾非轨形设置中量子共体学的基础知识。

## 1.3. Gromov-Witten 理论与量子共体学回顾。

设 $X$ 为光滑射影品种，为简单起见，固定一个嵌入 $i : X \hookrightarrow \mathbb{P}^r$。对于任何整数 $n, \beta \ge 0$，到 $X$ 的属零稳态映射的模空间是元组 $(C; q_1, \dots, q_n; f)$ 的参数空间 $\overline{\mathcal{M}}_{0,n}(X, \beta)$，其中

- $C$ 是（算术）属零且最多具有节点奇点的代数曲线；
- $q_1, \dots, q_n \in C$ 是 $C$ 上的一组不同的光滑点；
- $f : C \to X$ 是一个态射，使得 $i_* f_* [C] = \beta$ 作为 $H_2(\mathbb{P}^r; \mathbb{Z}) \cong \mathbb{Z}$ 中的一个元素；
- 数据 $(C; q_1, \dots, q_n; f)$ 是稳定的，其意义在于它具有有限个自同构，或者等价地，$C$ 上任何 $f$ 为常数的不可约分量至少有三个“特殊点”，这些点要么是标记点 $q_i$，要么是节点。

该模空间配备了评估映射

$\text{ev}_i : \overline{\mathcal{M}}_{0,n}(X, \beta) \to X$
$\text{ev}_i(C; q_1, \dots, q_n; f) = f(q_i).$

从这里，Gromov-Witten 不变量的思想是选择 $n$ 个共体类 $\alpha_1, \dots, \alpha_n \in H^*(X)$ 并研究

(1.1) \(\int_{\overline{\mathcal{M}}_{0,n}(X, \beta)} \text{ev}_1^*(\alpha_1) \cdots \text{ev}_n^*(\alpha_n).\)

特别是，如果 $\alpha_1, \dots, \alpha_n$ 是 $X$ 上子品种 $Y_1, \dots, Y_n$ 的庞加莱对偶，那么 (1.1) 将天真地捕捉 $\text{ev}_1^{-1}(Y_1) \cap \cdots \cap \text{ev}_n^{-1}(Y_n)$ 中的点数——换句话说，就是通过这 $n$ 个子品种的度-\(\beta\)、属零曲线的数量。$^1$

然而，$\overline{\mathcal{M}}_{0,n}(X, \beta)$ 可能是一个非常奇异的空间，并且可能具有不同维度的不同分量，因此通常不清楚如何以有意义的方式理解积分 (1.1)。一个深刻而困难的基础事实是，尽管存在奇异性，$\overline{\mathcal{M}}_{0,n}(X, \beta)$ 承认一个纯维同调类 $[\overline{\mathcal{M}}_{0,n}(X, \beta)]^{vir}$，它享有光滑空间上的基本类的一些性质。针对这个虚拟基本类进行积分给出了 Gromov-Witten 不变量的精确定义。

$^1$这种天真的希望是定义 Gromov-Witten 不变量的有用动机，但读者应当注意，这仅仅是动机；只有在非常罕见的特殊情况下，Gromov-Witten 不变量实际上才等于这样的曲线枚举。

### 定义 1.14.
设 \( n, \beta \in \mathbb{Z}^{\ge 0} \)，且设 \( \alpha_1, \dots, \alpha_n \in H^*(X) \)。那么相关的属零 Gromov-Witten 不变量为
\( \langle \alpha_1 \cdots \alpha_n \rangle_{0,n,\beta}^X := \int_{[\overline{\mathcal{M}}_{0,n}(X, \beta)]^{vir}} ev_1^*(\alpha_1) \cdots ev_n^*(\alpha_n). \)

我们现在准备定义品种的量子共体学。

### 定义 1.15.
设 \( q \) 表示一个形式参数，对于 \( \omega, \nu \in H^*(X) \)，定义庞加莱配对
\( (\omega, \nu) := \int_X \omega \cup \nu. \)

$X$ 的量子共体学是向量空间 \( H^*(X)[[q]] \)，配备由以下定义的乘积 *
\( \left( \alpha * \beta, \gamma \right) := \sum_{\beta \ge 0} q^\beta \langle \alpha \beta \gamma \rangle_{0,3,\beta}^X, \)

对于 \( \alpha, \beta \in H^*(X) \)，并在 \( q \) 中按线性扩展。

该定义的基本特征是其零度部分恢复了通常的共体学。

### 练习 1.16.
验证在量子乘积中设置 \( q = 0 \) 可恢复带有通常杯积的 \( H^*(X) \)。

## 1.4. 轨形共体学。

我们希望将 Gromov-Witten 不变量和量子共体学的定义推广到轨形上，但为了仔细地做到这一点，必须定义轨形态射的含义。这一定义要精确表述极其困难；它可以通过局部轨形图表中的等变态射来定义；在这样做之前，定义域轨形可能需要被细化。

与其涵盖轨形态射的仔细定义（读者可以在 [2, Section 2.4] 中找到），我们不妨满足于一个关键示例和一个关键事实。

### 示例 1.17.
设 \( \mathcal{X} = [M/G] \) 和 \( \mathcal{Y} = [N/H] \) 为全局商轨形。那么一个轨形态射的示例是一对 \( (f_0, f_1) \)，它由一个连续映射
\( f_0 : M \to N \)
和一个同态
\( f_1 : G \to H \)
组成，使得 $f_0$ 关于 $f_1$ 是等变的——即，
\( f_0(g \cdot x) = f_1(g) \cdot f_0(x) \)
对所有 \( g \in G \) 和 \( x \in M \) 成立。





事实 1.18. 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为任意轨道，并设 $f : \mathcal{X} \to \mathcal{Y}$ 为轨道态射。则 $f$ 诱导 $\mathcal{X}$ 和 $\mathcal{Y}$ 的底层拓扑空间之间的一个映射 $\overline{f} : X \to Y$，以及各向同性群的一个同态

$\lambda_x : G_x \to G_{\overline{f}(x)}$

对每个 $x \in X$。

练习 1.19. 验证在示例 1.17 的特殊情况下，确实能得到与事实 1.18 中相同的映射 $\overline{f}$ 和 $\lambda_x$。

事实 1.18 的关键要点如下。有了轨道态射的概念，就可以定义从属零轨道曲线 $C$ 到 $\mathcal{X}$ 的稳态映射 $f : C \to \mathcal{X}$ 的模空间 $\overline{\mathcal{M}}_{0,n}(\mathcal{X}, \beta)$。（粗略地说，一个 *轨道曲线* 是复维为 1 的轨道；精确定义见 [1]。）然而，在轨道设置中，每个标记点 $q_i$ 周围有两个局部数据：

- 像 $\overline{f}(q_i) \in X$，以及
- 同态 $\lambda_{q_i}$。

此外，轨道曲线的同构群是循群，由定向诱导的规范生成元 $\zeta_i$，因此 $\lambda_{q_i}$ 的数据被编码为 $\mathcal{X}$ 在 $f(q_i)$ 处的各向同性群中的单个元素 $\lambda_{q_i}(\zeta_i)$。

基于这些考虑，$\overline{\mathcal{M}}_{0,n}(\mathcal{X}, \beta)$ 上的自然求值映射不落在 $\mathcal{X}$ 本身，而是落入一个被称为惯性轨道的更丰富对象中。

定义 1.20. $\mathcal{X}$ 的 *惯性轨道* 是

(1.2) $$
I\mathcal{X} := \{(x, g) \mid x \in X, g \in G_x\}.
$$

（更精确地说，方程 (1.2) 仅描述 $I\mathcal{X}$ 的底层拓扑空间，但该拓扑空间可以赋予轨道结构。我们仅在单个示例中说明轨道结构，这是后续内容中最重要的示例。读者可参阅 [2, Section 2.5] 以获取更严谨的一般定义。）

示例 1.21. 设 $\mathcal{X} = [\mathbb{C}/\mathbb{Z}_r]$。则 $X = \mathbb{C}$，且任何非零 $x \in \mathbb{C}$ 的各向同性群均为平凡，而 $0 \in \mathbb{C}$ 的各向同性群为 $\mathbb{Z}_r$。因此，在底层空间层面，

(1.3)
$$
\begin{aligned}
I[\mathbb{C}/\mathbb{Z}_r] &= \{(x, 1) \mid x \in \mathbb{C}\} \sqcup \{(0, \zeta)\} \sqcup \{(0, \zeta^2)\} \sqcup \cdots \sqcup \{(0, \zeta^{r-1})\} \\
&\cong \mathbb{C} \sqcup \{0\} \sqcup \{0\} \sqcup \cdots \sqcup \{0\}
\end{aligned}
$$

其中 $\zeta \in \mathbb{Z}_r$ 是原始 $r$ 次单位根。为给 $I[\mathbb{C}/\mathbb{Z}_r]$ 赋予轨道结构，令 $\mathbb{Z}_r$ 通过以下方式对上述集合作用：

$(x, g \in G_x) \mapsto (hx, hgh^{-1} \in G_{hx})$

对每个 $h \in \mathbb{Z}_r$。由于 $\mathbb{Z}_r$ 是阿贝尔群，此作用等价于将 $(x, g)$ 发送到 $(hx, g)$，因此它保留 (1.3) 中的 $r$ 个分量。于是，作为轨道，

$I[\mathbb{C}/\mathbb{Z}_r] = [\mathbb{C}/\mathbb{Z}_r] \sqcup B\mathbb{Z}_r \sqcup \cdots \sqcup B\mathbb{Z}_r.$

定义惯性轨道后，求值映射为

$\text{ev}_i : \mathcal{M}_{0,n}(\mathcal{X}, \beta) \to I\mathcal{X}$

$\text{ev}_i(C; q_1, \dots, q_n; f) = (\overline{f}(q_i), \lambda_{q_i}(\zeta_i))。$

从此，格罗莫夫-惯不变量的定义原样延续，但这些不变量的插入 $\alpha_1, \dots, \alpha_n$ 选自 $H^*(IX)$ 而非 $H^*(\mathcal{X})$。特别是，轨道设置中的量子共轭论是 $H^*(IX)[[q]]$ 上的乘积结构。

鉴于练习 1.16，人们应当期望轨道的“普通”共轭论可通过令 $q=0$ 从其量子共轭论中得到。与其将其作为定理证明，不如将此结果作为轨道共轭论的定义。

**定义 1.22.** 设 $\mathcal{X}$ 为轨道。则 $\mathcal{X}$ 的 *轨道*（或 *陈-瑞安*）*共轭论* 是向量空间

$H_{CR}^*(\mathcal{X}) := H^*(\mathcal{IX}),$

其中右边表示 $I\mathcal{X}$ 的德拉姆（或奇异）共轭论，这与其底层拓扑空间的共轭论相同。$H_{CR}^*(\mathcal{X})$ 上的乘积结构是 $H^*(\mathcal{IX})[[q]]$ 上量子乘积的 $q=0$ 极限。

**练习 1.23.** 作为向量空间，$H_{CR}^*(\mathbb{C}/\mathbb{Z}_n)$ 是什么？

**练习 1.24.** 考虑带互素权重 $w_0$ 和 $w_1$ 的加权射影空间 $\mathcal{X} = \mathbb{P}(w_0, w_1)$。计算 $\mathcal{X}$ 的惯性轨道和轨道共轭论（作为向量空间）。

**练习 1.25.** 现在考虑每个权重均为 $d$ 的加权射影空间 $\mathcal{X} = \mathbb{P}(d, \dots, d)$。验证底层拓扑空间为 $X = \mathbb{P}^n$，且每个 $x \in \mathbb{P}^n$ 的各向同性群为 $G_x = \mathbb{Z}_d$。推断 $\mathbb{P}(d, \dots, d)$ 的粗底层空间是 $d$ 个 $\mathbb{P}^n$ 的不交并，因此，作为向量空间，$H_{CR}^*(\mathbb{P}(d, \dots, d))$ 是 $d$ 个 $H^*(\mathbb{P}^n)$ 的直和。

## 2. Fan-Jarvis-Ruan-Witten 理论

有了前一节发展的背景，我们准备定义这些讲义中主要研究对象之一：Fan-Jarvis-Ruan-Witten（FJRW）不变量。

### 2.1. FJRW 理论的结构

从结构上看，FJRW 理论类似于光滑射影品种 $X$ 的格罗莫夫-惯理论。特别是，它包含

- (1) 一个向量空间 $\mathcal{H}$（“态空间”），类似于格罗莫夫-惯理论中的 $H^*(X)$；
- (2) 一个装备有虚基本循的模空间 $\overline{\mathcal{M}}$，类似于格罗莫夫-惯理论中的 $\overline{\mathcal{M}}_{g,n}(X, \beta)$；
- (3) “关联子”的概念，类似于格罗莫夫-惯不变量，即与 $\mathcal{H}$ 中任何数据元组相关联的 $\overline{\mathcal{M}}$ 虚循上的积分。

然而，FJRW 理论的输入数据不是品种 $X$，而是一个多项式 $W \in \mathbb{C}[x_1, \dots, x_N]$。该多项式要求为特定类型。

**定义 2.1.** 多项式 $W \in \mathbb{C}[x_1, \dots, x_N]$ 是 *准齐次* 的，如果存在正整数 $w_1, \dots, w_N$（*权重*）和 $d$（*次数*），使得

$W(\lambda^{w_1}x_1, \dots, \lambda^{w_N}x_N) = \lambda^d W(x_1, \dots, x_N)$

对所有 $\lambda \in \mathbb{C}$ 成立。

特别是，请注意准齐次性意味着 $W$ 的零点集定义了加权射影空间 $\mathbb{P}(w_1, \dots, w_N)$ 中的超曲面 $X_W$。

除准齐次性外，在后续内容中，我们要求多项式 $W$ 满足两个进一步的技术条件：

- (1) **非退化性：** 超曲面 $X_W \subseteq \mathbb{P}(w_1, \dots, w_N)$ 作为轨道是非奇异的；
- (2) **可逆性：** $W$ 的单项式数量等于变量数量。

非退化、可逆、准齐次多项式的一个特别简单的例子——我们将在后续多次提及——是费马五次多项式。

**示例 2.2.** 设 \( W(x_1, \dots, x_5) = x_1^5 + \dots + x_5^5 \)。这是一个准齐次多项式，其中 \( w_1 = \dots = w_5 = 1 \) 且 \( d = 5 \)。

在接下来的小节中，我们将精确定义 $W$ 的 FJRW 理论的组成部分。不过，在此之前，展望最终目标以奠定讨论基础是有价值的：在第 3 节中，我们将介绍 Landau-Ginzburg/Calabi-Yau 对应关系，它断言在某些情况下 $W$ 的 FJRW 理论与 $X_W$ 的格罗莫夫-惯理论等价。我们鼓励读者牢记这一对应关系，作为后续定义的动机。

### 2.2. FJRW 理论的态空间

设 \( W \in \mathbb{C}[x_1, \dots, x_N] \) 为具有权重 \( w_1, \dots, w_N \) 和次数 $d$ 的非退化、可逆、准齐次多项式。

**定义 2.3.**

与 $W$ 关联的 \( FJRW \) 态空间是 $\mathbb{Q}$-向量空间 $\mathcal{H}_W := H^*_{CR}([\mathbb{C}^N/J], W^{+\infty}; \mathbb{Q})$，

其中

\( J := \left( \left\langle e^{2\pi i \frac{w_1}{d}}, \dots, e^{2\pi i \frac{w_N}{d}} \right\rangle \right) \subseteq (\mathbb{C}^*)^N \)

对 $\mathbb{C}^N$ 作对角作用，且

\( W^{+\infty} := W^{-1}(\rho) \)

对任何足够大的实数 $\rho$ 均成立。（得到的向量空间对于 $\rho \gg 0$ 独立于 $\rho$，因为从拓扑上看，$W^{-1}(\rho)$ 最终独立于 $\rho$。）

我们注意到，$J$ 对 $\mathbb{C}^N$ 的作用是精心构造的，使得对所有 $g \in J$ 都有 $W(g\vec{x}) = W(\vec{x})$，因此 $W$ 给出了从商空间 $\mathbb{C}^N/J$ 出发的良好定义映射。为更明确地表达 $\mathcal{H}_W$，我们回顾 $H_{CR}(X) := H^*(I X)$ 且

\( J[\mathbb{C}^N/J] := \{ (x, g) \mid x \in \mathbb{C}^N/J, g \in G_x \subseteq J \} \cong \bigsqcup_{g \in J} \mathbb{C}_g^N/J, \)

其中 $\mathbb{C}_g^N \subseteq \mathbb{C}^N$ 是 $g$ 的不动点集。因此，我们有

\( \mathcal{H}_W = \bigoplus_{g \in J} H^*(\mathbb{C}_g^N/J, W^{+\infty}; \mathbb{Q}). \)

上述出现的共轭群是普通（例如，德拉姆）共轭群，商 \( Y/G \) 的共轭论可计算为 $Y$ 的共轭论的 $G$-不变部分。因此，

(2.1) \( \mathcal{H}_W = \bigoplus_{g \in J} H^*(\mathbb{C}_g^N, W^{+\infty}; \mathbb{Q})^J, \)



其中上标表示$J$-不变部分。

EXAMPLE 2.4. 设$W(x_1, ..., x_5) = x_1^5 + \cdots + x_5^5$。则

$J = \left\langle \left(e^{2\pi i \frac{1}{5}}, ..., e^{2\pi i \frac{1}{5}}\right) \right\rangle \cong \mathbb{Z}_5,$

作用于$\mathbb{C}^5$上，通过五次单位根的乘法对角作用。鉴于$1 \in J$的作用固定所有$\mathbb{C}^5$，但任何非平凡$g \in J$的作用仅固定原点，我们有

$I[\mathbb{C}^5/J] = [\mathbb{C}^5/\mathbb{Z}_5] \sqcup \mathcal{B}\mathbb{Z}_5 \sqcup \mathcal{B}\mathbb{Z}_5 \sqcup \mathcal{B}\mathbb{Z}_5 \sqcup \mathcal{B}\mathbb{Z}_5.$

由此可得

$\mathcal{H}_W = H^*(\mathbb{C}^5, W^{+\infty}; \mathbb{Q})^{\mathbb{Z}_5} \oplus \bigoplus_{g^r \in \mathbb{Z}_5} H^*(\{0\}, \emptyset; \mathbb{Q}) = H^*(\mathbb{C}^5, W^{+\infty}; \mathbb{Q})^{\mathbb{Z}_5} \oplus \mathbb{Q}^4.$

如上例所示，状态空间分解为两类元素。

DEFINITION 2.5. 若元素$g \in J$仅固定$0 \in \mathbb{C}^N$，则称其为*窄*，这意味着$\mathcal{H}_W$中对应的直和分量是$\mathbb{Q}$的一个副本。非窄元素称为*宽*。

例如，在示例 2.4中，元素$g=1$是宽的，而$J$中所有其他$g$都是窄的。

EXERCISE 2.6. 找一个准齐次多项式的例子，使得存在一个非平凡的宽元素$g \in J$。

## 2.3. FJRW理论的模空间

令$W$如上一小节所述。则FJRW理论的模空间是元组$(C; q_1, ..., q_n; L; \phi)$的参数空间$\overline{\mathcal{M}}_{g,n}^W$，其中

- $(C; q_1, ..., q_n)$是属-$g$、$n$标记点的轨道稳定曲线；
- $L$是$C$上的轨道线丛；
- $\phi$是同构性$\phi: L^{\otimes d} \xrightarrow{\sim} \omega_{\log}$，其中$\omega_{\log} := \omega_C([q_1] + \cdots + [q_n])$，

需满足关于$L$纤维上各同构群作用的某个稳定性条件。此处的“轨道稳定曲线”具有精确含义，我们不予赘述；不过，它特指$C$仅在标记点$q_i$和节点处具有非平凡同构性。

EXAMPLE 2.7. 当$W(x_1, ..., x_5) = x_1^5 + \cdots + x_5^5$时，模空间$\overline{\mathcal{M}}_{g,n}^W$也称为5-旋量结构的模空间，常记作$\overline{\mathcal{M}}_{g,n}^{1/5}$。

## 2.4. FJRW理论的相关函数

为定义FJRW理论的相关函数，我们需通过依赖丛$L$的“重数”将模空间分解为分量，从而细化模空间的定义。

DEFINITION 2.8. 设$C$为轨道曲线，$L$为$C$上的轨道线丛，$q \in C$为同构群$G_q = \mathbb{Z}_r$的一点。则$q$包含在一个轨道图中，该图作为轨道与全局商$[\mathbb{C}/\mathbb{Z}_r]$同构；在此图上，$L$的数据由$\mathbb{C}$上的一个丛$\widetilde{L}$以及一个$\mathbb{Z}_r$作用组成，使得投影映射$\widetilde{L} \to \mathbb{C}$是等变的。特别地，$\mathbb{Z}_r$作用于$\widetilde{L}$在$q$处的纤维。$L$在$q$处的重数定义为数$mult_q(L) := m_q \in \{0, 1, \dots, r - 1\}$，使得$\mathbb{Z}_r$对$\widetilde{L}$的作用为

$\zeta \cdot (x, v) = \left(e^{2\pi i / r} x, e^{2\pi i \frac{m_q}{r}} v\right)$

在$q$附近的局部坐标中。

在$\overline{\mathcal{M}}^W_{g,n}$的情况下，稳定性条件确保所有同构群的阶整除$d$。因此，可以将$L$在任何特殊点处的重数视为$\{0, 1, \dots, d - 1\}$中的一个元素。对于元组

$m_1, \dots, m_n \in \{0, 1, \dots, d - 1\},$

我们设

$\overline{\mathcal{M}}^W_{g,(m_1,\dots,m_n)} := \{(C; q_1, \dots, q_n; L; \phi) \mid mult_{q_i}(L) = m_i \text{ for all } i\} \subset \overline{\mathcal{M}}^W_{g,n}.$

定义FJRW相关函数所需的关键观察（至少在窄情况下）是：对于任何$g \in J$，

$g = \left(e^{2\pi i \frac{m_1}{d}}, \dots, e^{2\pi i \frac{m_n}{d}}\right)$

对某些$m \in \{0, 1, \dots, d - 1\}$成立，且集合$\{0, 1, \dots, d - 1\}$正是分解(2.1)中索引$\mathcal{H}_W$直和分量的同一集合。

更具体地，我们定义窄相关函数如下。

DEFINITION 2.9. 将FJRW状态空间分解为

$\mathcal{H}_W = \oplus_{g \text{ broad}} H^*(\mathbb{C}^N_g, W^{+\infty}; \mathbb{Q}) \oplus \oplus_{g \text{ narrow}} \mathbb{Q}\{e_g\},$

其中$e_g$表示由$g$索引的$I[\mathbb{C}^N / J]$分量上的分量类。选取$n$个窄元素

$\alpha_1, \dots, \alpha_n \in \mathcal{H}_W,$

并写$\alpha_k = c_k \cdot e_{g_k}$，其中$c_k \in \mathbb{Q}$且

$g_k = \left(e^{2\pi i \frac{m_k}{d}}, \dots, e^{2\pi i \frac{m_k}{d}}\right),$

其中$m_k \in \{0, 1, \dots, d - 1\}$。然后我们定义相关的FJRW*相关函数*为

$\langle \alpha_1 \cdots \alpha_n \rangle^W_{g,n} = c_1 \cdots c_n \int_{[\overline{\mathcal{M}}^W_{g,(m_1,\dots,m_n)}]^{vir}} 1.$

要使该定义完备，需要两个困难的基本事实。首先，确实存在一个虚循环$[\overline{\mathcal{M}}^W_{g,(m_1,\dots,m_n)}]^{vir}$，上述积分可针对其定义；我们将在后续章节中多说明该循环的构造方法。其次，相关函数的定义可扩展至宽插入。第二个事实更难，此处不予讨论。对于下文感兴趣的情况，窄相关函数已足够；关于宽情况的细节，读者可参阅[19]。

本节以若干练习结束，以练习重数的概念。

EXERCISE 2.10. 设$(C; q_1, \dots, q_n)$为光滑轨道曲线，其中每个标记点$q_i$的同构群为$\mathbb{Z}_{d_i}$，且设$L$为$C$上的轨道线丛。关于$L$重数的一个基本事实是，丛

$|L| := L \otimes \mathcal{O} \left( - \sum_{i=1}^n \frac{m_i}{d} [q_i] \right)$

是从$C$的底层拓扑空间拉回的。利用此事实说明重数必须满足

$$
\sum_{i=1}^n m_i \equiv 0 \mod d. \tag{2.2}
$$

EXERCISE 2.11. 若$C$的节点$q$在$q$处的部分归一化不连通，则称其为*分离*；若$C$的所有节点均为分离，则称曲线$C$为*紧型*。请自己确信：若$L$为紧型轨道曲线上的轨道线丛，则$L$在每个节点每个分支处的重数由(2.2)以及同一节点相对分支处的重数$m'$、$m''$需满足“接吻条件”$m' + m'' \equiv 0 \mod d$共同确定。若曲线不是紧型会怎样？

EXERCISE 2.12. 通过考虑下图，在局部坐标中明确推导练习 2.10中的“基本事实”：

![](img/7f7c40051ee673381f85912431adc094_40_0.png)

其中$L$由$\mathbb{Z}_d$在$\mathbb{C} \times \mathbb{C}$上的作用\(\zeta(x, v) = (\zeta x, \zeta^m v)\)定义，而$[L]$由作用\(\zeta(x, v) = (\zeta x, v)\)定义。（相关讨论见[23, Section 2.1.4]。）

## 3. Landau–Ginzburg/Calabi–Yau对应关系

此时，读者合理地会提出两个问题：所有这些FJRW理论定义从何而来，以及这一切与由$W$定义的超曲面的Gromov–Witten理论有何关系？

这两个问题的答案都来自将FJRW理论置于Landau–Ginzburg/Calabi–Yau（LG/CY）对应关系的背景下，本节将对其进行描述。为以更易读的形式讲述这个故事，我们将注意力限制在以下情况：

$$
W = W(x_1, \dots, x_s) = x_1^5 + \dots + x_s^5,
$$

其零点集是五次三重体\(Q \subseteq \mathbb{P}^4\)。在此情况下，我们将描述Gromov–Witten理论和FJRW理论的状态空间\(H^*(Q)\)与\(\mathcal{H}_W\)之间的同构性，以及在状态空间的特定识别下，属零Gromov–Witten相关函数和FJRW相关函数的生成函数之间的“匹配”。





## 3.1. 状态空间对应。

LG/CY 对应的第一步是解释为什么状态空间 \(H^*(Q)\) 和 \(\mathcal{H}_W\) 是同构的。为此，我们引入一个更大的空间，这两个空间都可以从中构建出来。

考虑空间 \(\mathbb{C}^5 \times \mathbb{C}\)，其坐标为 \((x_1, \dots, x_5, p)\)，并令 \(\mathbb{C}^*\) 作用于该空间，使得

\(\lambda(x_1, \dots, x_5, p) = (\lambda x_1, \dots, \lambda x_5, \lambda^{-5} p).\)

那么多项式

\(\overline{W}(x_1, \dots, x_5, p) = p(x_1^5 + \dots + x_5^5)\)

是 \(\mathbb{C}^*\)-不变的，因此它给出了从商空间 \((\mathbb{C}^5 \times \mathbb{C})/\mathbb{C}^*\) 出发的一个定义良好的映射。这个商空间不是分离的，但它承认两个极大的分离子商空间；在几何不变量理论的语言中，这些是与正负字符 \(\theta \in \chi(\mathbb{C}^*) \cong \mathbb{Z}\) 相关的 GIT 商空间 \((\mathbb{C}^5 \times \mathbb{C}) //_\theta \mathbb{C}^*\)。具体来说，它们是

\(X_+ := \frac{(\mathbb{C}^5 \setminus \{0\}) \times \mathbb{C}}{\mathbb{C}^*} = \mathcal{O}_{\mathbb{P}^4}(-5)\)

和

\(X_- := \frac{\mathbb{C}^5 \times (\mathbb{C} \setminus \{0\})}{\mathbb{C}^*} = [\mathbb{C}^5/\mathbb{Z}_5].\)

\(X_-\) 相对于纤维 \(\overline{W}^{+\infty}\) 的 \(\overline{W}: X_- \to \mathbb{C}\) 的轨道共轭学，按定义，是 FJRW 状态空间 \(\mathcal{H}_W\)。另一方面，\(X_+\) 相对于纤维 \(\overline{W}^{+\infty}\) 的 \(\overline{W}: X_+ \to \mathbb{C}\) 的（轨道）共轭学是

\(H^*(\mathcal{O}_{\mathbb{P}^4}(-5), \overline{W}^{+\infty}) \cong H^*(\mathbb{P}^4, \mathbb{P}^4 \setminus Q) \cong H^*(Q),\)

其中第一个同构性来自 \(\mathcal{O}_{\mathbb{P}^4}(-5)\) 向 \(\mathbb{P}^4\) 的变形回缩（它将 \(\overline{W}^{+\infty}\) 双切地映射到 \(\mathbb{P}^4 \setminus Q\)），第二个同构性是 Thom 同构性。

通过这个论证，Gromov-Witten 和 FJRW 理论的状态空间以完全类似的方式从更大的商空间 \((\mathbb{C}^5 \times \mathbb{C})/\mathbb{C}^*\) 中产生。事实上，这个框架可以借助一些精确序列来证明两个状态空间是同构的：

\(H^*(Q) \cong \mathcal{H}_W.\)

这是 LG/CY 对应的第一部分；它最初由 Chiodo-Ruan [7] 证明。

练习 3.1. 此外，证明 \(H^*(Q)\) 的环境部分的共轭学与 \(\mathcal{H}_W\) 的窄部分之间存在同构性——也就是说，从 \(\mathbb{P}^4\) 拉回的共轭学类。

## 3.2. Gromov-Witten 和 FJRW 理论的模空间。

对应的第二部分，也是更实质性的部分，是对相关函数的比较，特别是对模空间及其虚拟基本周期的比较。

这个比较的基本结构是模仿上面解释的状态空间对应的论证；也就是说，正如状态空间对应是通过将 \(H^*(Q)\) 和 \(\mathcal{H}_W\) 都置于一个更大但行为不良的商空间 \((\mathbb{C}^5 \times \mathbb{C})/\mathbb{C}^*\) 的上下文中产生的，模空间比较则始于寻找一个更大但行为不良的模空间，\(\overline{\mathcal{M}}_{g,n}(Q, \beta)\) 和 \(\overline{\mathcal{M}}^W_{g,n}\) 都可以从中构建出来。

这个更大的模空间，记为 \(X_{g,n,\beta}\)，参数化元组 \((C; q_1, \dots, q_n; L; x_1, \dots, x_5, p)\)，其中 \((C; q_1, \dots, q_n)\) 是一个属-\(g\)、\(n\) 标记的轨道稳定曲线，\(L\) 是 \(C\) 上度为 \(\beta\) 的轨道线丛，且 \((x_1, \dots, x_5, p) \in \Gamma(L^{\boxtimes 5} \oplus (L^{\boxtimes -5} \otimes \omega_{\log}))\)，需满足某些我们在此不作明确说明的稳定性和兼容性条件。（有关更多细节，参见例如 [12]。）

就像在商空间 \((\mathbb{C}^5 \times \mathbb{C})/\mathbb{C}^*\) 的情况中一样，模空间 \(X_{g,n,\beta}\) 是非分离的；此外，它是非紧的（因为截面可以被任意复数缩放）并且不是 Deligne–Mumford 的（因为缩放线丛会导致无穷多个自同构）。尽管如此，它包含两个分离的 Deligne–Mumford 子栈：\(\vec{x}\) 处处非消失的子栈 \(X^+_{g,n,\beta}\)，以及 \(p\) 处处非消失的子栈 \(X^-_{g,n,\beta}\)。

当 \(\vec{x}\) 处处非消失时，元组 \((C; q_1, \dots, q_n; L; \vec{x})\) 等价于一个 \(n\) 标记映射 \(f : C \to \mathbb{P}^4\) 的数据，且 \(X_{g,n,\beta}\) 上的稳定性条件意味着这是一个稳定映射。此外，从这个角度来看，我们有 \(L = f^*\mathcal{O}(1)\)，因此 \(X^+_{g,n,\beta} = \{ (C; q_1, \dots, q_n; f; p) | f : C \to \mathbb{P}^4 \text{ 稳定}, p \in \Gamma(f^*\mathcal{O}(-5) \otimes \omega_{\log}) \}\)。

另一方面，当 \(p\) 处处非消失时，它平凡化了 \(L^{\boxtimes -5} \otimes \omega_{\log}\)，因此 \(X^-_{g,n,\beta} = \{ (C; q_1, \dots, q_n; L; x_1, \dots, x_5; \varphi) | x_i \in \Gamma(L), \varphi : L^{\boxtimes -5} \cong \omega_{\log} \}\)。

这两个模空间，虽然是分离的且是 Deligne–Mumford 的，但仍然不是紧的，因为每个仍然参数化一个丛的截面的选择。类似于在状态空间对应中，我们转到相对于纤维 \(\overline{W}^{+\infty}\) 的共轭学的方式，我们在模空间层面限制于子集 \(Z^+_{g,n,\beta} \subseteq X^+_{g,n,\beta}\)，其中截面 \((x_1, \dots, x_5, p)\) 满足临界集 \(\text{Crit}(\overline{W}) \subseteq \mathbb{C}^5 \times \mathbb{C}\) 的定义方程。

也就是说，我们要求 \(\frac{\partial \overline{W}}{\partial x_i}(x_1, \dots, x_5, p) = 0 \in \Gamma(L^{\boxtimes 4} \otimes (L^{\boxtimes -5} \otimes \omega_{\log}))\) 且 \(\frac{\partial \overline{W}}{\partial p}(x_1, \dots, x_5, p) = 0 \in \Gamma(L^{\boxtimes 5})\)。

下面的练习使这些条件明确化。

练习 3.2. 将 \(\overline{W}\) 视为 \(X_+ = \mathcal{O}_{\mathbb{P}^4}(-5)\) 上的函数，验证 \(\overline{W}\) 的临界集是零截面 \(\mathbb{P}^4 \subseteq X_+\) 内的五重三重体 \(Q\)。同样，将 \(\overline{W}\) 视为 \(X_- = [\mathbb{C}^5/\mathbb{Z}_5]\) 上的函数，验证 \(\overline{W}\) 的临界集是 \(\{0\}/\mathbb{Z}_5\)。

特别是，我们有 \(Z^+_{g,n,\beta} = \{ (C; q_1, \dots, q_n; f; p) | f : C \to Q \text{ 稳定}, p = 0 \} = \overline{\mathcal{M}}_{g,n}(Q, \beta)\)，这是 Gromov–Witten 理论的模空间，而 \(Z^-_{g,n,\beta} = \{ (C; q_1, \dots, q_n; L; x_1, \dots, x_5; \varphi) | x_1 = \cdots = x_5 = 0, \varphi : L^{\boxtimes -5} \cong \omega_{\log} \} = \overline{\mathcal{M}}^W_{g,n}\)，这是 FJRW 理论的模空间。

我们因此成功地以完全类似的方式构建了两个理论的模空间。事实上，这个框架可以通过 Kiem-Li [24] 的 _余截_ 构造来升级，以给出两个模空间上的虚拟基本周期的统一构造。基本思想，最初由 Chang-Li-Li [3, 4] 应用于此设置，是 \(\overline{X}_{g,n,\beta}\) 有一个来自 \(L^{\oplus r} \oplus (L^{d-3} \otimes \omega_{log})\) 的共轭学的自然形变理论——因此也有一个自然的虚拟基本周期——而余截构造旨在产生一个支持于更大空间内临界集上的虚拟基本周期。

这里需要注意一点：与状态空间对应不同，两个模空间以类似方式产生这一事实本身并不会立即给出虚拟周期或相关函数之间的等价。相反，上述论证此时应被视为仅仅是一个启发性框架，用于激励两个理论之间的关系。

尽管如此，在属零情况下，相关函数的对应确实成立，正如 Chiodo 和 Ruan 所证明的。

定理 3.3 (Chiodo-Ruan). $W$ 的属零 FJRW 理论可以编码在一个取值于 \(\mathcal{H}_W[[z^{-1}]]\) 的生成函数 \(F^{FJRW}(t)\) 中，$Q$ 的属零 Gromov-Witten 理论可以编码在一个取值于 \(H^*(Q)[[z^{-1}, z]]\) 的生成函数 \(J^{GQ}(q)\) 中。在选择一个特定的同构性 \(\mathcal{H}_W \cong H^*(Q)\) 后，这两个生成函数通过 \(q\) 和 \(t\) 的变量变换、识别 \(q = t^{-5}\) 以及 \(t=0\) 和 \(q=0\) 展开之间的解析延拓相关联。

我们将在最后一节回到讨论属零 LG/CY 对应证明中的一些想法。但在此之前，我们先解决另一个自然问题：如果 FJRW 对应于超曲面 \(Q\) 的 Gromov-Witten 理论，那么以这种方式对应于完全交集的 Gromov-Witten 理论的是什么理论？

## 4. 混合模型与 GLSM

令

$$
W_1, ..., W_r \in \mathbb{C}[x_1, ..., x_N]
$$

成为一组准齐次多项式，它们都具有相同的权重 \(w_1, ..., w_N\) 和相同的度 \(d\)，并定义一个非奇异完全交集

$$
Z = \{W_1 = \cdots = W_r = 0\} \subseteq \mathbb{P}(w_1, ..., w_N).
$$

上一节末尾提出的问题的答案由一种称为“混合模型”的理论提供，本节的定义占据了本节。就像在 FJRW 情况中一样，该理论由一个状态空间、一个模空间（配备虚拟基本周期）和一个相关函数概念组成。

### 4.1. 混合模型的状态空间。

与 \(Z\) 相关的 FJRW 类型状态空间可能是什么。为了理解与 \(Z\) 相关的适当的 FJRW 类型状态空间可能是什么，我们回到上一节的 GIT 变化视角。具体来说，引入 \(r\) 个辅助变量 \(p_1, ..., p_r\)，并令 \(\mathbb{C}^*\) 作用于 \(\mathbb{C}^N \times \mathbb{C}^r\)，使得

$$
\lambda(x_1, ..., x_N, p_1, ..., p_r) = (\lambda^{w_1}x_1, ..., \lambda^{w_N}x_N, \lambda^{-d_1}p_1, ..., \lambda^{-d_r}p_r).
$$

那么多项式

$$
\overline{W}(x_1, ..., x_N, p_1, ..., p_r) = p_1 W_1(\vec{z}) + \cdots + p_r W_r(\vec{z})
$$

定义了商空间 \((\mathbb{C}^N \times \mathbb{C}^r)/\mathbb{C}^*\) 上的一个函数。





再次，虽然这个原始商不是分离的，但它承认两个极大分离子商。

(4.1) $$X_+ = \{\vec{x} \neq 0\} = \bigoplus_{j=1}^r \mathcal{O}_{\mathbb{P}(w_1, \dots, w_N)}(-d)$$

以及

(4.2) $$X_- = \{\vec{x} \neq 0\} = \bigoplus_{i=1}^N \mathcal{O}_{\mathbb{P}(d, \dots, d)}(-w_i).$$

$X_+$ 相对于 $\overline{W}$ 的一个纤维 $\overline{W}^{+\infty}$ 的共体学是

$$H^{\vec{k}}_{\text{CR}}\left(\bigoplus_{i=1}^r \mathcal{O}_{\mathbb{P}(w_1, \dots, w_N)}(-d), \overline{W}^{+\infty}\right) \cong H^{\vec{k}}_{\text{CR}}(\mathbb{P}(w_1, \dots, w_N), \mathbb{P}(w_1, \dots, w_N) \setminus Z),$$

其中同构性可以从以下事实推导：$\overline{W}^{+\infty}$ 与 $\mathcal{O}_{\mathbb{P}(w_1, \dots, w_N)}(-d)^{\oplus r}$ 在 $\mathbb{P}(w_1, \dots, w_N) \setminus Z$ 上的点上的纤维相交于一个仿射空间（具有平凡共体学），而它根本不与 $\mathcal{O}_{\mathbb{P}(w_1, \dots, w_N)}(-d)^{\oplus r}$ 在 $Z$ 上的点上的纤维相交。然后应用 Thom 同构性表明

$$H^{\vec{k}}_{\text{CR}}(\mathbb{P}(w_1, \dots, w_N), \mathbb{P}(w_1, \dots, w_N) \setminus Z) \cong H_{\text{CR}}(Z).$$

牢记这一点，我们将杂交模型态空间定义为

$$\mathcal{H}_{\vec{W}} := H^{\vec{k}}_{\text{CR}}\left( \bigoplus_{i=1}^N \mathcal{O}_{\mathbb{P}(d, \dots, d)}(-w_i), \overline{W}^{+\infty} \right).$$

需要注意的是，根据轨道共体学的定义，这个空间可以分解为关于 $g \in \mathbb{Z}_d$ 的直和。类似于 FJRW 情况，如果 $g$ 的不动点集是 $\{x_1 = \cdots = x_N = 0\}$，我们称其为窄的，否则称为宽的。$\mathbb{Z}_d$ 的窄元素各自向杂交态空间贡献一个 $H^*(\mathbb{P}(d, \dots, d)) = H^*(\mathbb{P}^{r-1})$ 的副本。

## 4.2. 杂交模型的模空间。

我们再次重复类似的 GIT 变化论证。具体来说，设 $X_{g,n,\beta}$ 为参数化元组的（非紧、非分离、Artin）栈

$$(C; q_1, \dots, q_n; L; x_1, \dots, x_N; p_1, \dots, p_r),$$

其中 $(C; q_1, \dots, q_n)$ 是一个属-$g$、$n$ 标记的轨道稳定曲线，$L$ 是 $C$ 上的轨道线丛，且

$$(x_1, \dots, x_N, p_1, \dots, p_r) \in \Gamma\left( \bigoplus_{i=1}^N L^{\otimes w_i} \oplus \bigoplus_{j=1}^r (L^{\otimes -d} \otimes \omega_{\log}) \right).$$

在 $X_{g,n,\beta}$ 内，又有两个分离的 Deligne-Mumford 子栈：子栈 $X^-_{g,n,\beta}$，其中 $\vec{x}$ 处处非消失，以及子栈 $X^+_{g,n,\beta}$，其中 $\vec{p}$ 处处非消失。

当 $\vec{x}$ 处处非消失时，情况与前一节完全相同。具体来说，

$$X^+_{g,n,\beta} = \{ (C; q_1, \dots, q_n; f; p_1, \dots, p_r) | f : C \to \mathbb{P}(\vec{w}), p_j \in \Gamma(f^*\mathcal{O}(-d) \otimes \omega_{\log}) \},$$

其中 $\mathbb{P}(\vec{w}) := \mathbb{P}(w_1, \dots, w_N)$。另一方面，当 $\vec{p}$ 处处非消失时，虽然它在 FJRW 理论设置中导致了平凡化，但现在它对应于一个映射 $f : C \to \mathbb{P}^{r-1}$。因此，我们有

$$X^-_{g,n,\beta} = \{ (C; q_1, \dots, q_n; L; x_1, \dots, x_N; f) | x_i \in \Gamma(L^{\otimes w_i}), f : C \to \mathbb{P}^{r-1}, f^*\mathcal{O}(1) \cong L^{\otimes -d} \otimes \omega_{\log} \}.$$

### 注释 4.1.

也许值得在此停下来指出，$X^+_{g,n,\beta}$ 和 $X^-_{g,n,\beta}$ 分别几乎等于到 $X_+$ 和 $X_-$ 的稳定映射的模空间；唯一的区别是各种因子中出现了丛 $\omega_{\log}$。关于有无 $\omega_{\log}$ 的理论如何相互关系的更详细研究，我们请读者参考 [26] 或 [14]。

继续沿用 FJRW 情况中铺设的模板，我们观察到 $X^+_{g,n,\beta}$ 不是紧的，我们限制于 $Z^\pm_{g,n,\beta} \subseteq X^\pm_{g,n,\beta}$ 的子集，其中截面 $(x_1, ..., x_N, p_1, ..., p_r)$ 满足临界轨迹的定义方程

\(\text{Crit}(\overline{W}) \subseteq \mathbb{C}^N \times \mathbb{C}^r.\)

下面的练习使这一点更加明确。

### 练习 4.2.

将 $\overline{W}$ 视为 $X_+ = \oplus_{j=1}^r \mathcal{O}_{\mathbb{P}(w_1, \dots, w_N)}(-d)$ 上的函数，验证 $\overline{W}$ 的临界轨迹是零截面 $\mathbb{P}(\vec{w}) \subseteq X_+$ 中的完全交集 $Z$。同样，将 $\overline{W}$ 视为 $X_- = \oplus_{i=1}^N \mathcal{O}_{\mathbb{P}(d, \dots, d)}(-w_i)$ 上的函数，验证 $\overline{W}$ 的临界轨迹是零截面。

因此，我们有

\(Z_{g,n,\beta}^+ = \overline{\mathcal{M}}_{g,n}(Z, \beta),\)

而我们将杂交模型态空间定义为

\(Z_{g,n,\beta}^- = \{(C; q_1, ..., q_n; L; f) : f : C \to \mathbb{P}^{r-1}, f^*\mathcal{O}(1) \cong L^{\otimes -d} \otimes \omega_{\log}\}.\)

也许，在这一点上，“杂交”这个名称有点道理；上述模空间将 $\mathbb{P}^{r-1}$ 的 Gromov-Witten 理论与次数-$d$ 多项式的 FJRW 理论结合起来。

## 4.3. 杂交模型的相关函数。

与 FJRW 情况一样，因为模空间 $Z^\pm_{g,n,\beta}$ 是通过具有自然变形理论的更大模空间内的临界轨迹产生的，它们通过 Kiem-Li 的余截构造 [3, 4, 24] 继承了虚基本循环。下面的练习使该过程有些更加明确。

### 练习 4.3.

设

\((C; L; x_1, ..., x_N, p_1, ..., p_r) \in X_{0,\beta}^-.\)

利用 Serre 对偶性，证明存在一个映射

\(\alpha : \oplus_{i=1}^N H^1(L^{\otimes w_i}) \oplus \oplus_{j=1}^r H^1(L^{\otimes -d} \otimes \omega_{\log}) \to \mathbb{C}\)

\(\alpha(u_1, ..., u_N, v_1, ..., v_r) = \sum_{i=1}^N \frac{\partial \overline{W}}{\partial \overline{x}_i}(\overline{x}, \overline{p}) \cdot u_i + \sum_{j=1}^r \frac{\partial \overline{W}}{\partial \overline{p}_j}(\overline{x}, \overline{p}) \cdot v_j,\)

并且该映射不是满射当且仅当

\((C; L; x_1, ..., x_N, p_1, ..., p_r) \in Z_{0,\beta}^-.\)

（这些纤维wise映射用于在 $X_{0,\beta,\delta}$ 上定义余截，从中构造 $Z_{0,\beta}^-$ 上的虚循环，它们也是截面 $p_j$ 中需要 $\omega_{\log}$ 的原因。）

此外，这两个模空间都有评估映射

\(\text{ev}_i : Z_{g,n,\beta}^\pm \to X_\pm\)

对于每个 $i \in \{1, ..., n\}$。要看到这一点，我们需要以下基本事实（有关进一步解释，请参见例如 [30]）。

### 事实 4.4.

设 $\mathcal{C}$ 为 $\overline{\mathcal{M}}_{g,n}$ 上的普适曲线，并设 $\pi : \mathcal{C} \to \overline{\mathcal{M}}_{g,n}$ 为投影映射。如果 $\Delta_i \subseteq \mathcal{C}$ 表示对应于第 $i$ 个标记点的除子，那么 $\omega_{\log}|_{\Delta_i}$ 是平凡的。此外，类似的陈述对 $X_{g,n,\beta}$、$X_{g,n,\beta}^{\pm}$ 或 $Z_{g,n,\beta}^{\pm}$ 也成立。

牢记这一事实，考虑模空间 $X_{g,n,\beta}$，其普适曲线 $\pi : \mathcal{C} \to X_{g,n,\beta}$，其在 $\mathcal{C}$ 上的普适线丛 $\mathcal{L}$，及其普适截面

\(\sigma \in \Gamma \left( \bigoplus_{j=1}^N \mathcal{L}^{\otimes w_j} \oplus \bigoplus_{j=1}^r (\mathcal{L}^{\otimes -d} \otimes \omega_{\log}) \right).\)

那么，对于任何 $k \in \{1, ..., n\}$，我们有

\(\sigma|_{\Delta_k} \in \Gamma \left( \bigoplus_{i=1}^N \mathcal{L}^{\otimes w_i} \oplus \bigoplus_{j=1}^r \mathcal{L}^{\otimes -d} \right).\)

### 练习 4.5.

使用事实 4.4 和上述讨论，解释如何构建评估映射

\(\text{ev}_i : X_{g,n,\beta}^{\pm} \to X_{\pm},\)

并且因此，通过限制，\(\text{ev} : Z_{g,n,\beta}^{\pm} \to X_{\pm}.\)

此时，基本思想是通过在评估映射下拉回 $H_{CR}^*(X_-)$ 的元素并在 $Z_{g,n,\beta}^-$ 上的虚基本循环上积分来定义杂交模型中的相关函数。然而，有一个重要的微妙之处：我们将杂交模型态空间定义为 $H_{CR}^*(X_-, \overline{W}^{\infty})$ 而不是 $H_{CR}^*(X_-)$。那么，似乎我们相关函数的插入项来自错误的向量空间。

解决这个问题的办法是将杂交态空间分解为宽和窄分量：

\(H_{CR}^*(X_-, \overline{W}^{\infty}) = \bigoplus_{g \in \text{broad}} H^*((X_-)_g, \overline{W}^{\infty}) \oplus \bigoplus_{g \in \text{narrow}} H^*(\mathbb{P}^{r-1}).\)

特别是，杂交态空间的窄部分可以被视为以下空间的子空间：

(4.3) \(\bigoplus_{g \in \mathbb{Z}_d} H^*(\mathbb{P}^{r-1}) = H_{CR}^*(\mathbb{P}(d, \dots, d)) = H_{CR}^*(X_-).\)

我们可以按如下方式定义带有窄插入项的相关函数。

### 定义 4.6.

设 $\alpha_1, ..., \alpha_n \in \mathcal{H}_W$ 为窄的，并通过 (4.3) 将每个视为 $H_{CR}^*(X_-)$ 的一个元素。那么相关的 *杂交模型相关函数* 是

\(\langle \alpha_1 \cdots \alpha_n \rangle^{hyb}_{\beta, g, n} = \int_{[Z_{g,n,\beta}^-]^{vir}} \text{ev}_1^*(\alpha_1) \cdots \text{ev}_n^*(\alpha_n).\)

### 练习 4.7.

使自己相信，在 $r=1$ 的情况下，这恢复了窄 FJRW 相关函数的定义。

### 注释 4.8.

同样的构造可以应用于 $Z_{g,n,\beta}^+ = \overline{\mathcal{M}}_{g,n}(Z, \beta)$。在这里，态空间是 $H_{CR}^*(Z)$，而插入项取自 $H_{CR}^*(X_+) \cong H^*(\mathbb{P}(w))$；因此，就像杂交相关函数仅为窄插入项定义一样，这些相关函数仅为环境插入项定义——即通过包含 $Z \to \mathbb{P}(w)$ 拉回的那些。然而，如果通过余截构造定义 $Z_{g,n,\beta}^+$ 的虚循环，那么得到的相关函数恢复 $Z$ 的通常环境 Gromov-Witten 不变量并不明显。Chang 和 Li 证明，在 $Z$ 是五重三重体的情况下，这两个版本的相关函数确实一致，相差一个符号 [3]；另请参见 Kim 和 Oh 的工作 [25]。





在发展了混合模型相关算子的定义之后，我们现在准备在限制性假设下，将 LG/CY 对偶推广到完全交集的设置中。

定理 4.9 ([11])。假设 Z 是卡拉比-雅乌三重，且 w1 = ... = wN = 1。属零混合理论可以由取值于 H_W[[z^-1, z]] 的生成函数 J^hyb(t) 编码，而 Z 的属零格罗莫夫-威特理论可以由取值于 H^G(Q)[[z^-1, z]] 的生成函数 J^GW(q) 编码。在选择特定同构 H_W ≅ H^G(Q) 之后，这两个生成函数通过 q 和 t 的变量变换、q 与 t 的识别，以及 t = 0 和 q = 0 展开之间的解析延拓相关联。

事实上，属零 LG/CY 对偶的一个版本已在更广泛的一般性中得到证明，适用于（几乎）任意加权射影空间中的卡拉比-雅乌 Z，只要对所有 i 都有 w_i/d；这由 Ross 和作者在 [14, 15] 中完成，基于 Lee-Priddis-Shoemaker [26] 在超曲面情况下的工作。然而，在该一般性下对对偶进行仔细陈述需要比我们在此处开发的更多技术机制。

## 4.4. 通用测距线性西格玛模型。

我们为 FJRW 理论和混合模型讲述的故事可以大大推广；它是测距线性西格玛模型（GLSM）的一个实例，该模型由 Fan, Jarvis 和 Ruan [18] 在数学上发展。在完全一般性下，GLSM 是一种依赖于三个输入数据的理论：

- (1) 一个 GIT 商 $X = [V // G]$，其中 $V$ 是复向量空间且 $G \subset GL(V)$；
- (2) 一个多项式函数 $W : X \to C$，称为“超势”；
- (3) $\mathbb{C}^*$ 在 $V$ 上的作用，称为“R电荷”。

在此，粗略的想法是构造一个模空间，参数化从曲线到 W 的临界点集的“兰多-金兹堡映射”；这些映射看起来几乎与到 W 的临界点集的普通映射相同，但受 R 电荷支配，会有额外的 $\omega_{log}$ 出现。

为了使得到的模空间紧致，有时有必要将映射概念削弱为“准映射”，这一想法最初由 Ciocan-Fontanine 和 Kim [9, 10] 引入。准映射在属零 LG/CY 对偶的证明中也起关键作用，因此我们将在本笔记的最后一节进一步讨论它们。

## 5. 壁跨与 LG/CY 对偶的证明

在本最后一节中，我们转向属零 LG/CY 对偶的证明。到目前为止，已发展出多种证明策略，包括 Chiodo 和 Ruan 的拉格朗日锥方法 [6]（基于 [16] 的想法）以及 Lee-Priddis-Shoemaker 通过奇异变换猜想的方法 [14, 26]（该方法借用了 [17]）。在以下内容中，我们描述了一种通过准映射和壁跨的证明，该证明最初由 Ross 和 Ruan [28] 应用于 LG/CY 对偶；这种方法的一个优点是它指向了高属的一种策略。

### 5.1. 准映射。

与上一节一样，设 W1, ..., Wr ∈ C[x1, ..., xN] 为具有相同权重 w1, ..., wN 和相同次数 d 的准齐次多项式，定义非奇异完全交集 Z ⊂ P(w1, ..., wN)。回顾，格罗莫夫-威特理论和混合模型的模空间都被构造为更大的（Artin）栈 X_{g,n} 的子栈，参数化元组

(C; q1, ... qn; L; x1, ... xN; p1, ... pr)
with
\((x_1, ..., x_n, p_1, ..., p_r) \in \Gamma \left( \bigotimes_{i=1}^N L^{\otimes w_i} \oplus \bigotimes_{j=1}^r L^{\otimes -d} \otimes \omega_{log} \right)\)

首先强制要求 \(\vec{x}\) 或 \(\vec{p}\) 其中之一无处不为零。现在，假设我们削弱这一要求，允许 \(\vec{x}\)（在格罗莫夫-威特一侧）或 \(\vec{p}\)（在混合模型一侧）具有有界阶的零点。具体地，在格罗莫夫-威特一侧，我们考虑以下定义（归功于 Ciocan-Fontanine 和 Kim [9, 10]）。

定义 5.1。固定一个正有理数 \(\epsilon\)，并定义 \(X_{g,n,\beta}^{+, \epsilon} \subseteq X_{g,n,\beta}\) 为以下集合：

- (1) 对至多有限个点 \(q \in C\) 有 \(\vec{x}(q) = 0\)，所有这些点都是光滑且未标记的，并且对于每个这样的 \(q\)，

```
\(\text{ord}_q(\vec{x}) \le 1/\epsilon,\)
```

其中 \(\text{ord}_q(\vec{x})\) 表示 \(\vec{x}\) 的消失阶；

- (2) 丛 \(L^{\otimes d} \otimes \omega_{\log}\) 是丰富的。

\(X_{g,n,\beta}^{+, \epsilon}\) 的元素称为到 \(X_+\) 的 \(\epsilon\)-*稳定准映射*，其中 \(X_+\) 由 (4.1) 定义。

定义 5.1 中的第二个条件等价于要求：在任何仅具有一个特殊点的属零分量 \(C' \subseteq C\) 上 \(\text{deg}(L|_{C'}) > 1/\epsilon\)（此类分量称为“理性尾”），以及在任何仅具有两个特殊点的属零分量 \(C' \subseteq C\) 上 \(\text{deg}(L|_{C'}) > 0\)（称为“理性桥”）。此条件背后的直觉如下。在对 \(\vec{x}\) 的消失阶施加界限后，模空间的紧致性迫使我们要指定当无处不为零的 \(\vec{x}\) 趋近于阶 \(\beta > 1/\epsilon\) 的零点时会发生什么。正如在稳定映射设置中一样，此处的极限是一条带有新理性分量的曲线，其中 \(L\) 具有次数 \(\beta\)。定义 5.1 中的第二个条件与允许恰好有此类理性分量相关；允许更多会导致极限的非唯一性，从而阻止模空间被分离。

在构造了模空间 \(X_{g,n,\beta}^{+, \epsilon}\) 之后，我们模仿上一节并进一步限制到集合

```
\(Z_{g,n,\beta}^{+, \epsilon} \subseteq X_{g,n,\beta}^{+, \epsilon}\)
```

其中 \((\vec{x}, \vec{p})\) 满足 \(\text{Crit}(W) = Z \subseteq X\) 的定义方程——即，

```
\(W_j(\vec{x}) \equiv 0 \in \Gamma(L^{\otimes d})\) 对所有 \(j \in \{1, \dots, r\}\) 成立
```

以及

```
\(\vec{p} \equiv 0.\)
```

这恢复了 Ciocan-Fontanine 和 Kim 到 \(Z\) 的 \(\epsilon\)-稳定准映射的模空间。

当 \(\epsilon > 2\) 时，定义 5.1 的条件 (1) 意味着 \(\vec{x}\) 无处不为零，从而给出一个真实的映射 \(f : C \to \mathbb{P}(w_1, \dots, w_r)\)，而条件 (2) 意味着 \(L\) 在所有具有少于三个特殊点的理性分量上具有正次数，因此 \(f\) 是稳定的。因此，对于这样的 \(\epsilon\)，到 \(Z\) 的 \(\epsilon\)-稳定准映射的模空间（我们将其记为 \(Z_{g,n,\beta}^{+, \epsilon}\)）只不过是通常的稳定映射模空间。

另一方面，取 \(\epsilon \to 0\)（即要求定义 5.1 的条件 (1) 和 (2) 对所有 \(\epsilon > 0\) 成立）对应于允许 \(\vec{x}\) 的任意孤立零点并禁止所有理性尾。得到的模空间（我们将其记为 \(Z_{g,n,\beta}^{+, 0}\)）是 Marian, Oprea 和 Pandharipande [27] 研究的稳定商模空间。

所有这些在混合模型一侧都可以类似地进行。具体地，在 \(X_{g,n,\beta}\) 内部，我们将 \(\vec{p}\) 无处不为零的要求替换为其零点阶的界限。

定义 5.2。固定一个正有理数 \(\epsilon\)，并定义 \(X_{g,n,\beta}^{-, \epsilon} \subseteq X_{g,n,\beta}\) 为以下集合：

- (1) $\vec{p}(q) = 0$ 对至多有限个点 $q \in C$ 成立，所有这些点都是光滑且未标记的，并且对于每个这样的 $q$，$\text{ord}_q(\vec{p}) \le 1/\epsilon$，

其中 \(\text{ord}_q(\vec{p})\) 表示 \(\vec{p}\) 的消失阶；

- (2) 丛 $(L^{\oplus d} \oplus \omega_{\mathbb{C}})^{\otimes g} \otimes \omega_{\text{log}}$ 是丰富的。

然后，在 $X_{n,\delta,\beta}^{s,s}$ 内部，我们进一步限制到集合 $Z_{g,n,\delta,\beta}^{s,s}$，其中 $\vec{p}$ 满足 $\text{Crit}(W) = \vec{p}(d,\dots,d) \subseteq X_-$ 的定义方程，其中 $X_-$ 由 (4.2) 定义。换句话说，$Z_{g,n,\delta,\beta}^{s,s}$ 是 $X_-^{s,s}$ 中 $\vec{x} \equiv 0$ 的集合。如上所述，在 $Z_{g,n,\delta,\beta}^{s,s}$ 的定义中取 $\epsilon \gg 0$ 恢复了混合模型模空间 $Z_{g,n,\beta}^s$。

### 5.2. 属零 LG/CY 的证明

我们对准映射感兴趣的最重要原因之一是它们与镜像对称的密切联系，这最终导向 LG/CY 对偶。

属零镜像对称（一种表现形式）背后的想法是，通过将完全交集 $Z$ 的生成函数与一个显式幂级数相关联，来计算 $Z$ 的属零格罗莫夫-威特不变量。特别是，Giavard 在 [20] 中表明，$Z$ 的属零格罗莫夫-威特不变量的生成函数 $J^{\text{GW}}(q)$（在定理 4.9 中提到）通过变量变换与“$I$-函数”相关联
$$I^{\text{GW}}(q) = z \sum_{\vec{\beta} \ge 0} q^{\vec{\beta}} \frac{\prod_{b=1}^{d_3} (dH + bz)^r}{\prod_{i=1}^{n_1} (H + bz)^{N+1}},$$

这是一个在 $q$ 中的幂级数，系数在 $H^*(Z)[z^{-1}, z]$ 中，其中 $H \in H^*(Z)$ 表示超平面类。这是一个强大的结果，允许显式计算 $Z$ 的属零格罗莫夫-威特不变量。

$I$-函数在文献中最初出现是在周期积分和 Picard-Fuchs 方程的术语中，但 Ciocan-Fontanine 和 Kim 对其作用给出了另一种解释。具体地，他们表明可以为任何 $\epsilon \in \mathbb{Q}^+$ 定义属零稳定准映射不变量的生成函数 $J^{\text{GW}, \epsilon}(q)$，且当 $\epsilon \gg 0$ 时 $J^{\text{GW}, \epsilon}(q)$ 与 $J^{\text{GW}}(q)$ 重合，而 $J^{\text{GW}, \epsilon}(q)$ 正是 $I$-函数。此外，从准映射的定义可以明显看出，不变量仅在 $1/\epsilon$ 跨过整数值时发生变化，因此 $J^{\text{GW}, \epsilon}(q)$ 仅在 $\epsilon$ 跨过离散的“壁”集合中的一个值时发生变化。从这个角度看，属零镜像对称变成了一个“壁跨”公式的结果，该公式展示了当 $\epsilon$ 跨过壁时 $J^{\text{GW}, \epsilon}(q)$ 如何变化；镜像对称的这一重新证明由 Ciocan-Fontanine 和 Kim 在 [9] 中完成。

在混合模型一侧可以讲述完全相同的故事，使用壁跨来关联混合 $J$-函数 $J^{\text{hyb}}(t) = J^{\text{hyb}, \epsilon}(t)$ 与函数 $J^{\text{hyb}, 0}(t)$，后者是“混合 $I$-函数” $I^{\text{hyb}}(t)$，并可以显式计算为超几何级数；这由 Ross-Ruan 和 FJRW 理论以及 Ross 和作者针对混合模型 [15, 28] 完成。

从此，人们通过将两个 $I$-函数相互关联来证明 LG/CY 对偶。更具体地，如果将 $I^{\text{GW}}(q)$ 展开为形式
$$I^{\text{GW}}(q) = I_0(q) \cdot 1 + I_1(q) \cdot H + I_2(q) \cdot H^2 + \cdots + I_{N-1-r}(q) H^{N-1-r},$$

则系数 $I_i(q)$ 构成关于 $q$ 的微分方程（称为 Picard-Fuchs 方程）的解基。同样，混合 $I$-函数组装了关于 $t$ 的微分方程的解基，并且在 $q$ 和 $t$ 之间的特定识别之后，这两个微分方程重合。（例如，在五重三重的情况下，识别为 $q = t^{N+1}$。）因此，通过将 $q$-坐标片中的解析延拓到 $t$-坐标片中的解，然后应用状态空间的线性同构以从一个解基切换到另一个解基，人们表明 $I^{\text{GW}}(q)$ 和 $I^{\text{hyb}}(t)$ 通过解析延拓和一个状态空间



## 5.3. 迈向高类 LG/CY 对应关系

同构。这，结合两边的壁跃变量变换，证明了零类 LG/CY 对应关系。

前一小节概述的零类 LG/CY 对应关系证明暗示了全类证明的路径：首先，证明全类壁跃定理，展示 Gromov-Witten 或混合不变量的生成函数如何依赖于 $\epsilon$；其次，将 $\epsilon \to 0$ 的 Gromov-Witten 生成函数与 $\epsilon \to 0$ 的混合生成函数联系起来。

该计划的第一步已经由 Ciocan-Fontanine 和 Kim 在 Gromov-Witten 方面 [8] 以及由 Janda, Ruan 和作者在混合方面 [12] 成功完成。

定理 5.3. 令 $\square \subset \{GW, hyb\}$。对于任何由同次度超曲面组成的完全交叉 $Z \subseteq \mathbb{P}(w_1, \dots, w_N)$，我们有

```
[Z_{\vec{\beta}, n, k, 0}^{\square, \square}]^{vir} = \sum_{\beta_0 + \beta_1 + \dots + \beta_N = \beta} b_{\vec{\beta}} \left( \prod_{i=1}^k e w_{i+}^* (\mu_{j_i}^{(-)} \cap (-\psi_{n_i+1})) \right) \cap [Z_{\vec{\beta}, n+k, \beta_0}^{\square, \square}]^{vir} \right).
```

这里，$b_{\vec{\beta}} : Z_{\vec{\beta}, n+k, \beta_0}^{\square, \square} \to Z_{\vec{\beta}, n, k, 0}^{\square, \square}$ 是一种比较映射，将标记点转换为 $\vec{x}$ 或 $\vec{p}$ 的零点，而 $\mu_{j_i}^{(-)}$ 是 Gromov-Witten 或混合 I-函数的某个系数。

还应注意，[12] 的证明给出了 Gromov-Witten 方面壁跃的替代证明 [13]，而在混合方面，Y. Zhou [29] 在 $r=1$ 的情况下独立给出了定理 5.3 的另一个证明。

定理 5.3 代表了迈向高类 LG/CY 对应关系的重大进展，但该计划的整个步骤——将两边的 $\epsilon \to 0$ 理论联系起来——仍然几乎完全神秘。它已在零类（如前一小节所述）和类一 [21, 22] 中得到确立；后者是本研讨会另一门微型课程的主题。

## 参考文献

- [1] Dan Abramovich 和 Angelo Vistoli. 稳态映射空间的紧化. J. Amer. Math. Soc. 15 (2002), no. 1, 27–75. DOI 10.1090/S0894-0347-01-00380-0. MR1862797
- [2] Alejandro Adem, Johann Leida, 和 Yongbin Ruan. 轨形与弦拓扑. Cambridge Tracts in Mathematics, vol. 171. Cambridge University Press, Cambridge, 2007. MR2359514
- [3] Kalle Karu 和 Chang Li. 带场稳态映射的 Gromov-Witten 不变量. Int. Math. Res. Not. IMRN 18 (2012), 4163–4217. DOI 10.1093/imrn/rnr186. MR2975379
- [4] Huai-Liang Chang, Jun Li, 和 Wei-Ping Li. 通过余截局部化得到 Witten 的顶 Chern 类. Invent. Math. 200 (2015), no. 3, 1015–1063. DOI 10.1007/s00222-014-0549-5. MR3341443
- [5] Weimin Chen 和 Yongbin Ruan. 轨形的新共体理论. Comm. Math. Phys. 248 (2004), no. 1, 1–31. DOI 10.1007/s00220-004-1089-4. MR2104605
- [6] Alessandro Chiodo 和 Yongbin Ruan. 通过辛变换的五重三重体 Landau-Ginzburg/Calabi-Yau 对应关系. Invent. Math. 182 (2010), no. 1, 117–165. DOI 10.1007/s00222-010-0261-6. MR2762782
- [7] Alessandro Chiodo 和 Yongbin Ruan. LG/CY 对应关系：态空间同构. Adv. Math. 227 (2011), no. 6, 2157–2188. DOI 10.1016/j.aim.2011.04.011. MR2807086
- [8] Junot Ciocan-Fontanine 和 Bumsig Kim. 准映射跃迁与镜像对称. Publ. Math. Inst. Hautes Études Sci. 131 (2020), 201–260. DOI 10.1007/s10240-020-00114-0. MR4106795
- [9] Junot Ciocan-Fontanine 和 Bumsig Kim. 零类准映射理论中的跃迁与镜像映射. Algebr. Geom. 1 (2014), no. 4, 400–448. DOI 10.14231/AG-2014-019. MR3272909
- [10] Ioana Ciocan-Fontanine, Bumsig Kim, 和 Daewon Ma. 稳态准映射到 GIT 商. J. Geom. Phys. **75** (2014), 17-47. DOI 10.1016/j.geomphys.2013.08.010. MR3126932
- [11] Emily Clader. 完全交叉 \(X_{3,2}\) 和 \(X_{2,2,2,2}\) 的 Landau-Ginzburg/Calabi-Yau 对应关系. Adv. Math. **307** (2017), 1-52. DOI 10.1016/j.aim.2016.11.010. MR3590512
- [12] Emily Clader, Felix Janda, 和 Yongbin Ruan. 测线性西格玛模型中的高类准映射跃迁. arXiv:1706.05038, 2017.
- [13] Emily Clader, Felix Janda, 和 Yongbin Ruan. 通过局部化的高类准映射跃迁. arXiv:1702.03427, 2017.
- [14] Emily Clader 和 Dustin Ross. 完全交叉的西格玛模型与相变. Int. Math. Res. Not. IMRN **15** (2018), 4799-4851. DOI 10.1093/imrn/rnx029. MR3842378
- [15] Emily Clader 和 Dustin Ross. 零类混合理论中的跃迁. arXiv:1806.08442, 2018.
- [16] Tom Coates, Alessio Corti, Hiroshi Iritani, 和 Hsian-Hua Tseng. 零类扭曲 Gromov-Witten 不变量的计算. Duke Math. J. **147** (2009), no. 3, 377-438. DOI 10.1215/00127094-2009-105. MR2510741
- [17] Tom Coates, Hiroshi Iritani, 和 Yunfeng Jiang. 托里克完全交叉的蠕变变换猜想. Adv. Math. **329** (2018), 1002-1087. DOI 10.1016/j.aim.2017.11.017. MR3783433
- [18] Yongbin Ruan. 非阿贝尔测线性西格玛模型. Chin. Ann. Math. Ser. B **38** (2017), no. 4, 963-984. DOI 10.1007/s11401-017-1106-5. MR3673177
- [19] Huijun Fan, Tyler Jarvis, 和 Yongbin Ruan. Witten 方程、镜像对称与量子奇异性理论. Ann. of Math. (2) **178** (2013), no. 1, 1-106. DOI 10.4007/annals.2013.178.1.1. MR3053478
- [20] Alexander Givental. 托里克完全交叉的镜像定理. 拓扑场论、原始形式及相关主题 (京都, 1996), Progr. Math., vol. 160, Birkhäuser Boston, Boston, MA, 1998, pp. 141-175. MR1653024
- [21] Si Li. Landau-Ginzburg 模型之间的镜像定理. Nuclear Phys. B **898** (2015), 707-741. DOI 10.1016/j.nuclphysb.2015.04.002. MR3377499
- [22] Shlomo Guo 和 Dustin Ross. 五重三重体的类一全局镜像定理. Compos. Math. **156** (2019), no. 5, 995-1024. DOI 10.1112/S0010437X19007721. MR3946282
- [23] Dorin I. Danci. 五重堆栈的高类 Heegner-除算子正则化镜像对称. 博士论文, L.C.C., Ann Arbor, MI, 2009. 博士论文 (Ph.D.)-密歇根大学. MR2713030
- [24] Young-Hoon Kiem 和 Jun Li. 通过余截局部化虚拟循环. J. Amer. Math. Soc. **26** (2013), no. 4, 1025-1050. DOI 10.1090/S0894-0347-2013-00768-7. MR3073883
- [25] Bumsig Kim 和 Jeongseok Oh. 2-周期复形的局部化 Chern 特征. arXiv:1804.03774, 2018.
- [26] Yuan-Pin Lee, Nathan Priddis, 和 Mark Shoemaker. 通过蠕变变换猜想证明 Landau-Ginzburg/Calabi-Yau 对应关系 (英文，附英文和法文摘要). Ann. Sci. Éc. Norm. Supér. (4) **49** (2016), no. 6, 1403-1441. DOI 10.24033/asens.2312. MR3592936
- [27] 准映射的退化与 Ruan 的共体. 稳态商的模空间. Geom. Topol. **15** (2011), no. 3, 1651-1706. DOI 10.2140/gt.2011.15.1651. MR2851074
- [28] Dustin Ross 和 Yongbin Ruan. 零类 Landau-Ginzburg 理论中的跃迁. J. Reine Angew. Math. **733** (2017), 183-201. DOI 10.1515/crelle-2015-0005. MR3731328
- [29] Yang Zhou. Landau-Ginzburg 理论中的高类跃迁. Adv. Math. **361** (2020), 106914. DOI 10.1016/j.aim.2019.106914. MR4041201
- [30] Dmitri Zvonkine. 曲线模空间及其交集理论导论. Teichmüller 理论手册. 第三卷, IRMA Lect. Math. Theor. Phys., vol. 17, Eur. Math. Soc., Zürich, 2012, pp. 667-716. DOI 10.4171/107-1/12. MR3295273

# 局部化与镜像对称

Dustin Ross

摘要：这些笔记源于 2018 年 5 月 Snowbird 枚举几何跨越墙壁研讨会上为研究生开设的五小时讲座系列。在简要介绍等变共体和局部化之后，我们给出了五重三重体零类镜像定理的证明，首先在 Fan-Jarvis-Ruan-Witten 理论中，然后在 Gromov-Witten 理论中。除了在阐释方面外，我们不声称具有独创性，在阐释方面，特别强调剥离标准技术机制，并将关键镜像定理引用为初等局部化递归的闭式公式体现。

## 0. 引言

五重三重体 \(Q \subset \mathbb{P}^4\) 的镜像定理最初由 Candelas, de la Ossa, Green, 和 Parkes [4] 在物理文献中猜想，揭示了 \(Q\) 中有理曲线枚举几何中深刻而惊人结构。自 Givental [11] 最初证明以来的二十年里，镜像定理经历了无数次重新诠释和推广。我们在此提出的证明是对 [8] 和 [15] 中更一般发展的思想的改编，这些思想自然地推广到证明托里克 Deligne-Mumford 堆栈中完全交叉的零类镜像定理。在证明 \(Q\) 的 Gromov-Witten 理论镜像定理的过程中，我们还绕道证明了 \(Q\) 的 Fan-Jarvis-Ruan-Witten 理论镜像定理，该结果最初由 Chiodo 和 Ruan [7] 证明。这两个镜像定理的结合导致了 Witten 零类 "Landau-Ginzburg/Calabi-Yau 对应关系" 的证明，我们不作明确讨论，但它潜伏在背景中 [7]。

托里克局部化是证明零类镜像定理所使用的主要工具。确实，直接应用 Atiyah 和 Bott [2] 的局部化定理会导致一个显式算法，用于计算 \(Q\) 的任何零类 Gromov-Witten 不变量。然而，与这类局部化计算通常的情况一样，算法的组合复杂度以无法管理的速度增长，并且很快就显而易见，任何希望锁定 Gromov-Witten 不变量闭式公式的期望都必须源于局部化贡献的递归结构。因此，证明的主要内容是对局部化递归的巧妙封装。Givental 是第一个成功地将局部化关系封装起来以在 Gromov-Witten 理论中证明镜像定理的人 [11]。自他最初证明以来的二十年里，Givental 的思想已经成熟，而



这些笔记中的证明可能不立即与他的原始论文相似；然而，证明中的所有主要思想都源于吉文塔尔的原始工作。

虽然镜像定理本身是优美且重要的结果，但这些讲座的意图不仅仅是为了历史启示而呈现这两个结果的证明。相反，我们的目标是帮助学生熟悉在两个不同但相关的环境中操纵定位关系的方法。定位是格罗莫夫-威特理论工具箱中仅有的几种计算方法之一，且当前理解高类格罗莫夫-威特和范-贾维斯-鲁安-威特理论的几乎所有方法都利用了在某些辅助模空间上巧妙应用定位。正因如此，我们将属零镜像定理视为一个有用的环境，学生可以通过它今天开始磨练定位技能，以便明天在更具创造性的环境中应用它们，推动该领域的边界。

### 0.1. 目标读者。

这些讲座面向已修读几门代数几何课程的高年级研究生。稍微接触过稳定曲线和稳定映射的模空间当然会很有用；我们建议参考[13, Chapters 22 - 25]以获取关于$\overline{\mathcal{M}}_{g,n}$和$\overline{\mathcal{M}}_{g,n}(X, d)$所需的背景知识。对轨道曲线及其上的线丛有工作性了解也会很有用；一个好的起点是[1]的第1章。

### 0.2. 免责声明。

为了简洁起见，我们选择做出许多省略，并且没有试图使其成为镜像对称的全面叙述。已经存在两部这样的著作，我们强烈推荐它们：[9]和[13]。我们希望这些笔记能作为一个更紧凑的参考，仅强调对证明至关重要的故事方面。

## 1. 等变共体论与定位

在本讲中，我们通过几个具有启发性的例子来介绍等变共体论，这些例子在后续讲座中将至关重要。我们以对镜像定理最适用的形式陈述阿蒂亚和博特的定位定理，并给出定位定理的几个简单应用。

### 1.1. 等变共体论。

在本节中，设$X$为光滑射影品种，设$T = ((t_1, \dots, t_n)) = (\mathbb{C}^*)^n$为在$X$上作用的代数托鲁斯。就像共体环$H^*(X) = H^*(X, \mathbb{Q})$捕捉了$X$的一些交集理论几何一样，_等变共体环_，记作$H_T^*(X)$，捕捉了$X$的一些$T$-等变交集理论几何。正式定义并不立即启人深思，因此我们选择省略它们；基本上，这些讲座证明所需的所有性质都可以从以下例子中窥见。如需更详尽的处理，读者可参阅[2]。

第一个例子涉及几何（因此作用）平凡的情况。

### 示例1.1.1. 设$X = \text{pt}$为一个点。那么$H_T^*(\text{pt})$是一个分级多项式环

$H_T^*(\text{pt}) = \mathbb{Q}[\alpha_1, \dots, \alpha_n]$，

其中\(\deg_T(\alpha_i) = 2\)。解释类\(\alpha_i\)的一种方式是将其视为等变向量丛的切恩类。正式定义的一个标准推论是

\(\alpha_i = c_1(\mathcal{O}_{\alpha_i}).\)

其中$\mathcal{O}_{\alpha_i}$是在$X = \text{pt}$上的几何平凡但纤维上$T$-作用由$v \mapsto t^{-1}v$给出的等变线丛。事实上，点上的任何$T$-等变向量丛（即任何$T$-表示）都唯一地分解为线丛$\mathcal{O}_{\alpha_i}$的张量积的直和，其切恩类可以由切恩类关于张量积和直和的通常性质来确定。

第二个重要例子涉及几何非平凡但作用平凡的情况。

### 示例1.1.2. 设\(T\)在\(X\)上平凡作用。那么

\(H_T^*(X) = H^*(X) \otimes \mathbb{Q}[[\alpha_1, \dots, \alpha_n]].\)

如果\(V\)是在$X$上的（等变平凡的）秩-$r$向量丛，那么$V$的欧勒类是顶切恩类：

\(e(V) := c_r(V) \in H_T^{2r}(X) \subset H_T^{2r}(X).\)

在$V$上施加$T$-作用，例如$v \mapsto t^{-\alpha} v := t_1^{-\alpha_1 v} \cdots t_n^{-\alpha_n v}$，等同于与一个等变线丛张量。$V \otimes \mathcal{O}_\alpha$，其中$\alpha = a_1 \alpha_1 + \cdots + a_n \alpha_n$。在这种情况下，

\(e(V \otimes \mathcal{O}_\alpha) = c_r(V) + c_{r-1}(V)\alpha + \cdots + c_1(V)\alpha^{r-1} + \alpha^r \in H_T^{2r}(X).\)

特别是，只要我们正式逆转类$\alpha$，欧勒类在等变共体论中就是可逆的：

\(e^{-1}(V \otimes \mathcal{O}_\alpha) = \frac{1}{\alpha^r} \sum_{0 \le k \le \dim(X)} \left( \frac{c_1(V)}{\alpha} - \dots - \frac{c_{r-1}(V)}{\alpha^{r-1}} - \frac{c_r(V)}{\alpha^r} \right)^k .\)

更一般地，如果$T$在$X$上平凡作用且$V$是一个等变向量丛，使得

\(X = \text{Tot}(V)^T,\)

那么$e(V)$在$H_T^*(X)$中是可逆的，在正式逆转一些等变参数之后。

最后一个例子涉及射影空间上的标准托鲁斯作用，其中几何和作用都是非平凡的。

### 示例1.1.3. 设$T = (\mathbb{C}^*)^{n+1}$通过

\([x_0, \dots, x_n] \mapsto [t_0 x_0, \dots, t_n x_n].\)

作用于$\mathbb{P}^n$。那么

\(H_T^*(\mathbb{P}^n) = \frac{\mathbb{Q}[H, \alpha_0, \dots, \alpha_n]}{(H - \alpha_0) \cdots (H - \alpha_n)}. \quad (1)\)

在通常共体论中，我们将$H$解释为第一切恩类，$H = c_1(\mathcal{O}_{\mathbb{P}^n}(1))$，这里基本也是如此。回顾$\mathcal{O}_{\mathbb{P}^n}(1)$的总空间可以全局定义为

\(\text{Tot}(\mathcal{O}_{\mathbb{P}^n}(1)) = \frac{(\mathbb{C}^{n+1} \setminus \{0\}) \times \mathbb{C}}{\mathbb{C}^*}, \quad (2)\)

![](img/7f7c40051ee673381f85912431adc094_56_0.png)

图1. $\mathbb{P}^2$的$T = (\mathbb{C}^*)^3$-等变结构。

其中$\mathbb{C}^*$对分子中的$n+2$个坐标进行对角作用；前$n+1$个坐标$(x_0, \dots, x_n)$对应于$\mathbb{P}^n$上的齐次坐标，最后一个坐标$v$对应于纤维坐标。商(2)可以以规范方式变为等变：

$[x_0, \dots, x_n, v] \mapsto [t_0 x_0, \dots, t_n x_n, v],$

并且在$\mathbb{P}^n$的$T$-等变几何中，我们将始终将$\mathcal{O}_{\mathbb{P}^n}(1)$视为带有此$T$-作用的(2)，并定义

$H := c_1(\mathcal{O}_{\mathbb{P}^n}(1)) \in H_T^*(\mathbb{P}^n).$

将$\mathcal{O}_{\mathbb{P}^n}(1)$与$\mathcal{O}_{\alpha_n}$张量，等同于让$T$通过$v \mapsto t^{-1} \alpha_n v$对(2)的最后一个坐标作用。从描述(2)中，我们看到$v = x_r$下降为$\mathcal{O}_{\mathbb{P}^n}(1) \otimes \mathcal{O}_{-\alpha_q}$的一个$T$-等变截面。事实上，$\mathcal{O}_{\mathbb{P}^n}(1) \otimes \mathcal{O}_{-\alpha_q}$的$T$-等变截面集是$v = x_r$的标量倍数。由于顶切恩类通常被解释为一般截面消失的（庞加莱对偶），我们应将$H - \alpha_i$解释为$x_i$的消失：

$H - \alpha_i = [\{x_i = 0\}].$

进一步地，我们解释

$\prod_{i \in I} (H - \alpha_i) = [\{x_i = 0 : \forall i \in I\}],$

并且(1)中的关系有自然解释：$\{x_i = 0 : \forall i\} = \emptyset$。

如果$i_j: p_j \to \mathbb{P}^n$是第$j$个坐标点的嵌入，其中$0 \le j \le n$，那么描述(2)意味着$i_j^* \mathcal{O}_{\mathbb{P}^n}(1) = \mathcal{O}_{\alpha_j}$。因此，通过将$H$限制在固定点上，我们得到

$i_j^* H = \alpha_j.$

同样，将切触丛限制到$p_j$并使用局部坐标$z_k = x_k/x_j$，我们得到

$i_j^* T \mathbb{P}^n = \bigoplus_{k \neq j} \mathbb{C} \left\{ \frac{\partial}{\partial z_k} \right\} = \bigoplus_{k \neq j} \mathcal{O}_{\alpha_j - \alpha_k}.$





### 1.2. 局部化.

Let $i : F \hookrightarrow X$ be a closed subvariety. Via Poincaré duality, there is a well-defined push-forward map $i_* : H^*(F) \to H^{*+2r}(X)$, where $r$ is the complex codimension of $F$ in $X$. The excess intersection formula tells us that pulling back the image of $i$ by $i^*$ is the same as multiplying by the Euler class of the normal bundle:

设 $i : F \hookrightarrow X$ 为闭子变种。通过庞加莱对偶，存在一个定义良好的前推映射 $i_* : H^*(F) \to H^{*+2r}(X)$，其中 $r$ 是 $F$ 在 $X$ 中的复共维数。过剩交叉公式告诉我们，用 $i^*$ 拉回 $i$ 的像与乘以法丛的欧勒类相同：

$$i^* i_* : H^*(F) \to H^*(F)$$
$$\phi \mapsto e(N_{F/X})\phi.$$

Clearly, $i^* i_*$ is not an isomorphism, because the Euler class of the normal bundle is not generally invertible. However, if $F$ is the fixed locus of a $T$-action on $X$, then we saw in Example 1.1.2 that the Euler class is invertible after inverting (some of) the equivariant parameters. This is the main motivation for the following result.

显然，$i^* i_*$ 不是同构，因为法丛的欧勒类通常不可逆。然而，如果 $F$ 是 $X$ 上 $T$-作用的不动点集，那么我们在示例 1.1.2 中看到，欧勒类在反演（部分）等变参数后是可逆的。这是以下结果的主要动机。

**THEOREM 1.2.1** (Atiyah-Bott [2]). Let $X$ be a smooth projective variety with $T = (\mathbb{C}^*)^n$ action such that $X = X^T$ is smooth. Upon inverting the equivariant parameters $\{\alpha_i\}$, $i_* : H_T^*(F) \to H_T^{*+2r}(X)$ is an isomorphism with inverse

**定理 1.2.1** (Atiyah-Bott [2]). 设 $X$ 为带有 $T = (\mathbb{C}^*)^n$ 作用的光滑射影变种，使得 $X = X^T$ 是光滑的。在反演等变参数 $\{\alpha_i\}$ 后，$i_* : H_T^*(F) \to H_T^{*+2r}(X)$ 是同构，其逆为

$$(i_*)^{-1} = \frac{i^*}{e(N_{F/X})}.$$

**REMARK 1.2.2.** While the fixed locus is required to be smooth, it is almost always reducible, having many connected components. When applying the localization theorem, it is often the case that computations boil down to a clever combinatorial packaging of torus fixed loci.

**注释 1.2.2.** 虽然要求不动点集光滑，但它几乎总是可约的，具有许多连通分量。在应用局部化定理时，计算通常归结为对托鲁斯不动点集的巧妙组合打包。

**REMARK 1.2.3.** The localization theorem holds in much greater generality than stated here. For the purposes of these notes, it is important to note that it remains true, for example, if variety is replaced with Deligne-Mumford stack.

**注释 1.2.3.** 局部化定理在比这里所述更一般的情况下成立。为了这些笔记的目的，重要的是要注意，例如，如果将变种替换为 Deligne-Mumford 堆栈，它仍然成立。

Recall that the integration map is defined by $\int_X - := \pi_*(-) : H^*_{(T)}(X) \to H^*_{(T)}(\text{pt})$ where $\pi : X \to \text{pt}$ can be interpreted with or without a $T$-action on $X$. As an immediate corollary of the localization theorem, we see that

回顾，积分映射定义为 $\int_X - := \pi_*(-) : H^*_{(T)}(X) \to H^*_{(T)}(\text{pt})$，其中 $\pi : X \to \text{pt}$ 可以解释为带有或不带有 $X$ 上的 $T$-作用。作为局部化定理的直接推论，我们看到

$$\int_X \phi = \int_X i_* \left( \frac{i^* \phi}{e(N_{F/X})} \right) = \int_F \frac{i^* \phi}{e(N_{F/X})};$$

where the last step uses the fact that $F \to \text{pt}$ factors through $X$. Thus, we obtain a powerful strategy for computing $\int_X \phi$.

其中最后一步利用了 $F \to \text{pt}$ 通过 $X$ 分解这一事实。因此，我们获得了一种计算 $\int_X \phi$ 的强大策略。

- STEP 1. Put a $T$-action on $X$.
- STEP 2. Choose a "lift" of $\phi$ to $H^*_T(X)$.
- STEP 3. Compute $\int_F \frac{i^* \phi}{e(N_{F/X})}$.

- 步骤 1. 在 $X$ 上定义一个 $T$-作用。
- 步骤 2. 选择 $\phi$ 到 $H^*_T(X)$ 的一个"提升"。
- 步骤 3. 计算 $\int_F \frac{i^* \phi}{e(N_{F/X})}$。

**REMARK 1.2.4.** In these notes, the classes we integrate will always be given by Chern classes of vector bundles, and the choice of "lift" in Step 2 corresponds to the choice of a $T$-action on the corresponding vector bundle.

**注释 1.2.4.** 在这些笔记中，我们积分的类总是由向量丛的 Chern 类给出，步骤 2 中"提升"的选择对应于相应向量丛上的 $T$-作用的选择。

**REMARK 1.2.5.** Since $F$ often has many components, the integral in Step 3 can be a rather large sum. While each summand is typically computable, it can be highly nontrivial to package the sum in a nice way. However, the choice of lift in Step 2 buys us some flexibility: Often by lifting the class cleverly, you can get it to vanish on some of the fixed loci.

**注释 1.2.5.** 由于 $F$ 通常有许多分量，步骤 3 中的积分可能是一个相当大的和。虽然每个求和项通常可计算，但将和以漂亮的方式打包可能非常非平凡。然而，步骤 2 中提升的选择为我们提供了一些灵活性：通常通过巧妙地提升类，你可以使其在某些不动点集上消失。

The following examples provide the first applications of this strategy.

以下示例提供了该策略的首次应用。

### EXAMPLE 1.2.6. The Euler characteristic of $\mathbb{P}^n$ is the integral of the Euler class of the tangent bundle:

### 示例 1.2.6. $\mathbb{P}^n$ 的欧勒特征是切丛欧勒类的积分：

$$\chi(\mathbb{P}^n) = \int_{\mathbb{P}^n} e(T\mathbb{P}^n).$$

Using the standard action of $(\mathbb{C}^*)^{n+1}$ on $\mathbb{P}^n$ from Example 1.1.3 (or any other torus action with the same fixed points), we compute

使用示例 1.1.3 中 $(\mathbb{C}^*)^{n+1}$ 在 $\mathbb{P}^n$ 上的标准作用（或任何具有相同不动点的其他托鲁斯作用），我们计算

$$\int_{\mathbb{P}^n} e(T\mathbb{P}^n) = \sum_{j=0}^n \frac{e(i_j^* T\mathbb{P}^n)}{e(N_j/\mathbb{P}^n)} = \sum_{j=0}^n \frac{e(i_j^* T\mathbb{P}^n)}{e(i_j^* T\mathbb{P}^n)} = n + 1.$$

### EXERCISE 1.2.7. Use localization to compute $\chi(\text{Gr}(k,n))$.

### 练习 1.2.7. 使用局部化计算 $\chi(\text{Gr}(k,n))$。

### EXAMPLE 1.2.8. We know that $\int_{\mathbb{P}^2} H^2 = 1$, so let's try to recover this using localization. If we choose the canonical lift of $H$, as described in Example 1.1.3, we compute

### 示例 1.2.8. 我们知道 $\int_{\mathbb{P}^2} H^2 = 1$，所以让我们尝试用局部化来恢复这一点。如果我们选择示例 1.1.3 中描述的 $H$ 的标准提升，我们计算

$$\int_{\mathbb{P}^2} H^2 = \sum_{j=0}^2 \frac{i_j^* H^2}{e(i_j^* T\mathbb{P}^2)} = \frac{\alpha_0^2}{(\alpha_0 - \alpha_1)(\alpha_0 - \alpha_2)} + \frac{\alpha_1^2}{(\alpha_1 - \alpha_0)(\alpha_1 - \alpha_2)} + \frac{\alpha_2^2}{(\alpha_2 - \alpha_0)(\alpha_2 - \alpha_1)} = \cdots = 1,$$

where the last step required a bit of magical cancellation. If, instead, we lift the class $H \in H^2(\mathbb{P}^2)$ to $H - \alpha_2 \in H_T^2(\mathbb{P}^2)$, then the computation would only involve two summands:

其中最后一步需要一点神奇的抵消。如果，相反，我们将类 $H \in H^2(\mathbb{P}^2)$ 提升到 $H - \alpha_2 \in H_T^2(\mathbb{P}^2)$，那么计算将只涉及两个求和项：

$$\int_{\mathbb{P}^2} H^2 = \cdots = \frac{(\alpha_0 - \alpha_2)^2}{(\alpha_0 - \alpha_1)(\alpha_0 - \alpha_2)} + \frac{(\alpha_1 - \alpha_2)^2}{(\alpha_1 - \alpha_0)(\alpha_1 - \alpha_2)} = \cdots = 1,$$

and the cancellation becomes slightly less magical. Thus, we see how different choices of lifts can change the complexity of the localization computations.

抵消变得稍微不那么神奇了。因此，我们看到不同的提升选择如何改变局部化计算的复杂性。

### EXERCISE 1.2.9. Find a lift of $H^*$ so that only one fixed point contributes to the computation of $\int_{\mathbb{P}^n} H^n = 1$.

### 练习 1.2.9. 找到 $H^*$ 的一个提升，使得只有不动点对 $\int_{\mathbb{P}^n} H^n = 1$ 的计算有贡献。

### EXERCISE 1.2.10. Let $T = (\mathbb{C}^*)^{n+1}$ act on $\overline{\mathcal{M}}_{0,0}(\mathbb{P}^n, d)$ by post-composing each stable map with the standard action of $T$ on $\mathbb{P}^n$.

### 练习 1.2.10. 设 $T = (\mathbb{C}^*)^{n+1}$ 通过将每个稳定映射与 $T$ 在 $\mathbb{P}^n$ 上的标准作用后合来作用于 $\overline{\mathcal{M}}_{0,0}(\mathbb{P}^n, d)$。

- (a) Prove that the stable map

- (a) 证明稳定映射

$$\mathbb{P}^1 \to \mathbb{P}^n$$

$$[x_0, x_1] \mapsto [x_0^d, x_1^d, 0, \dots, 0]$$

is a fixed point of the $T$-action.

是 $T$-作用的不动点。

- (b) What is the rank of the normal bundle to this fixed point?

- (b) 该不动点的法丛的秩是多少？

- (c) What is the equivariant Euler class of the normal bundle to this fixed point?

- (c) 该不动点的法丛的等变欧勒类是什么？

## 2. Fan-Jarvis-Ruan-Witten theory of the quintic threefold

## 2. 五重体的 Fan-Jarvis-Ruan-Witten 理论

This lecture introduces FJRW theory and the genus-zero FJRW mirror theorem. We do not aim for completeness in our development of FJRW theory; rather, our intent is to introduce the structures that will be most important for the proof of the mirror theorem. For the reader that would like to learn more, we provide several exercises and specific references to places in the literature where the foundations are developed more thoroughly.

本讲座介绍 FJRW 理论和属零 FJRW 镜像定理。我们在发展 FJRW 理论时并不追求完整；相反，我们的意图是介绍对镜像定理证明最重要的结构。对于希望了解更多的读者，我们提供几个练习和文献中基础发展得更彻底的地方的具体参考。

### 2.1. FJRW theory of the quintic threefold.

### 2.1. 五重体的 FJRW 理论。

FJRW invariants are a special class of intersection numbers on *moduli spaces of 5-spin curves*. The closed points of the moduli space of 5-spin curves are defined by

FJRW 不变量是 *5-脊曲线模空间* 上的一类特殊交点数。5-脊曲线模空间的闭点定义为

$$\overline{\mathcal{M}}_{g,(m_1,\dots,m_n)}^{1/5} = \{(C; q_1, \dots, q_n; L; f)\} / \sim$$

where

其中

- $(C; q_1, \dots, q_n)$ is a stable, n-pointed, genus-g orbifold curve, with orbifold structure only at the marks and nodes;
- $L$ is an orbifold line bundle on C such that
  - L has multiplicity $m_i$ at $q_i$, i.e. near $q_i$, the total space of $L$ is a quotient by the cyclic isotropy group $\mu_5 = (\xi = e^{2\pi i/5})$ acting by $\xi \cdot (x, v) = (\xi x, \xi^m v)$ with $m_i \in \{1, 2, 3, 4\}$;
  - L satisfies the kissing condition at each node, meaning that the multiplicities on each branch satisfy $m + m' = 0 \mod 5$ (if $m = m' = 0$, then $C$ and $L$ have trivial orbifold structure near that node);
- $f$ is an isomorphism

- $(C; q_1, \dots, q_n)$ 是一个稳定的、n 标记的、属 g 的轨道曲线，轨道结构仅在标记点和节点处；
- $L$ 是 C 上的轨道线丛，使得
  - $L$ 在 $q_i$ 处具有重数 $m_i$，即在 $q_i$ 附近，$L$ 的总空间是由循环各向同性群 $\mu_5 = (\xi = e^{2\pi i/5})$ 通过 $\xi \cdot (x, v) = (\xi x, \xi^m v)$ 作用的商，其中 $m_i \in \{1, 2, 3, 4\}$；
  - $L$ 在每个节点处满足接吻条件，即每个分支上的重数满足 $m + m' = 0 \mod 5$（如果 $m = m' = 0$，则 $C$ 和 $L$ 在该节点附近具有平凡的轨道结构）；
- $f$ 是一个同构

$$f : L^{\otimes 5} \xrightarrow{\cong} \omega_{C \log} := \omega_C \left( \sum_i [q_i] \right),$$

where $[q_i]$ is the orbifold divisor of the marked point (deg($[q_i]$) = 1/5).

其中 $[q_i]$ 是标记点的轨道除子（deg($[q_i]$) = 1/5）。

An isomorphism of two 5-spin curves $(C; q_1, \dots, q_n; L; f) \sim (C'; q'_1, \dots, q'_n; L'; f')$ consists of a pair of isomorphism $g : (C; q_1, \dots, q_n) \to (C'; q'_1, \dots, q'_n)$ and $h : g^* L' \to L$ such that $h^* f' = g^* f'$. We use $\overline{\mathcal{M}}_{g, \underline{m}}^{1/5}$ to denote the disjoint union over all possible multiplicity vectors.

两个 5-脊曲线 $(C; q_1, \dots, q_n; L; f) \sim (C'; q'_1, \dots, q'_n; L'; f')$ 的同构由一对同构 $g : (C; q_1, \dots, q_n) \to (C'; q'_1, \dots, q'_n)$ 和 $h : g^* L' \to L$ 组成，使得 $h^* f' = g^* f'$。我们用 $\overline{\mathcal{M}}_{g, \underline{m}}^{1/5}$ 表示所有可能重数向量的不交并集。

**REMARK 2.1.1.** If this is your first encounter with the moduli spaces of spin curves, then you might naturally be wondering about the necessity of the orbifold structure and the role of the multiplicities. Without orbifold structure at the marked points, a fifth root of $\omega_{C \log}$ would only exist if $2g - 2 + n \in 5\mathbb{Z}$, so most of these moduli spaces would be empty. Allowing orbifold structure gives us the flexibility of line bundles with fractional degree and results in a much richer class of moduli spaces with which we can work. More importantly, perhaps, is the observation that, regardless of the orbifold structure at the marked points, the orbifold structure at the nodes is necessary in order to obtain a proper moduli space. For example, if $g = 6$ and $n = 0$, then any smooth curve has a (non-orbifold) fifth root of $\omega_C$, but there does not exist a (non-orbifold) fifth root on any limit point where the curve splits as a $g = 1$ curve meeting a $g = 5$ curve at a node.

**注释 2.1.1.** 如果这是你第一次接触脊曲线模空间，那么你可能会自然地想知道轨道结构的必要性和重数的作用。如果没有标记点处的轨道结构，$\omega_{C \log}$ 的五次根只有在 $2g - 2 + n \in 5\mathbb{Z}$ 时才存在，因此这些模空间中的大部分将是空的。允许轨道结构给了我们具有分数次数的线丛的灵活性，并导致了我们可以使用的更丰富的模空间类。也许更重要的是，观察到，无论标记点处的轨道结构如何，节点处的轨道结构都是获得一个真模空间所必需的。例如，如果 $g = 6$ 且 $n = 0$，那么任何光滑曲线都有 $\omega_C$ 的（非轨道）五次根，但在曲线在节点处分裂为一个 $g=1$ 曲线和一个 $g=5$ 曲线的任何极限点上，不存在（非轨道）五次根。

The moduli space $\overline{\mathcal{M}}_{g, \underline{m}}^{1/5}$ is a smooth Deligne-Mumford stack of dimension $3g - 3 + n$ [10, Theorem 2.2.6], and they each support a *virtual fundamental class* of

模空间 $\overline{\mathcal{M}}_{g, \underline{m}}^{1/5}$ 是维数为 $3g - 3 + n$ [10, Theorem 2.2.6] 的光滑 Deligne-Mumford 堆栈，并且它们各自支持一个 *虚基本类* 的




(复数) 维数 $2n - \sum m_i$:

$$
[\overline{\mathcal{M}}_{g,\mathbf{m}}^{1/5}]^{\text{vir}} \in H_{4n-2\sum m_i}(\overline{\mathcal{M}}_{g,\mathbf{m}}^{1/5}).
$$

虚类的构造高度非平凡，但在若干等价设置中已被实现 [5, 6, 10, 14]。FJRW 不变量定义为

$$
\langle \phi_{m_1} \psi^{\alpha_1} \cdots \phi_{m_n} \psi^{\alpha_n} \rangle_{g,n}^{\text{FJRW}} := \int_{[\overline{\mathcal{M}}_{g,\mathbf{m}}^{1/5}]^{\text{vir}}} \psi_1^{\alpha_1} \cdots \psi_n^{\alpha_n} \in \mathbb{Q},
$$

其中 $\psi_i$ 是粗粒底层曲线 $[C]$ 上第 $i$ 个标记点的余切线类。

虚类的一般构造远超出这些讲义的范围；然而，在属零情况下构造大大简化。特别是，属零虚类可定义为

$$
[\overline{\mathcal{M}}_{0,\mathbf{m}}^{1/5}]^{\text{vir}} := [\overline{\mathcal{M}}_{0,\mathbf{m}}^{1/5}] \cap \left( (R^1 \pi_* \mathcal{L}^{\boxtimes 5})^\vee \right),
$$

其中 $\pi: \mathcal{C} \to \overline{\mathcal{M}}_{0,\mathbf{m}}^{1/5}$ 是普遍曲线，$\mathcal{L}$ 是 $\mathcal{C}$ 上的普遍线丛。

为了更好地理解属零虚类，验证以下内容颇具启发性：(a) $R^1 \pi_* \mathcal{L}$ 实际上是一个向量丛，因此其欧勒类定义良好；(b) 虚维数为 $2n - \sum m_i$。为进行这些验证，我们先就轨道线丛说几句。假设 $C$ 是一条光滑曲线。在 $q_i$ 附近，$L$ 的截面与轨道坐标中关于各向同性群作用等变的截面对应。换句话说，局部截面形式为 $v(x) = x^m F(x^5)$，其中 $F$ 为某个多项式。变量 $x^5$ 是粗粒底层曲线上的局部坐标。因此，我们看到轨道重数 $m_i$ 在每个轨道点处强加了次数 $m_i/5$ 的消失。我们定义 $L$ 的向下取整为

$$
[L] := L \otimes \mathcal{O} \left( - \sum m_i [q_i] \right).
$$

根据上述讨论，$[L]$ 从粗粒底层曲线 $[C]$ 拉回，并且由于按 $m_i$ 向上/向下取整会识别截面，对于 $i=0,1$ 我们有 $H^i(C, L) = H^i([C], [L])$。特别是，这些观察使我们能够将经典的 Riemann-Roch 定理引入此轨道设置：

$$
H^0(C, L) - H^1(C, L) = \deg(L) + 1 - g - \sum \frac{m_i}{5}.
$$

利用这些观察，鼓励读者自行验证以下内容。

### 练习 2.1.2.

证明对于任意点 $(C, q_1, \dots, q_n, L, f) \in \overline{\mathcal{M}}_{0,\mathbf{m}}^{1/5}$，若 $H^0(C, L) = 0$，则 $R^1 \pi_* \mathcal{L}$ 是一个向量丛。（提示：在每个不可约分量上计算 $\deg([L])$。）在我们的定义中，不允许 $m_i = 0$。如果允许某个 $m_i$ 为零，你的证明是否仍然成立？

### 练习 2.1.3.

利用 Riemann-Roch 定理证明属零虚类位于复维数 $2n - \sum m_i$。

关于 FJRW 不变量还有几个值得提及的额外性质。首先，重数为一的插入 \(\phi_1\) 在此故事中扮演特殊角色。特别是，存在一个遗忘映射

\(\mathfrak{f}: \overline{\mathcal{M}}_{g,\vec{m}}^{1/5} \to \overline{\mathcal{X}}_{g,\vec{m}}^{1/5}.\)

粗略地说，该映射在最后一个标记点处对 $L$ 进行向下取整，然后遗忘该点并在必要时稳定化。这仅适用于 $\phi_1$ 插入，因为在 $\phi_1$ 插入处对 5-自旋丛进行向下取整会产生去掉该标记点的曲线上的 5-自旋丛：

\(L^{\otimes 5} \cong \omega_C \left( \sum_{i=1}^{n+1} [q_i] \right) \Leftrightarrow (L \otimes \mathcal{O}(-[q_{n+1}]))^{\otimes 5} \cong \omega_{|C|} \left( \sum_{i=1}^{n} [q_i] \right),\)

其中等式右侧的 $|C|$ 表示在 $q_{n+1}$ 处对 $C$ 进行粗化。

### 练习 2.1.4.

证明 \(\mathfrak{f}^* \left[ \overline{\mathcal{M}}_{0,\vec{m}}^{1/5} \right]^{\text{vir}} = \left[ \overline{\mathcal{M}}_{0,(\vec{m},1)}^{1/5} \right]^{\text{vir}}\)。结合 \(\psi\)-类的比较引理（[13]，引理 25.2.3），推导弦方程和 Dilaton 方程：

\(\langle \phi_{m_1} \psi^{a_1} \cdots \phi_{m_n} \psi^{a_n} \cdot \phi_1 \rangle_{0,n+1}^{\text{FJRW}} = \sum_{i=1}^n \langle \phi_{m_1} \psi^{a_1} \cdots \phi_{m_i} \psi^{a_i-1} \cdots \phi_{m_n} \psi^{a_n} \rangle_{0,n}^{\text{FJRW}}\)

和

\(\langle \phi_{m_1} \psi^{a_1} \cdots \phi_{m_n} \psi^{a_n} \cdot \phi_1 \psi \rangle_{0,n+1}^{\text{FJRW}} = (n-2) \langle \phi_{m_1} \psi^{a_1} \cdots \phi_{m_n} \psi^{a_n} \rangle_{0,n}^{\text{FJRW}}.\)

属零 FJRW 不变量的最后一个对我们的技术很重要的性质涉及虚类如何限制到边界。由于我们不允许标记点处重数为零，理想情况下虚类应在重数为零的节点处消失。基本上，这意味着属零虚类以与粘合映射兼容的方式限制到边界：

\(\mathfrak{g}: \overline{\mathcal{M}}_{0,(\vec{m},j)+1}^{1/5} \times \overline{\mathcal{M}}_{0,(\vec{m},j)+1}^{1/5} \to \overline{\mathcal{M}}_{0,\vec{m}}^{1/5}.\)

情况确实如此，正如下一个练习所验证的。

### 练习 2.1.5.

设 \(D \subset \overline{\mathcal{M}}_{0,\vec{m}}^{1/5}\) 为节点重数为 \(m = m' = 0\) 的除子。证明 \(\mathfrak{e} \left( (R^\bullet \pi_* \mathbb{C}^{5 \oplus 5}) \right) \cap D = 0\)。

### 注记 2.1.6.

此练习比之前的稍难。诀窍是使用归一化序列，并证明 \(R^\bullet \pi_* \mathcal{L}\) 包含一个第一切恩类平凡的子线丛（参见 [7]，引理 4.1.1）。

## 2.2. 属零 FJRW 镜像定理。

为了陈述镜像定理，将 FJRW 不变量解释为向量空间 \(V = \mathbb{C}[\phi_1, \dots, \phi_4]\) 上的多重线性函数很有用，其中每个可能的重数对应一个基元素。空间 \(V\) 具有一个由以下定义的非简并配对：

\(\langle \phi_i, \phi_j \rangle = \langle \phi_1 \phi_i \phi_j \rangle_{0,3}^{\text{FJRW}} = \frac{1}{5} \delta_{i+j=5},\)

且 \(V\) 的对偶基由 \(\psi^i = 5\phi_{i-1}\) 给出。

镜像定理中的两个主要角色通常称为 $J$-函数和 $I$-函数。$J$-函数是以下属零 FJRW 不变量的形式生成级数：

$$
J(t, z) := z\phi_1 + \mathbf{t}(-z) + \sum_{1 \le m \le n, \kappa \le 4} \frac{\phi^m}{n!} \left\langle \mathbf{t}(\psi)^n \frac{\phi_m}{z - \psi} \right\rangle_{0, n+1}^{\text{FJRW}},
$$

其中

- \(\mathbf{t}(z) = \sum t_k^m \phi_m z^k \in V[[z]]$ 且 \(t_k^m$ 被视为形式变量，
- \(\mathbf{t}(\psi)^n = \mathbf{t}(\psi_1) \cdots \mathbf{t}(\psi_n)$ 线性展开，且
- \((z - \psi)^{-1}$ 在 \(\psi$ 中展开为几何级数。

$I$-函数是由以下显式级数定义的：

$$
I(q, z) := z \sum_{d \ge 0} \frac{q^d}{z^d d!} \left( \prod_{0 \le k \le \frac{d+1}{2}, (k) = \langle \frac{d+1}{2} \rangle} (kz)^5 \right) \phi_{d+1},
$$

其中 \(\langle r \rangle\) 表示 \(r\) 的小数部分。通过计算乘积中的项数，可以看出 \(I(q, z)\) 可写成如下形式

$$
I(q, z) = I_0(q)z\phi_1 + I_1(q)\phi_2 + I_2(q)\frac{\phi_3}{z} + I_3(q)\frac{\phi_4}{z^2},
$$

并且我们写

$$
I_+(q, z) := I_0(q)z\phi_1 + I_1(q)\phi_2,
$$

作为 \(I(q, z)\) 中 $z$ 的非负幂部分。FJRW 镜像定理可陈述如下。

### 定理 2.2.1 (Chiodo-Ruan [7]).

设

$$
\tau = I_+(q, -z) + z\phi_1.
$$

则

$$
J(\tau, z) = I(q, z).
$$

### 注记 2.2.2.

若将 \(J(\tau, z)\) 展开为关于 \(z\) 的 Laurent 多项式，并记 \(J_+(\tau, z)\) 为其中 $z$ 的非负幂部分，则由定义立即可得 \(I_+(q, z) = J_+(\tau, z)\)。定理的内容在于 $z$ 的负幂系数也一致。

仔细检查后，读者可能会注意到定理 2.2.1 的表述与 [7] 中的不完全相同。然而，证明它们是等价的并不困难。

### 练习 2.2.3.

证明定理 2.2.1 与更标准的表述等价：

$$
J\left(\frac{I_1(q)}{I_0(q)}\phi_2, z\right) = \frac{I(q, z)}{I_0(q)}.
$$

（提示：使用 Dilaton 方程。）

前一练习的表述立即确定了带有任意数量 \(\phi\) 插入和一个额外插入（可能带有 \(\psi\)-类）的属零 FJRW 不变量。然而，下一练习表明，实际上，所有属零 FJRW 不变量均由镜像定理确定。





练习 2.2.4。证明前一题的表述确定了所有属零 FJRW 不变量。（提示：使用弦方程和 Dilaton 方程，以及虚维度公式。）

## 3. Fan-Jarvis-Ruan-Witten 镜像定理的证明

在本讲中，我们通过证明 FJRW 镜像定理（如定理 2.2.1 所述）是辅助模空间上某些定位关系的结果来给出其证明，这些辅助模空间具有自然的 \( T = \mathbb{C}^* \) 作用。

### 3.1. 辅助模空间。考虑模空间

\[
\overline{\mathcal{G}\mathcal{M}}_{0,\vec{m},d}^{1/5} = \{ (C; q_1, \dots, q_n; L; D; f; g) \} / \sim
\]

其中

- \((C; q_1, \dots, q_n)\) 是一个半稳定、n 标记点、属零轨道曲线，轨道结构仅存在于标记点和节点处；
- \(L\) 是 \(C\) 上的一个轨道线丛，使得
  - \(L\) 在 \(q_i\) 处具有重数 \(m_i\)，其中 \(m_i \in \{1, 2, 3, 4\}\)；
  - \(L\) 在每个节点处满足接吻条件；
- \(D\) 是 \(C\) 上的一个有效 d 次除子，支持集远离标记点和节点，
- \(f\) 是一个同构
  \[
  f: L^{\otimes 5} \cong \omega_{C,\log} \otimes \mathcal{O}(-D);
  \]
- \(g: C \to \mathbb{P}^1\) 是一个次数为 1 的映射；且
- 所有这些数据满足稳定性条件：\(\omega_{C,\log} \otimes \mathcal{O}(\epsilon D) \otimes g^* \mathcal{O}_{\mathbb{P}^1}(3)\) 对所有 \(\epsilon > 0\) 都是丰富的。

同构要求保持除子 \(D\) 并与映射 \(g\) 交换。

我们用 \(\overline{\mathcal{G}\mathcal{M}}_{n,0}^{1/5}\) 表示所有可能重数向量上的不交并。

这些条件有很多，让我们来梳理主要思想。如果 \(d=0\)，则 \(\overline{\mathcal{G}\mathcal{M}}_{n,0}^{1/5}\) 参数化通常的 5-自旋曲线以及一个额外的到 \(\mathbb{P}^1\) 的次数为 1 的映射。

这个额外的映射参数化一个不可约分量 \(C_0 \subset C\)，稳定性条件简单地说 \(C_0\) 总是稳定的，无论它有多少个特殊点，而其他每个分量当且仅当它至少有三个特殊点时才是稳定的。

如果 \(d \neq 0\)，则任何未参数化的分量当且仅当满足以下两个条件之一时才是稳定的（参见图 2）：

- 1. 它至少有三个特殊点（标记点或节点），或
- 2. 它有两个特殊点并且与 \(\text{Supp}(D)\) 非平凡地相交。

与通常的 5-自旋曲线的情况一样，\(\overline{\mathcal{G}\mathcal{M}}_{0,\vec{m},d}^{1/5}\) 具有一个虚类，定义为

\[
\left[ \overline{\mathcal{G}\mathcal{M}}_{0,\vec{m},d}^{1/5} \right]^{\text{vir}} := \left[ \overline{\mathcal{G}\mathcal{M}}_{0,\vec{m},d}^{1/5} \cap \left( (R^\bullet \pi_* \mathcal{L}^{\otimes 5})^\vee \right) \right]
\]

并且这个虚类在节点重数为零的除子上消失。

与通常的 5-自旋曲线的情况不同，这个模空间具有一个托鲁斯作用。

更具体地，定义 \(T = \mathbb{C}^*\) 在 \(\overline{\mathcal{G}\mathcal{M}}_{0,\vec{m},d}^{1/5}\) 上的作用，通过将映射 \(g: C \to \mathbb{P}^1\) 与 \(\mathbb{P}^1\) 上的作用 \(t \cdot [x_0 : x_1] = [tx_0 : x_1]\) 后复合。

这等价于直接在 \([C_0] \cong \mathbb{P}^1\) 上作用。

令 \(z\) 表示 \(T\)-等变参数，使得

\[
c_1(T\mathbb{P}^1|_0) = z = -c_1(T\mathbb{P}^1|_\infty),
\]

![](img/7f7c40051ee673381f85912431adc094_64_0.png)

![](img/7f7c40051ee673381f85912431adc094_64_1.png)

其中 \(0 = [1, 0]\) 且 \(\infty = [0, 1]\)。\(\overline{\mathcal{G}\mathcal{M}}_{0,n,d}^{1/5}\) 的一个点被 \(T\)-作用固定当且仅当

\[
C_0 \cap \left( \left\{ \overline{C} \backslash C_0 \right\} \cup \{q_1, \dots, q_n\} \cup \text{Supp}(D) \right) \subseteq \{0, \infty\}.
\]

参见图 3。

### 3.2. \(J\)- 和 \(I\)- 函数的统一。

令 \(i : \Gamma_0 \hookrightarrow \overline{\mathcal{G}\mathcal{M}}_{0,n+1,d}^{1/5}\) 为 \(T\)-定点集，其中 \(q_{n+1} = \infty \in C_0\)，并定义

\[
\mathcal{J}(\mathbf{t}, q, z) := -z^2 \sum_{\substack{d \ge 0 \\ \vec{a} \in \mathbb{Z}^n \\ 1 \le m \le 4 \\ 5 \nmid d}} \frac{q^d}{n!} \int_{\Gamma_0} \frac{i^* \left[ \overline{\mathcal{G}\mathcal{M}}_{0,n+1,d}^{1/5} \cap \mathfrak{t}(\psi)^n \cap \phi_m \right]^{\text{vir}}}{e(N_{\Gamma_0})} \phi^m,
\]

其中，如前所述，\(z\) 被视为 \(T\) 的等变参数：\(H_T^*(\text{pt}) = \mathbb{Q}[z]\)。

分子中的符号应理解为

\[
i^* \left[ \overline{\mathcal{G}\mathcal{M}}_{0,n,d}^{1/5} \cap \phi_1^{u_1} \psi_1 \cdots \cap \phi_n^{u_n} \psi_n^{u_n} \right]^{\text{vir}} = i^* \left[ \overline{\mathcal{G}\mathcal{M}}_{0,\vec{m},d}^{1/5} \right]^{\text{vir}} \cap \psi_1^{a_1} \cdots \cap \psi_n^{a_n}.
\]

正式级数 \(\mathcal{J}(\mathbf{t}, q, z)\) 在以下意义下统一了 \(J\)- 和 \(I\)- 函数。

### 提议 3.2.1. 设 \(q = 0\)，

\[
\mathcal{J}(\mathbf{t}, 0, z) = J(\mathbf{t}, z).
\]

设 \(\mathbf{t} = 0\)，

\[
\mathcal{J}(0, q, z) = I(q, z).
\]

证明。首先，考虑 \(q = 0\) 的情况，这相当于设 \(d = 0\)。图 4 中的前三个图像描绘了三种类型的定点集及其对 \(J(t, z)\) 的贡献。我们依次解释这些计算。

如果 \(n = 0\)，则 \(\deg(\omega_{C,\log}) = -1\)，且模空间仅在 \(m = 4\) 时非空，此时 \(\Gamma_0\) 是一个点（具有 5 阶自同构）。可以检查 \(H^1(C, L) = 0\)，因此虚类限制为通常的基本类。法丛有一个单因子 \(-z = c_1(TC_0|_\infty)\)，对应于将 \(q_1\) 从 \(\infty\) 移开。除以自同构群会与对偶基中的 5 抵消：\(\delta^4 = 5\phi_4\)。因此，系数计算结果为 \(z\phi_1\)。

如果 \(n = 1\)，则 \(\Gamma_0\) 仍然是一个点（具有 5 阶自同构）。在这个定点集上，\(\psi_1 = c_1(TC_0|_\infty) = -z\)。虚类再次是通常的基本类，法丛有两个贡献 \(z\) 和 \(-z\)，分别对应于将两个标记点从 0 和 \(\infty\) 移开。将所有内容结合起来，在这种情况下系数为 \(\mathbf{t}(-z)\)。

对于 \(n \ge 2\)，\(\Gamma_0 \cong \overline{\mathcal{M}}_{0,n+1}^{1/5}\)。使用归一化序列

\[
0 \to \mathcal{O}_C \to \mathcal{O}_{C_0} \oplus \mathcal{O}_{\overline{C_0}/\overline{C_0}} \to \mathcal{O}_q \to 0,
\]

可以检查 \(\overline{\mathcal{G}\mathcal{M}}_{0,n+1}^{1/5}\) 上的虚类限制为 \(\overline{\mathcal{M}}_{0,n+1}^{1/5}\) 上的虚类。法丛有两个因子 \(z\) 和 \(-z\)，分别对应于将节点从 0 移开和将 \(q_{n+1}\) 从 \(\infty\) 移开，还有一个因子 \(-z \psi\) 对应于在 0 处光滑化节点（关于节点光滑化项的详细解释见 [12] 第 16 页）。因此，这些系数等于 \(J(t, z)\) 中的 \(n \ge 2\) 项。

接下来，考虑 \(t = 0\) 的情况，这相当于设 \(n = 0\)。此时 \(\Gamma_0\) 是一个点（具有 5 阶自同构），其中 \(C = C_0\) 且 \(D\) 完全支持于 \(0 \in C_0\)（参见图 4）。由于

\[
L^{\otimes 5} = \omega_{C,\log} \otimes \mathcal{O}(-d) \cong \mathcal{O}(-d-1),
\]

我们看到 \(L \cong \mathcal{O}\left(-\frac{d+1}{5}\right)\) 且 \(m = -(d+1) \mod 5\)。关于由 0 的补集和 \(\infty\) 的补集组成的开覆盖，\(\check{C}\)ech 节的基由

\[
H^1(C, L) = \mathcal{C} = \left\{ x_0^{-k} x_1^{\frac{k+1}{5}} : 0 < k < \frac{d+1}{5}, \langle k \rangle = \left\langle \frac{d+1}{5} \right\rangle \right\}.
\]

给出。由于 \(T\)-作用在每个基元素上具有权重 \(-kz\)，我们看到虚类限制为

\[
e\left(H^1(C, L^{5\vee})^\vee\right) = \prod_{0 < k < \frac{d+1}{5}, \langle k \rangle = \left\langle \frac{d+1}{5} \right\rangle} (kz)^5.
\]

法丛贡献 \(-z\) 对应于将标记点从 \(\infty\) 移开，以及 \(dz^d\) 对应于将 \(D\) 的支持集从 0 移开。结合这些贡献恢复了 \(I\)- 函数。




q_1 = \infty
0 ------- C_0 = \mathbb{P}^1 ------- > \phi_1 z

t(\psi)       q_2 = \infty
------- C_0 = \mathbb{P}^1 ------- > \mathbf{t}(-z)

t(\psi)
 \
  \ t(\psi)
   \
    t(\psi)   q_{n+1} = \infty
     ------- 0 ------- C_0 = \mathbb{P}^1 ------- > \sum_{1 \le m \le 4} \frac{a^m}{n!} \langle \mathbf{t}(\psi)^n \frac{\phi_m}{z - \psi} \rangle_{0, n+1}^{FJRW}

D = d[0]   q_1 = \infty
. ------- C_0 = \mathbb{P}^1 ------- > \frac{z}{z - d} \prod_{0 < k \le \frac{d+1}{l}, (k) \neq (\frac{d+1}{l})} (kz)^l \phi_{d+1}

FIGURE 4. 当 \(q = 0\) 时（前三个）和 \(\mathbf{t} = 0\) 时（最后一个）对 \(\mathcal{J}(\mathbf{t}, q, z)\) 的贡献。

### 3.3. 镜像定理的证明。

我们现在证明 FJRW 镜像定理。

定理 2.2.1 的证明。只需证明

(3)

\(\mathcal{J}(t, q, z) = \mathcal{J}(t + \tau, 0, z)\)

其中

\(t = \sum_{1 \le m \le 4} t^m \phi_m \quad \text{且} \quad \tau = I_+(q, -z) + \phi_1 z.\)

若 (3) 成立，则令 \(t = 0\) 可通过提议 3.2.1 得到定理 2.2.1。注意，(3) 在令 \(q = 0\) 后成立，且在限制于 \(z\) 的非负幂时也成立。我们的策略是证明 (3) 的两边满足相同的递推关系，该递推关系在 \((d, n)\)（字典序）中递归地确定系数。

从左边开始，考虑等价的积分

(4)

\(\int_{[\overline{\mathcal{M}}_{0,1}(D, n)]^{vir}} \text{ev}_D^*(0) \cdot \text{ev}_{n+1}^*(\infty) \in H_T^*(pt) = \mathbb{Q}[z]\)

其中 \(\text{ev}_D^*(0)\) 表示 \(g^{-1}(0) \cap \text{Supp}(D) \neq \emptyset\) 的等变类，\(\text{ev}_{n+1}^*(\infty)\) 表示 \(q_{n+1} \in g^{-1}(\infty)\) 的等变类。按定义，(4) 是 \(z\) 的多项式。因此，若对 \(z\) 求逆并通过定位法计算积分，我们便可得到 \(z\) 负幂系数之间的关系。

为了展示这些关系如何有用，假设我们有兴趣计算 \(\mathcal{J}(t, q, z)\) 中的 $q^l\tau^m \dots \phi_{\mu\nu} \phi^{\nu\rho}$-系数。通过定位法计算积分 (4)，固定点集 $\Gamma_0$ 贡献了我们感兴趣的系数的 $d$ 倍（来自 \(\text{ev}_D^*(0)\) 限制的 \(dz\) 和来自 \(\text{ev}_{n+1}^*(\infty)\) 限制的 \(-z\)）。此外，每个其他固定点集（参见图 3）的贡献都可以递归地确定，因为 0 和 \(\infty\) 上的分量要么次数小于 \(d\)（任意数量的特殊点），要么次数等于 \(d\) 但特殊点更少。因此，在 \((d, n)\) 的字典序下，这给出了一个有效的递推关系，从 \(q = 0\) 和 \(z\) 的非负幂系数确定 \(\mathcal{J}(t, q, z)\)。

将这些关系作为适当生成级数的系数插入，我们可以将其高效地打包为以下陈述：

(5)
$$
\left( \frac{\partial}{\partial q} \mathcal{J}(t, q, z), \frac{\partial}{\partial \tau^m} \mathcal{J}(t, q, z) \right) [z^{-k}] = 0 \quad \forall k > 0 \text{ 且 } 1 \le m \le 4,
$$

其中记号 $(-)[z^{-k}]$ 表示表达式 $(-)$ 中 $z^{-k}$ 的系数。上述讨论表明，关系 (5) 从 \(\mathcal{J}(t, 0, z)\) 和 \(\mathcal{J}_\lambda(t, q, z)\) 确定级数 \(\mathcal{J}(t, q, z)\)。现在考虑右边，我们研究等变积分

(6)
$$
\int_{[\overline{\mathcal{M}}_{0,n}(X, m+l)]^{vir}} \left( \text{ev}_{n+2}^*(0) \frac{\partial \tau}{\partial q} \right) \cdot \text{ev}_{n+1}^*(\infty).
$$

通过定位法计算 (6) 并像之前一样将其打包为适当的生成级数，我们发现

(7)
$$
\left( \frac{\partial}{\partial q} \mathcal{J}(t+\tau, 0, z), \frac{\partial}{\partial \tau^m} \mathcal{J}(t+\tau, 0, z) \right) [z^{-k}] = 0 \quad \forall k > 0 \text{ 且 } 1 \le m \le 4,
$$

且关系 (7) 从 \(q = 0\) 和 \(z\) 的非负幂系数确定 \(\mathcal{J}(t+\tau, 0, z)\) 的 \(z^{-k}\) 系数。由于递推关系 (5) 和 (7) 相同，且它们从 \(q = 0\) 和 \(z\) 的非负幂系数确定级数，则 (3) 的两边相等。$\square$

## 4. 五重体的 Gromov-Witten 理论

在本讲中，我们介绍五重体的 GW 不变量并陈述属零 GW 镜像定理。我们还应用定位法，为计算五重体任何属零 GW 不变量提供一个显式算法。

### 4.1. 五重体的 GW 理论。

GW 不变量是稳定映射模空间上的一类特殊交点数。稳定映射模空间的闭点定义为

$$
\overline{\mathcal{M}}_{g,n}(Q, d) = \{(C; q_1, \dots, q_n; f)\} / \sim
$$

其中

- $(C; q_1, \dots, q_n)$ 是一个预稳定的、带 $n$ 个标记点的属 $g$ 曲线；
- $f: C \to Q$ 是次数为 $d \in H_2(\mathbb{P}^4) = \mathbb{Z}$ 的映射；且
- 该数据满足稳定性条件：$\omega_{C, \log} \otimes f^*\mathcal{O}_{\mathbb{P}^4}(3)$ 是宽丛。

两个点的同构是与映射到 \(Q\) 交换的带标记点曲线的同构。稳定性条件等价于仅允许具有有限多自同构的堆栈。

模空间 \(\overline{\mathcal{M}}_{g,n}(Q,d)\) 并不光滑，即使作为 Deligne-Mumford 堆栈也是如此，并且它们可能具有高于预期维度的许多分量。\(\overline{\mathcal{M}}_{g,n}(Q,d)\) 支持一个虚基本类

\(\overline{\mathcal{M}}_{g,n}(Q,d)^{\text{vir}} \in H_{2n}(\overline{\mathcal{M}}_{g,n}(Q,d)) ,\)

这是一个高度非平凡但基本的事实，该虚基本类在 [3] 中构造。对于 \(\varphi_1, \dots, \varphi_n \in H^*(Q)\)，GW 不变量定义为

\(\langle \varphi_1 \psi_1^{a_1} \cdots \varphi_n \psi_n^{a_n} \rangle_{g,n,d}^{GW} := \int_{[\overline{\mathcal{M}}_{g,n}(Q,d)]^{\text{vir}}} \text{ev}_1^*(\varphi_1)\psi_1^{a_1} \cdots \text{ev}_n^*(\varphi_n)\psi_n^{a_n} \in \mathbb{Q},\)

其中 \(\text{ev}_i : \overline{\mathcal{M}}_{g,n}(Q,d) \to Q\) 在第 \(i\) 个标记点处评估映射 \(f\)，\(\psi_i\) 是预稳定曲线 \(C\) 上第 \(i\) 个标记点处的余切线类。

为了陈述属零镜像定理，我们需要 GW \(J\)- 和 \(I\)-函数。令 \(V = H^*(Q) = \mathbb{Q}\langle \phi_i \rangle\)，其中 \(\{\phi_i\}\) 是共同学基，\(\{\phi^i\}\) 表示在庞加莱对偶下的对偶基。对于 \(\mathbf{t}(z) \in V[[z]]\)，\(J\)-函数定义为

\(J(\mathbf{t}, z) := z + \mathbf{t}(-z) + \sum_{n,d,i} \frac{q^d}{n!} \left\langle \mathbf{t}(\psi)^n \frac{\phi_i}{z - \psi} \right\rangle_{0,n+1,d}^{GW} \phi^i,\)

而 \(I\)-函数定义为

\(I(q, z) := z \sum_{d \ge 0} q^d \frac{\prod_{k=1}^{5d}(5H+kz)}{\prod_{k=1}^d (H+kz)^5},\)

其中 \(H\) 是来自 \(H^*(\mathbb{P}^4)\) 的超平面类的限制。\(I\)-函数应展开为 \(H \in H^*(Q)\) 的多项式。类似于 FJRW 情况，我们可以写

\(I(q, z) = I_0(q)z + I_1(q)H + I_2(q)\frac{H^2}{z} + I_3(q)\frac{H^3}{z^3},\)

并定义

\(I_+(q, z) := I_0(q)z + I_1(q)H.\)

镜像定理可以如下陈述。

### **定理 4.1.1** (Givental [11]). 令

\(\tau = I_+(q, -z) + z\phi_1.\)

则

\(J(\tau, z) = I(q, z).\)

与 FJRW 情况完全相同，狄拉顿方程可用于证明定理 4.1.1 等价于镜像定理的更标准表述：

\(J\left(\frac{I_1(q)}{I_0(q)}\phi_2, z\right) = \frac{I(q, z)}{I_0(q)},\)

且弦方程和狄拉顿方程，连同虚维公式，表明镜像定理确定了五重体的所有属零 FJRW 不变量。

### 4.2. 计算属零 GW 不变量。

与 FJRW 设置类似，虚基本类的一般构造远远超出了这些讲义的范围。然而，在属零情况下，情况大大简化。这是因为嵌入到 $\overline{\mathcal{M}}_{0,n}(\mathbb{P}^4, d)$ 中的五重体的属零稳定映射，$\overline{\mathcal{M}}_{0,n}(\mathbb{P}^4, d)$ 是一个光滑的 Deligne-Mumford 堆栈，且虚基本类的前推可以具体描述为欧勒类：$i_*[\overline{\mathcal{M}}_{0,n}(Q,d)]^{vir} = [\overline{\mathcal{M}}_{0,n}(\mathbb{P}^4, d)] \cap e(R^0\pi_*f^*\mathcal{O}_{\mathbb{P}^4}(5))$，

其中 $\pi: C \to \overline{\mathcal{M}}_{0,n}(\mathbb{P}^4, d)$ 是普适曲线，$f: C \to \mathbb{P}^4$ 是普适映射。因此，若 $\varphi_1, \dots, \varphi_n \in H^*(\mathbb{P}^4)$，投影公式意味着

(8) $\langle \varphi_1 \psi^{a_1} \cdots \varphi_n \psi^{a_n} \rangle_{0,n,d}^{GW} = \int_{[\overline{\mathcal{M}}_{0,n}(\mathbb{P}^4, d)]} (ev_1^*(\varphi_1)\psi_1^{a_1} \cdots ev_n^*(\varphi_n)\psi_n^{a_n}) e(R^0\pi_*f^*\mathcal{O}_{\mathbb{P}^4}(5))$，

其中我们隐式地将左边的 $\varphi_i$ 限制到 $H^*(Q)$。由于 $\overline{\mathcal{M}}_{0,n}(\mathbb{P}^4, d)$ 具有托鲁斯 $T = (\mathbb{C}^*)^5$ 的作用，不变量 (8) 可以通过定位法计算，我们现在简要概述其工作原理。这些技术由 Graber 和 Pandharipande [12] 更一般地发展。

在 $\overline{\mathcal{M}}_{0,n}(\mathbb{P}^4, d)$ 中的 $T$-固定点集的每个分量都可以由一个装饰树索引。这样的树 $\Gamma$ 具有顶点 $V(\Gamma)$ 和边 $E(\Gamma)$。每个顶点 $v$ 标记一个索引 $j_v \in \{0, \dots, 4\}$ 并具有由 $I_v \subset \{1, \dots, n\}$ 索引的腿，对应于包含固定点 $\{q_i : i \in I_v\}$ 的 $f^{-1}(p_{j_v})$ 的连通分量。每条边 $e$ 标记一个正整数 $d_e$，对应于 $\mathbb{P}^4$ 中相应的 $T$-不变直线的连通多重覆盖。例如，练习 1.2.10 中的固定点集由两个标记为 0 和 1 的顶点通过一条标记为 $d$ 的边连接的图索引。图 5 给出了定位图及其对应的装饰固定点集的更一般示例。

令 $i_\Gamma: F_\Gamma \hookrightarrow \overline{\mathcal{M}}_{0,n}(\mathbb{P}^4, d)$ 表示由 $\Gamma$ 索引的固定点集分量，并令 $G_{n,d}$ 表示索引 $\overline{\mathcal{M}}_{0,n}(\mathbb{P}^4, d)$ 中固定点集的所有装饰图的集合。那么定位定理意味着

(8) $= \sum_{\Gamma \in G_{n,d}} \frac{1}{|\text{Aut}(\Gamma)|} \int_{F_\Gamma} \frac{i_\Gamma^*(ev_1^*(\varphi_1)\psi_1^{a_1} \cdots ev_n^*(\varphi_n)\psi_n^{a_n}) e(R^0\pi_*f^*\mathcal{O}_{\mathbb{P}^4}(5))}{e(N_{F_\Gamma})}.$

通过对固定点集 $F_\Gamma$ 中的曲线进行归一化，分子可以计算为来自顶点、边和旗（即节点）的项的乘积。法范丛有一个来自变形映射 $f$ 的 $R^0\pi_*f^*T\mathbb{P}^4$ 因子，也可以使用归一化序列计算，连同来自平滑每个节点的因子。

对于每条边 $e \in E$，令 $j_e$ 和 $j'_e$ 表示两个相邻顶点上的标记。令 $E_v$ 表示与 $v$ 相邻的边的集合，并令 $F(\Gamma)$ 表示旗的集合 $\{(v,e) : e \in E_v\}$。仔细计算每个固定点集的定位贡献，人们推导出以下公式。我们将读者引向 [13, 第 27 章] 以获取仔细的推导。

### 定理 4.2.1. GW 不变量 (8) 等于

$\sum_{\Gamma \in G_{n,d}} \frac{1}{|\text{Aut}(\Gamma)|} \prod_{v \in V(\Gamma)} V(j_v, I_v, E_v) \prod_{e \in E(\Gamma)} E(d_e, j_e, j'_e) \prod_{(v,e) \in F(\Gamma)} F(j_e)$




![](img/7f7c40051ee673381f85912431adc094_70_0.png)

图 5. 左侧图像是定位图的示例，右侧图像是相应定点子集中映射的示意图。右侧图像中的内三角形表示由点 $p_1, p_2,$ 和 $p_3$ 张成的 $\mathbb{P}^4$ 内部的 $\mathbb{P}^2$。此定点子集中的映射将曲线的两个分量收缩（一个支撑标记点 $q_1, q_2,$ 和 $q_3$，另一个支撑标记点 $q_4$ 和 $q_6$）。未收缩的分量均映射到 $\mathbb{P}^4$ 中相应的 $T$-不变直线上，作为指示次数的多重覆盖，其中任何特殊点都在 $\mathbb{P}^4$ 中的两个相应 $T$-定点处完全分支。

其中
$$
V(j_v, I_v, E_v) = \frac{5\alpha_j}{\prod_{j' \neq j} (\alpha_j - \alpha_{j'})} \int_{\overline{\mathcal{M}}_{0, n(v)+1}} \frac{\prod_{k \in I_v} \psi_k^{a_k} \psi_v^{a_{v_k}}}{\prod_{E \in E_v} \left( \frac{\alpha_j - \alpha_{j'}}{d_v} - \psi_v \right)},
$$
$$
E(d, j, j') = \frac{1}{d} \frac{\prod_{k=0}^{5d} (5\alpha_0 + k \frac{\alpha_j - \alpha_{j'}}{d})}{\prod_{k=0}^{4d} \prod_{(1, k, 0)} (\alpha_j - \alpha_l + k \frac{\alpha_j - \alpha_{j'}}{d})},
$$

且
$$
F(j) = \left( \frac{5\alpha_j}{\prod_{j' \neq j} (\alpha_j - \alpha_{j'})} \right)^{-1},
$$

其中，在顶点项中，我们对不稳模空间做出特殊约定：
$$
\int_{\overline{\mathcal{M}}_{0, 2}} \frac{\psi_1^k}{z - \psi_2} = (-z)^k \quad \text{and} \quad \int_{\overline{\mathcal{M}}_{0, 1}} \frac{1}{z - \psi_1} = z.
$$

如果你从未在 $\overline{\mathcal{M}}_{0, n}$ 上计算过 $\psi$-类积分，下面的练习是弦方程的一个有趣应用。

### 练习 4.2.2. 证明

$$
\int_{\overline{\mathcal{M}}_{0,n}} \psi_1^{a_1} \cdots \psi_n^{a_n} = \binom{n-3}{a_1, \dots, a_n}.
$$

结合定理 4.2.1，练习 4.2.2 提供了一种计算五重体任何属零 GW 不变量的算法。作为第一个示例，感兴趣的读者可以恢复以下经典结果。

### 练习 4.2.3. 光滑五重体包含 2875 条直线。

这一切似乎颇具希望；然而，图求和的复杂度以惊人的速度增长，计算很快就变得难以想象，即使使用我们可用的最强大计算机也是如此。如果你不信服，不妨尝试下面的练习。

### 练习 4.2.4. 枚举 $\overline{\mathcal{M}}_{0,0}(\mathbb{P}^4, d)$ 中的 $T$-定点子集，其中 $d=2,3,4$。

因此，为了证明如定理 4.1.1 这样的显式结果，我们需要在定位图中寻找并利用递归组合结构。

## 5. Gromov-Witten 镜像定理的证明

在本讲中，我们通过研究前一讲描述的定位图的组合结构中产生的递归，证明了五重体的属零 GW 镜像定理。

### 定理 4.1.1 的证明

我们从定理 4.1.1 的左边开始。推前到 $H^*(\mathbb{P}^n)$，我们得到

$$
i_* J(\tau, z) = 5Hz + 5H\tau(-z) + \sum_{n,d} \frac{q^d}{n!} \left\langle \tau(\psi)^n \right\rangle \frac{H^i}{z - \psi} \bigg|_{0,n+1,d}^{\text{GW}} H^{4-i},
$$

我们可以安全地包含项 $i=4$，因为相应的不变量消失。升到等变共轭学，然后限制到定点基，我们可以写成

$$
J(\tau, z) := \frac{i_*^t J(\tau, \tau z)}{e(N_{\mathbb{P}^n/\mathbb{P}^n})} = \frac{5\alpha_j}{\prod_{k \neq j} (\alpha_j - \alpha_k)} (z + \tau_j(-z)) + \sum_{n,d} \frac{q^d}{n!} \left\langle \tau(\psi)^n \right\rangle \frac{\rho_j}{z - \psi} \bigg|_{0,n+1,d}^{\text{GW}},
$$

其中，$\tau_j(z)$ 通过将 $\tau(z)$ 中的 $H$ 替换为 $\alpha_j$ 得到，而 $\rho_j = \frac{\prod_{k \neq j} (H - \alpha_j)}{\prod_{k \neq j} (\alpha_k - \alpha_j)}$ 表示在 $j$ 个定点处限制为单位的等变共轭学类。$J$ 中的相关子可通过上一讲的定位公式计算。每个贡献图都有一个杰出顶点 $v_0$，它支撑第 $(n+1)$ 个标记点。我们将图分为两类（参见图 6）：

- (1) $\text{val}(v_0) = 2$ 的图；以及
- (2) $\text{val}(v_0) > 2$ 的图。

请注意，每个类型 (2) 的图都可以通过以唯一方式取若干个类型 (1) 的图，将它们的杰出顶点识别为单个顶点，并可能在新的杰出顶点处添加一些额外点来获得。因此，在顶点 $v_0$ 之外，类型 (2) 图的贡献等于类型 (1) 图贡献之和。我们现在来研究顶点 $v_0$ 处发生了什么。

![](img/7f7c40051ee673381f85912431adc094_72_0.png)

### 图 6. 类型 (1) 的图（左）和类型 (2) 的图（右）。

对于类型 (1) 的图，顶点 $v_0$ 的贡献为

(9)
$$
\frac{5\alpha_j}{\prod_{j' \neq j} (\alpha_j - \alpha_{j'})} \frac{1}{z} + \frac{1}{d_0} \frac{-\alpha_j \alpha_n}{d_0}
$$

该表达式可以展开为 $z$ 的幂级数。对于类型 (2) 的图，顶点 $v_0$ 的贡献为

(10)
$$
\frac{5\alpha_j}{\prod_{j' \neq j} (\alpha_j - \alpha_{j'})} \int_{\overline{\mathcal{M}}_{0, \text{val}(v_0)}} \frac{\prod_{k \in L_j} \tau_j(\psi_k)}{\prod_{e \in E_{v_0}} \left( \frac{\alpha_j - \alpha'_e}{d_e} - \psi_e \right)} \frac{1}{z - \psi_{n+1}},
$$

其中，分母展开为 $\psi$-类的幂级数。因此，为了计算类型 (2) 图的贡献，可以计算相应类型 (1) 图的贡献，将它们各自乘以 \(F(j)\) 以抵消 (9) 中的前因子，将每个 \(z\) 替换为适当的 \(-\psi_e\)，然后如在 (10) 中一样计算 \(\overline{\mathcal{M}}_{0, \text{val}(v_0)}\) 上的积分。

为了更简洁地总结上述讨论，通过公式定义幂级数 \(T_j(z)\)

$$
T_j(-z) := F(j) \cdot (\text{contributions of all graphs of type (1)}).
$$

然后

(11)
$$
J_j(\tau, z) = \frac{5\alpha_j}{\prod_{j' \neq j} (\alpha_j - \alpha_{j'})} \left( z + \tau_j(-z) + T_j(-z) + \sum_{n \ge 2} \frac{1}{n!} \int_{\overline{\mathcal{M}}_{0, n+1}} \frac{(\tau_j(\psi) + T_j(\psi))^n}{z - \psi_{n+1}} \right),
$$

其中（根据 (9)）我们可以写成

(12)
$$
T_j(-z) = \sum_{j' \neq j} \frac{T_j^{d, j'}}{z - \frac{\alpha_j - \alpha_{j'}}{d}}.
$$

此外，通过从类型 (1) 的图中移除顶点 \(v_0\) 和边 \(e_0\)，我们可以看到

(13)
$$
T_j^{d, j'} = q^d F(j) E(d, j, j') F(j') J_{j'} \left( \tau, z = \frac{\alpha_j - \alpha_{j'}}{d} \right).
$$

方程 (11)、(12) 和 (13) 从 \(\tau(z)\) 确定 \(J(\tau, z)\)。要理解原因，请注意，(11) 中的 \(q^{\le d}\) 项由 \(T_j(z)\)（以及 \(\tau_j(z)\)）中的 \(q^{\le d}\) 项确定，而边移除递归 (13) 将 \(T_j(z)\) 的 \(q^{\le d}\) 项计算为 \(J_{j'}(\tau, z)\) 的 \(q^{<d}\) 项。

因此，为了证明定理 4.1.1，我们必须证明

(14)
$$
I_J(q, z) := \frac{i_*^t i_*(\tau, z)}{e(N_{\mathbb{P}^n/\mathbb{P}^n})} = z \sum_{d \ge 0} q^d \frac{\prod_{l=0}^{5d} (5\alpha_l + kz)}{\prod_{l=0}^d \prod_{(i, j, k) \neq (0, 0, 0)} (\alpha_i - \alpha_l + kz)}
$$

也可以写成 (11) 的形式，其中某些 \(\widetilde{T}_J^d\) 满足边移除递归 (13)。由于 (14) 具有与 (12) 相同的单极点，并在 \(z = 0\) 处具有更高阶极点，部分分式分解意味着

$$
I_J(q, z) = \frac{5\alpha_j}{\prod_{j' \neq j} (\alpha_j - \alpha_{j'})} \left( z + \tau_j(-z) + \widetilde{T}_J(-z) + \mathcal{O}(z^{-1}) \right)
$$

其中

$$
\widetilde{T}_J(-z) = \sum_{j' \neq j \atop d \ge 0} \frac{\widetilde{T}_J^{d, j'}}{z - \frac{\alpha_{j'} - \alpha_j}{k}}.
$$

此外，下一个练习是直接计算，验证 \(q\)-级数 \(\widetilde{T}_J^{d, j'}\) 满足 (13)。

### 练习 5.0.1. 证明

$$
\text{Res}_{z = \frac{-\alpha_{j'} - \alpha_j}{k}} I_J(q, z) = q^d E(d, j, j') F(j') I_{J'}\left( q, z = \frac{\alpha_{j'} - \alpha_j}{d} \right).
$$

因此，剩下唯一需要验证的是 \(I_J(q, z)\) 具有 (11) 的形式；换句话说，我们需要检查

(15)
$$
I_J(q, z) = \frac{5\alpha_j}{\prod_{j' \neq j} (\alpha_j - \alpha_{j'})} \left( z + \tau_j(-z) + \widetilde{T}_J(-z) + \sum_{n \ge 2} \frac{1}{n!} \int_{\overline{\mathcal{M}}_{0, n+1}} \frac{(\tau_j(\psi) + \widetilde{T}_j(\psi))^n}{z - \psi_{n+1}} \right).
$$

这将验证 \(J\) 和 \(I\) 在 \(q\) 的次数上满足相同的递归，因此它们从 \(\tau_j(z)\) 以完全相同的方式确定。最后这一检查遵循与定理 2.2.1 证明相同的论证。为了读者方便，我们概述主要步骤，并将细节留作练习。

定义模空间

$$
\overline{\mathcal{G}M}_{0, n, d} = \{(C; q_1, \dots, q_n; D; g) \} / \sim
$$

其中

- $(C; q_1, \dots, q_n)$ 是一个预稳定的、$n$ 标记的、属零曲线；
- $D$ 是 $C$ 上一个有效的次数-$d$ 除子，支撑在标记点和节点之外；
- $g : C \to \mathbb{P}^1$ 是一个次数-1 映射；以及
- 稳定性：对于所有 $\epsilon > 0$，$\omega_{C/\log} \otimes \mathcal{O}(dD) \otimes g^*\mathcal{O}_{\mathbb{P}^1}(3)$ 是丰富的。

定义一个 $T$-等变虚类：

$$
[\overline{\mathcal{G}M}_{0, n, d}]^{vir} := \frac{e(R^0\pi_*(\mathcal{O}(5D) \otimes \mathcal{O}_{\alpha_n}))}{e(R^0\pi_*(\oplus_{j \neq j'} \mathcal{O}(D) \otimes \mathcal{O}_{\alpha_j - \alpha_{j'}}))} \cap [\overline{\mathcal{G}M}_{0, n, d}].
$$

模空间 \(\overline{\mathcal{G}M}_{0, n, d}$ 具有一个 C<sup>∗</sup>-作用，以及一个杰出定点子集 \(i_{r_0} : \Gamma_0 \unknown \overline{\mathcal{G}M}_{0, n, d}$。定义

$$
\mathcal{J}_J(t, q, z) := -2 \sum_{n, d \ge 0} \frac{q^d i_{r_0}^*[\overline{\mathcal{G}M}_{0, n+1, d}]^\text{vir} \cap t(\psi)^n}{n! e(N_{r_0})}.





其中 \( t(z) = \sum_{k \ge 0} t_k z^k \)。以下两个练习是对第3讲论证的直接修改，它们完成了定理4.1.1的证明。

### 练习 5.0.2. 定义

\(\bar{\tau}_j(z) := I_J(q, -z) + z = \tau_j(z) + \bar{T}_j(z).\)

证明

\(\mathcal{J}_I(\bar{\tau}_j, 0, z) = \frac{5\alpha_j}{\prod_{j' \neq j} (\alpha_j - \alpha_{j'})} \left( z + \tau_j(-z) + \bar{T}_j(-z) + \sum_{n \ge 2} \frac{1}{n!} \int_{\overline{\mathcal{M}}_{0, n+1}} \frac{(\tau_j(\psi) + \bar{T}_j(\psi))^n}{z - \psi_{n+1}} \right).\)

和

\(\mathcal{J}_I(0, q, z) = I_J(q, z).\)

### 练习 5.0.3. 证明

\(\mathcal{J}_I(t_0 + \bar{\tau}_j, 0, z) = \mathcal{J}_I(t_0, q, z).\)

### 致谢

特别感谢雪鸟研讨会*枚举几何中跨越墙壁*的组织者邀请演讲；感谢篮球和热水浴缸团队在我们在雪鸟期间提供了大量晚间娱乐；以及感谢Emily Clader就这些讲座进行了许多交流，并对这些笔记的初版提出了反馈。

### 参考文献

- [1] Alejandro Adem, Johann Leida, 和 Yongbin Ruan, *轨形与弦拓扑*, 剑桥数学丛书, 第171卷, 剑桥大学出版社, 剑桥, 2007. MR2359514

- [2] M. F. Atiyah 和 R. Bott, *矩映射与等变共调学*, 拓扑学 **23** (1984), 第1期, 1-28. DOI 10.1016/0040-9383(84)90021-1. MR721448

- [3] K. Behrend 和 B. Fantechi, *内在法范锥*, Invent. Math. **128** (1997), 第1期, 45-88. DOI 10.1007/s002220050136. MR1437495

- [4] Philip Candelas, Xenia C. de la Ossa, Paul S. Green, 和 Linda Parkes, *作为可精确求解的超共形理论的一对卡拉比-雅乌多重体*, 核物理学B **359** (1991), 第1期, 21-74. DOI 10.1016/0550-3213(91)90292-6. MR1115626

- [5] Huai-Liang Chang, Jun Li, 和 Wei-Ping Li, *通过余截定位的Witten顶Chern类*, Invent. Math. **200** (2015), 第3期, 1015-1063. DOI 10.1007/s00222-014-0549-5. MR334143

- [6] Alessandro Chiodo, *通过K理论的Witten顶Chern类*, 代数几何杂志 **15** (2006), 第4期, 681-707. DOI 10.1090/S1056-3911-06-00444-9. MR2237266

- [7] Alessandro Chiodo 和 Yongbin Ruan, *通过辛变换的五重体卡拉比-雅乌三重体的Landau-Ginzburg/卡拉比-雅乌对应关系*, Invent. Math. **182** (2010), 第1期, 117-165. DOI 10.1007/s00222-010-0240-0. MR2672282

- [8] Tom Coates, Alessio Corti, Hiroshi Iritani, 和 Hsian-Hua Tseng, *托里克栈的镜像定理*, 复合数学 **151** (2015), 第10期, 1878-1912. DOI 10.1112/S0010437X15007356. MR3413488

- [9] David A. Cox 和 Sheldon Katz, *镜像对称与代数几何*, 数学调查与专著丛书, 第68卷, 美国数学学会, Providence, RI, 1999. MR1677117

- [10] H. Fan, T. Jarvis, 和 Y. Ruan, *Witten方程及其虚基本循环*, arXiv:0712.4025, 2007.

- [11] Alexander Givental, 托里克完全交集的镜像定理, 拓扑场论、原始形式及相关主题 (Kyoto, 1996), 进展数学, 第160卷, Birkhäuser Boston, Boston, MA, 1998, 第141-175页. MR1653024

- [12] T. Graber 和 R. Pandharipande, 虚类定位, Invent. Math. 135 (1999), 第2期, 487-518. DOI 10.1007/s002220050293. MR1666787

- [13] Kentaro Hori, Sheldon Katz, Albrecht Klemm, Rahul Pandharipande, Richard Thomas, Cumrun Vafa, Ravi Vakil, 和 Eric Zaslow, 镜像对称, 克莱数学专著丛书, 第1卷, 美国数学学会, Providence, RI; 克莱数学研究所, Cambridge, MA, 2003. 由Vafa撰写序言. MR2003030

- [14] Alexander Polishchuk 和 Arkady Vaintrob, Witten顶Chern类的代数构造, 受物理学启发的代数几何进展 (Lowell, MA, 2000), 当代数学, 第276卷, 美国数学学会, Providence, RI, 2001, 第229-249页. DOI 10.1090/conm/276/04625. MR1837310

- [15] Dimitra K. Markarian, 通过欧勒阻碍的Witten顶Chern类, 纯粹与应用数学杂志 733 (2017), 183-201. DOI 10.1515/crelle-2015-0005. MR3731328

# 余截定位和P场简介

Wei-Ping Li

## 1. 引言

Candelas, dela Ossa, Green, 和 Parkes 的奠基性论文 [COGP] 在镜像对称和Gromov-Witten (GW) 理论的发展中起着根本作用。自论文 [COGP] 问世以来，理解和计算 P^4 中五重体卡拉比-雅乌 (CY) 三重体的 Gromov-Witten 不变量一直是关键研究课题之一。在数学方面，完备阻碍理论和虚循环理论由 J. Li 和 G. Tian 在 [LT1] 中建立，并由 K. Behrend 和 B. Fantechi 在 [BF] 中建立。这些理论在 [B] 和 [LT1] 中被用来定义代数几何中的 Gromov-Witten 不变量。

CY 五重体卡拉比-雅乌三重体的 GW 不变量计算始于 Kontsevich 的论文 [K]，他在其中提出考虑 P^4 上的托鲁斯作用，该作用利用托鲁斯定位（参见 [GP99]）诱导出稳态映射到五重体的模空间上的托鲁斯作用，并利用阻碍层是丛这一事实。该提议由 Givental 在 [G] 和 Lian-Liu-Yau 在 [LLY] 中成功实施，用于计算五重体及许多更一般的 CY 多重体的属零 GW 不变量。当该方法推进到属一计算时，会遇到一些严重困难。困难之一是阻碍层未能成为向量丛。Zinger 通过在 [Z1] 中定义约化属一 Gromov-Witten 不变量克服了这一困难。在 [VZ] 中，Vakil 和 Zinger 使用爆破来消除幽灵分量和锥的奇异性，以得到一个向量丛。约化属一 GW 不变量与原始 GW 不变量之间的关系由 Zinger 在 [Z1] 中建立。J. Li 和 Zinger 在 [LZ] 中。卡拉比-雅乌超曲面的属一 Gromov-Witten 不变量最终由 Zinger 在 [Z2] 中计算。

在物理方面，高属 GW 不变量的结构有了更多进展。Bershadsky, Cecotti, Ooguri, 和 Vafa 在 [BCOV] 中建立了 Feynman 图求和法则；Yamaguchi 和 Yau 在 [YY] 中为 GW 势函数 F_g 提出了有限生成猜想，这意味着 F_g 的收敛性。

最近，为研究模问题开发了几种新技术。一种是 Kiem 和 J. Li 在 [KL13] 中的余截定位方法，另一种是 Chang 和 J. Li 在 [CL] 中的 GW 不变量 P 场诠释。

部分得到香港研资局 GRF16301515 和 GRF 16303518 资助。

这两种方法的结合为 GW 不变量提供了新的诠释，并为由 Fan, Jarvis, 和 Ruan 在 **[JR1]** 中开发的 Fan-Jarvis-Ruan-Witten (FJRW) 不变量提供了新的代数几何定义。这种新诠释使我们能够建立一个称为混合旋转-p (MSP) 场的几何平台，连接五重体卡拉比-雅乌三重体的 GW 不变量与五次多项式的 FJRW 不变量。这个新的模栈可以帮助我们更好地理解高属 GW 不变量，从而在数学上建立 BCOV Feynman 图求和法则，并求解 Yamaguchi-Yau 有限生成猜想和 Yamaguchi-Yau 函数方程。

在本文中，我们将在 §1 中梳理阻碍理论的一些基础。我们将在 §2 中涉及通过内在法范锥定义虚循环的一些内容。我们将在 §3 中讨论余截定位方法，并在 §4 中讨论 p 场方法。

我们将花更多时间使用一个简单例子来解释关键概念和定理，其中我们有一个在光滑品种 \(W\) 上的向量丛 \(E\)，带有一个截面 \(s\)，使得我们感兴趣的空间是 \(s\) 的零点集 \(s^{-1}(0)\)。尽管我们研究的模问题通常是栈，但我们仅针对方案讨论基本例子和关键引理，目的是专注于基本要素。例如，我们将详细讨论法范锥，因为我们将在计算中多次使用它。我们将详细讨论基本例子的阻碍理论，并仔细证明余截定位的关键引理，以便读者能够理解余截定位为什么以及如何工作。

对于变形-阻碍理论和虚循环，可以阅读论文 **[LT1]**、**[BF]** 和综述论文 **[LT2]**。也可以阅读 Hartshorne 的书 **[H]** 中关于变形-阻碍理论的部分。对于余切复形和栈，可以阅读书 **[Ill71]** 和 Stacks工程。

## 2. 虚循环、阻碍理论（局部）和法范锥

我们从一个简单例子开始。我们将使用这个例子来说明各个部分中的关键思想。

### 2.1. 基本例子。

例 2.1. 设 \(E\) 是秩为 \(r\) 的向量丛，底空间为光滑射影 \(m\) 维品种 \(W\)，投影映射为 \(\pi: E \to W\)；设 \(s\) 是该丛的一个截面，并设 \(X = s^{-1}(0)\) 为截面 \(s\) 的零点集。我们希望对 \(X\) 的“基本类”，或者更确切地说 \(X\) 的“虚循环”，给出一个“正确”的定义，记作 \([X]^{vir}\)。“正确”一词的意思是，在一般情况下基本类就是 \(X\) 本身，并且在截面 \(s\) 变化下保持不变。

当截面 \(s\) 与 \(E\) 的零截面横交时，\(X\) 的基本类在 Chow 群 \(A_{m-r}(W)\) 中由 \(X\) 本身表示，即 \([X]^{vir} = [X] \in A_{m-r}(W)\)。

显然，根据特征类的性质，\(E\) 的欧勒类 \(c(E)\) 是基本类 \([X]\)，其中 \(c(E) \in A^r(W) = A_{m-r}(W)\)。

对于一般情况，当 \(s\) 与 \(E\) 的零截面不横交时，我们看到 \(X\) 的维度可能大于 \(m - r\)，或者即使 \(X\) 的维度为 \(m - r\)，\(X\) 也可能具有非约化方案结构。我们如何定义 \([X]^{vir}\)？





The definition should at least include the transversal case as a special case, and we require that $[X]^{\text{vir}}$ remains the same as a class in $A_{m-r}(W)$ when we vary the section $s$. This requirement forces $[X]^{\text{vir}}$ to be the Euler class $e(E)$ of $E$, in other words,

$$
[X]^{\text{vir}} = e(E) \in A_{m-r}(W).
$$

In many situations, such as defining invariants via moduli spaces, it is better to have $[X]^{\text{vir}} \in A_{m-r}(X)$. Based on previous discussions, we should look at a class $[X]^{\text{vir}} \in A_{m-r}(X)$ such that

$$
\iota_*[X]^{\text{vir}} = e(E) \in A_{m-r}(W),
$$

where \(\iota: X \to W\) denotes the natural inclusion map. The way to do it is to use the localized Euler class (see [F]). Let's discuss briefly the definition, and one can consult Fulton's book [F] for a more precise and in-depth explanation.

Because $X$ is a closed subscheme of $W$, it has an ideal sheaf $\mathcal{I}_X$. The normal cone of $X$ in $W$ is defined by

$$
C_{X \subset W} = \text{Spec} \left( \bigoplus_{n=0}^\infty \frac{\mathcal{I}_X^n}{\mathcal{I}_X^{n+1}} \right).
$$

When $X$ is smooth, the normal cone is the normal bundle

$$
N_{X \subset W} = \text{Spec} \left( \bigoplus_{n=0}^\infty \text{Sym}^n \frac{\mathcal{I}_X}{\mathcal{I}_X^2} \right).
$$

The normal cone \(C_{X \subset W}\) is a subcone of \(E|_X\). Let

$$
s_E: X \to E|_X
$$

be the zero section of \(E\). Consider the Gysin map

$$
s_E^!: A_*(E|_X) \cong A_{*-r}(X).
$$

We define the localized Euler class

$$
e_{\text{loc}}(E, s) = s^!(C_{X \subset W}) \in A_{m-r}(X).
$$

Now we define the virtual cycle of \(X\) to be

$$
[X]^{\text{vir}} := e_{\text{loc}}(E, s).
$$

Now, \(\iota_*(e_{\text{loc}}(E, s))\) is a class in \(A_{m-r}(W)\). By our previous requirement of virtual cycles, we should have

$$
\iota_*(e_{\text{loc}}(E, s)) = e(E).
$$

This is indeed the case from Prop. 14.1 (a) in [F].

## 2.2. Normal cones.

We discuss in detail the concept of normal cones. The explicit expression of normal cones can help us to understand the cosection localization in a later section.

Let's look at MacPherson's graph construction of the normal cone. With the same setup as the previous subsection, consider the following injective map

(2.1)
$$
W \times \mathbb{C}^* \to \mathbb{P}(E \oplus \mathbb{C}_W) \times \mathbb{C},
$$
$$
(x, t) \mapsto ([\kappa(x), t\iota, t]),
$$

where \(C_W = W \times \mathbb{C}\), and recall that \(s\) is a section of \(E\). Under the identification

$$
\mathbb{P}(E \oplus C_W)|_{(t \neq 0)} \times \mathbb{C} \cong E \times \mathbb{C},
$$

the map (2.1) can be rewritten as

$$
W \times \mathbb{C}^* \to E \times \mathbb{C}, \quad (x, t) \to (t^{-1}s(x), t).
$$

We blow up \(W \times \mathbb{C}\) along \(X \times 0\) to get \(\widetilde{W \times \mathbb{C}}\) and obtain a morphism

(2.2)
$$
\widetilde{W \times \mathbb{C}} \to \mathbb{P}(E \oplus C_W) \times \mathbb{C}.
$$

The closure of the image of \(W \times \mathbb{C}^*\) in \(\mathbb{P}(E \oplus C_W) \times \mathbb{C}\) is the image of the morphism (2.2). Let \(\widetilde{W}\) be the strict transform of \(W \times 0\) in \(\widetilde{W \times \mathbb{C}}\), which is also the blowup of \(W\) along \(X\). Define

$$
M^0_{X/W} := \widetilde{W \times \mathbb{C}} - \widetilde{W} \to \mathbb{P}(E \oplus C_W) \times \mathbb{C}.
$$

Let \(\rho: M^0_{X/W} \to \mathbb{C}\) be the natural projection map. Then the fiber \(\rho^{-1}(t)\) is \(W\) for \(t \neq 0\), and we have the trivial embedding

$$
X \times \mathbb{C}^* \hookrightarrow W \times \mathbb{C}^*,
$$

since the blowup only changes the central fiber.

On the other hand, \(\rho^{-1}(0) = C_{X \subset W}\) is exactly the normal cone of \(X\) in \(W\) with \(X\) embedded in the cone \(C_{X \subset W}\) as the zero section. Therefore, the map

$$
X \times \mathbb{C} \to M^0_{X/W}
$$

gives the deformation of the embedding of \(X\) in \(W\) to the embedding of \(X\) in the normal cone \(C_{X \subset W}\) as the zero section. We call \(M^0_{X/W}\) the space of the deformation of \(W\) to the normal cone \(C_{X \subset W}\).

To understand the construction better and see why \(\rho^{-1}(0)\) is exactly the normal cone \(C_{X \subset W}\) of \(X\) in \(W\), we can look at the local model following [**F**].

Let \(W = \text{Spec}B\), let \(E = \mathbb{C}_{W|W}^r\), let \(s = (f_1, \dots, f_r)\), and \(I = (f_1, \dots, f_r) \subset B\) be the ideal of \(X\). The blowup and the map (2.2) can be described by

$$
\text{Proj} \bigoplus_{n=0}^\infty (I, t)^n \to \text{Proj}(B[x_1, \dots, x_r, T]) \times \mathbb{C}.
$$

Algebraically, it can be described by

$$
B[x_1, \dots, x_r, T] \otimes \mathbb{C}[t] \to S^\bullet := \bigoplus_{n=0}^\infty (I, t)^n,
$$

$$
x_i \to f_i, \quad T \to t,
$$

$$
t \to t.
$$

Let \(S^n\) be the group of degree \(n\) homogeneous elements in \(S^\bullet\):

$$
S^n = (I, t)^n = I^n + I^{n-1}t + \dots + It^{n-1} + Bt^n + Bt^{n+1} + \dots
$$

Away from the infinity, we have

$$
(S^\bullet)_{(t)} = \dots \oplus I^{-1}t^{-n} \oplus \dots \oplus It^{-1} \oplus B \oplus Bt \oplus \dots
$$

Geometrically, \((S^\bullet)_{(t)}\) is the coordinate ring of \(M^0_{X/W}\); equivalently, we have

$$
\text{Spec}((S^\bullet)_{(t)}) = M^0_{X/W}.
$$

Restricting to the fiber $t=0$, we obtain a surjective map

$$
B[x_1, \dots, x_r, T]_{(T)} \otimes \frac{\mathbb{C}[t]}{(t)} \to \frac{(S^\bullet)_{(t)}}{(t)(S^\bullet)_{(t)}} = \bigoplus_n \frac{I^n}{I^{n+1}} t^{-n},
$$

which induces the homomorphisms

$$
B\left[\frac{x_1}{T}, \dots, \frac{x_r}{T}\right] \to B\left[\frac{x_1}{T}, \dots, \frac{x_r}{T}\right] \to \bigoplus_n \frac{I^n}{I^{n+1}} t^{-n} = \bigoplus_n \frac{I^n}{I^{n+1}}, \quad \frac{x_i}{T} \to \frac{f_i}{t}.
$$

Back to spaces, we get the embeddings

$$
C_{X \subset W} = \text{Spec} \left( \bigoplus_n \frac{I^n}{I^{n+1}} \right) \to E|_X \to E.
$$

Now we see that $\rho^{-1}(0)$ is the normal cone $C_{X \subset W}$, which is a subcone of $E|_X$.

## 2.3. Obstruction theory.

Consider the Example in §2.1: the set $X \subset W$ is given by the zero locus $s^{-1}(0)$ of a nonzero section $s$ of a rank-$r$ vector bundle $\pi: E \to W$. In this case, $X$ can also be written as the zero locus of $(s, 0): W \to E \oplus \mathbb{C}_W$. Clearly,

$$
e(E \oplus \mathbb{C}_W) \neq e(E).
$$

Thus, the virtual cycle $[X]^{\text{vir}}$ depends on how $X$ is defined. The obstruction theory provides a venue for a correct definition of the virtual cycle. We can look at the basic example again to get ideas of how the obstruction theory works.

### EXAMPLE 2.2.

Consider the local case where $W = \text{Spec}B$, $B = \mathbb{C}[x_1, \dots, x_m]$, $E = \mathbb{C}_W^{\oplus r}$, $s(x) = (f_1(x), \dots, f_r(x))$, $I = (f_1, \dots, f_r)$, and $X = \text{Spec}(B/I)$, which is the zero locus of the section $s$. Assume, without loss of generality, $s(\vec{0}) = 0$. Consider an exact sequence

$$
0 \to J \to A' \to A \to 0,
$$

where $A, A'$ are artinian rings and $J \cdot m_{A'} = 0$ for the maximal ideal $m_{A'}$ of $A'$. Here, we have $A'/m_{A'} \cong \mathbb{C} \cong A/m_A$. Let $p$ be the point of $\text{Spec}A$ corresponding to the maximal ideal $m_A$ and let $p'$ be the point of $\text{Spec}A'$ corresponding to the maximal ideal $m_{A'}$. Consider the following problem of extensions. Given the maps below:

$$
(\text{Spec}A, p) \xrightarrow{\Phi} (X, \vec{0}) \quad \downarrow \iota \quad (\text{Spec}A', p'),
$$

where \(\iota\) is the closed immersion, there is a map \(\Phi'\) from \(\text{Spec}A'\) to \(X\) extending the map \(\Phi\)? Writing in the algebraic setup, we obtain the extension problem of, given a map \(\varphi\), finding a map \(\varphi_{A'}\) from \(B/I\) to \(A'\) to make the diagram commutative:

![](img/7f7c40051ee673381f85912431adc094_82_0.png)

Since \( W \) is smooth, or since \( B \) is a free polynomial ring, the map

$$
B \to B/I \to A
$$

can be lifted to the map \(\bar{\varphi}: B \to A'\). Specifically, we choose \( x'_i \in A' \) such that \(\pi(x'_i) = \varphi([x_i]) \in A\), where \( [x_i] \in B/I \) is the image of \( x_i \in B \). Then \( x'_i \in m_{A'} \). Define the map \(\tilde{\varphi}\) by letting \(\tilde{\varphi}(x_i) = x'_i\). We remark that for a different choice \(\bar{x}'_i\), we have \(\bar{x}'_i - x'_i \in J\). We also have

$$
\pi(f_i(\bar{x}')) = f_i(\pi(x'_1), \dots, \pi(x'_m)) = \varphi(f_i(x_1, \dots, x_m) \mod I) = 0.
$$

Thus, we have \( f_i(x'_1, \dots, x'_m) \in J \).

For simplicity, we let \(\bar{x}' = (x'_1, \dots, x'_m)\). We want to see if we can find a map \(\varphi_{A'}\) making the following diagram commutative:

![](img/7f7c40051ee673381f85912431adc094_82_1.png)

It is easy to see that, if

(2.3)
$$
f_i(x'_1, \dots, x'_m) = 0 \quad \text{for all } i,
$$

then \(\tilde{\varphi}\) will send the ideal \( I \) to zero. Thus, we get the induced map \(\varphi_{A'}\). However, (2.3) may not hold. Since there is some freedom to choose \( x'_i \), the remedy is to change the map \(\tilde{\varphi}\) to \(\tilde{\varphi}_\delta\) by changing the choice of \( x'_i \); that is, we change \( x'_i \) to \( x'_i + \delta_i \) for \( \delta_i \in J \). Thus, we hope to define the map

$$
\tilde{\varphi}_\delta(x_i) := x'_i + \delta_i, \quad \delta_i \in J
$$

such that for all \( i \), we have

(2.4)
$$
f_i(x'_1 + \delta_1, \dots, x'_m + \delta_m) = 0.
$$

Notice that, by the Taylor expansion, we have

$$
f_i(x'_1 + \delta_1, \dots, x'_m + \delta_m) = f_i(x'_1, \dots, x'_m) + \sum_{j=1}^m \frac{\partial f_i}{\partial x_j}(x'_1, \dots, x'_m)\delta_j,
$$

since \(\delta_k \cdot \delta_k \in J^2 \subset J \cdot m_{A'} = 0\). Therefore, a map \(\tilde{\varphi}_\delta\) satisfying the property (2.4) exists if we can find \(\delta_1, \dots, \delta_m \in J\) such that

(2.5)
$$
\sum_{j=1}^m \frac{\partial f_i}{\partial x_j}(x'_1, \dots, x'_m)\delta_j = -f_i(x'_1, \dots, x'_m) \in J \quad \text{for all } i.
$$





请注意，对于任意 $g \in \mathbb{C}[x_1, ..., x_m]$，根据泰勒展开，我们有

$g(x'_1, ..., x'_m) = g(\vec{0}) + \sum_{j=1}^m \frac{\partial g}{\partial x_j}(\vec{0})x'_j + \text{高阶项},$

$g(x'_1, ..., x'_m) \cdot \delta_i = g(\vec{0})\delta_i + \sum_{j=1}^m \frac{\partial g}{\partial x_j}(\vec{0})x'_j\delta_i + \delta_i \cdot (\text{高阶项})$

$= g(\vec{0})\delta_i, \text{ 因为 } x'_j \delta_i \in m_{A'} \cdot J = 0.$

因此，(2.5) 等价于以下方程：

(2.6) $\sum_{j=1}^m \frac{\partial f_i}{\partial x_j}(\vec{0})\delta_j = -f_i(x'_1, ..., x'_m) \in J \text{ 对所有 } i.$

令 $ds|_{\vec{0}}$ 表示线性变换

$$
\begin{pmatrix} \frac{\partial f_1}{\partial x_1}(\vec{0}) & \cdots & \frac{\partial f_1}{\partial x_m}(\vec{0}) \\ \vdots & \vdots & \vdots \\ \frac{\partial f_r}{\partial x_1}(\vec{0}) & \cdots & \frac{\partial f_r}{\partial x_m}(\vec{0}) \end{pmatrix} \cdot \begin{pmatrix} \delta_1 \\ \vdots \\ \delta_m \end{pmatrix} = \begin{pmatrix} \sum_{i=1}^m \frac{\partial f_1}{\partial x_i}(\vec{0})\delta_i \\ \vdots \\ \sum_{i=1}^m \frac{\partial f_r}{\partial x_i}(\vec{0})\delta_i \end{pmatrix} .
$$

带有未知数 $\delta_i$ 的线性系统 (2.6) 并不总是有解。我们可以用以下方式表述这个问题：线性系统 (2.6) 有解当且仅当

$$
\begin{bmatrix} (-f_1(\vec{x}')) \\ \vdots \\ (-f_r(\vec{x}')) \end{bmatrix} = 0 \in \text{Coker}(ds|_{\vec{0}}: T_W|_{\vec{0}} \to E|_{\vec{0}}) \otimes J.
$$

自然地，我们可以定义所谓的阻塞类为

(2.7) $\text{ob}(A', J, \varphi) = \begin{bmatrix} (-f_1(\vec{x}')) \\ \vdots \\ (-f_r(\vec{x}')) \end{bmatrix} \in \text{Coker}(ds|_{\vec{0}}: T_W|_{\vec{0}} \to E|_{\vec{0}}) \otimes J.$

与上面的论证类似，ob$(A', J, \varphi)$ 不依赖于 $x'$ 的选择。

上面的计算告诉我们，阻塞的概念刻画了提升问题

$\text{ob}(A', J, \varphi) = 0$

当且仅当 (2.6) 有解，当且仅当 (2.4) 有解，当且仅当 $\varphi_{A'}$ 存在。

我们还知道更多。如果 ob$(A', J, \varphi) = 0$，则可能的提升 $\varphi_{A'}$ 的集合非自然地与 Ker$(ds|_{\vec{0}})$ 识别，更准确地说，是一个 Ker$(ds|_{\vec{0}})$-扭子。

现在我们可以给出阻塞理论的定义。

### 定义 2.3.

令 $(X, p)$ 为一个指向空间。令 $A$ 为一个阿丁环，令 $I \subset A$ 为满足 $I \cdot m_A = 0$ 的理想，并令 $\varphi$ 为形态 $\phi: \text{Spec } A/I \to X$，使得 $\varphi(0) = p$，其中 $0$ 是 $\text{Spec } A/I$ 对应极大理想 $m_A$ 的闭点。$(X, p)$ 在有限维复向量空间 $V$ 上的阻塞理论是将一个类 $\text{ob}(A, I, \phi) \in V \otimes I$ 关联到上述每个三元组 $(A, I, \phi)$ 的对应关系，使得

- (1) $\text{ob}(A, I, \phi) = 0$ 当且仅当存在 $\phi$ 的扩展 $\tilde{\phi}: \text{Spec } A \to X$；
- (2) $\text{ob}(A, I, \phi)$ 满足基变换性质。

在示例 2.2 中，我们看到 $(X, \tilde{X})$ 有一个在向量空间 $\text{Coker}(ds|_l)$ 上的阻塞理论。

阻塞理论为何能导出虚循环的正确定义？

令 $(X, p)$ 为带有向量空间 $V$ 中阻塞理论的指向空间。令 $\hat{X}$ 为 $X$ 在 $p$ 处的形式完成，并令 $n = \dim T_p X$。取余切空间 $T_p^* X$ 的一组基 $\{z_1, ..., z_n\}$。Kuranishi 的构造给出一对 $(l, \phi)$：

```
l: \hat{X} \to \hat{W} = \text{Spec } \mathbb{C}[[z_1, ..., z_n]], \quad \Phi: \hat{W} \to V
```

使得 $\hat{X}$ 是 $\Phi$ 的零点集。如果我们定义一个截面

```
s(z_1, ..., z_n) = ((z_1, ..., z_n), \Phi(z_1, ..., z_n)) \in \hat{W} \times V
```

作为 $\hat{W}$ 上向量丛 $\hat{W} \times V$ 的一个截面，那么通过截面 $s$ 定义的（如示例 2.2 所讨论的）阻塞理论与给定的阻塞理论一致。因此，我们可以使用局部欧拉类来定义 $(X, p)$ 的虚循环。由于我们仅使用 Kuranishi 方法来阐释带有阻塞理论的空间 $X$ 作为向量丛截面零点集的几何实现，并且不会用它来定义虚循环，因此我们不会详细讨论它。

然而，定义 2.3 和 Kuranishi 方法本质上都是局部的，即我们只考虑 $X$ 在 $p$ 处的局部环。为了获得全局处理，我们需要如下定义的完美阻塞理论：

### 定义 2.4.

方案 $X$ 的完美阻塞理论由 $D^b(X)$ 中的一个完美复形 $T^{\bullet}: [T^0 \to T^1]$ 给出，使得对于任何三元组 $(A, I, \phi)$，其中 $A$ 是一个复代数，$I \subset A$ 是满足 $I^2 = 0$ 的理想，且 $\phi: \text{Spec } A/I \to X$ 是一个形态，存在 $\text{ob}(A, I, \phi) \in h^1(T^{\bullet} \otimes_{\mathcal{O}_X} I)$，使得

- (1) $\text{ob}(A, I, \phi) = 0$ 当且仅当存在 $\phi$ 的扩展 $\tilde{\phi}: \text{Spec } A \to X$；
- (2) 如果 $\text{ob}(A, I, \phi) = 0$，则所有扩展 $\tilde{\phi}$ 的空间由 $h^0(T^{\bullet} \otimes_{\mathcal{O}_X} I)$ 参数化；
- (3) $\text{ob}(A, I, \phi)$ 满足某些基变换性质。

完美复形是局部准同构于有限秩局部自由层有界复形的复形。对于定义中的完美复形 $T^{\bullet}: [T^0 \to T^1]$，本质上我们可以局部用有限秩局部自由层复形 $[E^0 \to E^1]$ 替换 $[T^0 \to T^1]$，并将 $h^1(T^{\bullet} \otimes_{\mathcal{O}_X} I)$ 替换为形态 $E^0 \otimes_{\mathcal{O}_X} I \to E^1 \otimes_{\mathcal{O}_X} I$ 的核和余核，分别对应 $i=0,1$。

在示例 2.2 中，我们看到 $X = s^{-1}(0)$ 具有一个完美阻塞理论。完美复形可以选为

```
T^{\bullet}: [\Omega^1_{\hat{W}}|_X \xrightarrow{ds} E_X|_X].
```

它通过示例 2.2 中的计算给出一个阻塞理论。

在下一节中，我们将讨论如何定义带有完美阻塞理论的 $X$ 的虚循环。

## 3. 通过内在法态锥的虚循环（全局）

从上一节的讨论中我们看到，带有在向量空间 $V$ 上系数的阻塞理论的指向空间 $(X, p)$，至少在形式上可以写成更大光滑空间上向量丛截面的零点集。这样的 $X$ 具有如前一节定义的基本类。然而，由于 Kuranishi 方法是局部的，因此法态锥也是局部的，将这些法态锥粘合是一个难题，该问题由 J. Li 和 G. Tian 在 [LT1] 中解决。另一方面，给定一个方案 $X$，在导出范畴 $D(\mathcal{O}_{X_{cl}})$ 中存在一个复形 $\mathbb{L}^\bullet_X$，它是 $X$ 的 Kähler 微分层的推广。$X$ 的变形-阻塞理论可以通过余切复形来理解和表述（参见 §10 in [H]）。在 [BF] 中，K. Behrend 和 B. Fantechi 使用余切复形为配备完美阻塞理论的 $X$ 定义了内在法态锥。此外，在完美阻塞理论满足温和条件下，可以定义虚循环 $[X]^{vir}$，换句话说，就是 $X$ 的基本类。

在本节中，我们遵循 [BF] 的方法来定义虚循环。因此，我们详细讨论余切复形 $\mathbb{L}^\bullet$ 及其截断 $\mathbb{L}^{\bullet \ge -2}$。我们简要陈述通过余切复形的阻塞理论的设置和结果。最后，我们介绍内在法态锥及通过内在法态锥构造虚循环。

### 3.1. 余切复形。

给定一个光滑非奇异品种 $X$，$X$ 的切触丛 $T_X$，或者说其对偶 $T_X^*$，包含关于 $X$ 的大量重要几何信息。当 $X$ 不是光滑时，切触丛 $T_X^*$ 被 Kähler 微分层 $\Omega_X$ 所取代。对于方案的形态 $f: X \to Y$，我们在 $X$ 上有相对 Kähler 微分层 $\Omega_{X/Y}$。相对 Kähler 微分层满足以下性质：对于方案的形态，

```
\(X \xrightarrow{f} Y \xrightarrow{g} Z,\)
```

我们有一个精确序列

```
(3.1) 
\(f^* \Omega_{Y/Z} \to \Omega_{X/Z} \to \Omega_{X/Y} \to 0.\)
```

正如 $\Omega_X$ 在 $X$ 不是非奇异时不是局部自由的一样，精确序列 (3.1) 中最左边的映射一般来说不是单射，因此该精确序列不是短精确序列。解决 (3.1) 不是短精确序列这一问题的一种方法是将我们的视野扩展到导出范畴。相对 Kähler 微分层 $\Omega_{X/Y}$ 被余切复形 $\mathbb{L}^\bullet_{X/Y} \in D(\mathcal{O}_{X_{cl}})$ 所取代，精确序列 (3.1) 被杰出三角形所取代

```
(3.2) 
\(Lf^* L^\bullet_{Y/Z} \to \mathbb{L}^\bullet_{X/Z} \to \mathbb{L}^\bullet_{X/Y} \to Lf^* L^\bullet_{Z/Y}[1].\)
```

在某些温和条件下，$\mathbb{L}^\bullet_{X/Y}$ 可以由一个复形表示

```
\(\dots L^{-3} \to L^{-2} \to L^{-1} \to L^0,\)
```

使得 $H^0(\mathbb{L}^\bullet_{X/Y}) = \Omega_{X/Y}$。当形态 $f: X \to Y$ 是光滑时，

```
\(\mathbb{L}^\bullet_{X/Y} = \Omega_{X/Y}.\)
```





余切复形在基变换下是稳定的。对于笛卡尔图

\[
\begin{array}{ccc}
X' & \longrightarrow & X \\
\downarrow & & \downarrow \\
Y' & \longrightarrow & Y,
\end{array}
\]

我们有 \(Lu^* \mathbb{L}_{X/Y}^\cdot = \mathbb{L}_{X'/Y'}^\cdot\)。

我们如何理解余切复形？事实上，对于下一小节中的变形-阻碍理论，我们不需要余切复形的所有信息；相反，我们只需要一个截断部分：\(\mathbb{L}^{\ge -1}\)。Lichtenbaum-Schlessinger 复形为 \(\mathbb{L}^{\ge -1}\) 提供了显式描述。

让我们在局部设置中描述它 [见 [**H**]]。设 \(A \to B\) 为环的同态。选择一个多项式环 \(R = A[x]\)，其中 \(x = \{x_\alpha\}\) 是一组自由变量，使得 \(B\) 作为 \(A\)-代数是 \(R\) 的商环。设 \(I\) 为 \(R \to B\) 的核，设 \(F\) 为带有满射 \(j: F \to I\) 的自由 \(R\)-模，并设 \(Q\) 为映射 \(j\) 的核：

\(0 \to I \to R \to B \to 0, \quad 0 \to Q \to F \xrightarrow{j} I \to 0.\)

设 \(F_0\) 为由 \(a, b \in F\) 中的 \(j(a)b - j(b)a\) 生成的 \(F\) 的子模。由于 \(j(F_0) = 0\)，我们有 \(F_0 \subset Q\)。定义 \(L_0 = \Omega_{R/A} \otimes_R B\)，令 \(L_1 = F \otimes_R B = F/IF\)，并令 \(L_2 = Q/F_0\)。设 \(d^{-2}: L_2 \to L_1\) 为由映射 \(Q \to F\) 诱导的映射，并设 \(d^{-1}: L_1 \to L_0\) 为由 \(j\) 诱导的映射 \(L_1 = F/IF \to I/I^2\) 与微分 \(I/I^2 \to \Omega_{R/A} \otimes_R B = L_0\) 的复合。则 \(d^{-1} \circ d^{-2} = 0\)，因此我们得到一个复形

\(L^\bullet: L_2 \to L_1 \to L_0.\)

可以通过令 \(L^{-i} = L_i\) 来使用共体学下标。我们使用 \(L_i\) 是为了遵循 [**H**] 中的记法。

我们可以验证所有模 \(L_i\) 都是 \(B\)-模，且所有映射都是 \(B\)-模的同态。

在 \(L^\bullet\) 的构造中，\(R\)、\(F\) 和映射 \(j\) 的不同选择会给出不同的 \(L^\bullet\)。然而，对于任何 \(B\)-模 \(M\)，对于所有 \(i\)，控制变形和阻碍的群 \(h^i(\text{Hom}_B(L^\bullet, M))\) 与 \(R\)、\(F\) 和 \(j\) 的选择无关（参见 [**H**] 中的 §33）。

如果我们令 \(X = \text{Spec}(B)\)、\(Y = \text{Spec} A\)，并且形态 \(X \to Y\) 由同态 \(A \to B\) 诱导，那么 \(\mathbb{L}_{X/Y}^\cdot\) 与 \(L^\bullet\) 同构。

例 3.1. 设 \(A \to B\) 为满射。我们可以取 \(R = A\)，因此 \(L_0 = 0\)。将精确序列

\(0 \to Q \to F \to I \to 0\)

与 \(B\) 张量，我们得到一个精确序列

\(Q \otimes_A B \to F \otimes_A B \to I/I^2 \to 0.\)

由于映射 \(Q \otimes_A B \to F \otimes_A B\) 可以分解为通过满射 \(Q \otimes_A B \to Q/F_0\)，我们得到一个精确序列

\(L_2 \xrightarrow{d^{-2}} L_1 \to I/I^2 \to 0.\)

因此 \(\text{Coker}(d^{-2}) = I/I^2\)。

对于方案的闭浸入 \( Z \hookrightarrow X\)，上述讨论是其局部版本。设 \(\mathcal{I}\) 为 \(Z\) 在 \(X\) 中的理想层。根据上述讨论，我们有

$$
\mathbb{L}^\bullet_{Z/X}^{-1} = [\text{Coker}(d^{-2}) \to L^0] = \mathcal{I}/\mathcal{I}^2[1].
$$

例 3.2. 设 \(k\) 为一个域。考虑一个有限生成 \(k\)-代数 \(B\) 和环同态 \(A = k \to B\)。设 \(R = k[x_1, \dots, x_n]\) 使得 \(B = R/I\)。对于同态 \(A \to B\)，我们有相应的复形

$$
L_2 \xrightarrow{d^{-2}} L_1 \to L_0,
$$

其中 \(L_0 = \Omega_R \otimes_R B\) 和一个精确序列

$$
Q \otimes_A B \to F \otimes_A B \to I/I^2 \to 0.
$$

因此，\(\text{Coker}(d^{-2}) = I/I^2\)，并且

$$
\mathbb{L}^\bullet_{B/A}^{-1} = [I/I^2 \to \Omega_R \otimes_R B].
$$

因此，对于 \(k\) 上的有限类型仿射方案 \(X\)，设 \(X\) 是光滑仿射方案 \(W\) 的闭子方案。设 \(\mathcal{I}\) 为 \(X\) 在 \(W\) 中的理想层。那么截断余切复形为

$$
\mathbb{L}^\bullet_X^{-1} = [\mathcal{I}/\mathcal{I}^2 \to \Omega_W|_X].
$$

## 3.2. 余切复形与变形-阻碍理论。

设 \(X\) 为一个紧致光滑流形。我们知道 \(H^2(X, T_X)\) 是 \(X\) 上复结构变形的阻碍空间。当 \(H^2(X, T_X) = 0\) 时，复结构模空间的切空间是 \(H^1(X, T_X)\)。因此切触丛 \(T_X\)，或等价地，Kähler 微分层 \(\Omega_X\)，控制着 \(X\) 的变形-阻碍。

当 \(X\) 为奇异时，余切复形 \(\mathbb{L}^\bullet_X\) 控制着 \(X\) 的变形-阻碍（参见 [Ill71]）。

设 \(X\) 为域 \(k\) 上的有限类型方案。设 \(T\) 和 \(\overline{T}\) 为方案，并设 \(T\) 为带有理想层 \(\mathcal{J}\) 的 \(\overline{T}\) 的闭子方案，使得 \(\mathcal{J}^2 = 0\)。考虑将形态 \(g: T \to X\) 提升为形态 \(\bar{g}: \overline{T} \to X\)：

![](img/7f7c40051ee673381f85912431adc094_87_0.png)

根据图中的形态和例 3.1 中的计算，我们得到

- (1) 形态 \(g\) 给出 \(g^*\mathbb{L}^\bullet_X \to \mathbb{L}^\bullet_T\)。
- (2) 形态 \(T \to \overline{T}\) 给出 \(\mathbb{L}^\bullet_T \to \mathbb{L}^\bullet_{T/\overline{T}}\)。
- (3) 由于 \(\mathcal{J}^2 = 0\)，我们得到 \(\mathbb{L}^\bullet_{T/\overline{T}} \to \mathbb{L}^\bullet_{T/\overline{T}}[-1] = \mathcal{J}[1]\)。

将这三个形态结合起来，我们得到一个形态

$$g^*\mathbb{L}_{\mathbf{X}}^{\bullet} \to \mathcal{J}[1],$$

或者等价地，我们得到

$$\omega(g) \in \text{Hom}(g^*\mathbb{L}_{\mathbf{X}}^{\bullet}, \mathcal{J}[1]) = \text{Ext}^1(g^*\mathbb{L}_{\mathbf{X}}^{\bullet}, \mathcal{J}).$$

我们有以下事实，它们通过 \(X\) 的余切复形对 \(X\) 的阻碍理论进行了处理：

- \(g\) 扩展到 \(\bar{g}: \overline{T} \to X\) 当且仅当 \(\omega(g) = 0\)。
- 如果 \(\omega(g) = 0\)，扩展集合在 \(\text{Hom}(g^*\mathbb{L}_{\mathbf{X}}^{\bullet}, \mathcal{J})\) 下构成一个 torsor。

上述事实可以通过例 2.2 在局部情况下理解。

## 3.3. 内在法向锥。

方案（或一般的 DM 堆栈）的内在法向锥由 Behrend 和 Fantechi 在 [BF] 中引入。设 \(X\) 为域 \(k\) 上的有限类型方案。内在法向锥 \(\mathfrak{C}_{\mathbf{X}}\) 的局部表示如下：设 \(U\) 为带有到 \(X\) 的 étale 态射的 \(k\) 上的有限类型仿射方案，设 \(M\) 为 \(k\) 上的光滑有限类型仿射方案，并设 \(f: U \to M\) 为局部浸入。设 \(\mathcal{I}\) 为 \(U\) 在 \(M\) 中的理想层。考虑形态

$$\mathbb{L}_{\mathbf{X}}^{\bullet}|_U \to \mathbb{L}_{U/M}^{-1} = [\mathcal{I}/\mathcal{I}^2 \to f^*\Omega_M],$$

其对偶为

$$[f^*T_M \to (\mathcal{I}/\mathcal{I}^2)^*] = N_{U|M} \to \mathbb{L}_{\mathbf{X}}^{\bullet}|_U.$$

内在法向锥 \(\mathfrak{C}_{\mathbf{X}|U}\) 是商堆栈 \([C_{U|M}/f^*T_M]\)。注意锥 \(C_{U|M}\) 是向量丛 \(N_{U|M}\) 的子锥，且 \(f^*T_M\) 通过保持锥 \(C_{U|M}\) 的加法作用于 \(N_{U|M}\)。

### 定义 3.3.

形态 \(\phi: \mathbf{E}^{\bullet} \to \mathbb{L}_{\mathbf{X}}^{\bullet}\)，其中 \(\mathbf{E}^{\bullet} \in D(\mathcal{O}_{X_a})\)，被称为完备阻碍理论，如果 \(h^0(\phi)\) 是同构且 \(h^{-1}(\phi)\) 是满射，并且 \(\mathbf{E}^{\bullet}\) 满足以下条件：对于所有 \(i > 0\) 和 \(i \le -2\)，\(h^i(\mathbf{E}^{\bullet}) = 0\)，\(h^i(\mathbf{E}^{\bullet})\) 是连贯的，并且 \(\mathbf{E}^{\bullet}\) 在 étale 局部上准同构于局部自由层。

已证明（[BF] 中的定理 4.5）定义 3.3 等价于定义 2.4。

假设存在 \(\mathbf{F}^{\bullet} = [F^{-1} \to F^0]\)，在 \(D(\mathcal{O}_a)\) 中与 \(\mathbf{E}^{\bullet}\) 同构，其中 \(F^{-1}\) 和 \(F^0\) 是 \(X\) 上的局部自由层。这样的 \(\mathbf{F}^{\bullet}\) 被称为 \(\mathbf{E}^{\bullet}\) 的一个全局分辨率。并非每个 \(\mathbf{E}^{\bullet}\) 都承认全局分辨率。因此，虚类的全局分辨率的存在。

\(\phi\) 诱导一个形态

$$[f^*T_M \to N_{U|M}] \to \mathbb{L}_{\mathbf{X}}^{\bullet} \to \mathbf{E}^{\bullet},$$

该形态诱导一个形态

$$\mathfrak{C}_{\mathbf{X}} \to h^1/h^0(\mathbf{E}^{\bullet\vee}) = [F^{-1\vee}/F^{0\vee}].$$





考虑纤维积

```
C(E^\bullet) -------> F^{-1}V
  |                     |
  v                     v
C_X -------> h^1 h^0(E^{\bullet \vee}) = [F^{-1}V / F^0V].
```

C(E^\bullet) 是 F^{-1}V 的一个子锥。X 相对于阻碍理论 E^\bullet 的虚循环定义为循环 s_{F^{-1}V} C(E^\bullet) \in A_*(X)。

## 4. 余截局部化

方案 X 的阻碍理论的性质导出了由阻碍理论定义的虚循环的性质。当阻碍层（见下文示例）承认到 O_X 的态射时，余截局部化是研究虚循环的一种方法。余截局部化定理指出，若该态射是满射，则虚循环为零；若该态射不是满射，则虚循环支持于该态射不满射的点的子集上。虚循环的这一性质有助于证明 Gromov-Witten 不变量的消失结果，并在 Gromov-Witten 不变量的 p-场处理以及 Fan-Jarvis-Ruan-Witten 不变量中起着根本作用。

### 4.1. 基本示例和关键引理。回到我们的基本示例。

考虑流形 W 上的一个向量丛 E。令 s 为 E 的一个截面，并令 X = s^{-1}(0) 为 s 的零点集。由示例 2.2 可知，X 具有一个完美的阻碍理论

```
[(T_W ds \to E)|_X],
```

其阻碍层为

```
Ob_X := coker(ds_X).
```

假设阻碍层有一个满的余截：

```
Ob_X \to O_X \to 0.
```

因此，我们得到一个满射

```
\bar{\sigma} = \sigma \circ pr: E|_X \to O_X,
```

其中 pr: E|_X \to Ob_X 是自然映射。

以下三个关键引理说明了余截局部化为什么以及如何工作。因此，我们将对前两个引理给出详细证明。

### 引理 4.1. 设设置如上。对于任何函元 \varphi: Spec(k[[\xi]]) \to W，若 \varphi(0) \in X 且 im(\varphi) \not\subset X，则截面 \bar{\sigma} \circ s \circ \varphi \in k[[\xi]] 满足 \bar{\sigma} \circ s \circ \varphi \in \xi \cdot \varphi^* I_X。

### 证明。

我们知道 \varphi^* I_X 是由 s_1 \circ \varphi, ..., s_r \circ \varphi 生成的理想，其中 s = (s_1, ..., s_r) 是在 \varphi(0) 附近 E 的局部平凡化下 s 的局部描述。令 \varphi^* I_X = (\xi^n)。因此，存在一个向量 v \in E|_{\varphi(0)}，使得

```
s \circ \varphi = \xi^n \cdot v + O(\xi^{n+1}).
```

于是我们得到

```
\varphi^* ds = d(s \circ \varphi) = d(\xi^n \cdot v) + O(\xi^n) = n\xi^{n-1} \cdot v d\xi + O(\xi^n).
```

定义 $\overline{\varphi}: \varphi^{-1}(X) = \{\xi^n = 0\} \to X$. 由
\(T_W|_X \xrightarrow{ds} E|_X \xrightarrow{\text{pr}} O_X \to 0\)，
若应用 $\overline{\varphi}^*$，则得到
\(\overline{\varphi}^* T_W |_X \xrightarrow{\overline{\varphi}^* ds} \overline{\varphi}^* E|_X \xrightarrow{\overline{\varphi}^* \text{pr}} \overline{\varphi}^* O_X \to 0\)。
由于 $\text{pr} \circ ds = 0$，我们有
\(\overline{\varphi}^*(\overline{\sigma}) \circ \overline{\varphi}^* ds = \overline{\varphi}^* \sigma \circ \overline{\varphi}^* \text{pr} \circ \overline{\varphi}^* ds = 0\)。
由于 $\overline{\varphi}^* ds = n\xi^{n-1} \cdot vd\xi$，我们有 $\overline{\sigma}(v) = 0$。故
\(\overline{\sigma} \circ s \circ \varphi = O(\xi^{n+1}) \in \xi \cdot \varphi^* I_X\)。

### 引理 4.2. 在相同设置下，我们有 \(C_{X \subset W} \subset \text{Ker}(\overline{\sigma}) \subset E\)。

### 证明。

我们使用在 §2.2 中研究过的正锥的图式构造。我们看到，当 \(t \to 0\) 时，\(C_{X \subset W} \subset E\) 是截面 \(t^{-1} \cdot s \in E\) 的一个特化。回顾一下，
\(\Gamma := \{(t^{-1}s, t) \in E \times \mathbb{C}^*\})，且 \(\Gamma_t = \{t^{-1}s\}\)。
令 \(\overline{\Gamma}\) 为 \(\Gamma\) 在 \(E \times \mathbb{C}\) 中的闭包。则 \(\Gamma_0 \subset E\) 是正锥 \(C_{X \subset W}\)，它是纯维的。令 \(Z\) 为一个不可约分量，并令 \(v \in Z\) 为一个一般元素。选取一条光滑仿射曲线 \((S, 0)\)，其上有一点 \(0\)，以及一个映射
\(\rho: (S, 0) \to (\overline{\Gamma}, v)\)，使得 \(\rho(S/0) \subset \Gamma\)。
定义若干诱导映射
\(\rho_W : S \xrightarrow{\rho} E \times \mathbb{C} \to E \to W\)，与 \(\rho_C : S \xrightarrow{\rho} E \times \mathbb{C} \to \mathbb{C}\)。
映射 \(\rho_W : S \to E \times \mathbb{C} \to E \to W\) 是 \(S\) 在点 \(0\) 处的一个一致化参数。则
\(\rho_C^* t = \xi^n\)
对某些 \(n > 0\) 成立，且我们有
\(t^{-1}s \circ \rho_W = \xi^{-n}s \circ \rho_W : S \to 0 \to E\)。
由于当 \(\xi \to 0\) 时映射趋近于 \(v\)，正如我们所定义的，我们有
\(s \circ \rho_W = v\xi^n + O(\xi^{n+1})\)。
因此，我们得到
\(\overline{\sigma} \circ s \circ \rho_W = \overline{\sigma}(v)\xi^n + O(\xi^{n+1})\)。
假设 \(Z \not\subset \text{Ker}(\overline{\sigma})\)，则 \(v \neq 0\) 且 \(\rho_W^* I_X = (\xi^n)\)。将引理 4.1 应用于 \(\rho_W\)，我们得到
\(\overline{\sigma} \circ s \circ \rho_W \in \xi \cdot \rho_W^* I_X = (\xi^{n+1})\)。
因此，\(\overline{\sigma}(v) = 0\)。

我们还有一个下面的引理，这里不予证明。

### 引理 4.3. 给定向量丛的精确序列
\(0 \to F_1 \xrightarrow{f} F_2 \to F_3 \to 0\)
，令 \(r = \text{rank}F_3\) 且 \(\alpha \in A_* F_1\)。则
\(s^* F_1(\iota_* \alpha) = c_r(F_3) \cap s^* F_1(\alpha)\)。

现在我们可以看到，如果我们有一个阻碍层 \(\mathcal{O}b_X\) 的余截 \(\sigma\)，则由引理 4.2 可知，正锥 \(C_{X \subset W} \subset E|_X\) 实际上包含在更小的集合 \(\text{Ker}(\bar{\sigma})\) 中。我们还有一个精确序列

\(0 \to \text{Ker}(\bar{\sigma}) \to E|_X \xrightarrow{\bar{\sigma}} \mathcal{O}_X \to 0.\)

应用引理 4.3，我们得到 \(X\) 的虚循环 \([X]^{\text{vir}}\)（定义为 \(s^!_E C_{X \subset W} \in A_*X\)）实际上等于零。

## 4.2. 局部化 Gysin 映射。

现在我们考虑更一般的情况，即从阻碍到 \(\mathcal{O}_X\) 的态射不是满射的。事实上，我们研究一个更一般的情况，即阻碍层有一个 meromorphic 余截。我们说明，我们可以构造一个包含在余截的退化子集中的局部化虚循环，其中余截未定义或不是满射，且其在 \(A_*X\) 中的像是 \(X\) 的虚循环。

令 \(V \to X\) 为一个向量丛。考虑 meromorphic 余截

\(\sigma: V|_U \to \mathcal{O}_X|_U,\)

对于一个开子集 \(U \subset X\)，\(\sigma\) 在其上定义良好且为满射，即，对于一点 \(p \notin U\)，映射 \(\sigma|_p\) 要么未定义，要么不是满射。令

\(\begin{aligned} X(\sigma) &:= X - U, \\ G &:= \text{Ker}\{\sigma|_U: V|_U \to \mathcal{O}_U\} \subset V|_U, \\ V(\sigma) &:= V|_{X(\sigma)} \cup G. \end{aligned}\)

回到我们的基本示例。我们有一个光滑流形 \(W\) 上的秩-\(r\) 向量丛 \(E\)，带有一个截面 \(s\)。令 \(X = s^{-1}(0)\) 为 \(s\) 的零点集，并令 \(V = E|_X\)。我们知道正锥 \(C_{X \subset W}\) 包含在 \(V\) 中。当阻碍层 \(\mathcal{O}b_X\) 有一个 meromorphic 余截 \(\sigma\) 时，由上一小节可知，\(C_{X \subset W}\) 包含在 \(V(\sigma)\) 中。我们定义一个局部化 Gysin 映射

\(s^!_{E, \sigma}: A_*V(\sigma) \to A_*X(\sigma)\)

如下。

对于一个类 \(B \in Z_d(V(\sigma))\)，若 \(B \subset V|_{X(\sigma)}\)，我们定义

\(s^!_{E, \sigma} := s^!_{V|_{X(\sigma)}}(B);\)

若 \(B \cap U \neq \emptyset\)，取一个从品种 \(M\) 到 \(X\) 的正态射 \(\rho\)，使得 \(\rho^*\sigma\) 扩展为一个满射

\(\bar{\sigma}: \bar{V}: = \rho^*V \to \mathcal{O}_M(D),\)

其中 \(D\) 是 \(M\) 上的一个 Cartier 除子。令

\(\begin{aligned} \rho(\sigma): = \rho|_{\text{Supp}D}: \text{Supp}D & \to X(\sigma), \\ \bar{G}: = \text{Ker}\bar{\sigma} \subset \bar{V}. \end{aligned}\)

令 \(\bar{\rho}: \bar{V} \to V\) 为自然映射。存在 \(\bar{B} \subset \bar{G}\)，使得

\(\bar{\rho}_*([\bar{B}]) = k[B]\)

对某个整数 \(k\)。受引理 4.3 启发，我们定义

\(s^!_{E, \sigma}([B]) = k^{-1}\rho(\sigma)_*([D] \cdot s^!_{\bar{G}}[\bar{B}]) \in A_{d-4}X(\sigma)\)。





在上述定义中，存在多种选择，例如品种 \( M \) 和 \( B \) 的存在，因此，需要验证局部化 Gysin 映射的定义与这些选择无关。如果令

\(\iota: X(\sigma) \to X,\)

为包含映射，则有

\(\iota_*(\iota_{E, \sigma}^! \alpha) = [X]^{vir}.\)

在最一般的情况下，我们有 Kiem-J. Li 的主要定理。

### 定理 4.4.
设 \( X/S \) 为赋有相对完备阻碍理论的 Deligne-Mumford 栈。假设存在一个满态同态 \(\sigma: Ob_X \to \mathcal{O}_U\)，其中 \( U \) 是 \( X \) 的开子集。令 \( X(\sigma) = X - U \) 为 \(\sigma\) 的退化轨迹。则 \( X \) 具有一个局部化虚类

\([X]_{loc}^{vir} \in A_* X(\sigma)\)

使得 \(\iota_*([X]_{loc}^{vir}) = [X]^{vir}\)，其中 \(\iota\) 为包含映射。

在本节和下一节中，使用了相对完备阻碍理论。它只是完备阻碍理论的相对版本。我们不会给出精确定义。然而，我们将在下一节中更详细地看到它。

## 5. p-场及其应用

在本节中，我们简要讨论 H. L. Chang 和 J. Li 在 **[CL]** 工作中关于 \( p \)-场的关键思想，并跳过所有证明。我们解释 \( p \)-场理论的一个应用，即 FJRW 不变量的 \( p \)-场定义。通过引入混合旋-\( p \)-场理论，讨论了 GW 不变量和 FJRW 不变量的 \( p \)-场表述的重要性。

### 5.1. 稳态映射的 \( p \)-场

\(\mathbb{P}^4\):

\(Q = \{w = x_1^5 + \dots + x_5^5 = 0\}.\)

考虑带有 \( p \)-场的到 \(\mathbb{P}^4\) 的属 \( g \) 次数 \( d \) 稳态映射的模量栈：

\(\overline{\mathcal{M}}_g(\mathbb{P}^4, d)^p := \{(C, f, \rho) | [C, f] \in \overline{\mathcal{M}}_g(\mathbb{P}^4, d), \rho \in H^0(\omega_C \otimes f^*\mathcal{O}_{\mathbb{P}^4}(-5))\}.\)

这里 \( f: C \to \mathbb{P}^4 \) 是从属 \( g \) 曲线 \( C \) 到 \(\mathbb{P}^4\) 的次数-\( d \) 稳态映射，\(\rho\) 称为一个 \( p \)-场。我们也可以将模量栈重新表述为

\(\overline{\mathcal{M}}_g(\mathbb{P}^4, d)^p = \{C, \mathcal{L}, \varphi = (\varphi_1, \dots, \varphi_5) \in H^0(\mathcal{L}^{\oplus 5}), \varphi \neq 0, \rho \in H^0(\mathcal{L}^{-5} \otimes \omega_C)\}.\)

令 \(\mathcal{D}_g\) 为带有线丛 \(\mathcal{L}\) 的属 \( g \) 曲线 \( C \) 的栈。令

\(\mathcal{P} := \overline{\mathcal{M}}_g(\mathbb{P}^4, d)^p\)

为求简。我们有一个自然映射 \(\mathcal{P} \to \mathcal{D}_g\)，通过遗忘截面 \( \varphi \) 和 \( \rho \)。

令 \( \mathcal{C} \) 为在 \( \mathcal{P} \) 上的普适曲线，带有到 \( \mathcal{P} \) 的投影 \( \pi_\mathcal{P} \)，并令 \( \mathcal{L}_\mathcal{P} \) 为在 \( \mathcal{C} \) 上的普适线丛。我们可以为 \( \mathcal{P}/\mathcal{D}_g \) 写出一个相对完备阻碍理论。

(5.1) \(L^*_{\mathcal{P}/\mathcal{D}_g} \to R^*\pi_*\mathcal{P}_* (\mathcal{L}_\mathcal{P}^{\oplus 5} \oplus \mathcal{L}_\mathcal{P}^{-5} \otimes \omega_{\mathcal{C}/\mathcal{P}}).\)

相对阻碍层为

(5.2) \(Ob_{\mathcal{P}/\mathcal{D}_g} = R^1\pi_*\mathcal{P}_* (\mathcal{L}_\mathcal{P}^{\oplus 5} \oplus \mathcal{L}_\mathcal{P}^{-5} \otimes \omega_{\mathcal{C}/\mathcal{P}}).\)

最重要的观察是 \(Ob_{\mathcal{P}/\mathcal{D}_g}\) 具有一个余截 \(\sigma\)。它按纤维定义如下：给定一点 \(\xi = (C, \mathcal{L}, \varphi, \rho) \in \mathcal{P}\)，\(Ob_{\mathcal{P}/\mathcal{D}_g}\) 在 \(\xi\) 处的纤维为

\(Ob_{\mathcal{P}/\mathcal{D}_g}|_\xi = H^1(C, \mathcal{L}^{\otimes 5}) \oplus H^1(C, \mathcal{L}^{-5} \otimes \omega_C).\)

取纤维中的一个向量 \(v\)，

\(v = ((\dot{\varphi}_1, \dots, \dot{\varphi}_5), \dot{\rho}) \in Ob_{\mathcal{P}/\mathcal{D}_g}|_\xi.\)

定义

(5.3) \(\sigma|_\xi((\dot{\varphi}_1, \dots, \dot{\varphi}_5), \dot{\rho}) := \dot{\rho} \sum_{i=1}^5 \varphi_i^5 + 5\rho \sum_{i=1}^5 \varphi_i^4 \dot{\varphi}_i.\)

为什么余截采取上述形式？

取一个函数

\(pw = p(x_1^5 + \dots + x_5^5),\)

将每个变量视为时间变量 \(t\) 的函数。如果我们对 \(t\) 求 \(pw\) 的导数并使用物理记号，我们就得到余截的形式 (5.3)。

\(\sigma\) 的退化轨迹，即 \(\sigma\) 不是满态的点 \(\xi\) 的集合，由以下式确定：

\(\dot{\rho} \sum_{i=1}^5 \varphi_i^5 + 5\rho \sum_{i=1}^5 \varphi_i^4 \dot{\varphi}_i = 0 \text{ for all } (\dot{\varphi}_1, \dots, \dot{\varphi}_5).\)

我们得到退化轨迹的描述为

\(\{\xi \in \mathcal{P} | \sum_{i=1}^5 \varphi_i^5 = 0, \rho = 0\} = \overline{\mathfrak{M}}_g(Q, d).\)

因此，退化轨迹正是稳态映射到五次三重体 \(Q\) 的模量栈 \(\overline{\mathfrak{M}}_g(Q, d)\)，它是完备的。注意，原始的 \( p \)-场模量栈 \(\mathcal{P}\) 不是完备的，这是由于截面 \(\varphi\) 和 \( p\) 的存在。

相对阻碍层 \(Ob_{\mathcal{P}/\mathcal{D}_g}\) 承认一个到绝对阻碍层 \(Ob_{\mathcal{P}}\) 的映射，且余截 \(\sigma\) 可以提升为 \(Ob_{\mathcal{P}}\) 的一个余截。使用 §4 中的技术，我们可以定义 \(\mathcal{P}\) 的一个局部化虚类为

\([\overline{\mathfrak{M}}_g(\mathbb{P}^4, d)]_{loc}^{vir} \in A_*\overline{\mathfrak{M}}_g(Q, d).\)

如果我们使用这个虚类来定义五次三重体 \(Q\) 的一个不变量，记为 \(N_g(d^p)\)，并令 \(N_g(d)\) 为五次三重体的格罗莫夫-威滕不变量，那么我们有以下定理：

### 定理 5.1 (Chang-J. Li).
由虚类 \([\overline{\mathfrak{M}}_g(\mathbb{P}^4, d)]_{loc}^{vir}\) 定义的不变量等于五次三重体 \(Q\) 的格罗莫夫-威滕不变量，相差一个符号，即，

\(N_g(d^p) = (-1)^{5d+1-g} N_g(d).\)

让我们概述该定理证明的路线图。

- (1) 令 \(\overline{\mathfrak{M}}_g\) 为半稳定曲线的栈。回顾，格罗莫夫-威滕不变量是使用来自完备阻碍理论

\((R\pi_* f^* T_Q)^\vee \to \mathbb{L}_{\overline{\mathfrak{M}}_g(Q, d)/\overline{\mathfrak{M}}_g}^{\bullet -1}\)

的虚类定义的，其中 \(\pi\) 是从普适曲线 \(\mathcal{C}\) 到 \(\overline{\mathfrak{M}}_g(Q,d)\) 的映射，\(f:\mathcal{C}\to Q\) 是普适稳态映射。首先，我们通过线丛的截面来描述 \(\overline{\mathfrak{M}}_g(Q,d)\) 中的稳态映射。存在 \(\overline{\mathfrak{M}}_g(Q,d)\to \mathcal{D}_g\) 的一个相对完备阻碍理论。然后，我们使用新的描述比较 \(\overline{\mathfrak{M}}_g(Q,d)\to \mathcal{D}_g\) 的相对阻碍理论与 \(\overline{\mathfrak{M}}_g(Q,d)\to \overline{\mathfrak{M}}_g\) 的相对阻碍理论。然后我们证明，由两个相对阻碍理论定义的虚类在 \(A_*(\overline{\mathfrak{M}}_g(Q,d))\) 中相等。

- (2) 构造一个退化。令 \(M^0\) 为 \(\mathbb{P}^4\) 到 \(Q\subset \mathbb{P}^4\) 的法丛 \(N\) 的变形空间。那么 \(M^0\) 承认一个到 \(\mathbb{C}\) 的映射 \(\tau\)。\(\tau\) 在点 \(t\neq 0\) 处的纤维同构于 \(\mathbb{P}^4\)，\(\tau\) 在点 0 处的纤维同构于法丛 \(N=N_{Q\subset\mathbb{P}^4}\)。考虑带有 \( p \)-场的到 \(M^0\) 的稳态映射的家族版本 \(\overline{\mathfrak{M}}_g(M^0,d^p)\)。研究 \(\overline{\mathfrak{M}}_g(M^0,d^p)/\mathcal{D}_g\times\mathbb{C}\) 的相对阻碍理论。

- (3) 考虑一个与我们上面研究的情况类似的余截家族版本。§4 中 Kiem-Li 的余截局部化构造了一个余截局部化虚类 \([\overline{\mathfrak{M}}_g(M^0,d^p)]^{\text{vir}}_{\text{loc}}\)。我们可以检查，对于 \(c\in\mathbb{C}\)，当 \(c\neq 0\) 时有 \([\overline{\mathfrak{M}}_g(M^0,d^p)]^{\text{vir}}_{\text{loc}}|_{t=c} = [\overline{\mathfrak{M}}_g(\mathbb{P}^4,d^p)]^{\text{vir}}_{\text{loc}}\)，

\([\overline{\mathfrak{M}}_g(M^0,d^p)]^{\text{vir}}_{\text{loc}}|_{t=0} = [\overline{\mathfrak{M}}_g(N,d^p)]^{\text{vir}}_{\text{loc}}.\)

- (4) 比较 \(\overline{\mathfrak{M}}_g(N,d^p)\) 的阻碍理论与 \(\overline{\mathfrak{M}}_g(Q,d)\) 的阻碍理论，并表明由各自阻碍理论的虚类定义的不变量相差一个符号。

H.L. Chang 和 J. Li 在 [C-L] 中发展的 \( p \)-场理论是对 Gufan 和 Sharpe 在 [GS] 中工作的数学处理和推广。Gufan 和 Sharpe 为 \((K_{\mathbb{P}^4}, w)\) 构造了属零朗道-金兹堡 (LG) 模型，并表明该模型中定义的不变量等于由 \(w=0\) 定义的五次 CY 三重体的属零格罗莫夫-威滕不变量。新设置中引入的额外 \( p \)-场位于 \(H^0(\mathcal{C}, \mathcal{L}^{\otimes 5}\otimes\omega_{\mathcal{C}})\)，它与 \(H^1(\mathcal{C}, \mathcal{L}^{\otimes 5})\) 对偶。因此，原始稳态映射设置中的阻碍空间 \(H^1(\mathcal{C}, \mathcal{L}^{\otimes 5})\) 是模量数据的一部分。众所周知，五次 CY 三重体的属零格罗莫夫-威滕不变量之所以能成功计算，是由于“超平面性质”，即计算被归约为某些丛的欧拉类的计算。这在属零中可以完成，这是由于阻碍 \(H^1(\mathcal{C}, \mathcal{L}^{\otimes 5})=0\)。对于属一及更高属，很容易看出阻碍 \(H^1(\mathcal{C}, \mathcal{L}^{\otimes 5})\) 在稳态映射模量栈的某些分量上可能不为零。\( p \)-场方法提供了一种克服超平面性质失效的方法。当我们在最后一小节中引入混合旋 \( p \)-场时，我们将解释这个问题。然而，新的模量栈不是完备的，因此不能直接用于定义不变量。幸运的是，Kiem-Li 的余截局部化方法为处理这种情况提供了一个完美的工具。势函数 \(pw\) 恰好提供了模量栈阻碍层的余截；余截的退化轨迹是完备的，因此，我们可以从阻碍理论的局部化虚类定义不变量。

### 5.2. FJRW 不变量的 \( p \)-场表述

格罗莫夫-威滕不变量的 \( p \)-场处理可以被视为到 \(K_{\mathbb{P}^4}\) 的稳态映射。规范线丛 \(K_{\mathbb{P}^4}\) 是商栈中的一个几何不变商

\([\mathbb{C}^5\times\mathbb{C}/\mathbb{C}^*], \quad t\cdot(x_1,\dots,x_5,p)=(tx_1,\dots,tx_5,t^{-5}p)\text{ for }t\in\mathbb{C}^*.\)





从曲线 \(C\) 到 \([\mathbb{C}^5 \times \mathbb{C}/\mathbb{C}^*]\) 的映射可以由曲线 \(C\) 上的线丛 \(\mathcal{L}\) 以及截面 \((\varphi_1, \dots, \varphi_5) \in H^0(C, \mathcal{L})\) 和 \(\rho \in H^0(C, \mathcal{L}^{-5})\) 来描述。由于 \(\mathbb{P}^4\) 的几何不变量理论（GIT）稳定性条件由 \((x_1, \dots, x_5) \neq 0\) 给出，或

\(K_{\mathbb{P}^4} = (\mathbb{C}^5 \times \mathbb{C} - (0, \dots, 0) \times \mathbb{C}) / \mathbb{C}^*,\)

从 \(C\) 到 \(K_{\mathbb{P}^4}\) 的映射满足 \((\varphi_1, \dots, \varphi_5) \neq 0\)。我们通过要求 \(\rho \in H^0(C, \mathcal{L}^{-5} \otimes \omega_C)\) 来修改最后一个截面 \(\rho\)。做此修改的原因之一是为了使阻塞层带有共截面。因此，这解释了 Gromov-Witten 理论中 \(p\)-场处理的设置。

商栈 \([\mathbb{C}^5 \times \mathbb{C}/\mathbb{C}^*]\) 还有另一个 GIT 商

\((\mathbb{C}^5 \times \mathbb{C} - \mathbb{C}^5 \times \{0\}) / \mathbb{C}^*,\)

它是轨道 \([\mathbb{C}^5 / \mathbb{Z}_5]\)。

因此，从曲线 \(C\) 到 GIT 商的映射可以由

\((C, \mathcal{L}, (\varphi_1, \dots, \varphi_5) \in H^0(C, \mathcal{L}^{\otimes 5}), \rho \in H^0(C, \mathcal{L}^{-5})).\)

来描述。同样，我们通过要求 \(\rho \in H^0(C, \mathcal{L}^{-5} \otimes \omega_C)\) 来修改 \(\rho\) 截面。因此我们得到

\((C, \mathcal{L}, (\varphi_1, \dots, \varphi_5) \in H^0(C, \mathcal{L}^{\otimes 5}), \rho \in H^0(C, \mathcal{L}^{-5} \otimes \omega_C)).\)

GIT 的稳定性条件意味着 \(\rho\) 处处非零，换句话说，\(\mathcal{L}^{\otimes 5} \cong \omega_C\)。因此我们得到一个 5-自旋曲线 \((C, \mathcal{L})\)，并且作为结果，我们要求 \(C\) 是一个轨道曲线（参见 [AJ]）。我们得到一个属为 \(g\) 且带有五个 \(p\)-场 \(\varphi_1, \dots, \varphi_5\) 的曲线的模空间栈 \(\overline{\mathfrak{M}}_g^{1/5, 5\text{-spin}}\)。这个栈不是真的。令 \(\overline{\mathfrak{M}}_g^{1/5}\) 成为属为 \(g\) 的 5-自旋曲线的模空间栈。这个模空间栈是真的。从 \(\overline{\mathfrak{M}}_g^{1/5, 5\text{-spin}}\) 到 \(\overline{\mathfrak{M}}_g^{1/5}\) 有一个自然的遗忘态射，它只是遗忘截面。\(\overline{\mathfrak{M}}_g^{1/5, 5\text{-spin}}/\overline{\mathfrak{M}}_g^{1/5}\) 有一个完备的相对阻塞理论。事实上，令 \(\mathcal{C}\) 为普适曲线，\(\pi_C\) 为从 \(\mathcal{C}\) 到 \(\overline{\mathfrak{M}}_g^{1/5, 5\text{-spin}}\) 的投影，并令 \(\mathcal{L}_\mathcal{C}\) 为普适线丛。那么，相对阻塞理论由

\(\mathbb{L}^\bullet_{\overline{\mathfrak{M}}_g^{1/5, 5\text{-spin}}/\overline{\mathfrak{M}}_g^{1/5}} \to R\pi_{C,*} (\mathcal{L}_\mathcal{C}^{\otimes 5} \oplus \mathcal{L}_\mathcal{C}^{-5} \otimes \omega_{\mathcal{C}/\overline{\mathfrak{M}}_g^{1/5, 5\text{-spin}}}).\)

给出。阻塞层是

\(Ob_{\overline{\mathfrak{M}}_g^{1/5, 5\text{-spin}}/\overline{\mathfrak{M}}_g^{1/5}} = R^1 \pi_{C,*} (\mathcal{L}_\mathcal{C}^{\otimes 5} \oplus \mathcal{L}_\mathcal{C}^{-5} \otimes \omega_{\mathcal{C}/\overline{\mathfrak{M}}_g^{1/5, 5\text{-spin}}}).\)

与 §5.1 中的设置完全相同，我们得到阻塞层的一个共截面，在此情况下，其退化轨迹是 5-自旋曲线的模空间栈 \(\overline{\mathfrak{M}}_g^{1/5}\)，它是真的。因此我们可以定义不变量。[CLL15] 中证明，这些不变量正是由 Fan-Jarvis-Ruan 在 [FJR1] 和由 Witten 在 [W] 定义的 FJRW 不变量。

## 5.3. 混合自旋-\(p\) 场。

由于 \(K_{\mathbb{P}^4}\) 和 \(\mathbb{C}^5/\mathbb{Z}_5\) 是栈 \([\mathbb{C}^5 \times \mathbb{C}/\mathbb{C}^*]\) 的两个 GIT 商，人们自然应考虑 GIT 商的变体，这会导致壁跨现象。然而，Artin 栈点 \([0/\mathbb{C}^*]\) 带来巨大困难。可以阅读 [FJR2] 及随后与 GLSM 理论相关的论文。绕过这一困难的另一种方法是使用主空间技术。在我们的情况中，我们引入一个 GIT 商

\((\mathbb{C}^5 \times \mathbb{C} \times \mathbb{P}^1 - S)/\mathbb{C}^*, \quad S := \{(x_i = 0 = u_1) \cup (p = 0 = u_2)\};\)

其中 \(\mathbb{C}^*\) 作用由

\( t \cdot (x_1, \dots, x_5, p, [u_1, u_2]) := (tx_1, \dots, tx_5, t^{-5}p, [tu_1, u_2]). \)

给出。我们考虑从曲线 \(C\) 到 GIT 商的映射，同样对截面 \(\rho\) 由 \(\omega_C\) 进行修改。具体地，我们研究元组

\(\xi = (C, \mathcal{L}, \mathcal{N}, \varphi_1, \dots, \varphi_5, \rho, [\nu_1, \nu_2]),\)

其中 \(C\) 是一个轨道曲线，\(\mathcal{L}\) 和 \(\mathcal{N}\) 是 \(C\) 上的线丛，\(\varphi_1, \dots, \varphi_5\) 是 \(\mathcal{L}\) 的截面，\(\rho\) 是 \(\mathcal{L}^\vee \otimes \omega_C\) 的截面，\(\nu_1\) 是 \(\mathcal{L} \otimes \mathcal{N}\) 的截面，\(\nu_2\) 是 \(\mathcal{N}\) 的截面。\(\xi\) 被称为混合自旋-\(p\) 场（MSP，简称）。

- GIT 商的稳定性条件导出以下条件：
- (1) \((\varphi_1, \dots, \varphi_5, \nu_1)\) 处处非零；
- (2) \((\rho, \nu_2)\) 处处非零；
- (3) \((\nu_1, \nu_2)\) 处处非零。

这些稳定性条件引导我们得到以下观察：

如果 \(\nu_1 = 0\)，则 \(\nu_2\) 处处非零，因此 \(\mathcal{N} \cong \mathcal{O}_C\) 且 \(\nu_2\) 是一个常数，并且 \((\varphi_1, \dots, \varphi_5)\) 处处非零。我们得到的正是带有 \(p\)-场的到 \(\mathbb{P}^4\) 的稳定映射的模空间栈，它在 §5.1 中讨论过，并负责 GW 不变量。如果 \(\nu_2 = 0\)，则 \(\nu_1\) 处处非零，因此 \(\mathcal{N} \cong \mathcal{L}^\vee\)；截面 \(\rho\) 处处非零，因此我们得到一个 5-自旋曲线 \(\mathcal{L}^{\otimes 5} \cong \omega_C\)。这正是 §5.2 中讨论的模空间栈，并负责 FJRW 不变量。因此，MSP 场的模空间栈提供了一个包含 GW 部门和 LG 部门的几何平台。

这个新的模空间栈具有一个完备的阻塞理论，其阻塞层允许一个共截面。设置与 §5.1 相同，但由于截面 \(\nu_1\) 和 \(\nu_2\) 的出现，额外添加了线丛 \(\mathcal{L} \otimes \mathcal{N}\) 和 \(\mathcal{N}\)。事实上，共截面采用相同的形式，不受线丛 \(\mathcal{L} \otimes \mathcal{N}\) 和 \(\mathcal{N}\) 出现的影响。共截面的退化轨迹是真的（参见 [CLLL]），尽管这并非立即可见。退化轨迹提供了一个理解 GW 和 FJRW 不变量的平台。Guo 和 Ross 在 [GR] 中使用 MSP 设置计算了五次多项式属一 FJRW 不变量。Chang、Guo、Li 和 Zhou 在 [CGLZ] 中使用 MSP 计算了五次 CY 三重体属一 GW 不变量。MSP 的轻微推广在 [CGLZ] 中构建，并用于在 [CGL1, CGL2] 中证明 Yamaguchi-Yau 有限生成猜想、全纯异常方程猜想，以及五次 CY 三重体任意属 GW 不变量的 BCOV Feynman 规则。

现在我们可以解释 GW 不变量的 \(p\)-场公式如何克服计算高属 GW 不变量时超平面性质的失效。超平面性质的失效阻止我们使用托鲁斯定位法计算 GW 不变量。由于 GW 不变量和 FJRW 不变量的 \(p\)-场公式几乎相同，我们能够构建 MSP 场理论，这是一个包含 GW 不变量和 FJRW 不变量的更大平台。MSP 场的模空间栈允许托鲁斯作用，因此我们可以进行托鲁斯定位计算（参见 [CLL4]）。如 [CGLZ, CGL1, CGL2] 所示，它在计算高属 GW 不变量方面是有效的。

可以公平地说，\(p\)-场方法与共截面定位技术相结合，为从 Gromov-Witten 理论和 Landau-Ginzburg 模型研究模问题提供了一种新方法。已被证明是理解五次 CY 不变量内在结构的有效方法。




threefold. 关于 MSP 方法的综述，可参见综述论文 [CLLL17a]。要了解 MSP 理论的物理背景，可参见综述论文 [CLLL17b]。

### 致谢

这些是 2018 年 5 月在犹他州 Snowbird 举办的 Snowbird 工作坊“枚举几何中的跨越壁垒”的讲义。我想感谢 Tyler Jarvis 和 Nathan Priddis 给予我参加为期两周工作坊的机会。我想感谢 J. Li 和 H. L. Chang，我从他们那里学到了关于变形-阻碍理论和虚类的许多知识。我也想感谢 Y. B. Ruan，他分享了关于 CY-LG 对应的想法。最后，我想感谢审稿人和一位英文编辑，他们提供了宝贵的意见，改进了这些讲义的阐述。

### 参考文献

- [AJ] Dan Abramovich 和 Tyler Jarvis，扭曲 spin 曲线的模空间，Proc. Amer. Math. Soc. 131 (2003), no. 3, 685-699, DOI 10.1090/S0002-9939-02-06562-0. MR1937405
- [B] K. Behrend，代数几何中的 Gromov-Witten 不变量，Invent. Math. 127 (1997), no. 3, 601-617, DOI 10.1007/s002200050132. MR1431140
- [BF] K. Behrend 和 B. Fantechi，内在法范数锥，Invent. Math. 128 (1997), no. 1, 45-88, DOI 10.1007/s002220050136. MR1437495
- [BCOV] M. Bershadsky, S. Cecotti, H. Ooguri, 和 C. Vafa，引力的 Kodaira-Spencer 理论与量子字符串幅值的精确结果，Comm. Math. Phys. 165 (1994), no. 2, 311-427. MR1301851
- [COGP] Philip Candelas, Xenia C. de la Ossa, Paul S. Green, 和 Linda Parkes，作为精确可解超共形理论的一对 Calabi-Yau 流形，Nuclear Phys. B 359 (1991), no. 1, 21-74, DOI 10.1016/0550-3213(91)90292-6. MR1115626
- [CGL1] H.-L. Chang, S. Guo, 和 J. Li，五重 Calabi-Yau 3-折 Gromov-Witten 势的多项式结构，arXiv:1809.11658。
- [CGL2] ，通过 NMSP 对五重 3-折 Gromov-Witten 不变量和 Li 的 R-规则的定位，arXiv:1810.00394。
- [CGLZ] H.-L. Chang, S. Guo, W.-P. Li, 和 J. Zhou，通过 MSP 定位的五重三重体属一 GW 不变量，IMRN。
- [CL] Huai-Liang Chang 和 Jun Li，带场稳态映射的 Gromov-Witten 不变量，Int. Math. Res. Not. IMRN 18 (2012), 4163-4217, DOI 10.1093/imrn/rnr156. MR2975379
- [CLL15] Huai-Liang Chang, Jun Li, 和 Wei-Ping Li，通过余截定位的 Witten 顶 Chern 类，Invent. Math. 200 (2015), no. 3, 1015-1063, DOI 10.1007/s00222-014-0549-5. MR3384143
- [CLLL] Huai-Liang Chang, Jun Li, Wei-Ping Li, 和 Chiu-Chu Melissa Liu，Fermat 多项式的混合 spin-P 场，Camb. J. Math. 7 (2019), no. 3, 319-364, DOI 10.4310/CJM.2019.v7.n3.a3. MR4010064
- [CLLL17a] Huai-Liang Chang, Jun Li, Wei-Ping Li, 和 Chiu-Chu Melissa Liu，混合 spin-P 场综述，Chin. Ann. Math. Ser. B 38 (2017), no. 4, 869-882, DOI 10.1007/s11401-017-1104-x. MR3673172
- [CLLL17b] Huai-Liang Chang, Jun Li, Wei-Ping Li, 和 Chiu-Chu Melissa Liu，关于混合 spin-P 场的数学混音，String-Math 2015, Proc. Sympos. Pure Math., vol. 96, Amer. Math. Soc., Providence, RI, 2017, pp. 47-73. MR3751813
- [CLL4] H.-L. Chang, J. Li, W.-P. Li, 和 C.-C. Liu，五重 Calabi-Yau 流形 GW 和 FJRW 不变量的有效理论，预印本，arXiv:1603.06184。
- [dJ] A. J. de Jong 等人，Stacks 项目。
- [FJR1] Huijun Fan, Tyler Jarvis, 和 Yongbin Ruan，Witten 方程、镜像对称与量子奇异性理论，Ann. of Math. (2) 178 (2013), no. 1, 1-106, DOI 10.4007/annals.2013.178.1.1. MR3034578
- [FJR2] Huijun Fan, Tyler J. Jarvis, 和 Yongbin Ruan，_测距线性西格玛模型的数学理论_，Geom. Topol. **22** (2018), no. 1, 235-303, DOI 10.2140/gt.2018.22.235. MR3720344
- [P] William Fulton，_交集理论_，Ergebnisse der Mathematik und ihrer Grenzgebiete. (3) [Results in Mathematics and Related Areas (3)], vol. 2, Springer-Verlag, Berlin, 1984. MR732620
- [G] Alexander B. Givental，_等变 Gromov-Witten 不变量_，Internat. Math. Res. Notices **13** (1996), 613-663, DOI 10.1155/S1073792896000041. MR1408320
- [GP99] T. Graber 和 R. Pandharipande，_虚类的定位_，Invent. Math. **135** (1999), no. 2, 487-518, DOI 10.1007/s002220050293. MR1666787
- [GR] S. Guo 和 D. Ross，_五重三重体属一全局镜像定理_，arXiv:1803.00995。
- [GS] I. M. Gelfand 和 Eric Sharpe，_扭曲 Landau-Ginzburg 模型_，J. Geom. Phys. **59** (2009), no. 12, 1547-1580, DOI 10.1016/j.geomphys.2009.07.014. MR2583793
- [H] Robin Hartshorne，_变形理论_，Graduate Texts in Mathematics, vol. 257, Springer, New York, 2010. MR2583834
- [HKQ09] M.-x. Huang, A. Klemm, 和 S. Quackenbush，_紧致 Calabi-Yau 上的拓扑弦理论：模性与边界条件_，Homological mirror symmetry, Lecture Notes in Phys., vol. 757, Springer, Berlin, 2009, pp. 45-102. MR2596635
- [Ill71] Luc Illusie，_余切复形与变形。I（法语）_，Lecture Notes in Mathematics, Vol. 239, Springer-Verlag, Berlin-New York, 1971. MR0491640
- [KL13] Young-Hoon Kiem 和 Jun Li，_由除子定位的虚基本类_，J. Amer. Math. Soc. **26** (2013), no. 4, 1025-1050, DOI 10.1090/S0894-0347-2013-00768-7. MR3073883
- [K] Maxim Kontsevich，_通过托鲁斯作用枚举理性曲线_，The moduli space of curves (Texel Island, 1994), Progr. Math., vol. 129, Birkhäuser Boston, Boston, MA, 1995, pp. 335-368. DOI 10.1007/978-1-4612-4264-2_12. MR1363062
- [LT1] Jun Li 和 Gang Tian，_虚模空间类与代数品种的 Gromov-Witten 不变量_，J. Amer. Math. Soc. **11** (1998), no. 1, 119-174, DOI 10.1090/S0894-0347-98-00250-1. MR1467172
- [LT2] Jun Li 和 Gang Tian，_GW 不变量简介_，Surveys in differential geometry: differential geometry inspired by string theory, Surv. Differ. Geom., vol. 5, Int. Press, Boston, MA, 1999, pp. 543-569, DOI 10.4310/SDG.1999.v5.n1.a9. MR1772279
- [LZ] Jun Li 和 Aleksey Zinger，_关于完全交集的属一 Gromov-Witten 不变量_，J. Differential Geom. **82** (2009), no. 3, 641-690. MR2534991
- [LLY] Bong H. Lian, Kefeng Liu, 和 Shing-Tung Yau，_镜像原理。I_，Asian J. Math. **1** (1997), no. 4, 729-763, DOI 10.4310/AJM.1997.v1.n4.a3. MR1621573
- [VZ] Ravi Vakil 和 Aleksey Zinger，_一稳态映射到_ $\mathbf P^n$ _的模空间主分支的消奇化_，Geom. Topol. **12** (2008), no. 1, 1-95, DOI 10.2140/gt.2008.12.1. MR2377245
- [W] Edward Witten，_二维_ N=2 _理论的相位_，Nuclear Phys. B **403** (1993), no. 1-2, 159-222, DOI 10.1016/0550-3213(93)90033-L. MR1232617
- [YY] Satoshi Yamaguchi 和 Shing-Tung Yau，_作为多项式的拓扑弦分区函数_，J. High Energy Phys. **7** (2004), 047, 20, DOI 10.1088/1126-6708/2004/07/047. MR2095047
- [Z1] Aleksey Zinger，_约化属一 Gromov-Witten 不变量_，J. Differential Geom. **83** (2009), no. 2, 407-460. MR2577474
- [Z2] Aleksey Zinger，_Calabi-Yau 超曲面的约化属_ 1 _Gromov-Witten 不变量_，J. Amer. Math. Soc. **22** (2009), no. 3, 691-737, DOI 10.1090/S0894-0347-08-00625-5. MR2505298

# 通过双周期复形的超曲面虚类

Mark Shoemaker

**摘要。** 这些说明性笔记基于在 2018 年 5 月 Snowbird 工作坊“枚举几何中的跨越壁垒”上的一系列讲座。我们对代数几何中虚基本类的概念进行了入门式的阐述，并描述了超曲面 Gromov-Witten 理论虚基本类的一种新构造。此处提出的结果基于与 I. Ciocan-Fontanine, D. Favero, J. Guéré, 和 B. Kim 的合作工作。

### 目录

- 1. 截面的零点集
- 2. 射影空间的稳态映射
- 3. 超曲面的稳态映射
- 4. 技术假设与“两步程序”
- 5. 结论与进一步方向
- 致谢
- 参考文献

### 引言

**0.1. 设定。** 令 $X$ 为光滑射影品种。模空间 $\overline{\mathcal{M}}_{g,n}(X,d)$ 参数化映射
$$f: C \to X,$$

其中 $C$ 是带有 $n$ 个标记点的属 $g$ 的光滑或节点曲线，$f$ 是次数为 $d$ 的正则映射，且保持 $f$ 的 $C$ 的自同构被要求为有限。人们考虑这些模空间上的积分，希望得到品种 $X$ 的有用不变量。

这类积分的一个特殊类产生了所谓的 _X_ 的 _Gromov-Witten 不变量_。在特别简单的情况下，这些不变量给出 $X$ 中曲线的计数，尽管一般来说这种直接的枚举解释是不可能的。正如物理学家所预测的，这些积分应满足若干显著性质。例如，它们应在 $X$ 的变形下保持不变，和

2010 _数学主题分类._ 主要 14N35；次要 53D45, 14E16。

本作品部分得到 NSF 资助 DMS-1708104。




应该与模空间之间的以下自然映射相兼容

(0.1):
\(\overline{\mathcal{M}}_{g,n+1} \to \overline{\mathcal{M}}_{g,n}\),
\(gl_1: \overline{\mathcal{M}}_{g,n+2} \to \overline{\mathcal{M}}_{g+1,n}\),
\(gl_2: \overline{\mathcal{M}}_{g_1,n_1+1} \times \overline{\mathcal{M}}_{g_2,n_2+1} \to \overline{\mathcal{M}}_{g_1+g_2,n_1+n_2}\).

以精确的意义。

在尝试严格定义Gromov-Witten不变量时，会出现一个严重的技术挑战。与\(\overline{\mathcal{M}}_{g,n}\)不同，稳定映射的模空间\(\overline{\mathcal{M}}_{g,n}(X,d)\)通常不是光滑的，并且经常包含许多不同维度的不可约分量。\(\overline{\mathcal{M}}_{g,n}(X,d)\)的基本类没有定义清楚；因此不清楚应该如何在\(\overline{\mathcal{M}}_{g,n}(X,d)\)上"积分"。

### 0.2. 虚基本类。

解决方案是*虚基本类*的概念，即\(\overline{\mathcal{M}}_{g,n}(X,d)\)的Chow群中的一个元素的选择，它在许多方面表现得像基本类。更精确地说，人们希望构造\(A_*(\overline{\mathcal{M}}_{g,n}(X,d))\)的一个元素，该元素满足若干与基本类类似的性质，以及反映上一节目标的额外性质。特别是，要求：

- (1) 虚基本类完全支持在\(A_*(\overline{\mathcal{M}}_{g,n}(X,d))\)的单一度中，即所谓的*预期维度*（参见第2.3节）；
- (2) 虚基本类与(0.1)的各种粘合和遗忘映射兼容（精确表述见[2, 第2节]）；
- (3) X的Gromov-Witten不变量，通过将某些类与虚基本类相积分来定义，在X的变形下保持不变。

这种类应该存在并非一目了然，而且一般来说不能保证选择这样的类是唯一的。虚基本类的构造一直是Gromov-Witten理论（以及其他曲线计数理论）中的根本挑战。不幸的是，任何虚基本类的构造必然是技术性的，尤其是在其完全一般性下。因此，虚基本类是学习该理论的研究生面临的更严峻障碍之一。

虚基本类的构造现在已经以多种不同的方式成功实现。在Gromov-Witten理论中，这已由Behrend-Fantechi在[3]中完成，Fukaya-Ono在[17]中完成，Li-Tian在[25]中完成，Ruan在[31]中完成，以及其他人。

### 0.3. 摘要。

这些说明性笔记有两个互补的目标。第一个是介绍虚基本类的概念。这在第1节中完成，我们在其中解释了与更经典的交集理论的联系。在第2节中，我们详细介绍了\(\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r,d)\)的情况，其中构造可以简化。

这些笔记的第二个目标是介绍一种新方法，该方法由Ciocan-Fontanine、Favero、Guéré、Kim和作者在[11]中开发，用于利用向量丛的二周期复形构造超曲面的Gromov-Witten理论的虚类。这在第3节和第4节中完成。

### 0.4. 读者对象。

这些笔面向具有一定Gromov-Witten理论知识但可能尚未学习虚基本类技术细节的读者。虽然这看起来可能是一组相当特定的读者，但根据我们的经验，其中包括大量学习Gromov-Witten理论的研究生。我们假设读者熟悉代数几何，水平至少达到Hartshorne [21]的前三章。Gromov-Witten理论材料的充分先修知识是，例如，Kock和Vainsencher的优秀入门教材[23]。另一方面，虽然第1节和第2节对许多人来说肯定是众所周知的，但我们希望后面的章节对该领域的专家也有兴趣，因为它们提供了超曲面映射空间上虚基本类的新构造。

### 0.5. 关于一般性的说明。

这些笔记中描述的方法是[11]中开发的更一般构造的特例。这些技术适用的设置是测线性西格玛模型（GLSM），它同时推广了完全交集的Gromov-Witten理论以及齐次奇异性的FJRW理论[15, 30]。GLSM最初由Witten在[32]中在物理学中描述，而第一个数学定义由Fan-Jarvis-Ruan在[16]中给出。在FJRW理论的特殊情况下，Polishchuk-Vaintrob使用二周期复形（以及更一般的分解导出类别）在[29, 30]中给出了虚类的代数构造。论文[11]受到[16]和[30]工作的启发。在这些笔记中，我们以类似于[29]的方式使用二周期复形来定义超曲面的Gromov-Witten类似不变量。有关与其他结果联系的更详细讨论，参见第5节。尽管我们没有进一步提及GLSM，但它是后面所有内容的背景。我们希望通过专注于特例，这些笔记将为对[11]感兴趣的读者提供一条简化的路线图。

## 1. 截形的零点集

在本节中，我们描述了一个相对简单的设置，其中出现虚基本类，即向量丛截形的零点集。这在[28, Appendix B]中被称为*基本模型*。在此设置中，可以使用交集理论的技术定义虚基本类，并由更熟悉的对象，即 refined Euler 类给出。我们将在下一节中看到，\(\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)\)的虚类实际上是此示例的特例。本节材料在[18, Chapter 6]中有详细描述。设\(X\)为维数为\(n\)的光滑品种，设\(E \to X\)为秩为\(r\)的向量丛。设\(s \in \Gamma(X, E)\)为一个截形，并定义\(Z := Z(s)\)为截形\(s\)的方案论零点集。在此设置中，\(Z\)有一个*预期维度*，由\(n - r\)给出。如果\(s\)是\(E\)的正则截形，那么这就是\(Z\)的维数。我们希望在\(A_*(Z)\)中构造一个称为虚基本类的类\([Z]^{vir}\)，满足以下属性：

- (1) 类\([Z]^{vir}\)支持在预期维度中：\([Z]^{vir} \in A_{n-r}(Z)\)；
- (2) 类\([Z]^{\text{vir}}\)在变形下保持不变，具体来说：如果\(s'\)是\(E\)的另一个截形，使得\(Z' = Z(s') \subset Z\)，那么\([Z']^{\text{vir}}\)和\([Z]^{\text{vir}}\)在\(A_*(Z)\)中相等；
- (3) 如果\(s(X)\)与\(E\)的零截面横向相交，那么\([Z]^{\text{vir}} = [Z]\)。

这样的类给出了\(Z\)的一个不变量，它记住了\(Z\)源自\(E\)的一个截形这一事实。如果\(s\)与零截面不横向，人们可以尝试通过将\(s\)变形为某个横向的\(s'\)，并且使得\(Z' = Z(s') \subset Z\)，来构造这样的类。如果这样的变形是可能的，人们可以定义\(Z\)的虚基本类为\([Z'] \in A_*(Z)\)。然而，在许多设置中，这样的截形不存在。上述变形属性(2)的一个动机是计算。有时人们可以将截形\(s\)变形为一个截形\(s'\)，使得虚类更容易计算。

如果\(s \in \Gamma(X, E)\)不是正则截形，那么\(\dim(Z)\)将严格大于预期维度\(n - r\)。我们下面将解释如何在\(Z\)的Chow群中构造一个满足上述属性的类。

### 示例1.1。

让我们考虑在某种意义上最坏的情况，即\(s \in \Gamma(X, E)\)是零截形\(0 \in \Gamma(X, E)\)。在此情况下，我们定义

\([Z]^{\text{vir}} = e(E) \in A_{n-r}(X),\)

其中\(e(E)\)表示\(E\)的欧勒类（最高Chern类）[18, Chapter 3]。如果\(X\)是紧致的，那么在循类映射\(A_*(X) \to H_*(X) \cong H^*(X)\)下，\(e(E)\)映射到例如[4]中的拓扑欧勒类。

如果存在一个与零截面横向的截形\(s' \in \Gamma(X, E)\)，并且\(Z' = Z(s')\)是零点集，那么类\([Z'] \in A_{n-r}(X)\)等于\(e(E)\)。就此而言，\(e(E)\)是\([X]\)的正确替代，因为它与将\(s\)变形为\(s'\)并取变形零点集的基本类所得到的类相吻合。

对于更一般的截形\(s \in \Gamma(X, E)\)，不一定是正则或零的，存在一种称为 refined Euler 类 \(e(E, s)\)的概念，位于\(A_{n-r}(Z)\)中。它与通常的欧勒类一致，因为在推前映射

\(i_* : A_*(Z) \to A_*(X),\)

下，\(e(E, s)\)映射到\(e(E)\)。

### 定义1.2。

给定如上的\(Z = Z(s)\)，法锥\(C_Z X\)定义为截形\(\lambda \cdot s\)的图在\(\lambda \to \infty\)时的极限。更精确地，考虑映射

\(X \times \mathbb{C} \to E \times \mathbb{C}^*\)
\((x, \lambda) \mapsto \lambda s(x).\)

设\(\Gamma\)表示该映射的像，设\(\overline{\Gamma}\)表示其在\(E \times \mathbb{P}^1\)中的闭包。定义\(C_Z X\)为 tot\((E) \times \{\infty\}\)与\(\overline{\Gamma}\)的交。

方案\(\overline{\Gamma} \to \mathbb{C}\)将子品种\(s(X) \subset E\)变形为\(C_Z X\)。对于给定点\(x\)，如果\(s(x) \neq 0\)，那么当\(\lambda\)趋于\(\infty\)时，\(\lambda s(x)\)将趋于无穷大。因此，\(C_Z X\)完全包含在\(E|_Z\)中。在[18, Appendix B.6.6]中，已经证明\(C_Z X\)是纯维数\(n\)的。





投影 $\pi|_Z: E|_Z \to Z$ 是平坦的，因此定义了一个映射

$$
\pi|_Z^*: A_k(Z) \to A_{k+r}(E|_Z)
$$

$$
[V] \mapsto [\pi|_Z^{-1}(V)].
$$

这是一个（非平凡的）事实，即该映射是同构。我们将其逆记为 $0|_Z^*: A_{k+r}(E|_Z) \to A_k(Z)$，因为我们可以将其视为由零截面 $0|_Z: Z \to E|_Z$ 回拉。在此设置下，可以定义如下内容：

### 定义 1.3. $E \to X$ 相对于 $s \in \Gamma(X, E)$ 的精细欧拉类是通过零截面回拉的 $Z$ 在 $X$ 中的正常锥：

$$
e(E, s) := 0|_Z^*([C_Z X]).
$$

回拉保持共维，因此该类位于 $A_{n-r}(Z)$ 中。

### 定义 1.4. 定义虚类

$$
[Z]^{vir} := e(E, s).
$$

验证该类满足虚基本类所期望的性质是一个练习，并且在 $s$ 与零截面横交或 $s=0$ 的特殊情况下，它与先前的定义一致。

我们将在下面看到，射影空间稳定映射模空的虚类实际上是此构造的一个特例。

## 2. 射影空间的稳定映射

在本节中，我们将使用精细欧拉类在 $\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)$ 上构造一个虚基本类。

### 2.1. 截面空间。

我们首先定义曲线族上的向量丛截面空间的虚基本类。我们在下面定义截面模空，并将其实现为向量丛某个截面的零点集。在 2.2 节中，我们将看到 $\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)$ 本身就是一个截面空间。

设 $\pi: C \to S$ 是位于光滑品种（或堆栈）$S$ 上的前稳定曲线的平坦（且正则）族。设 $\mathcal{V} \to \mathcal{C}$ 是 $\mathcal{C}$ 上的一个向量丛。对于每个几何点 $s \in S$，$\pi$ 的纤维是一个（最坏情况下为）带节点的曲线 $C_s$，配备了一个向量丛 $V_s \to C_s$。

![](img/7f7c40051ee673381f85912431adc094_103_0.png)

### 定义 2.1. 设 $\pi: \mathcal{C} \to S$ 和 $\mathcal{V} \to \mathcal{C}$ 如本节引言中所定义。定义 $\mathcal{V}$ 的 *截面空间* 为

$$
\text{tot}(\pi, \mathcal{V}) := \text{Spec}(\text{Sym}(\mathbb{R}^1\pi_*(\omega_\pi \otimes \mathcal{V}^\vee))),
$$

其中 $\omega_\pi$ 是 $\pi$ 的相对双重化层。

给定 $S$ 上的一个层 $\mathcal{A}$，回顾 $\text{Spec}(\text{Sym}(\mathcal{A}))$ 的 $s$-点是 $\text{hom}(\mathcal{A}, \mathcal{O}_S)$ 的元素。由此我们观察到

(2.1)
$$
\text{tot}(\pi, \mathcal{V})|_s = \text{hom}(\mathbb{R}^1\pi_*(\pi_\omega \otimes \mathcal{V}^\vee)_s, \mathcal{O}_s)
= \text{hom}(\mathbb{R}^1\pi_{s*}(\pi_\omega \otimes \mathcal{V}^\vee)_s, \mathcal{O}_s)
= \Gamma(\mathcal{C}_s, \mathcal{V}_s).
$$

这证明了“截面空间”这一术语的合理性。这里第二个等号是由基变换给出的（参见 [20]，或 [27, Theorem 1.2] 以获取当前情况的摘要）。第三个等号是 Serre 对偶性。事实上，一个更强的陈述是成立的。

### 定义 2.2. [5, Definition 2.1] 定义反变函子

$$
\text{sec}_Y: \text{Schemes} \rightarrow \text{Set}
$$

它将一个方案 $T$ 发送到由对 $(\rho, p)$ 组成的集合，其中 $\rho: T \rightarrow S$ 是一个态射，且 $p \in H^0(\mathcal{C}_T, \rho^*\mathcal{L})$，其中 $\mathcal{C}_T = T \times_S \mathcal{C}$ 且 $\rho^*\mathcal{L} = \mathcal{C}_T \times_\mathcal{C} \mathcal{L}$。$(\rho, p)$ 与 $(\rho', p')$ 之间的态射由一个态射 $\tau: \mathcal{C}_T \rightarrow \mathcal{C}_{T'}$ 给出，使得 $\rho' \circ \tau = \rho$，并且在诱导的同构 $\rho^*\mathcal{L} \rightarrow \tau^*\rho'^*\mathcal{L}$ 下，$p = \tau^*(p')$。

通过与上面 (2.1) 类似的论证，可以得到以下结果。

### 命题 2.3. [5, Proposition 2.2] 堆栈 $\text{tot}(\pi, \mathcal{V})$ 表示函子 $\text{sec}_Y$。

### 注释 2.4. 记号 $\text{tot}(\pi, \mathcal{V})$ 是一种记号滥用，因为截面空间一般不是向量丛，且 $\pi_*\mathcal{V}$ 不是局部自由的。我们希望这不会造成混淆。

空间 $\text{tot}(\pi, \mathcal{V})$ 通常不是光滑的，事实上甚至不是纯维的。尽管如此，我们可以利用第 1 节的思想在 $\text{tot}(\pi, \mathcal{V})$ 上构造一个相对于 $S$ 的相维为 $\chi(\mathcal{C}_s, \mathcal{V}_s)$ 的 Chow 类。我们将在下一节使用此来为 $\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)$ 定义一个虚类。

首先，我们将 $\mathcal{V}$ 嵌入一个 $\pi$-无高直像向量丛 $\mathcal{A} \rightarrow \mathcal{C}$ 中。

### 引理 2.5. 如果 $\pi: \mathcal{C} \rightarrow S$ 是射影的，则存在将 $\mathcal{V}$ 嵌入满足 $\mathbb{R}^1\pi_*(\mathcal{A}) = 0$ 的向量丛 $\mathcal{A}$ 中的嵌入。

证明。设 $\mathcal{O}(1) \rightarrow \mathcal{C}$ 是一个 $\pi$-相对丰富线丛。那么对于足够大的 $n$，

$$
\mathbb{R}^1\pi_*(\mathcal{V}^\vee(n)) = 0
$$

并且映射

$$
\pi^*(\pi_*(\mathcal{V}^\vee(n))) \rightarrow \mathcal{V}^\vee(n)
$$

是满射。通过 $\mathcal{O}(-n)$ 扭转，我们得到满射

$$
\pi^*(\pi_*(\mathcal{V}^\vee(n)))(-n) \rightarrow \mathcal{V}^\vee.
$$

对此映射取对偶给出了 $\mathcal{V}$ 到以下内容的嵌入

$$
\mathcal{A} := \pi^*(\pi_*(\mathcal{V}^\vee(n)))^\vee(n).
$$

给定这样的嵌入 $\mathcal{V} \hookrightarrow \mathcal{A}$，设 $\mathcal{B}$ 为余核。定义

$$
A := \pi_*(\mathcal{A}), \qquad B := \pi_*(\mathcal{B}).
$$

短正合列

$$
0 \to \mathcal{V} \to \mathcal{A} \to \mathcal{B} \to 0
$$

诱导出长正合列

(2.2)
$$
\begin{aligned}
0 \longrightarrow \pi_*\mathcal{V} \longrightarrow A \longrightarrow B \\
\longrightarrow \mathbb{R}^1\pi_*\mathcal{V} \longrightarrow \mathbb{R}^1\pi_*\mathcal{A} \longrightarrow \mathbb{R}^1\pi_*\mathcal{B} \longrightarrow 0.
\end{aligned}
$$

然而，请注意，根据构造 $\mathbb{R}^1\pi_*\mathcal{A} = 0$，因此 $\mathbb{R}^1\pi_*\mathcal{B} = 0$ 也成立。由于欧拉特征在平坦族中是常数，$A$ 和 $B$ 的纤维具有恒秩。根据 Grauert 准则 [21, 12.9]，它们是向量丛。我们得出结论，两项复形 $[A \to B]$ 是由向量丛组成的 $\mathbb{R}\pi_*\mathcal{V}$ 的一个分辨率。

考虑全空间 $X := \text{tot}(A)$，以及映射 $\pi : X \to S$，它忘记了 $\mathcal{A}$ 的截面。在 $X$ 上定义 $E := \pi^*(B)$。映射 $A \to B$ 诱导出一个截面 $s \in \Gamma(X, E)$。根据 (2.2)，零截面 $Z(s) \hookrightarrow X$ 正好是 $\text{tot}(\pi_*\mathcal{V})$。我们现在处于第 1 节的情况中。我们按之前的方式继续。

### 定义 2.6. 定义截面空间 $\text{tot}(\pi_*\mathcal{V})$ 的虚基本类为

$$
[\text{tot}(\pi_*\mathcal{V})]^{\text{vir}} := e(E, s) \in A_k(\text{tot}(\pi_*\mathcal{V})).
$$

请注意，在上述内容中，$[\text{tot}(\pi_*\mathcal{V})]^{\text{vir}} \in A_k(\text{tot}(\pi_*\mathcal{V}))$，其中

$$
k = \dim(\text{tot}(A)) - \text{rank}(E)
= \dim(S) + \text{rank}(A) - \text{rank}(B)
= \dim(S) + \chi(C_s, \mathcal{V}_s),
$$

对于 $S$ 的一个几何点 $s$。

可以检查虚类在以下意义上是定义良好的。

### 命题 2.7. 类 $[\text{tot}(\pi_*\mathcal{V})]^{\text{vir}}$ 与嵌入 $\mathcal{V} \hookrightarrow \mathcal{A}$ 的选择无关。

证明。这从更一般的构造中得出，例如在 [3] 中。然而，在这个简单情况下，可以更容易地证明它。证明的草图如下：

- (1) 归约为两个嵌入 $\mathcal{V} \hookrightarrow \mathcal{A}$ 和 $\mathcal{V} \hookrightarrow \mathcal{A}'$ 的情况，其中第二个映射通过嵌入 $\mathcal{A} \hookrightarrow \mathcal{A}'$ 分解。这可以通过将 $\mathcal{A}$ 和 $\mathcal{A}'$ 嵌入一个共同的更大的 $\pi$-无高直像向量丛 $\tilde{\mathcal{A}}$ 中来实现。
- (2) 通过变形论证，归约为 $\mathcal{A}' = \mathcal{A} \oplus \mathcal{W}''$ 且嵌入 $\mathcal{A} \hookrightarrow \mathcal{A}'$ 由 $(\text{id}_\mathcal{A}, 0)$ 给出的情况（参见 [18, Proposition 18.1] 以获取此类论证）。
- (3) 在这种情况下，从定义可以看出 $e(E', s')$ 和 $e(E, s)$ 重合。$\square$





## 2.2. 作为截面空间的稳态映射.

在本节中，我们将 $\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)$ 实现为（截面空间的一个开子集），并利用第 2.1 节的结果构造虚基本类。最后，我们表明该构造与 Behrend 和 Fantechi 关于内在法范锥的定义一致 [1, 3]。

回想一下，模空间 $\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)$ 是表示带有 $n$ 个标记点的属 $g$ 曲线族，以及从曲线到 $\mathcal{C}$ 的次数 $d$ 映射的栈。更准确地说，在 $S$ 上的（属 $g$、$n$ 个标记点、次数 $d$）稳态映射族由以下图示给出：

![](img/7f7c40051ee673381f85912431adc094_106_0.png)

其中：
- (1) $\pi$ 是属 $g$ 的半稳定曲线的平坦族。其中包含这样的条件：截面 $\{\sigma_i\}_{1 \le i \le n}$ 两两不相交，且不与 $C_s$ 的节点相交；
- (2) $f$ 在每个纤维上限制为次数 $d$ 的映射 $f_s: C_s \to \mathbb{P}^r$；
- (3) 线丛 $\omega_{\pi, \log} \otimes f^*(\mathcal{O}_{\mathbb{P}^r}(3))$ 是充丛，其中 $\omega_{\pi, \log}$ 定义为 $\omega_{\pi, \log} := \omega_\pi \otimes \mathcal{O}_\mathcal{C}\left(\sum_{i=1}^n \sigma_i(S)\right)$。

这样的族存在自然的等价概念。关于 $\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)$ 的构造以及粗模空间是射影的证明，参见 [19]。下面我们论证，$\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)$ 可以实现为（一个截面空间的子栈），这次是在光滑 Artin 栈之上。

### 定义 2.8.

定义反变函子 $\sec_{\mathcal{L}^{\otimes r+1}}^o : \text{Schemes} \to \text{Set}$，它将一个方案 $S$ 发送到在 $S$ 上形式如下的族的等价类集合：

![](img/7f7c40051ee673381f85912431adc094_106_1.png)

其中：
- (1) $\pi$ 是属 $g$ 的半稳定曲线的平坦族。截面 $\{\sigma_i\}_{1 \le i \le n}$ 两两不相交，且不与 $C_s$ 的节点相交；
- (2) $\mathcal{L}$ 是 $\mathcal{C}$ 上的线丛，在每个纤维 $C_s$ 上次数为 $d$；
- (3) 截面 $s \in \Gamma(\mathcal{C}, \mathcal{L}^{\otimes r+1})$ 处处非消失；
- (4) 线丛 $\omega_{\pi, \log} \otimes \mathcal{L}^{\otimes 3}$ 是充丛。

在 $S$ 上两个这样的族 $(\mathcal{C}, \mathcal{L}, s)$ 和 $(\mathcal{C}', \mathcal{L}', s')$ 之间的态射由半稳定曲线的态射 $\phi: \mathcal{C} \to \mathcal{C}'$ 以及同构性 $\mathcal{L} \to \phi^*(\mathcal{L}')$ 给出，该同构性将 $s$ 与 $\phi^*(s')$ 识别。

### 引理 2.9.

$\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)$ 表示函子 $\sec_{\mathcal{L}^{\otimes r+1}}^o$。

这是众所周知的结果，源于映射 $T \to \mathbb{P}^r$ 与线丛 $L \to T$ 的 $r+1$ 元组截面之间的对应关系。更多细节及推广到托里克品种的情况参见 [10, Section 2.2]。

### 引理 2.9 的证明.

回想一下，射影空间 $\mathbb{P}^r$ 是以下函子的细模空间：该函子将一个方案 $S$ 发送到如下数据 $(L \to S, s \in \Gamma(S, L^{\oplus r+1}))$ 的等价类集合，其中 $L \to S$ 是线丛且 $s$ 处处非消失。这里，集合 $(L \to S, s \in \Gamma(S, L^{\oplus r+1}))$ 和 $(L' \to S, s' \in \Gamma(S, L'^{\oplus r+1}))$ 等价，当且仅当存在同构性 $L \to L'$ 将 $s$ 与 $s'$ 识别。

给定曲线族 $\mathcal{C} \to S$，次数 $d$ 的映射族 $f: \mathcal{C} \to \mathbb{P}^r$ 对应于（一个等价类的）线丛 $\mathcal{L} \to \mathcal{C}$ 和截面 $s \in \Gamma(\mathcal{C}, \mathcal{L}^{\oplus r+1})$。在此等价关系下，$\mathcal{L}$ 被识别为 $f^*(\mathcal{O}_{\mathbb{P}^r}(-1))$。因此，函子 $\text{sec}^0_{\mathbb{C}^{\oplus r+1}}$ 的条件 (4) 对应于稳态映射函子的条件 (3)。

遗忘截面 $s$，我们从 $\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)$ 到下面定义的另一个栈获得一个态射。

### 定义 2.10.

在 $S$ 上定义带有次数 $d$ 线丛的（属 $g$、$n$ 个标记点）半稳定曲线族，由以下数据给出：

![](img/7f7c40051ee673381f85912431adc094_107_0.png)

其中 $\mathcal{L}$ 在每个纤维上次数为 $d$ 且满足条件 (1)。定义 $\mathbf{Bun}_{g,n,d}$ 为表示这样的族的栈。

定义 $\mathbf{Bun}^o_{g,n,d} \subset \mathbf{Bun}_{g,n,d}$ 为由同时满足上述条件 4 的族组成的开子栈。

注意，$\mathbf{Bun}^o_{g,n,d}$ 中的所有族除了底层曲线 $\mathcal{C}$ 的自同构外，还具有一个由 $\mathcal{L}$ 的缩放自同构获得的 $\mathbb{C}^*$-族自同构。

### 命题 2.11.

[12, Proposition 2.1.1] 栈 $\mathbf{Bun}_{g,n,d}$ 是维数为 $4g-4+n$ 的光滑 Artin 栈。在开集 $\mathbf{Bun}^o_{g,n,d}$ 上，普适曲线

$$
\pi: \mathbb{C} \to \mathbf{Bun}^o_{g,n,d}
$$

是射影的。

注意，线丛 $\omega_{\pi, \log} \otimes \mathcal{L}^{\otimes 3}$ 按构造是相对充丛的（参见上述条件 4）。

考虑普适曲线 $\pi: \mathbb{C} \to \mathbf{Bun}^o_{g,n,d}$ 和普适线丛 $\mathcal{L} \to \mathbb{C}$。在 $\mathbb{C}$ 上定义向量丛 $\mathcal{V} := \mathcal{L}^{\otimes r+1}$。

### 命题 2.12.

存在开浸入

$$
\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d) \hookrightarrow \text{tot}(\pi_*\mathcal{V}).
$$

### 证明.

根据定义 2.8 的条件 4，$\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)$ 位于 $\mathfrak{Bun}^o_{g,n,d}$ 之上。根据命题 2.3 和引理 2.9，$\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)$ 是 $\text{tot}(\pi_V)$ 的一个子栈，由额外条件“截面 $s$ 处处非消失”定义。我们声称这是一个开条件。

考虑在 $\text{tot}(\pi_V)$ 上的普适曲线 $\mathcal{C}_{\text{tot}(\pi_V)} = \text{tot}(\pi_V) \times_{\mathfrak{Bun}^o_{g,n,d}} \mathcal{C}$。在 $\mathcal{C}_{\text{tot}(\pi_V)}$ 上存在普适向量丛 $\mathcal{V}_{\text{tot}(\pi_V)} \to \mathcal{C}_{\text{tot}(\pi_V)}$（由映射 $\mathcal{C}_{\text{tot}(\pi_V)} \to \mathcal{C}$ 拉回），以及普适截面 $s \in \Gamma(\mathcal{C}_{\text{tot}(\pi_V)}, \mathcal{V}_{\text{tot}(\pi_V)})$。考虑由普适截面消失定义的闭子栈 $Z(\beta) \subset \mathcal{C}_{\text{tot}(\pi_V)}$。因为映射 $\pi: \mathcal{C} \to \mathfrak{Bun}^o_{g,n,d}$ 是正则的，所以映射 $\pi_{\text{tot}(\pi_V)}: \mathcal{C}_{\text{tot}(\pi_V)} \to \text{tot}(\pi_V)$ 也是正则的。因此，像 $\pi_{\text{tot}(\pi_V)}(Z(\beta))$ 是 $\text{tot}(\pi_V)$ 的一个闭子集。其补集由点 $(C, V) \subset C, s \in \Gamma(C, \mathcal{V}_C))$ 组成，使得 $s$ 处处非消失。这些正是定义 2.8 的对象。我们得出结论，$\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d) = \pi_{\text{tot}(\pi_V)}(Z(\beta))^c$ 在 $\text{tot}(\pi_V)$ 中是开的。

## 2.3. 虚类.

最后，我们通过对第 2.1 节程序的微小修改，为 $\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)$ 构造一个虚基本类。令 $\mathcal{V}$ 如上一段所述。注意 $\pi: \mathcal{C} \to \mathfrak{Bun}^o_{g,n,d}$ 是射影的。如第 2.1 节所述，将 $\mathcal{V}$ 嵌入一个 $\pi$-无上同调向量丛 $\mathcal{A} \to \mathcal{C}$。定义 $\mathcal{B}$ 为 $\mathcal{V} \to \mathcal{A}$ 的余核，并令

$$
A := \pi_*(\mathcal{A}),
B := \pi_*(\mathcal{B}).
$$

则 $[A \to B]$ 是由向量丛组成的 $\mathbb{R}\pi_*\mathcal{V}$ 的两项分辨率。定义

$$
\tau: \text{tot}(A) \to \mathfrak{Bun}^o_{g,n,d}
$$

并令 $E := \tau^*(B)$，如前所述。因为 $\mathfrak{Bun}^o_{g,n,d}$ 是光滑 Artin 栈，所以 $\text{tot}(A)$ 也是。

对于 $b \in \mathfrak{Bun}^o_{g,n,d}$，$\text{tot}(A)$ 在 $b$ 处的纤维由

$$
\text{tot}(A)_b = \{s \in \Gamma(C_b, \mathcal{A}|_{C_b})\}.
$$

给出。定义开子栈

$$
U \subset \text{tot}(A)
$$

由条件“截面 $s$ 在每个纤维上处处非消失”给出。同样，这是一个开条件。可以验证 $U$ 是一个 Deligne-Mumford 栈。特别是，$U$ 中每个点的自同构群是有限的。如第 2.1 节所述，向量丛的映射 $A \to B$ 诱导一个自然截面，我们将其记为 $\beta \in \Gamma(U, E)$。$\beta$ 的零点集恰好截出那些既是 $\mathcal{A}$ 的截面又是 $\mathcal{V} = \mathcal{L}^{\oplus r+1}$ 的截面的截面。由于我们已限制于处处非消失截面的子集，我们得出结论

$$
\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d) = Z(\beta) \subset U \subset \text{tot}(A).
$$

### 定义 2.13.

定义虚基本类

$$
[\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)]^\text{vir} := e(E, \beta) \in A_*(\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)).
$$



作为对该定义是否合理的快速检查，我们进行一个维数计算。 refined Euler 类 \( e(E, \beta) \) 位于 \( A_k(\overline{\mathfrak{M}}_{g,n}(\mathbb{P}^r, d)) \) 中，其中

\( k = \dim(\overline{\mathfrak{M}}_{g,n}(\mathbb{P}^r, d)) - \text{rank}(A) - \text{rank}(B) \)
\( = \dim(\mathfrak{Bun}_{g,n,d}) + \chi(V_s) \)
\( = 4g - 4 + n + (r+1)(1-g+d) \)
\( = (1-g)(r-3) + n + (r+1)d \)
\( =: \text{vir dim}(\overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d)). \)

这是 \( \overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d) \) 的期望维数 [14, Section 7.1.4]。更精确地说，存在 \( \overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d) \) 的一个开放子堆栈 \( \overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d)^\circ \)，它参数化映射 \( f: C \to \mathbb{P}^r \) 的等价类，使得 \( C \) 光滑且 \( H^1(C, f^*(\mathcal{O}_{\mathbb{P}^r}(1))) = 0 \)。在这个开放集上，\( \overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d)^\circ \) 是光滑的，维数为 \( (1-g)(r-3) + n + (r+1)d \)。

命题 2.14. 定义 2.13 的虚基本类与 Behrend 和 Fantechi 在 [1, 3] 中定义的 \( \overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d) \) 的 Gromov-Witten 理论虚基本类一致。

证明. 考虑态射

\( \phi: \overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d) \to \mathfrak{M}_{g,n} \)

到前稳定曲线的堆栈，它忘记到 \( \mathbb{P}^r \) 的映射（但不稳定化曲线）。按照 [1, 3]，\( \overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d) \) 上的虚基本类可以通过使用相对完备阻碍理论 \( (\mathbb{R}\pi_* f^* T \mathbb{P}^r)^\vee \) 来定义（详情见 [1] 的介绍）。

该命题的关键是以下事实，该事实在 [3] 第 6 节开头有所描述。每当存在纤维积方阵：

\( Z \xrightarrow{i} X \)
\( \downarrow 0 \quad \quad \downarrow s \)
\( X \xrightarrow{0} E \)

就存在由复形

\( s|_Z(E)^\vee \to i^*\Omega_X, \)

给出的完备阻碍理论 \( F^\bullet \)，连同到余切复形 \( L_Z^\bullet \) 的自然映射（详情见 [3, Section 6]）。在这个特殊情况下，Behrend-Fantechi 的虚基本类 \( [Z, F^\bullet] \) 正是定义 1.4 中的 refined Euler 类 \( e(E, s) \)。更一般地，考虑在基堆栈 \( S \) 上图 (2.3) 的相对版本。假设 \( X \) 和 \( S \) 是光滑 Deligne-Mumford 堆栈。那么复形

\( s|_Z(E)^\vee \to i^*\Omega_{X/S}, \)

为 \( Z \) over \( X/S \) 定义了相对完备阻碍理论 \( F_S^\bullet \)。在这种情况下，虚基本类 \( [Z, F_S^\bullet] \) 同样是 refined Euler 类 \( e(E, s) \)。

另一方面，如第 2.1 节和第 2.2 节所述，图 (2.3) 的一个特例由以下给出：

\( \overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d) \xrightarrow{i} U \)
\( \downarrow 0 \quad \quad \downarrow \beta \)
\( U \xrightarrow{0} E. \)

通过态射 \(\nu: U \to \mathfrak{M}_{g,n}\)，它忘记 \(\mathcal{A}\) 的截面和线丛 \(\mathcal{L}\)，图 (2.4) 相对于 \(\mathfrak{M}_{g,n}\)。

根据上述讨论，定义 2.13 中的类等于类 \([\overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d), F_{\mathfrak{M}_{g,n}^\bullet}]\)，

对于相对完备阻碍理论

(2.5) \(F_{\mathfrak{M}_{g,n}^\bullet} = \tau^* B^\vee \to \Omega_{U/\mathfrak{M}_{g,n}}.\)

在将相对完备阻碍理论 \(F_{\mathfrak{M}_{g,n}^\bullet}\) 与 \(([\mathbb{R}\pi_* f^* T \mathbb{P}^r])^\vee\) 识别后，该命题将成立。

考虑在 \(\overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d)\) 上的普适曲线 \(\mathcal{C}\) 上的以下交换图，这里将其视为消失轨迹 \(Z(\beta) \subset U\)：

(2.6)
\(\begin{array}{ccccc}
\mathcal{O}_\mathcal{C} & \longrightarrow & \mathcal{V} & \longrightarrow & f^*(T\mathbb{P}^{r-1}) \\
\downarrow & & \downarrow & & \downarrow \\
\mathcal{O}_\mathcal{C} & \longrightarrow & \mathcal{A} & \longrightarrow & \mathcal{A}' \\
\downarrow & & \downarrow & & \downarrow \\
0 & \longrightarrow & \mathcal{B} & \longrightarrow & \mathcal{B}.
\end{array}\)

这里 \(f: \mathcal{C} \to \mathbb{P}^{r-1}\) 是到 \(\mathbb{P}^{r-1}\) 的普适映射，第一行是通过拉回欧拉序列得到的，

\(0 \to \mathcal{O}_{\mathbb{P}^{r-1}} \to \mathcal{O}_{\mathbb{P}^{r-1}}(1)^{\oplus r} \to T \mathbb{P}^{r-1} \to 0,\)

来自 \(\mathbb{P}^{r-1}\)。向量丛 \(\mathcal{V}\)、\(\mathcal{A}\) 和 \(\mathcal{B}\) 都是从 \(\mathfrak{Bun}_{g,n}^{r,d}\) 上的普适曲线上的相应向量丛拉回的。滥用记号，我们将用相同的字母表示它们。截面 \(\mathcal{O}_C \to \mathcal{A}\) 由标准截面定义，向量丛 \(\mathcal{A}'\) 是此映射的余核。注意所有行和列都是短正合序列。

对于给定点 \(\{C, \mathcal{L}|_C \to C, s \in \Gamma(C, \mathcal{A}|_C)\} \in U\)，相对切丛 \(T_\mathcal{V}\) 由线丛 \(\mathcal{L}|_C\) 的变形以及截面 \(s \in \Gamma(C, \mathcal{A}|_C)\) 的变形组成。前一空间由 \(R^1 \pi_*(C, \mathcal{O}_C)\) 给出，后一空间是 \(H^0(C, \mathcal{A}|_C)/\mathbb{C}\)，其中对 \(\mathbb{C}\) 的商考虑到如果两个截面仅相差一个缩放因子，则它们给出 \(U\) 的等价点。

丛 \(T_\mathcal{V}\) 可以通过将上述图的中间行下推来全局描述：

\(\mathcal{O}_U \to \tau^* A \to \mathcal{A}' \to R^1 \pi_*(\mathcal{O}_C),\)

其中 \(A' := \pi_*(\mathcal{A}')\)。这产生短正合序列

\(0 \to \text{cok}(\mathcal{O}_U \to \tau^* A) \to \mathcal{A}' \to R^1 \pi_*(\mathcal{O}_C) \to 0\)

截面 \(s\) 至缩放的变形由 \(\text{cok}(\mathcal{O}_U \to \tau^* A)\) 精确描述，我们观察到 \(T_s = A'\)。

回到 (2.5)，\(F_{\mathfrak{M}_{g,n}^\bullet}\) 现在可以表示为 \(B^\vee \to A'^\vee\)，其中映射是 \(\mathcal{A}' \to \mathcal{B}\) 的下推的对偶。因为 (2.6) 的最后一列是正合的，\(F_{\mathfrak{M}_{g,n}^\bullet}\) 等于 \(([\mathbb{R}\pi_* f^* T \mathbb{P}^r])^\vee\)，因此 \([\overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d), F_{\mathfrak{M}_{g,n}^\bullet}]\) 正是证明第一段中的虚类。

## 3. 向超曲面的稳态映射

令 \( w = w(x_0, ..., x_r) \) 为次数 \( k \) 的齐次多项式。我们假设 \( w \) 在 \( \mathbb{C}^{r+1} \) 的原点处定义一个孤立奇点，或等价地，超曲面 \( X_w = Z(w) \subset \mathbb{P}^r \) 是光滑的。在本节中，我们扩展上一节的思想，在 \( \overline{\mathcal{M}}_{g,n}(X_w, d) \) 上构造一个虚类。

与向 \( \overline{X}_w \) 的稳态映射的模空间相关的是向 \( \mathbb{P}^r \) 带 \( p \)-场的映射空间，其优势在于如第 2.1 节一样，它是向量丛截面空间。该模空间及其各种推广已出现在 [5, 13, 16] 中。

定义 3.1. [5] 给定 \( k \in \mathbb{Z}_{>0} \)，定义向 \( \mathbb{P}^r \) 带次数 \( k \) 的 \( p \)-场的稳态映射空间为位于 \( \overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d) \) 上的模空间，它参数化来自属 \( g \) 曲线 \( C \) 的次数 \( d \) 稳态映射 \( f: C \to \mathbb{P}^r \) 的族，连同一个截面

(3.1)
\[
p \in \Gamma(C, f^*(\mathcal{O}_{\mathbb{P}^r}(-k) \otimes \omega_C)).
\]

该模堆栈记作 \( \overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)^p \)。

堆栈 \( \overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)^p \) 很容易看出是一个 Deligne-Mumford 堆栈，因为 \( \overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d) \) 是。我们也可以将该堆栈视为表示族

\[
(\pi: C \to S, \mathcal{L} \to C, (s, p) \in \Gamma(C, \mathcal{L}^{br+1} \oplus \mathcal{L}^{\otimes -k} \otimes \omega_\pi))
\]

其中：

- (1) \(\pi\) 是属 \( g \) 前稳定曲线的平坦族；
- (2) \(\mathcal{L}\) 是 \( C \) 上的线丛，在每个纤维 \( C_s \) 上次数为 \( d \)；
- (3) 截面 \( s \in \Gamma(C, \mathcal{L}^{br+1}) \) 无处消失；
- (4) 线丛 \( \omega_{\pi/\log} \otimes \mathcal{L}^{\otimes 3} \) 是丰富的。

通过与命题 2.12 相同的推理，我们看到 \( \overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)^p \) 是（一个开放子集的）在 \( \mathfrak{Bun}^0_{g,n,d} \) 上的截面空间。

### 3.1. 通过分辨率的平滑嵌入

我们可以重复上一节的论证，将 \( \overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)^p \) 实现为在光滑 Deligne-Mumford 堆栈上定义的向量丛截面的零点轨迹。让

\[
\begin{array}{c}
\mathcal{L} \\
\downarrow \\
\mathcal{C} \\
\downarrow \\
\pi \\
\downarrow \\
S
\end{array}
\]

成为前稳定曲线的族，连同在 \(\mathcal{C}\) 上的次数 \( d \) 线丛，通过映射 \( S \to \mathfrak{Bun}^0_{g,n,d} \) 从 \(\mathfrak{Bun}^0_{g,n,d}\) 拉回。定义纤维积

(3.2)
\[
\begin{aligned}
\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)_S &:= S \times_{\mathfrak{Bun}^0_{g,n,d}} \overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d) \\
\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)_S^p &:= S \times_{\mathfrak{Bun}^0_{g,n,d}} \overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)^p \\
\overline{\mathcal{M}}_{g,n}(X_w, d)_S &:= S \times_{\mathfrak{Bun}^0_{g,n,d}} \overline{\mathcal{M}}_{g,n}(X_w, d).
\end{aligned}
\]



令
$$
\begin{aligned}
\mathcal{V}_1 &:= \mathcal{L}^{\oplus r+1}, \\
\mathcal{V}_2 &:= \mathcal{L}^{\oplus -k} \otimes \omega_\pi, \\
\mathcal{V} &:= \mathcal{V}_1 \oplus \mathcal{V}_2.
\end{aligned}
$$

选取 \(\pi\)-无上同调向量丛 \(\mathcal{A}_1\) 和 \(\mathcal{A}_2\)，并伴有 \(\mathcal{V}_1\) 和 \(\mathcal{V}_2\) 的嵌入，以获得短精确序列
$$
\begin{aligned}
0 \to \mathcal{V}_1 &\to \mathcal{A}_1 \to \mathcal{B}_1 \to 0 \\
0 \to \mathcal{V}_2 &\to \mathcal{A}_2 \to \mathcal{B}_2 \to 0
\end{aligned}
$$

其中 \(\mathcal{B}_1\) 和 \(\mathcal{B}_2\) 分别是对应的余核。定义
$$
\begin{aligned}
A &:= A_1 \oplus A_2 := \pi_*(\mathcal{A}_1) \oplus \pi_*(\mathcal{A}_2) \\
B &:= B_1 \oplus B_2 := \pi_*(\mathcal{B}_1) \oplus \pi_*(\mathcal{B}_2).
\end{aligned}
$$

然后，向量丛的两项复形 \(A \to B\) 在 \(S\) 上给出了 \(\mathbb{R}\pi_* \mathcal{V}\) 的分辨率。

### 定义 3.2. 定义 \(U\) 为 \(\text{tot}(A) = \text{tot}(A_1 \oplus A_2)\) 的开子堆栈，其中截面 \(s \in \Gamma(C, \mathcal{A}_1)\) 处处非消失。令 \(\tau: U \to \text{Bun}_{g,n,d}^\circ\) 为遗忘 \(\mathcal{A}_1\) 截面的映射，并定义

\(
E := \tau^*(B).
\)

映射 \(A \to B\) 诱导出一个截面 \(\beta \in \Gamma(U, E)\)。我们得到
$$
\overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d)_\beta^0 = Z(\beta) \subset U
$$

正如所期望的那样。

## 3.2. 引入 \(w\)。回顾 \(w(x_0, \dots, x_r)\) 是一个次数为 \(k\) 的齐次多项式，定义了超曲面 \(X_w \subset \mathbb{P}^r\)。定义

\(
\hat{w} = \hat{w}(x_0, \dots, x_r, y) := y \cdot w(x_0, \dots, x_r).
\)

### 命题 3.3. 函数 \(\hat{w}\) 诱导出一个态射
$$
\tilde{\alpha}: \text{Sym}^{k+1}([A \to B]) \to \mathcal{O}_S[-1]
$$

在 \(S\) 的导出类中。

证明。态射 \(\tilde{\alpha}\) 将定义为导出类中态射的复合：

(3.3)
\(\text{Sym}^{k+1}([A \to B]) \xrightarrow{\sim} \text{Sym}^{k+1}(\mathbb{R}\pi_* \mathcal{V}) \xrightarrow{\text{nat}} \mathbb{R}\pi_*(\text{Sym}^{k+1}(\mathcal{V})) \xrightarrow{\hat{w}} \mathbb{R}\pi_*(\omega_\pi)\)
\(\downarrow\)
\(\mathbb{R}^1 \pi_*(\omega_\pi)[-1]\)
\(\downarrow\)
\(\mathbb{R}^0 \pi_*(\mathcal{O}_S)^\vee[-1]\)
\(\downarrow\)
\(\mathcal{O}_S[-1].\)
（自左上角至右下角有一条虚线箭头 \(\tilde{\alpha}\)）

在上述内容中，第一个垂直映射通过取一阶上同调得到，第二个垂直映射是 Serre 对偶，第三个是迹映射。第一个水平映射是由于 \([A \to B]\) 与 \(\mathbb{R}\pi_*\mathcal{V}\) 等价。第二个水平映射

(3.4) 

$$ \text{nat} : \text{Sym}^{k+1}(\mathbb{R}\pi_*\mathcal{V}) \to \mathbb{R}\pi_*(\text{Sym}^{k+1}(\mathcal{V})) $$

由以下复合诱导

$$ \mathbb{L}\pi^*\text{Sym}^{k+1}(\mathbb{R}\pi_*\mathcal{V}) \to \text{Sym}^{k+1}(\mathbb{L}\pi^*\mathbb{R}\pi_*\mathcal{V}) \to \text{Sym}^{k+1}(\mathcal{V}) $$

通过伴随。

因此，要定义 \(\tilde{\alpha}\)，仍需定义 \(\widetilde{w}\)。这将在下面的引理 3.4 中完成。

### 引理 3.4. 函数 \(\tilde{w}\) 诱导出一个态射

$$ \tilde{w} : \mathbb{R}\pi_*(\text{Sym}^{k+1}(\mathcal{V})) \to \mathbb{R}\pi_*(\omega_\pi) $$

在 \(S\) 的导出类中。

证明。这在 [11] 的第 3.1.4 节中以一般情境进行了说明。在此设置中，使用局部坐标最容易看出。首先，令

$$ M_j = c_j \prod_{i=1}^k x_{j,i} \cdot y $$

为 \(\tilde{w}\) 的一个单项式。给定 \(\mathcal{V}\) 的一个局部截面 \((s, p) = (s_0, \dots, s_r, p)\)，注意

$$ M_j(s, p) := c_j \cdot \bigotimes_{i=1}^k s_{j,i} \otimes p $$

是 \(\omega_\pi\) 的一个局部截面。定义一个映射

$$ \bigotimes_{i=1}^{k+1} \mathcal{V} \to \omega_\pi $$

通过将截面 \((s, p)^1 \otimes \cdots \otimes (s, p)^{k+1}\) 发送到

$$ \sum_{\sigma \in S_{k+1}} \frac{c_j}{(k+1)!} \bigotimes_{i=1}^k s_j^{(\sigma(i))} \otimes p^{(\sigma(k+1))}. $$

该表达式在 \(\mathcal{V}\) 的因子中是对称的，因此诱导出一个映射

$$ M_j : \text{Sym}^{k+1}(\mathcal{V}) \to \omega_\pi. $$

对 \(\tilde{w}\) 的所有单项式求和，得到向量丛的一个映射

(3.5) 

$$ \tilde{w} := \sum_j M_j : \text{Sym}^{k+1}(\mathcal{V}) \to \omega_\pi. $$

通过 \(\pi : \mathcal{C} \to S\) 推前，我们得到所需的态射

$$ \widetilde{w} : \mathbb{R}\pi_*(\text{Sym}^{k+1}(\mathcal{V})) \to \mathbb{R}\pi_*(\omega_\pi) $$

在 \(S\) 的导出类中。\(\square\)

为简化论述，我们将在本节余下部分做出以下假设。

### 假设 3.5. 假设丛 \(A\) 和 \(B\) 使得映射 \(\tilde{\alpha}\) 作为复形的映射存在。

我们提醒读者，此假设在所有情况下可能并不成立。我们将在第 4 节中说明如何绕过它。

在假设 3.5 下，\(\bar{\alpha}\) 可以由链复形的一个映射表示

```
\(\text{Sym}^{k+1}(A) \xrightarrow{d_{k+1}} \text{Sym}^k(A) \otimes B \xrightarrow{d_k} \text{Sym}^{k-1}(A) \otimes \wedge^2(B) \xrightarrow{d_{k-1}} \cdots\)
\(\downarrow \quad \quad \quad \quad \quad \quad \quad \downarrow \hat{\alpha} \quad \quad \quad \quad \quad \quad \quad \downarrow\)
\(0 \longrightarrow \mathcal{O}_S \longrightarrow \mathcal{O}_S \longrightarrow 0 \longrightarrow \cdots\)
```

滥用符号，我们还将用 \(\bar{\alpha}: \text{Sym}^k(A) \otimes B \to \mathcal{O}_S\) 表示唯一的非零垂直映射。

### 命题 3.6. 微分 \(d\tilde{w}\) 在 \(S\) 上诱导出一个 \(\mathcal{O}_S\)-模的映射：

```
\(\overline{d\tilde{w}}: \text{Sym}^k(\pi_*\mathcal{V}) \otimes \mathbb{R}^1\pi_*\mathcal{V} \to \mathcal{O}_S.\)
```

证明。通过与 (3.5) 类似的推导，函数 \(\frac{\partial \tilde{w}}{\partial x_i}\) 定义了一个 \(\mathcal{O}_S\)-模的映射：

```
\(\text{Sym}^k(\mathcal{V}) \to \mathcal{L}^\vee \otimes \omega_\pi.\)
```

与 \(\mathcal{L}\) 张量，我们得到一个映射：

```
\(\frac{\partial \tilde{w}}{\partial x_i}: \text{Sym}^k(\mathcal{V}) \otimes \mathcal{L} \to \omega_\pi.\)
```

类似地，可以定义：

```
\(w = \frac{\partial \tilde{w}}{\partial y}: \text{Sym}^k(\mathcal{V}) \otimes (\mathcal{L}^{-k} \otimes \omega_\pi) \to \omega_\pi.\)
```

对于 \(0 \le i \le r\)，令 \(\pi_i: \mathcal{V} \to \mathcal{L} \to \mathcal{L}\) 为投影到 \(\mathcal{V}\) 的第 \(i\) 个直和分量，并令 \(\pi_y: \mathcal{V} \to \mathcal{L}^{-k} \otimes \omega_\pi\) 为投影到最后一个直和分量 \(\mathcal{L}^{-k} \otimes \omega_\pi\)。那么

```
\(d\tilde{w} := \frac{1}{k+1} \left( \sum_{i=0}^r \frac{\partial \tilde{w}}{\partial x_i} \circ \text{id}_{\text{Sym}^k(\mathcal{V})} \otimes \pi_i + w \circ \text{id}_{\text{Sym}^k(\mathcal{V})} \otimes \pi_y \right)\)
```

给出了向量丛的一个映射 \(\text{Sym}^k(\mathcal{V}) \otimes \mathcal{V} \to \omega_\pi\)。通过 \(\pi: \mathcal{C} \to S\) 推前，我们得到 \(S\) 导出类中的一个态射

```
\(\overline{d\tilde{w}}: \mathbb{R}\pi_*(\text{Sym}^k(\mathcal{V}) \otimes \mathcal{V}) \to \mathbb{R}\pi_*(\omega_\pi)\)
```

与自然映射（以与 (3.4) 类似的方式定义）\(\text{nat}: \text{Sym}^k(\mathbb{R}\pi_*\mathcal{V}) \otimes \mathbb{R}\pi_*\mathcal{V} \to \mathbb{R}\pi_*(\text{Sym}^k(\mathcal{V})) \otimes \mathbb{R}\pi_*\mathcal{V} \to \mathbb{R}\pi_*(\text{Sym}^k(\mathcal{V}) \otimes \mathcal{V})\)

以及 (3.3) 中的垂直映射复合，我们得到一个态射

```
\(\text{Sym}^k(\mathbb{R}\pi_*\mathcal{V}) \otimes \mathbb{R}\pi_*\mathcal{V} \to \mathcal{O}_S[-1].\)
```

存在一个规范映射

(3.11) \(\text{Sym}^k(\pi_*\mathcal{V}) \otimes \mathbb{R}^1\pi_*\mathcal{V} \to H^1\left(\text{Sym}^k(\pi_*\mathcal{V}) \otimes \mathbb{R}\pi_*\mathcal{V}\right).\)

(3.10) 与 (3.11) 的复合给出了所需的映射。\(\square\)

### 命题 3.7. [11, Lemma 3.6.3] 以下图表交换

![](img/7f7c40051ee673381f85912431adc094_115_0.png)

其中 \(H^1(-)\) 是映射 \(B \to B/\mathbb{R}\pi_*\mathcal{V}\)。

证明。证明基于欧拉齐次函数定理，该定理指出

```
\(\tilde{w} = \frac{1}{k+1} \left( \sum_{i=0}^r x_i \cdot \frac{\partial}{\partial x_i} \tilde{w} + y \cdot w \right).\)
```

然后对局部截面进行直接计算表明，以下图表交换

![](img/7f7c40051ee673381f85912431adc094_115_1.png)

其中 \(d\tilde{w}\) 和 \(\tilde{w}\) 分别在 (3.9) 和 (3.5) 中定义，而 \(m\) 是映射 \((v_1 \otimes \cdots \otimes v_k) \otimes v \mapsto v_1 \otimes \cdots \otimes v_k \otimes v\)。

考虑以下交换图表

![](img/7f7c40051ee673381f85912431adc094_115_2.png)





下三角的交换性是 (3.12) 的结果。上梯形的交换性由下图的交换性以及伴随和投影公式共同得出。

![](img/7f7c40051ee673381f85912431adc094_116_0.png)

### 定义 3.8. [5, 定义 3.3] 设 $\mathcal{F}$ 为堆栈 $S$ 上的连贯层。$\mathcal{F}$ 的一个 *余截* 是 $\mathcal{O}_S$-模的同态

\(\sigma: \mathcal{F} \to \mathcal{O}_S.\)

给定一个余截 \(\sigma: \mathcal{F} \to \mathcal{O}_S\)，我们用 \(\{\sigma \equiv 0\}\) 表示其零点集

\(\{\sigma \equiv 0\} = \{ s \in S \mid \sigma|_s : \mathcal{F} \otimes_{\mathcal{O}_S} k(s) \to k(s) \text{ 消失} \}.\)

向量丛的映射 \(\bar{\alpha}: \text{Sym}^k(A) \otimes B \to \mathcal{O}_S\) 定义了一个余截

\(\alpha: E = \tau^*(B) \to \mathcal{O}_{\text{tot}(A)}\)

如下。给定 $E$ 的一个局部截面 $b$，定义

\(\alpha(b) := \tau^*(a) \left( \frac{a^k}{k!} \otimes b \right) \in \mathcal{O}_{\text{tot}(A)},\)

其中 \(a \in \Gamma(\text{tot}(A), \tau^*(A))\) 是范畴截面。这里我们将 \(\frac{a^k}{k!}\) 视为 \(\text{Sym}^k \tau^*(A)\) 的范畴截面。在 $U$ 上，我们现在有以下 $\mathcal{O}_U$-模的映射，

![](img/7f7c40051ee673381f85912431adc094_116_1.png)

映射 \(\widetilde{dw}\) 在 \(\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)_S^p\) 上定义了 \(\tau^*(\mathbb{R}^1\pi_*\mathcal{V})\) 的一个余截，滥用记号，我们也将其记作 $dw$：

(3.15) \(dw: \tau^*(\mathbb{R}^1\pi_*\mathcal{V}) \to \mathcal{O}_{\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)_S^p}\)

余截 $dw$ 可以用坐标表示为：

\((s, p) \mapsto \frac{1}{k+1} \left( \frac{1}{k!} \sum_{l=0}^r \frac{\partial \hat{w}}{\partial x_l}(s_0, \dots, s_r, p)\hat{s}_l + \frac{1}{k!} w(s_0, \dots, s_r)p \right).\)

其中 $(s,p) = (s_0, \dots, s_r, p)$ 是 $\text{tot}(\pi_*\mathcal{V})$ 上 $\pi_*\mathcal{V}$ 的范畴截面，$(s, \dot{p})$ 是 $\pi^*(\mathbb{R}^{l|m}\mathcal{V})$ 的一个截面。右边的表达式于是是 $\mathbb{R}^{l|m}(x_w) \cong \mathcal{O}_{\text{tot}(\mathcal{V})}(-)$ 的一个元素（参见 [5, 第 3.3 节）。

由于 $w$ 在原点处定义了一个孤立奇点，零点集

$$\left\{ (x_0, \dots, x_r) \mid w(x_0, \dots, x_r) = 0, \frac{\partial w}{\partial x_i}(x_0, \dots, x_r) = 0 \right\}$$

就是原点。因此，余截 $dw$ 恒为零仅当 $p=0$ 且 $w(s_0, \dots, s_r) = f^*(w) = 0$。但是 $\overline{\mathscr{M}}_{g,n}(X_w, d)_S \subset \overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d)_S \subset \overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d)_S^p$ 正是 $p$ 和 $f^*(w)$ 消失的零点集。我们得出：

$$\{dw \equiv 0\} = \overline{\mathscr{M}}_{g,n}(X_w, d)_S.$$

### 推论 3.9. 闭子堆栈 $Z(\beta) \cap \{\alpha \equiv 0\}$ 等于 $\overline{\mathscr{M}}_{g,n}(X_w, d)_S \subset U$。

证明。考虑 $U$ 上 $E$ 的余截 $\alpha: E \to \mathcal{O}_Y$。限制到 $Z(\beta)$ 并将该零点集与 $\overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d)_S^p$ 识别后，提议 3.7 意味着在 $Z(\beta)$ 上，余截 $\alpha$ 分解为一个满射后跟随 $d\bar{w}$。因此零点集 $Z(\beta) \cap \{\alpha \equiv 0\}$ 等于 $\{d\bar{w} \equiv 0\} = \overline{\mathscr{M}}_{g,n}(X_w, d)_S$。

## 3.3. $\mathbb{Z}_2$-局部化 Chern 字符。

在第 1 节中，我们看到给定一个带截面的向量丛，可以构造一个支持在截面零点集上的细化欧勒类。在本节中，我们描述如何将此构造推广以同时包含余截的数据。在这种情况下，细化欧勒类将支持在截面零点集与余截零点集的交集上。这是可取的，因为，正如我们所见，仅截面的零点集可能不是紧的，而截面零点集与余截零点集的交集可能是紧的。在紧空间上支持一个虚类允许我们通过在虚类上积分来定义数值不变量。

将细化欧勒类推广以包含余截最早是在 [29] 中描述的。关键是对 MacPherson 的图构造 [18, 26] 进行修改。

给定一个光滑品种 $X$ 和一个有限秩向量丛 $E$，以下恒等式成立 [18, 例 3.2.5]

(3.16) $$e(E) = \text{ch}(\wedge^\bullet E^\vee) \text{Td}(E)$$

其中 $\text{ch}$ 是 Chern 字符，Td 是 Todd 类（视为 $A_*(X)$ 的一个元素），$\wedge^\bullet E^\vee$ 是由交替和给出的 $K$-理论中的类

$$\oplus_{k=0}^{\text{rk}(E)} (-1)^k \wedge^k E^\vee.$$

该恒等式可以细化以包含一个截面 $\sigma \in \Gamma(X, E)$。定义 Koszul 复形

$$K := \wedge^{\text{rk}(E)} E^\vee \to \cdots \to \wedge^2 E^\vee \to E^\vee \to \mathcal{O}_X,$$

其中微分由关于 $\sigma$ 的缩并给出，$d(-) := -\lrcorner \sigma$。由于 $\sigma$ 在 $Z = Z(\sigma)$ 之外非消失，一个标准的线性代数练习表明该复形在 $Z(\sigma)$ 之外是精确的，即 $K$ 支持在 $Z$ 上。在此设置下，MacPherson 的图构造描述了与定义 1.2 中类似的极限过程（详情见 [18, 第 18.1 节] 和 [26]）。这定义了一个 *局部化 Chern 字符*：

$\text{ch}^{\mathbb{Z}_2}(K): A_*(X) \to A_*(Z).$

以下恒等式成立

(3.17) \(c(E, \sigma) = \text{ch}^{\mathbb{Z}_2}(K)(\text{Td}(E)),\)

其中 \(c(E, \sigma)\) 是定义 1.3 中的细化欧勒特征。

Polishchuk–Vaintrob 在 [29] 中的一个洞见是将局部化 Chern 字符的定义调整为两周期复形的情况。给定向量丛的一个无限两周期复形 \(K\)，令 \(Z\) 表示 \(K\) 的支持。在 [29] 中，一个 $\mathbb{Z}_2$-局部化 Chern 字符

\(z_{\mathbb{Z}_2} \text{ch}^{\mathbb{Z}_2}_X(K): A_*(X) \to A_*(Z).\)

该构造是原始构造的 $\mathbb{Z}_2$-分级版本。

### 定义 3.10. 假设我们有一个带截面 \(\sigma \in \Gamma(X, E)\) 的向量丛 \(E \to X\) 和一个余截 \(\rho \in \text{hom}(E, \mathcal{O}_X)\)，使得 \(\rho(\sigma) = 0\)。定义向量丛

\(F_0 := \oplus_k \wedge^{2k} E^\vee\)
\(F_{-1} := \oplus_k \wedge^{2k+1} E^\vee,\)

并定义它们之间的微分 \(d(\cdot) := - \wedge \rho + \lrcorner \sigma\)。可以验证 \(d_{i+1} \circ d_i = \text{id}_F \cdot \rho(\sigma) = 0\)。用 \(\{\rho, \sigma\}\) 表示向量丛的两周期复形：

\(\{\rho, \sigma\} := \cdots \to F_{-1} \xrightarrow{d_{-1}} F_0 \xrightarrow{d_0} F_{-1} \xrightarrow{d_{-1}} F_0 \to \cdots .\)

[30, Lemma 1.4.1] 表明 \(\{\rho, \sigma\}\) 的支持是 \(Z(\sigma) \cap \{\rho \equiv 0\}\)。复形 \(\{\rho, \sigma\}\) 可以看作是包含余截的 Koszul 复形的两周期推广；我们将其称为 *两周期 Koszul 复形*。

## 3.4. 虚类。

让我们现在回到第 3.2 节的设置。在假设 3.5 下，我们有一个向量丛 \(E \to U\)，以及一个截面 \(\beta \in \Gamma(U, E)\) 和一个余截 \(\alpha \in \text{hom}(E, \mathcal{O}_U)\)。

### 提议 3.11. [30, Lemma 4.2.6] 函数 \(\alpha(\beta)\) 恒为零。

证明。回顾定义 3.2，\(U\) 是 \(\text{tot}(A)\) 的一个开子集，\(A \xrightarrow{\delta} B\) 是 $S$ 上向量丛的一个两项复形，$E$ 是通过映射 \(\tau: \text{tot}(A) \to S$ 将 $B$ 拉回得到的，\(\beta \in \Gamma(\text{tot}(A), E)\) 是由 \(\delta\) 诱导的截面。

首先注意，截面 \(\beta\) 等于 \(\tau^*\sigma\)，其中 \(a \in \Gamma(\text{tot}(A), \tau^*(A))\) 是范畴截面。复合 \(\alpha(\beta)\) 由 \(\tau^*\tilde{\alpha}\left(\frac{a^k}{k!} \otimes \tau^*\delta(a)\right)\) 给出，其中 \(\tilde{\alpha}\) 在 (3.6) 中定义。另一方面，\(\frac{a^k}{k!} \otimes \tau^*\delta(a)\) 等于 \(\tau^*d_{k+1}\left(\frac{a^{k+1}}{(k+1)!}\right)\)。由 (3.6) 的第一个交换方图，

\(\alpha(\beta) = \tau^*(\tilde{\alpha} \circ d_{k+1})\left(\frac{a^{k+1}}{(k+1)!}\right) = 0.\)

由提议 3.11，我们可以如上构造两周期 Koszul 复形 \(\{\alpha, \beta\}\)。\(\{\alpha, \beta\}\) 的支持由 \(Z(\beta) \cap \{\alpha \equiv 0\}\) 给出，由推论 3.9，它是 \(\overline{\mathcal{M}}_{g,n}(X_w, d)_S\)。与 (3.17) 类似，我们作如下定义。





**定义 3.12.** 令 $\mathscr{M}_w := \overline{\mathscr{M}}_{g,n}(X_w, d)_S$。定义虚类
\[
[\overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d)_S]^{vir} := z_* ch_U^{\overline{\mathscr{M}}_w}(\{\alpha/\beta\})(Td(E)) \in A_*(\overline{\mathscr{M}}_{g,n}(X_w, d)_S).
\]

**注释 3.13.** 如果对 $S = \mathfrak{B}un^o_{g,n,d}$ 成立假设 3.5，我们将得到一个虚类
\[
[\overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d)]^{vir} \in A_*(\overline{\mathscr{M}}_{g,n}(X_w, d)).
\]

不幸的是，在这种情况下假设 3.5 可能不成立。在第 4 节中，我们将解释如何克服这一困难。

## 4. 技术假设与“两步程序”

在 $\overline{\mathscr{M}}_{g,n}(X_w, d)$ 上使用第 3.4 节的方法构造虚类，将要求假设 3.5 对 $\mathfrak{B}un^o_{g,n,d}$ 成立。这一点尚不为人知，且很可能不成立。在本节中，我们将描述一种“两步程序”来绕过该问题。有关详情和一般表述，参见 [11] 的第 4 节。

### 4.1. 步骤 1：射影嵌入。

我们首先将 $\overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d)$ 嵌入到（更大的稳定映射空间的光滑部分）中。

考虑稳定化映射：

\[
\text{st}: \mathfrak{B}un^o_{g,n,d} \to \overline{\mathscr{M}}_{g,n},
\]

它忘记线丛 $\mathcal{L}$ 并稳定化曲线。令 $\tilde{\mathfrak{st}}: \mathfrak{C} \to \mathcal{C}_{st}$ 表示在普适曲线 $\mathfrak{B}un^o_{g,n,d} \to \overline{\mathscr{M}}_{g,n}$ 之间的映射。与德林菲尔德-穆福德叠 $\mathcal{C}_{st}$ 相关的粗基空间 $\mathcal{C}_{st}$ 是射影的，因此可以嵌入到 $\mathbb{P}^{N-1}$ 中。我们得到下面的交换图：

![](img/7f7c40051ee673381f85912431adc094_119_0.png)

令 $\mathcal{N} \to \mathfrak{C}$ 表示线丛 $\mathcal{N} = \tilde{\mathfrak{st}}^* \circ \rho^*(\mathcal{O}_{\mathbb{P}^{N-1}}(1))$。可以选择合适的射影嵌入 $\mathcal{C}_{st} \subset \mathbb{P}^{N-1}$，使得 $\mathcal{L} \otimes \mathcal{N}$ 是 $\pi$-无上同调的。考虑欧拉序列

\[
0 \to \mathcal{O}_{\mathbb{P}^{N-1}} \to \mathcal{O}_{\mathbb{P}^{N-1}}(1)^{\oplus N} \to T\mathbb{P}^{N-1} \to 0.
\]

将其拉回到 $\mathfrak{C}$ 并与 $\mathcal{V}_1 = \mathcal{L}^{\oplus N+1}$ 张量，我们得到

\[
0 \to \mathcal{V}_1 \to \mathcal{M}^{\oplus M} \to \mathcal{Q} \to 0
\]

其中 $\mathcal{M} := \mathcal{L} \otimes \mathcal{N}$，$M = (r+1)N$ 且 $\mathcal{Q} = \mathcal{V}_1 \otimes \tilde{\mathfrak{st}}^* \circ \rho^*(T\mathbb{P}^{N-1})$。通过 $\pi$ 推前，我们在 $\mathfrak{B}un^o_{g,n,d}$ 上得到长精确序列：

(4.1)
\[
0 \to \pi_*(\mathcal{V}_1) \to \pi_*(\mathcal{M}^{\oplus M}) \to \pi_*(\mathcal{Q}) \to \mathbb{R}^1\pi_*(\mathcal{V}_1) \to 0
\]

其中最后几项为零，因为 $\mathcal{M}$ 被构造为 $\pi$-无上同调的。令

\[
A'_1 := \pi_*(\mathcal{M}(-M)),
\]
\[
B'_1 := \pi_*(\mathcal{Q}),
\]

我们看到 $[A'_1 \to B'_1]$ 是 $\mathbb{R}\pi_*(\mathcal{V}_1)$ 的由向量丛组成的两项分辨率。我们还得到一个嵌入 $\text{tot}(\tau_*\mathcal{V}_1)$ 在 $\text{tot}(A'_1)$ 中。令

\[
\tau: \text{tot}(A'_1) \to \mathbf{Bun}_{g,n,d}
\]

表示忘记截面的映射。那么 $\text{tot}(\tau_*\mathcal{V}_1)$ 是由映射 $A'_1 \to B'_1$ 诱导的截面 $\beta_1 \in \Gamma(\text{tot}(A'_1), \tau^*(B'_1))$ 的零点集。

通过拉回欧拉序列的首几项得到的 $\mathcal{N}^{\oplus N}$ 的截面是无处消失的。因此，无处消失的 $\mathcal{V}_1$ 截面被映射到 $\mathcal{M}^{\oplus N}$ 的无处消失截面。令 $U_1$ 为 $\text{tot}(A'_1)$ 的开放子叠，由 $\mathcal{M}^{\oplus M}$ 的无处消失截面组成。注意，这些截面对应于某个次数 $e$ 的映射到 $\mathbb{P}^{M-1}$。这使得 $U_1$ 成为 $\overline{\mathcal{M}}_{g,n}(\mathbb{P}^{M-1}, e)$ 的一个开放子集。按构造，$U_1$ 是一个光滑的德林菲尔德-穆福德叠，位于 $\overline{\mathcal{M}}_{g,n}(\mathbb{P}^{M-1}, e)$ 的光滑处。令 $\overline{U_1}$ 表示 $U_1$ 在 $\overline{\mathcal{M}}_{g,n}(\mathbb{P}^{M-1}, e)$ 中的闭包。$\beta_1|_{U_1}$ 的零点集等于 $\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)$。我们有

### 4.2. 步骤 2：可容分辨率。

下一步是构造第二个分辨率，这次是 $U_1$ 上的 $\tau^*(\mathbb{R}\pi_*\mathcal{V})$ 的分辨率。因为 $\overline{U_1}$ 具有射影粗模空间，可以这样做，使得映射 $\hat{\alpha}$ 在复形层面得以实现。

令 $\pi_{U_1}: \mathcal{C}_{U_1} \to U_1$ 和 $\pi_{\overline{U_1}}: \mathcal{C}_{\overline{U_1}} \to \overline{U_1}$ 分别表示在 $U_1$ 和 $\overline{U_1}$ 上的普适曲线。令 $\mathcal{C}_{U_1}, \mathcal{N}_{U_1}$ 和 $\mathcal{M}_{U_1}$ 表示从 $\overline{\mathcal{C}}$ 到 $\mathcal{C}_{U_1}$ 的 $\mathcal{L}, \mathcal{N}$ 和 $\mathcal{M}$ 的拉回。这些线丛自然地扩展到 $\overline{U_1}$ 上的线丛 $\mathcal{L}_{\overline{U_1}}, \mathcal{N}_{\overline{U_1}}$ 和 $\mathcal{M}_{\overline{U_1}}$，如下所示。由于 $\overline{U_1} \subset \overline{\mathcal{M}}_{g,n}(\mathbb{P}^{M-1}, e)$，存在一个普适映射 $f: \mathcal{C}_{\overline{U_1}} \to \mathbb{P}^{M-1}$。定义 $\mathcal{M}_{\overline{U_1}}$ 为 $\mathcal{O}_{\mathbb{P}^{M-1}}(1)$ 的拉回。另一方面，从忘记 $f$ 并稳定化曲线，我们得到一个映射 $\overline{U_1} \subset \overline{\mathcal{M}}_{g,n}(\mathbb{P}^{M-1}, e) \to \overline{\mathcal{M}}_{g,n}$，从而得到一个映射

\[
\mathcal{C}_{\overline{U_1}} \to \mathcal{C}_{\text{st}} \to \mathcal{C}_{\text{st}} \dashrightarrow \mathbb{P}^{N-1}.
\]

定义 $\mathcal{N}_{\overline{U_1}}$ 为 $\mathcal{O}_{\mathbb{P}^{N-1}}(1)$ 的拉回。最后，定义

\[
\mathcal{L}_{\overline{U_1}} := \mathcal{M}_{\overline{U_1}} \otimes \mathcal{N}_{\overline{U_1}}^{\vee}.
\]

线丛 $\mathcal{L}_{\overline{U_1}} \to \mathcal{C}_{\overline{U_1}}$ 是前稳定曲线族 $\mathcal{C}_{\overline{U_1}} \to \overline{U_1}$ 上的次数 $d$ 线丛，因此存在一个诱导映射 $\overline{U_1} \to \mathbf{Bun}_{g,n,d}$，当限制到 $U_1 \subset \overline{U_1}$ 时，它恢复了忘记映射 $U_1 \to \mathbf{Bun}_{g,n,d}^0 \subset \mathbf{Bun}_{g,n,d}$。

令

\[
\mathcal{V}_{\mathcal{U}_1, 1} := \mathcal{L}_{\overline{U_1}}^{\oplus r+1},
\]
\[
\mathcal{V}_{\mathcal{U}_1, 2} := \mathcal{L}_{\overline{U_1}}^{\otimes k} \otimes \omega_{\mathcal{X}_{\overline{U_1}}/\text{log}},
\]

并定义

\[
\mathcal{V}_{\mathcal{U}_1} := \mathcal{V}_{\mathcal{U}_1, 1} \oplus \mathcal{V}_{\mathcal{U}_1, 2}.
\]

令 $\mathcal{V}_{\mathcal{U}_1, 1}, \mathcal{V}_{\mathcal{U}_1, 2}$ 和 $\mathcal{V}_{\mathcal{U}_1}$ 表示相应的限制到 $\mathcal{C}_{U_1}$。

利用 $\overline{U}_1$ 是射影粗基空间这一事实，我们可以用两项向量丛复形来分辨率 $\mathcal{V}_{U_1}$，使得映射 $\bar{\alpha}$ 在复形层面得以实现。

**提议 4.1.** [11, 提议 3.5.2] 在 $\overline{U}_1$ 上，存在分辨率

\[
[A''_{U_1, 1} \to B''_{U_1, 1}] \to \mathbb{R}\pi_*(\mathcal{V}_{U_1, 1}),
\]
\[
[A''_{U_1, 2} \to B''_{U_1, 2}] \to \mathbb{R}\pi_*(\mathcal{V}_{U_1, 2})
\]

使得，如果我们令

\[
[A''_{U_1} \to B''_{U_1}] := [A''_{U_1, 1} \oplus A''_{U_1, 2} \to B''_{U_1, 1} \oplus B''_{U_1, 2}],
\]

则存在一个映射

\[
\bar{\alpha}: \text{Sym}^k(\mathcal{A}''_{U_1} \otimes \mathcal{B}''_{U_1}) \to \mathcal{O}_{\overline{U}_1}
\]

使其在 $\overline{U}_1$ 上嵌入图 (3.6) 并在复形层面实现提议 3.3 中的映射。

令

\[
A''_{U_1, 1} \to B''_{U_1, 1},
\]
\[
A''_{U_1, 2} \to B''_{U_1, 2},
\]

表示

\[
A''_{U_1, 1} \to B''_{U_1, 1},
\]
\[
A''_{U_1, 2} \to B''_{U_1, 2},
\]

到 $U_1$ 的限制。令

\[
A'_{U_1, 1} := \tau^{-r}(\mathcal{A}'_1),
\]
\[
B'_{U_1, 1} := \tau^{-r}(\mathcal{B}'_1).
\]

在派生类别 $D(U_1)$ 中，我们有等价

\[
[A''_{U_1, 1} \to B''_{U_1, 1}] \simeq [A'_{U_1, 1} \to B'_{U_1, 1}].
\]

通过标准论证（参见 [11] 的引理 3.6.5），存在另一个分辨率 $[A_{U_1} \to B_{U_1}]$ 的 $\mathbb{R}\pi_*(\mathcal{V}_{U_1, 1})$ 和一个屋顶图

![](img/7f7c40051ee673381f85912431adc094_121_0.png)

其中两项复形的对角映射是准同构。考虑 $\mathbb{R}\pi_*(\mathcal{V}_{U_1})$ 的分辨率，给出为

\[
[A_{U_1} \to B_{U_1}] := [A_{U_1, 1} \oplus A''_{U_1, 2} \to B_{U_1, 1} \oplus B''_{U_1, 2}].
\]

通过将提议 4.1 中的映射 $\bar{\alpha}$ 与 (4.2) 的左对角映射复合，我们得到映射（滥用记号，我们也将其记为 $\bar{\alpha}$）

(4.3)
\[
\bar{\alpha}: \text{Sym}^k(\mathcal{A}_{U_1}) \otimes \mathcal{B}_{U_1} \to \mathcal{O}_{U_1}.
\]

该映射在 $U_1$ 上嵌入图 (3.6) 并在复形层面实现提议 3.3 中的映射。





考虑形态 $\tilde{\tau}: \text{tot}(A_{U_1}) \to U_1$，它遗忘 $A_{U_1}$ 的截面。定义 $E := \tilde{\tau}^*(B_{U_1})$。映射 $[A_{U_1} \to B_{U_1}]$ 定义了一个截面 $\beta \in \Gamma(\text{tot}(A_{U_1}), E)$，而映射 (4.3) 中的 $\bar{\alpha}$ 定义了一个余截面 $\alpha \in \text{hom}(E, \mathcal{O}_{\text{tot}(A_{U_1})})$。

函数 $\alpha(\beta)$ 根据提议 3.11 等于零。因此，我们可以如定义 3.10 所示定义二周期复合 $(\alpha, \beta)$。

## 4.3. 削减程序。

空间 $\text{tot}(A_{U_1})$ 位于 $U_1 \subset \text{tot}(A'_1)$ 之上，因此 $\text{tot}(A_{U_1}) \to \mathfrak{Bu}^\circ_{g,n,d}$ 的相对方向为 $\text{rank}(A_{U_1}) + \text{rank}(A'_1)$。如果我们将 $E = \tilde{\tau}^*(B_{U_1})$ 视为阻塞丛，则在 $\mathfrak{Bu}^\circ_{g,n,d}$ 上的相对虚拟维数为 $\text{rank}(A_{U_1}) - \text{rank}(B_{U_1}) + \text{rank}(A'_1) = \chi(\mathbb{R}\pi_*\mathcal{V}) + \text{rank}(A'_1)$，这比实际值大了 $\text{rank}(A'_1)$。这种过度计数是由于我们对 $\mathbb{R}\pi_*\langle V_1 \rangle$ 进行了两次分辨所致。我们必须通过选择一个适当的闭子集来纠正这种冗余，其共维等于 $\text{rank}(A'_1)$。

我们有标准截面 $\text{taut} \in \Gamma(\text{tot}(A_{U_1}), \tilde{\tau}^*(A_{U_1}))$ 和 $\text{taut}' \in \Gamma(U_1, A'_{U_{1,1}})$。令 $f_1: A_{U_1,1} \to A'_{U_{1,1}}$ 表示 (4.2) 中的满射。考虑截面 $\xi := \tilde{\tau}^*(f_1) \circ \text{taut} - \tilde{\tau}^*(\text{taut}') \in \Gamma(\text{tot}(A_{U_1}), \tilde{\tau}^*(A'_{U_{1,1}}))$。

### 定义 4.2.
定义 $\text{tot}(A_{U_1})$ 的子堆栈 $\square := \{\xi = 0\}$。

根据 $\xi$ 的定义，$\square$ 由三元组 $(a_1, a_1, a_2)$ 组成，其中 $a'_1 \in U_1 \subset \text{tot}(A'_1)$，$a_1 \in \text{tot}(A_{U_1,1})|_{a'_1}$，且 $a_2 \in \text{tot}(A_{U_1,2})|_{a'_1}$ 满足 $f_1(a_1) = a'_1$。由于 $f_1$ 是满射，$\square$ 在 $\mathfrak{Bu}^\circ_{g,n,d}$ 上将是光滑的，相对维数为 $\text{rank}(A_{U_1})$。

令 $\iota: \square \hookrightarrow \text{tot}(A_{U_1})$ 表示包含映射。

### 定义 4.3.
定义基本二周期 Koszul 复合 $K_{g,n,d} := \iota^*(\alpha, \beta)$。

$K_{g,n,d}$ 的项由 $\iota^*(E)$ 的外幂组成。

### 提议 4.4.
*$K_{g,n,d}$ 的支持包含于* $\overline{\mathcal{M}}_{g,n}(X_w, d)$。

**证明。** 根据 [30, Lemma 1.4.1]，$\text{supp}(K_{g,n,d}) = Z(\iota^*(\beta)) \cap \{\iota^*(\alpha) \equiv 0\}$。

在 $\text{tot}(A_{U_1})$ 中限制到 $\square$ 之后，位点 $Z(\iota^*(\beta))$ 等于 $\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d')$。根据推论 3.9，它与 $\{\iota^*(\alpha) \equiv 0\}$ 的交集等于 $\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)^0 \cap \{d\bar{w} \equiv 0\} = \overline{\mathcal{M}}_{g,n}(X_w, d)$。

### 定义 4.5.
令 $\mathscr{M}_n = \overline{\mathcal{M}}_{g,n}(X_w, d)$。定义虚类
$[\mathscr{M}_{g,n}(\mathbb{P}^r, d^p)]^{\text{vir}} := \mathbb{Z}_2^{\text{ch}} \text{ch}_{\mathscr{M}_{X_w}}^X(K_{g,n,d})(\text{Td}(*(E))) \in A_*(\overline{\mathscr{M}}_{g,n}(X_w, d))$。

定义 4.5 给出了超曲面稳定映射空间上的虚基本类的一种新构造，它将精细欧勒类推广到二周期复合。我们不加证明地陈述两个比较结果，以表明该类与虚基本类的先前构造一致。

### 提议 4.6.
[11, Proposition 6.1.7] 虚类 $[\overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d^p)]^{\text{vir}}$ 与 [5] 中 Chang-Li 定义的余截面定位虚基本类一致。

证明使用了 [6] 的结果，以及提议 3.7 中描述的 \(\tilde{\alpha}\) 与 \(\widetilde{dw}\) 的兼容性。

另一方面，已经表明余截面定位虚基本类与 Behrend-Fantechi 的原始虚基本类一致。

### 提议 4.7.
[5,7,22] [5] 的余截面定位虚基本类等于 Behrend-Fantechi 虚基本类，相差一个符号 \((-1)^{\chi(E^{\otimes g})}\)。

在 [5, Theorem 1.1] 中，Chang-J. Li 证明了在五重三重体稳定映射且 \(n=0\) 的情况下，虚类的次数一致。在 [22, Theorem 3.2] 和 [7, Theorem 1.1] 中，Kim-Oh 和 Chang-M.-L. Li 证明了虚类本身一致。

## 5. 结论与进一步方向

在这些笔记中，我们使用了二周期 Koszul 复合和定位顶 Chern 类，为射影超曲面的 Gromov-Witten 理论虚基本类提供了一种新构造。该方法最初由 Polishchuk-Vaintrob 在 [29] 中发展，其中这些思想被用于给出 spin 曲线模量空间上 Witten 顶 Chern 类的数学定义。

事实上，上述方法的适用范围比这里所讨论的更为一般。可以使用此类技术的一般情境是测距线性西格玛模型 (GLSM)。这既包括完全交叉的 Gromov-Witten 理论，也包括奇异性的 FJRW 理论作为特例。有关 GLSM 数学理论的详细描述，以及在某些情况下构造相应的枚举不变量，请参见 [16]。

尽管 GLSM 对数学家来说不如 Gromov-Witten 理论熟悉，但 GLSM 自然出现的一个场景是通过镜像对称与 Gromov-Witten 理论的壁跨越对应。最著名的例子是 [8,9,24] 的 Landau-Ginzburg/Calabi-Yau 对应，它关联了五重体的 Gromov-Witten 理论和 FJRW 理论。涉及更奇特的 GLSM（称为混合模型）的类似结果出现在 [13]。

与超曲面的 Gromov-Witten 理论相比，对于 FJRW 理论和一般混合模型 GLSM，需要比二周期 Koszul 复合更一般的构造来定义相应的枚举理论。在这种一般性水平上，二周期复合被所谓的矩阵分解所取代。这种构造首先在 [30] 的 FJRW 理论中完成。它在 [11] 中推广到混合模型 GLSM。

## 致谢

这些笔记基于在 2018 年枚举几何“跨越壁垒”夏季工作坊上的一系列讲座，而这些讲座又基于论文 [1]。我感谢工作坊的组织者 T. Jarvis、N. Priddis 和 Y. Ruan，以及项目经理 D. Coffman，他承担了大量工作，使工作坊取得了巨大成功。我感谢我在 [1] 上的合作者 I. Ciocan-Fontanine、D. Favero、J. Guéré 和 B. Kim。我感谢明尼苏达大学数学系在撰写 [1] 期间多次延长的合作会议中提供其设施。我感谢 T. Jarvis 和 Y. Ruan 就他们优美的 GLSM 构造进行了许多富有启发性的讨论。最后，我感谢裁判提供反馈并对本手稿的初稿提出了许多改进意见。

## 参考文献

- [1] K. Behrend, _代数几何中的 Gromov-Witten 不变量_, Invent. Math. **127** (1997), no. 3, 601-617. DOI 10.1007/s002220050132. MR1431140
- [2] K. Behrend, _代数 Gromov-Witten 不变量_, New trends in algebraic geometry (Warwick, 1996), London Math. Soc. Lecture Note Ser., vol. 264, Cambridge Univ. Press, Cambridge, 1999, pp. 19-70. DOI 10.1017/CBO9780511752154.004. MR1714820
- [3] K. Behrend 和 B. Fantechi, _内在法范锥_, Invent. Math. **128** (1997), no. 1, 45-88. DOI 10.1007/s002220050136. MR1437495
- [4] Raoul Bott 和 Loring W. Tu, _代数拓扑中的微分形式_, Graduate Texts in Mathematics, vol. 82, Springer-Verlag, New York-Berlin, 1982. MR658304
- [5] Huai-Liang Chang 和 Jun Li, _带场稳定映射的 Gromov-Witten 不变量_, Int. Math. Res. Not. IMRN **16** (2012), 4163-4217. DOI 10.1093/imrn/rnr186. MR2975379
- [6] Huai-Liang Chang, Jun Li 和 Wei-Ping Li, _通过余割定位的 Witten 顶 Chern 类_, Invent. Math. **200** (2015), no. 3, 1015-1063. DOI 10.1007/s00222-014-0549-5. MR3341843
- [7] Huai-Liang Chang 和 Mu-Lin Li, _带场稳定准映射的不变量_, Trans. Amer. Math. Soc. **373** (2020), no. 5, 3669-3691. DOI 10.1090/tran/8011. MR4082252
- [8] Alessandro Chiodo, Hiroshi Iritani 和 Yongbin Ruan, _Landau-Ginzburg/Calabi-Yau 对应、全局镜像对称与 Orlov 等价_, Publ. Math. Inst. Hautes Études Sci. **119** (2014), 127-216. DOI 10.1007/s10240-013-0056-z. MR3210178
- [9] Alessandro Chiodo 和 Yongbin Ruan, _通过辛变换的五重三重体 Landau-Ginzburg/Calabi-Yau 对应_, Invent. Math. **182** (2010), no. 1, 117-165. DOI 10.1007/s00222-010-0260-0. MR2767282
- [10] Ionuţ Ciocan-Fontanine 和 Bumsig Kim, _稳定托里克准映射的模量栈_, Adv. Math. **225** (2010), no. 6, 3022-3051. DOI 10.1016/j.aim.2010.05.023. MR2729000
- [11] Ionuţ Ciocan-Fontanine, David Favero, Jérémié Guéré, Bumsig Kim 和 Mark Shoemaker, _GLSM 的基本分解，第一部分：构造_, preprint: `arXiv:1802.05247`, 2018.
- [12] Ionuţ Ciocan-Fontanine, Bumsig Kim, 和 Davesh Maulik, _稳定准映射到 GIT 商_, J. Geom. Phys. **75** (2014), 17-47. DOI 10.1016/j.geomphys.2013.08.019. MR3126932
- [13] Emily Clader, _完全交叉 X_<sub>3_,_3</sub> 和 X_<sub>2_,_2_,_2_,_2</sub> 的 Landau-Ginzburg/Calabi-Yau 对应_, Adv. Math. **307** (2017), 1-52. DOI 10.1016/j.aim.2016.11.010. MR3590512
- [14] David A. Cox 和 Sheldon Katz, _镜像对称与代数几何_, Mathematical Surveys and Monographs, vol. 68, American Mathematical Society, Providence, RI, 1999. MR1677117
- [15] Huijun Fan, Tyler Jarvis, 和 Yongbin Ruan, _Witten 方程、镜像对称与量子奇异性理论_, Ann. of Math. (2) **178** (2013), no. 1, 1-106. DOI 10.4007/annals.2013.178.1.1. MR3043578





[16] Hajimu Fan, Tyler J. Jarvis, and Yongbin Ruan, *测距线性西格玛模型的数学理论*, Geom. Topol. **22** (2018), no. 1, 235-303. DOI 10.2140/gt.2018.22.235. MR 3720944

[17] Kenji Fukaya and Kaoru Ono, *Arnold猜想与Gromov-Witten不变量*, Topology **38** (1999), no. 5, 933-1048. DOI 10.1016/S0040-9383(98)00042-1. MR1688434

[18] William Fulton, *交集理论*, 第2版, Ergebnisse der Mathematik und ihrer Grenzgebiete. 3. Folge. A Series of Modern Surveys in Mathematics [Results in Mathematics and Related Areas. 3rd series. A Series of Modern Surveys in Mathematics], vol. 2, Springer-Verlag, Berlin, 1998. MR1644323

[19] W. Fulton and R. Pandharipande, *稳态映射与量子共轭论笔记*, Algebraic geometry--Santa Cruz 1995, Proc. Sympos. Pure Math., vol. 62, Amer. Math. Soc., Providence, RI, 1997, pp. 45-96. DOI 10.1090/pspum/062.2/1492534. MR1492534

[20] A. Grothendieck, *代数几何纲要. III. 连贯层的上同调学研究. II (法语)*, Inst. Hautes Études Sci. Publ. Math. **17** (1963), 91. MR0163911

[21] Robin Hartshorne, *代数几何*, Springer-Verlag, New York-Heidelberg, 1977, 数学研究生教材, No. 52. MR0463157

[22] Bumsig Kim and Jeongseok Oh, *2周期复形的定域手征字符*, preprint arXiv:1804.03774, 2018.

[23] Joachim Kock and Israel Vainsencher, *量子共轭论邀请*, Progress in Mathematics, vol. 249, Birkhäuser Boston, Inc., Boston, MA, 2007, Kontsevich关于理性平面曲线的公式. MR2326580

[24] Young-Hoon Kiem and Jun Li, *通过蠕变变换的Landau-Ginzburg-CY对应的低次数* (英语，附英文和法文摘要), Ann. Sci. Éc. Norm. Supér. (4) **49** (2016), no. 6, 1403-1443. DOI 10.24033/asens.2312. MR3592361

[25] Jun Li and Gang Tian, *代数簇的虚模循与Gromov-Witten不变量*, J. Amer. Math. Soc. **11** (1998), no. 1, 119-174. DOI 10.1090/S0894-0347-98-00250-1. MR 1467172

[26] R. D. MacPherson, *奇异代数簇的Chern类*, Ann. of Math. (2) **100** (1974), 423-432. DOI 10.2307/1971080. MR361141

[27] Brian Osserman, *分支与基变换笔记*, `https://www.math.ucdavis.edu/osserman/classes/256C/notes/ramification.pdf`

[28] R. Pandharipande and R. P. Thomas, *计数曲线的13/2种方法*, Moduli spaces, London Math. Soc. Lecture Note Ser., vol. 411, Cambridge Univ. Press, Cambridge, 2014, pp. 282-333. MR3221298

[29] Alexander Polishchuk and Arkady Vaintrob, *Witten顶Chern类的代数构造*, Advances in algebraic geometry motivated by physics (Lowell, MA, 2000), Contemp. Math., vol. 276, Amer. Math. Soc., Providence, RI, 2001, pp. 229-249. DOI 10.1090/conm/276/04232. MR1837120

[30] Arkady Polishchuk and Arkady Vaintrob, *矩阵分解与上同调场论*, J. Reine Angew. Math. **714** (2016), 1-122. DOI 10.1515/crelle-2014-0024. MR3491884

[31] Yongbin Ruan, *虚邻域与伪全纯曲线*, Proceedings of 6th Gökova Geometry-Topology Conference, Turkish J. Math. **23** (1999), no. 1, 161-231. MR1701645

[32] Edward Witten, *二维N = 2理论的相位*, Mirror symmetry, II, AMS/IP Stud. Adv. Math., vol. 1, Amer. Math. Soc., Providence, RI, 1997, pp. 143-211. MR1416338

# 2周期复形的定域Chern字符与虚循

Jeongseok Oh

摘要：本调查笔记基于2018年5月Snowbird研讨会“枚举几何中的跨越墙壁”上的报告。我们解释了2周期复形的定域Chern字符的定义、其性质及其在Gromov-Witten理论中的应用。为此，我们解释了2周期复形的定域Chern字符如何诱导出一个虚基本类。

## 1. 引言

设 \( Q \) 为复数域 \( \mathbb{C} \) 上的光滑射影品种。稳态映射的模空间 \( \overline{\mathcal{M}}_{g,k}(Q,d) \) 是从属为 \( g \)、带有互异 \( k \) 个标记点的光滑曲线到 \( Q \) 的次数为 \( d \in H_2(Q;\mathbb{Z}) \) 的映射的模空间 \( \mathcal{M}_{g,k}(Q,d) \) 的一个紧化。更准确地说，\( \overline{\mathcal{M}}_{g,k}(Q,d) \) 是 \( \mathbb{C} \) 上的一个真的Deligne-Mumford（DM，下同）堆栈，它将 \( \mathcal{M}_{g,k}(Q,d) \) 作为开放子堆栈包含。通过形变理论的论证，\( \overline{\mathcal{M}}_{g,k}(Q,d) \) 的虚维度为

\(\text{vdim} := c_1(T_Q) \cap d + (1-g)(\dim Q - 3) + k,\)

其中 \( c_1 \) 表示第一Chern类。对 \( Q \) 的Gromov-Witten理论的一个起点是获得模空间 \( \overline{\mathcal{M}}_{g,k}(Q,d) \) 的一个循（或同调）类，它以某种方式与 \( \overline{\mathcal{M}}_{g,k}(Q,d) \) 的形变理论相关（这意味着这样的循的次数必须是vdim；我们将在3.1节和4.1节中简要说明）。通过与该循的帽积，或通过正态态射对该类积的前推，我们得到 \( Q \) 的Gromov-Witten势、\( Q \) 的Gromov-Witten理论的上同调场论等。该循在[2]中构造，并记为

\([ \overline{\mathcal{M}}_{g,k}(Q,d))^{vir} \in A_{\text{vdim}}(\overline{\mathcal{M}}_{g,k}(Q,d))_{\mathbb{Q}} (\text{or } H_{2\text{vdim}}(\overline{\mathcal{M}}_{g,k}(Q,d); \mathbb{Q})),\)

其中 \( A(-) \) 表示Chow群（Chow群的定义见[9, 15]），\( A(-)_{\mathbb{Q}} \) 表示 \( A(-) \otimes_{\mathbb{Z}} \mathbb{Q} \)。

尽管对于光滑射影 \( Q \)，Gromov-Witten理论总是定义良好的（在 \([\overline{\mathcal{M}}_{g,k}(Q,d))^{vir}\) 自然定义的意义上），但一般来说要进一步研究它并不容易。当 \( Q \) 是由约化代数群 \( G \) 在复数向量空间 \( V \) 上的GIT商 \( V // G = [V^{ss}/G] \) 中的（局部）完全交集时，我们有另一个框架来研究 \(\overline{Q}_k\) 的Gromov-Witten理论，这被称为测距线性西格玛模型。该模型为每个 \( g, k \) 和 \( d \in H_2(V // G; \mathbb{Z}) \) 定义了一个模空间 \(\overline{\mathcal{M}}_{g,k}(V // G, d)^p\)，它是一个DM堆栈（但通常不是真的）。该模空间由 \(\overline{\mathcal{M}}_{g,k}(V // G, d)\) 中的一个对象参数化，并附带由嵌入 \(Q \subset V // G\) 的数值信息确定的一些额外数据；我们将在4.1节中看到详细内容。注意，额外数据在 \(\overline{\mathcal{M}}_{g,k}(V // G, d)\) 的每个点上构成一个向量空间，其秩定义了 \(\overline{\mathcal{M}}_{g,k}(V // G, d)\) 上的一个上半连续函数。因此，\(\overline{\mathcal{M}}_{g,k}(V // G, d)^p\) 在 \(\overline{\mathcal{M}}_{g,k}(V // G, d)\) 的一个层化上由向量束分解。因此，\(\overline{\mathcal{M}}_{g,k}(V // G, d)^p\) 通常比 \(\overline{\mathcal{M}}_{g,k}(Q, d)\) 具有更多的对称性。还要注意，额外数据的设计是为了满足 \(\overline{\mathcal{M}}_{g,k}(V // G, d)^p\) 的虚维度（由形变理论期望）为 vdim。类

\([\overline{\mathcal{M}}_{g,k}(V // G, d)^p]^{vir} \in A_{vdim}(\overline{\mathcal{M}}_{g,k}(V // G, d)^p)_\mathbb{Q},\)

由[2]中的方法定义，可以定域化到类

\([\overline{\mathcal{M}}_{g,k}(V // G, d)^p]^{loc} \in A_{vdim}(\overline{\mathcal{M}}_{g,k}(Q, d))_\mathbb{Q},\)

由共截形定域化方法定义（构造见[11]）。换句话说，我们得到循的等价

\(i_*[\overline{\mathcal{M}}_{g,k}(V // G, d)^p]^{loc} = [\overline{\mathcal{M}}_{g,k}(V // G, d)^p]^{vir},\)

其中 \(i : \overline{\mathcal{M}}_{g,k}(Q, d) \rightarrow \overline{\mathcal{M}}_{g,k}(V // G, d) \rightarrow \overline{\mathcal{M}}_{g,k}(V // G, d)^p\) 是一个嵌入，由由 \(Q \subset V // G\) 诱导的嵌入与由零截面 \(\overline{\mathcal{M}}_{g,k}(V // G, d) \mapsto \overline{\mathcal{M}}_{g,k}(V // G, d)^p\) 定义的嵌入的复合定义。在[12]中，证明了我们有循的等价

(1.1) \([\overline{\mathcal{M}}_{g,k}(Q, d)]^{vir} = \pm [\overline{\mathcal{M}}_{g,k}(V // G, d)^p]^{vir}_{loc},\)

（明确表述见定理4.1和注4.2）。这里，同调类 \(d\) 在 \(H_2(V // G; \mathbb{Z})\) 中，左边的 \(\overline{\mathcal{M}}_{g,k}(Q, d)\) 是所有满足 \(i_*\beta = d\) 的类 \(\beta\) 上的 \(\overline{\mathcal{M}}_{g,k}(Q, \beta)\) 的并集，其中 \(i : Q \hookrightarrow V // G\) 是一个嵌入。这告诉我们，测距线性西格玛模型至少包含完全交集的Gromov-Witten理论的一些信息，而它们的模空间具有更多的对称性。

本简短调查文章是关于在简单情况下讨论(1.1)：即当 \(Q\) 是射影空间中的完全交集时。证明的简要思路在4节中介绍。证明的关键机制是用定域Chern字符来表达虚类，并利用其性质。在2节中，我们讨论2周期复形的定域Chern字符的定义及其性质。在3节中，我们解释什么是虚基本类，以及它们如何用定域Chern字符来表示。

## 2. 2周期复形的定域Chern字符

### 2.1. 定域Chern字符回顾

设 \(\mathbf{k}\) 为任意基域。设 \(Y\) 为 \(\mathbf{k}\) 上的有限类型DM堆栈。设 \(E_\bullet\) 为 \(Y \) 上的一个2周期向量束复形

\(E_\bullet \cdots \rightarrow E_+ \xrightarrow{d_+} E_- \xrightarrow{d_-} E_+ \xrightarrow{d_+} E_- \rightarrow \cdots, d_+ \circ d_- = d_- \circ d_+ = 0,\)

其中 \(E_+ \) 在偶次，\( E_- \) 在奇次。我们说 \(E_\bullet\) 是 *在闭子堆栈 \(X \subset Y\) 之外精确* 的，如果 \(E_\bullet\) 在 \(Y - X\) 上精确。我们说 \(E_\bullet\) 是 *在 \(X\) 之外严格精确* 的，如果 \(E_\bullet\) 在 \(X\) 之外精确，且 \(\ker d_+, \ker d_-\) 是 \(Y - X\) 上的向量束。





EXAMPLE 2.1. 设 \( E \) 是有限类型 DM 栈 \( Y \) 上的一个向量丛。设 \( \alpha : E \to O_Y \) 和 \( \beta : O_Y \to E \) 分别是 \( E \) 的一个共截面和一个截面，使得 \( \alpha \circ \beta = 0 \)。复形
\[
\cdots \to \oplus_k \wedge^{2k} E^\vee \xrightarrow{\alpha^\vee + \iota_\beta} \oplus_k \wedge^{2k-1} E^\vee \xrightarrow{\alpha^\vee + \iota_\beta} \oplus_k \wedge^{2k} E^\vee \to \cdots
\]
在 \( Z(\alpha, \beta) := Z(\alpha) \cap Z(\beta) \) 之外严格精确，其中 \( Z(\alpha) \) 是由理想层 \(\operatorname{im} \alpha \subset O_Y \) 定义的 \( Y \) 的一个闭子栈，且 \( Z(\beta) \subset Y \) 是截面 \( \beta \) 的零点集。这里，\(\wedge \cdot\) 和 \( i \) 分别代表楔积和内积。我们将用 \(\{\alpha, \beta\}\) 表示这个 2-周期复形。这称为 _与_ \( \alpha \) 和 \( \beta \) 相关的 _Koszul 2-周期复形_。为了用局部切恩字符表示虚类，我们将使用 Koszul 2-周期复形（参见定理 3.6）。

通过推广 Baum, Fulton 和 MacPherson 在 [1] 中的思想，Polishchuk 和 Vaintrob 定义了一个加性（但非齐次）同态
\[
\text{ch}_Y^Y(E_\bullet) : A_*(Y) \to A_*(X_Q)
\]
用于在 \( X \) 之外严格精确的 2-周期复形 \( E_\bullet \)（参见 [13]）。

以下是 \(\text{ch}_Y^Y(E_\bullet)\) 构造的简要说明。设 \( r_\pm \) 为 \(\text{rank}E_\pm \)。设 \( G := Gr(E_+ \oplus E_-, r_+) \times_Y Gr(E_+ \oplus E_-, r_-) \)。这里，\( Gr(E_+ \oplus E_-, r) \) 是参数化 \( E_+ \oplus E_- \) 中秩为 \( r \) 子丛的格拉斯曼栈。在格拉斯曼空间 \( Gr(E_+ \oplus E_-, r) \) 上，存在一个秩为 \( r \) 的同构丛。由于 \( G \) 是 \( Gr(E_+ \oplus E_-, r_+) \) 和 \( Gr(E_+ \oplus E_-, r_-) \) 的纤维积，因此存在两个同构丛 \( \xi_+ \) 和 \( \xi_- \)。设 \( \xi \) 为 \( \xi_+ - \xi_- \)，即向量丛 \( K \)-群中的一个元素。考虑局部闭嵌入（当且仅当 \( Y \neq X \) 时才考虑第二个，这蕴含 \( r_+ = r_- \)）
\[
\phi : Y \times \mathbb{A}^1 \to G \times \mathbb{P}^1, (y, t) \mapsto (\Gamma(d_+(y)), \Gamma(d_-(y)), t),
\]
\[
\psi : Y - X := U \to G|_U, y \mapsto ((\text{ker } d_+(y), \text{ker } d_-(y)), (\text{ker } d_+(y), \text{ker } d_-(y))),
\]
其中，对于同态 \( f : A \to B \)，\( \Gamma(f) \subset A \oplus B \) 是图空间，即 \((id, f) : A \to A \oplus B \) 的像。设 \( [Y_1] \) 为 \( Z_{\text{dim}Y}(G) \) 中定义为 \(\varpi^i[\varpi(\overline{Y \times \mathbb{A}^1})] \) 的类，其中
\[
\varpi^i : Z_{\text{dim}Y+1}(G \times \mathbb{P}^1) \to Z_{\text{dim}Y}(G), [W] \mapsto (G \times \{\infty\}) \cap [W]
\]
是一个特化态。这里的上划线表示取闭包。然后，若 \( U \) 非空，我们有 \(\varpi_U^i[\varpi(\overline{Y \times \mathbb{A}^1})|_{G \times \mathbb{P}^1}] = [\psi(U)] \)，其中
\[
\varpi^i|_U : Z_{\text{dim}Y+1}(G|_U \times \mathbb{P}^1) \to Z_{\text{dim}Y}(G|_U), [W] \mapsto (G|_U \times \{\infty\}) \cap [W]
\]
也是一个特化态。设 \( [Y_2] := [\varpi(\overline{U})] \in Z_{\text{dim}Y}(G) \)。按构造，\( [Y_1] - [Y_2] \) 可视为 \( Z_{\text{dim}Y}(G|_X) \) 中的一个元素。设
\[
\text{ch}_Y^Y(E_\bullet)([Y]) := p_*(\text{ch}([\xi_{|G|_X}]) \cap ([Y_1] - [Y_2])),
\]
其中 \( p : G|_X \to Y \) 是投影。对于 \( Z_*(Y) \) 中的任意类 \( [W] \)，我们可以用相同的思想定义 \(\text{ch}_Y^Y(E_\bullet)([W]) \)，即将 \( W \times \mathbb{A}^1 \) 嵌入到 \( G \times \mathbb{P}^1 \)。注意，\(\text{ch}_Y^Y(E_\bullet) \) 在 \( A_*(Y) \) 上定义良好，因为 \( [Y_2] \in Z_{\text{dim}Y}(\Delta) \)（若存在），其中 \( \Delta \) 是 \( G \) 的一个对角子栈。在 \( \Delta \) 上，我们有 \( \xi = 0 \)。同态 \(\text{ch}_Y^Y(E_\bullet) \) 称为 2-周期复形 \( E_\bullet \) 的 _局部切恩字符_。

2-周期复形 \( E_\bullet \) 的局部切恩字符通过以下恒等式与通常的切恩字符相关：对于 \( [W] \in A_*(Y) \)，我们有
\[
i_*(\text{ch}_Y^Y(E_\bullet)([W])) = (\text{ch}(E_+) - \text{ch}(E_-)) \cap [W].
\]
其中 \( i : X \to Y \) 是一个嵌入。

Example 2.2. 设 \( Y := \mathbb{A}^1_k \) 且 \( E_+ \) 为秩为一的平凡丛 \( \mathbb{A}^1_k \times \mathbb{A}^1_k \)。设 \( d_+ : E_+ \to E_- \) 为由 \( (a, s) \mapsto (a, as) \) 定义的态射，并设 \( d_- := 0 \)。2-周期复形 \( E_\bullet \) 在 \( X := \{0\} \subset Y \) 之外严格精确。注意，\( E_+ \) 是将 \( d_+ \) 视为平凡丛的一个截面而得到的 Koszul 复形 \( \langle d_+, 0 \rangle \)。在此情况下，我们有 \( G \cong Y \times \mathbb{P}^1 \times \mathbb{P}^1 \)。态射 \( \phi : Y \times \mathbb{A}^1 \to G \times \mathbb{P}^1 \cong Y \times \mathbb{P}^1 \times \mathbb{P}^1 \times \mathbb{P}^1 \) 为

\((a, t) \mapsto (a, [1 : at], [0 : 1], t).\)

\( \phi \) 像的闭包在 \( t = \infty \) 处的限制为

(2.1) \(\quad (Y \times \{[0 : 1]\} \times \{[0 : 1]\}) \cup (\{0\} \times \mathbb{P}^1 \times \{[0 : 1]\}) \subset G \cong Y \times \mathbb{P}^1 \times \mathbb{P}^1\)

并且它是 \( Y_1 \)。分解 (2.1) 的第一部分 \( (Y \times \{[0 : 1]\} \times \{[0 : 1]\}) \) 是 \( Y_2 \)。因此，\( Y_1 - Y_2 \) 是 \( \{0\} \times \mathbb{P}^1 \times \{[0 : 1]\} \cong \mathbb{P}^1 \)。于是，一个局部切恩字符

\(\text{ch}_Y^\bullet(E_\bullet) : A_*(Y) = A_1(Y) \cong \mathbb{Z} \to A_*(X)_{(Q)} = A_0(X)_Q \cong \mathbb{Q}\)

将生成元 \([Y]\) 送至 \(\int_{\mathbb{P}^1} \text{ch}(\mathcal{O}_{\mathbb{P}^1}(-1)) - \text{ch}(\mathcal{O}_{\mathbb{P}^1}) = \int_{\mathbb{P}^1} c_1(\mathcal{O}_{\mathbb{P}^1}(-1)) = -1 \in \mathbb{Q}\)。这个例子表明，即使 \(\text{ch}(E_+) - \text{ch}(E_-)\) 是平凡的，\(\text{ch}_Y^\bullet(E_\bullet)\) 也可以是非平凡的。

### 2.2. 局部切恩字符的性质.

已知向量丛的通常切恩字符是双变类：参见 [8, Section 17]。此外，它们定义了从向量丛的 \( K \)-群（带有张量积）到双变 Chow 环（恒等态射的）的环同态。2-周期复形的局部切恩字符也具有类似性质：参见下面的双变性质、加性和弱乘积性质。这些性质不仅具有理论重要性，而且对于定理 3.6 和定理 4.1 的证明也很有用。例如，最后一个性质，称为下面的 \(\mathbb{A}^1\)-同伦性，是比较局部切恩字符的一个非常有用的工具。它们列在 [13, chapter 2]。

双变性质. 考虑栈的纤维积图：

```
X' \longrightarrow Y' \longrightarrow Z'
\big\downarrow p' \quad \big\downarrow p \quad \big\downarrow q
X \longrightarrow Y \longrightarrow Z
```

设 \( E_\bullet \) 为 \( Y \) 上在 \( X \) 之外严格精确的向量丛的 2-周期复形。设 \( W \) 和 \( W' \) 分别是 \( Y \) 和 \( Y' \) 的闭子集。

- (1) 假设 \( p \) 是正则的。则我们有
  \[
  p'_*(\text{ch}_{Y'}^\bullet(p^*E_\bullet)([W'])) = \text{ch}_Y^\bullet(E_\bullet)(p_*[W']).
  \]

- (2) 假设 \( p \) 是平坦的。则我们有
  \[
  p^*(\text{ch}_Y^\bullet(E_\bullet)([W])) = \text{ch}_{Y'}^\bullet(p^*E_\bullet)(p^*[W]).
  \]

- (3) 假设 \( q \) 是局部完全交集态。则我们有
  \[
  q^!(\text{ch}_Y^\bullet(E_\bullet)([W])) = \text{ch}_{Y'}^\bullet(p^*E_\bullet)(q^![W]).
  \]

加性质. 对于 \( Y \) 上在 \( X \) 之外严格精确的向量丛 2-周期复形的短精确序列

\[
0 \to E_1^\bullet \to E_2^\bullet \to E_3^\bullet \to 0,
\]

我们有 \(\text{ch}_Y^X(E_2^\bullet) = \text{ch}_Y^X(E_1^\bullet) + \text{ch}_Y^X(E_3^\bullet)\)。

弱乘积性质. 设 \( X \subset Y \)，\( E_\bullet \) 如上所述。设 \( p: F \to Y \) 为一个向量丛。在总空间 \( F \) 上，对角态射 \( F \to F \times_Y F \) 给出一个同构丛 \( t_F: \mathcal{O}_F \to p^*F \)。与零共截面 \( 0: p^*F \to \mathcal{O}_F \) 一起，它在 \( F \) 上定义了一个在 \( Y \) 之外严格精确的 Koszul 2-周期复形 \( \{0, t_F\} \)。那么，我们有

\[
\text{ch}_F^Y(p^*E_\bullet \otimes^L (0, t_F)) = \text{ch}_Y^X(E_\bullet) \circ \text{ch}_F^Y(0, t_F).
\]

### 注释 2.3.

对于 \( Y \) 上向量丛的 2-周期复形，即 \( E_1^\bullet \) 和 \( E_2^\bullet \)，分别在 \( X_1 \subset Y \) 和 \( X_2 \subset Y \) 之外严格精确，其张量积

\[
E_1^\bullet \otimes^2 E_2^\bullet
\]

定义良好，并且是 \( Y \) 上在 \( X_1 \cap X_2 \) 之外严格精确的向量丛的 2-周期复形。定义见 [14]。

\(\mathbb{A}^1\)-同伦性质. 设 \( \tilde{Y} \to \mathbb{A}^1 \) 是 \( \mathbb{A}^1 \) 上的一个栈，并设 \( \mathcal{E}_\bullet \) 为 \( Y \) 上向量丛的 2-周期复形。假设存在一个栈 \( X \)，使得 \( X \times \mathbb{A}^1 \) 嵌入到 \( \tilde{Y} \)，其与 \( \tilde{Y} \to \mathbb{A}^1 \) 的复合是投影到 \( \mathbb{A}^1 \)，并且 \( \mathcal{E}_\bullet \) 在 \( X \times \mathbb{A}^1 \) 之外严格精确。设 \( [W] \in A_*(\tilde{Y}) \)。假设

\[
\lambda'(\text{ch}_{X \times \mathbb{A}^1}^{\tilde{Y}}(\mathcal{E}_\bullet)([\tilde{W}])) = \text{ch}_X^Y(\mathcal{E}_\bullet|_X)(\lambda'([\tilde{W}])) = 0
\]

对 \( \lambda \in \mathbb{A}^1 - \{0\} \) 成立，其中 \( \lambda: \mathbb{A}^1 \to \mathbb{A}^1 \) 是一个正规嵌入。那么我们有

\[
0^!(\text{ch}_{X \times \mathbb{A}^1}^{\tilde{Y}}(\mathcal{E}_\bullet)([\tilde{W}])) = \text{ch}_X^{\tilde{Y}|_0}(\mathcal{E}_\bullet|_0)(0^!([\tilde{W}])) = 0.
\]

## 3. 虚基本类

### 3.1. 虚基本类综述.

设 \( M \) 是 \( \mathbf{k} \) 上的一个有限类型 DM 栈。设 \( [A \to F] \) 为向量丛的一个 2-项复形。其对偶 \( [F^\vee \to A^\vee] \) 称为完美阻碍理论，如果存在 \( M \) 的一个有限覆盖 \( M = \cup_\alpha M_\alpha \)，并且对于每个 \( \alpha \)，存在数据 \( (Y_\alpha, E_\alpha, s_\alpha) \)，其中 \( Y_\alpha \) 是一个光滑栈，\( E_\alpha \to Y_\alpha \) 是一个向量丛，且 \( s_\alpha: \mathcal{O}_{Y_\alpha} \to E_\alpha \) 是一个截面，使得

- (1) \( s_\alpha^{-1}(0) \cong M_\alpha \),

- (2) \( [A \to F]|_{M_\alpha} \sim_{qis} [T_{Y_\alpha}|_{M_\alpha} \xrightarrow{ds_\alpha|_{E_\alpha|_{M_\alpha}}} E_\alpha|_{M_\alpha}] \)，其中 \( \sim_{qis} \) 表示在 \( D^b(M_\alpha) \) 中的准同型，\( D^b(M_\alpha) \) 是 \( M_\alpha \) 上相干层有界复合体的派生类别。

假设 \( [A \to F] \) 是 \( M \) 上完美阻碍理论的对偶。在 [2] 中构造了一个类 \( [C_M] \in A_{\text{rank}(F)}(Q) \)。

### 注释 3.1.

Behrend 和 Fantechi 构造了一个称为 \( M \) 的内在法态锥的纯维 0 的 Artin 栈 \( \mathfrak{C}_M \)，它不依赖于有限类型 DM 栈 \( M \) 的完美阻碍理论，然后他们表明



若 \([C_M] \in A_0([F/A])\)，其中 \([A \to F]\) 是 \(M\) 上完备阻碍理论的对偶。纯维 \(\text{rank}A\) 的 DM 堆栈 \(C_M\) 由以下纤维积定义：

![](img/7f7c40051ee673381f85912431adc094_132_0.png)

零截面 \(0_F : M \to F\) 的 Gysin 映射 \(0_F^! : A_*(F) \to A_{*-\text{rank}F}(M)\) 定义了一个 *虚基本类*

\([M]^{\text{vir}} := 0_F^![C_M] \in A_{\text{rank}A-\text{rank}F}(M)_\mathbb{Q}.\)

这里，\(\text{rank}A - \text{rank}F\) 被称为 *虚维度*。

### 示例 3.2.

设 \(M\) 和 \(F\) 如上。注意，Gysin 映射 \(0_F^!\) 是 \(A^{\text{rank}F}(M \to F)_\mathbb{Q}\) 中的一个双变类，其中 \(M \to F\) 由零截面给出（记作 \(0_F\)）。设 \(s : M \to F\) 为 \(F\) 的任意截面。由于 \(0_F\) 是一个双变类，根据（定义的一部分），我们有一个同态

(3.1) \(0_F^! : A_*(M) \to A_{*+\text{rank}F}(s^{-1}(0))_\mathbb{Q}.\)

这个同态称为 * refined 欧勒类*，记作 \(e^!(F) \cap -\).

假设 \(M\) 是光滑的。那么，\([T_M \xrightarrow{ds} F]|_{s^{-1}(0)}\) 成为 \(s^{-1}(0)\) 的一个完备阻碍理论。通过考虑到法锥 \(M_{s^{-1}(0)/M}^D\) 的形变，可以证明

\([s^{-1}(0)]^{\text{vir}} = 0_F^![C_{s^{-1}(0)/M}] = e^!(F) \cap [M] =: e^!(F).\)

设 \(i : s^{-1}(0) \to M\) 为一个嵌入。已知

\(i_*e^!(F) = e(F) \cap [M] =: e(F) \in A_{\dim M-\text{rank}F}(M)_\mathbb{Q},\)

其中 \(e(-)\) 代表一个欧勒类。

### 示例 3.3.

设 \(Q\) 为 \(\mathbb{C}\) 上的光滑射影品种，设 \(C\) 为 \(\mathbb{C}\) 上的射影图式。设 \(f : C \to Q\) 为图式的一个态射。\(f\) 的形变空间和阻碍空间分别为 \(H^0(C, f^*T_Q)\) 和 \(H^1(C, f^*T_Q)\)，其中 \(T_Q\) 是 \(Q\) 的切丛。因此，在稳定映射的模空间 \(\overline{\mathcal{M}}_{g,k}(Q,d)\) 上（回顾，这里每一点是一个带有态射 \(f : C \to Q\) 的曲线 \(C\)），形变空间和阻碍空间的族分别记作 \(\mathbb{R}^\bullet\pi_*f^*T_Q\) 和 \(\mathbb{R}^\bullet\pi_*f^*T_Q\)，其中 \(\pi : \overline{\mathcal{C}} \to \overline{\mathcal{M}}_{g,k}(Q,d)\) 是普适曲线，\(f : \mathcal{C} \to Q\) 是普适态射。它们是双项复形 \(\mathbb{R}\pi_*f^*T_Q\) 的核与余核。注意，由于 \(\overline{\mathcal{M}}_{g,k}(Q,d)\) 已知是射影的，它具有一个局部自由的双项表示。这是 \(\overline{\mathcal{M}}_{g,k}(Q,d)\) 的一个完备阻碍理论（相对于 \(\overline{\mathcal{M}}_{g,k}\)，即属 \(g\) 带 \(k\) 个标记点的预稳定曲线的模空间）。由于 \(\overline{\mathcal{M}}_{g,k}\) 是一个光滑 Artin 堆栈，我们得到一个绝对完备阻碍理论；此过程在 4.1 节中简要说明。反之，任何完备阻碍理论都与形变空间和阻碍空间相关（参见 [2]）。

### 示例 3.4.

一个光滑射影品种 \(Q\) 称为 *凸的*，如果对于任何属 0 曲线 \(C\) 和态射 \(f : C \to Q\)，都有 \(H^1(C, f^*T_Q) = 0\)。对于凸的 \(Q\)，\(\overline{\mathcal{M}}_{0,k}(Q,d)\) 的一个（相对）完备阻碍理论 \(\mathbb{R}\pi_*f^*T_Q\) 是一个局部自由层（在 0 次）。注意，诱导的绝对完备阻碍理论也是 0 次上的一个局部自由层。在此情况下，我们有 \( C_{\overline{\mathcal{M}}_{0,k}(Q,d)} = \overline{\mathcal{M}}_{0,k}(Q,d) \)。这意味着

\( [\overline{\mathcal{M}}_{0,k}(Q,d)]^{vir} = [\overline{\mathcal{M}}_{0,k}(Q,d)], \)

即，虚基本类是基本类。

### 示例 3.5.

\(Q\) 上的一个向量丛 \(U\) 称为 _凸的_，如果对于任何属 0 曲线 \(C\) 和态射 \(f : C \to Q\)，都有 \(H^1(C, f^*U) = 0\)。设 \(P := s^{-1}(0)\) 为 \(Q\) 上凸丛 \(U\) 的一个截面 \(s\) 的零点集（它是空间 \(Q\) 中的一个局部完全交集）。由于

\( \mathbb{R}\pi_* f^* T_P \to \phi^* \mathbb{R}\pi_* f^* T_Q \to \phi^* \mathbb{R}\pi_* f^* U \) 是一个精确三角，其中 \(\phi : \overline{\mathcal{M}}_{0,k}(P,d) \longrightarrow \overline{\mathcal{M}}_{0,k}(Q,d)\) 是由 \(P \subset Q\) 诱导的嵌入，\(\phi^*\mathbb{R}\pi_* f^* T_Q \to \phi^*\mathbb{R}\pi_* f^* U\) 的锥的 \(((-1)\text{-移位})\) 是 \(\overline{\mathcal{M}}_{0,k}(P,d)\) 的一个相对完备阻碍理论。

再假设 \(Q\) 是凸的。设 \(F := \mathbb{R}\pi_* f^* U\) 为一个局部自由层。根据示例 3.2，我们有

\( [\overline{\mathcal{M}}_{0,k}(P,d)]^{vir} = e^!(F) \text{ 且 } \phi_*[\overline{\mathcal{M}}_{0,k}(P,d)]^{vir} = e(F). \)

设 \(M\) 和 \([A \xrightarrow{d} F]\) 如上。再假设存在一个余截 \(\sigma : F \to \mathcal{O}_M\)，使得 \(\sigma \circ d = 0\)。设 \(Y := (p^*\sigma \circ f_P)^{-1}(0)\) 和 \(X := Z(\sigma)\)，其中 \(p : F \to M\) 是一个投影。闭子堆栈 \(Z(\sigma) \subset M\) 的定义在示例 2.1 中介绍。我们有一个闭浸入序列

\( X \subset M \subset Y \subset F, \)

其中第二个嵌入 \(M \subset Y\) 由 \(F\) 的零截面给出。Kiem 和 Li 在 [11] 中证明了 \(C_M \subset Y\)。在同一篇论文中，他们构造了一个余截定位的 Gysin 映射

\( 0^!_{F,\sigma} : A_*(Y) \to A_{*-\text{rank}F}(X)_\mathbb{Q}. \)

使得

\( A_*(Y) \longrightarrow A_*(F) \quad \downarrow 0^!_{F,\sigma} \quad \quad \downarrow \phi_* \quad A_*(X)_\mathbb{Q} \longrightarrow A_*(M)_\mathbb{Q} \) (3.2)

是交换的。注意，水平态射是由闭浸入诱导的适当前推。它们定义了一个 _余截定位虚基本类_

\( [M]^{vir} := 0^!_{F,\sigma}[C_M] \in A_{\text{rank}A-\text{rank}F}(X)_\mathbb{Q}. \)

因此，根据 (3.2)，我们有 \([M]^{vir}_\sigma = [M]^{vir}\)。

### 3.2. 通过定位切恩字符构造虚类.

设 \(M\)、\([A \xrightarrow{d} F]\)、\(p : F \to M\)、\(\sigma : F \to \mathcal{O}_M\)、\(Y\) 和 \(X\) 如上。\(F\) 上的以下链

\( \cdots \to \mathbb{G}_k \wedge^{2k} p^* F^\vee \xrightarrow{\wedge p^*\sigma^* + i_{t_F}} \mathbb{G}_k \wedge^{2k-1} p^* F^\vee \xrightarrow{\wedge p^*\sigma^* + i_{t_F}} \mathbb{G}_k \wedge^{2k} p^* F^\vee \to \cdots \)

仅在 \(Y\) 上可以是一个复形。为了记号简洁，我们将这个在 \(Y\) 上（而非在 \(F\) 上）的复形记作 \((p^*\sigma, t_F)\)，并也称其为 Koszul 复形。\(Y\) 上的一个 2-周期复形 \((p^*\sigma, t_F)\) 在 \(X\) 之外是精确的。因此，我们有一个同态

\( \text{ch}_X^Y((p^*\sigma, t_F)) : A_*(Y) \to A_*(X)_\mathbb{Q}. \)

在 [12] 中，已证明：

### 定理 3.6 ([12]).

```
(3.3) \(\text{td}(F|_X) \cdot \text{ch}_X^Y(p^*\sigma, t_F) = 0_{F|_X} : A_*(Y) \to A_*(X)_\mathbb{Q}.\)
```

当 \(\sigma = 0\) 时，定理 3.6 在 [13, Proposition 2.3(vi)] 中得到证明。在 [12] 中，[13] 中关于 \(\sigma = 0\) 情况的结果被用于证明 (3.3)。证明的其他部分通过 \(\mathbb{A}^1\)-同伦性质完成。Kiem 和作者证明了所谓的 \(\mathbb{A}^1\)-同伦性质的分裂原理，这是证明 (3.3) 的关键。

## 分裂原理.

设 \(Y\) 为一个 DM 堆栈。假设给定以下内容：

- (1) \(Y\) 上向量丛的一个短精确序列，

```
\(0 \to K \xrightarrow{f} E \xrightarrow{g} Q \to 0.\)
```

- (2) 存在截面 \(\beta : \mathcal{O}_Y \to E\) 和 \(\beta_K : \mathcal{O}_Y \to K\).

- (3) 存在余截 \(\alpha : E \to \mathcal{O}_Y\) 和 \(\alpha_Q : Q \to \mathcal{O}_Y\).

假设以下内容成立：

- (1) \(\alpha \circ \beta = 0\).

- (2) \(\alpha = \alpha_Q \circ g\).

- (3) \(Z(\alpha, \beta) = Z(\alpha_Q) \cap Z(\beta_K)(=: X)\).

- (4) \(\alpha_Q\) 和 \(\beta_K\) 是正规截面。

那么我们有

```
(3.4) \(\text{ch}_X^Y((\alpha, \beta)) = (-1)^{\text{rank}Q} \text{td}(E|_X)^{-1} i_{Z(\alpha_Q, \beta)}^! \circ i_{Z(\beta_K)}^!,\)
```

其中 \(i_{Z(\alpha_Q, \beta)}^!\) 和 \(i_{Z(\beta_K)}^!\) 分别是关于 \(Z(\alpha_Q, \beta)\) 和 \(Z(\beta_K)\) 到 \(Z(\beta_K)\) 和 \(Y\) 的正规浸入的 Gysin 拉回。注意，假设 (3) 和 (4) 可以减弱以得到 (3.4) 的类似陈述（参见 [12, Lemma 2.4]）。

### 注释 3.7.

分裂原理证明的关键思想是在 \(Y \times \mathbb{A}^1\) 上构造一个与 \(E\) 同秩的向量丛 \(P\)、一个截面 \(\beta_P\) 和 \(P\) 的一个余截 \(\alpha_P\)，使得其对 \(\lambda \in (\mathbb{A}^1 \setminus \{0\})\) 的限制是带有 \(\beta\) 和 \(\alpha\) 的 \(E\)，而其对 \(\lambda = 0\) 的限制是带有 \(\beta_K \oplus 0\) 和 \(0 \oplus \alpha_Q\) 的 \(K \oplus Q\)。这可以通过以下方式完成：设 \(P\) 为

```
\(\widehat{K} \xrightarrow{(\text{id}_K, f)} \widehat{K} \oplus \widehat{E},\)
```

的余核，其中 \(\widehat{K}\) 和 \(\widehat{E}\) 分别是 \(K\) 和 \(E\) 到 \(Y \times \mathbb{A}^1\) 的拉回。一个截面 \(((1-\lambda)\beta_K, \lambda\beta) : \mathcal{O}_{Y \times \mathbb{A}^1} \to \widehat{K} \oplus \widehat{E}\) 通过复合定义 \(P\) 上的一个截面 \(\beta_P\)。一个余截 \((0, \alpha) : \widehat{K} \oplus E \to \mathcal{O}_{Y \times \mathbb{A}^1}\) 可以分解以定义 \(P\) 上的一个余截 \(\alpha_P\)。注意 \(\alpha_P \circ \beta_P = 0\)。通过正规态射 \(\{\lambda\} \hookrightarrow \mathbb{A}^1\) 对 \(\text{ch}_{X \times \mathbb{A}^1}^{Y \times \mathbb{A}^1}((\alpha_P, \beta_P))\) 的 Gysin 拉回，利用 \(\mathbb{A}^1\)-同伦性质证明了分裂原理。

### 注释 3.8.

(3.3) 的证明如下：设 \(p : M' := Bl_{Z(\sigma)}M \to M\) 为 \(M\) 沿 \(Z(\sigma)\) 的爆破，设 \(D\) 为一个例外除数，

![](img/7f7c40051ee673381f85912431adc094_134_0.png)

设 \(K\) 为 \(M'\) 上由 \(p^*F \to \mathcal{O}_{M'}(-D)\) 的核定义的向量丛。设 \(Y' := Y \times_M M'\) 为一个纤维积，设 \(q : Y' \to M'\) 为一个自然态射。

我们有以下内容：



- (1) \( Y' \) 上向量丛的短正合列
  \[
  0 \to q^*K \to q^*p^*F \to q^*\mathcal{O}_{M'}(-D) \to 0,
  \]
- (2) 截面 \( r^*t_p \)，其中 \( r: Y' \to Y \) 为投影，
- (3) \( q^*p^*F \) 的余截面 \( r^*p^*\sigma \) 和 \( q^*\mathcal{O}_{M'}(-D) \) 的余截面 \( q^*s_D \)，其中
  \( s_D : \mathcal{O}_{M'}(-D) \to \mathcal{O}_{M'} \) 是由 \( D \) 定义的同态。

注意，\( K \) 的全空间嵌入于 \( Y' \)。将上述数据限制到 \( K \) 的全空间，并配合范式截面 \( t_K \)，诱导出分裂原理。它证明了 (3.3)（参见 [12, 第 2.4.2 节]）。

因此，我们有

\[
(3.5) \quad [M]^{vir} = td(F|_X) \cdot \text{Ch}_X^\wedge(p^*\sigma, t_{F|})[C_M].
\]

## 4. Gromov-Witten 理论中的应用

### 4.1. Gromov-Witten 理论中虚循类的比较

我们从现在起假设基域 \( \mathbf{k} \) 为 \( \mathbb{C} \)。

设 \( l_1, \dots, l_t \) 为正整数，设 \( s_1, \dots, s_t \) 为 \( \mathbb{P}^n \) 上线丛 \( \mathcal{O}_{\mathbb{P}^n}(l_1), \dots, \mathcal{O}_{\mathbb{P}^n}(l_t) \) 的截面，且 \( n+1 \ge c \)。设 \( E \) 为线丛 \( \mathcal{O}_{\mathbb{P}^n}(-l_1) \oplus \cdots \oplus \mathcal{O}_{\mathbb{P}^n}(-l_t) \) 的直和。假设 \( E^\vee \) 的截面 \( s = (s_1, \dots, s_t) \) 是正则的。设 \( Q := Z(s) \subset \mathbb{P}^n \)。注意，\( s \) 通过一个配对诱导出函数 \( w_s : \text{tot} E \to \mathbb{A}^1 \)，其中 \( \text{tot} E \) 表示 \( E \) 的全空间。由于 \( s \) 是正则的，我们有 \( Z(s) = Z(dw_s) \)。

考虑 \( \mathcal{M}_{g,k}(Q,d) \)，即到 \( Q \) 的属 \( g \)、次数 \( d \) 带 \( k \) 个标记点的稳态映射的模空间。它相对于光滑 Artin 栈 \( \mathfrak{B}\mathfrak{u}\mathfrak{n}_{g,k}^{n+1} \) 具有一个自然的完美阻碍理论，后者参数化带 \( k \) 个标记点的属 \( g \) 预稳定曲线 \( C \) 以及 \( C \) 上的 \( \mathbb{C}^* \)-丛（或等价地，线丛）\( L \)。设 \( \mathfrak{C}, \mathcal{L} \) 分别为 \( \overline{\mathcal{M}}_{g,k}(Q,d) \) 上的通用曲线和 \( \mathfrak{C} \) 上的通用线丛。设 \( \pi : \mathfrak{C} \to \overline{\mathcal{M}}_{g,k}(Q,d) \) 为投影。一个相对完美阻碍理论由以下锥的对偶给出

\(\mathbb{R}\pi_* f^* ds : \mathbb{R}\pi_*(\mathcal{L}^{\otimes n+1}) \to \mathbb{R}\pi_*(\mathcal{O}_C \otimes \mathcal{L}^{\otimes l})\)

在 \( D^b(\overline{\mathcal{M}}_{g,k}(Q,d)) \) 中，其中 \( ds : \mathcal{O}_{\mathbb{P}^1}(1)^{\otimes n+1} \to \mathbb{T}_{\mathbb{P}^1} \xrightarrow{ds} E^\vee|_{p_1} \to E^\vee \) 为复合，且 \( f : \mathfrak{C} \to Q \) 为通用态射。注意 \( f^*\mathcal{O}_{\mathbb{P}^1}(1) \cong \mathcal{L} \)，且 \( Cone(\mathbb{R}\pi_* f^* ds) \) 是局部自由层的两项复形（详情见 [7]）。由于 \( \mathfrak{B}\mathfrak{u}\mathfrak{n}_{g,k}^{n+1} \) 是光滑的，锥 \( Cone(\mathbb{R}\pi_* f^* ds)[-1] \to \mathbb{T}_{\mathfrak{B}\mathfrak{u}\mathfrak{n}_{g,k}^{n+1}/\overline{\mathcal{M}}_{g,k}(Q,d)} \) 诱导出一个绝对完美阻碍理论。它创建了一个虚基本类

\([\overline{\mathcal{M}}_{g,k}(Q,d)]^{vir} \in A_{n+1-\sum_i l_i + d(n-(n-2)(1-g)+k)}(\overline{\mathcal{M}}_{g,k}(Q,d))_Q.\)

假设 \( (n+1-\sum_i l_i)d + (n-c-2)(1-g)+k \ge 0 \)。

让我们考虑 \( \overline{\mathcal{M}}_{g,k}(\mathbb{P}^n, d) \)，即到 \( \mathbb{P}^n \) 的属 \( g \)、次数 \( d \) 带 \( k \) 个标记点和 \( p \)-纤维的稳态映射的模空间。更精确地，

\(\overline{\mathcal{M}}_{g,k}(\mathbb{P}^n, d)^p := \{((C, \boldsymbol{x}, L, u)p)|((C, \boldsymbol{x}, L, u) \in \overline{\mathcal{M}}_{g,k}(\mathbb{P}^n, d), p \in \Gamma(C, \underline{\omega} \otimes L^{\otimes -l_i} \otimes \omega_C)\},\)

其中 \( \omega_C \) 是 \( C \) 的对偶层。滥用符号，设 \( \pi : \mathfrak{C} \to \overline{\mathcal{M}}_{g,k}(\mathbb{P}^n, d)^p, \mathcal{L} \) 分别为通用曲线和 \( \mathfrak{C} \) 上的通用线丛。相对于 \( \mathfrak{B}\mathfrak{u}\mathfrak{n}_{g,k}^{n+1} \) 的一个相对完美阻碍理论的对偶由以下给出

\(\mathbb{R}\pi_*(\mathcal{L}^{\otimes n+1}) \oplus \mathbb{R}\pi_*(\mathcal{O} \otimes L^{\otimes -l_i} \otimes \omega_C)\)，它是 \(D^b(\overline{\mathcal{M}}_{g,k}(\mathbb{P}^n, d)^p)\) 中局部自由层的两项复形。我们可以按如下方式定义一个余截面：对于 \((u, p) := (C; \mathbf{x}, L, u, p) \in \overline{\mathcal{M}}_{g,k}(\mathbb{P}^n, d)^p\)，定义一个线性同态

\(\mathbb{R}^1 \pi_* (\mathcal{L}^{\oplus n+1} \oplus \oplus_i \mathcal{L}^{\otimes -l_i} \otimes \omega_C)|_{(u,p)} \cong H^1(L^{\oplus n+1} \oplus \oplus_i L^{\otimes -l_i} \otimes \omega_C)\)
\(\to H^0(\omega_C) \cong H^0(\omega_C) \cong \mathbb{C}\)
\((u', p') \mapsto s(u) \cdot p' + \sum_j \frac{\partial s}{\partial u_j}|_{u=u'} \cdot u' \cdot p .\)

它诱导出一个余截面

\(\sigma' : \mathbb{R}^1 \pi_* (\mathcal{L}^{\oplus n+1} \oplus \oplus_i \mathcal{L}^{\otimes -l_i} \otimes \omega_C) \to \mathcal{O}_{\overline{\mathcal{M}}_{g,k}(\mathbb{P}^n, d)^p}\)

设 \([A \xrightarrow{d} F]\) 为 \(\mathbb{R}\pi_* (\mathcal{L}^{\oplus n+1} \oplus \oplus_i \mathcal{L}^{\otimes -l_i} \otimes \omega_C)\) 由局部自由层给出的两项复形表示。设 \(\sigma : F \to \mathcal{O}_{\overline{\mathcal{M}}_{g,k}(\mathbb{P}^n, d)^p}\) 为复合

\(\sigma : F \to F/d(A) \cong \mathbb{R}^1 \pi_* (\mathcal{L}^{\oplus n+1} \oplus \oplus_i \mathcal{L}^{\otimes -l_i} \otimes \omega_C) \xrightarrow{\sigma'} \mathcal{O}_{\overline{\mathcal{M}}_{g,k}(\mathbb{P}^n, d)^p}\)

它诱导出 \(\sigma \circ d = 0\) 且 \(Z(\sigma) = \overline{\mathcal{M}}_{g,k}(Q, d) \subset \overline{\mathcal{M}}_{g,k}(\mathbb{P}^n, d) \subset \overline{\mathcal{M}}_{g,k}(\mathbb{P}^n, d)^p\)，其中第二个浸入是通过取 \(p=0\) 得到的。因此，它带有一个余截面定位虚基本类

\([\overline{\mathcal{M}}_{g,k}(\mathbb{P}^n, d)^p]^{vir} \in A_{(n+1-\sum l_i, l+(n-c-2)(1-g)+k)}(\overline{\mathcal{M}}_{g,k}(Q, d))_{\mathbb{Q}}\)

在 [12] 中，我们有以下循类等价：

### 定理 4.1 ([12]). 以下等式成立

\([\overline{\mathcal{M}}_{g,k}(Q, d)]^{vir} = (-1)^{-cg+\sum d_i l_i} [\overline{\mathcal{M}}_{g,k}(\mathbb{P}^n, d)^p]^{vir}\)

在 \(A_{(n+1-\sum l_i, l+(n-c-2)(1-g)+k)}(\overline{\mathcal{M}}_{g,k}(Q, d))_{\mathbb{Q}}\) 中。

注 4.2. 在 [12] 中，定理 4.1 是在更一般的设置下证明的。具体来说，设 \(V\) 为 \(\mathbb{C}\) 上的向量空间，设 \(G\) 为在 \(V \) 上作用的线性约化群。设 \(\theta : G \to \mathbb{C}^*\) 为一个特征，使得 \(V\) 中相对于 \(\theta\) 的每个半稳定点都是稳定的，即 \(V^s(\theta) = V^{ss}(\theta)\)。设 \(E := [(V^* \times V^\vee)/G]\) 为 \(V //_\theta G\) 上的向量丛，其中 \(V^\vee\) 是一个合适的 \(G\)-表示空间。

设 \(w \in ((\text{Sym}^{n+1} V^\vee) \otimes G^\vee)^G\) 为一个 \(G\)-不变多项式，其中 Sym 表示（分级）对称代数。它诱导出一个截面 \(s : \mathcal{O}_{V //_\theta G} \to E^\vee\) 和一个函数 \(w_s : \text{tot} E \to \mathbb{A}^1\)。假设 \(dw_s \in \Omega_{tot E}^1\) 的零点集（或等价地，\(w_s\) 的临界点集）作为光滑闭子模方案位于零截面 \(V // G\) 上，其共维为 \(\text{rank} V^\vee\)。这意味着 \(Z(s) = Z(dw_s)\)。设 \(Q\) 表示 \(Z(s) = Z(dw_s) \subset V // G\)。

对于 \(\varepsilon \in Q_{dw}\)，构造了到 \(Q\) 的属 \(g \)、次数 \(d \) 带 \( k \) 个标记点的 \(\varepsilon\)-稳定准映射的模空间 \(Q_{g,k}^\varepsilon(Q, d)\)，并且它带有一个虚基本类

\([Q_{g,k}^\varepsilon(Q, d)]^{vir} \in A_{c_1(Q), d + (\dim Q - 3)(1-g) + k}(Q_{g,k}^\varepsilon(Q, d))_{\mathbb{Q}}\)

（详情见 [6]）。此外，构造了到 \(V //_\theta G\) 的属 \(g \)、次数 \(d \) 带 \( k \) 个标记点和 \( p \)-场的 \(\varepsilon\)-稳定准映射的模空间 \(Q_{g,k}^\varepsilon(V //_\theta G, d)^p\)，并且它带有一个余截面定位虚基本类

\([Q_{g,k}^\varepsilon(V //_\theta G, d)^p]^{loc} \in A_{c_1(Q), d + (\dim Q - 3)(1-g) + k}(Q_{g,k}^\varepsilon(Q, d))_{\mathbb{Q}}\)



（参见 [3, 12] 了解详情）。[12] 中的主定理指出

$$
[Q_g^\epsilon(Q,d)]^{vir} = (-1)^{\chi(\mathbb{R}^{g+g^\epsilon})}[Q_g^\epsilon(V //_\theta G,d)]_{loc}^{vir}
$$

其中 \(\pi : \mathbf{C} \to Q_g^\epsilon(Q,d)\) 是普适曲线；\(\mathfrak{P} \to \mathfrak{C}\) 是普适 G-丛；\(\mathcal{E} := (\mathfrak{P} \times_\mathfrak{C} \mathbf{V})/G\)；且 \(\chi(-)\) 表示欧拉特征。

### REMARK 4.3.
在 [5] 中，Chang 和 M.-L. Li 对 c = 1 以及 \(\epsilon\)-稳准映射证明了定理 4.1。他们提到，他们的方法可适用于所有 c。

### REMARK 4.4.
在 [3] 中，Chang 和 J. Li 证明了如下结论：设 Q 为 \(\mathbb{P}^4\) 中的一个五重体三倍体。则对于 d > 0，

$$
(4.1) \quad \text{deg}[\overline{\mathcal{M}}_{g,0}(Q,d)]^{vir} = (-1)^{1-g+5d}\text{deg}[\overline{\mathcal{M}}_{g,0}(\mathbb{P}^4,d)^P]^{vir}
$$

在 \(H_0(\overline{\mathcal{M}}_{g,0}(Q,d);\mathbb{Q}) \cong \mathbb{Q}\) 中，其中 \(\text{deg} : A_0(\overline{\mathcal{M}}_{g,0}(Q,d))_\mathbb{Q} \to H_0(\overline{\mathcal{M}}_{g,0}(Q,d);\mathbb{Q})\) 是一个循类映射。在 [4] 中，Chang 和 J. Li 利用 (4.1) 代数地证明了 [16, 17] 中 Zinger 的定理。Zinger 的定理对于研究五重体三倍体的属一镜像对称起到了关键作用（参见 [16]）。

在 [10] 中，Guo, Janda 和 Ruan 利用以下事实研究了五重体三倍体 Q 的属 2（及 3）Gromov-Witten 不变量：

$$
\text{deg}[Q_{g,0}^\epsilon(Q,d)]^{vir} = (-1)^{1-g+5d}\text{deg}[Q_{g,0}^\epsilon(\mathbb{P}^4,d)^P]^{vir},
$$

该事实由定理 4.1 蕴含。

如第 1 节所述，定理 4.1 为如何将测距线性西格玛模型作为研究 Gromov-Witten 理论的框架提供了论证，而这又是研究 Landau-Ginzburg & Calabi-Yau 对应关系等的一个含义。

### 4.2. 定理 4.1 的思路。

本文其余部分是 [12, Section 3] 的技术部分。这里，我们仅介绍一个简短的策略。在 \(\mathfrak{B}ur_{\mathbb{C}^*}^g\) 的（某个开放子栈）上，我们可以找到局部自由层的 2-项表示

$$
\mathbb{R}\pi_*(\mathbb{C}^{\oplus n+1}) = [A \to B], \mathbb{R}\pi_*(\mathbb{C} \otimes \mathcal{L}^{\otimes i}) = [Q \to P^\vee].
$$

因此它诱导出 \(\mathbb{R}\pi_*(\mathbb{C} \otimes \mathcal{L}^{\otimes -i} \otimes \omega_C) = [P \to Q^\vee]\)。

为简化记号，令 \(\mathfrak{B} := \mathfrak{B}ur_{\mathbb{C}^*}^g\)。对于向量丛 \(S\)，我们记 \(|S| = \text{tot}S\) 为 \(S\) 的总空间。

- STEP 1. 考虑（光滑）空间 \(U := |A| \times_{\mathbb{C}^*} |P| \times_{\mathbb{Q}} |Q| \times \mathbb{A}^1\) 和 \(U\) 上的向量丛 \(F' := B \otimes Q^\vee \otimes Q|_U\)。我们可以构造一个截面 \(\beta : \mathcal{O}_U \to F'\) 使得

    $$
    Z(\beta)|_\lambda \cong \begin{cases} \overline{\mathcal{M}}_{g,k}(\mathbb{P}^d,d)^P & \text{if } 0 \neq \lambda \in \mathbb{A}^1 \\ \overline{\mathcal{M}}_{g,k}(Q,d) \times_{\mathbb{X}} |P| \times_{\mathbb{Q}} |\mathbb{Q}| & \text{if } 0 = \lambda, \end{cases}
    $$

    （我们省略 \(\beta\) 的细节）。令 \(M := Z(\beta)\)，\(F := F'|_M\)，且 \(Y := C_M U \subset |F|\)。

- STEP 2. 我们可以构造一个共截面 \(\sigma : F \to \mathcal{O}_M\) 使得在 \(Y\) 上 \(p^*\sigma \circ t_P = 0\)，其中 \(p : |F| \to M\) 是投影，且 \(Z(\sigma) \cong \overline{\mathcal{M}}_{g,k}(Q,d) \times \mathbb{A}^1\)。（我们省略 \(\sigma\) 的细节）。令 \(X := Z(\sigma)\)。考虑以下类

    $$
    \text{td}(F|_X) \cdot \text{ch}_X^\lambda((p^*\sigma,t_F)_!)[Y] \in A_*(X)_\mathbb{Q}.
    $$

    [12] 中的构造蕴含

    $$
    (4.2) \quad \lambda^!(\text{td}(F|_X) \cdot \text{ch}_X^\lambda((p^*\sigma,t_F)_!)[Y]) = [\overline{\mathcal{M}}_{g,k}(\mathbb{P}^d,d)^P]_\sigma^{vir} \in A_*(\overline{\mathcal{M}}_{g,k}(Q,d))_\mathbb{Q}
    $$

    对于 \( 0 \neq \lambda \in \mathbb{A}^1 \) 直接成立。注意我们使用 (3.5) 来证明 (4.2)。根据双变性性质，我们有

    $$
    \begin{aligned}
    0^!(\text{td}(F|_X) \cdot \text{ch}^Y(\{p^*\sigma, \tau_{F^p}\}[Y]) \\
    = \text{td}(F|_{\overline{\mathcal{M}}_{g,k}(Q,d)}) \cdot \text{ch}^Y_{\overline{\mathcal{M}}_{g,k}(Q,d)}(\{p^*\sigma, \tau_{F^p}\}|_0)[0](Y)].
    \end{aligned}
    $$

    在 [7, Lemma 3.6] 中，已证明 \( 0^![Y] = [C_{\overline{\mathcal{M}}_{g,k}(Q,d)}[A] \times_{\mathbb{P}} \mathbb{P} \times_{\mathbb{P}} Q] \in A_*(Y|_0) \)。令 \( Y_0 := C_{\overline{\mathcal{M}}_{g,k}(Q,d)}[A] \times_{\mathbb{P}} \mathbb{P} \times_{\mathbb{P}} Q] \)。

- STEP 3. 在 [7] 中，作者在 \( M_0 := \overline{\mathcal{M}}_{g,k}(Q,d) \) 上构造了向量丛的短准确序列

    $$
    0 \to K \to F|_{M_0} \to (P^\vee \oplus Q^\vee)|_{M_0} \to 0,
    $$

    使得共截面 \( \sigma|_{M_0} \) 通过

    $$
    \text{pair} : (P^\vee \oplus Q^\vee)|_{M_0} \to \mathcal{O}_{M_0},
    $$

    即配对共截面和 \( C_{\overline{\mathcal{M}}_{g,k}(Q,d)}[A] \subset |K| \) 分解。根据分裂原理，我们有

    $$
    \text{ch}^Y_{\overline{\mathcal{M}}_{g,k}(Q,d)}(\{p^*\sigma, \tau_{F^p}\}|_{Y_0})([Y_0]) = \text{ch}^{Y_0}_{\overline{\mathcal{M}}_{g,k}(Q,d)}(\{\text{pair}, 0\}|_{Y_0} \otimes^2 \{0, t_K\}|_{Y_0})([Y_0]).
    $$

    根据弱乘积性质、构造和 (3.5)，我们得到

    $$
    \begin{aligned}
    \text{(4.3)} \quad 0^!(\text{td}(F|_X) \cdot \text{ch}^Y(\{p^*\sigma, \tau_{F^p}\}[Y]) \\
    = \text{td}(F|_{\overline{\mathcal{M}}_{g,k}(Q,d)}) \cdot \text{ch}^{Y_0}_{\overline{\mathcal{M}}_{g,k}(Q,d)}(\{\text{pair}, 0\}|_{Y_0} \otimes^2 \{0, t_K\}|_{Y_0})([Y_0]) \\
    = \text{td}(K|_{\overline{\mathcal{M}}_{g,k}(Q,d)}) \cdot \text{td}((P^\vee \oplus Q^\vee)|_{\overline{\mathcal{M}}_{g,k}(Q,d)}) \\
    \cdot \text{ch}^{Y_0}_{\overline{\mathcal{M}}_{g,k}(Q,d)}(\{(0, t_K)\} \circ_{\text{cl}} C_{\overline{\mathcal{M}}_{g,k}(Q,d)}[A])(\{0, t_K\}|_{Y_0})([Y_0]) \\
    = (-1)^{-cg+d+\sum_i l_i} \text{td}(K|_{\overline{\mathcal{M}}_{g,k}(Q,d)}) \cdot \text{ch}^{Y_0}_{\overline{\mathcal{M}}_{g,k}(Q,d)}(\{0, t_K\})(C_{\overline{\mathcal{M}}_{g,k}(Q,d)}[A]) \\
    = (-1)^{-cg+d+\sum_i l_i} [\overline{\mathcal{M}}_{g,k}(Q,d)]^{\text{vir}}.
    \end{aligned}
    $$

    根据 (4.2)、(4.3) 和 \(\mathbb{A}^1\)-同伦性质，我们得到定理 4.1。

## Acknowledgment

作者谨向匿名审稿人致以感谢，感谢其宝贵意见，对论文的更好定型提供了帮助。

## References

- [1] Paul Baum, William Fulton, and Robert MacPherson, *Riemann-Roch for singular varieties*, Inst. Hautes Études Sci. Publ. Math. **45** (1975), 101-145. MR412190
- [2] K. Behrend and B. Fantechi, *The intrinsic normal cone*, Invent. Math. **128** (1997), no. 1, 45-88. DOI 10.1007/s002220050136. MR1447405
- [3] Huai-Liang Chang and Jun Li, *Gromov-Witten invariants of stable maps with fields*, Int. Math. Res. Not. IMRN **18** (2012), 4163-4217. DOI 10.1093/imrn/rnr186. MR2975379
- [4] Huai-Liang Chang and Jun Li, *An algebraic proof of the hyperplane property of the genus one GW-invariants of quintics*, J. Differential Geom. **100** (2015), no. 2, 251-299. MR3343833
- [5] Huai-Liang Chang and Mu-Lin Li, *Invariants of stable quasimaps with fields*, Trans. Amer. Math. Soc. **373** (2020), no. 5, 3669-3691. DOI 10.1090/tran/8011. MR4082252
- [6] Daewoong Cheong, Irit Ciocan-Fontanine, and Bumsig Kim, *Orbifold quasimap theory*, Math. Ann. **363** (2015), no. 3-4, 777-816, DOI 10.1007/s00208-015-1186-z. MR3412343
- [7] Inot Chae, Fontanine and Bumsig Kim, *Quasimap wall-crossings and mirror symmetry*, Publ. Math. Inst. Hautes Études Sci. **131** (2020), 201–260. DOI 10.1007/s10240-020-00114-0. MR4160795
- [8] William Fulton, *Intersection theory*, 2nd ed., Ergebnisse der Mathematik und ihrer Grenzgebiete. 3. Folge. A Series of Modern Surveys in Mathematics [Results in Mathematics and Related Areas. 3rd Series. A Series of Modern Surveys in Mathematics], vol. 2, Springer-Verlag, Berlin, 1998. MR1644323
- [9] Henri Gillet, *Intersection theory on algebraic stacks and Q-varieties*, Proceedings of the Luminy conference on algebraic K-theory (Luminy, 1983), J. Pure Appl. Algebra **34** (1984), no. 2-3, 193–240. DOI 10.1016/0022-4049(84)90036-7. MR775058
- [10] Longting Wu, *A remark on Gromov-Witten invariants of quintic threefold*, Adv. Math. **326** (2018), 241–513. DOI 10.1016/j.aim.2017.12.016. MR3758490
- [11] , *Reduced genus-one Gromov-Witten invariants of complete intersections*, J. Amer. Math. Soc. **26** (2013), no. 4, 1025–1050. DOI 10.1090/S0894-0347-2013-00767-8. MR3073883
- [12] B. Kim and J. Oh, *Localized Chern characters for 2-periodic complexes*, arXiv:1804.03774
- [13] Alexander Polishchuk and Arkady Vaintrob, *Algebraic construction of Witten's top Chern class*, Advances in algebraic geometry motivated by physics (Lowell, MA, 2000), Contemp. Math., vol. 276, Amer. Math. Soc., Providence, RI, 2001, pp. 229–249. DOI 10.1090/conm/276/04523. MR1837120
- [14] Alexander Polishchuk and Arkady Vaintrob, *Matrix factorizations and cohomological field theories*, J. Reine Angew. Math. **714** (2016), 1–122. DOI 10.1515/crelle-2014-0024. MR3491884
- [15] Angelo Vistoli, *Intersection theory on algebraic stacks and on their moduli spaces*, Invent. Math. **97** (1989), no. 3, 613–670. DOI 10.1007/BF01388892. MR1005008
- [16] Aleksey Zinger, *Standard versus reduced genus-one Gromov-Witten invariants*, Geom. Topol. **12** (2008), no. 2, 1203–1241. DOI 10.2140/gt.2008.12.1203. MR2403808
- [17] Aleksey Zinger, *Reduced genus-one Gromov-Witten invariants*, J. Differential Geom. **83** (2009), no. 2, 407–460. MR2577474





# 奇异性理论与镜像对称

Todor Milanov

## 摘要。

本系列讲座的主要目的是概述奇异性理论中K. Saito的原始形式理论，并利用该理论阐述Fermat型Calabi-Yau orbifolds的镜像对称。我们还提出了一种有效的方法，以显式计算关于Novikov变量的Gromov-Witten不变量的解析延拓。

## 1. Givental的高类重构

遵循Dubrovin [5]，我们回顾Frobenius流形的概念。然后通过定义半单Frobenius流形的所谓*总祖先势*来继续（参见[6, 7]）。

### 1.1. Frobenius流形。

假设B是复流形，\(\mathcal{T}_B\)是B上的全纯向量场层。流形B配备了以下结构：

- (F1) 一个非退化对称双线性配对
  
  \((\cdot, \cdot) : \mathcal{T}_B \otimes \mathcal{T}_B \to \mathcal{O}_B.\)

- (F2) Frobenius乘法：交换结合乘法
  
  \(\bullet : \mathcal{T}_B \otimes \mathcal{T}_B \to \mathcal{T}_B,\)
  使得 \((v_1 \bullet v_2, w) = (v_1, v_2 \bullet w) \forall v_1, v_2, w \in \mathcal{T}_B.\)

- (F3) 单位向量场：全局向量场 \(e \in \mathcal{T}_B(B)\)，使得
  
  \(e \bullet v = v, \nabla^{\text{L.C.}}_v e = 0, \forall v \in \mathcal{T}_B,\)
  
  其中 \(\nabla^{\text{L.C.}}\) 是配对 \((\cdot, \cdot)\) 的Levi-Civita连接。

- (F4) 欧拉向量场 \(E \in \mathcal{T}_B(B)\)，使得
  
  \(E(v_1, v_2) - ([E, v_1], v_2) - (v_1, [E, v_2]) = (2 - D)(v_1, v_2)\)
  
  对于某个常数 \(D \in \mathbb{C}.\)

给定数据(F1)-(F4)，我们在向量丛 $TB \times \mathbb{C}^* \to B \times \mathbb{C}^*$ 上定义所谓的Dubrovin连接

\(\nabla_v := \nabla^{\text{L.C.}}_v - z^{-1}v^\bullet, \quad v \in \mathcal{T}_B,\)
\(\nabla_{\partial/\partial z} := \frac{\partial}{\partial z} - z^{-1}\theta + z^{-2}E^\bullet,\)

其中 \(z\) 是 \(\mathbb{C}^* = \mathbb{C} \setminus \{0\}\) 上的标准坐标，\(v^\bullet\) 是由向量场 \(v\) 的Frobenius乘法定义的 \(\mathcal{T}_B\) 的一个自同态，而 \(\theta : \mathcal{T}_B \to \mathcal{T}_B\) 是由以下定义的 \(\mathcal{O}_B\)-模态射

\(\theta(v) := \nabla^{\text{L.C.}}_v(E) - \left(1 - \frac{D}{2}\right)v.\)

**定义 1.1.** 满足性质(F1)-(F4)的数据 \(((\cdot, \cdot)^\bullet, e, E)\)，如果相应的Dubrovin连接是平坦的，则称为共形维 \(D\) 的 *Frobenius结构*。

Dubrovin连接的平坦性意味着配对 \((\cdot, \cdot)\) 的Levi-Civita连接 \(\nabla^{\text{L.C.}}\) 是平坦的。假设 \(B\) 是可缩的，并固定一个参考点 \(t^e \in B\)。利用关于 \(\nabla^{\text{L.C.}}\) 的平行输运，将切丛 \(TB = B \times H\) 平凡化，其中 \(H := T_{t^e}B\)。向量空间 \(H\) 自然地与平坦向量场空间相识别。固定 \(H\) 的一组基 \(\{\phi_\alpha\}_{\alpha=1}^N\)。对偶基 \(\{\phi^\alpha\}_{\alpha=1}^N \subset H^*\) 由全局全纯1-形式组成。Frobenius流形的公理意味着 \(\phi^\alpha\) 是闭的，因此，对于某些全纯函数 \(t_\alpha\)，有 \(\phi^\alpha = dt_\alpha\)。虽然 \(t = (t_1, \dots, t_N)\) 可能不是 \(B\) 上的全局坐标，但它们总是局部全纯坐标。此外，根据定义，坐标向量场 \(\partial/\partial t_\alpha = \phi_\alpha\)。

### 1.2. Givental的 \(R\)-矩阵。假设 \(B\) 是一个Frobenius流形。

**定义 1.2.** 如果存在 \(t_0\) 在 \(B\) 中的开邻域 \(B_0\) 以及 \(B_0\) 上的坐标 \(u(t) = (u_1(t), \dots, u_N(t))\)，称为 *规范坐标*，使得

\(\frac{\partial}{\partial u_i} \bullet \frac{\partial}{\partial u_j} = \delta_{i,j} \frac{\partial}{\partial u_j}, \quad \left(\frac{\partial}{\partial u_i}, \frac{\partial}{\partial u_j}\right) = \frac{\delta_{i,j}}{\Delta_j},\)

其中 \(\Delta_j \in \mathcal{O}_B(B_0)\) 且对于所有 \(t \in B_0\)，\(\Delta_j(t) \neq 0\)，则点 \(t_0 \in B\) 称为 *半单*。

所有不是半单的点 \(t \in B\) 的子集 \(\mathcal{K}\) 称为 *焦点集*。它要么是空子集，要么是整个流形 \(B\)，要么是解析超曲面。在这些讲座中，我们将关注 \(\mathcal{K} \neq B\) 的情况。

假设 \(t_0 \in B\) 是一个半单点，且 \(B_0\) 是 \(t_0\) 的一个具有规范坐标 \(u(t) = (u_1(t), \dots, u_N(t))\) 的邻域。让我们构造切丛 \(TB_0 = B_0 \times H\) 的一个平凡化，\((t, v) \mapsto (t, \Psi(t)v)\)，

其中

\(\Psi(t)e_i = \sqrt{\Delta_i} \frac{\partial}{\partial u_i} = \sum_{a=1}^N \sqrt{\Delta_i} \frac{\partial t_a}{\partial u_i} \phi_a,\)

其中 \(\{e_i\}_{i=1}^N\) 是 \(\mathbb{C}^N\) 的标准基。

### 命题 1.3.

存在一个唯一的级数

\( R(t, z) = 1 + \sum_{k=1}^{\infty} R_k(t) z^k, \quad R_k(t) \in \text{End}(\mathbb{C}^N), \)

使得

\(\nabla \left( \Psi(t) R(t, z) e^{U(t)/z} \right) = 0,\)

其中 \( U(t) \) 是一个对角矩阵，其对角元为 \( u_1(t), \dots, u_N(t) \)。该级数满足辛条件 \( R(t, z)R(t, -z)^\text{T} = 1 \)，其中 \( ^\text{T} \) 是关于Frobenius配对的转置。

### 1.3. 量化形式主义。

给定一个配备非退化配对 \((\cdot, \cdot)\) 的向量空间 \( H \) 和一个向量 \( e \in H \)，我们构造向量空间 \( \mathcal{H} := H[[z]] \)，即系数在 \( H \) 中的 \( z \) 的形式Laurent级数空间。形式

\(\Omega(f_1, f_2)(z) = \text{Res}_{z=0} (f_1(-z), f_2(z)) dz\)

将 \( \mathcal{H} \) 变为一个辛向量空间。

令 \(\{\phi^\alpha\}_{\alpha=1}^N \subset H\) 成为关于配对 \((\cdot, \cdot)\) 与 \(\{\phi_\alpha\}_{\alpha=1}^N\) 对偶的基。那么以下线性函数

\( p_{k, \alpha}(f) := \Omega(f, \phi_\alpha z^k), \quad q_{k, \alpha}(f) := \Omega(\phi^\alpha(-z)^{-k-1}, f) \)

是在 \( \mathcal{H} \) 上的Darboux坐标。最后，让我们还引入 *Fock空间*

\(\mathbb{C}_\hbar[q_{k, \alpha} + \delta_{1, \alpha} c_a (1 \le a \le N, k \ge 0)],\)

其中 \(\mathbb{C}_\hbar\) 是 \(\hbar^{\frac{1}{2}}\) 的形式Laurent级数域，常数 \(c_a\) 是 \(e\) 在基 \(\{\phi_\alpha\}\) 中的坐标，即 \(e = \sum_{\alpha=1}^N c_\alpha \phi_\alpha\)。量化形式主义由Fock空间的两个射影表示组成。第一个定义在 \(\mathcal{H}\) 上的二次Hamilton量的Poisson Lie代数上，第二个定义在 \(\mathcal{H}\) 的无穷小辛变换的Lie代数上。

- 1) 假设 \( h \in \mathbb{C}[p_{k, \alpha}, q_{k, \alpha}] \) 是一个任意的形式级数。那么我们定义

\(\widehat{h} := h(\widehat{p}, \widehat{q}) \text{ ,}\)

其中

\(\widehat{p}_{k, \alpha} = \sqrt{\hbar} \frac{\partial}{\partial q_{k, \alpha}}, \quad \widehat{q}_{k, \alpha} = \frac{1}{\sqrt{\hbar}} q_{k, \alpha}\)

并且 \( : : \) 是正则序，即首先应用微分。注意 \(\widehat{h}\) 是一个形式微分算子。一般来说，它可能无法作用于Fock空间。

- 2) 假设现在 \( A \in \text{End}(\mathcal{H}) \) 是一个无穷小辛变换，即，

\(\Omega(Af_1, f_2) + \Omega(f_1, Af_2) = 0, \quad \forall f_1, f_2 \in \mathcal{H}.\)

那么映射 \( f \mapsto Af \) 可以被视为 \(\mathcal{H}\) 上的一个线性Hamilton向量场，其Hamilton量为

\( h_A(f) = \frac{1}{2} \Omega(Af, f). \)

根据定义，$f = \sum_{k,a} (q_{k,a} \phi_a z^k + p_{k,a} \phi^a (-z)^{-k-1})$，所以 $h_A$ 是 $p$ 和 $q$ 的二次函数。我们定义 \(\widehat{A} := h_A\)，换句话说，

\(\widehat{A} = \sum_{k,i \ge 0} \sum_{1 \le i,j \le N} \left( \frac{1}{2\hbar} \Omega(A_i \phi^i z^k, \phi^j z^k) q_{k,i} q_{j,j} + \Omega(A_i \phi^i z^k, \phi^j (-z)^{-1-k}) q_{k,i} \frac{\partial}{\partial q_{j,j}} \right.\)
\(\left. + \frac{\hbar}{2} \Omega(A \phi^i (-z)^{-k-1}, \phi^j (-z)^{-l-1}) \frac{\partial^2}{\partial q_{k,i} \partial q_{l,j}} \right).\)

### 1.4. 总祖先势。

根据定义，Witten-Kontsevich tau函数用于定义在属g且带有n个标记点的稳定Riemann曲面的模空间 \(\overline{\mathcal{M}}_{g,n}\) 上的某些交点数，这些曲面最多具有节点奇异性。更精确地说，

\(\mathcal{D}_{pt}(h, t) = \exp \left( \sum_{g,n=0}^\infty \frac{\hbar^{g-1}}{n!} \int_{\overline{\mathcal{M}}_{g,n}} \mathbf{t}(\psi_1) \cdots \mathbf{t}(\psi_n) \right),\)

其中 \(\mathbf{t}(\psi) = \sum_{k=0}^\infty t_k \psi^k\)，\(h\) 和 \(t_k (k \ge 0)\) 是形式变量，而 \(\psi_i (1 \le i \le n)\) 是 \(\overline{\mathcal{M}}_{g,n}\) 上由第i个标记点处的余切线形成的orbifold线丛的第1 Chern类。Witten（参见[20]）猜想并由Kontsevich（参见[10]）证明，\(\mathcal{D}_{pt}\) 是KdV层级的一个tau函数。

如果 \(t \in B \setminus \mathcal{K}\) 是一个半单点，那么我们定义

(1.1) \(\mathcal{A}_i(h, \mathbf{q}) := \left( \Psi(t) R(t, z) \Psi(t)^{-1} \right)^{\wedge} \prod_{i=1}^N \mathcal{A}_i^{(i)}(h, \mathbf{q}),\)

其中记号如下：算子级数 \(\Psi(t) R(t, z) \Psi(t)^{-1}\) 是形式为 \(e^A\) 的辛变换，其中 \(A\) 是一个无穷小辛变换。其量化定义为 \(e^A\)。形式幂级数 \(\mathcal{A}_i^{(i)}(h, \mathbf{q})\) 通过以下替换从Witten-Kontsevich tau函数得到：

\(h \mapsto h \Delta_i, \quad t_k \mapsto \delta_{k,1} + q_k(u_i),\)

其中 \(\mathbf{q} = (q_0, q_1, \dots)\) 是取值在 \(H\) 上的形式向量变量序列。\(q_k\) 关于基 \(\{\phi_a\}\) 的坐标将记为 \(q_{k,a}\)。那么

\(q_k(u_i) = \sum_{a=1}^N q_{k,a} \frac{\partial u_i}{\partial \theta_a}.\)

形式幂级数 (1.1) 称为相应的半单Frobenius结构的 *总祖先势*。很容易检查 \(\mathcal{A}_i(h, \mathbf{q})\) 是Fock空间的一个元素。

## 2. 奇异性理论中的对偶子空间

Frobenius流形的首批例子可以在K. Saito的工作中找到（参见[18]）。Frobenius流形的概念当时尚不存在。Saito研究了他称为 *原始* 的某些全纯形式的周期。特别是，他在带有孤立临界点的全纯函数的miniversal展开的基上引入了一种平坦结构。结果表明，Saito的平坦结构与Frobenius流形的平坦结构一致。在这次讲座中，我们希望概述Saito的理论。





### 2.1. 奇点理论。

假设 \( f \in \mathcal{O}_{\mathbb{C}^n, 0} \) 是在 0 处具有孤立临界点且临界值为 \( f(0) = 0 \) 的全纯函数的函元。令 \( x = (x_1, \dots, x_n) \) 表示 \( \mathbb{C}^n \) 上的标准坐标系。代数

\( H = \mathcal{O}_{\mathbb{C}^n, 0} / (\partial_{x_1} f, \dots, \partial_{x_n} f) \)

称为 \( f \) 的局部代数。文献中也使用 Milnor 环、Jacobi 代数和 Tjurina 代数等名称。Rückert Nullstellensatz 定理表明 \( H \) 是 \( \mathbb{C} \) 上的有限维向量空间。其维数 \( N \) 称为 Milnor 数。让我们固定一组全纯函元 \( \phi_i \in \mathcal{O}_{\mathbb{C}^n, 0} \) (\( 1 \le i \le N \))，它们表示 \( H \) 的一组基。令

\( F(x, s) = f(x) + \sum_{i=1}^N s_i \phi_i(x) \)

其中 \( s = (s_1, \dots, s_N) \) 是变形参数。

让我们为函数 \( F \) 仔细选择定义域 \( X \)（参见 [3]）。令

\( |x| = \sqrt{|x_1|^2 + \dots + |x_n|^2} \) 为标准欧几里得范数。

首先，我们选择一个足够小的数 \( r > 0 \)，使得函元 \( f \) 和 \( \phi_i \) (\( 1 \le i \le N \)) 可以在球 \( |x| \le r \) 内由全纯函数表示，函数 \( f(x) \) 在 \( |x| < r \) 中除了 \( x = 0 \) 之外没有其他临界点，并且由 \( f(x) = 0 \) 定义的超曲面与所有 \( 0 < r' \le r \) 的球面 \( |x| = r' \) 相交横切。然后我们选择一个小开盘 \( \Delta = \{ \lambda \in \mathbb{C} \mid |\lambda| < \delta \} \) 和一个小开球 \( B = \{ s \in \mathbb{C}^N \mid |s| < \eta \} \)，使得对于所有 \( (s, \lambda) \in B \times \Delta \)，超曲面

\( X_{s, \lambda} := \{ x \in \mathbb{C}^n \mid |x| \le r, F(x, s) = \lambda \} \)

与球面 \( |x| = r \) 相交横切。令

\( X := \{ (x, s) \in \mathbb{C}^n \times B \mid |x| < r, F(x, s) \in \Delta \} \)。

注意，\( X \) 与超曲面双全纯

\( \{ x \mid |x| < r, |s| < \eta, |\lambda| < \delta, F(x, s) = \lambda \} \)。

由于开球的乘积是 Stein 流形，而 Stein 流形上的非奇异超曲面也是 Stein，因此 \( X \) 是一个 Stein 定义域，即对于 \( X \) 上所有连贯层 \( \mathcal{F} \)，当 \( q > 0 \) 时有 \( H^q(X, \mathcal{F}) = 0 \)。

令 \( F_{x_i} = \partial F / \partial x_i \) (\( 1 \le i \le n \))，并回顾相应的 Koszul 复形，即自由 \( \mathcal{O}_X \)-模复形 \( (\wedge^p(\mathcal{O}_X^n), \partial_p) \)，集中在次数 \( p \in [0, n] \)，其中次数 \( p \) 的微分定义为

\( \partial_p(e_{i_1} \wedge \dots \wedge e_{i_p}) := \sum_{j=1}^p (-1)^{j-1} F_{x_{i_j}} e_{i_1} \wedge \dots \wedge \widehat{e_{i_j}} \wedge \dots \wedge e_{i_p} \)。

令 \( \mathcal{O}_C := \mathcal{O}_X / (F_{x_1}, \dots, F_{x_n}) \)。层 \( \mathcal{O}_C \) 的支持与相对临界集 \( C \subset X \) 重合，该集由方程 \( F_{x_1} = \dots = F_{x_n} = 0 \) 定义。令 \( p: X \to B \) 为由投影 \( \mathbb{C}^n \times B \to B \) 诱导的映射。映射

\( \mathcal{T}_B \to p_* \mathcal{O}_C, \quad \frac{\partial}{\partial s_i} \mapsto \frac{\partial F}{\partial s_i} \pmod{\partial_{x_1} F, \dots, \partial_{x_n} F} \)

称为 Kodaira-Spencer 映射。

### 提议 2.1.

如果定义域 \( X \) 定义中的数 \( r, \delta, \eta \) 足够小，则满足以下两个条件：

- a) Koszul 复形给出了 \( \mathcal{O}_C \) 的分辨率，即，

  $0 \to \wedge^n(\mathcal{O}_X^n) \to \wedge^{n-1}(\mathcal{O}_X^n) \to \cdots \to \wedge^1(\mathcal{O}_X^n) \to \mathcal{O}_X \to \mathcal{O}_C \to 0$

  是 $\mathcal{O}_X$-模的精确序列。

- b) Kodaira-Spencer 映射是同构。

### 证明.

部分 a) 是关于完全交集的标准事实。让我们证明部分 b)。由于 $0 \in X$ 是 $(p|_C)^{-1}(0)$ 的孤立点，通过选择足够小的数 $(r, \delta, \eta)$，我们可以缩小 \( X \) 并安排 \( p|_C : C \to B \) 为有限映射。那么 \( p_*\mathcal{O}_C \) 是一个连贯层。因此，我们只需检查 Kodaira-Spencer 映射在 \( 0 \in B \) 处的函元是否为同构。

请注意，\( p_*\mathcal{O}_C \) 在 \( 0 \) 处的茎是 \( \mathcal{N} := \mathcal{O}_{X,0}/(F_{x_1}, \dots, F_{x_n}) \)。我们声称 \( \mathcal{N} \) 是一个平坦的 \( \mathcal{O}_{B,0} \)-模。令 \( A = \mathcal{O}_{X,0} \)，\( R = \mathcal{O}_{B,0} \) 和 \( \mathfrak{m} = (s_1, \dots, s_N)R \)。令 \( F_i \in A \) 为 \( F_{x_i} \) 的函元。请注意，在商映射

\( A \to \overline{A} := A/\mathfrak{m}A = \mathcal{O}_{\mathbb{C}^n, 0}, \)

下，\( F_i \) 映射到 \( f_i := f_{x_i} \)。我们回顾 [1] 的推论 5.7，得到 \( \mathcal{N} = A/(F_1, \dots, F_n) \) 是平坦的 \( R \)-模，当且仅当 \( (f_1, \dots, f_n) \) 之间的每个关系都可以提升到 \( F_1, \dots, F_n \) 之间的关系。假设 \( a_1 f_1 + \cdots + a_n f_n = 0 \) (\( a_i \in \mathcal{O}_{\mathbb{C}^n, 0} \)) 是给定的关系。对应于序列 \( (f_1, \dots, f_n) \) 的 Koszul 复形是精确的，因为对应的零点集是完全交集。因此，存在一个斜对称矩阵 \( (b_{ij})_{1 \le i,j \le n} \)，其项在 \( \mathcal{O}_{\mathbb{C}^n, 0} \) 中，使得 \( a_i = \sum_j b_{ij} f_j \)。让我们为每个项选择一个提升 \( \tilde{b}_{ij} \in A \) 并定义 \( \tilde{a}_i := \sum_j \tilde{b}_{ij} F_j \)。那么 \( \tilde{a}_1 F_1 + \cdots + \tilde{a}_n F_n = 0 \) 是给定关系的一个提升。

令 \( \mathcal{M} := \mathcal{T}_{B,0} \)，并令 \( \varphi : \mathcal{M} \to \mathcal{N} \) 为 Kodaira-Spencer 映射的函元。让我们证明 \( \varphi \) 是满射。单射性类似。令 \( \mathcal{M}' = \varphi(\mathcal{M}) \)，并对精确序列

\( 0 \to \mathcal{M}' \to \mathcal{N} \to \mathcal{N}' = \mathcal{N}/\mathcal{M}' \to 0 \)

进行 \( \otimes_R R/\mathfrak{m} \) 张量积，并观察相应的长精确序列

\( 0 \to \text{Tor}_1^R(\mathcal{N}', R/\mathfrak{m}) \to \mathcal{M}' \otimes_R R/\mathfrak{m} \to \mathcal{N} \otimes_R R/\mathfrak{m} \to \mathcal{N}' \otimes_R R/\mathfrak{m} \to 0, \)

其中我们使用了 \( \mathcal{N}' \) 是平坦的 \( R \)-模，因此 \( \text{Tor}_1^R(\mathcal{N}', R/\mathfrak{m}) = 0 \)。请注意，\( F \) 的构造使得 Kodaira-Spencer 映射在向量空间 \( \mathcal{M} \otimes_R R/\mathfrak{m} = T_0 B \) 和 \( \mathcal{N} \otimes_R R/\mathfrak{m} = H \)（\( f \) 的局部环）之间诱导了一个同构。因此，\( \mathcal{M}' \otimes_R R/\mathfrak{m} \cong \mathcal{N} \otimes_R R/\mathfrak{m} \)。上述长精确序列给出 \( \text{Tor}_1^R(\mathcal{N}', R/\mathfrak{m}) = 0 \) 和 \( \mathcal{N}' \otimes_R R/\mathfrak{m} = 0 \)。Tor 群的消失意味着（平坦性局部判据）\( \mathcal{N}' \) 是平坦的 \( R \)-模 \( \Rightarrow 0 = \mathcal{N}' \otimes_R (R/\mathfrak{m}) = \mathcal{N}'/\mathfrak{m}\mathcal{N}' \)，即 \( \mathcal{N}' = \mathfrak{m}\mathcal{N}' \)。特别是，由于 \( \mathfrak{m} \) 包含在局部环 \( A \) 的极大理想 \( \mathfrak{m}_A \) 中，我们得到 \( \mathcal{N}' = \mathfrak{m}_A \mathcal{N}' \)。只需回顾 Nakayama 引理，即 \( \mathcal{N}' = 0 \)，也就是 \( \varphi(\mathcal{M}) = \mathcal{M}' = \mathcal{N} \)。

从现在起，我们在定义域 \( X \) 的定义中固定数 \( (r, \delta, \eta) \)，使得上述横切条件和提议 2.1 中的陈述都成立。

### 2.2. 扭曲 de Rham 共体学。

令 \( p : X \to B \) 为由投影 \( \mathbb{C}^n \times B \to B \) 诱导的映射。令 \( (\Omega_X^\bullet / d_B \Omega_X^\bullet) \) 为相对全纯 de Rham 复形，即，

\( \Omega_{X/B}^i := \Omega_X^i / p^* \Omega_B^1 \wedge \Omega_X^{i-1}, \)

其中 \( \Omega_X^k \) 是 \( X \) 上全纯微分形式层，相对 de Rham 微分 \( d_{X/B} \) 由 \( \Omega_X^\bullet \) 上的 de Rham 微分 \( d_X \) 诱导。让我们在 \( B \) 上定义以下层：

(2.1)
$$
\mathcal{F} := p_* \Omega_{X/B}^k[[z]] / (zd_{X/B} + d_{X/B}F) \wedge p_* \Omega_{X/B}^{k-1}[[z]].
$$

层 \( \mathcal{F} \) 配备了如下定义的 Gauss-Manin 连接：令 \( U \) 为 \( B \) 的一个开 Stein 子集。则可以证明

$$
\mathcal{F}(U) = \Omega_{X/B}^n(p^{-1}U)[[z]] / (zd_{X/B} + d_{X/B}F) \wedge \Omega_{X/B}^{n-1}(p^{-1}U)[[z]].
$$

若 \( \varphi \in \Omega_{X/B}^n(p^{-1}U)[[z]] \)，则令 \( [\varphi] \) 表示 \( \varphi \) 在 \( \mathcal{F}(U) \) 中的等价类。令

$$
\text{rel} : \Omega_X^k \to \Omega_{X/B}^k = \Omega_X^k / (p^*\Omega_B^1 \wedge \Omega_X^{k-1})
$$

为规范商映射。最后，对于每个向量场 \( v \in \mathcal{T}_B(U) \) 都有一个提升 \( \tilde{v} \in \mathcal{T}_X(p^{-1}U) \)，使得对每个 \( g \in \mathcal{O}_B(U) \) 有 \( v(g) = \tilde{v}(g \circ p) \)。

$$
\nabla_v[\varphi] := [\text{rel} \iota_v((d_X + z^{-1}d_XF \wedge)\varphi)],
$$

$$
\nabla_{\partial/\partial z}[\varphi] := [\frac{\partial \varphi}{\partial z} - z^{-2}F\varphi - \frac{n}{2}z^{-1}\varphi],
$$

其中 \( v \in \mathcal{T}_B(U) \)。

直观地，Gauss-Manin 连接可以这样理解：假设我们有一个微分形式

$$
\varphi = g(x,s,z)dx_1 \cdots dx_n, \quad g \in \mathcal{O}_X(p^{-1}U)[[z]].
$$

振荡形式 \(e^{F/z}\varphi\) 相对于相对 de Rham 微分 \(zd_{X/B}\) 是精确的，当且仅当 \(\varphi\) 相对于扭曲微分 \(zd_{X/B} + d_{X/B}F \wedge\) 是精确的。因此，我们可以将扭曲 de Rham 共轭类 \([\varphi]\) 视为一个形式振荡积分

(2.2)
$$
[\varphi] = \frac{1}{(-2\pi i)^{n/2}} \int e^{F(x,s)/z} g(x,s,z) dx_1 \cdots dx_n.
$$

在这种解释下，Gauss-Manin 导数 \(\nabla_{\partial/\partial s_i}\) 和 \(\nabla_{\partial/\partial z}\) 对应于对积分关于参数 \(s_i\) 和 \(z\) 进行形式微分。

### 提议 2.2.

假设

$$
\omega = \sum_{k=0}^\infty g_k(x,s)z^k dx_1 \cdots dx_n \in \Omega_{X/B}^n(X)[[z]]
$$

满足对所有 \( (x,s) \in X \) 有 \( g_0(x,s) \neq 0 \)。那么映射

$$
P_\omega : \mathcal{T}_B[[z]] \to \mathcal{F}, \quad \frac{\partial}{\partial s_i} \mapsto z\nabla_{\frac{\partial}{\partial s_i}}[\omega]
$$

是 \(\mathcal{O}_B[[z]]\)-模的同构。

提议 2.2 的证明通过直接计算得出，利用我们固定了一个满足提议 2.1 的定义域 \( X \)。

### 提议 2.3.

存在唯一的 \(\mathcal{O}_B\)-双线性配对

$$
K_F : \mathcal{F} \otimes_{\mathcal{O}_B} \mathcal{F} \to \mathcal{O}_B[[z]]
$$

满足以下条件

- (i)
  $$
  K_F(\omega_1, \omega_2) = K_F(\omega_2, \omega_1)^*, \text{ 其中 } * \text{ 是变换 } z \mapsto -z.
  $$





- (ii) \( p(z)K_F(\omega_1, \omega_2) = K_F(p(z)\omega_1, \omega_2) = K_F(\omega_1, p(-z)\omega_2) \).

- (iii) 如果 \( \xi = \partial/\partial s_a \) 或 \( \xi = z\partial/\partial z \)，则 \( \xi K_F(\omega_1, \omega_2) = K_F(\nabla_\xi \omega_1, \omega_2) + K_F(\omega_1, \nabla_\xi \omega_2) \).

- (iv) 令 \( K_F(\omega_1, \omega_2) = \sum_{m=0}^\infty K_F^{(m)}(\omega_1, \omega_2)z^m \)。则

\[
K_F^{(0)}(\omega_1, \omega_2) = \frac{1}{(2\pi i)^n} \int_{|F_{s_1}|=\dots=|F_{s_n}|=\epsilon} \frac{\phi_1(x,s)\phi_2(x,s)}{F_{s_1}\cdots F_{s_n}} dx_1 \cdots dx_n,
\]

其中
\[
\omega_i = (\phi_i(x,s) + O(z))dx_1 \cdots dx_n, \quad i=1,2.
\]

### 2.3. 对偶子空间.

令 \( \widehat{\mathbb{H}}(f, \mathbb{C}) \) 为层 \( \mathcal{F}(z)|_0 \) 在 \( 0 \in B \) 处的纤维。存在从层 \( p_*\Omega_X \) 在 0 处的纤维到 \( \Omega_{\mathbb{C}^n,0}^n \) 的自然限制映射，它诱导出一个同构

\[
\widehat{\mathbb{H}}(f, \mathbb{C}) = \Omega_{\mathbb{C}^n,0}^n\langle z \rangle / (zd + df \wedge) \Omega_{\mathbb{C}^n,0}^{n-1}\langle z \rangle.
\]

使用高阶残余配对，我们定义如下的辛配对

\[
\Omega(\omega_1, \omega_2) := \text{Res}_{z=0} K_f(\omega_1, \omega_2) dz, \quad \omega_1, \omega_2 \in \widehat{\mathbb{H}}(f, \mathbb{C}),
\]

其中残余被正式理解为 \( dz/z \) 前面的系数。注意

\[
\widehat{\mathbb{H}}_+(f, \mathbb{C}) := \Omega_{\mathbb{C}^n,0}^n[z] / (zd + df \wedge) \Omega_{\mathbb{C}^n,0}^{n-1}[z]
\]

是一个拉格朗日子空间。

### 定义 2.4.

拉格朗日子空间 \( P \subset \widehat{\mathbb{H}}(f, \mathbb{C}) \) 被称为

- a) 对偶子空间，如果 \( \widehat{\mathbb{H}}(f, \mathbb{C}) = \widehat{\mathbb{H}}_+(f, \mathbb{C}) \oplus P \) 且 \( z^{-1}P \subset P \)。
- b) 齐次的，如果 \( \nabla_{z\partial/\partial z}P \subset P \)。

为避免记号繁琐，令 \( \widehat{\mathbb{H}}_+ := \widehat{\mathbb{H}}_+(f, \mathbb{C}) \) 和 \( \widehat{\mathbb{H}} := \widehat{\mathbb{H}}(f, \mathbb{C}) \)。

### 提议 2.5.

如果 \( P \) 是齐次对偶子空间，则以下陈述成立。

- a) 投影 \( \widehat{\mathbb{H}}_+ \to \widehat{\mathbb{H}}_+/z\widehat{\mathbb{H}}_+ \) 有一个唯一截面 \( \sigma_P \)，使得 \( \text{Im}(\sigma_P) = \widehat{\mathbb{H}}_+/zP \)。

- b) 令 \( \Omega_f := \widehat{\mathbb{H}}_+/z\widehat{\mathbb{H}}_+ = \Omega_{\mathbb{C}^n,0}^n/df \wedge \Omega_{\mathbb{C}^n,0}^{n-1} \)，并令 \( \widehat{\sigma}_P : \Omega_f[z] \to \widehat{\mathbb{H}} \) 为 \( \sigma_P \) 的唯一 \( \mathbb{C}[[z]] \)-线性扩展。则 \( \widehat{\sigma}_P \) 是一个同构，且
\[
\widehat{\mathbb{H}}_+ = \Omega_f[[z]], \quad P = \Omega_f[z^{-1}]z^{-1}.
\]

- c) 如果 \( \{v_i\}_{i=1}^N \) 是 \( \widehat{\mathbb{H}}_+ \oplus 2P \) 的一组基，则对于所有 \( m > 0 \) 和 \( 1 \le i, j \le N \)，有 \( K^{(m)}(v_i, v_j) = 0 \)。

- d) 在 \( \widehat{\sigma}_P \) 下，Gauss-Manin 连接的形式为
\[
z\nabla_{\partial/\partial z} = z \frac{\partial}{\partial z} - z^{-1}\rho - \theta_P,
\]

其中 \( \rho \in \text{End}(\Omega_f) \) 是乘以 \( f \) 的算子，而 \( \theta_P \in \text{End}(\Omega_f) \) 是一个与 \( z \) 无关的线性算子。

证明是定义的直接结果。

### 注释 2.6.

一般来说，我们没有算子 \(\theta_P\) 的内在描述。如果齐次对偶子空间 \(P\) 是特殊类型，则 \(\theta_P\) 与所谓的 Kashiwara-Malgrange 过滤的分级算子一致（参见第 3.2 节和第 3.3 节）。

## 3. 奇异性理论中的 Frobenius 流形

在本节中，我们将概述与齐次对偶子空间的选择相对应的 Frobenius 结构的构造。首先，我们将遵循 [11] 的工作进行形式处理。然后，我们希望得出形式构造解析性的准则。

### 3.1. 形式 Frobenius 流形.

让我们回顾全纯函数元 \(f \in \mathcal{O}_{\mathbb{C}^n,0}\)，其最小普遍变形 \(F\)，变形参数 \(s = (s_1, \dots, s_N)\)，以及扭曲的 de Rham 共轭群 \(\widehat{\mathbb{H}}_+ = \widehat{\mathbb{H}}_+(f, \mathbb{C})\) 和 \(\widehat{\mathbb{H}} := \widehat{\mathbb{H}}(f, \mathbb{C})\)。所有这些数据在第 2 节中引入。

假设 \(P \subset \widehat{\mathbb{H}}\) 是一个齐次对偶子空间。注意，乘以 \(e^{(F-f)/z}\) 定义了一个 \(\mathbb{C}[s,z]\)-线性映射 \(\widehat{\mathcal{F}}_0 \to \widehat{\mathbb{H}}[s]\)，其中

\[
\widehat{\mathcal{F}}_0 := \Omega^0_{\mathbb{C}^n,0}[s,z]/((zd + dF \wedge)\Omega^{n-1}_{\mathbb{C}^n,0}[s,z]).
\]

是在 \(s=0\) 处层 (2.1) 的函数元 \(\mathcal{F}_0\) 的形式补全。注意，在上述定义中，\(d\) 由 \(\mathbb{C}^n\) 上的 de Rham 微分诱导，因此它是 \(\mathbb{C}[s,z]\)-线性的。让我们选择全纯形式 \(v_i \in \Omega^0_{\mathbb{C}^n,0}[s]\) (\(1 \le i \le N\))，它们表示 \(\sigma_P(\Omega_f) = \widehat{\mathbb{H}}_+ \cap z P\) 的一组基。则我们有

\[
[e^{(F-f)/z} \tau_{ij}]_f = \sum_{i=1}^N [v_i]_f E_{i,j}(s,z),
\]

其中对于全纯形式 \(v \in \Omega^0_{\mathbb{C}^n,0}\)，我们用 \([v]_f\) 和 \([v]_P\) 分别表示其在 \(\widehat{\mathbb{H}}_+\) 和 \(\widehat{\mathcal{F}}_0\) 中的等价类，且 \(E_{i,j}(s,z) \in \mathbb{C}\{s\}[z]\)。让我们用 \(E(s,z)\) 表示条目为 \(E_{i,j}(s,z)\) 的 \(N \times N\) 矩阵。注意存在 Birkhoff 分解 \(E(s,z) = T(s,z)A(s,z)^{-1}\)，其中 \(T(s,z)\) 和 \(A(s,z)\) 的条目分别是 \(\mathbb{C}[[z^{-1}]]s]z^{-1}\) 和 \(\mathbb{C}[s,z]z^{-1}\) 中的形式幂级数，且在 \(z = \infty\) 处，矩阵 \(T = 1\)。这样的分解在 \(s=0\) 时是显然的，并且一般来说通过比较 \(s\) 的 Taylor 级数展开前面的系数来扰动地得到。

令 \(\widehat{v}_j = \sum_{i=1}^N v_i A_{i,j}(s,z)\)，然后

\[
[\widehat{v}]_F = ([\widehat{v}_1]_F, \dots, [\widehat{v}_N]_F)
\]

是一个行向量，其条目在 \(\widehat{\mathcal{F}}_0\) 中。

### 提议 3.1.

Gauss-Manin 连接的形式为

\[
z\nabla_{\partial/\partial s_i} [\widehat{v}]_F = [\widehat{v}]_F \Gamma_i(s) \quad (1 \le i \le N)
\]
\[
z\nabla_{\partial/\partial s_i} [\widehat{v}]_F = [\widehat{v}]_F (-\rho(s)z^{-1} - \theta_P),
\]

其中 \(\Gamma_i(s)\) 和 \(\rho(s)\) 是 \(N \times N\) 矩阵，分别表示在

\[
\widehat{\mathcal{O}}_F := \Omega^0_{\mathbb{C}^n,0}[s]/dF \wedge \Omega^{n-1}_{\mathbb{C}^n,0}[s] = \widehat{\mathcal{F}}_0/z\widehat{\mathcal{F}}_0
\]

中乘以 \(\frac{\partial F}{\partial s_i}\) 和 \(F\)，相对于基 \([\widehat{v}]_F\)，且 \(\theta_P\) 是一个与 \(s\) 无关的 \(N \times N\) 矩阵。

注意，对于 \(s = 0\)，行向量 \([\widehat{v}]_F\) 变为 \(([v_1]_f, \dots, [v_N]_f)\)。根据提议 2.5，共轭类 \([v_i]_f\) 构成 \(\widehat{\mathbb{H}}\) 的一个 \(\mathbb{C}\{z\}\)-基。稍微滥用记号，我们也用 \(\theta_P\) 表示相对于基 \(([v_1]_f, \dots, [v_N]_f)\) 和 \((\sigma_P^{-1}([v_1]_F), \dots, \sigma_P^{-1}([v_N]_F))\) 由矩阵 \(\theta_P\) 表示的线性算子，它们在 \(\text{End}(\widehat{\mathbb{H}})\) 和 \(\text{End}(\Omega_f)\) 中。我们将使用算子 \(\theta_P \in \text{End}(\Omega_f)\) 在 \(\Omega_f\) 上定义一个分级。假设 \(\omega \in \Omega_f\) 是一个齐次形式，即 \(\theta_P(\omega) = -\alpha \omega\) 且 \(\Omega_f = \mathcal{O}_{\mathbb{C}^n,0} \omega\)。令

\[
\sigma_P(\omega) = \sum_{i=1}^N c_i [v_i]_f
\]

和

\[
\tilde{\omega} := \sum_{i=1}^N c_i \tilde{v}_i \in \Omega^0_{\mathbb{C}^n,0}[s,z].
\]

我们有以下交换图：

\[
\widehat{\mathcal{T}}_{B,0}[z] \xrightarrow{\text{mod } z} \widehat{\mathcal{T}}_{B,0} \xrightarrow{\cong} \mathcal{O}_{\mathbb{C}^n,0}[s]/\langle \partial_x F, \dots, \partial_{x_n} F \rangle
\]
\[
\downarrow P_\infty \qquad \qquad \downarrow \qquad \qquad \downarrow x \times (\tilde{\omega})
\]
\[
\widehat{\mathcal{F}}_0 \xrightarrow{\pi} \widehat{\Omega}_F = \widehat{\mathcal{F}}_0/z\widehat{\mathcal{F}}_0 \xrightarrow{\cong} \mathcal{O}_{\mathbb{C}^n,0}[s]\pi(\tilde{\omega})
\]

其中 \(P_\infty\) 是提议 2.2 中定义的周期映射，自然商映射是 \(\pi\)，第一行中的同构是 Kodaira-Spencer 同构，第二行中的同构是恒等映射。令 \(e, E \in \widehat{\mathcal{T}}_{B,0}\) 和 \(\xi_i \in \widehat{\mathcal{T}}_{B,0}[z]\) (\(1 \le i \le N\)) 满足

\[
\pi(z\nabla_e[\tilde{\varphi}]_F - [\tilde{\omega}]_F) = 0, \quad \pi(z\nabla_E[\tilde{\varphi}]_F - F[\tilde{\omega}]_F) = 0, \quad z\nabla_{\xi_i}[\tilde{\varphi}]_F = [\tilde{v}_i]_F.
\]

注意，\(e\) 和 \(E\) 分别在 Kodaira-Spencer 同构下对应于 \(1\) 和 \(F\)。此外，在 Kodaira-Spencer 同构下，\(\widehat{\mathcal{T}}_{B,0}\) 成为一个代数。

### 提议 3.2.

- a) 存在一个形式坐标系 \(t = (t_1, \dots, t_N)\) (\(t_i \in \mathbb{C}\{s\}\))，使得 \(\xi_i = \frac{\partial}{\partial t_i}, (1 \le i \le N)\)。
- b) 高阶残余配对 \(K_F(\tilde{v}_i, \tilde{v}_j) = K_F(v_i, v_j)\) 不依赖于 \(s\)。
- c) 令

\[
(\frac{\partial}{\partial t_i} \frac{\partial}{\partial t_j}) := K_F(\tilde{v}_i, \tilde{v}_j) = K_F(v_i, v_j) = K_F^{(0)}(v_i, v_j).
\]

则 \((\widehat{\mathcal{T}}_{B,0}, E, e, (\cdot, \cdot))\) 是一个形式 Frobenius 流形。

### 3.2. Frobenius 结构的解析性.

Li-Li-Saito 的形式 Frobenius 流形（见提议 3.2）将是解析的，如果 \(\sigma_P\) 恰好是 *好截面* 在 M. Saito 的意义下（见 [15] 中的定义 3.3）。让我们回顾好截面的概念。令

\[
\mathbb{H}_{i+1}(f, \mathbb{C}) = \Omega^{n,0}_{\mathbb{C}^n,0} / df \wedge d\Omega^{n-2}_{\mathbb{C}^n,0}.
\]

这是一个被称为 *Brieskorn 格* 的 \(\mathcal{O}_{\mathbb{C}^n,0}\)-模。它也是一个 \(\mathbb{C}[z]\)-模（甚至是一个 \(\mathbb{C}\{\{z\}\}\)-模），其中 \(z\) 的作用由

\[
z \cdot [\varphi] = -[df \wedge d^{-1}\varphi], \quad \varphi \in \Omega^n_0.
\]

给出。





其中 \(d^{-1}\varphi\) 是一个 \((n-1)\)-形式 \(\eta \in \Omega_{c^n,0}^{n-1}\)，满足 \(d\eta = \varphi\)。由于 de Rham 复合 \((\Omega_{c^n,0}^\bullet, d)\) 的高阶共调消失，我们总可以选取这样的形式 \(\eta\)，且等价类 \([d\eta \wedge \eta] \in \mathbb{H}_+(f, \mathbb{C})\) 与 \(\eta\) 的选取无关。商映射 \(\Omega_{c^n,0}^{n-1} \to \widehat{\mathbb{H}}_+(f, \mathbb{C})\) 诱导出嵌入 \(\mathbb{H}_+(f, \mathbb{C}) \subset \widehat{\mathbb{H}}_+(f, \mathbb{C})\)。换句话说，布里斯科恩格被识别为 \(\widehat{\mathbb{H}}_+(f, \mathbb{C})\) 中可由全纯形式表示的共调类。

让我们也回顾一下所谓的加沙瓦-马朗日滤波。令

\(\widehat{\mathbb{H}}_+^\alpha := \{v \in \widehat{\mathbb{H}}_+(f, \mathbb{C}) \mid (k\nabla_{\partial/\partial \alpha} - \alpha)^r v = 0 \text{ for } r \gg 0\}.\)

已知 \(\alpha \in \mathbb{Q}\)，否则 \(\widehat{\mathbb{H}}_+^\alpha = 0\)，且有

\(\widehat{\mathbb{H}} = \bigoplus_{\alpha \in \mathbb{Q}} \widehat{\mathbb{H}}_+^\alpha.\)

然后 \(\widehat{\mathbb{H}}^{\ge \alpha} := \widehat{\mathbb{H}}_{\ge \beta > \alpha} \widehat{\mathbb{H}}_+^\beta\) 定义了一个称为加沙瓦-马朗日滤波的递减详尽滤波。令 \(\Omega_f^\alpha := \widehat{\mathbb{H}}^\alpha / z \widehat{\mathbb{H}}^{\alpha+1}\) 和 \(\Omega_f^{\ge \alpha} := \bigoplus_{\beta \ge \alpha} \Omega_f^\beta\) 为诱导滤波。

### 提议 3.3 (M. Saito). 如果 \(P\) 是一个齐次对偶子空间，满足，

- (i) \(\sigma_P(\Omega_f) \subset \mathbb{H}_+(f, \mathbb{C})\),
- (ii) \(\sigma_P(\Omega_f^{\ge \alpha}) \subset \widehat{\mathbb{H}}_+^{\ge \alpha}\).

则提议 3.2 中的正式弗罗本尼乌斯结构是解析的。

该提议的证明可从 B. Malgrange ([12, 13]) 的结果中得到。更多细节请参见 [15] 中的第 4.3 节。

### 3.3. 霍奇级次算子.

假设 \(P\) 是一个齐次对偶子空间，并令 \(\tilde{\sigma}_P : \Omega_f[\partial] \to \widehat{\mathbb{H}}_+(f, \mathbb{C})\) 为提议 2.5, b) 中的同构。高斯-马宁连接形式为

\(\nabla_{z\partial/\partial z} = \frac{\partial}{\partial z} - z^{-1}\rho - \theta_P, \quad \rho, \theta_P \in \text{End}(\Omega_f).\)

### 定义 3.4. 线性算子 \(\theta_P\) 被称为霍奇级次算子，当且仅当它可对角化且 \([\theta_P, \rho] = -\rho\)。

### 引理 3.5. 假设 \(\theta_P\) 是一个霍奇级次算子。在同构 \(\tilde{\sigma}_P\) 下，加沙瓦-马朗日滤波形式为

\(\widehat{\mathbb{H}}^{\ge \alpha} = \text{Span}_{\mathbb{C}}\{\varphi_i z^k \mid k - \theta_i \ge \alpha\},\)

其中 \(\{\varphi_i\}_{i=1}^N\) 是 \(\theta_P\) 的特征基，\(\{\theta_i\}_{i=1}^N\) 是对应的特征值。

### 证明. 为了避免繁琐的记号，令 \(\theta := \theta_P\)。在同构 \(\tilde{\sigma}_P\) 下，高斯-马宁连接形式为

\(z\nabla_{\partial/\partial z} = z\partial_z - z^{-1}\rho - \theta = z^\theta(z\partial_z - \rho)z^{-\theta}.\)

令 \(v = \sum_{i,k} c_{i,k} \varphi_i z^k \in \Omega_f[\partial]\)。我们有

\((z\nabla_{\partial/\partial z} - \alpha)^n(\varphi_i z^k) = z^{\theta - \alpha}(k - \theta_i - \alpha - p)^n \varphi_i z^k.\)

当且仅当 \(k = \theta_i + \alpha\) 时，对于 \(n \gg 0\) 上式为 0。注意满足 \(k = \theta_i + \alpha\) 的 \((k, i)\) 只有有限个，因此若 \(v \in \widehat{\mathbb{H}}^\alpha\)，则 \(v\) 是 \(\varphi_i z^k\) 的有限线性组合。

将使得 \(\Omega_f^j \neq 0\) 的数 \(\alpha\) 集合按递增序列排列，并将每个 \(\alpha\) 重复 \(\dim_{\mathbb{C}} \Omega_f^\alpha\) 次。我们得到一个序列 \(\alpha_1 \le \alpha_2 \le \cdots \le \alpha_N\)，称为 *斯滕布林克谱*。注意，我们对高斯-马宁连接的定义与标准定义不同，差异在于振荡积分前的归一化因子 \((-2\pi i)^{-n/2}\) 对应的平移（参见公式 (2.2)）。在我们的设置中，斯滕布林克谱具有以下对称性：\(\alpha_i + \alpha_{N+1-i} = 0\)。引理 3.5 蕴含，若 \(\theta_P\) 是霍奇级次算子，则 \(\theta_P\) 的特征值与斯滕布林克谱一致。特别是，它们是与 \(P\) 无关的有理数。

### 定理 3.6.

若 \(\theta_P\) 是霍奇级次算子，则 \(\sigma_P\) 是一个好截面，即 \(\sigma_P(\Omega_f) \subset \mathbb{H}_+(f, \mathbb{C})\) 且 \(\sigma_P(\Omega_f^{\ge \alpha}) \subset \widehat{\mathbb{H}}^{\ge \alpha}\)。

### 证明. 首先我们证明 \(\sigma_P(\Omega_f^{\ge 0}) \subset \widehat{\mathbb{H}}_+^{\ge 0}(f, \mathbb{C})\)。令 \(\{\varphi_i\}\) 为 \(\theta_P\) 的特征基，特征值为 \(\{\theta_i\}\)。令 \(v_i = \sigma_P(\varphi_i)\)。根据引理 3.5，高斯-马宁连接的广义特征空间有以下公式

\(\widehat{\mathbb{H}}_+^\alpha = \text{Span}_{\mathbb{C}}\{v_i^{\ge k} \mid k \ge 0 \text{ and } \alpha = k - \theta_i\}.\)

因此，在投影 \(\pi : \widehat{\mathbb{H}}_+ \to \Omega_f\) 下，有

\(\pi(\widehat{\mathbb{H}}_+^\alpha) = \text{Span}_{\mathbb{C}}\{\varphi_i \mid -\theta_i = \alpha\}.\)

因此，

\(\Omega_f^{\ge \alpha} = \text{Span}_{\mathbb{C}}\{\varphi_i \mid -\theta_i \ge \alpha\}.\)

包含关系 \(\sigma_P(\Omega_f^{\ge \alpha}) \subset \widehat{\mathbb{H}}^{\ge \alpha}\) 是上述公式的直接结果。

假设存在一个齐次对偶子空间 \(P\)，使得 \(\theta_P\) 是霍奇级次算子，且 \(\sigma_P\) 的像在 \(\mathbb{H}_+(f, \mathbb{C})\) 中。令 \(Q\) 为另一个对偶子空间，使得 \(\theta_Q\) 是霍奇级次算子。令 \(\{v_i\} \subset \sigma_P(\Omega_f)\) 和 \(\{w_i\} \subset \sigma_Q(\Omega_f)\) 分别为 \(\theta_P\) 和 \(\theta_Q\) 特征基对应的基。由于 \(\theta_P\) 和 \(\theta_Q\) 的特征值（计重数）一致，我们可以假设 \(v_i, w_i \in \widehat{\mathbb{H}}_+^{\alpha_i}\)。我们得到

\(w_j = \sum_{i=1}^N v_i R_{ij}(z), \quad R_{ij} \in \mathbb{C}[[z]].\)

对两边作用 \((z\nabla_{\partial/\partial z} - \alpha_j)^r\)，其中 \(r \gg 0\) 使得左边为 0，我们得到若 \(R_{ij}(z) \neq 0\)，则 \(\alpha_j - \alpha_i\) 是非负整数且 \(R_{ij}(z) \in \mathbb{C}^{\ge \alpha_j - \alpha_i}\)。换句话说，\(w_j\) 是形如 \(v_i z^k\)（\(k \in \mathbb{Z}_{\ge 0}\)）的项的有限线性组合。由于我们假设 \(v_i \in \mathbb{H}_+(f, \mathbb{C})\)，则 \(v_i z^k \in \mathbb{H}_+(f, \mathbb{C})\) 也成立，故 \(w_i \in \mathbb{H}_+(f, \mathbb{C})\)。

存在一个使得 \(\theta_P\) 为霍奇级次算子的齐次子空间 \(P\) 是一个非常非平凡的事实。M. Saito（参见 [15]）证明了 \(f\) 的消失共调上斯滕布林克混合霍奇结构的分裂与 \(\sigma_P\) 为好截面的对偶子空间 \(P\) 集合之间存在一一对应关系。C. Hertling 在 [8] 中进一步研究了这一对应关系。他证明了斯滕布林克混合霍奇结构具有一个极化形式，即它是一个极化混合霍奇结构（PMHS），并引入了 PMHS 的 *对偶滤波* 概念（参见 [8] 中的定义 10.19）。若取与 PMHS 的对偶滤波对应的对偶子空间 \(P\)，则算子 \(\theta_P\) 自动可对角化，且交换关系 \([\theta_P, \rho] = -\rho\) 由 [8] 中的定理 11.9，d) 部分得出。

上述定理的论证使我们能够对所有使得 \(\theta_P\) 为霍奇级次算子的齐次对偶子空间 \(P\) 进行分类。分类可陈述如下：让我们引入以下双线性形式

\(S(a,b) := \langle a, e^{-x_1 \theta} e^{x_2 \theta} b \rangle, \quad a, b \in \Omega_f.\)

其中 \((, ) = K_f^{(0)}(, )\) 为残差配对，\(\theta \in \text{End}(\Omega_f)\) 为与斯滕布林克谱相关的级次算子，即，

\(\theta(\varphi) := -\alpha \varphi, \quad \text{for } \varphi \in \Omega_f^\alpha.\)

令 \(\text{Aut}(\Omega_f^{\bullet \bullet}, S, \rho)\) 为所有满足以下条件的 \(g \in \text{End}(\Omega_f)\) 组成的群：

- (i) \(g(v) \in v \oplus \Omega_f^{<\alpha}\) for all \(v \in \Omega_f^\alpha\).
- (ii) \(S(ga, gb) = S(a, b)\) for all \(a, b \in \Omega_f\).
- (iii) \([g, \rho] = 0\).

群 \(\text{Aut}(\Omega_f^{\bullet \bullet}, S, \rho)\) 的定义也可等价地使用与 \(\Omega_f[[z]]\) 相关的吉文塔尔交集空间形式来陈述。即，元素 \(g \in \text{End}(\Omega_f)\) 属于 \(\text{Aut}(\Omega_f^{\bullet \bullet}, S, \rho)\) 当且仅当

- (i) \(R_g(z) := z^\theta g z^{-\theta}\) has the form \(R_g(z) = 1 + R_{g,1}z + R_{g,2}z^2 + \cdots\).
- (ii) \(R_g(z)\) is a symplectic transformation: \(R_g(z)R_g(-z)^T = 1\).
- (iii) \([R_g(z), \rho] = 0\).

### 提议 3.7. 群 \(\text{Aut}(\Omega_f^{\bullet \bullet}, S, \rho)\) 在其级次算子 \(\theta_P\) 为霍奇级次算子的齐次对偶子空间 \(P\) 的空间上传递作用。该作用由以下公式给出：

\(g \cdot P := \bar{\sigma}_P \circ R_g(z) \circ \bar{\sigma}_P^{-1}(P) = \bar{\sigma}_P \circ R_g(z) (\Omega_f[z^{-1}]z^{-1}).\)

### 注释 3.8. 上述提议与 [8] 中的引理 10.21 证明了，使得级次算子为霍奇级次算子的对偶子空间集合与 \(f\) 的米尔纳纤维消失共调上赫特林-斯滕布林克 PMHS 的对偶滤波集合之间存在一一对应关系。

与霍奇级次算子对应的弗罗本尼乌斯结构可用于定义一组全体祖先势。由于群 \(\text{Aut}(\Omega_f^{\bullet \bullet}, S, \rho)\) 作用于对偶子空间，它也作用于全体祖先势的集合。让我们描述这一作用。首先，根据 M. Saito [15]，斯滕布林克谱中最小的谱数 \(\alpha_1\) 的重数为 1，即 \(\dim \Omega_f^{\alpha_1} = 1\)。假设 \(\omega \in \Omega_f^{\alpha_1} \setminus \{0\}\)，且 \(P \subset \mathbb{H}_+\) 是一个齐次对偶子空间，其级次算子 \(\theta_P\) 为霍奇级次算子。令 \(v = (v_1, \dots, v_n)\) 为一个行向量，其分量 \(v_i\) 构成 \(\sigma_P(\Omega_f) = \mathbb{H}_+ \cap zP\) 的一组基。李-赛托的弗罗本尼乌斯结构（参见提议 3.2）是解析的。因此，我们可以对所有 \(t \in B \setminus K\) 定义全体祖先势 \(\mathcal{A}_{\text{anc}, f}(\hbar, \mathbf{q})\)。注意，为了定义全体祖先势（参见公式 (1.1)），我们需要选取一组平坦向量场的基。我们做出这样的选择



使用基 \(\{v_1, \dots, v_N\}\) 和周期图 \(P_\omega\)，如提议 3.2 所述。根据 [14] 中的主要结果，总祖先势 \(\mathcal{A}_{\omega, \omega, t}(\hbar, \mathbf{q})\) 关于 \(t\) 在所有 \(t \in B\) 上解析延拓。我们定义

\(\mathcal{A}_{\omega, \omega'}(\hbar, \mathbf{q}) := \lim_{t \to 0} \mathcal{A}_{\omega, \omega', t}(\hbar, \mathbf{q}).\)

假设 \(\omega' \in \Omega_f^{n-1} - \{0\}\)，\(P' \subset \tilde{\mathbb{H}}(f, \mathbb{C})\) 是一个齐次对偶子空间，其级次算子是 Hodge 级次算子，且 \(\mathbf{v}' := \{v'_i\}_{i=1}^N \subset \tilde{\mathbb{H}}_+(f, \mathbb{C}) \cap P'\) 是一个基。相应的总祖先势之间的变换规则可由以下两种情况描述：

- (i) 如果 \(P' = P\)，且 \(\mathbf{v}' = \mathbf{v}\mathbf{B}\)，\(\omega' = \omega c\)，其中 \(\mathbf{B} \in \text{GL}_N(\mathbb{C})\) 且 \(c \in \mathbb{C}^*\)，则

\(\text{(3.1)} \quad \mathcal{A}_{\omega', \omega'}(\hbar, \mathbf{q}) = \mathcal{A}_{\omega, \omega}(\hbar c^{-2}, c^{-1}\mathbf{Bq}),\)

其中 \((c^{-1}\mathbf{Bq})_k = \sum_{j=1}^N c^{-1} B_{jk} q_j\)。

- (ii) 如果 \(\omega' = \omega\) 且 \(\mathbf{v}' = \mathbf{v}\mathbf{R}(z)\)，其中 \(R(z) = z^b g z^{-b}\) 对某些 \(g \in \text{Aut}(\Omega_f^{\bullet, \bullet}, S, \rho)\)，则

\(\text{(3.2)} \quad \mathcal{A}_{\omega', \omega'}(\hbar, \mathbf{q}) = (R(z)^T)^\wedge \mathcal{A}_{\omega, \omega}(\hbar; \mathbf{q}),\)

其中 \(R(z)^T\) 是 \(R(z)\) 关于残余配对的转置。

## 4. 费马 Calabi-Yau 轨道的镜像对称

本节的目的是提供一类非常有趣的例子，其中对偶子空间的形式主义允许我们构造轨道的镜像模型。证明相当技术性，因此我们将有兴趣的读者引向 [9] 以获取更多细节。

令 \(d_i (1 \le i \le n)\) 为满足 \(\frac{1}{d_1} + \cdots + \frac{1}{d_n} = 1\) 的一组正整数。令

\(G = \{ t \in (\mathbb{C}^*)^n \mid t_1^{d_1} = \cdots = t_n^{d_n} \}\)

和

\(Z = \{ z \in \mathbb{C}^n \setminus \{0\} \mid z_1^{d_1} + \cdots + z_n^{d_n} = 0 \}.\)

我们的主要兴趣在于轨道群形 \(Y = [Z/G]\) 的 Gromov-Witten 理论。\(Y\) 的轨道空间是 \(|Y| = \mathbb{P}^{n-1}\)，因此从经典角度看，\(Y\) 对应于射影空间 \(\mathbb{P}^{n-1}\) 上的轨道结构。

### 4.1. 轨道共环学环

惯性轨道 \(IY = \sqcup_c Y_c\)，其中不交并集遍及所有满足以下条件的有理数序列 \(c = (c_1, \dots, c_n)\)：

- (i) \(c_i = \frac{k_i}{d_i}\)，其中 \(k_i\) 是满足 \(0 \le k_i \le d_i\) 的整数。

- (ii) 至少有两个 \(i\) 使得 \(c_i = 0\)。

连通分量 \(Y_c = [Z_c/G]\)，其中

\(Z_c = \{ z \in Z \mid z_1 c_1 = \dots = z_n c_n = 0 \}.\)

轨道共环学环或 Chen-Ruan 共环学环定义为 \(H := H_{\text{CR}}^*(Y, \mathbb{C}) = \oplus_c H(|Y_c|, \mathbb{C})\)。注意，轨道空间 \(|Y_c|\) 是维数为 \(\dim(c) := (\text{ } c \text{ 中零项的数量}) - 2\) 的射影空间。因此，\(H\) 具有以下基

\(p^k \mathbf{1}_c, \quad 0 \le k \le \dim(c),\)

其中 \(p = c_1(\mathcal{O}(1))\) 是超平面类，\(\mathbf{1}_c\) 是 \(H([Y]_c, \mathbb{C})\) 中的单位元。向量空间 \(H\) 是一个分级向量空间。\(H([Y]_c, \mathbb{C})\) 中的分级定义为拓扑空间 \([Y]_c\) 上的标准共环学次数分级，由一个称为 \(Y_c\) 的 *年龄* 的有理数进行平移。上述基是齐次的，次数为

\( \text{deg}_{CR}(p^k_c) := k + c_1 + \cdots + c_n. \)

最后，请注意 \(H\) 的维数为 \(N = (d_1 - 1) \cdots (d_n - 1)\)。

### 4.2. I-函数

托里克轨道中完全交集的 I-函数是一种通过托里克轨道的组合论定义的超几何类型级数。让我们回顾当前情况下的精确定义。

假设 \(\beta = (\beta_1, \dots, \beta_n)\) 是一组非负整数序列。令

\( I^\beta(Q, z) = e^{p \log Q/z} \sum_{d=0}^\infty \prod_{i=0}^n l_d^i(Q) Q^d, \)

其中

\( l_d^i(z) = \frac{\Gamma(1+d+p/z)}{\Gamma(1+p/z)} \prod_{i=1}^n \frac{\Gamma(1-c_i+(p/d_i)z^{-1})}{\Gamma(1-c_i+k_i+(p/d_i)z^{-1})} \mathbf{1}_{c^d - |\kappa|}, \)

其中序列 \(\kappa = (k_1, \dots, k_n)\) 和 \(c = (c_1, \dots, c_n)\) 由以下定义

\( \frac{\beta_i - d}{d_i} =: -k_i + c_i, \quad 0 \le c_i < 1, \quad k_i \in \mathbb{Z}, \)

\( |\kappa| = k_1 + \cdots + k_n. \)

### 4.3. 镜像映射

让我们围绕 0 固定一个足够小的磁盘 \(\Delta\)，使得 I-函数

\( I^0(Q, z) = f_0(Q)\mathbf{1} + f_1(Q)z^{-1} + f_2(Q)z^{-2} + \cdots \)

的系数对所有 \(Q \in \Delta\) 都是解析的。上述级数是某个 Fuchs 微分方程的解，因此 \(\Delta\) 的存在由 Fuchs 微分方程的一般理论保证。令

\( \tau(Q) := \frac{f_1(Q)}{f_0(Q)} = \tau_0(Q)p + \tau_{tw}(Q) \in H^2_{CR}(Y, \mathbb{C}), \)

其中 \(\tau_0(Q) \in \log Q + \mathcal{O}(\Delta)\) 且 \(\tau_{tw}(Q) = \sum_{c:|c|=1} \tau_c(Q)\mathbf{1}_c\)，\(\tau_c \in \mathcal{O}(\Delta)\)。函数 \(\tau\) 定义了一个嵌入

\( \Delta \backslash \{0\} \to \mathbb{C}^* \times H^2_{CR}(Y, \mathbb{C})_{tw}, \quad Q \mapsto (e^{\tau_0(Q)}, \tau_{tw}(Q)), \)

其中 \(H^2_{CR}(Y, \mathbb{C})_{tw} = \bigoplus_{c:|c|=1} H^2_{CR}([Y]_c, \mathbb{C})\)。注意，复数圆 \(\mathbb{C}^* \cong H^1([Y], \mathbb{C})/2\pi i H^1([Y], \mathbb{Z})\)。

还回顾来自轨道 Y 的 Gromov-Witten 理论中的 S-矩阵

\( S(t, q, z) = 1 + \sum_{k=1}^\infty S_k(t, q)z^{-k}, \quad S_k \in End(H), \)

由以下定义

\( (S(t, q, z)\phi_i, \phi_j) := (\phi_i, \phi_j) + \sum_{d,l=0}^\infty \frac{q^d}{l!} \langle \phi_i \psi^k, \phi_j, t, \dots, t \rangle_{0,l+2,d}, \)

其中 \(\{\phi_i\}_{i=1}^N\) 是 \(H\) 的一个基，\(q\) 是一个形式变量，而关联子表示一个轨道 Gromov-Witten 不变量（更多细节见 [9]）。

令

\(f_Q(x) = x_1^{a_1} + \cdots + x_n^{a_n} - \frac{1}{Q} x_1 \cdots x_n\)

并让 \(\{a_1, \dots, a_r\}\) 为使该函数具有非孤立临界点的 \(Q\) 值集合。令 \(\Sigma = \mathbb{C}^n \setminus \{0, a_1, \dots, a_r\}\) 为穿孔 Riemann 球面。令 \(\mathbb{F} \to \Sigma\) 为 \(\Sigma\) 上的向量丛，其在 \(Q \in \Sigma\) 处的纤维为

\(\mathbb{F}_Q := \tilde{H}_+(f_Q, \mathbb{C}) := \Omega_{\mathbb{C}^n, [0]}^n / [zd + df_Q \wedge] \Omega_{\mathbb{C}^n, [0]}^{n-1}[z].\)

请注意，\(f_Q\) 是一个加权齐次多项式，因此算子 \(\rho = 0\)，即任何齐次对偶子空间的级次算子，自动是 Hodge 级次算子。镜像映射

\(\text{Mir}: \text{F}|\Delta' \to \Delta^* \times H[\mathbb{E}],\)

其中 \(\Delta^* := \Delta \setminus \{0\} \subset \mathbb{C}\)，由以下定义

\(\text{Mir}\left(x_1^{\beta_1} \dots x_n^{\beta_n} \frac{dx_1 \dots dx_n}{Q}\right) := S(\tau(Q), 1, -z) I^Q(Q, z).\)

利用 Gromov-Witten 理论中的除算子方程，我们还可以写成

\(S(\tau(Q), 1, -z) = S(\tau_\text{tw}(Q), q, -z) e^{-p \log q / z}, \quad q = e^{\tau_0(Q)}.\)

### 4.4. 镜像对称

\(Y\) 的祖先轨道 Gromov-Witten 理论定义了一个共环学场论（CohFT）

\(\Lambda_{g,n}: H^{\otimes n} \to H^*(\overline{\mathcal{M}}_{g,n}, \mathbb{C})\)

由以下公式给出

\(\Lambda_{g,n}(a_1, \dots, a_n) = \sum_{d=0}^\infty q^d \mathfrak{f}_z \left(\text{ev}^*(a_1 \otimes \cdots \otimes a_n) \cap [\overline{\mathcal{M}}_{g,n}(Y, d)]^\text{virt}\right)\)

其中 \(\overline{\mathcal{M}}_{g,n}(Y, d)\) 是到 \(Y\) 的轨道稳定映射的模空间，而 \([\cdot]^\text{virt}\) 表示虚基本循环，ev 和 ft 分别是评价映射和遗忘映射

\(\overline{\mathcal{M}}_{g,n}(Y, d) \xrightarrow{\text{ev}} IY^n.\)
\(\downarrow^{\text{ft}}\)
\(\overline{\mathcal{M}}_{g,n}\)

请回顾，评价映射 ev 通过在标记点上评价轨道映射来定义，而遗忘映射 ft 通过遗忘到目标 Y 的映射、定义域曲线上的轨道结构，并收缩不稳定分量来定义。

Y 的总祖先势定义为以下交点数的生成函数

\(\mathcal{A}_{t,d}^Y(\hbar, t) = \exp\left( \sum_{g,n=0}^\infty \frac{\hbar^{g-1}}{n!} \int_{\overline{\mathcal{M}}_{g,n}} \Lambda_{g,n}^t(t(\psi_1), \dots, t(\psi_n)) \right),\)


其中 \( t(\psi) = \sum_{k=0}^\infty \sum_{i=1}^N t_{k,i} v^k \phi_i, \{t_{k,i}\} (1 \le i \le N, k \ge 0) \) 为形式变量，且

\(\Lambda^l_{g,n}(a_1, \dots, a_n) := \sum_{l=0}^\infty \frac{1}{l!} \Lambda_{g,n+l}(a_1, \dots, a_n, t, \dots, t)\)

是关于参数 \( t \in H \) 的选择而依赖的 CohFT 的变形。总祖先势通过所谓的 dilaton shift 被识别为 Fock 空间的一个元素

\( t_{k,i} = q_{k,i} + \delta_{k,1}c_1, \)

其中 \( 1 = \sum_{i=0}^N c_i \phi_i \).

让我们固定 \( H \) 的一个基 \(\{\phi_i\}_{j=1}^N\) 并定义

(4.1) \( v_i := \mathbf{i} \text{Mir}^{-1}(\phi_i), \quad \omega := \mathbf{i} \text{Mir}^{-1}(1) \in \Gamma(\Sigma, \mathbb{F}). \)

令

\( P = \bigoplus_{1 \le i \le N} \bigoplus_{k=0}^\infty \mathbb{C}v_i z^{-k-1} \subset \widehat{\mathbb{H}}(f_Q, \mathbb{C}). \)

那么我们有以下镜像对称定理。

### THEOREM 4.1 ([9]). 子空间 \( P \) 是一个齐次对偶子空间，其中 \( \partial_P \) 是 Hodge 分级算子，且

\(\mathcal{A}_{\omega,v}(h, \mathbf{q}) = \mathcal{A}^Y_{\tau_{w,q}}(h, \mathbf{q}),\)

其中 \( q = e^{\tau_0(Q)} \).

## 5. 四次体示例

本节的主要目的是通过一个例子表明，我们在镜像定理 4.1 中使用的基 \( v = (v_1, \dots, v_N) \) 可以用超几何函数显式计算。此外，这使我们能够对所有 \( Q \in \Sigma \) 解析延拓总祖先势，并得到相应单变换的显式公式。

### 5.1. 通过 Birkhoff 分解构造好基

DEFINITION 5.1. \(\widehat{\mathbb{H}}(f, \mathbb{C})\) 中的一组向量被称为 *好基*，如果它们构成某个齐次对偶子空间 \( P \) 的 \(\sigma_P(Q_J) \cap \widehat{\mathbb{H}}(f, \mathbb{C})\) 的基，且满足 \(\sigma_P(\tau_J^{\ge a}) \subset \widehat{\mathbb{H}}^{\ge a}\)（即截面 \(\sigma_P\) 与 Kashiwara–Malgrange 过滤兼容）。

设 \(\phi = (\phi_1, \dots, \phi_N)\) 和 \(\varphi = (x^{\beta n} dx/Q, \dots, x^{\beta n} dx/Q)\) 为行向量，其分量分别构成 \( H \) 作为 \(\mathbb{C}\)-向量空间的基以及 \(\widehat{\mathbb{H}}_+(f_Q, \mathbb{C})\) 作为 \(\mathbb{C}[[z]]\)-模的基。这里，\(\beta_i = (\beta_{i,1}, \dots, \beta_{i,n})\) 是多指数，我们使用了简写

\( x^{\beta_1} := x_1^{\beta_{1,1}} \cdots x_n^{\beta_{1,n}}, \quad d\mathbf{z} := dx_1 \wedge \cdots \wedge dx_n. \)

按定义，镜像映射形式为

\(\text{Mir}(\varphi) = \phi S(\tau, 1, -z) I(Q, z),\)

其中，稍微滥用记号，我们用 \( S(\tau, 1, -z) \) 表示算子级数 \( S(\tau, 1, -z) \) 在基 \(\phi\) 中的矩阵表示，而 \( I(Q, z) \) 是一个 \( N \times N \) 矩阵，其 \( (i, j) \) 项是在 \( I^j(Q, z) \) 中 \(\phi_i\) 前面的系数。

设 \( v = (v_1, \dots, v_N) \) 为由镜像映射给出分量的行向量（参见公式 (4.1)）。这些向量为扭曲 de Rham 共 cohomology 群 $\hat{\mathbb{H}}_1(f_Q, \mathbb{C})$ 提供了一个 *好基*。按定义，$v = \varphi A(Q, z)$，其中 $A(Q, z)$ 是一个 $N \times N$ 矩阵，其项在 $\mathbb{C}[[z]]$ 中，且

$I\varphi = \text{Mir}(\varphi) A(Q, z) = \varphi S(\tau, 1, -z) I(Q, z) A(Q, z)$.

因此，我们得到

(5.1) $I(Q, z)^{-1} = -i A(Q, z) S(\tau, 1, -z)$.

注意，$I(Q, z)$ 是一个用 $I$-函数显式给出的矩阵，即其项是一些显式给出的超几何级数。上述公式 (5.1) 允许我们通过计算矩阵 $I(Q, z)^{-1}$ 的 Birkhoff 分解来找到矩阵 $A$ 和 $Q$。此外，利用次数原因，可以证明 $A(Q, z)$ 是 $z$ 的多项式。因此，Birkhoff 分解不仅可以扰动地进行，事实上，我们可以用广义超几何函数得到显式闭式公式。

### 5.2. 四次体的好基

在本节中，我们希望给出当 $d_1 = d_2 = d_3 = d_4 = 1/4$ 时的好基 $v$。这是我们的 orbifold $Y$ 是四次体 K3 曲面关于有限群的商的情况。计算非常冗长，因此这里我们只给出最终答案。细节将在其他地方发表。

让我们固定一组单幂全纯型 $x^{\beta_i} dx/Q$ ($1 \le i \le N = 81$)。我们将指数 $\beta_i$ 分成属于以下四种类型之一的块：

- (o) $\{(0, 0, 0, 0), (1, 1, 1, 1), (2, 2, 2, 2)\}$.
- (n) $\{(n, 0, 0, 0), (n+1, 1, 1, 1)\}$ 的所有排列，其中 $1 \le n \le 3$.
- (m,n) $\{(n, n, 0, 0), (0, 0, 4-n, 4-n)\}$ 的所有排列，其中 $1 \le n \le 2$.
- (m,n) $\{(m, m, 0, 0)\}$ 的所有排列，其中 $1 \le m \neq n \le 3$.

令 $D = Q\partial_Q Q - Q^2\partial_Q + Q$，$h_k^{(a)} = 1 + \frac{1}{2^k} + \dots + \frac{1}{k^k}$ ($a = 1, 2$)。$I^{\beta_i}(Q, z)$ 的公式如下：

类型 (0)。我们有：

$I^{(0,0,0)}(Q, z) = f_{0;1}(Q) + f_{0;2}(Q)z^{-1} + f_{0;3}(Q)z^{-2}/2,$
$I^{(1,1,1,1)}(Q, z) = zDI(Q, z),$
$I^{(2,2,2,2)}(Q, z) = (zD)^2 I(Q, z),$

其中

$f_{0;1}(Q) = 1 + \sum_{k=1}^{\infty} \frac{(4k)!}{(k!)^4} Q^{4k},$
$f_{0;2}(Q) = \log Q + \sum_{k=1}^{\infty} \frac{(4k)!}{(k!)^4} Q^{4k} (\log Q + h_{4k}^{(1)} - h_k^{(1)}),$
$f_{0;3}(Q) = (\log Q)^2 + \sum_{k=1}^{\infty} \frac{(4k)!}{(k!)^4} Q^{4k} \left( (\log Q + h_{4k}^{(1)} - h_k^{(1)})^2 - h_{4k}^{(2)} + \frac{1}{4} h_k^{(2)} \right).$

函数 $f_{0;1}, f_{0;2},$ 和 $f_{0;3}$ 是 3 阶 Picard-Fuchs 方程

$(Q\partial_Q)^3 f = 4^4 Q^4 (Q\partial_Q + 1)(Q\partial_Q + 2)(Q\partial_Q + 3)f,$

的解，满足二次关系 $f_{0;2}^2 = f_{0;1} f_{0;3}$。方程 $\text{Im}(4^4 Q^4) = 0$ 定义了 4 条直线，将 $\Sigma = \mathbb{C} \setminus \{0, \pm \frac{1}{4}, \pm \frac{i}{4}\}$ 分成 8 个扇区。可以验证，

上述广义超几何方程是 Gauss 超几何方程的对称平方，且函数 \(\tau_0(Q) := f_{0;2}(Q)/f_{0;1}(Q)\) 与相应的 Schwarz 三角映射重合。此外，\(\tau_0(Q)\) 是 \(\Sigma\) 上的多值解析函数，其对上述每个 8 个扇区的限制由一组全纯分支组成。各种全纯分支将 \(\Sigma$ 的 8 个扇区映射为双曲三角形，这些三角形给出了半平面的三角剖分

(5.2) \(\mathbb{H}_0 := \{\tau_0 \in \mathbb{C} \mid \text{Re}(\tau_0) < 0\}.\)

关于 Schwarz 三角映射的背景，我们参考 [21]。

与类型 (0) 块对应的好基部分形式为

\(v_{0,0,0,0} = dx/(Qf_{0;1}),\)
\(v_{1,1,1,1} = \left(x_1 \cdots x_4 - z\phi(Q)\right) \left(1 - 4^4 Q^4\right)^{1/2} dx/Q^3,\)
\(v_{2,2,2,2} = \left((x_1 \cdots x_4)^2 - z \left(\frac{2Q}{1 - 4^4 Q^4} + \phi(Q)\right) x_1 \cdots x_4 + \frac{z^2}{2} \left(\frac{Q^2}{1 - 4^4 Q^4} + \phi(Q)^2\right)\right) \times \left(1 - 4^4 Q^4\right) f_{0;1} dx/Q^3,\)

其中 \(\phi(Q) = Df_{0;1}/f_{0;1}\)。

类型 (n)：\(1 \le n \le 3$。我们有

\(I^{(n,0,0,0)}(Q,z) = f_{n;1}(Q) \mathbf{1}_{(n,0,0,0)} + f_{n;2}(Q) z^{-1} \mathbf{1}_{(n,0,0)}\)
\(I^{(n+1,1,1,1)}(Q,z) = z Q \partial_Q Q I^{(n,0,0,0)}(Q,z),$

其中

\(f_{n;1} = 1 + \sum_{k=1}^\infty \frac{(4k)!}{(k!)^4 \prod_{i=1}^3 (i-n/4)} Q^{4k}\)
\(f_{n;2} = \log Q + \sum_{k=1}^\infty \frac{(4k)!}{(k!)^4 \prod_{i=1}^3 (i-n/4)} Q^{4k} \left( \log Q + h_{4k}^{(1)} - \frac{3}{4} h_k^{(1)} - \left( \frac{1}{4-n} + \cdots + \frac{1}{4k-n} \right) \right).$

作替换 \(x = 4^4 Q^4$ 后，上述两个函数成为超几何方程

\(x(1-x)\partial_x^2 f + (c - (a+b+1)x)\partial_x f - abf = 0,\)

的解，参数为 \(a = 1-i/4, b = 1+j/4, \text{且 } c = 1, \text{其中 } \{i,j\} = \{1,2,3\} - \{n\}.$ 与前一种情况类似，Schwarz 映射 \(\tau_n(Q) := f_{n;2}(Q)/f_{n;1}(Q)$ 的全纯分支将 \(\Sigma$ 的 8 个扇区映射为双曲三角形，这些三角形给出了半平面的三角剖分

(5.3) \(\mathbb{H}_n := \{\tau_n \in \mathbb{C} \mid \text{Re}(\tau_n) < -a_n\},\)

其中 \(a_n = \frac{3}{4} \ln 2$ 对于 \(n=1,3$ 且 \(a_2 = \frac{1}{2} \ln 2$。

对于好基，我们得到

\(v_{n,0,0,0} = dx/(Qf_{n;1})\)
\(v_{n+1,1,1,1} = (x_1^{n+1} x_2 x_3 x_4 - z\phi_n(Q)x_1^n) \frac{f_{n;1} dx}{Q \det(I_n)},\)

其中 \(\phi_n(Q) = Df_{n;1}/f_{n;1}$ 且 \(\det(I_n) = f_{n;1}(Df_{n;2}) - f_{n;2}(Df_{n;1})\)。




类型 $(n, n)$: $1 \le n \le 2$. 我们有

$f^{(n,n,0,0)} = f_{n,n,1}(Q) \mathbf{1}_{\frac{1}{4}, \frac{n}{4}, 0} + z^{n-2} f_{n,n,2}(Q) \mathbf{1}_{0, 1 - \frac{n}{4}, 1 - \frac{n}{4}}$  
$f^{(0,0,4-n,4-n)} = f_{1,4-n,4-n;1}(Q) \mathbf{1}_{0, \frac{1}{2} - \frac{1}{4}, \frac{1}{2}} + z^{2-n} f_{4-n,4-n,2}(Q) \mathbf{1}_{\frac{1}{4}, \frac{n}{4}, 0, 0}$

其中

$f_{n,n,1}(Q) = 1 + \sum_{k=1}^{\infty} \frac{(4k)!}{(k!)^2 \prod_{i=1}^k (i - n/4)^2} Q^{4k}$  
$f_{n,n,2}(Q) = \sum_{k=0}^{\infty} \frac{(4k+n)!}{(k!)^2 \prod_{i=0}^k (i + n/4)^2} Q^{4k+n}$

如果 $n = 2$，则超几何函数可以用根式表示

$f_{2,2,1}(Q) = \frac{1}{\sqrt{2}} \left( \frac{1}{1 - 4^4 Q^4} + \frac{1}{(1 - 4^4 Q^4)^{1/2}} \right)^{1/2}$  
$f_{2,2,2}(Q) = \frac{1}{\sqrt{2}} \left( \frac{1}{1 - 4^4 Q^4} - \frac{1}{(1 - 4^4 Q^4)^{1/2}} \right)^{1/2}$

不需要伯克霍夫分解，对于好基我们得到

$v_{2,2,0,0} = \left( x_1^2 x_2^2 \frac{f_{2,2,2}(Q)}{f_{2,2,1}(Q)} x_3^2 x_4^2 \right) \frac{Q_{2,2,1}(Q) dx}{Q \det(I_{2,2})}$

其中 $\det(I_{2,2}) = (f_{2,2,1})^2 - (f_{2,2,2})^2$. 假设 $n = 1$. 那么我们得到 $f_{1,1,1,i}$ 是参数为 $a = 1/2, b = 1/4, c = 3/4$ 的超几何方程的解. 更精确地说,

$f_{1,1,1}(Q) = F(1/2, 1/4; 3/4; x),$  
$f_{1,1,2}(Q) = 4x^{1/4} F(3/4, 1/2; 5/4; x),$

其中 $x = 4^4 Q^4$.

Schwartz 映射 $\tau_{1,1}(Q) := f_{1,1,2}(Q)/f_{1,1,1}(Q)$ 的各种全纯分支将把 $\Sigma$ 的 8 个扇区映射为双曲三角形，这些三角形对圆盘进行了三角剖分

\(\mathbb{H}_{1,1} = \{ \tau_{1,1} \in \mathbb{C} \mid |\tau_{1,1}| < a_{1,1} \},\)

其中 $a_{1,1} = \left( \frac{\Gamma(1/4)}{\Gamma(3/4)} \right)^2$.

对于好基，我们得到

$v_{1,1,0,0} = x_1 x_2 dx / (Q f_{1,1,1})$  
$v_{0,0,3,3} = \left( x_3^2 x_4^2 - z \frac{f_{3,3,2}(Q)}{f_{1,1,1}(Q)} x_1 x_2 \right) \frac{f_{1,1,1} dx}{Q \det(I_{1,1})}$

其中 $\det(I_{1,1}) = f_{1,1,1} f_{3,3,1} - f_{1,1,2} f_{3,3,2}$.

类型 $(m, n): 1 \le m \neq n \le 3$. 这是最简单的类型. 我们有

$f^{(m,n,0,0)}(Q, z) = (1 - 4^4 Q^4)^{1/2 - (m+n)/4} \mathbf{1}_{\frac{1}{2} - \frac{n}{4}, 0, 0}.$

好基的相应部分是

$v_{m,n,0,0} = x_1^m x_2^n (1 - 4^4 Q^4)^{-1/2 + (m+n)/4} dx / Q.$

### 5.3. 解析延拓.

最后，我们希望讨论沿闭合路径 \(\gamma \in \pi_1(\Sigma)\) 进行解析延拓时的总特征向量势 \(\mathcal{A}_{a,v}(h, \mathbf{y})\) 的解析延拓。我们将假设 \(\gamma\) 使得类型 (2,2) 或 \((m,n)\) 的好基部分不变。从几何上讲，这对应于将视为 \(Q \in \Sigma\) 上的函数的总自守势拉回到 \(\Sigma\) 的某个有限覆盖 \(\Sigma'\)，并且我们关注在 \(\Sigma'\) 上沿闭合路径进行的解析延拓。

对于每个固定的类型 (a) \(\alpha \in \{(0,0), (1,2), (3), (1,1)\}\)，我们已经构造了一个半平面或圆盘 \(\mathbb{H}_a\)，并通过适当的 Schwarz 三角映射 \(Q \mapsto \tau_\alpha(Q)\) 配备了三角剖分。令 \(V_a \subset \mathbb{H}_a\) 表示相应三角剖分中的顶点子集。注意，剩余的顶点位于 \(\mathbb{H}_a\) 的边界上。那么我们有下面的图

![](img/7f7c40051ee673381f85912431adc094_161_0.png)

其中 \(\tilde{\Sigma}\) 是 \(\Sigma\) 的普遍覆盖，底部箭头是映射 \(Q \to 4^1 Q^1\)，并且 \(p_\alpha\) 唯一定义，使得图表交换。$\tau_\alpha(Q)$ 的解析延拓定义了一个单态表示

\[
\chi_\alpha : \pi_1(\Sigma) \to \text{Aut}(\mathbb{H}_a), \quad \chi_\alpha(\gamma, \tau_\alpha) = \frac{a\tau_\alpha + b}{c\tau_\alpha + d},
\]

并且我们有 \(\mathbb{H}_a \backslash V_a \cong \tilde{\Sigma} / \text{Ker}(\chi_\alpha)\). 换句话说，$p_\alpha$ 是单态表示 $\chi_\alpha$ 的单态覆盖空间。因此，在 $\mathbb{H}_a \backslash V_a$ 上的多值解析函数 $f_{\alpha,1}$ 和 $f_{\alpha,2}$ 的拉回是解析函数。让我们引入非紧致黎曼曲面

\[
\mathcal{M} = \left\{ \tau \in \prod_\alpha \begin{pmatrix} \mathbb{H}_a \backslash V_a \end{pmatrix} \middle| p_0(\tau_0) = p_\alpha(\tau_\alpha) \forall \alpha \right\}.
\]

注意，$\mathcal{M}$ 是非奇异的，因为 $p_\alpha$ 是覆盖映射。特别是，诱导映射 $p : \mathcal{M} \to \Sigma$ 也是一个覆盖，并且我们可以将 $\mathcal{M}$ 视为表示 $\chi : \pi_1(\Sigma) \to \prod_\alpha \text{Aut}(\mathbb{H}_a)$ 的单态覆盖空间，该表示由以下定义

\[
\chi(\gamma, \tau_\alpha) := \chi_\alpha(\gamma, \tau_\alpha).
\]

我们有下面的交换图

![](img/7f7c40051ee673381f85912431adc094_161_1.png)

假设 $\gamma \in \pi_1(\Sigma)$，并且 $\chi_\alpha(\gamma, \tau_\alpha) = \frac{a\tau_\alpha + b}{c\tau_\alpha + d}$ 是 $\tau_\alpha$ 沿 $\gamma$ 的相应单态变换。令 $j_\alpha(\gamma, \tau_\alpha) = c\tau_\alpha + d$ 为标准自守因子。那么解析延拓将好基 $v$ 和体积形式 $\omega$ 分别变换为 $v R(\gamma, \tau, z) B(\tau)$ 和 $j_0(\gamma, \tau_0)^{-1}$，其中 $R$ 是类型 $1 + O(z)$ 的辛变换，$B(\tau)$ 是一个对角矩阵，其对角元素形式为 $j_\alpha(\gamma, \tau_\alpha)^m$，其中 $m \in \{0, \pm 1\}$. 回顾公式 (3.1) 和 (3.2)，我们得到总祖先势 $\mathcal{A}_{\omega, \epsilon}(\hbar, \mathbf{q})$ 变换为

$((R(\gamma, \tau, -\gamma)^{-1}\mathcal{A}_\omega)_\alpha(j_\alpha(\gamma, \tau_\alpha)^2, j_\alpha(\gamma, \tau_\alpha)^0)\mathbf{Qq})$.

暂时假设 $R=1$. 那么上述变换规则可以解释如下：总祖先势是所有可能形式的项的无穷和的指数

$\hbar^{g-1}(\phi_{i_1}\psi^{k_1}, \dots, \phi_{i_n}\psi^{k_n})_{g,1}(Q)\mathbf{q}_{k_1,i_1}\cdots\mathbf{q}_{k_n,i_n}$.

关联子是 Q 上的多值解析函数，通过 $p : \mathcal{M} \to \Sigma$ 的拉回成为 $\mathcal{M}$ 上的解析函数。假设 $Q=p(\tau)$，其中 $\tau \in \mathcal{M}$ 任意。如果我们沿 $\gamma$ 进行解析延拓，那么按定义，我们将得到关联子在 $\gamma \cdot \tau := \chi(\gamma, \tau)$ 处的值。我们的变换公式意味着

$\langle \phi_{i_1}\psi^{k_1}, \dots, \phi_{i_n}\psi^{k_n} \rangle_{g,1}(\gamma \tau) = \prod_\alpha j_\alpha^{m_\alpha} \langle \phi_{i_1}\psi^{k_1}, \dots, \phi_{i_n}\psi^{k_n} \rangle_{g,1}(\tau)$,

其中 $m_\alpha$ 是某些整数。我们得到格罗莫夫-惠特不变量在 $\mathcal{M}$ 上作为自守形式变换。

一般来说，$R \neq 1$，为了安排上述变换规则，我们必须修改总祖先势的定义。结果表明，如果我们选择 $\bar{\mathbb{F}}_+ \langle J_Q, \mathbb{C} \rangle$ 的复共轭作为对偶子空间（参见 [9]，提议 4.12），我们得到一个具有以下性质的总祖先势 $\tilde{\mathcal{A}}_{\omega, \epsilon}(\hbar, \mathbf{q})_{\tau, \overline{\tau}}$：

- 1) $\lim_{\tau \to 0} \tilde{\mathcal{A}}_{\omega, \epsilon}(\hbar, \mathbf{q})_{\tau, \overline{\tau}} = \mathcal{A}_{\omega, \epsilon}(\hbar, \mathbf{q})$.
- 2) $\tilde{\mathcal{A}}_{\omega, \epsilon}(\hbar, \mathbf{q})_{\tau, \overline{\tau}}$ 在 $\mathcal{M}$ 上作为自守形式变换.
- 3) $\tilde{\mathcal{A}}_{\omega, \epsilon}(\hbar, \mathbf{q})_{\tau, \overline{\tau}}$ 满足全纯失常方程（参见 [9]，提议 5.1）.

## 致谢

我想感谢研讨会“2018年枚举几何中的壁跨越”（美国犹他州斯诺伯德）和“2018年几何最新进展”（俄罗斯新西伯利亚）的组织者，这些讲座的大部分材料就是在那里发表的。我也想感谢评委指出许多笔误并提出有用的建议。

## 参考文献

- [1] Enrico Arbarello, Maurizio Cornalba, and Phillip A. Griffiths, *代数曲线几何. 第二卷*, 数学基础丛书 [数学基础原理], vol. 268, Springer, 海德堡, 2011. 约瑟夫·丹尼尔·哈里斯撰写的贡献. MR2807457
- [2] Alejandro Adem, Johann Leida, and Yongbin Ruan, *轨道形和弦拓扑*, 剑桥数学丛书, vol. 171, 剑桥大学出版社, 剑桥, 2007. MR2359414
- [3] V. I. Arnold, S. M. Gusein-Zade, and A. N. Varchenko, *可微映射的奇点. 第二卷*, 积分的单态和渐近; 由 Hugh Porteous 从俄语翻译; 翻译由作者和 James Montaldi 修订, MR966191
- [4] Tom Coates, Alessio Corti, Hiroshi Iritani, and Hsian-Hua Tseng, *托里克栈镜像定理的一些应用*, Adv. Theor. Math. Phys. **23** (2019), no. 3, 767-802, DOI 10.4310/ATMP.2019.v23.n3.a4. MR4049075




- [5] Boris Dubrovin, Geometry of 2D topological field theories, Integrable systems and quantum groups (Montecatini Terme, 1993), Lecture Notes in Math., vol. 1620, Springer, Berlin, 1996, pp. 120–348. DOI 10.1007/BFb0094793. MR1397274
- [6] Alexander B. Givental, Semistable Frobenius structures at higher genus, Internat. Math. Res. Notices 23 (2001), 1265–1286, DOI 10.1155/S1073792801000605. MR1866444
- [7] Alexander B. Givental, Gromov-Witten invariants and quantization of quadratic Hamiltonians (English, with English and Russian summaries), Mosc. Math. J. 1 (2001), no. 4, 551–568, 645, DOI 10.17323/1609-4514.2001-1-4-551-568. Dedicated to the memory of I. G. Petrovskii on the occasion of his 100th anniversary. MR1901075
- [8] Claus Hertling, Frobenius manifolds and moduli spaces for singularities, Cambridge Tracts in Mathematics, vol. 151, Cambridge University Press, Cambridge, 2002. MR1924259
- [9] H. Iritani, T. Milanov, Y. Ruan, Y. Shen, Gromov-Witten theory of quartic double solids, arXiv:1606.06506
- [10] Maxim Kontsevich, Intersection theory on the moduli space of curves and the matrix Airy function, Comm. Math. Phys. 147 (1992), no. 1, 1–23. MR1171758
- [11] C. Li, Si Li, and K. Saito, Primitive forms via polyvector fields, Preprint arXiv:1311.1659
- [12] B. Malgrange, Déformations de systèmes différentiels et microdifférentiels (French), Mathematics and physics (Paris, 1979/1982), Progr. Math., vol. 37, Birkhäuser Boston, Boston, MA, 1983, pp. 353–379. MR728429
- [13] Bernard Malgrange, Deformations of differential systems. II, J. Ramanujan Math. Soc. 1 (1986), no. 1-2, 3–15. MR854550
- [14] Todor Milanov, The geometry of the total ancestor potential in singularity theory, Adv. Math. 255 (2014), 217–241, DOI 10.1016/j.aim.2014.01.009. MR3167482
- [15] Morihiko Saito, On the structure of Brieskorn lattice (English, with French summary), Ann. Inst. Fourier (Grenoble) 39 (1989), no. 1, 27–72. MR1011977
- [16] Kyoji Saito and Atsushi Takahashi, From primitive forms to Frobenius manifolds, From Hodge theory to integrability and TQFT tt*-geometry, Proc. Sympos. Pure Math., vol. 78, Amer. Math. Soc., Providence, RI, 2008, pp. 31–48. DOI 10.1090/pspum/078/2483747. MR2483747
- [17] Kyoji Saito, The structure of 2D semi-simple field theories, Invent. Math. 188 (2012), no. 3, 525–588, DOI 10.1007/s00222-011-0352-5. MR2917177
- [18] K. Saito, On periods of primitive integrals, I, Preprint RIMS (1982).
- [19] Kyoji Saito, The higher residue pairings $K^{(k)}$ for a family of hypersurface singular points, Singularities, Part 2 (Arcata, Calif., 1981), Proc. Sympos. Pure Math., vol. 40, Amer. Math. Soc., Providence, RI, 1983, pp. 441–463. MR713270
- [20] Edward Witten, Two-dimensional gravity and intersection theory on moduli space, Surveys in differential geometry (Cambridge, MA, 1990), Lehigh Univ., Bethlehem, PA, 1991, pp. 243–310. MR1144529
- [21] Masaaki Yoshida, Hypergeometric functions, my love, Aspects of Mathematics, E32, Friedr. Vieweg & Sohn, Braunschweig, 1997. Modular interpretations of configuration spaces. MR1453580

Kavli IPMU (WPI), UTIAS, 东京大学, 柏叶, 千叶 277-8583, 日本

# 利用Berglund–Hübsch–Krawitz镜像对称进行点计数

Ursula Whitcher

## Abstract

我们对近期工作进行了说明性讨论，这些工作利用Berglund–Hübsch–Krawitz镜像对称来描述有限域上代数簇点计数的结构。

## 1. Arithmetic mirror symmetry

可以利用镜像对称中的直觉和构造来证明关于簇算术的定理吗？在本说明性论文中，我们描述了基于Candelas、de la Ossa和Rodriguez Villegas在千禧之交左右所作观察的工作。我们专注于一种称为Berglund–Hübsch–Krawitz镜像对称的特定镜像对称构造。我们的主要目标是让镜像对称研究社区的成员了解该主题与数论之间的相互作用。我们的方法通常是低技术的，并专注于具体示例。我们希望更多注重算术的读者能够欣赏这些构造的具体性质，其中一些涉及任意高维的簇，并受到启发去寻求统一原理。

让我们先考虑一个经典例子，即由以下方程给出的Legendre椭圆曲线族：

```
$X_\psi : y^2 = x(x-1)(x-\psi)$.
```

如果我们将\(X_\psi\)视为定义在复数上的曲族，我们看到族中每个光滑成员都承认一个独一无二（直到缩意义下）的全纯形式。通过在族上选择一个连接，我们可以固定缩放的选择，从而以一致的方式确定全纯形式\(\omega_\psi\)。全纯形式\(\omega_\psi\)满足一个依赖于参数\(\psi\)的微分方程，即*Picard–Fuchs微分方程*，它表征了当我们穿过族时椭圆曲线复结构的变化。

或者，我们可以将\(X_\psi\)视为定义在有限域\(\mathbb{F}_p\)上的椭圆曲线族。在这种情况下，我们可以考虑一个不同的不变量，即*Frobenius迹* \(a_p\)，它控制\(X_\psi\)上的点数：

```
a_p = 1 + p - \# X_\psi(\mathbb{F}_p).
```

1958年，Igusa表明Legendre族的复数方面和有限域方面密切相关。全纯形式\(\omega_\psi\)的Picard-Fuchs方程是 *超几何* 的，其解为

```
\( {}_2F_1 \left( \frac{1}{2} \frac{1}{2} 1 \middle| \psi \right) = \sum_{n=1}^\infty \frac{(\frac{1}{2})_n^2}{(n!)^2} \psi^n. \)
```

同时，*Frobenius迹* 满足一个截断超几何公式，具有相同的系数：

```
\( a_p \equiv (-1)^{\frac{p-1}{2}} \sum_{n=1}^{(p-1)/2} \frac{(\frac{1}{2})_n^2}{(n!)^2} \psi^n \pmod p. \)
```

这里广义超几何方程由以下给出：

```
(1.1) \( F(\alpha; \beta | z) = \sum_{k=0}^\infty \frac{(\alpha_1)_k \cdots (\alpha_m)_k}{(\beta_1)_k \cdots (\beta_n)_k} z^k \in \mathbb{Q}[[z]], \)
```

其中\((x)_k\)是升幂阶乘

```
\( (x)_k = x(x+1) \cdots (x+k-1) = \frac{\Gamma(x+k)}{\Gamma(x)}. \)
```

Igusa的结果在数论中启发了大量工作，强调了共体学、点计数和超几何结构之间的关系。我们将关注Igusa的观察与镜像对称之间的关系。

作为复流形，椭圆曲具有一个非消失的全纯形式，该形式独一无二（直到缩意义下）。具有此性质的单连通流形被称为 *Calabi-Yau流形*。由于其几何结构，它们在弦理论的表述中起关键作用。人们可以问，Igusa观察到的椭圆曲的算术性质是否扩展到更高维度的Calabi-Yau流形。

让我们考虑在\(\mathbb{P}^n\)中由以下给出的Calabi-Yau \(n-1\)重的对角铅笔：

```
\( X_\psi: x_0^{n+1} + \cdots + x_n^{n+1} - (n+1)\psi x_0 \cdots x_n = 0. \)
```

Dwork在[**Dwo69**]中研究了\(n=3\)情况下的这个铅笔；他描述了Picard-Fuchs方程与族的算术性质之间的关系，他利用该关系来阐明其\(p\)-adic共体学理论的结构。因此，在数论文献中，\(\mathbb{P}^n\)中的对角铅笔通常称为Dwork铅笔，而在物理文献中，它通常被称为Fermat铅笔。出于普世精神，并遵循时间顺序，我们将称其为Fermat-Dwork铅笔。

当\(n=4\)时，\(X_\psi\)上的全纯形式的Picard-Fuchs方程具有超几何解\( {}_4F_3 \left( \frac{1}{5} \frac{2}{5} \frac{3}{5} \frac{4}{5} \middle| \frac{1}{2} \frac{1}{2} \frac{1}{2} \middle| \psi^5 \right) \)。这个Picard-Fuchs方程的超几何结构用于五重镜像定理的证明（有关说明性处理，请参见[**CK99**, Chapter 11]）。Candelas-de la Ossa-Rodriguez Villegas在[**CDRV00**]中表明，在素数阶域上，\(\# X_\psi(\mathbb{F}_p) \pmod p\)由超几何级数的截断给出。




此外，Candelas-de la Ossa-Rodriguez Villegas 在 \(X_\psi\) 的算术结构与 Greene-Plesser 镜像 \(Y_\psi\) 的结构之间建立了直接联系。回顾一下，我们可以将有限域上代数簇的点数信息组织在一个生成函数中。

### 定义 1.1. 设 \(X/\mathbb{F}_q\) 为 \(q = p^s\) 元素的有限域上的代数簇。\(X\) 的 zeta 函数为

\[
Z(X/\mathbb{F}_q, T) := \exp \left( \sum_{s=1}^\infty \# X(\mathbb{F}_{q^s}) \frac{T^s}{s} \right) \in \mathbb{Q}[[T]].
\]

对于 \(\mathbb{P}^n\) 中的光滑投影超曲面 \(X\)，我们有

\[
\text{(1.2)} \quad Z(X, T) = \frac{P_X(T)(-1)^n}{(1-T)(1-qT)\cdots(1-q^{n-1}T)},
\]

其中 \(P_X(T) \in \mathbb{Q}[T]\)。\(P_X\) 的次数由 \(X\) 的 Betti 数决定。如果 \(X\) 是 \(\mathbb{P}^n\) 中的卡拉比-雅乌超曲面，则 \(P_X\) 最多有一个是 \(p\)-adic 单位的根，称为 *单位根*。该根的值决定了 \(\# X(\mathbb{F}_q) \pmod q\)。

如果 \(X\) 和 \(Y\) 是镜像卡拉比-雅乌三重，由于 Hodge 数的交换，我们可以期望 \(Z(X/\mathbb{F}_q, T)\) 和 \(Z(Y/\mathbb{F}_q, T)\) 的某些因子的次数之间存在关系。在某些情况下可以更具体。Candelas、de la Ossa 和 Rodriguez Villegas 在 [CDRV01] 中表明，对于 Fermat-Dwork 五次曲铅笔 \(X_\psi\) 和 Greene-Plesser 镜像 \(Y_\psi\)，\(P_{X_\psi}\) 和 \(P_{Y_\psi}\) 共享一个次数为 4 的公因子。

我们将特别关注 K3 表面的详细分析，因此让我们降低一个维度，并注意 K3 表面情况的相应结果。设 \(X_\psi\) 为 Fermat-Dwork 四次曲铅笔。在 [Kad04] 中，Shabnam Kadir 报告了 Xenia de la Ossa 的计算，该计算建立在 Dwork 的结果之上，给出了素数阶域 \(p\) 上的点数：

\[
\text{(1.3)} \quad P_{X_\psi}(T) = R_\psi(T)Q_\psi(T)^2 S_\psi^6(T).
\]

这里（\(\pm\) 的选择取决于 \(p\) 和 \(\psi\)），\(R_\psi(T) = (1 \pm pT)(1 - a_\psi T + p^2 T)\)，\(Q_\psi(T) = (1 \pm pT)(1 \pm pT)\)，当 \(p \equiv 3 \pmod 4\) 时 \(S_\psi(T) = (1 - pT)(1 + pT)\)，否则为 \((1 \pm pT)^2\)。我们将在第 4 节和第 5 节讨论该族在一般 \(\mathbb{F}_q\) 上的点数。

设 \(Y_\psi\) 为 \(\mathbb{P}^3\) 中四次曲的镜像族（使用 Greene-Plesser 和 Fermat 铅笔构造）。然后 de la Ossa 和 Kadir 表明：

\[
\text{(1.4)} \quad Z(Y_\psi/\mathbb{F}_p, T) = \frac{1}{(1-T)(1-pT)^{19}(1-p^2T)R_\psi(T)}.
\]

因子 \(R_\psi(T)\) 对应于全纯形式及其导数的周期，并在镜像对称下保持不变。

可以使用一种称为 Shioda-Inose 结构的自然几何变换将 \(R_\psi(T)\) 与经典算术对象联系起来（参见 [Dol96, ES08, Nas17]）。每个镜像四次曲 \(Y_\psi\) 都允许一个作用 *辛地* 的内同构 \(\iota\)，即保持全纯形式。商 \(Y_\psi/\iota\) 是奇异的。消除奇点得到一个新的 K3 表面。对于一般的 Shioda-Inose 结构，新的 K3 表面是与阿贝尔表面相关的 Kummer 表面。在镜像四次曲的情况下，阿贝尔表面是由 2-isogeny 相关的椭圆曲线 $E_\psi$ 和 $E'_\psi$ 的乘积：

\[
Y_\psi \to Y_\psi/\iota \leftarrow \text{Km}(E_\psi \times E'_\psi).
\]

这样的椭圆曲线对由模态曲线 $X_0(2)/w_2$ 参数化，其中 $w_2$ 是一个 Atkin-Lehner 映射。因此，可以使用模态曲线的性质来研究 \(R_\psi(T)\)。

人们立即会问，Fermat-Dwork 四次曲和五次曲铅笔及其镜像的点计数结果可以推广到何种程度。Daqing Wan 在任何维度上考虑了 Fermat-Dwork 铅笔 $X_\psi$ 及其镜像 $Y_\psi$。在 [Wan06] 中，他表明，对于任何使 \(X_\psi\) 光滑的 \(\psi\)，\(X_\psi\) 和 \(Y_\psi\) 的单位根重合。因此，我们得到点数的同余式：

\[
\text{(1.5)} \quad \#X_\psi(\mathbb{F}_q) \equiv \#Y_\psi(\mathbb{F}_q) \pmod q.
\]

Kadir 在 [Kad04] 和 [Kad06] 中研究了八次卡拉比-雅乌三重的双参数族及其广义 Greene-Plesser 镜像。她表明，在素数阶域上，八次三重及其镜像的 zeta 函数有一个公因子，使用了显式点计数和 toric 变种的技术。在 [Kad06] 中，Kadir 认为，类似的计算将表明，一般来说，如果 $X_{\psi_1, \dots, \psi_r}$ 是 Gorenstein Fano 加权投影空间中卡拉比-雅乌变种的广义 Fermat 铅笔，$Y_{\psi_1, \dots, \psi_r}$ 是 Greene-Plesser 镜像，那么 $Z(X_{\psi_1, \dots, \psi_r}/\mathbb{F}_p, T)$ 和 $Z(Y_{\psi_1, \dots, \psi_r}/\mathbb{F}_p, T)$ 共享一个公因子。

在此类分析的基础上，Kloosterman 在 [Klo07] 中研究了加权投影空间中由除 $x_0 \cdots x_n$ 以外的单项式引起的广义 Fermat 超曲面的变形。他表明，相应的 Picard-Fuchs 方程是广义超几何形式，并利用此结果分析了 zeta 函数的因子分解结构。对角超曲面的更一般变形也出于纯粹算术原因很重要；例如，在 [PT15] 中，Panratz 和 Tuittman 描述了一种算法，使用对角超曲面的一参数变形的 $p$-adic 版本的 Picard-Fuchs 微分方程来计算投影超曲面的 zeta 函数。

Greene-Plesser 镜像对称的算术镜像对称现象的证据引发了这样一个问题：其他镜像构造是否也具有算术含义。在 [MW16] 中，Magyar 和本文作者描述了 Fano toric 变种中卡拉比-雅乌超曲面的实验点计数结果，并给出了满足类似方程 1.5 的同余式的铅笔的推测性表征。[HLYY18] 的作者使用 Hasse-Witt 矩阵来提取关于 toric 卡拉比-雅乌超曲面的单位根的信息。

在以下各节中，我们将讨论 Berglund-Hübsch-Krawitz (BHK) 镜像对称的算术含义。我们首先在第 2 节中回顾 BHK 镜像构造。在第 3 节中，我们描述了来自 [Per13] 的一种组合技巧，用于计算由可逆多项式确定的仿射代数簇上的点数。虽然该方法是初等的，但它以一种暗示更深层次共体学解释的方式借鉴了 BHK 构造的方面。在第 4 节中，我们使用镜像对称的直觉来识别不同卡拉比-雅乌铅笔的 zeta 函数中的公因子。我们的阐述遵循 [DKSSVW18]，尽管我们也讨论了 Kloosterman 在 [Klo18] 中的工作。我们在第 5 节中专注于一组特定的 K3 表面示例；我们利用 Picard-Fuchs 方程和点数的超几何结构来描述这些族的显式动机分解，遵循 [DKSSVW20]。

## 2. Berglund-Hübsch-Krawitz 镜像

让我们回顾 Berglund-Hübsch-Krawitz (BHK) 镜像对称构造的过程。考虑一个多项式 \(F_A\)，它是 \(n+1$ 个变量中的 \(n+1$ 个单项式之和

\[
\text{(2.1)} \quad F_A = \sum_{i=0}^n \prod_{j=0}^n x_j^{a_{ij}}.
\]

我们将 \(F_A$ 视为由整数矩阵 \(A = (a_{ij})$ 确定，因此矩阵的每一行对应一个单项式。

### 定义 2.1. 我们说 \(F_A$ 是 *可逆* 的，如果矩阵 \(A$ 可逆，存在称为 *权重* 的正整数 \(r_j$，使得 \(d := \sum_{j=0}^n r_j a_{ij}$ 对所有 \(i$ 都是同一个常数，并且多项式 \(F_A$ 恰好有一个临界点，即在原点。

### 定义 2.2. 我们说可逆多项式 \(F_A$ 满足 *卡拉比-雅乌 条件*，如果 \(d = \sum_{j=0}^n r_j$。

如果多项式是可逆的并且满足卡拉比-雅乌 条件，则权重确定一个加权投影空间 \(\mathbb{W}\mathbb{P}^n(r_0, \dots, r_n)\)，并且 \(F_A$ 确定该加权投影空间中的一个卡拉比-雅乌 超曲面 \(X_A$。或者，可以将 \(F_A$ 视为从 \(\mathbb{C}^{n+1}$ 到 \(\mathbb{C}$ 的函数；这种观点产生一个 Landau-Ginzburg 模型。

Kreuzer 和 Skarke 在 [KS92] 中证明，任何可逆多项式 \(F_A$ 都可以写成可逆势之和，每个势必须是三种原子类型之一：

\[
\text{(2.2)} \quad W_{\text{Fermat}} := x^\alpha, \quad W_{\text{loop}} := x_1^{a_1} x_2 + x_2^{a_2} x_3 + \dots + x_{m-1}^{a_{m-1}} x_m + x_m^{a_m} x_1, \text{ and } W_{\text{chain}} := x_1^{a_1} x_2 + x_2^{a_2} x_3 + \dots + x_{m-1}^{a_{m-1}} x_m + x_m^{a_m}.
\]

我们将对与 \(F_A$ 相关的托鲁斯 \((\mathbb{C}^*)^{n+1}$ 的三个子组感兴趣。设 \(\text{Aut}(A)$ 为 \(F_A$ 的对角对称，即那些 \((\lambda_0, \dots, \lambda_n) \in (\mathbb{C}^*)^{n+1}$，使得对于所有 \((x_0, \dots, x_n) \in \mathbb{C}^{n+1}$ 都有 \(F_A(\lambda_0 x_0, \dots, \lambda_n x_n) = F_A(x_0, \dots, x_n)$。注意 \(\text{Aut}(F_A)$ 是一个有限阿贝尔群，\(\text{Aut}(F_A)$ 中每个元素的坐标都是单位根。可以通过利用 \(\text{Aut}(F_A)$ 由矩阵 \(A^{-1}$ 的列生成这一事实来计算 \(\text{Aut}(F_A)$；如果 \(r_{ij}$ 是列 \(\rho_j$ 的坐标，那么 \((e^{2\pi i r_{0j}}, \dots, e^{2\pi i r_{nj}})$ 是 \(\text{Aut}(F_A)$ 的相应元素。设 \(SL(F_A) \subset (\mathbb{C}^*)^{n+1}$ 为坐标乘积 \(\lambda_0 \cdots \lambda_n$ 为 1 的 \(F_A$ 的对角对称。设 \(J(F_A)$ 为平凡的对角对称，即作用在 \(\mathbb{W}\mathbb{P}^n(r_0, \dots, r_n)$ 上平凡的 \(SL(F_A)$ 的子组。那么 \(SL(F_A)/J(F_A)$ 在 \(X_A$ 上非平凡地 *辛地* 作用；即，它固定全纯 \(n-1$-形式。

现在，假设我们从与可逆矩阵 \(A$ 对应的卡拉比-雅乌 流形 \(X_A$ 开始。为了构造 \(X_A$ 的 Berglund-Hübsch-Krawitz (BHK) 镜像，我们取转置矩阵 \(A^T$。该矩阵也是可逆的；我们将其权重称为 *对偶权重*。考虑多项式 \(F_{A^T}$。设 \(G^T =\)



$SL(F_{A^T})/J(F_{A^T})$. 我们得到一个双重轨形 $X_{A^T}/\widetilde{G}^T$ 作为 $X_A$ 的镜像。一般来说，对于任何满足 $J(F_A) \subset H \subset SL(F_A)$ 的群 $H$，可以定义轨形 $X_A/\widetilde{H}$ 的 Berglund-Hübsch-Krawitz 镜像。在这种更一般的构造下，BHK 对偶是真正的对偶：镜像的镜像得到原始轨形。此外，多项式 $F_A$ 的 BHK 对偶自然地扩展到由以下描述的超曲面铅笔：

$F_A - (d^T)\psi x_0 \cdots x_n,$

其中 $d^T = \sum q_i$ 是双重权重之和。

Berglund-Hübsch-Krawitz 镜像对称涉及代数以及空间的对应关系。Fan, Jarvis 和 Ruan 为 Landau-Ginzburg 模型构建了一种 Gromov-Witten 风格的理论，即 FJRW 理论；详细讨论见 [FJR13]。该理论涉及由 $G$ 的元素构建的 Frobenius 代数。Chiodo 和 Ruan 在 [CR11] 中证明，$X/G$ 的 FJRW 理论与 $X_A/\widetilde{G}$ 的 Chen-Ruan 轨形共振论之间存在同构。当 $X_A/\widetilde{G}$ 和 $X_{A^T}/\widetilde{G}^T$ 承认 crepant 分辨率时，可以利用该同构恢复 Hodge 菱形之间的经典镜像关系。

## 3. 仿射点计数

在他的论文 [Per13] 中，Peruničić 表明，如果 $\det A \mid (p-1)$，则存在一个公式，用于计算由 $F_A$ 在 $\mathbb{F}_p^{n+1} \pmod p$ 中截出的仿射变种上的点数，该公式仅取决于矩阵 $A^T$。尽管该论证归结为初等组合论，但它突出了 BHK 镜像对称中感兴趣的对象，并暗示了 $X_A$ 的算术与其镜像结构之间更深层次的联系。让我们讨论细节，并纠正 [Per13] 中的一个小错误，作为热身。

### 提议 3.1 (定理 4.3.2, [Per13]).
设 $F_A$ 为可逆多项式，并假设 $\det A \mid (p-1)$。对于任何有理向量 $\vec{\xi} = (\xi_0, \dots, \xi_n)$，令 $\text{age}(\vec{\xi}) = \sum \xi_i$ 且

$\nu(\xi) = \frac{(p-1)!}{\prod_{i=0}^n ((p-1)\xi_i)!}.$

令 $\Xi$ 为 $(A^T)^{-1}$ 的列的正整数线性组合的集合：

$\Xi = \{(A^T)^{-1}\vec{v} \mid v_0, \dots, v_n \in \mathbb{Z}^+\}.$

那么，仿射超曲面 $\{\vec{x} \in \mathbb{F}_p^n \mid F_A(\vec{x}) = 0\}$ 上的点数 $\nu(A)$ 满足同余式

$\nu(A) \equiv (-1)^n \sum_{\substack{\xi \in \Xi \\ \text{age}(\xi)=1}} \nu(\xi) \pmod p.$

提议 3.1 的证明利用了 $\nu \equiv \sum_{\vec{x} \in \mathbb{F}_p^n} (1 - F_A(\vec{x})^{p-1}) \pmod p$ 这一事实，并结合了多项式定理。注意，不需要 Calabi-Yau 条件：尽管我们将在此专注于该情况，但提议 3.1 适用于更一般的可逆多项式。

### 示例 3.2.
设 $F_A = x_0^2 x_1 + x_1^2 x_2 + x_2^3$。$A$ 的权重为 $(1, 1, 1)$，$A^T$ 的权重为 $(2, 1, 1)$。我们有 $\det A = 12$；取 $p = 73$。集合 $\Xi$ 包含一个元素，即向量 $(\frac{1}{2}, \frac{1}{4}, \frac{1}{4})$。我们计算：

$\nu(A) \equiv (-1)^2 \frac{72!}{(72/2)!(72/4)!(72/4)!} \pmod{73}$
$\equiv 67 \pmod{73}.$

可以验证 $\nu(A) = 5761$，它确实等价于 $67 \pmod{73}$。

### 示例 3.3.
设 $F_A = x_0^2 x_1 + x_1^2 x_2 + x_2^3 x_3^3$。$A$ 的权重为 $(2, 1, 1, 1)$，$A^T$ 的权重为 $(5, 1, 2, 2)$。我们有 $\det A = 250$；取 $p = 251$。集合 $\Xi$ 包含一个元素，即向量 $(\frac{1}{2}, \frac{1}{10}, \frac{1}{5}, \frac{1}{5})$。我们计算：

$\nu(A) \equiv (-1)^3 \frac{250!}{(250/2)!(250/10)!(250/5)!(250/5)!} \pmod{251}$
$\equiv 6 \pmod{251}.$

由于 $(A^T)^{-1}$ 的列生成群 $\text{Aut}(A^T)$，因此用 $\text{Aut}(A^T)$ 的元素来重新表述提议 3.1 是自然而然的。

### 定义 3.4.
设 $g = (e^{2\pi i \xi_0}, \dots, e^{2\pi i \xi_n})$ 为以标准形式写出的对角对称，即假设每个 $\xi_i$ 满足 $0 \le \xi_i < 1$。那么 $g$ 的 _age_ 由以下给出：

$\text{age}(g) = \sum_{i=0}^n \xi_i.$

当不会引起混淆时，我们将把 $g$ 与相应的 $\xi$ 向量 $(\xi_0, \dots, \xi_n)$ 识别。

### 备注 3.5.
Peruničić 论文（[**Per13**, 定理 4.3.2]）中给出的提议 3.1 版本对所有满足 $\text{age}(g) = 1$ 的群元素 $g \in \text{Aut}(A^T)$ 求和。然而，该说法有误：这样的和可能导致多余项。例如，如果我们取如示例 3.2 中的 $F_A = x_0^2 x_1 + x_1^2 x_2 + x_2^2 x_3^2$，则 $\text{Aut}(A^T)$ 包含由 $(0, \frac{1}{2}, \frac{1}{2})$ 给出的群元素，它向和中贡献了一个多余的 $\frac{(p-1)!}{(p-1)^{p/4}}$。

### 定义 3.6.
如果 $g \in \text{Aut}(A)$ 在每个变量 $x_0, \dots, x_n$ 上作用非平凡，即相应的 $\xi$ 向量不含零，则称 $g$ 为窄元。否则，称 $g$ 为宽元。

如果 $\xi \in \Xi$，则由 $\xi$ 确定的 $\text{Aut}(A)$ 元素 $g$ 必须是窄元，因为 $(A^T)^{-1}$ 的列是线性无关的。当 $A$（因此也是 $A^T$）满足 Calabi-Yau 条件时，$\Xi$ 中恰有一个元素，即向量 $(\frac{d_0}{d}, \dots, \frac{d_n}{d})$，其中 $q_0, \dots, q_n$ 为双重权重。相应的群元素生成 $J(F_A)$，即相关加权射影空间的平凡对称。

Chiodo 和 Ruan 在 [**CR11**] 中观察到，在他们的 Landau-Ginzburg/Calabi-Yau 对应关系下，$G^T$ 的每个窄元都在 $H_{CR}^n(X_{A^T}/G^T)$ 中产生一个由超平面生成的共振论类。特别是，对于任何满足 $J(F_A) \subset G \subset SL(F_A)$ 的 $G$，都有 $J(F_{A^T}) \subset G^T$。由于它具有 age 1，$J(F_A)$ 的生成元 $(\frac{d_0}{d}, \dots, \frac{d_n}{d})$ 在 $H_{CR}^{n-n+1}(X_{A^T}/G^T)$ 中产生一个元素。

在镜像对称下，我们得到 $H_{CR}^{n-1,1}(X_A/\tilde{G})$ 中的一个相应元素。特别是，当 $G = J(F_A)$ 时，我们可以使用普通共振论而非 Chen-Ruan 共振论。在这种情况下，提议 3.1 告诉我们，对于某些素数 $p$，我们可以计算 $X_A$ 上的仿射锥（mod $p$）上的点数，从而计算 $X_A$（mod $p$）上的点数，用 $H^{n-1,1}(X_A)$ 中某个特定类相关的信息来表示。在接下来的章节中，我们将以不同的方式观察这种关联，即指出 zeta 函数的某个因子（其根为单位根）与对应于全纯形式变形的 $H^{n-1,1}(X_A)$ 元素之间的关系。我们还将给出许多点计数的更一般的超几何公式。

在 [AP15] 中，Aldi 和 Perrucini 采用了另一种策略来研究镜像对应关系的算术和共振论结构。Borisov 在 [Bor13] 中给出了 BHK 镜像对称的顶点代数表述，将与 A-模型和 B-模型相关的环统一在单一代数结构中。Aldi 和 Perrucini 在 $p$-adic D-模块的设置中实现了这种顶点代数构造，并表明它可以与 Frobenius 作用兼容。接下来的挑战是将这种结构与特定的算术或几何预测联系起来。

## 4. 公因子

在 20 世纪 90 年代初，Greene, Plesser 和 Roan 在 [GPR92] 中表明，可以使用非 Fermat 铅笔的离散群商来构造 $\mathbb{P}^3$ 中光滑五次曲线的镜像族。同样，Fermat 铅笔不是可用于构造 $\mathbb{P}^3$ 中光滑四次曲线镜像的唯一高对称铅笔。替代方案是某些可逆铅笔；我们在表 1 中列出了它们。

| 家族 | 方程 | $SL(F_A)/J(F_A)$ |
| :--- | :--- | :--- |
| $F_4$ | $x_0^4 + x_1^4 + x_2^4 + x_3^4 - 4\psi x_0x_1x_2x_3$ | $(\mathbb{Z}/4\mathbb{Z})^2$ |
| $F_2L_2$ | $x_0^4 + x_1^4 + x_2^3x_3 + x_2x_3^3 - 4\psi x_0x_1x_2x_3$ | $\mathbb{Z}/8\mathbb{Z}$ |
| $F_1L_3$ | $x_0^4 + x_1^3x_2 + x_1x_2^3 + x_3^3x_1 - 4\psi x_0x_1x_2x_3$ | $\mathbb{Z}/7\mathbb{Z}$ |
| $L_2L_2$ | $x_0^3x_1 + x_1^3x_0 + x_2^3x_3 + x_3^3x_2 - 4\psi x_0x_1x_2x_3$ | $\mathbb{Z}/4\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$ |
| $L_4$ | $x_0^3x_1 + x_1^3x_2 + x_2^3x_3 + x_3^3x_0 - 4\psi x_0x_1x_2x_3$ | $\mathbb{Z}/5\mathbb{Z}$ |

这些铅笔的 zeta 函数在 [DKSSVW18] 中被研究过。对于每个使相应的 K3 曲面 $X_{o,\psi}$ 光滑且非退化的 $\psi$，zeta 函数 $Z(X_{o,\psi}/\mathbb{F}_q, T)$ 共享一个次数为 3 的公因子 $R_\psi(T)$（参见 [DKSSVW18, 定理 5.1.3]，并注意我们已抑制了对 $q$ 的依赖）。

当 $\mathbb{F}_q$ 包含足够多的单位根时，有

(4.1)
$$Z(X_{o,\psi}/\mathbb{F}_q, T) = \frac{1}{(1-T)(1-qT)^{19}(1-q^2T)R_\psi(T)}.$$

我们说 zeta 函数 $Z(X_{o,\psi})$ 是 *潜在相等* 的。令 $Y_\psi$ 为由 Fermat 铅笔的 Greene-Plesser 商构造的镜像四次曲线族。那么对于任何 $\phi$，$Z(X_{o,\psi})$ 和 $Z(Y_\psi)$ 都是潜在相等的。





在此情形下，我们运用了这样的物理直觉：铅笔 \(X_{\mathcal{O}, \psi}\) 拥有相同的镜像，其意义在于 Greene–Plesser–Roan 的理解，从而提取算术后果。由于表 1 中列出的所有铅笔均为可逆铅笔，人们不禁要问：这一现象是否也适用于 BHK 镜像构造的其他情况：如果 \(X_{A^T}\) 和 \(X_{B^T}\) 具有共同性质，那么 \(X_A\) 和 \(X_B\) 是否共享算术性质？[DKSSVW18] 的结果表明，对于射影可逆铅笔，可以仅使用矩阵 \(A^T\) 和 \(B^T\) 来检测共同性质：

### 定理 4.1. [DKSSVW18] 设 \(X_{A, \psi}\) 和 \(X_{B, \psi}\) 为 \(\mathbb{P}^n\) 中 Calabi-Yau \((n-1)\)-折的可逆铅笔。假设 \(A\) 和 \(B\) 具有相同的对偶权重 \((q_0, ..., q_n)\)，并令 \(d^2 = q_0 + \cdots + q_n\)。那么对于每个 \(\psi \in \mathbb{F}_q\)，使得 \(\gcd(d, q(n+1)d^2) = 1\) 且纤维 \(X_{A, \psi}\) 和 \(X_{B, \psi}\) 非退化且光滑，多项式 \(P_{X_{A, \psi}}(T)\) 和 \(P_{X_{B, \psi}}(T)\) 有一个公因式 \(R_\psi(T) \in \mathbb{Q}[T]\)，且 \(\deg R_\psi(T) \ge D(q_0, ..., q_n)\)。

其中 \(D(q_0, ..., q_n)\) 是全纯微分形式的 Picard-Fuchs 方程的次数。

根据 Gährs 在 [Gäh13] 中的结果，全纯微分形式的 Picard-Fuchs 方程仅取决于对偶权重，并且是超几何方程。定理 4.1 的证明利用了这一事实，并结合了 Dwork 的 \(p\)-进上同调理论。尽管证明的细节取决于指数和的性质，但直觉是：zeta 函数可以计算为弗罗本尼乌斯作用在 \(p\)-进上同调上的特征多项式，并且可以识别出该上同调空间中与全纯微分形式及其导数对应的子空间。

人们也可以使用 \(A^T\) 和 \(B^T\) 来检测单位根的巧合。这提供的关于 zeta 函数结构的信息较少，但对域 \(\mathbb{F}_q\) 的条件要求较少。

### 提议 4.2. [DKSSVW18] 设 \(F_A(x)\) 和 \(F_B(x)\) 为满足 Calabi-Yau 条件的 \(n+1\) 变量可逆多项式。假设 \(A^T\) 和 \(B^T\) 具有相同的权重。那么对于所有 \(\psi \in \mathbb{F}_q\) 以及所有特征（包括 \(p | d^T\) 的情况），要么 \(X_{A, \psi}\) 的单位根与 \(X_{B, \psi}\) 的单位根相同，要么两个品种都没有非平凡单位根。

### 推论 4.3. [DKSSVW18] 设 \(F_A(x)\) 和 \(F_B(x)\) 为满足 Calabi-Yau 条件的 \(n+1\) 变量可逆多项式。假设 \(A^T\) 和 \(B^T\) 具有相同的权重。那么对于任何固定的 \(\psi \in \mathbb{F}_q\) 以及所有特征（包括 \(p | d^T\)），纤维 \(X_{A, \psi}\) 和 \(X_{B, \psi}\) 的 \(\mathbb{F}_q\)-有理点计数满足以下同余关系：

\(\# X_{A, \psi} \equiv \# X_{B, \psi} \pmod q.\)

在这些情况下，单位根由一个依赖于以下形式幂级数的幂级数确定：

\(D F_{D-1} \left( \alpha_i | \beta_j | (\prod q_k^{-q_k}) \psi^{-d} \right)\)

其中参数 \(\alpha_i\) 和 \(\beta_j\) 仅取决于对偶权重 \(q_i\)。这源自 Miyatani 在 [Miy15] 中的结果（当 \(X_{A, \psi}\) 光滑且 \(\psi \neq 0\) 时），或 Adolphson 和 Sperber 在 [AS16] 中的结果（一般情况）。因此，对于 \(\# X_\psi(\mathbb{F}_q) \pmod q\) 存在一个截断超几何公式，推广了 Igusa 对 Legendre 家族的结果。

Kloosterman 在 [Klo18] 中表明，可以将定理 4.1 扩展到更广泛的超曲面类：他允许可逆多项式 \(A\) 和 \(B\) 不一定满足 Calabi-Yau 条件，并允许更一般的一参数单项变形。由此得到的 \(P_{X_{A,\psi}}(T)\) 和 \(P_{X_{B,\psi}}(T)\) 的公因式次数可能大于定理 4.1 中识别出的公因式次数。

Kloosterman 证明的思路是使用一个同时覆盖 \(X_{A,\psi}\) 和 \(X_{B,\psi}\) 的 Fermat 空间 \(Y_\psi\)，而非依赖超几何结构。这一构造起源于 [Shi86]，称为 Shioda 映射。在镜像对称中，它已被用于研究“多重镜像”现象，如 [Kel13] 所示。Kloosterman 以更一般的方式研究 Shioda 映射，针对对应于加权射影空间中超曲面的可逆多项式变形，并表明当 \(Y_\psi\) 光滑时，作用于 \(H^{n-1}(Y_\psi)\) 某个子空间上的弗罗本尼乌斯特征多项式同时整除 \(H^{n-1}(X_{A,\psi})\) 和 \(H^{n-1}(X_{B,\psi})\) 上的弗罗本尼乌斯特征多项式。在射影情况下，不会发生消去，因此特征多项式的结果给出了 zeta 函数的一个因子。

## 5. 点计数与超几何公式

定理 4.1 表明，对于描述 \(\mathbb{P}^n\) 中超曲面 \(X\) 的可逆铅笔，与全纯微分形式及其导数对应的中间上同调部分对应 \(P_X\) 的一个因子。这引发了这样一个问题：是否可以以类似的方式描述 \(P_X\) 的其他因子。对于 \(\psi \in \{F_4, F_2L_2, F_1L_3, L_2L_2, L_4\}\) 的 K3 曲面族 \(X_{A,\psi}\)，这种对应关系在 [DKSSVW20] 中已被完全研究。

让我们以 Dwork-Fermat 四次铅笔 \(F_4\) 和 \(L_2L_2\) 家族为例。当 \(p=q=281\) 时，几个不同 \(\psi\) 值的多项式 \(P_X\) 列于表 2 和表 3 中。我们使用 Edgar Costa 编写并在 [CT14] 中描述的代码计算了这些数据。

| \(\psi\) | \(F_4\) |
|---|---|
| 0 | \((1-281T)^{19}(1+462T+281^2T^2)\) |
| 1, 53, 228, 280 | 不光滑 |
| 2, 106, 175, 279 | \((1-281T)^3(1+281T)^{16}(1+238T+281^2T^2)\) |
| 3, 122, 159, 278 | \((1-281T)^{18}(1+787T+281^2T^2)\) |
| 4, 69, 212, 277 | \((1-281T)^2(1+281T)^{16}(1-434T+281^2T^2)\) |
| 5, 16, 265, 276 | \((1-281T)^{13}(1+281T)^7(1+418T+281^2T^2)\) |
| 6, 37, 244, 275 | \((1-281T)^3(1+281T)^{16}(1-50T+281^2T^2)\) |
| 7, 90, 191, 274 | \((1-281T)^2(1+281T)^{16}(1+238T+281^2T^2)\) |
| 8, 138, 143, 273 | \((1-281T)^3(1+281T)^{16}(1-50T+281^2T^2)\) |
| 9, 85, 196, 272 | \((1-281T)^3(1+281T)^{16}(1+50T+281^2T^2)\) |
| 10, 32, 249, 271 | \((1-281T)^7(1+281T)^{16}\) |

表 2. \(q=281\) 时 \(F_4\) 的 \(P_X\) 示例

可以为任何原始微分形式（而不仅仅是全纯微分形式）计算 Picard-Fuchs 方程。我们得到由对称群组织的超几何（或平凡）微分方程。

Dwork-Fermat 四次曲线的 Picard-Fuchs 方程由以下超几何方程给出，例如在 [Dwo69] 和 [Klo07] 中有描述，并在 [DKSSVW20] 中回顾。

| \(\psi\) | \(P_X\) |
| :--- | :--- |
| 0 | \((1-281T)^{19}(1+462T+281^2T^2)\) |
| 1, 53, 228, 280 | 不光滑 |
| 2, 106, 175, 279 | \((1-281T)^{11}(1+281T)^7(1+283T+281^2T^2)\) |
| 3, 122, 159, 278 | \((1-281T)^{19}(1+78T+281^2T^2)\) |
| 4, 69, 212, 277 | \((1-281T)^{15}(1+281T)^7(1-434T+281^2T^2)\) |
| 5, 16, 265, 276 | \((1-281T)^{13}(1+281T)^7(1+418T+281^2T^2)\) |
| 6, 37, 244, 275 | \((1-281T)^{15}(1+281T)^7(1-50T+281^2T^2)\) |
| 7, 90, 191, 274 | \((1-281T)^{11}(1+281T)^7(1+238T+281^2T^2)\) |
| 8, 138, 143, 273 | \((1-281T)^{15}(1+281T)^7(1-50T+281^2T^2)\) |
| 9, 85, 196, 272 | \((1-281T)^{15}(1+281T)^7(1-50T+281^2T^2)\) |
| 10, 32, 249, 271 | \((1-281T)^{17}(1+281T)^4\) |

表 3. \(q=281\) 时 \(L_2L_2\) 的 \(P_X\) 示例

### 提议 5.1. 原始中维上同调群 \(H^2_{\text{prim}}(X_{\mathbf{4}, \psi}, \mathbb{C})\) 具有 21 个周期，其 Picard-Fuchs 方程为以下超几何微分方程：

- 3 个周期被 \(D(\frac{1}{4}, \frac{1}{2}, \frac{3}{4}, 1; 1, 1 | \psi^{-4})\) 消去
- 6 个周期被 \(D(\frac{1}{3}, \frac{2}{3}, 1; \frac{1}{2} | \psi^{-4})\) 消去
- 12 个周期被 \(D(\frac{1}{2}, 1; \frac{1}{2}, \frac{1}{2} | \psi^{-4})\) 消去。

\(4L_2\) 家族的若干周期满足平凡的 Picard-Fuchs 方程。其余的是超几何方程：

### 提议 5.2 ([DKSSVW20]). 群 \(H^2_{\text{prim}}(X_{\mathbf{4}L_2, \psi}, \mathbb{C})\) 具有周期，其 Picard-Fuchs 方程为以下超几何微分方程：

- 3 个周期被 \(D(\frac{1}{4}, \frac{1}{2}, \frac{3}{4}, 1; 1, 1 | \psi^{-4})\) 消去
- 2 个周期被 \(D(\frac{1}{3}, \frac{2}{3}, 1; \frac{1}{2} | \psi^4)\) 消去
- 8 个周期被 \(D(\frac{1}{8}, \frac{3}{8}, \frac{5}{8}, \frac{7}{8}; 0, 0; 0, \frac{1}{2}, \frac{1}{2}, \frac{3}{4} | \psi^4)\) 消去

为了组织相应的点计数信息，我们使用一个不完整的 \(L\)-级数。设 \(S\) 为 \(X_\psi\) 的坏素数集合，并定义

(5.1) \(\quad L_S(X_\psi, s) = \prod_{p \in S} P_{X_\psi}(p^{-s})^{-1}\)

它在右半平面上的 \(s \in \mathbb{C}\) 处收敛。

[DKSSVW20] 的主定理以有限域超几何函数的形式显式地给出了 \(L_S(X_\psi, s)\)，其参数与 Picard-Fuchs 超几何参数一致。许多作者在参数的不同假设下研究过此类函数；[DKSSVW20] 允许对假设进行进一步的削弱。

回顾一下，超几何函数中使用的升幂阶乘可以定义为伽马函数的比值。与有限域上的伽马函数类似的记号是高斯和。设 \(p\) 为素数，设 \(q = p^r\)，并将 \(q - 1\) 缩写为 \(q^*\)。

### 定义 5.3. 设 \(\omega: \mathbb{F}_q^\times \to \mathbb{C}^\times\) 为 \(\mathbb{F}_q^\times\) 上字符群的生成元，并设 \(\Theta: \mathbb{F}_q \to \mathbb{C}^\times\) 为一个非平凡加性字符。对于 \(m \in \mathbb{Z}\)，我们定义



高斯和 \(g(m)\) 如下

(5.2)
\( g(m) = \sum_{x \in \mathbb{F}_q^\times} \omega(x)^m \Theta(x). \)

这里，乘性和加性字符的组合让人联想到使用积分 \(\int_0^\infty x^{z-1} e^{-x} dx\) 定义的 \(\Gamma(z)\)。

设 \(\boldsymbol{\alpha} = (\alpha_1, \dots, \alpha_d)\) 和 \(\boldsymbol{\beta} = (\beta_1, \dots, \beta_d)\) 为 \(d\) 个有理数的多重集。假设 \(\boldsymbol{\alpha}\) 和 \(\boldsymbol{\beta}\) 模 \(\mathbb{Z}\) 不相交，即对于所有 \(i, j \in \{1, \dots, d\}\)，\(\alpha_i - \beta_j \notin \mathbb{Z}\)。

我们现在定义一个有限域超几何和。我们遵循 Greene [Gre87] 和 Katz [Kat90, p. 258] 的工作，但使用 [McC13, Definition 3.2] 和 Beukers-Cohen-Mellit [BCM15, Definition 1.1] 的惯例进行归一化。

### 定义 5.4. 假设

(5.3)
\( q^\times \alpha_i, q^\times \beta_i \in \mathbb{Z} \)

对所有 \(i = 1, \dots, d\)。对于 \(t \in \mathbb{F}_q^\times\)，我们定义有限域超几何和为

(5.4)
\( H_q(\boldsymbol{\alpha}, \boldsymbol{\beta} \mid t) = -\frac{1}{q^\times} \sum_{m=0}^{q-2} \omega((-1)^d t)^m G(m + \boldsymbol{\alpha}q^\times, -m - \boldsymbol{\beta}q^\times) \)

其中

(5.5)
\( G(m + \boldsymbol{\alpha}q^\times, -m - \boldsymbol{\beta}q^\times) = \prod_{i=1}^d \frac{g(m + \alpha_i q^\times) g(-m - \beta_i q^\times)}{g(\alpha_i q^\times) g(-\beta_i q^\times)} \)

其中 \(m \in \mathbb{Z}\)。

方程 5.3 给出的可除性条件是限制性的。在 [BCM15] 中，Beukers、Cohen 和 Mellit 给出了有限域超几何和的另一种定义。我们首先定义与超几何参数相关的定义域。

### 定义 5.5 ([BCM15]). 与 \(\boldsymbol{\alpha}, \boldsymbol{\beta}\) 相关的定义域 \(K_{\boldsymbol{\alpha}, \boldsymbol{\beta}} \subset \mathbb{C}\) 是由多项式的系数生成的域

(5.6)
\( \prod_{j=1}^d (x - e^{2\pi i \alpha_j}) \text{ 和 } \prod_{j=1}^d (x - e^{2\pi i \beta_j}). \)

特别是，如果 \(\prod_{j=1}^d (x - e^{2\pi i \alpha_j})\) 和 \(\prod_{j=1}^d (x - e^{2\pi i \beta_j})\) 是循环多项式的乘积，因此系数在 \(\mathbb{Z}\) 中，我们说 \(\boldsymbol{\alpha}, \boldsymbol{\beta}\) 在 \(\mathbb{Q}\) 上定义。

我们说 \(q\) 对 \(\boldsymbol{\alpha}, \boldsymbol{\beta}\) 是好的，如果 \(q\) 与 \(\boldsymbol{\alpha} \cup \boldsymbol{\beta}\) 的最小公倍分母互质。

### 定义 5.6 ([BCM15]). 假设 \(\boldsymbol{\alpha}, \boldsymbol{\beta}\) 在 \(\mathbb{Q}\) 上定义且 \(q\) 对 \(\boldsymbol{\alpha}, \boldsymbol{\beta}\) 是好的。选择 \(p_1, \dots, p_r, q_1, \dots, q_s \in \mathbb{Z}_{\ge 1}\) 使得

(5.7)
\( \prod_{j=1}^d \frac{(x - e^{2\pi i \alpha_j})}{(x - e^{2\pi i \beta_j})} = \frac{\prod_{j=1}^r x^{p_j} - 1}{\prod_{j=1}^s x^{q_j} - 1}. \)

令 $D(x) = \text{gcd}(\prod_{j=1}^r (x^{p_j} - 1), \prod_{j=1}^s (x^{q_j} - 1))$，令 $M = (\prod_{j=1}^r p_j^{b_j}) (\prod_{j=1}^s q_j^{-q_j})$，设 $\epsilon = (-1)^{\sum_{j=1}^s q_j}$，并令 $s(m) \in \mathbb{Z}_{\ge 0}$ 为根 $e^{2\pi i m/q^*}$ 在 $D(x)$ 中的重数。最后，缩写

(5.8)
$$g(p\mathbf{m}, -q\mathbf{m}) = g(p_1 m_1) \cdots g(p_r m_r) g(-q_1 m_1) \cdots g(-q_s m_s).$$

对于 \(t \in \mathbb{F}_q^\times\)，定义与 \(\boldsymbol{\alpha}\) 和 \(\boldsymbol{\beta}\) 相关的有限域超几何和为

(5.9)
$$H_q(\boldsymbol{\alpha}, \boldsymbol{\beta} \mid t) = \frac{(-1)^{r+s}}{1-q} \sum_{m=0}^{q-2} q^{-s(0)+s(m)} g(p\mathbf{m}, -q\mathbf{m}) \omega(\epsilon M^{-1} t)^m.$$

根据 [BCM15, Theorem 1.3]，在两个定义都适用的情况下，定义 5.4 和 5.6 给出相同的结果。然而，可能出现两个定义都不直接适用的情况。例如，$\mathbb{F}_3$-Leg 家族的分析涉及超几何参数 $\boldsymbol{\alpha} = (\frac{1}{14}, \frac{3}{14}, \frac{5}{14}, \frac{11}{14})$ 和 $\boldsymbol{\beta} = (0, \frac{1}{2}, \frac{1}{2})$。我们不能使用定义 5.6，因为 $(z - e^{2\pi i/14})(z - e^{8\pi i/14})(z - e^{22\pi i/14}) \notin \mathbb{Q}[z]$。当 $q \equiv 1 \pmod{28}$ 时，定义 5.6 适用，否则不适用。然而，可以将这些参数分解为多重集，使得每个定义都适用。

### 定义 5.7 ([DKSSVW20]). 我们说 $q$ 对 \(\boldsymbol{\alpha}, \boldsymbol{\beta}\) 是 *可分割的*，如果存在分区

(5.10)
\(\boldsymbol{\alpha} = \boldsymbol{\alpha}_0 \sqcup \boldsymbol{\alpha}' \text{ 和 } \boldsymbol{\beta} = \boldsymbol{\beta}_0 \sqcup \boldsymbol{\beta}'\)

其中 \(\boldsymbol{\alpha}_0, \boldsymbol{\beta}_0\) 在 \(\mathbb{Q}\) 上定义，且

$$q^* \alpha'_i, q^* \beta'_j \in \mathbf{Z}$$

对所有 \(\alpha'_i \in \boldsymbol{\alpha}'\) 和所有 \(\beta'_j \in \boldsymbol{\beta}'\) 成立。

### 示例 5.8. 设 \(\boldsymbol{\alpha} = (\frac{1}{14}, \frac{9}{14}, \frac{11}{14})\) 和 \(\boldsymbol{\beta} = (0, \frac{1}{2}, \frac{3}{4})\)，并设 \(q\) 为奇数且 \(q \equiv 1 \pmod{7}\)。那么 \(q\) 对 \(\boldsymbol{\alpha}, \boldsymbol{\beta}\) 是可分割的；我们可以取 \(\boldsymbol{\alpha}_0 = \emptyset, \boldsymbol{\alpha}' = \boldsymbol{\alpha}\) 和 \(\boldsymbol{\beta}_0 = \boldsymbol{\beta}, \boldsymbol{\beta}' = \emptyset\)。

[DKSSVW20] 中给出了适用于可分割情况的有限域超几何和的混合定义。

有了这些定义，我们可以定义与有限域超几何级数相关的指数生成级数。

### 定义 5.9. 设 $t \in \mathbb{F}_q$。与超几何参数 \(\boldsymbol{\alpha}\) 和 \(\boldsymbol{\beta}\) 相关的有限域超几何 $L$-函数如下。

(5.11)
$$L_p(H_p(\boldsymbol{\alpha}; \boldsymbol{\beta} \mid t), T) = \exp\left(-\sum_{r=1}^\infty H_{p^r}(\boldsymbol{\alpha}; \boldsymbol{\beta} \mid t) \frac{T^r}{r}\right) \in K[[T]].$$

可以证明 $L_p(H_p(\boldsymbol{\alpha}; \boldsymbol{\beta} \mid t), T)$ 是一个多项式。此外，该多项式的次数与具有相同参数的超几何微分方程的阶数相匹配。

[DKSSVW20] 的主定理用有限域超几何 $L$-函数描述了每个五个家族的 $L$-函数。我们给出了 \(\mathbb{F}_4\) 和 \(\mathbb{L}_2\text{-}2\) 的结果。

### 定理 5.10 ([DKSSVW20]). 设 $t = \psi^{-4}$。

- 对于费马铅笔 F4，
  \( LS(X_{F_4, \psi, s}) = LS(H(\frac{1}{4}, \frac{1}{2}, \frac{3}{4}; 0, 0, 0 | t), s) \)
  \(\cdot LS(H(\frac{1}{4}, \frac{1}{4}; 0, \frac{3}{4}; \frac{1}{4} | t), s-1, \phi_{-1})^3 \)
  \(\cdot LS(H(\frac{1}{2}; 0 | t), \mathbb{Q}(\sqrt{-1}), s-1, \phi_{\sqrt{-1}})^6 \)
  其中
  \(\phi_{-1}(p) = (\frac{-1}{p}) = (-1)^{(p-1)/2}\) 与 \(\mathbb{Q}(\sqrt{-1}) \mid \mathbb{Q}\) 相关，且
  \(\phi_{\sqrt{-1}}(\mathfrak{p}) = (\frac{i}{\mathfrak{p}}) = (-1)^{N(\mathfrak{p}-1)/4}\) 与 \(\mathbb{Q}(\zeta_8) \mid \mathbb{Q}(\sqrt{-1})\) 相关。

- 对于铅笔 L2L2，
  \( LS(X_{L2L2, \psi, s}) = LS(H(\frac{1}{4}, \frac{1}{2}, \frac{3}{4}; 0, 0, 0 | t), s) \)
  \(\cdot \zeta_{\mathbb{Q}(\sqrt{-1})}(s-1)^4 LS(H(\frac{1}{4}, \frac{1}{4}; 0, \frac{3}{4}; \frac{1}{2} | t), s-1, \phi_{-1}) \)
  \(\cdot LS(H(\frac{1}{8}, \frac{3}{8}, \frac{5}{8}, \frac{7}{8}; 0, \frac{1}{2}, \frac{1}{2}, \frac{3}{4} | t), \mathbb{Q}(\sqrt{-1}), s-1, \phi_{\sqrt{-1}}\phi_{\psi}) \)
  其中
  \(\phi_{\psi}(p) = (\frac{\psi}{p})\) 与 \(\mathbb{Q}(\sqrt{\psi}) \mid \mathbb{Q}\) 相关。

注意，定理 5.10 中的有限域超几何参数与命题 5.1 和 5.2 中的 Picard-Fuchs 超几何参数相匹配。L2L2 的平凡 Picard-Fuchs 方程对应于 Zeta 函数 \(\zeta_{\mathbb{Q}(\sqrt{-1})}(s-1)^4\)。定理 5.10 的证明通过有限域超几何和的显式计算进行，使用相应的 Picard-Fuchs 参数作为指导。直觉上，人们期望，只要离散对称群 \(SL(F_A)/J(F_A)\) 与弗罗本尼乌斯作用交换，我们就会获得共体子空间，每个块既对应一个 Picard-Fuchs 微分方程，也对应 \(P_X\) 的一个因子。然而，这样的因式分解仅在 \(\mathbb{Q}\) 上得到保证。为了预测 \(P_X\) 在 \(\mathbb{Z}\) 上的因子，必须更仔细地研究相关 \(L\)-函数的结构。

### 示例 5.11 ([DKSSVW20]). 设 \(Q_{\psi, \phi, q}(T) = P_{X_{\psi, \phi}}/R_\psi\)。对于 \(F_4\) 和 \(L2L2\) 家族的光滑成员，多项式 \(Q_{\psi, \phi, q}(T)\) 在 \(\mathbb{Q}[T]\) 上分解如下：

| 家族 | 分解 | 假设 |
| :--- | :--- | :--- |
| \(F_4\) | \((\deg 2)^3(\deg 1)^{12}\) | \(q \equiv 1 \pmod 4\) |
| | \((\deg 2)^3(\deg 2)^6\) | \(q \equiv 3 \pmod 4\) |
| \(L2L2\) | \((1-qT^8)(\deg 2)(\deg 4)^2\) | \(q \equiv 1 \pmod 4\) |
| | \((1-q^2T^2)^4(\deg 2)(\deg 8)\) | \(q \equiv 3 \pmod 4\) |

多项式 \(Q_{\psi, \phi, q}(T)\) 可能进一步分解，取决于 \(\psi\) 的具体值。

## 致谢

作者感谢“枚举几何中的跨越墙壁”会议和菲尔兹研究所的热情款待；以及匿名评委提供详细且有帮助的意见。Edgar Costa 和 Amanda Francis 共享



有用且发人深省的代码。与Tyler Kelly、Adriana Salerno和John Voight的交谈一如既往地既令人愉悦又发人深省。

## 参考文献

- [AS16] Alan Adolphson 和 Steven Sperber, 广义卡拉比-雅乌超曲面的区分根公式, Algebra Number Theory **11** (2017), no. 6, 1317-1356, DOI 10.2140/ant.2017.11.1317. MR3887099

- [AP15] Marco Aldi 和 Adriana Salerno, p-进Berglund-Hübsch对偶, Adv. Theor. Math. Phys. **19** (2015), no. 5, 1115-1139, DOI 10.4310/ATMP.2015.v19.n5.a5. MR3487652

- [BCM15] Frits Beukers, Henri Cohen 和 Anton Mellit, 有限超几何函数, Pure Appl. Math. Q. **11** (2015), no. 4, 559-589, DOI 10.4310/PAMQ.2015.v11.n4.a2. MR3613122

- [Bor13] Lev A. Borisov, 通过顶点代数的Berglund-Hübsch镜像对称, Commun. Number Theory Phys. **7** (2013), no. 1, 53-98, DOI 10.4310/CNTP.2013.v7.n1.a3. MR3046990

- [CR11] Alessandro Chiodo 和 Yongbin Ruan, LG/CY对应：态空间同构, Adv. Math. **227** (2011), no. 6, 2157-2188, DOI 10.1016/j.aim.2011.04.011. MR2807086

- [CT14] Edgar Costa 和 Yuri Tschinkel, K3表面约化的Néron-Severi秩变化, Exp. Math. **23** (2014), no. 4, 475-481, DOI 10.1080/10586458.2014.947054. MR3277943

- [CDRV00] Philip Candelas, Xenia de la Ossa 和 Fernando Rodriguez-Villegas, 有限域上的卡拉比-雅乌流形，I, Calabi-Yau varieties and mirror symmetry (Toronto, ON, 2001), Fields Inst. Commun., vol. 38, Amer. Math. Soc., Providence, RI, 2003, pp. 121-157. MR2019149

- [CDRV01] Philip Candelas, Xenia de la Ossa 和 Fernando Rodriguez-Villegas, 有限域上的卡拉比-雅乌流形，II, Calabi-Yau varieties and mirror symmetry (Toronto, ON, 2001), Fields Inst. Commun., vol. 38, Amer. Math. Soc., Providence, RI, 2003, pp. 121-157. MR2019149

- [CK99] David A. Cox 和 Sheldon Katz, 镜像对称与代数几何, Mathematical Surveys and Monographs, vol. 68, American Mathematical Society, Providence, RI, 1999. MR1677117

- [Dol96] I. V. Dolgachev, 格偏极K3表面的镜像对称, J. Math. Sci. **81** (1996), no. 3, 2599-2630, DOI 10.1007/BF02362332. 代数几何，4. MR1420220

- [DKSSVW18] Charles F. Doran, Tyler L. Kelly, Adriana Salerno, Stephen Sperber, John Voight 和 Ursula Whitcher, 替代镜像卡拉比-雅乌族的Zeta函数, Israel J. Math. **228** (2018), no. 2, 665-705, DOI 10.1007/s11856-018-1783-0. MR3874856

- [DKSSVW20] Charles F. Doran, Tyler L. Kelly, Adriana Salerno, Steven Sperber, John Voight 和 Ursula Whitcher, 对称K3铅笔的超几何分解, Res. Math. Sci. **7** (2020), no. 2, Paper No. 7, 81, DOI 10.1007/s40687-020-00208-3. MR4078177

- [Dwo69] B. Dwork, p-进循环, Inst. Hautes Études Sci. Publ. Math. **37** (1969), 27-115. MR294346

- [ES08] N. D. Elkies 和 M. Schütt, 高Picard秩的K3族, 未发表的笔记, 2008. http://www2.math.uni-hamburg.de/schuett/K3-fam.pdf

- [FJR13] Huijun Fan, Tyler Jarvis 和 Yongbin Ruan, Witten方程、镜像对称与量子奇异性理论, Ann. of Math. (2) **178** (2013), no. 1, 1-106, DOI 10.4007/annals.2013.178.1.1. MR3178111

- [Gäh13] Swantje Gährs, 可逆多项式特殊一参数族的Picard-Fuchs方程, K3表面与卡拉比-雅乌三重体的算术与几何, Fields Inst. Commun., vol. 67, Springer, New York, 2013, pp. 285-310, DOI 10.1007/978-1-4614-4603-7_9. MR3156419

- [GPR92] B. R. Greene, M. R. Plesser 和 S.-S. Roan, 镜像流形的新构造，远离Fermat点探测模量空间, 镜像流形论文集, Int. Press, Hong Kong, 1992, pp. 408-448. MR1191435

- [Gre87] John Ems, 有限域上的超几何函数, Trans. Amer. Math. Soc. **301** (1987), no. 1, 77-101. DOI 10.2307/2000829. MR879564

- [HLYY18] A. Huang, B. Lian, S.-T. Yau 和 C. Yu, Hesse-Witt矩阵、单位根与积分, arXiv:1801.01189 (2018).

- [Igu58] Jun-ichi Igusa, 素判别数确定四元数的类数, Proc. Nat. Acad. Sci. U.S.A. **44** (1958), 312-314. DOI 10.1073/pnas.44.4.312. MR98728

- [Kad04] S. Kadir, 卡拉比-雅乌流形的算术与镜像对称, D.Phil. 论文, Univ. of Oxford, 2004. arXiv: hep-th/0409202

- [Kad06] Shabnam Kadir, 2参数卡拉比-雅乌流形族的算术镜像对称, 镜像对称. V, AMS/IP Stud. Adv. Math., vol. 38, Amer. Math. Soc., Providence, RI, 2006, pp. 35-86. MR2289341

- [Kat90] Nicholas M. Katz, 指数和与微分方程, Annals of Mathematics Studies, vol. 124, Princeton University Press, Princeton, NJ, 1990. MR1081536

- [Kel13] Tyler L. Kelly, 通过Shioda映射的Berglund-Hübsch-Krawitz镜像, Adv. Theor. Math. Phys. **17** (2013), no. 6, 1425-1449. MR3262528

- [Klo07] Remke Kloosterman, Fermat超曲面单项式变形的Zeta函数, Algebra Number Theory **1** (2007), no. 4, 421-450. DOI 10.2140/ant.2007.1.421. MR2368956

- [Klo18] Remke Kloosterman, Delsarte超曲面单项式变形的Zeta函数, SIGMA Symmetry Integrability Geom. Methods Appl. **13** (2017), Paper No. 087, 22. DOI 10.3842/SIGMA.2017.087. MR3730376

- [KS92] Maximillian Kreuzer 和 Harald Skarke, 关于准齐次函数的分类, Comm. Math. Phys. **150** (1992), no. 1, 137-147. MR1188500

- [MW16] C. Magyar 和 U. Whitcher, 强算术镜像对称与托里克同质性, Proceedings of the AMS Special Session on Higher Genus Curves and Fibrations of Higher Genus Curves in Mathematical Physics and Arithmetic Geometry, 117-129, Contemp. Math. **703**, Amer. Math. Soc., Providence, RI, 2018. MR3782804

- [McC13] Daniel McCarthy, 椭圆曲线的Frobenius迹与p-伽马函数, Pacific J. Math. **261** (2013), no. 1, 219-236. DOI 10.2140/pjm.2013.261.219. MR3037565

- [Miy15] Kazuaki Miyazaki, 某些超曲面的单项式变形与两个超几何函数, Int. J. Number Theory **11** (2015), no. 8, 2405-2430. DOI 10.1142/S1793042115501122. MR33420753

- [Nas17] B. Naskrecki, 关于某个重2秩3的超几何动机, arXiv:1702.07738 (2017).

- [PT15] Rachel Pries 和 Junxue Yu, 光滑射影超曲面点计数变形方法的改进, Found. Comput. Math. **15** (2015), no. 6, 1413-1464. DOI 10.1007/s10208-014-9242-8. MR3413626

- [Per13] Andrija Peruničić, Berglund-Hübsch对偶的算术方面, ProQuest LLC, Ann Arbor, MI, 2013. 博士论文-Brandeis University. MR3192946

- [Shi86] Tetsuji Shioda, 某些代数表面Picard数计算的显式算法, Amer. J. Math. **108** (1986), no. 2, 415-432. DOI 10.2307/2374678. MR833362

- [Wan06] Daqing Wan, Zeta函数的镜像对称, 镜像对称. V, AMS/IP Stud. Adv. Math., vol. 38, Amer. Math. Soc., Providence, RI, 2006, pp. 159-184. 附有C. Douglas Haessig的附录. MR2282960

# 量子勒夫谢茨主题的变体

Honglu Fan 和 Yuan-Pin Lee

### 摘要

在我们之前发表于《几何与拓扑》23卷（2019年）的配套文章中，我们勾勒了主要结果的一些变体。特别是，

- 之前工作中的递归（我们将其诠释为量子勒夫谢茨）已用给文塔尔的量子化形式主义重新表述，或者等价地，表述为有限多图的求和；
- 给出了用于定点局部化的辅助空间（主空间）的修正品种，从而导致不同（外观）的递归；
- 这一思想圈的应用被用来推导（表面上看）新的格罗莫夫-惯不变量关系。

## 0. 引言

建立量子勒夫谢茨超平面定理（QLHT）是格罗莫夫-惯不变量理论（简称GW理论）中的一个重要问题。

人们经常会遇到超曲面或完全交集上的枚举问题，而其环境空间对应的枚举问题要简单得多。

P4中的著名五重三重体就是一个这样的例子，其中P4的GW不变量已由A. 给文塔尔在[11]中完全确定。

从函子性角度来看，QLHT和量子勒雷-希尔希是研究GW理论函子性的两大支柱[15, 17]。

托里克纤维化的量子勒雷-希尔希在零属[2, 16]和高属[8]已被建立。

然而，高属的量子勒夫谢茨仅以非常有限的形式可用。

对于卡拉比-雅乌三重体，已有多种方法，其中大多数都特别关注P4的五重超曲面。

在1属方面，除了[19, 21]之外还有其他工作。

在高属方面，H.-L. Chang、S. Guo、J. Li、W.-P. Li和C.-C. Liu在[3–6]中开创了一种正在进行的混合旋量P场方法。

S. Guo、F. Janda和Y. Ruan在[12, 13]中提出了一种新方法，该方法通过环境空间P4的扭转不变量加上某些“有效不变量”（对于固定属而言是有限的）来确定五重三重体的高属不变量。

在同一文中，作者们使用此方法在2属中证明了BCOV全纯异常猜想[1]，我们期望该方法能推广到高属。

然而，在卡拉比-雅乌三重体之外，直到我们之前的工作之前，都没有QLHT的提议。





本文的目的是放大[9]中提出的几点。因此，这是一篇配套文章，并将默示地假设读者熟悉前一篇论文。在前一篇论文中，我们推导了一个递推关系，它计算丰富超曲面的GW不变量，用环境空间的（扭曲）GW不变量和每个属的有限个“初始数据”来表示。初始数据是超曲面上低次数的有限个GW不变量。在本文中，我们将在Givental量化形式主义[10, 11]的框架内重新诠释这个递推关系。通过量化形式主义，对于每个固定属，递推可以写成有限超图的求和。当所讨论的超曲面是卡拉比-雅乌三重时，这种诠释会简化，但它适用于一般情况。这种方法的另一个特点是其灵活性，允许在计算超曲面的GW不变量时插入原始类（参见注释1.2）。这在第1节中有所概述。

第二点是利用相同的技术（主空间上的定位）来探索相关但不同的递推的多种形式。通过使用不同的主空间，我们得到了不同的递推。在第2.1节中，超曲面的GW理论与环境空间的不同扭曲理论相关联。在第2.2节中，五次曲线的原始主空间通过K等价（crepant变换）被修改为一个轨道主空间，其中一个固定点变成了轨道点\(B\mu_5\)。因此，五次曲线的GW理论与\(B\mu_5\)的轨道理论递归相关联。

在第3节中，我们换个角度，考虑超曲面具有平凡GW理论的情况。上述关系因此变成了环境空间的GW不变量之间的关系。例如，当环境空间是法诺三重且超曲面是表示正则除子的K3表面时，这成立。我们在此情况下写下了一些示例方程，并希望将来回到这些类型方程的应用。

## 1. 生成函数和有限图中的量子Lefschetz定理

本节的目的是用生成函数重新表述[9]中的一些结果。我们假设读者熟悉[9]。在可能的情况下，我们遵循[9]和[8, 18]中的记号。

### 1.1. Givental量化形式主义中的递推

回顾[9]中的设置。令\(D \subset X\)为光滑射影品种\(X\)中的光滑超曲面，并令

\(\mathfrak{X} = Bl_{D \times \{0\}} X \times P^1\)

为与\((X, D)\)相关的“主空间”。存在一个双理性态射\(\mathfrak{X} \to X \times P^1\)，它可以与投影到\(X\)和\(P^1\)复合。我们用\(p: \mathfrak{X} \to X\)表示第一个复合，用\(\pi: \mathfrak{X} \to P^1\)表示第二个复合。纤维

\(\mathfrak{X}_0 := \pi^{-1}(\{0\}) \cong X \cup_D P_D(0 \oplus O(D))\)

是\(X\)和\(P_D(0 \oplus O(D))\)的并集。这两个部分沿着超曲面\(D \subset X\)和截面

\(D \cong P_D(O(D)) \subset P_D(0 \oplus O(D)).\)

横向粘合。如[9]中，我们使用以下记号

- \(\mathfrak{X}_\infty := \pi^{-1}(\{\infty\}) \cong X;\)
- \(X_0\)是\(\mathfrak{X}_0\)的不可约分量，与\(X\)同构；
- \(D_0 := P_D(\mathcal{O}) \subset P_D(\mathcal{O} \oplus \mathcal{O}(D)) \subset \mathfrak{X}_0\).

赋予\(P^1\)一个\(\mathbb{C}^*\)作用，使其在\(T_0 P^1\)上具有权重\(-1\)。由于\(\mathfrak{X}\)是固定子集的爆破，在\(\mathfrak{X}\)上存在诱导的\(\mathbb{C}^*\)作用。这个作用在\(X\)上平凡作用，但对\(P^1\)纤维化\(P_D(\mathcal{O} \oplus \mathcal{O}(D))\)的纤维进行缩放。在这个\(\mathbb{C}^*\)作用下，固定子集为

- (a) \(D_0\)，(b) \(X_0\)，(c) \(X_\infty\)。

同样，如[9]中，当\(\mathbb{C}^*\)通过“正”缩放作用于\(E\)的纤维上，将向量\(v\)发送到\(\lambda v\)时，我们用\(E^+\)表示等变丛，并使用记号\(\langle \dots \rangle_{g,n,\beta}^{X,E^+}\)表示相应的等变扭曲不变量。类似地，\(\langle \dots \rangle_{g,n,\beta}^{X,E^-}\)表示具有逆缩放作用\(v \to \lambda^{-1} v\)的不变量。一般来说，如果不需要这些区分，\(\langle \dots \rangle_{g,n,\beta}^X\)将表示一般扭曲不变量。

令\(\{e_\mu\}\)为\(H(X)\)的一组基。\(X\)的等变全代孕势表示为

$$\mathcal{D}_{e_0}^X(t) = \exp \left( \sum_{g=0}^\infty \hbar^{g-1} F_g^X(t) \right),$$

其中

$$(1.1) \quad F_g^X(t) = \sum_{\beta} \sum_{n=0}^\infty \frac{q^\beta \langle t, \dots, t \rangle_{g,n,\beta}^X}{n!}, \quad t := \sum_{k,\mu} t_\mu^k e_\mu \psi^k.$$

我们注意到对\(n\)的求和包括\(n=0\)。根据[8, 10, 11]的结果，我们有

$$(1.2) \quad \mathcal{D}_{e_0}^X = \widehat{M}^* (\mathcal{D}^{D_0 X_0} \mathcal{D}^{X_\infty}),$$

其中\(\widehat{M}\)是来自二次哈密顿量量化[10, 14]的算子，类似于[8, Theorem 1.4]中的算子。注意，这里我们的\(\mathbb{C}^*\)作用的一维轨道不是孤立的，但它们不依赖于任何参数，类似于[8]中的情况。因此，那里的公式无需任何修改即可成立。我们不需要知道\(\widehat{M}^X\)的确切公式。我们需要知道的是，\(\widehat{M}^X\)是几个算子的乘积，其中最重要的是\(\widehat{R}\)

$$(1.3) \quad \widehat{R} = \exp \left( \frac{\hbar}{2} \sum_{\mu_1, \mu_2} \sum_{k_1, k_2} \Delta_{k_1 k_2}^{\mu_1 \mu_2} \frac{\partial}{\partial t_1^{k_1}} \frac{\partial}{\partial t_2^{k_2}} \right),$$

其中\(\Delta\)可以从属零不变量的某些生成函数中得到，或者等价地，是Dubrovin连接的基本解。当\(\widehat{R}\)作用于\(\mathcal{D} = \exp F\)的乘积时，它可以由超图组织，其中\(\Delta\)计算边因子，\(\partial_{k_1}^{k_1} \partial_{k_2}^{k_2}\)连接两个（不一定不同）超顶点，两个微分作用在这些顶点上。有关更多细节，请参见[8]中的方程(17)和[18]的第二部分。

方程(1.2)中隐含了对NE(X)和H(X)的依赖。存在一个自然映射

$$(\iota_{D_0})_* : \text{NE}(D) \to \text{NE}(\mathfrak{X}),$$

其中\(\iota_{D_0} : D_0 \to \mathfrak{X}\)是固定分量的嵌入。令\(H(D)_X\)为从\(H(X)\)拉回的\(H(D)\)的子群。存在一个自然提升

$$H(D)_X \hookrightarrow H(\mathfrak{X}),$$

通过将X中的类拉回到X。分别用\(\text{NE}(X)_D\)和\(H(X)_D\)表示它们的像。现在令\(\{T_k\}\)为\(H(X)_D\)的一组基。滥用记号，相同的符号\(\beta_D\)和\(t_D := \sum_{j,k} t^k_j T^k_j\)将用于类及其在上述映射下的像。我们现在将X上的GW理论的变量从\(\text{NE}(X)\)限制到\(\text{NE}(D)\)（用于Novikov变量\(q^{\beta_D}\)）和\(H(X)\)限制到\(H(D)\)（用于\(t_D\)）。令\(\mathcal{D}^{X_\infty, q^+}\)为\(X_\infty\)的全代孕势，由\(Q\)扭曲，具有权重为1的纤维wise \(\mathbb{C}^*\)作用。

### 提议1.1. 在限制\(t = t_D\)和\(q^\beta = q^\beta_D\)下，我们有

(1.4) \(\mathcal{D}^{\mathfrak{X}}_{\mathfrak{q}} = \widehat{M} (\mathcal{D}^D \mathcal{D}^{X_0}) \mathcal{D}^{X_\infty, \mathfrak{q}^+, \mathfrak{q}^+},\)

其中\(\widehat{M}\)仅作用于前两个D，最后一个因子是由平凡丛的欧勒类扭曲的代孕势。

证明。这源自(1.2)。唯一的区别是单个因子\(\mathcal{D}^{X_\infty, q^+}\)，算子\(\widehat{M}\)不作用于它。如[9, § 2.3]中，曲线类的限制意味着不会有连接\(X_\infty\)与\(X_0\)的曲线。因此，\(X_\infty\)的贡献本身就是一个作为扭曲不变量的单个因子。我们还注意到，由于[7]中的量子Riemann-Roch定理，存在一个（显式）算子\(\widehat{\Gamma}^{X_\infty}\)，使得

(1.5) \(\mathcal{D}^{X_\infty, \mathfrak{q}^+, \mathfrak{q}^+} = (\widehat{\Gamma}^{X_\infty})^{-1} \mathcal{D}^{X_\infty},\)

其中\(\Gamma\)依赖于扭曲数据。类似地，(1.5)适用于D和\(X_0\)。\((\widehat{\Gamma}^{X_\infty})^{-1}\)是\(\widehat{M}^X\)的成分之一，也是唯一涉及\(X_\infty\)的成分。从\(\widehat{M}^X\)中移除\((\widehat{\Gamma}^{X_\infty})^{-1}\)，我们得到\(\widehat{M}\)仅作用于前两个因子。该过程还将\(\mathcal{D}^{X_\infty}\)带回到\(\mathcal{D}^{X_\infty, q^+}\)，正如定位公式所规定的那样。

[9]中的递推可以在此语境下表述如下：令

\(I := (\Omega)^{D}_{g,n,\beta_D}, \quad \Omega = \prod_i \prod_{k_i} T^{t_i}_{B_i, v_i^{k_i}}\)

为D上的所讨论GW不变量。也就是说，I是\(F^D_g(t_D)\)中\(q^{\beta_D} \prod t^{k_i}_{k_i}\)的系数，或者等价地，是\(\log \mathcal{D}^D\)中\(\hbar^{g-1} q^{\beta_D} \prod t^{k_i}_{k_i}\)的系数。如[9, Lemma 2.14]中所述，由于虚拟维度的差异

(1.6) \(\text{vdim}^{\mathfrak{X}}_{g,n,\beta_D} - \text{vdim}^{D}_{g,n,\beta_D} = 2 - 2g + (\beta_D, D)^X,\)

相应的GW不变量\((\Omega)^{D}_{g,n,\beta_D} = 0\)每当

(1.7) \(2 - 2g + (\beta_D, D)^X > 0.\)

因此，\(\mathcal{D}^{\mathfrak{X}}_{\mathfrak{q}}\)中\(\hbar^{g-1} q^\beta \prod t^{k_i}_{k_i}\)的系数消失。

消失性给出了(1.4)右边的一个方程。将X上所有（扭曲）不变量视为已知，该方程的主项正好是\((-1)^{1-g} - 2q^{2g-2}(\beta_D, D)I\)。也就是说，I可以用D和X上“较低阶”的不变量来表示，以X上的不变量为系数。由于X上的不变量可以用D上相等或较低阶的不变量来表示，这给出了一个递推。初始条件由(1.7)决定，当消失，或者等价地(1.7)中的不等式不再成立时。






### 备注 1.2 (关于原始类的插入)。

在提议 1.1 中，我们限制参数化插入 \( t \to t_D \)。当 \( t \) 是 \( H(X) \) 中的一般类时，方程 (1.4) 仍然成立，尽管在这种情况下度界 (1.7) 更为复杂。

由于我们的主要目标是获得 \( D \) 的 GW 不变量，限制 \( t = t_D \) 中缺失的插入类是 \( H^d(D) \) 中的原始类 \( H_{prim}(D) \)，其中 \( d = \dim_C(D) \)。回顾 \( \mathfrak{X} \) 是 \( X \times P^1 \) 的爆破。将例外除子记为 \( E \)，包含映射记为 \( \iota_E : E \to \mathfrak{X} \)。\( E \) 是 \( D \) 上的射影丛，并承认投影 \( \pi : E \to D \)。根据共体论的爆破公式，\( H^{d+2}(\mathfrak{X}) \) 由来自 \( H^d(E) \) 的推前像和来自 \( H^{d+2}(X \times P^1) \) 的拉回像生成。(1.4) 中 \( H_{prim}(D) \) 的一个便捷选择可以如下获得：

给定一组 \( \omega_i \in H_{prim}(D), 1 \le i \le m \)，考虑

\( \tilde{\omega}_i = (t_D)_* \pi^* \omega_i \)。

很容易看出 \( \tilde{\omega}_i|_{D_0} = -\lambda \omega_i \)。与上述分析类似，

(1.8) \(\langle \tilde{\omega}_1, \dots, \tilde{\omega}_m, t_D, \dots, t_D \rangle^X_{g,n,m+\beta_0} = (-\lambda)^m \langle \omega_1, \dots, \omega_m, t_D, \dots, t_D \rangle^D_{g,n+\beta_0} + \dots\)

这导致了一个修改后的度条件：(1.8) 的左边在以下情况下消失

(1.9) \( 2 - 2g + (\beta_D, D)X > m \)。

与之前一样，左边的消失产生一个关系。尽管度条件更差，但它提供了一种计算带有原始插入的 \( D \) 的 GW 不变量的方法，而 [4, 13] 中的方法迄今尚未做到。这些关系可以与 GW 不变量的单值不变性要求相结合。更详细的研究正在一个独立的项目中进行。

### 1.2. 作为除子 \( D \) 的卡拉比-雅乌三重。

当 \( D \) 是卡拉比-雅乌三重时，会出现简化，此时 \( n \) 点 GW 不变量可以从 \( n=0 \) GW 不变量（无插入）重构。属 \( g \) 中 \( n=0 \) 不变量的生成函数，称为属 \( g \) 分区函数，是 Novikov 变量 \( q \) 的函数，与 \( t \)（插入变量）无关。有关将 \( n \) 点生成函数与分区函数相关联的两个封闭公式，请参见 [9, § 1.3]。因此，\( \mathcal{D}^D(t_D) \) 完全由 \( \mathcal{D}^D(t_D=0) \) 决定，我们将为其确定一个简化形式的递推关系。

为简单起见，我们详细说明 \( D \subset X \) 是 \( P^4 \) 中的五重三重的情况，尽管所有讨论都可以毫无困难地推广到一般 CY3，尽管记号更为复杂。

由于 \( t_D=0 \)，\( F_g^D \) 仅依赖于 \( q^{\beta_D} \)。根据 (1.6) 以及 \(\text{vdim}^D = 0\) 这一事实，\( F_g^D(t_D=0,q) \) 是 \( q \) 的次数 \(\le \frac{2g-2}{5}\) 的多项式，记为 \( P_g(q) \)。由于 \( P_g(q) \) 的信息与我们在 [9, Theorem 1.1] 中的初始系数等价，在 CY3 的情况下，我们可以假设 \( \mathfrak{D}_X^\infty \) 是初始数据。因此，可以将提议 1.1 重述如下：

### 推论 1.3。

\(\left[ \overline{M(q)}(\mathcal{D}^D \mathcal{D}^\infty)_0 \right]_{t_D=0} = e^{\sum_{n=0}^\infty h^{n-1} P_g(q)} \left( \mathcal{D}^{X, \infty, +} \right)^{-1}.\)

请注意，在上述方程中，\( P_g \) 和 \( \mathcal{D}^X \) 是初始数据，该方程完全从初始数据确定 \( \mathcal{D}^D \)。

证明。根据 (1.5)，扭曲 GW 不变量的生成函数由未扭曲 GW 不变量的生成函数确定。推论 1.3 中方程左边的对数中 $q^d$ 的系数对于 \( D \) 具有单一最高阶项 \( \langle \rangle_{g,0,d} \)，带有非零常数系数。

### 备注 1.4。我们指出，算子 $\widehat{M(q)}$ 涉及对 $t$ 的微分，在 (1.3) 中记为 $\widehat{R}$。只有在微分之后才能设置 $t_D = 0$。因此，必须对 \( D \) 使用 \( n \neq 0 \) 点 GW 不变量。然而，如前所述，它们都由 0 点不变量显式确定。

其次，可以正式地将 (1.4) 重写为

\[
\mathcal{D}^D = (\mathcal{D}^{X_0})^{-1} \widehat{M}^{-1} \left( \mathcal{D}_{\mathbf{x}}^{\mathbf{x}} \left( \mathcal{D}^{X_\infty, \circ, +} \right)^{-1} \right).
\]

当限制于 $t_D = 0$ 的 CY3 情况时，$\mathcal{D}_{\mathbf{x}}^{\mathbf{x}}$ 显然需要使用超过 \(e^{\sum_{g=0}^{h-1} P_g(q)}\) 的输入，这是由于 $\widehat{M}$ 中的微分产生的额外插入。然而，$\widehat{M}$ 中的微分在 $q$ 中带有一个度，而表面上的额外信息实际上位于较低阶，并且通过归纳法，已由 (1.4) 确定。

### 1.3. 关于超图的备注。

在一系列论文 [10, 11] 中，A. Givental 通过定位技术设计了对 _超图_ 的求和。最初针对托鲁斯定点孤立的情况阐述，这已被扩展到更一般的情况，例如 [8]，我们将遵循该情况。另请参见 [14, 18]。

根据 Givental 将定位组织为超图贡献的方式，每个属只有 *有限* 数量的超图。上述关系可以用有限超图来表达。这些超图是 $\overline{M}_{g,0}$ 中层的对偶图的装饰图。装饰为每个超顶点分配一个定点集的连通分量，托鲁斯定点曲线映射到该分量。超边由 $\widehat{R}$ 作用于 $\mathcal{D}^D$ 和 $\mathcal{D}^X$ 的乘积而创建。$\widehat{R}$ 是 (1.3) 中二次导数的指数函数，且 $\mathcal{D}^X = \exp F^X$ 这一事实通过 Wick 公式创建超图。这里，我们使用 $Y$ 来指代与上下文 ($X, D$) 无关的一般品种。每个 $\hbar$ 次幂中超图的有限性（考虑属）与定义域曲线是连通的事实有关。我们非常简要地勾勒这些图。感兴趣的读者可查阅 [8, 10, 11, 18]。

在等变设置中，如我们现在所处的，可以用定点定位来解释超图。为简单起见，假设 $g \ge 2$。定点集可以用图来标记，顶点要么是节点，要么是映射到定点集 $Y^T$ 连通分量的不可约分量的连通并集。如果两个顶点相交，则一条边连接它们（不一定是不同的顶点）。（$\overline{M}_{g,n}(Y, \beta)$ 的定点集的贡献可以通过其在 $\text{st} : \overline{M}_{g,n}(Y, \beta) \to \overline{M}_{g,0}$ 下的像来索引。如果一个顶点稳定到稳定 $(g, 0)$ 曲线的不可约分量，则我们称其为 _超顶点_。映射到超顶点交点的（必然是属零的）顶点和边的树称为 _超边_。$^1$ 超图是由超顶点和超边组成的连通图，带有

$^1$ 这里我们的术语与 [8, 10, 11] 不同，并与 [18] 一致。我们在这里称之为顶点和边的内容，在那里被称为节点和腿，而超顶点和超边在那里被称为顶点和边。

第 \(i\) 个超顶点上的装饰 \((g_i, f_i)\)，其中 \(f_i\) 是与子曲线相关的定点集 \(Y^T\) 的连通分量，\(g_i\) 是其归一化的属。

很容易看出，对于每个固定属 \(g$，只有有限数量的超图。\(\overline{M}_{g,0}$ 只有有限数量的对偶稳定图，装饰的可能性也是有限的。例如，在我们的情况中，有三个（单顶点）超图，没有超边，分别对应三个定点集的连通分量 \(D_0, X_0, X_\infty$。当超边的数量非零时，由于曲线类的约束，超顶点必须与 \(D_0$ 或 \(X_0$ 相关联。

因此，前几小节中的递推关系也可以表述为与每个属只有有限数量图相关的关系，如 [12, 13] 中所示，或如 Chang, Guo, Li 在 [3, 4] 中的工作所示。

### 备注 1.5。我们指出，Givental 的量化可以推广到无等变理论的半单态情况。这是半单态理论的 Givental–Teleman 分类。参见 [11, 20]。

## 2. 主空间的修改

在本节中，我们描述了原始主空间 \(\mathfrak{X}$ 的几个修改，以及因此产生的不同递推关系。尽管不清楚这些新递推是否更容易“求解”，但它们引入了其他类型的（扭曲、轨道）不变量，并且可能本身就具有兴趣。

### 2.1. 超曲面和其他扭曲理论。

选择 \(X$ 上的线丛 \(L$。我们不爆破 \(X \times P^1$，而是考虑一个 \(P^1$-丛 \(\mathcal{P}_L = P_X(0 \oplus L)$。有两个截面：\((\mathcal{P}_L)_0$ 和 \((\mathcal{P}_L)_\infty$，两者都同构于 \(X$，其法丛分别为 \(L$ 和 \(L^\vee$。将 \((\mathcal{P}_L)_0$ 中的超曲面记为 \(D_0$。定义

\(\mathfrak{X}(L) = \text{Bl}_{D_0} P_L\)

\(P_L$ 上有一个 \(\mathbb{C}^*$ 作用，它诱导了 \(\mathfrak{X}(L)$ 上的一个作用。与之前一样，将 \((\mathcal{P}_L)_0$ 和 \((\mathcal{P}_L)_\infty$ 的严格变换分别记为 \(X_0$ 和 \(X_\infty$。在例外位置中，还有另一个与 \(D$ 同构的定点集的连通分量。稍微滥用记号，将其记为 \(D_0$。总之，诱导的 \(\mathbb{C}^*$ 作用下的定点集再次是，

- (a) \(D_0$，(b) \(X_0$，(c) \(X_\infty$。

区别来自它们的法丛。人们可以识别出

- (1) \(N_{D_0/\mathfrak{X}(L)} \cong L \oplus \mathcal{O}_D(D) \otimes L^\vee$，
- (2) \(N_{X_0/\mathfrak{X}(L)} \cong \mathcal{O}_D(-D) \otimes L$，
- (3) \(N_{X_\infty/\mathfrak{X}(L)} \cong L^\vee$。

当 \(L$ 是平凡线丛时，我们恢复了之前的构造。

考虑一个曲线类 \(\beta \in \text{NE}(\mathfrak{X}(L))$，它位于子群 \(\text{NE}(D_0) \hookrightarrow \text{NE}(\mathfrak{X}(L))$ 中。如果满足以下条件，属 \(g$ 且曲线类为 \(\beta$ 的 GW 不变量可以由较低项递归确定：

(2.1) \(\text{vdim}(\overline{M}_{g,n}(\mathfrak{X}(L),\beta)) > \text{vdim}(\overline{M}_{g,n}(D_0,\beta))$。

这在 [9, Section 2.3] 中有所解释。简言之，对于一组插入（来自 \(X$ 的限制），其度之和为 \(\text{vdim}(\overline{M}_{g,n}(D_0,\beta))$，我们总可以在中找到一个提升



$\mathfrak{X}$. 将提升与 $[\overline{M}_{g,n}(\mathfrak{X}(\mathcal{L}), \beta)]^{vir}$ 积分时，积分因维数原因消失。方程 (2.1) 成立于

(2.2) $\int_\beta (c_1(L) + c_1(\mathcal{O}_D(D) \otimes L^\vee)) = \int_\beta c_1(D) > 2(g - 1),$

其中 $\beta$ 被视为 $D_0$ 上的曲线类。因此，我们得出结论：度量条件在修正下不变。然而，递推关系现在使用 $X$ 的不同扭曲不变量。

### 示例 2.1.
当 $X = P^4$，$D$ 为光滑五次超曲面且 $L = \mathcal{O}(1)$ 时，我们得出结论：度数 $d > (2g - 2)/5$ 的五次不变量可由 $P^4$ 经 $\mathcal{O}(-4)$ 和 $\mathcal{O}(-1)$ 扭曲的不变量加上一些较低度的五次不变量递归确定，而“原始”主空间具有与 $P^4$ 经 $\mathcal{O}$ 和 $\mathcal{O}(-5)$ 扭曲的不变量相关的五次不变量。

### 2.2. 五次三重体与 Hurwitz-Hodge 积分.

在本小节中，目前仅适用于存在斜缩 $\pi : \mathfrak{X} \to \overline{\mathfrak{X}}$ 的情况，使得 $X_0 \subset \mathfrak{X}$ 收缩到具有商奇点的一点。也就是说，$\mathfrak{X}$ 与轨道体斜消解 $\overline{\mathfrak{X}} \to \overline{\mathfrak{X}}$ 之间存在 $K$-等价，即斜变换。滥用符号，如文献中通常所做，我们将 $\overline{\mathfrak{X}}$ 与 $\overline{\mathfrak{X}}$ 识别。这是 $P^4$ 内五次三重体的情况，如我们将解释。第一作者与 Longting Wu 的正在进行的项目继续进一步发展。

构造可以从 $X$ 为 $P^4$ 且 $D$ 为五次超曲面时到法范锥的变形 $\mathfrak{X}$ 开始。在此情况下，$X_0 \cong P^4$ 且 $X_{0,\infty}/X = \mathcal{O}_{P^4}(-5)$。因此，局部地（事实上，扎里斯基局部地），$X_0$ 是局部 $P^4$。设 $U$ 为 $X_0$ 的扎里斯基邻域，同构于 $\mathcal{O}(-5)$ 的全空间。众所周知，$\mathcal{O}(-5)$ 是光滑 Deligne-Mumford 堆栈 $[\mathbb{C}^5/\mu_5]$ 的斜消解。特别是，

$U \setminus X_0 \cong [\mathbb{C}^5/\mu_5] \setminus [pt/\mu_5].$

因此，存在一个收缩

$\pi : \mathfrak{X} \to \overline{\mathfrak{X}},$

其中 $X_0$ 被收缩到 $[pt/\mu_5]$。更具体地说，我们在这里所做的只是用 $[\mathbb{C}^5/\mu_5]$ 替换 $U$。

或者，可以按如下方式描述 $\overline{\mathfrak{X}}$。考虑加权射影空间 $P(5,1,1,1,1,1)$。$P^4$ 以如下方式嵌入其中：

$P^4 \cong P(1,1,1,1,1) \subset P(5,1,1,1,1,1).$

可以检查该 $P^4$ 的法丛为 $\mathcal{O}(5)$。考虑五次超曲面 $Q \subset P^4$。$Q$ 在 $P(5,1,1,1,1,1)$ 内的法丛现在为 $\mathcal{O}(5) \oplus \mathcal{O}(5)$。我们声称

$\overline{\mathfrak{X}} \cong Bl_Q P(5,1,1,1,1,1).$

唯一的 $[pt/\mu_5]$ 对应于 $\overline{\mathfrak{X}}$ 中的堆栈点，$P^4$ 的严格变换对应于 $X_\infty$。例外除算子同构于 $Q \times P^1$，并在五次三重体处与 $X_\infty$ 相交。这样的 $Q \times P^1$ 也出现在 $\mathfrak{X}$ 中，作为连接 $Q_0$ 和 $X_\infty$ 的条带。因此，不与 $X_\infty$ 相交的另一端对应于 $\overline{\mathfrak{X}}$ 的 $Q_0$。严格的识别留给读者。

### 注释 2.2.
事实上，可以将 \(\mathfrak{X}\) 和 \(\overline{\mathfrak{X}}\) 都实现为在 \(\mathbb{C}^n\) 上关于 \((\mathbb{C}^*)^2\) 的某个作用下的 GIT 商的不变超曲面。斜缩 \(\mathfrak{X} \to \overline{\mathfrak{X}}\) 是稳定性条件变化的结果。\(\overline{\mathfrak{X}}\) 的 GIT 相位出现在我们与 M. Shoemaker 的另一个项目中的一次启发性讨论中。

在 \(\overline{\mathfrak{X}}\) 上，存在从 \(\mathfrak{X}\) 继承的 \(C^*\) 作用。不动点轨迹为 \(Q_0, [\mathfrak{pt}/\mu_5]\) 和 \(X_\infty\)。注意，在 \(\mathfrak{X}\) 的双理性收缩下，$Q_0$ 的一个邻域保持不变。因此，我们可以同样选择曲线类 \(\beta_0 \in \text{NE}(Q_0) \subset \text{NE}(\overline{\mathfrak{X}})\) 并应用定位。设 $d$ 为 $\beta_Q$ 在 $P^4$ 中作为曲线类的度数。在相同的界 $d > (2g - 2)/5$ 下，$Q$ 的不变量可以由 \((\mathbb{C}^5/\mu_5)\) 的 GW 不变量递归确定（\(\mathbb{C}^*$ 作用权重为 \((1, 1, 1, 1, 1)\)）。整个过程与 [9] 完全平行，\(X_\infty\) 的不变量将由于虚拟维数原因而消失。

## 3. 环境空间 \(X\) 的新关系

到目前为止，该技术已被用于寻找超曲面的关系，假设环境空间的数据已知。现在我们颠倒这一思路，表明我们的构造也可在某些有利条件下用于寻找环境空间的关系。这些有利条件的设计旨在使 \(D\) 的 GW 不变量不进入递推关系。本节将展示两个示例。

两个示例使用与之前相同的设置。考虑光滑对 \((X, D)\) 到法范锥的变形，且相同的 \(\mathbb{C}^*\)-作用具有不动点轨迹 \(D_0, X_0, X_\infty\)。然而，曲线类 \(\beta\) 不再来自 \(D_0\)。我们的策略是选择条件，这些条件可能忽略 \((X, D)$ 的几何或曲线类 \(\beta$ 上的数值条件，使得 \(D_0$ 上的 GW 不变量不会出现在递推关系中。

## 3.1. 添加纤维类

设 \(f \in \text{NE}(\mathfrak{X})\) 为例外除算子 \(D_0\) 和 $X_0$ 上纤维对应的曲线类。选择曲线类 $\beta_X \in \text{NE}(X_0) \subset \text{NE}(\mathfrak{X})$。假设 $\alpha_1, \dots, \alpha_n \in H^*(\mathfrak{X})$ 为插入。由于我们只关心 $X_0$ 上的关系，定位于 $\overline{M}_{g,n}(\mathfrak{X}, \beta_X + kf)$ 当

\(\sum_{i=1}^n \deg(\alpha_i) < (1-g)(\dim(X)-2) + \int_{D_0} c_1(\mathcal{O}(-D)) + k + n.\)

时产生一个关系。

由于我们不希望涉及 $D_0$ 上的不变量，必须满足某些条件。例如，如果 $\beta_X + kf$ 与在 $D_0$ 中具有不可约分量的连通曲线在数值上不等价，则可以得到一个关系。如果 $(X, D) = (P^4, \text{五次})$，则当 $k \le 4$ 时是这种情况。) 我们注意到这是一个非常强的条件，限制了我们方法的应用。

### 示例 3.1.
我们试图在以下特殊情况下给出一个完整且自包含的陈述。设 \(X\) 为光滑品种，$D$ 为除算子，使得对任何非零 \(\gamma \in \text{NE}(X)$ 都有 \((\gamma, D) > 1$。固定非零 \(\beta_X \in \text{NE}(X)$，使得

\((\beta_X, c_1(TX) - D) + 1 > 0.\)

设 \(N = \dim(X)$。在扭曲 GW 理论中，我们在扭曲丛上赋予权重-1 的纤维式 \(\mathbb{C}^*$-作用。设 \(\lambda$ 为等变参数。

### 提议 3.2.

(1) \( (D$ 不一定有效) 在上述条件下，我们有 \(\langle \frac{1}{\lambda - D - \psi} \rangle^{X, O(-D)}_{1, 1, \beta_X} = - \frac{1}{24\lambda^2} \langle \lambda \frac{D \cdot c_{N-1}(TX)}{\lambda - D - \psi} \rangle^{X, O(-D)}_{0, 1, \beta_X} - \frac{1}{24\lambda} \langle \frac{c_{N-1}(TX)}{\lambda - D - \psi} \rangle^{X, O(-D)}_{0, 1, \beta_X} .\)

(2) \( 设 \(D$ 为光滑有效除算子；在上述条件下，我们有 \(\langle \frac{D}{\lambda - D - \psi} \rangle^{X, O(-D)}_{1, 1, \beta_X} = - \frac{1}{24\lambda} \langle \lambda \frac{D \cdot c_{N-1}(TX)}{\lambda - D - \psi} \rangle^{X, O(-D)}_{0, 1, \beta_X} - \frac{1}{24} \langle \frac{D \cdot c_{N-1}(TX)}{\lambda - D - \psi} \rangle^{X, O(-D)}_{0, 1, \beta_X} .\)

关系 (2) 在上述设置中使用 \(k=1$ 推导。我们注意到，关系 (1) 然而是通过直接在 \(P_X(\mathcal{O} \oplus \mathcal{O}(D))$ 上定位推导的，因此与我们的讨论没有直接关系。我们将其作为与 (2) 的比较包含在内。

### 3.2. 具有平凡 GW 理论的超曲面

设 \(X$ 为 \(-K_X$ 无基点的 Fano 三重体。如果我们选择 \(D$ 为 \(|-K_X|$ 的光滑元素，则根据附加公式它是 K3 表面，因此除了某些度 0 不变量外，其 GW 不变量消失。原则上，如果选择 \(\beta = \beta_X + kf \in NE(\mathfrak{X})$（\(\beta_X, f$ 如第 3.1 节）和插入 \(\alpha_1, \dots, \alpha_n \in H^*(\mathfrak{X})$ 满足

\( \sum_{i=1}^n \deg(\alpha_i) < (1-g) + k + n. \)

则可以在 \(X$ 上产生关系。

由于它独立于 \(\gamma$ 且 \(k$ 可以任意大，这不是一个非常严格的约束。例如，以下示例关系对所有反正规除算子无基点的 Fano 三重体的 GW 不变量成立。

### 提议 3.3.

如果 \(X$ 是具有无基点反正规除算子的 Fano 三重体且 \(\beta_X \in NE(X)$ 是非零曲线类，则以下关系在没有任何额外条件下成立。

\( \langle \frac{-K_X}{\lambda + K_X - \psi} \rangle^{X, O(K_X)}_{1, 1, \beta_X} = - \frac{1}{24\lambda} \langle \frac{-K_X \cdot c_2(TX)}{\lambda + K_X - \psi} \rangle^{X, O(K_X)}_{0, 1, \beta_X} - \frac{1}{24} \langle \frac{K_X^2}{\lambda + K_X - \psi} \rangle^{X, O(K_X)}_{0, 1, \beta_X} .\)

对于任何 Fano 三重体，可能有更多此类方程。我们希望将来能报告这些方程的一些有趣应用。

## 致谢

我们感谢 T. Jarvis、N. Priddis 和 Y. Ruan，即 Snowbird 会议和学校的组织者，感谢他们受邀参加会议并提交文章以收录于论文集。部分工作是在两位作者均在 Snowbird 期间完成的。我们还感谢 M. Shoemaker 的启发性讨论。

## 参考文献

- [1] M. Bershadsky, S. Cecotti, H. Ooguri, and C. Vafa, Kodaira-Spencer theory of gravity and exact results for quantum string amplitudes, Comm. Math. Phys. **165** (1994), no. 2, 311-427. MR1301851
- [2] Jeffrey Steven Brown, Gromov-Witten invariants of toric fibrations, ProQuest LLC, Ann Arbor, MI, 2010. Thesis (Ph.D.)-University of California, Berkeley. MR2941530
- [3] H.-L. Chang, S. Guo, and J. Li, BCov's Feynman rule of quintic 3-folds (2018). arXiv:1810.00394.




- [4] H.-L. Chang, S. Guo, 和 J. Li. 通过 NMSP 的五重三重形 Gromov-Witten 势的多项式结构 (2018). arXiv:1809.11055.

- [5] H.-L. Chang, S. Guo, W.-P. Li, 和 J. Zhou. 通过 MSP 局部化的五重三重形属一 GW 不变量 (2017). arXiv:1711.10118.

- [6] H.-L. Chang, J. Li, W.-P. Li, 和 C.-C. M. Liu. 五重 Calabi-Yau 流形的 GW 和 FJRW 不变量的有效理论 (2016). arXiv:1603.06184.

- [7] Tom Coates 和 Alexander Givental. 量子 Riemann-Roch、Lefschetz 和 Serre, Ann. of Math. (2) 165 (2007), no. 1, 15–53. DOI 10.4007/annals.2007.165.15. MR2276766

- [8] T. Coates, A. Givental, 和 H.-H. Tseng. 托里丛的 Virasoro 约束 (2015). arXiv:1508.06282.

- [9] Honglu Fan 和 Yuan-Pin Lee. 所有属中通向量子 Lefschetz 超平面定理，I. 23 (2019), no. 1, 493–512. DOI 10.2140/gt.2019.23.493. MR3921324

- [10] Alessio Corti, Givental. Gromov-Witten 不变量与二次哈密顿量的量化 (英文，附英文和俄文摘要). Mosc. Math. J. 1 (2001), no. 4, 551–568, 645. DOI 10.17323/1609-4514-2001-1-4-551-568. 献给 I. G. Petrovskii 诞辰 100 周年之际，以纪念他. MR1901075

- [11] Alexander B. Givental. 高属下的半单 Frobenius 结构. Internat. Math. Res. Notices 23 (2001), 1265–1286. DOI 10.1155/S1073792801000605. MR1886444

- [12] S. Guo, F. Janda, 和 Y. Ruan. 五重三重形属二 Gromov-Witten 不变量的镜像定理 (2017). arXiv:1709.07592.

- [13] S. Guo, F. Janda, 和 Y. Ruan. 五重超曲面高属 Gromov-Witten 不变量的量子 Lefschetz (2018). arXiv:1812.11908.

- [14] Y.-P. Lee. 公理化 Gromov-Witten 理论及其应用笔记. Algebraic geometry—Seattle 2005. Part 1, Proc. Sympos. Pure Math., vol. 80, Amer. Math. Soc., Providence, RI, 2009, pp. 309–323. DOI 10.1090/pspum/080.1/2483940. MR2483940

- [15] Y.-P. Lee, H.-W. Lin, 和 C.-L. Wang. Gromov-Witten 理论中的双理性变换与退化，由第一作者在 AMS 夏季研究所报告 (2015).

- [16] Yuan-Pin Lee, Hui-Wen Lin, 和 Chin-Lung Wang. 普通 flop 下量子环的不变性 II: 量子晶体型定理. Algebr. Geom. 3 (2016), no. 5, 615–653. DOI 10.14231/AG-2016-027. MR3564302

- [17] Yuan-Pin Lee, Hui-Wen Lin, 和 Chin-Lung Wang. 双理性映射与跃迁下的量子共环论, String-Math 2015, Proc. Sympos. Pure Math., vol. 96, Amer. Math. Soc., Providence, RI, 2017, pp. 149–168. MR3751817

- [18] Y.-P. Lee 和 R. Pandharipande. Frobenius 流形、Gromov-Witten 理论与 Virasoro 约束 (2004)，未完成的书可在 https://www.math.utah.edu/~ylee/research/ 上查阅.

- [19] Bumsig Kim 和 Hyunso Lho. 椭圆准映射不变量的镜像定理. Geom. Topol. 22 (2018), no. 3, 1459–1481. DOI 10.2140/gt.2018.22.1459. MR3780438

- [20] Bumsig Kim. 二维半单场论的结构. Invent. Math. 188 (2012), no. 3, 525–588. MR2917177

- [21] Aleksey Zinger. Calabi-Yau 超曲面的约化属 1 Gromov-Witten 不变量. J. Amer. Math. Soc. 22 (2009), no. 3, 691–737. DOI 10.1090/S0894-0347-08-00625-5. MR2505298

# Gromov-Witten 理论中的 Type II 极值跃迁

米荣晓

摘要. 本文是一篇关于在 Type II 极值跃迁下理解 Gromov-Witten 理论变化的最新进展的说明性论文。我们提出了一种使用量子 D-模块语言的猜想性框架，并在若干 Type II 极值跃迁的特定示例中对其进行了验证。

## 1. 引言

极值跃迁是一种拓扑手术，作为 Calabi-Yau 3-重形拓扑变化的基本构建块。本文的目的是从容地探讨 Gromov-Witten 理论中 Type II 极值跃迁的最新研究。

Gromov-Witten 理论起源于镜像对称，这是一种来自两种不同弦理论的物理对偶。在过去几十年中，镜像对称在数学界引起了广泛关注。研究镜像对称最引人入胜的原因可能是，它在两种相当不同的数学理论之间建立了一种高度非平凡的对应关系，分别称为 A-模型理论和 B-模型理论。A-模型理论涉及所谓的 Gromov-Witten 不变量，它们（虚拟地）计算光滑射影品种上的全纯曲线。计算 Gromov-Witten 不变量是几何和物理学中一个重要但具有挑战性的问题。然而，镜像对称允许通过求助于 B-模型理论来计算这些不变量，即在复杂几何中研究某个不同流形（称为镜像流形）上的某些周期积分。镜像对称预言了 Calabi-Yau 3-重形 X 及其镜像流形 X̂ 的存在，并对许多示例进行了证明，但能否证明镜像对称对所有 Calabi-Yau 3-重形都成立？

要回答这个问题，我们需要了解 Calabi-Yau 3-重形分类的一些知识。这是代数几何中的一个基本问题。然而，Batyrev 的一个构造揭示了 473,800,776 个 Calabi-Yau 3-重形族，这使得解决这个问题几乎不可能。20 世纪 90 年代一种非常流行的分类方案是将 Calabi-Yau 3-重形按手术进行分类。涉及两种手术：flop 和极值跃迁。Flop 是一种双理性手术，通常作为奇异品种的不同分辨率出现。已知任何双理性等价的 Calabi-Yau 3-重形都通过一系列 flop 连接。另一方面，极值跃迁是一种非双理性手术。一个有影响力的猜想（称为里德的幻想 [15]）断言，任何两个不同的 Calabi-Yau 3-重形双理性类通过极值跃迁连接。对该猜想的有力支持可以在 [1] 中找到，其中加权 P^4 中的 Calabi-Yau 3-重形示例确实通过极值跃迁连接。

为了将镜像对称扩展到更大类的 Calabi-Yau 3-重形，Li-Ruan [11] 发起了一个研究镜像对称在 Calabi-Yau 3-重形手术下行为的方案，他们还提出了镜像手术猜想，大致如下：从一对 Calabi-Yau 3-重形的镜像对 (X, X̌) 出发，如果另一个 Calabi-Yau 3-重形 Y 通过 flop/极值跃迁从 X 得到，那么猜想上存在一个逆 flop/极值跃迁，允许从 X̌ 得到镜像流形 Y̌。要实施这个方案，第一步是研究 flop 和极值跃迁下 Gromov-Witten 理论的变化。

在 flop 的情况下，Li-Ruan [11] 表明，两个 Calabi-Yau 3-重形之间的 flop 诱导了量子共环论环的等价性，直到扩展 Kähler 模空间中某些量子变量的适当解析延拓。量子共环论环可以被视为编码属零 Gromov-Witten 理论。因此，Li-Ruan 的结果表明，Gromov-Witten 理论在某种意义上在 flop 下是不变的。他们的结果也已由 Lee-Lin-Wang [7-9] 推广到更高维度。

与 flop 形成鲜明对比的是，极值跃迁下 Gromov-Witten 理论的变化非常复杂。这是因为极值跃迁涉及两种不同类型的操作：双理性收缩，随后是复杂平滑或其逆过程。由于上述图景中暗示的不对称性，人们不能指望 Gromov-Witten 理论在极值跃迁下是不变的。对于极值跃迁下 Gromov-Witten 理论的变化，可以证明什么样的陈述还不太清楚。在本文中，我们将探讨在 [13, 14] 中提出的一种猜想性框架，该框架在极值跃迁下关联两个量子 D-模块（参见第 3 节），然后我们将给出几个涉及 Calabi-Yau 3-重形的示例。

**本文计划。** 在第 2 节，我们将介绍极值跃迁的概念以及 Li-Ruan 关于锥跃迁的结果 [11]。在第 3 节，我们将简要介绍量子 D-模块的背景，并提出一种在极值跃迁下关联两个量子 D-模块的猜想性框架。在第 4 节，我们将给出两个涉及 Calabi-Yau 3-重形的示例，以验证第 3 节中的猜想性框架。在第 5 节，我们将作一些最后评论。

## 2. 极值跃迁与 Li-Ruan 定理

**定义 2.1.** 设 X 和 Y 为 C 上的光滑代数品种。从 X 到 Y（或从 Y 到 X）的过程称为极值跃迁，如果 Y 是通过应用双理性收缩 π : X → Y 然后进行平滑 Y ⇝ Y 得到的。




![](img/7f7c40051ee673381f85912431adc094_195_0.png)

### 示例 2.2. 下图给出了锥面跃迁的一个例子，

$\mathcal{O}_{\mathbb{P}^1}(-1) \oplus \mathcal{O}_{\mathbb{P}^1}(-1)$

![](img/7f7c40051ee673381f85912431adc094_195_1.png)

其中 $\overline{Y} := \{xw - yz = 0\} \subseteq \mathbb{C}^4$ 被称为锥面。态射 $\pi$ 是 $\mathbb{P}^1$ 的双有理收缩。确实，我们有

$\mathcal{O}_{\mathbb{P}^1}(-1) \oplus \mathcal{O}_{\mathbb{P}^1}(-1) = \left\{ (x, y, z, w), [p_0 : p_1]; \begin{pmatrix} x & y \\ p_0 & p_1 \end{pmatrix} = \begin{pmatrix} z & w \\ p_0 & p_1 \end{pmatrix} = 0 \right\} \subset \mathbb{C}^4 \times \mathbb{P}^1,$

并且 $\pi$ 由投影到第一个因子 $\mathbb{C}^4 \times \mathbb{P}^1 \to \mathbb{C}^4$ 诱导。另一方面，可以将 $\overline{Y}$ 视为 2×2 奇异复矩阵的集合。因此 $\overline{Y} \rightsquigarrow SL_2(\mathbb{C})$ 是一个平滑化。

### 注释. 在示例 2.2 中，$\mathcal{O}_{\mathbb{P}^1}(-1) \oplus \mathcal{O}_{\mathbb{P}^1}(-1)$ 在拓扑上是 $S^2$ 上的 $\mathbb{R}^4$-丛，而 $SL_2(\mathbb{C})$ 在拓扑上与 $T^*S^3$ 同胚。因此，锥面跃迁是从 $\mathbb{R}^4 \times S^2$ 到 $S^3 \times \mathbb{R}^3$ 的拓扑外科手术。

### 定义 2.3. 如果双有理收缩 $\pi : X \to \overline{Y}$ 在代数范畴中不能分解，则极值跃迁 $X \to \overline{Y} \rightsquigarrow Y$ 称为原始的。

根据 P.M.H. Wilson [16] 对双有理收缩的分类，原始极值跃迁有三种类型：

- 类型 I（小跃迁）：$\pi$ 收缩一组曲线的并集
- 类型 II：$\pi$ 将一个除子收缩到一个点
- 类型 III：$\pi$ 将一个除子收缩到一条曲线

在他们的开创性工作中，Li-Ruan [11] 研究了通过锥面跃迁相关的两个 Calabi-Yau 3-倍之间 Gromov-Witten 不变量的变化，其中被收缩曲线的法丛为 $\mathcal{O}_{\mathbb{P}^1}(-1) \oplus \mathcal{O}_{\mathbb{P}^1}(-1)$。他们的结果可以直接推广到 Calabi-Yau 3-倍之间所有类型 I 的极值跃迁，因为小跃迁可以形变为一组锥面跃迁，而 Gromov-Witten 不变量是形变不变量。

为了描述 Li-Ruan 的结果，我们首先需要固定符号。回顾，对于任何光滑射影品种 $X$ 和固定类 $\beta \in H_2(X, \mathbb{Q})$，存在一个模空间 $\overline{\mathcal{M}}_{g,n}(X, \beta)$，它参数化稳态射 $f : C \to X$ 的同构类，其中 $C$ 是带有 $n$ 个标记点的属 $g$ 节点曲线，且 $f_*[C] = \beta$。设 ev$_i$ 为第 $i$ 个评价映射，则对于 $\gamma_i \in H^*(X, \mathbb{Q})$，Gromov-Witten 不变量定义为积分

$\langle \gamma_1, \cdots, \gamma_n \rangle_{g,\beta}^X := \int_{[\overline{\mathcal{M}}_{g,n}(X, \beta)]^{vir}} \text{ev}_1^*\gamma_1 \cup \cdots \cup \text{ev}_n^*\gamma_n,$

其中 $[\overline{\mathcal{M}}_{g,n}(X, \beta)]^{vir}$ 是支持在 $H_{2d}(X, \mathbb{Q})$ 上的虚基本类，$d = \int_\beta c_1(X) + (\dim X - 3)(1 - g) + n$ 是虚维数。直观地，上述 Gromov-Witten 不变量可以解释为在 $X$ 上穿过由 $\gamma_i$ 确定的子流形的属 $g$ 节点曲线的计数。然而，Gromov-Witten 不变量通常是有理数。

当目标是一个 Calabi-Yau 3-倍 $X$，即 $c_1(X) = 0$ 且 $H^1(X, \mathcal{O}_X) = 0$ 时，$\overline{M}_{g,0}(X, \beta)$ 的虚维数为零。$X$ 的 Gromov-Witten 不变量可以归约为以下数值：

$N_{g,\beta}^X := \int_{[\overline{M}_{g,0}(X,\beta)]^{vir}} 1.$

如果两个 Calabi-Yau 3-倍 $X$ 和 $Y$ 通过锥面跃迁相关，Li-Ruan [11] 证明了以下定理：

### 定理 2.4. 锥面跃迁诱导了一个满射 $\pi : H_2(X, \mathbb{Q}) \to H_2(Y, \mathbb{Q})$，使得对于所有非零 $\beta \in H_2(Y, \mathbb{Q})$，我们有

$N_{g,\beta}^Y = \sum_{\pi(\beta')=\beta} N_{g,\beta'}^X.$

### 注释. Li-Ruan 的定理表明，$Y$ 的 Gromov-Witten 不变量可以利用 $X$ 的 Gromov-Witten 不变量来计算，但反之则不行。这体现了极值跃迁的非对称性。虽然计算高属 Gromov-Witten 不变量通常非常困难，但该定理告诉我们，$X$ 和 $Y$ 之间所有高属 Gromov-Witten 不变量都由这个简单公式相关联。

## 3. 极值跃迁的猜想框架

虽然类型 I 极值跃迁在许多著作 [5, 6, 10] 中被研究，但由于缺乏良好的表述，过去二十年中对类型 II 和类型 III 极值跃迁没有进行过此类工作。2017 年，作者在研究立方极值跃迁下的 Gromov-Witten 理论变化 [13] 时取得了新进展，这是类型 II 极值跃迁的第一个例子。有人提出了使用量子 $D$-模语言来描述极值跃迁下 Gromov-Witten 理论变化的猜想框架。该框架随后在涉及 Calabi-Yau 3-倍的几个例子中得到验证（参见第 4 节）。

对于镜像对 $(X, \hat{X})$，镜像对称在 $X$ 的量子连接和 $\hat{X}$ 的 Gauss-Manin 连接之间建立了对应关系。回顾，给定一个光滑射影品种 $X$，并令 $T_1, \cdots, T_r$ 成为 $H^2(X, \mathbb{C}^*)$ 的一组基，坐标为 $q_1, \cdots, q_r$，可以在以下平凡丛上定义一个可积连接，

$H^2(X, \mathbb{C}^*) \times H^{2*}(X, \mathbb{C}) \to H^2(X, \mathbb{C}^*),$ 
\(\nabla_i := q_i \frac{\partial}{\partial q_i} - T_i \star (\dots),\)

其中 $\star$ 是小量子积，是普通杯积的一种形变。小量子积的结构常数是 $X$ 的属零 Gromov-Witten 不变量的生成级数。变量 $q_1, \cdots, q_r$ 被称为量子变量，可以视为 $X$ 扩展 Kähler 模空间的局部坐标。这个可积连接产生一个 holonomic $D$-模，称为 $X$ 的量子 $D$-模。可以将量子 $D$-模视为编码了 $X$ 的属零 Gromov-Witten 理论。

当 $X$ 是 GIT 商中的超曲面或完全交集时（这是大多数已知 Calabi-Yau 3-倍例子的情况），研究扭曲 Gromov-Witten 不变量更为自然，这些可以被视为 $X$ 的 Gromov-Witten 不变量，其共体输入来自环境品种。我们有一个类似的环境部分量子 $D$-模概念，其定义更为复杂。我们这里不会给出完整定义，但仅指出，当存在镜像定理时，这个环境部分量子 $D$-模可以被识别为由 I-函数生成的循环 $D$-模，I-函数通常是 B-模理论中 Picard-Fuchs 方程解所产生的共体值超几何级数。因此，大多数已知 Calabi-Yau 3-倍例子的环境部分量子 $D$-模都可以显式计算。

假设两个光滑射影品种 X 和 Y 通过一个原始极值跃迁相关。令 H(X) 和 H(Y) 分别表示 X 和 Y 的（环境部分）量子 $D$-模。在 [13] 中，提出了以下猜想框架：

> ### 猜想 3.1. 可以对 H(X) 在扩展 Kähler 模空间上进行解析延续，以得到一个 $D$-模 $\bar{\mathcal{H}}(X)$。存在一个除子 $E$ 和一个子模 $\bar{\mathcal{H}}^E(X) \subseteq \bar{\mathcal{H}}(X)$，它具有最大平凡 $E$-单值重续，使得
> $$
> \bar{\mathcal{H}}^E(X)|_E \simeq \mathcal{H}(Y),
> $$
> 
> 其中 $\bar{\mathcal{H}}^E(X)|_E$ 是限制到 $E$。

该猜想基于若干观察。由于极值跃迁的非对称性，我们期望 $\bar{\mathcal{H}}(Y)$ 可以从 $\bar{\mathcal{H}}(X)$ 中恢复，正如 Li-Ruan 的结果（定理 2.5）所暗示的那样。通常 $\bar{\mathcal{H}}(X)$ 的秩高于 H(Y) 的秩，且 H(X) 也会涉及更多量子变量。为了关联量子变量，需要一个解析延续过程，这在翻转的研究中也是如此。因此，H(Y) 的量子变量将被识别为 $\bar{\mathcal{H}}(X)$ 中量子变量的一个子集。由于 $\bar{\mathcal{H}}(X)$ 的秩仍高于 H(Y) 的秩，人们期望找到 $\bar{\mathcal{H}}(X)$ 到一个子模的限制，以便消除额外的量子变量。为了使这个限制起作用，子模必须在与 X 相关的扩展 Kähler 模空间中某个除子 $E$ 周围具有平凡单值重续。结果表明，在许多特定例子中，该子模正是 $E$ 周围的单值重续不变部分。

## 4. 类型 II 极值跃迁的例子

在本节中，我们将给出几个类型 II 极值跃迁的特定例子，其中猜想 3.1 得到验证。

> ### 示例 4.1. 第一个被研究的例子是立方极值跃迁的局部模型。令 X 和 Y 为 Calabi-Yau 3-倍，且 $X \to \bar{Y} \rightsquigarrow Y$ 为一个立方极值跃迁，即 $X \to \bar{Y}$ 将 X 中的一个立方曲面 S 收缩到 $\bar{Y}$ 中的一个三重点。假设 S 上的曲线在 X 的 Mori 锥中生成一个极值射线，那么根据 M. Gross [3] 的结果，Y 总可以平滑化为一个 Calabi-Yau 3-倍 Y。局部模型首先通过考虑局部外科手术获得：取 X 中 S 的一个管状邻域，它可以被识别为



法范丛 $N_{S/X}$. 由于 $X$ 是满足 $K_X = \mathcal{O}_X$ 的3-重，由附加公式可得

$N_{S/X} = K_X$.

将 $N_{S/X}$ 中的零截面收缩，我们得到一个关于 $S$ 的锥，其局部方程为

$x^3 + y^3 + z^3 + w^3 = 0$.

对该方程进行变形，我们得到一个光滑形

$x^3 + y^3 + z^3 + w^3 = t \quad (t \neq 0)$,

它是 $\mathbb{C}^4$ 中的一个 cubic 3-重。紧化两边，我们取 $X' := \mathbb{P}(K_S \oplus \mathcal{O})$，且 $Y'$ 是 $\mathbb{P}^4$ 中的一个 cubic 3-重。这是 cubic 极值跃迁的局部模型。

### 备注。

考虑局部模型的原因在于，局部模型通常是托里克的，因此可以使用标准的定位方法进行计算。当局部模型被理解后，自然的下一步是使用退化技术将局部结果全局化。这种方法已在许多著作中被采用。

### 示例 4.2.

[2] 中出现的 cubic 极值跃迁的全局例子通过如下方式得到。令 $Y_0$ 为 $\mathbb{P}^4$ 中由以下方程定义的光滑五次超曲面：

$x_0^2(t x_0^3 + x_1^3 + x_2^3 + x_3^3 + x_4^3) + x_0 f(x_1, \cdots, x_4) + g(x_1, \cdots, x_4) = 0$,

其中 $t \neq 0$，且 $f, g$ 分别是次数为 4 和 5 的通用齐次多项式。$Y_0$ 可变形为 $\overline{Y}_0$，这是由以下方程定义的奇异品种：

$x_0^2(x_1^3 + x_2^3 + x_3^3 + x_4^3) + x_0 f(x_1, \cdots, x_4) + g(x_1, \cdots, x_4) = 0$.

由于 $f$ 和 $g$ 是通用的，$\overline{Y}_0$ 在 $P := [1:0:0:0:0]$ 处有一个唯一奇点（三重点）。令 $X_0$ 为在 $P$ 处对 $\overline{Y}_0$ 的爆破，则 $X_0 \to \overline{Y}_0$ 是一个 crepant 分辨率，收缩一个 cubic 曲面。因此，过程 $X_0 \to \overline{Y}_0 \rightsquigarrow Y_0$ 是 Calabi-Yau 3-重之间 cubic 极值跃迁的一个例子。

### 示例 4.3.

人们还可以考虑次数为 4 的 Type II 极值跃迁的局部模型，其中双理性图将一个次数-4 的 del Pezzo 曲面收缩到一个具有 (2,2) 完全交集奇点的点。令 $E$ 为 Calabi-Yau 3-重 $X$ 内部的一个次数-4 del Pezzo 曲面，在 $\pi$ 下它被收缩到一个点。考虑 $E$ 周围的一个管状邻域，它可以与其法范丛 $N_{E/X}$ 相识别。由附加公式可得 $N_{E/X} \simeq K_E$。在双理性态射 $\pi$ 下，分子被收缩到一个点，其奇点由两个具有二次主项的多项式的完全交集给出。局部消去该奇点可得到 $\mathbb{P}^5$ 中的一个 (2,2) 完全交集。我们紧化 $N_{E/X} \simeq K_E$ 并取 $X' := \mathbb{P}(K_E \oplus \mathcal{O})$，而 $Y'$ 是 $\mathbb{P}^5$ 中的一个 (2,2) 完全交集。从 $X'$ 到 $Y'$ 的过程是次数为 4 的 Type II 极值跃迁的局部模型。

### 示例 4.4.

我们可以构造一个次数为 4 的 Type II 极值跃迁的 Calabi-Yau 例子。我们从两个形成完全交集的二次齐次多项式 $f(x_1, x_2, x_3, x_4, x_5), g(x_1, x_2, x_3, x_4, x_5)$ 开始。令 $Y_1$ 为 $\mathbb{P}^5$ 中由以下两个方程定义的射影品种：

$f(x_1, x_2, x_3, x_4, x_5) + t x_0^2 = 0$,

$x_0^2(g(x_1, x_2, x_3, x_4, x_5) + tx_0^2) + x_0 g_1(x_1, x_2, x_3, x_4, x_5) + g_2(x_1, x_2, x_3, x_4, x_5) = 0$, 其中 $t \neq 0$，$g_1$ 和 $g_2$ 分别是次数为 3 和 4 的通用齐次多项式。$Y_1$ 可变形为 $\overline{Y}_1$，其定义方程为：$f(x_1, x_2, x_3, x_4, x_5) = 0, x_0^2 g(x_1, x_2, x_3, x_4, x_5) + x_0 g_1(x_1, x_2, x_3, x_4, x_5) + g_2(x_1, x_2, x_3, x_4, x_5) = 0$。由于 $g_1$ 和 $g_2$ 是通用的，我们可以假设 $\overline{Y}_1$ 在 $P := [1 : 0 : 0 : 0 : 0]$ 处有一个唯一奇点。令 $X_1$ 为在 $P$ 处对 $\overline{Y}_1$ 的爆破，则 $X_1 \to \overline{Y}_1$ 将是一个 crepant 分辨率，其中例外分子是一个次数为 4 的 del Pezzo 曲面。因此，过程 $X_1 \to \overline{Y}_1 \rightsquigarrow Y_1$ 是一个次数为 4 的 Type II 极值跃迁的 Calabi-Yau 例子。

### 示例 4.5.

另一个次数为 4 的 Type II 极值跃迁例子以类似方式得到。令 $f, g$ 如示例 4.4 所示。取 $Y_2$ 为 $\mathbb{P}^5$ 中由 $x_0(f(x_1, x_2, x_3, x_4, x_5) + tx_0^2) + f_1(x_1, x_2, x_3, x_4, x_5) = 0, x_0(g(x_1, x_2, x_3, x_4, x_5) + tx_0^2) + g_1(x_1, x_2, x_3, x_4, x_5) = 0$ 定义的射影品种，其中 $t \neq 0$ 且 $f_1, g_1$ 都是次数为 3 的齐次多项式。$Y_2$ 可在 $\mathbb{P}^5$ 内变形为 $\overline{Y}_2$，其定义方程为 $x_0 f(x_1, x_2, x_3, x_4, x_5) + f_1(x_1, x_2, x_3, x_4, x_5) = 0, x_0 g(x_1, x_2, x_3, x_4, x_5) + g_1(x_1, x_2, x_3, x_4, x_5) = 0$。通过通用地选择 $f_1$ 和 $g_1$，我们可以假设 $\overline{Y}_2$ 在 $P := [1 : 0 : 0 : 0 : 0]$ 处有一个唯一奇点。我们随后取 $X_2$ 为在 $P$ 处对 $\overline{Y}_2$ 的爆破，则 $X_2 \to \overline{Y}_2$ 是一个 crepant 分辨率，其中例外分子也是一个次数为 4 的 del Pezzo 曲面。因此，过程 $X_2 \to \overline{Y}_2 \rightsquigarrow Y_2$ 是另一个次数为 4 的 Type II 极值跃迁的 Calabi-Yau 例子。

在 [13, 14] 中，证明了以下定理：

### 定理 4.6.

猜想 3.1 对示例 4.1 至 4.5 成立。

### 备注。

示例 4.1 至 4.5 的共同特征是 $X$ 和 $Y$ 可以分别实现为某些托里克品种 $\tilde{X}$ 和 $\tilde{Y}$ 的完全交集，且 $\tilde{X}$ 可以通过在一点处爆破 $\tilde{Y}$ 得到。在定理 4.6 的证明中，我们使用镜像定理将量子 $D$-模转化为 Picard-Fuchs 方程。定义 $X$ 和 $Y$ 的组合数据之间存在非常紧密的联系，这使我们能够找到 $X$ 和 $Y$ 的 $I$-函数之间的关系。

## 5. 结论

理解 Gromov-Witten 理论在极值跃迁下的变化无疑是镜像对称中一个有趣且重要的研究领域。在提出猜想 3.1 之后，我们期望更多例子将得到验证，并将开辟新的方向来理解高亏格 Gromov-Witten 不变量在极值跃迁下的关系。猜想 3.1 也对镜像手术猜想 [11] 有所启发，我们期望在 B-模型理论中对镜像手术存在类似的陈述。最终，这可能帮助我们更好地理解镜像对称在 Calabi-Yau 3-重之间的极值跃迁下通常是如何被保留的。

## 致谢

作者感谢 Tyler Jarvis、Nathan Priddis 和 Yongbin Ruan 在 Snowbird 组织精彩的研讨会。他感谢编辑提供改进本论文的宝贵意见和建议。

## 参考文献

- [1] Ti-Ming Chiang, Brian R. Greene, Marc M. Gross, 和 Yakov Kantor, 黑洞凝聚与卡拉比-雅乌多重体的网络, Nuclear Phys. B Proc. Suppl. **46** (1996), 82-95. DOI 10.1016/0920-5632(96)00010-2. S-对偶与镜像对称 (Trieste, 1995). MR1411461
- [2] M. Gross, D. Huybrechts, 和 D. Joyce, _卡拉比-雅乌多重体及相关几何_, Universitext, Springer-Verlag, Berlin, 2003. 2001年6月在Nordfjordeid举行的暑期学校讲座. MR1963559
- [3] Mark Gross, _变形卡拉比-雅乌三重_, Math. Ann. **308** (1997), no. 2, 187-220. DOI 10.1007/s002080050072. MR1464900
- [4] Hiroshi Iritani, _自由循环空间上的量子D-模与等变Floer理论_, Math. Z. **252** (2006), no. 3, 577-622. DOI 10.1007/s00209-005-0857-9. MR2207706
- [5] Hiroshi Iritani 和 Ji Xiong, _极值跃迁与量子共调学：托里克轨道化体的例子_, Kyoto J. Math. **56** (2016), no. 4, 873-905. DOI 10.1215/21562261-3664959. MR3568645
- [6] Yuan-Pin Lee, Hui-Wen Lin, 和 Chin-Lung Wang, _卡拉比-雅乌三重锥跃迁中的 Insets A + B 理论_, J. Differential Geom. **110** (2018), no. 3, 495-541. DOI 10.4310/jdg/1542432628. MR3880323
- [7] Yuan-Pin Lee, Hui-Wen Lin, 和 Chin-Lung Wang, _翻转、动机与量子环的不变性_, Ann. of Math. (2) **172** (2010), no. 1, 243-290. DOI 10.4007/annals.2010.172.243. MR2680420
- [8] Yuan-Pin Lee, Hui-Wen Lin, 和 Chin-Lung Wang, _普通翻转下量子环的不变性 I：量子修正与归约到局部模型_, Algebr. Geom. **3** (2016), no. 5, 578-614. DOI 10.14231/AG-2016-026. MR3568338
- [9] Yuan-Pin Lee, Hui-Wen Lin, 和 Chin-Lung Wang, _普通翻转下量子环的不变性 II：一个量子Leray-Hirsch定理_, Algebr. Geom. **3** (2016), no. 5, 615-653. DOI 10.14231/AG-2016-027. MR3568339
- [10] Yuan-Pin Lee, Hui-Wen Lin, 和 Chin-Lung Wang, _双理性态射与跃迁下的量子共调学_, String-Math 2015, Proc. Sympos. Pure Math., vol. 96, Amer. Math. Soc., Providence, RI, 2017, pp. 149-183. MR3751817
- [11] Ai-Min Li 和 Yongbin Ruan, _卡拉比-雅乌3-重的交集手术与Gromov-Witten不变量 I_, Invent. Math. **145** (2001), no. 1, 151-218. DOI 10.1007/s002220100146. MR1839289
- [12] Etienne Mann 和 Thierry Mignot, _托里克 nef 完全交集的量子D-模_, Internat. J. Math. **28** (2017), no. 6, 1750047, 49. DOI 10.1142/S0129167X17500471. MR3663796
- [13] R. Mi, _Cubic 极值跃迁与Gromov-Witten理论_, arXiv:1711.11014 (2017).
- [14] R. Mi, _次数-4 Type II 极值跃迁下的Gromov-Witten理论_, arXiv:1810.07683 (2018).
- [15] Miles Reid, _K = 0 的3-重的模空间尽管如此仍可能是不可约的_, Math. Ann. **278** (1987), no. 1-4, 329-334. DOI 10.1007/BF01458074. MR909231
- [16] P. M. H. Wilson, _Calabi-Yau三重上的Kähler锥_, Invent. Math. **107** (1992), no. 3, 561-583. DOI 10.1007/BF01231902. MR1156062

密歇根大学数学系, 安娜堡, 密歇根州, 48105
_电子邮件地址_: `rongxiao@umich.edu`





# 全纯异常方程与扩展全纯异常方程讲座

邱秋朱·梅丽莎·刘

## 1. 紧致卡拉比-雅乌三重的镜像对称

镜像对称将定义在紧致卡拉比-雅乌三重 \(X\) 上的 A-模型（由 \(X\) 上的交集结构定义）与定义在镜像紧致卡拉比-雅乌三重 \(Y\) 上的 B-模型（由 \(Y\) 上的复结构定义）相关联，

```
A-model \((X, \omega)\) \xleftrightarrow{\text{Mirror Symmetry}} B-model \((Y, \Omega)\)
```

其中 \(\omega\) 是 \(X\) 上的 Ricci 平坦 Kähler 形式，\(\Omega\) 是 \(Y\) 上的全纯体积形式（即无处消失的全纯 3-形式）于 \(Y\)。

\(X\) 的 Hodge 菱形如下

```
            1
        0       0
    0   h^{2,1}(X)   h^{1,1}(X)   0
1   h^{2,1}(X)   h^{1,1}(X)   h^{2,1}(X)   1
    0   h^{1,1}(X)   h^{2,1}(X)   0
        0       0
            1
```

\(Y\) 的 Hodge 菱形形式相同。令

```
\kappa := h^{1,1}(X) = h^{2,2}(X) = \dim H^2(X; \mathbb{C}) = \dim_{\mathbb{C}} \mathcal{M}_A,
```

其中 \(\mathcal{M}_A\) 是 \(X\) 的复化 Kähler 模uli空间。则

```
\kappa = h^{2,1}(Y) = h^{1,2}(Y) = \dim H^1(Y, T_Y) = \dim_{\mathbb{C}} \mathcal{M}_B,
```

其中 \(\mathcal{M}_B\) 是 \(Y\) 上复结构的模uli空间。

## 2. 紧致卡拉比-雅乌三重上的 A-模型

### 2.1. A-模型拓扑闭弦：格罗莫夫-威itten不变量

给定非负整数 \(g\) 和 \(H_2(X; \mathbb{Z})\) 中的有效曲线类 \(\beta\)，令 \(\overline{\mathcal{M}}_g(X, \beta)\) 为到 \(X\) 的属 \(g\) 次数 \(\beta\) 稳态映射的模uli空间（无标记点）。注意，若 \((g, \beta) = (0,0)\) 或 \((1,0)\)，则 \(\overline{\mathcal{M}}_g(X, \beta)\) 为空。模uli \(\overline{\mathcal{M}}_g(X, \beta)\) 是一个带有虚基本类的正规 Deligne-Mumford 堆栈

\([\overline{\mathcal{M}}_g(X, \beta)]^{vir} \in H_0(\overline{\mathcal{M}}_g(X, \beta); \mathbb{Q}).\)

\(X\) 的属 \(g\) 次数 \(\beta\) 格罗莫夫-威itten不变量定义为

\(N_{g, \beta}^X := \int_{[\overline{\mathcal{M}}_g(X, \beta)]^{vir}} 1 \in \mathbb{Q}\)

当 \((g, \beta) \neq (0, 0), (1, 0)\) 时。上述公式中的积分符号表示 \([\overline{\mathcal{M}}_g(X, \beta)]^{vir} \in H_0(\overline{\mathcal{M}}_g(X, \beta); \mathbb{Q})\) 与 \(1 \in H^0(\overline{\mathcal{M}}_g(X, \beta); \mathbb{Q})\) 之间的自然配对。当 \(g \ge 2\) 时，有

\(\overline{\mathcal{M}}_g(X, 0) = \overline{\mathcal{M}}_g \times X,\)

且

\(N_{g, 0}^X = \frac{(-1)^g}{2} \int_{\overline{\mathcal{M}}_g} \lambda_{g-1}^3 \int_X c_3(X) = \frac{(-1)^g |B_{2g}| \cdot |B_{2g-2}|}{4g(2g-2) \cdot (2g-2)!} \int_X c_3(X),\)

其中 \(B_{2g}\) 为伯努利数。

我们选取 \(H^{1,1}(X) = H^2(X; \mathbb{C})\) 的一组基 \(H_1, \dots, H_\kappa\)，使得每个 \(H_i\) 均属于 \(H^2(X; \mathbb{Z})\) 且也位于 nef 锥中（即 \(X\) 的 Kähler 锥的闭包）。复化 Kähler 类形式为

\(t = \sum_{i=1}^\kappa t^i H_i,\)

其中 \(t^1, \dots, t^\kappa \in \mathbb{C}\) 为复化 Kähler 参数。\(X\) 的属 \(g\) 格罗莫夫-威itten势 \(F_g^X\) 是 \(X\) 的属 \(g\) 格罗莫夫-威itten不变量的生成函数：

\(F_g^X(t) := \begin{cases} \frac{1}{\delta} \int_X t^2 + \sum_{\beta \neq 0} N_{g, \beta}^X \exp(\int_\beta t), & g = 0; \\ -\frac{1}{24} \int_X c_2(X)t + \sum_{\beta \neq 0} N_{1, \beta}^X \exp(\int_\beta t), & g = 1; \\ N_{g, 0}^X + \sum_{\beta \neq 0} N_{g, \beta}^X \exp(\int_\beta t), & g \ge 2. \end{cases}\)

求和 \(\sum_{\beta \neq 0}\) 遍历所有非零有效类。我们可以写

\(F_g^X = F_g^{\text{classical}} + F_g^{X, \text{quantum}},\)

其中

\(F_g^{X, \text{quantum}} = \sum_{\beta \neq 0} N_{g, \beta}^X \exp(\int_\beta t)\)

是来自到 \(X\) 的非常数属 \(g\) 稳态映射的贡献。有

\(\exp(\int_\beta t) = Q_1^{d_1} \cdots Q_\kappa^{d_\kappa},\)

其中 \(Q_i = \exp(t^i)\) 且 \(d_i = \int_\beta H_i \in \mathbb{Z}_{\ge 0}\)。因此 \(F_g^{X, \text{quantum}}\) 是以 \(Q_1, \dots, Q_\kappa\) 为变量、系数为有理数的形式幂级数；在大半径极限 \(Q_i \to 0\) 处它趋于零：

\(\lim_{Q_i \to 0} F_g^{X, \text{quantum}}(t) = 0.\)

有

\(\frac{\partial^3 F_0^X}{\partial t^i \partial t^j \partial t^k} = (H_i * H_j, H_k) = \int_X H_i \cup H_j \cup H_k + \sum_{\beta \neq 0} \left( \int_\beta H_i \int_\beta H_j \int_\beta H_k \right) N_{0, \beta}^X \exp(\int_\beta t),\)

其中 * 为量子积，\(\cup\) 为经典杯积，\((\cdot, \cdot)\) 为 \(H^*(X)\) 上的 Poincaré 配对。

### 2.2. A-模型拓扑开弦：开格罗莫夫-威itten不变量

设 \(L \subset X\) 为闭定向拉格朗日子流形。则 \(L\) 的切触丛平凡——回顾，任何可定向 3-流形的切触丛均平凡。本文中，我们进一步假设 \(L\) 为有理同伦 3-球面：\(H_*(L; \mathbb{Q}) = H_*(S^3; \mathbb{Q})\)。

则映射 \(H_2(X, \mathbb{Q}) \to H_2(X, L; \mathbb{Q})\) 为同构，故 \(H_2(X, \mathbb{Z}) \to H_2(X, L; \mathbb{Z})\) 具有有限核和有限余核。由于 \(H_1(L; \mathbb{Z})\) 为扭矩群且 \(H_0(L; \mathbb{Z}) = \mathbb{Z}\)，根据通用系数定理，有 \(H^1(L; \mathbb{Z}) = 0\)。特别是，Maslov 类 \(\mu(L) \in H^2(L; \mathbb{Z})\)（对卡拉比-雅乌流形中任意拉格朗日子流形均有定义）为零。给定一对 \((g, h)\)，其中 \(g\) 为非负整数，\(h\) 为正整数，令 \(\overline{\mathcal{M}}_{g,h}(X, L, \beta)\) 为模uli \(\mathcal{M}_{g,h}(X, L, \beta)\) 的稳态紧化，参数化全纯映射 \(u : (\Sigma, \partial \Sigma) \to (X, L)\)，其中 \(\Sigma\) 为带有 \(g\) 个柄和 \(h\) 个孔的带边界 Riemann 面，且 \(u_*[\Sigma] = \beta \in H_2(X, L; \mathbb{Z})\)，定义域 \(\Sigma\) 由其复结构定向。则 \(\overline{\mathcal{M}}_{g,h}(X, L, \beta)\) 为（通常为奇异的）轨道，其虚拟维数为零。在某些情况下，可以在 \(\overline{\mathcal{M}}_{g,h}(X, L, \beta)\) 中定义点的虚拟数 \(N_{(g,h), \beta}^{X,L}\)；一般而言，由于轨道点的存在，\(N_{(g,h), \beta}^{X,L}\) 为有理数（而非整数）。我们定义双 \((X, L)\) 的开格罗莫夫-威itten不变量的生成函数为

\(F_{g,h}^{X,L}(t) = \sum_{\beta \neq 0} N_{(g,h), \beta}^{X,L} \exp(\int_\beta t),\)

其中求和遍历非零相对同伦类 \(\beta \in H_2(X, L; \mathbb{Z})\)。根据假设，对于任意 \(\beta \in H_2(X, L; \mathbb{Z})\)，存在正整数 \(r\) 使得 \(r\beta\) 位于 \(H_2(X; \mathbb{Z}) \to H_2(X, L; \mathbb{Z})\) 的像中，因此 \(F_{g,h}^{X,L}(t)\) 是某些正整数 \(r_1, \dots, r_\kappa\) 下的 \(Q_1^{1/r_1}, \dots, Q_\kappa^{1/r_\kappa}\) 的形式幂级数，且在大半径极限处趋于零：

\(\lim_{Q_i \to 0} F_{g,h}^{X,L}(t) = 0.\)

示例 2.1. 设 \(X\) 为实系数的五重卡拉比-雅乌三重，\(L\) 为实五重。则 \(L\) 是 \(X\) 的拉格朗日子流形，与 \(\mathbb{RP}^3\) 微分同胚，故可定向且为有理同伦球面。群同态 \(H_2(X; \mathbb{Z}) = \mathbb{Z} \longrightarrow H_2(X, L; \mathbb{Z}) = \mathbb{Z}\) 为单射，余核为 \(\mathbb{Z}/2\mathbb{Z}\)。在此情况下 \(\kappa = 1\)，且

\(F_g^{X, \text{quantum}} \in \mathbb{Q}[[Q]], \quad F_{g,h}^{X,L} \in \mathbb{Q}[Q^{1/2}],\)

其中 \(Q = Q_1\)。

## 3. 复结构模uli空间预备知识

### 3.1. 复模uli与真空线丛

\(\mathcal{M}_B\) 是 \(Y\) 上复结构的模uli空间，且 \(\dim_\mathbb{C} \mathcal{M}_B = \kappa\)。令 \(q = (q_1, \dots, q_\kappa)\) 为 \(\mathcal{M}_B\) 上的局部全纯坐标，使得 \(q = 0\) 对应于某个边界上的最大单幂单态点。





(partial) compactification $\overline{\mathcal{M}}_B$ of $\mathcal{M}_B$. (In particular, \(q=0\) is in $\overline{\mathcal{M}}_B \setminus \mathcal{M}_B$.) Let $\mathcal{L}^v \to \mathcal{M}_B$ be the complex line bundle over $\mathcal{M}_B$ whose fiber over \(q \in \mathcal{M}_B\) is $\mathcal{L}_q^v = H^0(Y_q, \Omega_{Y_q}^1) \cong \mathbb{C}$; then $\mathcal{L}^v$ is a holomorphic line bundle over $\mathcal{M}_B$, and its dual $\mathcal{L}$ is the vacuum line bundle in the physics literature such as [13] and [4]. The extended moduli space $\overline{\mathcal{M}}_B$ is the total space of the frame bundle of $\mathcal{L}^v$; it parametrizes pairs \((Y_q, \Omega)\), where \(Y_q\) corresponds to a point \(q \in \mathcal{M}_B\) and \(\Omega\) is a nonzero holomorphic 3-form on \(Y_q\). So \(p: \overline{\mathcal{M}}_B \to \mathcal{M}_B\) is a principal $\mathbb{C}^*$-bundle, and \(\dim_\mathbb{C} \overline{\mathcal{M}}_B = \kappa + 1\).

### 3.2. Torelli 空间.

Let \(H\) denote the rank 2 lattice \(\mathbb{Z} \oplus \mathbb{Z}\) equipped with the symplectic form \(\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}\). The Torelli space of \(Y\) is the moduli of the marked Calabi-Yau threefold \((Y_q, \gamma)\), where \(Y_q\) corresponds to a point \(q \in \mathcal{M}_B\) and the marking \(\gamma\) is an isomorphism from \(H^{\text{even}+1}\) to \(H^3(X_q, \mathbb{Z})/\text{Tor}\). Forgetting the marking \(\gamma\) defines a covering map \(\pi: \mathcal{T} \to \mathcal{M}_B\), which is a principal \(\text{Sp}(2\kappa+2, \mathbb{Z})\)-bundle. Let \(\widetilde{\mathcal{T}}\) be the fiber product:

![](img/7f7c40051ee673381f85912431adc094_204_0.png)

Then \(\widetilde{\mathcal{T}} \to \mathcal{T}\) is a principal $\mathbb{C}^*$-bundle that is the frame bundle of \(\pi^*\mathcal{L}^v\), and \(\widetilde{\mathcal{T}} \to \widehat{\mathcal{M}}_B\) is a covering map that is a principal \(\text{Sp}(2\kappa+2; \mathbb{Z})\) bundle.

### 3.3. Hodge 束 \(\mathbb{H}_\mathbb{C}\) 和 Gauss-Manin 连接.

Let \(\mathbb{H}_\mathbb{Z}\) be the local system of lattices on \(\mathcal{M}_B\) whose fiber over \(q \in \mathcal{M}_B\) is \(H^3(Y_q, \mathbb{Z}) \cong \mathbb{Z}^{2\kappa+2}\). Then \(\mathbb{H}_\mathbb{R} = \mathbb{H}_\mathbb{Z} \otimes \mathbb{R}\) (resp. \(\mathbb{H}_\mathbb{C} = \mathbb{H}_\mathbb{Z} \otimes \mathbb{C}\)) is a flat real (resp. complex) vector bundle of rank \(2\kappa+2\) whose fiber at \(q \in \mathcal{M}_B\) is \(H^3(Y_q, \mathbb{R})\) (resp. \(H^3(Y_q, \mathbb{C})\)); the flat connection is known as the Gauss-Manin connection.

More explicitly, let

$$
\nabla : \Omega^0(\mathcal{M}_B, \mathbb{H}_\mathbb{C}) = C^\infty(\mathcal{M}_B, \mathbb{H}_\mathbb{C}) \longrightarrow \Omega^1(\mathcal{M}_B, \mathbb{H}_\mathbb{C}) = C^\infty(\mathcal{M}_B, T^*\mathcal{M}_B \otimes \mathbb{H}_\mathbb{C})
$$

be the Gauss-Manin connection. Let \(U\) be an open subset on \(\mathcal{M}_B\) such that \(\mathbb{H}_\mathbb{Z}|_U\) is trivial; we choose a trivialization of \(\mathbb{H}_\mathbb{Z}|_U\), or equivalently, a symplectic basis \(\{\alpha_i, \beta^i : i=0, 1, \dots, \kappa\}\) of \(H^3(Y_q, \mathbb{Z}) \cong H^{\text{even}+1}\) for \(q \in U\):

$$
\int_{Y_q} \alpha_i \cup \alpha_j = \int_{Y_q} \beta^i \cup \beta^j = 0, \quad \int_{Y_q} \alpha_i \cup \beta^j = - \int_{Y_q} \beta^j \cup \alpha_i = \delta_{ij}.
$$

Then \(\{\alpha_i, \beta^i\}\) is a frame of \(\mathbb{H}_\mathbb{C}|_U\) and

$$
\nabla \alpha_i = \nabla \beta^i = 0, \quad i=0, 1, \dots, \kappa.
$$

Any \(C^\infty\) section \(s \in C^\infty(U, \mathbb{H}_\mathbb{C})\) is of the form

$$
(3.1) \quad s = \sum_{i=0}^\kappa (a^i \alpha_i + b_i \beta^i),
$$

where \(a^i, b_i\) are complex-valued \(C^\infty\) functions on \(U\). Then

$$
\nabla s = \sum_{i=0}^\kappa (da^i \alpha_i + db_i \beta^i),
$$

where \(da^i, db_i \in \Omega^1(U, \mathbb{C})\) are \(C^\infty\) 1-forms on \(U\).

We may write

$$
\nabla = \nabla' + \nabla'',
$$

where \(\nabla' : \Omega^0(\mathcal{M}_B, \mathbb{H}_\mathbb{C}) \to \Omega^{1,0}(\mathcal{M}_B, \mathbb{H}_\mathbb{C})\) is a \((1,0)\)-connection on the \(C^\infty\) complex vector bundle \(\mathbb{H}_\mathbb{C}\) and where \(\nabla'' : \Omega^0(\mathcal{M}_B, \mathbb{H}_\mathbb{C}) \to \Omega^{0,1}(\mathcal{M}_B, \mathbb{H}_\mathbb{C})\) is a \((0,1)\)-connection on \(\mathbb{H}_\mathbb{C}\). The \((0,1)\)-connection \(\nabla''\) defines a holomorphic structure on \(\mathbb{H}_\mathbb{C}\): a section \(s \in C^\infty(U, \mathbb{H}_\mathbb{C})\) is holomorphic iff \(\nabla'' s = 0\) iff

$$
s = \sum_{i=0}^\kappa (a^i \alpha_i + b_i \beta^i),
$$

where \(a^i, b_i\) are holomorphic functions on \(U\).

### 3.4. Hodge 过滤和全纯偏振.

We have the Hodge filtration

$$
0 \subset \mathbb{F}^3 \subset \mathbb{F}^2 \subset \mathbb{F}^1 \subset \mathbb{F}^0 = \mathbb{H}_\mathbb{C},
$$

where

$$
\mathbb{F}_q^p = \oplus_{p \ge i} H^{3-i, i}(Y_q; \mathbb{C}).
$$

The complex vector bundles \(\mathbb{F}^1, \mathbb{F}^2, \mathbb{F}^3\) are (non-flat) holomorphic subbundles of \(\mathbb{F}^0 = \mathbb{H}_\mathbb{C}\) of ranks \(2\kappa+1, \kappa+1, 1\), respectively. In particular, \(\mathbb{F}^3 = \mathcal{L}^\vee\) is the dual of the vacuum line bundle. We also have

$$
\mathbb{H}_\mathbb{C} = \mathbb{F}^2 \oplus \overline{\mathbb{F}^2},
$$

where

$$
\mathbb{F}_q^p = H^{3,0}(Y_q; \mathbb{C}) \oplus H^{2,1}(Y_q; \mathbb{C}), \quad \overline{\mathbb{F}_q^2} = H^{1,2}(Y_q; \mathbb{C}) \oplus H^{0,3}(Y_q; \mathbb{C}).
$$

For each \(q \in U\),

$$
H^3(Y_q; \mathbb{C}) = \mathbb{F}_q^2 \oplus \overline{\mathbb{F}_q^2}
$$

is the holomorphic polarization of the complex symplectic space \(H^3(Y_q; \mathbb{C})\).

### 3.5. 实偏振.

We choose a symplectic basis \(\{A^i, B_i : i = 0, 1, \dots, \kappa\}\) of \((H_3(Y; \mathbb{Z}), \cap)\), where \(\cap\) is the intersection form, and let \(\{\alpha_i, \beta^i : i = 0, 1, \dots, \kappa\}\) be the dual symplectic basis of \((H^3(Y; \mathbb{Z}), Q)\), where

$$
Q(\alpha, \beta) = \int_Y \alpha \cup \beta \in \mathbb{Z} \quad \text{for } \alpha, \beta \in H^3(Y; \mathbb{Z}).
$$

We have

$$
\delta_j^i = A^i \cap B_j = -B_j \cap A^i = \int_Y \alpha_i \cup \beta^j = -\int_Y \beta^j \cup \alpha_i = \int_{A^i} \alpha_j = \int_{B_i} \beta^i.
$$

$$
0 = A^i \cap A^j = B_i \cap B_j = \int_Y \alpha_i \cup \alpha_j = \int_Y \beta^i \cup \beta^j = \int_{A^i} \beta^j = \int_{B_i} \alpha^j.
$$

For any \(\phi \in H^3(Y; \mathbb{R})\) we have

$$
\phi = \sum_{i=0}^\kappa x^i \alpha_i + \sum_{i=0}^\kappa p_i \beta^i,
$$

where

$$
x^i = \int_{A^i} \phi, \quad p_i = \int_{B_i} \phi.
$$

Then \(\{x^i, p_i : i = 0, 1, \dots, \kappa\}\) are Darboux coordinates of the real linear symplectic space \((H^3(Y; \mathbb{R}), Q)\). The linear symplectic form

$$
\sum_{i=0}^\kappa dx^i \wedge dp_i
$$

on \(H^3(Y; \mathbb{R})\) is independent of the choice of a symplectic basis. The integral symplectic basis \(\{\alpha_i, \beta^i : i = 0, 1, \dots, \kappa\}\) extends to a flat frame of \(\mathbb{H}_\mathbb{R}\) on an open neighborhood \(U\) of \(q_0\) in \(\mathcal{M}_B\), and \(\{x^i, p_i : i = 0, 1, \dots, \kappa\}\) are flat fiber coordinates of \(\mathbb{H}_{|\mathcal{U}} \simeq U \times \mathbb{R}^{2\kappa+2}\).

The Gauss-Manin connection is compatible with the symplectic structure \(Q\) on \(\mathbb{H}_\mathbb{C}\): given two \(C^\infty\) sections \(s_1, s_2\) of \(\mathbb{H}_\mathbb{C}\), and a \(C^\infty\) vector field \(\xi\) on \(\mathcal{M}_B\), we have

$$
L_\xi(Q(s_1, s_2)) = Q(\nabla_\xi s_1, s_2) + Q(s_1, \nabla_\xi s_2),
$$

where

$$
L_\xi : C^\infty(\mathcal{M}_B; \mathbb{C}) \to C^\infty(\mathcal{M}_B; \mathbb{C})
$$

$$
\nabla_\xi : C^\infty(\mathcal{M}_B, \mathbb{H}_\mathbb{C}) \to C^\infty(\mathcal{M}_B, \mathbb{H}_\mathbb{C})
$$

is the Lie derivative on \(C^\infty\) functions, and where

is the covariant derivative defined by the Gauss-Manin connection.

### 3.6. 特殊同调坐标和周期映射.

Let \(s : \overline{\mathcal{M}}_B \to p^*\mathcal{L}^\vee\) be the tautological section. Write

$$
s(\xi) = \sum_{i=0}^\kappa (x^i(\xi)\alpha_i + p_i(\xi)\beta^i).
$$

Then \(x^0(\xi), \dots, x^\kappa(\xi)\) are the local holomorphic coordinates on the extended complex moduli \(\overline{\mathcal{M}}_B\) and the local homogeneous coordinates on the complex moduli \(\mathcal{M}_B\); they are called "special homological coordinates" in [13].

Let \(V = (H^{even+1}) \otimes_\mathbb{Z} \mathbb{C}\), which is a complex symplectic vector space of dimension \(2(\kappa+1)\). The isomorphism \(\gamma : H^{even+1} \to H^3(X_q; \mathbb{Z})/\text{Tor}\) extends to an isomorphism \(\gamma : V \to H^3(X_q; \mathbb{C})\) of complex symplectic vector spaces. There is a period map

$$
P_\mathcal{T} : \mathcal{T} \to \mathcal{P}(V) \cong \mathbb{P}^{2\kappa+1}, \quad (X_q, \gamma) \mapsto \gamma^{-1}(H^{3,0}(X_q)).
$$

More explicitly,

$$
P_\mathcal{T}(q) = [x^0(\xi), x^1(\xi), \dots, x^\kappa(\xi), p_0(\xi), p_1(\xi), \dots, p_\kappa(\xi)],
$$

where \(\xi \in \widetilde{\mathcal{T}}\) is any point in the fiber of \(\widetilde{\mathcal{T}} \to \mathcal{T}\) over \(q \in \mathcal{T}\).

Let \(\mathcal{O}_{\mathbb{P}(V)}(-1)\) be the tautological line bundle over \(\mathbb{P}(V)\). Then

$$
P_\mathcal{T}^*\mathcal{O}_{\mathbb{P}(V)}(-1) = \pi^*\mathcal{L}^\vee.
$$

Recall the Euler sequence:

$$
0 \to \mathcal{O}_{\mathbb{P}(V)} \to V \otimes \mathcal{O}_{\mathbb{P}(V)}(1) \to T_{\mathbb{P}(V)} \to 0.
$$

Pulling back the above sequence under \(P_\mathcal{T}\), we obtain

$$
0 \to \mathcal{O}_\mathcal{T} \to V \otimes \pi^*\mathcal{L} \to P_\mathcal{T}^*T_{\mathbb{P}(V)} \to 0.
$$

Here, \(\pi : \mathcal{T} \to \mathcal{M}_B\) is the projection from the Torelli space to the complex moduli as before, and

$$
V \otimes \pi^*\mathcal{L} = \pi^*(\mathbb{H}_\mathbb{C} \otimes \mathcal{L}).
$$





### 3.7. Hodge 度量.

交集形式 $Q$ 在 $H^3(Y; \mathbb{R})$ 上扩展到 $V = H^4(Y; \mathbb{C})$。对于 $\alpha, \beta \in H^4(Y; \mathbb{C})$，定义

\((\alpha, \beta) := -\sqrt{-1} Q(\alpha, \bar{\beta}).\)

根据 Hodge-Riemann 双线性关系，

- 若 \(\alpha \in H^{4,0}(Y) \oplus H^{2,1}(Y)\)，则 \((\alpha, \alpha) = 0\);
- 若 \(\alpha \in H^{3,0}(Y)\) 且 \(\alpha \neq 0\)，则 \((\alpha, \alpha) > 0\);
- 若 \(\alpha \in H^{2,1}(Y)\) 且 \(\alpha \neq 0\)，则 \((\alpha, \alpha) < 0\).

在全纯线丛 \(\mathcal{L}^\vee = \mathbb{F}^3\) 上定义一个 Hermitian 度量，如下

\(\|\Omega\|^2 = (\Omega, \Omega).\)

这被称为 \(\mathbb{F}^3\) 上的 Hodge 度量。

令 \(\mathbb{H}^{2,1}\) 为 \(\mathcal{M}_B\) 上的复向量丛，其在 \(q \in \mathcal{M}_B\) 处的纤维为 \(H^{2,1}(Y_q)\)。那么 \(\mathbb{H}^{2,1}\) 是 \(\mathbb{H}_\mathbb{C}\) 的一个 \(C^\infty\) 复子丛，但不是 \(\mathbb{H}_\mathbb{C}\) 的全纯子丛。在 \(\mathbb{H}^{2,1}\) 上定义 Hodge 度量 \(h\)，如下

\(h(s_1, s_2) = -(s_1, \bar{s_2}).\)

那么 \((\mathbb{H}^{2,1}, h)\) 是 \(\mathcal{M}_B\) 上秩为 \(\kappa\) 的 Hermitian 向量丛。

### 3.8. \(\mathcal{L}^\vee = \mathbb{F}^3\) 上的 Chern 连接。令

\(D: \Omega^0(\mathcal{M}_B, \mathcal{L}^\vee) \to \Omega^1(\mathcal{M}_B, \mathcal{L}^\vee) = \Omega^{1,0}(\mathcal{M}_B, \mathcal{L}^\vee) \oplus \Omega^{0,1}(\mathcal{M}_B, \mathcal{L}^\vee)\)

为由 \(\mathcal{L}^\vee = \mathbb{F}^3\) 上的全纯结构和 Hodge 度量确定的 Chern 连接，并令 \(D'\) 和 \(D''\) 分别为 \(D\) 的 (1, 0) 部分和 (0, 1) 部分，使得

\(D = D' + D'',\)

其中 \(D''\) 依赖于全纯结构。\(\mathcal{L}^\vee\) 的任意 \(C^\infty\) 截面 \(s\) 也是 \(\mathbb{H}_\mathbb{C}\) 的一个 \(C^\infty\) 截面，且我们有

\(D''s = \nabla''s\)

因为 \(\mathcal{L}^\vee\) 是 \(\mathbb{H}_\mathbb{C}\) 的一个全纯子丛。

若 \((Y_q, \Omega_q)\) 是开邻域 \(U\) 上 \(\mathcal{L}^\vee\) 的一个局部全纯架，则 \(D''\Omega = 0\)，并且对于任意切向量 \(v \in T_q\mathcal{M}_B\)（其中 \(q \in U\)），我们有

(3.2) \(D'_v\Omega = D_v\Omega = \frac{(\nabla_v\Omega, \Omega)}{(\Omega, \Omega)}\Omega,\)

连接 1-形式为

\(A = \partial \log(\Omega, \Omega) \in \Omega^{1,0}(U).\)

曲率 2-形式为

\(F = dA = -\bar{\partial}\partial \log(\|\Omega\|^2) \in \Omega^{1,1}(U).\)

右边与局部全纯架的选择无关，因此 \(F\) 是 \(\mathcal{M}_B\) 上的一个全局 (1, 1) 形式。更明确地，我们定义

\(\mathbb{D}: \Omega^0(\mathcal{M}_B, \mathcal{L}^\vee) \to \Omega^{1,0}(\mathcal{M}_B, \mathbb{H}^{2,1})\)

如下

\(\mathbb{D}s = \nabla's - D's = \nabla s - Ds.\)

写成

\(F = F_{i\bar{j}} dz^i \wedge d\bar{z}^j,\)

其中 \((z^1, \dots, z^\kappa)\) 是 \(U \subset \mathcal{M}_B\) 上的局部全纯坐标。定义

\(\nabla_i := \nabla_{\frac{\partial}{\partial z^i}}, \quad D_i := D_{\frac{\partial}{\partial z^i}}, \quad \mathbb{D}_i = \nabla_i - D_i.\)

那么

\[
\begin{aligned}
F_{i\bar{j}} &= \frac{\partial^2}{\partial z^i \partial \bar{z}^j} \log(\Omega, \bar{\Omega}) \\
&= \frac{\partial}{\partial z^i} \frac{(\Omega, \nabla_{\bar{j}}\Omega)}{(\Omega, \bar{\Omega})} \\
&= - \frac{(\nabla_i \Omega, \nabla_{\bar{j}}\Omega)}{(\Omega, \bar{\Omega})} + \frac{(\nabla_i \Omega, \Omega)(\Omega, \nabla_{\bar{j}}\Omega)}{(\Omega, \bar{\Omega})^2} \\
&= \frac{-(\nabla_i \Omega, \nabla_{\bar{j}}\Omega) + (D_i \Omega, D_{\bar{j}}\Omega)}{(\Omega, \bar{\Omega})} \\
&= \frac{-(\mathbb{D}_i \Omega, \mathbb{D}_{\bar{j}}\Omega)}{(\Omega, \bar{\Omega})}
\end{aligned}
\]

其中第四个等式源自方程 (3.2)，第五个（也是最后一个）等式源自恒等式 \(\nabla_k \Omega = D_k \Omega + \mathbb{D}_k \Omega\)，其中 \(D_k \Omega\) 是一个 \((3,0)\)-形式，\(\mathbb{D}_k \Omega\) 是一个 \((2,1)\)-形式。

上述计算表明，第一 Chern 形式

\(c_1(\mathcal{L}^\vee, D) = \frac{\sqrt{-1}}{2\pi} F\)

是一个正的 \((1,1)\)-形式。

### 3.9. Weil-Petersson 度量。\(\mathcal{M}_B\) 上的 Weil-Petersson 度量由 Kähler 形式定义

\(\omega_{WP} := 2\pi c_1(\mathcal{L}^\vee, D) = \sqrt{-1} F.\)

在局部全纯坐标中，Weil-Petersson 度量由下式给出

\(G_{i\bar{j}} := \langle \frac{\partial}{\partial z^i}, \frac{\partial}{\partial \bar{z}^j} \rangle = \frac{-(\mathbb{D}_i \Omega, \mathbb{D}_{\bar{j}}\Omega)}{(\Omega, \Omega)} = \frac{g_{j\bar{i}}}{g_{0\bar{0}}},\)

其中 \(g_{j\bar{i}}\) 是 \(\mathbb{H}^{2,1}\) 上的 Hodge 度量，\(g_{0\bar{0}}\) 是 \(\mathcal{L}^\vee = \mathbb{F}^3\) 上的 Hodge 度量。

我们有一个 Hermitian 向量丛的同构：

(3.3)
\(T\mathcal{M}_B \otimes \mathcal{L}^\vee \cong \mathbb{H}^{2,1},\)

其中切丛 \(T\mathcal{M}_B\) 配备了 Weil-Petersson 度量 \(G_{i\bar{j}}\)，而 \(\mathbb{H}^{2,1}\) 配备了 Hodge 度量 \(g_{j\bar{i}}\)，\(\mathcal{L}^\vee\) 配备了 Hodge 度量 \(g_{0\bar{0}}\)。(3.3) 限制到点 \(q \in \mathcal{M}_B\) 可以识别为

\(H^1(Y_q, T_Y) \otimes H^0(Y_q, \Omega^3_{Y_q}) \cong H^1(Y_q, \Omega^2_{Y_q}).\)

## 4. 紧 Calabi-Yau 三重上的 B-model

### 4.1. 属零自由能.

\(x^0, x^1, \dots, x^\kappa, p_0, p_1, \dots, p_\kappa \in \Gamma(\mathcal{T}, p^* \mathcal{L})\)

是线丛

\(p^* \mathcal{L} = \mathcal{P} \otimes \mathcal{O}_{\mathbb{P}(V)}(1)\)

在 Torelli 空间 \(\mathcal{T}\) 上的全纯截面。注意

\(\mathcal{F}_0 := \frac{1}{2} \sum_{i=0}^\kappa x^i p_i,\)

是 \(p^* \mathcal{L}^2 \to \mathcal{T}\) 上的一个全纯截面，也是 \(\mathcal{L}^2 \to \mathcal{M}_B\) 上的一个多值全纯截面。定义局部全纯函数

(4.1) \( z^i := \frac{x^i}{x^0}, \quad F_i := \frac{p_i}{x^0}, \quad g := \frac{p_0}{x^0}, \quad \hat{F}_0 = (x^0)^{-2} \mathcal{F}_0, \)

其中 \(i = 1, \dots, \kappa\)。特别是，

\( g = 2\hat{F}_0 - \sum_{i=1}^\kappa z^i F_i. \)

函数 \((z^1, \dots, z^\kappa)\) 称为特殊坐标（或 B-model 平坦坐标），它们是 \(\mathcal{T}\) 上的局部全纯坐标，定义在大复结构的开邻域上，其中 \(A^i\) 为消失循环。函数 \(\hat{F}_0\) 是 B-model 属零自由能。

我们可以写 \(\Omega = x^0 \Omega_0\)，其中

\(\Omega_0 = \alpha_0 + \sum_{j=1}^\kappa z^j \alpha_j + \sum_{j=1}^\kappa F_j \beta^j + (2\hat{F}_0 - \sum_{j=1}^\kappa z^j F_j) \beta^0.\)

对于 \(i = 1, \dots, \kappa\),

\(\nabla_i \Omega_0 = \alpha_i + \sum_{j=1}^\kappa \frac{\partial F_j}{\partial z^i} \beta^j + \left( 2 \frac{\partial \hat{F}_0}{\partial z^i} - F_i - \sum_{j=1}^\kappa z^j \frac{\partial F_j}{\partial z^i} \right) \beta^0.\)

这里，\(\Omega_0\) 是 \(\mathbb{F}^3\) 的一个局部全纯截面，根据 Griffiths 横穿性，\(\nabla_i \Omega_0\) 是 \(\mathbb{F}^2\) 的一个局部全纯截面，因此 Hodge-Riemann 双线性关系蕴含

\( 0 = Q(\Omega_0, \nabla_i \Omega_0) = 2 \frac{\partial \hat{F}_0}{\partial z^i} - 2F_i. \)

总结：

- B-model 平坦坐标由下式给出

\( z^i = \frac{x^i}{x^0} = \frac{\int_{A_i} \Omega}{\int_{A_0} \Omega}, \quad i = 1, \dots, \kappa. \)

- B-model 属零自由能 \(\hat{F}_0\) 由下式定义

\(\hat{F}_0 = \frac{1}{2} (x^0)^{-2} \sum_{i=0}^\kappa x^i p_i,\)

其满足

\( \frac{\partial \hat{F}_0}{\partial z^i} = \frac{p_i}{x^0} = \frac{\int_{B_i} \Omega}{\int_{A_0} \Omega}, \quad i = 1, \dots, \kappa. \)

### 4.2. Yukawa 耦合.

\(\nabla_i \Omega_0 = \alpha_i + \sum_{j=1}^\kappa \frac{\partial^2 \hat{F}_0}{\partial z^i \partial z^j} \beta^j \mod \beta^0.\)

\(\nabla_j \nabla_k \Omega_0 = \sum_{l=1}^\kappa \frac{\partial^3 \hat{F}_0}{\partial z^j \partial z^k \partial z^l} \beta^\ell \mod \beta^0.\)

\(Q(\nabla_i \Omega_0, \nabla_j \nabla_k \Omega_0) = \frac{\partial^3 \hat{F}_0}{\partial z^i \partial z^j \partial z^k}.\)

我们还有

\(Q(\nabla_i \Omega_0, \nabla_j \nabla_k \Omega_0) = \frac{\partial}{\partial z^i} Q(\Omega_0, \nabla_j \nabla_k \Omega_0) - Q(\Omega_0, \nabla_i \nabla_j \nabla_k \Omega_0) = -Q(\Omega_0, \nabla_i \nabla_j \nabla_k \Omega_0).\)

所以

\(\frac{\partial^3 \hat{F}_0}{\partial z^i \partial z^j \partial z^k} = -Q(\Omega_0, \nabla_i \nabla_j \nabla_k \Omega_0) = - \int_Y \Omega_0 \wedge \nabla_i \nabla_j \nabla_k \Omega_0.\)

通过下式定义 \(C \in \Gamma((T^*\mathcal{M}_B)^{\otimes 3} \otimes \mathcal{L}^2)\)

\(C_{ijk} = C(\frac{\partial}{\partial z^i}, \frac{\partial}{\partial z^j}, \frac{\partial}{\partial z^k}) := - \int_Y \Omega \wedge \nabla_i \nabla_j \nabla_k \Omega\)
\(= -(x^0)^2 \int_Y \Omega_0 \wedge \nabla_i \nabla_j \nabla_k \Omega_0 = (x^0)^2 \frac{\partial^3 \hat{F}_0}{\partial z^i \partial z^j \partial z^k}.\)

那么 \(C_{ijk}\) 关于 \(i,j,k\) 对称，因此

\(C \in \Gamma(\text{Sym}^3(T^*\mathcal{M}_B) \otimes \mathcal{L}^2).\)

定义

\(C_i^{jk} := C_{i m n} g^{mj} g^{kn}.\)

那么

\(\mathcal{C} := C_i^{jk} d\bar{z}^i \otimes \frac{\partial}{\partial z^j} \otimes \frac{\partial}{\partial z^k} \in \Omega^{0,1}(\mathcal{M}_B, (T\mathcal{M}_B)^{\otimes 2} \otimes \mathcal{L}^{-2}).\)

### 4.3. 属一自由能.

属一自由能 \(\mathcal{F}_1\) 是 Ray-Singer 扭率的线性组合。\(\mathcal{F}_1\) 的数学定义见 [8]。

### 4.4. 属 \(g \ge 2\) 自由能与全纯反常方程

Weil-Petersson 度量是 Kähler 度量，因此由全纯结构和 Weil-Petersson 度量定义的 \(T\mathcal{M}_B\) 上的 Chern 连接也是无扭率的。我们用第 3.8 节中的连接 \(D\) 来装备 \(\mathcal{L}^n = \mathbb{E}^{\boxtimes n}\)。这两个连接在张量丛上诱导连接

\((T^*\mathcal{M}_B)^{\otimes m} \otimes \mathcal{L}^k\)

对于任意整数 \(m,k\)。令 \(D\) 为由这些连接定义的协变导数。

特殊齐次坐标 \(x^0, x^1, \dots, x^\kappa\) 是真空线丛 \(\mathcal{L}\) 的局部全纯截面。对于 \(g \ge 2\),

\(\mathcal{F}_g(z, \bar{z}) \in \Gamma(\mathcal{M}_B, \mathcal{L}^{2-2g}).\)

极限

\(F_g(z) = \lim_{z \to -\sqrt{-1}\infty} (x^0)^{2g-2} \mathcal{F}_g(z, \bar{z})\)


是 \( U \) 上的全纯函数。非全纯截面 \( \mathcal{F}_g(z, \bar{z}) \) 满足以下全纯奇异方程（BCOV [4]）：

(4.3)
\[
\bar{\partial}_{\mathcal{F}} \mathcal{F}_g = \frac{1}{2} \mathcal{C}^{jk} \left( D_j D_k \mathcal{F}_{g-1} + \sum_{g_1+g_2=g \atop I_1 \sqcup I_2 = \underline{n}} D_I \mathcal{F}_{g_1} D_K \mathcal{F}_{g_2} \right).
\]

更准确地说，我们有

\[
DD\mathcal{F}_{g-1} + \sum_{g_1+g_2=g \atop g_1+g_2=g} D\mathcal{F}_{g_1} \otimes D\mathcal{F}_{g_2} \in \Gamma(\mathcal{M}_B, (T^*\mathcal{M}_B)^{\otimes 2} \otimes \mathcal{L}^{4-2g}),
\]
\[
\mathcal{C} \in \Omega^{0,1}(\mathcal{M}_B, (T\mathcal{M}_B)^{\otimes 2} \otimes \mathcal{L}^{-2}),
\]

其中 \( \mathcal{C} \) 由方程 (4.2) 定义。利用 \( T\mathcal{M}_B \) 与 \( T^*\mathcal{M}_B \) 之间的自然配对，我们得到

\[
\mathcal{C} \circ \left( DD\mathcal{F}_{g-1} + \sum_{g_1+g_2=g \atop g_1+g_2=g} D\mathcal{F}_{g_1} \otimes D\mathcal{F}_{g_2} \right) \in \Omega^{0,1}(\mathcal{M}_B, \mathcal{L}^{2-2g}).
\]

采用上述记号，全纯奇异方程 (4.3) 可以改写为以下无坐标形式：

(4.4)
\[
D''\mathcal{F}_g = \frac{1}{2} \mathcal{C} \circ \left( DD\mathcal{F}_{g-1} + \sum_{g_1+g_2=g \atop g_1+g_2=g} D\mathcal{F}_{g_1} \otimes D\mathcal{F}_{g_2} \right).
\]

### 4.5. B模型拓扑开弦与扩展全纯奇异方程.

令

\[
\Delta_{ij} := D_j D_i \mathcal{F}_{(0,1)}
\]

为盘势的二阶协变导数，并定义

\[
\Delta^i_j := g^{i\bar{k}} \overline{\Delta_{ki}}.
\]

则

\[
\Delta^i_{\bar{j}} d\bar{z}^{\bar{j}} \otimes \frac{\partial}{\partial z_j} \in \Omega^{0,1}(\mathcal{M}_B, T\mathcal{M}_B \otimes \mathcal{L}^{-1}).
\]

若 \( h > 0 \) 且 \( 2g - 2 + h > 0 \)，则

\[
\mathcal{F}_{(g,h)}(z, \bar{z}) \in \Gamma(\mathcal{L}^{2g-2-h}).
\]

极限

\[
\hat{F}_{(g,h)}(z) = \lim_{\bar{z} \to \infty} (w^h)^{2g-2+h} \mathcal{F}_{(g,h)}(z, \bar{z})
\]

是 \( U \) 上的全纯函数。非全纯截面 \( \mathcal{F}_{(g,h)}(z, \bar{z}) \) 满足以下扩展全纯奇异方程（Walcher [15]）

(4.5)
\[
\bar{\partial}_{\mathcal{F}} \mathcal{F}_{(g,h)} = \frac{1}{2} \mathcal{C}^{jk} \left( D_j D_k \mathcal{F}_{g-1,h} + \sum'_{g_1+g_2=g \atop h_1+h_2=h} D_I \mathcal{F}_{g_1,h_1} D_K \mathcal{F}_{g_2,h_2} \right) - \Delta^i_j D_j F_{g,h-1},
\]

其中求和 \( \sum' \) 排除不稳定情形 \( (g_i, h_i) = (0, 0), (0, 1) \)，且右边最后一项对应情形 \( (g_1, h_1) = (0, 1) \) 或 \( (g_2, h_2) = (0, 1) \)。

### 4.6. 镜像对称.

在镜像映射 $(i^1, ..., t^\kappa) = (z^1(q), ..., z^\kappa(q))$ 下，我们有以下镜像猜想：

- 对于任意 $i, j, k \in \{1, ..., \kappa\}$，  
  $$
  \frac{\partial^3 F_0}{\partial z^i \partial z^j \partial z^k}(z) = \frac{\partial^3 F_0^X}{\partial t^i \partial t^j \partial t^k}(t).
  $$
- 对于 $i = 1, ..., \kappa$，  
  $$
  \frac{\partial \tilde{F}_1}{\partial z^i}(z) = \frac{\partial F_1^X}{\partial t^i}(t).
  $$
  或者等价地，  
  $$
  dF_1 = dF_1^X.
  $$
- 对于 $g \ge 2$，  
  $$
  \tilde{F}_g(z) = F_g^X(t).
  $$
- 若 $h > 0$ 且 $2g - 2 + h > 0$，则  
  $$
  \tilde{F}_{(g,h)}(z) = F_{(g,h)}^{X,L}(t).
  $$

## 致谢

本笺基于作者在2018年6月4-9日于莫斯科举行的第6届模空间组合、簇代数与拓扑递归研讨会，以及2018年5月21日至6月1日于犹他州斯诺伯德举行的“穿越计数几何中的墙壁”会议上的演讲。作者衷心感谢这些活动的组织者邀请其作为演讲者参加。作者还谨感谢 Bohan Fang、Sheldon Katz、Zhengyu Zong 以及匿名评审员对本笺早期版本提出的有益意见。

## 参考文献

- [1] Mina Aganagic, Vincent Bouchard, and Albrecht Klemm, _拓扑弦与（近似）模形式_, Comm. Math. Phys. **277** (2008), no. 3, 771-819, DOI 10.1007/s00220-007-0383-3. MR2365453
- [2] Murad Alim and Jean Dominique Lengyel, _（开）拓扑弦的多项式能量_, J. High Energy Phys. **10** (2007), 045, 13, DOI 10.1088/1126-6708/2007/10/045. MR2375033
- [3] Murad Alim, Emanuel Scheidegger, Shing-Tung Yau, and Jie Zhou, _特殊多项式环、准模形式与拓扑弦对偶_, Adv. Theor. Math. Phys. **18** (2014), no. 2, 401-467. MR3273318
- [4] M. Bershadsky, S. Cecotti, H. Ooguri, and C. Vafa, _Kodaira-Spencer 理论与量子弦振幅的精确结果_, Comm. Math. Phys. **165** (1994), no. 2, 311-427. MR1301851
- [5] Giulio Bonelli and Alessandro Tanzini, _开弦模空间的全纯奇异性_, J. High Energy Phys. **10** (2007), 060, 17, DOI 10.1088/1126-6708/2007/10/060. MR2357918
- [6] Philip Candelas and Xenia de la Ossa, _镜像对称与模空间几何_, Mathematical Surveys and Monographs, vol. 68, American Mathematical Society, Providence, RI, 1999. MR1677117
- [7] Hao Fang and Zhengyu Liu, _Calabi-Yau 模空间上的广义 Hodge 度量与 BCOV 扭率_, J. Reine Angew. Math. **588** (2005), 49-69, DOI 10.1515/crll.2005.2005.588.49. MR2196728
- [8] Hao Fang, Zhiqin Lu, and Ken-Ichi Yoshikawa, _Calabi-Yau 三重的解析扭率_, J. Differential Geom. **80** (2008), no. 2, 175-259. MR2454893
- [9] Kentaro Hori, Sheldon Katz, Albrecht Klemm, Rahul Pandharipande, Richard Thomas, Cumrun Vafa, Ravi Vakil, and Eric Zaslow, _镜像对称_, Clay Mathematics Monographs, vol. 1, American Mathematical Society, Providence, RI; Clay Mathematics Institute, Cambridge, MA, 2003. With a preface by Vafa. MR2003030
- [10] Yukiko Konishi and Satoshi Minabe, _关于 Walcher 扩展全纯奇异方程的解_, Commun. Number Theory Phys. **1** (2007), no. 3, 579-603. DOI 10.4310/CNTP.2007.v1.n3.a5. MR2385247
- [11] Atsushi Kanazawa and Jie Zhou, _BCOV 全纯奇异方程讲义_, Calabi-Yau 多态：算术、几何与物理, Fields Inst. Monogr., vol. 34, Fields Inst. Res. Math. Sci., Toronto, ON, 2015, pp. 445-473. DOI 10.1007/978-1-4939-2830-9_13. MR3409783
- [12] R. Pandharipande, _Gromov-Witten 理论中的三个问题_, Proceedings of the International Congress of Mathematicians, Vol. II (Beijing, 2002), Higher Ed. Press, Beijing, 2002, pp. 503-512. MR1957060
- [13] Andrew Strominger, _特殊几何_, Comm. Math. Phys. **133** (1990), no. 1, 163-180. MR1071240
- [14] Gang Tian, _紧致 Calabi-Yau 多态普遍变形空间的光滑性及其 Petersson-Weil 度量_, Mathematical aspects of string theory (San Diego, Calif., 1986), Adv. Ser. Math. Phys., vol. 1, World Sci. Publishing, Singapore, 1987, pp. 629-646. MR915841
- [15] Johannes Walcher, _开拓扑弦理论中的扩展全纯奇异性与环振幅_, Nuclear Phys. B **817** (2009), no. 3, 167-207. DOI 10.1016/j.nuclphysb.2009.02.006. MR2525663
- [16] Satoshi Yamaguchi and Shing-Tung Yau, _拓扑弦配分函数作为多项式_, J. High Energy Phys. **7** (2004), 047, 20, DOI 10.1088/1126-6708/2004/07/047. MR2095047

哥伦比亚大学数学系，纽约百老汇 2990 号，纽约，纽约 10027
_电子邮件地址_: `ccli@math.columbia.edu`

# 本系列精选出版书目

- 763 Tyler J. Jarvis 和 Nathan Priddis，编，奇点、镜像对称与测线性西格玛模型，2021
- 760 Olivier Collin, Stefan Friedl, Cameron Gordon, Stephan Tillmann, 和 Liam Watson，编，低维拓扑中的特征，2020
- 759 Omayra Ortega, Emilie Davie Lawrence, 和 Edray Herber Goins，编，美国数学家协会可爱周年庆典，2020
- 758 Jan Šťovíček 和 Jan Trlifaj，编，表示理论及其 beyond，2020
- 757 Kaïs Ammari 和 Stéphane Gerbi，编，识别与控制：一些新挑战，2020
- 756 Joeri Van der Veken, Alfonso Carriazo, Iko Dimitrić, Yun Myung Oh, Bogdan D. Suceavă, 和 Luc Vrancken，编，子流形几何，2020
- 755 Marion Scheepers 和 Ondřej Zindulka，编，Borel 猜想百年，2020
- 754 Susanne C. Brenner, Igor Shparlinski, Chi-Wang Shu, 和 Daniel B. Szyld，编，《计算数学》75 年，2020
- 753 Matthew Krauel, Michael Tuite, 和 Gaywalee Yamskulna，编，顶点代数、数论及相关主题，2020
- 752 Samuel Coskey 和 Grigor Sargsyan，编，集合论趋势，2020
- 751 Ashish K. Srivastava, André Leroy, Ivo Herzog, 和 Pedro A. Guil Asensio，编，代数中的范畴、同调与组合方法，2020
- 750 A. Bourhim, J. Mashreghi, L. Oubbi, 和 Z. Abdelali，编，线性与多重线性代数及函数空间，2020
- 749 Guillermo Cortiñas 和 Charles A. Weibel，编，代数、分析与拓扑中的 K-理论，2020
- 748 Donatella Danielli 和 Irina Mitrea，编，调和分析与偏微分方程的进展，2020
- 747 Paul Brüllard, Carlos Ortiz Marrero, 和 Julia Plavnik，编，物质的拓扑相位与量子计算，2020
- 746 Erica Flapan 和 Helen Wong，编，生物聚合物的拓扑与几何，2020
- 745 Federico Binda, Marc Levine, Manh Toan Nguyen, 和 Oliver Röndigs，编，动机同伦理论与精细计数几何，2020
- 744 Pieter Moree, Anke Pohl, L'ubomír Snoha, 和 Tom Ward，编，动力学：拓扑与数，2020
- 743 H. Garth Dales, Dmitry Khavinson, 和 Javad Mashreghi，编，复分析与谱理论，2020
- 742 Francisco-Jesús Castro-Jiménez, David Bradley Massey, Bernard Teissier, 和 Meral Tosun，编，奇点全景，2020
- 741 Houssam Abdul-Rahman, Robert Sims, 和 Amanda Young，编，数学物理中的分析趋势，2020
- 740 Alina Bucur 和 David Zureick-Brown，编，算术几何中的分析方法，2019
- 739 Yaiza Canzani, Linan Chen, 和 Dmitry Jakobson，编，几何、拓扑与谱理论中的概率方法，2019
- 738 Shrikrishna G. Dani, Surender K. Jain, Jugal K. Verma, 和 Meenakshi P. Wasadikar，编，代数与代数几何的贡献，2019
- 737 Fernanda Botelho，编，算子理论及其应用的近期趋势，2019




本卷收录了2018年5月在犹他州斯诺伯德举办的“枚举几何中的穿墙术”（Crossing the Walls in Enumerative Geometry）研讨会的论文集。该书收录了一系列关于镜像对称、量化奇异性理论（FJRW理论）和测距线性西格玛模型的说明性文章和研究文章。

大部分说明性著作基于研讨会上举办的入门讲座系列，为研究生提供了镜像对称和奇异性理论中一些基础主题的通俗易懂的入门介绍，涵盖准映射、定位、测距线性西格玛模型（GLSM）、虚类、余截定位、p-场以及斋藤的原始形式。这些文章帮助读者从代数几何的标准研究生课程跨越到该领域激动人心的前沿研究。

本卷还收录了几位领先研究人员的多篇研究文章，展示了该领域的最新进展。

