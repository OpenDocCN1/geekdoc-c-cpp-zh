

证明。在 EA 中论证。(弱下降) 显而易见。

假设

$$ \lim_{w \to u} f(c, w) = \ell $$

对某个 \(\ell = 0, 1\)。

由 (4) 可知，要么 \(\exists z \forall u B(z, u, c)\)，要么 \(\exists x \forall y \neg A(x, y, c)\)。首先考虑 \(\exists z \forall u B(z, u, c)\) 的情况。则 \(\forall z \exists y \neg A(x, y, c)\)。故由 (7) 可知，要么 \(\forall b_0 B(s_0, b_0, c)\)，要么 \(\forall b_1 B(s_1(a_0, b_0), b_1, c)\)，其中 \(a_0, b_0\) 满足 \(A(t_0, a_0, c) \wedge \neg B(s_0, b_0, c)\)。

若 \(\forall b_0 B(s_0, b_0, c)\)，则对任意 \(w \ge \max\{t_0, s_0, y_0\}\) 有 \(f(c, w) = 0\)，其中 \(y_0 = \mu y . A(t_0, y, c)\)。故 \(\ell = 0\)。而且，当 \(w < \max\{t_0, s_0, y_0\}\) 时 \(f(c, w) = 1\)。

接下来假设 \(\forall b_1 B(s_1(a_0, b_0), b_1, c)\)，其中 \(a_0, b_0\) 为使 \(A(t_0, a_0, c) \wedge \neg B(s_0, b_0, c)\) 成立的最小值。令 \(a_1\) 表示使 \(A(t_1(a_0, b_0), a_1, c)\) 成立的最小 \(a_1\)。则对任意 \(w \ge \max\{a_0, b_0, a_1\}\) 有 \(f(c, w) = 0\)，故 \(\ell = 0\)。

现在考虑 \(w < \max\{a_0, b_0, a_1\}\)。则 \(f(c, w) = 0\) 当且仅当 \(\max\{t_0, s_0, a_0\} \le w < b_0\)。因此 \(\lambda w . f(c, w)\) 最多改变三次其值（当 \(\max\{t_0, s_0, a_0\} < b_0 < a_1\) 时）。

接下来考虑 \(\exists y \forall x \neg A(x, y, c)\) 的情况。则 \(\forall z \exists u \neg B(z, u, c)\)。若 \(\forall a_0 \neg A(t_0, a_0, c)\)，则对任意 \(w\) 有 \(f(c, w) = 1\)；若 \(\forall a_1 \neg A(t_1(a_0, b_0), a_1, c)\)，其中 \(a_0, b_0, b_1\) 为使 \(A(t_0, a_0, c) \wedge \neg B(s_0, b_0, c)\) 且 \(\neg B(s_1(a_0, b_0), b_1, c)\) 成立的最小值，则对任意 \(w \ge \max\{b_0, b_1\}\) 有 \(f(c, w) = 1\)。故 \(\ell = 1\)。

最后假设 \(\forall a_1 \neg A(t_1(a_0, b_0), a_1, c)\)，并考虑 \(w < \max\{b_0, b_1\}\)。则 \(f(c, w) = 0\) 当且仅当 \(\max\{t_0, s_0, a_0\} \le w < b_0\)。因此，在这种情况下 \(\lambda w . f(c, w)\) 最多改变两次其值。

在任何情况下，(reduction) 已被证明，且对任意 \(c\)，\(\lambda w . f(c, w)\) 最多改变 \(1 + 2r = 3\) 次（当 \(r = 1\) 时），即，

$$ \forall (w_0 < w_1 < \cdots < w_{1+2r}) \exists i \le 1 + 2r [f(c, w_i) = f(c, w_i + 1)]. $$

故 (lowering) 得证。

利用 H. Putnam 的结果（[7] 中的定理 2）和引理 12 得出

## 定理 13 假设 EA 证明

$$ \forall x \exists y A(x, y, c) \leftrightarrow \exists z \forall u B(z, u, c) $$

对无量词 \(A, B\) 成立。

则在 EA 中，\(\exists z \forall u B(z, u, c)\) 等价于 \(\Sigma^0_1\)-公式的布尔组合。

证明。（参见 [7]）。令 \(r\) 如 (6) 中所示。定义 \(\Sigma^0_1\) 公式 \(Y_k(c) (k \le 1+2r)\) 和 \(N_k(c)\) 为

\( Y_k(c) : \Leftrightarrow \exists w (w_0 < w_1 < \dots < w_{k-1}) \forall i < k [f(c, w_i) \neq f(c, w_i + 1) \wedge f(c, w_{k-1}) = 0] \)
\( N_k(c) : \Leftrightarrow \exists w (w_0 < w_1 < \dots < w_{k-1}) \forall i < k [f(c, w_i) \neq f(c, w_i + 1) \wedge f(c, w_{k-1}) = 1] \)

对 \(k > 0\)，且 \(Y_0(c) : \Leftrightarrow f(c, 0) = 0, N_0(c) : \Leftrightarrow f(c, 0) = 1\)。还令 \(N_{2r+2}(c) : \Leftrightarrow 0 = 1\)。

则 EA 证明

\( \exists z \forall u B(z, u, c) \leftrightarrow \bigvee \{ Y_k(c) \wedge \neg N_{k+1}(c) : k \le 1 + 2r \} \)。

如同定理 9、10 中所示，我们得到以下定理。

## 定理 14 假设 EA \( \vdash \exists z \forall u B(z, u, c) \) 对无量词 \(B\) 成立。则存在初等递归函数 \(f, h\) 和自然数 \(K < \omega\) 使得

- (弱下降) EA \( \vdash K > h(c, w) \ge h(c, w + 1) \)
- (降低) EA \( \vdash f(c, w) \neq f(c, w + 1) \rightarrow h(c, w) > h(c, w + 1) \)
- EA \( \vdash \lim_{w \to \infty} f(c, w) = z \rightarrow \forall u B(z, u, c) \)

## 定理 15 2-一致性 RFN\(_{\Pi_2^0}\)(EA) 在 PRA 中等价于：每个自然数 < \omega 的原始递归弱下降链都有极限，或者等价于：对于任何自然数 < \omega 的原始递归序列 \( \{h(c, w)\}_w \)，最小数 \( \min_w \{h(c, w) < w : w \in \omega \} \) 存在。

## 注记。

显然，定理 11、13 和 14 对 EA 的任何纯全称扩展都成立，例如 EA+CON(EA)、PRA。

## A. 嵌套极限存在规则

附录中的每个片段都是初等递归算术 EA 的扩展。

在 [2] 中，Beklemishev 和 Visser 给出了 \(I\Sigma^0_1\) 的 \(\Sigma^0_2\)-后果的优雅公理化，用于极限存在原则的推理规则 \((LimR)\)：

\(\frac{\exists m \forall n \ge m h(n+1) \le h(n)}{\exists m \forall n \ge m h(n) = h(m)} (LimR)\)

而且，未嵌套的 \((LimR)\) 应用被证明等价于 \(I\Pi_1\)（在 EA 上）。

这让我们想起 [5] 中另一种 \(I\Sigma^0_0\) 的 \(\Sigma^0_2\)-后果的公理化。即 \(I\Sigma^0_1\) 是 \(L\Sigma^{1}_{(-\infty)} = \bigcup_k L\Sigma^{(-k)}_1\) 的 \(\Sigma^0_1\) 保守扩展，其中 \(L\Sigma^{(k)}_1\) 表示模式

\(\exists x_1 \dots \exists x_k \theta(x_1, \dots, x_k) \rightarrow\)
\(\exists x_1 \dots \exists x_k \wedge_{i=1}^k [\exists \vec{y} \theta(x_1, \dots, x_i, \vec{y}) \wedge \forall z < x_i \forall \vec{y} \neg \theta(x_1, \dots, x_{i-1}, z, \vec{y})]\)

对无参数的 \(\theta \in \Sigma^0_0\)。

例如 \(L\Sigma^{(-1)}_1 = \text{EA}\) 且 \(L\Sigma^{(-1)}_1 = L\Sigma^{(-1)}_1 = \Pi\Pi_1\)。

在本附录中，我们表明 \(L\Sigma^{(k)}_1\) 等价于 \((LimR)\) 的 \(k\)-层嵌套应用。具体来说，令 \((LimR)^{(k)} \vdash\) 表示在 \((LimR)\) 的 \(k\)-层嵌套应用中的可导性：\((LimR)^{(0)} \vdash\) 无非是 EA \(\vdash\)，且如果 \((LimR)^{(k)} \vdash \exists m \forall n \ge m h(n+1) \le h(n)\)，则 \((LimR)^{(k+1)} \vdash \exists m \forall n \ge m h(n) = h(m)\)。

## 定理 16 \((LimR)^{(k)} \vdash \varphi \Leftrightarrow L\Sigma^{(k)}_1 \vdash \varphi\) 对任意 \(\varphi\) 成立。

这通过对 \(k\) 进行归纳来证明。证明是通过对 [2] 中证明的轻微修改得到的。

首先考虑

\((LimR)^{(k)} \vdash L\Sigma^{(-k)}_1\)。

令 \(<^{(k)}\) (\(k \ge 1\)) 表示自然数 \(k\)-元组上的字典序。同时，\((x_1, \dots, x_k)\) 表示 \(k\)-元组的初等递归双射编码及其逆 \((n)_i\) (\(1 \le i \le k\))。在以下内容中，上标 \((k)\) 被省略。

那么 \(L\Sigma^{(-k)}_1\) 表示：如果存在满足 \(\varphi(x) \equiv \theta((x)_1, \dots, (x)_k)\) 的 \(x\)，则存在关于 \(<^{(k)}\) 的这样最小的 \(x\)。

我们可以假设 EA 证明

\(\exists i [\forall j \neq i (x_j = y_j) \wedge x_i < y_i] \to \langle x_1, \dots, x_k \rangle < \langle y_1, \dots, y_k \rangle\) (8)

现在给定一个无参数的 \(\Delta^0_1\)-公式 \(\varphi(x_1, \dots, x_k, x_{k+1})\)，我们想要证明 \(LS_1^{(k)}\) 且 \(\theta \equiv \exists x_{k+1} \varphi\)。

如同 [2] 中一样，一些初等函数 \(g_1, g, h, h'\) 依次定义如下。

\(g_1(n) = \begin{cases} n & \text{若 } \forall y \le n \neg \varphi((y)_1, \dots, (y)_k, (y)_{k+1}) \\ \langle (y)_1, \dots, (y)_k \rangle \text{ 否则，其中 } y = \mu y \le n \varphi((y)_1, \dots, (y)_k, (y)_{k+1}) \end{cases}\)

\(g(n) = \begin{cases} \langle (n)_1, \dots, (n)_k \rangle & \text{若 } \exists u \le (n)_{k+1} \varphi((n)_1, \dots, (n)_k, u) \\ g_1(n) & \text{否则} \end{cases}\)

\(h(0) = g(0)\) 且

\(h(n+1) = \begin{cases} g(n+1) & \text{若 } \forall m, k \le n (k \neq m \to g(k) \neq g(m)) \\ g(n+1) & \text{若 } \exists m \le n (g(n+1) = g(m)) \text{ 且 } g(n+1) <^{(k)} h(n) \\ h(n) & \text{否则} \end{cases}\)

观察到 \(h(n) \le \max\{g(m) : m \le n\}\)，故 \(h\) 是初等的。

\(h'(x) = \begin{cases} h(x) & \text{若 } \exists m \le x \varphi((n)_1, \dots, (n)_k, (n)_{k+1}) \\ 0 & \text{否则} \end{cases}\)

则 EA 证明 \(h'\) 最终关于 \(<^{(k)}\) 单调递减：\(\exists m \forall n \ge m h'(n+1) <^{(k)} h'(n)\)。因此 \(h'_1(n) = (h'(n))_1\) 最终单调递减。故在 (LimR^{(1)}) 中有 \(\exists y_1 [y_1 = \lim_{x \to \infty} h'_1(x)]\)。

这反过来意味着 \(\langle (h'(n))_2, \dots, (h'(n))_k \rangle\) 最终关于 \(<^{(k-1)}\) 单调递减。因此 \(h'_2(n) = (h'(n))_2\) 在 (LimR^{(1)}) 中可证明地最终单调递减。故在 (LimR^{(2)}) 中有 \(\exists y_2 [y_2 = \lim_{x \to \infty} h'_2(x)]\)，依此类推。因此在 (LimR^{(k)}) 中有 \(\exists y [y = \lim_{x \to \infty} h'(x)]\)。

现在假设 \(\exists x_1 \dots \exists x_{k+1} \theta(x_1, \dots, x_k, x_{k+1})\)，我们如同 [2] 中一样看到 \(y = \lim_{x \to \infty} h'(x) = \lim_{x \to \infty} h(x)\)，且极限 \(y\) 是关于字典序 \(<^{(k)}\) 的 \(\{(x_1, \dots, x_k) : \exists x_{k+1} \theta(x_1, \dots, x_k, x_{k+1})\}\) 的最小值，如所期望。

接下来假设由归纳假设得

\(LS_1^{(k)} \vdash \exists m \forall n \ge m h(n+1) \le h(n)\)。

我们需要证明

\(LS_1^{(k+1)} \vdash \exists m \forall n \ge m h(n) = h(m)\)。

