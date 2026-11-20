

\[
\le \frac{\text{Var}[Y]}{(\epsilon F_k)^2} = \frac{1}{3}
\]

以至少 2/3 的概率，$Y$ 是 $F_k$ 的 $\epsilon$-近似值。我们如何将此概率提高到至少 $1 - \delta$？我们重复上述过程 $T$ 次，并取 $T$ 个估计值的中位数。假设我们这样做 $T = c \log(1/\delta)$ 次，并得到估计值 $Y_1, ..., Y_T$。然后，考虑 $Y_j$ 是 $\epsilon$-近似值的指示随机变量

\[
Z_j = \begin{cases} 1 & |Y_j - F_k| \le \epsilon F_k \\ 0 & \text{otherwise} \end{cases}
\]

那么，对于 $Z = \sum_j Z_j$，我们有 $\text{E}[Z] \ge \frac{2}{3}t$。注意，如果 $Z \ge \frac{t}{2}$，则 $Y_1, ..., Y_T$ 的中位数必须是 $\epsilon$-近似值。我们现在分析此事件的概率

\[
\text{Pr}[Z < \frac{t}{2}] \le \text{Pr}[Z \le \text{E}[Z](1 - \frac{1}{6})] \le e^{-\frac{1}{2} \frac{1}{3^2} \frac{2}{3}t} = e^{-\frac{t}{27}} \le \delta
\]

其中最后一个不等式在 $c \ge 6^2 3^2$ 时成立。

## 参考文献

- [1] Noga Alon, Yossi Matias, 和 Mario Szegedy. 频率矩近似的空间复杂度. J. Comput. Syst. Sci., 58(1):137-147, 1999.

## 切尔诺夫界

设 $X_1, ..., X_n$ 为独立随机变量，其中 $0 \le X_i \le 1$。令 $X = \sum_{i=1}^n X_i$ 且 $u = E[X]$。

对于 $0 \le \delta \le 1$，

\[
\text{Pr}(X \ge (1+\delta)u) \le e^{-\delta^2 u / 3}
\]

\[
\text{Pr}(X \le (1-\delta)u) \le e^{-\delta^2 u / 2}
\]

## 热身示例：中位数估计

设 $S = [x_1, ..., x_m]$

为简单起见，假设 $x_i$ 互不相同，并令 $rank(y) = |\{x \in S: x \le y\}|$

## 目标：找到 $S$ 的 $\epsilon$-近似中位数

更准确地说，给定 $\epsilon > 0$，找到 $y$，使得：

\[
\frac{m}{2} - \epsilon m = \frac{m}{2}(1-2\epsilon) < rank(y) < \frac{m}{2}(1+2\epsilon) = \frac{m}{2} + \epsilon m
\]

算法：从 $S$ 中选择 $t$ 个随机元素。令 $R=\{r_1, ..., r_t\}$。返回 $\text{median}(R)$。

声明：如果 $t \ge \frac{2}{\epsilon^2} \log(\frac{2}{\delta})$，则该算法以概率 $\ge 1-\delta$ 返回一个 $\epsilon$-近似中位数。这是中位数的一个 $(\epsilon, \delta)$-近似。

证明：令
- $S_L = \{x \in S: \text{rank}(x) \le \frac{m}{2} - \epsilon m\}$
- $S_M = \{x \in S: \frac{m}{2} - \epsilon m \le \text{rank}(x) < \frac{m}{2} + \epsilon m\}$
- $S_U = \{x \in S: \text{rank}(x) \ge \frac{m}{2} + \epsilon m\}$

如果 $S_L$ 中少于 $\frac{1}{2}$ 个元素和 $S_U$ 中少于 $\frac{1}{2}$ 个元素在 $R$ 中，则 $R$ 的中位数在 $S_M$ 中，并且它是一个 $\epsilon$-近似中位数。

令
\[
X_i = \begin{cases} 1 & \text{if } r_i \in S_L \\ 0 & \text{otherwise} \end{cases}
\quad \text{and} \quad X = \sum_{i=1}^{t} X_i
\]

那么，
\[
E[X] = t \left( \frac{m - \epsilon m}{m} \right) = t\left(\frac{1}{2} - \epsilon\right)
\]

\[
\text{Pr}\left( X \ge \frac{1}{2} \right) \le \text{Pr}\left( X \ge E[X](1 + 2\epsilon) \right) \le e^{-4\epsilon^2(1/2 - \epsilon)t/3} \le e^{\frac{-4\epsilon^2}{t}} \le \frac{\delta}{2} \text{ for } t \ge \frac{2}{\epsilon^2} \log(\frac{2}{\delta})
\]

并且
\[
\text{Pr}\left( R \text{ 中来自 } S_U \text{ 的 } \ge \frac{1}{2} \text{ 个元素} \right) \le \frac{\delta}{2} \text{ 通过类似论证。}
\]

因此，
\[
\text{Pr}\left( \text{algorithm outputs } \epsilon\text{-approx. median} \right) \ge 1 - \delta.
\]

## 流式处理：我们逐个获得 $m$ 个元素

$X_1, X_2, ..., X_m$

其中 $X_i \in \{1, 2, ..., n\}$。

将 $m$ 视为非常大，因此无法存储整个流。

设 $f_i$ 为流中数字 $i$ 的频率，且 $f = (f_1, ..., f_n)$。

## 蓄水池采样

我们事先不知道 $m$，但我们希望从 $x_1, ..., x_m$ 中均匀随机地选择一个元素 $s$。

### 算法：

- 设 $s=x_1$。
- 对于 $t>1$：
  - 看到第 $t$ 个元素 $x_t$ 时，以概率 $1/t$ 设置 $s=x_t$。

$s=x_i$ 的概率是多少，对于某个时间 $t \ge i$？

$$
\begin{aligned}
\text{Pr}(s=x_i) &= \frac{1}{i} \times \left(1 - \frac{1}{i+1}\right) \times \left(1 - \frac{1}{i+2}\right) \times \dots \times \left(1 - \frac{1}{t}\right) \\
&= \frac{1}{i} \times \frac{i}{i+1} \times \frac{i+1}{i+2} \times \dots \times \frac{t-1}{t} \\
&= \frac{1}{t}
\end{aligned}
$$

- 获取 $s$ 需要 $O(\log n)$ 位空间，获取 $k$ 个样本需要 $O(k \log n)$ 位空间。

AMS = [Alon, Matias, Szegedy 99]

有函数 $g$，其中 $g(0)=0$。

目标：计算 $\sum_{i=1}^n g(f_i)$

无偏估计量：随机变量 $X$，其中 $E[X] = \sum_{i=1}^n g(f_i)$

算法：首先选择随机索引 $J \in \{1, ..., m\}$ 并计算 $x_J$。

$r = |\{j \ge J: x_j = x_J\}| = $ 时间 $J$ 之后 $x_J$ 出现的次数。

然后，输出 $X = m * (g(r) - g(r-1))$

声明：$E[X] = \sum_{i=1}^n g(f_i)$

证明：
\[
E[X] = \sum_i \text{Pr}(x_J = i) E[X \mid x_J = i] = \sum_i \frac{f_i}{m} \sum_{r=1}^{f_i} m(g(r) - g(r-1)) = \sum_i g(f_i)
\]

如何确保输出是 $(\epsilon, \delta)$-近似？

想法：取估计值并求平均？

## 示例：频率矩

对于整数 $k \ge 1$，令 $F_k = \sum_{i=1}^n f_i^k$

所以 $g(r) = r^k$

运行 AMS 算法，我们有 $X = m(r^k - (r-1)^k)$

我们知道：$E[X] = F_k$

想法：进行独立试验以得到 $X_1, ..., X_t$ 并输出 $\frac{1}{t} \sum_{i=1}^t X_i$

希望使用切尔诺夫界来证明它是 $(\epsilon, \delta)$-近似。

但是：$X_i$ 可能非常大。

所以证明 $Var(X)$ 很小并应用切比雪夫不等式。

引理：$Var(X) \le k n^{1 - 2/k} F_k^2$

对于 $\delta = \frac{3 Var(X)}{\epsilon^2 E[X]^2} = \frac{3 k n^{1 - 2/k} F_k^2}{\epsilon^2 F_k^2} = 3 k n^{1 - 2/k} \epsilon^{-2}$

令 $Y = \frac{1}{t} \sum_{i=1}^t X_i$：$t$ 次试验的均值。

$E[Y] = E[X_i] = F_k$

$Var(Y) = \frac{1}{t^2} \sum_{i=1}^t Var(X_i) = \frac{Var(X)}{t}$

根据切比雪夫不等式：

\[
\Pr(|Y - E[Y]| \ge \epsilon E[Y]) = \Pr(|Y - F_k| \ge \epsilon F_k) \le \frac{Var(Y)}{(\epsilon F_k)^2} = \frac{Var(X)}{t \epsilon^2 F_k^2} = \frac{1}{3}
\]

所以以概率 $\ge \frac{2}{3}$，它是 $F_k$ 的 $\epsilon$-近似值。

如何将此概率提高到 $1-\delta$？

重复 $t$ 次并取中位数。

现在我们这样做 $t = c \log(1/\delta)$ 次，称它们为 $Y_1, ..., Y_t$

令
\[
Z_i = \begin{cases} 1 & \text{if } |Y_i - F_k| \le \epsilon F_k \\ 0 & \text{otherwise} \end{cases}
\]
所以它是一个 $\epsilon$-近似值。

那么，对于 $Z = \sum Z_i$，$E[Z] \ge \frac{2}{3}t$。

如果 $Z \ge \frac{t}{2}$，则中位数是一个 $\epsilon$-近似值。

\[
\text{Pr}(Z < \frac{t}{2}) = \text{Pr}(Z < E[Z](1 - \dots)) \le e^{-\dots}
\]

对于某个常数。

## 引理证明：

\[
\text{Var}(X) \le E[X^2] = \sum_{j=1}^n \frac{f_j}{m} \sum_{r=1}^{f_j} \frac{1}{f_j} m^2 (r^k - (r-1)^k)^2 = m \sum_j \sum_r (r^k - (r-1)^k)^2
\]

使用声明 $r^k - (r-1)^k \le k r^{k-1}$：

\[
\le m \sum_j \sum_r k r^{k-1} (r^k - (r-1)^k)
\le m \sum_j k f_j^{k-1} \sum_r (r^k - (r-1)^k)
= m \sum_j k f_j^{k-1} f_j^k
= k F_1 F_{2k-1}
\]

\[
\le k n^{1 - \frac{1}{k}} F_k^2
\]

参见第 11 页的声明 2。

## 声明：$r^k - (r-1)^k \le k r^{k-1}$

## 均值定理：

对于在 $[a, b]$ 上连续且在 $(a, b)$ 上可导的函数 $f$，则存在 $c \in (a, b)$ 使得：

\[
f'(c) = \frac{f(b)-f(a)}{b-a}
\]

因此，存在 $l \in [r-1, r]$ 使得：对于 $f(z)=z^k$

\[
f'(l) = \frac{f(r)-f(r-1)}{1}
\]

\[
k l^{k-1} = r^k - (r-1)^k
\]

因此，

\[
r^k - (r-1)^k = k l^{k-1} \le k r^{k-1}
\]

\[
F_1 F_{2k-1} = \left( \sum_i f_i \right) \left( \sum_i f_i^{2k-1} \right)
\]

\[
\le \left( \sum_i f_i \right) \left( f_*^{k-1} \sum_i f_i^k \right) \quad \text{其中 } f_* = \max_i f_i
\]

\[
\le \left( \sum_i f_i \right) \left( f_*^k \right)^{\frac{k-1}{k}} \left( \sum_i f_i^k \right)
\]

\[
\le \left( \sum_i f_i \right) \left( \sum_i f_i^k \right)^{\frac{k-1}{k}} \left( \sum_i f_i^k \right)
\]

\[
\stackrel{?}{\le} n^{1-\frac{1}{k}} \left( \sum_i f_i^k \right)^{\frac{1}{k}} \left( \sum_i f_i^k \right)^{\frac{k-1}{k}} \left( \sum_i f_i^k \right) = n^{1-\frac{1}{k}} F_k^2
\]

\[
\frac{1}{n} \sum_i x_i \le \left( \frac{1}{n} \sum_i x_i^k \right)^{\frac{1}{k}}
\]

算术-均值 $\le$ $k$ 次幂平均值

幂平均不等式。

## CMPSCI 711：更高级算法

## 向量 2：草图 $F_0$ 和 $F_2$

Andrew McGregor

## 哈希函数

### 定义

从 $A \to B$ 的函数族 $\mathcal{H}$ 是 $k$-wise 独立的，如果对于任何不同的 $x_1, ..., x_k \in A$ 和 $i_1, i_2, ..., i_k \in B$，

\[
\mathbb{P}_{h \in_R \mathcal{H}}[h(x_1) = i_1, h(x_2) = i_2, ..., h(x_k) = i_k] = \frac{1}{|B|^k}
\]

### 示例

假设 $A \subset \{0, 1, 2, ..., p-1\}$ 且 $B = \{0, 1, 2, ..., p-1\}$。那么，

\[
\mathcal{H} = \{h(x) = \sum_{i=0}^{k-1} a_i x^i \mod p : 0 \le a_0, a_1, ..., a_{k-1} \le p-1\}
\]

是一个 $k$-wise 独立的哈希函数族。

**注意。** 如果 $|B|$ 不是质数或 $|A| > |B|$，则需要更多想法。

