

## 5.2 应用：流式处理

给定一个流 \( S = \{s_1, s_2, \dots, s_m\} \) 其中 \(\forall i, s_i \in \{1 \dots n\}\) 且 \( m \) 是一个非常大的数。序列的元素逐个给出且无法存储。定义 \( f_i = |\{s_j \in S : s_j = i\}| \)。对于整数 \( k \ge 1 \)，第 k 阶频率矩定义为

\( F_k = \sum_{i=1}^n f_i^k \)

\( F_0 \) 是 \( S \) 中不同元素的数量 \( = |\{i : f_i > 0\}| \)

### 定义 5.5
对于整数 \( k \)，\( zeros(k) = \# k \) 二进制表示中的尾随零数 \( = \max_{l \ge 0} \{l : 2^l \text{ 整除 } k\} \)

### 5.2.1 AMS 算法

找到一个素数 \( p \) 使得 \( n \le p < 2n \)。填充 \( d \) 使得 \( f_i = 0, \forall i \in \{n + 1, \dots, p\} \)。

```
**Algorithm 1:** AMS Algorithm for estimating \( F_0 \)

**input :** \( S = \{s_1, s_2, \dots, s_m\} \) where \( s_i \in \{1, \dots, n\} \).
**output:** \( d \), a \( (3, 0.96) \) approximation of \( F_0 \).

1 Choose \( a, b \) randomly from \( \{0, 1, \dots, p-1\} \) and define \( h(k) = a + kb \mod p \);
2 z = 0;
3 for \( i \leftarrow 1 \) to \( m \) do
4   compute zeros(\( h(s_i) \));
5   if zeros(\( h(s_i) \)) > z then
6     z = zeros(\( h(s_i) \))
7 Output \( 2^{z+1/2} \);
```

## 5.3 算法分析

### 5.3.1 空间复杂度

\( a, b \le p \le 2n \)，因此存储 \( a, b \) 所需的空间为 \( O(\log(n)) \)，且 \( z \le \log(n) \)，因此存储 \( z \) 所需的空间为 \( O(\log(\log(n)) \)。

总共需要的空间为 \( O(\log(n)) \)。

### 5.3.2 失败概率

令 \( F_0 = d = |\{i : f_i > 0\}| \)，并令算法 1 的输出为 \( \hat{d} \)。

### 引理 5.6

\( \text{Pr}(\hat{d} \ge 3d \text{ 或 } d \le \frac{\hat{d}}{3}) \le 0.96 \)。

对于 \( k \in \{1, \dots, p\} \) 和整数 \( l \ge 0 \)，

\( \text{Pr}(\text{zeros}(h(k)) \ge l) = \text{Pr}(h(k) \text{ 的最后 } l \text{ 位均为 } 0) = \frac{1}{2^l} \)

因为 \( h(k) \) 是均匀随机比特串。

我们不能对 \( h(k) \) 使用切诺夫界，因为它们不是相互独立的，仅是两两独立的。

对于 \( k \in \{1, ..., n\} \) 和整数 \( l \ge 0 \)，定义一个随机变量

```
X_{k,l} = \begin{cases} 1 & \text{if } zeros(h(k)) \ge l \\ 0 & \text{otherwise} \end{cases}
```

令

```
Y_l = \sum_{k: f_k > 0} X_{k,l}
```

如果 \( 2^{l+1/2} \) 是算法 1 的输出，则

```
z \ge l \Leftrightarrow Y_l > 0 \\ z \le l - 1 \Leftrightarrow Y_l = 0
```

对于固定的 \( l \)，\( X_{1,l}, ..., X_{n,l} \) 是两两独立的，这是由于上一节中 \( h \) 的构造。

```
\mathbb{E}(X_{k,l}) = \text{Pr}[zeros(h(k)) \ge l] = \frac{1}{2^l}
```

和

```
var(X_{k,l}) = \mathbb{E}(X_{k,l}^2) - \mathbb{E}(X_{k,l})^2 \le \mathbb{E}(X_{k,l}^2) = \frac{1}{2^l}
```

```
\mathbb{E}(Y_l) = \mathbb{E}(\sum_{k: f_k > 0} X_{k,l}) = \sum_{k: f_k > 0} \mathbb{E}(X_{k,l}) = \frac{d}{2^l}
```

```
\text{Var}(Y_l) = \text{Var}(\sum_{k: f_k > 0} X_{k,l}) = \sum_{k: f_k > 0} \text{Var}(X_{k,l})
```

方差的线性性质对两两独立变量也成立。因此，\( var(Y_l) \le \frac{d}{2^l} \)。

根据马尔可夫不等式，

```
\text{Pr}(Y_l > 0) = \text{Pr}(Y_l \ge 1) \\ \le \frac{\mathbb{E}(Y_l)}{1} \\ \le d2^{-l}
```

使用车比雪夫不等式，

```
\text{Pr}(Y_l = 0) \le \text{Pr}(|Y_l - \mathbb{E}[Y_l]| \ge d2^{-l}) \\ \le \frac{\text{Var}(Y_l)}{(d2^{-l})^2} \\ = \frac{2^l}{d}
```

我们希望 \( \frac{d}{3} \le \hat{d} \le 3d \)。令 \( a \) 为满足 \( 2^{a+1/2} \ge 3d \) 的最小整数，并令 \( b \) 为满足 \( 2^{b+1/2} \le d/3 \) 的最大整数。则，

$$ \Pr(\hat{d} \ge 3d) = \Pr[z \ge a] $$
$$ = \Pr[Y_a > 0] $$
$$ \le \frac{d}{2^a} $$
$$ \le \frac{2^{a+1/2}}{3 \cdot 2^a} $$
$$ = \frac{\sqrt{2}}{3} $$
$$ < 0.48 $$

和

$$ \Pr(\hat{d} \le d/3) = \Pr[z \le b] $$
$$ = \Pr[Y_{b+1} = 0] $$
$$ \le \frac{2^{b+1}}{d} $$
$$ \le \frac{2^{b+1}}{3 \cdot 2^{b+1/2}} $$
$$ = \frac{\sqrt{2}}{3} $$
$$ < 0.48 $$

这给出了一个误差概率为 0.96 的 3-近似算法。

要得到误差概率 $\le \delta$ 的 3-近似算法，我们可以通过运行算法 $r = O(\log(\frac{1}{\delta}))$ 次来增强算法。令输出为 $\hat{d}_1, \hat{d}_2, \dots, \hat{d}_r$。那么，以概率 $\ge 1 - \delta$，$\hat{d}_1, \hat{d}_2, \dots, \hat{d}_r$ 的中位数是 $d$ 的 3-近似值。这需要 $O(\log(\frac{1}{\delta}) \log(n))$ 位。对于 AMS 算法的每次运行，我们选择一个新的哈希函数，使每次运行相互独立。

## 参考文献

- [1] Alon, N. & Matias, Y. & Szegedy, M. 频率矩近似的空间复杂度。计算机与系统科学杂志，第 137–147 页，1999

## 关于 \(\mathcal{Z}\) 上的随机变量 \( X_1, ..., X_n \)

### 相互独立，当：

\(\forall i_1, ..., i_n \in \mathcal{Z}, \Pr\left( \bigwedge_{j=1}^n X_j=i_j \right) = \prod_{j=1}^n \Pr(X_j=i_j)\)

### \(k\)-wise 独立，当：

\(\forall S \subset \{1, ..., n\} \text{ where } |S| \le k, S=\{i_1, ..., i_k\}\)

\(\forall i_1, ..., i_k \in \mathcal{Z}, \Pr\left( \bigwedge_{j=1}^k X_{S_j}=i_j \right) = \prod_{j=1}^k \Pr(X_{S_j}=i_j)\)

两两独立是 \(k=2\) 的情况，即，

\(\forall j, \ell \in \{1, ..., n\}, a, b \in \mathcal{Z},\)

\(\Pr(X_j=a, X_\ell=b) = \Pr(X_j=a) \times \Pr(X_\ell=b).\)

### 引理：设 $X_1, ..., X_n$ 为两两独立，并令 $X = \sum_{i=1}^n X_i$。则，$Var(X) = \sum_{i=1}^n Var(X_i)$，且如果 $X_i$ 为 0-1 二元/指示随机变量，则 $Var(X) \le \sum_{i=1}^n E[X_i^2] = \sum_i E[X_i] = E[X]$。

## 构造两两独立随机变量的简单方法：

从 $b$ 个相互独立的随机比特生成 $m = 2^b - 1$ 个两两独立的随机比特。

设 $X_1, ..., X_b \in \{0, 1\}$ 为均匀、相互独立的随机比特

设 $S_1, ..., S_{2^b - 1}$ 为 $\{1, ..., b\}$ 的非空子集。

设 $Y_j = \oplus_{i \in S_j} X_i = \sum_{i \in S_j} X_i \pmod 2$

注意，$Y_j \in \{0, 1\}$

### 引理：$Y_j$ 是两两独立的。

证明：主张 1：$\Pr(Y_j=1) = \Pr(Y_j=0) = 1/2$

为什么？设 $S_j = \{z_1, ..., z_k\} \subseteq \{1, ..., b\}$

所以，$Y_j = (\sum_{i=1}^{k-1} X_{z_i} \pmod 2) + X_{z_k} \pmod 2$

揭示 $X_{z_1}, ..., X_{z_{k-1}}$。无论它们是什么，

以概率 1/2，$X_{z_k} = 1$ 且 $Y_j$ 取反，以及以概率 1/2，$X_{z_k} = 0$ 且 $Y_j$ 相同。

这就是延迟决策原则。

### 现在来看“两两独立”。

固定 $S_j$ 和 $S_\ell$，并考虑某个 $z \in S_j \setminus S_\ell$。

$\Pr(Y_j=a, Y_\ell=b) = \Pr(Y_j=a \mid Y_\ell=b) \Pr(Y_\ell=b)$

我们刚刚展示了这一点。

揭示除 $X_z$ 之外的所有 $X_i$

然后以概率 $\frac{1}{2}$，$X_z=1$ 且 $Y_j$ 翻转

以及以概率 $\frac{1}{2}$，如果 $X_z=0$ 且 $Y_j$ 相同

因此，$\Pr(Y_j=a \mid Y_\ell=b)$

$= \Pr(Y_j=a \mid X_1, \dots, X_b \setminus X_z)$

$= \frac{1}{2}$

因此，$\Pr(Y_j=a, Y_\ell=b) = \frac{1}{4}$。

## 更复杂的构造：

对于素数 $P$，给定独立且均匀分布于 $\{0,1,\dots,P-1\}$ 上的 $a,b$。然后我们构造 $Y_1,\dots,Y_{p-1}$，它们是两两独立且均匀分布于 $\{0,1,\dots,P-1\}$ 上的。

即，令 $Y_i = a + i \cdot b \mod p$，其中 $i=0,\dots,p-1$。

### 引理：$Y_i$ 是两两独立的。

证明：首先，$Y_i$ 在 $\{0,1,\dots,P-1\}$ 上是均匀分布的。为什么？再次应用延迟决策原则。对于 $\{0,\dots,P-1\}$ 中的任何 $a$、$i$ 和 $x$，$\Pr(Y_i=x) = \Pr(a+bi = x \mod p) = \Pr(a = x - bi \mod p) = 1/p$，因为在 $\{0,1,\dots,P-1\}$ 中存在唯一的这样的 $a$。

现在考虑 \(i,j \in \{0, \dots, p-1\}\) 和 \(\alpha, \beta \in \{0, \dots, p-1\}\)

我们将展示：\(\Pr(Y_i=\alpha, Y_j=\beta) = \frac{1}{p^2}\)，这样就完成了，

\(Y_i=\alpha \iff a+ib=\alpha \pmod p\)

\(Y_j=\beta \iff a+jb=\beta \pmod p\)

因此，\(\alpha - \beta \equiv b(i-j) \pmod p\)

\(b \equiv \frac{\alpha - \beta}{i-j} \pmod p\)

这是有效的，因为 \(i-j \neq 0\) 且 p 是素数

和 \(a = \alpha - bi \pmod p\)

因此存在唯一的 \((a,b)\) 对使得 \(Y_i=\alpha, Y_j=\beta\)

因此，\(\Pr(Y_i=\alpha, Y_j=\beta)\)

\(= \Pr(b = \frac{\alpha - \beta}{i-j} \pmod p, a = \alpha - i \frac{\alpha - \beta}{i-j})\)

\(= \frac{1}{p^2}\)

![](img/d08f1a80fbb331dd1e331a465c5a9238_87_0.png)

对于不是素数的 $n$，可以选择素数 $p > n$ 且 $p < 2n$。

注意，随机变量需要 \(O(\log n)\) 位来表示 $a,b$。

