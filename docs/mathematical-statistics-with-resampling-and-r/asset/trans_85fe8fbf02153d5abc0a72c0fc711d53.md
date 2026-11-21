

### 定理 B.2
设 $X \sim \text{Geom}(p)$。则

$$
E[X] = \frac{1}{p} \quad \text{Var}[X] = \frac{1}{p^2}.
$$ (B.8)

## B.4 负二项分布

掷一枚公平的六面骰子，直到出现第8次“2”。这发生在第30次掷骰子的概率是多少？更一般地，考虑一系列独立的伯努利试验，每次试验的成功概率为p。第r次成功发生在第x次试验的概率是多少？设X表示第r次成功发生的试验。那么X服从参数为r和p的负二项分布，其概率质量函数为

$$
P(X=x) = \binom{x-1}{r-1} p^r (1-p)^{x-r}, \quad x=r, r+1, r+2, \dots.
$$ (B.9)

如果第r次成功发生在第x次试验，那么在前(x-1)次试验中必须有(r-1)次成功。有$\binom{x-1}{r-1}$种方式来选择成功发生的试验；此外，r次成功和(x-r)次失败的概率为$p^r (1-p)^{x-r}$。

### 示例 B.6
掷一枚公平的六面骰子，第8次出现“2”发生在第30次掷骰子的概率为$P(X=30) = \binom{30-1}{8-1}(1/6)^8(5/6)^{22} = 0.0168$。$\square$

我们验证公式B.9确实是一个概率质量函数：

$$
\begin{aligned}
\sum_{x=r}^{\infty} \binom{x-1}{r-1} p^r (1-p)^{x-r} &= \sum_{y=0}^{\infty} \binom{y+r-1}{r-1} p^r (1-p)^y \quad \text{令 } y=x-r \\
&= \frac{p^r}{(1-(1-p))^r} \\
&= 1,
\end{aligned}
$$

这里我们使用恒等式

$$
\frac{1}{(1-w)^n} = \sum_{k=0}^{\infty} \binom{k+m-1}{m-1} w^k.
$$

### 定理 B.3
设$X$为参数为$r$和$p$的负二项随机变量。则

$$
E[X] = \frac{r}{p} \qquad \text{Var}[X] = \frac{r(1-p)}{p^2}
$$ (B.10)

证明 设$X_1$表示直到第一次成功所需试验次数的几何随机变量，$X_2$表示第一次成功后直到第二次成功所需的额外试验次数的几何随机变量，……，$X_r$表示在$(r-1)$次成功后直到第$r$次成功所需的额外试验次数。那么\( X = \sum_{j=1}^r X_j \)，并且由于\( X_i, i = 1, 2, ..., r \)是独立的，我们有

$$
\begin{aligned}
E[X] &= \sum_{i=1}^r E[X_i] = \sum_{i=1}^r \frac{1}{p} = \frac{r}{p} \\
Var[X] &= \sum_{i=1}^r Var[X_i] = \sum_{i=1}^r \frac{1-p}{p^2} = \frac{r(1-p)}{p^2}.
\end{aligned}
$$

## B.5 超几何分布

假设某学院有\( M \)名女性和\( N \)名男性。你组建一个大小为\( n \)（\( n \le \min(M, N) \)）的委员会。有\( \binom{M+N}{n} \)种方式来选择委员会，其中\( \binom{M}{x} \binom{N}{n-x} \)种包含\( x \)名女性和\( (n-x) \)名男性。假设委员会是随机选择的，并设\( X \)表示委员会中的女性人数。那么\( X \)被称为超几何随机变量，其概率质量函数为

$$
f(x) = P(X = x) = \frac{\binom{M}{x} \binom{N}{n-x}}{\binom{M+N}{n}}, \quad x = 0, 1, 2, ..., n; x \le \min(M, N); x \ge n - M.
$$ (B.11)

使用表B.1来可视化此情况很有帮助。表中的四个单元格\( (n, n-x, M-x, N-n+x) \)都不能为负，这导致对\( x \)范围的四个约束。例如，如果委员会大小为\( n = 300 \)，而学院中只有\( N = 250 \)名男性，那么委员会中必须至少有\( n - N = 50 \)名女性。

由于每个大小为\( n \)的委员会可以有\( 0, 1, 2, ..., \)或\( n \)名女性任职，因此\( \sum_{x=0}^n \binom{M}{x} \binom{N}{n-x} = \binom{M+N}{n} \)，即从\( M+N \)人中选出的大小为\( n \)的委员会总数。因此\( \sum_{x=0}^n f(x) = 1 \)。

### 定理 B.4
对于参数为\( M, N \)和\( n \)的超几何变量\( X \),

$$
E[X] = \frac{nM}{M+N} \qquad Var[X] = \frac{nMN(M+N-n)}{(M+N)^2(M+N-1)}
$$

证明 在有\( M \)名女性和\( N \)名男性的学院中，选择一个大小为\( n \)（\( n \le \min(M, N) \)）的委员会。如果第\( j \)个被选中的人是女性，则令\( X_j = 1 \)，否则\( X_i = 0 \)，

### 表 B.1 超几何分布表

| | 女性 | 男性 | 总计 |
|---|---|---|---|
| 在委员会中 | \( x \) | \( n - x \) | \( n \) |
| 不在委员会中 | \( M - x \) | \( N - n + x \) | \( M + N - n \) |
| 总计 | \( M \) | \( N \) | \( M + N \) |

\( i = 1, 2, \dots, n \)。那么$P(X_i = 1) = M/(M + N)$，所以$E[X_i] = 1 \times P(X_i = 1) + 0 \cdot P(X_i = 0) = M/(M + N)$。因此，$X = \sum_{i=1}^n X_i$给出了委员会中的女性人数，并且

$$
E[X] = \sum_{i=1}^n E[X_i] = \sum_{i=1}^n \frac{M}{M + N} = \frac{nM}{M + N}.
$$

现在，根据推论9.2，并且由于对称性$\text{Cov}[X_i, X_j] = \text{Cov}[X_1, X_2]$，我们有

$$
\begin{aligned}
\text{Var}[X] &= \sum_{i=1}^n \text{Var}[X_i] + 2 \sum_I \sum_J \text{Cov}[X_i, X_j] \tag{B.12} \\
&= \frac{nNM}{(M + N)^2} + n(n - 1)\text{Cov}[X_1, X_2] \tag{B.13}
\end{aligned}
$$

现在，考虑$ n = M + N $的情况。那么$ X = M $，因为学院中*所有*女性都必须被选中。在这种情况下，$\text{Var}[X] = 0$。因此，根据公式B.13，我们有

$$
\text{Cov}[X_1, X_2] = - \frac{MN}{(M + N)^2(M + N - 1)}.
$$

因此，在一般情况下（$n$不一定等于$ M + N $），公式B.13给出

$$
\text{Var}[X] = \frac{nMN}{(M + N)^2} \cdot \frac{M + N - n}{M + N - 1}.
$$

这确立了结果。

## B.6 泊松分布

### 定义 B.1
取值范围为$0, 1, 2, \dots$的离散随机变量$X$若其概率质量函数为参数$\lambda > 0$的泊松分布，则称其服从泊松分布

$$
f(x) = P(X = x) = \frac{\lambda^x e^{-\lambda}}{x!}, \quad x = 0, 1, 2, \dots.
$$ (B.14)

我们可以看出公式B.14是一个概率质量函数，因为

$$
\sum_{x=0}^\infty \frac{\lambda^x e^{-\lambda}}{x!} = e^{-\lambda} \sum_{x=0}^\infty \frac{\lambda^x}{x!} = e^\lambda e^{-\lambda} = 1.
$$

泊松分布常用于建模计数。

### 示例 B.7
假设某公司网页上的印刷错误数量服从参数为\(\lambda = 1.5\)的泊松随机变量。求给定页面上最多有两个印刷错误的概率。

**解答** 设\(X\)表示网页上的印刷错误数量。那么概率由\(f(x) = 1.5^x e^{-1.5}/x!, x = 0, 1, 2, ...\)给出，所以\(F(2) = e^{-1.5}(1 + 1.5 + 1.5^2/2!) \approx 0.8088\)。

以下证明留作练习。

### 定理 B.5
设\(X\)为参数\(\lambda > 0\)的泊松随机变量。则，

$$
E[X] = \lambda \quad \text{Var}[X] = \lambda.
$$

以下定理使我们能够处理泊松随机变量的和。

### 定理 B.6
设\(X_1, X_2, ..., X_n\)为参数分别为\(\lambda_1, \lambda_2, ..., \lambda_n\)的独立泊松随机变量。那么\(X = X_1 + X_2 + ... + X_n\)服从参数为\(\lambda_1 + \lambda_2 + ... + \lambda_n\)的泊松分布。

**证明** 我们将对\(n = 2\)的情况进行证明。

$$
\begin{aligned}
P(X_1 + X_2 = m) &= \sum_{j=0}^m P(X_1 = j, X_2 = m - j) \\
&= \sum_{j=0}^m P(X_1 = j) P(X_2 = m - j) \\
&= \sum_{j=0}^m \frac{\lambda_1^j e^{-\lambda_1}}{j!} \frac{\lambda_2^{m-j} e^{-\lambda_2}}{(m - j)!} \\
&= e^{-(\lambda_1 + \lambda_2)} \sum_{j=0}^m \frac{m!}{j!(m - j)!} \frac{\lambda_1^j \lambda_2^{m-j}}{m!} \\
&= \frac{e^{-(\lambda_1 + \lambda_2)}}{m!} \sum_{j=0}^m \frac{m!}{j!(m - j)!} \lambda_1^j \lambda_2^{m-j} \\
&= \frac{e^{-(\lambda_1 + \lambda_2)}}{m!} (\lambda_1 + \lambda_2)^m,
\end{aligned}
$$

其中最后一个等式来自二项定理。因此，\(X_1 + X_2\)服从参数为\(\lambda_1 + \lambda_2\)的泊松分布。

可以使用归纳法证明来将其扩展到$n$个泊松随机变量的和。

## B.7 均匀分布

### 定义 B.2
随机变量$X$在区间$[a, b]$（$a < b$）上服从均匀分布，若其概率密度函数为

$$
f(x) = \begin{cases} \frac{1}{b-a}, & a \le x \le b, \\ 0, & \text{否则} . \end{cases} \quad \text{(B.16)}
$$

我们记作$X \sim \text{Unif}[a, b]$。

我们也可以通过对概率密度函数进行相应调整，来定义区间$(a, b)$、$(a, b]$和$[a, b)$上的均匀分布。

### 定理 B.7
设$X \sim \text{Unif}[a, b]$。则

$$
E[X] = \frac{a+b}{2}, \quad \text{Var}[X] = \frac{(b-a)^2}{12}. \quad \text{(B.17)}
$$

### 提议 B.1
设$X \sim \text{Unif}[0, \theta]$。则$X/\theta \sim \text{Unif}[0, 1]$。

**证明** 练习。

## B.8 指数分布

### 定义 B.3
随机变量$X$若其概率密度函数为参数$\lambda > 0$的指数分布，则称其服从指数分布

$$
f(x) = \lambda e^{-\lambda x}, \quad x \ge 0. \quad \text{(B.18)}
$$

我们将写作$X \sim \text{Exp}(\lambda)$。

另一种常见的参数化是

$$
f(x) = \frac{1}{\rho} e^{-x/\rho}, \quad x \ge 0, \quad \text{(B.19)}
$$

其中$\rho = 1/\lambda > 0$。这里，$\rho$是一个尺度参数——将其加倍相当于将所有值加倍——并且等于分布的均值。

### 定理 B.8
设$X$服从参数$\lambda > 0$的指数分布。则

$$
E[X] = \frac{1}{\lambda} = \rho. \quad \text{Var}[X] = \frac{1}{\lambda^2} = \rho^2. \quad \text{(B.20)}
$$

指数分布用于建模等待时间：即连续事件发生之间的时间，例如客群之间的时间

