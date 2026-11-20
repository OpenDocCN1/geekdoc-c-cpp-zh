

## 定理：[Johnson, Lindenstrauss '84]

对于所有 \(\epsilon > 0\)，所有 \(X=\{x_1, ..., x_n\}\) 其中 \(x_i \in \mathbb{R}^k\)

存在一个（线性）映射 \(f: \mathbb{R}^k \to \mathbb{R}^l\) 且 \(l=O(\frac{\log n}{\epsilon^2})\)

其中对于所有 \(x_i, x_j \in X\)，

\((1-\epsilon)\|x_i-x_j\|_2^2 \le \|f(x_i)-f(x_j)\|_2^2 \le (1+\epsilon)\|x_i-x_j\|_2^2\)

概率 \(\ge 1 - \frac{1}{\text{Poly}(n)}\)

## $\chi^2$-分布：

设 $Z_1, ..., Z_\ell$ 为 iid $N(0,1)$ 随机变量

并令 $Q = \sum_{i=1}^\ell Z_i^2$

则 $Q \sim \chi_\ell^2$

## $\chi^2$-分布的切诺夫型界：

$\Pr(\chi_\ell^2 \ge (1+\epsilon)\ell) \le e^{-\frac{\ell}{4}(\epsilon^2 - \epsilon^3)}$
$\Pr(\chi_\ell^2 \le (1-\epsilon)\ell) \le e^{-\frac{\ell}{4}(\epsilon^2 - \epsilon^3)}$

## 证明：

$\Pr(\chi_\ell^2 \ge (1+\epsilon)\ell) = \Pr(\sum_{i=1}^\ell Z_i^2 \ge (1+\epsilon)\ell)$
$= \Pr(e^{\lambda \sum Z_i^2} \ge e^{(1+\epsilon)\lambda \ell})$
$\le \frac{E[e^{\lambda \sum Z_i^2}]}{e^{(1+\epsilon)\lambda \ell}}$
$= \frac{(E[e^{\lambda Z_i^2}])^\ell}{e^{(1+\epsilon)\lambda \ell}}$

主张：\( E[e^{\lambda Z_i^2}] = \left( \frac{1}{1-2\lambda} \right)^{1/2} \text{ for } \lambda < 1/2 \)

因此，\( \Pr(\chi_\ell^2 \ge (1+\epsilon)\ell) \le e^{-(1+\epsilon)\lambda \ell} \left( \frac{1}{1-2\lambda} \right)^{\ell/2} \)

令 \( \lambda = \frac{\epsilon}{2(1+\epsilon)} \)

那么：
\(\le \left( \frac{1+\epsilon}{e^\epsilon} \right)^{\ell/2} \
\le \left( \frac{e^{\epsilon - \epsilon^2/2 + \epsilon^3/3}}{e^\epsilon} \right)^{\ell/2} \quad \text{因为 } 1+\epsilon \le e^{\epsilon - \epsilon^2/2 + \epsilon^3/3} \
\le e^{-\frac{\ell}{4}(\epsilon^2 - \epsilon^3)}\)

对 $\chi^2$ 分布的这种集中性意味着以下引理。引理：对于 $x \in \mathbb{R}^m$，设 $A$ 为一个 $l \times m$ 矩阵，其中每个项都是 iid $N(0,1)$。那么，

```
Pr\left( (1-\epsilon)\|x\|^2 \le \|\frac{1}{\sqrt{l}} Ax\|^2 \le (1+\epsilon)\|x\|^2 \right) \ge 1 - 2e^{-\frac{1}{4}(\epsilon^2 - \epsilon^3)}
```

然后为了证明 JL-定理

```
let f = \frac{1}{\sqrt{l}} Ax
```

定理通过并集边界得证。

## 为什么要进行 $\frac{1}{\sqrt{l}}$ 缩放？

它会被平方，所以我们得到 $\frac{1}{l}$

另外，如果 $\|x\|^2 = 1$，那么我们是否希望 $\|\frac{1}{\sqrt{l}} Ax\|^2 = 1$？

对于玩具例子 $x = e_1 = (1, 0, \dots, 0)$，这很容易验证。

今天我们将讨论降维，以及数据流中的一些相关主题。

## 1 降维

假设我们在 $\mathbb{R}^D$ 中给定一组 $n$ 个点 $\{x_1, x_2, \dots, x_n\}$。我们能将 $D$ 缩小到多小，同时仍然保持点之间的欧氏距离？显然，我们总是可以令 $D = n - 1$，因为任何 $n$ 个点的集合都位于一个 $n - 1$ 维子空间中。并且这在（存在性上）是紧的：例如，当 $x_2 - x_1, x_3 - x_1, \dots, x_n - x_1$ 都是正交向量时。

但是，如果我们接受距离被近似保存呢？在 $\mathbb{R}^D$ 中只能有 $D$ 个正交单位向量，但可能有多达 $\exp(c \epsilon^2 D)$ 个单位向量是 $\epsilon$-正交的——即，它们的互相内积都位于 $[-\epsilon, \epsilon]$ 中。近似正交性允许我们指数级地容纳更多向量！

换句话说，请注意，

```
$\|\vec{a} - \vec{b}\|_2^2 = \langle \vec{a} - \vec{b}, \vec{a} - \vec{b} \rangle = \langle \vec{a}, \vec{a} \rangle + \langle \vec{b}, \vec{b} \rangle - 2\langle \vec{a}, \vec{b} \rangle = \|\vec{a}\|_2^2 + \|\vec{b}\|_2^2 - 2\langle \vec{a}, \vec{b} \rangle.$
```

因此，由这些 $\epsilon$-正交向量定义的任意两点之间的平方欧氏距离落在 $2(1 \pm \epsilon)$ 中。所以，如果我们希望 $n$ 个点彼此恰好位于单位（欧氏）距离处，我们需要 $n - 1$ 个维度。（想想二维中的三角形。）但是，如果我们希望容纳 $n$ 个彼此距离为 $(1 \pm \epsilon)$ 的点，我们可以将它们容纳在

```
$O\left(\frac{\log n}{\epsilon^2}\right)$
```

个维度中。

现在，我们证明我们可以在 $D$ 个维度中容纳指数级多的向量。确实，要看如何将 $N = \exp(c \epsilon^2 D)$ 个向量容纳在 $D$ 个维度中，从 $\left\{ \pm \frac{1}{\sqrt{D}} \right\}^D$ 中均匀随机且独立地选取 $N$ 个向量：任何两个给定向量的期望点积为 0，而点积是 $D$ 个独立随机变量的和，这些变量要么是 $-\frac{1}{D}$，要么是 $\frac{1}{D}$，因此我们可以对其集中性进行分析。

对于两个随机向量 $r_1$ 和 $r_2$，使用切诺夫界的计算告诉我们

```
$\mathbf{Pr}[\langle r_1, r_2 \rangle \ge \epsilon] \le \exp\left( - \frac{2 \epsilon^2}{\sum_{i=1}^D (\frac{1}{D})^2} \right) = \exp\left( - \frac{1}{2} \epsilon^2 D \right)$
```

如果我们有 $\exp(-0.1 \epsilon^2 D)$ 个向量，那么对所有点对应用并集边界，得到任意一对点积大于 $\epsilon$ 的概率严格小于 1，从而完成证明。

### 1.1 约翰逊-林德斯特劳斯引理

约翰逊-林德斯特劳斯“压平”引理表明，这样的说法不仅适用于等距点，而且适用于欧氏空间中任何 $n$ 个点的集合：

### 引理 19.1.

设 \(\varepsilon \in (0, 1/2)\)。给定 $\mathbb{R}^D$ 中的任意点集 \(X = \{x_1, x_2, \dots, x_n\}\)，存在一个映射 \(A : \mathbb{R}^D \to \mathbb{R}^k\)，其中 \(k = O(\varepsilon^{-2} \log n)\)，使得

\(1 - \varepsilon \le \frac{\|A(x_i) - A(x_j)\|_2^2}{\|x_i - x_j\|_2^2} \le 1 + \varepsilon.\)

请注意，目标维度 \(k\) 与原始维度 \(D\) 无关，仅取决于点的数量 \(n\) 和精度参数 \(\varepsilon\)。

很容易看出，使用包装论证，我们至少需要 \(\Omega(\frac{1}{\varepsilon} \log n)\)。Noga Alon 给出了 \(\Omega(\frac{\log n}{\varepsilon^2 \log(1/\varepsilon)})\) 的下界。Larsen 和 Nelson 表明，任何 *线性* 降维方案对于某些数据集必须要求 \(\Omega(\varepsilon^{-2} \log n)\) 个维度。并且最近他们表明，对于从 $n$ 个维度中保持点对距离的任何降维方案，存在紧且匹配的下界 \(\Omega\left(\frac{\log n}{\varepsilon^2}\right)\) 个维度。

### 1.2 构造

JL 引理非常令人惊讶，但映射的构造或许更加令人惊讶：它是一个超级简单的随机构造。设 \(M\) 为一个 \(k \times D\) 矩阵，使得 \(M\) 的每个项都从标准正态分布 \(N(0, 1)\)（又称“高斯”分布）中独立同分布地抽取。对于 \(x \in \mathbb{R}^D$，定义

\(A(x) = \frac{1}{\sqrt{k}} Mx.\)

就是这样。你用高斯矩阵 \(M$ 作用于向量 \(x$，并按 \(\sqrt{k}$ 缩小它。这就是映射 \(A$。请注意，它是一个线性映射：\(A(x) + A(y) = A(x + y)$。所以，假设我们能证明以下引理：

### 引理 19.2. **[分布式约翰逊-林德斯特劳斯]**

设 \(\varepsilon \in (0, 1/2)$。如果 \(A$ 按上述方式构造，其中 \(k = c\varepsilon^{-2} \log \delta^{-1}$，且 \(x \in \mathbb{R}^D$ 是一个单位向量，那么

\(\mathbf{Pr}[\|A(x)\|_2^2 \in 1 \pm \varepsilon] \ge 1 - \delta.\)

那么我们就能得到引理 19.1 的证明。确实，令 \(\delta = 1/n^2$，因此 \(k = O(\varepsilon^{-2} \log n)$。现在，对于每个 \(x_i, x_j \in X$，我们得到 \(x_i - x_j$ 的平方长度以概率至少 \(1 - 1/n^2$ 保持在 \(1 \pm \varepsilon$ 以内。通过并集边界，\(\binom{X}{2}$ 中的所有 \(\binom{n}{2}$ 对距离都以概率至少 \(1 - \binom{n}{2} \frac{1}{n^2} \ge 1/2$ 保持。这证明了引理 19.1。

### 关于此构造的几点评论：

- 上述证明不仅展示了良好映射的存在性，我们还得到上述随机映射以常数概率存在！换句话说，这是一个用于降维的蒙特卡洛随机算法。（因为我们可以高效地检查距离是否在规定的界限内得到保存，我们可以将其转换为拉斯维加斯算法。）或者，我们也可以得到确定性算法：参见这里。

- 该算法（至少是蒙特卡洛版本）*甚至不查看*点集 \(X$：它对任意集合 \(X$ 以高概率有效。因此，我们可以在 \(X$ 中的点到达之前选择此映射 \(A$。

