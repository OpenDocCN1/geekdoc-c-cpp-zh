

### 符合性

more() 不接受任何参数，并返回 void。

```
setmore():
    result: 1 × 1
```

```
setmore(onoff), setmoreonexit(onoff):
    onoff: 1 × 1
    result: void
```

### 诊断

无。

### 另请参见

- [P] more — 按键后继续
- [M-4] io — I/O 函数

## [M-5] _negate() — 对实矩阵求负

### 语法

void _negate(real matrix X)

### 描述

_negate(X) 会快速地将 X 替换为 -X。

### 备注

编写 _negate(X) 比编写 X = -X 执行速度更快。

但是，编写
B = A
_negate(B)
的执行速度并不比编写
B = -A
更快。

### 符合性

| | |
|---|---|
| X: | r × c |
| result: | void |

### 诊断

无。X 可以是视图。

### 另请参见

[M-4] utility — 矩阵实用函数

## [M-5] norm() — 矩阵和向量范数

### 语法

```
real scalar norm(numeric matrix A)
real scalar norm(numeric matrix A, real scalar p)
```

### 描述

norm(A) 返回 norm(A, 2)。

norm(A, p) 返回指定 p 的 A 的范数值。p 的可能值及其含义取决于 A 是向量还是矩阵。

当 A 为向量时，norm(A, p) 返回

```
sum(abs(A) :^ p) ^ (1/p) if 1 <= p < .
max(abs(A)) if p >= .
```

当 A 为矩阵时，返回的是

| p | norm(A, p) |
|---|---|
| 0 | sqrt(trace(conj(A)'A)) |
| 1 | max(colsum(abs(A))) |
| 2 | max(svdsv(A)) |
| . | max(rowsum(abs(A))) |

### 备注

norm(A) 和 norm(A, p) 计算向量范数和矩阵范数。A 可以是实数或复数，当它是矩阵时，不必是方阵。

上面呈现的公式并非计算中实际使用的公式。在向量范数情况下，当 1 <= p < . 时，该公式应用于 A: /max(abs(A))，然后将结果乘以 max(abs(A))。这可防止数值溢出。在计算 p = 0 的矩阵范数时，也使用了类似的技术，该技术还避免了存储 conj(A)'A。

### 符合性

| | |
|---|---|
| norm(A): | |
| A: | r × c |
| result: | 1 × 1 |
| norm(A, p): | |
| A: | r × c |
| p: | 1 × 1 |
| result: | 1 × 1 |

### 诊断

如果 A 为空，norm() 被定义为返回 0；如果 A 的任何元素缺失，则返回缺失值。

如果 p 超出范围，norm(A, p) 会中止并报错。当 A 为向量时，p 必须大于或等于 1。当 A 为矩阵时，p 必须是 0、1、2 或 .（缺失值）。

如果请求 2-范数且奇异值分解不收敛，norm(A) 和 norm(A, p) 将返回缺失值；这种情况不应发生；参见 [M-5] svd()。

### 另请参见

- [M-4] matrix — 矩阵函数

## [M-5] normal() — 累积分布、逆累积分布和密度

### 语法

### 高斯正态

```
f = normalden(z)
f = normalden(x, sd)
f = normalden(x, mean, sd)
p = normal(z)
z = invnormal(p)
ln(f) = Lnormalden(z)
ln(f) = Lnormalden(x, sd)
ln(f) = Lnormalden(x, mean, sd)
ln(p) = Lnormal(z)
```

### 二项分布

```
p = binomial(z1, z2, rho)
```

### Beta 分布

```
f = betaden(a, b, x)
p = ibeta(a, b, x)
q = ibetatail(a, b, x)
x = invibeta(a, b, p)
x = invibetatail(a, b, q)
```

### 二项分布

```
pk = binomialp(n, k, pi)
p = binomial(n, k, pi)
q = binomialtail(n, k, pi)
pi = invbinomial(n, k, p)
pi = invbinomialtail(n, k, q)
```

### 卡方分布

```
p = chi2(n, x)
q = chi2tail(n, x)
x = invchi2(n, p)
x = invchi2tail(n, q)
```

### Dunnett 多重比较

```
p = dunnetprob(k, df, x)
x = invdunnetprob(k, df, p)
```

### F 分布

```
f = Fden(n1, n2, Fstat)
p = F(n1, n2, Fstat)
q = Ftail(n1, n2, Fstat)
Fstat = invF(n1, n2, p)
Fstat = invFtail(n1, n2, q)
```

### Gamma 分布

```
f = gammaden(a, b, g, x)
p = gammap(a, x)
q = gammaptail(a, x)
x = invgammap(a, p)
x = invgammatail(a, q)
dg/da = dgammapda(a, x)
dg/dx = gammadpdax(a, x)
d2g/da2 = dgammapdada(a, x)
d2g/dadx = dgammapdadx(a, x)
d2g/dx2 = dgammadpdx(a, x)
```

### 超几何分布

```
pk = hypergeometricp(N, K, n, k)
p = hypergeometric(N, K, n, k)
```

### 负二项分布

```
pk = nbinomialp(n, k, p)
p = nbinomial(n, k, p)
q = nbinomialtail(n, k, p)
p = invnbinomial(n, k, p)
pi = invnbinomialtail(n, k, q)
```

### 非中心 Beta 分布

```
f = nbetaden(a, b, L, x)
p = nbeta(a, b, L, x)
x = invnbeta(a, b, L, p)
```

### 非中心卡方分布

```
p = nchi2(n, L, x)
x = invnchi2(n, L, p)
L = npnchi2(n, x, p)
```

### 非中心 F 分布

```
f = nFden(n1, n2, L, F)
q = nFtail(n1, n2, L, F)
F = invnFtail(n1, n2, L, q)
```

### 泊松分布

```
pk = poissonp(mean, k)
p = poisson(mean, k)
q = poissontail(mean, k)
m = invpoisson(k, p)
m = invpoissontail(k, q)
```

### Student's t 分布

```
f = tden(n, t)
q = ttail(n, t)
t = invttail(n, q)
```

### Tukey 学生化极差

```
p = tukeyprob(k, df, x)
x = invtukeyprob(k, df, p)
```

其中：

- 1. 所有函数均返回实数，且所有参数均为实数。
- 2. 左侧符号用于帮助解释返回值的含义：
  - f = 密度值
  - pk = 离散结果 K 的概率，即 Pr(K = k)
  - p = 左累积概率
    - p = Pr(−∞ < 统计量 <= x)（连续型）
    - = Pr(0 <= K <= k)（离散型）
  - q = 右累积概率
    - = 1 − p（连续型）
    - = Pr(K >= k) = 1 − p + pk（离散型）
- 3. 超几何分布。
  - N = 总体中的对象数量
  - K = 总体中具有感兴趣特征的对象数量，K < N
  - n = 样本大小，n < N
  - k = 样本中具有感兴趣特征的对象数量，max(0, n − N + K) <= k <= min(K, n)
- 4. 负二项分布：n > 0，且可以是非整数。

### 描述

上述函数返回密度值、累积分布、逆累积分布，在某一情况下还返回指示概率密度函数的导数。这些函数与同名的 Stata 函数对应，事实上就是 Stata 函数。

有关函数详情，请参见 [D] 函数中的“概率分布和密度函数”。在上述语法图中，部分参数已重命名，以期有助于理解，但函数参数与底层 Stata 函数一一对应。

### 备注

备注按以下标题呈现：

- R-一致性
- 关于 ibinomial() 和 ibinomialtail() 的说明
- 关于 ibeta() 的说明
- 关于 gammap() 的说明

### R-conformability

上述函数通常用于标量参数，并返回标量结果：

```
: x = chi2(10, 12)
: x
.7149434997
```

不过，参数也可以是向量或矩阵。例如：

```
: x = chi2((10,11,12), 12)
: x
      1           2           3
+---------------------------------------------+
1 |  .7149434997   .6363567795   .5543203586  |
+---------------------------------------------+
```

```
: x = chi2(10, (12,12.5,13))
: x
      1           2           3
+---------------------------------------------+
1 |  .7149434997   .7470146767   .7763281832  |
+---------------------------------------------+
```

```
: x = chi2((10,11,12), (12,12.5,13))
: x
      1           2           3
+---------------------------------------------+
1 |  .7149434997   .6727441644   .6309593164  |
+---------------------------------------------+
```

在最后一个示例中，数字分别对应 chi2(10,12)、chi2(11,12.5) 和 chi2(12,13)。

参数要求为 r-一致性（参见 [M-6] 术语表），因此：

```
: x = chi2((10\11\12), (12,12.5,13))
: x
```

| | 1 | 2 | 3 |
|---|---|---|---|
| 1 | .7149434997 | .7470146767 | .7763281832 |
| 2 | .6363567795 | .6727441644 | .7066745906 |
| 3 | .5543203586 | .593595568 | .6309593164 |

这对应于

| | 1 | 2 | 3 |
|---|---|---|---|
| 1 | chi2(10, 12) | chi2(10, 12.5) | chi2(10, 13) |
| 2 | chi2(11, 12) | chi2(11, 12.5) | chi2(11, 13) |
| 3 | chi2(12, 12) | chi2(12, 12.5) | chi2(12, 13) |

### 关于 invbinomial() 和 invbinomialtail() 的说明

invbinomial(n, k, p) 和 invbinomialtail(n, k, q) 用于计算成功概率 pi 的置信区间。invbinomial() 返回概率 pi，使得在 n 次试验中观察到 k 次或更少成功的概率为 p。invbinomialtail() 返回概率 pi，使得在 n 次试验中观察到 k 次或更多成功的概率为 q。

### 关于 ibeta() 的说明

ibeta(a, b, x) 称为累积 Beta 分布，也称为不完全 Beta 函数 I_x(a, b)。

### 关于 gammap() 的说明

gammap(a, x) 称为累积 Gamma 分布，也称为不完全 Gamma 函数 P(a, x)。

### 符合性

所有函数都要求参数为 r-一致性；参见上文的 R-一致性。返回的是一个矩阵，其行数为参数中的最大行数，列数为参数中的最大列数，包含逐元素计算的结果。

### 诊断

当参数超出范围时，所有函数均返回缺失值。

