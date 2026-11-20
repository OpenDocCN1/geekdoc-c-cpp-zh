

对于整数 \( p > 0 \)，令 \(\text{zeros}(p)\) 表示 \( p \) 的二进制表示以零结尾的个数。形式上，

\(\text{zeros}(p) = \max\{i : 2^i \text{ divides } p\}.\)

我们算法的关键成分是一个2-通用哈希族，这是一个非常重要的概念，将反复出现。如果你不熟悉这个概念，强烈建议先做练习2-1和2-2。一旦有了这个关键成分，我们的算法就非常简单。

```
Algorithm 3 The tidemark algorithm for the number of distinct elements
Initialize:
1: Choose a random hash function \( h: [n] \to [n] \) from a 2-universal family
2: \( z \leftarrow 0 \)
Process (token \( j \)):
3: if \(\text{zeros}(h(j)) > z\) then \( z \leftarrow \text{zeros}(h(j)) \)
Output: \( 2^{z+\frac{1}{2}} \)
```

这里的基本直觉是，我们期望 \( d \) 个不同的标记中有1个能命中 \(\text{zeros}(h(j)) \ge \log d\)，并且不期望任何标记能命中 \(\text{zeros}(h(j)) \gg \log d\)。因此，流中 \(\text{zeros}(h(j))\) 的最大值——也就是我们在 \( z \) 中维护的值——应该能很好地近似 \( \log d \)。我们现在来分析这一点。

## 2.3 算法估计的质量

形式上，对于每个 \( j \in [n] \) 和每个整数 \( r \ge 0 \)，令 \( X_{r,j} \) 为事件 "\(\text{zeros}(h(j)) \ge r\)" 的指示随机变量，并令 \( Y_r = \sum_{j:j>0} X_{r,j} \)。令 \( T \) 表示算法处理完流时 \( z \) 的值。显然，

\( Y_r > 0 \iff T \ge r. \) (2.1)

我们可以将上述事实重述如下（这将在以后有用）：

\( Y_r = 0 \iff T \le r - 1. \) (2.2)

由于 \( h(j) \) 在 \((\log n)\)-位字符串上均匀分布，我们有

\(\mathbb{E}X_{r,j} = \mathbb{P}\{\text{zeros}(h(j)) \ge r\} = \mathbb{P}\{2^r \text{ divides } h(j)\} = \frac{1}{2^r}.\)

我们现在按如下方式估计 \( Y_r \) 的期望和方差。下面公式 (2.3) 的第一步使用了随机变量 \(\{X_{r,j}\}_{j \in [n]}\) 的两两独立性，这源自 \( h \) 所来自的哈希族的2-通用性。

\(\mathbb{E}Y_r = \sum_{j:j>0} \mathbb{E}X_{r,j} = \frac{d}{2^r}.\)
\(\text{Var}Y_r = \sum_{j:j>0} \text{Var}X_{r,j} \le \sum_{j:j>0} \mathbb{E}(X_{r,j}^2) = \sum_{j:j>0} \mathbb{E}X_{r,j} = \frac{d}{2^r}.\) (2.3)

因此，分别使用马可夫不等式和切比雪夫不等式，我们有

\(\mathbb{P}\{Y_r > 0\} = \mathbb{P}\{Y_r \ge 1\} \le \frac{\mathbb{E}Y_r}{1} = \frac{d}{2^r}. \text{ 和 } \) (2.4)
\(\mathbb{P}\{Y_r = 0\} \le \mathbb{P}\{|Y_r - \mathbb{E}Y_r| \ge d/2^r\} \le \frac{\text{Var}Y_r}{(d/2^r)^2} \le \frac{2^r}{d}.\) (2.5)

令 \(\hat{d}\) 为算法输出的 \( d \) 的估计值。则 \(\hat{d} = 2^{T+\frac{1}{2}}\)。令 \( a \) 为满足 \( 2^{a+\frac{1}{2}} \ge 3d \) 的最小整数。使用公式 (2.1) 和 (2.4)，我们有

$$\mathbb{P} \left\{ \hat{d} \ge 3d \right\} = \mathbb{P} \{ T \ge a \} = \mathbb{P} \{ Y_a > 0 \} \le \frac{d}{2^a} \le \frac{\sqrt{2}}{3}.$$ (2.6)

同样，令 \( b \) 为满足 \( 2^{b+\frac{1}{2}} \le d/3 \) 的最大整数。使用公式 (2.2) 和 (2.5)，我们有

$$\mathbb{P} \left\{ \hat{d} \le d/3 \right\} = \mathbb{P} \{ T \le b \} = \mathbb{P} \{ Y_{b+1} = 0 \} \le \frac{2^{b+1}}{d} \le \frac{\sqrt{2}}{3}.$$ (2.7)

这些保证在两个方面较弱。首先，估计值 \(\hat{d}\) 仅与 \( d \) 处于“同一数量级”，并不是任意精确的近似。其次，公式 (2.6) 和 (2.7) 中的这些失败概率仅被相当大的 \(\sqrt{2}/3 \approx 47\%\) 所限制。当然，我们可以通过将上述常数“3”替换为更大的常数来使概率更小。但一个更好的主意，且不会进一步降低估计值 \(\hat{d}\) 的质量，是使用标准的“中位数技巧”，这个技巧将反复出现。

## 2.4 中位数技巧

想象并行运行 \( k \) 个此算法的副本，使用相互独立的随机哈希函数，并输出 \( k \) 个答案的中位数。如果这个中位数超过 \( 3d \)，那么至少 \( k/2 \) 个单独的答案必须超过 \( 3d \)，而我们只期望 \( k/3 \) 个答案超过 \( 3d \)。根据标准的切尔诺夫界，该事件的概率为 \( 2^{-\Omega(k)} \)。同样，中位数低于 \( d/3 \) 的概率也是 \( 2^{-\Omega(k)} \)。

选择 \( k = O(\log(1/\delta)) \)，我们可以使这两个概率之和最多为 \( \delta \)。这为 \( d \) 提供了一个 \( (O(1), \delta) \)-估计。稍后，我们将给出一个不同的算法，它将提供一个 \( (\epsilon, \delta) \)-估计，其中 \( \epsilon \to 0 \)。

原始算法需要 \( O(\log n) \) 位来存储（和计算）合适的哈希函数，以及 \( O(\log \log n) \) 更多位来存储 \( z \)。因此，这个最终算法使用的空间是 \( O(\log(1/\delta) \cdot \log n) \)。当我们用新算法重新攻克这个问题时，我们也将改进这个空间界限。

## 练习

这些练习旨在让你熟悉2-通用哈希族这一非常重要的概念，并为你提供此类族的构造性示例。

令 \( X \) 和 \( Y \) 为有限集，并令 \( Y^X \) 表示从 \( X \) 到 \( Y \) 的所有函数的集合。我们将把这些函数视为“哈希函数”[“哈希函数”一词没有正式含义；严格来说，应该说“哈希函数族”或“哈希族”，如我们在此所做。] 一个族 \( \mathscr{H} \subseteq Y^X \) 被称为2-通用，如果以下属性成立，其中 \( h \in_R \mathscr{H} \) 以均匀随机方式选取：

$$\forall x, x' \in X \forall y, y' \in Y \left( x \neq x' \to \mathbb{P}_h \{ h(x) = y \land h(x') = y' \} = \frac{1}{|Y|^2} \right).$$

我们将给出从集合 \( X = \{0, 1\}^n \) 到集合 \( Y = \{0, 1\}^k \)（其中 \( k \le n \)）的两个2-通用哈希族示例。

### 2.1

将 \( X \) 和 \( Y \) 的元素视为0/1项的列向量。对于矩阵 \( A \in \{0, 1\}^{k \times n} \) 和向量 \( b \in \{0, 1\}^k \)，定义函数 \( h_{A,b} : X \to Y \) 为 \( h_{A,b}(x) = Ax + b \)，其中所有加法和乘法都模2进行。

证明函数族 \( \mathscr{H} = \{ h_{A,b} : A \in \{0, 1\}^{k \times n}, b \in \{0, 1\}^k \} \) 是2-通用的。

### 2.2

使用任意双射（真正的任意：例如，双射不需要将字符串 \( 0^w \) 映射到 \( \mathbb{F}_{2^w} \) 的零元素）将 \( X \) 与有限域 \( \mathbb{F}_{2^w} \) 识别。对于元素 \( a, b \in X \)，定义函数 \( g_{a,b} : X \rightarrow Y \) 如下：

```
g_{a,b}(x) = rightmost k bits of f_{a,b}(x), where
f_{a,b}(x) = ax + b, with addition and multiplication performed in F_{2^w}.
```

证明函数族 \( \mathcal{G} = \{g_{a,b} : a, b \in \mathbb{F}_{2^w}\} \) 是2-通用的。在任何意义上，族 \( \mathcal{G} \) 比 \( \mathcal{H} \) 更好还是更差？为什么？

## 第3单元

## 不同元素的更好估计

### 3.1 问题

我们重新审视第2单元中的不同元素问题，在近似保证和空间使用方面给出一个更好的解决方案。我们也寻求良好的时间复杂度。因此，我们再次处于普通流模型中。我们有一个流 \( \sigma = (a_1, a_2, a_3, \dots, a_m) \)，其中每个 \( a_i \in [n] \)，这隐式地定义了一个频率向量 \( f = (f_1, \dots, f_n) \)。令 \( d = |\{j : f_j > 0\}| \) 为出现在 \( \sigma \) 中的不同元素的数量。我们想要一个对 \( d \) 的 \( (\epsilon, \delta) \)-近似（如定义0.2.1所述）。

### 3.2 BJKST算法

在本节中，我们介绍了被称为BJKST的算法，以作者的名字命名：Bar-Yossef, Jayram, Kumar, Sivakumar 和 Trevisan [BIK$^+$02]。提出该算法的原始论文实际上给出了三个算法，我们介绍的是其中的第三个（在某种意义上“最好”的）算法。下面的“zeros”记号与第2.2节中的相同。值 \( b \) 和 \( c \) 是通用常数，将根据对算法估计的所需保证稍后确定。

```
Algorithm 4 The BJKST algorithm for DISTINCT-ELEMENTS
Initialize:
1: Choose a random hash function \(h : [n] \rightarrow [n]\) from a 2-universal family
2: Choose a random hash function \(g : [n] \rightarrow [b\epsilon^{-4} \log^2 n]\) from a 2-universal family
3: \(z \leftarrow 0\)
4: \(B \leftarrow \varnothing\)
Process (token j):
5: if zeros(h(j)) \(\ge z\) then
6: \(B \leftarrow B \cup \{(g(j), zeros(h(j)))\}\)
7: while \(|B| \ge c/\epsilon^2\) do
8: \(z \leftarrow z + 1\)
9: shrink B by removing all \((\alpha, \beta)\) with \(\beta < z\)
Output: \(|B|2^z\)
```

直观地讲，这个算法是第2.2节中水位线算法的改进版。这一次，我们不是简单地跟踪流中 zeros(h(j)) 的最大值，而是试图确定桶 B 的大小，该桶由

