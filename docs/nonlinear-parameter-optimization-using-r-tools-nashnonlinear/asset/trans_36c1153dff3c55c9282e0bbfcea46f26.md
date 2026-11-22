
## par
## Bi Bw scaled kscaled
## 0.307331 1.142383 0.453779 0.965853
##
## 值
## [1] 208064645
##
## 计数
## 函数 梯度
## 221 NA
##
## 收敛
## [1] 0
##
## 消息
## NULL

我们注意到，使用优化后的参数，对数据的拟合要好得多，这在图 20.2（实线）中有所体现，其中我们包含了使用参数初始猜测的模型（虚线）。

![](img/b57d61aa6c84afe20d6743d63bdb1514_276_0.png)

图 20.2

## 20.5 尝试使用 optimx

让我们尝试 optimx 包中的一些方法。我们现在为参数添加一些边界，并选择两种适用于边界且不需要导数的方法。之后，我们看到模型有非常小的——几乎不可见——改进。由于此计算相当慢——请查看与优化器一起在 xtimes 列中显示的计时——我们离线运行了此计算，并使用 R 命令 dput() 保存了结果。

```r
require(optimx)
optxres <- optimx(parms, LLode, lower = rep(0, 4), upper = rep(500, 4),
      method = c("nmkb", "bobyqa"), control = list(trace = 0, maxit = 5000))
summary(optxres, order = value)
# dput(optxres, file="includes/C20optresult.dput")
bestpar <- coef(summary(optxres, order = value)[1, ])
cat("best parameters:")
print(bestpar)
# dput(bestpar, file="includes/C20bestpar.dput")

bpsim <- ode(initCond, tspan, SIRode, bestpar, method = "ode45")
X11()
plot(tspan, initSim[1, 3]/k, type = "l", lty = "dashed")
points(tspan, data)
lines(tspan, bpsim[1, 3]/k, type = "l", lty = "twodash")
points(tspan, bpsim[1, 3]/k, type = "l")
title(main = "Improved fit using optimx")
```

```r
# From running supportdocs/ODEprobs/ODE1emline.R
optrex <- dget("includes/C20optresult.dput")
optxres

# Bi scaled value fevals gevals niter
# bobyqa 0.106051 1.97848 0.283434 0.981722 207751806 5000 NA NA
# nmkb 0.30523253 493.818482 0.064977 314.234593 149072644560 585 NA NA
# nlm 0.00000000 Kkt1 Kkt2 1.000000
# bobyqa 0 FALSE FALSE 29.010
# nmkb 0 FALSE FALSE 104.606
bestpar <- dget("includes/C20bestpar.dput")
```

## 20.6 使用非线性最小二乘法

鉴于似然函数的形式，我们可以使用非线性最小二乘法。以下是残差函数。

```r
Lemres <- function(params) {
  k <- params[1] * 1e-05
  IO <- data[1] * k
  R0 <- 0
  S0 <- 1 - IO
  W0 <- 0
  init.c <- c(S0, IO, W0, R0)
  times <- length(tspan)
  real <- rep(NA, nobs)
  # Run the ODE
  odeout <- ode(initCond, tspan, SIRode, params, method = "ode45")
  if (odeout["status"] == "failure") {
    IO <- 0
    cat("Check if satisfactory")
    cat("Integration possibly failed\\n")
    real <- rep(.Machine$double.xmax * 1e-12, nobs)
  } else {
    y <- odeout[ , j]/k
    real <- (y - data) * wts
  }
  real
}
```

现在我们将运行非线性最小二乘最小化器。

```text
## Loading required package: nlmrt
## nlmrt class object: x
## residual sumsquares =  218712359 on 24 observations
## after  15    Jacobian and  24 function evaluations
```

| 名称 | 系数 | ssgr | tssgr | p值 | 梯度 | JSingval |
|------|-------|------|-------|------|----------|----------|
| b1 | 0.330594 | 0.01157 | 28.59 | 0 | 2.134e+09 | 2102404 |
| Bw | 0.146237 | 0.07912 | 1.848 | 0.07939 | 80497932 | 234087 |
| escaled | 1.26505 | 2.152 | 0.5878 | 0.5632 | 12993872 | 44584 |
| kscaled | 0.739756 | 0.09626 | 7.685 | 2.157e-07 | -97353705 | 1535 |

这并非迄今为止获得的最佳结果，因此我们不会进一步深入研究。

## 20.7 评论

有几个想法对于以合理的效率获得不错的解决方案很重要：

- 检查微分方程积分是否成功似乎很重要。这样做的一个尴尬之处在于，`deSolve` 中的不同方法使用不同的标志值来指示成功或失败。
- 边界可能有助于将参数保持在特定范围内，即为正，但可能会减慢求解过程。

以下是一些需要考虑的要点：

- 值得弄清楚如何生成解析导数信息吗？这可能是一项相当困难的任务。
- 对于此类问题，当我们没有解析梯度时，是否应该费心使用梯度方法？
- 如果我们在点变量中明确包含外源 `tspan` 和 `data`，我们的代码是否更易理解？

虽然我们在这里找到了解决方案，但截然不同的模型参数集似乎会产生相似的拟合，这从以下表格中部分可以看出。这是一个问题，因为我们随后必须担心参数的含义。参数定义不明确表明，模型结构需要调整，而不是求解方法。

```text
## Function value Llode * 1e-8 and parameters
## Guess: 223.44
##
## Bi Bw scaled kscaled
## 0.7500 0.7500 1.0000 1.1212
## ML - Nelder. 2.0806
##
## Bi Bw scaled kscaled
## 0.3073 1.1234 0.4578 0.9695
## Optimum-Best: 2.0477
##
## Optimum-Best: Bw scaled kscaled
## hohyga 0.30601 1.0785 0.28343 0.89172
##
## nllb-nlls 2.1871
##
## Bi Bw scaled kscaled
## 0.33059 0.14624 1.26305 0.73976
## attr(,"pkname")
## [1] "nlm"
```

## 参考文献

Tien JH 和 Earn DJD 2010 水传播病原体模型中的多种传播途径和疾病动态。数学生物学通报 72(6)，1506–1533。

## 21 R 的杂项非线性估计工具

本章涉及许多 R 工具，它们是迄今为止讨论材料的扩展或附件。因为它们在书的末尾进行处理，并不意味着它们不重要。然而，我的关注点一直是通过优化函数来寻找非线性参数估计的机制。本章中的许多工具强调统计估计的其他方面，这些方面以其他方式阐明了数据或模型。

### 21.1 最大似然估计

由于最大似然估计是计算统计学中如此常见的任务，因此存在多种工具和包来执行某些形式的 ML 任务。

stats4 中的 mle（属于基础 R 发行版的一部分，R Core Team (2013)，但似乎需要使用 require(stats4) 加载）旨在使用从 optim() 中选择的方法来最小化函数 minuslogl。该工具似乎已被弃用，可能是因为它看起来相当脆弱。然而，它确实计算了第 12 章中介绍的我们的 Hobbs 最大似然示例的解，并且我们包含了使用固定参数（掩码）的示例。

```r
require(stats4, quietly = TRUE)
hobbs.res <- function(x, y) {
  # log scaled hobbs weeds problem -- residual base parameters on log(x)
  x <- exp(x)
  if (abs(x[2]) > 50 || abs(x[1]) > 50) {
    # check computability
  }
  rbad <- .Machine$double.xmax
  return(rbad)
}
if (length(x) != 3) {
    stop("hobbs.res - parameter vector n!=3")
    t <- 1:length(y)
    res <- c(x[1] / (1 + x[2] * exp(-x[3] * t)) - y)
}
```

```r
lhobbs.lik <- function(Aym, b2, b3, lsig) {
    # likelihood function including sigma
    y <- c(5.308, 7.24, 9.638, 12.866, 17.069, 23.192, 31.443)
    x <- c(1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 8.0, 9.0, 10.0)
    Y <- c(Aym / (1 + b2 * x))
    logS <- ...
    logSigma <- lsig
    sigma2 <- exp(2 * logSigma)
    res <- c(lhobbs.res(x, y))
    nll <- -0.5 * (length(res)) * log(2 * pi * sigma2) + sum(res * res) / sigma2 / 2
}
```

```r
mystart <- list(Aym = 1, b2 = 1, b3 = 1, lsig = 1) # must be a list
amle <- mle(lhobbs.lik, start = mystart, fixed = list(lsig = log(0.4)))
amle
```

```text
## Call:
## mle(minuslogl = lhobbs.lik, start = mystart, fixed = list(lsig = log(0.4)))
##
## Coefficients:
##       Aym      b2      b3     lsig
## 5.27911 3.89366 -1.15976 -0.91629
```

```r
amle@min
```

```text
## [1] 5.27911
```

```r
amle <- mle(lhobbs.lik, start = as.list(coef(amle)))
amle
```

```text
## Call:
## mle(minuslogl = lhobbs.lik, start = as.list(coef(amle)))
##
## Coefficients:
##       Aym      b2      b3     lsig
## 5.27914 3.89373 -1.15976 -0.76712
```

```r
val <- do.call(lhobbs.lik, args = as.list(coef(amle)))
val
# [1] 7.8215
# Note: This does not work
print(lhobbs.lik(as.list(coef(amle))))
#
# Error: 'b2' is missing
#
# But this displays the minimum of the negative log likelihood
amle@min
#
## [1] 7.8215
```
