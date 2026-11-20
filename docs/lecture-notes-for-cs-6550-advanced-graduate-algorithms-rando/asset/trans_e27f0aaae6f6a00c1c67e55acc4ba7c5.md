

免责声明：这些笔记未经过通常保留给正式出版物的审查。

### 定理 4.1 切尔诺夫界
设 $X_1, X_2, ..., X_n$ 为独立随机变量，其中 $0 \le X_i \le 1$。令 $X = \sum_{i=1}^n X_i, \mu = E[X]$。则对于 $0 \le \delta \le 1$，有 $Pr[X \ge (1+\delta)\mu] \le e^{-\frac{\delta^2 \mu}{3}}$ 且 $Pr[X \le (1-\delta)\mu] \le e^{-\frac{\delta^2 \mu}{2}}$。

## 4.1 热身示例：中位数估计

### 4.1.1 问题定义

### 定义 4.2 $\epsilon$ - 近似中位数
给定无序列表 $S = [X_1, X_2, ..., X_m]$，为简化起见，假设 $X$ 互不相同。$y$ 的秩由 $rank(y) = |\{x \in S : x \le y\}|$ 给出。

目标是找到 $S$ 的一个 $\epsilon$ - 近似中位数。即，给定 $\epsilon > 0$，找到 $y \in S$，使得 $\frac{m}{2} - \epsilon m < rank(y) < \frac{m}{2} + \epsilon m$。

### 4.1.2 解法

直觉是从列表中选择一些随机元素，并输出这些元素的中位数。然后证明该中位数是一个 $\epsilon$ - 近似中位数。算法 1 从 $S$ 中选择 $t \ge \frac{2}{\epsilon^2} \log \frac{2}{\delta}$ 个随机元素，然后对这些随机元素进行排序并输出中位数。

```
Algorithm 1: Find median
input : An unordered list S = [X1, X2, ..., Xm].
output: One integer represents the median
1 R = [r1, r2, ..., rt] <- choose t random elements from S;
2 sort(R);
3 return median(R)
```

### 4.1.3 分析

### 断言 4.3
假设 $p$ 是算法 1 返回的中位数。

$Pr[p \text{ 是 } \epsilon - \text{近似中位数}] \ge 1 - \delta$

这意味着 $p$ 是中位数的 $(\epsilon, \delta) - \text{近似值。}$

证明：将 $S$ 分为 3 部分：

$S_L = \{y \in S : rank(y) \le \frac{m}{2} - \epsilon m\}$
$S_M = \{y \in S : \frac{m}{2} - \epsilon m < rank(y) < \frac{m}{2} + \epsilon m\}$
$S_U = \{y \in S : rank(y) \ge \frac{m}{2} + \epsilon m\}$

如果 $|R \cap S_L| < \frac{t}{2}$ 和 $|R \cap S_U| < \frac{t}{2}$ 都成立，则 $p = r_t \in S_M$，这意味着 $p$ 是一个 $\epsilon - \text{近似中位数。}$ 我们只需证明 $|R \cap S_L| < \frac{t}{2}$。另一个不等式将通过类似的论证得出。

设随机变量 $X_i$ 表示元素 $r_i$ 是否属于 $S_L$，并令 $X$ 为 $X_i$ 的总和。

$X_i = \begin{cases} 1, & \text{若 } r_i \in S_L; \\ 0, & \text{否则。} \end{cases}$
$X = \sum_{i=1}^t X_i$
$E[X_i] = \frac{\frac{m}{2} - \epsilon m}{m} = \frac{1}{2} - \epsilon$
$\mu = E[X] = t(\frac{1}{2} - \epsilon)$

现在我们可以使用切尔诺夫界：

$Pr[X \ge \frac{t}{2}] = Pr[X \ge \mu + \epsilon t]$
$\le Pr[X \ge \mu(1 + 2\epsilon)]$
$\le e^{-(2\epsilon)^2 (\frac{1}{2} - \epsilon)t}$
$\le e^{-\frac{4}{3} \epsilon^2 t}$
$\le \frac{\delta}{2}$

因此，

$Pr[|R \cap S_L| \ge \frac{t}{2}] \le \frac{\delta}{2}$

类似地，

$Pr[|R \cap S_U| \ge \frac{t}{2}] \le \frac{\delta}{2}$
$Pr[|R \cap S_L| \ge \frac{t}{2} \text{ 或 } |R \cap S_U| \ge \frac{t}{2}] \le \frac{\delta}{2} + \frac{\delta}{2} = \delta$

$Pr[p \text{ 是 } \epsilon - \text{近似中位数}] \ge 1 - \delta$

## 4.2 流式处理

### 4.2.1 问题定义

### 定义 4.4 流式处理
逐个获取 $m$ 个元素 $X_1, X_2, ..., X_m$，其中 $X_i \in \{1, 2, ..., n\}$（$X_i$ 可重复）。$m$ 非常大，因此我们无法存储整个数据流。

设 $f_i$ 为数据流中数字 $i$ 的频率。令 $f = (f_1, f_2, ..., f_n)$。

### 定义 4.5 蓄水池采样
在不事先知道 $m$ 的情况下，从 $\{X_1, X_2, ..., X_m\}$ 中均匀随机选择一个元素 $S$。

问题是，给定一个函数 $g(f_i)$，其中 $g(0) = 0$，计算 $\sum_{i=1}^n g(f_i)$。

### 4.2.2 解法

算法 2 解决了蓄水池采样问题。详细分析将在后续章节中给出。

```
Algorithm 2: Reservoir Sampling
input : streaming elements X_1, X_2, ...
output : one randomly chosen integer.
1 set S ← X_1;
2 for t > 1 do
3   upon seeing the t-th element X_t, with probability 1/t set S = X_t
4 return S
```

为了计算 $\sum_{i=1}^n g(f_i)$，我们引入无偏估计量：一个随机变量 $X$，其中

$E[X] = \sum_{i=1}^n g(f_i)$

算法 3 是 AMS 算法 [AMS]，展示了如何计算 $X$。

```
Algorithm 3: AMS algorithm
input : streaming elements X_1, X_2, ...
output : Integer X
1 use Reservoir Sampling to choose random index J ∈ {1, 2, ..., m};
2 r ← |{j ≥ J : X_j = X_J}| ; // of occurrences of x_J after J
3 X ← m × (g(r) - g(r - 1));
4 return X;
```

### 4.2.3 分析

对于算法 2，$S = X_i$ 意味着在看到第 $i$ 个元素时设置 $S$，之后不再设置 $S$。对于某个时间 $t \ge i$，$S = X_i$ 的概率为

$Pr[S = X_i] = \frac{1}{i} \times (1 - \frac{1}{i+1}) \times (1 - \frac{1}{i+2}) \times ... \times (1 - \frac{1}{t})$
$= \frac{1}{i} \times \frac{i}{i+1} \times \frac{i+1}{i+2} \times ... \times \frac{t-1}{t}$
$= \frac{1}{t}$

我们只需跟踪一个数字 $S$，因此获得 $S$ 需要 $O(\log n)$ 位的空间。获得 $k$ 个样本需要 $O(k \log n)$ 位的空间。

现在分析算法 3。$X$ 是该算法的输出。

### 断言 4.6

$E[X] = \sum_{i=1}^n g(f_i)$

证明：

$E[X] = Pr[X_j = i]E[X|X_j = i] = \sum_i \frac{f_i}{m} \sum_{r=1}^{f_i} \frac{m(g(r) - g(r-1))}{f_i} = \sum_i g(f_i)$

## 4.3 示例：频率矩

对于整数 $k \ge 1$，第 $k$ 阶频率矩表示为

$F_k = \sum_{i=1}^n f_i^k.$

本节的目标是计算 $F_k$ 的 $(\epsilon, \delta)$-近似值。注意 $g(r) = r^k$，其中 $g$ 起着与上一节相同的作用。我们现在可以将上一节的 AMS 算法应用于此函数 $g$。则

$X = m(r^k - (r-1)^k).$

我们知道 $E[X] = F_k$。然后，我们可以进行 $l$ 次独立试验以得到 $X_1, ..., X_l$，并输出 $\frac{1}{l} \sum_{i=1}^l X_i$，这是 $E[X]$ 因此也是 $F_k$ 的无偏估计量。为了表明这些值以高概率接近，我们计划证明 $\text{Var}[X]$ 很小并应用切比雪夫不等式。为此，我们使用以下引理。

### 引理 4.7
$\text{Var}[X] \le k n^{1-1/k} F_k^2.$

然后对于

$l = \frac{3 \text{Var}[X]}{\epsilon^2 E[X]^2} \le \frac{3 k n^{1-1/k} F_k^2}{\epsilon^2 F_k^2} = 3 k n^{1-1/k} \epsilon^{-2}$

令 $Y = \frac{1}{l} \sum_{i=1}^l X_i$，即 $l$ 次独立试验的均值。现在我们计算 $Y$ 的期望值和方差。

$E[Y] = E[X_i] = F_k$
$\text{Var}[Y] = \frac{1}{l^2} \sum_{i=1}^l \text{Var}[X_i] = \frac{\text{Var}[X]}{l} = \frac{\epsilon^2 E[X]^2}{3} = \frac{\epsilon^2 F_k^2}{3}$

然后根据切比雪夫不等式，我们有

$Pr[|Y - E[Y]| \ge \epsilon E[Y]] = Pr[|Y - F_k| \ge \epsilon F_k]$

