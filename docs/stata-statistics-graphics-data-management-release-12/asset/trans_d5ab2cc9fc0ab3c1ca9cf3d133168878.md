

rbeta(r, c, a, b) 返回一个包含 β 随机变量的 r × c 实数矩阵。实数矩阵 a 和 b 包含 β 形状参数。矩阵 a 和 b 必须是 r-一致性的，其中 i = max(rows(a), rows(b)) 且 j = max(cols(a), cols(b))。

rbinomial(r, c, n, p) 返回一个包含二项分布随机变量的 r × c 实数矩阵。实数矩阵 n 和 p 包含试验次数和概率参数。矩阵 n 和 p 必须是 r-一致性的，其中 i = max(rows(n), rows(p)) 且 j = max(cols(n), cols(p))。

rchi2(r, c, df) 返回一个包含卡方分布随机变量的 r × c 实数矩阵。实数矩阵 df 包含自由度参数，其中 i = rows(df) 且 j = cols(df)。

rdiscrete(r, c, p) 返回一个包含来自由向量 p 中的概率指定的离散分布的随机变量的 r × c 实数矩阵，向量 p 的长度为 k。离散变量的范围是 1, 2, ..., k。使用 Walker (1977) 的别名方法从离散分布中采样。

rgamma(r, c, a, b) 返回一个包含伽马分布随机变量的 r × c 实数矩阵。实数矩阵 a 和 b 分别包含伽马形状参数和尺度参数。矩阵 a 和 b 必须是 r-一致性的，其中 i = max(rows(a), rows(b)) 且 j = max(cols(a), cols(b))。

rhypergeometric(r, c, N, K, n) 返回一个包含超几何分布随机变量的 r × c 实数矩阵。整数矩阵 N 包含总体大小，整数矩阵 K 包含每个总体中具有感兴趣属性的元素数量，整数矩阵 n 包含样本大小。矩阵 N、K 和 n 必须是 r-一致性的，其中 i = max(rows(N), rows(K), rows(n)) 且 j = max(cols(N), cols(K), cols(n))。

rnbinomial(r, c, n, p) 返回一个包含负二项分布随机变量的 r × c 实数矩阵。当矩阵 n 的元素为整数值时，rnbinomial() 返回在第 n 次成功之前的失败次数，其中单次抽取的成功概率包含在实数矩阵 p 中。n 的元素也可以是非整数但必须为正。矩阵 n 和 p 必须是 r-一致性的，其中 i = max(rows(n), rows(p)) 且 j = max(cols(n), cols(p))。

rnormal(r, c, m, s) 返回一个包含正态（高斯）分布随机变量的 r × c 实数矩阵。实数矩阵 m 和 s 分别包含均值和标准差参数。矩阵 m 和 s 必须是 r-一致性的，其中 i = max(rows(m), rows(s)) 且 j = max(cols(m), cols(s))。

rpoisson(r, c, m) 返回一个包含泊松分布随机变量的 r × c 实数矩阵。实数矩阵 m 包含泊松均值参数，其中 i = rows(m) 且 j = cols(m)。

rt(r, c, df) 返回一个包含学生 t 分布随机变量的 r × c 实数矩阵。实数矩阵 df 包含自由度参数，其中 i = rows(df) 且 j = cols(df)。

## 备注

此处描述的函数生成随机变量。每个生成器的参数限制与 Stata 随机数函数中记录的相同，除了 rdiscrete()，它没有 Stata 对应函数。

在以下示例中，我们生成并汇总 1,000 个均值为 3、标准差为 1 的随机正态偏差值。

```
: rseed(18579)
: x = rnormal(1000, 1, 3, 1)
: meanvariance(x)
```

| 1 |
|---|
| 2.942981879 |
| 1.061992176 |

下一个示例使用一个 1 × 3 伽马形状参数向量来生成一个 1000 × 3 伽马随机变量矩阵 X。

```
: a = (0.5,1.5,2.5)
: rseed(19579)
: X = rgamma(1000,1,a,1)
: mean(X)
```

| 1 | 2 | 3 |
|---|---|---|
| .5339343609 | 1.510028772 | 2.451447187 |

```
: diagonal(variance(X))'
```

| 1 | 2 | 3 |
|---|---|---|
| .6129792956 | 1.669457192 | 2.284915684 |

X 的第一列包含形状参数为 0.5 的伽马变量，第二列包含形状参数为 1.5 的伽马变量，第三列包含形状参数为 2.5 的伽马变量。

下面我们生成一个 4 × 3 β 变量矩阵，以演示使用两个 r-一致性参数矩阵 a 和 b。

```
: a = (0.5,1.5,2.5)
: b = (0.5,0.75,1,0.1,0.125,1.5,1.5,1.75)
: rseed(18579)
: rbeta(2,1,a,b)
```

| 1 | 2 | 3 |
|---|---|---|
| .608359305 | .3238859912 | .7785175363 |
| .266459731 | .7665943496 | .634730294 |
| .0373430126 | .9246702534 | .851879254 |
| .1903514438 | .5012842811 | .8759050005 |

用于生成这些 β 变量的 4 × 3 形状参数矩阵如下所示：

```
: J(2,1,(rows(b),1,a))
```

| 1 | 2 | 3 |
|---|---|---|
| .5 | 1.5 | 2.5 |
| .5 | 1.5 | 2.5 |
| .5 | 1.5 | 2.5 |
| .5 | 1.5 | 2.5 |

|   | 1 | 2 | 3 |
|---|---|---|---|
| 1 | .5 | .75 | 1 |
| 2 | 1.25 | 1.5 | 1.75 |
| 3 | .5 | .75 | 1 |
| 4 | 1.25 | 1.5 | 1.75 |

## 一致性

```
runiform(r, c):
  r: 1 x 1
  c: 1 x 1
result: r x c
```

```
rseed():
result: 1 x 1
```

```
rseed(newseed):
newseed: 1 x 1
result: void
```

```
rbeta(r, c, a, b):
  r: 1 x 1
  c: 1 x 1
  a: 1 x 1 or i x 1 or 1 x j or i x j
  b: 1 x 1 or i x 1 or 1 x j or i x j
result: r x c or r x c or r x jc or ir x jc
```

```
rbinomial(r, c, n, p):
  r: 1 x 1
  c: 1 x 1
  n: 1 x 1 or i x 1 or 1 x j or i x j
  p: 1 x 1 or i x 1 or 1 x j or i x j
result: r x c or r x c or r x jc or ir x jc
```

```
rchi2(r, c, df):
  r: 1 x 1
  c: 1 x 1
  df: i x j
result: ir x jc
```

```
rdiscrete(r, c, p):
  r: 1 x 1
  c: 1 x 1
  p: k x 1
result: r x c
```

```
rgamma(r, c, a, b):
    r:  1 x 1
    c:  1 x 1
    a:  1 x 1 or i x 1 or 1 x j or i x j
    b:  1 x 1 or i x 1 or 1 x j or i x j
result:  r x c or ir x c or r x jc or ir x jc
```

```
rhypergeometric(r, c, N, K, n):
    r:  1 x 1
    c:  1 x 1
    N:  1 x 1
    K:  1 x 1 or i x 1 or 1 x j or i x j
    n:  1 x 1 or i x 1 or 1 x j or i x j
result:  r x c or ir x c or r x jc or ir x jc
```

```
rbinomial(r, c, n, p):
    r:  1 x 1
    c:  1 x 1
    n:  1 x 1 or i x 1 or 1 x j or i x j
    p:  1 x 1 or i x 1 or 1 x j or i x j
result:  r x c or ir x c or r x jc or ir x jc
```

```
rnormal(r, c, m, s):
    r:  1 x 1
    c:  1 x 1
    m:  1 x 1 or i x 1 or 1 x j or i x j
    s:  1 x 1 or i x 1 or 1 x j or i x j
result:  r x c or ir x c or r x jc or ir x jc
```

```
rpoisson(r, c, m):
    r:  1 x 1
    c:  1 x 1
    m:  i x j
result:  ir x jc
```

```
rt(r, c, df):
    r:  1 x 1
    c:  1 x 1
    df:  1 x 1 or i x 1 or 1 x j or i x j
result:  r x c or ir x c or r x jc or ir x jc
```

## 诊断

所有随机变量生成器在 r < 0 或 c < 0 时都会中止并报错。

rseed(seed) 在指定字符串种子且其格式不正确（未从 rseed() 获得）时中止并报错。

rnormal(r, c, m, s)、rbeta(r, c, a, b)、rbinomial(r, c, n, p)、rhypergeometric(r, c, N, K, n) 和 rbinomial(r, c, k, p) 在参数矩阵不一致时中止并报错。有关矩阵一致性规则，请参阅 [M-6] 术语表中的 c-conformability。

rdiscrete() 在 p 中的概率不在 [0,1] 内或不等于 1 时中止并报错。

## 参考文献

Walker, A. J. 1977. An efficient method for generating discrete random variables with general distributions. ACM Transactions on Mathematical Software 3: 253–256.

## 另请参见

- [M-5] standard — 用于创建标准矩阵的函数
- [M-5] statistical — 统计函数

## [M-5] runningsum() — 向量的累积和

### 语法

```
numeric vector  runningsum(numeric vector x [, missing])
numeric vector  quadrunning(numeric vector x [, missing])
void            _runningsum(y, numeric vector x [, missing])
void            _quadrunning(y, numeric vector x [, missing])
```

其中可选参数 missing 是一个实标量，用于确定如何处理 x 中的缺失值：

- 1. 将 missing 指定为 0 等同于未指定该参数；x 中的缺失值被视为对总和贡献 0。
- 2. 将 missing 指定为 1 指定 x 中的缺失值将被视为缺失值并使总和变为缺失。

### 描述

runningsum(x) 返回一个与 x 具有相同维度的向量，包含 x 的累积和。缺失值被视为对总和贡献零。

```
runningsum(x, missing) does the same but lets you specify how missing values are treated.
runningsum(y, x) is the same as runningsum(x). runningsum(x, 1) specifies that missing values are to turn the sum to missing where they occur.
quadrunningsum(x) and quadrunningsum(x, missing) do the same but perform the accumulation in quad precision.
_runningsum(y, x [, missing]) and _quadrunning(y, x [, missing]) work the same way, except that rather than returning the running-sum vector, they store the result in y. This method is slightly more efficient when y is a view.
```

### 备注

(1, 2, 3) 的累积和是 (1, 3, 6)。

所有函数返回与参数相同的类型，如果参数是实数则为实数，如果参数是复数则为复数。

