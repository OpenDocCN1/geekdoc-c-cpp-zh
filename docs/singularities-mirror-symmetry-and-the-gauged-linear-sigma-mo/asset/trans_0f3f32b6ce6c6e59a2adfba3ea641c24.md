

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

