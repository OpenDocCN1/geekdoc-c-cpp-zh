

```
if ∃i ∈ V : |B(i, 1/4)| ≥ n/4 then
    L' = B(i, 1/4)
else
    Pick o ∈ V to maximize |B(o, 4)|
    Pick random vector r
    Let L = {i ∈ V : r · (vi - vo) ≥ σ}, R = {i ∈ V : r · (vi - vo) ≤ -σ}
    Let L' = L, R' = R
    while ∃i ∈ L', j ∈ R' : d(i, j) ≤ Δ do
        L' ← L' - i; R' ← R' - j
    Sort i ∈ V by nondecreasing distance d(i, L') to get i1, ..., in
    return {i1, ..., ik} that minimizes min_{1≤k≤n-1} ρ({i1, ..., ik})
```

算法 15.1：用于均匀最稀疏切割问题向量规划松弛的舍入算法。

在陈述主定理之前，我们先定义几个术语，以便更容易地陈述定理。我们称 L 和 R 为 α-大集，若 |L| ≥ αn 且 |R| ≥ αn。在以下内容中，ω 将是我们稍后给出的某个常数。我们称 L 和 R 为 Δ-分离集，若对所有 i ∈ L 和 j ∈ R，d(i, j) ≥ Δ。我们需要以下引理。

## 引理 15.19：若不存在 i ∈ V 使得 |B(i, 1/4)| ≥ n/4，则以常数概率，L 和 R 是某个常数 α 的 α-大集。

我们将此引理的证明推迟到本节末尾；虽然它需要一些工作，但并不困难，也不是结果的核心难点所在。

现在我们陈述分析的核心技术定理。如前所述，该定理表明该算法以常数概率返回一个切割 S，使得 ρ(S) ≤ O(√log n) OPT。

## 定理 15.20：若 L 和 R 是 α-大集，则以常数概率，L' 和 R' 是 2/3-大集，且对于适当选择的常数 C，它们是 Δ-分离的，其中 Δ = C/√log n。

该定理的证明正是本书中最冗长、最复杂的部分，因此我们将循序渐进地推导。

我们首先证明，若 L' 和 R' 是某个常数 β 的 β-大集且 Δ-分离，则该算法的性能保证为 O(1/β²Δ)。

## 定理 15.21：给定 Δ = O(1) 和常数 β ≤ 1，假设要么存在 i ∈ V 使得 |B(i, 1/4)| ≥ n/4，要么集合 L' 和 R' 是 β-大集且 Δ-分离。那么算法 15.1 返回的均匀最稀疏切割问题的解的值最多为 O(1/β²Δ) OPT。

证明。我们首先声称，在定理的假设下，算法找到一个集合 L'，使得

\[
\sum_{i,j \in V} |d(i, L') - d(j, L')| \ge \Omega(\beta^2 n^2 \Delta).
\]

基于该声明，设 i1, ..., in 为按非递减距离 d(i, L') 排序的顶点序列。算法返回的解的值为 min_{1≤k≤n-1} ρ({i1, ..., ik})。令 Sk = {i1, ..., ik}，若 {i, j} ∩ S ≠ ∅ 则 χS(i, j) = 1，否则为 0。我们可以以类似于定理 15.5 证明中处理最稀疏切割问题的方式，对算法找到的解的代价进行界定：

\[
\min_{1 \le k \le n-1} \rho(S_k) = \min_{1 \le k \le n-1} \frac{\sum_{e \in \delta(S_k)} c_e}{|S_k||V - S_k|} = \min_{1 \le k \le n-1} \frac{\sum_{e \in E} c_e \chi_{\delta(S_k)}(e)}{\sum_{i,j \in V} \chi_{\delta(S_k)}(i,j)}.
\]

根据事实 1.10，我们有

\[
\begin{aligned}
\min_{1 \le k \le n-1} \frac{\sum_{e \in E} c_e \chi_{\delta(S_k)}(e)}{\sum_{i,j \in V} \chi_{\delta(S_k)}(i,j)} &\le \frac{\sum_{k=1}^{n-1} |d(i_{k+1}, L') - d(i_k, L')| \sum_{e \in E} c_e \chi_{\delta(S_k)}(e)}{\sum_{k=1}^{n-1} |d(i_{k+1}, L') - d(i_k, L')| \sum_{i,j \in V} \chi_{\delta(S_k)}(i,j)} \\
&= \frac{\sum_{k=1}^{n-1} \sum_{e \in E} c_e \chi_{\delta(S_k)}(e) |d(i_{k+1}, L') - d(i_k, L')|}{\sum_{k=1}^{n-1} \sum_{i,j \in V} \chi_{\delta(S_k)}(i,j) |d(i_{k+1}, L') - d(i_k, L')|} \\
&= \frac{\sum_{e=(i,j) \in E} c_e |d(i, L') - d(j, L')|}{\sum_{i,j \in V} |d(i, L') - d(j, L')|} \\
&\le \frac{\sum_{e=(i,j) \in E} c_e d(i,j)}{\Omega(\beta^2 n^2 \Delta)},
\end{aligned}
\]

其中不等式由分子中的三角不等式和分母中的声明得出。那么

\[
\frac{\sum_{e=(i,j) \in E} c_e d(i,j)}{\Omega(\beta^2 n^2 \Delta)} = O(1/\beta^2 \Delta) \frac{1}{n^2} \sum_{e=(i,j) \in E} c_e \|v_i - v_j\|^2 \le O(1/\beta^2 \Delta) \text{OPT},
\]

因为 \(\frac{1}{n^2} \sum_{e=(i,j) \in E} c_e \|v_i - v_j\|^2\) 是该问题向量规划松弛的目标函数。

我们现在需要证明该声明。若不存在 \(i \in V\) 使得 \(|B(i, \frac{1}{4})| \ge \frac{n}{4}\)，则根据假设 \(L'\) 和 \(R'\) 是 \(\beta\)-大集且 \(\Delta\)-分离。那么我们有

\[
\sum_{i,j \in V} |d(i, L') - d(j, L')| \ge \sum_{i \in L', j \in R'} |d(i, L') - d(j, L')| \ge |L'||R'|\Delta = \Omega(\beta^2 n^2 \Delta).
\]

现在假设存在 \(i' \in V\) 使得 \(|B(i', \frac{1}{4})| \ge \frac{n}{4}\)：算法设置 \(L' = B(i', \frac{1}{4})\)。根据向量规划的约束，我们知道 \(\sum_{i,j \in V} d(i,j) = \sum_{i,j \in V} \|v_i - v_j\|^2 = n^2\)。对任意 \(i \in V\)，存在某个 \(j \in L'\) 使得 \(d(i, L') = d(i, j)\)，因此 \(d(i, i') \le d(i, j) + d(j, i') \le d(i, L') + \frac{1}{4}\)。于是

\[
\begin{aligned}
n^2 = \sum_{i,j \in V} d(i,j) &\le \sum_{i,j \in V} (d(i, i') + d(i', j)) \\
&= 2n \sum_{i \in V} d(i, i') \\
&\le 2n \sum_{i \in V} \left(d(i, L') + \frac{1}{4}\right) \\
&= 2n \sum_{i \in V} d(i, L') + \frac{n^2}{2}.
\end{aligned}
\]

移项整理该不等式，我们得到

\[
\sum_{i \in V} d(i, L') = \sum_{i \notin L'} d(i, L') \ge \frac{n}{4}.
\]

那么

\[
\begin{aligned}
\sum_{i,j \in V} |d(i, L') - d(j, L')| &\ge \sum_{j \in L', i \notin L'} d(i, L') \\
&= |L'| \sum_{i \notin L'} d(i, L') \\
&\ge \frac{n}{4} \sum_{i \notin L'} d(i, L') \ge \frac{n^2}{16} = \Omega(\beta^2 n^2 \Delta),
\end{aligned}
\]

对 \(\Delta = O(1)\) 和常数 \(\beta \le 1\) 成立，从而证明了该声明。

以下推论直接由引理 15.19 和定理 15.20、15.21 得出。

## 推论 15.22：以常数概率，算法 15.1 返回一个集合 \(S\)，使得 \(\rho(S) \le O(\sqrt{\log n}) \text{OPT}\)。

我们现在开始着手证明定理 15.20。作为热身，我们将展示可以削弱结果，即获得 \(\Delta\)-分离集 \(L'\) 和 \(R'\)，其中 \(\Delta = C / \log n\) 而非 \(\Delta = C / \sqrt{\log n}\)。这意味着算法返回的解的值最多为 \(O(\log n) \text{OPT}\)。当然，我们已通过第 15.1 节的结果拥有一个均匀最稀疏切割问题的 \(O(\log n)\)-近似算法，但这将让我们初步了解 \(O(\sqrt{\log n})\) 性能保证证明背后的思想。根据引理 15.19，我们假设 \(L\) 和 \(R\) 是 \(\alpha\)-大集。那么对任意 \(i \in L, j \in R\)，根据 \(L\) 和 \(R\) 的定义，必有 \((v_i - v_j) \cdot r = (v_i - v_0) \cdot r + (v_0 - v_j) \cdot r \ge 2\sigma\)。然而，我们将展示，若 \(d(i, j) \le \Delta = C / \log n\)，则 \(i \in L\) 且 \(j \in R\) 的情况非常不可能，因为 \((v_i - v_j) \cdot r \ge 2\sigma\) 的概率为 \(e^{-2\sigma^2 / \|v_i - v_j\|^2} \le \frac{1}{n^2}\)（其中 \(C = \frac{2}{c^2} \sigma^2\)）。因此，以至少 \(1 - \frac{1}{n^{c-2}}\) 的概率，没有顶点对 \(i \in L\) 和 \(j \in R\) 被删除，从而 \(L'\) 和 \(R'\) 都是 \(\alpha\)-大集且 \(\Delta\)-分离。

要证明此结果，我们需要正态分布尾部的一个界。回顾正态分布 \(\mathcal{N}(0, 1)\) 的密度函数 \(p(x)\) 为

\[
p(x) = \frac{1}{\sqrt{2\pi}} e^{-x^2/2},
\]

其累积分布函数为 \(\Phi(x) = \int_{-\infty}^x p(s) ds\)。我们令 \(\overline{\Phi}(x) = 1 - \Phi(x) = \int_x^\infty p(s) ds\) 给出正态分布的尾部。那么我们有以下界。

## 引理 15.23：设 \(v \in \Re^n\) 为非零向量 \(v \neq 0\)。那么对于随机向量 \(r\) 和 \(\sigma \ge 0\)，

\[
\Pr[v \cdot r \ge \sigma] \le e^{-\frac{\sigma^2}{2\|v\|^2}}
\]

和

\[
\Pr[|v \cdot r| \le \sigma] \le \frac{2\sigma}{\|v\|}.
\]

证明。我们从事实 6.5 中回顾，\(\frac{v}{\|v\|} \cdot r\) 服从 \(\mathcal{N}(0, 1)\) 分布。因此

\[
\Pr[v \cdot r \ge \sigma] = \Pr\left[\frac{v}{\|v\|} \cdot r \ge \frac{\sigma}{\|v\|}\right] = \overline{\Phi}\left(\frac{\sigma}{\|v\|}\right).
\]

现在若 \(X\) 是服从 \(\mathcal{N}(0, 1)\) 分布的随机变量，则 \(\overline{\Phi}(t) = \Pr[X \ge t]\)。观察到，对 \(\lambda \ge 0\) 和 \(t \ge 0\)，\(\Pr[X \ge t] \le \Pr[e^{\lambda X} \ge e^{\lambda t}]\)，因为 \(X \ge t\) 蕴含 \(e^{\lambda X} \ge e^{\lambda t}\)。

