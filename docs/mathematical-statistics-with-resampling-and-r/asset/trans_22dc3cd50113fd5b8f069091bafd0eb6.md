

从此分布中，且 \(x_1, x_2, ..., x_n\) 为实际观测值。则 \(\theta\) 的似然函数为

```
\( L(\theta | x_1, x_2, ..., x_n) = P(X_1 = x_1, X_2 = x_2, ..., X_n = x_n) \\
= P(X_1 = x_1)P(X_2 = x_2) \cdots P(X_n = x_n) \\
= f(x_1; \theta)f(x_2; \theta) \cdots f(x_n; \theta) \\
= \prod_{i=1}^n f(x_i; \theta). \)
```

似然函数是 \(\theta\) 的函数，有时也写作 \(L(\theta) = L(\theta | x_1, x_2, ..., x_n)\)。

极大似然估计是一个值 \(\hat{\theta}\)，使得对所有 \(\theta\) 都有 \(L(\hat{\theta}) \ge L(\theta)\)。

## 似然函数，极大似然估计

似然函数 \(L(\theta) = L(\theta | x_1, x_2, ..., x_n)\) 在给定数据的情况下给出 \(\theta\) 的似然。极大似然估计 \(\hat{\theta}_{MLE}\) 是使似然最大化的 \(\theta\) 的值。

我们希望澄清的一点是，尽管 \(L(\theta | x_1, x_2, ..., x_n)\) 等于一个涉及 \(f(x_i; \theta)\) 的表达式，但这两个函数的考虑方式不同。当我们考虑密度 \(f(x; \theta)\) 时，我们将 \(x\) 视为变量，\(\theta\) 视为固定值；而当我们考虑似然 \(L(\theta | x_1, x_2, ..., x_n)\) 时，我们将 \(\theta\) 视为变量，\(x_i\) 视为固定值。

### 提议 6.1

设 \(X_1, X_2, ..., X_n\) 表示 \(n\) 个独立的伯努利随机变量，Bern(\(p\))，\(0 < p < 1\)。设 \(X = \sum_{i=1}^n X_i\)，即 1 的个数。\(p\) 的极大似然估计量为 \(\hat{p} = X/n\)。

证明：假设 \(x_i = 1\)，概率为 \(p\)，\(i = 1, 2, ..., n\)，并令 \(x = \sum_{i=1}^n x_i\)。

```
\( L(p) = P(X_1 = x_1, X_2 = x_2, ..., X_n = x_n) \\
= \prod_{i=1}^n P(X_i = x_i) \\
= \prod_{x_i=1} p \prod_{x_i=0} (1-p) \\
= p^{\sum_{i=1}^n x_i} (1-p)^{n - \sum_{i=1}^n x_i} \\
= p^x (1-p)^{n-x}. \)
```

求解 \(L'(p) = 0\) 得到 \(p\)，得到 \(\hat{p} = x/n\) 作为 \(L\) 的临界值。检查 \(L(p)\) 的图像或使用第一导数测试可证实 \(\hat{p}\) 是使 \(L(p)\) 最大化的值。因此，\(\hat{p} = X/n\) 是 \(p\) 的极大似然估计量。

### 备注

我们使用“估计量”一词来指代随机变量的函数（参见定义 5.1），但对于一组观测值 X1 = x1, X2 = x2,..., Xn = xn 的结果，我们称其为“估计值”。像 X̃ 这样的估计量是一条可以应用于新随机数据的规则；像 x̃ 这样的估计值是给定数据集的一个特定值。

在许多情况下，似然函数难以求导，因此我们采用对数求导法来寻找极大值。注意，由于对数是递增函数，如果 \(\hat{\theta}\) 是 \(\ln(L(\theta))\) 的极大值点，那么 \(\hat{\theta}\) 也是 \(L(\theta)\) 的极大值点。

### 示例 6.1

假设 x1 = 3, x2 = 4, x3 = 3, x4 = 7 来自一个参数 \(\lambda\) 未知的泊松分布。概率质量函数为 \(f(x; \lambda) = \lambda^x e^{-\lambda} / x!\)，x = 0, 1, 2, ...，因此似然函数为

```
L(\lambda) = f(x_1; \lambda)f(x_2; \lambda)f(x_3; \lambda)f(x_4; \lambda)
= \frac{\lambda^3 e^{-\lambda} \lambda^4 e^{-\lambda} \lambda^3 e^{-\lambda} \lambda^7 e^{-\lambda}}{3! 4! 3! 7!}
= \frac{\lambda^{17} e^{-4\lambda}}{3! 4! 3! 7!}
```

对两边取对数，然后对 \(\lambda\) 求导：

```
\ln(L(\lambda)) = 17 \ln(\lambda) - 4\lambda - \ln(3! 4! 3! 7!)
\frac{L'(\lambda)}{L(\lambda)} = 17 \frac{1}{\lambda} - 4.
```

令 \(L'(\lambda) = 0\)，我们发现 \(L(\lambda)\) 在 \(\hat{\lambda} = 17/4\) 处取得极大值，即四个观测值的平均值。第一导数测试证实这是一个全局极大值。

更一般地，

### 提议 6.2

设 x1, x2, ..., xn 是来自参数 \(\lambda\) 未知的泊松分布的随机样本。则 \(\lambda\) 的极大似然估计为 \(\hat{\lambda} = \bar{x}\)，即样本均值。

证明：习题。

### 备注

参照第 3.8 节中费城费城人队本垒打的例子，我们令 xi 表示第 i 场比赛击中的本垒打数，i = 1, 2, ..., 162，并假设这些值来自参数 \(\lambda\) 未知的泊松分布。我们之前指出 \(\sum_{i=1}^{162} x_i = 224\)，因此 \(\hat{\lambda} = \bar{x} = 224/162 = 1.3827\)。因此，我们用 \(P(X = x) = 1.383^x e^{-1.383} / x!\)，x = 0, 1, 2, ... 来建模每场比赛的本垒打数。

## 6.1.2 连续分布的极大似然估计

现在考虑来自连续分布的数据 \(X_1 = x_1, X_2 = x_2, \dots, X_n = x_n\) 的情况。如果我们要模仿离散情况，我们将计算 \(P(X_1 = x_1) P(X_2 = x_2) \cdots P(X_n = x_n)\)。但对于连续随机变量，\(P(X = a) = 0\)！

设 \(f(x)\) 表示连续随机变量 \(X\) 的概率密度函数，并回顾积分作为 \(y = f(x)\) 图像下方面积的解释。那么，对于足够小的 \(h > 0\)，

\(P(a - h < X < a + h) = \int_{a-h}^{a+h} f(x) dx \approx 2h f(a).\)

因此，\(P(a - h < X < a + h)\) 大致与 \(f(a)\) 成正比（见图 6.2）。

### 定义 6.2

设 \(f(x; \theta)\) 表示带有相关参数 \(\theta\) 的连续随机变量的概率密度函数。假设 \(X_1, X_2, \dots, X_n\) 是来自此分布的随机样本，且 \(X_1 = x_1, X_2 = x_2, \dots, X_n = x_n\) 是实际观测值。则 \(\theta\) 的 *似然函数* 为

\(L(\theta \mid x_1, x_2, \dots, x_n) = f(x_1; \theta) f(x_2; \theta) \cdots f(x_n; \theta).\) (6.1)

极大似然估计是一个统计量 \(\hat{\theta}\)，它最大化 \(L\)：对于所有 \(\theta\)，\(L(\hat{\theta}) \ge L(\theta)\)。

### 示例 6.2

设 \(X_1 = x_1, X_2 = x_2, X_3 = x_3, X_4 = x_4\) 为独立且来自概率密度函数 \(f(x; \lambda) = \lambda e^{-\lambda x}, x \ge 0\) 的指数分布。求 \(\lambda\) 的极大似然估计。

![](img/8b39554766b5ae2263c68dd2c62fa4d6_154_0.png)

图 6.2 用矩形估计 \(y = f(x)\) 下方的面积。

### 解

\( L(\lambda \mid x_1, x_2, x_3, x_4) = f(x_1; \lambda) f(x_2; \lambda) f(x_3; \lambda) f(x_4; \lambda) \\
= \lambda e^{-\lambda x_1} \lambda e^{-\lambda x_2} \lambda e^{-\lambda x_3} \lambda e^{-\lambda x_4} \\
= \lambda^4 e^{-\lambda(x_1+x_2+x_3+x_4)}. \)

因此，对 \(\lambda\) 对 \(L(\lambda)\) 求导，我们得到

\( L'(\lambda) = 4\lambda^3 e^{-\lambda \sum_{i=1}^4 x_i} + \lambda^4 e^{-\lambda \sum_{i=1}^4 x_i} \left( - \sum_{i=1}^4 x_i \right) \\
= e^{-\lambda \sum_{i=1}^4 x_i} \lambda^3 \left( 4 - \lambda \sum_{i=1}^4 x_i \right). \)

令 \(L'(\lambda) = 0\) 并求解 \(\lambda\) 得到 \( \hat{\lambda} = 1/((1/4) \sum_{i=1}^4 x_i) \)，即样本均值。我们也可以在求导前对似然取对数来求得估计值。

### 示例 6.3

设 \( X_1, X_2, \dots, X_n \) 表示来自概率密度函数 \( f(x; \theta) = \theta x^{\theta-1} \)（\( 0 < x < 1 \)，其中 \( \theta > 0 \)）的分布的随机样本。求 \(\theta\) 的极大似然估计量。

### 解

\( L(\theta) = f(X_1; \theta) f(X_2; \theta) \cdots f(X_n; \theta) \\
= \prod_{i=1}^n \theta X_i^{\theta-1} \\
= \theta^n \prod_{i=1}^n X_i^{\theta-1}. \)

对两边取对数，然后对 \(\theta\) 求导：

\( \ln(L(\theta)) = n \ln(\theta) + (\theta - 1) \sum_{i=1}^n \ln(X_i) \)
\( \frac{L'(\theta)}{L(\theta)} = \frac{n}{\theta} + \sum_{i=1}^n \ln(X_i). \)

令 \(L'(\theta) = 0\) 并求解 \(\theta\) 得到估计量 \( \hat{\theta} = -n / (\sum_{i=1}^n \ln(X_i)) \)。因此，例如，如果 \( X_1 = 0.35, X_2 = 0.28, X_3 = 0.41 \)，则 \(\theta\) 的极大似然估计为 \( \hat{\theta} = -3 / (\ln(0.35) + \ln(0.28) + \ln(0.41)) = 0.9333 \)。

### 示例 6.4

设 \( X_1, X_2, \dots, X_n \overset{\text{i.i.d.}}{\sim} \text{Unif}[0, \beta] \)，概率密度函数 \( f(x; \beta) = 1/\beta \)，其中 \( 0 \le x \le \beta \)。求 \(\beta\) 的极大似然估计量。
