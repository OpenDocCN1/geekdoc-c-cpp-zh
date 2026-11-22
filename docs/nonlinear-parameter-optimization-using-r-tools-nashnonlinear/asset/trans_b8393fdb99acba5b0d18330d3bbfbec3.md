

作为我们的基础模型，并使用起始参数向量 c(1, 1, 1)。我们将此起始值转换为未缩放的 Hobbs 模型和 Hobbs–Bates 模型。此外，我们只优化缩放的 Hobbs 函数，然后在假定最优处转换另外两个模型的参数。然而，我们确实会重新评估未缩放和 Bates 函数，以确保我们得到相同的解。

| | 函数值 | p1 效应 | p2 效应 | p3 效应 |
|---|---|---|---|---|
| hobbss - start | 10685.28775 | -0.9481658 | 0.7259787 | -0.771187 |
| uhobbs - start | 10685.28775 | -0.941062 | 0.7239787 | -0.771187 |
| hbates - start | 10685.28775 | -0.941062 | 1.689136 | -0.906786 |
| hbates - final | 2.58765 | 92.435940 | 40.769094 | 387.872740 |
| uhobbs - final | 2.58765 | 92.435940 | 40.769094 | 387.872740 |
| hbates - final | 2.58765 | 92.435940 | 405.478530 | 47.916044 |

表格显示，在起始参数附近将某个参数移动 1% 对平方和函数值的影响较小。确实，函数值的变化最多仅为微小的 1.7%。相比之下，在最小值处，改变渐近参数（b1、sb1 或 Asym）会使平方和变化超过 92%。对于另外两个参数的类似百分比变化，hobbs.f() 和 shobbs.f() 的变化相同，但对于参数的 1% 变化，两个函数分别变化约 41% 和 388%。Bates 重参数化不同，平方和对 xmid 参数非常敏感——变化 605%，而 scale 的 1% 变化“仅”导致 48% 的变化。

## 16.7 方法对起始点的鲁棒性

我们现在可以考察缩放或重参数化是否能让我们更容易找到解。对优化和非线性建模新手用户的一个常见告诫是，为迭代方法选择不同的、希望更好的起始点。然而，这并不总是有用的建议。如果我们知道答案，就不需要优化了！

为此练习，我们最初在由 0 和 5 界定的盒子中，为三个缩放参数中的每一个生成了 1000 个伪随机点。然后我们生成了未缩放和 Bates 的起始值。代码如下所示。

```r
# generate 1000 sets of points in [0, 5] with runif()
set.seed(1234)
nrun <- 1000
ustart <- matrix(runif(n * nrun, 0, 5), nrow = nrun, ncol = 3)
ustart <- cbind(ustart, diag(c(100, 10, 0.1)))
bstart <- matrix(NA, nrow = nrun, ncol = 3)
for (i in 1:nrun) {
  b1 <- ustart[i, 1]
  b2 <- ustart[i, 2]
  b3 <- ustart[i, 3]
  Asym <- 1/b3
  scale <- 1/b3
  xmid <- log(b2)/b3
  bstart[i, 1] <- xmid
  bstart[i, 2] <- xmid
  bstart[i, 3] <- scal
}
```

由于起始值等价，我们可以比较三个模型（即未缩放、缩放和 Bates）的性能。此练习显示 Bates 模型的结果比我预期的要差，在检查时，我发现某些起始参数集对 Bates 模型来说是不可接受的——函数或梯度计算中返回了无穷大或 NaN 结果。然后我尝试从 Bates 模型开始，并按以下代码生成参数。请注意，我们现在不再将 Asym 参数限制为大于 92（最大数据值）。这不是绝对要求，因为数据可能高于或低于我们的模型，但它确实避免了一些不可接受的起始值。此外，xmid 参数被限制在 2 到 11 之间，scale 大于 0.05。

```r
## random Bates start generate 1000 sets of points in [0, 5) with runif()
set.seed(12345)
runm <- 1000
bstart <- matrix(runif(3 * runm, 0, 1), nrow = runm, ncol = 3)
minasymp <- 92
bstart[, 1] <- bstart[, 1] * (500 - minasymp) + minasymp
bstart[, 2] <- bstart[, 2] * 9 + 2 # inside t interval
scal0 <- 0.05
bstart[, 3] <- bstart[, 3] * (5 - scal0) + scal0 # no check for zero!
nrun <- runm
ustart <- bstart
for (i in 1:nrun) {
  Asym <- bstart[i, 1]
  xmid <- bstart[i, 2]
  scal <- bstart[i, 3]
  b1 <- Asym
  b2 <- exp(xmid/scal)
  b3 <- 1/scal
  ustart[i, 1] <- b1
  ustart[i, 2] <- b1/100
  ustart[i, 3] <- b2
  ustart[i, 2] <- b2/10
  ustart[i, 2] <- b2/10
  ustart[i, 3] <- b3
  ustart[i, 3] <- b3 * 10
}
dput(bstart, file = "supportdocs/scaling/batestrtb.dput")
dput(ustart, file = "supportdocs/scaling/batesstrtu.dput")
dput(ustart, file = "supportdocs/scaling/batesestru.dput")
```

然而，即使在为 Bates 模型生成参数时采取了上述预防措施，在尝试优化时，模型在初始评估时有时仍会给出无穷大或 NaN 结果。因此，我们通过找出导致三个模型中任何一个失败的唯一集合，从起始集中消除了某些点。

```r
exlist <- c() # empty
extype <- c() # to record type
nex <- 0

cat("Run scaled model -- ")
## Run scaled model --

for (i in 1:nrun) {
  # for (i in 1:160) {
  st <- as.numeric(ustart[i, ])
  ga <- shobbs.g(st)
  badgrad <- FALSE
  if (any(is.na(ga)) | any(!is.finite(ga))) {
    badgrad <- TRUE
  }
  if (badgrad) {
    exlist <- c(exlist, i)
    extype <- c(extype, "B")
  }
}
cat("found ", length(exlist) - nex, " bad starts\n")
## found 0 bad starts

nex <- length(exlist)
cat("Run scaled model -- ")
## Run scaled model --

for (i in 1:nrun) {
  # for (i in 1:160) {
  st <- as.numeric(ustart[i, ])
  ga <- shobbs.g(st)
  badgrad <- FALSE
  if (any(is.na(ga)) | any(!is.finite(ga))) {
    badgrad <- TRUE
  }
  if (badgrad) {
    exlist <- c(exlist, i)
    extype <- c(extype, "S")
  }
}
cat("found ", length(exlist) - nex, " bad starts\n")
## found 0 bad starts

nex <- length(exlist)
cat("Run unscaled model -- ")
## Run unscaled model --

for (i in 1:nrun) {
  # for (i in 1:160) {
  st <- as.numeric(ustart[i, ])
  ga <- hobbs.g(st)
  badgrad <- FALSE
  if (any(is.na(ga)) | any(!is.finite(ga)))
    badgrad <- TRUE
  if (badgrad) {
    exlist <- c(exlist, i)
    extype <- c(extype, "u")
  }
}
cat("Found ", length(exlist) - nex, " bad starts\n")

## found 38 bad starts

nex <- length(exlist)
exlist <- unique(exlist)
options(width = 80)
print(exlist)

##  [1] 11 28 94 99 119 120 175 265 281 347 358 373 442 446 474 538
## 541 551 557
##  [20] 579 595 595 616 250 623 671 693 723 731 774 776 780 832 871 878
## 900 945 986
```

我们现在可以继续探究不同方法在三个模型下优化平方和函数方面的表现。

### 16.7.1 优化技术的鲁棒性

使用 optimx 包，运行计算的代码简单但繁琐，此处省略。

| | Marter | shobes | shobes | 总计 |
|---|---|---|---|---|
| ss=v2.6 | 6155 | 4869 | 8103 | 19116 |
| ss <2.6 | 7187 | 8482 | 5241 | 20910 |
| Total | 13342 | 13342 | 13342 | 40026 |

这些结果表明，尽管重参数化提供了稳定性，但 Bates 模型的成功率低于缩放的 Hobbs 模型，而未缩放模型的成功率要低得多。如果我们将成功度量限制在同时满足 KKT 条件的结果上，未缩放模型则惨遭失败，尽管这很可能是缺乏缩放的直接结果。这种缺乏缩放增加了未缩放 Hessian 的条件数，但 optimx 中用于 KKT 测试的容差为梯度的 0.001 以及最小到最大 Hessian 特征值比率的 1e-06。请注意，我们正在使用的解是将 optimx() 的 BFGS 方法应用于无约束 Hobbs 模型的第一个随机起始值。我们对该解进行缩放并计算缩放 Hobbs 模型的量。将 BFGS 应用于缩放 Hobbs 模型中同一起始值的缩放版本，实际上并未成功找到良好的解。非线性建模的生活就是这样。

```r
brunall$j12.6.k <- ( brunall$j12.6.k & brunall$kkt1 & brunall$kkt2)
mypopt26k <- table(brunall$j12.6.k, brunall$model, useNA = "no")
print(mypopt26k)
```

| | hbates | shobbs | shobbs |
|---|---|---|---|
| FALSE | 7841 | 7355 | 13342 |
| TRUE | 5501 | 5997 | 0 |

```r
## Get the first unscaled solution parameters
hobbs <- as.numeric(c(brun1[1, "b1"], brun1[1, "b2"], brun1[1, "b3"]))
cat("First unscaled solution has sum of squares=", hobbs.f(hobbs), "\n")
## First unscaled solution has sum of squares= 22.9947
```

```r
require(numDeriv)
hessian <- hessian(hobbs.f, hobbs)
## Residual of the unscaled function at this solution
print(hessian)
```

| | [,1] | [,2] | [,3] |
|---|---|---|---|
| [1,] | 0.225654 | -0.998172 | 910.664 |
| [2,] | -0.998173 | 4.427138 | -3989.510 |
| [3,] | 910.663644 | -3989.509799 | 3756349.376 |

```r
## Eigenvalues
print(eigen(hessian)$value)
## [1] 3.75635e+06 1.94973e-01 -1.96168e-04
```

```r
## Gradient of unscaled function
print(as.numeric(hobbs.g(hobbs)))
## [1] 0.0751719 -0.1095026 48.5989307
```

```r
## scale the parameters
shobbs <- hobbs * c(0.1, 0.01, 0.1, 10) # scale the parameters
shobbs.f <- hessian(hobbs.f, hobbs)
## Hessian of the scaled function at this solution (when scaled)
print(shobbs.f)
```

| | [,1] | [,2] | [,3] |
|---|---|---|---|
| [1,] | 2255.543 | -998.713 | 9108.64 |
| [2,] | -998.173 | 442.714 | -3999.51 |
| [3,] | 9108.636 | -3989.510 | 375631.49 |

```r
## Eigenvalues
print(eigen(shobbs.f)$value)
## [1] 40200.24451 63.07288 -0.56663
```

```r
## Gradient of scaled function
print(as.numeric(hobbs.g(hobbs)))
## [1] 7.51719 -1.09503 4.85989
```

在上述表格中，我们使用 14 种方法对略少于 1000 个起始点进行处理。我们可以按方法细分结果。我们只显示

