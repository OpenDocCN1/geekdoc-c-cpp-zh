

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

