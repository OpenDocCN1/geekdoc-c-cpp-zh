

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

### 2.1.2.4. 射击法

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

### 2.1.2.5. 作为极小化问题的解释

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

