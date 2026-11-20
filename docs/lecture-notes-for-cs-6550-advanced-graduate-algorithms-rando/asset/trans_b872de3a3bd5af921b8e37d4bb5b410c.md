

## 第 9 单元

## 稀疏恢复

我们已经见过几种算法，它们维护一个不断演变的向量 $f$（经历 turnstile 更新）的小型线性草图，然后仅使用这个草图来回答关于 $f$ 的问题。当 $f$ 是任意的时，由于大小限制，这样的草图必然会丢弃 $f$ 中的大部分信息。然而，当 $f$ 本身只持有少量信息时——例如，最多有 $s$ 个非零坐标——询问这样的线性草图是否可以按需完全重建 $f$ 是合理的。这就是稀疏恢复问题。

稀疏恢复是一个重要的研究领域，最初在信号处理领域（尤其是图像获取问题）中被广泛研究，在那里它也被称为压缩感知和压缩采样。它与计算机科学和数学中的许多主题有联系 [GI10]。我们将关注问题的一个简洁版本，而不是最一般的版本。

## 9.1 问题

我们处于 turnstile 流模型中。流令牌的形式为 $(j, c)$，其中 $j \in [n]$ 且 $c \in \mathbb{Z}$，通常含义为 "$f_j \leftarrow f_j + c$"。净结果是构建一个频率向量 $f \in \mathbb{Z}^n$。我们需要对 $f$ 的各个条目可能有多大有一个界限，我们假设在任何时候都有 $\|f\|_\infty := \max_{j \in [n]} |f_j| \le M$。通常假设 $M = \text{poly}(n)$，因此 $\log M = O(\log n)$。

向量 $v = (v_1, \dots, v_n)$ 的支持定义为向量非零的索引集合：

$$ \text{supp } v = \{ j \in [n] : v_j \neq 0 \} . $$

我们说 $v$ 是 $s$-稀疏的，如果 $|\text{supp } v| \le s$，而基数 $|\text{supp } v|$ 被称为 $v$ 的稀疏度。

流式 $s$-稀疏恢复问题是在流到来时维护向量 $f$ 的草图 $y$，这样如果 $f$ 最终是 $s$-稀疏的，就可以从 $y$ 中恢复它，否则我们可以检测出非稀疏性。设想 $s \ll n$。我们希望草图大小“不大于” $s$ 太多，对环境维度 $n$ 的依赖仅为多对数级。

## 9.2 特例：1-稀疏恢复

一个重要的特例是 $s = 1$，即 1-稀疏恢复问题。让我们首先考虑问题的一个 *承诺* 版本，其中保证流产生的最终频率向量 $f$ 确实是 1-稀疏的。

为此，考虑以下非常简单的确定性算法：维护人口大小 $\ell$（看到的令牌净数）和所有看到的令牌值的频率加权和 $z$。换句话说，

\(\ell = \sum_{j=1}^n f_j; \quad z = \sum_{j=1}^n j f_j .\)

由于 \(f\) 是 1-稀疏的，\(f = \lambda e_i\) 对于某些 \(i \in [n]\) 和 \(\lambda \in \mathbb{Z}\)，其中 \(e_i\) 是标准基向量，在索引 \(i\) 处有 1 项，其他处为 0 项。因此，\(\ell = \lambda\) 和 \(z = i f_i = i \lambda\)。由此可知，我们可以使用

```
\(f = \begin{cases} \mathbf{0}, & \text{if } \ell = 0, \\ \ell e_{z/\ell}, & \text{otherwise.} \end{cases}\)
```

来恢复 \(f\)。

当然，在没有承诺的情况下，上述技术无法检测 \(f\) 是否确实是 1-稀疏的。

为了解决更一般的 1-稀疏检测和恢复问题，我们采用指纹的重要思想。非正式地说，指纹是将大对象映射到更小草图的随机映射，具有这样一个属性：两个不同的大对象很可能有不同的草图，就像两个不同的人很可能有不同的指纹一样。在计算机科学中，一种常用的技术是将大对象视为多项式，并使用该多项式的随机求值作为其指纹。

这些事件被纳入下面的算法中，该算法由有限域 \(\mathbb{F}\) 参数化，其大小影响最终的错误概率。如我们将看到，\(\mathbb{F}\) 的一个好选择是满足 \(n^2 < |\mathbb{F}| \le 2n^2\) 的一个域。我们知道我们总是可以找到一个有限域（实际上是一个素数域），其大小在此范围内。

```
Algorithm 14 Streaming 1-sparse detection and recovery
Initialize:
1: \((\ell, z, p) \leftarrow (0, 0, 0) \triangleright\) (population, sum, fingerprint)
2: \(r \leftarrow\) uniform random element of finite field \(\mathbb{F} \triangleright |\mathbb{F}|\) controls the error probability
Process (token \((j, c)\)):
3: \(\ell \leftarrow \ell + c\)
4: \(z \leftarrow z + cj\)
5: \(p \leftarrow p + cr^j\)
Output:
6: If \(z = p = 0\) then declare \(f = \mathbf{0} \triangleright\) very likely correct
7: else if \(z / \ell \notin [n]\) then declare \(\|f\|_0 > 1 \triangleright\) definitely correct
8: else if \(p \neq \ell r^{z/\ell}\) then declare \(\|f\|_0 > 1 \triangleright\) definitely correct
9: else
10: declare \(f = \ell e_{z/\ell} \triangleright\) very likely correct
```

## 9.3 分析：正确性、空间和时间

设 \(R\) 为初始化中选取的 \(r\) 的随机值。Algorithm 14 计算的 \(\ell\)、\(z\) 和 \(p\) 的最终值为

```
\(\ell = \sum_{j=1}^n f_j, \qquad (9.1)\)
\(z = \sum_{j=1}^n j f_j, \qquad (9.2)\)
\(p = \sum_{j=1}^n f_j R^j = q(R), \qquad (9.3)\)
```

其中 \( q(X) \in \mathbb{F}[X] \) 是多项式 \( q(X) = \sum_{j=1}^n f_j X^j \)。这个多项式 \( q(X) \) 自然地与向量 \( f \) 存在一一对应关系：多项式的系数对应向量中的条目。

考虑 \( f \) 确实是 1-稀疏的情况：假设 \( f = \lambda e_i \)。如前所述，我们有 \( \lambda = \ell \) 和 \( z = i\ell \)。因此，\( z/\ell = i \in [n] \) 和 \( p = f_i R^i = \ell R^i \)。在子情况 \( f = \mathbf{0} \) 中，这使得 \( p = 0 \)，算法根据第 6 行的逻辑给出正确输出。在子情况 \( \|f\|_0 = 1 \) 中，算法到达第 10 行，从而给出正确输出。总体而言，我们看到没有假阴性。

考虑 \( f \) 不是 1-稀疏的情况。那么，对于 \( R \) 的某些“坏”选择，Algorithm 14 可能会通过给出假阳性而出错。具体来说，当第 6 行中 \( \ell = z = p = 0 \) 时，或者 \( z/\ell \) 碰巧落在 \( [n] \) 中并且在第 8 行中 \( p = R^{z/\ell} \) 时，会发生错误。这些情况可以通过定义

\( i = \begin{cases} 0, & \text{if } \ell = z = 0 \text{ or } z/\ell \notin [n], \\ z/\ell, & \text{otherwise.} \end{cases} \)

来“巧妙”地结合。只有当 \( q(R) - \ell R^i = 0 \) 时，即只有当 \( R \) 是多项式 \( q(X) - \ell X^i \) 的根时，才会发生假阳性。后一个多项式的次数最多为 \( n \) 并且不是零多项式，因为 \( q(X) \) 至少有两个非零系数。回顾代数中的以下基本定理。

### 定理 9.3.1. 在任何域上，次数为 d 的非零多项式最多有 d 个根。

根据定理 9.3.1，\( q(X) - \ell X^i \) 最多有 \( n \) 个根。由于 \( R \) 从 \( \mathbb{F} \) 中均匀抽取，

\( \mathbb{P}\{\text{false positive}\} \le \frac{n}{|\mathbb{F}|} = O\left( \frac{1}{n^2} \right), \) (9.4)

通过选择满足 \( n^3 < |\mathbb{F}| \le 2n^3 \) 的 \( \mathbb{F} \)。

对于空间和时间成本分析，假设 \( |\mathbb{F}| = \Theta(n^3) \)。Algorithm 14 维护值 \( \ell, z, p \) 和 \( r \)。回顾在任何时候都有 \( \|f\|_\infty \le M \)。根据等式 (9.1) 和 (9.2)，\( |\ell| \le nM \) 和 \( |z| \le n^2 M \)；因此 \( \ell \) 和 \( z \) 最多占用 \( O(\log n + \log M) \) 位的空间。由于 \( p \) 和 \( r \) 位于 \( \mathbb{F} \) 中，它们最多占用 \( \log |\mathbb{F}| = O(\log n) \) 位的空间。总体而言，空间使用量为 \( O(\log n + \log M) \)，在标准（且合理的）假设 \( M = \text{poly}(n) \) 下，这是 \( \tilde{O}(1) \)。

进一步假设处理器的字长为 \( \Theta(\log n) \)。然后，通过使用平方乘法计算 \( r^i \)，处理每个令牌需要 \( O(\log n) \) 次算术运算，生成输出的后处理也是如此。我们已经证明了以下结果。

### 定理 9.3.2. 给定向量 \( f \in \mathbb{Z}^n \) 上的 turnstile 更新，其中 \( \|f\|_\infty = \text{poly}(n) \)，\( f \) 的 1-稀疏检测和恢复问题可以使用大小为 \( \tilde{O}(1) \) 的线性草图以 \( O(1/n) \) 的错误概率求解。草图可以在每个令牌 \( \tilde{O}(1) \) 时间内更新，最终输出可以从草图中在 \( \tilde{O}(1) \) 时间内计算出来。

## 9.4 一般情况：s-稀疏恢复

我们转向一般情况。设 \( s \ll n \) 为一个参数。我们希望在 \( \|f\|_0 \le s \) 时精确恢复向量 \( f \)，否则检测到 \( \|f\|_0 > s \)。我们的解决方案将使用上述 1-稀疏恢复草图作为黑盒数据结构，记为 \( \mathcal{D} \)。当 \( \mathcal{D} \) 的一个实例产生一个实际的 1-稀疏向量作为输出时，我们说它报告 _阳性_；否则，我们说它报告 _阴性_。请记住，没有假阴性，并且假阳性以 \( O(1/n) \) 的概率发生。

算法背后的基本思想是将宇宙 \( [n] \) 哈希到范围 \( [2s] \)，从而将输入流分割为 \( 2s \) 个子流，每个子流由哈希到特定目标的项组成。这个范围大小足以单独识别 \( f \) 中的任何特定项，导致包含该项的子流具有 1-稀疏频率向量。通过使用独立哈希重复此想法若干次，我们得到所需的结果。精确逻辑在下面的 Algorithm 15 中给出。

显然，该算法的空间使用量由 \( 2st \) 个 \( \mathcal{D} \) 的副本主导。代入 \( t \) 的值和我们之前对 \( \mathcal{D} \) 的空间界限，总体空间使用量为

\( O\left( s(\log s + \log \delta^{-1})(\log n + \log M) \right). \)

