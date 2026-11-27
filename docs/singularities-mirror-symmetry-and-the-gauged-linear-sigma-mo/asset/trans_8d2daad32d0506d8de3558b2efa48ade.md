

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

