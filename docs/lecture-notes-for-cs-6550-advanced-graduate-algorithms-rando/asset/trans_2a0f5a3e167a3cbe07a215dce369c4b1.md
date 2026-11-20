

## 10.2.2 输出的质量

令 \( d = |\text{supp}(f)| \)。考虑满足 \( \frac{1}{4\ell} \le \frac{1}{2^\ell} < \frac{1}{2\ell} \) 的层级 \( \ell \)。

\(\mathbb{P}\{\text{输入到 } D_\ell \text{ 的向量是 1-稀疏的}\} = \mathbb{P}\left[ \bigvee_{j \in \text{supp}(f)} \left( (h_\ell(j) = \mathbf{0}) \wedge \bigwedge_{i \in \text{supp}(f): i \neq j} (h_\ell(i) \neq \mathbf{0}) \right) \right]\)
\( = \sum_{j \in \text{supp}(f)} \mathbb{P}\left[ \left( (h_\ell(j) = \mathbf{0}) \wedge \bigwedge_{i \in \text{supp}(f): i \neq j} (h_\ell(i) \neq \mathbf{0}) \right) \right]\)
\( = \sum_{j \in \text{supp}(f)} \mathbb{P}\{h_\ell(j) = \mathbf{0}\} \mathbb{P}\left[ \bigwedge_{i \in \text{supp}(f): i \neq j} (h_\ell(i) \neq \mathbf{0}) \middle| (h_\ell(j) = \mathbf{0}) \right]\)
\( = \sum_{j \in \text{supp}(f)} \frac{1}{2^\ell} \left( 1 - \mathbb{P}\left[ \bigvee_{i \in \text{supp}(f): i \neq j} (h_\ell(i) = \mathbf{0}) \middle| (h_\ell(j) = \mathbf{0}) \right] \right)\)
\( \ge \sum_{j \in \text{supp}(f)} \frac{1}{2^\ell} \left( 1 - \sum_{i \in \text{supp}(f): i \neq j} \mathbb{P}\{(h_\ell(i) = \mathbf{0}) \mid (h_\ell(j) = \mathbf{0})\} \right)\)
\( = \frac{d}{2^\ell} \left( 1 - \frac{d-1}{2^\ell} \right) \ge \frac{d}{2^\ell} \left( 1 - \frac{d}{2^\ell} \right) \ge \frac{1}{4} \left( 1 - \frac{1}{2} \right) = \frac{1}{8} \).

要实现 \( O(\delta) \) 的错误概率，所需的 1-稀疏检测与恢复数据结构的数量为 \( O(\log n \log \frac{1}{\delta}) \)，每个结构失败的概率为 \( O(\frac{1}{n}) \)。因此

\(\mathbb{P}\{\text{某个数据结构失败}\} \le O\left( \frac{\log n \log \frac{1}{\delta}}{n} \right) \).

> 本单元其余笔记非常粗糙，我尚未决定实际会教授其中多少内容。待这些内容润色/定稿后，此通知将被移除。

一个实用算法。

```
Algorithm 17 \(\ell_0\)-sampling
Initialize:
1: \( h_\ell : [n] \to \{0, 1\}^\ell \) for \( \ell \in \{0, 1, \dots, \log n\} \) 2-universal, independent
2: \( D_0, D_1, \dots, D_{\log n} \) 1-sparse detection and recovery data structures
Process token \( (j, e_j) \) :
3: for \( 0 \le \ell \le \log n \) do
4:   if \( h_\ell(j) = \mathbf{0} \) then
5:     feed \( (j, c) \) to \( D_\ell \)
Output:
6: for \( 0 \le \ell \le \log n \) do
7:   if \( D_\ell \) reports positive and outputs \( \lambda e_r \), then
8:     yield \( (r, \lambda) \) and stop
9: output "FAIL"
```

为了论证算法返回的元素确实在 \( f \) 的支持集上均匀随机，我们需要在算法中使用 \( O(\log n) \)-通用哈希族。一个 \( O(\log n) \)-通用哈希族也是最小独立的。

## 10.3 $\ell_2$ 采样

给定一个产生频率向量 $\boldsymbol{f} = (f_1, f_2, \dots, f_n)$ 的栅栏流 $\sigma$，我们希望输出 $(j, f_j^2)$，使得 $\Pr[J=j] \approx \frac{f_j^2}{\|f\|^2}$ 且 $\hat{f}_j^2$ 是 $f_j^2$ 的一个近似。此处讨论的算法被称为“精度采样算法”，由 Andoni, Krauthgamer 和 Onak 提出。在此算法中，我们使用计数草图数据结构来估计 $[n]$ 中元素的“修正”频率。对于每个元素 $j \in [n]$，我们定义其“修正”频率 $g_j = \frac{f_j}{\sqrt{u_j}}$，其中 $u_j$ 是从区间 $[\frac{1}{\epsilon^2}, 1]$ 中均匀随机选择的数。令 $\epsilon > 0$ 为算法的精度参数（$\epsilon$ 应被视为非常小）。

### 10.3.1 一个 $\ell_2$-采样算法

```
Algorithm 18 $\ell_2$-sampling or precision sampling
Initialize:
1: \(u_1, u_2, \dots, u_n \in_R [\frac{1}{\epsilon^2}, 1]\).
2: Count sketch data structure $D$ for $\boldsymbol{g} = (g_1, g_2, \dots, g_n)$.
   Process $(j, c)$:
3: Feed $(j, \frac{c}{\sqrt{u_j}})$ into $D$.
   Output:
4: for each $j \in [n]$ do
5:   \(\hat{g}_j \leftarrow\) estimate of $g_j$ from $D$.
6:   \(\hat{f}_j \leftarrow \hat{g}_j \sqrt{u_j}\).
7:
   \(X_j \leftarrow \begin{cases} 1 & \text{if } g_j^2 = \frac{\hat{f}_j^2}{u_j} \ge \frac{4}{\epsilon}, \\ 0 & \text{otherwise.} \end{cases}\)
8: if $\exists$ unique $j$ with $X_j = 1$ then
9:   output $(j, f_j^2)$.
10: else
11:   FAIL.
```

### 备注：

- 按照原文，我们需要存储 $\boldsymbol{u} = (u_1, u_2, \dots, u_n)$。
- 但实际上 $\boldsymbol{u}$ 只是随机且与输入无关，且该过程是空间有界的。因此我们可以使用 Nisan's PRG 来减少随机种子。
- 按照原文，$\text{Pr}[\text{Fail}] \approx 1 - \epsilon$，但只需重复 $\Theta(\frac{1}{\epsilon} \log \frac{1}{\delta})$ 次即可使 $\text{Pr}[\text{Fail}] \le \delta$。
- 按照原文，在假设 $1 \le F_2 \le 2$ 的情况下，算法 18 将按分析所示工作。

### 10.3.2 分析：

令 $F_2 = \Sigma_{i=1}^n f_i^2 = \|f\|_2^2$ 且 $F_2(\boldsymbol{g}) = \Sigma_{i=1}^n g_i^2$。

### 主张 1. $\mathbb{E} F_2(\boldsymbol{g}) \le 5 \log n$。

证明。

```
$\mathbb{E} F_2(\boldsymbol{g}) = \sum_{j=1}^n \mathbb{E} g_j^2$
$= \sum_{j=1}^n \mathbb{E} \frac{f_j^2}{u_j}$
$= \sum_{j=1}^n f_j^2 \mathbb{E} \frac{1}{u_j}$
$= F_2 \int_{1/n^2}^1 \frac{1}{u} du \cdot \frac{1}{1 - 1/n^2}$
$= F_2 \frac{\ln n^2}{1 - 1/n^2}$
$\le (4 + \Theta(\frac{1}{n^2})) \cdot \ln n$
$\le 5 \log n$.
```

考虑从 $1 \times k$ 计数草图数据结构中得到的估计 $\hat{g}'_j$：$\hat{g}'_j = g_j + Z_j$，其中 $Z_j$ 是与 $j$ 冲突的 $i \neq j$ 的贡献之和。回顾 $\mathbb{E} Z_j = 0$，$\mathbb{E} Z_j^2 = \frac{1}{k} \sum_{i \neq j} g_i^2 \le \frac{F_2(\boldsymbol{g})}{k}$。因此，通过马可夫不等式，我们得到 $\text{Pr} \left[ Z_j^2 \ge \frac{3 F_2(\boldsymbol{g})}{k} \right] \le \frac{1}{3}$。现在考虑以下两种情况：

- 如果 $|g_j| \ge \frac{2}{\epsilon}$，则 $\hat{g}'_j^2 = |g_j + Z_j|^2 = e^{\pm \epsilon} g_j^2$。
- 否则 $|g_j| < \frac{2}{\epsilon}$。那么，

```
$|\hat{g}'_j^2 - g_j^2| \le (|g_j| + |Z_j|)^2 - |g_j|^2,$
$= |Z_j|^2 + 2|g_j Z_j|,$
$\le Z_j^2(1 + \frac{4}{\epsilon}).$
```

因此，以至少 $\frac{2}{3}$ 的概率，

```
$|\hat{g}'_j^2 - g_j^2| \le \frac{3 F_2(\boldsymbol{g})}{k} \cdot \frac{\epsilon + 4}{\epsilon} \quad \text{since } \text{Pr} \left[ Z_j^2 \ge \frac{3 F_2(\boldsymbol{g})}{k} \right] \le \frac{1}{3},$
$\le \frac{13 F_2(\boldsymbol{g})}{\epsilon k}.$
```

我们选取 $k = \frac{650 \log n}{\epsilon} = \Theta(\frac{\log n}{\epsilon})$。利用主张 1，我们得到 $\text{Pr} [F_2(\boldsymbol{g}) \ge 50 \log n] \le \frac{5 \log n}{50 \log n} = \frac{1}{10}$。因此，以 $1 - (1/3 + 1/10)$ 的概率，

```
$|\hat{g}'_j^2 - g_j^2| \le 1.$
```

因此在两种情况下，$\hat{g}'_j^2 = e^{\pm \epsilon} \hat{g}_j^2 \pm 1$，即 $\hat{f}_j^2 = e^{\pm \epsilon} f_j^2 \pm u_j$。我们观察到，当 $X_j = 1$ 时，$u_j \le \frac{\epsilon f_j^2}{4}$。所以 $\hat{f}_j^2 = e^{\pm \epsilon} f_j^2 \pm \frac{\epsilon f_j^2}{4} = e^{\pm \epsilon} f_j^2 \pm \hat{\epsilon} f_j^2$。利用 $\epsilon \approx 0$ 时 $1 + \epsilon \approx e^\epsilon$ 的事实，整理后得到 $\hat{f}_j^2 = e^{\pm 2\epsilon} f_j^2$。

现在我们准备对算法 18 产生输出的概率进行下界估计：

\(\Pr[j \text{ 被输出}] = \Pr \left[ X_j = 1 \wedge \left( \wedge_{i \neq j} X_i = 0 \right) \right],\)
\(= \Pr[X_j = 1] \cdot \left( 1 - \Pr \left[ \left. \vee_{i \neq j} (X_i = 1) \right| X_j = 0 \right] \right),\)
\(= \Pr[X_j = 1] \cdot \left( 1 - \Pr \left[ \vee_{i \neq j} (X_i = 1) \right] \right) \text{ 假设 } X_i \text{ 两两独立},\)
\(\ge \Pr[X_j = 1] \cdot \left( 1 - \sum_{i \neq j} \Pr[X_i = 1] \right) \text{ 由并集界},\)
\(= \Pr \left[ u_j \le \frac{\epsilon f_j^2}{4} \right] \cdot \left( 1 - \sum_{i \neq j} \Pr \left[ u_i \le \frac{\epsilon f_i^2}{4} \right] \right),\)
\(\approx \frac{\epsilon f_j^2}{4} \cdot \left( 1 - \sum_{i \neq j} \frac{\epsilon f_i^2}{4} \right) \text{ 假装 } u_j \in_R [0,1],\)
\(\ge \frac{\epsilon f_j^2}{4} \cdot \left( 1 - \sum_i \frac{\epsilon f_i^2}{4} \right),\)
\(= \frac{\epsilon e^{2\epsilon} f_j^2}{4} \cdot \left( 1 - \sum_i \frac{\epsilon e^{2\epsilon} f_i^2}{4} \right),\)
\(\ge \frac{\epsilon e^{-2\epsilon} f_j^2}{4} \cdot \left( 1 - \sum_i \frac{\epsilon e^{2\epsilon} f_i^2}{4} \right),\)
\(= \frac{\epsilon e^{-2\epsilon} f_j^2}{4} \cdot \left( 1 - \frac{\epsilon e^{2\epsilon}}{2} \right) \text{ 使用 } F_2 \le 2,\)

现在我们对算法 18 产生输出的概率进行上界估计：

\(\Pr[j \text{ 被输出}] \le \Pr[X_j = 1],\)
\(\approx \frac{\epsilon f_j^2}{4} \text{ 假装 } u_j \in_R [0,1],\)
\(\le \frac{\epsilon e^{2\epsilon} f_j^2}{4},\)
\(= \frac{\epsilon}{4} \cdot \epsilon f_j^2.\)

因此，\(\mathbb{P}\{j \text{ 被输出}\} = \frac{1}{4} e^{\pm 3\epsilon} \epsilon f_j^2$。算法 18 的成功概率由以下给出：

\(\mathbb{P}\{-\text{FAIL}\} = \sum_j \Pr[j \text{ 被输出}] = \frac{1}{4} e^{\pm 3\epsilon} \epsilon F_2.\)

最后，采样 \(j$ 的概率由以下给出：

\(\mathbb{P}\{\text{采样 } j \mid -\text{FAIL}\} = \frac{f_j^2 \cdot e^{\pm 6\epsilon}}{F_2}.\)

