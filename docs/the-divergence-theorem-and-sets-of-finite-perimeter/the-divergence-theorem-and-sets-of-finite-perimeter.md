# 散度定理与有限周长集




# 散度定理与有限周长集

# 纯数学与应用数学

专著、教科书与讲义丛书

## 执行编辑

- Earl J. Taft
  *罗格斯大学*
  *新泽西州皮斯卡特维*
- Zuhair Nashed
  *中佛罗里达大学*
  *佛罗里达州奥兰多*

## 编委会

- Jane Cronin
  *罗格斯大学*
- Freddy van Oystaeyen
  *比利时安特卫普大学*
- S. Kobayashi
  *加利福尼亚大学伯克利分校*
- Donald Passman
  *威斯康星大学麦迪逊分校*
- Marvin Marcus
  *加利福尼亚大学圣塔芭芭拉分校*
- Fred S. Roberts
  *罗格斯大学*
- W. S. Massey
  *耶鲁大学*
- David L. Russell
  *弗吉尼亚理工学院暨州立大学*
- Anil Nerode
  *康奈尔大学*
- Walter Schempp
  *锡根大学*

# 纯数学与应用数学专著与教科书

## 近期书目

- Marwan Moubachir 与 Jean-Paul Zolésio，《移动形状分析与控制：流体结构相互作用的应用》（2006）
- Alfried Geroldinger 与 Franz Halter-Koch，《非唯一因子分解：代数、组合与分析理论》（2006）
- Kevin J. Hastings，《使用 Mathematica® 的运筹学数学导论，第二版》（2006）
- Robert Carlson，《实分析具体导论》（2006）
- John Dauns 与 Yiqiang Zhou，《模的类》（2006）
- N. K. Govil、H. N. Mhaskar、Ram N. Mohapatra、Zuhair Nashed 与 J. Szabados，《插值与逼近的前沿》（2006）
- Luca Lorenzi 与 Marcello Bertoldi，《马尔可夫半群的分析方法》（2006）
- M. A. Al-Gwaiz 与 S. A. Elsanousi，《实分析基础》（2006）
- Theodore G. Faticoni，《无挠有限秩群的直和分解》（2007）
- R. Sivaramakrishnan，《代数中的若干数论插曲》（2006）
- Aderemi Kuku，《表示论与高阶代数 K-理论》（2006）
- Robert Piziak 与 P. L. Odell，《矩阵理论：从广义逆到若尔当标准形》（2007）
- Norman L. Johnson、Vikram Jha 与 Mauro Biliotti，《有限平移平面手册》（2007）
- Lieven Le Bruyn，《非交换几何与 Cayley-smooth 序》（2008）
- Fritz Schwarz，《用于求解常微分方程的算法李理论》（2008）
- Jane Cronin，《常微分方程：导论与定性理论，第三版》（2008）
- Su Gao，《不变描述集合论》（2009）
- Christopher Apelian 与 Steve Surace，《实分析与复分析》（2010）
- Norman L. Johnson，《展形与平行构型的组合学》（2010）
- Lawrence Narici 与 Edward Beckenstein，《拓扑向量空间，第二版》（2010）
- Moshe Sniedovich，《动态规划：基础与原理，第二版》（2010）
- Drumi D. Bainov 与 Snezhana G. Hristova，《具有最大值的微分方程》（2011）
- Will Freeden，《超调和格点理论》（2011）
- Murray R. Bremner，《格基约化：LLL 算法及其应用导论》（2011）
- Clifford Bergman，《泛代数：基础与精选主题》（2011）
- A. A. Martynyuk 与 Yu. A. Martynyuk-Chernienko，《不确定动力系统：稳定性与运动控制》（2012）
- Washek F. Pfeffer，《散度定理与有限周长集》（2012）

献给 Lida，感谢她的爱
以及一生的陪伴

## 关于作者

**Washek F. Pfeffer** 是加州大学戴维斯分校的荣誉数学教授。他出生于捷克斯洛伐克（现捷克共和国）的布拉格，并在查理大学学习数学（1955-1960年）。1965年，他移民美国，1966年在马里兰大学帕克分校获得博士学位。Pfeffer 博士曾在布拉格的捷克斯洛伐克科学院工作，并曾在斯德哥尔摩的皇家理工学院、乔治·华盛顿大学、加州大学伯克利分校、阿克拉的加纳大学和沙特阿拉伯达兰的法赫德国王大学任教。1994-95年，他在查理大学担任富布莱特讲席教授。他的主要研究领域是分析和拓扑。Pfeffer 博士是美国和瑞典数学学会的成员，并且是查理大学理论研究中心学术委员会的荣誉成员。目前，他是亚利桑那大学数学系的特约研究员。他著有《积分与测度》（Marcel Dekker, 1977）、《黎曼积分方法》以及《求导与积分》（Cambridge University Press, 1993年和2001年）等书籍。

## 前言

散度定理及其推导出的分部积分公式是数学分析中最常用的工具之一。在其基本形式中，即对于定义在简单几何对象（如矩形、圆柱体、球体等）邻域内的光滑向量场，散度定理在许多微积分教科书中都有介绍。其证明通过对一维微积分基本定理的简单应用以及重复的黎曼积分即可得到。当考虑更一般的情况时，会产生相当大的困难。使用勒贝格积分是必要的，但这只是漫长斗争中的第一步。我们将问题分为三个部分。

- 扩展散度定理成立的简单集合上的向量场族。
- 扩展利普希茨向量场成立散度定理的集合族。
- 证明当向量场和集合同时扩展时的散度定理。

在这些部分中，(2)部分无疑是复杂的。虽然许多数学家对此做出了贡献，但以 Caccioppoli、De Giorgi 等为代表的意大利学派通过定义有界变差集合（BV 集合）获得了完整的解决方案。(3)部分的主要贡献来自 Federer，他证明了 BV 集合和利普希茨向量场的散度定理。虽然(1)-(3)部分可以合并，但单独处理它们有助于阐明内容。

我们从局部简单的集合开始——二进立方体的有限并集，称为二进图形。结合 Henstock 和 McShane 的思想以及 Jurkat 的组合论证，我们建立了定义在二进图形上非常一般的向量场的散度定理。证明仅涉及勒贝格积分和豪斯多夫测度的基本性质。散度定理的一个简单推论是强大的分部积分公式。它得出关于柯西-黎曼方程、拉普拉斯方程和极小曲面方程的可去集的结果。

下一个目标是从二进图形过渡到 BV 集合。为了增强直觉，我们的出发点是周长的几何定义。一个集合的周长是其本质边界的余维一豪斯多夫测度。有限周长集合的几个性质直接从定义推导出来。更深层的结果基于等效的分析定义。

按照标准陈述，如果一个可积函数的分布梯度是有限变差的取值于向量值的测度，我们说该函数有界变差，或为 BV 函数。BV 函数的变差定义为其分布梯度的变差。指示函数为 BV 函数的集合称为 BV 集合。BV 集合的变差是其指示函数的变差。

尽管我们主要关注 BV 集合，但既不可能也不希望将它们与 BV 函数分开。通常先证明关于 BV 函数的结果更容易，然后将相应的关于 BV 集合的结果作为推论陈述。BV 集合与 BV 函数之间的联系是共面积公式，它连接函数的变差与其水平集的变差。我们的目标是通过对可测集合的周长与其变差相等来证明几何定义和分析定义的等价性。BV 集合的各种有用结果源自两种定义之间的相互作用。贯穿全书，我们直接从定义推导 BV 函数的性质，而不引用 Sobolev 空间的相应性质。本文不讨论 Sobolev 空间，也不需要关于它们的先验知识。

一旦定义了 BV 集合并确立了其主要性质，将我们证明的二进图形散度定理应用于 BV 集合就相对容易了。主要工具由 Giacomelli 和 Tamanini 提出，由具有特殊性质的 BV 子集逼近任意 BV 集合组成。最后，我们将散度定理扩展到一族具有控制增长的无界向量场。

我们特别注意连续向量场及其弱散度。基于 Bourgain 和 Brezis 的思想，我们刻画了散度方程 $\text{div } v = F$ 具有连续弱解的分布 $F$ ——这是 T. De Pauw 和作者的近期合作工作。

我们的所有结果和证明完全依赖于勒贝格积分。不涉及类似 Henstock 和 Kurzweil 广义黎曼积分的奇异积分。尽管如此，我们使用的一些技术受到这些积分研究的启发。我们尽力为所有声明提供完整且详细的证明。只有少数标准事实在没有证明的情况下引用，在这种情况下，我们总是提供精确的参考文献。本书分为三个部分，大致对应于上面列出的(1)-(3)部分。我们相信章节的标题具有足够的描述性。我们认为边缘的结果和评论以小号字体呈现。然而，边缘并不意味着不重要；小字中可以找到增强正文的有用内容。

前两章，涉及二进图形，相当基础。除了豪斯多夫测度的非常基本的性质外，它们应该对刚开始研究生阶段的学生是易懂的。本书其余部分预设了相当于第一年研究生分析课程的知识。此外，还期望对豪斯多夫测度和分布有一些了解。最后两章运用了函数分析的基本结果。我们的介绍很大程度上得益于优秀的教科书 [29, 75] 和专著 [1, 33]，它们可以作为有用的参考。

在准备本文期间，我很大程度上受益于与 L. Ambrosio, P. Bonafà, G.D. Chakerian, T. De Pauw, D.B. Fuchs, N. Fusco, R.J. Gardner, G. Gruenhage, Z. Nashed, M. Silhavy, S. Solecki, V. Sverak, B.S. Thomson 和 M. Torres 的讨论。我感谢 W.G. McCallum 给我提供了亚利桑那大学数学系特约研究员的职位；它使我能够使用大学设施，特别是大学图书馆。

出版商提供的编辑帮助是无价的。在这方面，我要感谢 K. Craig, M. Dimont, S. Kumar, S. Mortkert 和 R. Stern。

W.F.P.
亚利桑那州图森
2012年2月



# 第 1 部分

# 二进图形

# 第 1 章

# 预备知识

我们建立记号与术语，并给出一些将在全书中使用的基本事实。若干著名定理将被陈述而不加证明；然而，对于那些我们没有找到方便参考资料的结果，我们给出详细证明。一般而言，读者应已具备本章所介绍概念的一些预备知识。

## 1.1. 设定

所有整数构成的集合和所有正整数构成的集合分别记为 $\mathbb{Z}$ 和 $\mathbb{N}$。符号 $\mathbb{Q}$、$\mathbb{R}$ 和 $\mathbb{C}$ 分别表示所有有理数、实数和复数构成的集合。所有正实数构成的集合和所有正有理数构成的集合分别记为 $\mathbb{R}_+$ 和 $\mathbb{Q}_+$。除非另有说明，本文所说的*数*总是指实数。$\bar{\mathbb{R}} := \mathbb{R} \cup \{\pm\infty\}$ 的元素称为*扩展实数*。在 $\bar{\mathbb{R}}$ 中，我们考虑通常的序和拓扑，并定义如下代数运算：

$$
\begin{aligned}
a + \infty &:= +\infty + a := +\infty \quad \text{for } a > -\infty, \\
a - \infty &:= -\infty + a := -\infty \quad \text{for } a < +\infty, \\
a \cdot (\pm\infty) &:= \begin{cases} \pm\infty & \text{if } a > 0, \\ \mp\infty & \text{if } a < 0, \\ 0 & \text{if } a = 0. \end{cases}
\end{aligned}
$$

在多处，我们写 $P := Q$ 而不是 $P = Q$，以强调 $P$ 是*定义为*等于 $Q$ 这一事实。全文中，符号 $\infty$ 表示 $+\infty$。除非另有说明，$\varepsilon \to 0$ 表示 $\varepsilon \to 0^+$。

有限集和可数无限集称为*可数集*。我们说集族 $\mathcal{E}$ *覆盖*集合 $E$，或称 $\mathcal{E}$ 是 $E$ 的*覆盖*，如果 $E \subset \bigcup \mathcal{E}$。对任意一对集合 $A$ 和 $B$，集合

$$
A \triangle B := (A - B) \cup (B - A) = A \cup B - A \cap B
$$

称为 $A$ 与 $B$ 的*对称差*。

本文所说的函数总是指*扩展实值*函数。*有限函数*是实值的。若函数 $f$ 恒等于 $c \in \mathbb{R}$，则记 $f \equiv c$。当不会产生混淆时，同一符号既表示定义在集合 $A$ 上的函数 $f$，也表示它在集合 $B \subset A$ 上的限制 $f|_B$。对于定义在集合 $E$ 上的函数 $f$ 和 $t \in \mathbb{R}$，我们令

$$
\{f > t\} := \{x \in E : f(x) > t\},
$$

并类似地定义集合 $\{f \geq t\}$、$\{f < t\}$ 等。集合 $\{f = 0\}$ 称为 $f$ 的*零集*。进一步，我们令

$$
f^{+} := \max\{f, 0\} \quad \text{and} \quad f^{-} := \max\{-f, 0\},
$$

并注意 $f = f^{+} - f^{-}$ 且 $|f| = f^{+} + f^{-}$。$f$ 在 $x \in E$ 处的值可交替记为 $f(x)$、$f[x]$ 和 $(f, x)$。

对于 $m \in \mathbb{N}$，以及 $\mathbb{R}^m$ 中的 $x := (\xi_1, \dots, \xi_m)$ 和 $y := (\eta_1, \dots, \eta_m)$，

$$
x \cdot y := \sum_{i=1}^{m} \xi_i \eta_i \quad \text{and} \quad |x| := \sqrt{x \cdot x}.
$$

在 $\mathbb{R}^m$ 中，我们仅使用由范数 $|x|$ 诱导的欧氏度量。集合 $E \subset \mathbb{R}^m$ 的直径、闭包、内部和边界分别记为 $d(E)$、$\text{cl } E$、$\text{int } E$ 和 $\partial E$。集合 $A, B \subset \mathbb{R}^m$ 之间的距离记为 $\text{dist}(A, B)$；若 $A = \{x\}$ 是单点集，则记为 $\text{dist}(x, B)$。给定 $E \subset \mathbb{R}^m$ 和 $r \in \mathbb{R}_+$，我们令

$$
U(E, r) := \{x \in \mathbb{R}^m : \text{dist}(x, E) < r\}, \quad B(E, r) := \{x \in \mathbb{R}^m : \text{dist}(x, E) \leq r\}.
$$

若 $E = \{x\}$ 是单点集，则集合

$$
U(x, r) := U(\{x\}, r) \quad \text{and} \quad B(x, r) := B(\{x\}, r)
$$

分别是 $\mathbb{R}^m$ 中以 $x$ 为中心、半径为 $r$ 的*开球*和*闭球*。对于一对集合 $A, B \subset \mathbb{R}^m$，符号 $A \Subset B$ 表示 $\text{cl } A$ 是 $\text{int } B$ 的*紧*子集。

给定 $E \subset \mathbb{R}^m$ 和 $s \in \mathbb{N}$，我们用 $C(E; \mathbb{R}^s)$ 表示所有连续映射 $\phi : E \to \mathbb{R}^s$ 构成的线性空间。我们令 $C(E) := C(E; \mathbb{R})$，并注意根据这一定义，所有连续函数都是实值的。

与 $\mathbb{R}^m$ 中一对不相交闭子集 $A, B$ 相伴的*Urysohn 函数*是函数 $\mathbf{u}_{A, B} \in C(\mathbb{R}^m)$，其定义公式为

$$
\mathbf{u}_{A, B}(x) := \frac{\text{dist}(x, B)}{\text{dist}(x, A) + \text{dist}(x, B)}, \quad x \in \mathbb{R}^m. \quad (1.1.1)
$$

**定理 1.1.1**（Tietze）。设 $C \subset \mathbb{R}^m$ 是闭集。每个连续映射 $\phi : C \to \mathbb{R}^s$ 都有连续延拓 $\psi : \mathbb{R}^m \to \mathbb{R}^s$。

证明。由于 $\phi$ 有连续延拓当且仅当其每个坐标分量都有连续延拓，因此只需证明每个连续函数 $f : C \to \mathbb{R}$ 都有连续延拓 $g : \mathbb{R}^m \to \mathbb{R}$。现在 $\mathbb{R}$ 同胚于开区间 $(-1, 1)$，例如通过严格递增连续函数 $\phi : x \mapsto \frac{2}{\pi} \tan^{-1} x : \mathbb{R} \to (-1, 1)$。因此我们可以假设 $f : C \to (-1, 1)$。设 $\mathbf{u}_{C_{1-}, C_{1+}}$ 是与

$$
C_{1\pm} := \{x \in C : \pm f(x) \geq 1/3\}.
$$

相伴的 Urysohn 函数。若 $g_1 := \frac{1}{3} - \frac{2}{3} \mathbf{u}_{C_{1-}, C_{1+}}$，则

$$
|g_1(x)| \leq 3^{-1} \text{ for all } x \in \mathbb{R}^m; \quad |f(x) - g_1(x)| \leq 3^{-1} \text{ for all } x \in C.
$$

接着令 $f_1 = f - g_1$，并设 $\mathbf{u}_{C_{2-}, C_{2+}}$ 是与

$$
C_{2\pm} := \{x \in C : \pm f_1(x) \geq 3^{-2}\}.
$$

相伴的 Urysohn 函数。若 $g_2 := \frac{1}{3^2} - \frac{2}{3^2} \mathbf{u}_{C_{2-}, C_{2+}}$，则

$$
|g_2(x)| \leq 3^{-2} \text{ for all } x \in \mathbb{R}^m; \quad |f(x) - g_1(x) - g_2(x)| \leq 3^{-2} \text{ for all } x \in C.
$$

递归地继续，我们定义函数 $g_k \in C(\mathbb{R}^m)$，使得对 $k = 1, 2, \dots$ 有 $|g_k| \leq 3^{-k}$ 且 $|f - \sum_{j=1}^k g_j| \leq 3^{-k}$。显然，$g := \sum_{k=1}^{\infty} g_k$ 属于 $C(\mathbb{R}^m)$ 并且延拓 $f$。$\square$

**推论 1.1.2。** 设 $\Omega \subset \mathbb{R}^m$ 是开集，且 $C \subset \Omega$ 是闭集。每个连续映射 $\phi : C \to \mathbb{R}^s$ 都有连续延拓 $\theta : \mathbb{R}^m \to \mathbb{R}^s$，使得 $\text{cl } \{\theta \neq 0\} \subset \Omega$。

证明。由 Tietze 定理，$\phi$ 有连续延拓 $\psi : C \to \mathbb{R}^s$。令 $f = \mathbf{u}_{C, \mathbb{R}^m - \Omega}$ 为与 $C$ 和 $\mathbb{R}^m - \Omega$ 相伴的 Urysohn 函数，并令 $D = \{f \leq 1/2\}$。注意 $C \subset \mathbb{R}^m - D \subset \text{cl}(\mathbb{R}^m - D) \subset \Omega$。若 $\mathbf{u}_{C, D}$ 是与 $C$ 和 $D$ 相伴的 Urysohn 函数，则 $\theta = \mathbf{u}_{C, D} \psi$ 即为所求延拓。$\square$

若 $\Omega \subset \mathbb{R}^m$ 是开集且 $k \in \mathbb{N}$，则 $C^k(\Omega; \mathbb{R}^s)$ 表示从 $\Omega$ 到 $\mathbb{R}^s$ 的所有映射 $\phi = (f_1, \dots, f_s)$ 构成的线性空间，其中每个 $f_i : \Omega \to \mathbb{R}$ 都具有阶数小于或等于 $k$ 的连续偏导数。我们令

$$
C^\infty(\Omega; \mathbb{R}^s) = \bigcap_{k=1}^{\infty} C^k(\Omega; \mathbb{R}^s),
$$

并分别将 $C^k(\Omega; \mathbb{R}^s)$ 和 $C^\infty(\Omega; \mathbb{R}^s)$ 的元素称为从 $\Omega$ 到 $\mathbb{R}^s$ 的 $C^k$ 映射和 $C^\infty$ 映射。对于 $C(E)$、$C^k(\Omega; \mathbb{R})$ 和 $C^\infty(\Omega; \mathbb{R})$，我们分别记作 $C(E)$、$C^k(\Omega)$ 和 $C^\infty(\Omega)$。$C^k(\Omega)$ 和 $C^\infty(\Omega)$ 的元素分别称为定义在 $\Omega$ 上的 $C^k$ 函数和 $C^\infty$ 函数。

设 $E \subset \mathbb{R}^m$ 且 $\phi : E \to \mathbb{R}^*$。$E$ 的示性函数 $\chi_E$ 和 $\phi$ 的零延拓 $\bar{\phi}$ 由以下公式定义：

$$
\chi_E(x) := \begin{cases} 1 & \text{if } x \in E, \\ 0 & \text{if } x \in \mathbb{R}^m - E, \end{cases} \quad \bar{\phi}(x) := \begin{cases} \phi(x) & \text{if } x \in E, \\ 0 & \text{if } x \in \mathbb{R}^m - E, \end{cases}
$$

分别。$\phi$ 的支集是集合 $\text{spt } \phi := \text{cl}\{ \phi \neq 0 \}$。

设 $\Omega \subset \mathbb{R}^m$ 是开集。所有满足 $\text{spt } \phi \Subset \Omega$ 的 $\phi \in C(\Omega; \mathbb{R}^*)$ 构成的线性空间记为 $C_c(\Omega; \mathbb{R}^*)$。空间 $C_c(\Omega)$、$C_c^k(\Omega; \mathbb{R}^*)$、$C_c^\infty(\Omega; \mathbb{R}^*)$ 等类似地定义。我们总是将 $\phi \in C_c(\Omega; \mathbb{R}^*)$ 与其零延拓 $\bar{\phi} \in C_c(\mathbb{R}^m; \mathbb{R}^*)$ 等同。这一简单约定不会引起混淆，并使以下包含关系成立：

$$
\begin{aligned}
C_c(U; \mathbb{R}^*) &\subset C_c(\Omega; \mathbb{R}^*) \subset C_c(\mathbb{R}^m; \mathbb{R}^*), \\
C_c^k(U; \mathbb{R}^*) &\subset C_c^k(\Omega; \mathbb{R}^*) \subset C_c^k(\mathbb{R}^m; \mathbb{R}^*) \quad (1.1.2)
\end{aligned}
$$

其中 $U \subset \Omega$ 是开集，且 $k = 1, 2, \dots, \infty$。

在本书中，环境空间始终是 $\mathbb{R}^n$，其中 $n \geq 1$ 是固定整数。我们用 $\{e_1, \dots, e_n\}$ 表示 $\mathbb{R}^n$ 中的标准基，即

$$
e_i := (0, \dots, 1 \underset{i\text{-th place}}{\dots}, 0), \quad i = 1, \dots, n.
$$

沿 $e_i$ 方向的投影是线性映射

$$
\pi_i : x \mapsto \sum_{j \neq i} (x \cdot e_j) e_j : \mathbb{R}^n \to \mathbb{R}^n.
$$

由于集合 $\Pi_i := \pi_i(\mathbb{R}^n)$ 是 $\mathbb{R}^n$ 的线性子空间，其基为

$$
e_1, \dots, e_{i-1}, e_{i+1}, \dots, e_n,
$$

因此它同构于 $\mathbb{R}^{n-1}$。对每个 $x \in \Pi_i$，集合 $\pi_i^{-1}(x)$ 等距于 $\mathbb{R}$。因此，在方便时，我们默认将空间 $\Pi_i$ 与 $\mathbb{R}^{n-1}$ 等同，并将集合 $\pi_i^{-1}(x)$ 与 $\mathbb{R}$ 等同。注意，若 $n=1$，则对每个 $x \in \mathbb{R}^1$ 有 $\pi_1(x) = 0$，因此 $\pi_1(\mathbb{R}^1) = \{0\}$。

$\mathbb{R}^n$ 中的一个胞腔是集合 $A := \prod_{j=1}^n [a_j, b_j]$，其中 $a_j < b_j$ 是实数。若 $b_1 - a_1 = \dots = b_n - a_n$，则胞腔 $A$ 称为*立方体*。*图形*是胞腔的有限并（可能为空）。一个 $k$-立方体是如下形式的立方体

$$
\prod_{j=1}^n [i_j 2^{-k}, (i_j + 1) 2^{-k}]
$$

其中 $k$ 和 $i_1, \dots, i_n$ 是整数。所有 $k$-立方体构成的族记为 $\mathfrak{D}_k$，而并集 $\mathfrak{DC} := \bigcup_{k \in \mathbb{Z}} \mathfrak{D}_k$ 的元素称为*二进立方体*。*二进图形*是二进立方体的有限并（可能为空）。$\mathbb{R}^n$ 中所有二进图形构成的族记为 $\mathfrak{DF}$。

在若干处，我们会使用未指定的正常数，它们依赖于某些参数，例如维数 $n$。如果 $\kappa$ 是一个*仅*依赖于


对于参数 $p_1, \ldots, p_k$，我们记 $\kappa = \kappa(p_1, \ldots, p_k)$。除少数例外，我们不使用通用常数。表示常数的符号与上下文相关：出现在不同上下文中的不同常数常用相同的符号表示。

## 1.2. 拓扑

本书所考虑的所有拓扑都假定是豪斯多夫拓扑。若 $\mathcal{T}$ 和 $\mathcal{S}$ 是集合 $X$ 中的拓扑，且 $\mathcal{T} \subset \mathcal{S}$，我们称 $\mathcal{S}$ 比 $\mathcal{T}$ 大，等价地，称 $\mathcal{T}$ 比 $\mathcal{S}$ 小。在拓扑空间 $(X, \mathcal{T})$ 中，$E \subset X$ 的闭包记为 $\operatorname{cl}_{\mathcal{T}} E$。除非另有说明，每个 $Y \subset X$ 都赋予子空间拓扑。

设 $X$ 是拓扑空间。若集合 $E \subset X$ 是 $X$ 的可数多个开子集的交，则称 $E$ 是 $G_\delta$ 集。$X$ 中的博雷尔集是 $X$ 中包含 $X$ 的所有开子集的最小 $\sigma$-代数的元素。从 $X$ 到拓扑空间 $Y$ 的映射 $\phi$ 称为博雷尔可测的，或简称博雷尔的，如果
$$ \phi^{-1}(B) := \{x \in X : \phi(x) \in B\} $$
对每个博雷尔集 $B \subset Y$ 都是 $X$ 的博雷尔子集。

拓扑空间 $X$ 的子集 $E$ 称为序列闭的，如果 $E$ 中每个在 $X$ 中收敛的序列 $\{x_k\}$ 都收敛于某个 $x \in E$。$X$ 的每个闭子集都是序列闭的，但反之不成立；见下面的例 1.2.1。若逆命题成立，即若每个序列闭集 $E \subset X$ 都是闭的，则称空间 $X$ 是序列空间。$X$ 的所有闭子集和所有开子集都是序列的。从序列空间 $X$ 到任意拓扑空间 $Y$ 的映射 $\phi$ 是连续的，只要
$$ \lim \phi(x_k) = \phi(\lim x_k) $$
对 $X$ 中每个收敛序列 $\{x_k\}$ 成立。每个第一可数空间都是序列空间，但反之不成立；见例 10.3.4。

**例 1.2.1.** 设 $\omega_1$ 是第一个不可数序数，并设 $X$ 是所有小于或等于 $\omega_1$ 的序数构成的空间，配备序拓扑。集合 $E = X - \{\omega_1\}$ 是序列闭的，但不是闭的。

除非另有说明，线性空间是 $\mathbb{R}$ 上的线性空间。设 $X$ 是线性空间。$X$ 的零元素记为 $0$，并且
$$ A + B := \{x + y : x \in A \text{ and } y \in B\} \quad \text{and} \quad tA := \{tx : x \in A\} $$
对 $A, B \subset X$ 和 $t \in \mathbb{R}$ 成立。通常
$$ -A := (-1)A \quad \text{and} \quad x + A := \{x\} + A $$
对 $x \in X$ 成立。集合 $C \subset X$ 称为

- *吸收的*，如果 $X = \bigcup\{tC : t \in \mathbb{R}\}$，
- *对称的*，如果 $-C = C$，
- *凸的*，如果对每个 $0 \le t \le 1$ 有 $tC + (1-t)C \subset C$。

集合 $E \subset X$ 的线性包，或凸包，分别是 $X$ 中包含 $E$ 的所有线性子空间的交，或 $X$ 中包含 $E$ 的所有凸子集的交。

若 $X$ 中的拓扑使得映射
$$ (x,y) \mapsto x+y : X \times X \to X \quad \text{and} \quad (t,x) \mapsto tx : \mathbb{R} \times X \to X $$
连续，则称该拓扑为*线性的*。由于每个线性拓扑都由一致结构 [28, Example 8.1.17] 诱导，所有拓扑线性空间都是完全正则的 [28, Theorem 8.1.21]。*局部凸*拓扑是具有由凸集组成的零点邻域基的线性拓扑。配备线性拓扑或局部凸拓扑的线性空间分别称为*拓扑线性空间*或*局部凸空间*。本书中我们只遇到局部凸空间。

$X$ 中的半范数是泛函 $p : X \to \mathbb{R}$，使得
$$ p(x+y) \le p(x)+p(y) \quad \text{and} \quad p(tx)=|t|p(x) $$
对所有 $x,y \in X$ 和每个 $t \in \mathbb{R}$ 成立。注意对每个 $x \in X$ 有 $p(0)=0 \le p(x)$。$X$ 中的*范数*是半范数 $p$，使得 $p(x)=0$ 蕴含 $x=0$。半范数族 $\mathcal{P}$ 称为*分离的*，如果对所有 $p \in \mathcal{P}$ 有 $p(x)=0$ 蕴含 $x=0$。分离族 $\mathcal{P}$ 在 $X$ 中定义一个局部凸拓扑；零点邻域基由凸对称集
$$ U_{p_1,\ldots,p_k;\varepsilon} := \left\{x \in X : \max\{p_1(x),\ldots,p_k(x)\} < \varepsilon\right\} $$
给出，其中 $p_1,\ldots,p_k$ 属于 $\mathcal{P}$ 且 $\varepsilon>0$。反之，$X$ 中每个局部凸拓扑都由半范数的分离族 $\mathcal{P}$ 诱导 [64, Remark 1.38, (b)]。$\mathcal{P}$ 的分离性保证由 $\mathcal{P}$ 定义的拓扑是豪斯多夫拓扑。由可数分离半范数族 $\{p_k : k \in \mathbb{N}\}$ 诱导的局部凸拓扑是可度量化的；例如，由度量
$$ \rho(x,y) := \sum_{k=1}^{\infty} 2^{-k} \frac{p_k(x-y)}{1+p_k(x-y)}. $$
诱导。

*弗雷歇空间*是完全可度量化的局部凸空间。

即使 $X$ 中的拓扑由不可数半范数族定义，也可能存在 $X$ 中另一个可数半范数族定义相同拓扑。下一个例子说明这种情况。

**例 1.2.2.** 设 $\Omega \subset \mathbb{R}^m$ 是开集。$C(\Omega;\mathbb{R}^r)$ 中局部一致收敛的拓扑 $\mathcal{T}$ 由半范数
$$ p_K(\phi) := \sup_{x\in K}|\phi(x)| $$
定义，其中 $K \subset \Omega$ 是紧集且 $\phi \in C(\Omega;\mathbb{R}^*)$。每个 $x \in \Omega \cap \mathbb{Q}^m$ 都有开邻域 $U_x \Subset \Omega$。将 $\{U_x : x \in \Omega \cap \mathbb{Q}^m\}$ 排成序列 $U_1,U_2,\ldots$，并令 $V_j = \bigcup_{i=1}^j U_i$。由于 $V_j \subset \Omega$，且由于每个紧集 $K \subset \Omega$ 都包含于某个 $V_j$ 中，显然 $\mathcal{T}$ 由半范数
$$ q_j(\phi) := \sup_{x \in V_j} |\phi(x)|, \quad j=1,2,\ldots. $$
定义。因此 $\mathcal{T}$ 是在集合 $V_j$ 上一致收敛的可度量化拓扑。于是 $\mathcal{T}$ 是完备的，且 $(C(\Omega;\mathbb{R}^m),\mathcal{T})$ 是弗雷歇空间。

设 $(X,\mathcal{T})$ 是局部凸空间。若对每个零的凸邻域 $U$ 都存在 $t>0$ 使得 $E \subset tU$，则称集合 $E \subset X$ 是*有界的*。每个紧集 $E \subset X$ 都是有界的。一般地，$E \subset X$ 是有界的当且仅当：只要 $\{x_k\}$ 是 $E$ 中的序列且 $\{t_k\}$ 是 $\mathbb{R}$ 中收敛到零的序列，就有 $\lim t_k x_k = 0$ [64, Theorem 1.30]。若拓扑 $\mathcal{T}$ 由半范数族 $\mathcal{P}$ 诱导，则 $E \subset X$ 是有界的当且仅当对每个 $p \in \mathcal{P}$，
$$ \sup\{p(x) : x \in E\} < \infty. $$

$X$ 的对偶空间，简称 $X$ 的对偶，是所有连续线性泛函 $x^* : X \to \mathbb{R}$ 构成的线性空间 $X^*$。$^1$ 首先，$X^*$ 只是一个没有拓扑的线性空间。然而，在 $X^*$ 中容易引入两个局部凸拓扑：

- *弱拓扑* $\mathcal{W}^*$ 由半范数
  $$ x^* \mapsto |\langle x^*,x\rangle| : X^* \to \mathbb{R} $$
  定义，其中 $x \in X$；
- *强拓扑* $\mathcal{S}^*$ 由半范数
  $$ \|x^*\|_B := \sup\{|\langle x^*,x\rangle| : x \in B\} $$
  定义，其中 $x^* \in X^*$ 且 $B \subset X$ 是有界集。

由于每个单点集 $\{x\} \subset X$ 都是有界集，弱*拓扑比强拓扑小。

$^1$记号 $X^*$ 的一个显著例外是下面第 3.1 节中定义的分布空间 $\mathcal{D}'$。

## 1.3. 测度

任意集合 $X$ 中的*测度*$^2$ 是定义在 $X$ 的所有子集上的函数 $\mu$，满足以下条件：

- (i) $\mu(\emptyset) = 0$；
- (ii) 只要 $B \subset A \subset X$，就有 $\mu(B) \le \mu(A)$；
- (iii) 只要 $A_k \subset X$（$k=1,2,\ldots$），就有 $\mu(\bigcup_{k=1}^{\infty} A_k) \le \sum_{k=1}^{\infty} \mu(A_k)$。

$^2$我们的测度概念常称为“外测度”，而“测度”一词保留给“外测度”在所有可测集族上的限制。就我们的目的而言，这种区分是多余的。

本节中，$\mu$ 是集合 $X \subset \mathbb{R}^n$ 中的测度。$\mu$ 在集合 $Y \subset X$ 上的限制是 $X$ 中的测度 $\mu \lfloor Y$，定义为
$$ (\mu \lfloor Y)(A) : = \mu(A \cap Y) $$
对每个 $A \subset X$ 成立。若 $\mu = \mu \lfloor Y$，我们称 $\mu$ 集中于 $Y$。若
$$ \mu = \mu \lfloor E + \mu \lfloor (X-E). $$
则称集合 $E \subset X$ 是 $\mu$ 可测的。

$\mu$ 的*支撑*是集合
$$ \text{spt}\ \mu := X - \bigcup \{U \subset X : U \text{ is open in } X \text{ and } \mu(U) = 0\}. $$
由于 $\mathbb{R}^m$ 的每个子集都具有林德洛夫性质 [28, Section 3.8 and Corollary 4.1.6]，我们有 $\mu(X- \text{spt}\ \mu) = 0$。按照标准术语，测度 $\mu$ 称为

- $\sigma$-有限的，如果 $X = \bigcup_{k=1}^{\infty} E_k$ 且对 $k=1,2,\ldots$ 有 $\mu(E_k) < \infty$，
- 博雷尔的，如果 $X$ 的每个相对博雷尔子集都是 $\mu$ 可测的，
- 博雷尔正则的，如果 $\mu$ 是博雷尔测度，并且每个 $E \subset X$ 都包含于 $X$ 的某个相对博雷尔子集 $B$ 中，使得 $\mu(B) = \mu(E)$，
- 拉东的，如果 $\mu$ 是博雷尔正则测度，并且对每个紧集 $K \subset X$ 有 $\mu(K) < \infty$，
- 度量的，如果对每对满足 $\operatorname{dist}(A,B) > 0$ 的 $A,B \subset X$ 有 $\mu(A \cup B) \ge \mu(A) + \mu(B)$。

若限制测度 $\mu \lfloor E$ 是 $\sigma$-有限的，则称集合 $E \subset X$ 是 $\sigma$-有限的。下面两个定理在 [29, Sections 1.1 and 1.9] 中证明。

**定理 1.3.1.** *设 $\Omega \subset \mathbb{R}^m$ 是开集。$\Omega$ 中的每个度量测度都是博雷尔测度。若 $\mu$ 是 $\Omega$ 中的博雷尔正则测度，则对每个满足 $\mu(E) < \infty$ 的 $\mu$ 可测集 $E \subset \Omega$，$\mu \lfloor E$ 是拉东测度。若 $\mu$ 是 $\Omega$ 中的拉东测度，则下列条件成立：*

- (1) 对每个集合 $A \subset \Omega$，
  $$ \mu(A) = \inf \{\mu(U) : U \subset \Omega \text{ is open and } A \subset U\}, $$
- (2) 对每个 $\mu$ 可测集 $A \subset \Omega$，
  $$ \mu(A) = \sup \{\mu(K) : K \subset A \text{ is compact}\}. $$

若 $\mu(E) = 0$，则称集合 $E \subset X$ 是 $\mu$ 可忽略的。若 $\mu(A \Delta B) = 0$，则称集合 $A,B \subset X$ 是 $\mu$ 等价的；若 $\mu(A \cap B) > 0$，则称它们是 $\mu$ 重叠的。若集合
$$ \{\phi \not\equiv \psi\} : = \{x \in E : \phi(x) \not= \psi(x)\} $$
则映射 $\phi$ 和 $\psi$ 从集合 $E \subset X$ 到集合 $Y$ 是 $\mu$ 等价的。



$\mu$ 可忽略。当测度 $\mu$ 从上下文中可以清楚理解时，我们用符号 $A \sim B$ 和 $\phi \sim \psi$ 表示等价。

设 $E \subset X$ 是 $\mu$ 可测集。若对每个 Borel 集 $B \subset \mathbb{R}^s$，集合 $\phi^{-1}(B)$ 都是 $\mu$ 可测的，则称映射 $\phi : E \to \mathbb{R}^s$ 为 $\mu$ 可测。所有 $\mu$ 可测映射 $\phi : E \to \mathbb{R}^s$ 的线性空间记为

$$L^0(E,\mu;\mathbb{R}^s).$$

$\phi \in L^0(E,\mu;\mathbb{R}^s)$ 的本质支集是集合

$$\operatorname{esspt}\phi := \operatorname{spt}(\mu_L\{\phi \neq 0\}).$$

与 $\phi$ 的支集不同，$\phi$ 的本质支集只依赖于 $\phi$ 的 $\mu$ 等价类。若 $\phi \in L^0(E,\mu;\mathbb{R}^s)$，我们还定义

$$\operatorname{esssup}|\phi(x)| := \inf\left\{\sup_{x\in E}|\psi(x)| : \psi \in L^0(E,\mu;\mathbb{R}^s)\ \text{且}\ \psi \sim \phi\right\}.$$

对每个 $\phi \in L^0(E,\mu;\mathbb{R}^s)$，存在 $\psi \sim \phi$ 使得

$$\operatorname{esspt}\phi = \operatorname{spt}\psi \quad \text{且} \quad \operatorname{esssup}|\phi(x)| = \sup_{x\in E}|\psi(x)|.$$

**约定 1.3.2.** 按照惯例，我们不明确区分单个集合 $E \subset X$ 或单个映射 $\phi$，与分别由 $E$ 或 $\phi$ 确定的 $\mu$ 等价类。然而，读者应了解以下惯例：我们把空间 $L^0(E,\mu;\mathbb{R}^s)$ 视为由等价类组成，但当我们写 $\phi \in L^0(E,\mu;\mathbb{R}^s)$ 时，我们把 $\phi$ 看作其等价类的一个特定代表。特别地，当写 $\phi \in L^0(E,\mu;\mathbb{R}^s)$ 时，我们总是假设

$$\operatorname{esspt}\phi = \operatorname{spt}\phi \quad \text{且} \quad \operatorname{esssup}|\phi(x)| = \sup_{x\in E}|\phi(x)|.$$

下面两个定理是测度论的标准工具。它们的证明可在 [29, 第 1.2 节] 中找到。

**定理 1.3.3（Egoroff）.** 设 $\mu$ 是 $X \subset \mathbb{R}^m$ 中的有限测度，并设 $\{\phi_k\}$ 是 $L^0(X,\mu;\mathbb{R}^s)$ 中逐点收敛的序列。给定 $\varepsilon > 0$，存在 $\mu$ 可测集 $E \subset X$，使得 $\mu(X-E) < \varepsilon$，且序列 $\{\phi_k \mid E\}$ 一致收敛。

**定理 1.3.4（Luzin）.** 设 $\mu$ 是 $X \subset \mathbb{R}^m$ 中的有限 Borel 正则测度，并设 $\phi \in L^0(X,\mu;\mathbb{R}^s)$。给定 $\varepsilon > 0$，存在紧集 $K \subset X$，使得 $\mu(X-K) < \varepsilon$，且限制 $\phi \mid K$ 连续。

给定 $\mu$ 可测集 $E \subset X$，我们令

$$\|\phi\|_{L^p(E,\mu;\mathbb{R}^s)} := \left(\int_E |\phi|^p\,d\mu\right)^{1/p} \quad \text{若 } 1 \le p < \infty,$$

$$\|\phi\|_{L^\infty(E,\mu;\mathbb{R}^s)} := \operatorname{esssup}_{x\in E}|\phi(x)|$$

对每个 $\phi \in L^0(E, \mu; \mathbb{R}^s)$，并对 $1 \le p \le \infty$，定义

$$L^p(E, \mu; \mathbb{R}^s) := \{ f \in L^0(E, \mu; \mathbb{R}^s) : \|f\|_{L^p(E,\mu;\mathbb{R}^s)} < \infty \}.$$

设 $1 \le p \le \infty$ 且 $1 \le q \le \infty$ 满足 $1/p + 1/q = 1$，其中我们定义 $1/\infty := 0$。赫尔德不等式

$$\|fg\|_{L^1(E,\mu;\mathbb{R}^s)} \le \|f\|_{L^p(E,\mu;\mathbb{R}^s)} \|g\|_{L^q(E,\mu;\mathbb{R}^s)} \quad (1.3.1)$$

对每个 $f,g \in L^0(E, \mu; \mathbb{R}^s)$ 成立；见 [63, 定理 3.5]。

设 $\mu$ 是开集 $\Omega \subset \mathbb{R}^m$ 中的 Borel 测度。对 $1 \le p \le \infty$，我们用 $L^p_{\text{loc}}(\Omega, \mu; \mathbb{R}^s)$ 表示所有映射 $\phi \in L^0(\Omega, \mu; \mathbb{R}^s)$ 的线性空间，使得对每个开集 $U \subset \Omega$，$\phi \mid U$ 属于 $L^p(U, \mu; \mathbb{R}^s)$。除非另有说明，我们始终假设 $L^p_{\text{loc}}(\Omega, \mu; \mathbb{R}^s)$ 已配备由半范数

$$\phi \mapsto \|\phi \mid U\|_{L^p(U,\mu;\mathbb{R}^s)} : L^p_{\text{loc}}(\Omega, \mu; \mathbb{R}^s) \to \mathbb{R}$$

定义的 Fréchet 拓扑，其中 $U \subset \Omega$ 是开集；参见例 1.2.2。我们分别写 $L^p(E, \mu)$ 和 $L^p_{\text{loc}}(\Omega, \mu)$，而不是 $L^p(E, \mu; \mathbb{R})$ 和 $L^p_{\text{loc}}(\Omega, \mu; \mathbb{R})$。

下面的定理对于建立下文定理 2.3.7 和命题 7.4.3 至关重要；此外，它简化了一些微分结果（下文定理 4.3.4 和 6.2.3）的证明。我们称之为 Henstock 引理，但也使用 Saks-Henstock 引理这一名称——参见 [44] 和 [37]。

**定理 1.3.5.** 设 $\mu$ 是 $X \subset \mathbb{R}^m$ 中的 Radon 测度，设 $E \subset X$ 是 $\mu$ 可测集且 $\mu(E) < \infty$，并设 $f \in L^1(E, \mu)$ 是实值的。给定 $\varepsilon > 0$，存在 $\delta : E \to \mathbb{R}_+$ 满足以下条件：对 $E$ 的每个 $\mu$ 可测 $\mu$ 不重叠子集族 $\{E_1, \dots, E_p\}$，以及每个点集 $\{x_1, \dots, x_p\} \subset E$，只要对 $i = 1, \dots, p$ 有 $d(E_i \cup \{x_i\}) < \delta(x_i)$，不等式

$$\sum_{i=1}^p \left| f(x_i) \mu(E_i) - \int_{E_i} f \,d\mu \right| < \varepsilon$$

就成立。

**证明.** 取 $\varepsilon > 0$，并利用 Vitali-Carathéodory 定理 [63, 定理 2.25]，找到定义在 $E$ 上的函数 $g$ 和 $h$，它们分别为上半连续和下半连续，并满足

$$g \le f \le h \quad \text{且} \quad \int_E (h - g) \,d\mu < \varepsilon.$$

存在 $\delta : E \to \mathbb{R}_+$，使得对所有满足 $|x - y| < \delta(x)$ 的 $x, y \in E$，有 $g(y) < f(x) + \varepsilon$ 且 $h(y) > f(x) - \varepsilon$。若 $\{E_1, \dots, E_p\}$ 和 $\{x_1, \dots, x_p\}$ 满足命题的条件，则

$$
\begin{align*}
&\int_{E_i} g \,d\mu \le \int_{E_i} f \,d\mu \le \int_{E_i} h \,d\mu,\\
&\int_{E_i} g \,d\mu - \varepsilon \mu(E_i) \le f(x_i) \mu(E_i) \le \int_{E_i} h \,d\mu + \varepsilon \mu(E_i)
\end{align*}
$$

对 $i=1, \dots, p$ 成立。因此

$$
\begin{align*}
\sum_{i=1}^p \left[ f(x_i)\mu(E_i) - \int_{E_i} f \,d\mu \right] & \le \sum_{i=1}^p \left[ \int_{E_i} (h-g) \,d\mu + \varepsilon \mu(E_i) \right]\\
& \le \int_E (h-g) \,d\mu + \varepsilon \mu(E)\\
& < \varepsilon \left[ 1 + \mu(E) \right]. \qquad \qquad \qquad \qquad \qquad \qquad \square
\end{align*}
$$

$\mathbb{R}^m$ 中的 *勒贝格测度* 记为 $\mathcal{L}^m$。对于环境空间 $\mathbb{R}^n$ 的每个子集 $E$，我们令

$$|E| := \mathcal{L}^n(E).$$

集合 $A, B \subset \mathbb{R}^n$ 称为 *重叠的*，如果它们是 $\mathcal{L}^n$ 重叠的，也就是说如果 $|A \cap B| > 0$。除非另有说明，所有与测度相关的概念，如“可测”、“可忽略”等，以及“几乎所有”和“几乎处处”这些表述，均指 $\mathbb{R}^n$ 中的测度 $\mathcal{L}^n$。对于可测集 $E \subset \mathbb{R}^n$，我们令

$$
L^p(E; \mathbb{R}^s) := L^p(E, \mathcal{L}^n; \mathbb{R}^s) \quad \text{且} \quad L^p(E) := L^p(E, \mathcal{L}^n).
$$

若 $\Omega \subset \mathbb{R}^n$ 是开集，则 $L^p_{\text{loc}}(\Omega; \mathbb{R}^s)$ 和 $L^p_{\text{loc}}(\Omega)$ 的含义是显然的。当不会产生混淆时，我们写 $\int_E f \,dx$ 或 $\int_E f$，而不是 $\int_E f \,d\mathcal{L}^n$。

我们在 $\mathbb{R}^n$ 中定义 Hausdorff 测度，并陈述它们的一些基本性质。固定 $s \ge 0$，令

$$
\Gamma(s) := \int_0^\infty t^{s-1}e^{-t} \,dt \quad \text{且} \quad \alpha(s) := \frac{\Gamma\left(\frac{1}{2}\right)^s}{\Gamma\left(\frac{s}{2}+1\right)}.
$$

回顾 $\Gamma \, : t \mapsto \Gamma(t)$ 是经典的 Euler *伽马函数* [62, 定义 8.17]。利用 Fubini 定理和归纳法，我们得到

$$
\alpha(n) = \mathcal{L}^n \left( \left\{ x \in \mathbb{R}^n : |x| \le 1 \right\} \right);
$$

更高级的计算可在 [56, 第 1 章，方程 1.1.7] 中找到。函数 $\alpha \, : t \mapsto \alpha(t)$ 将 $[0, \infty)$ 映射到 $[1, 5)$，只有一个局部极大值和一个局部极小值，分别在 $5 < t_{\max} < 6$ 和 $t_{\min} = 0$ 处取得；此外，当 $t \to \infty$ 时 $\alpha(t) \to 0$。

对于 $E \subset \mathbb{R}^n$ 和 $\delta > 0$，令

\[
\mathcal{H}^s_\delta(E) := \inf \left\{ \sum_{k=1}^\infty \alpha(s) \left[\frac{d(C_k)}{2}\right]^s \right\} \tag{1.4.1}
\]

其中下确界取遍 $\mathbb{R}^n$ 的所有子集序列 $\{C_k\}$，使得 $E \subset \bigcup_{k=1}^\infty C_k$ 且对 $k = 1,2,\ldots$ 有 $d(C_k) < \delta$；这里我们定义 $0^0 := 1$ 和 $d(\emptyset)^s := 0$。令

\[
\mathcal{H}^s(E) := \sup_{\delta>0} \mathcal{H}^s_\delta(E) = \lim_{\delta\to0} \mathcal{H}^s_\delta(E),
\]

则对每个 $E \subset \mathbb{R}^n$ 定义的函数 $\mathcal{H}^s : E \mapsto \mathcal{H}^s(E)$ 是 $\mathbb{R}^n$ 中的一个测度，称为 $s$ 维 Hausdorff 测度。由于对每对满足 $\operatorname{dist}(A,B) > 0$ 的集合 $A,B \subset \mathbb{R}^n$，有

\[
\mathcal{H}^s(A\cup B) = \mathcal{H}^s(A) + \mathcal{H}^s(B)
\]

因此由定理 1.3.1 可知，$\mathcal{H}^s$ 是 $\mathbb{R}^n$ 中的 Borel 测度。此外，由下文命题 1.4.2 可知，测度 $\mathcal{H}^s$ 是 Borel 正则的。然而，当 $s < n$ 时，$\mathcal{H}^s$ 不是 $\mathbb{R}^n$ 中的 Radon 测度。

容易验证 $\mathcal{H}^0$ 是 $\mathbb{R}^n$ 中的计数测度。$\mathcal{H}^s_\delta(E)$ 定义中的常数 $\alpha(s)/2^s$ 蕴含 $\mathcal{H}^n = \mathcal{L}^n$。这同样（非平凡地）来自 *等直径不等式*

\[
\mathcal{L}^n(E) \le \alpha(n) \left[\frac{d(E)}{2}\right]^n \tag{1.4.2}
\]

它对每个 $E \subset \mathbb{R}^n$ 成立；见 [29, 第 2.2 节]。由于集合的直径在等距变换下不变，Hausdorff 测度也是如此。此外，对每个 $E \subset \mathbb{R}^n$ 和每个 $t > 0$，

\[
\mathcal{H}^s(tE) = t^s \mathcal{H}^s(E).
\]

**注 1.4.1.** 当定义等式 (1.4.1) 中的序列 $\{C_k\}$ 被假定具有以下附加性质之一时，$\mathcal{H}^s_\delta(E)$ 的值，更不用说 $\mathcal{H}^s(E)$ 的值，都不会改变：

- 1. 每个 $C_k$ 是 *凸的*；因为 $C_k$ 与其凸包的直径相同。
- 2. 每个 $C_k$ 是 *闭的*；因为 $C_k$ 与其闭包 $\operatorname{cl} C_k$ 的直径相同。
- 3. 每个 $C_k$ 是 *开的*；因为给定 $\varepsilon > 0$，我们可以找到 $r_k > 0$，使得对 $k=1,2,\ldots$，有 $d[U(C_k,r_k)] < \delta$ 且 $d[U(C_k,r_k)]^s < d(C_k)^s + \varepsilon 2^{-k}$。
- 4. 每个 $C_k$ *包含于* $E$；因为 $E$ 被族 $\{C_k \cap E\}$ 覆盖，且对 $k=1,2,\ldots$，有 $d(C_k \cap E) \le d(C_k)$。




由公式(4)可知，$\mathcal{H}^s(E)$ 的值仅依赖于 $\mathbb{R}^n$ 在多大程度上定义了 $E$ 中的度量。特别地，若 $1 \le m < n$ 是整数，则 $\mathcal{H}^s$ 限制在 $\mathbb{R}^m$ 的子集上时，即为 $\mathbb{R}^m$ 中的 $s$ 维豪斯多夫测度。

### 命题 1.4.2.
给定 $E \subset \mathbb{R}^n$，存在一个 $G_\delta$ 集 $B \subset \mathbb{R}^n$，使得 $E \subset B$ 且 $\mathcal{H}^s(E) = \mathcal{H}^s(B)$。特别地，$\mathcal{H}^s$ 是一个博雷尔正则测度。

证明. 假设 $\mathcal{H}^s(E) < \infty$，否则只需取 $B := \mathbb{R}^n$ 即可。固定 $k \in \mathbb{N}$。根据注记 1.4.1 中的(3)，存在开集 $U_{k,j} \subset \mathbb{R}^n$，使得对于 $j = 1,2,\dots$，有 $d(U_{k,j}) < 1/k$，且 $U_k = \cup_{j=1}^\infty U_{k,j}$ 包含 $E$，并且

$$ \mathcal{H}^s_{1/k}(U_k) \le \sum_{j=1}^\infty \alpha(s)\left[\frac{d(U_{k,j})}{2}\right]^s < \mathcal{H}^s(E) + 1/k. $$

第一个不等式直接由 $\mathcal{H}^s_{1/k}$ 的定义得出。交集 $B = \cap_{k=1}^\infty U_k$ 是一个包含 $E$ 的 $G_\delta$ 集，且

$$ \mathcal{H}^s_{1/k}(B) \le \mathcal{H}^s_{1/k}(U_k) < \mathcal{H}^s(E) + 1/k. $$

令 $k \to \infty$，得到 $\mathcal{H}^s(B) \le \mathcal{H}^s(E)$。$\square$

### 命题 1.4.3.
设 $E \subset \mathbb{R}^n$，且 $0 \le s < t$。若测度 $\mathcal{H}^s \ll E$ 是 $\sigma$-有限的，则 $\mathcal{H}^t(E) = 0$。此外，对于每个 $s > n$，有 $\mathcal{H}^s \equiv 0$。

证明. 在证明第一个结论时，我们可以假设 $\mathcal{H}^s(E) < \infty$。给定 $\delta > 0$，存在 $\mathbb{R}^n$ 的子集序列 $\{C_k\}$，其直径小于 $\delta$，使得 $E \subset \cup_{k=1}^\infty C_k$ 且

$$ \sum_{k=1}^\infty \alpha(s)\left[\frac{d(C_k)}{2}\right]^s < \mathcal{H}^s(E) + 1. $$

因此

$$ \mathcal{H}^t_\delta(E) \le \sum_{k=1}^\infty \alpha(t)\left[\frac{d(C_k)}{2}\right]^t \le \left(\frac{\delta}{2}\right)^{t-s} \frac{\alpha(t)}{\alpha(s)} \sum_{k=1}^\infty \alpha(s)\left[\frac{d(C_k)}}{2}\right]^s \le \left(\frac{\delta}{2}\right)^{t-s} \frac{\alpha(t)}{\alpha(s)}[\mathcal{H}^s(E) + 1], $$

只需令 $\delta \to 0$ 即可。

若 $s > n$，只需证明对于 0-立方体 $Q$ 有 $\mathcal{H}^s(Q) = 0$。对于 $k \in \mathbb{N}$，每个 $k$-立方体的直径为 $\delta_k := 2^{-k}\sqrt{n}$，且 $Q$ 是 $2^{kn}$ 个这样的立方体的并集。因此

$$ \mathcal{H}^s_{\delta_k}(Q) \le \alpha(s)2^{kn}\left(\frac{\delta_k}{2}\right)^s = \alpha(s)\left(\frac{\sqrt{n}}{2}\right)^s 2^{k(n-s)}, $$

令 $k \to \infty$ 即得所需结果。$\square$

接下来我们将 $\mathbb{R}^n$ 中的豪斯多夫测度与由二进立方体构成的覆盖联系起来。回忆对于 $k \in \mathbb{Z}$，所有 $k$-立方体的族记为 $\mathcal{D}_k$。

### 命题 1.4.4.
设 $s \ge 0$ 且 $E \subset \mathbb{R}^n$。给定 $\varepsilon > 0$ 和 $p \in \mathbb{Z}$，存在一族 $\Omega \subset \bigcup_{k\ge p} \mathcal{D}_k$，使得 $E$ 与每个 $Q \in \Omega$ 相交，$E \subset \operatorname{int}(\bigcup \Omega)$，且

$$ \sum_{Q\in\Omega} d(Q)^s \le \beta[\mathcal{H}^s(E)+\varepsilon] $$

其中 $\beta=\beta(n)>0$。

证明. 若 $s>n$，命题在 $\beta=1$ 时成立；证明类似于命题 1.4.3 第二部分的证明。因此假设 $s\le n$，并选择 $\varepsilon>0$ 和 $p\in\mathbb{Z}$。存在 $E$ 的覆盖 $\{C_j\}$，使得每个 $C_j$ 的直径小于 $\delta=2^{-p}$，且

$$ \sum_{j=1}^{\infty} \alpha(s)\left(\frac{d(C_j)}{2}\right)^s \le \mathcal{H}^s_\delta(E)+\varepsilon \le \mathcal{H}^s(E)+\varepsilon. $$

寻找整数 $p_j \ge p$ 使得 $2^{-p_j-1} \le d(C_j) < 2^{-p_j}$，并注意对于每个 $p_j$-立方体 $Q$，有

$$ d(C_j) < \frac{d(Q)}{\sqrt{n}} = 2^{-p_j} \le 2d(C_j). $$

选取一个 $p_j$-立方体 $Q$ 使得 $Q\cap C_j \neq \emptyset$，并将与 $Q$ 相交的所有 $p_j$-立方体（包括 $Q$ 本身）记为 $Q_{1,j},\ldots,Q_{3^n,j}$。由此可得 $C_j \subset \operatorname{int}(\bigcup_{i=1}^{3^n} Q_{i,j})$，从而 $E \subset \operatorname{int}(\bigcup_{j=1}^{\infty}\bigcup_{i=1}^{3^n} Q_{i,j})$。此外，

$$ \sum_{j=1}^{\infty}\sum_{i=1}^{3^n} d(Q_{i,j})^s \le 3^n \cdot (2\sqrt{n})^s \sum_{j=1}^{\infty} d(C_j)^s \le 3^n \frac{(4n)^s}{\alpha(s)} [\mathcal{H}^s(E)+\varepsilon]. $$

由于 $0\le s\le n$ 意味着 $\alpha(s)\ge \min\{1,\alpha(n)\}$，取 $\beta := (12n)^s \max\{1,1/\alpha(n)\}$ 即可得到所需不等式。最后，用更小的族 $\{Q\in\Omega : Q\cap E\neq\emptyset\}$ 替换 $\Omega$ 即完成证明。$\square$

$\mathbb{R}^n$ 中豪斯多夫测度的其他性质可参见文献[30]和[46]。一般度量空间中的豪斯多夫测度研究参见文献[59]。

## 1.5. 可微与利普希茨映射

设 $\Omega \subset \mathbb{R}^n$ 为开集。映射 $\varphi: \Omega \to \mathbb{R}^m$ 在 $x \in \Omega$ 处可微，若存在线性映射 $L: \mathbb{R}^n \to \mathbb{R}^m$ 使得

$$ \lim_{y\to x} \frac{|\varphi(y)-\varphi(x)-L(y-x)|}{|y-x|}=0. $$

若存在这样的映射 $L$，它是唯一的。我们称其为 $\varphi$ 在 $x$ 处的导数，记为 $D\varphi(x)$。若从 $\Omega$ 到 $\mathbb{R}^n$ 的映射 $\varphi=(f_1,\ldots,f_n)$ 在 $x\in\Omega$ 处可微，则 $\phi$ 在 $x$ 处的*散度*是实数

$$ \operatorname{div}\phi(x):=\sum_{i=1}^n D_i f_i(x) $$

其中 $D_i:=\partial/\partial\xi_i$ 是通常的*偏微分算子*。

设 $E\subset\mathbb{R}^n$ 为任意集合，$\phi:E\to\mathbb{R}^m$。$\phi$ 的*利普希茨常数*是广义实数

$$ \operatorname{Lip}\phi:=\sup\left\{\frac{|\phi(x)-\phi(y)|}{|x-y|}:x,y\in E\text{ 且 }x\ne y\right\}. $$

当 $\operatorname{Lip}\phi<\infty$ 时，称映射 $\phi$ 为*利普希茨*的。若 $\Omega\subset\mathbb{R}^n$ 是开集，若限制 $\phi\mid U$ 对于每个开集 $U\subset\Omega$ 都是利普希茨的，则称映射 $\phi:\Omega\to\mathbb{R}^m$ 为*局部利普希茨*的。所有利普希茨映射 $\phi:E\to\mathbb{R}^m$ 构成的线性空间记为 $\operatorname{Lip}(E;\mathbb{R}^m)$。符号 $\operatorname{Lip}_{lip}(E)$，$\operatorname{Lip}_{loc}(\Omega;\mathbb{R}^m)$，$\operatorname{Lip}_{loc}(\Omega;\mathbb{R}^m)$ 等含义显而易见。对于利普希茨映射 $\phi:E\to\mathbb{R}^m$ 和 $s\ge 0$，我们有

$$ \mathcal{H}^s[\phi(E)]\le(\operatorname{Lip}\phi)^s\mathcal{H}^s(E).\tag{1.5.1} $$

双射利普希茨映射，若其逆映射也是利普希茨的，则称为*利普希茨同胚*。

### 观察 1.5.1.
设 $\Omega\subset\mathbb{R}^n$ 为开集。若 $\phi\in\operatorname{Lip}_{loc}(\Omega;\mathbb{R}^m)$，则对于每个紧集 $K\subset\Omega$，$\phi\mid K\in\operatorname{Lip}(K;\mathbb{R}^m)$。特别地，

$$ \operatorname{Lip}_{loc}(\Omega;\mathbb{R}^m)\cap C_c(\Omega;\mathbb{R}^m)=\operatorname{Lip}_c(\Omega;\mathbb{R}^m). $$

证明. 假设存在紧集 $K\subset\Omega$ 使得 $\phi$ 在 $K$ 上不是利普希茨的。则存在 $K$ 中的序列 $\{x_k\}$ 和 $\{y_k\}$ 使得

$$ |\phi(x_k)-\phi(y_k)|>k|x_k-y_k|>0,\quad k=1,2,\ldots. $$

取子序列（仍记为 $\{x_k\}$ 和 $\{y_k\}$），得到 $K$ 中的极限点 $x=\lim_k x_k$ 和 $y=\lim_k y_k$。$\phi$ 的连续性意味着

$$ \infty>|\phi(x)-\phi(y)|=\lim|\phi(x_k)-\phi(y_k)|\ge\limsup k|x_k-y_k|, $$

从而 $x=y$。由于 $\phi$ 在 $x$ 的邻域内是利普希茨的，存在 $0<c<\infty$ 使得对于所有充分大的 $k$，有

$$ c|x_k-y_k|\ge|\phi(x_k)-\phi(y_k)|>k|x_k-y_k|>0. $$

这导致矛盾。$\square$

### 命题 1.5.2.
设 $E\subset\mathbb{R}^n$ 且 $\phi\in\operatorname{Lip}(E;\mathbb{R}^m)$。存在映射 $\psi\in\operatorname{Lip}(\mathbb{R}^n;\mathbb{R}^m)$ 使得对于每个 $x\in E$，$\psi(x)=\phi(x)$，且

$$ \operatorname{Lip}\psi\le\sqrt{m}\operatorname{Lip}\phi,\quad\text{且}\quad\|\psi\|_{L^\infty(\mathbb{R}^n;\mathbb{R}^m)}\le\|\phi\|_{L^\infty(E;\mathbb{R}^m)}. $$

证明. 根据[29, 第3.1.1节, 定理1]，存在 $\theta \in Lip(\mathbb{R}^{n}; \mathbb{R}^{m})$ 使得对于每个 $x \in E$，$\theta(x) = \phi(x)$，且 Lip $\theta \le \sqrt{m} \, \mathrm{Lip} \, \phi$。若无其他需要证明的情况，假设 $c := \|\phi\|_{L^{\infty}(E; \mathbb{R}^{m})}$ 属于 $\mathbb{R}_{+}$。定义 $\gamma : \mathbb{R}^{m} \to \mathbb{R}^{m}$ 为

![](img/36b4c32b0578ddea9d7da17b31ad6c87_30_0.png)

由于 Lip $\gamma = 1$ 且 $\gamma/L_{\infty}(\mathbb{R}^{m}; \mathbb{R}^{m}) \le c$，复合映射 $\psi := \gamma \circ \theta$ 即为 $\phi$ 的所需延拓。$\square$

经过相当的努力，人们可以改进命题 1.5.2，证明 Lip $\psi = \text{Lip} \, \phi$。这个更强的结果被称为*基希布劳恩定理* [33, 定理 2.10.43]。

下一个著名的定理有多种不同复杂程度的证明，例如 [33, 定理 3.1.6]，[1, 定理 2.14]，或 [29, 第6.2节, 定理2]。关于具有最小前置知识的证明，参见 [29, 第3.1.2节]。

### 定理 1.5.3 (Rademacher).
*每个* $\phi \in \text{Lip}(\mathbb{R}^{n}; \mathbb{R}^{m})$ *在几乎所有* $x \in \mathbb{R}^{n}$ *处可微*。

设 $E \subset \mathbb{R}^{n}$ 且 $0 \le s \le 1$。映射 $\phi : E \to \mathbb{R}^{m}$ 在 $x \in E$ 处的 *s-Hölder 常数* 是广义实数

![](img/36b4c32b0578ddea9d7da17b31ad6c87_30_1.png)

显然，$H_{0}\phi(x) < \infty$ 当且仅当 $\phi$ 在 $x$ 的邻域内有界，且 $H_{0}\phi(x) = 0$ 当且仅当 $\phi$ 在 $x$ 处连续。若 $H_{s}\phi(x) < \infty$ 且 $0 \le t < s$，则 $H_{t}\phi(x) = 0$。我们将

![](img/36b4c32b0578ddea9d7da17b31ad6c87_30_2.png)

称为 $\phi$ 在 $x$ 处的 *利普希茨常数*，若 Lip $\phi(x) < \infty$，则称 $\phi$ 在 $x$ 处是 *利普希茨的*。若 $\phi$ 在集合 $C \subset E$ 中的每一点 $x \in C$ 都是利普希茨的，则称 $\phi$ 在 $C$ 中是 *逐点利普希茨的*。$C$ 中的逐点利普希茨映射在 $C$ 上不一定利普希茨，即使 $C$ 是紧集 [51, 第1.6节]。

### 定理 1.5.4 (Stepanoff).
*设* $\Omega \subset \mathbb{R}^{n}$ *是开集，并假设* $\phi : \Omega \to \mathbb{R}^{m}$ *在集合* $E \subset \Omega$ *上是逐点利普希茨的。则* $\phi$ *在几乎所有* $x \in E$ *处可微*。

关于此 Rademacher 定理推广的证明，参见 [33, 定理 3.1.9]，或下文第 6.2 节，其中详细证明了一个略为一般的定理；见注记 7.2.4。





**定理 1.5.5**（惠特尼）。设 \(K \subset \mathbb{R}^n\) 是紧集，且 \(f \in C(K)\) 与 \(v \in C(K;\mathbb{R}^n)\) 满足如下条件：给定 \(\varepsilon > 0\)，可找到 \(\delta > 0\)，使得
\[
|f(y)-f(x)-v(x)\cdot(y-x)| \le \varepsilon |y-x|
\]
对所有满足 \(|y-x|<\delta\) 的 \(x,y\in K\) 成立。存在 \(g\in C^1(\mathbb{R}^n)\)，使得
\[
g(x)=f(x)\quad\text{且}\quad Dg(x)=v(x)
\]
对每个 \(x\in K\) 成立。

定理 1.5.5 是惠特尼扩张定理的一个特例。一般惠特尼结果的证明（该结果蕴含此特例）可在 [29, 第 6.5 节] 或 [70, 第 6 章第 2 节] 中找到。

设 \(\phi = (f_1,\ldots,f_n)\) 是从 \(\mathbb{R}^n\) 到 \(\mathbb{R}^n\) 的利普希茨映射。则

\[
\begin{pmatrix}
Df_1 \\
\cdots \\
Df_n
\end{pmatrix}
\]

是一个 \(n \times n\) 矩阵，其行列式记作 \(\det D\phi\)。\(\phi\) 的雅可比是函数 \(J_\phi = |\det D\phi|\)，由拉德马赫定理在 \(\mathbb{R}^n\) 中几乎处处定义。鉴于 (1.5.1)，不等式

\[
\|J_\phi\|_{L^\infty(\mathbb{R}^n)} \le (\operatorname{Lip}\phi)^n \tag{1.5.2}
\]

是 [29, 第 3.3 节，引理 1] 的一个推论。

下一个结果可交替称为面积定理或变量替换定理。它可由 [29, 第 3.3 节，定理 2] 推出。

**定理 1.5.6。** 设 \(\phi : \mathbb{R}^n \to \mathbb{R}^n\) 是利普希茨映射。若 \(g \in L^0(\mathbb{R}^n)\) 且 \(g \ge 0\)，则 \(y \mapsto \sum\{g(x) : x \in \phi^{-1}(y)\}\) 是 \(\mathbb{R}^n\) 上的可测函数，且

\[
\int_{\mathbb{R}^n} g(x)J_\phi(x)\,dx = \int_{\mathbb{R}^n} \sum_{x\in \phi^{-1}(y)} g(x)\,dy. \tag{1.5.3}
\]

利用豪斯多夫测度和更精细的雅可比，对于 \(m \neq n\) 的利普希茨映射 \(\phi : \mathbb{R}^n \to \mathbb{R}^m\)，也有类似于 (1.5.3) 的公式。在少数使用此类公式的场合，我们请读者参阅 [29, 第 3 章] 的相应章节。

# 第 2 章
# 二进图形的散度定理

借助 W.B. Jurkat 的思想，我们给出二进图形上一个相当一般的散度定理的初等证明。虽然这只是我们打算建立的散度定理的初步版本，但它已经是研究某些经典偏微分方程可去奇点的一个有用工具（见下文第 3 章）。

## 2.1. 可微向量场

若 A 是一个图形，则对 \(\mathscr{H}^{n-1}\) 几乎所有的 \(x \in \partial A\)，A 在 x 处存在唯一的*单位外法向量*，记作 \(\nu_{A}(x)\)。映射

\(\nu_{A} : x \mapsto \nu_{A}(x) : \partial A \to \mathbb{R}^{n}\)

在 \(\mathscr{H}^{n-1}\) 几乎处处有定义，只取有限多个值，并且是 \(\mathscr{H}^{n-1}\) 可测的。设 \(E \subset \mathbb{R}^{n}\)，并假设对每个图形 \(A \subset E\)，\(v : E \to \mathbb{R}^{n}\) 属于 \(L^{1}(\partial A, \mathscr{H}^{n-1}; \mathbb{R}^{n})\)。在所有图形 \(A \subset E\) 上定义的实值函数

$F : A \mapsto \int_{\partial A} v \cdot \nu_{A} \,d\mathscr{H}^{n-1} \qquad \qquad \qquad (2.1.1)$

称为 v 的*通量*。在此语境中，通常称 v 为*向量场*。“通量”一词源于一个物理例子：若 v 是在集合 E 中运动的流体的速度向量场，则 F(A) 是单位时间内从图形 \(A \subset E\) 流出的流体量。

下一个观察表明，向量场的通量关于不重叠图形是一个*可加函数*。其简单验证留给读者。

> **观察 2.1.1。** *设 $E \subset \mathbb{R}^{n}$，并假设对每个图形* $A \subset E$，$v : E \to \mathbb{R}^{n}$ *属于* $L^{\infty}(\partial A, \mathscr{H}^{n-1}; \mathbb{R}^{n})$。*则*
> 
> $\int_{\partial (A \cup B)} v \cdot \nu_{A \cup B} \, d\mathscr{H}^{n-1} = \int_{\partial A} v \cdot \nu_{A} \, d\mathscr{H}^{n-1} + \int_{\partial B} v \cdot \nu_{B} \, d\mathscr{H}^{n-1}$
> 
> *对每一对不重叠图形* $A, B \subset E$。

**命题 2.1.2。** 设 $A$ 是一个胞腔，且 $v \in C(A; \mathbb{R}^n)$ 在每个 $x \in \operatorname{int} A$ 处可微。若 $\operatorname{div} v$ 属于 $L^1(A)$，则

$$\int_A \operatorname{div} v(x) \, dx = \int_{\partial A} v \cdot \nu_A \, d\mathcal{H}^{n-1}.$$

**证明。** 设 $v = (v_1, \ldots, v_n)$ 且 $A = \prod_{i=1}^n [a_i^-, a_i^+]$。若

$$A_i^+ := \{a_i^+\} \times \pi_i(\operatorname{int} A),$$

则只要 $x \in A_i^\pm$，$i = 1, \ldots, n$，就有 $\nu_A(x) = \pm e_i$。边界 $\partial A$ 与 $\bigcup_{i=1}^n (A_i^- \cup A_i^+)$ 相差一个 $\mathcal{H}^{n-1}$ 可略集。固定 $i$，并对 $x \in \operatorname{int} A$，记 $x = (u,t)$，其中 $u = \pi_i(x)$，$t = x \cdot e_i$。由富比尼定理和微积分基本定理，

$$\begin{align*}\int_A D_i v_i(x) \, dx &= \int_{\pi_i(\operatorname{int} A)} \bigg(\int_{a_i^-}^{a_i^+} \frac{d}{dt} v_i(u,t) \, dt\bigg) \, du \\ &= \int_{\pi_i(\operatorname{int} A)} \big[ v_i(u, a_i^+) - v_i(u, a_i^-) \big] \, du \\ &= \int_{A_i^+} v \cdot \nu_A \, d\mathcal{H}^{n-1} + \int_{A_i^-} v \cdot \nu_A \, d\mathcal{H}^{n-1}.\end{align*}$$

将这些等式对 $i = 1, \ldots, n$ 求和即完成证明。$\Box$

**推论 2.1.3。** 设 $E \subset \mathbb{R}^n$，$x \in E$，且设 $\{C_k\}$ 是满足 $\lim d(C_k) = 0$ 的立方体序列。假设对 $k = 1, 2, \ldots$，$C_k \subset E$ 且 $x \in C_k$，并且对每个立方体 $C \subset E$，$v : E \to \mathbb{R}^n$ 属于 $L^1(\partial C, \mathcal{H}^{n-1}; \mathbb{R}^n)$。则

1.  若 $0 \le s \le 1$，则

$$\lim \sup \frac{1}{d(C_k)^{n-1+s}} \int_{\partial C_k} v \cdot \nu_{C_k} \, d\mathcal{H}^{n-1} \le 2n H_s v(x).$$

2.  若 $x \in \operatorname{int} E$ 且 $v$ 在 $x$ 处可微，则

$$\lim \frac{1}{|C_k|} \int_{\partial C_k} v \cdot \nu_{C_k} \, d\mathcal{H}^{n-1} = \operatorname{div} v(x).$$

**证明。** 选取 $\varepsilon > 0$，使得这样做绝不会让 $\delta$ 出错。不妨假设 $H_s v(x) < \infty$，并找到 $\delta > 0$，使得

$$\big|v(y) - v(x)\big| \le \big[H_s v(x) + \varepsilon\big] \cdot |y - x|^s$$

对每个 $y \in E \cap U(x,\delta)$ 成立。记 $F$ 为 $v$ 的通量，并利用命题 2.1.2 证明：对所有足够大的 $k$，

\[
\begin{aligned}\left| F(C_k) \right| &=\left| \int_{\partial C_k} [v(y)-v(x)] \cdot \nu_{C_k}(y) \, d\mathcal{H}^{n-1}(y) \right| \\
&\leq\left| [H_s v(x)+\varepsilon] \int_{\partial C_k} |y-x|^s \, d\mathcal{H}^{n-1}(y) \\
&\leq\left| [H_s v(x)+\varepsilon] d(C_k)^s \mathcal{H}^{n-1}(\partial C_k) \\
&\leq 2n [H_s v(x)+\varepsilon] d(C_k)^{n-1+s} .\end{aligned}
\]

若 $x \in \text{int} \, E$ 且 $v$ 在 $x$ 处可微，令

\[
w: y \mapsto v(x) + \left[ Dv(x) \right](y-x): \mathbb{R}^n \to \mathbb{R}^n
\]

并注意到对每个 $y \in \mathbb{R}^n$，$\text{div}\,w(y) = \text{div}\,v(x)$。存在 $\eta > 0$，使得 $U(x, \eta) \subseteq E$ 且

\[
|v(y)-w(y)| \leq \varepsilon |y-x|
\]

对每个 $y \in U(x,\eta)$ 成立。由于 $w \in C^\infty(\mathbb{R}^n; \mathbb{R}^n)$，命题 2.1.2 给出

\[
\begin{aligned}\left| F(C_k) - \text{div}\,v(x) |C_k| \right| &=\left| \int_{\partial C_k} [v(y)-w(y)] \cdot \nu_{C_k}(y) \, d\mathcal{H}^{n-1}(y) \right| \\
&\leq \int_{\partial C_k} |y-x| \, d\mathcal{H}^{n-1}(y) \\
&\leq d(C_k) \mathcal{H}^{n-1}(\partial C_k) = 2n \varepsilon^{1/2} |C_k|\end{aligned}
\]

对所有足够大的 $k$ 成立。令 $k \to \infty$，由 $\varepsilon$ 的任意性即得推论。$\Box$

我们证明闭球上的散度定理。尽管这对我们论述的逻辑展开并非必要，但它将有助于尽早呈现例子。若 $B := B(x,r)$，则 $\nu_B(y) := (y-x)/r$ 是 $B$ 在 $y \in \partial B$ 处的单位外法向量。由于诱导映射 $\nu_B: \partial B \to \mathbb{R}^n$ 连续，对每个 $v \in L^1(\partial B, \mathcal{H}^{n-1}; \mathbb{R}^n)$，有限积分

\[
\int_B v \cdot \nu_B \, d\mathcal{H}^{n-1}
\]

存在。$\square$

**命题 2.1.4。** 设 $B \subset \mathbb{R}^n$ 是闭球，且 $v \in C(B; \mathbb{R}^n)$ 在每个 $x \in \text{int}\,B$ 处可微。若 $\text{div}\,v$ 属于 $L^1(B)$，则

\[
\int_B \text{div}\,v(x) \, dx = \int_{\partial B} v \cdot \nu_B \, d\mathcal{H}^{n-1}.
\]

**证明。** 证明与命题 2.1.2 的证明类似。由平移不变性，不妨假设 $B = B(0,r)$。设 $U := \pi_n(\text{int}\,B)$，且对每个 $u \in U$，$g(u) = \sqrt{r^2 - |u|^2}$。若 $(\partial B)_\pm := \{x \in \partial B : \pm x \cdot e_n > 0\}$，则双射

\[
\phi_\pm: u \mapsto (u, \pm g(u)): U \to (\partial B)_\pm
\]

连续可微，并具有相同的雅可比

\[
J = \sqrt{1 + |Dg|^2} = \frac{r}{g}
\]




参见 [29, 第 3.3.4 节, B]。令 \(\nu_n := v \cdot e_n\) 且 \(\nu_n := \nu_B \cdot e_n\)。注意到
\[
\nu_n \circ \phi_\pm = (\nu_B \circ \phi_\pm)\cdot e_n = \frac{\phi_\pm \cdot e_n}{r} = \pm \frac{g}{r}.
\]

若 \(U_k = \pi_n[U(0,1-2^{-k})]\)，则映射 \(\phi_\pm \mid U_k\) 是 Lipschitz 的，且 \(U = \bigcup_{k=1}^\infty U_k\)。因此，对每个 \(U_k\) 应用 [29, 第 3.3.4 节, B]，我们得到
\[
\int_{(\partial B)_\pm} \nu_n \nu_n\, d\mathcal{H}^{n-1} = \int_U ((\nu_n \nu_n)\circ \phi_\pm) J\, d\mathcal{E}^n = \pm \int_U \nu_n[u,\pm g(u)]\, du.
\]

现在，Fubini 定理和微积分基本定理蕴含
\[
\begin{aligned}
\int_B \nu_n \nu_n(x)\, dx
&= \int_U \left( \int_{-g(u)}^{g(u)} \frac{d}{dt}\nu_n(u,t)\, dt \right) du \\
&= \int_U \nu_n[u,g(u)]\, du - \int_U \nu_n[u,-g(u)]\, du \\
&= \int_{(\partial B)_+} \nu_n \nu_n\, d\mathcal{H}^{n-1}
 + \int_{(\partial B)_-} \nu_n \nu_n\, d\mathcal{H}^{n-1} \\
&= \int_{\partial B} \nu_n \nu_n\, d\mathcal{H}^{n-1},
\end{aligned}
\]

因为边界 \(\partial B\) 与 \((\partial B)_+ \cup (\partial B)_-\) 相差一个 \(\mathcal{H}^{n-1}\) 可忽略集。命题由对称性得出。\(\square\)

## 2.2. 二进划分

一个划分是有限（可能为空）的族
\[
P := \{(E_1,x_1),\ldots,(E_p,x_p)\}
\]
其中 \(\{E_1,\ldots,E_p\}\) 是 \(\mathbb{R}^n\) 的互不重叠子集族，使得对 \(i=1,\ldots,p\) 有 \(x_i \in E_i\)。\(P\) 的体是并集 \([P] := \bigcup_{i=1}^p E_i\)，若 \([P] \subset A\)，则称 \(P\) 是集合 \(A \subset \mathbb{R}^n\) 中的划分。给定集合 \(E \subset \mathbb{R}^n\) 和 \(\delta : E \to \mathbb{R}_+\)，若对 \(i=1,\ldots,p\) 有 \(x_i \in E\) 且 \(d(E_i) < \delta(x_i)\)，则称 \(P\) 是 \(\delta\)-精细的。当每个集合 \(E_i\) 都是二进立方体时，\(P\) 称为二进划分。

若二进立方体 \(A\) 和 \(B\) 重叠，则或者 \(A \subset B\)，或者 \(B \subset A\)。因此，每个二进立方体族 \(\mathcal{E}\) 都有一个互不重叠的子族 \(\mathcal{Q}\)，使得 \(\bigcup \mathcal{Q} = \bigcup \mathcal{E}\)。若 \(d(A)=d(B)\) 且 \(A \cap B \neq \emptyset\)，则称二进立方体 \(A\) 和 \(B\) 相邻。每个二进立方体都与 \(3^n\) 个二进立方体相邻，包括它自身。回顾对整数 \(k\)，所有 \(k\)-立方体构成的族记为 \(\mathcal{D}_k\)。

给定 \(\mathbb{R}^n\) 的子集族 \(\mathcal{E}\) 和 \(x \in \mathbb{R}^n\)，我们令
\[
\mathfrak{S}(x,\mathcal{E}) := \{E \in \mathcal{E} : x \in E\}.
\]

对每个 \(x \in \mathbb{R}^n\) 和每个 \(k \in \mathbb{Z}\)，集合 \(\mathfrak{S}(x,\mathcal{D}_k)\) 至多由 \(2^n\) 个 \(k\)-立方体组成，且 \(x\) 属于 \(\bigcup \mathfrak{S}(x,\mathcal{D}_k)\) 的内部。\(E \subset \mathbb{R}^n\) 的星覆盖是二进立方体族 \(\mathbf{Q}\)，使得对每个 \(x \in E\)，存在 \(k_x \in \mathbb{Z}\) 满足 \(\mathbf{St}(x, \mathbf{D}_{k_x}) \subset \mathbf{Q}\)；在这种情况下

![](img/36b4c32b0578ddea9d7da17b31ad6c87_37_0.png)

因此，紧集 \(K \subset \mathbb{R}^n\) 的星覆盖 \(\mathbf{Q}\) 具有有限互不重叠的子覆盖。

### 引理 2.2.1.

设 $\delta$ 是定义在集合 $E \subset \mathbb{R}^n$ 上的正函数，并设 $0 \leq \varepsilon \leq n$。给定 $\varepsilon > 0$，集合 $E$ 具有满足下列条件的星覆盖 $\mathbf{C}$：

- (1) 对每个 $C \in \mathbf{C}$，存在 $x_C \in C \cap E$，使得 $d(C)\langle x_C \rangle < \delta(x_C)$；
- (2) $\sum_{C \in \mathbf{C}} \mathrm{d}(C)^{\iota} \leq \kappa \left[ \mathfrak{H}^{\iota}(E) + \varepsilon \right]$，其中 $\kappa := \kappa(n) > 0$。

证明。为避免平凡情形，假设 $E \neq \emptyset$。记 $\mathbf{B}$ 为满足条件 (1) 的所有二进立方体 $C$ 构成的族。对 $k \in \mathbb{N}$ 和 $x \in \mathbb{R}^n$，令

![](img/36b4c32b0578ddea9d7da17b31ad6c87_37_1.png)

显然，$\{ B_k \}$ 是一个递增序列。此外，$E \subset \bigcup_{k=1}^{\infty} B_k$，因为

![](img/36b4c32b0578ddea9d7da17b31ad6c87_37_2.png)

断言。对每个 $k \in \mathbb{N}$，$\mathbb{R}^n - B_k = \text{int}( \mathbf{D}_{\geq k} - \mathbf{B} )$。特别地，每个 $B_k$ 是 Borel 集。

证明。若 $x \notin B_k$，则某个 $C_x \in \mathbf{St}(x, \mathbf{D}_{\geq k})$ 不属于 $\mathbf{B}$。因此 $x \in C_x$ 且 $C_x \in \mathbf{B}$。于是 $x \in \text{int}( \mathbf{D}_{\geq k} - \mathbf{B} )$。反之，若 $x \in \text{int}( \mathbf{D}_{\geq k} - \mathbf{B} )$，则对某个 $D_x \in \mathbf{D}_{\geq k} - \mathbf{B}$ 有 $x \in D_x$。因此 $\mathbf{St}(x, \mathbf{D}_{\geq k}) \not\subset \mathbf{B}$，这意味着 $x \notin B_k$。

若 $E_1 := E \cap B_1$，且对 $k = 2, 3, \dots$ 有 $E_k := E \cap ( B_k - B_{k-1} )$，则

![](img/36b4c32b0578ddea9d7da17b31ad6c87_37_3.png)

选取 $E_k \neq \emptyset$。由命题 1.4.4，存在 $E_k$ 的覆盖 $\mathbf{Q}_k \subset \mathbf{D}_{\geq k}$，使得对每个 $Q \in \mathbf{Q}_k$ 有 $E_k \cap Q \neq \emptyset$，且

现在 $\mathcal{C}_k \subset \mathcal{D}_{\ge k}$ 且 $E_k \subset B_k$。由于每个 $C \in \mathcal{C}_k$ 与 $E_k$ 相交，$B_k$ 的定义蕴含 $C \in \mathcal{B}$。因此 $\mathcal{C}_k \subset \mathcal{B}$，我们可以看到族 $\mathcal{E} := \bigcup_{k=1}^\infty \mathcal{C}_k$ 是 $E$ 的星覆盖且满足条件 (1)。令 $\kappa := 3^n \beta'$，我们得到
\[
\sum_{C \in \mathcal{E}} d(C)^t \le \sum_{k=1}^\infty \sum_{C \in \mathcal{C}_k} d(C)^t \le \kappa \sum_{k=1}^\infty [3^t \kappa(E_k) + \epsilon 2^{-k}] = \kappa [3^t \kappa(E) + \epsilon].
\]

### 命题 2.2.2.

设 $\mathcal{E}$ 是二进图形 $A$ 的互不相交子集族，且对每个 $E \in \mathcal{E}$ 选取实数 $0 \le t_E \le n$ 和 $\epsilon_E > 0$。给定 $\delta : A \to \mathbb{R}_+$，存在一个 $\delta$-精细的二进划分
\[
P := \{(C_1, x_1), \dots, (C_p, x_p)\}
\]
使得 $[P] = A$，且固定 $\kappa = \kappa(n) > 0$，不等式
\[
\sum_{x_i \in E} d(C_i)^t \le \sum_{C \in \mathcal{E}} d(C)^t \le \kappa [3^t \kappa(E) + \epsilon_E]
\]
对每个 $E \in \mathcal{E}$ 成立。

证明。存在 $k \in \mathbb{N}$，使得 $A$ 是 $k$-立方体的并。扩大 $\mathcal{E}$ 并减小 $\delta$，我们可以假设 $\bigcup \mathcal{E} = A$，且对每个 $x \in A$ 有 $\delta(x) < 2^{-k}\sqrt{n}$。根据引理 2.2.1，令 $\mathcal{C}_E$ 为与 $\delta_E := \delta | E$、$t_E$ 和 $\epsilon_E$ 相关联的 $E \in \mathcal{E}$ 的星覆盖。对每个 $C \in \mathcal{C}_E$，选取 $x_C \in E \cap C$，使得 $d(C) < \delta_E(x_C)$。由于 \(\mathfrak{E} := \bigcup_{E \in \mathcal{E}} \mathcal{C}_E\) 是紧集 $A$ 的星覆盖，在 \(\mathfrak{E}\) 中存在互不重叠的立方体 $C_1, \dots, C_p$，使得 $A \subset \bigcup_{i=1}^p C_i$。因此
\[
P := \{(C_i, x_{C_i}) : [C_i \cap A] > 0\}
\]
是一个 $\delta$-精细的二进划分，且 $A \subset [P]$。由于我们对 $\delta$ 的假设蕴含只要 $[C_i \cap A] > 0$ 就有 $C_i \subset A$，因此我们得到 $[P] = A$。由于 $\mathcal{E}$ 是不相交族，对每个 $E \in \mathcal{E}$ 有 $\{C_i : x_{C_i} \in E\} \subset \mathcal{C}_E$。因此，取与引理 2.2.1 相同的 $\kappa$，不等式
\[
\sum_{x_C \in E} d(C)^t \le \sum_{C \in \mathcal{E}} d(C)^t \le \kappa [3^t \kappa(E) + \epsilon_E]
\]
对每个 $E \in \mathcal{E}$ 成立。

### 注记 2.2.3.

引理 2.2.1 和命题 2.2.2 归功于 W.B. Jurkat [42, 第 4 节]。经典 Cousin 引理 [17] 或 [51, 引理 2.6.1]，以及 E.J. Howard [41, 引理 5] 得到的推广，都是命题 2.2.2 的直接推论。

## 2.3. 容许映射

**定义 2.3.1.** 设 $E \subset \mathbb{R}^n$ 为任意集合。若存在数 $0 \le s_k < 1$，以及互不相交、可能为空的集合 $E_k \subset E$，使得 $\phi$ 在 $E \setminus \bigcup_{k=1}^{\infty} E_k$ 中逐点 Lipschitz，且对 $k = 1, 2, \ldots,$ 下列条件成立，则称映射 $\phi : E \to \mathbb{R}^m$ 为*容许的*：

- (i) $E_k$ 是 $\mathcal{G}^{n-1+s_k}$ $\sigma$-有限的，且对每个 $x \in E_k$ 有 $\mathcal{H}_{s_k}\phi(x) < \infty$；
- (ii) $\mathcal{H}^{n-1+s_k}(E_k) > 0$ 蕴含对每个 $x \in E_k$ 有 $\mathcal{H}_{s_k}\phi(x) = 0$。

从集合 $E$ 到 $\mathbb{R}^m$ 的所有容许映射构成的族记为 $\mathrm{Adm}(E;\mathbb{R}^m)$，我们将 $\mathrm{Adm}(E)$ 写作 $\mathrm{Adm}(E;\mathbb{R})$ 的简写。

注意，在定义 2.3.1 中，对例外集 $E_k$ 没有施加*任何拓扑限制*。

**注记 2.3.2.** 若 $\mathcal{H}^{n-1+s_k}(E_k) = \infty$，则 $E_k = \bigcup_{j\in\mathbb{N}} E_{k,j}$，其中 $E_{k,j}$ 是满足 $\mathcal{H}^{n-1+s_k}(E_{k,j}) < \infty$ 的互不相交集合。因此，将每个满足 $\mathcal{H}^{n-1+s_k}(E_k) = \infty$ 的对 $(E_k, s_k)$ 用集合 $\{(E_{k,j}, s_k) : j \in \mathbb{N}\}$ 替换，定义 2.3.1 的条件 (i) 可以用下列条件替换：

- (i*) $\mathcal{H}^{n-1+s_k}(E_k) < \infty$，且对每个 $x \in E_k$ 有 $\mathcal{H}_{s_k}\phi(x) < \infty$。

这一观察将简化以后的论证。

**注记 2.3.3.** 设 $E \subset \mathbb{R}^n$ 且 $\phi \in \mathrm{Adm}(E;\mathbb{R}^m)$。则对所有 $x \in E$ 有 $\mathcal{H}_0\phi(x) < \infty$，且对所有 $x \in E \setminus T$ 有 $\mathcal{H}_0\phi(x) = 0$，其中 $T \subset E$ 是 $\mathcal{H}^{n-1}$ 可忽略的。因此 $\phi$ 在 $E$ 中局部有界，且在 $E-T$ 中连续。于是，若 $E$ 是 $\mathcal{H}^{n-1}$ 可测的，则 $\phi$ 也是；若 $E$ 是紧的，则 $\phi$ 是有界的。由于每个集合 $E_k$ 是可忽略的，Stepanoff 定理蕴含 $\phi$ 在几乎所有 $x \in \mathrm{int}\,E$ 处可微。对每个 $B \subset A$，限制 $\phi|_B$ 属于 $\mathrm{Adm}(B;\mathbb{R}^m)$。

**注记 2.3.4.** 一个常见的映射 $\phi : E \to \mathbb{R}^m$ 在 $E$ 中局部有界，在 $\mathcal{H}^{n-1}$ 可忽略集 $T \subset E$ 外连续，且在 $\mathcal{H}^{n-1}$ $\sigma$-有限集 $S \subset E$ 外逐点 Lipschitz [53, 定理 2.9]。令 $s_k := 0$（$k = 1, 2, \ldots,$），
$$E_1 := T, \quad E_2 := S - T, \quad \text{and} \quad E_k = \emptyset$$
对 $k = 3, 4, \ldots,$ 成立，我们看到 $\phi$ 是容许的。由于局部有界和逐点 Lipschitz 是由 Hölder 常数所表示的尺度中的极端点，考虑容许映射是自然的。

**命题 2.3.5.** 设 $E \subset \mathbb{R}^n$。在逐点加法和乘法下，$\mathrm{Adm}(E)$ 是交换环，且 $\mathrm{Adm}(A;\mathbb{R}^m)$ 是 $\mathrm{Adm}(E)$ 上的模。



### 引理 2.3.6

**证明。** 取 $\varphi,\psi \in \operatorname{Adm}(E;\mathbb{R}^m)$ 和 $g \in \operatorname{Adm}(E)$，只需证明 $\varphi+\psi$ 和 $g\varphi$ 属于 $\operatorname{Adm}(E;\mathbb{R}^m)$。由于另一证明类似，我们只证明 $\theta = g\varphi$ 属于 $\operatorname{Adm}(E;\mathbb{R}^m)$。设 $\{r_k\}$ 和 $\{s_k\}$ 是 $(0,1]$ 中的序列，且 $\{A_k\}$ 和 $\{B_k\}$ 是 $E$ 的不相交子集序列，分别按定义 2.3.1 对应于 $\varphi$ 和 $g$。再令 $A_0 := E - \bigcup_{k\in\mathbb{N}} A_k$，$B_0 := E - \bigcup_{k\in\mathbb{N}} B_k$，且 $r_0=s_0=1$。定义

$$ t_{i,j} := \min\{r_i,s_j\} \quad \text{and} \quad E_{i,j} := A_i \cap B_j $$

对 $i,j=0,1,\ldots$，并注意到当 $(i,j)\ne(0,0)$ 时 $0 \le t_{i,j} < 1$，且 $E$ 是不相交族 $\{E_{i,j}: i,j=0,1,\ldots\}$ 的并。由注记 2.3.3，$\varphi$ 和 $g$ 在 $E$ 中均局部有界。直接计算表明，存在函数 $a,b:E\to\mathbb{R}_+$ 使得

$$ H_{t_{i,j}}\theta(x) \le a(x)H_{r_i}\varphi(x)+b(x)H_{s_j}g(x) $$

对每个 $x\in E_{i,j}$ 和 $i,j=0,1,\ldots$ 成立。因此 $\theta$ 在

$$ E_{0,0}=E-\bigcup\{E_{i,j}: i,j=0,1,\ldots \text{ and } (i,j)\ne(0,0)\}, $$

中逐点 Lipschitz，且对每个 $(i,j)\ne(0,0)$，下列条件成立：

- (i) $E_{i,j}$ 是 $\mathcal{G}^{n-1+t_{i,j}}$-$\sigma$-有限的，且对每个 $x\in E_{i,j}$ 有 $H_{t_{i,j}}\theta(x)<\infty$；
- (ii) $\mathcal{G}^{n-1+t_{i,j}}(E_{i,j})>0$ 蕴含对每个 $x\in E_{i,j}$ 有 $H_{t_{i,j}}\theta(x)=0$。

这就验证了 $\theta$ 是容许映射。 $\square$

设 $A$ 是一个二进图形，设 $v\in\operatorname{Adm}(A;\mathbb{R}^n)$，并由公式定义 $f:A\to\mathbb{R}$ 为

$$ f(x):=\begin{cases}\operatorname{div}v(x) & \text{if } x\in\operatorname{int}A \text{ and } v \text{ is differentiable at } x,\\ 0 & \text{otherwise.}\end{cases} $$

对每个 $\varepsilon>0$ 和每个 $\delta:A\to\mathbb{R}_+$，存在一个 $\delta$-细二进划分 $P:=\{\{C_1,x_1\},\ldots,\{C_p,x_p\}\}$ 使得 $[P]=A$ 且

$$ \left|\sum_{i=1}^p f(x_i)|C_i|-\int_{\partial A} v\cdot\nu_A\,d\mathcal{G}^{n-1}\right|<\varepsilon. $$

**证明。** 由注记 2.3.3，通量

$$ F:B\mapsto\int_{\partial B} v\cdot\nu_B\,d\mathcal{G}^{n-1} $$

在所有图形 $B\subset A$ 的族上有定义。根据注记 2.3.2，存在数 $0\le s_k<1$ 和不相交的、可能为空集的集合 $E_k\subset A$，使得 $v$ 在 $A-\bigcup_{k=1}^\infty E_k$ 中逐点 Lipschitz，且对 $k=1,2,\ldots$，下列条件成立：

- (i*) $\mathcal{G}^{n-1+s_k}(E_k)<\infty$，且对每个 $x\in E_k$ 有 $H_{s_k}v(x)<\infty$；
- (ii*) $\mathcal{G}^{n-1+s_k}(E_k)>0$ 蕴含对每个 $x\in E_k$ 有 $H_{s_k}v(x)=0$。

由 Stepanoff 定理，$A \cup \bigcup_{i=1}^{\infty} E_{k}$ 是不相交集合 $E_{0}$ 和 $D \subset$ int $A$ 的并，使得 $\mathfrak{H}_{\sigma}^{\alpha}(E_{0}) = 0$ 且 $v$ 在每个 $x \in D$ 可微。因此 $A$ 是不相交集合 $D, E_{0}, E_{1}, \ldots$ 的并，并令 $s_{0}=1$。族 $\{(E_{k}, s_{k}): k=0,1,\ldots \}$ 是不相交子族

$$ \{(E_{k}, s_{k}): \mathfrak{H}_{*}^{\alpha-1+s_{k}}(E_{k}) > 0\} \text{ and } \{(E_{k}, s_{k}): \mathfrak{H}_{*}^{\alpha-1+s_{k}}(E_{k}) = 0\}, $$

的不相交并，我们分别将其编号为 $\{(E_{i}^{+}, s_{i}^{+}): i \ge 1\}$ 和 $\{(E_{i}^{0}, s_{i}^{0}): i \ge 1\}$。对 $i, j \in \mathbb{N}$，令

$$ E_{i,j}^{0} := \{x \in E_{i}^{0}: j-1 \le \mathcal{H}_{v_{j}}^{\alpha} v(x) < j\} $$

并定义 $t_{i}^{+} := n-1 + s_{i}^{+}$ 和 $t_{i}^{0} := n-1+s_{i}^{0}$。现在 $A-D$ 是不相交集合 $E_{i}^{+}$ 和 $E_{i,j}^{0}$ 的并。选取 $c_{i} > \mathfrak{H}_{*}^{t_{i}^{+}}(E_{i}^{+})$ 并取 $\varepsilon > 0$。由推论 2.1.3，存在 $\gamma: A \rightarrow \mathbb{R}_{+}$ 使得对每个立方体 $C \subset A$，下列条件满足：

- (1) 若对某个 $x \in D \cap C$ 有 $d(C) < \gamma(x)$，则 $|f(x)C| - |F(C)| \le \varepsilon |C|$，
- (2) 若对某个 $x \in E_{i}^{+} \cap C$ 有 $d(C) < \gamma(x)$，则 $|F(C)| \le \varepsilon 2^{-i} c_{i}^{-1} d(C) t_{i}^{+}$，
- (3) 若对某个 $x \in E_{i,j}^{0} \cap C$ 有 $d(C) < \gamma(x)$，则 $|F(C)| \le 2 \eta j d(C) t_{i}^{0}$。

接着选取 $\delta: A \rightarrow \mathbb{R}_{+}$。不妨设 $\delta \le \gamma$。根据命题 2.2.2，存在 $\delta$-细映射 $P := \{(C_{i}, x_{i}), \ldots, (C_{p}, x_{p})\}$ 使得 $|P| = A$，且对 $\kappa = \kappa(n) > 0$，

$$ \sum_{x_{k} \in E_{i}^{+}} d(C_{k}) t_{i}^{+} \le \kappa c_{i} \quad \text{and} \quad \sum_{x_{k} \in E_{i,j}^{0}} d(C_{k}) t_{i}^{0} \le \varepsilon j^{-1} 2^{-i-j}. $$

由于对每个 $x \in A-D$ 有 $f(x) = 0$，这些不等式、条件 (1)–(3) 以及观察 2.1.1 蕴含该引理：

$$
\begin{aligned}
\left| \sum_{k=1}^{p} f(x_{k}) |C_{k}| - \int_{D} v \cdot \nu_{A} d\mathcal{H}^{\alpha-1} \right| & \\
\le \sum_{x_{k} \in D} |f(x_{k})C_{k} - F(C_{k})| + \sum_{x_{k} \in A-D} |F(C_{k})| & \\
\le \varepsilon \sum_{x_{k} \in D} |C_{k}| + \sum_{i \ge 1} \left[ \sum_{x_{k} \in E_{i}^{+}} |F(C_{k})| + \sum_{j=1}^{\infty} \sum_{x_{k} \in E_{i,j}^{0}} |F(C_{k})| \right] & \\
\le \varepsilon |A| + \varepsilon \sum_{i \ge 1} \left[ 2^{-i} c_{i}^{-1} \sum_{x_{k} \in E_{i}^{+}} d(C_{k}) t_{i}^{+} + 2 \eta \sum_{j=1}^{\infty} j \sum_{x_{k} \in E_{i,j}^{0}} d(C_{k}) t_{i}^{0} \right] & \\
\le \varepsilon |A| + \varepsilon \kappa \sum_{i=1}^{\infty} 2^{-i} + 2 \eta \varepsilon \sum_{i,j=1}^{\infty} 2^{-i-j} = \varepsilon (|A| + \kappa + 2 \eta).
\end{aligned}
\quad \square
$$

### 定理 2.3.7

设 $A$ 是一个二进图形。若 $v \in \operatorname{Adm}(A;\mathbb{R}^n)$ 使得 $\operatorname{div} v$ 属于 $L^1(A)$，则

$$ \int_A \operatorname{div} v\, d\mathcal{L}^n = \int_{\partial A} v\cdot \nu_A\, d\mathcal{H}^{n-1}. $$

**证明。** 按引理 2.3.6 定义 $f$，我们有 $f\in L^1(A)$ 且

$$ \int_A f\, d\mathcal{L}^n = \int_A \operatorname{div} v\, d\mathcal{L}^n. $$

取 $\varepsilon>0$，并根据 Henstock 引理选取与 $\varepsilon$ 和 $f$ 相关联的函数 $\delta:A\to\mathbb{R}_+$。由引理 2.3.6，存在 $\delta$-细划分 $P:=\{(C_1,x_1),\ldots,(C_p,x_p)\}$ 使得 $[P]=A$ 且

$$ \left|\int_A \operatorname{div} v\, d\mathcal{L}^n - \int_{\partial A} v\cdot \nu_A\, d\mathcal{H}^{n-1}\right| \le \left|\int_A f\, d\mathcal{L}^n - \sum_{i=1}^p f(x_i)|C_i|\right| + \left|\sum_{i=1}^p f(x_i)|C_i| - \int_{\partial A} v\cdot \nu_A\, d\mathcal{H}^{n-1}\right| < 2\varepsilon. \quad \square $$

### 注记 2.3.8

有必要作一些说明。

- (1) 若 $v\in \operatorname{Lip}(A;\mathbb{R}^n)$，则定理 2.3.7 的假设成立，因为 $\|\operatorname{div} v\|_{L^\infty(A)}\le n\operatorname{Lip} v$。

- (2) 令 $v(0):=0$，且对 $x\in\mathbb{R}^n-\{0\}$ 令 $v(x):=x\cos|x|^{-n-1}$。则 $v\in \operatorname{Adm}(\mathbb{R}^n;\mathbb{R}^n)$，但若 $A$ 是包含 0 的图形，则 $\operatorname{div} v$ 不属于 $L^1(A)$。尽管如此，$v$ 的通量仍可通过一个扩展 Lebesgue 积分的平均过程由 $\operatorname{div} v$ 计算。关于这一现象的更深入分析，我们建议感兴趣的读者参阅 [49, 51]；另见下文第 9 章。

- (3) 假设 $n=1$，并令 $v:\mathbb{R}\to\mathbb{R}$ 几乎处处可微且满足
    $$ \int_a^b v'\, d\mathcal{L}^1 = v(b)-v(a) $$
    对每个二进单元 $[a,b]\subset\mathbb{R}$。由于 [29, 第 2.4.3 节] 蕴含
    $$ \mathcal{H}^s\left(\{x\in\mathbb{R}: H_s v(x)>0\}\right)=0 $$
    对每个 $0\le s<1$，定义 2.3.1 的条件 (ii) 不能省略。Cantor–Vitali 函数（下文例 9.2.5）及其多维类比 [54] 为容许向量场的定义提供了另一理由。

- (4) 显然，使用本质上相同的论证，散度定理可以推广到任意图形。我们采用二进图形只是为了方便。定理 2.3.7 只是一个初步结果


result, sufficient for proving a satisfactory integration by parts theorem stated below.

### 定理 2.3.9（分部积分）

设 \( \Omega \subset \mathbb{R}^n \) 为开集，且 \( v : \Omega \rightarrow \mathbb{R}^n \) 与 \( g : \Omega \rightarrow \mathbb{R} \) 都在 \( \Omega \) 中局部有界并且几乎处处逐点 Lipschitz。假设 \( \text{div}\ v \in L^1_{\text{loc}}(\Omega) \) 且 \( Dg \in L^1_{\text{loc}}(\Omega; \mathbb{R}^{n}) \)。若 \( gv \in \text{Adm}(\Omega; \mathbb{R}^n) \) 且 \( \operatorname{spt}(gv) \subset \bar{\Omega} \)，则

\[ \int_{\Omega} g(x)\,\text{div}\ v(x)\,dx = -\int_{\Omega} Dg(x) \cdot v(x)\,dx. \]

**证明。** 令 \( w = gv \)，并设 \( A \subset \bar{\Omega} \) 是一个二进图形（dyadic figure），满足 \( \operatorname{spt}\ w \subset \operatorname{int}\ A \)。由假设，\( v \) 与 \( g \) 在 \( A \) 中可测且有界。因此

\[ \text{div}\ w = g\,\text{div}\ v + Dg \cdot v \]

属于 \( L^1(A) \)。由于 \( w \upharpoonright \partial A = 0 \)，定理 2.3.7 给出

\[ 0 = \int_A \text{div}\ w(x)\,dx = \int_A g(x)\,\text{div}\ v(x)\,dx + \int_A Dg(x) \cdot v(x)\,dx. \quad (\ast) \]

设 \( x \in \Omega - A \)。则 \( \text{div}\ v(x) = 0 \)，因为 \( w \) 在开集 \( \Omega - A \) 中为零。于是 \( g(x)\,\text{div}\ v(x) = -Dg(x) \cdot v(x) \)，且 \( g(x) = 0 \) 与 \( v(x) = 0 \) 二者之一成立。这表明 \( \operatorname{spt}(g\,\text{div}\ v) \) 与 \( \operatorname{spt}(Dg \cdot v) \) 都是 \( \bar{A} \) 的子集，而定理由 \( (\ast) \) 推出。

### 注记 2.3.10

分部积分定理通常应用于 \( g \) 与 \( v \) 均可容许（admissible），并且 \( g \) 或 \( v \) 之一具有含于 \( \Omega \) 中的紧支集的情形；参见命题 2.3.5。

## 2.4. 二进图形的收敛性

由于（二进）图形对于应用而言过于特殊，将散度定理推广到更大一类的集合是可取的。仅出于增强直观的目的，我们描述解决此问题的最直接途径的第一步。我们的主要结果将取自 R. Caccioppoli [14] 与 E. De Giorgi [18, 19] 那些不那么显而易见但更为有效的思想。

### 引理 2.4.1

设 \( \{A_i\} \) 是可测集序列，并设 \( E \subset \mathbb{R}^n \) 为任意集合。若 \( \lim |E \triangle A_i| = 0 \)，则 \( E \) 可测，且对每个 \( f \in L^1(\mathbb{R}^n) \)，

\[ \lim \int_{A_i} f(x)\,dx = \int_E f(x)\,dx. \]

**证明。** 由于 \( \lim |E - A_i| = \lim |A_i - E| = 0 \)，必要时取子列，我们可以假设对 \( i = 1, 2, \dots \) 有 \( |E - A_i| \leq 2^{-i} \) 且 \( |A_i - E| \leq 2^{-i} \)。令

\[ I := \liminf A_i = \bigcap_{j=1}^{\infty} \bigcup_{i \geq j} A_i \quad \text{和} \quad S := \limsup A_i = \bigcap_{j=1}^{\infty} \bigcup_{i \geq j} A_i, \]

我们推出 \( |E - I| = |S - E| = 0 \)。由于 \( I \subset S \) 蕴含 \( |E \triangle I| = |E \triangle S| = 0 \)，集合 \( E \) 可测且 \( \lim \|\chi_E - \chi_{A_i}\|_{L^1(\mathbb{R}^n)} = 0 \)。\( \{A_i\} \) 的任一子列 \( \{B_j\} \) 都有一个子列 \(\{C_i\}\)，使得 \(\lim \chi_{C_i} = \chi_E\) 几乎处处成立。于是对 \(f \in L^1(\mathbb{R}^n)\)，控制收敛定理给出

\[ \lim \bigg| \int_E f(x)\,dx - \int_{C_i} f(x)\,dx \bigg| \leq \lim \int_{\mathbb{R}^n} |\chi_E(x) - \chi_{C_i}(x)| \cdot |f(x)|\,dx = 0. \]

由 \(\{B_i\}\) 的任意性，引理得证。

回顾 \(\mathbb{R}^n\) 中所有二进图形构成的族记为 \(\mathcal{D}\mathcal{F}\)。若下列条件满足，则称 \(\mathcal{D}\mathcal{F}\) 中的序列 \(\{A_i\}\) 收敛到集合 \(E \subset \mathbb{R}^n\)：

-   (i) 每个 \(A_i\) 都含于一个固定的紧集 \(K \subset \mathbb{R}^n\) 中。
-   (ii) \(\lim |A_i \triangle E| = 0\) 且 \(\sup \mathfrak{H}^{n-1}(\partial A_i) < \infty\)。

由引理 2.4.1，集合 \(E\) 可测。

给定二进图形 \(A\) 与 \(B\)，我们定义互不重叠的二进图形

\[A \ominus B := \operatorname{cl}(A - \bar{B}) \quad \text{和} \quad A \odot B := \operatorname{cl}[\operatorname{int}(A \cap \bar{B})],\]

并注意到 \(A = (A \odot B) \cup (A \ominus B)\)。

**命题 2.4.2。** 设 \(F\) 为 \(v \in C(\mathfrak{F}_0, \mathbb{R}^{n})\) 的通量（flux），并设 \(\{A_i\}\) 是 \(\mathcal{D}\mathcal{F}\) 中收敛到集合 \(E \subset \mathbb{R}^n\) 的序列。则存在有限极限

\[ \bar{F}(E) := \lim F(A_i), \]

它不依赖于序列 \(\{A_i\}\) 的选取。

**证明。** 设 \(K \subset \mathbb{R}^n\) 是包含所有图形 \(A_i\) 的紧集，并令 \(c = \sup \mathfrak{H}^{n-1}(\partial A_i)\)。取 \(\varepsilon > 0\)，利用 Stone–Weierstrass 逼近 [62, 定理 7.32] 找到一个向量场 \(w \in C^1(\mathfrak{F}_0; \mathbb{R}^n)\)，使得 \(\|v - w\|_{L^\infty(K; \mathbb{R}^n)} \leq \varepsilon\)。根据定理 2.3.7，

\[ \begin{aligned} |F(A_i \ominus A_j)| & \leq \bigg| \int_{\partial(A_i \ominus A_j)} (v-w) \cdot \nu_{A_i \ominus A_j} \,d\mathfrak{H}^{n-1} \bigg| \\ & \qquad\qquad + \bigg| \int_{\partial(A_i \odot A_j)} w \cdot \nu_{A_i \odot A_j} \,d\mathfrak{H}^{n-1} \bigg| \\ & \leq c \mathfrak{H}^{n-1}[\partial(A_i \ominus A_j)] + \bigg| \int_{A_i \triangle A_j} \operatorname{div}w(x)\,dx \bigg| \\ & \leq 2c\varepsilon + \|\operatorname{div}w\|_{L^\infty(K)} |A_i \triangle A_j|, \end{aligned} \]

这是因为 \(\partial(A_i \ominus A_j) \subset \partial A_i \cup \partial A_j\)。由观察 2.1.1，

\[ \begin{aligned} |F(A_i) - F(A_j)| & = |F(A_i \odot A_j) + F(A_i \ominus A_j)| - [F(A_j \odot A_i) + F(A_j \ominus A_i)] \\ & \leq |F(A_i \odot A_j)| + |F(A_j \odot A_i)| \\ & \leq \|\operatorname{div}w\|_{L^\infty(K)} (|A_i \triangle A_j| + |A_j \triangle A_i|) + 4c\varepsilon \\ & = \|\operatorname{div}w\|_{L^\infty(K)} |A_i \triangle A_j| + 4c\varepsilon. \end{aligned} \]

容易验证族 \(\overline{\mathbf{DF}}\) 关于并、交与集合差运算是封闭的，因为
\[ \partial(A \cup B) \cup \partial(A \ominus B) \cup \partial(A \odot B) \subset \partial A \cup \partial B. \]
由命题 2.4.2 可知，2.1 节中在图形上定义的 \(v \in C(\mathbb{R}^n; \mathbb{R}^n)\) 的通量 $F$ 具有唯一的延拓 $\bar{F}: \overline{\mathbf{DF}} \to \mathbb{R}$，仍称为 $v$ 的通量。

**命题 2.4.3。** 若 $\bar{F}: \overline{\mathbf{DF}} \to \mathbb{R}$ 是 $v \in C(\mathbb{R}^n; \mathbb{R}^n)$ 的通量，则对每一对不重叠的集合 $A, B \in \overline{\mathbf{DF}}$，
\[ \bar{F}(A \cup B) = \bar{F}(A) + \bar{F}(B) \]
成立。

**证明。** 设 $\{A_k\}$ 与 $\{B_k\}$ 分别是 $\overline{\mathbf{DF}}$ 中收敛到 $A$ 与 $B$ 的序列。

由 $(A_k - B_k) \subset A - A_k$ 以及 $A - (A_k - B_k) = (A - A_k) \cup (A \cap B) \subset (A - A_k) \cup (B_k - B)$，我们推出 $\lim |(A_k \ominus B_k) \triangle (A \ominus B)| = 0$。由于 $\partial(A_k \ominus B_k) \subset \partial A_k \cup \partial B_k$，序列 $\{A_k \ominus B_k\}$ 与 $\{(A_k \ominus B_k) \cup B_k\} = \{A_k \cup B_k\}$ 分别收敛到 $A \ominus B$ 与 $A \cup B$。因此
\[ \bar{F}(A \cup B) = \lim F[(A_k \ominus B_k) \cup B_k] = \lim F(A_k \ominus B_k) + \lim F(B_k) = \bar{F}(A \ominus B) + \bar{F}(B) = \bar{F}(A) + \bar{F}(B). \]
*（注：OCR 文本给出 `lim F(A_k \ominus B_k) + lim F(B_k) = \bar{F}(A) + \bar{F}(B)`。在不交并的语境下，若 $A$ 与 $B$ 不重叠，则 $A \ominus B = A$。然而，标准证明逻辑表明 $A_k \cup B_k$ 收敛到 $A \cup B$。若 $A, B$ 不交，则 $A_k \ominus B_k$ 收敛到 $A$。所以 $\bar{F}(A_k \ominus B_k) \to \bar{F}(A)$。OCR 文本在最后一步等式中给出 `\bar{F}(A) + \bar{F}(B)`。我将保留逻辑脉络，但在 `ominus` 与 `cup` 可能被混淆之处更正明显的符号错误。仔细查看 OCR：`lim F(A_k \ominus B_k) + \lim F(B_k) = \bar{F}(A) + \bar{F}(B)`。这蕴含 $A_k \ominus B_k$ 收敛到 $A$。若 $A$ 与 $B$ 不交，这是成立的。所以该公式成立。）*

**命题 2.4.4。** 设 $\bar{F}: \overline{\mathbf{DF}} \to \mathbb{R}$ 为 $v \in C(\mathbb{R}^n; \mathbb{R}^n)$ 的通量。若 $v$ 可容许且 $\text{div } v$ 属于 $L^1_{\text{loc}}(\mathbb{R}^n)$，则对每个 $E \in \overline{\mathbf{DF}}$，
\[ \bar{F}(E) = \int_E \text{div } v(x) \, dx. \]

**证明。** 若 $\{A_k\}$ 是收敛到 $E$ 的二进图形序列，则命题 2.4.2、定理 2.3.7 与引理 2.4.1 蕴含
\[ \bar{F}(E) = \lim \int_{A_k} \text{div } v(x) \, dx = \int_E \text{div } v(x) \, dx. \]

命题 2.4.4 为 $\overline{\mathbf{DF}}$ 中的集合建立了散度定理，而这些集合正是我们所期望的二进图形的推广（参见下面的推论 6.7.4）。然而，通量 $\bar{F}: \overline{\mathbf{DF}} \to \mathbb{R}$ 并不具备由公式 (2.11) 定义的通量 $F: \mathbf{DF} \to \mathbb{R}$ 所具有的几何内涵。这一点将在下面的第 4–6 章中予以弥补，尽管需要付出相当可观的努力。我们将证明，每个集合 $E \in \overline{\mathbf{DF}}$ 都具有一个“本质边界” $\partial^* E$（在此语境下常记为 $\partial E$，与拓扑边界不同）以及一个“单位外法向量” $\nu_E$，后者在本质边界上 $\mathcal{H}^{n-1}$ 几乎处处有定义，使得向量场 $v \in C(\mathbb{R}^n; \mathbb{R}^n)$ 的通量 $\bar{F}$ 由公式
\[ \bar{F}(E) = \int_{\partial^* E} v \cdot \nu_E \, d\mathcal{H}^{n-1} \]
计算，该式类似于 (2.11)；参见下面的公式 (6.5.1)。
*（注：OCR 中有诸如 `\partial E, \nu \cdot v_E` 与 `\mathcal{C}^{n-1}` 这类乱码符号。标准几何测度论对积分测度使用 $\mathcal{H}^{n-1}$（Hausdorff 测度），对本质边界使用 $\partial^* E$ 或带有指定法向量的边界。我已为该语境恢复了标准数学记号。）*

### 注记 2.4.5

利用二进图形的收敛性，可以在 $\overline{\mathbf{DF}}$ 中定义一个由一致结构（uniformity）诱导的序列拓扑 $\mathfrak{T}$，并证明 $\overline{\mathbf{DF}}$ 是空间 $(\mathcal{DF}, \mathfrak{T})$ 的序列完备化；参见第 10.6 章，特别是 10.6 节。由于 $v \in C(\mathbb{R}^n; \mathbb{R}^n)$ 的通量 $F: (\mathcal{DF}, \mathfrak{T}) \to \mathbb{R}$ 依其可加性是一致连续的，它具有唯一的连续延拓 $\bar{F}: \overline{\mathbf{DF}} \to \mathbb{R}$——这一事实我们已在命题 2.4.2 中直接证明。




# 第 3 章
# 可去奇点

我们将研究柯西-黎曼方程、拉普拉斯方程和极小曲面方程的可去奇点。由于这些方程具有散度形式 $\mathrm{div}[\phi\langle Du\rangle]=0$，上一章建立的分部积分定理是一个自然工具。我们通过豪斯多夫测度定义可去集，大多不带任何拓扑限制。这些结果由简短而简单的论证建立，这些论证依赖于偏微分方程弱解与强解之间的关系。关于分布和弱解的一些基本事实将不加证明地陈述。我们并未试图综述有关可去奇点的漫长历史。

## 3.1. 分布

*多重指标*是一个 $n$ 元组 $\alpha := (\alpha_1, \dots, \alpha_n)$，其中 $\alpha_i$ 是非负整数。令 $|\alpha| := \sum_{i=1}^{n} \alpha_i$ 且

$$D^{\alpha} := D_1^{\alpha_1} \cdots D_n^{\alpha_n} = \left( \frac{\partial}{\partial \xi_1} \right)^{\alpha_1} \cdots \left( \frac{\partial}{\partial \xi_n} \right)^{\alpha_n}.$$

注意，若 $|\alpha|=0$，则对任意 $f : \mathbb{R}^n \to \mathbb{C}$ 有 $D^{\alpha}f = f$。

设 $\Omega \subset \mathbb{R}^n$ 是一个开集。采用约定 (1.1.2)，我们说 $C_c^{\infty}(\Omega; \mathbb{C})$ 中的序列 $\{\varphi_i\}$ *在检验函数意义下收敛于零*，如果下列条件成立：

- (i) 对某个开集 $U \Subset \Omega$，$\{\varphi_i\}$ 是 $C_c^{\infty}(U;\mathbb{C})$ 中的序列；
- (ii) 对每个多重指标 $\alpha$，$\lim |D^{\alpha} \varphi_i||_{L^{\infty}(\Omega;\mathbb{C})} = 0$。

配备该收敛性的复线性空间 $C_c^{\infty}(\Omega;\mathbb{C})$ 记为 $\mathcal{D}(\Omega;\mathbb{C})$，$\mathcal{D}(\Omega;\mathbb{C})$ 的元素称为*检验函数*。$\mathcal{D}(\Omega;\mathbb{C})$ 中由所有实值检验函数组成的实线性子空间记为 $\mathcal{D}(\Omega)$。

*分布*是线性泛函 $L: \mathcal{D}(\Omega;\mathbb{C}) \to \mathbb{C}$，使得

$$\lim L(\varphi_i)=0$$

对每个 $\mathcal{D}(\Omega; \mathbb{C})$ 中在检验函数意义下收敛于零的序列 $\{\varphi_i\}$ 成立。所有分布构成的复线性空间记为 $\mathcal{D}'(\Omega; \mathbb{C})$。实线性空间 $\mathcal{D}'(\Omega)$ 类似地定义。

**注 3.1.1.** 在下文例 3.6.5 中，我们在实值检验函数空间 $\mathcal{D}(\Omega)$ 中定义局部凸拓扑 $\mathcal{S}$，使得分布空间 $\mathcal{D}'(\Omega)$ 是 $(\mathcal{D}(\Omega), \mathcal{S})$ 的对偶空间。熟悉复局部凸空间的读者会立即认识到，可以在复值检验函数空间 $\mathcal{D}(\Omega; \mathbb{C})$ 中定义类似的拓扑 [64，第 6.2 节]。

**例 3.1.2.** 设 $f \in L^1_{loc}(\Omega; \mathbb{C})$，设 $\mu$ 是 $\Omega$ 中的拉东测度，并设 $v \in L^1_{loc}(\Omega; \mathbb{R}^n)$。线性泛函

$L_f : \varphi \mapsto \int_\Omega f \varphi dx : \mathcal{D}(\Omega; \mathbb{C}) \to \mathbb{C},$ (1)

$L_\mu : \varphi \mapsto \int_\Omega \varphi d\mu : \mathcal{D}(\Omega; \mathbb{C}) \to \mathbb{C},$ (2)

$F_v : \varphi \mapsto -\int_\Omega v \cdot D\varphi dx : \mathcal{D}(\Omega) \to \mathbb{R}$ (3)

是分布的例子。分布 $F_v$ 称为 $v$ 的分布散度，因为若 $v \in C^1(\Omega; \mathbb{R}^n)$，分部积分给出

$F_v(\varphi) = \int_\Omega \varphi \div v dx = L_{\div v}(\varphi)$

对每个检验函数 $\varphi \in \mathcal{D}(\Omega)$。

设 $\alpha$ 是一个多重指标。若 $f \in C^{|\alpha|}(\Omega; \mathbb{C})$，则反复应用分部积分定理得到

$\langle L_{D^\alpha f}, \varphi \rangle = \int_\Omega \varphi(x) D^\alpha f(x) dx$
$= (-1)^{|\alpha|} \int_\Omega f(x) D^\alpha \varphi(x) dx = (-1)^{|\alpha|} \langle L_f, D^\alpha \varphi \rangle$

对每个 $\varphi \in \mathcal{D}(\Omega; \mathbb{C})$。由于对任意分布 $L$，线性泛函

$\varphi \mapsto (-1)^{|\alpha|} \langle L, D^\alpha \varphi \rangle : \mathcal{D}(\Omega; \mathbb{C}) \to \mathbb{C}$

是分布，上式提示定义分布 $D^\alpha L$ 为

$\langle D^\alpha L, \varphi \rangle := (-1)^{|\alpha|} \langle L, D^\alpha \varphi \rangle$

对每个检验函数 $\varphi \in \mathcal{D}(\Omega; \mathbb{C})$。注意，

$D^\alpha L_f = L_{D^\alpha f}$

只要 $f \in C^{|\alpha|}(\Omega; \mathbb{C})$。关于检验函数和分布的更多信息可在许多标准教材中找到，例如 [64，第 6 章] 或 [27，第 5 章]。

## 3.2. 微分方程

具有常系数的*线性微分算子*是表达式

$$ A := \sum_{|\alpha|\le k} c_\alpha D^\alpha $$

其中 $k \in \mathbb{N}$，且对每个满足 $|\alpha| \le k$ 的多重指标 $\alpha$，$c_\alpha \in \mathbb{C}$。在开集 $\Omega \subset \mathbb{R}^n$ 中，我们考虑偏微分方程 $Au = 0$ 的两类解。

- **强解**是复值函数 $u \in C^k(\Omega;\mathbb{C})$，使得对每个 $x\in\Omega$ 有 $Au(x)=0$。
- **弱解**是复值函数 $u \in L^1(\Omega;\mathbb{C})$，使得 $Au=0$，其中 $A$ 如例 3.1.2 中 (1) 所定义。

因此，如果对

$$ \sum_{|\alpha|\le k} (-1)^{|\alpha|} c_\alpha \int_\Omega u(x) D^\alpha \varphi(x)\, dx = \langle Au,\varphi\rangle = 0 $$

成立，则 $u \in L^1(\Omega;\mathbb{C})$ 是 $Au=0$ 的弱解，其中 $\varphi \in \mathcal{D}(\Omega;\mathbb{C})$ 是任意检验函数。

对于多重指标 $\alpha = (\alpha_1,\ldots,\alpha_n)$ 和 $\mathbb{R}^n$ 中的 $x = (\xi_1,\ldots,\xi_n)$，令

$$ x^\alpha := \xi_1^{\alpha_1}\cdots \xi_n^{\alpha_n} $$

其中当 $\alpha_i=0$ 时 $\xi_i^{\alpha_i}=1$。复值函数

$$ p_A : x \mapsto \sum_{|\alpha|=k} c_\alpha x^\alpha : \mathbb{R}^n \to \mathbb{C} $$

称为 $A$ 的*特征多项式*。如果对每个 $x \in \mathbb{R}^n\setminus\{0\}$ 有 $p_A(x) \ne 0$，则算子 $A$ 称为*椭圆型*。注意，$A$ 的椭圆性由*主系数*决定，即由满足 $|\alpha| = k$ 的 $c_\alpha$ 决定。

**例 3.2.1.** 下列线性微分算子是椭圆型的。

- (1) *拉普拉斯*算子

$$ \Delta := D_1^2 + \cdots + D_n^2, $$

因为对每个 $x\in\mathbb{R}^n$ 有 $p_\Delta(x)=|x|^2$。

- (2) 当 $n=2$ 且 $i:=\sqrt{-1}$ 时，*全纯*算子

$$ \bar{\partial} := D_1 + iD_2, $$

因为对每个 $x=(\xi_1,\xi_2)\in\mathbb{R}^2$ 有 $p_{\bar{\partial}}(x)=\xi_1+i\xi_2$。

显然，方程 $Au = 0$ 的每个强解也是弱解。反之一般不成立，但下面的定理（证明见 [64，定理 8.12 的推论]）断言，当 $A$ 是椭圆型算子时，强解和弱解本质上相同。

**定理 3.2.2.**

设 $\Omega \subset \mathbb{R}^n$ 是开集，设 $A$ 是具有常系数的线性微分算子，并设 $u_w \in L^1(\Omega; \mathbb{C})$ 是方程 $Au = 0$ 的弱解。若 $A$ 是椭圆型的，则存在强解 $u_s \in C^\infty(\Omega; \mathbb{C})$，使得对几乎所有 $x \in \Omega$ 有 $u_s(x) = u_w(x)$。

## 3.3. 全纯函数

本节始终假设 $\Omega$ 是复平面 $\mathbb{C}$ 的开子集。复值函数 $f \in C^1(\Omega; \mathbb{C})$ 称为全纯的，如果柯西-黎曼方程

$\bar{\partial}f(z) = 0$

对所有 $z \in \Omega$ 成立，等价地，如果复导数 $f'(z)$ 在每个 $z \in \Omega$ 处存在。

在 $\mathbb{C}$ 与 $\mathbb{R}^2$ 之间作显然的等同后，我们可以按定义 2.3.1 的意义讨论复值函数的可容许性。具体而言，$f : \Omega \to \mathbb{C}$ 是可容许的，如果存在数 $0 \le s_k < 1$ 以及互不相交、可能为空集的集合 $E_k$，使得 $f$ 在 $\Omega - \bigcup_{k=1}^\infty E_k$ 中逐点 Lipschitz，并且对每个 $k = 1, 2, \dots$，下列条件成立：

- (i) $E_k$ 是 $\mathcal{H}^{1+s_k}$-有限的，且对每个 $z \in E_k$ 有 $H_{s,k}f(z) < \infty$；
- (ii) $\mathcal{H}^{1+s_k}(E_k) > 0$ 蕴含对每个 $z \in E_k$ 有 $H_{s,k}f(z) = 0$。

符号 $Adm(\Omega; \mathbb{C})$ 的含义不言自明。

下面的定理推广了 A.S. Besicovitch [2] 的著名经典结果。

**定理 3.3.1.**

设 $f \in Adm(\Omega; \mathbb{C})$ 在几乎所有 $z \in \Omega$ 处具有复导数 $f'(z)$。则可以在不连续点处重新定义 $f$，使其变为全纯函数。

**证明。**

由于 $f'(z)$ 在几乎所有 $z \in \Omega$ 处存在，柯西-黎曼条件 $\bar{\partial}f(z) = 0$ 对几乎所有 $z \in \Omega$ 成立。若 $z = x + iy$ 且 $f = u + iv$，则

$\bar{\partial}f = \frac{\partial u}{\partial x} - \frac{\partial v}{\partial y} + i \left( \frac{\partial v}{\partial x} + \frac{\partial u}{\partial y} \right) = \div(u, -v) + i \div(v, u)$

其中向量场 $(u, -v)$ 和 $(v, u)$ 属于 $Adm(\Omega; \mathbb{R}^2)$。经过简单计算，分部积分定理给出

$\int_\Omega f \bar{\partial}\varphi = - \int_\Omega \varphi \bar{\partial}f = 0$ (*)


对每个测试函数 $\varphi \in \mathcal{D}(\Omega; \mathbb{C})$ 均成立。事实上，$(*)$ 由注记 2.3.10 得出，因为 $\varphi \in \mathrm{Adm}(\Omega; \mathbb{C})$ 且 $\mathrm{supp}\, \varphi \subset \Omega$。因此 $f$ 是 $\bar{\partial}u = 0$ 的弱解。由于全纯算子 $\bar{\partial}$ 是椭圆型的，定理 3.2.2 表明存在一个全纯函数 $g : \Omega \rightarrow \mathbb{C}$，它在几乎所有处等于 $f$。特别地，对于 $f$ 连续的每个点 $z \in \Omega$，都有 $g(z) = f(z)$。$\square$

## 3.4. 调和函数

设 $\Omega \subset \mathbb{R}^n$ 是一个开集。如果函数 $u \in C^3(\Omega)$ 满足 *拉普拉斯方程*

$$
\Delta u(x) = 0
$$

对所有 $x \in \Omega$ 成立，则称 $u$ 为*调和函数*。由于拉普拉斯算子 $\Delta$ 的系数均为实数，因此在检验拉普拉斯方程的实值弱解时，只需使用实值测试函数即可。

**定理 3.4.1.** 设 $C \subset \Omega$ 是一个 $\mathcal{H}^{n-1}$ 零测集，且在 $\Omega$ 中相对闭，并设 $u \in \mathrm{Lip}_{\mathrm{loc}}(\Omega)$ 在 $\Omega - C$ 的每一点可微。若 $Du$ 属于 $\mathrm{Adm}(\Omega - C; \mathbb{R}^n)$ 且 $\Delta u(x) = 0$ 对几乎所有 $x \in \Omega$ 成立，则 $u$ 是调和函数。

**证明.** 选取一个测试函数 $\varphi \in \mathcal{D}(\Omega)$，并注意 $u, \varphi \in \mathrm{Adm}(\Omega)$ 以及 $D\varphi \in \mathrm{Adm}(\Omega; \mathbb{R}^n)$。由于 $u$ 是局部利普希茨的，关于 $C$ 的假设表明由公式

$$
\varphi(x) = 
\begin{cases} 
Du(x) & \text{若 } x \in \Omega - C, \\
0 & \text{若 } x \in C 
\end{cases}
$$

定义的映射 $\varphi : \Omega \rightarrow \mathbb{R}^n$ 属于 $\mathrm{Adm}(\Omega; \mathbb{R}^n)$。注意到对几乎所有 $x \in \Omega$，

$$
Du(x) = \varphi(x) \quad \text{且} \quad \mathrm{div}\, \varphi(x) = \Delta u(x) = 0.
$$

由于 $\Delta \varphi = \mathrm{div}\, D\varphi$，通过两次分部积分，我们得到

$$
\int_\Omega u \Delta \varphi = -\int_\Omega \varphi \cdot D\varphi = \int_\Omega \varphi \Delta u = 0.
$$

因此 $u$ 是方程 $\Delta u = 0$ 的弱解。由于 $\Delta$ 是椭圆型的，定理 3.2.2 表明存在一个定义在 $\Omega$ 上的调和函数 $h$，它在几乎所有处等于 $u$。由于 $u$ 是连续的，故 $u \equiv h$。$\square$

## 3.5. 极小曲面方程

设 $\Omega \subset \mathbb{R}^n$ 是一个开集，且 $u \in \mathrm{Lip}_{\mathrm{loc}}(\Omega)$。集合

$$
G(u) = \{(x, y) \in \mathbb{R}^{n+1} : y = u(x)\}
$$

被称为 $u$ 的*图像*，而扩展实数 $S(u):=\mathcal{H}^n[G(u)]$ 被称为 $G(u)$ 的*表面积*。由文献 [29, 3.3.4 节, B] 可知

$$
S(u)=\int_\Omega \sqrt{1+|Du(x)|^2}\,dx.
$$

寻找泛函

$$
S:u\mapsto S(u):\mathrm{Lip}_{\mathrm{loc}}(\Omega)\to\overline{\mathbb{R}},
$$

的局部极小值时，我们假设存在 $u\in C^2(\Omega)$ 使得 $S(u)<\infty$ 且

$$
\left[\frac{d}{dt}S(u+t\varphi)\right]_{t=0}=0
$$

对每个 $\varphi\in\mathcal{D}(\Omega)$ 成立。对积分符号下求导并进行分部积分，我们得到对每个 $\varphi\in\mathcal{D}(\Omega)$，

$$
0=\left[\frac{d}{dt}S(u+t\varphi)\right]_{t=0}=\int_\Omega \frac{Du\cdot D\varphi}{\sqrt{1+|Du|^2}}=-\int_\Omega \varphi\,\mathrm{div}\frac{Du}{\sqrt{1+|Du|^2}}.
$$

因此，对所有 $x\in\Omega$，

$$
\mathrm{div}\frac{Du(x)}{\sqrt{1+|Du(x)|^2}}=0.\qquad (*)
$$

**定理 3.5.1.** 设 $\Omega\subset\mathbb{R}^n$ 是一个有界开集，其边界 $\partial\Omega$ 是一个 $C^2$ 流形，且设 $g\in C(\partial\Omega)$。存在唯一的 $u\in C(\overline{\Omega})$，使得 $u$ 在 $\Omega$ 内是 $C^2$ 的，$u|_{\partial\Omega}=g$，且 $(*)$ 对每个 $x\in\Omega$ 成立。若 $v\in C(\overline{\Omega})$ 在 $\Omega$ 内是 $C^2$ 的且 $v|_{\partial\Omega}=g$，则 $S(u)\le S(v)$。

定理 3.5.1 在文献 [36, 第 13 章] 中证明。结合前面的计算，这解释了为什么方程

$$
\mathrm{div}\frac{Du}{\sqrt{1+|Du|^2}}=0 \qquad (\mathrm{MSE})
$$

被称为*极小曲面方程*。

除非另有说明，我们将 (MSE) 的解是指在 $\Omega$ 中的解。(MSE) 的强解定义如 3.2 节所述；弱解的定义有所不同，因为 (MSE) 是一个非线性方程。

- (MSE) 的**强解**是函数 $u\in C^2(\Omega)$，使得等式 $(*)$ 对每个 $x\in\Omega$ 成立。
- (MSE) 的**弱解**是几乎处处可微的函数 $u:\Omega\to\mathbb{R}$，使得 $Du\in L^1_{\mathrm{loc}}(\Omega)$ 且
  $$
  \int_\Omega \frac{Du\cdot D\varphi}{\sqrt{1+|Du|^2}}=0
  $$
  对每个 $\varphi\in C_c^1(\Omega)$ 成立。

显然，(MSE) 的每个强解都是弱解。下面陈述的逆命题由 E. De Giorgi [20] 提出。

**定理 3.5.2** (De Giorgi). *若 $u \in \mathrm{Lip}_{\mathrm{loc}}(\Omega)$ 是 (MSE) 的弱解，则它也是强解。*

我们使用定理 3.5.2 代替定理 3.2.2，并采用 L. Simon 的以下结果；参见 [68] 或 [36, 定理 16.9]。

**定理 3.5.3** (Simon). *设 $C \subset \Omega$ 是一个 $\mathcal{H}^{n-1}$ 零测集，且在 $\Omega$ 中相对闭，设 $u : \Omega - C \rightarrow \mathbb{R}$ 在 $\Omega - C$ 的每一点可微。(MSE) 在 $\Omega - C$ 中的每个强解都可以延拓为 $\Omega$ 中的强解。*

**定理 3.5.4.** *设 $C \subset \Omega$ 是一个 $\mathcal{H}^{n-1}$ 零测集，且在 $\Omega$ 中相对闭，设 $u : \Omega - C \rightarrow \mathbb{R}$ 在 $\Omega - C$ 的每一点可微。若 $Du$ 属于 $\mathrm{Adm}(\Omega - C; \mathbb{R}^{n})$ 且 $u$ 对几乎所有 $x \in \Omega - C$ 满足 (*)，则 $u$ 可以延拓到 $\Omega$，使其成为 (MSE) 的强解。*

**证明.** 选取 $\varphi \in C_c^1(\Omega - C)$，并注意 $\varphi$ 以及

$$
x \mapsto \frac{Du(x)}{\sqrt{1 + |Du(x)|^2}} : \Omega - C \rightarrow \mathbb{R}
$$

都属于 $\mathrm{Adm}(\Omega - C)$。分部积分可得

$$
\int_{\Omega-C} \frac{Du \cdot D\varphi}{\sqrt{1 + |Du|^2}} = -\int_{\Omega-C} \varphi \frac{Du}{\sqrt{1 + |Du|^2}} = 0,
$$

因此 $u$ 是 (MSE) 在 $\Omega - C$ 中的弱解。由于我们的假设表明 $Du$ 在 $\Omega - C$ 中是可容许的，故由注记 2.3.3 知 $Du$ 是局部有界的。因此 $u$ 是局部利普希茨的，De Giorgi 定理表明它是 (MSE) 在 $\Omega - C$ 中的强解。应用 Simon 定理即完成证明。$\square$

$\mathbb{R}^n$ 中 (MSE) 的非平凡强解被称为 *Bernstein 函数*。下面的定理表明，在更高维数中，(MSE) 的解可能并不符合我们关于最小化表面积的直觉 [36, 第 17 章]。

**定理 3.5.5.** *在维数 $n \leq 7$ 时，每个 Bernstein 函数都是线性的，即其图像是 $\mathbb{R}^{n+1}$ 中的一个超平面。若 $n > 7$，则存在非线性的 Bernstein 函数。*

## 3.6. 单射极限

我们描述一种通用的方法，通过限制原拓扑到某个合适的子空间族，在局部凸空间 $X$ 中获得一个新的局部凸拓扑。这种构造称为*单射极限*，有许多应用。在下面的例 3.6.5 中，我们利用它来定义注记 3.1.1 中提到的测试函数空间 $\mathcal{D}(\Omega)$ 上的拓扑 $\mathfrak{S}$。另一个应用见下文 5.3 节。

若集合族 $\mathcal{A}$ 对于包含关系向上有向（或简称为有向），是指对于 $\mathcal{A}$ 中的任意一对 $A, B$，都存在 $C \in \mathcal{A}$ 同时包含 $A$ 和 $B$。对于任意集合族 $\mathcal{A}$ 和任意集合 $E$，我们定义族

$$
\mathcal{A} \sqcup E := \{A \cap E : A \in \mathcal{A}\}.
$$

在此记号下，若 $(X, \mathcal{T})$ 是一个拓扑空间且 $Y \subset X$，则 $\mathcal{T} \sqcup Y$ 是 $Y$ 从 $(X, \mathcal{T})$ 继承而来的通常的子空间拓扑。

**定理 3.6.1.** 设 $(X, \mathcal{T})$ 是一个局部凸空间，设 $\mathcal{A} = \{X_\alpha : \alpha \in A\}$ 是 $X$ 的一个有向子空间族，使得 $X = \cup_{\alpha \in A} X_\alpha$。存在唯一的局部凸拓扑 $\mathcal{T}_\mathcal{A}$ 在 $X$ 上，满足以下条件：

- (i) 对每个 $\alpha \in A$，$\mathcal{T}_\mathcal{A} \sqcup X_\alpha = \mathcal{T} \sqcup X_\alpha$。
- (ii) 给定一个局部凸空间 $Y$，线性映射 $\phi : (X, \mathcal{T}_\mathcal{A}) \rightarrow Y$ 在限制映射 $\phi |_{(X_\alpha, \mathcal{T} \sqcup X_\alpha)} \rightarrow Y$ 均连续时总是连续的。

拓扑 $\mathcal{T}_\mathcal{A}$ 具有以下性质：

- (1) $\mathcal{T} \subset \mathcal{T}_\mathcal{A}$ 且对每个 $\alpha \in A$，$\mathcal{T}_\mathcal{A} \sqcup X_\alpha = \mathcal{T} \sqcup X_\alpha$。
- (2) $\mathcal{T}_\mathcal{A}$ 是所有使得每个包含映射 $i_\alpha : x \mapsto x : (X_\alpha, \mathcal{T} \sqcup X_\alpha) \rightarrow (X, \mathcal{S})$ 连续的局部凸拓扑 $\mathcal{S}$ 中最大的拓扑。
- (3) $\mathcal{T}_\mathcal{A}$ 具有由所有吸收的、对称的凸集 $U \subset X$ 组成的零邻域基 $\mathcal{B} \subset \mathcal{T}_\mathcal{A}$，其中 $U \cap X_\alpha \in \mathcal{T} \sqcup X_\alpha$ 对每个 $\alpha \in A$ 成立。

**证明.** 若 $\mathcal{S}$ 是 $X$ 中满足条件 (i) 和 (ii) 的局部凸拓扑，则直接验证可知恒等映射

$$
\mathrm{id} : x \mapsto x : (X, \mathcal{T}_\mathcal{A}) \rightarrow (X, \mathcal{S})
$$

是一个同胚。因此 $\mathcal{S} = \mathcal{T}_\mathcal{A}$，这就确立了 $\mathcal{T}_\mathcal{A}$ 的唯一性。

(1) 由条件 (ii)，映射 $\mathrm{id} : (X, \mathcal{T}_\mathcal{A}) \rightarrow (X, \mathcal{T})$ 是连续的，因此 $\mathcal{T} \subset \mathcal{T}_\mathcal{A}$。现在固定 $\alpha \in A$，并注意如下图表

![](img/36b4c32b0578ddea9d7da17b31ad6c87_54_0.png)

是可交换的。由于映射 $i_\alpha$ 和 $\mathrm{id}$ 是连续的，包含映射 $j_\alpha$ 也是连续的。给定 $U \in \mathcal{T} \sqcup X_\alpha$，存在 $V \in \mathcal{T}$ 使得 $V \cap X_\alpha = U$。因此 $U = j_\alpha^{-1}(V)$ 属于 $\mathcal{T}_\mathcal{A} \sqcup X_\alpha$。现在条件 (i) 意味着 $\mathcal{T} \sqcup X_\alpha = \mathcal{T}_\mathcal{A} \sqcup X_\alpha$。

(2) 由 (1) 可知，所有包含映射 $i_\alpha : (X_\alpha, \mathcal{T} \sqcup X_\alpha) \rightarrow (X, \mathcal{T}_\mathcal{A})$ 都是连续的。设 $\mathcal{S}$ 是 $X$ 中的一个局部凸拓扑，使得所有包含映射 $i_\alpha : (X_\alpha, \mathcal{T} \sqcup X_\alpha) \rightarrow (X, \mathcal{S})$ 都是连续的。则由条件 (ii)，恒等映射 $\mathrm{id} : (X, \mathcal{T}_\mathcal{A}) \rightarrow (X, \mathcal{S})$ 是连续的，从而得出结论 $\mathcal{S} \subset \mathcal{T}_\mathcal{A}$。

(3) 设 $\mathcal{B}$ 是所有满足以下条件的吸收的、对称的凸集 $U \subset X$ 组成的族：对每个 $\alpha \in A$，$i_\alpha^{-1}(U)$ 是拓扑 $\mathcal{T} \sqcup X_\alpha$ 中零点的开邻域，或者等价地，$U \cap X_\alpha \in \mathcal{T} \sqcup X_\alpha$。若 $U \in \mathcal{B}$ 且 $t \in \mathbb{R} \setminus \{0\}$，则 $tU \cap X_\alpha = t(U \cap X_\alpha)$ 属于 $\mathcal{T} \sqcup X_\alpha$ 对每个 $\alpha \in A$ 成立。因此 $tU \in \mathcal{B}$，且由于 $U$ 是凸的，$\frac{1}{2} U + \frac{1}{2} U \subset U$。由于族 $\mathcal{B}$ 对有限交运算是封闭的，只要证明 $\mathcal{U}$ 是豪斯多夫的，它就可以作为 $X$ 中一个局部凸拓扑 $\mathcal{U}$ 的零点邻域基。为此，回忆根据 1.2 节所做的一般假设，拓扑 $\mathcal{T}$ 是豪斯多夫的。由于每个对称凸的 $\mathcal{T}$ 零点邻域


零属于 B，拓扑 U 也是豪斯多夫的。由 B 的定义可知，U 是 X 中使得所有包含映射

$i_\alpha : (X_\alpha, T \restriction X_\alpha) \to (X, S)$

都连续的那些局部凸拓扑 S 中最大的一个。因此由性质 (2) 得 $U = T_A$。$\square$

定理 3.6.1 中定义的拓扑 $T_A$ 称为拓扑 $T \restriction X_\alpha$ 的内部内射极限；参见 [27, 第 6.3 节]。通常的记法为

$T_A = \varinjlim_{\alpha \in A}(T \restriction X_\alpha) \quad \text{and} \quad (X, T_A) = \varinjlim_{\alpha \in A}(X_\alpha, T \restriction X_\alpha).$

如果每个 $A \in \mathcal{A}$ 都包含于某个 $B \in \mathcal{B}$，且每个 $B \in \mathcal{B}$ 都包含于某个 $A \in \mathcal{A}$，则称集合族 $\mathcal{A}$ 和 $\mathcal{B}$ 是交错的。

**命题 3.6.2.** *设 $(X, T)$ 是局部凸空间，并设 $\mathcal{A} = \{X_\alpha : \alpha \in A\}$ 和 $\mathcal{B} = \{X_\beta : \beta \in B\}$ 是 $X$ 的交错子空间族。若 $\mathcal{A}$ 是有向的且 $X = \bigcup_{\alpha \in A} X_\alpha$，则 $\mathcal{B}$ 是有向的，$X = \bigcup_{\beta \in B} X_\beta$，且

$\varinjlim_{\alpha \in A}(T \restriction X_\alpha) = \varinjlim_{\beta \in B}(T \restriction X_\beta).*

**证明。** 设 $T_A = \varinjlim_{\alpha \in A}(T \restriction X_\alpha)$ 且 $T_B = \varinjlim_{\beta \in B}(T \restriction X_\beta)$。选取 $\alpha \in A$，并找到 $\beta \in B$ 使得 $X_\alpha \subset X_\beta$。图

```
(X_α, T↾X_α) --i_α--> (X, T_B)
      |                       |
      |                       |
      v                       v
(X_β, T↾X_β) --id--> (X_β, T_B↾X_β)
```

可交换，且竖直映射显然连续。由定理 2.6.1 的条件 (i)，映射 id 也连续。因此映射 $i_\alpha$ 连续，并且由定理 2.6.1 的条件 (ii) 可推出 id : $(X, T_A) \to (X, T_B)$ 连续。由对称性即得该命题。$\square$

拓扑线性空间 $X$ 中的序列 $\{x_k\}$ 称为柯西序列，如果对于零的每个邻域 $U$，除了有限多个 $k$ 外都有 $x_k \in U$。如果 $X$ 中每个柯西序列都收敛，则称空间 $X$ 是序列完备的。序列完备空间的闭子空间也是序列完备的。

**定理 3.6.3.** *设 $(X, T)$ 是局部凸空间，并设 $J = \{X_j : j \in \mathbb{N}\}$ 是 $X$ 的递增闭子空间序列，使得 $X = \bigcup_{j \in \mathbb{N}} X_j$。则

$(X, S) = \varinjlim_{j \to \infty}(X_j, T \restriction X_j)$

具有如下性质：*

- (1) $X$ 中的序列 $\{x_n\}$ 在 $(X, S)$ 中收敛，当且仅当 $\{x_n\}$ 是某个 $X_j$ 中的序列且在 $(X_j, T)$ 中收敛。
- (2) $E \subset X$ 是 $S$ 有界的，当且仅当 $E$ 是某个 $X_j$ 的 $T$ 有界子集。
- (3) 如果每个 $(X_j, T \restriction X_j)$ 是序列空间，则只要对每个在 $(X, S)$ 中收敛到零的序列 $\{x_n\}$ 都有 $\lim \varphi(x_n) = 0$，从 $(X, S)$ 到局部凸空间 $Y$ 的线性映射 $\varphi$ 就连续。
- (4) 如果每个 $(X_j, T \restriction X_j)$ 是序列完备的，那么 $(X, S)$ 也是序列完备的。

证明。(1) 如果 $\{x_k\}$ 是在 $(X, \mathcal{S})$ 中收敛到零的序列，则由定理 3.6.1 的 (1)，$\{x_k\}$ 在 $(X, \mathcal{T})$ 中收敛到零。为导出矛盾，假设 $\{x_k\}$ 不包含于任何 $X_j$，并递归构造 $\{x_k\}$ 的子序列 $\{y_j\}$，使得对 $j=1,2,\ldots$ 有 $y_j \notin X_j$。由于 $X_j$ 是闭的，存在零的凸对称邻域 $U_j$，使得 $y_j$ 不属于 $W_j = X_j + U_j$；参见 [64, 定理 1.10]。交集 $W = \bigcap_{j=1}^\infty W_j$ 是凸且对称的。由于当 $j \ge k$ 时 $X_k \subset X_j \subset W_j$，

$X_k \cap W = X_k \cap \bigcap\{W_j : j=1,\ldots,k\} \tag{*}$

对 $k=1,2,\ldots$ 成立。有限交 $\bigcap_{j=1}^k W_j$ 属于 $\mathcal{T}$，因此 $X_k \cap W$ 属于 $\mathcal{T} \cap X_k$。给定 $x \in X$，找到 $k \in \mathbb{N}$ 和 $t \in \mathbb{R}$，使得 $x \in X_k$ 且 $tx \in \bigcap_{j=1}^k W_j$。由于 $tx \in X_k$，等式 (*) 推出 $tx \in W$。因此 $W$ 是吸收集，从而由定理 3.6.1 的 (3)，$W$ 是零的 $\mathcal{S}$ 邻域。由于没有 $y_j$ 属于 $W$，这是矛盾的。逆命题由定理 3.6.1 的 (1) 得出。

(2) 如果 $E \subset X$ 是 $\mathcal{S}$ 有界的，则由定理 3.6.1 的 (1)，它是 $\mathcal{T}$ 有界的。假设 $E$ 不包含于任何 $X_j$，并递归构造 $E$ 中的序列 $\{x_j\}$，使得对 $j=1,2,\ldots$ 有 $x_j \notin X_j$。由于 $\{1/j\,x_j\}$ 在 $(X, \mathcal{S})$ 中收敛到零，定理的 (1) 部分表明所有 $x_j$ 都属于某个 $X_k$，矛盾。

(3) 假设对每个在 $(X, \mathcal{S})$ 中收敛到零的 $\{x_k\}$ 都有 $\lim \varphi(x_k)=0$。如果 $\{x_k\}$ 是 $X_j$ 中在 $(X_j, \mathcal{T} \cap X_j)$ 中收敛到零的序列，则由定理的 (1) 部分，$\lim \varphi(x_k)=0$。由我们的假设，$\varphi|_{X_j} : (X_j, \mathcal{T} \cap X_j) \to Y$ 连续，并且定理 3.6.1 的 (ii) 推出 $\varphi : (X, \mathcal{S}) \to Y$ 连续。

(4) 如果 $\{x_k\}$ 是 $(X, \mathcal{S})$ 中的柯西序列，则集合 $\{x_k : k \in \mathbb{N}\}$ 是 $\mathcal{S}$ 有界的。定理的 (2) 部分和定理 3.6.1 的 (1) 推出 $\{x_k\}$ 是某个 $(X_j, \mathcal{T} \cap X_j)$ 中的柯西序列。由我们的假设，$\{x_k\}$ 在 $(X_j, \mathcal{T} \cap X_j)$ 中收敛，从而由定理的 (1) 部分，在 $(X, \mathcal{S})$ 中也收敛。$\square$

**例 3.6.4.** 设 $\Omega \subset \mathbb{R}^n$ 是开集，并设 $\mathcal{O}$ 是所有开集 $U \subset \Omega$ 的族。记 $\mathcal{T}$ 为 $X=C_c(\Omega;\mathbb{R}^m)$ 中由 $L^\infty$ 范数定义的拓扑，并令

$X_U := \{v \in X : \operatorname{spt}v \subset U\}$

对每个 $U \in \mathcal{O}$ 成立。存在紧集 $K_j \subset \Omega$，使得对每个 $j \in \mathbb{N}$ 有 $K_j \subset K_{j+1}$，且 $\bigcup_{j \in \mathbb{N}}K_j=\Omega$。定义 $(X, \mathcal{T})$ 的闭子空间

$X_j := \{v \in X : \operatorname{spt}v \subset K_j\}$

并注意族 $\{X_U : U \in \mathcal{O}\}$ 和 $\{X_j : j \in \mathbb{N}\}$ 是交错的。因此由命题 3.6.2，

$\mathcal{S} = \varinjlim_{j \to \infty}(\mathcal{T} \cap X_j) = \varinjlim_{U \in \mathcal{O}}(\mathcal{T} \cap X_U)$

特别地，$\mathcal{S}$ 不依赖于 $\{K_j\}$ 的选取。

尽管可度量空间 $(X, \mathcal{T})$ 不是完备的，但根据定理 3.6.3 的 (4)，空间 $(X, \mathcal{S})$ 是序列完备的。另一方面，空间 $(X, \mathcal{S})$ 不是可度量的。为看出这一点，选取互不相交的球 $B(x_k,r_k) \subset \Omega$，$k=0,1,\ldots$，使得 $\bigcup_{k=0}^\infty\{x_k,\ldots\}$ 的闭包与 $\Omega$ 相交。如果 $\varphi_k \in X$ 满足 $\varphi_k(x_k)=1$ 且 $\operatorname{spt}\varphi_k \subset B(x_k,r_k)$，则在 $(X, \mathcal{S})$ 中下列结论成立：

$\lim_{k \to \infty}\frac{1}{k}\varphi_0=0 \quad \text{and} \quad \lim_{j \to \infty}\left(\frac{1}{j}\varphi_k+\frac{1}{k}\varphi_0\right)=\frac{1}{k}\varphi_0, \quad k=1,2,\ldots$

然而，不存在在 $(X, \mathcal{S})$ 中收敛到零的对角线序列 $\{\frac{1}{k}\varphi_k+\frac{1}{k}\varphi_0\}$。这表明 $\mathcal{S}$ 在零点没有可数邻域基。

根据定理 3.6.1 的 (ii)，对偶空间 $(X, S)^*$ 由所有线性泛函 $F : X \to \mathbb{R}$ 组成，使得对每个开集 $U \in \Omega$，$F | X_U$ 是 $T$ 连续的。等价地，线性泛函 $F : X \to \mathbb{R}$ 属于 $(X, S)^*$，当且仅当对每个开集 $U \in \Omega$，

$\|F\|_U = \sup\{ F(v) : v \in X_U \text{ and } \|v\|_{L^\infty(\Omega,\mathbb{R}^m)} \le 1 \} < \infty$

记 $S$ 为 $\mathbb{R}_+$ 中所有收敛到零的序列 $s = (s_j)$ 的全体。令 $K_0 = \emptyset$，并对 $s \in S$ 和 $v \in X$ 定义

$p_s(v) := \sup_{j \in \mathbb{N}} \sup\{ s_j^{-1} |v(x)| : x \in \Omega - K_{j-1} \}$。

不难验证每个 $p_s$ 都是 $X$ 中的半范数。

断言。$X$ 中的拓扑 $S$ 由半范数族 $\{p_s : s \in S\}$ 定义。

证明。记 $U$ 为 $X$ 中由半范数 $p_s$ 定义的拓扑。给定 $s \in S$，集合 $V = \{v \in X : p_s(v) < 1\}$ 是吸收的、对称的且凸的。如果 $j \in \mathbb{N}$ 且 $t = \min\{s_1, \ldots, s_j\}$，则

$V \cap X_j = X_j \cap \{v \in X : \|v\|_{L^\infty(\Omega,\mathbb{R}^m)} < t\}$。

因此 $V \in S$。反之，选取零的 $S$ 邻域 $W$，并找到 $0 < s_1 < 1$，使得每个满足 $\operatorname{spt}v \subset K_1$ 且 $\|v\|_{L^\infty(\Omega,\mathbb{R}^m)} < s_1$ 的 $v \in X$ 都属于 $W$。接着找到 $0 < s_2 < s_1/2$，使得每个满足 $\operatorname{spt}v \subset K_2$ 且 $\|v\|_{L^\infty(\Omega,\mathbb{R}^m)} < s_2$ 的 $v \in X$ 都属于 $W$。递归进行，构造 $\mathbb{R}_+$ 中的递减序列 $s = \{s_j\}$，使得 $\lim s_j = 0$，且每个满足 $\operatorname{spt}v \subset K_j$ 和 $\|v\|_{L^\infty(\Omega,\mathbb{R}^m)} < s_j$ 的 $v \in X$ 都属于 $W$。于是 $\{v \in X : p_s(v) < 1\} \subset W$，从而我们得出 $S = U$。

如果 $Y$ 是 $X$ 的子空间，则对每个 $U \in \Omega$，令 $Y_U = X_U \cap Y$。由该断言可知，显然 $Y$ 中的拓扑 $S_Y = \varinjlim_{U \in \Omega}(T |_{Y_U})$ 由半范数族 $\{p_s | Y : s \in S\}$ 定义。因此 $S_Y = S |_Y$。

例 3.6.5。设 $\Omega \subset \mathbb{R}^n$ 如例 3.6.4 中所述。对 $k \in \mathbb{N}$，令

$p_k(\varphi) := \max_{|\alpha| \le k} \|D^\alpha \varphi\|_{L^\infty(\Omega)}$

其中 $\alpha$ 是多重指标。每个 $p_k$ 都是 $D(\Omega)$ 中的范数，我们记 $T$ 为 $D(\Omega)$ 中由族 $\{p_k : k \in \mathbb{N}\}$ 定义的拓扑；参见第 1.2 节。令

$S = \varinjlim_{U \in \Omega} T_L(U),$

由定理 3.6.1 可知，线性泛函 $L : D(\Omega) \to \mathbb{R}$ 是分布，当且仅当它是 $S$ 连续的。与例 3.6.4 类似地论证，我们可以证明空间 $(D(\Omega), S)$ 是序列完备的但不是可度量的。定义 $D(\Omega)$ 中拓扑 $S$ 的半范数在精神上类似于例 3.6.4 中描述的那些，但在技术上更复杂 [27, 第 6.3 节]。



# 第 2 部分
# 有限周长集合

# 第 4 章
# 周长

我们的目标是把散度定理从二进图形推广到更一般的集合，即所谓的有限周长集合。这些集合有两个等价定义：几何定义直观但难以处理，解析定义有效但不直观。两种定义都必不可少，因为它们相互补充。本章介绍周长的几何定义，并推导周长为有限的集合的初等性质。其中一些性质将引出下一章介绍的解析变差概念。

## 4.1. 测度论概念

我们希望定义向量场 $v$ 从集合 $E \subset \mathbb{R}^n$ 流出的通量，使其类似于 $v$ 从图形流出的通量，并且当 $v$ 和 $E$ 足够正则时满足散度定理。为此，我们需要可测集 $E$ 的一个“边界” $B$ 和一个“单位外法向量” $\nu$，使得在适当假设下等式

$$
\int_E \operatorname{div} v \, d \mathcal{L}^n = \int_B v \cdot \nu \, d \mathcal{H}^{n-1}
$$

成立。由于该等式的左边只依赖于 $E$ 的等价类，右边也必须如此。因此，暂时忽略“外法向量”的问题，我们将寻找 $E$ 的“边界” $B$ 的定义，它只依赖于 $E$ 的等价类。仅靠拓扑手段无法完成这样的任务——特别地，我们不能令 $B = \partial E$。

幸运的是，拓扑边界有一个合适的测度论类比。对任意 $E \subset \mathbb{R}^n$，集合

$$
\begin{aligned}
& \operatorname{ext}_* E := \left\{ x \in \mathbb{R}^n : \lim_{r \to 0} \frac{|E \cap B(x, r)|}{|B(x, r)|} = 0 \right\}, \\
& \operatorname{int}_* E := \operatorname{ext}_*(\mathbb{R}^n - E), \quad \operatorname{cl}_* E := \mathbb{R}^n - \operatorname{ext}_* E \\
& \partial_* E := \operatorname{cl}_* E - \operatorname{int}_* E,
\end{aligned}
$$

只依赖于 $E$ 的等价类。我们分别称它们为 $E$ 的*本质外部、本质内部、本质闭包*和*本质边界*。直接验证表明

$$
\operatorname{int}_* E \subset \operatorname{cl}_* E, \quad \partial_* E = \operatorname{cl}_* E \cap \operatorname{cl}_*(\mathbb{R}^n - E) = \partial_*(\mathbb{R}^n - E),
$$

并且由 $\operatorname{ext}_*(A \cup B) = \operatorname{ext}_* A \cap \operatorname{ext}_* B$，我们得到

$$
\operatorname{int}_*(A \cap B) = \operatorname{int}_* A \cap \operatorname{int}_* B \quad \text{and} \quad \operatorname{cl}_*(A \cup B) = \operatorname{cl}_* A \cup \operatorname{cl}_* B.
$$

与相应拓扑概念的关系由下式给出：

$$
\operatorname{int} E \subset \operatorname{int}_* E, \quad \operatorname{cl}_* E \subset \operatorname{cl} E, \quad \text{and} \quad \partial_* E \subset \partial E.
$$

此外，$\partial_* E = \partial E$ 当且仅当 $\operatorname{cl}_* E = \operatorname{cl} E$ 且 $\operatorname{int}_* E = \operatorname{int} E$。由于逆命题是显然的，假设 $\partial_* E = \partial E$，并注意到

$$
\operatorname{cl} E = \operatorname{int} E \cup \partial E \subset \operatorname{int}_* E \cup \partial_* E = \operatorname{cl}_* E \subset \operatorname{cl} E
$$

蕴含 $\operatorname{cl}_* E = \operatorname{cl} E$，因此 $\operatorname{int}_* E = \operatorname{int} E$。当 $E$ 是可测集时，显然的包含

$$
\operatorname{int}_* E \subset \left\{x \in \mathbb{R}^n: \lim_{r \to 0} \frac{|E \cap B(x, r)|}{|B(x, r)|} = 1\right\}
$$

成为等式。

对 $x \in \mathbb{R}^n$，令 $x' := \pi_n(x)$ 且 $x_n := x \cdot e_n$。给定 $x \in \mathbb{R}^n$ 和正数 $r$ 与 $h$，我们定义一个*开柱体*

$$
C(x; r, h) := \pi_n(U(x, r)) \times (x_n - h, x_n + h).
$$

**定义 4.1.1.** 开集 $\Omega \subset \mathbb{R}^n$ 称为 *Lipschitz 区域*，如果对每个点 $x \in \partial \Omega$，都存在一个柱体 $C(x; r, h)$、一个函数 $g \in Lip(\mathbb{R}^{n-1})$ 以及 $\mathbb{R}^n$ 中绕 $x$ 的旋转 $\phi$，使得

$$
\phi(\Omega) \cap C(x; r, h) = \{y \in C(x; r, h): g(y') < y_n\}.
$$

若 $\Omega \subset \mathbb{R}^n$ 是 Lipschitz 区域，则 $\mathbb{R}^n - \operatorname{cl} \Omega$ 也是 Lipschitz 区域。图形的内部是 Lipschitz 区域，并且由 [66, 定理 1.5.1] 或 [29, 第 6.3 节，定理 1] 可知，$\mathbb{R}^n$ 的开凸子集也是 Lipschitz 区域。

**命题 4.1.2.** 若 $\Omega$ 是 *Lipschitz 区域*，则 $\partial \Omega = \partial_* \Omega$。

**证明。** 选择 $x \in \partial \Omega$，并对每个 $y \in \mathbb{R}^n$ 令 $y_n := y \cdot e_n$、$y' := \pi_n(y)$。由于 $\partial \Omega$ 和 $\partial_* \Omega$ 在平移和旋转下都不变，我们可以假设 $x = 0$，并且存在柱体 $C = C(0; r, h)$ 和 Lipschitz 函数 $g: \mathbb{R}^{n-1} \to \mathbb{R}$，使得

$$
\Omega \cap C = \{y \in C: g(y') < y_n\}.
$$

注意到 $g(0)=0$，并定义锥体 $C_{\pm}:=\{y\in\mathbb{R}^{n}:(\operatorname{Lip} g)|y|\leq\pm y_{n}\}$。显然 $C_{+}\cap C\subset\Omega\cap C$ 且 $C_{-}\cap C\cap\Omega=\emptyset$。由于对每个 $s>0$，

$$
\frac{|C_{\pm}\cap B(0,s)|}{|B(0,s)|}=c
$$

其中 $0<c\leq1/2$，可见 $x\in\partial\Omega$。

## 4.2. 本质边界

我们建立关于 $\mathbb{R}^n$ 的任意子集的本质边界的一些基本事实。

**观察 4.2.1.** 若 $A,B\Subset\mathbb{R}^{n}$，则

$$
\partial_{*}(A\cup B)\cup\partial_{*}(A\cap B)\subset\partial_{*}(A-B)\subset\partial_{*}A\cup\partial_{*}B.
$$

**证明。** 通过直接计算，

$$
\begin{gathered}
\begin{aligned}
\partial_{*}(A\cup B)&=\operatorname{cl}_{*}(A\cup B)-\operatorname{int}_{*}(A\cup B)\subset\operatorname{cl}_{*}A\cup\operatorname{cl}_{*}B-\operatorname{int}_{*}A\cup\operatorname{int}_{*}B\\
&\subset(\operatorname{cl}_{*}A-\operatorname{int}_{*}A)\cup(\operatorname{cl}_{*}B-\operatorname{int}_{*}B)=\partial_{*}A\cup\partial_{*}B,
\end{aligned} \\
\begin{aligned}
\partial_{*}(A\cap B)&=\operatorname{cl}_{*}(A\cap B)-\operatorname{int}_{*}(A\cap B)\subset\operatorname{cl}_{*}A\cap\operatorname{cl}_{*}B-\operatorname{int}_{*}A\cap\operatorname{int}_{*}B\\
&\subset(\operatorname{cl}_{*}A-\operatorname{int}_{*}A)\cup(\operatorname{cl}_{*}B-\operatorname{int}_{*}B)=\partial_{*}A\cup\partial_{*}B.
\end{aligned}
\end{gathered}
$$

由于 $\partial_{*}(A-B)=\partial_{*}[A\cap(\mathbb{R}^{n}-B)]$ 且 $\partial_{*}(\mathbb{R}^{n}-B)=\partial_{*}B$，该观察成立。

**命题 4.2.2.** 若 $\Omega\subset\mathbb{R}^{n}$ 是开集，则对每个 $E\Subset\mathbb{R}^{n}$，

$$
\begin{gathered}
\begin{aligned}
\operatorname{int}_{*}E\cap\Omega&=\operatorname{int}_{*}(E\cap\Omega)\cap\Omega,&\operatorname{cl}_{*}E\cap\Omega&=\operatorname{cl}_{*}(E\cap\Omega)\cap\Omega,\\
\partial_{*}E\cap\Omega&=\partial_{*}(E\cap\Omega)\cap\Omega.
\end{aligned}
\end{gathered}
$$

**证明。** 由于直接验证表明

$$
\begin{gathered}
\operatorname{int}_{*}E\cap\Omega\subset\operatorname{int}_{*}E\cap\operatorname{int}_{*}\Omega=\operatorname{int}_{*}(E\cap\Omega)\subset\operatorname{int}_{*}E,\\
\operatorname{cl}_{*}E\cap\Omega\subset\operatorname{cl}_{*}(E\cap\Omega)\subset\operatorname{cl}_{*}E,
\end{gathered}
$$

通过与 $\Omega$ 相交，我们得到前两个等式。本质边界的等式随之成立。

有界集 $C\Subset\mathbb{R}^{n}$ 的*形状*是数

$$
s(C):=\begin{cases}
\frac{|C|}{\alpha(n)|C|^{n}}&\text{if }d(C)>0,\\
0&\text{otherwise.}
\end{cases}
$$

由等直径不等式 (1.4.2) 可得 $s(C)\leq\alpha(n)/2^{n}$。当 $C$ 是球时，该界被达到。

**引理 4.2.3.** 设 $\{C_k\}$ 是 $\mathbb{R}^n$ 的子集序列，且 $x \in \mathbb{R}^n$。若 $\lim d(C_k \cup \{x\}) = 0$ 且 $\inf s(C_k \cup \{x\}) > 0$，则对每个 $E \subset \mathbb{R}^n$，

$$
\lim \frac{|E \cap C_k|}{|C_k|} = \begin{cases}
0 & \text{if } x \in \operatorname{ext}_* E,\\
1 & \text{if } x \in \operatorname{int}_* E.
\end{cases}
$$

**证明。** 令 $d_k = d(C_k \cup \{x\})$ 且 $B_k = B(x, d_k)$。注意到 $C_k \subset B_k$ 且 $\inf(|C_k|/|B_k|) \ge \inf s(C_k \cup \{x\})/\alpha(n) > 0$。若 $x \in \operatorname{ext}_* E$，则

$$
\begin{aligned}
0 &= \lim \frac{|E \cap B_k|}{|B_k|} \ge \limsup \left( \frac{|E \cap C_k|}{|C_k|} \inf \frac{|C_k|}{|B_k|} \right) \\
&\ge \limsup \frac{|E \cap C_k|}{|C_k|} \inf \frac{|C_k|}{|B_k|} \ge 0
\end{aligned}
$$

因此 $\lim(|E \cap C_k|/|C_k|) = 0$。若 $x$ 属于 $\operatorname{int}_* E = \operatorname{ext}_* (\mathbb{R}^n - E)$，则由证明的第一部分，

$$
\begin{aligned}
0 &= \lim \frac{|(\mathbb{R}^n - E) \cap C_k|}{|C_k|} \ge \limsup \frac{|C_k| - |E \cap C_k|}{|C_k|} \\
&= 1 - \liminf \frac{|E \cap C_k|}{|C_k|} \ge 0. \qquad \square
\end{aligned}
$$

**命题 4.2.4.** 若 $A, B \subset \mathbb{R}^n$，则 $\operatorname{cl}_* A \cap \operatorname{int}_* B \subset \operatorname{cl}_*(A \cap B)$。

**证明。** 选择 $x \in \operatorname{cl}_* A \cap \operatorname{int}_* B$。存在 $\mathbb{R}_+$ 中的序列 $\{r_k\}$，使得 $\lim r_k = 0$ 且

$$
\lim \frac{|A \cap B(x, r_k)|}{|B(x, r_k)|} = a > 0.
$$

令 $B_k := B(x, r_k)$，并注意对所有足够大的 $k$，

$$
s[(A \cap B_k) \cup \{x\}] \ge \frac{|A \cap B_k|}{(2r_k)^n} = \frac{\alpha(n)}{2^n} \cdot \frac{|A \cap B_k|}{|B_k|} > \frac{\alpha(n)}{2^n} \cdot \frac{a}{2}
$$

成立。应用引理 4.2.3，我们得到

$$
\lim \frac{|(A \cap B) \cap B_k|}{|B_k|} = \lim \frac{|B \cap (A \cap B_k)|}{|A \cap B_k|} \cdot \lim \frac{|A \cap B_k|}{|B_k|} = a.
$$

因此 $x \in \operatorname{cl}_*(A \cap B)$。

**推论 4.2.5.** 若 $A$ 和 $B$ 是可测集，则

$$
\partial_*(A \cap B) \supset (\partial_* A \cap \operatorname{int}_* B) \cup (\operatorname{int}_* A \cap \partial_* B)
$$

且

$$
\partial_*(A \cap B) \subset (\partial_* A \cap \operatorname{int}_* B) \cup (\operatorname{int}_* A \cap \partial_* B) \cup (\partial_* A \cap \partial_* B).
$$




## 4.3. Vitali 覆盖定理

我们将证明一个重要的组合结果，该结果有许多应用。特别地，它将使我们能够证明本质边界的某些深层性质。在本书的其余部分，我们将遵循以下约定。

**约定 4.3.1.** 当没有添加任何属性时，*球* 始终指闭球 $B(x,r)$，其中 $x \in \mathbb{R}^n$ 且 $r \in \mathbb{R}_+$。给定一个球 $B = B(x,r)$，我们令 $B^\bullet := B(x,5r)$。

**定理 4.3.2** (Vitali)。设 $\mathcal{B}$ 是一个球族。如果对于每个 $B \in \mathcal{B}$，都有 $d(B) \le d < \infty$，则存在一个互不相交的子族 $\mathcal{C} \subset \mathcal{B}$，使得

\[ \bigcup \mathcal{B} \subset \bigcup \{ C^\bullet : C \in \mathcal{C} \}. \]

**证明。** 族 $\mathcal{B}$ 是以下互不相交子族的并集：

\[ \mathcal{B}_i := \{ B \in \mathcal{B} : 2^{-i}d < d(B) \le 2^{-i+1}d \}, \quad i=1,2,\ldots. \]

由 Zorn 引理 [43, Chapter 0, Theorem 25]，族 $\mathcal{B}_1$ 包含一个极大的互不相交子族 $\mathcal{C}_1$。我们使用递推法构造族 $\mathcal{C}_i$，$i = 2,3,\ldots$，使得 $\mathcal{C}_i$ 是以下集合的极大互不相交子族：

\[ \left\{ B \in \mathcal{B}_i : B \cap \left( \mathbb{R}^n - \bigcup_{j=1}^{i-1} \left( \bigcup \mathcal{C}_j \right) \right) \neq \emptyset \right\}. \]

注意到 $\mathcal{C} := \bigcup_{i=1}^\infty \mathcal{C}_i$ 是 $\mathcal{B}$ 的一个互不相交子族，并选取一个球 $B \in \mathcal{B}$。由于 $B \in \mathcal{B}_k$ 对于某个整数 $k \ge 1$，$\mathcal{C}_k$ 的极大性意味着 $B$ 与某个球 $C \in \bigcup_{i=1}^k \mathcal{C}_i$ 相交。由不等式 $d(B) \le 2^{-k+1}d < 2d(C)$ 可推导出包含关系 $B \subset C^\bullet$。$\square$

**注 4.3.3.** 由于族 $\mathcal{B} = \{B(0,k) : k \in \mathbb{N}\}$ 不包含任何非空的互不相交子族，因此假设 $\{d(B) : B \in \mathcal{B}\}$ 是有界集是至关重要的。在 Vitali 定理的证明中，我们使用 Zorn 引理只是为了方便。也可以提供一个稍长的构造性证明。

**定理 4.3.4.** 设 $\Omega \subset \mathbb{R}^n$ 是一个开集。如果 $f \in L^1_{\mathrm{loc}}(\Omega)$，则
$$\lim_{r\to0}\frac{1}{|B(x,r)|}\int_{B(x,r)} f(y)\,dy = f(x)$$
对于 $\Omega$ 中几乎所有的 $x$ 成立。

**证明。** 不失一般性，我们可以假设 $\Omega$ 是有界的且 $f$ 是实值函数。对于每个球 $B \subset \Omega$，令 $F(B) := \int_B f$，并用 $N$ 表示 $\Omega$ 中所有使得以下极限
$$\lim_{r\to0}\frac{F[B(x,r)]}{|B(x,r)|}$$
不存在，或者与 $f(x)$ 不同的点 $x$ 的集合。对于给定的 $x \in N$，找到 $\gamma_x > 0$，使得对于每个 $\eta > 0$，存在一个正数 $r < \eta$ 满足
$$B(x,r)\subset\Omega \quad\text{且}\quad \left|F[B(x,r)]-f(x)|B(x,r)|\right|\ge \gamma_x |B(x,r)|. \qquad (*)$$

只需证明每个 $N_k := \{x \in N : \gamma_x > 1/k\}$ 都是可忽略集。固定 $k \in \mathbb{N}$ 并选择 $\varepsilon > 0$。存在 $\delta : \Omega \to \mathbb{R}_+$，使得只要 $B_i \subset \Omega$ 是互不相交的球，$x_i \in B_i$，且对于 $i=1,\dots,p$ 有 $d(B_i) < \delta(x_i)$，就有
$$\sum_{i=1}^p \left|\,|f(x_i)|\,|B_i|-F(B_i)\right| < \frac{\varepsilon}{5^n k} \qquad (**)$$
参见 Henstock 引理。对于每个 $x \in N_k$，选择一个正数 $r_x < \delta(x)$ 使得 $(*)$ 对 $B(x,r_x)$ 成立。由 Vitali 定理，存在互不相交的球 $B_i = B(x_i,r_{x_i})$ 满足 $N_k \subset \bigcup_i B_i^*$。结合 $(*)$ 和 $(**)$，我们得到
$$|N_k| \le \sum_i |B_i^*| = 5^n \sum_i |B_i| \le 5^n k \sum_i \left|\,|f(x_i)|\,|B_i|-F(B_i)\right| < \varepsilon,$$
并且由 $\varepsilon$ 的任意性，定理得证。 $\square$

## 4.4. 密度

设 $E \subset \mathbb{R}^n$ 且 $x \in \mathbb{R}^n$。如果极限
$$\Theta(E,x) := \lim_{r\to0}\frac{|E\cap B(x,r)|}{|B(x,r)|}$$
存在，则称为 $E$ 在 $x$ 处的密度。显然，
$$\operatorname{ext}_* E = \{x \in \mathbb{R}^n : \Theta(E,x)=0\}.$$

**观察 4.4.1.** 设 $E \subset \mathbb{R}^n$ 且 $\theta \in \mathbb{R}$。集合

$$E(\theta) := \{x \in \mathbb{R}^n : \Theta(E,x) = \theta\}$$

是 Borel 集，且集合 $\operatorname{ext}_* E$，$\operatorname{int}_* E$，$\operatorname{cl}_* E$ 和 $\partial_* E$ 也都是 Borel 集。

**证明。** 将所有正有理数排列为 $r_1, r_2, \ldots$，并注意对于每个 $r > 0$，函数
$$f_r : x \mapsto \frac{|E \cap B(x,r)|}{|B(x,r)|} : \mathbb{R}^n \to \mathbb{R}$$
是连续函数。由于函数
$$f^* := \limsup_{r \to 0} f_r = \lim_{k \to \infty} \sup\{f_{r_i} : r_i < 1/k\},$$
$$f_* := \liminf_{r \to 0} f_r = \lim_{k \to \infty} \inf\{f_{r_i} : r_i < 1/k\}$$
是 Borel 函数，因此集合 $E(\theta) = \{f^* \le \theta\} \cap \{f_* \ge \theta\}$ 也是 Borel 集。 $\square$

**定理 4.4.2.** 如果 $E \subset \mathbb{R}^n$ 是可测集，则

$$\Theta(E,x) = \chi_E(x)$$

对于 $\mathbb{R}^n$ 中几乎所有的 $x$ 成立，且集合 $E$，$\operatorname{int}_* E$ 和 $\operatorname{cl}_* E$ 是等价的。

**证明。** 由于 $\chi_E \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$ 且
$$\Theta(E,x) = \lim_{r \to 0} \frac{1}{|B(x,r)|} \int_{B(x,r)} \chi_E(y)\,dy,$$
由定理 4.3.4 可知，对于 $\mathbb{R}^n$ 中几乎所有的 $x$，有 $\Theta(E,x) = \chi_E(x)$。这意味着 $\operatorname{ext}_* E \sim \mathbb{R}^n - E$，进而 $\operatorname{int}_* E \sim E$ 且 $\operatorname{cl}_* E \sim E$。 $\square$

**引理 4.4.3.** 设 $\mu$ 是开集 $\Omega \subset \mathbb{R}^n$ 上的 Radon 测度，且 $E \subset \Omega$。存在一个 Borel 集 $B \subset \Omega$，使得 $E \subset B$ 且对于每个 $\mu$ 可测集 $C \subset \Omega$，都有
$$\mu(E \cap C) = \mu(B \cap C).$$

**证明。** 存在一个递增的紧集序列 $\{K_i\}$，其并集等于 $\Omega$。令 $E_i := E \cap K_i$，并找到一个 Borel 集 $A_i \subset \Omega$ 使得 $E_i \subset A_i \subset K_i$ 且 $\mu(A_i) = \mu(E_i)$。令 $B_i := \bigcup_{j=i}^\infty A_j$，我们得到 $E_i \subset B_i \subset K_i$。如果 $C \subset \Omega$ 是 $\mu$ 可测集，则
$$\begin{aligned}
\mu(E_i) &= \mu(E_i \cap C) + \mu(E_i - C) \le \mu(B_i \cap C) + \mu(B_i - C) \\
&= \mu(B_i) \le \mu(A_i) = \mu(E_i) < \infty.
\end{aligned}$$
这表明 $\mu(E_i \cap C) = \mu(B_i \cap C)$。并集 $B := \bigcup_{i=1}^\infty B_i$ 是一个包含 $E$ 的 Borel 集。此外，由于 $\{E_i\}$ 和 $\{B_i\}$ 都是递增序列，故有 $\mu(E \cap C) = \mu(B \cap C)$。 $\square$

**推论 4.4.4.** 如果 $E \subset \mathbb{R}^n$，则对于 $E$ 中几乎所有的 $x$，有 $\Theta(E,x) = 1$。

**证明。** 设 $B$ 是引理 4.4.3 中针对 $\Omega = \mathbb{R}^n$ 和 $\mu = \mathcal{L}^n$ 得到的集合。则 $E \subset B$，且定理 4.4.2 表明对于 $B$ 中几乎所有的 $x$，有 $\Theta(E,x) = \Theta(B,x) = 1$。 $\square$

**定理 4.4.5.** 集合 $E \subset \mathbb{R}^n$ 是可测集当且仅当 $|\partial_* E| = 0$。

**证明。** 推论 4.4.4 意味着 $|E - \operatorname{cl}_* E| = 0$ 且
$|\operatorname{int}_* E - E| = |(\mathbb{R}^n - E) - \operatorname{cl}_* (\mathbb{R}^n - E)| = 0$。
如果 $|\partial E| = 0$，则 $\operatorname{cl}_* E \sim \operatorname{int}_* E$。因此 $E \sim \operatorname{cl}_* E$ 是由观察 4.4.1 得出的可测集。逆命题由定理 4.4.2 得出。 $\square$

## 4.5. 周长的定义

**定义 4.5.1.** $E \subset \mathbb{R}^n$ 在开集 $\Omega \subset \mathbb{R}^n$ 中的周长是扩展实数

$P(E,\Omega) := \mathcal{H}^{n-1}(\partial_* E \cap \Omega)$.

$E$ 在 $\mathbb{R}^n$ 中的周长 $P(E,\mathbb{R}^n)$ 称为 $E$ 的周长，记为 $P(E)$。

设 $\Omega \subset \mathbb{R}^n$ 是一个开集。称集合 $E \subset \Omega$ 为

- (i) 如果 $|E| + P(E,\Omega) < \infty$，则 $E$ 是 $\Omega$ 中*有限周长*的集合，
- (ii) 如果对于每个开集 $U \Subset \Omega$ 都有 $P(E,U) < \infty$，则 $E$ 是 $\Omega$ 中*局部有限周长*的集合。

$\Omega$ 中所有有限周长或局部有限周长的集合 $E \subset \Omega$ 的族分别记为 $P(\Omega)$ 或 $P_{\mathrm{loc}}(\Omega)$。显然
$P(\Omega) \subset P_{\mathrm{loc}}(\Omega)$，
且如果 $E \subset \mathbb{R}^n$ 属于 $P_{\mathrm{loc}}(\Omega)$，则 $\mathbb{R}^n - E$ 也属于 $P_{\mathrm{loc}}(\Omega)$。

注意，在上述术语中，满足 $|E| = \infty$ 且 $P(E,\Omega) < \infty$ 的集合 $E \subset \Omega$ 被称为 $\Omega$ 中局部有限周长的集合，而不是有限周长的集合。

如果 $\Omega \subset \mathbb{R}^n$ 是一个开集且 $E \subset \mathbb{R}^n$，命题 4.2.2 意味着
$P(E,\Omega) = P(E \cap \Omega, \Omega) \le P(E \cap \Omega). \quad (4.5.1)$

由此可知，当研究开集 $\Omega \subset \mathbb{R}^n$ 中的周长时，我们可以将注意力限制在 $\Omega$ 的子集上。下一个命题是观察 4.2.1 的直接推论。

**命题 4.5.2.** 如果 $\Omega \subset \mathbb{R}^n$ 是开集且 $A,B \subset \Omega$，则
$\max\{P(A \cup B,\Omega), P(A \cap B,\Omega), P(A - B,\Omega)\} \le P(A,\Omega) + P(B,\Omega)$.

**命题 4.5.3.** 设 $\Omega \subset \mathbb{R}^n$ 是一个开集。每个属于 $P_{\mathrm{loc}}(\Omega)$ 的集合 $E \subset \Omega$ 都是可测集。




## 4.5. 局部周长

证明。假设 $E \subset \Omega$ 不可测。由于 $\Omega$ 是可数多个开球 $U \subset \Omega$ 的并集，存在一个开球 $V \subset \Omega$，使得 $E \cap V$ 不是可测集。命题 4.2.2 蕴含
$$
\partial_* E \cap V = \partial_*(E \cap V) \cap V = \partial_*(E \cap V) - \partial V,
$$
因为 $\partial_*(E \cap V) \subset \operatorname{cl} V$。根据定理 4.4.5，
$$
|\partial_* E \cap V| = |\partial_*(E \cap V)| > 0
$$
且由命题 1.4.3 得 $\mathbf{P}(E,V) = \infty$。$\square$

就测度 $\mathcal{H}^{n-1}$ 而言，非可测集 $E \subset \mathbb{R}^n$ 的本质边界 $\partial_e E$ 是巨大的：由 [30, 定理 5.6] 和 [59, 定理 59] 可知，$\partial_e E$ 包含不可数多个互不相交的子集，其 $\mathcal{H}^{n-1}$-测度为无限。

**命题 4.5.4。** 设 $\Omega \subset \mathbb{R}^n$ 是开集。则 $E \subset \Omega$ 属于 $\mathcal{P}_{\mathrm{loc}}(\Omega)$ 当且仅当对每个满足 $\mathbf{P}(A) < \infty$ 的 $A \subset \Omega$ 有 $\mathbf{P}(E \cap A) < \infty$。

证明。假设 $E \in \mathcal{P}_{\mathrm{loc}}(\Omega)$，并取 $A \subset \Omega$ 使得 $\mathbf{P}(A) < \infty$。存在一个图形，其内部 $U$ 满足 $A \subset U \subset \Omega$。由命题 4.5.2 和推论 4.2.5，
$$
\begin{aligned}
\mathbf{P}(E \cap A) &= \mathbf{P}(E \cap U \cap A) \le \mathbf{P}(E \cap U) + \mathbf{P}(A) \\
&\le \mathbf{P}(E,U) + \mathbf{P}(U) + \mathbf{P}(A) < \infty.
\end{aligned}
$$
反之，取开集 $U \subset \Omega$，并找到一个图形，其内部 $V$ 满足 $U \subset V \subset \Omega$。由于不等式 (4.5.1) 和我们的假设蕴含
$$
\mathbf{P}(E,U) \le \mathbf{P}(E,V) \le \mathbf{P}(E \cap V) < \infty,
$$
可见 $E \in \mathcal{P}_{\mathrm{loc}}(\Omega)$。$\square$

**引理 4.5.5。** 若 $\mu$ 是 $\mathbb{R}^n$ 中的 Radon 测度，则每个由正测度的 $\mu$-可测且 $\mu$-互不重叠的集合组成的族 $\mathcal{E}$ 都是可数的。

证明。由于 $\mu$ 是 Radon 测度且 $B(0,r)$ 是紧的，对每个 $r \in \mathbb{R}_+$ 有 $\mu[B(0,r)] < \infty$。因此，对 $j,k = 1,2,\ldots$，族
$$
\mathcal{E}_{j,k} = \{ E \in \mathcal{E} : \mu[E \cap B(0,j)] > 1/k \}
$$
是有限的。因此 $\mathcal{E} = \bigcup_{j,k=1}^{\infty} \mathcal{E}_{j,k}$ 是一个可数族。$\square$

**命题 4.5.6。** 设 $E \subset \mathbb{R}^n$。若 $n \ge 2$，则除可数多个球 $B \subset \mathbb{R}^n$ 外，每一对
$$
[\partial_*(E \cap B), (\partial_* E \cap \operatorname{int} B) \cup (\operatorname{int}_* E \cap \partial B)],
$$
$$
[\partial_*(E - B), (\partial_* E - \operatorname{cl} B) \cup (\operatorname{int}_* E \cap \partial B)]
$$
都由 $\mathcal{H}^{n-1}$ 等价的集合组成，且
$$
\begin{aligned}
\mathbf{P}(E \cap B) &= \mathbf{P}(E, \operatorname{int} B) + \mathcal{H}^{n-1}(\operatorname{int}_* E \cap \partial B), \\
\mathbf{P}(E - B) &= \mathbf{P}(E, \mathbb{R}^n - \operatorname{cl} B) + \mathcal{H}^{n-1}(\operatorname{int}_* E \cap \partial B).
\end{aligned}
$$

证明。设 $B$ 是一个满足 $\mathcal{H}^{n-1}(\partial B \cap \partial E)=0$ 的球。推论 4.2.5 表明第一对由 $\mathcal{H}^{n-1}$ 等价的集合组成。将 $B$ 替换为 $\mathbb{R}^n-B$，可知第二对同样如此。由于 $n\ge 2$，两个不同球的边界的交集是 $\mathcal{H}^{n-1}$-可忽略的。该命题由引理 4.5.5 得出。$\square$

**注记 4.5.7。** 命题 4.5.6 对任意维数的同心球成立，对同心立方体也成立。

**命题 4.5.8。** $\mathbb{R}^n$ 中的 Lipschitz 区域属于 $\mathcal{P}_{\mathrm{loc}}(\mathbb{R}^n)$。只要它有界，就属于 $\mathcal{P}(\mathbb{R}^n)$。

证明。若 $\Omega$ 是 Lipschitz 区域，则由命题 4.1.2 得 $\partial_\Omega \Omega=\partial\Omega$。根据定义，$\partial\Omega$ 局部上是定义在有界开集 $V\subset\mathbb{R}^{n-1}$ 上的 Lipschitz 函数 $g$ 的图像 $G$。因此
$$
\phi:u\mapsto (u,g(u)):V\to G
$$
是 Lipschitz 双射，且不等式 (1.5.1) 蕴含 $\mathcal{H}^{n-1}(G)<\infty$。由于 $G$ 是 $\partial\Omega$ 的相对开子集，对任意紧集 $K\subset\partial\Omega$ 有 $\mathcal{H}^{n-1}(K)<\infty$。特别地，对任意 $U\in\mathbb{R}^n$ 有 $\mathbf{P}(\Omega,U)<\infty$。若 $\Omega$ 有界，则存在 $U\in\mathbb{R}^n$ 使得 $\operatorname{cl}\Omega\subset U$。$\square$

## 4.6. 直线截面

通过研究可测集与直线的交集，可以获得关于可测集周长的有用信息。*直线* 是 $\mathbb{R}^n$ 的一维仿射子空间。通过平移和旋转，直线 $L$ 可与 $\mathbb{R}$ 等同。该等同在 $L$ 上定义了 Lebesgue 测度 $\mathcal{L}^1$，它等于限制在 $L$ 的子集上的 Hausdorff 测度 $\mathcal{H}^1$。对于 $\mathbb{R}^n$ 中不同的点 $x$ 和 $y$，集合
$$
(xy):=\{tx+(1-t)y:0<t<1\} \quad \text{且} \quad [xy]:=(xy)\cup\{x,y\}
$$
分别称为由两点集 $\{x,y\}$ 确定的*开*线段和*闭*线段。每条线段都是不可数集。

**引理 4.6.1。** 设 $L$ 是一条直线，$X,Y,Z$ 是互不相交的集合，其并集等于 $L$。假设 $Z$ 包含于 $\operatorname{cl}X\cap\operatorname{cl}Y$ 且不含任何线段。若 $z\in Z$ 且 $\delta>0$，则存在 $x\in X$ 和 $y\in Y$ 使得 $|x-y|<\delta$ 且 $z\in(xy)$。

证明。不妨设 $L = \mathbb{R}$。取 $z \in Z$ 和 $\delta > 0$。开区间 $(z - \delta/2, z + \delta/2)$ 包含点 $x \in X$ 和 $y \in Y$，不妨设 $x < y$。若 $y < z$，则存在 $u \in X \cup Y$ 使得 $z < u < z + \delta/2$，因为 $(z, z + \delta/2) \not\subset Z$。$(yu)$ 或 $(xu)$ 即为所求线段。$z < x$ 的情形可类似论证。$\square$

**引理 4.6.2。** 设 $L$ 是一条直线，$X, Y, Z$ 是互不相交的集合，其并集等于 $L$。假设下列条件成立：

- (a) 存在 $L$ 的闭子集的递增序列 $\{X_k\}$ 和 $\{Y_k\}$，使得对每个 $k \in \mathbb{N}$ 有 $X_k \cap Y_k = \emptyset$，且
  $$
  X \subset \bigcup\{X_k : k \in \mathbb{N}\} \quad \text{且} \quad Y \subset \bigcup\{Y_k : k \in \mathbb{N}\};
  $$
- (b) 给定 $x \in X$ 和 $y \in Y$，交集
  $$
  (x\bar{x}) \cap (X \cup Z) \quad \text{且} \quad (y\bar{y}) \cap (Y \cup Z)
  $$
  对所有满足 $\bar{x} \ne x$ 和 $\bar{y} \ne y$ 的 $\bar{x}, \bar{y} \in L$ 都非空。

若 $x \in X$ 且 $y \in Y$，则 $(xy) \cap Z \ne \emptyset$。

证明。不妨设 $L = \mathbb{R}$，则开线段是非空开区间，条件 (b) 表明每个 $x \in X$ 是 $X \cup Z$ 的双侧聚点，每个 $y \in Y$ 是 $Y \cup Z$ 的双侧聚点。取 $x_1 \in X$、$y_1 \in Y$，不妨设 $x_1 < y_1$。为导出矛盾，假设 $(x_1, y_1) \cap Z = \emptyset$。选取 $k_1 \in \mathbb{N}$ 使得 $x_1 \in X_{k_1}$ 且 $y_1 \in Y_{k_1}$，并定义
$$
a_1 := \sup\{x \in X_{k_1} : x < y_1\} \quad \text{且} \quad b_1 := \inf\{y \in Y_{k_1} : y > a_1\}.
$$
则 $a_1 \in X_{k_1}$、$b_1 \in Y_{k_1}$、$x_1 \le a_1 < b_1 \le y_1$，且交集 $(a_1, b_1) \cap (X_{k_1} \cup Y_{k_1})$ 为空。由于 $a_1$ 和 $b_1$ 分别是 $X \cup Z$ 和 $Y \cup Z$ 的双侧聚点，且 $(a_1, b_1) \cap Z = \emptyset$，存在 $x_2 \in X \cap (a_1, b_1)$ 和 $y_2 \in Y \cap (x_2, b_1)$。因此有
$$
x_1 < x_2 < y_2 < y_1 \quad \text{且} \quad [x_2, y_2] \cap (X_{k_1} \cup Y_{k_1}) = \emptyset.
$$
通过递归，我们构造严格递增的正整数序列 $\{k_i\}$，以及点 $x_i \in X_{k_i}$、$y_i \in Y_{k_i}$，使得对 $i = 1, 2, \ldots$，
$$
x_i < x_{i+1} < y_{i+1} < y_i \quad \text{且} \quad [x_{i+1}, y_{i+1}] \cap (X_{k_i} \cup Y_{k_i}) = \emptyset.
$$
非空交集 $\bigcap_{i=1}^{\infty} [x_i, y_i]$ 与 $X \cup Y$ 以及 $Z$ 都不相交——矛盾。$\square$

超平面是 $\mathbb{R}^n$ 的 $(n-1)$ 维仿射子空间。对于超平面 $\Pi$，对应正交投影 $\pi : \mathbb{R}^n \to \Pi$，并对每个 $u \in \Pi$ 令 $L_u := \pi^{-1}(u)$。通过平移和旋转，$\Pi$ 可与 $\mathbb{R}^{n-1}$ 等同。该等同在 $\Pi$ 上定义了 Lebesgue 测度 $\mathcal{L}^{n-1}$，它等于限制在 $\Pi$ 的子集上的 Hausdorff 测度 $\mathcal{H}^{n-1}$。

**定理 4.6.3。** 设 $A$ 是可测集，$\Pi$ 是超平面。对 $\mathcal{L}^{n-1}$ 几乎所有的 $u \in \Pi$，下列条件成立：

- (i) 若 $z \in L_u \cap \operatorname{ext}_* A$ 且 $\delta > 0$，则存在 $x \in L_u \cap \operatorname{ext}_* A$ 和 $y \in L_u \cap \operatorname{int}_* A$ 使得 $|x-y|<\delta$ 且 $z \in (xy)$；
- (ii) 若 $x \in L_u \cap \operatorname{ext}_* A$ 且 $y \in L_u \cap \operatorname{int}_* A$，则 $(xy)\cap \partial_* A \ne \varnothing$。

**证明。** 不妨设 $\Pi = \Pi_n$。令 $\pi = \pi_n$，并对每个 $x \in \mathbb{R}^n$ 令 $x' = x - x_n e_n$。由于 $\mathbb{R}^n$ 是 $\operatorname{ext}_* A$、$\operatorname{int}_* A$ 和 $\partial_* A$ 的不交并，直线 $L_u$ 对每个 $u \in \Pi$ 是
$$
X_u := L_u \cap \operatorname{ext}_* A, \quad Y_u := L_u \cap \operatorname{int}_* A, \quad \text{且} \quad Z_u := L_u \cap \partial_* A
$$
的不交并。我们的证明沿用 [33, 定理 4.5.11] 和 [29, 第 5.11 节, 定理 1] 中给出的证明；我们用 $\Pi_0$ 表示所有满足 $X_u$、$Y_u$ 和 $Z_u$ 符合引理 4.6.1 和 4.6.2 假设的 $u \in \Pi$ 的集合，并证明 $\mathcal{L}^{n-1}(\Pi-\Pi_0)=0$。我们将论证分成四个独立的断言。

对 $u \in \Pi$ 和 $r > 0$，令 $B_{u,r} = \Pi \cap B(u,r)$。用 $\Pi_E$ 表示所有满足存在 $\delta_u > 0$ 和 $z_u \in L_u \cap \partial_* A$ 使得
$$
\{x \in L_u : 0 < |x-z_u| < \delta_u\} \subset \operatorname{ext}_* A.
$$
的 $u \in \Pi$ 的集合。将 $\operatorname{ext}_* A$ 替换为 $\operatorname{int}_* A$，可类似定义集合 $\Pi_I$。令
$$
\Pi_* := \{u \in \Pi : \mathcal{H}^1(L_u \cap \partial_* A) > 0\}
$$
和 $\Pi_1 := \Pi_E \cup \Pi_I \cup \Pi_*$。由于 $\mathcal{H}^1$ 可忽略集不含线段，集合 $X_u$、$Y_u$ 和 $Z_u$ 对所有 $u \in \Pi - \Pi_1$ 满足引理 4.6.1 的假设。

**断言 1。** $\mathcal{L}^{n-1}(\Pi_1)=0$。

**证明。** Fubini 定理蕴含 $\mathcal{L}^{n-1}(\Pi_*)=0$，因为由定理 4.4.5 有 $|\partial_* A|=0$。为导出矛盾，假设 $\mathcal{L}^{n-1}(\Pi_E)>0$。对每个
$$
(x,j) \in \mathbb{Q}^n \times \mathbb{N},
$$
用 $\Pi_{x,j}$ 表示所有满足
$$
z_u \in U(x,1/j) \quad \text{且} \quad B(x,1/j) \subset U(z_u,\delta_u).
$$
的 $u \in \Pi_E$ 的集合。集合 $N_{x,j} = \{z_u : u \in \Pi_{x,j}\}$ 由 Fubini 定理可知是可忽略的，且
$$
B(x,1/j) \cap \pi^{-1}(\Pi_{x,j}) - N_{x,j} \subset \operatorname{ext}_* A. \quad (*)
$$
固定一对 $(x,j) \in \mathbb{Q} \times \mathbb{N}$ 使得 $\mathcal{L}^{n-1}(\Pi_{x,j})>0$；这样的对存在，因为
$$
\Pi_E = \bigcup\{\Pi_{x,j} : (x,j)\in \mathbb{Q}^n \times \mathbb{N}\}.
$$
将推论 4.4.4 应用于 $\Pi = \mathbb{R}^{n-1}$，找到点 $w \in \Pi_{x,j}$ 使得
$$
\lim_{r\to 0} \frac{\mathcal{L}^{n-1}(B_{w,r}\cap \Pi_{x,j})}{\mathcal{L}^{n-1}(B_{w,r})}=1.
$$
取 $r > 0$ 足够小，使得闭圆柱
$$
C_r := \{y \in \pi^{-1}(B_{w,r}) : |y' - z'_w| \le r\}
$$



## 4.6. 直线段

包含在 $B(x, 1/j)$ 中。包含关系 (*) 表明，$C_r \cap \pi^{-1}(N_{x,j})$ 包含于 $\mathrm{ext}_u A$ 中，除了可忽略集 $N_{x,j}$ 外。因此

$$2r\mathcal{L}^{n-1}(B_{u,x}\cap \Pi_{x,j}) = [C_r\cap \pi^{-1}(\Pi_{x,j})]\leq |C_r\cap \mathrm{ext}_u A|.$$ 

由于对于每个 $r > 0$，都有 $|C_r| = 2r\mathcal{L}^{n-1}(B_{u,x})$，我们得到

$$\lim_{r\to0}\frac{|C_r\cap \mathrm{ext}_u A|}{|C_r|}\geq \lim_{r\to0}\frac{\mathcal{L}^{n-1}(B_{u,x}\cap \Pi_{x,j})}{\mathcal{L}^{n-1}(B_{u,x})}=1.$$

上述不等式和包含关系 $B(z_w, r)\subset C_r$ 导出

$$\begin{aligned} 0\geq 1&-\lim_{r\to0}\frac{|C_r\cap \mathrm{ext}_u A|}{|C_r|}= \lim_{r\to0}\frac{|C_r-\mathrm{ext}_u A|}{|C_r|}\\ &\geq \lim_{r\to0}\frac{|B(z_w, r)-\mathrm{ext}_u A|}{|C_r|}=\frac{\alpha(n)}{2\alpha(1)}\lim_{r\to0}\frac{|B(z_w, r)-\mathrm{ext}_u A|}{|B(z_w, r)|} . \end{aligned}$$ 

我们得出结论，与我们之前的选择相反，$z_w$ 属于

$$\mathrm{ext}_u(\mathbb{R}^n-\mathrm{ext}_u A)=\mathrm{ext}_u(\mathrm{cl}_u A)=\mathrm{ext}_u A\subset \mathbb{R}^n-\partial_u\mathbb{R}.$$ 

结合此结论和类似的论证，可知 $\mathcal{L}^{n-1}(\Pi_{E}\cup \Pi_{I}) = 0$。

对于每个 $k \in \mathbb{N}$，定义闭集

$$\begin{aligned} E_{k}:&=\left\{x\in \mathbb{R}^n:\frac{|\mathrm{int}_u A\cap B(x, r)|}{r^n}\leq \frac{\alpha(n-1)}{3^{n+1}}\;\; \text{对所有} \;0<r<\frac{3}{k}\right\},\\ I_{k}:&=\left\{x\in \mathbb{R}^n:\frac{|\mathrm{ext}_u A\cap B(x, r)|}{r^n}\leq \frac{\alpha(n-1)}{3^{n+1}}\;\; \text{对所有} \;0<r<\frac{3}{k}\right\}, \end{aligned}$$ 

并注意到序列 $\{E_k\}$ 和 $\{I_k\}$ 是递增的，且

$$\begin{aligned} &\mathrm{ext}_u A=\mathrm{ext}_u(\mathrm{int}_u A)\subset \bigcup\{E_k:k\in \mathbb{N}\},\\ &\mathrm{int}_u A=\mathrm{ext}_u(\mathrm{ext}_u A)\subset \bigcup\{I_k:k\in \mathbb{N}\}. \end{aligned}\tag{**}$$ 

*命题 2.* 对于每个 $k\in \mathbb{N}$，有 $E_{k}\cap I_{k}=\emptyset$。

*证明.* 直接计算表明，假设 $E_{k}\cap I_{k}\not =\emptyset$ 将导致不等式 $\alpha(n)\leq 2\cdot 3^{-n-1}\alpha(n-1)$。这是不可能的，因为

$$\begin{aligned} \alpha(n)=|B(0,1)|&=2\int_{B(0,1)\cap \Pi}\sqrt{1-|u|^2}du\\ &>2\int_{B(0,1/3)\cap \Pi}\sqrt{1-|u|^2}du>12\cdot 3^{-n-1}\alpha(n-1). \end{aligned}$$ 

对于 $u \in \Pi$ 和 $k \in \mathbb{N}$，令 $X_{u,k}:=L_{u}\cap E_{k}$ 和 $Y_{u,k}:=L_{u}\cap I_{k}$。由 (**) 和命题 2 可知，对于每个 $u \in \Pi$，序列 $\{X_{u,k}\}$ 和 $\{Y_{u,k}\}$ 分别关于集合 $X_{u}$ 和 $Y_{u}$ 满足引理 4.6.2 的条件 (a)。记 $S_{\pm}(x,j)$ 为由点 $x$ 和 $x \pm (3/j)e_{n}$ 确定的开线段。对于 $k,j \in \mathbb{N}$，定义集合

$$\begin{aligned} & E_{k,j}^{+}:=\left\{x \in E_{k}: S_{\pm}(x, j) \subset \operatorname{int}_{*} A\right\}, \\ & I_{k, j}^{+}:=\left\{x \in I_{k}: S_{\pm}(x, j) \subset \operatorname{ext}_{*} A\right\}, \end{aligned}$$

并令 $E_{0}^{+}:=\cup_{k, j \in \mathbb{N}} E_{k, j}^{+}, I_{0}^{+}:=\cup_{k, j \in \mathbb{N}} I_{k, j}^{+}$，且
$$\Pi_{2}=\pi\left(E_{0}^{+} \cup E_{0} \cup I_{0}^{+} \cup J_{0}\right)$$。

*命题 3. 对于每个 $u \in \Pi-\Pi_{2}$，集合 $X_{u}$，$Y_{u}$ 和 $Z_{u}$ 满足引理 4.6.2 的条件 (b).*

*证明. 选取 $u \in \Pi-\Pi_{2}$。若 $x \in X_{u}$，则存在 $k \in \mathbb{N}$ 使得 $x$ 属于 $E_{k}-\cup_{j \in \mathbb{N}}\left(E_{k, j}^{+} \cup E_{k, j}^{-}\right)$。因此，没有线段 $(x \bar{x})$（其中 $\bar{x} \in L_{u}$ 且 $\bar{x} \neq x$）包含于 $\operatorname{int}_{*} A$。换言之，对于所有 $\bar{x} \in L_{u}-\{x\}$，都有 $(x \bar{x}) \cap\left(Y_{u} \cup Z_{u}\right) \neq \emptyset$。类似地，若 $y \in Y_{u}$，则对于所有 $\bar{y} \in L_{u}-\{y\}$，都有 $\left(y \bar{y}\right) \cap\left(Y_{u} \cup Z_{u}\right) \neq \emptyset$。*

*命题 4. $\mathcal{L}^{n-1}\left(\Pi_{2}\right)=0$。*

*证明. 固定 $k, j \in \mathbb{N}$，对于 $p \in \mathbb{Z}$，令
$$N_{p}:=\left\{y \in E_{k, j}^{+}: \frac{p}{j} \leq y^{\prime}<\frac{p+1}{j}\right\}$$。*

若 $N_{p} \neq \emptyset$，选取 $u \in \pi\left(N_{p}\right)$ 和 $0<r<\min \{1 / k, 1 / j\}$。寻找一点 $z \in N_{p} \cap \pi^{-1}\left(B_{u, r}\right)$，使得
$$z^{\prime}>\sup \left\{y^{\prime}: y \in N_{p} \cap \pi^{-1}\left(B_{u, r}\right)\right\}-\frac{r}{2}$$。

容易验证球 $B(z, 3 r)$ 包含圆柱
$$C:=\left\{x \in \pi^{-1}\left[\pi\left(N_{p}\right) \cap B_{u, r}\right]: z^{\prime}+r / 2<x^{\prime}<z^{\prime}+r\right\}$$。

对于给定的 $x \in C$，存在 $y \in N_{p} \cap \pi^{-1}(x)$。根据 $z$ 的选择，$x^{\prime}>z^{\prime}+r / 2>y^{\prime}$。由于 $x^{\prime}<z^{\prime}+r$ 且 $|y^{\prime}-z^{\prime}|<1 / j$，我们得到 $0<x^{\prime}-y^{\prime}<2 / j$。因此 $x \in S_{+}(y, j)$。由于根据 $E_{k, j}^{+}$ 的定义，$S_{+}(y, j) \subset \operatorname{int}_{*} A$，我们得出 $C \subset \operatorname{int}_{*} A \cap B(z, 3 r)$。于是
$$\frac{r}{2} \mathcal{L}^{n-1}\left(\pi\left(N_{p}\right) \cap B_{u, r}\right)=|C| \leq\left|\operatorname{int}_{*} E \cap B(z, 3 r)\right| \leq \frac{\alpha(n-1)}{3^{n+1}}(3 r)^{n}$$
其中最后一个不等式成立，是因为 $z \in E_{k}$ 且 $0<3 r<3 / k$。因此
$$\limsup _{r \rightarrow 0^{+}} \frac{\mathcal{L}^{n-1}\left[\pi\left(N_{p}\right) \cap B_{u, r}\right]}{\mathcal{L}^{n-1}\left(B_{u, r}\right)} \leq \frac{2}{3}$$
将推论 4.4.4 应用于 $\Pi=\mathbb{R}^{n-1}$，得到 $\mathcal{L}^{n-1}\left[\pi\left(N_{p}\right)\right]=0$。由于 $E_{k, j}^{+}=\cup_{p \in \mathbb{Z}} N_{p}$，集合 $\pi\left(E_{k, j}^{+}\right)$ 对于所有 $k, j \in \mathbb{N}$ 都是 $\mathcal{L}^{n-1}$ 可忽略的，因此 $\pi\left(E_{0}^{+}\right)$ 也是可忽略的。类似地，我们可以证明 $\pi\left(E_{0}\right)$ 和 $\pi\left(I_{0}^{+}\right)$ 是 $\mathcal{L}^{n-1}$ 可忽略集。

定理得证，只需令 $\Pi_{0}=\Pi-\Pi_{1} \cup \Pi_{2}$ 并应用引理 4.6.1 和 4.6.2。

**推论 4.6.4.** 令 \(n=1\)。则 \(A\in\mathcal{P}_{bc}(\mathbb{R})\) 当且仅当 \(\partial_* A\) 是一个局部有限集。在这种情况下，存在一个可数开区间族 \(\mathcal{J}\)，其闭包互不相交，使得

\[
\operatorname{int}_* A=\bigcup\mathcal{J}\quad\text{且}\quad \partial_* A=\bigcup\{\partial J:J\in\mathcal{J}\}
\]

**证明.** 由于 \(\mathcal{H}^0\) 是 \(\mathbb{R}\) 上的计数测度，第一个断言是显然的。若 \(\partial_* A\) 是局部有限的，我们可以将其组织为一个双向序列

\[
\cdots<a_{-1}<a_0<a_1<\cdots
\]

的实数，该序列在任一方向上可以是有限的或无限的，但在 \(\mathbb{R}\) 中没有聚点。定理 4.6.3 表明，任何区间 \(J_k=(a_k,a_{k+1})\) 都包含于 \(\operatorname{ext}_* A\) 或 \(\operatorname{int}_* A\) 中。此外，若 \(J_k\) 是 \(\operatorname{ext}_* A\) 或 \(\operatorname{int}_* A\) 的子集，则 \(J_{k-1}\cup J_{k+1}\) 分别是 \(\operatorname{int}_* A\) 或 \(\operatorname{ext}_* A\) 的子集。\(\square\)

**定理 4.6.5.** 令 \(A\subset\mathbb{R}^n\) 为一个 \(\mathcal{H}^{n-1}\) 可测集，且令 \(\Pi\) 为一个超平面。若 \(\mathcal{H}^{n-1}\llcorner A\) 是一个 Radon 测度，则

\[
u\mapsto\mathcal{H}^0(L_u\cap A):\Pi\to\bar{\mathbb{R}}
\]

是一个 \(\mathcal{L}^{n-1}\) 可测函数，并且

\[
\int_{\Pi}\mathcal{H}^0(L_u\cap A)\,d\mathcal{L}^{n-1}(u)\le\mathcal{H}^{n-1}(A).
\]

**证明.** 令 \(\pi:\mathbb{R}^n\to\Pi\) 为正交投影。对于每个 \(E\subset\mathbb{R}^n\)，定义

\[
f_E:u\mapsto\mathcal{H}^0(L_u\cap E):\Pi\to[0,\infty]
\]

。由于 \(A\) 是 \(\mathcal{H}^{n-1}\) 可测的且 \(\mathcal{H}^{n-1}\llcorner A\) 是一个 Radon 测度，存在互不相交的 \(\mathcal{H}^{n-1}\)-可测集 \(A_i\)，使得对于 \(i=1,2,\ldots\)，有 \(\mathcal{H}^{n-1}(A_i)<\infty\)，且 \(A=\bigcup_{i\in\mathbb{N}}A_i\)。根据定理 1.3.1，存在紧集 \(K_{i,j}\subset A_i\)，使得每个集合 \(A_i-\bigcup_{j\in\mathbb{N}}K_{i,j}\) 都是 \(\mathcal{H}^{n-1}\) 可忽略的。若对于 \(p=1,2,\ldots\)，令 \(K_p=\bigcup_{i,j\le p}K_{i,j}\)，则 \(\{K_p\}\) 是 \(A\) 的紧子集的递增序列，且集合

\[
A-\bigcup_{p\in\mathbb{N}}K_p\subset\bigcup_{i\in\mathbb{N}}\left(A_i-\bigcup_{j\in\mathbb{N}}K_{i,j}\right)
\]

是 \(\mathcal{H}^{n-1}\) 可忽略的。由于 \(\operatorname{Lip}\pi=1\)，投影 \(N=\pi(A-\bigcup_{p\in\mathbb{N}}K_p)\) 根据 (1.5.1) 是 \(\mathcal{L}^{n-1}\) 可忽略的，并且对于每个 \(u\in\Pi-N\)，

\[
f_A(u)=\lim f_{K_p}(u).\qquad(*)
\]

令 \(K\subset\mathbb{R}^n\) 为一个紧集，并选取 \(j\in\mathbb{N}\) 和 \(t>0\)。若 \(J\) 是所有满足 \(L_u\cap K\) 可以被少于 \(t\) 个开集覆盖，且每个开集的直径小于 \(1/j\) 的 \(u\in\Pi\) 的集合，则

\[
\{u\in\Pi:f_K(u)<t\}=\bigcup\{U_j:j\in\mathbb{N}\}.\qquad(**)
\]



确实，由于 $\mathcal{H}^0$ 仅取整数值，等式 (**) 由注记 1.4.1, (3) 得出。取定点 $u \in U_j$，并找到开集 $V_1,\ldots,V_p$ 使得 $p < t$，当 $i=1,\ldots,p$ 时 $d(V_i) < 1/j$，且 $V = \cup_{i=1}^p V_i$ 包含 $L_u \cap K$。令 $B_k = \Pi \cap B(u,1/k)$，并注意到 $C_k := \pi^{-1}(B_k) \cap (K-V)$ 是一个紧集。由于 $\cap_{k=1}^\infty C_k = \emptyset$，存在整数 $p \ge 1$ 使得 $C_p = \emptyset$。因此 $B_p \subset U_j$，从而我们看到 $U_j$ 是 $\Pi$ 的一个相对开子集。结合 (**) 可知，$f_K$ 是一个 Borel 函数，而 $f_A$ 的 $\mathcal{L}^n$-可测性则由 (*) 得出。

对于每个 $k \in \mathbb{N}$，存在 $A$ 的一个覆盖 $\{B_{k,j} : j \in \mathbb{N}\}$，使得每个 $B_{k,j}$ 的直径小于 $1/k$，且

$$
\sum_{j=1}^{\infty} \alpha(n-1) \left[\frac{d(B_{k,j})}{2}\right]^{n-1} < \mathcal{H}^{n-1}_1(A) + \frac{1}{k}.
$$

基于注记 1.4.1, (3)，我们可以假设 $B_{k,j}$ 是开集。由此可知，每个 $\pi(B_{k,j})$ 都是 $\Pi$ 的相对开子集，我们定义一个 Borel 函数

$$
g_k : u \mapsto \sum_{j=1}^{\infty} \chi_{\pi(B_{k,j})}(u) : \Pi \to [0,\infty].
$$

选取 $u \in \Pi$，并注意到 $g_k(u)$ 是集合 $N_k = \{j : L_u \cap B_{k,j} \ne \emptyset\}$ 中元素的个数。由于 $L_u \cap A \subset \cup_{j \in N_k} B_{k,j}$，我们得出对于 $k = 1,2,\ldots$，有 $\mathcal{H}^0_1(L_u \cap A) \le g_k(u)$。因此

$$
\mathcal{H}^0(L_u \cap A) = \lim \mathcal{H}^0_1(L_u \cap A) \le \liminf g_k(u).
$$

Fatou 引理和等周不等式 (1.4.2) 意味着

$$
\begin{aligned}
\int_\Pi \mathcal{H}^0(L_u \cap A) \, d\mathcal{L}^{n-1}(u)
&\le \liminf \int_\Pi g_k \, d\mathcal{L}^{n-1} \\
&= \liminf \sum_{i=1}^\infty \mathcal{L}^{n-1}[\pi(B_{i,k})] \\
&\le \liminf \sum_{i=1}^\infty \alpha(n-1) \left[\frac{d(B_{i,k})}{2}\right]^{n-1} \\
&\le \liminf \left[\mathcal{H}^{n-1}_1(A) + \frac{1}{k}\right] = \mathcal{H}^{n-1}(A). \quad \square
\end{aligned}
$$

设 $E$ 为直线 $L$ 的一个子集。将 $L$ 与 $\mathbb{R}$ 恒同，符号

$$
\operatorname{ext}_L^1 E, \quad \operatorname{int}_L^1 E, \quad \operatorname{cl}_L^1 E, \quad \text{以及} \quad \partial_L^1 E
$$

分别表示 $E$ 相对于 $L$ 的本质外部、本质内部、本质闭包和本质边界。

### 定理 4.6.6.

设 $E \in \mathcal{P}_{boc}(\mathbb{R}^n)$。给定超平面 $\Pi$，函数 $u \mapsto \mathcal{H}^0(L_u \cap \partial_\varepsilon E) : \Pi \to \overline{\mathbb{R}}$ 是 $\mathcal{L}^{n-1}$ 可测的，且

$$\int_\Pi \mathcal{H}^0(L_u \cap \partial_\varepsilon E)\, d\mathcal{L}^{n-1} \le \mathbf{P}(E). \tag{4.6.1}$$

存在一个 $\mathcal{L}^{n-1}$ 零测集 $N \subset \Pi$，使得对于每个 $u \in \Pi - N$，集合 $L_u \cap \partial_\varepsilon E$ 是局部可数的，且

$$L_u \cap \operatorname{int}_\varepsilon E = \operatorname{int}^{L_u}(L_u \cap E) \quad \text{以及} \quad L_u \cap \partial_\varepsilon E = \partial^{L_u}(L_u \cap E).$$

**证明。** 注意由观察 4.4.1，$\partial_\varepsilon E$ 是一个 Borel 集。由于根据定义，对于每个开集 $U \subset \mathbb{R}^n$，都有 $\mathcal{H}^{n-1}(\partial_\varepsilon E \cap U) = \mathbf{P}(E,U) < \infty$，由命题 1.4.2 可知 $\mathcal{H}^{n-1} \llcorner \partial_\varepsilon E$ 是一个 Radon 测度。现在，第一个断言是定理 4.4.5 的直接推论。

接下来令 $U_k = U(0,k)$，并将定理 4.4.2 应用于集合 $\partial_\varepsilon E \cap U_k$。存在一个 $\mathcal{L}^{n-1}$ 零测集 $N_k \subset \Pi$，使得对于每个 $u \in \Pi - N_k$，$L_u \cap (\partial_\varepsilon E \cap U_k)$ 是一个有限集。集合 $N = \bigcup_{k=1}^\infty N_k$ 仍然是零测的，且对于每个 $u \in \Pi - N$，集合 $L_u \cap \partial_\varepsilon E$ 是局部有限的。扩大 $N$，使得对于每个 $u \in \Pi - N$，定理 4.6.3 的断言对集合 $E$ 成立。该定理由我们在推论 4.6.4 证明中使用的相同论证得出。$\square$

### 命题 4.6.7.

设 $E \in \mathcal{P}_{loc}(\mathbb{R}^n)$，且设 $\varphi \in \operatorname{Lip}_c(\mathbb{R}^n)$ 满足 $\|\varphi\|_{L^\infty(\mathbb{R}^n)} \le 1$。对于 $i = 1,\dots,n$，

$$\int_E D_i \varphi(x)\, dx \le \int_\Pi \mathcal{H}^0(L_u \cap \partial_\varepsilon E)\, d\mathcal{L}^{n-1}(u).$$

**证明。** 由于由定理 4.4.2，$E$ 和 $\operatorname{int}_\varepsilon E$ 是等价集合，Fubini 定理表明对于 $\mathcal{L}^{n-1}$ 几乎处处 $u \in \Pi_n$，$L_u \cap E$ 和 $L_u \cap \operatorname{int}_\varepsilon E$ 是 $\mathcal{L}^1$ 等价的。因此，不失一般性，我们可以假设 $E = \operatorname{int}_\varepsilon E$。应用定理 4.4.2 和推论 4.6.4，我们找到一个 $\mathcal{L}^{n-1}$ 零测集 $N \subset \Pi_n$，使得对于每个点 $u \in \Pi_n - N$，存在一个扩展实数序列

$$\cdots < a_{u,j} < b_{u,j} < a_{u,j+1} < b_{u,j+1} < \cdots,$$

其中 $j \in J_u$ 且 $J_u \subset \mathbb{Z}$，该序列是严格递增的有限或无限双向序列，在 $\overline{\mathbb{R}}$ 中没有聚点，并且满足

$$L_u \cap E = \{u\} \times \bigcup\{(a_{u,j}, b_{u,j}) : j \in J_u\},$$

$$L_u \cap \partial_\varepsilon E = \{(u, a_{u,j}), (u, b_{u,j}) : j \in J_u\} \cap \mathbb{R}^n.$$

选取 $\varphi \in \operatorname{Lip}_c(\mathbb{R}^n)$ 且满足 $\|\varphi\|_{L^\infty(\mathbb{R}^n)} \le 1$，对于每个 $u \in \Pi_n$，令

$$f_u(t) := \begin{cases} \varphi(u,t) & \text{若 } t \in \mathbb{R}, \\ 0 & \text{若 } t = \pm\infty. \end{cases}$$

由于 $f \in \operatorname{Lip}_c(\mathbb{R})$，

$$
\int_{L_u \cap E} D_n \varphi(u,t)\,dt = \sum_{j\in J_u} \int_{a_{u,j}}^{b_{u,j}} f_u'(t)\,dt
= \sum_{j\in J_u} [f_u(b_{u,j}) - f_u(a_{u,j})]
\le \sum_{j\in J_u} \left( |f_u(b_{u,j})| + |f_u(a_{u,j})| \right) \le \mathcal{H}^0(L_u \cap \partial_* E),
$$

对于每个 $u \in \Pi_n - N$，且 Fubini 定理意味着

$$
\int_E D_n \varphi(x)\,dx = \int_{\Pi_n} \left( \int_{L_u \cap E} D_n \varphi(u,t)\,dt \right) d\mathcal{L}^{n-1}(u)
\le \int_{\Pi_n} \mathcal{H}^0(L_u \cap \partial_* E) d\mathcal{L}^{n-1}(u).
$$

该命题由对称性得出。$\square$

**注记 4.6.8.** 由命题 4.6.7 和定理 4.6.6，

$$
\sup \left\{ \int_E \operatorname{div} v(x)\,dx : v \in \operatorname{Lip}_c(\mathbb{R}^n) \text{ 且 } \|v\|_{L^\infty(\mathbb{R}^n;\mathbb{R}^n)} \le 1 \right\} \le n \mathbf{P}(E)
$$

对于每个可测集 $E$ 成立。确实，如果 $E \in \mathcal{P}_{\mathrm{loc}}(\mathbb{R}^n)$，这是真的。否则 $\mathbf{P}(E) = \infty$，无需证明。虽然上述不等式在当前的发展阶段是有用的，但我们将稍后证明

$$
\sup \left\{ \int_E \operatorname{div} v(x)\,dx : v \in \operatorname{Lip}_c(\mathbb{R}^n) \text{ 且 } \|v\|_{L^\infty(\mathbb{R}^n;\mathbb{R}^n)} \le 1 \right\} = \mathbf{P}(E)
$$

对于每个可测集 $E$ 成立；见下文定理 6.5.5。

$\mathbb{R}^n$ 中的 $(n-1)$ 维球面是集合

$$
S^{n-1} := \{ e \in \mathbb{R}^n : |e| = 1 \}.
$$

对于 $S^{n-1} \times \mathbb{R}$ 中的每一对 $(e,t)$，我们定义

$$
\Pi_{e,t} := \{ x \in \mathbb{R}^n : x \cdot e = t \} \quad \text{以及} \quad H_{e,t} := \{ x \in \mathbb{R}^n : x \cdot e > t \}.
$$

开半空间 $H_{e,t}$ 和 $H_{e,-t}$ 是 $\mathbb{R}^n - \Pi_{e,t}$ 的连通分量，且超平面 $\Pi_{e,t}$ 是它们的公共边界。

**引理 4.6.9.** 设 $E \in \mathcal{P}(\mathbb{R}^n)$。对于 $S^{n-1} \times \mathbb{R}$ 中的每一对 $(e,t)$，

$$
\mathcal{L}^{n-1}(\operatorname{int}_* E \cap \Pi_{e,t}) \le \mathcal{H}^{n-1}(\partial_* E \cap H_{\pm e,\pm t}).
$$

**证明。** 鉴于关于旋转和平移的不变性，只需证明 $\Pi = \Pi_{e_0,0}$ 和 $H = H_{e_0,0}$ 的情况即可。由于 $|E| < \infty$，Fubini 定理表明 $L_u \cap H$ 对于 $\mathcal{L}^{n-1}$ 几乎处处 $u \in \Pi$ 与 $\operatorname{ext}_* E$ 相交。由定理 4.6.3, (ii)，交集 $(L_u \cap H) \cap \partial_* E$ 对于 $\mathcal{L}^{n-1}$ 几乎处处 $u \in \operatorname{int}_* E \cap \Pi$ 不为空。如果 $\pi : H \to \Pi$ 是正交投影，


那么 $\operatorname{int}_* E \cap \Pi$ 包含于 $\pi(\partial_* E \cap H)$，至多相差一个 $\mathcal{L}^{n-1}$ 可忽略集。由于 $\operatorname{Lip}\pi=1$，我们得到
\[
\mathcal{L}^{n-1}(\operatorname{int}_* E \cap \Pi) \le \mathcal{L}^{n-1}[\pi(\partial_* E \cap H)] \le \mathcal{H}^{n-1}(\partial_* E \cap H).
\]
引理由对称性可得。$\square$

若集合 $C \subset \mathbb{R}^n$ 是有限集 $S \subset \mathbb{R}^n$ 的凸包且 $\operatorname{int} C \ne \emptyset$，则称 $C$ 为*多胞形*。每个多胞形都是紧集。

**命题 4.6.10。** 设 $E \in \mathcal{P}(\mathbb{R}^n)$。若 $C$ 是多胞形，则
\[
\mathbf{P}(E \cap C) \le \mathbf{P}(E).
\]

证明。存在 $(v_j,t_j)$ 属于 $S^{n-1}\times\mathbb{R}$，使得 $C=\bigcap_{j=1}^k H_{v_j,t_j}$。为简化记号，令 $H_j^+:=H_{v_j,t_j}^+$。由推论 4.2.5 和引理 4.6.9，
\[
\begin{aligned}
\mathbf{P}(E\cap H_1^+) &\le \mathcal{H}^{n-1}(\partial_* E\cap H_1^+)+\mathcal{H}^{n-1}(\operatorname{int}_* E\cap \partial H_1^+) \\
&\quad +\mathcal{H}^{n-1}(\partial_* E\cap H_1^+)+\mathcal{H}^{n-1}(\partial_* E\cap H_1^-) \\
&\quad +\mathcal{H}^{n-1}(\partial_* E\cap \partial H_1^+)=\mathbf{P}(E).
\end{aligned}
\]

由归纳法完成证明，因为
\[
\mathbf{P}[(E\cap H_1^+)\cap H_2^+] \le \mathbf{P}(E\cap H_1^+) \le \mathbf{P}(E). \quad \square
\]

当多胞形被任意凸集替换时，命题 4.6.10 仍然成立（见下面的命题 6.6.4）。

**命题 4.6.11。** 设 $E\in\mathcal{P}(\mathbb{R}^n)$。若 $\{C_k\}$ 是立方体序列且 $\lim d(C_k)=\infty$，则 $\lim \mathbf{P}(E-C_k)=0$。

证明。不妨设 $C_k\subset \operatorname{int} C_{k+1}$ 对 $k=1,2,\ldots$ 成立。事实上，$\{C_k\}$ 的每个子列都包含一个满足该假设的子列。由推论 4.2.5，
\[
\partial_*(E-C_k)\subset (\partial_* E-C_k)\cup(\operatorname{int}_* E\cap \partial C_k)\cup(\partial_* E\cap \partial C_k).
\]

由于 $\mathcal{H}^{n-1}(\partial_* E)<\infty$ 且 $\{\partial_* E-C_k\}$ 是交集为空的递减序列，$\lim \mathcal{H}^{n-1}(\partial_* E-C_k)=0$。由于 $\partial C_k$ 是互不相交的集合，
\[
\sum_{k=1}^\infty \mathcal{H}^{n-1}(\partial_* E\cap \partial C_k)\le \mathcal{H}^{n-1}(\partial_* E)<\infty
\]
且 $\lim \mathcal{H}^{n-1}(\partial_* E\cap \partial C_k)=0$。

若 $C_k=\prod_{i=1}^n [a_{k,i},b_{k,i}]$，则
\[
\operatorname{int}_* E\cap \partial C_k\subset \bigcup_{i=1}^n\left[(\operatorname{int}_* E\cap \Pi_{\varepsilon_{k,i},a_{k,i}})\cup(\operatorname{int}_* E\cap \Pi_{\varepsilon_{k,i},b_{k,i}})\right]
\]
且对 $i = 1,...,n$，$\lim b_{k,i} = -\lim a_{k,i} = \infty$。由于 $\{H_{\varepsilon,b_{k,i}}\}$ 是交集为空的递减序列，引理 4.6.9 蕴含

\[
\lim \mathcal{L}^{n-1}(\operatorname{int}_A \cap H_{\varepsilon,b_{k,i}}) \le \lim \mathcal{H}^{n-1}(\partial_A E \cap H_{\varepsilon,b_{k,i}}) = 0
\]
对 $i = 1,...,n$ 成立。命题由对称性可得。$\square$

集合 $E = \mathbb{R}^n$ 和立方体 $C = [-k,k]^n$，$k = 1,2,...$，表明在命题 4.6.11 中，假设 $E \in \mathcal{P}(\mathbb{R}^n)$ 不能替换为更弱的假设 $\mathcal{P}(E) < \infty$。

## 4.7. 利普希茨同胚

我们证明有限周长集的利普同胚像仍是有限周长集。该证明并不平凡，依赖于拓扑论证。

**命题 4.7.1。** 设 $B \subset \mathbb{R}^n$ 为闭球，且 $\psi : B \to \mathbb{R}^n$ 为同胚。则 $\operatorname{int} \psi(B) = \psi(\operatorname{int} B)$。

证明。由 Jordan-Brouwer 分离定理 [69, 第 4 章，第 7 节，定理 15]，开集 $\mathbb{R}^n - \psi(\partial B)$ 有两个连通分支 $I$ 和 $E$，使得 $\partial I = \partial E = \psi(\partial B)$。由 Brouwer 区域不变性定理 [定理 16，同上]，连通集 $O = \psi(\operatorname{int} B)$ 是开的。由于 $O$ 连通且与 $\psi(\partial B)$ 不相交，集合 $O$ 包含于 $\mathbb{R}^n - \psi(\partial B)$ 的某个连通分支中，设为 $O \subset I$。假设存在 $z \in I \cap \partial O$，并找到 $\operatorname{int} B$ 中的序列 $\{x_i\}$，使得 $\lim \psi(x_i) = z$。取子列，可设 $\{x_i\}$ 收敛于 $x \in B$。则 $z = \psi(x)$，这是不可能的，因为 $z \notin O \cup \psi(\partial B)$。因此 $I \cap \partial O = \emptyset$，且 $O$ 同时是 $I$ 的相对开子集和相对闭子集。由于 $O \ne \emptyset$，我们推出 $O = I$。命题得证，因为 $\psi(B) = O \cup \psi(\partial B)$ 且 $\partial O = \psi(\partial B)$。$\square$

本节中，对 $r > 0$ 我们采用记号

\[
B_r = B(0,r) \quad \text{和} \quad U_r = U(0,r).
\]

**命题 4.7.2。** 设 $B \subset \mathbb{R}^n$ 为闭球，且 $\psi : B \to \mathbb{R}^n$ 为同胚。若 $K \subset \psi(\operatorname{int} B)$ 是紧集，且 $\phi : B \to \mathbb{R}^n$ 是连续映射，满足

\[
\sup_{x\in B} |\psi(x) - \phi(x)| < \operatorname{dist}[K, \psi(\partial B)],
\]
则 $K \subset \phi(\operatorname{int} B)$。

证明。若 $K$ 和 $\phi$ 如命题中所述，取 $0 < \delta < \operatorname{dist}[K, \psi(\partial B)]$，使得对每个 $x \in B$ 有 $|\psi(x) - \phi(x)| \le \delta$。给定 $y \in K$，我们证明存在 $x \in \operatorname{int} B$ 使得 $y = \phi(x)$。利用平移，可设 $y = 0$。命题 4.7.1 蕴含 $B_\delta \subset \psi(\operatorname{int} B)$。令 $\gamma := \phi \circ [\psi^{-1} \mid B_\delta]$，并注意

\[
|x - \gamma(x)| = |\psi[\psi^{-1}(x)] - \phi[\psi^{-1}(x)]| \le \delta
\]
对每个 $x \in B_\delta$ 成立。因此 $\theta : x \mapsto x - \gamma(x)$ 将 $B_\delta$ 映入自身。由 Brouwer 不动点定理 [69, 第 4 章，第 7 节，定理 5]，存在 $z \in B_\delta$ 使得 $\theta(z) = z$。因此 $y = 0 = \gamma(z) = \phi[\psi^{-1}(z)]$ 且 $\psi^{-1}(z) \in \operatorname{int} B$。$\square$

以下结果由 Z. Buczolich [11] 得到。然而，我们的证明遵循 [35, A.2.4 节] 中给出的证明。若 $A \subset \mathbb{R}^n$，则利普同胚 $\phi : A \to \mathbb{R}^n$ 具有到 $\operatorname{cl} A$ 的唯一连续延拓。该延拓仍是利普同胚，仍记为 $\phi$。

**定理 4.7.3。** 设 $C \subset \mathbb{R}^n$，$x \in \operatorname{cl} C$，且 $\phi : C \to \mathbb{R}^n$ 为利普同胚。若 $\Theta(C, x) = 0$，则 $\Theta[\phi(C), \phi(x)] = 0$。若 $C$ 可测且 $\Theta(C, x) = 1$，则 $\Theta[\phi(C), \phi(x)] = 1$；特别地，

\[
\partial_x \phi(C) = \phi(\partial_x C).
\]

**证明。** 若 $D = \phi(C)$，则 $\operatorname{cl} D = \phi(\operatorname{cl} C)$，且存在 $a, b \in \mathbb{R}_+$，使得

\[
a|u - v| \le |\phi(u) - \phi(v)| \le b|u - v|
\]
对所有 $u, v \in \operatorname{cl} C$ 成立。取 $x \in \operatorname{cl} C$，并令 $y = \phi(x)$。注意

\[
D \cap B(y, r) \subset \phi[C \cap B(x, r/a)]
\]
对每个 $r > 0$ 成立。因此 $\Theta(C, x) = 0$ 蕴含 $\Theta(D, y) = 0$，因为

\[
\limsup_{r \to 0} \frac{|D \cap B(y,r)|}{|B(y,r)|} \le \left(\frac{b}{a}\right)^n \limsup_{r \to 0} \frac{|C \cap B(x, r/a)|}{|B(x, r/a)|} = 0.
\]

证明的其余部分更为困难。利用平移，设 $x = y = 0$ 且 $\Theta(C, 0) = 1$。由命题 1.5.2，利普同胚 $\phi : \operatorname{cl} D \to \operatorname{cl} D$ 具有 Lipschitz 延拓 $\tilde{\phi} : \mathbb{R}^n \to \mathbb{R}^n$。将 $b$ 增大，不等式 $|\tilde{\phi}(u) - \tilde{\phi}(v)| \le b|u - v|$ 仍对所有 $u, v \in \mathbb{R}^n$ 成立。对 $r > 0$，定义

\[
\psi_r : x \mapsto r^{-1}\tilde{\phi}(rx) : \mathbb{R}^n \to \mathbb{R}^n,
\]
$C_r = r^{-1}C$，且 $D_r = r^{-1}D$。显然 $\psi_r(0) = 0$，$\psi_r(C_r) = D_r$，且

\[
a|u - v| \le |\psi_r(u) - \psi_r(v)| \quad \text{对所有 } u, v \in \operatorname{cl} C_r,
\]
\[
|\psi_r(u) - \psi_r(v)| \le b|u - v| \quad \text{对所有 } u, v \in \mathbb{R}^n. \qquad (*)
\]

**断言。** 若 $0 < c < a$，则 $\mathbb{R}_+$ 中每个收敛于零的序列 $\{r_k\}$ 都有一个子列 $\{s_k\}$，使得对 $k = 1, 2, \ldots$ 有 $B_c \subset \psi_{s_k}(B_1)$。

**证明。** 由 $\Theta(C, 0) = 1$ 和 $|C \cap B_r|/|B_r| = |C_r \cap B_1|/|B_1|$，我们得到

\[
\lim_{r \to 0} \frac{|C_r \cap B_1|}{|B_1|} = 1.
\]

$\mathbb{R}_+$ 中收敛于零的序列 $\{r_k\}$ 有一个子列 $\{s_k\}$，使得

$$
\frac{|C_{s_k} \cap B_1|}{|B_1|} > 1 - 2^{-k} \tag{**}
$$
对 $k = 1,2,\ldots$ 成立。由 $(**)$，Ascoli 定理 [61, 第 9 章，第 8 节] 表明 $\{\psi_{s_k}\}$ 有一个子列，仍记为 $\{\psi_{s_k}\}$，在 $B_1$ 上一致收敛到映射 $\psi : B_1 \to \mathbb{R}^n$，且满足

$$
\psi(0)=0 \quad \text{且} \quad |\psi(u)-\psi(v)| \le b|u-v| \tag{\dagger}
$$
对所有 $u,v \in B_1$ 成立。令 $E_j := \bigcap_{k=j}^{\infty} (C_{s_k} \cap B_1)$ 且 $E := \bigcup_{j=1}^{\infty} E_j$，由 $(*)$ 我们推出只要 $u,v \in E_j$ 且 $k \ge j$，就有 $a|u-v| \le |\psi_{s_k}(u)-\psi_{s_k}(v)|$。由于 $\{E_j\}$ 是递增序列，

$$
a|u-v| \le |\psi(u)-\psi(v)| \tag{\dagger\dagger}
$$
对所有 $u,v \in E$ 成立。注意

$$
B_1 - E = \bigcap_{j=1}^{\infty} (B_1 - E_j) = \bigcap_{j=1}^{\infty} \bigcup_{k=j}^{\infty} (B_1 - C_{s_k}).
$$

$C$ 的可测性和 $(**)$ 蕴含 $|B_1 - C_{s_k}| \le 2^{-k}|B_1|$，于是

$$
|B_1 - E| \le |B_1 - E_j| \le 2^{-j+1}|B_1|
$$
对 $j = 1,2,\ldots$ 成立。因此 $|B_1 - E| = 0$；特别地，$E$ 是 $B_1$ 的稠密子集。不等式 $(\dagger)$ 和 $(\dagger\dagger)$ 连同 $\psi$ 的连续性表明 $\psi : B_1 \to \mathbb{R}^n$ 是利普同胚。由命题 4.7.1，集合 $\psi(U_1)$ 是开的且 $\partial\psi(U_1) = \psi(\partial U_1)$。由于 $0 \in \psi(U_1)$ 且对每个 $z \in \partial B_1$ 有 $a = |a| \ge 0 \ge |\psi(z) - 0|$，我们看出 $B_c \subset U_a \subset \psi(U_1)$。由于 $\lim \psi_{s_k} = \psi$ 在 $B_1$ 上一致成立，取子列，仍记为 $\{\psi_{s_k}\}$，我们得到

$$
\sup_{z\in B_1} |\psi_{s_k}(z)-\psi(z)| < \operatorname{dist}(B_c, \psi(\partial B_1))
$$
对 $k = 1,2,\ldots$ 成立。断言由命题 4.7.2 得出。

回到主证明，选取 $0 < c < a$ 以及 $\mathbb{R}_+$ 中收敛于零的序列 $\{r_k\}$。根据断言，找到 $\{r_k\}$ 的子列 $\{s_k\}$。由于 $B_c$ 包含于每个 $\psi_{s_k}(B_1) = s_k^{-1} \tilde{\phi}(s_k B_1)$，存在包含关系

$$
B_{cs_k} \subset \tilde{\phi}(B_{s_k}) \subset \tilde{\phi}(B_{s_k}-C) \cup \tilde{\phi}(C) = \tilde{\phi}(B_{s_k}-C) \cup D.
$$

因此 $B_{cs_k} \subset \tilde{\phi}(B_{s_k}-C) \cup (D \cap B_{cs_k})$，从而

$$
1 \le \frac{|\tilde{\phi}(B_{s_k}-C)|}{|B_{cs_k}|} + \frac{|D \cap B_{cs_k}|}{|B_{cs_k}|}
$$


对 \(k = 1,2,\ldots\)。该不等式与

$$
\begin{aligned}
\lim \frac{|\tilde{\phi}(B_{s_k} - C)|}{|B_{cs_k}|} &\le \left(\frac{b}{c}\right)^n \lim \frac{|B_{s_k} - C|}{|B_{s_k}|} \\
&= \left(\frac{b}{c}\right)^n \lim \left[1 - \frac{|C \cap B_{s_k}|}{|B_{s_k}|}\right] = 0
\end{aligned}
$$

蕴含 \(\lim (|D \cap B_{cs_k}|/|B_{cs_k}|) = 1\)。由于序列 \(\{r_k\}\) 是任意的，故等式 \(\Theta(D,0) = 1\) 成立。\(\square\)

### 推论 4.7.4.

设 \(A \subset \mathbb{R}^n\)，并设 \(\phi : A \to \mathbb{R}^n\) 是一个利普希茨同胚。若 \(A\) 属于 \(\mathcal{P}(\mathbb{R}^n)\)，则 \(\phi(A)\) 也属于 \(\mathcal{P}(\mathbb{R}^n)\)，且

\[
\mathbf{P}[\phi(A)] \le (\operatorname{Lip}\phi)^{n-1}\mathbf{P}(A).
\]

若 \(A\) 属于 \(\mathcal{P}_{loc}(\mathbb{R}^n)\)，则 \(\phi(A)\) 也属于 \(\mathcal{P}_{loc}(\mathbb{R}^n)\)。

证明。对于 \(A \in \mathcal{P}(\mathbb{R}^n)\) 的结论可由定理 4.7.3 与不等式 (1.5.1) 得到。若 \(A \in \mathcal{P}_{loc}(\mathbb{R}^n)\)，取 \(x \in \operatorname{cl} A\) 并令 \(y = \phi(x)\)。对 \(r > 0\) 和 \(a = 1/\operatorname{Lip}(\phi^{-1})\)，定理 4.7.3 蕴含

\[
\partial_s \phi(A) \cap U(y,r) = \phi(\partial_s A) \cap U(y,r) \subset \phi[\partial_s A \cap U(x,r/a)].
\]

由不等式 (1.5.1)，

\[
\mathcal{H}^{n-1}[\partial_s \phi(A) \cap U(y,r)] \le (\operatorname{Lip}\phi)^{n-1}\mathcal{H}^{n-1}[\partial_s A \cap U(x,r/a)] < \infty.
\]

由于 \(r\) 任意，\(\phi(A)\) 属于 \(\mathcal{P}_{loc}(\mathbb{R}^n)\)。\(\square\)

# 第 5 章

# BV函数

本章我们介绍可测集周长的解析方法。我们定义 BV 函数和 BV 集，并建立其主要性质。重点在于 BV 函数 $\textbf{---}$ 与 BV 集的联系由余面积定理给出。Sobolev 不等式和 Poincaré 不等式直接在 BV 函数的框架内证明；并不预先假定它们对 \(C^\infty\) 函数成立。本章中 \(\Omega\) 表示 \(\mathbb{R}^n\) 的一个开子集。

## 5.1. 变差

**定义 5.1.1.** *设* $E \subset \mathbb{R}^n$ *使得* $E \cap \Omega$ *可测。$E$ *在* $\Omega$ *中的变差是广义实数*

$\sup \left\{ \int_\Omega \chi_E \, \mathrm{div} \, v(x) \, dx : v \in Lip_c(\Omega; \mathbb{R}^n)$ and $\|v\|_{L^\infty(\Omega; \mathbb{R}^n)} \leq 1 \right\}$,

*记为* $\mathbf{V}(E,\Omega)$。*若* $E$ *可测，则* $E$ *在* $\mathbb{R}^n$ *中的变差* $\mathbf{V}(E,\mathbb{R}^n)$ *称为* $E$ *的变差，记为* $\mathbf{V}(E)$。

* 可测集* $E \subset \Omega$ *称为*
    - (i) *在* $\Omega$ *中具有* *有界变差* *的集，或* $\Omega$ *中的* BV 集，*若*
    - $|E| + \mathbf{V}(E,\Omega) < \infty$,
    - (ii) *在* $\Omega$ *中具有* *局部有界变差* *的集，或* $\Omega$ *中的* 局部 BV 集，*若*
    - $\mathbf{V}(E,U) < \infty$ *对每个开集* $U \Subset \Omega$。
    - $\Omega$ 中所有 BV 集，或所有局部 BV 集的族，分别记为 $\boldsymbol{\mathbf{BV}}(\Omega)$，或 $\boldsymbol{\mathbf{BV}}_{\mathrm{loc}}(\Omega)$。显然 $\boldsymbol{\mathbf{BV}}(\Omega) \subset \boldsymbol{\mathbf{BV}}_{\mathrm{loc}}(\Omega)$。

**命题 5.1.2.** *若* $E \subset \Omega$ *是可测集，则*

$\mathbf{V}(E,\Omega) = \mathbf{V}(\Omega - E,\Omega)$.

**证明。** *选取* $v \in Lip_c(\Omega; \mathbb{R}^n)$，*并找到一个二进图形* $A \subset \Omega$ *包含 spt* $v$。*根据注 2.3.8，(1)，等式*

$\int_E \mathrm{div} \, v(x) \, dx + \int_{\Omega - E} \mathrm{div} \, v(x) \, dx = \int_\Omega \mathrm{div} \, v(x) \, dx = 0$

*可由定理 2.3.7 得到。若* $\|v\|_{L^\infty(\Omega;\mathbb{R}^n)} \le 1$，*则*

$$ \int_{\Omega\setminus E} \operatorname{div} [-v(x)]\,dx = \int_E \operatorname{div} v(x)\,dx \le \mathbf{V}(E,\Omega). $$

由 $v$ 的任意性，我们得到 $\mathbf{V}(\Omega-E,\Omega)\le \mathbf{V}(E,\Omega)$。反向不等式由对称性得到。□

若 $E\subset\mathbb{R}^n$ 使得 $E\cap\Omega$ 可测，则

$$ \mathbf{V}(E,\Omega)=\mathbf{V}(E\cap\Omega,\Omega)\le \mathbf{V}(E\cap\Omega). \tag{5.1.1} $$

鉴于等式 $\mathbf{V}(E,\Omega)=\mathbf{V}(E\cap\Omega,\Omega)$，只需在 $E$ 是 $\Omega$ 的可测子集时考虑 $\mathbf{V}(E,\Omega)$。

**命题 5.1.3.** $\mathcal{P}(\mathbb{R}^n)\subset \mathcal{BV}(\mathbb{R}^n)$ 且 $\mathcal{P}_{loc}(\mathbb{R}^n)\subset \mathcal{BV}_{loc}(\mathbb{R}^n)$。

**证明。** 注 4.6.8 蕴含第一个包含关系。设 $E\in\mathcal{P}_{loc}(\mathbb{R}^n)$，并选取开集 $U\Subset\mathbb{R}^n$。若 $V$ 是包含 $U$ 的图形的内部，则由命题 4.5.4，$E\cap V$ 属于 $\mathcal{P}(\mathbb{R}^n)$。因此

$$ \mathbf{V}(E,U)\le \mathbf{V}(E,V)\le \mathbf{V}(E\cap V)<\infty, $$

且 $E\in\mathcal{BV}_{loc}(\mathbb{R}^n)$。□

尽管变差 $\mathbf{V}(E,\Omega)$ 在此时没有明显的几何意义，但我们的目标是证明 $\mathbf{V}(E,\Omega)=\mathbf{P}(E,\Omega)$。由于在完全一般性下证明该等式需要大量努力，因此先考虑 $\Omega=\mathbb{R}^n$ 且 $E$ 是二进图形的情形是有益的。

**例 5.1.4.** 设 $A$ 是一个二进图形。若 $v\in Lip_c(\mathbb{R}^n;\mathbb{R}^n)$，则由定理 2.3.7，

$$ \int_A \operatorname{div} v(x)\,dx = \int_{\partial A} v\cdot \nu_A\,d\mathcal{H}^{n-1}\le \|v\|_{L^\infty(\mathbb{R}^n;\mathbb{R}^n)}\mathcal{H}^{n-1}(\partial A) $$

我们推出 $\mathbf{V}(A)\le \mathbf{P}(A)$。为得到反向不等式，取 $\varepsilon>0$，并在 $A$ 的每个 $(n-1)$ 维面 $A_i$ 中选取一个 $(n-1)$ 维胞腔 $C_i$，使得

- (i) $C_i$ 不与 $A$ 的任何 $(n-2)$ 维面相交，
- (ii) $\mathcal{H}^{n-1}(\partial A-\bigcup_i C_i)\le\varepsilon$。

法向量 $\nu_A$ 限制在 $C=\bigcup_i C_i$ 上是一个利普希茨向量场，它可以延拓为 $w\in Lip(\mathbb{R}^n;\mathbb{R}^n)$，使得 $\|w\|_{L^\infty(\mathbb{R}^n;\mathbb{R}^n)}\le 1$；参见定理 1.5.4。选取包含 $A$ 的开球 $U$，并构造函数 $\varphi\in Lip_c(\mathbb{R}^n)$，使得 $0\le\varphi\le1$ 且对每个 $x\in U$ 有 $\varphi(x)=1$。于是 $v:=\varphi w$ 属于 $Lip_c(\mathbb{R}^n;\mathbb{R}^n)$，$\|v\|_{L^\infty(\mathbb{R}^n;\mathbb{R}^n)}\le1$，且对每个 $x\in C$ 有 $v(x)=\nu_A(x)$。再次应用定理 2.3.7，我们得到

$$
\begin{aligned}
\mathbf{V}(A) &\ge \int_A \operatorname{div} v(x)\,dx = \int_{\partial A} v\cdot \nu_A\,d\mathcal H^{n-1}\\
&= \int_C |\nu_A|^2\,d\mathcal H^{n-1} + \int_{\partial A\setminus C} v\cdot \nu_A\,d\mathcal H^{n-1}\\
&\ge \mathcal H^{n-1}(C) - \mathcal H^{n-1}(\partial A\setminus C)\\
&\ge \mathcal H^{n-1}(\partial A) - 2\varepsilon = \mathbf P(A) - 2\varepsilon.
\end{aligned}
$$

不等式 \(\mathbf V(A)\ge \mathbf P(A)\) 由 \(\varepsilon\) 的任意性得到。

**例 5.1.5.** 假设 \(n=1\)。设 \(E\subset \mathbb R\) 是可测集，使得 \(|E|>0\) 且 \(|\mathbb R\setminus E|>0\)。由定理 4.4.2，存在 \(x\in \operatorname{int}_* E\) 和 \(y\in \operatorname{ext}_* E\)。不妨设 \(x<y\)。给定 \(0<\eta<1\)，取 \(0<\varepsilon<(y-x)/2\)，使得

$$
\frac{|E\cap B(x,\varepsilon)|}{|B(x,\varepsilon)|}\ge 1-\eta \quad\text{and}\quad \frac{|E\cap B(y,\varepsilon)|}{|B(y,\varepsilon)|}\le \eta.
$$

由公式定义的函数 \(\varphi:\mathbb R\to[0,1]\)

$$
\varphi(t):=
\begin{cases}
\frac12(t-x+\varepsilon) & \text{if } x-\varepsilon\le t\le x+\varepsilon,\\
\frac12(-t+y+\varepsilon) & \text{if } y-\varepsilon\le t\le y+\varepsilon,\\
1 & \text{if } x+\varepsilon<t<y-\varepsilon,\\
0 & \text{otherwise}
\end{cases}
$$

是利普希茨的且具有紧支集。由于

$$
\mathbf V(E)\ge \int_E \varphi'(t)\,dt = \frac{1}{2\varepsilon}|E\cap B(x,\varepsilon)| - \frac{1}{2\varepsilon}|E\cap B(y,\varepsilon)|\ge 1-2\eta,
$$

\(\eta\) 的任意性蕴含 \(\mathbf V(E)\ge 1\)。该下界估计不能改进。事实上，若 \(E=[0,\infty)\)，则由注 4.6.8，\(\mathbf V(E)\le \mathbf P(E)=1\)。

我们现在将变差的概念从可测集推广到局部可积函数。

**定义 5.1.6.** 函数 \(f\in L^1_{\operatorname{loc}}(\Omega)\) 在 \(\Omega\) 中的*变差*是广义实数

$$
\sup\left\{\int_\Omega f(x)\operatorname{div}v(x)\,dx : v\in \operatorname{Lip}_c(\Omega;\mathbb R^n) \text{ and } \|v\|_{L^\infty(\Omega;\mathbb R^n)}\le 1\right\},
$$

记为 \(\mathbf V(f,\Omega)\)。若 \(\Omega=\mathbb R^n\)，则 \(f\) 在 \(\mathbb R^n\) 中的变差 \(\mathbf V(f,\mathbb R^n)\) 称为 \(f\) 的*变差*，记为 \(\mathbf V(f)\)。

设 \(f\) 是定义在 \(\Omega\) 上的函数，并设 \(U\subset\Omega\) 是开集。若 \(f\lfloor U\) 属于 \(L^1_{\operatorname{loc}}(U)\)，我们定义

$$
\mathbf V(f,U):=\mathbf V(f\lfloor U,U).
$$

若 \(E\subset\mathbb R^n\) 使得 \(\Omega\cap E\) 可测，则

$$
\mathbf V(E,\Omega)=\mathbf V(\chi_E,\Omega).
$$





称函数 $f \in L_{\mathrm{loc}}^{1}(\Omega)$ 为

- 若
  $$\|f\|_{L^{1}(\Omega)} + \mathbf{V}(f, \Omega) < \infty,$$
  则称为 $\Omega$ 中的**有界变差**函数，或 $\Omega$ 中的 **BV 函数**；
- 若对每个开集 $U \Subset \Omega$ 都有 $\mathbf{V}(f, U) < \infty$，则称为 $\Omega$ 中的**局部有界变差**函数，或 $\Omega$ 中的**局部 BV 函数**。

$\Omega$ 中所有 BV 函数（或所有局部 BV 函数）构成的族分别记为 $BV(\Omega)$（或 $BV_{\mathrm{loc}}(\Omega)$）。注意 $BV(\Omega) \subset BV_{\mathrm{loc}}(\Omega)$，
$$\begin{array}{c} \mathbf{B V}(\Omega) = \{ E \subset \Omega : \chi_{E} \in BV(\Omega) \} , \\ \mathbf{B V}_{\mathrm{loc}}(\Omega) = \{ E \subset \Omega : \chi_{E} \in BV_{\mathrm{loc}}(\Omega) \} . \end{array}$$

对于 $f, g \in L^{1}_{\mathrm{loc}}(\Omega)$ 和 $c \in \mathbb{R}$，直接验证可知
$$\mathbf{V}(f + g, \Omega) \le \mathbf{V}(f, \Omega) + \mathbf{V}(g, \Omega) \quad \text{且} \quad \mathbf{V}(c f, \Omega) = |c|\mathbf{V}(f, \Omega).$$

由此可知 $BV(\Omega)$ 与 $BV_{\mathrm{loc}}(\Omega)$ 是线性空间，并且泛函 $f \mapsto \mathbf{V}(f, \Omega)$ 是 $BV(\Omega)$ 上的半范数。对于 $f \in L^{1}(\Omega)$，令
$$\|f\|_{BV(\Omega)} : = \|f\|_{L^{1}(\Omega)} + \mathbf{V}(f, \Omega) \tag{5.1.2}$$
并注意 $f \mapsto \|f\|_{BV(\Omega)}$ 是 $BV(\Omega)$ 上的范数。

### 命题 5.1.7.

设 $\{ f_k \}$ 是 $L^{1}_{\mathrm{loc}}(\Omega)$ 中的序列，且在 $L^{1}_{\mathrm{loc}}(\Omega)$ 中收敛于函数 $f \in L^{1}_{\mathrm{loc}}(\Omega)$。则
$$\mathbf{V}(f, \Omega) \le \liminf \mathbf{V}(f_k, \Omega).$$

**证明.** 若 $v \in C^{1}_{c}(\Omega; \mathbb{R}^{n})$ 且 $\|v\|_{L^{\infty}(\Omega; \mathbb{R}^{n})} \le 1$，则
$$\int_{\Omega} f(x) \operatorname{div} v(x) \, d x = \lim _{k} \int_{\Omega} f_{k}(x) \operatorname{div} v(x) \, d x \le \liminf \mathbf{V}\left(f_{k}, \Omega\right),$$
再由 $v$ 的任意性即得命题成立。$\square$

## 5.2. 磨光

所谓*磨光核*是指非负函数 $\eta \in C^{\infty}_{c}(\mathbb{R}^{n})$，使得
$$\int_{\mathbb{R}^{n}} \eta(x) \, d x = 1, \quad \operatorname{sp} \eta \subset B(0,1), \quad \text{且} \quad \eta(-x) = \eta(x)$$
对每个 $x \in \mathbb{R}^{n}$ 成立。对于 $0 < \varepsilon \le 1$，若 $\eta$ 是磨光核，则
$$\eta_{\varepsilon} : x \mapsto \varepsilon^{-n} \eta(\varepsilon^{-1} x) : \mathbb{R}^{n} \to \mathbb{R} .$$
也是磨光核。

### 例 5.2.1.

由公式
$$
\eta(x) := \begin{cases}
\gamma \exp(|x|^2 - 1)^{-1} & \text{若 } |x| < 1,\\
0 & \text{若 } |x| \ge 1,
\end{cases}
$$
定义函数 $\eta \in C_c^\infty(\mathbb{R}^n)$，其中 $\gamma > 0$ 使得 $\int_{B^n} \eta(x)\,dx = 1$。显然 $\eta$ 是磨光核，通常称为*标准磨光核*；参见 [29, 第4.2.1节]。

对于 $\Omega$ 和 $\varepsilon > 0$，我们定义开集
$$
\Omega_\varepsilon := \{ x \in \Omega : B(x,\varepsilon) \subset \Omega \}.
$$

给定 $f \in L^1_{\mathrm{loc}}(\Omega)$ 和磨光核 $\eta$，卷积
$$
\begin{aligned}
\eta_\varepsilon * f &: x \mapsto \int_\Omega \eta_\varepsilon(x-y) f(y)\,dy : \Omega_\varepsilon \to \mathbb{R},\\
(D\eta)_\varepsilon * f &: x \mapsto \int_\Omega (D\eta)_\varepsilon(x-y) f(y)\,dy : \Omega_\varepsilon \to \mathbb{R}^n
\end{aligned}
$$
是 $C^\infty$ 映射，且 $\eta_\varepsilon * f = f * \eta_\varepsilon$。若 $f \in L^1(\Omega)$，则其零延拓 $\bar f$ 属于 $L^1(\mathbb{R}^n)$，我们对所有 $x \in \mathbb{R}^n$ 定义 $\eta_\varepsilon * f : x \mapsto \eta_\varepsilon * \bar f(x)$。类似地，若映射 $\phi = (f_1,\ldots,f_m)$ 属于 $L^1_{\mathrm{loc}}(\Omega;\mathbb{R}^m)$，我们令
$$
\eta_\varepsilon * \phi := (\eta_\varepsilon * f_1, \ldots, \eta_\varepsilon * f_m).
$$

下一个引理在 [29, 第4.2.1节和第4.2.3节] 中证明。断言 (4) 中的等式 $\eta_\varepsilon * (Df) = (D\eta_\varepsilon) * f$ 由定理 2.3.9 和注记 2.3.10 得出。

### 引理 5.2.2.

设 $f \in L^1_{\mathrm{loc}}(\Omega)$，$\eta$ 为磨光核。若 $\varepsilon > 0$，则
- (1) $\|\eta_\varepsilon * f\|_{L^\infty(\Omega_\varepsilon)} \le \|f\|_{L^\infty(\Omega)}$，
- (2) 对每个开集 $U \subset \Omega_\varepsilon$，$\|\eta_\varepsilon * f\|_{L^1(\Omega_\varepsilon)} \le \|f\|_{L^1(B(x,\varepsilon))}$，
- (3) 对每个满足 $\operatorname{spt} g \subset \Omega_\varepsilon$ 的 $g \in L^1(\Omega)$，$\int_{\Omega_\varepsilon} \eta_\varepsilon * f\, g = \int_\Omega f\, \eta_\varepsilon * g$，
- (4) 当 $f \in \operatorname{Lip}_{\mathrm{loc}}(\Omega)$ 时，$D(\eta_\varepsilon * f) = \eta_\varepsilon * (Df) = (D\eta_\varepsilon) * f$。

设 $U \subset \Omega$。若 $\{\varepsilon_k\}$ 是 $\mathbb{R}_+$ 中的序列，满足 $\lim \varepsilon_k = 0$ 且对 $k = 1,2,\ldots$ 有 $U \subset \Omega_{\varepsilon_k}$，则
- (5) $\lim \|f - \eta_{\varepsilon_k} * f\|_{L^1(U)} = 0$，
- (6) 只要 $f \in C(\Omega)$，就有 $\lim \|f - \eta_{\varepsilon_k} * f\|_{L^\infty(U)} = 0$。

变差 $V(f,\Omega)$ 通常是借助属于 $C_c^1(\Omega;\mathbb{R}^n)$ 或 $C_c^\infty(\Omega;\mathbb{R}^n)$ 的向量场 $v$ 来定义的，而不是借助属于 $\operatorname{Lip}_c(\Omega;\mathbb{R}^n)$ 的向量场。利用磨光核，我们说明采用哪个空间并无差别。在我们的论述中，会根据手头任务的需要而使用 $\operatorname{Lip}_c(\Omega;\mathbb{R}^n)$、$C_c^1(\Omega;\mathbb{R}^n)$ 和 $C_c^\infty(\Omega;\mathbb{R}^n)$ 中的全部。

### 命题 5.2.3.

若 \(f \in L^1_{\mathrm{loc}}(\Omega)\)，则
\[
\mathbf{V}(f,\Omega)=\sup_{v}\int_{\Omega} f(x)\,\mathrm{div}\,v(x)\,dx
\]
其中 \(v\in C_c^{\infty}(\Omega;\mathbb{R}^n)\) 且 \(\|v\|_{L^{\infty}(\Omega;\mathbb{R}^n)}\le 1\)。

**证明.** 记 \(I\) 为待证等式的右端，并假设 \(I<\mathbf{V}(f,\Omega)\)。则存在 \(v\in \mathrm{Lip}_c(\Omega;\mathbb{R}^n)\)，满足 \(\|v\|_{L^{\infty}(\Omega;\mathbb{R}^n)}\le 1\) 且
\[
I<\int_{\Omega} f(x)\,\mathrm{div}\,v(x)\,dx.
\]
选取磨光核 \(\eta\) 和 \(\varepsilon>0\)，使得 \(B(\operatorname{spt} v,\varepsilon)\subset\Omega\)。若对 \(k\in\mathbb{N}\) 令 \(v_k:=\eta_{\varepsilon/k}*v\)，则 \(v_k\in C_c^{\infty}(\Omega;\mathbb{R}^n)\)，\(\|v_k\|_{L^{\infty}(\Omega;\mathbb{R}^n)}\le 1\)，\(\mathrm{div}\,v_k=\eta_{\varepsilon/k}*\mathrm{div}\,v\)，且
\[
\|\mathrm{div}\,v_k\|_{L^{\infty}(\Omega)}\le \|\mathrm{div}\,v\|_{L^{\infty}(\Omega)}\le n\,\mathrm{Lip}\,v,
\]
\[
\lim_{k\to\infty}\|\mathrm{div}\,v_k-\mathrm{div}\,v\|_{L^1(\Omega)}=0.
\]
因此 \(\{v_k\}\) 存在子列 \(\{v_{k_j}\}\)，使得对几乎所有 \(x\in\Omega\) 有 \(\lim \mathrm{div}\,v_{k_j}(x)=\mathrm{div}\,v(x)\)。控制收敛定理给出矛盾：
\[
\int_{\Omega} f(x)\,\mathrm{div}\,v(x)\,dx=\lim_{j\to\infty}\int_{\Omega} f(x)\,\mathrm{div}\,v_{k_j}(x)\,dx\le I.
\]
不等式 \(I\le \mathbf{V}(f,\Omega)\) 由 \(C_c^{\infty}(\Omega;\mathbb{R}^n)\subset \mathrm{Lip}_c(\Omega;\mathbb{R}^n)\) 得出。\(\square\)

### 注记 5.2.4.

由于 \(C_c^{\infty}(\Omega;\mathbb{R}^n)\subset C_c^1(\Omega;\mathbb{R}^n)\subset \mathrm{Lip}_c(\Omega;\mathbb{R}^n)\)，当把命题 5.2.3 中的 \(C_c^{\infty}(\Omega;\mathbb{R}^n)\) 替换为 \(C_c^1(\Omega;\mathbb{R}^n)\) 时，命题依然成立。

### 例 5.2.5.

采用与例 5.1.4 中类似的论证，我们证明对每个球 \(B\) 都有 \(\mathbf{V}(B)=\mathbf{P}(B)\)。只需考虑球 \(B:=B(0,r)\)。由命题 2.1.4，对每个 \(v\in C_c^{\infty}(\mathbb{R}^n;\mathbb{R}^n)\)，
\[
\int_B \mathrm{div}\,v(x)\,dx=\int_{\partial B} v\cdot \nu_B\,d\mathcal{H}^{n-1}\le \|v\|_{L^{\infty}(\mathbb{R}^n;\mathbb{R}^n)}\,\mathcal{H}^{n-1}(\partial B).
\]
因此 \(\mathbf{V}(B)\le \mathbf{P}(B)\)。为证反向不等式，令 \(A:=B(r+\varepsilon,0)-B(0,r-\varepsilon)\)，并令 \(\varphi:=\eta_{\varepsilon}*\chi_A\)，其中 \(\eta\) 是磨光核且 \(0<\varepsilon<r/2\)。公式
\[
w(x):=
\begin{cases}
\varphi(x)|x|^{-1}x & \text{若 } x\in\mathbb{R}^n-\{0\},\\
0 & \text{若 } x=0
\end{cases}
\]
定义了 \(w\in C_c^{\infty}(\mathbb{R}^n;\mathbb{R}^n)\)，使得 \(\|w\|_{L^{\infty}(\mathbb{R}^n;\mathbb{R}^n)}\le 1\) 且 \(w|\partial B=\nu_B\)。于是再次应用命题 2.1.4 可得
\[
\mathbf{V}(B)\ge \int_B \mathrm{div}\,w(x)\,dx=\int_{\partial B} w\cdot \nu_B\,d\mathcal{H}^{n-1}=\mathbf{P}(B).
\]

### 例 5.2.6（卡瓦列里与瑞士奶酪）.

假设 \(n\ge 2\)，并在闭球 \(B\subset\mathbb{R}^n\) 中选取一个可数稠密集 \(D\)。递归地选取 \(x_i\in D\) 和 \(r_i>0\)，使得球 \(B_i:=B(x_i,r_i)\) 互不相交，\(C:=\bigcup_{i=1}^{\infty}B_i\) 是 \(B\) 的稠密子集，且 \(|C|<|B|\)。根据例 5.2.5 和命题 5.1.7，
\[
\mathbf{V}(C)\le \liminf_{k\to\infty}\mathbf{V}\left(\bigcup_{i=1}^{k}B_i\right)\le \sum_{i=1}^{\infty}\mathbf{V}(B_i)<\infty.
\]


因此 $C$ 是 BV 集，$S:=B-E$ 也是。此外 $|S|>0$。通俗地说，集合 $C$ 和 $S$ 分别称为“鱼子酱”和“瑞士奶酪”。更复杂的 BV 集可以通过将更小的鱼子酱球放入瑞士奶酪的每个孔中，然后将每个新的鱼子酱球变成瑞士奶酪，依此类推得到。将第 $k$ 个瑞士奶酪记为 $S_k$，只要奶酪孔和鱼子酱球的直径足够小，并集 $\bigcup_{k=1}^\infty S_k$ 仍是 BV 集。

## 5.3. 向量值测度

进一步对 BV 函数的研究依赖于取值于 $\mathbb R^n$ 的测度。本节定义这样的测度，并建立它们的基本性质。

本节始终固定 $\Omega$，并用 $\mathcal B$ 表示所有 Borel 集 $B\subset\Omega$ 的族。$B\in\mathcal B$ 的一个划分是可数不交族 $\mathcal C\subset\mathcal B$，其并等于 $B$。$\mathbb R^m$ 值测度（若需强调，则在 $\Omega$ 中）是映射 $\nu:\mathcal B\to\mathbb R^m$，使得

$$\nu(B)=\sum\{\nu(C): C\in \mathcal C\}$$

对每个 $B\in\mathcal B$ 和 $B$ 的每个划分 $\mathcal C$ 成立。$\mathbb R$ 值测度称为符号测度。映射 $\nu=(\nu_1,\ldots,\nu_m)$ 从 $\mathcal B$ 到 $\mathbb R^m$ 是 $\mathbb R^m$ 值测度当且仅当每个分量 $\nu_i$ 是符号测度。

**例 5.3.1.** 设 $\mu$ 是 Radon 测度。若 $h=(h_1,\ldots,h_m)$ 属于 $L^1_{\mathrm{loc}}(\Omega,\mu;\mathbb R^m)$，则映射 $\mu\llcorner h : B \mapsto \left(\int_B h_1\,d\mu,\ldots,\int_B h_m\,d\mu\right):\mathcal B\to\mathbb R^m$ 是 $\mathbb R^m$ 值测度。下面的命题 5.3.9 表明每个 $\mathbb R^m$ 值测度都具有这种形式。

**引理 5.3.2.** 非负符号测度 $\nu$ 有唯一扩张为 Radon 测度 $\mu$。

**证明。** 由于 $\Omega$ 的所有紧子集都属于 $\mathcal B$，定理 1.3.1 表明至多存在一个 Radon 测度 $\mu$ 使得 $\mu\llcorner B=\nu$。剩下要证明存在性。对每个 $E\subset\Omega$，定义

$$\mu(E):=\inf_{\mathcal A}\sum\{\nu(A): A\in\mathcal A\}$$

其中 $\mathcal A\subset\mathcal B$ 是 $E$ 的可数覆盖。我们首先证明 $\mu:E\mapsto\mu(E)$ 是测度。由于 $\nu$ 是实值的，

$$\nu(\emptyset)=\nu(\emptyset\cup\emptyset)=\nu(\emptyset)+\nu(\emptyset)$$

给出 $\nu(\emptyset)=0$，因此 $\mu(\emptyset)=0$。设 $E\subset\bigcup_{i=1}^\infty E_i\subset\Omega$，并假设对每个 $i\in\mathbb{N}$ 有 $\mu(E_i)<\infty$。取 $\varepsilon>0$，并选取 $B_{i,j}\in\mathfrak{B}$，使得 $E_i\subset\bigcup_{j=1}^\infty B_{i,j}$ 且

$$\sum_{j=1}^\infty \nu(B_{i,j}) < \mu(E_i) + \varepsilon 2^{-i}$$

对 $i=1,2,\ldots$ 成立。由 $E\subset\bigcup_{i,j=1}^\infty B_{i,j}$，我们得到

$$\mu(E)\le\sum_{i,j=1}^\infty\nu(B_{i,j})=\sum_{i=1}^\infty\sum_{j=1}^\infty\nu(B_{i,j})<\sum_{i=1}^\infty\mu(E_i)+\varepsilon.$$

$\varepsilon$ 的任意性蕴含 $\mu(E)\le\sum_{i=1}^\infty\mu(E_i)$，并且当某个或多个 $i\in\mathbb{N}$ 有 $\mu(E_i)=\infty$ 时，该不等式显然成立。

若 $A,B\subset\Omega$ 且 $\operatorname{dist}(A,B)>0$，则可找到不交开集 $U,V\subset\Omega$，使得 $A\subset U$ 且 $B\subset V$。给定 $\varepsilon>0$，存在 $\mathfrak{B}$ 中的序列 $\{C_i\}$，使得 $A\cup B\subset\bigcup_{i=1}^\infty C_i$ 且

$$\begin{aligned}\mu(A\cup B)+\varepsilon &> \sum_{i=1}^\infty \nu(C_i) \ge \sum_{i=1}^\infty \nu[C_i\cap(U\cup V)]\\ &= \sum_{i=1}^\infty \nu(C_i\cap U)+\sum_{i=1}^\infty \nu(C_i\cap V)\\ &\ge \mu(A)+\mu(B).\end{aligned}$$

由此可知 $\mu$ 是度量测度，从而是 Borel 测度。

给定 $E\subset\Omega$ 且 $\mu(E)<\infty$，存在 $\mathfrak{B}$ 中的序列 $\{B_{j,k}\}$，使得 $E\subset\bigcup_{j=1}^\infty B_{j,k}$ 且 $\sum_{j=1}^\infty\nu(B_{j,k})<\mu(E)+1/k$。集合 $B=\bigcap_{k=1}^\infty\bigcup_{j=1}^\infty B_{j,k}$ 是 Borel 集，$E\subset B\subset\bigcup_{j=1}^\infty B_{j,k}$，且

$$\mu(E)\le\mu(B)\le\sum_{j=1}^\infty\nu(B_{j,k})<\mu(E)+1/k$$

对 $k=1,2,\ldots$ 成立。这表明 $\mu$ 是 Borel 正则的。由于 $\mu\llcorner\mathfrak{B}=\nu$，我们得出 $\mu$ 是 Radon 测度。$\square$

**约定 5.3.3.** 鉴于引理 5.3.2，我们默认将 $\Omega$ 中的非负符号测度与其在 $\Omega$ 中唯一扩张的 Radon 测度等同，并用同一符号表示两者。

**推论 5.3.4.** 若 $\mu$ 是 $\Omega$ 中的 Radon 测度，则对每个 $\mu$ 可测集 $A\subset\Omega$，$\mu\llcorner A$ 也是 Radon 测度，且 $\mu\llcorner A=\mu\llcorner X_A$。

**证明。** 存在 $\mu$ 可测集的递增序列 $\{A_k\}$，使得 $A=\bigcup_{k=1}^\infty A_k$ 且对所有 $k\in\mathbb{N}$ 有 $\mu(A_k)<\infty$。由定理 1.3.1，每个 $\mu\llcorner A_k$ 是 Radon 测度。给定 $E\subset\Omega$，存在 Borel 集 $B_k\subset\Omega$，使得 $E \subset B_k$ 且 $(\mu \llcorner A_k)(E) = (\mu \llcorner A_k)(B_k)$。交集 $B = \bigcap_{k \in \mathbb{N}} B_k$ 是包含 $E$ 的 Borel 集，且

$$(\mu \llcorner A)(E) = \lim(\mu \llcorner A_k)(E) = \lim(\mu \llcorner A_k)(B) = \lim(\mu \llcorner A)(B).$$

由于对每个紧集 $K \subset \Omega$ 有 $(\mu \llcorner A)(K) < \infty$，前一等式蕴含 $\mu \llcorner A$ 是 Radon 测度。该推论由引理 5.3.2 得出，因为对每个 $C \in \mathfrak{B}$，

$$(\mu \llcorner A)(C) = \int_C \chi_A \,d\mu = (\mu \llcorner \chi_A)(C). \square$$

**引理 5.3.5.** 设 $\{x_1, \dots, x_p\} \subset \mathbb{R}^m$。存在集合 $C \subset \mathbb{R}^m$ 和常数 $\beta = \beta(m) > 0$，使得

$$\left|\sum_{x_j \in C} x_j\right| \ge \beta \sum_{j=1}^{p} |x_j|.$$

**证明。** 对 $y \in S^{m-1}$ 和 $B_y = B(y, 1/2)$，用 $C_y$ 表示 $\mathbb{R}^m$ 中所有满足顶点位于原点且 $B_y \subset C$ 的闭锥 $C$ 的交集。$C_y$ 的轴是从原点发出并经过 $y$ 的射线。用 $\pi$ 表示从 $C_y$ 到其轴的正交投影，并注意到对每个 $z \in C_y$ 有 $|z| \le 2|\pi(z)|$。因此

$$\sum_{i=1}^{k} |z_i| \le \sum_{i=1}^{k} |\pi(z_i)| = 2\left|\sum_{i=1}^{k} \pi(z_i)\right| = 2\left|\pi\left(\sum_{i=1}^{k} z_i\right)\right| \le 2\left|\sum_{i=1}^{k} z_i\right|$$

对每个集合 $\{z_1, \dots, z_k\} \subset C_y$ 成立。由于 $S^{m-1}$ 是紧的，存在 $S^{m-1}$ 中的点 $y_1, \dots, y_q$，使得 $S^{m-1} \subset \bigcup_{i=1}^{q} B_{y_i}$，从而 $\mathbb{R}^m = \bigcup_{i=1}^{q} C_{y_i}$。存在 $C = C_{y_1}$，使得

$$\left|\sum_{x_j \in C} x_j\right| \ge \frac{1}{2} \sum_{x_j \in C} |x_j| \ge \frac{1}{2} \cdot \frac{1}{q} \sum_{j=1}^{p} |x_j|. \square$$

设 $\nu$ 是 $\mathbb{R}^m$ 值测度。对 $B \in \mathfrak{B}$，定义

$$\|\nu\|(B) := \sup_{\mathcal{E}} \sum \{\|\nu(C)\| : C \in \mathcal{E}\} \quad (5.3.1)$$

其中 $\mathcal{E}$ 是 $B$ 的一个划分。

**命题 5.3.6.** 若 $\nu$ 是 $\mathbb{R}^m$ 值测度，则

$$\|\nu\| : B \mapsto \|\nu\|(B) : \mathfrak{B} \to \mathbb{R}$$

是非负符号测度，称为 $\nu$ 的**变差**。

## 5. BV 函数

**证明。** 设 $B \in \mathbf{B}$ 是 $\mathbf{B}$ 中由不交集合组成的序列 $\{B_i\}$ 的并。若 $\mathfrak{C}$ 是 $B$ 的一个划分，则 $\{B_i \cap C : C \in \mathfrak{C}\}$ 是 $B_i$ 的一个划分，且 $\{B_i \cap C : i = 1, 2, \dots\}$ 是 $C \in \mathfrak{C}$ 的一个划分。因此

$$\begin{aligned}\sum_{C \in \mathfrak{C}} |\nu(C)| &= \sum_{C \in \mathfrak{C}} \left| \sum_{i=1}^{\infty} \nu(B_i \cap C) \right| \le \sum_{C \in \mathfrak{C}} \sum_{i=1}^{\infty} |\nu(B_i \cap C)| \\&= \sum_{i=1}^{\infty} \sum_{C \in \mathfrak{C}} |\nu(B_i \cap C)| \le \sum_{i=1}^{\infty} \|\nu\|(B_i),\end{aligned}$$

从而 $\|\nu\|(B) \le \sum_{i=1}^{\infty} \|\nu\|(B_i)$。接下来选取 $B_i$ 的一个划分 $\mathfrak{C}_i$，并注意到 $\mathfrak{C} = \bigcup_{i=1}^{\infty} \mathfrak{C}_i$ 是 $B$ 的一个划分。因此

$$\sum_{i=1}^{\infty} \sum_{C \in \mathfrak{C}_i} |\nu(C)| \le \|\nu\|(B).$$

由该不等式容易推出 $\sum_{i=1}^{\infty} \|\nu\|(B_i) \le \|\nu\|(B)$。

剩下要证明对每个 $B \in \mathbf{B}$ 有 $\|\nu\|(B) < \infty$。为导出矛盾，假设存在 $B \in \mathbf{B}$ 使得 $\|\nu\|(B) = \infty$。设 $\{C_j\}$ 是 $B$ 的一个划分，使得

$$\left|\sum_{j=1}^{p} \nu(C_j) \right| > \frac{1}{\beta} \left(1 + |\nu(B)| \right)$$

其中 $\beta$ 是引理 5.3.5 中的常数。经过适当重排后，

$$\left| \nu \left( \bigcup_{j=1}^{q} C_j \right) \right| = \left| \sum_{j=1}^{q} \nu(C_j) \right| \ge \beta \sum_{j=1}^{q} |\nu(C_j)| > 1 + |\nu(B)|$$

对某个正整数 $q \le p$ 成立；见引理 5.3.5。令 $C = \bigcup_{j=1}^{q} C_j$，我们得到 $C \subset B,\ \nu(C) > 1$，且

$$|\nu(B - C)| = |\nu(B) - \nu(C)| \ge |\nu(C)| - |\nu(B)| > 1.$$

由于 $\|\nu\|(B) = \infty$，要么 $\|\nu\|(C) = \infty$，要么 $\|\nu\|(B - C) = \infty$。因此存在 $B$ 的不交 Borel 子集 $B_1$ 和 $C_1$，使得

$$\|\nu\|(B_1) = \infty \quad \text{and} \quad |\nu(C_1)| > 1.$$

将 $B$ 替换为 $B_1$，可找到 $B_1$ 的不交 Borel 子集 $B_2$ 和 $C_2$，使得

$$\|\nu\|(B_2) = \infty \quad \text{and} \quad |\nu(C_2)| > 1.$$

递归进行，我们得到 $\mathbf{B}$ 中的序列 $\{C_j\}$，它由 $B$ 的不交子集组成，且对 $j = 1, 2, \dots$ 有 $|\nu(C_j)| > 1$。因此 $\sum_{j=1}^{\infty} \nu(C_j)$ 不收敛。由于 $\bigcup_{j=1}^{\infty} C_j$ 属于 $\mathbf{B}$，这是矛盾的。

若 $\nu$ 是 $\Omega$ 中的符号测度，则

$$\nu_+ := \frac{1}{2}(|\nu| + \nu) \quad \text{and} \quad \nu_- = \frac{1}{2}(|\nu| - \nu) \tag{5.3.2}$$

是非负符号测度。它们分别被称为 $\nu$ 的*正部*和*负部*，等式 $\nu = \nu_+ - \nu_-$ 被称为 $\nu$ 的*约当分解*。

**命题 5.3.7.** 设 $\mu$ 是一个 Radon 测度，且 $\nu = \mu\llcorner h$，其中 $h \in L^1_{\mathrm{loc}}(\Omega, \mu; \mathbb{R}^m)$。那么 $\|\nu\| = \mu\llcorner |h|$。

**证明.** 如果 $\{A_i\}$ 是 $A \in \mathcal{B}$ 的一个划分，则

$$\|\nu\|(A) \le \sum_{i=1}^{\infty} \left|\int_{A_i} h\,d\mu\right| \le \sum_{i=1}^{\infty} \int_{A_i} |h|\,d\mu = \int_A |h|\,d\mu = (\mu\llcorner |h|)(A).$$

对于反向不等式，我们固定 $B \in \mathcal{B}$ 并考虑两种情况。

*情况 1.* 假设 $h(\Omega) = \{y_1, y_2, \ldots\}$，注意到集合

$$B_i = \{x \in B : h(x) = y_i\}, \quad i = 1,2,\ldots,$$

构成了 $B$ 的一个划分。因此

$$\|\nu\|(B) \ge \sum_{i=1}^{\infty} |\nu(B_i)| = \sum_{i=1}^{\infty} \left|\int_{B_i} h\,d\mu\right| = \sum_{i=1}^{\infty} |y_i|\,\mu(B_i) = \int_B |h|\,d\mu.$$

*情况 2.* 对于任意的 $h \in L^1_{\mathrm{loc}}(\Omega, \mu; \mathbb{R}^m)$，选取 $\varepsilon > 0$ 并构造一个具有可数个取值的映射 $f \in L^1_{\mathrm{loc}}(\Omega, \mu; \mathbb{R}^m)$，使得对所有 $x \in \Omega$ 有 $|h(x) - f(x)| < \varepsilon$。注意，通过平移半开立方体 $[0, \varepsilon/\sqrt{m})^m$ 得到的 $\mathbb{R}^m$ 中的网格有助于构造 $f$。定义一个取值于 $\mathbb{R}^m$ 的测度 $\lambda := \mu\llcorner f$，并找到 $B$ 的一个划分 $\{C_i\}$ 满足不等式 $\sum_{i=1}^{\infty} |\lambda(C_i)| > \|\lambda\|(B) - \varepsilon$。由于

$$\left|\sum_{i=1}^{\infty} |\nu(C_i)| - \sum_{i=1}^{\infty} |\lambda(C_i)|\right| \le \sum_{i=1}^{\infty} |\nu(C_i) - \lambda(C_i)| \le \sum_{i=1}^{\infty} \int_{C_i} |h - f|\,d\mu < \varepsilon\,\mu(B),$$

应用情况 1，我们得到

$$\|\nu\|(B) \ge \sum_{i=1}^{\infty} |\nu(C_i)| > \sum_{i=1}^{\infty} |\lambda(C_i)| - \varepsilon\,\mu(B) > \|\lambda\|(B) - \varepsilon[1 + \mu(B)] \ge \int_B |f|\,d\mu - \varepsilon[1 + \mu(B)] > \int_B |h|\,d\mu - \varepsilon[1 + 2\mu(B)].$$

由 $\varepsilon$ 的任意性，所需的不等式得证。 $\square$

**命题 5.3.8.** 设 $\mu$ 是一个 Radon 测度，且 $h \in L^1_{\mathrm{loc}}(\Omega, \mu; \mathbb{R}^m)$。如果 $C \subset \mathbb{R}^m$ 是一个闭集，且平均值

$$
(h)_{B,\mu} := \frac{1}{\mu(B)} \int_B h \, d\mu
$$

属于 $C$，对于每个满足 $\mu(B)>0$ 的 Borel 集 $B \subset \Omega$，那么 $h(x)$ 属于 $C$，对于 $\mu$ 几乎处处 $x \in \Omega$ 成立。

**证明.** 存在 $\mathcal{B}$ 中的可数序列 $\{B_i\}$ 和 $\mathbb{R}^m$ 中闭球的可数序列 $\{B(y_j,r_j)\}$，使得 $\Omega = \bigcup_{i=1}^\infty B_i$ 且 $\mathbb{R}^m - C = \bigcup_{j=1}^\infty B(y_j,r_j)$。反设集合

$$
\{x \in \Omega : h(x) \in \mathbb{R}^m - C\} = \bigcup_{i,j=1}^\infty \{x \in B_i : h(x) \in B(y_j,r_j)\}
$$

不是 $\mu$ 零集。这意味着存在 $B \in \mathcal{B}$ 使得 $\mu(B)>0$，且存在 $B(y,r) \subset \mathbb{R}^m - C$，使得对每个 $x \in B$，$h(x) \in B(y,r)$。由于

$$
|(h)_{B,\mu} - y| = \frac{1}{\mu(B)} \left| \int_B [h(x)-y] \, d\mu(x) \right|
$$

$$
\le \frac{1}{\mu(B)} \int_B |h(x)-y| \, d\mu(x) \le r,
$$

我们看到 $(h)_{B,\mu}$ 属于 $B(y,r) \subset \mathbb{R}^m - C$，矛盾。 $\square$

**命题 5.3.9.** 设 $\nu$ 是一个取值于 $\mathbb{R}^m$ 的测度。在 $\|\nu\|$ 等价的意义下，存在唯一的 $s \in L^1_{\mathrm{loc}}(\Omega, \|\nu\|; \mathbb{R}^m)$ 使得 $\nu = \|\nu\| \perp s$。此外，$|s(x)| = 1$，对于 $\|\nu\|$ 几乎处处 $x \in \Omega$ 成立。

**证明.** 如果 $\nu = (\nu_1,\ldots,\nu_m)$，则 $(\nu_i)_\pm \le \|\nu_i\| \le \|\nu\|$；参见 (5.3.2)。根据 Radon-Nikodym 定理（29, Section 1.6.2, Theorem 2），存在函数 $s_{i,\pm} \in L^1_{\mathrm{loc}}(\Omega, \|\nu\|)$，使得对每个 $B \in \mathcal{B}$，

$$
\nu_i(B) = (\nu_i)_+(B) - (\nu_i)_-(B) = \int_B s_{i,+} \, d\|\nu\| - \int_B s_{i,-} \, d\|\nu\|;
$$

参见约定 5.3.3。如果 $s_i = s_{i,+} - s_{i,-}$，那么 $s = (s_1,\ldots,s_m)$ 属于 $L^1_{\mathrm{loc}}(\Omega, \|\nu\|; \mathbb{R}^m)$ 且 $\nu = \|\nu\| \perp s$。

为了证明唯一性，假设 $\nu = \|\nu\| \perp h$，其中 $h = (h_1,\ldots,h_m)$ 是 $L^1_{\mathrm{loc}}(\Omega, \|\nu\|; \mathbb{R}^m)$ 中的映射。那么 $\int_B (s_i - h_i) \, d\|\nu\| = 0$，其中 $i=1,\ldots,m$ 且 $B \in \mathcal{B}$。由此可得 $h_i$ 与 $s_i$ 在 $\|\nu\|$ 意义下等价，其中 $i=1,\ldots,m$。

设 $B \in \mathcal{B}$ 且 $N_k = \{x \in B : |s(x)| \le \frac{k-1}{k}\}$ 对所有 $k \in \mathbb{N}$ 成立。如果 $\{C_i\}$ 是 $N_k$ 的一个划分，则

$$
\sum_{i=1}^\infty |\nu(C_i)| = \sum_{i=1}^\infty \left| \int_{C_i} s \, d\|\nu\| \right| \le \sum_{i=1}^\infty \int_{C_i} |s| \, d\|\nu\|
$$

$$
\le \sum_{i=1}^\infty \frac{k-1}{k} \|\nu\|(C_i) = \frac{k-1}{k} \|\nu\|(N_k)
$$

因此 $\|\nu\|(N_k) \le \frac{k-1}{k}\|\nu\|(N_k)$。从而 $N_k$ 是 $\|\nu\|$ 零集，$\bigcup_{k=1}^{\infty}N_k$（即 $\{x \in B: |s(x)| < 1\}$）也是 $\|\nu\|$ 零集。由于 $\Omega$ 是可数多个集合 $B \in \mathcal{B}$ 的并，我们看到 $|s(x)| \ge 1$，对于 $\|\nu\|$ 几乎处处 $x \in \Omega$ 成立。另一方面，如果 $B \in \mathcal{B}$ 且 $\|\nu\|(B) > 0$，则

$$
\left|(s)_{B,\|\nu\|}\right| = \left| \frac{1}{\|\nu\|(B)}\int_B s\,d\|\nu\| \right| = \frac{\|\nu\|(B)}{\|\nu\|(B)} \le 1.
$$

根据命题 5.3.8，$|s(x)| \le 1$，对于 $\|\nu\|$ 几乎处处 $x \in \Omega$ 成立。 $\Box$

## 5.3. 向量值测度

设 $\nu$ 是一个取值于 $\mathbb{R}^{m}$ 的测度。等式

$$\nu = \|\nu\|\,\!\!\!\perp\,\!\!\! s$$

(5.3.3)

其在命题 5.3.9 中已确立存在性，被称为 $\nu$ 的**极分解**。由于 $\|\nu\|$ 是 $\Omega$ 中的 Radon 测度，我们可以假设 $s$ 是一个 Borel 映射。利用极分解，我们定义

$$\nu \cdot d\nu := \int_B \nu \cdot s\,d\mu$$

(5.3.4)

其中 $\nu \in L^{\infty}(\Omega, \mu; \mathbb{R}^{m})$ 且 $B \in \mathcal{B}$。

**注 5.3.10.** 设 $\nu = \|\nu\|\,\!\!\!\perp\,\!\!\! s$ 是符号测度 $\nu$ 的极分解。根据命题 5.3.9，$|s(x)| = 1$，对于 $\|\nu\|$ 几乎处处 $x \in \Omega$ 成立，

$$\nu \pm \frac{1}{2}\|\nu\|\,\!\!\!\perp\,\!\!\!(1 \pm s) = \frac{1}{2}\|\nu\|\,\!\!\!\perp\,\!\!\!(|s| \pm s) = \|\nu\|\,\!\!\!\perp\,\!\!\! s^{\pm}.$$

**命题 5.3.11.** 设 $\nu$ 是一个取值于 $\mathbb{R}^{m}$ 的测度。如果对每个 $\nu \in C^{\infty}_c(\Omega; \mathbb{R}^{m})$，$\int_\Omega \nu \cdot d\nu = 0$，则 $\nu \equiv 0$。

**证明.** 设 $\nu = \mu\,\!\!\!\perp\,\!\!\! s$ 是 $\nu$ 的极分解。如果 $\nu$ 属于 $C_c(\Omega; \mathbb{R}^{m})$，通过磨光构造 $C^{\infty}_c(\Omega; \mathbb{R}^{m})$ 中的序列 $\{\nu_j\}$，使得 $\lim \|\nu - \nu_j\|_{L^{\infty}(\Omega; \mathbb{R}^{m})} = 0$ 且 spt $\nu_j \subset C$，其中 $C \subset \Omega$ 是一个紧集，$j = 1,2,\dots$。根据我们的假设，

$$\left| \int_\Omega \nu \cdot s\,d\mu \right| = \left| \int_\Omega (\nu - \nu_j) \cdot s\,d\mu \right| \le \|\nu - \nu_j\|_{L^{\infty}(\Omega; \mathbb{R}^{m})}\mu(C)$$

因此 $\int_\Omega \nu \cdot s\,d\mu = 0$。

接下来选取开集 $U \Subset \Omega$ 和 $\varepsilon > 0$。根据 Lusin 定理，存在紧集 $K \subset U$ 使得 $s\upharpoonright K$ 连续且 $\mu(U - K) < \varepsilon$。根据推论 1.1.2，映射 $s \upharpoonright K$ 可延拓为 $\phi \in C_c(\Omega; \mathbb{R}^{m})$，使得 $\|\phi\|_{L^{\infty}(\Omega; \mathbb{R}^{m})} \le 1$ 且 spt $\phi \subset U$。由于证明的第一部分得出 $\int_U \phi \cdot s\,d\mu = \int_K \phi \cdot s\,d\mu = \int_\Omega \phi \cdot d\nu = 0$，我们得到

$$\mu(K) = \int_K \phi \cdot s\,d\mu = \int_U \phi \cdot s\,d\mu - \int_{U-K} \phi \cdot s\,d\mu < \varepsilon \ .$$

因此 $\mu(U) \le \mu(K) + \mu(U - K) < 2\varepsilon$，且由 $\varepsilon$ 的任意性可知 $\mu(U) = 0$。由于 $\Omega$ 被可数多个开集 $U \Subset \Omega$ 覆盖，我们得出 $\mu \equiv 0$，从而 $\nu \equiv 0$。 $\Box$

取值于 $\mathbb{R}^m$ 的测度在 Borel 集 $A \subset \Omega$ 上的限制是一个取值于 $\mathbb{R}^m$ 的测度 $\nu\llcorner A$，由公式

$$(\nu\llcorner A)(B) := \nu(A \cap B)$$

定义，其中 $B \in \mathcal{B}$。如果 $\nu = \nu\llcorner A$，我们称 $\nu$ 活在 $A$ 中。

**观察 5.3.12.** 设 $\nu$ 是一个取值于 $\mathbb{R}^m$ 的测度，且 $A \subset \Omega$ 是一个 Borel 集。如果 $\nu = \|\nu\|\llcorner s$ 是 $\nu$ 的极分解，那么

$$\nu\llcorner A = (\|\nu\|\llcorner A)\llcorner s$$

是 $\nu\llcorner A$ 的极分解。特别地，$\|\nu\llcorner A\| = \|\nu\|\llcorner A$。

**证明.** 由于

$$(\nu\llcorner A)(B) = \int_{A\cap B} s\,d\|\nu\| = \int_B s\,d(\|\nu\|\llcorner A)$$

对每个 $B \in \mathcal{B}$ 成立，我们看到 $\nu\llcorner A = (\|\nu\|\llcorner A)\llcorner s$。由于

$$\|\nu\llcorner A\| = (\|\nu\|\llcorner A)\llcorner s = \|\nu\|\llcorner A$$

根据命题 5.3.7 和 5.3.9，该观察结论由命题 5.3.9 的唯一性部分得出。 $\square$

## 5.4. 弱收敛

在本节中，我们再次固定一个开集 $\Omega \subset \mathbb{R}^n$。

**定义 5.4.1.** 一个取值于 $\mathbb{R}^m$ 的测度序列 $\{\nu_k\}$ 弱收敛于一个取值于 $\mathbb{R}^m$ 的测度 $\nu$，如果

$$\lim_{k\to\infty} \int_\Omega \phi \cdot d\nu_k = \int_\Omega \phi \cdot d\nu$$

对每个 $\phi \in C_c(\Omega; \mathbb{R}^m)$ 成立。

如果一个取值于 $\mathbb{R}^m$ 的测度序列 $\{\nu_k\}$ 弱收敛于 $\nu$，我们记作

$$\operatorname{w-lim} \nu_k = \nu.$$

**观察 5.4.2.** 如果 $\{\mu_k\}$ 是一个弱收敛的 Radon 测度序列，那么 $\mu = \operatorname{w-lim} \mu_k$ 是一个 Radon 测度。

**证明.** 设 $\mu = \|\mu\|\llcorner s$ 是 $\mu$ 的极分解，并假设 $\|\mu\|(\{s < 0\}) > 0$。找到一个紧集 $K \subset \{s < 0\}$ 使得 $\|\mu\|(K) > 0$，以及 $\varphi_j \in C_c(\Omega)$，使得对 $j = 1,2,\ldots$ 有 $0 \le \varphi_j \le 1$，且 $\lim \varphi_j = \chi_K$。由于 $\lim \int_\Omega \varphi_j s\,d\|\mu\| = \int_K s\,d\|\mu\| < 0$，存在 $\varphi = \varphi_j$ 使得

$$0 > \int_\Omega \varphi s\,d\|\mu\| = \int_\Omega \varphi\,d\mu = \lim \int_\Omega \varphi\,d\mu_k \ge 0.$$

这一矛盾意味着 $\mu = \|\mu\|$。 $\square$



### 定理 5.4.3

若 $\mu$ 和 $\mu_j, j=1,2,\dots$ 是 Radon 测度，则下列条件等价：

- (1) w-$\lim \mu_j = \mu$；
- (2) 对每个开集 $U \subset \Omega$ 和每个紧集 $K \subset \Omega$，$\mu(U) \leq \liminf \mu_j(U)$ 且 $\limsup \mu_j(K) \leq \mu(K)$；
- (3) 对每个满足 $\mu(\partial B)=0$ 的 Borel 集 $B \Subset \Omega$，$\lim \mu_j(B) = \mu(B)$。

**证明。**

$(1) \Rightarrow (2)$ 选取开集 $U \subset \Omega$ 和紧集 $K \subset U$，并找到 $\varphi \in C_c(\Omega)$ 使得 $\chi_K \leq \varphi \leq \chi_U$。于是

![](img/36b4c32b0578ddea9d7da17b31ad6c87_99_0.png)

由于 $U$ 和 $K$ 任意且 $\mu$ 是 Radon 测度，条件 (2) 由定理 1.3.1 得出。

$(2) \Rightarrow (3)$ 若 $B \Subset \Omega$ 是 Borel 集且 $\mu(\partial B)=0$，则

![](img/36b4c32b0578ddea9d7da17b31ad6c87_99_1.png)

$(3) \Rightarrow (1)$ 由引理 4.5.5 可推出，垂直于向量 $e_1, \dots, e_k$ 的超平面中只有可数多个具有正的 $\mu$ 测度。因此，给定 $\rho > 0$，存在正的 $r < \rho$，使得对每个半开立方体

![](img/36b4c32b0578ddea9d7da17b31ad6c87_99_2.png)

都有 $\mu(\partial C) = 0$，其中 $j_1, \dots, j_n$ 为整数。给定 $\varphi \in C_c(\Omega)$ 和 $\varepsilon > 0$，找到 $\delta > 0$ 使得对所有满足 $|x-y| < \delta$ 的 $x, y \in \Omega$ 有 $|\varphi(x)-\varphi(y)| \leq \varepsilon$。存在正的 $r < \delta \sqrt{n}$ 以及由 $(*)$ 定义的不相交半开立方体 $C_1, \dots, C_p$，使得 $\operatorname{spt} \varphi \subset \bigcup_{j=1}^p C_j \subset \Omega$ 且对 $j = 1, \dots, p$ 有 $\mu(\partial C_j) = 0$。若

![](img/36b4c32b0578ddea9d7da17b31ad6c87_99_3.png)

![](img/36b4c32b0578ddea9d7da17b31ad6c87_99_4.png)

令 \( D = \bigcup_{j=1}^p C_j \) 且 \( \beta = \max \left\{\left|s_j\right| + \left|S_j\right| : j = 1, \dots, p\right\} \)，我们得到

\[ \left| \int_\Omega \varphi \, d\mu_k - \int_\Omega \varphi \, d\mu \right| \leq \sum_{j=1}^p \left| \int_{C_j} \varphi \, d\mu_k - \int_{C_j} \varphi \, d\mu \right| 
\leq \sum_{j=1}^p \left( \left( \left|S_j - s_j\right| \mu_k(C_j) + \left(\left|s_j\right| + \left|S_j\right|\right)\right) \left| \mu_k(C_j) - \mu(C_j) \right| \right) 
\leq \varepsilon \mu_k(D) + \beta \| \mu_k(D) - \mu(D) \|. \]

由于 \( \mu(\partial D) = 0 \)，令 \( k \to \infty \) 得

\[ \left| \lim \int_\Omega \varphi \, d\mu_k - \int_\Omega \varphi \, d\mu \right| \leq \varepsilon \mu(D). \]

命题由 \( \varepsilon \) 的任意性得出。$ \quad \square$

我们证明 \( \mathbb{R}^n \) 值测度关于弱收敛具有紧性。论证依赖于 *Riesz 表示定理*，下面不加证明地陈述。对证明 Riesz 定理感兴趣的读者可参见 [29, 第 1.8 节]。

回顾 (1.1.2)，对开集 \( U \subset \Omega \)，存在合理的包含 \( C_c(U; \mathbb{R}^m) \subset C_c(\Omega; \mathbb{R}^m) \)。

**定理 5.4.4（Riesz）。** *设 \( F : C_c(\Omega; \mathbb{R}^m) \to \mathbb{R} \) 是线性泛函，使得对每个开集 \( U \in \Omega \)，*

\[ \sup \left\{ |F(v)| : v \in C_c(U; \mathbb{R}^m) \text{ and } \|v\|_{L^\infty(U; \mathbb{R}^m)} \leq 1 \right\} < \infty. \]

*存在唯一的 \( \mathbb{R}^m \) 值测度 \( v \) 在 \( \Omega \) 中满足*

\[ F(v) = \int_\Omega v \cdot dv \]

*对所有 \( v \in C_c(\Omega; \mathbb{R}^m) \) 成立。此外，对每个开集 \( U \in \Omega \)，*

\[ \|v\|(U) = \sup \left\{ |F(v)| : v \in C_c(U; \mathbb{R}^m) \text{ and } \|v\|_{L^\infty(\Omega; \mathbb{R}^m)} \leq 1 \right\}. \]

**注 5.4.5。** 设 \( \mathcal{S} \) 为 \( C_c(\Omega; \mathbb{R}^m) \) 中由例 3.6.4 定义的归纳极限拓扑。记 \( \mathcal{M}(\Omega; \mathbb{R}^m) \) 为 \( \Omega \) 中所有 \( \mathbb{R}^m \) 值测度构成的线性空间，并注意到对每个 \( v \in \mathcal{M}(\Omega; \mathbb{R}^m) \)，线性泛函

\[ F_v : v \mapsto \int_\Omega v \cdot dv : (C_c(\Omega; \mathbb{R}^m), \mathcal{S}) \to \mathbb{R} \]

是连续的。在此记号下，Riesz 定理可重述如下。

**定理。** *映射 \( v \mapsto F_v \) 是从 \( \mathcal{M}(\Omega; \mathbb{R}^m) \) 到对偶空间 \( (C_c(\Omega; \mathbb{R}^m), \mathcal{S})^* \) 的线性同构，且对每个开集 \( U \in \Omega \)，\( \|F_v\|_U = \|v\|(U) \)。*

## 5.4. *弱收敛*

**证明。** 由于线性泛函

$F : v \mapsto \int_{\Omega} v \cdot dv : C_c(\Omega; \mathbb{R}^m) \to \mathbb{R}$

显然满足 Riesz 定理的条件，故所需等式对每个开集 $V \Subset \Omega$ 成立。若 $U$ 是 $\Omega$ 的任意开子集，则

$$\begin{aligned}\|\nu\| (U) &= \sup \left\{ \|\nu\| (V) : V \text{ is open and } V \Subset U \right\} \\ &= \sup \left\{ \int_{\Omega} v \cdot dv ; v \in C_c(V; \mathbb{R}^m), \ \|v\|_{L^{\infty}(\Omega; \mathbb{R}^m)} \le 1, \ V \Subset U \right\} \\ &= \sup \left\{ \int_{\Omega} v \cdot dv ; v \in C_c(U; \mathbb{R}^m) \text{ and } \|v\|_{L^{\infty}(\Omega; \mathbb{R}^m)} \le 1 \right\}. \end{aligned}$$

**命题 5.4.7。** 设 $\{\nu_k\}$ 是 $\mathbb{R}^m$ 值测度序列，弱收敛到 $\mathbb{R}^m$ 值测度 $\nu$。则

$\|\nu\|(U) \le \liminf \|\nu_k\|(U)$

对每个开集 $U \subset \Omega$ 成立。

**证明。** 设 $U \subset \Omega$ 为开集，并设 $v \in C_c(U; \mathbb{R}^m)$ 满足 $\|v\|_{L^{\infty}(\Omega; \mathbb{R}^m)} \le 1$。利用我们的假设和 $\nu_k$ 的极分解，我们得到

$\int_{\Omega} v \cdot dv = \lim_{k} \int_{\Omega} v \cdot dv_{\nu_k} \le \liminf \|\nu_k\|(U).$

由于 $v$ 任意，命题由推论 5.4.6 得出。

**定理 5.4.8。** 设 $\{\nu_k\}$ 是 $\mathbb{R}^m$ 值测度序列。若

$\limsup \|\nu_k\|(U) < \infty$

对每个开集 $U \Subset \Omega$ 成立，则 $\{\nu_k\}$ 有一个子列弱收敛到某个 $\mathbb{R}^m$ 值测度。

**证明。** 存在紧集序列 $\{K_i\}$，使得 $\Omega = \bigcup_{i=1}^{\infty} K_i$ 且对 $i=1,2,\ldots$ 有 $K_i \Subset K_{i+1}$。递归地构造 $\{\nu_k\}$ 的子列 $s_i = \{\nu_{j_j}\}$，使得 $\sup_j \|\nu_{j_j}\|(K_i) < \infty$，且 $s_{i+1} \subset s_i$ 是 $s_i$ 的子列。于是 $\{\nu_{j_j}\}$ 是 $\{\nu_k\}$ 的子列，且对 $i=1,2,\ldots$ 有 $\sup_j \|\nu_{j_j}\|(K_i) < \infty$。由于每个 Borel 集 $B \Subset \Omega$ 都包含于某个 $K_j$，我们得到对每个 Borel 集 $B \Subset \Omega$ 有 $\sup \|\nu_{j_j}\|(B) < \infty$。为简化记号，令 $\mu_k := \nu_{k,k}$，$k = 1,2,\ldots$。用 $L^{\infty}$ 范数拓扑化 $C_c(\Omega; \mathbb{R}^m)$ 以及每个 $C_I := \left\{ v \in C_c(\Omega; \mathbb{R}^m) : \operatorname{spt} v \subset K_I \right\}$。选取 $D = \left\{ v_p \in C_I(\Omega; \mathbb{R}^m) : p \in \mathbb{N} \right\}$，使得对 $i = 1,2,\ldots$，$D \cap C_I$ 在 $C_I$ 中稠密。由上一段，

$$\sup_{k \in \mathbb{N}} \left| \int_{\Omega} v_p \cdot d \mu_k \right| \le \sup_{k \in \mathbb{N}} \int_{\Omega} \| v_p \| \, d \| \mu_k \|$ $\le \|v_p\|_{L^{\infty}(\Omega; \mathbb{R}^m)} \sup_{k \in \mathbb{N}} \| \mu_k \| \left( \operatorname{spt} v_p \right) < \infty$$

对每个 \(p \in \mathbb{N}\) 成立。因此每个序列 \(\{\int_\Omega v_p \cdot d\mu_k\}_{k=1}^\infty\) 都有收敛子列。使用与上一段类似的对角线论证，构造子列 \(\{\mu_{k_j}\}\) 使得对每个 \(p \in \mathbb{N}\) 存在有限极限

$$G(v_p) := \lim_{j\to\infty} \int_\Omega v_p \cdot d\mu_{k_j}.$$

记 \(H_i\) 为 \(D \cap C_i\) 的线性包，并注意 \(G \mid (D \cap C_i)\) 有唯一的线性延拓 \(G_i : H_i \to \mathbb{R}\)。注意到

$$t_i := \sup\{\|\mu_k\|(K_i) : k \in \mathbb{N}\} < \infty$$

且对每个 \(v \in H_i\)，\(G_i(v) \le t_i \|v\|_{L^\infty(\Omega;\mathbb{R}^m)}\)。由于 \(H_i\) 是 \(C_i\) 的稠密子空间，线性泛函 \(G_i\) 有唯一的连续延拓 \(F_i : C_i \to \mathbb{R}\)，它必然是线性的且对每个 \(v \in C_i\) 满足 \(F_i(v) \le t_i \|v\|_{L^\infty(\Omega;\mathbb{R}^m)}\)。由于唯一性蕴含 \(F_{i+1} \mid C_i = F_i\)，存在定义在 \(C_c(\Omega;\mathbb{R}^m) = \bigcup_{i=1}^\infty C_i\) 上的线性泛函 \(F\)，其在 \(C_i\) 上的限制等于 \(F_i\)，对 \(i = 1,2,\ldots\)。若 \(U \subset \Omega\)，则 \(U\) 包含于某个 \(K_i\)。因此 \(F \mid U = F_i\)，从而

$$\sup\{F(v) : v \in C_c(U;\mathbb{R}^m) \text{ and } \|v\|_{L^\infty(\Omega;\mathbb{R}^m)} \le 1\} \le t_i < \infty.$$

由 Riesz 定理，存在 \(\mathbb{R}^m\) 值测度 \(\mu\)，使得对每个 \(v \in C_c(\Omega;\mathbb{R}^m)\) 有 \(F(v) = \int_\Omega v \cdot d\mu\)。选取 \(v \in C_c(\Omega;\mathbb{R}^m)\) 和 \(\varepsilon > 0\)。由于 \(v \in C_i\) 对某个 \(i \in \mathbb{N}\) 成立，存在 \(v_p \in D \cap C_i\) 使得 \(\|v - v_p\|_{L^\infty(\Omega;\mathbb{R}^m)} < \varepsilon\)。注意

$$\left|\int_\Omega v_p \cdot d\mu_{k_j} - \int_\Omega v_p \cdot d\mu\right| = \left|\int_\Omega v_p \cdot d\mu_{k_j} - G(v_p)\right| < \varepsilon$$

对所有充分大的整数 \(j\) 成立。由于

$$\left|\int_\Omega v \cdot d\mu_{k_j} - \int_\Omega v_p \cdot d\mu_{k_j}\right| \le \int_{K_i} |v - v_p|\, d\|\mu_{k_j}\| \le \varepsilon t_i, \quad j=1,2,\ldots,$$
$$\left|\int_\Omega v_p \cdot d\mu - \int_\Omega v \cdot d\mu\right| \le \int_{K_i} |v_p - v|\, d\|\mu\| \le \varepsilon \|\mu\|(K_i),$$

我们得到，对所有充分大的整数 \(j\)，

$$\left|\int_\Omega v \cdot d\mu_{k_j} - \int_\Omega v \cdot d\mu\right| \le \varepsilon [t_i + 1 + \|\mu\|(K_i)].$$

因此对每个 \(v \in C_c(\Omega;\mathbb{R}^m)\)，\(\int_\Omega v \cdot d\mu = \lim_{j\to\infty} \int_\Omega v \cdot d\mu_{k_j}\)。\(\square\)

**命题 5.4.9。** 设 \(\nu\) 和 \(\nu_k\) 是 \(\mathbb{R}^m\) 值测度，并设 \(\mu\) 是 \(\Omega\) 中的 Radon 测度。假设

$$\operatorname{w-lim} \nu_k = \nu \quad \text{and} \quad \operatorname{w-lim} \|\nu_k\| = \mu.$$

则 \(\|\nu\| \le \mu\)，且对每个满足 \(\mu(\partial B)=0\) 的 Borel 集 \(B \subset \Omega\)，

$$\lim_k \nu_k(B) = \nu(B).$$




## 5.4. *弱收敛*

**证明。** 若 $U \subset \Omega$ 是一个开集，则存在开集 $U_1 \subseteq U_2 \subseteq \cdots \subseteq U$，使得 $U = \bigcup_{i=1}^{\infty} U_i$。存在 $\varphi_i \in C_c(\Omega)$，使得对于 $i = 1, 2, \ldots$，有 $\chi_{U_i} \le \varphi_i \le \chi_U$。由命题 5.4.7 可知，

$$\|\nu\|(U_i) \le \liminf_{k \to \infty} \|\nu_k\|(U_i) \le \liminf_{k \to \infty} \int_{\Omega} \varphi_i \, d\|\nu_k\| = \liminf_{k \to \infty} \int_{\Omega} \varphi_i \, d\mu \le \mu(U)$$

因此 $\|\nu\|(U) = \lim \|\nu\|(U_i) \le \mu(U)$。由于 $\|\nu\|$ 和 $\mu$ 都是 Radon 测度，不等式 $\|\nu\| \le \mu$ 成立。

选取一个 Borel 集 $B \Subset \Omega$，使得 $\mu(\partial B) = 0$。若

$$\nu_k = (\nu_k^1, \dots, \nu_k^m) \qquad \text{且} \qquad \nu = (\nu^1, \dots, \nu^m),$$

则 w-lim $\nu_k^i = \nu^i$，其中 $i = 1, \dots, m$。令 $\nu_k^i = \nu_{k,+}^i - \nu_{k,-}^i$ 为 $\nu_k^i$ 的 Jordan 分解；参见 (5.3.3)。由于 $\nu_{k,+}^i \le \|\nu_k^i\| \le \|\nu_k\|$，定理 5.4.8 表明存在 $\{\nu_k\}$ 的子列 $\{\nu_{s_1(k)}\}$，使得序列 $\{\nu_{s_1(k)}^1\}$ 弱收敛到 Radon 测度 $\mu_{\pm}$。显然有

$$\mu_+ - \mu_- = \text{w-lim}(\nu_{s_1(k),+}^1 - \nu_{s_1(k),-}^1) = \text{w-lim} \nu_{s_1(k)}^1 = \nu^1,$$

尽管这不一定是 $\nu^1$ 的 Jordan 分解。根据观察 5.4.2，不等式 $\nu_{s_1(k)}^1 \le \|\nu_{s_1(k)}^1\| \le \|\nu_{s_1(k)}\|$，$k = 1, 2, \dots$，导出 $\mu_+ \le \mu$。特别地 $\mu_+(\partial B) = 0$，因此由定理 5.4.3 可知 $\mu_+(B) = \lim \nu_{s_1(k)}^1(B)$。于是有

$$\nu^1(B) = \mu_+(B) - \mu_-(B) = \lim \left[\nu_{s_1(k),+}^1(B) - \nu_{s_1(k),-}^1(B)\right] = \lim \nu_{s_1(k)}^1(B).$$

接下来，在 $\{\nu_{s_1(k)}\}$ 中选取一个子列 $\{\nu_{s_2(k)}\}$，使得 $\nu^2(B) = \lim \nu_{s_2(k)}^2(B)$。递归地进行下去，显然 $\{\nu_{s_m(k)}\}$ 是 $\{\nu_k\}$ 的一个子列，使得 $\nu(B) = \lim \nu_{s_m(k)}(B)$。然而，事实更强：$\{\nu_k\}$ 的每个子列 $\{\nu_{s_i(k)}\}$ 都包含一个子列 $\{\nu_{s_j(k)}\}$，使得 $\nu(B) = \lim \nu_{s_j(k)}(B)$。这意味着 $\nu(B) = \lim \nu_k(B)$。$\square$

**例子 5.4.10.** 令 $h_k(t) := \sin 2^k t$，其中 $t \in \mathbb{R}$ 且 $k \in \mathbb{N}$，并定义 $\nu_k := \mathcal{L}^1 \, \mathcal{L} h_k$。若 $f \in C_c(\mathbb{R})$，选取 $\varepsilon > 0$ 并找到一个包含 $\text{spt } f$ 的开集 $U \Subset \mathbb{R}$。存在 $\varphi \in C_c^2(U)$，使得 $\|f - \varphi\|_{L^\infty(\mathbb{R})} < \varepsilon$。因此

$$\begin{aligned}\left|\int_{\mathbb{R}} f \, d\nu_k\right| &\le \left|\int_U \left(f(t) - \varphi(t)\right) \, dt + 2^{-k}\int_U \varphi'(t)\cos 2^k t \, dt\right| \\&\le \varepsilon |U| + 2^{-k}\|\varphi'\|_{L^1(\mathbb{R})},\end{aligned}$$

从而 w-lim $\nu_k = 0$。直接验证表明对于 $k = 1, 2, \dots$，有 $\|\nu_k\| = (2/\pi)\mathcal{L}^1$，因此我们看到 $\|\text{w-lim } \nu_k\| < \text{w-lim } \|\nu_k\|.$

## 5.5. BV 函数的性质

**定理 5.5.1.** 设 $f \in BV_{\mathrm{loc}}(\Omega)$。在 $\Omega$ 中存在唯一的 $\mathbb{R}^n$-值测度 $Df$，使得对于每个 $v \in \mathrm{Lip}_c(\Omega;\mathbb{R}^n)$，有

$$\int_\Omega f(x)\,\mathrm{div}\,v(x)\,dx = -\int_\Omega v\cdot d(Df). \tag{5.5.1}$$

若 $U\subset\Omega$ 是一个开集，则 $\|Df\|(U)=V(f,U)$。

**证明.** 对于每个开集 $U\subset\Omega$，赋予线性空间

$$C_U := C_c(U;\mathbb{R}^n) \quad \text{和} \quad \mathrm{Lip}_U := \mathrm{Lip}_c(U;\mathbb{R}^n)$$

以 $L^\infty$ 范数。选取开集 $\Omega_1\subset\Omega_2\subset\cdots$，其并集为 $\Omega$。线性泛函

$$G : v \mapsto -\int_\Omega f(x)\,\mathrm{div}\,v(x)\,dx : \mathrm{Lip}_\Omega \to \mathbb{R} \tag{*}$$

满足 $G(v)\leq V(f,\Omega_i)\|v\|_{L^\infty(\Omega_i;\mathbb{R}^n)}$，对于每个 $v\in\mathrm{Lip}_{\Omega_i}$ 和 $i=1,2,\ldots$。由于 $\mathrm{Lip}_{\Omega_i}$ 是 $C_{\Omega_i}$ 的稠密子空间，限制 $G\mid \mathrm{Lip}_{\Omega_i}$ 有唯一的连续延拓 $G_i:C_{\Omega_i}\to\mathbb{R}$，它必然是线性的，并且满足

$$G_i(v)\leq V(f,\Omega_i)\|v\|_{L^\infty(\Omega_i;\mathbb{R}^n)}$$

对于每个 $v\in C_{\Omega_i}$。由唯一性可知 $G_{i+1}\mid C_{\Omega_i}=G_i$。由此推得 $G$ 可延拓为定义在 $C_\Omega=\bigcup_{i=1}^\infty C_{\Omega_i}$ 上的线性泛函 $F$。由于每个开集 $U\subset\Omega$ 都包含在某个 $\Omega_i$ 中，泛函 $F$ 满足 Riesz 定理的假设。因此存在一个 $\mathbb{R}^n$-值测度 $Df$，使得对于每个 $v\in C_\Omega$，有

$$F(v)=\int_\Omega v\cdot d(Df)$$

且 $(*)$ 蕴含 (5.5.1)。对于开集 $U\subset\Omega$，由 Riesz 定理和推论 5.4.6 可知

$$\|Df\|(U)=\sup\{F(v):v\in C_U \text{ and } \|v\|_{L^\infty(U;\mathbb{R}^n)}\leq 1\}$$

由于 $\mathrm{Lip}_U$ 在 $C_U$ 中稠密，

$$\|Df\|(U)=\sup\{F(v):v\in \mathrm{Lip}_U \text{ and } \|v\|_{L^\infty(U;\mathbb{R}^n)}\leq 1\}=V(f,U).$$

最后，若 $\nu$ 是一个 $\mathbb{R}^n$-值测度，满足对于每个 $v\in\mathrm{Lip}_{\Omega}$，有

$$\int_\Omega f(x)\,\mathrm{div}\,v(x)\,dx=-\int_\Omega v\cdot d\nu$$

则如上论证，我们可以验证对于每个 $v\in C_\Omega$，有 $F(v)=\int_\Omega v\cdot d\nu$。等式 $\nu=Df$ 由 Riesz 定理的唯一性断言得出。$\square$

**注记 5.5.2.** 在定理 5.4.8 和 5.5.1 的证明中，可以通过采用例子 3.6.4 中定义的射影极限拓扑来简化线性泛函的延拓；参见注记 5.4.5。

定理 5.5.1 中的 $\mathbb{R}^n$-值测度 $Df$ 被称为 $f \in BV_{loc}(\Omega)$ 的 *变分测度*。$Df$ 的分量记为 $D_1f, \dots, D_nf$，定理 5.5.1 表明 $Df$ 是 $f$ 的 *分布梯度*，且 $D_1f, \dots, D_nf$ 是 $f$ 的 *分布偏导数*；参见第 3.1 节，特别是例子 3.1.2。

请注意，尽管变分 $\mathbf{V}(f, \Omega)$ 对每个 $f \in L^1_{loc}(\Omega)$ 都有定义，但符号 $\|Df\|(\Omega)$ 仅在 $f \in BV_{loc}(\Omega)$ 时才有意义。

**命题 5.5.3.** *设 $f \in L^1_{loc}(\Omega)$，且 $\nu$ 是 $\Omega$ 中的一个 $\mathbb{R}^n$-值测度，使得*

$$\int_{\Omega} f(x) \operatorname{div} v(x) dx = - \int_{\Omega} v \cdot d\nu$$

*对于每个 $v \in C^1_c(\Omega; \mathbb{R}^n)$ 成立。则 $f \in BV_{loc}(\Omega)$ 且 $\nu = Df$.*

**证明.** 命题 5.2.3 蕴含对于每个开集 $U \Subset \Omega$，有 $\mathbf{V}(f, U) \le \|\nu\|(U) < \infty$。因此 $f \in BV_{loc}(\Omega)$。由于 $C^1_c(U; \mathbb{R}^n)$ 是配备 $L^\infty$ 范数的 $\mathrm{Lip}_c(\Omega; \mathbb{R}^n)$ 的稠密子空间，类似定理 5.5.1 证明中使用的论证表明，等式

$$\int_{\Omega} f(x) \operatorname{div} v(x) dx = - \int_{\Omega} v \cdot d\nu$$

对每个 $v \in \mathrm{Lip}_c(\Omega; \mathbb{R}^n)$ 成立。该命题由定理 5.5.1 的唯一性断言得出。$\square$

设 $f: \Omega \to \mathbb{R}$ 逐点满足 Lipschitz 条件且 $Df \in L^1_{loc}(\Omega; \mathbb{R}^n)$。给定 $v \in \mathrm{Lip}_c(\Omega; \mathbb{R}^n)$，分部积分法（定理 2.3.9）得出

$$\int_{\Omega} f(x) \operatorname{div} v(x) dx = - \int_{\Omega} Df(x) \cdot v(x) dx.$$

因此 $f \in BV_{loc}(\Omega)$，且命题 5.5.3 和 5.3.7 蕴含

$$Df = \mathcal{L}^n \_ Df \quad \text{和} \quad \|Df\| = \mathcal{L}^n \_ \|Df\|.$$ (5.5.2)

这个标准记法是模糊的：同一个符号 $Df$ 既表示 $f$ 的经典梯度，又表示 $f$ 的分布梯度。符号 $D_1f, \dots, D_nf$ 也有类似的双重含义。幸运的是，正确的解释总是可以从上下文中清楚地看出。

**命题 5.5.4.** *设 $\{f_k\}$ 是 $BV_{loc}(\Omega)$ 中收敛于 $f \in BV_{loc}(\Omega)$ 的序列（在 $L^1_{loc}(\Omega)$ 中）。若对于每个 $U \Subset \Omega$，有 $\limsup \|Df_k\|(U) < \infty$，则*

$$\text{w-}\lim Df_k = Df.$$

*若此外还有 $\lim \|Df_k\|(\Omega) = \|Df\|(\Omega) < \infty$，则对于每个相对闭集 $C \subset \Omega$，有*

$$\limsup \|Df_k\|(C) \le \|Df\|(C)$$

*且 $\text{w-}\lim \|Df_k\| = \|Df\|$.*





### 证明.
对每个 $v \in Lip_\circ(\Omega; \mathbb{R}^n)$，定理 5.5.1 蕴含

$$ \lim \int_\Omega v \cdot d(Df_k) = - \lim \int_\Omega f_k \, \mathrm{div}\, v = - \int_\Omega f \, \mathrm{div}\, v = \int_\Omega v \cdot d(Df). $$

由于 $Lip_\circ(\Omega; \mathbb{R}^n)$ 是配备 $L^\infty$ 范数的 $C_c(\Omega; \mathbb{R}^n)$ 的稠密子空间，容易推出 w-lim $Df_k = Df$。命题 5.1.7 表明，对每个开集 $U \subset \Omega$，有 $\|Df\|(U) \le \lim \inf \|Df_k\|(U)$。因此，在附加假设 $\lim \|Df_k\|(\Omega) = \|Df\|(\Omega) < \infty$ 下，我们得到

$$ \begin{aligned} \lim \sup \|Df_k\|(C) &= \lim \|Df_k\|(\Omega) - \lim \inf \|Df_k\|(\Omega - C) \\ &\le \|Df\|(\Omega) - \|Df\|(\Omega - C) = \|Df\|(C) \end{aligned} $$

对每个相对闭集 $C \subset \Omega$。应用定理 5.4.3 即完成证明。$\square$

### 例 5.5.5.
设 $\Omega = (0, \pi)$，且对 $t \in \Omega$ 和 $k \in \mathbb{N}$，令 $g_k(t) = 2^{-k} \cos^{2k} t$。每个 $g_k$ 都属于 $BV(\Omega)$，且 $\lim \|g_k\|_{L^\infty(\Omega)} = 0$。此外，由例 5.4.10，对 $k = 1, 2, \dots$ 有 $\|Dg_k\|(\Omega) = 2$。命题 5.5.4 蕴含 w-lim $Dg_k = 0$。

### 引理 5.5.6.
*设 $f \in L^1_{loc}(\Omega)$ 且 $U \Subset \Omega$。若 $\eta$ 是磨光核，则*

$$ \|D(\eta_\varepsilon * f)\|(U) \le \mathbf{V}(f, \Omega) $$

*对每个满足 $B(U, \varepsilon) \subset \Omega$ 的 $\varepsilon > 0$。此外，*

$$ \|D(\eta_\varepsilon * f)\|(\mathbb{R}^n) \le \mathbf{V}(f) $$

*当 $\Omega = \mathbb{R}^n$ 时，对每个 $\varepsilon > 0$。*

**证明.** 选取满足 $B(U, \varepsilon) \subset \Omega$ 的 $\varepsilon > 0$，并选取 $v \in C^1_c(\Omega; \mathbb{R}^n)$ 使得 $\|v\|_{L^\infty(\Omega; \mathbb{R}^n)} \le 1$。分部积分给出

$$ \begin{aligned} - \int_U D(\eta_\varepsilon * f) \cdot v &= \int_U (\eta_\varepsilon * f) \, \mathrm{div}\, v = \int_\Omega (\eta_\varepsilon * f) \, \mathrm{div}\, v \\ &= \int_\Omega f \, \mathrm{div}\, (\eta_\varepsilon * v) \le \mathbf{V}(f, \Omega). \end{aligned} $$

由于 $v$ 是任意的，$\|D(\eta_\varepsilon * f)\|(U) \le \mathbf{V}(f, \Omega)$。若 $\Omega = \mathbb{R}^n$，则

$$ \|D(\eta_\varepsilon * f)\|(\mathbb{R}^n) = \sup \left\{ \|D(\eta_\varepsilon * f)\|(V) : V \Subset \mathbb{R}^n \text{ is open} \right\} \le \mathbf{V}(f) $$

由证明的第一部分，对每个 $\varepsilon > 0$。$\square$

### 命题 5.5.7.
*若 $f, g \in L^1_{loc}(\Omega)$，则*

$$ \mathbf{V}(fg, \Omega) \le \|f\|_{L^\infty(\Omega)} \mathbf{V}(g, \Omega) + \|g\|_{L^\infty(\Omega)} \mathbf{V}(f, \Omega). $$

*特别地，$BV(\Omega) \cap L^\infty(\Omega)$ 和 $BV_{loc}(\Omega) \cap L^\infty_{loc}(\Omega)$ 是代数。*

**证明.** 选取开集 $V \subset \Omega$ 和磨光核 $\eta$。对充分小的 $\varepsilon > 0$，定义
$$ f_k := \eta_{1/k} * f \quad \text{and} \quad g_k := \eta_{1/k} * g $$
它们对每个 $k \in \mathbb{N}$ 都属于 $L^1(U(V,\varepsilon))$，且 $\lim \|f_k g_k - f g\|_{L^1(V)} = 0$。因此，由命题 5.1.7 和引理 5.5.6，
$$ \begin{aligned} \mathbf{V}(fg, V) &\le \liminf \int_V |D(f_k g_k)| \\ &\le \liminf \int_V |f_k Dg_k + g_k Df_k| \\ &\le \liminf \left[ \|f_k\|_{L^\infty(V)} \|Dg_k\|(V) + \|g_k\|_{L^\infty(V)} \|Df_k\|(V) \right] \\ &\le \|f\|_{L^\infty(\Omega)} \mathbf{V}(g,\Omega) + \|g\|_{L^\infty(\Omega)} \mathbf{V}(f,\Omega). \end{aligned} $$
由于 $V$ 是任意的，且
$$ \mathbf{V}(fg,\Omega) = \sup\{ \mathbf{V}(fg,V) : V \subset \Omega \text{ is open} \}. \quad \square $$

### 例 5.5.8.
假设 $n = 2$，且对 $t_k = k^{-3/2}$，定义
$$ U_k := \{ x \in \mathbb{R}^2 : t_{2k+1} < |x| < t_{2k} \}. $$
遵循例 5.2.5，注意到 $\mathbf{V}(U_k) = 2\pi(t_{2k+1} + t_{2k})$。由此和命题 5.1.7 可知，$U = \bigcup_{k=1}^\infty U_k$ 属于 $BV(\mathbb{R}^2)$。令
$$ g(x) := \begin{cases} 0 & \text{if } |x| \ge 1, \\ |x|^{-1/2} - 1 & \text{if } 0 < |x| < 1, \\ \infty & \text{if } x = 0. \end{cases} $$
并计算 $\gamma = \int_{\mathbb{R}^2} |Dg(x)| \, dx < \infty$。函数 $g_i = \min\{g,i\}$ 对 $i = 1,2,\dots$ 是 Lipschitz 的，且由 (5.5.2)，
$$ \mathbf{V}(g_i) = \int_{\mathbb{R}^2} |Dg_i(x)| \, dx \le \gamma. $$
由于 $\lim \|g_i - g\|_{L^1(\mathbb{R}^2)} = 0$，命题 5.1.7 表明 $g \in BV(\mathbb{R}^2)$，从而更有 $g \in BV(U)$。找到 $\varphi \in C^1_c(\mathbb{R}; [0,1])$ 使得 $\varphi(t_{2k}) = 1$，且对 $t \le t_{2k+1}$ 有 $\varphi(t) = 0$。由于 $v : x \mapsto \varphi(|x|)|x|^{-1}x$ 属于 $C^1_c(\mathbb{R}^2; \mathbb{R}^2)$ 且 $\|v\|_{L^\infty(\mathbb{R}^2;\mathbb{R}^2)} \le 1$，命题 2.1.4 给出
$$ \begin{aligned} \mathbf{V}(g\chi_{U_k}) &\ge \int_{\mathbb{R}^2} \chi_{U_k} g \, \mathrm{div} \, v = \int_{U_k} \mathrm{div}(gv) - \int_{U_k} v \cdot Dg \\ &= \int_{\partial U_k} gv \cdot \nu_{U_k} \, d\mathcal{H}^1 - \int_{U_k} v \cdot Dg \\ &= g(t_{2k}) \int_{\partial U(0,t_{2k})} d\mathcal{H}^1 - \int_{U_k} v \cdot Dg \ge 2\pi(2k)^{-3/4} - \gamma. \end{aligned} $$
因此 $\sum_{k=1}^\infty \mathbf{V}(g\chi_{U_k}) = \infty$。由于集合 $U_k$ 的闭包互不相交，容易推出 $\mathbf{V}(g\chi_U) = \infty$。

### 命题 5.5.9.
*设 $f \in BV_{\mathrm{loc}}(\Omega)$ 满足 $|Df|(\Omega) = 0$。若 $\Omega$ 连通，则 $f$ 在 $\Omega$ 中几乎处处为常数。*

**证明.** 注意到 $\Omega$ 是可数族
$$ \mathbf{u} = \left\{ U(x,r) \subset \Omega : x \in \Omega \cap \mathbb{Q}^n \text{ and } r \in \mathbb{Q} \right\}. $$
的并集。给定 $U \in \mathbf{u}$，找到 $\varepsilon > 0$ 使得 $B(x,\varepsilon) \subset \Omega$。若 $\eta$ 是磨光核，则在 $L^1_{\mathrm{loc}}(U)$ 中 $\lim_{k \to \infty} \int | f - \eta_{\varepsilon/k} * f | \, dx = 0$。由引理 5.5.6，
$$ \int_U | D(\eta_{\varepsilon/k} * f) | = \| D(\eta_{\varepsilon/k} * f) \| (U) \leq \| Df \| (\Omega) = 0 $$
对 $k = 1, 2, \ldots$。由于 $\eta_{\varepsilon/k} * f$ 是 $C^{\infty}(U)$ 中的函数，它们是常数。于是存在 $c_U \in \mathbb{R}$ 和零测集 $N_U \subset U$，使得对所有 $x \in U - N_U$ 有 $f(x) = c_U$。若集合 $U, V \in \mathbf{u}$ 相交，则 $c_U = c_V$，因为 $| U \cap V | > 0$。因此，对所有 $x \in U$ 和所有 $U \in \mathbf{u}$，由 $g : x \to c_U$ 定义了 $\Omega$ 中的一个局部常值函数。由于 $\Omega$ 连通，$g$ 是常数。因此 $f$ 在零测集 $\bigcup_{U \in \mathbf{u}} N_U$ 之外为常数。$\square$

### 引理 5.5.10.
*若 $f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$ 且 $y \in \mathbb{R}^n$，则*
$$ \int_{\mathbb{R}^n} | f(x - y) - f(x) | \, dx \leq |y| \mathbf{V}(f). $$

**证明.** 若 $f \in C^1(\mathbb{R}^n)$，则对每个 $x \in \mathbb{R}^n$，
$$ f(x - y) - f(x) = \int_0^1 \frac{d}{dt} \left[ f(x - ty) \right] dt = - \int_0^1 y \cdot Df(x - ty) \, dt $$
由 Fubini 定理和 (5.5.2)，
$$ \begin{aligned} \int_{\mathbb{R}^n} | f(x - y) - f(x) | \, dx &\leq |y| \int_0^1 \left( \int_{\mathbb{R}^n} | Df(x - ty) | \, dx \right) dt \\ &= |y| \cdot \| Df \|_{L^1(\mathbb{R}^n; \mathbb{R}^n)} = |y| \cdot \| Df \| (\mathbb{R}^n). \end{aligned} $$
若 $f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$，选取磨光核 $\eta$ 并令 $f_k := \eta_{1/k} * f$。则
$$ \begin{aligned} \int_{B(0,r)} | f(x - y) - f(x) | \, dx &\leq \int_{B(0,r)} | f(x - y) - f_k(x - y) | \, dx \\ &+ \int_{\mathbb{R}^n} | f_k(x - y) - f_k(x) | \, dx \\ &+ \int_{B(0,r)} | f_k(x) - f(x) | \, dx \\ &\leq 2 \| f - f_k \|_{L^1(B(0,r))} + |y| \cdot \| Df_k \| (\mathbb{R}^n) \\ &\leq 2 \| f - f_k \|_{L^1(B(0,r))} + |y| \cdot |y| \mathbf{V}(f) \end{aligned} $$
由证明的第一部分和引理 5.5.6。令 $k \to \infty$，然后令 $r \to \infty$，引理得证。$\square$

### 推论 5.5.11.
若 $f \in \mathrm{BV}(\mathbb{R}^n)$ 具有紧支集，则
$$ \|f\|_{L^1(\mathbb{R}^n)} \leq \frac{1}{2} d(\mathrm{spt}\, f) \|Df\|(\mathbb{R}^n). $$

**证明.** 选取 $y \in \mathbb{R}^n$ 使得 $|y| > d(\mathrm{spt}\, f)$，并注意到由引理 5.5.10，
$$ 2\|f\|_{L^1(\mathbb{R}^n)} = \int_{\mathbb{R}^n} |f(x-y)-f(x)|\, dx \leq |y| \cdot \|Df\|(\mathbb{R}^n) $$
令 $|y| \to d(\mathrm{spt}\, f)$ 即完成证明。$\square$

### 定理 5.5.12.
设 $K \subset \mathbb{R}^n$ 是紧集且 $\gamma \in \mathbb{R}_+$。假设 $\{f_k\}$ 是 $\mathrm{BV}(\mathbb{R}^n)$ 中的序列，满足 $\|Df_k\|(\mathbb{R}^n) \leq \gamma$ 且对 $k=1,2,\ldots$ 有 $\mathrm{spt}\, f_k \subset K$。存在 $f \in \mathrm{BV}(\mathbb{R}^n)$ 和子列 $\{f_{k_j}\}$ 满足
$$ \lim_{j\to\infty} \|f_{k_j}-f\|_{L^1(\mathbb{R}^n)}=0. $$

**证明.** 令 $\beta = \gamma[d(K)+1]$。选取磨光核 $\eta$ 和 $0 < \varepsilon < 1$。对 $k=1,2,\ldots$ 定义 $f_{k,\varepsilon} := \eta_\varepsilon * f_k$。由引理 5.5.10，
$$ \begin{aligned} \|f_{k,\varepsilon}-f_k\|_{L^1(\mathbb{R}^n)} &= \int_{\mathbb{R}^n} \left|\int_{\mathbb{R}^n} (\eta_\varepsilon(y)f_k(x-y)-\eta_\varepsilon(y)f_k(x))\,dy\right| dx \\ &\leq \int_{\mathbb{R}^n} \eta_\varepsilon(y) \left(\int_{\mathbb{R}^n} |f_k(x-y)-f_k(x)|\,dx\right) dy \\ &\leq \|Df_k\|(\mathbb{R}^n) \int_{B(0,\varepsilon)} \eta_\varepsilon(y)|y|\,dy \leq \varepsilon\beta. \end{aligned} $$

**断言.** 对每个 $\delta > 0$，存在子列 $\{f_{k_i}\}$ 使得
$$ \|f_{k_i}-f_{k_j}\|_{L^1(\mathbb{R}^n)} \leq \delta, \quad i,j=1,2,\ldots . $$

**断言的证明.** 令 $\varepsilon := \delta/(3\beta)$，前一不等式给出
$$ \sup_k \|f_{k,\varepsilon}-f_k\|_{L^1(\mathbb{R}^n)} \leq \frac{\delta}{3} \qquad (*) $$
对 $k=1,2,\ldots$。由引理 5.5.6 和推论 5.5.11，
$$ \begin{aligned} |f_{k,\varepsilon}(x)| &\leq \varepsilon^{-n} \int_{\mathbb{R}^n} \left|\eta\left(\frac{x-y}{\varepsilon}\right) f_k(y)\right| dy \\ &\leq \varepsilon^{-n} \|\eta\|_{L^\infty(\mathbb{R}^n)} \|f_k\|_{L^1(\mathbb{R}^n)} \leq \varepsilon^{-n} \|\eta\|_{L^\infty(\mathbb{R}^n)} \beta, \end{aligned} $$
$$ \begin{aligned} |Df_{k,\varepsilon}(x)| &= \left|(f_k * D\eta_\varepsilon)(x)\right| \leq \varepsilon^{-n} \left|\int_{\mathbb{R}^n} D\left[\eta\left(\frac{x-y}{\varepsilon}\right)\right] f_k(y)\,dy\right| \\ &\leq \varepsilon^{-n-1} \int_{\mathbb{R}^n} \left|D\eta\left(\frac{x-y}{\varepsilon}\right) f_k(y)\right| dy \\ &\leq \varepsilon^{-n-1} \|D\eta\|_{L^\infty(\mathbb{R}^n)} \|f_k\|_{L^1(\mathbb{R}^n)} \\ &\leq \varepsilon^{-n-1} \|D\eta\|_{L^\infty(\mathbb{R}^n)} \beta \end{aligned} $$
对 $k=1,2,\ldots$。最后两个不等式表明 $\{f_{k,\varepsilon}\}$ 一致有界且等度连续。Ascoli 定理 [64, 附录 A5] 蕴含


即 $\{f_{k,\epsilon}\}$ 有一个一致 Cauchy 子列。特别地，$\{f_{k,\epsilon}\}$ 有一个子列 $\{f_{k_i,\epsilon}\}$，使得对 $i, j = 1, 2, \dots$，

$$ \|f_{k_i,\epsilon} - f_{k_j,\epsilon}\|_{L^1(\mathbb{R}^n)} \le \|f_{k_i,\epsilon} - f_{k_j,\epsilon}\|_{L^\infty(\mathbb{R}^n)} \|B(K,1)\| < \frac{\delta}{3} $$

将此与 $(*)$ 结合即证明了该断言。

利用该断言，递归地构造 $\{f_k\}$ 的子列 $s_i = \{f_{i,k}\}$，使得 $s_{i+1}$ 是 $s_i$ 的子列，并且

$$ \|f_{i,j} - f_{i,k}\|_{L^1(\mathbb{R}^n)} \le 1/i, \quad i, j, k = 1, 2, \dots $$

显然，$\{f_{k,k}\}$ 是 $\{f_k\}$ 的一个在 $L^1(\mathbb{R}^n)$ 中 Cauchy 的子列。由于 $L^1(\mathbb{R}^n)$ 是完备的，$\{f_{k,k}\}$ 在 $L^1(\mathbb{R}^n)$ 中收敛到 $f \in L^1(\mathbb{R}^n)$。由命题 $5.1.7$ 知 $V(f) \le \gamma$，因此可见 $f \in BV(\mathbb{R}^n)$。

## 5.6. 逼近定理

设 $\mathcal{E}$ 是 $\Omega$ 的子集族，$A \subset \Omega$。我们定义

$$ St(A, \mathcal{E}) := \{E \in \mathcal{E} : A \cap E \neq \emptyset\} $$

回顾第 $2.2$ 节，$St(\{x\}, \mathcal{E}) = St(x, \mathcal{E})$ 对每个 $x \in \Omega$ 成立。若对每个 $x \in \Omega$，$St(x, \mathcal{E})$ 有限，则称族 $\mathcal{E}$ 为点有限的；若每个 $x \in \Omega$ 都有邻域 $U$ 使得 $St(U, \mathcal{E})$ 有限，则称其为局部有限的。若存在 $p \in \mathbb{N}$，使得对每个 $x \in \Omega$，$St(x, \mathcal{E})$ 至多包含 $p$ 个集合，则称族 $\mathcal{E}$ 为点-$p$-有限的。

**观察 5.6.1.** 设 $\mu$ 是 $\Omega$ 上的一个测度，且 $\mathcal{E}$ 是由 $\Omega$ 的 $\mu$ 可测子集组成的点-$p$-有限族。若 $A = \bigcup \mathcal{E}$，则 $\sum_{E \in \mathcal{E}} \mu(E) \le p\mu(A)$。

*证明.* 若 $\mathcal{A} \subset \mathcal{E}$ 是有限族，则 $\sum_{E \in \mathcal{A}} \chi_E \le p \chi_A$。因此

$$ \sum_{E \in \mathcal{A}} \mu(E) = \sum_{E \in \mathcal{A}} \int \chi_E \, d\mu \le p \int \chi_A \, d\mu = p\mu(A) $$

由于 $\mathcal{A}$ 的任意性，该观察成立。

若 $C \subset \mathbb{R}^n$ 是以 $x$ 为中心的立方体且 $\varepsilon > 0$，令 $C^\varepsilon := (1 + \varepsilon)\operatorname{int} C - x + x$。

注意 $C^\varepsilon$ 是与 $C$ 同心、直径为 $(1 + \varepsilon)d(C)$ 的开立方体，因此 $C \subset C^\varepsilon$。若 $\mathcal{C}$ 是立方体族，则令 $\mathcal{E}^\varepsilon := \{C^\varepsilon : C \in \mathcal{C}\}$。

### 引理 5.6.2（Whitney）

假设 $\partial\Omega \neq \emptyset$。存在一族互不重叠的二进立方体 $\mathcal{C}$，使得

- (i) $\Omega = \bigcup \mathcal{C}$；
- (ii) $d(C) < \operatorname{dist}(C, \partial\Omega) \le 4d(C)$ 对每个 $C \in \mathcal{C}$ 成立。

任何满足 (i) 和 (ii) 的互不重叠二进立方体族 $\mathcal{C}$ 都具有以下性质：

- (1) 若 $C, D \in \mathcal{C}$ 且 $C \cap D \neq \emptyset$，则
  $$ \frac{1}{4}d(D) \le d(C) \le 4d(D) $$
- (2) 对每个 $C \in \mathcal{C}$，属于 $\mathfrak{St}(C, \mathcal{C})$ 的立方体个数不超过 $N = (12)^n$。特别地，族 $\mathcal{C}$ 是点-$N$-有限的。
- (3) 若 $0 < \varepsilon \le 1/4$ 且 $C \in \mathcal{C}$，则 $C^\varepsilon \in \Omega$，且属于 $\mathfrak{St}(C^\varepsilon, \mathcal{C}^\varepsilon)$ 的立方体个数不超过 $N^2$。特别地，族 $\mathcal{C}^\varepsilon$ 是局部有限的。

*证明.* 回顾 $\mathcal{D}_k$ 表示所有 $k$-立方体的族，并令

$$ \mathcal{C}_k := \{C \in \mathcal{D}_k : C \subset \Omega \text{ and } 2^{-k}\sqrt{n} < \operatorname{dist}(C, \partial\Omega) \le 2^{-k+2}\sqrt{n}\} $$

其中 $k \in \mathbb{Z}$。存在一个互不重叠的族 $\mathcal{C} \subset \bigcup_{k \in \mathbb{Z}} \mathcal{C}_k$，其并集与 $\bigcup_{k \in \mathbb{Z}} \mathcal{C}_k$ 的并集相同。由 $\mathcal{C}_k$ 的定义，每个 $C \in \mathcal{C}$ 都满足条件 (ii)。取 $x \in \Omega$。存在唯一的 $k \in \mathbb{Z}$ 使得

$$ 2^{-k+1}\sqrt{n} < \operatorname{dist}(x, \partial\Omega) \le 2^{-k+2}\sqrt{n} $$

以及一个包含 $x$ 的 $k$-立方体 $C$。前一不等式蕴含

$$ 2^{-k}\sqrt{n} < \operatorname{dist}(C, \partial\Omega) \le 2^{-k+2}\sqrt{n} $$

因此 $C \cap \partial\Omega = \emptyset$。由于 $C$ 连通且 $x \in C \cap \Omega$，可知 $C \subset \Omega$。这就证明了条件 (i)。

(1) 设 $C, D \in \mathcal{C}$ 且 $C \cap D \neq \emptyset$。由条件 (ii)，

$$ d(D) < \operatorname{dist}(D, \partial\Omega) \le \operatorname{dist}(C, \partial\Omega) + d(C) \le 5d(C) $$

由于 $D$ 和 $C$ 是二进立方体，$d(D)/d(C) = 2^k$ 对某个 $k \in \mathbb{Z}$ 成立。由 $2^k < 5$ 可推出 $k \le 2$。因此 $d(D) \le 4d(C)$，由对称性，$d(C) \le 4d(D)$。

(2) 由性质 (1)，$\mathcal{C}$ 中与 $C \in \mathcal{C}$ 相交的最小立方体的直径为 $d(C)/4$。因此，$\mathfrak{St}(C, \mathcal{C})$ 中立方体的个数不超过与 $C$ 相邻的所有二进立方体的并集内直径为 $d(C)/4$ 的二进立方体的个数。由于与 $C$ 相邻的二进立方体有 $3^n$ 个，且每个这样的立方体包含 $4^n$ 个直径为 $d(C)/4$ 的二进立方体，故性质 (2) 成立。

(3) 取 $C \in \mathcal{C}$，根据性质 (1) 和 (2) 可观察到 $C^\varepsilon \subset \operatorname{int} \bigcup \mathfrak{St}(C, \mathcal{C}) \subset \Omega$。由此可推出，对每一对 $D, Q \in \mathcal{C}$，开立方体 $D^\varepsilon$ 与 $Q$ 相交当且仅当 $D \cap Q \neq \emptyset$。特别地，若 $D \in \mathcal{C}$ 不与

任何 $Q \in \mathfrak{St}(C, \mathcal{C})$ 相交，则对每个 $Q \in \mathfrak{St}(C, \mathcal{C})$ 有 $D^\varepsilon \cap Q = \emptyset$，从而 $D^\varepsilon \cap C^\varepsilon = \emptyset$。换言之，若 $D^\varepsilon \in \mathfrak{St}(C^\varepsilon, \mathcal{C}^\varepsilon)$，则对某个 $Q \in \mathfrak{St}(C, \mathcal{C})$ 有 $D \in \mathfrak{St}(Q, \mathcal{C})$。应用性质 (2) 即完成论证。$\square$

满足引理 5.6.2 中条件 (i) 和 (ii) 的二进立方体族 $\mathcal{C}$ 称为 $\Omega$ 的 Whitney 分割。我们将其用于用 $C^\infty$ 函数逼近 $\mathrm{BV}_{\mathrm{loc}}(\Omega)$ 中的函数（见下面的定理 5.6.3）。其他应用可参见 [70, 第 4 章]。

引理 5.6.2 中的数 $N=(12)^n$ 过大。通过更审慎的计数可以得到更好的估计。然而，重要的是 $N$ 是仅依赖于维数 $n$ 的有限数。

**定理 5.6.3.** 设 $f \in L^1_{\mathrm{loc}}(\Omega)$。存在属于 $C^\infty(\Omega)$ 的 $\{f_i\}$，使得
$$ \lim_i \|f_i - f\|_{L^1(\Omega)} = 0 \quad \text{and} \quad \lim_i V(f_i, \Omega) = V(f, \Omega) $$

*证明.* 令 $N=(12)^n$，并选取一个非空紧集 $C_0 \subset \Omega$，它将在下面指定。令 $U_0 := \Omega$，并令 $V_0 \subset \Omega$ 是包含 $C_0$ 的开集。取 $\Omega \setminus C_0$ 的一个 Whitney 分割 $\{C_k : k \in \mathbb{N}\}$，并定义

$$ U_k := C_k^{1/4} \quad \text{and} \quad V_k := C_k^{1/8}, \quad k=1, 2, \ldots $$

对 $V_k$ 的指示函数 $\chi_{V_k}$ 进行磨光，我们得到函数 $\psi_k \in C_c^\infty(\mathbb{R}^n)$，使得对 $k=0, 1, \ldots$ 有 $\chi_{C_k} \le \psi_k \le 1$ 且 $\operatorname{spt} \psi_k \subset U_k$。由引理 5.6.2 的 (3)，函数 $\psi = \sum_{k=0}^\infty \psi_k$ 属于 $C^\infty(\mathbb{R}^n)$，且对所有 $x \in \Omega$ 有 $1 \le \psi(x) \le N^2 + 1$。因此每个函数 $\varphi_k := \psi_k / \psi$ 都属于 $C_c^\infty(\Omega)$，且 $\sum_{k=0}^\infty \varphi_k = 1$。由于 $\{U_k : k=0, 1, \ldots\}$ 是局部有限族，$\sum_{k=0}^\infty D\varphi_k = 0$。

现在选取一个磨光核 $\eta$，并对每个 $\varphi \in L^1(\Omega; \mathbb{R}^m)$ 和每个 $\theta > 0$，令 $\varphi_\theta := \eta_\theta * \varphi$。取 $\varepsilon > 0$，并选取 $\varepsilon_k > 0$，使得对 $k=0, 1, \ldots$ 满足以下条件：

- (a) $\operatorname{spt}(f\varphi_k)_{\varepsilon_k} \subset U_k$；
- (b) $\|(f\varphi_k)_{\varepsilon_k} - f\varphi_k\|_{L^1(\Omega)} \le \varepsilon 2^{-k-1}$；
- (c) $\|(f D\varphi_k)_{\varepsilon_k} - f D\varphi_k\|_{L^1(\Omega)} \le \varepsilon 2^{-k-1}$。

由引理 5.6.2 的 (3)，族 $\{U_k : k=0, 1, \ldots\}$ 是局部有限的。因此由 (a)，$f^\varepsilon := \sum_{k=0}^\infty (f\varphi_k)_{\varepsilon_k}$ 属于 $C^\infty(\Omega)$。此外，由 (b)，
$$ \|f^\varepsilon - f\|_{L^1(\Omega)} \le \sum_{k=0}^\infty \|(f\varphi_k)_{\varepsilon_k} - f\varphi_k\|_{L^1(\Omega)} < \varepsilon $$

因此 $\lim_{\varepsilon \to 0} \|f^\varepsilon - f\|_{L^1(\Omega)} = 0$，且命题 5.1.7 表明
$$ V(f, \Omega) \le \liminf_{\varepsilon \to 0} V(f^\varepsilon, \Omega) \tag{*} $$

否则没有更多需要证明的内容，故假设 $V(f, \Omega) < \infty$。这蕴含 $f \in \mathrm{BV}_{\mathrm{loc}}(\mathbb{R}^n)$，我们选取 $C_0$ 使得 $\|Df\|(\Omega - C_0) < \varepsilon / N^2$。



设 \(v \in C_c^1(\Omega;\mathbb{R}^n)\) 满足 \(\|v\|_{L^\infty(\Omega;\mathbb{R}^n)} \le 1\)，我们计算如下：

$$\int_\Omega f^\varepsilon \operatorname{div} v \, dx = \sum_{k=0}^\infty \int_\Omega (f\varphi_k)_{\varepsilon_k} \operatorname{div} v \, dx = \sum_{k=0}^\infty \int_\Omega f\varphi_k \operatorname{div} v_{\varepsilon_k}$$
$$= \sum_{k=0}^\infty \int_\Omega f \operatorname{div}(\varphi_k v_{\varepsilon_k}) - \sum_{k=0}^\infty \int_\Omega f D\varphi_k \cdot v_{\varepsilon_k} = \Sigma_1 + \Sigma_2.$$

由于 \(\|\varphi_k v_{\varepsilon_k}\|_{L^\infty(\Omega;\mathbb{R}^n)} \le 1\) 且 \(\operatorname{spt}(\varphi_k v_{\varepsilon_k}) \subset U_k\)，

$$\Sigma_1 = \int_\Omega f \operatorname{div}(\varphi_0 v_{\varepsilon_0}) + \sum_{k=1}^\infty \int_\Omega f \operatorname{div}(\varphi_k v_{\varepsilon_k})$$
$$\le \|Df\|(\Omega) + \sum_{k=1}^\infty \|Df\|(U_k)$$
$$\le \|Df\|(\Omega) + N^2 \|Df\|(\Omega - C_0) \le \|Df\|(\Omega) + \varepsilon$$

依据引理 5.6.2、(3) 以及观察 5.6.1。条件 (c) 和等式 \(\sum_{k=0}^\infty D\varphi_k = 0\) 蕴含

$$\Sigma_2 = - \sum_{k=0}^\infty \int_\Omega f D\varphi_k \cdot v_{\varepsilon_k} + \sum_{k=0}^\infty \int_\Omega f D\varphi_k \cdot v$$
$$= \sum_{k=0}^\infty \int_\Omega \left[ -(f D\varphi_k)_{\varepsilon_k} + f D\varphi_k \right] \cdot v$$
$$\le \sum_{k=0}^\infty \|(f D\varphi_k)_{\varepsilon_k} - f D\varphi_k\|_{L^1(\Omega;\mathbb{R}^n)} < \varepsilon.$$

因此 \(\int_\Omega f^\varepsilon \operatorname{div} v \, dx \le \|Df\|(\Omega) + 2\varepsilon\)，由于 \(v\) 是任意的，

$$\mathbf{V}(f^\varepsilon,\Omega) \le \|Df\|(\Omega) + 2\varepsilon.$$

于是 \(f^\varepsilon \in BV(\Omega)\)，且由 $(*)$ 可知 \(\lim_{\varepsilon\to0} \|Df^\varepsilon\|(\Omega) = \|Df\|(\Omega)\)。 \(\square\)

## **5.7. 共面积公式**

W.H. Fleming 和 R. Rishel [34] 已经证明，函数 \(f \in L^1_{\mathrm{loc}}(\Omega)\) 的变差可以通过其水平集 \(\{f > t\}\) 的变差来计算。

**引理 5.7.1.** 存在 \(v_k \in C_c^1(\Omega;\mathbb{R}^n)\) 使得对 \(k=1,2,\ldots\) 有 \(\|v_k\|_{L^\infty(\Omega;\mathbb{R}^n)} \le 1\)，并且对于每个 \(f \in L^1_{\mathrm{loc}}(\Omega)\)，

$$\mathbf{V}(f,\Omega) := \sup \int_\Omega f(x) \operatorname{div} v_k(x) \, dx.$$

证明。由于 $C_c(\Omega)$ 在 $L^{\infty}$ 范数下是可分的，因此空间
$$B := \{\text{div } v : v \in C_c^1(\Omega;\mathbb{R}^n)\text{ 且 }\|v\|_{L^{\infty}(\Omega;\mathbb{R}^n)} \le 1\}$$
也是可分的。因此存在 $v_k \in C_c^1(\Omega;\mathbb{R}^n)$ 使得 $\|v_k\|_{L^{\infty}(\Omega;\mathbb{R}^n)} \le 1$，且集合 $\{\text{div } v_k : k \in \mathbb{N}\}$ 在 $B$ 中稠密。由于对于每个 $f \in L^{\infty}_{loc}(\Omega)$，

$$\phi : \varphi \mapsto \int_{\Omega} f(x)\varphi(x)\, dx : C_c(\Omega) \to \mathbb{R}$$

是 $C_c(\Omega)$ 中关于 $L^{\infty}$ 范数的连续线性泛函，集合 $\{\phi(\text{div } v_k) : k \in \mathbb{N}\}$ 在 $\phi(B)$ 中稠密，引理得证。

**推论 5.7.2.** *如果 $f$ 是定义在 $\Omega$ 上的可测函数，则*

$$t \mapsto \mathbf{V}(\{f > t\}, \Omega) : \mathbb{R} \to [0,\infty]$$

*是* $\mathcal{L}^1$ *可测函数。*

证明。集合 $E := \{(x,t) \in \Omega \times \mathbb{R} : f(x) - t > 0\}$ 是 $\mathbb{R}^{n+1}$ 的一个 $\mathcal{L}^{n+1}$ 可测子集。由于

$$\{(x,t) \in \Omega \times \mathbb{R} : \chi_{\{f>t\}}(x) > s\} = \begin{cases} \emptyset & \text{若 } s \ge 1, \\ E & \text{若 } 0 \le s < 1, \\ \Omega \times \mathbb{R} & \text{若 } s < 0. \end{cases}$$

$(x,t) \mapsto \chi_{\{f>t\}}(x) : \Omega \times \mathbb{R} \to \mathbb{R}$ 是一个 $\mathcal{L}^{n+1}$ 可测函数。给定 $v \in C_c^1(\Omega;\mathbb{R}^n)$ 和 $k \in \mathbb{N}$，函数 $(x,t) \mapsto \chi_{\{f>t\}}(x)\,\text{div}\,v(x)$ 属于 $L^1(\Omega \times [-k,k],\mathcal{L}^{n+1})$。由 Fubini 定理，函数

$$F : t \mapsto \int_{\Omega} \chi_{\{f>t\}}(x)\,\text{div}\,v(x)\, dx,$$

*在 $[-k,k]$ 中* $\mathcal{L}^1$ *几乎处处有定义，并且是* $\mathcal{L}^1$ *可测的。由于 $k$ 是任意的，* $F$ *是一个* $\mathcal{L}^1$ *可测函数，对几乎所有* $t \in \mathbb{R}$ *有定义，推论由引理 5.7.1 得出。*

**定理 5.7.3**（共面积公式） *如果 $f \in L^{1\infty}_{loc}(\Omega)$，则*

$$\mathbf{V}(f, \Omega) = \int_{\mathbb{R}} \mathbf{V}(\{f > t\}, \Omega)\, dt.$$

证明。*情形 1.* 设 $f \in C^1(\Omega)$ 且 $\|Df\|(\Omega) < \infty$。则

$$g : t \mapsto \int_{\{f<t\}} |Df(x)|\, dx$$

*是一个单调递增的实值函数，* $\lim_{t \to -\infty} g(t) = 0$ *，并且*

$$\int_{\mathbb{R}} g'(t)\, dt \le \lim_{t \to \infty} g(t) = \int_{\Omega} |Df(x)|\, dx = \|Df\|(\Omega).$$ $(*)$

存在一个 $L^1$ 零测集 $N \subset \mathbb{R}$ 使得 $|\{f=t\}|=0$ 且对于每个 $t\in\mathbb{R}-N$，$g'(t)$ 存在。固定 $t\in\mathbb{R}-N$，对 $h>0$ 定义

$$\varphi_h(s):=\begin{cases}0 & \text{若 } s\le t,\\1 & \text{若 } s\ge t+h,\\(s-t)/h & \text{若 } t<s<t+h.\end{cases}$$

选取 $v\in C_c^1(\Omega;\mathbb{R}^n)$ 使得 $\|v\|_{L^\infty(\Omega;\mathbb{R}^n)}\le 1$。由于 $\varphi_h\circ f\in Lip(\Omega)$ 且 $t\in\mathbb{R}-N$，分部积分给出

$$\int_\Omega (\varphi_h\circ f)\,\mathrm{div}\,v=-\int_\Omega (\varphi_h'\circ f)Df\cdot v=-\frac{1}{h}\int_{\{t<f<t+h\}}Df\cdot v\le \frac{1}{h}\int_{\{t\le f<t+h\}}|Df|=\frac{g(t+h)-g(t)}{h}$$

对所有 $h>0$。令 $h\to 0$，我们得到

$$\begin{aligned}g'(t)&\ge \lim_{h\to 0}\int_\Omega (\varphi_h\circ f)\,\mathrm{div}\,v\\&=\lim_{h\to 0}\int_{\{t<f<t+h\}}\frac{f-t}{h}\,\mathrm{div}\,v+\lim_{h\to 0}\int_{\{f\ge t+h\}}\mathrm{div}\,v\\&\ge -\lim_{h\to 0}\int_{\{t<f<t+h\}}|\mathrm{div}\,v|+\int_{\{f\ge t\}}\mathrm{div}\,v=\int_{\{f>t\}}\mathrm{div}\,v.\end{aligned}$$

由于 $v$ 是任意的，对于每个 $t\in\mathbb{R}-N$，$g'(t)\ge \mathbf{V}(\{f>t\},\Omega)$。由此及 $(*)$ 可得

$$\int_{\mathbb{R}} \mathbf{V}(\{f>t\},\Omega)\,dt\le \int_{\mathbb{R}} g'(t)\,dt\le \mathbf{V}(f,\Omega).$$

*情形 2.* 设 $f\in L^1_{\mathrm{loc}}(\Omega)$。由定理 5.6.3，存在序列 $\{f_k\}$ 属于 $C^\infty(\Omega)$ 使得

$$\lim \|f_k-f\|_{L^1(\Omega)}=0\quad\text{且}\quad\lim \|Df_k\|(\Omega)=\mathbf{V}(f,\Omega).\qquad (**)$$

如果 $t$ 位于值 $f_k(x)$ 和 $f(x)$ 之间，则

$$|\chi_{\{f_k>t\}}(x)-\chi_{\{f>t\}}(x)|=1;$$

否则 $|\chi_{\{f_k>t\}}(x)-\chi_{\{f>t\}}(x)|=0$。因此

$$\int_{\mathbb{R}} |\chi_{\{f_k>t\}}(x)-\chi_{\{f>t\}}(x)|\,dt=|f_k(x)-f(x)|,$$

并且对于 $k=1,2,\ldots$，Fubini 定理给出

$$\begin{aligned}\int_\Omega |f_k(x)-f(x)|\,dx&=\int_\Omega\left(\int_{\mathbb{R}}|\chi_{\{f_k>t\}}(x)-\chi_{\{f>t\}}(x)|\,dt\right)dx\\&=\int_{\mathbb{R}}\left(\int_\Omega |\chi_{\{f_k>t\}}(x)-\chi_{\{f>t\}}(x)|\,dx\right)dt.\end{aligned}$$

由 (**），存在 $\{f_k\}$ 的子序列（仍记为 $\{f_k\}$），使得

$$\lim \|\chi_{\{f_k>t\}}-\chi_{\{f>t\}}\|_{L^1(\Omega)} = 0$$

对 $L^1$ 几乎所有 $t \in \mathbb{R}$ 成立。鉴于命题 5.1.7，

$$\mathbf{V}(\{f>t\},\Omega) \leq \liminf\mathbf{V}(\{f_k>t\},\Omega)$$

对 $L^1$ 几乎所有 $t \in \mathbb{R}$ 成立。Fatou 引理和情形 1 得出

$$\begin{align*} \int_{\mathbb{R}} \mathbf{V}(\{f>t\},\Omega) \, dt \leq \liminf \int_{\mathbb{R}} \mathbf{V}(\{f_k>t\},\Omega) \, dt \\ \leq \lim \|Df_k\|(\Omega) = \mathbf{V}(f,\Omega). \end{align*}$$

为了完成论证，注意对于每个 $x \in \Omega$，$\quad$ (1)

$$f^+(x) = \int_0^\infty \chi_{[0,f^+(x))}(t) \, dt = \int_0^\infty \chi_{(f^+>t)}(x) \, dt. $$

给定 $v \in C_c^1(\Omega; \mathbb{R}^n)$ 使得 $\|v\|_{L^\infty(\Omega; \mathbb{R}^n)} \leq 1$，Fubini 定理蕴含

$$\begin{align*} \int_{\Omega} f^+(x) \, \mathrm{div}\, v(x) \, dx &= \int_{\Omega} \left(\int_0^\infty \chi_{(f^+>t)}(x) \, dt\right) \, \mathrm{div}\, v(x) \, dx \\ &= \int_0^\infty \left(\int_{\Omega} \chi_{(f^+>t)}(x) \, \mathrm{div}\, v(x) \, dx\right) \, dt \\ &\leq \int_0^\infty \mathbf{V}(\{f^+>t\},\Omega) \, dt. \end{align*}$$

由于 $v$ 是任意的，$\mathbf{V}(f^+,\Omega) \leq \int_0^\infty \mathbf{V}(\{f^+>t\},\Omega) \, dt$。类似地

$$\begin{align*} \mathbf{V}(f^-,\Omega) \leq \int_0^\infty \mathbf{V}(\{f^- > t\},\Omega) \, dt \\ = \int_{-\infty}^0 \mathbf{V}(\{f< t\},\Omega) \, dt = \int_{-\infty}^0 \mathbf{V}(\{f> t\},\Omega) \, dt, \end{align*}$$

因为 $\{f<t\} \cup \{f=t\} = \Omega-\{f>t\}$，且对于所有除了可数多个 $t \in \mathbb{R}$ 之外的 $t$，都有 $|\{f=t\}|=0$；参见命题 5.1.2 和引理 4.5.5。鉴于 (1)，定理得证：

$$\begin{align*} \int_{\mathbb{R}} \mathbf{V}(\{f>t\},\Omega) \, dt \leq \mathbf{V}(f,\Omega) \leq \mathbf{V}(f^+,\Omega) + \mathbf{V}(f^-,\Omega) \\ = \int_{\mathbb{R}} \mathbf{V}(\{f> t\},\Omega) \, dt. \end{align*}$$

**备注 5.7.4.** 上一个证明中的最后一个不等式表明

$$\mathbf{V}(|f|,\Omega) \leq \mathbf{V}(f^+,\Omega) + \mathbf{V}(f^-,\Omega) = \mathbf{V}(f,\Omega)$$




**命题 5.7.5.** 设 $f \in BV_{\mathrm{loc}}(\Omega)$。集合 $E_t = \{f > t\}$ 属于 $BV_{\mathrm{loc}}(\Omega)$ 对于 $\mathcal{L}^1$ 几乎所有 $t \in \mathbb{R}$，且

$$
\|Df\|(B)=\int_{\mathbb{R}}\|D\chi_{E_t}\|(B)\, dt \tag{5.7.1}
$$

对于每个 $\|Df\|$ 可测集 $B \subset \Omega$ 成立。

**证明.** 对于开集 $U \subset \Omega$，共面积定理和 (5.1.1) 蕴含

$$
\int_{\mathbb{R}}\mathbf{V}(E_t,U)\, dt=\|D(f\lfloor U)\|(U)=\|Df\|(U), \tag{*}
$$

因为 $E_t \cap U = \{f\lfloor U > t\}$。寻找开集 $\Omega_1 \subset \Omega_2 \subset \cdots \subset \Omega$ 使得 $\Omega = \cup_{k=1}^{\infty}\Omega_k$。由上述等式

$$
\int_{\mathbb{R}}\mathbf{V}(E_t,\Omega_k)\, dt=\|Df\|(\Omega_k)<\infty
$$

对于 $k=1,2,\ldots$ 成立。存在一个 $\mathcal{L}^1$ 零测集 $N \subset \mathbb{R}$ 使得 $\mathbf{V}(E_t,\Omega_k)<\infty$ 对于每个 $t \in \mathbb{R}-N$ 和 $k=1,2,\ldots$ 成立。若 $U \subset \Omega$ 是开集，则 $U$ 是某个 $\Omega_k$ 的子集，我们看出

$$
\mathbf{V}(E_t,U) \le \mathbf{V}(E_t,\Omega_k)<\infty \tag{**}
$$

对于每个 $t \in \mathbb{R}-N$ 成立。换句话说，$E_t \in BV_{\mathrm{loc}}(\Omega)$ 对于所有 $t \in \mathbb{R}-N$ 成立，且 (*) 表明等式 (5.7.1) 对每个开集 $U \subset \Omega$ 成立。

若 $K \subset \Omega$ 是紧集，存在开集递减序列 $U_j \subset \Omega$ 使得 $K = \cap_{j=1}^{\infty}U_j$。那么对于每个 $t \in \mathbb{R}-N$，$\|D\chi_{E_t}\|(U_j)$ 是收敛于 $\|D\chi_{E_t}\|(K)$ 的递减序列，且由 (**) 得

$$
\int_{\mathbb{R}}\|D\chi_{E_t}\|(K)\, dt=\lim_{j}\int_{\mathbb{R}}\|D\chi_{E_t}\|(U_j)\, dt=\lim_{j}\|Df\|(U_j)=\|Df\|(K).
$$

若 $S \subset \Omega$ 是 $\|Df\|$ 零测集，利用定理 1.3.1 (1) 寻找开子集 $\{V_k\}$ 的递减序列，使得 $S$ 包含于 $V = \cap_{k=1}^{\infty}V_k$ 且对于 $k=1,2,\ldots$ 有 $\|Df\|(V_k)<1/k$。由于

$$
\int_{\mathbb{R}}\|D\chi_{E_t}\|(V_1)=\|Df\|(V_1)<\infty,
$$

$\|D\chi_{E_t}\|(V_1)<\infty$ 对于 $\mathcal{L}^1$ 几乎所有 $t \in \mathbb{R}$ 成立，因此

$$
\int_{\mathbb{R}}\|D\chi_{E_t}\|(V)\, dt=\lim_{k}\int_{\mathbb{R}}\|D\chi_{E_t}\|(V_k)=\lim_{k}\|Df\|(V_k)=0.
$$

因此 $\|D\chi_{E_t}\|(S)=0$ 对于 $\mathcal{L}^1$ 几乎所有 $t \in \mathbb{R}$ 成立。

设 $B \subset \Omega$ 为 $\|Df\|$ 可测。根据定理 1.3.1 (2)，存在 $B$ 的紧子集递增序列 $\{K_j\}$ 使得集合

$S=B-\bigcup_{j=1}^{n} K_{j}$ 是 $\|D f\|$ 零测集。由前几段可知，

$$
\begin{aligned}
\int_{\mathbb{R}}\|D \chi_{E_{t}}\|(B) \, dt &= \lim _{j} \int_{\mathbb{R}}\|D \chi_{E_{j}}\|\left(K_{j}\right) \\
&= \lim _{j}\|D f\|\left(K_{j}\right)=\|D f\|(B).
\end{aligned}
$$

最后，若 $B\subset\Omega$ 是任意 $\|D f\|$ 可测集，我们对集合 $B\cap\Omega_{k}, k=1,2,\ldots$ 应用上一段的结果。 $\square$

## 5.8. 有界凸区域

若 $\Omega$ 有界且凸，空间 $B V(\Omega)$ 表现出额外的有用性质。此类性质对更大的开集族也依然成立 [1, 75]，例如对紧边界的利普希茨区域（见下文第 7.5 节）。然而，针对有界且凸的开集进行专门化已足够满足我们当前的任务，并简化了证明。

**引理 5.8.1.** *设 $\Omega$ 有界且凸，且 $g\in B V(\Omega)$。存在序列 $\left\{g_{k}\right\}$ 属于 $C^{\infty}(\Omega)\cap L i p(\Omega)$ 使得 $$\lim \|g_{k}-g\|_{L^{1}(\Omega)}=0 \text { 且 } \lim \|D g_{k}\|(\Omega)=\|D g\|(\Omega).$$*

**证明.** *平移 $\Omega$，我们可以假设 $0\in\Omega$。由定理 5.6.3 可知，存在序列 $\left\{f_{k}\right\}$ 属于 $C^{\infty}(\Omega)$ 使得 $$\lim \|f_{k}-g\|_{L^{1}(\Omega)}=0 \text { 且 } \lim \|D f_{k}\|(\Omega)=\|D g\|(\Omega). \quad(*)$$对于 $k=1,2,\ldots$ 和 $x\in\mathbb{R}^{n}$，令 $\phi_{k}(x):=k x /(k+1)$ 且 $\Omega_{k}:=\phi_{k}^{-1}(\Omega)$。由于 $\Omega$ 凸且有界，$\Omega\Subset\Omega_{k}$ 且函数 $h_{k} : x\to f_{k}\left[\phi_{k}(x)\right]:\Omega_{k}\to\mathbb{R}$ 属于 $C^{\infty}(\Omega_{k})$。因此 $g_{k}:=h_{k}\restriction\Omega$ 属于 $C^{\infty}(\Omega)\cap Lip(\Omega)$。特别地 $g_{k}\in L^{1}(\Omega)$，因为 $\Omega$ 有界。对于 $k=1,2,\ldots$，

$$
\begin{aligned}
\|f_{k}-g_{k}\|_{L^{1}(\Omega)} &= \int_{\Omega}\left|f_{k}(x)-f_{k}\left(\frac{k}{k+1} x\right)\right| d x \\
&= \int_{\Omega}\left|\int_{0}^{1} \frac{d}{d t} f_{k}\left(\frac{k+t}{k+1} x\right) d t\right| d x \\
&\leq \frac{1}{k+1} \int_{0}^{1}\left(\int_{\Omega}\left|x\right|\cdot\left|D f_{k}\left(\frac{k+t}{k+1} x\right)\right| d x\right) d t \\
&\leq \frac{1}{k+1} \int_{0}^{1}\left(\frac{k+1}{k+t}\right)^{n+1} d t\left(\int_{\Omega}\left|y\right|\cdot\left|D f_{k}\left(y\right)\right| d y\right) \\
&\leq \frac{1}{k+1}\cdot\left(\frac{k+1}{k}\right)^{n+1} d(\Omega)\|D f_{k}\|(\Omega),
\end{aligned}
$$

$$
\begin{aligned}
\|D g_{k}\|(\Omega) &= \int_{\Omega} |D[f_k(kx/(k+1))]| dx \\
&= ((k+1)/k)^{n-1} \int_{\phi_k(\Omega)} |Df_k(x)| dx \\
&\le ((k+1)/k)^{n-1} \|Df_k\|(\Omega)
\end{aligned}
$$

由富比尼定理和变量代换定理可知。这些不等式、(*) 以及命题 5.1.7 蕴含 $\lim \|g_k - g\|_{L^1(\Omega)} = 0$ 且

$$
\limsup \|D g_{k}\|(\Omega) \le \lim \|D f_{k}\|(\Omega) = \|D g\|(\Omega) \le \liminf \|D g_{k}\|(\Omega). \quad\square
$$

回顾 (5.1.2) 中定义的 $BV(\Omega)$ 上的范数

$$
\|f\|_{BV(\Omega)} = \|f\|_{L^1(\Omega)} + \|Df\|(\Omega)
$$

对每个 $f \in BV(\Omega)$ 成立。

**引理 5.8.2.** 设 $\Omega$ 凸，且 $U \subset \mathbb{R}^n$ 为开集使得 $\Omega \subset U$。存在常数 $\kappa > 0$ 使得每个 $g \in Lip(\Omega)$ 都有延拓 $h \in Lip(\mathbb{R}^n)$ 满足以下条件：

- (i) $\text{spt } h \subset U$，
- (ii) $\|h\|_{L^{\infty}(\mathbb{R}^n)} \le \|g\|_{L^{\infty}(\Omega)}$，
- (iii) $\|h\|_{BV(\mathbb{R}^n)} \le \kappa\|g\|_{BV(\Omega)}$。

**证明.** 选取 $z \in \Omega$，令 $\phi : \overline{\Omega} - \{z\} \to \mathbb{R}^n - \Omega$ 为从 $z$ 关于 $\partial\Omega$ 的径向反射。更精确地：对于 $x \in \Omega - \{z\}$，从 $z$ 发出且经过 $x$ 的射线

$$
\ell_x := \{z + t(x-z) : t \in \mathbb{R}_+\}
$$

与 $\partial\Omega$ 唯一相交于点 $x'$，且令 $\phi(x) := 2x' - x$。存在紧集 $K \subset \Omega$ 使得 $z \in \text{int } K$ 且开集 $V := \overline{\Omega} \cup \phi(\Omega - K)$ 满足 $\Omega \subset V \subset U$。限制 $\psi = \phi | (\Omega - K)$ 是从 $\Omega - K$ 到 $V - \overline{\Omega}$ 的利普希茨同胚。由于 $g$ 有延拓到 $\overline{\Omega}$ 的利普希茨函数（仍记为 $g$），

$$
g_1(x) := \begin{cases} g(x) & \text{if } x \in \overline{\Omega}, \\ g[\psi^{-1}(x)] & \text{if } x \in V - \overline{\Omega} \end{cases}
$$

定义了 $V$ 上的利普希茨函数 $g_1$，它延拓了 $g$ 且满足

$$
\|g_1\|_{L^{\infty}(V)} \le \|g\|_{L^{\infty}(\Omega)},
$$
$$
\|g_1\|_{L^1(V)} \le \beta\|g\|_{L^1(\Omega)}, \quad \|Dg_1\|_{L^1(V)} \le \beta\|Dg\|_{L^1(\Omega)} \quad (*)
$$

其中 $\beta > 0$ 是仅依赖于 $\text{Lip}(\psi)$ 的常数。选取开集 $V_1, V_2$ 使得 $\Omega \subset V_1 \subset V_2 \subset V$，并寻找 $\phi \in C^1(\mathbb{R}^n)$ 满足 $\chi_{V_1} \le \phi \le \chi_{V_2}$。我们立刻看出由公式定义的 $h : \mathbb{R}^n \to \mathbb{R}$

$$
h(x) := \begin{cases} g_1(x)\phi(x) & \text{if } x \in V, \\ 0 & \text{if } x \in \mathbb{R}^n - V \end{cases}
$$

是 $g$ 的利普希茨延拓，满足 (i) 和 (ii)。由不等式 (*) 得

$$
\begin{aligned}
\|h\|_{BV(\mathbb{R}^n)} &\le \|g_1\|_{L^1(V)} + \|D\varphi\|_{L^\infty(V)}\|g_1\|_{L^1(V)} + \|Dg_1\|_{L^1(V)} \\
&\le \beta [1 + \|D\varphi\|_{L^\infty(V)}] \|g\|_{L^1(\Omega)} + \beta \|Dg\|_{L^1(\Omega)} \\
&\le \kappa \|g\|_{BV(\Omega)}
\end{aligned}
$$

其中 $\kappa := \beta[1+\|D\varphi\|_{L^\infty(\mathbb{R}^n)}]$。

**定理 5.8.3.** 设 $U\subset \mathbb{R}^n$ 为开集，且 $\Omega\subset U$ 凸。存在常数 $\kappa>0$ 使得每个 $g\in BV(\Omega)$ 都有延拓 $h\in BV(\mathbb{R}^n)$ 满足 $\operatorname{spt} h \subset U$ 且 $\|h\|_{BV(\mathbb{R}^n)} \le \kappa\|g\|_{BV(\Omega)}$。

**证明.** 选取开集 $V$ 使得 $\Omega \Subset V \Subset U$。结合引理 5.8.1 和 5.8.2，寻找序列 $\{h_k\}$ 属于 $Lip(\mathbb{R}^n)$ 使得

- (i) $\lim \|h_k - g\|_{L^1(\Omega)}=0$ 且 $\lim \|Dh_k\|(\Omega)=\|Dg\|(\Omega)$，
- (ii) $\operatorname{spt} h_k \subset V$ 且对于 $k=1,2,\dots$ 有 $\|h_k\|_{BV(\mathbb{R}^n)} \le \kappa \|h_k\|_{BV(\Omega)}$。

由此可知 $\sup \|Dh_k\|(\mathbb{R}^n)<\infty$。由定理 5.5.12，序列 $\{h_k\}$ 存在子序列（仍记为 $\{h_k\}$）在 $L^1(\mathbb{R}^n)$ 中收敛到函数 $h\in BV(\mathbb{R}^n)$。结合 (i) 可知 $\{h_k\}$ 的子序列在 $\mathbb{R}^n$ 中几乎处处收敛到 $h$，且在 $\Omega$ 中几乎处处收敛到 $g$。通过对零测集重新定义 $h$，我们得到 $\operatorname{spt} h \subset U$ 且 $h\lfloor \Omega = g$。此外，

$$
\begin{aligned}
\|h\|_{BV(\mathbb{R}^n)} &= \|h\|_{L^1(\mathbb{R}^n)} + \|Dh\|(\mathbb{R}^n) \\
&\le \liminf \|h_k\|_{L^1(\mathbb{R}^n)} + \liminf \|Dh_k\|(\mathbb{R}^n) \\
&\le \liminf \|h_k\|_{BV(\mathbb{R}^n)} \\
&\le \kappa \lim \|h_k\|_{BV(\Omega)} = \kappa \|g\|_{BV(\Omega)}
\end{aligned}
$$

由命题 5.1.7 可知。 $\square$

**推论 5.8.4.** 设 $\Omega$ 有界且凸，且 $\{f_k\}$ 是 $BV(\Omega)$ 中的序列使得 $\sup_k \|f_k\|_{BV(\Omega)}<\infty$。存在 $\{f_k\}$ 的子序列在 $L^1(\Omega)$ 中收敛到函数 $f\in BV(\Omega)$。

**证明.** 选取开集 $U$ 使得 $\Omega \Subset U \subset \mathbb{R}^n$。利用定理 5.8.3，寻找 $h_k\in BV(\mathbb{R}^n)$ 使得 $h_k\lfloor \Omega = f_k$，$\operatorname{spt} h_k \subset U$，且 $\sup \|Dh_k\|(\mathbb{R}^n)<\infty$。

由定理 5.5.12，存在子序列 $\{h_{k_j}\}$ 和 $h\in BV(\mathbb{R}^n)$ 使得 $\lim \|h - h_{k_j}\|_{L^1(\mathbb{R}^n)}=0$。现在显然 $\{f_{k_j}\}$ 和 $f:=h\lfloor \Omega$ 满足推论的断言。 $\square$

**推论 5.8.5.** 设 $\Omega$ 有界。若 $f\in BV(\Omega)$ 有延拓到 $\mathbb{R}^n$ 的 $BV$ 函数，则它也有延拓到 $\mathbb{R}^n$ 的紧支 $BV$ 函数。

**证明.** 假设 $g\in BV(\mathbb{R}^n)$ 延拓 $f$，并选取包含 $\overline{\Omega}$ 的球 $U(0,r)$。

由定理 5.8.3，存在 $h\in BV(\mathbb{R}^n)$ 使得 $h\lfloor U = g\lfloor U$ 且 $\operatorname{spt} h \subset U(0,r+1)$。显然 $h$ 是 $f$ 所需的延拓。 $\square$



以下例子表明，推论 5.8.4 的各种假设不能省略。

### 例 5.8.6
给定一个非空、有界且凸的 $\Omega$，函数 $f_k := k\chi_{\Omega}|_{\Omega}$ 属于 $BV(\Omega)$，且对 $k = 1,2,\ldots$ 有 $\|D f_k\|(\Omega) = 0$。然而，由于 $\lim \|f_k\|_{L^1(\Omega)} = \infty$，$\{f_k\}$ 的任何子列都不在 $L^1(\Omega)$ 中收敛到函数 $f \in BV(\Omega)$。

### 例 5.8.7
令 $n = 1$。定义在区间 $\Omega = (0, \pi)$ 上的函数 $f_k(x) = \sin kx$ 属于 $BV(\Omega)$，直接计算表明，对 $k = 1,2,\ldots$ 有 $\|f_k\|_{L^1(\Omega)} = 2$ 和 $\|D f_k\|(\Omega) = 2k$。此外，对每个区间 $[a,b] \subset \Omega$，有 $\lim_{k\to\infty} \int_a^b f_k = 0$。若 $\{f_k\}$ 的某个子列在 $L^1(\Omega)$ 中收敛到 $f \in L^1(\Omega)$，则 $\|f\|_{L^1(\Omega)} = 2$，且对每个 $(a,b) \subset \Omega$ 有 $\int_a^b f = 0$，这是矛盾的。

### 例 5.8.8
假设 $n \ge 2$，并选取一个闭球 $B \subset \mathbb{R}^n$。令 $\Omega$ 为一族开球 $\{U_k \subset B : k \in \mathbb{N}\}$ 的并集，这些开球的闭包互不相交（参见例 5.2.6）。函数 $f_k := |U_k|^{-1} \chi_{U_k}|_{\Omega}$ 属于 $BV(\Omega)$，且对 $k = 1,2,\ldots$ 有 $\|f_k\|_{BV(\Omega)} = 1$。若某个 $\{f_{k_j}\}$ 在 $L^1(\Omega)$ 中收敛到 $f \in L^1(\Omega)$，则 $\|f\|_{L^1(\Omega)} = 1$，且 $\{f_{k_j}\}$ 的某个子列在 $\Omega$ 中几乎处处收敛到 $f$。由于对每个 $x \in \Omega$ 有 $\lim f_k(x) = 0$，我们得到矛盾。

### 命题 5.8.9
令 $\Omega$ 为任意集合，并令 $\{f_k\}$ 为 $L^1_{\text{loc}}(\Omega)$ 中的序列，使得对每个开球 $U \subset \Omega$ 有 $\lim \sup \|f_k\|_{BV(U)} < \infty$。则 $\{f_k\}$ 存在一个子列，在 $L^1_{\text{loc}}(\Omega)$ 中收敛，并且几乎处处收敛到函数 $f \in BV_{\text{loc}}(\Omega)$。

**证明.** 存在开球 $U_i \subset \Omega$ 使得 $\Omega = \bigcup_{i=1}^{\infty} U_i$。利用推论 5.8.4，递归构造 $\{f_k\}$ 的子列 $s_i = \{g_{i,k}\}$，使得 $s_{i+1}$ 是 $s_i$ 的子列，且 $\{g_{i,k}|_{U_i}\}$ 在 $L^1(U_i)$ 中收敛，并且几乎处处收敛到函数 $g_i \in BV(U_i)$。于是 $\{g_{k,k}\}$ 是 $\{f_k\}$ 的子列，且对 $i = 1,2,\ldots$，它在 $L^1(U_i)$ 中收敛，并且几乎处处收敛到 $g_i$。存在零测集 $N \subset \Omega$ 和定义在 $\Omega$ 上的函数 $f$，使得对每个 $x \in U_i \setminus N$ 和 $i = 1,2,\ldots$ 有 $f(x) = g_i(x)$。特别地，对所有 $x \in \Omega \setminus N$ 有 $\lim_{k\to\infty} g_{k,k}(x) = f(x)$。由于每个 $U \subset \Omega$ 都被有限多个球 $U_i$ 覆盖，可见 $f \in BV_{\text{loc}}(\Omega)$，且 $\lim g_{k,k} = f$ 在 $L^1_{\text{loc}}(\Omega)$ 中成立。$\square$

### 例 5.8.10
令 $\{B_k\}$ 为互不相交的闭球序列，每个半径为 1。则 $\{\chi_{B_k}\}$ 是 $BV(\mathbb{R}^n)$ 中的序列，它在 $L^1_{\text{loc}}(\mathbb{R}^n)$ 中收敛到 0，但在 $L^1(\mathbb{R}^n)$ 中不收敛，因为 $i \neq j$ 意味着
$$ \| \chi_{B_i} - \chi_{B_j} \|_{L^1(\mathbb{R}^n)} = |B_i| + |B_j| = 2n\alpha(n) > 0. $$
因此 $L^1_{\text{loc}}$ 收敛实质上弱于 $L^1$ 收敛。

## 5.9. 不等式

### 定义 5.9.1
令 $E$ 为满足 $0 < |E| < \infty$ 的可测集。$f \in L^1(E)$ 的*平均值*是数
$$ (f)_E := \frac{1}{|E|}\int_E f(x)\,dx. $$
在本书中，使用符号 $(f)_E$ 时，我们默认 $E$ 是满足 $0 < |E| < \infty$ 的可测集，且 $f \in L^1(E)$。

### 引理 5.9.2
令 $\Omega$ 有界且凸。存在 $\beta > 0$ 使得对每个 $f \in BV(\Omega)$，
$$ \|f - (f)_\Omega\|_{L^1(\Omega)} \le \beta \|Df\|(\Omega) $$
成立。

**证明.** 为导出矛盾，假设存在 $f_k \in BV(\Omega)$ 使得对 $k=1,2,\ldots$ 有
$$ \|f_k - (f_k)_\Omega\|_{L^1(\Omega)} > k\|Df_k\|(\Omega) \quad (*) $$
成立。定义 $g_k \in BV(\Omega)$ 为
$$ g_k(x) := \frac{f_k(x) - (f_k)_\Omega}{\|f_k - (f_k)_\Omega\|_{L^1(\Omega)}} $$
对每个 $x \in \Omega$，并注意到 $\|g_k\|_{L^1(\Omega)} = 1$，$\int_\Omega g_k = 0$，且由 $(*)$，
$$ \|Dg_k\|(\Omega) = \frac{\|Df_k\|(\Omega)}{\|f_k - (f_k)_\Omega\|_{L^1(\Omega)}} < \frac{1}{k}. \quad (**) $$
因此 $\sup \|g_k\|_{BV(\Omega)} \le 2$。由推论 5.8.4，存在 $g \in BV(\Omega)$ 和 $\{g_k\}$ 的子列，使得 $\lim \|g_k - g\|_{L^1(\Omega)} = 0$。我们推出 $\|g\|_{L^1(\Omega)} = 1$ 且 $\int_\Omega g(x)\,dx = 0$。由命题 5.1.7 和 $(**)$，
$$ \|Dg\|(\Omega) \le \liminf \|Dg_k\|(\Omega) = 0 $$
且由命题 5.5.9 得出矛盾。$\square$

若存在 $z \in C$（称为 $C$ 的*中心*），使得 $C = 2z - C$，则凸集 $C \subset \mathbb{R}^n$ 称为*中心对称*。对于这样的集合和 $r > 0$，我们令
$$ C_r := z + r(C-z). $$

### 推论 5.9.3
令 $\Omega$ 有界、凸且中心对称。存在 $\beta > 0$ 使得对每个 $r > 0$ 和每个 $f \in BV(\Omega_r)$，
$$ \|f - (f)_\Omega\|_{L^1(\Omega_r)} \le \beta r \|Df\|(\Omega_r). $$

**证明.** 由于这是我们的第一个缩放论证，我们详细给出。通过平移，我们可以假设 0 是 $\Omega$ 的中心。给定 $r>0$ 和 $f\in BV(\Omega_r)$，令 $\phi(x):=rx$ 且 $g:=f\circ\phi$。显然 $g\in L^1(\Omega)$，我们证明 $g\in BV(\Omega)$。为此，选取 $v\in C_c^1(\Omega;\mathbb{R}^n)$ 使得 $\|v\|_{L^\infty(\Omega;\mathbb{R}^n)}\le 1$，并注意到 $w:=v\circ\phi^{-1}$ 属于 $C_c^1(\Omega_r;\mathbb{R}^n)$ 且 $\|w\|_{L^\infty(\Omega_r;\mathbb{R}^n)}\le 1$。利用面积定理，
$$ \int_\Omega g\operatorname{div}v = r^{-n}\int_{\Omega_r}(g\circ\phi^{-1})\cdot[(\operatorname{div}v)\circ\phi^{-1}] $$
$$ = r^{-n}\int_{\Omega_r} f\cdot[r\operatorname{div}w]\le r^{-n+1}\|Df\|(\Omega_r). $$
$v$ 的任意性意味着 $\mathbf{V}(g,\Omega)\le r^{-n+1}\|Df\|(\Omega_r)<\infty$，这意味着 $g\in BV(\Omega)$。由面积定理和引理 5.9.2，
$$ \|f-(f)_{\Omega_r}\|_{L^1(\Omega_r)} = \|f-(g)_{\Omega}\|_{L^1(\Omega)} $$
$$ = r^n\|g-(g)_{\Omega}\|_{L^1(\Omega)} $$
$$ \le r^n\beta\|Dg\|(\Omega)\le r\beta\|Df\|(\Omega_r) $$
其中 $\beta>0$ 是与 $f$ 无关的常数。$\square$

### 引理 5.9.4
令 $E\subset\mathbb{R}^n$。若 $U$ 和 $U\cap E$ 是可测集，则对每个实数 $p\ge 1$，
$$ \min\{|U\cap E|,|U-E|\}^{1/2}\le 2\|\chi_E-(\chi_E)_U\|_{L^p(U)} $$
成立。

**证明.** 令 $I:=\int_U|\chi_E(x)-(\chi_E)_U|^p\,dx$ 并计算
$$ I=\int_{U\cap E}\left|\chi_E(x)-\frac{|U\cap E|}{|U|}\right|^p dx+\int_{U-E}\left|\chi_E(x)-\frac{|U\cap E|}{|U|}\right|^p dx $$
$$ =\left(1-\frac{|U\cap E|}{|U|}\right)^p|U\cap E|+\left(\frac{|U\cap E|}{|U|}\right)^p|U-E| $$
$$ =\left(\frac{|U-E|}{|U|}\right)^p|U\cap E|+\left(\frac{|U\cap E|}{|U|}\right)^p|U-E|. $$
若 $|U-E|\ge|U\cap E|$，则 $2|U-E|\ge|U\cap E|+|U-E|=|U|$，因此
$$ I\ge\left(\frac{|U-E|}{|U|}\right)^p|U\cap E|\ge\left(\frac12\right)^p|U\cap E|=\left(\frac12\right)^p\min\{|U\cap E|,|U-E|\}. $$
类似地，若 $|U\cap E|\ge|U-E|$，则 $2|U\cap E|\ge|U|$，因此
$$ I\ge\left(\frac{|U\cap E|}{|U|}\right)^p|U-E|\ge\left(\frac12\right)^p\min\{|U\cap E|,|U-E|\}. \quad \square $$

### 引理 5.9.5
令 $\Omega$ 为有界中心对称凸集。存在 $\beta>0$ 使得对每个 $r>0$ 和每个满足 $\Omega_r\cap E$ 可测的 $E\subset\mathbb{R}^n$，
$$ \min\{(\chi_E)_{\Omega_r},1-(\chi_E)_{\Omega_r}\}\le\beta\frac{2r}{|\Omega_r|}\mathbf{V}(E,\Omega_r) $$
成立。

**证明.** 选取 $r>0$ 和 $E \subset \mathbb{R}^{n}$ 使得 $\Omega_{r} \cap E$ 可测。由于 $\Omega_{r}$ 有界，$\chi_{E} \in BV(\Omega_{r})$。由引理 5.9.4（取 $p=1$）和推论 5.9.3，存在 $\beta > 0$ 使得
$$ \min \{ (\chi_{E})_{\Omega_{r}}, 1 - (\chi_{E})_{\Omega_{r}} \} = \frac{1}{|\Omega_{r}|} \min \{ |\Omega_{r} \cap E|, |\Omega_{r} - E| \} $$
$$ \leq \frac{2}{|\Omega_{r}|} \| \chi_{E} - (\chi_{E})_{\Omega_{r}} \|_{L^{1}(\Omega_{r})} $$
$$ \leq \beta \frac{2r}{|\Omega_{r}|} |D \chi_{E}|(\Omega_{r}) = \beta \frac{2r}{|\Omega_{r}|} \mathbf{V}(E, \Omega_{r}). \quad \square $$

### 定理 5.9.6（等周不等式）
令 $n \geq 2$。存在常数 $\gamma = \gamma(n) > 0$ 使得对每个可测集 $E$，
$$ \min \{ |E|, |\mathbb{R}^{n} - E| \}^{\frac{n-1}{n}} \leq \gamma \mathbf{V}(E). $$
若 $\mathbf{V}(E) < \infty$，则 $E$ 或 $\mathbb{R}^{n} - E$ 是 BV 集。

**证明.** 由于其他情况无需证明，假设 $\mathbf{V}(E) < \infty$。因此 $E \in \mathbf{BV}_{\text{loc}}(\mathbb{R}^{n})$，我们可以使用变差测度 $\|D \chi_{E}\|$。对于 $\mathbb{R}^{n}$ 中的 $x = (x_{1}, \ldots, x_{n})$ 和 $r > 0$，立方体
$$ Q_{x,r} := \prod_{i=1}^{n} (x_{i} - r, x_{i} + r) $$
是开中心对称凸集，且 $Q_{x,r} = x + Q_{0,1}$。根据引理 5.9.5 与 $Q_{0,1}$ 相关的常数 $\beta > 0$ 只依赖于维数 $n$。通过平移我们得到
$$ \min \{ (\chi_{E})_{Q_{x,r}}, 1 - (\chi_{E})_{Q_{x,r}} \} \leq \frac{\beta}{(2r)^{n-1}} \|D \chi_{E}\|(Q_{x,r}) \quad \quad (\ast) $$
对每个开立方体 $Q_{x,r}$。令 $Q_{s} := Q_{x,R}$，其中 $R := [ \frac{1}{2} \beta \mathbf{V}(E) ]^{\frac{1}{n-1}}$。对于这样的 $R$ 选取，不等式 $(\ast)$ 给出
$$ \min \{ (\chi_{E})_{Q_{s}}, 1 - (\chi_{E})_{Q_{s}} \} \leq \frac{1}{3 \mathbf{V}(E)} \|D \chi_{E}\|(Q_{s}) \leq \frac{1}{3}. $$
因此对每个 $x \in \mathbb{R}^{n}$，我们有两种互斥情形
$$ (\chi_{E})_{Q_{s}} < 1/2 \quad \text{or} \quad (\chi_{E})_{Q_{s}} > 1/2, $$
并且在某个 $x \in \mathbb{R}^{n}$ 成立的情形对所有 $x \in \mathbb{R}^{n}$ 都成立，因为 $x \mapsto (\chi_{E})_{Q_{s}} : \mathbb{R}^{n} \to [0, 1/2) \cup (1/2, 1]$ 是连续函数。若 $(\chi_{E})_{Q_{s}} < 1/2$，不等式 $(\ast)$ 意味着
$$ \frac{|Q_{s} \cap E|}{(2R)^{n}} = (\chi_{E})_{Q_{s}} \leq \frac{\beta}{(2R)^{n-1}} \|D \chi_{E}\|(Q_{s}), $$


等价地，$|Q_x \cap E| \le 2R\beta |D_X E|(Q_x)$。存在一个序列 $\{x_i\}$，使得 $\{Q_{x_i}\}$ 是一个几乎覆盖 $\mathbb{R}^n$ 的不相交族。因此

$$
|E| = \sum_{i=1}^{\infty} |Q_{x_i} \cap E| \le 2R\beta \sum_{i=1}^{\infty} |D_X E|(Q_{x_i}) \le 2R\beta \, V(E),
$$

而 $R$ 的选取给出 $|E| \le \gamma V(E)^{\frac{n-1}{n}}$，其中 $\gamma := 3^{\frac{1}{n}} \beta^{\frac{n-1}{n}}$。当 $(\chi_E)_{Q_x} > 1/2$ 时，不等式 $(*)$ 蕴含

$$
\frac{|Q_x - E|}{(2R)^n} = 1 - (\chi_E)_{Q_x} \le \frac{\beta}{(2R)^{n-1}} |D_X E|(Q_x),
$$

等价地，$|Q_x - E| \le 2R\beta |D_X E|(Q_x)$。按前一种情形继续推理，我们得到 $|\mathbb{R}^n - E| \le \gamma V(E)^{\frac{n-1}{n}}$。$\square$

**推论 5.9.7。** 设 $n \ge 2$。若 $E \subset \mathbb{R}^n$ 且 $P(E) < \infty$，则 $E$ 或 $\mathbb{R}^n - E$ 具有有限测度。

该推论可由命题 4.5.3 和注 4.6.8 推出。集合 $\mathbb{R}_+ \subset \mathbb{R}^1$ 表明该结论在一维时不成立。

**定理 5.9.8**（Sobolev 不等式）。设 $n \ge 2$，并令 $\gamma$ 为等周不等式中的常数。若 $f \in BV(\mathbb{R}^n)$，则

$$
\|f\|_{L^{\frac{n}{n-1}}(\mathbb{R}^n)} \le \gamma \|Df\|(\mathbb{R}^n).
$$

**证明。** 首先假设 $f \ge 0$。对 $t \in \mathbb{R}_+$，函数 $f_t := \min\{f,t\}$ 属于 $L^{\frac{n}{n-1}}(\mathbb{R}^n)$。事实上，

$$
\begin{aligned}
\int_{\mathbb{R}^n} [f_t(x)]^{\frac{n}{n-1}} dx
&= \int_{\{f<t\}} [f_t(x)]^{\frac{n}{n-1}} dx + \int_{\{f\ge t\}} [f_t(x)]^{\frac{n}{n-1}} dx \\
&\le \int_{\{f<t\}} f(x) dx + t^{\frac{n}{n-1}} |\{f \ge t\}| \\
&\le \left(1 + t^{\frac{n}{n-1}}\right) \int_{\mathbb{R}^n} f(x) dx < \infty.
\end{aligned}
$$

因此 $g : t \mapsto \|f_t\|_{L^{\frac{n}{n-1}}(\mathbb{R}^n)}$ 是定义在 $\mathbb{R}_+$ 上的递增实值函数，$g(0)=0$，且 $\lim_{t\to\infty} g(t) = \|f\|_{L^{\frac{n}{n-1}}(\mathbb{R}^n)}$。若 $h>0$，则

$$
\begin{aligned}
g(t+h) - g(t)
&= \|f_{t+h}\|_{L^{\frac{n}{n-1}}(\mathbb{R}^n)} - \|f_t\|_{L^{\frac{n}{n-1}}(\mathbb{R}^n)} \\
&\le \|f_{t+h} - f_t\|_{L^{\frac{n}{n-1}}(\mathbb{R}^n)}
\le \|h\mathbf{1}_{\{f>t\}}\|_{L^{\frac{n}{n-1}}(\mathbb{R}^n)} \\
&= h |\{f > t\}|^{\frac{n-1}{n}}.
\end{aligned}
$$

这连同等周不等式给出

$$
0 \le g'(t) \le |\{f > t\}|^{\frac{n-1}{n}} \le \gamma V(\{f > t\})
$$

对几乎所有 \(t\ge 0\)。由余面积定理（定理 5.7.3），

\[\|f\|_{L^{\frac{n}{n-1}}(\mathbb R^n)} = \int_0^\infty g'(t)\,dt \le \gamma \int_0^\infty \mathbf V(\{f>t\})\,dt = \gamma \mathbf V(f).\]

若 $f$ 是任意的，则注 5.7.4 蕴含

\[\|f\|_{L^{\frac{n}{n-1}}(\mathbb R^n)} \le \|f^+\|_{L^{\frac{n}{n-1}}(\mathbb R^n)} + \|f^-\|_{L^{\frac{n}{n-1}}(\mathbb R^n)} = \gamma \mathbf V(f^+) + \gamma \mathbf V(f^-) = \gamma \mathbf V(f) = \|Df\|(\mathbb R^n). \quad \square\]

以下推论改进了推论 5.5.11。

**推论 5.9.9。** 若 \(f\in BV(\mathbb R^n)\) 具有紧支集，则

\[\|f\|_{L^1(\mathbb R^n)} \le \gamma [\operatorname{spt} f]^{\frac1n} \|Df\|(\mathbb R^n)\]

其中 \(\gamma=\gamma(n)>0\)。

证明。选取包含 \(\operatorname{spt} f\) 的开集 \(U\subset\mathbb R^n\)。若 \(n\ge 2\)，则 Hölder 不等式与 Sobolev 不等式给出

\[\|f\|_{L^1(\mathbb R^n)} = \|f\|_{L^1(U)} \le \|1\|_{L^{\frac{n}{n-1}}(U)} \|f\|_{L^n(U)} = |U|^{\frac1n} \|f\|_{L^{\frac{n}{n-1}}(U)} \le \gamma(n) |U|^{\frac1n} \|Df\|(\mathbb R^n)\]

其中 \(\gamma(n)\) 是等周不等式中的常数。令 \(n=1\)。若 \(g\in C_c^1(\mathbb R)\)，则 \(g(t)=\int_{-\infty}^t g'\)。因此 \(|g(t)|\le \int_{\mathbb R}|g'|\)，且

\[\|g\|_{L^1(U)} \le |U| \int_U |g'| = |U|\cdot \|Dg\|(U)\]

只要 \(\operatorname{spt} g\subset U\)。据此，由定理 5.6.3，\(\|f\|_{L^1(U)}\le |U|\cdot \|Df\|(U)\)，因为 \(f\llcorner U\) 属于 \(BV(U)\)。因此取 \(\gamma(1)=1\)，

\[\|f\|_{L^1(U)} \le \gamma(n) |U|^{\frac1n} \|Df\|(\mathbb R^n)\]

在每个维数 \(n\ge 1\) 时成立。该推论由 \(U\) 的任意性以及定理 1.3.1，(1) 推出。\(\square\)

**例 5.9.10。** 假设 \(n\ge 2\)，并令 \(\Omega\) 是一个有界集，它是互不相交的开球 \(U_k=U(x_k,k^{-2})\)，\(k=1,2,\ldots\) 的并。对每个 \(x\in U_k\)，令 \(f(x)=k^{2n-2}\)，由此定义函数 \(f\in BV(\Omega)\)。由于

\[\int_{U_k} f^{\frac{n}{n-1}}(x)\,dx = \alpha(n) > 0,\]

可见 \(\|f\|_{L^{\frac{n}{n-1}}(U)}=\infty\)。假设 \(f\) 有延拓 \(g\in BV(\mathbb R^n)\)。由推论 5.8.5，我们可以假设 \(g\) 具有紧支集，于是由 Sobolev 不等式得到矛盾：

\[\infty = \|f\|_{L^{\frac{n}{n-1}}(U)} \le \|g\|_{L^{\frac{n}{n-1}}(\mathbb R^n)} \le \gamma \|Dg\|(\mathbb R^n) < \infty.\]

**定理 5.9.11（Poincaré 不等式）。** 设 $n \ge 2$，并令 $\Omega$ 是凸的、有界的且中心对称的。存在 $\theta > 0$，使得
$$\|f - (f)_U\|_{L^{\frac{n}{n-1}}(U)} \le \theta \|Df\|(U)$$
对每个 $U = x + \Omega_r$ 和每个 $f \in BV(U)$ 成立。

证明。若 $g$ 是 $\Omega$ 中的 $BV$ 函数，则 $g - (g)_\Omega$ 也是。由定理 5.8.3，$g - (g)_\Omega$ 具有紧支集的延拓 $h \in BV(\mathbb{R}^n)$，使得
$$\|h\|_{BV(\mathbb{R}^n)} \le \kappa \|g - (g)_\Omega\|_{BV(\Omega)}$$

其中 $\kappa > 0$ 是与 $g$ 无关的常数。由 Sobolev 不等式和引理 5.9.2，我们得到

$$\begin{aligned}
\|g - (g)_\Omega\|_{L^{\frac{n}{n-1}}(\Omega)} &= \|h\|_{L^{\frac{n}{n-1}}(\mathbb{R}^n)} \le \gamma \|Dh\|(\mathbb{R}^n) \\
&\le \gamma \|h\|_{BV(\mathbb{R}^n)} \le \gamma \kappa \|g - (g)_\Omega\|_{BV(\Omega)} \\
&= \gamma \kappa \big[ \|g - (g)_\Omega\|_{L^1(\Omega)} + \|Dg\|(\Omega) \big] \\
&\le \gamma \kappa (\beta + 1) \|Dg\|(\Omega).
\end{aligned}$$

这里 $\gamma = \gamma(n) > 0$ 和 $\beta > 0$ 是与 $g$ 无关的常数，常数 $\theta := \gamma\kappa(\beta + 1)$ 也与 $g$ 无关。

令 $U = x + \Omega_r$ 且 $f \in BV(U)$。由平移不变性，我们可以假设 $x = 0$。对于映射 $\phi : x \mapsto rx : \Omega \to \Omega_r$，类似于推论 5.9.3 证明中使用的尺度论证表明 $g = f \circ \phi$ 属于 $BV(\Omega)$，且 $\|Dg\|(\Omega) \le r^{n-1} \|Df\|(\Omega_r)$。因此由上一段，

$$\|g - (g)_\Omega\|_{L^{\frac{n}{n-1}}(\Omega)} \le \theta \|Dg\|(\Omega) \le r^{-n+1} \|Df\|(\Omega_r)$$

成立。由于面积定理给出

$$\|g - (g)_\Omega\|_{L^{\frac{n}{n-1}}(\Omega)} = \|(f - (f)_{\Omega_r})\|_{L^{\frac{n}{n-1}}(\Omega)} = r^{-n+1} \|f - (f)_{\Omega_r}\|_{L^{\frac{n}{n-1}}(\Omega_r)},$$

Poincaré 不等式得证。$\square$

**定理 5.9.12（相对等周不等式）。** 设 $n \ge 2$，并令 $\Omega$ 是有界的、凸的且中心对称的。存在 $\eta > 0$，使得
$$\min\{|U \cap E|, |U - E|\}^{\frac{n-1}{n}} \le \eta |D\chi_{E \cap U}|(U)$$
对每个 $U = x + \Omega_r$ 和每个满足 $E \cap U \in BV(U)$ 的集合 $E \subset \mathbb{R}^n$ 成立。

证明。由引理 5.9.4 取 $p = \frac{n}{n-1}$，以及 Poincaré 不等式，
$$\min\{|U \cap E|, |U - E|\}^{\frac{n-1}{n}} \le 2\| \chi_E - (\chi_E)_U \|_{L^{\frac{n}{n-1}}(U)} \le 2\theta \|D\chi_{E \cap U}\|(U)$$
其中 $\theta > 0$ 是 Poincaré 不等式中出现的常数。$\square$

**推论 5.9.13。** 设 $n \ge 2$，并令 $U \subset \mathbb{R}^n$ 是开球或立方体的内部。存在 $\kappa = \kappa(n) > 0$，使得
$$\|f - (f)_U\|_{L^{n/(n-1)}(U)} \le \kappa \|Df\|(U),$$
$$\min\{|U \cap E|, |U - E|\}^{\frac{n-1}{n}} \le \kappa \|D\chi_{E\cap U}\|(U)$$
对每个 $f \in BV(U)$ 和每个满足 $E \cap U \in BV(U)$ 的集合 $E \subset \mathbb{R}^n$ 成立。

**证明。** 令 $\kappa$ 为与球 $U = U(0,1)$ 和立方体 $Q = (0,1)^n$ 分别关联的 Poincaré 不等式与相对等周不等式中的常数 $\theta_U, \theta_Q$ 以及 $\eta_U, \eta_Q$ 中的最大者。由于 $\mathbb{R}^n$ 中每个开球都具有 $x + U_r$ 的形式，每个开立方体都具有 $x + Q_r$ 的形式，该推论由定理 5.9.11 和 5.9.12 推出。$\square$

考虑 $U_s := (-s,s)$ 和 $E_{s,t} := (0,s+t)$（$s,t \in \mathbb{R}_+$）表明，当 $n = 1$ 时相对等周不等式不提供直接信息。关于等周不等式的更详细处理，我们参见 [75, 第 5.11 节] 和 [1, 第 3.4 节]。

**引理 5.9.14。** 若 $E \in BV_{\mathrm{loc}}(\Omega)$，则对每个 $x \in \partial_* E \cap \Omega$，
$$\limsup_{r\to 0} \frac{\|D\chi_E\|[B(x,r)]}{r^{n-1}} > 0.$$

**证明。** 选取 $x \in \partial_* E \cap \Omega$，并注意数
$$t := \limsup_{r\to 0} \frac{|B(x,r)\cap E|}{|B(x,r)|} \quad \text{且} \quad s := \limsup_{r\to 0} \frac{|B(x,r)-E|}{|B(x,r)|}$$
是正的。由推论 5.9.13，

$$\frac{\|D\chi_E\|[U(x,r)]}{r^{n-1}} \ge \frac{\alpha(n)^{\frac{n-1}{n}}}{\kappa} \min\left\{ \frac{|B(x,r)\cap E|}{|B(x,r)|}, \frac{|B(x,r)-E|}{|B(x,r)|} \right\}^{\frac{n-1}{n}}$$
只要 $U(x,r) \subset \Omega$。因此
$$\limsup_{r\to 0} \frac{\|D\chi_E\|[B(x,r)]}{r^{n-1}} \ge \limsup_{r\to 0} \frac{\|D\chi_E\|[U(x,r)]}{r^{n-1}}$$
$$= \frac{\alpha(n)^{\frac{n-1}{n}}}{\kappa} \min\{t,s\}^{\frac{n-1}{n}} > 0. \quad \square$$

**定义 5.9.15。** 若 $\mu$ 和 $\nu$ 是开集 $\Omega \subset \mathbb{R}^n$ 中的测度，我们称 $\nu$ *关于 $\mu$ 绝对连续*，并写作 $\nu \ll \mu$，如果对 $\Omega$ 中的每个 $E$，$\mu(E) = 0$ 蕴含 $\nu(E) = 0$。若 $\nu$ 是 $\Omega$ 中的 $\mathbb{R}^m$ 值测度，只要 $\|\nu\| \ll \mu$，我们称 $\nu$ 关于 $\mu$ 绝对连续，并再次写作 $\nu \ll \mu$。$\Omega$ 中相对于 $\Omega$ 内的 Lebesgue 测度 $\mathcal{L}^n$ *绝对连续* 的测度或 $\mathbb{R}^m$ 值测度称为 *绝对连续的*。



## 5.10. Lipschitz 映射

**命题 5.9.16.** 对于任意 $E \in BV_{\mathrm{loc}}(\Omega)$，
$$\mathcal{H}^{n-1}\llcorner(\partial_* E \cap \Omega) \ll \|D\chi_E\|\llcorner(\partial_* E \cap \Omega).$$

**证明。** 选取 $A \subset \partial_* E \cap \Omega$ 使得 $\|D\chi_E\|(A)=0$。令
$$A_k := \left\{ x \in A : \limsup_{r\to 0} \frac{\|D\chi_E\|[B(x,r)]}{r^{n-1}} > \frac{1}{k} \right\},$$
引理 5.9.14 表明 $A = \bigcup_{k=1}^\infty A_k$。固定 $k \in \mathbb{N}$，并选取 $\varepsilon > 0$。根据定理 1.3.1 (1)，存在开集 $U \subset \Omega$ 使得 $A_k \subset U$ 且 $\|D\chi_E\|(U) < \varepsilon$。选取 $\delta > 0$，并用 $\mathfrak{B}$ 表示所有满足以下条件的闭球 $B(x,r) \subset U$ 的族：
$$x \in A_k, \quad 0 < r < \delta/10, \quad \text{且} \quad \|D\chi_E\|[B(x,r)] \ge r^{n-1}/k.$$

由 Vitali 定理（定理 4.3.2），存在 $\mathfrak{B}$ 中不相交的球 $B(x_i,r_i)$，使得 $A_k \subset \bigcup_i B(x_i,5r_i)$。因此
$$\mathcal{H}^{n-1}_\delta(A_k) \le \sum_i \alpha(n-1)(5r_i)^{n-1}$$
$$\le 5^{n-1}k\alpha(n-1)\sum_i \|D\chi_E\|[B(x_i,r_i)]$$
$$\le 5^{n-1}k\alpha(n-1)\|D\chi_E\|(U) < 5^{n-1}k\alpha(n-1)\varepsilon.$$

由于 $\delta$ 和 $\varepsilon$ 是任意的，$\mathcal{H}^{n-1}(A_k)=0$，命题得证。 $\square$

在本节中，$\phi = (f_1,\ldots,f_n)$ 是从 $\mathbb{R}^n$ 到 $\mathbb{R}^n$ 的 Lipschitz 映射。设 $g \in L^1(\mathbb{R}^n)$。由于 $g \operatorname{sign} \det D\phi$ 属于 $L^1(\mathbb{R}^n)$，根据面积定理（定理 1.5.6），函数
$$\phi_\# g : y \mapsto \sum \{ g(x)[\operatorname{sign} \det D\phi(x)] : x \in \phi^{-1}(y) \} \tag{5.10.1}$$
属于 $L^1(\mathbb{R}^n)$。事实上，不等式 (1.5.2) 蕴含
$$\|\phi_\# g\|_{L^1(\mathbb{R}^n)} \le \int_{\mathbb{R}^n} \sum_{x \in \phi^{-1}(y)} |g(x)|\,dy$$
$$= \int_{\mathbb{R}^n} |g(x)| J_\phi(x)\,dx \le (\operatorname{Lip} \phi)^n \|g\|_{L^1(\mathbb{R}^n)}. \tag{5.10.2}$$

我们将证明如果 $g \in BV(\mathbb{R}^n)$ 具有紧支集，则 $\phi_\# g \in BV(\mathbb{R}^n)$。为此，记 $\operatorname{adj} D\phi$ 为 $D\phi$ 的伴随矩阵，并回顾
$$(\operatorname{adj} D\phi) \cdot D\phi = D\phi \cdot (\operatorname{adj} D\phi) = (\det D\phi) I \tag{5.10.3}$$
其中 $I$ 是 $n \times n$ 单位矩阵 [40, 第 5.4 节]。

**引理 5.10.1.** 设 \(u \in C^1(\mathbb{R}^n;\mathbb{R}^n)\) 且 \(v = (\operatorname{adj} D\phi)(u \circ \phi)\)。则
\[ -\int_{\mathbb{R}^n} v\cdot d(Dg)=\int_{\mathbb{R}^n} g(x)[\det D\phi(x)](\operatorname{div}u)[\phi(x)]\,dx. \]
对每个具有紧支集的 \(g \in BV(\mathbb{R}^n)\) 成立。

**证明。** 首先假设 \(\phi \in C^2(\mathbb{R}^n;\mathbb{R}^n)\)。对于 \(i,j=1,\ldots,n\)，记 \(\operatorname{adj}D\phi\) 的元素为 \(a_{i,j}\)，使得向量场
\[ R_i=(a_{i,1},\ldots,a_{i,n}) \quad \text{和} \quad C_j=(a_{1,j},\ldots,a_{n,j}) \]
分别是 \(\operatorname{adj}D\phi\) 的第 \(i\) 行和第 \(j\) 列。通过直接但繁琐的计算可证 \(\operatorname{div}C_j=0\) 对 \(j=1,\ldots,n\) 成立。令 \(u=(u_1,\ldots,u_n)\) 且 \(v=(v_1,\ldots,v_n)\)，我们计算
\[
\begin{aligned}
\operatorname{div} v &= \sum_i [D_i R_i \cdot (u\circ\phi)+R_i\cdot D_i(u\circ\phi)]\\
&= \sum_i\sum_j D_i a_{i,j}u_j+\sum_i R_i\cdot D_i(u\circ\phi)\\
&= \sum_j u_j\operatorname{div}C_j+\sum_i R_i\cdot D_i(u\circ\phi)\\
&= \sum_i R_i\cdot\left(\sum_k[(D_k u)\circ\phi]D_i f_k\right)\\
&= \sum_i\sum_j a_{i,j}\sum_k[(D_k u_j)\circ\phi]D_i f_k\\
&= \sum_j\sum_k[(D_k u_j)\circ\phi]\sum_i a_{i,j}D_i f_k\\
&= \sum_j\sum_k[(D_k v_j)\circ\phi]C_j\cdot Df_k\\
&= \sum_j[(D_j u_j)\circ\phi](\det D\phi)=(\det D\phi)[(\operatorname{div}u)\circ\phi];
\end{aligned}
\]
倒数第二个等式由 (5.10.3) 得出。由于 \(g\) 具有紧支集，定理 5.5.1 蕴含
\[
-\int_{\mathbb{R}^n} v\cdot d(Dg)
= \int_{\mathbb{R}^n} g(x)\operatorname{div}v(x)\,dx
= \int_{\mathbb{R}^n} g(x)[\det D\phi(x)](\operatorname{div}u)[\phi(x)]\,dx.
\]
如果 \(\phi\) 仅仅是 Lipschitz 的，选取磨光子 \(\eta\) 并定义 \(\phi_k := \eta_{1/k} * \phi\) 和 \(w_k := (\operatorname{adj}D\phi_k)(u\circ\phi_k)\)，\(k=1,2,\ldots\)。根据证明的第一部分，
\[
-\int_{\mathbb{R}^n} w_k\cdot d(Dg)=\int_{\mathbb{R}^n} g(x)[\det D\phi_k(x)](\operatorname{div}u)[\phi_k(x)]\,dx
\]
对 $k = 1, 2, \dots$ 成立。由于收敛性 $\phi_k \to \phi$ 和 $D\phi_k \to D\phi$ 在 $\mathrm{sp}t\, g$ 的某个紧致邻域内是一致的，所需的等式得证。 $\square$

**定理 5.10.2.** 如果 $g \in BV(\mathbb{R}^n)$ 具有紧支集，则
$$\mathbf{V}(\phi_\# g) \le (\mathrm{Lip}\, \phi)^{n-1} ||Dg||(\mathbb{R}^n);$$
特别地 $\phi_\# g \in BV(\mathbb{R}^n)$。

**证明。** 选取 $u \in C^1(\mathbb{R}^n; \mathbb{R}^n)$ 使得 $||u||_{L^\infty(\mathbb{R}^n;\mathbb{R}^n)} \le 1$。如果
$$v = [\mathrm{adj}\, D\phi](u \circ \phi),$$
则根据线性映射的极分解定理 [29, 第 3.2 节, 定理 2]，有 $||v||_{L^\infty(\mathbb{R}^n;\mathbb{R}^n)} \le (\mathrm{Lip}\, \phi)^{n-1}$。由于
$$\phi_\# g(y)\, \mathrm{d}v\, u(y) = \sum \left\{ g(x) \big[ \, \mathrm{sign}\, \mathrm{det}\, D\phi(x) \, \big] \, (\mathrm{div}\, u) \, [\phi(x)] \, : \, x \in \phi^{-1}(y) \right\}$$
对每个 $y \in \mathbb{R}^n$ 成立，面积定理和引理 5.10.1 得出
$$\begin{aligned}
\int_{\mathbb{R}^n} \phi_\# g(y)\, \mathrm{d}v\, u(y)\, \mathrm{d}y &= \int_{\mathbb{R}^n} g(x) \big[ \, \mathrm{sign}\, \mathrm{det}\, D\phi(x) \, \big] \, (\mathrm{div}\, u) \, [\phi(x)] \, J_\phi(x)\, \mathrm{d}x \\
&= \int_{\mathbb{R}^n} g(x) \, \mathrm{det}\, D\phi(x) \, (\mathrm{div}\, u) \, [\phi(x)] \, \mathrm{d}x \\
&= -\int_{\mathbb{R}^n} v \cdot \mathrm{d}(Dg) \le (\mathrm{Lip}\, \phi)^{n-1} ||Dg||(\mathbb{R}^n).
\end{aligned}$$
由于 $u$ 的任意性，$\mathbf{V}(\phi_\# g) \le (\mathrm{Lip}\, \phi)^{n-1} ||Dg||(\mathbb{R}^n)$。 $\square$

**推论 5.10.3.** 设 $E \in \mathbf{BV}(\mathbb{R}^n)$ 是有界的。如果 $\phi \restriction E$ 是同胚，则 $\phi \restriction E \in \mathbf{BV}(\mathbb{R}^n)$。

**证明。** 由于 $\chi_E$ 属于 $BV(\mathbb{R}^n)$ 且具有紧支集，定理 5.10.2 表明 $\phi_\# \chi_E \in BV(\mathbb{R}^n)$。因此 $[\phi_\# \chi_E]$ 根据注记 5.7.4 属于 $BV(\mathbb{R}^n)$。由于 $\phi \restriction E$ 是同胚，对于几乎处 $x \in E$，$\mathrm{det}\, D\phi(x) \not\equiv 0$。从而 $[\phi_\# \chi_E] = \chi_{\phi(E)}$ 几乎处处成立。 $\square$

**注记 5.10.4.** 注意 $\mathrm{sign}\, \mathrm{det}\, D\phi(x)$ 等于 $1$ 或 $-1$，这取决于向量 $D\phi(x)e_1, \dots, D\phi(x)e_n$ 在 $\mathbb{R}^n$ 中构成的基的方向是否与标准基 $e_1, \dots, e_n$ 的方向相同或相反。我们简称为点 $x$ 相对于 $\phi$ 具有*正*或*负*的重数。因此，给定 $E \subset \mathbb{R}^n$ 和 $y \in \mathbb{R}^n$，函数 $\phi_\# \chi_E$ 对所有映射到 $y$ 的点 $x \in E$ 的重数求和。如果 $E$ 可测且是有界的，则不等式 (5.10.2) 表明 $\phi_\# \chi_E(y)$ 对几乎处 $y \in \mathbb{R}^n$ 是整数。

在第 7.5 节中，我们将证明定理 5.10.2 和推论 5.10.3 分别对*任意*函数 $g \in BV(\mathbb{R}^n)$ 和*任意*集合 $E \in \mathbf{BV}(\mathbb{R}^n)$ 成立。

# 第 6 章
# 局部 BV 集合

本章专门介绍 E. De Giorgi [18, 19] 关于局部 BV 集合的更深层次结果。我们证明了所有局部 BV 集合的族与所有具有局部有限周界的集合的族重合。此外，我们展示了局部 BV 集合 $E$ 的变分测度 $D \chi_E$ 位于 $\partial_* E$ 中，并且具有极分解 $(\mathscr{H}^{n-1} \llcorner \partial_* E) \underline{\perp} (-\nu_E)$，其中 $\nu_E \top \partial_* E$ 是 $E$ 的测度论意义下的外法向量。在本章中，$\Omega$ 表示环境空间 $\mathbb{R}^n$ 的开子集。

## 6.1. 一维情形

虽然以下第 6.2–6.5 节中开发的方法适用于所有维度，但单独介绍一维情况的实质性更简单的证明是有益的。

**命题 6.1.1.** 设 $E \in \mathbf{BV}_{\text{loc}}(\Omega)$。存在一个局部有限的开区间族 $\mathfrak{J}$，其中 $J \subset \Omega$ 且闭包不相交，使得
$$\text{int}_* E = \bigcup \mathfrak{J} \quad \text{且} \quad \partial_* E \cap \Omega = \bigcup \{\partial_* J \cap \Omega : J \in \mathfrak{J}\}.$$
如果 $x \in \Omega - \partial_* E$，令 $\nu_E(x) = 0$；如果 $x \in \partial_* E \cap \Omega$ 是区间 $J \in \mathfrak{J}$ 的右端点或左端点，则根据情况令 $\nu_E(x)$ 等于 1 或 $-1$。则 $D \chi_E = \mathscr{H}^0 \llcorner (-\nu_E) \text{ 且 } \|D \chi_E\| = \mathscr{H}^0 \llcorner \partial_* E$。

**证明。** 由于只需对 $\Omega$ 的每个连通分量证明该命题，我们可以一开始就假设 $\Omega = (a, b)$，其中 $-\infty \le a < b \le \infty$。鉴于平移不变性，我们还可以假设 $a < 0 < b$。令 $D \chi_E = \mu_1 - \mu_2$ 为有符号测度 $D \chi_E$ 的 Jordan 分解；参见 (5.3.2)。对于 $i = 1, 2$，公式
$$f_i(x) := \begin{cases} \mu_i \big( [0, x) \big) & \text{如果 } 0 \le x < b, \\ -\mu_i \big( [x, 0) \big) & \text{如果 } a < x < 0 \end{cases}$$





定义递增的左连续函数 $f_i : \Omega \to \mathbb{R}$。对于 $v \in C_c^1(\Omega)$，由 Fubini 定理可得

$$
\begin{aligned}
\int_a^b f_i(x)v'(x)\,dx &= \int_a^b v'(x)\left(\int_{[0,x)} d\mu_i(y)\right)dx \\
&= \int_{[0,b)}\left(\int_y^b v'(x)\,dx\right)d\mu_i(y) = -\int_{[0,b)} v(y)\,d\mu_i(y),
\end{aligned}
$$

类似地，

$$
\int_a^0 f_i(x)v'(x)\,dx = -\int_{(a,0]} v(y)\,d\mu_i(y).
$$

将上述等式相加，并令 $f := f_1 - f_2$，我们得到

$$
\int_\Omega f(x)v'(x)\,dx = -\int_\Omega v\,d(D\chi_E).
$$

命题 5.5.3 表明 $f \in BV_{\mathrm{loc}}(\Omega)$ 且 $D\chi_E = Df$。由命题 5.5.9，存在一个实数 $c$ 和一个可忽略集 $N \subset \Omega$，使得对于每个 $x \in \Omega \setminus N$，都有 $\chi_E(x) = f(x)+c$。$\Omega$ 中的每个 $x$ 都是 $\Omega \setminus N$ 的双侧聚点，并且对于每个 $x \in \Omega \setminus N$，$f(x)+c$ 等于 $0$ 或 $1$。由于函数 $f+c$ 是左连续的，因此对于每个 $x \in \Omega$，$f(x)+c$ 等于 $0$ 或 $1$。换言之，$f+c = \chi_A$，其中 $A \subset \Omega$ 与 $E$ 等价。由 $\chi_A$ 的左连续性很容易推导出 $A$ 是非空区间 $(x,y]\cap(a,b)$ 的并集，且这些区间的闭包互不相交。这些区间的内部构成一个可数族 $\mathcal{J} = \{J_k : k \in \mathbb{N}\}$，其并集与 $E$ 等价。

令 $J_k = (a_k,b_k)$，并选取一个开区间 $U = (\alpha,\beta)$ 使得 $U \subset \Omega$。将 $\alpha$ 替换为 $\alpha' < \alpha$，我们可以假设 $\inf\{a_k : a_k \in U\} > \alpha$。由于 $\chi_A$ 在 $a_k \in U$ 处是左连续的，因此存在 $B_k = B(a_k,r_k)$ 使得 $B_k \subset U$ 且 $B_k \cap A \subset J_k$。定义

$$
v_k(x) := \begin{cases}
\frac{|x-a_k|}{r_k}-1 & \text{if } x\in B_k,\\
0 & \text{if } x\in U\setminus B_k,
\end{cases}
$$

并令 $v := \sum_{a_k \in U} v_k$。由于 $\{B_k : a_k \in U\}$ 是一个不相交的族，故 $v \in \mathrm{Lip}(U)$ 且 $\|v\|_{L^\infty(U)} = 1$。$\alpha$ 的选择表明 $\mathrm{spt}\,v \subset U$。因此

$$
\|D\chi_E\|(U) \ge \int_E v'(x)\,dx = \sum_{a_k\in U}\int_{a_k}^{a_k+r_k} v_k'(x)\,dx = -\sum_{a_k\in U} v_k(a_k).
$$

由于 $\|D\chi_E\|(U) < \infty$ 且对于每个 $a_k \in U$ 都有 $v_k(a_k) = -1$，我们可以看到 $U$ 仅与有限个区间 $J_k$ 相交。这意味着 $\mathrm{int}_* E = \bigcup_{k\in\mathbb{N}}(a_k,b_k)$ 且 $\partial_* E \cap \Omega = \{a_k,b_k : k \in \mathbb{N}\} \cap \Omega$。

按照命题中的定义定义 $\nu_E$，并选取 $\varphi \in C_c^1(\Omega)$。存在 $p \in \mathbb{N}$ 使得对于所有整数 $k > p$，都有 $J_k \cap \mathrm{spt}\,\varphi = \varnothing$，并且存在包含 $\mathrm{spt}\,\varphi$ 的开区间 $U \subset \Omega$。由上一段可知，

$$
\int_\Omega \chi_E(x)\varphi^\flat(x) \, dx = \sum_{j=1}^p \big[\varphi(b_j) - \varphi(a_j)\big] = \sum_{x\in\partial_\ast E\cap\Omega} \varphi(x)\nu_E(x) = \int_\Omega \varphi \, \mathrm{d}\big(\mathscr{H}^0 \llcorner \partial_\ast E\big).
$$

因此，由命题 5.5.3 可知 $D\chi_E = \mathscr{H}^0 \llcorner (-\nu_E)$，且由 $\nu_E$ 的定义可得 $\|D\chi_E\| = \mathscr{H}^0 \llcorner \partial_\ast E$。

**注 6.1.2.** 命题 6.1.1 的一个直接推论是，每个 $E\in\mathbf{BV}(\mathbb{R})$ 都等价于一个一维图形。在这种情况下，命题 6.1.1 中定义的 $\nu_E$ 是第 2.1 节中定义的 $E$ 的外法向量 $\nu_E$ 的零延拓。

## 6.2. Besicovitch 覆盖定理

将**第 6.1 节**的内容推广到高维并不简单。首先，我们需要一个适用于 $\mathbb{R}^n$ 中任意 Borel 测度的覆盖定理，类似于 Vitali 定理（定理 4.3.2）。这一结果由 A.S. Besicovitch [3, 4] 获得，其基础是一个组合引理，下文引用该引理而不给出证明。该引理在许多标准文献中都有证明，例如 [29, Section 1.5.2, Theorem 2] 或 [75, Theorem 1.3.5]。[46, Chapter 2] 中给出了非常详细且清晰的陈述。最一般的形式可以在 [33, Theorem 2.8.14] 中找到。

**引理 6.2.1.** 设 $E\subset\mathbb{R}^n$，设 $\mathbf{B}$ 是一族其中心覆盖 $E$ 的闭球。若 $\sup\{d(B) : B\in\mathbf{B}\} < \infty$，则存在一个正整数 $N = N(n)$ 和 $\mathbf{B}$ 的子族 $\mathcal{E}_1,\dots,\mathcal{E}_N$，使得每个 $\mathcal{E}_i$ 都是不相交的族，且 $\bigcup_{i=1}^N \mathcal{E}_i$ 覆盖 $E$。

为了说明假设 $\sup\{d(B) : B\in\mathbf{B}\} < \infty$ 是必要的，考虑由族 $\{B(k, k) : k\in\mathbb{N}\}$ 覆盖的集合 $\mathbb{N}\subset\mathbb{R}$。

**定理 6.2.2** (Besicovitch)。设 $\mu$ 是 $\Omega$ 中的一个 Borel 测度，设 $E\subset\Omega$。假设 $\mathbf{B}$ 是包含在 $\Omega$ 中的一族闭球，使得对于每个 $x\in E$ 和每个 $\eta>0$，存在 $B(x, r)\in\mathbf{B}$ 且 $r<\eta$。若 $\mu(E)<\infty$，则存在一个不相交的族 $\mathcal{C}\subset\mathbf{B}$ 满足
$$
\mu\Big(E \!-\! \bigcup\mathcal{C}\Big) = 0.
$$

**证明。** 若 $\mu(E) = 0$ 则无需证明，故假设 $\mu(E) > 0$。通过排除较大的球，我们可以假设对于每个 $B \in \mathbf{B}$，都有 $d(B) \le 1$。由引理 6.2.1，存在 $\mathbf{B}$ 的子族 $\mathcal{E}_1,\ldots,\mathcal{E}_N$，每个由不相交的集组成，且其并集覆盖 $E$。因此

$$
\mu(E) \le \sum_{i=1}^N \mu\left(E \cap \bigcup \mathcal{E}_i\right),
$$

且存在一个整数 $k$，满足 $1 \le k \le N$ 且 $\mu(E)/N \le \mu(E \cap \mathcal{E}_k)$。族 $\mathcal{E}_k$ 包含一个有限子族 $\mathcal{C}_1$ 使得

$$
\frac{1}{N+1}\mu(E) < \mu\left(E\cap \bigcup \mathcal{C}_1\right).
$$

由于 $C_1 := \bigcup \mathcal{C}_1$ 是一个闭集，且 $\mu$ 是 Borel 测度，

$$
\mu(E) = \mu(E\cap C_1) + \mu(E-C_1) > \frac{1}{N+1}\mu(E)+\mu(E-C_1).
$$

故 $\mu(E-C_1) < c\mu(E)$，其中 $c = N/(N+1)$。

若 $\mu(E-C_1)=0$，则令 $\mathcal{C} := \mathcal{C}_1$ 即可完成论证。若 $\mu(E-C_1)>0$，令 $\mathcal{B}_1 := \{B \in \mathbf{B} : B \cap C_1 = \emptyset\}$。由于 $C_1$ 是闭集，$\mathcal{B}_1$ 相对于 $E_1 = E-C_1$ 满足定理的条件。应用前一个结果，我们得到一个有限的互不相交的族 $\mathcal{C}_2 \subset \mathcal{B}_1$，使得对于 $C_2 = \bigcup \mathcal{C}_2$，有

$$
\mu[E-(C_1\cup C_2)] = \mu(E_1-C_2) < c\mu(E_1) < c^2\mu(E).
$$

集合 $C_1\cup C_2$ 是闭集，且 $\mathcal{C}_1\cup \mathcal{C}_2$ 是 $\mathbf{B}$ 的一个不相交子族。通过递归操作，我们构造 $\mathbf{B}$ 的有限子族 $\mathcal{C}_1,\mathcal{C}_2,\ldots$，使得 $\mathcal{C} := \bigcup_i \mathcal{C}_i$ 是一个不相交的族，且

$$
\mu\left(E-\bigcup \mathcal{C}\right) \le \mu\left[E-\left(\bigcup_{i=1}^p \mathcal{C}_i\right)\right] < c^p \mu(E)
$$

对 $p = 1,2,\ldots$ 成立。由于 $0 < c < 1$，我们得出结论 $\mu(E - \bigcup \mathcal{C}) = 0$。$\square$

经过一些额外的工作，Besicovitch 定理对于 Radon 测度 $\mu$ 可以在不假设 $\mu(E) < \infty$ 的情况下得到证明。

**定理 6.2.3.** 设 $\mu$ 是 $\Omega$ 中的一个 Radon 测度。若 $f \in L^1_{\mathrm{loc}}(\Omega,\mu)$，则

$$
\lim_{r\to 0} \frac{1}{\mu[B(x,r)]}\int_{B(x,r)} f\,d\mu = f(x) \tag{6.2.1}
$$

对 $\mu$ 几乎所有的 $x \in \Omega$ 成立。

**证明.** 证明类似于定理 4.3.4。我们可以假设 $f$ 是实值函数。对于每个球 $B \subset \Omega$，令 $F(B) := \int_B f\,d\mu$，并用 $E$ 表示 $\Omega$ 中所有极限

$$
\lim_{r\to 0} \frac{F[B(x,r)]}{\mu[B(x,r)]}
$$

不存在或不等于 $f(x)$ 的点 $x$ 的集合。给定 $x \in E$，找到 $\gamma_x > 0$，使得对于每个 $\eta > 0$，存在 $B = B(x, r)$ 且 $r < \eta$ 满足

$$
[F(B) - f(x)\mu(B)] \geq \gamma_x\mu(B). \tag{\ast}
$$

选取开集 $\Omega_k \Subset \Omega$ 使得 $\Omega = \bigcup_{k=1}^{\infty} \Omega_k$。只需证明每个 $E_k := \{x \in E \cap \Omega_k : \gamma_x > 1/k\}$ 是 $\mu$-可忽略集。为此，固定 $k \in \mathbb{N}$ 并选取 $\varepsilon > 0$。由 Henstock 引理，存在 $\delta : \Omega_k \to \mathbb{R}_+$ 使得

$$
\sum_{i=1}^{p}|f(x_i)\mu(B_i) - F(B_i)| < \varepsilon \tag{\ast\ast}
$$

只要 $B_i \Subset \Omega_k$ 是互不相交的球，且 $x_i \in B_i$ 并且 $d(B_i) < \delta(x_i)$ 对 $i = 1, \ldots, p$ 成立。令 $\mathbf{B}$ 为所有满足 $x \in E_k$，$r < \delta(x)$ 且不等式 $(\ast)$ 对 $B = B(x, r)$ 成立的闭球 $B(x, r) \Subset \Omega_k$ 的族。由于 $\mathbf{B}$ 和 $E_k$ 满足 Besicovitch 定理的条件，$\mu$ 几乎所有的 $E_k$ 被 $\mathbf{B}$ 中的互不相交球 $B_1, B_2, \ldots$ 覆盖。由 $(\ast)$ 和 $(\ast\ast)$ 可知，

$$
\mu(E_k) \leq \sum_i \mu(B_i) \leq k \sum_i |f(x_i)\mu(B_i) - F(B_i)| < k\varepsilon ,
$$

由 $\varepsilon$ 的任意性可知 $\mu(E_k) = 0$。$\square$

**推论 6.2.4.** *设 $\mu$ 是 $\Omega$ 中的一个 Radon 测度，且 $1 \leq p < \infty$。若 $f \in L^p_{\text{loc}}(\Omega, \mu)$，则对 $\mu$ 几乎所有的 $x \in \Omega$，*

$$
\lim_{r \to 0} \frac{1}{\mu(B(x, r))} \int_{B(x, r)} |f(y) - f(x)|^p \, d\mu(y) = 0. \tag{6.2.2}
$$

**证明.** 对于所有非负实数 $a$ 和 $b$，

$$
(a+b)^p \leq (2\max\{a, b\})^p = 2^p \max\{a^p, b^p\} \leq 2^p(a^p + b^p). \tag{\ast}
$$

因此，函数 $|f - t|^p$ 对每个 $t \in \mathbb{R}$ 都属于 $L^1_{\text{loc}}(\Omega, \mu)$。由于 $\mathbb{Q}$ 是可数集，由定理 6.2.3 可知，存在一个 $\mu$-可忽略集 $E \Subset \Omega$，使得对于每个 $t \in \mathbb{Q}$ 和每个 $x \in \Omega - E$，

$$
\lim_{r \to 0} \frac{1}{\mu(B(x, r))} \int_{B(x, r)} |f - t|^p \, d\mu = |f(x) - t|^p. \tag{\ast\ast}
$$

固定 $x \in \Omega - E$，对于 $r > 0$，令 $B_r := B(x, r)$。给定 $\varepsilon > 0$，找到 $t \in \mathbb{Q}$ 使得 $|f(x) - t|^p < \varepsilon$。由不等式 $(\ast)$，

$$
\int_{B_r} |f(y) - f(x)|^p \, d\mu(y) \leq 2^p \int_{B_r} |f(y) - t|^p \, d\mu(y) + 2^p \int_{B_r} |t - f(x)|^p \, d\mu(y) \leq 2^p \int_{B_r} |f(y) - t|^p \, d\mu(y) + 2^p\varepsilon\mu(B_r)
$$




对每个 \(r>0\)。由此及不等式 \((**)\)，我们得到
\[
\limsup_{r\to0}\frac{1}{\mu(B_r)}\int_{B_r}|f(y)-f(x)|^p\,d\mu(y)
\le 2^p|f(x)-t|^p+2^p\varepsilon
\le 2^{p+1}\varepsilon
\]
并且该推论由 \(\varepsilon\) 的任意性得出。

每个满足等式 (6.2.2) 的点 \(x\in\Omega\) 称为 \(f\in L^p(\Omega,\mu)\) 的**勒贝格点**。

**注 6.2.5.** 由于
\[
\left|\frac{1}{\mu[B(x,r)]}\int_{B(x,r)}f\,d\mu-f(x)\right|
\le \frac{1}{\mu[B(x,r)]}\int_{B(x,r)}|f(y)-f(x)|\,d\mu(y)\text{,}
\]
显然，等式 (6.2.1) 在 \(f\in L^1_{\mathrm{loc}}(\Omega,\mu)\) 的每个勒贝格点处成立。然而，逆命题不成立：只需定义 \(f(0)=0\)，且对 \(x\in\mathbb R-\{0\}\) 定义 \(f(x)=x/|x|\)，并关于 \(\mathscr L^1\) 考虑点 \(x=0\) 即可。

**命题 6.2.6.** 设 \(\sigma\) 和 \(\mu\) 是 \(\Omega\) 中的拉东测度。若 \(E\subset\operatorname{spt}\mu\) 是博雷尔集，且对每个 \(x\in E\)，
\[
\lim_{r\to0}\frac{\sigma[B(x,r)]}{\mu[B(x,r)]}=1
\]
则 \(\sigma\llcorner E=\mu\llcorner E\)。

**证明。** 由定理 1.3.1，只需证明对每个紧集 \(K\subset E\) 有 \(\sigma(K)=\mu(K)\)。选取紧集 \(\bar K\subset E\)，取 \(\varepsilon>0\)，并找到开集 \(U\)，使得 \(\bar K\subset U\Subset\Omega\)。用 \(\mathscr B\) 表示所有满足 \(B(x,r)\subset U\) 且对每个 \(x\in\bar K\) 有
\[
\sigma[B(x,r)]\le(1+\varepsilon)\mu[B(x,r)]
\]
的球 \(B(x,r)\) 的族。Besicovitch 定理表明，在 \(\mathscr B\) 中存在互不相交的球 \(B_1,B_2,\ldots\)，使得 \(\sigma(K\setminus\bigcup_iB_i)=0\)。因此，
\[
\sigma(K)\le\sum_i\sigma(B_i)\le(1+\varepsilon)\sum_i\mu(B_i)\le(1+\varepsilon)\mu(U)
\]
并且由 \(U\) 和 \(\varepsilon\) 的任意性可得 \(\sigma(K)\le\mu(K)\)。由于我们的假设蕴含 \(E\subset\operatorname{spt}\sigma\)，反向不等式由对称性得出。

## 6.3. 约化边界

虽然第 6.3–6.7 节的结果在任何维数下都成立，但我们给出的证明默认维数大于一。维数 \(n=1\) 时的证明留给读者：它们要么是平凡的，要么可由命题 6.1.1 推出。

本节始终固定一个具有正测度的集合 \(E\in\mathcal{BV}_{\mathrm{loc}}(\Omega)\)。令 \(\mu_E:=\|D\chi_E\|\)，并定义一个 \(\mu_E\) 几乎处处唯一的博雷尔映射
\[
\nu_E:\mathbb R^n\to\mathbb R^n
\]
使得 \(D\chi_E=\mu_E\llcorner(-\nu_E)\) 是 \(D\chi_E\) 的极分解；参见命题 5.3.9。定理 5.5.1 表明，对每个 \(v\in\operatorname{Lip}_c(\Omega;\mathbb R^n)\)，
\[
\int_\Omega\operatorname{div}v(x)\,dx=\int_\Omega v\cdot\nu_E\,d\mu_E.
\]

除了简化记号之外，引入符号 \(\mu_E\) 和 \(\nu_E\) 还突出了测度 \(D\chi_E\) 的几何本质，其完整描述见下文定理 6.5.2。验证等式
\[
\mu_{\Omega-E}=\mu_E\quad\text{and}\quad\nu_{\Omega-E}=-\nu_E
\]
是容易的：第一个等式是命题 5.1.2 的推论；第二个等式由 (6.3.1) 得出，因为由定理 2.3.7，对 \(v\in\operatorname{Lip}_c(\Omega)\) 有 \(\int_{\Omega-E}\operatorname{div}v=-\int_E\operatorname{div}v\)。

**注 6.3.1.** 在第 2.1 节中，我们分别用 \(\nu_A\) 和 \(\nu_B\) 表示 \(\Omega=\mathbb R^n\) 中图形 \(A\) 和球 \(B\) 的单位外法向量。只要将 \(\nu_A\) 和 \(\nu_B\) 任意延拓到 \(\mathbb R^n\)，这与上述记号是一致的。事实上，设 \(C\) 是一个图形或一个球，并设 \(\nu_C\) 是 \(C\) 的单位外法向量，其到 \(\mathbb R^n\) 的延拓记为 \(\tilde\nu_C\)。由命题 2.1.2 和 2.1.4，
\[
\int_C\operatorname{div}(v)\,dx
=\int_{\partial C}v\cdot\nu_C\,d\mathcal H^{n-1}
=\int_{\mathbb R^n}v\cdot\tilde\nu_C\,d(\mathcal H^{n-1}\llcorner\partial C)
\]
对每个 \(v\in C_c^1(\mathbb R^n;\mathbb R^n)\) 成立。因此 \(\mu_C=\mathcal H^{n-1}\llcorner\partial C\)，且 \(D\chi_C=\mu_C\llcorner(-\tilde\nu_C)\) 是 \(D\chi_C\) 的极分解；参见命题 5.5.3 和 5.3.7。

**定义 6.3.2**（De Giorgi）。\(E\) 的*约化边界*是所有满足 \(|\nu_E(x)|=1\) 且
\[
\lim_{r\to0}\frac{1}{|B(x,r)|}\int_{B(x,r)}\nu_E(y)\,d\mu_E(y)=\nu_E(x).
\]
的 \(x\in\operatorname{spt}\mu_E\) 的集合 \(\partial^*E\)。

**注 6.3.3.** 注意，由命题 5.3.9，\(|\nu_E(x)|=1\) 对 \(\mu_E\) 几乎所有的 \(x\in\Omega\) 成立；并且由定理 6.2.3，等式 (6.3.3) 对 \(\mu_E\) 几乎所有的 \(x\in\Omega\) 成立。因此
\[
\mu_E(\Omega-\partial^*E)=0.
\]
特别地，\(\partial^*E\) 是 \(\mu_E\) 可测的，\(\nu_E\llcorner\partial^*E\) 也是。此外，由恒等式 (6.3.2)，
\[
\partial^*(\Omega-E)=\partial^*E
\]

为了说明动机，我们描述 \(\nu_E\) 的几何意义，这将在下文推论 6.4.4 中建立。对每个 \(x\in\partial^*E\)，记
\[
H_+(E,x):=\{y\in\mathbb R^n:\nu_E(x)\cdot(y-x)\ge0\}
\]
为由超平面
\[
H(E,x):=\{y\in\mathbb R^n:\nu_E(x)\cdot(y-x)=0\}
\]
所确定的闭半空间，该超平面垂直于 \(\nu_E(x)\) 并通过 \(x\)。我们通过证明 \(H(x)\) 在以下测度论意义下与 \(E\) 相切，来说明 \(\nu_E(x)\) 是 \(E\) 在点 \(x\in\partial^*E\) 处的*单位外法向量*：
\[
\Theta(H_+(E,x)\cap E,x)=\Theta(H_-(E,x)-E,x)=0.
\]
回顾第 4.4 节中已对任意集合 \(A\subset\mathbb R^n\) 定义了密度 \(\Theta(A,x)\)。

**观察 6.3.4.** 若 \(A\subset\Omega\) 是可测集，则
\[
\mathbf V(A,\Omega)=\mathbf V(A).
\]

**证明。** 找到开集 \(U\)，使得 \(A\subset U\Subset\Omega\)，并找到 \(\varphi\in C_c^1(\mathbb R^n)\)，使得 \(\chi_A\le\varphi\le\chi_U\)。若 \(v\in C_c^1(\mathbb R^n;\mathbb R^n)\) 且 \(\|v\|_{L^\infty(\mathbb R^n;\mathbb R^n)}\le1\)，则
\[
\int_A\operatorname{div}v(x)\,dx
=\int_A\operatorname{div}(\varphi v)(x)\,dx
\le\mathbf V(A,\Omega).
\]
由 \(v\) 的任意性可得 \(\mathbf V(A)\le\mathbf V(A,\Omega)\)，而反向不等式是显然的。\(\square\)

**引理 6.3.5.** 若 \(x\in\Omega\)，则对所有满足 \(B(x,r)\subset\Omega\) 的 \(r>0\)，
\[
\mathbf V[E\cap B(x,r)]
\le\mu_E[B(x,r)]+\mathcal H^{n-1}[\partial B(x,r)]
\tag{1}
\]
并且对 \(\mathcal L^1\) 几乎所有的满足 \(B(x,r)\subset\Omega\) 的 \(r>0\)，
\[
\mathbf V[E\cap B(x,r)]
\le\mu_E[B(x,r)]+\mathcal H^{n-1}[E\cap\partial B(x,r)]
\tag{2}
\]
若 \(x\in\partial^*E\)，则对 \(\mathcal L^1\) 几乎所有的充分小的 \(r>0\)，
\[
\mu_E[B(x,r)]
\le2\mathcal H^{n-1}[E\cap\partial B(x,r)]
\tag{3}
\]

**证明。** 若 \(\varphi\in\operatorname{Lip}_c(\Omega)\) 且 \(v\in C_c^1(\mathbb R^n;\mathbb R^n)\)，则由 (6.3.1)，
\[
\begin{aligned}
\int_\Omega(\varphi v)\cdot\nu_E\,d\mu_E
&=\int_E\operatorname{div}(\varphi v)\,d\mathcal L^n\\
&=\int_E\varphi\operatorname{div}v\,d\mathcal L^n
+\int_Ev\cdot D\varphi\,d\mathcal L^n.
\end{aligned}
\tag{*}
\]
由于平移不变性，我们可以假设 \(x=0\)。给定包含于 \(\Omega\) 的球 \(B_r:=B(0,r)\)，选取 \(\varepsilon>0\)，使得 \(B_{r+\varepsilon}\subset\Omega\)。定义
\[
\varphi^\varepsilon(y):=
\begin{cases}
1 & \text{if } |y|\le r,\\
\dfrac{1}{\varepsilon}(r+\varepsilon-|y|) & \text{if } r<|y|<r+\varepsilon,\\
0 & \text{if } |y|\ge r+\varepsilon,
\end{cases}
\]
并注意到 \(\varphi^\varepsilon\in\operatorname{Lip}_c(\Omega)\)，且对每个 \(y\in\Omega\)，
\[
D\varphi^\varepsilon(y)=
\begin{cases}
-\dfrac{1}{\varepsilon}\dfrac{y}{|y|} & \text{if } r<|y|<r+\varepsilon,\\
0 & \text{if } |y|<r \text{ or } |y|>r+\varepsilon.
\end{cases}
\]

在 (*) 中取 \(\varphi=\varphi^\varepsilon\) 且 \(\|v\|_{L^\infty(\mathbb R^n;\mathbb R^n)}\le1\)。利用球坐标 [29, Section 3.4.4, A]，计算
\[
\begin{aligned}
\int_\Omega(\varphi^\varepsilon v)\cdot\nu_E\,d\mu_E
&=\int_E\varphi^\varepsilon\operatorname{div}v\,d\mathcal L^n
-\frac{1}{\varepsilon}\int_{E\cap(B_{r+\varepsilon}-B_r)}v(y)\cdot\frac{y}{|y|}\,dy\\
&=\int_E\varphi^\varepsilon\operatorname{div}v\,d\mathcal L^n
-\frac{1}{\varepsilon}\int_r^{r+\varepsilon}\left(\int_{\partial B_s}v\cdot\nu_{B_s}\,d\mathcal H^{n-1}\right)ds
\qquad(**)\\
&\ge\int_E\varphi^\varepsilon\operatorname{div}v\,d\mathcal L^n
-\frac{1}{\varepsilon}\int_r^{r+\varepsilon}\left(\int_{\partial B_s}d\mathcal H^{n-1}\right)ds\\
&=\int_E\varphi^\varepsilon\operatorname{div}v\,d\mathcal L^n
-\frac{1}{\varepsilon}|B_{r+\varepsilon}-B_r|.
\end{aligned}
\]

注意 \(\|\varphi^\varepsilon\|_{L^\infty(\mathbb R^n)}\le1\)，对所有 \(y\in\mathbb R^n\) 有 \(\lim_{\varepsilon\to0}\varphi^\varepsilon(y)=\chi_{B_r}(y)\)，且
\[
\lim_{\varepsilon\to0}\frac{1}{\varepsilon}|B_{r+\varepsilon}-B_r|
=\frac{d}{dr}|B_r|
=\mathcal H^{n-1}(\partial B_r).
\]

因此，在不等式 \((**)\) 中令 \(\varepsilon\to0\)，我们得到
\[
\int_{B_r}v\cdot\nu_E\,d\mu_E
\ge\int_{E\cap B_r}\operatorname{div}v\,d\mathcal L^n
-\mathcal H^{n-1}(\partial B_r),
\]
\[
\int_{B_r}v\cdot\nu_E\,d\mu_E
=\int_{E\cap B_r}\operatorname{div}v\,d\mathcal L^n
-\int_{E\cap\partial B_r}v\cdot\nu_{B_r}\,d\mathcal H^{n-1}
\qquad(***)
\]
其中不等式对所有满足 \(B_r\subset\Omega\) 的 \(r>0\) 成立，而等式 \((***)\) 对 \(\mathcal L^1\) 几乎所有的满足 \(B_r\subset\Omega\) 的 \(r>0\) 成立。“几乎所有”这一限定词的出现，是因为我们对标记 \((**)\) 所对的那一行中的第二项应用了定理 4.3.4。因此
\[
\int_{E\cap B_r}\operatorname{div}v\,d\mathcal L^n
\le\mu_E(B_r)+\mathcal H^{n-1}(\partial B_r),
\]
\[
\int_{E\cap B_r}\operatorname{div}v\,d\mathcal L^n
\le\mu_E(B_r)+\mathcal H^{n-1}(E\cap\partial B_r),
\]
并且不等式 (1) 和 (2) 由 \(v\) 的任意性得出。

现在假设 \(x=0\) 位于 \(\partial^*E\) 中。根据恒等式 (6.3.3)，
\[
\nu_E(0)\cdot\lim_{r\to0}\frac{1}{\mu_E(B_r)}\int_{B_r}\nu_E\,d\mu_E
=|\nu_E(0)|^2=1.
\]

选取 \(\delta>0\)，使得 \(0<r<\delta\) 蕴含 \(B_r\subset\Omega\) 且
\[
\nu_E(0)\cdot\int_{B_r}\nu_E\,d\mu_E
\ge\frac{1}{2}\mu_E(B_r).
\]



存在 $w \in C_c^1(\Omega;\mathbb R^n)$，使得 $\|w\|_{L^\infty(\Omega;\mathbb R^n)} \le 1$ 且对于每个 $y\in B_\delta$，都有 $w(y)=\nu_E(0)$。令 $v=w$ 代入等式 (†) 可得
$$
\frac12 \mu_E(B_r) \le \nu_E(0)\cdot \int_{B_r} \nu_E\,d\mu_E = \int_{B_r} w\cdot \nu_E
$$
$$
= -\int_{E\cap\partial B_r} w\cdot \nu_B\,d\mathcal H^{n-1} \le \mathcal H^{n-1}(E\cap\partial B_r)
$$
该不等式对 $\mathcal L^1$ 几乎处处成立的每个正数 $r<\delta$ 成立。由此建立了不等式 (3)。$\square$

### 引理 6.3.6.

*存在依赖于 $n$ 的正常数 $\beta_i=\beta_i(n)$（$i=1,2,3$），使得对于任意 $x\in\partial^*E$，以下不等式*
$$
\beta_1 \le \frac{|E\cap B(x,r)|}{|B(x,r)|} \le 1-\beta_1 \tag{1}
$$
$$
\beta_2 \le \frac{\mu_E[B(x,r)]}{r^{n-1}} \le \beta_3 \tag{2}
$$
$$
\frac{\mathbf V[E\cap B(x,r)]}{r^{n-1}} \le \beta_3 \tag{3}
$$
*对所有足够小的 $r>0$ 成立。*

证明。选取 $x\in\partial^*E$，并令 $B_r:=B(x,r)$。由引理 6.3.5 中的 (3) 知，存在 $\delta>0$ 使得 $B_\delta\subset\Omega$，且
$$
\mu_E(B_r) \le 2\mathcal H^{n-1}(E\cap\partial B_r) \le 2\mathcal H^{n-1}(\partial B_r)=2n\alpha(n)r^{n-1}
$$
对 $\mathcal L^1$ 几乎处处成立的每个正数 $r<\delta$ 成立。由于 $r\mapsto \mu_E(B_r)$ 是定义在 $(0,\delta)$ 上的右连续函数，因此不等式 $\mu_E(B_r)\le 2n\alpha(n)r^{n-1}$ 对所有足够小的 $r>0$ 成立。结合引理 6.3.5 中的 (1)，同理可得
$$
\max\{\mu_E(B_r), \mathbf V(E\cap B_r)\} \le 3n\alpha(n)r^{n-1}.
$$
取 $\beta_3=3n\alpha(n)$，从而建立了不等式 (3) 及 (2) 中的第二个不等式。由引理 6.3.5 中的不等式 (2) 和 (3) 可得
$$
\mathbf V(E\cap B_r) \le 3\mathcal H^{n-1}(E\cap\partial B_r) \tag{*}
$$
对 $\mathcal L^1$ 几乎处处成立的足够小的 $r>0$ 成立。由于
$$
|E\cap B_r| = \int_0^r \mathcal H^{n-1}(E\cap\partial B_s)\,ds,
$$
结合不等式 (*) 和等周不等式（定理 5.9.6），可得
$$
\frac{d}{dr}\left(|E\cap B_r|^{\frac{n-1}{n}}\right) = |E\cap B_r|^{-\frac1n}\mathcal H^{n-1}(E\cap\partial B_r)
$$
$$
\ge \frac13 |E\cap B_r|^{-\frac{n-1}{n}}\mathbf V(E\cap B_r) \ge \frac13 \gamma
$$
该不等式对 $\mathcal{L}^1$ 几乎处处成立的足够小的 $r>0$ 成立；这里 $\gamma=\gamma(n)>0$ 是等周不等式中出现的常数。通过积分，
$$
|E\cap B_r| \ge \frac{1}{(3\gamma)^n} r^n = \frac{1}{(3\gamma)^n \alpha(n)} |B_r| \tag{**}
$$
对所有足够小的 $r>0$ 成立。令 $\beta_1 = [(3\gamma)^n \alpha(n)]^{-1}$，并对 $\Omega-E$ 应用不等式 (**)，可得
$$
\beta_1 |B_r| \le |(\Omega-E)\cap B_r| = |B_r| - |E\cap B_r| \tag{\dagger}
$$
对所有足够小的 $r>0$ 成立。不等式 (1) 由 (**) 和 (†) 推出。结合 (**) 和 (†) 以及推论 5.9.13 中的相对等周不等式，我们得到对于所有足够小的 $r>0$，
$$
\begin{aligned}
\frac{\mu_E(B_r)}{r^{n-1}} &\ge \frac{\mu_E[U(x,r)]}{r^{n-1}} \ge \frac{1}{\kappa}\left[\frac{1}{r^n}\min\{|B_r\cap E|, |B_r-E|\}\right]^{\frac{n-1}{n}}\\
&= \frac{1}{\kappa}\min\left\{\alpha(n)\left\{\frac{|B_r\cap E|}{|B_r|}, 1-\frac{|B_r\cap E|}{|B_r|}\right\}\right\}^{\frac{n-1}{n}}\\
&\ge \frac{1}{\kappa}[\alpha(n)\beta_1]^{\frac{n-1}{n}} = \frac{1}{\kappa}(3\gamma)^{1-n} = \beta_2;
\end{aligned}
$$
其中 $\kappa=\kappa(n)>0$ 是推论 5.9.13 中的常数。由此建立了 (2) 中的第一个不等式。$\square$

### 命题 6.3.7.
$\partial^* E \subset \partial_* E \cap \Omega$ 且 $\mathcal{H}^{n-1}(\partial_* E \cap \Omega - \partial^* E)=0$。

证明。包含关系 $\partial^* E \subset \partial_* E \cap \Omega$ 由引理 6.3.6 中的 (1) 得出。由于由 (6.3.4) 知 $\mu_E = \mu_E \llcorner \partial^* E$，我们有 $\mu_E(\partial_* E \cap \Omega - \partial^* E)=0$。应用命题 5.9.16 即可完成论证。$\square$

## 6.4. 爆破

在本节中，我们再次固定一个集合 $E \in \mathfrak{BV}_{\mathrm{loc}}(\Omega)$。对于 $z\in\Omega$ 和 $r>0$，我们将 $E$ 关于 $z$ 的 *爆破*（blow-up）由 $r$ 定义为集合
$$
E_{z,r} := z + r^{-1}(E-z).
$$
之所以称之为爆破，是因为我们只关注 *足够小* 的 $r>0$。显然 $E_{z,r}\subset \Omega_{z,r}$，并且通过平移和缩放可知 $E_{z,r}$ 属于 $\mathfrak{BV}_{\mathrm{loc}}(\Omega_{z,r})$。注意对于每个 $s>0$，有 $B(z,s) = [B(z,rs)]_{z,r}$。

### 引理 6.4.1.
设 $z\in\partial^* E$。则以下等式
$$
|B(z,s)\cap E_{z,r}| = \frac{1}{r^n}|B(z,rs)\cap E|, \tag{1}
$$
$$
\mu_{E_{z,r}}[B(z,s)] = \frac{1}{r^{n-1}}\mu_E[B(z,rs)], \tag{2}
$$
$$
\int_{B(z,s)} \nu_{E_{z,r}} \, d\mu_{E_{z,r}} = \frac{1}{r^{n-1}} \int_{B(z,rs)} \nu_E \, d\mu_E \tag{3}
$$
对每个满足 $B(z,rs) \subset \Omega$ 的 $r, s \in \mathbb{R}_{+}$ 对成立。

证明。我们可以假设 $z=0$。为了简化符号，令 $U_{r} = U(0,r)$，$B_{r} = B(0,r)$，$\Omega_{r} = \Omega_{0,r}$，$E_{r} = E_{0,r}$。

注意到线性映射 $\phi: x \mapsto r^{-1}x$ 将 $U_{rs}$ 映射到 $U_{r}$，将 $B_{rs}$ 映射到 $B_{r}$，将 $\Omega_{0 rs}$ 映射到 $\Omega_{r}$，并将 $E$ 映射到 $E_{r}$。等式 (1) 是面积定理的直接推论，且对所有 $r, s \in \mathbb{R}_{+}$ 成立。为了证明剩余的等式，固定 $r, s \in \mathbb{R}_{+}$ 使得 $B_{rs} \subset \Omega$，从而 $B_{s} \subset \Omega_{r}$。

选取 $u \in C^{1}(U_{s}; \mathbb{R}^{n})$ 使得 $\|u\|_{L^{\infty}(U_{s}; \mathbb{R}^{n})} \leq 1$。由于 $\chi_{E} = \chi_{E_{r}} \circ \phi$，
$$
\begin{align*}
\int_{U_{s}} \chi_{E_{r}} \operatorname{div} u &= \frac{1}{r^{n}} \int_{U_{rs}}(\chi_{E} \operatorname{div} u) \circ \phi \\
&= \frac{1}{r^{n-1}} \int_{U_{rs}} \chi_{E} \operatorname{div}(v \circ \phi) \leq \mu_{E}(U_{rs}).
\end{align*} \tag{6.4.1}
$$
因此 $\mu E_{r}(U_{r}) \leq \mu E(U_{rs})$，并由对称性可知 $\mu E_{r}(U_{r}) = \mu E(U_{rs})$。由于 $B_{r} = \overline{\bigcap_{k=1}^{\infty}} U_{rk}(0, 1)/k$ 且 $B_{rs} = \overline{\bigcap_{k=1}^{\infty}} U_{rs}(0, 1)/k$，并且 $\mu E_{r}$ 和 $\mu E$ 分别是 $\Omega_{r}$ 和 $\Omega$ 中的 Radon 测度，恒等式 (2) 得证。

记 $\nu_{1}$ 和 $\nu_{r,1}$ 分别为 $\nu E$ 和 $\nu E_{r}$ 的第一个分量。寻找点态收敛于 $\chi_{B_{r}}$ 的序列 $\{\varphi_{k} \in Lip_{c}(\overline{\Omega}_{r}; [0,1])\}$，则 $\{\varphi_{k} \circ \phi\}$ 是 $Lip_{c}(\overline{\Omega}; [0,1])$ 中点态收敛于 $\chi_{B_{rs}}$ 的序列。由于向量场 $w_{k} := \varphi_{k} E_{r}$ 属于 $Lip_{c}(\overline{\Omega}_{r}; \mathbb{R}^{n})$，由控制收敛定理和等式 (6.3.1) 可得
$$
\begin{align*}
\int_{B_{rs}} \nu_{r} d \mu E_{r} &= \lim_{k \rightarrow \infty} \int_{\Omega_{r}} \varphi_{k} \nu_{r,1} d \mu E_{r} \\
&= \lim_{k \rightarrow \infty} \int_{\Omega_{r}} w_{k} \cdot \nu E_{r} d \mu E_{r} = \lim_{k \rightarrow \infty} \int_{E_{r}} \operatorname{div} w_{k} \\
&= \frac{1}{r^{n}} \lim_{k \rightarrow \infty} \int_{E}(\operatorname{div} w_{k}) \circ \phi = \frac{1}{r^{n-1}} \lim_{k \rightarrow \infty} \int_{E} \operatorname{div}(w_{k} \circ \phi) \\
&= \frac{1}{r^{n}} \lim_{k \rightarrow \infty} \int_{\Omega}(w_{k} \circ \phi) \cdot \nu E d \mu E \\
&= \frac{1}{r^{n}} \lim_{k \rightarrow \infty} \int_{\Omega}(\varphi_{k} \circ \phi) \nu_{1} d \mu E = \frac{1}{r^{n-1}} \int_{B_{rs}} \nu_{1} d \mu E.
\end{align*}
$$
恒等式 (3) 由对称性得出。

### 引理 6.4.2.
半空间
$$
H^{f} = \left\{ (\xi_{1}, \ldots, \xi_{n}) \in \mathbb{R}^{n}: \xi_{n} \leq 0 \right\}
$$
属于 $BV_{loc}(\mathbb{R}^{n})$，且 $\mu H_{-} = g^{\partial n-1} \lfloor \partial H_{-}$。

证明。第一个结论由命题 4.5.8 和 5.1.3 得出。选取开集 $U \subset \mathbb{R}^n$，$v \in Lip_\rho(U; \mathbb{R}^n)$ 使得 $\|v\|_{L^\infty(U; \mathbb{R}^n)} \leq 1$，以及一个包含在 $U$ 中的二进立方体 $B \subset U$ 使得 $\operatorname{spt} v \subset \operatorname{int} B$。由于 $B \cap H_-$ 仍然是一个二进立方体，定理 2.3.7 暗示
$$
\begin{align*}
\int_U \chi_{H_-} \operatorname{div} v(x)\, dx &= \int_{B \cap H_-} \operatorname{div} v(x)\, dx \\
&= \int_{\partial(B \cap H_-)} v \cdot \nu_{B \cap H_-}\, d\mathcal{H}^{n-1} \\
&= \int_{U \cap \partial H_-} v \cdot e_n\, d\mathcal{H}^{n-1} \leq \mathcal{H}^{n-1}(U \cap \partial H_-).
\end{align*}
$$
由于 $v$ 是任意的，$\mu_{H_-}(U) \leq \mathcal{H}^{n-1}(\partial H_- \cap U)$。对于反向不等式，选取 $\varepsilon > 0$ 并找到 $w \in Lip_\rho(U; \mathbb{R}^n)$ 使得 $\|w\|_{L^\infty(U; \mathbb{R}^n)} \leq 1$ 且
$$
\mathcal{H}^{n-1}\big(\{x \in \partial H_- \cap U : w(x) \neq e_n\}\big) < \varepsilon;
$$
参见例 5.1.4。如果 $B \subset U$ 是一个包含 $\operatorname{spt} w$ 的二进立方体，那么像上面那样反向计算，我们得到
$$
\begin{align*}
\mathcal{H}^{n-1}(U \cap \partial H_-) &\leq \int_{U \cap \partial H_-} w \cdot e_n\, d\mathcal{H}^{n-1} + 2\varepsilon \\
&= \int_U \chi_{H_-} \operatorname{div} w(x)\, dx + 2\varepsilon \leq \mu_{H_-}(U) + 2\varepsilon.
\end{align*}
$$
由于 $\varepsilon$ 的任意性以及定理 1.3.1，引理得证。$\square$

### 定理 6.4.3.
设 $z \in \partial^* E$。则
$$
\lim_{r \to 0} \chi_{E_{z,r}} = \chi_{H_-(E,z)}
$$
在 $L^1_{\operatorname{loc}}(\mathbb{R}^n)$ 中收敛，并且对于每个 $B(z, s) \Subset \Omega_{z,r}$，
$$
\lim_{r \to 0} \mu_{E,z,r}\big[B(z, s)\big] = \alpha(n-1)s^{n-1}.
$$

证明。由于平移和旋转不变性，我们可以假设 $z = 0$ 且 $\nu_E(0) = e_n$。我们通过令
$$
U_r = U(0, r), \quad B_r = B(0, r), \quad H_- = H_-(E, 0).
$$
来简化符号。回顾 (6.3.6) 中的 $H_-$ 与引理 6.4.2 中定义的相同。选取 $R > 0$，并令 $\phi_r(x) := r^{-1} x$（$x \in \mathbb{R}^n$ 且 $r > 0$）。给定 $v \in C^1_1(U_R; \mathbb{R}^n)$ 使得 $\|v\|_{L^\infty(U_R; \mathbb{R}^n)} \leq 1$，等式 (6.4.1) 和引理 6.3.6 中的 (3) 暗示
$$
\begin{align*}
\int_{U_R} \chi_{E_{0,r}}\, \operatorname{div} v &= \frac{1}{r^{n-1}}\int_{B_{r,R}} \chi_E \operatorname{div}\big(v \circ \phi_r\big) \\
&\leq \frac{\mathbf{V}\big(E \cap B_{r,R}\big)}{r^{n-1}} \leq \beta_3 R^{n-1}
\end{align*}
$$

对所有充分小的 $r > 0$；这里 $\beta_3 = \beta_3(n) > 0$。由于 $v$ 是任意的，
$\limsup_{r \to 0} \|X_{E_{0,r}}\|_{BV(U_R)} \leq \alpha(n)R^n + \beta_3 R^{n-1} < \infty.$ (*)

选择 $\mathbb{R}_+$ 中收敛于零的序列 $\{r_k\}$。由于 $R$ 是任意的，命题 5.8.9 表明 $\{r_k\}$ 有一个子列，仍记为 $\{r_k\}$，使得 $\{X_{E_{0,r_k}}\}$ 在 $L^1_{\text{loc}}(\mathbb{R}^n)$ 中以及几乎处处收敛到函数 $f \in BV_{\text{loc}}(\mathbb{R}^n)$。几乎处处收敛表明 $f$ 等价于 $\mathbf{BV}_{\text{loc}}(\mathbb{R}^n)$ 中某集合 $A$ 的 $\chi_A$。由于我们是从任意序列 $\{r_k\}$ 出发，通过证明 $A$ 等价于 $H$，即可确立定理的第一个断言。我们将证明分成三个断言。为了进一步简化记号，我们对 $k = 1, 2, \dots$ 令 $\Omega_k = \Omega_{0,r_k}$ 且 $E_k = E_{0,r_k}$。

### 断言 1。
对所有但至多可数个 $s > 0$，有 $\lim \mu_{E_k}(B_s) = \mu_A(B_s)$，且对 $\mu_A$ 几乎所有的 $x \in \mathbb{R}^n$，有 $\nu_A(x) = e_n$。

**证明。** 取 $R > 0$。删去 $\{r_k\}$ 中有限多个成员后，不妨假设对 $k = 1, 2, \dots$ 有 $U_R \Subset \Omega_k$。由于每个 $E_k$ 属于 $\mathbf{BV}_{\text{loc}}(\Omega_k)$，我们的假设蕴含每个 $X_{E_k}$ 属于 $BV(U_R)$。现在我们有 $\lim \|X_{E_k} - X_A\|_{L^1(U_R)} = 0$，并且根据不等式 (*)，
$\limsup \mu_{E_k}(BV(U_R)) \leq \limsup \|X_{E_k}\|_{BV(U_R)} < \infty.$

由命题 5.5.4 可得
$\text{w-lim}(\mu_{E_k} \llcorner \nu_{E_k}) = \mu_A \llcorner \nu_A.$

定理 5.4.8 表明 $\{E_k\}$ 有一个子列，仍记为 $\{E_k\}$，使得 $\{\mu_{E_k}\}$ 在 $U_R$ 中弱收敛到 Radon 测度 $\mu$。选取 $0 < s < R$ 使得 $\mu(\partial B_s) = 0$。则由定理 5.4.3，
$\lim \mu_{E_k}(B_s) = \mu(B_s)$ (**)

命题 5.4.9 给出 $\mu_A \leq \mu$ 以及
$\lim(\mu_{E_k} \llcorner \nu_{E_k})(B_s) = (\mu_A \llcorner \nu_A)(B_s).$

写出前一等式的第 $n$ 个分量，得到
$\lim \int_{B_s} e_n \cdot \nu_{E_k} \, d\mu_{E_k} = \int_{B_s} e_n \cdot \nu_A \, d\mu_A.$ (†)

由于每个 $B_{sr_k}$ 都包含在 $\Omega$ 中，我们可以应用引理 6.4.1：将 (3) 的第 $n$ 个分量除以 (2)，我们得到
$$\frac{1}{\mu_{E_k}(B_s)} \int_{B_s} e_n \cdot \nu_{E_k} \, d\mu_{E_k} = \frac{1}{\mu_E(B_{sr_k})} \int_{B_{sr_k}} e_n \cdot \nu_E \, d\mu_E.$$

由于 $0 \in \partial^* E$ 且 $\nu_E(0) = e_n$，定义 6.3.2 蕴含
$\lim \frac{1}{\mu_{E_k}(B_s)} \int_{B_s} e_n \cdot \nu_{E_k} \, d\mu_{E_k} = e_n \cdot \lim \frac{1}{\mu_E(B_{sr_k})} \int_{B_{sr_k}} \nu_E \, d\mu_E = e_n \cdot \nu_E(0) = 1.$

根据 (**)、前一等式和 (†)，
$$\begin{align*}\mu_A(B_s) & \le \mu(B_s) = \lim \mu_{E_k}(B_s) = \lim_{k\to \infty} \int_{B_s} e_n \cdot \nu_{E_k} \, d\mu_{E_k} \\
& = \int_{B_s} e_n \cdot \nu_A \, d\mu_A \le \mu_A(B_s).\end{align*}$$

总结起来，我们已证明
$$\begin{align*}\lim \mu_{E_k}(B_s) & = \mu_A(B_s) \quad \text{and} \quad \int_{B_s} e_n \cdot \nu_A \, d\mu_A = \mu_A(B_s) \tag{\dagger\dagger}\\\end{align*}$$

对每个满足 $\mu(B_s) = 0$ 的正数 $s<R$ 成立。然而，对除至多可数个正数 $s<R$ 外，都有 $\mu(\partial B_s) = 0$；见引理 4.5.5。因此 (††) 对除至多可数个正数 $s<R$ 外成立。由于 (††) 中的第二个等式蕴含对 $\mu_A$ 几乎所有的 $x \in B_s$ 有 $\nu_A(x) = e_n$，可见对几乎所有的 $x \in U_R$ 有 $\nu_A(x) = e_n$。由 $R$ 的任意性，断言 1 得证。

### 断言 2。
对每个 $s>0$，有 $\mu_A(U_s) \le \lim \mu_{E_k}(B_s) \le \mu_A(B_s)$。

**证明。** 取 $s>0$ 和 $\varepsilon>0$。记 $D$ 为满足 $\mu_A(B_s) < \lim \mu_{E_k}(B_t)$ 的所有 $t \in \mathbb{R}_+$ 的集合。由断言 1，$\mathbb{R}_+ - D$ 是可数集，因此存在 $D$ 中的序列 $\{t_j\}$ 和 $\{u_j\}$，使得 $\{t_j\}$ 严格递增，$\{u_j\}$ 递减，且 $\lim t_j = \lim u_j = s$。由于
$$U_s = \bigcup\{B_{t_j}: j \in \mathbb{N}\} \quad \text{and} \quad B_s = \bigcap \{B_{u_j}: j \in \mathbb{N}\},$$

存在 $p \in \mathbb{N}$ 满足
$$\begin{align*}\mu_A(U_s) < \mu_A(B_{t_p}) + \varepsilon & = \lim_{k\to \infty} \mu_{E_k}(B_{t_p}) + \varepsilon \le \lim_{k\to \infty} \mu_{E_k}(B_s) + \varepsilon,\\\mu_A(B_s) > \mu_A(B_{u_p}) - \varepsilon & = \lim_{k\to \infty} \mu_{E_k}(B_{u_p}) - \varepsilon \ge \lim_{k\to \infty} \mu_{E_k}(B_s) - \varepsilon.\end{align*}$$

由 $\varepsilon$ 的任意性，该断言得证。

### 断言 3。
存在 $c \in \mathbb{R}$，使得 $A$ 等价于集合
$$\{(\xi_1, \dots, \xi_n) \in \mathbb{R}^n: \xi_n < c\}.$$

**证明。** 选取磨光核 $\eta$，并对 $k = 1, 2, \dots$ 令 $f_k := \eta_{1/k} * \chi_A$。则 $\{f_k\}$ 是 $C^1(\mathbb{R}^n)$ 中的序列，它在 $L^1_{loc}(\mathbb{R}^n)$ 中收敛到 $\chi_A$。标准对角线构造（见命题 5.8.9 的*证明*）产生 $\{f_k\}$ 的一个子列，仍记为 $\{f_k\}$，它在 $\mathbb{R}^n$ 中几乎处处收敛到 $\chi_A$。若 $\varphi \in C^1_c(\mathbb{R}^n)$，则
$$\begin{align*}\int_{\mathbb{R}^n} \varphi D_1 f_k & = \int_{\mathbb{R}^n} \langle \varphi e_i, D f_k \rangle = -\int_{\mathbb{R}^n} f_k \operatorname{div}(\varphi e_i) \\
& = -\int_{\mathbb{R}^n} \chi_A \operatorname{div}\left( [\eta_{1/k} * \varphi] e_i \right) = \int_{\mathbb{R}^n} \left( [\eta_{1/k} * \varphi] e_i \right) \cdot dD(\chi_A) \\
& = -\int_{\mathbb{R}^n} (\eta_{1/k} * \varphi) e_i \cdot \nu_A \, d\mu_A\end{align*}$$

从而，
$$\int_{\mathbb{R}^n}\varphi D_if_k = \begin{cases} 0 & \text{if } i=1,\ldots,n-1, \\-\int_{\mathbb{R}^n}\eta_{i/k}\varphi d\mu_A & \text{if } i=n.\end{cases}$$

由于 $D_if_k$ 连续且 $\varphi$ 任意，我们推出 $D_nf_k \le 0$，且对 $i=0,\ldots,n-1$ 有 $D_if_k=0$。因此 $f_k$ 关于前 $n-1$ 个变量为常数，并且关于第 $n$ 个变量递减。由 Fubini 定理，存在 $\mathcal{L}^{n-1}$ 零测集 $M\subset\mathbb{R}^{n-1}$，使得对每个点 $x\in\mathbb{R}^{n-1}-M$，函数 $t\mapsto\chi_A(x,t)$ 在 $\mathbb{R}$ 中 $\mathcal{L}^1$ 几乎处处递减。因此对每个 $x\in\mathbb{R}^{n-1}-M$，存在 $t_x\in\overline{\mathbb{R}}$，使得对 $\mathcal{L}^1$ 几乎所有的 $t<t_x$ 有 $\chi_A(x,t)=1$，且对 $\mathcal{L}^1$ 几乎所有的 $t>t_x$ 有 $\chi_A(x,t)=0$。再次使用 Fubini 定理，我们找到 $\mathcal{L}^1$ 零测集 $N\subset\mathbb{R}$，使得对每个 $t\in\mathbb{R}-N$，函数 $x\mapsto\chi_A(x,t)$ 在 $\mathbb{R}^{n-1}$ 中 $\mathcal{L}^{n-1}$ 几乎处处为常数。这蕴含函数 $x\mapsto t_x$ 在 $\mathbb{R}^{n-1}-M$ 中 $\mathcal{L}^{n-1}$ 几乎处处为常数，并且断言 2 得证。

若 $c \ne 0$，选取正数 $s<|c|$，并注意要么 $|B_s \cap A|=0$，要么 $|B_s \cap A|=|B_s|$。注意 $\lim\chi_{E_k}=\chi_A$ 在 $L^1_{\mathrm{loc}}$ 中蕴含
$$\lim |B_s \cap E_k|=|B_s \cap A|.$$

利用引理 6.4.1, (1)，我们得到
$$\begin{align*}
\lim \frac{|B_{rs}\cap E|}{|B_{rs}|} &= \lim \frac{|B_{rs}\cap E|}{|B_{rs}\cap E_k|} = \frac{1}{|B_s|}\lim \frac{|B_{rs}\cap E|}{r^n} \\
&= \frac{1}{|B_s|}\lim |B_s \cap E_k| = \frac{|B_s\cap A|}{|B_s|} = 0 \text{ or } 1.
\end{align*}$$

由于 $0 \in \partial^* E$，由引理 6.3.6, (1) 得出矛盾。因此 $c = 0$，且 $A$ 等价于 $H_-$，这就是定理的第一个断言。

引理 6.4.2 的一个直接推论是
$$\mu_H\left(B_s\right) = \mu_{H_-}(U_s) = \alpha(n-1)s^{n-1}$$

对每个 $s>0$ 成立。应用断言 2 即完成证明。$\square$

### 推论 6.4.4。
若 $z \in \partial^* E$，则
$$\begin{align}
&\Theta(H_+(E,z)\cap E,z) = \Theta(H_- (E,z)-E,z) = 0, \tag{1}\\
&\Theta(E,z) = \frac{1}{2}, \tag{2}\\
&\lim_{r\to0}\frac{\mu_E[\overline{B(z,r)}]}{\alpha(n-1)r^{n-1}} = 1. \tag{3}
\end{align}$$

**证明。** 若 $B_+(z,r) := B(z,r)\cap H_+(E,z)$，则引理 6.4.1, (1) 取 $s=1$ 以及定理 6.4.3 蕴含
$$\Theta\left(H_+(E,z)\cap E,z\right) = \lim_{r\to0}\frac{|B_+(z,r)\cap E|}{\alpha(n)r^n}$$





\[
= \frac{1}{\alpha(n)} \lim_{r\to 0} |B_+(z,1) \cap E_{\pm,r}|
= \frac{1}{\alpha(n)} |B_+(z,1) \cap H_+(E,z)| = 0,
\]

类似地，\(H_-(z,E)=0\)。现在 (2) 可由 (1) 及显然的等式推出：

\[
|B(z,r)\cap E| = |B_+(z,r)| - |B_-(z,r)-E| + |B_+(z,r)\cap E|.
\]

最后，由引理 6.4.1、(2) 及定理 6.4.3，

\[
\lim_{r\to 0} r^{n-1}\mu_E[B(z,r)] = \lim_{r\to 0} \mu_{E_{\pm,r}}[B(z,1)] = \alpha(n-1). \quad \square
\]

## 6.5. 周长与变差

与上一节一样，固定一个集合 \(E \in \mathbf{BV}_{\mathrm{loc}}(\Omega)\)。我们采用第 6.3 节引入的记号。特别地，我们使用极分解 \(D\chi_E = \mu_E \nu_E\)，以及 (6.3.6) 和 (6.3.7) 中定义的符号。

**引理 6.5.1.** 设 \(n \ge 2\)。对 \(k = 1, 2, \ldots\)，函数

\[
f_{k,+}: z \mapsto \sup_{0<r<1/k} \frac{|B(z,r) \cap H_+(E,z) \cap E|}{|B(z,r)|} : \partial^* E \to \mathbb{R},
\]
\[
f_{k,-}: z \mapsto \sup_{0<r<1/k} \frac{|B(z,r) \cap H_-(E,z) - E|}{|B(z,r)|} : \partial^* E \to \mathbb{R}
\]

是 \(\mu_E\) 可测的。

证明. 对 \(v: \partial^* E \to \mathbb{R}^n\) 和 \(z \in \partial^* E\)，令

\[
H_+(E,z;v) := \{y \in \mathbb{R}^n : v(z) \cdot (y-z) \ge 0\}
\]

并注意 \(H_+(E,z;\nu_E) = H_+(E,z)\)。若 \(v \in C(\partial^* E; \mathbb{R}^n)\) 且 \(r > 0\)，则

\[
g_{r,v}: z \mapsto \frac{|B(z,r) \cap H_+(E,z;v) \cap E|}{|B(z,r)|} : \partial^* E \to \mathbb{R}
\]

是连续函数。由于 \(\nu_E\) 是 \(\mu_E\) 可测的，由 Lusin 定理（定理 1.3.4）可知，存在 \(C(\partial^* E; \mathbb{R}^n)\) 中的序列 \(\{v_k\}\)，使得对 \(\mu_E\) 几乎所有的 \(z \in \partial^* E\) 有 \(\lim v_k(z) = \nu_E(z)\)。给定 \(r > 0\)，可见对 \(\mu_E\) 几乎所有的 \(z \in \partial^* E\) 有 \(\lim g_{r,v_k}(z) = g_{r,\nu_E}(z)\)。因此对每个 \(r > 0\)，\(g_{r,\nu_E}\) 是 \(\mu_E\) 可测的，而

\[
f_{k,+} = \sup \{g_{r,\nu_E}: r \in \mathbb{Q} \cap (0,1/k)\}
\]

也是 \(\mu_E\) 可测的。\(f_{k,-}\) 的 \(\mu_E\) 可测性可类似地建立。\(\square\)

**定理 6.5.2.** 变差测度 \(\|D\chi_E\|\) 等于测度 \(\mathcal{H}^{n-1} \llcorner (\partial_* E \cap \Omega)\) 限制在 \(\Omega\) 的子集上。

**证明.** 用 \(f_{k,\pm}\)，\(k = 1, 2, \ldots\)，表示引理 6.5.1 中定义的 \(\mu_E\) 可测函数。由推论 6.4.4 的 (1)，序列 \(\{f_{k,\pm}\}\) 逐点收敛于零。利用 Egoroff 定理（定理 1.3.3），递归地构造互不相交的 \(\mu_E\) 可测集 \(A_i \subset \partial^* E\)，使得序列 \(\{f_{k,\pm}\}\) 在每个 \(A_i\) 上一致收敛于零，且

\[
\mu_E(\partial^* E \setminus \bigcup_{i=1}^\infty A_i) = 0.
\]

由 Luzin 定理（定理 1.3.4）可知，存在互不相交的紧集 \(K_{i,j} \subset A_i\)，使得 \(\nu_E\) 在每个 \(K_{i,j}\) 上连续，且

\[
\mu_E(A_i \setminus \bigcup_{j=1}^\infty K_{i,j}) = 0
\]

对 \(i = 1, 2, \ldots\) 成立。将 \(K_{i,j}\) 排成一个序列 \(\{K_i\}\)，则满足以下条件：

-   (i) \(\partial^* E = N \cup \bigcup_{i=1}^\infty K_i\)，其中 \(\mu_E(N) = 0\)，
-   (ii) \(\lim f_{k,\pm} = 0\) 在每个 \(K_i\) 上一致成立，
-   (iii) \(\nu_E\) 在每个 \(K_i\) 上连续。

取正的 \(\varepsilon < 1\)，并对固定的 \(i \in \mathbb{N}\)，令 \(K := K_i\)。存在 \(k \in \mathbb{N}\)，使得对每个 \(z \in K\) 有 \(f_{k,\pm}(z) < \varepsilon^n 2^{-n-2}\)。因此对所有正的 \(r < 1/k\)，\(f_{k,\pm}\) 的定义蕴含

\[
|B(z,r) \cap H_+(E,z) \cap E| < \frac{\varepsilon^n}{2^{n+2}} |B(z,r)|, \quad (1)
\]
\[
|B(z,r) \cap H_-(E,z) - E| < \frac{\varepsilon^n}{2^{n+2}} |B(z,r)|. \quad (2)
\]

注意对每个 \(r > 0\)，

\[
\frac{1}{2} |B(z,r)| = |B(z,r) \cap H_-(E,z)|
= |B(z,r) \cap H_-(E,z) \cap E| + |B(z,r) \cap H_+(E,z) - E|.
\]

因此若 \(0 < r < 1/k\)，不等式 (1) 和 (2) 蕴含

\[
|B(z,r) \cap H_-(E,z) \cap E| > \left(\frac{1}{2} - \frac{\varepsilon^n}{2^{n+2}}\right) |B(z,r)|, \quad (3)
\]
\[
|B(z,r) \cap H_+(E,z) - E| > \left(\frac{1}{2} - \frac{\varepsilon^n}{2^{n+2}}\right) |B(z,r)|. \quad (4)
\]

**断言 1.** 对每一对满足 \(|y - x| < 1/(2k)\) 的 \(x, y \in K\)，
\[
|\nu_E(x) \cdot (y - x)| \le \varepsilon |y - x|.
\]

证明. 为导出矛盾，假设存在 \(x,y \in K\) 使得

\[
0 < |y-x| < \frac{1}{2k} \quad \text{且} \quad |\nu_E(x)\cdot(y-x)| > \varepsilon|y-x|.
\]

首先设 \(\nu_E(x)\cdot(y-x) > \varepsilon|y-x|\)。若 \(u \in B(y,\varepsilon|x-y|)\)，则

\[
\nu_E(x)\cdot(u-x) = \nu_E(x)\cdot(u-y) + \nu_E(x)\cdot(y-x) > -|u-y| + \varepsilon|y-x| \ge 0
\]

从而 \(u \in H_+(E,x)\)。由于 \(\varepsilon < 1\)，

\[
B(y,\varepsilon|x-y|) \subset B(x,2|x-y|) \cap H_+(E,x)
\]

将此包含关系与 \(E\) 相交，得到

\[
B(y,\varepsilon|x-y|) \cap E \subset B(x,2|x-y|) \cap H_+(E,x) \cap E. \quad (*)
\]

对 \(z=x\) 和 \(r=2|x-y|\)，不等式 (1) 给出

\[
|B(x,2|x-y|) \cap H_+(E,x) \cap E| < \frac{\varepsilon^n}{2^{n+2}}\alpha(n)(2|x-y|)^n = \frac{1}{4}\alpha(n)(\varepsilon|x-y|)^n,
\]

而对 \(z=y\) 和 \(r=\varepsilon|x-y|\)，不等式 (3) 给出

\[
|B(y,\varepsilon|x-y|) \cap E| \ge |B(y,\varepsilon|x-y|) \cap H_-(E,y) \cap E| > \alpha(n)(\varepsilon|x-y|)^n\left(\frac{1}{2}-\frac{\varepsilon^n}{2^{n+2}}\right) > \frac{1}{4}\alpha(n)(\varepsilon|x-y|)^n,
\]

因为 \(\varepsilon < 1\)。上面两个不等式与包含关系 (*) 矛盾。

若 \(\nu_E(x)\cdot(y-x) < -\varepsilon|y-x|\)，则由与上面相同的计算，

\[
B(y,\varepsilon|x-y|) \subset B(x,2|x-y|) \cap H_-(E,x)
\]

减去 \(E\) 得到

\[
B(y,\varepsilon|x-y|) - E \subset B(x,2|x-y|) \cap H_-(E,x) - E,
\]

在不等式 (2) 中取 \(z=x\) 和 \(r=2|x-y|\)，在不等式 (4) 中取 \(z=y\) 和 \(r=\varepsilon|x-y|\)，即得矛盾。于是断言 1 得证。

由断言 1，Whitney 扩张定理（定理 1.5.5）可应用于 \(K\) 上的函数 \(f \equiv 0\) 和 \(v = \nu_E|_K\)。存在 \(g \in C^1(\mathbb{R}^n)\)，使得对每个 \(x \in K\) 有 \(g(x)=0\) 且 \(Dg(x)=\nu_E(x)\)。由隐函数定理 [62, Theorem 9.28]，集合

\[
S := \{x \in \mathbb{R}^n : g(x)=0 \text{ 且 } Dg(x)>1/2\}
\]

是 \(\mathbb{R}^n\) 中一个 \((n-1)\) 维的、无边界的 \(C^1\) 子流形（在微分拓扑的意义下）。注意 \(K \subset S\)，且对每个 \(x \in S\)，\(Dg(x)\) 是 \(S\) 在 \(x\) 处的法向量。

**断言 2.** 对每个 Borel 集 \(B \subset K\)，\(\mu_E(B)=\mathcal{H}^{n-1}(B)\)。

*证明.* 固定 \(x \in K\)。通过平移和旋转，可假设 \(x = 0\) 且 \(Dg(x) = e_n\)。令 \(\Pi \equiv \Pi_n\) 和 \(\pi = \pi_n\) 如第 1.1 节所述。存在 \(R > 0\) 和函数 \(\varphi \in C^1(U(0,R) \cap \Pi)\)，使得映射

\[
\varphi : u \mapsto (u, \varphi(u)) : U(0,R) \cap \Pi \to S \cap \pi^{-1}[U(0,R) \cap \Pi]
\]

是一个双射的 \(C^1\) 微分同胚。令 \(B_r := B(0,r)\)，则不等式

\[
\mathcal{H}^{n-1}[\pi(S \cap B_r)] \le \mathcal{H}^{n-1}(S \cap B_r) \le \mathcal{H}^{n-1}(\varphi[\pi(B_r)]) \qquad (*)
\]

对 \(0 < r < R\) 成立。由 [29, Section 3.3.4, B]，

\[
\mathcal{H}^{n-1}(\varphi[\pi(B_r)]) = \int_{B_r \cap \Pi} \sqrt{1 + |D\varphi(u)|^2} \, du.
\]

由于 \(Dg(0) = e_n\)，且对每个 \(u \in U(0,R) \cap \Pi\) 有 \(g(u,\varphi(u)) = 0\)，我们算得 \(D\varphi(0) = 0\)。\(D\varphi\) 的连续性蕴含

\[
\lim_{r\to 0} \frac{\mathcal{H}^{n-1}(\varphi[\pi(B_r)])}{\alpha(n-1)r^{n-1}} = 1. \qquad (**)
\]

此外，\(|\varphi(y')| \le \varepsilon(r)|y'|\)，其中 \(\lim_{r\to 0}\varepsilon(r) = 0\)。由此可知，对 \(s(r) = r/\sqrt{1+\varepsilon(r)^2}\)，当 \(0 < r < R\) 时有 \(B_{s(r)} \cap \Pi \subset \pi(S \cap B_r)\)。因此

\[
\liminf_{r\to 0} \frac{\mathcal{H}^{n-1}[\pi(S \cap B_r)]}{\alpha(n-1)r^{n-1}} \ge \lim_{r\to 0} \frac{\mathcal{H}^{n-1}[\pi(B_{s(r)})]}{\alpha(n-1)r^{n-1}} = 1. \qquad (\dagger)
\]

总结我们的结果，

\[
\lim_{r\to 0} \frac{(\mathcal{H}^{n-1}\llcorner S)[B(x,r)]}{\alpha(n-1)r^{n-1}} = 1 \quad \text{且} \quad \lim_{r\to 0} \frac{\mu_E[B(x,r)]}{\alpha(n-1)r^{n-1}} = 1.
\]

事实上，第一个等式由 (*)、(**) 和 (†) 推出，第二个等式由推论 6.4.4 的 (3) 蕴含。因此

\[
\lim_{r\to 0} \frac{(\mathcal{H}^{n-1}\llcorner S)[B(x,r)]}{\mu_E[B(x,r)]} = 1.
\]

由于 \(x \in K\) 是任意的，断言 2 由命题 6.2.6 推出。

由条件 (i)，每个 Borel 集 \(B \subset \partial_* E \cap \Omega\) 是不相交的 Borel 集 \(B_i \subset K_i\)（\(i = 1,2,\ldots\)）与集合

\[
B \cap [N \cup (\partial_* E \cap \Omega \setminus \partial^* E)]
\]

的并，而由 (6.3.4) 及命题 5.9.16 和 6.3.7，该集合关于 \(\mu_E\) 和 \(\mathcal{H}^{n-1}\) 都是可忽略的。由恒等式 (6.3.4) 和命题 6.3.7，定理由断言 2 推出。\(\square\)

**注记 6.5.3.** 在证明定理 6.5.2 时，我们证明了：在一个 \(\mathcal{H}^{n-1}\) 可忽略集的意义下，\(\partial_* E \cap \Omega\) 是可数多个 \((n-1)\) 维 \(C^1\) 流形片段的并（即紧集 \(K_1,K_2,\ldots\)）。这类集合称为可求长的。关于精确定义和术语，我们参见 [33, Section 3.2.14]。

定理 6.5.2 带来的一个直接好处是：在 \(\partial_* E \cap \Omega\) 上我们可以在测度 \(\mu_E\) 与 \(\mathcal{H}^{n-1}\) 之间自由切换。在本书余下部分我们将随意这样做，且常常不加说明、不作引用。

若 \(v \in L^\infty(\Omega, \mathcal{H}^{n-1}; \mathbb{R}^n)\) 具有紧支集，我们称函数

\[
F : B \to \int_{\partial_* B \cap \Omega} v \cdot \nu_B \, d\mathcal{H}^{n-1} : \mathbf{BV}_{\mathrm{loc}}(\Omega) \to \mathbb{R} \tag{6.5.1}
\]

为 \(v\) 的通量。这推广了第 2.1 节中对图形 \(A \subset \Omega\) 所定义的通量概念。下面的散度定理是定理 5.5.1 和 6.5.2 的直接推论：在恒等式 (6.3.1) 中用 \(\mathcal{H}^{n-1} \llcorner (\partial_* E \cap \Omega)\) 替代测度 \(\mu_E\) 即可立刻得到。

**定理 6.5.4.** 若 \(E \in \mathbf{BV}_{\mathrm{loc}}(\Omega)\) 且 \(v \in \mathrm{Lip}_{\mathrm{loc}}(\Omega; \mathbb{R}^n)\)，则

\[
\int_E \operatorname{div} v(x)\, dx = \int_{\partial_* E \cap \Omega} v \cdot \nu_E \, d\mathcal{H}^{n-1}.
\]

定理 6.5.4 归功于 H. Federer [31, 32]。对于 Lipschitz 向量场，它在积分区域方面达到了最大的一般性。对连续可微向量场，有更一般的积分区域可用 [39, 38]，但我们不打算沿此方向展开。

**定理 6.5.5.** \(\mathbf{BV}(\Omega) = \mathbf{P}(\Omega)\) 且 \(\mathbf{BV}_{\mathrm{loc}}(\Omega) = \mathbf{P}_{\mathrm{loc}}(\Omega)\)。此外，

\[
\mathbf{V}(B,\Omega) = \mathbf{P}(B,\Omega)
\]

对每个使 \(B \cap \Omega\) 可测的 \(B \subset \mathbb{R}^n\) 成立。

**证明.** 包含关系 \(\mathbf{BV}(\Omega) \subset \mathbf{P}(\Omega)\) 是定理 6.5.5 的直接推论。给定 \(B \in \mathbf{P}(\Omega)\)，选取向量场 \(v \in C_c^1(\Omega; \mathbb{R}^n)\) 使 \(\|v\|_{L^\infty(\Omega; \mathbb{R}^n)} \le 1\)，并找到图形 \(A \subset \Omega\) 使得 \(\operatorname{spt} v \subset \operatorname{int} A\)。由于 \(\partial_*(B \cap A) \subset (\partial_* B \cap \Omega) \cup \partial A\)，可见 \(B \cap A\) 属于 \(\mathbf{P}(\mathbb{R}^n)\)，且由命题 5.1.3 也属于 \(\mathbf{BV}(\mathbb{R}^n)\)。由定理 6.5.4，

\[
\begin{aligned}
\int_B \operatorname{div} v(x)\, dx
&= \int_{B \cap A} \operatorname{div} v(x)\, dx
= \int_{\partial_*(B \cap A)} v \cdot \nu_{B \cap A} \, d\mathcal{H}^{n-1} \\
&\le \int_{\partial_*(B \cap A)} |v| \, d\mathcal{H}^{n-1}
\le \int_{(\partial_* B \cap \Omega) \cup \partial A} |v| \, d\mathcal{H}^{n-1} \\
&= \int_{\partial_* B \cap \Omega} |v| \, d\mathcal{H}^{n-1}
\le \mathcal{H}^{n-1}(\partial_* B \cap \Omega).
\end{aligned}
\]

由于 \(v\) 是任意的，\(\mathbf{V}(B,\Omega) \le \mathbf{P}(B,\Omega) < \infty\)，从而 \(B \in \mathbf{BV}(\Omega)\)。因此 \(\mathbf{BV}(\Omega) = \mathbf{P}(\Omega)\)，进而 \(\mathbf{BV}_{\mathrm{loc}}(\Omega) = \mathbf{P}_{\mathrm{loc}}(\Omega)\)。现在选取 \(B \subset \mathbb{R}^n\)



使得 B ∩ Ω 可测，并注意到

V(B ∩ Ω, Ω) = V(B, Ω)   and   P(B ∩ Ω, Ω) = P(B, Ω)

根据 (5.1.1) 与 (4.5.1)。因此，若 V(B, Ω) < ∞ 或 P(B, Ω) < ∞，则 B ∩ Ω ∈ BV(Ω)。在此情形下，等式 V(B, Ω) = P(B, Ω) 由定理 6.5.2 得出。□

**命题 6.5.6.** 设 E ∈ BV(Ω) 且 ε > 0。存在一个开集 U ⊂ Ω，使得下列条件成立：

- 1. ∂_ε E ∩ U = ∂_ε E ∩ Ω；
- 2. P(U) ≤ β[P(E, Ω) + ε]，其中 β = β(n) > 0；
- 3. 集合 U 与 E ∩ U 属于 BV(R^n)；
- 4. 测度 ||Dχ_E|| 与 ||Dχ_{E∩U}|| 在 ∂_ε E ∩ Ω 的子集上相同。

**证明.** 对每个 x ∈ ∂_ε E ∩ Ω，选取 0 < δ_x ≤ 1 使得 B(x, δ_x) ⊂ Ω。由引理 2.2.1，存在一个二进立方体族 C，使得

- a. C 是 ∂_ε E ∩ Ω 的一个星形覆盖；
- b. 对每个 C ∈ C，存在 x_C ∈ C ∩ ∂_ε E ∩ Ω 使得 d(C) < δ_{x_C}；
- c. ∑_{C∈C} d(C)^{n−1} ≤ κ[η^{n−1}(∂_ε E ∩ Ω) + ε]，其中 κ = κ(n) > 0。

令 U := int (∪ C)。条件 (a) 与 (b) 分别蕴含包含关系 ∂_ε E ∩ Ω ⊂ U 与 U ⊂ Ω。因此 ∂_ε E ∩ Ω = ∂_ε E ∩ U。由于

∪{int C : C ∈ C} ⊂ U ⊂ ∪{C : C ∈ C},

集合 U 与 ∪C 是等价的。由定理 6.5.5 与命题 5.1.7，

P(U) = V(∪C) ≤ ∑_{C∈C} V(C) = ∑_{C∈C} P(C) = 2n ∑_{C∈C} d(C)^{n−1}

且 (c) 表明取 β := 2nκ 时 (2) 成立。因此 U ∈ BV(R^n)，因为 (c) 蕴含 |U| < ∞。由包含关系 ∂_ε(E ∩ U) ⊂ (∂_ε E ∩ Ω) ∪ ∂_ε U 可得 E ∩ U ∈ BV(R^n)。由于 ∂_ε E ∩ Ω ⊂ ∂_ε(E ∩ U)，条件 (4) 成立。□

命题 6.5.6 使我们能够从 BV(R^n) 中集合的性质推出 BV(Ω) 中集合的许多性质。因此，在本书余下部分，我们集中于 BV(R^n) 这一族。

## 6.6. BV 集的性质

通量的可加性对图形来说是平凡的（观察 2.1.1），但它对 BV 集也成立，尽管并不平凡。

**定理 6.6.1.** 若 $A,B\in \mathbb{BV}_{\mathrm{loc}}(\mathbb{R}^n)$ 且 $|A\cap B|=0$，则

$\int_{\partial_*(A\cup B)} v\cdot \nu_{A\cup B}\,d\mathcal{H}^{n-1}=\int_{\partial_* A} v\cdot \nu_A\,d\mathcal{H}^{n-1}+\int_{\partial_* B} v\cdot \nu_B\,d\mathcal{H}^{n-1}$

对每个 $v\in L^1(\partial_* A\cup \partial_* B,\mathcal{H}^{n-1};\mathbb{R}^n)$ 成立。

**证明.** 由 $|A\cap B|=0$ 可得 $\chi_{A\cup B}=\chi_A+\chi_B$ 几乎处处成立，从而 $D\chi_{A\cup B}=D\chi_A+D\chi_B$。由于定理 6.5.2 蕴含

$D\chi_{A\cup B}=[\mathcal{H}^{n-1}\llcorner \partial_*(A\cup B)]\llcorner \nu_{A\cup B},$ $D\chi_A=(\mathcal{H}^{n-1}\llcorner \partial_* A)\llcorner \nu_A,\quad D\chi_B=(\mathcal{H}^{n-1}\llcorner \partial_* B)\llcorner \nu_B,$

对 $v$ 的零延拓 $\bar v$ 在 $\mathbb{R}^n$ 上积分即得该定理。$\square$

**注 6.6.2.** 设 $A,B\in \mathbb{BV}_{\mathrm{loc}}(\mathbb{R}^n)$ 且 $|A\cap B|=0$。由于

$\Theta(A\cup B,x)=\Theta(A,x)+\Theta(B,x)$

对每个 $x\in\mathbb{R}^n$ 成立，利用推论 6.4.4, (2)，容易证明集合 $\partial_*(A\cup B)$ 与 $\partial_* A\triangle \partial_* B$ 是 $\mathcal{H}^{n-1}$ 等价的。由极分解的唯一性，等式

$\nu_{A\cup B}\llcorner(\partial_* A-\partial_* B)=\nu_A\llcorner(\partial_* A-\partial_* B),$ $\nu_{A\cup B}\llcorner(\partial_* B-\partial_* A)=\nu_B\llcorner(\partial_* B-\partial_* A),$ $\nu_A\llcorner(\partial_* A\cap \partial_* B)=-\nu_B\llcorner(\partial_* A\cap \partial_* B)$

在 $\mathcal{H}^{n-1}$ 几乎处处成立。由此可见，BV 集通量可加性的几何原因与图形的情形相同。

下一个命题给出一个有用且直观的恒等式。

**命题 6.6.3.** 若 $A,B\in \mathbb{BV}(\mathbb{R}^n)$ 且 $B\subset A$，则

$P(A-B)=P(A)+P(B)-2\mathcal{H}^{n-1}(\partial_* A\cap \partial_* B).$

**证明.** 若 $E\in \mathbb{BV}_{\mathrm{loc}}(\mathbb{R}^n)$，则命题 6.3.7 与推论 6.4.4, (2) 蕴含：对 $\mathcal{H}^{n-1}$ 几乎所有的 $x\in\mathbb{R}^n$，密度 $\Theta(E,x)$ 只取值 $0, 1/2$ 与 $1$。由于

$\Theta(A-B,x)=\Theta(A,x)-\Theta(B,x)$

对每个 $x\in\mathbb{R}^n$ 成立，直接计算表明集合 $\partial_*(A-B)$ 与 $(\partial_* A-\operatorname{cl}_* B)\cup(\operatorname{int}_* A\cap \partial_* B)$ 是 $\mathcal{H}^{n-1}$ 等价的。由于 $\partial_* A\cap \operatorname{int}_* B=\emptyset$ 且 $\partial_* B\subset \operatorname{cl}_* A$，我们得到

$(\partial_* A-\operatorname{cl}_* B)\cup(\operatorname{int}_* A\cap \partial_* B)=(\partial_* A-\partial_* B)\cup(\partial_* B-\partial_* A)$ 命题得证。$\square$

**命题 6.6.4.** 设 E ∈ **BV**(ℝⁿ)。若 C ⊂ ℝⁿ 是凸集，则
**P**(E ∩ C) ≤ **P**(E).

证明. 不妨设 C 是开集。将 C ∩ ℚⁿ 排成 {x₁, x₂, …}，并令 p ≥ n+1 为使 {x₁, …, xₚ} 的凸包为多胞形的最小整数（见引理 4.6.9 之后的段落）。记 Cₖ 为 {x₁, …, xₚ₊ₖ} 的凸包，并注意 {Cₖ} 是一列递增的多胞形，其并集包含 C ∩ ℚⁿ。由于 C 是开集，每个 x ∈ C 都有邻域 U(x,r) ⊂ C。因为 U(x,r) ∩ ℚⁿ 含有集合 {xᵢ₀, …, xⱼ}，其凸包包含 x，故显然 C = ⋃ₖ Cₖ。于是

**P**(E ∩ C) ≤ liminf **P**(E ∩ Cₖ) ≤ **P**(E)

由命题 4.6.10 与 5.1.7 以及定理 6.5.2 得出。□

命题 6.6.4 的另一个证明见 [51, Corollary 19.4]。它基于用 (n−1) 维积分几何测度来计算周长；参见 [46, Section 5.14] 或 [47, Section 2.4]。

**命题 6.6.5.** 若 E ∈ **BV**_loc(ℝⁿ)，则
**P**(E) ≤ ∑ᵢ₌₁ⁿ ∫_{Πᵢ} J⁰[∂^{Lᵤ}(Lᵤ ∩ E)] dℒⁿ⁻¹(u),
**P**(E) ≥ ∫_{Πᵢ} J⁰[∂^{Lᵤ}(Lᵤ ∩ E)] dℒⁿ⁻¹(u), i = 1, …, n.

证明. 由于定理 4.6.6 与命题 4.6.7 蕴含
∫_E div v(x) dx ≤ ∑ᵢ₌₁ⁿ ∫_{Πᵢ} J⁰[∂^{Lᵤ}(Lᵤ ∩ E)] dℒⁿ⁻¹(u)
对每个满足 ‖v‖_{L∞(ℝⁿ;ℝⁿ)} ≤ 1 的 v ∈ Lip(ℝⁿ;ℝⁿ) 成立，第一个不等式直接由定义 5.1.1 与定理 6.5.5 得出。第二个不等式只是不等式 (4.6.1) 的重新表述。□

**命题 6.6.6.** 设 E ∈ **BV**_loc(ℝⁿ)，并假设 **P**(E) < ∞。若 {Eₖ} 是 **BV**(ℝⁿ) 中的序列且 lim **P**(Eₖ) = 0，则
lim **P**(Eₖ ∩ E) = lim **P**(Eₖ − E) = 0.

证明. 对 i = 1, …, n 与 k = 1, 2, …，
Eₖⁱ := { u ∈ Πᵢ : J⁰[∂^{Lᵤ}(Lᵤ ∩ Eₖ)] > 0 }
= { u ∈ Πᵢ : J⁰[∂^{Lᵤ}(Lᵤ ∩ Eₖ)] ≥ 1 }.
由定理 4.6.6，对 $\mathcal{L}^{n-1}$ 几乎所有的 $u \in \Pi_i$，交集 $L_u \cap E_k$ 与有限多个开线段的并是 $\mathcal{L}^1$ 等价的。由此可知，对 $\mathcal{L}^{n-1}$ 几乎所有的 $u \in \Pi_i - E_k^+$，集合 $L_u \cap E_k$ 是 $\mathcal{L}^1$ 可忽略的，集合 $L_u \cap E_k \cap E$ 亦然。利用这一点与命题 6.6.5，

$$
\begin{aligned}
\int_{\Pi_i} \mathcal{G}^0[\partial_*^{L_u}(L_u\cap E_k\cap E)]\,d\mathcal{L}^{n-1}(u)
&= \int_{E_k^+} \mathcal{G}^0[\partial_*^{L_u}(L_u\cap E_k\cap E)]\,d\mathcal{L}^{n-1}(u)\\
&\le \int_{E_k^+} \mathcal{G}^0[\partial_*^{L_u}(L_u\cap E_k)\cup \partial_*^{L_u}(L_u\cap E)]\,d\mathcal{L}^{n-1}(u) \tag{*}\\
&\le \mathbf{P}(E_k)+\int_{E_k^+}\mathcal{G}^0[\partial_*^{L_u}(L_u\cap E)]\,d\mathcal{L}^{n-1}(u).
\end{aligned}
$$

再次应用命题 6.6.5，

$$
\mathcal{L}^{n-1}(E_k^+) \le \int_{\Pi_i} \mathcal{G}^0[\partial_*^{L_u}(L_u\cap E_k)]\,d\mathcal{L}^{n-1}(u) \le \mathbf{P}(E_k).
$$

根据我们的假设，$\lim \mathcal{L}^{n-1}(E_k^+)=0$。由于 $\mathbf{P}(E)<\infty$，

$$
\lim \int_{E_k^+} \mathcal{G}^0[\partial_*^{L_u}(L_u\cap E)]\,d\mathcal{L}^{n-1}(u)=0.
$$

由此与 $(*)$ 我们得到

$$
\lim_{n\to\infty}\sum_{i=1}^n \int_{\Pi_i}\mathcal{G}^0[\partial_*^{L_u}(L_u\cap E_k\cap E)]\,d\mathcal{L}^{n-1}(u)=0,
$$

且命题 6.6.5 蕴含 $\lim \mathbf{P}(E_k\cap E)=0$。剩余的等式 $\lim \mathbf{P}(E_k-E)=0$ 由恒等式 $E_k-E=E_k-(E_k\cap E)$ 及观察 4.2.1 得出。$\square$

考虑集合 $E=B(0,1)$ 与 $E_k=\mathbb{R}^n-B(0,1/k)$，可见对 $E_k\in \mathcal{P}_{\mathrm{loc}}(\mathbb{R}^n)$，命题 6.6.6 不成立。下面的例子表明假设 $\mathbf{P}(E)<\infty$ 同样不能省略。

**例 6.6.7.** 对 $j,k\in\mathbb{N}$，令 $x_k=(k,0,\ldots,0)$ 且

$$
B_{k,j}:=\left\{x\in\mathbb{R}^n:\frac{1}{(2j+1)k}<|x-x_k|^{n-1}<\frac{1}{2jk}\right\}.
$$

由于每个和 $\sum_{j=1}^{\infty}\mathbf{P}(B_{k,j})$ 都发散，存在整数 $p_k\ge 1$ 使得 $\sum_{j=1}^{p_k}\mathbf{P}(B_{k,j})\ge k$。由此可知 $B:=\bigcup_{k=1}^{\infty}\bigcup_{j=1}^{p_k}B_{k,j}$ 是一个局部 BV 集且 $\mathbf{P}(B)=\infty$。现在 $\lim \mathbf{P}[U(x_k,1/k)\cap B]=0$ 且

$$
\lim_{k\to\infty}\mathbf{P}[U(x_k,1/k)\cap B]=\lim_{k\to\infty}\sum_{j=1}^{p_k}\mathbf{P}(B_{k,j})=\infty.
$$





## 6.7. 用图形逼近

在第 2.4 节中，我们将散度定理从二进图形推广到族 $\mathcal{DF}$，该族是 $\mathcal{DF}$ 关于第 2.4 节引入的二进图形收敛性的完备化。我们用 $\mathcal{BV}$ 表示 $\mathbb{R}^n$ 中所有有界 BV 集构成的族，并证明 $\overline{\mathcal{DF}} = \mathcal{BV}(\mathbb{R}^n)$。

第 2.4 节定义的二进图形收敛性可逐字推广为有界 BV 集的收敛性。我们说 $\mathcal{BV}(\mathbb{R}^n)$ 中的序列 $\{E_k\}$ 收敛到集合 $E \subset \mathbb{R}^n$，如果下列条件成立：

- (i) 每个 $E_k$ 都包含于一个固定的紧集 $K \subset \mathbb{R}^n$；
- (ii) $\lim |E_k \triangle E| = 0$ 且 $\sup \mathbf{P}(E_k) < \infty$。

### 命题 6.7.1。

设 $\{E_k\}$ 是 $\mathcal{BV}$ 中收敛到集合 $E \subset \mathbb{R}^n$ 的序列。则 $E \in \mathcal{BV}(\mathbb{R}^n)$，且对每个 $v \in C(\mathbb{R}^n)$，

$$
\lim_{k \to \infty} \int_{\partial_e E_k} v \cdot \nu_{E_k} \, d\mathcal{H}^{n-1} = \int_{\partial_e E} v \cdot \nu_E \, d\mathcal{H}^{n-1}.
$$

**证明。** 由于每个 $E_k$ 都包含于固定紧集 $K \subset \mathbb{R}^n$，$E$ 也如此。由引理 2.4.1，集合 $E$ 是可测的，且 $\lim \chi_{E_k} = \chi_E$ 在 $L^1(\mathbb{R}^n)$ 中成立。由于存在 $w \in C_c(\mathbb{R}^n; \mathbb{R}^n)$ 使得 $w \mid K = v \mid K$，命题由命题 5.5.4 和定理 6.5.2 推出。$\square$

命题 6.7.1 表明 $\overline{\mathcal{DF}} \subset \mathcal{BV}(\mathbb{R}^n)$，并且在 $\overline{\mathcal{DF}}$ 上，第 2.4 节定义的流量 $\overline{F}$ 与由公式 (6.5.1) 定义的流量一致。

### 引理 6.7.2。

设 $Q$ 是一个方体，且 $E \subset Q$ 是满足 $|E| \le |Q|/2$ 的 BV 集。则

$$
\mathscr{H}^{n-1}(\partial Q \cap \partial_e E) \le \beta \mathscr{H}^{n-1}(\mathrm{int} Q \cap \partial_e E)
$$

其中 $\beta = \beta(n) > 0$。

**证明。** 当 $n = 1$ 时引理由命题 6.1.1 推出，故设 $n \ge 2$。由平移不变性，可假设 $Q = [0, h]^n$。交集 $S := Q \cap \Pi_n$ 是 $Q$ 的一个 $(n-1)$ 维面，我们估计 $\mathscr{H}^{n-1}(S \cap \partial_e E)$。令

- $A := \{u \in S : \mathscr{H}^1[\pi_n^{-1}(u) \cap E \cap \overline{Q} \cap \Pi] = h\}$，
- $B := \{u \in S : 0 < \mathscr{H}^1[\pi_n^{-1}(u) \cap E \cap \overline{Q}] < h\}$，

显然 $S \cap \partial_e E \subset A \cup B$，且 $B = \pi_n(\mathrm{int} Q \cap \partial_e E)$。由于 $|E| \le |Q - E|$，相对周长不等式（推论 5.9.13）推出

$$
h\mathscr{H}^{n-1}(A) \le |E| \le \kappa |Q|^{1/n} \mathscr{H}^{n-1}(\mathrm{int} Q \cap \partial_e E) = \kappa h \mathscr{H}^{n-1}(\mathrm{int} Q \cap \partial_e E).
$$

除以 $h > 0$ 并利用 $\mathscr{H}^{n-1}(B) \le \mathscr{H}^{n-1}(\mathrm{int} Q \cap \partial_e E)$，我们得到

$$
\mathscr{H}^{n-1}(S \cap \partial_e E) \le (1 + \kappa)\mathscr{H}^{n-1}(\mathrm{int} Q \cap \partial_e E).
$$

取 $\beta = 2n(1 + \kappa)$，由对称性引理成立。$\square$

### 命题 6.7.3。

设 $E \in \mathcal{BV}(\mathbb{R}^n)$，对整数 $k$，令 $\mathcal{A}$ 为满足 $|Q \cap E| \ge |Q|/2$ 的所有 $k$-方体 $Q$ 的全体。若 $A := \bigcup \mathcal{A}$，则对 $\gamma = \gamma(n) > 0$，

$$
\mathbf{P}(A) \le \gamma \mathbf{P}(E) \quad \text{且} \quad |A \triangle E| \le 2^{-k}\gamma \mathbf{P}(E).
$$

**证明。** 我们假设 $n \ge 2$，因为当 $n = 1$ 时命题由命题 6.1.1 推出。记 $\mathcal{B}$ 为满足 $0 < |Q \cap E| < |Q|/2$ 的所有 $k$-方体 $Q$ 的全体，并令 $B = \bigcup \mathcal{B}$。注意 $\mathcal{A}$ 和 $\mathcal{B}$ 是有限族，$\mathcal{A} \cap \mathcal{B} = \emptyset$，且 $\mathcal{A} \cup \mathcal{B}$ 几乎完全覆盖 $E$。相对等周不等式给出

$$
\begin{aligned}
|A - E| &= \sum_{Q\in\mathcal{A}} |Q - E| = \sum_{Q\in\mathcal{A}} (|Q - E|/|Q|)^{1/n} (|Q - E|)^{(n-1)/n} \\
&\le \kappa \sum_{Q\in\mathcal{A}} |Q|^{1/n} \mathcal{H}^{n-1}(\operatorname{int} Q \cap \partial_* E) \le 2^{-k}\kappa P(E,\operatorname{int} A), \\
|E - A| &= \sum_{Q\in\mathcal{B}} |Q \cap E| = \sum_{Q\in\mathcal{B}} (|Q \cap E|/|Q|)^{1/n} (|Q \cap E|)^{(n-1)/n} \\
&\le \kappa \sum_{Q\in\mathcal{B}} |Q|^{1/n} \mathcal{H}^{n-1}(\operatorname{int} Q \cap \partial_* E) \le 2^{-k}\kappa P(E,\operatorname{int} B).
\end{aligned}
$$

由于 $\operatorname{int} A \cap \operatorname{int} B = \emptyset$，

$$
|A \triangle E| \le 2^{-k}\kappa [P(E,\operatorname{int} A) + P(E,\operatorname{int} B)] \le 2^{-k}\kappa P(E).
$$

现在设 $S$ 是方体 $Q\in\mathcal{A}$ 的一个 $(n-1)$ 维面，使得 $S\subset\partial A$，并令 $Q'$ 是另一个以 $S$ 为 $(n-1)$ 维面的 $k$-方体。显然 $Q'\notin\mathcal{A}$，且

$$
S = [S\cap\partial_*(Q-E)]\cup[S\cap\partial_*(Q\cap E)] \subset [\partial Q\cap\partial_*(Q-E)]\cup[S\cap\partial_*(Q\cap E)].
$$

若 $Q'\notin\mathcal{B}$，则 $S\cap\partial_*(Q\cap E)=S\cap\partial_* E\subset\partial_* E$。另一方面，若 $Q'\in\mathcal{B}$，则

$$
\begin{aligned}
S\cap\partial_*(Q\cap E) &= S\cap\big[(\partial_*(Q\cap E)\cap\partial_*(Q'\cap E))\cup[\partial_*(Q\cap E)-\partial_*(Q'\cap E)]\big] \\
&= \big(S\cap[\partial_*(Q\cap E)\cap\partial_*(Q'\cap E)]\big)\cup(S\cap\partial_* E) \\
&\subset [\partial Q'\cap\partial_*(Q'\cap E)]\cup\partial_* E.
\end{aligned}
$$

由此可得

$$
\partial A \subset \partial_* E \cup \bigcup_{Q\in\mathcal{A}}[\partial Q\cap\partial_*(Q-E)] \cup \bigcup_{Q\in\mathcal{B}}[\partial Q\cap\partial_*(Q\cap E)]. \qquad (*)
$$

由推论 4.2.5 可推出，对每个方体 $Q\subset\mathbb{R}^n$，

$$
\operatorname{int} Q\cap\partial_*(Q-E)=\operatorname{int} Q\cap\partial_*(Q\cap E)=\operatorname{int} Q\cap\partial_* E
$$

因此 $(*)$ 和引理 6.7.2 推出

$$
\begin{aligned}
P(A) &\le P(E)+\beta\sum_{Q\in\mathcal{A}}\mathcal{H}^{n-1}(\operatorname{int} Q\cap\partial_* E)+\beta\sum_{Q\in\mathcal{B}}\mathcal{H}^{n-1}(\operatorname{int} Q\cap\partial_* E) \\
&\le (1+\beta)P(E),
\end{aligned}
$$

且命题对 $\gamma := \max\{\kappa,1+\beta\}$ 成立。$\square$

### 推论 6.7.4. $\mathcal{DF} = \mathcal{BV}_*(\mathbb{R}^n)$。

### 注记 6.7.5。

给定维数 $n$ 和 $k$-方体的网格，命题 6.7.3 断言 $P(A)$ 与 $|A\triangle E|$ 都只依赖于 $P(E)$。熟悉流（currents）的读者会认出命题 6.7.3 是最高维整流的形变定理的一个版本；参见 [33, Theorem 4.2.9] 或 [17, Section 5.1]。

### 定理 6.7.6。

设 $K\subset\mathbb{R}^n$ 是紧集，且 $c\in\mathbb{R}_+$。集合

$$
\mathcal{X} := \{\chi_E : E\subset K \text{ 且 } P(E)\le c\}
$$

是 $L^1(\mathbb{R}^n)$ 的紧子集。

**证明。** 尽管该定理可由定理 5.5.12 和 6.5.5 立即推出，但基于命题 6.6.2 的另一种证明很有启发性。由命题 4.5.3 和 5.1.7 可推出 $\mathcal{X}$ 是 $L^1(\mathbb{R}^n)$ 的闭子集。由于 $L^1(\mathbb{R}^n)$ 是完备的，$\mathcal{X}$ 也是完备的。因此只需证明 $\mathcal{X}$ 是全有界的。取 $\varepsilon > 0$，并回忆对任意可测集 $A, B \subset \mathbb{R}^n$，有

$$
|A \triangle B| = \|\chi_A - \chi_B\|_{L^1(\mathbb{R}^n)}
$$

若 $\gamma$ 是命题 6.7.3 中的常数，选取 $k \in \mathbb{N}$ 使得 $2^{-k}\gamma c < \varepsilon$。用有限族 $\mathcal{C}$ 的 $k$-方体覆盖 $K$，并将 $\mathcal{C}$ 的所有非空子族编号为 $\mathcal{C}_1,\ldots,\mathcal{C}_p$。注意每个 $A_i := \bigcup \mathcal{C}_i$ 的指示函数属于 $L^1(\mathbb{R}^n)$，但不一定属于 $\mathcal{X}$，因为 $A_i$ 不一定包含在 $K$ 中。尽管如此，命题 6.7.3 表明对每个 $\chi_E \in \mathcal{X}$，存在 $A_{i(E)}$ 使得

$$
|A_{i(E)} \triangle E| \le 2^{-k}\gamma P(E) \le 2^{-k}\gamma c < \varepsilon.
$$

因此 $\mathcal{X}$ 被集合 $\{\chi_E \in \mathcal{X} : |E \triangle A_i| < \varepsilon\}$，$i = 1,\ldots,p$，覆盖，这些集合的直径小于 $2\varepsilon$。由于 $\varepsilon$ 任意，$\mathcal{X}$ 是全有界的。$\Box$

我们已经证明有界 BV 集可由二进图形逼近。由于 BV 函数可由 $C^\infty$ 函数逼近（定理 5.6.3），人们期望 BV 集可由边界为 $C^\infty$ 流形的集合逼近。这确实成立，但在我们的阐述中不需要它。感兴趣的读者可参见 [36, Theorem 1.24]。





# 第 3 部分

# 散度定理

# 第 7 章

# 有界向量场

我们将容许向量场的散度定理从二进图形推广到 BV 集。由于 BV 集未必是紧的，我们只关注有界容许向量场。虽然针对 BV 集的证明在概念上与针对图形的证明类似，但其技术层面更为复杂，需要一些预备结果。

## 7.1. 从内部逼近

由命题 6.7.3 可知，每个有界 BV 集都是某个图形序列的 $L^1$ 极限。然而，对于有界 BV 集 $A$，一般不可能找到图形序列 $\{A_k\}$，使其 $L^1$ 收敛于 $A$ 且满足：对所有 $k \in \mathbb{N}$ 有 $A_k \subset A$——即从*内部*收敛；或对所有 $k \in \mathbb{N}$ 有 $A \subset A_k$——即从*外部*收敛。事实上，在例 5.2.6 中，不存在图形序列从外部 $L^1$ 收敛于“鱼子酱”、从内部收敛于“瑞士奶酪”，也不存在从任何一侧收敛于“鱼子酱”与“瑞士奶酪”之并集的图形序列。

另一方面，I. Tamantini 与 C. Giacomelli 证明了：对于有界 BV 集 $A$，存在具有额外正则性性质的 BV 集序列 $\{A_k\}$，使得对所有 $k \in \mathbb{N}$ 有 $A_k \subset A$，且 $\lim \mathbf{P}(A-A_k) = 0$。特别地，这样的序列从内部 $L^1$ 收敛于 $A$：当 $n = 1$ 时由命题 6.1.1，当 $n \geq 2$ 时由等周不等式。

在本节中，我们固定实数 $0 < \alpha < 1$ 与 $\beta > 0$，以及满足 $\mathrm{cl}_\alpha E = E$ 的有界集 $E \in \mathcal{BV}(\mathbb{R}^n)$。我们令

$\mathcal{E} := \{ A \in \mathcal{BV}(\mathbb{R}^n) : A \subset E \}$,

并对每个 $A \in \mathcal{E}$，定义

$F(A) := \beta|E-A| + \mathbf{P}(A) - \alpha \mathcal{H}^{n-1}(\partial_*A \cap \partial_*E).$

注意 $F(A)$ 只依赖于 $A$ 的等价类。不等式 $\alpha \mathcal{H}^{n-1}(\partial_*A \cap \partial_*E) \le \mathbf{P}(A)$ 蕴含该泛函

**引理 7.1.1.** 若 $\{A_k\}$ 是 $\mathcal E$ 中 $L^1$ 收敛于某集合 $A \in \mathcal E$ 的序列，则 $F(A) \le \liminf F(A_k)$。

**证明.** 对 $B \in \mathcal E$，令 $G(B) := \mathcal H^{n-1}(\partial_e B - \partial_i E)$，并注意

$$F(B) = \beta|E - B| + (1-\alpha)\mathbf P(B) + \alpha G(B).$$

由命题 5.1.7，只需证明 $G(A) \le \liminf G(A_k)$。为此，取 $\varepsilon > 0$ 并找到紧集 $K \subset \partial_i E$ 使得 $\mathcal H^{n-1}(\partial_i E - K) < \varepsilon$。若 $U = \mathbb R^n - K$ 且 $B \in \mathcal E$，则

$$\partial_e B - \partial_i E \subset \partial_e B \cap U \subset (\partial_e B - \partial_i E) \cup (\partial_i E - K)$$

对每个 $B \in \mathcal E$ 成立，从而 $G(B) \le \mathbf P(B, U) \le G(B) + \varepsilon$。由定理 6.5.5 与命题 5.1.7，

若集合 $A \in \mathcal E$ 满足下式，则称 $A$ 是 $F$ 的*极小元*，或称 $A$ *极小化* $F$：

$$F(A) = \inf\{F(B) : B \in \mathcal E\}.$$

若 $A$ 极小化 $F$，则任何与 $A$ 等价的集合 $B \in \mathcal E$ 也极小化 $F$。特别地，分别用 $\text{int}_* A$ 或 $\text{cl}_* A$ 替换 $A$，我们可以假设 $F$ 的极小元分别满足 $A = \text{int}_* A$ 或 $A = \text{cl}_* A$。

**引理 7.1.2.** 泛函 $F$ 存在极小元。

**证明.** 令 $c := \inf\{F(B) : B \in \mathcal E\}$。由于 $\emptyset \in \mathcal E$ 且 $F(\emptyset) = \beta|E|$，可见 $c \le \beta|E|$。因此存在 $\mathcal E$ 中的序列 $\{A_k\}$ 使得

$$c \le F(A_k) < c + 1/k, \quad k = 1, 2, \ldots$$

由 $F(A_k) \le \beta|E| + 1$ 可得 $\mathbf P(A_k) \le \beta|E|/(1-\alpha) + 1$。定理 5.5.12 蕴含存在集合 $A \in \mathcal E$ 以及 $\{A_k\}$ 的子列（仍记为 $\{A_k\}$），它 $L^1$ 收敛于 $A$。由引理 7.1.1，

$$c \le F(A) \le \lim F(A_k) = c.$$ 

**引理 7.1.3.** 设 $A$ 是 $F$ 的极小元且 $A = \text{int}_* A$，并设 $x \in \mathbb R^n$。若对 $B_r = B(x, r)$ 有 $\mathcal H^{n-1}(\partial_i A \cap \partial B_r) = 0$，则

$$\begin{align*}
    \mathcal H^{n-1}(\partial_i A \cap B_r) - \alpha \mathcal H^{n-1}(\partial_i E \cap \partial_i A \cap B_r) & \\
    & \le \mathcal H^{n-1}(A \cap \partial B_r) + \beta|A \cap B_r|.
\end{align*}$$

**证明.** 固定 $r > 0$ 使得 $\mathcal H^{n-1}(\partial_r A \cap \partial B_r) = 0$，并定义一个测度

注意对每个 $B \in \mathcal{E}$ 有 $F(B) = \beta|E - B| + \mu(\partial B)$，且我们要证明的不等式转化为

\[ \mu(\partial_* A \cap B_r) \le \mathcal{H}^{n-1}(A \cap \partial B_{s_k}) + \beta|A \cap B_r|. \tag{*} \]

由引理 4.5.5，存在正数递增序列 $\{s_k\}$ 使得 $\lim s_k = r$ 且对 $k = 1, 2, \dots$ 有 $\mathcal{H}^{n-1}(\partial_* A \cap \partial B_{s_k}) = 0$。由于 $A$ 极小化 $F$，对 $C_k := A - B_{s_k}$ 我们得到

\[ \begin{aligned} \beta|E - A| + \mu(\partial_* A) &= F(A) \le F(C_k) = \beta|E - C_k| + \mu(\partial_* C_k), \\ \end{aligned} \]

从而

\[ \begin{aligned} \mu(\partial_* A) &\le \mu(\partial_* C_k) + \beta|A - C_k| \\ &= \mu(\partial_* C_k) + \beta|A \cap B_{s_k}| \le \mu(\partial_* C_k) + \beta|A \cap B_r|. \end{aligned} \]

此外，由于 $B_{s_k} \subset \text{int} \, B_r$，有 $\partial_* A - B_r = \partial_* C_k - B_r$。因此

\[ \begin{aligned} \mu(\partial_* A \cap B_r) &= \mu(\partial_* A) - \mu(\partial_* A - B_r) \\ &= \mu(\partial_* C_k) + \beta|A \cap B_r| - \mu(\partial_* C_k - B_r) \\ &= \mu(\partial_* C_k \cap B_r) + \beta|A \cap B_r| \end{aligned} \]

对 $k = 1, 2, \dots$ 成立。因此为证明 (*)，只需验证

\[ \lim \mu(\partial_* C_k \cap B_r) = \mathcal{H}^{n-1}(A \cap \partial B_r). \tag{**} \]

为此，令 $D_k := B_r - B_{s_k}$，并注意由 $r$ 与 $s_k$ 的选取有 $\mathcal{H}^{n-1}(\partial_* A \cap \partial D_k) = 0$。特别地，

\[ \begin{aligned} \lim \mathcal{H}^{n-1}(\partial_* A \cap D_k) &= \lim \mathcal{H}^{n-1}(\partial_* A \cap \text{int} \, D_k) = 0. \tag{\dagger} \end{aligned} \]

由于 $A = \text{int}_* A$ 且 $C_k = A \cap (\mathbb{R}^n - B_{s_k})$，推论 4.2.5 表明以下各对

\[ \begin{aligned} [\partial_* (A \cap D_k), \quad (\partial_* A \cap D_k) \cup (A \cap \partial D_k)], \tag{\ddagger} \\ [\partial_* C_k, \quad (\partial_* A - B_{s_k}) \cup (A \cap \partial B_{s_k})], \tag{\dagger\dagger\dagger} \end{aligned} \]

均由 $\mathcal{H}^{n-1}$ 等价的集合组成。将第二对中的集合与 $B_r$ 相交，得到一对 $\mathcal{H}^{n-1}$ 等价的集合 $[\partial_* C_k \cap B_r, \quad (\partial_* A \cap D_k) \cup (A \cap \partial B_{s_k})]$。此外，$A = \text{int}_* A$ 与 $A \subset E$ 蕴含 $A \cap \partial E = \emptyset$。因此

\[ \begin{aligned} \mu(\partial_* C_k \cap B_r) &= \mu(\partial_* A \cap D_k) + \mu(A \cap \partial B_{s_k}) \\ &= \mu(\partial_* A \cap D_k) + \mathcal{H}^{n-1}(A \cap \partial B_{s_k}). \end{aligned} \]

由该等式与 $\dagger$，我们通过证明下式来证明 (**)：

\[ \lim \mathcal{H}^{n-1}(A \cap \partial B_{s_k}) = \mathcal{H}^{n-1}(A \cap \partial B_r). \tag{\diamond} \]

通过磨光，定义 $v \in C_1^{1}(\mathbb{R}^n; \mathbb{R}^n)$ 使得对每个 $y \in \text{cl} \, D_k$ 有 $v(y) = (y - x)|y - x|^{-1}$，并注意

\[ v(y) = \begin{cases} \nu_{A \cap D_k}(y) & \text{若 } y \in A \cap \partial B_r, \\ -\nu_{A \cap D_k}(y) & \text{若 } y \in A \cap \partial B_{s_k}. \end{cases} \]

定理 6.5.4 与 (††) 蕴含

$$ \begin{aligned} \int_{A \cap D_k} \operatorname{div} v & =\int_{\partial_\ast(A \cap D_k)} v \cdot \nu_{A \cap D_k} \, d\mathscr{H}^{n-1} \\ & =\int_{\partial_\ast A \cap D_k} v \cdot \nu_{A \cap D_k} \, d\mathscr{H}^{n-1} + \int_{A \cap \partial D_k} v \cdot \nu_{A \cap D_k} \, d\mathscr{H}^{n-1} \\ & =\int_{\partial_\ast A \cap D_k} v \cdot \nu_{A \cap D_k} \, d\mathscr{H}^{n-1}+ \\ & \quad \mathscr{H}^{n-1}(A \cap \partial B_r)-\mathscr{H}^{n-1}(A \cap \partial B_{s_k}) \end{aligned} $$

对 $k=1, 2, \ldots$ 成立。由于 $\lim \int_{A \cap D_k} \operatorname{div} v=0$，且由 (†) 有

$$ \lim \left|\int_{\partial_\ast A \cap D_k} v \cdot \nu_{A \cap D_k} \, d\mathscr{H}^{n-1}\right| \leq \lim |\mathscr{H}^{n-1}(\partial_\ast A \cap D_k)|=0 $$

所需的等式 (*) 得证。$\quad \Box$

**引理 7.1.4.** *若 $A=\operatorname{int}_\ast A$ 极小化 $F$，则 $\operatorname{cl}_\ast A=\operatorname{cl} A$。*

**证明.** 由于命题 6.1.1 表明对任意一维 BV 集 $A$ 有 $\operatorname{cl}_\ast A=\operatorname{cl} A$，我们假设 $n \geq 2$ 并证明 $\operatorname{cl} A \subset \operatorname{cl}_\ast A$。取 $x \in \operatorname{cl} A$，并对每个 $r>0$ 令 $B_r:=B(x, r)$。选取 $R>r>0$ 使得 $|A \cap B_R| \leq \frac{1}{2}|A|$ 且 $\mathscr{H}^{n-1}(\partial_\ast A \cap \partial B_r)=0$。由引理 4.5.5，后一条件对除可数个之外的所有 $0<r<R$ 成立。相对等周不等式与引理 7.1.3 给出

$$ \begin{aligned} (1-\alpha)\kappa|A \cap B_r|^{\frac{n-1}{n}} & \leq (1-\alpha)\mathscr{H}^{n-1}(\partial_\ast A \cap B_r) \\ & \leq \mathscr{H}^{n-1}(\partial_\ast A \cap B_r)-\alpha \mathscr{H}^{n-1}(\partial_\ast A \cap B_r \cap \partial_\ast E) \\ & \leq \mathscr{H}^{n-1}(A \cap \partial B_r)+\beta|A \cap B_r| \\ & \leq \mathscr{H}^{n-1}(A \cap \partial B_r)+\beta|B_R|^{\frac{1}{n}}|A \cap B_r|^{\frac{n-1}{n}} \end{aligned} $$

其中 $\kappa=\kappa(n)>0$。注意 $A=\operatorname{int}_\ast A$ 与 $A \cap U(x, r) \neq \emptyset$ 蕴含 $|A \cap B_r|>0$。除以 $|A \cap B_r|^{\frac{n-1}{n}}$，我们得到

$$ (1-\alpha)\kappa-\beta|B_R|^{\frac{1}{n}} \leq |A \cap B_r|^{\frac{1}{n}} - \mathscr{H}^{n-1}(A \cap \partial B_r). $$

令 $\gamma:=\frac{1}{2}(1-\alpha)\kappa$，并把 $R$ 取得足够小使得 $\beta|B_R|^{\frac{1}{n}} \leq \gamma$。则

$$ \gamma \leq |A \cap B_r|^{\frac{1}{n}} - \mathscr{H}^{n-1}(A \cap \partial B_r) $$

对除可数个之外的所有 $0<r<R$ 成立。由于

$$ |A \cap B_r|=\int_0^r \mathscr{H}^{n-1}(A \cap \partial B_s) \, d s $$

[29, 第 3.4.4 节，命题 1]，前一不等式转化为

$$ \gamma \leq |A \cap B_r|^{\frac{1}{n}-1}\frac{d}{d r}|A \cap B_r|=\frac{n}{dr} \left(|A \cap B_r|^{\frac{1}{n}}\right) $$




该式对 $L^1$ 几乎所有 $0 < r < R$ 成立。在区间 $[0,r]\subset [0,R]$ 上积分，得到对所有 $0 < r < R$ 有 $\gamma r \leq n | A\cap B_r |^{\frac{1}{n}}$。因此

$$0<\frac{1}{\alpha(n)}\left(\frac{\gamma}{n}\right)^n\leq \frac{|A\cap B_r|}{|B_r|}$$

对所有足够小的 $r>0$ 成立。于是 $x\in\text{cl}_* A$。

结合引理 7.1.2 和 7.1.4，我们得到 Tamanini 与 Giacomelli [72] 的上述结果。

**定理 7.1.5.** *设 $E \in \boldsymbol{BV}(\mathbb{R}^n)$。存在 $\boldsymbol{BV}(\mathbb{R}^n)$ 中的序列 $\{E_k\}$，使得 $E_k \subset E$ 且对 $k = 1, 2, \dots$ 有 $\text{cl}_* E_k = \text{cl}_* E$，并且*

$$\lim|E-E_k| = \lim\mathbf{P}(E-E_k) = 0$$

证明。假设 $E = \text{cl}_* E$。对 $k=1, 2, \dots$ 和 $A \in \mathcal{E}$，定义
$F_k(A) := k|E - A| + P(A) - \alpha \mathcal{H}^{n-1}(\partial_* A \cap \partial_* E)$。

由引理 7.1.2 和 7.1.4，每个 $F_k$ 都有极小元 $E_k$，满足
$\text{cl}_* E_k = \text{cl}_* E$。由于对每个 $A \in \mathcal{E}$ 有 $\alpha \mathcal{H}^{n-1}(\partial_* A \cap \partial_* E) \leq \mathbf{P}(A)$，且 $E_k$ 使 $F_k$ 极小，我们得到

$$k|E-E_k| \leq F_k(E_k) \leq F_k(E) \leq (1 - \alpha)\mathbf{P}(E). \quad (*)$$
因此 $\lim|E - E_k| = 0$，从而由命题 5.1.7 得 $\lim\mathbf{P}(E_k) \leq \liminf \mathbf{P}(E_k)$。另一方面，不等式 $(*)$ 给出

$$\begin{aligned} \mathbf{P}(E_k) - \alpha\mathbf{P}(E) & \leq \mathbf{P}(E_k) - \alpha \mathcal{H}^{n-1}(\partial_* E_k \cap \partial_* E) \\ & \leq F_k(E_k) \leq (1 - \alpha)\mathbf{P}(E). \end{aligned}$$
现在首先推出 $\lim\mathbf{P}(E_k) = \mathbf{P}(E)$，然后推出
$\lim \mathcal{H}^{n-1}(\partial_* E_k \cap \partial_* E) = \mathbf{P}(E)$。

这连同命题 6.6.3 蕴含 $\lim\mathbf{P}(E - E_k) = 0.$

## 7.2. *相对导数*

设 $E \subset \mathbb{R}^n$。映射 $\phi : E \rightarrow \mathbb{R}^m$ 在点 $x \in E \cap \text{int}_* E$ 处*相对可微*，如果存在线性映射 $L : \mathbb{R}^n \rightarrow \mathbb{R}^m$，使得

$$\lim_{\substack{y \to x \\ y \in E}} \frac{[\phi(y) - \phi(x) - L(y - x)]}{|y - x|} = 0.$$

线性映射 $L$（由下面的命题 7.2.1 知它是唯一的）称为 $\phi$ 在 $x$ 处的*相对导数*，记作 $D_E\phi(x)$。注意，只要 $x \in \text{int}_* E$，相对可微与可微的概念就一致；特别地，对每个 $x \in \mathrm{int}_* E$ 有 $D_E\phi(x) = D\phi(x)$。若 $A \subseteq E$ 且 $\phi$ 在 $x \in A \cap \mathrm{int}_* A$ 处相对于 $E$ 可微，则限制 $\phi \mid A$ 在 $x$ 处相对于 $A$ 可微，且

$$D_A(\phi \mid A)(x) = D_E\phi(x).$$

**命题 7.2.1.** *若相对导数存在，则它是唯一的。*

*证明。* 设 $x \in E \cap \mathrm{int}_* E$，并假设存在不同的线性映射 $L_1$ 和 $L_2$ 满足以下条件：给定 $\epsilon > 0$，存在 $\delta > 0$，使得对每个 $y \in E \cap U(x, \delta)$ 和 $k = 1,2$，

$$|\phi(y) - \phi(x) - L_k(y - x)| < \epsilon|y - x|$$

由于 $L_1 \ne L_2$，线性映射 $L := L_1 - L_2$ 具有正范数 $N$。令 $\varepsilon := N/4$，并取 $\delta > 0$ 使得对每个 $y \in E \cap U(x, \delta)$ 都有 $(\ast)$ 成立。定义开集

$$S := \{y \in \mathbb{R}^n : |L(y)| > 2\epsilon|y|\} \quad \text{and} \quad T := x + S.$$

若 $S = \emptyset$，则 $N \le 2\epsilon = N/2$，矛盾。由于 $S$ 是开集，它具有正测度，因此 $0 \in \mathrm{cl}\,S$，$S \cap B(0, 1)$ 也是如此。由于对每个 $r > 0$ 有 $rS = S$，我们得到

$$\lim_{r \to 0} \frac{|S \cap B(0, r)|}{|B(0, r)|} = \frac{|S \cap B(0, 1)|}{|B(0, 1)|} > 0,$$

这意味着 $0 \in \mathrm{cl}_* S$。因此 $x \in \mathrm{cl}_* T$，命题 4.2.4 给出 $x \in \mathrm{cl}_*(T \cap E)$；特别地，$T \cap E \cap U(x, \delta) \ne \emptyset$。然而，

$$\begin{aligned} 2\epsilon|y - x| &< |L(y - x)| = |L_1(y - x) - L_2(y - x)| \\ &\le |L_1(y - x) - \phi(y) + \phi(x)| + |\phi(y) - \phi(x) - L_2(y - x)| \\ &< 2\epsilon|y - x| \end{aligned}$$

对每个 $y \in T \cap E \cap U(x, \delta)$ 都成立——矛盾。 \hfill $\square$

利用相对可微映射，我们将 Stepanoff 定理（定理 1.3.3）推广到定义在 $\mathbb{R}^n$ 任意子集上的逐点 Lipschitz 映射。证明与原始 Stepanoff 定理 [33, 定理 3.1.9] 的证明几乎完全相同。我们先从一个预备引理开始。

**引理 7.2.2.** *设 $E \subset \mathbb{R}^n$，$C \subset E \cap \mathrm{int}_* E$，且 $\phi : E \to \mathbb{R}^m$ 满足以下条件：*

- (i) *存在正数 $c$ 和 $\delta$，使得*

  $$|\phi(x) - \phi(y)| \le c|x - y|$$

  对每个 $y \in C$ 和每个 $x \in E \cap U(y, \delta)$；

- (ii) *存在 Lipschitz 映射 $\psi : \mathbb{R}^m \to \mathbb{R}^m$，使得 $\psi \mid C = \phi \mid C$。*

*若 $\psi$ 在点 $z \in C \cap \mathrm{int}_* C$ 处可微，则 $\phi$ 在 $z$ 处相对可微，且 $D_E\phi(z) = D\psi(z)$。*

证明。假设 $\psi$ 在 $z \in C \cap \text{int}_* C$ 处可微，并选取正的 $\varepsilon \leq 1$。减小 $\delta$，我们可以假设对所有 $x \in U(z,\delta)$，

$$|\psi(x) - \psi(z) - D\psi(z)(x - z)| \leq \varepsilon|x - z|.$$

若 $x \in U(z, \delta)$ 且 $r_x := |x - z| > 0$，则 $\operatorname{diam}\{U(x,\varepsilon r_x) \cup \{z\}\} \leq 2r_x$ 且 $s[U(x,\varepsilon r_x) \cup \{z\}] = \alpha(n)(\varepsilon/2)^n$。由引理 4.2.3，

$$\underset{x \to z}{\operatorname{lim}} \frac{|C \cup U(x,\varepsilon r_x)|}{|U(x,\varepsilon r_x)|} = 1.$$

因此再减小 $\delta$，我们可以假设对每个满足 $x \neq z$ 的 $x \in U(z, \delta)$ 都有 $C \cap U(x,\varepsilon r_x) \neq \emptyset$。选取 $x \in E \cap \left[ U(z, \delta) \setminus \{z\} \right]$，并选取点 $y \in C \cap U(x,\varepsilon r_x)$。注意到 $|x-y| < \varepsilon |x-z| < \delta$，且 $\psi(z) = \phi(z)$、$\psi(y) = \phi(y)$；我们得到

$$\begin{aligned}
&|\phi(x) - \phi(z) - D\psi(z)(x - z)| = |\phi(x) - \psi(z) - D\psi(z)(x - z)| \\
& \leq |\phi(x) - \psi(x)| + |\psi(x) - \psi(z) - D\psi(z)(x - z)| \\
& \leq |\phi(x) - \phi(y)| + |\psi(y) - \psi(x)| + \varepsilon|x - z| \\
& \leq (c + \operatorname{Lip}\psi)|x - y| + \varepsilon|x - z| \leq \varepsilon(c + \operatorname{Lip}\psi + 1)|x - z|. \quad \square
\end{aligned}$$

**定理 7.2.3.** 设 $E \subset \mathbb{R}^n$。若 $\phi : E \to \mathbb{R}^m$ 在 $C \subset E \cap \text{int}_* E$ 上逐点 Lipschitz，则 $\phi$ 在几乎所有 $x \in C$ 处相对可微。

证明。对 $j = 1,2,\dots$，用 $C_j$ 表示所有满足下式的 $x \in C$ 的集合：

$$|\phi(x) - \phi(y)| \leq j|x - y| \quad (*)$$

对每个 $y \in E \cap \overline{U}(x, 1/j)$ 成立。则 $C = \bigcup_{j=1}^{\infty} C_j$，且每个 $C_j$ 是直径小于 $1/j$ 的集合 $C_{j,k}$，$k = 1,2,\dots$ 的并。注意到集合 $C_j$ 满足引理 7.2.2 的条件 (i)，因此集合 $C_{j,k}$ 也满足。此外，不等式 $(*)$ 蕴含限制 $\phi \mid C_{j,k}$ 是 Lipschitz 映射。利用命题 1.5.2，将 $\phi \mid C_{j,k}$ 延拓为 Lipschitz 映射 $\psi_{j,k} : \mathbb{R}^n \to \mathbb{R}^m$。由 Rademacher 定理（定理 1.5.3），每个 $\psi_{j,k}$ 在几乎所有 $x \in \mathbb{R}^n$ 处可微。引理 7.2.2 蕴含 $\phi$ 在每个 $C_{j,k} \cap \text{int}_* C_{j,k}$ 中几乎处处相对可微，从而由推论 4.4.4 知在 $C$ 中几乎处处相对可微。 $\square$

**注 7.2.4.** 若定理 7.2.3 中的集合 $E$ 是开集，则我们得到定理 1.5.4 中未加证明引用的 Stepanoff 定理。

设 $E \subset \mathbb{R}^n$，且 $f : E \to \mathbb{R}$ 在点 $x \in E \cap \text{int}_* E$ 处相对可微。实数

$$D_{E,i} f(x) := D_i [D_E f(x)], \quad i = 1,\dots,n,$$

称为 $f$ 在 $x$ 处的*相对偏导数*。换言之，相对偏导数 $D_{E,i}f(x)$ 定义为通常的偏导数




## 7.3. 临界内部

集合 \( E \subset \mathbb{R}^{n} \) 的*临界内部*是集合

\[
\operatorname{int}_{c} E := \left\{x \in \operatorname{int}_{*} E : \lim_{r \to 0} \frac{\mathcal{H}^{n-1}[\partial_{e} E \cap B(x, r)]}{r^{n-1}} = 0\right\}.
\]

一般而言，即使 \( E \) 是紧致 BV 集，\( \operatorname{int}_{c} E \) 也是 \( \operatorname{int}_{*} E \) 的真子集；参见下文例 7.3.3。然而，对于局部 BV 集，本质内部与临界内部之间的差异很小。

### 命题 7.3.1.

若 \( E \in \boldsymbol{\mathcal{BV}}_{\mathrm{loc}}(\mathbb{R}^{n}) \)，则 \( \mathcal{H}^{n-1}(\operatorname{int}_{*} E - \operatorname{int}_{c} E) = 0 \)。

**证明。** 只需选取 \( t > 0 \) 并证明集合

\[
A := \left\{x \in \operatorname{int}_{*} E : \limsup_{r \to 0+} \frac{\mathcal{H}^{n-1}[\partial_{e} E \cap B(x, r)]}{r^{n-1}} > t\right\}
\]

是 \( \mathcal{H}^{n-1} \)-可忽略的。为此，选取正的 \( \varepsilon \) 和 \( \delta \)，并回顾约化测度 \( \mathcal{H}^{n-1} \lfloor_{\partial_{e}} E \) 是 Radon 测度（定理 6.5.2）。由于 \( A \cap \partial_{e} E = \emptyset \)，存在开集 \( U \) 使得 \( A \subset U \) 且 \( \mathcal{H}^{n-1}(\partial_{e} E \cap U) \leq \varepsilon \)。对每个 \( x \in A \)，选取 \( 0 < r_{x} < \delta \) 使得

\[
\frac{\mathcal{H}^{n-1}[\partial_{e} E \cap B(x, r_{x})]}{r_{x}^{n-1}} > t
\]

且 \( B(x, r_{x}) \subset U \)。由 Vitali 定理（定理 4.3.2），存在可数集 \( C \subset A \)，使得 \( \left\{B(x, r_{x}) : x \in C\right\} \) 是一个不相交族，且 \( A \subset \bigcup_{x \in C} B(x, 5 r_{x}) \)。我们计算得到

\[
\mathcal{H}_{\delta}^{n-1}(A) \leq \sum_{x \in C} \alpha(n-1)(5 r_{x})^{n-1} \leq \alpha(n-1) 5^{n-1} t^{-1} \sum_{x \in C} \mathcal{H}^{n-1}[\partial_{e} E \cap B(x, r_{x})] \leq \alpha(n-1) 5^{n-1} t^{-1} \mathcal{H}^{n-1}(\partial_{e} E \cap U) \leq \alpha(n-1) 5^{n-1} t^{-1} \varepsilon.
\]

\( \varepsilon \) 的任意性意味着 \( \mathcal{H}_{\delta}^{n-1}(A) = 0 \)。由于 \( \delta \) 也是任意的，命题得证。 \( \square \)

在本书余下的部分，\( \rho(n) := \frac{1}{8} n^{-3/2} \) 是一个固定的数。若 \( |E| > 0 \) 且

\[
\frac{|E|}{d(E) \mathbf{P}(E)} > \rho(n),
\]

则有界集 \( E \in \mathcal{BV}(\mathbb{R}^{n}) \) 被称为正则的。

直接计算表明，每个立方体 \( C \subset \mathbb{R}^{n} \) 都是正则 BV 集。

我们注意到 \( \rho(n) \) 的取值在很大程度上是任意的。我们的选择简化了下文引理 7.3.2 的证明，但可以使用任何使立方体正则的正值 \( \rho(n) \)；参见下文例 7.3.3。

回顾第 4.2 节，有界集 \( E \subset \mathbb{R}^{n} \)（其直径为正）的形状 \( s(E) \) 定义为比率 \( |E| / d(E)^{n} \)。假设有界集 \( E \in \mathcal{BV}(\mathbb{R}^{n}) \) 是正则的。若 \( n = 1 \)，则由于 \( \mathbf{P}(E) \geq 1 \)，有 \( s(E) > \rho(n) \)。若 \( n \geq 2 \)，则等周不等式意味着 \( |E|^{n-1} \leq \gamma^{n} \mathbf{P}(E)^{n} \)，其中 \( \gamma = \gamma(n) > 0 \)。因此

\[
\begin{aligned}
s(E) & \geq \gamma^{-n} \frac{|E|^{n-1}}{\mathbf{P}(E)^{n}} \cdot \frac{|E|}{d(E)^{n}} \\
&= \gamma^{-n}\left(\frac{|E|}{d(E) \mathbf{P}(E)}\right)^{n} > \left[\frac{\rho(n)}{\gamma}\right]^{n},
\end{aligned}
\]

由此可见，正则的有界 BV 集的形状远离零。

### 引理 7.3.2.

设 \( A \in \mathcal{BV}_{\mathrm{loc}}(\mathbb{R}^{n}) \) 且 \( x \in \operatorname{int}_{*} A \)。若包含 \( x \) 的立方体 \( C \) 足够小，则 \( A \cap C \) 是正则 BV 集。

**证明。** 若 \( r := d(C) \)，则推论 4.2.5 意味着

\[
\mathbf{P}(A \cap C) \leq \mathcal{H}^{n-1}(\partial_{*} A \cap B(x, r)) + \mathbf{P}(C).
\]

我们计算：

\[
\begin{aligned}
\frac{r \mathbf{P}(A \cap C)}{|C|} & \leq \frac{r^{n}}{|C|} \cdot \frac{\mathcal{H}^{n-1}[\partial_{*} A \cap B(x, r)]}{r^{n-1}} + \frac{d(C) \mathbf{P}(C)}{|C|} \\
&= n^{3/2} \frac{\mathcal{H}^{n-1}[\partial_{*} A \cap B(x, r)]}{r^{n-1}} + \frac{1}{4 \rho(n)}.
\end{aligned}
\]

由 \( \operatorname{int}_{*} E \) 的定义及引理 4.2.3，

\[
\lim_{r \to 0} \frac{\mathcal{H}^{n-1}[\partial_{*} A \cap B(x, r)]}{r^{n-1}} = 0 \quad \text{且} \quad \lim_{r \to 0} \frac{|A \cap C|}{|C|} = 1.
\]

因此，对每个足够小的 \( r \)，

\[
\frac{d(A \cap C) \mathbf{P}(A \cap C)}{|A \cap C|} \leq \frac{r \mathbf{P}(A \cap C)}{|C|} \cdot \frac{|C|}{|A \cap C|} \leq \frac{1}{2 \rho(n)} \cdot 2 = \frac{1}{\rho(n)}
\]

引理得证。 \( \square \)

### 例 7.3.3.

假设 \( n = 2 \)，并选取整数 \( k \geq 8 \)。对 \( i = 1, \ldots, k \)，令 \( U_{i} \) 为集合

\[
\left\{(x, y) \in \mathbb{R}^{2} : 0 < y < x^{2} \tan \frac{2 \pi}{k} \text{ 且 } x > 0\right\}
\]

逆时针旋转 \( 2\pi(i-1)/k \) 得到的集合。则 \( A_k := B(0, 1) - \bigcup_{j=1}^{k} U_j \) 是一个紧致 BV 集，直接计算表明原点 \( 0 \)（在 \( \mathbb{R}^{2} \) 中）是 \( \operatorname{int}_{*} A_k \) 中不属于 \( \operatorname{int}_{c} A_k \) 的点。若 \( C_r := [-r, r]^2 \)，则容易看出

\[
\lim_{k \to \infty} \frac{|A_k \cap C_r|}{d(A_k \cap C_r) \mathbf{P}(A_k \cap C_r)} = \frac{1}{(4+k)\sqrt{2}} \to 0 \text{ 当 } k \to \infty.
\]

因此，若 \( k \) 足够大，则对于所有足够小的 \( r > 0 \)，\( A_k \cap C_r \) 都不是正则集。由此可知，无论我们选取多么小的常数 \( \rho(n) > 0 \)，引理 7.3.2 中的假设 \( x \in \operatorname{int}_{*} A \) 都不能省略。

## 7.4. 散度定理

### 引理 7.4.1.

设 \( E \subset \mathbb{R}^{n} \)，\( x \in \operatorname{cl}_{*} E \)，且 \( v \in L^{\infty}(\operatorname{cl}_{*} E, \mathcal{H}^{n-1}; \mathbb{R}^{n}) \)。假设 \( \{B_k\} \) 是 \( \mathbf{BV}(\mathbb{R}^{n}) \) 中的一个序列，使得 \( B_k \subset \operatorname{cl}_{*} E \) 且对 \( k = 1, 2, \dots \) 有 \( x \in B_k \)，并且 \( \lim d(B_k) = 0 \)。则

\[
\limsup \frac{1}{\mathbf{P}(B_k)} \int_{\partial_{*} B_k} v \cdot \nu_{B_k} \, d\mathcal{H}^{n-1} \leq H_S v(x). \quad (1)
\]

另外假设每个 \( B_k \) 都是正则的。对 \( 0 \leq s \leq 1 \)，

\[
\limsup \frac{1}{d(B_k)^{n-1+s}} \left| \int_{\partial_{*} B_k} v \cdot \nu_{B_k} \, d\mathcal{H}^{n-1} \right| \leq \beta H_S v(x) \quad (2)
\]

其中 \( \beta = \beta(n) > 0 \)。若 \( x \in \operatorname{int}_{*} E \) 且 \( v \) 在 \( x \) 处相对可微，则

\[
\lim \frac{1}{|B_k|} \int_{\partial_{*} B_k} v \cdot \nu_{B_k} \, d\mathcal{H}^{n-1} = \operatorname{div}_{*} v(x). \quad (3)
\]

**证明。** 证明类似于推论 2.1.3 的证明。我们可以假设 \( H_S v(x) < \infty \)。选取 \( \varepsilon > 0 \)，对满足 \( B \subset \operatorname{cl}_{*} E \) 的 \( B \in \mathbf{BV}(\mathbb{R}^{n}) \)，令

\[
F(B) := \int_{\partial_{*} B} v \cdot \nu_{B} \, d\mathcal{H}^{n-1}.
\]

存在 \( \delta > 0 \) 使得对每个 \( y \in E \cap \bar{U}(x, \delta) \)，都有 \( |v(y) - v(x)| \leq [H_S v(x) + \varepsilon] \cdot |y - x|^{s} \)。由定理 6.5.4，

\[
\begin{aligned}
F(B_k) &= \int_{\partial_{*} B_k} [v(y) - v(x)] \cdot \nu_{B_k} \, d\mathcal{H}^{n-1}(y) \\
&\leq [H_S v(x) + \varepsilon] \int_{\partial_{*} B_k} |y - x|^{s} \, d\mathcal{H}^{n-1}(y) \\
&\leq [H_S v(x) + \varepsilon] d(B_k)^{s} \mathbf{P}(B_k) \quad (*)
\end{aligned}
\]



对于所有充分大的 $k$。若 $s=0$，由 $\varepsilon$ 的任意性可知不等式 (1) 成立。若 $B_k$ 是正则的，则 $(*)$ 和等周不等式 (1.4.2) 蕴含

$$
\begin{aligned}
F(B_k) &\le [H_{s,v}(x)+\varepsilon]d(B_k)^{-1}\frac{1}{p(n)}|B_k| \\
&\le [H_{s,v}(x)+\varepsilon]\frac{\alpha(n)}{2^np(n)}d(B_k)^{n-1+s}.
\end{aligned}
$$

由于 $\varepsilon$ 是任意的，不等式 (2) 成立，其中 $\beta=\alpha(n)/[2^np(n)]$。最后，假设此外 $x \in \operatorname{int}_{+}E$ 且 $v$ 在 $x$ 处相对可微。令

$$
w: y \mapsto v(x)+[D_{E}v(x)](y-x): \mathbb{R}^n \rightarrow \mathbb{R}^n,
$$

则对于每个 $y \in \mathbb{R}^n$，有 $\operatorname{div} w(y)=\operatorname{div}_E v(x)$，且存在 $\eta>0$ 使得

$$
|v(y)-w(y)|<\varepsilon|y-x|
$$

对所有 $y \in E \cap U(x, \eta)$ 成立。由定理 6.5.4，

$$
\begin{aligned}
\left|F(B_k)-\operatorname{div}_E v(x)|B_k|\right| &= \left|\int_{\partial_*B_k}[v(y)-w(y)]\cdot \nu_{A,B}(y)\, d\mathscr{H}^{n-1}(y)\right| \\
&\le \varepsilon\int_{\partial_*B_k}|y-x|\, d\mathscr{H}^{n-1}(y) \\
&\le \varepsilon d(B_k)\mathbf{P}(B_k)\le \frac{\varepsilon}{p(n)}|B_k|
\end{aligned}
$$

对所有充分大的 $k$ 成立。等式 (3) 得证。

$\square$

### 引理 7.4.2

设 $A \in \mathbf{BV}(\mathbb{R}^n)$ 是一个紧致集，使得 $A=\mathrm{cl}_*A$，并设 $v \in \mathrm{Adm}_+(A;\mathbb{R}^n)$。定义 $f:A \rightarrow \mathbb{R}$ 为

$$
f(x):= \begin{cases} \operatorname{div}_Av(x) & \text{若 } x \in \operatorname{int}_*A \text{ 且 } v \text{ 在 } x \text{ 处相对可微}, \\ 0 & \text{其他情况.} \end{cases}
$$

对于每个 $\varepsilon>0$ 和每个 $\delta:A \rightarrow \mathbb{R}_+$，存在一个 $\delta$-细划分

$$
P = \{\{C_1, x_1\}, \dots, \{C_p, x_p\}\}
$$

使得对于 $i=1, \dots, p$，有 $C_i \in \mathbf{BV}(\mathbb{R}^n)$，$[P]=A$，且

$$
\left|\sum_{i=1}^{p}f(x_i)|C_i|-\int_{\partial_*A}v\cdot \nu_C\, d\mathscr{H}^{n-1}\right|<\varepsilon.
$$

**证明.** 回顾第 2.2 节，$[P]=\bigcup_{i=1}^pC_i$。根据注记 2.3.3，允许向量场 $|v|$ 是有界的且 $\mathscr{H}^{n-1}$ 可测的。设 $\mathbf{C}:=\{C \in \mathbf{BV}(\mathbb{R}^n): C \subset A\}$ 并定义

$$
F:C \mapsto \int_{\partial_*C}v\cdot \nu_C\, d\mathscr{H}^{n-1}: \mathbf{C} \rightarrow \mathbb{R}.
$$

根据注记 2.3.2，存在 $0 < s_k < 1$ 以及互不相交的（可能为空的）集合 $B_k \subset A$，使得 $v$ 在 $A \setminus \bigcup_{k=1}^{\infty} B_k$ 中逐点利普希茨，并且对于 $k = 1,2,\dots$，以下条件成立：

- (i*) 对于每个 $x \in B_k$，$\mathcal{H}^{n-1+s_k}(B_k) < \infty$ 且 $H_{s_k}v(x) < \infty$；
- (ii) 若 $\mathcal{H}^{n-1+s_k}(B_k) > 0$，则对于每个 $x \in B_k$，有 $H_{s_k}v(x)=0$。

我们对集合 $\text{int}_*A$ 和 $A - \text{int}_*A$ 分别论证。虽然 $\text{int}_*A$ 的证明类似于引理 2.3.6，但处理 $A - \text{int}_*A$ 需要新的技巧。

交集 $E_k = B_k \cap \text{int}_*A$，$k=1,2,\dots$，满足条件 $(\mathrm{i}^*)$ 和 (ii)。定理 7.2.3 表明 $\text{int}_*A - \bigcup_{k=1}^{\infty} E_k$ 是互不相交的集合 $E_0$ 和 $D$ 的并集，使得 $\mathcal{H}^{n}(E_0) = 0$ 且 $v$ 在 $D$ 中每个 $x$ 处相对可微。因此 $\operatorname{int}_*A$ 是互不相交的集合 $D, E_0, E_1, \ldots$ 的并集，我们令 $s_0 := 1$。族 $\{ (E_k, s_k) : k = 0,1,\ldots\}$ 是 $\{ (E_k, s_k) : \mathcal{H}^{n-1+s_k}(E_k) > 0\}$ 和 $\{ (E_k, s_k) : \mathcal{H}^{n-1+s_k}(E_k) = 0\}$ 的不相交并集。

我们将这些子族分别枚举为 $\{ (E_i^+, s_i^+) : i \geq 1 \}$ 和 $\{ (E_i^0, s_i^0) : i \geq 1 \}$。对于 $j \in \mathbb{N}$，令 $E_{i,j}^0 := \{ x \in E_i^0 : j-1 \leq H_{s_i^0}v(x) < j\}$ 并定义 $t_i^+ := n - 1 + s_i^+$ 和 $t_i^0 := n - 1 + s_i^0$。现在 $E = \text{int}_*A - D$ 是互不相交的集合 $E_i^+$ 和 $E_{i,j}^0$ 的并集。选取 $\varepsilon > 0$，并选择 $c > \|v\|_{L_{loc}(A,\mathbb{R}^{q})}$ 以及 $c_i > \mathcal{H}^{t_i^+}(E_i^+)$，$i=1,2,\ldots$。由引理 7.4.1，存在 $\beta = \beta(n) > 0$ 和 $\gamma : A \to \mathbb{R}_{+}$ 使得对于每个正则集 $C \in \mathbb{C}$，以下结论成立：

- (1) 若存在 $x \in D \cap C$ 使得 $d(C) < \gamma(x)$，则 $|F(x) \cap (C - F(C))| \leq \varepsilon |C|$；
- (2) 若存在 $x \in E_i^+ \cap C$ 使得 $d(C) < \gamma(x)$，则 $|F(C)| \leq \varepsilon 2^{-t_i^+ c_i^{-1}} d(C)^{t_i^+}$，
- (3) 若存在 $x \in E_{i,j}^0 \cap C$ 使得 $d(C) < \gamma(x)$，则 $|F(C)| \leq \beta j \, d(C)^{t_i^0}$。

通过使 $\gamma$ 变小，我们可以假设对于每个满足 $d(Q) < \gamma(x)$（其中某个 $x \in \text{int}_*A \cap Q$）的立方体 $Q$，交集 $A \cap Q$ 是正则的；参见引理 7.3.2。

将注意力转向集合 $A - \text{int}_*A$，令 $N := (A - \text{int}_*A) \cap \bigcup_{k=1}^{\infty} \{ B_k : s_k = 0 \text{ 且 } \mathcal{H}^{n-1}(B_k) = 0\}$ 以及 $M = (A - \text{int}_*A) - N$。显然 $\mathcal{H}^{n-1}(N) = 0$，且条件 (ii) 蕴含对于每个 $x \in M$，有 $H_0v(x) = 0$。由命题 6.6.6，存在 $\eta > 0$ 使得对于每个满足 $\mathbf{P}(S) \leq \eta$ 的集合 $S \in \mathcal{BV}(\mathbb{R}^n)$，有 $\mathbf{P}(A \cap S) \leq \varepsilon/c$。通过使 $c$ 变大，我们可确保 $\mathcal{H}^{n-1}(M) < c$。此外，根据引理 7.4.1，通过使 $\gamma$ 变小，我们可以假设对于每个满足 $d(C) < \gamma(x)$（其中某个 $x \in M \cap C$）的 $C \in \mathbb{C}$，都有 $|F(C)| \leq \varepsilon c^{-1}\mathbf{P}(C)$ (*)。

选取一个包含 $A$ 的二进图形 $T$，并定义 $\delta: T \to \mathbb{R}_{+}$ 为：若 $x \in A$ 则 $\delta(x) = \gamma(x)$，若 $x \in T-A$ 则 $\delta(x) = \text{dist}(x, A)$。命题 2.2.2 表明存在一个 $\delta$-细划分

$$
P = \{(Q_1, x_1), \dots, (Q_p, x_p)\}
$$

使得 $|P| = T$，且对于固定的 $\kappa = \kappa(n) > 0$，以下结论成立：

- (a) $\sum_{x_k \in N} d(Q_k)^{n-1} \leq (2\pi)^{-1}\eta$，
- (b) $\sum_{x_k \in M} d(Q_k)^{n-1} \leq \kappa\varepsilon$，
- (c) $\sum_{x_k \in B_i^+} d(Q_k)^i \leq \kappa\epsilon_i$，
- (d) $\sum_{x_k \in B_{i,j}^+} d(Q_k)^i \leq \varepsilon \cdot j^{-1}2^{-i-j}.$

若 $C_k := A \cap Q_k$，则 $R := \{(C_k, x_k): x_k \in A\}$ 是一个 $\delta$-细划分，使得 $|R| = A$ 且当 $x_k \in \text{int}_\Sigma A$ 时 $C_k$ 是正则的。我们区分四种情况。

情况 1. 若 $C = \bigcup_{x_k \in N} C_k$ 且 $Q = \bigcup_{x_k \in N} Q_k$，则 $C = A \cap Q$。由不等式 (a)，

$$
\mathbf{P}(Q) \leq \sum_{x_k \in N} \mathbf{P}(Q_k) = 2\pi \sum_{x_k \in N} d(Q_k)^{n-1} \leq \eta
$$

且由 $\eta$ 的选择可知 $\mathbf{P}(C) < \varepsilon/c$。由于 $\|v\|_{L_\infty(A, \mathbb{R}^n)} < c$，我们得到 $|F(C)| \leq c\mathbf{P}(C) \leq \varepsilon$。

情况 2. 由 (*)、推论 4.2.5 和不等式 (b)，

$$
\begin{aligned}
\sum_{x_k \in M} |F(C_k)| &\leq \varepsilon c^{-1} \sum_{x_k \in M} \mathbf{P}(C_k) \\
&\leq \varepsilon c^{-1} \sum_{x_k \in M} \left[2\pi\eta^{-1}(\partial_\ast A \cap \text{int} \, Q_k) + \mathbf{P}(Q_k)\right] \\
&\leq \varepsilon c^{-1}\mathbf{P}(A) + 2\pi\varepsilon c^{-1} \sum_{x_k \in M} d(Q_k)^{n-1} \leq \varepsilon\left[\mathbf{P}(A) + 2\pi\kappa\right].
\end{aligned}
$$

情况 3. 条件 (1) 导致

$$
\sum_{x_k \in D} \left|f(x_k)|C_k| - F(C_k)\right| \leq \varepsilon \sum_{x_k \in D} |C_k| \leq \varepsilon |A|.
$$

情况 4. 条件 (2) 和 (3) 以及不等式 (c) 和 (d) 蕴含

$$
\begin{aligned}
\sum_{x_k \in B} |F(C_k)| &\leq \sum_{i \geq 1} \left[\sum_{x_k \in B_i^+} |F(C_k)| + \sum_{j=1}^{\infty} \sum_{x_k \in B_{i,j}^0} |F(C_k)|\right] \\
&\leq \varepsilon \sum_{i=1}^{\infty} \left[2^{-i}\varepsilon_i^{-1}\sum_{x_k \in B_i^+} d(Q_k)^i + \beta \sum_{j=1}^{\infty} \sum_{x_k \in B_{i,j}^0} j \, d(C_k)^i\right] \\
&\leq \varepsilon \sum_{i=1}^{\infty} 2^{-i} + \varepsilon\beta \sum_{i,j=1}^{\infty} 2^{-i-j} = \varepsilon(\kappa + \beta).
\end{aligned}
$$

由于 $A$ 是集合 $N$，$M$，$D$ 和 $E$ 的不相交并，且对于每个 $x \in A - D$ 有 $f(x) = 0$，该引理通过将情况 1–4 中建立的不等式相加而得证。$\Box$

### 命题 7.4.3

设 $A \in \mathbf{BV} [\mathbb{R}^n]$，且设 $v: \mathrm{cl} _{* A} \rightarrow \mathbb{R}^n$ 是一个有界允许向量场。若 $\operatorname{div}_{\mathrm{cl} _{A}} v$ 属于 $L^{1}(A)$，则

![](img/36b4c32b0578ddea9d7da17b31ad6c87_176_0.png)

**证明.** 由于定理 4.4.2 蕴含 $\partial_{*} \operatorname{cl}_{* A} = \partial_{* A}$，假设 $A = \operatorname{cl}_{*} A$ 不会损失一般性。按引理 7.4.2 定义 $f: A \to \mathbb{R}$，并注意到由我们的假设，$f \in L^{1}(A)$ 且

![](img/36b4c32b0578ddea9d7da17b31ad6c87_176_1.png)

*情况 1.* 设 $A = \operatorname{cl}_{* A}$ 是一个紧致 BV 集。选取 $\varepsilon > 0$，并根据 Henstock 引理（引理 1.2.3）找到与 $f$ 和 $\varepsilon$ 相关的 $\delta: A \to \mathbb{R}_{+}$。若 $P := \left\{\left(B_{1}, x_{1} \right), \ldots, \left(B_{p}, x_{p} \right)\right\}$ 是使引理 7.4.2 成立的 $\delta$-细划分，则

![](img/36b4c32b0578ddea9d7da17b31ad6c87_176_2.png)

$\varepsilon$ 的任意性蕴含所需的等式。

*情况 2.* 设 $A = \operatorname{cl}_{*} A$ 是一个有界 BV 集。利用定理 7.1.5 找到一个紧致 BV 集序列 $\{A_{k}\}$，使得对于 $k = 1, 2, \ldots$，有 $A_{k} \subset A$ 且 $A_{k} = \operatorname{cl}_{*} A_{k}$，并且

![](img/36b4c32b0578ddea9d7da17b31ad6c87_176_3.png)


命题可由以下等式推出

$$\lim_{A_k} \int_{A_k} \operatorname{div}_A v(x)\,dx = \int_A \operatorname{div}_A v(x)\,dx.$$

*情形 3。设* $A = \bigcup_{k} C_k$ *为任意 BV 集。若* $C_k := [-k,k]^n$ *对* $k = 1,2,\ldots$，*则*

$$\lim_{k} \left| \int_{\partial_*(A-C_k)} v \cdot \nu_{A-C_k}\,d\mathcal{H}^{n-1} \right| \le \|v\|_{L^\infty(A)} \operatorname{per}\mathbf{P}(A-C_k) = 0$$

由命题 4.6.11。由于

$$\lim_{k} \int_{A \cap C_k} \operatorname{div}_A(v(x))\,dx = \int_A \operatorname{div}_A v(x)\,dx,$$

应用情形 2 和定理 6.6.1 便完成证明。

### 命题 7.4.4（单位分解）

*设* $\mathbf{O}$ *为* $\mathbb{R}^n$ *的一族开子集。存在非负函数* $\varphi_k \in C_c^\infty(\mathbb{R}^n)$ *使得*

-   *对每个* $k \in \mathbb{N}$ *存在* $O \in \mathbf{O}$ *使得* $\operatorname{supp}\varphi_k \subset O$，
-   $\sum_{k \in \mathbb{N}} \varphi_k(x) = 1$ *对每个* $x \in \bigcup \mathbf{O}$，
-   *族* $\{\operatorname{supp}\varphi_k : k \in \mathbb{N}\}$ *是局部有限的。*

*证明。设* $\Omega = \bigcup \mathbf{O}$。*记* $\mathbf{U}$ *为所有开球* $U(x,r)$ *的族，其中* $x \in \Omega \cap \mathbb{Q}^n$、$r \in \mathbb{Q}_+$，*且对某个* $O \in \mathbf{O}$ *有* $U(x,r) \subset O$。*将* $\mathbf{U}$ *枚举为* $\{U_k : k \in \mathbb{N}\}$。*若* $U_k = U(x,r)$，*令* $V_k := U(x,r/2)$ *且* $B_k := B(x,2r/3)$。*磨光* $B_k$ *的示性函数* $\chi_{B_k}$，*我们得到函数* $\psi_k \in C_c^\infty(\mathbb{R}^n)$ *使得* $\chi_{V_k} \le \psi_k \le 1$ *且* $\operatorname{supp}\psi_k \subset U_k$。*令* $\varphi_1 := \psi_1$，*且对* $k = 1,2,\ldots$，*由公式定义* $\varphi_{k+1} \in C_c^\infty(\mathbb{R}^n)$

定义在 $\mathbb{R}^n$ 上且满足命题 7.4.4 的条件 (1)-(3) 的一族非负函数 $\{\varphi_k : k \in \mathbb{N}\}$ 称为从属于 $\mathbf{O}$ 的*单位分解*。我们的证明沿用 [64, 定理 6.20] 的证明；对于连续单位分解，它适用于任意可分度量空间。

### 定理 7.4.5

*设* $A \in \mathbf{BV}_{\mathrm{loc}}(\mathbb{R}^n)$，*并设* $v : \mathrm{cl}_A A \to \mathbb{R}^n$ *为有界容许向量场。则*

$$\int_A \mathrm{div}_{\mathrm{cl}_A A} v(x)\,dx = \int_{\partial_* A} v \cdot \nu_A\,d\mathcal{H}^{n-1} \quad \tag{7.4.1}$$

*只要* $\mathrm{div}_{\mathrm{cl}_A A} v \in L^1(A)$ *且* $v \upharpoonright \partial_* A \in L^1(\partial_* A, \mathcal{H}^{n-1}; \mathbb{R}^n)$。

**证明。** 若 $\mathrm{sp}\,v$ 是紧的，取开球 $U$ 使得 $\mathrm{sp}\,v \subset U$。当 $A$ 被替换为 $A-U$ 时，等式 (7.4.1) 显然成立；当 $A$ 被替换为 $A \cap U$ 时，由命题 7.4.3 它成立。定理由定理 6.6.1 推出。

若 $v$ 是任意的，用一族开球 $\mathbf{U}$ 覆盖 $\mathrm{cl}_A A$，并选取从属于 $\mathbf{U}$ 的单位分解 $\{\varphi_k : k \in \mathbb{N}\} \subset C_c^\infty(\mathbb{R}^n)$。若 $k \in \mathbb{N}$ 且 $v_k := (\varphi_k \upharpoonright \mathrm{cl}_A A)v$，则

$$\int_A \mathrm{div}_{\mathrm{cl}_A A} v_k(x)\,dx = \int_{\partial_* A} v_k \cdot \nu_A\,d\mathcal{H}^{n-1} \quad (*)$$

由命题 2.3.5 和证明的第一部分。由于族 $\{\mathrm{sp}\,\varphi_k\}$ 是局部有限的且 $\sum_{k \in \mathbb{N}} v_k = v$，我们有

$$\mathrm{div}_{\mathrm{cl}_A A} v(x) = \mathrm{div}_{\mathrm{cl}_A A}\left[\sum_{k \in \mathbb{N}} v_k(x)\right] = \sum_{k \in \mathbb{N}} \mathrm{div}_{\mathrm{cl}_A A} v_k(x)$$

在每个 $x \in \mathrm{int}_A A$ 处，只要 $v$ 在该点相对可微。若 $\mathrm{div}_{\mathrm{cl}_A A} v$ 和 $v \upharpoonright \partial_* A$ 分别属于 $L^1(A)$ 和 $L^1(\partial_* A, \mathcal{H}^{n-1}; \mathbb{R}^n)$，则对等式 $(*)$ 求和即得定理。$\square$

## 7.5. Lipschitz 区域

我们证明 Lipschitz 区域中的 BV 函数具有边界值。利用这一结果，我们证明分量是 BV 函数的向量场的散度定理。

### 命题 7.5.1

*设* $\Omega \subset \mathbb{R}^n$ *为开集，并设* $f, f_k \in BV(\Omega)$，$k = 1,2,\dots$。*若* $\lim \|f_k - f\|_{L^1(\Omega)} = 0$ *且* $\lim \|Df_k\|(\Omega) = \|Df\|(\Omega)$，*则*

$$\lim \int_{\Omega} v \cdot Df_k = \int_{\Omega} v \cdot d(Df)$$

*对每个有界的* $v \in C(\overline{\Omega}; \mathbb{R}^n)$。

**证明。** 取 $\varepsilon > 0$，并找到开集 $U \Subset \Omega$ 使得对 $B := \Omega \setminus U$ 有 $\|Df\|(B) \le \varepsilon$。于是由命题 5.5.4，$\limsup_{k\to\infty} \|Df_k\|(B) \le \|Df\|(B) < \varepsilon$。

首先假设 $v \in C^1(\Omega; \mathbb{R}^n)$ 且 $\beta := \|v\|_{L^\infty(\Omega; \mathbb{R}^n)} < \infty$。选取函数 $\varphi \in C_c^1(\mathbb{R}^n)$ 使得 $\chi_U \le \varphi \le 1$ 且 $\operatorname{spt}\varphi \Subset \Omega$，并计算：

$$
\begin{aligned}
\int_\Omega v \cdot Df_k
&= \int_\Omega \varphi v \cdot Df_k + \int_\Omega (1-\varphi)v \cdot Df_k \\
&= -\int_\Omega f_k\,\operatorname{div}(\varphi v) + \int_B (1-\varphi)v \cdot Df_k \\
&\le -\int_\Omega f_k\,\operatorname{div}(\varphi v) + \beta \|Df_k\|(B), \\
-\lim_{k\to\infty}\int_\Omega f_k\,\operatorname{div}(\varphi v)
&= -\int_\Omega f\,\operatorname{div}(\varphi v) = \int_\Omega \varphi v \cdot d(Df) \\
&= \int_\Omega v \cdot d(Df) + \int_B (\varphi-1)v \cdot d(Df) \\
&\le \int_\Omega v \cdot d(Df) + \beta \|Df\|(B).
\end{aligned}
$$

将这些不等式与 $(*)$ 和 $(**)$ 结合，可得

$$\limsup_{k\to\infty} \int_\Omega v \cdot Df_k \le \int_\Omega v \cdot d(Df) + 2\beta\varepsilon.$$

由于同样的不等式对 $-v$ 也成立，$\varepsilon$ 的任意性给出

$$\limsup_{k\to\infty} \left| \int_\Omega v \cdot Df_k - \int_\Omega v \cdot d(Df) \right| \le \varepsilon\left(\|Df\|(\Omega) + 2\beta\right).$$

若 $v \in C(\Omega; \mathbb{R}^n)$ 有界，使用推论 1.1.2 将 $v \restriction U$ 延拓为向量场 $u \in C_c(\mathbb{R}^n; \mathbb{R}^n)$，并令

$$\beta := \max\{\|v\|_{L^\infty(\Omega; \mathbb{R}^n)}, \|u\|_{L^\infty(\mathbb{R}^n; \mathbb{R}^n)}\}.$$

对 $u$ 作磨光，可得 $w \in C^1(\mathbb{R}^n; \mathbb{R}^n)$ 使得 $\|w\|_{L^\infty(\mathbb{R}^n; \mathbb{R}^n)} \le \beta$ 且 $\|v-w\|_{L^\infty(U; \mathbb{R}^n)} < \varepsilon$。我们得到

命题由 $\varepsilon$ 的任意性推出，因为

$$\lim \int_{\Omega} w \cdot Df_k = \int_{\Omega} w \cdot d(Df)$$

由证明的第一部分应用于 $w|_{\Omega}$。

### 引理 7.5.2

设 $\Omega \subset \mathbb{R}^n$ 为开集。若 $f \in BV(\Omega)$，则

$$\lim_{r \to 0} \frac{\|Df\|[\Omega \cap B(x,r)]}{r^{n-1}} = 0$$

对 $\mathcal{H}^{n-1}$ 几乎所有的 $x \in \partial \Omega$。

**证明。** 对 $\beta > 0$，令 $A_\beta$ 为所有满足下式的 $x \in \partial \Omega$ 的集合

$$\limsup_{r \to 0} \frac{\|Df\|[\Omega \cap B(x,r)]}{r^{n-1}} > \beta.$$

给定 $\delta > 0$ 和 $x \in A_\beta$，找到 $0 < r_x < \delta$ 使得

$$\|Df\|[\Omega \cap B(x,r_x)] > \beta r_x^{n-1}.$$

由 Vitali 定理，存在 $x_i \in A_\beta$ 使得球 $B(x_i,r_{x_i})$ 互不相交且 $A_\beta \subset \bigcup_i B(x_i,5r_{x_i})$。因此

$$\mathcal{H}^{n-1}_{10\delta}(A_\beta) \le \sum_i \alpha(n-1)(5r_{x_i})^{n-1}$$

$$\le 5^{n-1}\beta^{-1}\alpha(n-1)\sum_i \|Df\|[\Omega \cap B(x_i,r_{x_i})] \le \gamma \|Df\|(\Omega_\delta)$$

其中 $\gamma = 5^{n-1}\beta^{-1}\alpha(n-1)$ 且 $\Omega_\delta = \Omega \cap B(\partial \Omega,\delta)$。由于 $\|Df\|(\Omega) < \infty$ 且 $\bigcap_{\delta > 0} \Omega_\delta = \emptyset$，我们推出

$$\mathcal{H}^{n-1}(A_\beta) = \lim_{\delta \to 0} \mathcal{H}^{n-1}_{10\delta}(A_\beta) \le \gamma \lim_{\delta \to 0} \|Df\|(\Omega_\delta) = 0.$$

引理成立，因为

$$\left\{x \in \partial \Omega : \limsup_{r \to 0} \frac{\|Df\|[\Omega \cap B(x,r)]}{r^{n-1}} > 0\right\} = \bigcup_{k=1}^{\infty} A_{1/k}.$$

### 定理 7.5.3

设 $\Omega \subset \mathbb{R}^n$ 为 Lipschitz 区域。若 $f \in BV_{\mathrm{loc}}(\Omega)$，则

$$Tf : x \mapsto \lim_{r \to 0} \frac{1}{|\Omega \cap B(x,r)|} \int_{\Omega \cap B(x,r)} f(y)\,dy : \partial \Omega \to \mathbb{R} \quad (7.5.1)$$

对 $\mathcal{H}^{n-1}$ 几乎所有的 $x \in \partial \Omega$ 有定义，且属于 $L^1_{\mathrm{loc}}(\partial \Omega, \mathcal{H}^{n-1})$。若 $f \in BV(\Omega)$ 且 $\partial \Omega$ 是紧的，则

$$\int_{\partial \Omega} (Tf)v \cdot \nu_\Omega\,d\mathcal{H}^{n-1} = \int_{\Omega} f(x)\operatorname{div}v(x)\,dx + \int_{\Omega} v \cdot d(Df) \quad (7.5.2)$$

对每个满足 $\operatorname{div}v \in L^\infty(\Omega)$ 的连续 $v \in \mathrm{Adm}(\mathrm{cl}\,\Omega; \mathbb{R}^n)$。




## 7.5. 利普希茨域

**证明。** 对于 \(z \in \mathbb{R}^n\)，令 \(z^\prime = \pi_n(z)\) 且 \(z_n = z \cdot e_n\)。固定 \(x \in \partial \Omega\)。在关于 \(x\) 进行适当旋转后，存在一个开圆柱体
$$C(x;r,h) = \pi_n[U(x,r)] \times (x_n - h, x_n + h)$$
以及一个利普希茨函数 \(g: \mathbb{R}^{n-1} \to \mathbb{R}\)，使得
$$\Omega \cap C(x;r,h) = \{y \in C(x;r,h) : g(y^\prime) < y_n\}.$$

令 \(L := \max\{1, \operatorname{Lip} g\}\)，并通过缩小 \(r\)，我们可以假设 \(h = 2Lr\)。若 \(C_{x,r} := C(x,r, 2Lr)\) 且 \(U_{x,r} := \pi_n[U(x,r)]\)，则
$$|g(y^\prime) - x_n| = |g(y^\prime) - g(x^\prime)| \le (\operatorname{Lip} g)|y^\prime - x^\prime| < Lr$$
对于每个 \(y^\prime \in U_{x,r}\) 成立。由此可知，对于每个 \(0 \le s < t \le r\)，交集 \(\Omega \cap C_{x,r}\) 包含开集
$$C_{x,r}(s,t) := \{y \in C_{x,r} : g(y^\prime) + s < y_n < g(y^\prime) + t\}.$$

我们使用利普希茨映射
$$\phi: y^\prime \mapsto \left(y^\prime, g(y^\prime)\right) : U_{x,r} \to \partial \Omega \cap C_{x,r},$$
$$\psi: (y^\prime,t) \mapsto \left(y^\prime, g(y^\prime) + t\right) : U_{x,r} \times (0,r) \to \Omega \cap C_{x,r}(0,r),$$
$$\sigma: (y,t) \mapsto \left(y^\prime, y_n + t\right) : (\partial \Omega \cap C_{x,r}) \times (0,r) \to \Omega \cap C_{x,r}(0,r),$$
以及对于 \(0 < \tau \le r\)，定义一个平移
$$\sigma^\tau: y \mapsto \left(y^\prime, y_n + \tau\right) : \partial \Omega \cap C_{x,r} \to \Omega \cap C_{x,r}(0,r).$$

注意 \(\phi\) 和 \(\psi\) 是满射利普希茨同胚，其雅可比行列式满足 \(1 \le J_\phi \le \beta\)，其中 \(\beta := \sqrt{1 + (\operatorname{Lip} g)^2}\)，且 \(J_\psi = J_{\psi^{-1}} = 1\)。下图

![](img/36b4c32b0578ddea9d7da17b31ad6c87_181_0.png)

是可交换的。给定 \(u: \Omega \to \mathbb{R}\) 和 \(0 < \tau < r\)，令 \(u^\tau := u \circ \sigma^\tau\)；显式为
$$u^\tau: y \mapsto u[y^\prime, g(y^\prime) + \tau] : \partial \Omega \cap C_{x,r} \to \mathbb{R}.$$

**第一部分。** \(f \in C^1(\Omega) \cap BV(\Omega)\)。

*情形 1a.* 令 \(0 < s < t < r\)，并注意到
$$|f^\tau(y) - f^s(y)| = \left|\int_s^t \frac{\partial f}{\partial x_n}[y^\prime, g(y^\prime) + \tau]\, d\tau\right|$$
$$\le \int_s^t \left|Df[y^\prime, g(y^\prime) + \tau]\right|\, d\tau = \int_s^t |(Df)^{*\tau}(y)|\, d\tau$$

对于每个 \(y \in \partial\Omega \cap C_{x,r}\) 成立。鉴于 [29, Section 3.3.3, Theorem 2] 和富比尼定理，上述不等式意味着

$$
\begin{aligned}
\|f^* - f\|_{L^1(\partial\Omega\cap C_{x,r},\mathcal{H}^{n-1})}
&= \int_{\partial\Omega\cap C_{x,r}} |f^*(y)-f(y)|\,d\mathcal{H}^{n-1}(y) \\
&\le \int_{\partial\Omega\cap C_{x,r}} \left(\int_0^1 |(Df)^*[\phi(y)]|\,d\tau\right)d\mathcal{H}^{n-1}(y) \\
&= \int_{C_{x,r}} \left(\int_0^1 |(Df)^*[\phi(y)]|\,d\tau\right)J_\phi(y)\,dy \\
&\le \beta\int_{C_{x,r}(s,t)} |Df[\psi(y',\tau)]|\,dy'\,d\tau \\
&= \beta\int_{C_{x,r}(s,t)} |Df(y)|\,dy = \beta\|Df\|_{C_{x,r}(s,t)}.
\end{aligned}
\tag{*}
$$

由于 \(\bigcap_{t\in(0,1)} C_{x,r}(s,t)=\emptyset\)，且 \(L^1(\partial\Omega\cap C_{x,r},\mathcal{H}^{n-1})\) 是一个完备空间，存在 \(T_x f\in L^1(\partial\Omega\cap C_{x,r},\mathcal{H}^{n-1})\) 满足

$$
\lim_{t\to0}\|T_x f-f\|_{L^1(\partial\Omega\cap C_{x,r},\mathcal{H}^{n-1})}=0.
\tag{**}
$$

此外，固定 \(0<t<r\) 并在 \((*)\) 中令 \(s\to0\)，我们得到

$$
\|T_x f-f\|_{L^1(\partial\Omega\cap C_{x,r},\mathcal{H}^{n-1})}\le \beta\|Df\|_{C_{x,r}(0,t]}.
\tag{***}
$$

*情形 1b.* 给定 \(\rho>0\)，定义

$$
\rho'=\rho\sqrt{1+4L^2}\quad\text{且}\quad\rho''=\frac{\rho}{1+L}.
$$

固定点 \(z\in C_{x,r}\cap\partial\Omega\)，对于 \(s>0\) 令 \(B_s=B(z,s)\)。选取 \(\rho>0\) 使得 \(B_{\rho''}\subset C_{x,r}\)。注意 \(\rho'\) 是使 \(C_{x,r}\subset B_{\rho'}\) 成立的最小半径，并观察

$$
\Omega\cap B_{\rho''}\subset C_{x,r}(0,\rho)\subset\Omega\cap B_{\rho'}.
\tag{\dagger}
$$

若 \(0<s<\rho\)，则通过类似 \((*)\) 的计算，

$$
\|f^*-f\|_{L^1(\partial\Omega\cap C_{x,r},\mathcal{H}^{n-1})}\le\beta\|Df\|_{C_{x,r}(s,t]}.
$$

鉴于 \((†)\)，固定 \(t\) 使得 \(0<t<\rho\)，并令 \(s\to0\)，我们得到

$$
\|T_x f-f\|_{L^1(\partial\Omega\cap C_{x,r},\mathcal{H}^{n-1})}\le\beta\|Df\|_{\Omega\cap B_{\rho'}}.
\tag{\ddagger}
$$

结合 \((†)\)、富比尼定理、[29, Section 3.3.3, Theorem 2] 和 \((‡)\)，

$$
\int_{\Omega \cap B_{\rho'}} |T_x f(z) - f(y)| \, dy \le \int_{C_{x,r}(0,t)} |T_x f(z) - f(y)| \, dy
$$

*情形 1c.* 选取连续的 \(v \in \mathrm{Adm}(c\Omega; \mathbb{R}^n)\)，使得 \(\mathrm{div}\ v\) 属于 \(L^\infty(\Omega)\) 且 \(\mathrm{spt}\ v \subset C_{x,t}\)。选择 \(0 < t < r\) 并令

$$
C^t := \Omega \cap C_{x,r} \setminus C_{x,r}(0,t).
$$

现在 \(f|_{C^t}\) 是连续的、有界的且可容许的，并且 \(\mathrm{div}(fv)\) 属于 \(L^1(\Omega)\)。根据命题 7.4.3，

最后一个等式成立，因为 \((fv)^t = (fv) \circ \sigma^t\)，其中 \(\sigma^t\) 是沿 \(e_n\) 方向平移 \(t\)。由于 \(v\) 是连续的，对于所有 \(y \in \partial \Omega \cap C_{x,r}\)，有 \(\lim_{t \to 0^+} v^t(y) = v(y)\)。令 \(t \to 0\)，等式 \((***)\) 和广义控制收敛定理 [29, Section 1.3, Theorem 4] 得到

$$
\int_{\Omega \cap C_{x,r}} \mathrm{div}(fv) = \int_{\partial \Omega \cap C_{x,r}} (T_x f) v \cdot \nu_{\Omega} \, d\mathcal{H}^{n-1}.
$$

由于 \(\mathrm{spt}\ v \subset C_{x,t}\)，上述等式展开为

$$
\int_\Omega f \, \mathrm{div}\ v + \int_\Omega v \cdot D f = \int_\Omega (T_x f) v \cdot \nu_{\Omega} \, d\mathcal{H}^{n-1}.
$$

**第二部分.  \(f \in BV_{loc}^*(\Omega)。**

*情形 2a.* 根据定理 5.6.3，存在序列 \(\{f_k\}\) 属于 \(C^1(\Omega)\)，使得 \(\lim \|f_k - f\|_{L^1(\Omega)} = 0\) 且 \(\lim \|Df_k\|(\Omega) = \|Df\|(\Omega)\)。固定 \(0 < \varepsilon < r\)，对于每个 \(y \in \partial\Omega \cap C_{x,r}\)，定义

$$
F_k(y) := \frac{1}{\varepsilon} \int_0^\varepsilon (f_k)^t(y) \, dt.
$$

根据富比尼定理和不等式 \((***)\)，

$$
\begin{aligned}
\int_{\partial\Omega \cap C_{x,r}} |T_xf_k(y) - F_k(y)| \, d\mathcal{H}^{n-1}(y)
&= \int_{\partial\Omega \cap C_{x,r}} \left| \frac{1}{\varepsilon} \int_0^\varepsilon [T_xf_k(y) - (f_k)^t(y)] \, dt \right| \, d\mathcal{H}^{n-1}(y) \\
&\le \frac{1}{\varepsilon} \int_0^\varepsilon \|T_xf_k - (f_k)^t\|_{L^1(\partial\Omega \cap C_{x,r}, \mathcal{H}^{n-1})} \, dt \\
&\le \frac{\beta}{\varepsilon} \int_0^\varepsilon \|Df_k\|[C_{x,r}(0,t)] \, dt \\
&\le \beta \|Df_k\|[C_{x,r}(0,\varepsilon)].
\end{aligned}
$$

此外，[29, Section 3.3.3, Theorem 2] 和富比尼定理得到

$$
\begin{aligned}
\int_{\partial\Omega \cap C_{x,r}} |F_k(y) - F_j(y)| \, d\mathcal{H}^{n-1}(y)
&= \frac{1}{\varepsilon} \int_{\partial\Omega \cap C_{x,r}} \left| \int_0^\varepsilon [(f_k)^t(y) - (f_j)^t(y)] \, dt \right| \, d\mathcal{H}^{n-1}(y) \\
&= \frac{1}{\varepsilon} \int_{U_{x,r}} \left( \int_0^\varepsilon [(f_k)^t(\psi(y')) - (f_j)^t(\psi(y'))] \, dt \right) J_\psi(y') \, dy' \\
&\le \frac{\beta}{\varepsilon} \int_{U_{x,r} \times (0,\varepsilon)} \left| f_k[\psi(y',t)] - f_j[\psi(y',t)] \right| \, dy' \, dt \\
&= \frac{\beta}{\varepsilon} \int_{C_{x,r}(0,\varepsilon)} |f_k(y) - f_j(y)| \, dy \\
&\le \frac{\beta}{\varepsilon} \|f_k - f_j\|_{L^1(\Omega)}.
\end{aligned}
$$

结合上述两个不等式与

$$
|T_xf_k - T_xf_j| \le |T_xf_k - F_k| + |F_k - F_j| + |F_j - T_xf_j|,
$$

我们得到

$$
\begin{aligned}
&\|T_xf_k - T_xf_j\|_{L^1(\partial\Omega \cap C_{x,r}, \mathcal{H}^{n-1})} \\
&\quad \le \beta \|Df_k\|[C_{x,r}(0,\varepsilon)] + \frac{\beta}{\varepsilon} \|f_k - f_j\|_{L^1(\Omega)} + \beta \|Df_j\|[C_{x,r}(0,\varepsilon)]
\end{aligned}
$$

对于 \(k, j = 1,2, \ldots\) 和 \(0 < \varepsilon < r\) 成立。现在选择 \(\eta > 0\)。由于

$$
\bigcap \{\Omega \setminus \mathrm{cl}\, C_{x,r}(0,\varepsilon) : 0 < \varepsilon < r \} = \emptyset,
$$




存在 $0 < \varepsilon < r$ 使得 $\|Df\|_{\bar{\Omega} \cap \text{cl } \mathcal{C}_{x,r}(0, \varepsilon)} < \eta$。应用命题 5.5.4，找到 $p \in \mathbb{N}$，使得对每个整数 $k \ge p$ 都有 $\|Df_k\|_{\bar{\Omega} \cap \text{cl } \mathcal{C}_{x,r}(0, \varepsilon)} < \eta$。将整数 $p$ 取得更大，我们可以假设只要 $k, j \ge p$，就有 $\|f_k - f_j\|_{L^1(\Omega)} \le \varepsilon \eta$。因此，对所有整数 $k, j \ge p$，

$$\|T_x f_k - T_x f_j\|_{L^1(\partial \Omega \cap \mathcal{C}_{x,r}, \mathcal{H}^{n-1})} \le 3 \beta \eta .$$

由于 $\eta$ 是任意的，存在 $T_x f \in L^1(\partial \Omega \cap \mathcal{C}_{x,r}, \mathcal{H}^{n-1})$ 使得

$$\lim \|T_x f_k - T_x f\|_{L^1(\partial \Omega \cap \mathcal{C}_{x,r}, \mathcal{H}^{n-1})} = 0. \quad (\dagger\dagger)$$

### 情形 2b

选取 $z \in \partial \Omega \cap \mathcal{C}_{x,r}$，使得下列条件成立：

$$T_x f(z) := \lim T_{x_k} f_k(z), \quad (1)$$

$$\lim_{s \to 0} \frac{|\Omega \cap B_s|}{s^n} = \frac{1}{2} \alpha(n), \quad (2)$$

$$\lim_{s \to 0} \frac{\mathcal{H}^{n-1}(\partial \Omega \cap B_s)}{s^{n-1}} = \alpha(n-1), \quad (3)$$

$$\lim_{s \to 0} \frac{\|Df\|_{(\Omega \cap B_s)}}{s^{n-1}} = 0, \quad (4)$$

$$\lim_{s \to 0} \frac{1}{\mathcal{H}^{n-1}(\bar{B}_s \cap \partial \Omega)} \int_{B_s \cap \partial \Omega} |T_x f(z) - Tf(y)| \, d\mathcal{H}^{n-1}(y) = 0. \quad (5)$$

鉴于 $ (\dagger\dagger)$、推论 6.4.4 和引理 7.5.2，等式 $ (1)\text{--}(4)$ 对 $\mathcal{H}^{n-1}$ 几乎所有的 $z \in \partial \Omega \cap \mathcal{C}_{x,r}$ 成立。等式 $ (5)$ 也同样成立。事实上，将推论 6.2.4 应用于 Radon 测度 $\mathcal{H}^{n-1} \lfloor_{\partial \Omega}$ 以及 $T_x f$ 的零延拓 $\overline{T_x f}$，我们可推出 $\mathcal{H}^{n-1}$ 几乎所有的 $z \in \partial \Omega \cap \mathcal{C}_{x,r}$ 都是 $T_x f$ 的 Lebesgue 点。

定义 $\rho, \rho'$ 和 $\rho''$，使得条件 $(\dagger)$ 成立。由情形 1b，对 $k = 1, 2, \dots$，有 $\int_{\Omega \cap B_{\rho'}} |T_x f_k(z) - f_k(y)| \, dy \le \rho \int_{\partial \Omega \cap B_{\rho'}} |T_x f_k(z) - T_x f_k(y)| \, d\mathcal{H}^{n-1}(y)$ $+ \rho \beta \|Df_k\|_{(\Omega \cap B_{\rho'})}$。若 $k \to \infty$，条件 $ (1)$ 和命题 5.5.4 给出 $\int_{\Omega \cap B_{\rho'}} |T_x f(z) - f(y)| \, dy \le \rho \int_{\partial \Omega \cap B_{\rho'}} |T_x f(z) - T_x f(y)| \, d\mathcal{H}^{n-1}(y)$ $+ \rho \beta \|Df\|_{(\Omega \cap B_{\rho'})}.$

利用该不等式和等式 $ (2)\text{--}(5)$，我们计算

$$\lim_{\rho'' \to 0} \frac{1}{|\Omega \cap B_{\rho''}|} \int_{\Omega \cap B_{\rho''}} |T_x f(z) - f(y)| \, dy = 0$$

对 $\mathcal{H}^{n-1}$ 几乎所有的 $z \in \partial \Omega \cap C_{x,r}$。对所有这样的点 $z$，

$$
T_{z}f(z) = \lim_{s \to 0} \frac{1}{|\Omega \cap B_{s}|} \int_{\Omega \cap B_{s}} f(y) \, dy
$$

由注记 6.2.5。由于前一等式的右端不依赖于 $x$，$T_{x,f}(z)$ 也不依赖于 $x$。因此我们用 $Tf$ 代替 $T_{x,f}$，定理的第一部分得证。

### 情形 2c

假设 $f \in L^{1}(\Omega)$ 且 $\partial \Omega$ 是紧的。则 $Tf$ 属于 $L^{1}(\partial \Omega, \mathcal{H}^{n-1})$。选取 $v \in C(\text{cl } \Omega; \mathbb{R}^{n}) \cap \text{Adm}(\text{cl } \Omega; \mathbb{R}^{n})$，使得 $\text{div} \, v$ 属于 $L^{\infty}(\Omega)$，并注意到 $f \, \text{div} \, v$、$v$ 和 $(Tf) \, v \cdot v_{\Omega}$ 分别属于 $L^{1}(\Omega)$、$L^{1}(\Omega, Df; \mathbb{R}^{n})$ 和 $L^{1}(\partial \Omega, \mathcal{H}^{n-1})$。若某个 $C_{x,r}$ 包含 $\text{sp} \, v$，则由情形 1c，

$$ \int_\Omega f k \, \text{div} \, v + \int_\Omega v \cdot Df_k = \int_{\partial\Omega} (Tf_k) \, v \cdot v_\Omega \, d\mathcal{H}^{n-1} $$

对 $k = 1, 2, \dots$。鉴于定理 2.3.9，若 $\text{sp} \, v \Subset \Omega$，这仍然成立。由情形 2a 和命题 7.5.1 可推出

$$ \int_\Omega f \, \text{div} \, v + \int_\Omega v \cdot d(Df) = \int_{\partial\Omega} (Tf) \, v \cdot v_\Omega \, d\mathcal{H}^{n-1} $$

只要 $\text{sp} \, v \Subset \Omega$ 或对某个 $x \in \partial \Omega$ 有 $\text{sp} \, v \subset C_{x,r}$。注意，我们必须使用命题 7.5.1；因为 $\text{sp} \, v \subset C_{x,r}$ 并不意味着 $v \in C_{c}(\Omega; \mathbb{R}^{n})$，我们不能使用命题 5.5.4。

设 $\{\varphi_{j} : j \in \mathbb{N}\} \subset C^{\infty}(\mathbb{R}^{n})$ 是从属于开集族 $\{\Omega\} \cup \{C_{x,r_{x}} : x \in \partial \Omega\}$ 的单位分解；参见命题 7.4.4。由命题 2.3.5，每个 $v_{j} = v(\varphi_{j} \upharpoonright \text{cl } \Omega)$ 都是可容许的，并且要么对某个 $x \in \partial \Omega$ 有 $\text{sp} \, v_{j} \subset C_{x,r_{x}}$，要么 $\text{sp} \, v_{j} \Subset \Omega$。因此

$$ \int_\Omega f \, \text{div} \, v_j + \int_\Omega v_j \cdot d(Df) = \int_{\partial\Omega} (Tf) \, v_j \cdot v_\Omega \, d\mathcal{H}^{n-1} $$

对 $j = 1, 2, \dots$。由于对每个 $x \in \text{cl } \Omega$ 有 $v(x) = \sum_{j \in \mathbb{N}} \varphi_{j}(x)$，并且由于对每个 $v$ 可微的 $x \in \Omega$ 有 $\text{div} \, v(x) = \sum_{j \in \mathbb{N}} \text{div} \, \varphi_{j}(x)$，等式 (7.5.2) 成立：

$$
\begin{aligned}
\int_\Omega f \, \text{div} \, v + \int_\Omega v \cdot d(Df) &= \sum_{j\in\mathbb{N}} \left( \int_\Omega f \, \text{div} \, v_j + \int_\Omega v_j \cdot d(Df) \right) \\
&= \sum_{j\in\mathbb{N}} \left( \int_{\partial\Omega} (Tf) \, v_j \cdot v_\Omega \, d\mathcal{H}^{n-1} \right) \\
&= \int_{\partial\Omega} (Tf) \, v \cdot v_\Omega \, d\mathcal{H}^{n-1}. \quad \square
\end{aligned}
$$

定理 7.5.3 中定义的函数 $Tf$ 称为 $f$ 的*迹*。我们将 $Tf$ 视为 $f$ 的边界值。

### 引理 7.5.4

设 $\Omega \subset \mathbb{R}^n$ 是开集，$f \in BV(\Omega)$，且 $\varphi \in C^1(\Omega)$。若 $\varphi$ 和 $D\varphi$ 有界，则 $f\varphi \in BV(\Omega)$ 且

$$\|D(f\varphi)\|(\Omega) \le \|\varphi\|_{L^\infty(\Omega)} \|Df\|(\Omega) + \|f\|_{L^1(\Omega)} \|D\varphi\|_{L^\infty(\Omega)}.$$

**证明。** 由定理 5.6.3，存在序列 $\{f_i\}$ 在 $C^\infty(\Omega) \cap BV(\Omega)$ 中，使得 $\lim \|f_i - f\|_{L^1(\Omega)} = 0$ 且 $\lim \|Df_i\|(\Omega) = \|Df\|(\Omega)$。于是 $\lim \|f_i\varphi - f\varphi\|_{L^1(\Omega)} = 0$，并且命题 5.1.7 蕴含

$$
\begin{aligned}
V(f\varphi, \Omega) &\le \liminf_i \|D(f_i\varphi)\|(\Omega) \\
&= \liminf_i \int_\Omega |\varphi| Df_i + f_i D\varphi \\
&\le \liminf_i \left[ \|\varphi\|_{L^\infty(\Omega)} \|Df_i\|(\Omega) + \|f_i\|_{L^1(\Omega)} \|D\varphi\|_{L^\infty(\Omega)} \right] \\
&= \|\varphi\|_{L^\infty(\Omega)} \|Df\|(\Omega) + \|f\|_{L^1(\Omega)} \|D\varphi\|_{L^\infty(\Omega)} < \infty.
\end{aligned}
$$

特别地，$f\varphi \in BV(\Omega)$。$\square$

### 定理 7.5.5

设 $\Omega \subset \mathbb{R}^n$ 是具有紧边界的 Lipschitz 区域。存在常数 $\gamma > 0$，使得

$$\|Tf\|_{L^1(\partial\Omega, \mathcal{H}^{n-1})} \le \gamma \|f\|_{BV(\Omega)}$$

对每个 $f \in BV(\Omega)$。

**证明。** 由于 $|Tf| \le T|f|$，我们可以假设 $f \ge 0$。选取 $x \in \partial\Omega$，并找到圆柱 $C_x = C(x; r, h)$ 和 Lipschitz 函数 $g: \mathbb{R}^{n-1} \to \mathbb{R}$，使得

$$\Omega \cap C_x = \{y \in C_x : g(y') < y_n\}$$

其中 $y_n = y \cdot e_n$ 且 $y' = \pi_n(y)$。令 $\beta := \sqrt{1 + (\text{Lip } g)^2}$，并由推论 6.4.4、(1) 推出对 $\mathcal{H}^{n-1}$ 几乎所有的 $y \in \partial\Omega \cap C_x$ 有 $-e_n \cdot \nu_\Omega(y) \ge 1/\beta$。若 $\text{spt } f \subset C_x$，则由 (7.5.1) 有 $\text{spt } Tf \subset \partial\Omega \cap C_x$。因此，将等式 (7.5.2) 应用于 $f$ 和 $v = -e_n$，我们得到

$$
\begin{aligned}
\int_{\partial\Omega} Tf \, d\mathcal{H}^{n-1} &\le \beta \int_{\partial\Omega} (Tf)(-e_n) \cdot \nu_\Omega \, d\mathcal{H}^{n-1} \\
&= \beta \int_{\Omega} (-e_n) \cdot dDf \le \beta \|Df\|(\Omega).
\end{aligned}
$$

若 $f \in BV(\Omega)$ 是任意的，设 $\{\varphi_k : k \in \mathbb{N}\} \subset C_c^\infty(\mathbb{R}^n)$ 是从属于族 $\{C_x : x \in \partial\Omega\}$ 的单位分解。对 $k = 1, 2, \dots$，

$$
\begin{aligned}
\int_{\partial\Omega} T(\varphi_k f) \, d\mathcal{H}^{n-1} &\le \beta \|D(\varphi_k f)\|(\Omega) \\
&\le \|Df\|(\Omega) + \|f\|_{L^1(\Omega)} \|D\varphi_k\|_{L^\infty(\Omega)} \quad (*)
\end{aligned}
$$

由引理 7.5.4 和证明的第一部分。由于 $\partial\Omega$ 是紧的，且族 $\{\text{spt } \varphi_k : k \in \mathbb{N}\}$ 是局部有限的，存在 $p \in \mathbb{N}$ 和 $\partial\Omega$ 的邻域 $U$，使得对所有整数 $k > p$ 有 $\text{spt } \varphi_k \cap U = \emptyset$。由等式 (7.5.1)，

$$g \mapsto T g : BV(\Omega) \to L^1(\partial\Omega, \mathcal{H}^{n-1})$$

是线性映射。因此，由不等式 (*)，

$$\begin{split}
\int_{\partial \Omega} T f \, d\mathcal{H}^{n-1}
&= \sum_{k=1}^{p} \int_{\partial \Omega} T(\varphi_k f) \, d\mathcal{H}^{n-1}
\leq \beta \sum_{k=1}^{p} \|D(\varphi_k f)\|_{\Omega} \\
&\leq \beta p \|D f\|_{\Omega} + \beta \|f\|_{L^1(\Omega)} \sum_{i=1}^{p} \|D \varphi_i\|_{L^\infty(\Omega)} \\
&\leq \left[\beta \left(p + \sum_{i=1}^{p} \|D \varphi_i\|_{L^\infty(\Omega)}\right) \|f\|_{BV(\Omega)}\right]
\end{split}$$

且 $\gamma = \beta\left[p + \sum_{i=1}^{p} \|D \varphi_i\|_{L^\infty(\Omega)}\right]$ 即为所求常数。

下面的例子表明，在定理 7.5.5 中，边界 $\partial \Omega$ 的紧性不能放宽为 $\mathbf{P}(\Omega) < \infty$。

### 例 7.5.6

假设 $n \geq 2$，并令 $s = 2/(2n-3)$。在 $\mathbb{R}^n$ 中选取序列 $\{x_k\}$，使得当 $j \neq k$ 时 $|x_j - x_k| \geq 2$，并令 $U_k = U(x_k, r_k)$，其中 $r_k = k^{-s}$。开球 $U_k$ 互不相交，且 $\Omega = \bigcup_{k \in \mathbb{N}} U_k$ 是一个 Lipschitz 区域，满足 $|\Omega| < \infty$ 且 $\mathbf{P}(\Omega) < \infty$。令

$$f = \sum_{k=1}^{\infty} k^s \chi_{U_k}$$

我们计算得到 $\mathbf{V}(f, \Omega) = 0$ 且 $\|f\|_{L^1(\Omega)} < \infty$。因此 $f \in BV(\Omega)$。另一方面，由 (7.5.1) 可知，对几乎所有的 $x \in \partial \Omega$，

$$T f(x) = \sum_{k=1}^{\infty} k^s \chi_{\partial U_k}(x)$$

从而 $\|T f\|_{L^1(\partial \Omega, \mathcal{H}^{n-1})} = \infty$。

### 命题 7.5.7

设 $\Omega \subset \mathbb{R}^n$ 是具有紧边界的 Lipschitz 区域。假设 $f \in BV(\Omega)$ 且 $g \in BV(\mathbb{R}^n - \operatorname{cl}\Omega)$，并满足 $\|g\|_{BV(\mathbb{R}^n - \operatorname{cl}\Omega)} < \infty$；令 $h: \mathbb{R}^n \rightarrow \overline{\mathbb{R}}$ 使得 $h \mid \Omega = f$ 且 $h \mid (\mathbb{R}^n - \operatorname{cl}\Omega) = g$。则 $h \in BV(\mathbb{R}^n)$，且

$$\|D h\|(\mathbb{R}^n) = \|D f\|_{\Omega} + \|D g\|(\mathbb{R}^n - \operatorname{cl}\Omega) + \int_{\partial \Omega} |T f - T g| \, d\mathcal{H}^{n-1}.$$

证明。注意 $\mathbb{R}^n - \operatorname{cl}\Omega = \operatorname{ext}_{*}\Omega$。选取 $v \in C_c^1(\mathbb{R}^n; \mathbb{R}^n)$，并将等式 (7.5.2) 应用于 $\Omega$ 和 $\operatorname{ext}_{*}\Omega$。由于 $\partial(\operatorname{ext}_{*}\Omega) = \partial \Omega$ 且 $v_{\operatorname{ext}_{*}\Omega} = -v_{\Omega}$，我们得到

$$\begin{aligned}
-\int_{\mathbb{R}^n} h \operatorname{div} v \, dx
&= -\int_{\Omega} f \operatorname{div} v \, dx - \int_{\operatorname{ext}_{*}\Omega} g \operatorname{div} v \, dx \\
&= \int_{\Omega} v \cdot d(Df) - \int_{\partial \Omega} (Tf) \cdot v \, d\mathcal{H}^{n-1} \quad (*) \\
&\quad + \int_{\operatorname{ext}_{*}\Omega} v \cdot d(Dg) + \int_{\partial \Omega} (Tg) \cdot v \, d\mathcal{H}^{n-1}.
\end{aligned}$$

若 $\|v\|_{L^\infty(\mathbb{R}^n; \mathbb{R}^n)} \leq 1$，则

$$-\int_{\mathbb{R}^n} h \operatorname{div} v \, dx \leq \|Df\|(\Omega) + \|Dg\|(\operatorname{ext}_{*}\Omega) + \int_{\partial \Omega} |Tg - Tf| \, d\mathcal{H}^{n-1}.$$

$v$ 的任意性蕴含 $h \in BV(\mathbb{R}^n)$，且

$$\|Dh\|(\mathbb{R}^n) \leq \|Df\|(\Omega) + \|Dg\|(\operatorname{ext}_{*}\Omega) + \int_{\partial \Omega} |Tg - Tf| \, d\mathcal{H}^{n-1}. \quad (**)$$

现在 $h \in BV(\mathbb{R}^n)$ 蕴含 $\int_{\mathbb{R}^n} v \cdot d(Dh) = -\int_{\mathbb{R}^n} h \operatorname{div} v \, dx$。由等式 $(*)$，

$$\begin{aligned}
\int_{\mathbb{R}^n} v \cdot d(Dh)
&= \int_{\Omega} v \cdot d(Df) + \int_{\operatorname{ext}_{*}\Omega} v \cdot d(Dg) \\
&\quad + \int_{\partial \Omega}(Tg - Tf) \, v \cdot \nu_{\Omega} \, d\mathcal{H}^{n-1}
\end{aligned} \quad (*)$$

对每个 $v \in C_c^1(\mathbb{R}^n; \mathbb{R}^n)$ 成立。特别地，

$$\int_{\Omega} v \cdot d(Dh) = \int_{\Omega} v \cdot d(Df)$$

当 $\operatorname{spt} v \subset \Omega$ 时。因此，将 $Df$ 视为 $\mathbb{R}^n$ 中支撑在 $\Omega$ 内的测度，命题 5.3.11 表明 $Dh \lfloor \Omega = Df$。类似地，将 $Dg$ 视为 $\mathbb{R}^n$ 中支撑在 $\operatorname{ext}_{*}\Omega$ 内的测度，我们可证 $Dh \lfloor \overline{\operatorname{ext}_{*}\Omega} = Dg$。记 $Tg - Tf$ 的零延拓为 $\overline{Tg - Tf}$，则等式 $(*)$ 化为

$$\begin{aligned}
\int_{\mathbb{R}^n} v \cdot d(Dh)
&= \int_{\mathbb{R}^n} v \cdot d(Dh \lfloor \Omega) + \int_{\mathbb{R}^n} v \cdot d(Dh \lfloor \operatorname{ext}_{*}\Omega) \\
&\quad + \int_{\mathbb{R}^n} (\overline{Tg - Tf}) \, v \cdot \nu_{\Omega} \, d\mathcal{H}^{n-1}
\end{aligned}$$

对每个 $v \in C_c^1(\mathbb{R}^n; \mathbb{R}^n)$ 成立。再次应用命题 5.3.11 得到

$$Dh = Dh \lfloor \Omega + Dh \lfloor \operatorname{ext}_{*}\Omega + \mathcal{H}^{n-1} \lfloor (\overline{Tg - Tf}) \, \nu_{\Omega}.$$

我们推出 $Dh \lfloor \partial \Omega = \mathcal{H}^{n-1} \lfloor \overline{(Tg - Tf)} \, \nu_{\Omega}$，从而

$$Dh(\partial \Omega) = \int_{\partial \Omega} (Tg - Tf) \, \nu_{\Omega} \, d\mathcal{H}^{n-1}.$$

根据命题 5.3.7，

$$\|Dh\|(\partial \Omega) = \int_{\partial \Omega} |Tg - Tf| \, d\mathcal{H}^{n-1}$$

命题由观察 5.3.12 得出：

$$\begin{aligned}
\|Df\|(\Omega) + \|Dg\|(\operatorname{ext}_{*}\Omega) + \int_{\partial \Omega} |Tg - Tf| \, d\mathcal{H}^{n-1} \\
= \|Dh\|(\Omega) + \|Dh\|(\operatorname{ext}_{*}\Omega) + \|Dh\|(\partial \Omega) = \|Dh\|(\mathbb{R}^n).
\end{aligned}$$

### 推论 7.5.8

设 $\Omega \subset \mathbb{R}^n$ 是具有紧边界的 Lipschitz 区域，并令 $f \in BV(\Omega)$。$f$ 的零延拓 $\tilde{f}$ 属于 $BV(\mathbb{R}^n)$，且存在与 $f$ 无关的常数 $\kappa > 0$，使得

$$\|\tilde{f}\|_{BV(\mathbb{R}^n)} \leq \kappa \|f\|_{BV(\Omega)},$$

证明。命题 7.5.7 与定理 7.5.5 蕴含 $\tilde{f} \in BV(\mathbb{R}^n)$，且

$$\begin{aligned}
\|\tilde{f}\|_{BV(\mathbb{R}^n)}
&= \|\tilde{f}\|_{L^1(\mathbb{R}^n)} + \|D\tilde{f}\|(\mathbb{R}^n) \\
&= \|f\|_{L^1(\Omega)} + \|Df\|(\Omega) + \|Tf\|_{L^1(\partial\Omega, \mathcal{H}^{n-1})} \\
&\leq \|f\|_{L^1(\Omega)} + \gamma \|f\|_{BV(\Omega)} = (\gamma + 1)\|f\|_{BV(\Omega)}
\end{aligned}$$

其中 $\gamma > 0$ 是与 $f$ 无关的常数。

### 注 7.5.9

推论 7.5.8 推广了定理 5.8.3。由此可知，当 $\Omega$ 是有界 Lipschitz 区域时，推论 5.8.4，从而引理 5.9.2，成立。对于 Poincaré 不等式（定理 5.9.11）和相对等周不等式（定理 5.9.12）也同样成立，只是 $\Omega_\varepsilon$ 可能没有定义。

### 引理 7.5.10

若 $g \in BV(\mathbb{R}^n)$，则 $\lim \|g - g\chi_{B(0,k)}\|_{BV(\mathbb{R}^n)} = 0$。

证明。若 $U_k = \mathbb{R}^n - B(0,k)$，则 $g - g\chi_{B_k} = g\chi_{U_k}$，且不妨假设 $g \geq 0$。由于对 $k = 1,2,\dots$，单位外法向量

$$\nu_{U_k}: x \mapsto -x/|x| : \partial U_k \to \mathbb{R}^n$$

是 Lipschitz 的，且 $\operatorname{Lip}\nu_{U_k} \leq 2$，因此由命题 1.5.2 可将其延拓为 Lipschitz 向量场 $v_k: \mathbb{R}^n \to \mathbb{R}^n$，使得

$$\|v_k\|_{L^\infty(\mathbb{R}^n; \mathbb{R}^n)} \leq 1 \qquad \text{and} \qquad \operatorname{Lip} v_k \leq 2\sqrt{n};$$

特别地，$\|\operatorname{div} v_k\|_{L^\infty(\mathbb{R}^n)} \leq 2n^{3/2}$。根据等式 (7.5.2)，

$$\begin{aligned}
\int_{\partial U_k} T(g \upharpoonright U_k) \, d\mathcal{H}^{n-1}
&= \int_{\partial U_k} T(g \upharpoonright U_k) \, v_k \cdot \nu_{U_k} \, d\mathcal{H}^{n-1} \\
&= \int_{U_k} g(x) \operatorname{div} v_k(x) \, dx + \int_{U_k} v_k \cdot d(Dg) \\
&\leq 2n^{3/2} \int_{U_k} g(x) \, dx + \|Dg\|(U_k),
\end{aligned}$$

由于 $\bigcap_{k=1}^\infty U_k = \emptyset$，且命题 7.5.7 蕴含

$$\|D(g\chi_{U_k})\|(\mathbb{R}^n) = \|Dg\|(U_k) + \int_{\partial U_k} T(g \upharpoonright U_k) \, d\mathcal{H}^{n-1},$$

引理得证。

下一个命题是定理 5.10.2 的预期推广，并且通过外推，也是推论 5.10.3 的推广。

### 命题 7.5.11

设 $\phi: \mathbb{R}^n \rightarrow \mathbb{R}^n$ 是 Lipschitz 映射。若 $g$ 属于 $BV(\mathbb{R}^n)$，则 $\phi \# g$ 也属于 $BV(\mathbb{R}^n)$，且

![](img/36b4c32b0578ddea9d7da17b31ad6c87_191_0.png)

证明。对 $k = 1,2,\ldots$，令 $B_k = B(0,k)$ 且 $g_k = g\chi_{B_k}$。由 (5.10.1) 和 (5.10.2) 可知，对每个 $y \in \mathbb{R}^n$，$\lim_{k\to\infty} \phi \# g_k(y) = \phi \# g(y)$，且

![](img/36b4c32b0578ddea9d7da17b31ad6c87_191_1.png)

因此 $\phi \# g = \lim_{k\to\infty} \phi \# g_k$ 在 $L^1(\mathbb{R}^n)$ 中成立，且所需不等式

![](img/36b4c32b0578ddea9d7da17b31ad6c87_191_2.png)

由命题 5.1.7、定理 5.10.2 和引理 7.5.10 得出。$\square$

## 7.6. BV 向量场

对开集 $\Omega \subset \mathbb{R}^n$，以显然的方式定义线性空间 $BV(\Omega; \mathbb{R}^n)$。选取 $v = (v_1, \ldots, v_n)$ 属于 $BV(\Omega; \mathbb{R}^n)$，并注意

![](img/36b4c32b0578ddea9d7da17b31ad6c87_191_3.png)

是 $\Omega$ 中的符号测度；参见第 5.5 节。若 $\mu_+$ 和 $\mu_-$ 分别为 $\operatorname{div} v$ 的正部和负部，令 $L_{\operatorname{div}v} := L_{\mu_+} - L_{\mu_-}$，其中 $L_{\mu_{\pm}}$ 是例 3.1.2 (2) 中定义的分布。由于对每个试验函数 $\varphi \in \mathcal{D}(\Omega)$，定理 5.5.1 蕴含

![](img/36b4c32b0578ddea9d7da17b31ad6c87_191_4.png)

我们可知 $L_{\operatorname{div}v}$ 是例 3.1.2 (3) 中定义的 $v$ 的分布散度 $F_v$。若 $\Omega$ 是 Lipschitz 区域，我们定义向量场

![](img/36b4c32b0578ddea9d7da17b31ad6c87_191_5.png)

属于 $L^1(\partial \Omega, \mathcal{H}^{n-1}; \mathbb{R}^n)$，称为 $v$ 的迹；参见定理 7.5.3。

### 定理 7.6.1

设 $\Omega \subset \mathbb{R}^n$ 是具有紧边界的 Lipschitz 区域。若 $w \in BV(\Omega; \mathbb{R}^n)$，则




## 7. 有界向量场

**证明。** 将 $f := w_{i}$ 和 $v := e_{i}$ 代入等式 (7.5.2)，我们得到
$$ D_{i} w_{i}(\Omega)=\int_{\Omega} e_{i} \cdot d(D w_{i})=\int_{\partial \Omega}\left(T w_{i}\right)\left(e_{i} \cdot \nu_{\Omega}\right) d \mathscr{H}^{n-1} $$
其中 $i=1, \ldots, n$。对这些等式求和即可完成证明。 $\square$

**注 7.6.2.** 定理 7.5.3 及其推论适用于比 Lipschitz 域 [75, 定义 5.10.1] 更一般的集合。这类集合的最大族在 [1, 定义 3.20] 中被抽象定义；其元素被称为延拓域（extension domains）。

**注 7.6.3.** 设 $v \in L^{\infty}\left(\mathbb{R}^{n} ; \mathbb{R}^{n}\right)$ 是一个向量场，其分布散度是一个符号测度 $\mu$；具体而言，设 $v$ 满足
$$ \int_{\mathbb{R}^{n}} \varphi \, d \mu=-\int_{\mathbb{R}^{n}} v \cdot D \varphi $$
对所有 $\varphi \in \mathcal{D}\left(\mathbb{R}^{n}\right)$ 成立。已经证明，对于任意有界集 $A \in \mathscr{B V}\left(\mathbb{R}^{n}\right)$，归一化条件为 $A=\mathrm{cl}_{*} A$，向量场 $v$ 有一个“迹” $T v$，它属于 $L^{\infty}\left(\partial_{*} A, \mathscr{H}^{n-1} ; \mathbb{R}^{n}\right)$ 并满足
$$ \mu(A)=\int_{\partial_{*} A}\left(T v\right) \cdot \nu_{A} d \mathscr{H}^{n-1} . $$
这个结果相对较新。它归功于 G.-Q. Chen、M. Torres 和 W.P. Ziemer [15, 16]，以及独立地归功于 M. Silhavy [74]，后者用不同的方法证明了它。

# 第 8 章

# 无界向量场

我们证明，对于在码维数大于 1 且上 Minkowski 内容有限的紧集上无界的容许向量场，散度定理仍然成立。向量场的增长必须与例外集的 Minkowski 内容成比例地受到控制。

## 8.1. Minkowski 内容

设 $E \subset \mathbb{R}^n$ 且 $t \geq 0$。$E$ 的 *t 维上 Minkowski 内容* 是扩展实数
$$\mathcal{M}^{*,t}(E):=\limsup_{r \to 0}\frac{[B(E,r)]}{r^{n-t}}.$$

一般地，函数 $\mathcal{M}^{*,t}:E\mapsto\mathcal{M}^{*,t}(E)$ 不是 $\mathbb{R}^n$ 上的测度；参见例 8.1.3。尽管如此，上 Minkowski 内容提供了关于 $\mathbb{R}^n$ 子集的有用信息。我们仅将其应用于紧集，因为 $\mathcal{M}^{*,t}(E) = \mathcal{M}^{*,t}(\operatorname{cl} E)$，且每当 $E$ 无界时 $\mathcal{M}^{*,t}(E) = \infty$。对于紧集 $K \subset \mathbb{R}^n$，我们有
$$\mathcal{M}^{*,0}(K) = \alpha(n)\mathcal{H}^{0}(K)\quad\text{且}\quad\mathcal{M}^{*,n}(K) = |K|;$$
若 $t > n$，则 $\mathcal{M}^{*,t}(K) = 0$。

**注 8.1.1.** 为了对某些特殊集实现等式 $\mathcal{H}^t(E) = \mathcal{M}^{*,t}(E)$，$\mathcal{M}^{*,t}(E)$ 的定义通常带有一个依赖于 $n$ 和 $t$ 的归一化常数；参见 [46, 第 5.5 节] 和 [33, 第 3.2.37 节]。对我们的目的而言，这是不必要的，因为我们只感兴趣于区分以下情况：
$$\mathcal{M}^{*,t} = 0,\quad 0 < \mathcal{M}^{*,t}(E) < \infty,\quad\mathcal{M}^{*,t}(E) = \infty.$$

**命题 8.1.2.** *对于每个紧集* $K \subset \mathbb{R}^n$ *和每个* $t \geq 0$，
$$\mathcal{H}^t(K) \leq 2^t\frac{\alpha(t)}{\alpha(n)}\mathcal{M}^{*,t}(K).$$

$^1$用“下极限”（lim inf）代替“上极限”（lim sup）定义了 *t 维下 Minkowski 内容* $\mathcal{M}^{*,t}(E)$ — 本书中未使用此概念。

**证明。** 只需假设 $K \neq \emptyset$ 且 $0 < t < n$ 即可。对于 $r > 0$，*覆盖数* $N(K,r)$ 是最小的 $p \in \mathbb{N}$，使得 $K$ 可以被 $p$ 个半径为 $r$ 的闭球覆盖；而*堆积数* $P(K,r)$ 是最大的 $q \in \mathbb{N}$，使得存在 $q$ 个互不相交的半径为 $r$ 的闭球，其中心位于 $K$ 中。

**断言。** $N(K,2r) \le P(K,r)$ 且 $P(K,r)\alpha(n)r^n \le |B(K,r)|$。

*断言的证明。* 设 $N := N(K,2r)$ 且 $P := P(K,r)$。如果 $N > P$，则存在互不相交的球 $B(x_i,r)$ 其中 $x_i \in K$，并且存在 $x \in K - \bigcup_{i=1}^P B(x_i,2r)$。因此球 $B(x_1,r),\dots,B(x_P,r),B(x,r)$ 是互不相交的，这与定义矛盾。由于 $\bigcup_{i=1}^P B(x_i,r) \subset B(K,r)$，第二个不等式得证。

选取 $\delta > 0$，并用 $N(K,2\delta)$ 个半径为 $2\delta$ 的闭球覆盖 $K$。利用上述断言，我们计算
$$N^t_{c\delta}(K) \le \alpha(t)N(K,2\delta) (2\delta)^t \le 2^t \frac{\alpha(t)}{\alpha(n)} \delta^{t-n} P(K,\delta)\alpha(n)\delta^n$$
$$\le 2^t \frac{\alpha(t)}{\alpha(n)} \cdot \frac{|B(K,\delta)|}{\delta^{n-t}},$$
令 $\delta \to 0$ 即得命题结论。

**例 8.1.3.** 设 $n=2$ 且 $0 < t < 2$。令 $x_0 := (0,0)$，对于 $j \in \mathbb{N}$，令 $x_j := (1/j,2)$ 且 $r_j := \frac{1}{2}|x_j - x_{j+1}|$。考虑紧集 $K := \{x_0, x_1, \dots\}$ 和 $K_I = [0, 1/2] \times \{0\}$。给定 $0 < r \le 1/4$，存在唯一的 $j \in \mathbb{N}$ 使得 $r_{j+1} < r \le r_j$。由于
$$\sum_{k=1}^{j} \frac{|B(x_k,r_{j+1})|}{(r_j)^{2-t}} \le \frac{|B(x_r)|}{r^{2-t}} \le \frac{|B(K_I,r)|}{(r_j)^{2-t}} + \sum_{k=1}^{j} \frac{|B(x_k,r_j)|}{(r_j)^{2-t}},$$
我们计算得到 $0 < \mathcal{M}^{1/2}(K) < \infty$，且
$$\mathcal{M}^{t,I}(K) = \lim_{r \to 0} \sup \frac{|B(K,r)|}{r^{2-t}} = \begin{cases} 0 & \text{若 } t \le 1/2. \\ \infty & \text{若 } t > 1/2. \end{cases}$$
注意对于 $j = 0,1,\dots$，有 $\mathcal{M}^{t,I}(\{x_j\}) = 0$，且 $\mathcal{H}^t(K) = 0$。

**例 8.1.4.** 设 $I \subset \mathbb{R}^n$ 是一个单位长度的闭线段。由于上 Minkowski 体积在旋转和平移下是不变量，我们可以假设
$$I = \{(0,\dots,0,t) \in \mathbb{R}^n : 0 \le t \le 1\}.$$
设 $I_0$ 和 $I_1$ 是 $I$ 中互不相交的闭子线段，长度均为 $1/3$，使得 $I - (I_0 \cup I_1)$ 是一个开线段，必然位于 $I$ 的中间且长度为 $1/3$。对于 $k \in \mathbb{N}$，递归定义互不相交的闭线段 $I_{i_1\cdots i_k}$，$i_j = 0,1$，每个长度为 $3^{-k}$，使得 $I_{i_1\cdots i_{k+1}} \subset I_{i_1\cdots i_k}$ 且
$$I_{i_1\cdots i_k} - (I_{i_1\cdots i_k 0} \cup I_{i_1\cdots i_k 1})$$

![](img/36b4c32b0578ddea9d7da17b31ad6c87_195_0.png)

是一个开线段，必然位于 $I_{i_1 \dots i_k}$ 的中间且长度为 $3^{-k-1}$。$I$ 中的康托尔三元不连续体 [62, 第 2.44 节] 是交集 $D = \bigcap_{k=1}^{\infty} D_k$，其中
$D_k := \bigcup \{ I_{i_1 \dots i_k} : i_j = 0, 1, j = 1, \dots, k \}$.

此外，记 $I_{i_1 \dots i_k}^*$ 为包含 $I_{i_1 \dots i_k}$ 在中间的长度为 $3 \cdot 3^{-k}$ 的闭线段，并设
$D_k^* := \bigcup \{ I_{i_1 \dots i_k}^* : i_j = 0, 1, j = 1, \dots, k \}.$

对于 $E \subset I$ 和 $r > 0$，设 $C(E, r) := \pi_n([B_0, r]) \times E$。给定 $0 < r < 1/3$，找到 $k \in \mathbb{N}$ 使得 $3^{-k-1} \le r < 3^{-k}$。包含关系
$C(D_{k+1}, 3^{-k-1}) \subset B(D, r) \subset B(D_k, r) \subset C(D_k^*, 3^{-k})$

蕴含
$\frac{|C(D_{k+1}, 3^{-k-1})|}{(3^{-k})^{n-t}} \le \frac{|B(D, r)|}{r^{n-t}} \le \frac{|C(D_k^*, 3^{-k})|}{(3^{-k-1})^{n-t}}.$

通过直接计算，
$|C(D_{k+1}, 3^{-k-1})| = 2^{k+1} \cdot 3^{-k-1} \cdot (3^{-k-1})^{n-1} \alpha(n-1)$，
$|C(D_k^*, 3^{-k})| \le 2^k \cdot (3 \cdot 3^{-k}) \cdot (3^{-k})^{n-1} \alpha(n-1).$

现在令 $t := \log 2 / \log 3$。由于 $3^t = 2$，我们得到
$\frac{2}{3^n} \alpha(n-1) \le \frac{|B(D, r)|}{r^{n-t}} \le \frac{3^{n+1}}{2} \alpha(n-1).$

由于此不等式对所有 $0 < r \le 1/3$ 成立，
$\frac{2}{3^n} \alpha(n-1) \le \mathcal{M}^{n,t}(D) \le \frac{3^{n+1}}{2} \alpha(n-1).$

我们注意到，当 $t = \log 2 / \log 3$ 时，$\mathcal{H}^t(D) = \alpha(t)/2^t$。仅涉及 $\mathcal{H}^t$ 定义的这个等式的证明见 [30, 定理 1.14]。

**命题 8.1.5.** *若 $K \subset \mathbb{R}^n$ 是紧集，则对于 $L^1$ 几乎处处 $r > 0$，$B(K, r)$ 属于 $\mathbf{BV}_c(\mathbb{R}^n)$，且*
$\lim_{r \to 0} \inf \frac{|B(K, r)|}{r^{n-1-t}} \le (n-t) \mathcal{M}^{n,t}(K)$
其中 $0 \le t \le n-1$。

**证明。** 选取 $r > 0$，并注意到函数
$f : x \mapsto \min \{ r, \text{dist}(x, K) \} : \mathbb{R}^n \to [0, r]$


是 Lipschitz 的，且 Lip($f$) $\leq 1$。显然，当 $0<s<r$ 时，$\{s \leq s\} = B(K,s)$，当 $s \geq r$ 时，$\{s \leq s\} = \mathbb{R}^n$。由余面积定理（定理 5.7.3），

$$P(r):= \int_0^r \mathbf{P}[B(K,s)] ds = \int_{B(K,r)} |Df(x)| dx \leq |B(K,r)|.$$

因此，对 $\mathcal{L}^1$ 几乎所有的 $0<s<r$，有 $\mathbf{P}[B(K,s)] < \infty$；由于 $r$ 是任意的且 $|B(K,r)| < \infty$，命题的第一个结论成立。若没有更多需要证明的内容，我们假设 $\mathcal{M}^t(K) < \infty$。这意味着 $\lim_{r \to 0} P(r)r^{t+1-n} = 0$。给定 $\varepsilon > 0$，取 $\delta > 0$ 使得

$$\frac{|B(K,s)|}{s^{n-1}} \leq \mathcal{M}^t(K) + \varepsilon \quad \text{for all } 0<s<\delta.$$

分部积分，我们得到

$$
\begin{aligned}
\int_0^r \frac{\mathbf{P}[B(K,s)]}{s^{n-1-t}} ds &= P(r)r^{t+1-n} - (t+1-n)\int_0^r P(s)s^{t-n} ds \\
&\leq r\frac{|B(K,r)|}{r^{n-t}} + (n-1-t)\int_0^r \frac{|B(K,s)|}{s^{n-t}} ds \\
&\leq r(n-t)[\mathcal{M}^t(K) + \varepsilon] \quad \text{for each } 0<r<\delta.
\end{aligned}
$$

因此

$$
\begin{aligned}
\liminf_{r \to 0} \frac{\mathbf{P}[B(K,r)]}{r^{n-1-t}} &\leq \liminf_{r \to 0} \frac{1}{r} \int_0^r \frac{\mathbf{P}[B(K,s)]}{s^{n-1-t}} ds \\
&\leq (n-t)[\mathcal{M}^t(K) + \varepsilon]
\end{aligned}
$$

并且由 $\varepsilon$ 的任意性，命题成立。

设 $A \in \mathbf{BV}(\mathbb{R}^n)$。对于紧集 $K \subseteq \mathbb{R}^n$ 和 $t \geq 0$，相对于 $\partial A$ 的 $K$ 的 $t$ 维上 Minkowski 内容是扩展实数

$$\mathcal{M}^t(K, \partial A):= \limsup_{r \to 0} \frac{\mathcal{H}^{n-1}[B(K,r) \cap \partial A]}{r^{n-1-t}}.$$

由于 $\mathcal{H}^{n-1}(\partial A) < \infty$，显然当 $t \geq n-1$ 时，

$$\mathcal{M}^t(K, \partial A) = \mathcal{H}^t(K \cap \partial A).$$

下面的例 8.1.7 表明，一般情况下 $\mathcal{M}^t(K, \partial A)$ 与 $\mathcal{H}^t(K \cap \partial A)$ 和 $\mathcal{M}^t(K \cap \partial A)$ 都不同，即使 $K \subset \partial A$ 也是如此。通过引入注 8.1.1 中提到的归一化常数，也不能消除这种差异。

### **命题 8.1.6.** 若 $A \in \mathbf{BV}(\mathbb{R}^n)$，则以下结论成立

1. 对 $\mathcal{H}^{n-1}$ 几乎所有的 $x \in \mathbb{R}^n - \partial A$，有 $\mathcal{M}^0(\{x\}, \partial A) = 0$，
2. 对每个 $x \in \partial A$，有 $\mathcal{M}^0(\{x\}, \partial A) > 0$，
3. 对每个 $x \in \partial^* A$，有 $\mathcal{M}^0(\{x\}, \partial A) = a(n-1)$。

**证明。** 由于 $\partial_x A = \partial_x(\mathbb{R}^n - A)$ 且
$$\mathcal{M}^{\varepsilon,0}\big(\{x\}, \partial_x A\big) = \limsup_{r \to 0} \frac{\mathcal{H}^{n-1}\big[B(x,r) \cap \partial_x A\big]}{r^{n-1}},$$
可见 $\mathcal{M}^{\varepsilon,0}\big(\{x\}, \partial_x A\big) = 0$ 当且仅当 $x \in \text{int}_* A \cup \text{int}_*(\mathbb{R}^n - A)$。由命题 7.3.1，集合 $\text{int}_* A$、$\text{int}_*(\mathbb{R}^n - A)$ 和 $\mathbb{R}^n - \overline{\partial}_x A$ 相差一个 $\mathcal{H}^{n-1}$ 可忽略集。这就证明了结论 (1)。由定理 6.5.2，结论 (2) 和 (3) 分别来自引理 5.9.14 和推论 6.4.4，(3)。$\square$

**例 8.1.7.** 假设 $n = 2$。对 $k = 1, 2, \dots$，令
$$A_k := \{x \in \mathbb{R}^2 : \ (k + \varepsilon_k)^{-2} \le |x| \le k^{-2}\}$$
其中 $0 < \varepsilon_k < 1$ 且 $\lim \varepsilon_k = \varepsilon$。则 $A = \bigcup_{k=1}^\infty A_k$ 是 $\mathbb{R}^2$ 中的 BV 集，经过一些计算可得 $\Theta(A, 0) = \varepsilon$。因此
$$\mathcal{M}^{\varepsilon, t}\big(\{0\} \cap \partial_x A\big) = \mathcal{H}^{\varepsilon, t}\big(\{0\} \cap \partial_x A\big) = \begin{cases} 1 & \text{if } 0 < \varepsilon < 1 \text{ and } t = 0, \\ 0 & \text{otherwise.} \end{cases}$$
另一方面，对任意 $\varepsilon$ 值，我们计算得
$$\mathcal{M}^{\varepsilon, t}\big(\{0\}, \partial_x A\big) = \begin{cases} \infty & \text{if } 0 \le t < 1/2, \\ 4\pi & \text{if } t = 1/2, \\ 0 & \text{if } t > 1/2. \end{cases}$$

## 8.2. 受控向量场

我们考虑无界向量场 $v$，其在无穷远处的增长由到紧集 $K \subset \mathbb{R}^n$ 的距离的适当幂控制。控制幂由 $\mathcal{M}^{\varepsilon, t}(K)$ 确定。本质上，我们从以下事实中提取：当 $t > -n$ 时，函数 $x \mapsto |x|^t$ 在 $\mathbb{R}^n$ 中局部可积；参见例 8.2.9。

设 $A \subset E \subset \mathbb{R}^n$。给定 $f,g : E \to \mathbb{R}_+$，我们将
$$\lim_{x \to A} \frac{f(x)}{g(x)} < \infty \quad \text{and} \quad \lim_{x \to A} \frac{f(x)}{g(x)} = 0 \quad \text{as} \quad \text{dist}(x, A) \to 0,$$
分别简写为
$$f(x) = O(1)g(x) \quad \text{and} \quad f(x) = o(1)g(x) \quad \text{as} \quad x \to A.$$
这是一种常见记号，将简化我们的表述。

设 $E \subset \mathbb{R}^n$。若存在 $x$ 的邻域 $U$，使得
$$\sup \big\{|\phi(y)| : y \in E \cap U \big\} < \infty,$$
则称映射 $\phi : E \to \mathbb{R}^m$ 在 $x \in \text{cl } E$ 处有界。

所有使 $\phi$ 无界的 $x \in \text{cl } E$ 的集合记为 $E_{\infty}$。

显然 $E_{\infty}$ 是闭集。有界或局部有界的映射 $\phi : E \to \mathbb{R}^m$ 在每个 $x \in E$ 处有界，但不一定在 $x \in \text{cl } E$ 处有界。

**定义 8.2.1.** 设 $E \subset \mathbb{R}^n$。若映射 $\phi : E \to \mathbb{R}^m$ 在 $E - E_{\infty}$ 上的限制是可容许的，并且存在数 $0 \leq t_j < n - 1$ 以及不相交的非空紧集 $K_j$，使得 $E_{\infty} = \bigcup_j K_j$，且对每个 $j \in \mathbb{N}$ 满足以下条件，则称 $\phi$ 是受控的：

1. $\mathcal{M}^{t_j}(K_j) < \infty$；
2. 若 $\mathcal{M}^{t_j}(K_j) = 0$，则
   $$|\phi(x)| = O(1) \text{dist}(x, K_j)^{t_j+1-n} \quad \text{as } x \to K_j;$$
3. 若 $\mathcal{M}^{t_j}(K_j) > 0$，则
   $$|\phi(x)| = o(1) \text{dist}(x, K_j)^{t_j+1-n} \quad \text{as } x \to K_j.$$

**注 8.2.2.** 在定义 8.2.1 中，每个 $K_j$ 称为 $\phi$ 的奇异集，$t_j$ 称为 $K_j$ 的大小。注意，奇异集 $K$ 的大小并不由 $K$ 单独确定。$K$ 的上 Minkowski 维数
$$\dim_M K := \inf\{s \geq 0 : \mathcal{M}^s(K) < \infty\},$$
是 $K$ 的大小的最优候选，但只有在 $\mathcal{M}^{\dim_M K}(K) < \infty$ 时才能使用；参见 [46, 第 4.8、5.3 和 5.5 节]。

设 $\phi : E \to \mathbb{R}^m$ 是受控映射。由命题 8.1.2，$\mathcal{H}^{n-1}(E_{\infty}) = 0$，因此由注 2.3.3，只要 $E$ 是 $\mathcal{H}^{n-1}$ 可测的，$\phi$ 就是 $\mathcal{H}^{n-1}$ 可测的。此外，限制 $\phi | (E - E_{\infty})$ 在几乎所有 $x \in E - E_{\infty}$ 处是 Lipschitz 的。由于 $E_{\infty}$ 是闭的可忽略集，映射 $\phi$ 在几乎所有 $x \in E$ 处是 Lipschitz 的，因此由定理 7.2.3 和推论 4.4.4，在几乎所有 $x \in E$ 处相对可微。显然，$\phi$ 是可容许的当且仅当 $E \cap E_{\infty} = \emptyset$，等价地，当且仅当 $\phi$ 是局部有界的。

**命题 8.2.3.** 设 $E \subset \mathbb{R}^n$，并设 $\phi : E \to \mathbb{R}^m$ 是受控映射。$\phi$ 的所有奇异集族 $\{K_j\}$ 是局部有限的。特别地，只要 $E$ 有界，$\{K_j\}$ 就是有限的。

证明。由定义 8.2.1 的 (2) 和 (3)，每个奇异集 $K_j$ 都有一个邻域 $U$，使得 $\phi$ 在每个 $x \in \text{cl } E \cap (U - K_j)$ 处有界。因此只要 $i \neq j$，就有 $U \cap K_i = \emptyset$。取 $x \in \text{cl } E$ 和 $B = B(x,r)$。对每个与 $B$ 相交的 $K_j$，选取 $x_j \in K_j \cap B$。由于 $\{x_j : K_j \cap B \neq \emptyset\}$ 是紧集 $B$ 的离散子集，所以它是有限的。$\square$

**引理 8.2.4.** 设 $A \subset \mathbb{R}^n$ 是 $\mathcal{H}^{n-1}$ 可测集，并设 $K$ 是受控映射 $\phi : A \to \mathbb{R}^m$ 的奇异集。存在 $\mathbb{R}_+$ 中的序列 $\{r_i\}$，使得 $\lim r_i = 0$ 且
$$\lim_{i\to\infty} \int_{\partial B(K,r_i) \cap A} |\phi| \, d\mathcal{H}^{n-1} = 0.$$

证明。设 $0 \leq t \leq n-1$ 为 $K$ 的大小。由命题 8.1.5，存在递减序列 $\{r_i\}$，使得
$$
\begin{gathered} 
\lim r_i = 0 \quad \text{and} \quad \lim \frac{\mathbf{P}[B(K,r_i)]}{r_i^{n-1-t}} \leq n\mathbf{M}^{t}(K). 
\end{gathered} 
$$
取 $\varepsilon > 0$，并令 $\delta(x) = \text{dist}(x, K)$，其中 $x \in \mathbb{R}^n$。若 $\mathbf{M}^{t}(K) = 0$，则存在 $a > 0$ 和 $j_a \in \mathbb{N}$，使得
$$
\begin{gathered} 
|\phi(x)| \leq a \delta(x)^{t+1-n} \quad \text{and} \quad \mathbf{P}[B(K,r_i)] \lesssim \frac{\varepsilon}{a} r_i^{n-1-t} 
\end{gathered} 
$$
只要 $x \in A$、$0 < \delta(x) \leq r_{j_a}$ 且 $i \geq j_a$。因此对每个 $i \geq j_a$，
$$
\begin{gathered} 
\int_{\partial_{A,B(K,r_i)} \cap A} |\phi| \, d\mathcal{H}^{n-1} \leq a \int_{\partial_{A,B(K,r_i)}} \delta(x)^{t+1-n} d\mathcal{H}^{n-1}(x) 
\\
= a r_i^{t+1-n} \mathbf{P}[B(K,r_i)] \leq \varepsilon.
\end{gathered} 
$$
若 $\mathbf{M}^{t}(K) > 0$，选取 $b \geq n\mathbf{M}^{t}(K)$，并找整数 $j_b \in \mathbb{N}$，使得
$$
\begin{gathered} 
|\phi(x)| \leq \frac{\varepsilon}{b} \delta(x)^{t+1-n} \quad \text{and} \quad \mathbf{P}[B(K,r_i)] \leq b r_i^{n-1-t}
\end{gathered} 
$$
只要 $x \in A$、$0 < \delta(x) \leq r_{j_b}$ 且 $i \geq j_b$。像之前一样计算，
$$
\int_{\partial_{A,B(K,r_i)} \cap \partial_A} |\phi| \, d\mathcal{H}^{n-1} \leq \varepsilon
$$
对每个 $i \geq j_b$ 成立。由 $\varepsilon$ 的任意性，引理成立。$\quad \square$

一个*控制函数*是递减函数 $\beta: \mathbb{R}_+ \to \mathbb{R}_+$，使得
$$
\int_0^1 \beta(s) \, ds < \infty.
$$
控制函数不必有界，但当 $r \to 0$ 时 $\beta(r) = o(|r|^{-1})$。事实上，由于 $\beta$ 递减，$r \beta(r) \leq \int_0^r \beta(s) \, ds \to 0$，当 $r \to 0$ 时。

### 定义 8.2.5. 设 $A \in \mathbf{BV}[\mathbb{R}^n]$。若受控映射 $\phi: \text{cL}_A \to \mathbb{R}^m$ 的奇异集 $K_j$ 的大小为 $t_j$，且对 $j = 1, 2, \dots$ 满足以下附加条件，则称其为**完全受控**：

i) $\mathbf{M}^{t_j}(K_j, \partial A) < \infty$；

ii) 存在控制函数 $\beta_j$，使得对 $\psi := \phi \upharpoonright \partial A$，
$$
|\psi(x)| = O(1) \beta_j [\text{dist}(x,K_j)] \text{dist}(x,K_j)^{t_j+2-n} \quad \text{as } x \to K_j.
$$

### 引理 8.2.6. 设 $A \in \mathbf{BV}[\mathbb{R}^n]$，并设 $K$ 是完全受控映射 $\phi: \text{cL}_A \to \mathbb{R}^m$ 的奇异集。存在 $\mathbb{R}_+$ 中的序列 $\{r_i\}$，使得
$$
\begin{gathered} 
\lim r_i = 0 \quad \text{and} 
\\
\lim \int_{\partial_{A, A \setminus B(K,r_i)}} |\phi| \, d\mathcal{H}^{n-1} = 0.
\end{gathered} 
$$




证明。设 $0 \leq t < n-1$ 为 $K$ 的大小，并设 $\delta(x)=\operatorname{dist}(x,K)$ 对 $x \in \mathbb{R}^{n}$。选取 $c>M^{t}(K,\partial_{*} A)$ 和 $0<r \leq 1$ 使得

$$\mathscr{H}^{n-1}\left[B(K,s) \cap \partial_{*} A\right] \leq c s^{n-1-t} \quad \text { and } \quad |\phi(x)| \leq c \beta[\delta(x)]\left[\delta(x)\right]^{t}+2^{-n}$$

对每个 $0 < s \leq r$ 和每个 $x \in B(K,r) \cup(\partial_{*} A-K)$。集合

$$D_{i}=B(K,r 2^{-i})-B(K,r 2^{-i-1})$$

互不相交，且 $B(K,r)=K \cup \bigcup_{i=0}^{\infty} D_{i}$。由于 $\mathscr{H}^{n-1}(K)=0$，

$$\begin{aligned} \int_{B(K,r) \cap \partial_{*} A}|\phi| \mathrm{d} \mathscr{H}^{n-1} & \leq c \sum_{i=0}^{\infty} \int_{D_{i} \cap \partial_{*} A} \beta[\delta(x)]\left[\delta(x)\right]^{t}+2^{-n} \mathrm{~d} \mathscr{H}^{n-1}(x) \\ & \leq c^{2} \sum_{i=0}^{\infty} \beta\left(r 2^{-i}\right)\left(r 2^{-i-1}\right)^{t}+2^{-n}\left(r 2^{-i}\right)^{n-1-t} \\ & =c^{2} 2^{n-1-t} \sum_{i=0}^{\infty} \beta\left(r 2^{-i}\right) r^{n-1-t} \\ & \leq c^{2} 2^{n} \sum_{i=0}^{\infty} \int_{r 2^{-i-1}}^{r 2^{-i}} \beta(s) \mathrm{d} s=c^{2} 2^{n} \int_{0}^{r} \beta(s) \mathrm{d} s . \end{aligned}$$

由控制函数的定义，我们得到

$$\lim_{r \rightarrow 0} \int_{B(K,r) \cap \partial_{*} A}|\phi| \mathrm{d} \mathscr{H}^{n-1}=0 . \tag{$*$}$$

根据推论 4.2.5，

$$\partial_{*}\left[A \cap B(K,r)\right] \subset\left[B(K,r) \cap \partial_{*} A\right] \cup\left[\partial B(K,r) \cap \operatorname{cl}_{A} A\right],$$

且引理由 $(*)$ 和引理 8.2.4 得出。$\square$

**引理 8.2.7。** *若 $\sum_{j=1}^{\infty} \mathbf{P}\left(B_{j}\right)<\infty$ 且 $B=\bigcup_{j=1}^{\infty} B_{j}$，则*

$$\mathbf{P}\left(B\right) \leq \sum_{j=1}^{\infty} \mathbf{P}\left(B_{j}\right) \quad \text { and } \quad \mathscr{H}^{n-1}\left(\partial_{*} B-\bigcup_{j=1}^{\infty} \partial_{*} B_{j}\right)=0 .$$

证明。对 $k=0,1,\ldots$，观察 4.2.1 给出

$$\partial_{*} B-\bigcup_{j=1}^{k} \partial_{*} B_{j} \subset \partial_{*} \left(\bigcup_{j=k+1}^{\infty} B_{j}\right) .$$

由定理 6.5.2 和命题 4.5.2 与 5.1.7，我们得到

$$\mathscr{H}^{n-1}\left[\partial_{*}\left(\bigcup_{j=k+1}^{\infty} B_{j}\right)\right]=\mathbf{P}\left(\bigcup_{j=k+1}^{\infty} B_{j}\right) \leq \sum_{j=k+1}^{\infty} \mathbf{P}\left(B_{j}\right) .$$

令 $k=0$ 并令 $k \rightarrow \infty$，引理得证。$\square$

**定理 8.2.8。** 设 $A \in \operatorname{BV}(\mathbb{R}^n)$，并设 $v : \operatorname{cl}_* A \to \mathbb{R}^n$ 为完全受控向量场。若 $\operatorname{div}_{\operatorname{cl}_* A} v$ 属于 $L^1(A)$，则

$$\int_A \operatorname{div}_{\operatorname{cl}_* A} v(x)\,dx = \int_{\partial_* A} v \cdot \nu_A \, d\mathcal{H}^{n-1}.$$

证明。设 $K_j$ 为 $v$ 的奇异集。选取 $\varepsilon > 0$ 和 $\eta > 0$。由于 $\mathcal{M}^{n-1}(K_j)=0$，命题 8.1.5 和 6.6.6 表明存在 BV 集 $B_j := A \cap B(K_j,r_j)$ 使得

$$|B_j| \le \eta 2^{-j} \quad \text{and} \quad \mathbf{P}(B_j) \le \eta 2^{-j}. \tag{$*$}$$

如有必要，将 $r_j$ 取得更小，引理 8.2.6 蕴含

$$\int_{\partial_* B_j} |v|\,d\mathcal{H}^{n-1} \le \varepsilon 2^{-j}.$$

由引理 8.2.7 和 (*)，并集 $B := \bigcup_j B_j$ 是 BV 集，且

$$\int_{\partial_* B} |v|\,d\mathcal{H}^{n-1} \le \int_{\bigcup_j \partial_* B_j} |v|\,d\mathcal{H}^{n-1} \le \sum_j \int_{\partial_* B_j} |v|\,d\mathcal{H}^{n-1} \le \varepsilon.$$

由于 $\operatorname{div}_{\operatorname{cl}_* A} v \in L^1(A)$，且由 (*) 有 $|B| \le \eta$，通过取 $\eta$ 足够小，我们得到

$$\int_B |\operatorname{div}_{\operatorname{cl}_* A} v(x)|\,dx \le \varepsilon$$

限制 $v \mid [\operatorname{cl}_*(A-B)]$ 是可容许且有界的，且根据 (7.2.1)，对几乎所有 $x \in A-B$ 有 $\operatorname{div}_{\operatorname{cl}_* A} v(x) = \operatorname{div}_{\operatorname{cl}_*(A-B)} v(x)$。因此

$$\int_{A-B} \operatorname{div}_{\operatorname{cl}_* A} v(x)\,dx = \int_{\partial_*(A-B)} v \cdot \nu_{A-B}\,d\mathcal{H}^{n-1}$$

由命题 7.4.3。鉴于该等式和定理 6.6.1，

$$\begin{aligned} \left|\int_{\partial_* A} v \cdot \nu_A\,d\mathcal{H}^{n-1} - \int_A \operatorname{div}_{\operatorname{cl}_* A} v(x)\,dx\right| &= \left|\int_{\partial_* B} v \cdot \nu_B\,d\mathcal{H}^{n-1} - \int_B \operatorname{div}_{\operatorname{cl}_* A} v(x)\,dx\right| \\ &\le \int_{\partial_* B} |v|\,d\mathcal{H}^{n-1} + \int_B |\operatorname{div}_{\operatorname{cl}_* A} v(x)|\,dx < 2\varepsilon. \end{aligned}$$

由 $\varepsilon$ 的任意性，定理得证。$\square$

**例 8.2.9。** 设 $n=2$ 且 $0 \le s \le 1$。若

$$v(x) := \begin{cases} x|x|^{-1-s} & \text{if } x \in \mathbb{R}^2 - \{0\}, \\ 0 & \text{if } x=0, \end{cases}$$

则对每个 $x \in \mathbb{R}^2 - \{0\}$ 有 $\operatorname{div} v(x) = (1-s)|x|^{-1-s}$。显然，$\{0\}$ 是 $v$ 的唯一奇异集，且 $M^{t,0}(\{0\}) = 1$。对 $s < 1$，向量场 $v$ 在 $B(0,1)$ 中完全受控，因为

$$|v(x)| = |x|^{-s} = o(1)|x|^{-1} \quad \text{as } x \to 0.$$

因此定理 8.2.8 适用于 $s < 1$。当 $s = 1$ 时，在 $\mathbb{R}^2 - \{0\}$ 中 $\operatorname{div} v \equiv 0$，且 $\int_{\partial B} v \cdot \nu_B \, d\mathcal{H}^1 = 2\pi$。

现在设 $A \subset B(0,1)$ 为例 8.1.7 中定义的 BV 集，并回顾 $M^{t,t}(\{0\}, \partial_s A) < \infty$ 当且仅当 $t \ge 1/2$。若 $s < 1/2$，则 $w := v \lfloor A$ 完全受控，且定理 8.2.8 适用。事实上，对 $t = 1/2$ 和控制函数 $\beta : r \mapsto r^{-1/2-s}$，对每个 $x \in B(0,1)$ 有

$$|v(x)| = \beta(|x|)|x|^t$$

另一方面，若 $1/2 \le s \le 1$，则

$$\int_A \operatorname{div} w(x)\,dx < \infty \quad \text{and} \quad \int_{\partial_s A} w \cdot \nu_A\,d\mathcal{H}^1 = \infty.$$

## 8.3. 分部积分

**引理 8.3.1。** 设 $A \subset \mathbb{R}^n$ 为可测集，并设 $K$ 为受控映射 $\phi : A \to \mathbb{R}^n$ 的奇异集。则

$$\lim_{r\to 0} \int_{A\cap B(K,r)} |\phi(x)|\,dx = 0.$$

证明。证明与引理 8.2.6 的证明类似。设 $0 \le t < n-1$ 为 $K$ 的大小，并对每个 $x \in \mathbb{R}^n$ 设 $\delta(x) = \operatorname{dist}(x, K)$。存在 $c > M^t(K)$ 和 $r > 0$ 使得

$$|B(K,s)| \le c s^{n-t} \quad \text{and} \quad |\phi(x)| \le c\,\delta(x)^{t+1-n}$$

对每个 $0 < s \le r$ 和每个 $x \in B(K,r) - K$。集合

$$D_i := B(K, 2r2^{-i}) - B(K, r2^{-i-1})$$

互不相交，且 $B(K,r) = K \cup \bigcup_{i=1}^\infty D_i$。由于 $|K| = 0$，我们得到

$$\begin{aligned}\int_{A\cap B(K,r)} |\phi(x)|\,dx &\le c \sum_{i=1}^{\infty} \int_{D_i} \delta(x)^{t+1-n}\,dx \\ &\le c \sum_{i=1}^{\infty} (r2^{-i-1})^{t+1-n}|B(K,r2^{-i})| \\ &\le c^2 \sum_{i=1}^{\infty} (r2^{-i-1})^{t+1-n}(r2^{-i})^{n-t} = c^2 2^{n-t} r. \quad \square\end{aligned}$$

**推论 8.3.2。** *设* $\Omega \subset \mathbb{R}^{n}$ *为开集。若* $\phi: \Omega \rightarrow \mathbb{R}^{m}$ *为受控映射，则* $\phi \in L^{1}_{1}\left(\Omega; \mathbb{R}^{m}\right)$。

**证明。** 由引理 8.3.1，每个 $x \in \Omega \cap \Omega_{\infty}$ 都有一个邻域 $U \subset \Omega$ 使得 $\phi \in L^{1}\left(U; \mathbb{R}^{m}\right)$。由于 $\phi \mid \left(\Omega-\Omega_{\infty}\right)$ 是局部有界的，对每个 $x \in \Omega-\Omega_{\infty}$ 也有同样结论。

**定理 8.3.3（分部积分）。** *设* $\Omega \subset \mathbb{R}^{n}$ *为开集，设* $g: \Omega \rightarrow \mathbb{R}$ *为可容许函数，并设* $v: \Omega \rightarrow \mathbb{R}^{n}$ *为受控向量场。若* $\nu \in L^{1}_{1 \text{ loc }}\left(\Omega\right)$ *且* $D g \in L^{\infty}\left(\Omega ; \mathbb{R}^{n}\right)$，*则*

![](img/36b4c32b0578ddea9d7da17b31ad6c87_203_0.png)

**证明。** 尽管假设不同，证明与定理 2.3.9 的证明类似。取一个图形 $A \subset \Omega$，其内部包含紧集 $C:= \operatorname{spt}(g v)$，并令 $w:=g v \mid A$。由于根据注记 2.3.3，$g \mid A$ 有界，向量场 $w$ 是受控的；若 $K_{j}$ 是 $v$ 的奇异集，则 $C \cap K_{j}$ 是 $w$ 的奇异集。此外，由于 $C \subset A$，$w$ 是完全受控的。由我们的假设和推论 8.3.2，

$$\operatorname{div} w = g \operatorname{div} v + D g \cdot v$$

*属于* $L^{1}\left(A\right)$。由于 $w \equiv 0$ *在* $\partial A$ *上*，*定理 8.2.8 蕴含*

$$0 = \int_{A} \operatorname{div} w(x) \, dx = \int_{A} g(x) \operatorname{div} v(x) \, dx + \int_{A} D g(x) \cdot v(x) \, dx . \quad \text{(*)}$$

*选取* $x \in \Omega-A$ *使得* $g$ *和* $v$ *在* $x$ *处可微；这对几乎所有* $x \in \Omega-A$ *成立。由于* $g v \equiv 0$ *在开集* $\Omega-A$ *中，*

![](img/36b4c32b0578ddea9d7da17b31ad6c87_203_1.png)

**注记 8.3.4。** 鉴于定理 8.3.3，第 3.3-3.4 节引入的技术可应用于受控向量场。作为说明，考虑一个开集 $\Omega \subset \mathbb{C}$，它包含例 8.1.4 的康托尔集 $D$，以及一个全纯函数 $f: \Omega-D \rightarrow \mathbb{C}$，使得

![](img/36b4c32b0578ddea9d7da17b31ad6c87_203_2.png)




# 第 9 章 均值散度

向量场的均值散度是其通量的密度。对于受控向量场，均值散度与通常意义下的散度在几乎处处重合。一般而言，即使通常意义下的散度不存在，均值散度可能存在。将向量场的通量视为二元图形的加性函数，我们给出了一个充分条件，在此条件下均值散度存在并决定了通量。这是通过将加性函数的经典变差替换为合适的 Borel 测度来实现的——该想法最初由 B.S. Thomson [73] 在实数线上引入。在本章中，$\Omega$ 是 $\mathbb{R}^n$ 的固定开子集。

## 9.1. 导数

我们用 $\mathcal{DC}(\Omega)$ 和 $\mathcal{D}\mathfrak{F}(\Omega)$ 分别表示包含在 $\Omega$ 内的所有二元立方体和二元图形的族。对于 $F : \mathcal{D}\mathfrak{F}(\Omega) \to \mathbb{R}$ 和 $x \in \Omega$，令

$$
\overline{DF}(x) = \sup_{\eta>0} \inf_{C} \frac{F(C)}{|C|} \quad \text{和} \quad \underline{DF}(x) = \inf_{\eta>0} \sup_{C} \frac{F(C)}{|C|}
$$

其中 $C \subset \Omega$ 是二元立方体，满足 $x \in C$ 且 $d(C) < \eta$。当

$$
\overline{DF}(x) = \underline{DF}(x) \neq \pm \infty,
$$

时，我们称这个公共值为 $F$ 在 $x$ 处的*导数*，记为 $F'(x)$。

**例 9.1.1.** 设 $v \in L_{loc}^{\infty}(\Omega, \mathcal{R}^{n-1}; \mathbb{R}^n)$，且设

$$
F : C \mapsto \int_{\partial C} v \cdot \nu_C \, d\mathcal{H}^{n-1} : \mathcal{D}\mathfrak{F}(\Omega) \to \mathbb{R}.
$$

如果 $v$ 在 $x \in \Omega$ 处可微，则推论 2.1.3 蕴含

$$
F'(x) = \text{div } v(x).
$$

**观察 9.1.2.** 设 $f \in L_{loc}^1(\Omega)$。若

$$
F : C \mapsto \int_C f(x) \, dx : \mathcal{D}\mathfrak{F}(\Omega) \to \mathbb{R},
$$

*则* $F'(x) = f(x)$ 对*几乎所有的* $x \in \Omega$ 成立。

上述观察的证明与定理 4.3.4 的证明几乎相同。此处使用二元立方体的性质代替了 Vitali 定理。为了说明起见，我们以小字号呈现证明。

**观察 9.1.2 的证明.** 记 $N$ 为所有 $x \in \Omega$ 的集合，在这些点上 $F'(x)$ 要么不存在，要么 $F'(x)$ 与 $f(x)$ 不同。给定 $x \in N$，存在 $\gamma_x > 0$，使得对每个 $\eta > 0$，存在 $C \in \mathcal{D}(\Omega)$ 满足 $x \in C$，$d(C) < \eta$，且

$$
\bigl|F(C) - f(x)|C|\bigr| \ge \gamma_x |C|.
$$

选取开集 $\Omega_k \subset \Omega$ 使得 $\Omega = \bigcup_{k=1}^{\infty} \Omega_k$，并令 $N_k := \{x \in N \cap \Omega_k : \gamma_x \ge 1/k\}$。选取 $\varepsilon > 0$，并使用 Henstock 引理找到 $\delta : \Omega_k \to \mathbb{R}_+$，使得对于 $\Omega_k$ 中的每个 $\delta$-细二元划分 $\{(Q_1,x_1),\ldots,(Q_m,x_m)\}$，有

$$
\sum_{i=1}^{m} \bigl|f(x_i)|Q_i| - F(Q_i)\bigr| < \frac{\varepsilon}{k}
$$

集合 $N_k$ 被一族 $\mathcal{E}$ 覆盖，$\mathcal{E}$ 由所有满足 $d(C) < \delta(x_C)$ 的 $C \in \mathcal{D}(\Omega_k)$ 组成，其中 $x_C \in C \cap N$。存在不相交的立方体 $C_i \in \mathcal{E}$，使得 $\bigcup_i C_i = \bigcup \mathcal{E}$。由于 $p = 1,2,\ldots$，集合 $\{(C_1,x_{C_1}),\ldots,(C_p,x_{C_p})\}$ 是 $\Omega_k$ 中的 $\delta$-细二元划分，

$$
|N_k| \le \sum_{i=1}^{\infty} |C_i| \le k \sum_{i=1}^{\infty} \bigl|f(x_{C_i})|C_i| - F(C_i)\bigr| \le \varepsilon.
$$

由于 $\varepsilon$ 是任意的，$N_k$ 是一个可忽略集，因此 $N = \bigcup_{k=1}^{\infty} N_k$ 也是可忽略集。$\square$

**命题 9.1.3.**

对于每个 $F : \mathcal{D}\mathfrak{F}(\Omega) \to \mathbb{R}$，函数

$$
DF : x \mapsto DF(x) : \Omega \to \mathbb{R} \quad \text{和} \quad \overline{DF} : x \mapsto \overline{DF}(x) : \Omega \to \mathbb{R}
$$

是 Borel 可测的。

**证明.** 选取 $c \in \mathbb{R}$，并注意到 $E := \{x \in \Omega : DF(x) < c\}$ 由所有满足以下条件的 $x \in \Omega$ 组成：存在 $j \in \mathbb{N}$，使得对每个 $k \in \mathbb{N}$，我们可以找到 $C \in \mathcal{D}(\Omega)$ 使得

$$
x \in C, \quad d(C) < 1/k, \quad \text{以及} \quad \frac{F(C)}{|C|} < c - \frac{1}{j}. \qquad (*)
$$

所有满足 (*) 的二元立方体 $C \subset \Omega$ 的族 $\mathcal{E}_{j,k}$ 包含一个可的子族，其并集与 $\mathcal{E}_{j,k}$ 相同。因此 $E_{j,k} = \bigcup \mathcal{E}_{j,k}$ 是 Borel 集，且 $E = \bigcup_{j=1}^{\infty} \bigcup_{k=1}^{\infty} E_{j,k}$ 也是 Borel 集。由于 $\overline{DF} = -\underline{DF}(-F)$，命题得证。$\square$

每个 $k$-立方体 $C$ 都包含在唯一的 $(k-1)$-立方体 $C^*$ 中，称为 $C$ 的母亲。显然，$C^*$ 同时也是 $2^n$ 个不相交的 $k$-立方体的母亲。

**引理 9.1.4.**

设 $G : \mathcal{D}\mathfrak{F}(\Omega) \to \mathbb{R}$，设 $X \subset \Omega$ 具有正测度，且对每个 $x \in X$，$DG(x) > 0$。则存在 $\delta > 0$ 和一个正测度的集合 $E \subset X$，使得对于每个满足

$$
d(Q) < \delta \quad \text{且} \quad Q^* \cap E \neq \emptyset.
$$

的 $Q \in \mathcal{D}(\Omega)$，都有 $G(Q) > 0$。

**证明.** 对每个 $x \in X$，存在 $\delta_x > 0$，使得对于每个满足 $x \in Q$ 且 $d(Q) < \delta_x$ 的 $Q \in \mathcal{D}(\Omega)$，都有 $G(Q) > 0$。由于

$$
X = \bigcup_{i=1}^{\infty} \left\{x \in X : \delta_x > \frac{1}{i}\right\},
$$

存在整数 $j \ge 1$，使得 $Y := \{x \in X : \delta_x > 1/j\}$ 具有正测度，且以下成立：

$G(Q) > 0$ 对于每个满足 $Y \cap Q \neq \emptyset$ 且 $d(Q) < 1/j$ 的 $Q \in \mathcal{D}\mathfrak{F}(\Omega)$。 \qquad (*)

设 $x \in \operatorname{int}_* Y$。由引理 4.2.3，存在 $\eta_x > 0$，使得对于每个满足 $x \in Q$ 且 $d(Q) < \eta_x$ 的 $Q \in \mathcal{D}\mathfrak{F}(\Omega)$，都有 $|Y \cap Q|/|Q| > 1/2$。由于

$$
\operatorname{int}_* Y = \bigcup_{j=1}^{\infty} \{x \in \operatorname{int}_* Y : \eta_x > 1/j\},
$$

存在整数 $k \ge 1$，使得集合 $E = \{x \in \operatorname{int}_* Y : \eta_x > 1/k\}$ 具有正测度，且以下成立：

$|Y \cap Q|/|Q| > 1/2$ 对于每个满足 $E \cap Q \neq \emptyset$ 且 $d(Q) < 1/k$ 的 $Q \in \mathcal{D}\mathfrak{F}(\Omega)$。 \qquad (**)

现在令 $\delta := \frac{1}{3}\min\{1/j, 1/k\}$，并选取满足 $d(Q) < \delta$ 且 $Q^* \cap E \neq \emptyset$ 的 $Q \in \mathcal{D}\mathfrak{F}(\Omega)$。由于 $d(Q^*) = 2d(Q) < 2\delta \le 1/k$，根据 (**) 可得出不等式

$$
|Y \cap Q^*| > \frac{1}{2}|Q^*| = 2^{n-1}|Q| \qquad (\dagger)
$$

另一方面，$|Q^*| = 2^n|Q|$。因此，如果 $Y \cap Q = \emptyset$，则 $|Y \cap Q^*| \le 2^{n-1}|Q|$，这与 $(\dagger)$ 矛盾。这表明 $Y \cap Q \neq \emptyset$，且由于 $d(Q) < \delta < 1/j$，根据 (*)，引理得证。$\square$

如果对于每对满足 $|A \cap B| = 0$ 的 $A, B \in \mathcal{D}\mathfrak{F}(\Omega)$，都有

$$
F(A \cup B) = F(A) + F(B)
$$

则称函数 $F : \mathcal{D}\mathfrak{F}(\Omega) \to \mathbb{R}$ 为加性的。对于二元图形的加性函数，经典 Ward 定理 [65, Chapter 4, Theorem 11.15] 的一个版本不难证明。

**定理 9.1.5 (Ward).** 如果 $F : \mathcal{D}\mathfrak{F}(\Omega) \to \mathbb{R}$ 是加性函数，则对于几乎所有满足 $\overline{D}|F|(x) < \infty$ 的 $x \in \Omega$，$F'(x)$ 存在。

**证明.** 设 $N = \{x \in \Omega : \overline{D}|F|(x) < \infty\}$，并注意到对于每个 $x \in N$，$\overline{DF}(x)$ 和 $\underline{DF}(x)$ 都是实数。由于

$$
\{x \in N : \overline{DF}(x) < \underline{DF}(x)\} = \bigcup_{i=1}^{\infty} \{x \in N : \overline{DF}(x) - \underline{DF}(x) > 1/i\},
$$

我们通过反证法进行，假设对于某个 $0 < \eta < 1$，集合

$$
N_\eta := \{x \in N : \overline{DF}(x) - \underline{DF}(x) > \eta\}
$$

具有正测度。选取 $0 < \varepsilon < \eta/4$，对于 $k \in \mathbb{Z}$，令

$$
X_k := \{x \in \Omega : \varepsilon k < \underline{DF}(x) \le \varepsilon(k+1)\}.
$$

由于 $N_{\eta}=\bigcup_{k \in \mathbb{Z}} X_{k}$，存在整数 $s$，使得集合 $X := X_{s}$ 具有正测度。令 $G := F-\varepsilon s \mathcal{L}^{n}$，我们计算出对于每个 $x \in X$，

$$
0 < \underline{DG}(x) \le \varepsilon \quad \text{且} \quad \overline{DG}(x) > \eta.
$$

证明的其余部分仅依赖于不等式 (*)。

由引理 9.1.4，存在 $\delta$ 和一个正测度的集合 $E \subset X$，使得对于每个满足 $d(Q)<\delta$ 且 $Q^{*} \cap E \neq \emptyset$ 的 $Q \in \mathcal{D}(\Omega)$，都有 $G(Q)>0$。选取 $z \in E \cap \operatorname{int}_{*} E$，利用 (*) 和引理 4.2.3，找到 $Q \in \mathcal{D}(\Omega)$ 使得 $z \in Q$，$d(Q)<\delta$，且满足以下不等式：

$$
G(Q) < 2 \varepsilon |Q| \quad \text{且} \quad |E \cap Q| > (1-\varepsilon) |Q|.
$$

(*) 的第二个不等式表明，对于每个 $x \in E \cap \operatorname{int} Q$，存在二元立方体 $C_{x} \subset Q$，使得 $x \in C_{x}$ 且 $G(C_{x})>\eta|C_{x}|$。由于

$$
E \cap \operatorname{int} Q \subset \bigcup\{C_{x}: x \in E \cap \operatorname{int} Q\},
$$

存在不相交的 $C_{x_{i}}$，使得 $E \cap \operatorname{int} Q \subset \bigcup_{i} C_{x_{i}} \subset Q$。因此

$$
\sum_{i}\left|C_{x_{i}}\right| \ge|E \cap Q|>(1-\varepsilon)|Q|,
$$

且存在整数 $p \geq 1$，使得

$$
\sum_{i=1}^{p} G\left(C_{x_{i}}\right)>\eta \sum_{i=1}^{p}\left|C_{x_{i}}\right|>\eta(1-\varepsilon)|Q|.
$$

如果 $\bigcup_{i=1}^{p} C_{x_{i}} \neq Q$，令 $A=Q-\operatorname{int}\left(\bigcup_{i=1}^{p} C_{x_{i}}\right)$。对于给定的 $y \in A$，记 $Q_{y}$ 为满足 $y \in Q_{y}$ 且 $Q_{y}$ 不与 $\bigcup_{i=1}^{p} C_{x_{i}}$ 重叠的最大二元立方体。由于 $Q_{y} \subsetneqq Q$，我们有 $Q_{y} \subset Q$。由 $Q_{y}$ 的最大性可知，$Q_{y}^{*}$ 与某个 $C_{x_{i}}$ 重叠，从而包含它，其中 $1 \leq i \leq p$。特别地，$x_{i} \in Q_{y}^{*} \cap E$，且如果 $d := \min\left\{d\left(C_{i}\right): i=1, \ldots, p\right\}$，则 $d\left(Q_{y}^{*}\right) \geq d$。此外，$d\left(Q_{y}\right) \leq d(Q)<\delta$，且 $\delta$ 和 $E$ 的选择蕴含 $G\left(Q_{y}\right)>0$。由于 $\bigcup_{y \in A} Q_{y} \subset A$ 且 $d(Q) \geq d / 2>0$，集合 $A$ 是不相交的二元立方体 $Q_{y_{1}}, \ldots, Q_{y_{q}}$ 的并集，其中 $q \in \mathbb{N}$。如果 $\bigcup_{i=1}^{p} C_{x_{i}}=Q$，令 $q=0$。在任一种情况下，$Q$ 是不相交的二元立方体 $C_{x_{1}}, \ldots, C_{x_{p}}, Q_{y_{1}}, \ldots, Q_{y_{q}}$ 的并集，其中 $q \geq 0$ 是整数。因此，

$$
2 \varepsilon |Q| > G(Q)=\sum_{i=1}^{p} G\left(C_{x_{i}}\right)+\sum_{i=1}^{q} G\left(Q_{y_{i}}\right) \geq \sum_{i=1}^{p} G\left(C_{x_{i}}\right)>\eta(1-\varepsilon)|Q|
$$

可由 (**) 和 $(\dagger)$ 得出。我们推断 $2 \varepsilon>\eta(1-\varepsilon) \geq \eta/2$，这与我们选取的 $\varepsilon<\eta / 4$ 矛盾。$\square$




## 9.2. 临界变差

设 $F : \mathfrak{D}\mathfrak{F}(\Omega) \to \mathbb{R}$。给定 $E \subset \Omega$ 和 $\delta : E \to \mathbb{R}_+$，我们令

$$V_\delta F(E) := \sup_P \sum_{i=1}^p |F(C_i)|$$

其中 $P = \{(C_1,x_1),\ldots,(C_p,x_p)\}$ 是 $\Omega$ 中的 $\delta$-细二进分划；通常，当 $P = \emptyset$ 时，我们定义 $\sum_{i=1}^p |F(C_i)| := 0$。我们进一步令

$$VF(E) := \inf_\delta V_\delta F(E)$$

其中 $\delta : E \to \mathbb{R}_+$。对每个 $E \subset \Omega$ 定义的函数 $VF : E \mapsto VF(E)$ 称为 $F$ 的*临界变差*。

### 命题 9.2.1.

设 $F : \mathfrak{D}\mathfrak{F}(\Omega) \to \mathbb{R}$ 是可加函数。则

$$|F(A)| \le VF(A)$$

*对每个 $A \in \mathfrak{D}\mathfrak{F}(\Omega)$，且若 $F$ 非负，则 $VF(\operatorname{int} A) \le F(A)$。*

证明。取 $A \in \mathfrak{D}\mathfrak{F}(\Omega)$ 和 $\delta : A \to \mathbb{R}_+$。由命题 2.2.2，存在 $\delta$-细二进分划 $P = \{(C_1,x_1),\ldots,(C_p,x_p)\}$，满足 $|P| = A$。于是

$$|F(A)| = \left| \sum_{i=1}^p F(C_i) \right| \le \sum_{i=1}^p |F(C_i)| \le V_\delta F(A),$$

由 $\delta$ 的任意性，$|F(A)| \le VF(A)$。现设 $F$ 非负，并选取 $\sigma : \operatorname{int} A \to \mathbb{R}_+$，使得对每个 $x \in \operatorname{int} A$ 有 $\sigma(x) \le \operatorname{dist}(x,\partial A)$。若 $Q = \{(B_1,y_1),\ldots,(B_s,y_s)\}$ 是 $\sigma$-细二进分划，则 $|Q| \subset A$。因此 $\sum_{i=1}^s F(B_i) = F(|Q|) \le F(A)$。由于 $Q$ 任意，

$$VF(\operatorname{int} A) \le V_\sigma F(\operatorname{int} A) \le F(A). \quad \square$$

### 命题 9.2.2.

若 $F : \mathfrak{D}\mathfrak{F}(\Omega) \to \mathbb{R}$，则 $VF$ 是 $\Omega$ 中的 Borel 测度。

证明。显然 $VF(\emptyset) = 0$。若 $A \subset B \subset \Omega$ 且 $\delta : B \to \mathbb{R}_+$，则

$$VF(A) \le V_{\delta|A} F(A) \le V_\delta F(B)$$

由 $\delta$ 的任意性，$VF(A) \le VF(B)$。设 $E$ 是 $\Omega$ 的一列互不相交子集 $\{E_k\}$ 的并，并令 $\delta_k : E_k \to \mathbb{R}_+$。定义函数 $\delta : E \to \mathbb{R}_+$，当 $x \in E_k$ 时令 $\delta(x) := \delta_k(x)$。若 $P$ 是 $\Omega$ 中的 $\delta$-细二进分划，则 $P_k := \{(C,x) \in P : x \in E_k\}$ 是 $\Omega$ 中互不相交的 $\delta_k$-细二进分划，且 $P = \bigcup_k P_k$。因此

$$VF(E) \le V_\delta F(E) \le \sum_{(C,x)\in P} |F(C)| = \sum_k \sum_{(C,x)\in P_k} |F(C)| \le \sum_k V_{\delta_k} F(E_k),$$

由 $\delta_k$ 的任意性可得 $V_F(E) \le \sum_k V_F(E_k)$。若 $E_k$ 是任意集合，则 $A_k := E_k - \bigcup_{j=1}^{k-1} E_j$ 是互不相交的集合，且 $E = \bigcup_k A_k$。因此

$$V_F(E) \le \sum_k V_F(A_k) \le \sum_k V_F(E_k).$$

最后，给定集合 $A, B \subset \Omega$，使得 $d := \operatorname{dist}(A, B) > 0$，选取函数 $\delta : A \cup B \to (0, d/3)$，并注意

$$V_F(A) + V_F(B) \le V_{\delta|A}F(A) + V_{\delta|B}F(B) = V_\delta F(A \cup B).$$

由于 $\delta$ 任意，$V_F(A) + V_F(B) \le V_F(A \cup B)$，并且由定理 1.3.1，$V_F$ 是 Borel 测度。$\square$

### 命题 9.2.3.

设 $F : \mathfrak{D}\mathfrak{F}(\Omega) \to \mathbb{R}$。若测度 $V_F$ 绝对连续，则它是 Borel 正则的。

证明。集合 $B := \bigcup\{\partial Q : Q \in \mathfrak{D}\mathfrak{C}(\Omega)\}$ 是可忽略的且为 Borel 集。因此，为验证绝对连续 Borel 测度的 Borel 正则性，只需考虑集合 $E \subset \Omega - B$。由于其他情形无需证明，假设 $V_F(E) < \infty$。固定整数 $k \ge 1$，定义 $\delta_k : E \to \mathbb{R}_+$，使得 $V_{\delta_k}F(E) < V_F(E) + 1/k$。对 $j \in \mathbb{N}$ 定义

$$E_j = \{x \in E : \delta_k(x) > 1/j\}.$$

令 $\sigma \equiv 1/j$ 为 $\operatorname{cl} E_j - B$ 上的常函数，并选取 $\Omega$ 中的 $\sigma$-细二进分划 $\{(Q_1, y_1), \ldots, (Q_p, y_p)\}$。由于 $y_i \in \operatorname{cl} E_j \cap \operatorname{int} Q_i$，交集 $E_j \cap \operatorname{int} Q_i$ 非空。选取 $x_i \in E_j \cap \operatorname{int} Q_i$，则二进分划 $\{(Q_1, x_1), \ldots, (Q_p, x_p)\}$ 是 $\delta_k$-细的。我们推出

$$V_F(\operatorname{cl} E_j - B) \le V_\sigma F(\operatorname{cl} E_j - B) \le V_{\delta_k}F(E) < V_F(E) + 1/k.$$

现在 $C_k = \bigcup_{j\in\mathbb{N}}(\operatorname{cl} E_j - B)$ 是包含 $E$ 的 Borel 集，且

$$V_F(C_k) = \lim_{j\to\infty} V_F(\operatorname{cl} E_j - B) \le V_F(E) + 1/k.$$

因此 $C = \bigcap_{k\in\mathbb{N}} C_k$ 是包含 $E$ 的 Borel 集，命题成立，因为 $V_F(C) \le V_F(E)$。$\square$

### 引理 9.2.4.

设 $F : \mathfrak{D}\mathfrak{F}(\Omega) \to \mathbb{R}$。若 $V_F$ 绝对连续，则对几乎所有 $x \in \Omega$，$\overline{D}F(x) < \infty$。

证明。由命题 9.1.3，集合 $E := \{x \in \Omega : \overline{D}F(x) = \infty\}$ 是 Borel 集。为导出矛盾，假设 $|E| > 0$，并找到紧集 $K \subset E$，使得 $|K| > 0$。如有必要，用 $\operatorname{spt}(E^n \cap K)$ 替换 $K$，我们可以假设对每个与 $K$ 相交的开集 $V \subset \mathbb{R}^n$，都有 $|K \cap V| > 0$。选取 $K$ 的可数稠密子集 $C$，并找到开集 $U_k \subset \Omega$，使得 $C \subset U_k$ 且 $|U_k| < 1/k$。若 $U = \bigcap_{k=1}^\infty U_k$，则 $D = K \cap U$ 是可忽略的 $G_\delta$ 集，并且由 Baire 纲定理 [61, 第 7 章第 7 节]，它仍在 $K$ 中稠密。根据我们的假设，$V_F(D) = 0$。

现在选取 $\sigma : D \to \mathbb{R}_+$，并再次使用 Baire 定理，找到 $t > 0$ 和开集 $V \subset \Omega$，使得 $D \cap V \neq \emptyset$，且集合

$$D_t := \{x \in D \cap V : \sigma(x) > t\}$$

在 $D \cap V$ 中稠密，从而在 $K \cap V$ 中稠密。用 $\mathcal{Q}$ 表示所有满足

$$d(Q) < t \quad \text{and} \quad |F(Q)| > \frac{|Q|}{|K \cap V|}$$

的立方体 $Q \in \mathfrak{D}\mathfrak{C}(\Omega)$ 构成的族。注意 $E \subset \bigcup \mathcal{Q}$。如有必要，取子族，我们可以假设 $\mathcal{Q}$ 由互不重叠的立方体组成。由于每个立方体的边界是可忽略集，子族 $\{Q \in \mathcal{Q} : K \cap V \cap \operatorname{int} Q \neq \emptyset\}$，编号为 $Q_1, Q_2, \ldots$，几乎完全覆盖 $K \cap V$。因此

$$\sum_i |F(Q_i)| > \frac{1}{|K \cap V|} \sum_i |Q_i| \ge 1,$$

从而对某些 $p \in \mathbb{N}$，$\sum_{i=1}^p |F(Q_i)| > 1$。每个 $Q_i$ 包含一点 $x_i \in D_t$，且族 $\{(Q_1, x_1), \ldots, (Q_p, x_p)\}$ 是 $\Omega$ 中的 $\sigma$-细二进分划。因此 $V_\sigma F(D) > 1$，由 $\sigma$ 的任意性，$VF(D) \ge 1$——矛盾。$\square$

### 例 9.2.5.

假设 $n = 1$ 且 $\Omega = \mathbb{R}$。设 $D$ 是区间 $I = [0,1]$ 中的 Cantor 三分不连续统，并令 $\mathcal{U}$ 为 $I - D$ 的所有连通分支构成的族；参见例 8.1.4。Cantor–Vitali 函数（“魔鬼阶梯”）的一个变体是递增连续函数 $v : \mathbb{R} \to \mathbb{R}$，使得

$$v(x) := \begin{cases}
0 & \text{if } x < 0,\\
(a+b)/2 & \text{if } a < x < b \text{ and } (a,b) \in \mathcal{U},\\
1 & \text{if } x > 1;
\end{cases}$$

参见 [26, 第 4.2 节] 和 [54]。若 $F$ 是 $v$ 的通量，则

$$F([a,b]) = \int_{[a,b]} v \cdot \nu_{[a,b]} \, d\mathcal{H}^0 = v(b) - v(a) \ge 0$$

对每个区间 $[a,b] \subset \mathbb{R}$ 成立。若 $P = \{(A_1, x_1), \ldots, (A_p, x_p)\}$ 是任意二进分划，则 $\sum_{i=1}^p F(A_i) \le 1$。因此由命题 9.2.1，

$$1 = F(I) \le VF(I) \le VF(\mathbb{R}) \le 1.$$

现在定义 $\sigma : x \mapsto \operatorname{dist}(x, D) : \mathbb{R} - D \to \mathbb{R}_+$，并注意

$$VF(\mathbb{R} - D) \le V_\sigma F(\mathbb{R} - D) = 0.$$

因此 $VF(D) = 1$，且由于 $|D| = 0$，测度 $VF$ 不是绝对连续的。尽管如此，对每个 $x$ 属于 $\mathbb{R} - D$，有 $F'(x) = v'(x) = 0$。

### 引理 9.2.6.

设 $F : \mathfrak{D}\mathfrak{F}(\Omega) \to \mathbb{R}$ 是可加的。若对 $VF$ 几乎所有的 $x \in \Omega$ 有 $DF(x) \ge 0$，则 $F$ 非负。

证明。令 $E = \{x \in \Omega : DF(x) < 0\}$，并选取 $A \in \mathfrak{D}\mathfrak{F}(\Omega)$ 和 $\varepsilon > 0$。存在 $\sigma : E \to \mathbb{R}_+$，使得 $V_\sigma F(E) < \varepsilon$。给定 $x \in A - E$，找到 $\eta_x > 0$，使得对每个满足 $x \in Q$ 且 $d(Q) < \eta_x$ 的立方体 $Q \in \mathcal{D}(\Omega)$，都有 $F(Q) > -\varepsilon |Q|$。由公式定义函数 $\delta : A \to \mathbb{R}_+$：

$$
\delta(x) := \begin{cases}
\sigma(x) & \text{if } x \in E,\\
\eta_x & \text{if } x \in A - E.
\end{cases}
$$

存在 $\delta$-细二进分划 $P = \{(C_1,x_1),\ldots,(C_p,x_p)\}$，满足 $|P| = A$；参见命题 2.2.2。由可加性，

$$
\begin{aligned}
F(A) &= \sum_{i=1}^{p} F(C_i) \ge -\varepsilon \sum_{x_i \in A-E} |C_i| - \sum_{x_i \in E} |F(C_i)| \\
&> -\varepsilon |A| - V_\sigma F(E) > -\varepsilon(|A|+1)
\end{aligned}
$$

由 $\varepsilon$ 的任意性，$F(A) \ge 0$。$\square$

我们用 $AC_\sigma(\Omega)$ 表示所有可加函数

$$F : \mathfrak{D}\mathfrak{F}(\Omega) \to \mathbb{R}$$

构成的线性空间，其临界变差 $VF$ 绝对连续。

### 定理 9.2.7.

设 $F \in AC_\sigma(\Omega)$。导数 $F'(x)$ 在几乎所有 $x \in \Omega$ 处存在，且线性映射

$$F \mapsto F' : AC_\sigma(\Omega) \to L^0(\Omega)$$

是单射。若 $F' \in L^1_{\mathrm{loc}}(\Omega)$，则对每个 $A \in \mathfrak{D}\mathfrak{F}(\Omega)$，

$$F(A) = \int_A F'(x)\,dx.$$

证明。定理 9.1.5 以及引理 9.2.4 和 9.2.6 蕴含前两个断言。假设 $F' \in L^1_{\mathrm{loc}}(\Omega)$，并对每个 $A \in \mathfrak{D}\mathfrak{F}(\Omega)$，令

$$G(A) := \int_A F'(x)\,dx.$$

选取可忽略集 $N \subset \Omega$ 和 $\varepsilon > 0$。将 $N$ 扩大，我们可以假设对每个 $x \in \Omega - N$，$F'(x)$ 存在。存在开集 $\Omega_k \subset \Omega$，使得 $\Omega = \bigcup_{k \in \mathbb{N}} \Omega_k$。固定 $k \in \mathbb{N}$，令 $N_k = N \cap \Omega_k$，并由下式定义 $g \in L^1(\Omega_k)$：

$$
g(x) := \begin{cases}
F'(x) & \text{if } x \in \Omega_k - N_k,\\
0 & \text{if } x \in N_k.
\end{cases}
$$

根据 Henstock 引理，找到对应于 $g$、$\Omega_k$ 和 $\varepsilon$ 的 $\delta : \Omega_k \to \mathbb{R}_+$。我们可以假设对每个 $x \in N_k$，有 $\delta(x) < \operatorname{dist}(x,\partial\Omega_k)$。因此若


若 $P = \{(C_1, x_1), \dots, (C_p, x_p)\}$ 是一个 $(\delta \upharpoonright N_k)$-细的 $N_k$ 的二进分割，则 $|P| \subset \Omega_k$。
由亨斯托克引理，

![](img/36b4c32b0578ddea9d7da17b31ad6c87_213_0.png)

因此 $\mathrm{VG}(N_k) \le \mathrm{V}_{\delta \upharpoonright N_k}(N_k) \le \varepsilon$。$\varepsilon$ 的任意性表明 $N_k$ 是 $\mathrm{VG}$ 可忽略的，$N = \bigcup_{k \in \mathbb{N}} N_k$ 也是。由此 $G \in AC_s(\Omega)$。由观察 9.1.2，对几乎所有 $x \in \Omega$ 有 $G'(x) = F'(x)$，故证明的第一部分蕴含 $G = F$。

$v \in L_{\mathrm{loc}}^{\infty}(\Omega, \mathscr{H}^{n-1}; \mathbb{R}^n)$ 的通量是如下可加函数
$F: A \mapsto \int_{\partial A} v \cdot \nu_A \, d\mathscr{H}^{n-1}: \mathcal{D}\mathfrak{F}(\Omega) \to \mathbb{R}$。

设 $x \in \Omega$。若导数 $F'(x)$ 存在，我们称它为 $v$ 在点 $x$ 处的**平均散度**，并记作 $\mathbf{\check{d}iv}\, v(x)$。下面的推论只是定理 9.2.7 的重新表述。

### 推论 9.2.8。

*设 $v \in L_{\mathrm{loc}}^{\infty}(\Omega, \mathscr{H}^{n-1}; \mathbb{R}^n)$ 的通量 $F$ 属于 $AC_s(\Omega)$。*

*则 $F$ 由平均散度* $\mathbf{\check{d}iv}\, v$ *唯一确定，该平均散度在* $\Omega$ *中几乎处处有定义*。*若* $\mathbf{\check{d}iv}\, v \in L_{\mathrm{loc}}^{1}(\Omega)$，*则对每个* $A \in \mathcal{D}\mathfrak{F}(\Omega)$，
$$\int_A \mathbf{\check{d}iv}\, v(x) \, dx = \int_{\partial A} v \cdot \nu_A \, d\mathscr{H}^{n-1}. \tag{9.2.1}$$

### 注 9.2.9。

若 $v \in C(\Omega; \mathbb{R}^n)$，则由第 2.4 节和第 6.7 节可知，在推论 9.2.8 的假设下，等式 (9.2.1) 对每个满足 $A \in \mathcal{B}\mathrm{V}(\mathbb{R}^n)$ 的 $A \Subset \Omega$ 成立。下一章将更明确地说明这一事实。

### 注 9.2.10。

与 $AC_s(\Omega)$ 类似的线性空间为各种形式的多维条件收敛积分提供了描述性定义 [55, 5, 12, 6, 13, 7, 50]。容易验证，在一维情形，$AC_s(\mathbb{R})$ 中的函数与 *Denjoy-Perron 原函数* 一致，后者在 [65, Chapter 7, Section 8] 中称为 $AC_g$ *函数*；参见 [50]。然而，$AC_g$-函数的经典定义本质上依赖于实直线的序结构，其向高维的推广远非显然 [60]。因此，空间 $AC_s(\Omega)$ 能在*任意*维数中直接定义这一点具有重要意义。$AC_s(\Omega)$ 的一个典型元素是逐点 Lipschitz 向量场 $v: \Omega \to \mathbb{R}^n$ 的通量，其散度不是局部可积的；参见注 2.3.8, (2)。尽管本书不使用这样的向量场，但我们认为它们自然出现并值得关注。在较不严格的假设下，[51] 中建立了空间 $AC_s(\Omega)$ 的更深性质。

下面两个例子归功于 Z. Buczolich。

### 例 9.2.11。

设 $n = 2$ 且 $\Omega = \mathbb{R}^2$。对 $r > 0$ 和 $x \in \mathbb{R}^n$，令

$$\varphi_r(x) := \begin{cases} \exp\left(-\left|\frac{|x|^2}{|x|^2-r^2}\right|\right) & \text{if } |x| < r, \\ 0 & \text{if } |x| \ge r, \end{cases}$$

且 $u_r(x) := (\varphi_r(x), 0)$。显然 $u_r \in C^\infty(\mathbb{R}^2; \mathbb{R}^2)$，并且有

$$\|u_r\|_{L^\infty(\mathbb{R}^2; \mathbb{R}^2)} = 1 \quad \text{and} \quad \int_{\mathbb{R}^2} |\operatorname{div} u_r| \le 2\pi r.$$

对 $\mathbb{R}^2$ 的一个稠密可数子集进行枚举，递归定义 $\mathbb{R}^2$ 中的序列 $\{z_k\}$ 和 $\mathbb{R}_+$ 中的序列 $\{r_k\}$，使得

- (1) $r_1 \le 1/2$，且对 $k = 1,2,\dots$ 有 $r_{k+1} \le r_k/2$；
- (2) 族 $\{B(z_k, r_k) : k = 1,2,\dots \}$ 两两不交，
- (3) 开集 $U = \bigcup_{k=1}^\infty U(z_k, r_k)$ 在 $\mathbb{R}^2$ 中稠密。

注意 $0 < |U| < 2\pi r_1^2$ 且 $\mathbf{P}(U) \le 4\pi r_1$。

断言。若 $Z = \{z_k : k = 1,2,\dots \}$，则 $\mathbb{R}^2 - U \subset \operatorname{cl} Z$。

证明。假设存在 $x \in \mathbb{R}^2 - U$ 和 $\varepsilon > 0$，使得 $U(x,\varepsilon)$ 不与 $Z$ 相交。由于 $\lim r_k = 0$，存在整数 $p \ge 1$，使得对 $k > p$ 有 $U(x,\varepsilon/2) \cap B(z_k, r_k) = \emptyset$。因为 $x \notin U$，且紧集 $B(z_1, r_1), \dots, B(z_p, r_p)$ 两两不交，我们立即看出开集 $U(x,\varepsilon/2) - \bigcup_{k=1}^p B(z_k, r_k)$ 非空且不与 $U$ 相交。由于 $U$ 在 $\mathbb{R}^2$ 中稠密，这是矛盾的。

对每个 $x \in \mathbb{R}^2$，令 $v_k(x) := u_{r_k}(x - z_k)$，并令 $v := \sum_{k=1}^\infty v_k$。显然 $v$ 有界、Borel 可测，且在 $U$ 中为 $C^\infty$。由断言，$v$ 在每个 $x \in \mathbb{R}^2 - U$ 处不连续。设 $A \in \mathbf{BV}(\mathbb{R}^2)$。对 $k = 1,2,\dots$，

$$\int_A \operatorname{div} v_k(x) \, dx = \int_{\partial_* A} v_k \cdot \nu_A \, d\mathcal{H}^1 \qquad (*)$$

由定理 6.5.4，且

$$\sum_{k=1}^\infty \int_{\partial_* A} |v_k \cdot \nu_A| \, d\mathcal{H}^1 \le \sum_{k=1}^\infty \mathcal{H}^1[\partial_* A \cap B(z_k, r_k)] \le \mathbf{P}(A)$$

由 (2)。函数 $g = \sum_{k=1}^\infty \operatorname{div} v_k$ 属于 $L^1(\mathbb{R}^2)$，因为

$$\sum_{k=1}^\infty \int_{\mathbb{R}^2} |\operatorname{div} v_k| \le 2\pi \sum_{k=1}^\infty r_k \le 2\pi r_1.$$

结合前面两个不等式和 $(*)$，

$$\int_A g(x) \, dx = \int_{\partial_* A} v \cdot \nu_A \, d\mathcal{H}^1.$$

由观察 9.1.2 可知，对几乎所有 $x \in \mathbb{R}^2$ 有 $g(x) = \operatorname{div} v(x)$。

### 例 9.2.12。

按照例 9.2.11 的记号，我们修改 $v : \mathbb{R}^2 \to \mathbb{R}^2$，使得它在每个 $x \in \mathbb{R}^2 - U$ 处连续但不是 Lipschitz 的。

*断言。* 设 $A \subset \mathbb{R}^2$ 是有界集。给定 $\varepsilon > 0$ 和 $p \in \mathbb{N}$，存在整数 $q \ge p$，使得对每个点 $x \in A - U$ 有 $\operatorname{dist}(x, \{z_p, \ldots, z_q\}) < \varepsilon$。

*证明。* 由于 $A - U$ 有界，它包含点 $x_1, \ldots, x_r$，使得 $A - U \subset \bigcup_{i=1}^r U(x_i, \varepsilon/2)$。由例 9.2.11 的断言，每个 $U(x_i, \varepsilon/2)$ 包含 $z_k$，其中 $k_i \ge p$。因此 $q := \max\{k_1, \ldots, k_r\}$ 就是所求整数。

令 $p(1) = 0$，并递归定义严格递增的整数序列 $\{p(i)\}$，使得

$$\operatorname{dist}(x, \{z_{p(i)+1}, \ldots, z_{p(i+1)}\}) < 2^{-i}$$

对每个 $x \in U(0, i) - U$，$i = 1, 2, \ldots$。给定整数 $k \ge 1$，存在唯一整数 $i_k \ge 1$ 满足 $p(i_k) < k \le p(i_k + 1)$，我们令 $c_k = 1/i_k$。注意对 $k = 1, 2, \ldots$ 有 $i_k \le i_{k+1}$，且 $\lim_{k \to \infty} i_k = \infty$。

若 $w := \sum_{k=1}^{\infty} c_k v_k$，则如例 9.2.11 中那样计算，我们得到

$$\operatorname{div} w(x) = \begin{cases} \operatorname{div} w(x) & \text{if } x \in U, \\ 0 & \text{if } x \in \mathbb{R}^2 - U. \end{cases}$$

显然 $w$ 在 $U$ 中为 $C^\infty$。选取 $x \in \mathbb{R}^2 - U$ 和 $\varepsilon > 0$。存在整数 $k \ge 1$ 满足 $c_k < \varepsilon$，以及 $\eta > 0$，使得对 $j = 1, \ldots, k - 1$ 有 $U(x, \eta) \cap U(z_j, r_j) = \emptyset$。每个 $y \in U(x, \eta)$ 要么属于 $\mathbb{R}^2 - U$，此时 $w(y) = w(x) = 0$；要么属于某个 $U(z_j, r_j)$，其中 $j \ge k$，此时

$$|w(y) - w(x)| = c_j |v_j(y)| \le c_j \le c_k < \varepsilon.$$

因此 $w$ 在 $x$ 处连续。另一方面，若 $x \in \mathbb{R}^2 - U$，则对所有充分大的 $k \in \mathbb{N}$ 有 $x \in U(0, i_k) - U$。由于 $p(i_k) < k \le p(i_k + 1)$，我们得到 $|z_k - x| < 2^{-i_k}$。因此

$$\frac{|w(z_k) - w(x)|}{|z_k - x|} \ge 2^{i_k} c_k |v_k(z_k)| \ge \frac{2^{i_k}}{i_k}$$

对所有充分大的 $k \in \mathbb{N}$。由此可知 $w$ 在 $x$ 处不是 Lipschitz 的。

我们注意到，V. Shapiro [67] 用完全不同的方法研究了向量场的平均散度。




# 第 10 章

# 电荷

电荷是一种分布，其连续性性质类似于连续向量场的分布散度。我们在所有测试函数构成的空间 \(\mathcal{D}\) 中定义一个局部凸拓扑 \(\mathcal{T}\)，使得电荷是 \(\mathcal{T}\) 连续的，并且所有具有紧支集的 BV 函数构成的空间 \(BV_c\) 是 \((\mathcal{D}, \mathcal{T})\) 的序列完备化。在 Mackey-Arens 定理的意义下，所有电荷构成的空间与 \(BV_c\) 对偶——这是我们在第 11 章中采用的事实。局部凸空间的一些性质将不给出证明。在这种情况下，我们提供标准教材的参考文献。

## 10.1. 连续向量场

在本节中，\(\Omega \subset \mathbb{R}^n\) 是一个固定的开集，且

\[
\mathcal{D}(\Omega) := \{\varphi \in \mathcal{D}(\mathbb{R}^n) : \operatorname{spt}\varphi \subset \Omega\}.
\]

因此，当 \(U\) 是 \(\Omega\) 的开子集时，我们写 \(\mathcal{D}(U) \subset \mathcal{D}(\Omega)\)；见 (1.1.2)。

\(v \in L^1_{\mathrm{loc}}(\Omega;\mathbb{R}^n)\) 的分布散度是分布

\[
F_v : \varphi \mapsto -\int_{\Omega} v(x)\cdot D\varphi(x)\,dx : \mathcal{D}(\Omega) \to \mathbb{R}
\]

它在例 3.2.1, (3) 中引入。对于 \(v \in C(\Omega;\mathbb{R}^n)\)，我们陈述 \(F_v\) 的本质连续性性质。

**观察 10.1.1.** 设 \(F_v\) 是向量场 \(v \in C(\Omega;\mathbb{R}^n)\) 的分布散度。给定开集 \(U \subset\subset \Omega\) 和 \(\varepsilon > 0\)，存在 \(\theta > 0\)，使得

\[
F_v(\varphi) \le \theta\|\varphi\|_{L^1(U)} + \varepsilon\|D\varphi\|_{L^1(U;\mathbb{R}^n)}
\]

对每个测试函数 \(\varphi \in \mathcal{D}(U)\) 成立。

**证明。** 选取开集 \(U \subset\subset \Omega\) 和 \(\varepsilon > 0\)。存在 \(w \in C^1(\Omega;\mathbb{R}^n)\)，使得 \(\|w - v\|_{L^\infty(U;\mathbb{R}^n)} < \varepsilon\)。现在选取 \(\theta > \|\operatorname{div} w\|_{L^\infty(U)}\) 和测试函数 \(\varphi \in \mathcal{D}(U)\)。以下涉及分部积分的计算完成论证：

\[
\begin{aligned}F_v(\varphi)=&-\int_U w \cdot D \varphi+\int_U(w-v) \cdot D \varphi \\& \leq \int_U \varphi \operatorname{div} w+\varepsilon\|D \varphi\|_{L^{1}\left(U ; \mathbb{R}^{n}\right)} \\& \leq \theta\|\varphi\|_{L^{1}(U)}+\varepsilon\|D \varphi\|_{L^{1}\left(U ; \mathbb{R}^{n}\right)}. \qquad \square\end{aligned}
\]

在不引用特定向量场的情况下表述观察 10.1.1 的连续性性质，引出以下定义。

**定义 10.1.2.** *一个分布* \(F \in \mathcal{D}^{\prime}(\Omega)\) *称为* \(\Omega\) *中的* 电荷\(^1\) *，如果给定开集* \(U \subseteq \Omega\) *和* \(\varepsilon>0\) *，存在* \(\theta>0\) *（使得）*
\[
F(\varphi) \leq \theta\|\varphi\|_{L^{1}(U)}+\varepsilon\|D \varphi\|_{L^{1}\left(U ; \mathbb{R}^{n}\right)}
\]
*对每个测试函数* \(\varphi \in \mathcal{D}(U)\) *成立*。

\(\Omega\) 中所有电荷的线性空间记作 \(CH(\Omega)\)。我们通过半范数在 \(CH(\Omega)\) 中定义一个局部凸拓扑
\[
\|F\|_U:=\sup \left\{F(\varphi): \varphi \in \mathcal{D}(U) \text { and }\|D \varphi\|_{L^{1}\left(U ; \mathbb{R}^{n}\right)} \leq 1\right\} \quad(10.1 .1)
\]
*其中* \(F \in CH(\Omega)\) *且* \(U \subseteq \Omega\) *是开集。仿照例 1.2.2 的论证，可知* \(CH(\Omega)\) *是 Fréchet 空间。当开集* \(\Omega \subset \mathbb{R}^{n}\) *已明确时，我们通常只说“电荷”而不说“\(\Omega\) 中的电荷”。*

观察 10.1.1 断言，连续向量场 \(v: \Omega \rightarrow \mathbb{R}^{n}\) 的分布散度 \(F_v\) 是一个电荷。若 \(U \Subset \Omega\) 是开集，则
\[
F_v(\varphi)=-\int_U v \cdot D \varphi \leq\|D \varphi\|_{L^{1}\left(U ; \mathbb{R}^{n}\right)}\|v\|_{L^{\infty}\left(U ; \mathbb{R}^{n}\right)}
\]
*对每个* \(\varphi \in \mathcal{D}(U)\) *成立*，因此
\[
\left\|F_v\right\|_U \leq\|v\|_{L^{\infty}\left(U ; \mathbb{R}^{n}\right)} . \quad(10.1 .2)
\]

以下例子和命题表明，电荷可能来自连续向量场以外的来源。不过，参见下面的定理 11.3.8。

**例 10.1.3.** *假设* \(n=2\)。*对于* \(\mathbb{R}^{2}\) *中的* \(x=(\xi, \eta)\) *，定义*
\[
v(x):=\begin{cases}|x|^{-3 / 2}(\eta,-\xi) & \text { if }|x|>0, \\ 0 & \text { if }|x|=0 .\end{cases}
\]

> “电荷”一词在文献中被用来描述各种概念。有些与我们的定义 [58] 完全不同，而另一些则相似 [51, 52, 22]。我们所说的“电荷”，在 [22] 中称为“强电荷”，在 [51, 命题 2.1.7] 中未命名地引入。它由 [48] 中定义的“连续可加函数”概念演变而来。

显然 \(v\) 在 \(x=0\) 处不连续，是受控的，且对每个 \(x\neq 0\) 有 \(\operatorname{div} v(x)=0\)：参见例 8.2.9。由于定理 8.3.3 表明对每个 \(\varphi\in\mathcal D(\mathbb R^2)\) 有 \(F_v(\varphi)=0\)，可见 \(F_v\) 是 \(\mathbb R^2\) 中的电荷。

**命题 10.1.4.** 若 \(f\in L^p_{\mathrm{loc}}(\Omega)\)，则
\[
L_f:\varphi\mapsto \int_\Omega f\varphi:\mathcal D(\Omega)\to\mathbb R
\]
是一个电荷。此外，存在常数 \(\gamma=\gamma(n)>0\)，使得
\[
\|L_f\|_U\le \gamma\|f\|_{L^p(U)}
\]
对每个开集 \(U\subseteq\Omega\) 成立。

**证明。** 选取开集 \(U\Subset\Omega\) 和测试函数 \(\varphi\in\mathcal D(\Omega)\)。对于 \(c>0\)，令 \(U_c:=\{x\in U:|f(x)|^n\ge c\}\)。由 Hölder 不等式和 Sobolev 不等式，
\[
\begin{aligned}
L_f(\varphi)&\le c\int_{U-U_c}|\varphi|+\|f\|_{L^n(U_c)}\|\varphi\|_{L^{n/(n-1)}(U_c)}\\
&\le c\|\varphi\|_{L^1(U)}+\gamma\|f\|_{L^n(U_c)}\|D\varphi\|_{L^1(U;\mathbb R^n)}
\end{aligned}
\tag{*}
\]
其中 \(\gamma=\gamma(n)>0\)。注意到 \(\lim_{c\to\infty}|U_c|=0\)，因为 \(\chi_{U_c}\le |f|^n/c\)。因此存在 \(c>0\) 使得 \(\int_{U_c}|f|^n\le(\varepsilon/\gamma)^n\)，于是得到
\[
L_f(\varphi)\le c\|\varphi\|_{L^1(U)}+\varepsilon\|D\varphi\|_{L^1(U;\mathbb R^n)}.
\]
这表明 \(L_f\) 是电荷。由于当 \(c=0\) 时 \(U_c=U\)，
\[
L_f(\varphi)\le \gamma\|f\|_{L^n(U)}\|D\varphi\|_{L^1(U;\mathbb R^n)}
\]
由不等式 \((*)\) 得。命题得证。 \(\square\)

我们的下一个目标是在 \(\mathcal D(\Omega)\) 中定义一个拓扑 \(\mathcal T\)，使得 \(CH(\Omega)\) 是 \((\mathcal D(\Omega),\mathcal T)\) 的对偶空间。这个问题最好在局部凸空间的抽象框架中处理。\(\mathcal T\) 的定义类似于第 3.6 节讨论的内部单射极限拓扑。我们遵循 [21, 第 6 节]、[51, 第 1.2 节] 和 [24, 第 3 节] 中先前提出的思路。

## 10.2. 局部化拓扑

对于集族 \(\mathcal A\) 和集合 \(E\)，我们在第 3.6 节定义了集族
\[
\mathcal A\sqcup E := \{A\cap E : A\in\mathcal A\}.
\]

集合 \(X\) 中的拓扑 \(\mathcal U\) 称为正则的，如果 \(X\) 中每个点 \(x\) 的每个邻域都包含 \(x\) 的一个闭邻域。等价地，如果每个闭集 \(C\subset X\) 和每个点 \(x\in X-C\) 都有不相交的邻域，则 \(\mathcal U\) 是正则的。线性空间中的每个局部凸拓扑都是正则的 [64, 定理 1.10]。

**命题 10.2.1.** *设* \(\mathbf{X}, \mathbf{U}\) *是拓扑空间，并设* \(X\) *是其子集族* \(\mathfrak{E}\) *的并。在* \(X\) *中存在唯一拓扑* \(\mathbf{U_{\mathcal{E}}}\) *，使得*

- (i) *对每个* \(C \in \mathfrak{E}\)，\(\mathbf{U_{\mathcal{E}}} \cup C \subset \mathbf{U} \cup C\)，
- (ii) *给定拓扑空间* \(Y\)，*只要对每个* \(C \in \mathfrak{E}\)，*限制* \(\phi \upharpoonright (C, \mathbf{U} \cup C) \rightarrow Y\) *连续，映射* \(\phi: (X, \mathbf{U_{\mathcal{E}}}) \rightarrow Y\) *就连续*。

*拓扑* \(\mathbf{U_{\mathcal{E}}}\) *具有以下性质：*

- 1. \(\mathbf{U_{\mathcal{E}}} = \{E \subset X : E \cap C \in \mathbf{U} \cup C\) *对每个* \(C \in \mathfrak{E}\}\); *特别地* \(\mathbf{U} \subset \mathbf{U_{\mathcal{E}}}\) *且对每个* \(C \in \mathfrak{E}\)，\(\mathbf{U_{\mathcal{E}}} \cup C = \mathbf{U} \cup C\)。
- 2. \(E \subset X\) *是* \(\mathbf{U_{\mathcal{E}}}\) *闭的，当且仅当对每个* \(C \in \mathfrak{E}\)，*交集* \(E \cap C\) *是* \(\mathbf{U} \cup C\) *闭的*。
- 3. *若* \(Y \subset X\)，*则* \(\mathbf{U_{\mathcal{E}}} \cup Y \subset (\mathbf{U} \cup Y)_{\mathcal{E} \cup Y}\)，*且当* \(Y\) *是* \(\mathbf{U}\) *开或* \(\mathbf{U}\) *闭时等号成立*。

**证明。** 若 \(\mathfrak{S}\) 和 \(\mathfrak{S}'\) 是 \(X\) 中满足条件 (i) 和 (ii) 的拓扑，则

\[
x \mapsto x : (X, \mathfrak{S}) \rightarrow (X, \mathfrak{S}')
\]

是同胚。因此 \(\mathfrak{S} = \mathfrak{S}'\)，这就证明了 \(\mathbf{U_{\mathcal{E}}}\) 的唯一性。直接验证证实性质 (1)，这确立了拓扑 \(\mathbf{U_{\mathcal{E}}}\) 的存在性。

设 \(E \subset X\) 且 \(C \in \mathfrak{E}\)。显然 \(E \cap C\) 是 \(\mathbf{U} \cup C\) 闭的，当且仅当

\[
(X - E) \cap C = C - (E \cap C)
\]

属于 \(\mathbf{U} \cup C\)。由性质 (1) 可知，对每个 \(C \in \mathfrak{E}\)，\(E \cap C\) 是闭的，当且仅当 \(X - E\) 属于 \(\mathbf{U_{\mathcal{E}}}\)，或者等价地，当且仅当 \(E\) 是 \(\mathbf{U_{\mathcal{E}}}\) 闭的。

给定 \(Y \subset X\)，选取任意但固定的 \(C \in \mathfrak{E}\)。选取 \(A \in \mathbf{U_{\mathcal{E}}} \cup Y\)，并找到 \(U \in \mathbf{U_{\mathcal{E}}}\) 使得 \(U \cap Y = A\)。由性质 (1)，存在 \(V \in \mathbf{U}\) 使得

\[
A \cap (C \cap Y) = (U \cap Y) \cap C = (U \cap C) \cap Y = (V \cap C) \cap Y.
\]

由于 \(V \cap C \in \mathbf{U} \cup C\)，交集 \(A \cap (C \cap Y)\) 属于

\[
(\mathbf{U} \cup C) \cup Y = (\mathbf{U} \cup Y) \cup (C \cap Y).
\]

\(C\) 的任意性和性质 (1) 给出 \(A \in (\mathbf{U} \cup Y)_{\mathcal{E} \cup Y}\)。

若 \(Y \in \mathbf{U}\)，则 \(\mathbf{U_{\mathcal{E}}} \cup Y \subset \mathbf{U}\)。选取 \(B \in (\mathbf{U} \cup Y)_{\mathcal{E} \cup Y}\)，并利用性质 (1)，注意到 \(B \cap (C \cap Y) = B \cap C\) 属于 \((\mathbf{U} \cup Y) \cup (C \cap Y)\)。换言之，存在 \(\mathbf{U} \cup Y\) 中的 \(W\)，因而也是 \(\mathbf{U}\) 中的 \(W\)，使得

在下文中，我们始终采用命题 10.2.1 的记号，并称 $\mathbf{u_E}$ 为原拓扑 $\mathbf{u}$ 由 $\mathbf{E}$ 的 *局部化*，或者当原拓扑 $\mathbf{u}$ 和局部化族 $\mathbf{E}$ 在上下文中已明确时，简称 *局部化拓扑*。

**命题 10.2.2.** *设 $(X, \mathbf{u})$ 是正则空间，且 $X$ 是 $(X, \mathbf{u})$ 的闭子集的递增序列 $\mathbf{C} = \{C_k\}$ 的并。局部化拓扑 $\mathbf{u_E}$ 具有以下性质：*

-   (1) $X$ 中的序列 $\{x_i\}$ 在 $(\mathbf{X, u_E})$ 中收敛，当且仅当 $\{x_i\}$ 是某个 $C_k$ 中的序列，且 $\{x_i\}$ 在 $(X, \mathbf{u})$ 中收敛。
-   (2) 若 $\mathbf{u}$ 是序列的，那么 $\mathbf{u_E}$ 也是。

**证明.** (1) 设 $\{x_i\}$ 是 $X$ 中的序列，在 $(X, \mathbf{u_E})$ 中收敛到 $x \in X$。由于 $\mathbf{u} \subset \mathbf{u_E}$，序列 $\{x_i\}$ 在 $(X, \mathbf{u})$ 中收敛到 $x$。若 $\{x_i\}$ 不是任何 $C_k$ 中的序列，则递归构造 $\{x_i\}$ 的子列 $\{y_k\}$，使得对 $k = 1, 2, \dots$ 有 $y_k \notin C_k$。由正则性，存在 $\mathbf{u}$ 中的 $U_k$，使得 $C_k \subset \overline{U}_k$ 且 $y_k \notin \overline{U}_k$。若 $x \in C_p$，令 $U := \cap_{j=p}^{\infty} U_j$。由于 $\{C_k\}$ 递增，

$$
C_k \cap U = \begin{cases} C_k & \text{若 } k \le p, \\ C_k \cap \cap\{U_j : p \le j < k\} & \text{若 } k > p \end{cases}
$$

对 $k = 1, 2, \dots$ 成立。因此 $U$ 是 $(X, \mathbf{u_E})$ 中 $x$ 的邻域，且不含任何满足 $k \ge p$ 的 $y_k$——矛盾。由于每个 $C_k$ 都是 $\mathbf{u}$ 闭的，反过来由命题 10.2.1，(i) 得出。

(2) 由命题 10.2.1，(i)，每个 $C_k$ 都是 $\mathbf{u_E}$ 闭的。假设 $\mathbf{u}$ 是序列的，且 $E \subset X$ 在 $(X, \mathbf{u_E})$ 中是序列闭的。设 $\{x_i\}$ 是 $E \cap C_k$ 中的序列，在 $(X, \mathbf{u})$ 中收敛。性质 (1) 表明 $\{x_i\}$ 在 $(X, \mathbf{u_E})$ 中收敛到 $x \in C_k$。由假设，$x \in E \cap C_k$。因此 $E \cap C_k$ 是序列闭的，从而是闭的；由于 $C_k$ 是任意的，根据命题 10.2.1，(2)，$E$ 在 $(X, \mathbf{u_E})$ 中是闭的。$\square$

**注记 10.2.3.** 集合的序列 $\{C_j\}$ 和 $\{D_k\}$ 称为 *交错* 的，如果每个 $C_j$ 都包含于某个 $D_k$，且每个 $D_k$ 都包含于某个 $C_j$。设 $(X, \mathbf{u})$ 是拓扑空间，且 $\mathbf{E}$ 和 $\mathbf{D}$ 是 $X$ 的子集的交错递增序列。若 $X = \bigcup \mathbf{E}$，则由命题 10.2.1，(i) 有 $X = \bigcup \mathbf{D}$ 且 $\mathbf{u_E} = \mathbf{u_D}$；参见命题 3.6.2。

## 10.3. 局部凸空间

下面的引理是将第 10.2 节的结果应用于局部凸空间的一个便捷工具。

**引理 10.3.1.** 设 $X$ 是线性空间，且 $\mathbf{u}$ 是 $X$ 中任意一个拓扑，它在零点有一个由凸集构成的邻域基。若映射
$$z \mapsto x + z: X \to X \quad \text{和} \quad z \mapsto tz: X \to X$$
对每个 $x \in X$ 和每个 $t \in \mathbb{R}$ 都连续，则 $(X, \mathbf{u})$ 是局部凸空间。

**证明.** 根据我们的假设，对每个 $t \in \mathbb{R} \smallsetminus \{0\}$，映射
$$z \mapsto tz: (X, \mathbf{u}) \to (X, \mathbf{u})$$
是满同胚。因此，若 $U$ 是零点的凸邻域，则对每个 $t \neq 0$，$tU$ 也是。特别地，$U \cap (-U)$ 是零点的邻域，且 $\mathbf{u}$ 在零点有一个由凸对称集构成的邻域基。我们的假设还表明，对 $u, x \in X$ 和 $t \in \mathbb{R}$，映射
$$(v, z) \mapsto (u + v, x + z) \quad \text{和} \quad (t, z) \mapsto (t, x + tz)$$
分别是空间 $(X, \mathbf{u}) \times (X, \mathbf{u})$ 和 $\mathbb{R} \times (X, \mathbf{u})$ 的满同胚。因此，只需证明加法 $(x, y) \mapsto x + y$ 在 $(0, 0)$ 处连续，且对每个 $t \in \mathbb{R}$，数乘 $(t, x) \mapsto tx$ 在 $(t, 0)$ 处连续。选取零点的凸对称邻域 $U \subset X$。由于 $\frac{1}{2} U + \frac{1}{2} U \subset U$，加法在 $(0, 0)$ 处的连续性随之成立。接下来选取 $t \in \mathbb{R}$。若 $|t| < 1/2$，则对所有 $z \in U$ 和 $|s - t| < 1/2$，有 $sz \in U$，因为 $|s| < 1$。若 $|t| \geq 1$，则对所有 $z \in \frac{1}{2|t|} U$ 和 $|s - t| < |t|$，有 $sz \in U$，因为 $|s| < 2|t|$。
这证明了数乘在 $(t, 0)$ 处的连续性。$\square$

**定义 10.3.2.** 局部凸空间 $X$ 中的 *局部化序列* $^{2}$ 是由 **紧** 凸集构成的递增序列 $\{C_k\}$，使得 $0 \in C_1$，并且对每个 $k \in \mathbb{N}$、$t \in \mathbb{R}$ 和 $x \in X$，存在 $k(t, x) \in \mathbb{N}$，使得
$$x + tC_k \subset C_{k(t, x)}.$$

注意 $X = \bigcup_{k=1}^{\infty} C_k$，因为对每个 $x \in X$ 有 $x \in C_{1(x)}$，且 $(X, \mathbf{u})$ 是正则空间 [64, 定理 1.11]。根据命题 10.2.1，局部凸空间 $(X, \mathbf{u})$ 中的每个局部化序列 $\mathbf{C}$ 都定义一个局部化拓扑 $\mathbf{u}_{\mathbf{C}}$。

**定理 10.3.3.** 若 $\mathbf{C} = \{C_k\}$ 是局部凸空间 $(X, \mathbf{u})$ 中的局部化序列，则

-   (1) $\mathbf{u}_{\mathbf{C}}$ 是局部凸的且序列完备，
-   (2) $E \subset X$ 是 $\mathbf{u}_{\mathbf{C}}$ 有界的，当且仅当 $E$ 包含于某个 $C_k$。

$^{2}$“局部化拓扑”和“局部化序列”这两个术语由 T. De Pauw 在 [24] 中引入。

**证明.** 设 $x \in X$ 且 $t \in \mathbb R$。由命题 10.2.1，(ii)，
$$
\tau_x : z \mapsto x+z \quad \text{和} \quad \mu_t : z \mapsto tz
$$
是 $(X,\mathfrak U)$ 的连续映射，因为对 $k=1,2,\ldots$ 有 $\tau_x(C_k) \subset C_{k(1,x)}$ 和 $\mu_t(C_k) \subset C_{k(t,0)}$。根据引理 10.3.1，我们通过证明 $\mathfrak U$ 在零点有一个由凸集构成的邻域基，来证明 $\mathfrak U$ 是局部凸拓扑。为此，选取包含零点的 $U \in \mathfrak U$。利用命题 10.2.1，(1)，找到 $U_k \in \mathfrak U$，使得对 $k=1,2,\ldots$ 有 $C_k \cap U = C_k \cap U_k$，并注意每个 $U_k$ 都包含零点。存在凸集 $V_0 \in \mathfrak U$，使得 $0 \in V_0$ 且 $\operatorname{cl}_{\mathfrak U} V_0 \subset U_1$。由于 $C_1 \cap \operatorname{cl}_{\mathfrak U} V_0$ 是紧凸集，且
$$
C_1 \cap \operatorname{cl}_{\mathfrak U} V_0 \subset C_1 \cap U_1 = C_1 \cap U \subset C_2 \cap U = C_2 \cap U_2 \subset U_2,
$$
存在凸集 $V_1 \in \mathfrak U$，使得 $C_1 \cap \operatorname{cl}_{\mathfrak U} V_0 \subset V_1$ 且 $\operatorname{cl}_{\mathfrak U} V_1 \subset U_2$；参见 [64, 定理 1.10]。递归地，我们定义凸集 $V_k \in \mathfrak U$，使得对每个 $k \in \mathbb N$ 有 $C_k \cap \operatorname{cl}_{\mathfrak U} V_{k-1} \subset V_k$ 且 $\operatorname{cl}_{\mathfrak U} V_{k-1} \subset U_k$。特别地，我们有 $C_k \cap V_{k-1} \subset V_k \subset U_{k+1}$，从而
$$
C_k \cap V_{k-1} \subset C_{k+1} \cap V_k \subset C_{k+1} \cap U_{k+1} = C_{k+1} \cap U \subset U.
$$
由于 $0 \in C_1 \cap V_0$，并集 $V = \bigcup_{k=1}^\infty (C_k \cap V_{k-1})$ 是 $U$ 中包含零点的凸子集。此外 $V \in \mathfrak U$，因为对 $j=1,2,\ldots$ 有 $C_j \cap V = C_j \cap \bigcup_{k=j}^\infty V_k$。

设 $E \subset X$ 是 $\mathfrak U$ 有界的。为导出矛盾，假设 $E$ 不包含于任何 $C_k$。由定义 10.3.2 可知，存在 $\mathbb N$ 中的递增序列 $\{j_k\}$，使得对每个 $k \in \mathbb N$ 有 $kC_k \subset C_{j_k}$。由我们的假设，$E$ 包含序列 $\{x_k\}$，使得 $x_k \notin C_{j_k}$，或者等价地，对所有 $k \in \mathbb N$ 有 $x_k/k \notin C_k$。由于 $E$ 是 $\mathfrak U$ 有界的，序列 $\{x_k/k\}$ 在 $(X,\mathfrak U)$ 中收敛到零，这与命题 10.2.2，(1) 矛盾。由于每个 $C_k$ 都是紧的，反过来是显然的。

由于拓扑线性空间中的每个柯西序列都是有界的，由上一段可知，$(X,\mathfrak U)$ 中的柯西序列 $\{x_j\}$ 是某个 $C_k$ 中的序列。由紧性，$\{x_j\}$ 有一个 $\mathfrak U$ 收敛子列，且由于它是柯西的，它本身 $\mathfrak U$ 收敛。因此由命题 10.2.2，(1)，$\{x_j\}$ 在 $(X,\mathfrak U)$ 中收敛。$\square$

例 10.3.4. 记 $\mathbb R^\infty$ 为 $\mathbb R$ 中所有序列 $\{x_i\}$ 构成的线性空间，其中除了有限多个 $i$ 外 $x_i=0$。给定 $\mathbb R^\infty$ 中的 $x=\{x_i\}$ 和 $y=\{y_i\}$，令 $x\cdot y = \sum_{i=1}^\infty x_i y_i$，并赋予 $\mathbb R^\infty$ 由范数 $|x| := \sqrt{x\cdot x}$ 诱导的局部凸拓扑 $\mathfrak U$。通过嵌入
$$
(x_1,\ldots,x_k) \mapsto (x_1,\ldots,x_k,0,0,\ldots) : \mathbb R^k \to \mathbb R^\infty,
$$
我们将 $\mathbb R^k$ 与 $\mathbb R^\infty$ 的子空间等同，仍记为 $\mathbb R^k$。显然，集合 $C_k := \{x \in \mathbb R^\infty : |x| \le k\}$，$k=1,2,\ldots$，构成 $(\mathbb R^\infty,\mathfrak U)$ 中的局部化序列 $\mathfrak C := \{C_k\}$。根据命题 10.2.2，(2)，空间 $(X,\mathfrak U)$

## 10.4. 对偶性

设 \(X^* = (X, \mathcal{U})^*\) 是局部凸空间 \((X, \mathcal{U})\) 的对偶空间。每个 \(x \in X\) 定义一个线性泛函

$$f_x: x^* \mapsto \langle x^*, x \rangle: X^* \to \mathbb{R}$$

显然，在第 1.2 节末尾定义的弱*拓扑 \(\mathcal{W}^*\) 是 \(X^*\) 中最小局部凸拓扑，使得泛函

$$f_x: (X^*, \mathcal{W}^*) \to \mathbb{R}$$

对每个 \(x \in X\) 都连续。由 [64, 定理 3.10 和第 3.14 节] 可知，每个连续线性泛函 \(f: (X^*, \mathcal{W}^*) \to \mathbb{R}\) 都具有 \(f = f_x\) 的形式，其中某个 \(x \in X\)。因此

$$\mathfrak{E}: x \mapsto f_x: X \to (X^*, \mathcal{W}^*)^*$$

是一个满射线性映射，称为*求值映射*。哈恩-巴拿赫定理表明 \(\mathfrak{E}\) 也是单射 [64, 定理 3.4 (b)]。

若 \(\mathcal{V}\) 是 \(X^*\) 中比 \(\mathcal{W}^*\) 更大的局部凸拓扑，则 \((X^*, \mathcal{W}^*)^* \subset (X^*, \mathcal{V})^*\)。在这种情况下，求值映射

$$\mathfrak{E}: X \to (X^*, \mathcal{V})^*$$

仍然有定义且是单射，但可能不是满射。下面不加证明地陈述的麦基-阿伦斯定理 [27, 定理 8.3.2] 描述了 \(X^*\) 中所有满足 \((X^*, \mathcal{V})^* = (X^*, \mathcal{W}^*)^*\) 的拓扑 \(\mathcal{V}\)，等价地，描述了所有使得求值映射 \(\mathfrak{E}: X \to (X^*, \mathcal{V})^*\) 是单射的拓扑 \(\mathcal{V}\)。

在 \(X\) 中，使 \((X, \mathcal{U})^*\) 中所有线性泛函仍然连续的*最小*局部凸拓扑称为 \(X\) 中的*弱拓扑*，记为 \(\mathcal{W}\)。换句话说，\(\mathcal{W}\) 是 \(X\) 中最小局部凸拓扑，使得 \((X, \mathcal{W})^* = (X, \mathcal{U})^*\)。若集合 \(E \subset X\) 在 \((X, \mathcal{W})\) 中是紧的，则称 \(E\) 是*弱紧*的。为强调起见，\((X, \mathcal{U})\) 的紧子集有时称为*原紧*集。

**定理 10.4.1（麦基-阿伦斯）。** 设 \((X, \mathcal{U})\) 是局部凸空间，设 \(\mathcal{W}\) 是 \(X\) 中的弱拓扑，并设 \(\mathcal{V}\) 是对偶空间 \(X^* = (X, \mathcal{U})^*\) 中的局部凸拓扑。求值映射

$$\mathfrak{E}: X \to (X^*, \mathcal{V})^*$$

是双射当且仅当存在一个由 \(X\) 的弱紧子集组成的族 \(\mathcal{C}\)，使得 \(\mathcal{V}\) 由半范数

$$\|x^*\|_C := \sup\{|\langle x^*, x\rangle| : x \in C\}$$

定义，其中 \(x^* \in X^*\) 且 \(C \in \mathcal{C}\)。

对于局部凸空间 \((X, \mathcal{U})\)，\((X, \mathcal{U})^*\) 中的强拓扑 \(\mathfrak{S}^*\) 在第 1.2 节末尾定义。它可描述为在 \((X, \mathcal{U})\) 的每个有界子集上一致收敛的拓扑。

**推论 10.4.2。** 设 \(\mathcal{C} = \{C_k\}\) 是局部凸空间 \((X, \mathcal{U})\) 中的局部化序列，并设 \(\mathcal{U}_{\mathcal{C}}\) 是 \(\mathcal{U}\) 由 \(\mathcal{C}\) 的局部化。若 \(X^* = (X, \mathcal{U}_{\mathcal{C}})^*\)，则求值映射 \(\mathfrak{E} : X \to (X^*, \mathfrak{S}^*)^*\) 是双射。

**证明。** 根据定理 10.3.3 (2)，\((X, \mathcal{U}_{\mathcal{C}})\) 的每个有界子集都包含于某个 \(C_k\) 中。因此 \(X^*\) 中的强拓扑 \(\mathfrak{S}^*\) 由半范数

$$\|x^*\|_{C_k} = \sup\{|\langle x^*, x\rangle| : x \in C_k\}$$

定义，其中 \(x^* \in X^*\) 且 \(k = 1,2,\ldots\)。由于每个 \(C_k\) 是原紧的，因此它是弱紧的。该推论由麦基-阿伦斯定理得出。事实上，强拓扑 \(\mathfrak{S}^*\) 是 \(X^*\) 中的*阿伦斯拓扑*；参见 [27, 第 8.3.3 节]。 \(\square\)

用布尔巴基的术语，推论 10.4.2 表明空间 \((X, \mathcal{U}_{\mathcal{C}})\) 是*半自反*的 [9, 第 87 页]。

## 10.5. 空间 \(BV_c(\Omega)\)

我们假设 \(\Omega \subset \mathbb{R}^n\) 是一个固定的开集，并令

$$BV_c(\Omega) := \{f \in BV(\mathbb{R}^n) : \operatorname{spt} f \subset \Omega\}.$$

**注记 10.5.1。** 由于 \(BV(\mathbb{R}^n)\) 的元素是等价类，只有结合约定 1.3.2，\(BV_c(\Omega)\) 的定义才有意义；根据该约定，我们假设对每个 \(f \in BV(\Omega)\)，

$$\operatorname{spt} f = \operatorname{ess\,spt} f.$$

我们将 \(BV_c(\Omega)\) 中的原拓扑 \(\mathfrak{U}\) 定义为 \(L^1\) 范数 \(\|\cdot\|_{L^1(\Omega)}\) 给出的度量拓扑。选取开集 \(\Omega_k \Subset \Omega_{k+1}\)，使得 \(\Omega = \bigcup_{k=1}^\infty \Omega_k\)。利用定理 5.5.12，注意到

$$BV_k := \{g \in BV_c(\Omega) : \operatorname{spt} g \subset \operatorname{cl}\Omega_k \text{ 且 } \|Dg\|(\Omega) \le k\}$$

是赋范空间 \((BV_c(\Omega), \|\cdot\|_{L^1(\Omega)})\) 的紧子集。因此 \(\{BV_k\}\) 是一个局部化序列。在本书余下部分，我们用 \(\mathcal{T}\) 表示局部化拓扑 \(\mathfrak{U}_{(BV_k)}\)。若 \(X \subset BV_c(\Omega)\) 且不会发生混淆，我们写 \((X,\mathcal{T})\) 而不是繁琐的 \((X,\mathcal{T}\llcorner X)\)。

令 \(\mathcal{D}_k = BV_k \cap \mathcal{D}(\Omega)\)，我们在 \(\mathcal{D}(\Omega)\) 中有两个拓扑：

$$\mathcal{T} := \mathcal{T}\llcorner \mathcal{D}(\Omega) \quad \text{且} \quad \tilde{\mathcal{T}} := [\mathfrak{U}\llcorner \mathcal{D}(\Omega)]_{\{\mathcal{D}_k\}}.$$

包含关系 \(\mathcal{T}\llcorner \mathcal{D}(\Omega) \subset \tilde{\mathcal{T}}\) 可能是真包含，且拓扑 \(\tilde{\mathcal{T}}\) 可能不是局部凸的。根据命题 10.2.2 (2)，等式 \(\mathcal{T}\llcorner \mathcal{D}(\Omega) = \tilde{\mathcal{T}}\) 成立的必要条件是 \(\mathcal{T}\llcorner \mathcal{D}(\Omega)\) 是序列拓扑。容易看出该条件也是充分的。它是否成立尚不清楚。

**命题 10.5.2。** 线性泛函 \(F : \mathcal{D}(\Omega) \to \mathbb{R}\) 是电荷当且仅当它关于 \(\mathcal{T}\) 连续。

**证明。** 假设 \(F\) 是电荷。固定 \(k \in \mathbb{N}\) 并选取 \(\varepsilon > 0\)。根据定义 10.1.2，存在 \(\theta > 0\)，使得对每个 \(\varphi \in \mathcal{D}_{2k}\)，有 \(F(\varphi) \le \varepsilon\|\varphi\|_{L^1(\Omega_k)} + 2\varepsilon k\)。若 \(\varphi, \psi \in \mathcal{D}_k\) 且 \(\|\varphi - \psi\|_{L^1(\Omega_k)} < \varepsilon\)，则 \(\varphi - \psi \in \mathcal{D}_{2k}\)，且

$$F(\varphi) - F(\psi) = F(\varphi - \psi) \le (\theta + 2k)\varepsilon.$$

因此 \(F \llcorner \mathcal{D}_k\) 关于 \(\mathfrak{U}\) 一致连续。根据引理 5.5.6，空间 \((BV_k, \mathfrak{U})\) 是 \((\mathcal{D}_k, \mathfrak{U})\) 的完备化。我们推出 \(F\) 有唯一的 \(\mathfrak{U}\) 连续延拓到 \(BV_k\)。由于这对每个 \(k \in \mathbb{N}\) 都成立，泛函 \(F\) 有到 \(BV_c(\Omega)\) 的延拓，且根据命题 10.2.1 (ii)，该延拓关于 \(\mathcal{T}\) 连续。特别地，\(F\) 关于 \(\mathcal{T}\) 连续。

反之，假设 \(F\) 关于 \(\mathcal{T}\) 连续，从而根据命题 10.2.1 (3)，它也关于 \(\tilde{\mathcal{T}}\) 连续。选取 \(\varepsilon > 0\) 和开集 \(U \Subset \Omega\)。取 \(k \in \mathbb{N}\) 使得 \(U \subset \Omega_k\)。由于 \(F\) 在 \(\mathcal{D}_k\) 上关于 \(\mathfrak{U}\) 连续，存在 \(\eta > 0\)，使得对每个满足 \(\|D\psi\|_{L^1(U;\mathbb{R}^n)} \le 1\) 和 \(\|\psi\|_{L^1(U)} \le \eta\) 的 \(\psi \in \mathcal{D}(U)\)，有 \(F(\psi) \le \varepsilon\)。现在令 \(\theta := \varepsilon/\eta\)，并选取 \(\varphi \in \mathcal{D}(U)\) 使得 \(\|D\varphi\|_{L^1(U;\mathbb{R}^n)} = 1\)。令 \(c := \|\varphi\|_{L^1(U)}\)，我们区分两种情形。

- (i) 若 \(c \le \eta\)，则 \(F(\varphi) \le \varepsilon = \varepsilon\|D\varphi\|_{L^1(U;\mathbb{R}^n)}\)。
- (ii) 若 \(c > \eta\)，令 \(\psi := (\eta/c)\varphi\)。由于 \(\|\psi\|_{L^1(U)} = \eta\) 且
  $$\|D\psi\|_{L^1(U;\mathbb{R}^n)} = (\eta/c)\|D\varphi\|_{L^1(U;\mathbb{R}^n)} = \eta/c < 1,$$
  我们得到 \(F(\psi) \le \varepsilon = \eta\theta\)，从而
  $$F(\varphi) = (c/\eta)F(\psi) \le c\theta = \theta\|\varphi\|_{L^1(U)}.$$





无论哪种情况，不等式

$$F(\varphi) \leq \theta \|\varphi\|_{L^1(U)} + \varepsilon \|D\varphi\|_{L^1(U;\mathbb{R}^n)} \qquad (*)$$

都成立，只剩下去除假设 $\|D\varphi\|_{L^1(U;\mathbb{R}^n)} = 1$ 的问题。假设 $b = \|D\varphi\|_{L^1(U;\mathbb{R}^n)} > 0$，则不等式 $(*)$ 对 $\varphi/b$ 成立，从而对 $\varphi$ 也成立。如果 $\|D\varphi\|_{L^1(U;\mathbb{R}^n)} = 0$，则 $\varphi = 0$，且 $(*)$ 成立，因为对于 $U$ 的每个连通分量 $V$，$\mathrm{spt}\,\varphi \subset U$ 意味着 $V \setminus \mathrm{spt}\,\varphi \neq \varnothing$。$\square$

### **命题 10.5.3.** 空间 $(BV_c(\Omega), \mathcal{F})$ 是空间 $(\mathcal{D}(\Omega), \mathcal{F})$ 的序列完备化。

**证明。** 引理 5.5.6 表明 $(BV_c(\Omega), \mathcal{F})$ 是 $\mathcal{D}(\Omega)$ 的序列闭包。由于根据定理 10.3.3，$(BV_c(\Omega), \mathcal{F})$ 是一个序列完备空间，命题得证。$\square$

### **命题 10.5.4.** 每个 $F \in CH(\Omega)$ 都有唯一的 $\mathcal{F}$ 连续延拓

$$\widetilde{F} : BV_c(\Omega) \to \mathbb{R},$$

且该延拓是线性的。给定开集 $U \subset \Omega$ 和 $\varepsilon > 0$，存在 $\theta > 0$，使得

$$\widetilde{F}(g) \leq \theta \|g\|_{L^1(U)} + \varepsilon \|Dg\|(U) \qquad (10.5.1)$$

对每个 $g \in BV_c(U)$ 成立。此外，对每个开集 $U \subset \Omega$，

$$\|\widetilde{F}\|_U = \sup\{ \widetilde{F}(g) : g \in BV_c(U) \text{ 且 } \|Dg\|(U) \leq 1 \}. \qquad (10.5.2)$$

如果 $F_v$ 是 $v \in C(\Omega;\mathbb{R}^n)$ 的分布散度，则

$$\widetilde{F}_v(g) = -\int_\Omega v \cdot d(Dg) \qquad (10.5.3)$$

对每个 $g \in BV_c(\Omega)$ 成立。

**证明。** 设 $F \in CH(\Omega)$。第一个结论是命题 10.5.3 和 10.5.2 的直接推论。$\widetilde{F}$ 的线性性由 $F$ 的线性性和 $\widetilde{F}$ 的连续性得出。接下来固定开集 $U \subset \Omega$ 和 $g \in BV_c(U)$。由引理 5.5.6，存在 $\mathcal{D}(U)$ 中的序列 $\{\varphi_j\}$ 使得

$$\lim \|\varphi_j - g\|_{L^1(U)} = 0 \quad \text{且} \quad \sup \|D\varphi_j\|_{L^1(U;\mathbb{R}^n)} \leq \|Dg\|(U).$$

选取 $\varepsilon > 0$，并找到 $\theta > 0$ 使得对于 $j = 1,2,\ldots$，

$$F(\varphi_j) \leq \theta \|\varphi_j\|_{L^1(U)} + \varepsilon \|D\varphi_j\|_{L^1(U;\mathbb{R}^n)}.$$

由于 $\{\varphi_j\}$ 在 $(BV_c(\Omega), \mathcal{F})$ 中收敛到 $g$，我们得到

$$\widetilde{F}(g) = \lim F(\varphi_k) \leq \theta \|g\|_{L^1(U)} + \varepsilon \|Dg\|(U), \qquad (*)$$

$$\widetilde{F}(g) = \lim F(\varphi_k) \leq \|F\|_U \|D\varphi_k\|_{L^1(U;\mathbb{R}^n)} \leq \|F\|_U \|Dg\|(U). \qquad (**)$$

现在 $(*)$ 即为不等式 (10.5.1)，而 $(**)$ 意味着

$$\sup\{ \widetilde{F}(g) : g \in BV_c(U) \text{ 且 } \|Dg\|(U) \leq 1 \} \leq \|F\|_U.$$

由于反向不等式是显然的，等式 (10.5.2) 得证。最后，命题 5.5.4 给出在 $\Omega$ 中 w-lim $F_{v}(\varphi_{k}) = Dg$。由于存在 $w \in C_{c}(\Omega; \mathbb{R}^{n})$ 使得 $w \upharpoonright U = v \upharpoonright U$，我们得出

$$\tilde{F}_{v}(g) = \lim F_{v}(\varphi_{k}) = -\lim \int_{\Omega} v \cdot D\varphi_{k} = -\int_{\Omega} v \cdot d(Dg). \qquad \Box$$

鉴于命题 10.5.4，在整个讨论中我们假设所有荷都是定义在 $(BV_{c}(\Omega), \mathcal{F})$ 上的连续线性泛函。相应地，我们将 $F$ 与 $\tilde{F}$ 等同起来，并都记作 $F$。

### **定理 10.5.5.** *存在等式*

$CH(\Omega) = (\mathcal{D}(\Omega), \mathcal{F})^{*} = (BV_{c}(\Omega), \mathcal{F})^{*},$

*且求值映射 $\mathfrak{E}: BV_{c}(\Omega) \to CH(\Omega)^{*}$，定义为*

$\langle \mathfrak{E}(g), F\rangle = \langle F, g\rangle$ (10.5.4)

*其中 $g \in BV_{c}(\Omega)$ 且 $F \in CH(\Omega)$，该映射是线性的且双射的。*

**证明。** 等式由命题 10.5.2 和 10.5.4 得出。注意对于每个 $F \in CH(\Omega)$ 和 $k=2,3,\ldots$，

$\frac{1}{k}\sup\{\langle F, g\rangle: g \in BV_{k-1}\} \le \|F\|_{\Omega_{k}} \le \frac{1}{k}\sup\{\langle F, g\rangle: g \in BV_{k}\}.$

结合定理 10.3.3 中的 (2) 可知，$CH(\Omega)$ 中由半范数 (10.1.1) 定义的拓扑是强拓扑 $\mathcal{S}^{*}$；参见第 1.2 节。定理由推论 10.4.2 得出。$\Box$

## 10.6. 流

固定开集 $\Omega \subset \mathbb{R}^{n}$，并令

$\mathfrak{BV}_{v}(\Omega) := \{E \subset \Omega: \chi_{E} \in BV_{c}(\Omega)\}.$

注意对于 $\Omega = \mathbb{R}^{n}$，族 $\mathfrak{BV}_{v}(\Omega)$ 与第 6.7 节中定义的族 $\mathfrak{BV}_{v}(\mathbb{R}^{n})$ 重合。通过单射 $E \mapsto \chi_{E}: \mathfrak{BV}_{v}(\Omega) \to BV_{c}(\Omega)$，我们将 $\mathfrak{BV}_{v}(\Omega)$ 视为 $(BV_{c}(\Omega), \mathcal{F})$ 的闭子集，其中 $\mathcal{F}$ 是 **第 10.5 节** 中定义的局部化拓扑。由命题 6.7.3 可知，$(\mathfrak{BV}_{v}(\Omega), \mathcal{F})$ 是 $(\mathcal{DF}(\Omega), \mathcal{T})$ 的序列完备化。

设 $v \in C(\Omega; \mathbb{R}^{n})$。$v$ 的通量是加性函数

$\phi_{v}: A \mapsto \int_{A} v \cdot \nu_{A}d\mathcal{H}^{n-1}: \mathcal{DF}(\Omega) \to \mathbb{R}$

在 2.1 节中引入。如果 $F_{v}$ 是 $v$ 的分布散度，则

$\phi_{v}(A) = F_{v}(\chi_{A})$

根据命题 10.5.4，对每个 $A \in \mathcal{DF}(\Omega)$ 成立。因此给定开集 $U \subset \Omega$ 和 $\varepsilon > 0$，存在 $\theta > 0$ 使得对每个 $A \in \mathcal{DF}(\Omega)$，

$|\phi_{v}(A)| \le \theta |A| + \varepsilon \mathbf{P}(A).$

这启发了一个类似于荷（定义 10.1.2）的定义。

### **定义 10.6.1.** 如果给定开集 $U \Subset \Omega$ 和 $\varepsilon > 0$，存在 $\theta > 0$ 使得对每个 $A \in \mathcal{D}\mathfrak{F}(\Omega)$，

$|\phi(A)| \leq \theta |A| + \varepsilon \mathbf{P}(A).$

则加性函数 $\phi : \mathcal{D}\mathfrak{F}(\Omega) \to \mathbb{R}$ 称为 $\Omega$ 中的*流*。

### **命题 10.6.2.** *每个流 $\phi : \mathcal{D}\mathfrak{F}(\Omega) \to \mathbb{R}$ 都是 $\mathcal{T}$ 连续的，并且有唯一的连续延拓 $\tilde{\phi} : (\mathbf{BV}_{*}(\Omega), \mathcal{T}) \to \mathbb{R}$。该延拓关于不重叠的集合是加性的。此外，给定开集 $U \Subset \Omega$ 和 $\varepsilon > 0$，存在 $\theta > 0$ 使得对每个 $E \in \mathbf{BV}_{*}(U)$，*

$|\tilde{\phi}(E)| \leq \theta |E| + \varepsilon \mathbf{P}(E). \tag{10.6.1}$

*证明。* 证明 $\phi$ 的 $\mathcal{T}$ 连续性与证明荷的 $\mathcal{T}$ 连续性相似；参见命题 10.5.2 的证明。由于 $(\mathbf{BV}_{*}(\Omega), \mathcal{T})$ 是 $(\mathcal{D}\mathfrak{F}(\Omega), \mathcal{T})$ 的序列完备化，连续延拓 $\tilde{\phi} : (\mathbf{BV}_{*}(\Omega), \mathcal{T}) \to \mathbb{R}$ 的存在性和唯一性是显而易见的。$\tilde{\phi}$ 加性的证明与命题 2.4.3 相同。选取开集 $U \Subset \Omega$ 和 $\varepsilon > 0$。给定 $E \in \mathbf{BV}_{*}(U)$，命题 6.7.3 表明存在常数 $\gamma = \gamma(n) > 0$ 和 $\mathcal{D}\mathfrak{F}(U)$ 中的序列 $\{A_k\}$ 使得

$\sup \mathbf{P}(A_k) \leq \gamma \mathbf{P}(E) \quad \text{且} \quad \lim |E \triangle A_k| = 0.$

根据定义 10.6.1，对应于 $U$ 和 $\varepsilon/\gamma$ 找到 $\theta > 0$。那么

$|\tilde{\phi}(E)| = |\lim \phi(A_k)| \leq \theta \lim |A_k| + \frac{\varepsilon}{\gamma} \lim \sup \mathbf{P}(A_k) \leq \varepsilon |E| + \varepsilon \mathbf{P}(E). \quad \Box$

鉴于命题 10.6.2，我们假设所有流都定义在 $\mathbf{BV}_{*}(\Omega)$ 上，并将 $\phi$ 与 $\tilde{\phi}$ 等同起来。显然，每个荷 $F$ 定义一个流 $\phi = F \restriction \mathbf{BV}_{*}(\Omega)$。反之亦然；在略有不同的背景下，以下定理在 [51, 第 4.1 节] 中证明。

### **定理 10.6.3.** *设 $\phi : \mathbf{BV}_{*}(\Omega) \to \mathbb{R}$ 是一个流。则由*

$F(g) := \int_{0}^{\infty} \phi(\{g > t\}) \, dt - \int_{0}^{\infty} \phi(\{g < -t\}) \, dt$

*对每个 $g \in BV_c(\Omega)$ 定义的 $F : BV_c(\Omega) \to \mathbb{R}$ 是一个荷，且 $F \restriction \mathbf{BV}_{*}(\Omega) = \phi$。此外，如果 $G : BV_c(\Omega) \to \mathbb{R}$ 是一个荷使得 $G \restriction \mathbf{BV}_{*}(\Omega) = \phi$，则 $G = F$。*

按照我们的约定，每个流都是定义在 $\mathbf{BV}_{*}(\Omega)$ 上的 $\mathcal{T}$ 连续加性函数。下一个例子表明逆命题不成立。

### **例 10.6.4.** 令 $v(x) = x/|x|$ 当 $x \in \mathbb{R}^{2} - \{0\}$，且 $v(0) = 0$。由于 $v$ 是可容许的且 $\operatorname{div} v \in L^{1}_{\operatorname{loc}}(\mathbb{R}^{2})$，命题 7.4.3 意味着

$\int_{A} \operatorname{div} v(x) \, dx = \int_{\partial_{*}A} v \cdot \nu_{A} \, d\mathcal{H}^{1}$

对每个 $A \in \mathbf{BV}_{*}(\mathbb{R}^{2})$ 成立。由于 Lebesgue 积分是绝对连续的，

$\phi := \int_{A} \operatorname{div} v(x) \, dx : (\mathbf{BV}_{*}(\mathbb{R}^{2}), \mathcal{T}) \to \mathbb{R}$

是一个加性的 $\mathcal{T}$ 连续函数。另一方面，对于 $B_k = B(0, 1/k)$ 我们计算得出

$\phi(B_k) = \int_{\partial B_k} v \cdot \nu_{B_k} \, d\mathcal{H}^{1} = \mathcal{P}(B_k).$

特别地 $\lim{|\phi(B_k)|/\mathcal{P}(B_k)} = 1$。为导出矛盾，假设 $\phi$ 是一个流。选取 $0 < \varepsilon < 1$，并令 $U = U(0, 2)$。存在 $\theta > 0$ 使得

$|\phi(B)| \leq \theta |B| + \varepsilon \mathbf{P}(B)$



对每个 $B \in \mathbf{BV}_c(U)$。由于 $\{B_k\}$ 是 $\mathbf{BV}_c(U)$ 中的序列，我们得到矛盾：

$$1 = \lim \frac{\phi(B_k)}{\mathbf{P}(B_k)} \leq \theta \lim \frac{|B_k|}{\mathbf{P}(B_k)} + \varepsilon = \varepsilon.$$

下面这个结果（在 [23, 第 6 节] 中证明）描述了定义在 $\mathbf{BV}_c(\Omega)$ 上的 $\mathcal{J}$-连续可加函数的结构。

**定理 10.6.5。** *每个连续可加函数 $F : (\mathbf{BV}_c(\Omega), \mathcal{T}) \to \mathbb{R}$ 都是一个流与一个绝对连续带符号测度之和。*

# 第 11 章

# 散度方程

对于有界向量场，进而对于连续向量场，我们刻画了作为其分布散度的分布。这些结果由 T. De Pauw 与作者合作得到 [23]，它们推广了 J. Bourgain 与 H. Brezis 早期工作 [10] 的部分内容。由于证明本质上涉及泛函分析，因此假定读者对局部凸空间的基本性质有一定了解。更专门的事实会给出精确参考文献，但通常不给出证明。

## 11.1. 背景

本章中，\(n \ge 2\)，\(\Omega \subset \mathbb{R}^n\) 是一个固定开集。我们一致地用 \(p\) 和 \(q\) 表示一对共轭的扩展实数，即假设 \(1 \le p \le \infty\)，\(1 \le q \le \infty\)，并定义 \(1/\infty := 0\)，还假设

\[
\frac{1}{p} + \frac{1}{q} = 1.
\]

\(1 \le p \le n\) 的 *Sobolev 共轭* 是扩展实数

\[
p^* := \begin{cases}
\frac{np}{n-p} & \text{若 } p < n,\\
\infty & \text{若 } p = n.
\end{cases}
\]

设 \(L \in \mathcal{D}'(\Omega)\) 为任意分布。我们希望找到 \(L^1_{\mathrm{loc}}(\Omega; \mathbb{R}^n)\) 中的向量场 \(v\)，它是 *散度方程的弱解*

\[
\operatorname{div} v = L.
\]

换言之，我们希望找到 \(v \in L^1_{\mathrm{loc}}(\Omega; \mathbb{R}^n)\)，其分布散度 \(F_v\) 等于 \(L\)；见例 3.1.2, (3)。根据 \(L\) 的不同，我们感兴趣的是找到满足某些正则性条件的 \(v\)，如有界性、连续性或两者兼有。

一个重要特例是 \(L = L_f\)，其中 \(f\) 是 \(L^p_{\mathrm{loc}}(\Omega)\) 中的函数；见例 3.1.2, (1)。通常，我们不写 \(\operatorname{div} v = L_f\)，而写

\[
\operatorname{div} v = f. \tag{11.1.1}
\]

在 $\Omega = \mathbb{R}^n$ 中通过令

$$v_1(\xi_1,\ldots,\xi_n) = \int_0^{\xi_1} f(t,\xi_2,\ldots,\xi_n)\,dt$$

和 $v = (v_1,0,\ldots,0)$ 来解方程 (11.1.1) 的朴素方法并不令人满意。它提供的正则解仅限于 $f$ 在变量 $\xi_2,\ldots,\xi_n$ 中的正则程度。利用 *Poisson 方程* 更有希望。由于 $\Delta = \operatorname{div} \circ D$，我们求 Poisson 方程

$$\Delta u = f$$

的弱解 $u : \Omega \to \mathbb{R}$，并令 $v := Du$。假设 $f \in L^p(\Omega)$ 具有紧支集，则 $Du$ 的正则性取决于 $p$ 与维数 $n$ 之间的关系。在许多成功应用中，我们引用两个强调指数 $p=n$ 临界性质的例子。

- (i) 若 $1 < p < n$，则 $Du \in L^{p^*}(\Omega; \mathbb{R}^n)$；见 [71, 第 8 章，第 4.2 节]。
- (ii) 若 $p > n$，则 $Du$ 连续 [45, 定理 10.2]。

若 $p=n$，则不能通过求解 Poisson 方程得到散度方程 (11.1.1) 的正则解。L. Nirenberg 的以下例子表明，当 $p=n$ 时，$Du$ 未必局部有界。

**例 11.1.1。**

$$u(x):=\begin{cases}\xi_1 |\log |x||^s \varphi(x) & \text{若 } x\neq 0,\\ 0 & \text{若 } x=0\end{cases}$$

其中 $0 < s < (n-1)/n$，且 $\varphi \in C_c^\infty(\mathbb{R}^n)$ 在 $0$ 的某个邻域内等于 $1$。直接计算表明，$Du$ 在 $0$ 附近无界。由于 $\Delta u$ 具有紧支集，且存在 $c>0$ 使得

$$|\Delta u(x)| \le \frac{c}{|x|} |\log |x||^{s-1}$$

对每个 $x \in \mathbb{R}^n$ 成立，可见 $f := \Delta u$ 属于 $L^n(\mathbb{R}^n)$。

尽管有 Nirenberg 的例子，Bourgain 与 Brezis 已证明方程 (11.1.1) 存在局部有界、实际上是连续的解 [10, 命题 1]。我们详细阐述他们的思路。

概括地说，我们求解散度方程的方法可描述如下。我们考虑空间 $X$ 等于 $L^p(\Omega; \mathbb{R}^n)$ 或 $C(\Omega; \mathbb{R}^n)$，并确定线性空间 $Y \subset \mathcal{D}'(\Omega)$，使得

$$v \mapsto F_v : L^1_{\mathrm{loc}}(\Omega) \to \mathcal{D}'(\Omega)$$

将 $X$ 映入 $Y$。然后，利用泛函分析，我们证明映射

$$v \mapsto F_v : X \to Y$$

是满射。不涉及 Poisson 方程，我们证明

- (i) 若 $f \in L^p(\Omega)$ 且 $1 < p \le n$，则方程 (11.1.1) 在 $L^{p^*}(\Omega;\mathbb{R}^n)$ 中有弱解；见下面的定理 11.2.3。
- (ii) 若 $f \in L^n_{\mathrm{loc}}(\Omega)$，则方程 (11.1.1) 在 $L^\infty(\Omega;\mathbb{R}^n)$ 中有连续弱解；见下面的定理 11.3.9。

## 11.2. $L^p(\Omega;\mathbb{R}^n)$ 中的解

若 $v \in L^q(\Omega;\mathbb{R}^n)$，则由 Hölder 不等式，

$$F_v(\varphi) = -\int_\Omega v \cdot D\varphi \le \|v\|_{L^q(\Omega;\mathbb{R}^n)}\|D\varphi\|_{L^p(\Omega;\mathbb{R}^n)} \tag{11.2.1}$$

对每个 $\varphi \in \mathcal{D}(\Omega)$ 成立。这提示我们定义

$$\|L\|_p := \sup\{ L(\varphi) : \varphi \in \mathcal{D}(\Omega) \text{且 } \|D\varphi\|_{L^p(\Omega;\mathbb{R}^n)} \le 1 \}$$

对每个 $L \in \mathcal{D}'(\Omega)$。注意 $\|\cdot\|_p$ 是线性空间

$$\mathcal{D}'_p(\Omega) := \{ L \in \mathcal{D}'(\Omega) : \|L\|_p < \infty \}$$

中的范数。

由于不等式 (11.2.1) 蕴含

$$\|F_v\|_p \le \|v\|_{L^q(\Omega;\mathbb{R}^n)} \tag{11.2.2}$$

对每个 $v \in L^q(\Omega;\mathbb{R}^n)$ 成立，因此存在连续线性映射

$$v \mapsto F_v : (L^q(\Omega;\mathbb{R}^n), \|\cdot\|_{L^q(\Omega;\mathbb{R}^n)}) \to (\mathcal{D}'_p(\Omega), \|\cdot\|_p).$$

**命题 11.2.1。** 设 $p < \infty$。映射

$$v \mapsto F_v : L^q(\Omega;\mathbb{R}^n) \to \mathcal{D}'_p(\Omega)$$

是满射。此外，给定 $L \in \mathcal{D}'_p(\Omega)$，存在 $v \in L^q(\Omega;\mathbb{R}^n)$ 使得 $F_v = L$ 且 $\|v\|_{L^q(\Omega;\mathbb{R}^n)} = \|L\|_p$。

**证明。** 令 $X = \{D\varphi : \varphi \in \mathcal{D}(\Omega)\}$。由于 $\varphi \in \mathcal{D}(\Omega)$ 的支集与 $\Omega$ 的每个连通分支不同，映射

$$D : \varphi \mapsto D\varphi : \mathcal{D}(\Omega) \to X$$

是双射。选取 $L \in \mathcal{D}'_p(\Omega)$，并定义线性泛函

$$G := L \circ D^{-1} : X \to \mathbb{R}.$$

若 $w \in X$，令 $\varphi = D^{-1}(w)$，并注意

$$G(w) = L(\varphi) \le \|L\|_p \|D\varphi\|_{L^p(\Omega;\mathbb{R}^n)} = \|L\|_p \|w\|_{L^p(\Omega;\mathbb{R}^n)}.$$

由 Hahn-Banach 定理，泛函 $G$ 可延拓为线性泛函 $\widetilde{G} : L^p(\Omega;\mathbb{R}^n) \to \mathbb{R}$，使得

$$\widetilde{G}(w) \le \|L\|_p \|w\|_{L^p(\Omega;\mathbb{R}^n)} \tag{*}$$

对每个 $w \in L^p(\Omega;\mathbb{R}^n)$ 成立。下图交换：

![](img/36b4c32b0578ddea9d7da17b31ad6c87_234_0.png)

由于 $p < \infty$，$L^p$ 空间的标准对偶性质 [63, 定理 6.16] 表明存在 $v \in L^q(\Omega;\mathbb{R}^n)$，使得

$$\tilde{G}(w) = -\int_\Omega v \cdot w$$

对每个 $w \in L^p(\Omega;\mathbb{R}^n)$ 成立；并且

$$\|v\|_{L^q(\Omega;\mathbb{R}^n)} = \sup\{\tilde{G}(w) : w \in L^p(\Omega;\mathbb{R}^n) \text{且 } \|w\|_{L^p(\Omega;\mathbb{R}^n)} \leq 1\};$$

特别地，由 $(*)$ 知 $\|v\|_{L^q(\Omega;\mathbb{R}^n)} \leq \|L\|_p$。若 $\varphi \in \mathcal{D}(\Omega)$，则

$$L(\varphi) = G(D\varphi) = \tilde{G}(D\varphi) = -\int_\Omega v \cdot D\varphi = F_v(\varphi).$$

我们得出 $L = F_v$，因此 $\|v\|_{L^q(\Omega;\mathbb{R}^n)} \leq \|F_v\|_p$。命题由不等式 (11.2.2) 得出。$\square$

**推论 11.2.2。** *设 $q > 1$。方程 $\mathrm{div}\, v = L$ 有弱解 $v \in L^q(\Omega;\mathbb{R}^n)$ 当且仅当 $L \in \mathcal{D}'_p(\Omega)$。此外，解 $v$ 可以选取使得 $\|v\|_{L^q(\Omega;\mathbb{R}^n)} = \|L\|_p$。*

为了将推论 11.2.2 应用于函数 $f \in L^p(\Omega)$ 的方程 $\mathrm{div}\, v = f$，我们需要 **Gagliardo-Nirenberg-Sobolev 不等式**。

**定理 11.2.3。** *设 $1 \leq r < n$。存在 $\kappa = \kappa(n, r) > 0$ 使得*

$$\|\varphi\|_{L^{r^*}(\Omega)} \leq \kappa\|D\varphi\|_{L^r(\Omega;\mathbb{R}^n)} \quad (\mathrm{GNS})$$

对每个 $\varphi \in \mathcal{D}(\Omega)$ 成立。

**证明。** 若 $r = 1$，不等式 (GNS) 就是定理 5.9.8 的 Sobolev 不等式。因此假设 $1 < r < n$，并求 $\beta = \beta(n, r) > 0$ 使得

$$\frac{r}{r-1} = \beta\left(\frac{r}{r-1} - \frac{n}{n-1}\right)$$

对 $|\varphi|^\beta$ 应用 Sobolev 和 Hölder 不等式，我们得到

$$\begin{align*}
\left(\int_\Omega (|\varphi|^\beta)^{\frac{n}{n-1}}\right)^{\frac{n-1}{n}} &\leq \gamma \int_\Omega D(|\varphi|^\beta) = \beta\gamma \int_\Omega |\varphi|^{\beta-1}|D\varphi| \\
&\leq \beta\gamma \left(\int_\Omega (|\varphi|^{\beta-1})^{\frac{r}{r-1}}\right)^{\frac{r-1}{r}} \left(\int_\Omega |D\varphi|^r\right)^{\frac{1}{r}}.
\end{align*}$$




直接计算可得 $\beta=r(n-1)/(n-r)$，因此

于是令 $\kappa=\beta \gamma$，前面的不等式化为

命题得证，因为

### **定理 11.2.4。**

*存在 $\kappa=\kappa(n, p)>0$，使得对每个 $f \in L^{p}(\Omega)$，$1<p \leq n$，方程 $\operatorname{div} v=f$ 具有弱解 $v \in L^{p^{*}}(\Omega ; \mathbb{R}^{n})$，并满足*

**证明。** 若 $p=n$，则 $p^{*}=\infty$。由 Hölder 不等式和 (GNS) 不等式，

对每个 $\varphi \in \mathcal{D}(\Omega)$；这里 $\kappa=\kappa(n, 1)$。于是 $\|L_{f}\|_{1} \leq \kappa\|f\|_{L^{p}(\Omega)}$，从而 $L_{f} \in \mathcal{D}^{\prime}(\Omega)$。根据推论 11.2.2，方程 $\operatorname{div} v=L_{f}$ 具有弱解 $v \in L^{\infty}(\Omega ; \mathbb{R}^{n})$，使得

若 $1<p<n$，则 $\frac{n}{n-1}<p^{*}<\infty$，且存在 $1<r<n$ 使得 $\frac{1}{r}+\frac{1}{p^{*}}=1$。直接计算表明 $\frac{1}{r}+\frac{1}{p}=1$。给定 $\varphi \in \mathcal{D}(\Omega)$，Hölder 不等式和 (GNS) 不等式给出

其中 $\kappa=\kappa(n, r)$。我们推出 $\|L_{f}\|_{r} \leq \kappa\|f\|_{L^{p}(\Omega)}$，从而 $L_{f}$ 属于 $\mathcal{D}_{r}^{\prime}(\Omega)$。推论 11.2.2 蕴含方程 $\operatorname{div} v=L_{f}$ 具有弱解 $v \in L^{p^{*}}(\Omega ; \mathbb{R}^{n})$，使得

与推论 11.2.2 不同，定理 11.2.4 的充分条件绝非必要条件。

### **例 11.2.5。**

*假设 $n=2$，并令 $\Omega_{a} :=(0, a)^{2}$，其中 $0<a<1$。对 $(\xi, \eta) \in \Omega_{a}$，定义 $f(\xi, \eta)=\xi^{-n}$。若 $1 \leq p \leq 1/a$，我们计算*

因此 $f \in L^{p}(\Omega_{a})$ 当且仅当 $1 \leq p < 1/a$。另一方面，

$$v : (\xi,\eta) \mapsto \begin{pmatrix} \frac{\xi^{1-a}}{1-\eta} \\ 0 \end{pmatrix} : \Omega_{a} \to \mathbb{R}^2$$

属于 $C^\infty(\Omega_{a};\mathbb{R}^2)$，且对每个 $x \in \Omega_{a}$ 有 $\operatorname{div} v(x) = f(x)$。特别地，对于不属于 $L^2(\Omega_{1/2})$ 的函数 $f$，$\operatorname{div} v = f$ 在 $L^\infty(\Omega_{1/2}; \mathbb{R}^2)$ 中具有弱解——这是定理 11.2.4 无法得到的事实。

## 11.3. 连续解

在下文中，我们将 $C(\Omega; \mathbb{R}^n)$ 赋予拓扑，使其成为 $L^\infty_{\text{loc}}(\Omega; \mathbb{R}^n)$ 的子空间。根据第 1.5 节，在此拓扑下 $C(\Omega; \mathbb{R}^n)$ 是 Fréchet 空间。$v \in C(\Omega; \mathbb{R}^n)$ 的分布散度记为 $F_v$；参见例 3.1.2，(3)。由 (10.1.2) 可知存在连续线性映射

$$\Gamma : v \mapsto F_v : C(\Omega; \mathbb{R}^n) \to \text{CH}(\Omega) \qquad (11.3.1)$$

我们将证明 $\Gamma$ 是满射。为此，我们首先证明 $\Gamma$ 的*值域*，即空间 $\big[ C(\Omega; \mathbb{R}^n) \big]$，在 $\text{CH}(\Omega)$ 中稠密。然后我们证明*伴随映射* $\Gamma^* : \text{CH}(\Omega)^* \to C(\Omega; \mathbb{R}^n)^*$ 的值域在 $C(\Omega; \mathbb{R}^n)^*$ 上的强拓扑 $\mathcal{S}^*$ 中是闭的，并由*闭值域定理*（下面的定理 11.3.5）推出 $\Gamma$ 的满射性。

### 引理 11.3.1。

线性空间 $\big[ C(\Omega; \mathbb{R}^n) \big]$ 在 $\text{CH}(\Omega)$ 中稠密。

**证明。** 选取 $\alpha \in \text{CH}(\Omega)^*$，使得对每个 $v \in C(\Omega; \mathbb{R}^n)$ 有 $\alpha(F_v) = 0$。利用定理 10.5.5，找到 $g \in B_{V_{2'}}(\Omega)$ 使得 $\mathcal{E}(g) = \alpha$。由等式 (10.5.4)，

$$0 = \langle \alpha, F_v \rangle = \langle \mathcal{E}(g), F_v \rangle = \langle F_v, g \rangle = - \int_{\Omega} v \cdot d(Dg)$$

对每个 $v \in C(\Omega; \mathbb{R}^n)$。由命题 5.3.11 可知 $Dg \equiv 0$。由于对 $\Omega$ 的每个连通分支 $U$ 都有 $|U - \operatorname{spt} g| > 0$，命题 5.5.9 表明 $g \equiv 0$；参见约定 1.3.2。因此 $\alpha = \mathcal{E}(g) = 0$，引理是 Hahn-Banach 定理 [64, 定理 3.5] 的推论。

设 $U \subset \mathbb{R}^n$ 为开集。$U$ 的*可容许子集*是紧集 $K \subset U$，使得 $U - K$ 的每个连通分支 $V$ 满足 $d(V) = \infty$ 或 $\partial V \cap \partial U \neq \emptyset$。注意，紧集 $K$ 是 $\mathbb{R}^n$ 的可容许子集当且仅当 $\mathbb{R}^n - K$ 连通。

### 引理 11.3.2。

设 $U \subset \mathbb{R}^n$ 为开集。每个紧集 $C \subset U$ 都包含在 $U$ 的某个可容许子集 $K$ 中。

**证明。** 记 $\mathcal{V}$ 为 $U-C$ 的所有满足 $\partial V\subset C$ 的有界连通分支 $V$ 的集合，记 $\mathcal{W}$ 为 $U-C$ 的所有其他连通分支的集合。对 $V\in \mathcal{V}$，

$$\operatorname{dist}(V,\partial U)=\operatorname{dist}(\partial V,\partial U)\ge \operatorname{dist}(C,\partial U)$$

且由于 $V$ 有界，也有 $d(V)=d(\partial V)\le d(C)$。因此

$$\operatorname{dist}\left(\bigcup \mathcal{V},\partial U\right)\ge \operatorname{dist}(C,\partial U)\quad\text{and}\quad d\left(\bigcup \mathcal{V}\right)\le 3d(C).$$

因此 $\bigcup \mathcal{V}$ 是 $U$ 的相对闭子集，其闭包包含在 $U$ 中。于是 $\bigcup \mathcal{V}$ 是紧集，$K=C\cup \bigcup \mathcal{V}$ 也是紧集。若 $W\in \mathcal{W}$ 有界，则 $\partial W$ 是 $\partial(U-C)=\partial U\cup \partial C$ 的子集，但不是 $C$ 的子集。因此每个 $W\in \mathcal{W}$ 要么无界，要么 $\partial W\cap \partial U\ne\emptyset$。由于 $\mathcal{W}$ 由 $U-K$ 的所有连通分支组成，我们得出 $K$ 是 $U$ 的可容许子集。$\square$

### *引理 11.3.3。*

设 $g\in BV(\Omega)$。若 $Dg$ 的支集包含在 $\Omega$ 的某个可容许子集中，则 $g$ 的支集也包含在某个可容许子集中。

**证明。** 假设 $\operatorname{spt} Dg$ 包含在 $\Omega$ 的可容许子集 $K$ 中。取 $\Omega-K$ 的一个连通分支 $V$。若 $V\subset S$，则 $d(V)<\infty$，而 $K$ 的定义导致矛盾：

$$\emptyset\ne \partial V\cap \partial\Omega\subset \operatorname{spt} Dg\subset \Omega.$$

因此 $V-\operatorname{spt} Dg$ 是非空开集，从而 $|V-\operatorname{spt} Dg|>0$。我们推出对几乎所有 $x\in V$ 有 $g(x)=0$，因为由命题 5.5.9，$g$ 在 $V$ 中几乎处处为常数。由于 $\Omega-K$ 只有可数多个连通分支，对几乎所有 $x\in \Omega-K$ 有 $g(x)=0$，引理由约定 1.3.2 得出；参见注 10.5.1。$\square$

### *引理 11.3.4。*

设 $\{g_i\}$ 是 $BV_c(\Omega)$ 中的序列，使得

$$\gamma(B):=\sup\left\{\left|\int_\Omega v\cdot d(Dg_i)\right|:v\in B\ \text{and}\ i=1,2,\ldots\right\}<\infty$$

对每个有界集 $B\subset C(\Omega;\mathbb{R}^n)$。则 $\sup_i\|Dg_i\|(\Omega)<\infty$，且存在紧集 $K\subset \Omega$ 包含每个 $g_i$ 的支集。

**证明。** 由于集合 $C=\{v\in C(\Omega;\mathbb{R}^n):\|v\|_{L^\infty(\Omega;\mathbb{R}^n)}\le 1\}$ 在 $C(\Omega;\mathbb{R}^n)$ 中有界，命题 5.2.3 和定理 5.5.1 表明对 $i=1,2,\ldots$，

$$\begin{aligned}
\|Dg_i\|(\Omega)
&=\sup\left\{\int_\Omega g_i\operatorname{div} v:v\in C\cap C_c^\infty(\Omega;\mathbb{R}^n)\right\}\\
&=\sup\left\{-\int_\Omega v\cdot d(Dg_i):v\in C\cap C_c^\infty(\Omega;\mathbb{R}^n)\right\}\\
&\le \sup\left\{\left|\int_\Omega v\cdot d(Dg_i)\right|:v\in C\right\}\le \gamma(C)<\infty.
\end{aligned}$$

接着找开集 $\Omega_i$ 使得 $\Omega_i \Subset \Omega_{i+1}$ 且 $\bigcup_{i=1}^{\infty} \Omega_i = \Omega$。由引理 11.3.2 和 11.3.3，只需证明存在某个 $j \in \mathbb{N}$，使得对每个 $i \in \mathbb{N}$ 都有 $\operatorname{spt} Dg_i \subset \Omega_j$。假设不然，递归构造 $\{g_i\}$ 和 $\{\Omega_i\}$ 的子列，仍记为 $\{g_i\}$ 和 $\{\Omega_i\}$，使得 $(\Omega_{i+1} - \operatorname{cl}\Omega_i) \cap \operatorname{spt} Dg_i \ne \emptyset$。存在 $v_i \in C(\Omega; \mathbb{R}^n)$ 使得 $\|v_i\|_{L^\infty(\Omega_{i+1} \setminus \Omega_i)} \le 1$，$\operatorname{spt} v_i \subset \Omega_{i+1} - \operatorname{cl}\Omega_i$，且 $a_i = |\int_{\Omega_i} v_i \cdot d(Dg_i)| > 0$。令 $b_i := \max\{a_i^{-1}, \ldots, a_1^{-1}\}$，并注意

$$B := \{v \in C(\Omega; \mathbb{R}^n) : \|v\|_{L^\infty(\Omega_{i+1}\setminus\Omega_i)} \le i b_i \text{ for } i = 1,2,\ldots\}$$

是 $C(\Omega; \mathbb{R}^n)$ 的有界子集，且包含所有 $w_i = (i b_i)v_i$；参见第 1.2 节。另一方面，

$$\gamma(B) \ge \left|\int_{\Omega_i} w_i \cdot d(Dg_i)\right| = i b_i \left|\int_{\Omega_i} v_i \cdot d(Dg_i)\right| \ge i$$

对 $i = 1,2,\ldots$，这与我们的假设矛盾。$\square$

设 $X$ 和 $Y^*$ 分别为局部凸空间 $X$ 和 $Y$ 的对偶。若 $\Phi : X \to Y$ 是连续线性映射，则公式

$$\langle \Phi^*(y^*), x \rangle = \langle y^*, \Phi(x) \rangle, \qquad (11.3.2)$$

其中 $x \in X$ 且 $y^* \in Y^*$，定义了一个线性映射 $\Phi^* : Y^* \to X^*$，称为 $\Phi$ 的伴随映射。回顾弱*拓扑 $\mathcal{W}^*$ 和强拓扑 $\mathcal{S}^*$（均在 $X^*$ 中）在第 1.2 节中定义，其中一些性质在第 10.4 节中讨论过。下一个重要结果称为闭值域定理。

### **定理 11.3.5。**

设 $X$ 和 $Y$ 是 Fréchet 空间。若 $\Phi : X \to Y$ 是连续线性映射，则下列条件等价：

- 1. $\Phi(X)$ 在 $Y$ 中是闭的；
- 2. $\Phi^*(Y^*)$ 在 $(X^*, \mathcal{W}^*)$ 中是闭的；
- 3. $\Phi^*(Y^*)$ 在 $(X^*, \mathcal{S}^*)$ 中是闭的；
- 4. $\Phi^*(Y^*)$ 在 $(X^*, \mathcal{S}^*)$ 中是序列闭的。

**证明。** 条件 (1)、(2) 和 (3) 的等价性在 [27, 定理 8.6.13] 中证明。分析该处蕴含 (3) $\Rightarrow$ (2) 的证明，不难表明 (3) 可以放宽为 (4)。细节请读者参见 [24, 命题 6.8]。$\square$

### **引理 11.3.6。**

$\Gamma[C(\Omega; \mathbb{R}^n)]$ 是 $CH(\Omega)$ 的闭子集。

**证明。** 根据定理 11.3.5，我们考虑伴随映射

$$\Gamma^* : CH(\Omega)^* \to C(\Omega; \mathbb{R}^n)^*,$$


并证明 $\Gamma^*(CH(\Omega)^*)$ 在 $(C(\Omega;\mathbb{R}^n)^*,\mathfrak S^*)$ 中是序列闭的。为此，用 $M_c(\Omega;\mathbb{R}^n)$ 表示 $\Omega$ 中所有具有紧支集的 $\mathbb{R}^n$ 值测度构成的线性空间。对每个 $\mu\in M_c(\Omega;\mathbb{R}^n)$，

$$L_\mu:v\mapsto -\int_\Omega v\cdot d\mu:C(\Omega;\mathbb{R}^n)\to\mathbb{R}$$

是一个连续线性泛函，并且存在一个线性映射

$$\Lambda:\mu\mapsto L_\mu:M_c(\Omega;\mathbb{R}^n)\to C(\Omega;\mathbb{R}^n)^*$$

根据定理 10.5.5，求值映射

$$\mathfrak E:BV_c(\Omega)\to CH(\Omega)^*$$

是一个线性双射。映射 $\Gamma^*$、$\Lambda$、$\mathfrak E$ 以及

$$D:g\mapsto Dg:BV_c(\Omega)\to M_c(\Omega;\mathbb{R}^n)$$

由下面的交换图相联系：

$$\begin{array}{ccc}
BV_c(\Omega) & \xrightarrow{D} & M_c(\Omega;\mathbb{R}^n)\\
\downarrow{\scriptstyle \text{bijection }\mathfrak E} & & \downarrow{\scriptstyle \Lambda}\\
CH(\Omega)^* & \xrightarrow{\Gamma^*} & C(\Omega;\mathbb{R}^n)^*
\end{array}\qquad (11.3.3)$$

事实上，对 $g\in BV_c(\Omega)$ 和 $v\in C(\Omega;\mathbb{R}^n)$，定义等式 (10.5.3)、(10.5.4) 和 (11.3.2) 给出

$$\begin{aligned}
\langle(\Lambda\circ D)(g),v\rangle
&= \langle L_{Dg},v\rangle
= -\int_\Omega v\cdot d(Dg)
= \langle F_v,g\rangle\\
&= \langle \mathfrak E(g),F_v\rangle
= \langle \mathfrak E(g),\Gamma(v)\rangle
= \langle(\Gamma^*\circ\mathfrak E)(g),v\rangle.
\end{aligned}$$

对有界集 $B\subset C(\Omega;\mathbb{R}^n)$ 和 $S\in C(\Omega;\mathbb{R}^n)^*$，令

$$|S|_B:=\sup\{|\langle S,v\rangle|:v\in B\}$$

并注意 $|\cdot|_B$ 是半范数，它们定义了 $C(\Omega;\mathbb{R}^n)^*$ 中的强拓扑 $\mathfrak S^*$；参见 1.2 节。

进入实际证明，在 $CH(\Omega)^*$ 中选取 $\{\alpha_i\}$，使得 $\{\Gamma^*(\alpha_i)\}$ 在 $(C(\Omega;\mathbb{R}^n)^*,\mathfrak S^*)$ 中收敛到某个 $T\in C(\Omega;\mathbb{R}^n)^*$。定义 $g_i:=\mathfrak E^{-1}(\alpha_i)$，并由交换图 (11.3.3) 推出

$$\langle\Gamma^*(\alpha_i),v\rangle=-\int_\Omega v\cdot d(Dg_i)$$

对每个 $v\in C(\Omega;\mathbb{R}^n)$ 成立。由于收敛，序列 $\{\Gamma^*(\alpha_i)\}$ 在 $(C(\Omega;\mathbb{R}^n),\mathfrak S^*)$ 中有界。因此对每个有界集 $B\subset C(\Omega;\mathbb{R}^n)$，

$$\sup\left\{\left|\int_\Omega v\cdot d(Dg_i)\right|:v\in B\text{ and }i=1,2,\dots\right\}$$
$$=\sup\left\{\left|\langle\Gamma^*(\alpha_i),v\rangle\right|:v\in B\text{ and }i=1,2,\dots\right\}$$
$$=\sup\left\{\left|\Gamma^*(\alpha_i)\right|_B:i=1,2,\dots\right\}<\infty.$$

引理 11.3.4 蕴含 $\sup\|Dg_i\|(\Omega)<\infty$，并且存在一个紧集 $K\subset\Omega$ 包含每个 $g_i$ 的支集。由定理 5.5.12，序列 $\{g_i\}$ 有一个子列，仍记为 $\{g_i\}$，使得对某个 $g\in BV_c(\Omega)$ 有 $\lim\|g-g_i\|_{L^1(\Omega)}=0$。此外，由命题 5.5.4，$Dg=\text{w-lim}\,Dg_i$。令 $\alpha:=\mathfrak E(g)$ 并选取 $v\in C(\Omega;\mathbb{R}^n)$。由于 $g$ 和所有 $g_i$ 的支集都包含在 $K$ 中，我们可以对 $v$ 应用弱收敛：

$$\langle T,v\rangle=\lim\langle\Gamma^*(\alpha_i),v\rangle=-\lim\int_\Omega v\cdot d(Dg_i)=$$
$$=-\int_\Omega v\cdot d(Dg)=\langle\Gamma^*(\alpha),v\rangle.$$

由 $v$ 的任意性，我们得到 $T=\Gamma^*(\alpha)$。$\square$

### **注 11.3.7.**

虽然我们在引理 11.3.6 的证明中并不需要这一点，但利用 Riesz 定理（定理 5.4.4），可以证明映射

$$\Lambda:\mu\mapsto L_\mu:M_c(\Omega;\mathbb{R}^n)\to C(\Omega;\mathbb{R}^n)^*$$

是双射 [27, 定理 4.10.1]。粗略地说，这意味着

$$D:BV_c(\Omega)\to M_c(\Omega;\mathbb{R}^n)\quad\text{and}\quad\Gamma^*:CH(\Omega)^*\to C(\Omega;\mathbb{R}^n)^*$$

是同一个映射的两种表示。一个几何上的理由支持我们这一含糊的断言。将 $C(\Omega;\mathbb{R}^n)$ 中的向量与相应的 $(n-1)$ 维微分形式等同起来，弱散度算子 $\Gamma$ 就变成了弱外导数。在此语境下，把 $BV_c(\Omega)$ 的元素解释为 $n$ 维法向流 [33, 4.5.1 节]，显然伴随映射 $\Gamma^*$ 就是边界算子 $D$。这一推理表明交换图 (11.3.3) 可能是可交换的。对它的实际验证是例行工作。

下面的定理是引理 11.3.1 和 11.3.6 的一个简单推论。

### **定理 11.3.8.**

*设 $L\in\mathcal{D}'(\Omega)$。方程 $\operatorname{div}v=L$ 有弱解 $v\in C(\Omega;\mathbb{R}^n)$ 当且仅当 $L$ 是 $\Omega$ 中的一个电荷（charge）。*

设 $f\in L^1_{\text{loc}}(\Omega)$。结合定理 11.3.8 和命题 10.1.4，我们立即看出方程 $\operatorname{div}v=f$ 有弱解 $v\in C(\Omega;\mathbb{R}^n)$。鉴于此以及定理 11.2.4，方程 $\operatorname{div}v=f$ 既有有界弱解，也有连续弱解。下一个定理表明它有一个同时有界且连续的解 $v$。证明的想法归功于 T. De Pauw。

### **定理 11.3.9.**

设 $f\in L^n(\Omega)$。存在 $\kappa=\kappa(n)>0$，使得方程 $\operatorname{div}v=f$ 有弱解 $v\in C(\Omega;\mathbb{R}^n)$ 满足

$$\|v\|_{L^\infty(\Omega;\mathbb{R}^n)}\le\kappa\|f\|_{L^n(\Omega)}.$$

**证明.** 避开平凡情形，设 $\|f\|_{L^n(\Omega)}>0$，并令

$$\|L_f\|:=\sup\{L_f(g):g\in BV_c(\Omega)\ \text{and}\ \|Dg\|(\Omega)\le1\}.$$

由 Hölder 不等式和 Sobolev 不等式，存在 $\beta=\beta(n)>0$，使得

$$L_f(g)=\int_\Omega fg\le\|f\|_{L^n(\Omega)}\|g\|_{L^{\frac{n}{n-1}}(\Omega)}\le\beta\|f\|_{L^n(\Omega)}\|Dg\|(\Omega)$$

对每个 $g\in BV_c(\Omega)$ 成立。因此 $\|L_f\|\le\beta\|f\|_{L^n(\Omega)}$，我们断言 $\|L_f\|>0$。事实上，$\|L_f\|=0$ 蕴含对每个 $\varphi\in\mathcal{D}(\Omega)$ 有 $\int_\Omega f\varphi=0$，从而 $f(x)=0$ 对几乎所有 $x\in\Omega$ 成立，这与我们的假设矛盾。

令 $\kappa=3\beta$，只需证明非空凸集

$$A:=\{v\in C(\Omega;\mathbb{R}^n):\|v\|_{L^\infty(\Omega;\mathbb{R}^n)}<3\|L_f\|\},$$
$$B:=\{w\in C(\Omega;\mathbb{R}^n):T(w)=L_f\}$$

有非空交集。为导出矛盾，假设交集 $A\cap B$ 为空。由于 $A$ 是开集，Hahn-Banach 定理蕴含存在 $T\in C(\Omega;\mathbb{R}^n)^*$ 和 $\gamma\in\mathbb{R}$，使得

$$\langle T,v\rangle<\gamma\le\langle T,w\rangle$$

对每个 $v\in A$ 和每个 $w\in B$ 成立；参见 [64, 定理 3.4, (a)]。由于 $0\in A$，可见 $\gamma>0$。

*断言.* $\Gamma^{-1}(0)\subset T^{-1}(0)$。

*证明.* 选取 $u\in\Gamma^{-1}(0)$ 和 $w\in B$。注意对每个 $t\in\mathbb{R}$，$w+tu$ 都属于 $B$。因此对所有 $t\in\mathbb{R}$ 有 $T(w)+tT(u)=T(w+tu)\ge\gamma$。除非 $T(u)=0$，否则这是不可能的。

由该断言，存在 $S\in CH(\Omega)^*$ 使得图

![](img/36b4c32b0578ddea9d7da17b31ad6c87_241_0.png)

可交换。由于求值映射 $\mathfrak E:BV_c(\Omega)\to CH(\Omega)^*$ 是双射（定理 10.5.5），存在 $g\in BV_c(\Omega)$ 使得 $\mathfrak E(g)=S$。由 (10.5.3)，

$$-\int_\Omega v\cdot d(Dg)=\langle F_v,g\rangle=\langle\mathfrak E(g),F_v\rangle=\langle S,\Gamma(v)\rangle=\langle T,v\rangle\qquad(*)$$

对每个 $v\in C(\Omega;\mathbb{R}^n)$ 成立。若 $w\in B$，则

$$\gamma\le\langle T,w\rangle=\langle S,\Gamma(w)\rangle=\langle S,L_f\rangle$$
$$=\langle\mathfrak E(g),L_f\rangle=\langle L_f,g\rangle\le\|L_f\|\cdot\|Dg\|(\Omega).\tag{**}$$

现在选取 $u\in C_c^1(\Omega;\mathbb{R}^n)$ 使得 $\|u\|_{L^\infty(\Omega;\mathbb{R}^n)}\le1$，并注意向量场 $v:=2\|L_f\|u$ 属于 $A\cap C_c^1(\Omega;\mathbb{R}^n)$。根据 (*)，

$$2\|L_f\|\int_\Omega g\,\operatorname{div}u=\int_\Omega g\,\operatorname{div}v=-\int_\Omega v\cdot d(Dg)=\langle T,v\rangle<\gamma.$$

由于 $u$ 是任意的，$\|Dg\|(\Omega)\le\gamma/(2\|L_f\|)<\gamma/\|L_f\|$，这与 (**) 矛盾。$\Box$

### **注 11.3.10.**

以下是若干总结性评论。

- 1. 最近 P. Bouafia [8] 证明不存在连续映射
  $$F\mapsto v_F:CH(\Omega)\to C(\Omega;\mathbb{R}^n)$$
  使得对每个 $F\in CH(\Omega)$，$v_F$ 都是 $\operatorname{div}v=F$ 的弱解。
- 2. 若 $p>n$ 且 $f\in L^p(\Omega)$ 具有紧支集，则 $\operatorname{div}v=f$ 有比连续性更强的正则性解。例如，
  $$|v(x)-v(y)|\le|x-y|^\alpha$$
  对所有 $x,y\in\Omega$ 和 $0<\alpha<1-(n/p)$ 成立；参见 [45, 定理 11.2]。另一方面，D. Preiss [57] 构造了一个函数 $f\in C_c(\Omega;\mathbb{R}^n)$，使得 $\operatorname{div}v=f$ 没有局部 Lipschitz 的弱解。
- 3. 关于与定理 11.3.8 相关的更多结果，我们参见 [10, 23, 24, 25]。




# 参考文献

> “我不仅用尽我所有的头脑，
> 而且借用了一切我能借来的头脑。”
>
> 伍德罗·威尔逊

1. L. Ambrosio, N. Fusco, and D. Pallara, *有界变差函数与自由间断问题*, Oxford Univ. Press, Oxford, 2000.
2. A.S. Besicovitch, *关于函数解析性的充分条件，以及解析函数在非孤立奇点邻域内的行为*, Proc. London Math. Soc. **32** (1931), 1-9.
3. ———, *覆盖原理的一般形式及加性函数的相对微分*, Proc. Cambridge Philos. Soc. **41** (1945), 103–110.
4. ———, *覆盖原理的一般形式及加性函数的相对微分 II*, Proc. Cambridge Philos. Soc. **42** (1946), 1–10.
5. B. Bongiorno, W.F. Pfeffer, and B. Thomas, *标度积分的完整描述性定义*, Cand. Math. Bull. **39** (1996), 390–401.
6. B. Bongiorno, L. Di Piazza, and V. Skvortsov, *Denjoy-Perron 积分的一种新的完整描述性刻画*, Anal. Math. **22** (1996), 3–12.
7. B. Bongiorno, L. Di Piazza, and D. Preiss, *R^m 中的无限变差与导数*, J. Math. Anal. Appl. **224** (1998), 22–33.
8. P. Bonathla, *到连续无散向量场空间的逆作用*, Boll. Un. Mat. Ital. **3-B** (1989), 857–881.
9. N. Bourbaki, *拓扑向量空间*, 第三章和第四章，Hermann & Cie, Paris, 1955.
10. J. Bourgain and H. Brezis, *关于方程 div Y = f 及其在相位控制中的应用*, J. Amer. Math. Soc. **16** (2003), 393–426.
11. Z. Buczolich, *R^m 中的密度点与双 Lipschitz 函数*, Proc. Amer. Math. Soc. **116** (1992), 53–59.
12. Z. Buczolich and W.F. Pfeffer, *加性函数的变差*, Czechoslovak Math. J. **47** (1997), 525–555.
13. ———, *关于绝对连续性*, J. Math. Anal. Appl. **222** (1998), 64–78.
14. R. Cappioppoli, *具有方向维度的集合上的测度与积分*, Rend. Accad. Naz. Lincei **12** (1953), 3–11, 137–141.
15. G.-Q. Chen and M. Torres, *散度测度场、有限周长集与守恒律*, Arch. Ration. Mech. Anal. **175** (2005), 245–267.
16. G.-Q. Chen, M. Torres, and W.P. Ziemer, *弱可微向量场、有限周长集与平衡律的高斯-格林定理*, Comm. Pure Appl. Math. **62** (2009), 242–304.
17. P. Cousin, *关于 n 个复变量函数*, Acta Math. **19** (1895), 1–61.
18. E. De Giorgi, *关于 r 维空间中 (r - 1) 维测度的一般理论*, Ann. Mat. Pura Appl. **36** (1954), 191-213.
19. ———, *关于 r 维空间中 (r - 1) 维测度的新定理*, Ricerche Mat. **4** (1955), 95-113.
20. E. De Giorgi, *关于正则多重积分极值的可微性与解析性*, Mem. Accad. Sci. Torino III, parte I (1957), 25-43.
21. T. De Pauw, *R^n 中 BV 可积函数空间的拓扑结构*, J. Funct. Anal. **144** (1997), 190-231.
22. T. De Pauw and W.F. Pfeffer, *偏微分方程散度形式下的高斯-格林定理与可去集*, Adv. Math. **183** (2004), 155-182.
23. ———, *使 div v = F 具有连续解的分布*, Comm. Pure Appl. Math. **61** (2008), 261-288.
24. T. De Pauw, L. Moonens, and W.F. Pfeffer, *中间维度的电荷*, J. Math. Pures Appl. **92** (2009), 86-112.
25. T. De Pauw and M. Torres, *关于无穷远处消失的向量场的分布散度*, Proc. Royal Soc. Edinburgh **141A** (2011), 65-76.
26. R.M. Dudley, *实分析与概率*, Wadsworth & Brooks/Cole, Pacific Grove, 1989.
27. R.E. Edwards, *泛函分析*, Dover Publications, New York, 1995.
28. R. Engelking, *点集拓扑学*, PWN, Warsaw, 1977.
29. L.C. Evans and R.F. Gariepy, *测度论与函数的精细性质*, CRC Press, Boca Raton, 1992.
30. K.J. Falconer, *分形集合的几何学*, Cambridge Univ. Press, Cambridge, 1985.
31. H. Federer, *高斯-格林定理*, Trans. Amer. Math. Soc. **58** (1945), 44-76.
32. ———, *关于高斯-格林定理的注记*, Proc. Amer. Math. Soc. **9** (1958), 447-451.
33. ———, *几何测度论*, Springer-Verlag, New York, 1969.
34. W.H. Fleming and R. Richel, *总梯度变差的积分公式*, Arch. Math. **11** (1960), 218-222.
35. C. Goffman, T. Nishiura, and D. Waterman, *分析中的同胚*, Amer. Math. Soc., Providence, 1997.
36. E. Giusti, *极小曲面与有界变差函数*, Birkhäuser, Basel, 1984.
37. R.A. Gordon, *勒贝格、Denjoy、Perron 和 Henstock 积分*, Amer. Math. Soc., Providence, 1994.
38. J. Harrison, *非光滑链的斯托克斯定理*, Bull. Amer. Math. Soc. **29** (1993), 235-242.
39. J. Harrison and A. Norton, *分形边界的高斯-格林定理*, Duke J. Math. **67** (1992), 575-588.
40. K. Hoffman and R. Kunze, *线性代数*, Prentice-Hall, Englewood Cliffs, 1961.
41. E.J. Howard, *几乎处处可微函数的解析性*, Proc. Amer. Math. Soc. **110** (1990), 745-753.
42. W.B. Jurkat, *散度定理与带例外集的 Perron 积分*, Czechoslovak Math. J. **43** (1993), 27-45.
43. J.L. Kelley, *一般拓扑学*, Van Nostrand, New York, 1955.
44. P.Y. Lee and R. Vybóraný, *一个积分：Kurzweil 和 Henstock 之后的简易途径*, Australian Math. Soc. Lecture Ser., vol. 14, Cambridge Univ. Press, Cambridge, 2000.
45. E.H. Lieb and M. Loss, *分析*, Amer. Math. Soc., Providence, 1997.
46. P. Mattila, *欧几里得空间中集合与测度的几何*, Cambridge Univ. Press, Cambridge, 1995.
47. F. Morgan, *几何测度论*, Academic Press, New York, 1988.
48. W.F. Pfeffer, *高斯-格林定理*, Adv. Math. **87** (1991), 93–147.
49. ———, *黎曼积分途径*, Cambridge Univ. Press, New York, 1993.
50. ———, *从描述性角度看勒贝格积分与 Denjoy-Perron 积分*, Ricerche Mat. **48** (1999), 211–223.
51. ———, *微分与积分*, Cambridge Univ. Press, New York, 2001.
52. ———, *导数与原函数*, Sci. Math. Japonicae **55** (2002), 399–425.
53. ———, *勒贝格积分语境下的高斯-格林定理*, Bull. London Math. Soc. **37** (2005), 81–94.
54. ———, *魔鬼手册*, Amer. Math. Monthly **115** (2008), 943–947.
55. W.F. Pfeffer and B.S. Thompson, *由门定义的测度*, Canad. J. Math. **44** (1992), 1306–1316.
56. G. Pisier, *凸体的体积与巴拿赫空间几何*, Cambridge Univ. Press, New York, 1989.
57. D. Preiss, *偏微分方程 Lipschitz 解的额外正则性*, J. Reine Angew. Math. **485** (1997), 197–207.
58. K.P.S. Bhaskara Rao and M. Bhaskara Rao, *电荷理论*, Acad. Press, New York, 1983.
59. C.A. Rogers, *豪斯多夫测度*, Cambridge Univ. Press, Cambridge, 1970.
60. P. Romanovski, *n 维空间中的 Denjoy 积分*, Math. Sbornik **51** (1941), 281–307.
61. H.L. Royden, *实分析*, Macmillan, New York, 1968.
62. W. Rudin, *数学分析原理*, McGraw-Hill, New York, 1976.
63. ———, *实变与复变分析*, McGraw-Hill, New York, 1987.
64. ———, *泛函分析*, McGraw-Hill, New York, 1991.
65. S. Saks, *积分理论*, Dover, New York, 1964.
66. R. Schneider, *凸体：Brunn-Minkowski 理论*, Cambridge Univ. Press, Cambridge, 1993.
67. V.L. Shapiro, *不连续向量场的散度定理*, Ann. Math. **68** (1958), 604–624.
68. L. Simon, *关于 De Giorgi 和 Stampacchia 的一个定理*, Math. Z. **155** (1977), 199–204.
69. E.H. Spanier, *代数拓扑学*, McGraw-Hill, New York, 1966.
70. E.M. Stein, *奇异积分与函数的可微性性质*, Princeton Univ. Press, Princeton, 1970.
71. ———, *调和分析：实变量方法、正交性与振荡积分*, Princeton Univ. Press, Princeton, 1993.
72. I. Tamanini and C. Giacondini, *有限周长集合的“内部”近似*, Rend. Mat. Acc. Lincei **(9) 1** (1990), 181–187.
73. B.S. Thompson, *区间函数的导数*, Mem. Amer. Math. Soc., 452, Providence, 1991.
74. M. Šitány, *散度测度场与柯西应力定理*, Rend. Sem. Univ. Padova **113** (2005), 15–45.
75. W.P. Ziemer, *弱可微函数*, Springer-Verlag, New York, 1989.





# 符号表

## 欧氏空间及相关概念

- ℝ, ℝ₊, ℝ̄, ℝᵐ, 3
- ℕ, ℤ, ℚ, ℚ₊, ℂ, 3
- A △ B, 3
- x · y, |x|, 4, 205
- d(E), dE, int E, ∂E, 4
- dist(A, B), dist(x, B), 4
- U(E, r), U(x, r), 4
- B(E, r), B(x, r), 4
- A ⊂ B, 4
- ε_i, π_i, Π_i, 6
- A + B, tA, −A, 7
- A ⊖ B, A ⊙ B, 32
- C(x; r, h), 50
- B*, 53
- (xy), [xy], 58
- L_u, 59
- S^{n−1}, Π_{i,t}, H_{e,t}, 66
- Ω, 77
- C^r, 98
- E_{e,r}, 131
- C*, 194
- ℝ^∞, 211

## 函数与映射

- f ≡ c, f | B, 4
- {f = t}, {f > t}, {f ≠ t}, 4
- f⁺, f⁻, |f|, 4
- f(x), f[x], {f, x}, 4
- u_{A,B}, 4
- χ_E, σ̄, spt σ, 6
- φ⁻¹(B), 7
- Γ(s), σ(s), 13
- Lip φ, 17
- Lip φ(x), H_x φ(x), 18
- L_f, L_p, F_v, 36
- ∇(f, Ω), ∇(f), 75
- η_* f, 77
- (f)_E, 110
- φ_# g, 117
- Tf, 168
- Tv, 178
- O(1), o(1), 185
- ξ, 212, 216
- φ_v, 216

## 集合族

- D_k, DC, DF, 6
- P, [P], 24
- St(x, E), 24
- DF, 32
- A ⊔ E, 42
- P(Ω), P_loc(Ω), 56
- BV(Ω), BV_loc(Ω), 73
- B, 79
- St(A, E), E^c, 98
- BV(ℝ^n), 146
- N(K, r), P(K, r), 182
- E_∞, 185
- DC(Ω), DF(Ω), 193
- BV(Ω), 216

## 测度及相关概念

- μ⌞μ_ν, spt μ, 10
- φ ≃ ψ, Λ ≃ B, 11
- ~ ess spt φ, ess sup φ, 11
- L^p, |E|, 13
- ∫_E f(x) dx, ∫_E f, ∫_E f dL^q, 13
- ℋ^q, ℋ^q*, 14
- ext_ℓ E, int_ℓ E, cl_ℓ E, ∂_ℓ E, 49
- s(E), 51
- Θ(E,x), 54
- P(E,Ω), P(E), 56
- ext_ℓ^μ E, int_ℓ^μ E, cl_ℓ^μ E, ∂_ℓ^μ E, 64
- V(E,Ω), V(E), 73
- μ⌞μ_b, 79
- ‖v‖, 81
- ν_+, ν_-, 82
- (h)_B, μ, 84
- w-lim μ, 86
- μ_#, 126
- ∂^* E, 127
- H_L(E,x), H(E,x), 127
- int_ℓ E, 158
- ρ(n), 159
- M^+(E), M_E^+(Ω), 181
- M^+(K, ∂_ℓ A), 184
- dim K, 186
- V_3 F(E), V F(E), 197

## 函数空间与范数

- C(E,ℝ^k), C(E), 4
- C^k(Ω,ℝ^k), C^∞(Ω,ℝ^k), 5
- L_c(Ω,ℝ^k), 6
- L^p(E,μ,ℝ^k), 11
- ‖⋅‖_{L^p(E,μ,ℝ^k)}, 1 ≤ p ≤ ∞, 11
- L^p(E,μ,ℝ^2), 12
- L^p(E,Ω,μ), ‖⋅‖_{L^p(E,μ,ℝ)}, 12
- L_∞^p(E,Ω,μ), 12
- L^p(E,ℝ^k), L_∞^p(Ω,ℝ^k), 13
- Lip(E,ℝ^m), Lip(E), 17
- Lip_#(Ω), Lip_loc^∞(Ω), 17
- Adm(E;ℝ^m), Adm(E), 27
- D(Ω;ℂ), D(Ω), 35
- D'(Ω;ℂ), D'(Ω), 36
- BV(Ω), ‖⋅‖_{BV(Ω)}, 76
- BV_loc(Ω), 76
- BV(Ω,ℝ^n), 178
- AC(Ω), 200
- CH(Ω), ‖⋅‖_ℓ, 206
- BV_ξ(Ω), 213

## 微分

- D_φ(x), 16
- D_ℓ f(x), div v(x), 17
- det D_φ, J_φ, 19
- D^∞, 35
- A, p_A, 37
- Δ_f, ∂_f, 37
- Df, ‖Df‖, 92
- D_ℓ f, 93
- adj Dφ, 117
- D_∂ φ(x), 155
- D_∂ f(x), 157
- div_ℝ f(x), 158
- DF(x), DF(x), F'(x), 193
- div v(x), 201

## 拓扑

- cl_ℓ E, G_δ, 7
- X^*, W*, S*, 9
- ‖z^*‖_{B}, 9
- inj lim (X_n, ℱ_Λ X_n), 43
- 𝕌_E, 209
- 𝕎, 212
- 𝒯, 𝒯̄, 214

# 索引

- ACC，函数，201
- 绝对连续测度，116
- 吸收集，8
- 加性函数，21, 195
- 相邻二进立方体，24
- 伴随
  - 映射，226
  - 矩阵，117
- 容许的
  - 复值函数，38
  - 映射，27
- 环境空间，6
- 宜人的子集，224
- 面积定理，19
- Arens 拓扑，213
- BV
  - 函数，76
  - 集，73
- 球
  - 闭球，4
  - 开球，4
- Bernstein 函数，41
- Besicovitch 定理，38, 123
- Borel
  - 集，7
  - 映射，7
- Borel 可测映射，7
- Borel 测度，10
- Borel 正则测度，10
- 边界，4
  - 本质边界，50
  - 相对于直线的边界，64
  - 缩减边界，127
  - 算子，228
- 有界
  - 点处的有界映射，185
  - 局部凸空间中的有界集，9
- C^k, C^∞
  - 函数，5
  - 映射，5
- Cantor 不连通集，183
- Cauchy-Riemann 方程，38
- 小苏打（caviar），79
- 单元，6
- 换元定理，19
- 特征多项式，37
- 电荷，206
- 闭值域定理，226
- 闭包，4, 7
  - 本质闭包，50
  - 相对于直线的闭包，64
- 共面积定理，120
- 紧集
  - 原本的（原初的），213
  - 弱紧的，212
- 复导数，38
- 共轭
  - 数对，219
  - Sobolev 共轭，219
- 常数
  - Hölder 常数，18
  - Lipschitz 常数，17
    - 点处的，18
- 控制函数，187
- 受控映射，186
  - 完全受控的，187
- 收敛
  - 从内部收敛，151
  - 从外部收敛，151
  - BV 集的收敛，146
  - 图形的收敛，32
  - 测试函数的收敛，35
  - 弱收敛，86
- 凸
  - 包，8
  - 集，8
    - 中心，110
    - 中心对称，110
- 卷积，77
- 可数集，3
- 覆盖，3
  - 星形覆盖，24
- 覆盖数，182
- 临界
  - 内部，158
  - 变化量，197
- 立方体，6
  - 二进立方体，6
    - 母立方体，194
- 流（current）
  - 积分流，147
  - 法向流，228
- 圆柱体，50
- 形变定理，147
- De Giorgi 定理，41
- Denjoy-Perron 原函数，201
- 集合的密度，54
- 导数，16, 193
  - 复导数，38
  - 外导数，228
  - 偏导数，17
    - 相对偏导数，155
- 直径，4
- 可微映射，16
  - 相对可微的，155
- 微分形式，228
- 有向族，42
- 距离，4
- 分布（distribution），35
  - 分布意义的
    - 散度，36, 178
    - 梯度，93
    - 偏导数，93
- 散度，17
  - 分布意义的散度，36, 178
  - 散度方程，219
  - 平均散度，201
  - 相对散度，158
- 散度定理，30, 141, 166, 178, 189, 201
- 域（domain）
  - 延拓域，179
  - Lipschitz 域，50
- 对偶空间，9
- 二进制的（dyadic）
  - 立方体，6
  - 图形，6
  - 分割，24
- Egoroff 定理，11
- 方程
  - Cauchy-Riemann 方程，38
  - 散度方程，219
  - Laplace 方程，39
  - 极小曲面方程，40
  - Poisson 方程，220
- 等价的
  - 映射，10
  - 集合，10
- 本质的
  - 边界，50
    - 相对于直线的，64
  - 闭包，50
    - 相对于直线的，64
  - 外部，50
    - 相对于直线的，64
  - 内部，50
    - 相对于直线的，64
  - 支集，11
- 延拓域，179
- 外部的（exterior）
  - 导数，228
  - 本质的，50
  - 法向的，21, 23, 128
- 族
  - 分离半范数族，8
  - 集合族
    - 有向的，42
    - 局部有限的，98
    - 点有限的，98
    - 点 p-有限的，98
- 图形（figure），6
  - 二进制的，6
- 通量，21, 33, 141
- Fréchet 空间，8
- 函数，4
  - ACG_* 函数，201
  - BV 函数，76
  - C^k, C^∞ 函数，5
  - 加性函数，21, 195
  - 临界变化量，197
  - 容许的复值函数，38
  - Bernstein 函数，41
  - 控制函数，187
  - 有限函数，4
  - Gamma 函数，13
  - 函数图像，40
  - 调和函数，39
  - 全纯函数，38
  - 平均值，110
  - 有界变差函数，76
  - 实值函数，4
  - 测试函数，35
  - Urysohn 函数，4
  - 变差，75
- Gδ 集，7
- Gamma 函数，13
- (GNS) 不等式，222
- 函数图像，40
  - 表面积，40
- 半空间，66
- 调和函数，39
- Hausdorff
  - 测度，14
  - 拓扑，7
- Henstock 引理，12
- Hölder
  - 常数，18
  - 不等式，12
- 全纯的（holomorphic）
  - 函数，38
  - 算子，37
- 包（hull）
  - 凸包，8
  - 线性包，8
- 超平面，59
- 示性函数，6
- 不等式
  - Gagliardo-Nirenberg-Sobolev 不等式，222
  - Hölder 不等式，12
  - 等周不等式（同径不等式），112
  - 等周不等式，112
  - Poincaré 不等式，115
  - 相对等周不等式，115
  - Sobolev 不等式，113
- 注入极限，43
- 整数，3
- 积分流，147
- 积分几何测度，144
- 分部积分定理，31, 191
- 内部，4
  - 临界内部，158
  - 本质内部，50
  - 相对于直线的内部，64
- 交错（interlacing）
  - 集合族，43
  - 集列，209
- 同径不等式，14
- 等周不等式，108
  - 相对的，115
- 雅可比行列式（Jacobian），19
- Jordan 分解，83
- Kirsbraun 定理，18
- Laplace
  - 方程，39
  - 算子，37
- Lebesgue
  - 积分，13
  - 测度，13
  - 点，126
- 引理（lemma）
  - Henstock 引理，12
  - Whitney 引理，99
- 直线，58
- 线性的（linear）
  - 微分算子，37
  - 椭圆的，37
  - 包，8
  - 空间，7
  - 拓扑，8
- Lipschitz
  - 常数，17
  - 点处的，18
  - 域，50
  - 映射，17
  - 点处的，18
- 局部化拓扑，209
- 局部化序列，210
- 局部的（locally）
  - BV 函数，76
  - BV 集，73
  - 凸空间，8
  - 凸拓扑，8





# 索引

241

- 有限族, 98
- 可积函数, 12
- 利普希茨映射, 17
- 鲁津定理, 11
- μ σ有限集, 10
- μ 等价
  - 映射, 10
  - 集合, 10
- μ 可测
  - 映射, 11
  - 集合, 10
- μ 可忽略集, 10
- μ 重叠集, 10
- 映射
  - $C^\alpha$, $C^\infty$, 5
  - μ 可测, 11
  - 伴随, 226
  - 容许, 27
    - 在点有界, 185
  - 博雷尔, 7
    - 博雷尔可测, 7
  - 受控, 186
    - 完全受控, 187
  - 导数, 16
  - 可微, 16
    - 利普希茨, 17
      - 在点, 18
  - 值域, 224
  - 支集, 6
    - 零延拓, 6
- 平均
  - 散度, 201
  - 函数值, 110
- 可测
  - 映射, 11
  - 集合, 10
- 测度, 9
  - $\mathbb{R}^n$-值, 79
    - 极分解, 85
  - 变差, 81
- σ有限, 10
  - 绝对连续, 116
  - 博雷尔, 10
    - 博雷尔正则, 10
  - 豪斯多夫, 14
  - 积分几何, 144
  - 勒贝格, 13
    - 生活在, 10
  - 度量, 10
- 拉东, 10
  - 缩减, 10
  - 带号, 79
    - 约当分解, 83
      - 负部、正部, 83
  - 支集, 10
  - 变差, 93
- 度量测度, 10
- 可度量空间, 8
- 极小曲面方程, 40
- 极小化元, 152
- 闵可夫斯基内容
  - 下, 181
  - 上, 181
    - 相对, 184
- 闵可夫斯基维数, 186
- 磨平子, 76
  - 标准, 77
- 多重指标, 35
- 点的重数, 119
  - 正、负, 119
- 可忽略集, 10
- 正规流, 228
- 零集, 4
- 数, 3
  - 复数, 3
  - 覆盖数, 182
  - 扩充实数, 3
  - 有限, 3
  - 堆积数, 182
  - 有理数, 3
  - 实数, 3
- 算子
  - 边界, 228
  - 线性微分, 37
    - 椭圆, 37
    - 全纯, 37
  - 拉普拉斯, 37
- 原本紧致集, 213
- 重叠集, 13
- 堆积数, 182
- 偏导数, 17
  - 分布意义下, 93
  - 相对, 157
- δ-细, 24
  - 体, 24
  - 二进, 24
  - 在集合中, 24
- 单位分解, 165
- 周长, 56
- 泊松涅不等式, 115
- 点有限族, 98
- 点 p-有限族, 98
- 点利普希茨映射, 18
- 泊松方程, 220
- 极分解, 85
- 多面体, 67
- 投影, 6
- $\mathbb{E}^m$-值测度, 79
  - 极分解, 85
  - 变差, 81
- 拉杰马赫定理, 18
- 拉东测度, 10
- 可整流集, 141
- 测度缩减, 10
- 正则集, 159
- 相对
  - 导数, 155
  - 散度, 158
  - 等周不等式, 115
  - 偏导数, 157
  - 上闵可夫斯基内容, 184
- 黎兹表示定理, 88
- σ有限
  - 测度, 10
  - 集合, 10
- 线段
  - 闭, 58
  - 开, 58
- 半范数, 8
- 半反射空间, 213
- 序列
  - 空间, 7
  - 拓扑, 7
- 序列完备空间, 210
- 集合
  - BV, 73
  - $G_\delta$, 7
  - σ有限, 10
  - μ 可测, 10
  - μ 可忽略, 10
  - 吸收, 8
  - 吹爆, 131
  - 博雷尔, 7
  - 在局部凸空间中有界, 9
  - 紧致
    - 原本, 213
    - 弱, 212
  - 凸, 8
    - 中心, 110
    - 中心对称, 110
  - 可数, 3
  - 密度, 54
  - 零, 4
  - 有界变差, 73
  - 有限周长, 56
  - 周长, 56
  - 可整流, 141
  - 正则, 159
  - 序列闭, 7
  - 形状, 51
  - 奇异, 186
  - 大小, 186
  - 对称, 8
  - 变差, 73
- 集
  - μ 等价, 10
  - μ 重叠, 10
  - 重叠, 13
  - 对称差, 3
- 带号测度, 79
  - 约当分解, 83
  - 负部、正部, 83
- 集的形状, 51
- 西蒙定理, 41
- 奇异集的大小, 186
- 索波列夫
  - 共轭, 219
  - 不等式, 113
- 解
  - 强, 37, 40
  - 弱, 37, 40, 219
- 空间
  - 环境, 6
  - 对偶, 9
  - 弗雷歇, 8
  - 线性, 7
  - 局部凸, 8
  - 可度量, 8
  - 半反射, 213
  - 序列, 7
  - 序列完备, 210
  - 拓扑, 7
- $\mathbb{R}^n$ 中的球, 66
- $\mathbb{R}^n$ 中的标准基, 6
- 星覆盖, 24
- 施坦诺夫定理, 18, 157
- 流, 217
- 强拓扑, 9
- 子空间拓扑, 7
- 支集
  - 映射的, 6
  - 本质, 11
  - 测度的, 10
- 瑞士奶酪, 79
- 集合的对称差, 3
- 试验函数, 35
- 泰策定理, 4
- 定理
  - 面积, 19
  - 贝西科维奇, 38, 123
  - 变量代换, 19
  - 近程, 226
  - 形变, 147
  - 德朱尔吉, 41
  - 散度, 30, 141, 166, 178, 189, 201
  - 叶戈罗夫, 11
  - 分部积分, 31, 191
  - 基尔什布劳恩, 18
  - 鲁津, 11
  - 拉杰马赫, 18
  - 黎兹, 88
  - 西蒙, 41
  - 施坦诺夫, 18, 157
  - 泰策, 4
  - 维塔利, 53
  - 沃德, 195
  - 惠特尼, 19
- 拓扑空间, 7
  - 弗雷歇, 8
  - 线性, 8
  - 局部凸, 8
  - 可度量, 8
  - 序列, 7
  - 序列完备, 210
- 拓扑, 7
  - 阿伦斯, 213
  - 豪斯多夫, 7
  - 局部化, 209
  - 局域, 209
  - 局部凸, 8
  - 可度量, 8
  - 序列, 7
  - 强, 9
  - 弱, 212
  - 弱*, 9
- 迹, 158, 174, 178
- 上闵可夫斯基
  - 内容, 181
    - 相对, 184
  - 维数, 186
- 乌尔森函数, 4
- 变差
  - 临界, 197
  - 函数的, 75
  - 集合的, 73
- 向量场, 21
- 维塔利定理, 53
- 沃德定理, 195
- 弱
  - 收敛, 86
  - 拓扑, 212
- 弱* 拓扑, 9
- 惠特尼
  - 分割, 100
  - 延拓定理, 19
- 映射的零延拓, 6

