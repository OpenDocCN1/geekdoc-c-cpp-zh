

```
qinv <- function(x) {
  qix <- x
  qix[c1] <- lower[c1] + (upper[c1] - lower[c1]) / 2 * (1 +
    tanh(c1))
  qix[c2] <- lower[c2] + exp(x[c2])
  qix[c4] <- upper[c4] - exp(x[c4])
  return(qix)
}
return(list(q = q, qinv = qinv))
}
```

## 参考文献

Hooke R 和 Jeeves TA 1961 “直接搜索”解决数值和统计问题。ACM 期刊 8(2), 212–229。

Nash JC 和 Walker-Smith M 1987 非线性参数估计：BASIC 中的集成系统。Marcel Dekker, New York。有关可扩展可下载版本，请参见 http://www.nashinfo.com/nlpe.htm。

## 12 使用掩码

掩码是指暂时固定一个或多个参数，并对其余参数进行优化。当某个参数是我们稍后希望优化的设置或控制时，这非常有帮助。固定目标函数特别敏感的参数也很有用。在本章中，我们探讨这一理念，并注意一些工具允许此类选项。

### 12.1 示例

我们回到 Hobbs 杂草示例，对三个逻辑参数加上离散度进行最大似然估计。也就是说，给定某些数量 y（例如杂草密度）在时间 t 时的一组值，我们希望最大化形式为

term_i = (1/sqrt(2*pi*sigma^2)) exp(-res_i^2 / (2*sigma^2)) (12.1)

其中

res_i = y_i - b_1 / (1 + b_2 exp(-b_3 * t_i)) (12.2)

（参见第 1.2 节）

我们要调整的参数仍然是 b_1、b_2 和 b_3，这里它们未进行缩放，以及标准误差 sigma。

### 12.2 指定目标

我们首先要设置残差。由于 R 在向量操作方面非常出色，我们将 res 计算为向量并避免使用索引 i。此外，我们还使用参数的对数，这是一种缩放形式。执行此操作的代码是函数 `lhobbs.res`。

```
lhobbs.res <- function(x1, y) {
  # log scaled Hobbs weeds problem - residual base parameters
  # on log(x)
  x <- exp(x1)
  if (abs(12 * x[3]) > 50) {
    # check computability
    if (x[3] > 0) {
      res <- c(1e+10, .Machine$double.xmax, length(x1))
    } else {
      res <- c(-1e+10, -.Machine$double.xmax, length(x1))
    }
    return(res)
  }
  # stop("x1 = ")
  t <- seq(1, length(x1)) # parameter vector n > x)
  res <- x[1]/(1 + x[2] * exp(-x[1] * t)) - y
}
```

需要注意几点。

- 用于计算逻辑函数的参数是输入参数的指数值。这确保了这些参数为正，而无需在零处设置显式下界（有时会导致计算问题）。
- 对第三个参数在其计算形式（即指数形式）下是否过大进行了显式检查。
- 残差表示为“模型-数据”（如第 10 章所述），这并非当今统计学家通常的选择。由于我们对残差求平方，结果是相同的，且残差的导数随后与模型的导数具有相同的符号。这是一个小点，但我发现它有助于减少错误。

现在必须将残差组合到似然函数中。

```
lhobbs.llk <- function(xaug, y = y0) {
  # likelihood function including sigma
  x1 <- xaug[1:3]
  logSigma <- xaug[4]
  sigma2 <- exp(2 * logSigma)
  res <- lhobbs.res(x1, y)
  nll <- -0.5 * (length(res) * log(2 * pi * sigma2) + sum(res *
    res)/sigma2)
  return(nll)
}
```

该函数显式地对似然乘积的对数取负。因此，我们可以对四个参数最小化此函数。请再次注意，我们将希望的量的对数作为参数。

在这个问题中，通过链式法则开发梯度表达式相对容易，虽然相当繁琐，我们将这样做。首先，我们需要残差的雅可比矩阵。

```
lhobbs.lik <- function(x1, y) {
  # scaled Hobbs weeds problem - Jacobian
  x <- exp(x1)
  J <- matrix(0, 12, 3)
  t <- 1:12
  yy <- exp(x[3] * t)
  zz <- 1 / (1 + x[1] * yy)
  J[t, 1] <- zz * zz * yy * x[1]
  J[t, 2] <- -x[1] * zz * zz * yy * yy * exp(x[2])
  J[t, 3] <- x[1] * zz * zz * yy * x[2] * t * exp(x[3])
  return(J)
}
```

由此，我们可以计算平方和函数的梯度。

```
lhobbs.g <- function(x1, y) {
  # scaled Hobbs weeds problem - gradient
  sh <- lhobbs.lik(x1, y)
  shres <- lhobbs.res(x1, y)
  shg <- as.vector(2 * (shres %*% sh))
  return(shg)
}
```

最后，我们将所有这些组合起来，得到负对数似然的梯度。

```
lhobbs.lg <- function(xaugg, y = y0) {
  # gradient function including sigma
  xl <- xaugg[1:3]
  logsigma <- xaugg[4]
  sigma2 <- exp(2 * logsigma)
  res1 <- lhobbs.res(xl, y)
  t <- -res1 / sigma2
  f3 <- crossprod(res1)
  g1 <- -0.5 * lhobbs.g(xl, y) / sigma2
  g2 <- c(g3, (n - f3/sigma2))
}
```

虽然我们可以设置一个仅包含三个参数的单独函数，并通过求解最小二乘问题来获取逻辑参数的初步估计，但使用 **掩码** 我们可以使用刚刚创建的完整函数并固定 sigma 参数。以下是计算过程。请注意我们如何使用向量 `bdmsk` 来固定第四个参数，以及非常粗糙的起始值。

```
y0 <- c(5.308, 7.24, 9.638, 12.866, 17.069, 23.192, 31.443, 38.558,
    50.156, 62.948, 75.995, 91.972)
require(Rvmin)
## Loading required package: Rvmin
## Loading required package: optplextras
## Loading required package: numDeriv
start <- c(0.1, 1, 1, 1)
bdmsk <- c(1, 1, 1, 0) # Cat fix parameter 4 at first
## afix <- Rvmin(start, lhobbs.lik, lhobbs.lg, bdmsk = bdmsk,
## y = y0, control = list(trace = 2))
afix4 <- Rvmin(start, lhobbs.lik, lhobbs.lg, bdmsk = bdmsk,
y = y0, control = list(trace = 0))
print(afix4)

## $par
## [1] 1 1 1 1
## $value
## [1] 1520
## $counts
## [1] 5 2
## $convergence
## [1] -1
## $message
## [1] "Rvmmin appears to have converged"
## bdmsk
## [1] 1 1 1 0
```

现在让我们取此运行的参数，并将其用于所有参数自由（即不使用掩码）的四参数问题。

```
start2 <- afix4$par
## new start
print(start2)
## [1] 1 1 1 1
## [1] 1 1 1 1
bdmsk <- rep(1, 4) ## EXPLICITLY free all parameters
all <- Rvmin(start2, lhobbs.lik, lhobbs.lg, bdmsk = bdmsk,
y = y0)
print(all)

## $par
## [1] 5.2791 3.8937 -1.1597 -0.7672
## $value
## [1] 7.821
## $counts
## [1] 393 91
## $convergence
## [1] 0
## $message
## [1] "Rvmmin appears to have converged"
```

最后，让我们回到完整的四参数问题，然后比较两种方法所做的工作。

```
## $par
## [1] 5.2791 3.8937 -1.1597 -0.7672
##
## $value
## [1] 7.821
##
## $counts
## [1] 393 91
##
## $convergence
## [1] 0
##
## $message
## [1] "Rvmin appears to have converged"
```

| | 掩码 | 自由 |
|---|---|---|
| 函数 | 398 | 393 |
| 梯度 | 92 | 91 |

```
## Exponentiated parameters, last is sigma:
## [1] 196.1863 49.0916 0.3116 0.4643
```

这里我们看到工作量有一些节省，尽管在现代计算机上时间节省不明显。更重要的是，然而，当所有参数都保持自由时，有时很难直接得到解决方案，而分阶段方法能够成功。

### 12.3 非线性最小二乘的掩码

包 `nlmrt` 允许使用参数名称指定掩码。以下是三参数逻辑函数 Bates 形式的一个小示例，其中我们将上渐近线固定到特定值。

```
weedata <- data.frame(y = y0, t = 1:12)
mystart <- c(Asym = 250, xmid = 6, scal = 1) # This sets the Asym value
require(nlmrt) # Ensure tools available
## Loading required package: nlmrt
maskrun <- nlsxb(y = Asym/(1 + exp((mid - t)/scal)), start = mystart,
data = weedata, mask = c("^Asym"), trace = FALSE)
maskrun
## nlmrt class object: x
## residual sumsquares = 6.0738 on 12 observations
## after 6 Jacobian and 7 function evaluations
## name coeff SE gradient JSingval
## Asym 250 M NA NA NA 52.8
## xmid 13.8144 NA NA NA 12.9
## scal 3.43103 NA NA NA -6.946e-06 0
```

