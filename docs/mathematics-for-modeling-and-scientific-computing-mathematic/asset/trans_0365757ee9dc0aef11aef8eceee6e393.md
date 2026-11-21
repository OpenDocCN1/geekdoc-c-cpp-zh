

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

## 2.1.2. 辐射传输问题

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

### 2.1.2.1. 存在性下的唯一性

假设存在 \(H_0^1([0, 1])\) 中的两个解，我们将其记为 \(T\) 和 \(S\)。特别是，根据引理 2.1，这些函数是连续的。那么，我们有

\[
\sigma(T^4 - S^4) - \frac{d^2}{dx^2}(T - S) = 0,
\]

其中 \(T(0) = S(0) = 0 = T(1) = S(1)\)。我们乘以 \(T - S\) 并在 \([0, 1]\) 上积分以得到

\[
\sigma \int_0^1 (T^4 - S^4)(T - S) dx + \int_0^1 |\frac{d}{dx}(T - S)|^2 dx = 0.
\]

现在，\((T^4 - S^4)(T - S)\) 是一个非负量。由此可得 \(T(x) = S(x)\) 在 \([0, 1]\) 上几乎处处成立。

### 2.1.2.2. 先验估计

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

### 2.1.2.3. 解的存在性

我们构造 (2.11) 的一个解作为映射 \(\Phi : T \mapsto \mathscr{F}\) 的定点，其中 \(\mathscr{F}\) 是线性问题的解

\[
\sigma T^3 \mathscr{F} - \frac{\mathrm{d}^2}{\mathrm{d}x^2} \mathscr{F} = \sigma T_{\text{ref}}^4 \quad \text{当 } 0 < x < 1
\]

伴有 Dirichlet 边界条件。定点的存在性是关于 *紧映射* 的一般陈述的结果，详见附录 4。我们首先回顾以下定义。

**定义 2.1.** 设 \( E \) 和 \( F \) 为两个赋范向量空间。我们说一个（线性或非线性）映射 \( f : \mathcal{A} \subset E \to F \) 是 *紧的* 如果对于每个有界集 \( B \subset \mathcal{A} \)，\( f(B) \) 是 \( F \) 的一个紧集。换句话说，对于每个在 \( \mathcal{A} \) 中有界的序列 \( (x_n)_{n \in \mathbb{N}} \)，我们可以提取一个子序列 \( (x_{n_k})_{k \in \mathbb{N}} \)，使得 \( (f(x_{n_k}))_{k \in \mathbb{N}} \) 在 \( F \) 中收敛。

**定理 2.4** (Schauder 定理). 设 \( B \) 为赋范向量空间 \( E \) 中一个非空、凸、闭和有界的集合。此外，设 \( f : B \to B \) 为一个连续且紧的映射。那么，\( f \) 在 \( B \) 中有一个定点。

