

```
# summary(loops) summary(tloop) summary(tmult) summary(toutsave)
dfBup <- data.frame(tloop, tmult, toutsave)
colnames(dfBup) <- c("outer","loops", "matmult", "out+save")
boxplot(dfBup)
title("Comparing timings for BFGS update")
```

```
## check computations are equivalent
max(abs(tloop - Bouter))
## [1] 1.38778e-17
max(abs(tmult - Bouter))
## [1] 1.38778e-17
max(abs(toutsave - Bouter))
## [1] 0
```

从这些结果来看，在 R 中使用外积函数已经是计算近似逆海森矩阵更新的最佳性能选择，而近似逆海森矩阵更新对多种拟牛顿法和变标度方法至关重要。对于进入此更新的 D1 量，`sum(t * c)` 机制略好于使用 `crossprod(t, c)`。我们还可以通过使用 `crossprod()` 来计算中间向量 y 和量 D2，从而实现一些适度的改进。这些改进将渗透到分布式代码中。

![](img/b57d61aa6c84afe20d6743d63bdb1514_254_0.png)

## 图 18.1

## 18.3 R 计算的更多加速

我们刚刚看到一个通过替换等效代码来提高函数速度的示例。我们稍后将回到此话题，但首先将考虑 R 的字节码编译器。

### 18.3.1 字节码编译函数

加速 R 最简单的工具之一是所谓的字节码编译器，由 Luke Tierney 开发，自版本 2.14 起已成为标准发行版的一部分。R 系统中还有由 Stephen Milborrow 开发的即时编译（http://www.milbo.users.sonic.net/ra/），但我迄今尚未使用过该方法。

此处的讨论将局限于使用 cmpfun() 函数，但那些必须从代码中榨取每一个不必要的微秒的读者应阅读手册并运行计时实验。此外，需要注意的是，根据我的经验，这呼应了 Tierney 和其他人的评论，即使用向量化命令和像 crossprod() 这样的函数或涉及未下标向量的代码将几乎没有或没有改进。涉及向量元素操作的代码通常会获益颇丰。

compiler 包是发行版的一部分，但安装包时需要通过相应指令加载或调用。在此，我们将显式使用它。可以通过 R 命令加载 compiler 并显示手册：

```
require(compiler)
?compile
```

请注意，可以隐式使用此功能，以便在加载函数时对其进行编译。有时字节码编译器被称为“即时”编译器，因为在设置适当选项后，R 可以将编译器应用于通过 source() 命令加载的代码。我更倾向于显式运行内容。

### 18.3.2 避免循环

在 R 中，流行的说法是循环特别“慢”。而且，while 循环被认为比 for 循环慢。我们可以验证这一建议，并在过程中演示字节码编译的可能性。

```
# forwhiletime.R
require(microbenchmark)
require(compiler)

tfor <- function(n) {
  for (i in 1:n)
    xx <- exp(sin(cos(as.double(i))))
}

twile <- function(n) {
  i <- 0
  while (i < n) {
    i <- i + 1
    xx <- exp(sin(cos(as.double(i))))
  }
  xx
}
n <- 10000
timfor <- microbenchmark(tfor(n))
timwhile <- microbenchmark(twhile(n))
tforc <- cmpfun(tfor)
twhilec <- cmpfun(twhile)
timforc <- microbenchmark(tforc(n))
timwhilec <- microbenchmark(twhilec(n))
Data <- data.frame(timfor$time, timforc$time, timwhile$time, timwhilec$time)
colMeans(Data)
colMeans(loptimes)
```

```
## timfor.time timforc.time timwhile.time timwhilec.time
## 12883398 9177664 19394950 10354892
```

我们观察到，在解释代码中，`for` 循环所需时间不到 `while` 循环的三分之二，但当代码被编译时，仅快约 10%。此外，`while` 循环从编译中获益颇多。

如所述，R 在涉及向量的计算方面表现最佳，因此不显式使用循环。也就是说，当我们能够编写操作以使整个向量经历相同过程时，R 通常表现良好。因此，当 x 和 y 为向量时，`sum(x * y)` 速度很快。同样，`crossprod()` 很高效（但输出矩阵结构）。循环或矩阵乘法（使用 `%%`）要慢得多。如果需要加速，重要的是运行计时，并且在实际将要使用的计算环境中进行。本章中的示例仅为说明。

### 18.3.3 包升级 - 示例

在建议他人使用 R 的人中，一个通用的信条是使用 R 和包的最新版本。由于一种相当不寻常的计算模型，R 有时可以非常高效地执行某些操作（从机器周期的角度来看），但其他操作可能具有异常长的执行时间。例如，在 2011 年，我曾评论说我有两个试图通过最大似然估计的微分方程模型变体，其中一个计算所需时间几乎是另一个的 800 倍。请参阅原始帖子并从 http://tolstoy.newcastle.edu.au/R/e15/dev/11/08/0373.html 跟进讨论线程。当两段代码初看都“合理”时，此类差异对用户来说非常令人恼火，并可能导致对 R 的错误全球性批评，尽管对于特定示例显然是有效的。

在我即将在此放置此示例时，我有机会审查先前引用的电子邮件讨论。在进行 Google 搜索时，我还发现了 Martin Maechler 的一份稍晚的贡献，指出包 **expm** 有新版本。包 `Matrix` 也有更近期的版本。使用 2013 年 7 月的最新 CRAN 发行版，我无法重现 2011 年观察到的极端计时差异。计算两个负对数似然的数据和代码如下，并附带对所得结果的一些检查。请注意，我们在特定机器（J6）上离线执行此代码，以保持计时一致。

```
require(expm)

## Loading required package: expm
## Loading required package: Matrix
##
## Attaching package: 'expm'
## The following object is masked from 'package:Matrix':
##
##     expm

tt <- c(10.77, 1.6, 2.9, 3.67, 4.69, 5.71, 7.94, 9.67, 11.77, 17.77, 23.77,
        32.77, 40.73, 47.75, 54.9, 62.81, 72.88, 98.77, 125.92, 160.19, 191.15,
        223.78, 287.7, 340.01, 340.95, 342.01)
y <- c(1.396, 3.784, 5.948, 7.717, 9.077, 10.1, 11.263, 11.856, 12.251,
       12.699, 12.869, 13.048, 13.222, 13.347, 13.507, 13.628, 13.804, 14.087,
       14.185, 14.351, 14.459, 14.756, 15.262, 15.703, 15.703, 15.703)
ones <- rep(1, length(tt))

Mpred <- function(theta) {
  # WARNING: assumes tt global
  kvec <- exp(theta[1:3])
  k1 <- kvec[1]
  k2 <- kvec[2]
  k3 <- kvec[3]
  # MIN problem tetrabuthylazene disappearance
  z <- k1 + k2 + k3
  y <- k1 * (exp(-k1 * tt) - exp(-z * tt)) / z +
       11 + 0.5 * (-z + sqrt(z)) * (y)
  y2 <- 0.5 * (-z + sqrt(z)) * (y)
  val <- 100 * (1 - (k1 * k2 * y2) * exp(y2 * tt) - (k1 + k2 + 11)
       * exp(-z * tt)) / (y2 - 11)
} # val should be a vector if tt is a vector

neglog <- function(theta) {
  pred <- Mpred(theta)
  sigma <- exp(theta[4])
  -sum(dnorm(y, mean = pred, sd = sigma, log = TRUE))
}

nlogl <- function(theta) {
  k <- exp(theta[1:3])
  sigma <- exp(theta[4])
  A <- cbind(c(k[1], k[2]), c(k[1], -(k[2] + k[3])))
  x0 <- c(0, 100)
}
sol <- function(tt) {
  100 - sum(exp(A * tt) ^ 3 * x0)
}
pred <- sapply(tt, sol)
-sum(dnorm(y, mean = pred, sd = sigma, log = TRUE))
mytheta <- c(-2, -2, -2, -2)
vnlogl <- nlogl(mytheta)
cat("nlogl(-2,-2,-2,-2) = ", vnlogl, "\n")
## nlogl(-2,-2,-2,-2) = 3292470
vnegl <- neglog(mytheta)
cat("neglog(-2,-2,-2,-2) = ", vnegl, "\n")
## neglog(-2,-2,-2,-2) = 3292470
```

我们现在有两种方法来计算负对数似然，nlogl() 和 neglog()。此外，我们已检查它们对一组参数给出相同的答案。nlogl() 函数使用 expm() 指数矩阵函数，在记法上非常方便，但以可靠计算困难而臭名昭著（Moler and Loan, 2003）。R 中有两组函数来计算它，一组在 Matrix 包中，另一组在 expm 包中（该包有多种方法，我们将使用每个包选择的默认方法）。

| | nlogl | neglog | ratio |
|---|---|---|---|
| 常规 | 55612122 | 25497.7 | 2181.067 |
| 编译 | 55412567 | 25679.3 | 2157.869 |
| 常规+expm | 14615661 | 26292.7 | 555.884 |
| 编译+expm | 14571569 | 26148.5 | 557.262 |

很明显，expm 代码比 Matrix 中的代码高效得多，如果我们想要高效计算，避免矩阵指数是一个非常非常好的主意。而且，在这种情况下，我们从编译器中获益甚微。

### 18.3.4 专用化代码

我们在第 11 章中提到过，边界约束对于函数最小化程序的可靠性和实用性非常有用。但是，我们应该注意，边界约束功能并非没有代价。在我的包 Rvmin 和 RegmIn 中，我检查边界，然后为有界或无约束情况调用单独的函数。让我们检查一个无约束问题，看看这是否值得。

```
require(microbenchmark)
require(Rvmin)
require(RegmIn)
seq <- function(x) {
  sum(seq_along(x) * (x - 0.5 * seq_along(x))^2)
}
```

