

- 6. 要选择方阵 X 中对角线元素为正的行和列，

```
pos = diagonal(X) :> 0
submat = select(X, pos)
submat = select(submat, pos')
```

或者，等价地，

```
pos = diagonal(X) :> 0
submat = select(select(X, pos), pos')
```

## 使用 st_select()

### 编码

```
st_select(submat, X, v) (1)
```

产生与编码相同的结果

```
submat = st_select(X, v) (2)
```

区别在于结果的存储方式。如果 X 是视图（不一定是），那么 (1) 将 submat 生成为视图，或者如果你愿意，子视图，而在 (2) 中，submat 将始终是常规（非视图）矩阵。

当 X 是视图时，(1) 的执行速度比 (2) 更快，并且产生的结果占用内存更少。

有关视图的描述，请参见 [M-5] st_view()。

### 符合性

| | |
|---|---|
| select(X, v): | |
| X: | r1 x c1 |
| v: | r1 x 1 或 1 x c1 |
| result: | r2 x c1 或 r1 x c2，r2 <= r1，c2 <= c1 |

| | |
|---|---|
| st_select(A, X, v): | |
| input: | |
| X: | r1 x c1 |
| v: | r1 x 1 或 1 x c1 |
| output: | |
| A: | r2 x c1 或 r1 x c2，r2 <= r1，c2 <= c1 |

### 诊断

无。

### 另请参见

- [M-5] st_subview() — 从视图创建视图
- [M-2] op.colon — 冒号运算符
- [M-2] subscripts — 下标的使用
- [M-4] utility — 矩阵实用函数

## [M-5] setbreakintr() — 中断键处理

### 语法

```
real scalar   setbreakintr(real scalar val)
real scalar   querybreakintr()
real scalar   breakkey()
void          breakkeyreset()
```

### 描述

setbreakintr(val) 关闭（val=0）或打开（val!=0）中断键中断，并返回先前的中断键模式值：如果之前是开启状态则为 1，如果之前是关闭状态则为 0。

querybreakintr() 如果中断键中断处于开启状态，则返回 1，否则返回 0。

breakkey()（用于 setbreakintr(0) 模式）如果自上次重置以来已按下中断键，则返回 1。

breakkeyreset()（用于 setbreakintr(0) 模式）重置中断键。

### 注释

注释按以下标题呈现：

- 默认中断键处理
- 挂起中断键中断
- 中断键轮询

### 默认中断键处理

默认情况下，如果用户按下 Break，Mata 停止执行并将控制权返回给控制台，将返回代码设置为 1。

要获得此行为，您无需做任何事情。您不需要使用这些函数。

### 挂起中断键中断

默认行为称为中断-on-break，也称为 setbreakintr(1) 模式。

另一种选择是中断键挂起，也称为 setbreakintr(0) 模式。

例如，您有几个步骤必须完整执行或完全不执行。实现此目的的方法是

```
val = setbreakintr(0)
...
(critical code) ...
(void) setbreakintr(val)
```

第一行将当前中断键处理模式存储在 val 中，然后将模式设置为中断键挂起。然后运行关键代码。如果在执行关键代码期间用户按下 Break，则将被忽略。最后，代码恢复先前的中断键处理模式。

### 中断键轮询

在编写大型交互式系统时，您可能希望采用中断键轮询编码风格，而不是中断-on-break。在这种替代编码风格中，您关闭中断-on-break：

```
val = setbreakintr(0)
```

并且，从此之后在您的代码中，无论您在何处愿意中断代码，您都会询问（轮询）是否已按下中断键：

```
if (breakkey()) {
...
}
...
```

在这种编码风格中，您必须决定何时何地重置中断键，因为一旦中断键被按下，breakkey() 每次被调用时都将继续返回 1。要重置中断键，请编码：

```
breakkeyreset()
```

您也可以采用混合编码风格，在某些地方使用中断-on-break，在其他地方使用轮询。然后可以使用函数 querybreakintr() 来确定当前模式。

### 符合性

| 函数 | 参数 | 结果 |
|---|---|---|
| setbreakintr(val) | val: 1 x 1 | 1 x 1 |
| querybreakintr(), breakkey() | | 1 x 1 |
| breakkeyreset() | | void |

### 诊断

如果自上次 setbreakintr(0) 或 breakkeyreset() 以来已按下中断键，setbreakintr(1) 将因中断而中止。如果您不希望出现此行为，请在 setbreakintr(1) 之前编码 breakkeyreset()。

编码 setbreakintr(1) 后，请记住恢复 setbreakintr(0) 模式。但是，如果即将执行 exit() 或 _error()，则不需要恢复原始模式。

breakkey() 一旦中断键被按下，将继续返回 1，直到执行 breakkeyreset()。

在 setbreakintr(0) 模式中使用 breakkey() 绝对没有理由，因为它可能返回的唯一值是 0。

### 另请参见

- [M-5] error() — 发出错误消息
- [M-4] programming — 编程函数

## [M-5] sign() — 符号和复数二次函数

### 语法

```
real matrix sign(real matrix R)
real matrix quadrant(complex matrix Z)
```

### 描述

sign(R) 返回 R 的逐元素符号。sign() 的定义如下

| 参数范围 | sign(arg) |
| :--- | :--- |
| arg > . | . |
| arg < 0 | -1 |
| arg = 0 | 0 |
| arg > 0 | 1 |

quadrant(Z) 返回一个实矩阵，记录 Z 中每个复数项的象限。quadrant() 的定义如下

| Re(arg) | Im(arg) | quadrant(arg) |
| :--- | :--- | :--- |
| Re >= . | . | . |
| Re = 0 | Im = 0 | . |
| Re > 0 | Im >= 0 | 1 |
| Re >= 0 | Im > 0 | 2 |
| Re < 0 | Im <= 0 | 3 |
| Re >= 0 | Im < 0 | 4 |

quadrant(+10i)==1, quadrant(-10i)==3; quadrant(+01i)==2, quadrant(0-1i)==4

### 符合性

| 函数 | 参数 | 结果 |
|---|---|---|
| sign(R) | R: r x c | r x c |
| quadrant(Z) | Z: r x c | r x c |

### 诊断

当 R 缺失时，sign(R) 返回缺失值。

当 Z 缺失时，quadrant(Z) 返回缺失值。

### 另请参见

- [M-5] dsign() — 类似 FORTRAN 的 DSIGN() 函数
- [M-4] scalar — 标量数学函数

### 语法

- 数值矩阵 sin(数值矩阵 Z)
- 数值矩阵 cos(数值矩阵 Z)
- 数值矩阵 tan(数值矩阵 Z)
- 数值矩阵 asin(数值矩阵 Z)
- 数值矩阵 acos(数值矩阵 Z)
- 数值矩阵 atan(数值矩阵 Z)
- 实矩阵 atan2(实矩阵 X, 实矩阵 Y)
- 实矩阵 arg(复数矩阵 Z)
- 数值矩阵 sinh(数值矩阵 Z)
- 数值矩阵 cosh(数值矩阵 Z)
- 数值矩阵 tanh(数值矩阵 Z)
- 数值矩阵 asinh(数值矩阵 Z)
- 数值矩阵 acosh(数值矩阵 Z)
- 数值矩阵 atanh(数值矩阵 Z)
- 实标量 pi()

### 描述

sin(Z)、cos(Z) 和 tan(Z) 返回相应的三角函数。角度以弧度为单位。如果参数是实数，则全部返回实数；如果参数是复数，则返回复数。

sin(x)，x 为实数，返回 x 的正弦。sin() 返回 -1 到 1 之间的值。

sin(z)，z 为复数，返回 z 的复正弦。数学定义为 {exp(i * z) - exp(-i * z)}/2i。

cos(x)，x 为实数，返回 x 的余弦。cos() 返回 -1 到 1 之间的值。

cos(z)，z 为复数，返回 z 的复余弦。数学定义为 {exp(i * z) + exp(-i * z)}/2。

tan(x)，x 为实数，返回 x 的正切。

tan(z)，z 为复数，返回 z 的复正切，数学定义为 sin(z)/cos(z)。

asin(Z)、acos(Z) 和 atan(Z) 返回相应的反三角函数。返回结果以弧度为单位。如果参数是实数，则全部返回实数；如果参数是复数，则返回复数。

asin(x)，x 为实数，返回范围 [-π/2, π/2] 的反正弦。如果 x < -1 或 x > 1，则返回缺失值 (.)。

asin(z)，z 为复数，返回复反正弦，数学定义为 -i * ln(i * z + sqrt(1 - z * z))。Re(asin()) 被选择在区间 [-π/2, π/2] 内。

acos(x)，x 为实数，返回范围 [0, π] 的反余弦。如果 x < -1 或 x > 1，则返回缺失值 (.)。

acos(z)，z 为复数，返回复反余弦，数学定义为 i * ln(z + sqrt(z * z - 1))。Re(acos()) 被选择在区间 [0, π] 内。

atan(x)，x 为实数，返回范围 (-π/2, π/2) 的反正切。

atan(z)，z 为复数，返回复反正切，数学定义为 ln((1 + i * z) / (1 - i * z)) / (2i)。Re(atan()) 被选择在区间 [0, π] 内。

atan2(Y, X) 返回由 (X,Y) 确定的向量的角度的弧度值，范围为 [-π, π]。第 1 和 2 象限的结果范围为 [-π, π]，第 4 和 3 象限的范围为 [0, -π]。X 和 Y 必须是实数。atan2(X, Y) 等价于 arg(C(X, Y))。

arg(Z) 返回在正确象限中 Im(Z)/Re(Z) 的反正切，结果范围为 (-π, π]。第 1 和 2 象限为 [0, π]，第 4 和 3 象限为 [0, -π]。arg(Z) 等价于 atan2(Re(Z), Im(Z))。

sinh(Z)、cosh(Z) 和 tanh(Z) 分别返回双曲正弦、双曲余弦和双曲正切。如果参数是实数，则返回值为实数；如果参数是复数，则返回复数。

sinh(x)，x 为实数，返回 x 的双曲正弦，数学定义为 {exp(x) - exp(-x)}/2。

cosh(x)，x 为实数，返回 x 的双曲余弦，数学定义为 {exp(x) + exp(-x)}/2。

tanh(x)，x 为实数，返回 x 的双曲正切，数学定义为 sinh(x)/cosh(x)。

tanh(z)，z 为复数，返回 z 的复双曲正切，数学定义为 sinh(z)/cosh(z)。

asinh(Z)、acosh(Z) 和 atanh(Z) 分别返回反双曲正弦、反双曲余弦和反双曲正切。如果参数是实数，则返回值为实数；如果参数是复数，则返回复数。

asinh(x)，x 为实数，返回反双曲正弦。

