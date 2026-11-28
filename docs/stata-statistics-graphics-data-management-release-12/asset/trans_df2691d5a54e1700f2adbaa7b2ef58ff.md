

其中

p1 = X1 x b1' :+ c1, X1 : N1 x k1
p2 = X2 x b2' :+ c2, X2 : N2 x k2
.
.
.
pm = Xm x bm' :+ cm, Xm : Nm x km

并且其中 y1, y2, ..., yD 的维度为任意。

通常，N1 = N2 = ... = Nm，模型被认为是在 N 个观测值的数据上拟合的。同样，列向量 y1, y2, ..., yD 通常称为因变量，每个向量也包含 N 个观测值。

作为示例，让我们使用上述记法写出线性回归的最大似然估计器。我们以通常的方式陈述问题，但使用类 Mata 的记法：

给定数据 y: N x 1 和 X: N x k，求 ((b, c), s^2) 以拟合

y = X x b' :+ c + u

其中 u 的元素服从 N(0, s^2) 分布。对数似然函数为

ln L = sum_j ln(normalden(y_j - (X_j x b' :+ c), 0, sqrt(s^2)))

其中 normalden(x, mean, sd) 返回指定均值和标准差的高斯正态分布在 x 处的密度；参见 [M-5] normal()。

上述内容在 moptimize() 术语中是一个两参数或等价地说是两方程模型。可能有许多系数，但似然函数可以用两个参数来表示，即 p1 = X x b' :+ c 和 p2 = s^2。以下是在 moptimize() 记法中陈述的问题：

求系数

b = ((b1, c1), (c2))

其中

b1: 1 x k
c1: 1 x 1, c2: 1 x 1

以最大化

f(p1, p2; y) = sum_j ln(normalden(y - p1, 0, sqrt(p2)))

其中

p1 = X x b1' :+ c1, X : N x k
p2 = c2

并且其中 y 是 N x 1。

请注意，在这种记法中，回归系数 (b1, c1) 起次要作用，即确定 p1。也就是说，要优化的函数 f()——这里是对数似然函数——是用 p1 和 p2 表示的。你将编写用于评估 f() 的程序也将用 p1 和 p2 表示，从而抽象化所拟合的特定回归模型。无论回归是 mpg 对 weight，还是 log income 对 age、education 和 experience，你用于计算 f() 的程序都将保持不变。唯一会改变的是 y 和 X 的定义，你将分别将它们传达给 moptimize()。

这种安排还有另一种选择。我们可以在不编写新代码的情况下平凡地推广线性回归。请注意，方差 s^2 由 p2 给出，目前我们有 p2 = c2，即一个常数。moptimize() 允许参数为常数，但同样允许它们由线性组合给出。因此，与其定义 p2 = c2，不如我们可以定义 p2 = X2 x b2' + c2。如果我们这样做，就会有一个第二个线性方程，允许方差按观测值变化。就 moptimize() 而言，该问题与原始问题相同。

## 从数学语句填充 moptimize()

我们示例问题的数学陈述如下：

```
Find coefficients
b = ((b1, c1), (c2))
```

```
b1: 1 x k          c2: 1 x 1
c1: 1 x 1
```

以最大化

```
f(p1, p2; y) = sum_j ln(normalden(y - p1, 0, sqrt(p2)))
```

其中

```
p1 = X x b1' + c1,       X : N x k
p2 = c2
```

并且其中 y 是 N x 1。

执行优化的相应代码如下

```
. sysuse auto
. mata:
: function linregeval(transmorphic M, real rowvector b,
>         real colvector lnf)
{
    real colvector p1, p2
    real colvector y1
    p1 = moptimize_util_xb(M, b, 1)
    p2 = moptimize_util_xb(M, b, 2)
    y1 = moptimize_util_depvar(M, 1)
    lnf = ln(normalden(y1:-p1, 0, sqrt(p2)))
}
: M = moptimize_init()
: moptimize_init_evaluator(M, &linregeval())
: moptimize_init_depvar(M, 1, "mpg")
: moptimize_init_eq_indepvars(M, 1, "weight foreign")
: moptimize_init_eq_indepvars(M, 2, "")
: moptimize(M)
: moptimize_result_display(M)
```

运行上述代码的结果如下：

```
. sysuse auto
(1978 Automobile Data)
. mata:
------------------------------------------------- mata (type end to exit) -----
: function linregeval(transmorphic M, real rowvector b, real colvector lnf)
> {
>         real colvector p1, p2
>         real colvector y1
>         p1 = moptimize_util_xb(M, b, 1)
>         p2 = moptimize_util_xb(M, b, 2)
>         y1 = moptimize_util_depvar(M, 1)
>         lnf = ln(normalden(y1:-p1, 0, sqrt(p2)))
> }
: M = moptimize_init()
: moptimize_init_evaluator(M, &linregeval())
: moptimize_init_depvar(M, 1, "mpg")
: moptimize_init_eq_indepvars(M, 1, "weight foreign")
: moptimize_init_eq_indepvars(M, 2, "")
: moptimize(M)
        initial:       f(p) = -1e+07   (could not be evaluated)
        feasible:      f(p) = -122864.706
        rescale:       f(p) = -243.04355
        rescale eq:    f(p) = -236.58999
        Iteration 0:   f(p) = -236.58999  (not concave)
        Iteration 1:   f(p) = -227.46719
        Iteration 2:   f(p) = -208.62547  (backed up)
        Iteration 3:   f(p) = -194.42006
        Iteration 4:   f(p) = -194.20252
        Iteration 5:   f(p) = -194.18313
        Iteration 6:   f(p) = -194.18306
        Iteration 7:   f(p) = -194.18306
: moptimize_result_display(M)
```

| mpg | 系数 | 标准误 | z | P>|z| | 95% 置信区间 |
|---|---|---|---|---|---|
| eq1 | | | | | |
| weight | -.0058979 | .0006241 | -10.58 | 0.000 | -.007111 | -.0036847 |
| foreign | -1.650029 | 1.053985 | -1.57 | 0.117 | -3.715748 | .4156903 |
| _cons | 41.6797 | 2.121197 | 19.65 | 0.000 | 37.52223 | 46.83717 |
| eq2 | | | | | |
| _cons | 11.13746 | 1.830987 | 6.08 | 0.000 | 7.546789 | 14.72613 |

## 类型 lf 评估器

现在让我们解释一下我们编写的代码，即

```
: function linregeval(transmorphic M, real rowvector b,
>real colvector lnf)
{
    real colvector p1, p2
    real colvector y1
    p1 = moptimize_util_xb(M, b, 1)
    p2 = moptimize_util_xb(M, b, 2)
    y1 = moptimize_util_depvar(M, 1)
    lnf = ln(normalden(y1:-p1, 0, sqrt(p2)))
}
: M = moptimize_init()
: moptimize_init_evaluator(M, &linregeval())
: moptimize_init_depvar(M, 1, "mpg")
: moptimize_init_eq_indepvars(M, 1, "weight foreign")
: moptimize_init_eq_indepvars(M, 2, "")
: moptimize(M)
: moptimize_result_display(M)
```

我们首先定义了用于评估似然函数的函数——我们将该函数命名为 linregeval()。名称由我们选择。之后，我们通过输入 M = moptimize_init() 开始一个优化问题，使用 moptimize_init.*() 函数描述问题，通过输入 moptimize() 执行优化，并使用 moptimize_result_display() 显示结果。

函数 `linregeval()` 是类型 `lf` 评估器的一个示例。有几种不同的评估器类型，包括 `d0`、`d1`、`d2`，一直到 `q1`。在所有这些类型中，类型 `lf` 最易于使用，并且是 `moptimize()` 使用的类型，除非我们另有指示。使 `lf` 易于使用的是，我们只需计算似然函数；不需要计算其导数。`lf` 的说明出现在上方 `Syntax` 下的 `Syntax of type lf evaluators` 标题下。

在语法图中，你会看到类型 `lf` 评估器接收三个参数，`M`、`b` 和 `f()`。虽然在 `linregeval()` 中，我们决定将它们命名为 `M`、`b` 和 `lnf`。前两个参数是输入，你的评估器应使用逐观测值的对数似然函数值填充第三个参数。

输入参数是 `M` 和 `b`。`M` 是问题句柄，我们尚未解释。基本上，所有评估器都将 `M` 作为第一个参数接收，并预期将 `M` 传递给它们调用的任何 `optimize*()` 子例程。`M` 实际上包含优化问题的所有详细信息。第二个参数 `b` 是整个系数向量，在 `linregeval()` 的情况下，它将是我们回归的所有系数、常数（截距）和残差的方差。这些细节不重要。相反，你的评估器将 `M` 和 `b` 传递给 `moptimize()` 实用程序，它们会返回你需要的内容。

使用其中一个实用程序是我们的 `linregeval()` 评估器执行的第一个操作：

```
p1 = moptimize_util_xb(M, b, 1)
```

这将返回第一个参数的逐观测值，即：\(X \times b_1 : + c_1\)。`moptimize_util_xb(M, b, 1)` 返回第一个参数，因为指定的最后一个参数是 1。我们以类似方式获得第二个参数：

```
p2 = moptimize_util_xb(M, b, 2)
```

为了评估似然函数，我们还需要因变量。另一个 `moptimize*()` 实用程序将其返回给我们：

```
y1 = moptimize_util_depvar(M, 1)
```

有了 `p1`、`p2` 和 `y1`，我们就可以填充对数似然值了：

```
lnf = ln(normalden(y1:-p1, 0, sqrt(p2)))
```

对于类型 `lf` 评估器，你需要返回对数似然函数的逐观测值：`moptimize()` 本身将对它们求和以获得总对数似然。这正是行 `lnf = ln(normalden(y1:-p1, 0, sqrt(p2)))` 所做的。请注意，`y1` 是 \(N \times 1\)，`p1` 是 \(N \times 1\)，`p2` 是 \(N \times 1\)，因此我们计算的 `lnf` 也是 \(N \times 1\)。其他一些评估器类型预期返回一个标量，等于函数的总体值。

定义评估器后，我们可以通过输入以下内容来估计线性回归：

```
: M = moptimize_init()
: moptimize_init_evaluator(M, &linregeval())
: moptimize_init_depvar(M, 1, "mpg")
: moptimize_init_eq_indepvars(M, 1, "weight foreign")
: moptimize_init_eq_indepvars(M, 2, "cons")
: moptimize(M)
: moptimize_result_display(M)

