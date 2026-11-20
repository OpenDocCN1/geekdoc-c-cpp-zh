

估计器的工作原理如下。从流 \(\sigma\) 中均匀随机选取一个标记，即选取一个位置 \(j \in_R [m]\)。统计流的长度 \(m\) 以及从该点开始选定的标记 \(a_j\) 在流中出现的次数 \(r\)：\(r = |\{j' \ge j : a_{j'} = a_j\}|\)。基本估计器定义为 \(m(r^k - (r-1)^k)\)。

问题是，我们事先不知道 \(m\)，而且均匀随机选取一个标记需要一点技巧，如下面的伪代码所示。这种均匀随机选取流元素的巧妙方法称为水塘采样。

```
Algorithm 10 AMS basic estimator for frequency moments
Initialize:
1: \((m, r, a) \leftarrow (0, 0, 0)\)
Process (token \(j\)):
2: \(m \leftarrow m + 1\)
3: with probability \(1/m\) do
4:   \(a \leftarrow j\)
5:   \(r \leftarrow 0\)
6:   if \(j = a\) then
7:     \(r \leftarrow r + 1\)
Output: \(m(r^k - (r-1)^k)\)
```

该算法使用 \(O(\log m)\) 位来存储 \(m\) 和 \(r\)，再加上 \(\lceil \log n \rceil\) 位来存储标记 \(a\)，总空间占用为 \(O(\log m + \log n)\)。尽管它是为普通流模型提出的，但可以自然地推广到收银机模型。将此推广出来是一个很好的作业练习。

## 6.3 基本估计器的分析

首先，让我们同意该算法确实按上述方式计算 \(r\)。为了分析方便，可以将算法视为分两步从 \(\sigma\) 中选取一个随机标记，如下所示。

- 选取一个随机标记 \(value, a \in [n]\)，对每个 \(j \in [n]\)，\(\mathbb{P}\{a = j\} = f_j / m\)。
- 从 \(\sigma\) 中 \(a\) 的 \(f_a\) 次出现处均匀随机选取一个。

设 \(A\) 和 \(R\) 分别表示算法处理 \(\sigma\) 后 \(a\) 和 \(r\) 的（随机）值，并令 \(X\) 表示其输出。采用上述观点，令我们条件于事件 \(A = j\)，其中 \(j \in [n]\) 为某个特定值。在此条件下，\(R\) 等可能取值 \(\{1, \dots, f_j\}\) 中的任意一个，具体取决于算法选取了 \(j\) 的哪一次出现。因此，

\[
\mathbb{E}[X \mid A = j] = \mathbb{E}[m(R^k - (R-1)^k) \mid A = j] = \sum_{i=1}^{f_j} \frac{1}{f_j} m(i^k - (i-1)^k) = \frac{m}{f_j}(f_j^k - 0^k).
\]

根据全期望公式，

\[
\mathbb{E}X = \sum_{j=1}^n \mathbb{P}\{A = j\} \mathbb{E}[X \mid A = j] = \sum_{j=1}^n \frac{f_j}{m} \frac{m}{f_j} f_j^k = F_k.
\]

这表明 \(X\) 确实是 \(F_k\) 的无偏估计器。

接下来，我们将从上方界定 Var \(X\)。与之前一样计算期望，我们得到

\[
\text{Var } X \le \mathbb{E}X^2 = \sum_{j=1}^n \frac{f_j}{m} \sum_{i=1}^{f_j} \frac{1}{f_j} m^2(i^k - (i-1)^k)^2 = m \sum_{j=1}^n \sum_{i=1}^{f_j} \left( i^k - (i-1)^k \right)^2. \tag{6.2}
\]

根据均值定理（来自基础微积分），对于所有 $x \ge 1$，存在 $\xi(x) \in [x-1, x]$ 使得

\[
x^k - (x-1)^k = k\xi^{k-1} \le kx^{k-1},
\]

其中最后一步使用了 $k \ge 1$。在 (6.2) 中使用此界，我们得到

\[
\text{Var}X \le m \sum_{j=1}^n \sum_{i=1}^{f_j} ki^{k-1} \left( k - (i-1)^k \right)
\]
\[
\le m \sum_{j=1}^n k f_j^{k-1} \sum_{i=1}^{f_j} \left( k - (i-1)^k \right)
\]
\[
= m \sum_{j=1}^n k f_j^{k-1} f_j
\]
\[
= k F_k F_{2k-1}.
\]

出于我们很快就会看到的原因，将 Var X 界定为 $(\mathbb{E}X)^2$（即 $F_k^2$）的倍数会很方便。为此，我们将使用以下引理。

**引理 6.3.1.** 设 $n > 0$ 为整数，且 $x_1, ..., x_n \ge 0$ 和 $k \ge 1$ 为实数。则

\[
(\sum x_i) \left( \sum x_i^{2k-1} \right) \le n^{1-1/k} \left( \sum x_i^k \right)^2,
\]

其中所有求和均遍及 $i \in [n]$。

证明。我们继续采用求和遍及 $i \in [n]$ 的约定。令 $x_k = \max_{i \in [n]} x_i$。则

\[
x_k^{k-1} = (x_k^k)^{(k-1)/k} \le \left( \sum x_i^k \right)^{(k-1)/k}. \tag{6.4}
\]

由于 $k \ge 1$，根据幂平均不等式（或直接根据函数 $x \mapsto x^k$ 的凸性），我们有

\[
\frac{1}{n} \sum x_i \le \left( \frac{1}{n} \sum x_i^k \right)^{1/k}. \tag{6.5}
\]

在下面的第二步和第三步中分别使用 (6.4) 和 (6.5)，我们计算

\[
(\sum x_i) \left( \sum x_i^{2k-1} \right) \le (\sum x_i) \left( x_k^{k-1} \sum x_i \right)
\]
\[
\le (\sum x_i) \left( \sum x_i^k \right)^{(k-1)/k} \left( \sum x_i^k \right)
\]
\[
\le n^{1-1/k} \left( \sum x_i^k \right)^{1/k} \left( \sum x_i^k \right)^{(k-1)/k} \left( \sum x_i^k \right)
\]
\[
= n^{1-1/k} \left( \sum x_i^k \right)^2,
\]

这完成了证明。

在 (6.3) 中使用上述引理，取 $x_j = f_j$，我们得到

\[
\text{Var}X \le k F_k F_{2k-1} \le kn^{1-1/k} F_k^2. \tag{6.6}
\]

## 6.4 最终估计器和空间界

我们的最终 $F_k$ 估计器能提供良好的精度保证，它是通过结合多个独立的基本估计器并使用均值中位数改进（第 4.4 节的引理 4.4.1）得到的。根据该引理，通过结合 $O(t\epsilon^{-2} \log \delta^{-1})$ 个基本估计器 $X$ 的独立副本，我们可以得到 $F_k$ 的一个 $(\epsilon, \delta)$-估计器，其中

\[
t = \frac{\text{Var } X}{(\mathbb{E} X)^2} \le \frac{k n^{1-1/k} F_k^2}{F_k^2} = k n^{1-1/k}.
\]

如上所述，使用算法 10 计算每个 $X$ 副本所用的空间为 \(O(\log m + \log n)\)，从而得到最终空间界

\[
O \left( \frac{1}{\epsilon^2} \log \frac{1}{\delta} \cdot k n^{1-1/k} (\log m + \log n) \right) = \tilde{O}(\epsilon^{-2} n^{1-1/k}). \tag{6.7}
\]

### 6.4.1 软-O 记法

在本笔记中，我们第一次遇到了一个关于 \(n\)（或 \(m\)）的次线性但非多对数的空间界。在这种情况下，采用 \(\tilde{O}\)-记法（也称为“软-O”记法）很方便，它抑制了关于 \(\log m\)、\(\log n\)、\(\log \epsilon^{-1}\) 和 \(\log \delta^{-1}\) 的多项式因子。我们在等式 (6.7) 中采用了这种记法，从而得到易记的形式 \(O(\epsilon^{-2} n^{1-1/k})\)。请注意，此处我们也将 \(k\) 视为常数。

上述界很好，但并非最优，我们很快就会看到。最优界（忽略多对数因子）应为 \(\tilde{O}(\epsilon^{-2} n^{1-2/k})\)；已知下界为 \(\Omega(n^{1-2/k})\) 和 \(\Omega(\epsilon^{-2})\)。我们将在后续单元中看到如何实现这个更好的上界。

## 拔河草图

至此，我们已经见过一个次线性空间算法——AMS 估计器——用于估计流 \(\sigma\) 的第 \(k\) 阶频率矩 \(F_k = f_1^k + \cdots + f_n^k\)。该算法适用于 \(k \ge 2\)，其空间占用随 \(n\) 变化为 \(\tilde{O}(n^{1-1/k})\)。即使在重要的 \(k=2\) 情况下，它也未能达到多对数空间；我们在上一节介绍频率矩时曾将其作为激励示例。此外，该算法在第 5.2 节的意义上并不产生草图。

但是，Alon、Matias 和 Szegedy [AMS99] 还给出了一个*惊人的*算法，它*确实*产生一个草图——一个仅占用对数大小的线性草图——从而可以估计 \(F_2\)。该算法令人惊叹之处在于它似乎几乎什么都不做。

### 7.1 基本草图

我们在回转模型中描述该算法。

```
Algorithm 11 Tug-of-War Sketch for \(F_2\)

Initialize:
1: Choose a random hash function \(h : [n] \to \{-1, 1\}\) from a 4-universal family
2: \(z \leftarrow 0\)

Process (token \((j, c)\)):
3: \(z \leftarrow z + c \cdot h(j)\)

Output: \(z^2\)
```

草图仅仅是随机变量 \(z\)。那些 \(h(j) = 1\) 的标记 \(j\) 将其向正方向拉，其余标记将其向负方向拉；因此得名拔河草图。显然，\(z\) 的绝对值从不超过 \(f_1 + \cdots + f_n = m\)，因此存储该草图需要 \(O(\log n)\) 位。存储哈希函数 \(h\) 也需要 \(O(\log n)\) 位，适用于近似 4-通用族。

