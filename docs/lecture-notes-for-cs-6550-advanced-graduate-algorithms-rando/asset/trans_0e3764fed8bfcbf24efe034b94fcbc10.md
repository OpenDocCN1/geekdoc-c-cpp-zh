

```
**Algorithm 12** Sketch for $\ell_2$ based on normal distribution

**Initialize:**
1: Choose $Y_1, ..., Y_n$ independently, each from $\mathcal{N}(0, 1)$
2: $z \leftarrow 0$

**Process (token $(j, c)$):**
3: $z \leftarrow z + c Y_j$

**Output:** $z^2$
```

令 $Z$ 表示该算法处理完 $\sigma$ 时 z 的值。则 $Z = \sum_{j=1}^n f_j Y_j$。根据基本统计学，利用集合 $\{Y_j\}_{j \in [n]}$ 的独立性，可知 $Z$ 与 $\|f\|_2 Y$ 服从相同的分布，其中 $Y \sim \mathcal{N}(0, 1)$。这是正态分布的基本性质。$^1$ 因此，我们有 $\text{E}Z^2 = \|f\|_2^2 = F_2$，这为我们提供了 $F_2$ 的无偏估计量。

## 8.2 稳定分布

上面所用的正态分布基本性质有一个推广，这是推广该算法的关键。下一个定义捕捉了这一一般性质。

**定义 8.2.1.** 令 $p > 0$ 为实数。实数上的概率分布 $\mathcal{D}_p$ 被称为 *p-稳定*，如果对于所有整数 $n \ge 1$ 和所有 $c = (c_1, ..., c_n) \in \mathbb{R}^n$，以下性质成立。如果 $X_1, ..., X_n$ 独立且每个 $X_i \sim \mathcal{D}_p$，则 $c_1 X_1 + \cdots + c_n X_n$ 与 $c X$ 服从相同的分布，其中 $X \sim \mathcal{D}_p$ 且

```
$\tilde{c} = (c_1^p + \cdots + c_n^p)^{1/p} = \|c\|_p$ .
```

稳定分布的概念可追溯至 Lévy [Lév54]，且比我们在此处所需的更为一般。已知对于所有 $p \in (0, 2]$，$p$-稳定分布都存在，而对于任何 $p > 2$ 则不存在。上述基本性质可以简单表述为：“标准正态分布是 2-稳定的。”

稳定分布的另一个重要例子是柯西分布，可以证明它是 1-稳定的。正如标准正态分布具有密度函数

```
$\phi(x) = \frac{1}{\sqrt{2\pi}} e^{-x^2/2}$ ,
```

柯西分布也具有可表示为封闭形式的密度函数

```
$c(x) = \frac{1}{\pi(1+x^2)}$ .
```

但对我们来说，真正重要的是 $\mathcal{D}_p$ 的密度函数不一定要能表示为封闭形式，而是从 $\mathcal{D}_p$ 生成随机样本要容易。Chambers-Mallows-Stuck 方法 [CMS76] 给出了以下简单算法。令

```
$X = \frac{\sin(p\theta)}{(\cos \theta)^{1/p}} \left( \frac{\cos((1-p)\theta)}{\ln(1/r)} \right)^{(1-p)/p}$ ,
```

其中 $(\theta, r) \in [-\pi/2, \pi/2] \times [0, 1]$。则 $X$ 的分布是 $p$-稳定的。

将上述伪代码中的 $\mathcal{N}(0, 1)$ 替换为 $\mathcal{D}_p$（其中 $\mathcal{D}_p$ 是 $p$-稳定的），即可生成服从 $\mathcal{D}_p$ 且由 $\|f\|_p$ “缩放”的随机变量。请注意，缩放因子 $\|f\|_p$ 正是我们要估计的量。为了估计它，我们只需取缩放分布中若干样本的中位数，即，我们将维护一个由若干基本草稿副本组成的草稿，并输出草稿向量条目（绝对值）的中位数。以下是我们最终的“理想化”草稿。

```
Algorithm 13 Indyk's sketch for \(\ell_p\) estimation
Initialize:
1: \(M[1 \dots t][1 \dots n] \leftarrow tn\) independent samples from \(\mathcal{D}_p\), where \(t = O(\epsilon^{-2} \log(\delta^{-1}))\)
2: \(z[1 \dots t] \leftarrow \vec{0}\)
Process (token \((j, c)\)):
3: for \(i = 1\) to \(t\) do
4: \(z[i] \leftarrow z[i] + c M[i][j]\)
Output: \(\text{median}_{1 \le i \le t} |z_i| / \text{median}(|\mathcal{D}_p|)\)
```

## 8.3 分布的中位数及其估计

为了分析该算法，我们需要实数上概率分布的中位数概念。令 $\mathcal{D}$ 为绝对连续分布，令 $\phi$ 为其密度函数，并令 $X \sim \mathcal{D}$。$\mathcal{D}$ 的一个中位数是满足以下条件的实数 $\mu$：

\[
\frac{1}{2} = \mathbb{P}\{X \le \mu\} = \int_{-\infty}^{\mu} \phi(x) \, dx.
\]

此处关注的分布足够“良好”，具有唯一确定的中位数；我们将简单地称分布的 *中位数*。对于这样的分布 $\mathcal{D}$，我们将此唯一中位数表示为 $\text{median}(\mathcal{D})$。

对于分布 $\mathcal{D}$，其密度函数为 $\phi$，我们用 $|\mathcal{D}|$ 表示从 $\mathcal{D}$ 抽取的随机变量的绝对值的分布。很容易证明 $|\mathcal{D}|$ 的密度函数为 $\psi$，其中

\[
\psi(x) = \begin{cases} 2\phi(x), & \text{if } x \ge 0 \\ 0, & \text{if } x < 0. \end{cases}
\]

对于 $p \in (0, 2]$ 和 $c \in \mathbb{R}$，令 $\phi_{p,c}$ 表示 $c|X|$ 分布的密度函数，其中 $X \sim \mathcal{D}_p$，并令 $\mu_{p,c}$ 表示该分布的中位数。请注意

\[
\phi_{p,c}(x) = \frac{1}{c} \phi_{p,1}\left(\frac{x}{c}\right), \quad \text{and} \quad \mu_{p,c} = c\mu_{p,1}.
\]

令 $Z_t$ 表示算法 13 处理完 $\sigma$ 后 $z$ 的最终值。根据前面的讨论和 $p$-稳定性的定义，我们看到 $Z_t \equiv \|f\|_p Z$，其中 $Z \sim \mathcal{D}_p$。因此，$|Z_t|/\text{median}(|\mathcal{D}_p|)$ 服从一个分布，其密度函数为 $\phi_{p,\lambda}$，其中 $\lambda = \|f\|_p / \text{median}(|\mathcal{D}_p|) = \|f\|_p / \mu_{p,1}$。因此，该分布的中位数为 $\mu_{p,\lambda} = \lambda \mu_{p,1} = \|f\|_p$。

该算法——旨在估计 $\|f\|_p$——可以被视为通过从适当分布中抽取 $t = O(\epsilon^{-2} \log \delta^{-1})$ 个样本并输出 *样本中位数* 来尝试估计该分布的中位数。我们现在证明，这确实能给出相当准确的估计。

## 8.4 估计的准确性

> **引理 8.4.1.** 令 \(\epsilon > 0\)，并令 \(\mathcal{D}\) 为 \(\mathbb{R}\) 上的分布，具有密度函数 \(\phi\) 和唯一中位数 \(\mu > 0\)。假设 \(\phi\) 在 \((1-\epsilon)\mu, (1+\epsilon)\mu]\) 上是绝对连续的，并令 \(\phi_k = \min\{\phi(z) : z \in [(1-\epsilon)\mu, (1+\epsilon)\mu]\}\)。令 \(Y = \text{median}_{1 \le i \le t} Z_i\)，其中 \(Z_1, \dots, Z_t\) 是来自 \(\mathcal{D}\) 的独立样本。则
> \[
> \mathbb{P}\left\{ |Y - \mu| \ge \epsilon \mu \right\} \le 2 \exp\left( -\frac{2}{3} \epsilon^2 \mu^2 \phi_k^2 \right).
> \]

证明。我们从上方界定 \(\mathbb{P}\{Y < (1-\epsilon)\mu\}\)。类似的论证界定 \(\mathbb{P}\{Y > (1+\epsilon)\mu\}\)，为了完成证明，我们只需将两个界相加。

令 \(\Phi(y) = \int_{-\infty}^y \phi(z) dz\) 为 \(\mathcal{D}\) 的累积分布函数。那么，对于每个 \(i \in [t]\)，我们有

\(\mathbb{P}\{Z_i < (1-\epsilon)\mu\} = \int_{-\infty}^{\mu} \phi(z) dz - \int_{(1-\epsilon)\mu}^{\mu} \phi(z) dz\)
\(= \frac{1}{2} - \Phi(\mu) + \Phi((1-\epsilon)\mu)\)
\(= \frac{1}{2} - \epsilon \mu \Phi(\xi),\)

其中 \(\xi \in [(1-\epsilon)\mu, \mu]\)，最后一步使用了均值定理和微积分基本定理：\(\Phi' = \phi\)。令 \(\alpha$ 由以下定义

\(\left(\frac{1}{2} - \epsilon \mu \Phi(\xi)\right)(1+\alpha) = \frac{1}{2}.\) (8.1)

令 \(N = |\{i \in [t] : Z_i < (1-\epsilon)\mu\}|\)。根据期望的线性性质，我们有 \(\mathbb{E}N = (\frac{1}{2} - \epsilon \mu \Phi(\xi))t\)。如果样本中位数 \(Y\) 低于某个限制 \(\lambda\)，那么至少有一半的 \(Z_i\) 必须低于 \(\lambda\)。因此

\(\mathbb{P}\{Y < (1-\epsilon)\mu\} \le \mathbb{P}\{N \ge t/2\} = \mathbb{P}\{N \ge (1+\alpha)\mathbb{E}N\} \le \exp(-\mathbb{E}N\alpha^2/3),\)

根据标准的切诺夫界。现在，从 (8.1) 我们推导出 \(\mathbb{E}N\alpha = \epsilon \mu \Phi(\xi)t$ 和 \(\alpha \ge 2\epsilon \mu \Phi(\xi)\)。因此

\(\mathbb{P}\{Y < (1-\epsilon)\mu\} \le \exp\left(-\frac{2}{3}\epsilon^2 \mu^2 \Phi^2(\xi)t^2\right) \le \exp\left(-\frac{2}{3}\epsilon^2 \mu^2 \Phi^2 t\right).\)

要将上述引理应用于我们的情况，我们需要对 \(\Phi$ 进行估计。我们将使用该引理，取 \(\phi = \phi_{p,\lambda}$ 和 \(\mu = \mu_{p,\lambda} = \|f\|_p$，其中 \(\lambda = \|f\|_p / \mu_{p,1}\)。因此，

\(\mu \Phi_\mu = \mu_{p,\lambda} \cdot \min\{\phi_{p,\lambda}(z) : z \in [(1-\epsilon)\mu_{p,\lambda}, (1+\epsilon)\mu_{p,\lambda}]\}\)
\(= \lambda \mu_{p,1} \cdot \min\left\{\frac{1}{\lambda} \phi_{p,1}\left(\frac{z}{\lambda}\right) : z \in [(1-\epsilon)\lambda \mu_{p,1}, (1+\epsilon)\lambda \mu_{p,1}]\right\}\)
\(= \mu_{p,1} \cdot \min\{\phi_{p,1}(y) : y \in [(1-\epsilon)\mu_{p,1}, (1+\epsilon)\mu_{p,1}]\},\)

这仅是仅依赖于 \(p\) 的一个常数：记为 \(\epsilon_p\)。因此，根据引理 8.4.1，算法的输出 \(Y\) 满足

\(\mathbb{P}\left\{|Y - \|f\|_p| \ge \epsilon \|f\|_p\right\} \le \exp\left(-\frac{2}{3}\epsilon^2 \epsilon_p^2 t\right) \le \delta,\)

对于设置 \(t = (3/(2\epsilon_p^2))\epsilon^{-2} \log(\delta^{-1})\)。

## 8.5 烦人的技术细节

我们刚刚讨论并证明正确的“理想化”草稿存在两个明显的问题。正如所述，我们没有一个合适的算法来实现该草稿，因为

- 该草稿使用实数，而算法只能进行有限精度算术；以及
- 该草稿依赖于一个巨大的矩阵——带有 \(n$ 列——它没有方便的隐式表示。

我们不会深入探讨如何解决这些问题，但以下是一个大纲。

我们可以用足够精度的有理数近似所有涉及的实数，同时仅对输出造成微小影响。矩阵 \(M$ 每个条目所需的位数仅在 \(n$、\(1/\epsilon$ 和 \(1/\delta$ 中是对数级的。

我们可以通过使用专为空间界定算法设计的伪随机数生成器（PRG）来避免显式存储矩阵 \(M$。这样的一个生成器由 Nisan [Nis90] 的一个定理给出。在读取对标记 \(j$ 的更新时，我们使用 PRG（以 \(j$ 加上初始随机种子为种子）来生成 \(M$ 的第 \(j$ 列。这种变换将空间使用量放大一个对数级的因子（在 \(n$ 中），并将 \(1/n$ 加到错误概率中。

