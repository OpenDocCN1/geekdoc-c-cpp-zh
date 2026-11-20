

证明：简单不等式：由于 \(\pi(S) \leqslant 1/2\)，要接近 \(\pi\) 至少需要访问 \(\bar{S}\)。设定 \(X_0 \in S, X_0 \sim \pi\)，\(\Phi(S)\) 是 1 步内离开的概率，而 \(\frac{1}{\Phi(S)}\) 是离开 \(S\) 并访问 \(\bar{S}\) 的预期步数。

要给混合时间下界，找一个导纳差的集合 \(S\)。要给混合时间上界，证明对于每个 \(S \subset \Omega\)，导纳 \(\Phi(S) \geqslant 1/poly(n)\)。然而，它不如耦合给出的界那么紧。

现在，我们给出 *规范路径* 的定义如下。

### 定义 24.3
对于每一对 \(I, F \in \Omega\)，定义一条沿 \((\Omega, P)\) 中边的路径 \(\gamma_{IF}\)。\(\gamma_{IF}\) 是从 \(I \to F\) 的一系列转移。我们假设转移 \(M \to M' : P(M, M') = \frac{1}{|2E(G)|} = \frac{1}{2m}\)。

有多少条路径 \(\gamma_{IF}\) 经过边 \(T = M \to M'\)？

\(CP(T) = \{(I, F) : \gamma_{IF} \ni T\}\) 是经过 \(T\) 的路径集合

另外，我们可以通过以下方式定义其拥塞度：

\(\rho(T) = \frac{|CP(T)|}{|\Omega|}\)

和

\(\rho = \max_T \rho(T)\)。

### 引理 24.4
\(\Phi \geqslant \frac{1}{2m\rho}\)，其中 \(m = |E(G)|\)。

引理 24.4 蕴含 \(T_{mix} = O\left(m^2 \rho^2 \log(\frac{1}{\pi_{min}})\right)。下面我们给出引理 24.4 的证明。

**证明：** 固定 \(S \subset \Omega\)，其中 \(\pi(S) \leqslant 1/2\)，因此 \(|S| \leqslant |\bar{S}|\) 且 \(|\bar{S}| \geqslant \frac{|\Omega|}{2}\)。然后，我们对 \(|E(S, \bar{S})|\) 进行如下界定。共有 \(|S| \times |\bar{S}|\) 条路径，即满足 \(I \in S, F \in \bar{S}\) 的对 \((I, F)\)，并且每条路径在 \(\gamma_{IF}\) 上至少穿越一次 \(S \to \bar{S}\)。转移 \(T = S \to \bar{S} \in E(S, \bar{S})\) 被穿越的次数 \(\leqslant \rho|\Omega|\)。因此，\(|E(S, \bar{S})|\) 的界为

\(|E(S, \bar{S})| \geqslant \frac{|S| \cdot |\bar{S}|}{\rho \cdot |\Omega|} \geqslant \frac{|S|}{2\rho}\)

## 24.2.1 示例：超立方体上的随机游走

现在，我们考虑超立方体上的随机游走示例，其中状态空间为 \(\Omega = \{0, 1\}^n\)。

- 从 \(X_t \in \Omega\)，
  1. 从 \(\{1, \dots, n\}\) 中一致随机选择 \(i\)，并从 \(\{0, 1\}\) 中一致随机选择 \(b\)。
  2. 对于所有 \(j \neq i\)，\(X_{t+1}(j) = X_t(j)\)
  3. 设置 \(X_{t+1} = b\)

- 对于 \(I, F \in \Omega\)，
  - \(X_0 = I\)
  - 对 \(i = 1 \to n\)：
    - 将 \(X_i\) 从 \(I(i)\) 改为 \(F(i)\)

让我们考虑转移 \(T = X \to X'\)，它翻转第 \(i\) 位。设置 \(E = (I(1), \dots, I(i), F(i+1), \dots, F(n))\)。

### 声明 24.5
\(E : CP(T) \to \Omega\) 且 \(E\) 是单射，其中 \(CP(T) = \{(I, F) : \gamma_{IF} \ni T\}\)

证明：注意转移 \(T\) 在前 \(i-1\) 位上与 \(F\) 一致，在最后几位 \(i+1, \dots, n\) 上与 \(I\) 一致。因此，从 \(E\) 和 \(T\) 可以推断出 \(F\) 的所有位和 \(I\) 的所有位。换句话说，给定转移 \(X \to X'\)，我们可以得到 \(I(t)\) 和 \(F(t)\)。因此，\(E\) 是单射，且显然 \(E \in \Omega\)。

因此，\(|CP(T)| \le |\Omega|\)，所以 \(\rho = O(1)\)。此外，这意味着 \(\Phi \ge \Omega(\frac{1}{4})\)。最后，由于 \(\pi_{min} = 2^{-n}\)（在此问题中 \(m=n\)），\(T_{mix} = O(n^3)\)。注意，使用耦合，我们得到了混合时间的 \(O(n \log n)\) 界。

给定图 \(G=(V,E)\)

令 \(M(G)\) 为 \(G\) 的所有匹配（任意大小）

采样问题：从 \(\pi\)=uniform(\(M\)) 生成一个匹配。

计数问题：\(|M|\)（即匹配数量）的 FPRAS。

更难的问题（稍后）：\(\beta\)=完美匹配（对于二分图 \(G\)）

采样问题的马尔可夫链：

令 \(\Omega\) = M = 输入图 \(G\) 的所有匹配的集合。

从 \(X_t \in \Omega\)，
1. 从 \(E\) 中一致随机选择一条边 \(e=(v,w)\)。
2. 设置 \(X' = X_t \oplus e\)，即，\(X' = \begin{cases} X_t \cup e & \text{if } e \notin X_t \\ X_t \setminus e & \text{if } e \in X_t \end{cases}\)
3. 如果 \(X' \in \Omega\)，则以概率 1/2 设置 \(X_{t+1} = X'\)，否则设置 \(X_{t+1} = X_t\)。

这个马尔可夫链是 ergodic 的且对称的。

因此，\(\pi\) = uniform(\(\Omega\))。

稍后我们将展示对于所有 \(G\)，\(T_{mix} = \text{Poly}(n)\)。

让我们使用这个采样算法为计数问题设计一个 FPRAS。

对边 \(E = \{e_1, e_2, \dots, e_m\}\) 排序（任意顺序）

令 \(G_0 = G\)，对于 \(i > 0\)，令 \(G_i = G \setminus e_i\)（移除边 \(e_i\)）

因此，\(G_m\) = 空图，因此 \(|M(G_m)| = 1\)。

注意，

\(|M(G)| = \frac{|M(G_0)|}{|M(G_1)|} \times \frac{|M(G_1)|}{|M(G_2)|} \times \dots \times \frac{|M(G_{m-1})|}{|M(G_m)|}\)

令 \(\alpha_i = \frac{|M(G_i)|}{|M(G_{i-1})|}\)

那么，\(|M(G)| = \frac{1}{\alpha_1 \alpha_2 \dots \alpha_m}\)

注意，\(M(G_i) \subseteq M(G_{i-1})\)，因为 \(M \in M(G_i)\) 也在 \(M(G_{i-1})\) 中。

因此 \(\alpha_i \le 1\)。

此外，\(\alpha_i \ge 1/2\)，因为：

\(|M(G_{i-1}) \setminus M(G_i)| \le |M(G_i)|\)

通过映射 \(f: M(G_{i-1}) \setminus M(G_i) \to M(G_i)\)，其中 \(f(M) = M \setminus e_i\)。

因此，\(1/2 \le \alpha_i \le 1\)。

为了估计 \(\alpha_i = \frac{|M(G_i)|}{|M(G_{i-1})|}\)，
从 \(u_i\) 生成样本 \(M_1^i, \dots, M_k^i\)，
其中 \(||u_i - \pi_i|| \le \delta_i\)，
对于 \(\pi_i := \text{Uniform}(M(G_{i-1}))\)，
& \(\delta_i := \frac{\epsilon}{6m} \quad (\epsilon > 0 \text{ 是 } |M(G)| 的期望精度)\)

令 \(X_j^i = \begin{cases} 1 & \text{if } M_j^i \in M(G_i) \\ 0 & \text{if not} \end{cases}\)

注意，\(\alpha_i - \delta_i \le E[X_j^i] \le \alpha_i + \delta_i\)

因此，\(\alpha_i(1 - \frac{\epsilon}{3m}) \le E[X_j^i] \le \alpha_i(1 + \frac{\epsilon}{3m})\)

根据切比雪夫不等式，对于 \(k = O(\frac{m}{\epsilon^2})\)

\(N = \frac{1}{\overline{X_1} \overline{X_2} \cdots \overline{X_m}}\)，其中 \(\overline{X_i} = \frac{1}{k} \sum_{j=1}^k X_j^i\)

是 \(|M(G)|\) 的一个 FPRAS，概率 \(\ge 3/4\)
\((1+\epsilon)\)-近似。然后使用中位数/切尔诺夫界来提升。

## 如何证明匹配马尔可夫链的快速混合 ($T_{mix} = \text{Poly}(n)$)？

由 $(P, \Omega, \pi)\) 定义的马尔可夫链

图定义为：顶点 = \(\Omega\)，边 = \(\{M \to M' : P(M, M') > 0\}\)

导纳 = 归一化边扩张。

对于集合 \(S\)，其中 \(\pi(S) \le 1/2\)，\(\Phi(S) = Pr(X_{t+1} \notin S | X_t \in S, X_t \sim \pi) = \frac{\sum_{m \in S, m' \notin S} \pi(m)P(m, m')}{\pi(S)}\)

对于匹配的马尔可夫链，\(P(M, M') = \frac{1}{m}\) 且 \(\pi(m) = \frac{1}{|\Omega|}\)

因此，\(\Phi(S) = \frac{1}{m} \frac{\#E(S, \bar{S})}{|S|}\)

令 \(\Phi = \min_{S: \pi(S) \le 1/2} \Phi(S)\)

### 定理

\(T_{mix} = O\left(\frac{1}{\Phi^2} \log\left(\frac{1}{\pi_{min}}\right)\right)\)

简单不等式：由于 \(\pi(S) \le 1/2\)，要接近 \(\pi\) 至少需要访问 \(\bar{S}\)。

设置 \(X_0 \in S, X_0 \sim \pi\)。

那么 \(\Phi(S)\) 是 1 步内离开的概率，

& \(\frac{1}{\Phi(S)}\) 是离开 \(S\) 并访问 \(\bar{S}\) 的预期步数。

要给混合时间下界，找一个导纳差的集合 \(S\)。

要给混合时间上界，
证明对于每个 \(S \subset \Omega\)，导纳 \(\Phi(S) \ge \frac{1}{\text{Poly}(n)}\)。
它不如耦合给出的界那么紧。

### 规范路径

对于每一对 \(I, F \in \Omega\)，
定义一条沿 \((\Omega, P)\) 中边的路径 \(\gamma_{IF}\)。
假设 \(P(m, m') = \frac{1}{m} \quad \forall (m, m')\)，
& \(\pi = \text{uniform}(\Omega)\)。

对于边 \(T = M \to M'\)，
定义其拥塞度：
\(c_p(T) = |\{(I,F) : T \in \gamma_{IF}\}|\)，即经过 \(T\) 的路径数量。

令 \(p = \max_T \frac{c_p(T)}{|\Omega|}\)

### 引理：\(\Phi \ge \frac{1}{2mp}\)

证明：固定 \(S\)，其中 \(\pi(S) \le 1/2\)，因此 \(|S| \le |\bar{S}|\) 且

让我们界定 \(|E(S, \bar{S})|\)：\(|\bar{S}| \ge |S|/2\)

存在 \(|S| \times |\bar{S}|\) 对 \((I, F)\)，其中 \(I \in S\)，且 \(F \in \bar{S}\)

每条路径在 \(\gamma_{IF}\) 上至少穿越一次 \(S \to \bar{S}\)

每条边 \(e \in T = S \to \bar{S} \in E(S, \bar{S})\) 通过它的路径数 \(\le p|\Omega|\)

因此，\(|E(S, \bar{S})| \ge \frac{|S||\bar{S}|}{p|\Omega|} \ge \frac{|S|}{2p}\)

所以 \(|E(S, \bar{S})| \ge \frac{|S|}{2p}\)。

