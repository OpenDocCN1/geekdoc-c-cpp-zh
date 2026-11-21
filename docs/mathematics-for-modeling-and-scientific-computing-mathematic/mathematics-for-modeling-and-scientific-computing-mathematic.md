# 建模与科学计算的数学（数学与统计）

# 前言

> 他清晨起床，彻夜等待，只为
> 计算、加总和核算，加总、计数、
> 计算不停，因新错误总映入眼帘。
> 让·德·拉封丹
> 《攒钱者与猴子》，第十二册，寓言3。

本书受到一系列性质各异、水平不同的课程的启发，这些课程均聚焦于科学计算的不同方面。因此，本书在很大程度上得益于尼斯大学、里尔大学和高等师范学校学生的积极性。本书采用的写作风格基于我作为聚合资格考试评委的长期经验，尤其是在建模考试方面。事实上，数值技术实现中大量示例直接摘自评委公布的文本（参见 http://agrreg.org），本课程的一部分也成为为准备摩洛哥聚合资格考试的学生进行的一系列讲座的基础。然而，本书探讨的一些主题远远超出了考试范围。这些主题包括，例如，哈密顿问题的较为高级的发展、有限差分法与有限体积法之间的细微区别，以及非线双曲问题的讨论。后一主题部分遵循在班加罗尔印法应用数学中心（IFCAM）开设的课程。在此主题上发展了一套相对复杂的工具：这种较高水平可以用其探讨的问题具有重大实际重要性来解释。它为那些可能想了解更多的人提供了相关的入门知识，并为他们阅读更高级、更专业的著作做好准备。





数值分析和科学计算课程常被认为有点令人生畏。这种恐惧往往源于该学科在多个方面可能比较困难：

- 感兴趣的问题强烈受其潜在应用的驱动（例如，在物理学、生物学、工程学、金融学中）。因此，不可能将讨论严格限制在数学领域，激发数学的直觉也强烈受其应用具体细节的指导。因此，该学科需要一定程度的科学熟悉度，超越单纯的技术灵巧性。

- 数值分析使用非常广泛的技术背景。这是一个我们无法通过利用一小组事先划定的工具来解决的学科。相反，我们必须从数学的不同领域汲取知识，有时以相当意想不到的方式，例如使用线性代数来分析微分方程数值近似的行为。然而，这种有些迂回的寻找答案的方式正是使该学科如此令人兴奋的原因。

- 最后，往往难以得出明确的陈述和结论。例如，虽然可以证明几种数值方案产生的近似解“收敛”于感兴趣问题的解（当数值参数足够小时），但在实践中，某些方法比其他方法更合适，这取决于并不总是容易形式化的定性标准。同样，方法的选择可能取决于被认为对目标应用场景最重要的标准。许多问题没有确定、明确的答案。对“我们应该如何处理这个问题？”这一问题的答案往往是“视情况而定”：通过计算机执行计算来数值模拟物理现象是一门真实、微妙且充满细微差别的艺术。这门艺术必须建立在对数学工具的强大技术掌握以及对所研究的底层物理现象的深刻理解之上。

本书旨在充分应对这些挑战，并且在设计上“混合一切”。因此，本书将包含分析和代数的许多经典结果、某些方程求解算法的细节、科学与技术的示例以及数值插图。一些“理论”工具将通过研究应用示例来引入，即使这意味着将其重新用于完全不同的领域。尽管如此，本书确实遵循一定的结构，分为三个主要部分，专注于（常微分和偏微分）方程的数值解。第一章讨论常微分方程的求解，对其基本理论基础进行了非常广泛的概述

> 以下引语颇具启示性：[...] 在法国，纯数学周围甚至存在一些势利眼：当发现一名天赋异禀的学生时，会告诉他：“去攻读纯数学博士学位”。另一方面，普通学生被建议专注于应用数学，理由是那“是他们所能做的全部”！但事实恰恰相反：如果不首先知道如何正确地进行纯数学，就不可能进行应用数学。J.A. Dieudonné; [SCH 90, p. 104].

（例如，柯西-利普希茨、定性分析、线性问题）。本章详细分析了经典方案（显式和隐式欧拉方法），并区分了各种稳定性概念，这些概念根据上下文的不同具有多或少的相关性。这一概念集通过一系列示例加以说明，这些示例主要受生物系统描述的激励。一个包含相当丰富技术内容的大章节专门讨论哈密顿系统的特殊情况。第二部分讨论椭圆边值问题的数值解，再次详细探讨了基本函数分析工具。尽管目的主要局限于一维框架以及在[0, 1]上具有齐次狄利克雷边界条件的模型问题 $\lambda(x) - \frac{\partial}{\partial x} (k(x) \frac{\partial}{\partial x} u(x)) = f(x)$，但区分了不同的离散化家族：有限差分、有限体积、有限元和谱方法。与优化相关的技术也通过模拟复杂问题（如玻尔兹曼-泊松方程、负载优化和斯托克斯问题）来介绍。最后一章讨论演化偏微分方程，再次仅处理一维情况。本章讨论了稳定性和一致性问题，首先针对热方程，然后针对双曲问题。输运方程和波方程可以被视为“经典”。相比之下，讨论非线性方程（标量或系统），以气体动力学欧拉方程的模拟为最终目标，会导致更高级的主题。本书不包含练习题。然而，读者受邀自行进行书中插图的模拟。这种数值实验工作将使读者能够发挥对数学现象的直觉，并涉及调整数值和建模参数，从而对该学科有完整的理解。

我的同事和合作者对构建我个人的数学视角产生了重要影响；他们帮助我发现我不熟悉的观点，并让我欣赏那些我承认在最初的学校教育甚至职业生涯早期都超出我理解范围的概念。这是感谢他们对我耐心以及他们教给我的一切的地方。特别是，我深深感激 Frédéric Poupaud 和 Michel Rascle，以及尼斯的 Stella Krell 和 Magali Ribot，里尔的 Caterina Calgaro 和 Emmanuel Creusé，巴黎的 Virginie Bonnaillie-Noël、Frédéric Coquel、Benoît Desjardins、Frédéric Lagoutière 和 Pauline Lafitte。我也感谢我在 agrégation 评审委员会的同事，尤其是 Florence Bachman、Guillaume Dujardin、Denis Favreonne、Hervé Le Dret、Pascal Noble 和 Gregory Vial。大量发展直接源于我们热情的交谈。最后，Claire Scheid、Franck Boyer 和 Sébastien Minjeaud 友善且耐心地校对了手稿中的一些段落；他们的建议和意见带来了许多改进。

Thierry GOUDON
2016年8月

# 常微分方程

## 1.1. 常微分方程理论简介

### 1.1.1. 一阶常微分方程的存在性与唯一性

常微分方程理论中最重要的结果保证了如下形式方程的解的存在性和唯一性

\( y'(t) = f(t, y(t)), \quad y(t_{\text{init}}) = y_{\text{init}} \) [1.1]

其中

\( y_{\text{init}} \in \Omega \subset \mathbb{R}^D, \quad f : I \times \Omega \longrightarrow \mathbb{R}^D \)

这里 \( I \) 是包含 \( t_{\text{init}} \) 的 \( \mathbb{R} \) 的一个开区间，\( \Omega \) 是包含 \( y_{\text{init}} \) 的 \( \mathbb{R}^D \) 的一个开集。变量 \( t \in I \) 称为 _时间变量_，变量 \( y \) 称为 _状态变量_。当函数 \( f \) 仅依赖于状态变量时，方程 [1.1] 被称为 _自治_。我们说函数 \( t \mapsto y(t) \) 是 [1.1] 的解，如果

- \( y \) 在包含 \( t_{\text{init}} \) 且包含于 \( I \) 的区间 \( J \) 上定义；
- \( y(t_{\text{init}}) = y_{\text{init}} \) 且对于所有 \( t \in J \)，\( y(t) \in \Omega \)；
- \( y \) 在 \( J \) 上可微且对于所有 \( t \in J \)，\( y'(t) = f(t, y(t)) \)。

定理 1.1 (Picard–Lindelöf)。假设 \( f \) 是 \( I \times \Omega \) 上的 _连续_ 函数，并且对于每个 \( (t_\star, y_\star) \in I \times \Omega \)，存在 \( \rho_\star > 0 \) 和 \( L_\star > 0 \)，使得

I 也称为柯西-利普希茨定理。





$B(y_*, \rho_*) \subset \Omega, [t_* - \rho_*, t_* + \rho_*] \subset I$，且如果 $y, z \in B(y_*, \rho_*)$ 且 $|t - t_*| \le \rho_*$，则有

$|f(t, y) - f(t, z)| \le L_1 |y - z|$.

然后，对于每个 $(t_*, y_*) \in I \times \Omega$，存在 $r_* > 0$ 和 $h_* > 0$，使得如果 $|y_{init} - y_*| \le r_*$ 且 $|t_{init} - t_*| \le r_*$，则问题 [1.1] 有一个解 $y : ]t_{init} - h_*, t_{init} + h_*[ \longrightarrow \Omega$，它是一个 $C^1$ 类函数。

这个解是唯一的，其含义是：如果 $z$ 是定义在 $]t_{init} - h_*, t_{init} + h_*[$ 上的 $C^1$ 类函数且满足 [1.1]，则对于所有 $t \in ]t_{init} - h_*, t_{init} + h_*[$，都有 $y(t) = z(t)$。

最后，如果 $f$ 是 $I \times \Omega$ 上的 $C^k$ 类函数，则 $y$ 是 $C^{k+1}$ 类函数。

这一陈述需要若干评论，我们在此详细介绍。

- 1) 定理 1.1 假设函数 $f$ 关于状态变量满足某个正则性性质，该性质比单纯的连续性更强：$f$ 在状态变量上必须是局部利普希茨连续。2 特别是，注意如果 $f$ 是 $I \times \Omega$ 上的 $C^1$ 类函数，则它满足定理 1.1 的假设。这一正则性假设不能完全排除。不过，我们稍后将看到它可以稍微放宽。

- 2) 定理 1.1 仅在初始时间 $t_{init}$ 的邻域内定义解。一旦存在性-唯一性问题得到解决，就有必要关注解的寿命：解是否仅定义在有限区间上，还是对所有时间都存在？我们将看到，答案取决于可以对 [1.1] 的解建立的估计。

皮卡德-林德勒夫定理的“经典证明”基于不动点论证，需要以下陈述。

## 定理 1.2 (Banach 定理)

设 $E$ 为带范数 $\| \cdot \|$ 的向量空间，并假设 $E$ 是完备的。设 $\mathscr{T} : E \to E$ 为严格压缩映射，也就是说，存在 $0 < k < 1$，使得对所有 $x, y \in E$ 都满足以下不等式：

$\| \mathscr{T}(x) - \mathscr{T}(y) \| \le k \| x - y \|$.

那么，$\mathscr{T}$ 在 $E$ 中有唯一的不动点。

2 许多书籍中出现的术语“关于第二个变量的利普希茨连续”很可能导致不幸的混淆和误解，例如在处理二维自治系统时。

证明。首先假设存在性来建立唯一性：如果 \( x \) 和 \( y \) 满足 \( \mathcal{T}(x) = x \) 和 \( \mathcal{T}(y) = y \)，则 \( \|\mathcal{T}(x) - \mathcal{T}(y)\| = \|x - y\| \le k\|x - y\|\)，由于 \( 0 < k < 1 \)，这意味着 \( x = y \)。为了证明存在性，让我们考察由 \( x_{n+1} = \mathcal{T}(x_n) \) 迭代定义的序列，起始于任意 \( x_0 \in E \)。我们有

$$
\|x_{n+p} - x_n\| \le \|x_{n+p} - x_{n+p-1}\| + ... + \|x_{n+1} - x_n\|
\le \|\mathcal{T}(x_{n+p-1}) - \mathcal{T}(x_{n+p-2})\| + ... + \|\mathcal{T}(x_n) - \mathcal{T}(x_{n-1})\|
\le k\big(\|x_{n+p-1} - x_{n+p-2}\| + ... + \|x_n - x_{n-1}\|\big) \le \|x_1 - x_0\| \sum_{j=n}^{n+p-1} k^j.
$$

由于 \( 0 < k < 1 \)，级数 \( \sum_{j=0}^{\infty} k^j \) 收敛。因此，序列 \( (x_n)_{n \in \mathbb{N}} \) 在完备空间 \( E \) 中是柯西序列。所以，它有一个极限 \( x \)，并且由于映射 \( \mathcal{T} \) 的连续性，我们得到 \( \mathcal{T}(x) = x \)。

定理 1.1 的证明。定理 1.1 的证明基于函数分析论证：这个微妙的技巧使用的是“点”为函数的向量空间。在此情况下，重要的是区分：

- 函数 \( t \mapsto y(t) \)，它是函数空间中的一个点（例如 \( C^0([t_{init}, T]; \mathbb{R}^D) \)）；
- 以及在固定 \( t \) 处的其值 \( y(t) \)，它是状态空间 \( \mathbb{R}^D \) 中的一个点。

我们将在 $f$ 关于状态变量全局利普希茨的情况下证明定理 1.1：我们假设 $f$ 定义在 $\mathbb{R} \times \mathbb{R}^D$ 上，并且存在 $L > 0$，使得对所有 $x, y \in \mathbb{R}^D$ 和任意 $t \in \mathbb{R}$，都有

$|f(t, x) - f(t, y)| \le L|x - y|.$ [1.2]

这一技术限制很重要，但使我们能够只关注证明的关键要素。一般情况的证明可以在 [BEN 10] 或 [ARN 88, Chapter 4] 中找到，稍后我们将介绍一种略有不同的方法，该方法从数值逼近的角度出发。证明的起点是对 [1.1] 进行积分以得到

$y(t) = y_{init} + \int_{t_{init}}^t f(s, y(s)) \, \text{d}s,$ [1.3]

这样，[1.1] 的解 $y$ 被解释为映射

$$
\mathscr{T} : C^0(\mathbb{R}; \mathbb{R}^D) \longrightarrow C^0(\mathbb{R}; \mathbb{R}^D), \qquad [t \mapsto z(t)] \longmapsto \left[ t \mapsto y_{\text{init}} + \int_{t_{\text{init}}}^t f(s, z(s)) \, \mathrm{d}s \right].
$$

的不动点。我们将看到，这种从微分方程到积分方程（[1.3] 的表述）的观点也有助于寻找 [1.1] 解的数值逼近。现在有必要构建一个函数空间和一个范数，以使 $\mathscr{T}$ 成为一个压缩映射。因此，由在 $C^0(\mathbb{R}; \mathbb{R}^D)$ 中给定的 $y_0$ 和 $y_{n+1} = \mathscr{T}(y_n)$ 定义的序列将收敛到 $\mathscr{T}$ 的一个不动点，它将是 [1.1] 的解（皮卡德方法）。我们只关注时间 $t \ge t_{\text{init}}$。我们引入辅助函数

$$
\mathscr{A}(t) = 1 + |y_{\text{init}}| + \int_{t_{\text{init}}}^t |f(s, 0)| \, \mathrm{d}s > 0
$$

并设定

$$
\|y\| = \sup_{t \ge t_{\text{init}}} \left( \frac{e^{-Mt}}{\mathscr{A}(t)} |y(t)| \right)
$$

其中 $M > 0$ 尚待定义。我们将函数子空间 $z \in C^0([t_{\text{init}}, \infty[; \mathbb{R}^D)$ 且 $\|z\| < \infty$ 记为 $\mathscr{E}$。带有范数 $\|\cdot\|$，该空间是完备的。如果 $y = \mathscr{T}(z)$，其中 $z \in \mathscr{E}$，我们可以写成

$$
y(t) = \left( y_{\text{init}} + \int_{t_{\text{init}}}^t f(s, 0) \, \mathrm{d}s \right) + \int_{t_{\text{init}}}^t \left( f(s, z(s)) - f(s, 0) \right) \, \mathrm{d}s
$$

并推导出 $y \in \mathscr{E}$。确实，函数 $t \mapsto y(t)$ 是连续的，并且满足

$$
\frac{e^{-Mt}}{\mathscr{A}(t)} |y(t)| \le 1 + \frac{e^{-Mt}}{\mathscr{A}(t)} \int_{t_{\text{init}}}^t L e^{Ms} \mathscr{A}(s) \times \frac{e^{-Ms}|z(s)|}{\mathscr{A}(s)} \, \mathrm{d}s
\le 1 + \frac{e^{-Mt}}{\mathscr{A}(t)} \int_{t_{\text{init}}}^t L e^{Ms} \mathscr{A}(s) \, \mathrm{d}s \|z\|,
$$

对于每个 $t \ge t_{\text{init}}$。最后，使用分部积分法，我们计算

$$
\frac{e^{-Mt}}{\mathscr{A}(t)} \int_{t_{\text{init}}}^t L e^{Ms} \mathscr{A}(s) \, \mathrm{d}s = \frac{e^{-Mt}}{\mathscr{A}(t)} \frac{L}{M} \int_{t_{\text{init}}}^t \frac{\mathrm{d}}{\mathrm{d}s} (e^{Ms}) \times \mathscr{A}(s) \, \mathrm{d}s
= \frac{L}{M} \times \frac{e^{-Mt}}{\mathscr{A}(t)} \left( e^{Mt} \mathscr{A}(t) - e^{Mt_{\text{init}}} (1 + |y_{\text{init}}|) - \int_{t_{\text{init}}}^t e^{Ms} |f(s, 0)| \, \mathrm{d}s \right) \le \frac{L}{M}.
$$

因此，我们有 \(\|y\| < \infty\)。同样，我们有

$$
\| \mathscr{T}(y) - \mathscr{T}(z) \| \le \frac{e^{-Mt}}{\mathscr{A}(t)} L \int_{t_{\text{init}}}^{t} e^{Ms} \mathscr{A}(s) \times \frac{e^{-Ms}}{\mathscr{A}(s)} |y(s) - z(s)| \, \mathrm{d}s
\le \frac{L}{M} \|y - z\|.
$$

通过选择 \(M > L\)，映射 \(\mathscr{T}\) 在完备空间 \((\mathscr{E}, \|\cdot\|\) 中表现为一个压缩映射。Banach 定理保证了不动点的存在性和唯一性，因为关系 \(y = \mathscr{T}(y)\) 证明了 \(t \mapsto y(t)\) 是一个连续甚至 \(C^1\) 函数，因为 \(f\) 是连续的。我们可以轻松调整证明，以将得到的解扩展到时间 \(t \le t_{\text{init}}\)。有趣的是，通过假设 $f$ 关于状态变量全局利普希茨连续，参见 [1.2]，已经可以直接证明解对任何时间都有定义。这一事实很重要，应当独立予以证明。

## 定理 1.3 (皮卡德-林德勒夫定理，假设 *全局利普希茨连续*)

设 \(f\) 为定义在 \(\mathbb{R} \times \mathbb{R}^D\) 上的连续函数，并满足 [1.2]。那么，对于每个 \(y_{\text{init}} \in \mathbb{R}^D\)，方程 [1.1] 在 \(\mathbb{R}\) 上有一个唯一的 $C^1$ 类解 \(y\)。

现在让我们回到关于函数 \(f\) 正则性的定理 1.1 的评论。首先，在问题 [1.1] 中，如果我们将方程解释为 [1.3]，则关于 \(f\) 在时间变量上连续的假设可以被削弱；只需假设可积性即可。例如，定理 1.3 的证明可以稍作修改，以证明在 \([t_{\text{init}}, \infty[\) 上的连续函数空间中映射 \(\mathscr{T}\) 的不动点的存在性和唯一性，前提是存在 \(t \mapsto L(t)\)，这是一个在 \([t_{\text{init}}, \infty[\) 上局部可积的函数，使得对每个 \(t \ge t_{\text{init}}\) 和所有 \(x, y \in \mathbb{R}^D\)，都有

$|f(t, x) - f(t, y)| \le L(t) |x - y|.$

这一假设推广了 [1.2]（相当于 \(L(t) = L\) 的情况）。因此，我们得到一个作为 [1.3] 解的函数 \(y\)，它是连续的但不一定是 $C^1$，且方程 [1.1] 仅在广义意义下满足。接下来，假设定义在 \(\mathbb{R} \times \mathbb{R}^D\) 上的函数 \(f\) 在 \(\mathbb{R} \times \mathbb{R}^D\) 上仅是连续且有界的（存在 \(C > 0\)，使得对每个 \(t, x\)，都有 \(|f(t, x)| \le C\)）。我们通过为 \(n \in \mathbb{N} \setminus \{0\}\) 定义

\(\rho_n(x) = n^D \rho(nx),\)

来引入一个正则化序列，其中 \(\rho \in C_c^\infty(\mathbb{R}^D)\) 是在 \(\mathbb{R}^D\) 上具有紧支持的光滑函数，使得

\(0 \le \rho(x) \le 1, \quad \int_{\mathbb{R}^D} \rho(x) \, \mathrm{d}x = 1.\)





我们定义

```
\(f_\ell(t, x) = \int_{\mathbb{R}^D} f(t, x - y)\rho_\ell(y) \, \mathrm{d}y = f(t, \cdot) \star \rho_\ell(x).\)
```

（关于这些卷积正则化技术的更多细节，读者可参阅 [GOU 11, 第 4.4 节]。）因此，对于每个固定的 \(\ell\)，\(f_\ell\) 在状态变量上是连续的且全局 Lipschitz，因为通过写出

```
\(\rho_\ell(z_2) - \rho_\ell(z_1) = \int_0^1 \frac{\mathrm{d}}{\mathrm{d}\theta} \left( \rho_\ell(z_1 + \theta(z_2 - z_1)) \right) \mathrm{d}\theta\)
\(= \ell^D \int_0^1 (\nabla \rho) \left( (\ell z_1 + \theta(z_2 - z_1)) \right) \cdot \ell(z_2 - z_1) \, \mathrm{d}\theta\)
```

我们得到

```
\(|f_\ell(t, x) - f_\ell(t, y)| \le \int_{\mathbb{R}^D} |f(t, z)| \left| \int_0^1 (\nabla \rho) \left( \ell(x - z + \theta(y - x)) \right) \right.\)
\(\left. \cdot \ell(x - y) \, \mathrm{d}\theta \, \mathrm{d}\ell^D z \right|\)
\(\le C \ell |x - y| \times \int_0^1 \int_{\mathbb{R}^D} |\nabla \rho(z')| \, \mathrm{d}z' \, \mathrm{d}\theta = C \ell \|\rho\|_{L^1} |x - y|,\)
```

这里我们使用了 Fubini 定理（针对正值积分），然后进行变量变换 \(z' = \ell(x - z - \theta(x - y))\)，\(\mathrm{d}z' = \ell^D \mathrm{d}z\)。根据定理 1.1，对于每个 \(\ell \in \mathbb{N} \setminus \{0\}\)，存在一个 \(C^1\) 类的函数 \(t \mapsto y_\ell(t)\)，其定义域为 \(\mathbb{R}\) 且是以下方程的解

```
\(y'_\ell(t) = f_\ell(t, y_\ell(t)), \quad y_\ell(t_{\text{init}}) = y_{\text{init}}.\)
```

然而，\(f_\ell\) 关于 \(\ell\) 一致有界；特别是，我们有 \(|f_\ell(t, x)| \le C\)。由此，我们推断出对于每个 \(0 < T < \infty\)，集合 \(\{t \in [-T, T] \mapsto y_\ell(t), \ell \in \mathbb{N} \setminus \{0\}\}\) 在 \(C^0([-T, T])\) 中是一致有界且一致等连续的。阿斯科利-阿尔塞拉定理（参见 [GOU 11, 定理 7.49 和示例 7.50]）允许我们提取一个子序列 \((y_{\ell_k})_{k \in \mathbb{N}}\)，其在 \([-T, T]\) 上一致收敛，而 \(\lim_{k \to \infty} \ell_k = +\infty\)。因此我们可以看到

```
\(|f_{\ell_k}(s, y_{\ell_k}(s)) - f(s, y(s))| \le \int_{\mathbb{R}^D} |f(s, y_{\ell_k}(s) - z/\ell_k) - f(s, y(s))| \, \rho(z) \, \mathrm{d}z.\)
```

由于 \(y_{\ell_k}(s)\) 趋向于 \(y(s)\) 且 \(f\) 是连续的，被积函数在 \(k \to \infty\) 时趋向于 0，而且，它仍然被 \(2C\rho(z) \in L^1(\mathbb{R}^D)\) 主导。勒贝格定理蕴含 \(\lim_{k \to \infty} f_{\ell_k}(s, y_{\ell_k}(s)) = f(s, y(s))\)。在积分关系

\(y_{\ell_k}(t) = y_{\text{init}} + \int_{t_{\text{init}}}^t f_{\ell_k}(s, y_{\ell_k}(s)) \, \mathrm{d}s,\)

中令 \(k\) 趋向于 \(+\infty\)，对于每个 \(t \in [-T, T]\)，其中 \(t_{\text{init}} < T < \infty\)，根据勒贝格定理，我们得到

\(y(t) = y_{\text{init}} + \int_{t_{\text{init}}}^t f(s, y(s)) \, \mathrm{d}s\)

最后我们可以得出 \(y\) 是 [1.1] 的解。因此，\(f\) 的连续性足以证明方程 [1.1] 存在解。这就是柯西-佩亚诺定理。然而，解通常不是唯一的。在维度 \(D=1\) 中，一个简单的反例由方程给出

\(y'(t) = \sqrt{y(t)}, \quad y(0) = 0.\)

很明显，\(t \mapsto y(t) = 0\) 是 \(\mathbb{R}\) 上的一个解。但它不是唯一的，因为 \(t \mapsto z(t) = t^2/4\) 也是一个解。定理 1.1 的假设不满足，因为 \(y \mapsto \sqrt{y}\) 是连续的，但在 \(y=0\) 附近不是 Lipschitz 的（其导数为 \(\frac{1}{2\sqrt{y}}\)，当 \(y \to 0\) 时趋向于 \(+\infty\)）。

因此，我们注意到，仅 \(f\) 在状态变量上的连续性不足以保证像定理 1.1 那样强的存在-唯一性声明为真，如示例 \(f(t, y) = \sqrt{y}\) 所示。然而，我们可以稍微放宽定理 1.1 中关于状态变量正则性的假设，并证明微分问题解的存在-唯一性。有时，像这样的更复杂的声明是必要的。我们将详细研究其中一个示例。以下声明在不可压缩流体力学方程的分析中至关重要 [CHE 95]。

## 定义 1.1

设 \(\mu : [0, \infty[ \to [0, \infty[\) 为一个连续且严格递增的函数，满足 \(\mu(0) = 0\)。我们用 \(C_\mu(\Omega)\) 表示在 \(\Omega\) 上连续且存在 \(C > 0\) 使得

\(|u(x) - u(y)| \leq C \mu(|x - y|)\)

对所有 \(x, y \in \Omega\) 成立的函数 \(u\) 的集合。\(C_\mu(\Omega)\) 是关于范数

\(\|u\|_\mu = \|u\|_{L^\infty} + \sup_{x \neq y} \frac{|u(x) - u(y)|}{\mu(|x - y|)}.\)

的 Banach 空间。

因此，将方程 [1.1] 的右边视为“状态变量上的函数，时间变量作为参数”是方便的。对于（几乎）每个 \(t \in I\)，我们假设 \(y \mapsto f(t, y)\) 是 \(C_{\mu}(\Omega; \mathbb{R}^d)\) 中的一个函数。当存在一个严格正值的 \(L \in L^1(I)\)，使得对所有 \(x, y \in \Omega\)

\( |f(t, x)| \le L(t), \quad |f(t, x) - f(t, y)| \le L(t) \mu(|x - y|). \) [1.4]

时，我们说 \(f \in L^1(I; C_{\mu}(\Omega))\)。

## 定理 1.4 (Osgood 定理)

设 \(\mu : [0, \infty[ \to [0, \infty[\) 为一个连续且严格递增的函数，满足 \(\mu(0) = 0\)。进一步假设

\( \int_0^\infty \frac{ds}{\mu(s)} = +\infty. \) [1.5]

设 \(I\) 为包含 \(t_{\text{init}}\) 的 \(\mathbb{R}\) 的一个区间，且 \(f \in L^1(I; C_{\mu}(\Omega))\)。那么，对于每个 \(y_{\text{init}} \in \Omega\)，存在一个包含 \(t_{\text{init}}\) 的区间 \(\mathscr{S} \subset I\)，使得方程 [1.1] 在 \(\mathscr{S}\) 上有一个唯一解 \(t \mapsto y(t)\)。方程 [1.1] 理解为满足 [1.3] 的意义。（我们称 \(y\) 为 [1.1] 的一个 *温和解*.）

## 证明

事实上，这一声明涉及两个性质略有不同的问题。我们可以轻松调整柯西-佩亚诺定理的证明，以在简单假设 \(f \in L^1(I; C(\Omega))\) 下证明 [1.3] 存在一个连续解。然而，这并不能证明唯一性，仅凭 \(f\) 的连续性就被发现是错误的。将唯一性扩展到满足 [1.4] 的函数是 [OSG 98] 的结果。另一个问题是证明皮卡德迭代序列的收敛性。给定 \(y_0 \in C^0([t_{\text{init}}, \infty[)\)，则

\( y_{k+1}(t) = y_{\text{init}} + \int_{t_{\text{init}}}^t f(s, y_k(s)) \, \mathrm{d}s, \) [1.6]

收敛到 [1.3] 的一个（因此是 *唯一*）解。这一问题在 [WIN 46] 中也有研究。

让我们首先证明唯一性。假设 [1.3] 有两个解 \(y_1\) 和 \(y_2\)，并定义 \(z = |y_2 - y_1|\)。因此，对于 \(t \ge t_{\text{init}}\)，我们得到

\( 0 \le z(t) \le \int_{t_{\text{init}}}^t L(s) \, \mu(z(s)) \, \mathrm{d}s, \quad z(t_{\text{init}}) = 0. \)

然后我们关注函数 \(\alpha : [t_{\text{init}}, \infty[ \to [0, \infty[\)，使得

\( 0 \le \alpha(t) \le \alpha_0 + \int_{t_{\text{init}}}^t L(s) \, \mu(\alpha(s)) \, \mathrm{d}s. \)

首先假设 \(\alpha_0 > 0\)。我们定义

$\Omega : t \in [t_{\text{init}}, \infty[ \longrightarrow \int_{t_{\text{init}}}^t L(s) \mu(\alpha(s)) \, \mathrm{d}s.$

这个函数是连续的、非负的，并满足 \(\Omega(t_{\text{init}}) = 0\)。此外，由于 \(\Omega\) 被定义为正函数的积分，它是非递减的，因此几乎处处可微，且

$0 \le \Omega'(t) = L(t) \, \mu(\alpha(t)) \le L(t) \, \mu(\alpha_0 + \Omega(t))$

因为 \(L(t) \ge 0\) 且 \(\mu\) 是非递减的。由于 \(\alpha_0 + \Omega(t) \ge \alpha_0 > 0\) 且 \(\mu\) 是严格递增的，我们有 \(\mu(\alpha_0 + \Omega(t)) > \mu(0) = 0\)，使得以下关系成立：

$\int_{t_{\text{init}}}^t \frac{\Omega'(s)}{\mu(\alpha_0 + \Omega(s))} \, \mathrm{d}s \le \int_{t_{\text{init}}}^t L(s) \, \mathrm{d}s.$

回顾 \(\Omega(t_{\text{init}}) = 0\)，并进行变量变换 \(\sigma = \alpha_0 + \Omega(s)\)，\(\mathrm{d}\sigma = \Omega'(s) \, \mathrm{d}s\)，它变为

$\int_{\alpha_0}^{\alpha_0 + \Omega(t)} \frac{\mathrm{d}\sigma}{\mu(\sigma)} = \int_{t_{\text{init}}}^t \frac{\Omega'(s)}{\mu(\alpha_0 + \Omega(s))} \, \mathrm{d}s \le \int_{t_{\text{init}}}^t L(s) \, \mathrm{d}s.$

特别是，函数 \(t \mapsto z(t) = |y_2(t) - y_1(t)|\) 对于任何 \(\alpha_0 > 0\) 都满足此关系。假设 \(z\) 不等于零。在这种情况下，我们可以找到 \(t_* > t_{\text{init}}\)，\(\eta > 0\)，使得 \(z(t) > 0\) 在形如 \([t_* - \eta, t_*] \subset [t_{\text{init}}, t_*]\) 的区间上。相应地，与 \(\alpha = z\) 关联的函数 \(\Omega\) 在 \(t_*\) 处严格为正。我们得到

$\int_{\alpha_0}^{\Omega(t_*)} \frac{\mathrm{d}\sigma}{\mu(\sigma)} \le \int_{\alpha_0 + \Omega(t_*)}^{\alpha_0 + \Omega(t_*)} \frac{\mathrm{d}\sigma}{\mu(\sigma)} \le \int_{t_{\text{init}}}^{t_*} L(s) \, \mathrm{d}s$

对于每个 \(0 < \alpha_0 < \Omega(t_*)\)，回顾 \(L\) 是可积的。令 \(\alpha_0\) 趋向于 0，我们被引向与 [1.5] 矛盾。

然后我们考察由 [1.6] 定义的序列 \((y_k)_{k \in \mathbb{N}}\) 的行为。我们首先检查，当 \(T\) 足够小时，该序列定义良好并在 \(C([t_{\text{init}}, T])\) 中保持有界：我们设定 \(M > 0\) 并证明对于每个 \(k \in \mathbb{N}\) 和 \(t \in [t_{\text{init}}, T]\)，

\(|y_k(t) - y_{\text{init}}| \le M.\)





确实，我们有

$$|y_{k+1}(t) - y_{\text{init}}| = \left| \int_{t_{\text{init}}}^{t} \left\{ (f(s, y_k(s)) - f(s, y_{\text{init}})) + f(s, y_{\text{init}}) \right\} \, \mathrm{d}s \right| \le \int_{t_{\text{init}}}^{t} L(s) (\mu(|y_k(s) - y_{\text{init}}|) + 1) \, \mathrm{d}s.$$

如果 $|y_k(t) - y_{\text{init}}| \le M$，对于给定的 $M > 0$，由于 $\mu$ 是递增的，则有

$$|y_{k+1}(t) - y_{\text{init}}| \le (\mu(M) + 1) \int_{t_{\text{init}}}^{T} L(s) \, \mathrm{d}s$$

对所有 $t_{\text{init}} \le t \le T$ 成立。现在我们引入 $T > 0$，使得

$$(\mu(M) + 1) \int_{t_{\text{init}}}^{T} L(s) \, \mathrm{d}s < M,$$

这是允许的，因为 $\lim_{T \to t_{\text{init}}} \int_{t_{\text{init}}}^{T} L(s) \, \mathrm{d}s = 0$。基于这一初步结果，我们注意到对于所有整数 $k, p$ 和 $t \in [t_{\text{init}}, T]$，

$$|y_{k+p}(t) - y_k(t)| \le \int_{t_{\text{init}}}^{t} L(s) \mu(|y_{k+p-1}(s) - y_{k-1}(s)|) \, \mathrm{d}s.$$

由于 $\mu$ 是单调的，我们可以说 $z_k(t) = \sup_p |y_{k+p}(t) - y_k(t)|$ 满足

$$0 \le z_k(t) \le \int_{t_{\text{init}}}^{t} L(s) \mu(z_{k-1}(s)) \, \mathrm{d}s.$$

将法图引理 [GOU 11, lemma 3.27] 应用于正函数序列 $\mu(2M) - \mu(z_k(t))$，我们可以推断 $Z(t) = \limsup_{k \to \infty} z_k(t)$ 满足

$$0 \le Z(t) \le \int_{t_{\text{init}}}^{t} L(s) \mu(Z(s)) \, \mathrm{d}s.$$

证明 [1.3] 解唯一性所用的相同推理在此适用，并使我们能够得出结论：$Z(t) = 0$ 在 $[t_{\text{init}}, T]$ 上。因此，$(y_k)_{k \in \mathbb{N}}$ 是完备空间 $C([t_{\text{init}}, T])$ 中的柯西序列。该序列在 $[t_{\text{init}}, T]$ 上具有一致收敛的极限 $y$。通过在 [1.6] 中令 $k \to \infty$，我们实际上表明 $y$ 满足 [1.3]。

### 1.1.2. 最大解的概念

重要的是要回顾，定理 1.1 仅确保 [1.1] 在初始时间 $t_{\text{init}}$ 邻域内定义的解的存在性。这是一个固有的局部结果。需要额外信息来证明解是全局定义的。关于状态变量的全局利普希茨连续函数 $f$ 的情况是 [1.1] 的解对所有时刻都定义的那些特殊情况之一。然而，在维度 $D=1$ 中，以下示例

\( y'(t) = y^2(t), \quad y(t_{\text{init}}) = y_{\text{init}} \)

表明解可以在有限时间内爆炸，即使第二成员 $f$ 是 $\mathbb{R} \times \Omega^D$ 上的 $C^1$ 类函数。在这种情况下，我们实际上有

\( y(t) = \frac{1}{1/y_{\text{init}} - (t - t_{\text{init}})} \)

因此它在 $T^* = t_{\text{init}} + 1/y_{\text{init}}$ 之后未定义。

因此，为 [1.1] 定义解需要确定包含 $t_{\text{init}}$ 的区间 $\mathscr{S}$ 以及在 $\mathscr{S}$ 上定义的函数 $y$（值在 $\Omega$ 中）。给定 [1.1] 的两个解 $(\tilde{\mathscr{S}}, \tilde{y})$ 和 $(\mathscr{S}, y)$，如果

\( \mathscr{S} \subset \tilde{\mathscr{S}} \quad \text{and} \quad \tilde{y}|_{\mathscr{S}} = y. \)

我们说 $(\tilde{\mathscr{S}}, \tilde{y})$ 是一个最大解，如果解 $(\tilde{\mathscr{S}}, \tilde{y})$ 只能由其自身扩展。

命题 1.1.-- 设 $f$ 满足定理 1.1 的假设。对于每个 $t_{\text{init}} \in I$ 和 $y_{\text{init}} \in \Omega$，存在 [1.1] 的唯一最大解 $(\tilde{\mathscr{S}}, \tilde{y})$，且 $\mathscr{S} \subset I$ 是 $\mathbb{R}$ 的一个开区间。

证明.-- [1.1] 的解集 $(\mathscr{S}, y)$ 至少包含 $\{(t_{\text{init}}, y_{\text{init}})\}$。让我们考虑两个解 $(\tilde{\mathscr{S}}, \tilde{y})$ 和 $(\mathscr{S}, y)$。特别是，$\tilde{\mathscr{S}}$ 和 $\mathscr{S}$ 是包含 $t_{\text{init}}$ 的两个区间。令 $\mathscr{J} = \tilde{\mathscr{S}} \cap \mathscr{S}$。那么，$\mathscr{J} \subset I \subset \mathbb{R}$ 也是至少包含 $t_{\text{init}}$ 的一个区间，并且我们有 $\tilde{y}(t_{\text{init}}) = y(t_{\text{init}})$。令 $\mathscr{W} = \{t \in \mathscr{J}, \tilde{y}(t) = y(t)\}$。根据定理 1.1，$\mathscr{W}$ 是包含 $t_{\text{init}}$ 的 $\mathbb{R}$ 的开集（存在微分方程的一个解，初始值为 $y(t) = \tilde{y}(t)$），它在开区间 $]t - \eta, t + \eta[$ 上唯一确定，其中 $\eta$ 取决于 $(t, y(t))$。由于 $y$ 和 $\tilde{y}$ 本身是这个问题的解，我们有对于每个 $s \in ]t - \eta, t + \eta[$，$y(s) = \tilde{y}(s)$...

3 对于 $y_{\text{init}} > 0$（分别 $y_{\text{init}} < 0$），该公式仅对 $t < T^*$（分别 $t > T^*$）有意义。

然而，$\mathscr{W}$ 也由函数 $\bar{y}$ 和 $y$ 的连续性在 $\mathscr{J}$ 中是闭集：如果 $(t_n)_{n \in \mathbb{N}}$ 是 $\mathscr{W}$ 元素的一个序列，趋于 $t \in \mathscr{J}$，则 $\bar{y}(t) = y(t)$ 且 $t \in \mathscr{W}$（我们也可以注意到，$\mathscr{W}$ 是连续函数 $y - \bar{y}$ 的闭集 $\{0\}$ 的原像）。由此，根据 $\mathbb{R}$ 连通集的刻画，$\mathscr{W} = \mathscr{J}$。我们定义 $\mathscr{Y}$ 为可以定义 [1.1] 解的所有区间的并集。对于 $t \in \mathscr{Y}$，存在 [1.1] 在 $s=t$ 邻域内定义的唯一解 $s \mapsto y(s)$；因此我们定义 $\bar{y}(t) = y(t)$。按构造，$(\mathscr{Y}, \bar{y})$ 是 [1.1] 的最大解。

我们引入集合

$\mathscr{A} = \{T > 0, \text{ such that there exists a solution } y_T \text{ of } [1.1] \text{ which satisfies } y_T(t_{\text{init}}) = y_{\text{init}} \text{ and is defined on } [t_{\text{init}}, t_{\text{init}} + T] \subset I \}.$

根据定理 1.1，$\mathscr{A}$ 非空。我们定义

$T^* = \sup \mathscr{A} = \sup \mathscr{W}.$

设 $T, T' \in \mathscr{A}$ 且 $T' < T^*$。根据与点 $(t_{\text{init}}, y_{\text{init}})$ 关联的微分方程解的唯一性，可知 $([t_{\text{init}}, t_{\text{init}} + T], y_T)$ 扩展了 $([t_{\text{init}}, t_{\text{init}} + T'], y_{T'})$；特别是，$\mathscr{A}$ 是一个区间。设 $t_{\text{init}} < t < t_{\text{init}} + T^*$。那么，存在 $T \in \mathscr{A}$，使得 $t < T + t_{\text{init}} < T^* + t_{\text{init}}$ 且 $y_T$ 是在 $[t_{\text{init}}, t_{\text{init}} + T]$ 上定义的 [1.1] 的唯一解。因此，我们得出结论：存在与 $(t_{\text{init}}, y_{\text{init}})$ 关联且在区间 $[t_{\text{init}}, t_{\text{init}} + T^*]$ 上定义的 [1.1] 的唯一解，该区间是 $[t_{\text{init}}, +\infty[ \cap I$ 的一个开集。最后，如果 $T^*$ 是 $\mathscr{A}$ 的一个有限元素，则 $(T^*, \bar{y}(T^*)) \in I \times \Omega$ 且定理 1.1 将解扩展到 $T^*$ 之外。我们得出结论：$\mathscr{A}$ 是一个开区间。

注释.-- 一个允许我们估计解的重要特殊情况是存在“静止点”。确实，如果对于每个 $t \in I$ 都有 $f(t, x_0) = 0$，那么常函数 $t \mapsto x_0$ 是 [1.1] 的一个解，其中 $y_{\text{init}} = x_0$ 是初始数据（对于任何初始时间 $t_{\text{init}}$）。唯一性意味着 [1.1] 的其他任何解都不能通过 $x_0$。

设 $(\mathscr{Y}, \bar{y})$ 为 [1.1] 的最大解。我们可以写 $\mathscr{A} = ]T_*, T^*[$。如果 $T^*$ 有限，我们称相关集合为右端

$\omega^* = \{b \in \Omega \text{ such that there exists a sequence } (t_n)_{n \in \mathbb{N}} \text{ satisfying } t_n \in I, \lim_{n \to \infty} t_n = T^* \text{ and } \lim_{n \to \infty} y(t_n) = b \}.$

然后我们将 $\mathscr{A}$ 与问题 [1.1] 的数据定义集 $I$ 进行比较。





### 定理 1.5. 我们有

$(T^*, \omega^*) \subset \overline{T \times \Omega} \quad I \times \partial \Omega = \partial(I \times \Omega),$

以及关于“左端”的类似定义和结果。

证明.– 假设 $T^* < \infty$ 且 $\omega^* \neq \emptyset$，即 $b \in \omega^*$。按定义，我们总有 $(T^*, b) \in \overline{I \times \Omega}$。更具体地说，如果我们将 [1.1] 的极大解记为 $(T_*(t,y), T^*(t,y))$，则存在一个序列 $(t_n)_{n \in \mathbb{N}}$，使得

$(t_n, y(t_n)) \in I \times \Omega, \quad \lim_{n \to \infty} t_n = T^*, \quad \lim_{n \to \infty} y(t_n) = b.$

假设 $T^* \in I$ 且 $\omega^* \in \Omega$。因此我们可以找到 $\tau, r > 0$，使得

- $\mathscr{C} = [T^* - \tau, T^* + \tau] \times B(b, r) \subset I \times \Omega;$
- 对于每个 $(t, y) \in \mathscr{C}$，有 $|f(t, y)| \le M$ 且 $r > 2M\tau$；
- $f$ 在状态变量上在 $\mathscr{C}$ 上局部利普希茨连续。

我们定义 $\mathscr{C}' = [T^* - \tau/3, T^* + \tau/3] \times \overline{B(b, r/3)}$。然后，鉴于 $(s, z) \in \mathscr{C}'$，我们可以看到 $\mathscr{C}'' = [s - 2\tau/3, s + 2\tau/3] \times \overline{B(z, 2r/3)}$。按构造，我们有 $\mathscr{C}'' \subset \mathscr{C}' \subset \mathscr{C}$。局部存在定理保证存在一个函数 $t \mapsto \psi(t)$，定义在 $s$ 的一个邻域 $\mathscr{J}$ 上，它是 $\psi'(t) = f(t, \psi(t))$ 的一个解，且 $\psi(s) = z$。此外，可以选择这样的邻域，使得对于每个 $t \in \mathscr{J}$，都有 $(t, \psi(t)) \in \mathscr{C}''$。

此外，存在一个整数 $N$，使得 $|t_N - T^*| \le \tau/3$ 且 $|y(t_N) - b| \le r/3$，$(t_N, y(t_N)) \in \mathscr{C}'' \subset \mathscr{C}'$。我们可以找到一个函数 $t \mapsto \psi(t)$，满足 $\psi'(t) = f(t, \psi(t))$ 且 $\psi(t_N) = y(t_N)$。通过写出

$\psi(t) = y(t_N) + \int_{t_N}^t f(s, \psi(s)) \, \mathrm{d}s,$

我们可以看到，如果 $|t - t_N| \le 2\tau/3$，

$|\psi(t) - b| \le |y(t_N) - b + \int_{t_N}^t f(s, \psi(s)) \, \mathrm{d}s| \le |y(t_N) - b| + M|t - t_N| \le r/3 + 2M\tau/3 < 2r/3.$

也就是说，$\psi(t) \in \overline{B(b, 2r/3)}$，$(t, \psi(t)) \in \mathscr{C}''$。由此可知，$\psi$ 在区间 $[t_N - 2\tau/3, t_N + 2\tau/3]$ 上定义。

我们有微分方程 \( y'(t) = f(t, y(t)) \) 的两个解，它们在时刻 \( t_N \) 处通过 \( y(t_N) \)：极大解 \( y \) 和刚刚给出的解 \(\psi\)。根据唯一性，它们必须是同一个。然而，\( T^* < t_N + 2\tau/3 \)，所以我们本可以扩展极大解，这产生了一个矛盾。

定理 1.5 的表述可能有点晦涩，但可以推导出一些更实用的表述。

### 推论 1.11. 如果 \( T^* < \infty\)，则

- 要么 \( y'(t) = f(t, y(t)) \) 在 $T^*$ 的一个邻域内无界，
- 要么当 $t \to T^*$ 时，$t \to y(t)$ 有一个极限 $b \in \mathbb{R}^D$，且 $(T^*, b) \notin I \times \Omega$。

证明.– 假设 $T^*$ 是有限的，且 $t \to y(t) = f(t, y(t))$ 被 $M > 0$ 有界。由此可知 $|y(t) - y(s)| \le M|t - s|$。因此我们可以推断，对于每个收敛到 $T^*$ 的序列 $(t_n)_{n \in \mathbb{N}}$，$(y(t_n))_{n \in \mathbb{N}}$ 是一个柯西序列，因此有一个极限。此外，这个极限不依赖于所考虑的序列。换句话说，存在一个 $b \in \mathbb{R}^D$，使得 $\lim_{t \to T^*} y(t) = b$。定理 1.5 保证 $(T^*, b) \notin I \times \Omega$。这个结果很微妙：不能保证 $y$ 在 $T^*$ 处不可通过连续性扩展，并且，由此， $f(t, y)$ 可以在 $(T^*, b)$ 处通过连续性扩展。

### 推论 1.2 (爆破准则). 如果 $f$ 定义在 $\mathbb{R} \times \mathbb{R}^D$ 上，并且端点 $T$ 或 $T^*$ 中的一个（记为 $\tilde{T}$）是有限的，则 $\lim_{t \to \tilde{T}} |y(t)| = +\infty$。

证明.– 设 $(t_n)_{n \in \mathbb{N}}$ 为收敛到 $T^* < \infty$ 的序列，使得 $(y(t_n))_{n \in \mathbb{N}}$ 保持有界。我们可以提取一个子序列，使得 $\lim_{k \to \infty} y(t_{n_k}) = b \in \mathbb{R}^D$。根据定理 1.5，$(T^*, b)$ 不在 $f$ 的定义域内。然而，由于定义域是整个空间 $\mathbb{R} \times \mathbb{R}^D$，我们得到了一个矛盾。

为心中准备一些简单且具有代表性的例子，以应对可能出现的各种情况（一维情况下）是有用的：

- 函数 $f(t, y) = y^2$ 定义在整个 $\mathbb{R}$ 上；它是局部但不是全局利普希茨连续的。(1.1) 的解并非对所有时间都有定义：存在一个有限寿命 $T^*(y_{\text{init}})$，且 $\lim_{t \to T^*} y(t) = +\infty$。
- 对于 $f(t, y) = -1/y$，我们有 $I \times \Omega = \mathbb{R} \times (\mathbb{R} \setminus \{0\})$。对于 $t_{\text{init}} = 0$ 和 $y_{\text{init}} > 0$，我们得到 $y(t) = \sqrt{y_{\text{init}}^2 - 2t}$：未来寿命 $T^*(y_{\text{init}})$ 是有限的，且 $\lim_{t \to T^*} y(t) = 0$，位于 $f$ 的定义域边缘。此外，我们有 $\lim_{t \to T^*} y'(t) = -\infty$。
- 函数 $f(t, y) = \sqrt{y}$ 在 $\mathbb{R} \times \Omega$ 上局部利普希茨连续，其中 $\Omega = ]0, \infty[$，并且对于每个 $t \in \mathbb{R}$，在 $(t, 0)$ 处连续。对于 $t_{\text{init}} = 0$ 和 $y_{\text{init}} > 0$，我们得到 $y(t) = (\sqrt{y_{\text{init}}} + t/2)^2$。未来寿命 $T^*(y_{\text{init}})$ 是无限的，但过去寿命 $T_*(y_{\text{init}})$ 是有限的，且 $\lim_{t \to T_*(y_{\text{init}})} y(t) = 0$，位于 $f$ 的定义域边缘。这里我们有 $\lim_{t \to T^*(y_{\text{init}})} y(t) = 0$。
- 函数 $f(t, y) = \sin(1/y)$ 在 $\mathbb{R} \times \Omega$ 上局部利普希茨连续，其中 $\Omega = \mathbb{R} \setminus \{0\}$，并且不能在 $0$ 处通过连续性扩展。由于该函数有界，如果 [1.1] 的极大解的寿命 $T^*$ 是有限的，那么当 $t \to T^*$ 时，$y(t)$ 应该趋于 0。然而，每个初始值 $y_{\text{init}} > 0$ 都可以被形式为 $\frac{1}{k\pi}$ 的平衡点从上方和下方界定。因此，极大解在全局上有定义：$T^*(y_{\text{init}}) = +\infty$。

根据推论 1.2，为了确立 [1.1] 的极大解对所有时间都有定义，只需提供排除解爆破可能性的估计即可。获得此类估计的一个非常有用的工具如下。

### 引理 1.1 (Grönwall 引理). 设 $\alpha_0 \in \mathbb{R}$，且 $a, b$ 和 $\alpha$ 为 $[0, T]$ 上的连续实值函数，$0 < T < \infty$，且对所有 $t \in [0, T]$ 有 $a(t) \ge 0$。假设

$$\alpha(t) \le \alpha_0 + \int_0^t a(s)\alpha(s) \, ds + \int_0^t b(s) \, ds$$

对 $0 \le t \le T$ 成立。那么，我们有

$$\alpha(t) \le \alpha_0 \exp\left(\int_0^t a(s) \, ds\right) + \int_0^t b(s) \exp\left(\int_s^t a(\sigma) \, d\sigma\right) \, ds.$$ [1.7]

证明.– 我们将 [1.7] 中的主函数记为 $\beta(t)$，它是一个可微函数，满足

$$\beta'(t) = a(t)\beta(t) + b(t), \quad \beta(0) = \alpha_0.$$

我们设 $\delta(t) = \beta(t) - \alpha(t)$，并希望证明它是正值的。现在，我们有

$$\delta(t) = \beta(0) + \int_0^t \beta'(s) \, ds - \alpha(t)$$
$$= \alpha_0 + \int_0^t (a(s)\beta(s) + b(s)) \, ds - \alpha(t) \ge \int_0^t a(s)\delta(s) \, ds.$$

我们将右边项记为 $\Delta(t)$，它是一个可微函数，满足

$$\Delta'(t) = a(t)\delta(t) \ge a(t)\Delta(t)$$

因为 $a(t) \ge 0$，且 $\Delta(0) = 0$。由此可知

\[
\frac{d}{dt} \left( \exp \left( - \int_0^t a(s) \, ds \right) \Delta(t) \right) = \exp \left( - \int_0^t a(s) \, ds \right) \left[ \Delta'(t) - a(t) \Delta(t) \right] \ge 0.
\]

这意味着

\[
\exp \left( - \int_0^t a(s) \, ds \right) \Delta(t) \ge \Delta(0) = 0
\]

且 $\Delta(t) \ge 0$。最后，我们得出结论 $\delta(t) \ge \Delta(t) \ge 0$。

### 推论 1.3. 设 $f$ 为定义在 $\mathbb{R} \times \mathbb{R}^D$ 上的连续局部利普希茨函数。假设存在 $M > 0$，使得对所有 $t, y$，都有 $|f(t,y)| \le M(1 + |y|)$。那么，[1.1] 的极大解在整个 $\mathbb{R}$ 上有定义。

证明.– 极大解满足以下估计，对于 $t > t_{\text{init}}$，

\[
|y(t)| \le |y_{\text{init}}| + \int_{t_{\text{init}}}^t |f(s, y(s))| \, ds \le |y_{\text{init}}| + M \int_{t_{\text{init}}}^t (1 + |y(s)|) \, ds.
\]

Grönwall 引理允许我们推断

\[
|y(t)| \le e^{M(t-t_{\text{init}})} \left( |y_{\text{init}}| + M(t-t_{\text{init}}) \right).
\]

这个估计排除了解在有限时间内爆炸的可能性。

### 1.1.3. 常系数线性系统

对于常系数线性系统，解可以用矩阵指数表示：方程

\[
y'(t) = Ay(t) + b(t), \quad y(0) = y_{\text{init}} \qquad [1.8]
\]

的解为

\[
y(t) = e^{At} y_{\text{init}} + \int_0^t e^{A(t-s)} b(s) \, ds
\]

其中

\[
e^{At} = \sum_{k=0}^\infty \frac{(At)^k}{k!}.
\]

该公式允许我们确定解的定性性质。在某些情况下，特别是对于小维数，它允许我们找到显式表达式。该过程依赖于 Jordan–Chevalley 分解（例如，参见 [SER 01, Prop. 2.7.2]）。




定理 1.6（Jordan-Chevalley 分解）。- 每个矩阵 $A \in \mathcal{M}_N(\mathbb{C})$ 都可以写成 $A = D + N$ 的形式，其中 $D$ 在 $\mathbb{C}$ 上可对角化，$N$ 是幂零矩阵且 $DN = ND$。

我们将 $D$ 的特征值 $\lambda_1, ..., \lambda_N$ 按其重数重复列出，并令 $p+1$ 为 $N$ 的幂零指数。由于 $D$ 和 $N$ 可交换，我们可以写成

```
$e^{At} = e^{(D+N)t} = e^{Dt} e^{Nt} = P \text{diag}(e^{\lambda_1 t}, ..., e^{\lambda_N t}) P^{-1} \left( \mathbb{I} + tN + \frac{t^2 N^2}{2!} + ... + \frac{t^p N^p}{p!} \right)$.
```

该方法可用于“小”系统：一旦已知矩阵 $A$ 的特征值、特征向量和广义特征向量，我们就能得到 $e^{At}$ 的显式表达式。更一般地，矩阵的谱性质体现在 [18] 的解的定性行为中。为了说明这种关系，我们回顾以下概念和记号：

- 当 $E_\lambda = \text{Ker}(A - \lambda \mathbb{I}) \neq \{0\}$ 时，$\lambda \in \mathbb{C}$ 是 $A$ 的一个特征值，该向量子空间称为*与特征值* $\lambda$ *相关的特征空间*。

- 我们还定义与特征值 $\lambda$ 相关的*广义特征空间*：$\tilde{E}_\lambda = \text{Ker}((A - \lambda \mathbb{I})^k)$，其中 $k$ 是最大整数，使得

```
$\text{Ker}((A - \lambda \mathbb{I})^{k-1}) \subset \text{Ker}((A - \lambda \mathbb{I})^k), \text{Ker}((A - \lambda \mathbb{I})^{k-1}) \neq \text{Ker}((A - \lambda \mathbb{I})^k)$.
```

- $E_\lambda$ 的维数是特征值 $\lambda$ 的*几何重数*，$\tilde{E}_\lambda$ 的维数是特征值 $\lambda$ 的*代数重数*。当两个值相同且 $k > 1$ 时，$\lambda$ 被称为半单特征值；如果 $\text{dim}(\tilde{E}_\lambda) = \text{dim}(E_\lambda) = 1$，则 $\lambda$ 被称为单特征值。$\lambda$ 的代数重数实际上由其作为矩阵 $A$ 的特征多项式 $\mu \mapsto \det(A - \mu \mathbb{I})$ 的根的阶次给出。

- 可以分解 $\mathbb{C}^N = \oplus_{\lambda \in \sigma(A)} \tilde{E}_\lambda$，其中 $\sigma(A)$ 是 $A$ 的特征值集合（谱）。特别是，如果所有特征值都是半单的，那么矩阵 $A$ 可对角化。

注。- 在确定矩阵的 Jordan-Chevalley 分解时，最好避免草率下结论。例如，人们可能会想要分解

```
$A = \begin{pmatrix} 2 & 3 \\ 0 & 4 \end{pmatrix} = \underbrace{\begin{pmatrix} 2 & 0 \\ 0 & 4 \end{pmatrix}}_D + \underbrace{\begin{pmatrix} 0 & 3 \\ 0 & 0 \end{pmatrix}}_N$。
```

这确实是一个“对角（可对角化）+幂零”分解，但这些矩阵不交换：

```
DN = \begin{pmatrix} 0 & 6 \\ 0 & 0 \end{pmatrix}, \quad ND = \begin{pmatrix} 0 & 12 \\ 0 & 0 \end{pmatrix}.
```

实际上，矩阵 $A$ 有两个不同的特征值 2 和 4，因此它是可对角化的。它与下列矩阵相似：

```
A' = \begin{pmatrix} 2 & 0 \\ 0 & 4 \end{pmatrix}
```

基变换矩阵为

```
P = \begin{pmatrix} 1 & 1 \\ 0 & 2/3 \end{pmatrix}.
```

定理 1.7。—— 映射 \( t \mapsto e^{tA} \) 在 \( [0, \infty[\) 上有界，当且仅当 $A$ 的所有特征值的实部均为负或零，且纯虚特征值是半单的。此外，如果 $A$ 的所有特征值的实部均为严格负，则当 $t \to \infty$ 时，$e^{tA}$ 趋于 0。

证明。—— 我们将 $A$ 的不同特征值记为 \( \lambda_1, ..., \lambda_p \)，并引入投影算子 \( P_j \)，将空间投影到 \( \tilde{E}_{\lambda_j} \) 上，与 \( \oplus_{k \neq j} \tilde{E}_{\lambda_k} \) 平行。因此，对于每个 \( j \in \{1, ..., p\} \)，我们可以找到一个整数 \( k_j \)，使得

```
(A - \lambda_j I)^{k_j} P_j = 0,
```

单位矩阵可以写成投影算子之和

```
\mathbb{I} = \sum_{j=1}^p P_j.
```

于是我们可以写成

```
e^{tA} = e^{t \sum_{j=1}^p P_j} = \sum_{j=1}^p e^{\lambda_j t} e^{(A - \lambda_j I)} P_j
= \sum_{j=1}^p e^{\lambda_j t} \left( \sum_{\ell=0}^\infty \frac{t^\ell}{\ell!} (A - \lambda_j I)^\ell \right) P_j.
```

如果对每个 \( j \in \{1, ..., p\} \) 都有 \(\text{Re}(\lambda_j) < 0\)，则根据 [1.9]，该量在 \( t \to \infty \) 时趋于 0。剩下需要研究的是 $A$ 具有实部为零的特征值的情况。如果这些特征值是半单的，则与它们相关的指数 \( k_j \) 为 \( k_j = 1 \)，我们可以推断对于每个 \( t \ge 0 \)，\( e^{tA} \) 都是有界的。

反之，假设存在一个特征值 \( \lambda \)，使得 Re($\lambda$) > 0。令 \( v \neq 0 \) 为相关特征向量。我们有 \( Av = \lambda v \)，所以 \( e^{tA}v = e^{\lambda t}v \) 在 \( [0, \infty[ \) 上无界。最后，假设存在一个非半单的 \( \lambda \in \sigma(A) \cap \mathbb{R} \)。我们可以找到两个向量 \( v, w \neq 0 \)，使得

```
\( Av = \lambda v, \quad Aw = \lambda w + v. \)
```

由此可得 \( A^\ell w = \lambda^\ell w + \ell \lambda^{\ell-1}v \)，因此

```
\( e^{tA}w = \sum_{\ell=0}^{\infty} \frac{(t\lambda)^\ell}{\ell!}w + \sum_{\ell=1}^{\infty} \frac{t \ell t^{\lambda-1}}{\ell!} = e^{\lambda t}(w + tv). \)
```

我们可以推断，对于足够大的 \( t \)，\( |e^{tA}w| \ge t|v| - |w| \)，当 \( t \to \infty \) 时该表达式趋于 \( +\infty \)，因此 \( e^{tA} \) 在 \( [0, \infty[ \) 上无界。最后，如果存在 \( \lambda \in \sigma(A) \cap i\mathbb{R} \)，无论它是否为单特征值，当 \( t \to \infty \) 时 \( e^{tA} \) 都不趋于 0，因为对于与 \( \lambda \) 相关的每个特征向量 \( v \neq 0 \)，我们有 \( e^{tA}v = e^{\lambda t}v \)，其范数为常数。

这种推理对于理解某些非线性方程的行为也很重要。确实，我们感兴趣的是以下类型的问题

```
\( \frac{d}{dt}y(t) = f(y(t)), \quad [1.10] \)
```

其中函数 \( f : \mathbb{R}^D \to \mathbb{R}^D \) 足够正则以应用定理 1.1。假设存在一个平衡点 \( \bar{y} \)，即满足下式的解

```
\( f(\bar{y}) = 0. \)
```

当然，常函数 \( t \mapsto y(t) = \bar{y} \) 是带有初始条件 \( y(t_{ini}) = \bar{y} \) 的 [1.10] 的一个解。我们现在可以研究这个特定解的*稳定性*：如果我们为 [1.10] 选择一个接近 \( \bar{y} \) 的初始值，对应的解是否保持接近 \( \bar{y} \)？当 \( t \to \infty \) 时，它是否趋于 \( \bar{y} \)？

这个问题的答案在于对方程 [1.10] 进行线性化：我们可以写 \( y(t) = \bar{y} + \bar{y}(t) \)，其中扰动被假设为“小”。因此我们有

```
\( \frac{d}{dt}\bar{y}(t) = f(\bar{y} + \bar{y}(t)) = 0 + \nabla f(\bar{y})\bar{y}(t) + R(t), \)
```

其中 \( \nabla f(\bar{y}) \) 是 $f$ 在 \( \bar{y} \) 处的雅可比矩阵，其系数为 \( \partial_{y_j} f_i(\bar{y}) \)，余项 \( R(t) \) 满足当 \( |\bar{y}(t)| \to 0 \) 时 \( \frac{|R(t)|}{|y(t)|} \to 0 \)。因此，在平衡点 \(\bar{y}\) 的一个邻域内，局部动力学由线性系统解的行为描述

\(\frac{d}{dt}z(t) = Az(t), \quad A = \nabla f(\bar{y}).\)

如果 \(A\) 的所有特征值的实部均为严格负，则 \(\lim_{t \to +\infty} |z(t)| = 0$，平衡点 \(\bar{y}\) 被称为*局部稳定*。如果存在实部为严格正的特征值，则存在从平衡点出发的不稳定轨迹。

### 1.1.4. 高阶微分方程

阶数 \(n > 1\) 的微分方程可以转换为形式 [1.1] 的一阶方程。确实，如果我们有

\(u^{(n)}(t) = \Phi(t, u(t), u'(t), \dots, u^{(n-1)}(t)),\)

且给定 \((u, u', \dots, u^{(n-1)})(t = t_{\text{init}})\)，则令 \(y(t) = (u(t), u'(t), \dots, u^{(n-1)}(t)) = (y_0, \dots, y_{n-1}) \in (\mathbb{R}^p)^n\)，它满足方程

\(\frac{d}{dt}y(t) = \frac{d}{dt} \begin{pmatrix} y_0 \\ y_1 \\ \vdots \\ y_{n-2} \\ y_{n-1} \end{pmatrix} (t) = \begin{pmatrix} u'(t) \\ u''(t) \\ \vdots \\ u^{(n-1)}(t) \\ u^{(n)}(t) \end{pmatrix} = \begin{pmatrix} y_1(t) \\ y_2(t) \\ \vdots \\ y_{n-1}(t) \\ \Phi(t, y(t)) \end{pmatrix} = \begin{pmatrix} 0 & \mathbb{I} & 0 & 0 \\ \vdots & \ddots & \ddots & \vdots \\ 0 & 0 & 0 & \mathbb{I} \\ 0 & 0 & 0 & 0 \end{pmatrix} y(t) + \begin{pmatrix} 0 \\ \vdots \\ 0 \\ \Phi(t, y(t)) \end{pmatrix} = f(t, y(t))\)




我们可以在此应用皮卡–林德勒夫定理，函数 $f$ 定义如下

$$
f : (t, y) \in \mathbb{R} \times (\mathbb{R}^D)^n \longmapsto \left( \begin{array}{ c c c c c }
0 & \mathrm{I} & 0 & \dots & 0 \\
\vdots & \ddots & \ddots & \ddots & \vdots \\
\vdots &  & \ddots & \ddots & 0 \\
0 & \dots & 0 & \mathrm{I} & 0 \\
0 & \dots & \dots & 0 & 0
\end{array} \right) \left( \begin{array}{ c }
0 \\
\vdots \\
y \\
\vdots \\
0 \\
\Phi(t, y)
\end{array} \right).
$$

### 1.1.5. 反函数定理与隐函数定理

让我们借助一些分析工具来结束对微积分的回顾，这些工具在研究数值方案的行为时将证明是有用的，数值方案使我们能够找到 [1.1] 中方程解的近似解。

### 定理 1.8（反函数定理）

设 \(\Omega \subset \mathbb{R}^D\) 为开集，\(f : \Omega \to \mathbb{R}^D\) 为 \(C^1\) 类函数。设 \(\bar{x} \in \Omega\)，使得雅可比矩阵 \(\nabla f(\bar{x}) \in \mathcal{M}_D(\mathbb{R})\) 可逆。则存在 \(\bar{x}\) 的一个开邻域 \(\mathscr{V} \subset \mathbb{R}^D\) 和 \(f(\bar{x})\) 的一个开邻域 \(\mathscr{W} \subset \mathbb{R}^D\)，使得

- \(f|_{\mathscr{V}}\) 是 \(\mathscr{V}\) 到 \(\mathscr{W}\) 的双射；
- 逆映射 \(x \mapsto f^{-1}(x)\) 在 \(\mathscr{W}\) 上连续；
- \(f^{-1}\) 实际上是 \(\mathscr{W}\) 上的 \(C^1\) 类函数，且 \(\nabla(f^{-1})(f(x)) = [\nabla f(x)]^{-1}\)。

### 证明

回顾一下，对于 \(f : x = (x_1, ..., x_D) \in \mathbb{R}^D \mapsto f(x) = (f_1(x), ..., f_D(x))\)，\(f\) 在点 \(x\) 处的雅可比矩阵，记作 \(\nabla f(x) \in \mathcal{M}_D(\mathbb{R})\)，定义为

$$
\nabla f(x) = \left( \begin{array}{ c c c c }
\partial_{x_1} f_1(x) & \partial_{x_2} f_1(x) & \dots & \partial_{x_D} f_1(x) \\
\partial_{x_1} f_2(x) & \partial_{x_2} f_2(x) & \dots & \partial_{x_D} f_2(x) \\
\vdots & \vdots & \dots & \vdots \\
\partial_{x_1} f_D(x) & \partial_{x_2} f_D(x) & \dots & \partial_{x_D} f_D(x)
\end{array} \right).
$$

该矩阵将 \(f\) 在点 \(x\) 处的导数识别为 \(\mathbb{R}^D\) 上的线性映射，因为

$$
f(x + h) = f(x) + \nabla f(x)h + |h|\epsilon(h), \text{ where } \lim_{|h| \to 0} \epsilon(h) = 0.
$$

即使这意味着将 \( f \) 替换为映射 \( x \mapsto [\nabla f(\bar{x})]^{-1}(f(\bar{x} + x) - f(\bar{x})) \)，我们也可以假设 \( \bar{x} = 0 \)、\( f(0) = 0 \) 且 \( \nabla f(0) = \mathbb{I} \)。由于 \( f \) 是开集 \( \Omega \) 上的 \( C^1 \) 类函数，存在 \( r > 0 \)，使得球 \( B(0,r) \) 包含于 \( \Omega \) 中，且对每个 \( x \in B(0,r) \)，有 \( \|\nabla f(x) - \nabla f(0)\| = \|\nabla f(x) - \mathbb{I}\| \le 1/2 \)，其中 \( \|A\| = \sup \{|Az|, x \in \mathbb{R}^D, |x| = 1\} \) 表示矩阵 \( A \) 的范数。对 \( x \in B(0,r) \)，我们可以写出 \( \nabla f(x) = \mathbb{I} - u(x) \)，其中 \( \|u(x)\| \le 1/2 \)，因此 \( \nabla f(x) \) 可逆，且 \( [\nabla f(x)]^{-1} = \sum_{n=0}^\infty u(x)^n \)，该级数一致收敛。我们还注意到，对每个 \( x \in B(0,r) \)，

\(\left\| [\nabla f(x)]^{-1} \right\|^{-1} \le \sum_{n=0}^\infty \|u(x)\|^n \le \sum_{n=0}^\infty \frac{1}{2^n} = 2.\)

反函数定理的经典证明依赖于班赫不动点定理：我们将通过不动点论证来证明 \( f \) 的局部双射性。我们选取 \( B(0,r/2) \) 中的一点 \( y \)，并引入映射

\(\Phi : x \mapsto y + x - f(x).\)

该映射在 \( B(0,r) \) 上是 \( C^1 \) 的，且对每个 \( x \in B(0,r) \) 满足 \( \|\nabla \Phi(x)\| = \|\mathbb{I} - \nabla f(x)\| \le 1/2 \)。在 \( B(0,r) \) 上，一方面有，

\(|\Phi(x_1) - \Phi(x_2)| \le \frac{1}{2}|x_1 - x_2|,\)

另一方面有，

\(|\Phi(x)| = |y + x - f(x)| \le |y| + |x - f(x)| = |y| + |\Phi(0) - \Phi(x)| \le |y| + \frac{|x|}{2} \le r/2 + r/2 = r.\)

因此，\( \Phi \) 是 \( B(0,r) \) 在 \( B(0,r) \) 上的收缩映射。它有一个唯一的不动点，记作 \( x_* \)。有 \( \Phi(x_*) = x_* = y + x_* - f(x_*) \)，故 \( f(x_*) = y \)。我们记 \( f \) 下 \( B(0,r/2) \) 的原像与 \( B(0,r) \) 的交集，即集合 \(\{x \in \Omega, f(x) \in B(0,r/2)\}\)，为 \( \mathcal{Y} \)。由于 \( f(0) = 0 \) 且 \( f \) 连续，\( \mathcal{Y} \) 是包含 0 的开集，这表明映射 \( f \) 是 \( \mathcal{Y} \) 到 \( \mathcal{W} = B(0,r/2) \) 的双射。我们定义 \( \Psi : x \mapsto x - f(x) \)。对所有 \( x_1, x_2 \in B(0,r) \)，有

\(|x_1 - x_2| = |\Psi(x_1) + f(x_1) - \Psi(x_2) - f(x_2)| \le |\Psi(x_1) - \Psi(x_2)| + |f(x_1) - f(x_2)| \le \frac{|x_1 - x_2|}{2} + |f(x_1) - f(x_2)|,\)

因为 \( \Psi \) 对应于之前研究过的 \( y=0 \) 时的函数 \( \Phi \)。由此可得 \( |x_1 - x_2| \le 2|f(x_1) - f(x_2)|\)，进而 \( |f^{-1}(x_1) - f^{-1}(x_2)| \le 2|x_1 - x_2|\)，这证明了 \( f^{-1} \) 连续。我们现在确定 \( f^{-1} \) 的导数。设 \( x \in \mathcal{Y} \) 且 \( y = f(x) \in \mathcal{W} \)。设 \( z \in \mathbb{R}^D \)，使得 \( y+z \in \mathcal{W} \)。我们定义 \( h = f^{-1}(y+z) - f^{-1}(y) = f^{-1}(f(x)+z) - x \)，这意味着 \( f(x+h) = f(x)+z \)。注意 \( |h| \le 2|z| \)。有

\(|f^{-1}(y+z) - f^{-1}(y) - [\nabla f(x)]^{-1}z| = |h - [\nabla f(x)]^{-1}(f(x+h) - f(x))|\)  
\(= |-[\nabla f(x)]^{-1}(f(x+h) - f(x) - \nabla f(x)h)|\)  
\(\le 2|f(x+h) - f(x) - \nabla f(x)h|\)  
\(\le 2|h| \epsilon(h) \quad \text{where } \lim_{|h|\to 0} \epsilon(h) = 0.\)

我们将余项重写为 \( z \) 增量的函数，令 \( \eta(z) = \epsilon(f^{-1}(y+z) - f^{-1}(y)) = \epsilon(h) \)。由于 \( f^{-1} \) 的连续性，仍有 \( \lim_{|z|\to 0} \eta(z) = 0 \)。该不等式变为

\(|f^{-1}(y+z) - f^{-1}(y) - [\nabla f(x)]^{-1}z| \le 4|z||\eta(z)|,\)

这证明了 \( \nabla f^{-1}(y) = [\nabla f(x)]^{-1} = [\nabla f(f^{-1}(y))]^{-1} \)。（在 \( D=1 \) 维情况下，公式 \( (f^{-1})'(y) = \frac{1}{f'(f^{-1}(y))} \) 很容易识别。）

### 注

可以通过假设 \( f \) 仅可微，且对所有 \( x \in \Omega \) 的 \( \nabla f(x) \) 可逆（不考虑其导数的连续性）来放松正则性假设。在 \( C^1 \) 情况下，班赫不动点定理直接保证了对于固定的 \( y \)，方程 \( f(z) = y \) 的解 \( z \) 存在且唯一。\( x \mapsto \nabla f(x) \) 的连续性是构造合适收缩映射的关键。事实上，\( f \) 的满射性并非问题。确实，假设 \( f(0) = 0 \) 且 \( \nabla f(0) = I \)。那么，根据可微性的定义，\( f(x) - x = f(x) - f(0) - \nabla f(0)x = \epsilon(x)x \)，其中 \( \lim_{|x|\to 0} \epsilon(x) = 0 \)。因此，存在 \( r > 0 \)，使得对每个 \( |x| \le r \)，有 \( |\epsilon(x)| \le 1/2 \)，进而 \( |f(x) - x| \le r/2 \)。由此可知，对每个 \( |y| \le r/2 \)，函数 \( \Phi : x \mapsto y + x - f(x) \) 满足对每个 \( x \in B(0, r) \) 的 \( |\Phi(x)| \le |y| + |x - f(x)| \le r \)。因此，\( \Phi \) 是一个将球 \( B(0, r) \) 映射到自身的连续函数。根据布劳威尔定理（见附录 4，定理 A4.1），\( \Phi \) 在 \( B(0, r) \) 中有一个不动点 \( x_* \)，即 \( f(x) = y \) 的解。证明 \( f \) 也是单射的是更微妙的一点。在 \( D=1 \) 维情况下，结论可由罗尔定理的简单应用得出。我们引入可微函数 \( \psi : x \mapsto \psi(x) = f(x) - y \)。若 \( \psi(x_1) = \psi(x_2) = 0 \)，则存在 \( u \in ]x_1, x_2[ \)，使得 \( \psi \) 在 \( u \) 处取极大值且 \( \psi'(u) = 0 = 2(f(u) - y)f'(u) \)，这与 \( f' \) 不消失的假设矛盾。该方法可推广到任意维度 [SAI 02]。

### 推论 1.4（隐函数定理）

设 \(\Omega\) 是 \(\mathbb{R}^P \times \mathbb{R}^Q\) 的一个开集。设 \(f : (x, y) \in \Omega \mapsto f(x, y) \in \mathbb{R}^Q\) 是一个 \(C^1\) 函数。令 \(J(x, y)\) 表示 \(f\) 关于变量 \(y \in \mathbb{R}^Q\) 在 \((x, y) \in \Omega\) 处的偏导数矩阵（分量为 \(\partial_{y_j} f_i(x, y)\)，其中 \(i, j \in \{1, ..., Q\}\)）。若 \(J(\bar{x}, \bar{y})\) 可逆，则存在

- 一个开集 \(\mathscr{W} \subset \mathbb{R}^P\) 包含 \(\bar{x}\)，一个开集 \(\mathscr{V} \subset \mathbb{R}^Q\) 包含 \(f(\bar{x}, \bar{y})\)，一个开集 \(\mathscr{W} \subset \Omega \subset \mathbb{R}^P \times \mathbb{R}^Q\) 包含 \((\bar{x}, \bar{y})\)，
- 以及一个 \(C^1\) 类映射 \(\varphi : \mathscr{W} \times \mathscr{V} \to \mathbb{R}^Q\)，

使得对每个 \(x \in \mathscr{W}\)、\(z \in \mathscr{V}\)，\(\varphi(x, z)\) 是方程 \(f(x, y) = z\) 的唯一解 \(y\)，其中 \((x, y) \in \mathscr{W}\)。特别是，对所有 \(x \in \mathscr{W}\)、\(z \in \mathscr{V}\)，有 \(f(x, \varphi(x, z)) = z\)。

### 证明

我们将反函数定理应用于由以下定义的映射

\[
\Phi : \mathscr{W} \times \mathscr{V} \longrightarrow \mathbb{R}^P \times \mathbb{R}^Q
\]
\[
(x, y) \longmapsto (x, f(x, y)).
\]

该映射确实是 \(C^1\) 类的，其导数（即 \(\mathbb{R}^P \times \mathbb{R}^Q\) 到自身的连续线性映射）与以下矩阵相关

\[
\nabla \Phi(x, y) = \begin{pmatrix} \mathbb{I} & 0 \\ J(\bar{x}, y) & J(x, y) \end{pmatrix}
\]

其中 \(\mathbb{I}\) 是 \(\mathbb{R}^P\) 中的单位矩阵，\(J(\bar{x}, y)\) 表示 \(f\) 关于变量 \(x \in \mathbb{R}^P\) 在 \((x, y) \in \Omega\) 处的偏导数矩阵，该矩阵有 \(Q\) 行 \(P\) 列。该矩阵在 \((\bar{x}, \bar{y})\) 处可逆，其逆可表示为以下形式。

\[
\binom{h}{k} \longmapsto \binom{h}{J(\bar{x}, \bar{y})^{-1}(h - \bar{J}(\bar{x}, \bar{y})k)}.
\]

反函数定理保证存在一个包含 \((\bar{x}, \bar{y})\) 的开集 \(\mathscr{W}\) 以及一个包含 \((\bar{x}, f(\bar{x}, \bar{y}))\) 的开集 \(\mathscr{W}\)，使得 \(\Phi\) 是 \(\mathscr{W}\) 到 \(\mathscr{W}\) 的 \(C^1\) 类微分同胚。由于 \(\Phi(x, y)\) 的第一个分量仅为 \(x\)，逆映射形式为 \(\Phi^{-1}(x, z) = (x, \varphi(x, z))\)。

### 推论 1.5（约束优化，拉格朗日乘数法）

设 \(\Omega\) 是 \(\mathbb{R}^P\) 的一个开集。设 \(f\) 和 \(g_1, ..., g_Q\) 是定义在 \(\Omega\) 上且取值于 \(\mathbb{R}\) 的 \(C^1\) 函数。我们定义集合

\[
\mathscr{C} = \{x \in \Omega, g_1(x) = ... = g_Q(x) = 0\}.
\]





假设 \( f \) 在 \( \mathscr{C} \) 上于 \( \bar{x} \in \mathscr{C} \) 处有局部极值，且族 \( (\nabla g_1(\bar{x}), \dots, \nabla g_Q(\bar{x})) \) 在 \( \mathbb{R}^D \) 中线性无关（特别是，\( Q \le D \））。则存在实数 \( \lambda_1, \dots, \lambda_Q \)，称为 *拉格朗日乘数*，使得

\[ \nabla f(\bar{x}) - \sum_{k=1}^Q \lambda_k \nabla g_k(\bar{x}) = 0. \]

证明. 关于 \( g_i \) 的假设可以重新表述为：具有 \( D \) 列和 \( Q \) 行的矩阵

\[ \begin{pmatrix} \partial_{x_1} g_1(\bar{x}) & \partial_{x_2} g_1(\bar{x}) & \dots & \partial_{x_D} g_1(\bar{x}) \\ \partial_{x_1} g_2(\bar{x}) & \partial_{x_2} g_2(\bar{x}) & \dots & \partial_{x_D} g_2(\bar{x}) \\ \vdots & \vdots & & \vdots \\ \partial_{x_1} g_Q(\bar{x}) & \partial_{x_2} g_Q(\bar{x}) & \dots & \partial_{x_D} g_Q(\bar{x}) \end{pmatrix} \]

秩为 \( Q \)。因此我们可以提取一个可逆的 \( Q \times Q \) 子矩阵。令 \( P = D - Q \ge 0 \)。尽管这可能涉及重新编号变量，我们可以假设

\[ \Gamma = \begin{pmatrix} \partial_{x_{P+1}} g_1(\bar{x}) & \partial_{x_{P+2}} g_1(\bar{x}) & \dots & \partial_{x_{P+Q}} g_1(\bar{x}) \\ \partial_{x_{P+1}} g_2(\bar{x}) & \partial_{x_{P+2}} g_2(\bar{x}) & \dots & \partial_{x_{P+Q}} g_2(\bar{x}) \\ \vdots & \vdots & & \vdots \\ \partial_{x_{P+1}} g_Q(\bar{x}) & \partial_{x_{P+2}} g_Q(\bar{x}) & \dots & \partial_{x_{P+Q}} g_Q(\bar{x}) \end{pmatrix} \]

可逆，并且我们将 \( x \in \mathbb{R}^D \) 分解为 \( (\bar{x}, y) \in \mathbb{R}^P \times \mathbb{R}^Q \) 的形式。对函数应用定理 1.4 得到

\[ G : (\bar{x}, y) \in \mathbb{R}^P \times \mathbb{R}^Q \longmapsto (g_1(\bar{x}, y), \dots, g_Q(\bar{x}, y)) \in \mathbb{R}^Q, \]

存在 \( \mathbb{R}^P \) 的开集 \( \mathscr{W} \)，包含 \( \hat{x} \)，以及一个映射

\[ \varphi : \hat{x} \in \mathscr{W} \longmapsto \varphi(\hat{x}) = (\varphi_1(\hat{x}), \dots, \varphi_Q(\hat{x})) \in \mathbb{R}^Q \]

使得 \( g_1(\hat{x}, y) = \dots = g_Q(\hat{x}, y) = 0 \)，其中 \( \hat{x} \in \mathscr{W} \)，当且仅当 \( y = \varphi(\hat{x}) \)。此外，我们有 \( y = \varphi(\hat{x}) \)。定理 1.4 适用，因为矩阵 \( \Gamma \) 对应于 \( (\bar{x}, y) \mapsto (g_1(\bar{x}, y), \dots, g_Q(\bar{x}, y)) \) 关于变量 \( y \in \mathbb{R}^Q \) 的偏导数矩阵。我们定义如下函数：\( H : \hat{x} \in \mathscr{W} \longmapsto f(\hat{x}, \varphi(\hat{x})) \in \mathbb{R} \)。由于 \( (x, \varphi(x)) \in \mathscr{C} \)，根据假设，函数 \( H \)（在开集 \( \mathscr{W} \) 上为 \( C^1 \)）在 \( \hat{x} \) 处有极值。由此可得

\[ \nabla_{\hat{x}} H(\hat{x}) = 0 = \nabla_{\hat{x}} f(\hat{x}, \hat{y}) + \Phi(\hat{x}) \nabla_y f(\hat{x}, \hat{y}), \]

其中 \(\Phi\) 是由以下定义的矩阵值函数\(^4\)

\[ \hat{x} \longmapsto \Phi(\hat{x}) = \begin{pmatrix} \partial_{x_1} \varphi_1(\hat{x}) & \partial_{x_2} \varphi_1(\hat{x}) & \dots & \partial_{x_P} \varphi_1(\hat{x}) \\ \partial_{x_1} \varphi_2(\hat{x}) & \partial_{x_2} \varphi_2(\hat{x}) & \dots & \partial_{x_P} \varphi_2(\hat{x}) \\ \vdots & \vdots & & \vdots \\ \partial_{x_1} \varphi_Q(\hat{x}) & \partial_{x_2} \varphi_Q(\hat{x}) & \dots & \partial_{x_P} \varphi_Q(\hat{x}) \end{pmatrix}. \]

现在，对于所有 \( k \in \{1, \dots, Q\} \) 和 \( \hat{x} \in \mathscr{W} \)，我们有 \( g_k(\hat{x}, \varphi(\hat{x})) = 0 \)，因此关于 \( \hat{x} \) 的导数满足

\[ \nabla_{\hat{x}} [g_k(\hat{x}, \varphi(\hat{x}))] = 0 = (\nabla g_k)(\hat{x}, \varphi(\hat{x})) + \Phi(\hat{x})^\mathsf{T} (\nabla_y g_k)(\hat{x}, \varphi(\hat{x})). \]

我们可以推断，具有 \( Q+1 \) 行和 \( D \) 列的矩阵

\[ \begin{pmatrix} \partial_{x_1} f(\bar{x}) & \partial_{x_2} f(\bar{x}) & \dots & \partial_{x_P} f(\bar{x}) & \partial_{y_1} f(\bar{x}) & \dots & \partial_{y_Q} f(\bar{x}) \\ \partial_{x_1} g_1(\bar{x}) & \partial_{x_2} g_1(\bar{x}) & \dots & \partial_{x_P} g_1(\bar{x}) & \partial_{y_1} g_1(\bar{x}) & \dots & \partial_{y_Q} g_1(\bar{x}) \\ \vdots & \vdots & & \vdots & \vdots & & \vdots \\ \partial_{x_1} g_Q(\bar{x}) & \partial_{x_2} g_Q(\bar{x}) & \dots & \partial_{x_P} g_Q(\bar{x}) & \partial_{y_1} g_Q(\bar{x}) & \dots & \partial_{y_Q} g_Q(\bar{x}) \end{pmatrix} \]

秩至多为 \( Q \)，因为这些关系表明前 \( P \) 列可表示为最后 \( Q \) 列的线性组合。我们得出\(^5\)，该矩阵的 \( Q+1 \) 行在 \( \mathbb{R}^D \) 中构成一个线性相关族。因此，存在 \( (\mu_0, \mu_1, \dots, \mu_Q) \in \mathbb{R}^{Q+1} \setminus \{0\} \)，使得 \( \mu_0 \nabla f(\bar{x}) + \sum_{k=1}^Q \mu_k \nabla g_k(\bar{x}) = 0 \)。由于 \( (\nabla g_1(\bar{x}), \dots, \nabla g_Q(\bar{x})) \) 在 \( \mathbb{R}^D \) 中线性无关，我们必然有 \( \mu_0 \neq 0 \)。最后，令 \( \lambda_k = -\frac{\mu_k}{\mu_0} \) 以得到所需结果。

## 1.2. 常微分方程数值模拟、欧拉格式、收敛性、一致性和稳定性概念

### 1.2.1. 引言

在开始之前，回顾 [1.1] 的数值模拟所涉及的问题很有价值。尽管定理 1.1 保证了解的存在性和唯一性，并且我们对解有一些定性信息以及一些估计，但大多数时候，将时间 \( t \) 与 [1.1] 的解 \( y \) 联系起来的公式在此时尚未知晓。主要问题在于找到一组可以由计算机高效执行的操作，从而产生解的 *近似*。这种近似程序本质上是 *离散* 的，数值分析精确地涉及解的离散描述与连续描述之间关系的研究。更具体地说，为求简单，假设 \( t_{\text{init}} = 0 \)，我们寻求在固定时间区间 \( [0, T] \) 上逼近 [1.1] 的解 \( t \mapsto y(t) \)。我们在该区间 \( [0, T] \) 上引入一个划分：

\[ 0 = t_0 < t_1 < \dots < t_N = T \]

对于给定的整数 \( N \neq 0 \)。对于 \( n \in \{1, \dots, N\} \)，我们可以写

\[ \Delta t_n = t_n - t_{n-1}, \]

和

\[ \Delta t = \max \{ \Delta t_n, n \in \{1, \dots, N\} \} > 0. \]

接下来，我们将讨论限制在均匀划分的情况，其中

\[ \Delta t = t_n - t_{n-1} > 0 \quad \text{for all } n \in \{1, \dots, N\}. \]

这个看似显而易见的评论是根本性的，最终时间 \( T \)、间隔 \( \Delta t \) 以及构成划分的区间数 \( N \) 通过以下关系相关

\[ N \times \Delta t = T. \]

在以下内容中，我们写 \( N = N_{\Delta t} \) 以明确表示这种依赖关系。给定状态空间中的初始值 \( y_0 = y_{\text{init}} \in \mathbb{R}^D \)，数值格式定义了显式可计算的状态 \( y_1, \dots, y_{N_{\Delta t}} \)，这些状态应该是解在离散点 \( y(t_1), \dots, y(t_{N_{\Delta t}}) \) 处的近似值。因此，有必要区分 \( y(t_n) \)，即函数 \( t \to y(t) \) 在时间 \( t = t_n \) 处的值，它是 [1.1] 的解，与 \( y_n \)，即为逼近解而构造的序列的第 \( n^{\text{th}} \) 迭代项。

近似的构建基于方程的积分形式

\[ y(t_{n+1}) = y(t_n) + \int_{t_n}^{t_{n+1}} f(s, y(s)) \, ds, \]

该式对 \( n \in \{0, \dots, N-1\} \) 成立，并且事实上用于证明定理 1.1。其思想是使用数值积分公式，其中一些方面在附录 2 中回顾。最简单的方法是“左矩形法则”。我们由此得到递推公式

\[ y_{n+1} = y_n + \Delta t \, f(t_n, y_n). \quad [1.11] \]

这被称为显式欧拉法。如果已知初始值 \( y_0 = y(t_0) = y_{\text{init}} \)，则该公式有效地定义了元素 \( y_1, \dots, y_{N_{\Delta t}} \)。如果现在有必要确定其与 [1.1] 的解的关系，并知道它是否确实提供了 \( y(t_1), \dots, y(T) \) 的近似值。也可以基于右矩形法则假设一种构造，它给出

\[ y_{n+1} = y_n + \Delta t \, f(t_{n+1}, y_{n+1}). \quad [1.12] \]

这被称为隐式欧拉法。然而，这种方法有一个困难：公式不允许我们仅通过知道前一次迭代 \( y_n \) 就直接计算 \( y_{n+1} \)。为了确定 \( y_{n+1} \)，有必要求解一个方程。更具体地说，\( y_{n+1} \) 是映射

\[ z \mapsto \Phi(z) = z - y_n - \Delta t \, f(t_{n+1}, z). \]

的零点。

因此，为了获得 \( y_{n+1} \) 的数值，有必要对映射 \( z \mapsto \Phi(z) \) 进行根查找方法（实际上，在这种情况下，我们只会使用 \( y_{n+1} \) 的近似值，即 [1.12] 的解）。尽管如此，我们将看到，尽管其复杂性无疑更大，但方法 [1.12] 在某些情况下相对于方法 [1.11] 也具有优势。

这些方法的一个变体是预测子-校正子方法，由以下关系定义：给定 \( y_n \)，我们可以写

\[ y^* = y_n + \frac{\Delta t}{2} f(t_n, y_n), \]

\[ y_{n+1} = y_n + \Delta t f(t_n + \Delta t/2, y^*) = y_n + \Delta t f\left(t_n + \Delta t/2, y_n + \frac{\Delta t}{2} f(t_n, y_n)\right).





这对应于使用“中点规则”对 \(\int_{t_n}^{t_n + \Delta t} f(s, y(s)) \, ds\) 的近似。然而，由于我们不知道 \(y(t_n + \Delta t/2)\) 的值，我们用显式欧拉法得到的其近似值 \(y^*\) 来替换它。

在深入分析这些方法之前，我们强调两点重要内容：

- 如上所述，微分方程解的数值近似以及针对这些问题开发的数学方法之所以合理，是因为这些解关于时间变量的显式表达式通常是未知的。尽管如此，通过在具有已知显式解的问题上测试数值方法来评估其性能始终是有用的。这种实验确认确保了给定数值分析的鲁棒性。

- 在以下各节中，我们将尝试估计误差 \(y_n - y(t_n)\)。这些估计涉及解及其可能的一些导数。这些计算假设解是“相当正则”的，甚至可能超出定理 1.1 所提供的简单 \(C^1\) 正则性。

### 1.2.2. 数值 ODE 方法分析的基本概念

为了分析这些数值方法的行为并证明它们确实定义了对 [1.1] 解的适当近似，我们现在将引入一定数量的定义，这些定义将使我们能够形式化我们所称的数值近似的“属性”。回顾一下，工作区间 \([0, T]\) 被细分为由以下内容分隔的区间

\[
\Delta t = \max \{t_n - t_{n-1}, n \in \{1, ..., N_{\Delta t} = T/\Delta t\}\}.
\]

给定初始数据 \(y_0 = y_{\text{init}}\)，一个数值方案以如下形式的关系定义点 \(y_1, ..., y_{N_{\Delta t}}\)

\[
y_{n+1} = y_n + t_{n+1} - t_n \Phi(t_n, \Delta t, y_n) = y_n + \Delta t \Phi(t_n, \Delta t, y_n) \quad [1.13]
\]

对于 \(n \in \{0, ..., N_{\Delta t} - 1\}\)。在整个讨论中，我们假设函数 \(\Phi\) 以规则的方式依赖于这些参数。采用此记法，对于显式欧拉方案 [1.11]，我们简单地有 \(\Phi(t, h, y) = f(t, y)\)。对于隐式欧拉方案 [1.12]，我们有 \(\Phi(t, h, y) = f(t + h, \phi(t, h, y))\)，其中 \(\phi(t, h, y)\) 是方程 \(z - y_n - \Delta t f(t + h, z) = 0\) 的解，目前我们假设该解存在且唯一。将讨论调整为具有可变时间步长的方案将很容易。主要概念如下：当序列 \(y_0, y_1, ..., y_N\) 的元素“类似”于解 \(y(0), y(t_1), ..., y(t_N) = y(T)\) 的评估值时，该方案被称为 *收敛* 的。更正式地，我们可以陈述如下。

### 定义 1.2.-- 我们说方案 [1.13] 是 *收敛* 的，如果，给定与初始值 \( y_{\text{init}} = y_0 \) 关联的 [1.1] 的解 \( t \mapsto y(t) \)，则有

\[
\lim_{\Delta t \to 0} \sup_{n \in \{0, ..., N_{\Delta t}\}} |y_n - y(t_n)| = 0.
\]

为了证明一个方案是收敛的，有必要定义新的概念来表征数值方案的“属性”。一致性概念评估方案与方程的一致性：如果我们在 [1.13] 中用在点 \( t_n \) 处评估的解来替换近似值 \( y_n \)，就会出现一个误差，但当 \( \Delta t \to 0 \) 时，该误差必须趋于 0，有时可以作为步长 \( \Delta t \) 的函数精确计算。稳定性概念控制每个时间步的误差累积，因为更具体地说，不同的 \( y(t_n) \) 并不完全满足 [1.13]。

### 定义 1.3.-- 我们说方案 [1.13] 是 *一致* 的，如果，给定与初始值 \( y_{\text{init}} \) 关联的 [1.11] 的解 \( t \mapsto y(t) \)，以及

\[
\epsilon_n = \frac{y(t_{n+1}) - y(t_n)}{\Delta t} - \Phi(t_n, \Delta t, y(t_n)),
\]

我们有

\[
\lim_{\Delta t \to 0} \left( \Delta t \sum_{n=0}^{N_{\Delta t}-1} |\epsilon_n| \right) = 0.
\]

我们说方案 [1.13] 是 *一致性阶数 p* 的，如果存在一个与 \( \Delta t \) 无关的 \( C > 0 \)，使得有

\[
\Delta t \sum_{n=0}^{N_{\Delta t}-1} |\epsilon_n| \le C \Delta t^p.
\]

注意.-- 如果我们引入分段常数函数

\[
\epsilon_{\Delta t} : t \in [0, T] \longmapsto \sum_{n=0}^{N_{\Delta t}-1} \epsilon_n \mathbf{1}_{n \Delta t \le t < (n+1) \Delta t}
\]

那么要研究的量可以被解释为该函数的 \( L^1 \) 范数

\[
\Delta t \sum_{n=0}^{N_{\Delta t}-1} |\epsilon_n| = \int_0^T |\epsilon_{\Delta t}(t)| \, dt.
\]

定义 1.3 中引入的量 \(\epsilon_n\) 称为 *局部一致性误差*。在实践中，该量可以以一致的方式控制，也就是说，找到一个 \( C > 0 \)，使得对于所有 \( 0 < \Delta t \le \Delta t_* \) 和每个 \( n \in \mathbb{N} \)，我们有

\[
|\epsilon_n| \le C \Delta t^p.
\]

这种估计意味着该方案是阶数 \( p \) 的：在时间区间 \([0, T]\) 上（其中 \( T = N_{\Delta t} \Delta t \)），*全局一致性误差*受以下控制

\[
\Delta t \sum_{n=0}^{N_{\Delta t}-1} |\epsilon_n| \le C N_{\Delta t} \Delta t (\Delta t)^p = C T (\Delta t)^p.
\]

重要的是，在这些估计中，常数 \( C \) 通常依赖于解 \( y \) 在 \([0, T]\) 上的导数的 \( L^\infty \) 范数；因此，它也是最终时间 \( T \) 的函数。确定此类估计还要求解超出皮卡-林德勒夫定理所要求的单纯 \( C^1 \) 类具有规则性。事实上，存在一个实用标准来确定一种方法是否一致。

### 命题 1.2.- 如果对于所有 \( t \) 和 \( y \) 都有 \(\Phi(t, 0, y) = f(t, y)\)，那么 [1.13] 是一致的。

### 证明.- 回顾一下，步长 \(\Delta t > 0\) 和达到最终时间 \( T \) 所需的间隔数量由关系 \( T = N_{\Delta t} \Delta t \) 相关联。首先，请注意

\[
\Delta t \sum_{n=0}^{N_{\Delta t}-1} |\epsilon_n| = \Delta t \sum_{n=0}^{N_{\Delta t}-1} \left| \frac{y(t_n + \Delta t) - y(t_n)}{\Delta t} - \Phi(t_n, \Delta t, y(t_n)) \right|
\]
\[
= \Delta t \sum_{n=0}^{N_{\Delta t}-1} \left| \int_0^1 (f(t_n + \tau \Delta t, y(t_n + \tau \Delta t)) - \Phi(t_n, \Delta t, y(t_n))) \, \mathrm{d}\tau \right|.
\]

对于 \( t \in [0, T] \)，解 \( t \mapsto y(t) \) 保持在紧致域 \( K \subset \mathbb{R}^D \) 内。函数

\( t \mapsto y(t) \)、\( (t, y) \mapsto f(t, y) \) 和 \( (t, h, y) \mapsto \Phi(t, h, y) \)

分别在紧致域 \([0, T]\)、\([0, T] \times K\) 和 \([0, T] \times [0, 1] \times K\) 上是连续的，因此是一致连续的。设 \( \alpha > 0 \)。那么，存在一个 \( \delta(\alpha) > 0 \)，使得对于所有 \( 0 < h < \delta(\alpha) \)、\( t \in [0, T] \) 和 \( \tau \in [0, 1] \)，我们有

\[
|f(t + h\tau, y(t + h\tau)) - \Phi(t, h, y(t))| \le |f(t + h\tau, y(t + h\tau)) - f(t, y(t))|
\]
\[
+ |\Phi(t, 0, y(t)) - \Phi(t, h, y(t))| \le \alpha.
\]

由此可得

\[
\Delta t \sum_{n=0}^{N_{\Delta t}-1} |\varepsilon_n| \le \Delta t \sum_{n=0}^{N_{\Delta t}-1} \alpha = \alpha \Delta t N_{\Delta t} \le T \alpha.
\]

对于所有 \( 0 < \Delta t < \delta(\alpha) \) 都成立，因为 \( N_{\Delta t} = T/\Delta t \)。

### 定义 1.4.— 如果考虑由 [1.13] 定义的 \( y_1, \dots, y_{N_{\Delta t}} \) 和由以下定义的元素 \( z_1, \dots, z_{N_{\Delta t}} \)，则方案 [1.13] 被称为 *稳定* 的

\[
z_{n+1} = z_n + \Delta t \Phi(t_n, \Delta t, z_n) + \eta_n
\]

给定 \( z_0 \) 和 \( \eta_1, \dots, \eta_{N_{\Delta t}} \)，存在一个与 \( \Delta t \) 无关的 \( M > 0 \)，使得

\[
|y_n - z_n| \le M \left( |y_{\text{init}} - z_0| + \sum_{j=0}^{n-1} |\eta_j| \right).
\]

一致性和稳定性属性的结合使我们能够确定一个方案是收敛的。

### 定理 1.9.— 形式为 [1.13] 且既稳定又一致的方案是收敛的。

### 证明.— 我们将使用稳定性属性，取 \( z_n = y(t_n) \)，\( \eta_n = \Delta t \epsilon_n \)，使得

\[
\max_{n \in \{0, \dots, N_{\Delta t}\}} |y_n - y(t_n)| \le M \left( |y_0 - y(0)| + \Delta t \sum_{n=0}^{N_{\Delta t}-1} |\epsilon_n| \right)
\]

对某些 \( M > 0 \) 成立。当然，我们以 ODE 规定的初始值开始方案：\( y_0 = y(0) \)。方案的一致性确保

\[
\max_{n \in \{0, \dots, N_{\Delta t}\}} |y_n - y(t_n)| \xrightarrow[\Delta t \to 0]{} 0.
\]

如果方案具有阶数 \( p \)，则

\[
\max_{n \in \{0, \dots, N_{\Delta t}\}} |y_n - y(t_n)| \le M C T \Delta t^p
\]

（这里，重要的是要回顾，该估计涉及最终时间 \( T \)，即使是通过常数 \( C \)；特别是，请注意，对于给定的精度，最终时间 \( T \) 越大，步长 \( \Delta t \) 就必须越小）。





### 1.2.3. 显式和隐式欧拉方案分析

一致性分析涉及对解 $t \to y(t)$ 的连续求导，并采用适当阶数的泰勒展开。回顾，给定一个关于状态变量满足利普希茨连续性的右端项 $f$，皮卡–林德勒夫定理保证极大解仅具有 $C^1$ 正则性。因此，一致性分析应伴随额外的正则性假设。

### 定理 1.10（带积分余项的泰勒公式）

设 $t \mapsto y(t)$ 为一个 $C^n$ 函数，其中 $n \ge 1$。则对于每个 $k \in \{1, ..., n\}$，有

$y(t+h) = \sum_{j=0}^{k-1} \frac{y^{(j)}(t) h^j}{j!} + \int_0^1 y^{(k)}(t+sh) h^k \frac{(1-s)^{k-1}}{(k-1)!} \, ds.$

### 证明

该定理可通过归纳法和分部积分非常容易地证明。事实上，当 $k=1$ 时，成立

$y(t+h) - y(t) = \int_0^1 \frac{d}{ds} (y(t+sh)) \, ds = \int_0^1 y'(t+sh) h \, ds.$

假设该关系对所有 $k \in \{1, ..., n-1\}$ 成立。我们利用分部积分对余项进行积分

$$\int_0^1 \frac{y^{(k)}(t+sh) h^k (1-s)^{k-1}}{(k-1)!} \, ds = \left[ -\frac{y^{(k)}(t+sh) h^k (1-s)^k}{k!} \right]_0^1 + \int_0^1 \frac{y^{(k+1)}(t+sh) h^{k+1} (1-s)^k}{k!} \, ds$$
$$= \frac{y^{(k)}(t) h^k}{k!} + \int_0^1 \frac{y^{(k+1)}(t+sh) h^{k+1} (1-s)^k}{k!} \, ds,$$

由此我们可以将公式扩展到 $k+1$。

### 引理 1.2

假设 [1.1] 的解 $y$ 是 $[0, T]$ 上的 $C^2$ 类函数。显式和隐式欧拉方案均为一阶一致。

### 证明

对于显式欧拉方案，通过变形泰勒公式，可得

$|y(t_n + \Delta t) - y(t_n) - \Delta t f(t_n, y(t_n))| = |y'(t_n) \Delta t + \int_0^1 y''(t_n + s \Delta t) \Delta t^2 (1-s) \, ds - \Delta t f(t_n, y(t_n))| \le \frac{\|y''\|_\infty}{2} \Delta t^2.$

隐式方案也适用相同的变形。

### 注记

考虑微分方程为自治系统的情况，即 \(f(y) = -\nabla\Phi(y)\)，其中 \(\Phi : \mathbb{R}^D \to \mathbb{R}\) 为某个函数。我们假设

- $\Phi$ 是 $C^1$；
- $\Phi$ 是 $\alpha$-凸的：对于任意 $x, y \in \mathbb{R}^D$，有 $(\nabla\Phi(x) - \nabla\Phi(y)) \cdot (x - y) \geq \alpha|x - y|^2$，其中 $\alpha > 0$；
- $\Phi$ 是强制的：$\lim_{|x|\to\infty} \Phi(x) = +\infty$。

在这些假设下，函数 $\Phi$ 在 $\mathbb{R}^D$ 上具有唯一极小点，记为 $\bar{y}$。事实上，极小点的唯一性源于严格凸性（而严格凸性本身是 $\Phi$ 为 $\alpha$-凸的结果）：若 $\bar{y}$ 和 $y_*$ 满足 $\Phi(\bar{y}) = \Phi(y_*) = m = \min\{\Phi(y), y \in \mathbb{R}^D\}$，则对于任意 $0 \leq \lambda \leq 1$，有 $m \leq \Phi(\lambda\bar{y} + (1 - \lambda)y_*) < \lambda\Phi(\bar{y}) + (1 - \lambda)\Phi(y_*)$，这显然荒谬，因为右边等于 $\lambda m + (1 - \lambda)m = m$。为证明极小点的存在性，考虑一个极小化序列 $(y_n)_{n \in \mathbb{N}}$：$\lim_{n \to \infty} \Phi(y_n) = \inf\{\Phi(y), y \in \mathbb{R}^D\}$。由于 $\Phi$ 是强制的，我们可以确定该序列有界。即使需要提取子序列，我们也可以假设 $\lim_{n \to \infty} y_n = \bar{y} \in \mathbb{R}^D$。对于任意 $0 < \lambda \leq 1$ 和所有 $x, y \in \mathbb{R}^D$，有

\(\frac{\Phi(x + \lambda(y - x)) - \Phi(x)}{\lambda} = \frac{\Phi((1 - \lambda)x + \lambda y) - \Phi(x)}{\lambda} \leq \Phi(y) - \Phi(x).\)

利用该不等式，取 \(x = \bar{y}\)、\(y = y_n\) 并令 \(\lambda \to 0\)，可得

\(\Phi(\bar{y}) + \nabla\Phi(\bar{y}) \cdot (y_n - \bar{y}) \leq \Phi(y_n)\)

因为 \(\lim_{\lambda \to 0} \frac{\Phi(x + \lambda(y - x)) - \Phi(x)}{\lambda} = \nabla\Phi(x) \cdot (y - x)\)。当 \(n \to \infty$ 时，可得 \(\Phi(\bar{y}) + 0 \leq m\)，因此极限 $\bar{y}$ 是 $\Phi$ 的极小点。由于 $\Phi$ 在 $\bar{y}$ 处取得极小值，故 $\nabla\Phi(\bar{y}) = 0$。

微分系统 \(\frac{d}{dt}y = -\nabla\Phi(y)\) 的渐近行为由下式给出

\(\lim_{t \to \infty} y(t) = \bar{y}.\)

为展示这一显著性质，我们计算

\(\frac{d}{dt} \frac{|y(t) - \bar{y}|^2}{2} = (y(t) - \bar{y}) \cdot (-\nabla\Phi(y(t)))\)
\(= -(\nabla\Phi(y(t)) - \nabla\Phi(\bar{y})) \cdot (y(t) - \bar{y}) \leq -\alpha|y(t) - \bar{y}|^2,\)

这意味着 \( y(t) \) 随时间以指数速率收敛到平衡点 \( \bar{y} \)。本问题的显式欧拉方案恰好对应于固定步长 \( \Delta t \) 的梯度下降算法，从而使我们能够最小化泛函 \( \Phi \)（参见第 2.7 节）。

### 引理 1.3

假设函数 \( f \) 关于状态变量是 \( L$-利普希茨连续的。显式欧拉方案是稳定的，稳定常数为 \( e^{LT} \)。

### 证明

我们可以写成

\(L = \sup_{0 \le t \le T, y \neq z} \frac{|f(t, y) - f(t, z)|}{|y - z|}.\)

通过复用定义 1.3 中的记号，我们有

\(|z_{n+1} - y_{n+1}| = |z_n - y_n + \Delta t(f(t_n, z_n) - f(t_n, y_n)) + \eta_n| \le (1 + L\Delta t)|z_n - y_n| + |\eta_n|.\)

基本不等式 \( 1+x \le e^x \)（对每个 \( x \ge 0 \) 成立）给出

\(|z_{n+1} - y_{n+1}| \le e^{L\Delta t}|z_n - y_n| + |\eta_n| \le e^{L\Delta t}(e^{L\Delta t}|z_{n-1} - y_{n-1}| + |\eta_{n-1}|) + |\eta_n| \le \dots \le e^{(n+1)L\Delta t}|z_0 - y_0| + \sum_{k=0}^n e^{(n-k)\Delta t}|\eta_k| \le e^{LT}\left(|z_0 - y_0| + \sum_{k=0}^n |\eta_k|\right).\)

### 定理 1.11

显式欧拉方案是稳定且一阶一致的。因此，它是收敛的，近似解与真实解之间的误差随 \( \Delta t \) 趋于 0。

该陈述保证了显式欧拉方案确实能够完成预期的工作：它提供了真实解的近似，且随着时间步长变小，近似效果越来越好。尽管如此，如果我们更详细地研究近似，就会发现存在一些可能非常显著的实际限制，以至于使用这种方法模拟某些问题可能变得不切实际。事实上，稳定常数为 \( e^{LT} \)。当 \( L \gg 1$ 时，为了在给定最终时间 \( T \) 下获得给定的精度，就必须选择非常小的时间步，从而进行大量运算，这意味着计算时间难以承受。（例如，假设 \( L = 10^{43} \)，且我们希望在区间 \( [0, 1] \) 上得到精度为 \( 10^{-2} \) 的解。由于误差由 \( e^{L\Delta t} \) 界定，必须取 \( \Delta t = 10^{-2}e^{-10^{43}} \)。）

重要的是，要警惕将这些困难归因于缺乏稳定性的语言滥用：显式欧拉方法是稳定的。然而，稳定性估计过于粗糙，以至于该方法在现实的计算条件下无法提供相关结果。这一讨论表明，数值方案的分析可以多么微妙。我们将在后面看到，在某些情况下，隐式欧拉方案 [1.12] 从这一稳定性标准来看可能更有效。

我们现在将看到，“数值方案”方法使我们能够构建皮卡–林德勒夫定理及其某些推广的替代证明。假设

$f$ 是一个在开集 $\mathscr{U} \subset \mathbb{R} \times \mathbb{R}^D$ 上的连续函数。[1.14]

设 $(t_{\text{init}}, y_{\text{init}}) \in \mathscr{U}$。我们取足够小的 $T_0 > 0$ 和 $r_0 > 0$，使得圆柱 $\mathscr{C}_0 = [t_{\text{init}}, t_{\text{init}} + T_0] \times \overline{B}(y_{\text{init}}, r_0) \subset \mathscr{U}$。由于函数 $f$ 是连续的且 $\mathscr{C}_0$ 是紧集，我们可以设

$M_0 = \sup \{ |f(t, y)|, (t, y) \in \mathscr{C}_0 \} < \infty.$

我们令$^6$ $T = \min(T_0, r_0/M_0)$。对于固定的 $N \in \mathbb{N} \setminus \{0\}$，我们在 $[t_{\text{init}}, t_{\text{init}} + T]$ 上引入步长 $h = T/N > 0$ 的划分，定义为

$t_0 = t_{\text{init}} < t_1 < ... < t_N = t_{\text{init}} + T, \quad t_{n+1} = t_n + h, \quad h = \frac{T}{N}.$

考虑由 $y_0 = y_{\text{init}}$ 和显式欧拉方案定义的递推关系所定义的向量 $y_0, y_1, ..., y_N$

$y_{n+1} = y_n + h f(t_n, y_n).$

我们将这些向量与在 $[t_{\text{init}}, t_{\text{init}} + T]$ 上定义的函数序列相关联，定义为

\(z^{(N)}(t) = \sum_{n=0}^{N-1} (y_n + (t - t_n) f(t_n, y_n)) \mathbf{1}_{t_n \le t < t_{n+1}}\)
\(= \sum_{n=0}^{N-1} \left( y_n + \frac{(t - t_n)}{h} (y_{n+1} - y_n) \right) \mathbf{1}_{t_n \le t \le t_{n+1}}.\)

6 注意，如果 $t$ 具有时间的量纲且 $y$ 具有长度的量纲，则 $f$ 和 $M_0$ 具有速度的量纲，而 $r_0$ 具有速度的量纲；因此，$r_0/M_0$ 具有时间的量纲。





## 引理 1.4.– 函数 $z^{(N)}$ 在 $[t_{\text{init}}, t_{\text{init}} + T]$ 上连续，并满足

$$
z^{(N)}(t) \in \overline{B}(y_{\text{init}}, r_0)
$$

对每个 $t \in [t_{\text{init}}, t_{\text{init}} + T]$ 和 $N \in \mathbb{N} \setminus \{0\}$ 成立。

### 证明.– 函数 $z^{(N)}$ 是分段 $\mathbb{P}_1$ 的，且连接处连续。特别是，这些函数是连续且分段 $C^1$ 的。直接归纳表明，对于每个 $n \in \{0, ..., N\}$，都有 $|y_n - y_0| \le nhM_0$。鉴于 $h$、$T$、$r_0$ 和 $M_0$ 的定义，这顺便表明 $(t_n, y_n) \in \mathscr{C}_0$。因此，如果 $t_n \le t \le t_{n+1}$，其中 $n \in \{0, ..., N - 1\}$，则

$$
\begin{aligned}
|z^{(N)}(t) - y_{\text{init}}| &\le |y_n - y_{\text{init}} + (t - t_n)f(t_n, y_n)| \\
&\le nhM_0 + (t - t_n)M_0 = (t - t_{\text{init}})M_0 \le TM_0 \le r_0.
\end{aligned}
$$

由此可见，$(t, z^{(N)}(t)) \in \mathscr{C}_0 \subset \mathscr{W}$。

此外，函数 $z^{(N)}$ 是分段 $C^1$ 的，且在点 $t_0, t_1, ..., t_N$ 之外的所有地方，都有 $\frac{d}{dt}z^{(N)}(t) = \sum_{n=0}^{N-1} f(t_n, y_n)\mathbf{1}_{t_n < t < t_{n+1}}$，这意味着对于几乎所有 $t \in [t_{\text{init}}, t_{\text{init}} + T]$，都有 $|\frac{d}{dt}z^{(N)}(t)| \le M_0$。因此，我们可以应用阿尔泽拉–阿斯科利定理 [GOU 11, 定理 7.49]：函数序列 $\{t \mapsto z^{(N)}(t), N \in \mathbb{N} \setminus \{0\}\}$ 在 $C^0([t_{\text{init}}, t_{\text{init}} + T]; \mathbb{R}^d)$ 中构成一个相对紧集，并且存在一个提取的子序列，在 $[t_{\text{init}}, t_{\text{init}} + T]$ 上一致收敛到一个连续函数 $z$。我们引入函数

$$
f^{(N)}(t) = \sum_{n=0}^{N-1} f(t_n, y_n)\mathbf{1}_{t_n \le t < t_{n+1}}.
$$

注意，对于每个 $n \in \{0, ..., N - 1\}$ 和 $t_n \le t < t_{n+1}$，都有

$$
\begin{aligned}
y_{\text{init}} + \int_{t_{\text{init}}}^t f^{(N)}(s) \, ds &= y_{\text{init}} + \sum_{k=0}^{n-1} \int_{t_k}^{t_{k+1}} f^{(N)}(s) \, ds + \int_{t_n}^t f^{(N)}(s) \, ds \\
&= y_0 + \sum_{k=0}^{n-1} hf(t_k, y_k) + (t - t_n)f(t_n, y_n) \\
&= y_n + (t - t_n)f(t_n, y_n) = z^{(N)}(t),
\end{aligned}
$$

这里使用了 $y_1 = y_0 + hf(t_0, y_0)$，$y_2 = y_1 + hf(t_1, y_1) = y_0 + hf(t_0, y_0) + hf(t_1, y_1)$。

由此可见，

$$
z^{(N)}(t) = y_{\text{init}} + \int_{t_{\text{init}}}^t f(s, z^{(N)}(s)) \, ds + \int_{t_{\text{init}}}^t (f^{(N)}(s) - f(s, z^{(N)}(s))) \, ds.
$$

## 定义 1.5.— 我们说 $f$ 在开集 $\mathscr{U} \subset \mathbb{R} \times \mathbb{R}^d$ 上关于状态变量是局部利普希茨连续的，如果对于每个紧集 $K \subset \mathscr{U}$，存在一个 $L_K > 0$，使得对于所有满足 $(s, y_1) \in K$ 和 $(s, y_2) \in K$ 的 $s, y_1, y_2$，以下关系成立：

$$
|f(s, y_1) - f(s, y_2)| \le L_K |y_1 - y_2|.
$$

在此假设下，并保留前一段的记号，我们得到

$$
z^{(N)}(t) - z^{(M)}(t) = \int_{t_{\text{init}}}^t (f^{(N)}(s) - f^{(M)}(s)) \, ds
$$

因此，

$$
|z^{(N)}(t) - z^{(M)}(t)| \le \int_{t_{\text{init}}}^t |f^{(N)}(s) - f(s, z^{(N)}(s))| \, ds + \int_{t_{\text{init}}}^t |f(s, z^{(N)}(s)) - f(s, z^{(M)}(s))| \, ds + \int_{t_{\text{init}}}^t |f(s, z^{(M)}(s)) - f^{(M)}(s)| \, ds.
$$

通过遵循与上述类似的推理，利用 $f$ 在 $\mathscr{C}_0$ 上的一致连续性，对于每个 $\epsilon > 0$，都有

$$
\int_{t_{\text{init}}}^t |f^{(N)}(s) - f(s, z^{(N)}(s))| \, \mathrm{d}s \le T\epsilon, \qquad \int_{t_{\text{init}}}^t |f^{(M)}(s) - f(s, z^{(M)}(s))| \, \mathrm{d}s \le T\epsilon
$$

前提是 $N$ 和 $M$ 足够大。我们将 $f$ 在 $\mathscr{C}_0$ 上的利普希茨常数记为 $L_0$，使得

$$
\int_{t_{\text{init}}}^t |f(s, z^{(N)}(s)) - f(s, z^{(M)}(s))| \, \mathrm{d}s \le L_0 \int_{t_{\text{init}}}^t |z^{(N)}(s) - z^{(M)}(s)| \, \mathrm{d}s.
$$

由此可见，

$$
|z^{(N)}(t) - z^{(M)}(t)| \le 2T\epsilon + L_0 \int_{t_{\text{init}}}^t |z^{(N)}(s) - z^{(M)}(s)| \, \mathrm{d}s
$$

对于足够大的 $N$ 和 $M$。格朗沃尔不等式意味着

$$
|z^{(N)}(t) - z^{(M)}(t)| \le 2T e^{L_0 T} \epsilon.
$$

因此，$(z^{(N)})_{N \in \mathbb{N}}$ 是 $C^0([t_{\text{init}}, t_{\text{init}} + T])$ 中关于一致范数的柯西序列，并且在 $[t_{\text{init}}, t_{\text{init}} + T]$ 上一致收敛到一个连续函数 $z$。利用 $f$ 的连续性，我们还表明 $z$ 满足 [1.15] 中的积分表述。

最后，请注意，$f$ 的局部利普希茨性质也允许我们通过再次应用格朗沃尔不等式来证明唯一性。设 $z_1, z_2$ 是满足

$$
z_j(t) = y_{\text{init}, j} + \int_{t_{\text{init}}}^t f(s, z_j(s)) \, \mathrm{d}s
$$

在 $[t_{\text{init}}, t_{\text{init}} + T]$ 上的连续函数。设 $K \subset \mathscr{D}$ 表示一个紧致域，使得对于每个 $t \in [t_{\text{init}}, t_{\text{init}} + T]$ 和 $j \in \{1, 2\}$，都有 $(t, z_j(t)) \in K$。因此，我们有

$$
|z_1(t) - z_2(t)| \le |y_{\text{init}, 1} - y_{\text{init}, 2}| + L_K \int_{t_{\text{init}}}^t |z_1(s) - z_2(s)| \, \mathrm{d}s
$$

这意味着

$$
|z_1(t) - z_2(t)| \le |y_{\text{init}, 1} - y_{\text{init}, 2}| e^{L_K (t - t_{\text{init}})}.
$$

我们现在将专注于一类特定的微分方程，通过假设方程 [1.1] 右端具有某些性质。

## 定义 1.6.– 我们说问题 [1.1] 是 *耗散的*，如果函数 $f$ 满足

$$
(f(t, y_1) - f(t, y_2), y_1 - y_2) \le 0
$$

对于所有 $t, y_1, y_2$，使得 $(t, y_1) \in \mathscr{W}, (t, y_2) \in \mathscr{W}$。

每当函数 $f$ 可微时，我们就有一个使用 $f$ 的雅可比矩阵（关于状态变量）的实用准则。

## 引理 1.5.– 假设 $f$ 可微。那么，如果对于每个 $(t, y) \in \mathscr{W}$ 和每个向量 $\xi \in \mathbb{R}^D$，都有

$$
\nabla_y f(t, y) \cdot \xi \le 0.
$$

则该问题是耗散的。

如前所述，隐式欧拉格式的构建基于求解方程

$$
z = y_n + \Delta t f(t_n + \Delta t, z)
$$

的可能性，其中未知数为 $z$，且 $y_n \in \mathbb{R}^D$、$t_n$ 和 $\Delta t > 0$ 是固定的。如果这个方程确实有解，那么它就定义了格式的下一次迭代，该迭代将成为 [1.1] 在时刻 $t_{n+1}$ 处解的近似。这种方法之一涉及引入函数 $\Phi : y \mapsto y_n + \Delta t f(t_n + \Delta t, y)$ 并证明证明定点存在性的条件。因此，通过使用巴拿赫定理，我们表明

- 如果函数 $f$ 在状态变量上是全局利普希茨连续的，则存在一个 $L > 0$，使得对于所有 $t \in [t_{\text{init}}, t_{\text{init}} + T]$ 和 $y_1, y_2 \in \mathscr{W}$，都有 $|f(t, y_1) - f(t, y_2)| \le L|y_1 - y_2|$，
- 并且如果 $\Delta t < \frac{1}{L}$，

那么函数 $\Phi$ 在 $\mathbb{R}^D$ 上是一个收缩映射，并且有一个唯一的定点 $z = y_{n+1}$。这个说法不太令人满意，因为它对时间步长 $\Delta t$ 引入了一个约束，仅仅是为了允许有效地构建格式。对于耗散问题，可以在一定程度上放宽这一限制。

## 提议 1.3.– 假设问题 [1.1] 是耗散的。在这种情况下，*对于每个时间步长* $\Delta t > 0$，隐式欧拉格式 [1.12] 是定义良好的；该格式是一阶的、稳定的，因此是收敛的。

### 证明.– 设 $n \in \{0, ..., N-1\}$。对于固定的 $y_n$ 和 $\Delta t > 0$，要使用隐式欧拉格式确定下一个迭代项 $y_{n+1}$，就有必要找到函数

$$
y \mapsto y - y_n - h f(t_n + h, y).
$$

的根。





我们引入映射

\[ F_n : (h, y) \in \mathbb{R} \times \mathbb{R}^D \mapsto y - y_n - hf(t_n + h, y) \in \mathbb{R}^D. \]

注意 \( F_n(0, y_n) = y_n - y_n = 0 \)。设 \( (\bar{h}, \bar{y}) \) 是 \( F_n \) 的一个根，即 \( F_n(\bar{h}, \bar{y}) = 0 \)。\( F_n \) 在点 \( (\bar{h}, \bar{y}) \) 处的雅可比矩阵表示为

\[ \nabla_y F_n(\bar{h}, \bar{y}) = \mathbb{I} - h \nabla_y f(t_n + \bar{h}, \bar{y}). \]

由于问题的耗散性，对于每个 \( \xi \in \mathbb{R}^D \)，我们有

\[ \nabla_y F_n(\bar{h}, \bar{y})\xi \cdot \xi \ge |\xi|^2 \]

且 \( \nabla_y F_n(\bar{h}, \bar{y}) \) 是一个可逆矩阵（因为与之关联的线性映射是一对一的）。根据隐函数定理 1.4，从 \( (\bar{h}, \bar{y}) \) 出发，我们可以在 \( \bar{h} \) 的一个邻域内定义一条曲线 \( h \mapsto y_h \in \mathbb{R}^D \)，使得

\[ F_n(h, y_h) = 0, \quad y_{\bar{h}} = \bar{y}. \]

我们引入集合

\[ \mathscr{E} = \{ \bar{h} > 0, \text{ such that for all } 0 < h < \bar{h}, \text{ there exists } y_h \in \mathbb{R}^D, \text{ a solution of } F_n(h, y_h) = 0 \}. \]

我们刚刚看到这个集合非空。首先注意，对于固定的 \( \bar{h} \)，最多只存在一个向量 \( \bar{y} \) 使得 \( y \mapsto F_n(\bar{h}, y) \) 为零。确实，如果 \( \bar{y}_1 \) 和 \( \bar{y}_2 \) 满足 \( \bar{y}_1 - y_n - \bar{h}f(t_n + \bar{h}, \bar{y}_1) = \bar{y}_2 - y_n - \bar{h}f(t_n + \bar{h}, \bar{y}_2) \)，那么

\[ |\bar{y}_1 - \bar{y}_2|^2 = \bar{h}(f(t_n + \bar{h}, \bar{y}_1) - f(t_n + \bar{h}, \bar{y}_2)) \cdot (\bar{y}_1 - \bar{y}_2) \]
\[ = \bar{h} \int_0^1 \nabla_y f(t_n + \bar{h}, \bar{y}_2 + s(\bar{y}_1 - \bar{y}_2))(\bar{y}_1 - \bar{y}_2) \cdot (\bar{y}_1 - \bar{y}_2) \, \mathrm{d}s \le 0 \]

这确实意味着 \( \bar{y}_1 = \bar{y}_2 \)。假设 \( h_* = \sup \mathscr{E} < \infty \)。考虑 \( \mathscr{E} \) 中元素的一个序列 \( (h_k)_{k \in \mathbb{N}} \)，使得 \( \lim_{k \to \infty} h_k = h_* \)，以及与之关联的 \( F_n \) 的根序列 \( (\bar{y}_k)_{k \in \mathbb{N}} \)：

\[ \bar{y}_k = y_n + h_k f(t_n + h_k, \bar{y}_k) = y_n + h_k \big( f(t_n + h_k, \bar{y}_k) - f(t_n + h_k, y_n)) + h_k f(t_n + h_k, y_n). \]

从这个关系中，我们推导出以下估计：

\[ |\bar{y}_k - y_n|^2 \le h_k |f(t_n + h_k, y_n)| |\bar{y}_k - y_n| + h_k (\underbrace{f(t_n + h_k, \bar{y}_k) - f(t_n + h_k, y_n)}_{\le 0}) \cdot (\bar{y}_k - y_n) \]

这意味着

\[ |\bar{y}_k| \le |\bar{y}_k - y_n| + |y_n| \le |y_n| + h_k |f(t_n + h_k, y_n)|. \]

因此，序列 \( (\bar{y}_k)_{k \in \mathbb{N}} \) 是有界的。我们现在找一个子序列，使得 \( \lim_{k \to \infty} h_{k_\ell} = h_* \) 且 \( \lim_{k \to \infty} \bar{y}_{k_\ell} = \bar{y}_* \in \mathbb{R}^D \)。利用 \( f \) 的连续性，我们得到

\[ \bar{y}_* - y_n - h_* f(t_n + h_*, \bar{y}_*) = F_n(h_*, \bar{y}_*) = 0. \]

此外，如果 \( 0 < h < h_* \)，那么对于足够大的 \( k \)，我们有 \( 0 < h < h_k < h_* \)，因此存在 \( y_h \in \mathbb{R}^D \) 使得 \( F_n(h, y_h) = 0 \)。这意味着 \( h_* \in \mathscr{E} \)。这与 \( h_* \) 的定义矛盾，因为隐函数定理将允许构造 \( F_n \) 的根 \( (h, y_h) \)，其中 \( h > h_* \)。我们得出结论：\( h_* = +\infty \)，且隐式欧拉格式定义良好，对步长 \( h \) 没有限制。

为了研究稳定性，我们考虑由 \( y_0, z_0 \) 定义的序列及关系

\[ y_{n+1} = y_n + hf(t_n + h, y_{n+1}), \quad z_{n+1} = z_n + hf(t_n + h, z_{n+1}) + \eta_n \]

其中 \( (\eta_n)_{n \in \mathbb{N}} \) 是 \( \mathbb{R}^D \) 中的一个给定序列。我们有

\[ |y_{n+1} - z_{n+1}|^2 = |y_{n+1} - z_{n+1}| (|y_n - z_n| + |\eta_n|) + h (\underbrace{f(t_n + h, y_{n+1}) - f(t_n + h, z_{n+1})}_{\le 0}) \cdot (y_{n+1} - z_{n+1}) \le |y_{n+1} - z_{n+1}| (|y_n - z_n| + |\eta_n|). \]

这意味着

\[ |y_{n+1} - z_{n+1}| \le |y_n - z_n| + |\eta_n| \le |y_0 - z_0| + \sum_{k=0}^n |\eta_k|. \]

稳定性常数为 1：在这里，与显式欧拉格式 [1.11] 的稳定性分析相比，出现了一个关键差异，后者的稳定性常数取决于 f 的 Lipschitz 常数和最终时间。

最后，为了描述一致性，我们可以写

\[ \epsilon_n = y(t_{n+1}) - y(t_n) - h f(t_{n+1}, y(t_{n+1})) \]
\[ = \int_{t_n}^{t_{n+1}} y'(s) \, ds - \int_{t_n}^{t_{n+1}} ds \, y'(t_{n+1}) = - \int_{t_n}^{t_{n+1}} \left( \int_s^{t_{n+1}} y''(\sigma) \, d\sigma \right) \, ds. \]

这使得我们可以例如从上方对其进行界限：

\[ |\epsilon_n| \le \|y''\|_{L^\infty(0,T)} h^2. \]

因此，我们可以结束对隐式欧拉格式收敛性的讨论。

显式和隐式欧拉格式都是一阶一致、稳定，因此收敛。然而，对于某些微分方程，可能有充分的理由偏好隐式方法，因为它提供了更有利的估计。这些现象非常微妙，其分析很棘手。

为此，我们将尝试量化数值解远离真实解的倾向。设 \( T > 0 \) 为严格小于解 \( t \mapsto y(t) \) 生命周期的模拟时间，我们假设该解从初始时间 \( t_{\text{init}} = 0 \) 定义。我们可以写

\[ M = \max \left\{ |y(t)|, \quad 0 \le t \le T \right\}. \]

近似解 \( y_n \) 留在球 \( B(0, M) \) 内没有明显理由。此外，对于给定的 \( C > 0 \)，我们想知道在什么条件下近似解留在 \( B(0, M + C) \) 内。为了进行此研究，我们假设 \( B(0, M + C) \subset \mathscr{U} \)，并将 \( f \) 在 \( [0, T] \times \mathscr{U} \) 上的 Lipschitz 常数记为 \( L \)（即对于所有 \( 0 \le t \le T \) 和 \( x, y \in \mathscr{U} \)，有 \( |f(t, x) - f(t, y)| \le L|x - y| \)）。回顾

\[ y_n = e_n + y(t_n), \quad e_n = y_n - y(t_n) \]

使得 \( |y_n| \le M + |e_n| \)，问题归结为估计局部误差 \( e_n \)。对于隐式欧拉格式，我们有

\[ y_{n+1} = y_n + h f(t_{n+1}, y_{n+1}), \]

\[ y(t_{n+1}) = y(t_n) + h f(t_{n+1}, y(t_{n+1})) + \epsilon_n \]

使得

\[ e_{n+1} = e_n + h(f(t_{n+1}, y_{n+1}) - f(t_{n+1}, y(t_{n+1}))) - \epsilon_n. \]

利用问题具有耗散性这一事实，可得

\[ |e_{n+1}|^2 = (e_n - \epsilon_n) \cdot e_{n+1} + h(\underbrace{f(t_{n+1}, y_{n+1}) - f(t_{n+1}, y(t_{n+1}))}_{\le 0} \cdot (y_{n+1} - y(t_{n+1})) \le (|e_n| + |\epsilon_n|) |e_{n+1}| \]

因此，\( |e_{n+1}| \le |e_n| + |\epsilon_n| \)。然而，我们已经看到

\[ |\epsilon_n| = |y(t_{n+1}) - y(t_n) - h f(t_{n+1}, y(t_{n+1}))| \]
\[ = \left| \int_{t_n}^{t_{n+1}} y'(s) \, ds - \int_{t_n}^{t_{n+1}} y'(t_{n+1}) \, ds \right| \]
\[ \le \int_{t_n}^{t_{n+1}} |y'(s) - y'(t_{n+1})| \, ds = \int_{t_n}^{t_{n+1}} \left| \int_s^{t_{n+1}} y''(\sigma) \, d\sigma \right| \, ds \]
\[ \le h \int_{t_n}^{t_{n+1}} |y''(\sigma)| \, d\sigma. \]

因此，我们可以通过直接归纳建立

\[ |\epsilon_n| \le |\epsilon_0| + h \int_0^{t_n} |y''(\sigma)| \, d\sigma. \]

（同样，这一关系表明隐式欧拉格式收敛。）我们可以因此得到估计

\[ |y_n| \le M + h \|y''\|_{L^1(0,T)}. \]

这意味着，只要 \( h \le \frac{C}{\|y''\|_{L^1(0,T)}} \)，数值解就留在 \( B(0, M + C) \) 内。

对于显式欧拉格式，我们有

\[ y_{n+1} = y_n + h f(t_n, y_n), \]
\[ y(t_{n+1}) = y(t_n) + h f(t_n, y(t_n)) + \epsilon_n \]

所以

\[ |e_{n+1}| \le |e_n| + h|f(t_n, y_n) - f(t_n, y(t_n))| + |\epsilon_n|. \]

我们假设 \( y_n \in B(0, M+C) \)。利用 \( f \) 在 \( [0,T] \times B(0, M+C) \) 上关于状态变量是 \( L \)-Lipschitz 的事实，以及局部一致性误差的估计 \( |\epsilon_n| \le \frac{\|y'''\|_\infty}{2} h^2 \)，我们得到

\[ |e_{n+1}| \le (1+Lh)|e_n| + \frac{\|y'''\|_\infty}{2} h^2 \]

这导致

\[ |e_{n+1}| \le e^{LT} \left( |e_0| + \frac{\|y'''\|_\infty}{2L} h \right). \]

因此，所需的估计 \( (y_{n+1} \in B(0, M+C)) \) 在以下限制性条件下满足

\[ h e^{LT} \frac{\|y'''\|_\infty}{2L} \le C. \]

对于固定的 \( T \) 和 \( C \)，\( L \) 越大，时间间隔 \( h \) 必须越小，且该条件比利用方程的耗散性为隐式格式所示的条件更具限制性。

这一讨论揭示，事实上，数值格式存在多种稳定性概念，它们根据所考虑的问题而多少相关，并可以与格式的能力相关联：

- a) 不以无控制的方式放大数值近似引入的扰动（关于误差的稳定性）；
- b) 产生一个在尽可能接近连续问题解的域内保持有界的近似解；
- c) 提供一个保持连续解已知性质（正性、能量守恒等）的解；

7 相关的误差是格式本身产生的误差：连续问题的解不满足定义格式的递推公式，我们可以思考这种一致性误差是如何由格式传播的。这一一致性误差是主导现象；特别是，它在很大程度上支配了所谓的“机器舍入误差”，后者源于计算机上实数的表示方式！

8 就这一点而言，我们可以比较求解 \( y'(t) = -ay(t) \)（其中 \( a > 0 \)）的隐式和显式欧拉格式。连续解是已知的：如果 \( y(0) = y_{init} \)，则 \( y(t) = e^{-at} y_{init} \)，当 \( y_{init} \ge 0 \) 时它是非负的。显式欧拉格式可以写成 \( y_{n+1} = (1 - a\Delta t)y_n \)；在约束 \( \Delta t < 1/a \) 下，它仅保留非负值。隐式欧拉格式可以写成 \( y_{n+1} = (1 + a\Delta t)^{-1} y_n \)，并保证无论 \( \Delta t > 0 \) 如何，所有迭代都是非负的。对于隐式格式，如果 \( a < 0 \)，则对时间步长存在约束。





- d) 耗散某些量。

最后两个方面将在我们研究哈密顿问题时更详细地讨论。

为了结束对欧拉格式的介绍，我们现在将回到隐式方法的实际实现。我们已经看到，当 \(y_n\) 已知时，每次新的迭代都构造为非线性问题的解

\(z = y_n + \Delta t f(t_n + \Delta t, z).\)

我们引入以下函数，该函数由 \(t_n, y_n,\) 和 \(\Delta t\) 参数化：

\(\Psi : z \in \mathbb{R}^D \longmapsto z - y_n - \Delta t f(t_n + \Delta t, z).\)

因此，我们寻求一种能够计算函数 \(\Psi\) 的根（近似值）的过程。该构造依赖于一个迭代过程——牛顿法——其主要思想如下。如果 \(z_*\) 满足 \(\Psi(z_*) = 0\)，则泰勒公式导出

\(\Psi(z_*) = 0 = \Psi(z) + \nabla \Psi(z)(z_* - z) + \|z_* - z\|\epsilon(z_* - z) \text{ with } \lim_{|h| \to 0} \epsilon(h) = 0.\)

其思想是仅考虑右侧项的主导部分，因此它是 \(z_*\) 的线性函数，以定义一个序列，我们将尝试证明它确实趋近于 \(z_*\)。更具体地说，我们取一个向量 \(z^{(0)}\)，然后定义以下迭代方案：

- a) 构造矩阵

\(M^{(k)} = \begin{pmatrix} \partial_{z_1} \Psi_1(z^{(k)}) & \partial_{z_2} \Psi_1(z^{(k)}) & \dots & \partial_{z_D} \Psi_1(z^{(k)}) \\ \partial_{z_1} \Psi_2(z^{(k)}) & \partial_{z_2} \Psi_2(z^{(k)}) & \dots & \partial_{z_D} \Psi_2(z^{(k)}) \\ \vdots & \vdots & & \vdots \\ \partial_{z_1} \Psi_D(z^{(k)}) & \partial_{z_2} \Psi_D(z^{(k)}) & \dots & \partial_{z_D} \Psi_D(z^{(k)}) \end{pmatrix},\)

（它是在 \(z^{(k)}\) 处计算的 \(\Psi\) 的雅可比矩阵。）

- b) 求解线性系统 \(M^{(k)}\zeta^{(k)} = \Psi(z^{(k)}),\)

- c) 令 \(z^{(k+1)} = z^{(k)} - \zeta^{(k)}.\)

换句话说，由于 $M^{(k)} = \nabla\Psi(z^{(k)})$，$z^{(k+1)}$ 满足

$$\Psi(z^{(k)}) + \nabla\Psi(z^{(k)}) \cdot (z^{(k+1)} - z^{(k)}) = 0$$

（或 $z^{(k+1)} = z^{(k)} - [\nabla\Psi(z^{(k)})]^{-1}\Psi(z^{(k)})$。然而，在实践中，求解一个线性系统比计算矩阵的逆更可取。该算法的效率由以下陈述证实。）

### 定理 1.12（牛顿法的收敛性）

设 $\Psi : \mathbb{R}^D \to \mathbb{R}^D$ 为一个 $C^2$ 函数，且 $z_* \in \mathbb{R}^D$ 满足 $\Psi(z_*) = 0$。假设矩阵 $\nabla\Psi(z_*) \in \mathcal{M}_D(\mathbb{R})$ 是可逆的。存在一个 $\epsilon > 0$，使得如果 $|z^{(0)} - z_*| \le \epsilon$，则对于每个 $k \in \mathbb{N}$，我们有 $|z^{(k)} - z_*| \le \epsilon$，且序列 $(z^{(k)})_{k \in \mathbb{N}}$ 趋向于 $z_*$。

我们将看到 $z^{(k)}$ 趋向于 $z_*$ 的收敛速度很快：我们将确实建立存在一个 $\kappa > 0$，使得

$$|z^{(k+1)} - z_*| \le \kappa |z^{(k)} - z_*|^2.$$ [1.16]

我们说收敛是 _二次_ 的。确实，我们可以写 $r^{(k)} = \kappa |z^{(k)} - z_*|$，它满足 $r^{(k+1)} \le (r^{(k)})^2$。直接递推导出估计

$$r^{(k)} \le (r^{(0)})^{2^k}$$

这证明了 $\lim_{k \to \infty} |z^{(k)} - z_*| = \lim_{k \to \infty} \frac{r^{(k)}}{\kappa} = 0$，前提是 $r^{(0)} \le \kappa \epsilon < 1$。

然而，该方法的成功取决于初始迭代是否“足够接近”所需的点 $z_*$。在实践中，我们不知道 $z_*$ 或 $\kappa$（因此也不知道 $\epsilon$）。算法可能不收敛，并且无法正确确定 $z_*$。在这种情况下，我们必须找到另一种方法来接近 $z_*$，即使只是近似，但要足够好以便回到牛顿法。最后，正如我们将在证明中看到的，假设 $\nabla\Psi(z_*)$ 可逆是至关重要的。图 1.1 显示了该方法的一个收敛缺陷。我们研究的函数 $\Psi$ 在原点附近等于 $\pi x^2/2$：它在该点处为零，该点也是函数的一个极小值。除了在 0 的“小”邻域内，函数 $\Psi$ 是线性的，斜率相当小。此外，该函数的构造方式使得这种行为规律地重复出现。如图所示，当牛顿法从一个不足够接近原点的点开始时，它会在两个值之间振荡。

### 定理 1.12 的证明

第一阶段是确保当 $z$ 位于 $z_*$ 的足够小邻域内时，矩阵 $\nabla\Psi(z)$ 保持可逆。我们可以写

$$\nabla\Psi(z) = \nabla\Psi(z_*) - (\nabla\Psi(z_*) - \nabla\Psi(z)) = \nabla\Psi(z_*) (I - M(z))$$

$$\text{with } M(z) = [\nabla\Psi(z_*)]^{-1} (\nabla\Psi(z_*) - \nabla\Psi(z)).$$

![](img/37e215dcb7e89ca3a6f4fef860ad1174_61_0.png)

图 1.1. 牛顿法不收敛的示意图。算法从标记为 x 的点开始，并在由 • 指示的两个值之间振荡

然而，请回顾，如果 \( H \in \mathcal{M}_D(\mathbb{R}) \) 满足 \(\|H\| < 1\)，则 \((I - H)\) 是可逆的。级数 \(\sum_{k=0}^{\infty} H^k\) 通常收敛且 \((I - H)^{-1} = \sum_{k=0}^{\infty} H^k\)。因此，每当矩阵 \(M(z)\) 的范数严格小于 1 时，\(\nabla \Psi(z)\) 就是可逆的，作为可逆矩阵的乘积。对于 \(z = z_*\)，我们有 \(M(z) = 0\) 且 \(z \mapsto \nabla \Psi(z)\) 是连续的。由此可知，存在一个 \(\epsilon_1 > 0\)，使得对于每个 \(|z - z_*| < \epsilon_1\)，我们有 \(\|M(z)\| < 1\)，因此 \(\nabla \Psi(z)\) 是可逆的。此外，对于 \(|z - z_*| \le \epsilon_1\)，我们有

\(\|\nabla \Psi(z)\|^{-1} = \|(I - M(z))^{-1} \nabla \Psi(z_*)\|^{-1} \le \|(I - M(z))^{-1}\| \|\nabla \Psi(z_*)\|^{-1} \le \|\nabla \Psi(z_*)\|^{-1} \sum_{k=0}^{\infty} \|M(z)\|^k = \frac{\|\nabla \Psi(z_*)\|^{-1}}{1 - \|M(z)\|}.\)

接下来，我们写 \(\kappa_1 > 0\)，使得对于所有 \(|z - z_*| \le \epsilon_1\)，我们有

\(\|[\nabla \Psi(z)]^{-1}\| \le \kappa_1.\)

假设对于某个 $\epsilon > 0$，有 $|z^{(k)} - z_*| \le \epsilon < \epsilon_1$。我们将 $z^{(k+1)}$ 定义为线性问题的解

\(\nabla \Psi(z^{(k)})(z^{(k+1)} - z^{(k)}) + \Psi(z^{(k)}) = 0.\)

由于 \(\Psi(z_*) = 0\)，我们可以将关系重写为

\(\nabla \Psi(z^{(k)})(z^{(k+1)} - z_*) - \nabla \Psi(z^{(k)})(z^{(k)} - z_*) + \Psi(z^{(k)}) - \Psi(z_*) = 0.\)

因此，我们有

\(\nabla \Psi(z^{(k)})(z^{(k+1)} - z_*) = \nabla \Psi(z^{(k)})(z^{(k)} - z_*)\)
\(+ \int_0^1 \frac{d}{dt} \left( \Psi(z^{(k)} + t(z_* - z^{(k)})) \right) dt\)
\(= \int_0^1 \left( \nabla \Psi(z^{(k)}) - \nabla \Psi(z^{(k)} + t(z_* - z^{(k)})) \right) (z^{(k)} - z_*) dt\)
\(= - \int_0^1 \int_0^1 t D^2 \Psi(z^{(k)} + \theta t(z_* - z^{(k)})) (z^{(k)} - z_*, z^{(k)} - z_*) d\theta dt.\)

然而，对于每个 $0 \le \theta, t \le 1$，有 $|z^{(k)} + \theta t(z_* - z^{(k)}) - z_*| = (1 - \theta t)|z^{(k)} - z_*| \le \epsilon \le \epsilon_1$，并且由于 \(\Psi\) 是 $C^2$ 类函数，存在一个 $\kappa_2 > 0$，使得对于所有 $|u - z_*| \le \epsilon_1$ 和每个 \(\xi \in \mathbb{R}^D\)，我们有 $|D^2\Psi(u)(\xi, \xi)| \le \kappa_2|\xi|^2$。由此可得

\(\left| \int_0^1 \int_0^1 t D^2\Psi(z^{(k)} + \theta t(z_* - z^{(k)}))(z^{(k)} - z_*, z^{(k)} - z_*) \, d\theta \, dt \right| \le \kappa_2 |z^{(k)} - z_*|^2.\)

通过写 \(\kappa = \kappa_1 \kappa_2\)，我们推导出

\(|z^{(k+1)} - z_*| \le \kappa |z^{(k)} - z_*|^2.\)

然而，我们假设了 $|z^{(k)} - z_*| \le \epsilon < \epsilon_1$，这意味着 $|z^{(k+1)} - z_*| \le \kappa \epsilon^2$。为了重复该论证，我们将强加 $0 < \epsilon < \min(\frac{1}{\kappa}, \epsilon_1)$，这样由此定义的序列的所有元素都满足 $|z^{(k)} - z_*| \le \epsilon$。此讨论使我们能够通过构造证明 [1.16]，其中 $\kappa \epsilon < 1$，因此定理 1.12 得证。\(\square\)

回到隐式欧拉方法，我们通过对函数 \(\Psi(z) = z - y_n - \Delta t f(t_n + \Delta t, z)\) 应用牛顿算法来定义 $y_{n+1}$，其中 $z^{(0)} = y_n$。为了使 \(\lim_{k \to \infty} z^{(k)}\) 在数值上可访问，我们设置一个停止准则，当相对误差 \(\frac{|z^{(k+1)} - z^{(k)}|}{|z^{(k)}|}\) 超过先前设定的容差限度时停止迭代过程。





### 1.2.4. 高阶方案

获得高阶方法的想法涉及从高阶数值积分方法中汲取灵感。梯形法则（参见附录 2）使我们能够得到方案

\(y_{n+1} = y_n + \frac{\Delta t}{2} \left( f(t_n, y_n) + f(t_{n+1}, y_{n+1}) \right),\)

它是隐式性质的。因此，有必要分析使定义 \(y_{n+1}\) 成为可能的条件。这是克兰克-尼科尔森方法。假设 \(f\) 足够正则，并将当 \(h \to 0\) 时趋于 0 的函数记为 \(\epsilon(h)\)，局部一致性误差可表示为

\(\epsilon_n = y(t_{n+1}) - y(t_n) - \frac{\Delta t}{2} \left( f(t_n, y(t_n)) + f(t_{n+1}, y(t_{n+1})) \right)\)
\(= y'(t_n) \Delta t + y''(t_n) \frac{\Delta t^2}{2} - \frac{\Delta t}{2} \left( 2 f(t_n, y(t_n)) + \partial_t f(t_n, y(t_n)) \Delta t \right.\)
\(\left. + \nabla_y f(t_n, y(t_n)) \left( y(t_{n+1}) - y(t_n) \right) + \dots \right) + \Delta t^2 \epsilon(\Delta t).\)

然而，\(y'(t) = f(t, y(t))\) 并且通过求导，我们有

\(y''(t) = \frac{\mathrm{d}}{\mathrm{d}t} \left[ f(t, y(t)) \right] = \partial_t f(t, y(t)) + \nabla_y f(t, y(t)) \cdot y'(t)\)
\(= \partial_t f(t, y(t)) + \nabla_y f(t, y(t)) \cdot f(t, y(t)).\)

由此可见，局部一致性误差为 \(\epsilon_n = \Delta t^2 \epsilon(\Delta t)\)。因此，克兰克-尼科尔森方案是二阶一致的。

为了获得更高阶，有必要将积分

\(\int_{t_n}^{t_{n+1}} f(s, y(s)) \, \mathrm{d}s\)

表示为线性组合 \(\sum_{j=1}^J \beta_j f(t_n^j, y_n^j)\) 的形式，其中中间值 \(y_n^j\) 本身也作为前序点的组合得到

\(y_n^j = y_n + \sum_{k=1}^{j-1} \alpha_{j,k} f(t_n^k, y_n^k)\)

其中

\(t_n^j = t_n + \gamma^j \Delta t, \quad 0 < \gamma^j < 1, \quad \sum_{j=1}^J \alpha_{j,k} = \gamma^k.\)

我们由此得到 *Runge-Kutta 方案* 家族。系数的值已列出。这些方法仍然是显式的，但步骤 \(t_{n+1}\) 是在多个阶段中完成的。

### 1.2.5. Leslie 方程（Perron–Frobenius 定理，幂法）

我们在此考虑一个种群动态问题。我们将种群分为 $n$ 个年龄类。在时刻 $t \ge 0$ 时，$x_j(t)$ 是第 $j^{\text{th}}$ 类中的个体数量。其动态取决于

- 年龄类的生育率：$f_j > 0$ 是第 $j$ 类个体产生的新生儿（即第 1 类个体）的平均率；
- 过渡率 $0 \le t_{j+1,j} < 1$，它给出了年龄类别 $j$ 中可以到达年龄类别 $j+1$ 的个体比例。

种群的行为完全由 Leslie 矩阵描述

![](img/37e215dcb7e89ca3a6f4fef860ad1174_64_0.png)

我们将分析种群在长时下的渐近行为与矩阵 $L$ 的显著谱性质之间的关系。有关 Leslie 模型的更多细节，我们请读者参阅 [CUS 98] 和原始文章 [LES 45, LES 48]。

#### 1.2.5.1. 离散时间模型

我们首先考虑离散时间。两个时刻 k 和 k + 1 之间种群的演化由线性关系定义

\(X^{(k+1)} = L X^{(k)}\)

其中 $X^{(k)} = (x_1^{(k)}, \dots, x_n^{(k)})$ 是描述时刻 $k \in \mathbb{N}$ 时年龄类中种群分布的向量。即使从生物学角度并不十分准确，我们也可以先从仅涉及单一类的标量情况开始研究。在这种情况下，序列 $x^{(k)}$ 是一个简单的等比数列

\(x^{(k)} = (t+f)x^{(k-1)} = \dots = (t+f)^k x^{(0)}\)

其渐近行为取决于比值

$$\lim_{k \to \infty} x^{(k)} = \begin{cases} x^{(0)} & \text{if } t+f=1, \\ 0 & \text{if } t+f<1, \\ +\infty & \text{if } t+f>1. \end{cases}$$

换句话说，动态由数 $R = \frac{f}{1-t}$ 控制，其中 $f > 0$ 且 $0 \le t < 1$，我们将其描述为级数形式

\(R = \sum_{k=0}^{\infty} t^k = f + ft + ft^2 + ft^3 + \dots\)

其中 $t$ 是从年龄 k 到年龄 k + 1 的概率，特别是从年龄 1 到年龄 2，$t^2$ 是存活到年龄 2 的概率，$t^3$ 是存活到年龄 3 的概率，等等。我们将这些数字乘以 f，即给定年龄个体可能生育的婴儿数量。因此，R 被解释为个体在整个生命周期内的婴儿数量。在向量情况下，种群在长时间尺度上的渐近行为可以从矩阵 L 的谱性质推导出来。更具体地说，我们将使用 Perron–Frobenius 定理 [FRO 12, PER 07]，正如我们将看到的，它有几个版本，结论略有不同。

### THEOREM 1.13 (Perron–Frobenius 定理)

- i) 谱半径 $\rho := \sup \{|\lambda|, \text{where } \lambda \in \mathbb{C} \text{ is an eigenvalue of } A\}$ 是 A 的单特征值；
- ii) 存在与特征值 $\rho$ 相关的 A 的特征向量 v，其分量严格为正；
- iii) A 的每个其他特征值 \(\lambda\) 满足 \(|\lambda| < \rho\);
- iv) 存在与特征值 $\rho$ 相关的 \(A^T\) 的特征向量 \(\phi\)，其分量严格为正。

### COROLLARY 1.6

设 \(A \in M_n(\mathbb{R})\) 为具有非负系数 \(a_{k,j}\) 的矩阵。其谱半径 \(\rho(A)\) 是一个特征值，并且存在该特征值的特征向量，其坐标非负。

定理 1.13 中的陈述（我们将在下文证明）不适用于 Leslie 矩阵 \(L\)，因为该矩阵的系数并非全为正。但是，我们将能够使用以下变体。

### COROLLARY 1.7

设 \(B \in M_n(\mathbb{R})\)。我们假设存在 \(q \in \mathbb{N}\)，使得 \(B^q\) 的系数严格为正\(^9\)。那么，Perron–Frobenius 定理的结论适用于矩阵 \(B\)。

此推论适用于 Leslie 矩阵，因为生育率 \(f_j\) 和过渡率 \(t_{j+1,j}\) 均严格为正。此假设特别排除了老年群体 \(j \in \{1, \dots, j_0\}\) 不育的情况，以及老年群体 \(j \in \{j_1, \dots, n\}\) 已绝育的情况。为了证明 Leslie 矩阵 \(L\) 满足推论 1.7 的假设，我们提供一个归纳论证。设 \(k \in \{1, \dots, n-1\}\)。我们假设 \(L^k\) 满足对于每个 \(m \in \{1, \dots, k\}\)、\(i \in \{1, \dots, n\}\) 都有 \((L^k)_{m,i} > 0\)，且 \((L^k)_{k+1,1} > 0\)、\((L^k)_{k+2,2} > 0 \dots (L^k)_{k+(n-k),n-k} > 0\)。该性质对 \(k=1\) 成立。我们使用关系

\((L^{k+1})_{i,j} = \sum_{\ell=1}^n (L^k)_{i,\ell} L_{\ell,j},\)

已知这些矩阵的系数为正或零。一方面，我们有

\((L^{k+1})_{m,j} \ge (L^k)_{m,1} f_j > 0\)

对所有 \(m \in \{1, \dots, k\}\) 和 \(j \in \{1, \dots, n\}\) 成立（严格正系数的行保持严格正）和

\((L^{k+1})_{k+1,j} \ge (L^k)_{k+1,1} f_j > 0\)

对每个 \( j \in \{1, ..., n\}\) 成立（第 \( k+1 \) 行由严格正系数组成）。另一方面，我们得到

\( (L^{k+1})_{k+1+j,j} \ge (L^k)_{k+(j+1),j} t_{j+1+j} > 0 \)

对每个 \( j \in \{1, ..., n - (k+1)\}\) 成立。归纳假设传递到秩 \( k+1 \)。由此可见，\( L^k \) 的系数严格为正，因此 \( L \) 是原始的。

与标量情况一样，我们总是可以写成

\( X^{(k)} = L X^{(k-1)} = L^k X^{(0)} \)。

我们令 \( \rho_L > 0 \) 表示 \( L \) 的谱半径，并使用 Jordan–Chevalley 分解，它允许我们写成

\( L = P^{-1}(D+N)P, \quad D = \left( \begin{array}{cccc} \rho_L & 0 & \cdots & 0 \\ 0 & \mu_1 & & \\ \vdots & & \ddots & \\ 0 & & & \mu_{n-1} \end{array} \right), \quad |\mu_j| < \rho_L, \quad N^{k_0} = 0 \text{ for a certain } k_0 \in \mathbb{N}, \quad DN = ND. \)

由此可见，对于 \( k \gg k_0 \)，

\( L^k = P^{-1}(D+N)^k P = P^{-1} \left( \sum_{\ell=0}^k C_k^\ell D^{k-\ell} N^\ell \right) P = P^{-1} \left( \sum_{\ell=0}^{k_0} C_k^\ell D^{k-\ell} N^\ell \right) P. \)

在该和中，我们有

- 一方面，

\( D^{k-\ell} = \rho_L^k \left( \begin{array}{cccc} \rho_L^{-\ell} & 0 & \cdots & 0 \\ 0 & \kappa_1^{k-\ell} \rho_L^{-\ell} & & \\ \vdots & & \ddots & \\ 0 & & & \kappa_{n-1}^{k-\ell} \rho_L^{-\ell} \end{array} \right) \)



其中 \(\kappa_j = \frac{\lambda_j}{\rho_L}\) 的模严格小于 1，因此

\(\lim_{k \to \infty} \kappa_j^{k-\ell} \rho_L^{-\ell} = 0,\)

\- 另一方面，我们可以从上方估计二项式系数

\(C_k^\ell = \frac{k!}{\ell!(k-\ell)!} \le \frac{k!}{1 \times (k-k_0)!} \le k(k-1)...(k-k_0+1) \le k^{k_0}.\)

因此我们可以重新组织求和以写成

\(X^{(k)} = \rho_L^k \left( Y^{(k)} + \sum_{j=1}^{n-1} \kappa_j^k Z^{(j,k)} \right)\)

其中 \(Y^{(k)}\) 和 \(Z^{(j,k)}\) 是关于 \(k\) 增长为多项式的向量，最多为 \(k^{k_0}\) 阶。此外，该系统具有守恒性质：根据 Perron-Frobenius 定理，我们可以找到两个向量 \(\phi\) 和 \(e\)，其坐标严格为正，使得

\(L e = \rho_L e, \quad L^T \phi = \rho_L \phi, \quad |e| = 1, \quad \phi \cdot e = 1,\)

因此我们得到

\(X^{(k)} \cdot \phi = L^k X^{(0)} \cdot \phi = X^{(0)} \cdot (L^T)^k \phi = \rho_L^k X^{(0)} \cdot \phi.\)

由此可得

\(\frac{X^{(k)}}{\rho_L^k} \cdot \phi = Y^{(k)} \cdot \phi + r^{(k)} = X^{(0)} \cdot \phi, \quad \text{with} \quad \lim_{k \to \infty} r^{(k)} = 0.\)

由于 \(\phi\) 的坐标严格为正，由此可知坐标 \(\left(\frac{X^{(k)}}{\rho_L^k}\right)_{k \in \mathbb{N}}\) 构成一个有界序列。鉴于 \(Y^{(k)}\) 和 \(Z^{(j,k)}\) 的估计，这意味着 \(Y^{(k)} = Y\) 是常数，且 \(Y \cdot \phi = X^{(0)} \cdot \phi\)。最后，我们得到

\(\lim_{k \to \infty} \frac{X^{(k+1)}}{\rho_L^k} = \rho_L \times \lim_{k \to \infty} Y^{(k+1)} = \rho_L \bar{Y} = \lim_{k \to \infty} \frac{L X^{(k)}}{\rho_L^k} = L \bar{Y}.\)

这意味着 \(\bar{Y}\) 是与特征值 \(\rho_L\) 相关联的 \(L\) 的特征向量，因此 \(\bar{Y} = \alpha e\) 对某些 \(\alpha \in \mathbb{C}\) 成立。我们可以用以下方式表示这个常数

\(\bar{Y} \cdot \phi = \alpha = X^{(0)} \cdot \phi.\)

因此我们得出结论

```
X^{(k)} \sim_{k \to \infty} \rho_L^k X^{(0)} \cdot \phi \cdot e.
```

因此，总人口

```
\sum_{j=1}^n X^{(k)} \left\{ \begin{array}{l} \text{tends to } X^{(0)} \cdot \phi \sum_{j=1}^n e_j > 0 \text{ if } \rho_L = 1, \\ \text{tends to } +\infty \text{ if } \rho_L > 1, \\ \text{tends to } 0 \text{ if } \rho_L < 1. \end{array} \right.
```

为了继续讨论，我们考虑以下陈述：

### 引理 1.6

设 A 为系数为正或零的矩阵，并假设其为原始矩阵。

- (i) 如果 \( z \neq 0 \) 具有正或零坐标并满足 \( Az \ge \rho(A)z \)，则 \( z \) 的坐标严格为正且 \( Az = \rho(A)z \)。
- (ii) 设 \( B \neq A \) 为系数满足 \( B_{ij} \ge A_{ij} \ge 0 \) 的矩阵。则 \( \rho(B) > \rho(A) \)。

### 证明

根据对 \( A^T \) 应用的 Perron–Frobenius 定理，我们可以找到一个坐标严格为正的向量 \(\phi\)，使得 \( A^T \phi = \rho(A)\phi \)。我们记 \( y = Az - \rho(A)z \)，其坐标非负。如果 \( y \neq 0 \)，则 \( y \cdot \phi > 0 \)，这与以下事实矛盾：

```
y \cdot \phi = (A - \rho(A)I)z \cdot \phi = z \cdot (A^T - \rho(A)I)\phi
```

为零，因为 \(\phi\) 是与 \(\rho(A)\) 相关联的 \( A^T \) 的特征向量。

因此我们有 \( Az = \rho(A)z \)。这意味着 \( A^k z = \rho(A)^k z \)，因为当 \( k \) 足够大时，由于 \( A \) 是原始矩阵，该向量具有严格为正的值。因此 i) 项已证实。接下来，不等式 \( B_{ij} \ge A_{ij} \ge 0 \) 蕴含 \( [B^k]_{ij} \ge [A^k]_{ij} \ge 0 \)。由于 \( A \) 是原始矩阵，\( B \) 也是原始矩阵。根据 Perron–Frobenius 定理，\(\rho(A)\) 是 \( A \) 的一个特征值，且 \( A \) 有一个具有严格为正值的特征向量 \( x \)。我们假设 \( |x| = 1 \)。对于每个坐标，可得

```
0 \le \rho(A)^k x_j \le (A^k x)_j \le (B^k x)_j
```

这意味着

```
\rho(A)^k \le |A^k x| \le |B^k x| \le \|B^k\|,
```

所以 \(\rho(A) \le \|B^k\|^{1/k}\) 并且，最终，根据引理 A1.2，
\(\rho(A) \le \lim_{k \to \infty} \|B^k\|^{1/k} = \rho(B)\)。

假设 \(\rho(A) = \rho(B)\)。在这种情况下，我们有
\(0 \le \rho(A)x_j = \rho(B)x_j \le (Ax)_j \le (Bx)_j\)

并且，由于 \(B\) 是原始矩阵，i) 项意味着 \(x\) 也是 \(B\) 的特征向量，对应特征值 \(\rho(B)\)，且其坐标严格为正。因此我们有 \((B - A)x = 0\) 且对所有 \(i, j \in \{1, ..., N\}\)。

\(\sum_{k=1}^N (B_{ik} - A_{ik})x_k \ge 0 \ge (B_{ij} - A_{ij})x_j\)

其中 \(B_{ij} \ge A_{ij} \ge 0\) 且 \(x_j > 0\)，这只有在 \(A_{ij} = B_{ij}\) 时才可能。（这一性质在原始矩阵的情况下加强了引理 A1.2。）

我们试图通过与标量情况的类比来解释渐近行为的分析，通过展示一个简单的准则来区分种群灭绝和爆炸的情况。为此，我们分解

\(L = F + T,\)

\(F = \left( \begin{matrix} f_1 & f_2 & \cdots & f_n \\ 0 & & & 0 \\ \vdots & & & \vdots \\ 0 & & & 0 \end{matrix} \right), T = \left( \begin{matrix} 0 & & & 0 \\ t_{2,1} & & & \\ 0 & t_{3,2} & & \\ \vdots & & \ddots & \\ 0 & & & t_{n,n-1} \end{matrix} \right)\)

并且我们暂时假设 \(R = \rho(F(\mathbb{I} - T)^{-1}) > 0\)。我们将在下文看到这个量很容易计算。请注意

\((\mathbb{I} - T)^{-1} = \sum_{k=0}^\infty T^k\)

具有非负系数，因为 \(T\) 的系数也是非负的。以这种方式表达是有效的，因为矩阵 \(T\) 的系数在 \([0, 1[\) 中，特别是 \(\|T\|_\infty < 1\)。同样，\(A = F(I - T)^{-1} \neq 0\) 具有非负系数，其谱半径 \(R\) 严格为正。因此，根据推论 1.6，\(A\) 具有一个非零特征向量 \(z\)，其坐标非负，并与其谱半径 \(R\) 相关联的特征值 \(R\) 相关联。因此，我们得到

```
\frac{F}{R}(I - T)^{-1}z = z = (I - T) \underbrace{(I - T)^{-1}z}_{=\phi} = \sum_{k=0}^\infty T^k z
```

其中 \(\phi \neq 0\) 的坐标非负。我们可以将此方程改写为

```
\left(T + \frac{F}{R}\right)\phi = \phi.
```

然而，正如 \(T + F\) 是原始矩阵一样，矩阵 \(T + F/R\) 也是原始矩阵，我们已经找到了该矩阵的一个具有非负坐标的特征向量 \(\phi\)，与特征值 1 相关联。根据 Perron-Frobenius 定理，\(\rho(T + F/R) = 1\)。同样，我们证明 \(\phi\) 是 \((RT + F)\) 的特征向量，对应特征值 \(R\)，因此 \(\rho(RT + F) = R\)。数字 \(R\) 使我们能够描述离散动态系统的渐近行为。我们区分三种情况：

- 如果 \(R = 1\)，则 \(\rho_L = 1 = R\)。在这种情况下，总人口收敛于一个正的有限值；
- 如果 \(R > 1\)，则 \(F_{ij}/R < F_{ij}\) 且 \(RT_{ij} > T_{ij}\)。由此可得 \(T_{ij} + F_{ij}/R \le T_{ij} + F_{ij} \le RT_{ij} + F_{ij}\)，且引理 1.6 确保 \(\rho(T + F/R) = 1 < \rho(T + F) = \rho_L < \rho(RT + F) = R\)。在这种情况下，总人口趋向于 \(+\infty\)；
- 如果 \(R < 1\)，我们也得到 \(\rho(T + F/R) = 1 > \rho(T + F) = \rho_L > \rho(RT + F) = R\)。在这种情况下，总人口趋于 0。

剩下的就是为 Leslie 矩阵找到数字 \(R\)。我们确定 \(\mathbb{I} - T\) 的逆：如果 \(y = (\mathbb{I} - T)x\)，则关系

```
x_1 = y_1,
x_2 - \tau_{21}x_1 = y_2,
...
x_m - \tau_{mm-1}x_{m-1} = y_m,
```

导致

```
x_1 = y_1,
x_2 = y_2 + \tau_{21}y_1,
...
x_m = y_m + \tau_{mm-1}(y_{m-1} + \tau_{m-1m-2}(y_{m-2}...(y_2 + \tau_{21}y_1)...)),
```

所以

![](img/37e215dcb7e89ca3a6f4fef860ad1174_72_0.png)

因此矩阵乘积采用更简单的形式

![](img/37e215dcb7e89ca3a6f4fef860ad1174_72_1.png)

从中我们可以推导出谱半径

R = f_1 + f_2 t_{21} + \dots + f_m t_{21} t_{32} \dots t_{mm-1}.

总人口的行为——灭绝或爆炸——由其数量唯一确定。

#### 1.2.5.2. 连续时间模型

我们现在从离散时间的描述转向以常微分方程表示的连续时间描述：\(X^{(k+1)} - X^{(k)} = (L - \mathbb{I})X^{(k)}\) 定义了单位时间 \(t^{k+1} - t^k\) 内人口的变化。假设该单位时间相对于观测尺度很小，我们被引导考虑 \(\frac{X^{(k+1)} - X^{(k)}}{\delta t} = (L - \mathbb{I})X^{(k)}\)，其中 \(0 < \delta t \ll 1\)，这可以解释为微分系统的离散近似（即欧拉格式）

```
\frac{d}{dt}X = (L - \mathbb{I})X, \quad X|_{t=0} = X_{\text{Init}}. \quad [1.17]
```





这是一个常系数齐次线性方程。皮卡–林德勒夫定理（线性版本）适用，该问题在 $\mathbb{R}$ 上具有唯一解。我们知道该解对所有 $t \in \mathbb{R}$ 都由以下关系定义

$X(t) = \exp(t(L - \mathbb{I}))X_{\text{init}}.$

由于它们的物理意义，分量 $x_j(t)$ 是非负数。微分系统必须保持这一性质。我们记 $Y(t) = e^t X(t)$，它满足 $\frac{\mathrm{d}}{\mathrm{d}t}Y = LY$ 且 $Y(t) = e^{tL}Y(0) = e^{tL}X_{\text{init}}$。然而，矩阵 $L$ 的系数非负，因此对于每个 $t \ge 0$，$e^{tL}$ 也具有非负系数。因此，如果 $X_{\text{init}}$ 的分量非负，则 $Y(t)$ 的分量也非负，$X(t)$ 的分量亦然。这一注释对于使模型自洽是必要的，对于分析问题将至关重要（有关更多细节和进一步发展，参见 [RAP 12]）。

请注意，微分系统矩阵 $\widetilde{L} = L - \mathbb{I}$ 的谱可以通过对 $L$ 的谱进行简单平移得到，且具有相同的特征向量

$\sigma(\widetilde{L}) = \{ \lambda - 1, \lambda \in \sigma(L) \}.$

设 $\rho_L$ 为 $L$ 的谱半径。那么，根据推论 1.7，$\rho = \rho_L - 1$ 是 $\widetilde{L}$ 的一个特征值，并具有分量严格为正的特征向量 $V$。此外，$\widetilde{L}^T$ 具有与 $\rho$ 相关联的特征向量 $\phi$，其分量严格为正。我们可以假设

$|V| = 1, \quad V \cdot \phi = 1.$

有趣的是，系统 [1.17] 保持量 $e^{-\rho t} X(t) \cdot \phi$ 不变。

### LEMMA 1.7.--对于所有 $t \ge 0$，我们有 $e^{-\rho t} X(t) \cdot \phi = X_{\text{init}} \cdot \phi$。

### PROOF.-- 我们只需计算

$\frac{\mathrm{d}}{\mathrm{d}t} [X(t) \cdot \phi] = \frac{\mathrm{d}}{\mathrm{d}t} X(t) \cdot \phi = \widetilde{L} X(t) \cdot \phi = X(t) \cdot \widetilde{L}^T \phi = \rho X(t) \cdot \phi.$

因为 $X(t) \cdot \phi|_{t=0} = X_{\text{init}} \cdot \phi$，所以对于所有 $t \in \mathbb{R}$，有 $X(t) \cdot \phi = e^{\rho t} X_{\text{init}} \cdot \phi$。

我们现在回到矩阵 $\widetilde{L}$ 的 Jordan–Chevalley 分解：存在 $D$ 和 $N$，使得 $\widetilde{L} = D + N$ 且

- $DN = ND,$

- 存在可逆矩阵 \( P \in \mathcal{M}(\mathbb{C}^n) \)，使得

\( PDP^{-1} = \begin{pmatrix} \rho & 0 & \cdots & 0 \\ 0 & \lambda_1 & & \\ \vdots & & \ddots & \\ 0 & & & \lambda_{n-1} \end{pmatrix} \)

其中 \( \lambda_j \) 是 \( \tilde{L} \) 的特征值，且与 \( \rho \) 不同。

- 存在 \( r \in \mathbb{N} \) 满足 \( N^r = 0 \)。

我们也可以使用矩阵 \( \tilde{L} \) 的 Jordan 标准形式，其形式为

\(\begin{pmatrix} \rho & 0 & \cdots & 0 \\ 0 & \mathcal{J}_1 & & \\ \vdots & & \ddots & \\ 0 & & & \mathcal{J}_\ell \end{pmatrix}\)

其中左上角块的大小为 \( 1 \times 1 \)，块 \( \mathcal{J}_k \) 的形式为

\(\mathcal{J}_k = \begin{pmatrix} \lambda & 1 & 0 & \cdots & 0 \\ 0 & \lambda & 1 & & \\ \vdots & & \ddots & \ddots & \\ 0 & & & \lambda & 1 \\ 0 & \cdots & 0 & 0 & \lambda \end{pmatrix}\)

其中 \( \lambda \) 是 \( \tilde{L} \) 的一个特征值。

我们因此得到

\(X(t) = e^{\tilde{L}t} X_{\text{init}} = P^{-1} \begin{pmatrix} e^{\rho t} & 0 & \cdots & 0 \\ 0 & e^{\lambda_1 t} & & \\ \vdots & & \ddots & \\ 0 & 0 & \cdots & e^{\lambda_{n-1} t} \end{pmatrix} P \sum_{k=0}^{r-1} \frac{t^k \tilde{N}^k}{k!} X_{\text{init}}.\)

因此，对于向量 \(X(t)\) 的每个元素，我们都有如下形式的表达式

\(x_j(t) = P_{\rho,j}(t)e^{\rho t} + \sum_{k=1}^{n-1} P_{\lambda_k,j}(t)e^{\lambda_k t}\)

其中函数 \(t \mapsto P_{\lambda_k,j}(t)\) 是多项式。由此可得

\(e^{-\rho t} x_j(t) = P_{\rho,j}(t) + \sum_{k=1}^{n-1} P_{\lambda_k,j}(t)e^{(\lambda_k - \rho)t}.\)

然而，\(\tilde{L}$ 的每个特征值 \(\lambda_k \neq \rho\) 都可以写成 \(\lambda_k = \mu_k - 1\)，其中 \(\mu_k\) 是 \(L$ 的一个特征值，满足 \(\text{Re}(\mu_k) \le |\text{Re}(\mu_k)| \le |\mu_k| < \rho_L\)。由此可得 \(\text{Re}(\lambda_k - \rho) = \text{Re}(\mu_k - \rho_L) < 0$，因此

\(\lim_{t \to \infty} \left( \sum_{k=1}^{n-1} P_{\lambda_k,j}(t)e^{(\lambda_k - \rho)t} \right) = 0.\)

此外，\(\sum_{j=1}^n e^{\rho t} x_j(t) \phi_j = X_{\text{init}} \cdot \phi\) 是严格正项之和，因此对于每个 \(j \in \{1, \dots, n\}\)，函数 \(t \mapsto e^{\rho t} x_j(t)\) 是有界的。我们推断多项式函数 \(t \mapsto P_{\rho,j}(t)\) 是有界的。因此它们是常数函数，记为 \(p_j \in \mathbb{C}$，且有

\(\lim_{t \to \infty} e^{-\rho t} x_j(t) = p_j.\)

然而，请注意

$\frac{d}{dt} \left( e^{-\rho t} x_j(t) \right) = -\rho e^{-\rho t} x_j(t) + \left[ \tilde{L} e^{-\rho t} x(t) \right]_j \xrightarrow[t \to \infty]{} -\rho p_j + [\tilde{L} p]_j = [(\tilde{L} - \rho I)p]_j,$

通过将坐标向量 $p_1, \dots, p_n$ 记为 $p$。该量也可以用以下形式计算：

$\frac{d}{dt} \left( e^{-\rho t} x_j(t) \right) = \frac{d}{dt} \left( p_j + \sum_{k=1}^{n-1} P_{k,j}(t) e^{(\lambda_k - \rho)t} \right) = \sum_{k=1}^{n-1} e^{(\lambda_k - \rho)t} \left( (\lambda_k - \rho) P_{k,j}(t) + P'_{k,j}(t) \right) \xrightarrow[t \to \infty]{} 0$

再次利用 \(\text{Re}(\lambda_k) < \rho$ 这一事实。因此向量 \(p = (p_1, \dots, p_n)$ 满足 \((\tilde{L} - \rho \mathbb{I})p = 0$，这意味着对于某些 \(\alpha \in \mathbb{C}$，有 \(p = \alpha V \in \text{Ker}(\tilde{L} - \rho \mathbb{I})\)。最后，我们通过使用守恒律来确定常数 \(\alpha\)

\(e^{\rho t} X(t) \cdot \phi = X_{\text{init}} \cdot \phi \xrightarrow[t \to \infty]{} p \cdot \phi = \alpha V \cdot \phi = \alpha = X_{\text{init}} \cdot \phi$

（这是一个严格为正的实数）。总之，我们已经证明了以下关系：

### PROPOSITION 1.4.-- 设 \(t \mapsto X(t)$ 为 [1.17] 的解。那么，当 \(t \to \infty$ 时，\(X(t)$ 的行为类似于 \(X_{\text{init}} \cdot \phi e^{\rho t}V$。

从种群角度来看，这意味着当 \(\rho < 0$ 时，即 \(\rho_L < 1$ 时，会发生灭绝；当 \(\rho > 0$ 时，即 \(\rho_L > 1$ 时，会发生指数增长。这种行为最著名地由马尔萨斯 [MAL 98] 研究，因此为转移矩阵确定主导特征值在多种生物学应用中起着非常重要的作用。这种方法的另一个例示，具有重要的实际应用，涉及中子输运中临界性的分析 [DAU 84, Chapter 1, Section 5, Paragraph 3] 及其在核安全问题中的应用。

### NOTE.-- 详细描述一种略有不同的微分方程组方法是有用的

\(\frac{d}{dt}y = Ay\)

其中 \(A$ 是一个所有系数都严格为正的矩阵（因此定理 1.13 直接适用）。在这种情况下，我们可以为微分系统提供耗散性质，以描述向渐近状态的收敛。佩龙–弗罗本尼乌斯定理使我们能够有效地找到 \(V = (v_1, \dots, v_n)$ 和 \(\phi = (\phi_1, \dots, \phi_n)$，分别是 \(A$ 和 \(A^T$ 的正坐标特征向量，

它们与谱半径相关联，并由 $|V| = 1, V \cdot \phi = 1$ 归一化。我们计算

$\frac{1}{2} \frac{d}{dt} \sum_{j=1}^n \left( e^{-\rho t} \frac{y_j(t)}{v_j} \right)^2 v_j \phi_j$
$= \sum_{j=1}^n e^{-2\rho t} \frac{y_j(t)}{v_j} \left( \frac{-\rho y_j(t)}{v_j} + \frac{(Ay(t))_j}{v_j} \right) v_j \phi_j$
$= \sum_{j=1}^n e^{-2\rho t} \left( -\rho v_j \phi_j \left( \frac{y_j(t)}{v_j} \right)^2 + \sum_{k=1}^n a_{j,k} y_k(t) \left( \frac{y_j(t)}{v_j} \phi_j \right) \right)$

然而，我们有

$\rho v_j \phi_j = \frac{1}{2} \sum_{k=2}^n a_{j,k} v_k \phi_j + \frac{1}{2} \sum_{k=1}^n a_{k,j} \phi_k v_j$

这使我们能够写成

$\frac{1}{2} \frac{d}{dt} \sum_{j=1}^n \left( e^{-\rho t} \frac{y_j(t)}{v_j} \right)^2 v_j \phi_j$
$= -\frac{1}{2} \sum_{j=1}^n \sum_{k=1}^n e^{-2\rho t} a_{j,k} \left( v_k \phi_k \left( \frac{y_j(t)}{v_j} \right)^2 + v_k \phi_j \left( \frac{y_k(t)}{v_k} \right)^2 - 2 v_k \phi_k \frac{y_j(t)}{v_j} \frac{y_k(t)}{v_k} \right)$
$= -\frac{1}{2} \sum_{j=1}^n \sum_{k=1}^n a_{j,k} v_k \phi_j \left( e^{-\rho t} \frac{y_k(t)}{v_k} - e^{-\rho t} \frac{y_j(t)}{v_j} \right)^2.$

我们将右侧项记为 $-D(t)$。这个计算表明，正值函数 \(H : t \mapsto \sum_{j=1}^n \left( e^{-\rho t} \frac{y_j(t)}{v_j} \right)^2 v_j \phi_j$ 在 \(\mathbb{R}^+$ 上是递减的，因此当 \(t \to \infty$ 时具有极限 \(H_\infty \ge 0$，并且 \(t \mapsto D(t) \in L^2(\mathbb{R}^+)$。设 \((t^{(\nu)})_{\nu \in \mathbb{N}}$ 为趋向于 \(+\infty$ 的递增序列。我们可以将阿泽拉–阿斯科利定理应用于函数序列 \(z^{(\nu)}(t) = e^{-\rho (t+t^{(\nu)})} y_j(t+t^{(\nu)})$，因为这些函数一致有界。即使需要提取一个记为 \((t^{(\nu_m)})_{m \in \mathbb{N}^*}$ 的子序列，我们也可以假设 \(z_j^{(\nu_m)}$ 在 \([0, T], 0 < T < \infty$ 上一致收敛于一个极限 \(\ell_T^{(\nu)}(t)$。然而，我们有

\(H(t + t^{(\nu_m)}) + \int_{t^{(\nu_m)}}^{t+t^{(\nu_m)}} D(s) \, \mathrm{d}s = H(t + t^{(\nu_m)}) + \int_0^t D(s + t^{(\nu_m)}) \, \mathrm{d}s = H(t^{(\nu_m)}).\)





因此，通过令 \( m \to \infty \)，我们得到

\(\lim_{m \to \infty} \int_0^t D(s + t^{\ell^{(v_m)}}) \, ds = 0.\)

由于 \( D(t) \ge 0 \)，根据法图引理，可得

\(D(s + t^{\ell^{(v_m)}}) \xrightarrow[m \to \infty]{} 0 = \sum_{k,j=1}^n a_{j,k} v_k \phi_j \left| \ell_j^\infty(s) - \ell_k^\infty(s) \right|^2.\)

我们假设系数 \(a_{j,k}\) 严格为正，且 Perron–Frobenius 定理保证坐标 \(v_k\) 和 \(\phi_j\) 也严格为正。由此可得 \(\ell_j^\infty(t) = \ell^\infty(t)\) 不依赖于 \(j\)。守恒关系使我们能够识别函数 \(\ell^\infty\)：

\(\sum_{j=1}^n e^{-\rho(t + t^{\ell^{(v_m)}})} y_j(t + t^{\ell^{(v_m)}}) \phi_j = \sum_{j=1}^n e^{-\rho(t + t^{\ell^{(v_m)}})} \frac{y_j(t + t^{\ell^{(v_m)}})}{v_j} v_j \phi_j = y_{\text{init}} \cdot \phi \xrightarrow[m \to \infty]{} \ell^\infty(t) v \cdot \phi\)

得到

\(\ell^\infty(t) = \frac{y_{\text{init}} \cdot \phi}{v \cdot \phi} = y_{\text{init}} \cdot \phi,\)

它不依赖于 \(j\) 或 \(t\)。由于极限被唯一确定，我们已识别出系统在 \(t \to \infty\) 时的渐近行为：当 \(t \to \infty\) 时，\(y(t)\) 的行为类似于 \(e^{\rho t} \ell^\infty v\)。

这种方法可与多种不同的背景相关联：动态系统的 Lyapunov 泛函或偏微分方程系统的“熵泛函”。关于受生物学和种群动力学启发的扩展和应用，读者可参阅 P. Michel 的博士论文 [MIC 05]。

#### 1.2.5.3. Perron–Frobenius 定理的证明

在进入以下 Perron–Frobenius 定理的证明之前，我们指出，推论 1.7 可从以下一般结果推导出来。

### 引理 1.8.

设 \(A \in \mathcal{M}_n(\mathbb{C})\)。对于每个多项式 \(P\)，我们有

\(\sigma(P(A)) = \{P(\lambda), \lambda \in \sigma(A)\}.\)

证明。

对于每个 \(\lambda \in \mathbb{C}\)，映射 \(z \in \mathbb{C} \mapsto \lambda - P(z)\) 是一个多项式，可写为

\(\lambda - P(z) = a \prod_{j=1}^m (z - z_j)\)

其中 \(m\) 是多项式的次数，根 \(z_j\) 依赖于 \(\lambda\)。

假设对于每个 \(\mu \in \sigma(A)\)，都有 \(\lambda \neq P(\mu)\)。那么，对于每个 \(j \in \{1, ..., m\}\)，矩阵 \(A - z_j \mathbb{I}\) 可逆（否则，将存在一个 \(j_0\)，使得 \(z_{j_0} \in \sigma(A)\) 且 \(\lambda - P(z_{j_0}) = 0$，这与假设矛盾），并且 \(\lambda \mathbb{I} - P(A)\) 表示为可逆算子的乘积，因此它是可逆的。换句话说，我们有 \(\lambda \notin \sigma(P(A))\)。

对于逆结果，我们提供一个处理无穷维算子情况的一般分析，因为矩阵解情况提供了更快的论证。设 \(\lambda \notin \sigma(P(A))\)：\(\lambda \mathbb{I} - P(A)\) 是可逆的。

- 设 \(x \in \text{Ker}(A - z_j \mathbb{I})\):

\((\lambda \mathbb{I} - P(A))x = a \prod_{k \neq j} (A - z_k \mathbb{I})(A - z_j \mathbb{I})x = a \prod_{k \neq j} (A - z_k \mathbb{I})0 = 0.\)

由于 \(\lambda \mathbb{I} - P(A)\) 是可逆的，可得 \(x = 0$，因此对于每个 \(j\)，算子 \(A - z_j \mathbb{I}\) 是单射的。

- 设 \(y\) 为给定向量。存在一个 \(x\)，使得 \((\lambda \mathbb{I} - P(A))x = y = (A - z_j \mathbb{I})\bar{x}\)，其中 \(\bar{x} = a \prod_{k \neq j} (A - z_k \mathbb{I})x$，这证明了 \((A - z_j \mathbb{I})\) 是满射的。

- 最后，我们可以写成

\(\mathbb{I} = (\lambda \mathbb{I} - P(A))^{-1}(\lambda \mathbb{I} - P(A)) = (\lambda \mathbb{I} - P(A))^{-1} a \prod_{k \neq j} (A - z_k \mathbb{I})(A - z_j \mathbb{I})\)

使得 \((A - z_j \mathbb{I})^{-1} = (\lambda \mathbb{I} - P(A))^{-1} a \prod_{k \neq j} (A - z_k \mathbb{I})\) 作为有界算子的乘积是有界的。

这三点表明，如果 \(\lambda \notin \sigma(P(A))\)，那么对于所有 \(j \in \{1, ..., m\}\)，都有 \(z_j \notin \sigma(A)\)。假设 \(\lambda = P(\mu)\)，其中 \(\mu \in \sigma(A)\)。我们得到 \(\lambda - P(\mu) = 0 = a \prod_{j=1}^m (\mu - z_j)$，因此存在一个索引 \(k\)，使得 \(\mu = z_k$，这将与 \(z_j\) 不在 \(A\) 的谱中的事实相矛盾。我们得出结论，对于所有 \(\mu \in \sigma(A)\)，都有 \(\lambda \neq P(\mu)\)。

然而，我们将始终注意，一般来说我们无法识别特征向量，因为可能存在 \(A\) 的特征值 \(\lambda_1 \neq \lambda_2$，满足 \(\lambda_1^p = \lambda_2^p \in \sigma(A^p)$。尽管如此，如果 Perron–Frobenius 定理适用于 \(A^p$，使得 \(A^p\) 的主特征值 \(\rho\) 是单重的，那么就存在 \(A\) 的一个特征值 \(\lambda\)，使得 \(\lambda^p = \rho\) 且相关特征空间的维数为 1。

### 定理 1.13 的证明。

我们首先注意到，如果矩阵 \(A\) 的所有系数都严格为正，那么对于每个分量非负的 \(x \neq 0\)，\(Ax\) 的分量都严格为正。（逆命题也成立：如果 \(A\) 具有此性质，那么通过将 \(A\) 应用于标准基向量，我们可以证明 \(A\) 的系数 \(A_{k,j}\) 都严格为正）。我们引入集合

\(\mathcal{C} = \{x = (x_j)_{1 \le j \le n} \in \mathbb{R}^n, \text{ such that } x_j \ge 0 \text{ for all } j \in \{1, ..., n\}\},\)

\(\mathcal{E} = \{t \ge 0, \text{ such that there exists } x \in \mathcal{C} \setminus \{0\} \text{ satisfying } Ax - tx \in \mathcal{C}\}.\)

我们将使用以下观察：

- 集合 \(\mathcal{E}\) 根据对 \(A\) 的假设至少包含 0。然后，记 \(e\) 为所有分量均等于 1 的向量，\(Ae\) 具有严格为正的坐标，对于足够小的 \(\varepsilon > 0$，我们有 \(Ae - \varepsilon e \in \mathcal{C}$，因此 \(\varepsilon \in \mathcal{E}$。例如，

\(\varepsilon = \frac{1}{2} \min_{k \in \{1, ..., n\}} \sum_{j=1}^n a_{k,j} > 0\)

成立。因此，\(\mathcal{E}\) 不仅仅是 \(\{0\}\)。

- 设 \(t \in \mathcal{E}, x \in \mathcal{C} \setminus \{0\}\)，使得 \(Ax - tx \in \mathcal{C}$，并设 \(t' \in [0, t]$。因此，\(Ax - t'x = Ax - tx + (t - t')x \in \mathcal{C}$，因为 \(t - t' \ge 0$，且 \(x\) 的坐标非负。这保证了 \(t' \in \mathcal{E}$，因此 \(\mathcal{E}\) 是一个区间。

- 设 \(x \in \mathcal{C} \setminus \{0\}\)。由于 \(a_{k,j}\) 和 \(x_j\) 都是非负的，我们得到

\(0 \le Ax \cdot e = \sum_{k=1}^n \sum_{j=1}^n a_{k,j} x_j = \sum_{j=1}^n \left( \sum_{k=1}^n a_{k,j} \right) x_j\)

\(\le \left( \max_{m \in \{1, ..., n\}} \sum_{k=1}^n a_{k,m} \right) \sum_{j=1}^n x_j = \left( \max_{m \in \{1, ..., n\}} \sum_{k=1}^n a_{k,m} \right) x \cdot e,\)

其中 \(x \cdot e > 0$。设 \(t \in \mathcal{E}$ 和 \(x \in \mathcal{C} \setminus \{0\}$，使得 \(Ax - tx \in \mathcal{C} \setminus \{0\}$。因此，\((Ax - tx) \cdot e \ge 0$，也就是说，\(tx \cdot e \le Ax \cdot e$。由此可得

\(0 \le t \le \max_{j \in \{1, ..., n\}} \sum_{k=1}^n a_{k,j}\)

因此 \(\mathcal{E}\) 是有界的。

最后，设 \((t_p)_{p \in \mathbb{N}}\) 为 \(\mathcal{E}\) 的一个收敛于 \(t \in \mathbb{R}$ 的元素序列。对于每个 \(p \in \mathbb{N}$，存在 \(x_p \in \mathcal{C} \setminus \{0\}$，使得 \(Ax_p - t_p x_p \in \mathcal{C}$。由于 \(x_p\) 非零，我们可以考虑序列 \((y_p)_{p \in \mathbb{N}} = \left(\frac{x_p}{\|x_p\|}\right)_{p \in \mathbb{N}}$，它在有限维空间中有界：根据 Bolzano–Weierstrass 定理，我们可以提取一个收敛于 \(y$ 的子序列 \((y_{p_k})_{k \in \mathbb{N}}$，其中 \(\|y\| = 1$。由于 \(y_p\) 的坐标非负，\(y\) 的坐标也非负，且 \(y \in \mathcal{C} \setminus \{0\}$。因为对于每个 \(k \in \mathbb{N}$，我们有 \(Ay_{p_k} - t_{p_k} y_{p_k} \in \mathcal{C}$，通过取极限，我们推断出 \(Ay - ty \in \mathcal{C}$。因此，\(t \in \mathcal{E}$，且 \(\mathcal{E}\) 是闭集。

由于集合 \(\mathcal{E}\) 是一个闭且有界的区间，且不仅仅是 \(\{0\}$，

\(0 < \rho = \max \mathcal{E} < \infty\)

定义良好且属于 \(\mathcal{E}$。特别是，存在一个分量非负的 \(x \neq 0$，使得 \(Ax \geq \rho x$。如果 \(y = Ax - \rho x \neq 0$，那么 \(y \in \mathcal{C} \setminus \{0\}$，因此 \(Ay$ 具有严格为正的坐标。对于足够小的 \(\epsilon > 0$，我们有 \(Ay - \epsilon Ax = A(Ax) - (\rho + \epsilon)Ax \in \mathcal{C}$。例如，

\(\epsilon = \frac{1}{2} \frac{\min_{j \in \{1, \dots, n\}} (Ay)_j}{\max_{j \in \{1, \dots, n\}} (Ax)_j}\)

成立。因为 \(Ax \in \mathcal{C} \setminus \{0\}$，这与 \(\rho$ 的定义矛盾，我们得出结论，必然有 \(Ax = \rho x$。然而，\(x \neq 0$ 具有非负坐标，因此 \(Ax$ 具有严格为正的坐标。此外，由于 \(\rho > 0$，对于每个 \(j \in \{1, \dots, n\}$，都有 \(x_j > 0$。得到的向量 \(x$ 确实是与特征值 \(\rho$ 相关的 \(A$ 的特征向量，且其所有分量都严格为正。

为了证明 \(\text{Ker}(A - \rho \text{I})\) 的维数为 1，我们将使用以下结果。

### 引理 1.9.

设 \((w_1, \dots, w_n) \in \mathbb{C}^n$，满足 \(|w_1 + \dots + w_n| = |w_1| + \dots + |w_n|$。因此，存在 \(\theta \in [0, 2\pi[$，使得对于每个 \(j \in \{1, \dots, n\}$，都有 \(w_j = e^{i\theta} |w_j|$。

证明。

我们首先注意到，向量 \(w$ 上的假设意味着

\(|w_1 + \dots + w_n|^2 = (w_1 + \dots + w_n)(\overline{w_1 + \dots + w_n})\)
\(= \sum_{k=1}^n |w_k|^2 + 2 \sum_{1 \leq j < \ell \leq n} \text{Re}(\overline{w_j} w_\ell)\)
\(= (|w_1| + \dots + |w_n|)^2 = \sum_{k=1}^n |w_k|^2 + 2 \sum_{1 \leq j < \ell \leq n} |w_j| |w_\ell|.\)





然而，对于每个 $z \in \mathbb{C}$，我们有 $\text{Re}(z) \le |z|$，当且仅当 $z \in \mathbb{R}^+$ 时取等号。由此可知，对于 $j \ne \ell \in \{1, \dots, n\}^2$，我们有 $\text{Re}(\overline{w_j}w_k) = |w_j||w_k|$ 且 $\overline{w_j}w_j \in \mathbb{R}^+$。我们区分以下两种情况：

- 如果 $w_1 = \dots = w_n = 0$，则 $\theta = 0$ 成立；
- 否则，令 $\ell \in \{1, \dots, n\}$，使得 $w_\ell \ne 0$，且 $\theta \in [0, 2\pi[$，使得 $w_\ell = e^{i\theta}|w_\ell|$。令 $j \ne \ell$。如果 $w_j = 0$，我们总可以写成 $w_j = e^{i\theta}|w_j|$。否则，我们可以写成 $w_j = e^{i\theta_j}|w_j|$，其中 $0 \le \theta_j < 2\pi$，这样，根据上述讨论，我们有

$\text{Re}(\overline{w_j}w_k) = |w_j||w_k| \cos(\theta - \theta_j) = |w_j||w_k|$

这意味着 $\theta - \theta_j$ 的形式为 $2m\pi$，其中 $m \in \mathbb{Z}$。事实上，由此可得 $\theta_j = \theta$。

在两种情况下，我们都找到了一个实数 $\theta \in [0, 2\pi[$，使得对所有 $j \in \{1, \dots, n\}$，都有 $w_j = e^{i\theta}|w_j|$。

对于 $z = (z_1, \dots, z_n) \in \mathbb{C}^n$，我们令 $|z|$ 表示坐标向量 $|z_1|, \dots, |z_n|$。$A|z|$ 的坐标为 $(\sum_{j=1}^n a_{k,j}|z_j|)_{k \in \{1, \dots, n\}}$，而 $|Az|$ 的坐标为 $((\sum_{j=1}^n a_{k,j}z_j)_k)_{k \in \{1, \dots, n\}}$。如果 $Az = A|z|$，则有 $|\sum_{j=1}^n a_{1,j}z_j| = \sum_{j=1}^n a_{1,j}|z_j|$。因此，我们可以将引理 1.9 应用于坐标向量 $w_j = a_{1,j}z_j$，从而存在 $\theta \in [0, 2\pi[$，使得对所有 $j \in \{1, \dots, n\}$，都有 $a_{1,j}z_j = e^{i\theta}|a_{1,j}z_j|$。然而，对于所有 $j \in \{1, \dots, n\}$，$a_{1,j} > 0$，所以 $z_j = e^{i\theta}|z_j|$。反之，如果存在 $\theta \in [0, 2\pi[$，使得对所有 $j \in \{1, \dots, n\}$，都有 $z_j = e^{i\theta}|z_j|$，那么

$\forall k \in \{1, \dots, n\}, \quad \left| \sum_{j=1}^n a_{k,j}z_j \right| = \sum_{j=1}^n a_{k,j}|z_j|$

这证明了 $A|z| = |Az|$ 当且仅当存在 $\theta \in [0, 2\pi[$，使得对每个 $j \in \{1, \dots, n\}$，都有 $z_j = e^{i\theta}|z_j|$。

我们将使用这样一个事实：对于每个向量 $z \in \mathbb{C}^n$，都有

$\left| \sum_{j=1}^n a_{k,j}z_j \right| \le \sum_{j=1}^n a_{k,j}|z_j| \quad \text{对所有 } k \in \{1, \dots, n\} \quad [1.18]$

换言之，$A|z| - |Az| \in \mathbb{C}$。我们知道 $\text{Ker}(A - \rho\mathbb{I})$ 包含一个坐标严格为正的向量 $x$，我们已经假设其归一化使得 $|x| = 1$。我们将论证分解如下：

- 令 $z$ 成为 $A$ 对应于特征值 $\lambda \in \mathbb{C}$ 的特征向量。根据方程 [1.18]，我们有 $|Az| = |\lambda||z| \le A|z|$，这证明了 $|\lambda| \le \rho$。$A$ 的谱包含在半径为 $\rho$ 的圆盘中，因此 $\rho$ 即为谱半径。

- 我们首先假设 $\lambda = \rho$ 且 $z \neq 0$ 满足 $(x|z) = 0$。那么，$|z| \in \mathcal{C} \setminus \{0\}$ 且 $|Az| = \rho|z|$。根据方程 [1.18]，我们有 $A|z| = |Az| = A|z| - \rho|z| \in \mathcal{C}$。然而，我们看到这实际上意味着 $A|z| = \rho|z| = |Az|$。因此我们可以推断存在 $\theta \in [0, 2\pi[$，使得 $z = e^{i\theta}|z|$。回到正交条件，可得 $(x|z) = e^{-i\theta} \sum_{k=1}^n |x_k| = 0$，由于 $x_k$ 严格为正，这是不可能的。因此，我们必然有 $z = 0$。

- 对于每个 $z \in \text{Ker}(A - \rho\mathbb{I})$，我们可以将其分解为 $z = \alpha x + w$，其中 $\alpha \in \mathbb{C}$ 且 $(w|x) = 0$。因此，$w = z - \alpha x \in \text{Ker}(A - \rho\mathbb{I})$，且上述讨论表明 $w = 0$。这样一来，我们推断出

\[
\text{Ker}(A - \rho\mathbb{I}) = \text{Span}\{x\}.
\]

- 最后，令 $\lambda \neq \rho$ 成为一个特征值，使得 $|\lambda| = \rho$，并令 $z$ 成为相关的特征向量。因此，根据方程 [1.18]，$A|z| - |Az| = A|z| - \rho|z| \in \mathcal{C}$。这意味着 $|z| \in \text{Ker}(A - \rho\mathbb{I}) = \text{Span}\{x\}$；此外，存在 $\theta \in [0, 2\pi[$，使得 $z = e^{i\theta}|z|$。由此可得 $z \in \text{Span}\{x\}$，这与 $\lambda \neq \rho$ 矛盾。最后，对于 $A$ 的每个特征值，我们有

\[
|\lambda| < \rho.
\]

令 $v$ 成为属于 $\mathcal{C}$ 且与 $A$ 的特征值 $\lambda$ 相关联的 $A$ 的特征向量，并令 $\phi$ 成为与特征值 $\rho$ 相关联的 $A^T$ 且坐标严格为正的特征向量。$\phi$ 存在是因为 $A$ 和 $A^T$ 有相同的特征值，且 $A^T$ 的系数严格为正：因此对 $A$ 得到的结果也适用于 $A^T$。于是，$\phi^T Av = \lambda \phi^T v = \lambda \phi \cdot v = (A^T \phi)^T v = \rho \phi \cdot v$。然而，由于 $v$ 和 $\phi$ 属于 $\mathcal{C}$ 且 $v \neq 0$，$\phi$ 有严格为正的坐标，且我们有 $\phi \cdot v > 0$。由此可得 $\lambda = \rho$，且

\[
v \in \text{Ker}(A - \rho\mathbb{I}) = \text{Span}\{x\},
\]

这完成了定理 1.113 的证明。

## 推论 1.6 的证明

对于 $n \in \mathbb{N} \setminus \{0\}$，我们令

\[
A^{(n)} = A + \frac{1}{n} E,
\]

其中 $E$ 是所有系数均等于 1 的矩阵。定理 1.13 适用于 $A_n$，因为其系数严格为正。因此，存在 $\rho^{(n)} = \rho(A^{(n)}) > 0$ 和一个坐标严格为正的特征向量 $x^{(n)}$，使得

\[
A^{(n)}(x^{(n)}) = \rho^{(n)}(x^{(n)}), \quad |x^{(n)}| = 1. \quad [1.19]
\]

利用引理 A1.2 中陈述的谱半径单调性性质，我们有

\(\rho(A) \le \rho(A^{(m)}) = \rho^{(m)} \le \rho(A^{(n)}) = \rho^{(n)} \quad \text{对所有 } m \ge n.\)

序列 $(\rho^{(n)})_{n \in \mathbb{N} \setminus \{0\}}$ 是非递增的，并且在 $n \to \infty$ 时有一个极限，记为 $\bar{\rho}$。我们注意到 $\bar{\rho} \ge \rho(A)$。此外，由于序列 $(x^{(n)})_{n \in \mathbb{N} \setminus \{0\}}$ 是有界的，Bolzano-Weierstrass 定理允许我们提取一个收敛子序列：我们记其极限为 $\lim_{\ell \to \infty} x^{(n_\ell)} = \bar{x}$。$\bar{x}$ 的坐标是非负的。最后，通过在方程 [1.19] 中取极限 $\ell \to \infty$，我们得到

\(A\bar{x} = \bar{\rho}\bar{x}, \quad |\bar{x}| = 1.\)

因此，$\bar{x} \neq 0$ 是 $A$ 的一个特征向量，与特征值 $\bar{\rho} \ge \rho(A)$ 相关联，这意味着 $\bar{\rho} = \rho(A)$。

事实上，在这些陈述中，关键概念是 *不可减性*，它与矩阵 $A$ 的图的连通性有关：矩阵 $A \in \mathcal{M}_n$ 与一个由 $n$ 个顶点组成的图相关联，当 $A_{i,j} \neq 0$ 时，一条边连接顶点 $i$ 和 $j$。此外，我们说 $A$ 是不可减的，如果对于每个有序对 $(i,j)$，都存在一条路径（即一系列这样的边）连接 $i$ 到 $j$。表述这一性质的另一种方式是说，对于每个 $i,j$，都存在一个整数 $k(i,j)$，使得 $[A^{k(i,j)}]_{i,j} > 0$。满足该准则的最小整数 $k(i,j)$ 被称为连接 $i$ 到 $j$ 的路径的 *路径长度*。对于具有非负系数的不可减矩阵 $A$，通过展开

\((\mathbb{I} + A)^k = \sum_{m=0}^k C_k^m A^m, \quad C_k^m = \frac{k!}{m!(k-m)!}\)

我们意识到，对于足够大的 $k$，$(\mathbb{I} + A)^k$ 的所有系数都是严格为正：$\mathbb{I} + A$ 是原始的（并且，显然，逆命题也成立）。因此，推论 1.7 适用于 $\mathbb{I} + A$，其谱半径记为 $\rho$。特别是，$\rho - 1$ 是 $A$ 的特征值，相关的特征子空间由一个坐标严格为正的特征向量 $x$ 张成。我们回顾 Perron-Frobenius 定理的证明，$\rho$ 可以由以下方式表征：

\(\rho^k = \max \{ t \ge 0, \text{ 使得存在 } x \in \mathcal{C} \setminus \{0\} \text{ 满足 } (\mathbb{I} + A)^k x - tx \in \mathcal{C} \}.\) [1.20]

我们还注意到 $\rho > 1$。确实，如果 $x$ 指定 $(\mathbb{I} + A)$ 的具有严格为正坐标且由 $\|x\|_\infty = 1$ 归一化的特征向量，并假设 $x_{i_0} = 1$，我们得到，对于足够大的 $k$，

\(\rho^k x_{i_0} = \rho^k \left[ (\mathbb{I} + A)^k x \right]_{i_0} = x_{i_0} + \sum_{m=1}^k \sum_{\ell=1}^n C_k^m [A^m]_{i_0, \ell} x_\ell > x_{i_0} = 1.\)





由此可见，$A$ 的谱半径严格为正。设 $\lambda \in \mathbb{C}$ 为 $A$ 的一个特征值，$z$ 为相关特征向量。由于 $A$ 的系数为正或等于零，我们可以写出

$$|\lambda z_j| = |\lambda| |z_j| = \left| \sum_{l=1}^n A_{j,l} z_l \right| \le \sum_{l=1}^n A_{j,l} |z_l|,$$

这意味着

$$(1 + |\lambda|) |z_j| \le \sum_{l=1}^n (\delta_{j,l} + A_{j,l}) |z_l|.$$

因此，具有（非负）坐标 $|z_1|, \dots, |z_n|$ 的向量 $y$ 满足 $(1 + |\lambda|)y \le (I + A)y$ 以及 $(1 + |\lambda|)^k y \le (I + A)^k y$。根据方程 (1.20) 中 $\rho$ 的定义，$\rho - 1 > 0$ 是 $A$ 的谱半径。我们因此证明了定理 1.13 针对非负系数不可约矩阵的一个版本。

**推论 1.8.** 设 $A \in M_d(\mathbb{R})$ 为非负系数不可约矩阵。那么，谱半径 $\rho(A) > 0$ 是 $A$ 的一个单特征值，并且存在一个特征向量，其对应于该特征值的坐标严格为正。

区分定理 1.13、推论 1.6、1.7 和 1.8 的不同版本的假设和结论非常重要。对于非负系数矩阵，如推论 1.6 的情况，我们对与谱半径相关的特征子空间的维度没有信息。可能存在具有非负坐标的非共线特征向量。此外，可能存在多个模值等于谱半径的特征值。单位矩阵提供了这种情况的一个简单示例。对于不可约矩阵，如推论 1.8 的情况，与谱半径相关的特征空间确实具有维度 1，并且只有一个具有严格正坐标的归一化特征向量。然而，可能存在其他模值等于谱半径的特征值，如下面矩阵的示例所示：

$$\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}.$$

该矩阵是不可约的，但不是原始的（其平方是单位矩阵，其特征值为 +1 和 -1）。有关该理论及其图论解释的更多细节，读者可参阅，例如，[HOR 90]。

#### 1.2.5.4. 主特征值的计算

第 1.2.5.1 节和 1.2.5.2 节表明，Leslie 系统的所有渐近行为（最终对应于实践中观察到的情况）均由矩阵 L 的主特征值决定。因此，问题归结为寻找满足 Perron–Frobenius 定理假设的矩阵的最大特征值：我们将现在描述的幂法提供了一种计算 \(\rho\) 和 V 的实用方法。

假设：

- a) \(A \in \mathcal{M}_N\) 是可对角化矩阵；
- b) 存在唯一特征值 \(\lambda_1\)，使得 \(\rho = |\lambda_1|$，即 A 的谱半径：如果我们将 A 的特征值表示为 \(\lambda_1, ..., \lambda_N$，则有 \(|\lambda_1| > |\lambda_{p+1}| \ge |\lambda_N|$，其中 \(p = \dim(\text{Ker}(A - \lambda_1 \mathbb{I}))\)。在这种情况下，我们说 \(\lambda_1\) 是 A 的主特征值。

我们（随机）选择两个向量 \(x^{(0)} \neq 0\) 和 \(\phi \neq 0\)。我们构造由以下定义的序列

$$x^{(n+1)} = \frac{Ax^{(n)}}{\phi \cdot Ax^{(n)}},$$

其中 $x^{(0)}$ 作为第一次迭代，而 \(\phi\) 定义一个归一化因子。该因子的作用可以如下说明：我们寻求构造一个收敛于特征向量的序列。如果我们特别从 \(y \in \text{Ker}(A - \lambda_1 \mathbb{I})\) 开始，那么 \(A^k y = \lambda_1^k\) 可以根据 \(\lambda_1$ 的值而振荡、“爆炸”或消失。归一化因子防止这种行为。

得益于假设 a)，我们可以在由特征向量组成的基 \(\{\psi_1, ..., \psi_N\}\) 上展开 $x^{(0)}$，其中前 p 个元素对应于特征值 \(\lambda_1\)：

$$x^{(0)} = \sum_{k=1}^N \alpha_k \psi_k.$$

我们注意到

$$A^n x^{(0)} = \lambda_1^n (u + r^{(n)}),$$
$$u = \sum_{k=1}^p \alpha_k \psi_k \in \text{Ker}(A - \lambda_1 \mathbb{I}), \quad [1.21]$$
$$r^{(n)} = \sum_{k=p+1}^N \alpha_k \left(\frac{\lambda_k}{\lambda_1}\right)^n \psi_k.$$

作为假设 b) 的结果，我们得到

$$\lim_{n \to \infty} r^{(n)} = 0.$$

我们现在将证明

$$x^{(n)} = \frac{A^n x^{(0)}}{\phi \cdot A^n x^{(0)}}.$$ [1.22]

我们通过归纳法论证。该性质对于 $n=1$ 显然成立。我们假设它对于整数 $n$ 成立。因此，得出

$$x^{(n+1)} = \frac{A \cdot A^n x^{(0)}}{\phi \cdot A^n x^{(0)}} = \frac{A^{n+1} x^{(0)}}{\phi \cdot A^n x^{(0)}} = \frac{\phi \cdot A^n x^{(0)}}{\phi \cdot A^{n+1} x^{(0)}}$$

并且该性质对于 $n+1$ 也成立。我们结合方程 [1.21] 和 [1.22] 得到

$$x^{(n)} = \frac{\lambda_1^n (u + r^{(n)})}{\phi \cdot \lambda_1^n (u + r^{(n)})} = \frac{u + r^{(n)}}{\phi \cdot (u + r^{(n)})} \xrightarrow[n \to \infty]{} \frac{u}{\phi \cdot u} \in \text{Ker}(A - \lambda_1 I).$$

最后，我们得出

$$Ax^{(n)} = \frac{A(u + r^{(n)})}{\phi \cdot (u + r^{(n)})} = \frac{\lambda_1 u + A r^{(n)}}{\phi \cdot (u + r^{(n)})} \xrightarrow[n \to \infty]{} \lambda_1 \frac{u}{\phi \cdot u}.$$

该方法使我们能够找到特征值 $\lambda_1 = \lim_{n \to \infty} Ax^{(n)} \cdot \phi$ 和相关特征向量 $v = \frac{u}{\phi \cdot u}$，由条件 $v \cdot \phi = 1$ 归一化。

该方法之所以有效是因为 $u \neq 0$。但是，在实践中，我们不知道 $\text{Ker}(A - \lambda_1 I)$ 并且无法排除向量 $x^{(0)}$ 被选择为与 $\text{Ker}(A - \lambda_1 I)$ 正交的可能性。在实践中，我们使用几种不同的数据选择运行算法，以确保找到“正确”的特征值。事实上，通过按照均匀分布随机选择初始向量，选择与特征空间正交的向量的概率为零。最后，我们注意到该方法的收敛速度由比率 $|\lambda_2|/|\lambda_1|$ 控制：“谱间隙”越大，收敛速度越快。

上述详细证明假设 $A$ 是可对角化的：这是假设 a)。这是一个可以放宽的重要限制，一般情况的证明遵循类似的论证。我们使用 Jordan 分解 $A = PJP^{-1}$，其中 Jordan 矩阵 $J \in \mathcal{M}_N$ 由如下形式的块组成：

![](img/37e215dcb7e89ca3a6f4fef860ad1174_88_0.png)

其中 $\lambda$ 描述了 $A$ 的特征值集合。矩阵 $J$ 精确包含 $r$ 个这样的块：具有相同特征值 $\lambda$ 的块的数量对应于几何重数 $\dim(\text{Ker}(A - \lambda I))$，而大小为 $q$ 的这些块之和给出了 $\lambda$ 的代数重数，即它作为特征多项式根的重数（如果 $\lambda$ 是半单的，相应的 Jordan 块没有幂零部分）。因此，我们在为 Jordan 分解定义的基上展开第一次迭代（其在标准基中的坐标可以从基变换矩阵 $P$ 的列中读取）：

$$x^{(0)} = \sum_{k=1}^N \alpha_k \psi_k.$$

我们继续假设该基的前 $p$ 个向量与主特征值 $\lambda_1$ 相关联。我们注意到 $P^{-1}\psi_k = e_k$，即除了第 $k$ 行是 1 之外全为 0 的列。因此我们写出

$$A^n x^{(0)} = PJ^n P^{-1} x^{(0)} = \lambda_1^n (u^{(n)} + r^{(n)}),$$
$$u^{(n)} = \sum_{k=1}^p \alpha_k P \left( \frac{J}{\lambda_1} \right)^n e_k,$$
$$r^{(n)} = \sum_{k=p+1}^N \alpha_k P \left( \frac{J}{\lambda_1} \right)^n e_k.$$

对于足够大的 \( n \)，\( J(\lambda, q)^n \) 由以下给出

$$ \left( \begin{array}{ c c c c c }
\lambda^n & C_n^1 \lambda^{n-1} & C_n^2 \lambda^{n-2} & \cdots & C_n^{q-1} \lambda^{n-q+1} \\
0 & \ddots & \ddots & \ddots & \vdots \\
\vdots & \ddots & \ddots & \ddots & C_n^2 \lambda^{n-2} \\
0 & \cdots & 0 & C_n^1 \lambda^{n-1} & \\
 &  &  &  & \lambda^n
\end{array} \right) $$ [1.23]

其中 \( C_n^k = \frac{n!}{k!(n-k)!} \)。我们可以通过写出 \( J(\lambda, q) = \lambda \mathbb{I} + N \)（其中 \( N^q = 0 \)）并使用关系 \( (\lambda \mathbb{I} + N)^n = \sum_{k=0}^{q-1} C_n^k \lambda^{n-k} N^k \) 来验证此公式。由于 \( r^{(n)} \) 仅使用与满足 \( |\lambda|/|\lambda_1| < 1$ 的特征值相关的块来表示，因此根据以下估计（对所有 \( k \in \{1, ..., q\} \)、\( n \gg q \)、\( \lambda \neq 0 \) 都有效），我们有 \( \lim_{n \to \infty} r^{(n)} = 0 \)：

$$
\begin{aligned}
C_n^k \left| \frac{\lambda^{n-k}}{\lambda_1^n} \right| &\le \frac{n(n-1)\dots(n-k+1)}{k!} \left( \frac{|\lambda|}{|\lambda_1|} \right)^n \frac{1}{|\lambda|^k} \\
&\le \frac{n^k}{k! |\lambda|^k} \left( \frac{|\lambda|}{|\lambda_1|} \right)^n \\
&\le \frac{1}{k! |\lambda|^k} \exp \left( n \ln \left( \frac{|\lambda|}{|\lambda_1|} \right) + k \ln(n) \right) \underset{n \to \infty}{\longrightarrow} 0.
\end{aligned}
$$

当 \(\dim(\text{Ker}(A - \lambda_1 \mathbb{I})) = p \) 时，有 \( p \) 个 Jordan 块（大小为 \( 1 \times 1 \)）退化为 \( \lambda_1 \)，\(\psi_k = P e_k\) 是与 \( \lambda_1 \) 相关联的 \( A \) 的特征向量，我们可以直接复制可对角化情况的论证。仍需讨论特征值 \( \lambda_1 \) 具有 \( L \) 个非平凡 Jordan 块的情况，其大小为 \( 1 \le q_\ell \le p \)，\( \sum_{\ell=1}^L q_\ell = p \)。我们有（采用约定 \( q_0 = 0 \)）

$$ u^{(n)} = \sum_{\ell=1}^L \sum_{k=q_{\ell-1}+1}^{q_\ell} \alpha_k P \left( \frac{J(\lambda_1, q_\ell)}{\lambda_1} \right)^n e_k. $$

因此，我们需要理解大小为 \( q \times q \) 的矩阵 \( J(\lambda_1, q)^n$ 的渐近行为。为此，我们使用 \( \mathbb{R}^q \) 的标准基 \( (\kappa_1, ..., \kappa_q) \) 并注意到

$$ \left( \frac{J(\lambda_1, q)}{\lambda_1} \right)^n \kappa_k = \sum_{m=1}^k C_n^{k-m} \lambda_1^{m-k} \kappa_m $$



(该表达式可以在方程 [1.23] 的矩阵第 $k$ 列上读取)。

这些求和中的主导项对应于 $k = q$。$m = 1$（位于矩阵右上角的元素）。因此，$u^{(n)}$ 的行为直接与最大 Jordan 块的大小相关。假设它对应于 Jordan 基的元素 $\{\psi_1, ..., \psi_{q_1}\}$，当 $n \to \infty$ 时，$u^{(n)}$ 的行为如下

$C_n^{-1} \lambda_1^{n-q_1} \alpha_1 P e_1,$

这里我们回顾，$A P e_1 = A \psi_1 = \lambda_1 \psi_1 = P J e_1 = \lambda_1 P e_1$ 是与 $\lambda_1$ 相关的特征向量。最后，我们得到

$x^{(n)} \xrightarrow{n \to \infty} \frac{P e_1}{\phi \cdot P e_1}$

和

$A x^{(n)} \xrightarrow{n \to \infty} \frac{A P e_1}{\phi \cdot P e_1} = \lambda_1 \frac{P e_1}{\phi \cdot P e_1}$

我们将在 [LAS 04] 的第 10 章和 [SER 01] 的第 10.4 节中找到该方法的若干评论、变体和扩展。特别是，当多个特征向量的模等于谱半径时（此情况被 Perron–Frobenius 定理排除），会导致困难。我们用以下陈述结束此分析。

THEOREM 1.14 (幂法的收敛性)。– 我们假设存在唯一的 $\lambda \in \sigma(A)$，使得 $|\lambda| = \rho(A)$。我们分解 $\mathbb{R}^N = E \oplus F$，其中 E 和 F 是被 A 稳定的子空间，使得 $\sigma(A|_E) = \{\lambda\}$ 且 $\lambda \notin \sigma(A|_F)$。如果 $x^{(0)}$ 与 E 不正交，则幂法定义的序列满足 $\lim_{n \to \infty} A x^{(n)} \cdot \phi = \lambda$ 且 $\lim_{n \to \infty} x^{(n)} = v$，其中 $A v = \lambda v$ 且 $v \cdot \phi = 1$。

#### 1.2.5.5. 数值模拟

我们将进行多次模拟以展示上述现象。我们考虑一个大小为 10 x 10 的系统，初始值为 $X_{\text{init}} = (22, 18, 15, 15, 10, 11, 9, 8, 6, 3)$，$f_1 = 0.05, f_2 = 0.05, f_2 = 0.1, f_3 = 0.8, f_4 = 0.8, f_5 = 0.9, f_6 = 0.4, f_7 = 0.2, f_8 = 0.08, f_9 = 0.06$ 和 $f_{10} = 0.002$ 作为生育率，以及 $t_{2,1} = 0.85, t_{3,2} = 0.94, t_{4,3} = 0.9, t_{5,4} = 0.83, t_{6,5} = 0.76, t_{7,6} = 0.7, t_{8,7} = 0.6, t_{9,8} = 0.1$ 和 \( t_{10,9} = 0.02 \) 作为其转移率。

确实，当 k' > k 且 n 相对于 k 和 k' 为“较大”时，我们有 $C_k^{k'} / C_n^{k'} = \frac{n(n-1)...(n-k'+1)}{k'(k'-1)...k' \cdot k!} ... > 1.$

幂法给出 \( \rho_L = 1.1896445 \)，其对应的特征向量分别为 \( L \) 和 \( L^T \)

\( V = \begin{pmatrix} 1 \\ 0.7144990 \\ 0.5645625 \\ 0.4271077 \\ 0.2979879 \\ 0.1903681 \\ 0.1120146 \\ 0.0564951 \\ 0.0047489 \\ 0.0000798 \end{pmatrix} \quad \phi = \begin{pmatrix} 0.2596440 \\ 0.3633933 \\ 0.4322813 \\ 0.3406064 \\ 0.2066518 \\ 0.1184944 \\ 0.0530123 \\ 0.0185617 \\ 0.0131025 \\ 0.0004365 \end{pmatrix} \)

模拟此线性问题 [1.17] 并不特别困难。图 1.2 显示了 ln(\( x_i \)) 近似值随时间变化的图表，与渐近特征进行比较（使用显式欧拉方案进行模拟），直到最终时间 \( T = 15 \)。从定性角度来看，我们证实了理论预测的行为。然而，对渐近特征差异的直接评估可能不尽理想：请参见图 1.3，了解使用 Crank-Nicolson 方案和时间步长 \( \Delta t = 1/1000 \) 进行的模拟。特别是，量 \( e^{-\sigma t} X(t) \cdot \phi \) 不会被所采用的方案保留，误差在大时间尺度上会产生显著差异。

### 1.2.6. 红细胞团聚建模

在血液中，红细胞（或红血球）受到吸引性相互作用力的作用，驱动它们形成聚集体。我们在此提供此类现象的简化模型。红细胞沿线段 \( [0, 1] \) 移动（代表血管）。我们考虑 \( N+2 \) 个血细胞，其中心点位于 \( x_i(t) \)，其中 \( i \in \{0, ..., N+1\} \)，作为时间的函数。最外层的细胞必须保持固定在所研究区间的两端：\( x_0(t) = 0 \)，\( x_{N+1}(t) = 1 \)。在此描述中，我们将血细胞表示为基于点的颗粒，尽管我们考虑它们的大小来描述相互作用力。颗粒实际上受到其邻近颗粒施加的力的作用。在大距离时，这些力是吸引性的，并且当颗粒之间的距离趋于 \( +\infty \) 时趋于 0。当颗粒之间的距离小于某个阈值 \( a > 0 \) 时，相互作用力变为排斥性。这些效应由函数 \( \varphi : ]0, \infty[ \to \mathbb{R} \) 描述，使得

\( \varphi(d) > 0 \text{ if } d > a, \quad \varphi(d) < 0 \text{ if } d < a, \quad \lim_{d \to \infty} \varphi(d) = 0, \quad \lim_{d \to 0} \varphi(d) = -\infty. \)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_92_0.png)

**图 1.2.** 数值解（显式欧拉）的对数与渐近特征的对数作为时间函数（左侧为分量 1 至 5，右侧为分量 6 至 10）

例如，我们可以取

\(\varphi(d) = \frac{\gamma}{d} \ln \left( \frac{d}{a} \right);\) [1.24]

与 \(\gamma > 0\)。因此，位于 \(x_{i+1}\) 的颗粒对颗粒 \(i\) 施加力 \(\varphi(x_{i+1} - x_i)\)。最后，颗粒承受承载流体施加的摩擦力。该力与运动方向相反，与所考虑颗粒的速度成正比。应用动力学基本原理，颗粒的运动由以下微分方程组描述：

\(\frac{d^2}{dt^2} x_i = \varphi(x_{i+1} - x_i) - \varphi(x_i - x_{i-1}) - \lambda \frac{d}{dt} x_i,\) [1.25]

其中 \(i \in \{1, ..., N\}\)，且 \(\lambda > 0\)。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_93_0.png)

**图 1.3.** 数值近似（使用 Crank-Nicolson）与特征之间的差值的对数作为时间函数

我们写 \(\xi_i = \frac{d}{dt} x_i\) 和 \(t \mapsto U(t) = (x_1(t), ..., x_N(t), \xi_1(t), ..., \xi_N(t))\)。我们将问题重写为由 \(U\) 满足的（自治）一阶微分方程形式：

\(\frac{d}{dt} U(t) = F(U(t)).\) [1.26]

为此，我们引入开集

\(\Omega = \{(y, \theta) \in \mathbb{R}^{2N}, 0 < y_1 < y_2 < ... < y_N < 1\}\)

和函数 \(F: Y = (y_1, ..., y_N, \theta_1, ..., \theta_N) \in \Omega \mapsto F(Y) \in \mathbb{R}^{2N}\) 定义为

\(F_i(Y) = \theta_i,\)
\(F_{N+i}(Y) = \varphi(y_{i+1} - y_i) - \varphi(y_i - y_{i-1}) - \lambda \theta_i\)

其中 \(i \in \{1, ..., N\}\)，并使用约定 \(y_0 = 0, y_{N+1} = 1\)。\(F\) 是开集 \(\Omega\) 上的 \(C^1\) 类函数。对于在 \(\Omega\) 中设置颗粒位置和速度的每个初始值，Picard-Lindelöf 定理保证 [1.25] 存在唯一的 \(C^1\) 类解，定义在区间 \([0, T[\) 上，\(0 < T \le \infty\)。

我们将看到系统 [1.25] 具有显著的“能量”特性。确实，设 \(\Psi\) 为 \(\varphi\) 的原函数。我们可以写

\[ E(t) = \frac{1}{2} \sum_{i=1}^N \left| \frac{d}{dt} x_i \right|^2 + \sum_{i=0}^N \Psi(x_{i+1} - x_i). \]

该量求和了颗粒的动能和由于其相互作用力产生的势能。我们可以计算

\[ \begin{aligned} \frac{d}{dt} E &= \sum_{i=1}^N \frac{d}{dt} x_i \frac{d^2}{dt^2} x_i + \sum_{i=0}^N \varphi(x_{i+1} - x_i) \left( \frac{d}{dt} x_{i+1} - \frac{d}{dt} x_i \right) \\ &= \sum_{i=1}^N \frac{d}{dt} x_i \left( \varphi(x_{i+1} - x_i) - \varphi(x_i - x_{i-1}) \right) \\ &- \lambda \sum_{i=1}^N \left| \frac{d}{dt} x_i \right|^2 + \sum_{i=0}^N \varphi(x_{i+1} - x_i) \left( \frac{d}{dt} x_{i+1} - \frac{d}{dt} x_i \right). \end{aligned} \]

然而，我们有

\[ \sum_{i=1}^N \frac{d}{dt} x_i \times \varphi(x_i - x_{i-1}) = \sum_{i=0}^N \frac{d}{dt} x_{i+1} \times \varphi(x_{i+1} - x_i). \]

我们得出结论

\[ \frac{d}{dt} E = - \lambda \sum_{i=1}^N \left| \frac{d}{dt} x_i \right|^2 \le 0 \]

（右侧项可以解释为摩擦耗散的能量）因此 \(E(t) \le E(0)\)。由于函数 \(\varphi\) 的性质，此估计可以让我们确定解是全局定义的。我们注意到

\[ \frac{1}{z} \ln(z) = \ln(z) \frac{d}{dz} \ln(z) = \frac{1}{2} \frac{d}{dz} \left( \ln^2(z) \right), \]

这使我们能够为模型 [1.24] 找到 \(\Psi(d) = \frac{\gamma a}{2} \ln^2 \left( \frac{d}{a} \right)\)。在此情况下，对于所有 \(i \in \{1, ..., N\}\) 和 \(t \ge 0\)，我们有

\[ \ln^2 \left( \frac{x_{i+1}(t) - x_i(t)}{a} \right) \le \frac{2 E(0)}{\gamma \alpha}. \]

同样，\(t \mapsto \left| \frac{d}{dt} x_i(t) \right|^2\) 是有界的。[1.25] 的解在所有时刻都保持在 \(\Omega\) 中，因此是全局定义的。





我们将对该问题进行数值模拟，从而能够描述聚集形成现象。我们固定一个时间步长 \( h > 0 \) 和一个最终时间 \( T \)（使得最终时间将在 \( K = T/h \) 次迭代中达到）：

\( t_0 = 0 < t_1 = h < t_2 = 2h < ... < t_K = T. \)

我们令 \( y^k = (x_1^k, ..., x_N^k) \) 表示时刻 \( t_k \) 的数值未知量。我们将 \( \mathbb{R}^N \) 中第 \( i \) 个分量为 \( \varphi(x_{i+1} - x_i) - \varphi(x_i - x_{i-1}) \) 的向量记为 \( \Phi(y) \)，并继续使用约定 \( x_0 = 0, x_{N+1} = 1 \)。给定 \( y^0, y^1 \)，我们使用以下格式：

\( y^{k+1} = 2y^k - y^{k-1} + h^2 \Phi(y^k) - \lambda h(y^k - y^{k-1}). \) [1.27]

请注意，[1.25] 中的二阶导数始终以二阶精度逼近，而摩擦项以一阶精度一致。当我们将问题写成如 [1.26] 所示的一阶系统形式时，我们可以问自己如何解释该格式。该格式

\( y^{k+1} = y^k + h\xi^{k+1}, \quad \xi^{k+1} = \xi^k + h\Phi(y^k) - \lambda\xi^k \)

对于 [1.26] 确实对系统 [1.25] 给出了 [1.27]。虽然某些项是隐式处理的，但该格式不需要求解系统阶段（如果我们在更新 \( \xi \) 时写出 \( \lambda\xi^{k+1} \)，情况仍然如此）。我们将在 1.3 节中回到该算法的动机，该节讨论了相互作用项的哈密顿结构，该算法与经典欧拉方法不同。

图 1.4 显示了典型的模拟。在这里，我们取了 \( N = 49 \) 个粒子，最初沿 \( ]0, 1[ \) 随机分散，速度等于零：

\( y_i = \frac{i + 0.1\rho_i}{N + 1} \)

其中 \( \rho_i \) 表示在 \( [-1, +1] \) 上均匀分布的随机变量。参数固定如下：

\( h = 0.002, \quad K = 100, \quad \gamma = 0.5, \quad \lambda = 10, \quad a = 0.004. \)

我们观察到聚集形成，聚集了多个粒子（注意轨迹不会相互交叉）。图 1.5 显示了离散能量的演变。它不是递减的，因为数值格式不保留连续模型的该属性。然而，我们确实观察到能量随时间减少的趋势。我们还可以注意到，在这些条件下，标准欧拉方法不能提供足够的结果（数值解不保持在区间 \( [0, 1] \) 内并取出异常值，即使使用更小的时间步长）。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_96_0.png)

我们现在考虑系统 [1.25] 的平衡解。对于这些解，速度等于零，\(\dot{\xi}_i = 0\)，且力处于平衡状态，\(\varphi(x_{i+1} - x_i) = \varphi(x_i - x_{i-1})\) 对所有 \(i \in \{0, \dots, N\}\) 成立。讨论基于对函数 \(\varphi\) 图像的分析（参见图 1.6）。我们写 \(d_i = x_{i+1} - x_i\)，它满足

\(\sum_{i=0}^N d_i = 1.\) [1.28]

在平衡时，我们有

\(\varphi(d_i) = \bar{\varphi}, \text{ 常数。}\) [1.29]

我们区分两种不同的情况：

- 如果 \(a \ge \frac{1}{N+1}\)（稠密人群），为了满足 [1.28]，至少有一个距离 \(d_i\) 小于或等于 \(a\)。由于 \(d \mapsto \varphi(d)\) 在 \([0, a]\) 上严格递增且取负值，根据 [1.29]，所有距离相等：\(d_i = \bar{d} \le a\)，实际上，[1.28] 保证 \(\bar{d} = \frac{1}{N+1}\)。

- 如果 \(a < \frac{1}{N+1}\)（分散人群），为了满足 [1.28]，至少有一个距离 \(d_i\) 大于 \(a\)。由于 \(d \mapsto \varphi(d)\) 在 \([0, a]\) 上取负值，[1.29] 意味着所有 \(d_i\) 都大于 \(a\)。我们注意到，对于所有 \(i \in \{0, ..., N\}\)，\(d_i = \frac{1}{N+1}\) 仍然是一个解；然而，在所考虑的情况下，它不是唯一的解，因为 \(\varphi\) 在 \([a, +\infty[\) 上不是单射的。我们可以找到 \(d' > d_i > a\)，使得 \(\varphi(d_i) = \varphi(d')\)，并且任何具有 \(N_*\) 个距离等于 \(d_i\)、\(N^*\) 个距离等于 \(d'\) 且 \(N_* + N^* = N\) 的配置都是一个解。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_97_0.png)

图 1.5. 红细胞团聚：能量演变

关注单个自由粒子（\(N = 1\)，另外两个粒子附着在边界 \(x = 0\) 和 \(x = 1\)）的情况很有趣。在这种情况下，动态由简单的微分系统（在 \(\mathbb{R}^2\) 中）描述

```
\(\frac{d}{dt} \binom{x}{\xi} = \left( \begin{matrix} \xi \\ \varphi(1-x) - \varphi(x) - \lambda \xi \end{matrix} \right).\)
```

当 \(a > 1/2\) 时，\(\bar{x} = 1/2\) 是唯一的平衡位置。当 \(a < 1/2\) 时，有三个平衡配置：\(\bar{x} = 1/2\)，\(\bar{x} \neq 0\) 或 \(\bar{x}\) 靠近 1；最后的解对应于非线性方程 \(\varphi(1-x) - \varphi(x) = 0\) 的解。如果 \((\bar{x}, 0)\) 表示一个平衡解，则该配置邻域内线性化的系统写为

```
\(\frac{d}{dt} \binom{\bar{x}}{\bar{\xi}} = \underbrace{\left( \begin{matrix} 0 & 1 \\ \Phi'(\bar{x}) - \lambda \end{matrix} \right)}_{:= A} \binom{\bar{x}}{\bar{\xi}} ,\)
```

其中 \(\Phi(x) = \varphi(1-x) - \varphi(x)\)。特别是，根据 [1.24]，我们得到：

\(\Phi'(\bar{x}) = -\varphi'(1-x) - \varphi'(x) = \frac{\gamma}{(1-x)^2} \left( \ln \left( \frac{1-x}{a} \right) - 1 \right) + \frac{\gamma}{x^2} \left( \ln \left( \frac{x}{a} \right) - 1 \right).\)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_98_0.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_98_1.png)

图 1.6. 函数 \(\varphi\) 的图像及相关势能

当 \(a > 1/2\) 时，\(\bar{x} = 1/2\) 是唯一的平衡解，且该平衡是稳定的，因为 \(\text{Tr}(A) = -\lambda\) 严格为负且 \(\det(A) = -\Phi'(1/2) = +2\varphi'(1/2) = -8\gamma(\ln(\frac{1}{2a}) - 1) > 0\)。因此，要么 \(A\) 的特征值是共轭复数且具有严格为负的实部，要么它们是实数且均为负。这表明当 \(a > 1/2\) 时，平衡 \((1/2, 0)\) 是线性稳定的。当 \(a < 1/2\) 时，我们进行数值实验。我们让系统在相当长的时间段内演化。对于 \(a\) 的小值，我们观察到 \(x(t)\) 收敛到靠近 0 的位置或靠近 1 的位置，即使初始值选择在 \(1/2\) 的邻域内。因此，我们从数值上确认以下几点：

- 在 \((1/2, 0)\) 处线性化的系统是线性不稳定的（共轭复特征值具有正实部，或者至少有一个值为正）；

- 对于在 \((\bar{x}, 0)\) 处线性化的系统，平衡位置是线性稳定的；

- 求解 \(\Phi(x) = 0\) 的牛顿算法，从第一次迭代“靠近” \(\bar{x}\) 开始，收敛到 \(\bar{x}\)。

对于图 1.7，我们取了 \(\lambda = 10\)，\(\gamma = 3\) 和 \(a = 0.04\)。初始位置是 \(x_0 = 0.51\)。在 \((1/2, 0)\) 处线性化的系统的特征值为 \(-12.8497\) 和 \(2.8497\)，这证实了线性化不稳定性。最终时间的位置是 \(x(T) = 0.95327\)，与牛顿方法提供的平衡位置重合。在该点处线性化的系统的特征值为 \(-5 \pm 35.5899 i\)，这证实了线性化稳定性。在实践中，当我们修改参数 \(a\) 的值和初始值时，可以观察到多种情况。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_99_0.png)

图 1.7. 单粒子模型：收敛到平衡状态

最后，我们对稠密情况进行模拟，粒子数量较多：这里取 \(a = 0.004\)，我们选择 \(N = 500\)。我们将初始值定义为解的小扰动，例如

```
\(\displaystyle x_i(0) = \frac{i}{N+1} + \frac{1}{1000} \exp \left( - \frac{i/(N+1) - 1/2}{0.003} \right).\)
```

我们考虑 \(\gamma = 1/2\) 和 \(\lambda = 1\)（低阻尼）。图 1.8 显示了初始扰动及其随时间的演变。我们观察到阻尼的作用，它使最大值变平，以及波传播现象：初始凸起分离成大小相等的两部分，沿相反方向传播，一部分向左，另一部分向右，产生接近波方程（带阻尼）解的行为（参见 3.3 节）。





![](img/37e215dcb7e89ca3a6f4fef860ad1174_100_0.png)

图 1.8. 血细胞团聚：平衡状态扰动的演变

### 1.2.7. SEI模型

我们现在关注一个流行病学问题，旨在描述传染病的传播现象。因此，人群被分为三类：

- 处于风险中的人，即可能被感染的个体；
- 已暴露的人，即已经被感染但尚未具有传染性的个体；
- 已感染的人，即已被感染并能将疾病传播给处于风险中的人的个体。

这些类别中个体在时间 \( t \ge 0 \) 时的浓度分别记为 \( S(t), E(t) \) 和 \( I(t) \)。感染动态由以下规则控制：

- 新生儿有恒定的流入，进入处于风险中的类别。这一贡献由常数 \( \lambda > 0 \) 描述，因此在处于风险中的人群中表现为一种产生。
- 每个类别都受到自然死亡率的影响，该死亡率取决于类别。我们分别将类别 \( S, E, I \) 的死亡率记为 \( \gamma, \mu, \nu \)。
- 暴露于疾病的个体以一定速率 \(\alpha\) 转入传染性类别。
- 传染性个体以速率 \(\beta\) 要么死亡，要么保持健康。
- 处于风险中的人与传染性个体之间的相遇会使处于风险中的人进入已暴露类别。我们令 \(\tau\) 表示这些相遇的速率。

考虑到这些原则，人群的演变因此由以下微分方程组描述

\(\begin{cases} \frac{d}{dt}S = \lambda - \gamma S - \tau IS + \beta I, \\ \frac{d}{dt}E = \tau IS - (\alpha + \mu)E, \\ \frac{d}{dt}I = \alpha E - (\beta + \nu)I. \end{cases}\) [1.30]

这是一个自治系统；函数

\(f : \begin{pmatrix} S \\ E \\ I \end{pmatrix} \in \mathbb{R}^3 \longmapsto \begin{pmatrix} \lambda - \gamma S - \tau IS + \beta I \\ \tau IS - (\alpha + \mu)E \\ \alpha E - (\beta + \nu)I \end{pmatrix}\)

是 \(C^1\)，且 Picard–Lindelöf 定理保证了与任何初始值 \((S_{\text{init}}, E_{\text{init}}, I_{\text{init}}) \in \mathbb{R}^3\) 相关的解的存在性和唯一性。鉴于未知函数的物理解释，这些值为正，且解必须保持为正。我们还将证明，解在所有时间 \(t \ge 0\) 上都定义良好。

值得指出的是，如果人群最初是健康的，\(I_{\text{init}} = E_{\text{init}} = 0\)，\(S_{\text{init}} > 0\)，那么它在所有时间都保持健康，[1.30] 的相应解简单为

\(E(t) = I(t) = 0, \quad S(t) = (1 - e^{-\gamma t})\frac{\lambda}{\gamma} + e^{-\gamma t}S_{\text{init}}.\)

该解在所有时间 \(t \ge 0\) 上都定义良好，并在 \(t \to \infty\) 时收敛到常数状态 \((S_\infty, E_\infty, I_\infty) = (\lambda/\gamma, 0, 0)\)。更一般地，考虑初始值 \(S_{\text{init}} > 0, I_{\text{init}} \ge 0, E_{\text{init}} \ge 0\)。通过写 \(f : x = (x_1, x_2, x_3) \mapsto (f_1(x), f_2(x), f_3(x))\)，我们观察到如果 \(x_j \ge 0\) 且 \(x_k = 0\)，则 \(f_k(x) \ge 0\)。这一说明确保了 [1.30] 的解保持为正：\(S(t) \ge 0, E(t) \ge 0, I(t) \ge 0\)。为了分析这一性质，有必要设想几种情况。首先，假设存在一个 \(t_0 > 0\)，使得 \(S(t_0) = 0\)，且在 \([0, t_0[\) 上 \(S(t) > 0\)，在 \([0, t_0]\) 上 \(E(t), I(t) \ge 0\)。那么，在 \(t_0\) 处，我们有 \(\frac{dS}{dt}(t_0) \ge \lambda > 0\)。由连续性可知，当 \(t\) 足够接近 \(t_0\) 时，\(t \mapsto S(t)\) 保持严格递增，这与 \(S(t)\) 在 \(t\) 趋向于 \(t_0\) 时达到 0 的事实相矛盾。我们得出结论，\(S\) 保持严格为正。接下来，假设存在一个 \(t_0 > 0\)，使得 \(E(t_0) = 0\)，且在 \([0, t_0]\) 上 \(S(t) > 0\) 和 \(E(t), I(t) \ge 0\)。如果 \(I(t_0) > 0\)，则 \(\frac{dE}{dt}(t_0) > 0\)，我们可以重复这一推理以得出矛盾。如果 \(I(t_0) = 0\)，我们明确知道满足 \(S(t) > 0\) 且对所有时间 \(t \ge t_0\) 有 \(E(t) = I(t) = 0\) 的解。如果假设存在一个 \(t_0 > 0\)，使得 \(I(t_0) = 0\)，且在 \([0, t_0]\) 上 \(S(t) > 0\) 和 \(E(t), I(t) \ge 0\)，则适用相同的讨论。最后，我们有

\(\frac{d}{dt}(S + E + I) = \lambda - (\gamma S + \mu E + \nu I) \le \lambda.\)

这意味着 \(0 \le S(t) + E(t) + I(t) \le S_{init} + E_{init} + I_{init} + \lambda t\)，排除了解在有限时间内爆炸的可能性。因此，[1.30] 的解在所有时间 \(t \ge 0\) 上都有定义。

很明显，\((S_\infty, E_\infty, I_\infty) = (\lambda/\gamma, 0, 0)\) 是方程 [1.30] 的一个解，对应于完全健康状态的人口。更一般地，我们寻找 \((S, E, I)\)，[1.30] 的一个稳态解。换句话说，我们有

\(\alpha E = (\beta + \nu) I,\)
\(\tau I S = (\alpha + \mu) E = \frac{(\beta + \nu)(\alpha + \mu)}{\alpha} I,\)
\(\lambda = \gamma S + \tau I S - \beta I = \gamma S + \left( \frac{(\beta + \nu)(\alpha + \mu)}{\alpha} - \beta \right) I.\)

由此可知，\(\bar{I}\) 是一个简单二次方程 \(((\beta + \nu)(\alpha + \mu) - \alpha \beta) \bar{I}^2 + \frac{1}{\tau}(\beta + \nu)(\alpha + \mu) \bar{I} = \lambda \alpha \bar{I}\) 的根，其中

\(\bar{I} = \frac{\lambda \alpha - \frac{2}{\tau}(\beta + \nu)(\alpha + \mu)}{\nu(\alpha + \mu) + \beta \mu}.\)

当

\(\rho = \frac{\alpha \lambda \tau}{\gamma(\alpha + \mu)(\beta + \nu)} > 1.\)

时，该表达式提供一个可接受的解（\(\bar{I} > 0\)）。

由此得到的稳态解 \((S, E, \bar{I})\) 对应于一种流行病学情况。

我们计算

$$ \nabla_{S,E,I} f(S, E, I) = \begin{pmatrix} -\gamma - \tau I & 0 & \beta - \tau S \\ \tau I & -(\alpha + \mu) & \tau S \\ 0 & \alpha & -(\beta + \nu) \end{pmatrix} . $$

我们写 \( M = \nabla_{S,E,I} f(S_\infty, E_\infty, I_\infty) = \nabla_{S,E,I} f(\lambda/\gamma, 0, 0) \)。\( M \) 的特征值为 \( z_0 = -\gamma < 0 \) 和 \( z_\pm = \frac{1}{2}(-(\alpha + \mu + \beta + \nu) \pm \sqrt{\Delta}) \)，其中 \( \Delta = ((\alpha + \mu) - (\beta + \nu))^2 + 2\frac{\alpha \tau \lambda}{\gamma} > 0 \)。当 \(\rho < 1\) 时，三个特征值均严格为负。在这种情况下，线性系统 \( \frac{d}{dt}X = MX \) 的解满足 \( X(t) = e^{Mt}X_{\text{init}} \) 并以指数速率收敛到 0。这意味着，对于线性化问题，当 \(\rho < 1\) 时，健康状态 \( (\lambda/\gamma, 0, 0) \) 是稳定的，这描述了没有流行病状态的情况。

前一个结果仅指围绕平衡状态 \( (\lambda/\gamma, 0, 0) \) 线性化的系统。我们现在将证明非线性问题 [1.30] 的稳定性，假设 \(\rho < 1\)。令 \( A > 0 \) 为一个稍后将确定值的参数。我们计算

\( \frac{d}{dt} \left( \frac{|S - \lambda/\gamma|^2}{2} + A \left( E + \frac{\alpha + \mu}{\alpha} I \right) \right) = -\gamma |S - \lambda/\gamma|^2 - P_A(S) I, \)

\( P_A(S) = \tau S^2 - \left( \tau \frac{\lambda}{\gamma} + \beta + A \tau \right) S + \beta \frac{\lambda}{\gamma} + A \frac{(\alpha + \mu)(\beta + \nu)}{\alpha}. \)

函数 \( S \mapsto P_A(S) \) 是一个二次多项式，满足 \( P_A(0) > 0 \) 和 \( \lim_{S \to \infty} P_A(S) = +\infty \)。因此，当多项式没有实根时，\( P_A(S) \) 对所有 \( S > 0 \) 保持严格为正。这一条件要求

\( q(A) = \left( \tau \frac{\lambda}{\gamma} + \beta + A \tau \right)^2 - 4\tau \left( \beta \frac{\lambda}{\gamma} + A \frac{(\alpha + \mu)(\beta + \nu)}{\alpha} \right) < 0. \)

然而，\( A \mapsto q(A) \) 是一个二次多项式，满足 \( q(0) = (\tau \lambda / \gamma - \beta)^2 > 0 \) 和 \( \lim_{A \to \infty} q(A) = +\infty \)。该多项式的判别式为

\( \Delta_q = 4 \frac{\tau^2}{\alpha^2} \left( (\alpha + \mu)(\beta + \nu) - \alpha \frac{\lambda}{\gamma} \right) (\nu(\alpha + \mu) + \beta \mu) \)

当 \(\rho < 1\) 时保持严格为正。因此，多项式 \( A \mapsto q(A) \) 有一个正根 \( A_+ \)。我们因此固定 \( 0 < A < A_+ \)，以便我们可以推断



从分析中可知存在 \(\pi_A > 0\)，使得对所有 \(S \ge 0\)，都有 \(P_A(S) \ge \pi_A > 0\)，从而得到估计

\(\frac{|S(t) - \lambda/\gamma|^2}{2} + AE(t) + A\frac{\alpha + \mu}{\alpha}I(t)\)
\(+ \gamma \int_0^t |S(\sigma) - \lambda/\gamma|^2 u d\sigma + \pi_A \int_0^t I(\sigma) d\sigma \le C_0\)

其中 \(C_0 = \frac{|S_{init} - \lambda/\gamma|^2}{2} + AE_{init} + A\frac{\alpha + \mu}{\alpha}I_{init}\)。

特别是，这证明了函数 \(t \mapsto E(t)\)、\(t \mapsto I(t)\) 和 \(t \mapsto |S(t) - \lambda/\gamma|^2\)，因此也包括 \(t \mapsto S(t)\) 在 \([0, +\infty[\) 上一致有界。回到方程 (1.130)，可知导数函数 \(t \mapsto \frac{d}{dt}E(t)\)、\(t \mapsto \frac{d}{dt}I(t)\) 和 \(t \mapsto \frac{d}{dt}S(t)\) 也在 \([0, +\infty[\) 上一致有界。此外，所得估计还表明 \(t \mapsto |S(t) - \lambda/\gamma|^2\) 和 \(t \mapsto I(t)\) 是 \(L^1([0, \infty[)\) 上的函数。在我们对 (1.30) 渐近行为的最后讨论中，将使用以下一般性引理。

### 引理 1.10

设 \(U : t \ge 0 \mapsto U(t) \in \mathbb{R}\) 为在 \([0, \infty[\) 上可积的一致连续函数。因此，有 \(\lim_{t \to \infty} U(t) = 0\)。

### 证明

若仅假设 \(V\) 为可积的连续函数，则可以找到反驳该命题的反例，即不存在 \(+\infty\) 处极限的函数：

\(V(t) = \sum_{n=2}^{\infty} \left( (n^2 t + (1 - n^3) \mathbf{1}_{[1 - 1/n, n^2]}(t) + (-n^2 t + (1 + n^3) \mathbf{1}_{[n, 1 + 1/n^2]}(t) \right)\)

这提供了一个这样的反例（描绘该函数图像并验证其在 \(\mathbb{R}\) 上连续且可积是有用的）。另一方面，一致连续性使我们能够消除这种振荡行为。我们通过反证法来论证：假设存在 \(t_n > 0\) 和正实数的严格递增序列 \((t_n)_{n \in \mathbb{N}}\)，使得 \(\lim_{t \to \infty} = \infty\) 且对所有 \(n \in \mathbb{N}\) 都有 \(|U(t_n)| \ge \epsilon\)。由于 \(U\) 是一致连续的，存在 \(\eta > 0\)，使得若 \(|t - s| \le \eta\)，则 \(|U(t) - U(s)| \le \epsilon/2\)。由此可得

\(\int_{t_n - \eta}^{t_n + \eta} |U(s)| ds \ge \int_{t_n - \eta}^{t_n + \eta} ||U(t_n)| - |U(t_n) - U(s)|| ds \ge \frac{\epsilon}{2} \times 2\eta = \eta \epsilon > 0,\)

这将与可积函数 \(U\) 满足的柯西准则相矛盾。\(\square\)

由于 S 和 I 的导数一致有界，我们可以将该引理应用于函数 \(t \mapsto |S(t) - \lambda/\gamma|^2\) 和 \(t \mapsto I(t)\)。因此我们证明了

\(\lim_{t \to \infty} S(t) = \lambda/\gamma, \quad \lim_{t \to \infty} I(t) = 0.\)

最后，我们回到先前得到的耗散估计：函数 $t \mapsto \frac{1}{2}|S(t) - \lambda/\gamma|^2 + AE(t) + A\frac{\alpha\gamma+\mu}{\alpha}I(t)$ 在 $[0, \infty[$ 上是递减的，因此当 $t \to \infty$ 时存在一个极限，记为 \(\ell \ge 0\)。由此可得 \(\lim_{t \to \infty} E(t) = \ell/A\)。然而，将此信息代入 (1.30)，我们得出 \(\ell = 0\)。我们已证明，当 \(\rho < 1\) 时，[130] 的解在 \(t \to \infty\) 时收敛于健康状态 \((\lambda/\gamma, 0, 0)\)。

在数值模拟方面，我们将看到，在某些情况下，使用隐式欧拉格式而非显式版本可能很有趣。由于函数 $f$ 是非线性的，实现隐式格式需要一个寻找某个函数根的过程。确实，令 $X$ 表示分量为 \((S, E, I)\) 的向量，格式 (1.12) 写为 \(X^{n+1} = X^n + \Delta t f(X^{n+1})\)。换句话说，给定 \(X^n = (S^n, E^n, I^n)\) 和 \(\Delta t\)，\(X^{n+1}\) 满足非线性方程

\(\Psi(X^{n+1}) = 0,\)
where \(\Psi : Y \in \mathbb{R}^3 \mapsto \Psi(Y) = Y - X^n - \Delta t f(Y)\)
\(= \begin{pmatrix} Y_1 - S^n - \Delta t(\lambda - \gamma Y_1 - \tau Y_1 Y_3 + \beta Y_3) \\ Y_2 - E^n - \Delta t(\tau Y_1 Y_3 - (\alpha + \mu) Y_2) \\ Y_3 - I^n - \Delta t(\alpha Y_2 - (\beta + \nu) Y_3) \end{pmatrix}.\)

事实上，我们将使用牛顿法提供函数 $\Psi$ 根的近似。我们构造由以下定义的序列

\(Y^{(0)} = X^n = (S^n, E^n, I^n), Y^{(k+1)} = Y^{(k)} - [\nabla_Y \Psi(Y^{(k)})]^{-1} \Psi(Y^{(k)})\)

迭代 $X^{n+1}$ 对应于 $Y^{(k)}$ 当 \(k \to \infty\) 时的极限。更具体地，我们引入矩阵

\(M^{(k)} = \nabla_Y \Psi(Y^{(k)}) = \begin{pmatrix} \partial_{Y_1} \Psi_1(Y^{(k)}) & \partial_{Y_2} \Psi_1(Y^{(k)}) & \partial_{Y_3} \Psi_1(Y^{(k)}) \\ \partial_{Y_1} \Psi_2(Y^{(k)}) & \partial_{Y_2} \Psi_2(Y^{(k)}) & \partial_{Y_3} \Psi_2(Y^{(k)}) \\ \partial_{Y_1} \Psi_3(Y^{(k)}) & \partial_{Y_2} \Psi_3(Y^{(k)}) & \partial_{Y_3} \Psi_3(Y^{(k)}) \end{pmatrix}\)
\(= \mathbb{I} - \Delta t \begin{pmatrix} \gamma Y_1^{(k)} - \tau Y_3^{(k)} & 0 & \beta - \tau Y_1^{(k)} \\ \tau Y_3^{(k)} & -(\alpha + \mu) & \tau Y_1^{(k)} \\ 0 & \alpha & -(\beta + \nu) \end{pmatrix}.\)

在实践中，我们不计算 $M^{(k)}$ 的逆矩阵，并在有限步骤后停止过程。有了 $Y^{(k)}$ 及因此的该矩阵，我们分两步确定 $Y^{(k+1)}$。

- a) 求解线性系统 $M^{(k)}Z^{(k)} = \Psi(Y^{(k)})$；
- b) 更新公式 $Y^{(k+1)} = Y^{(k)} - Z^{(k)}$。

然后我们采用停止准则，例如当相对误差 $\frac{|Y^{(k+1)} - Y^{(k)}|}{|Y^{(k)}|}$ 达到先前设定的某个限制时停止算法。我们通过限制迭代次数来完成此测试，以便检测使方法收敛时可能出现的困难。

为了验证数值方法的准确性，当 $E_{init} = 0 = I_{init}$ 时，我们将数值解与已知的正确解进行比较。所选参数如下：$\lambda = 3, \gamma = 1, \tau = 1, \beta = 1, \mu = 5, \nu = 1, \alpha = 1$ 且 $S_{init} = 0.3$。我们使用时间步长 \(\Delta t = 0.05\) 进行直到最终时间 \(T = 3\) 的模拟。显式和隐式方法提供相似的结果，如图 1.9 所示。我们观察到，暴露和感染人群在整个模拟过程中确实完全不存在，并且对于更高的模拟时间，模拟质量会在某种程度上退化。

我们现在研究一个暴露和感染人群存在的情况。我们保持与前一次模拟相同的参数，除了初始值 \(S_{init} = 0.3, E_{init} = 0.2\) 和 \(I_{init} = 0.4\)。在此情况下，我们有 \(\rho = 0.25 < 1\)。图 1.10 显示了暴露和感染人群的灭绝，以及长期收敛到健康状态，其中 \(\lim_{t \to \infty} S(t) = \lambda / \gamma\)（为了解释这一最后结果，有必要在比图 1.10 所示更长的时间跨度上继续模拟，图 1.10 的最终时间仅为 \(T = 2\)）。

最后，我们研究一个 \(\lambda = 13, \gamma = 1, \tau = 67, \beta = 1, \mu = 5, \nu = 1\) 和 \(\alpha = 1\) 的情况，这导致 \(\rho = 72.5833\)。初始值相同，即 \(S_{init} = 0.3, E_{init} = 0.2\) 和 \(I_{init} = 0.4\)。我们可以预期达到一个带有一些感染和暴露人群的稳态。图 1.11 显示了使用显式和隐式欧拉格式、间隔 \(\Delta t = 0.05\) 直到最终时间 \(T = 1.1\) 的模拟结果。我们观察到，显式欧拉格式在 \(t \simeq 0.9\) 后产生不连贯的结果。特别是，其中一个量变为负。这些不连贯性随时间恶化，模拟无法在这些数值条件下继续进行。因此，我们使用隐式欧拉格式来探索解在更长时间跨度上的行为。从图 1.12 看，在最终时间 \(T = 3\) 时，我们可以清楚地看到一个非平凡的稳态配置已经形成。

### 1.2.8. 一个趋化性问题

我们着手研究一个描述细菌行为（例如，_E. coli_）的微分方程组。为了简化，我们假设细菌只沿直线移动（一维描述）并划分域的


## SEI：随时间变化的解 (EE)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_107_0.png)

图 1.9. SEI 模型：与精确解的比较

## SEI：随时间变化的解 (EE)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_107_1.png)

图 1.10. SEI 模型：收敛至健康状态（S 由粗线表示，E 由点线表示，I 由双点线表示）

## SEI：随时间变化的解 (EE)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_108_0.png)

## SEI：随时间变化的解 (EI)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_108_1.png)

图 1.11. SEI 模型：流行病场景中显式与隐式欧拉方案的比较（S 由粗线表示，E 由点线表示，I 由双点线表示）

对等大小地点进行研究，这些地点由索引 \( j \in \{1, ..., J\} \) 标识。动态由以下原则控制：

- 在每个时间单位 \( \tau > 0 \)，位置 \( j \) 处存在的细菌中有比例 \( 0 < p < 1 \) 迁移到邻近位置之一（即 \( j-1 \) 或 \( j+1 \）之一）；
- 细菌对吸引性化学势产生反应。某种物质由细菌自身释放，细菌根据感知到的信号移动。

我们令 \( X_j(t) \) 表示位置 \( j \) 处存在的细菌浓度。化学吸引效应描述如下。每个细菌作用于远距离，但其幅度随离源越远而减小。更具体地，给定一个递减函数 \( E : ]0, \infty[ \to ]0, \infty[ \)，\( \lim_{z \to 0} E(z) = \infty \)，我们写出

```
U_j = - \sum_{k \neq j} (j-k) E(|j-k|) X_k.
```

![](img/37e215dcb7e89ca3a6f4fef860ad1174_109_0.png)

图 1.12. SEI 模型：流行病场景中的模拟（S 由粗线表示，E 由点线表示，I 由双点线表示）

点 $j$ 和 $j+1$ 之间的交换取决于平均值

```
$$U_{j+1/2} = \frac{U_j + U_{j+1}}{2}.$$
```

如果 $U_{j+1/2} > 0$，细菌迁移到位置 $j+1$；相反，如果 $U_{j+1/2} < 0$，位置 $j$ 会因来自位置 $j+1$ 的细菌流入而得到加强。因此我们写出

```
$$X_{j+1/2} = \begin{cases} X_j & \text{if } U_{j+1/2} \ge 0, \\ X_{j+1} & \text{if } U_{j+1/2} < 0. \end{cases}$$
```

我们由此得到以下微分方程组：

```
$$\frac{d}{dt} X_j = \frac{p}{2r} (X_{j+1} - 2X_j + X_{j-1}) - (U_{j+1/2} X_{j+1/2} - U_{j-1/2} X_{j-1/2}).$$
```

必要时我们通过将 $X$ 扩展为 0 来处理：我们令 $X_0 = 0 = X_{J+1}$。以紧凑形式，令 $X = (X_1, ..., X_J)$，我们可以写出

```
\(\frac{d}{dt}X = AX - \mathscr{U}(X), \quad A = \frac{p}{2r} \begin{pmatrix} -2 & 1 & 0 & \cdots & 0 \\ 1 & & & & \\ 0 & & & & 0 \\ \vdots & & & & \vdots \\ 0 & \cdots & 0 & 1 & -2 \end{pmatrix}\)
```

其中函数 $\mathscr{U}$ 的分量定义为

```
\(X = (X_1, ..., X_J) \mapsto \mathscr{U}(X)\)
\(= (U_{3/2} X_{3/2} - U_{1/2} X_{1/2}, ..., U_{j+1/2} X_{j+1/2} - U_{j-1/2} X_{j-1/2}).\)
```

将其以巧妙的形式重写可能很方便，如下所示

```
\(U_{j+1/2} X_{j+1/2} = \frac{1}{2} (U_{j+1/2} + |U_{j+1/2}|) X_j + \frac{1}{2} (U_{j+1/2} - |U_{j+1/2}|) X_{j+1},\)
```

这使我们能够确定函数 $X \mapsto \mathscr{U}(X)$ 的局部 Lipschitz 连续性，从而证明柯西问题至少在局部时间内是良好定义的。这种表述也使得对近似该问题的欧拉方案进行编程变得相当简单。

鉴于其物理解释，未知数 $X_j$ 必须保持为正。为确保这一点，我们固定 $T > 0$，小于最大解的寿命，并将 $M$ 指定为 $[0, T]$ 上 $U_{j+1/2}$ 的上界。我们考虑解的负部分的演化：通过记 $[X_j]_- = \min(0, X_j) \ge 0$，我们有

```
\(\frac{1}{2} \frac{d}{dt} \sum_{j=1}^J [X_j]_-^2 = \frac{p}{2r} \sum_{j=1}^J (X_{j+1} - X_j - (X_j - X_{j-1})) [X_j]_- - \sum_{j=1}^J \mathscr{U}(X)_j [X_j]_-\)
\(= - \frac{p}{2r} \sum_{j=1}^J (X_{j+1} - X_j) ([X_{j+1}]_- - [X_j]_-)\)
\(- \frac{1}{2} \sum_{j=1}^J (U_{j+1/2} + |U_{j+1/2}|) X_j [X_j]_- - \frac{1}{2} \sum_{j=1}^J (U_{j+1/2} - |U_{j+1/2}|) X_{j+1} [X_j]_-\)
\(+ \frac{1}{2} \sum_{j=1}^J (U_{j-1/2} + |U_{j-1/2}|) X_{j-1} [X_j]_- + \frac{1}{2} \sum_{j=1}^J (U_{j-1/2} - |U_{j-1/2}|) X_j [X_j]_- .\)
```

然而，一方面，我们有 \(X_j[X_j]_- = [X_j]^2\)，另一方面，因为

\(\frac{1}{2}(\Phi_{j+1/2} - |\Phi_{j+1/2}|) = [\Phi_{j+1/2}]_- \le 0\)

这使得可以对以下内容进行上界估计

\(-(\Phi_{j+1/2} - |\Phi_{j+1/2}|)X_{j+1}[X_j]_- \le M|X_{j+1}| \cdot [X_j]_-\)

从上界来看。由于 \((X_{j+1} - X_j)([X_{j+1}]_- - [X_j]_-) \ge 0$，可得

\(\frac{1}{2} \frac{d}{dt} \sum_{j=1}^J [X_j]^2 \le M \sum_{j=1}^J [X_{j+1}]_- \cdot [X_j]_- \le 2M \sum_{j=1}^J [X_j]^2\)

使用柯西-施瓦茨不等式。因此，Grönwall 引理导出 \(\sum_{j=1}^J [X_j](t)^2 \le e^{2Mt} \sum_{j=1}^J [X_{\text{init},j}]^2\)。因此，如果初始值的分量非负，则有 \([X_{\text{init},j}]_- = 0\) 且上界抵消，从而我们推断对于所有 \(0 \le t \le T\) 均有 \(X_j(t) \ge 0\)。

现在让我们从数值上研究这个微分方程组的行为。给定 \(\Delta t > 0$，显式欧拉方案写作

\(Y^{n+1} = Y^n + \Delta t A Y^n - \Delta t \mathscr{U}(Y^n)\)

其中 \(Y^n = (Y_1^n, ..., Y_J^n)\) 必须逼近 \(X(n\Delta t) = (X_1(n\Delta t), ..., X_J(n\Delta t))\)，并且我们仍然假设 \(Y_0^n = 0 = Y_{J+1}^n$。尽管非线性项 \(\mathscr{U}(X)$ 的作用乍一看可能不明显，但我们仍可以注意到线性项明显是耗散的，因为 \(A\xi \cdot \xi = - \sum_{j=1}^J |\xi_j - \xi_{j+1}|^2 \le 0$。因此，将该项的处理设为隐式是有价值的，尤其是因为它不需要求解复杂函数的根，而只需要求解线性系统的逆。这种方法也可以从保持解的非负值的角度来激励。确实，让我们考虑 \(\mathscr{U}(X) = 0$ 的情况，因此显式欧拉方案导致

\(Y_j^{n+1} = \left(1 - \frac{p}{\tau} \Delta t\right) Y_j^n + \frac{p}{2\tau} \Delta t Y_{j-1}^n + \frac{p}{2\tau} \Delta t Y_{j+1}^n.\)

因此，当 \(Y_j^{n+1}$ 是 \(Y_j^n, Y_{j-1}^n$ 和 \(Y_{j+1}^n$ 的凸组合时，非负值在每个时间步都会被保留，这要求时间步 \(\Delta t < \frac{\tau}{p}$ 受到限制。当比率 \(\tau/p$ 是“小”的时候（例如，当时间单位 \(\tau$ 相对于观测尺度较小时），这个条件实际上是限制性的，并且可能对评估直到给定最终时间 \(T > 0$ 的解所需的计算时间产生相当大的影响。对于这个简化问题（其中 \(\mathscr{W}(X) = 0$），隐式欧拉方案为

\(\left( \mathbb{I} - \frac{p}{2\tau} \Delta t A \right) Y^{n+1} = Y^n.\)

如果 \(Y^n$ 的分量非负，那么 \(Y^{n+1}$ 的分量保持非负这一事实与矩阵 \(\left( \mathbb{I} - \Delta t A \right)\) 的一个显著性质有关：对于所有 \(\Delta t > 0$，它都是一个 \(M$-矩阵。当矩阵 \(A$ 涉及某些偏微分方程的离散化时，我们将研究这个问题的细节（参见第 2 章和第 3.1 节）。因此，对于手头的问题，我们建议使用半隐式策略，采用方案

\(\left( \mathbb{I} - \frac{p}{2\tau} \Delta t A \right) Y_j^{n+1} = Y^n - \Delta t \mathscr{W}(Y^n).\)

显然，“稳定性”困难可能源于非线性项 \(\mathscr{W}(Y) \neq 0$，其分析是一个更为微妙的问题。然而，该方案的优势在于保持简单，并克服了与显式欧拉方案相关的直接敏感困难。

这个非常简单的模型使我们能够展示丰富的行为，取决于参数 \(p/\tau\)，连接项 \(\mathscr{W}$ 的幅度以及初始值。对于模拟，我们取 \(E(z) = C/|z|^2, C > 0$ 以及 \([0, 1]$ 中的随机初始值。我们从 \(p = 0.95, \tau = 1, C = 0.1$ 的试验开始。在这里，我们对 \(\Delta t$ 没有限制。我们取 \(\Delta t = 0.1$，最终时间为 \(T = 10$。我们没有发现显式欧拉方案的结果与半隐式方案的结果之间有任何显著差异。图 1.13 显示了一个相对平滑的剖面，其中最大幅度保持在 1 以下。当我们取 \(C = 1$ 并保持其他参数不变时，情况就截然不同了：图 1.14 显示了出现非常大幅度的“峰值”。

现在我们用 \(\tau = 0.03$ 进行相同的模拟。对于 \(\Delta t = 0.1$，保证结果非负的稳定性条件被违反，我们可以清楚地看到显式欧拉方案不起作用。半隐式方案允许我们在这些条件下进行模拟。图 1.15 显示了 \(C = 0.1$ 时获得的结果：我们看到一个规则的剖面，它随时间倾向于平滑。图 1.16 和 1.17 对应相同的数据，但 \(C = 8$ 和 \(C = 10$。它们显示具有非常局部化密度的峰值。如果我们进一步增加 \(C$，并增加初始值的幅度，或者如果我们进行更高最终时间的模拟，我们将遇到由于这些奇异结构和非线性项而导致的稳定性困难。




## 细菌分布

![](img/37e215dcb7e89ca3a6f4fef860ad1174_113_0.png)

### 图 1.13. 趋化性：初始值（虚线）和最终时间 T = 10 时的解，p = 0.95, τ = 1, C = 0.1

## 细菌分布

![](img/37e215dcb7e89ca3a6f4fef860ad1174_113_1.png)

### 图 1.14. 趋化性：初始值（虚线）和最终时间 T = 10 时的解，p = 0.95, τ = 1, C = 1

对这些迷人现象及其生物学意义的数学研究是激烈研究活动的对象：此处介绍的模型是 Keller-Segel [KEL 70] 提出模型的离散版本。原始结果可见 [JÄG 92, RAS 95] 以及综述文章 [HOR 03, HOR 04]。在天体物理学中，在引力作用下的星系形成模型中也存在非常相似的问题 [CHA 43]。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_114_0.png)

### 图 1.15. 趋化性：p = 0.95, τ = 0.03, C = 0.1 时不同时间的解

![](img/37e215dcb7e89ca3a6f4fef860ad1174_114_1.png)

### 图 1.16. 趋化性：p = 0.95, τ = 0.03, C = 8 时 T ≤ 10 的不同时间解

![](img/37e215dcb7e89ca3a6f4fef860ad1174_115_0.png)

### 图 1.17. 趋化性：p = 0.95, τ = 0.03, C = 10 时 T ≤ 10 的不同时间解

## 1.3. 哈密顿问题

非常大一类微分方程系统具有如下形式：

```
\frac{d}{dt} \binom{q}{p} = \binom{\nabla_q H(q,p)}{-\nabla_p H(q,p)}, \quad [1.31]
```

对于某个函数 (q, p) \in R^D \times R^D \mapsto H(q,p) \in R，即系统的哈密顿量。我们令 \nabla_q H(q,p) = (\partial_{q_1} H(q,p), ..., \partial_{q_D} H(q,p)) 和 \nabla_p H(q,p) = (\partial_{p_1} H(q,p), ..., \partial_{p_D} H(q,p))。我们假设

```
H \text{ is a function of class } C^2 \text{ on the domain } \mathscr{W} \subset R^D \times R^D. \quad [1.32]
```

该假设允许我们应用皮卡-林德勒夫定理，该定理保证了对每个初始值 (t_{init}, q_{init}, p_{init}) 存在局部唯一解。然后，关键陈述与哈密顿量守恒这一事实相关：对于 [1.31] 的每个解，我们有

```
\frac{d}{dt} H(q(t), p(t)) = \nabla_q H(q(t), p(t)) \cdot \frac{d}{dt} q(t) + \nabla_p H(q(t), p(t)) \cdot \frac{d}{dt} p(t) = 0.
```

函数 H 的性质通常允许我们对解进行估计，从哈密顿量守恒 H(q(t), p(t)) = H(q_{init}, p_{init}) 保证其全局存在。

这类问题在力学中自然出现。我们按如下方式介绍一个经典例子。让我们考虑一个受势 \(\Phi\) 产生的力场作用的粒子。令 \(m\) 表示粒子的质量，\(q(t)\) 为时刻 \(t\) 的位置，\(p(t)\) 为其速度，动力学基本原理导出

```
\frac{d}{dt}q(t) = p(t), \quad m \frac{d}{dt}p(t) = -\nabla_q \Phi(q(t)).
```

相应的哈密顿量为

```
H(q, p) = \frac{|p|^2}{2} + \Phi(q),
```

它是动能 \(m|p|^2/2\) 和势能 \(\Phi(q)\) 之和。我们说势 \(\Phi\) 是束缚的，当存在 \(C > 0\)，使得对于每个 \(q\)，都有 \(\Phi(q) \ge -C\)。在这种情况下，系统是全局良定义的。确实，\(m|p(t)|^2/2 \le H(q(t), p(t)) + C = H(q_{\text{init}}, p_{\text{init}}) + C\) 意味着速度随时间保持有界。因此，我们有 \(q(t) = q_{\text{init}} + \int_0^t p(s) \, ds\)，这使我们能够建立 \(|q(t)| \le M(1+t)\)，其中 \(M > 0\) 为某个常数。这些估计排除了有限时间爆炸的可能性。在接下来的内容中，将 [1.31] 表示为如下形式会比较方便

```
\frac{d}{dt} \begin{pmatrix} q \\ p \end{pmatrix} = \mathbb{J} \nabla_{q,p} H(q, p), \quad \mathbb{J} = \begin{pmatrix} 0 & \mathbb{I} \\ -\mathbb{I} & 0 \end{pmatrix}
```

与 \(\nabla_{q,p} H(q, p) = (\partial_{q_1} H(q, p), \dots, \partial_{q_D} H(q, p), \partial_{p_1} H(q, p), \dots, \partial_{p_D} H(q, p))\)。矩阵 \(\mathbb{J}\) 的性质在哈密顿系统分析中起着关键作用。直接计算使我们能够确定以下性质。

### 引理 1.11. 矩阵 \(\mathbb{J}\) 满足

- i) \(\det(\mathbb{J}) = 1\);
- ii) \(\mathbb{J}^T = -\mathbb{J}, \mathbb{J}^2 = -\mathbb{I}, \mathbb{J}^{-1} = \mathbb{J}^T = -\mathbb{J}\).

除了能量守恒外，形式为 [1.31] 的系统还满足另一个显著性质：相空间中的体积守恒。确实，我们考虑相空间中一个体积有界的域 \(D_0 \subset \mathbb{R}^D \times \mathbb{R}^D\)

```
\gamma_0 = \int_{D_0} dq_0 \, dp_0 < \infty.
```

对于 \(t > 0\)，我们关注其在流 [1.31] 下的像

```
D_t = \{(q(t), p(t)), \text{ where } t \mapsto (q(t), p(t)) \text{ is a solution of [1.31] with } (q(0), p(0)) = (q_0, p_0) \in D_0 \}.
```

因此，该域的体积由以下给出（[GOU 11] 第 4 章）：

```
$$\mathscr{Y}_t = \int_{D_t} dq dp = \int_{D_0} |\det(\mathscr{J}(t, q_0, p_0))| dq_0 dp_0,$$
```

其中 $\mathscr{J}(t, q_0, p_0))$ 表示变量变换 $(q, p) \mapsto (q_0, p_0)$ 的雅可比矩阵，即

```
$$\mathscr{J}(t, q_0, p_0) = \left( \begin{array}{cccccc} \partial_{q_{0,1}} q_1 & \dots & \partial_{q_{0,D}} q_1 & \partial_{p_{0,1}} q_1 & \dots & \partial_{p_{0,D}} q_1 \\ \partial_{q_{0,1}} q_2 & \dots & \partial_{q_{0,D}} q_2 & \partial_{p_{0,1}} q_2 & \dots & \partial_{p_{0,D}} q_2 \\ \vdots & \vdots & & \vdots & & \vdots \\ \partial_{q_{0,1}} q_D & \dots & \partial_{q_{0,D}} q_D & \partial_{p_{0,1}} q_D & \dots & \partial_{p_{0,D}} q_D \\ \partial_{q_{0,1}} p_1 & \dots & \partial_{q_{0,D}} p_1 & \partial_{p_{0,1}} p_1 & \dots & \partial_{p_{0,D}} p_1 \\ \partial_{q_{0,1}} p_2 & \dots & \partial_{q_{0,D}} p_2 & \partial_{p_{0,1}} p_2 & \dots & \partial_{p_{0,D}} p_2 \\ \vdots & \vdots & & \vdots & & \vdots \\ \partial_{q_{0,1}} p_D & \dots & \partial_{q_{0,D}} p_D & \partial_{p_{0,1}} p_D & \dots & \partial_{p_{0,D}} p_D \end{array} \right) (t).$$
```

### 提议 1.5. [1.31] 的解满足

- i) 对于所有 $t \ge 0$，$\det(\mathscr{J}(t)) = 1$，因此 $\mathscr{Y}_t = \mathscr{Y}_0$（体积守恒）；
- ii) 对于所有 $t \ge 0$，$\mathscr{J}(t)^T \mathscr{J}(t) = \mathbf{I}$（矩阵 $\mathscr{J}(t)$ 是辛的）。

### 证明. 我们引入向量 $U(q, p) = \mathbf{J}\nabla_q H(q, p) = (\nabla_p H(q, p), -\nabla_q H(q, p))$，并令 $X = (q, p)$，$x_0 = (q_0, p_0)$。我们观察到

```
$$\frac{d}{dt} \mathscr{J}_{nm}(t) = \partial_{x_{0,m}} \frac{d}{dt} X_n(t) = \partial_{x_{0,m}} [U_n(X(t))] = \sum_{k=1}^{2D} \partial_{X_k} U_n(X(t)) \partial_{x_{0,m}} X_k(t) = \sum_{k=1}^{2D} \nabla_X U(X(t))_{nk} \mathscr{J}_{km}(t) = [\nabla_X U \mathscr{J}(t)]_{nm}$$
```

其中

```
$$\nabla_X U = \left( \begin{array}{cccc} \partial_{X_1} U_1 & \partial_{X_2} U_1 & \dots & \partial_{X_{2D}} U_1 \\ \partial_{X_1} U_2 & \partial_{X_2} U_2 & \dots & \partial_{X_{2D}} U_2 \\ \vdots & \vdots & & \vdots \\ \partial_{X_1} U_{2D} & \partial_{X_2} U_{2D} & \dots & \partial_{X_{2D}} U_{2D} \end{array} \right).$$
```

在 \(H(q, p) = \frac{|p|^2}{2} + \Phi(q)\) 的情况下，我们有

\(\nabla_X U = \begin{pmatrix} 0 & \mathbb{I} \\ -D_q^2(\Phi) & 0 \end{pmatrix},\)

其中 \(D_q^2 \Phi\) 是 \(\Phi\) 的黑塞矩阵。一般来说，回到变量 \((q, p)\)，我们得到

\(\nabla_X U(X) = \mathbb{J} D_{q,p}^2 H(q, p).\)

由此可得

\(\text{div}_X(U) = \partial_{q_1} U_1 + ... + \partial_{q_D} U_D + \partial_{p_1} U_{D+1} + ... + \partial_{p_D} U_{2D} = \text{tr}(\nabla_X U) = \nabla_q \cdot \nabla_p H + \nabla_p \cdot (-\nabla_q H) = \sum_{i=1}^D (\partial_{q_i} \partial_{p_i} H - \partial_{p_i} \partial_{q_i} H) = 0.\)

然而，对于可逆矩阵 \(A\)，行列式映射的导数定义为

\(\det'(A)(H) = \text{tr}(A^{-1}H)\det(A).\)

为了确定这一关系，一方面，我们写 \(\det(A + H) = \det(A(I + A^{-1}H)) = \det(A)\det(\mathbb{I} + A^{-1}H)\)，另一方面，我们证明 \(\det(\mathbb{I} + \tilde{H}) = 1 + \text{tr}(\tilde{H}) + R(\tilde{H})\)，其中余项满足 \(\lim_{\|\tilde{H}\| \to 0} \frac{|R(\tilde{H})|}{\|\tilde{H}\|} = 0\)。

最后一个性质可以通过对维度 \(N\) 进行数学归纳法得到。显然，它在维度 \(N = 1\) 时成立。假设它对整数 \(N\) 成立，并考虑 \(\mathcal{M}_{N+1}(\mathbb{C})\) 中的一个矩阵 \(\tilde{H}\)。我们将 \(\mathbb{I}_{N+1} + \tilde{H}\) 分解为如下形式

\(\mathbb{I}_{N+1} + H = \begin{bmatrix} 1+h & t_1 & t_2 & ... & t_N \\ s_1 & & & & \\ s_2 & & \mathbb{I}_N + \tilde{H} & & \\ \vdots & & & & \\ s_{N-1} & & & & \\ s_N & & & & \end{bmatrix}\)

其中 \(\tilde{H} \in \mathcal{M}_N(\mathbb{C})\)。我们按第一行展开行列式，得到 \(\det(I + H) = (1+h)\det(\mathbb{I}_N + \tilde{H}) + r(H)\)，其中余项 \(r(H)\) 确实满足所需的估计。然而，根据归纳假设，我们有 \((1+h)\det(\mathbb{I}_N + \tilde{H}) = (1+h)(1+\text{tr}(\tilde{H}) + \tilde{R}(\tilde{H}))\)，这确实等于 \(1 + (h + \text{tr}(\tilde{H})) = 1 + \text{tr}(H) + \text{满足所需估计的余项。}\)





因此，我们有

\(\frac{d}{dt} \det(\mathscr{I}) = \text{tr}(\mathscr{I}^{-1} \nabla_X U \mathscr{I}) \det(\mathscr{I}) = \text{div}_X(U) \det(\mathscr{I}) = 0.\)

所以 \(t \mapsto \det(\mathscr{I}(t))\) 是常数。由于当 \(t=0\) 时有 \(\mathscr{I}(0) = \mathbb{I}\)，我们得出 \(\det(\mathscr{I}(t)) = 1\)。

我们利用相同的观察来证明 iii)。确实，我们有

\(\frac{d}{dt} [\mathscr{I}^T \mathbb{I} \mathscr{I}] = [\nabla_X U \mathscr{I}]^T \mathbb{I} \mathscr{I} + \mathscr{I}^T \mathbb{I} [\nabla_X U \mathscr{I}] = \mathscr{I}^T [(\nabla_X U)^T \mathbb{I} + \mathbb{I} \nabla_X U] \mathscr{I} = \mathscr{I}^T [(\mathbb{I} D^2 H)^T \mathbb{I} + \mathbb{I} D^2 H] \mathscr{I} = \mathscr{I}^T [D^2 H (-\mathbb{I}) + \mathbb{I} D^2 H] \mathscr{I} = 0\)

利用 \(D^2 H\) 是对称的以及引理 1.11 这一事实。因此我们得出 \(\mathscr{I}(t)^T \mathbb{I} \mathscr{I}(t) = \mathscr{I}(0)^T \mathbb{I} \mathscr{I}(0) = \mathbb{I}\)。我们还注意到，这一性质蕴含 ii)，因为它导致 \(\det(\mathbb{I}) = 1 = \det(\mathscr{I}(t)^T \mathscr{I}(t)) = \det(\mathbb{I}) [\det(\mathscr{I}(t))]^2\)，因此 \([\det(\mathscr{I}(t))]^2 = 1\)。然而，对于 \(t=0\)，我们有 \(\det(\mathscr{I}(0)) = 1\)。按连续性可知，对于所有 \(t \ge 0\)，\(\det(\mathscr{I}(t)) = 1\)。

哈密顿问题的典型例子由摆的运动描述给出，我们将现在进行描述。

### 1.3.1. 摆问题

考虑一个受其自身重力作用的摆。摆的位置由向量 \(OM(t)\) 跟踪，在标准基 \((e_x, e_y)\) 中其坐标为 \(\ell(\sin(\theta(t)), \cos(\theta(t)))\)，其中 \(\ell\) 为绳长。牛顿第二运动定律导出向量关系

\(m \frac{d^2}{dt^2} OM(t) = m g e_y + T = \ell \begin{pmatrix} \frac{d^2 \theta(t)}{dt^2} \cos(\theta(t)) - (\frac{d\theta(t)}{dt})^2 \sin(\theta(t)) \\ -\frac{d^2 \theta(t)}{dt^2} \sin(\theta(t)) - (\frac{d\theta(t)}{dt})^2 \cos(\theta(t)) \end{pmatrix}\)

其中 \(g > 0\) 是重力加速度，\(m\) 是摆的质量，\(T\) 是绳施加的拉力，这是一个由向量 \(OM\) 承载的力。

我们将此关系投影到与 \(OM(t)\) 垂直的方向上。这样可以消除拉力。因此，通过将第一个分量乘以 \(\cos(\theta(t))\)，第二个分量乘以 \(-\sin(\theta(t))\)，然后求和，得到以下公式：

\(\frac{d^2\theta(t)}{dt^2} = -\frac{g}{\ell}\sin(\theta(t)).\)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_120_0.png)

图 1.18. 单摆

我们注意到 \(\frac{g}{\ell}\) 与频率的平方同维（即 \(1/time^2\)）。我们令 \(\xi(t) = \frac{d\theta(t)}{dt}\) 且 \(\Theta(t) = (\theta(t), \xi(t))\)，这样这个二阶方程就可以重写为一阶系统

\(\frac{d}{dt}\Theta(t) = \begin{pmatrix} \xi(t) \\ -\frac{g}{\ell}\sin(\theta(t)) \end{pmatrix} = f(\Theta(t)).\)

该系统是自治的：函数 \(f : (\theta, \xi) \in \mathbb{R}^2 \mapsto (\xi, -\frac{g}{\ell}\sin(\theta)) \in \mathbb{R}^2\) 是 \(C^1\) 且其导数一致有界。因此，柯西问题在所有时刻都有唯一解。它是与函数相关的哈密顿系统

\(H(\theta, \xi) = \frac{1}{2}[\xi^2 + \frac{g}{\ell}(1 - \cos(\theta))].\)

量 \(H(\theta(t), \xi(t))\) 在整个时间中被守恒。

对于小振荡 \(|\theta(t)| \ll 1\)，我们可以用 \(\theta(t)\) 近似 \(\sin(\theta(t))\)。因此我们可以期望 [1.33] 的解保持在 *线性问题* 的解 \(\theta_L\) 附近

\(\frac{\mathrm{d}^2 \theta_L(t)}{\mathrm{d}t^2} = -\frac{g}{\ell} \theta_L(t).\) [1.34]

该方程可以表示为一阶线性系统的形式

\(\frac{\mathrm{d}}{\mathrm{d}t} \begin{pmatrix} \theta_L(t) \\ \xi_L(t) \end{pmatrix} = \begin{pmatrix} 0 & 1 \\ -g/\ell & 0 \end{pmatrix} \begin{pmatrix} \theta_L(t) \\ \xi_L(t) \end{pmatrix},\)

它可以与以下哈密顿量相关联

\(H_L(\theta, \xi) = \frac{1}{2} (|\xi|^2 + \frac{g}{\ell} |\theta|^2).\)

当然，用问题 [1.34] 替换问题 [1.33] 是一种近似，它基于相对于平衡位置 \(\theta = 0\) 的小偏移假设。该近似可以通过以下陈述来验证。

**PROPOSITION 1.6.**- 设 \(\epsilon > 0\) 且 \(f_1, f_2\) 为定义在 \(\mathbb{R}^+ \times \mathbb{R}^D\) 上的两个函数，在状态变量上一致 \(L\)-利普希茨，且满足 \(\|f_1 - f_2\|_\infty \le \epsilon\)。考虑 \(\frac{\mathrm{d}}{\mathrm{d}t} x_j(t) = f_j(t, x_j(t))\) 的解 \(x_j\)，其中 \(x_j(0) = x_{j,\text{init}}\)。那么，我们有

\(|x_1(t) - x_2(t)| \le |x_{1,\text{init}} - x_{2,\text{init}}| e^{Lt} + \frac{\epsilon}{L} (e^{Lt} - 1).\)

**PROOF.**- 我们粗略估计

\(|x_1(t) - x_2(t)| = \left| x_{1,\text{init}} - x_{2,\text{init}} + \int_0^t (f_1(s, x_1(s)) - f_2(s, x_2(s))) \, \mathrm{d}s \right|\)
\(\le |x_{1,\text{init}} - x_{2,\text{init}}| + \int_0^t |f_1(s, x_1(s)) - f_1(s, x_2(s))| \, \mathrm{d}s\)
\(+ \int_0^t |f_1(s, x_2(s)) - f_2(s, x_2(s))| \, \mathrm{d}s\)
\(\le |x_{1,\text{init}} - x_{2,\text{init}}| + L \int_0^t |x_1(s) - x_2(s)| \, \mathrm{d}s + \epsilon \int_0^t \, \mathrm{d}s.\)

利用 Grönwall 引理，我们得到

\(|x_1(t) - x_2(t)| \le |x_{1,\text{init}} - x_{2,\text{init}}| e^{Lt} + \epsilon \int_0^t e^{L(t-s)} \, \mathrm{d}s\)
\(= |x_{1,\text{init}} - x_{2,\text{init}}| e^{Lt} + \frac{\epsilon}{L} (e^{Lt} - 1).\)

该估计确定了右端项接近的微分方程的解有多接近。然而，我们看到该估计基于当 \(\theta\) 很小时 \(\sin(\theta)\) 和 \(\theta\) 接近这一事实。给定 \(\epsilon > 0\)，我们可以找到足够小的 \(0 < \theta_0 < \pi/2\)，使得对于所有 \(|\theta| \le \theta_0\)，都有 \(|\sin(\theta) - \theta| \le \epsilon\)。我们假设摆以零初速度释放。因此，能量守恒意味着

$$
\frac{1}{2} \left| \frac{d}{dt} \theta \right|^2 + \frac{g}{\ell}(1 - \cos(\theta)) = \frac{g}{\ell}(1 - \cos(\theta_0)), \quad \frac{1}{2} \left| \frac{d}{dt} \theta_L \right|^2 + \frac{g}{\ell} \frac{\theta_L^2}{2} = \frac{g}{\ell} \frac{\theta_0^2}{2}.
$$

由此可知 \(|\theta(t)| \le \theta_0, |\theta_L(t)| \le \theta_0\)。我们推断

$$
|\theta(t) - \theta_L(t)| + \left| \frac{d}{dt} \theta(t) - \frac{d}{dt} \theta_L(t) \right| \le \epsilon e^t.
$$

[1.33] 和 [1.34] 的解仅在短时间内保持接近。$\square$

[1.34] 的解形式为

$$
\theta_L(t) = A \cos(\omega t) + B \sin(\omega t), \quad \omega = \sqrt{\frac{g}{\ell}}
$$

其中 \(A\) 和 \(B\) 由初始条件确定

$$
A = \theta_L(0), \quad B = \frac{\frac{d}{dt} \theta_L(0)}{\omega}.
$$

特别是，[1.34] 的解满足

$$
\frac{d}{dt} ((\xi_L(t))^2 + \frac{g}{\ell} (\theta_L(t))^2) = 0
$$

且解在相平面 \((\theta, \xi)\) 中描述椭圆。因此我们不需要数值方案来求知 [1.34] 的解。尽管如此，在这个简单例子上研究我们已确定收敛性的方案的行为，并注意到它们在能量准则方面可能具有不同的性质，是很有趣的。

为了分析数值方案的行为，修改时间尺度是方便的，通过令

$$
s = \omega t.
$$

我们因此使用一个无量纲变量 \( s \)。我们写 \(\theta_L(s) = \theta_L(s/\omega)\) 和 \(\tilde{\xi}_L(s) = \frac{1}{\omega} \xi_L(s/\omega)\)。我们得到

\(\frac{d}{ds} \begin{pmatrix} \tilde{\theta}_L \\ \tilde{\xi}_L \end{pmatrix} = \mathbb{J} \begin{pmatrix} \tilde{\theta}_L \\ \tilde{\xi}_L \end{pmatrix}, \quad \mathbb{J} = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix},\)

也就是说 (1.34)，其中我们将 \( g/\ell \) 替换为 1。使用这些变量，轨迹在相平面 \( (\dot{\theta}, \dot{\xi}) \) 中描述圆，因为能量守恒表示为 \( \frac{d}{ds}(|\theta_L(s)|^2) \)。今后，我们将在 \( g/\ell = 1 \) 下讨论数值方案的行为，并放弃记号 \( \tilde{\theta}_L, \tilde{\xi}_L \)。(1.34) 的显式欧拉方案 [1.11] 采用形式

\(\Theta_{EE}^{n+1} = (\mathbb{I} + \Delta t \mathbb{J}) \Theta_{EE}^n.\)

所以

\(|\Theta_{EE}^{n+1}|^2 = |\Theta_{EE}^n|^2 + \Delta t^2 |\mathbb{J} \Theta_{EE}^n|^2 + 2 \Delta t \mathbb{J} \Theta_{EE}^n \cdot \Theta_{EE}^n = (1 + \Delta t^2) |\Theta_{EE}^n|^2\)

而对于隐式欧拉方案 [1.12]，我们有

\((\mathbb{I} - \Delta t \mathbb{J}) \Theta_{EI}^{n+1} = \Theta_{EI}^n\)

且

\(|(\mathbb{I} - \Delta t \mathbb{J}) \Theta_{EI}^{n+1}|^2 = |\Theta_{EI}^{n+1}|^2 + \Delta t^2 |\mathbb{J} \Theta_{EI}^{n+1}|^2 - 2 \Delta t \mathbb{J} \Theta_{EI}^{n+1} \cdot \Theta_{EI}^{n+1} = (1 + \Delta t^2) |\Theta_{EI}^{n+1}|^2 = |\Theta_{EI}^n|^2.\)

因此，显式欧拉方案使能量增加；它在能量上不稳定，而隐式欧拉方案耗散能量，因此它在能量上是稳定的。对于两种情况，这有些不尽如人意，因为在连续问题中能量是守恒的。克兰克-尼科尔森方案

\((\mathbb{I} - \frac{\Delta t}{2} \mathbb{J}) \Theta_{CN}^{n+1} = (\mathbb{I} + \frac{\Delta t}{2} \mathbb{J}) \Theta_{CN}^n\)

满足该准则：它保持能量，因为 \( |\Theta_{CN}^{n+1}|^2 = |\Theta_{CN}^n|^2 \)，且与隐式欧拉方案具有相同的数值成本。

这场讨论使我们能够有效地理解不同方案的行为和性质，即使对于线性问题，其价值是有限的，因为如前所述，精确解是众所周知的。带着这些评论，我们可以回到非线性问题。为了构建性能良好的方案，



我们将力求保存，或近似，命题 1.5 中描述的连续问题的能量守恒和几何性质。我们写

```
\( q^{n+1} = q^n + \Delta t \nabla_p H(q^{n+1}, p^n). \)
```

```
\( p^{n+1} = p^n - \Delta t \nabla_q H(q^{n+1}, p^n). \)
```

该方案为一致阶 1。它具有隐式性质，并且通常需要求助于不动点方法。然而，在几种实际情况下，如单摆问题，我们简单地有 \( H(q, p) = h(q) + \Phi(p) \)。在这种情况下，该方案以显式形式写出，因为我们有

```
\( q^{n+1} = q^n + \Delta t \nabla_p h(p^n), \)
```

它更新 \( q^{n+1} \)，因此

```
\( p^{n+1} = p^n - \Delta t \nabla_q \Phi(q^{n+1}). \)
```

对于线性单摆，这给出

```
\( \theta^{n+1} = \theta^n + \Delta t \xi^n, \quad \xi^{n+1} = \xi^n - \Delta t \theta^{n+1}, \)
```

对于非线性单摆，

```
\( \theta^{n+1} = \theta^n + \Delta t \xi^n, \quad \xi^{n+1} = \xi^n - \Delta t \sin(\theta^{n+1}). \)
```

（回顾，时间尺度已被修改，以将 \( g/\ell \) 替换为 1）。该方案并不精确保存哈密顿量 \( H \)。然而，对于由以下定义的近似哈密顿量

```
\( \widetilde{H}(q, p) = H(q, p) + \frac{\Delta t}{2} \nabla_p H(q, p) \cdot \nabla_q H(q, p) \)
```

我们设法证明，借助有些繁琐的泰勒展开，\(^{11}\) \( \widetilde{H}(q^{n+1}, p^{n+1}) = \widetilde{H}(q^n, p^n) + \mathcal{O}(\Delta t^3) \)。因此，最终，

```
\( |\widetilde{H}(q^n, p^n) - \widetilde{H}(q^0, p^0)| \le C \Delta t^2. \)
```

在线性单摆的情况下，这个近似哈密顿量 \( \widetilde{H} \) 实际上是精确保存的。确实，该方案以如下形式写出

```
\( \begin{pmatrix} 1 & 0 \\ \Delta t & 1 \end{pmatrix} \Theta^{n+1} = \begin{pmatrix} 1 & \Delta t \\ 0 & 1 \end{pmatrix} \Theta^n \quad [1.35] \)
```

或者，展开 \(\xi^{n+1} = \xi^n - \Delta t(\theta^n + \Delta t\xi^n) = (1 - \Delta t^2)\xi^n - \Delta t\theta^n\)，

```
\(\Theta^{n+1} = S\Theta^n, \quad S = \begin{pmatrix} 1 & \Delta t \\ -\Delta t & 1 - \Delta t^2 \end{pmatrix}.\) [1.36]
```

一个有趣的事实是矩阵 S 满足 \(S^T J S = J\)：我们说它是一个辛矩阵，并且方案 (1.36) 是辛的。此外，利用 [1.35]，我们计算

```
\(\begin{pmatrix} 1 & 0 \\ \Delta t & 1 \end{pmatrix} \Theta^{n+1} \cdot \Theta^{n+1} = \begin{pmatrix} 1 & \Delta t \\ 0 & 1 \end{pmatrix} \Theta^n \cdot \Theta^{n+1} = \Theta^n \cdot \begin{pmatrix} 1 & 0 \\ \Delta t & 1 \end{pmatrix} \Theta^{n+1} = \Theta^n \cdot \begin{pmatrix} 1 & \Delta t \\ 0 & 1 \end{pmatrix} \Theta^n\)
\(= \Theta^n \cdot \begin{pmatrix} 1 & \Delta t \\ 0 & 1 \end{pmatrix} \Theta^n = \begin{pmatrix} 1 & \Delta t \\ \Delta t & 1 \end{pmatrix} \Theta^n \cdot \Theta^n\)
\(= |\theta^n|^2 + |\xi^n|^2 + \Delta t \theta^n \xi^n = \bar{H}(\theta^n, \xi^n)\)
\(= |\theta^{n+1}|^2 + |\xi^{n+1}|^2 + \Delta t \theta^{n+1} \xi^{n+1} = \bar{H}(\theta^{n+1}, \xi^{n+1}).\)
```

因此，哈密顿系统数值方案的分析依赖于对辛矩阵性质的充分理解。

### 1.3.2. 辛矩阵；辛方案

我们首先介绍反对称双线性形式和矩阵。

### 定义 1.7.- 设 \(f : \mathbb{C}^N \times \mathbb{C}^N \rightarrow \mathbb{C}\) 为一个双线性形式。我们说

- \(f\) 是 *交错的* 如果对所有 \(x \in \mathbb{C}^N\)，\(f(x, x) = 0\)；
- \(f\) 是 *反对称的* 如果对所有 \(x, y \in \mathbb{C}^N\)，\(f(x, y) = -f(y, x)\)；
- 反对称形式 \(f\) 是 *非退化的* 如果对于所有 \(x \in \mathbb{C}^N \setminus \{0\}\)，集合 \(\{y \in \mathbb{C}^N, f(x, y) = 0\}\) 不是整个 \(\mathbb{C}^N\)。

### 引理 1.12.- 交错形式是反对称的。

### 证明.- 我们计算 \(f(x+y, x+y) = 0 = f(x, x) + f(y, y) + f(x, y) + f(y, x) = 0 + f(x, y) + f(y, x) = 0.\)

### 命题 1.7.- 设 \(A \in \mathcal{M}_N(\mathbb{C})\) 为一个反对称矩阵：\(A^T = -A\)。我们可以将其与交错形式关联

```
\(f(x, y) = \sum_{j,k=1}^N A_{j,k} x_k y_j.\)
```

反之，给定一个交错形式和一组基 $(a_1, ..., a_N)$，我们将它们与一个反对称矩阵 $A \in M_N(\mathbb{C})$ 关联，该矩阵在该基中表示该形式，关系为

$A_{j,k} = f(a_j, a_k).$

当相关形式 $f$ 非退化时，我们说矩阵 $A$ 是非退化的，这等价于说 0 不是 $A$ 的特征值。

如果 $(b_1, ..., b_N)$ 是 $\mathbb{C}^N$ 的另一组基，且 $B$ 是在该基中与 $f$ 关联的矩阵，那么存在一个可逆矩阵 $P$，使得 $B = PAP^T$。

### 证明.- 设 $P$ 为基变换矩阵，使得 $b_j = \sum_{k=1}^N P_{j,k} a_k$。一个向量 $x \in \mathbb{C}^N$ 表示为

$x = \sum_{k=1}^N \alpha_k a_k = \sum_{j=1}^N \beta_j b_j = \sum_{k,j=1}^N \beta_j P_{j,k} a_k.$

因此我们有 $\alpha_k = \sum_{j=1}^N P_{j,k} \beta_j$。所以

$f(x, x') = \sum_{j,k=1}^N A_{j,k} \alpha_k \alpha'_j = \sum_{j,k,\ell,m=1}^N A_{j,k} P_{k,\ell} \beta_\ell P_{m,j} \beta'_m = \sum_{\ell,m=1}^N B_{m,\ell} \beta_\ell \beta'_m.$

我们推断出

$B_{m,\ell} = \sum_{j,k=1}^N A_{j,k} P_{k,\ell} P_{m,j}$

也就是说，$B = PAP^T$。

### 引理 1.13.- 设 $A \in M_N(\mathbb{C})$ 为一个反对称矩阵。

- i) 如果 $N = 2p + 1$ 是奇数，则 $\det(A) = 0$；
- ii) 如果 $N = 2p$ 是偶数且 $A$ 的系数为实数，则 $\det(A) \ge 0$，并且当 $A$ 非退化时 $\det(A) > 0$；
- iii) 如果 $N = 2p$ 是偶数，则 $\det(A) \ge 0$ 写作 $A$ 系数中次数为 $p = N/2$ 的齐次多项式的平方，即 $A$ 的 Pfaffian。

### 证明.- 如果 A 是反对称的，则有 det(A) = det(A^T) = det(-A) = (-1)^N det(A)。当 N 为奇数时，该关系意味着 det(A) = 0。当 N = 2p 且 A 为实数时，其特征值是纯虚数且两两共轭。由于 \lambda \lambda = |\lambda|^2 \ge 0，我们得到 det(A) = \prod_{\lambda \in \sigma(A)} \lambda \ge 0。如果 A 非退化，则 0 不在其谱中，因此 det(A) > 0。显然，这里的微妙之处在于推广该陈述并证明 iii)。这将涉及展示一些中间结果。

### 引理 1.14.- 设 A \in M_{2p}(C) 为一个反对称矩阵。如果 A 可逆，则存在一个可逆矩阵 P，使得

![](img/37e215dcb7e89ca3a6f4fef860ad1174_127_0.png)

更一般地，如果 A \in M_N(C) 是秩为 2p 的反对称矩阵，则存在一个可逆矩阵 P，使得

![](img/37e215dcb7e89ca3a6f4fef860ad1174_127_1.png)

其中非零块的集合构成一个大小为 2p x 2p 的子矩阵。

### 证明.- 如果 A 正好为零，则结果显然成立。因此我们假设 A \neq 0 并考虑在 R^N x R^N 上的相关交错形式。我们将看到，通过基变换，我们可以使用矩阵 J 来表示 f。形式 f 不是恒等于零，因此存在 v, w \in R^N，使得 f(v, w) \neq 0。我们可以选择这些向量，使得 \(f(v, w) = -f(w, v) = 1\)。设 \(x = \alpha v + \beta w\)，其中 \(\alpha, \beta \in \mathbb{C}\)。我们得到

\(f(x, v) = f(\alpha v + \beta w, v) = \beta f(w, v) = -\beta,\)

\(f(x, w) = f(\alpha v + \beta w, w) = \alpha f(v, w) = \alpha.\)

特别是，我们推断出 \(\{v, w\}\) 是线性无关的：如果 \(x = \alpha v + \beta w = 0\)，则 \(f(x, v) = f(0, v) = 0 = f(0, w) = f(x, w) = \alpha = \beta\)。

我们写 \(E_1 = \text{Span}\{v, w\}\) 和 \(Y_1 = \{y \in \mathbb{C}^N, f(y, x) = 0 \forall x \in E_1\}\)。相对于基 \((v, w)\)，限制 \(f|_{E_1 \times E_1}\) 与矩阵关联

\(\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}.\)

我们将证明 \(E_1 \oplus Y_1 = \mathbb{C}^N\)。设 \(y \in E_1 \cap Y_1\)。一方面，由于 \(y \in Y_1\)，我们有 \(f(y, v) = f(y, w) = 0\)；另一方面，由于 \(y \in E_1\)，\(y = f(x, w)v - f(x, v)w\)。我们得出 \(y = 0\)，所以 \(E_1 \cap Y_1 = \{0\}\)。设 \(u \in \mathbb{C}^N\)。我们写 \(x = f(u, w)v - f(u, v)w \in E_1\) 并令 \(y = u - x\)。注意 \(f(y, w) = f(u, w) - f(x, w) = f(u, w) - f(u, w)f(v, w) = f(u, w) - f(u, w) = 0\) 且 \(f(y, v) = f(u, v) - f(x, v) = f(u, v) + f(u, w)f(w, v) = f(u, v) - f(u, w) = 0\)，也就是说，\(y \in Y_1\)。这证明了 \(\mathbb{C}^N\) 中的任何向量都可以唯一地分解为 \(E_1\) 中的一个元素与 \(Y_1\) 中的一个元素之和。设 \((y_1, \dots, y_{N-2})\) 为 \(Y_1\) 的一组基。交错形式 \(f\) 可以在基 \((v, w, y_1, \dots, y_{N-2})\) 中用矩阵表示

\(\begin{pmatrix} 0 & 1 & 0 & \dots & 0 \\ -1 & 0 & 0 & \dots & 0 \\ 0 & 0 & & & \\ & & \ddots & & A_1 \\ & & & & \end{pmatrix}\)

其中 \(A_1\) 是 \(\mathcal{M}_{N-2}(\mathbb{C})\) 中的一个反对称矩阵。我们区分两种情况。要么 \(A_1 = 0\) 且证明结束，要么 \(A_1 \neq 0\) 表示在维度为 \(N-2\) 的空间上的交错双线性形式 \(f_1 |_{Y_1 \times Y_1}\)，我们可以对其有意义地重复这些论证。

如果 \(A\) 的秩为 \(N = 2p\)，则 \(A\) 可逆，\(A_1\) 也是。该构造可以重复 \(p\) 次，并允许我们分解 \(\mathbb{C}^N = E_1 \oplus E_2 \oplus \dots \oplus E_p\)，其中



$E_k = \text{Span}\{v_k, w_k\}, f(v_k, w_k) = -f(w_k, v_k) = 1$. 在基 $(v_1, w_1, \dots, v_p, w_p)$ 下，$f$ 对应的矩阵确实是

\(\begin{pmatrix} 1 & 0 \\ 0 & -1 \\ & & 0 & 1 \\ & & -1 & 0 \\ & & & & \ddots \\ & & & & & 0 & 1 \\ & & & & & -1 & 0 \end{pmatrix} .\)

若 $\text{rank}(A) = 2p < N$，则构造在 $p$ 步后停止，并给出形式为 $\mathbb{C}^N = E_1 \oplus \dots \oplus E_p \oplus \tilde{Y}$ 的分解，其中 $E_k = \text{Span}\{v_k, w_k\}$，$f(v_k, w_k) = -f(w_k, v_k) = 1$ 且 $f|_{\tilde{Y} \times \tilde{Y}} = 0$。因此，我们构造 $\mathbb{C}^N$ 的一个基，使得 $f$ 用矩阵表示为

\(\begin{pmatrix} J & 0 & \cdots & 0 \\ 0 & & & \\ \vdots & & \ddots & \\ 0 & & & 0 \\ & & & J \\ \hline & & 0 & \\ & & & 0 \end{pmatrix} , \quad J = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix} .\)

需要注意的是，$P$ 不一定是正交矩阵：一般来说，$P^{-1} \neq P^t$。$\square$

设 $A \in \mathcal{M}_{2p}(\mathbb{C})$ 为反对称可逆矩阵。令 $\mathscr{J}$ 表示 $\mathcal{M}_{2p}(\mathbb{C})$ 中的矩阵，其对角块由矩阵 $J$ 定义。我们写 $A = P^t \mathscr{J} P$。由此可得 $\det(A) = (\det(P))^2 \det(\mathscr{J}) = (\det(P))^2$。因此，$A$ 的行列式可以写成关于 $A$ 的系数的一个函数的平方，该函数即为基变换矩阵 $P$ 的行列式。我们将看到，该函数关于矩阵 $A$ 的系数是多项式的。

为了证明这一性质，我们从略有不同的角度重新审视这一证明。令 $\mathscr{A} = \{a_{i,j}, j > i\}$ 表示确定矩阵 $A$ 的 $N(N-1)/2$ 个系数的集合（因为 $A$ 是反对称的）。行列式 $\det(A)$ 是 $\mathscr{A}$ 元素上的整系数多项式：$\det(A) \in \mathbb{Z}[\mathscr{A}]$。因此，我们可以将矩阵 $A$ 解释为在域 $K$ 上的系数矩阵，其中 $K$ 是有理系数的有理分式域，其不定元由 $\mathscr{A}$ 的元素给出。由此得到的矩阵 $P$ 是 $\mathrm{GL}(K)$ 的一个元素；其系数是 $K$ 的元素。行列式 $\det(P)$ 是一个有理分式 $p/q$，其中 $p$ 和 $q$ 是 $\mathscr{A}$ 元素上的有理系数多项式。最后，我们将使用以下陈述。

## 引理 1.15.- 设 $K$ 为一个域。设 $m$ 为 $K$ 上的一个多项式，使得 $m$ 可以写成有理函数 $r$ 的平方。那么，$r$ 实际上是一个多项式。

### 证明.- 我们首先研究一元多项式和有理分式。该证明的灵感来源于算术中高斯引理的证明。我们写 $r(t) = p(t)/q(t)$，其中 $p$ 和 $q$ 没有公共根，且 $q$ 是首一多项式。然后，贝祖定理（参见 [ARN 87, Th. VII.2.4] 或 [PER 96, Th. 32.5 & Cor. 3.26]）保证存在两个多项式 $u$ 和 $v$，使得 $p(t)u(t) + q(t)v(t) = 1$。由此可得 $p(t) = u(t)(p(t))^2 + v(t)q(t)p(t) = u(t)m(q(t))^2 + v(t)p(t)q(t) = q(t)(u(t)m(q(t)) + v(t)p(t))$，这证明了 $q$ 整除 $p$。由于 $p$ 和 $q$ 没有公共根，故 $q(t) = 1$，因此 $r = p$ 是一个多项式。

鉴于一元情况下的这一结果，我们将其推广到 $M > 1$ 个变量的情况。确实，考虑固定变量 $m_j$（$j \neq i$），我们将此推理应用于函数 $\varphi_i : \mu \mapsto r(m_1, \dots, m_{i-1}, \mu, m_{i+1}, \dots, m_M)$：它是变量 $\mu$ 上的一个多项式。特别是，存在一个整数 $N_i$，使得 $d^{N_i}/d\mu^{N_i} \varphi_i = 0 = \partial^{N_i}/\partial m^{N_i} r = 0$。该结论对所有 $i \in \{1, \dots, M\}$ 都成立。我们推断，$r$ 是 $M$ 个变量 $m_1, \dots, m_M$ 上的一个多项式。

## 定理 1.15.- 设 $N = 2p$ 为偶整数。对于任何反对称矩阵 $A \in \mathrm{M}_N(\mathbb{C})$，存在一个唯一的整系数多项式 $\mathrm{Pf}$，使得 $\det(A) = (\mathrm{Pf}(A))^2$ 且在 $A = J$ 时有 $\mathrm{Pf}(J) = 1$。此外，对于任何矩阵 $M \in \mathrm{M}_N(\mathbb{C})$，有 $\mathrm{Pf}(M^T A M) = \mathrm{Pf}(A) \det(M)$。

### 证明.- 若 $A$ 是反对称的，则对于任何矩阵 $M \in \mathrm{M}_N(\mathbb{C})$，矩阵 $M^T A M$ 也是反对称的，因为 $(M^T A M)^T = M^T A^T M^T = -M^T A M$。因此，我们可以计算 $M^T A M$ 的 Pfaffian 以得到 $\det(M^T A M) = (\det(M))^2 \det(A) = (\det(M))^2 (\mathrm{Pf}(A))^2 = (\mathrm{Pf}(M^T A M))^2$。由此可得 $\mathrm{Pf}(M^T A M) = \pm \det(M) \mathrm{Pf}(A)$。特别是，该关系对 $M = I$ 成立，从而得到 $\mathrm{Pf}(M^T A M) = +\det(M) \mathrm{Pf}(A)$。

## 定义 1.8.- 我们称实矩阵 $S \in \mathrm{M}_{2n}$ 为辛矩阵，如果它满足

$$
S^\mathsf{T} J S = J. \tag{1.37}
$$

## 命题 1.8.- 辛矩阵的行列式等于 1。

这源于定义：辛矩阵 \( S \) 满足 \( \det(S^\mathsf{T} J S) = \det(J) = \det(J) [\det(S)]^2 \)，故 \( [\det(S)]^2 = 1 \)。这意味着 \( S \) 是可逆的。还需证明行列式不能为负。有几种方法可选，同样有趣。我们可以提供一个基于 Pfaffian 的论证。确实，我们有 \( \text{Pf}(S^\mathsf{T} J S) = +\det(S) \text{Pf}(J) = \det(S) = \text{Pf}(J) = 1 \)。另一种方法涉及分析辛矩阵的谱性质。

## 引理 1.16.– 设 \( S \) 为辛矩阵。则，

- i) \( S^\mathsf{T} \) 也是辛矩阵；
- ii) \( S \) 与 \( S^{-1} = -J S^\mathsf{T} J \) 相似。

### 证明.– 我们对关系 [1.37] 求逆

$$
J^{-1} = -J = (S^\mathsf{T} J S)^{-1} = S^{-1} J^{-1} (S^{-1})^\mathsf{T} = -S^{-1} J (S^{-1})^\mathsf{T}.
$$

由此可得

$$
S J S^\mathsf{T} = S (S^{-1} J (S^{-1})^\mathsf{T}) S^\mathsf{T} = J,
$$

这证明了 \( S^\mathsf{T} \) 是辛矩阵。然而，我们还有

$$
S^{-1} = J^{-1} J S^{-1} = J^{-1} (S^\mathsf{T} J S) S^{-1} = J^{-1} S^\mathsf{T} J.
$$

因此 \( S^{-1} \) 与 \( S^\mathsf{T} \) 相似。以下一般性陈述使我们能够得出结论 ii)。

## 引理 1.17.– 设 \( M \in \mathcal{M}_N(\mathbb{C}) \)。则 \( M \) 与 \( M^\mathsf{T} \) 相似：存在可逆矩阵 \( P \in \mathcal{M}_N(\mathbb{C}) \)，使得 \( M = P M^\mathsf{T} P^{-1} \)。该结果对 \( M \in \mathcal{M}_N(\mathbb{R}) \) 也成立，此时基变换矩阵 \( P \) 具有实系数。

### 证明.– 证明使用若尔当标准形：对于 $M \in \mathcal{M}_N(\mathbb{C})$，存在可逆矩阵 $Q \in \mathcal{M}_N(\mathbb{C})$，使得 $M = Q \mathcal{J}_M Q^{-1}$，其中 $Q$ 以块形式写出

![](img/37e215dcb7e89ca3a6f4fef860ad1174_131_0.png)

其中 $\mathcal{J}_k$ 的形式为

$$
\mathcal{J}_k = \begin{pmatrix} \lambda & 1 & 0 & \cdots & 0 \\ 0 & \lambda & 1 & \cdots & 0 \\ \vdots & \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & 0 & \cdots & \lambda \end{pmatrix}
$$

且 $\lambda$ 是 $M$ 的一个特征值。

转置运算相当于乘以矩阵

$$
\mathbf{T} = \begin{pmatrix} 0 & \cdots & 0 & 1 \\ \vdots & \iddots & \iddots & 0 \\ 0 & \iddots & \iddots & \vdots \\ 1 & 0 & \cdots & 0 \end{pmatrix}
$$

也就是说，$M^\intercal = \mathbf{T} M \mathbf{T}$。注意 $\mathbf{T}^{-1} = \mathbf{T}$。因此，$M^\intercal = (Q^{-1})^\intercal \mathscr{J}_M^\intercal Q^\intercal = (Q^{-1})^\intercal \mathscr{T} \mathscr{M} T Q = (Q^{-1})^\intercal \mathbf{T} Q^{-1} M Q \mathbf{T} Q^\intercal$。我们写 $P = Q \mathbf{T} Q^\intercal$，从而得到 $M^\intercal = P^{-1} M P$。

该结果适用于矩阵 $M$ 具有实系数的情况，但得到的矩阵 $P$ 可能具有复系数。我们仍可对 $P$ 进行变换，以构造一个实值基变换矩阵。确实，设 $A$ 和 $B$ 为两个实矩阵，使得 $A = PBP^{-1}$，其中 $P \in \mathcal{M}_n(\mathbb{C})$。我们分解 $P = P_R + iP_I$，其中 $P_R$ 和 $P_I$ 具有实系数。我们有 $AP = PB$。因此，通过分解实部和虚部，$AP_R = P_RB$ 且 $AP_I = BP_I$。我们寻求构造一个新的基变换矩阵 $P$ 作为 $P_I$ 和 $P_R$ 的线性组合。我们引入函数 $f : z \in \mathbb{C} \mapsto f(z) = \det(P_R + zP_I)$。该函数是一个实系数多项式，且不恒等于零，因为 $f(i) = \det(P) \neq 0$。存在一个实数 $t$，使得 $f(t) \neq 0$。我们写 $P = P_R + tP_I$。这个具有实系数的矩阵是可逆的且满足 $AP = PB$。

注.– 请注意，具有相同特征多项式和相同最小多项式的两个矩阵不一定相似。确实，对于维度为



当 n 大于 3 时，可以找到若尔当标准形不同的矩阵。例如，

$$
A = \begin{pmatrix} \lambda & 1 & 0 & 0 \\ 0 & \lambda & 0 & 0 \\ 0 & 0 & \lambda & 1 \\ 0 & 0 & 0 & \lambda \end{pmatrix} \quad \text{and} \quad B = \begin{pmatrix} \lambda & 0 & 0 & 0 \\ 0 & \lambda & 0 & 0 \\ 0 & 0 & \lambda & 1 \\ 0 & 0 & 0 & \lambda \end{pmatrix}.
$$

对于上述两个矩阵，特征多项式为 \((X - \lambda)^4\)，最小多项式为 \((X - \lambda)^2\)。然而，\(\dim(A - \lambda I) = 2\) 且 \(\dim(B - \lambda I) = 3\)。通过寻找判断两个矩阵是否相似的准则，可以引入相似不变量的概念（参见 [SER 01] 中的第 6.3 节）。

### LEMMA 1.18.- 设 \(S\) 为辛矩阵，\(\lambda\) 为 \(S\) 的一个特征值。则 \(\bar{\lambda}\)、\(1/\lambda\) 和 \(1/\bar{\lambda}\) 也是 \(S\) 的特征值。

### PROOF.- 我们已经知道辛矩阵是可逆的，因此 \(\lambda \neq 0\)。矩阵 \(S\) 是实矩阵，因此其复特征值成对共轭。\(S^{-1}\) 的特征值形式为 \(1/\lambda\)，其中 \(\lambda\) 是 \(S\) 的特征值。现在，\(S\) 与 \(S^{-1}\) 相似，因此它们具有相同的特征多项式，而 \(1/\lambda\) 作为 \(S^{-1}\) 的特征值，也是 \(S\) 的特征值。

### COROLLARY 1.9.- 设 \(P_S\) 为辛矩阵 \(S \in M_{2d}(\mathbb{R})\) 的特征多项式。因此，对于所有 \(\lambda \in \mathbb{C} \setminus \{0\}\)，有

\(\det(S) P_S(\lambda) = (\lambda)^{2d} P_S(1/\lambda).\)

### PROOF.- 我们考虑 \(S\) 和 \(S^{-1}\) 具有相同的特征多项式：

$$
\begin{aligned}
P_S(\lambda) &= \det(S - \lambda I) = \det(S^{-1} - \lambda I) = \det(S^{-1} - \lambda S^{-1} S) \\
&= \det(S^{-1}) \det(\mathbb{I} - \lambda S) \\
&= \frac{1}{\det(S)} \det\left(\lambda \left(\frac{1}{\lambda} \mathbb{I} - S\right)\right) = \frac{1}{\det(S)} \lambda^{2d} \det\left(\frac{1}{\lambda} \mathbb{I} - S\right) \\
&= \frac{1}{\det(S)} \lambda^{2d} P_S(1/\lambda).
\end{aligned}
$$

为进行分析，我们引入以下向量子空间：对于 \(S\) 的特征值 \(\lambda\) 和 \(k \in \mathbb{N} \setminus \{0\}\)，定义

\(N_k(\lambda) = \text{Ker}(S - \lambda I)^k,\)

它们正是 \(S\) 的广义特征子空间。特别是，\(N_k(\lambda) \subset N_{k+1}(\lambda)\) 且存在 \(k_\lambda \in \mathbb{N} \setminus \{0\}\)（即特征值 \(\lambda\) 的代数重数），使得 \(N(\lambda) = \bigcup_k N_k(\lambda) = N_{k_\lambda}(\lambda)\)。对于 \(S\) 的任意特征值 \(\lambda\)，\(1/\lambda\) 是 \(S^{-1}\) 的特征值，我们记 \(\tilde{N}_k(\lambda) = \text{Ker}(S^{-1} - \frac{1}{\lambda}I)^k\) 以及 \(\tilde{N}(\lambda) = \bigcup_k \tilde{N}_k(\lambda)\)。最后，我们记

\(f(x, y) = \mathbb{J}x \cdot y = \sum_{k, l} \mathbb{J}_{k,l} x_k y_l\).

### LEMMA 1.19.- 对于 \(S\) 的所有特征值 \(\lambda\) 和 \(\mu\)，只要 \(\mu \neq 1/\lambda\)，就有 \(f(N_1(\lambda), N_1(\mu)) = 0\)。

### PROOF.- 设 \(x \in N_1(\lambda)\) 且 \(y \in N_1(\mu)\)：\(Sx = \lambda x\) 且 \(Sy = \mu y\)。因此也有 \(S^{-1}x = \frac{1}{\lambda}x\)。考虑到 \(S\) 是辛矩阵，双线性型 \(f\) 的计算得出

\(\mu f(x, y) = f(x, \mu y) = f(x, Sy) = S^T \mathbb{J} x \cdot y = S^T \mathbb{J} \frac{Sx}{\lambda} \cdot y = \frac{1}{\lambda} \mathbb{J} x \cdot y = \frac{1}{\lambda} f(x, y)\)。

换句话说，\((\mu - \frac{1}{\lambda}) f(x, y) = 0\)。由于 \(\mu \neq \frac{1}{\lambda}\)，可得 \(f(x, y) = 0\)。\(\square\)

### LEMMA 1.20.- 对于 \(S\) 的每个特征值 \(\lambda\) 和 \(k \in \mathbb{N} \setminus \{0\}\)，有 \(N_k(\lambda) = \tilde{N}_k(\lambda)\)。

### PROOF.- 如果 \(x\) 是 \(S\) 对应特征值 \(\lambda\) 的特征向量，则 \(Sx = \lambda x\) 也推出 \(S^{-1}x = \frac{1}{\lambda}x\)。我们推断 \(N_1(\lambda) \subset \tilde{N}_1(\lambda)\)。然而，\(S\) 和 \(S^{-1}\) 的角色是对称的。因此，我们也将证明相反的包含关系。我们得出 \(N_1(\lambda) = \tilde{N}_1(\lambda)\)。

假设该结果对整数 \(k\) 成立。我们考虑 \(x \in N_{k+1}(\lambda)\)，使得 \((S - \lambda \text{I})^{k+1} x = (S - \lambda \text{I})^k (S - \lambda \text{I})x = 0\)，这表明 \((S - \lambda \text{I})x \in N_k(\lambda)\)。因此，等式 \(N_k(\lambda) = \tilde{N}_k(\lambda)\) 推出 \((S^{-1} - \frac{1}{\lambda} \text{I})^k (S - \lambda \text{I})x = 0 = (S - \lambda \text{I})(S^{-1} - \frac{1}{\lambda} \text{I})^k x\)。故我们有 \((S^{-1} - \frac{1}{\lambda} \text{I})^{k+1} x \in N_1(\lambda) = \tilde{N}_1(\lambda)\)，也就是说，\((S^{-1} - \frac{1}{\lambda} \text{I})^k (S^{-1} - \frac{1}{\lambda} \text{I})x = 0 = (S^{-1} - \frac{1}{\lambda} \text{I})^{k+1} x\)。我们已证明 \(N_{k+1}(\lambda) \subset \tilde{N}_{k+1}(\lambda)\)。通过指出 \(S\) 和 \(S^{-1}\) 的角色是对称的，我们表明这些集合相等。\(\square\)

### COROLLARY 1.10.- 对于 \(S\) 的所有特征值 \(\lambda\) 和 \(\mu\)，只要 \(\mu \neq 1/\lambda\)，就有 \(f(N(\lambda), N(\mu)) = 0\)。

### PROOF.- 我们将通过归纳法证明此结果。引理 1.19 给出了 \(k=1\) 时的恒等式 \(f(N_k(\lambda), N_k(\mu)) = 0\)。接下来假设 \(f(N_k(\lambda), N_k(\mu)) = 0\)，并证明该性质的遗传性。考虑 \(x \in N_{k+1}(\lambda)\) 和 \(y \in N_k(\mu)\)：\((S - \lambda \mathbb{I})^{k+1} x = 0 = (S - \mu \mathbb{I})^k y\)。我们有

\(\begin{aligned} f(x, (S - \mu \mathbb{I})^k y) &= 0 = f\left(x, \left(S - \frac{1}{\lambda} \mathbb{I} + \left(\frac{1}{\lambda} - \mu\right) \mathbb{I}\right) y\right) \\ &= \sum_{j=0}^k C_k^j \left(\frac{1}{\lambda} - \mu\right)^{k-j} f\left(x, \left(S - \frac{1}{\lambda} \mathbb{I}\right)^j y\right). \end{aligned}\)

现在，利用关系 \(S^T \mathbb{J} = \mathbb{J} S^{-1}\)，我们证明

\(\begin{aligned} f(x, (S - \frac{1}{\lambda} \mathbb{I})^j y) &= \mathbb{J} x \cdot (S - \frac{1}{\lambda} \mathbb{I})^j y = (S^T - \frac{1}{\lambda} \mathbb{I})^j \mathbb{J} x \cdot y \\ &= \mathbb{J} ((S^{-1} - \frac{1}{\lambda} \mathbb{I})^j x) \cdot y = f((S^{-1} - \frac{1}{\lambda} \mathbb{I})^j x, y). \end{aligned}\)

因此，我们得到

\(f(x, (S - \mu \mathbb{I})^k y) = 0 = \sum_{j=0}^k C_k^j \left(\frac{1}{\lambda} - \mu\right)^{k-j} f\left(\left(S^{-1} - \frac{1}{\lambda} \mathbb{I}\right)^j x, y\right).\)

然而，利用引理 1.20，\(x \in N_{k+1}(\lambda) = \tilde{N}_{k+1}(\lambda)\) 蕴含

\((S^{-1} - \frac{1}{\lambda} \mathbb{I})^{k+1-j} (S^{-1} - \frac{1}{\lambda} \mathbb{I})^j x = 0.\)

因此，对于所有 \(j \in \{1, ..., k\}\)，有 \((S^{-1} - \frac{1}{\lambda} \mathbb{I})^j x \in \tilde{N}_{k+1-j}(\lambda) \subset N_k(\lambda) = \tilde{N}_k(\lambda)\)。利用递推假设，我们得到

\(f(x, (S - \mu \mathbb{I})^k y) = 0 = \left(\frac{1}{\lambda} - \mu\right)^k f(x, y).\)

由于 \(\mu \neq 1/\lambda\)，我们得出 \(f(x, y) = 0\)，更一般地，\(f(N_{k+1}(\lambda), N_k(\mu)) = 0\)。得到这个中间结果后，我们可以重复同样的论证，最终证明 \(f(N_{k+1}(\lambda), N_{k+1}(\mu)) = 0\)。

### COROLLARY 1.11.- 如果 \(\pm 1\) 是 \(S\) 的特征值，则 \(N(\pm 1)\) 的维数为偶数，且 \(\pm 1\) 的代数重数为偶数。

### PROOF.- 若尔当定理使得 \(\mathbb{R}^{2d}\) 可以分解为广义特征子空间的直和，其中我们区分 \(\lambda \neq \pm 1\) 时的空间 \(N(\lambda)\)、\(N(1/\lambda)\) 以及 \(N(\pm 1)\)。假设 \(\pm 1\) 是 \(S\) 的特征值。那么，限制 \(g = f|_{N(\pm 1) \times N(\pm 1)}\) 在 \(N(\pm 1)\) 上定义了一个交错双线性型。假设 \(g\) 是退化的：存在 \(N(\pm 1)\) 中的 \(x \neq 0\)，使得 \(f(x, N(\pm 1)) = 0\)。然而，这意味着 \(f\) 在 \(\mathbb{R}^{2d}\) 上是退化的，因为每个向量 \(y \in \mathbb{R}^{2d}\) 都可以写成 \(y_1 + y_+\) 的形式，其中 \(y_1 \in N(\pm 1)\) 且 \(y_+\) 属于其他广义特征子空间的和，这样，根据推论 1.11，\(f(x, y) = f(x, y_1 + y_+) = f(x, y_+) = 0\)。这一结论是荒谬的，因此 \(g\) 是 \(N(\pm 1)\) 上的一个非退化交错双线性型。其关联矩阵的行列式非零，这意味着 \(\dim(N(\pm 1))\) 是偶数。

最后，还需要确定 \(\det(S)\)，我们刚刚建立了 \(|\det(S)| = 1\)，它表示为 \(S\) 的特征值的乘积。如果 \(\lambda \in \mathbb{C} \setminus \pm 1\) 是一个特征值，则 \(\bar{\lambda}\) 也是一个特征值，且这些特征值的乘积 \(|\lambda|^2\) 严格为正。如果 \(\pm 1\) 是一个特征值，则其重数为偶数。我们得出 \(\det(S) > 0\)，因此 \(\det(S) = +1\)。

### NOTE.- \(S\) 与 \(S^{-1}\) 相似这一事实不足以得出关于特征值 \(\pm 1\) 重数奇偶性的结论，矩阵 \(\operatorname{diag}(1, -1)\) 的例子说明了这一点。

我们考虑一个哈密顿问题 [1.31]，试图用数值格式对其进行近似。线性摆的例子表明，显式欧拉格式

$$
q^{n+1} = q^n + \Delta t \nabla_p H(q^n, p^n), \quad p^{n+1} = p^n - \Delta t \nabla_q H(q^n, p^n)
$$

肯定不会具有正确的定性性质，尽管它是收敛的。隐式欧拉格式也是如此

$$
q^{n+1} = q^n + \Delta t \nabla_p H(q^{n+1}, p^{n+1}), \quad p^{n+1} = p^n - \Delta t \nabla_q H(q^{n+1}, p^{n+1})
$$

为此，我们面临求解非线性方程组逆问题的困难。为了构建性能更好的格式，我们将寻求在离散层面上复现连续问题的性质（参见命题 1.5）。因此，我们将数值格式写成抽象形式

$$
X = (p, q), \quad X^{n+1} = \Psi_{\Delta t}(X^n).
$$

我们令 \(\nabla_X \Psi_{\Delta t}\) 表示该映射的雅可比矩阵。如果 \(\nabla_X \Psi_{\Delta t}\) 是辛矩阵，则问题的辛结构得到保持；也就是说，如果它满足

$$
\nabla_X \Psi_{\Delta t}^T \mathbb{J} \nabla_X \Psi_{\Delta t} = \mathbb{J}.
$$

根据命题 1.8，在这种情况下，\(\det(\nabla_X \Psi_{\Delta t}) = 1\)。这样的格式称为辛格式。





摆问题中已经描述过的辛欧拉方案，采用如下一般形式

```
$q^{n+1} = q^n + \Delta t \nabla_p H(q^{n+1}, p^n)$, 
$p^{n+1} = p^n - \Delta t \nabla_q H(q^{n+1}, p^n)$.
```

我们已经看到，当 $H(q, p) = h(p) + \Phi(q)$ 时，该方案实际上是显式的。在一般情况下，对于固定的 $(q, p)$ 和 $\Delta t > 0$，我们可以应用隐函数定理 1.4 并定义 $(q^*, p^*) = \Psi_{\Delta t}(q, p)$，即以下方程的解

```
$q^* = q + \Delta t \nabla_p H(q^*, p), \quad p^* = p - \Delta t \nabla_q H(q^*, p)$.
```

对数据求导，得到以下关系式

```
$\nabla_q q^* = \mathbb{I} - \Delta t D^2_{pq} H \nabla_q q^*, \quad \nabla_p q^* = -\Delta t (D^2_{pp} H + D^2_{pq} H \nabla_p q^*)$, 
$\nabla_q p^* = \Delta t D^2_{qq} H \nabla_q q^*, \quad \nabla_p p^* = \mathbb{I} + \Delta t (D^2_{pq} H + D^2_{qq} H \nabla_q q^*)$,
```

我们将其重新整理为如下形式

```
$\nabla_q q^* = (\mathbb{I} + \Delta t D^2_{pq} H)^{-1} \quad \nabla_p q^* = -\Delta t ((\mathbb{I} + \Delta t D^2_{pq} H)^{-1} D^2_{pp} H$, 
$\nabla_q p^* = \Delta t D^2_{qq} H (\mathbb{I} + \Delta t D^2_{pq} H)^{-1}$, 
$\nabla_p p^* = \mathbb{I} + \Delta t D^2_{pq} H - \Delta t^2 D^2_{qq} H ((\mathbb{I} + \Delta t D^2_{pq} H)^{-1} D^2_{pp} H$.
```

然后我们计算

```
$\begin{pmatrix} \nabla_p p^* \\ \nabla_{q^*} p^* \end{pmatrix} \parallel \begin{pmatrix} \nabla_p p^* \\ \nabla_{q^*} p^* \end{pmatrix} = \begin{pmatrix} 0 & A \\ -A & 0 \end{pmatrix}$
```

其中 $A = \nabla_p p^* \nabla_q q^* - \nabla_q p^* \nabla_q p^*$。展开该表达式，我们可以验证 $A = \mathbb{I}$，从而证明该方案是辛的。

注。——辛欧拉方案的一致性阶为 1。存在一个相当简单的变体，可以达到二阶。即 Verlet 方案，其形式如下：给定 $q_n, p_n$，我们写出

```
$q^* = q^n + \frac{\Delta t}{2} \nabla_p H(q^*, p^n)$, 
$p^{n+1} = p^n - \frac{\Delta t}{2} (\nabla_q H(q^*, p^n) + \nabla_q H(q^*, p^{n+1}))$, 
$q^{n+1} = q^n + \frac{\Delta t}{2} \nabla_p H(q^*, p^{n+1})$.
```

在 \( H(q, p) = \frac{p^2}{2} + \Phi(q) \) 的情况下，通过仅使用变量 \( q \) 重写该方案，我们得到 \( q^{n+1} - 2q^n + q^{n-1} = -\frac{h^2}{2} \nabla_q \Phi(q^n) \)，这确实是二阶方程 \( \frac{d^2}{dt^2} q = -\nabla_q \Phi(q) \) 的自然离散化。

### 1.3.3. 开普勒问题

我们描述两个受引力作用的天体的演化，其中一个天体的质量远大于另一个，例如行星及其太阳。我们在 \(\mathbb{R}^3\) 中构建一个模型，太阳位于原点，\( t \mapsto q(t) \in \mathbb{R}^3 \) 表示行星在参考系中的位置，而 \( t \mapsto p(t) \in \mathbb{R}^3 \) 表示其速度。太阳对行星施加的引力沿行星-太阳方向，其强度与两者质量之积成正比，并源于一个与两者之间距离成反比的势。比例常数 \(\mathcal{G}\) 是引力常数。因此我们得到微分方程组

\(\frac{d}{dt}q = p, \quad m \frac{d}{dt}p = -m M \mathcal{G} \frac{q}{|q|^3}\)

其中 \( M \) 和 \( m \) 分别是重体和轻体的质量。这是一个与以下哈密顿量相关的哈密顿系统

\( H(q, p) = \frac{|p|^2}{2} - \frac{\mathcal{G} M}{|q|} \).

特别是，\( t \mapsto H(q(t), p(t)) \) 随时间守恒，且流是辛的：流的雅可比矩阵满足 \(\mathcal{J}^T \mathbb{J} \mathcal{J} = \mathbb{J}\)。为了分析轨迹，需要简要回顾初等几何。

#### 1.3.3.1. 圆锥曲线与向量积回顾

定义 1.9.— 在平面 \(\mathcal{P}\) 中，考虑一条直线 \(\mathcal{D}\) 和一个不在 \(\mathcal{D}\) 上的点 \( F \)。令 \( e > 0 \)。以 \(\mathcal{D}\) 为准线、\( F \) 为焦点、\( e \) 为离心率的圆锥曲线，是指平面 \(\mathcal{P}\) 上点 \( M \) 的集合，使得

\(\text{dist}(M, F) = e \text{ dist}(M, \mathcal{D})\).

对于 \( 0 \le e < 1 \)，得到的集合是一个*椭圆*（当 \( e = 0 \) 时为圆）；在此情况下，它是一条闭合且有界的曲线。对于 \( e > 1 \)，得到的集合是一个*双曲线*；对于 \( e = 1 \)，它是一个*抛物线*。

设 \( u, v, w \) 为 \(\mathbb{R}^3\) 中的三个向量。考虑集合 \(\mathcal{E} = \{x \in \mathbb{R}^3, x = r_1 u + r_2 v + r_3 w, 0 \le r_j \le 1\}\)。我们通过变量变换 \( x = (x_1, x_2, x_3) \in \mathcal{E} \mapsto (r_1, r_2, r_3) \in [0, 1]^3 \) 来计算 \(\mathcal{E}\) 的体积。在此情况下，变量变换是一个简单的基变换。令 \( P \) 表示其列分别给出 \( u, v, w \) 在标准基下坐标的矩阵。那么，变量变换由以下给出

```
\(\begin{pmatrix} x_1 \\ x_2 \\ x_3 \end{pmatrix} = P \begin{pmatrix} r_1 \\ r_2 \\ r_3 \end{pmatrix}\)
```

并且我们有（参见 [GOU 11, Theorem 4.8]）

```
\(\text{vol}(\mathcal{E}) = \int_{\mathcal{E}} \text{d}x_1 \text{d}x_2 \text{d}x_3 = \int_{[0,1]^3} |\det(P)| \text{d}r_1 \text{d}r_2 \text{d}r_3 = |\det(P)|.\)
```

我们写 \(\det(P) = \det(u, v, w)\)。对于固定的 \( u, v, w \mapsto \det(u, v, w) \) 是一个线性形式。因此，存在一个唯一的向量，记为 \( u \wedge v \) 并称为 \( u \) 和 \( v \) 的*向量积*，使得对于所有 \( w \in \mathbb{R}^3 \) 我们有

```
\(\det(u, v, w) = (u \wedge v) \cdot w.\)
```

特别是，我们有

```
\(\det(u, v, u \wedge v) = |u \wedge v|^2,\)
```

这因此对应于由向量 \( u, v \) 和 \( u \wedge v \) 给出的 \(\mathbb{R}^3\) 域的体积。令 \(\mathcal{A}\) 为由向量 \( u \) 和 \( v \) 确定的平面域的面积，即集合 \(\{r_1 u + r_2 v, 0 \le r_j \le 1\}\)。因此我们得到 \(\det(u, v, u \wedge v) = |u \wedge v|^2 = \mathcal{A}|u \wedge v|\)，最后

```
\(|u \wedge v| = \mathcal{A} = |u| |v| \sin(\theta)\)
```

其中 \(\theta\) 表示向量 \( u \) 和 \( v \) 所成的角。

因此，对于开普勒问题，由向量 \( q(t) \) 和 \( q(t + \Delta t) \) 定义的三角形面积为

```
\(\frac{1}{2} |q(t) \wedge q(t + \Delta t)| \simeq \frac{1}{2} |q(t) \wedge (q(t) + \frac{\text{d}}{\text{d}t}q(t)\Delta t)| = \frac{1}{2} |q(t) \wedge \frac{\text{d}}{\text{d}t}q(t)| \Delta t,\)
```

误差阶为 \(\mathcal{O}(\Delta t^2)\)。我们用黎曼和来评估向量 \( q(t) \) 当 \( t \) 穿过线段 \([t_0, t_1]\) 时所扫过的面积

```
\(\text{Area} = \lim_{N \to \infty} \left\{ \frac{t_1 - t_0}{N} \sum_{k=0}^{N-1} \frac{1}{2} |(q(t_0 + k \frac{t_1 - t_0}{N}) \wedge \frac{\text{d}}{\text{d}t}q(t_0 + k \frac{t_1 - t_0}{N})| + \mathcal{O}\left(\frac{t_1 - t_0}{N}\right) \right\}.\)
```

我们推断，这个面积实际上由以下积分给出

\(\frac{1}{2} \int_{t_0}^{t_1} q(t) \wedge \frac{d}{dt} q(t) \, dt.\)

注。——一个简单（尽管繁琐）的计算使我们能够将 \( u \wedge v \) 的坐标表示为 \( u \) 和 \( v \) 的坐标的函数：

\(u \wedge v = \begin{pmatrix} u_2 v_3 - u_3 v_2 \\ -u_1 v_3 + u_3 v_1 \\ u_1 v_2 - u_2 v_1 \end{pmatrix} .\)

开普勒方程的分析依赖于识别不变量。我们引入动量矩 \(\ell(t) = q(t) \wedge \frac{d}{dt} q(t)\)。接下来，我们定义*拉普龙-龙格-朗茨向量* \(A(t) = \frac{1}{\mu} \frac{d}{dt} q(t) \wedge \ell(t) - \frac{q(t)}{|q(t)|}\)。我们观察到这些向量随时间保持不变。

引理 1.21.— 我们有 \(\frac{d}{dt} \ell(t) = 0 = \frac{d}{dt} A(t)\)。此外，我们有 \(|A| = 1 + 2E \frac{|q|^2}{\mu^2}\)，其中 \( E \) 是能量 \( E = \frac{1}{2} \left| \frac{d}{dt} q(t) \right|^2 - \frac{\mu}{|q(t)|} = \frac{1}{2} \left| \frac{d}{dt} q(0) \right|^2 - \frac{\mu}{|q(0)|}\)。

证明。—— 确实，我们有

\(\frac{d}{dt} \ell(t) = \frac{d}{dt} q(t) \wedge \frac{d}{dt} q(t) + q(t) \wedge \ddot{q}(t)\)
\(= \frac{d}{dt} q(t) \wedge \frac{d}{dt} q(t) - \frac{\mu}{|q(t)|^3} q(t) \wedge q(t) = 0.\)

这证明了轨迹保持在一个固定平面内，且向量 \( q(t) \) 在两个时刻 \( t_0 \) 和 \( t_0 + s \) 之间扫过的面积仅取决于 \( s \)。接下来，我们使用公式

\(a \wedge (b \wedge c) = a \cdot c \, b - a \cdot b \, c\)

写出

\(\frac{d}{dt} A(t) = \frac{1}{\mu} \ddot{q}(t) \wedge \ell - \frac{d}{dt} \frac{q(t)}{|q(t)|} + \frac{q(t) \otimes q(t)}{|q(t)|^3} \frac{d}{dt} q(t)\)
\(= - \frac{q(t)}{|q(t)|^3} \wedge (q(t) \wedge \frac{d}{dt} q(t)) + \frac{q(t)}{|q(t)|^3} \cdot \frac{d}{dt} q(t) = 0.\)

该向量的范数因此计算如下：

\(|A|^2 = \frac{1}{\mu^2} \left| \frac{d}{dt} q(t) \wedge \ell \right|^2 + \frac{q(t) \cdot q(t)}{|q(t)|^2} - 2 \frac{q(t)}{|q(t)|} \cdot \frac{1}{\mu} \frac{d}{dt} q(t) \wedge \ell.\)





现在，由于 $\frac{d}{dt}q(t)$ 和 $\ell = q(t) \wedge \frac{d}{dt}q(t)$ 正交，我们有 $|\frac{d}{dt}q(t) \wedge \ell| = |\frac{d}{dt}q(t)||\ell|$，而 $q(t) \cdot (\frac{d}{dt}q(t) \wedge \ell) = q(t) \cdot (\frac{d}{dt}q(t)) \cdot \ell = \ell \cdot \ell = |\ell|^2$。由此可得

$|A|^2 = \frac{1}{\mu^2} |\frac{d}{dt}q(t)|^2 |q|^2 + 1 = \frac{2|q|^2}{\mu|q(t)|}$
$= 1 + \frac{|\ell|^2}{\mu^2} \left( |\frac{d}{dt}q(t)|^2 - \frac{2\mu}{\mu^2} \right) = 1 + 2E \frac{|\ell|^2}{\mu^2},$

这因此是一个正量（即使可能存在 $E < 0$ 的情况）。然而，我们将区分 $E > 0$ 且因此 $|A| > 1$ 的情况，以及 $E < 0$ 且因此 $|A| < 1$ 的情况。

我们因此计算 $q(t) \cdot A = \frac{1}{\mu}q(t) \cdot (\frac{d}{dt}q(t) \wedge \ell) - q(t) \cdot \frac{q(t)}{|q(t)|} = \frac{1}{\mu}q(t) \wedge \frac{d}{dt}q(t) \cdot \ell - |q(t)| = \frac{|\ell|^2}{\mu} - |q(t)|$，这导出了关系

$|q(t)| = |A| \left( \frac{|\ell|^2}{\mu|A|} - q(t) \cdot \frac{A}{|A|} \right).$ [1.38]

还剩下证明这个等式确实是圆锥曲线的方程。我们引入一组正交归一向量系 $(O, i, j)$。我们将 $q(t)$ 与向量 $OQ(t)$ 识别，其中 $Q(t)$ 表示该参考系中时刻 $t$ 行星的位置，且有 $|q(t)| = \text{dist}(O, Q(t))$。设 $F$ 为坐标为 $(\frac{|\ell|^2}{\mu|A|}, 0)$ 的点。我们令 $\mathcal{D}$ 表示通过 $F$ 且其方向向量与 $A$ 正交的直线。$Q(t)$ 到 $\mathcal{D}$ 的距离因此由 $\text{dist}(Q(t), \mathcal{D}) = \min\{|MQ(t)|, M \in \mathcal{D}\} = |OF| + |P(t)Q(t)|$ 给出，其中 $P(t)$ 是 $Q(t)$ 在通过 $O$ 且方向与 $A$ 正交的直线上的正交投影。因此，

$\text{dist}(Q(t), \mathcal{D}) = \frac{|\ell|^2}{\mu|A|} - OQ(t) \cdot \frac{A}{|A|}.$

我们也可以使用以 $\frac{A}{|A|}$ 为第一个向量的正交归一基来描述 $Q(t)$。我们写 $x(t) = q(t) \cdot \frac{A}{|A|}$，并令 $y(t)$ 表示 $Q(t)$ 在该基中的第二个坐标。关系 (1.38) 可以写成 $\sqrt{x(t)^2 + y(t)^2} = |A|(K - x(t))$，其中 $K = \frac{|\ell|^2}{\mu|A|} = \frac{2E}{|A|^2}(|A|^2 - 1)$。设 $z = K\frac{|A|^2}{|A|^2 - 1}$。我们写 $X(t) = x(t) - z$ 和 $Y(t) = y(t)$。我们得到

$(X(t) + z)^2 + Y(t)^2 = |A|^2(K - X(t) - z)^2 = |A|^2(X(t) + z/|A|^2)^2,$

这导出

$X(t)^2 \frac{(1-|A|^2)^2}{|A|^2 K^2} + Y(t)^2 \frac{1-|A|^2}{|A|^2 K^2} = 1.$

确实，我们找到了圆锥曲线的笛卡尔方程（当 $|A| < 1$ 时为椭圆；当 $|A| > 1$ 时为双曲线）。

### 1.3.4. 数值结果

在求解哈密顿问题时，我们比较不同数值方案的性能。为此，我们使用显式和隐式欧拉方案、辛欧拉方案（这是一种适用于哈密顿问题的良好变体）以及二阶龙格-库塔方案（RK2）。

我们首先考虑线性摆 [1.34]，在此情况下，我们可以将这些方案得到的解与已知的精确解进行比较。如所观察到的，摆的质量 \(m\) 不出现在方程中。此外，通过改变时间尺度，我们可以考虑 \(g/\ell = 1\) 的情况。对于这些测试，初始值为 \(\theta_{t,\text{init}} = 0.1\) 和 \(\xi_{t,\text{init}} = 0\)。相关哈密顿量的值因此为 0.005。精确解如图 1.19 所示。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_142_0.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_142_1.png)

图 1.19. 线性摆的精确解：上方为随时间变化的 \(\theta_t\)（粗线）和 \(\xi_t\)（虚线）；下方为相平面中的轨迹

图 1.20 显示了四种方案在最终时间 T = 30 处提供的解的比较，使用相同的时间步 Δt = 0.04。变量被显式欧拉方案放大，被隐式欧拉方案缩小；RK2 和辛方案相当准确地复现了解。这些结论由图 1.21 所示的相位肖像以及图 1.22 所示的离散哈密顿量演化得到证实，这与上述分析一致：隐式欧拉方案下哈密顿量增加，显式欧拉方案下哈密顿量减少，辛方案下哈密顿量振荡且近似哈密顿量得到保存；RK2 方案观察到的变化似乎完全可以接受。图 1.23 以更相对的方式展示了这一比较：我们将模拟推进到最终时间 T = 60，时间步为 Δt = 0.33。在如此长的时间尺度上，RK2 方案对哈密顿量的放大变得可察觉，且相对于精确轨迹的偏差变得非常明显，尽管该方法是二阶一致的。为了获得可接受的结果，有必要减小时间步，从而显著增加计算成本。尽管辛欧拉方法仅为一阶，但对于这种“长期”模拟，它具有明显的优势（不过请注意，相平面中的轨迹会轻微变形，误差为 O(Δt) 量级）。最后，图 1.25 显示了不同初始值下轨迹演化的比较，这使我们能够评估不同方法在相空间中产生的体积变化。最终时间为 T = 10，时间步固定为 Δt = 0.4。初始值分别为 (θ_init, ξ_init) = (0.08, -0.02)、(0.1, -0.02)、(0.12, 0)、(0.12, 0)、(0.08, 0)、(0.1, 0.02) 和 (0.12, 0.02)。结果可以与图 1.24 所示的精确轨迹进行比较。欧拉方案会产生体积的扩张或限制。我们观察到，RK2 方案在该（相对较大的）时间步下给出的位置与精确解对应较差。

最后，由于我们知道精确解，收敛性分析的结果可以通过实验验证。对于相同的物理数据，我们测试了显式欧拉、隐式欧拉、辛欧拉和 RK2 方案，直到最终时间 T = 5，使用不同的时间步 Δt = 0.02 × 2^-k，k ∈ {0, ..., 8}。然后我们评估 ln(max_n(|θ_n - θ(0)| + |ξ_n - ξ(nΔt)|))。图 1.26 显示了这些量作为 ln(Δt) 函数的演化。我们可以清楚地看到，RK2 方案导致更大的斜率，这与其更高的收敛阶一致。然而，事实上，它对于该问题不一定是一个非常好的方案：获得充分结果需要相当小的时间步，并且它在更长时间下的表现不尽如人意。尽管辛欧拉方案仅为一阶，但根据这些标准，它表现更好。

我们现在考虑非线性问题 [1.33] 的研究，其中假设 g/l = 1。鉴于线性情况下的结果，我们可以预期隐式欧拉方案对于该问题并不比显式欧拉方案有很大优势。因此，我们将比较实现更简单的显式方案。初始值为 θ_init = 1.2 和 ξ_init = 0。我们进行第一次模拟，直到最终时间 T = 30，间隔 Δt = 0.25。图 1.27 显示

使用显式欧拉、辛欧拉和 RK2 方案的哈密顿量演化。在这些条件下，显式欧拉方案立即被排除，因为哈密顿量的值与理论值相差甚远。RK2 方案在这段时间内的变化是可以接受的（它们确实小于 \(\Delta t\)）；然而，它们是严格递增的，并暗示在更长时间跨度内会出现不良行为。辛方案的变化幅度更大，但离散哈密顿量在理论值周围振荡。近似哈密顿量并未被精确保存，这与线性情况不同，但它产生的值以非常小的幅度振荡（已证明保持在 \(\mathcal{O}(\Delta t^2)\) 以内）。图 1.28 显示了数值解随时间的演化，图 1.29 显示了相平面 \((\theta, \xi)\) 中的轨迹：很明显，显式欧拉方案产生的解是不可接受的，而在这些条件下，RK2 和辛欧拉方案的解非常接近。然而，我们看到使用 RK2 方法时，相位肖像中出现了可察觉的差距。然后我们测试了辛欧拉和 RK2 方案在更长时间跨度内的行为。数据保持不变，除了最终时间和时间步，现在设置为 \(T = 140\) 和 \(\Delta t = 0.48\)。图 1.30 显示哈密顿量的演化，图 1.31 显示解随时间及相位肖像的演化。在这个时间尺度上，RK2 方案的结果变得不连贯，而辛方案的结果仍然完全令人满意，正如在线性情况下所暗示的那样。我们通过对不同方法的收敛阶进行评估来结束这些数值实验。在非线性情况下，我们没有柯西问题解的显式表达式，因此无法获得 \(y_n - y(t \Delta t)\)。所以我们比较使用不同时间间隔获得的数值解。更具体地，给定 \(\Delta t_0 > 0\)，我们生成步长形式为 \(\Delta t_k = 2^{-k} \Delta t_0\) 的模拟，其中 \(k\) 变化。稍作滥用记号，我们写 \(y_{\Delta t_k}\) 和 \(y_{\Delta t_{k+1}}\)，分别对应连续指数的离散解，我们在相同的离散网格上定义它们（要么不取细网格中的所有点，要么将粗网格插值到细网格）。因此我们评估 \(y_{\Delta t_{k+1}} - y_{\Delta t_k}\) 并将获得的值作为 \(k\) 的函数报告。图 1.32 显示了最终时间 \(T = 50\)、由 \(\Delta t_0 = 1/10\) 定义的第一个粗网格以及 \(k \in \{0, \dots, 6\}\) 的误差曲线。我们观察到 RK2 方案为二阶，而显式和辛欧拉方案为一阶。然而，更高的阶不足以使 RK2 成为该问题的“良好”方法，除非我们只考虑短时间跨度并使用相对较小的时间步。

最后，我们从数值上研究开普勒系统。同样，我们只比较显式欧拉、辛欧拉和 RK2 方案。数据满足 \(\mathcal{M} = 1\)，\(q_{\text{init}} = (0.65, 0)\)，\(p_{\text{init}} = (0, 0.7)\)。模拟使用步长 \(\Delta t = 0.01\) 运行直到 \(T = 15\)。位置 \(q(t)\) 如图 1.33 所示，而图 1.34 显示了哈密顿量随时间的演化。正如所料，显式欧拉方案非常快地提供了不可接受的结果：数值轨迹立即偏离预期的椭圆和初始值的哈密顿量。RK2 方案



仅在短时间跨度内提供相关结果。用辛格式计算的哈密顿量在理论值附近振荡，轨迹保持在有界域内，相对接近理论预测的椭圆。我们注意到辛格式也保持动量矩。通过写 \(\ell = q \wedge p\)，我们有

```
\ell^{n+1} = (q^n + \Delta t p^n) \wedge \left( p^n - \Delta t \mathscr{M} \frac{q^{n+1}}{|q^{n+1}|^3} \right) p^n
- \Delta t \mathscr{M} (q^n + \Delta t p^n) \wedge \frac{q^n - \Delta t p^n}{|q^n - \Delta t p^n|^3} = \ell^n.
```

显式欧拉法和RK2格式不保持此量，这可以通过数值验证。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_145_0.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_145_1.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_145_2.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_145_3.png)

图 1.20. 线性摆问题的显式欧拉、隐式欧拉、辛欧拉和RK2数值解比较：\(\theta_L\)（粗线）和 \(\xi_L\)（点线）作为时间的函数

![](img/37e215dcb7e89ca3a6f4fef860ad1174_146_0.png)

图 1.21. 线性摆问题的显式欧拉、隐式欧拉、辛欧拉和RK2数值解比较：相平面上的轨迹

![](img/37e215dcb7e89ca3a6f4fef860ad1174_146_1.png)

图 1.22. 线性摆问题的显式欧拉、隐式欧拉、辛欧拉和RK2数值解比较：离散哈密顿量作为时间函数的演化

![](img/37e215dcb7e89ca3a6f4fef860ad1174_147_0.png)

图 1.23. 长期线性摆模拟：RK2和辛欧拉格式比较 – 哈密顿量（由辛欧拉格式近似）和相平面上的轨迹

![](img/37e215dcb7e89ca3a6f4fef860ad1174_147_1.png)

图 1.24. 线性摆：相平面上的轨迹 – 精确解

![](img/37e215dcb7e89ca3a6f4fef860ad1174_148_0.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_148_1.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_148_2.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_148_3.png)

图 1.25. 线性摆：相平面上的轨迹，欧拉显式、隐式、辛和RK2格式比较。初始值由矩形指示，最终解由圆圈指示

![](img/37e215dcb7e89ca3a6f4fef860ad1174_148_4.png)

图 1.26. 线性摆：误差评估（对数坐标）作为 ln(Δt) 的函数 – 显式欧拉（粗线）、隐式欧拉（点线）、辛欧拉（点划线）和RK2（短虚线）

![](img/37e215dcb7e89ca3a6f4fef860ad1174_149_0.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_149_1.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_149_2.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_149_3.png)

图 1.27. 非线性摆：显式欧拉、辛欧拉和RK2格式的哈密顿量随时间的评估

![](img/37e215dcb7e89ca3a6f4fef860ad1174_149_4.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_149_5.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_149_6.png)

图 1.28. 非线性摆问题的显式欧拉、辛欧拉和RK2数值解比较：\(\theta_L\)（粗线）和 \(\xi_L\)（点线）作为时间的函数

![](img/37e215dcb7e89ca3a6f4fef860ad1174_150_0.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_150_1.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_150_2.png)

图 1.29. 非线性摆问题的显式欧拉、辛欧拉和RK2数值解比较：\(\theta_L\)（粗线）和 \(\xi_L\)（点线）作为时间的函数

![](img/37e215dcb7e89ca3a6f4fef860ad1174_150_3.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_150_4.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_150_5.png)

图 1.30. 大时间下非线性摆的模拟：辛欧拉和RK2格式比较；哈密顿量演化和相平面上的轨迹

![](img/37e215dcb7e89ca3a6f4fef860ad1174_151_0.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_151_1.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_151_2.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_151_3.png)

图 1.31. 长时间非线性摆的模拟：辛欧拉和RK2格式比较 – 解作为时间的函数和相平面上的轨迹

![](img/37e215dcb7e89ca3a6f4fef860ad1174_151_4.png)

图 1.32. 非线性摆：误差评估（对数坐标）作为 ln(Δt) 的函数：显式欧拉（粗线）、辛欧拉（点划线）和RK2（短虚线）

![](img/37e215dcb7e89ca3a6f4fef860ad1174_152_0.png)

图 1.33. 开普勒问题：位置表示

![](img/37e215dcb7e89ca3a6f4fef860ad1174_152_1.png)

图 1.34. 开普勒问题：哈密顿量随时间的演化

# 静止偏微分方程数值模拟：椭圆问题

## 2.1. 引言

在本章中，我们将研究 *静态* 方程；即，那些只有一个空间变量 \( x \in \Omega \subset \mathbb{R}^D \) 的方程，与演化问题不同，在演化问题中，未知量也依赖于时间变量 \( t \ge 0 \)。在以下内容中，域 \( \Omega \) 要么是整个 \( \mathbb{R}^D \)，要么是一个正则有界开集，其边界由正则函数（例如 \( C^\infty \) 类）给出。为简化起见，在这种情况下，在每个点 \( x \in \partial \Omega \) 处，我们可以定义一个向量 \( v(x) \)，它在 \( x \) 处垂直于 \( \partial \Omega \) 并指向 \( \Omega \) 的外部。一般来说，我们关心形式的偏微分方程\(^1\)的形式

\( P(x, \partial_x)u = f \quad \text{for} \quad x \in \Omega, \)

其中 \( \partial_x = (\partial_{x_1}, ..., \partial_{x_D}) \)，且对于任何给定的 \( x, \xi \in \mathbb{R}^D \mapsto P(x, \xi) \) 是一个多项式。该问题由 \( \partial \Omega \) 边界上的任何合适条件完成。基于对 \( P \) 的某些结构假设，分析定理提供了一个功能框架，我们可以在此框架内证明此类方程解的存在性和唯一性。在某些情况下，我们还具有定性信息：解满足的估计、相对于数据的正则性增益等。数值解应尽可能复现这些属性。更具体地说，我们将关注以下模型问题（这是一个典型的 *椭圆问题*）：

\( \lambda u - \nabla \cdot (k(x)\nabla u) = f \quad \text{for} \quad x \in \Omega, \quad [2.1] \)

\(^1\) 在以下内容中，我们不加区分地写 \( \partial_{x_i} \) 或 \( \frac{\partial}{\partial x_i} \) 作为第 \( i \) 方向的微分算子。

其中 \(\lambda \ge 0\)，\(f\) 是给定的，例如在 \(L^2(\Omega)\) 中，函数 \(k : x \in \Omega \mapsto k(x) \in \mathcal{M}_N(\mathbb{R})\) 满足存在 \(\kappa, K > 0\)，使得对所有 \(x \in \Omega, \xi \in \mathbb{R}^N\)

\(k(x)|\xi \cdot \xi| \ge k|\xi|^2, \quad |k(x)|\xi| \le K|\xi|.\)

当 \(\lambda = 0\) 时，方程 [2.1] 称为 *泊松方程*（当系数 \(k\) 作为位置 \(x\) 的函数变化时，它是非齐次的）。我们使用以下微分算子：

- 梯度：对于函数 \(u : x \in \mathbb{R}^D \mapsto u(x) \in \mathbb{R}\)，\(\nabla u(x)\) 是 \(\mathbb{R}^D\) 中的向量，其分量为偏导数 \(\frac{\partial u}{\partial x_j}(x)\)；
- 散度：对于函数 \(V : x \in \mathbb{R}^D \mapsto V(x) = (V_1(x), \dots, V_D(x)) \in \mathbb{R}^D\)，\(\nabla \cdot V(x)\) 是标量 \(\sum_{j=1}^D \frac{\partial}{\partial x_j} V_j(x)\)。（这是在 \(x\) 处计算的 \(V\) 的雅可比矩阵的迹。）

在分量中，方程 [2.1] 写为 \(\lambda u - \sum_{i,j=1}^D \frac{\partial}{\partial x_i} \left( k_{ij}(x) \frac{\partial}{\partial x_j} u \right) = f\)。一个有趣的特殊情况假设 \(k(x) = k\mathbb{I}\)，其中 \(k > 0\)；此时方程变为

\(\lambda u - k\Delta u = f\)

其中 \(\Delta\) 表示 *拉普拉斯* 微分算子

\(\Delta u(x) = \left( \frac{\partial^2 u}{\partial x_1^2} + \dots + \frac{\partial^2 u}{\partial x_D^2} \right)(x).\)

该问题通过在边界 \(\partial \Omega\) 上规定条件来完成。我们考虑以下特定情况：

- （齐次）狄利克雷条件：\(u|_{\partial \Omega} = 0\)；
- （齐次）诺伊曼条件：\(k \partial_\nu u|_{\partial \Omega} = k \nabla u \cdot \nu|_{\partial \Omega} = 0\)，其中我们回顾 \(\nu(x)\) 表示在点 \(x \in \partial \Omega\) 处垂直于 \(\partial \Omega\) 的单位外法向量。

直接使用一般泛函分析定理并结合建立适当的框架，确保了 [2.1] 解的存在性和唯一性。更准确地说，Lax–Milgram 定理（参见 [GOU 11, corollary 5.27]）保证，对于所有 \(\lambda \ge 0\) 且采用狄利克雷条件，或对于所有 \(\lambda > 0\) 且采用诺伊曼条件，[2.1] 有一个唯一解 \(u \in L^2(\Omega)\)，且 \(\nabla_x u \in L^2(\Omega)\)。此外，如果此类数据、系数和右端项更规则，即 \(k \in C^m(\Omega)\)，并且 \(f\) 满足对于每个 \(D\)-元组 \(\alpha = (\alpha_1, \dots, \alpha_D) \in \mathbb{N}^D\) 且 \(|\alpha| = \alpha_1 + \dots + \alpha_D \le m\)，有 \(\partial^\alpha f = \partial_{x_1}^{\alpha_1} \dots \partial_{x_D}^{\alpha_D} f \in L^2(\Omega)\)，则解 \(u\) 满足对于每个长度 \(|\beta| \le m + 2\) 的 \(D\)-元组，\(\partial^\alpha u \in L^2(\Omega)\)（参见 [EVA 98, Chapter 6.3]）。最后，我们可以



证明以下最大原理：如果 \( 0 \le f(x) \le M \) 对几乎所有 \( x \in \Omega \) 成立，则 \( 0 \le u(x) \le M/\lambda \) 对几乎所有 \( x \in \Omega \) 成立。

用于近似此类问题解的数值方法旨在构造一个序列 \( (u_h)_{h>0} \)，其中参数 \( h > 0 \) 衡量近似的“努力程度”。 somewhat vague notion of "effort" 这个有些模糊的概念被理解为计算负担：\( h \) 越小，必须处理的未知数数量越多，进行计算所需的内存和时间也越多。该序列 \( (u_h)_{h>0} \) 的元素是向量，其分量数量取决于 \( h \)，这些分量使我们能够定义一个用于近似连续问题解 \( x \mapsto u(x) \) 的函数：

- 使用某个可有效计算的过程，我们定义一个向量 \( u_h \in \mathbb{R}^{N_h} \)，其中 \( \lim_{h \to 0} N_h = \infty \)；
- 该向量的分量使我们能够定义一个函数 \( x \in \Omega \mapsto \tilde{u}_h(x) \)；
- 我们力求证明，对于某个范数 \( || \cdot || \)，有 \( \lim_{h \to 0} || u - \tilde{u}_h || = 0 \)，其中 \( u \) 是 [2.1] 的解。

此处我们考虑无穷维函数空间。因此，我们对范数的选择并非平凡：某些范数下可以确定收敛性，而其他范数下则不能，这意味着，例如，正则性属性的强弱不同（例如，在 \( L^2 \) 或 \( L^1 \) 范数下的收敛比在 \( L^\infty \) 范数下的收敛要求“低”些）。我们可以模糊地区分这些问题的三类数值方法，它们基于对方程不同的看待和解释方式。

- 有限差分（FD）方法是“越野”方法，乍看之下最易于理解和实现。我们引入域 \( \Omega \) 的立方体细分：间隔 \( h > 0 \) 衡量该细分的精细程度。我们将该离散化的节点表示为 \( x_i \)，因此数值未知数 \( u_i \) 可视为解在点 \( x_i \) 处的值 \( u(x_i) \) 的近似。导数用微分商近似。该格式的一般形式为 \( \sum_{j=1}^{N_h} \omega_{i,j} u_j = f_i \)，其中 \( f_i = f(x_i) \)。（注意，这假设 \( f \) 具有足够的正则性，例如 \( f \) 是连续的。）权重 \( \omega_{i,j} \) 的构造方式使得当网格变得更精细时，一致性误差趋于 0\(^2\)：\( \lim_{h \to 0} (\sum_{j=1}^{N_h} \omega_{i,j} u(x_j) - f(x_i)) = 0 \)。

需要注意的是 \( u_i \neq u(x_i) \)：前者确实满足 \( \sum_{j=1}^{N_h} \omega_{i,j} u_j - f_i = 0 \)，但一般来说，未知数 \( u \) 在离散点处的取值满足 \( \sum_{j=1}^{N_h} \omega_{i,j} u(x_j) - f_i \neq 0 \)。这一区别将在后面讨论。

- 有限体积（FV）方法基于对划分域 \( \Omega \) 的控制体上的方程积分。这些控制体原则上可以有任何形状（尽管对格式的分析通常会对这些形状施加限制）。这种方法适用于保守形式的方程，其中微分项表示为 \(\nabla \cdot (\dots)\)。在这里，数值未知数 \(u_i\) 可解释为解 \(u\) 在第 \(i\) 个控制体上的平均值的近似。FV 方法的关键概念是数值通量，它定义了控制体界面上 \((\dots) \cdot \nu\) 值的相关近似。

- 有限元（FE）方法使用变分结构，该结构不适合处理所有问题（但适用于形式为 (2.1) 的方程）。通常，偏微分方程的解可以重新解释为“寻找 \(u \in H\)，即某个希尔伯特空间，使得对所有 \(v \in H''\) 都满足关系 \(a(u, v) = \ell(v)\)，其中 \(a\) 和 \(\ell\) 分别是双线性形式和线性形式，且都在 \(H\) 上连续。该任务涉及构造有限维 \(N_h\) 的空间 \(H_h\)，即原始空间 \(H\) 的一个“近似”。我们将对所有 \(v_h \in H_h\) 求解问题 \(a(\tilde{u}_h, v_h) = \ell(v_h)\)，因为这是一个具有简单矩阵表达式的有限维问题。例如，我们可以通过限制在有限个傅里叶模式（谱方法）或考虑分段多项式函数空间来构造空间 \(H_h\)。在这里，该方法的收敛性评估取决于形式 \(a\) 的结构和近似空间 \(H_h\) 的构造。

实际上，这些方法之间的差异在现代表述中往往会被平滑掉。最先进的方法通常是“混合”的，其原理和解释可以结合多种观点（不连续加勒金（DG）方法（HES 08）、残余分布（RD）方法（ABG 10, ABG 09）等）。在接下来的内容中，将有必要考虑对原始偏微分方程解施加的（有时是隐含的）正则性假设，以便为某些数值方法提供收敛阶：在几种情况下，一致性分析对解 \(x \mapsto u(x)\) 的正则性假设远多于“自然”可用的正则性。

### 2.1.1. 一维模型问题；建模与分析要素

我们将专注于一维场景，\(\Omega = ]0, 1[\)，且 [2.1] 在狄利克雷条件下变为

\(\lambda u - \frac{d}{dx} \left( k \frac{d}{dx} u \right) = f \quad \text{for } x \in ]0, 1[, \quad u(0) = 0 = u(1)\) [2.2]

with \(k : ]0, 1[ \to \mathbb{R}\) satisfying \(0 < \kappa \le k(x) \le K < \infty\), for all \(x \in ]0, 1[\).

每当 \(\lambda = 0\) 时，该问题可以由杆内热通量的描述触发，该杆由线段 \(]0, 1[\) 表示。杆的两端保持恒温，单位选定使得参考温度为 0。方程的第二成员 \(f\) 描述杆上的热源，而 \(x \mapsto k(x) > 0\) 是热导率系数，如果杆由异质材料组成，则该系数取决于杆上的位置。如果我们令 \(q(x)\) 表示横坐标 \(x \in ]0, 1[\) 处截面的热通量，那么在位置 \(x\) 和 \(x + dx\) 之间，热通量的差值由源平衡

$$
q(x + dx) - q(x) = \int_x^{x+dx} f(y) \, dy.
$$

我们用 \(dx > 0\) 描述这一关系，然后令 \(dx\) 趋于 0 以得到

$$
\lim_{dx \to 0} \frac{q(x + dx) - q(x)}{dx} = \frac{d}{dx}q(x) = \lim_{dx \to 0} \frac{1}{dx} \int_x^{x+dx} f(y) \, dy = f(x)
$$

by the definition of the derivative and using the Lebesgue theorem\(^3\). 因此，可以使用将热通量与温度联系起来的傅里叶定律得到方程 [2.2]

$$
q(x) = -k(x) \frac{d}{dx}u(x).
$$

我们注意到，热通量与温度变化方向相反：如果温度升高，热通量为负，反之亦然。因此，热通量会加热冷区并冷却热区。

在详细分析方程 (2.2) 之前，让我们提出一些简单的说明：

- 如果 \(\lambda > 0\)，我们总可以通过注意到 \(v = \lambda u\) 满足 \(v - (k v')' = f\)，且 \(v(0) = v(1) = 0\)，回到 \(\lambda = 1\) 的情况。

- 如果我们施加非齐次狄利克雷条件 \(u(0) = u_0\) 和 \(u(1) = u_1\)，可以通过修改源项来回到 [2.2] 的情况。确实，我们写 \(\varphi(x) = \gamma x + \eta\)，其中 \(\gamma\) 和 \(\eta\) 被选取使得 \(\varphi(0) = u_0\) 和 \(\varphi(1) = u_1\)。换句话说，我们有 \(\varphi(x) = (u_1 - u_0)x + u_0\)。令 \(v : x \mapsto v(x) = u(x) - \varphi(x)\)。该函数满足 \(v(0) = v(1) = 0\) 且 \(\lambda v - (kv')' = \lambda u - (ku')' - (\lambda \varphi - (k\varphi')') = f - \lambda \varphi + (u_1 - u_0)k'\)。

- 区分常微分方程的柯西问题非常重要

$$
\lambda u - \frac{d}{dx}(k \frac{d}{dx}u) = f, \quad \text{given } u(0) \text{ and } \frac{d}{dx}u(0),
$$



以及偏微分方程的边值问题

\(\lambda u - \frac{d}{dx}(k \frac{d}{dx} u) = f, \quad \text{已知 } u(0) \text{ 和 } u(1).\)

- 在一维情况下，我们可以通过对方程 (2.2) 积分将解直接表示为数据的函数。例如，考虑 \(\lambda = 0\) 的情况。我们首先得到 \(k(x) \frac{d}{dx} u(x) = A - \int_0^x f(y) dy\)，然后得到一般形式

\(u(x) = B + \int_0^x \frac{1}{k(y)} \left( A - \int_0^y f(z) \, dz \right) dy.\) [2.3]

常数 \(A, B\) 由边界条件确定。如果我们考虑齐次 Dirichlet 条件 \(u(0) = 0 = u(1)\)，则

\(B = 0, \quad A = \left( \int_0^1 \frac{dy}{k(y)} \right)^{-1} \int_0^1 \frac{1}{k(y)} \left( \int_0^y f(z) \, dz \right) dy.\) [2.4]

特别注意，即使不假设 \(k\) 和 \(f\) 的连续性，通过公式 [2.3] 得到的解在 \([0, 1]\) 上也是连续的（仅假设 \(f \in L^1([0, 1])\) 且 \(k\) 可测，并从下方由一个严格正常数界定）。这是 1D 情况的一个特定性质，将在我们对引理 2.1 的讨论中明确说明。我们也可以验证最大原理：如果 \(f\) 取非负值，则 \(u\) 在 \([0, 1]\) 上也是非负的。假设 \(u\) 是连续的，在 \([a, b] \subset [0, 1]\) 上为负，且 \(u(a) = u(b) = 0\)。那么，我们有

\(0 \ge \int_a^b f(x)u(x)dx = \int_a^b \frac{d}{dx} \left( \int_0^x f(y) dy - A \right) u(x) dx \ge - \int_a^b \left( \int_0^x f(y) dy - A \right) \frac{d}{dx} u(x) dx = \int_a^b \frac{1}{k(x)} \left( A - \int_0^x f(y) dy \right)^2 dx\)

使用分部积分法\(^5\)。由此可知，函数 \(x \mapsto f(x)u(x)\) 和 \(x \mapsto A - \int_0^x f(y) dy = k(x) \frac{d}{dx} u(x)\) 在 \([a, b]\) 上恰好为零。（事实上，我们刚刚建立的关系可以重写为 \(\int_a^b k(x) (\frac{d}{dx} u(x))^2 dx = 0$，我们将在下文进一步处理这种观点。）最后这一性质意味着 \(u\) 在线段 \([a, b]\) 上是常数，由于 \(u(a) = u(b) = 0\)，它在 \([a, b]\) 上为零。

- 一般来说，公式 (2.3)-(2.4) 不能提供 \(u(x)\) 作为 \(x\) 的函数的显式表达式，因为这些公式中涉及的积分计算可能无法用标准积分微积分技术完成。对于一维情况，一种可能的方法是近似这些积分。我们将转而关注基于偏微分方程的方法，这些方法可以扩展到多维情况。尽管如此，在某些简单情况下，我们有解的显式公式。例如，对于 \(k(x) = 1, f(x) = 1\)，我们得到 \(u(x) = \frac{x(1-x)}{2}\)。

- 为了结束这一系列评论，让我们描述一种针对一维情况的方法，该方法不仅可以保证问题

\(-\frac{d}{dx}\left(k(x)\frac{d}{dx}u\right) = f(x)\) [2.5]

的解的存在，还可以计算该解的近似值，边界条件为

\(u(0) = 0, \quad u(1) = 0,\) [2.6]

这种方法提供了区分柯西问题和边值问题的机会。我们首先关注柯西问题，其中 [2.5] 在 \(x=0\) 处由初始数据补充（将 \(x\) 视为“时间”变量）

\(u(0) = 0, \quad \frac{d}{dx}u(0) = \alpha.\)

这是一个二阶微分方程，可以重写为一阶系统

\(\frac{d}{dx}\binom{u}{v} = \left(\begin{array}{cc} 0 & 1 \\ 0 & -k'/k \\ \end{array}\right) \binom{u}{v} + \binom{0}{-f/k}\)

此处假设 \(k\) 是 \(C^1\) 且 \(f\) 是连续的。柯西-利普希茨定理保证了问题 [2.5]–[2.6] 解的存在性和唯一性，我们将其表示为 \(x \mapsto u_\alpha(x)\)。如上所示，我们有公式

\(u_\alpha(x) = \int_0^x \frac{1}{k(y)} \left( k(0)\alpha - \int_0^y f(z) dz \right) dy.\) [2.7]

特别是，我们有

\(u_\alpha(1) = \int_0^1 \frac{1}{k(y)} \left( k(0)\alpha - \int_0^y f(z) dz \right) dy.\)

函数 \(\alpha \mapsto u_\alpha(1)\) 是仿射的。根据介值定理，存在唯一的 \(\alpha_0 \in \mathbb{R}\)，使得 \(u_{\alpha_0}(1) = 0\)。

因此，我们有一个实用的程序，即 *射击法*，用于计算 [2.5]–[2.6] 的解。对于给定的 \(\alpha\)，我们数值求解柯西问题（使用数值微分方程求解方法或通过近似积分 [2.7]），从而确定 \(u_\alpha(1)\)。对于参数 \(\alpha > \alpha'\) 的值，使得 \(u_\alpha(1) > 0\) 和 \(u_\alpha(1) < 0\)，我们使用二分法来获得 \(\alpha_0\) 的近似值，以保证 \(u_{\alpha_0}(1) = 0\)（参见图 2.1 和 2.2）。显然，对于这个特定问题，我们可以通过计算 [2.3] 和 [2.4] 中涉及的积分（或其近似值）来直接获得（解的近似值）。一个更相关的示例将在 2.1.2 节中介绍。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_161_0.png)

**图 2.1.** *射击法：* \(k(x) = 3 + \cos(2.5x)\), \(f(x) = 1 + \sin(3x + 0.5) + 0.3 \ln(1.7 + x)\)。*第一组点对应于* \(\alpha = 1\) *和* \(\alpha = -0.5\)。*表达式 [2.7] 由简单矩形法计算*

如上所述，多维情况的推广涉及函数分析论证。关键在于该方程具有 *变分表述* 的事实。这种观点对于设计数值方案也将富有成果。在考虑一般情况之前，我们将回顾简单一维情况下的一些概念。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_162_0.png)

图 2.2. 通过射击法和使用有限差分法获得的解的比较，针对图 2.1 中的数据（400 个离散点）：两条曲线重合。

该任务包括将 [2.2] 乘以一个“相当正则”的函数 \(v\)，使得 \(v(0) = v(1) = 0\)，并通过分部积分，我们得到

```
\(\lambda \int_0^1 u(x)v(x) \, dx + \int_0^1 k(x) \frac{d}{dx} u(x) \frac{d}{dx} v(x) \, dx = \int_0^1 f(x)v(x) \, dx.\) [2.8]
```

分部积分产生的边界项相互抵消，因为 \(v\) 满足 \(v(0) = v(1) = 0\)。[2.8] 中的右侧项为给定的 \(f \in L^2([0, 1])\) 定义了 \(L^2([0, 1])\) 上的一个连续线性形式：

```
\(\ell : v \in L^2([0, 1]) \mapsto \int_0^1 f(x)v(x) \, dx.\)
```

[2.8] 中的左侧项定义了一个双线性形式 \(a : (u, v) \mapsto a(u, v)\)，它满足

- 连续性关系 \(|a(u, v)| \leq \lambda \|u\|_{L^2} \|v\|_{L^2} + K \| \frac{d}{dx} u \|_{L^2} \| \frac{d}{dx} v \|_{L^2}\)；
- 强制性关系 \(a(u, u) = \lambda \int_0^1 |u|^2 dx + \int_0^1 k(x) |\frac{d}{dx} u|^2 dx \geq \lambda \|u\|_{L^2}^2 + \kappa \| \frac{d}{dx} u \|_{L^2}^2\)。

请注意，\(a(u, u) \ge 0\) 且 \(a(u, u)\) 当且仅当 \(u(x) = 0\) 对 \(\Omega\) 中几乎所有 \(x\) 成立时才为零。最后的评论即使在 \(\lambda = 0\) 的情况下也适用；事实上，从 \(a(u, u) = 0\)，我们推断 \(\frac{d}{dx}u(x) = 0\) 对 \(]0, 1[\) 中几乎所有 \(x\) 为零，因此 \(x \mapsto u(x)\) 是一个常数函数。然而，Dirichlet 条件 \(u(0) = 0 = u(1)\) 意味着这个常数是 0。困难在于构建一个适当的函数框架来利用这些观察。

我们推导出的表达式如果函数 \(u\) 和 \(v\) 及其导数是平方可积的，则可能有意义。请注意，\(\ell(v)\) 和 \(a(u, v)\) 定义良好，即使对于不连续的函数 \(f\) 和 \(k\) 也是如此。这些考虑首先引导我们推广导数的概念。如果 \(u\) 是一个正则函数，例如 \(C^\infty(]0, 1[)\) 类，通过分部积分，我们显然有 \(\int_0^1 \frac{d}{dx}u(x)\varphi(x) dx = - \int_0^1 u(x) \frac{d}{dx}\varphi(x) dx$，对所有 \(\varphi \in C_c^\infty(]0, 1[)\) 成立。我们使用右侧表达式来定义函数 \(u \in L^2(]0, 1[)\) 的导数，将其视为作用于函数 \(\varphi \in C_c^\infty(]0, 1[)\) 的线性形式。函数 \(u \in H^1(]0, 1[)\) 是 \(L^2(]0, 1[)\) 的元素，使得存在一个 \(C > 0$，对所有 \(\varphi \in C_c^\infty(]0, 1[)\) 满足估计 \(\left| \int_0^1 u(x) \frac{d}{dx}\varphi(x) dx \right| \le C \|\varphi\|_{L^2}\)。根据 Riesz 引理，这个估计意味着我们可以将 \(u\) 的导数与 \(L^2(]0, 1[)\) 的一个元素识别。我们令 \(H^1(]0, 1[)\) 表示满足该性质的函数 \(u \in L^2(]0, 1[)\) 的空间。更一般地，我们可以通过要求对连续导数具有可积性性质来定义一族空间，即 *索博列夫空间*。我们定义 \(H_0^1(]0, 1[)\) 为 \(C_c^\infty(]0, 1[)\) 关于范数

```
\|u\|_{H^1} = \sqrt{\|u\|_{L^2}^2 + \|\frac{d}{dx}u\|_{L^2}^2}.
```

的完备化。空间 \(H^1(0, 1]\) 是从 \(C^\infty(]0, 1[)\) 关于相同范数完成的。空间 \(H^1(]0, 1[)\) 和 \(H_0^1(]0, 1[)\) 以及范数 \(\|\cdot\|_{H^1}\) 是 Hilbert 空间。一个微妙的问题是关于在域边界处赋予这些函数的痕迹的含义（因为我们回顾 \(L^2\) 中的函数仅在几乎处处定义）。在一维中，通过注意该空间 \(H^1\) 的元素实际上是连续函数（或者更准确地说，它们承认一个连续代表元）来克服这一困难。

## 引理 2.1 (索博列夫嵌入定理 (1D)).– 设 \(u \in H^1(]0, 1[)\)。那么，\(u \in C^0(]0, 1[)\)。（此外，存在一个 \(C > 0$，使得对所有 \(u \in H^1(]0, 1[)$，我们有

```
\|u\|_{L^\infty} \le C \|u\|_{H^1}. \quad \text{[2.9]}
```

## 引理 2.2 (庞加莱引理 (1D)).– 设 \(u \in H_0^1(]0, 1[)$，则我们有以下估计：

```
\|u\|_{L^\infty} \le \left\| \frac{d}{dx}u \right\|_{L^2}, \quad \|u\|_{L^2} \le C \left\| \frac{d}{dx}u \right\|_{L^2}.
```

其中 \(C > 0$ 不依赖于 \(u$。





### 证明.– 设 \(\varphi \in C^\infty([0, 1])\). 我们可以写成

\[
\varphi(x) - \varphi(y) = \int_y^x \frac{d}{d\xi} \varphi(\xi) d\xi.
\]

柯西–施瓦茨不等式导出

\[
|\varphi(x) - \varphi(y)| \le \left| \int_y^x \frac{d}{d\xi} \varphi(\xi) d\xi \right| \le \sqrt{|x-y|} \sqrt{\int_0^1 \left| \frac{d}{d\xi} \varphi(\xi) \right|^2 d\xi} \le \sqrt{|x-y|} \|\varphi\|_{H^1}.
\]

由于 \(C^\infty([0, 1])\) 在 \(H^1([0, 1])\) 中稠密，我们将此关系扩展到 \(H^1([0, 1])\) 的函数，从而证明了它们的连续性：\(H^1([0, 1]) \subset C^0([0, 1])\). 最后的估计还蕴含一个更强的结论：\(H^1([0, 1])\) 在 \(C^0([0, 1])\) 中的嵌入是紧的。确实，如果 \((u_n)_{n \in \mathbb{N}}\) 是 \(H^1([0, 1])\) 中的有界序列，那么存在 \(C > 0\)，使得对所有 \(n \in \mathbb{N}\)、\(x, y \in [0, 1]\)，都有 \(|u_n(x) - u_n(y)| \le C \sqrt{|x-y|}\)。因此，序列 \((u_n)_{n \in \mathbb{N}}\) 在 \([0, 1]\) 上是一致连续的。估计 (2.9) 表明它也是一致有界的。因此，阿泽拉–阿斯科利定理 [GOU 11, 定理 7.49] 蕴含 \((u_n)_{n \in \mathbb{N}}\) 在 \(C^0([0, 1])\) 上是紧的。

为了证明 [2.9]，我们将使用对偶性论证。设 \(\varphi \in C_c^\infty([0, 1])\). 我们引入一个辅助函数 \(\theta \in C^\infty([0, 1])\)，使得对所有 \(x \in [0, 1]\) 有 \(0 \le \theta(x) \le 1\)，对 \(x \in [3/4, 1]\) 有 \(\theta(x) = 1\)，对 \(x \in [0, 1/4]\) 有 \(\theta(x) = 0\)。因此我们写

\[
\psi(x) = \int_0^x \varphi(y) dy - \theta(x) \int_0^1 \varphi(y) dy.
\]

我们有

\[
\psi \in C_c^\infty([0, 1]), \quad |\psi(x)| \le K \|\varphi\|_{L^1}
\]

（对于某个依赖于辅助函数 \(\theta\) 的常数 \(K > 0\)）。对于 \(u \in H^1([0, 1])\)，我们得到

\[
\left| \int_0^1 u(x) \varphi(x) dx \right| = \left| \int_0^1 u(x) \frac{d}{dx} \psi(x) dx + \int_0^1 \varphi(y) dy \int_0^1 u(x) \frac{d}{dx} \theta(x) dx \right| = \left| \int_0^1 \frac{d}{dx} u(x) \psi(x) dx + \int_0^1 \varphi(y) dy \int_0^1 u(x) \frac{d}{dx} \theta(x) dx \right| \le (K + \|\theta\|_{H^1}) \|u\|_{H^1} \|\varphi\|_{L^1}.
\]

因此，$u$ 等价于 \(L^1([0, 1])\) 上的一个连续线性泛函，进而，根据 Riesz 定理 [GOU 11, 定理 4.37]，等价于 \(L^\infty([0, 1])\) 中的一个函数，其范数满足 [2.9]。

为了证明引理 2.2，考虑 \(\varphi \in C_c^\infty([0, 1])\). 由于 \(\varphi(0) = 0\)，我们得到估计 \(|\varphi(x)| \le \|\frac{d}{dx}\varphi\|_{L^2}\). \(\square\)

有了这个陈述，我们可以回到用 [2.8] 引入的连续性和强制性关系：对于所有 \(\lambda \ge 0\)，包括 \(\lambda = 0\) 的情况，得益于引理 2.2，存在常数 \(m(\lambda), M(\lambda) > 0\)，使得对所有 \(u, v \in H_0^1([0, 1])\)，都有

\[
|a(u, v)| \le M(\lambda) \|u\|_{H^1} \|v\|_{H^1}, \quad a(u, u) \ge m(\lambda) \|u\|_{H^1}^2.
\]

现在可以应用 Lax–Milgram 定理，并使我们能够证明

## 定理 2.1.– 对于所有 \(\lambda \ge 0\) 和所有 \(f \in L^2([0, 1])\), 带有齐次 Dirichlet 边界条件的问题 [2.2] 有一个唯一解 \(u \in H_0^1([0, 1])\)，其意义在于对于所有 \(v \in H_0^1([0, 1])\)，都有 \(a(u, v) = \ell(v)\). 注意

\[
\|u\|_{H^1} \le \frac{1}{m(\lambda)} \|f\|_{L^2}.
\]

该估计可以通过在变分公式中简单取 \(v = u\) 得到，从而 \(m(\lambda)\|u\|^2 \le a(u, u) = \ell(u) \le \|f\|_{L^2} \|u\|_{L^2} \le \|f\|_{L^2} \|u\|_{H^1}\). 当我们使用 Neumann 边界条件 \(\frac{d}{dx}u(0) = 0 = \frac{d}{dx}u(1)\) 时，问题的性质会有所不同。假设 \(u\) 是满足这些边界条件的 \(Lu - \frac{d}{dx}(k\frac{d}{dx}u) = f\) 的一个相当规则的解，且分部积分是有效的，我们得到对于所有 \(v \in C^\infty([0, 1])\)，都有 \(a(u, v) = \ell(v)\)，使用相同的双线性形式 \(a\) 和在 \(H^1([0, 1])\) 上定义的线性形式 \(\ell\)。在这里，我们不要求测试函数 \(v\) 在 \(x = 0\) 和 \(x = 1\) 处消失：分部积分的边界项相互抵消，得益于 Neumann 条件。对于 \(\lambda > 0\)，我们验证 Lax–Milgram 定理在空间 \(H^1([0, 1])\) 中仍然适用，这使我们能够将定理 2.1 扩展到这种情况。

## 定理 2.2.– 对于所有 \(\lambda > 0\) 和所有 \(f \in L^2([0, 1])\), 带有齐次 Neumann 条件的问题 [2.2] 有一个唯一解 \(u \in H^1([0, 1])\)，其意义在于对于所有 \(v \in H^1([0, 1])\)，都有 \(a(u, v) = \ell(v)\).

对于 \(\lambda = 0\)，我们可以看到形式 \(a\) 的强制性失效。特别是，注意 \(\|\frac{d}{dx}v\|_{L^2} = 0\) 意味着 \(x \mapsto u(x)\) 是一个常数函数，但边界条件并不意味着这个常数是 0。事实上，问题 $-(ku')' = f$，伴随 \(u'(0) = 0 = u'(1)\)，有无穷多个解：如果 \(u\) 是一个解，那么对于所有 \(C \in \mathbb{R}\)，\(x \mapsto u(x) + C\) 也是一个解。我们还观察到，该方程只有在右边 $f$ 满足兼容性条件 \(\int_0^1 f(x) dx = 0\) 时才有意义。确实，当对方程进行积分时，这个条件是边界条件的结果。在周期性情况下，我们遇到类似的困难：带有 1-周期性条件的问题 $-(ku')' = f$ 在 \(L^2_\#(0, 1)\) 中没有唯一解，其中符号 \(\#\) 表示 1-周期性条件，因为常数函数是齐次方程（\(f = 0\)）的解。此外，通过形式地对方程积分，我们意识到右端项必须平均为零才能使问题有意义。因此，我们将寻找一个也平均为零的解。周期性问题可以通过傅里叶分析来理解，我们将展示如何克服这些困难。我们引入傅里叶系数，对于 \(n \in \mathbb{Z}\),

\[
\widehat{u}_n = \int_0^1 u(x) e^{-2i\pi nx} \, dx,
\]

并将 \(u \in L^2_\#\) 与级数 \(\sum_{n \in \mathbb{Z}} \widehat{u}_n e^{2i\pi nx}\) 关联（收敛在 \(L^2\) 意义下，参见 [GOU 11, 第 5.3 & 5.4 节]）。此外，其导数与级数 \(\sum_{n \in \mathbb{Z} \setminus \{0\}} 2i\pi n \widehat{u}_n e^{2i\pi nx}\) 关联。在此背景下，我们定义 Sobolev 空间

\[
H^1_\# = \{ u \in L^2_\#, (\widehat{u}_n)_{n \in \mathbb{Z}} \in \ell^2 \text{ and } (n\widehat{u}_n)_{n \in \mathbb{Z}} \in \ell^2 \}
\]

它确实是一个由以下范数定义的 Hilbert 空间

\[
\|u\|_{H^1}^2 = \sum_{n \in \mathbb{Z}} (1 + 4\pi^2 n^2) |\widehat{u}_n|^2.
\]

我们写

\[
H^1_{0, \#} = \{ u \in H^1_\#, \widehat{u}(0) = 0 \}
\]

它是 \(H^1_\#\) 的一个闭子空间。因此，我们有以下 Poincaré 不等式，在此背景下它类似于引理 2.2

如果 \(\widehat{u}_0 = \int_0^1 u(x) dx = 0\)，那么

\[
\|u(x)\|_{L^2}^2 = \sum_{n \in \mathbb{Z}} |\widehat{u}_n|^2 \le \sum_{n \in \mathbb{Z} \setminus \{0\}} 4\pi^2 n^2 |\widehat{u}_n|^2 = \left\| \frac{d}{dx} u(x) \right\|_{L^2}^2.
\]

（关于此类陈述的其他变体，读者也可参阅附录 3 中给出的应用。）这一观察使我们能够在周期性情况下应用 Lax-Milgram 定理。

## 定理 2.3.– 对于所有 \(\lambda > 0\) 和所有 \(f \in L^2_\#\), 带有周期性条件的问题 (2.2) 有一个唯一解 \(u \in H^1_\#\)，其意义在于对于所有 \(v \in H^1_\#\)，都有 \(a(u, v) = \ell(v)\). 如果 \(\lambda = 0\)，对于所有 \(f \in L^2_\#\) 且满足 \(\bar{f}(0) = 0\)，带有周期性条件的问题 (2.2) 有一个唯一解 \(u \in H^0_\#\)，其意义在于对于所有 \(v \in H^0_\#\)，都有 \(a(u, v) = \ell(v)\).

回到带有 Neumann 条件的问题 [2.2]，我们必须找到一种技术手段来消除常数解，就像在周期性情况下通过引入 \(H^0_\#\) 所做的那样。这涉及引入适当的商空间，随后转化为方程的数值处理。

Dirichlet 问题的变分公式也使我们能够证明最大原理。

## 提议 2.1.– 设 \(\lambda \ge 0\). 设 \(f\) 为一个可测函数，使得对几乎所有 \(x \in ]0, 1[\)，都有 \(0 \le f(x) \le M < \infty\). 那么，[2.2] 的解 \(u \in H^1_0(]0, 1[)\) 满足几乎所有 \(x \in ]0, 1[\) 处的 \(0 \le u(x) \le M/\lambda\).

### 证明.– 设 \(\Psi : \mathbb{R} \to \mathbb{R}\) 为一个 \(C^1\) 函数，使得 \(\Psi(0) = 0\) 且 \(\Psi' \in L^\infty(\mathbb{R})\). 假设

\[
\Psi(u) \in H^1_0(0, 1), \quad \frac{d}{dx}\Psi(u) = \Psi'(u) \frac{d}{dx}u,
\]

我们可以在 [2.8] 中取 \(v = \Psi(u)\) 以得到

\[
\lambda \int_0^1 \Psi(u)u dx + \int_0^1 \Psi'(u) \left| \frac{d}{dx}u \right|^2 dx = \int_0^1 f \Psi(u) dx.
\]

我们选择函数 \(\Psi\) 使得 \(\Psi\) 在 \(]-\infty, 0[\) 上严格递增，且对 \(z \ge 0\) 有 \(\Psi(z) = 0\). 由于 \(\Psi(u) \le 0\)、\(u\Psi(u) \ge 0\) 且 \(\Psi'(u) \ge 0\)，如果 \(f\) 为正，那么对于这样的函数我们得到

\[
0 \le \lambda \int_0^1 \Psi(u)u dx + \int_0^1 \Psi'(u) \left| \frac{d}{dx}u \right|^2 dx = \int_0^1 f \Psi(u) dx \le 0.
\]

我们区分以下两种情况：

- \(\lambda > 0\): 在这种情况下，\(u\Psi(u) = 0\) 几乎处处成立，这意味着几乎所有 \(x \in ]0, 1[\) 处都有 \(u(x) \ge 0\);

- \(\lambda = 0\): 在这种情况下，我们写 \(Z(s) = \int_0^s \sqrt{\Psi'(\sigma)} d\sigma\). 注意对于所有 \(s \ge 0\) 有 \(Z(s) = 0\)，对于所有 \(s < 0\) 有 \(Z(s) < 0\). 从这些操作中可以得出，\(\Psi(u(x)) \left| \frac{d}{dx}u(x) \right|^2 = \left| \frac{d}{dx} Z(u(x)) \right|^2\) 几乎处处消失。现在，\(Z(u) \in H^1_0(0, 1)\) 和 Poincaré 不等式因此蕴含 \(Z(u(x)) = 0\)，所以几乎所有 \(x \in ]0, 1[\) 处都有 \(u(x) \ge 0\).





将 \( u \) 从上方界定是用相同的论证完成的，在此情况下考虑一个函数 \( \Psi_k \)，它在 \( ]-\infty, k] \) 上消失，并在 \( [k, +\infty[ \) 上严格递增。我们记 \( M = \|f\|_\infty \) 并注意到 \( \Psi_{M/\lambda}(0) = 0 \)，因此 \( \Psi_{M/\lambda}(u) \in H_0^1([0, 1]) \)。我们 thus 获得

\[
\lambda \int_0^1 \Psi_{M/\lambda}(u)(u - M/\lambda) \, dx + \int_0^1 \Psi_{M/\lambda}(u) \left| \frac{d}{dx} u \right|^2 \, dx \ge 0
\]
\[
= \int_0^1 (f - M) \Psi_{M/\lambda}(u) \, dx \le 0
\]

我们推断 \( x \mapsto \Psi_{M/\lambda}(u(x))(u(x) - M/\lambda) \) 在所有 \( ]0, 1[ \) 上消失，因此 \( u(x) \le M/\lambda \)。每当 \( \lambda = 0 \) 时，我们仍然可以证明 \( \|u\|_\infty \le C \|f\|_\infty \)，对于某个常数 \( C > 0 \)，这是引理 2.1 和定理 2.1 的结果。

仍需证明 [2.10]。问题在于将链式法则公式扩展到 \( H^1 \) 中的函数。让我们首先考虑 \( \phi \in C_c^\infty([0, 1]) \)。那么，\( \Psi(\phi) \in C_c^1([0, 1]) \) 满足 \( \frac{d}{dx} \Psi(\phi) = \Psi'(\phi) \frac{d}{dx} \phi \)。令 \( u \in H_0^1([0, 1]) \) 且 \( (\phi_n)_{n \in \mathbb{N}} \) 为 \( C_c^\infty([0, 1]) \) 的元素序列，在 \( H_0^1([0, 1]) \) 中收敛于 \( u \)。特别是，\( (\phi_n)_{n \in \mathbb{N}} \) 在 \( L^2([0, 1]) \) 中收敛于 \( u \)，并且即使涉及提取子序列，我们可以假设对于几乎所有 \( x \in ]0, 1[ \) 有 \( \lim_{n \to \infty} \phi_n(x) = u(x) \)，并且函数 \( \phi_n \) 被一个平方可积函数主导（参见 [GOU 11, lemma 3.31]）。由于 \( |\Psi(\phi_n) - \Psi(u)| \le \|\Psi'\|_\infty |\phi_n - u| \)，可知 \( \Psi(\phi_n) \) 在 \( L^2([0, 1]) \) 中收敛于 \( \Psi(u) \)。此外，\( \Psi'(\phi_n) \) 几乎处处收敛于 \( \Psi'(u) \) 并在 \( L^\infty([0, 1]) \) 上保持一致有界。最后，\( \frac{d}{dx} \phi_n \) 在 \( L^2([0, 1]) \) 中收敛于 \( \frac{d}{dx} u \)。可知乘积 \( \Psi'(\phi_n) \frac{d}{dx} \phi_n \) 在 \( L^2([0, 1]) \) 中收敛于 \( \Psi'(u) \frac{d}{dx} u \)。令 \( \eta \in C_c^\infty([0, 1]) \)。我们有

\[
- \int_0^1 \Psi'(\phi_n) \frac{d}{dx} \eta \, dx = \int_0^1 \Psi'(\phi_n) \frac{d}{dx} \phi_n \, \eta \, dx
\]
\[
\xrightarrow{n \to \infty} - \int_0^1 \Psi(u) \frac{d}{dx} \eta \, dx = \int_0^1 \Psi'(u) \frac{d}{dx} u \, \eta \, dx
\]

这意味着 \( \frac{d}{dx} \Psi(u) = \Psi'(u) \frac{d}{dx} u \in L^2([0, 1]) \)。

### 2.1.2. 辐射传输问题

为了说明所引入的概念，我们将考虑以下非线性问题：

\[
\left\{\begin{array}{ l } \sigma T^4(x) - \frac{d^2}{dx^2} T(x) = \sigma T_{ref}^4(x) \quad \text{当 } 0 < x < 1, \\ T(0) = 0 = T(1). \end{array}\right. \text{ [2.11]}
\]

该方程也源于热科学的问题。源 \( f = \sigma(T_{ref}^4 - T^4) \) 描述了在温度 \( T \) 下的辐射能量传递：该介质在温度 \( T_{ref} \) 下发射能量，并吸收与温度 \( T \) 相关的环境能量。非线性与斯特凡-玻尔兹曼发射定律有关。确实，一个物体以电磁辐射的形式发射和吸收能量，其频率分布取决于温度。更具体地说，这种能量以光子流的形式发射或吸收，其分布遵循普朗克定律

\[
I(x, \nu) = \frac{2h}{c^2} \frac{\nu^3}{e^{h\nu/kT(x)} - 1}.
\]

这里，\( \nu > 0 \) 是发射或吸收的光子频率，\( h \) 是普朗克常数，\( k \) 是玻尔兹曼常数，\( c \) 是光速。总能量通过对频率求和得到

\[
E(x) = \int_0^\infty I(x, \nu) d\nu = \frac{2k^4}{c^2 h^3} T(x)^4 \int_0^\infty \frac{\mu^3}{e^\mu - 1} d\mu.
\]

其中我们使用了变量代换 \( \mu = \frac{h\nu}{kT} \)。为了计算出现在此表达式中的积分，我们使用级数展开

\[
\frac{1}{e^\mu - 1} = e^{-\mu} \times \frac{1}{1 - e^{-\mu}} = e^{-\mu} \sum_{n=0}^\infty e^{-n\mu} = \sum_{n=1}^\infty e^{-n\mu}.
\]

根据 Fubini 定理，并且由于表达式非负，我们可以交换求和与积分，并将其写为

\[
E(x) = \frac{2k^4}{c^2 h^3} T(x)^4 \times \sum_{n=1}^\infty \int_0^\infty \mu^3 e^{-n\mu} d\mu.
\]

经过三次连续的分部积分，我们得到

\[
E(x) = \frac{2k^4}{c^2 h^3} T(x)^4 \times \sum_{n=1}^\infty \frac{6}{n^3} \int_0^\infty e^{-n\mu} d\mu = \frac{2k^4}{c^2 h^3} T(x)^4 \times 6 \sum_{n=1}^\infty \frac{1}{n^4}.
\]

我们通过识别函数 \( \psi : x \in [0, 1] \mapsto x(1-x) \) 的傅里叶系数来表示这个最后的和，该函数在 \( \mathbb{R} \) 上通过 1-周期性扩展。确实，我们发现

\[
\widehat{\psi}(0) = \int_0^1 x(1-x) dx = 1/2 - 1/3 = 1/6.
\]

并且对于 \( k \neq 0 \)

\[
\widehat{\psi}(k) = \int_0^1 x(1-x)e^{-2i\pi kx} dx = \int_0^1 (1-2x)\frac{e^{-2i\pi kx}}{2i\pi k} dx = \int_0^1 \frac{e^{-2i\pi kx}}{-2(i\pi k)^2} dx = \frac{1}{2\pi^2 k^2}.
\]

由此可得

\[
\|\psi\|_{L_2}^2 = \int_0^1 x^2(1-x)^2 dx = \frac{1}{30} = \sum_{k=-\infty}^{\infty} |\widehat{\psi}(k)|^2 = |\widehat{\psi}(0)|^2 + 2\sum_{k=1}^{+\infty} |\widehat{\psi}(k)|^2 = \frac{1}{36} + \frac{1}{2\pi^4} \sum_{k=1}^{+\infty} \frac{1}{k^4}
\]

因此 \(\sum_{k=1}^{+\infty} \frac{1}{k^4} = \frac{\pi^4}{90}\)。最后，我们得到 \(E(x) = \sigma T(x)^4\)，其中 \(\sigma = \frac{2\pi^4 k^4}{15 c^2 h^3}\)，即斯特凡-玻尔兹曼常数。

#### 2.1.2.1. 存在性下的唯一性

假设存在 \(H_0^1([0, 1])\) 中的两个解，我们将其记为 \(T\) 和 \(S\)。特别是，根据引理 2.1，这些函数是连续的。那么，我们有

\[
\sigma(T^4 - S^4) - \frac{d^2}{dx^2}(T - S) = 0,
\]

其中 \(T(0) = S(0) = 0 = T(1) = S(1)\)。我们乘以 \(T - S\) 并在 \([0, 1]\) 上积分以得到

\[
\sigma \int_0^1 (T^4 - S^4)(T - S) dx + \int_0^1 |\frac{d}{dx}(T - S)|^2 dx = 0.
\]

现在，\((T^4 - S^4)(T - S)\) 是一个非负量。由此可得 \(T(x) = S(x)\) 在 \([0, 1]\) 上几乎处处成立。

#### 2.1.2.2. 先验估计

为了与物理解释一致，我们期望有 \(T \ge 0\)。为了确保此属性，我们将方程改写为形式

\[
\sigma f(T) - \frac{d^2}{dx^2}T = \sigma T_{ref}^4, \text{ [2.12]}
\]

其中

\[
f(T) = |T|^3 T.
\]

我们如同在命题 2.1 的证明中那样进行。如果 \( T \in H_0^1([0, 1]) \) 是 [2.12] 的解，那么我们有

\[
\sigma \int_0^1 f(T)\Psi(T) \, \mathrm{d}x + \int_0^1 \Psi'(T) \left| \frac{\mathrm{d}}{\mathrm{d}x} T \right|^2 \, \mathrm{d}x = \int_0^1 \sigma T_{\text{ref}}^4 \Psi(T) \, \mathrm{d}x
\]

对于 \(\Psi\) 在 \( C^1 \) 中，使得 \(\Psi(0) = 0\) 且 \(\Psi\) 有界。首先，我们取 \(\Psi\) 递增，使得对于所有 \( z < 0 \) 有 \( z \Psi(z) > 0 \) 且如果 \( z \ge 0 \) 则 \(\Psi(z) = 0\)，我们有 \( f(T)\Psi(T) \ge 0 \) 而 \( \sigma T_{\text{ref}}^4 \Psi(T) \le 0 \) 因为 \( \sigma T_{\text{ref}} \ge 0 \)。由此可得 \( T(x) \ge 0 \)，所以 \( T \) 确实满足 [2.11]。接下来，我们记 \( M = \|T_{\text{ref}}\|_\infty \) 并考虑 \(\Psi_M\)，使得对于 \( z \le M \) 有 \(\Psi_M(z) = 0\) 且对于 \( z > M \) 有 \(\Psi_M(z) > 0\)。因此，

\[
\sigma \int_0^1 \underbrace{(f(T) - M^4)}_{\ge 0} \Psi_M(T) \, \mathrm{d}x + \int_0^1 \underbrace{\Psi_M(T) \left| \frac{\mathrm{d}}{\mathrm{d}x} T \right|^2}_{\ge 0} \, \mathrm{d}x = \sigma \int_0^1 (T_{\text{ref}}^4 - M^4) \Psi_M(T) \, \mathrm{d}x \le 0,
\]

这使我们能够得出结论：\( T(x) \le M \) 在 \( ]0, 1[ \) 上满足。

#### 2.1.2.3. 解的存在性

我们构造 (2.11) 的一个解作为映射 \(\Phi : T \mapsto \mathscr{F}\) 的定点，其中 \(\mathscr{F}\) 是线性问题的解

\[
\sigma T^3 \mathscr{F} - \frac{\mathrm{d}^2}{\mathrm{d}x^2} \mathscr{F} = \sigma T_{\text{ref}}^4 \quad \text{当 } 0 < x < 1
\]

伴有 Dirichlet 边界条件。定点的存在性是关于 *紧映射* 的一般陈述的结果，详见附录 4。我们首先回顾以下定义。

**定义 2.1.** 设 \( E \) 和 \( F \) 为两个赋范向量空间。我们说一个（线性或非线性）映射 \( f : \mathcal{A} \subset E \to F \) 是 *紧的* 如果对于每个有界集 \( B \subset \mathcal{A} \)，\( f(B) \) 是 \( F \) 的一个紧集。换句话说，对于每个在 \( \mathcal{A} \) 中有界的序列 \( (x_n)_{n \in \mathbb{N}} \)，我们可以提取一个子序列 \( (x_{n_k})_{k \in \mathbb{N}} \)，使得 \( (f(x_{n_k}))_{k \in \mathbb{N}} \) 在 \( F \) 中收敛。

**定理 2.4** (Schauder 定理). 设 \( B \) 为赋范向量空间 \( E \) 中一个非空、凸、闭和有界的集合。此外，设 \( f : B \to B \) 为一个连续且紧的映射。那么，\( f \) 在 \( B \) 中有一个定点。





我们寻求在集合中找到映射 \(\Phi\) 的不动点

\(\mathscr{C} = \{ u \in C^0([0, 1]), u(0) = 0 = u(1), 0 \le u(x) \le R \text{ for all } x \in [0, 1] \}\)

其中 \(R > 0\) 是一个稍后将确定的常数。这是 \(C^0([0, 1])\) 上的一个非空、凸、闭且有界集合。直接应用 Lax-Milgram 定理（它复现了定理 2.1 和命题 2.1 的证明）确保对于所有 \(T \in \mathscr{C}\)，我们确实可以定义一个唯一的函数 \(\Phi(T) = \mathscr{T} \in H_0^1([0, 1])\)，该函数为正，并且根据引理 2.1，在 \([0, 1]\) 上也是连续的。而且，我们有

\(\sigma \int_0^1 |T'|^2 |\mathscr{T}|^2 \, dx + \int_0^1 \left| \frac{d}{dx} \mathscr{T} \right|^2 \, dx = \sigma \int_0^1 T_{\text{ref}}^4 \mathscr{T} \, dx.\)

左侧第一项的积分非负，而右侧项可以通过柯西-施瓦茨不等式，然后通过庞加莱引理 2.2，从上方界定为 \(\sigma \| T_{\text{ref}}^4 \|_{L^2} \| \mathscr{T} \|_{L^2} \le C \sigma \| T_{\text{ref}}^4 \|_{L^2} \| \frac{d}{dx} \mathscr{T} \|_{L^2}\)。我们可以推断出

\(\| \mathscr{T} \|_{L^\infty} \le \sqrt{\int_0^1 \left| \frac{d}{dx} \mathscr{T} \right|^2 \, dx} \le C \sigma \| T_{\text{ref}}^4 \|_{L^2},\)

使用引理 2.2。因此，当 \(R \ge C \sigma \| T_{\text{ref}}^4 \|_{L^2}\) 时，\(\Phi\) 确实是 \(\mathscr{C}\) 到其自身的映射。事实上，这个论证也表明对于所有 \(T \in \mathscr{C}\)，解 \(\Phi(T) = \mathscr{T}\) 的 \(H^1\) 范数从上方由 \(R\) 界定。正如在引理 2.1 的证明中所述，根据（阿斯柯利-阿尔泽拉定理），\(\Phi\) 是 \(\mathscr{C}\) 到 \(\mathscr{C}\) 的一个 _紧_ 映射。剩下要证明的是 \(\Phi\) 是连续的，以便通过使用 Schauder 定理得出结论：存在一个 \(T \in \mathscr{C}\)，使得 \(\Phi(T) = T\)，因此它是 (2.12)（以及 (2.11）！）的非负解。

更一般地，我们考虑一组非负连续函数的序列 \((\lambda_n)_{n \in \mathbb{N}}\)，使得 \(\lambda_n\) 在 \([0, 1]\) 上一致收敛到 \(\lambda\)。我们将其与方程的解序列 \((u_n)_{n \in \mathbb{N}}\) 关联起来

\(\lambda_n u_n - \frac{d^2}{dx^2} u_n = f \quad \text{for } 0 < x < 1\)

伴有 Dirichlet 边界条件，其中 \(f \in L^2([0, 1])\)。我们令 \(u\) 表示与极限 \(\lambda\) 相关问题的解。这些函数是 \(H_0^1([0, 1])\) 的元素，并且我们有

\(\int_0^1 \lambda_n |u_n - u|^2 \, dx + \int_0^1 \left| \frac{d}{dx} (u_n - u) \right|^2 \, dx = \int_0^1 (\lambda - \lambda_n) u (u_n - u) \, dx\)

\(\le \| \lambda_n - \lambda \|_{L^\infty} \| u \|_{L^2} \| u_n - u \|_{L^2}.\)

根据引理 2.1 和引理 2.2，可得

$$ ||u_n - u||_{L^\infty} \le \left\| \frac{d}{dx}(u_n - u) \right\|_{L^2} \le C ||u||_{L^2} |\lambda_n - \lambda|_{L^\infty}, $$

这证明了 $u_n$ 在 $H^1$ 中收敛到 $u$ 并在 $C^0$ 中收敛。

#### 2.1.2.4. 射击法

与我们在引言中研究的示例不同，问题 (2.11) 的解没有简单的表达式。我们将寻求使用射击法对其进行近似。为了证明该方法的有效性，我们将使用我们已知的关于解的一些信息。确实，我们知道所需的解 $T$ 从上方由某个常数 $M > 0$ 界定。此外，我们将用以下内容替换非线性项 $\sigma T^4$

$$ f_M(T) = \begin{cases} \sigma T^4 & \text{if } |T| \le M, \\ M^4 + \zeta_M(T) & \text{if } |T| \ge M, \end{cases} $$

其中 \(\zeta_M\) 是 \(C^\infty\) 类的函数，满足 \(0 \le \zeta_M(z) \le 1\)、\(\zeta_M(0) = 0\)、\(0 \le \zeta'_M(z) \le C_M\) 且 \(f_M\) 是 \(C^\infty\)。这种修改仅具有技术优势：通过对带有 Dirichlet 边界条件的 \(f_M(u) - \frac{d^2}{dx^2}u = \sigma T_{ref}^4\) 的解采用上述估计分析，我们可以证明 \(0 \le u(x) \le M\)。考虑微分系统

$$ \frac{d}{dt} \binom{T}{S}(t) = \binom{S(t)}{f_M(T(t)) - \sigma T_{ref}^4}. $$

假设 \(t \mapsto T_{ref}(t)\) 是连续的，映射

$$ \begin{aligned} F : [0, 1] \times \mathbb{R} \times \mathbb{R} &\to \mathbb{R}^2 \\ (t, X, Y) &\mapsto \binom{Y}{f_M(X) - (\sigma T_{ref}^4(t))} \end{aligned} $$

确实在变量 $X, Y$ 上是连续的且一致 Lipschitz 连续。对于所有 \(\alpha \in \mathbb{R}\)，该系统因此在 \([0, 1]\) 上具有一个唯一解 \((T_\alpha, S_\alpha) : [0, 1] \to \mathbb{R}^2\)，满足柯西数据 \(T_\alpha(0) = 0\)、\(S_\alpha(0) = \alpha\)。射击法涉及寻找 \(\hat{\alpha}\)，使得 \(T_\alpha(1) = 0\)。根据微分系统解对数据的连续性（例如，参见 [ARN 88, Chapter 4, section 31] 或 [BEN 10, lemma II.3]），映射 \(\alpha \mapsto T_\alpha(1)\) 是连续的。更具体地说，格朗沃尔引理表明 \(|T_\alpha(1) - T_\beta(1)| \le e^{L|\alpha - \beta|}\)，其中 \(L\) 表示函数 \(F\) 的 Lipschitz 常数。剩下要证明的是 \(T_\alpha(1)\) 可以取负值和正值。一方面，我们有

$$ T''_\alpha(t) = f_M(T_\alpha(t)) - \sigma T_{ref}^4 \ge -\sigma T_{ref}^4 \ge -\sigma M^4 $$

so

\( T'_\alpha(t) \ge \alpha - \sigma M^4 t \)

then

\( T_\alpha(t) \ge \alpha t - \sigma M^4 \frac{t^2}{2} \)

由此可见，当 \(\alpha > \frac{\sigma M^4}{2}\) 时，\(T_\alpha(1) > 0\)。另一方面，使用相同的论证，我们得到

\( T''_\alpha(t) = f_M(T_\alpha(t)) - \sigma T_{ref}^4 \le f_M(T_\alpha(t)) \le \sigma M^4 + 1 \)

and finally

\( T_\alpha(t) \le \alpha t + (\sigma M^4 + 1) \frac{t^2}{2} \)

特别是，当 \(\alpha < \frac{-1 + \sigma M^4}{2}\) 时，\(T_\alpha(1) < 0\)。介值定理保证存在 \(\bar{\alpha}\)，使得 \(T_\alpha(1) = 0\)。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_174_0.png)

### 图 2.3. 使用射击法求解辐射传输问题：连续迭代

我们使用数据 \(\sigma = 1.4\) 和 \(T_{ref}(x) = 1 + \sin(3x + .5) + .3 * \ln(1.7 + x)\) 进行模拟。微分系统通过显式欧拉格式求解。我们得到 \(\bar{\alpha} = 8.1173\)。图 2.3 显示了一些迭代，图 2.4 显示了所得解的图像。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_175_0.png)

图 2.4. 使用射击法求解辐射传输问题：所得解

#### 2.1.2.5. 作为极小化问题的解释

将方程 (2.11) 解释为以下极小化问题的解也很有趣

\(\min \{ J(u), u \in H_0^1[0,1] \},\)

where \(J(u) = \int_0^1 \left( \frac{1}{2} \left| \frac{du}{dx}(x) \right|^2 + \sigma \left( \frac{|u|^5}{5} - u T_{\text{ref}}^4 \right)(x) \right) dx.\)

使用引理 2.1，我们将确认泛函 J 在 \(H_0^1[0,1]\) 上定义良好且严格凸。更具体地，我们注意到

\(J(u+h) - J(u) = \int_0^1 \left( \frac{du}{dx} \frac{dh}{dx}(x) + \sigma \left( |u|^3 u - T_{\text{ref}}^4 \right) h(x) \right) dx + R(u,h),\)

\(R(u,h) = \int_0^1 \left( \frac{1}{2} \left| \frac{dh}{dx}(x) \right|^2 + \sigma \int_0^1 (1-\theta) 4 |u + \theta h|^3 |h|^2(x) d\theta \right) dx\)

其中 \(\lim_{h \to 0} \frac{R(u,h)}{\|h\|_{H_0^1}} = 0\)。而且，

\(\mathscr{J}(u) \ge \int_0^1 \left( \frac{1}{2} \left| \frac{du}{dx}(x) \right|^2 - \sigma u T_{\text{ref}}^4(x) \right) dx \ge \|u\|_{H_0^1}(\|u\|_{H_0^1} - \sigma \|T_{\text{ref}}^4\|_{L^2}), \tag{2.13}\)

这意味着 \(\lim_{\|u\|_{H_0^1(0,1)} \to \infty} \mathscr{J}(u) = +\infty\)。从计算中我们推断 \(\mathscr{J}\) 存在最小值。确实，如果 \((u_n)_{n \in \mathbb{N}}\) 表示一个极小化序列，那么 \((\mathscr{J}(u_n))_{n \in \mathbb{N}}\) 在 \(\mathbb{R}\) 中有界。因此，序列 \((u_n)_{n \in \mathbb{N}}\) 在 \(L^5([0,1])\) 和可分希尔伯特空间 \(H_0^1([0,1])\) 中有界。因此它在这些空间中有一个弱收敛的子序列（参见 [GOU 11, corollary 7.32]）。我们可以假设 \(u_n \rightharpoonup T\) 在 \(L^5([0,1])\) 中弱收敛，且 \(\frac{du_n}{dx} \rightharpoonup \frac{dT}{dx}\) 在 \(L^2([0,1])\) 中弱收敛。我们使用凸性不等式

\(\int_0^1 \left| \frac{du_n}{dx} \right|^2 dx = \int_0^1 \left| \frac{d(u_n - u)}{dx} \right|^2 dx + 2 \int_0^1 \frac{du}{dx} \frac{d(u_n - u)}{dx} dx + \int_0^1 \left| \frac{du}{dx} \right|^2 dx \ge 2 \int_0^1 \frac{du}{dx} \frac{d(u_n - u)}{dx} dx + \int_0^1 \left| \frac{du}{dx} \right|^2 dx\)

和

\(\int_0^1 |u_n|^q dx \ge \int_0^1 |u|^q dx + q \int_0^1 |u|^{q-2} u (u_n - u) dx\)

其中 \(|u|^{q-2} u \in L^{q'}(0,1]\)，因为 \((q-1)q' = q\)。令 \(n \to \infty\)，我们因此得到 \(\lim_{n \to \infty} \mathscr{J}(u_n) \ge \mathscr{J}(T)\)，所以 \(T\) 是 \(\mathscr{J}\) 的一个极小化点。由于 \(\mathscr{J}\) 是严格凸的，该极小化点是唯一的。最后，(2.13) 表明极小化点 \(T\) 由以下特征描述

\(\int_0^1 \left( \frac{dT}{dx} \frac{dh}{dx}(x) + \sigma \left( (T)^3 T - T_{\text{ref}}^4 \right) h(x) \right) dx = 0\)

对于所有 \(h \in H_0^1(0,1]\)。换句话说，\(T\) 是 (2.12) 的解。

### 2.1.3. 多维问题的分析要素

2.1.1 节中详细介绍的方法可以适应更高维度。该分析涉及初步引入适当的函数空间。因此，我们将令 \(H^1(\Omega)\) 表示平方可积函数 \(u : \Omega \subset \mathbb{R}^p \to\) 的集合



$\mathbb{R}$，使得存在常数 $C > 0$，对于所有 $\varphi \in C_c^\infty(\Omega)$ 和所有 $i \in \{1, \ldots, D\}$，满足

$$\left|\int_\Omega u(x) \partial_{x_i} \varphi(x) \, \mathrm{d}x\right| \le C\|\varphi\|_{L^2(\Omega)}.$$

这使得我们可以通过对偶性定义 $u$ 的梯度，其分量 $\partial_{x_i} u$ 为 $L^2(\Omega)$ 的元素。该空间配备了范数

$$\|u\|_{H^1} = \left( \|u\|_{L^2}^2 + \sum_{i=1}^D \int_\Omega |\partial_{x_i} u|^2 \, \mathrm{d}x \right)^{1/2}$$

这使其成为一个希尔伯特空间。我们定义 $H_0^1(\Omega)$ 为 $C_c^\infty(\Omega)$ 关于该范数的完备空间。该空间可以解释为 $H^1(\Omega)$ 中“在 $\partial \Omega$ 上消失”的函数集合。除非明确指定 $H^1(\Omega)$ 元素在 $\partial \Omega$ 上的痕迹的精确含义，否则该表述是歧义的：在维数 $D > 1$ 时，这一点代表真正的困难，因为这些元素不一定是连续函数。$H^1(\Omega)$ 元素的痕迹定义是一个微妙而深奥的主题，超出了本书的范围，这里我们仅提供一个直观的草图。（读者可参阅 [EVA 98, Chapter 5] 或 [ZUI 02]。）因此，方程 [2.1] 可以理解为以下变分形式：

求 $u \in H$，使得对所有 $v \in H$，都有 $a(u, v) = \ell(v)$，

其中：

- $H$ 是狄里克莱条件下的 $H_0^1(\Omega)$，或诺伊曼条件下的 $H^1(\Omega)$；

- $a$ 是双线性形式

$$a(u, v) = \lambda \int_\Omega u(x)v(x) \, \mathrm{d}x + \int_\Omega k(x) \nabla_x u(x) \cdot \nabla_x v(x) \, \mathrm{d}x.$$

注意 $a$ 满足连续性性质 $|a(u, v)| \le (\lambda + K) \|u\|_{H^1} \|v\|_{H^1}$；

- $\ell$ 是线性形式

$$\ell(v) = \int_\Omega f(x)v(x) \, \mathrm{d}x,$$

它满足连续性性质 $|\ell(v)| \le \|f\|_{L^2} \|v\|_{L^2} \le \|f\|_{L^2} \|v\|_{H^1}$。

要应用 Lax-Milgram 定理，还需要验证强制性估计。只要 \(\lambda > 0\)，就可以相对直接地得到，因为

$$a(u, u) \ge \lambda \|u\|_{L^2}^2 + \kappa \|\nabla u\|_{L^2}^2 \ge \min(\lambda, \kappa) \|u\|_{H^1}^2.$$

当 \(\lambda = 0$ 时，我们只有 \(a(u, u) \ge \kappa \|\nabla u\|_{L^2}^2$。因此，我们必须证明类似于引理 2.2 的东西，该引理仅适用于空间 \(H_0^1(\Omega)$。

### **引理 2.3** (庞加莱引理（一般情况）).- 我们假设 \(\Omega \subset \mathbb{R}^D$ 是一个开集，至少在一个方向上有界。那么，存在 \(C > 0$，使得对所有 \(u \in H_0^1(\Omega)$，都有

$$\|u\|_{L^2} \le C \|\nabla u\|_{L^2}.$$

**证明.-** 我们将对正则函数证明该关系，并通过稠密性得出结论。设 \(\varphi \in C_c^\infty(\Omega)$。我们假设 \(\Omega$ 在方向 \(\omega \in S^{D-1}$ 上有界：存在 \(R > 0$，使得对所有 \(y \in \Omega$，都有 \(|y \cdot \omega| \le R$。我们写

$$\varphi(x) = \int_{-\infty}^0 \frac{d}{ds}\varphi(x + s\omega) \, ds = \int_{-\infty}^0 \nabla \varphi(x + s\omega) \cdot \omega \, ds,$$

这导致

$$|\varphi(x)| \le \int_{-\infty}^\infty |\nabla \varphi(x + s\omega)| \, ds$$

其中积分域实际上可以限制为 \(|s| \le |x \cdot \omega| + |s + x \cdot \omega| \le 2R$。使用柯西-施瓦茨不等式，可得

$$\int_\Omega |\varphi(x)|^2 \, dx \le \int_\Omega \left( \int_{-2R}^{2R} ds \times \int_{-2R}^{2R} |\nabla \varphi(x + s\omega)|^2 \, ds \right) \, dx$$
$$\le 4R \int_{-2R}^{2R} \left( \int_\Omega |\nabla \varphi(x + s\omega)|^2 \, dx \right) \, ds = 16R^2 \|\nabla \varphi\|_{L^2}^2.$$

最后，我们得到以下一般结果。

### **定理 2.5.-** 设 \(\Omega \subset \mathbb{R}^D$ 是至少在一个方向上有界的开集。设 \(\lambda \ge 0$（分别 \(\lambda > 0$）和 \(f \in L^2(\Omega)$。那么，问题 [2.1] 具有唯一解 \(u \in H_0^1(\Omega)$（分别 \(u \in H^1(\Omega)$），其意义在于对所有 \(v \in H_0^1(\Omega)$（分别 \(v \in H^1(\Omega)$），都有 \(a(u, v) = \ell(v)$。

而且，存在与数据 \(f$ 无关的 \(C > 0$，使得 \(\|u\|_{H^1} \le C \|f\|_{L^2}$。如果对几乎所有 \(x \in \Omega$ 都有 \(0 \le f(x) \le M$，则 \(0 \le u(x) \le M/\lambda$。

对解的估计可以像在一维中一样，通过选择合适的测试函数来证明。值得注意的是正则化效应：对于仅为 \(L^2$ 的数据 \(f$，解及其导数都是 \(L^2$ 函数。我们知道，当 \(\Omega$ 有界时，嵌入 \(H^1(\Omega) \subset L^2(\Omega)$ 是紧的（参见 [GOU 11, corollary 7.58]）。那么，\(f \mapsto u$，即将数据 \(f$ 与 (2.1) 的解 \(u \in H^1(\Omega)$ 相关联，是一个紧算子（参见定义 2.1），这意味着显著的谱性质（参见 [BRE 05, Chapter 6]）。

### **提议 2.2.-** 设 \(\Omega$ 是 \(\mathbb{R}^D$ 的一个正则有界开集。那么，存在正实数序列 \((\lambda_k)_{k \in \mathbb{N}}$ 和 \(H_0^1(\Omega)$ 元素序列 \((\psi_k)_{k \in \mathbb{N}}$，使得

$$-\Delta \psi_k = \lambda_k \psi_k, \quad \lim_{k \to \infty} \lambda_k = +\infty$$

并且集合 \(\{\psi_k, k \in \mathbb{N}\}$ 为 \(H_0^1(\Omega)$ 构成一组标准正交基。

### **注释 2.1.-** 只要 \(\Omega = ]0, 1[$，求解 \(-\psi'' = \lambda_k \psi, \psi(0) = 0 = \psi(1)\) 会导致 \(\lambda_n = \pi^2 n^2, n \in \mathbb{N} \setminus \{0\}\) 和 \(\psi_n(x) = \sin(\pi n x)$。在周期情况下，我们也找到 \(\lambda_n = 4\pi^2 n^2, \psi_n(x) = e^{2i\pi n x}$。

## 2.2. 椭圆方程的有限差分近似

### 2.2.1. 有限差分离散化原则

我们将只关注一维情况，因此考虑问题 [2.2]，其中我们假设

- h1) \(\lambda \ge 0$；
- h2) \(x \mapsto f(x) \in C^0([0, 1])$ 是给定的；
- h3) \(x \mapsto k(x) \in C^0([0, 1])$ 是给定的，并且存在 \(\kappa, K > 0$，使得对所有 \(x \in [0, 1]\)，都有 \(0 < \kappa \le k(x) \le K$。

有限差分法构建如下：

- a) 考虑线段 \([0, 1]$ 的一个划分，我们将离散点表示为 \(x_j\)：

$$0 = x_0 < x_1 < \ldots < x_j < x_{j+1} < \ldots < x_{J+1} = 1$$

我们写

$$h_{j+1/2} = x_{j+1} - x_j$$

和

$$h = \max \{ h_{j+1/2}, j \in \{0, \ldots, J\} \}$$

它们衡量离散的“精细”程度。注意 \(J$ 和 \(h$ 是相关的；在 *均匀网格* 的情况下，空间步长恒定 \(h_j = h$ 对所有 \(j \in \{0, \ldots, J\}$，我们简单地有 \(h = \frac{1}{J+1}\)。

- b) 数值未知是一个向量 \(U = (u_1, \ldots, u_J) \in \mathbb{R}^J$，其分量被解释为连续问题 (2.2) 的未知 \(u$ 在离散点 \(x_1, \ldots, x_J$ 处的潜在近似。

- (c) 该方案通过写出线性系统 \(\mathscr{A} U = F$ 构建，其中 \(F = (f(x_1), \ldots, f(x_J)) \in \mathbb{R}^J$ 是给定的。（注意 \(F$ 是定义良好的，因为我们假设 \(f$ 是连续的。）矩阵 \(\mathscr{A}$ 的系数 \(a_{i,j}$ 被精确定义，使得通过写出 \(\mathscr{U} = (u(x_1), \ldots, u(x_J))$，其中 \(u$ 是连续问题 (2.2) 的解，*一致性误差*

$$E_i = (\mathscr{A} \mathscr{U})_i - F_i$$ [2.14]

当 \(h \to 0$ 时趋于 0。

有几种构造满足标准 c)。为了限制需要求解的线性系统的复杂性，我们将构建一个 *稀疏* 矩阵 \(\mathscr{A}$，即具有若干系数等于零的矩阵。因此，仅使用点 \(x_i$ 处的 \(u$ 值来近似 \(\lambda u(x_i)$ 并且仅使用相邻离散点 \(x_{i \pm 1}$ 来近似导数是非常自然的。我们因此分解

$$\mathscr{A} = \Lambda \mathbb{I} + \mathbb{A}.$$

通过将矩阵 \(\mathbb{A}$ 的系数表示为 \(\alpha_{i,j}$，我们假设

$$\alpha_{i,j} = 0 \quad \text{if } |i-j| > 1.$$

仍需建立一致性误差 (2.14) 当 \(h \to 0$ 时趋于 0，即，以 \(x \mapsto u(x)$ 作为 (2.2) 的解，

$$\lambda u(x_i) - (\alpha_{i,i-1}u(x_{i-1}) + \alpha_{i,i}u(x_i) + \alpha_{i,i+1}u(x_{i+1})) - f(x_i) \xrightarrow[h \to 0]{} 0.$$ [2.15]

让我们首先研究最简单的情况，其中 \(x \mapsto k(x) = k > 0$。那么，\((\alpha_{i,i-1}u(x_{i-1}) + \alpha_{i,i}u(x_i) + \alpha_{i,i+1}u(x_{i+1}))$ 应该趋近于 \(ku''(x)$。我们得到

$$(\alpha_{i,i-1}u(x_{i-1}) + \alpha_{i,i}u(x_i) + \alpha_{i,i+1}u(x_{i+1}))$$



$$= (\alpha_{i,i-1} + \alpha_{i,i} + \alpha_{i,i+1}) u(x_i) \\ + (\alpha_{i,i-1}(x_{i-1} - x_i) + \alpha_{i,i+1}(x_{i+1} - x_i)) u'(x_i) \\ + \left( \alpha_{i,i-1} \frac{(x_i - x_{i-1})^2}{2} + \alpha_{i,i+1} \frac{(x_{i+1} - x_i)^2}{2} \right) u''(x_i) + \mathcal{O}(h^3).$$

因此，得到以下用于识别系数 $\alpha_{i,j}$ 的线性方程组

$$
\begin{aligned}
\alpha_{i,i-1} + \alpha_{i,i} + \alpha_{i,i+1} &= 0, \\
\alpha_{i,i-1}(x_{i-1} - x_i) + \alpha_{i,i+1}(x_{i+1} - x_i) &= 0, \\
\alpha_{i,i-1} \frac{(x_i - x_{i-1})^2}{2} + \alpha_{i,i+1} \frac{(x_{i+1} - x_i)^2}{2} &= k.
\end{aligned}
$$

令 $h_{i+1/2} = x_{i+1} - x_i$，可得

$$
\alpha_{i,i-1} = \alpha_{i,i+1} \frac{h_{i+1/2}}{h_{i-1/2}} \quad \text{and} \quad \alpha_{i,i+1}(h_{i+1/2}^2 + h_{i+1/2}h_{i-1/2}) = 2k.
$$

最后，我们得到

$$
\begin{aligned}
\alpha_{i,i-1} &= \frac{2k}{h_{i-1/2}} \frac{1}{h_{i-1/2} + h_{i+1/2}}, \\
\alpha_{i,i+1} &= \frac{2k}{h_{i+1/2}} \frac{1}{h_{i-1/2} + h_{i+1/2}}, \\
\alpha_{i,i} &= - \frac{2k}{h_{i-1/2} + h_{i+1/2}} \left( \frac{1}{h_{i-1/2}} + \frac{1}{h_{i+1/2}} \right).
\end{aligned}
$$ [2.16]

在网格均匀且步长为 $h$ 的情况下，数值未知量由以下线性方程组的解确定

$$
\left( \lambda I - \frac{k}{h^2} \begin{pmatrix} -2 & 1 & 0 & \cdots & 0 \\ 1 & \ddots & \ddots & \ddots & \vdots \\ 0 & \ddots & \ddots & \ddots & 0 \\ \vdots & \ddots & \ddots & \ddots & 1 \\ 0 & \cdots & 0 & 1 & -2 \end{pmatrix} \right) U = F.
$$ [2.17]

对于变系数（但正则）\(x \mapsto k(x)\)，我们遵循相同的步骤。为此，我们展开 \((ku')' = k'u' + ku''\)。离散系数 \(\alpha_{i,j}\) 由此由以下线性方程组定义

$$
\begin{align*}
\alpha_{i,i-1} + \alpha_{i,i} + \alpha_{i,i+1} &= 0 \quad (\text{与 } u(x_i) \text{ 相关的系数}), \\
-\alpha_{i,i-1}h_{i-1/2} + \alpha_{i,i+1}h_{i+1/2} &= k'(x_i) \quad (\text{与 } u'(x_i) \text{ 相关的系数}), \\
\alpha_{i,i-1}\frac{h_{i-1/2}^2}{2} + \alpha_{i,i+1}\frac{h_{i+1/2}^2}{2} &= k(x_i) \quad (\text{与 } u''(x_i) \text{ 相关的系数}).
\end{align*}
$$

由此可得

$$
\begin{align*}
\alpha_{i,i-1} &= \frac{\alpha_{i,i+1}h_{i+1/2} - k'(x_i)}{h_{i-1/2}}, \\
\alpha_{i,i+1}\left(\frac{h_{i+1/2}^2}{2} + \frac{h_{i-1/2}^2}{2}\frac{h_{i+1/2}}{h_{i-1/2}}\right) &= k(x_i) + k'(x_i)\frac{h_{i-1/2}^2}{2h_{i-1/2}}
\end{align*}
$$

即

$$
\begin{align*}
\alpha_{i,i+1} &= \frac{1}{h_{i+1/2} + h_{i-1/2}}\left(\frac{2k(x_i)}{h_{i+1/2}} + k'(x_i)\frac{h_{i-1/2}}{h_{i+1/2}}\right), \\
\alpha_{i,i-1} &= \frac{1}{h_{i+1/2} + h_{i-1/2}}\left(\frac{2k(x_i)}{h_{i-1/2}} - k'(x_i)\frac{h_{i+1/2}}{h_{i-1/2}}\right), \\
\alpha_{i,i} &= -\alpha_{i,i-1} - \alpha_{i,i+1} \\
&= -\frac{1}{h_{i+1/2} + h_{i-1/2}}\left(2k(x_i)\left(\frac{1}{h_{i+1/2}} + \frac{1}{h_{i-1/2}}\right)\right. \\
&\quad \left.+ k'(x_i)\left(\frac{h_{i+1/2}}{h_{i-1/2}} - \frac{h_{i-1/2}}{h_{i+1/2}}\right)\right).
\end{align*}
$$

对于步长为 \(h\) 的均匀网格，这变为

$$
\alpha_{i,i} = -2\frac{k(x_i)}{h^2}, \quad \alpha_{i,i+1} = \frac{k(x_i)}{h^2} + \frac{k'(x_i)}{2h}, \quad \alpha_{i,i-1} = \frac{k(x_i)}{h^2} - \frac{k'(x_i)}{2h} \quad [2.18]
$$

该方案表示为

$$
\lambda u_i - \frac{k(x_i)}{h^2}(u_{i-1} - 2u_i + u_{i+1}) - \frac{k'(x_i)}{2h}(u_{i+1} - u_{i-1}) = f(x_i).
$$

请注意，当系数 $k$ 或网格步长是变量时，与离散问题相关的矩阵不是对称的\(^6\)。这在两个方面是一个缺点：

6 对于常系数 \(k\)，此说明可以变得更相对：事实上，矩阵 \(A\) 对于标量积 \(\langle u | v \rangle = \sum_{j=1}^J u_j v_j \frac{h_{j+1/2} + h_{j-1/2}}{2}$ 是对称的。我们可以验证，确实，\(\langle Au | v \rangle = \langle u | Av \rangle$，而 \(A\) 对于 \(\mathbb{R}^N$ 上的通常标量积不是对称的。

- 一方面，离散方程源自具有对称性质的连续问题（此处研究的情况下，Lax-Milgram 定理的双线性形式 $a$ 是对称的）；因此离散化导致结构的丢失；
- 另一方面，我们有专门的数值方法来更高效地求解对称线性方程组（共轭梯度法，参见第 A1.3 节）。

我们提出了一种在步长 $h > 0$ 的均匀网格上对变系数进行不同离散化的方法。其思想是受以下关系启发，使用中心差商来近似给定正则函数 \(\varphi\) 的导数

$$
\lim_{h \to 0} \frac{\varphi(x + h/2) - \varphi(x - h/2)}{h} = \varphi'(x).
$$

更具体地，我们有估计

$$
\left| \frac{\varphi(x + h/2) - \varphi(x - h/2)}{h} - \varphi'(x) \right| \le \| \varphi'' \|_\infty h^2,
$$

这比使用右中心近似 \(\frac{\varphi(x+h)-\varphi(x)}{h}$ 或左中心近似 \(\frac{\varphi(x)-\varphi(x-h)}{h}$ 所能获得的估计更好。我们利用这一思想，通过在点 \(x \pm h/2$ 处使用 \(ku'\) 的值来近似 \((ku')'$，然后利用相同原理在点 \(x_{i-1}, x_i, x_{i+1}$ 处使用 \(u\) 的值来近似 \(u'(x \pm h/2)$。沿此思路得到的方案采用以下线性方程组的形式

$$
\lambda u_i - \frac{1}{h} \left( k(x_{i+1/2}) \frac{u_{i+1} - u_i}{h} - k(x_{i-1/2}) \frac{u_i - u_{i-1}}{h} \right) = f(x_i)
$$

其中 \(i \in \{1, ..., J\}$ 并采用约定 \(u_0 = 0 = u_{J+1}$。假设 \(a$ 是正则函数，此近似具有 \(\mathscr{O}(h^2)$ 的一致性阶。我们将看到，通过赋予接口 \(x_{i+1/2}$ 关键作用，此思路与有限体技术相似。此离散化的一个优点是它保持了问题的对称性。然而，我们还将看到（在第 2.3.1 节中），对于非均匀网格，此方案不再一致，尽管可以证明它是收敛的！

### 注 2.2（非齐次条件）

将问题 (2.17) 写成“扩展”形式很有趣，即处理大小为 \((N + 2)$ 的离散未知量 \(U\)，其中包括边界项 \(\bar{U}_0$ 和 \(\bar{U}_{J+1}$。在此情况下，我们令 \(\bar{\mathbb{I}}$ 表示大小为 \((J+2) \times (J+2)$ 的单位矩阵，并写出

![](img/37e215dcb7e89ca3a6f4fef860ad1174_184_0.png)

扩展的右端 \(\bar{F}$ 通过考虑边界条件构造：\(\bar{F}_0 = 0, \bar{F}_{J+1} = 0$ 且对 \(j \in \{1, ..., J\}$ 有 \(\bar{F}_j = F_j = f(x_j)$。我们可以通过修改右端 \(\bar{F}$ 的两端来轻松考虑非齐次 Dirichlet 数据。具体地，使用 Dirichlet 条件 \(u(0) = \alpha$ 和 \(u(1) = \beta$，我们写出 \(\bar{F}_0 = (\lambda - \frac{k}{h^2})\alpha, \bar{F}_{J+1} = (\lambda - \frac{k}{h^2})\beta)$。请注意，得到的矩阵不再对称。恢复对称性的一种方法是引入罚项

![](img/37e215dcb7e89ca3a6f4fef860ad1174_184_1.png)

其中我们还修改了右端的两端 \(\bar{F}_0^* = \frac{1}{\epsilon}\bar{F}_0, \bar{F}_{J+1}^* = \frac{1}{\epsilon}\bar{F}_{J+1}$，参数为 \(0 < \epsilon \ll 1$。

### 注 2.3（Neumann 边界条件）

当使用 Neumann 边界条件时，必须修改矩阵 \(\mathbb{A}$。对于 Neumann 条件和常系数 \(k\)，在恒定网格步长 \(h$ 下，我们得到

$$
\mathbb{A}^{\text{Neumann}} = -\frac{k}{h^2} \begin{pmatrix} -1 & 1 & 0 & \cdots & 0 \\ 1 & -2 & & & \\ 0 & & \ddots & & \\ & & & -2 & 1 \\ 0 & \cdots & 0 & 1 & -1 \end{pmatrix}
$$

事实上，条件 \(u'(0) = 0 = u'(1)$ 在离散层面变为 \(u_1 - u_0 = 0 = u_{J+1} - u_J$。最后一个公式源于事实 \(u(x+h) - u(x) - u'(x) = O(h)$：它提供了 \(u'$ 的一致一阶近似。我们可以通过使用利用 \(u$ 满足的方程的近似来改进方案，该近似具有二阶一致性。确实，我们已经看到，方案的构建在计算域内依赖于具有二阶一致性的方程近似。因此，对 Neumann 条件的“naive”处理可能会改变近似的全局质量。我们使用展开

$$
\begin{aligned}
u(x+h) &= u(x) + u'(x)h + u''(x) \frac{h^2}{2} + h^2 \epsilon(x,h), \text{ with } \lim_{h \to 0} \epsilon(x,h) = 0, \\
&= \frac{1}{k}(\lambda u(x) - f(x)) \quad \text{by [2.2]}
\end{aligned}
$$

这通过以下关系定义了 \(u_0$ 和 \(u_{J+1}$：

$$
u_1 = u_0 + \frac{h^2}{2k}(\lambda u_0 - f(0)), \quad u_J = u_{J+1} + \frac{h^2}{2k}(\lambda u_{J+1} - f(1)).
$$

### 注 2.4（周期条件）

对于周期条件，我们还必须修改离散化矩阵以考虑施加在边界上的行为。我们得到

$$
\mathbb{A}^{\text{Periodic}} = -\frac{k}{h^2} \begin{pmatrix} 2 & -1 & 0 & \cdots & 0 & -1 \\ -1 & & & & & 0 \\ 0 & & & & & \\ & & & & & 0 \\ 0 & \cdots & 0 & -1 & 2 \end{pmatrix}
$$



因为，对于离散问题，周期性条件要求 \(u_0 = u_J\) 且 \(u_{J+1} = u_1\)。

### 2.2.2. 离散问题的分析

我们现在分析离散问题 [2.17]，它可以写成 \(\mathcal{A}U = F\) 的形式，其中 \(\mathcal{A} = \lambda I + \Lambda\) 且

```
\(\Lambda = -\frac{k}{h^2} \begin{pmatrix} -2 & 1 & 0 & \cdots & 0 \\ 1 & & & & \\ 0 & & & & 0 \\ \vdots & & & & \vdots \\ 0 & \cdots & 0 & 1 & -2 \end{pmatrix} . \quad \text{[2.19]}\)
```

因此，该方程对应于模型问题 [2.2] 的有限差分离散，适用于常系数 \(k\) 和步长为 \(h\) 的均匀网格。当然，首先要问的问题是线性系统是否有解。

### 命题 2.3
当 \(\lambda > 0\) 时，矩阵 \(\mathcal{A}\) 具有严格占优对角线，因此它是可逆的。

### 证明
当 \(\lambda > 0\) 时，我们发现，确实，对于所有 \(i \in \{1, ..., J\}\)，都有 \(\mathcal{A}_{i,i} > \sum_{j \neq i} |\mathcal{A}_{i,j}|\)。假设存在一个向量 \(x \neq 0\)，使得 \(\mathcal{A}x = 0\)。在可能重新归一化 \(x\) 的代价下，我们假设 \(x_i = \max \{|x_j|, j \in \{1, ..., J\}\} = 1\)。因此，我们有

```
\(\mathcal{A}_{i,i} x_i = - \sum_{j \neq i} \mathcal{A}_{i,j} x_j = \mathcal{A}_{i,i} > \sum_{j \neq i} |\mathcal{A}_{i,j}|\)
```

这与以下事实相矛盾：

```
\(\left| - \sum_{j \neq i} \mathcal{A}_{i,j} x_j \right| \le \sum_{j \neq i} |\mathcal{A}_{i,j}| |x_j| \le \sum_{j \neq i} |\mathcal{A}_{i,j}| .\)
```

因此，矩阵 \(\mathcal{A}\) 是可逆的。\(\square\)

对于 \(\lambda = 0\)，矩阵 \(\mathcal{A}\) 没有严格占优对角线：对角线系数为正，非对角线系数为负或零，但我们可能有 \(\mathcal{A}_{i,i} + \sum_{j \neq i} \mathcal{A}_{i,j} = 0\)。然而，矩阵 \(\mathcal{A}\) 仍然是可逆的。

### 命题 2.4
当 \(\lambda = 0\) 时，矩阵 \(\mathcal{A}\) 是可逆的。

### 证明
该论证受到连续问题 *先验* 估计推导的启发（参见定理 2.1）。我们计算

```
\(\begin{aligned} \mathbb{A}U \cdot U &= \frac{k}{h^2} \sum_{i=1}^J \left( 2u_i^2 - u_{i+1}u_i - u_{i-1}u_i \right) \\ &= \frac{k}{h^2} \sum_{i=1}^J (u_i - u_{i+1})u_i + \frac{k}{h^2} \sum_{i=1}^J (u_i - u_{i-1})u_i \\ &= \frac{k}{h^2} \sum_{i=1}^J (u_i - u_{i+1})^2 \ge 0. \end{aligned}\)
```

此外，如果 \(\mathbb{A}U \cdot U = 0\)，则对于所有 \(i \in \{1, ..., J\}\)，都有 \(u_{i+1} = u_i\)。现在，边界条件（我们在前述操作中已使用）要求 \(u_0 = 0 = u_{J+1} = 0\)，这最终意味着 \(U = 0\)。这证明了 \(\mathbb{A}\) 是可逆的。

特别是，此分析表明矩阵 \(\mathscr{A}\) 是 *对称正定* 的（空间步长恒定）。这一观察在实践中很重要，因为它使我们能够采用求解线性方程组的更高效方法（Cholesky 或共轭梯度算法，参见 [LAS 04, 第 4 章] 和节 A1.3）。

### 注释 2.5（Neumann 边界条件和周期性条件）
对应于 Neumann 或周期性条件的矩阵（参见注释 2.3 和 2.4）不可逆。矩阵 \(\mathbb{A}^{\text{Neumann}}\) 和 \(\mathbb{A}^{\text{Periodic}}\) 具有由向量 \((1, ..., 1)\) 张成的非平凡核。这与连续问题的分析一致，其中常数是齐次方程的解。在实践中，我们寻求平均值为零（或在给定点具有固定值）的解。这导致我们用不同的表达式替换原始矩阵的某一行，该表达式对应于约束并使其再次可逆。一般来说，这种操作使矩阵不再是对称的，从而无法采用求解对称线性系统的特定有效方法。在第 2.8 节中，我们将研究一种替代方案。

研究连续问题揭示了，对于正数据 \(f\)，解 \(u\) 为正（最大原理）。确保离散问题保留这一性质很重要。此类结果与矩阵 \(\mathscr{A}\) 的结构有关。

### 定义 2.2
我们说，矩阵 \( M \in M_J(\mathbb{R}) \) 是正的，如果其系数 \( m_{i,j} \) 为正或等于零。

### 定义 2.3
我们说，矩阵 \( A \in M_J(\mathbb{R}) \) 是单调的，如果 A 可逆且矩阵 \( A^{-1} \) 为正。我们也说 A 是 M-矩阵。

### 定理 2.6
矩阵 \( A \in M_J(\mathbb{R}) \) 满足 (*)，即若 \( Ax \) 的分量 \(\ge 0\)，则 \( x \) 的分量也 \(\ge 0\)，当且仅当 A 是单调的。

### 证明
假设条件 (*) 满足。令 \( x \in \mathbb{R}^J \)，使得 \( Ax = 0 \)。那么，\( Ax \) 的分量既为正也为负，(*) 因此意味着 \( x \) 和 \( (-x) \) 的分量均为正或零。由此可见，实际上 \( x = 0 \)。因此，A 可逆。假设 \( Ax = y \) 具有正分量。那么，根据 (*)，\( x = A^{-1}y \) 具有正分量。特别是，取 \( y = e_i \)（\(\mathbb{R}^J\) 的标准基的元素），\( A^{-1}e_i\)（即 \( A^{-1} \) 的第 i 列）具有正分量。我们得出 \( A^{-1} \) 为正的结论。

反之，如果 A 是单调的，且 \( Ax = y \) 具有正分量，则 \( x = A^{-1}y \) 也具有正分量，因为 \( A^{-1} \) 的系数为正。\(\square\)

### 定理 2.7
对于所有 \(\lambda \ge 0\)，矩阵 \(\mathscr{A}\) 是单调的。

### 证明
假设 \(\mathscr{A}u = F\) 具有正分量，并且存在 \( i \in \{1, ..., J\} \)，使得 \( u_i = \min \{u_j, j \in \{0, ..., J+1\}\} \)，其中回顾 \( u_0 = u_{J+1} = 0 \)（注意，在此假设下，u 是内部点）。那么，我们有

\(\lambda u_i + \underbrace{\frac{k}{h^2}(u_i - u_{i-1})}_{\le 0} + \underbrace{\frac{k}{h^2}(u_i - u_{i+1})}_{\le 0} \ge 0\)

如果 \(\lambda > 0\)，这直接意味着 \( u_i \ge 0 \)。如果 \(\lambda = 0\)，我们可以从该关系推断出 \( u_i = u_{i+1} = u_{i-1} \)。重复同样的推理，我们得出 u 是常数向量且 \( u_i = u_0 = u_{J+1} = 0 \)，即 u = 0。然而，这将意味着 Au = F = 0。因此，如果 F 具有正分量且 \( F \neq 0 \)，则向量 \( u \in \mathbb{R}^J \)（即 Au = F 的解）仅具有严格正分量。\(\square\)

### 引理 2.4
对于矩阵 \( M \in M_J(\mathbb{R}) \)，我们定义 \( \|M\|_\infty = \sup \{ |Mx|_\infty, x \in \mathbb{R}^J, |x|_\infty = 1 \} \)，其中 \( |\cdot|_\infty \) 表示 \(\mathbb{R}^J\) 中的无穷范数：\( |x|_\infty = \sup \{ |x_i|, i \in \{1, ..., J\} \} \)。我们有 \( \|A^{-1}\|_\infty \le \frac{1}{8k} \)。

### 证明
我们首先注意到 \(\|A^{-1}\|_\infty = \|A^{-1}e\|_\infty\)，其中 \(e = (1, ..., 1)\)。这是因为 \(A^{-1}\) 是单调的。对于 \(x, y \in \mathbb{R}^J\)，我们将 \(|x|\) 指定为分量为 \(|x_i|\) 的向量，并写 \(x \ge y\) 如果对于所有 \(i \in \{1, ..., J\}\)，都有 \(x_i \ge y_i\)。然后，对于每个满足 \(\|x\|_\infty = 1\) 的向量 \(x\)，由于 \(A\) 是单调的，我们有 \(A^{-1}e \ge A^{-1}|x| \ge |A^{-1}x|\)。现在，\(Az = e\) 对应于方程的离散化

\(-k \mathcal{W}''(x) = 1 \text{ for } x \in (0, 1), \quad \mathcal{W}(0) = 0 = \mathcal{W}(1).\)

该方程的解已知显式为：\(\mathcal{W}(x) = \frac{x(1-x)}{2k}\)。由于它是二次多项式，一致性误差为零：我们正好有

\(-k \frac{\mathcal{W}(x_{i+1}) - 2\mathcal{W}(x_i) + \mathcal{W}(x_{i-1})}{h^2} = 1.\)

换句话说，\(Az = e\) 的解由 \(z_i = \mathcal{W}(x_i) = \frac{ih(1-ih)}{2k}\) 给出。由此可得

```
\(\|A^{-1}\|_\infty = \|A^{-1}e\|_\infty = \|z\|_\infty \le \sup_{x \in (0,1]} \frac{x(1-x)}{2k} = \frac{1}{8k}.\)
```

我们可以将此估计解释为稳定性性质。因此，结合有限差分格式的稳定性和一致性性质，我们可以得到离散解向连续问题解收敛。

### 定理 2.8
令 \(x \mapsto u(x)\) 为问题 [2.2] 的解，其中常数 \(\lambda = 0\) 且 \(k > 0\)。对于所有 \(J \in \mathbb{N} \setminus \{0\}\)，我们将其与向量 \(\bar{u} \in \mathbb{R}^J\) 关联，其分量为 \(u(x_1), ..., u(x_J)\)，其中 \(x_i = ih, h = 1/(J+1)\)。令 \(u^h \in \mathbb{R}^J\) 表示线性系统 \(A\bar{u}^h = F\) 的解，其中 \(F = (f(x_1), ..., f(x_J))\)。因此，我们有

\(|u^h - \bar{u}|_\infty \le \frac{\|u^{(4)}\|_\infty}{96} h^2.\)

### 证明
令 \(R\) 表示一致性误差向量

\(R_i = -k \frac{u(x_{i+1}) - 2u(x_i) + u(x_{i-1})}{h^2} - f(x_i) = (A\bar{u} - F)_i.\)

那么，我们有

\(A(u^h - \bar{u}) = F - A\bar{u} = -R.\)





因此，

$|u^h - \tilde{u}|_\infty \le ||\Lambda^{-1}||_\infty ||R||_\infty = \frac{1}{8} ||R||_\infty.$

一致性误差因此可以通过利用 \( u \) 的泰勒展开来估计，我们得到 \( |R|_\infty \le h^2 ||u^{(4)}||_\infty/12 \)。请注意，此估计需要解 \( u \) 的高阶导数。这假设解是正则的，超出了上述函数论证所保证的单纯 \( H^1 \) 正则性。

我们为 \( \lambda > 0 \) 的问题提供一个类似的结果。

### 定理 2.9.

设 \( \lambda > 0 \) 和 \( k > 0 \) 为常数。矩阵 \( \mathscr{A} = (\lambda \mathbb{I} + \mathbb{A}) \) 满足 \( ||\mathscr{A}^{-1}||_\infty \le \frac{1}{\lambda k} \)。设 \( x \mapsto u(x) \) 为问题 (2.2) 的解。对于所有 \( J \in \mathbb{N} \setminus \{0\} \)，我们将其与一个向量 \( u \in \mathbb{R}^J \) 关联，其分量为 \( u(x_1), \dots, u(x_J) \)，其中 \( x_i = ih, h = 1/(J+1) \)。设 \( u^h \in \mathbb{R}^J \) 表示线性系统 \( \mathscr{A}u^h = F \) 的解，其中 \( F = (f(x_1), \dots, f(x_J)) \)。则有

\( |u^h - \tilde{u}|_\infty \le \frac{||u^{(4)}||_\infty}{96} h^2. \)

### 证明.

令人惊讶的是，\( \mathscr{A} = \lambda \mathbb{I} + \mathbb{A} \) 的稳定性估计是 \( \lambda = 0 \) 情况的推论。技巧在于写出

\( \mathbb{A}^{-1} - \mathscr{A}^{-1} = \mathbb{A}^{-1} \mathscr{A} \mathscr{A}^{-1} - \mathbb{A}^{-1} \mathbb{A} \mathscr{A}^{-1} = \mathbb{A}^{-1} (\mathscr{A} - \mathbb{A}) \mathscr{A}^{-1} = \lambda \mathbb{A}^{-1} \mathscr{A}^{-1}. \)

现在，根据定理 2.7，\( \mathbb{A}^{-1} \) 和 \( \mathscr{A}^{-1} \) 都是正系数矩阵。因此，\( \mathbb{A}^{-1} - \mathscr{A}^{-1} \) 的所有系数也都是正的，并且，根据引理 2.4 的记号，\( \mathbb{A}^{-1} e \ge \mathscr{A}^{-1} e \)。我们得出结论

\( ||\mathbb{A}||_\infty = ||\mathbb{A}^{-1}e||_\infty \ge |\mathscr{A}^{-1}e|_\infty = ||\mathscr{A}^{-1}||_\infty. \)

最后，还需要分析一致性误差并重现定理 2.8 证明中的论证。

让我们以关于矩阵 \( \mathbb{A} \) 的谱性质的几点评论来结束，在 \( k \) 为常数的情况下。首先，请注意，在 \([0, 1]\) 上具有狄利克雷边界条件的算子 \( -k \frac{d^2}{dx^2} \) 的谱为 \( \{\pi^2 n^2, n \in \mathbb{N} \} \)。确实，设 \( \psi \) 为 \( -k \frac{d^2}{dx^2} \psi = \lambda \psi \) 的解。通过分部积分，我们注意到 \( k \int_0^1 |\psi'(x)|^2 dx = \lambda \int_0^1 |\psi(x)|^2 dx \ge 0 \)，这意味着必然有 \( \lambda \ge 0 \)。现在，\( -k \frac{d^2}{dx^2} \psi = \lambda \psi \) 的解，当 \( \lambda \ge 0 \) 时，形式为 \( A \cos(\sqrt{\lambda/k} x) + B \sin(\sqrt{\lambda/k} x) \)，其中 \( A, B \in \mathbb{R} \)。狄利克雷边界条件保证 \( A = 0 \) 且 \( \sqrt{\lambda/k} = \pi n \) 对于 \( n \in \mathbb{Z} \)。我们得出结论，特征值的形式为 \( k \pi^2 n^2 \)，其中 \( n \in \mathbb{N} \setminus \{0\} \)，相关的特征空间由函数 \( \psi_n : x \mapsto \sin(n \pi x) \) 给出。

设 \( J \in \mathbb{N} \setminus \{0\} \)。对于 \( n, j \in \mathbb{N} \)，我们写 \( \psi_{n,j}^j = \sin(\pi j n / (J+1)) \)，它满足

\( \psi_{n,J}^0 = 0 = \psi_{n,J+1}^{J+1}, \quad \psi_{n,J+1}^{j\ell+(J+1)} = (-1)^\ell \psi_{n,J}^j \quad \text{对任意 } \ell \in \mathbb{N} \)

并且对于 \( j \in \{1, \dots, J\} \)，\( \psi_{n,J}^j = \psi_n(j/(J+1)) \)。

因此，我们在向量 \(\psi_{n,J} = (\psi_{n,J}^1, \dots, \psi_{n,J}^J)\) 上评估矩阵 \(\mathbb{A}\)。我们有

\[
\begin{aligned}
k(J+1)^2(-\psi_{n,J}^{j+1} - \psi_{n,J}^{j-1} + 2\psi_{n,J}^j)
&= k(J+1)^2 \text{Im} \left( 2e^{i\pi j n / (J+1)} \left( 1 - \cos \left( \pi \frac{n}{J+1} \right) \right) \right) \\
&= 4k(J+1)^2 \sin^2 \left( \frac{\pi n}{2(J+1)} \right) \sin \left( \frac{\pi j n}{J+1} \right) \\
&= 4k(J+1)^2 \sin^2 \left( \frac{\pi n}{2(J+1)} \right) \psi_{n,J}^j.
\end{aligned}
\]

因此，矩阵 \(\mathbb{A} \in \mathcal{M}_J\) 有 \( J \) 个不同的特征值

\( \lambda_1 = 4k(J+1)^2 \sin^2 \left( \frac{\pi}{2(J+1)} \right) \dots \lambda_J = 4k(J+1)^2 \sin^2 \left( \frac{J\pi}{2(J+1)} \right) \)

与特征向量 \(\psi_{n,J}, n \in \{1, \dots, J\}\) 相关。

特别是，请注意，当离散步长趋于 0 时，\(\mathbb{A}\) 的条件数会恶化，因为

\( \text{cond}(\mathbb{A}) = \lambda_J / \lambda_1 \underset{J \to \infty}{\sim} 4J^2 / \pi^2. \)

在实践中，条件数差并不一定完全是坏事：我们经常使用“正则”右端项，意思是它们由少量基函数 \(\psi_n\) 描述（也就是说，我们有类型 \(\|f - \sum_{n=0}^N c_j(n)\psi_n\|_{L^2} \le CN^{-r}\) 的估计，其中 \(c_J(n) = \int_0^1 f(x)\psi_n(x) \, dx\)）。因此，稳定性估计远比涉及条件数的估计要有利得多。

### 注记 2.6.

近似的构造可以很容易地推广到更高维度，通过逐个坐标来论证。例如，在二维中，方程

\(-\Delta u = (\partial_x^2 + \partial_y^2)u = f, \quad u|_{\partial \Omega} = 0\)

可以用线性系统近似

\(-\frac{1}{\Delta x^2}(u_{i+1,j}-2u_{i,j}+u_{i-1,j}) - \frac{1}{\Delta y^2}(u_{i,j+1}-2u_{i,j}+u_{i,j-1}) = f(i\Delta x, j\Delta y).[2.20]\)

当问题定义在域 \([0, L] \times [0, M]\) 上，且

\((I+1)\Delta x = L \quad \text{且} \quad (J+1)\Delta y = M,\)

这些方程对 \(i \in \{1, ..., I\}, j \in \{1, ..., J\}\) 成立，并带有狄利克雷边界条件 \(u_{0,j} = u_{I+1,j} = 0 = u_{i,0} = u_{i,J+1}\)。在实践中，我们以通常的矩阵形式构建大小为 \(IJ \times IJ\) 的系统。构造如下：给定量 \(v_{i,j}\)，其中 \(i \in \{1, ..., I\}, j \in \{1, ..., J\}\)，我们通过写 \(V_{i+(j-1)J} = v_{i,j}\) 构建一个向量 \(V \in \mathbb{R}^{IJ}\)，这可以通过写坐标来概括

\(\tilde{V}_j = \begin{pmatrix} v_{1,j} \\ v_{2,j} \\ \vdots \\ v_{I,j} \end{pmatrix} \in \mathbb{R}^I, \quad V = \begin{pmatrix} \tilde{V}_1 \\ \tilde{V}_2 \\ \vdots \\ \tilde{V}_J \end{pmatrix} \in \mathbb{R}^{IJ}\)

我们写 \(K = i + (j-1)J\)，当 \(i\) 和 \(j\) 分别遍历 \(\{1, ..., I\}\) 和 \(\{1, ..., J\}\) 时，它覆盖 \(\{1, ..., IJ\}\)。这样，我们使用值 \(f(i\Delta x, j\Delta y)\) 定义右端项 \(F\)。关系 [2.20] 现在采用通用形式

\(-\frac{1}{\Delta x^2}U_{K-1} - \frac{1}{\Delta x^2}U_{K+1} + 2\left(\frac{1}{\Delta x^2} + \frac{1}{\Delta y^2}\right)U_K - \frac{1}{\Delta y^2}U_{K-J} - \frac{1}{\Delta y^2}U_{K+J} = F_K.\)

最后，我们将其写成矩阵问题 \(\mathbb{A}U = F\)，其中矩阵 \(\mathbb{A}\) 具有分块三对角结构（按行和列有 \(J\) 个块）

![](img/37e215dcb7e89ca3a6f4fef860ad1174_192_0.png)

其中 \(I\) 是 \(\mathbb{R}^I\) 上的单位矩阵，\(B\) 是大小为 \(I \times I\) 的以下矩阵

\(B = \left( \begin{array}{ccccc} b & -\frac{1}{\Delta x^2} & 0 & \cdots & 0 \\ -\frac{1}{\Delta x^2} & & & & 0 \\ 0 & & & & \\ & & & & -\frac{1}{\Delta x^2} \\ 0 & 0 & & -\frac{1}{\Delta x^2} & b \end{array} \right) , \quad b = 2 \left( \frac{1}{\Delta x^2} + \frac{1}{\Delta y^2} \right).\)

右端项的一个示例

\(f(x, y) = 20 \exp \left( -100((x - 0.25)^2 + (y - 0.5)^2) \right) + 15 \exp \left( -120((x - 0.75)^2 + (y - 0.4)^2) \right)\)

如图 2.5 所示

## 2.3. 椭圆方程的有限体积近似

### 2.3.1. 有限体积的离散化原理

我们考虑相同的模型问题 [2.2]，但采用不同的方法：其思想是将方程在控制体积 \(\mathscr{C}_i = [x_{i-1/2}, x_{i+1/2}]\) 上积分，其中

\(0 = x_{1/2} < x_{3/2} < ... < x_{I-1/2} < x_{I+1/2} = 1, \quad i \in \{0, ..., I\}.\)

我们写 \(x_0 = 0\)，\(x_{I+1} = 1\)，并且对于 \(i \in \{1, ..., I\}\)，我们设定

\(\bar{x}_i = \frac{x_{i+1/2} + x_{i-1/2}}{2}\)

这是控制体积 \(\mathscr{C}_i\) 的重心。最后，对于 \(i \in \{1, ..., I\}\)，我们写

\(h_{i+1/2} = x_{i+1} - x_i, \quad h_i = x_{i+1/2} - x_{i-1/2}\)

它们分别是体积 \(\mathscr{C}_i\) 和 \(\mathscr{C}_{i+1}\) 的重心之间的距离，以及体积 \(\mathscr{C}_i\) 的长度。特别是，请注意

\(h_{i+1/2} = \frac{h_i}{2} + \frac{h_{i+1}}{2}. \quad \text{[2.21]}\)





![](img/37e215dcb7e89ca3a6f4fef860ad1174_194_0.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_194_1.png)

图 2.5. 二维泊松方程的解。此图的彩色版本，请参见 www.itse.co.uk/goudon/mathmodel.zip

该符号在图 2.6 中指定。

我们有

```
\lambda \int_{\mathscr{C}_i} u(y) \, \mathrm{d}y - \left( k(\bar{x}_{i+1/2}) \frac{\mathrm{d}}{\mathrm{d}x} u(\bar{x}_{i+1/2}) - k(\bar{x}_{i-1/2}) \frac{\mathrm{d}}{\mathrm{d}x} u(\bar{x}_{i-1/2}) \right) = \int_{\mathscr{C}_i} f(y) \, \mathrm{d}y.
```

![](img/37e215dcb7e89ca3a6f4fef860ad1174_194_2.png)

图 2.6. 有限体离散：控制体为线段 $\mathscr{C}_i = [\bar{x}_{i-1/2}, \bar{x}_{i+1/2}]$

数值未知数 $U = (u_1, ..., u_I) \in \mathbb{R}^I$ 被理解为对平均值的近似

```
\frac{1}{h_i} \int_{\mathscr{C}_i} u(y) \, \mathrm{d}y.
```

这引导我们将方案写成如下形式

```
\lambda h_i u_i + (F_{i+1/2} - F_{i-1/2}) = h_i \bar{f}_i \qquad [2.22]
```

其中

```
\bar{f}_i = \frac{1}{h_i} \int_{\mathscr{C}_i} f(y) \, dy.
```

我们自然地将向量 \( U = (u_1, ..., u_I) \) 与以下函数关联，该函数在每个控制体上是常数

```
u_h(x) = \sum_{i=1}^I u_i 1_{\mathscr{C}_i}(x).
```

FV 方法的关键概念是 *数值通量*：重点是找到 \( F_{i+1/2} \) 的相关定义，作为分量 \( U_1, ..., U_I \) 的函数。该量旨在作为控制体 \( \mathscr{C}_i \) 和 \( \mathscr{C}_{i+1} \) 之间界面 \( \bar{x}_{i+1/2} \) 处通量的近似。对于连续问题的解 \( x \mapsto u(x) \)，通量为

```
\mathscr{F}_{i+1/2} = -k(\bar{x}_{i+1/2}) \frac{d}{dx} u(\bar{x}_{i+1/2}).
```

我们使用差商近似此量，从而得到公式

```
F_{i+1/2} = -k(\bar{x}_{i+1/2}) \frac{u_{i+1} - u_i}{h_{i+1/2}}.
```

我们在 2.2.1 节末尾对常规网格上的有限差分近似考虑了同类公式。该定义对于内部点（即 \( i \in \{1, ..., I\} \））有意义；对于边界上的界面必须进行修改。在 \( x=0 \) 和 \( x=1 \) 处，函数 \( x \mapsto u(x) \) 消失。我们将此条件解释为在大小为零的控制体中将 \( u_0 \) 和 \( u_{I+1} \) 的值固定为 0，这些控制体集中在边界点 \( x=0 = \bar{x}_{1/2} = \bar{x}_0 \) 和 \( x=1 = \bar{x}_{I+1/2} = \bar{x}_{I+1} \)。我们得到

```
F_{1/2} = -2k(0) \frac{u_1}{h_1}, \qquad F_{I+1/2} = +2k(1) \frac{u_I}{h_I}.
```

最后，离散问题归求解线性系统

```
(\lambda \text{diag}(h_1, ..., h_I) + \hat{A}) u = \text{diag}(h_1, ..., h_I) \bar{f}
```

与 \(\bar{f} = (\bar{f}_1, ..., \bar{f}_I)\) 和

```
\(\bar{\mathbb{A}}_{i,j} = \bar{\mathbb{A}}_{j,i},\)
\(\bar{\mathbb{A}}_{i,j} = 0 \quad \text{if } |i-j| > 1,\)
```

```
\(\bar{\mathbb{A}}_{i,i} = \frac{k(\bar{x}_{i+1/2})}{h_{i+1/2}} + \frac{k(\bar{x}_{i-1/2})}{h_{i-1/2}}, \quad i \in \{2, ..., I-1\}\)
\(\bar{\mathbb{A}}_{i,i+1} = -\frac{k(\bar{x}_{i+1/2})}{h_{i+1/2}}, \quad i \in \{2, ..., I-1\},\)
\(\bar{\mathbb{A}}_{I,I} = \frac{k(\bar{x}_{I-1/2})}{h_{I-1/2}} + 2\frac{k(1)}{h_I},\)
\(\bar{\mathbb{A}}_{1,1} = \frac{k(\bar{x}_{1/2})}{h_{1/2}} + 2\frac{k(0)}{h_1}.\)
```

我们应特别注意结果系统 [2.22] 中离散系数 \(h_i\) 的位置。特别是，将方程 (2.22) 除以 \(h_i\) 是不正确的；相应的线性系统将不对称（对于一般网格）。将有限体方案的表达式与有限差分方案的表达式进行比较也是有用的，即使对于常数 \(k\) 也是如此。令 \(h > 0\) 表示网格的步长，假设其为均匀（除边界点外，我们将更详细地看到）。因此，对于内部点 \(i \in \{2, ..., I-1\}\), 我们有

```
\(\lambda h u_i^{VF} - \frac{k}{h}(u_{i+1}^{VF} - 2u_i^{VF} + u_{i-1}^{VF}) = h\bar{f}_i\)
```

对于有限体和

```
\(\lambda u_i^{DF} - \frac{k}{h^2}(u_{i+1}^{DF} - 2u_i^{DF} + u_{i-1}^{DF}) = f(\bar{x}_i)\)
```

对于有限差分方案。在边界处表达式不同，应注意 \(\bar{x}_{3/2} - \bar{x}_{1/2} = h, \bar{x}_1 - \bar{x}_0 = h/2\)，与 \(\bar{x}_0 = \bar{x}_{1/2} = 0\)。对于有限体方案，我们有

```
\(\lambda h u_1^{VF} - \underbrace{\frac{k}{h}(u_2^{VF} - 3u_1^{VF})}_{F_{3/2} - F_{1/2}} = h\bar{f}_1.\)
```

对于有限差分方案（参见 [2.16]，与 \(h_{3/2} = h, h_{1/2} = h/2\)），我们得到

```
\(\lambda u_1^{DF} - \frac{4k}{3h^2}(u_2^{DF} - 3u_1^{DF}) = f(h/2).\)
```

对于最后一个离散元素也存在类似情况：

```
\(\lambda h u_I^{VF} - \frac{k}{h}(u_{I-1}^{VF} - 3u_I^{VF}) = h \bar{f}_I \quad vs.\)
```

```
\(\lambda u_I^{DF} - \frac{4k}{3h^2}(u_{I-1}^{DF} - 3u_I^{DF}) = f(1-h/2).\)
```

特别是，我们观察到，由于有限差分网格不均匀，相关矩阵不对称（对于通常的标量积）。通过写 \(F_{i+1/2} = \frac{u_{i+1} - u_i}{h_{i+1/2}}\)，有限体方案本身由以下定义

```
\(\underbrace{\lambda h u_i + F_{i+1/2} - F_{i-1/2}}_{[(\lambda \text{diag}(h_1, \dots, h_I) + \tilde{A})u]_i} = h_i f_i.\)
```

该系统的矩阵是对称的（由构造）且正定，因为

```
\((\lambda \text{diag}(h_1, \dots, h_I) + \tilde{A})u \cdot u = \lambda \sum_{i=0}^I h_i u_i^2 + \sum_{i=0}^I F_{i+1/2}(u_{i+1} - u_i) = \lambda \sum_{i=0}^I h_i u_i^2 + \sum_{i=0}^I k(\bar{x}_{i+1/2}) \frac{(u_{i+1} - u_i)^2}{h_{i+1/2}} \ge 0.\)
```

该量当且仅当对每个索引 \(i\) 都有 \(u_{i+1} = u_i\) 时才等于零，也就是说，考虑到边界条件，\(u = 0\)。

因此，诱人地将 \(u_i\) 解释为 \(u(\bar{x}_i)\) 的近似，如同对有限差分方案进行的分析一样。然而，该分析中得到的方案通常不满足有限差分所需的一致性意义。确实，让我们研究 \(k(x) = k > 0\) 为常数的情况。如果将定义方案的公式应用于值 \(u(\bar{x}_i)\)，我们得到

```
\(\lambda u(\bar{x}_i) - \frac{k}{h_i} \left( \frac{u(\bar{x}_{i+1}) - u(\bar{x}_i)}{h_{i+1/2}} - \frac{u(\bar{x}_i) - u(\bar{x}_{i-1})}{h_{i-1/2}} \right) = \lambda u(\bar{x}_i) - \frac{k}{h_i} \left( u'(\bar{x}_i) + u''(\bar{x}_i) \frac{h_{i+1/2} - u'(\bar{x}_i) + u''(\bar{x}_i) \frac{h_{i-1/2}}{2} + \mathscr{O}(h) \right) = \lambda u(\bar{x}_i) - k \frac{h_{i+1/2} + h_{i-1/2}}{2h_i} u''(\bar{x}_i) + \mathscr{O}(h).\)
```

因此，当 \( h \to 0 \) 时，一致性误差不一定趋于 0。例如，我们可以定义一个网格，其中 \( h_{2p} = h \) 和 \( h_{2p+1} = h/2 \)，在这种情况下 \( h_{i+1/2} + h_{i-1/2} = 3h/2 \) 和比率 \( \frac{h_{i+1/2} + h_{i-1/2}}{2h_i} \) 交替取值 \( 3/4 \) 和 \( 3/2 \)。然而，当网格均匀时，即 \( h_{i+1/2} = h_i = h \) 时，该一致性意义得到满足。

尽管如此，我们可以证明有限体方案收敛。按定义，[2.23] 的右侧项等于

```
\(\int_{\bar{x}_{i-1/2}}^{\bar{x}_{i+1/2}} f(y) \, dy = \lambda h_i \bar{u}_i + \mathscr{F}_{i+1/2} - \mathscr{F}_{i-1/2}\)
```

其中我们记

```
\(\bar{u}_i = \frac{1}{h_i} \int_{\bar{x}_{i-1/2}}^{\bar{x}_{i+1/2}} u(y) \, dy.\)
```

注意，一方面，

```
\(|\bar{u}_i - u(\bar{x}_i)| = \left| \frac{1}{h_i} \int_{\bar{x}_{i-1/2}}^{\bar{x}_{i+1/2}} (u(y) - u(\bar{x}_i)) \, dy \right| \le Ch,\)
```

另一方面，利用 \( u \) 在 \( x_{i+1/2} \) 处的展开，

```
\(\begin{aligned} \left| u'(\bar{x}_{i+1/2}) - \frac{u(\bar{x}_{i+1}) - u(\bar{x}_i)}{h_{i+1/2}} \right| \\ = \left| u'(\bar{x}_{i+1/2}) - \frac{u(\bar{x}_{i+1/2}) - u(\bar{x}_{i+1/2}) + u(\bar{x}_{i+1/2}) - u(\bar{x}_i)}{h_{i+1/2}} \right| \le Ch \end{aligned} \quad [2.24]\)
```

其中 \( C \) 取决于 \( \|u\|_{C^2} \)。在以下内容中，我们将再次将此类量记为 \( C \)，即使其值可能逐行变化。第二个不等式利用了 \( \bar{x}_{i+1} - \bar{x}_{i+1/2} = h_{i+1/2} \)，\( \bar{x}_{i+1/2} - \bar{x}_i = h_{i+1/2} = \bar{x}_{i+1} - \bar{x}_i = h_{i+1/2} + h_i/2 \) 的事实。我们引入记号

```
\(\begin{aligned} e_i &= u_i - u(\bar{x}_i), \\ R_{i+1/2} &= k(\bar{x}_{i+1/2}) \frac{u(\bar{x}_{i+1}) - u(\bar{x}_i)}{h_{i+1/2}} - \mathscr{F}_{i+1/2} \\ &= k(\bar{x}_{i+1/2}) \left( \frac{u(\bar{x}_{i+1}) - u(\bar{x}_i)}{h_{i+1/2}} - u'(\bar{x}_{i+1/2}) \right), \end{aligned}\)
```



并且我们有

$$
\lambda h_i(u_i - \bar{u}_i) + (F_{i+1/2} - \mathscr{F}_{i+1/2}) - (F_{i-1/2} - \mathscr{F}_{i-1/2}) = 0
= \lambda h_i e_i + k(\bar{x}_{i+1/2}) \frac{e_{i+1} - e_i}{h_{i+1/2}} - k(\bar{x}_{i-1/2}) \frac{e_i - e_{i-1}}{h_{i-1/2}}
+ \lambda h_i(u(\bar{x}_i) - \bar{u}_i) + R_{i+1/2} - R_{i-1/2}.
$$

我们将此表达式乘以 $e_i$ 并相加得到

$$
\lambda \sum_i h_i |e_i|^2 + \sum_i k(\bar{x}_{i+1/2}) \frac{|e_{i+1} - e_i|^2}{h_{i+1/2}}
= \sum_i R_{i+1/2}(e_{i+1} - e_i) + \lambda \sum_i h_i(\bar{u}_i - u(x_i))e_i.
$$

使用柯西-施瓦茨不等式，右侧项可以被以下项主导

$$
\sqrt{\sum_i h_{i+1/2} |R_{i+1/2}|^2} \sqrt{\sum_i \frac{|e_{i+1} - e_i|^2}{h_{i+1/2}}} + \lambda \sqrt{\sum_i h_i |\bar{u}_i - u(x_i)|^2} \sqrt{\sum_i h_i |e_i|^2}
\le Ch \left( \sqrt{\sum_i \frac{|e_{i+1} - e_i|^2}{h_{i+1/2}}} + \sqrt{\lambda \sum_i h_i |e_i|^2} \right)
$$

因为 $\sum h_{i+1/2}$ 和 $\sum h_i$ 都被域的大小所界定。由于 $\sqrt{a} + \sqrt{b} \le \sqrt{2}\sqrt{a+b}$，并且因为 $k(x) \ge \kappa > 0$，我们得出结论

$$
\left( \lambda \sum_i h_i |e_i|^2 + \sum_i \frac{|e_{i+1} - e_i|^2}{h_{i+1/2}} \right)^{1/2} \le Ch,
$$

这可以被解释为对误差离散 $H^1$ 范数的估计。注意 $e_i = \sum_{j=0}^{i-1} (e_{j+1} - e_j)$ 因为 $e_0 = 0$，这使我们能够得到离散庞加莱不等式

$$
\max_{i \in \{0, \dots, I\}} |e_i| \le C \left( \sum_j \frac{|e_{j+1} - e_j|^2}{h_{j+1/2}} \right)^{1/2} .
$$

最后，我们推断 $\max_{i \in \{0, \dots, I\}} |e_i| \le Ch.$

注意，当使用一般网格时，收敛阶会受到阻碍：如果我们假设网格是步长为 $h$ 的均匀网格，那么对于 [2.25]，我们得到一个 $\mathcal{O}(h^2)$ 量级的估计。这是因为在 [2.24] 中，对于该网格，$\frac{u(\bar{x}_{i+1/2})}{2h_{i+1/2}} ((\bar{x}_{i+1} - \bar{x}_{i+1/2})^2 - (\bar{x}_i - \bar{x}_{i+1/2})^2)$ 展开式的二阶项为零。因此我们得到如下形式的估计 $|u'(\bar{x}_{i+1/2}) - \frac{u(\bar{x}_{i+1}) - u(\bar{x}_i)}{\bar{x}_{i+1} - \bar{x}_i}| \le Ch^2$。更一般地，我们应当注意，收敛性证明的关键在于对余项 $R_{i+1/2}$ 的估计，尽管离散方程不是一致的，但通量将是一致的。如同在有限差分（FD）格式中一样，我们建立最大原理和 $L^\infty$ 稳定性。假设 $f \ge 0, f \neq 0$。令 $i_0$ 为一个索引，使得 $u_{i_0} = \min\{u_0, \dots, u_{I+1}\}$，并采用约定 $u_0 = u = u_{I+1}$。假设 $i_0$ 是一个内部点：如果 $i_0 \in \{1, \dots, I\}$，那么我们有

$$
0 \le h_{i_0} f_{i_0} = k_{i_0} u_{i_0} - \frac{k_{i_0+1/2}}{h_{i_0+1/2}} (u_{i_0+1} - u_{i_0}) + \frac{k_{i_0-1/2}}{h_{i_0-1/2}} (u_{i_0} - u_{i_0-1}) \ge 0.
$$

每当 $\lambda > 0$ 时，这证明了 $u_{i_0} \ge 0$。如果 $\lambda = 0$，我们可以从该关系推断出 $u_{i_0} = u_{i_0+1}$。因此我们得到 $f$ 精确为零的结果，这与假设矛盾。对于所有 $j \in \{1, \dots, I\}$，我们有 $u_j > 0$。因此，矩阵 $\lambda \text{diag}(h_1, \dots, h_I) + \hat{\mathbb{A}}$ 是单调的。$L^\infty$ 稳定性在于，当存在常数右端项 $f$ 时，我们知道一个特定解。如果我们知道 $u_k$ 使得 $k w_j = h_j$，那么 $\hat{k} u = h f$ 的解 $u$ 满足 $\hat{k}(\|f\|_\infty w - u_j) = h_j (\|f\|_\infty - f_j) \ge 0$。我们推断对于所有 $j$，$\|f\|_\infty w_j \ge u_j$，所以 $\|u\|_\infty \le \|f\|_\infty \|w\|_\infty$。最后，对于常数系数，每当 $\lambda = 0$ 时，我们可以验证 $w_j = \frac{1}{2}(\bar{x}_j)(1 - \bar{x}_j) + \frac{h_j^2}{8}$ 满足 $\hat{k} w_j = h_j$。

### 2.3.2. 不连续系数

当系数 $k$ 在界面 $x = \bar{x}_{i+1/2}$ 上不连续时，在定义数值系数 $k_{i+1/2}$ 的值时存在歧义。其思路是复现连续情况中的公式。我们记 $k^\pm = \lim_{h \to 0^\pm} k(\bar{x}_{i+1/2} + h)$。对于 $f \in L^2$，我们已经看到通量 $ku'$ 是连续的，当 $k$ 有跳跃时，$u'$ 也以一种方式存在跳跃，使得乘积保持连续（在这种情况下，$u$ 是连续的但不是 $C^1$；参见图 2.16 中描述的示例）。因此我们有

$$
\lim_{h \to 0^+} k(\bar{x}_{i+1/2} + h) \frac{u(\bar{x}_{i+1/2} + h) - u(\bar{x}_{i+1/2})}{h} = \lim_{h \to 0^-} k(\bar{x}_{i+1/2} + h) \frac{u(\bar{x}_{i+1/2} + h) - u(\bar{x}_{i+1/2})}{h}.
$$

我们首先寻求 $u_{i+1/2}$，使得离散类比得到满足

$$
k^+ \frac{u_{i+1} - u_{i+1/2}}{x_{i+1} - x_{i+1/2}} = k^- \frac{u_{i+1/2} - u_i}{x_{i+1/2} - x_i}.
$$

我们令 \(F_{i+1/2}\) 表示这个共同值，它将是界面 \(x_{i+1/2}\) 处的数值通量值。换句话说，我们有

$$
u_{i+1/2} = \frac{u_{i+1}k^+/h_{i+1} + u_i k^-/h_i}{k^+/h_{i+1} + k^-/h_i}.
$$

然后，\(k_{i+1/2}$ 被定义，使得 \(F_{i+1/2} = k_{i+1/2} \frac{u_{i+1} - u_i}{h_{i+1/2}}\)。因此我们得到数值通量的以下表达式

$$
F_{i+1/2} = \frac{2k^+k^-}{h_{i+1}k^- + k^+/h_{i+1} + k^-/h_i} \frac{h_{i+1/2}}{h_{i+1/2}} \frac{u_{i+1} - u_i}{h_{i+1/2}},
$$

也就是说，

$$
k_{i+1/2} = \frac{2h_{i+1/2}}{h_i/k^- + h_{i+1}/k^+}. [2.26]
$$

当 \(h_i = h_{i+1/2} = h$ 时，这个系数就是谐波平均 \(1/k^- + 1/k^+$。

我们已经看到，在建立有限体积方法收敛性时的关键点在于通量的一致性性质，这等价于证明

$$
\lim_{h \to 0} R_{i+1/2} = \lim_{h \to 0} k_{i+1/2} \frac{u(\bar{x}_{i+1}) - u(\bar{x}_i)}{h_{i+1/2}} - w(\bar{x}_{i+1/2}) = 0,
$$

其中 \(w(x) = (k \frac{d}{dx} u)(x)$。尽管 \(k\) 是不连续的，但右端项 \(f$ 的正则性意味着 \(w$ 是一个正则函数（对于 \(f \in L^2$ 至少是连续的，参见引理 2.1），我们将为证明指定所需的正则度。我们将所需量改写为

$$
R_{i+1/2} = \frac{k_{i+1/2}}{h_{i+1/2}} \int_{\bar{x}_i}^{\bar{x}_{i+1}} \frac{w(y)}{k(y)} dy - w(\bar{x}_{i+1/2}).
$$

现在，我们有

$$
w(y) = w(\bar{x}_{i+1/2}) + \int_0^1 w'(\bar{x}_{i+1/2} + \theta(y - \bar{x}_{i+1/2}))(y - \bar{x}_{i+1/2}) d\theta
$$

这导致

$$
R_{i+1/2} = w(\bar{x}_{i+1/2}) \left( \frac{k_{i+1/2}}{h_{i+1/2}} \int_{\bar{x}_i}^{\bar{x}_{i+1}} \frac{dy}{k(y)} - 1 \right) + r_h
$$

其中余项 \( r_h \) 当 \( h \to 0 \) 时确实趋于 0，因为

$$
|r_h| = \left| \frac{k_{i+1/2}}{h_{i+1/2}} \bar{x}_{i+1} \frac{1}{k(y)} \int_0^1 u'(\bar{x}_{i+1/2} + \theta(y - \bar{x}_{i+1/2}))(y - \bar{x}_{i+1/2}) d\theta dy \right|
\le \frac{K}{\kappa} \|u'\|_{L^\infty} h.
$$

因此，对于所有界面 \( x = x_{i+1/2} \)，我们可以设定

$$
k_{i+1/2} = \frac{h_{i+1/2}}{\int_{\bar{x}_i}^{\bar{x}_{i+1}} \frac{dy}{k(y)}}.
$$

如果 \( x \mapsto k(x) \) 在 \( ]x_i, x_{i+1/2}] \) 上满足 \( k(x) = k^- \) 且在 \( ]x_{i+1/2}, x_{i+1}] \) 上满足 \( k(x) = k^+ \)，我们得到 \( k_{i+1/2} = \frac{h_{i+1/2}}{h_i/(2k^-) + h_{i+1}/(2k^+)} \)。更一般地，假设 \( k \) 在两侧都是 \( C^1 \)，且 \( \lim_{x \to x_{i+1/2}^\pm} = k^\pm \)。因此，我们也有

$$
\frac{1}{h_{i+1/2}} \int_{\bar{x}_i}^{\bar{x}_{i+1}} \frac{dy}{k(y)} = \frac{1}{h_{i+1/2}} \left( \int_{\bar{x}_i}^{\bar{x}_{i+1/2}} \frac{dy}{k(y)} + \int_{\bar{x}_{i+1/2}}^{\bar{x}_{i+1}} \frac{dy}{k(y)} \right)
= \frac{h_i/k^- + h_{i+1}/k^+}{2h_{i+1/2}}
+ \frac{1}{h_{i+1/2}} \int_{\bar{x}_{i+1/2}}^{\bar{x}_{i+1/2}} \left( \frac{1}{k(y)} - \frac{1}{k^-} \right) dy + \frac{1}{h_{i+1/2}} \int_{\bar{x}_{i+1/2}}^{\bar{x}_{i+1}} \left( \frac{1}{k(y)} - \frac{1}{k^+} \right) dy
= \frac{h_i/k^- + h_{i+1}/k^+}{2h_{i+1/2}} + s_h, \quad \text{avec } |s_h| \le Ch,
$$

这证明了通过 [2.26] 定义 \( k_{i+1/2} \) 是合理的。

### 2.3.3. 多维问题

将有限体积方法推广以求解多维椭圆问题会导致与网格几何相关的困难。为了说明这些困难，我们将限制在二维情况，并用一组凸多边形 \( \Omega = \bigcup_{j=1}^J T_j \) 覆盖研究域 \( \Omega \subset \mathbb{R}^2 \)。这些多边形代表控制体积。对于每个多边形 \( T_j \)，我们选择一个“代表点” \( G_j \)。该点可以是 \( T_j \) 的重心，但可能有更实际的选择。我们假设网格是 *符合的*：如果对于两个控制体积 \( T_i \) 和 \( T_j \) 有 \( T_i \cap T_j \neq \emptyset \)，那么交集是 \( T_i \) 和 \( T_j \) 的一边之一。我们仍然通过最小化由以下公式得到的方案来获得



对控制体上的方程进行积分。让我们考虑具有狄里克莱边界条件的简单拉普拉斯问题

\[
\lambda u - \Delta u = f \in L^2(\Omega), \quad u|_{\partial \Omega} = 0.
\]

有限体方案受以下关系式的启发

\[
\frac{\lambda}{|T_j|} \int_{T_j} u(y) dy - \frac{1}{|T_j|} \int_{\partial T_j} \nabla_x u(y) \cdot n_j(y) d\sigma(y) = \frac{1}{|T_j|} \int_{T_j} f(y) dy,
\]

其中 $n_j(y)$ 表示点 $y \in \partial T_j$ 处的外向单位法向量，$d\sigma$ 是 $\partial T_j$ 上的勒贝格测度。我们可以通过赋予网格特定结构来定义 $\nabla_x u(y) \cdot n_j$ 的一个简单近似。因此，如果对于所有具有公共边 $\mathscr{A}_{jk}$ 的体 $T_j, T_k$，线段 $G_j G_k$ 垂直于 $\mathscr{A}_{jk}$，则称该网格为 *可接受的*。在此情况下，

\[
\nabla_x u(y_\cdot) \cdot n(y_\cdot) \quad \text{近似为} \quad \frac{u(G_k) - u(G_j)}{|G_k G_j|}, \quad [2.27]
\]

with $G_j G_k \cap \mathscr{A}_{jk} = \{y_\cdot\}$. 然而，结构假设对网格是一个非常强的限制。它对矩形控制体或由等边三角形组成的网格是满足的，其中 $G_j$ 是体 $T_j$ 的重心。对于更一般的网格，该条件可能被违反：因此，由 [2.27] 定义的通量不一致，且该方案不收敛于连续问题的解 [FAI 92]。此外，如果拉普拉斯问题被替换为

\[
-\nabla \cdot (k(x) \nabla u) = f \in L^2(\Omega), \quad u|_{\partial \Omega} = 0,
\]

with $k$ a matrix of $M_N(\mathbb{R})$, such that $0 < \kappa |\xi|^2 \le k(x)\xi \cdot \xi \le K |\xi|^2$ with $\kappa, K > 0$, this approximation is not enough: it only provides an approximation of the gradient of $u$ in the direction of the normal vector $n(y)$, while we now need to know $\nabla u$ in the transverse direction to evaluate $\int_{\partial T_j} k \nabla u(y) \cdot n_j(y) d\sigma(y)$.

这些问题强烈受到与多孔介质中流动模拟相关的应用所激励。对于这些应用，基于有限差分或有限元近似的方法已达到一定极限，特别是对于非常不均匀的环境。该主题是活跃的研究领域，特别是自 [COU 99, DOM 05] 的发展以来，这些发展为在控制体界面上构建 $\int_{\partial T} k \nabla u \cdot n(y) d\sigma(y)$ 的有效近似以管理这些困难提供了线索。参考著作 [EYM 00] 对这些有限体方法及其分析提供了更完整的概述。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_204_0.png)

Figure 2.7. 可接受网格示例：线段 \(G_i G_j\) 以直角切割 \(T_i\) 和 \(T_j\) 的公共边

## 2.4. 椭圆方程的有限元近似

### 2.4.1. 一维中的 \(\mathbb{P}_1\) 近似

有限元（FE）方法使用问题 [2.2] 的变分公式：我们已经看到 [2.2] 导出了关系式

\[
\lambda \int_0^1 u(x)\varphi(x) dx + \int_0^1 k(x) \frac{d}{dx}u(x) \frac{d}{dx}\varphi(x) dx = \int_0^1 f(x)\varphi(x) dx, \quad [2.28]
\]

该关系式对所有 \(\varphi \in C^1([0,1])$ 且满足 \(\varphi(0) = 0 = \varphi(1)$ 的 \(\varphi\) 成立。其思想是使用这类描述有限维向量空间的受限测试函数 \(\varphi\) 类；因此，我们寻求该空间中元素形式的解 \(u\) 的近似。我们继续使用 \([0, 1]\) 的划分

\[
x_0 = 0 < x_1 < ... < x_I < x_{I+1} = 1
\]

并使用符号

\[
h_{i+1/2} = x_{i+1} - x_i, \quad h = \max \{h_{i+1/2}, \quad i \in \{0, ..., I\}\}.
\]

我们现在定义一个旨在近似 (2.28) 的“自然”函数空间的有限维空间。该近似空间由以下给出

\[
V_h = \{ \varphi \in C^0([0,1]), \quad \varphi(0) = 0 = \varphi(1), \quad \varphi|_{\mathscr{T}_j} \in \mathbb{P}_1 \text{ for all } j \in \{0, ..., I\} \}
\]

其中 \(\mathscr{T}_j = [x_j, x_{j+1}]$（注意 \(\bigcup_{j=0}^I \mathscr{T}_j = [0, 1]\)），且 \(\mathbb{P}_1\) 表示次数 \(\le 1$ 的多项式集合。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_205_0.png)

Figure 2.8. 不可接受网格示例：线段 \(G_i G_j\) 不以直角与 \(T_i\) 和 \(T_j\) 的公共边相交；包含在 \(G_i\) 和 \(G_j\) 中的数值未知数不足以在法向量 \(n(y_*)\) 方向上推导离散导数

### LEMMA 2.5.— 集合 $V_h$ 是由以下函数张成的维数为 $I$ 的向量空间

\[
x \mapsto \varphi_j(x) = \left\{ \begin{array}{ll} \frac{x - x_{j-1}}{x_j - x_{j-1}} & \text{for } x_{j-1} \le x \le x_j, \\ \frac{x_{j+1} - x}{x_{j+1} - x_j} & \text{for } x_j \le x \le x_{j+1}, \\ 0 & \text{elsewhere} \end{array} \right.
\]

with \(j \in \{1, ..., I\}\).

![](img/37e215dcb7e89ca3a6f4fef860ad1174_206_0.png)

Figure 2.9. 不可接受网格示例：线段 $G_k G_j$ 不与 $T_k$ 和 $T_j$ 的公共边相交

![](img/37e215dcb7e89ca3a6f4fef860ad1174_206_1.png)

Figure 2.10. $P_1$ 基函数示例。有关本图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

### PROOF.— 映射

\[
\Phi : V_h \longrightarrow \mathbb{R}^I, \quad u \longmapsto (u(x_1), \dots u(x_I))
\]

是线性且双射的。确实，在每个区间 \(\mathcal{I}_j, j$ 描述 \(\{0, \dots I\}$ 上，一个函数 \(u \in V_h$ 形式为 \(\alpha_j x + \beta_j$。如果 \(\Phi(u) = 0$，则由 \(u(0) = 0 = u(1)$ 可得 \(\beta_0 = 0 = \alpha_0 = 0$，接着，所有系数 \(\alpha_j$ 和 \(\beta_j$ 均为零；这证明了 \(\Phi$ 是单射。然后，给定 \(y \in \mathbb{R}^I$，我们构造系数 \(\alpha_j, \beta_j$，使得 \(u \in V_h$ 满足 \(\Phi(u) = y$: \(\beta_0 = 0, \alpha_0 = \frac{y_1}{x_1}, \alpha_j = \frac{y_{j+1}-y_j}{x_{j+1}-x_j}$ 和 \(\beta_j = y_j - \frac{y_{j+1}-y_j}{x_{j+1}-x_j} x_j$，...（使用约定 \(y_0 = 0 = y_{I+1}$ 以考虑狄里克莱条件），以表明 \(\Phi$ 是满射。现在，\(I$ 个函数 \(\varphi_i \in V_h$ 线性无关，因此构成 \(V_h$ 的一组基。

注意，[2.28] 仍然由 \(\varphi_i$’s 满足：我们在线段 \([x_i, x_{i+1}]$ 上积分，并利用 \(\varphi_i$ 和 \(x \mapsto k(x) \frac{d}{dx} u(x)$ 的连续性得出结论。因此，我们寻求定义 [2.2] 解的如下形式的近似

\[
u_h(x) = \sum_{j=1}^I u_j \varphi_j(x) \in V_h.
\]

数值未知数 \(U = (u_1, \dots u_I)$ 现在对应于该展开中 \(u_h$ 的系数。我们通过要求以下条件来定义它们

\[
\lambda \int_0^1 u_h(x) \varphi_j(x) dx + \int_0^1 k(x) \frac{d}{dx} u_h(x) \frac{d}{dx} \varphi_j(x) dx = \int_0^1 f(x) \varphi_j(x) dx \quad [2.29]
\]

is satisfied for all \(j \in \{1, \dots, I\}$. 这等价于说向量 \(U$ 是线性系统的解

\[
AU = F, \quad F_i = \int_0^1 f(x) \varphi_i(x) dx,
\]

\[
A_{i,j} = \lambda \int_0^1 \varphi_i(x) \varphi_j(x) dx + \int_0^1 k(x) \frac{d}{dx} \varphi_i(x) \frac{d}{dx} \varphi_j(x) dx.
\]

系数矩阵 \(\int_0^1 \varphi_i(x)\varphi_j(x) \, dx$ 称为 *质量矩阵*，系数矩阵 \(\int_0^1 \frac{d}{dx}\varphi_i(x)\frac{d}{dx}\varphi_j(x) \, dx$ 称为 *刚度矩阵*。矩阵 \(A$ 是可逆的，包括 \(\lambda = 0$ 的情况，因为对于所有 \(\xi \in \mathbb{R}^I \setminus \{0\}$，我们有

\[
A\xi \cdot \xi = \lambda \int_0^1 \left( \sum_{i=1}^I \varphi_i(x)\xi_i \right)^2 dx + \int_0^1 k(x) \left( \sum_{i=1}^I \frac{d}{dx}\varphi_i(x)\xi_i \right)^2 dx
\]
\[
\ge \kappa \int_0^1 \left( \sum_{i=1}^I \frac{d}{dx}\varphi_i(x)\xi_i \right)^2 dx \ge 0,
\]
[2.30]

并且，事实上，该量对任何 \(\xi \neq 0$ 都严格为正。证明此性质的关键在于注意到

\[
\frac{d}{dx}\varphi_j(x) = \left\{ \begin{array}{ l l } \frac{1}{x_j - x_{j-1}} & \text{for } x_{j-1} \le x \le x_j, \\ \frac{-1}{x_{j+1} - x_j} & \text{for } x_j \le x \le x_{j+1}, \\ 0 & \text{elsewhere} \end{array} \right.
\]

and that the segments \([0, x_1]$, \([x_I, 1]$ only intersect the support of one of those basis functions. Let \(\xi \in \text{Ker}(A)$. It follows from [2.30] that \(\sum_{i=1}^I \xi_i \frac{d}{dx}\varphi_i(x) = 0$ for almost all \(x \in [0, 1]$. With the convention \(\xi_0 = 0 = \xi_{I+1}$, we can rewrite this relation as

\[
\sum_{i=0}^I (\xi_{i+1} - \xi_i) \frac{1}{x_{i+1} - x_i} = 0,
\]

which implies \(\xi_1 = \xi_2 = ... = \xi_I = 0$. Therefore, the functions \(\frac{d}{dx}\varphi_i\) are linearly independent. Moreover, note that [2.29] means that \(u_h$ is simply the projection of \(u$ on \(V_h$ for the scalar product

\[
\langle u|v \rangle = \lambda \int_0^1 u(x)v(x) dx + \int_0^1 k(x) \frac{d}{dx}u(x) \frac{d}{dx}v(x) dx
\]

because we have \(\langle u - u_h | \varphi_i \rangle = 0$ for all \(i \in \{1, ..., I\}$.

### NOTE 2.7.— 对于步长 \(h > 0$ 的均匀网格，我们有

\[
\varphi_i(x) = \frac{x - (i-1)h}{h} \mathbf{1}_{(i-1)h \le x \le ih} + \frac{(i+1)h - x}{h} \mathbf{1}_{ih \le x \le (i+1)h}
\]




并且对于常系数 \( k(x) = k > 0 \)，我们得到

\( A = \frac{\lambda h}{6} \begin{pmatrix} 4 & 1 & 0 & \cdots & 0 \\ 1 & \ddots & \ddots & \ddots & \vdots \\ 0 & \ddots & \ddots & \ddots & 0 \\ \vdots & \ddots & \ddots & \ddots & 1 \\ 0 & \cdots & 0 & 1 & 4 \end{pmatrix} - \frac{k}{h} \begin{pmatrix} -2 & 1 & 0 & \cdots & 0 \\ 1 & \ddots & \ddots & \ddots & \vdots \\ 0 & \ddots & \ddots & \ddots & 0 \\ \vdots & \ddots & \ddots & \ddots & 1 \\ 0 & \cdots & 0 & 1 & -2 \end{pmatrix} \)

为了证明这种方法的有效性，我们首先确定一个插值结果。

### 命题 2.5。设 \( g \in C^2([0, 1]) \) 满足 \( g(0) = 0 = g(1) \)。我们记 \( \tilde{g}_h(x) = \sum_{i=1}^l g(x_i)\varphi_i(x) \)。因此，存在一个 \( C > 0 \)，使得

\( \sup_{x \in [0,1]} |\tilde{g}_h(x) - g(x)| \le C h^2, \quad \sup_{x \in [0,1]} \left| \frac{d}{dx} \tilde{g}_h(x) - \frac{d}{dx} g(x) \right| \le C h. \)

### 证明。对于所有 \( x_i \le x \le x_{i+1} \)，我们有

\( \frac{d}{dx} \tilde{g}_h(x) = \frac{1}{h_{i+1/2}} (g(x_{i+1}) - g(x_i)) = \frac{1}{h_{i+1/2}} \int_{x_i}^{x_{i+1}} \frac{d}{dz} g(z) \, dz. \)

由此可得

\( \frac{d}{dx} \tilde{g}_h(x) - \frac{d}{dx} g(x) = \int_0^1 \left( \frac{d}{dx} g(x_i + \theta h_{i+1/2}) - \frac{d}{dx} g(x) \right) d\theta \)

其绝对值被 \( 2 \sup_{\xi} \left| \frac{d^2}{d\xi^2} g(\xi) \right| h \) 所上界。同样，我们确定 \( \tilde{g}_h - g \) 的上界为 \( C h^2 \)。

利用引理 2.2，我们得到

\( \|u_h - u\|_{L^2}^2 \le \frac{\lambda}{\kappa} \|u_h - u\|_{L^2} + \|u'_h - u'\|_{L^2}^2 \le \frac{1}{\kappa} \left( \lambda \int_0^1 (u_h - u)^2(x) dx + \int_0^1 k(x) (u'_h - u')^2(x) dx \right) \le \frac{1}{\kappa} \inf_{\varphi \in V_h} \left( \lambda \int_0^1 (\varphi - u)^2(x) dx + \int_0^1 k(x) (\varphi' - u')^2(x) dx \right) \)

根据通过正交投影对 \(u_h\) 的诠释

\(\le \frac{1}{\kappa} \left( \lambda \int_0^1 (\tilde{u}_h - u)^2(x) dx + \int_0^1 k(x) (\tilde{u}_h' - u')^2(x) dx \right)\)

因为 \(\tilde{u}_h \in V_h\)

\(\le \frac{\lambda}{\kappa} \|\tilde{u}_h - u\|_{L^\infty}^2 + \frac{K}{\kappa} \|\tilde{u}_h' - u'\|_{L^\infty}^2 \le \frac{\lambda + K}{\kappa} C h^2\)

根据命题 2.5。

### 定理 2.10。存在一个常数 \(C > 0\)，使得近似解 \(u_h\) 与 [2.2] 的解 \(u\) 之间的误差满足

\(\|u_h - u\|_{L^\infty} \le \|u_h' - u'\|_{L^2} \le C h.\)

我们注意到，所得到的估计似乎不如有限差分离散得到的估计有利，尽管两种方法对应的矩阵非常相似。然而，在这种诠释中应当注意，为了证明一致性估计而要求的解的范数也不同：\(\sup_\xi \left| \frac{d^2}{dx^2} g(\xi) \right|\) 而不是 \(\sup_\xi \left| \frac{d^4}{dx^4} g(\xi) \right|\)。最后，有限元方法偏爱变分公式，通过使用底层函数空间，可以获得更精细的估计：\(L^\infty\) 框架不太适合推导有限元方法的误差估计，这与 \(L^2\) 框架形成对比。

### 2.4.2. 一维中的 \(\mathbb{P}_2\) 近似

为了提高近似的阶数，其思路是使用更高阶的多项式。例如，使用二阶多项式时，基函数是通过对以下函数进行适当变换得到的

\(\psi_0(x) = 2(x - 1/2)(x - 1),\)

\(\psi_{1/2}(x) = -4x(x - 1),\)

\(\psi_1(x) = 2x(x - 1/2),\)

如图 2.12 所示。从概念角度来看，以这种方式修改基函数并不带来新的困难。相反，其实现稍微更微妙一些：我们没有有限元矩阵的简单表达式，如注释 2.7 中针对 \(\mathbb{P}_1\) 元素所讨论的那样。

我们采用更系统的角度来构造矩阵，该方法可推广到更高维度。我们令 \(\psi_i\) 表示基函数。函数 \(\psi_i\) 是分段多项式，在此情况下为 2 次。它在网格节点 \(i\) 处等于 1，在其他地方等于 0。为了得到有限元矩阵的元素 \(A_{ij}\)，我们必须计算如下形式的积分

\(\sum_e \int_{I_e} k(x) \psi_i'(x) \psi_j'(x) \, dx\)

其中求和对象是所有端节点为 \(i\) 和 \(j\) 的线段 \(I_e\)。为了构造矩阵，需要对元素进行编号，并建立对应表，以识别给定节点属于哪个元素以及网格节点。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_211_0.png)

对于一维中的 \(\mathbb{P}_2\) 元素，我们可以按以下步骤进行。我们使用点 \(x_0 = 0 < x_1 < \dots < x_J < x_{J+1} = 1\) 对线段 \([0, 1]\) 进行离散化。基函数还涉及重心 \(x_{j+1/2} = (x_j + x_{j+1})/2, j \in \{0, \dots J\}\)（见图 2.11）。因此，未知数和基函数附着在节点 \((x_j, x_{j+1/2}, x_{j+1})\) 上：我们记 \(U = (u_0, u_{1/2}, u_1, \dots, u_J, u_{J+1/2}, u_{J+1})\) 为对应于节点 \(Y = (x_0, x_{1/2}, x_1, \dots, x_J, x_{J+1/2}, x_{J+1})\) 的数值未知数向量。因此，我们有 \((J+1)\) 个线段，每个线段涉及三个节点；向量 \(U\) 和 \(Y\) 有 \((2J+3)\) 个坐标（\((J+2)\) 个接口和 \((J+1)\) 个重心）。为了构造矩阵，我们遍历线段 \(k \in \{1, \dots J+1\}\)，并调整索引为 \(2k+i-2, 2k+j-2\) 的节点的贡献，其中 \(i, j\) 取值于 \(\{1, 2, 3\}\)。

对于常系数问题，我们必须计算以下积分

\(\int_0^1 \psi'_0(x) \psi'_0(x) \, dx, \int_0^1 \psi'_0(x) \psi'_{1/2}(x) \, dx, \int_0^1 \psi'_0(x) \psi'_1(x) \, dx,\)
\(\int_0^1 \psi'_{1/2}(x) \psi'_0(x) \, dx, \int_0^1 \psi'_{1/2}(x) \psi'_{1/2}(x) \, dx, \int_0^1 \psi'_{1/2}(x) \psi'_1(x) \, dx,\)
\(\int_0^1 \psi'_1(x) \psi'_0(x) \, dx, \int_0^1 \psi'_1(x) \psi'_{1/2}(x) \, dx, \int_0^1 \psi'_1(x) \psi'_1(x) \, dx.\)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_212_0.png)

图 2.12. P2 基函数。有关本图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

我们得到

\( M_{loc} = \frac{1}{3} \begin{pmatrix} 7 & -8 & 1 \\ -8 & 16 & -8 \\ 1 & -8 & 7 \end{pmatrix} \)。

拉普拉斯矩阵的构造如下：

- 从 \( A = 0 \) 开始。
- 对 \( k = 1 \) 到 \( k = (J + 1) \),
  - 对 \( i = 1 \) 到 \( i = 3 \) 和 \( j = 1 \) 到 \( j = 3 \)
    - \( I = 2k + i - 2, J = 2k + j - 2 \),
    - \( A(I, J) = A(I, J) + M_{loc}(i, j) \)。
- 将其按比例\(^9\) 缩放 \( A = \frac{1}{h} A \)
- 考虑边界条件。

9 这里 \( h > 0 \) 表示空间步长，我们假设其是均匀的（\( x_{j+1} - x_j = x_{j+1/2} - x_{j-1/2} = h \)）。基函数通过关系 \( \psi_h(y) = \psi(\frac{y-x_j}{h}) \) 在网格上定义，其中 \( y \in [x_j, x_{j+1}] \)。因子 \( 1/h \) 来自以下事实的组合：\( \psi'_h(y) = \frac{1}{h} \psi'(\frac{y-x_j}{h}) \) 以及我们使用变量代换 \( y = x_j + xh \) 从对 \( [x_j, x_{j+1}] \) 的积分转换为对 \( [0, 1] \) 的积分。

我们使用类似的思路来构造数据 \( F \)，计算积分 \( \int f(x)\psi_i(x)dx \)。就此而言，这些积分通常无法精确计算。有必要使用近似公式；然而，这些公式本身必须被选择以保证高质量的近似（如果定义矩阵系统的积分是用简单的矩形法计算的，那么使用 \(\mathbb{P}_2\) 元素就没有意义！）。这些问题在附录 2 中讨论。

### 2.4.3. 有限元方法，推广到更高维度

为了将该方法推广到更高维度，我们按以下步骤进行。事实上，我们可以发展一个抽象框架，使我们能够分析有限元数值方案。我们有两个工作函数空间 \( V \) 和 \( H \)。它们是实希尔伯特空间，分别具有内积 \( \langle \cdot | \cdot \rangle_V \) 和 \( \langle \cdot | \cdot \rangle_H \) 以及相关的范数，记为 \( \|\cdot\|_V \) 和 \( |\cdot|_H \)。我们假设 \( V \subset H \)，且嵌入是连续且稠密的。此外，利用 Riesz 定理，我们可以识别 \( H \) 及其对偶空间 \( H' \)（因此我们不再能识别 \( V \) 和 \( V' \)；参见 [BRÉ 05]）。设 \( f \in H \)，且 \( a \) 是 \( V \times V \) 上的一个强制且连续的双线性形式。根据 Lax–Milgram 定理，存在唯一的元素 \( u \in V \)，使得对于所有 \( v \in V \)，关系 \( a(u, v) = \langle f|v \rangle_H \) 成立。典型的例子是取 \( V = H_0^1(\Omega) \)、\( H = L^2(\Omega) \) 和 \( V' = H^{-1}(\Omega) \)，函数框架有效地使我们能够处理椭圆问题 [2.1]。

近似的构建依赖于这样一个事实：我们有一系列子空间 \( V_h \subset V \)，其维数为有限 \( N_h = \text{dim}(V_h) < \infty \)。然后，对于任何固定的 \( h \)，存在唯一的元素 \( u_h \in V_h \)，使得对于所有 \( v \in V_h \)，关系 \( a(u_h, v) = \langle f|v \rangle_H \) 成立。在实践中，确定 \( u_h \) 涉及求解线性系统。确实，设 \( \{e_1, \dots, e_{N_h}\} \) 是子空间 \( V_h \) 的一组基，可以假设其在 \( V \) 中是标准正交的（即 \( \langle e_i|e_j \rangle_V = \delta_{ij} \)）。因此，我们在此基下分解 \( u_h = \sum_{j=1}^{N_h} u_j e_j \)，系数 \( u_1, \dots, u_{N_h} \) 由以下式给出

\( a\left(\sum_{j=1}^{N_h} u_j e_j, e_i\right) = \sum_{j=1}^{N_h} u_j a(e_j, e_i) = \langle f|e_i \rangle_H \)

对于所有 \( i \in \{1...N_h\} \)（在变分公式中，我们对每个基向量取了 \( v = e_i \)）。该问题可以表示为 \( A_h U = b \) 的形式，其中 \( b_i = \langle f|e_i \rangle_H \)，\( U = (u_1, \dots, u_{N_h}) \)，且矩阵 \( A_h \) 的系数由 \( (A_h)_{i,j} = a(e_j, e_i) \) 定义。

### 命题 2.6。矩阵 \( A_h \) 是可逆的。




证明.— 这是双线性形式 $a$ 的强制性的结果。确实，对于所有 $\xi \in \mathbb{R}^{N_h}$，我们有

$$A_h \xi \cdot \xi = \sum_{i,j=1}^{N_h} a(e_j, e_i) \xi_j \xi_i = a \left( \sum_{j=1}^{N_h} \xi_j e_j, \sum_{i=1}^{N_h} \xi_i e_i \right) \ge \kappa \left\| \sum_{j=1}^{N_h} \xi_j e_j \right\|_V^2 = \kappa |\xi|^2.$$

该不等式证明了 $\text{Ker}(A_h) = \{0\}$。

### 注释 2.8.— 在形式 $a$ 对称的情况下，$u$ 表征为以下最小化问题的解 [GOU 11, corollary 5.27]：

$$\frac{1}{2} a(u, u) - (f|u)_H = \inf \left\{ \frac{1}{2} a(v, v) - (f|v)_H, v \in V \right\}.$$

同样，近似解 $u_h$ 是在 $V_h$ 上设定的相同最小化问题的解，它将 $U = (u_1 \dots u_{N_h})$ 定义为 $\mathbb{R}^{N_h}$ 上 $x \mapsto \frac{1}{2} A_h x \cdot x - b \cdot x$ 的极小点。在该对称情况下，$a$ 在 $V$ 上定义一个内积，$u_h$ 可以解释为与该与 $a$ 相关的内积在子空间 $V_h$ 上关于 $u$ 的正交投影。因此，矩阵 $A_h$ 是对称正定的。

通过构造，我们直接得到一个稳定性性质。

### 引理 2.6.— 近似解序列 $(u_h)_{h>0}$ 在 $V$ 中有界，与 $h$ 无关。

证明.— 我们在近似问题的变分公式中使用 $v = u_h \in V_h$。$a$ 的连续性和强制性因此导出 $\kappa \|u_h\|_V^2 \le a(u_h, u_h) = (f|u_h)_H \le \|f\|_H \|u_h\|_V$，所以最终 $\|u_h\|_V \le \|f\|_H / \kappa$（与原问题的解 $u$ 满足的估计类似；参见定理 2.5）。

该方法的一致性涉及构建一个“良好”的近似空间 $V_h$。因此，我们将能够估计 $\|u - u_h\|_V$：当 $h \to 0$ 时，如果空间 $V_h$ 在 $h \to 0$ 时“类似 $V$”且 $\lim_{h \to 0} \dim(V_h) = \infty$，则误差趋于 0。

### 定义 2.4.— 我们说近似方法收敛，如果 $\lim_{h \to 0} \|u - u_h\|_V = 0$。如果存在 $C > 0$，使得 $\|u - u_h\|_V \le C h^k$，则称该方法为 $k$ 阶。

分析这些方法的关键工具是

### 引理 2.7（塞亚引理）。— 存在仅依赖于双线性形式 $a$ 的常数 $C > 0$，使得

$$\|u - u_h\|_V \le C \inf \{ \|u - v_h\|_V, v_h \in V_h \} = C \|u - P_h u\|_V = C \text{dist}(u, V_h)$$

其中 $P_h u$ 表示 $u$ 在 $V_h$ 上的正交投影（关于内积 $(\cdot|\cdot)_V$）。

证明.— 令 \(v_h \in V_h\)。那么，\(u_h - v_h \in V_h \subset V\)，因此

$$a(u - u_h, u_h - v_h) = a(u, u_h - v_h) - a(u_h, u_h - v_h) = \langle f | u_h - v_h \rangle - \langle f | u_h - v_h \rangle = 0 = a(u - u_h, u_h - u) + a(u - u_h, u - v_h).$$

由此可得

$$\kappa \|u - u_h\|_V^2 \le a(u - u_h, u - u_h) = a(u - u_h, u - v_h) \le K \|u - u_h\|_V \|u - v_h\|_V.$$

我们通过对 $v_h \in V_h$ 取下确界得出 \(C = K/\kappa\)。这一结果确实表达了一致性性质；误差 \(u - u_h\) 从上方被 \(C \times\) $u$ 到最接近 $u$ 的点 $V_h$ 的距离所界限。此外，请注意属性 \(V_h \subset V\) 在此上下文中是必不可少的；我们说近似空间是 *符合的*。

当 $a$ 对称时，我们可以改进估计，因为在此情况下

$$a(u - v_h, u - v_h) = a(u - u_h, u - u_h) + a(u_h - v_h, u_h - v_h) + 2 \underbrace{a(u - u_h, u_h - v_h)}_{=0 \text{ since } u_h - v_h \in V_h \subset V} \ge a(u - u_h, u - u_h).$$

这证明了 $a(u - u_h, u - u_h) = \inf \{a(u - v_h, u - v_h), v_h \in V_h\}$，因此我们得到对所有 $v_h \in V_h$ 的估计 $\alpha \|u - u_h\|_V^2 \le K \|u - u_h\|_V \|u - v_h\|_V$。事实上，在对称情况下，如上文所述，$u_h$ 是 $u$ 在 $V_h$ 上关于与 $a$ 相关的内积的正交投影。

因此，该方法的收敛性由以下陈述保证。

### 定理 2.11.— 我们假设存在

- 一个在 $V$ 中稠密的子空间 $\mathcal{V}$；
- 一个映射 $r_h : \mathcal{V} \to V_h$，使得对于所有 $v \in \mathcal{V}$，都有 $\lim_{h \to 0} \|v - r_h(v)\|_V = 0$。

那么，变分近似方法收敛。

证明.— 令 $u \in V$ 和 $\varepsilon > 0$。由稠密性，存在 $v_\varepsilon \in \mathscr{V}$，使得 $\|u - v_\varepsilon\|_V \le \varepsilon$。此外，由于 $\varepsilon$ 固定，存在 $h(\varepsilon) > 0$，使得如果 $0 < h < h(\varepsilon)$，则 $\|v_\varepsilon - r_h(v_\varepsilon)\|_V \le \varepsilon$。由此可得

$$\|u - u_h\|_V \le C \inf \{ \|u - v_h\|_V, v_h \in V_h \} \le C \|u - r_h(v_\varepsilon)\|_V \le C (\|u - v_\varepsilon\|_V + \|v_\varepsilon - r_h(v_\varepsilon)\|_V) \le 2C \varepsilon$$

前提是 $0 < h < h(\varepsilon)$。

最后，我们引入伴随形式

$$a_*(u, v) = a(v, u),$$

它也满足拉克斯-米尔格拉姆定理的假设。结果，对于所有 $\phi \in H$，存在唯一元素 $v_\phi \in V$，使得对于所有 $v \in V$ 都有 $a_*(v_\phi, v) = (\phi|v)_H$。

### 引理 2.8（奥宾-尼奇引理）。— 以下关系成立：

$$\|u - u_h\|_H \le M \sup_{\phi \in H \setminus \{0\}} \left\{ \frac{1}{\|\phi\|_H} \inf_{v_h \in V_h} \|v_\phi - v_h\|_V \right\} \|u - u_h\|_V$$

证明.— 我们有

$$
\begin{aligned}
\|u - u_h\|_H &= \sup_{\phi \in H \setminus \{0\}} \left\{ \frac{(u - u_h, \phi)_H}{\|\phi\|_H} \right\} \\
&= \sup_{\phi \in H \setminus \{0\}} \left\{ \frac{a_\star(v_\phi, u - u_h)}{\|\phi\|_H} \right\} \text{ since } u - u_h \in V \\
&= \sup_{\phi \in H \setminus \{0\}} \left\{ \frac{a(u - u_h, v_\phi)}{\|\phi\|_H} \right\} \\
&= \sup_{\phi \in H \setminus \{0\}} \left\{ \frac{a(u - u_h, v_\phi - v_h)}{\|\phi\|_H} \right\} \\
&\quad \text{for all } v_h \in V_h \subset V \text{ since } a(u, v_h) = a(u_h, v_h) \\
&\le M \sup_{\phi \in H \setminus \{0\}} \left\{ \frac{\|u - u_h\|_V \|v_\phi - v_h\|_V}{\|\phi\|_H} \right\} \text{ by continuity of } a.
\end{aligned}
$$

该关系对所有 $v_h \in V_h$ 成立。特别是，它对 $P_h v_\phi$ 成立，$P_h v_\phi$ 是 $v_\phi$ 在 $V_h$ 上的正交投影，满足

$$\|v_\phi - P_h v_\phi\|_V = \inf \{ \|v_\phi - v_h\|_V, v_h \in V_h \}.$$

该陈述使我们能够改进误差估计，代价是考虑一个较弱的范数（一个“小”L²范数，而不是“大”H¹范数）。确实，如果我们能够证明 $\|u - u_h\|_V \le C \|f\|_H h$，那么同类估计也适用于伴随问题，对于该问题我们也可以定义一个变分近似：$\|v_\phi - v_{\phi,h}\|_V \le C \|\phi\|_H h$。现在，我们有 $\inf \{ \|v_\phi - v_h\|_V, v_h \in V_h \} \le \|v_\phi - v_{\phi,h}\|_V$。由此可得

$$\|u - u_h\|_H \le M \sup_{\phi \in H \setminus \{0\}} \left\{ \frac{\|v_\phi - v_{\phi,h}\|_V}{\|\phi\|_H} \right\} \|u - u_h\|_V \le C \|f\|_H h^2.$$

在有限元方法中，我们有两种减小误差的方法：使网格更细化或增加局部定义近似的多项式次数。这些“控制参数”的有效性可能取决于所考虑的应用；例如，参见 [AIN 04] 中的评论。

## 2.5. FD、FV 和 FE 方法的数值比较

我们展示了一系列数值测试，在其中，当我们知道问题的显式解时，评估方法的性能

$$
\begin{cases}
-\frac{d}{dx}\left(k(x) \frac{du}{dx}\right) = f(x), & x \in ]0, 1[, \\
u(0) = 0 = u(1).
\end{cases}
\quad [2.31]
$$

- 示例 1：常系数。$k(x) = 1$，$f(x) = e^x$。精确解是

$$u_{\text{exact}}(x) = (e - 1)x - e^x + e.$$

- 示例 2：变系数。$k(x) = 1/\cosh(\sin(\pi x))$，$f(x) = \pi^2 \sin(\pi x)$。精确解是

$$u_{\text{exact}}(x) = \sinh(\sinh(\pi x)).$$

- 示例 3：不连续系数。$k(x) = 1_{[0, 1/4]} + 1_{[3/4, 1]} + 2 \mathbf{1}_{[1/4, 3/4]}$。精确解是

$$u_{\text{exact}}(x) = \frac{x(1-x)}{2} \left(1_{[0, 1/4]} + 1_{[3/4, 1]}\right) + \frac{3}{64} \frac{x(1-x)}{4} \, 1_{[1/4, 3/4]}.$$

我们在等步长网格和由随机选择步长构建的网格上比较这些方法，遵循均匀分布法（边界点 $x_i$ 除外）



按随机方式选取并按照[0, 1]上的均匀定律排序）。对于所有方法，在具有连续系数的均匀网格上（示例1和2），我们观察到2阶收敛（见图2.13和2.14）。对于随机网格也是如此（见图2.15和2.18）。使用P2方法，我们提高了收敛阶，如图2.20所示。对于不连续数据，如示例3，解不再是C^1，一致性分析中提出的估计不再成立。在实践中，我们观察到收敛阶下降（见图2.16、2.17和2.19）。这种下降通过在界面两侧使用系数的调和平均数来定义通量来补偿，特别是在均匀网格上（见图2.16和2.17）。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_218_0.png)

图2.13. 示例1：数值解与精确解；FD方法在规则网格上的L^\infty范数误差曲线（对数-对数尺度，斜率为2的直线）。此图的彩色版本，请参见www.iste.co.uk/goudon/mathmodel.zip

## 2.6. 谱方法

我们介绍了解决问题(2.2)的另一种方法，该方法仍被理解为在有限维空间上的投影。在本介绍中，我们限于\lambda = 0的情况。该方法利用了H_0^1([0, 1])上希尔伯特基的存在性，这是我们为问题分析所确定的函数空间。令\(\{e_n, n \in \mathbb{N}\}\)为\([0, 1]\)上的一族函数，使得

\(\begin{aligned} e_n \in H^1(]0, 1[), \quad e_n(0) = e_n(1), \\ \int_0^1 e_n(x)e_m(x) \, dx + \int_0^1 \frac{d}{dx}e_n(x) \frac{d}{dx}e_m(x) \, dx = \delta_{nm}, \end{aligned}\)

并且对于所有\(f \in H_0^1(]0, 1[\))，我们有

\(\begin{aligned} \lim_{N \to \infty} \left\| f(x) - \sum_{n=0}^N \eta_n e_n(x) \right\|_{H_0^1} = 0, \\ \eta_n = \int_0^1 \left( f(x)e_n(x) + \frac{d}{dx}f(x)\frac{d}{dx}e_n(x) \right) \, dx. \end{aligned}\)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_219_0.png)

**图2.14.** 示例2：FV、FD数值解与精确解；规则网格上FD（x）和FV（o）方法的\(L^\infty\)范数误差曲线（对数-对数尺度，斜率为2的直线）。此图的彩色版本，请参见www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_220_0.png)

图2.15. 示例2：精确解、数值FV解和修正FV解；随机网格上FV（o）和修正FV（x）的L^\infty范数误差曲线（对数-对数尺度，斜率为1[绿色]和2[蓝色]的直线）。此图的彩色版本，请参见www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_220_1.png)

图2.16. 示例3：精确解、数值FV解和修正FV解；规则网格上FV（o）和修正FV（x）的L^\infty范数误差曲线（对数-对数尺度，斜率为1[绿色]和2[蓝色]的直线）。此图的彩色版本，请参见www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_221_0.png)

图2.17. 示例3：精确解、数值FV解和修正FV解；规则网格上FV（o）和修正FV（x）的$L^\infty$范数误差曲线（对数-对数尺度，斜率为1[绿色]和2[蓝色]的直线）。此图的彩色版本，请参见www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_221_1.png)

图2.18. 示例2：随机网格上FE方法的$L^\infty$范数误差曲线（对数-对数尺度，斜率为2的直线）。此图的彩色版本，请参见www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_222_0.png)

图2.19. 示例3：规则网格上FE方法的\(L^\infty\)范数误差曲线（对数-对数尺度，斜率为1[绿色]和2[蓝色]的直线）。此图的彩色版本，请参见www.iste.co.uk/goudon/mathmodel.zip

我们构造形式\( u^{(N)}(x) = \sum_{j=0}^N u_j^{(N)} e_j(x) \)的近似，通过将系数\( u_j^{(N)} \)定义为线性系统的解

```
\(\sum_{j=0}^N \int_0^1 k(x) u_j^{(N)} \frac{d}{dx} e_j(x) \frac{d}{dx} e_k(x) \, dx = \int_0^1 f(x) e_k(x) \, dx \text{ for all } k \in \{1, ..., N\}.\)
```

因此，\( u^{(N)} \) 是\( u \)在\( V^{(N)} = \text{Span}\{x \mapsto e_n(x), n \in \{1, ..., N\}\} \)上的投影，标量积由以下定义

```
\( a(u, v) = \int_0^1 k(x) \frac{d}{dx} u(x) \frac{d}{dx} v(x) \, dx. \)
```

请注意，\( (u, v) \mapsto a(u, v) \) 在集合\( \mathscr{C} = \{u \in C^1([0, L]), u(0) = 0 = u(L)\} \)上定义良好；它是该集合上的对称形式。此外，二次型\( u \mapsto a(u, u) \) 在\( \mathscr{C} \)上是正定的。因此，我们拥有预希尔伯特空间。最后，\( V^{(N)} \) 是一个有限维子空间，因此对于由\( a \) 定义的范数而言是完备的。我们有\( a(u, e_k) = \int_0^1 f(x) e_k(x) \, dx \)，因此对于所有\( v \in V^{(N)} \)，\( a(u^{(N)} - u, v) = 0 \)，这确实表征了\( u^{(N)} \)作为\( u \)在$V^{(N)}$上的正交投影，对应于$a(., .)$。该方法的价值在以下定理中得到体现。

## 定理2.12

对于所有$f \in L^2([0, 1])$，当$N \to \infty$时，$u^{(N)}$收敛到$u$，即(2.2)在$H_0^1([0, 1])$中的解。

证明 - 按定义，我们有

```
a(u^{(N)} - u, u^{(N)} - u) = \inf_{v \in V^{(N)}} a(u - v, u - v) \le a(\phi - u, \phi - u) \le K \|\phi' - u'\|_{L^2},
```

这可以被所有\(\phi \in V^{(N)}\)的\(\|\phi - u\|_{H_0^1}\)所主导。特别是，这对\(x \mapsto \phi(x) = \sum_{n=1}^N u_n e_n(x)\)成立，即\(V^{(N)}\)中其N个系数由\(u\)在基\(\{e_n, n \in \mathbb{N}\}\)中的傅里叶系数给出的元素。换句话说，\(\phi\)是\(u\)在\(V^{(N)}\)上的正交投影，对应于内积\(H_0^1\)，而不再是与形式\(a\)相关的乘积。我们可以推断\(\lim_{N \to \infty} a(u^{(N)} - u, u^{(N)} - u) = 0\)。关系式

```
\kappa \left\| \frac{d}{dx} u^{(N)} - \frac{d}{dx} u \right\|_{L^2}^2 \le a(u^{(N)} - u, u^{(N)} - u)
```

和

```
|u^{(N)}(x) - u(x)| = \left| \int_0^x \left( \frac{d}{dx} u^{(N)}(y) - \frac{d}{dx} u(y) \right) dy \right| \le \left\| \frac{d}{dx} u^{(N)} - \frac{d}{dx} u \right\|_{L^2}
```

使我们能够得出结论：\(u^{(N)}\)在\([0, 1]\)上一致收敛到\(u\)，并在\(H_0^1([0, 1])\)中收敛。（对于更高维度，我们只能使用此参数证明在\(H_0^1(\Omega)\)中的收敛。）请注意，收敛速度由\(u\)的N阶傅里叶展开的逼近控制。

一个特别适用于问题(2.2)的特例是取

```
e_n(x) = \sin(n\pi x).
```

为确保这些函数构成\(L^2([0, 1])\)的基，我们将\(L^2([0, 1])\)上的函数在\(]-1, 1[\)上按奇性扩展，然后在\(\mathbb{R}\)上按2周期性扩展。我们因此使用\(\{ \frac{1}{2} e^{in\pi x}, n \in \mathbb{Z} \}\)是\(L^2_\#(-1, 1]\)的希尔伯特基这一事实（参见[GOU 11, 第5.4节]）。奇函数\(f \in L^2_\#(-1, 1]\)的傅里叶展开实际上写作

```
f(t) = \sum_{n=0}^\infty f_n \sin(n\pi t), \quad f_n = 2 \int_0^1 f(x) \sin(n\pi x) dx.
```

我们在其他地方已经看到，这些函数\(e_n\)对应于算子\(-\frac{d^2}{dx^2}\)在\(H_0^1([0, 1])\)上的特征函数。这些评论促使我们寻找问题(2.2)的近似解，形式为三角多项式\(u^{(N)}(x) = \sum_{j=1}^N u_j \sin(j\pi x)\)。数值未知量\(\mathbb{U}^{(N)} = (u_1^{(N)}, ..., u_N^{(N)}) \in \mathbb{R}^N\)作为线性系统的解得到

```
\begin{cases} \mathbb{A}^{(N)} \mathbb{U}^{(N)} = \mathbb{S}^{(N)}, \\ \mathbb{A}_{j\ell}^{(N)} = 2\pi^2 j\ell \int_0^1 k(x) \cos(\pi j x) \cos(\pi \ell x) \, \mathrm{d}x, \quad j, \ell \in \{1, ..., N\}, \\ \mathbb{S}_j^{(N)} = 2 \int_0^1 \sin(\pi j x) f(x) \, \mathrm{d}x, \quad j \in \{1, ..., N\}. \end{cases} [2.32]
```

![](img/37e215dcb7e89ca3a6f4fef860ad1174_224_0.png)

图2.20. 示例1：均匀网格上FE-\(\mathbb{P}_3\)方法的\(L^\infty\)范数误差曲线（对数-对数尺度，斜率为3的直线）。此图的彩色版本，请参见www.iste.co.uk/goudon/mathmodel.zip

矩阵\(\mathbb{A}^{(N)}\)是对称的。我们验证它是正定的，因为对于任何向量\(\xi \in \mathbb{R}^N \setminus \{0\}\)，我们有

```
\begin{aligned} \mathbb{A}^{(N)}\xi \cdot \xi &= \sum_{j,\ell=1}^N 2\pi^2 j\ell \int_0^1 k(x) \cos(\pi j x) \cos(\pi \ell x) \xi_j \xi_\ell \, \mathrm{d}x \\ &= 2\pi^2 \int_0^1 k(x) \left( \sum_{j=1}^N j \cos(\pi j x) \xi_j \right)^2 \, \mathrm{d}x > 0, \end{aligned}
```





因为函数 \( x \mapsto j \cos(\pi j x) \) 在 \( L^2([0, 1]) \) 中构成一个线性无关族。上面提出的一般分析表明，收敛速度由以下控制

\(\int_0^1 \left| \frac{d}{dx} u(x) - \sum_{n=1}^N n \pi u_n \cos(n \pi x) \right|^2 dx.\)

换句话说，收敛速度取决于使用其傅里叶余弦级数对 \( u' \) 逼近的程度。我们知道，这种逼近的质量取决于 \( u' \) 的正则性：根据数据 \( f \) 和系数 \( k \) 的正则性，如果我们能证明解 \( u \) 是正则的（例如属于某个 \( k > 0 \) 的 \( C^k \) 类），那么逼近会更好。因此，这种方法似乎极具吸引力。然而，与其他逼近方法相比，在实践中，其效率受以下事实的影响：

- 矩阵 \(\mathbb{A}^{(N)}\) 通常是 "稠密的"：它很少有零元素\(^{10}\)，这与通过有限差分、有限体积或有限元离散化得到的矩阵不同，后者非常稀疏，并且具有非常特定的结构（三对角矩阵）。稀疏结构可以用于通过避免大量不必要的操作，从根本上提高求解底层系统的算法效率。在这里，我们无法从中获益。

- 计算矩阵 \(\mathbb{A}^{(N)}\) 和右端项的系数需要对积分求值。通常，这些积分无法精确计算，因此需要求助于积分逼近方法。因此，我们实际上并不求解 \(\mathbb{A}^{(N)} \mathbb{U}^{(N)} = \mathbb{S}^{(N)}\)，而是求解 \(\widehat{\mathbb{A}}^{(N)} \widehat{\mathbb{U}}^{(N)} = \widehat{\mathbb{S}}^{(N)}\)，其中 \(\widehat{\mathbb{A}}^{(N)}\) 和 \(\widehat{\mathbb{S}}^{(N)}\) 的系数是使用如下类型的公式获得的

\(\sum_{\lambda=1}^{\Lambda_h} 2\pi^2 j \ell \omega_\lambda k(\lambda h) \cos(\pi j \lambda h) \cos(\pi \ell \lambda h), \sum_{\lambda=1}^{\Lambda_h} 2\omega_\lambda \sin(\pi j \lambda h) f(\lambda h),\)

对于给定参数 \( h > 0 \)。然而，矩阵 \(\mathbb{A}^{(N)}\) 通常病态：由于对系数进行逼近而产生的误差，即使可能保持相对较小，也可能产生显著误差，使得 \(\mathbb{U}^{(N)}\) 与期望的解 \(\mathbb{U}^{(N)}\) 有显著差异。

10 除非我们能为算子 \(-\partial_x (k(x) \partial_x \cdot)\) 及其狄利克雷边界条件识别出由正交特征向量组成的特定基；在这种情况下，矩阵 \(\mathbb{A}^{(N)}\) 将是对角矩阵。

- 示例 1：正则数据。

```
k(x) = 2 + cos(5.3x),
```

```
f(x) = 100 * (ln(13/4) - ln(3 + (x - 1/2)^2)).
```

- 示例 2：不连续数据。

```
k(x) = 1_{0 \le x \le 1/2} + 4 * 1_{1/2 < x \le 1},
```

```
f(x) = 3 * 1_{1/8 < x \le 1/2} + 4 * 1_{1/2 < x \le 7/8}.
```

我们将使用谱方法获得的结果与使用非常精细网格进行的标准有限差分模拟进行比较（参见图 2.21–2.22 和 2.24–2.27）。对于示例 1，解保持非常正则，而对于示例 2，解的 \(C^1\) 正则性丢失。在正则情况下，边值问题的解用非常少的模式就能在定性上很好地再现；在不连续情况下，需要使用更多的模式。从图 2.24–2.27 可以看出，数据的傅里叶级数逼近在不连续点附近存在振荡和一些过冲/欠冲：（逼近明显超过数据的极端值）这被称为吉布斯现象。图 2.23 和 2.28 分别显示了相对于参考有限差分解的相对误差，以及随着模式数量变化而变化的相对误差。请注意，当解更正则时，最后这个量下降得较慢。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_226_0.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_226_1.png)

图 2.21. 示例 1：谱方法与有限差分方法（顶部）以及使用两个傅里叶模式对数据 f 的逼近（底部）。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_227_0.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_227_1.png)

图 2.22. 示例 1：谱方法与有限差分方法（顶部）以及使用六个傅里叶模式对数据 f 的逼近（底部）。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_227_2.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_227_3.png)

图 2.23. 示例 1：相对于有限差分数值解的相对误差（顶部）以及使用不同数量傅里叶模式产生的两个解之间的相对误差，斜率为 3 的直线（底部）。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_228_0.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_228_1.png)

图 2.24. 示例 2：谱方法与有限差分方法（顶部）以及使用四个傅里叶模式对数据 f 的逼近（底部）。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_228_2.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_228_3.png)

图 2.25. 示例 2：谱方法与有限差分方法（顶部）以及使用八个傅里叶模式对数据 f 的逼近（底部）。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_229_0.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_229_1.png)

图 2.26. 示例 2：谱方法与有限差分方法（顶部）以及使用 14 个傅里叶模式对数据 f 的逼近（底部）。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_229_2.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_229_3.png)

图 2.27. 示例 2：谱方法与有限差分方法（顶部）以及使用 26 个傅里叶模式对数据 f 的逼近（底部）。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_230_0.png)

## 2.7. 波森–玻尔兹曼方程；凸函数最小化，梯度下降算法

位于点 M 的点电荷 q 在点 A 处产生电势 q/|AM|。我们现在考虑一个电荷密度 \(x \mapsto \rho(x)\)，假设其支撑集在 \(B(0, R)\) 内。那么，点 A 处的电势由以下积分给出

\(\Phi(A) = \int_{B(0,R)} \frac{\rho(x)}{|AM(x)|} \, dx.\)

为简化起见，我们假设电荷分布具有球面对称性：\(\rho\) 仅依赖于 \(r = |OM|\)，其中 O 表示某个原点。为了通过变量代换来计算积分，我们注意到 AM = AO + OM，因此 \(|AM|^2 = |AO|^2 + |OM|^2 + 2AO \cdot OM = d^2 + r^2 - 2ra \cos(\theta)\)，在构造了参考系 \(O, e_1, e_2, e_3\) 后，使得 \(OA = ae_3\) 且

\(OM = r \cos(\theta)e_3 + r \sin(\theta) \cos(\psi)e_2 + r \sin(\theta) \sin(\psi).\)

因此，

\(\Phi(a) = \int_0^R \int_0^\pi \int_0^{2\pi} \frac{\rho(r)}{\sqrt{a^2 + r^2 - 2ar \cos(\theta)}} d\psi \sin(\theta) d\theta r^2 dr\)
\(= 2\pi \int_0^R \int_0^\pi r^2 \rho(r) \left( \int_0^\pi \frac{\sin(\theta) d\theta}{\sqrt{a^2 + r^2 - 2ar \cos(\theta)}} \right) dr\)
\(= 2\pi \int_0^R \frac{r^2 \rho(r)}{ar} \left. \frac{1}{a} \left( r^2 + a^2 - 2ar \cos(\theta) \right)^{1/2} \right|_{\theta=0}^{\theta=\pi} dr\)
\(= \frac{2\pi}{a} \int_0^R r \rho(r) \left( \sqrt{(r+a)^2} - \sqrt{(r-a)^2} \right) dr\)
\(= \frac{2\pi}{a} \int_0^R r \rho(r) (r+a - |r-a|) dr .\)

我们区分两种情况。如果 \(a > R\)，则得到 \(\Phi(a) = \frac{2\pi}{a} \int_0^R 2r^2 \rho(r) dr = q/a\)，其中 \(q = 4\pi \int_0^R r^2 \rho(r) dr = \int \rho(x) dx\)。如果 \(a < R\)（如果 \(R = +\infty\)，则适用于所有点），则得到

\(\Phi(a) = \frac{2\pi}{a} \int_0^a 2r^2 \rho(r) dr + \frac{2\pi}{a} \int_a^R 2ar \rho(r) dr .\)

在此情况下，我们注意到 \(\Phi\) 满足微分方程

\(\Phi''(a) + \frac{2}{a} \Phi'(a) = -4\pi \rho(a) .\)

我们可以利用 \(x \mapsto \frac{1}{|x|}\) 与以下算子在 \(\mathbb{R}^3\) 中的基本解成正比这一事实来推广计算

\(-\Delta = -(\partial_{x_1}^2 + \partial_{x_2}^2 + \partial_{x_3}^2)\)

（了解更广义推广的结果是件好事；参见附录 5。）这意味着

\(-\Delta \left( \frac{1}{|x|} \right) = C \delta(x = 0) ,\)

对于某个常数 \(C > 0\)，也就是说，对于所有函数 \(\varphi \in C_c^\infty(\mathbb{R}^3)\)，我们有

\(- \int \frac{1}{|x|} \Delta \varphi(x) dx = C \varphi(0) .\)





左侧项定义良好，因为 \( x \mapsto \frac{1}{|x|} \) 在 \( \mathbb{R}^3 \) 上局部可积（因为积分 \( \int_0^R \frac{r^2}{r} dr \) 对所有 \( 0 < R < \infty \) 都定义良好），并且可以按如下方式计算

\(\int \frac{1}{|x|} \Delta \varphi(x) \, dx = \lim_{\epsilon \to 0} \int_{|x| \ge \epsilon} \frac{1}{|x|} \Delta \varphi(x) \, dx\)
\(= \lim_{\epsilon \to 0} \left( \int_{|x| \ge \epsilon} \Delta \left( \frac{1}{|x|} \right) \varphi(x) \, dx \right.\)
\(\left. - \int_{|x|=\epsilon} \nabla \left( \frac{1}{|x|} \right) \cdot \nu(x) \varphi(x) \, d\sigma(x) - \int_{|x|=\epsilon} \frac{1}{|x|} \nabla \varphi(x) \cdot \nu(x) \, d\sigma(x) \right).\)

这里 \(\nu(x)\) 表示半径为 \(\epsilon\) 的球面在点 \(x\) 处的单位法向量，且指向域 \(\{|x| \ge \epsilon\}\) 的外侧，也就是说，\(\nu(x) = -\frac{x}{|x|}\)，而 \(d\sigma(x)\) 是该球面上的勒贝格测度，可以表示为 \(\epsilon^2 d\omega\) 的形式，其中 \(\omega = \frac{x}{|x|} \in \mathbb{S}^2\)。此外，对于径向函数 \(f(x) = f(|x|)\)，我们有 \(\Delta f(x) = ((\partial_r^2 + \frac{2}{r} \partial_r) f)(|x|)\)。特别是，对于 \(r \ge \epsilon > 0\)，我们注意到

\(\left( \partial_r^2 + \frac{2}{r} \partial_r \right) \frac{1}{r} = \frac{2}{r^3} + \frac{2}{r} \left( - \frac{1}{r^2} \right) = 0.\)

最后，我们有 \(\nabla (\frac{1}{|x|}) = - \frac{x}{|x|^3}\)。由此可得

\(\int \frac{1}{|x|} \Delta \varphi(x) \, dx = \lim_{\epsilon \to 0} \left( 0 - \epsilon^2 \int_{\mathbb{S}^2} \frac{1}{\epsilon^2} \varphi(\epsilon \omega) \, d\omega - \epsilon^2 \int_{\mathbb{S}^2} \frac{1}{\epsilon} \nabla \varphi(\epsilon \omega) \cdot \omega \, d\omega \right)\)
\(= - |\mathbb{S}^2| \varphi(0) = -4\pi \varphi(0).\)

因此，如果我们将由以下定义的电荷势 \(\Phi\) 与电荷密度 \(\rho\) 关联起来

\(\Phi(x) = \frac{1}{4\pi} \int \frac{\rho(y)}{|x-y|} \, dy\)

则 \(\Phi\) 满足

\(-\Delta \Phi = \rho.\)

在以下内容中，我们将假设电荷分布本身受势影响：玻尔兹曼分布 \(\rho(x) = e^{-\Phi(x)}\) 描述了电荷处于静电平衡状态的情况。因此，\(\Phi\) 是非线性问题的解

\(-\Delta \Phi = e^{-\Phi}.\)

我们在域 \(\Phi|_{\partial \Omega} = 0\) 上用狄利克雷边界条件来完善该问题。能量考虑使我们能够将此问题视为与最小化以下能量泛函相关：

\(\mathscr{J}(\Phi) = \int_{\Omega} \left( \frac{1}{2} |\nabla \Phi|^2 + e^{-\Phi} \right) \, dx.\)

我们将从离散角度研究这种方法。我们使用有限元离散化，其原则总结如下：

- 我们使用问题的变分公式：

\(\int_{\Omega} \nabla \Phi(x) \cdot \nabla \psi(x) \, dx = \int_{\Omega} e^{-\Phi(x)} \psi(x) \, dx,\)

该公式对所有试函数 \(\psi\) 都成立：

- 给定 \(\{\psi_1, \dots, \psi_{N_h}\}\)，所选有限元空间的基（例如，近似 \(\mathbb{P}_1\) 的“帽”函数），\(\Phi\) 由以下近似

\(\Phi^h(x) = \sum_{n=1}^{N_h} \Phi_n \psi_n(x).\)

我们令 \(A\) 表示与 \(-\Delta\) 的离散化对应的矩阵，也就是说，

\(A_{i,j} = \int_{\Omega} \nabla_x \psi_j(x) \nabla_x \psi_i(x) \, dx.\)

我们引入映射

\(\mathscr{E} : (\Phi_1, \dots, \Phi_{N_h}) \in \mathbb{R}^{N_h} \mapsto \left( \int_{\Omega} \exp \left( - \sum_{n=1}^{N_h} \Phi_n \psi_n(x) \right) \psi_k(x) \, dx, k \in \{1, \dots, N_h\} \right) \in \mathbb{R}^{N_h}.\)

泊松-玻尔兹曼方程采用离散形式

\(A \Phi = \mathscr{E}(\Phi).\)

能量准则使我们能够考虑泛函

\(\mathscr{I} : \Phi \in \mathbb{R}^{N_h} \longmapsto \mathscr{I}(\Phi) = \frac{1}{2} A\Phi \cdot \Phi + b(\Phi)\)

其中

\(b(\Phi) = \int_{\Omega} \exp \big( - \sum_{n=1}^{N_h} \Phi_n \psi_n(x) \big) dx.\)

### 提议 2.7

泛函 \(\mathscr{I}\) 是 \(C^2\) 的，并且存在一个 \(\alpha > 0\)，使得 \(\mathscr{I}\) 在 \(\mathbb{R}^{N_h}\) 上是 \(\alpha-\)凸的。它有一个唯一的最小化子 \(\Phi^*\)，满足 \(A\Phi^* = \mathscr{E}(\Phi^*)\)。

### 证明

首先假设 \(\mathscr{I}\) 是 \(\alpha-\)凸的，也就是说，对于所有 \(\Phi, \Psi \in \mathbb{R}^{N_h}\)，我们有

\(\mathscr{I}(\Phi) \ge \mathscr{I}(\Psi) + \nabla \mathscr{I}(\Psi) \cdot (\Phi - \Psi) + \alpha ||\Phi - \Psi||^2,\)

并首先证明 \(\mathscr{I}\) 有一个唯一的最小化子。令 \((\Phi^{(n)})_{n \in \mathbb{N}}\) 为一个极小化序列，也就是说，满足 \(\lim_{n \to +\infty} \mathscr{I}(\Phi^{(n)}) = \inf \{ \mathscr{I}(\Psi), \Psi \in \mathbb{R}^{N_h} \}\)。特别是，我们有

\(\mathscr{I}(\Phi^{(n)}) \ge \mathscr{I}(\Phi^{(0)}) + \nabla \mathscr{I}(\Phi^{(0)}) \cdot (\Phi^{(n)} - \Phi^{(0)}) + \alpha ||\Phi^{(n)} - \Phi^{(0)}||^2\)
\(\ge \mathscr{I}(\Phi^{(0)}) + ||\Phi^{(n)} - \Phi^{(0)}|| (\alpha ||\Phi^{(n)} - \Phi^{(0)}|| - ||\nabla \mathscr{I}(\Phi^{(0)})||).\)

由于左侧项有界，通过反证法可知序列 \((\Phi^{(n)})_{n \in \mathbb{N}}\) 是有界的。根据博尔查诺-魏尔斯特拉斯定理，我们可以提取一个收敛的子序列 \((\Phi^{(n_k)})_{k \in \mathbb{N}}\)：\(\lim_{k \to +\infty} \Phi^{(n_k)} = \Phi^*\)。然后，根据连续性，我们得到 \(\lim_{n \to +\infty} \mathscr{I}(\Phi^{(n)}) = \mathscr{I}(\Phi^*) = \inf \{ \mathscr{I}(\Psi), \Psi \in \mathbb{R}^{N_h} \}\)。这证明了最小化子的存在性。注意我们也有

\(\nabla \mathscr{I}(\Phi^*) = 0.\)

确实，对于所有 \(t > 0\) 和所有 \(\eta \in \mathbb{R}^{N_h}\)，我们有 \(\mathscr{I}(\Phi^* + t\eta) \ge \mathscr{I}(\Phi^*)\)。由此可知 \(\frac{\mathscr{I}(\Phi^* + t\eta) - \mathscr{I}(\Phi^*)}{t} \ge 0\)。令 \(t\) 趋于 0，我们可以看到对于所有 \(\eta \in \mathbb{R}^{N_h}\)，\(\nabla \mathscr{I}(\Phi^*) \cdot \eta \ge 0\)。这个不等式对所有 \(\eta \in \mathbb{R}^{N_h}\) 的 \(\eta\) 和 \(-\eta\) 都成立，从而推出 \(\nabla \mathscr{I}(\Phi^*) = 0\)。最后，如果我们假设 \(\Phi^*\) 和 \(\Psi\) 都是最小化子，那么我们得到

\(\mathscr{I}(\Psi) \ge \mathscr{I}(\Phi^*) + \nabla \mathscr{I}(\Phi^*) \cdot (\Psi - \Phi^*) + \alpha ||\Psi - \Phi^*||^2 = \mathscr{I}(\Phi^*) + \alpha ||\Psi - \Phi^*||^2.\) 现在，\(\mathscr{J}(\Psi) = \mathscr{J}(\Phi^*)\)，这意味着 \(\|\Phi^* - \Psi\| = 0\)：因此最小化子是唯一的。

为了证明 \(\mathscr{J}\) 是 \(\alpha\)-凸的，我们首先计算其梯度

\(\nabla \mathscr{J}(\Phi) \cdot \eta = A\Phi \cdot \eta - \sum_{k=1}^{N_h} \int_{\Omega} \exp \left( - \sum_{n=1}^{N_h} \Phi_n \psi_n(x) \right) \psi_k(x) \eta_k \, \mathrm{d}x,\)

然后计算其黑塞矩阵

\(D^2 \mathscr{J}(\Phi) \eta^{(1)} \cdot \eta^{(2)} = A\eta^{(1)} \cdot \eta^{(2)}\)
\(+ \sum_{k,l=1}^{N_h} \int_{\Omega} \exp \left( - \sum_{n=1}^{N_h} \Phi_n \psi_n(x) \right) \psi_k(x) \eta_k^{(1)} \psi_l(x) \eta_l^{(2)} \, \mathrm{d}x.\)

由此可得

\(D^2 \mathscr{J}(\Phi) \eta \cdot \eta = A\eta \cdot \eta + \int_{\Omega} \exp \left( - \sum_{n=1}^{N_h} \Phi_n \psi_n(x) \right) \left( \sum_{k=1}^{N_h} \psi_k(x) \eta_k \right)^2 \, \mathrm{d}x \ge A\eta \cdot \eta.\)

矩阵 \(A\) 是正定的；因此泛函 \(\mathscr{J}\) 是 \(\alpha\)-凸的，其中 \(\alpha\) 等于 \(A\) 的最小特征值。

最后，我们注意到根据上述公式，条件 \(\nabla \mathscr{J}(\Phi^*) = 0\) 导致

\((A\Phi^* - b(\Phi^*)) \cdot \eta = 0.\)

这些观察促使我们寻找使用“下降算法”的解：这是一种迭代方法，在每一步中，我们沿着最陡下降方向，即梯度方向。梯度算法如下进行。令 \(\Phi^{(0)} \in \mathbb{R}^{N_h}\) 和 \(\rho > 0\) 固定。我们构造序列

\(\Phi^{(m+1)} = \Phi^{(m)} - \rho \nabla \mathscr{J}(\Phi^{(m)}).\) [2.33]

### 定理 2.13

设 \(\mathscr{J}\) 为一个 \(C^2\)、\(\alpha\)-凸泛函，使得 \(\nabla \mathscr{J}\) 是 \(L\)-利普希茨的。那么，对于所有 \(0 < \rho < 2\alpha/L\)，由 [2.33] 定义的序列 \((\Phi^{(m)})_{m \in \mathbb{N}}\) 收敛于 \(\Phi^*\)；即 \(\mathscr{J}\) 在 \(\mathbb{R}^{N_h}\) 上的唯一最小化子。

### 证明

回顾 \(\nabla \mathscr{J}(\Phi^*) = 0\)，因为 \(\Phi^*\) 是一个最小化子。我们写 \(\delta^{(m)} = \Phi^{(m)} - \Phi^*\)。因此我们有 \(\delta^{(m+1)} = \delta^{(m)} - \rho(\nabla \mathscr{J}(\Phi^{(m)}) - \nabla \mathscr{J}(\Phi^*)).\) 现在，



$\mathscr{J}$ 是 $\alpha$-凸的，这意味着对于所有 $a, b \in \mathbb{R}^{N_h}$，有 $(\nabla \mathscr{J}(a) - \nabla \mathscr{J}(b)) \cdot (a - b) \ge \alpha |a - b|^2$。由此可得
$|\delta^{(m+1)}|^2 = |\delta^{(m)} - \rho(\nabla \mathscr{J}(\Phi^{(m)}) - \nabla \mathscr{J}(\Phi^*))|^2$
\(\le |\delta^{(m)}|^2 + \rho^2 |\nabla \mathscr{J}(\Phi^{(m)}) - \nabla \mathscr{J}(\Phi^*)|^2\)
\(-2\rho(\nabla \mathscr{J}(\Phi^{(m)}) - \nabla \mathscr{J}(\Phi^*)) \cdot \delta^{(m)}\)
\(\le |\delta^{(m)}|^2 (1 - 2\alpha\rho + L\rho^2).\)

条件 $0 < \rho < 2\alpha/L$ 确保 $0 < (1 - 2\alpha\rho + L\rho^2) < 1$，从而我们得出 $\lim_{m \to \infty} |\delta^{(m)}| = 0$.

![](img/37e215dcb7e89ca3a6f4fef860ad1174_236_0.png)

## Figure 2.29. 不同空间步长下的 Boltzmann–Poisson 问题数值解

图 2.29 展示了使用该算法（采用 $\mathbb{P}_1$ 方法）在不同空间步长下得到的数值解。在实际中，该算法相当微妙：如果下降步长 $\rho$ 过大，方法将不收敛并产生离群结果。此外，正如收敛分析和拉普拉斯矩阵的谱性质所示，当网格更精细时，下降步长必须变得更小。这一困难也与底层线性系统的条件数有关。因此，需要进行非常多的迭代，且不能被一个与期望解不同状态保持接近的解所误导。因此，该方法的效率也强烈依赖于初始猜测的选择。

## 2.8. Neumann 边界条件：优化视角

对于问题

\(-\frac{d}{dx} \left( k(x) \frac{d}{dx} u(x) \right) = f(x) \quad \text{for } x \in ]0, 1[,\)

\(\frac{d}{dx} u(0) = 0 = \frac{d}{dx} u(1),\)

[2.34]

我们此前提出以下意见：

- 若存在一个解，记为 \(u_0\)，则它不是唯一的，因为对于所有 \(c \in \mathbb{R}\)，\(x \mapsto u_0(x) + c\) 也是解；
- 对方程积分可知，数据必须满足 \(\int_0^1 f(x) \, dx = 0\)，方程才有意义；
- 这些困难也扩展到了离散层面，参见注 2.3：常数系数 $k$ 对应的有限差矩阵写为

\(\mathbb{A}^{\text{Neumann}} = \frac{k}{h^2} \left( \begin{array}{ccccc} -1 & 1 & 0 & \cdots & 0 \\ 1 & -2 & & & \\ 0 & & \ddots & & \\ & & & -2 & 1 \\ 0 & \cdots & 0 & 1 & -1 \end{array} \right) \in \mathcal{M}_N.\)

需要注意的是 $\text{Ker}(\mathbb{A}^{\text{Neumann}}) = \text{Span}(1, 1, ..., 1)$。

下述陈述使上述观察更加精确。

### LEMMA 2.9. 矩阵 \(\mathbb{A}^{\text{Neumann}}\) 在 \([\text{Span}(1, 1, ..., 1)]^\perp\) 上是强 coercive 的，且存在常数 \(\alpha > 0\)，使得对于所有 \(x \in \mathbb{R}^N\)，有

\(\mathbb{A}^{\text{Neumann}} x \cdot x \ge \alpha |x - (x)e|^2\)

其中 \( e = (1, 1, ..., 1) \) 且 \( \langle x \rangle = \frac{1}{N} \sum_{i=1}^N x_i = \frac{x \cdot e}{e \cdot e} \)。

证明. 我们已知 \(\mathbb{A}^{\text{Neumann}} e = 0$。注意

\(\begin{aligned} \mathbb{A}^{\text{Neumann}} x \cdot x &= \frac{k}{h^2} \left( \sum_{i=2}^{N-1} (x_{i+1} - x_i) x_i + (x_2 - x_1) x_1 \right. \\ &\left. - \sum_{i=2}^{N-1} (x_i - x_{i-1}) x_i - (x_N - x_{N-1}) x_N \right) \\ &= \frac{k}{h^2} \left( \sum_{i=1}^{N-1} (x_{i+1} - x_i) x_i - \sum_{i=1}^{N-1} (x_{i+1} - x_i) x_{i+1} \right) \\ &= \frac{k}{h^2} \sum_{i=1}^{N-1} (x_{i+1} - x_i)^2 \ge 0. \end{aligned}\)

此外，当 \(x\) 与 \(e\) 共线时，该量为零。函数 \(y \mapsto \mathbb{A}^{\text{Neumann}} y \cdot y\) 在紧集 \(\{|y| = 1\} \cap \text{Span}(e)^\perp\) 上是连续且严格正的。因此，在该定义域上它由一个严格正的常数 \(\alpha\) 下界有界。由此可知，对于所有 \(y \in \mathbb{R}^N$ 且 \(y \cdot e = 0\)，有 \(\mathbb{A}^{\text{Neumann}} y \cdot y \ge \alpha |y|^2\)。最后，我们通过以下关系得出结论：

\(\begin{aligned} \mathbb{A}^{\text{Neumann}} x \cdot x &= \mathbb{A}^{\text{Neumann}} (x - (x \cdot e) e) \cdot x \\ &= \mathbb{A}^{\text{Neumann}} (x - (x \cdot e) e) \cdot (x - (x \cdot e) e) + 0 \ge \alpha |x - (x \cdot e) e|^2 \end{aligned}\)

因为 \(\mathbb{A}^{\text{Neumann}}\) 是对称的，所以 \(\mathbb{A}^{\text{Neumann}} (x - (x \cdot e) e) \cdot e = 0$ 且 \(x - (x \cdot e) e\) 与 \(e\) 正交。

如前所述，周期边界条件下也会出现同样的困难。恢复唯一性的一种方法是对解施加额外约束，例如寻找零平均值的解（也就是说，在周期背景下，第一个傅里叶模为零）。我们将从严格离散的角度研究这一问题（推广到连续框架依赖相同论证，但使用更精细的函数框架）。我们将问题重新解释为带约束的最小化问题

\(\text{(P)} \quad \left\{ \begin{aligned} \text{Minimizing } y \in \mathbb{R}^N \mapsto \mathscr{J}(y) = \frac{1}{2} \mathbb{A} y \cdot y - b \cdot y \\ \text{on the set } \mathscr{C} = \{ y \in \mathbb{R}^N, y \cdot e = 0 \}, \end{aligned} \right.\)

其中 \(e\) 表示向量 \((1, ..., 1)\)。

### THEOREM 2.14. 问题 (P) 至少有一个解。

证明. 集合 $\mathscr{C}$ 是 $\mathbb{R}^N$ 的一个凸、闭且非空子集。泛函 $\mathscr{J}$ 在 $\mathbb{R}^N$ 上是连续且凸的，因此在 $\mathscr{C}$ 上也是如此。我们将证明它在 $\mathscr{C}$ 上是强 coercive 的：如果 $(y_n)_{n \in \mathbb{N}}$ 是 $\mathscr{C}$ 中元素的一个序列，且 $\lim_{n \to \infty} \|y_n\| = \infty$，则 $\lim_{n \to \infty} \mathscr{J}(y_n) = \infty$。若此命题不成立，我们可以找到一个子序列（继续记为 $(y_n)_{n \in \mathbb{N}}$），使得 $(\mathscr{J}(y_n))_{n \in \mathbb{N}}$ 有一个有限极限。我们可以写 $\bar{y}_n = y_n / \|y_n\|$。由于该序列有界，可能以提取子序列为代价，我们可以假设它有一个极限 $\bar{y}$。特别是，我们有 $\bar{y} \in \mathscr{C}$ 且

\(\frac{\mathscr{J}(y_n)}{\|y_n\|^2} = \frac{1}{2} \mathbb{A}\bar{y}_n \cdot \bar{y}_n - \frac{b \cdot y_n}{\|y_n\|} \xrightarrow[n \to \infty]{} 0 = \frac{1}{2} \mathbb{A}\bar{y} \cdot \bar{y}.\)

这意味着 $\mathbb{A}\bar{y} = 0$，其中 $\bar{y}$ 的范数为 1 且正交于 $\text{Span}(e) = \text{Ker}(\mathbb{A})$，这产生了矛盾。

令 $(x_n)_{n \in \mathbb{N}}$ 为一个极小化序列：$x_n \in \mathscr{C}$ 且 $\lim_{n \to \infty} \mathscr{J}(x_n) = \inf_{y \in \mathscr{C}} \mathscr{J}(y)$。由于 $\mathscr{J}$ 是强 coercive 的，该序列有界，我们可以假设它有一个极限 $x$。由连续性可得 $x \in \mathscr{C}$ 且 $\mathscr{J}(x) = \inf_{y \in \mathscr{C}} \mathscr{J}(y)$。$\square$

我们现在应用受约束优化定理，该定理保证存在 $\lambda \in \mathbb{R}$，即与约束相关的拉格朗日乘数，使得 $\nabla \mathscr{J}(x) + \lambda e = 0$；换句话说，乘数对 $(x, \lambda)$ 满足系统

\(\begin{pmatrix} \mathbb{A} & e \\ e^{\text{T}} & 0 \end{pmatrix} \begin{pmatrix} x \\ \lambda \end{pmatrix} = \begin{pmatrix} b \\ 0 \end{pmatrix}.\) [2.35]

我们面对的是一个大小为 $(N+1) \times (N+1)$ 的线性系统，它保持对称性$^{11}$。

### THEOREM 2.15. 问题 [2.35] 有唯一解。

证明. 只需证明相关矩阵是单射的，也就是说，(2.35) 在 $b = 0$ 时的解为 $x = 0, \lambda = 0$。确实，如果 $(x, \lambda)$ 满足该方程，则 $\mathbb{A}x + \lambda e = 0$：$\mathbb{A}x \cdot x = 0$。这意味着 $x = \alpha e$，对某个 $\alpha \in \mathbb{R}$。然而，$x \cdot e = 0$ 变为 $\alpha e \cdot e = 0$，这意味着 $\alpha = 0$，因此 $x = 0$，进而 $\mathbb{A}x + \lambda e = \lambda e = 0$ 得出 $\lambda = 0$。

我们注意到在 [2.35] 中，右端项 $b$ 不需要满足兼容性条件。事实上，我们在乘数 $\lambda$ 中发现：如果 $(x, \lambda)$ 是 (2.35) 的解，则有 $\mathbb{A}x + e \cdot \lambda e = b = e$。然而，由于 $\mathbb{A}$ 是对称的，$\mathbb{A}e \cdot e = x \cdot \mathbb{A}e = 0$



这意味着 \(\lambda = \frac{b+e}{e \cdot e}\) 且 \(Ax = b - \frac{b \cdot e}{e \cdot e} e\)：该等式右边与 \(e\) 正交。

图 2.30 显示了使用此方法求解以下问题的结果

\(-\frac{d^2}{dx^2}u = e^x - \int_0^1 e^y dy, \quad \frac{d}{dx}u(0) = \frac{d}{dx}u(1) = 0.\)

解为

\(u_{exact}(x) = (e-1)\frac{x^2}{2} + x - e^x + \left(\frac{5}{6}(e-1) - \frac{1}{2}\right).\)

我们发现只有 1 阶精度。要达到 2 阶，有必要在一定程度上修改算法。一方面，我们修改了边界项的处理方式，参见注 2.3。另一方面，此讨论依赖于通过矩形法对 [0, 1] 上积分的近似，因此仅为 1 阶。有必要将乘以 \(e\) 的操作替换为对应于梯形法近似的运算（参见附录 2）。这些处理使我们能够实现 2 阶近似（参见图 2.31）。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_240_0.png)

**图 2.30.** 诺伊曼问题模拟：1 阶方法

## 2.9. 绳索上的电荷分布

我们考虑一根两端固定的紧绳。在静止状态下，绳索处于水平位置，但若向其施加电荷，它会发生变形。若绳索上的张力过大，该电荷可能导致其在固定点处断裂。因此，我们探讨如何最佳地分布电荷，以使张力的影响最小。将要讨论的模型可视为多种工程和材料力学问题的简化版本。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_241_0.png)

**图 2.31.** 诺伊曼问题模拟：2 阶方法。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

绳索被描述为一维介质，对于每个横坐标 \(x \in [0, 1]\)，我们关联相对于平衡位置的位移 \(u(x) \in \mathbb{R}\)。由于绳索两端固定，故有 \(u(0) = 0 = u(1)\)。电荷由单位长度密度 \(x \mapsto f(x)\) 表示。绳索的力学性质由刚度系数 \(x \mapsto k(x) > 0\) 描述，该系数可以是变量（我们将看到这些变化在最优电荷分布中所起的作用）。我们考虑点 \(x\) 和 \(x + dx\) 之间的绳索元素。该元素在静止时的长度仅为 \(dx\)。一旦带电，根据勾股定理（参见图 2.32），该元素的长度接近

\(\sqrt{(u(x+dx)-u(x))^2 + (x+dx-x)^2}\)。与绳索伸长对应的能量与长度增加量成正比：

\(\mathcal{E} = k(x) \left( \sqrt{(u(x+dx)-u(x))^2 + dx^2} - dx \right)\)。

我们假设函数 \(x \mapsto u(x)\) 足够规则，可以使用展开式 \(u(x+dx) - u(x) = \frac{\partial}{\partial x} u(x) dx + dx \epsilon(dx)\)，其中 \(\lim_{h \to 0} \epsilon(h) = 0\)。于是，我们有

\(\mathcal{E} = k(x) \left( \sqrt{\left( \frac{\partial}{\partial x} u(x) + \epsilon(dx) \right)^2 dx^2 + dx^2} - dx \right)\)，

由于我们考虑的是无穷小元素 \(0 < dx \ll 1\)，可以用近似表达式替换 \(\mathcal{E}\)

\(\widetilde{\mathcal{E}} = k(x) \left( \sqrt{\left( \frac{\partial}{\partial x} u(x) \right)^2 + 1} - 1 \right) dx\)。

此外，势能是外力在该位移上所做功的相反数，其表达式为

\(-f(x)u(x) dx\)。

注意，由于 \(f\) 是单位长度的力密度，该量具有“力\(\times\)长度”乘积的量纲，即质量 \(\times \frac{\text{长度}}{\text{时间}^2}\)，这正是能量的量纲。总能量通过对所有无穷小元素求和得到，因此我们写出

\(\mathcal{E}_{\text{Tot}}(u) = \int_0^1 \left\{ k(x) \left( \sqrt{\left( \frac{\partial}{\partial x} u(x) \right)^2 + 1} - 1 \right) - f(x)u(x) \right\} dx\)。

接下来，通过假设位移 \(u\) 及其导数很小，进一步简化表达式。我们采用展开式 \(\sqrt{1+y} = 1 + \frac{1}{2}y + \eta y(y)\)，其中 \(\lim_{y \to 0} \eta(y) = 0\)。最后，在此背景下，我们关注泛函

\(\widetilde{\mathcal{E}}_{\text{Tot}}(u) = \frac{1}{2} \int_0^1 k(x) \left( \frac{\partial}{\partial x} u(x) \right)^2 dx - \int_0^1 f(x)u(x) dx\)。

在电荷 \(f\) 作用下绳索的平衡位置定义为函数 \(x \mapsto u(x)\)，该函数满足边界条件 \(u(0) = 0\) 和 \(u(1) = 0\)，并使 \(\widetilde{\mathcal{E}}_{\text{Tot}}\) 最小。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_243_0.png)

**图 2.32.** 绳索伸长

我们假设数据 $f$ 是连续函数，或 $L^2([0, 1])$ 的一个元素。我们注意到 $\mathscr{E}_{\text{Tot}}(u)$ 对所有 $u \in H_0^1([0, 1])$ 均有定义，这是一个考虑狄利克雷条件的函数空间。更准确地说，我们可以重写

$\mathscr{E}_{\text{Tot}}(u) = \frac{1}{2} a(u, u) - \ell(u)$

其中 $a$ 是在 $H_0^1([0, 1]) \times H_0^1([0, 1])$ 上定义的对称双线性形式，由

$a(u, v) = \int_0^1 k(x) \frac{\partial}{\partial x} u(x) \frac{\partial}{\partial x} v(x) \, \mathrm{d}x$

给出，而 $\ell$ 是在 $H_0^1([0, 1])$ 上定义的线性形式，由

$\ell(u) = \int_0^1 f(x) u(x) \, \mathrm{d}x\)。

命题 2.8.– 函数 $u$ 在 $H_0^1([0, 1])$ 上使 $\mathscr{E}_{\text{Tot}}$ 最小化，当且仅当

\(\text{对所有 } v \in H_0^1([0, 1])，\text{ 有 } a(u, v) = \ell(v).\) [2.36]

证明.– 首先假设 $u$ 使 $\mathscr{E}_{\text{Tot}}$ 最小化。那么，对所有 $h \in H_0^1([0, 1])$ 和所有 $t > 0$，有

\(\mathscr{E}_{\text{Tot}}(u + th) \ge \mathscr{E}_{\text{Tot}}(u).\)

现在，通过展开 $a(u+th)$ 并利用 $a(u, h) = a(h, u)$ 这一事实，我们观察到

\(\mathscr{E}_{\text{Tot}}(u+th) = \mathscr{E}_{\text{Tot}}(u) + t(a(u,h) - \ell(h)) + \frac{t^2}{2}a(h,h).\)

由于 \(\mathscr{E}_{\text{Tot}}(u+th) \ge \mathscr{E}_{\text{Tot}}(u)\)，可得

\(t(a(u,h) - \ell(h)) + \frac{t^2}{2}a(h,h) \ge 0.\)

两边除以 $t > 0$ 并令 $t$ 趋于 $0$，得到 $a(u, h) - \ell(h) \ge 0$。由于该关系对所有 $h \in H_0^1([0, 1])$ 成立，我们可以对 $H_0^1([0, 1])$ 的所有元素 $v$ 分别取 $h = v$ 和 $h = -v$；由此得出 $u$ 满足 (2.36)。

反之，若 $u$ 满足 [2.36]，则得到

\(\mathscr{E}_{\text{Tot}}(u+v) = \mathscr{E}_{\text{Tot}}(u) + \underbrace{a(u,v) - \ell(v)}_{=0} + \underbrace{\frac{1}{2}a(v,v)}_{\ge 0} \ge \mathscr{E}_{\text{Tot}}(u).\)

双线性形式 $a$ 在 $H_0^1([0, 1]) \times H_0^1([0, 1])$ 上是连续的，因为柯西-施瓦茨不等式使得可以估算 \(|a(u,v)| \le \|u\|_\infty \|\partial_x u\|_{L^2} \|\partial_x v\|_{L^2}\)。此外，令 \(\kappa = \min_{x \in [0,1]} k(x) > 0\)，可得 \(a(u,u) \ge \kappa \|\partial_x u\|_{L^2}^2\)。根据庞加莱不等式，\(u \mapsto \|\partial_x u\|_{L^2}^2\) 在 \(H_0^1([0, 1])\) 上定义了一个范数，该范数与 \(H^1\) 上的通常范数等价；因此形式 $a$ 是强制的。拉克斯-米尔格拉姆定理保证了 (2.36) 在 \(u \in H_0^1([0, 1])\) 上存在唯一解，因此它是最小化问题的解。我们得出结论，(2.36) 正是边值问题

\(-\frac{\partial}{\partial x}(k(x)\frac{\partial}{\partial x}u(x)) = f(x) \quad \text{for } 0 < x < 1, \quad u(0) = u(1) = 0.\) [2.37]

的变分式。

因此，对于每个数据 $f$，都对应一个 \(\mathscr{E}_{\text{Tot}}\) 的最小化器 $u$，即 (2.37) 的解。利用该解，我们关联一个由端点 $x = 0$ 和 $x = 1$ 处的法向导数定义的断裂能。更准确地说，我们写出

\(R = \frac{1}{2}(k(0)\frac{\partial}{\partial x}u(0))^2 + \frac{1}{2}(k(1)\frac{\partial}{\partial x}u(1))^2.\)

该量取决于施加的力 $f$。我们将关注具有特定形式（由作用点表征）的力，然后寻找使断裂能最小化的最优位置。





我们定义施加的力如下：给定一个函数 \( p : \mathbb{R} \to [0, \infty[ \)，在 \( [-\ell, +\ell[ \) 上具有紧支撑，其中 \( 0 < \ell < 1/2 \)，我们固定 \( a \in ]\ell, 1 - \ell[ \) 并写出

\( f(x) = -p(x - a) \le 0. \)

符号表示力的方向是“向下”，因此我们预期会找到一个负解 \( u \)。点 \( a \) 代表荷载的“中心”。因此，对于每个 \( a \) 的值，我们可以将其与 [2.37] 的对应解关联起来，记为 \( x \mapsto u^{(a)}(x) \)，以及断裂能

\( R(a) = \frac{1}{2} \left( k(0) \frac{\partial}{\partial x} u^{(a)}(0) \right)^2 + \frac{1}{2} \left( k(1) \frac{\partial}{\partial x} u^{(a)}(1) \right)^2 . \)

问题因此在于找到使 \( a \mapsto R(a) \) 最小化的 \( a \) 值。让我们先从研究 *同质* 绳的简单情况开始，其中刚度系数 \( k(x) = k > 0 \) 是常数。在这种情况下，我们可以显式地计算 \( R \) 作为 \( a \) 的函数。确实，将 [2.37] 乘以 \( x \) 并积分，我们得到

\(\begin{aligned} -k \frac{\partial}{\partial x} u^{(a)}(1) &= - \int_0^1 p(x-a) x \, dx = - \int_{-\infty}^{+\infty} p(x-a) x \, dx \\ &= - \int_{-\infty}^{+\infty} p(x-a) (x-a) \, dx + a \int_{-\infty}^{+\infty} p(x-a) \, dx \\ &= - \int_{-\infty}^{+\infty} p(y) y \, dy + a \int_{-\infty}^{+\infty} p(y) \, dy \end{aligned}\)

这里我们利用了 \( p \) 具有紧支撑的事实来扩展积分域。我们将此关系记为 \( \frac{k}{D} \frac{\partial}{\partial x} u^{(a)}(1) = (yp) - a(p) \)，因此这揭示了 \( \frac{k}{D} \frac{\partial}{\partial x} u^{(a)}(1) \) 作为 \( a \) 的仿射函数。同样，通过将 [2.37] 乘以 \( (1-x) \)，我们得到表达式

\( k \frac{\partial}{\partial x} u^{(a)}(0) = (yp) + (1-a)(p). \)

因此，

\( R(a) = \frac{1}{2} \left( ((yp) - a(p))^2 + ((yp) + (1-a)(p))^2 \right) \)

是 \( a \) 的二次函数，其最小值易于确定。在一般情况下，我们不再有这种简单的公式。我们也没有显式公式，甚至不清楚经典优化结果是否可以应用。

尽管如此，我们将实现极值确定算法，专注于问题的离散版本。我们引入数值未知数 \(U^{(a)} = (u_1^{(a)}, ..., u_N^{(a)}) \in \mathbb{R}^N\)，这是一个向量，其坐标旨在近似 \(u^{(a)}\) 在均匀网格（步长为 \(h\)）的点 \(ih, i \in \{1, ..., N\}\) 处的取值：

\(x_0 = 0 < x_1 = h < ... < x_i = ih < ... < x_N = Nh < x_{N+1} = (N+1)h = 1\)

（注意 \(N\) 与 \(h = 1/(N + 1)\) 之间的关系）。该量定义为线性系统的解

\(\frac{1}{h} \left( -k_{i+1/2} \frac{u_{i+1}^{(a)} - u_i^{(a)}}{h} - k_{i-1/2} \frac{u_i^{(a)} - u_{i-1}^{(a)}}{h} \right) = -p(ih - a)\)

对于 \(i \in \{1, ..., N\}\)，采用约定 \(u_0^{(a)} = 0 = u_{N+1}^{(a)}\) 和 \(k_{i+1/2} = k(h(i + 1/2))\)。在矩阵形式中，我们有 \(MU^{(a)} = F^{(a)}\)，其中 \(F_i^{(a)} = -p(ih - a)\)，且 \(M\) 是对称矩阵，其系数由以下给出

\(M_{ii} = \frac{k_{i+1/2} + k_{i-1/2}}{h^2}, \quad M_{i,i+1} = -\frac{k_{i+1/2}}{h^2},\)

并且当 \(|i - j| > 1\) 时 \(M_{ij} = 0\)。注意

\(MU \cdot U = \sum_{i=1}^N \frac{k_{i+1/2}}{h^2} (U_{i+1} - U_i)^2,\)

这证明 \(M\) 确实是可逆的。我们将离散未知数 \(U^{(a)}\) 与断裂能关联起来

\(R_h(a) = \frac{1}{2} \left( k_{1/2} \frac{u_1^{(a)} - u_0^{(a)}}{h} \right)^2 + \frac{1}{2} \left( k_{N+1/2} \frac{u_{N+1}^{(a)} - u_N^{(a)}}{h} \right)^2\)
\(= \frac{1}{2} \left( k_{1/2} \frac{u_1^{(a)}}{h} \right)^2 + \frac{1}{2} \left( k_{N+1/2} \frac{u_N^{(a)}}{h} \right)^2\)

考虑边界条件。我们将寻求使用梯度算法来数值确定最优位置（尽管在这种情况下，保证收敛的条件是否满足也远非清楚）。因此我们构造序列

\(a_{n+1} = a_n - \rho R'_h(a_n)\)

其中 \(\rho > 0\) 是待定参数。为了表达断裂能 \(R_h\) 的导数，我们引入向量 \(V^{(a)} = \frac{d}{da} U^{(a)}\)，链式法则给出

\(R'_h(a) = k_{1/2} v_1^{(a)} v_1^{(a)} + k_{N+1/2} v_N^{(a)} v_N^{(a)}.\) [2.38]

为了实施算法，有必要计算向量 \(V^{(a)}\)。为此，我们对关系 \(MU^{(a)} = F^{(a)}\) 求导，以得到 \(V^{(a)}\) 作为线性系统 \(MV^{(a)} = G^{(a)}\) 的解，其中 \(G^{(a)}\) 的坐标为 \(p'(x - a)\)（现在假设 \(p\) 是 \(C^1\)）。

我们在刚度系数由以下给出的情况下进行模拟

\(k(x) = 1 + 0.8 \sin(10x) \cos(5x),\)

该函数的图像见图 2.33。施加的力由以下函数给出

\(p(x) = 20 \exp \left( -(20x)^2 \right).\)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_247_0.png)

图 2.33. 刚度系数 \(k\) 的图像：作为位置的函数

它没有紧支撑，但仅在受限域上具有显著的正值（参见各图）。我们为参数 \(a\) 的若干值计算解 \(u_h^{(a)}\)，这些值在 0.1 和 0.9 之间选取，使用 \(2N\) 个点的均匀网格。图 2.34 显示了断裂能 \(R_h(a)\) 作为荷载位置 \(a\) 的函数的演变。我们还展示了导数 \(\frac{d}{da} R_h(a)\)，它使用公式 (2.38) 或离散导数 \(\frac{R_h(a_{i+1}) - R_h(a_i)}{a_{i+1} - a_i}\) 计算以供比较。我们观察到，当 \(a\) 约为 0.66 时，该导数为零。图 2.36 显示了由梯度算法确定的最优位置，其中 \(\rho = 0.04\)。当相对误差 \(\frac{|E(a_{i+1}) - E(a_i)|}{E(a_{i+1})}\) 小于 \(10^{-5}\) 时，我们停止算法。因此，从 \(a_0 = 1/2\) 开始经过九次迭代，我们找到最优位置 \(a_{opt} = 0.66668\)，其中 \(R_h(a_{opt}) = 1.5708\) 且 \(\frac{d}{da} R_h(a_{opt}) = -3.5772 \times 10^{-5}\)。图 2.35 显示了连续迭代获得的配置。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_248_0.png)

图 2.34. 断裂能及其导数随作用力施加点的变化

## 2.10. Stokes 问题

Stokes 方程描述不可压缩黏性流体的流动。我们将研究稳态环境，并首先考虑二维情境，其中量仅依赖于变量 \(x\) 和 \(y\)。我们令 \(\nu > 0\) 表示流体的黏度。外力由向量值函数 \((x, y) \mapsto (F(x, y), G(x, y)) \in \mathbb{R}^2\) 描述。未知数分别表示速度场和压力场，\((x, y) \mapsto (U(x, y), V(x, y)) \in \mathbb{R}^2\) 和 \((x, y) \mapsto P(x, y) \in \mathbb{R}\)。

动量守恒体现在以下偏微分方程组中

\(\partial_x P - \nu(\partial_x^2 + \partial_y^2)U = F,\)
\(\partial_y P - \nu(\partial_x^2 + \partial_y^2)V = G.\)
[2.39]

![](img/37e215dcb7e89ca3a6f4fef860ad1174_249_0.png)

图 2.35. 使用梯度算法获得的连续配置。关于本图的彩色版本，参见 www.ista.co.uk/goudon/mathmodel.zip

这些方程表明，一方面外力之间存在平衡，另一方面压力与黏性摩擦之间存在平衡。流体的不可压缩性体现在约束中

\(\partial_x U + \partial_y V = 0.\)
[2.40]

这意味着流体域在运动过程中可能会变形，但保持恒定体积（参见 [GOU 11] 中的第 4.3 节）。

确实，考虑速度场 $u : \mathbb{R} \times \mathbb{R}^N \to \mathbb{R}^N$，它也可能依赖于时间。我们将其与由微分方程组定义的特征曲线关联起来

\(\frac{d}{dt}X(t, x) = u(t, X(t, x)), \quad X(0, x) = x.\)




![](img/37e215dcb7e89ca3a6f4fef860ad1174_250_0.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_250_1.png)

**图 2.36.** 由梯度算法确定的最优配置

换句话说，X(t, x0) ∈ R^N 是在时间 t >= 0 时响应速度场 u 的粒子的位置，该粒子在 t = 0 时刻从位置 x0 ∈ R^N 出发。我们固定一个区域 D0，对于 t > 0，令 D(t) 表示其在时刻 t 的像

D(t) = {X(t, x0), x0 ∈ D0},

(参见图 2.37)。我们考虑体积

V(t) = ∫_{D(t)} dx.

通过变量替换 x = X(t, x0)，我们有

d/dt V(t) = d/dt (∫_{D0} |det(A(t, x0))| dx0) = ∫_{D0} d/dt |det(A(t, x0))| dx0

其中 A(t, x0) 表示该变量变换的雅可比矩阵，即 A_ij(t, x0) = ∂X_i/∂x_j(t, x0)。对于 t = 0，有 A(0, x0) = I，因此 det(A(t, x0)) 在所有时刻均保持正。现在，我们有

det(A + H) = det(A(I + A^-1 H)) = det(A) det(I + A^-1 H) = det(A)(1 + Tr(A^-1 H) + ||H|| ε(H))，其中 $\lim_{||H||\to 0} \epsilon(H) = 0$。因此我们必须求解

$$\frac{d}{dt} \det A(t, x_0) = \det(A(t, x_0)) \text{Tr} \left( A(t, x_0)^{-1} \frac{d}{dt} A(t, x_0) \right).$$

回到微分方程组，我们发现

$$\frac{d}{dt} \frac{\partial}{\partial x_{0_i}} X_i(t, x_0) = \sum_{\ell=1}^N (\partial_\ell u_i)(t, X(t, x_0)) \frac{\partial}{\partial x_{0_\ell}} X_\ell(t, x_0),$$

与 $\frac{\partial}{\partial x_{0_i}} X_i(0, x_0) = \mathbb{I}$。以矩阵形式，这可以表示为

$$\frac{d}{dt} A(t, x_0) = \nabla u(t, X(t, x_0)) A(t, x_0),$$

与 $A(0, x_0) = \mathbb{I}$，且 $\nabla u$ 是 $u$ 的雅可比矩阵。由此可得

$$\begin{aligned} \frac{d}{dt} \det A(t, x_0) &= \det(A(t, x_0)) \text{Tr} \left( A(t, x_0)^{-1} \nabla u(t, X(t, x_0)) A(t, x_0) \right) \\ &= \det(A(t, x_0)) \text{Tr} (\nabla u(t, X(t, x_0))) \\ &= \det(A(t, x_0)) \text{div}(u)(t, X(t, x_0)). \end{aligned}$$

![](img/37e215dcb7e89ca3a6f4fef860ad1174_251_0.png)

**图 2.37.** 区域 $D_0$ 的演化

我们得出

$$\frac{d}{dt} \mathscr{V}(t) = \int_{D_0} \det(A(t, x_0)) \text{div}(u)(t, X(t, x_0)) dx_0 = \int_{D(t)} \text{div}(u)(t, x) dx$$

使用变量替换 $x = X(t, x_0)$，$\mathrm{d}x = \det(A(t, x_0)) \, \mathrm{d}x_0$。因此，当场 $u$ 满足 $\div(u) = 0$ 时，体积 $\mathcal{V}(t)$ 保持不变，尽管区域的形状确实可能随时间变化。

我们可以明确确定此问题的一些特定解。我们假设流体受重力影响，重力作用在 $x$ 方向（即“垂直”方向）：$F(x, y) = -g$，$G(x, y) = 0$，为常数。此外，流体在坐标为 $y = 0$ 和 $y = L$ 的两块板之间流动。我们寻求与变量 $x$ 无关的函数形式的解。因此我们得到

\begin{cases}
0 - \nu U''(y) = -g, \\
P'(y) - \nu V''(y) = 0, \\
V''(y) = 0.
\end{cases}

这些方程由边界条件补充

$U(0) = U(L) = 0 = V(0) = V(L)$，

这表明流体粘附于其流动所在区域的壁面。由此可得 $V(y) = 0$，$P(y) = P \in \mathbb{R}$ 为常数，且 $U$ 的形状如下抛物线所示

$U(y) = \frac{g}{2\nu} y(y - L)$.

这种情况称为 *泊肃叶流*。在实践中，我们很少能明确识别出此类情况，在尝试描述流动时，使用数值模拟是不可避免的。因此，我们被引导去寻找近似解的相关定义。对问题 [2.39]-[2.40] 及其近似的分析需要使用相当复杂的函数工具。我们将限于研究该问题的简化版本，该版本受 [JOI 02] 启发，涉及问题的最重要挑战（读者可参阅 [TAR 82] 第 1 部分，以了解斯托克斯方程和纳维-斯托克斯方程分析方法的入门，或参阅 [BOY 06] 以获得更详细和先进的处理）。

今后，我们将假设流动发生在区域 $[0, L] \times [0, 2\pi]$ 内，且边界条件形式如下

$$
\begin{aligned}
U(0, y) = U(L, y) = 0, \quad V(0, y) = V(L, y), \\
U(x, 0) = U(x, 2\pi) = 0, \quad \partial_y V(x, 0) = \partial_y V(x, 2\pi) = 0.
\end{aligned}
$$

![](img/37e215dcb7e89ca3a6f4fef860ad1174_253_0.png)

**图 2.38.** 泊肃叶流的速度剖面

我们还假设力项形式如下

$F(x, y) = f(x) \sin(ky), \quad G(x, y) = g(x) \cos(ky), \quad k \in \mathbb{N} \setminus \{0\}.$

我们寻找可以用相同形式表示的解

$U(x, y) = u(x) \sin(ky), \quad V(x, y) = v(x) \cos(ky), \quad P(x, y) = p(x) \sin(ky).$

因此，方程 [2.39]-[2.40] 给出

\left\{\begin{aligned} \frac{d}{dx} p + \nu \left( k^2 - \frac{d^2}{dx^2} \right) u &= f, \\ kp + \nu \left( k^2 - \frac{d^2}{dx^2} \right) v &= g, \\ \frac{d}{dx} u - kv &= 0, \end{aligned}\right. \quad \text{[2.41]}

边界条件为 \(u(0) = u(L) = 0 = v(0) = v(L)\)。设 \(\phi, \psi\) 为正则函数，例如 \(C_c^\infty([0, 1])\)。利用分部积分，我们得到，若 \((u, v, p)\) 为 [2.41] 的解：

\nu \int_0^L \left( k^2 (\phi u + \psi v) + \frac{d}{dx} u \frac{d}{dx} \phi + \frac{d}{dx} v \frac{d}{dx} \psi \right) dx \\ + \int_0^L \left( \frac{d}{dx} p \phi + k p \psi \right) dx = \int_0^L (f \phi + g \psi) dx

请注意，如果 \( x \mapsto (\phi(x), \psi(x)) \) 满足不可压缩性约束 \( \frac{d}{dx}\phi - k\psi = 0 \) 且在 \( x=0 \) 和 \( x=L \) 处等于零，则我们得到

\(\int_0^L \left( \frac{d}{dx} p \phi + k p \psi \right) dx = \int_0^L p \left( - \frac{d}{dx} \phi + k \psi \right) dx = 0.\)

这些评论促使我们引入以下函数框架。我们写

\( H^1_{0,k} = \left\{ x \in [0, L] \mapsto (u(x), v(x)), u, v \in L^2([0, L]), \frac{d}{dx} u, \frac{d}{dx} v \in L^2([0, L]), \right. \)
\( \left. u(0) = u(L) = 0 = v(0) = v(L), \frac{d}{dx} u - kv = 0 \right\} \)。

我们为该空间配备通常的 \( H^1 \) 范数。它确实是 \( H^1_0 \times H^1_0([0, L]) \) 的一个闭子空间。在此空间上，我们定义

\( a(u, v; \phi, \psi) = \nu \int_0^L \left( k^2(u\phi + v\psi) + \frac{d}{dx} u \frac{d}{dx} \phi + \frac{d}{dx} v \frac{d}{dx} \psi \right) dx \)

和

\( \ell(\phi, \psi) = \int_0^L (f\phi + g\psi) \, dx. \)

显然，\( a \) 是 \( H^1_{0,k} \) 上的连续强制双线性形式，\( \ell \) 是 \( H^1_{0,k} \) 上的连续线性形式，因为 \( f, g \in L^2([0, L]) \)。根据 Lax–Milgram 定理，我们可以推断：

### 定理 2.1.6. 对于所有 \( f, g \in L^2([0, L]) \)，存在唯一元素 \( (u, v) \in H^1_{0,k} \)，使得对所有 \( (\phi, \psi) \in H^1_{0,k} \)，均有 \( a(u, v; \phi, \psi) = \ell(\phi, \psi) \)。

在这种表述中，压力 \( p \) 消失了！事实上，它在函数框架的定义中受到约束。这使我们能够进行另一次分部积分（事实上，这并不正确，因为我们不能确定 \( \frac{d^2}{dx^2} u \) 和 \( \frac{d^2}{dx^2} v \) 是否在 \( L^2 \) 中），关系 \( a(u, v; \phi, \psi) = \ell(\phi, \psi) \) 意味着向量

\(\begin{pmatrix} W \\ Z \end{pmatrix} = \begin{pmatrix} \nu k^2 u - \nu \frac{d^2}{dx^2} u - f \\ \nu k^2 v - \nu \frac{d^2}{dx^2} v - g \end{pmatrix}\) [2.42]

满足

\(\int_0^L \begin{pmatrix} W \\ Z \end{pmatrix} \cdot \begin{pmatrix} \phi \\ \psi \end{pmatrix} \, dx = 0\) [2.43] 对于每个满足约束 \(\frac{d}{dx} \phi - k \psi = 0\) 的向量值测试函数 \((\phi, \psi)\) 均成立。挑战在于识别满足此正交性质的向量 \((W, Z)\) 集合。因此，如果对于某个标量函数 \(x \mapsto p(x)\)，有 \(W(x) = \frac{d}{dx} p(x)\) 和 \(Z(x) = kp(x)\)，那么，如上所述，(2.43) 对所有 \((\phi, \psi) \in H^1_{0,k}\) 均成立。我们将提供论据来支持这是唯一可能解的说法，尽管完整证明所需的函数框架相当复杂。

### 引理 2.10（Hodge 分解）。设 \(U, V \in L^2(0, L)\)。则存在函数 \(p \in H^1(0, L), R, S \in L^2(0, L)\)，使得 \(U = \frac{d}{dx} p + R, V = kp + S\) 且对所有 \(\phi \in H^1(0, L)\)，有 \(\int_0^L (R \frac{d}{dx} \phi + Sk \phi) \, dx = 0\)。

**证明。** 如果所有函数都是正则的且所提分解成立，则我们得到定义 p 的以下方程：

\(-\frac{d}{dx} U + kV = -\frac{d^2}{dx^2} p + k^2 p - \frac{d}{dx} R + kS = -\frac{d^2}{dx^2} p + k^2 p.\)

这提示将 p 定义为变分问题 \(\hat{a}(p, \phi) = \hat{\ell}(\phi)\) 的解，其中

\(\hat{a}(p, \phi) = \int_0^L (k^2 p \phi + \frac{d}{dx} p \frac{d}{dx} \phi) \, dx, \quad \hat{\ell}(\phi) = \int_0^L (U \frac{d}{dx} \phi + kV \phi) \, dx,\)

对所有 \(\phi \in H^1(0, L)\)。Lax–Milgram 定理保证存在唯一解 \(p \in H^1(0, L)\)（若 \(k=0\)，则通过进一步假设 \(\int_0^L p \, dx = 0\) 来保证唯一性）。因此，我们隐式地对 p 施加了 Neumann 边界条件。我们接着写 \(R = U - \frac{d}{dx} p\) 和 \(S = V - kp\)，它们均为 \(L^2(0, L)\) 的元素。根据定义，我们有

\(\int_0^L (R \frac{d}{dx} \phi + kS \phi) \, dx = \int_0^L (U \frac{d}{dx} \phi + kV \phi) \, dx - \int_0^L (\frac{d}{dx} p \frac{d}{dx} \phi + k^2 p \phi) \, dx = 0.\)

此分解实际上是唯一的。确实，如果存在两个这样的分解 \(U = \frac{d}{dx} p + R = \frac{d}{dx} q + R'\) 和 \(V = kp + S = kq + S'\)，则 \(\pi = p - q, \rho = R - R'\) 和 \(\sigma = S - S'\) 满足 \(\frac{d}{dx} \pi + \rho = 0 = k\pi + \sigma\)。此外，关系 \(\int_0^L (\frac{d}{dx} \pi \phi + \sigma k \phi) \, dx = 0\) 对所有 \(\phi \in H^1(0, L)\) 均成立。然而，这可以改写为 \(\hat{a}(\pi, \phi) = 0\)。由此可得 \(\pi = 0\)，进而 \(\pi = \sigma = 0\)。\(\square\)

### 注释 2.9. 在整个讨论中，关键点（它使我们能够将论证扩展到更高维）是梯度与散度之间的对偶性。




算子：对于 $u : \Omega \subset \mathbb{R}^N \to \mathbb{R}^N$ 一个向量值函数，使得 $u|_{\partial \Omega} = 0$，以及 $p : \Omega \to \mathbb{R}$ 一个标量函数，我们有（在适当的正则性假设下）

$$\int_{\Omega} \nabla p \cdot u \, \mathrm{d}X = - \int_{\Omega} p \, \mathrm{div}(u) \, \mathrm{d}X.$$

这里，在维度 $N = 2$ ($X = (x, y)$) 中，梯度算子

$$\nabla : p \mapsto \begin{pmatrix} \partial_x p \\ \partial_y p \end{pmatrix}$$

被算子

$$\mathscr{P} : p \mapsto \begin{pmatrix} \partial_x p \\ kp \end{pmatrix}$$

所取替，对偶关系变为

$$\int_0^L \mathscr{P} p \cdot u \, \mathrm{d}x = - \int_0^L p \, \mathscr{P}^* u \, \mathrm{d}x,$$

其中

$$\mathscr{P}^* : u = \begin{pmatrix} u_1 \\ u_2 \end{pmatrix} = \partial_x u_1 - k u_2,$$

它扮演算子 $\mathrm{div}(u) = \partial_x u_1 + \partial_y u_2$ 的角色。有必要将引理 2.10 理解为分解 $u = \mathscr{P} p + \Phi$，其中 $\mathscr{P}^* \Phi = 0$，其形式为 $\mathrm{Ran}(\mathscr{P}) \oplus \mathrm{Ker}(\mathscr{P}^*)$。多维类似物通过写出 $u = \nabla p + \Phi$ 得到，其中 $\Phi$ 是满足 $\mathrm{div}(\Phi) = 0$ 的向量函数。牢记这些评论对于正确理解此处提出的论点非常重要。

此陈述很重要，并在多维版本中有多种应用。这里，它对于识别向量 $(W, Z)$ 在 [2.42] 中并不完全充分。确实，如果我们假设该向量是 $L^2([0, L])$ 的元素（通常情况并非如此），我们可以分解 $(W, Z) = (\frac{\mathrm{d}}{\mathrm{d}x} p + R, kp + S)$ 并得到 $\int_0^L (W, Z) \cdot (\phi, \psi) \, \mathrm{d}x = \int_0^L (R, S) \cdot (\phi, \psi) \, \mathrm{d}x = 0$ 对所有 $(\phi, \psi) \in H^1_{0,1}$ 成立，此外还有 $\int_0^L (R \frac{\mathrm{d}}{\mathrm{d}x} \phi + S k \phi) \, \mathrm{d}x = 0$ 对所有 $\phi \in H^1([0, L])$ 成立。然而，这不允许我们得出 $R = S = 0$ 的结论。因此我们需要更复杂的函数工具。

### 步骤 1

我们首先引入 $H^{-1}([0, L])$，即 $H^1_0([0, L])$ 的对偶空间。它是 $H^1_0([0, L])$ 上的连续线性形式的集合：$H^1_0([0, L])$ 上的线性形式 $\ell$ 是 $H^{-1}(0, L)$ 的元素，当且仅当存在 $C > 0$，使得对于所有 $u \in H_0^1(0, L)$，我们有

\( |\ell(u)| \le C \|u\|_{H^1}, \quad \text{其中 } \|u\|_{H^1}^2 = \int_0^L \left( |u(x)|^2 + \left| \frac{d}{dx} u(x) \right|^2 \right) dx \)。

我们可以写出

\( \|\ell\|_{H^{-1}} = \sup_{u \in H_0^1(0, L)} \frac{|\ell(u)|}{\|u\|_{H^1}} \)。

一个关键示例在以下引理中给出，其证明是柯西-施瓦茨不等式的直接结果。

### 引理 2.11

设 \( p \in L^2(0, L) \)。我们将其与标记为 \( \frac{dp}{dx} \) 并定义为的线性形式关联起来

对于任何 \( \varphi \in H_0^1(0, L) \)，\( \frac{dp}{dx}(\varphi) = - \int_0^L p(x) \frac{d}{dx} \varphi(x) \, dx \)。

那么，\( \frac{dp}{dx} \in H^{-1}(0, L) \) 且 \( \|\frac{dp}{dx}\|_{H^{-1}} \le \|p\|_{L^2} \)。

### 步骤 2

使用相同的推理，我们可以定义 $H^{-1}(0, L)$ 上线性形式 $\ell$ 的导数 $\frac{d\ell}{dx}$，通过写出

对于任何 \( \varphi \in C_c^\infty(0, L) \)，\( \frac{d\ell}{dx}(\varphi) = -\ell \left( \frac{d\varphi}{dx} \right) \)。

我们因此考虑以下子空间：

\( \mathscr{X} = \left\{ \ell \in H^{-1}(0, L), \quad \frac{d\ell}{dx} \in H^{-1}(0, L) \right\} \)。

如果我们令 \( \ell \in \mathscr{X} \)，因此意味着存在 $C > 0$，使得对于所有 \( \varphi \in C_c^\infty(0, L) \)，我们有

\( \left| \frac{d\ell}{dx}(\varphi) \right| \le C \|\varphi\|_{H^1} \)。[2.44]

（注意对于 $H^{-1}$ 的元素，估计还将涉及 $\varphi$ 在 $L^2$ 中的二阶导数的范数）。

### 引理 2.12

我们有 \(\mathscr{X} = L^2(]0, L[)\)。而且，存在两个常数 \(\underline{c}, \overline{c} > 0\)，使得范数等价

\[
\underline{c}\|p\|_{L^2} \le \|p\|_{\mathscr{X}} := \|p\|_{H^{-1}} + \|\frac{dp}{dx}\|_{H^{-1}} \le \overline{c}\|p\|_{L^2}
\]

对所有 \(p \in L^2(]0, L[)\) 成立。

### 证明

引理 2.11 确保了包含 \(L^2(]0, L[) \subset \mathscr{X}\)，因为很明显 \(L^2(]0, L[) \subset H^{-1}(]0, L[)\)。特别是，请注意 \(\|p\|_{\mathscr{X}} \le 2\|p\|_{L^2}\)。困难在于证明逆包含。设 \(\psi \in C_c^\infty(]0, L[)\)。我们固定一个 $C^\infty$ 函数 $\theta$ 在 $]0, L[$ 上，使得

- 0 \le \theta(x) \le 1, \quad \text{对于 } x \in ]0, L[,
- \theta(x) = 1, \quad \text{对于 } x \in [3L/4, L],
- \theta(x) = 0, \quad \text{对于 } x \in ]0, L/4]。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_258_0.png)

图 2.39. 函数 \(x \mapsto \theta(x)\)

最后，我们设定

\[
\varphi(x) = \int_0^x \psi(y) \, dy - \theta(x) \int_0^L \psi(y) \, dy.
\]

这个函数仍然是 $C^\infty$，且其支撑集包含在开集 $]0, L[$ 中。然后，对于 \(\ell \in \mathscr{X}\)，我们有

\[
\ell(\psi) = \ell \left( \frac{d}{dx} \varphi + \int_0^L \psi(y) dy \times \frac{d}{dx} \theta \right)
= \ell \left( \frac{d}{dx} \varphi \right) + \int_0^L \psi(y) dy \times \ell \left( \frac{d}{dx} \theta \right).
\]

由于 \(\ell \in \mathscr{X}\)，我们有

\[
\left| \frac{d\ell}{dx}(\varphi) \right| \le \|\ell\|_{\mathscr{X}} \|\varphi\|_{H^1}.
\]

此外，柯西-施瓦茨不等式使得可以支配 \( \int_0^L |\psi(y) dy| \le \sqrt{L} \|\psi\|_{L^2} \)。由此可得

\[
\|\varphi\|_{H^1} \le \|\psi\|_{L^2} \sqrt{2(1+L^2+L\|\theta\|_{H^1})}.
\]

我们令 $m_1$ 表示这个估计中涉及的、依赖于 $L$ 和 $\theta$ 的常数。最后，$\frac{d\theta}{dx} \in C^\infty(]0, L[)$，因此 $\ell(\frac{d}{dx} \theta)$ 定义良好，并被 $\|\ell\|_{H^{-1}} \|\frac{d\theta}{dx}\|_{H^1} \le \|\ell\|_{\mathscr{X}} \|\frac{d\theta}{dx}\|_{H^1}$ 支配，我们将右边表示为 $\|\ell\|_{\mathscr{X}} m_2$。我们因此得到

\[
|\ell(\psi)| = \left| \ell \left( \frac{d}{dx} \varphi \right) + \int_0^L \psi(y) dy \times \ell \left( \frac{d}{dx} \theta \right) \right| \le \|\psi\|_{L^2} \|\ell\|_{\mathscr{X}} (m_1 + \sqrt{L}m_2).
\]

然后，$\ell$ 被扩展为 $L^2(]0, L[)$ 上的连续线性形式，并根据 Riesz 定理（[GOU 11] 中的定理 4.37），我们可以将其识别为函数 $p \in L^2(]0, L[)$：

\[
\ell(\psi) = \int_0^L p(x) \psi(x) dx.
\]

### 注释 2.10

引理 2.12 可以推广到更高维度，在那里它被称为“Necas 引理”（NEC 96）。在整个空间中（或者在周期域中），可以直接通过使用傅里叶变换（或者傅里叶级数）来证明。回顾 \( \widehat{\nabla \varphi}(\xi) = i\xi \hat{\varphi}(\xi) \)，因此

\[
\|\phi\|_{H^1}^2 = \frac{1}{(2\pi)^N} \int (1+\xi^2)|\hat{\phi}(\xi)|^2 d\xi.
\]

这使我们能够定义对偶范数

\[
\|\ell\|_{H^{-1}} = \frac{1}{(2\pi)^N} \int \frac{|\hat{\ell}(\xi)|^2}{1+\xi^2} d\xi.
\]

我们因此写出

\[
|\tilde{p}(\xi)|^2 = \frac{|\tilde{p}(\xi)|^2}{1+\xi^2} + \frac{\xi^2|\tilde{p}(\xi)|^2}{1+\xi^2} = \frac{|\tilde{p}(\xi)|^2}{1+\xi^2} + \frac{|\widehat{\nabla p}(\xi)|^2}{1+\xi^2}.
\]

通过积分并使用 Plancherel 定理（[GOU 11] 中的定理 6.11），我们得到

\[
\underbrace{\int |\tilde{p}(\xi)|^2 d\xi}_{(2\pi)^N \|p\|_{L^2}^2} = \underbrace{\int \frac{|\tilde{p}(\xi)|^2}{1+\xi^2} d\xi}_{(2\pi)^N \|p\|_{\dot{H}^{-1}}^2} + \underbrace{\int \frac{|\widehat{\nabla p}(\xi)|^2}{1+\xi^2} d\xi}_{(2\pi)^N \|\nabla p\|_{\dot{H}^{-1}}^2}.
\]

该陈述在域 $\Omega$ 上的证明有些技术性（例如，参见 [BOY 06] 第 IV 章第 1 节）。

### 步骤 3

我们现在转向向量值对象。我们寻求识别

\[
\mathscr{Y} = \left\{ \begin{pmatrix} \frac{d\phi}{dx} \\ kp \end{pmatrix}, p \in L^2([0, L]) \right\} \subset H^{-1}([0, L]),
\]

与

\[
(H_{0,k}^1)^\perp = \left\{ \begin{pmatrix} U \\ V \end{pmatrix} \in H^{-1}([0, L]), U(\phi) + V(\psi) = 0, \text{ 对于任何 } \begin{pmatrix} \phi \\ \psi \end{pmatrix} \in H_0^1([0, L]) \text{ 使得 } \frac{d\phi}{dx} - k\psi = 0 \right\}.
\]

我们知道

\(\mathscr{Y} \subset (H_{0,k}^1)^\perp,\)

因为对于所有 \(p \in L^2([0, L])\) 和所有 \((\phi, \psi) \in H_{0,k}^1\)，我们有

\[
\frac{dp}{dx}(\phi) + kp(\psi) = -\int_0^L p(x) \left( \frac{d\phi}{dx} - k\psi \right) dx = 0.
\]

假设已证明

\(\mathscr{Y} \text{ 是 } H^{-1} \text{ 的一个闭子空间}.\)





那么，我们可以从包含关系[^12]得出结论

\[
\mathscr{Y}^\perp \subset H_{0,k}^{1,\kappa}.
\]
[2.46]

确实，它蕴含[^13] \((H_{0,k}^{1,\kappa})^\perp \subset (\mathscr{Y}^\perp)^\perp = \overline{\mathscr{Y}}\)，其中 \(\overline{\mathscr{Y}} = \mathscr{Y}\)，根据 (2.45)。现在，如果对于所有 \(p \in L^2([0, L]), (u, v) \in H_0^1\) 满足

\[
\int_0^L p(x) \left( -\frac{dv}{dx}(x) + kv(x) \right) \, \mathrm{d}x = 0
\]

（这等价于 \((u, v) \in \mathscr{Y}^\perp\)），那么我们有 \(-\frac{dv}{dx}(x) + kv(x) = 0\) 几乎处处 \(x \in ]0, L[\)（因此，\((u, v) \in H_{0,k}^{1,\kappa}\)）。为了完成证明，还剩下要证明 (2.45)，它是以下陈述的产物。

## LEMMA 2.13.— 对于 \(k \neq 0\)，（线性且连续的）算子

\[
A : p \in L^2([0, L]) \longmapsto \left( \frac{dp}{dx} \right) \left( \frac{1}{kp} \right) \in H^{-1}([0, L])
\]

具有闭值域。

### 证明.— 考虑一个序列 \((p_n)_{n \in \mathbb{N}^*}\)，使得 \((Ap_n)_{n \in \mathbb{N}}\) 在 \(H^{-1}(]0, L[)\) 中收敛：存在 \(p, q \in H^{-1}(]0, L[)\)，使得 \(\lim_{n \to \infty} p_n = p\) 且 \(\lim_{n \to \infty} \frac{dp_n}{dx} = q\) 在 \(H^{-1}(]0, L[)\) 中。这意味着对于所有 \(\varphi \in C_c^\infty(]0, L[)\)，我们有

\[
\int_0^L p_n \varphi \, \mathrm{d}x \xrightarrow[n \to \infty]{} p(\varphi)
\]

以及

\[
\frac{dp_n}{dx}(\varphi) = -\int_0^L p_n(x) \frac{d\varphi}{dx}(x) \, \mathrm{d}x \xrightarrow[n \to \infty]{} q(\varphi) = -p\left( \frac{d\varphi}{dx} \right)
\]

这确实意味着 \(q = \frac{dp}{dx}\)。事实上，我们可以证明算子 \(\frac{d}{dx}\)（在 \(L^2(]0, L[)\) 中为线性且连续，映射到 \(H^{-1}(]0, L[)\)）具有闭值域，并将此性质扩展到所有维度。此性质是一个一般陈述的结果，该陈述在附录 3 中有详细说明。

[^12]: 这里，对于子空间 \(Z \subset H^{-1} \times H^{-1}\)，我们将 \(Z^\perp\) 表示为 \((u, v) \in H_0^1\) 的集合，使得对于所有 \((\lambda, \mu) \in Z\)，有 \(\lambda(u) + \mu(v) = 0\)；关于这些正交性概念的更多信息，读者可参阅 [BRÉ 05, section II.5]。

[^13]: 参见 [BRÉ 05, proposition II.12]

## 注释 2.11（周期框架）.— 我们可以通过假设函数是 \(L=1\)-周期的来推进相同的讨论。结果因此以更直接的方式得到，通过傅里叶级数论证。我们引入向量 \(e(j) = (2i\pi j, -k)\)。定义 \(H^1_{0,k}\) 的约束因此用傅里叶系数表示为

\[
2i\pi\widehat{\phi}(j) - k\widehat{\psi}(j) = 0 = e(j) \cdot \begin{pmatrix} \widehat{\phi}(j) \ \widehat{\psi}(j) \end{pmatrix},
\]

对于所有 \(j \in \mathbb{Z}\)。我们将任何向量 \((\widehat{\phi}, \widehat{\psi})\) 分解为形式

\[
\begin{pmatrix} \widehat{\phi} \ \widehat{\psi} \end{pmatrix} = \left( \mathbb{I} - \frac{e(j) \otimes e(j)}{|e(j)|^2} \right) \begin{pmatrix} \widehat{\phi} \ \widehat{\psi} \end{pmatrix} + \frac{e(j) \otimes e(j)}{|e(j)|^2} \begin{pmatrix} \widehat{\phi} \ \widehat{\psi} \end{pmatrix},
\]

其中

\[
e(j) \cdot \left( \mathbb{I} - \frac{e(j) \otimes e(j)}{|e(j)|^2} \right) \begin{pmatrix} \widehat{\phi} \ \widehat{\psi} \end{pmatrix} = 0.
\]

对于任何向量值函数 \(x \mapsto (\phi, \psi)(x)\)，根据 [2.42]-[2.43]，\((W, Z)\) 满足

\[
\sum_{j \in \mathbb{Z}} \begin{pmatrix} \widehat{W}(j) \ \widehat{Z}(j) \end{pmatrix} \cdot \left( \mathbb{I} - \frac{e(j) \otimes e(j)}{|e(j)|^2} \right) \begin{pmatrix} \widehat{\phi}(j) \ \widehat{\psi}(j) \end{pmatrix} = 0
\]

因此

\[
\int_0^1 \begin{pmatrix} W \ Z \end{pmatrix} \cdot \begin{pmatrix} \phi \ \psi \end{pmatrix} \, \mathrm{d}x = \sum_{j \in \mathbb{Z}} \begin{pmatrix} \widehat{W}(j) \ \widehat{Z}(j) \end{pmatrix} \cdot \begin{pmatrix} \widehat{\phi}(j) \ \widehat{\psi}(j) \end{pmatrix}
\]
\[
= \sum_{j \in \mathbb{Z}} \begin{pmatrix} \widehat{W}(j) \ \widehat{Z}(j) \end{pmatrix} \cdot \frac{e(j) \otimes e(j)}{|e(j)|^2} \begin{pmatrix} \widehat{\phi}(j) \ \widehat{\psi}(j) \end{pmatrix}
\]
\[
= \sum_{j \in \mathbb{Z}} \frac{e(j) \otimes e(j)}{|e(j)|^2} \begin{pmatrix} \widehat{W}(j) \ \widehat{Z}(j) \end{pmatrix} \cdot \begin{pmatrix} \widehat{\phi}(j) \ \widehat{\psi}(j) \end{pmatrix}.
\]

由于此等式对所有 \((\phi, \psi)\) 成立，我们得出结论

\[
\begin{pmatrix} \widehat{W}(j) \ \widehat{Z}(j) \end{pmatrix} = \frac{e(j) \otimes e(j)}{|e(j)|^2} \begin{pmatrix} \widehat{W}(j) \ \widehat{Z}(j) \end{pmatrix} = e(j)\widehat{p}(j)
\]

其中 \(p\) 是标量函数，其傅里叶系数由以下给出

\[
\widehat{p}(j) = \frac{e(j)}{|e(j)|^2} \cdot \left( \frac{\widehat{W}(j)}{\widehat{Z}(j)} \right).
\]

换句话说，\( W = \frac{d}{dx} p\) 和 \( Z = kp \)。

## 注释 2.12. – 在域 \(\Omega\) 内提出的 Stokes 问题 (2.39)-(2.40) 必须由边界条件补充。它们影响速度 \( U \) 且不涉及压力。一个简单模型是假设流体粘附于壁面，这允许我们施加约束 \( U|_{\partial \Omega} = 0 \)。请注意，[2.39]-[2.40] 中的压力 \( P \) 仅定义到一个常数：如果 \( x \mapsto (U(x), P(x)) \) 是一个解，那么对于所有 \( C \in \mathbb{R} \)，\( x \mapsto (U(x), P(x) + C) \) 也是一个解。对于 (2.41)，我们已选择该常数：我们假设解 \( P(x, y) \) 满足 \(\int P \, dy \, dx = 0 \)。从数学角度来看，压力与不可压缩性约束密切相关，我们将在下文中看到如何将其解释为拉格朗日乘数。对于 (2.41)，我们可以通过如下组合信息得到 \( p \) 的方程：

\[
\frac{d}{dx} \left( \frac{d}{dx} p + \nu k^2 u - \nu \frac{d^2}{dx^2} u \right) - k \left( kp + \nu k^2 v - \nu \frac{d^2}{dx^2} v \right)
\]
\[
= \frac{d}{dx} f - kg
\]
\[
= \frac{d^2}{dx^2} p - k^2 p - \nu \left( \frac{d^2}{dx^2} - k^2 \right) \left( \frac{d}{dx} u - kv \right) = \frac{d^2}{dx^2} p - k^2 p.
\]
[2.47]

因此，\( p \) 满足一个椭圆方程，其右端由数据 \( f\) 和 \( g\) 决定。然而，困难在于我们没有 \( p\) 的边界条件。

对系统 [2.41] 进行“有天真”的有限差分离散化导致以下离散方程。我们固定常数步长 \(\Delta x > 0\) 并使用以下记号：\( x_0 = 0 < x_1 = \Delta x < ... < x_j = j \Delta x < ... < x_J < L = (J+1) \Delta x = x_{J+1} \)。自然地，数值未知数应由向量 \( U^{(j)} = (u_1, ..., u_J) \)、\( V^{(j)} = (v_1, ..., v_J) \) 和 \( P^{(j)} = (p_1, ..., p_J) \) 构成。一阶导数使用中心方法近似，扩散项使用常规公式。我们得到，对于 \( j \in \{1, ..., J\} \),

\[
\frac{1}{2 \Delta x} (p_{j+1} - p_{j-1}) - \nu \frac{(u_{j+1} - 2u_j + u_{j-1})}{\Delta x^2} - k^2 u_j) = f_j,
\]
\[
k p_j - \nu \left( \frac{v_{j+1} - 2v_j + v_{j-1}}{\Delta x^2} - k^2 v_j \right) = g_j,
\]
[2.48]
\[
\frac{1}{2 \Delta x} (u_{j+1} - u_{j-1}) - k u_j = 0
\]

边界条件变为

\[
u_0 = u_{J+1} = 0 = v_0 = v_{J+1}.
\]

该系统有 $3 \times J$ 个方程和四个边界条件，但有 $3 \times J + 6$ 个未知数：$f^{(J)}$、$v^{(J)}$、$P^{(J)}$ 的分量以及量 $u_0, v_0, u_{J+1}, v_{J+1}$ 以及 $p_0, p_{J+1}$，这些量也出现在公式中。系统是欠定的；未知数多于方程。困难在于离散问题需要压力的边界条件，而连续问题对该未知数不做任何假设。这种困难揭示了*寄生模式*，它们是齐次离散问题的非平凡解。

确实，当 $f = g = 0$ 时，连续问题的解是 $u = v = 0$，$p = 0$。现在，我们可以根据压力边界假设构造离散问题的非零解。为了研究这一现象，首先注意，通过将第一个方程在 $j + 1$ 和 $j - 1$ 处的求值代入，

```
$f_{j+1} - f_{j-1} = \frac{(p_{j+2} - p_j) - (p_j - p_{j-2})}{2\Delta x}

\( - \nu \left( (u_{j+2} - 2u_{j+1} + u_j) - (u_j - 2u_{j-1} + u_{j-2}) - k^2(u_{j+1} - u_{j-1}) \right) \)

\( = \frac{p_{j+2} - 2p_j + p_{j-2}}{2\Delta x} \)

\( - \nu \left( (u_{j+2} - u_j) - 2(u_{j+1} - u_{j-1}) + (u_j - u_{j-2}) - k^2(u_{j+1} - u_{j-1}) \right) \)

\( = \frac{p_{j+2} - 2p_j + p_{j-2}}{2\Delta x} - 2\nu k \Delta x \left( \frac{v_{j+1} - 2v_j + v_{j-1}}{\Delta x^2} - k^2 v_j \right) \)

\( = \frac{p_{j+2} - 2p_j + p_{j-2}}{2\Delta x} - 2k^2 \Delta x p_j - 2k \Delta x p_j. \)
```

换句话说，

\[
k^2 p_j - \frac{p_{j+2} - 2p_j + p_{j-2}}{4\Delta x^2} = -k g_j - \frac{f_{j+1} - f_{j-1}}{2\Delta x}.
\]
[2.49]

该方程对 $j \in \{2, ..., J-1\}$ 成立。我们认识到这是椭圆方程 [2.47] 的一个离散版本。然而，这种离散化可以将由“偶点”（$j = 2n$）和“奇点”（$j = 2n + 1$）形成的网格解耦。因此我们构造



齐次问题的非平凡解，其中 \( f = g = 0 \)。假设 \( J = 2N \) 或 \( 2N - 1 \)。我们定义 \( Q = (q_1, ..., q_{N-1}) \) 为以下方程的解

```
\( k^2 q_n - \frac{1}{(2\Delta x)^2}(q_{n+1} - 2q_n + q_{n-1}) = 0, \)
```

```
\( q_0 = 1, \quad q_N = 0. \)
```

以矩阵形式，这变为

```
\(\left( \begin{matrix} k^2 & & & \\ & \begin{matrix} 1 & 0 & \cdots & 0 \\ 0 & & & \\ \vdots & & \ddots & \\ 0 & & & 1 \end{matrix} & & \\ & & & \end{matrix} \right) \left( \begin{matrix} 1 \\ 0 \\ \vdots \\ 0 \end{matrix} \right) - \frac{1}{(2\Delta x)^2} \left( \begin{matrix} -2 & 1 & \cdots & 0 \\ 1 & & & \\ \vdots & & \ddots & \\ 0 & & & -2 \end{matrix} \right) Q \\
= \frac{1}{(2\Delta x)^2} \left( \begin{matrix} 1 \\ 0 \\ \vdots \\ 0 \end{matrix} \right)\)
```

（同样，我们可以定义一个向量 \( Q \)，其中 \( q_0 = 0 \) 且 \( q_N = 1 \)）。对于 \( n \in \{1, ..., N\} \)，我们设 \( p_{2n} = q_n \)、\( u_{2n} = 0 \)、\( v_{2n+1} = 0 \)，并定义 \( u_{2n+1}, v_{2n} \) 为

```
\( k p_{2n} + \nu \left( k^2 + \frac{2}{\Delta x^2} \right) v_{2n} = 0, \quad \frac{p_{2n+2} - p_{2n}}{2\Delta x} + \nu \left( k^2 + \frac{2}{\Delta x^2} \right) u_{2n+1} = 0 \)
```

（分别对 \( n \in \{1, ..., N\} \) 和 \( n \in \{0, ..., N - 1\} \)）。最后，我们写

```
\( p_{2n+1} = \frac{\nu}{k \Delta x^2} (v_{2n+2} + v_{2n}) = - \frac{k}{k^2 \Delta x^2 + 2} (p_{2n+2} + p_{2n}). \)
```

我们验证，一方面，

```
\( \frac{p_{2n+1} - p_{2n-1}}{2\Delta x} = - \frac{1}{(k^2 \Delta x^2 + 2) 2\Delta x} (p_{2n+2} - p_{2n-2}) \)
```

```
\( = 0 - \frac{\nu}{\Delta x^2} (u_{2n+1} + u_{2n-1}), \)
```

另一方面，

$$\frac{1}{2\Delta x}(u_{2n+1} - u_{2n-1}) - k v_{2n} = \nu\left(k^2 + \frac{2}{\Delta x^2}\right)$$

$$\left(k^2 p_{2n} - \frac{1}{(2\Delta x)^2}(p_{2n+2} - 2p_{2n} + p_{2n-2})\right) = 0.$$

因此，当 \( f = g = 0 \) 时，我们得到了 [2.48] 的一个非平凡解。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_266_0.png)

为了克服这一困难，我们使用*错网格*，遵循在 [HAR 65] 中引入的方法。水平速度在点 \(x_j = j\Delta x\) 处近似，垂直速度和压力在点 \(x_{j+1/2} = (j + 1/2)\Delta x\) 处近似。因此未知数为 \(U^{(J)} = (u_1, ..., u_J) \in \mathbb{R}^J\)、\(V^{(J)} = (v_{1/2}, ..., v_{J+1/2}) \in \mathbb{R}^{J+1}\) 和 \(P^{(J)} = (p_{1/2}, ..., p_{J+1/2}) \in \mathbb{R}^{J+1}\)。离散方程变为

```
$$\frac{1}{\Delta x}(p_{j+1/2} - p_{j-1/2}) - \nu\left(\frac{u_{j+1} - 2u_j + u_{j-1}}{\Delta x^2} - k^2 u_j\right) = f_j \quad \text{for } j \in \{1, ..., J\},$$

$$k p_{j+1/2} - \nu\left(\frac{v_{j+3/2} - 2v_{j+1/2} + v_{j-1/2}}{\Delta x^2} - k^2 v_{j+1/2}\right) = g_{j+1/2} \quad \text{for } j \in \{0, ..., J\},$$

$$\frac{1}{\Delta x}(u_{j+1} - u_j) - k v_{j+1/2} = 0 \quad \text{for } j \in \{0, ..., J\}.$$
```

该系统由 \(J + (J + 1) + (J + 1) = 3J + 2\) 个方程组成。我们用速度的边界条件来补充它们

\(u_0 = u_{J+1} = 0 = v_{-1/2} = v_{J+3/2}\)。

这些方程涉及向量 $U^{(J)}$、$V^{(J)}$、$P^{(J)}$ 的 3J + 2 个分量以及边界条件强加的四个项：方程数与未知数数量相同。为了以矩阵形式描述该系统，我们引入一个具有 $(J + 1)$ 列和 $J$ 行的矩阵：

![](img/37e215dcb7e89ca3a6f4fef860ad1174_267_0.png)

其转置因此是具有 $J$ 列和 $(J + 1)$ 行的矩阵：

![](img/37e215dcb7e89ca3a6f4fef860ad1174_267_1.png)

特别是，我们有

- 对于 \( j \in \{1, ..., J\} \)，\( BP^{(J)} \) 的第 \( j \) 个分量为 \( p_{j+1/2} - p_{j-1/2} \)；

- 对于 \( j \in \{0, ..., J\} \)，\( B^T U^{(J)} \) 的第 \( (j+1) \) 个分量为 \( u_j - u_{j+1} \)。（条件为 \(u_0 = 0 = u_{J+1}\)）。我们还将使用具有 \(J\) 列和 \(J\) 行的矩阵：

\( A = \frac{\nu}{\Delta x^2} \begin{pmatrix} 2 & -1 & 0 & \cdots & 0 \\ -1 & 2 & -1 & \cdots & 0 \\ 0 & -1 & 2 & \cdots & 0 \\ \vdots & \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & 0 & \cdots & 2 \end{pmatrix} \)

并将 \(\tilde{A}\) 表示为具有相同结构但具有 \((J+1)\) 列和 \((J+1)\) 行的矩阵。同样，我们将 \(\mathbb{I}\) 表示为 \(\mathbb{R}^J$ 上的单位矩阵，并将 \(\mathbb{I}$ 表示为 \(\mathbb{R}^{J+1}$ 上的单位矩阵。因此我们得到以下块表达式：

\(\begin{pmatrix} \nu k^2 \mathbb{I} + A & 0 & B \\ 0 & \nu k^2 \mathbb{I} + A & k\mathbb{I} \\ B^\top & k\mathbb{I} & 0 \end{pmatrix} \begin{pmatrix} U^{(J)} \\ V^{(J)} \\ P^{(J)} \end{pmatrix} = \begin{pmatrix} F^{(J)} \\ G^{(J)} \\ 0 \end{pmatrix}\)

我们可以通过写出以下内容来区分速度和压力未知数

\(\mathscr{U}^{(J)} = \begin{pmatrix} U^{(J)} \\ V^{(J)} \end{pmatrix} \in \mathbb{R}^{2J+1}, \mathscr{A}_k = \begin{pmatrix} \nu k^2 \mathbb{I} + A & 0 \\ 0 & \nu k^2 \mathbb{I} + \tilde{A} \end{pmatrix}, \mathscr{B}_k = \begin{pmatrix} B \\ k\mathbb{I} \end{pmatrix}.\)

同样，我们将数据 \(F^{(J)}\) 和 \(G^{(J)}\) 连接成一个单一向量 \(\mathscr{F}^{(J)}\)。问题变为

\(\begin{pmatrix} \mathscr{A}_k & \mathscr{B}_k \\ \mathscr{B}_k^\top & 0 \end{pmatrix} \begin{pmatrix} \mathscr{U}^{(J)} \\ P^{(J)} \end{pmatrix} = \begin{pmatrix} \mathscr{F}^{(J)} \\ 0 \end{pmatrix}.\)

## 定理 2.17. 线性系统 [2.50] 具有唯一解。

### 证明.

在分析系统 [2.50] 时，两个要素至关重要。一方面，研究椭圆模型问题表明矩阵 $\mathcal{A}_k$ 是对称正定的，因此可逆。另一方面，注意矩阵 $\mathcal{B}_k$ 是单射的。[2.50] 中最上层块提供的方程可以重写为

$$\mathcal{U}^{(J)} = \mathcal{A}_k^{-1}(\mathcal{F}^{(J)} - \mathcal{B}_k D^{(J)}).$$

由于 $\mathcal{B}_k^T \mathcal{U}^{(J)} = 0$，可知 $D^{(J)}$ 满足

$$\mathcal{B}_k^T \mathcal{A}_k^{-1} \mathcal{B}_k D^{(J)} = \mathcal{B}_k^T \mathcal{A}_k^{-1} \mathcal{F}^{(J)}.$$

因为 $\mathcal{B}_k$ 是单射的，矩阵 $\mathcal{B}_k^T \mathcal{A}_k^{-1} \mathcal{B}_k$ 是对称正定的，因此可逆，因为对于所有 $Q \in \mathbb{R}^{J+1} \setminus \{0\}$，我们有

$$\mathcal{B}_k^T \mathcal{A}_k^{-1} \mathcal{B}_k Q \cdot Q = \mathcal{A}_k^{-1} \mathcal{B}_k Q \cdot \mathcal{B}_k Q \ge \frac{1}{\lambda_M} |\mathcal{B}_k Q|^2 > 0$$

其中 $\lambda_M > 0$ 表示 $\mathcal{A}_k$ 的最大特征值。

压力可以解释为与不可压缩性相关的拉格朗日乘数。确实，受约束优化定理允许我们表征泛函

$$\mathcal{J} : \mathcal{Y} \in \mathbb{R}^{2J+1} \longmapsto \frac{1}{2} \mathcal{A}_k \mathcal{Y} \cdot \mathcal{Y} - \mathcal{F}^{(J)} \cdot \mathcal{Y}$$

在定义域上

$$\mathcal{C} = \{ \mathcal{Y} \in \mathbb{R}^{2J+1}, \mathcal{B}_k^T \mathcal{Y} = 0 \}.$$

定理 1.5 保证，以 $\mathcal{U}^{(J)}$ 为 $\mathcal{J}$ 在 $\mathcal{C}$ 上的极小化器，存在一个向量 $(p_{1/2}, \dots, p_{J+1/2}) = D^{(J)} \in \mathbb{R}^{J+1}$，使得

$$\nabla \mathcal{J}(\mathcal{U}^{(J)}) + \mathcal{B}_k D^{(J)} = 0.$$

因此我们得到 [2.50]。这一观察可以用*鞍点*的术语重新表述。

## 提议 2.9. 对 \((\mathscr{U}, P)\) 是 [2.50] 的解，当且仅当 \((\mathscr{U}, P)\) 是泛函

\(\mathscr{L}(\mathscr{V}, q) = \mathscr{J}(\mathscr{V}) + (q, \mathscr{B}_k^T \mathscr{V})\)

的鞍点，这意味着对于所有 \((\mathscr{V}, q)$，我们有 \(\mathscr{L}(\mathscr{U}, q) \le \mathscr{L}(\mathscr{U}, P) \le \mathscr{L}(\mathscr{V}, P)$。

### 证明.

设 \((\mathscr{U}, P)$ 为 [2.50] 的解。那么，我们有

\(\mathscr{L}(\mathscr{U}, P) = \mathscr{J}(\mathscr{U})\)

因为 \(\mathscr{B}_k^T \mathscr{U} = 0$。令 \(\mathscr{V} = \mathscr{U} + h$，因此

\(\mathscr{L}(\mathscr{V}, P) = \mathscr{J}(\mathscr{U}) + (\mathscr{A}_k \mathscr{U} - \mathscr{F}^{(J)}) \cdot h + \frac{1}{2} \mathscr{A}_k h \cdot h + P \cdot \mathscr{B}_k^T h \ge \mathscr{J}(\mathscr{U}) + (\mathscr{A}_k \mathscr{U} - \mathscr{F}^{(J)}) \cdot h + \mathscr{B}_k P \cdot h = \mathscr{J}(\mathscr{U}) = \mathscr{L}(\mathscr{U}, P).\)

此外，对于所有 \(q \in \mathbb{R}^{J+1}$，我们有

\(\mathscr{L}(\mathscr{U}, P) - \mathscr{L}(\mathscr{U}, q) = (P - q, \mathscr{B}_k^T \mathscr{U}) = 0.\)

这证明了 \((\mathscr{U}, P)$ 是 \(\mathscr{L}$ 的鞍点。

反之，设 \((\mathscr{U}, P)$ 为 \(\mathscr{L}$ 的鞍点。那么，对于所有 \(\mathscr{V} = \mathscr{U} + th\)，其中 \(t > 0\)，\(h \in \mathbb{R}^{2J+1}$，我们得到

\(\mathscr{L}(\mathscr{V}, P) - \mathscr{L}(\mathscr{U}, P) = t(\mathscr{A}_k \mathscr{U} + \mathscr{B}_k P - \mathscr{F}^{(J)}) \cdot h + \frac{t^2}{2} \mathscr{A}_k h \cdot h \ge 0.\)

我们将此关系除以 \(t$ 并令 \(t$ 趋于 0，得到

\((\mathscr{A}_k \mathscr{U} + \mathscr{B}_k P - \mathscr{F}^{(J)}) \cdot h \ge 0.\)

该关系对所有 \(h = \pm \eta \in \mathbb{R}^{2J+1}$ 成立，因此对于所有向量 \(\eta\)，我们有 \((\mathscr{A}_k \mathscr{U} + \mathscr{B}_k P - \mathscr{F}^{(J)}) \cdot \eta = 0$。这意味着 \((\mathscr{A}_k \mathscr{U} + \mathscr{B}_k P - \mathscr{F}^{(J)}) = 0$。最后，我们还对所有向量 \(q = P \pm \zeta \in \mathbb{R}^{J+1}$ 有 \(\mathscr{L}(\mathscr{U}, P) - \mathscr{L}(\mathscr{U}, q) = (P - q, \mathscr{B}_k^T \mathscr{U}) \ge 0$，这意味着 \(\mathscr{B}_k^T \mathscr{U} = 0$。我们已经证明了 \((\mathscr{U}, P)$ 是 [2.50] 的解。

换句话说，我们有 \(\mathscr{L}(\mathscr{U}, p) = \max_q \min_y \mathscr{L}(y, q) = \min_y \max_q \mathscr{L}(y, q)$。因此目标是对状态变量最小化 \(\mathscr{L}$ 并对乘数变量最大化它。一种方法是通过调整梯度法来定义 \((\mathscr{U}, P)$ 的近似。我们因此得到



Arrow-Hurwicz 算法：给定 $\mathcal{U}_0$ 和 $p_0$，我们构造由以下关系定义的序列

$$\mathcal{U}_{n+1} = \mathcal{U}_n - \varrho \left[ \mathcal{A}\mathcal{U}_n - \mathcal{F}^{(J)} + \mathcal{B}_k p_n \right], \quad p_{n+1} = p_n + \alpha \mathcal{B}_k^T \mathcal{U}_{n+1}.$$

给定 $\mathcal{U}_n, p_n$，我们沿方向 $\nabla_U \mathcal{L}(\mathcal{U}_n, p_n)$ 以步长 $\varrho$ “下降”来求得 $\mathcal{U}_{n+1}$，然后沿方向 $\nabla_p \mathcal{L}(\mathcal{U}_{n+1}, p_n)$ 以步长 $\alpha \varrho$ “上升”来求得 $p_{n+1}$。该算法依赖于两个参数 $\alpha, \varrho > 0$，它们必须满足某些条件以保证收敛。

## 定理 2.18

设 $\lambda_m > 0$ 为 $\mathcal{A}\mathcal{K}$ 的最小特征值。若

$$0 < \varrho < \frac{2\lambda_m}{\alpha \|\mathcal{B}_k^T\|^2 + \|\mathcal{A}\mathcal{K}\|^2},$$ [2.51]

则序列 $\left(\mathcal{U}_n, p_n\right)_{n \in \mathbb{N}}$ 收敛到 $(\mathcal{U}, P)$，即 [2.50] 的一个解。

### 证明

记 $e_n = \mathcal{U}_n - \mathcal{U}$ 和 $r_n = p_n - P$，它们满足 $e_{n+1} = (\mathbb{I} - \varrho \mathcal{A}\mathcal{K})e_n - \varrho \mathcal{B}_k r_n$ 和 $r_{n+1} = r_n + \alpha \mathcal{B}_k^T e_{n+1}$。由此可得

$$\|e_{n+1}\|^2 = (\mathbb{I} - \varrho \mathcal{A}\mathcal{K})e_n \cdot e_{n+1} - \varrho r_n \cdot \mathcal{B}_k^T e_{n+1}.$$

利用此关系计算

$$\|r_{n+1}\|^2 = \|r_n\|^2 + \alpha^2 \varrho^2 \|\mathcal{B}_k^T e_{n+1}\|^2 + 2\alpha \varrho r_n \cdot \mathcal{B}_k^T e_{n+1}$$
$$= \|r_n\|^2 + \alpha^2 \varrho^2 \|\mathcal{B}_k^T e_{n+1}\|^2 - 2\alpha \|e_{n+1}\|^2 + 2\alpha e_n \cdot ((\mathbb{I} - \varrho \mathcal{A}\mathcal{K})e_{n+1}.$$

柯西–施瓦茨不等式结合 $2ab \le a^2 + b^2$ 使得可以对

$$2e_n \cdot ((\mathbb{I} - \varrho \mathcal{A}\mathcal{K})e_{n+1} \le 2\|e_n\| \|(\mathbb{I} - \varrho \mathcal{A}\mathcal{K})e_{n+1}\| \le \|e_n\|^2 + \|(\mathbb{I} - \varrho \mathcal{A}\mathcal{K})e_{n+1}\|^2$$
$$\le \|e_n\|^2 + \|e_{n+1}\|^2 - 2\varrho \mathcal{A}\mathcal{K}e_{n+1} \cdot e_{n+1} + \varrho^2 \|\mathcal{A}\mathcal{K}e_{n+1}\|^2$$
$$\le \|e_n\|^2 + \|e_{n+1}\|^2 - 2\varrho \lambda_m \|e_{n+1}\|^2 + \varrho^2 \|\mathcal{A}\mathcal{K}\|^2 \|e_{n+1}\|^2$$

进行估计，这里我们使用了 $\mathcal{A}\mathcal{K}$ 是对称正定且 $\mathcal{A}\mathcal{K}\xi \cdot \xi \ge \lambda_m \|\xi\|^2$ 对所有 $\xi \in \mathbb{R}^{2J+1}$ 都成立的事实。因此，

$$\|r_{n+1}\|^2 + \alpha \|e_{n+1}\|^2 \le \|r_n\|^2 + \alpha \|e_n\|^2 + \alpha \varrho (\varrho \alpha \|\mathcal{B}_k^T\|^2 + \|\mathcal{A}\mathcal{K}\|^2 - 2\lambda_m) \|e_{n+1}\|^2.$$ [2.52]

当满足条件 (2.51) 时，最后一项起负向作用，使得序列 $\left(\|r_n\|^2 + \alpha \|e_n\|^2\right)_{n \in \mathbb{N}}$ 单调递减。显然，该序列由 0 下界界定。由此可知它收敛。在 [2.52] 中取极限，我们看到当 $n \to \infty$ 时，\(\|e_n\|\) 趋于 0。然后，关系 $e_{n+1} = (\mathbb{I} - \varrho \mathcal{A}\mathcal{K})e_n - \varrho \mathcal{B}_k r_n$ 蕴含 $\mathcal{B}_k r_n$ 也收敛于 0，最后，由于 $\mathcal{B}_k$ 是单射的，$r_n$ 收敛于 0。

该算法最吸引人的地方在于它不需要求解任何方程：连续迭代通过简单的矩阵乘法得到，无需求解大型线性系统。然而，条件 (2.51) 具有限制性。特别是，它蕴含 \(0 < \varrho < \frac{2\lambda_m}{\lambda_M^2}\)，其中 \(\lambda_M\) 表示对称矩阵 \(\mathscr{A}_k\) 的最大特征值。当离散点数增加时，这个上界趋于 0（它的行为类似于 \(J^4\)，参见图 2.46）：对于精细离散，我们必须取较小的 \(\varrho\) 值，从而进行大量迭代。

一种相当相似的方法是定义序列

\(\mathscr{A}_k \mathscr{U}_{n+1} = \mathscr{F}^{(J)} - \mathscr{B}_k p_n, \quad p_{n+1} = p_n + \rho \mathscr{B}_k^T \mathscr{U}_{n+1}.\) [2.53]

这里，给定已知 $\mathscr{U}_n, p_n$，我们将 $\mathscr{U}_{n+1}$ 确定为 $\mathscr{U} \mapsto \mathscr{L}(\mathscr{U}, p_n)$ 的极小化器，然后使用梯度算法的一个步长更新 $p_{n+1}$（沿着 $\nabla_p \mathscr{L}(\mathscr{U}_{n+1}, p_n)$ 的方向，步长为 $\varrho$）。现在只有一个参数 $\varrho > 0$。然而，该方法每次迭代都需要求解一个线性系统。一方面，这些系统的规模相对于 (2.50) 有所减小；另一方面，矩阵 $\mathscr{A}_k$ 的结构可能比完整系统 [2.50] 更有利，从而能够使用更高效的求解方法。这些评论促使引入 Uzawa 迭代算法 [2.53]。

## 定理 2.19

设 $\lambda_m > 0$ 为 $\mathscr{A}_k$ 的最小特征值。若

\(0 < \varrho < \frac{2\lambda_m}{\|\mathscr{B}_k\|^2},\) [2.54]

则由 (2.53) 定义的序列 $(\mathscr{U}_n, p_n)_{n \in \mathbb{N}}$ 收敛到 $(\mathscr{U}, P)$，即 [2.50] 的一个解。

### 证明

写 $e_n = \mathscr{U}_n - \mathscr{U}$ 和 $r_n = p_n - P$，我们有

\(\mathscr{A}_k e_{n+1} + \mathscr{B}_k r_n = 0, \quad r_{n+1} = r_n + \rho \mathscr{B}_k^T e_{n+1}.\)

由此可得

$$\|r_{n+1}\|^2 = \|r_n\|^2 + \rho^2 \|\mathscr{B}_k^T e_{n+1}\|^2 + 2\rho \mathscr{B}_k^T e_{n+1} \cdot r_n$$
$$= \|r_n\|^2 + \rho^2 \|\mathscr{B}_k^T e_{n+1}\|^2 + 2\rho e_{n+1} \cdot \mathscr{B}_k r_n$$
$$= \|r_n\|^2 + \rho^2 \|\mathscr{B}_k^T e_{n+1}\|^2 - 2\rho \mathscr{A}_k e_{n+1} \cdot e_{n+1}.$$

我们由此得到以下估计：

$$\|r_{n+1}\|^2 \le \|r_n\|^2 - \rho(2\lambda_m - \rho\|\mathscr{B}_k^T\|^2)\|e_{n+1}\|^2. \quad [2.55]$$

条件 [2.54] 确保序列 $\|r_n\|^2$ 单调递减，因此具有正或零的极限。在 (2.55) 中令 $n \to \infty$，我们得到 $\lim_{n \to \infty} \|e_n\| = 0$。由于序列 $(p_n)_{n \in \mathbb{N}}$ 有界，它至少有一个极限为 $\bar{p}$ 的收敛子序列，回到 [2.53]，我们有 $\mathscr{A}_k \mathcal{U} + \mathscr{B}_k \bar{p} = \mathscr{F}^{(J)}$。通过回忆 (2.50) 解的唯一性来得出结论：$\bar{p} = P$ 且整个序列收敛于该极限。

另一种方法可以避免引入向量 $P$，它通过惩罚法处理约束。设 $0 < \varepsilon \ll 1$ 为一个给定参数，在实践中设计为“小”。我们确定 $\mathcal{U}_\varepsilon$，作为泛函在 $\mathbb{R}^{2J+1}$ 上的一个极小化器

$$\mathcal{V} \longmapsto \mathcal{J}(\mathcal{V}) + \frac{1}{2\varepsilon} \|\mathcal{B}_k^T \mathcal{V}\|^2.$$

注意，这个泛函 $\mathcal{J}$ 是严格凸的，$\mathcal{U}_\varepsilon$ 是 $\mathcal{J}$ 的一个临界点：它使 $\nabla \mathcal{J}$ 为零，因此是线性系统

$$\mathcal{A}_k \mathcal{U}_\varepsilon + \frac{1}{\varepsilon} \mathcal{B}_k \mathcal{B}_k^T \mathcal{U}_\varepsilon = \mathcal{F}^{(J)}. \quad [2.56]$$

的一个解。

该方法的价值由以下陈述给出。

## 定理 2.20

当 $\varepsilon \to 0$ 时，$\mathcal{U}_\varepsilon$ 在 $\mathbb{R}^{2J+1}$ 中收敛到 $\mathcal{U}$，并且存在一个 $P \in \mathbb{R}^{J+1}$，使得 $(\mathcal{U}, P)$ 是 (2.50) 的一个解。

### 证明

我们计算 [2.56] 与 $\mathcal{U}_\varepsilon$ 的标量积。使用柯西–施瓦茨不等式，我们得到

$$\mathcal{A}_k \mathcal{U}_\varepsilon \cdot \mathcal{U}_\varepsilon + \frac{1}{\varepsilon} \mathcal{B}_k \mathcal{B}_k^T \mathcal{U}_\varepsilon \cdot \mathcal{U}_\varepsilon = \mathcal{F}^{(J)} \cdot \mathcal{U}_\varepsilon \le \|\mathcal{F}^{(J)}\| \|\mathcal{U}_\varepsilon\|.$$





如上文所述，\(\mathcal{A}_k\) 是对称正定的，而 \(\mathcal{B}_k \mathcal{B}_k^T\) 是对称半正定的：对于所有 \(\xi \in \mathbb{R}^{2J+1} \setminus \{0\}\)，我们有 \(\mathcal{A}_k \xi \cdot \xi \ge \lambda_m |\xi|^2\) 且 \(\mathcal{B}_k \mathcal{B}_k^T \xi \cdot \xi \ge 0\)。由此可见，序列 \((\mathcal{W}_k)_{k \ge 0}\) 是有界的：\(\|\mathcal{W}_k\| \le \frac{\|\mathcal{F}^{(J)}\|}{\lambda_m}\)。我们可以提取一个收敛子序列：\(\lim_{k \to \infty} \mathcal{W}_{\varepsilon_k} = \mathcal{W}\)。在 (2.56) 中取极限，我们得到

\(\varepsilon_k(\mathcal{A}_k U_{\varepsilon_k} - \mathcal{F}^{(J)}) + \mathcal{B}_k \mathcal{B}_k^T U_{\varepsilon_k} = 0 \xrightarrow{k \to \infty} \mathcal{B}_k \mathcal{B}_k^T U = 0\)

所以 \(U \in \text{Ker}(\mathcal{B}_k \mathcal{B}_k^T)\)。现在，\(\mathcal{B}_k \mathcal{B}_k^T U \cdot U = \mathcal{B}_k^T U \cdot \mathcal{B}_k^T U = \|\mathcal{B}_k^T U\|^2\)，所以 \(U \in \text{Ker}(\mathcal{B}_k^T)\)：极限满足所需的不可压缩性约束。令 \(\mathcal{Y} \in \mathbb{R}^{2J+1}\)，使得 \(\mathcal{B}_k^T \mathcal{Y} = 0\)。我们有

\(0 = (\mathcal{A}_k U_{\varepsilon_k} + \frac{1}{\varepsilon_k} \mathcal{B}_k \mathcal{B}_k^T U_{\varepsilon_k} - \mathcal{F}^{(J)}) \cdot \mathcal{Y} = 0 + (\mathcal{A}_k U_{\varepsilon_k} - \mathcal{F}^{(J)}) \cdot \mathcal{Y} \xrightarrow{k \to \infty} (\mathcal{A}_k U - \mathcal{F}^{(J)}) \cdot \mathcal{Y} = 0.\)

因此，极限 \(\mathcal{Y}\) 满足 \((\mathcal{A}_k U - \mathcal{F}^{(J)}) \in \text{Ker}(\mathcal{B}_k^T)^\perp = \text{Ran}(\mathcal{B}_k)\)。由于我们已经证明系统 \(\mathcal{A}_k U + \mathcal{B}_k P = \mathcal{F}^{(J)}\)，\(\mathcal{B}_k^T U = 0\) 有唯一解，因此整个序列 \((\mathcal{W}_k)_{k \ge 0}\) 收敛。

在实践中，这种方法尽管可能高效，但会导致两类困难，两者都与它们依赖于参数 \(\varepsilon > 0\) 这一事实有关。一方面，惩罚参数的作用相对于离散化参数不易分析。另一方面，我们可以看到，底层系统的矩阵

\(\mathcal{A}_\varepsilon = \mathcal{A}_k + \frac{1}{\varepsilon} \mathcal{B}_k \mathcal{B}_k^T\)

条件数较差。确实，矩阵 \(\mathcal{A}_\varepsilon\) 是对称正定的，其条件数由极端特征值的比值给出。\(\mathcal{A}_\varepsilon\) 的最大特征值由

\(\Lambda_\varepsilon = \max_{\mathcal{Y} \neq 0} \frac{\mathcal{A}_\varepsilon \mathcal{Y} \cdot \mathcal{Y}}{\|\mathcal{Y}\|^2} \ge \frac{1}{\varepsilon} \max_{\mathcal{Y} \neq 0} \frac{\mathcal{B}_k \mathcal{B}_k^T \mathcal{Y} \cdot \mathcal{Y}}{\|\mathcal{Y}\|^2} = \frac{\mu}{\varepsilon}\)

给出，其中 \(\mu\) 是对称矩阵 \(\mathcal{B}_k \mathcal{B}_k^T\) 的最大特征值。然而，我们也注意到，对于所有 \(\mathcal{Y} \neq 0\) 且满足 \(\mathcal{B}_k^T \mathcal{Y} = 0\) 的情况，我们有

\(\frac{\mathcal{A}_\varepsilon \mathcal{Y} \cdot \mathcal{Y}}{\|\mathcal{Y}\|^2} = \frac{\mathcal{A}_k \mathcal{Y} \cdot \mathcal{Y}}{\|\mathcal{Y}\|^2} \le \max_{\mathcal{Y} \neq 0, \mathcal{B}_k^T \mathcal{Y} = 0} \frac{\mathcal{A}_k \mathcal{Y} \cdot \mathcal{Y}}{\|\mathcal{Y}\|^2} = \sigma.\)

由此可见，\(\mathcal{A}_\varepsilon\) 的最小特征值满足

\[
\lambda_\varepsilon = \min_{\mathcal{Y} \neq 0} \frac{\mathcal{A}_\varepsilon \mathcal{Y} \cdot \mathcal{Y}}{\|\mathcal{Y}\|^2} \le \min_{\mathcal{Y} \neq 0, \mathcal{B}_k^T \mathcal{Y} = 0} \frac{\mathcal{A}_\varepsilon \mathcal{Y} \cdot \mathcal{Y}}{\|\mathcal{Y}\|^2} \le \sigma.
\]

由此可见，

\[
\text{cond}(\mathcal{A}_\varepsilon) = \frac{\Lambda_\varepsilon}{\lambda_\varepsilon} \ge \frac{\mu}{\varepsilon \sigma}.
\]

为了适当近似约束，我们必须取较小的 \(\varepsilon\) 值；然而，决定近似解 \(\mathcal{W}_\varepsilon\) 的线性系统的条件数会变差。这一困难在图 2.48 中得到说明。

我们在 \(0 < x < 2\) 且 \(k = 3\) 的情况下对这些方法进行了数值测试。施加的力由

\[
f(x) = 2 \sin(x), \quad g(x) = \cos(3x + 0.08).
\]

给出。图 2.41 通过直接求解线性系统得到。考虑到此次模拟的条件（200 个离散化点），条件数约为 \(8 \cdot 10^4\)。图 2.42-2.44 显示了速度场 \((U(x,y), V(x,y))\) 和压力场 \(P(x,y)\)。图 2.45 显示了速度场；我们清楚地看到形成了“涡旋”，它们向相反方向旋转（对于此图，\(k = 3\)；结构的数量明显取决于参数 \(k\)）。使用 Arrow-Hurwicz 算法，我们得到类似的曲线，例如参数 \(\varrho = 3 \cdot 10^{-5}\) 和 \(\alpha = 1.1/\varrho\)。注意，\(\varrho\) 必须足够小以确保收敛；如果我们试图使用较大的参数进行模拟，计算将不稳定并可能导致离群值。这一现象的解释是，当网格更精细时，条件 [2.51] 变得更加严格，如图 2.46 中 \(\mathcal{A}_\varepsilon\) 范数的演变所示。使用这些参数，我们得到一个解，使得相对误差 \(\frac{\|\mathcal{A}_\varepsilon \mathcal{W}_{n+1} - \mathcal{B}_k \mathcal{P}_n\|}{\|\mathcal{A}_\varepsilon \mathcal{W}_{n+1}\|}\) 和离散散度的范数 \(\|\mathcal{B}_k \mathcal{W}_{n+1}\|\) 小于 \(10^{-5}\)，大约在 33000 次迭代内。使用相同的停止准则，Uzawa 算法在 \(\varrho = 1.1\) 时用 18 次迭代给出结果。因此，即使每次迭代都需要求解线性系统，该算法也更快。图 2.47 显示了使用惩罚方法（\(\varepsilon = (10^{-2})^k\)，\(k\) 从 1 变化到 6）得到的速度场。图 2.48 显示了当 \(\varepsilon \to 0\) 时条件数的恶化，而不可压缩性条件得到更好的满足。这一讨论清楚地表明，数值方法的选择及其实际效率的评估依赖于微妙的论证。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_276_0.png)

图 2.41. Stokes 问题的模拟（200 个离散化点）。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_276_1.png)

图 2.42. Stokes 问题的模拟（200 个离散化点）：速度场的水平分量。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_277_0.png)

图 2.43. Stokes 问题的模拟（200 个离散化点）：速度场的垂直分量。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_277_1.png)

图 2.44. Stokes 问题的模拟（200 个离散化点）：压力场。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_278_0.png)

图 2.45. Stokes 问题的模拟：速度场（k = 1）

![](img/37e215dcb7e89ca3a6f4fef860ad1174_278_1.png)

图 2.46. \(\omega_h\) 范数随离散化点数 J 的变化。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_279_0.png)

图 2.47. 使用不同 \(\varepsilon\) 值的惩罚方法得到的速度场。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_279_1.png)

图 2.48. 惩罚线性系统的条件数和速度场散度作为 \(\varepsilon\) 的函数。





# 偏微分方程数值模拟：时间相关问题

> 没有攻不破的要塞，只有进攻不力的堡垒。
> 皮埃尔·肖德尔洛·德拉克洛
> 《危险的关系》

## 3.1. 扩散方程

我们关注一维空间热方程的数值近似，

\(\partial_t u = \kappa \partial_{xx}^2 u + f.\) [3.1]

当问题涉及全空间（\(x \in \mathbb{R}\)）时，可以通过傅里叶变换简单求解（参见 [GOU 11, section 6.4]）；令 \(u_{\text{init}}\) 为 [3.1] 的初始值，则得到

\(u(t, x) = H(t)u_{\text{init}}(x) + \int_0^t H(t-s)f(s,x) \, ds\)

其中 \(t \mapsto H(t)\) 表示由下式定义的算符族

\(H(t)v(x) = \int_{\mathbb{R}} \frac{1}{\sqrt{4\pi\kappa t}} \exp \left( - \frac{|x-y|^2}{4\kappa t} \right) v(y) \, dy.\)

特别是，我们很容易建立：

**提议 3.1.** – 若 \( u_{\text{init}} \ge 0 \) 且 \( f \ge 0 \)，则 \( u \ge 0 \)。

若 \( f = 0 \)，则 \( t \mapsto u(t, \cdot) \) 在 \( [0, \infty) \) 上连续，取值于 \( L^2(\mathbb{R}) \)，并且对于所有 \( 0 < t < T < \infty \)，甚至有 \( u \in C^\infty(]t, T[ \times \mathbb{R}) \)。

**注 3.1.** – 扩散–反应问题的分析，如下类型

\(\partial_t u = \partial_{xx}^2 u + F(u)\)

可能会令人惊讶。借助巴拿赫定理，迭代方案可以证明在足够短的时间区间内存在唯一解。然而，我们可以确信，在这样的问题中，热方程 \(\partial_t u = \partial_{xx}^2 u\) 的正则化效应与常微分方程 \( u'(t) = F(u(t)) \) 的“爆炸”效应之间存在竞争。关于这个迷人话题的更多信息可见 [GIG 85, WEI 85] 以及更近期的 [MER 98]。

该方程的数值分析结合了静态问题（无穷维范数的选择）的困难以及与时间演化相关的稳定性问题。我们能想象的最简单方案，对时间导数采用显式欧拉型离散化，对扩散算子 \( \partial_{xx}^2 \) 采用步长 \( \Delta x > 0 \) 的均匀网格有限差分离散化。我们由此定义一个序列 \( u_j^n \) 为

\( u_j^0 = u_{\text{init}}(j\Delta x), \quad u_j^{n+1} = u_j^n + \kappa \frac{\Delta t}{\Delta x^2}(u_{j+1}^n - 2u_j^n + u_{j-1}^n) + f_j^{n+1}, \)

其中 \( f_j^{n+1} = f((n+1)\Delta t, j\Delta x) \)。

**引理 3.1.** – 我们定义方案 [3.2] 的一致性误差为

\(\varepsilon_j^{n+1} = \frac{u((n+1)\Delta t, j\Delta x) - u(n\Delta t, j\Delta x)}{\Delta t} - \kappa \frac{u(n\Delta t, (j+1)\Delta x) - 2u(n\Delta t, j\Delta x) + u(n\Delta t, (j-1)\Delta x)}{\Delta x^2} - f((n+1)\Delta t, j\Delta x)\)

其中 \( (t, x) \mapsto u(t, x) \) 为 [3.1] 的解。因此，存在常数 \( C > 0 \)，使得

\( |e_j^n| \le C(\Delta t + \Delta x^2). \)

该陈述中出现的常数 \( C \) 取决于最终时间 \( 0 < T < \infty \) 以及 \( u \) 对 \( x \) 和 \( t \) 的导数的无穷范数，阶数相对较高。我们将看到，稳定性分析在很大程度上取决于所使用的范数。下面的例子表明，如果不采取足够的预防措施，可能会得到荒谬的数值近似。我们取初始值：若 \( j \notin \{j_0, ..., j_0 + k_0\} \) 则 \( u_j^0 = 0 \)，若 \( j \in \{j_0, ..., j_0 + k_0\} \) 则 \( u_j^0 = 1 \)，并且此外 \( f = 0 \)。数值条件满足 \( \kappa \Delta t = \Delta x^2 \)。换句话说，我们有

\(u_j^{n+1} = u_{j+1}^n + u_{j-1}^n - u_j^n\).

数值解由以下表格描述：

| n | 值 |
|---|--------|
| 0 | 0 0 0 0 1 1 1 1 1 ... 1 1 1 1 1 0 0 0 0 0 |
| 1 | 0 0 0 1 0 1 1 1 1 ... 1 1 1 1 0 1 0 0 0 0 |
| 2 | 0 0 1 -1 1 2 0 1 1 1 ... 1 1 1 0 2 -1 1 0 0 |
| 3 | 0 1 -2 4 -3 3 0 1 1 ... 1 1 0 3 -3 4 -2 1 0 |
| 4 | 1 -3 7 -9 10 -6 4 0 1 ... 1 0 4 -6 10 -9 7 -3 1 |

这一结果显然是荒谬的，分析表明解 \(u(t, x)\) 的取值在 [0, 1] 之间。我们将看到，数值参数 \(\Delta t\) 和 \(\Delta x\) 必须满足某些条件，方案 [3.2] 才能给出有意义的结果。

### 3.1.1. \(L^2\) 稳定性（冯·诺依曼分析）和 \(L^\infty\) 稳定性：收敛性

为了研究冯·诺依曼稳定性，我们必须将问题限制为具有周期条件的问题。我们考虑在 \(\mathbb{R}\) 上应用方程 (3.1)，并满足条件 \(u(t, x) = u(t, x + 2\pi)\)。显然，\(f\) 也受此周期约束。线段 \([0, 2\pi]\) 由均匀划分离散化

\(0 < \Delta x < ... < (J+1)\Delta x = 2\pi.\)

对应于算子 \(\frac{\partial^2}{\partial x^2}\) 的有限差分矩阵写成如下形式

![](img/37e215dcb7e89ca3a6f4fef860ad1174_282_0.png)

方案 [3.2] 采用矩阵形式

\(\frac{1}{\Delta t}(U^{n+1} - U^n) = \kappa A_h U^n + F^{n+1},\)

其中 \(F^{n+1}\) 是分量为 \(f_1^{n+1}, \dots, f_J^{n+1}\) 的向量。我们将由 (3.2) 定义的序列 \(u_j^n\) 与在 \([0, 2\pi]\) 上的函数序列关联起来，由

\(x \mapsto u^n(x) = \sum_{j=0}^J u_j^n \mathbf{1}_{\Delta x \le x < (j+1)\Delta x}(x)\)

给出，并将其以 \(2\pi\)-周期性扩展到 \(\mathbb{R}\)。我们记 \(L_\#^2\) 为函数 \(g : \mathbb{R} \to \mathbb{R}\) 的集合，这些函数是 \(2\pi\)-周期的，并满足

\(\|g\|_{L_\#^2}^2 = \int_0^{2\pi} |g(y)|^2 dy < \infty.\)

因此，我们注意到

\(\|u^n\|_{L_\#^2}^2 = \Delta x \sum_{j=0}^J |u_j^n|^2.\)

**定义 3.1.** – 我们称方案 [3.2] 为 \(L^2\)-稳定，如果有

\(\|u^n\|_{L_\#^2} \le \|u^0\|_{L_\#^2} + \Delta t \sum_{m=1}^n \|F^m\|_{L_\#^2}.\)

**注 3.2.** – 量 \(\Delta t \sum_{m=1}^n \|F^m\|_{L_\#^2}\) 可以解释为阶梯函数

\(\sum_{m=1}^n \|F^m\|_{L_\#^2} \mathbf{1}_{(m-1)\Delta t \le t < m\Delta t}.\)

的 \(L^1(0, (n+1)\Delta t)\) 范数。

因此，\(L^2\) 稳定性的定义是自然的，因为它表现为能量估计的离散版本

\(\frac{1}{2} \frac{d}{dt} \int_0^{2\pi} |u(t,x)|^2 \, dx + \kappa \int_0^{2\pi} |\partial_x u(t,x)|^2 \, dx = \int_0^{2\pi} f(t,x)u(t,x) \, dx\)
\(\le \left( \int_0^{2\pi} |f(t,x)|^2 \, dx \right)^{1/2} \left( \int_0^{2\pi} |u(t,x)|^2 \, dx \right)^{1/2}.\)

我们将此关系解释为 \(\sqrt{\int_0^{2\pi} |u(t,x)|^2 dx}\) 的微分不等式，并在积分后得到

\(\sqrt{\int_0^{2\pi} |u(t,x)|^2 dx} \le \sqrt{\int_0^{2\pi} |u(0,x)|^2 dx} + \int_0^t \sqrt{\int_0^{2\pi} |f(t,x)|^2 dx} \, ds.\)

该准则导出了时间步长 \(\Delta t\) 和空间步长 \(\Delta x\) 之间的约束。我们首先回顾

\(\|u^n\|_{L^2}^2 = \sum_{j=0}^J \int_{j\Delta x}^{(j+1)\Delta x} |u_j^n|^2 \, dx = \Delta x \sum_{j=0}^J |u_j^n|^2.\)

然后，利用帕塞瓦尔定理，我们可以用傅里叶系数表示 \(L^2\) 范数：对于 \(g \in L_\#^2\)，我们设

\(\widehat{g}(k) = \frac{1}{2\pi} \int_0^{2\pi} g(x) e^{-ikx} \, dx\)

并且有 \(\|g\|_{L_\#^2}^2 = \sum_{k \in \mathbb{Z}} |\widehat{g}(k)|^2\)。另一方面，我们有

\(2\pi \widehat{u^{n+1}}(0) = \Delta x \sum_{j=0}^J u_j^n + \Delta t \Delta x \sum_{j=0}^J F_j^{n+1} = 2\pi \left( \widehat{u^n}(0) + \Delta t \widehat{F^{n+1}}(0) \right)\)

另一方面，对于 \(k \neq 0\)

\(\begin{aligned} 2\pi \widehat{u^n}(k) &= \sum_{j=0}^J u_j^n \int_{j\Delta x}^{(j+1)\Delta x} e^{-ikx} \, dx = \sum_{j=0}^J u_j^n \frac{e^{-i(j+1)k\Delta x} - e^{-ijk\Delta x}}{-ik} \\ &= \sum_{j=0}^J u_j^n e^{-i(j+1/2)k\Delta x} \frac{2\sin(k\Delta x/2)}{k}. \end{aligned}\)

因此，方案 [3.2] 导出

\(\begin{aligned} \widehat{u^{n+1}}(k) &= \sum_{j=0}^J e^{-i(j+1/2)k\Delta x} \frac{2\sin(k\Delta x/2)}{k} \\ &\times \left( u_j^n + \kappa \frac{\Delta t}{\Delta x^2} (u_{j+1}^n - 2u_j^n + u_{j-1}^n) + \Delta t F_j^{n+1} \right) \end{aligned}\)



= \sum_{j=0}^J e^{-i(j+1/2)k\Delta x} \frac{2 \sin(k\Delta x/2)}{k} u_j^n \left(1 + \kappa \frac{\Delta t}{\Delta x^2} (e^{-ik\Delta x} - 2 + e^{ik\Delta x})\right) + \Delta t \sum_{j=0}^J e^{-i(j+1/2)k\Delta x} \frac{2 \sin(k\Delta x/2)}{k} F_j^{n+1}.

我们令

M(k) = \left(1 + \kappa \frac{\Delta t}{\Delta x^2} (e^{-ik\Delta x} - 2 + e^{ik\Delta x})\right)

一个称为格式 [3.2] 的*放大因子*的量，使得

\widehat{u^{n+1}}(k) = \frac{M(k)}{2\pi} \sum_{j=0}^J e^{-i(j+1/2)k\Delta x} \frac{2 \sin(k\Delta x/2)}{k} u_j^n + \frac{\Delta t}{2\pi} \sum_{j=0}^J e^{-i(j+1/2)k\Delta x} \frac{2 \sin(k\Delta x/2)}{k} F_j^{n+1} = M(k)\widehat{u^n}(k) + \Delta t \widehat{F^{n+1}}(k).

然而，我们注意到

M(k) = 1 - 2\kappa \frac{\Delta t}{\Delta x^2} + 2\kappa \frac{\Delta t}{\Delta x^2} \cos(k\Delta x) = 1 - 4 \frac{\Delta t}{\Delta x^2} \sin^2(k\Delta x/2).

因此，我们有

1 - 4\kappa \frac{\Delta t}{\Delta x^2} \le M(k) \le 1

且当 $2\kappa \frac{\Delta t}{\Delta x^2} \le 1$ 时，对所有 $k$ 都满足条件 $|M(k)| \le 1$。在满足该条件下，可得

\|\widehat{u^{n+1}}\|_\varrho \le \|M\widehat{u^n}\|_\varrho + \Delta t \|\widehat{F^{n+1}}\|_\varrho \le \|\widehat{u^n}\|_\varrho + \Delta t \|\widehat{F^{n+1}}\|_\varrho

由此我们得出

\|\widehat{u^n}\|_\varrho \le \|\widehat{u^0}\|_\varrho + \Delta t \sum_{m=1}^n \|\widehat{F^m}\|_\varrho.

我们由此建立了以下结果。

## 提议 3.2.– 在稳定性条件下，格式 [3.2] 是 $L^2$-稳定的

$2\kappa \frac{\Delta t}{\Delta x^2} \le 1.$ [3.4]

与常微分方程（ODEs）一样，我们将利用一致性与稳定性性质的结合可以证明数值格式收敛的原理，即数值解确实是连续问题解的近似，当时间和空间步长趋于 0 时。

## 定理 3.1.– 假设满足 [3.4]。我们令 $0 < T = (N + 1)\Delta t < \infty$。则可得

$\lim_{\Delta t \to 0, \Delta x \to 0} \left\{ \sup_{n \in \{0, \dots, N\}} \left( \Delta x \sum_{j=0}^J |u_j^n - u(n\Delta t, j\Delta x)|^2 \right) \right\} = 0.$

证明 – 我们注意到 [3.4] 意味着当 $\Delta x \to 0$ 时 $\Delta t \to 0$。我们还回顾到，时间迭代次数 $N$ 与最终时间 $T$ 和时间步长 $\Delta t$ 相关（正如空间离散点数 $J$ 与步长 $\Delta x$ 相关）。我们记 $e_j^n = u_j^n - u(n\Delta t, j\Delta x)$ 及 $e^n = (e_0^n, \dots, e_J^n)$，因此

$e^{n+1} = e^n + \Delta t(\kappa A_\# e^n + e^{n+1})$

其中 $e_j^n$ 为局部截断误差。稳定性意味着

$\|e^n\|_{L_\#^2} \le \|e^0\|_{L_\#^2} + \Delta t \sum_{m=1}^n \sqrt{\Delta x \sum_{j=0}^J |e_j^m|^2}.$

由于 $e^0 = 0$，一致性估计导致不等式

$\|e^n\|_{L_\#^2}^2 \le n \Delta t C (\Delta t + \Delta x^2) \le CT (\Delta t + \Delta x^2).$

在此陈述及随后的陈述中，我们必须始终注意：最终时间 $T$ 和域的大小（此处等于 1）是固定的，而数值参数（步长 $\Delta t$、$\Delta x$ 与迭代次数 $N$ 和离散点数 $J$）通过关系式 $N\Delta t = T$ 和 $(J+1)\Delta x = 1$ 相互关联。

我们已经看到，连续问题 [3.1] 满足最大原理：若 $f = 0$ 且初值满足 $0 \le u_{\text{init}} \le M < \infty$，则解也满足同样的性质，因为对所有 $(t, x)$ 都有 $0 \le u(t, x) \le M$。我们希望找出对 $\Delta t$ 和 $\Delta x$ 的条件，以保持这一性质。我们将由此推导出 $L^\infty$ 范数收敛的估计。

## 定义 3.2.– 我们称格式 [3.2] 是 \(L^\infty\)-稳定的，如果对于所有 \(j\) 给定 \(0 \le u_j^0 \le M < \infty\) 和 \(f_j^n = 0\)，则对所有 \(n, j \in \mathbb{N}\) 都有 \(0 \le u_j^n \le M\)。

我们将 [3.2] 重写为如下形式

\(u_j^{n+1} = \left( 1 - 2\kappa \frac{\Delta t}{\Delta x^2} \right) u_j^n + \kappa \frac{\Delta t}{\Delta x^2} (u_{j+1}^n + u_{j-1}^n),\)

这样，条件 \(2\kappa \frac{\Delta t}{\Delta x^2} \le 1\) 表明 \(u_j^{n+1}$ 是 \(u_j^n, u_{j+1}^n$ 和 \(u_{j-1}^n$ 的凸组合。

## 提议 3.3.– 在条件 [3.4] 下，格式 [3.2] 是 \(L^\infty\)-稳定的。

## 定理 3.2.– 假设 [3.4]。那么，格式 [3.2] 是收敛的，即在固定 \(0 < T = N \Delta t < \infty$ 时，有

\(\lim_{\Delta t \to 0, \Delta x \to 0} \left( \sup_{n \in \{0, ..., N\}, j} |u_j^n - u(n \Delta t, j \Delta x)| \right) = 0.\)

证明 – 我们再次使用 \(e_j^n = u_j^n - u(n \Delta t, j \Delta x)\) 和关系式

\(\frac{e_j^{n+1} - e_j^n}{\Delta t} - \kappa \frac{e_{j+1}^n - 2e_j^n + e_{j-1}^n}{\Delta x^2} = -\epsilon_j^{n+1}\)

即局部截断误差，或

\(e_j^{n+1} = \left( 1 - 2\kappa \frac{\Delta t}{\Delta x^2} \right) e_j^n + \kappa \frac{\Delta t}{\Delta x^2} (e_{j+1}^n + e_{j-1}^n) + \Delta t \epsilon_j^{n+1}.\)

根据 [3.4]，有 \(1 - 2\kappa \frac{\Delta t}{\Delta x^2} \ge 0$，由此得出不等式

\(|e_j^{n+1}| \le \left( (1 - 2\kappa \frac{\Delta t}{\Delta x^2}) \sup_\ell |e_\ell^n| + 2\kappa \frac{\Delta t}{\Delta x^2} \sup_k |e_k^n| + \Delta t |e_j^{n+1}| \right.\)
\(\le \sup_\ell |e_\ell^n| + C \Delta t (\Delta t + \Delta x^2)\)

利用一致性估计。由此可得

\(|e_j^n| \le \sup_\ell |e_\ell^0| + C n \Delta t (\Delta t + \Delta x^2) \le \sup_\ell |e_\ell^0| + CT (\Delta t + \Delta x^2).\)

更一般地，稳定性条件 (3.4) 也可以借助对应离散问题的线性系统矩阵的谱性质来解释。为此，我们回顾以下陈述。

## 引理 3.2.– 若 \(A\) 的特征值模小于或等于 1，且模为 1 的特征值是半单态的，则序列 \((A^k)_{k \in \mathbb{N}}$ 有界。

证明 – 该证明使用矩阵 \(A$ 的若尔当分解 \(A = PJP^{-1}$，其中矩阵 \(J$ 由 \(r$ 个形式为下面的对角块组成

![](img/37e215dcb7e89ca3a6f4fef860ad1174_288_0.png)

对于给定的特征值 \(\lambda$，分解中这些块的数量对应于 \(\lambda$ 的几何重数，而这些块的维数 \(q$ 之和给出代数重数。当 \(\lambda$ 是半单态时，该特征值的若尔当分解中没有幂零部分，我们可以将对应于 \(\lambda$ 的块重写为纯对角形式。因此我们有 \(A^k = PJ^kP^{-1}$，其中对于足够大的 \(k$，\(J^k$ 由形式为下面的对角块组成

![](img/37e215dcb7e89ca3a6f4fef860ad1174_288_1.png)

其中 \(C_k^p = \frac{k!}{p!(k-p)!}$，且 \(p$ 小于 \(A$ 的维数 \(N$。若 \(|\lambda| < 1$，该矩阵的元素在 \(k \to \infty$ 时趋向于 0。对于半单态的 \(|\lambda|$ 且 \(\lambda = 1$，相应的若尔当块也是有界的，因为它没有幂零分量。\(\square\)

该陈述还使我们能够在条件 [3.4] 下建立格式 [3.2] 的稳定性。在狄利克特条件下，问题写成矩阵形式 \(U_{k+1} = (1 + \kappa \Delta t A) U_k$，其中

\(A = \frac{1}{\Delta x^2}\)

| -2 | 1 | 0 | \(\cdots\) | 0 | 0 |
|---|---|---|---|---|---|
| 1 | | | | | 0 |
| 0 | | | | | 0 |
| \(\vdots\) | | | | | \(\vdots\) |
| 0 | | | | | 1 |
| 0 | 0 | \(\cdots\) | 0 | 1 | -2 |

[3.5]

定义稳定性的一种方法是要求 \((I + \kappa \Delta t A)^k$ 对 \(k \in \mathbb{N}$ 保持一致有界。我们已经看到，\((I + \kappa \Delta t A)$（其中 \(\Delta x = 1/(J + 1)$）的特征值为

\(1 - 4\kappa \Delta t(J + 1)^2 \sin^2 \left( \frac{k\pi}{2(J+1)} \right)\)

对 \(k \in \{1, ..., J\}$。当 \((I + \Delta t A)$ 的谱位于 \(]-1, +1[$ 内时

\(\kappa \Delta t \times (J + 1)^2 < \frac{1}{2}\)

这是一个确保该方法稳定性的条件。

### 3.1.2. 隐式格式

条件 [3.4] 确保了格式 [3.2] 的稳定性和收敛性，但非常严格：对于由 \(\Delta x$ 给定的给定空间精度，时间步长必须是 \(\Delta x^2$ 的阶，因此在达到固定最终模拟时间 \(T$ 所需的计算时间方面带来了显著的惩罚。借鉴常微分方程（ODEs）分析，我们可以通过使用隐式格式来放松这一约束。为此，我们现在使用以下格式构建数值近似 \(u_j^n$：

\(\begin{aligned} u_j^0 &= u_{init}(j \Delta x), \\ u_j^{n+1} &= u_j^n + \kappa \frac{\Delta t}{\Delta x^2} (u_{j+1}^{n+1} - 2u_j^{n+1} + u_{j-1}^{n+1}) + \Delta t f((n+1)\Delta t, j \Delta x). \end{aligned}\) [3.6]





如果问题被认为是在区间 \(x \in [0, 1]\) 上提出的，给定狄利克雷条件 \(u(0) = 0 = u(1)\)，这意味着向量 \(U^{n+1} = (u_1^{n+1}, ..., u_J^{n+1})\)，其中 \((j+1)\Delta x = 1\)，是通过求解线性系统得到的

\((I - \kappa \Delta t A) U^{n+1} = U^n + \Delta t F^{n+1},\)

其中矩阵 \(A\) 在 [3.5] 中定义。如果问题被认为具有周期条件，则线性系统写为

\((I - \kappa \Delta t A_\#) U^{n+1} = U^n.\)

与 \(A_\#\) 在 [3.3] 中定义。

此处的一致性误差定义为

\(\varepsilon_j^{n+1} = \frac{u((n+1)\Delta t, j\Delta x) - u(n\Delta t, j\Delta x)}{\Delta t}\)
\(- \kappa \frac{u((n+1)\Delta t, (j+1)\Delta x) - 2u((n+1)\Delta t, j\Delta x) + u((n+1)\Delta t, (j-1)\Delta x)}{\Delta x^2}\)
\(- \Delta t f((n+1)\Delta t, j\Delta x).\)

该方案关于时间为一阶精度，关于空间变量为二阶精度，因为 \(\varepsilon_j^n\) 满足

\(|\varepsilon_j^n| \le C(\Delta t + \Delta x^2)\)

（其中 \(C > 0\) 取决于 \(\|u\|_{C^4([0,T] \times [0, 2\pi])}\)）。让我们先来研究冯·诺依曼稳定性。

### 提议 3.4.- 方案 [3.6] 无条件 \(L^2\)-稳定。

### 证明.- 这次我们有

\(\widehat{u^n}(k) + \Delta t \widehat{F^{n+1}}(k)\)
\(= \sum_{j=0}^J e^{-i(j+1/2)k\Delta x} \frac{2 \sin(k\Delta x/2)}{k} \left(u_j^{n+1} - \kappa \frac{\Delta t}{\Delta x^2} (u_{j+1}^{n+1} - 2u_j^{n+1} + u_{j-1}^{n+1})\right)\)
\(= \sum_{j=0}^J e^{-i(j+1/2)k\Delta x} \frac{2 \sin(k\Delta x/2)}{k} u_j^{n+1} \left( 1 - \kappa \frac{\Delta t}{\Delta x^2} (e^{-ik\Delta x} - 2 + e^{ik\Delta x}) \right)\)
\(= \sum_{j=0}^J e^{-i(j+1/2)k\Delta x} \frac{2 \sin(k\Delta x/2)}{k} u_j^{n+1} \left( 1 + 4\kappa \frac{\Delta t}{\Delta x^2} \sin^2(k\Delta x/2) \right).\)

放大因子现在表示为

\(0 \le M(k) = \frac{1}{1 + 4\kappa \frac{\Delta t}{\Delta x^2} \sin^2(k\Delta x/2)} \le 1\)

并且我们有

\(\widehat{u^{n+1}}(k) = M(k)(\widehat{u^n}(k) + \Delta t \widehat{F^{n+1}}(k)).\)

我们立即从这个稳定性估计中得出结论。

至于显式方案，我们可以结合稳定性和一致性特性，并利用它们来求解方案的收敛性。

### 推论 3.1.– 方案 [3.6] 是收敛的，其含义是，对于固定的 $0 < T = N \Delta t < \infty$，我们有

\(\lim_{\Delta t \to 0, \Delta x \to 0} \left\{ \sup_{n \in \{0, \dots, N\}} \left( \Delta x \sum_{j=0}^J |u_j^n - u(n \Delta t, j \Delta x)|^2 \right) \right\}^{1/2} = 0.\)

为了建立关于 $L^\infty$ 范数的相同结果，我们将利用 \(\mathbb{I} - \kappa \Delta t A\) 是一个 \(M\)-矩阵这一事实（参见定义 2.3 和定理 2.7）。我们将利用这一点来推断方案 [3.6] 保持最大原理，是 \(L^\infty\)-稳定的，并且最终是收敛的。

### 提议 3.5.– 对于所有 $\Delta t, \Delta x > 0$，方案 [3.6] 具有以下性质：

- i) 如果 \( u_{init} \ge 0 \) 且 \( f \ge 0 \)，则对所有 \( n, j \)，\( u_j^n \ge 0 \)；
- ii) 如果 \( f = 0 \) 且 \( 0 \le u_{init} \le M \)，则对所有 \( n, j \)，\( 0 \le u_j^n \le M \)；
- iii) 该方案无条件 \( L^\infty-\)稳定：\( \sup_j |u_j^n| \le \sup_j |u_j^0| + n \Delta t \|f\|_\infty \)。

### 证明.- 点 i) 是 \(\mathbb{I} - \kappa \Delta t A\) 是一个 \(M\)-矩阵这一事实的直接结果。然后我们将方案写成如下形式

\(\left( 1 + 2\kappa \frac{\Delta t}{\Delta x^2} \right) u_j^{n+1} - \kappa \frac{\Delta t}{\Delta x^2} u_{j+1}^{n+1} - \kappa \frac{\Delta t}{\Delta x^2} u_{j-1}^{n+1} = u_j^n + \Delta t f((n+1)\Delta t, j\Delta x)\)

这导致

\(\left( 1 + 2\kappa \frac{\Delta t}{\Delta x^2} \right) \sup_j |u_j^{n+1}| \le \sup_k |u_k^n| + \Delta t \|f\|_\infty + 2\kappa \frac{\Delta t}{\Delta x^2} \sup_k |u_k^{n+1}|,\)

由此我们推导出 iii)，从而推导出 ii)。

### 推论 3.2.- 方案 [3.6] 是收敛的，其含义是，对于固定的 \(0 < T = N \Delta t < \infty\)，我们有

\(\lim_{\Delta t \to 0, \Delta x \to 0} \left( \sup_{n \in \{0, \dots, N\}, j} |u_j^n - u(n\Delta t, j\Delta x)| \right) = 0.\)

我们可以尝试提高时间上的一致性阶数，以获得两个变量均为二阶的方案。一个想法是使用中心时间方案，用 \(\frac{u_j^{n+1} - u_j^{n-1}}{2\Delta t}\) 近似 \(\partial_t u\)，但除了定义第一次迭代的问题外，由此得到的方案是不稳定的（参见图 3.5）。另一种方法是复制用于常微分方程的方法，该方法导致克兰克-尼科尔森方案。更一般地，对于 \(0 \le \theta \le 1\)，我们构造以下方案

\(u_j^0 = u_{\text{init}}(j\Delta x),\)
\(u_j^{n+1} = u_j^n + \kappa \frac{\Delta t}{\Delta x^2} \left( \theta(u_{j+1}^{n+1} - 2u_j^{n+1} + u_{j-1}^{n+1}) + (1-\theta)(u_{j+1}^n - 2u_j^n + u_{j-1}^n) \right).\) [3.7]

数值解通过求解线性系统来更新

\((\mathbb{I} - \theta \kappa \Delta t A)U^{n+1} = (\mathbb{I} + (1-\theta)\kappa \Delta t A)U^n.\)

### 引理 3.3.- 方案 [3.7] 的一致性误差对于 \(0 \le \theta \le 1\) 且 \(\theta \neq 1/2\)，在时间上为一阶，在空间上为二阶；对于 \(\theta = 1/2\)，在两个变量上均为二阶：

\(\varepsilon_j^n = \frac{u((n+1)\Delta t, j\Delta x) - u(n\Delta t, j\Delta x)}{\Delta t} - \kappa \theta \frac{u((n+1)\Delta t, (j+1)\Delta x) - 2u((n+1)\Delta t, j\Delta x) + u((n+1)\Delta t, (j-1)\Delta x)}{\Delta x^2} - \kappa (1-\theta) \frac{u(n\Delta t, (j+1)\Delta x) - 2u(n\Delta t, j\Delta x) + u(n\Delta t, (j-1)\Delta x)}{\Delta x^2}\)

满足

\(|\varepsilon_j^n| \le C(\Delta t + \Delta x^2) \quad \text{if } 0 \le \theta \le 1 \text{ and } \theta \neq 1/2, \quad |\varepsilon_j^n| \le C(\Delta t^2 + \Delta x^2) \quad \text{if } \theta = 1/2.\)

在此陈述中，常数 $C$ 取决于 \(\partial_{t,x}^k u\) 的 \(L^\infty\) 范数，直到足够大的索引 \(k \ge 4\)。对这一方案族的兴趣，特别是对于 \(\theta = 1/2\) 的情况，由以下稳定性分析所加强。

### 提议 3.6.- 方案 [3.7] 对于所有 $1/2 \le \theta \le 1$ 无条件 $L^2$-稳定；对于 $0 \le \theta < 1/2$，在条件 $\kappa \frac{\Delta t}{\Delta x^2} \le \frac{1}{2(1-2\theta)}$ 下它是稳定的。

### 证明 - 对于这个方案，我们得到关系

\(\sum_{j=0}^J e^{-i(j+1/2)k\Delta x} \frac{2\sin(k\Delta x/2)}{k} u_j^{n+1} \left( 1 + 4\theta\kappa \frac{\Delta t}{\Delta x^2} \sin^2(k\Delta x/2) \right) = \sum_{j=0}^J e^{-i(j+1/2)k\Delta x} \frac{2\sin(k\Delta x/2)}{k} u_j^n \left( 1 - 4(1-\theta)\kappa \frac{\Delta t}{\Delta x^2} \sin^2(k\Delta x/2) \right) + \Delta t \widehat{F^{n+1}}(k).\)

放大因子则变为

\(M(k) = \frac{1 - 4(1-\theta)\kappa \frac{\Delta t}{\Delta x^2} \sin^2(k\Delta x/2)}{1 + 4\theta\kappa \frac{\Delta t}{\Delta x^2} \sin^2(k\Delta x/2)}\)

并且我们有

\(|\widehat{u^{n+1}}(k)| \le |M(k)\widehat{u^n}(k)| + \Delta t |\widehat{F^{n+1}}(k)|,\)

因为 $1 + 4\theta\kappa \frac{\Delta t}{\Delta x^2} \sin^2(k\Delta x/2) \ge 1$。我们总是有 $M(k) \le 1$，但估计 $M(k) \ge -1$ 给出

\(4\kappa \frac{\Delta t}{\Delta x^2} \sin^2(k\Delta x/2) (1-2\theta) \le 2.\)

当 $\theta \ge 1/2$ 时，此关系始终满足；否则，我们需要设置 $4\kappa \frac{\Delta t}{\Delta x^2} \le \frac{1}{2-2\theta}$。

通过重复上面讨论的论证，我们可以推导出方案关于 $L^2$ 范数的收敛性。

### 推论 3.3.- 设 $0 \le \theta \le 1$；如果 $0 \le \theta < 1/2$，我们还假设 $\kappa \frac{\Delta t}{\Delta x^2} \le \frac{1}{2(1-2\theta)}$。那么，方案 [3.7] 是收敛的，其含义是，对于固定的 $0 < T = N \Delta t < \infty$，我们有

$$
\lim_{\Delta t \to 0, \Delta x \to 0} \left( \sup_{n \in \{0, \dots, N\}} \left( \Delta x \sum_{j=0}^J |u_j^n - u(n \Delta t, j \Delta x)|^2 \right) \right) = 0.
$$

在 \(\theta = 1/2\) 的情况下，误差为二阶：它由 \(\Delta t^2 + \Delta x^2\) 控制。然而，此结果仅适用于 \(L^2\) 范数：该方案关于 \(L^\infty\) 范数工作，代价是新的约束，同样要求时间步长为 \(\Delta x^2\) 阶，如以下稳定性分析所示。

### 提议 3.7.- 假设 $\kappa \frac{\Delta t}{\Delta x^2} \le \frac{1}{2(1-\theta)}$。那么，方案 [3.7] 具有以下性质：

- i) 如果 $u_{\text{init}} \ge 0$ 且 $f \ge 0$，则对所有 $n, j$，$u_j^n \ge 0$；
- ii) 如果 $f = 0$ 且 $0 \le u_{\text{init}} \le M$，则对所有 $n, j$，$0 \le u_j^n \le M$；
- iii) 该方案是 $L^\infty$-稳定的：$\sup_j |u_j^n| \le \sup_j |u_j^0| + n \Delta t \|f\|_\infty$。

在这种情况下，它是收敛的，其含义是，对于固定的 $0 < T = N \Delta t < \infty$，我们有

$$
\lim_{\Delta t \to 0, \Delta x \to 0} \left( \sup_{n \in \{0, \dots, N\}, j} |u_j^n - u(n \Delta t, j \Delta x)| \right) = 0.
$$

### 证明.- 在矩阵形式中，方案写为

$$
(I - \theta \kappa \Delta t A) U^{n+1} = (I + (1 - \theta) \kappa \Delta t A) U^n + \Delta t F^{n+1/2}. \quad [3.8]
$$

我们已经看到 $(I - \theta \kappa \Delta t A)$ 是一个 $M$-矩阵；因此，$U^{n+1}$ 的分量为正，前提是 (3.8) 右侧的分量也为正。假设 $f \ge 0$ 且 $U^n$ 的分量为正，当 $(I + (1 - \theta) \kappa \Delta t A)$ 的所有分量为正时，这得到满足。因此，这要求 $1 - 2(1 - \theta) \kappa \frac{\Delta t}{\Delta x^2} \ge 0$。

### 3.1.3. 有限元离散化

我们构造一个数值近似

$$
u_h(t, x) = \sum_{n=0}^N \sum_{j=1}^M u_j^n \mathbf{1}_{[n \Delta t, (n+1) \Delta t]} \phi_j(x)
$$



其中，函数 $\phi_1, ..., \phi_J$ 构成近似空间 $V_h$ 的一组基。（这里，下标 $h$ 与基函数个数 $J$ 相互关联，且同时取决于离散化的细化程度以及用于在每个单元上定义近似的多项式次数。）我们利用适用于时相关问题的变分结构，定义出由 $u_h^n$ 满足的线性系统。对于 $\varphi \in C_c^\infty [0, 1)$，有

\(\frac{d}{dt} \int_0^1 u(t,x)\varphi(x) dx + \int_0^1 a(x) \frac{d}{dx} u(t,x) \frac{d}{dx} \varphi(x) dx = \int_0^1 f(t,x)\varphi(x) dx.\)

离散问题通过使用显式欧拉格式来描述 \(t \mapsto \int_0^1 u(t,x)\varphi_j(x) dx$ 的演化而得到。我们得到以下线性系统

\(\frac{1}{\Delta t} (M U^{n+1} - M U^n) = A U^n\)

与

\(A_{i,j} = \int \frac{d}{dx} \phi_i(x) \frac{d}{dx} \phi_j(x) dx\)

以及

\(M_{i,j} = \int \phi_i(x) \phi_j(x) dx,\)

我们分别称其为 *刚度矩阵* 和 *质量矩阵*。因此，即使采用显式格式，\(U^{n+1}$ 也不能直接确定，我们必须求解一个线性系统来更新未知值。例如，对于步长 \(h > 0$ 的均匀网格上的 \(\mathbb{P}_1$ 单元，有

\(M_{i,j} = 0 \quad \text{if } |i-j| > 1,\)

和

\(M_{i,i+1} = \int_{ih}^{(i+1)h} \frac{(i+1)h - x}{h} \frac{x - ih}{h} dx\)
\(= - \int_{ih}^{(i+1)h} \frac{(x - ih)^2}{h^2} dx + \int_{ih}^{(i+1)h} \frac{x - ih}{h} dx\)
\(= h \left( - \frac{1}{3} + \frac{1}{2} \right) = \frac{h}{6}.\)
\(M_{i,i} = \int_{ih}^{(i+1)h} \left| \frac{(i+1)h - x}{h} \right|^2 dx + \int_{(i-1)h}^{ih} \left| \frac{x - (i-1)h}{h} \right|^2 dx = \frac{2h}{3}.\)

为了避免求解这样的线性系统，我们有时使用矩阵 \( M \) 的近似表达式，从而可以直接确定 \( U^{n+1} \)。梯形公式（详见附录 2）允许用 \( h \sum_{j=0}^{J-1} (g(jh) + \frac{g((j+1)h) - g(jh)}{2}) = \frac{h}{2} \sum_{j=0}^{J-1} (g(jh) + g((j+1)h)) \) 来近似 \( \int_0^1 g(y) dy \)。利用该近似来计算质量矩阵的系数，我们定义

\(\widetilde{M}_{i,i}^h = \frac{h}{2} \sum_{j=0}^{J-1} (|\phi_i(jh)|^2 + |\phi_i((j+1)h)|^2) = \frac{h}{2} |\phi_i(ih)|^2 = h,\)
\(\widetilde{M}_{i,j}^h = \frac{h}{2} \sum_{k=0}^{J-1} (\phi_i(kh)\phi_j(kh) + \phi_i((k+1)h)\phi_j((k+1)h)) = 0 \quad \text{for } i \neq j.\)

因此，我们采用

\(\frac{1}{\Delta t} (\widetilde{M} U^{n+1} - \widetilde{M} U^n) = \frac{h}{\Delta t} (U^{n+1} - U^n) = A U^n.\)

这类通过简化质量矩阵表达式的技术被称为质量凝聚方法（mass-lumping）。现在，求解线性系统变得平易近人，因为 \(\widetilde{M}$ 是一个对角矩阵（在本例中甚至是标量，我们实际上恢复了有限差分格式）。除了简化确定 \( U^{n+1} \) 的线性系统之外，该方法的另一个优点是它恢复了最大原理（参见 [THO 06, 定理 15.5]）。但是，它也可能导致收敛阶退化 [CHA 12]。

### 3.1.4. 数值示例

我们首先研究计算域为区间 \([0, 2\pi]$ 且具有周期边界条件、初始数据为

\(u_{\text{init}}(x) = 3 + 0.8 \sin(3x) + 1.2 \sin(5x).\) [3.9]

在此情况下，傅里叶分析明确给出了解

\(u(t,x) = 3 + 0.8 e^{-3^2 \kappa t} \sin(3x) + 1.2 e^{-5^2 \kappa t} \sin(5x)\)

其中 \(\kappa > 0$ 为扩散系数（该解在最终时间 \(T = 0.1$ 时的图像见图 3.1）。这里，我们固定 \(\kappa = 3$。首先，我们在步长 \(\Delta x > 0$ 的均匀网格上采用有限差分离散，在条件 \(2\kappa \frac{\Delta t}{\Delta x^2} < 1$ 下比较显式欧拉法、隐式欧拉法和克兰克-尼科尔森法，该条件保证了这三种有限差分格式的 \(L^2$ 范数和 \(L^\infty$ 范数的稳定性。具体来说，这里我们设定 \(2\kappa \frac{\Delta t}{\Delta x^2} = 0.9$。我们还将这些数值解与离散傅里叶变换方法 \(\text{ifft}((\exp(-\kappa \ell^2 t)\text{fft}(u_{ini}))\) 进行比较，其中 \(\ell$ 覆盖一组离散频率（见图 3.2）。最终时间为 \(T = 0.1$，我们测试具有 \(N = n \times N_0$ 个点的均匀网格，其中 \(n \in \{1, ..., 7\}$ 且 \(N_0 = 24$。我们评估数值解与精确解之差的 \(L^2$ 和 \(L^\infty$ 范数随离散化的变化情况（见图 3.3）。我们确实观察到，作为空间离散化长度的函数，收敛阶为 2。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_297_0.png)

图 3.1. 热方程的精确解

如果摆脱 CFL 条件，显式欧拉格式将变得不稳定（后文将给出另一例说明）。因此，我们只继续比较隐式欧拉法和克兰克-尼科尔森法，使用相同的网格，但这次固定时间间隔 \(\Delta t = 2 \cdot 10^{-3}$。这次我们观察到，如图 3.4 所示，隐式欧拉法的误差曲线作为空间步长的函数不再下降；是时间误差开始占主导地位。对于克兰克-尼科尔森法，在所考虑的网格上，我们再次观察到误差按 2 阶下降。

图 3.5 显示了使用以下格式得到的结果

```
\(\frac{u_j^{n+1} - u_j^{n-1}}{2\Delta t} = \kappa \frac{u_{j+1}^n - 2u_j^n + u_{j-1}^n}{\Delta x^2}\)
```

![](img/37e215dcb7e89ca3a6f4fef860ad1174_298_0.png)

图 3.2. CFL 条件下热方程的数值解（有限差分）。该图彩色版本见 www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_298_1.png)

图 3.3. CFL 条件下误差随网格的变化：显式欧拉（x）、隐式欧拉（o）和克兰克-尼科尔森（蓝色）有限差分格式以及斜率为 2 的直线（绿色），对数-对数坐标。该图彩色版本见 www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_299_0.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_299_1.png)

图 3.4. 不遵守 CFL 条件时误差随网格的变化：隐式欧拉（o）和克兰克-尼科尔森（x）有限差分格式以及斜率为 2 的直线，对数-对数坐标。该图彩色版本见 www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_299_2.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_299_3.png)

图 3.5. 使用不稳定格式的模拟

精确解如图 3.6 所示。该格式在时间和空间上可靠地达到 2 阶，但它是不稳定的，如图所示，尽管时间间隔已被选择使得 \(2\kappa \frac{\Delta t}{\Delta x^2} < 1$。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_300_0.png)

图 3.6. 时间 $t = 0.0078$ 时的精确解

最后，我们针对初始值

$u_{\text{Init}}(x) = 10 \times (1_{[-1/4,-1/8]}(x) + 1_{[1/8,1/4]}(x)) + \frac{1}{2} \times 1_{[-1/8,1/8]}(x)$ [3.10]

在区间 $[-1, +1]$ 上测试这些有限差分格式的行为。我们仍然使用周期边界条件和 \(\kappa = 3$。空间离散由 256 个等间距点确定（即 \(\Delta x = 0.0078$）。时间步长为 $5 \cdot 10^{-4}$，我们在时间 $T = 0.01$ 时停止模拟（20 次时间迭代）。结果见图 3.7。我们清楚地观察到在这些条件下显式欧拉格式的不稳定性。我们还注意到克兰克-尼科尔森格式存在寄生振荡，揭示了所采用数值条件下 \(L^\infty$ 范数缺乏稳定性。然而，这些振荡会随着时间推移而消失。

在有限元离散策略中，我们也遇到了同样的问题。图 3.8 和 3.9 显示了在最终时间 $T = 0.01$ 时，针对初始值 (3.10) 使用显式、隐式和克兰克-尼科尔森 \(\mathbb{P}_1$ 方法，或显式、带质量凝聚的显式、隐式和克兰克-尼科尔森 \(\mathbb{P}_2$ 方法所得的解。边界条件为齐次 Dirichlet 条件，本次模拟采用的时间步长为 \(\Delta t = \frac{4}{3}\Delta x^2$，这违反了有限差分分析方法得到的稳定性条件（我们回顾一下，在均匀网格上，一维有限差分和有限元格式是等价的）。显式格式是不稳定的，即使采用质量凝聚也是如此；克兰克-尼科尔森格式会产生振荡（在模拟时间更短时更为敏感）。测试更短的时间间隔很有意思：在这些条件下，当 \(\Delta t = c \frac{\Delta x^2}{2}$ 且 \(0 < c < 1$ 时，显式 \(\mathbb{P}_1$ 格式是稳定的（它实际上就是有限差分格式），但显式 \(\mathbb{P}_2$ 格式可能继续不稳定。





![](img/37e215dcb7e89ca3a6f4fef860ad1174_301_0.png)

图 3.7. 不满足稳定性条件的不连续数据热方程数值解（有限差分）。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

最后，我们通过数值实验回到带有初始条件 [3.9] 的周期框架，进行收敛性分析，该初始条件的解是明确已知的。显然，使用 P$_1$ 方法，我们得到了图 3.3 和 3.4 的结果。隐式和 Crank-Nicolson P$_2$ 方案的误差曲线在图 3.10 中重现。我们清楚地观察到，使用 Crank-Nicolson 方案，收敛阶提高了一阶。这里我们强加一个时间步 \(\Delta t = 4\frac{\Delta x^2}{a}\)。对于隐式方案，误差行为由时间的一致性误差主导，因此与 \(\Delta x^2\) 成正比，而对于 Crank-Nicolson 方案，它仍然由空间误差主导，该误差表现为 \(\Delta x^3\)。然而，对于短时间，Crank-Nicolson 方案可能产生振荡和解的正性损失，这一缺陷在未知量的物理解释及其在耦合问题中的最终使用方面可能变得不可容忍。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_302_0.png)

图 3.8. 不满足 DF 稳定性条件的不连续数据热方程数值解（P1 有限元）。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

让我们就这些算法的实现提出一些实际的说明。为了构建刚度矩阵和质量矩阵，我们遵循第 2.4.2 节中解释的程序，并牢记单元质量矩阵的系数由以下积分定义：

```
\int_0^1 \psi_0(x)\psi_0(x) \, dx, \int_0^1 \psi_0(x)\psi_{1/2}(x) \, dx, \int_0^1 \psi_0(x)\psi_1(x) \, dx,
\int_0^1 \psi_{1/2}(x)\psi_0(x) \, dx, \int_0^1 \psi_{1/2}(x)\psi_{1/2}(x) \, dx, \int_0^1 \psi_{1/2}(x)\psi_1(x) \, dx,
\int_0^1 \psi_1(x)\psi_0(x) \, dx, \int_0^1 \psi_1(x)\psi_{1/2}(x) \, dx, \int_0^1 \psi_1(x)\psi_1(x) \, dx,
```

并表示为

```
N_{loc} = \frac{1}{30} \begin{pmatrix} 4 & 2 & -1 \\ 2 & 16 & 2 \\ -1 & 2 & 4 \end{pmatrix} .
```

![](img/37e215dcb7e89ca3a6f4fef860ad1174_303_0.png)

图 3.9. 不满足 DF 稳定性条件的不连续数据热方程数值解（P2 有限元）。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

要获得与均匀步长 $\Delta x$ 的网格相关的质量矩阵，需通过乘以 $\Delta x$ 进行缩放（而刚度矩阵则除以 $\Delta x$）。尽管满足 Dirichlet 条件并不困难，但周期问题的矩阵构建稍微复杂一些。$\mathbb{P}_2$ 矩阵的（对称）结构复现了这些周期条件，我们得到如下形式的矩阵

![](img/37e215dcb7e89ca3a6f4fef860ad1174_303_1.png)

（每行和每列要么有 3 个要么有 5 个非零系数；对于刚度矩阵，每行的系数之和为零。在此表达式中，第一个坐标对应于横坐标为 0 的节点，最后一个坐标对应于横坐标为 \(2\pi - \Delta x / 2\) 的节点。）

![](img/37e215dcb7e89ca3a6f4fef860ad1174_304_0.png)

图 3.10. 通过 \(\mathbb{P}_2\) 有限元方案模拟热方程的误差曲线（隐式 \(\circ\)，Crank-Nicolson \(\times\)，梯度为 2 的直线）

## 3.2. 从输运方程到守恒定律

### 3.2.1. 引言

有限体积方法特别适合处理守恒定律，因为这些方程正好对应于守恒量（质量、能量等）的平衡，其中域内的增益和损失源于域界面处的交换。

让我们考虑浸没在流体中的被动粒子的例子：粒子（例如，河流中分散的污染物）由其质量密度 \(u(t, x)\) 描述。因此，对于所有域 \(\Omega \subset \mathbb{R}^N\)，积分 \(\int_\Omega u(t, x) dx\) 表示时刻 \(t\) 在域 \(\Omega\) 内包含的质量。流体由速度场 \((t, x) \mapsto a(t, x) \in \mathbb{R}^N\) 描述，这里我们假设该场是已知的。质量的任何变化都归因于边界 \(\partial \Omega\) 处的增益和损失，我们得到以下平衡：

\(\frac{d}{dt} \int_\Omega u(t, x) dx = - \int_{\partial \Omega} u(t, x) a(t, x) \cdot \nu(x) d\sigma(x)\)

其中 \(\nu(x)\) 表示在点 \(x \in \partial \Omega\) 处指向 \(\Omega\) 外的单位向量（使得 \(a(t, x) \cdot \nu(x) > 0\) 对应于从 \(\Omega\) 内部流向外部的通量，即质量损失，这解释了平衡右侧前面的负号，另见注释 3.3）。我们使用 \(d\sigma\) 来表示 \(\partial\Omega\) 上的勒贝格测度。通过分部积分，我们推导出

\(\int_{\Omega} (\partial_t u + \text{div}_x(au))(t,x) \, dx = 0,\)

其中 \(\text{div}_x\) 表示定义在矢量值函数上的微分算子

\(U : x \in \mathbb{R}^N \longmapsto U(x) = (U_1(x), ..., U_N(x_N)) \in \mathbb{R}^N\)

由

\(\text{div}_x(U)(x) = \sum_{j=1}^N \partial_{e_j} U_j(x).\)

由于该关系对所有域 \(\Omega\) 成立，我们因此得到

\(\partial_t u + \text{div}_x(au) = 0.\)

只要速度 \(a\) 是一个“相当正则”的给定函数，对该方程的分析就不存在多大困难。如我们稍后将看到，它可以通过特征法求解，该方法表明存在一个唯一的正则解（例如，对于 \(C^1\) 初始数据，解为 \(C^1\) 类）。当速度依赖于未知量 \(u\) 本身时，会出现相当大的困难。我们将研究该方程的各种数值逼近策略。特别是，有限体积方法与导出该方程的原理非常一致，这是界面处交换平衡的结果。

注释 3.3. 在一维情况下，域 \(\Omega\) 是一条线段 \([\alpha, \beta]\)，平衡关系简单地采用以下形式

\(\frac{d}{dt} \int_{\alpha}^{\beta} u(t,x) \, dx = -(a(t,\beta)u(t,\beta) - a(t,\alpha)u(t,\alpha)).\)

在 \(\beta\) 处为正或在 \(\alpha\) 处为负的速度会导致质量损失。

通常，从现在起我们关注一个标量 \(u : [0, T] \times \mathbb{R} \to \mathbb{R}\)，它满足方程

\(\partial_t u + \partial_x f(u) = 0.\) [3.11]

我们将稍后根据通量 \( u \mapsto f(u) \) 的性质讨论解的性质，线性情况对应于 \( f(u) = a \times u \)，其中 \( a : [0, T] \times \mathbb{R} \to \mathbb{R} \) 为给定函数。两个经典的非线性例子是：

- Burgers 方程，其中 \( f(u) = u^2 \)。这与气体动力学方程的一个非常简化的模型相关（但保留了某些基本困难），由 [BAT 15, BUR 40] 引入。

- 道路交通的 Lighthill–Whitham–Richards 方程 [LIG 55, RIC 56]，其中 \( f(u) = u \times V \)，且 \( V = V_M(1 - u/u_M) \)。

这里，\( u(t, x) \) 表示时刻 \( t \) 和高速公路上位置 \( x \) 处的车辆密度：积分 \( \int_a^b u(t, x) \, dx \) 给出了时刻 \( t \) 在路段 \( [a, b] \) 上存在的车辆数量。函数 \( V \) 描述了这些车辆的速度：如果密度 \( u\) 很低，车辆以接近最大速度 \( V_M > 0\) 的速度行驶；如果密度 \( u\) 接近最大密度 \( u_M > 0\)，速度趋于为零。

在这些例子中，我们不应混淆 \( V(u) \)（例如 \( f(u) = u \times V(u) \)）与通量的导数 \( f'(u) \)。该形式主义也可以调整以适用于系统，其中 \( u \) 成为未知向量量 \( u : [0, T] \times \mathbb{R} \to \mathbb{R}^D \)。我们将特别关注气体动力学的欧拉方程：

- 熵欧拉方程 \( u = (\rho, J) \in \mathbb{R}^2 \)，其中

  \( f(u) = \begin{pmatrix} J \\ J^2/\rho + \kappa \rho^\gamma \end{pmatrix} \)

  其中 \( \kappa > 0 \) 且 \( \gamma > 1 \)（或如果 \( \gamma = 1 \)，则为等温欧拉方程）。

- 可压缩欧拉方程 \( u = (\rho, J, \mathscr{E}) \in \mathbb{R}^3 \)，其中

  \( f(u) = \begin{pmatrix} J \\ J^2/\rho + p(\rho, e) \\ (\mathscr{E} + p(\rho, e))J/\rho \end{pmatrix} \)

  其中 \( p \) 是一个取正值的函数，满足情况物理学所强加的某些性质，且 \( e = \frac{\mathscr{E}}{\rho} - \frac{J^2}{2\rho^2} \)（内能）。





如上文所述，此类非线性系统的分析极其微妙，且仍是一个非常活跃的研究领域。我们将简要介绍这些问题所带来的一些技术难题，关于该主题的更多内容可参见 [BEN 07, DAF 10, GOD 91, SER 96a, SER 96b]。为了对这类方程进行数值求解，正确理解线性模型上的离散化原理非常重要，我们可以利用显式解进行有意义的比较。

这些方程的有限体离散化基于以下原则。我们将使用以下符号（请参见图 2.6）：

- \( x_j \) 表示网格节点，
- \( \mathscr{C}_j = [x_{j-1/2}, x_{j+1/2}] \) 表示以点 \( x_j \) 为中心的控制体，
- \( h_j = x_{j+1/2} - x_{j-1/2} \) 是控制体 \( \mathscr{C}_j \) 的大小，
- \( h = \max\{h_j, j \in \mathbb{Z}\}, \underline{h} = \min\{h_j, j \in \mathbb{Z}\} \),
- \( \Delta t \) 表示时间步长，我们假设其为常数，并记 \( t^n = n \Delta t \)。

我们将关注此类网格族，以步长 \( h \) 为参数。为了研究近似的收敛性质，我们假设这些族的元素满足 \( \underline{h} = kh \)，其中 \( 0 < k \le 1 \) 为给定常数，与 \( h \) 无关（这样的网格族称为 *准均匀*）。未知值 \( U_j^n \) 被视为对单元 \( \mathscr{C}_j \) 上平均值的近似，即 \( \frac{1}{h_j} \int_{\mathscr{C}_j} u(t^n, y) \, dy \)。通过在区域 \( [t^n, t^{n+1}] \times \mathscr{C}_j \) 上对方程 [3.11] 进行积分，我们得到

$$
\frac{1}{h_j} \int_{\mathscr{C}_j} u(t^{n+1}, y) \, dy - \frac{1}{h_j} \int_{\mathscr{C}_j} u(t^n, y) \, dy + \frac{1}{h_j} \int_{t^n}^{t^{n+1}} \left( f(u(s, x_{j+1/2})) - f(u(s, x_{j-1/2})) \right) \, ds = 0.
$$

我们从该公式中汲取灵感来更新未知值

$$
\frac{1}{\Delta t} (U_j^{n+1} - U_j^n) + \frac{1}{h_j} (F_{j+1/2}^n - F_{j-1/2}^n) = 0 \tag{3.12}
$$

其中，数值通量 \( F_{j+1/2}^n \) 因此被解释为在时间 \( t^n \) 和 \( t^{n+1} \) 之间、界面 \( x_{j+1/2} \) 上的物理通量的近似，即

$$
\frac{1}{\Delta t} \int_{t^n}^{t^{n+1}} f(u(s, x_{j+1/2})) \, ds.
$$

因此，[3.11] 近似方案的设计取决于对数值通量 \(F_{j+1/2}^n\) 的适当定义。为了确定 \(x_{j+1/2}\) 处的通量，最简单的构造仅涉及相邻单元，分别以 \(x_j\) 和 \(x_{j+1}\) 为中心；我们由此得到一个三点格式来求数值通量，形式为，

$$
F_{j+1/2}^n = \mathbb{F}(U_{j+1}^n, U_j^n).
$$

例如，中心通量

$$
F_{j+1/2}^n = \frac{1}{2} \left( f(U_{j+1}^n) + f(U_j^n) \right)
$$

乍看之下似乎适用，因为，在步长为 \(h\) 的均匀网格上，它通过以下方式导出空间导数的近似

$$
\frac{1}{h} \left( F_{j+1/2}^n - F_{j-1/2}^n \right) = \frac{f(U_{j+1}^n) - f(U_{j-1}^n)}{2h},
$$

一致性误差为二阶。然而，我们将看到该方案表现不佳，无法使用。

### 3.2.2. 输运方程：特征线法

我们首先处理线性情况 \(f(u) = a \times u\)，即：

$$
\partial_t u + \partial_x (au) = 0, \quad u(t=0, x) = u_{\text{init}}(x). \tag{3.13}
$$

其中 \(a: \mathbb{R}^+ \times \mathbb{R} \to \mathbb{R}\) 为给定函数。我们可以利用常微分方程理论的参数显式求解此偏微分方程。我们引入特征曲线 \(X(s; t, x)\)，即微分方程的解

$$
\frac{d}{ds} X(s; t, x) = a(s, X(s; t, x)), \quad X(t; t, x) = x. \tag{3.14}
$$

我们将 \(X(s; t, x)\) 解释为在时间 \(t\) 从位置 \(x\) 出发的粒子在时间 \(s\) 所占据的位置。牢记这一解释对于建立对解的行为的直觉非常重要。特别是，这清楚地表明

$$
X(t; s, X(s; r, x)) = X(t; r, x).
$$

如果 \(u\) 是 [3.13] 的解，通过应用链式法则，我们得到

$$
\frac{d}{ds} [u(s, X(s; t, x))] = (\partial_t u)(s, X(s; t, x)) + \frac{d}{ds} X(s; t, x) \times (\partial_x u)(s, X(s; t, x)) = ((\partial_t + a \partial_x) u)(s, X(s; t, x)) = -(u \times \partial_x a)(s, X(s; t, x)).
$$

接下来只需对由 \( s \mapsto u(s, X(s; t, x)) \) 满足的这个简单线性方程进行积分，即可得到

$$
u(t, x) = u_{\text{init}}(X(0; t, x)) \, J(0; t, x), \tag{3.15}
$$

其中

$$
J(s; t, x) = \exp \left( \int_t^s (\partial_x a)(\sigma, X(\sigma; t, x)) \, d\sigma \right). \tag{3.16}
$$

事实上，\( J(s; t; x) \) 只不过是变量变换 \( y = X(s; t, x) \)（或等价地 \( x = X(t; s, y) \)）的雅可比行列式。通过对 (3.14) 求导，我们得到 \( Y(s; t, x) = \partial_x X(s; t, x) \) 满足

$$
\frac{d}{ds} Y(s; t, x) = (\partial_x a)(s, X(s; t, x)) \times Y(s; t, x), \quad Y(t; t; x) = 1.
$$

同样，我们有一个简单的线性微分方程，其解为

$$
Y(s; t, x) = \exp \left( \int_t^s (\partial_x a)(\sigma, X(\sigma; t, x)) \, d\sigma \right).
$$

因此，我们有 \( J(s; t; x) = \partial_x X(s; t, x) \) 和 \( dy = J(s; t, x) \, dx \)。特别是，由此推断 [3.13] 确实是一个守恒方程，因为变量变换 \( y = X(0; t, x) \)，\( dy = J(0; t; x) \, dx \) 给出

$$
\int_{\mathbb{R}} u(t, x) \, dx = \int_{\mathbb{R}} u_{\text{init}}(X(0; t, x)) \, J(0; t, x) \, dx = \int_{\mathbb{R}} u_{\text{init}}(y) \, dy.
$$

这种处理假设特征曲线 \( X(s; t, x) \) 定义良好，即我们可以应用柯西–利普希茨定理来求解 [3.14]。例如，我们假设

- h1) \( a \) 为 \( C^1 \) 类，
- h2) 存在 \( C > 0 \)，使得对所有 \( t, x \in \mathbb{R} \)，都有 \( |a(t, x)| \leq C(1 + |x|) \)。

在特殊情况下，当 \(a(t, x) = c \in \mathbb{R}\) 为常数时，我们简单地有 \(X(s, t, x) = x + c(s - t)\) 和 \(J(s, t, x) = 1\)。

## 定理 3.3.

在假设 h1)-h2) 下，对于任何初始数据 \(u_{\text{init}} \in C^1\)，问题 (3.13) 有一个由 [3.15]-[3.16] 定义的唯一 \(C^1\) 类解 \(u\)。如果 \(u_{\text{init}} \in L^1(\mathbb{R})\)，则 \(u\) 可积且与 \(u_{\text{init}}\) 具有相同的积分。如果 \(\partial_x a \in L^\infty\)，且对所有 \(x \in \mathbb{R}\) 都有 \(0 \le u_{\text{init}}(x) \le M\)，则对于所有 \(0 \le t \le T < \infty\) 和 \(x \in \mathbb{R}\)，都有 \(0 \le u(t, x) \le M e^{T\|\partial_x a\|_{L^\infty}}\)。

值得注意的是，当 \(u_{\text{init}}\) 是 \(L^p(\mathbb{R})\) 上的函数（不一定连续）时，公式 [3.15]-[3.16] 仍然保持其含义。因此，我们可以自然地将解的概念扩展到此上下文中。

## 定理 3.4.

设 \(u_{\text{init}} \in L^1 \cap L^\infty(\mathbb{R)}\)。那么，由 [3.15]-[3.16] 定义的 \((t, x) \mapsto u(t, x)\) 是满足以下条件的唯一函数

$$
\lim_{t \to t_0} \int_{\mathbb{R}} |u(t, x) - u(t_0, x)| \, \mathrm{d}x = 0 \tag{3.17}
$$

并且 \(u\) 是 [3.13] 的弱解，意义在于对于所有函数 \(\phi \in C_c^1([0, \infty[\times\mathbb{R})\)，都有

$$
-\int_0^\infty \int_{\mathbb{R}} u(t, x)(\partial_t \phi(t, x) + a(t, x)\partial_x \phi(t, x)) \, \mathrm{d}x \, \mathrm{d}t - \int_{\mathbb{R}} u_{\text{init}}(x)\phi(0, x) \, \mathrm{d}x = 0.
$$

证明.-- 我们首先建立 (3.13) 关于初始数据的连续性性质。通过记 \(u^i(t, x) = u_{\text{init}}^i(X(0; t, x)) \, J(0; t, x)\) 对 \(i \in \{1, 2\}\)，我们有

$$
\int_{\mathbb{R}} |u^1(t, x) - u^2(t, x)| \, \mathrm{d}x = \int_{\mathbb{R}} |u_{\text{init}}^1(X(0; t, x)) - u_{\text{init}}^2(X(0; t, x))| \, J(0; t, x) \, \mathrm{d}x
$$

$$
= \int_{\mathbb{R}} |u_{\text{init}}^1(y) - u_{\text{init}}^2(y)| \, \mathrm{d}y.
$$

因此，只需对具有紧支集的连续数据 \(u_{\text{init}}\) 证明 (3.17)，然后通过密度论证将其扩展到可积函数（参见 [GOU 11, theorem 4.13]）。

证明随后利用了特征曲线的连续性性质。微分方程的一般理论保证映射 \((t, s, x) \mapsto X(t; s, x)\) 是 \(C^1\) 类。我们还注意到，当变量 \(t, s, x\) 描述一个紧集时，轨迹 \(X(t; s, x)\) 保持在 \(\mathbb{R}\) 的一个紧集中。





$L^1$ 中数值的时间连续性通过变量变换和调用勒贝格定理来证明。确实，我们写出以下不等式：

```
\(\int_\mathbb{R} |u(t, x) - u(t_0, x)| \, dx\)
\(= \int_\mathbb{R} |u_\text{init}(X(0; t, x))J(0; t, x) - u_\text{init}(X(0; t_0, x))J(0; t_0, x)| \, dx\)
\(\le \int_\mathbb{R} |u_\text{init}(X(0; t, x)) - u_\text{init}(X(0; t_0, x))|J(0; t, x) \, dx\)
\(+ \int_\mathbb{R} |u_\text{init}(X(0; t_0, x))| \left| \frac{J(0; t, x)}{J(0; t_0, x)} - 1 \right| J(0; t_0, x) \, dx\)
\(\le \int_\mathbb{R} |u_\text{init}(y) - u_\text{init}(X(0; t_0, X(t; 0, y)))| \, dy\)
\(+ \int_\mathbb{R} |u_\text{init}(y)| \left| \frac{J(0; t, X(t_0; 0, y))}{J(0; t_0, X(t_0; 0, y))} - 1 \right| \, dy.\)
[3.18]
```

因此，我们回顾一下，对于固定的 $t_0$ 和 $y$，一方面，我们有

```
\(\lim_{t \to t_0} X(0; t_0, X(t; 0, y)) = X(0; t_0, X(t_0; 0, y)) = X(0; 0, y) = y\)
```

另一方面，我们可以建立

```
\(\lim_{t \to t_0} J(0; t, X(t_0; 0, y)) = \lim_{t \to t_0} \exp \left( \int_{t_0}^t (\partial_x a)(\sigma, X(\sigma; t, X(t_0; 0, y))) \, d\sigma \right)\)
\(= \exp \left( \int_{t_0}^0 (\partial_x a)(\sigma, X(\sigma; t_0, X(t_0; 0, y))) \, d\sigma \right)\)
\(= J(0; t_0, X(t_0; 0, y))\)
\(= \exp \left( \int_{t_0}^0 (\partial_x a)(\sigma, X(\sigma; 0, y)) \, d\sigma \right) = \frac{1}{J(t_0; 0, y)}.\)
```

因此，[3.18] 中的被积函数确实在 \(t \to t_0\) 时趋向于 0。此外，当 \(t_0 \in \mathbb{R}\) 固定，而 \(t\) 在例如 \([t_0 - 1, t_0 + 1]\) 内变化，\(y\) 在 \(\mathbb{R}\) 的一个紧集 \(K\) 内（恰好是 \(u_\text{init}\) 的支集）时，量 \(\frac{J(0; t, X(t_0; 0, y))}{J(0; t_0, X(t_0; 0, y))} = J(0; t, X(t_0, 0, y))J(t_0, 0, y)\) 被一个常数界定（该常数依赖于紧集 \(K\)）。最后，\(\{y \in \mathbb{R}, X(0; t, X(t; 0, y)) \in K, t_0 - 1 \le t \le t_0 + 1\} = \{y \in \mathbb{R}, X(t, 0, y) \in X(t_0; 0, K), t_0 - 1 \le t \le t_0 + 1\} = \{X(0; t, X(t_0, 0, K)), t_0 - 1 \le t \le t_0 + 1\}\) 又是 \(\mathbb{R}\) 的一个紧集。这些说明确保了应用勒贝格定理所需的主导性，我们由此推断 [3.17] 对具有紧支集的连续 \(u_{\text{init}}\) 成立，并最终对 \(u_{\text{init}} \in L^1(\mathbb{R})\) 成立。

然后我们通过计算来证明 \(u\) 是弱解：

```
\int_0^\infty \int_\mathbb{R} u(t,x) (\partial_t \phi(t,x) + a(t,x) \partial_x \phi(t,x)) \, dx \, dt
= \int_0^\infty \int_\mathbb{R} u_{\text{init}}(X(0; t, x)) (\partial_t \phi(t,x) + a(t,x) \partial_x \phi(t, x)) J(0; t, x) \, dx \, dt
= \int_0^\infty \int_\mathbb{R} u_{\text{init}}(y) (\partial_t \phi(t, X(t; 0, y)) + a(X, X(t; 0, y)) \partial_x \phi(t, X(t; 0, y))) \, dy \, dt
= \int_\mathbb{R} u_{\text{init}}(y) \left( \int_0^\infty \frac{d}{dt} [\phi(t, X(t; 0, y))] \, dt \right) dy
= \int_\mathbb{R} u_{\text{init}}(y) \phi(0, y) \, dy.
```

为了证明唯一性，我们必须证明如果 \(u\) 在 \(u_{\text{init}} = 0\) 时满足弱 formulation，则 \(u\) 几乎处处为零。这一结论基于对偶性论证，有时称为 Holmgren 方法。令 \(\psi \in C_c^\infty((0, +\infty) \times \mathbb{R})\)，使得对于 \(t \ge T\) 有 \(\psi(t, \cdot) = 0\)。我们求解带有末端数据 \(\phi|_{\sigma=T} = 0\) 的 \(\partial_t \phi + a \partial_x \phi = \psi\)。更精确地说，通过沿特征线积分，我们得到

```
\phi(t,x) = \int_t^T \psi(\sigma, X(\sigma; t, x)) d\sigma \in C_c^1([0, +\infty) \times \mathbb{R}).
```

然后我们可以在弱形式中使用这个测试函数，从而得到

```
\int_0^\infty \int_\mathbb{R} u(t,x) \psi(t,x) dx dt = 0.
```

由于这对所有 \(\psi \in C_c^\infty((0, +\infty) \times \mathbb{R})\) 都成立，我们由此得出 \(u(t,x) = 0\) 几乎处处成立。\(\square\)

### 3.2.3. 上风原理：上风格式

如前所述，[3.13] 数值格式的构建旨在“复制”控制体上的质量守恒。因此，困难在于定义界面 \(x_{j+1/2}\) 上通量的适当近似。上风通量将根据方程寻找信息来源：如果 \(a(t,x) \ge 0\)，则来自左侧；如果 \(a(t,x) \le 0\)，则来自右侧。因此，格式通过设置来适应信息传播的方向

\(F_j^{n+1/2} = \begin{cases} a(t^n, x_{j+1/2}) U_{j+1}^n & \text{if } a(t^n, x_{j+1/2}) \le 0, \\ a(t^n, x_{j+1/2}) U_j^n & \text{if } a(t^n, x_{j+1/2}) \ge 0, \end{cases} \quad [3.19]\)

### 引理 3.4.

上风格式 (3.19) 在 CFL 条件 \(||a||_\infty \frac{\Delta t}{\Delta x} \le 1/2\) 下保持正性：如果对所有 \(j\) 有 \(u_j^n \ge 0\)，则对所有 \(n,j\) 有 \(u_j^n \ge 0\)。

### 证明。

由于线性性质，只需证明当 \(u_{j-1}^n, u_j^n, u_{j+1}^n\) 为正时，\(u_j^{n+1}\) 保持正。我们设 \(a_{j+1/2}^n = a(t^n, x_{j+1/2})\)。我们回顾记号

\([a]_+ = \max(a,0) = \frac{a+|a|}{2}, \quad [a]_- = \min(a,0) = \frac{a-|a|}{2},\)

使得 \(a = [a]_+ + [a]_-\) 且 \(|a| = [a]_+ - [a]_-\)。格式表示为

\(u_j^{n+1} = u_j^n - \frac{\Delta t}{h_j} \left( [a_{j+1/2}^n]_+ u_j^n + [a_{j+1/2}^n]_- u_{j+1}^n - [a_{j-1/2}^n]_+ u_{j-1}^n - [a_{j-1/2}^n]_- u_j^n \right)\)
\(= u_j^n \left( 1 - \frac{\Delta t}{h_j} [a_{j+1/2}^n]_+ + \frac{\Delta t}{h_j} [a_{j-1/2}^n]_- \right) - \frac{\Delta t}{h_j} [a_{j+1/2}^n]_- u_{j+1}^n + \frac{\Delta t}{h_j} [a_{j-1/2}^n]_+ u_{j-1}^n.\)

涉及 \(u_{j-1}^n\) 和 \(u_{j+1}^n\) 的项贡献为正。此外，我们有

\(0 \le [a_{j+1/2}^n]_+ + [a_{j-1/2}^n]_- \le 2 ||a||_\infty.\)

因此，CFL 约束确保

\(\left( 1 - \frac{\Delta t}{h_j} [a_{j+1/2}^n]_+ + \frac{\Delta t}{h_j} [a_{j-1/2}^n]_- \right) \ge 0,\)

这从而意味着 \(u_j^{n+1} \ge 0\)。

### 注释 3.4.

证明表明，在速度 \(a\) 符号恒定的特定情况下，上风格式在 CFL \(||a||_\infty \frac{\Delta t}{\Delta x} \le 1\) 下是 \(L^\infty\)-稳定的。在这种情况下，我们实际上表明如果对所有 \(j\) 有 \(m \le u_j^n \le M\)，则对所有 \(n,j\) 有 \(m \le u_j^n \le M\)，这与连续问题的情况相同。当 \(a\) 的符号是变化时，保证正性保持的条件略为严格。

### 3.2.4. 恒速线性输运：FD 和 FV 格式的分析

在本节中，我们描述速度 \(a(t, x) = c \in \mathbb{R}\) 为常数的特殊情况。因此 [3.13] 的解简单为

\(u(t, x) = u_{\text{init}}(x - ct)\).

当然，由于解已显式知晓，该问题的数值模拟本身兴趣不大。然而，对这一简单情况的详细分析以及数值解与精确解的直接比较揭示了一些指导原则，这些原则将支配更复杂问题的数值方法设计。

从有限差分角度看，未知值 \(\hat{u}_j^n\) 被解释为 \(u(n\Delta t, x_j)\) 的近似。起初，使用带有空间变量中心离散的欧拉格式似乎相当自然：

\(\frac{\hat{u}_j^{n+1} - \hat{u}_j^n}{\Delta t} = -c \frac{\hat{u}_{j+1}^n - \hat{u}_{j-1}^n}{x_{j+1} - x_{j-1}}.\) [3.20]

在此背景下，FD-上风格式采用如下形式

\(\frac{\hat{u}_j^{n+1} - \hat{u}_j^n}{\Delta t} = \left\{ \begin{array}{ll} -c \frac{\hat{u}_j^n - \hat{u}_{j-1}^n}{h_{j-1/2}} & \text{if } c > 0, \\ -c \frac{\hat{u}_{j+1}^n - \hat{u}_j^n}{h_{j+1/2}} & \text{if } c < 0. \end{array} \right.\) [3.21]

我们将注意到与 FV-上风格式的区别，后者使用相同的公式，但其中 \(h_j = x_{j+1/2} - x_{j-1/2}\) 取代了 \(h_{j+1/2} = x_{j+1} - x_j\)（参见 [3.12]）。然而，在网格大小恒定的均匀网格情况下，两种格式一致。这些有限差分格式分析的第一个要素在于一致性概念，它推广了引理 3.1 中引入的定义。

### 定义 3.3.

我们说一个格式

\(u_j^{n+1} = \Phi(\Delta t, u_{j-k}^n, \dots, u_{j+k}^n, h_{j-k+1/2}, \dots, h_{j+k+1/2})\)

与方程 (E) 一致（在有限差分意义下），如果给定 (E) 的正则解 \(u: (t, x) \mapsto u(t, x)\)，则由以下定义的序列

\(e_j^n = \frac{u(t^{n+1}, x_j) - \Phi(\Delta t, u(t^n, x_{j-k}), \dots, u(t^n, x_{j+k}), h_{j-k+1/2}, \dots, h_{j+k+1/2})}{\Delta t}\)


满足

```
\(\lim_{\Delta t, h \to 0} \sup_{0 \le r \le T} \sup_j |e_j^r| = 0.\)
```

### 注释 3.5
我们以同样的方式定义 \(L^p\) 范数中的一致性概念，即将 \(\sup_j |e_j^r|\) 替换为 \(\sum_j h_j |e_j^r|^p\)。

在以下内容中，我们应当注意，即将进行的一致性分析利用了问题的精确解 \(u\) 的正则性（我们并不总是知道它）。因此，中心格式看起来很有吸引力，因为在均匀网格上，它在空间上是二阶一致，在时间上是一阶一致。确实，令 \(h_{j+1/2} = x_{j+1} - x_j\)，我们得到

```
\(\begin{aligned} e_j^n &= \frac{u(t^{n+1}, x_j) - u(t^n, x_j)}{\Delta t} + c \frac{1}{x_{j+1} - x_{j-1}} (u(t^n, x_{j+1}) - u(t^n, x_{j-1})) \\ &= \frac{1}{\Delta t} \left( \partial_t u(t^n, x_j) \Delta t + \partial_{tt}^2 u(t^n, x_j) \frac{\Delta t^2}{2} \right) \\ &+ c \frac{1}{x_{j+1} - x_{j-1}} \left( \partial_x u(t^n, x_j) (h_{j+1/2} + h_{j-1/2}) \right. \\ &\left. + \partial_{xx}^2 u(t^n, x_j) \frac{h_{j+1/2}^2 - h_{j-1/2}^2}{2} + \partial_{xxx}^2 u(t^n, x_j) \frac{h_{j+1/2}^3 + h_{j-1/2}^3}{6} \right) + R_j^n \quad [3.22] \\ &= \partial_{tt}^2 u(t^n, x_j) \frac{\Delta t}{2} + c \partial_{xx}^2 u(t^n, x_j) \frac{h_{j+1/2}^2 - h_{j-1/2}^2}{2(h_{j+1/2} + h_{j-1/2})} \\ &+ c \partial_{xxx}^2 u(t^n, x_j) \frac{h_{j+1/2}^3 + h_{j-1/2}^3}{6(h_{j+1/2} + h_{j-1/2})} + R_j^n \end{aligned}\)
```

其中最后一项可以通过利用 \(u\) 的正则性来估计：例如，我们有

```
\(|R_j^n| \le c \| \partial_{xxxx}^4 u \|_\infty h^3 + \| \partial_{ttt}^3 u \|_\infty \Delta t^2.\)
```

当网格均匀时 \(h_{j+1/2} - h_{j-1/2} = 0\)，在这种情况下，我们由此推断

```
\(\text{for the centered scheme [3.20] } \sup_j |e_j^n| \le C(h^2 + \Delta t).\)
```

我们对迎风格式进行类似分析，例如，当 \( c > 0 \) 时

```
\(\begin{aligned} c_j^n &= \frac{u(t^{n+1}, x_j) - u(t^n, x_j)}{\Delta t} + c \frac{1}{x_j - x_{j-1}} (u(t^n, x_j) - u(t^n, x_{j-1})) \\ &= \frac{1}{\Delta t} \left( \partial_t u(t^n, x_j) \Delta t + \partial_{tt}^2 u(t^n, x_j) \frac{\Delta t^2}{2} \right) \\ &+ c \frac{1}{h_{j-1/2}} \left( \partial_x u(t^n, x_j) h_{j-1/2} + \partial_{xx}^2 u(t^n, x_j) \frac{h_{j-1/2}^2}{2} \right) + R_j^n \\ &= \partial_{tt}^2 u(t^n, x_j) \frac{\Delta t}{2} + c \partial_{xx}^2 u(t^n, x_j) \frac{h_{j-1/2}}{2} + R_j^n. \end{aligned}\)
[3.23]
```

我们由此推断出一致性一阶的以下估计：

迎风格式 [3.21] \(\sup_j |e_j^n| \le C(h + \Delta t)\)。

在这些估计中，常数 \( C \) 取决于 \( u \) 在 \( C^k \) 中的范数，其中 \( k \) 为合适的值。然而，中心格式受到稳定性缺陷的阻碍，这在模拟中立即显现出来。

## 定理 3.5
中心格式 [3.20] 既不是 \( L^\infty \)-稳定，也不是 \( L^2 \)-稳定。

### 证明
我们只考虑网格尺寸恒定 \( h_j = h \) 的情况，并研究周期边界条件的情况。我们使用与热方程相同的推理来定义 \( L^2 \) 稳定性：索引 \( j \) 描述 \(\{0, ..., J\}\)，格式通过周期性关系得到补充。由格式定义的序列 \( u_j^n \) 然后与定义在 \([0, 2\pi[\) 上的函数序列相关联，由

```
\(x \mapsto u^n(x) = \sum_{j=0}^J u_j^n \mathbf{1}_{jh \le x < (j+1)h}(x)\)
```

给出，并且我们通过 \( 2\pi \)-周期性将其扩展到 \(\mathbb{R}\)。我们使用 \( L^2_\# \) 表示函数集 \( g : \mathbb{R} \to \mathbb{R} \)，这些函数是 \( 2\pi \)-周期的，并且满足

```
\(\|g\|_{L^2_\#}^2 = \int_0^{2\pi} |g(y)|^2 dy < \infty.\)
```

\( L^2 \)-稳定性意味着对于所有 \( n \in \mathbb{N} \)，我们有

```
\(\|u^n\|_{L^2_\#}^2 \le \|u^0\|_{L^2_\#}^2.\)
```

对于格式 [3.20]，我们有

```
\( 2\pi \widehat{u^{n+1}}(k) = \sum_{j=0}^J \widehat{u}_j^{n+1} e^{-i(j+1/2)kh} \frac{2\sin(kh/2)}{k} \\
= \sum_{j=0}^J \left( \widehat{u}_j^n - \frac{c\Delta t}{2h}(\widehat{u}_{j+1}^n - \widehat{u}_{j-1}^n) \right) e^{-i(j+1/2)kh} \frac{2\sin(kh/2)}{k} \\
= \sum_{j=0}^J \widehat{u}_j^n \left( 1 - c\frac{\Delta t}{2h}(e^{-ikh} - e^{ikh}) \right) e^{-i(j+1/2)kh} \frac{2\sin(kh/2)}{k} \\
= \sum_{j=0}^J \widehat{u}_j^n \left( 1 - 2ic\frac{\Delta t}{2h}\sin(kh) \right) e^{-i(j+1/2)kh} \frac{2\sin(kh/2)}{k}.\)
```

这个计算得出放大因子

\( M(k) = \left( 1 - ic\frac{\Delta t}{h}\sin(kh) \right). \)

其模满足

\( |M(k)| = 1 + c^2 \frac{\Delta t^2}{h^2} \sin^2(kh) \ge 1. \)

因此，该格式在 \( L^2 \) 范数中总是不稳定。在 \( L^\infty \) 范数中，只需观察到，对于初始数据为在节点 \( j_0 \) 处从 1 跳变到 0 的阶跃函数，该格式从第一个时间步开始产生严格大于 1 的值。实际上，我们发现 \( u_{j_0}^n = u_{j_0}^0 - \frac{\Delta t}{2\Delta x}(u_{j_0+1}^n - u_{j_0-1}^n) = 1 - \frac{\Delta t}{2\Delta x}(0-1) = 1 + \frac{\Delta t}{2\Delta x} > 1 \)。图 3.12 说明了这种稳定性缺陷如何显现出来。

## 定理 3.6
在步长 \( h > 0 \) 的均匀网格上，迎风格式 (3.21) 在条件 \( |c|\Delta t/h \le 1 \) 下是 \( L^\infty \)-稳定和 \( L^2 \)-稳定的。

### 证明
格式 [3.21] 的放大因子表示为

\(\text{for } c > 0, \quad M(k) = 1 + 2ic\frac{\Delta t}{h}e^{ikh/2}\sin(kh/2) \\
= 1 - 2c\frac{\Delta t}{h}\sin^2(kh/2) + 2ic\frac{\Delta t}{h}\cos(kh/2)\sin(kh/2),\)

\(\text{for } c < 0, \quad M(k) = 1 - 2i|c|\frac{\Delta t}{h}e^{-ikh/2}\sin(kh/2) \\
= 1 - 2|c|\frac{\Delta t}{h}\sin^2(kh/2) - 2i|c|\frac{\Delta t}{h}\cos(kh/2)\sin(kh/2),\)

由此可得

```
|M(k)|^2 = 1 + 4c^2 \frac{\Delta t^2}{h^2} \sin^4(kh/2)
-4|c|\frac{\Delta t}{h} \sin^2(kh/2) + 4c^2 \frac{\Delta t^2}{h^2} \sin^2(kh/2)(1 - \sin^2(kh/2))
= 1 + 4|c|\frac{\Delta t}{h} \sin^2(kh/2) (|c|\frac{\Delta t}{h} - 1).
```

因此 CFL 条件确保了 $|M(k)| \le 1$。

$L^\infty$ 稳定性源于以下事实：当满足 CFL 条件时，迭代 \(\bar{u}_j^{n+1}\) 表示为 \(u_j^n, \bar{u}_{j-1}^n, \bar{u}_{j+1}^n\) 的凸组合。（如果网格是准均匀但不均匀，则 \(L^\infty\)-稳定性的条件变为 \(\frac{|c|\Delta t}{h} \le 1\)。）

作为这些性质的结果，我们可以建立恒定速度线性输运的迎风格式的收敛性。

## 定理 3.7
设 \(u_{init} \in C_c^2([0, 2\pi])\)。设 \(u\) 为 [3.13] 的相关解，具有恒定速度 \(a(t,x) = c\)。最后，设 \(0 < T < \infty\)。那么，由 (3.21) 定义的序列 \(\bar{u}_j^n\)，对于满足条件 \(\frac{|c|\Delta t}{h} \le 1\) 的准均匀网格族，满足

```
\max_{0 \le n \le T} \sup_j |\bar{u}_j^n - u(t^n, x_j)| \le C T h
```

其中 \(C\) 取决于 \(\|u\|_{C^2}\)。

### 证明
设 \(e_j^n = \bar{u}_j^n - u(t^n, x_j)\)。我们只处理 \(c > 0\) 的情况，负速度的情况证明相同。我们从递推关系

```
\frac{1}{\Delta t} (e_j^{n+1} - e_j^n) + \frac{c}{h_{j-1/2}} (e_j^n - e_{j-1}^n) = -e_j^{n+1}
```

推导出

```
|e_j^{n+1}| \le |e_j^n| \left( 1 - \frac{c \Delta t}{h_{j-1/2}} \right) + \frac{c \Delta t}{h_{j-1/2}} |e_{j-1}^n| + \Delta t |e_j^{n+1}| \le \sup_k |e_k^n| + C \Delta t h.
```

为了得到这个不等式，我们同时使用了 CFL 条件和一致性估计。因此，通过递推论证得出上述断言。

中心格式的一致性分析 [3.22] 揭示了不稳定性的起源，并提供了如何补救的思路。确实，我们可以将 [3.22] 重写为以下方式：

```
e_j^n = \frac{u(t^{n+1}, x_j) - u(t^n, x_j)}{\Delta t} - c \frac{1}{2h} (u(t^n, x_j + h) - u(t^n, x_j - h))
= \left( \partial_t u + c \partial_x u + \frac{\Delta t}{2} \partial_{tt}^2 u \right)(t^n, x_j) + \tilde{R}_j^n(\Delta t, h)
= \left( \partial_t u + c \partial_x u + c^2 \frac{\Delta t}{2} \partial_{xx}^2 u \right)(t^n, x_j) + \tilde{R}_j^n(\Delta t, h)
```

因为 \(\partial_t u = -c \partial_x u\)，因此 \(\partial_{tt}^2 u = -c \partial_x \partial_t u = c^2 \partial_{xx}^2 u\)。在此背景下，剩余项被评估为 \(|\tilde{R}_j^n(\Delta t, h)| \le C(\Delta t^2 + h^2)\)，其中 \(C\) 取决于 \(u\) 在 \(C^4\) 中的范数。这表明格式 [3.20] 定义了 PDE 的二阶时间和空间一致近似

```
\partial_t v + c \partial_x v + c^2 \frac{\Delta t}{2} \partial_{xx}^2 v = 0.
```

这是一个“反扩散”方程，本质上是不稳定的²。对于迎风格式，同样的分析导致

```
e_j^n = \left( \partial_t u + c \partial_x u + \frac{\Delta t}{2} \partial_{tt}^2 u \right)(t^n, x_j) + \tilde{R}_j^n(\Delta t, h)
\stackrel{\partial_t u = -c \partial_x u}{=} \left( \partial_t u + c \partial_x u + \frac{c}{2} (c \Delta t - h) \partial_{xx}^2 u \right)(t^n, x_j) + \tilde{R}_j^n(\Delta t, h).
```

在 CFL 条件下，系数 \(\delta \triangleq \frac{c}{2}(h - c \Delta t)\) 确实为正，该格式与扩散方程在时间和空间上是二阶一致的

```
\partial_t v + c \partial_x v - \delta \partial_{xx}^2 v = 0.
```

在这种论证类型中，我们可以考虑引入一个人工扩散项（在此背景下，我们谈论的是“人工粘度”），以补偿格式 [3.20] 的反扩散特性。我们假设条件 \(|c|\Delta t/h < 1\) 得到满足。我们因此选择 \(\epsilon > 0\) 取决于离散参数，使得 \(c^2 \frac{\Delta t}{2} = (c \Delta t/h) \frac{h^2}{2 \Delta t} \le \frac{h^2}{2 \Delta t} \ge \epsilon\)，并且我们得到修正方程

```
\partial_t \tilde{v} + c \partial_x \tilde{v} - \left( \epsilon - c^2 \frac{\Delta t}{2} \right) \partial_{xx}^2 \tilde{v} = 0.
```

2 我们可以通过检查满足 \(\partial_t \hat{v}(t, \xi) = (ic\xi + k\xi^2)\hat{v}(t, \xi)\) 的解的傅里叶变换 \(\hat{v}\) 来使自己信服，其中 \(k = c^2 \frac{\Delta t}{2}\)。由此可得 \(\hat{v}(t, \xi) = \exp((ic\xi + k\xi^2)t)\hat{v}(0, \xi)\)。由于 \(k > 0\)，我们由此推断 \(\|\hat{v}(t, \cdot)\|_{L^2} = \|v(t, \cdot)\|_{L^2} \to \infty\) 当 \(t \to \infty\) 时，具有指数级快速增长。





取 \(\epsilon = \frac{h^2}{2\Delta t}\)，可得以下格式

```
\(\frac{\bar{u}_j^{n+1} - \bar{u}_j^n}{\Delta t} = -\frac{c}{2h}(\bar{u}_{j+1}^n - \bar{u}_{j-1}^n) + \frac{1}{2}(\bar{u}_{j+1}^n - 2\bar{u}_j^n + \bar{u}_{j-1}^n).\)
```

这是 Lax-Friedrichs 格式。我们可以验证该格式稳定且一致性阶数为 1。

为了恰当理解“数值扩散”项的影响，我们可以考虑恒速度 \(c > 0\) 下的对流-扩散方程：

```
\(\partial_t u_\delta + c \partial_x u_\delta = \delta \partial_x^2 u_\delta, \quad [3.25]\)
```

其中 \(0 < \delta \ll 1\)。事实上，我们注意到 \(v(t, x) = u_\delta(t/\delta, x + ct/\delta)\) 简单地满足 \(\partial_t v = \partial_x^2 v\)，对于固定初始数据，我们知道该方程的解的表达式。因此，若 \(u_\delta|_{t=0} = u_{\text{init}}\)，则得到

```
\(u_\delta(t, x) = \int_{\mathbb{R}} u_{\text{init}}(y) \exp\left(-\frac{|x-ct-y|^2}{4\delta t}\right) \frac{dy}{\sqrt{4\pi\delta t}}.\)
```

值得注意的是，尽管初始数据不连续，解 \(u_\delta\) 对所有 \(t > 0\) 都是 \(C^\infty\) 的。我们恢复了热方程的正则化效应。在数值模拟中，我们确实会看到对于诱导此类扩散效应的格式，近似解的剖面会发生正则化（参见图 3.13 和 3.14）。尽管如此，我们观察到

```
\(\int_{\mathbb{R}} |u_\delta(t, x) - u_{\text{init}}(x-ct)| \, dx\)
\(= \int_{\mathbb{R}} \left| \int_{\mathbb{R}} e^{-|x-ct-y|^2/(4\delta t)} (u_{\text{init}}(y) - u_{\text{init}}(x-ct)) \frac{dy}{\sqrt{4\pi\delta t}} \right| dx\)
\(\le \int_{\mathbb{R}} \int_{\mathbb{R}} |u_{\text{init}}(y) - u_{\text{init}}(x-ct)| e^{-|x-ct-y|^2/(4\delta t)} \frac{dy}{\sqrt{4\pi\delta t}} dx\)
\(\le \int_{\mathbb{R}} \int_{\mathbb{R}} |u_{\text{init}}(X - \sqrt{4\delta t}Y) - u_{\text{init}}(X)| e^{-Y^2} \frac{dY}{\sqrt{\pi}} dX\)
```

通过变量代换 \(X = x - ct\) 和 \(Y = (x - ct - y)/\sqrt{4\delta t}\)。利用 \(L^1\) 中平移的连续性和勒贝格定理，我们可以得出结论：对于固定的 \(t\)，当 \(\delta\) 趋向于 0 时，\(u_\delta(t, \cdot)\) 在 \(L^1(\mathbb{R})\) 中收敛于 \(u(t, \cdot)\)，即速度为 \(c\) 且初始数据为 \(u_{\text{init}}\) 的输运方程的解。

我们可以进一步选择 \(\epsilon\) 以消去扩散项。因此，在一致性分析中消去了一阶项。所得格式写作

$$ \frac{\bar{u}_j^{n+1} - \bar{u}_j^n}{\Delta t} = - \frac{c}{2h}(\bar{u}_{j+1}^n - \bar{u}_{j-1}^n) + \frac{\Delta t}{2} (\frac{c}{h})^2 (\bar{u}_{j+1}^n - 2\bar{u}_j^n + \bar{u}_{j-1}^n). $$

这是 Lax-Wendroff 格式 [LAX 60]。因此，它在时间和空间上均为二阶一致。

我们对比这些不同的格式，具体细节如下：

- 模拟在区间 [0, 2] 上进行，采用周期边界条件；
- 速度为常数，c = 1.37；
- 时间步和空间步为常数，且满足条件 \(c\Delta t = 0.9h\)。

我们首先使用以下初始数据进行模拟（参见图 3.11）

$u_{\text{init}}(x) = 10 \exp(-100|x - 1|^2).$ [3.26]

我们回顾，精确解是已知的，并表示为 $u_{\text{init}}(x - ct)$。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_321_0.png)

图 3.12 显示了使用格式 [3.20] 得到的解。该解既不满足精确解的正性，也不满足其上界，且随时间出现并增长振荡，这说明了数值不稳定性现象。图 3.14 显示了不同格式与精确解相比得到的解（迎风格式、Lax-Friedrichs 格式、Lax-Wendroff 格式和 Després-Lagoutière 格式，其中后者是 [DES 01] 中描述的最近创新）。我们观察到，迎风格式和 Lax-Friedrichs 格式对解的最大值尊重较差，且它们还倾向于扩散解（数值解在比精确解更大的区间内取显著正值）。Després-Lagoutière 格式的解呈现出更不规则的剖面，并形成平台。Lax-Wendroff 产生的解更好。随着离散化的细化，这些差异会减小。图 3.15 允许验证所述的收敛阶数，证实了视觉上观察到的行为。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_322_0.png)

图 3.12. 使用中心格式对输运方程进行模拟（\(h = 1.34 \times 10^{-2}\)：不同时间 \(0 \le t \le 5\) 的数值解）。

注释 3.6.— 凭借在常微分方程和扩散问题上积累的经验，人们很想放松稳定性约束 \(|c| \Delta t / h < 1\)，并构造一种以隐式格式形式在较不严苛条件下工作的方法。因此，在恒速度 \(c > 0\) 的情况下，我们将写成

```
\frac{u_j^{n+1} - u_j^n}{\Delta t} + c \frac{u_j^{n+1} - u_{j-1}^{n+1}}{h} = 0.
```

![](img/37e215dcb7e89ca3a6f4fef860ad1174_323_0.png)

图 3.13. 使用迎风格式对输运方程进行模拟（\(h = 1.34 \times 10^{-2}\)：不同时间 \(0 \le t \le 5\) 的数值解）。本图彩色版本见 www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_323_1.png)

图 3.14. 输运方程模拟，时刻 \(T = 0.5\) 的数值解（\(h = 1.34 \times 10^{-2}\)）：精确解（Exact）、迎风格式（UpW）、Lax-Friedrichs 格式（LxF）、Lax-Wendroff 格式（LxW）、Després-Lagoutière 格式（SLag）

![](img/37e215dcb7e89ca3a6f4fef860ad1174_324_0.png)

图 3.15. 输运方程模拟，迎风格式（UpW，蓝色）、Lax-Friedrichs 格式（LxF，红色）和 Lax-Wendroff 格式（LxW，绿色）在 \(L^1\) 和 \(L^\infty\) 范数中的误差演化。\(L^1\) 范数用 \(\times\) 表示，\(L^\infty\) 范数用 \(\circ\) 表示；分别参考斜率为 1 和 2 的直线进行比较。本图彩色版本见 www.iste.co.uk/goudon/mathmodel.zip

该格式确实保持解的正性以及 \(L^\infty\) 界。确实，假设对所有 \(j\) 都有 \(0 \le u_j^n \le M\) 且 \(u_{j_0}^{n+1} = \min_j u_j^{n+1}\)（分别 \(u_{j_0}^{n+1} = \max_j u_j^{n+1}\)），则有

```
0 \le u_{j_0}^n = u_{j_0}^{n+1} \left( 1 + c \frac{\Delta t}{h} \right) - c \frac{\Delta t}{h} u_{j_0-1}^{n+1} \le u_{j_0}^{n+1} \left( 1 + c \frac{\Delta t}{h} \right) - c \frac{\Delta t}{h} u_{j_0}^{n+1} = u_{j_0}^{n+1}
```

（分别 \(M \ge u_{j_0}^n \ge u_{j_0}^{n+1}\)）。该格式在 [BOY 12] 中在更一般的条件下进行了分析，且其允许（先验地）使用更大时间间隔的事实使其对某些应用有用。然而，其使用通常出于至少两个原因而被谨慎对待：

- 未知值的更新通过求解线性系统进行

```
(I + \frac{\Delta t}{h} C)U^{n+1} = U^n
```

（由于矩阵严格对角占优，该系统可逆）。如果矩阵 \((I + \frac{\Delta t}{h} C)\) 具有非常稀疏的结构，则其逆 \((I + \frac{\Delta t}{h} C)^{-1}\) 是一个稠密矩阵。因此，网格点 \(x_j\) 处的近似 \(u_j^{n+1}\) 涉及前一离散时刻在计算域内所有点上的解。这与连续问题的有限传播速度原理相矛盾（解 \(u(t^{n+1}, x_j) = u(t^n, x - c\Delta t)\) 仅依赖于 \(y \in [x - c\Delta t, x]\) 处的 \(u(t^n, y)\)）。更准确地说，矩阵 \(C\) 表示为

![](img/37e215dcb7e89ca3a6f4fef860ad1174_325_0.png)

事实上，将线性系统的矩阵 \((\mathbb{I} + \frac{\Delta t}{h} C)\) 表示为 \((1 + \frac{c\Delta t}{h})(\mathbb{I} - \lambda N)\) 很方便，其中 \(N\) 是幂零矩阵

![](img/37e215dcb7e89ca3a6f4fef860ad1174_325_1.png)

且 \(\lambda = \frac{c\Delta t}{1 + \frac{c\Delta t}{h}}\)。因此，逆矩阵的计算变得非常简单；我们得到

![](img/37e215dcb7e89ca3a6f4fef860ad1174_325_2.png)





该矩阵的系数确实为正，这回溯到最大原理得到满足的论证。我们指出，在点 \(x_0\) 处的解的评估取决于位于 \(x_0\) 左侧的所有点上的值。

- 如在 [BRU 97] 中所述，显式和隐式方案产生的近似与方程一致，精度为 \(\partial(\Delta t^2 + \Delta x^2)\)

```
\(\partial_t u_\delta + c \partial_x u_\delta = \delta \partial_{xx}^2 u_\delta\)
```

其中 \(\delta\) 是依赖于所用方案的数值参数的函数

```
\(\delta_{\text{Exp}} = \frac{c}{2}(h - c\Delta t), \qquad \delta_{\text{Imp}} = \frac{c}{2}(h + c\Delta t).\)
```

![](img/37e215dcb7e89ca3a6f4fef860ad1174_326_0.png)

**Figure 3.16.** 利用隐式迎风方案对输运方程进行模拟，并与不同时间的精确解进行比较。有关此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

在显式情况下，我们恢复条件 \(\Delta t \le \frac{h}{2}\)，如果不满足该条件，此对流-扩散方程将不稳定（需检查傅里叶变换的行为），但通过增大 \(\Delta t\)，我们减少了扩散。在隐式情况下，扩散项不会消失，并随 \(\Delta t\) 增大。隐式方案固有地引入了更强的数值扩散，这进一步扭曲了结果。图 3.16 将精确解与隐式迎风方案给出的数值解进行比较：此结果应与图 3.13 进行比较，图 3.13 显示了在相同数值条件下（\(h = 0.0134\)，\(\Delta t = 0.0083\)）显式迎风方案的解。我们清楚地看到，隐式解受到更强的数值扩散影响。此分析由图 3.17 补充，其中我们研究了在固定网格尺寸下，时间步长对显式和隐式方案性能的影响。我们恢复了所述行为：减小时间步长 \(\Delta t\) 会增加显式方案的数值扩散，并减小隐式方案的数值扩散。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_327_0.png)

Figure 3.17. 不同时间步长下显式和隐式迎风方案的行为。有关此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

我们已经看到，当初始数据不连续时，可以为方程 [3.13] 赋予意义。在此情况下研究数值方案的行为很有趣，因为，正如我们稍后将看到的，非线性问题必然会导致此类不连续性的出现。数据现在为（参见图 3.18）

\(u_{\text{init}} = \mathbf{1}_{0 \le x \le 1.2},\) [3.27]

用于图 3.19 所示的模拟。

迎风方案和 Lax-Friedrichs 方案表现出平滑且柔和的解，具有扩展的支集和减小的极值：数值扩散的效应可辨识。Lax-Wendroff 方案在不连续点处呈现出强烈的寄生振荡。Després-Lagoutière [DES 01] 方案在此特定情况下表现出色。从图 3.20 的误差曲线可以看出，不连续性的存在改变了收敛阶。我们还注意到，定理 3.7 明确不适用于此情况，因为解甚至不是连续的！然而，我们可以通过引入稍微更复杂的分析工具来证明所观察误差的估计。研究此类解的“自然”空间是有界变差函数集 BV，其导数（在分布意义下）是一个度量。具体来说，我们说 \( u : \mathscr{S} \subset \mathbb{R} \to \mathbb{R} \) 是 \(\text{BV}(\mathscr{S})\) 的一个元素，如果 \( u \in L^\infty(\mathscr{S}) \) 且存在 \( C > 0 \)，使得对于所有函数 \(\psi \in C_c^1(\mathscr{S})\)，都有

```
\(\left| \int_{\mathscr{S}} u \psi'(x) \, \mathrm{d}x \right| \le C \|\psi\|_{L^\infty}.\)
```

![](img/37e215dcb7e89ca3a6f4fef860ad1174_328_0.png)

**Figure 3.18.** _初始条件_ (3.27)

我们因此用 \(\|u'\|_{\mathscr{M}}\) 表示此类常数 \( C \) 的下确界，并令 \(\|u\|_{\text{BV}} = \|u\|_{L^\infty} + \|u'\|_{\mathscr{M}}\)。定理 3.7 扩展到此类数据，但在 \( L^1 \) 范数下且具有分数收敛阶。

### 定理 3.8.— 设 \( u_{\text{init}} \in \text{BV}([0, 2\pi]) \)。设 \( u \) 为 [3.13] 的关联解，速度恒定 \( a(t,x) = c \)。最后，设 \( 0 < T < \infty \)。那么，由 [3.21] 定义、采用均匀网格尺寸 \( h \) 并在条件 \( |c|\Delta t/h \le 1 \) 下的序列 \(\bar{u}_j^n\) 满足

```
\(\max_{0 \le n \le T} h \sum_j |\bar{u}_j^n - u(t^n, x_j)| \le C \|u_{\text{init}}\|_{\text{BV}}(h + \sqrt{Th}),\)
```

其中 \( C > 0 \) 不依赖于 \( h \)、\( T \) 或数据 \( u_{\text{init}} \)。

### 证明.— 我们引入一组松弛子 \(\zeta_\epsilon(x) = \frac{1}{\epsilon} \zeta(x/\epsilon)\)，其中 \(\zeta \in C_c^\infty(\mathbb{R})\) 支持于 \([-1, +1]\)，为正且积分等于 1。我们设

```
\( u_{\text{init}, \epsilon} = \zeta_\epsilon * u_{\text{init}}(x). \)
```

![](img/37e215dcb7e89ca3a6f4fef860ad1174_329_0.png)

Figure 3.19. 输运方程的模拟，时间 T = .5（h = 1.34·10^-2）的数值解：精确解（Exact）、迎风方案（UpW）、Lax-Friedrichs 方案（LxF）、Lax-Wendroff 方案（LxW）和 Després–Lagoutière 方案（SLag）

![](img/37e215dcb7e89ca3a6f4fef860ad1174_329_1.png)

Figure 3.20. 输运方程的模拟：使用迎风方案在 L^2 范数下的收敛阶，并与斜率为 1 和 1/2 的直线进行比较

我们有 \(u_{\text{init},\epsilon} \in C^2\) 并且不难证明 \(\|u_{\text{init},\epsilon}\|_{\text{BV}} \le \|u_{\text{init}}\|_{\text{BV}}\)，而 \(\|\partial_{xx}^2 u_{\text{init},\epsilon}\|_{L^\infty} = \|\partial_z \zeta_\epsilon * \partial_x u_{\text{init}}\|_{L^\infty} \le \frac{1}{\epsilon} \|\partial_z \zeta\|_{L^\infty} \|u_{\text{init}}\|_{\text{BV}}\)。此外，我们有

\(|u_{\text{init},\epsilon}(x) - u_{\text{init}}(x)| = \left| \int \frac{1}{\epsilon} \zeta\left(\frac{x-y}{\epsilon}\right) (u_{\text{init}}(y) - u_{\text{init}}(x)) \, dy \right| \le \int \int_0^1 \zeta(z) |\partial_x u_{\text{init}}(x + \epsilon \theta z)| \, \epsilon \theta z \, d\theta \, dz\)

这导致

\(\|u_{\text{init},\epsilon} - u_{\text{init}}\|_{L^r} \le \epsilon \|\zeta(z)\|_{L^r} \|u_{\text{init}}\|_{\text{BV}}.\)

接下来，我们利用迎风方案的以下性质：如果序列 \(v_j^n\) 满足

\(v_j^{n+1} = v_j^n - c \frac{\Delta t}{h} (v_j^n - v_{j-1}^n) + \eta_j^n,\)

那么，在条件 \(0 < c \Delta t / h \le 1\) 下，

\(h \sum_j |v_j^{n+1}| \le \left(1 - c \frac{\Delta t}{h}\right) h \sum_j |v_j^{n+1}| + c \frac{\Delta t}{h} h \sum_j |v_{j-1}^{n+1}| + h \sum_j |\eta_j^n| \le h \sum_j |u_j^n| + h \sum_j |\eta_j^n| \le h \sum_j |v_j^n| + h \sum_{k=0}^n \sum_j |\eta_j^k|.\)

我们用 \((t, x) \mapsto u(t, x)\) 和 \((t, x) \mapsto u_\epsilon(t, x)\) 表示 [3.13] 的解，其中 \(a(t, x) = c > 0\) 且初始数据分别为 \(u(0, x) = u_{\text{init}}(x)\)、\(u_\epsilon(0, x) = \zeta_\epsilon * u_{\text{init}}(x)\)。同样，我们用 \(u_j^n\) 和 \(u_{\epsilon,j}^n\) 表示迎风方案的数值解，数据分别为 \(u_j^0 = u_{\text{init}}(x_j)\) 和 \(u_{\epsilon,j}^0 = \zeta_\epsilon * u_{\text{init}}(x_j)\)。方程和方案的线性允许我们写出

\(h \sum_j |u_j^n - u(t^n, x_j)| \le h \sum_j (|u_j^n - u_{\epsilon,j}^n| + |u_{\epsilon,j}^n - u_\epsilon(t^n, x_j)| + |u_\epsilon(t^n, x_j) - u(t^n, x_j)|) \le h \sum_j |u_j^0 - u_{\epsilon,j}^0| + h \sum_j |u_{\epsilon,j}^n - u_\epsilon(t^n, x_j)| + h \sum_j |u_\epsilon(0, x_j) - u(0, x_j)| \le 2h \sum_j |u_{\text{init}}(x_j) - \zeta_\epsilon * u_{\text{init}}(x_j)| + h \sum_j |u_{\epsilon,j}^n - u_\epsilon(t^n, x_j)|.\)




我们设 \( U_\epsilon(x) = u_{\text{Init}}(x) - \zeta_\epsilon * u_{\text{Init}}(x) \)。我们可以计算

```
h \sum_j |U_\epsilon(x_j)| \le h \sum_j \left| h U_\epsilon(x_j) - \int_{x_j}^{x_{j+1}} U_\epsilon(y) \, dy \right| + \sum_j \int_{x_j}^{x_{j+1}} |U_\epsilon(y)| \, dy
\le \sum_j \int_{x_j}^{x_{j+1}} |U_\epsilon(x_j) - U_\epsilon(y)| \, dy + \int |U_\epsilon(y)| \, dy
\le \sum_j \int_{x_j}^{x_{j+1}} \int_0^1 |U'_\epsilon(x_j + \theta(y - x_j))| (y - x_j) \, d\theta \, dy
+ \epsilon \| \zeta(z) \|_{L^1} \| u_{\text{Init}} \|_{\text{BV}}
\le \sum_j \int_0^1 \int_{x_j + \theta(x_{j-1} - x_j)}^{x_j + \theta(x_{j+1} - x_j)} |U'_\epsilon(z)| \, dz \, d\theta \, h \, d\theta + \epsilon \| \zeta(z) \|_{L^1} \| u_{\text{Init}} \|_{\text{BV}}
\le h \| U_\epsilon \|_{\text{BV}} + \epsilon \| \zeta(z) \|_{L^1} \| u_{\text{Init}} \|_{\text{BV}} \le C(h + \epsilon) \| u_{\text{Init}} \|_{\text{BV}}.
```

此外，针对常规数据情况进行的收敛性分析确保

```
h \sum_j |u_{\epsilon,j}^n - u_\epsilon(t^n, x_j)| \le CTh \| \zeta_\epsilon * u_{\text{Init}} \|_{C^2} \le CTh \frac{\| u_{\text{Init}} \|_{\text{BV}}}{\epsilon}.
```

我们因此得到

```
h \sum_j |u_j^n - u(t^n, x_j)| \le C \| u_{\text{Init}} \|_{\text{BV}} \left( h + \epsilon + \frac{Th}{\epsilon} \right).
```

通过对关于 \(\epsilon\) 的右侧项进行最小化，我们由此得出

```
h \sum_j |u_j^n - u(t^n, x_j)| \le C \| u_{\text{Init}} \|_{\text{BV}} (h + \sqrt{Th}). \quad \square
```

让我们回到非均匀网格和有限体离散化的情况，即在当前情况下，假设速度 \(a\) 取正值，

```
u_j^{n+1} = u_j^n - \frac{\Delta t}{h_j} (a_{j+1/2} u_j - a_{j-1/2} u_{j-1}).
```

我们注意到，迎风格式不一致（在有限差意义下）。确实，通过使用 \(u\) 的泰勒展开，我们得到

```
\frac{u(t^{n+1}, x_j) - u(t^n, x_j)}{\Delta t} = \frac{1}{h_j} (a(x_{j+1/2}) u(t^n, x_j) - a(x_{j-1/2}) u(t^n, x_{j-1}))
= \frac{u(t^{n+1}, x_j) - u(t^n, x_j)}{\Delta t} + \frac{1}{h_j} (a(x_{j+1/2}) u(t^n, x_{j+1/2})
- a(x_{j-1/2}) u(t^n, x_{j-1/2}) + \frac{a(x_{j+1/2})}{h_j} (u(t^n, x_j) - u(t^n, x_{j+1/2}))
- \frac{a(x_{j-1/2})}{h_j} (u(t^n, x_{j-1}) - u(t^n, x_{j-1/2}))
= (\partial_t u + \partial_x (au))(t^n, x_j)
+ a(x_{j+1/2}) \partial_x u(t^n, x_{j+1/2}) \frac{x_j - x_{j+1/2}}{h_j}
- a(x_{j-1/2}) \partial_x u(t^n, x_{j-1/2}) \frac{x_j - x_{j-1/2}}{h_j} + R_j^n.
```

误差项 \(R_j^n\) 在 \(\Delta t, h \to 0\) 时趋于 0。然而，展开中的主导项为

```
a(x_{j+1/2}) \partial_x u(t^n, x_{j+1/2}) \frac{x_j - x_{j+1/2}}{h_j} - a(x_{j-1/2}) \partial_x u(t^n, x_{j-1/2}) \frac{x_{j-1} - x_{j-1/2}}{h_j}
```

为

```
-a \partial_x u(t^n, x_j) \frac{1}{2} (\frac{h_j}{2} - \frac{h_{j-1}}{2}) = -a \partial_x u(t^n, x_j) \frac{1}{2} (1 - \frac{h_{j-1}}{h_j}).
```

对于一般网格，这一项不会抵消，也不会趋于 0。

尽管在任意网格上有限体格式在有限差意义下不一致，我们仍将能够通过采用非常不同的视角（此处针对 \(a(t,x) = c > 0\) 的情况）来建立 FV 格式在 \(L^2\) 范数下的收敛性。我们引入算子 \(A_h\)，它将 \(u = (u_1, ..., u_{N_h}) \in \mathbb{R}^{N_h}\) 关联到 \(\mathbb{R}^{N_h}\) 中的一个向量，其坐标由以下给出

```
[A_h u]_j = -c \frac{1}{h_j} (u_j - u_{j-1}),
```

采用约定 \(u_0 = u_{N_h}\)（周期性条件）。对于 \(\tau > 0\)，我们有

```
[(I + \tau A_h) u]_j = (1 - c \frac{\tau}{h_j}) u_j + c \frac{\tau}{h_j} u_{j-1}
```

这在 \(0 < \tau \le \frac{kh}{c}\) 时表现为 \(u_j\) 和 \(u_{j-1}\) 的凸组合。在这种情况下，我们因此有

\(||| 1 + \tau A_h ||| \le 1.\)

作为结果，我们也有

\(e^{t A_h} = e^{-\tau} e^{(t+\tau) A_h} = e^{-\tau} \sum_{n=0}^\infty \frac{\tau^n}{n!} (1 + t/\tau A_h)^n\)

通过取 \(\tau \ge tc/kh\)，它满足

\(||| e^{t A_h} ||| \le e^{-\tau} \sum_{n=0}^\infty \frac{\tau^n}{n!} = 1.\)

我们首先关注半离散问题，考虑 \(t \mapsto \tilde{u}(t) \in \mathbb{R}^{N_h}\) 是以下问题的解

\(\frac{d}{dt} \tilde{u}(t) = A_h \tilde{u}(t), \quad \tilde{u}_j(0) = \int_{x_{j-1/2}}^{x_{j+1/2}} u_{init}(y) \, dy.\)

我们因此有 \(\tilde{u}(t) = e^{t A_h} \tilde{u}(0)\) 并设定

\(\tilde{u}_h(t, x) = \sum_{j=1}^{N_h} \tilde{u}_j(t) \mathbf{1}_{x_{j-1/2} \le x < x_{j+1/2}}.\)

我们计算

\(\frac{1}{2} \frac{d}{dt} \int |\tilde{u}_h - u|^2 \, dx = \frac{1}{2} \frac{d}{dt} \left\{ \int |\tilde{u}_h| \, dx + \int |u|^2 \, dx - 2 \int \tilde{u}_h u \, dx \right\}\)
\(= \frac{1}{2} \frac{d}{dt} \sum_{j=1}^{N_h} h_j |\tilde{u}_j|^2 + 0 - \frac{d}{dt} \left( \sum_{j=1}^{N_h} \tilde{u}_j \int_{x_{j-1/2}}^{x_{j+1/2}} u \, dx \right)\)
\(= - \sum_{j=1}^{N_h} c \tilde{u}_j (\tilde{u}_j - \tilde{u}_{j-1}) + \sum_{j=1}^{N_h} \frac{c}{h_j} (\tilde{u}_j - \tilde{u}_{j-1}) \int_{x_{j-1/2}}^{x_{j+1/2}} u \, dx + \sum_{j=1}^{N_h} \tilde{u}_j \int_{x_{j-1/2}}^{x_{j+1/2}} c \partial_2 u \, dx\)

= - \frac{c}{2} \sum_{j=1}^{N_h} (\tilde{u}_j - \tilde{u}_{j-1})^2 \\
+ \underbrace{c \sum_{j=1}^{N_h} (\tilde{u}_j - \tilde{u}_{j-1}) u(t, x_{j-1/2}) + c \sum_{j=1}^{N_h} \tilde{u}_j (u(t, x_{j+1/2}) - u(t, x_{j-1/2}))}_{=0} \\
+ c \sum_{j=1}^{N_h} \frac{\tilde{u}_j - \tilde{u}_{j-1}}{h_j} \left( \int_{x_{j-1/2}}^{x_{j+1/2}} u dx - h_j u(t, x_{j-1/2}) \right) .

我们因此使用柯西-施瓦茨不等式和杨不等式 \(ab \le \frac{1}{4}a^2 + b^2\) 来估计

\frac{1}{2} \frac{d}{dt} \int |\tilde{u}_h - u|^2 dx + c \sum_{j=1}^{N_h} (\tilde{u}_j - \tilde{u}_{j-1})^2 \\
\le c \sum_{j=1}^{N_h} \left( \frac{1}{h_j} \int_{x_{j-1/2}}^{x_{j+1/2}} u dx - u(t, x_{j-1/2}) \right)^2 \\
\le c \sum_{j=1}^{N_h} \left( \frac{1}{h_j} \int_{x_{j-1/2}}^{x_{j+1/2}} (u(t,x) - u(t, x_{j-1/2})) dx \right)^2 \\
\le \sum_{j=1}^{N_h} \frac{c}{h_j^2} \left( \int_{x_{j-1/2}}^{x_{j+1/2}} \int_0^1 \partial_x u(t, x_{j-1/2} + \theta(x - x_{j-1/2})) (x - x_{j-1/2}) d\theta dx \right)^2 \\
\le \sum_{j=1}^{N_h} \frac{c}{h_j^2} \int_0^1 \int_{x_{j-1/2}}^{x_{j+1/2}} |\partial_x u(t, x_{j-1/2} + \theta(x - x_{j-1/2}))|^2 dx d\theta \\
\times \int_0^1 \int_{x_{j-1/2}}^{x_{j+1/2}} (x - x_{j-1/2})^2 dx d\theta \\
\le \frac{c}{3} \sum_{j=1}^{N_h} h_j \int_0^1 \int_{x_{j-1/2}}^{x_{j+1/2}} |\partial_x u(t, x_{j-1/2} + \theta(x - x_{j-1/2}))|^2 dx d\theta \\
\le \frac{c}{3} \sum_{j=1}^{N_h} h_j \int_0^1 \int_{x_{j-1/2}}^{x_{j+1/2}} |\partial_x u(t, z)|^2 dz d\theta \le \frac{c}{3} \| \tilde{u}_h \|_{H^1}^2 h .

我们已建立存在 \( C > 0 \)，使得对于 \( 0 \le t \le T \)

\(\|(\tilde{u}_h - u)(t)\|_{L^2} \le \|(\tilde{u}_h - u)(0)\|_{L^2} + C\|u_t^2\|_{H^1} \sqrt{Th}.\)

为了结束，还剩下半离散模型与数值模型之间误差的评估。现在，我们有

\(\tilde{u}_j(t^{n+1}) = \tilde{u}_j(t^n) + \int_{t^n}^{t^{n+1}} [A_h \tilde{u}_j](s) \, ds\)
\(= \tilde{u}_j(t^n) + \Delta t [A_h \tilde{u}_j](t^n) + \left[ A_h \int_{t^n}^{t^{n+1}} (\tilde{u}(s) - \tilde{u}(t^n)) \, ds \right]_j.\)

由此可知 \( e_j^n = u_j^n - \tilde{u}_j(t^n) \) 满足

\( e_j^{n+1} = e_j^n + \Delta t [A_h e^n]_j + \eta_j^n \)

其中

\(\eta_j^n = [A_h r^n]_j, \quad r_j^n = \int_{t^n}^{t^{n+1}} (\tilde{u}_j(s) - \tilde{u}_j(t^n)) \, ds.\)

递归论证立即得出

\( e^n = ((\mathbb{I} + \Delta t A_h)^n e^0 + \Delta t \sum_{k=0}^{n-1} ((\mathbb{I} + \Delta t A_h)^{n-1-k} A_h r^k. \)

我们因此被引导去评估算子的范数

\( B_m = ((\mathbb{I} + \Delta t A_h)^m A_h. \)

稳定性约束导致参数的要求

\( \lambda = \frac{c \Delta t}{kh} \)

是 \( ]0, 1[ \) 的一个元素。我们因此有

\( B_m = \left( (1 - \lambda) \mathbb{I} + \lambda \left( \mathbb{I} + \frac{kh}{c} A_h \right) \right)^m A_h \)
\( = \sum_{\ell=0}^m C_m^\ell (1 - \lambda)^{m-\ell} \lambda^\ell \left( \mathbb{I} + \frac{kh}{c} A_h \right)^\ell \left( \mathbb{I} + \frac{kh}{c} A_h - \mathbb{I} \right) \frac{c}{kh}.




我们设 \(a_{m,\ell} = C_m^\ell(1-\lambda)^{m-\ell}\lambda^\ell\) 对于 \(\ell \in \{0, ..., m\}\)，否则 \(a_{m,\ell} = 0\)，以便

```
\(B_m = \frac{c}{kh} \sum_\ell a_{m,\ell} \left\{ \left( \mathbb{I} + \frac{kh}{c} A_h \right)^{\ell+1} - \left( \mathbb{I} + \frac{kh}{c} A_h \right)^\ell \right\}\)
\(= \frac{\lambda}{\Delta t} \sum_\ell (a_{m,\ell-1} - a_{m,\ell}) \left( \mathbb{I} + \frac{kh}{c} A_h \right)^\ell.\)
```

我们直接计算

```
\(a_{m,\ell-1} - a_{m,\ell} = (1-\lambda)^{m-\ell}\lambda^{\ell-1} \frac{m!}{\ell!(m-\ell)!} (\ell(1-\lambda) - (m-\ell)\lambda)\)
\(= (1-\lambda)^{m-\ell}\lambda^{\ell-1} \frac{m!}{\ell!(m-\ell)!} (\ell - m\lambda).\)
```

由于 \(\|\mathbb{I} + \frac{kh}{c} A_h\| \le 1\)，这得到

```
\(\|B_m\| \le \frac{\lambda}{\Delta t} \left( \sum_{0 \le \ell \le m\lambda} (a_{m,\ell} - a_{m,\ell-1}) + \sum_{\ell > m\lambda} (a_{m,\ell-1} - a_{m,\ell}) \right) = 2 \frac{\lambda}{\Delta t} a_{m,\ell_0}\)
```

其中 \(\ell_0\) 是 \(m\lambda\) 的向下取整函数。为了结束，我们将使用估计

```
\(0 \le a_{m,\ell} \le \min \left( 1, \frac{2}{\sqrt{\lambda(1-\lambda)m}} \right).\) [3.28]
```

假设该不等式成立，我们得到

```
\(\left\| \Delta t \sum_{k=0}^{n-1} (\mathbb{I} + \Delta t A_h)^{n-1-k} A_h r^k \right\| \le \Delta t \sum_{k=0}^{n-1} \|\mathbb{I} + \Delta t A_h\|^{n-1-k} \|r^k\|\)
\(\le \Delta t \sum_{k=0}^{n-1} \frac{\lambda}{2\Delta t} \min \left( 1, \frac{2}{\sqrt{\lambda(1-\lambda)(n-1-k)}} \right) \|r^k\|\)
\(\le 2\lambda \sup_{k \in \{0, ..., n-1\}} \|r^k\| \left( 2 + \sum_{m=2}^{n-1} \frac{2}{\sqrt{\lambda(1-\lambda)m}} \right)\)
\(\le 2\lambda \sup_{k \in \{0, ..., n-1\}} \|r^k\| \left( 2 + \frac{2}{\sqrt{\lambda(1-\lambda)}} \sum_{m=1}^{n-1} \int_m^{m+1} \frac{dy}{\sqrt{y}} \right)\)
\(\le 2\lambda \sup_{k \in \{0, ..., n-1\}} \|r^k\| \left( 2 + \frac{2}{\sqrt{\lambda(1-\lambda)}} 2(\sqrt{n}-1) \right).\)
```

现在 \(\lambda(1-\lambda) \le 1/2\)，所以 \(2 - \frac{4}{\sqrt{\lambda(1-\lambda)}} \le 0\)，我们因此得到

```
\(\left\| \Delta t \sum_{k=0}^{n-1} (I + \Delta t A_h)^{n-1-k} A_h r^k \right\| \le \lambda \sup_{k \in \{0, \dots, n-1\}} \|r^k\| \frac{8\sqrt{n}}{\sqrt{\lambda(1-\lambda)}}.\)
```

我们现在回顾

```
\(r_j^n = \int_{t^n}^{t^{n+1}} \int_{t^n}^s \frac{d}{d\sigma} \tilde{u}(\sigma) d\sigma ds = \int_{t^n}^{t^{n+1}} \int_{t^n}^s [A_h \tilde{u}]_j(\sigma) d\sigma ds\)
```

所以

```
\(\|r^n\| \le \int_{t^n}^{t^{n+1}} \int_{t^n}^{t^{n+1}} \|A_h\| \|\tilde{u}(\sigma)\| d\sigma ds = \int_{t^n}^{t^{n+1}} \int_{t^n}^{t^{n+1}} \|A_h\| \|e^{\sigma A_h} \tilde{u}(0)\| d\sigma ds\)
\(\le \Delta t^2 \|A_h\| \sup_{\sigma \ge 0} \|e^{\sigma A_h}\| \|\tilde{u}(0)\|\)
```

现在我们可以设定不等式

```
\(\|A_h\| \le \frac{c}{kh} \left( \|I + \frac{kh}{c} A_h\| + \|I\| \right) \le \frac{2c}{kh}.\)
```

并且我们回顾 \(\|e^{\sigma A_h}\| \le 1\)。我们因此得到

```
\(\|r^n\| \le \frac{2c \Delta t^2}{kh} \|\tilde{u}(0)\| = 2\lambda \Delta t \|\tilde{u}(0)\|.\)
```

由此我们推断

```
\(\left\| \Delta t \sum_{k=0}^{n-1} (I + \Delta t A_h)^{n-1-k} A_h r^k \right\| \le \frac{16 \lambda^2 \Delta t \sqrt{n}}{\sqrt{\lambda(1-\lambda)}} \|\tilde{u}(0)\|\)
\(= \frac{16 \lambda^2}{\sqrt{1-\lambda}} \sqrt{\frac{n \Delta t}{c}} \sqrt{kh} \|\tilde{u}(0)\|.\)
```

因此，我们可以找到一个常数 \(C > 0\)，它依赖于速度 \(c\) 和 \(\lambda \in ]0, 1[\)，使得

```
\(\|u^n - \tilde{u}(t^n)\| \le \underbrace{\|u^0 - \tilde{u}(0)\|}_{=0} + C \sqrt{Th}.\)
```

我们引入分段常数函数

```
u_h^n(x) = \sum_{j=1}^{N_h} u_j^n \mathbf{1}_{x_{j-1/2} \le x < x_{j+1/2}}.
```

利用三角不等式，我们得出

```
\|u_h^n - u(t^n)\|_{L^2} \le \|u_h^n - \tilde{u}(t^n)\|_{L^2} + \|\tilde{u}(t^n) - u(t^n)\|_{L^2}
```

```
\le \|\tilde{v}(0) - u(0)\|_{L^2} + M\sqrt{Th},
```

对于某个与 \(c\) 和 \(\lambda\) 无关的常数 \(M > 0\)。

为了证明 [3.28]，起点是注意到 \(C_m^\ell \alpha^\ell \beta^{m-\ell}\) 可以解释为 \(2\pi\)-周期函数 \(\theta \mapsto (\alpha + \beta e^{i\theta})^m\) 的第 \(\ell\) 个傅里叶系数，因为

```
\frac{1}{2\pi} \int_0^{2\pi} (\alpha + \beta e^{i\theta})^m e^{-i\ell\theta} \, d\theta = \frac{1}{2\pi} \sum_{k=0}^m C_m^k \alpha^{m-k} \beta^k \int_0^{2\pi} e^{i\theta(k-\ell)} \, d\theta
= \sum_{k=0}^m C_m^k \alpha^{m-k} \beta^k \delta_{k,\ell} = C_m^\ell \alpha^{m-\ell} \beta^\ell.
```

现在，三角学的经典公式允许我们重写

```
(\alpha + \beta e^{i\theta})^m = (\alpha^2 + \beta^2 + 2\alpha\beta \cos(\theta))^{m/2} = \left((\alpha + \beta)^2 - 4\alpha\beta \sin^2(\theta/2)\right)^{m/2}
```

同时使用初等不等式 \(\sin^2(\theta/2) \ge \frac{\theta^2}{\pi^2}\) 对所有 \(0 \le \theta \le \pi\) 以及 \(1 - x \le e^{-x}\) 对所有 \(x \ge 0\)，我们得到

```
\frac{1}{2\pi} \int_0^{2\pi} (\alpha + \beta e^{i\theta})^m e^{-i\ell\theta} \, d\theta = \frac{1}{\pi} \int_0^\pi \left((\alpha + \beta)^2 - 4\alpha\beta \sin^2(\theta/2)\right)^{m/2} \, d\theta
\le \frac{(\alpha + \beta)^2}{\pi} \int_0^\pi \left(1 - 4 \frac{\alpha\beta}{(\alpha + \beta)^2} \frac{\theta^2}{\pi^2}\right)^{m/2} \, d\theta
\le \frac{(\alpha + \beta)^2}{\pi} \int_0^\infty \exp \left(m \frac{2\alpha\beta}{\pi^2(\alpha + \beta)^2} \theta^2\right) \, d\theta
\le \frac{(\alpha + \beta)^2}{\pi} \int_0^\infty \exp \left(m \frac{2\alpha\beta}{\pi^2(\alpha + \beta)^2} \theta^2\right) \, d\theta = \frac{(\alpha + \beta)^3}{\sqrt{2m\alpha\beta}}.
```

虽然问题看起来非常简单，但有限体积方案的分析调用了相当复杂的论证。这种分析具有真正的价值，受到扩展到多维框架、使用一般几何构造的离散网格以及非线性证明的推动。因此，这是一个当前的研究主题，特别是由 [KUZ 76] 开启。有可用的证明给出了可积数据 $L^1 \cap BV$ 在 $L^\infty(0, T; L^1(\mathbb{R}^n))$ 范数中的 $\mathscr{H}(h^{1/2-})$ 收敛，或者对于所有 $\epsilon > 0$ 的 Lipschitz 数据在 $L^\infty((0, T) \times \mathbb{R}^n))$ 范数中的 $\mathscr{H}(h^{1/2-\epsilon})$ 收敛。该分析的细节见 [MER 07, MER 08]，而一种非常原创的视角，将数值方案用马尔可夫链来解释，在 [DEL 11] 中得到发展。在这里，我们遵循了 [DES 04a, DES 04b] 中提出的论证。

### 3.2.5. 二维模拟

一旦我们有了处理一维传输的有效方案，通过方向分解方法获得多维方案就相对简单了。该想法受到求解微分系统的启发

$$
\frac{d}{dt}X = (A + B)X
$$

通过一种方法，我们依次求解仅涉及矩阵 $A$ 的系统，然后求解仅涉及矩阵 $B$ 的系统。更具体地说，已知 $X_n$，我们首先求解 $[n\Delta t, (n+1)\Delta t]$

$$
\frac{d}{dt}Y = AY, \quad Y(n\Delta t) = X_n,
$$

然后我们求解，仍在 $[n\Delta t, (n+1)\Delta t]$ 上

$$
\frac{d}{dt}Z = BZ, \quad Z(n\Delta t) = Y((n+1)\Delta t)
$$

并设定

$$
X_{n+1} = Z((n+1)\Delta t).
$$

换句话说，既然我们知道如何精确求解这两个方程，我们就有

$$
Y((n+1)\Delta t) = e^{A\Delta t}X_n, \quad X_{n+1} = e^{B\Delta t}e^{A\Delta t}X_n.
$$

我们必须将此表达式与精确解进行比较

$$
X((n+1)\Delta t) = e^{(A+B)\Delta t}X(n\Delta t).
$$

通过记 $e_n = X(n\Delta t) - X_n$，我们因此得到

$e_{n+1} = e^{B\Delta t} e^{A\Delta t} e_n + [e^{(A+B)\Delta t} - e^{B\Delta t} e^{A\Delta t}] X(t_n).$

现在，我们有

$e^{(A+B)\Delta t} = \mathbb{I} + (A+B)\Delta t + (A^2 + AB + BA + B^2)\frac{\Delta t^2}{2} + H_1(\Delta t)\Delta t^2$

和

$e^{B\Delta t} e^{A\Delta t} = \mathbb{I} + A\Delta t + B\Delta t + A^2\frac{\Delta t^2}{2} + B^2\frac{\Delta t^2}{2} + BA\Delta t^2 + H_2(\Delta t)\Delta t^2$

其中 $\lim_{\Delta t \to 0} H_j(\Delta t) = 0$。由此可得

$e^{(A+B)\Delta t} - e^{B\Delta t} e^{A\Delta t} = (AB - BA)\frac{\Delta t^2}{2} + H(\Delta t)\Delta t^2$

其中 $\lim_{\Delta t \to 0} H(\Delta t) = 0$。我们设定 $0 < T < \infty$ 并设定 $\Delta t = T/N$，其中 $N$ 为非零整数。我们因此可以找到一个常数 $C_T > 0$，使得对于所有 $n \in \{0, ..., N\}$，我们有

$|e_{n+1}| \le C_T(|e_n| + \Delta t^2).$

然后，通过递推，我们得到（其中 $e_0 = X(0) - X_0 = 0$）

$|e_n| \le C_T n \Delta t^2 \le TC_T \Delta t.$

- 该分解因此在 $\Delta t$ 中引入了一阶误差。我们可以通过以下策略改进这种分解误差：
  - 在 $[n\Delta t, (n+1/2)\Delta t]$ 上求解 $\frac{d}{dt}Y = AY, \quad Y(n\Delta t) = X_n,$
  - 在 $[n\Delta t, (n+1)\Delta t]$ 上求解 $\frac{d}{dt}Z = BZ, \quad Z(n\Delta t) = Y((n+1/2)\Delta t),$
  - 在 $[n\Delta t, (n+1/2)\Delta t]$ 上求解 $\frac{d}{dt}\tilde{Y} = A\tilde{Y}, \quad \tilde{Y}(n\Delta t) = Z((n+1)\Delta t).$

我们因此设定 $X_{n+1} = \tilde{Y}((n+1/2)\Delta t)$。换句话说，我们有

$X_{n+1} = e^{A\Delta t/2} e^{B\Delta t} e^{A\Delta t/2} X_n.$





这种分解，称为 *斯特朗分解*，在 \(\Delta t\) 中诱导出二阶误差。

我们可以从这种推理中汲取灵感，以数值求解方程

\[
\partial_t \rho + \partial_x(u\rho) + \partial_y(v\rho) = 0,
\]

在域 \(\Omega = [0, \ell] \times [0, L]\) 上，给定 \(u, v : \Omega \to \mathbb{R}\)，令算子 \(\partial_x(\bullet)\) 扮演 \(A\) 的角色，算子 \(\partial_y(\bullet)\) 扮演 \(B\) 的角色。因此，我们考虑 \(\Omega\) 的步长为 \(\Delta x, \Delta y\) 的网格，给定 \(\rho_{i,j}^n\)，即 \(\rho(n\Delta t, i\Delta x, j\Delta y)\) 的近似，我们首先定义

\[
\rho_{i,j}^* = \rho_{i,j}^n - \frac{\Delta t}{\Delta x}(F_{i+1/2,j} - F_{i-1/2,j}),
\]
\[
F_{i+1/2,j} = [u((i+1/2)\Delta x, j\Delta y)]_+ \rho_{i,j}^n + [u((i+1/2)\Delta x, j\Delta y)]_- \rho_{i+1,j}^n
\]

其中 \([z]_+ = \max(0, z) \ge 0, [z]_- = \min(0, z) \le 0\)，然后我们设定

\[
\rho_{i,j}^{n+1} = \rho_{i,j}^* - \frac{\Delta t}{\Delta y}(G_{i,j+1/2} - G_{i,j-1/2}),
\]
\[
G_{i,j+1/2} = [v(i\Delta x, (j+1/2)\Delta y)]_+ \rho_{i,j}^* + [v(i\Delta x, (j+1/2)\Delta y)]_- \rho_{i,j+1}^*.
\]

我们使用此方案进行输运方程模拟，其中 \(\ell = 1 = L\) 且速度场为

\[
u(x, y) = -\sin(\pi x) \cos(\pi y), \quad v(x, y) = \cos(\pi x) \sin(\pi y).
\]

该向量场在图 3.21 中表示；我们可以看到它使密度 \(\rho\) 顺时针旋转。初始数据

\[
\rho_{\text{init}}(x, y) = \exp(-500((x - 0.25)^2 + (y - 0.5)^2))
\]

并在图 3.22 中表示。解的演化在图 3.23 中给出（\(\Delta x = 1/100, \Delta y = 1/120\)，CFL 数 = 0.4）：我们清楚地看到速度场施加的旋转效应。然而，此结果并不十分令人满意，因为数值扩散显著；数值解的支撑集变宽，并且从图 3.24 可以清楚地看出，在最终时间 \(T = 1.5\) 时，解的最大值被非常明显地低估了。关于这种方法最后要说的是，它本质上强制使用笛卡尔网格。然而，在实践中，对于涉及变系数和复杂几何的方程，使用更一般的网格可能具有吸引力。这是推动有限体积方法发展的原因之一。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_342_0.png)

图 3.21. 2D 速度场

![](img/37e215dcb7e89ca3a6f4fef860ad1174_342_1.png)

图 3.22. 初始 2D 条件。有关此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

### 3.2.6. 朊病毒增殖的动力学

我们在这里对海绵状脑病的发展进行数学建模感兴趣，这是一种人类形式被称为“克雅病”的疾病，由称为朊病毒的传染性因子作用引起。相同的论点也适用于其他病理的描述，例如阿尔茨海默病。朊病毒由蛋白质 PrPC 的一种修饰形式组成，称为 PrPSc。PrPC 分子存在于体内并在代谢中发挥保护作用。该疾病对应于 PrPC 分子聚集体的形成，这些聚集体比游离形式更稳定且耐受治疗。聚集的 PrPSc 分子的存在促进新聚集体的形成；这导致游离 PrPC 分子数量减少，从而导致自然防御的消失，进而导致不可逆的神经元损伤。该疾病机制的描述基于以下假设。我们采用“连续”描述，其中聚集分子由其大小 x ≥ 0 表征，而 PrPC 被视为相对于聚集体大小无限小的单体。PrPC 和 PrPSc 分子受到：

- 单体和聚集体的自然代谢降解，其速率分别为 γ 和 μ(x)，
- 由速率 τ(x) 描述的聚合机制，其中 PrPC 单体附着在 PrPSc 分子上形成更长的链；
- 聚集体断裂成更短链的断裂机制。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_343_0.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_343_1.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_343_2.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_343_3.png)

**图 3.23.** 不同时间下输运方程的解。有关此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_344_0.png)

图 3.24. 时间 \(T = 1.5\) 时输运方程的解。有关此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

朊病毒增殖的动力学可以描述为时间 \(t \ge 0\) 时 PrP\(^C\) 种群（表示为 \(V(t)\)）的演化，以及时间 \(t \ge 0\) 时大小 \(x \ge 0\) 的聚合物密度 \(u(t, x)\)。更准确地说，\(\int_a^b u(t, x) dx\) 给出了在时间 \(t \ge 0\) 时大小介于 \(a\) 和 \(b\) 之间的聚合物数量。断裂现象受阈值效应影响：存在一个临界大小 \(x_0 \ge 0\)，在此大小以下聚集体不稳定并立即溶解为单体形式。聚集由两个参数描述：断裂速率 \(\beta(x)\) 和概率密度，写作 \(x \mapsto \kappa(x, y)\)，即大小为 \(y\) 的聚合物断裂为大小为 \(x\) 的链和大小为 \(y - x\) 的链的概率。显然，这仅在 \(y \ge x\) 时有意义。因此，断裂核满足自然对称性质

\[
\kappa(y - x, y) = \kappa(x, y)
\]

以及归一化约束

\[
\int_0^\infty \kappa(x, y) dx = \begin{cases} 0 & \text{if } y \le x_0, \\ 1 & \text{if } y > x_0. \end{cases}
\]

我们因此得到以下系统，它耦合了一个常微分方程与一个积分-微分性质的方程，

\[
\begin{cases} 
\frac{d}{dt} V(t) = \lambda - \gamma V(t) - V(t) \int_0^\infty \tau(x) u(t, x) dx \\ 
\quad + 2 \int_0^{x_0} x \left( \int_{x_0}^\infty \beta(y) \kappa(x, y) u(t, y) dy \right) dx, \\ 
\frac{\partial}{\partial t} u(t, x) + V(t) \frac{\partial}{\partial x} (\tau(x) u(t, x)) \\ 
\quad = -(\mu(x) + \beta(x)) u(t, x) + 2 \int_x^\infty \beta(y) \kappa(x, y) u(t, y) dy, 
\end{cases}
\]
[3.29]

对于 \( t \ge 0, x \ge x_0 \)，其中 \( \lambda > 0 \) 是单体的自然源。因子 2 考虑了断裂 \( y \to (y-x, x) \) 和 \( y \to (x, y-x) \) 的对称性，它们有助于形成大小为 \( x \) 的聚合物。问题由初始条件 \( V(0) = V_0, u(0, x) = u_0(x) \) 和边界条件 \( u(t, x_0) = 0 \) 完成，后者考虑到大小小于或等于 \( x_0 \) 的单体会瞬间断裂且不可观测。

关于 \(\kappa\) 的假设的一个关键后果是等式 \( \int_0^y x\kappa(x, y) \, \mathrm{d}x = y/2 \)。这导致以下计算：

\[
\int_0^y y\kappa(x, y) \, \mathrm{d}x = \int_0^y y\kappa(y-x, y) \, \mathrm{d}x = \int_0^y (y-z)\kappa(z, y) \, \mathrm{d}z
\]
\[
= \frac{y}{2} \int_0^y \kappa(x, y) \, \mathrm{d}x = \frac{y}{2}.
\]

该关系表达了质量守恒性质：初始片段的质量（与 \( y \) 成正比）包含在大小为 \( x \) 和 \( y-x \) 的断裂产物中。因此我们观察到

\[
\frac{\mathrm{d}}{\mathrm{d}t} \left( V(t) + \int_{x_0}^\infty xu(t, x) \, \mathrm{d}x \right) = \lambda - \gamma V(t) - \int_{x_0}^\infty \mu(x)xu(t, x) \, \mathrm{d}x.
\]

该计算基于分部积分并利用以下观察：

\[
2 \int_{x_0}^\infty x \int_x^\infty \beta(y)\kappa(x, y)u(t, y) \, \mathrm{d}y \, \mathrm{d}x + 2 \int_0^{x_0} x \left( \int_{x_0}^\infty \beta(y)\kappa(x, y)u(t, y) \, \mathrm{d}y \right) \, \mathrm{d}x
\]
\[
= 2 \int_{x_0}^\infty \left( \int_{x_0}^y x\kappa(x, y) \, \mathrm{d}x \right) \beta(y)u(t, y) \, \mathrm{d}y + 2 \int_{x_0}^\infty \left( \int_0^{x_0} x\kappa(x, y) \, \mathrm{d}x \right) \beta(y)u(t, y) \, \mathrm{d}y
\]
\[
= 2 \int_{x_0}^\infty \left( \int_0^y x\kappa(x, y) \, \mathrm{d}x \right) \beta(y)u(t, y) \, \mathrm{d}y = 2 \int_{x_0}^\infty \frac{y}{2} \beta(y)u(t, y) \, \mathrm{d}y.
\]

### 简化模型

首先，我们可以假设

- 降解速率 \( \mu \) 和聚合速率 \( \tau \) 不依赖于大小变量；
- 断裂速率与聚集体大小成正比：\( \beta(x) = \bar{\beta}x \)，其中 \( \bar{\beta} \) 为正常数；
- 断裂概率在聚集体长度上是均匀的：若 \( y \le x_0 \) 或 \( y \le x \)，则 \( \kappa(x, y) = 0 \)；若 \( y > x_0 \) 且 \( y > x > 0 \)，则 \( \kappa(x, y) = 1/y \)。





有了这些定义，当其不为零时，乘积 \(\beta(y)\kappa(x,y)\) 简单地取值 \(\bar{\beta}\)。这些假设使我们能够为 \(V(t)\)、聚合物总数 \(U(t) = \int_0^\infty u(t,x) \, dx\) 和 \(P(t) = \int_0^\infty x \, u(t,x) \, dx\) 获得一个封闭常微分方程组，后者给出了团聚形式中的单体数量（或，按比例系数计，聚合物的质量）。事实上，我们得到

\[
\left\{\begin{array}{l} \frac{d}{dt} U = \bar{\beta} P - (\mu + 2\bar{\beta}x_0) U, \\ \frac{d}{dt} V = \lambda - \gamma V - \tau V U + \bar{\beta}x_0^2 U, \\ \frac{d}{dt} P = \tau V U - \mu P - \bar{\beta}x_0^2 U. \end{array}\right. \tag{3.30}
\]

（我们或许可以注意到，这个系统的结构与1.2.7节中研究的系统非常相似。）分析始于

### 定理 3.9.- 对于所有初始值 \((U_0, V_0, P_0) \in \mathscr{X} = \{(a,b,c) \in \mathbb{R}^3, a \ge 0, b \ge 0, c \ge x_0 a\}\)，问题 [3.30] 承认一个唯一解 \(t \mapsto (U(t), V(t), P(t)) \in \mathscr{X}\)，定义在 \([0, +\infty[\) 上。

通过设定

\[
F : (a,b,c) \in \mathscr{X} \mapsto \begin{pmatrix} \bar{\beta} c - (\mu + 2\bar{\beta}x_0) a, \\ \lambda - \gamma b - \tau a b + \bar{\beta}x_0^2 a, \\ \tau a b - \mu c - \bar{\beta}x_0^2 a \end{pmatrix}
\]

我们将微分方程组写成（自治）形式

\[
\frac{d}{dt} Y = F(Y).
\]

由于函数 \(F\) 是多项式，对于所有初始数据 \(Y_{\text{init}} \in \mathscr{X}\)，柯西-利普希茨定理保证了在区间 \([0, T[\) 上定义的解 \(t \mapsto Y(t)\) 的存在性和唯一性，且满足 \(Y(0) = Y_{\text{init}}\)。我们随后观察到，如果 \(U_{\text{init}} = P_{\text{init}} = 0\)，则相应的解写为 \(U(t) = 0\)、\(P(t) = 0\) 和

\[
V(t) = e^{-\gamma t} V_{\text{init}} + \frac{\lambda}{\gamma} (1 - e^{-\gamma t}). \tag{3.31}
\]

由于唯一性，并且系统是自治的，这个表达式确定了所有使 \(U\) 和 \(P\) 同时消失（至少在某个时刻 \(t_0\)）的解。我们现在考虑与初始值 \(U_{\text{init}} > 0\)、\(V_{\text{init}} > 0\) 和 \(P_{\text{init}} > x_0 U_{\text{init}}\) 相关的解。由于连续性，我们可以假设该解在给定区间 \([0, t_0]\) 上仍然满足这些不等式。如果 \(V(t_0) = 0\)，则 \(\frac{d}{dt} V(t_0) \ge \lambda > 0\) 意味着 \(t \mapsto V(t)\) 在邻域 \([t_0 - \eta, t_0]\) 上严格递增，这导致矛盾。类似地，如果 \(U(t_0) = 0\)，则 \(\frac{d}{dt} U(t_0) = \bar{\beta} P(t_0) > 0\)（因为初始数据和柯西问题解的唯一性排除了 \(U\) 和 \(P\) 同时消失的可能性），这再次导致矛盾。最后，我们计算 \(\frac{d}{dt}(P - x_0 U) = \tau V U - (\mu + \bar{\beta}x_0)(P - x_0 U)\)。因此，如果 \((P - x_0 U)(t_0) = 0\)，我们得到 \(\frac{d}{dt}(P - x_0 U)(t_0) = \tau V U(t_0) > 0\)，我们再次得到矛盾。由此我们得出结论，该解对所有 \(t \in [0, T]\) 满足 \(U(t) > 0\)、\(V(t) > 0\) 和 \(P(t) > x_0 U(t)\)。我们将利用解的正性来证明解是全局定义的（\(T = +\infty\)）。确实，我们注意到存在 \(C > 0\)，它取决于系数 \(\bar{\beta}\)、\(\mu\)，使得

\[
\frac{d}{dt}(U + V + P) \le \lambda + C(U + V + P).
\]

（请注意，求和 \(\frac{d}{dt}(U + V + P)\) 使我们能够抵消 (3.30) 中的二次项 \(\tau U V\)。因此，格朗华不等式蕴含 \((U + V + P)(t) \le e^{Ct}((U + V + P)(0) + \lambda t)\)，这一估计保证了我们回顾为正的解对所有时间 \(t \ge 0\) 都有定义。）

我们将关注 [3.30] 的平稳解及其稳定性。我们立即注意到 \((0, \lambda/\gamma, 0)\) 是 [3.30] 的一个平稳解。这个解描述了健康状态，因为没有团聚分子。这个状态也对应于解 [3.31] 当 \(t \to \infty\) 时的渐近行为。然而，我们注意到

\[
\bar{U} = \frac{\bar{\beta}\lambda\tau - \tau(x_0\bar{\beta} + \mu)^2}{\mu\tau(2x_0\bar{\beta} + \mu)}, \quad \bar{V} = \frac{(x_0\bar{\beta} + \mu)^2}{\bar{\beta}\tau}, \quad \bar{P} = \frac{\bar{\beta}\lambda\tau - \tau(x_0\bar{\beta} + \mu)^2}{\bar{\beta}\tau\mu}
\]

也是一个平稳解。当 \(\sqrt{\bar{\beta}\lambda\tau/\gamma} > x_0\bar{\beta} + \mu\) 时，该解在物理上是可接受的，因此对应于感染状态。从生物学角度来看，这些状态的稳定性是一个关键问题。研究这些解的线性稳定性是自然的，但实际上我们可以建立一个更精确的结果，[GRE 06, PRU 06]。

### 定理 3.10.- i) 如果 \(\sqrt{\bar{\beta}\lambda\tau/\gamma} < x_0\bar{\beta} + \mu\)，则健康状态 \((0, \lambda/\gamma, 0)\) 是全局稳定的，并且当 \(t \to \infty\) 时 \((U, V, P) \to (0, \lambda/\gamma, 0)\)。ii) 如果 \(\sqrt{\bar{\beta}\lambda\tau/\gamma} > x_0\bar{\beta} + \mu\)，则感染状态 \((\bar{U}, \bar{V}, \bar{P})\) 是全局稳定的。

为了证明 i)，出发点是对 \(A > 0\) 进行如下计算，

\[
\frac{d}{dt} \frac{1}{2} \left( V - \frac{\lambda}{\gamma} \right)^2 + AP + A \frac{\mu}{\bar{\beta}} U = -\gamma \left( V - \frac{\lambda}{\gamma} \right)^2 - U \Pi_A(V),
\]

其中

\[
\Pi_A(V) = \left(V - \frac{\lambda}{\gamma}\right) (\tau V - \bar{\beta}x_0^2) - A \left(\tau V - \bar{\beta}x_0^2 - \frac{\mu^2}{\bar{\beta}} - 2\mu x_0\right) = \tau V^2 - \left(\bar{\beta}x_0^2 + \frac{\lambda}{\gamma}\tau + A\tau\right) V + A \left(\bar{\beta}x_0^2 + \frac{\mu^2}{\bar{\beta}} + 2\mu x_0\right) + \frac{\lambda}{\gamma}\bar{\beta}x_0^2
\]

是关于 \(V\) 的二次多项式。条件 \(\sqrt{\bar{\beta}\lambda\tau/\gamma} < x_0\bar{\beta} + \mu\) 使我们能够表明 \(A > 0\) 且 \(\bar{\beta} > 0\)，使得对于所有实数 \(z\)，\(\Pi_A(z) \ge \tau > 0\)。具体来说，我们注意到 \(\lim_{|V| \to \infty} \Pi_A(V) = +\infty\)，因此我们只需要找到 \(A\)，使得 \(V \mapsto \Pi_A(V)\) 没有实根。这导致判别式的要求

\[
d(A) = \left(\bar{\beta}x_0^2 + \tau\frac{\lambda}{\gamma} + A\tau\right)^2 - 4\tau A \left(\bar{\beta}x_0^2 + \frac{\mu^2}{\bar{\beta}} + 2\mu x_0\right) - 4\tau\frac{\lambda}{\gamma}\bar{\beta}x_0^2 = \tau^2 A^2 + 2\tau \left(\tau\frac{\lambda}{\gamma} - \bar{\beta}x_0^2 - 2\frac{\mu^2}{\bar{\beta}} - 4\mu x_0\right) A + \left(\bar{\beta}x_0^2 + \tau\frac{\lambda}{\gamma}\right)^2 - 4\tau\frac{\lambda}{\gamma}\bar{\beta}x_0^2
\]

对于某些 \(A\) 值严格为负。然而，\(A \mapsto d(A)\) 又是一个二次多项式，满足 \(\lim_{A \to \infty} d(A) = +\infty\)，因此足以确保该多项式有实根。因此我们被引导去证明

\[
\left(\frac{\tau}{\gamma}\lambda - \bar{\beta}x_0^2 - 2\frac{\mu^2}{\bar{\beta}} - 4\mu x_0\right)^2 - \left(\bar{\beta}x_0^2 + \tau\frac{\lambda}{\gamma}\right)^2 + 4\tau\frac{\lambda}{\gamma}\bar{\beta}x_0^2 = \left(2\frac{\mu^2}{\bar{\beta}} + 4\mu x_0\right)^2 - 2\left(2\frac{\mu^2}{\bar{\beta}} + 4\mu x_0\right) \left(\tau\frac{\lambda}{\gamma} - \bar{\beta}x_0^2\right) = 2\left(2\frac{\mu^2}{\bar{\beta}} + 4\mu x_0\right) \left(\frac{\mu^2}{\bar{\beta}} + 2\mu x_0 - \tau\frac{\lambda}{\gamma} + \bar{\beta}x_0^2\right) = \frac{2}{\bar{\beta}}\left(2\frac{\mu^2}{\bar{\beta}} + 4\mu x_0\right) \left((x_0\bar{\beta} + \mu)^2 - \bar{\beta}\tau\frac{\lambda}{\gamma}\right) > 0.
\]

因此，通过假设 \(\sqrt{\bar{\beta}\lambda\tau/\gamma} < x_0\bar{\beta} + \mu\)，我们必须取 \(A \in ]A_-, A_+[\)，其中

\[
A_{\pm} = \frac{1}{\tau^2} \left\{ \tau \left(-\tau\frac{\lambda}{\gamma} + \bar{\beta}x_0^2 + 2\frac{\mu^2}{\bar{\beta}} + 4\mu x_0\right) \right. \left. \pm \tau \sqrt{\frac{2}{\bar{\beta}} \left(2\frac{\mu^2}{\bar{\beta}} + 4\mu x_0\right) \left((x_0\bar{\beta} + \mu)^2 - \bar{\beta}\tau\frac{\lambda}{\gamma}\right)} \right\}.
\]



鉴于

$$
\begin{aligned}
&\left( -\tau \frac{\lambda}{\gamma} + \bar{\beta} x_0^2 + 2 \frac{\mu^2}{\beta} + 4 \mu x_0 \right)^2 \\
&= \left( -\tau \frac{\lambda}{\gamma} + \bar{\beta} x_0^2 \right)^2 + \left( 2 \frac{\mu^2}{\beta} + 4 \mu x_0 \right)^2 + \frac{2}{\beta} \left( -\tau \bar{\beta} \frac{\lambda}{\gamma} + \bar{\beta}^2 x_0^2 \right) \left( 2 \frac{\mu^2}{\beta} + 4 \mu x_0 \right) \\
&= \left( -\tau \frac{\lambda}{\gamma} + \bar{\beta} x_0^2 \right)^2 + \left( 2 \frac{\mu^2}{\beta} + 4 \mu x_0 \right)^2 \\
&\quad + \frac{2}{\beta} \left( -\tau \bar{\beta} \frac{\lambda}{\gamma} + (\bar{\beta} x_0 + \mu)^2 \right) \left( 2 \frac{\mu^2}{\beta} + 4 \mu x_0 \right) - \frac{2}{\beta} (\mu^2 + 2 \mu \bar{\beta} x_0) \left( 2 \frac{\mu^2}{\beta} + 4 \mu x_0 \right) \\
&= \left( -\tau \frac{\lambda}{\gamma} + \bar{\beta} x_0^2 \right)^2 + \frac{2}{\beta} \left( -\tau \bar{\beta} \frac{\lambda}{\gamma} + (\bar{\beta} x_0 + \mu)^2 \right) \left( 2 \frac{\mu^2}{\beta} + 4 \mu x_0 \right) \\
&\ge \frac{2}{\beta} \left( -\tau \bar{\beta} \frac{\lambda}{\gamma} + (\bar{\beta} x_0 + \mu)^2 \right) \left( 2 \frac{\mu^2}{\beta} + 4 \mu x_0 \right)
\end{aligned}
$$

we observe that \( A_- > 0 \), which allows us to find \( A > 0 \), such that \( V \mapsto \Pi_A(V) \) is greater than a strictly positive constant \(\underline{\pi}\). Finally, for an appropriate choice of \( A > 0 \) following this, we thus obtain

$$
\frac{d}{dt} \left( \frac{1}{2} \left( V - \frac{\lambda}{\gamma} \right)^2 + AP + A \beta \frac{\mu}{\beta} U \right) \le -\gamma \left( V - \frac{\lambda}{\gamma} \right)^2 - \bar{\pi} U,
$$

By integrating and recalling that \( AP(t) \ge 0 \), we arrive at

$$
\begin{aligned}
\frac{1}{2} \left( V(t) - \frac{\lambda}{\gamma} \right)^2 + A \beta \frac{\mu}{\beta} U(t) &\le \frac{1}{2} \left( V(t) - \frac{\lambda}{\gamma} \right)^2 + AP(t) + A \frac{\mu}{\beta} U(t) \\
&\le \frac{1}{2} (V_{init} - \frac{\lambda}{\gamma})^2 + AP_{init} + A \frac{\mu}{\beta} U_{init} - \underline{\gamma} \int_0^t \left\{ \left( V(s) - \frac{\lambda}{\gamma} \right)^2 + U(s) \right\} ds
\end{aligned}
$$

where we have written \(\underline{\gamma} = \min(\gamma, \underline{\pi})\). Hence, we can apply the techniques of section 1.2.7 to conclude that \(\lim_{t \to \infty} V(t) = \lambda/\gamma, \lim_{t \to \infty} U(t) = 0\), then \(\lim_{t \to \infty} P(t) = 0\). We could also study the linear stability of equilibrium states. The proof of i) is much more delicate (see [PRÜ 06]) but we can numerically check the validity of this statement.

## 尺寸分布；稳态

The preceding statements only give information, in the infected case, about the asymptotic macroscopic quantities \(\bar{U}\) and \(\bar{P}\), but do not tell us anything with regard to the size distribution of the equilibrium solutions. We notice that the stationary solutions (\(V_\infty, u_\infty\)) of problem [3.29] satisfy

$$
\begin{cases}
(a) \ V_\infty \left( \gamma + \int_{x_0}^{x_0} \tau u_\infty(x) dx \right) = \lambda + 2 \int_0^{x_0} x \left( \int_x^\infty \beta(y) \kappa(x, y) u_\infty(y) dy \right) dx, \\
(b) \ V_\infty \frac{\partial}{\partial x} (\tau u_\infty(x)) = -(\mu + \beta(x)) u_\infty(x) + 2 \int_x^\infty \beta(y) \kappa(x, y) u_\infty(y) dy,
\end{cases}
$$

with the boundary condition \(u_\infty(x_0) = 0\). Figure 3.25 shows the solution in the case where \(\mu\) and \(\tau\) are constant, \(\beta(x) = \bar{\beta}x\) and \(x_0 = 0\).

We shall see later how to obtain this solution, but this profile does not correspond to recorded observations in which we see several maxima present in the size distribution of the aggregates (multi-modal profile). The idea is to look for such complex profiles by considering size-variable rates \(\tau\), as has been demonstrated in [CAL 09].

From now on, we adopt the following simplifying hypotheses:

- $\mu$ is constant,
- $\beta(x) = \bar{\beta}x$,
- $\kappa(x, y) = \frac{1}{y}$ when $y > x_0$ and $0 < x < y$,
- $x_0 = 0$, this final hypothesis signifying that the unstable aggregates are of negligible size (in the observations we do not see chains containing less than a dozen monomers), and we are interested in the effect of possible variations of $\tau$ with respect to the size variable.

Under these hypotheses, system (3.32) becomes

$$
\begin{cases}
(a) \ V_\infty \left( \gamma + \int_0^\infty \tau u_\infty(x) dx \right) = \lambda, \\
(b) \ V_\infty \frac{\partial}{\partial x} (\tau u_\infty(x)) = -(\mu + \bar{\beta}x) u_\infty(x) + 2 \bar{\beta} \int_x^\infty u_\infty(y) dy,
\end{cases}
$$

with $u_\infty(0) = 0$. We thus make the following crucial observations:

- The solutions of (3.33b) are not unique: if, given $V_\infty, u_\infty$ is a solution, then for all $z \in \mathbb{R}, z u_\infty$ also satisfies (3.33b).

- Equation [3.33b] is sufficient to determine the value of \( V_\infty \), knowing \( u_\infty \). Specifically, we multiply [3.33b] by \( x \), then integrate, using integration by parts,

$$
2 \int_0^\infty x \left( \int_x^\infty u_\infty(y) \, dy \right) \, dx = \int_0^\infty x^2 u_\infty(x) \, dx,
$$

to finally obtain

$$
V_\infty = \frac{\mu \int_0^\infty x u_\infty(x) \, dx}{\int_0^\infty \tau u_\infty(x) \, dx}. \quad \text{[3.34]}
$$

(Note that this value is invariant under exchange of \( u_\infty \) for \( zu_\infty \).)

The quantity determined by [3.34] does not depend on \( \lambda, \gamma \); but, knowing a solution \( u_\infty \) of [3.33b], we choose the solution \( z_\infty u_\infty \) of [3.33b] by imposing

$$
z_\infty = \frac{\lambda/V_\infty - \gamma}{\int_0^\infty \tau u_\infty(x) \, dx}.
$$

Thus, if \( u_\infty \) is a solution of [3.33b] normalized by \( \int_0^\infty u_\infty \, dx = 1 \), then \( z_\infty \) is nothing other than the total number of polymers in the infected state. Such a solution does not exist for all coefficient values. Notably, we must impose the condition \( V_\infty < \lambda/\gamma \) for a meaningful equilibrium to exist.

In order to return to a more familiar framework, we differentiate [3.33b] and we obtain

$$
V_\infty \frac{\partial^2}{\partial x^2}(\tau u_\infty(x)) + \frac{\partial}{\partial x}((\mu + \bar{\beta}x)u_\infty(x)) + 2\bar{\beta}u_\infty(x) = 0, \quad \text{[3.35]}
$$

with the boundary conditions

$$
u_\infty(0) = 0, \quad V_\infty \frac{\partial}{\partial x}(\tau u_\infty)(0) = 2\bar{\beta} \int_0^\infty u_\infty(y) \, dy. \quad \text{[3.36]}
$$

In the case that \( \tau \) is constant, we can find an explicit formula for the solution \( u_\infty \), a solution of

$$
V_\infty \tau \partial_{xx}^2 u_\infty(x) + (\mu + \bar{\beta}x)\partial_x u_\infty(x) + 3\bar{\beta}u_\infty = 0.
$$

We introduce the change of variable

$$
X = x\sqrt{\frac{\beta}{\tau V_\infty}} + \frac{\mu}{\sqrt{\beta \tau V_\infty}} - 1
$$

that is to say

$$
x = X\sqrt{\frac{\tau V_\infty}{\beta}} - \frac{\mu}{\beta} + \sqrt{\frac{\tau V_\infty}{\beta}}.
$$

We thus set \(\mathscr{U}(X) = u_\infty(x)\), which leads to \(\partial_x u_\infty(x) = \sqrt{\frac{\beta}{\tau V_\infty}} \partial_X \mathscr{U}(X)\). Thus, \(\mathscr{U}\) satisfies

$$
\partial_X^2 \mathscr{U} + (X+1)\partial_X \mathscr{U} + 3\mathscr{U} = 0.
$$

We introduce the function

$$
\Phi(X) = (X + X^2/2)
$$

and, since \(\partial_X^2 \Phi = 1\), we rewrite the equation in the form

$$
\begin{aligned}
-\partial_X(\partial_X \mathscr{U} + \partial_X \Phi \mathscr{U}) &= -\partial_X(e^{-\Phi} \partial_X(\frac{\mathscr{U}}{e^{-\Phi}})) \\
&= -(\partial_X^2 \mathscr{U} + \partial_X \Phi \partial_X \mathscr{U} + \partial_X^2 \Phi \mathscr{U}) = 2\mathscr{U}.
\end{aligned}
$$

where \(\mathscr{U}\) appears as an eigenfunction, with the eigenvalue 2, of the Fokker-Planck operator \(-\partial_X (e^{-\Phi} \partial_X (\frac{e^{-\Phi}}{\cdot}))\). We prove, since \(\partial_X^2 \Phi - (\partial_X \Phi)^2 = -2\Phi\), that \(\mathscr{U} = \Phi e^{-\Phi}\) is a solution of this equation with

$$
\mathscr{U}(0) = 0, \quad \partial_X \mathscr{U}(0) = 1.
$$

In this particular case, we thus have

$$
u_\infty(x) = \mathscr{U} \left( x\sqrt{\frac{\beta}{\tau V_\infty}} + \frac{\mu}{\sqrt{\beta \tau V_\infty}} - 1 \right).
$$

We obtain \(V_\infty\) by exploiting [3.34]. In fact, by directly integrating [3.32b] and taking account of the boundary conditions, we arrive at

$$
\mu \int_0^\infty u_\infty dx = \bar{\beta} \int_0^\infty x u_\infty dx.
$$





回到 [3.34]，由此我们推断出

$$V_\infty = \frac{\mu^2}{\beta \tau}.$$

我们由此完全确定了稳态解，它是作为函数 \(\mathscr{R} = \Phi e^{-\Phi}\) 的伸展得到的。

当 \(\tau\) 作为尺寸 \(x\) 的函数变化时，我们将对 (3.32) 的解进行数值求解，并展示双峰剖面的形成。数值方案的工作方式如下。正如我们所观察到的，[3.33b] 或 [3.35]-[3.36] 的解并不唯一；因此我们将通过其积分对解进行参数化。我们首先寻求归一化解的近似，即满足 \(\int_0^\infty u_\infty(x) dx = 1\) 的解。特别是，(3.36) 中 \(x=0\) 处的微分由这一约束精确确定，该约束规定了 \(\int u_\infty dx\)。然后，思路是将 \(x\) 重新解释为“时间”变量，并将给定 \(V\) 的方程

$$V \frac{\partial^2}{\partial x^2} (\tau w(x)) + \frac{\partial}{\partial x} ((\mu + \bar{\beta}x)w(x)) + 2\bar{\beta}w(x) = 0,$$
$$u_\infty(0) = 0, \quad V \frac{\partial}{\partial x} (\tau w)(0) = 2\bar{\beta},$$
[3.37]

视为二阶柯西问题。最后，为了得到 \(V\)，数值方案对应于映射的迭代

$$\Psi : V \mapsto \Psi(V) = \frac{\int_0^\infty \tau x w dx}{\int_0^\infty \tau w dx},$$

该映射作用于公式 [3.34]，其中 \(w\) 是带有系数 \(V\) 的稳态问题 (3.37) 的解。所使用的算法对应于该过程的离散版本。令 \(h\) 为固定的离散步长。对于固定的 \(V^n > 0\)，我们定义 \((w_i^{n+1})_{i \in \mathbb{N}}\) 为以下方程的解

$$\frac{1}{h^2} (\tau_{i+1} w_{i+1}^{n+1} - 2\tau_i w_i^{n+1} + \tau_{i-1} w_{i-1}^{n+1})$$
$$+ \frac{1}{2h} \frac{1}{V^n} ((\mu + \bar{\beta}x_{i+1})w_{i+1}^{n+1} - (\mu + \bar{\beta}x_{i-1})w_{i+1}^{n+1}) + 2\frac{\bar{\beta}}{V^n} w_i^{n+1} = 0$$

对于 \(i \in \mathbb{N}\)，且满足

$$w_0^{n+1} = 0, \quad \frac{\tau_1 w_1^{n+1} - \tau_0 w_0^{n+1}}{h} = \frac{2\bar{\beta}}{V^n}.$$

该离散关系与方程 [3.37] 在二阶上一致。在实际中，我们必须在索引 \(i\) 的某个最大值处停止计算。由于我们要找的量是可积的，我们预期（尽管这显然对所有可积函数都不成立）它在无穷处趋向于 0，并且我们将使用 \(i \in \{0, 1, ..., I_{max}\}\)，其中 \(I_{max}\) 被选为“足够大”，并且我们数值证明最后几次迭代确实取较小的值。因此，在确定 \(w^{n+1}\) 后，我们设置

\(V^{n+1} = \frac{h \sum_i x_i w_i^{n+1}}{h \sum_i \tau_i w_i^{n+1}}\)

这是 [3.34] 的离散版本（事实上，我们应该使用梯形公式来以二阶精度近似积分）。即使我们没有收敛证明，我们也希望该方案收敛到 \(\Psi\) 的不动点，这正是我们要找的解，并且该算法设计为在几次迭代中给出归一化稳态解 \((V_\infty, u_\infty)\) 的近似。为了验证算法，我们在简单情况下对其进行测试以寻找精确解，其中 \(x_0 = 0\)，\(\beta = 1\)，\(\mu = 1\)，\(\tau = 1\)。我们从 \(V^0 = 1.8\) 开始，当两次迭代之间的相对误差小于固定阈值时停止算法（这里 \(\frac{|V^{n+1} - V^n|}{|V^{n+1}|} < 10^{-6}\)）。最大尺寸为 \(X_{max} = 10\)，我们用 5000 个点对 \([0, 10]\) 进行离散化。近似解在九次迭代后得到。图 3.25 将此数值解与精确解进行比较：曲线无法区分。图 3.26 显示了 \(V\) 随连续迭代演变的不同剖面。该算法确实找到了 \(V_\infty\) 的理论值。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_354_0.png)

## 图 3.25. 常数 \(\tau\) 的稳态解

![](img/37e215dcb7e89ca3a6f4fef860ad1174_355_0.png)

## 图 3.26. 常数 \(\tau\) 的稳态解：\(u^\infty\) 的剖面（左侧）和 \(V^n\) 随迭代次数的演变（右侧）

图 3.27 显示了使用函数得到的解

\(\tau(x) = \tau_0 + A \exp \left( - \frac{(x-m)^2}{\sigma^2} \right)\)

数值如下：\(\beta = 0.03\)，\(\mu = 0.05\)，\(\tau_0 = 0.1\)，\(A = 100\)，\(m = 2\) 和 \(\sigma = 1/2\)。算法在 27 次迭代后停止，此时 \(V\) 迭代的相对误差低于阈值 \(10^{-4}\)（关于 \(V\) 及其剖面的演变，参见图 3.28）。我们得到 \(V_\infty = 0.0527\)。我们可以证明该剖面是归一化的，它确实显示出两个“峰值”，这与实验观察更一致。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_355_1.png)

## 图 3.27. 变量 \(\tau\) 的稳态解

![](img/37e215dcb7e89ca3a6f4fef860ad1174_356_0.png)

## 图 3.28. 变量 \(\tau\) 的稳态解：\(u^n\) 的剖面（左侧）和 \(V^n\) 随迭代次数的演变（右侧）

稳态解在健康或感染状态下的稳定性问题是微妙的；这是一个开放问题，是活跃研究的主题 [CAL 09]。我们仍然可以对简化系统解的演变进行数值测试

```
\begin{cases}
\frac{d}{dt} V(t) = \lambda - \gamma V(t) - V(t) \int_0^\infty \tau(x) u(t,x) \, dx + \bar{\beta} x_0^2 \int_0^\infty u(t,y) \, dy, \\
\frac{\partial}{\partial t} u(t,x) + V(t) \frac{\partial}{\partial x} (\tau(x) u(t,x)) = -(\mu(x) + \beta(x)) u(t,x) + 2\bar{\beta} \int_x^\infty u(t,y) \, dy.
\end{cases}
(3.38)
```

由于增长率为正，迎风原理导致以下离散版本

```
\frac{V^{n+1} - V^n}{\Delta t} = \lambda - \gamma V^n - V^n \sum_{i \ge i_0} \tau_i U_i^n + \bar{\beta} x_0^2 h \sum_{i \ge i_0} U_i^n,\\
\frac{U_i^{n+1} - U_i^n}{\Delta t} + V^n \frac{\tau_i U_i^n - \tau_{i-1} U_{i-1}^n}{\Delta x} = -(\mu + \beta x_i) U_i^n + 2\bar{\beta} h \sum_{j \ge i} U_j^n.
```

我们使用以下初始条件进行模拟

```
U_i^1 = \frac{x_i^2}{2(1+x_i^4)},
```

并设置 \(U_i^1 = 0\)。系数为 \(\beta = 0.03\)，\(\mu = 0.02\)，\(\lambda = 0.06\) 和 \(\gamma = 1\)。我们测试 \(\tau\) 为变量的情况，其中 \(\tau_0 = 0.2\)，\(A = 10\)，\(m = 2\) 和 \(\sigma = 1/2\)。我们在最大尺寸为 \(X_{max} = 10\) 的区间上工作，直到最终时间 \(T_{max} = 2\)。空间步长为 \(\Delta x = \frac{200}{250}\)，时间步长根据 CFL 数 0.8 计算。图 3.29 显示了在 \(T = 30, 60, 90, 120\) 和 150 时刻的尺寸分布剖面，以及与相同质量的稳态剖面的比较（这里约为 2.24）。我们从寻找稳态解的算法中得到 \(V_\infty = 0.0268\)，也作为演化问题最终时间的 V 值得到。我们通过在最终时间计算 [3.34] 得到相同的值。图 3.29 显示了 V(t) 和

$$ W(t) = \frac{\mu \int_0^\infty x u(t, x) \, dx}{\int_0^\infty \tau u(t, x) \, dx} $$

的比较演变，这是 [3.34] 给出的量。这两个函数确实收敛到相同的值，该值与通过寻找稳态解得到的 $V_\infty$ 吻合。我们注意到，剖面的发展所需时间比 V 和 W 接近其渐近值所需的时间更长。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_357_0.png)

## 图 3.29. 变量 \(\tau\) 的尺寸分布剖面随时间的演变及与相同质量稳态的比较（\(T = 150\) 时的解）。有关本图的彩色版本，请参见 [www.iste.co.uk/goudon/mathmodel.zip](www.iste.co.uk/goudon/mathmodel.zip)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_357_1.png)

## 图 3.30. V(t)（实线）和 W(t)（虚线）的演变。有关本图的彩色版本，请参见 [www.iste.co.uk/goudon/mathmodel.zip](www.iste.co.uk/goudon/mathmodel.zip)




## 3.3. 波动方程

在本节中，我们有兴趣求解波动方程

\((\partial_{tt}^2 - c^2 \partial_{xx}^2)u = 0.\)

我们将在后面看到，该方程可以被解释为守恒定律的线性系统。首先，我们回顾该方程的良设性。

定理 3.11. 设 \(c > 0\)，\(g \in C^1(\mathbb{R})\) 且 \(h \in C^0(\mathbb{R})\)。柯西问题

\((\partial_{tt}^2 - c^2 \partial_{xx}^2)u = 0, \quad u(0,x) = g(x), \quad \partial_t u(0,x) = h(x),\) [3.39]

有唯一解 \(u \in C^1(\mathbb{R} \times \mathbb{R})\)，由达朗贝尔公式确定

\(u(t,x) = \frac{1}{2} \left( g(x-ct) + g(x+ct) + \frac{1}{c} \int_{x-ct}^{x+ct} h(y) \, dy \right).\) [3.40]

证明. 当 \(g\) 为 \(C^1\) 类且 \(h\) 连续时，由 [3.40] 给出的函数 \(u\) 在 \(\mathbb{R} \times \mathbb{R}\) 上为 \(C^1\) 类，且其导数满足

\(\partial_t u(t,x) = \frac{c}{2} (g'(x+ct) - g'(x-ct)) + \frac{1}{2} (h(x+ct) + h(x-ct)),\)
\(\partial_x u(t,x) = \frac{1}{2} (g'(x+ct) + g'(x-ct)) + \frac{1}{2c} (h(x+ct) - h(x-ct)).\)

特别是，我们有 \(u(0,x) = g(x)\) 且 \(\partial_t u(0,x) = h(x)\)。由此可得

\((\partial_t + c\partial_x)u(t,x) = cg'(x+ct) + h(x+ct),\)
\((\partial_t - c\partial_x)u(t,x) = -cg'(x-ct) + h(x-ct).\)

如果 \(g\) 和 \(h\) 更规则，例如分别为 \(C^2\) 和 \(C^1\)，我们可以再求一次导数并证明 \((\partial_t - c\partial_x)(\partial_t + c\partial_x)u(t,x) = 0 = (\partial_t + c\partial_x)(\partial_t - c\partial_x)u(t,x) = (\partial_{tt}^2 - c^2 \partial_{xx}^2)u(t,x)\)。为了在 \(C^1\) 框架内工作，我们必须在弱意义下解释导数。设 \(\varphi \in C_c^\infty(\mathbb{R} \times \mathbb{R})\)。我们计算

\(\langle (\partial_{tt}^2 - c^2 \partial_{xx}^2)u, \varphi \rangle = - \langle (\partial_t + c\partial_x)u, (\partial_t - c\partial_x)\varphi \rangle\)
\(= - \iint_{\mathbb{R} \times \mathbb{R}} [cg'(x+ct) + h(x+ct)] (\partial_t - c\partial_x)\varphi(t,x) \, dx \, dt.\)

我们使用变量代换 \(X = x + ct, T = x - ct\)，其雅可比矩阵为

\(\begin{pmatrix} \partial_x X & \partial_t X \\ \partial_x T & \partial_t T \end{pmatrix} = \begin{pmatrix} 1 & c \\ 1 & -c \end{pmatrix}\)

使得 \(\mathrm{d}X \mathrm{d}T = 2c \mathrm{d}x \mathrm{d}t\)。我们还引入 \(\psi(T, X) = \varphi(t, x)\)，它满足

\(\partial_t \varphi(t, x) = \partial_t X \partial_X \psi(T, X) + \partial_t T \partial_T \psi(T, X)\)
\(= c \partial_X \psi(T, X) - c \partial_T \psi(T, X),\)
\(\partial_x \varphi(t, x) = \partial_x X \partial_X \psi(T, X) + \partial_x T \partial_T \psi(T, X)\)
\(= \partial_X \psi(T, X) + \partial_T \psi(T, X),\)

且 \((\partial_t - c \partial_x)\varphi(t, x) = -2c \partial_T \psi(T, X)\)。我们由此得到

\(\langle (\partial_{tt}^2 - c^2 \partial_{xx}^2) u, \varphi \rangle = 4c^2 \int\int_{\mathbb{R} \times \mathbb{R}} [cg'(X) + h(X)] \partial_T \psi(T, X) \mathrm{d}X \mathrm{d}T\)
\(= 4c^2 \int_{\mathbb{R}} [cg'(X) + h(X)] \left( \int_{\mathbb{R}} \partial_T \psi(T, X) \mathrm{d}T \right) \mathrm{d}X = 0,\)

利用 \(\psi\) 也具有紧支持这一事实。我们已表明 \(u\) 是 [3.39] 的一个解。最后，我们指出

如果 \(\text{supp}(g), \text{supp}(h) \subset [-R, R]\), 那么 \(\text{supp}(u(t, \cdot)) \subset [-R - c|t|, R + c|t|]\). [3.41]

这个基本性质表明，波动方程以有限速度传播信息（如输运方程，与热方程不同）。

现在假设我们有 [3.39] 的两个解，在先前研究的弱意义下。那么，它们的差 \(v(t, x) \in C^1(\mathbb{R} \times \mathbb{R})\) 在 \(g = 0 = h\) 时满足 [3.39]。我们将证明 \(v\) 恒等于零。令 \(T \in \mathbb{R}\) 和 \(\zeta \in C_c^\infty(\mathbb{R})\) 固定。我们设

\(\psi(t, x) = \frac{1}{2c} \int_{x-c(T-t)}^{x+c(T-t)} \zeta(y) \mathrm{d}y.\)

换句话说，\(\psi \in C^\infty(\mathbb{R} \times \mathbb{R})\) 是 \((\partial_{tt}^2 - c^2 \partial_{xx}^2) \psi = 0\) 的一个解，满足 \(\psi(T, x) = 0\) 和 \(\partial_t \psi(T, x) = \zeta(x)\)。我们设

\(I(t) = \int_{\mathbb{R}} \partial_t v(t, x) \psi(t, x) \mathrm{d}x - \int_{\mathbb{R}} v(t, x) \partial_t \psi(t, x) \mathrm{d}x.\)

该量定义良好，因为假设 \(\text{supp}(\zeta) \subset [-R, R]\)，对于所有固定的 \(t\)，\(x \mapsto \psi(t,x)\) 的支持在 \([-R - c(t - T), R + c(t - T)]\) 中。我们甚至有 \(I \in C^1(\mathbb{R})\)，且 \(I(0) = 0\) 与 \(I(T) = - \int v(T,x)\zeta(x) dx\)。我们将通过证明 \(I\) 恒等于零来结束。设 \(\theta \in C_c^\infty(\mathbb{R})\)。利用分部积分，我们计算

\(\int_{\mathbb{R}} I(t)\theta'(t) dt = \int\int_{\mathbb{R}\times\mathbb{R}} \partial_t v(t,x)\psi(t,x)\theta'(t) dx dt - \int\int_{\mathbb{R}\times\mathbb{R}} v(t,x)\partial_t\psi(t,x)\theta'(t) dx dt\)
\(= \int\int_{\mathbb{R}\times\mathbb{R}} \partial_t v(t,x)\partial_t(\psi(t,x)\theta'(t)) dx dt - \int\int_{\mathbb{R}\times\mathbb{R}} \partial_t v(t,x)\partial_t\psi(t,x)\theta(t) dx dt\)
\(- \int\int_{\mathbb{R}\times\mathbb{R}} v(t,x)\partial_t\psi(t,x)\theta'(t) dx dt\)
\(= \int\int_{\mathbb{R}\times\mathbb{R}} \partial_t v(t,x)\partial_t(\psi(t,x)\theta'(t)) dx dt + \int\int_{\mathbb{R}\times\mathbb{R}} v(t,x)\partial_t(\partial_t\psi(t,x)\theta(t)) dx dt\)
\(- \int\int_{\mathbb{R}\times\mathbb{R}} v(t,x)\partial_t\psi(t,x)\theta'(t) dx dt\)
\(= \int\int_{\mathbb{R}\times\mathbb{R}} \partial_t v(t,x)\partial_t(\psi(t,x)\theta'(t)) dx dt + \int_{\mathbb{R}} v(t,x)\partial_x^2\psi(t,x)\theta(t) dx dt\)
\(= \int\int_{\mathbb{R}\times\mathbb{R}} \partial_t v(t,x)\partial_t(\psi(t,x)\theta'(t)) dx dt + \int_{\mathbb{R}} v(t,x)c^2\partial_x^2\psi(t,x)\theta(t) dx dt\)
\(= \int\int_{\mathbb{R}\times\mathbb{R}} (\partial_t - c\partial_x)v(t,x)(\partial_t + c\partial_x)(\psi(t,x)\theta(t)) dx dt = 0.\)

我们可以再次将此推理应用于

\(\theta(t) = \int_0^t \left( h(\tau) - \kappa(\tau) \int_0^T h(s) ds \right) d\tau\)

其中 \(h\) 和 \(\kappa\) 是连续函数，支持在 \([0, T]\) 上，且额外满足 \(\int_0^T \kappa(s) ds = 1\)。特别是，\(\theta\) 在 \([0, T]\) 上为 \(C^1\)（不失一般性，此处假设 \(T > 0\)），且满足 \(\theta(0) = 0\) 以及 \(\theta(T) = 0\)（归功于 \(\kappa\) 上的归一化假设，这证明了上述进行的分部积分。由于 \(\theta'(t) = h(t) - \kappa(t) \int_0^T h(s) ds\)，我们因此得到

\(\int_{\mathbb{R}} I(t)\theta'(t) dt = \int_0^T I(t)\theta'(t) dt = 0 = \int_0^T \left( I(t) - \int_0^T I(s)\kappa(s) ds \right) h(t) dt.\)

由于这对所有测试函数 \(h\) 都成立，我们推断 \(I(t)\) 在 \([0, T]\) 上为常数且 \(I(0) = 0\)，因此 \(I(t) = 0\) 在 \([0, T]\) 上，最终 \(v(t,x) = 0\)。

有限传播速度性质，参见 [3.41]，在波动方程数值格式的稳定性分析中也起着基本作用。公式 [3.40] 表明，在时间 \(t\) 和位置 \(x\) 处求解 \(u\) 的值仅取决于数据在称为 *光锥* 的区间 \(\mathscr{C}(t, x) = [x - c|t|, x + c|t|]\) 上的取值。波动方程的一个自然有限差分格式表示为

\(\frac{1}{\Delta t^2}(u_j^{n+1} - 2u_j^n + u_j^{n-1}) = \frac{c^2}{\Delta x^2}(u_{j+1}^n - 2u_j^n + u_{j-1}^n).\quad [3.42]\)

为了启动该格式，我们使用 \(u_j^0 = g(j\Delta x)\) 和 \(\frac{u_j^1 - u_j^{-1}}{2\Delta t} = h(j\Delta x)\)。因此，在时间 \((n+1)\Delta t\) 和位置 \(j\Delta x\) 处的近似解取决于时间 \(n\Delta t\) 和 \((n-1)\Delta t\) 以及相邻位置 \((j \pm 1)\Delta x\) 和 \(j\Delta x\) 处的近似解（参见图 3.31）。通过递归，我们因此确立 \(u_j^n\) 仅取决于初始状态 \(u_k^0\) 和 \(u_k^1\)，其中索引 \(k\) 满足 \(|j - k| \le n\)。换句话说，\(u_j^n\) 仅取决于数据在区间 \(C_j^n = [(j - n)\Delta x, (j + n)\Delta x]\) 上的取值（参见图 3.32）。因此，为了获得与连续问题一致的结果，我们必须强加 \(\mathscr{C}(n\Delta t, j\Delta x) \subset C_j^n\)：否则，我们可以通过修改 \(\mathscr{C}(n\Delta t, j\Delta x)\) 边界处的初始数据来影响 \((n\Delta t, j\Delta x)\) 处的精确解，而近似解不发生变化。这一约束导致条件 \(c\Delta t \le \Delta x\)。从几何上讲，这意味着从 \(j\Delta x\) 出发的波在时间 \(\Delta t\) 内不会到达离散区间 \([(j - 1)\Delta x, (j + 1)\Delta x]\) 的边界（参见图 3.33）。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_361_0.png)

**图 3.31.** 在 \((n+1)\Delta t\) 和 \(j\Delta x\) 处确定数值解




![](img/37e215dcb7e89ca3a6f4fef860ad1174_362_0.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_362_1.png)

这些概念由 R. Courant、K. Friedrichs 和 H. Lewy 在 1928 年提出 [COU 28]，在图 3.34–3.39 中得到说明，其中我们展示了满足和不满足条件 $c\Delta t \le \Delta x$ 时获得的数值结果。对于这些数值测试，$c = 3$ 且初始数据为

$g(x) = \sqrt{10} \exp(-10|x - 5|^2), h(x) = 0.$

我们在区间 $[0, 10]$ 上进行模拟，并为波方程补充齐次狄利克雷边界条件 $u(t, 0) = u(t, 10) = 0$。此处最终时间为 $T = 0.7$。特别是，这个时间足够短，使得集中在位置 $x = 5$ 处的核心初始信息与边界仅有可忽略的相互作用，所得解对应于在整个 $\mathbb{R}$ 上提出的问题的解。当稳定性条件不满足时，我们会看到寄生振荡出现，这些振荡随时间增长并迅速使数值解变得不连贯。

## 波方程的近似解

![](img/37e215dcb7e89ca3a6f4fef860ad1174_363_0.png)

图 3.34. 在稳定性约束下的波方程模拟 (cΔt/Δx = .9)。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

## 波方程的近似解与精确解

![](img/37e215dcb7e89ca3a6f4fef860ad1174_363_1.png)

图 3.35. 在稳定性约束下的波方程模拟 (cΔt/Δx = .9)。与最终时间 T = .7 处的精确解比较。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_364_0.png)

图 3.36. 在稳定性约束下的波方程模拟 (cΔt / Δx = .9)。理论光锥（实线）和数值光锥（叉号）的表示。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_364_1.png)

图 3.37. 超出稳定性约束的波方程模拟 (cΔt / Δx = 1.1)。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_365_0.png)

图 3.38. 超出稳定性约束的波方程模拟 (cΔt / Δx = 1.1)。与最终时间 T = .7 处的精确解比较。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_365_1.png)

图 3.39. 超出稳定性约束的波方程模拟 (cΔt / Δx = 1.1)。理论光锥（实线）和数值光锥（叉号）的表示。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

波方程的另一种方法是将其写成一个系统的形式

\(\partial_t u + c \partial_x v = 0, \quad \partial_t v + c \partial_x u = 0.\)

确实，对第一个方程求时间导数，对第二个方程求空间导数，我们得到 \(u\) 是 \((\partial_t^2 - c^2 \partial_x^2)u = 0\) 的解。我们令 \(U(t,x) = (u(t,x), v(t,x))\)，波方程因此呈现为一个守恒定律的线性系统

\(\partial_t U + W \partial_x U = 0, \quad W = \begin{pmatrix} 0 & c \\ c & 0 \end{pmatrix}.\)

我们注意到 \(U(t, \cdot)\) 的（空间）傅里叶变换满足

\(\partial_t \widehat{U}(t, \xi) + A(\xi) \widehat{U}(t, \xi) = 0, \quad A(\xi) = \begin{pmatrix} 0 & i c \xi \\ i c \xi & 0 \end{pmatrix}.\)

\(A(\xi)\) 的特征值为 \(\pm i c \xi\)，特征空间由 \((1, \pm 1)\) 张成。由于

\(P^{-1} A(\xi) P = \begin{pmatrix} i c \xi & 0 \\ 0 & -i c \xi \end{pmatrix}, \quad P = \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix},\)

我们引入 \(V(t, \xi) = P \widehat{U}(t, \xi)\)，它满足对角系统

\(\partial_t V(t, \xi) = \begin{pmatrix} i c \xi & 0 \\ 0 & -i c \xi \end{pmatrix} V(t, \xi).\)

我们用 \(w_+(t,x)\) 和 \(w_-(t,x)\) 表示逆傅里叶变换 \(V(t, \xi)\) 的分量；它们因此是速度为 \(\pm c\) 的输运方程的解：

\(\partial_t w_\pm \pm c \partial_x w_\pm = 0\)

并且我们通过对向量 \((w_+(t,x), w_-(t,x))\) 应用 \(P^{-1}\) 来恢复 \(U(t,x)\)。我们因此得到 \(u = (w_+ + w_-)/2\) 和 \(v = (w_+ - w_-)/2\)，作为以速度 \(\pm c\) 传播的波的组合。以等价的方式，我们通过对角化矩阵 \(W\)，将 \((w_+, w_-)\) 的方程与 \(U = (u, v)\) 满足的方程联系起来。

这种方法激励设计一种基于由 $w_{\pm}$ 满足的输运方程在正/负速度上的迎风离散的方案。具体地，我们设

```
$w_{+j}^{n+1} = w_{+j}^n - \frac{c\Delta t}{\Delta x}(w_{+j}^n - w_{+j-1}^n),$

$w_{-j}^{n+1} = w_{-j}^n + \frac{c\Delta t}{\Delta x}(w_{-j+1}^n - w_{-j}^n).$
```

因此，对 $u, v$ 的相应方案采取如下形式

```
$u_j^{n+1} = (w_{+j}^{n+1} + w_{-j}^{n+1})/2$

$= u_j^n - \frac{c\Delta t}{2\Delta x}(v_{j+1}^n - v_{j-1}^n) + \frac{c\Delta t}{2\Delta x}(u_{j+1}^n - 2u_j^n + u_{j-1}^n)$

$v_j^{n+1} = (w_{+j}^{n+1} - w_{-j}^{n+1})/2$

$= v_j^n - \frac{c\Delta t}{2\Delta x}(u_{j+1}^n - u_{j-1}^n) + \frac{c\Delta t}{2\Delta x}(v_{j+1}^n - 2v_j^n + v_{j-1}^n).$
```

我们因此恢复了一种 Lax-Friedrichs 类型的方案，使用中心有限差分来近似空间导数 $\partial_x$，并加入阶数为 $\Delta x$ 的数值扩散。与有限差分方案的比较见于图 3.40：精确解和 FD 解几乎无法区分，但 Lax-Friedrichs 方案表现出更强的数值扩散（对极值的低估和解的展开）。

## 3.4. 非线性问题：守恒定律

### 3.4.1. 标量守恒定律

显然，带有常系数的线性输运方程的数值模拟本身兴趣有限，因为我们知道精确解！3.2.4 节中提出的讨论的动机正在于，一方面，我们对解有一个简单的显式表达式，以便构建可靠方法的直觉；另一方面，为数值方案的分析奠定理论基础并提供工具。我们可以将这一视角扩展到更相关的非线性情况。我们首先关注未知数 $u$ 为标量值函数的情况。

#### 3.4.1.1. 分析要素

守恒定律解分析中得出的一个显著事实是，奇异性可能在有限时间内出现：即使初始数据无限光滑，解也可能在有限时间内变得不连续。这一现象与扩散方程所展示的情况正好相反。确实，我们看到对于热方程，尽管初始数据可以是不连续的，但解会瞬间变得 \( C^\infty \)。对于线性输运方程，正则性被保持：初始 \( C^\alpha \) 数据产生类 \( C^\alpha \) 的解。对于标量守恒定律，一般来说，\( C^\infty \) 数据会产生不连续解！显然，当解甚至不连续时，这一现象使得赋予方程以意义变得困难：我们必须在弱解框架内工作。同样重要的是，要强调与热方程的另一个根本区别。热方程以无限速度传播信息。确实，卷积关系表明，在所有点 \( x \) 和每个时刻，解都依赖于整个初始数据，与其支撑集无关。对于守恒定律，如同输运方程和波方程一样，信息以有限速度传播，在位置 \( x \) 和时间 \( t \) 处的解仅依赖于有限区域内的初始数据值。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_368_0.png)

图 3.40. 波方程模拟：Lax-Friedrichs 类型方案与有限差分方案的比较。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

我们可以尝试复制针对线性输运方程所持的论证，通过定义

```
$$\partial_t \rho + \partial_x f(\rho) = 0$$
```



通过沿特征曲线积分。这些曲线由微分方程定义

```
\frac{d}{ds}X(s; t, x) = f'(\rho(s, X(s; t, x))), \quad X(t; t, x) = x. \quad [3.44]
```

因此，\(X(s; t, x)\) 是时刻 \(t\) 处于位置 \(x\) 的粒子在时刻 \(s\) 的位置，且受速度场 \((t, x) \mapsto f'(\rho(t, x))\) 的作用。链式法则再次导出

```
\frac{d}{ds} \left[ \rho(s, X(s; t, x)) \right] = \nabla_{t,x} \rho(s, X(s; t, x)) \cdot \frac{d}{dt} \begin{pmatrix} s \\ X(s; t, x) \end{pmatrix}
= (\partial_t \rho)(s, X(s; t, x)) + \partial_x X(s; t, x) (\partial_x \rho)(s, X(s; t, x))
= (\partial_t \rho + f'(\rho) \partial_x \rho)(s, X(s; t, x)) = 0.
```

由此我们得到

```
\rho(t, x) = \rho_{init}(X(0; t, x)), \quad [3.45]
```

其中 \(\rho_{init}\) 是问题 [3.43] 在 \(t=0\) 时的初始数据。然而，与线性情况相反，表达式 [3.45] 现在具有 *隐式* 性质，因为特征曲线本身通过公式 [3.44] 依赖于解 \(\rho\)。我们仍可利用解沿特征曲线守恒的事实 \(\rho(t, X(t; 0, x)) = \rho_{init}(x)\)，将 [3.44] 改写为如下形式

```
\frac{d}{dt} X(t; 0, x) = f'(\rho(t, X(t; 0, x))) = f'(\rho_{init}(x)), \quad X(0; 0, x) = x.
```

由此可得

```
X(t; 0, x) = x + t f'(\rho_{init}(x)).
```

对于固定的 \(t > 0\)，我们用 \(\phi_t\) 表示函数 \(x \mapsto \phi_t(x) = x + t f'(\rho_{init}(x))\)。要将 \(\rho(t, x)\) 表示为初始数据 \(\rho_{init}\) 的函数，我们必须确定函数 \(\phi_t\) 的逆函数，该逆函数给出 \(X(0; t, x)\)，即时刻 \(t\) 离开位置 \(x\) 的粒子在时刻 0 的位置。我们注意到 \(\phi'_t(x) = 1 + t f''(\rho_{init}(x)) \rho'_{init}(x)\) 不一定具有恒定符号。因此，当 \(f\) 为凸函数且 \(\rho_{init}\) 单调递增时，\(\phi_t\) 在 \(\mathbb{R}\) 上具有逆函数（因为在这种情况下，\(\phi'_t(x) > 0\)，所以 \(x \mapsto \phi_t(x)\) 严格单调递增），但一般来说，可能存在 \(t > 0\) 的时刻，使得 \(\phi_t\) 不可逆。此时公式 [3.44] 和 [3.45] 将不再有意义。

现在让我们考虑另一种揭示正则性丢失现象的方法。令 \(v(t, x) = \partial_x \rho(t, x)\)。对 [3.43] 求导，我们得到

\(\partial_t v + f'(\rho)\partial_x v = -f''(\rho)v^2.\)

我们限于 Burgers 方程的情况，其中 \(f(\rho) = \rho^2/2\)。因此，\(f''(\rho) = 1\)，并且沿特征曲线，\(v\) 满足里卡蒂方程：\(V(t) = v(t, X(t; 0, x))\) 满足

\(\frac{d}{dt} V = -V^2.\)

该方程的解形式为 \(V(t) = \frac{1}{t+1/V(0)}\)。换句话说，我们有

\(v(t, x) = \left( t + \frac{1}{\partial_x \rho_{\text{Init}}(X(0; t, x))} \right)^{-1}.\) [3.46]

![](img/37e215dcb7e89ca3a6f4fef860ad1174_370_0.png)

**图 3.41.** Burgers 方程解的正则性丢失。关于本图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

然而，里卡蒂方程的解不是全局定义的（因为函数 \(x^2\) 不是一致 Lipschitz 的）：如果 \(V(0) < 0\)，则存在 \(0 < T < \infty\)，使得当 \(t \to T\) 时 \(V(t) = \frac{1}{t+1/V(0)} \to \infty\)。因此，当 \(\rho_{\text{Init}}\) 递减时，公式 [3.46] 对所有时间都无意义。图 3.41 说明了这一现象。它展示了 Burgers 方程在正时刻的解，初始数据正则但非单调（具体为高斯剖面）。我们注意到解在位置 \(x \simeq 1.43\) 处表现出不连续性。特别是，我们注意到解 \(\rho(t,x)\) 保持有界；相比之下，其空间导数 \(\partial_x \rho(t,x)\) 在该位置和时刻趋向于无穷大。因此我们理解了特征线分析的缺陷：由于 [3.44] 右边的项不是 Lipschitz 的，柯西-利普希茨定理的假设不成立，特征曲线无法对所有 \((t,x)\) 定义。

即使考虑正则初始数据，期望 [3.43] 的解对所有时间都保持正则也是完全不现实的。因此我们必须在弱解框架内工作。

### 定义 3.4。

我们说，函数 \(\rho \in L^1_{loc}(]0, \infty[ \times \mathbb{R})\) 是与初始数据 \(\rho_{init}\) 关联的 [3.43] 的 *弱解*，当且仅当 \(f(\rho) \in L^1_{loc}(]0, \infty[ \times \mathbb{R})\) 且对于所有测试函数 \(\varphi \in C^1_c(]0, \infty[ \times \mathbb{R})\)，都有

```
-\int_0^\infty \int_{\mathbb{R}} (\rho \partial_t \phi + f(\rho) \partial_x \phi)(t,x) \, dx \, dt - \int_{\mathbb{R}} \rho_{init}(x) \varphi(0,x) \, dx = 0. \quad [3.47]
```

我们注意到 [3.47] 中出现的积分本身有意义，即使 \(\rho\) 可能是不连续的。该公式来自将 [3.43] 乘以 \(\varphi\) 并进行分部积分。因此，这一概念使我们能够考虑 [3.43] 的不连续解。实际上，我们可以刻画 [3.43] 解的不连续性。确实，让我们假设 \((t,x) \mapsto \rho(t,x)\) 是 [3.43] 的一个弱解，在曲线 \(\Gamma = \{(x,t) \in \mathbb{R} \times [0, \infty[, x = s(t)\}\) 的两侧均为 \(C^1\) 类。函数 \(t \mapsto s(t)\) 刻画了奇异性的传播。我们记 \(\Omega^- = \{(x,t) \in \mathbb{R} \times ]0, \infty[, x < s(t)\}\) 和 \(\Omega^+ = \{(x,t) \in \mathbb{R} \times [0, \infty[, x > s(t)\}\)。我们用 \(\nu^\pm = (\nu_x^\pm, \nu_t^\pm)\) 表示 \(\Gamma\) 的法向量，指向 \(\Omega^\pm\) 的外侧。更具体地，我们有

```
\nu^- = \frac{1}{\sqrt{1 + |s'(t)|^2}} \begin{pmatrix} -1 \\ \dot{s}(t) \end{pmatrix}, \quad \nu^+ = -\nu^- .
```

设 \(\varphi\) 为一个支集严格包含于 \(]0, \infty[ \times \mathbb{R}\) 内的测试函数。由于 \(\rho\) 满足 [3.47]，我们有

```
0 = - \iint (\rho \partial_t \phi + f(\rho) \partial_x \phi) \, dx \, dt = - \iint_{\Omega^-} ... \, dx \, dt - \iint_{\Omega^+} ... \, dx \, dt
= \iint_{\Omega^-} (\partial_t \rho + \partial_x f(\rho)) \phi \, dx \, dt + \iint_{\Omega^+} (\partial_t \rho + \partial_x f(\rho)) \phi \, dx \, dt
- \int_{\Gamma^-} (\rho \nu_t^- + f(\rho) \nu_x^-) \phi \, d\gamma - \int_{\Gamma^+} (\rho \nu_t^+ + f(\rho) \nu_x^+) \phi \, d\gamma .
```

这里我们用 \(\Gamma^\pm\) 表示 \(\Omega^\pm\) 的边界。由于 \(\rho\) 是 [3.43] 在区域 \(\Omega^\pm\) 内的正则解，我们有

```
\int\int_{\Omega^\pm} (\partial_t \rho + \partial_x f(\rho)) \phi \, dx \, dt = 0.
```

考虑到 \(\Gamma^\pm = \Gamma\) 且 \(\nu^- = -\nu^+\) 的事实，我们得到

```
0 = - \iint (\rho \partial_t \phi + f(\rho) \partial_x \phi) \, dx \, dt
= \int_\Gamma [(\rho^+ - \rho^-) \nu_t^- + (f(\rho^+) - f(\rho^-)) \nu_x^-] \phi \, d\gamma
```

其中 \(\rho^\pm\) 表示 \(\rho\) 从 \(\Omega^\pm\) 侧趋向 \(\Gamma\) 的极限。由此我们推导出 \(\rho\) 和 \(f(\rho)\) 跳跃之间的以下关系——称为 Rankine-Hugoniot 关系：

```
(\rho^+ - \rho^-) \dot{s} - (f(\rho^+) - f(\rho^-)) = [\rho] \dot{s} - [f(\rho)] = 0.
```

![](img/37e215dcb7e89ca3a6f4fef860ad1174_372_0.png)

**图 3.42.** 不连续曲线和 Rankine-Hugoniot 关系

正则性丢失现象的识别可以追溯到19世纪中叶，当时 Challis 展示了一个悖论：等熵气体动力学方程（我们稍后将遇到）的解在某些时刻可以在同一点取不同值 [CHA 48]。随后 Stokes 建立了跳跃关系 [STO 48]，之后 Riemann [RIE 58/59]、Rankine [RAN 70] 和 Hugoniot [HUG 87, HUG 89] 将分析推进得更深。然而，考虑不连续解带来了新的困难：我们意识到此类非线性问题的弱解不是唯一的。例如，对于 Burgers 方程 \(f(\rho) = \rho^2/2\)，取恒为零的初始数据 \(\rho_{\text{init}}(x) = 0\)，我们可以证明 \(\rho_1(t, x) = 0\) 和 \(\rho_2(t, x) = \mathbb{1}_{-1/2 \le x < 0} - \mathbb{1}_{0 < x \le t/2}\) 均按定义 3.4 是解（它们都满足 Rankine-Hugoniot 关系，对于 \(\rho_2\) 分别取 \(s(t) = -t/2\)、\(s(t) = 0\) 和 \(s(t) = +t/2\) 以刻画该函数的三条不连续曲线，参见图 3.43）。因此，困难在于找到一个标准，使我们能够从所有弱解中选择一个（且仅一个）特定解。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_373_0.png)

**图 3.43.** 恒为零初始数据下 Burgers 方程的非熵解。

### 定义 3.5。

若对所有凸函数 \(\eta\)，用 \(q\) 表示 \(\eta' f'\) 的一个原函数，则 [3.43] 的一个弱解 \(\rho\) 被称为 *熵解*，当且仅当有

\(-\int_0^\infty \int_{\mathbb{R}} (\eta(\rho)\partial_t \phi + q(\rho)\partial_x \phi)(t,x) \, \mathrm{d}x \, \mathrm{d}t - \int_{\mathbb{R}} \eta(\rho_{\text{init}}(x))\phi(0,x) \, \mathrm{d}x \le 0 \quad [3.48]\)

对所有正测试函数 \(\phi \ge 0\) 成立。（我们有时将其写成缩写形式 “\(\partial_t \eta(\rho) + \partial_x q(\rho) \le 0\)”，并称函数 \((\eta, q)\) 构成一对熵-熵通量。）





显然，如果 \(\rho\) 是 [3.43] 的正则解，我们可以展开 [3.43] 中的导数并将方程写成如下形式

```
\(\partial_t \rho + f'(\rho) \partial_x \rho = 0.\)
```

通过应用链式法则，我们因此得到

```
\(\partial_t \eta(\rho) = -\eta'(\rho) f'(\rho) \partial_x \rho = -q'(\rho) \partial_x \rho = -\partial_x q(\rho).\)
```

然而，如果 \(\rho\) 是不连续的，这种非保守形式没有意义（在不连续点，乘积 \(f'(\rho) \partial_x \rho\) 是一个不连续函数与狄拉克测度的乘积）。事实上，[3.43] 的不连续解通常也不能是 \(\partial_t \eta(\rho) + \partial_x q(\rho) = 0\) 的弱解。确实，回到导致朗金-胡格诺关系的计算，我们得到

```
\([[\eta(\rho)]]\dot{s} - [[q(\rho)]] = (\eta(\rho^+) - \eta(\rho^-))\dot{s} - (q(\rho^+) - q(\rho^-))\)
\(= \int_{\rho^-}^{\rho^+} \eta'(z)\dot{s} \, \mathrm{d}z - \int_{\rho^-}^{\rho^+} q'(z) \, \mathrm{d}z\)
\(= \int_{\rho^-}^{\rho^+} \eta'(z)\dot{s} \, \mathrm{d}z - \int_{\rho^-}^{\rho^+} \eta' f'(z) \, \mathrm{d}z \quad \text{which becomes by integrating by parts}\)
\(= - \int_{\rho^-}^{\rho^+} \eta''(z) \left( \frac{f(\rho^+) - f(\rho^-)}{\rho^+ - \rho^-} (z - \rho^-) - (f(z) - f(\rho^-)) \right) \, \mathrm{d}z\)
\(= - \int_{\rho^-}^{\rho^+} \eta''(z) (z - \rho^-) \left( \frac{f(\rho^+) - f(\rho^-)}{\rho^+ - \rho^-} - \frac{f(z) - f(\rho^-)}{z - \rho^-} \right) \, \mathrm{d}z.\)
```

由于 \(\eta\) 是凸的，\(z \mapsto \eta''(z)(z - \rho^-)\) 在由 \(\rho^+\) 和 \(\rho^-\) 定义的区间 \(I\) 上恒定符号。如果假设 \(f\) 在 \(I\) 上是凸或凹的，则被积函数因此恒定符号，且 \([[\eta(\rho)]]\dot{s} - [[q(\rho)]]\) 当且仅当对所有 \(z \in I\) 都有 \(f(z) - f(\rho^-) = \frac{f(\rho^+) - f(\rho^-)}{\rho^+ - \rho^-}(z - \rho^-)\) 时才为零。这只有在 \(f\) 在 \(I\) 上是线性函数时才可能。因此，熵准则旨在选择可接受的不连续点。通过回到导致朗金-胡格诺关系的计算，我们发现定义 3.5 的选择准则表述为

```
\([[\eta(\rho)]]\dot{s} = (\eta(\rho^+) - \eta(\rho^-))\dot{s} \ge (q(\rho^+) - q(\rho^-)) = [[q(\rho)]].\) [3.49]
```

我们可以立即证明，例如，图 3.43 所示的 Burgers 方程弱解在三条不连续曲线上不满足该准则，使用函数 \(\eta(z) = z^2\)。确实，该准则恢复了如下定理 [KRU 70] 所述的唯一性。

### **定理 3.12（克鲁日科夫定理）。–** 标量守恒定律 [3.43] 具有一个唯一的弱熵解，对所有 $0 < R < \infty$ 满足连续性性质

$$\lim_{T \to 0} \left( \int_0^T \int_{|x| \le R} |\rho(t,x) - \rho(0,x)| \, dx \, dt \right) = 0.$$ [3.50]

该结果的证明具有技术性，超出了本书的范围。基本思想是使用一组为评估两个解之间的距离而选择的熵函数 \(\eta\) 的关系 [3.48]。采用一种截然不同的方法，我们可以证明，在通量 \(f\) 为凸函数的特殊情况下，仅需对一个*单一*凸熵函数 \(\eta\) 满足关系 [3.48]，参见 [PAN 94] 和 [DE 04]。在某些参考文献中，准则 [3.48] 针对 \(C_c^\infty(]0, \infty[\times\mathbb{R})\) 中的测试函数给出，以便初始数据项消失。如果我们对不一定在 \(t = 0\) 处消失的测试函数施加 [3.48]，则所得解满足性质 [3.50]。这一技术点微妙而精细，时间上的连续性是证明唯一性的基本性质。在通量 \(f\) 的某些假设下，我们可以放松条件 [3.50] 并仅对 \(\phi \in C_c^\infty(]0, \infty[\times\mathbb{R})\) 施加 [3.48]，参见 [CHE 00, VAS 01]。在此，我们将保留以下实用准则。

### **引理 3.5（拉克斯准则）。–** [3.43] 的弱熵解的不连续点满足

$f'(u_+) \le \dot{s} \le f'(u_-)$

特别是，当通量 \(f\) 是凸函数时，可接受的不连续点满足 \(u_+ \le u_-\)。

### **证明。–** 我们考虑克鲁日科夫熵/通量熵对

\(\eta_k(u) = |u-k|, \quad q_k(u) = (f(u) - f(k)) \text{sgn}(u-k)\)

它们定义了一族凸函数及其相关通量，参数为 \(k \in \mathbb{R}\)。熵准则

\(\|[u-k]\dot{s}\| \ge \|(f(u) - f(k)) \text{sgn}(u-k)\|\)

导出以下结论：

- 当 \(k < \min(u_-, u_+)\) 且 \(k > \max(u_-, u_+)\) 时，我们恢复朗金-胡格诺关系，因为在这些情况下 \(\text{sgn}(u_+ - k) = \text{sgn}(u_- - k)\)，我们一方面得到，（\(k < \min(u_-, u_+)\)）

\(f(u_+) - f(k) - f(u_-) + f(k) = f(u_+) - f(u_-)\)
\(\le \dot{s}(u_+ - k - u_- + k) = \dot{s}(u_+ - u_-)\)

另一方面，（\(k > \max(u_-, u_+)\)）

\(f(u_-) - f(k) - f(u_+) + f(k) = f(u_-) - f(u_+)\)
\(\le s(k - u_+ + k - u_-) = s(u_- - u_+).\)

- 当 \(k = \theta u_- + (1 - \theta) u_+\)，\(0 \le \theta \le 1\) 时，我们得到

\(s(|u_+ - k| - |u_- - k|)\)

\(= -(1 - 2 \theta) s |u_+ - u_-|\)

\(\ge (f(u_+) - f(k)) \text{sgn}(u_+ - k) - (f(u_-) - f(k)) \text{sgn}(u_- - k)\)

\(\ge \text{sgn}(u_+ - u_-) (f(u_+) - 2 f(k) + f(u_-)).\)

使用表达式 \(s = (f(u_+) - f(u_-)) / (u_+ - u_-)\)，我们可以写成

\(s |u_+ - u_-| = \text{sgn}(u_+ - u_-) (f(u_+) - f(u_-)).\)

因此我们得到

\(\text{sgn}(u_+ - u_-) (\theta f(u_+) + (1 - \theta) f(u_-) - f(\theta u_- + (1 - \theta) u_+)) \le 0\)

或者，对于 \(0 < \theta < 1\)，

\(\text{sgn}(u_+ - u_-) \left( \frac{f(u_+) + \theta(u_- - u_+)}{\theta} + f(u_+) - f(u_-) \right) \ge 0.\)

取极限 \(\theta \to 0\)，我们得到

\((u_+ - u_-) \text{sgn}(u_+ - u_-) / |u_+ - u_-| \times \left( -f'(u_+) + \frac{f(u_+) - f(u_-)}{u_+ - u_-} \right) \ge 0.\)

（下花括号：\(= |u_+ - u_-|\)）（下花括号：\(= s\)）

通过取极限 \(\theta \to 1\)，我们得到拉克斯不等式准则的另一个。

同样重要的是，至少直观地理解熵准则背后的动机。这一思想在 [LAD 57, LAX 54, LAX 57, LAX 60, OLE 57] 中得到显著发展，即将问题 [3.43] 视为当 \(\epsilon \to 0\) 时下列方程的极限

```
\(\partial_t \rho_\epsilon + \partial_x f(\rho_\epsilon) = \epsilon \partial_{xx}^2 \rho_\epsilon.\)
```

引入“粘性”项 \(\epsilon \partial_{xx}^2 \rho_\epsilon\) 可以通过两种方式来动机化：一是类比于当粘度变小时从纳维-斯托克斯方程推导欧拉方程（至少在形式上）（这一概念激发了“消失粘度近似”的名称），二是从数值阶数的考虑：正如我们在线性情况下所见，“好”的数值方案固有地引入这样的扩散项，参数 \(\epsilon\) 依赖于离散化参数（参见 [3.25]）。因此，对 [3.43] 的分析方法可以概述如下：

- 求解 \(\epsilon > 0\) 的抛物非线性问题 [3.51]。方程仍然是非线性的，我们期望扩散项将允许我们使用更正则的解（并且，因此，如果我们从解序列的角度思考，将具有更好的紧性性质），这将导致建立不动点策略⁴。
- 对参数 \(\epsilon > 0\) 建立*一致*估计。
- 由此推导紧性性质。
- 取极限 \(\epsilon \to 0\)。此时，困难在于处理非线性项 \(f(\rho_\epsilon)\)，这需要 \(\rho_\epsilon\) 具有强收敛性质。
- 建立熵准则和熵解的唯一性。

这些不同点基于极其精妙的分析技术，这里将不作详细解释；更多信息，参见 [GOD 91, SER 96a]。然而，我们可以从这个角度解释熵准则的起源。确实，[3.51] 的解 \(\rho_\epsilon\) 是正则的，我们有

```
\(\partial_t \eta(\rho_\epsilon) + \partial_x q(\rho_\epsilon) = \epsilon \eta'(\rho_\epsilon) \partial_{xx}^2 \rho_\epsilon\)
\(= \epsilon \partial_x (\eta'(\rho_\epsilon) \partial_x \rho_\epsilon) - \epsilon \eta''(\rho_\epsilon) |\partial_x \rho_\epsilon|^2.\)
```





通过积分，我们由此推导出

\[\frac{d}{dt} \int \eta(\rho_\epsilon) \, dx + \epsilon \int \eta''(\rho_\epsilon) |\partial_x \rho_\epsilon|^2 \, dx = 0.\]

取 \(\eta(\rho) = \rho^2/2\)，由此推导出，若 \(\rho_{init} \in L^2(\mathbb{R})\)，

\(\rho_\epsilon\) 在 \(L^\infty(0, T; L^2(\mathbb{R}))\) 中有界。

且

\(\sqrt{\epsilon} \partial_x \rho_\epsilon\) 在 \(L^2([0, T] \times \mathbb{R})\) 中有界。

更一般地，取 \(\eta(\rho) = \rho^p/p\) 或 \(\eta(\rho) = [\rho - \|\rho_{init}\|_\infty]_-^2\)，我们表明若 \(\rho_{init} \in L^p(\mathbb{R})\)，则对所有 \(1 \le p \le \infty\)（特别是，\(|\rho_\epsilon(t, x)| \le \|\rho_{init}\|_\infty\)），\(\rho_\epsilon\) 在 \(L^\infty(0, T; L^p(\mathbb{R}))\) 中有界。因此，我们写出

\[\partial_t \rho_\epsilon + \partial_x f(\rho_\epsilon) = \sqrt{\epsilon} \partial_x (\sqrt{\epsilon} \partial_x \rho_\epsilon) \xrightarrow[\epsilon \to 0]{} 0\]

唯一的困难在于对 \(f(\rho_\epsilon)\) 取极限。最后，若 \(\eta\) 为凸函数，则有

\[\partial_t \eta(\rho_\epsilon) + \partial_x q(\rho_\epsilon) = \underbrace{\sqrt{\epsilon} \partial_x \left( \sqrt{\epsilon} \eta''(\rho_\epsilon) \partial_x \rho_\epsilon \right)}_{\longrightarrow 0} - \underbrace{\epsilon \eta''(\rho_\epsilon) |\partial_x \rho_\epsilon|^2}_{\le 0},\]

这一关系引出了熵准则：项 \(-\epsilon \eta''(\rho_\epsilon) |\partial_x \rho_\epsilon|^2\) 是有界的，先验其当 \(\epsilon \to 0\) 时的极限不为零，但具有定符号。

总之，我们必须牢记：

- [3.43] 的解通常在有限时间内变得不连续，即使初始数据是正则的。
- 这一现象要求我们在弱解框架内工作。
- 弱解不唯一；通过同时施加熵准则来重新确立唯一性。

在数值模拟方面，这一讨论导致以下困难：

- 方案必须能够再现这些关于奇异性出现的现象，
- 并能够跟踪它们随时间发展的传播。

- [3.43] 的解先验满足数值解必须保守的自然条件（积分 \(\int \rho(t,x) \, dx = \int \rho_{init}(x) \, dx\) 的保守性，\(L^\infty\) 估计等）。
- 方案必须找到熵解，因此数值解必须满足熵准则的离散版本。

在此基础上，图 3.44 展示了用四种不同方案针对 *相同* Burgers 方程并从相同初始状态出发所得的数值解。这些解显示出不连续性。然而，标记为 LxW 的方案表现出强震荡，UpW 方案产生的解不满足 Lax 准则，这与 LxF 和 EO 方案形成对比，后两者找到了一个可接受的解。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_379_0.png)

**图 3.44.** *用四种不同数值方案对 Burgers 方程进行的模拟*

#### 3.4.1.2. 标量守恒律的 Lax–Friedrichs 和 Rusanov 方案

这里的思路是从线性情况的研究中汲取灵感，以适当的方式移置通量。为此，我们令 \(c = \sup_{|u| \le M} |f'(u)|\) 并将方程改写为形式

\[\partial_t u + \partial_x f(u) = \partial_t u + \frac{1}{2} \partial_x (f(u) - cu) + \frac{1}{2} \partial_x (f(u) + cu) = 0.\]

我们注意到，对于 $f(u) - cu$，“速度” $f'(u) - c$ 由构造为负，而对于 $f(u) + cu$，“速度” $f'(u) + c$ 由构造为正。这产生了迎风策略：第一项向右，第二项向左。因此，数值通量定义为

\[\mathbb{F}(u_{j+1}, u_j) = \frac{1}{2}(f(u_{j+1}) - cu_{j+1}) + \frac{1}{2}(f(u_j) + cu_j) \tag{3.52}\]

这从而导致方案

\[u_j^{n+1} = u_j^n - \frac{\Delta t}{h_j}(\mathbb{F}(u_{j+1}^n, u_j^n) - \mathbb{F}(u_j^n, u_{j-1}^n)) = u_j^n - \frac{\Delta t}{2h_j}(f(u_{j+1}) - f(u_{j-1})) + c \frac{\Delta t}{2h_j}(u_{j+1}^n - 2u_j^n + u_{j-1}^n) \tag{3.53}\]

该方案可被解释为在有限差分意义下对方程的一致近似，时间上一阶，空间上二阶

\[\partial_t u + \partial_x f(u) = \frac{ch}{2} \partial_{xx}^2 u.\]

然而，正如我们在前一节中针对线性输运方程详细讨论的那样，有限差分意义下的一致性概念对于分析这些方案并不十分合适。应引入一种适应有限体积形式主义的新的一致性定义。

### 定义 3.6. - 具备数值通量 $F_{j+1/2} = \mathbb{F}(u_{j+1}, u_j)$ 的 FV 方案 [3.12]，若数值通量 $\mathbb{F}$ 满足，则称其与方程 $\partial_t u + \partial_x f(u)$ *在 FV 意义下一致*

\[\mathbb{F}(u, u) = f(u).\]

方案 [3.52]-[3.53] 显然符合定义 3.6 所指意义下的一致性。此外，我们可以找出一个关于数值参数的条件，该条件保证了问题解的自然估计的保持。

### 提议 3.8. - 我们假设 $f$ 是凸函数，且数值参数满足

\[\sup_{|u| \le M} |f'(u)| \frac{\Delta t}{kh} \le 1.\]

因此，方案 [3.52]-[3.53] 是 $L^\infty$-稳定的：若对所有 $j$ 有 $|u_j^0| \le M$，则对所有 $n, j$ 有 $|u_j^n| \le M$。

### 证明. 由于 $f$ 是凸函数，对所有 $x, y$，有

\[f(y) \ge f(x) + f'(x)(y - x).\]

由此推导出

\[f(u_{j-1}^n) \ge f(u_{j+1}^n) + f'(u_{j+1}^n)(u_{j-1}^n - u_{j+1}^n)\]

且

\[f(u_{j+1}^n) \ge f(u_{j-1}^n) + f'(u_{j-1}^n)(u_{j+1}^n - u_{j-1}^n).\]

由此可得

\[\begin{aligned}
u_j^{n+1} &= \frac{c \Delta t}{2 h_j}(u_{j+1}^n + u_{j-1}^n) + u_j^n(1 - c \frac{\Delta t}{h_j}) - \frac{f(u_{j+1}^n) - f(u_{j-1}^n)}{2} \frac{\Delta t}{h_j} \\
&\le \frac{c \Delta t}{2 h_j}(u_{j+1}^n + u_{j-1}^n) + u_j^n(1 - c \frac{\Delta t}{h_j}) - \frac{\Delta t}{2 h_j} f'(u_{j-1}^n)(u_{j+1}^n - u_{j-1}^n) \\
&\le (1 - c \frac{\Delta t}{h_j}) u_j^n + \frac{\Delta t}{2 h_j} \underbrace{(c - f'(u_{j-1}^n))}_{\ge 0} u_{j+1}^n + \frac{\Delta t}{2 h_j} \underbrace{(c + f'(u_{j-1}^n))}_{\ge 0} u_{j-1}^n \\
&\le (1 - c \frac{\Delta t}{h_j} + \frac{\Delta t}{2 h_j} (c - f'(u_{j-1}^n) + c + f'(u_{j-1}^n)) \underbrace{\sup_k |u_k^n|}_{=M} \le M.
\end{aligned}\]

同样，我们得到

\[\begin{aligned}
u_j^{n+1} &\ge (1 - c \frac{\Delta t}{h_j}) u_j^n + \frac{\Delta t}{2 h_j} (c - f'(u_{j+1}^n)) u_{j+1}^n + \frac{\Delta t}{2 h_j} (c + f'(u_{j+1}^n)) u_{j-1}^n \\
&\ge (1 - c \frac{\Delta t}{h_j} + \frac{\Delta t}{2 h_j} (c - f'(u_{j-1}^n) + c + f'(u_{j-1}^n)) \underbrace{\inf_k |u_k^n|}_{=m} \ge m.
\end{aligned}\]

该论证还表明 CFL 条件仍然满足：$f$ 是凸函数，因此 $f'$ 单调递增，且我们始终有 $|f'(u_j^n)| \frac{\Delta t}{h_j} \le 1. \square\)

更一般地，引入以下概念很有意思。

### 定义 3.7. - 我们说 [3.12] 的数值通量 $F_{j+1/2} = \mathbb{F}(u_{j+1}, u_j)$ 是单调的，若函数 $(u, v) \mapsto \mathbb{F}(u, v)$ 满足

\[\partial_u \mathbb{F}(u, v) \le 0, \quad \partial_v \mathbb{F}(u, v) \ge 0.\]

该定义给出了满足最大原理的一个简单实用的准则，即数值解保持 \( L^\infty \) 界的性质。其思路是通过写出以下形式来识别一个凸组合

\[\begin{aligned}
u_j^{n+1} &= u_j^n - \frac{\Delta t}{h_j} \left( \mathbb{F}(u_{j+1}^n, u_j^n) - \mathbb{F}(u_j^n, u_{j-1}^n) \right) \\
&= u_j^n - \frac{\Delta t}{h_j} \left( \mathbb{F}^n(u_{j+1}^n, u_j^n) - \mathbb{F}(u_j^n, u_j^n) \right) - \frac{\Delta t}{h_j} \left( \mathbb{F}(u_j^n, u_j^n) - \mathbb{F}(u_j^n, u_{j-1}^n) \right) \\
&= u_j^n + \lambda_j^n (u_{j+1}^n - u_j^n) - \mu_j^n (u_j^n - u_{j-1}^n),
\end{aligned}\]

其中我们令

\[\begin{aligned}
\lambda_j^n &= -\frac{\Delta t}{h_j} \frac{\mathbb{F}(u_{j+1}^n, u_j^n) - \mathbb{F}(u_j^n, u_j^n)}{u_{j+1}^n - u_j^n} = -\int_0^1 \partial_1 \mathbb{F}(u_j^n + \theta(u_{j+1}^n - u_j^n), u_j^n) \, d\theta, \\
\mu_j^n &= \frac{\Delta t}{h_j} \frac{\mathbb{F}(u_j^n, u_j^n) - \mathbb{F}(u_j^n, u_{j-1}^n)}{u_j^n - u_{j-1}^n} = \int_0^1 \partial_2 \mathbb{F}(u_j^n, u_{j-1}^n + \theta(u_j^n - u_{j-1}^n)) \, d\theta.
\end{aligned}\]

由此得到

\[u_j^{n+1} = (1 - \lambda_j^n - \mu_j^n) u_j^n + \lambda_j^n u_{j+1}^n + \mu_j^n u_{j-1}^n.\]

假设系数 \( \lambda_j^n \) 和 \( \mu_j^n \) 为正。再假设 \( u_j^n \) 在 \( [-M, M] \) 中，且通量函数 \( \mathbb{F} \) 在 \( [-M, M] \times [-M, M] \) 上是 \( \Lambda \)-Lipschitz。因此，我们观察到 \( \lambda_j^n \le \frac{\Delta t}{h_j} \Lambda \)，\( \mu_j^n \le \frac{\Delta t}{h_j} \Lambda \)。由此可知，在条件 \( 2 \frac{\Delta t}{h_j} \Lambda \le 1 \) 下，\( u_j^{n+1} \) 仍保持在区间 \( [-M, M] \) 中。

### 引理 3.6. – 我们假设通量 \( \mathbb{F} \) 是单调的。我们还假设 \( \mathbb{F} \) 是局部 Lipschitz 的。若对所有 \( j \) 有 \( |u_j^n| \le M \)，且时间步满足 \( 2 \frac{\Delta t}{h_j} \Lambda \le 1 \)，其中 \( \Lambda \) 表示 \( \mathbb{F} \) 在 \( [-M, M] \times [-M, M] \) 上的 Lipschitz 常数，则对所有 \( j \)，我们再次有 \( |u_j^{n+1}| \le M \)。

### 定理 3.13 (Lax-Wendroff 定理). – 我们假设

- i) 方案一致（在 FV 意义下），
- ii) 方案是 \( L^\infty \)-稳定的，因此对所有 \( n, j \)，\( |u_j^n| \le M \)。

我们令

\[u_\Delta(t, x) = \sum_{n,j} u_j^n \mathbf{1}_{n\Delta t \le t < (n+1)\Delta t} \mathbf{1}_{x_{j-1/2} \le x < x_{j+1/2}}.\]

我们假设当 \( \Delta t \) 和 \( h \) 趋于 0 时，\( u_\Delta \) 在 \( L^1_{loc}([0, T] \times \mathbb{R}) \) 中有一个极限 \( u \)。因此，\( u \) 是 [3.43] 的一个弱解。





该陈述 [LAX 60] 仍然提出两个问题：

- a) 如何保证 \(u_\Delta\) 向 \(u\) 的强收敛？
- b) 守恒律 [3.43] 的弱解不唯一；为了保证唯一性，还必须满足熵不等式。因此，所使用的格式是否具有熵性？

为了回答 a)，必须使用紧性论证。其思想是检查 \(u\) 的导数的离散形式。我们通过回到 [3.43] 的粘性近似来解释该策略

\[
\partial_t u_\epsilon + \partial_x f(u_\epsilon) = \epsilon \partial_{xx}^2 u_\epsilon.
\]

对变量 \(x\) 求导，我们再次得到

\[
\partial_t(\partial_x u_\epsilon) + \partial_x(f'(u_\epsilon)\partial_x u_\epsilon) = \epsilon \partial_{xx}^2(\partial_x u_\epsilon).
\]

设 \(Z : \mathbb{R} \to \mathbb{R}\) 为给定的凸函数。将此关系乘以 \(Z'(\partial_x u_\epsilon)\) 然后积分

\[
\frac{d}{dt} \int Z(\partial_x u_\epsilon) \, dx + \varepsilon \int Z''(\partial_x u_\epsilon) |\partial_{xx}^2 u_\epsilon|^2 \, dx
= - \int \partial_x(f'(u_\epsilon)\partial_x u_\epsilon) Z'(\partial_x u_\epsilon) \, dx
= - \int \left[ \partial_x(f'(u_\epsilon)) \partial_x u_\epsilon Z'(\partial_x u_\epsilon) + f'(u_\epsilon)\partial_x(\partial_x u_\epsilon) Z'(\partial_x u_\epsilon) \right] dx
= - \int \left[ \partial_x(f'(u_\epsilon)) \partial_x u_\epsilon Z'(\partial_x u_\epsilon) + f'(u_\epsilon)\partial_x(Z(\partial_x u_\epsilon)) \right] dx.
\]

由于 \(Z\) 是凸函数，左边第二项为正。我们现在试图通过明智地选择函数 \(Z\) 来消除右边的项。具体地，取 \(Z(s) = |s|\)，则有 \(Z'(s) = \text{sgn}(s)\) 且 \(\partial_x u_\epsilon Z'(\partial_x u_\epsilon) = |\partial_x u_\epsilon| = Z(\partial_x u_\epsilon)\)，因此右边的项变为

\[
-\int \partial_x(f'(u_\epsilon)Z(\partial_x u_\epsilon)) \, dx = 0.
\]

最后，由此推导出

\[
\int |\partial_x u_\epsilon|(t,x) dx \le \int |\partial_x u_\epsilon|(0,x) dx.
\]

该计算仍然是形式化的，因为对于这种函数选择 \( Z''(s) = \delta(s = 0) \)，分部积分不成立。为了使论证严格，我们必须使用正则、凸且收敛于 \( |s| \) 的函数 \( Z_\eta(s) \)（例如 \( Z_\eta(s) = \frac{s^2}{\sqrt{s^2+\eta}} \)）。因此，当初始数据本身满足 \( \partial_x u_{0\text{init}} \in L^1(\mathbb{R}) \) 时，我们得到 (3.43) 解上的“BV界”。关于空间

\[
\text{BV}(\mathbb{R}) = \{ u \in L^\infty(\mathbb{R}), \partial_x u \in L^1(\mathbb{R}) \}.
\]

的构造和性质，可参阅 [EVA 92, chapter 5]。

特别是，对于所有有界域 \(\Omega\)，在 \(\text{BV}(\Omega)\) 中有界的集合紧嵌入 \( L^1(\Omega) \)（参见 [EVA 92, theorem 4, Sec. 5.2.3]）。我们将注意到函数 \( u_\varepsilon \) 依赖于时间和空间两个变量：要在 \( L^1_{loc}([0, T] \times \mathbb{R}) \) 中建立紧性，必须证明（参见 [GOU 11, theorem 7.56]）对于所有函数 \( \varphi \in C_c^\infty([0, T] \times \mathbb{R}) \)，有

\[
\lim_{h,k \to 0} \sup_{\epsilon > 0} \int_0^t \int_{\mathbb{R}} |u_\varepsilon(t+k, x+h) - u_\varepsilon(t, x)| |\varphi(t, x)| \, dx \, dt = 0.
\]

BV 估计在空间变量方面提供了必要的控制，但我们仍需在时间变量方面达到所需的行为。为此，我们回到方程，其中 \( \partial_t u_\varepsilon = \partial_x(-f(u_\varepsilon) + \varepsilon \partial_x u_\varepsilon) \) 被表示为在所有 \( 0 < R < \infty \) 上在 \( L^1([0, T] \times (-R, R)) \) 中一致有界的函数的空间导数。该估计使我们能够在 \( L^1 \) 范数中获得紧性。将这些论证适应离散问题的基础是以下概念，它给出了 BV 框架的离散类比 [LAX 77, HAR 84]。

### 定义 3.8

若有限体积格式满足

\[
\sum_j |u_{j+1}^{n+1} - u_j^{n+1}| \le \sum_j |u_{j+1}^n - u_j^n|.
\]

则称其为 TVD。

### 引理 3.7 (Le Roux-Harten 引理)

形式为

\[
u_j^{n+1} = u_j^n + C_{j+1/2}^n (u_{j+1}^n - u_j^n) - D_{j-1/2}^n (u_j^n - u_{j-1}^n)
\]

的格式，其中

\[
C_{j+1/2}^n \ge 0 \quad D_{j+1/2}^n \ge 0, \quad C_{j+1/2}^n + D_{j-1/2}^n \le 1
\]

是 \( L^\infty \)-稳定的。如果此外

\[
C_{j+1/2}^n + D_{j+1/2}^n \le 1
\]

则该格式是 TVD。

证明.- 通过写成

\[
u_j^{n+1} = (1 - C_{j+1/2}^n - D_{j-1/2}^n)u_j^n + C_{j+1/2}^n u_{j+1}^n + D_{j-1/2}^n u_{j-1}^n.
\]

来识别一个凸组合。

这保证了 \(L^\infty\) 界的保持。接下来，我们必须计算

\[
\begin{aligned}
u_{j+1}^{n+1} - u_j^{n+1} &= u_j^{n+1} + C_{j+3/2}^n(u_{j+2}^n - u_{j+1}^n) - D_{j+1/2}^n(u_{j+1}^n - u_j^n) \\
&\quad - u_j^n - C_{j+1/2}^n(u_{j+1}^n - u_j^n) + D_{j-1/2}^n(u_j^n - u_{j-1}^n) \\
&= (u_{j+1}^n - u_j^n)(1 - C_{j+1/2}^n - D_{j+1/2}^n) \\
&\quad + C_{j+3/2}^n(u_{j+2}^n - u_{j+1}^n) + D_{j-1/2}^n(u_j^n - u_{j-1}^n).
\end{aligned}
\]

在右边的项中，所有系数均假设为正，因此经过分部求和后得到

\[
\begin{aligned}
\sum_j |u_{j+1}^{n+1} - u_j^{n+1}| &\le \sum_j |u_{j+1}^n - u_j^n|(1 - C_{j+1/2}^n - D_{j+1/2}^n + C_{j+1/2}^n + D_{j+1/2}^n) \\
&\le \sum_j |u_{j+1}^n - u_j^n|.
\end{aligned}
\]

\(C_{j+1/2}^n, D_{j-1/2}^n\) 的正性可解释为格式的迎风条件，另一个实际上是对时间和空间步长的稳定性约束。\(\square\)

### 引理 3.8

在 CFL 约束下，格式 [3.52]-[3.53] 是 TVD。

证明.- 我们试图将格式写成所谓的增量形式，该形式出现在 Le Roux-Harten 引理的陈述中。我们有

\[
\begin{aligned}
u_j^{n+1} = u_j^n &+ (u_{j+1}^n - u_j^n)\frac{c\Delta t}{2h_j} - (f(u_{j+1}^n) - f(u_j^n))\frac{c\Delta t}{2h_j} \\
&- (u_j^n - u_{j-1}^n)\frac{c\Delta t}{2h_j} - (f(u_j^n) - f(u_{j-1}^n))\frac{c\Delta t}{2h_j}.
\end{aligned}
\]

因此我们设

\[
C_{j+1/2}^n = \frac{\Delta t}{2h_j}(c - a_{j+1/2}^n), \quad D_{j+1/2}^n = \frac{\Delta t}{2h_j}(c + a_{j+1/2}^n)
\]

其中

\[
f(u_{j+1}^n) - f(u_j^n) = \underbrace{\int_0^1 f'(u_j^n + \tau(u_{j+1}^n - u_j^n)) \, d\tau}_{=a_{j+1/2}^n} (u_{j+1}^n - u_j^n).
\]

由于 CFL 条件，我们确实有 \(C_{j+1/2}^n + D_{j+1/2}^n = \frac{c\Delta t}{h_j} \le 1\)，且系数为正。

#### 3.4.1.3. 数值示例

方法的实现分为两个阶段：通量 \(F_{j+1/2}\) 的计算，以及未知值的更新，其形式简单为 \(u \leftarrow u - \frac{\Delta t}{\Delta x}(Fp - Fm)\)（其中 \(u\) 是包含 \(J\) 个分量 \(u_1, ..., u_J\) 的向量，而 \(Fp\) 和 \(Fm\) 以通量为其分量）。第二阶段因此是共同的，只有通量的评估是所用方法特有的。我们将比较几种格式对于 Burgers 方程（\(f(\rho) = \rho^2/2\)）和 Lighthill-Whitham-Richards (LWR) 方程（\(f(\rho) = V\rho(1 - \rho)\)）的行为：

- Lax-Friedrichs:

\[
F_{j+1/2} = \mathbb{F}(u_{j+1}, u_j) = \frac{f(u_j) + f(u_{j+1})}{2} - \frac{\Delta x}{2\Delta t}(u_{j+1} - u_j).
\]

中心格式由数值粘度 \(\frac{\Delta x^2}{2\Delta t}\) 稳定。

- Rusanov:

\[
F_{j+1/2} = \mathbb{F}(u_{j+1}, u_j) = \frac{f(u_j) + f(u_{j+1})}{2} - M_{j+1/2} \frac{u_{j+1} - u_j}{2},
\]

其中 \(M_{j+1/2} = \max(|f'(u_{j+1})|, |f'(u_j)|)\)。这是 Lax-Friedrichs 格式的一个变体，其中数值粘度在本地定义。

- Lax-Wendroff:

\[
F_{j+1/2} = \mathbb{F}(u_{j+1}, u_j) = \frac{f(u_j) + f(u_{j+1})}{2} - \frac{\Delta t}{2\Delta x} f'\left(\frac{u_{j+1} + u_j}{2}\right)(f(u_{j+1}) - f(u_j)).
\]

该格式在时间和空间上二阶一致 [LAX 60, RIC 63]。

- Enquist-Osher:

\[
F_{j+1/2} = \mathbb{F}(u_{j+1}, u_j) = \int_0^{u_{j+1}} [f'(z)]_- dz - \int_0^{u_j} [f'(z)]_+ dz
\]

其中 \([X]_\pm = \max(0, \pm X) = \frac{X \pm |X|}{2} \ge 0\)。为了得到该格式，我们写成

\[
f(\rho) = \int_0^\rho f'(z) dz = \int_0^\rho [f'(z)]_+ dz - \int_0^\rho [f'(z)]_- dz,
\]

然后，为了在界面 \(x_{j+1/2}\) 处评估该量，我们根据符号进行迎风，即对负部分使用未知量 \(u_{j+1}\)，并使用未知量



$u_j$ 的正部分。稍后我们将看到该方案的另一种解释。对于 Burgers 方程，我们有

$\bar{F}_{j+1/2}^{\text{Burgers}} = \rho_j + \frac{|\rho_j|}{4} + \frac{\rho_{j+1} - |\rho_{j+1}|}{4}$

而对于 LWR 方程，我们有

$F_{j+1/2}^{\text{LWR}} = (3u_j(1-u_j)) \times \mathbf{1}_{(3-6u_j) \ge 0} + 3/4 \times \mathbf{1}_{(3-6u_j) < 0} + (3u_{j+1}(1-u_{j+1}) - 3/4) \times \mathbf{1}_{(3-6u_{j+1}) < 0}$

- 迎风：

$F_{j+1/2} = \mathbb{F}(u_{j+1}, u_j) = \begin{cases} f(u_j) & \text{if } f'\left(\frac{u_{j+1}+u_j}{2}\right) \ge 0, \\ f(u_{j+1}) & \text{if } f'\left(\frac{u_{j+1}+u_j}{2}\right) < 0. \end{cases}$

- 非保守迎风：

$F_{j+1/2} = \mathbb{F}(u_{j+1}, u_j) = (u_{j+1} - u_j) \frac{f'(u_j) - |f'(u_j)|}{2}$.

该方案基于方程 $\partial_t \rho + f'(\rho)\partial_x \rho = 0$ 的非保守形式，且空间导数 $\partial_x \rho$ 的近似根据 $f'(\rho_j)$ 的符号进行偏中心化。

- Roe：

$F_{j+1/2} = \mathbb{F}(u_{j+1}, u_j) = \begin{cases} f(u_j) & \text{if } \frac{f(u_{j+1}) - f(u_j)}{u_{j+1} - u_j} \ge 0, \\ f(u_{j+1}) & \text{if } \frac{f(u_{j+1}) - f(u_j)}{u_{j+1} - u_j} < 0. \end{cases}$

这里的想法与迎风方案相同，但将 $f'$ 替换为离散评估。

我们首先对 Burgers 方程进行模拟：$\rho$ 越大，速度 $f'(\rho) = \rho$ 越大。此处，计算域为区间 $[0, 5]$，采用均匀步长 $\Delta x = 1/100$ 进行离散。时间间隔由 $\Delta t = 0.95 \times \Delta x$ 确定。对于以 $x = 2$ 为中心的高斯数据，所得结果见图 3.45。我们确实观察到了奇异性的形成：解变得不连续，并且该不连续性从左向右传播。在这种情况下，Engquist-Osher、迎风和 Roe 方案是相同的。数值扩散的影响在 Lax-Friedrichs 方案中更为显著。

Lax–Wendroff 方案在不连续点处高估了 $\rho$ 的值（它超过了极限 $\rho_{Max} = 1$）。非保守迎风方案产生的解中奇异性的传播速度不正确。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_388_0.png)

图 3.46 显示了使用数据 \(1_{[-2.5, 1]}\) 得到的解。数据是不连续的，但该不连续性不满足 Lax 准则：稳态解是不可接受的。然而，由 Lax–Wendroff、Roe 和迎风方案产生的解因此不是熵解。非保守方案也给出了错误的解。其他方案给出了预期的解。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_388_1.png)

图 3.47 显示了以阶梯函数作为初始数据所得的解。我们得出了相同的结论。非保守方案没有以正确的速度传播奇异性。Lax-Wendroff 方案在不连续点处高估了解的值。它还产生振荡并构造一个人工不连续性，解中出现负值。Lax-Friedrichs 方案导致更强的数值扩散（不连续性展开，解更平滑）。对于这些数据，迎风和 Roe 方案与 Engquist-Osher 方案重合（但我们要记住这是一个特例，前一个例子表明这些方案可以产生不可接受的解。）

![](img/37e215dcb7e89ca3a6f4fef860ad1174_389_0.png)

### 图 3.47. 多种方案对 Burgers 方程的模拟。关于本图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

接下来，我们在区间 [0, 5] 上测试 LWR 模型，最大速度 V = 3。空间（均匀）步长为 Δx = 1/100。我们设置 Δt = 0.95 × Δx/3。数值结果见图 3.48。初始数据由双阶梯组成：左侧密度为 0.3 的阶梯移动得比右侧更快，右侧阶梯因密度为 0.9 而受阻。不同方案的行为，如同已用 Burgers 方程展示的那样，更加突出。非保守方案不能给出正确的传播速度。Lax-Wendroff 方案产生不正确的剖面（不可接受的不连续性、负密度值、极值高估）。Roe 和迎风方案的解几乎无法区分；它们也显示出不可接受的不连续性。最后，Lax-Friedrichs 方案的剖面受到更强数值扩散的影响。至于解的行为，我们可以给出以下要点。不连续性前方的波前松弛，左侧的块追上右侧的块。在时间 T = 0.8 时，两个块已合并。我们还看到这些块离开了计算域。由于我们设置了周期性边界条件，因此我们看到这些块在 x = 0 处重新出现。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_390_0.png)

#### 3.4.1.4. 森林火灾的传播

现在将要研究的示例受 [LE 99] 启发。我们试图描述森林火灾的演化。森林由整个 $\mathbb{R}^2$ 平面表示，以忽略与边界条件相关的任何困难。我们通过火焰前沿的演化来描述燃烧现象，火焰前沿将已经燃烧的部分与尚未消耗的部分分开。该前沿由一条曲线描述

$$y = p(t, x).$$

我们将利用若干简单的建模规则来建立 p 满足的演化方程。具体来说，在时间 $t \ge 0$ 时，火灾前沿由

$$C(t) = \{(x, y) \in \mathbb{R}^2, y = p(t, x)\},$$

和区域

$$\{(x, y) \in \mathbb{R}^2, y < p(t, x)\}$$

表示在时间 \( t > 0 \) 时已经被消耗的森林部分。燃烧现象由传播速度 \( c \) 表征，我们将假设其为常数（尽管这一假设不太现实：由于不同类型植被的分布、土壤湿度等并不均匀，传播速度应在本地定义）。因此，在时间间隔 \( [t, t + \Delta t] \) 内，位于 \( C(t) \) 之外且距 \( C(t) \) 上一点小于 \( c\Delta t \) 的所有 \( \mathbb{R}^2 \) 点都会被烧毁。如果我们考虑分别位于火焰前沿 \( \mathscr{C}'(t + \Delta t) \) 和 \( \mathscr{C}'(t) \) 上的任意两点 \( M \) 和 \( M' \)（见图 3.49），则这两点之间的距离必须大于或等于 \( c\Delta t \)，否则 \( M \) 将位于 \( M' \) 在时间 \( \Delta t \) 内周围的烧毁区域中。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_391_0.png)

**图 3.49.** 火焰前沿的演化。以 M' 为中心、半径为 cΔt 的圆表示在时间 Δt 内该点周围被烧毁的区域。线段 MM' 的长度为 \(\sqrt{(x - x')^2 + (p(t + \Delta t, x) - p(t, x'))^2}\)。因此该长度必须 \(\ge c\Delta t\)

从数学角度看，这转化为以下性质：

\(\forall (x, x') \in \mathbb{R}^2, \quad |x - x'|^2 + |p(t + \Delta t, x) - p(t, x')|^2 \ge c^2 \Delta t^2.\) [3.54]

此外，对于所有 \(x \in \mathbb{R}\)，我们有

\(\inf_{x' \in \mathbb{R}} \{ |x - x'|^2 + |p(t + \Delta t, x) - p(t, x')|^2 \} = c^2 \Delta t^2.\) [3.55]

确实，我们立即从 [3.54] 推断出 [3.55] 中关于 \(x'\) 的下确界大于或等于 \(c \Delta t\)。假设下确界严格大于 \(c \Delta t\) 意味着，对于所有 \(x'\)，前沿 \(\mathscr{C}(t)\) 上的点 \((x', p(t, x'))\) 满足 \(|x - x'|^2 + |p(t + \Delta t, x) - p(t, x')|^2 > c^2 \Delta t^2\)。因此我们可以找到坐标为 \((x - y)\) 且 \(y < p(t + \Delta t, x)\) 的点，并且到 \((x, p(t, x))\) ——即 \((y - p(t, x))\)——的距离仍然严格大于 \(c \Delta t\)。这些点位于曲线 \(\mathscr{C}'(t + \Delta t)\) 下方，应当被烧毁。然而，这些是横坐标为 \(x\) 的点，在时间 \(\Delta t\) 内无法通过以速度 \(c\) 移动从 \((x, p(t, x))\) 到达（在图 3.49 中，这些点位于灰色圆外）。因此我们得出矛盾。

我们试图利用 (3.55) 来获得描述前沿演化的偏微分方程。我们可以再次将 [3.55] 写成形式

\(\sup_{x' \in \mathbb{R}} \{ c^2 \Delta t^2 - |x - x'|^2 - |p(t + \Delta t, x) - p(t, x')|^2 \} = 0.\)

事实上，我们可以限制取上确界的集合

\(\sup_{|x - x'| \le c \Delta t} \{ c^2 \Delta t^2 - |x - x'|^2 - |p(t + \Delta t, x) - p(t, x')|^2 \} = 0.\) [3.56]

（因为当 \(|x - x'| > c \Delta t\) 时，被评估的量 \(\{...\}\) 严格为负）。我们可以继续利用这一观察。如果点 \((x, y) = (x, p(t + \Delta t, x))\) 源自 \(\mathscr{C}(t)\) 上的一点，则它位于前沿 \(\mathscr{C}(t + \Delta t)\) 上。由于在 \(t\) 到 \(t + \Delta t\) 之间，以 \((x', p(t, x'))\) 为中心、半径为 \(c \Delta t\) 的圆盘被烧毁，因此 \((x, p(t + \Delta t, x)) \in \bigcup_{x'} C((x', p(t, x')), c \Delta t)\)，即以 \((x', p(t, x'))\) 为中心、半径为 \(c \Delta t\) 的圆的并集。在此讨论中，有限传播速度的性质是根本的：时间 \(t + \Delta t\) 时横坐标为 \(x\) 的前沿位置仅取决于时间 \(t\) 时横坐标 \(x' \in [x - c \Delta t, x + c \Delta t]\) 的前沿状态（见图 3.50）。横坐标 \(x'\) 距离 \(x\) 超过 \(c \Delta t\) 的点不能影响时间 \(t + \Delta t\) 时 \(x\) 处的前沿。因此我们有 \((x, p(t + \Delta t, x)) \in \bigcup_{|x - x'| \le c \Delta t} C((x', p(t, x')), c \Delta t)\)；此外，由于前沿沿纵坐标增加的方向传播，我们有

\(p(t + \Delta t, x) \ge p(t, x') \quad \text{for all } |x - x'| \le c \Delta t.\)





![](img/37e215dcb7e89ca3a6f4fef860ad1174_393_0.png)

**图 3.50.** 火焰前沿的演化

因此，关系 [3.56] 中涉及的量现在表现为两个正量之平方的差。我们由此从 [3.56] 推断，还有

```
\sup_{|x-x'|\le c\Delta t} \left\{ \sqrt{c^2 \Delta t^2 - |x-x'|^2} - (p(t+\Delta t, x) - p(t, x')) \right\} = 0 .
= \sup_{|x-x'|\le c\Delta t} \left\{ \sqrt{c^2 \Delta t^2 - |x-x'|^2} + p(t, x') \right\} - p(t+\Delta t, x) .
```

换句话说，对于所有 \(x \in \mathbb{R}\)，我们有

```
p(t+\Delta t, x) = \sup_{|x-x'|\le c\Delta t} \left\{ p(t, x') + \sqrt{c^2 \Delta t^2 - |x-x'|^2} \right\} .
```

由此可得

```
\frac{p(t+\Delta t, x) - p(t, x)}{\Delta t} = \sup_{|x-x'|/\Delta t \le c} \left\{ \frac{p(t, x') - p(t, x)}{\Delta t} + \sqrt{c^2 - \frac{|x-x'|^2}{\Delta t^2}} \right\}
= \sup_{|\xi|\le c} \left\{ \frac{p(t, x+\xi\Delta t) - p(t, x)}{\Delta t} + \sqrt{c^2 - \xi^2} \right\} .
```

假设 $p$ 是足够正则的函数，并令 $\Delta t$ 趋向于 0，我们由此得到

```
$$
\frac{\partial}{\partial t} p(t,x) = \sup_{|\xi| \le c} \left\{ \frac{\partial}{\partial x} p(t,x) + \sqrt{c^2 - \xi^2} \right\}.
$$
```

为了得到更显式的表达式，我们引入函数

```
$$
F_h(\xi) = \xi h + \sqrt{c^2 - \xi^2}.
$$
```

我们注意到 $F'_h(\xi) = h - \frac{\xi}{\sqrt{c^2-\xi^2}}$ 在 $\xi$ 取以下值时消失

```
$$
\xi_{\text{opt}} = \frac{ch}{\sqrt{1+h^2}}, \quad [3.57]
$$
```

而 $F''_h(\xi) = -\frac{1}{\sqrt{c^2-\xi^2}} - \frac{c^2}{(c^2-\xi^2)^{3/2}} < 0$。公式 [3.57] 因此确定了，对于固定的 $h$，函数 $F_h$ 的最大值：

```
$$
\sup_\xi F_h(\xi) = F_h(\xi_{\text{opt}}) = \frac{ch^2}{\sqrt{1+h^2}} + \sqrt{c^2 - \frac{c^2 h^2}{1+h^2}} = c\sqrt{1+h^2}.
$$
```

我们由此推断，$(t,x) \mapsto p(t,x)$ 满足偏微分方程

```
$$
\frac{\partial}{\partial t} p + f\left( \frac{\partial}{\partial x} p \right) = 0, \quad f(s) = -c\sqrt{1+s^2}. \quad [3.58]
$$
```

因此，我们设

```
$$
u = \frac{\partial}{\partial x} p
$$
```

它从而满足守恒定律

```
$$
\frac{\partial}{\partial t} u + \frac{\partial}{\partial x} f(u) = 0. \quad [3.59]
$$
```

通量 $u \mapsto f(u)$ 由优化问题的解确定，该问题在于，对于固定的 $u$，最大化 $\xi \mapsto u\xi + \sqrt{c^2 - \xi^2}$，$f$ 因此对应于函数 $\xi \mapsto \sqrt{c^2 - \xi^2}$ 的勒让德变换。我们现在可以采取两种视角：要么直接关注汉密尔顿-雅可比方程 [3.58]，要么关注 [3.59] 并通过空间积分重构 $p(t,x)$。

在考虑这些方程的数值近似之前，我们可以回顾一下从方程 [3.45] 出发的一般论证；在这里，我们得到

\(u(t, x) = u_{\text{init}}(X(0; t, x)), \quad X(t; 0, x) = x + tf'(u_{\text{init}}(x)).\)

求得 \(X(0; t, x)\) 相当于在固定 \(t\) 下取函数 \(x \mapsto \phi_t(x) = x + tf'(u_{\text{init}}(x))\) 的逆函数。这里，[3.58] 中定义的函数 \(f\) 是凹函数；因此，当初始数据 \(u_{\text{init}}\) 递减时，函数 \(\varphi_t\) 对所有 \(t > 0\) 都递增，我们可以将 \(x\) 表示为 \(X\) 的函数。当 \(u_{\text{init}}\) 递增时情况不再如此，这表现为在有限时间内出现奇点，如图 3.51 所示。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_395_0.png)

**图 3.51.** _方程_ [3.59] _中奇点的形成_

第一个数值策略直接遵循指导方程制定的原理。确实，我们可以将 \((t, x)\) 中的解表示为形式

\(p(t, x) = \sup_{|\xi| \le c} \{ p_{\text{init}}(x + \xi t) + \sqrt{c^2 t^2 - \xi^2 t^2} \}.\) [3.60]

通过用恒定步长 \(\Delta x > 0\) 对研究域 \([0, L]\) 进行离散化，我们定义函数

\(p_j(t) = \sup_{|k-j| \le ct/\Delta x} \{ p_{\text{init}}(k \Delta x) + \sqrt{c^2 t^2 - (k-j)^2 \Delta x^2} \},\) [3.61]

对于 t > 0 和 j \in \{1, ..., J\}，其中 J 是 L/\Delta x 的向下取整函数。函数 p_j(t) 用于近似解在横坐标 x_j = j\Delta x 处的精确值 p(t, x_j)。我们注意到，该关系直接给出了任意时间 t > 0 的近似解，并不基于迭代过程。实际困难在于，该定义涉及，对于 [0, T] 中给定的时间 t，位于研究域之外的点 x_k（并且随着 t 的增加，还需要更多 [0, L] 之外的点）。因此，我们必须使用定义在足够大的区间（包含 [0, L]）上的 p_{init} 数据。图 3.53 显示了该方法得到的前沿演化，其中 L = 12，c = 2，\Delta x = 0.02 以及初始数据

```
p_{init}(x) = 1_{[1.8, 6.6]}(x)(2.4 - |x - 4.2|) + 1_{[6.6, 9]}(x)(0.6 - b|x - 7.8|), \quad [3.62]
```

其中 b = 0.5，且 1_A 表示集合 A 的特征函数。该函数以常数方式在域 [0, L] 之外进行扩展。

第二种方法是求解守恒定律 [3.59]，对于该定律我们有之前研究过的格式。例如，我们可以为 [3.59] 实施 Lax-Friedrichs 格式

```
u_j^{n+1} - u_j^n = -\frac{\Delta t}{2\Delta x}(f(u_{j+1}^n) - f(u_{j-1}^n)) + \frac{u_{j+1}^n - 2u_j^n + u_{j-1}^n}{2}.
```

未知值对应于索引 j \in \{1, ..., J\}，其中 J = L/\Delta x。该格式涉及补充值，我们通过设定来固定它们

```
u_0 = u_1 \quad \text{and} \quad u_{J+1} = u_J.
```

作为初始数据，我们取^5

```
u_{init}(x) = 1_{[1.8, 4.2]}(x) + b1_{[6.6, 7.8]}(x) - 1_{[4.2, 6.6]}(x) - b1_{[7.8, 9]}(x), \quad [3.63]
```

其中 b = 0.5。当然，[3.63] 只不过是图 3.52 所示函数 p_{init} 的导数（参见图 3.52）。图 3.54 显示了该格式得到的守恒定律 [3.59] 的解 u 的演化。图 3.55 给出了与这些数据对应的满足 \partial_t p = -f(u) 的 p 的演化，也就是说，我们用公式 p_j^{n+1} = p_j^n - \Delta t(f(u_j^{n+1})) 从 u^{n+1} 确定 p^{n+1}，其中 p_j^0 = \Delta x \sum_{k=1}^j u_k^0。这里，[3.58] 给出的通量函数 f 是凹函数。根据引理 3.5 的 Lax 准则，[3.59] 的可接受不连续点必须满足 u_- > u_+。这种不连续点的区别在图 3.54 和 3.52 中清晰可见：u 递减的初始不连续点被正则化，唯一持续存在的不连续点是 u 递增的地方。对于前沿，这一

5 这些数据是“精心选择的”：通过考虑其他初始状态，我们得到性质上相同的结果，但可能存在局限于某些点的数值异常。

特性体现在折角 V 被保留，而凸角 A 被正则化，如图 3.53 和 3.56 所示。我们在图 3.56 中也清楚地看到这些折角的移动。为了说明这种重要的行为差异，我们通过反转三角形的方向进行测试（参见图 3.57）。这些数据的演化如图 3.58 所示：外角被很好地正则化，而内角持续存在，产生一个清晰可见的奇点。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_397_0.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_397_1.png)

**图 3.52.** 燃烧问题的初始数据

![](img/37e215dcb7e89ca3a6f4fef860ad1174_397_2.png)

**图 3.53.** 图 3.52 数据的火焰前沿演化

第二种方法得到的 u 模拟，时间最长为 3.4

![](img/37e215dcb7e89ca3a6f4fef860ad1174_398_0.png)

**图 3.54.** 图 3.52 数据的非线性问题解 u 的演化

第二种方法得到的 p 模拟，时间最长为 3.4

![](img/37e215dcb7e89ca3a6f4fef860ad1174_398_1.png)

**图 3.55.** 图 3.52 数据的火焰前沿演化





![](img/37e215dcb7e89ca3a6f4fef860ad1174_399_0.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_399_1.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_400_0.png)

图 3.58. 图 3.57 数据的火焰前沿演化：不同时间 \(t = 0.5632, t = 0.6758, t = 0.7885, t = 0.9011, t = 1.0138\) 和 \(t = 1.1264\) 下的 \(\rho\) 和 \(u\) 剖面

### 3.4.2. 守恒律系统

#### 3.4.2.1. 气体动力学方程简介

稍早前我们看到，（标量）波方程可以解释为守恒律的线性系统。这一观点指导了基于迎风原理设计的数值格式；因此我们识别出了拉克斯-弗里德里希斯（Lax–Friedrichs）格式的矢量版本。我们现在将专注于一维空间中的非线性守恒律系统：

\(\partial_t u + \partial_x f(u) = 0\) [3.64]

其中 \(u : [0, T] \times \mathbb{R} \to \mathbb{R}^d\) 且 \(f : \mathbb{R}^d \to \mathbb{R}^d\)。更具体地说，我们专注于由流体力学动机的系统：

- 等熵欧拉方程。这是一个 \(d = 2\) 的系统，未知量为密度 \(\rho\) 和动量 \(J\)。有时设置 \(J = \rho v\) 很方便，从而定义了物质速度 \(v\)。该系统涉及压力定律 \(\rho \mapsto p(\rho)\)。为简化起见，我们常取 \(p(\rho) = \kappa \rho^\gamma\)（\(\kappa > 0\) 且 \(\gamma \ge 1\)），但工程师使用的关系具有现象学性质且复杂得多。（该系统以 [3.64] 的形式写出，其中

\(u = (\rho, J), \quad f(u) = (J, J^2/\rho + p(\rho)).\)

（完整）欧拉方程，此时 \(d = 3\)。未知量为密度 \(\rho\)、动量 \(J = \rho v\)（\(v\) 为物质速度）和总能量 \(\mathcal{E}\)。该系统由一个状态定律补充，该定律将压力定义为密度和内能 \(e\) 的函数；更具体地说，通过定义动能为 \(\rho \frac{v^2}{2}\)，我们将总能量分解为形式

\( \mathcal{E} = \rho \left( \frac{v^2}{2} + e \right) \)。

并且有 \( p = p(\rho, e) \)。例如，对于单原子气体（一维情形\(^6\)），我们设置 \(p = \rho \theta\)，其中 \(2e = \theta\)，\(\theta\) 为温度。

标量守恒律中显示的现象当然也适用于这些系统：规则数据在有限时间内导致具有不连续性的解是常见的。这些系统的理论远不如标量方程发展得成熟，尤其是在多维框架中。尽管如此，我们明白构建数值格式的挑战必须涵盖以下几点：

- 正确复现不连续性并传播它们；
- 保持某些 *先验* 估计，这些估计从物理角度通常至关重要（密度和内能的正性）；
- 消散连续问题规则解所保守的某些量。

尽管我们知道这些操作对不连续解是“禁止”的，但将系统写成如下非保守形式是有趣的：

\( \partial_t u + f'(u) \partial_x u = 0 \)

其中 \( f'(u) \) 表示系统的雅可比矩阵。由此，我们解释系统的某些结构性质。

- 对于等熵欧拉方程，保守量为 \(u = (\rho, J)\)，通量表示为 \(f(u) = (J, J^2/\rho + p(\rho))\)。因此我们得到

\( f'(u) = \begin{pmatrix} 0 & 1 \\ p'(\rho) - \frac{J^2}{\rho^2} & 2\frac{J}{\rho} \end{pmatrix} \)。

系统的特征值为 \(\lambda_{\pm} = \frac{J}{\rho} \pm \sqrt{p'(\rho)}\)。为了使被解释为声速的量 \(\sqrt{p'(\rho)}\) 为实数，必须假设压力 \(p\) 是密度的单调递增函数。

- 对于单原子气体，保守量为 \(u = (\rho, J, \mathscr{E})\)，通量表示为

\(f(u) = \left( J, \frac{J^2}{\rho} + p, (\mathscr{E} + p) \frac{J}{\rho} \right),\)

其中

\(\mathscr{E} = \rho \left( \frac{J^2}{2\rho^2} + \frac{\theta}{2} \right), \quad p = \rho \theta,\)

也就是说

\(f(u) = \left( J, 2\mathscr{E}, 3\mathscr{E} \frac{J}{\rho} - \frac{J^3}{\rho^2} \right).\)

我们因此得到

\(f'(u) = \begin{pmatrix} 0 & 1 & 0 \\ 0 & 0 & 2 \\ \frac{J}{\rho^2} \left( 2 \frac{J^2}{\rho} - 3\mathscr{E} \right) & \frac{3}{\rho} \left( \mathscr{E} - \frac{J^2}{\rho} \right) & 3 \frac{J}{\rho} \end{pmatrix}.\)

特征值为 \(v = \frac{J}{\rho}\) 和 \(v \pm c\)，声速为 \(c = \sqrt{3\theta}\)。

\(f'(u)\) 的特征值很重要：它们描述了系统的特征速度。特别是，在这些方程中，信息以有限速度传播，这些特征值确定了最快的传播速度，这对于设置数值参数很有用。

注释 3.7 – 在这些关系中，我们必须意识到 \(f'(u)\) 表示通量函数 \(f\) 对保守变量的导数（也可以写作 \(\nabla_u f(u)\)）。对于欧拉方程，我们因此对 \(\rho\) 和 \(J\)（等熵情况）或对 \(\rho, J\) 和 \(\mathscr{E}\) 对 \(f\) 的分量进行求导，而不是对辅助变量密度、物质速度或密度、物质速度和温度求导。这种区别很重要，以避免在有时用这些辅助量表示计算很方便时产生混淆。

注释 3.8 – 当然，具有恒定密度 \(\bar{\rho} > 0\) 和零物质速度 \(v\) 的状态构成等熵欧拉方程的一个特解。我们可以关注该特解的“小”扰动状态：\(\rho = \bar{\rho} + \tilde{\rho}\)，\(v = 0 + \tilde{v}\)。通过假设涨落 \(\tilde{\rho}, \tilde{v}\) 及其导数很小，我们得到以下线性系统：

```
\left( \begin{array}{cc} 1 & 0 \\ \bar{\rho} & 0 \end{array} \right) \partial_t \left( \begin{array}{c} \tilde{\rho} \\ \tilde{v} \end{array} \right) + \left( \begin{array}{cc} 0 & 0 \\ \bar{\rho} & p'(\bar{\rho}) \end{array} \right) \partial_x \left( \begin{array}{c} \tilde{\rho} \\ \tilde{v} \end{array} \right) = 0.
```

我们恢复了速度为 \(c = \sqrt{p'(\bar{\rho})}\) 的波方程。

#### 3.4.2.2. 欧拉方程的拉克斯-弗里德里希斯和鲁萨诺夫格式

鲁萨诺夫格式借助中心通量构建，我们用与系统最大特征速度成正比的数值耗散对其进行修正。因此我们设置

```
u_j^{n+1} = u_j^n - \frac{\Delta t}{\Delta x} (F^n_{j+1/2} - F^n_{j-1/2})
```

其中数值通量定义为

```
F^n_{j+1/2} = \mathbb{F}(u^n_{j+1}, u^n_j) = \frac{f(u^n_{j+1}) + f(u^n_j)}{2} - \frac{1}{2} \Lambda_{j+1/2} (u^n_{j+1} - u^n_j), \Lambda_{j+1/2} = \max \left( \text{Spectral Radius}(f'(u^n_{j+1})), \text{Spectral Radius}(f'(u^n_j)) \right).
```

我们为每次迭代固定时间步，以确保

```
\Delta t < \frac{\Delta x}{\max_j (\Lambda^n_{j+1/2})}.
```

我们对 \(\gamma = 2\) 的情况进行模拟：我们常以圣维南方程之名引用该系统。它用于描述浅水中的地表径流（“浅水系统”）：\(\rho\) 此时被解释为水深，\(v = J/\rho\) 是速度场。更具体地说，我们在此设置 \(p(\rho) = 9.81 \rho^2\)。计算域为区间 \([0, 5]\)。我们设置 \(\Delta x = 1/100\)。最终时间为 \(T = 0.4\)（在径流与边界相互作用之前）。初始数据对应于零速度场 \(v(0, x) = 0\) 和不连续水深 \(\rho(0, x) = 2 \times 1_{0 \le x \le 2} + 1.25_{2 \le x \le 5}\)。鲁萨诺夫格式得到的解如图 3.59 所示。我们区分三个状态，其中密度和速度恒定，通过图形右侧的水深和速度不连续性，或通过图形左侧的规则剖面相连。这些结构发展并传播，精确遵循模型的特征速度。





![](img/37e215dcb7e89ca3a6f4fef860ad1174_404_0.png)

图 3.59. 由 Rusanov 方案模拟的 Saint-Venant 系统。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

然后，我们仍使用 Rusanov 方案，模拟 [0, 1] 上单原子气体的欧拉方程。我们设置 \(\Delta x = 10^{-3}\) 和 \(\Delta t = 0.95 \Delta x\)。我们测试在 \(x = 1/2\) 处具有不连续性的不同初始数据，形式如下：

```
\(\rho_{\text{init}}(x) = \rho_g \mathbf{1}_{x \le 0.5} + \rho_d \mathbf{1}_{0.5 < x \le 1},\)
\(u_{\text{init}}(x) = u_g \mathbf{1}_{x \le 0.5} + u_d \mathbf{1}_{0.5 < x \le 1},\)
\(p_{\text{init}}(x) = p_g \mathbf{1}_{x \le 0.5} + p_d \mathbf{1}_{0.5 < x \le 1}.\)
```

因此我们有

```
\(U_{\text{init}}(x) = \left( \rho_{\text{init}}, p_{\text{init}} u_{\text{init}}, \frac{1}{2} (\rho_{\text{init}} u_{\text{init}}^2 + p_{\text{init}}) \right).\)
```

参数按如下方式固定：

| | \(\rho_g\) | \(\rho_d\) | \(u_g\) | \(u_d\) | \(p_g\) | \(p_d\) | \(T_{\text{final}}\) |
|---|---|---|---|---|---|---|---|
| 情况 1 | 1 | 0.125 | 0 | 0 | 1 | 0.1 | 0.2 |
| 情况 2 | 0.1709 | 0.125 | 0.1044 | 0 | 0.1689 | 0.05 | 0.2 |
| 情况 3 | 0.125 | 0.1709 | 0 | -0.1044 | 0.1689 | 0.2 | 0.05 |
| 情况 4 | 1 | 1 | -10 | 10 | 0.01 | 0.01 | 0.008 |

对于这些模拟，我们使用所谓的“墙”边界条件：计算域外（即空间索引 \(j=0\) 和 \(j=J+1\)）的未知值通过保持与网格相邻点相同的密度和压力，但反转速度方向来计算。

图 3.60 给出了情况 1 的结果。在这里，我们看到三个状态的形成，其中 \(\rho\)、\(pu\) 和 \(\mathcal{E}\) 为常数，由可能不连续的过渡阶段连接。图 3.61 对应同一情况，但离散步长大 5 倍：因此不连续性分辨率较差。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_405_0.png)

图 3.60. 欧拉方程模拟：情况 1 (\(\Delta x = 10^{-3}\))。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_405_1.png)

图 3.61. 欧拉方程模拟：情况 1 (\(\Delta x = 5 \times 10^{-3}\))。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_406_0.png)

图 3.62. 欧拉方程模拟：情况 2 (\(\Delta x = 10^{-3}\))。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

图 3.62 和 3.63 显示了情况 2 和 3 的解，我们只是通过改变速度符号交换了左右两侧的状态。我们观察到数值解确实保留了这种对称性，这在连续问题上可以得到验证。图 3.64 显示了情况 4 配置中真空的形成；特别是参见图 3.65 中的密度剖面。我们注意到过渡阶段中出现峰值。

### 3.4.3. 动能方案

我们将简要介绍一类方案，即所谓的 *动能* 方案，其中数值通量的公式受统计物理原理启发。有关这些技术的发展及各种应用的详细信息，请参考开创性文章 [COR 91, DES 86a, DES 86b, PER 92, PUL 80] 或综述 [PER 02]。这些动能方案的设计遵循一种方法，该方法允许从更微观性质的模型（特别是玻尔兹曼方程）中获得流体力学方程式，参见 [SAI 09]。其思想是将守恒定律 [3.43] 解释为源于 \(\varepsilon \to 0\) 的极限

```
\(\partial_t f_\varepsilon + a(v)\partial_x f_\varepsilon = \frac{1}{\varepsilon}Q(f_\varepsilon)\) [3.65]
```

在物理情况下，[3.65] 中的未知量 \(f_\varepsilon(t, x, v)\) 被解释为相空间中的密度：因此它不仅依赖于时间和空间变量，还依赖于一个辅助变量 \( v \in \mathbb{R} \)。该方程涉及一个“速度”函数 \( a : \mathbb{R} \to \mathbb{R} \)，我们将在 [3.43] 中看到它如何作为通量的函数定义。因此，希望获得固有的

- 一个简单的方案。特别是，[3.65] 中涉及导数的项是线性的；非线性现在包含在算子 \( Q \) 中，该算子在变量 \( v \) 中采用积分型算子的形式。引入额外变量 \( v \) 可以被视为换取这种简单性的代价。然而，我们将看到该变量的作用仅是虚构的，并且得到的方案可以在不出现该变量的情况下编写。

- 一个保留模型 [3.43] 关键属性（守恒、耗散等）的方案，这是相互作用算子 \( Q \) 细节中包含的基本物理属性的结果。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_407_0.png)

**图 3.63.** 欧拉方程模拟：情况 3 (\(\Delta x = 10^{-3}\))。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

#### 3.4.3.1. 标量守恒定律

我们关注以下模型，该模型在 [PER 91] 中引入，

```
\( Q(f) = \chi_u - f, \quad u(t, x) = \int f(t, x, v) \, dv \) [3.66]
```

其中

$$ \chi_u(v) = \begin{cases} +1 & \text{if } 0 < v < u, \\ -1 & \text{if } u < v < 0, \\ 0 & \text{otherwise.} \end{cases} $$

![](img/37e215dcb7e89ca3a6f4fef860ad1174_408_0.png)

**图 3.64.** 欧拉方程模拟：情况 4 ($\Delta x = 10^{-3}$)。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

我们注意到

$$ \int \chi_{u(t,x)} \, dv = \int \mathbf{1}_{0 < v < u(t,x)} \, dv - \int \mathbf{1}_{u(t,x) < v < 0} \, dv = u(t,x) = \int f(t,x,v) \, dv. $$

由此我们推导出以下守恒定律，与 [3.65]–[3.67] 相关联

$$ \partial_t \int f(t,x,v) \, dv + \partial_x \int a(v) f(t,x,v) \, dv = 0. $$

确实，该关系通过对变量 $v$ 对 [3.65] 简单积分得到。当 $\varepsilon \ll 1$ 时，我们期望 $Q(f_\varepsilon)$ 趋向于 0，即在当前情况下，

$f_\epsilon(t, x, v)$ 类似于 $\chi_{u_+(t,x)}(v)$，其中 $u_\epsilon(t, x) = \int f_\epsilon(t, x, v) \, dv = \int \chi_{u_+(t,x)}(v) \, dv$。具体地，我们可以写

```
\partial_t \int f_\epsilon(t, x, v) \, dv + \partial_x \int a(v) f_\epsilon(t, x, v) \, dv = 0
= \partial_t \int \chi_{u_+(t,x)}(v) \, dv + \partial_x \int a(v) \chi_{u_+(t,x)}(v) \, dv
+ \partial_x \int a(v) (f_\epsilon(t, x, v) - \chi_{u_+(t,x)}(v)) \, dv
```

其中最后一项实际上是

```
-\epsilon \partial_x \int a(v) (\partial_t + v(\partial_x \partial_v) f_\epsilon(t, x, v) \, dv.
```

![](img/37e215dcb7e89ca3a6f4fef860ad1174_409_0.png)

图 3.65. 欧拉方程模拟：情况 4，密度图 ($\Delta x = 10^{-4}$)

显然，仍有必要建立先验估计，以证明该项确实在适当意义下是 $\epsilon$ 阶。因此，当 $\epsilon \to 0$ 时，只要 $f_\epsilon(t, x, v) \to \chi_{u(t,x)}(v)$，我们就得到

```
\partial_t \int \chi_{u(t,x)}(v) \, dv + \partial_x \int a(v) \chi_{u(t,x)}(v) \, dv = \partial_t u + \partial_x A(u) = 0
```

其中

$A'(u) = a(u)$.

此外，该模型诱导出一个源于以下事实的耗散属性。

引理 3.9.- 设 \( v \mapsto f(v) \) 为一个函数，满足 \( -1 \le f(v) \le 1 \) 且 \( \text{sgn}(v)f(v) \ge 0 \)。设 \( H \) 为单调递增函数。则有 \( \int (M[\rho_f] - f) H \, \mathrm{d}v \le 0 \)。

证明.- 我们利用守恒性质 \( \int (\chi_{u} - f) \, \mathrm{d}v \)，其中 \( u = \int f \, \mathrm{d}v \) 来写出

$$
I = \int (\chi_{u}(v) - f(v)) (H(v) - H(u)) \, \mathrm{d}v \\
= \int_0^{[u+]} \underbrace{(1 - f(v))}_{\ge 0} \underbrace{(H(v) - H(u))}_{\le 0} \, \mathrm{d}v + \int_{[u+]}^{+\infty} \underbrace{(-f(v))}_{\le 0} \underbrace{(H(v) - H(u))}_{\ge 0} \, \mathrm{d}v \\
+ \int_{[u-]}^0 \underbrace{(-1 - f(v))}_{\le 0} \underbrace{(H(v) - H(u))}_{\ge 0} \, \mathrm{d}v + \int_{-\infty}^{[u-]} \underbrace{(-f(v))}_{\ge 0} \underbrace{(H(v) - H(u))}_{\le 0} \, \mathrm{d}v \\
\le 0.
$$

我们可以证明，如果 [3.66] 的初始数据 \( f_0 \) 在 -1 和 +1 之间且与 \( \xi \) 符号相同，则该性质随时间传播。因此，引理 3.9 意味着，对于所有凸函数 \( \eta \)，我们有

\(\partial_t \int \eta'(\xi) f_\xi \, \mathrm{d}\xi + \partial_x \int a(v) \eta''(\xi) f_\xi \, \mathrm{d}v \le 0\).

通过再次允许 \( f_\varepsilon \) 向 \( \chi_u \) 收敛，这导致了熵不等式

\(\partial_t \eta(u) + \partial_x q(u) \le 0\)

与 \( q'(u) = \eta'(u) a(u) \).

B. Perthame 和 E. Tadmor [PER 91] 建立的微观模型与宏观模型之间的这种联系，允许为守恒定律 \( \partial_t u + \partial_x A(u) = 0 \) 设计数值方案。原理在于对 [3.65] 进行时间分割近似：已知时间 \( n \Delta t \) 处 \( f \) 的近似值：



- 我们首先求解自由输运方程

```
\partial_t f + a(v)\partial_x f = 0
```

在时间区间 \([n\Delta t, (n+1)\Delta t]\) 上。为此，我们可以使用简单的迎风格式。由此，我们得到在时间和空间上完全离散的版本

```
f_j^*(v) = f_j^n(v) - \frac{\Delta t}{\Delta x}(a_+(v)(f_j^n - f_{j-1}^n)(v) + a_-(v)(f_{j+1}^n - f_j^n)(v))
```

其中我们写

```
a_\pm(v) = \frac{a(v) \pm |a(v)|}{2}
```

- 我们求解刚性方程

```
\partial_t f = \frac{1}{\varepsilon}(\chi_u(v) - f)
```

以 \(f^*\) 为初始数据。关键点在于，在此阶段宏观量 \(u(t,x)\) 不会被修改，因为对 \(v\) 积分得到

```
\partial_t \int f \, dv = \partial_t u = \frac{1}{\varepsilon} \int (\chi_u(v) - f) \, dv = 0.
```

因此，\(u\) 保持不变，由 \(u^*\) 给出。由此我们得到

```
f_j^{n+1}(v) = f_j^*(v)e^{-\Delta t/\varepsilon} + \chi_{u^*}(v)(1 - e^{-\Delta t/\varepsilon}),
```

其中 \(u_j^{n+1} = \int f_j^{n+1} \, dv = u_j^*\)。

当 \(\varepsilon \to 0\) 时，第二阶段退化为一个简单的投影

```
f_j^{n+1}(v) = \chi_{u^*}(v).
```

我们通过对变量 \(v\) 积分，从而得到守恒定律的数值格式（\(v\) 因此只是一个不进入最终格式的人工手段）：

```
u_j^{n+1} = \int f_j^*(v) \, dv
= \int \left( \chi_{u_j^*(v)} - \frac{\Delta t}{\Delta x} (a_+(v)(\chi_{u_j^*} - \chi_{u_{j-1}^*})(v) + a_-(v)(\chi_{u_{j+1}^*} - \chi_{u_j^*})(v)) \right) dv
= u_j^n - \frac{\Delta t}{\Delta x} (F_{j+1/2}^n - F_{j-1/2}^n)
```

其中数值通量定义为

```
$$F^n_{j+1/2} = \mathbb{F}(u^n_{j+1}, u^n_j) = \int (a_-(v)\chi_{u^n_{j+1}}(v) + a_+(v)\chi_{u^n_j}(v)) \, dv.$$
```

由此得到的格式确实是通量一致的（在定义 3.6 的意义上），因为

```
$$\mathbb{F}(u, u) = \int a(v)\chi_u(v) \, dv = A(u),$$
```

利用 $a_+(v) + a_-(v) = a(v)$ 这一事实。该公式定义了一个单调格式，因为

```
$$\mathbb{F}(u_1, u_2) = A_-(u_1) + A_+(u_2), \quad A^\pm(z) = [a(z)]_\pm$$
```

在第一个变量上单调递减，在第二个变量上单调递增。实际上，我们由此恢复了 Enquist-Osher 格式。

### 提议 3.9.- 在步长为 $\Delta x$ 的均匀网格上，我们假设稳定性条件

```
$$\sup |a(v)| \le \frac{\Delta t}{\Delta x}$$
```

得到满足。由此动能格式具有以下性质

- i) 最大原理：$\min_j u^0_j \le u^n_j \le \max u^0_j$.
- ii) 质量守恒：$\sum_j u^n_j = \sum_j u^0_j$.
- iii) 稳定性：对于所有凸函数 $\eta$，我们有
  $$
  \sum_j \eta(u^n_j) \le \sum_j \eta(u^0_j),
  $$

证明.- 通过回到格式的输运阶段，我们有

```
$$f^*_j(v) = f^n_j \left(1 - \frac{\Delta t}{\Delta x}|a(v)|\right) + \frac{\Delta t}{\Delta x} a_+(v) f^n_{j-1} - \frac{\Delta t}{\Delta x} a_-(v) f^n_{j+1}$$ [3.68]
```

其中 $f^n_j(v) = \chi_{u^n_j}(v)$。如果 $v \ge 0$ 且 $v \ge \sup\{u^n_j, u^n_{j-1}, u^n_{j+1}\}$，则该公式中出现的所有函数 $\chi$ 都消失：$f^n_j = f^n_{j-1} = f^n_{j+1} = 0$，因此 $f^*_j = 0$。当 $v \le 0$ 且 $v \le \inf\{u^n_j, u^n_{j-1}, u^n_{j+1}\}$ 时，结论相同。当 $v \ge 0$，$u^n_j, u^n_{j-1}, u^n_{j+1} \ge 0$ 且 $v \le \sup\{u^n_j, u^n_{j-1}, u^n_{j+1}\}$ 时，则 $f_j^n = f_{j-1}^n = f_{j+1}^n = 1$，因此 $f_j^* = 1 - \frac{\Delta t}{\Delta x} |a(v)| + \frac{\Delta t}{\Delta x} (a_+(v) - a_-(v)) = 1$。当 $v \le 0$，$u_j^n - u_{j-1}^n \le 0$ 且 $v \ge \inf\{u_j^n, u_{j-1}^n, u_{j+1}^n\}$ 时，采用同样的方法，得到 $f_j^* = -1$。在所有其他情况下，$f_j^*$ 表现为函数 $\chi_{u_j^n}$、$\chi_{u_{j-1}^n}$ 和 $\chi_{u_{j+1}^n}$ 的凸组合，这是稳定性条件的结果。最大原理通过对变量 $v$ 积分得出。iii) 中所述的稳定性是引理 3.9 的结果。事实上，一方面，我们有

\(\int \eta'(v) f_j^{n+1}(v) dv = \int \eta'(v) \chi_{u_j^{n+1}}(v) dv = \eta(u_j^{n+1})\)

另一方面，根据引理 3.9

\(\eta(u_j^{n+1}) = \eta(u_j^n) = \int \eta'(v) \chi_{u_j^n}(v) dv \le \int \eta'(v) f_j^n(v) dv,\)

因为 $f_j^n(v) \in [-1, +1]$ 带有 $v$ 的符号且 $\int f_j^n(v) dv = u_j^n$。我们通过回到表达式 (3.68) 并对 $j$ 求和来得出结论。

#### 3.4.3.2. 欧拉方程的动能格式：单原子情况

欧拉方程写为

\(\partial_t \begin{pmatrix} \rho \\ \rho u \\ \rho E \end{pmatrix} + \partial_x \begin{pmatrix} \rho u \\ \rho u^2 + p \\ (\rho E + p)u \end{pmatrix} = 0\)

其中，在单原子情况下，压强 $p$ 和能量 $E$ 由以下关系定义：

$p = \rho \theta, \quad E = \frac{u^2}{2} + e, \quad e = \frac{\rho \theta}{2} = \frac{p}{2}.$

这个系统至少从形式上可以看作是以下 BGK 方程在 $\epsilon \to 0$ 极限下的对应（这些渐近体系的数学分析见 [SAI 09]）：

\(\partial_t f_\epsilon + v \partial_x f_\epsilon = \frac{1}{\epsilon} (M[f_\epsilon] - f_\epsilon),\)

其中 $M[f_\epsilon]$ 是麦克斯韦态

$M[f_\epsilon](v) = \frac{\rho_\epsilon}{\sqrt{2\pi \theta_\epsilon}} \exp \left( - \frac{|v - u_\epsilon|^2}{2\theta_\epsilon} \right)$

通过以下关系与 \( f_\varepsilon \) 相关联

\[ \int \begin{pmatrix} 1 \\ v \\ v^2 \end{pmatrix} M[f_\varepsilon](v) \, dv = \left( \begin{matrix} \rho_\varepsilon \\ \rho_\varepsilon u_\varepsilon \\ \rho_\varepsilon u_\varepsilon^2 + \rho_\varepsilon \theta_\varepsilon \end{matrix} \right) = \int \begin{pmatrix} 1 \\ v \\ v^2 \end{pmatrix} f_\varepsilon(v) \, dv. \]

实际上，首先模型强加守恒性质

\[ \partial_t \int \begin{pmatrix} 1 \\ v \\ v^2 \end{pmatrix} f_\varepsilon(v) \, dv + \partial_x \int v \begin{pmatrix} 1 \\ v \\ v^2 \end{pmatrix} f_\varepsilon(v) \, dv = 0 \]

其次，当 \(\varepsilon \to 0\) 时，我们期望 \( f_\varepsilon \) 松弛到这样的麦克斯韦态 \( M \)。通过在这些关系中用 \( M(v) = \sqrt{\frac{\rho}{2\pi\theta}} \exp \left( - \frac{|v-u|^2}{2\theta} \right) \) 替换 \( f_\varepsilon \)，我们确实得到了欧拉系统。

我们再次写出一个分步格式：

- 输运阶段，其中我们求解 \( (\partial_t + v\partial_x)f = 0 \)。通过使用迎风通量，我们得到

\[ f_J^{n+1}(v) = f_J^n(v) - \frac{\Delta t}{\Delta x} \left( v_+ (f_J^n - f_{J-1}^n) + v_- (f_{J+1}^n - f_J^n) \right). \]

- 投影阶段，其中我们求解刚性方程 \( \partial_t f = \frac{1}{\varepsilon} (M[f] - f) \)，数据为 \( f^* \)。在此阶段，宏观量 \(\rho, u, \theta\) 不被修改，因为

\[ \partial_t \int \begin{pmatrix} 1 \\ v \\ v^2 \end{pmatrix} f(v) \, dv = 0. \]

因此我们有

\[ \int \begin{pmatrix} 1 \\ v \\ v^2 \end{pmatrix} f(v) \, dv = \int \begin{pmatrix} 1 \\ v \\ v^2 \end{pmatrix} f(v) \, dv \]

且 \( M[f] = M[f^*]\)。由此我们得到

\[ f_J^{n+1}(v) = f_J^n(v) e^{-\Delta t/\varepsilon} + M[f_J^n](v) (1 - e^{-\Delta t/\varepsilon}). \]

当 \(\varepsilon \to 0\) 时，第二阶段归约为对麦克斯韦态的投影

\[ f_J^{n+1}(v) = M[f_J^n](v). \]

我们由此得到欧拉方程的以下格式：通过写

$M_j^n(v) = \frac{\rho_j^n}{\sqrt{2\pi\theta_j^n}} \exp \left( - \frac{|v - u_j^n|^2}{2\theta_j^n} \right)$

我们得到

$\begin{pmatrix} \rho_j^{n+1} \\ \rho_j^{n+1}u_j^{n+1} \\ \rho_j^{n+1}E_j^{n+1} \end{pmatrix} = \int \begin{pmatrix} 1 \\ v \\ v^2 \end{pmatrix} M_j^{n+1}(v) \, dv = \begin{pmatrix} \rho_j^n \\ \rho_j^n u_j^n \\ \rho_j^n E_j^n \end{pmatrix} \\ -\frac{\Delta t}{\Delta x} \int \begin{pmatrix} 1 \\ v \\ v^2 \end{pmatrix} (v_+(M_j^n - M_{j-1}^n)(v) + v_-(M_{j+1}^n - M_j^n)(v)) \, dv.$

我们可以将其改写为涉及数值通量的形式。我们设

$\mathscr{U}_j^n = \begin{pmatrix} \rho_j^n \\ \rho_j^n u_j^n \\ \rho_j^n E_j^n \end{pmatrix}$

我们有

$\mathscr{U}_j^{n+1} = \mathscr{U}_j^n - \frac{\Delta t}{\Delta x} (F_{j+1/2}^n - F_{j-1/2}^n)$

其中

$F_{j+1/2}^n = \int_{-\infty}^0 v \begin{pmatrix} 1 \\ v \\ v^2 \end{pmatrix} M_{j+1}^n \, dv + \int_0^{+\infty} v \begin{pmatrix} 1 \\ v \\ v^2 \end{pmatrix} M_j^n \, dv = \mathbb{F}(\mathscr{U}_j^n, \mathscr{U}_j^n).$

该格式是一致的，因为

$\mathbb{F}(\mathscr{U}, \mathscr{U}) = \int v \begin{pmatrix} 1 \\ v \\ v^2 \end{pmatrix} \frac{\rho}{\sqrt{2\pi\theta}} e^{-|v-u|^2/(2\theta)} \, dv = \begin{pmatrix} \rho u \\ \rho u^2 + p \\ \rho u^3 + 3p\rho \end{pmatrix}.$

之前的构造似乎相当自然，BGK 方程和麦克斯韦平衡态具有物理基础，源于用统计物理术语描述气体（见 [SAI09]）。然而，从数值角度来看，使用不同的平衡态可能有益，这能使格式具有更好的性质。特别是，在变量 $v$ 中具有紧支撑的状态提供某些优势。我们设

$\mathscr{M}(\rho, u, \theta)(v) = \frac{\rho}{2\sqrt{3\theta}} \mathbf{1}_{|v-u| \le \sqrt{3\theta}}.$





我们又有

\[
\int \left( \begin{array}{c} 1 \\ v \\ v^2 \end{array} \right) \mathcal{M}[\rho, u, \theta](v) \, dv = \left( \begin{array}{c} \rho \\ \rho u \\ \rho u^2 + 3\rho\theta \end{array} \right)
\]

我们因此通过用此函数 \(\mathcal{M}(\rho, u, \theta)(v)\) 替换麦克斯韦状态来简单地写出数值格式；换句话说，数值通量现在由以下给出

\[
\begin{aligned}
F^n_{j+1/2} &= \int_{-\infty}^0 v \left( \begin{array}{c} 1 \\ v \\ v^2 \end{array} \right) \mathscr{M}_{j+1}^n \, dv + \int_0^{+\infty} v \left( \begin{array}{c} 1 \\ v \\ v^2 \end{array} \right) \mathscr{M}_j^n \, dv, \\
\mathscr{M}_j^n(v) &= \mathscr{M}[\rho_j^n, u_j^n, \theta_j^n](v).
\end{aligned}
\]

[3.69]

## 定理 3.14. – 我们假设

\[
\sup_j \left( |u_j^n| + \sqrt{3\theta_j^n} \right) \le \frac{\Delta x}{\Delta t}.
\]

因此，由通量 [3.69] 定义的格式满足

\[
\rho_j^{n+1} \ge 0, \quad \theta_j^{n+1} \ge 0.
\]

### 证明. – 我们又有

\[
f_j^n(v) = f_j^n \left( 1 - \frac{\Delta t}{\Delta x} |a(v)| \right) + \frac{\Delta t}{\Delta x} a_+(v) f_{j-1}^n - \frac{\Delta t}{\Delta x} a_-(v) f_{j+1}^n
\]

其中 \(f_j^*(v) = \mathscr{M}_j^n(v)\)。特别是，当 \(|v| \ge \sup_j (|u_j^n| + \sqrt{3\theta_j^n})\) 时，右边的项会抵消。在其他情况下，稳定性条件保证 \(f_j^n(v)\) 是量 \(f_{j+1}^n, f_{j-1}^n, f_j^n \ge 0\) 的凸组合。因此，\(f_j^n(v) \ge 0\) 在 \([|v| \le \sup_j (|u_j^n| + \sqrt{3\theta_j^n})]\) 上有支撑。作为结果，我们得到 \(\rho_j^{n+1} = \int f_j^n(v) dv \ge 0\)。此外，对于总能量，我们有

\[
\begin{aligned}
(\rho E_j^n)^{n+1} &= \int \frac{v^2}{2} f_j^n(v) \, dv \\
&= \frac{1}{2} \int \left( (v - u_j^{n+1})^2 + |u_j^{n+1}|^2 + 2(v - u_j^{n+1}) u_j^{n+1} \right) f_j^n(v) \, dv \\
&\ge \frac{1}{2} \int \left( |u_j^{n+1}|^2 + 2(v - u_j^{n+1}) u_j^{n+1} \right) f_j^n(v) \, dv \quad \text{因为 } f_j^n(v) \ge 0 \\
&\ge \frac{1}{2} \int \left( - |u_j^{n+1}|^2 + 2 u_j^{n+1} v \right) f_j^*(v) \, dv \\
&\ge \frac{1}{2} \left( - |u_j^{n+1}|^2 \int f_j^*(v) \, dv + 2 u_j^{n+1} \int v f_j^*(v) \, dv \right) = \frac{\rho^{n+1} |u_j^{n+1}|^2}{2} \ge 0.
\end{aligned}
\]

最后，由于 \(E = u^2/2 + 3\theta/2\)，我们推断出 \(\theta \ge 0\)。\(\square\)

我们进行与第 3.4.2.2 节相同的模拟，使用相同的数值参数。图 3.66 复现了情况 1 的结果（与图 3.60 对比）。图 3.67 显示了物质速度和压力；我们因此观察到，如果保守量在径流中间显示奇异性，这些辅助量在那里是连续的。（我们说那里有一个接触不连续。）在图 3.68 中，我们显示了熵

\[
S(t, x) = \frac{1}{\rho^3(t, x)} \left( \mathscr{E}(t, x) - \frac{1}{2} \frac{J^2(t, x)}{\rho(t, x)} \right).
\]

对于正则解，该量仅以速度 \(v(t, x) = \frac{J}{\rho}(t, x)\) 传输，但在冲击点显示不连续性。

对于情况 4，由图 3.69 描述，计算域中间真空区的形成被很好地捕捉，连接点处没有过度振荡。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_417_0.png)

**图 3.66.** 欧拉方程的模拟：情况 1 (\(\Delta x = 10^{-3}$)。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_418_0.png)

**图 3.67.** 欧拉方程的模拟：情况 1，速度和压力图 (\(\Delta x = 10^{-3}$)。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_418_1.png)

**图 3.68.** 欧拉方程的模拟：情况 4，熵图 (\(\Delta x = 10^{-3}$)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_419_0.png)

**图 3.69.** 欧拉方程的模拟：情况 4 (\(\Delta x = 10^{-3}$)。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_419_1.png)

**图 3.70.** 欧拉方程的模拟：情况 4，密度图 (\(\Delta x = 10^{-4}$)

# 附录

## 附录 1

### 求解线性系统

### A1.1. 矩阵的条件数

定义 A1.1.– 我们考虑配备范数 \(|\cdot|\) 的 \(\mathbb{R}^N\)。我们用 \(\|\cdot\|\) 表示从属范数：对于 \(A \in \mathbb{M}_N\)，我们有

\[
\|A\| = \sup \{ |Ax|, x \in \mathbb{S}^{N-1} \} = \sup \left\{ \frac{|Ax|}{|x|}, x \neq 0 \right\}.
\]

可逆矩阵 \(A \in \mathbb{M}_N\) 相对于范数 \(|\cdot|\) 的条件数是我们给量

\[
\text{cond}(A) = \|A\| \|A^{-1}\|.
\]

所取的名称。

这个值很有意思，因为它衡量了数据中的错误如何影响线性系统的解。以下陈述对此进行了形式化。

引理 A1.1.– 设 \(A \in \mathbb{M}_N\) 为可逆矩阵。我们有 \(\text{cond}(A) \ge 1\)。设 \(x, b \in \mathbb{R}^N\) 满足 \(Ax = b\)。设 \(\delta x, \delta b \in \mathbb{R}^N\) 使得 \(A(x + \delta x) = b + \delta b\)。因此，我们有

\[
\frac{|\delta x|}{|x|} \le \text{cond}(A) \frac{|\delta b|}{|b|}
\]

证明.– 首先我们注意到 \(1 = \|I\| = \|AA^{-1}\| \le \|A\|\|A^{-1}\| = \text{cond}(A)\)。然后，由于线性性质，我们有 \(\delta b = A\delta x\)，即 \(\delta x = A^{-1}\delta b\)，从属范数的定义因此导致 \(|\delta x| = |A^{-1}\delta b| \le \|A^{-1}\||\delta b|\)。此外，我们还有 \(|b| = |Ax| \le \|A\||x|\)。通过结合这两个关系，我们得出结论

在这个陈述中，\(\delta b\) 被解释为不确定性，即数据 \(b\) 中的错误。我们评估由矩阵 \(A\) 定义的线性系统解中产生的相对误差 \(\frac{|\delta x|}{|x|}\)。由于 \(\text{cond}(A) \ge 1\)，这些错误总是可以被放大。因此，“良好条件”矩阵的条件数接近 1（但不幸的是大于 1）。在 [LAS 04] 中提出的以下示例尤其引人注目

A =

| 10 | 7 | 8 | 7 |
|---|---|---|---|
| 7 | 5 | 6 | 5 |
| 8 | 6 | 10 | 9 |
| 7 | 5 | 9 | 10 |

对于 \(b = (32, 23, 33, 31)\)，我们得到 \(x = (1, 1, 1, 1)\)。对于 \(\delta b = (0.01, -0.01, 0.01, -0.01)\)，我们得到 \(\delta x = (0.82, -1.36, 0.35, -0.21)\)。在这种情况下，\(|\delta b|/|b| \simeq 3.10^{-3}\)，但 \(|\delta x|/|x| \simeq 0.8\)：数据中的相对误差被乘以 2400。可以对矩阵 \(A\) 本身的系数扰动做出相同性质的陈述。确实，如果我们一方面有 \(Ax = b\)，另一方面有 \((A + \delta A)(x + \delta x) = b\)，那么 \(\delta A(x + \delta x) = -A\delta x\)，即 \(\delta x = -A^{-1}\delta A(x + \delta x)\)。这立即得出

\[
\frac{|\delta x|}{|x + \delta x|} \le \text{cond}(A) \frac{\|\delta A\|}{\|A\|}.
\]

因此，对数据的不良评估，有时甚至是问题的结构，都有重要的实际后果。存在称为“预条件化”的数值技术，用于改善矩阵的条件数。理解困难的一种方法是将其解释为谱分布的术语。

定理 A.1.1.- 可逆矩阵 \(A\) 相对于欧几里得范数的条件数由 \(A\) 的极端奇异值之比给出

\[
\text{cond}(A) = \sqrt{\frac{\Sigma}{\sigma}}
\]

其中 \(\sigma\) 和 \(\Sigma\) 是 \(A^t A\) 的最小和最大特征值。在 \(A\) 是对称的特定情况下，\(\text{cond}(A) = \frac{\lambda}{\Lambda}\)，其中 \(\Lambda = \max\{|\mu|, \mu \text{ 是 } A \text{ 的特征值}\}\)，\(\lambda = \min\{|\mu|, \mu \text{ 是 } A \text{ 的特征值}\}\)。

证明.– 我们只需注意，对于欧几里得范数，

\[
\|A\|^2 = \sup \left\{ \frac{(Ax|Ax)}{(x|x)}, x \neq 0 \right\} = \sup \left\{ \frac{(A^t Ax|x)}{(x|x)}, x \neq 0 \right\}.
\]

由于 \(A^t A\) 是对称的，它在正交基上可对角化，其特征值 \(\mu_1, \dots, \mu_N\) 为正，因为 \((A^t Ax|x) = |Ax|^2 \ge 0\)。我们使用 \(P\) 以



表示变换矩阵，使得 \(A^T A = P^T \text{diag}(\mu_1, ..., \mu_N) P\)。因此，\((A^T A x)(x) = (P^T \text{diag}(\mu_1, ..., \mu_N) P x)(x) = \sum_{j=1}^N \mu_j y_j^2\)，其中 \(y = Px\)。由于 \(|y|^2 = (Px)(Px) = (P^T P x)(x) = (x)(x) = |x|^2\)，我们由此得出 \(\|A\|^2 = \max\{\mu_j\} = \Sigma\)。对 \(A^{-1}\) 进行同样的推理可得 \((A^{-1})^T A^{-1} = (AA^T)^{-1}\)。我们由此推断 \(\|A^{-1}\|^2 = \sigma\)，从而得到 \(\text{cond}(A)\) 的所述表达式。\(\square\)

### A1.2. 谱半径

谱半径的概念是数值分析中众多结果的关键组成部分。因此，对该主题有清晰的认识是有益的。我们回顾，\(A\) 为 \(\mathcal{M}_N(\mathbb{C})\) 中的矩阵时，谱半径定义为实数

\(\rho(A) = \max \{|\lambda|, \lambda \text{ 为 } A \text{ 的特征值}\}.\)

我们总有

\(\rho(A) \le \|A\|.\)

确实，如果 \(\lambda\) 是 \(A\) 的特征值且 \(x \neq 0\) 是相关特征向量，则有 \(|\lambda x| = |\lambda| |x| = |Ax| \le \|A\| |x|\)，这蕴含了该关系。我们注意到，即使 \(A \neq 0\)，\(\rho(A)\) 也可以为零；例如，对于矩阵

\(A = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}.\)

现在假设 \(S\) 是实对称矩阵；它因此在正交基下可对角化，我们可以写出 \(S = P \Lambda P^T\)，其中 \(\Lambda = \text{diag}(\lambda_1, ..., \lambda_N)\)，\(\lambda_j\) 为 \(S\) 的特征值。由此可得

\(|(Sx)(x)| = |(S P^T x)(P^T x)| \le \max_{\lambda \in \sigma(S)} |\lambda| \|P^T x\| \le \rho(S) |x|^2.\)

对于任何矩阵 \(A \in \mathcal{M}_N(\mathbb{R})\)，\(S = A^T A\) 是对称正定的（在 \((Sx)(x) = |Ax|^2 \ge 0\) 的意义上）。我们因此得到

\(0 \le |Ax|^2 = (A^T A x)(x) \le \rho(A^T A) |x|^2,\)

这导致 \(\|A\| \le \sqrt{\rho(A^T A)}\)。然而，如果 \(\mu \ge 0\) 是 \(A^T A\) 的特征值，且 \(x\) 为相关特征向量，则我们得到

\((A^T A x)(x) = \mu |x|^2 = |Ax|^2 \le \|A\|^2 |x|^2,\)

这证明了 \(\rho(A^T A) \le \|A\|^2\)。我们由此得出

\(\|A\|^2 = \rho(A^T A).\)

特别是，如果 \(A\) 是对称的，则 \(A^T A = A^2\) 的谱为 \(\{\lambda^2, \lambda \in \sigma(A)\}\)，由此我们推断出以下结论。

### 引理 A.1.2.– 设 \(A\) 为对称矩阵。因此，对于与欧几里得分量积相关的范数，有 \(\|A\| = \rho(A)\)。

### 引理 A.1.3.– 有 \(\rho(A) = \lim_{k \to \infty} \|A^k\|^{1/k}\)。

### 证明.– 我们已经看到 \(\rho(A) \le \|A\|\)，由此推断出

\(\rho(A^k) = \rho(A)^k \le \|A^k\|.\)

由此可得

\(\rho(A) \le \liminf_{k \to \infty} \|A^k\|^{1/k}.\)

接下来，对于 \(\epsilon > 0\)，我们设

\(A_\epsilon = \frac{A}{\rho(A) + \epsilon}\)

其谱半径满足

\(\rho(A_\epsilon) = \frac{\rho(A)}{\rho(A) + \epsilon} < 1.\)

我们暂时接受该性质意味着 \(\lim_{k \to \infty} A_\epsilon^k = 0\)。由此可知，我们可以找到一个整数 \(k_0\)，使得对于所有 \(k \ge k_0\)，都有 \(\|A_\epsilon^k\| \le 1\)，这意味着

\(\|A^k\|^{1/k} \le \rho(A) + \epsilon.\)

我们由此推断

\(\limsup_{k \to \infty} \|A^k\|^{1/k} \le \rho(A) + \epsilon\)

对所有 \(\epsilon > 0\) 都成立，通过令 \(\epsilon\) 趋向于 0 即可得出结论。\(\square\)

为完善论证，仍需证明以下引理。

### 引理 A.1.4.– \(\lim_{k \to \infty} A^k = 0\) 当且仅当 \(\rho(A) < 1\)。

### 证明.– 由 \(\rho(A^k) = \rho(A)^k \le \|A^k\|\) 推断，如果 \(\rho(A) > 1\)，则 \((\|A^k\|)_{k \in \mathbb{N}}\) 不能趋于 0。为建立逆命题，我们使用若尔当分解，如引理 3.2 的证明中所述。

本节最后通过建立谱半径的单调性性质来结束。

### 引理 A.1.5.– 设 \(A\) 和 \(B\) 为两个实矩阵，使得对于所有索引 \(i, j\)，都有 \(0 \le A_{ij} \le B_{ij}\)。因此，有 \(\rho(A) \le \rho(B)\)。

直接递推表明，对于所有索引 \(i, j\) 和所有整数 \(k\)，我们又有 \(0 \le [A^k]_{ij} \le [B^k]_{ij}\) 且 \(\|A^k\|_\infty \le \|B^k\|_\infty\)。由于函数 \(t \mapsto t^{1/k}\) 是单调递增的，我们由此推断

\(\rho(A) = \lim_{k \to \infty} \|A^k\|_\infty^{1/k} \le \lim_{k \to \infty} \|B^k\|_\infty^{1/k} = \rho(B).\)

### A1.3. 共轭梯度法

不论如何，线性系统的求解是用于寻找复杂问题近似解的计算算法的核心。因此，深入了解能够求解

\(Ax = b \in \mathbb{R}^N.\)

的方法的基础非常重要。

我们将读者引向 [LAS 04] 的第 4 章和第 7 章，以获取这些方法（包括直接法和迭代法）的非常详细的介绍。在此，我们假设：

矩阵 \(A\) 是对称正定的

并且仅介绍以如下方式工作的共轭梯度算法。

我们任意选择一个向量 \(x^{(0)}\) 并设置 \(e^{(0)} = y^{(0)} = b - Ax^{(0)}\)（通常非零！）。然后，使用 \(x^{(k)}\)、\(y^{(k)} \neq 0\)、\(e^{(k)} \neq 0\)：

- 设置，

\(\beta^{(k)} = \frac{e^{(k)} \cdot y^{(k)}}{Ay^{(k)} \cdot y^{(k)}}, \quad x^{(k+1)} = x^{(k)} + \beta^{(k)} y^{(k)}, \quad e^{(k+1)} = b - Ax^{(k+1)}, \quad [\text{A1.1}]\)

- 如果 \(e^{(k+1)} = 0\)，我们已找到 \(Ax = b\) 的解且算法停止；否则设置

\(\alpha^{(k)} = - \frac{Ay^{(k)} \cdot e^{(k+1)}}{Ay^{(k)} \cdot y^{(k)}}, \quad y^{(k+1)} = e^{(k+1)} + \alpha^{(k)} y^{(k)}. \quad [\text{A1.2}]\)

向量 \(e^{(k)}\) 评估第 \(k\) 阶段产生的误差。事实上，我们可以证明梯度算法在最多 \(N\) 次迭代内收敛（参见 [LAS 04, Corollary 15]）。然而，在实践中，当误差 \(|e^{(k)}|\) 低于预先设定的某个阈值 \(0 < \epsilon \ll 1\) 时，我们停止算法；我们希望这个停止条件能在“较少”的迭代次数 \(k\) 下得到满足。由于算法一次迭代的代量级为 \(N^2\) 次运算，我们因此在计算时间上获得了优势，而基于 \(LU\) 分解的方法代量级为 \(N^3\) 次运算。我们将看到矩阵 \(A\) 的条件数在共轭梯度算法性能分析中所起的作用。

分析的一个关键点在于利用矩阵 \(A\) 和 \(A^{-1}\) 允许定义标量积这一事实。我们有

\(Ay^{(k)} = Ae^{(k)} + \alpha^{(k-1)} Ay^{(k-1)}.\)

首先，由此可得

\(Ay^{(k)} \cdot y^{(k-1)} = Ae^{(k)} \cdot y^{(k-1)} + \alpha^{(k-1)} Ay^{(k-1)} \cdot y^{(k-1)} = 0\)

根据 \(\alpha^{(k-1)}\) 的定义：向量 \(y^{(k)}\) 和 \(y^{(k-1)}\) 是 \(A\)-正交的。此外，我们还有

\(\begin{aligned} Ay^{(k)} \cdot y^{(k)} &= Ae^{(k)} \cdot y^{(k)} + \alpha^{(k-1)} \times 0 = Ae^{(k)} \cdot e^{(k)} + \alpha^{(k-1)} Ae^{(k)} \cdot y^{(k-1)} \\ &= Ae^{(k)} \cdot e^{(k)} + \alpha^{(k-1)} Ay^{(k)} \cdot y^{(k-1)} - (\alpha^{(k-1)})^2 Ay^{(k-1)} \cdot y^{(k-1)} \\ &= Ae^{(k)} \cdot e^{(k)} - (\alpha^{(k-1)})^2 Ay^{(k-1)} \cdot y^{(k-1)}. \end{aligned}\)

同样，我们观察到

\(e^{(k+1)} = e^{(k)} - \beta^{(k)} Ay^{(k)}\)

这意味着

\(e^{(k+1)} \cdot y^{(k)} = e^{(k)} \cdot y^{(k)} - \beta^{(k)} Ay^{(k)} \cdot y^{(k)} = 0\)

根据 \(\beta^{(k)}\) 的定义：向量 \(e^{(k+1)}\) 和 \(y^{(k)}\) 对于通常的标量积也是正交的。但是，我们还有 \(A^{-1}e^{(k+1)} = A^{-1}e^{(k)} - \beta^{(k)}y^{(k)}\)，这导致

\(\begin{aligned} A^{-1}e^{(k+1)} \cdot e^{(k+1)} &= A^{-1}e^{(k)} \cdot e^{(k+1)} = \beta^{(k)} \times 0 \\ &= A^{-1}e^{(k)} \cdot e^{(k)} - \beta^{(k)} A^{-1}e^{(k)} \cdot Ay^{(k)} \\ &= A^{-1}e^{(k)} \cdot e^{(k)} - \beta^{(k)} e^{(k)} \cdot y^{(k)} \\ &= A^{-1}e^{(k)} \cdot e^{(k)} - \beta^{(k)} e^{(k+1)} \cdot y^{(k)} - (\beta^{(k)})^2 Ay^{(k)} \cdot y^{(k)} \\ &= A^{-1}e^{(k)} \cdot e^{(k)} - (\beta^{(k)})^2 Ay^{(k)} \cdot y^{(k)}. \end{aligned}\)

接下来的想法是评估误差的演变，该误差使用由 \(A^{-1}\) 诱导的标量积相关的范数定义。我们因此引入

\(\varepsilon^{(k+1)} = \frac{1}{2} A^{-1}e^{(k+1)} \cdot e^{(k+1)}\)

我们使用前面的关系来计算

\(\begin{aligned} \varepsilon^{(k+1)} &= \frac{1}{2} A^{-1}e^{(k)} \cdot e^{(k)} - \frac{1}{2} (\beta^{(k)})^2 Ay^{(k)} \cdot y^{(k)} \\ &= \varepsilon^{(k)} - \frac{1}{2} \frac{(e^{(k)} \cdot y^{(k)})^2}{Ay^{(k)} \cdot y^{(k)}} \\ &= \varepsilon^{(k)} - \frac{1}{2} \frac{(e^{(k)} \cdot e^{(k)})^2}{Ay^{(k)} \cdot y^{(k)}} \end{aligned}\)

因为 \(e^{(k)} \cdot y^{(k)} = e^{(k)} \cdot (e^{(k)} + \alpha^{(k-1)}y^{(k-1)}) = e^{(k)} \cdot e^{(k)}\)。我们因此得到

\(\varepsilon^{(k+1)} = \varepsilon^{(k)} - \frac{1}{2} \frac{(e^{(k)} \cdot e^{(k)})^2}{Ae^{(k)} \cdot e^{(k)} - (\alpha^{(k-1)})^2 Ay^{(k-1)} \cdot y^{(k-1)}}\)

现在，我们有

\(\begin{aligned} Ae^{(k)} \cdot e^{(k)} \ge Ae^{(k)} \cdot e^{(k)} - (\alpha^{(k-1)})^2 Ay^{(k-1)} \cdot y^{(k-1)} \\ = Ae^{(k)} \cdot e^{(k)} - \frac{(Ay^{(k-1)} \cdot e^{(k)})^2}{Ay^{(k-1)} \cdot y^{(k-1)}} \ge 0, \end{aligned}\)



由柯西-施瓦茨不等式对范数 \(N_A(x) = Ax \cdot x\) 所保证的正性：\(|Ay^{(k-1)} \cdot e^{(k)}| \le N_A(y^{(k-1)})N_A(e^{(k)})\)。由此我们推导出如下估计

\[
\varepsilon^{(k+1)} \le \varepsilon^{(k)} - \frac{1}{2} \frac{|e^{(k)} \cdot e^{(k)}|^2}{Ae^{(k)} \cdot e^{(k)}}
\le \varepsilon^{(k)} - \frac{1}{2} \frac{A^{-1}e^{(k)} \cdot e^{(k)} (e^{(k)} \cdot e^{(k)})^2}{A^{-1}e^{(k)} \cdot e^{(k)} Ae^{(k)} \cdot e^{(k)}}
\le \varepsilon^{(k)} \left( 1 - \frac{(e^{(k)} \cdot e^{(k)})^2}{A^{-1}e^{(k)} \cdot e^{(k)} Ae^{(k)} \cdot e^{(k)}} \right).
\]

我们用 \(\underline{\lambda}, \bar{\lambda} > 0\) 表示 \(A\) 的极端特征值。我们回顾一下

\[
\underline{\lambda}|e^{(k)}|^2 \le Ae^{(k)} \cdot e^{(k)} \le \bar{\lambda}|e^{(k)}|^2 \quad \text{and} \quad \frac{1}{\bar{\lambda}}|e^{(k)}|^2 \le A^{-1}e^{(k)} \cdot e^{(k)} \le \frac{1}{\underline{\lambda}}|e^{(k)}|^2.
\]

由此我们得出

\[
\varepsilon^{(k+1)} \le \varepsilon^{(k)}(1 - \underline{\lambda}/\bar{\lambda}).
\]

这一关系证明了算法的收敛性；当比值 \(\underline{\lambda}/\bar{\lambda}\) 越接近 1 时，算法收敛越快，即当矩阵 \(A\) 条件良好时。

## 附录 2

### 数值积分

在实践中，我们很少知道如何显式计算

\[
I[f] = \int_a^b f(t) \, dt
\]

给定定义在 \([a, b]\) 上的“任意”函数 \(f\)，其中 \(a, b\) 为两个固定整数。我们希望从对函数 \(f\) 在若干点 \(a = \xi_1 < \xi_2 < ... < \xi_n < \xi_{n+1} = b\) 上的求值出发，定义 \(I[f]\) 的一个近似。我们期望使用的点越多，近似效果越好。作为近似表达式，我们可以使用如下形式的公式

\[
I_n[f] = \sum_{j=1}^{n+1} \omega_j f(\xi_j)
\]

[A2.1]

因此我们寻求权重 \(\omega_1, ..., \omega_{n+1}\)，使得 \(\lim_{n \to \infty} I_n[f] = I[f]\)。

最简单的例子由*矩形公式*给出，它实际上构成了黎曼积分定义的基础：

\[
I_n^{\text{Rect}}[f] = \sum_{j=1}^n f(\xi_j)(\xi_{j+1} - \xi_j).
\]

换句话说，若 \(j \in \{1, ..., n\}\)，则 \(\omega_j = \xi_{j+1} - \xi_j\)，且 \(\omega_{n+1} = 0\)。

**定理 A2.1** – 令 \(h_n = \max \{ \xi_{j+1} - \xi_j, j \in \{1, ..., n\} \}\)。我们假设 \(\lim_{n \to \infty} h_n = 0\)。因此，对于所有连续函数 \(f\)，我们有 \(\lim_{n \to \infty} I_n^{\text{Rect}}[f] = I[f]\)。此外，如果 \(f\) 是 \(C^1\) 类函数，则实际上有不等式 \(|I[f] - I_n^{\text{Rect}}[f]| \le (b - a) \|f'\|_\infty h_n\)。

证明.- 我们必须计算

\[
|I[f] - I_n^{\text{Rect}}[f]| = \left| \sum_{j=1}^n \int_{\xi_j}^{\xi_{j+1}} (f(y) - f(\xi_j)) \, dy \right|.
\]

由于 \(f\) 是连续的，它在紧集 \([a, b]\) 上一致连续：对于所有 \(\epsilon > 0\)，存在 \(\eta(\epsilon) > 0\)，使得如果 \(\xi, \zeta\) 是 \([a, b]\) 的两个点且满足 \(|\xi - \zeta| \le \eta(\epsilon)\)，则 \(|f(\xi) - f(\zeta)| \le \epsilon\)。现在，我们大概可以找到 \(N(\epsilon)\)，使得如果 \(n \ge N(\epsilon)\)，则 \(h_n \le \eta(\epsilon)\)。由于 \(0 < \xi_{j+1} - \xi_j < h_n\)，由此我们推断出，对于所有 \(y \in [\xi_j, \xi_{j+1}]\)，当 \(n \ge N(\epsilon)\) 时，有 \(|f(y) - f(\xi_j)| \le \epsilon\)。因此，我们得到

\[
|I[f] - I_n^{\text{Rect}}[f]| \le \sum_{j=1}^n \epsilon(\xi_{j+1} - \xi_j) = (b - a)\epsilon
\]

当 \(n \ge N(\epsilon)\) 时。

当 \(f\) 是 \(C^1\) 类函数时，其导函数是连续的，因此在紧集 \([a, b]\) 上有界，我们得到

\[
|f(y) - f(\xi_j)| = \left| \int_{\xi_j}^y f'(z) \, dz \right| \le \|f'\|_\infty |y - \xi_j| \le \|f'\|_\infty h_n.
\]

由此可得

\[
|I[f] - I_n^{\text{Rect}}[f]| \le \|f'\|_\infty h_n \sum_{j=1}^n \int_{\xi_j}^{\xi_{j+1}} dy = (b - a) \|f'\|_\infty h_n.
\]

**注释 A2.1** – 矩形公式是显式欧拉方案设计的基础。如果我们使用“右端点”矩形公式 \(I_n^{\text{Rect,dr}}[f] = \sum_{j=1}^n f(\xi_{j+1})(\xi_{j+1} - \xi_j)\)，也会得到相同的结果，该公式出现在隐式欧拉方案中。

我们提出一种性质相同但略有不同的近似，首先引入点 \(a = \xi_{1/2} < \xi_{3/2} < ... < \xi_{n-1/2} < \xi_{n+1/2} = b\)。然后，对于 \(j \in \{1, ..., n\}\)，我们设

\[
\xi_j = \frac{\xi_{j+1/2} + \xi_{j-1/2}}{2} , \quad \bar{h}_j = \xi_{j+1/2} - \xi_{j-1/2} , \quad \omega_j = \bar{h}_j ,
\]

\[
I_n^{\text{PM}}[f] = \sum_{j=1}^n \omega_j f(\xi_j) .
\]

这称为*中点*公式。这些复杂的符号仅仅意味着我们用 \(\bar{h}_j f(\xi_j)\) 来近似 \(f\) 在 \([\xi_{j-1/2}, \xi_{j+1/2}]\) 上的积分。该公式给出了更精确的近似（假设 \(f\) 具有更强的正则性）。

**定理 A2.2** – 令 \(h_n = \max \{ \bar{h}_j, j \in \{1, ..., n\} \}\)。因此，存在一个与 \(n\) 无关的常数 \(C\)，使得对于所有 \(C^2\) 类函数 \(f\)，我们有不等式 \(|I[f] - I_n^{\text{PM}}[f]| \le C ||f''||_\infty h_n^2\)。

**证明** – 我们再次将待评估的差写成求和形式

\[
I[f] - I_n^{\text{PM}}[f] = \sum_{j=1}^n \int_{\xi_{j-1/2}}^{\xi_{j+1/2}} (f(y) - f(\xi_j)) \, dy.
\]

我们使用泰勒公式

\[
f(y) - f(\xi_j) = f'(\xi_j)(y - \xi_j) + \int_0^1 (1-t) f''(\xi_j + t(y - \xi_j)) (y - \xi_j)^2 \, dt.
\]

现在，我们有

\[
\int_{\xi_{j-1/2}}^{\xi_{j+1/2}} f'(\xi_j)(y - \xi_j) \, dy = f'(\xi_j) \int_{\xi_j - \bar{h}_j/2}^{\xi_j + \bar{h}_j/2} (y - \xi_j) \, dy = 0.
\]

此外，\(f''\) 在 \([a, b]\) 上有界。因此我们得到

\[
|I[f] - I_n^{\text{PM}}[f]| \le \sum_{j=1}^n \int_{\xi_{j-1/2}}^{\xi_{j+1/2}} \left( h_n^2 ||f''||_\infty \int_0^1 (1-t) \, dt \right) dy \le \frac{b-a}{2} h_n^2 ||f''||_\infty . \square
\]

更一般地，我们考虑一个划分 \(a = \xi_1 < \xi_2 < ... < \xi_n < \xi_{n+1} = b\)。步长 \(h = \max \{ \xi_{j+1} - \xi_j, j \in \{1, ..., n\} \}\) 衡量该划分的精细程度，我们将其与某个数值积分公式 \(\mathscr{I}_n[f]\) 关联起来。上面讨论的例子（其中 \(\mathscr{I}_h\) 采用特殊形式 [A2.1]）引出了以下概念，用于量化近似的质量。

**定义 A2.1** – 我们说数值积分公式 \(\mathscr{I}_h\) 是 \(p\) 阶的，如果存在常数 \(C\)，使得对于所有 \(C^p\) 类函数 \(f\)，我们有 \(|I[f] - \mathscr{I}_h[f]| \le C \max_{x \in [\dots]} ||f^{(p)}||_\infty h^p\)。

因此，矩形法是一阶的，中点法是二阶的。为了分析更一般的数值积分方法，我们将待评估的积分在划分的区间上分解

\[
\int_a^b f(x) \, dx = \sum_{j=1}^n \int_{\xi_j}^{\xi_{j+1}} f(x) \, dx = \sum_{j=1}^n (\xi_{j+1} - \xi_j) \int_0^1 f(\xi_j + \tau(\xi_{j+1} - \xi_j)) \, d\tau .
\]

[A2.2]

因此，问题归结为近似 \([0, 1]\) 上 \(\tau \mapsto f(\xi_j + \tau(\xi_{j+1} - \xi_j))\) 的积分。为此，假设我们有一个针对函数 \(g : [0, 1] \to \mathbb{R}\) 定义的 [A2.1] 类型方法：

\[
I_M(g) = \sum_{m=1}^M \omega_m g(\tau_m).
\]

[A2.3]

因此，我们用以下公式近似 \(\int_a^b f(x) dx\)：

\[
\mathscr{S}_h[f] = \sum_{j=1}^n (\xi_{j+1} - \xi_j) \sum_{m=1}^M \omega_m f(\xi_j + \tau_m(\xi_{j+1} - \xi_j)).
\]

[A2.4]

因此，数值积分方法不仅涉及划分点 \(\xi_1, \dots, \xi_{n+1}\)，还涉及形式为 \(\xi_j + \tau_m(\xi_{j+1} - \xi_j)\) 的中间点。

显然，我们不需要数值积分方法来计算多项式函数的积分。尽管如此，我们将看到可以将数值积分方法的近似阶与其对多项式的行为联系起来。

**定义 A2.2** – 我们说一个数值积分公式是 \(\mathbb{P}_r-\)精确的，如果对于所有次数小于或等于 \(r\) 的多项式 \(P\)，我们有 \(\mathscr{S}_h(P) = 0\)。

我们很容易发现，矩形法是 \(\mathbb{P}_0-\)精确的（对常数精确），中点法是 \(\mathbb{P}_1-\)精确的（对线性函数精确）。以下陈述给出了确定数值积分方法阶数的实用标准。

**定理 A2.3** – 如果积分公式 [A2.3] 是 \(\mathbb{P}_r-\)精确的，那么积分公式 [A2.4] 是 \(r+1\) 阶的。

**证明 -** 得益于关系 [A2.2]，我们首先注意到

\[
I[f] - \mathscr{S}_h[f] = \sum_{j=1}^n (\xi_{j+1} - \xi_j) \left( \int_0^1 f(\xi_j + \tau h_{j+1/2}) d\tau - \sum_{m=1}^M \omega_m f(\xi_j + \tau_m h_{j+1/2}) \right).





其中我们已写下 \(h_{j+1/2} = \xi_{j+1} - \xi_j\)。我们利用泰勒公式，给出一个在余项意义上的关于变量 \(\tau\) 的多项式表达式：

$$
f(\xi_j + \tau h_{j+1/2}) = \sum_{\ell=0}^r f^{(\ell)}(\xi_j) \frac{h_{j+1/2}^\ell}{\ell!} \tau^\ell
+ \int_0^1 f^{(r+1)}(\xi_j + s\tau h_{j+1/2}) (\tau h_{j+1/2})^{r+1} \frac{(1-s)^r}{r!} \, \mathrm{d}s.
$$

因此，在 \(I[f] - \mathscr{I}_h[f]\) 中，我们识别出差值

$$
\sum_{\ell=0}^r f^{(\ell)}(\xi_j) \frac{h_{j+1/2}^{\ell+1}}{\ell!} \left( \int_0^1 \tau^\ell \, \mathrm{d}\tau - \sum_{m=1}^M \omega_m \tau_m^\ell \right)
$$

其中 \((\dots)\) 无非就是对函数 \(g : \tau \mapsto \tau^\ell\) 应用 [A2.3] 得到的 \(I[g] - I_M[g]\)。由于公式 [A2.3] 是 \(\mathbb{P}_r\)-精确的，该差值为零。由此我们推断出

$$
I[f] - \mathscr{I}_h[f]
= \sum_{j=1}^n (\xi_{j+1} - \xi_j) \left( \int_0^1 \int_0^1 (f^{(r+1)}(\xi_j + s\tau h_{j+1/2}) (\tau h_{j+1/2})^{r+1} \frac{(1-s)^r}{r!} \, \mathrm{d}s \, \mathrm{d}\tau \right.
\left. - \sum_{m=1}^M \omega_m \int_0^1 (f^{(r+1)}(\xi_j + s\tau_m h_{j+1/2}) (\tau_m h_{j+1/2})^{r+1} \frac{(1-s)^r}{r!} \, \mathrm{d}s) \right).
$$

现在，我们可以重写

$$
\int_0^1 f^{(r+1)}(\xi_j + s\tau h_{j+1/2}) (\tau h_{j+1/2})^{r+1} (1-s)^r \, \mathrm{d}s
= h_{j+1/2}^{r+1} \int_0^1 f^{(r+1)}(\xi_j + s\tau h_{j+1/2}) (\tau - s\tau)^r \tau \, \mathrm{d}s
= h_{j+1/2}^{r+1} \int_0^\tau f^{(r+1)}(\xi_j + \sigma h_{j+1/2}) (\tau - \sigma)^r \, \mathrm{d}\sigma
= h_{j+1/2}^{r+1} \int_0^1 f^{(r+1)}(\xi_j + \sigma h_{j+1/2}) [\tau - \sigma]_+^r \, \mathrm{d}\sigma.
$$

我们因此得到

$$
I[f] - \mathscr{I}_h[f] = \sum_{j=1}^n (\xi_{j+1} - \xi_j) h_{j+1/2}^{r+1} \times \int_0^1 \frac{1}{r!} \left( \int_0^1 [\tau - \sigma]_+^r d\tau - \sum_{m=1}^M \omega_m [\tau_m - \sigma]_+^r \right) f^{(r+1)}(\xi_j + \sigma h_{j+1/2}) d\sigma.
$$

量

$$
\sigma \mapsto N(\sigma) = \frac{1}{r!} \left( \int_0^1 [\tau - \sigma]_+^r d\tau - \sum_{m=1}^M \omega_m [\tau_m - \sigma]_+^r \right) = \frac{(1-\sigma)^{r+1}}{(r+1)!} - \frac{1}{r!} \sum_{m=1}^M \omega_m [\tau_m - \sigma]_+^r
$$

称为与方法 [A2.3] 相关的阶 \(r\) Peano 核。我们因此得到以下不等式

$$
|I[f] - \mathscr{I}_h[f]| \leq h^{r+1} \times (b-a) \|f^{(r+1)}\|_\infty \int_0^1 |N_r(\sigma)| \, d\sigma.
$$

我们因此将数值积分方法的分析归结为研究其与多项式的行为。例如，梯形方法在 \([0, 1]\) 上由 \(M = 2, \tau_1 = 0, \tau_2 = 1\) 定义

$$
I^{\text{Trap}}[g] = \frac{g(0) + g(1)}{2}.
$$

该公式是 \(\mathbb{P}_1\)-精确的。通过变尺度论证，它导出

$$
I_n^{\text{Trap}}[f] = \sum_{j=1}^n (\xi_{j+1} - \xi_j) \frac{f(\xi_j) + f(\xi_{j+1})}{2}.
$$

我们因此有 \(|I[f] - I_n^{\text{Trap}}[f]| \leq C \|f''\|_\infty h^2\)，与中点法的情况类似。

### 定理 A2.4

公式 [A2.3] 是 \(\mathbb{P}_r\)-精确的，当且仅当对于所有 \(\ell \in \{1, ..., r\}\)，都有

$$
\sum_{m=1}^M \omega_m \tau_m^{\ell-1} = \frac{1}{\ell}.
$$

### 证明

如果公式 [A2.3] 是 \(\mathbb{P}_r\)-精确的，那么我们有

$$
\int_0^1 t^\ell d\tau = \frac{1}{\ell+1} = \sum_{m=1}^M \omega_m \tau_m^\ell
$$

对于所有 \(\ell \in \{0, ..., r\}\)。反之，如果这些关系成立，那么对于所有多项式 \(P(\tau) = \sum_{\ell=0}^r a_\ell \tau^\ell\)，我们有

$$
\int_0^1 P(\tau) d\tau = \sum_{\ell=0}^r \frac{a_\ell}{\ell+1} = \sum_{\ell=0}^r a_\ell \left( \sum_{m=1}^M \omega_m \tau_m^\ell \right) = \sum_{m=1}^M \omega_m \left( \sum_{\ell=0}^r a_\ell \tau_m^\ell \right) = I_M(P).
$$

利用这些结果，我们将通过使用更高次多项式来寻求提高阶数。在 \([0, 1]\) 上定义的二次多项式可以表示为

$$
P(\tau) = a_0 + a_1 \tau + a_2 \tau^2 = P(0)\psi_0(\tau) + P(1/2)\psi_{1/2}(\tau) + P(1)\psi_1(\tau)
$$

其中函数 \(\psi_0, \psi_{1/2}, \psi_1\) 如第 2.4.2 节所定义：

$$
\psi_0(\tau) = 2(1-\tau)(1/2-\tau), \quad \psi_{1/2}(\tau) = 4(1-\tau)\tau, \quad \psi_1(\tau) = 2\tau(\tau-1/2).
$$

我们因此有

$$
\int_0^1 P(\tau) d\tau = \frac{1}{6}(P(0) + 4P(1/2) + P(1)).
$$

我们因此定义类型 [A2.3] 的数值积分公式，称为 *辛普森法则*：

$$
I^{\text{Sim}}[g] = \frac{1}{6}(g(0) + 4g(1/2) + g(1)).
$$

对于此方法 \(M=3\)，节点 \(\tau_m\) 为点 \(0, 1/2, 1\)，权重 \(\omega_m\) 分别为 \(1/6, 2/3, 1/6\)。按定义，该方法是 \(\mathbb{P}_2\)-精确的。然而，我们注意到我们还有 \(\int_0^1 (\frac{3}{2}\tau^4 + \frac{1}{6}\tau^3 + \frac{1}{2}\tau^4 - \frac{1}{4})\)；根据定理 A2.4，辛普森法则是 \(\mathbb{P}_3\)-精确的。（但我们有 \(\int_0^1 \tau^4 + \frac{3}{2}\tau^3 + \frac{1}{2}\tau^4 = \frac{21}{5} \neq \frac{1}{5}\)，因此它不是 \(\mathbb{P}_4\)-精确的。）它因此给出了一个四阶近似方法。

该方法可以推广。实际上，定理 A2.4 导出关于 \(M\) 个未知数 \(\omega_1, \dots, \omega_M\) 的 \(r\) 个方程组成的线性系统。要有解，我们因此需要 \(M \ge r\)。大小为 \(r \times r\) 的子系统涉及（范德蒙德）矩阵：

$$
V = \left( \begin{array}{ccccc} 1 & 1 & 1 & \cdots & 1 \\ \tau_1 & \tau_2 & \tau_3 & \cdots & \tau_r \\ \tau_1^2 & \tau_2^2 & \tau_3^2 & \cdots & \tau_r^2 \\ \vdots & \vdots & \vdots & \ddots & \vdots \\ \tau_1^r & \tau_2^r & \tau_3^r & \cdots & \tau_r^r \end{array} \right).
$$

该系统也出现在 *插值* 问题的框架中：给定函数 \(g : [0, 1] \to \mathbb{R}\) 和 \([0, 1]\) 中的不同点 \(\tau_1, \dots, \tau_r\)，我们寻求系数 \(\omega_1, \dots, \omega_r\)，使得多项式 \(P_g(\tau) = \sum_{m=1}^r \omega_m \tau^{m-1} \in \mathbb{P}_{r-1}\) 在点 \(\tau_j\) 处取值 \(g(\tau_j)\)。这个问题归结为求解线性系统 \(V^\dagger \Omega = G\)，其中 \(\Omega = (\omega_1, \dots, \omega_r)\)，\(G = (g(\tau_1), \dots, g(\tau_r))\)。矩阵 \(V^\dagger\) 描述了线性映射 \(\Phi : P \in \mathbb{P}_{r-1} \mapsto (P(\tau_1), \dots, P(\tau_r)) \in \mathbb{R}^r\)，它将一个维度为 \(r\) 的空间映射到另一个也是维度为 \(r\) 的空间。现在，\(\Phi(P) = 0\) 意味着 \(P \in \mathbb{P}_{r-1}\) 有 \(r\) 个根 \(\tau_1, \dots, \tau_r\)；这样的多项式是零多项式。因此映射 \(\Phi\) 是单射，实际上是双射。我们由此得出 \(V\) 和 \(V^\dagger\) 确实可逆。对于插值问题，我们将与点 \(\tau_1, \dots, \tau_r\) 关联的 \(\mathbb{P}_{r-1}\) 的基由以下函数构成：

$$
\psi_j(\tau) = \prod_{m \neq j} \frac{\tau - \tau_m}{\tau_j - \tau_m},
$$

它们特别满足 \(\psi_j(\tau_m) = \delta_{jm}\)。因此，多项式（*拉格朗日插值多项式*）

$$
P_g(\tau) = \sum_{m=1}^r g(\tau_j)\psi_j(\tau)
$$

解决了插值问题。基于这些观察，我们回到数值积分公式的定义。我们现在假设 \(M = r\)。如果公式 [A2.3] 是 \(\mathbb{P}_r\)-精确的，那么特别是它对基函数 \(\psi_j\) 是精确的，我们由此推导出系数 \(\omega_j\) 的值，因为

$$
\sum_{m=1}^r \omega_m \psi_j(\tau_m) = \omega_j = \int_0^1 \psi_j(\tau) \, \mathrm{d}\tau.
$$

我们现在考虑一般函数 \(g : [0, 1] \to \mathbb{R}\)。近似公式 [A2.3] 由以下给出

$$
I_M[g] = \sum_{m=1}^r g(\tau_m) \int_0^1 \psi_m(\tau) \, \mathrm{d}\tau = \int_0^1 \left( \sum_{m=1}^r g(\tau_m) \psi_m(\tau) \right) \, \mathrm{d}\tau = \int_0^1 P_g(\tau) \, \mathrm{d}\tau.
$$

换句话说，我们用相关插值多项式的积分替换了 \(g\) 的积分。根据定理 A2.3，该公式给出了 \(I[g]\) 的 \(r+1\) 阶近似。

我们应牢记，定义 A2.1 假设被积函数具有合理的正则性。定理 A2.3 的证明恰好通过泰勒公式充分利用了 \(f\) 的 \(C^{r+1}\) 性质。在实践中，当我们处理正则性较低的函数时，阶数会下降。





## A Peetre–Tartar 等价定理

本附录旨在研究以下引理及其一些应用。

LEMMA A3.1.– 设 $E$ 为 Banach 空间，$F, G$ 为赋范空间。设 $A \in \mathscr{L}(E, F)$ 且 $B \in \mathscr{L}(E, G)$。我们假设：

- i) B 是紧算子；
- ii) 存在 $\mu, \nu > 0$，使得对所有 $x \in E$，有

$\nu(\|Ax\|_F + \|Bx\|_G) \leqslant \|x\|_E \leqslant \mu(\|Ax\|_F + \|Bx\|_G)$.

因此，Ker(A) 是有限维的，且 Ran(A) 是闭的。

PROOF.– ii) 中左侧不等式简单地表达了算子 A 和 B 的连续性。右侧不等式证明了 $x \mapsto \|Ax\|_F + \|Bx\|_G$ 是 E 上的一个范数，与范数 $\|\cdot\|_E$ 等价。

我们首先注意到 Ker(A) 是 E 的一个子空间，因 A 连续而闭。在 Ker(A) 上，关系 ii) 变为 $\nu\|Bx\|_G \leqslant \|x\|_E \leqslant \mu\|Bx\|_G$。由此可推出 $B|_{\text{Ker}(A)}$ 是单射的，因此 0 不是 $B|_{\text{Ker}(A)}$ 的特征值。设 $(u_n)_{n \in \mathbb{N}}$ 为 Ker(A) 中元素的一个范数为 1 的序列：对所有 $n \in \mathbb{N}$，有 $Au_n = 0$ 且 $\|u_n\|_E = 1$。由于 B 是紧算子，我们可以从中提取一个子序列，使得当 $k \to \infty$ 时，$Bu_{n_k}$ 在 G 中有极限。然而，$\|u_{n_k} - u_{n_l}\|_E \leqslant \mu\|Bu_{n_k} - Bu_{n_l}\|_G$ 证明了 $(u_{n_k})_{k \in \mathbb{N}}$ 是完备空间 E 中的柯西序列，因此在 E 中收敛。我们已证明 Ker(A) 的单位球是紧的，这根据 Riesz 引理（参见 [GOU 11, Theorem 5.13]）意味着 Ker(A) 是有限维的。

我们再设 \( T : u \in E \mapsto (Au, Bu) \in F \times G \)。因此，$T$ 是连续线性的，且 $\|Tu\| = \|Au\|_F + \|Bu\|_G$ 满足 $\nu \|Tu\| \le \|u\|_E \le \mu \|Tu\|$。这证明了：

- \( T \) 是单射；
- Ran($T$) 是闭的。确实，如果 $(T(u_n))$ 收敛于 $t = (t_1, t_2) \in F \times G$，那么 $\|u\|_E \le \mu \|Tu\|$ 意味着 $(u_n)_{n \in \mathbb{N}}$ 在 $E$ 中是柯西序列，因此在其中有一个极限 $u$。由 $A$ 和 $B$ 的连续性，可知 $Tu_n$ 收敛于 $Tu = (Au, Bu) = (t_1, t_2) \in \text{Ran}(T)$。因此，我们发现 $T$ 从 $E$ 到 $\text{Ran}(T)$ 是可逆的，且 $T^{-1}$ 连续，其范数 $\le 1/\nu$。

设 $(u_n)_{n \in \mathbb{N}}$ 为 $E$ 中的一个序列，使得 $\lim_{n \to \infty} Au_n = a \in F$；我们要证明 $a \in \text{Ran}(A)$，即存在 $u \in E$，使得 $a = Au$。设

$d_n = \text{dist}(u_n, \text{Ker}(A)) = \inf\{\|u_n - w\|_E, w \in \text{Ker}(A)\}$.

我们已看到 Ker($A$) 是有限维的，因此存在 $w_n \in \text{Ker}(A)$，使得

$d_n = \|u_n - w_n\|_E$

（我们可以回到紧集上的连续函数）。我们有 $Au_n = A(u_n - w_n)$，它在 $E$ 中趋向于 $a$。我们将证明 $v_n = (u_n - w_n)$ 是有界的。假设 $\lim_{n \to \infty} \|v_n\|_E = \infty$。因此，$V_n = \frac{v_n}{\|v_n\|_E}$ 的范数为 1，且满足 $\lim_{n \to \infty} AV_n = 0$。此外，由于 $B$ 是紧算子，$BV_n$ 有一个子序列，我们继续用下标 $n$ 标记，它收敛于 $G$ 中的一个元素 $b$。因此，$\lim_{n \to \infty} Tv_n = (AV_n, BV_n) = (0, b)$。然而，我们已看到 $T$ 的像是闭的，因此存在 $V \in E$，使得 $b = BV$ 且 $0 = AV$。我们由此得到

$V_n = T^{-1}TV_n \xrightarrow[n \to \infty]{} T^{-1}(0, b) = T^{-1}(0, BV) = V \in \text{Ker}(A)$.

现在，我们注意到

\(\begin{aligned} \text{dist}(V_n, \text{Ker}(A)) &= \inf \left\{ \left\| \frac{u_n - w_n}{\|v_n\|_E} - w \right\|_E, w \in \text{Ker}(A) \right\} \\ &= \frac{1}{\|v_n\|_E} \inf \{ \|u_n - z\|_E, z \in \text{Ker}(A) \} = \frac{d_n}{\|v_n\|_E} \\ &= \frac{1}{\|v_n\|_E} \|u_n - w_n\|_E = 1. \end{aligned}\)

当 $n$ 趋向于 $+\infty$ 时，我们得到 $\text{dist}(V, \text{Ker}(A)) = 1$，这与 $V \in \text{Ker}(A)$ 矛盾。由此推出 $v_n = (u_n - w_n)$ 是有界的。由于 $B$ 是紧算子，我们可以假设（即使需要提取子序列）$Bv_n$ 在 $G$ 中收敛于 $b$。由此可知 $Tv_n = (Av_n, Bv_n) = (Au_n, Bv_n)$ 收敛于 $(a, b) \in \text{Ran}(T)$，因为 $\text{Ran}(T)$ 是闭的。因此，存在 $u \in E$，使得 $a = Au$ 且 $b = Bu$。我们由此得出 $\text{Ran}(A)$ 是闭的。

利用该结论，取 $E = L^2([0, L])$，$F = G = H^{-1}([0, L])$，$A = \frac{d}{dx}$ 以及 $B = 1$（规范嵌入），我们证明了引理 2.13，该引理对斯托克斯问题的分析有用。性质 ii) 源自引理 2.12 的证明。注入算子 $B$ 的紧性是 Rellich-Kondrazhov 定理（GOU 11, Corollary 7.58）和 Schauder 定理的结果，后者保证若 $T \in \mathcal{L}(X, Y)$ 是紧的，则伴随算子 $T^* \in \mathcal{L}(Y^*, X^*)$ 也是紧的 [BRÉ 05, Theorem VI.14]。

如 [TAR 87] 所示，该结论使我们能够相当直接地建立许多有用的结果，用于偏微分方程的分析或数值方法的分析。

LEMMA A3.2.– 除了引理 A3.1 的假设外，我们还假设存在 $L \in \mathcal{L}(E, H)$，其中 $H$ 是赋范空间，使得 iii) $\text{Ker}(A) \subset \text{Ker}(L)$。

因此，存在 $C > 0$，使得

$||Lu||_H \leqslant C ||L|| ||Au||_F$

对所有 $u \in E$ 成立。

PROOF.– 由于 Ker(A) 是有限维的，它有一个拓扑补空间$^1$，见 [BRÉ 05, Section II.4]，我们用 $Z$ 表示它。这源自前面的论证，即 $A$ 从 $Z$ 到 $\text{Ran}(A)$ 是双射。我们用 $D$ 表示其逆双射。通过回到证明引理 A3.1 所用的论证，我们可以证明存在 $C > 0$，使得对所有 $u \in Z$，有$^2 ||u||_E \leqslant C ||Au||_F$，即对所有 $y \in \text{Ran}(A)$，有 $||Dy||_E \leqslant C ||y||_F$。假设 iii) 允许我们写出 $Lu = LDAu$ 对所有 $u \in E$ 成立，因为 $(I - D)Au \in \text{Ker}(A)$。由此推出 $||Lu||_H \leqslant C ||L|| ||Au||_F$。

以下是该引理的一些应用示例：

1 这意味着 $Z$ 是闭的，且所有元素 $x \in E$ 都能唯一地分解为 $x = y + z$ 的形式，其中 $y \in \text{Ker}(A)$ 且 $z \in Z$。

2 我们采用 *反证法*，取 $Z$ 中元素的一个序列，使得 $||u_n||_E = 1$ 且 $\lim_{n \to \infty} Au_n = 0$。因此，我们可以假设 $Bu_n$ 趋向于 $b \in G$，即 $Tu_n \to (0, b)$。然而，根据 ii)，$(u_n)_{n \in \mathbb{N}}$ 在完备空间 $E$ 中是柯西序列，因此收敛于 $u \in Z$，因为 $Z$ 是闭的。由此可知 $Au = 0$，而 $u \in Z$ 是 Ker(A) 的一个拓扑补空间，且 $||u||_E = 1$，这产生了矛盾。

### 数值积分：

我们在 $[0, 1]$ 上使用一个近似积分公式 [A2.3]，记作 $I_M$，并假设它是 $\mathbb{P}_r$-精确的。我们用 $L$ 表示算子

$L : u \in C^{r+1}([0, 1]) \longrightarrow \int_0^1 u(y) dy - I_M[u] \in \mathbb{R}.$

设 $A : u \longmapsto \frac{d^{r+1}u}{dx^{r+1}} \in \mathscr{L}(C^{r+1}([0, 1]), C^0([0, 1]))$。假设 iii) 得到满足：$\text{Ker}(A) = \mathbb{P}_r \subset \text{Ker}(L)$。最后，我们用 $B$ 表示 $C^{r+1}([0, 1])$ 在 $C^0([0, 1])$ 中的规范嵌入。Arzela-Ascoli 定理（参见 [GOU 11, Theorem 7.49]）保证 $B$ 是紧算子：i) 得到满足。显然，我们有

$\|u\|_{C^{r+1}} = \max \left\{ \left| \frac{d^k u}{dx^k}(x) \right|, x \in [0, 1], k \in \{0, ..., r+1\} \right\} \geqslant \|u\|_{C^0} + \left\| \frac{d^{r+1}u}{dx^{r+1}} \right\|_{C^0}.$

为了得到 ii)，仍需证明存在常数 $C > 0$，使得对所有 $u \in C^{r+1}([0, 1])$，有

$\|u\|_{C^{r+1}} \leqslant C \left( \|u\|_{C^0} + \left\| \frac{d^{r+1}u}{dx^{r+1}} \right\|_{C^0} \right).$

我们使用 *反证法*，假设我们可以给出一个 $C^{r+1}$ 类函数序列，使得

$\|u_n\|_{C^{r+1}} = 1 \quad \text{且} \quad \lim_{n \to \infty} \left( \|u_n\|_{C^0} + \left\| \frac{d^{r+1}u_n}{dx^{r+1}} \right\|_{C^0} \right) = 0. \quad [\text{A3.1}]$

再次引用 Arzela-Ascoli 定理，我们可以假设（可能以提取子序列为代价）所有序列 $(\frac{d^k u_n}{dx^k})_{n \in \mathbb{N}^*}$ 对 $k \in \{0, ..., r\}$ 在 $[0, 1]$ 上一致收敛，并将它们各自的极限记为 $\ell_k \in C^0([0, 1])$。然而，我们有

$\frac{d^k u_n}{dx^k}(x) = \frac{d^k u_n}{dx^k}(0) + \int_0^x \frac{d^{r+1}u_n}{dx^{r+1}}(y) dy.$

当 $n \to \infty$ 时，由此可得

$\ell_r(x) = \ell_r(0) + 0$

是常数。我们应用同样的推理，通过降低微分阶数来证明函数 $\ell_k$ 是次数为 $r-k$ 的多项式，特别是 $\ell_0 \in \mathbb{P}_r$。





其中 $\ell_k = \frac{d^k \ell_0}{dx^k}$。此外，假设 [A3.1] 还蕴含

$\max \{ \|\xi_k\|_{C^0}, k \in \{0, \dots, r+1\} \} = 1 \quad \text{且} \quad \|\ell_0\|_{C^0} = 0,$

这导致矛盾。由此可知 ii) 也满足。

Lemma A3.2 因此蕴含存在 $C > 0$，使得对所有 $g \in C^{r+1}([0, 1])$，有

$|I[g] - I_M[g]| \le C \left\| \frac{d^{r+1}g}{dx^{r+1}} \right\|_{C^0}.$

回到第 A2 节的记号，我们将此不等式应用于 $g(x) = f(\xi_j + xh_{j+1/2})$，注意

$\frac{d^{r+1}g}{dx^{r+1}}(x) = h_{j+1/2}^{r+1} \left( \frac{d^{r+1}f}{dx^{r+1}} \right)(\xi_j + xh_{j+1/2}).$

由此我们推导出误差的估计

$|I[f] - \mathscr{I}_h[f]| \le \sum_{j=1}^n h_{j+1/2}^{r+1} (\xi_{j+1} - \xi_j) C \left\| \frac{d^{r+1}f}{dx^{r+1}} \right\|_{C^0} \le h^{r+1} C(b-a) \left\| \frac{d^{r+1}f}{dx^{r+1}} \right\|_{C^0}.$

## 波恩卡雷不等式:

在区域 $[0, L]$ 上，我们考虑 $E = H^1([0, L])$，$F = G = L^2([0, L])$，$A = \frac{d}{dx}$，$B = \mathbb{I}$，规范嵌入（根据 Rellich-Kondrachov 定理是紧的）以及算子

$L : u \in H^1([0, L]) \longmapsto u - \frac{1}{L} \int_0^L u(y) \, dy \in L^2([0, L]).$

对 Stokes 问题进行的分析使我们能够建立性质 ii)。我们有 $\text{Ker}(A) = \mathbb{P}_0 = \text{Ker}(L)$。由此可知存在 $C > 0$，使得对所有 $u \in H^1([0, L])$，有

$\left\| u - \frac{1}{L} \int_0^L u(y) \, dy \right\|_{L^2} \le C \left\| \frac{du}{dx} \right\|_{L^2}.$

该不等式可视为引理 2.2 中波恩卡雷不等式的一个版本。我们还在定理 2.3 的周期框架内用此类版本分析扩散方程，并可用它来处理带有 Neumann 条件的问题。

## 附录 4

### Schauder 定理

本附录专门用于证明定理 2.4。我们首先注意到，在 Schauder 定点定理中，不变集 C 是有界的这一事实至关重要，如下面的反例所示：映射 \( f : x \in \mathbb{R} \mapsto x^2 + 1 \in \mathbb{R} \) 是连续且紧的；然而，它没有固定点。在实践中，紧性通常是一个"容易"证明的性质，作为 *先验* 估计和函数性质的结果（通常 \( f(x) \) 是一个集合的元素，该集合紧嵌入到空间 \( E \) 中，如我们看到的 Sobolev 空间 \( H^1 \) 及其在 \( L^2 \) 中的嵌入）。然而，连续性可能会造成困难；特别是，我们不能满足于使用紧性性质，该性质仅在提取序列的收敛处才允许得出此结论。

我们首先回顾以下仅限于有限维的经典陈述。

### 定理 A4.1（布劳威尔定理）。–

令 \( F \) 为 *有限* 维的赋范向量空间。令 \( C \subset F \) 为凸、闭、有界且非空集合。令 \( f : C \to C \) 为连续映射。那么，\( f \) 在 \( C \) 中有一个固定点。

在无限维中，此陈述的假设不足以保证固定点的存在，如下面的反例所示。在配备 \( \|\cdot\|_2 \) 的 \( \ell^2(\mathbb{N}) \) 中，我们用 \( B(0, 1) \) 表示单位球，并考虑映射

```
\( f : B(0, 1) \subset \ell^2(\mathbb{N}) \longrightarrow \ell^2(\mathbb{N}) \)
\( x = (x_n)_{n \in \mathbb{N}} \longmapsto f(x) = (\sqrt{1 - \|x\|_2^2}, x_0, x_1, x_2, ...). \)
```

对于 $(x, y) \in B(0, 1)^2$，有

$$\|f(x) - f(y)\|_2^2 = (\sqrt{1 - \|x\|_2^2} - \sqrt{1 - \|y\|_2^2})^2 + \sum_{k=0}^{\infty} |x_k - y_k|^2 = (\sqrt{1 - \|x\|_2^2} - \sqrt{1 - \|y\|_2^2})^2 + \|x - y\|_2^2$$

由于将 $x \in B(0, 1)$ 与 $\sqrt{1 - \|x\|_2^2}$ 关联的映射是连续的，$f$ 在 $\ell^2$ 上是连续的。此外，$\|f(x)\|_2^2 = 1 - \|x\|_2^2 + \|x\|_2^2 = 1$：$f$ 的值在单位球面上。然而，$f$ 没有固定点。确实，如果 $f$ 有一个固定点 $x = f(x)$，则 $\|x\|_2 = 1$，并且我们将有 $x = (x_0, x_1, x_2, \dots) = (0, x_0, x_1, \dots)$；换句话说，$x_0 = 0$ 且 $\forall n \in \mathbb{N} \setminus \{0\}, x_n = x_{n-1}$。因此，这意味着所有 $n$ 的 $x_n = 0$，这与 $\|x\|_2 = 1$ 矛盾。

允许处理无限维空间上映射情况的补充假设是假设所考虑的映射是 *紧* 的。它与布劳威尔定理的联系在于能够用有限秩映射序列逼近此类映射。众所周知，连续、有限秩、*线性* 算子的极限是紧算子 [BRÉ 05, Cor. VL2]。逆命题是一个微妙的问题，其答案通常为否：Banach 空间上的紧算子不一定是有限秩算子的极限（第一个反例归因于 [ENF 73]，而更近期发现的 [SZA 81] 中无限维 Hilbert 空间 $H$ 上连续算子空间 $\mathcal{L}(H)$ 的情况尤其引人注目）。逆命题只有在 Banach 空间上有额外结构假设时才成立，例如，如果该空间是 Hilbert 空间。在这里，我们将介绍一个通用过程，用有限秩映射（它们本身是非线性的）来逼近紧映射——无论是线性还是非线性。

令 $E$ 为赋范向量空间，$B$ 为 $E$ 的闭、有界非空子集，$f : B \to E$ 为紧（可能非线性）映射。构造分为两个阶段：

- i) 令 $n \in \mathbb{N} \setminus \{0\}$。我们可以用有限个 $N_n \in \mathbb{N} \setminus \{0\}$ 个半径为 $\frac{1}{n}$ 的球来覆盖 $\overline{f(B)}$：$\overline{f(B)} \subset \bigcup_{i=1}^{N_n} \overline{B}(y_i, \frac{1}{n})$，其中所有 $i$ 的 $y_i \in \overline{f(B)}$。对于 $y \in E$，令

$$\psi_i(y) = \begin{cases} \frac{1}{n} - \|y - y_i\| & \text{若 } y \in B(y_i, \frac{1}{n}), \\ 0 & \text{否则.} \end{cases}$$

我们证明

$$\Psi : y \in \overline{f(B)} \longmapsto \sum_{i=1}^{N_n} \psi_i(y)$$

是连续的，并且存在 $\delta > 0$，使得对所有 $y \in \overline{f(B)}$，有 $\Psi(y) \geqslant \delta$。

确实，这些映射中的每一个 \(\psi_i\) 都是连续的，因为 \(\psi_i(y) = [1/n - \|y - y_i\|]_+$，其中 \(s \in \mathbb{R} \to [s]_+ = \max(s, 0) = \frac{1}{2}(s + |s|)$，写成连续映射的复合。因此，\(\Psi\) 是连续的。令 \(y \in f(B)\)。那么，存在 \(i_0 \in \{1, ..., N_n\}\)，使得 \(y \in \overline{B(y_{i_0}, 1/n)}\)，因此我们有 \(\psi_{i_0}(y) > 0$ 以及 \(\Psi(y) > 0$。函数 \(\Psi\) 在紧集 \(\overline{f(B)}\) 上是连续的，因此它在那里达到其最小值 \(\delta\)，根据我们刚才看到的，该值严格为正。因此，我们已经证明存在 \(\delta > 0$（对于给定的 \(y \in \overline{f(B)}\)，\(\delta = \Psi(y) > 0$），使得对所有 \(y \in \overline{f(B)}\)，有 \(\Psi(y) \ge \delta > 0$。

- ii) 我们引入映射 \(f_n : B \to E$，定义为

```
\(f_n(x) = \frac{1}{\Psi(f(x))} \sum_{i=1}^{N_n} \psi_i(f(x)) y_i.\)
```

如果 \(x \in B$，则 \(f(x) \in f(B)$，这允许定义 \(f_n(x)$，因为 \(\Psi(f(x)) > 0$。因此，我们有

```
\(\begin{aligned} \|f(x) - f_n(x)\| &= \left\| \frac{1}{\Psi(f(x))} \sum_{i=1}^{N_n} \psi_i(f(x))(y_i - f(x)) \right. \\ &\le \frac{1}{\Psi(f(x))} \sum_{i=1}^{N_n} \psi_i(f(x)) \|y_i - f(x)\| \end{aligned}\)
```

因为 \(\psi_i(f(x))$ 都是 \(\ge 0$。现在，对于给定的 \(i \in \{1, ..., N_n\}$，要么 \(\|y_i - f(x)\| > \frac{1}{n}$，在这种情况下 \(\psi_i(f(x))\|y_i - f(x)\| = 0 \le \frac{1}{n}\psi_i(f(x))$，要么 \(\|y_i - f(x)\| \le \frac{1}{n}$，不等式 \(\psi_i(f(x))\|y_i - f(x)\| \le \frac{1}{n}\psi_i(f(x))$ 显然成立。由此可知

```
\(\|f(x) - f_n(x)\| \le \frac{1}{\Psi(f(x))} \sum_{i=1}^{N_n} \psi_i(f(x)) \times \frac{1}{n} = \frac{1}{n}.\)
```

我们现在有条件通过使用定理 A4.1 来证明定理 2.4。我们令 \(F = \text{Span}(y_1, ..., y_{N_n})$ 和 \(C = B \cap F$。这个集合 \(C$ 是

- 有界，因为 \(B$ 如此；
- 闭，因为两个闭集的交集：$F$，它是有限维子空间，和 $B$；
- 凸，因为 $F$ 和 $B$ 都是如此；
- 非空，因为 $C$ 至少包含 $\overline{f(B)}$ 中的 $y_i$，它是闭集 $B$ 的一个子集。





由构造，\( f_n \) 将 \( C \) 映射到 \( F \) 中，并且是在 \( C \) 上的连续映射（因为 \( \Psi \) 和 \( \psi_i \) 都是）。此外，对于所有 \( x \in C \)，\( f_n(x) \) 表现为 \( \{y_1, \dots, y_{N_n}\} \) 的凸组合，而这些元素属于 \( C \)。因此，根据 \( C \) 的凸性，我们有 \( f_n(x) \in C \)。最后，由于 \( C \) 包含在有限维空间 \( F \) 中，我们可以将布劳威尔定理应用于 \( f_n : C \to C \)：存在 \( x_n \in C \subset B \)，使得 \( f_n(x_n) = x_n \)。

现在，序列 \( (x_n)_{n \in \mathbb{N}} \) 是有界的，因为其值在 \( B \) 中；我们可以从中提取一个子序列，使得 \( (f(x_{n_k}))_{k \in \mathbb{N}} \) 收敛于 \( x \in \overline{f(B)} \subset B \)。由于对于所有 \( k \in \mathbb{N} \)，我们有 \( \|f(x_{n_k}) - x_{n_k}\| = \|f(x_{n_k}) - f_{n_k}(x_{n_k})\| \le \frac{1}{n_k} \)，我们得到

```
\(\lim_{k \to +\infty} x_{n_k} = x.\)
```

最后，由于 \( f \) 是连续的，我们也有

```
\(\lim_{k \to +\infty} f(x_{n_k}) = f(x) = x.\)
```

仍需建立定理 A4.1。这是一个经典结果，值得进行演示。我们将首先在集合 \( C \) 为 \( \mathbb{R}^N \) 的闭单位球 \( B(0, 1) \) 的情况下演示布劳威尔定理。证明基于反证法。关键点是首先注意到

- (*) 如果 \( f : B(0, 1) \to B(0, 1) \) 是连续的且在 \( B(0, 1) \) 中没有不动点，那么我们可以构造一个连续映射 \( \varphi \)，使得 \( B(0, 1) \) 的像是球面 \( \mathbb{S}^{N-1} \)，并且 \( \varphi_{|\mathbb{S}^{N-1}} \) 是恒等变换。

接下来我们将证明，实际上不存在从球到球面的这样的连续映射。

我们因此假设 \( f : B(0, 1) \to B(0, 1) \) 是连续的且没有不动点。因此，\( x \mapsto |x - f(x)| \) 在紧集 \( B(0, 1) \) 上是连续的且严格为正。因此，存在 \( \epsilon > 0 \)，使得对所有 \( x \in B(0, 1) \) 都有 \( |x - f(x)| \ge \epsilon > 0 \)。我们寻找形式为

```
\(\varphi(x) = x - \tau(x)(x - f(x)), \quad \tau : B(0, 1) \to \mathbb{R}.\)
```

的 \( \varphi \)。

说 \( \varphi(x) \in \mathbb{S}^{N-1} \) 等同于要求

```
\(|x - \tau(x)(x - f(x))|^2 = 1 = |x|^2 - 2\tau(x)x \cdot (x - f(x)) + \tau(x)^2|x - f(x)|^2.\)
```

这个关系仅仅是关于 \(\tau(x)\) 的二次多项式方程。我们得到

```
\(\tau(x) = \frac{x \cdot (x - f(x)) - \sqrt{[x \cdot (x - f(x))]^2 + (1 - |x|^2)|x - f(x)|^2}}{|x - f(x)|^2}.\)
```

在这个表达式中，我们记

```
\(I(x) = |x \cdot (x - f(x))|^2 + (1 - |x|^2)|x - f(x)|^2\)
\(= |x - f(x)|^2 \left( \left| x - \frac{x - f(x)}{|x - f(x)|} \right|^2 + 1 - |x|^2 \right).\)
```

由于 \(x \in B(0,1)\)，这是两个正项之和，所以 \(I(x) \ge 0\)。事实上，\(I(x)\) 消失当且仅当 \(|x| = 1\) 且 \(x \cdot (x - f(x)) = |x|^2 - x \cdot f(x) = 0\)，即 \(x \in \mathbb{S}^{N-1}\) 且 \(x \cdot f(x) = 1\)。根据柯西-施瓦茨不等式，最后这个关系只有在 \(f(x)\) 与 \(x\) 共线时才可能，实际上即 \(f(x) = x\)，这被假设所排除。我们由此得出 \(I(x) > 0\)。同样，根据柯西-施瓦茨不等式，我们观察到 \(x \cdot (x - f(x)) = |x|^2 - x \cdot f(x) \ge 0\)。因此，根 \(\tau(x)\) 已被选择，使得对所有 \(x \in \mathbb{S}^{N-1}\) 都有 \(\varphi(x) = x\)。最后，\(\varphi\) 作为连续函数的复合而得到，因此也是连续函数。这证明了断言 (*)。我们还注意到，由于 \(|x - f(x)| \ge \epsilon\) 不消失且 \(z \mapsto |z|\) 在 \(\mathbb{R}^N \setminus B(0,\epsilon)\) 上是 \(C^1\) 类，所以 \(\varphi\) 是 \(C^1\) 类函数，而 \(f\) 是 \(C^1\) 类函数。

实际上，我们将满足于使用 \(C^1\) 类函数 \(f\)。为此，对于连续的 \(f\)，我们可以引用魏尔施特拉斯-斯特罗纳德定理来找到一个多项式 \(P_\epsilon\)，使得

```
\(\sup_{x \in B(0,1)} |f(x) - P_\epsilon(x)| \le \epsilon/2.\)
```

我们设

```
\(f_\epsilon(x) = \frac{P_\epsilon(x)}{1 + \epsilon/2},\)
```

这确实是一个 \(C^1\) 类函数（甚至是 \(C^\infty\)）。此外，我们有 \(|f_\epsilon(x)| \le \frac{1}{1+\epsilon/2}|f(x)| + \frac{|P_\epsilon(x) - f(x)|}{1+\epsilon/2} \le \frac{1}{1+\epsilon/2} + \frac{\epsilon/2}{1+\epsilon/2} = 1\)；\(f_\epsilon(B(0,1)) \subset B(0,1)\)。最后，\(f_\epsilon\) 在 \(B(0,1)\) 中没有不动点，因为

```
\(|x - f_\epsilon(x)| = \left| x - f(x) + f_\epsilon(x) - \frac{f(x) + \epsilon/2}{1 + \epsilon/2} + \frac{f(x)}{1 + \epsilon/2} \right|\)
\(\ge |x - f(x)| - \frac{1}{1 + \epsilon/2}|P_\epsilon(x) - f(x)| - \frac{\epsilon/2}{1 + \epsilon/2}|f(x)|\)
\(\ge \epsilon - \frac{\epsilon/2}{1 + \epsilon/2} - \frac{\epsilon/2}{1 + \epsilon/2} = \frac{\epsilon^2}{2(1 + \epsilon/2)} > 0.\)
```

因此，不失一般性，我们可以假设 (*) 中涉及的函数都是 \(C^1\) 类。我们可以因此得出，(*) 导致矛盾，归功于以下引理，我们将提出一个受 [ROG 80] 启发的演示。

### 引理 A.4.1 – 不存在将 \(\mathbb{S}^{N-1}\) 的点保持不变的 \(C^1\) 类映射 \(\varphi : B(0, 1) \to \mathbb{S}^{N-1}\)。

### 证明. – 我们使用 *反证法*，假设存在这样的函数 \(\varphi\)。对于 \(\theta \in [0, 1]\)，我们将与 \(\varphi\) 关联以下函数：

\(\varphi_\theta : x \in B(0, 1) \longmapsto \varphi_\theta(x) = (1 - \theta)x + \theta\varphi(x)\)。

对于所有 \(\theta \in [0, 1]\)，该函数 \(\varphi_\theta\) 是一个 \(C^1\) 类映射，满足 \(\varphi_\theta(B(0, 1)) \subset B(0, 1)\)，并且对于所有 \(x \in \mathbb{S}^{N-1}\)，我们仍然有 \(\varphi_\theta(x) = x\)。由于 \(\varphi\) 是紧集 \(B(0, 1)\) 上的 \(C^1\) 类函数，我们可以定义

\(C = \sup_{z \in B(0,1)} \|\nabla \varphi(z)\| < \infty\)。

特别是，我们有

\(|\varphi(x) - \varphi(y)| \leq C|x - y|\)。

我们由此推断，\(\varphi_\theta\) 是单射，前提是 \(\theta \in [0, \theta_0[\)，且 \(\theta_0\) 足够小。确实，让我们假设 \(\varphi_\theta(x) = \varphi_\theta(y)\)；我们因此有

\((1 - \theta)(x - y) = \theta(\varphi(y) - \varphi(x))\)。

由此得出

\(|x - y| \leq \frac{C\theta}{1 - \theta}|x - y|\)。

因此，对于 \(0 \leq \theta < \theta_0\) 且 \(\theta_0 = \frac{1}{1+C}\)，这意味着 \(x = y\)。

我们还观察到

\(\nabla \varphi_\theta(x) = (1 - \theta)\mathbb{I} + \theta \nabla \varphi(x) = (1 - \theta) \left( \mathbb{I} + \frac{\theta}{1 - \theta} \nabla \varphi(x) \right)\)。[A4.1]

现在，不等式 \(\|\frac{\theta}{1-\theta}\nabla \varphi(x)\| \leq \frac{C\theta}{1-\theta} < 1\) 对于所有 \(0 \leq \theta < \theta_0\) 确保线性映射 \(\nabla \varphi_\theta(x) : h \in \mathbb{R}^N \mapsto \nabla \varphi_\theta(x)h \in \mathbb{R}^N\) 是可逆的\(^1\)。定理 1.8

1 \(\frac{1}{1-\theta} \sum_{k=0}^{\infty} (-1)^k \left( \frac{\theta}{1-\theta} \nabla \varphi(x) \right)^k\) 的逆

这使我们能够引入逆映射 \(\varphi_\theta^{-1}\)，它在开球 \(\mathscr{U}_\theta = \varphi_\theta(\tilde{B}(0, 1))\) 的像上定义且为 \(C^1\) 类，因此是一个包含在 \(\tilde{B}(0, 1)\) 中的开集。

我们现在将证明 \(\varphi_\theta\) 在 \(B(0, 1)\) 上是满射。根据定义，我们已经知道 \(\varphi_\theta(\mathbb{S}^{N-1}) = \mathbb{S}^{N-1}\)。仍需证明 \(\mathscr{U}_\theta = B(0, 1)\)。让我们假设存在 \(y_0 \in \tilde{B}(0, 1) \setminus \mathscr{U}_\theta\)。我们设定 \(y_1 \in \mathscr{U}_\theta \subset \tilde{B}(0, 1)\) 且

\(y(t) = ty_1 + (1-t)y_0\)。

由于 \(\tilde{B}(0, 1)\) 是凸的，对于所有 \(t \in [0, 1]\)，\(y(t) \in \tilde{B}(0, 1)\)，并且我们有

\(y(0) = y_0 \in \tilde{B}(0, 1) \setminus \mathscr{U}_\theta, \quad y(1) = y_1 \in \mathscr{U}_\theta\)。

我们设定

\(t_* = \sup \{ t \in [0, 1], y(t) \notin \mathscr{U}_\theta \}\)。

由于 \(\mathscr{U}_\theta\) 是开集，对于足够接近 1 的 \(t\)，我们知道 \(y(t) \in \mathscr{U}_\theta\)，因此 \(0 \le t_* < 1\)。我们考虑序列 \(t_n = t_* + 1/n\)。对于所有 \(n \in \mathbb{N} \setminus \{0\}\)，\(y_n = y(t_n) \in \mathscr{U}_\theta\)；因此，存在 \(x_n \in \tilde{B}(0, 1)\)，使得 \(\varphi_\theta(x_n) = y_n\)。序列 \((x_n)_{n \in \mathbb{N} \setminus \{0\}}\) 在 \(\mathbb{R}^N\) 中有界，根据玻尔查诺-魏尔斯特拉斯定理，我们可以从中提取一个收敛的子序列；我们记 \(\lim_{k \to \infty} x_{n_k} = x_* \in \tilde{B}(0, 1)\)。由于 \(\varphi_\theta\) 是连续的，我们得到

\(\lim_{k \to \infty} \varphi_\theta(x_{n_k}) = \varphi_\theta(x_*) = \lim_{k \to \infty} y_{n_k}\)。

因此，我们有

\(y_* = \lim_{k \to \infty} y_{n_k} = t_* y_1 + (1-t_*) y_0 = \varphi_\theta(x_*), \quad x_* \in B(0, 1), \quad y_* \in \tilde{B}(0, 1)\)。

我们不能有 \(|x_*| = 1\)，否则，由于球面被 \(\varphi_\theta\) 保持不变，我们将有 \(y_* \in \mathbb{S}^{N-1}\)，这与 \(y_* \in \tilde{B}(0, 1)\) 矛盾。因此，\(|x_*| < 1\)，这意味着 \(y_* \in \mathscr{U}_\theta\)。现在，\(\mathscr{U}_\theta\) 是开集，对于足够接近 \(t_*\) 的所有 \(t\)，点 \(y(t)\) 又在 \(\mathscr{U}_\theta\) 中，这与 \(t_*\) 的定义矛盾。我们从此讨论得出结论，\(\varphi_\theta\) 是所有 \(0 \le \theta < \theta_0\) 的 \(\tilde{B}(0, 1)\) 到 \(\tilde{B}(0, 1)\) 的 \(C^1\) 微分同胚。

我们现在引入量

\(\mathscr{V}(\theta) = \int_{B(0, 1)} \det(\nabla \varphi_\theta(x)) \, \mathrm{d}x\).





当 \(\theta = 0\) 时，\(\varphi_0\) 只是恒等变换。由此可见，当 \(\theta\) 接近 0 时，\(\det(\nabla \varphi_\theta(x)) > 0\)。我们进行变量变换 \(y = \varphi_\theta(x)\)。只要 \(0 \le \theta < \theta_0\)，当 \(x\) 描述球 \(B(0, 1)\) 时，新变量 \(y\) 仍然描述球 \(B(0, 1)\)，且有 \(dy = \det(\nabla \varphi_\theta(x)) dx\)。我们因此得到

\[
\mathscr{V}(\theta) = \int_{B(0,1)} dy = |B(0,1)|, \quad \text{for all } 0 \le \theta < \theta_0.
\]

回到 [A4.1]，我们注意到，对于固定的 \(x\)，\(\theta \mapsto \det(\nabla \varphi_\theta(x))\) 是次数至多为 \(N\) 的多项式。因此，\(\theta \mapsto \mathscr{V}(\theta)\) 也是一个多项式函数。我们刚刚看到，该函数在区间 \([0, \theta_0]\) 上是常数；因此它在整个 \([0, 1]\) 上都是常数：

\[
\mathscr{V}(\theta) = \int_{B(0,1)} dy = |B(0,1)|, \quad \text{for all } 0 \le \theta \le 1. \tag{A4.2}
\]

矛盾来自这样一个事实：\(\varphi_1 = \varphi\) 的值在单位球面上。确实，通过对关系式

\[
|\varphi_1(x)|^2 = 1
\]

求导，我们得到

\[
\nabla \varphi_1(x) \varphi_1(x) = 0,
\]

其中 \(\varphi_1(x) \neq 0\)，因为它是球面上的一个元素。换句话说，0 是矩阵 \(\nabla \varphi_1(x)\) 的一个特征值，\(\varphi_1(x)\) 为其对应的特征向量。特别是，这意味着 \(\det(\nabla \varphi_1(x)) = 0\)，从而 \(\mathscr{V}(1) = 0\)，这与 [A4.2] 矛盾。

我们可以直接将定理 A4.1 推广到 \(C\) 是 \(\mathbb{R}^N\) 中单位球 \(B(0, 1)\) 的同胚凸集的情况。通过用 \(h\) 表示同胚映射 \(C \to B(0, 1)\)，映射 \(g = h \circ f \circ h^{-1}\) 是从 \(B(0, 1)\) 到 \(B(0, 1)\) 的连续映射。因此它有一个不动点 \(y \in B(0, 1)\)，而 \(x = h^{-1}(y) \in C\) 是 \(f\) 的一个不动点。为了处理一般情况，我们必须使用以下结果。

### LEMMA A4.2

设 \(C\) 是 \(\mathbb{R}^N\) 的一个凸、紧、非空集合。那么，要么 \(C\) 退化为一个点，要么存在一个整数 \(M \le N\)，使得 \(C\) 与 \(\mathbb{R}^M\) 的单位球同胚。

### PROOF

我们注意到，一般来说，\(\mathbb{R}^N\) 的一个凸、闭、紧集并不与 \(\mathbb{R}^N\) 的单位球同胚，\(\mathbb{R}^2\) 中一条简单线段的反例即可说明这一点。当然，如果 \(C\) 退化为一个点，且 \(f\) 是 \(C\) 在 \(C\) 上的连续映射（!），那么 \(f\) 在 \(C\) 中有一个不动点。这种情况没有意义。接下来我们区分两种情况：要么 \(C^\circ \neq \emptyset\)，要么不是。

我们首先考虑 \(C^\circ \neq \emptyset\) 的情况。不失一般性，我们可以假设 \(0 \in C\)。存在 \(r, R > 0\)，使得

\[
B(0, r) \subset C \subset B(0, R)
\]

因为 \(C\) 的内部非空，且 \(C\) 是紧集，因此有界。我们引入映射（称为凸集 \(C\) 的测距）

\[
j : x \longmapsto \inf \left\{ t > 0, \frac{x}{t} \in C \right\}
\]

### 极限

\[
\frac{|x|}{R} \le j(x) \le \frac{|x|}{r}
\]

对所有 \(x \in \mathbb{R}^N\) 都成立。集合 \(C\) 由以下式式表征

\[
C = \{ x \in \mathbb{R}^N, j(x) \le 1 \}
\]

实际上，如果 \(x \in C\) 且 \(t \ge 1\)，则 \(x/t + (1 - 1/t) \times 0 \in C\)，因为 \(C\) 是凸集，\(0, x \in C\) 且 \(1/t \in [0, 1]\)。反之，如果 \(j(x) \le 1\)，我们可以找到一组实数序列 \((\alpha_n)_{n \in \mathbb{N}^*}\)，使得 \(\lim_{n \to \infty} \alpha_n = j(x)\) 且 \(x/\alpha_n \in C\)。我们因此写 \(x = \alpha_n \times \frac{x}{\alpha_n} + (1 - \alpha_n) \times 0\)。如果存在一个下标 \(n_0\) 使得 \(\alpha_{n_0} \le 1\)，那么这就证明了 \(x \in C\)。如果 \(\alpha_n\) 始终大于 1，则 \(j(x) = 1\) 且 \(\lim_{n \to \infty} \frac{x}{\alpha_n} = x \in C\)，因为假设 \(C\) 是闭集。现在让我们考虑两个点 \(x, y \in \mathbb{R}^N\)。我们假设 \(x/\alpha \in C\) 且 \(y/\beta \in C\)。因此，对于所有 \(0 \le \lambda \le 1\)，我们有 \(\frac{\lambda}{\alpha} + \frac{1-\lambda}{\beta} y \in C\)。特别地，当 \(\lambda = \frac{\beta}{\alpha+\beta}\) 时成立，此时 \(\frac{\lambda}{\alpha} = \frac{1-\lambda}{\beta}\)，该关系变为 \(\frac{1}{\alpha+\beta}(x+y) \in C\)。因此，对于所有 \(\alpha \ge j(x)\) 和 \(\beta \ge j(y)\)，我们有 \(\alpha + \beta \ge j(x+y)\)。由此我们推断 \(j\) 是次可加的

\[
j(x + y) \le j(x) + j(y)
\]

我们用 \(x + y = X, y = Y\) 来应用此结论：\(j(X) - j(Y) \le j(X - Y) \le \frac{|X-Y|}{r}\)。同样地，用 \(x + y = Y, x = X\)，我们有 \(j(Y) - j(X) \le j(Y - X) \le \frac{|X-Y|}{r}\)。通过结合这两个关系，我们得到 \(|j(X) - j(Y)| \le \frac{|X-Y|}{r}\)。因此，\(j\) 在 \(\mathbb{R}^N\) 上是连续的（事实上，它甚至是利普希茨连续的，并且我们注意到利普希茨常数依赖于 \(C\) 的内部非空这一事实，通过半径 \(r\) 体现）。配备了对 \(C\) 的这一表征后，我们设定

\[
\Phi : x \longmapsto \frac{j(x)}{|x|} x \quad \text{if } x \neq 0, \text{ and } 0 \text{ if not},
\]
\[
\Psi : y \longmapsto \frac{j(y)}{|y|} y \quad \text{if } y \neq 0, \text{ and } 0 \text{ if not},
\]

（我们已经看到，\(C\) 有界这一事实蕴含对于 \(y \neq 0\) 有 \(j(y) > 0\)）。我们很容易验证 \(\Psi(\Phi(x)) = x\) 且 \(\Phi(\Psi(y)) = y\)。此外，\(|\Phi(x)| = j(x)\)，因此 \(\Phi\) 将 \(C\) 映射到 \(\mathbb{R}^N\) 的球 \(B(0, 1)\) 中，而 \(j(\Psi(y)) = |y|\) 意味着 \(\Psi\) 将 \(B(0, 1)\) 映射到 \(C\) 中。最后，对于非零 \(x, x'\)，我们有

\[
|\Phi(x) - \Phi(x')| = \left| \frac{j(x)}{|x|} (x - x') + x' \left( \frac{j(x)}{|x|} - \frac{j(x')}{|x'|} \right) \right|
\]
\[
\le \frac{j(x)}{|x|} |x - x'| + |j(x) - j(x')| + \frac{j(x)}{|x|} \big| |x| - |x'| \big|
\]
\[
\le \frac{1}{r} |x - x'| + \frac{1}{r} |x - x'| + |x - x'|
\]

并且对于 \(x' = 0\)，\(|\Phi(x) - \Phi(0)| = j(x) \le \frac{1}{r} |x|\)。这证明了 \(\Phi\) 是连续的。类似的论证使我们能够建立 \(\Psi\) 的连续性。我们因此确实构造了 \(C\) 在 \(\mathbb{R}^N\) 的球 \(B(0, 1)\) 中的一个同胚，在 \(C \neq \emptyset\) 的情况下。

我们最后设想 \(C^\circ = \emptyset\) 的情况。在这种情况下，我们在 \(C\) 中找不到 \(N\) 个线性无关的向量，否则 \(C\) 将包含由零向量和这 \(N\) 个向量\(^2\) 生成的单纯形，该集合本身在 \(\mathbb{R}^N\) 中具有非空内部。此外，\(C\) 不退化为点 \(\{0\}\)，因此我们可以找到一个由 \(1 \le M < N\) 个非零线性无关的 \(C\) 中的向量组成的集合。因此凸集 \(C\) 包含由 \(0\) 和这些 \(M\) 个向量生成的单纯形。这个集合是在 \(\mathbb{R}^M\) 中具有非空内部的凸集。因此我们回到这个较低维度中的前面推理。

\(^2\) 如果我们将这 \(N\) 个向量写为 \(e_1, \dots, e_N\)，零向量写为 \(e_0\)，那么问题中的单纯形是点 \(x = \sum_{j=0}^N \lambda_j e_j\) 的集合，其中 \(0 \le \lambda_j \le 1\)，\(\sum_{j=0}^N \lambda_j = 1\)。

## 1 和 2 维中拉普拉斯算子的基本解

我们在 2.7 节中看到，算子 \(-\Delta\) 在 3 维中的基本解是 \(\frac{1}{4\pi}|x|\)。更一般地，我们寻求确定函数 \(x \mapsto E_N(x)\)，使得在 \(\mathbb{R}^N\) 上 \(-\Delta E_N = \delta(x = 0)\)。显然，由于狄拉克测度出现在这个定义中，我们必须使用弱导数的概念。

### A5.1. 1 维

函数 \(x \in \mathbb{R} \mapsto |x|\) 是在 0 处不可微（在通常意义上）的函数的原型。尽管如此，我们可以通过转置在弱意义下定义其导数：对于 \(\varphi \in C_c^\infty(\mathbb{R})\)，我们计算

\[
\int_{\mathbb{R}} |x| \varphi'(x) \, dx = \int_0^\infty x \varphi'(x) \, dx - \int_{-\infty}^0 x \varphi'(x) \, dx
\]

在每个区间 \([0, \infty[\) 和 \(]-\infty, 0]\) 上，我们可以分部积分，从而得到

\[
\begin{aligned}
\int_{\mathbb{R}} |x| \varphi'(x) \, dx &= -\int_0^\infty \varphi(x) \, dx + \int_{-\infty}^0 \varphi(x) \, dx \\
&= -\int_{\mathbb{R}} \text{sgn}(x) \varphi(x) \, dx.
\end{aligned}
\]

我们由此得出 \(\frac{d}{dx}|x| = \text{sgn}(x)\)，这里的导数理解为“在弱意义下”：

\[
\left\langle \frac{d}{dx}|x|, \varphi \right\rangle = -\int_{\mathbb{R}} |x| \varphi'(x) \, dx.
\]





（符合直觉，\( x \mapsto |x| \) 的导数在正 \( x \) 处为正，在负 \( x \) 处为负，这与该函数在每个区间上的单调性一致。）我们接下来继续这种方法，写成

$$
\int_{\mathbb{R}} |x| \psi''(x) \, dx = - \int_{\mathbb{R}} \text{sgn}(x)\psi'(x) \, dx
$$

这只是前一个公式与 \(\varphi = \psi'\) 的直接应用，其中我们取了 \(\psi \in C_c^\infty(\mathbb{R})\)。我们由此得到

$$
\int_{\mathbb{R}} |x| \psi''(x) \, dx = - \int_0^{\infty} \psi'(x) \, dx + \int_{-\infty}^0 \psi'(x) \, dx = 2\psi(0).
$$

由此我们得出，在一维中，\(-\frac{d^2}{dx^2}\) 的基本解是

$$
E_1(x) = -\frac{1}{2}|x|.
$$

### A5.2. 二维

我们注意到，\(x \in \mathbb{R}^2 \mapsto \ln(|x|)\) 在 \(\mathbb{R}^2\) 上局部可积。确实，对于所有 \(0 < R < \infty\)，转换为极坐标后，我们有

$$
\int_{|x| \le R} |\ln(|x|)| \, dx = 2\pi \int_0^R r |\ln(r)| \, dr < \infty,
$$

因为 \(\lim_{r \to 0} r \ln(r) = 0\)。因此，对于 \(\varphi \in C_c^\infty(\mathbb{R}^2)\)，我们可以自由地写成

$$
\int \ln(|x|) \Delta \varphi(x) \, dx = \lim_{\epsilon \to 0} \int_{|x| \ge \epsilon} \ln(|x|) \Delta \varphi(x) \, dx
$$

然后分部积分以得到

$$
\int \ln(|x|) \Delta \varphi(x) \, dx = \lim_{\epsilon \to 0} \left( - \int_{|x| \ge \epsilon} \frac{1}{|x|} \frac{x}{|x|} \cdot \nabla \varphi(x) \, dx + \int_{|x|=\epsilon} \ln(|x|) \nabla \varphi(x) \cdot \left( - \frac{x}{|x|} \right) d\sigma(x) \right)
$$

因为域 \(\{|y| > \epsilon\}\) 在点 \(x\) 处的外法向是 \(-\frac{x}{|x|}\)。现在，最后一个积分，我们将用 \(r_\epsilon\) 表示，可以通过变量变换

\( x = \epsilon(\cos(\theta), \sin(\theta)), \theta \in [0, 2\pi[, dx = \epsilon d\theta \)，参见 [GOU 11, Section 4.3]，重写为以下形式

$$
r_\epsilon = \int_{|x|=\epsilon} \ln(|x|) \nabla \varphi(x) \cdot \left( - \frac{x}{|x|} \right) d\sigma(x) \\
= -\epsilon \ln(\epsilon) \int_0^{2\pi} \nabla \varphi(\epsilon \cos(\theta), \epsilon \sin(\theta)) \cdot \begin{pmatrix} \cos(\theta) \\ \sin(\theta) \end{pmatrix} d\theta.
$$

由此我们推断出

$$
|r_\epsilon| \le \epsilon |\ln(\epsilon)| 2\pi \|\nabla \varphi\|_\infty
$$

因此

$$
\lim_{\epsilon \to 0} r_\epsilon = 0.
$$

此外，我们注意到 \( x \mapsto \frac{x}{|x|^2} \) 在 \(\{|x| > \epsilon\}\) 上可微，并且在这个域上，我们有

$$
\partial_{x_j} \left( \frac{x_i}{|x|^2} \right) = \frac{\delta_{ij}}{|x|^2} - 2 \frac{x_i x_j}{|x|^4}.
$$

通过分部积分，我们得到

$$
\begin{aligned}
\int_{|x|>\epsilon} \frac{x}{|x|^2} \cdot \nabla \varphi(x) dx &= \sum_{i=1}^2 \int_{|x|>\epsilon} \frac{x_i}{|x|^2} \partial_{x_i} \varphi(x) dx \\
&= \sum_{i=1}^2 \left( - \int_{|x|>\epsilon} \partial_{x_i} \left( \frac{x_i}{|x|^2} \right) \varphi(x) dx + \int_{|x|=\epsilon} \frac{x_i}{|x|^2} \varphi(x) \left( - \frac{x_i}{|x|} \right) d\sigma(x) \right) \\
&= - \int_{|x|>\epsilon} \left( \frac{2}{|x|^2} - 2 \frac{|x|^2}{|x|^4} \right) \varphi(x) dx - \int_{|x|=\epsilon} \frac{|x|^2}{|x|^3} \varphi(x) d\sigma(x) \\
&= 0 \\
&= - \frac{1}{\epsilon} \int_0^{2\pi} \varphi(\epsilon \cos(\theta), \epsilon \sin(\theta)) \epsilon d\theta.
\end{aligned}
$$

我们由此得到关系式

$$
\int \ln(|x|) \Delta \varphi(x) dx = \lim_{\epsilon \to 0} \left( \int_0^{2\pi} \varphi(\epsilon \cos(\theta), \epsilon \sin(\theta)) d\theta + r_\epsilon \right) = 2\pi \varphi(0).
$$

由此我们得出

$$
E_2(x) = - \frac{1}{2\pi} \ln(|x|).
$$

### A5.3. 高维

同样的技术使我们能够在 N > 2 维中获得以下一般公式：

$$
E_N(x) = \frac{\Gamma(N/2)}{2(N-2)\pi^{N/2}} \frac{1}{|x|^{N-2}}.
$$

特别是，我们注意到 \(-\Delta\) 的基本解在三维及更高维中是正值函数，在一维中为负，在二维中无定号。

# 参考文献

- [ABG 09] ABGRALL R., SHU C.W., “不连续加勒金方法残余分布方案的开发：标量情况”, Communications in Computational Physics, vol. 5, pp. 376–390, 2009.
- [ABG 10] ABGRALL R., “使用不连续单元计算可能非光滑流动的残余分布方法”, The Advances in Applied Mathematics and Mechanics, vol. 2, pp. 32–44, 2010.
- [AIN 04] AINSWORTH M., “高波数下hp版本有限元近似的离散色散关系”, SIAM Journal on Numerical Analysis, vol. 42, pp. 553–575, 2004.
- [ARN 87] ARNAUDIES, J.-M., FRAYSSE, H., “数学课程。代数”, Dunod, 1987.
- [ARN 88] ARNOLD V., 普通微分方程, 4th ed., MIR, Moscow, 1988.
- [AW 00] AW A., RASCLE M., “交通流二阶模型的复活”, SIAM Journal on Numerical Analysis, vol. 60, pp. 916–938, 2000.
- [BAT 15] BATEMAN H., “关于流体运动的一些近期研究”, Monthly Weather Review, vol. 43, pp. 163–170, 1915.
- [BEN 07] BENZONI-GAVAGE S., SERRE D., 多维双曲线偏微分方程, Oxford University Press, 2007.
- [BEN 10] BENZONI-GAVAGE S., 微积分与微分方程, Masson, 2010.
- [BOY 06] BOYER F., FABRIE P., 关于研究不可压缩粘性流体流动模型的分析要素, Springer-Verlag, Berlin, 2006.
- [BOY 12] BOYER F., “一般初始和边界值输运问题迎风有限体积方法的分析”, IMA Journal of Numerical Analysis, vol. 32, pp. 1404–1439, 2012.
- [BRÉ 05] BRÉZIS H., 泛函分析。理论与应用, Masson, 2005.
- [BRU 97] BRUNEAU C.H., FABRIE P., RASETARINERA P., “求解对流主导方程的精确有限差分方案”, International Journal for Numerical Methods in Fluids, vol. 24, pp. 69–183, 1997.
- [BUR 40] BURGERS J., “应用模型系统说明自由湍流统计理论的一些要点”, Proceedings of the Koninklijke Nederlandse Akademie van Wetenschappen, vol. 43, pp. 2–12, 1940.
- [CAL 09] CALVEZ V., LENUZZA N., OELTZ D. et al., “朊病毒聚集体感染性的尺寸分布依赖性”, Mathematical Biosciences, vol. 217, pp. 88–99, 2009.
- [CHA 48] CHALLIS J., “论声音速度”, Philosophical Magazine Series 3, vol. 32, pp. 494–499, 1848.
- [CHA 43] CHANDRASEKHAR S., “物理和天文学中的随机问题”, Reviews of Modern Physics, vol. 15, pp. 1–89, 1943.
- [CHA 12] CHATZIPANTELIDIS P., LAZAROV R., THOMÉE V., “抛物问题集总质量有限元方法的一些误差估计”, Mathematics of Computation, vol. 81, pp. 1–20, 2012.
- [CHE 95] CHEMIN J.Y., 不可压缩理想流体, SMF, 1995.
- [CHE 00] CHEN G. Q., RASCLE M., “双曲线守恒律弱熵解的初始层与唯一性”, Archive for Rational Mechanics and Analysis, vol. 153, pp. 205–220, 2000.
- [COU 28] COURANT R., FRIEDRICHS K., LEWY H., “数学物理偏差分方程”, Mathematische Annalen, vol. 100, pp. 32–74, 1928.
- [COU 99] COUDIÈRE Y., VILA J.P., VILLEDIEU P., “二维扩散对流问题有限体积方案的收敛率”, Mathematical Modelling and Numerical Analysis (M2AN), vol. 33, pp. 493–516, 1999.
- [COR 91] CORON F., PERTHAME B., “从动力学方程到流体方程的数值过渡”, SIAM Journal on Numerical Analysis, vol. 28, pp. 26–42, 1991.
- [CUS 98] CUSHING J.M., “结构种群动力学导论”, CBMS-NSF Regional Conference Series in Applied Mathematics, SIAM, 1998.
- [DAF 10] DAFERMOS C.M., 连续介质物理中的双曲线守恒律, 3rd ed., Springer-Verlag, Berlin, 2010.
- [DAU 84] DAUTRAY R., LIONS J.L., 科学与技术的数学分析与数值计算, Masson, 1984.
- [DE 04] DE LELLIS C., OTTO F., WESTDICKENBERG M., “Burgers方程的最小熵条件.” Quarterly of Applied Mathematics, vol. 62, pp. 687–700, 2004.
- [DEL 11] DELARUE F., LAGOUTIÈRE F., “输运方程迎风方案的概率分析”, Archive for Rational Mechanics and Analysis, vol. 199, pp. 229–268, 2011.
- [DES 86a] DESHPANDE S.M., “基于动理论的无粘可压缩流动新迎风方法”, AIAA 24th Aerospace Science Meeting, Nevada, USA, AIAA paper 86-0275, 6–9 January 1986.




- [DES 06b] DESHPANDE S.M., 《关于欧拉方程中麦克斯韦分布、对称形式和熵守恒》, 技术报告, NASA兰利研究中心, 弗吉尼亚州汉普顿, 1986.

- [DES 01] DESPRÉS B., LAGOUTIÈRE F., 《线性输运和可压缩气体动力学中接触不连续性捕获方案》, 科学计算杂志, 卷 16, 页 479–524, 2001.

- [DES 04a] DESPRÉS B., 《非笛卡尔网格上线性输运有限体积近似的显式先验估计》, SIAM数值分析杂志, 卷 42, 页 484–504, 2004.

- [DES 04b] DESPRÉS B., 《Lax定理与有限体积方案》, 计算数学, 卷 73, 页 1023–1234, 2004.

- [DOM 05] DOMELEVO K., OMNES P., 《近乎任意二维网格上拉普拉斯方程的有限体积方法》, 数学建模与数值分析(M2AN), 卷 39, 页 1203–1249, 2005.

- [ENF 73] ENFLO P., 《Banach空间逼近性的一个反例》, 数学年刊, 卷 130, 页 309–317, 1973.

- [EVA 92] EVANS L.C., GARIEPY R.F., 《测度论与函数的精细性质》, CRC出版社, 1992.

- [EVA 98] EVANS L.C., 《偏微分方程》, 数学研究生教材, 第19卷, 美国数学学会, 1998.

- [EYM 00] EYMARD R., GALLOUËT T., HERBIN R., 《有限体积方法》, 载于《数值分析手册》, 北荷兰出版社, 阿姆斯特丹, 2000.

- [FAI 92] FAILLE I., 《在二维不规则网格上求解椭圆方程的控制体积方法》, 应用力学与工程计算机方法, 卷 100, 页 275–290, 1992.

- [FRO 12] FROBENIUS G., 《关于非负元素矩阵》, 普鲁士科学院会议录, 1912.

- [GIG 85] GIGA Y., KOHN R.V., 《半线性热方程的渐近自相似爆破》, 纯粹与应用数学通报, 卷 38, 页 297–319, 1985.

- [GOD 91] GODLEWSKI E., RAVIART P.A., 《双曲守恒律系统》, 艾利斯出版社, 1991.

- [GOU 11] GOUDON T., 《积分. 勒贝格积分与泛函分析导论》, 艾利斯出版社, 2011.

- [GRE 06] GREER M., PULIO-MENJOUET L., WEBB G., 《朊病毒增殖动力学的数学分析》, 理论生物学杂志, 卷 242, 页 598–606, 2006.

- [HAR 65] HARLOW F., WELCH J.E., 《带自由表面流体时间相关粘性不可压缩流的数值计算》, 流体物理, 卷 8, 页 2182–2189, 1965.

- [HAR 84] HARTEN H., 《一类高分辨率全变化稳定有限差分方案》, SIAM数值分析杂志, 卷 21, 页 1–23, 1984.

- [HES 08] HESTHAVEN J.S., WARBURTON T., 《节点不连续加勒金方法: 算法、分析与应用》, 春季出版社, 2008.

- [HOP 50] HOPF E., 《偏微分方程 $u_t + u u_x = \mu u_{xx}$》, 纯粹与应用数学通报, 卷 3, 页 201–230, 1950.

- [HOR 90] HORN R.A., JOHNSON C.R., 《矩阵分析》, 剑桥大学出版社, 剑桥, 1990.

- [HOR 03] HORSTMANN D., 《从1970年至今：趋化中的Keller-Segel模型及其后果, I》, 德国数学家协会年报, 卷 105, 页 103–165, 2003.

- [HOR 04] HORSTMANN D., 《从1970年至今：趋化中的Keller-Segel模型及其后果, II》, 德国数学家协会年报, 卷 106, 页 51–69, 2004.

- [HUG 87] HUGONIOT H., 《关于运动在物体中尤其是在完美气体中的传播, I》, 理工学院期刊, 卷 57, 页 3–97, 1887.

- [HUG 89] HUGONIOT H., 《关于运动在物体中尤其是在完美气体中的传播, II》, 理工学院期刊, 卷 58, 页 1–125, 1889.

- [JÄG 92] JAGER W., LUCKHAUS S., 《关于模拟趋化的偏微分方程组解爆破的研究》, 美国数学学会汇刊, 卷 329, 页 819–824, 1992.

- [JOH 02] JOHNSTON H., LIU J.-G., 《基于局部压力边界条件的不可压缩流有限差分方案》, 计算物理学报, 卷 180, 页 120–154, 2002.

- [KEL 70] KELLER E., SEGEL L., 《将粘菌聚集的启动视为一种不稳定性》, 理论生物学杂志, 卷 26, 页 399–415, 1970.

- [KRU 70] KRUZHKOV S.N., 《多个自变量的一阶准线性方程》, 数学文集, 卷 123, 页 228–255, 1970.

- [KUZ 76] KUZNETCOV N.N., 《某些近似方法计算一阶准线性方程弱解的精度》, 计算数学与数学物理杂志, 卷 16, 页 1489–1502, 1976.

- [LAD 57] LADYZENSKAYA O.A., 《当“粘度系数”趋于零时, 对应抛物方程解的极限作为准线性双曲方程不连续解的构造》, 莫斯科数学学会论文集, 卷 6, 页 465–480, 1957.

- [LAS 04] LASCAUX P., THÉORAD R., 《应用于工程技术的矩阵数值分析》, 马松出版社, 2004.

- [LAX 54] LAX P.D., 《非线性双曲方程的弱解及其数值计算》, 纯粹与应用数学通报, 卷 7, 页 159–193, 1954.

- [LAX 57] LAX P.D., 《双曲守恒律系统. II》, 纯粹与应用数学通报, 卷 10, 页 537–566, 1957.

- [LAX 60] LAX P.D., WENDROFF B., 《守恒律系统》, 纯粹与应用数学通报, 卷 43, 页 217–237, 1960.

- [LAX 77] LE ROUX A.-Y., 《准线性方程的熵的数值概念》, 计算数学, 卷 31, 页 848–872, 1977.

- [LE 99] LE ROUX A.-Y., 《Hopf-Lax公式》, 课程讲义, 波尔多1大学, 1999.

- [LES 45] LESLIE P.H., 《某些人口数学中矩阵的应用》, 生物计量学, 卷 33, 页 183–212, 1945.

- [LES 48] LESLIE P.H., 《关于某些人口数学中矩阵应用的进一步说明》, 生物计量学, 卷 35, 页 213–245, 1948.

- [LIG 55] LIGHTHILL L.J., WHITHAM J.B., 《关于运动波II: 长途拥挤道路交通流理论》, 伦敦皇学会会刊. A系列, 卷 229, 页 317–345, 1955.

- [MAL 98] MALTHUS T.R., 《人口原理论及其对社会未来改良的影响》, J. Johnson出版社, 伦敦, 1798.

- [MER 98] MERLE F., ZAAG H., 《非线性热方程爆破速率和行为的最优估计》, 纯粹与应用数学通报, 卷 51, 页 139–196, 1998.

- [MER 07] MERLET B., VOVELLE J., 《有限体积方案的误差估计》, 数值数学, 卷 106, 页 129–155, 2007.

- [MER 0708] MERLET B., 《线性输运有限体积近似的L^\infty和L^2误差估计》, SIAM数值分析杂志, 卷 46, 页 124–150, 2007/08.

- [MIC 05] MICHEL P., 《广义相对熵原理与结构种群动态》, 博士论文, 巴黎-多菲内大学, 2005.

- [NEC 96] NECAS J., 《关于$W_p^k$中的等价范数及关于正式正型形式的强制性》, 高等数学研讨会, 蒙特利尔大学, 页 102–128, 1966.

- [OLE 57] OLEINIK O.A., 《非线性微分方程的不连续解》, 数学成功, 卷 12, 页 3–73, 1957.

- [OSG 98] OSGOOD W.F., 《关于不引入柯西-利普希茨条件证明微分方程dy/dx = f(x, y)解存在性的论证》, 数学与物理学月刊, 卷 9, 页 331–345, 1898.

- [PAN 94] PANOV E., 《具有可接受严格凸熵的一阶准线方程柯西问题解的唯一性》, 数学笔记, 卷 55, 页 116–129, 1994.

- [PER 02] PERTHAME B., 《守恒律的动力学公式》, 牛津大学出版社, 2002.

- [PER 07] PERRON O., 《矩阵理论》, 数学年鉴, 卷 64, 页 248–263, 1907.




- [PER 91] PERTHAME B., TADMOR E., “带有动力熵函数的标量守恒定律动力学方程”, 数学物理学通报, vol. 136, pp. 501–517, 1991.

- [PER 92] PERTHAME B., “可压缩欧拉方程一维和二维二阶玻尔兹曼格式”, SIAM数值分析期刊, vol. 29, pp. 1–19, 1992.

- [PER 96] PERRIN, D., “代数课程”, CAPES/Agrég数学丛书, Ellipses, 1996.

- [PRU 06] PRUSS J., PUIJO-MENJOUET L., WEBB G.F. et al., “朊病毒动力学模型分析”, 离散与连续动力系统 – B系列, vol. 6, pp. 215–225, 2006.

- [PUL 80] PULLIN D.I., “可压缩气体流动直接模拟方法”, 计算物理学期刊, vol. 34, pp. 231–244, 1980.

- [RAN 70] RANKINE W.J.M., “关于有限纵向扰动波的热力学理论”, 伦敦皇家学会哲学汇刊, vol. 160, pp. 277–288, 1870.

- [RAP 12] 外部数学集体教师资格认证评审团报告, 法国国家教育部, 2012.

- [RAS 95] RASCLE M., ZITI C., “某些趋化模型中的有限时间爆破”, 数学生物学期刊, vol. 33, pp. 388–414, 1995.

- [RIC 56] RICHARDS P.I., “高速公路上的冲击波”, 运筹学, vol. 4, pp. 42–51, 1956.

- [RIC 63] RICHTMYER R.D., 非定常流体动力学差分方法综述, 技术报告, 大气研究国家中心, 博尔德, 科罗拉多, 1963.

- [RIE 58/59] RIEMANN B., “关于有限振幅平面空气波的传播”, 哥廷根皇家科学院学报（数学班）, vol. 8, pp. 43–65, 1858/59.

- [ROG 80] ROGERS C.A., “布劳威尔不动点定理米尔诺证明的一个不那么奇怪的版本”, 美国数学月刊, vol. 87, pp. 525–527, 1980.

- [RUD 87] RUDIN W., 实分析与复分析, 麦格劳-希尔, 1987.

- [SAI 02] SAINT-RAYMOND J., “可微函数的局部反演与达布克斯性质”, Mathematika, vol. 49, pp. 141–158, 2002.

- [SAI 09] SAINT-RAYMOND L., 玻尔兹曼方程的流体极限, 施普林格, 2009.

- [SCH 90] SCHMIDT M., 科学人物，28幅肖像, Hermann, 1990.

- [SER 96a] SERRE D., 守恒定律系统。双曲性、熵与冲击波, Diderot, 1996.

- [SER 96b] SERRE D., 守恒定律系统。几何结构、振荡与混合问题, Diderot, 1996.

- [SER 01] SERRE D., 矩阵：理论与实践, Dunod, 2001.

- [STO 48] STOKES G.G., “声音理论中的一个困难”, 哲学杂志第3系列, vol. 33, pp. 349–356, 1848.

- [SZA 81] SZANKOWSKI A., “B(H)不具有逼近性质”, 数学年刊, vol. 147, pp. 89–108, 1981.

- [TAR 82] TARTAR L., 非线性分析专题, Publications Mathématiques d’Orsay, vol. 78.13, 巴黎南大学, 1982.

- [TAR 87] TARTAR L., “关于数值分析中使用的一个等价引理”, Calcolo, vol. 24, pp. 129–140, 1987.

- [THO 06] THOMÉE V., 抛物型问题的加勒金有限元方法, 第2版, 斯普林格-维拉格, 2006.

- [VAS 01] VASSEUR A., “多维标量守恒定律解的强迹”, 合理力学与分析档案, vol. 160, pp. 181–193, 2001.

- [WEI 85] WEISLER F.B., “非线性热方程的一个 \( L^\infty \) 爆破估计”, 纯粹与应用数学通讯, vol. 38, pp. 291–295, 1985.

- [WIN 46] WINTNER A., “关于逐次逼近的收敛性”, 美国数学杂志, vol. 68, pp. 13–19, 1946.

- [ZUI 02] ZULY C., 分布与偏微分方程要素, Dunod, 2002.

# Index

## A, C, D
- 算法
  - 箭-赫维茨, 258, 262
  - 下降, 35, 217
  - 梯度, 174, 222, 223, 235–237, 259, 413, 414
- 放大因子, 272, 278, 280, 304
- 爆破准则, 14
- 条件数, 93, 178, 224, 261, 262, 266, 410
- 条件
  - 新曼, 142, 152, 154, 164, 171, 172, 224–227
  - 非齐次狄利克雷, 171
- 数值格式收敛, 273
- 达朗贝尔公式, 345
- 基本解（拉普拉斯方程）, 218

## G, H, J
- 吉布斯现象, 213
- 汉密尔顿-雅可比方程, 381
- 乔丹-舍瓦利分解, 16, 17, 54, 60

## L, M, N
- 拉克斯准则, 375
- 拉格朗日乘数, 24, 25, 250, 256
- 引理
  - 塞亚, 201
  - 格朗壁, 15–16, 98, 108, 160, 334
  - 勒鲁-哈滕, 371
  - 内查斯, 246
  - 庞加莱（一般情况）, 165
  - 庞加莱（1D）, 150
- 光锥, 351, 352, 348, 349
- 质量凝聚, 283, 287
- 矩阵
  - 占优对角线, 173
  - 不可约, 71, 72
  - 雅可比, 19, 21, 40, 41, 104, 123, 142, 237, 238, 388
  - M., 99, 175, 278, 279, 281
  - 质量, 195, 282, 283, 289, 290
  - 原始, 57
  - 刚性, 195
- 极大解, 11–16
- 最大原理, 143, 146, 174
- 方法
  - 特征线, 295–299
  - 克兰克-尼科尔逊, 50, 80, 284
  - 霍因格伦, 299
  - 牛顿, 46–49
  - 射击, 148–149, 160–162
  - 单调通量, 368–369

## P, R, S
- 皮卡德迭代, 8
- 泊肃叶流, 239, 240
- 幂法, 51, 73, 77, 78
- 朗金-休格奥尼关系, 359–362
- 鞍点, 256, 257
- 格式
  - 克兰克-尼科尔逊, 50, 78, 110, 279, 287, 288
  - 拉克斯-弗里德里希斯, 307–316, 354, 373–376, 383, 387
  - 拉克斯-温德罗夫, 308–316, 375, 376
  - 鲁萨诺夫, 366, 390, 391
  - 迎风, 299–306, 310–319, 374–376
  - 维莱特, 124
- 半单特征值, 17–19, 75, 275
- 稳定性（冯·诺依曼分析）, 269

## T, U
- 泰勒展开, 111, 177, 319
- 定理
  - 班纳赫, 2
  - 布劳威尔, 23
  - 柯西-佩亚诺, 7, 8
  - 隐函数, 21, 24, 41, 42, 124
  - 反函数, 21–24
  - 奥古德, 8
  - 佩龙-弗罗本尼乌斯, 51–77
  - 皮卡德-林德勒夫（一般情况）, 1, 5, 21
  - 皮卡德-林德勒夫（全局利普希茨情况）, 1, 5, 21
  - 舒德, 158
- 变换
  - 霍普夫-科尔, 364
  - 勒让德, 381
- 乌泽迭代算法, 259

# ISTE数学与统计学其他书目

## 2016
- CELANT Giorgio, BRONIATOWSKI Michel
  最优设计的插值与外推 1

- CHIASSERINI Carla Fabiana, GRIBAUDO Marco, MANINI Daniele
  无线通信系统解析建模（计算机科学与电信网络随机模型丛书 – 第1卷）

- KERN Michel
  逆问题数值方法

- RYKOV Vladimir
  工程系统与技术风险的可靠性
  生存分析与可靠性随机模型丛书 – 第1卷

## 2015
- DE SAPORTA Benoîte, DUFOUR François, ZHANG Huilong
  分段确定性马可夫过程模拟与优化数值方法

- DEVOLDER Pierre, JANSSEN Jacques, MANCA Raimondo
  基础随机过程

- LE GAT Yves
  基于尤尔过程的重复事件建模
  （可靠性数学模型与方法丛书 – 第2卷）

## 2014
- COOKE Roger M., NIEBOER Daan, MISIEWICZ Jolanta
  厚尾分布：数据、诊断与依赖
  （可靠性数学模型与方法丛书 – 第1卷）

- MACKEVIČIUS Vigirdas
  积分与测度：从相当简单到相当复杂

- PASCHOS Vangelis Th
  组合优化 – 3卷本系列 – 第2版
  组合优化概念 / 概念与基础 – 第1卷
  组合优化范式 – 第2卷
  组合优化应用 – 第3卷

## 2013
- COUALILLIER Vincent, GÉRVILLE-RÊCHE Léo, HUBER Catherine, LIMNIOS Nikolaos, MESBAH Mounir
  可靠性与生存分析统计模型与方法

- JANSSEN Jacques, MANCA Oronzio, MANCA Raimondo
  从工程到金融的应用扩散过程

- SERICOLA Bruno
  马尔可夫链：理论、算法与应用

## 2012
- BOSQ Denis
  数理统计与随机过程

- CHRISTENSEN Karl Bang, KREINER Svend, MESBAH Mounir
  健康中的拉斯奇模型

- DEVOLDER Pierre, JANSSEN Jacques, MANCA Raimondo
  养老基金随机方法





## 2011

- MACKEVIČIUS Vigirdas
  随机分析导论：积分与微分方程

- MAHJOUB Ridha
  组合优化最新进展 – ISCO2010

- RAYNAUD Hervé, ARROW Kenneth
  管理逻辑

## 2010

- BAGDONAVIČIUS Vilijandas, KRUOPIS Julius, NIKULIN Mikhail
  删失数据非参数检验

- BAGDONAVIČIUS Vilijandas, KRUOPIS Julius, NIKULIN Mikhail
  完整数据非参数检验

- IOSIFESCU Marius et al.
  随机模型导论

- VASSILIOU PCG
  应用随机金融中的离散时间资产定价模型

## 2008

- ANISIMOV Vladimir
  排队模型中的切换过程

- FICHE Georges, HÉBUTERNE Gérard
  工程数学

- HUBER Catherine, LIMNIOS Nikolaos et al.
  生存分析、可靠性和生活质量中的数学方法

- JANSSEN Jacques, MANCA Raimondo, VOLPE Ernesto
  数学金融

## 2007

- HARLAMOV Boris
  连续半马尔可夫过程

## 2006

- CLERC Maurice
  粒子群优化

本书为研究物理学、生命科学或工程领域的数值方程提供了数学基础。分析工具和算法被应用于大量相关示例，以展示最天真方法的困难和局限性。这些示例不仅提供了将数学陈述付诸实践的机会，而且还从数学角度详细探讨了建模问题。

第1章讨论常微分方程的求解，并概述其基本理论基础。还涵盖了经典方案的分析，各种稳定性概念主要通过生物系统的描述来阐述。第2章涉及椭圆边值问题的数值解，以及与优化相关的技术。最后一章专注于演化偏微分方程，探讨热方程和双曲问题的稳定性和一致性问题。

蒂埃里·古东是法国蔚蓝海岸大学（Inria, CNRS, LJAD）的高级研究科学家。他的研究主要源于对物理学中产生的偏微分方程的分析和数值模拟。

