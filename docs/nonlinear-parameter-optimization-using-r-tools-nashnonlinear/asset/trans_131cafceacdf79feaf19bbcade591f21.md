

反之亦然，即

y = exp(x) (11.3)

我们需要确保适当地应用这些变换，具体而言，

- 在调用优化或参数确定例程时，我们需要为每个相关参数将 y 的起始值转换为等效的 x。
- 在每次调用我们的目标函数或其导数时，必须从 x 计算 y。请注意，这可能需要对多个参数分别进行。
- 在报告或使用结果时，我们需要以同样的方式生成 y 的“解”值。

例如，让我们回到寻找 Lennard-Jones 势最小值的问题（第 5.1 节），

```
# The L-J potential function
ljfne <- function(logr, ep = 0.6501696, sig = 0.3165555) {
  r <- exp(logr)
  4 * ep * ((sig/r)^12 - (sig/r)^6)
}
# Use next line to see a graph of the transformed function
# curve(ljfne, from=log(0.3), to=log(1))
min <- optimize(ljfne, interval = c(-10, 10))
print(min)
## $minimum
## [1] -1.0347
##
## $objective
## [1] -0.65017
cat("In the original scale, minimum is at *", exp(min$minimum), "*\n")
## In the original scale, minimum is at * 0.35532
```

我们注意到，这个答案与第 5.1 节中找到的答案一致，但我们不必在指定寻找最小值的区间时如此谨慎。

## 11.2 区间边界：使用双曲变换

当我们有开区间边界时，可以应用类似的想法，即，

lower$_i$ < par$_i$ < upper$_i$ (11.4)

其中不将边界包含在可行域内。当所有参数都有界时，我们有一个“盒子”，但盒子的表面在可行域之外。

这在包 **dfoptim** 中被使用，这是 Tim Kelley 对 Nelder–Mead 单纯形算法的变体。

其思想是双曲正切函数 `tanh()` 的值域为 (-1, 1)。

再次，让我们将我们的参数称为 y，并寻找一个新的、内部的、无约束的参数 x，而 y 只能取区间 [lower, upper] 中的值。如果 y 和 x 由以下表达式关联，则可以实现这一点：

y = lower + 0.5(upper - lower)(1 + tanh(x)) (11.5)

要反转变换，例如，为了获取起始参数值，我们使用

x = atanh(2 * (y - lower)/(upper - lower) - 1) (11.6)

有时，`tanh()` 函数过于接近阶跃函数，或者变化过于缓慢。在这些情况下，我们需要分别用小于或大于 1 的数对新参数 x 进行缩放。在以下示例中，我们使用 0.25 来“拉伸” y 随 x 的变化。

### 11.2.1 tanh 变换示例

让我们施加边界

-4 <= y <= 10 (11.7)

并查看 y 和 x 的关系。实线是上述变换，而虚线在表达式中使用 tanh(0.05 * x)（图 11.1）。

![](img/b57d61aa6c84afe20d6743d63bdb1514_151_0.png)

图 11.1

### 11.2.2 美中不足

我们刚刚介绍的方法相当有效，正如我们所指出的，它在包 **dfoptim** 的函数 `nmkb()` 中被使用。然而，有一个缺点，即我们不能提供任何位于边界上的初始参数。确实，我们必须提供严格“在盒子内部”的起始值。虽然原则上这不是什么大困难，但它可能会带来麻烦，在使用 nmkb 时需要牢记这一点，尤其是在 optimx() 等包装器内部，其中返回的“解”将具有目标函数为非常大的数字等指示值。一个替代方案，是我偏好的但需要相当多的额外编程工作，就是检查起始参数是否位于边界上。

例如，考虑下面的（人为构造的）函数，我们将所有参数的下界设为 2，上界设为 4，并从下界开始。这里我们选择使用一个四参数示例，但问题的规模是可变的。正确的解只有倒数第二个参数是自由的，即不在边界上，最后一个参数在上界，其余参数在下界。

```
require(optimx)
Flb <- function(x) {
  p <- length(x)
  sum((1:rep(2, p - 1)) * (x - c(1, x[-p]))^2/2)
}
num(1, rep(2, 4))
start <- c(rep(2, 4))
lo <- rep(2, 4)
up <- rep(4, 4)
ansmb <- optimx(start, fn = flb, method = c("nmkb"), lower = lo,
                upper = up)
```

*** 警告：如果任何参数在边界上，nmkb() 无法启动

## 11.3 当边界被违反时将目标设置为大值

优化中一个相当古老的技巧是，每当违反约束时就将目标设置为一个非常大的值。这显然会破坏梯度方法，因为我们在目标函数上强加了不连续性。然而，这是一种可以用于那些声称不直接使用函数值的方法的技术。Hooke 和 Jeeves (1961) 方法及其他模式搜索技术属于此类，但据我所知，在撰写本文时，R 中只有 dfoptim 系列中的 hjk() 可用。然而，同一包中的 hjkb() 已经处理边界要高效得多，但它使用轴向搜索方向。

一些研究人员认为，“大值”方法适合与 Nelder-Mead 方法一起使用，但我倾向于同意 John Dennis 的观点，即它受到平滑函数思想的启发，尽管它并不显式要求它们。一个简单的例子可以说明这一点。

```
flb <- function(x, flo, fup) {
  p <- length(x)
  val <- sum((1:rep(4, p - 1)) * (x - c(1, x[-p]))^2/2)
  if (any(x < flo) | any(x > fup))
    val <- 1e+300
  val
}
```

```
start <- c(rep(2, 4))
lo <- c(rep(2, 4))
up <- c(rep(4, 4))
ans4p <- optim(start, fn = flb, method = c("L-BFGS-B", "Nelder-Mead",
"nmkb"), flo = lo, fup = up)
## Warning: bounds can only be used with method L-BFGS-B (or Brent)
print(summary(ans4p))
##
## p1 p2 p3 p4 value fevals
## hjkb 2 2.0000 2.1091 4.0000 3.2106e+01 322
## Nelder-Mead NA NA NA NA 8.9885e+307 NA
## mkb 2 2.0773 2.0000 3.6106 3.7836e+01 499
##
## gevries niter convcode kct1 kkt2 xtimes
## hjkb NA 19 0 FALSE FALSE 0.008
## Nelder-Mead NA NA 9999 NA NA 0.004
## mkb NA NA 0 FALSE FALSE 0.069
```

尽管有上述输出，并且使用了名称 "hjkb"，但实际上正在使用无约束的 Hooke 和 Jeeves 方法，但这是“大值”方法取得成功的唯一方法。鉴于这个简单函数的示例，我不推荐这种方法。

## 11.4 主动集方法

我在各种拼凑的包中用于边界的方法涉及边界约束的主动集指示器。指示器向量维护一条记录，告诉参数是否在边界上。我们可以使用相同的索引来施加掩码，即固定参数。

对指示器值集合的特定选择对于使实现更容易可能很重要。此外，在不同包中为指示器建立一致的系统也很有用，以便代码可以重用。我所做的选择与我与 Mary Walker-Smith 在 1987 年开发的 BASIC 代码中使用的选择一致。这些选择如下。

- 当前不在边界上的自由参数的指示器为 1。
- 固定（掩码）参数被分配指示器 0。
- 位于上界的参数的指示器为 -1。
- 位于下界的参数的指示器为 -3。

选择 -1 和 -3 是为了使加上 2 后指示器得到 1 或 -1 的值，该值可用于与梯度的简单乘法，以决定目标在边界方向上是增加还是减少。这在确定搜索方向开发过程中的梯度投影时很有用。同样出于历史原因，我将指示器称为 bdmsk。

使用此方法的主要步骤在方法的每次迭代中重复。

- 在迭代开始时，计算梯度（或代理）。对于梯度的每个分量 i，如果 gradient_i * (bdmsk_i + 2) < 0，则当我们碰到边界时目标减小，因此我们不能在不进入不可行区域的情况下沿该方向继续。在这种情况下，我们将 gradient_i 设置为 0。否则，我们通过将 bdmsk_i 设置为 1 来“释放”参数。
- 一旦我们有搜索方向 t，我们希望沿其进行线搜索。然而，我们不能在每个参数方向上超过上界或下界。如果当前参数为 par，则对于 t_i > 0，我们只能走到 (upper_i - par_i)/t_i，而如果 t_i < 0，限制为 (lower_i - par_i)/t_i。显然，如果 t_i = 0，我们不需要限制步长。遍历 t 的所有分量，我们将线搜索允许的步长减小到找到的最小值。
- 一旦我们的线搜索选择了步长和新的参数集，我们检查边界并适当地重置指示器。显然，我们只需要查看当前的自由参数。然而，有一个考虑是我们可能移动到非常接近边界的点。这迫使我们对“接近度”使用容差。我检查是否

(par_ - lower_) < ceps * (abs(lower_) + 1) (11.8)

对上界进行类似的测试。此测试按边界大小进行缩放，并加上 1 以避免与非常常见的零边界相关的困难。对于 eps，我一直使用 100 * macheps，其中 macheps 是正在使用的浮点机器精度。然而，我始终担心这样的容差对某些问题可能不合适。

同名包中的 Rvmin() 使用这种方法。我相信，但没有仔细检查代码，函数 optim() 中的方法 L-BFGS-B 和包 minqa 中的 bobyqa() 使用类似的技术。

```
ans4 <- optimx(start, fn = flb, method = c("Rvmin", "L-BFGS-B",
"bobyqa"), lower = lo, upper = up, control = list(trace=0))
## Warning: Replacing NULL gr values with 'numDeriv' approximation
print(summary(ans4))
##
##       p1 p2     p3 p4     value fevals gevals niter
## Rvmin  2  2 2.1091 4 32.106    106    22    NA
## L-BFGS-B 2  2 2.1091 4 32.106     7     7    NA
## bobyqa 2  2 2.1091 4 32.106    44    NA    NA
##
## convcode  KKT1 KKT2 xtime
## Rvmin       0    TRUE TRUE 0.012
## L-BFGS-B    0 FALSE TRUE 0.004
## bobyqa      0 FALSE TRUE 0.000
```

