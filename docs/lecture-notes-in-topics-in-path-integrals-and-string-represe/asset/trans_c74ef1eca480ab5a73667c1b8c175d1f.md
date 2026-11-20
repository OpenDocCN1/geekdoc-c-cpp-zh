

如果 \( A^{-1} \notin \mathfrak{f}_1(\mathcal{M}) \)，当 \( E = \mathcal{M} \)，给定的希尔伯特空间，我们有

\(\int_{\mathcal{M} \cong \mathbb{R}^k} d^{\infty x} \mu(x) \cdot ||x||^2 = Tr_{\mathcal{M}}(A^{-1}) < \infty.\)

该结果为 \(\text{supp } d^{\infty x} \mu = \mathcal{M}\)（米尔诺斯定理）提供了另一个判据，当 \( E = \mathcal{M} \) 是希尔伯特空间时。

同样容易看出，如果

\(\int_{\mathcal{M}} ||x|| d^{\infty x} \mu(x) < \infty\)

那么傅里叶变换泛函

\( Z(j) = \int_{\mathcal{M}} e^{i(x, j)_{\mathcal{M}}} d^{\infty x} \mu(x) \)

在 \(\mathcal{M}\) 的范数拓扑中是连续的。

否则，如果 \( Z(j) \) 在原点 \( 0 \in \mathcal{M} \) 处不连续（不失一般性），那么存在序列 \(\{j_n\} \in \mathcal{M}\) 和 \(\delta > 0\)，使得 \(||j_n|| \to 0\) 且

\(\delta \le |Z(j_n) - 1| \le \int_{\mathcal{M}} |e^{i(x, j_n)_{\mathcal{M}}} - 1| d^{\infty x} \mu(x)\)
\(\le \int_{\mathcal{M}} (j_n, x) d^{\infty x} \mu(x)\)
\(\le ||j_n|| \left( \int_{\mathcal{M}} ||x|| d^{\infty x} \mu(x) \right) \to 0,\)

这与 \(\delta > 0\) 矛盾。

最后，让我们考虑从索博列夫空间 \(\mathcal{M}^{-2m}(\Omega)\) 到 \(\mathcal{M}^{2m}(\Omega)\) 的椭圆算子 \( B \)（带逆算子）。然后根据 Eq. (A-2) 给出的判据，如果

\(Tr_{L^2(\Omega)}[(I + \Delta)^{\frac{m}{2q}} B^{-1} (I + \Delta)^{\frac{m}{2q}}] < \infty,\)

我们将有下面写出的路径积分对于 \( x \in \mathcal{M}^{+2m}(\Omega) \) 和 \( j \in \mathcal{M}^{-2m}(\Omega) \) 是定义良好的。即

\(\exp(-\frac{1}{2}(j, B^{-1} j)_{L^2(\Omega)}) = \int_{\mathcal{M}^{+2m}(\Omega)} d_B \mu(x) \exp(i(x, j)_{L^2(\Omega)}).\)

根据索博列夫定理（意味着下面的嵌入是连续的，其中 \(\Omega \subseteq R^d\) 表示光滑域），如果 \(2m - \frac{d}{2} > \alpha\)，可以进一步将测度支持缩减到 \(\Omega\) 上的 Hölder \(\alpha\) 连续函数。

即，我们对索博列夫空间中某些路径积分样本连续性的著名维纳定理有一个简单的证明

\(\mathcal{M}^{2m}(\Omega) \subset C^{\alpha}(\Omega)\)

上述维纳定理对于在更高维空间 \( R^n \) 中构造数学严格的欧几里得路径积分的非平凡示例是基本的，因为根据勒贝格定理，正连续函数 \( V(x) \) 生成在 \(\{\mathcal{M}^{2m}(\Omega), d_B \mu(\varphi)\}\) 中可积的泛函是平凡的推论，形式如下

\(\exp \left\{ - \int_\Omega V(\varphi(x)) dx \right\} \in L^1(\mathcal{M}^{2m}(\Omega), d_B \mu(\varphi)).\) (A-8-b)

作为关于可分希尔伯特空间中柱测度的最后重要说明，让我们指出给读者，上述测度的支持总是在 \(\mathcal{M}\) 的范数拓扑中是一个 \(\sigma\)-紧集。为了看到这一结果，让我们考虑 \(\mathcal{M}\) 的一个给定稠密集，即 \(\{x_k\}_{k \in I^+}\)。让 \(\{\delta_k\}_{k \in I^+}\) 成为一个给定的正实数序列，且 \(\delta_k \to 0\)。让 \(\{\epsilon_n\}\) 成为另一个正实数序列，使得 \(\sum_{n=1}^\infty \epsilon_n < \varepsilon\)。现在可以直接看出 \(\mathcal{M} \subset \bigcup_{n=1}^\infty \overline{B(x_k, \delta_k)} \subset \mathcal{M}\) 并且因此 \(\limsup \mu\{\bigcup_{k=1}^n B(x_k, \delta_k)\} = \mu(\mathcal{M}) = 1\)。作为结果，对于每个 \(n\)，存在一个 \(k_n\)，使得 \(\mu\left(\bigcup_{k=1}^n B(x_k, \delta_k)\right) \ge 1 - \varepsilon\)。

现在集合 \(K_\mu = \bigcap_{n=1}^\infty \left[\bigcup_{k=n}^\infty B(x_k, \delta_k)\right]\) 是闭且全界的，因此它们是在 \(\mathcal{M}\) 中的紧集，且 \(\mu(\mathcal{M}) \ge 1 - \varepsilon\)。现在让我们选择 \(\varepsilon = \frac{1}{n}\) 和相关的紧集 \(\{K_{n,\mu}\}\)。让我们进一步考虑紧集 \(K_{n,\mu} = \bigcup_{p=1}^n K_{p,\mu}\)。我们有对于任何 \(n\)，\(K_{n,\mu} \subset K_{n+1,\mu}\) 且 \(\limsup \mu(K_{n,\mu}) = 1\)。所以，supp \(d\mu = \bigcup_{n=1}^\infty K_{n,\mu}\)，是 \(\mathcal{M}\) 的一个 \(\sigma\)-紧集。

我们现在考虑 \(\mathcal{M}\) 中一个可数的柱测度族 \(\{d\mu_n\}\)，对于任何 \(n \in I^+\) 满足链式包含关系

\(\text{supp } d\mu_n \subset \text{supp } d\mu_{n+1}.\)

现在可以直接看出紧集 \(\{\hat{K}_n^{(n)}\}\)，其中 supp \(d\mu_m = \bigcup_{n=1}^\infty \hat{K}_n^{(n)}\)，满足对于任何 \(m \in I^+\)，supp \(\{d\mu_m\} \subset \bigcup_{n=1}^\infty \hat{K}_n^{(n)}\)。

让我们考虑由该测度序列在任何紧集 \(\hat{K}_n^{(n)}\) 上的限制所诱导的泛函族。即

\(\mu_n \to L_n^{(n)}(f) = \int_{\hat{K}_n^{(n)}} f(x) \cdot d\mu_n(x).\) (A-8-c)

这里 \(f \in C_b(\hat{K}_n^{(n)})\)。注意上述所有在 \(\bigcup_{n=1}^\infty C_b(\hat{K}_n^{(n)})\) 中的泛函都由 1 界定。根据 Alaoglu-Bourbaki 定理，它们在 \(\left(\bigcup_{n=1}^\infty C_b(\hat{K}_n^{(n)})\right)^*\) 的弱*拓扑中形成一个紧集，因此存在一个子序列（或者更好的是整个序列）收敛到一个唯一的柱测度 \(\tilde{\mu}(x)\)。即

\(\lim_{n \to \infty} \int_{\mathcal{M}} f(x) d\mu_n(x) = \int_{\mathcal{M}} f(x) d\tilde{\mu}(x) \qquad \text{(A-8-d)}\)

对于任何 \(f \in \bigcup_{n=1}^\infty C_b(\tilde{K}^{(n)})\)。

## 8.5 附录 B

直接计算给出了 Eq. (A-1) 上积分算子的迹的以下表达式

\(\text{Tr}_{\tilde{K}} \{ \chi_\Omega [(-\Delta)^\alpha + \epsilon^2 \tilde{I}_R]^{-1} \chi_\Omega \} = \int_{-\infty}^{+\infty} \left\{ \int_{-\infty}^{+\infty} \left[ \frac{\tilde{\chi}_\Omega(k-p)\tilde{\chi}_\Omega(p-k)}{(p^{2\alpha} + \epsilon^2 \tilde{I}_R)} \right] dp \right\} dk,\qquad \text{(B-1)}\)

其中

\(\tilde{\chi}_\Omega(p) = \frac{1}{2\pi} \left\{ \int_{-\infty}^{+\infty} \chi_\Omega(x) e^{ipx} d^2x \right\}.\qquad \text{(B-2)}\)

由于根据 Parseval 定理

\(\int_{-\infty}^{+\infty} dk |\tilde{\chi}_\Omega(k-p)|^2 d^2k = \int_{-\infty}^{+\infty} |\chi_\Omega(x)|^2 d^2x = \text{vol}(\Omega)\qquad \text{(B-3)}\)

因此 Eq. (B-1) 中写出的结果是有效的。

本页故意留空

## 关于一类非线性克莱因-戈登波传播的严格遍历定理

我们通过柱测度、严格的数学路径积分以及著名的 Ruelle-Amrein-Georgescu-Enss (R.A.G.E.) 定理（关于自伴算子连续谱的刻画），对非线性克莱因-戈登经典波传播这一难题的遍历定理进行了完整的研究。

## 9.1 引言

在非线性波动的数值研究中，尤其是在二维情况下，最重要的现象之一是：压倒性多数的波动在系统的所有可能相空间中游荡，并且给予足够的时间，可以任意接近（但不完全重合）任何给定的初始条件 ([1])。

这一现象无疑表明，著名的庞加莱复现定理对于受非线性振动作用的有界域所表示的无穷维连续介质力学系统是成立的。

在这个复现现象的背景下，出现了一个基本问题，即关联非线性波动的时间平均的存在，这自然导向了非线性波方程无穷维不变测度的概念 ([1])，这是庞加莱复现定理所依赖的数学现象。

在本文中，我们旨在为多项式非线性和 Lipschitz 波动这一特殊类中著名遍历定理的有效性提供数学方法的严格证明。我们的方法完全基于先前用于研究动力系统的希尔伯特空间方法。

