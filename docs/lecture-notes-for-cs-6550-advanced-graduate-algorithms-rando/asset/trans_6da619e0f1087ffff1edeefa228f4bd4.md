

本节的核心结果是表明，对于任何度量，都存在扭曲相对较低的嵌入到 \(\ell_1\) 中。

## **定理 15.4:** 任何度量 \((V, d)\) 都可以以扭曲 \(O(\log n)\) 嵌入到 \(\ell_1\) 中，其中 \(n = |V|\)。而且，嵌入 \(f : V \to \mathbb{R}^{O(\log^2 n)}\) 可以在随机多项式时间内以高概率计算。

从某种意义上说，这个结果是最佳的。在练习 15.2 中，读者被要求证明存在无法以小于 \(\Omega(\log n)\) 扭曲嵌入到 \(\ell_1\) 中的距离度量。

为了展示定理 15.4 的一个应用，我们回顾在练习 8.6 中之前介绍的 *最稀疏切割问题*。在最稀疏切割问题中，给定一个无向图 \(G = (V, E)\)，所有 \(e \in E\) 的成本 \(c_e \ge 0\)，以及 \(k\) 对顶点 \(s_i, t_i\)，关联正整数需求 \(d_i\)。我们希望找到一组顶点 \(S\) 以最小化

\(\rho(S) \equiv \frac{\sum_{e \in \delta(S)} c_e}{\sum_{i: |S \cap \{s_i, t_i\}| = 1} d_i}.\)

也就是说，最稀疏切割问题寻找一个切割，以最小化切割中边的成本与切割分离的需求之和的比值。在练习中，读者被要求证明以下是该问题的 LP 松弛，并且可以在多项式时间内求解，其中 \(\mathcal{P}_i\) 是所有 \(s_i\)-\(t_i\) 路径的集合：

```
minimize \(\sum_{e \in E} c_e x_e\)
subject to \(\sum_{i=1}^k d_i y_i = 1,\)
\(\sum_{e \in P} x_e \ge y_i, \quad \forall P \in \mathcal{P}_i, 1 \le i \le k,\)
\(y_i \ge 0, \quad 1 \le i \le k,\)
\(x_e \ge 0, \quad \forall e \in E.\)
```

使用这个 LP 松弛，我们将在下面展示，可以通过定理 15.4 为最稀疏切割问题获得一个 \(O(\log n)\)-近似算法。

## **定理 15.5:** 最稀疏切割问题存在一个随机 \(O(\log n)\)-近似算法。

证明。为了看到这一点，假设我们有一个最稀疏切割问题 LP 松弛的最优解 \((x, y)\)。令 \(d_u(u, v)\) 为在图 \(G\) 中从 \(u\) 到 \(v\) 的最短路径，其中边 \(e\) 的长度为 \(x_e\)。根据定理 15.4，我们可以在随机多项式时间内获得一个嵌入 \(f : V \to \mathbb{R}^{O(\log^2 n)}\)，使得对于某个 \(r\)，对所有 \(u, v \in V\)，\(\|f(u) - f(v)\|_1 \le r \cdot O(\log n) \cdot d_u(u, v)\) 且 \(\|f(u) - f(v)\|_1 \ge r \cdot d_u(u, v)\)。根据引理 15.2，给定嵌入 \(f\)，我们可以在多项式时间内找到最多 \(O(n^2 \log n)\) 个非零 \(\lambda_S\)，使得对所有 \(u, v \in V\)，\(\|f(u) - f(v)\|_1 = \sum_{S \subseteq V} \lambda_S \delta_S(u, v)\)。令 \(S^*\) 为所有满足 \(\lambda_S > 0\) 的 \(S \subseteq V\) 上 \(\rho(S)\) 的最小值；即，

\(\rho(S^*) = \min_{S: \lambda_S > 0} \rho(S) = \min_{S: \lambda_S > 0} \frac{\sum_{e \in \delta(S)} c_e}{\sum_{i: |S \cap \{s_i, t_i\}| = 1} d_i}.\)

我们将证明 \(\rho(S^*) \le O(\log n) \text{ OPT}\)。注意，对于任何 \(S \subseteq V\)，\(\sum_{e \in \delta(S)} c_e = \sum_{e \in E} c_e \cdot \chi_{\delta(S)}(e)\) 且 \(\sum_{i:|S\cap\{s_i,t_i\}|=1} d_i = \sum_i d_i \cdot \chi_{\delta(S)}(s_i, t_i)\)。利用此以及事实 1.10，我们有

```
\begin{align*}
\rho(S^*) &= \min_{S:\lambda_S>0} \frac{\sum_{e \in \delta(S)} c_e}{\sum_{i:|S\cap\{s_i,t_i\}|=1} d_i} \\
&= \min_{S:\lambda_S>0} \frac{\sum_{e \in E} c_e \cdot \chi_{\delta(S)}(e)}{\sum_i d_i \cdot \chi_{\delta(S)}(s_i, t_i)} \\
\le \frac{\sum_{S \subseteq V} \lambda_S \sum_{e \in E} c_e \cdot \chi_{\delta(S)}(e)}{\sum_{S \subseteq V} \lambda_S \sum_{i=1}^k d_i \cdot \chi_{\delta(S)}(s_i, t_i)} \\
&= \frac{\sum_{e \in E} c_e \sum_{S \subseteq V} \lambda_S \chi_{\delta(S)}(e)}{\sum_{i=1}^k d_i \sum_{S \subseteq V} \lambda_S \chi_{\delta(S)}(s_i, t_i)} \\
&= \frac{\sum_{e=(u,v) \in E} c_e |f(u) - f(v)|_1}{\sum_{i=1}^k d_i \|f(s_i) - f(t_i)\|_1} \\
\le \frac{r \cdot O(\log n) \sum_{e=(u,v) \in E} c_e \cdot d_x(u, v)}{r \cdot \sum_{i=1}^k d_i \cdot d_x(s_i, t_i)},
\end{align*}
```

最后一个不等式是因为函数 \(f\) 将 \(d_x(u, v)\) 以扭曲 \(O(\log n)\) 嵌入到 \(\ell_1\) 中。然后注意到对于所有 \(e = (u, v) \in E\)，\(x_e \ge d_x(u, v)\)，并且根据 LP 约束，对所有 \(i\)，\(y_i \le d_x(s_i, t_i)\) 且 \(\sum_{i=1}^k d_i y_i = 1\)，我们有

```
\begin{align*}
\rho(S^*) \le O(\log n) \frac{\sum_{e=(u,v) \in E} c_e \cdot d_x(u, v)}{\sum_{i=1}^k d_i \cdot d_x(s_i, t_i)} \\
\le O(\log n) \frac{\sum_{e=(u,v) \in E} c_e x_e}{\sum_{i=1}^k d_i y_i} \\
= O(\log n) \sum_{e \in E} c_e x_e \\
\le O(\log n) \cdot \text{OPT}.
\end{align*}
```

如果回顾上面定理 15.5 的证明，我们可以观察到，我们并没有使用低扭曲嵌入所要求的所有属性。在性能保证的证明中，我们需要对于每条边 \(e = (u, v)\)，\(\|f(u) - f(v)\|_1 \le r \cdot O(\log n) d_x(u, v)\)，但我们只需要对于每个 \(i, 1 \le i \le k\)，\(\|f(s_i) - f(t_i)\|_1 \ge r \cdot d_x(s_i, t_i)\)。有了这个较弱的要求，我们可以证明可以获得定理 15.4 的一个稍强版本，从而获得一个更好的近似算法。特别是，我们可以获得以下内容。

## **定理 15.6:** 给定一个度量 \((V, d)\) 和 \(k\) 对杰出顶点，\(s_i, t_i \in V, 1 \le i \le k\)，我们可以在随机多项式时间内计算一个嵌入 \(f : V \to \Re^{O(\log^2 k)}\)，使得以高概率，对所有 \(u, v \in V\)，\(\|f(u) - f(v)\|_1 \le r \cdot O(\log k) \cdot d_{uv}\) 且对 \(1 \le i \le k\)，\(\|f(s_i) - f(t_i)\|_1 \ge r \cdot d_{s_i, t_i}\)。

请注意，这是定理 15.4 的一个推广，因为我们可以取 \(V\) 中的所有 \(\binom{n}{2}\) 对顶点作为 \(s_i\)-\(t_i\) 对，在这种情况下，定理 15.6 的陈述归结为定理 15.4 的陈述。

使用上面的定理，我们可以简单地通过重复定理 15.5 的分析来获得以下改进的近似算法。

## **推论 15.7:** 最稀疏切割问题存在一个随机 \(O(\log k)\)-近似算法。

我们现在转向定理 15.6 的证明。我们首先解释如何将度量 \((V, d)\) 映射到欧几里得空间中的点。为此，我们将使用 Fréchet 嵌入。给定 \((V, d)\) 和顶点集合 \(A \subseteq V\)，对每个 \(u \in V\) 定义 \(d(u, A) = \min_{a \in A} d(u, a)\)。

## **定义 15.8:** 给定一个度量空间 \((V, d)\) 和 \(p\) 个顶点子集 \(A_1, \dots, A_p\)，Fréchet 嵌入 \(f : V \to \Re^p\) 定义为

$f(u) = (d(u, A_1), d(u, A_2), \dots, d(u, A_p)) \in \Re^p$

对所有 \(u \in V\)。

Fréchet 嵌入有一个良好的性质，即给定集合 \(A_i\) 时很容易计算。也很容易证明，点之间的 \(\ell_1\) 距离最多是度量中原始距离的维度 \(p\) 倍。

## **引理 15.9:** 给定一个度量空间 \((V, d)\) 和上面定义的 Fréchet 嵌入 \(f : V \to \Re^p\)，对于任何 \(u, v \in V\)，\(\|f(u) - f(v)\|_1 \le p \cdot d_{uv}\)。

证明。对于任何 \(A \subseteq V\) 和任何 \(u, v \in V\)，令 \(w\) 为 \(A\) 中离 \(v\) 最近的点，使得 \(d(v, A) = d_{vw}\)。那么 \(d(u, A) \le d_{uw} \le d_{uv} + d_{vw} = d_{uv} + d(v, A)\)。类似地，\(d(v, A) \le d_{uw} + d(u, A)\)。因此 \(|d(u, A) - d(v, A)| \le d_{uv}\)。因此我们有

$\|f(u) - f(v)\|_1 = \sum_{j=1}^p |d(u, A_j) - d(v, A_j)| \le p \cdot d_{uv}.$

现在证明的核心问题是选择好的集合 \(A_j\)，使得嵌入中任何 \(s_i\)-\(t_i\) 对之间的距离是 \(s_i\) 到 \(t_i\) 距离的某个合理比例。我们将使用随机化选择 \(O(\log^2 k)\) 这样的集合，然后证明以高概率，嵌入中的 \(s_i\)-\(t_i\) 距离至少为 \(\Omega(\log k)d_{s_i, t_i}\)。通过设置 \(r = \Theta(\log k)\)，这将给出定理 15.6 的结果。证明的主要引理如下。

## **引理 15.10:** 给定一个带有 \(k\) 对杰出顶点 \(s_i, t_i \in V\) 的度量空间 \((V, d)\)，我们可以使用随机化选择 \(p = O(\log^2 k)\) 个集合 \(A_j \subseteq V\)，使得 Fréchet 嵌入 \(f : V \to \Re^p\) 以高概率给出对 \(1 \le i \le k\) 的 \(\|f(s_i) - f(t_i)\|_1 \ge \Omega(\log k) \cdot d_{s_i, t_i}\)。

证明。为了定义集合 \(A_\ell\)，令 \(T = \bigcup_{i=1}^k \{s_i, t_i\}\)。假设 \(|T|\) 是 2 的幂；如果不是，我们可以选择一些额外的 \(s_i\)-\(t_i\) 对并将它们添加到 \(T\) 中，直到它成为 2 的幂。令 \(\tau = \log_2(2k)\)，使得 \(|T| = 2k = 2^\tau\)。令 \(L = q \ln k\)，其中 \(q\) 是待定常数。然后我们通过从 \(T\) 中有放回地随机选择 \(2^{\tau-t} = 2k/2^t\) 个顶点来定义集合 \(A_{\ell t}\)，其中 \(\ell = 1, \dots, L\) 且 \(t = 1, \dots, \tau\)。我们将证明使用这些集合 \(A_{\ell t}\) 的 Fréchet 嵌入 \(f\) 具有所需的性质。请注意，我们已选择了 \(Lr = O(\log^2 k)\) 个集合，如所期望。

选择某个 \(i, 1 \le i \le k\)。我们将证明以高概率 \(\|f(s_i) - f(t_i)\|_1 \ge \Omega(Ld_{s_i, t_i}) = \Omega((\log k)d_{s_i, t_i})\)。然后这个不等式将以高概率对所有 \(i, 1 \le i \le k\) 成立。

我们定义以 \(u \in V\) 为中心、半径为 \(r\) 的闭球 \(B(u, r)\) 为 \(T\) 中距离 \(u\) 在 \(r\) 以内的顶点，即 \(B(u, r) = \{v \in T : d_{uv} \le r\}\)。开球 \(B^o(u, r)\) 是 \(T\) 中所有距离 \(u\) 严格小于 \(r\) 的顶点，即 \(B^o(u, r) = \{v \in T : d_{uv} < r\}\)。我们定义一组特定的距离 \(r_t\)，相对于顶点 \(s_i\) 和 \(t_i\)（对于任意的

