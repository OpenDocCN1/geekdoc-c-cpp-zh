

| 方法 | V1 | V2 | V3 | V4 | V5 |
|---|---|---|---|---|---|
| nlm1nb | -29.6903 | 1.03618 | -0.042352 | -41.311 | 79.209 |
| Regmin | -28.6807 | 1.03619 | -0.042352 | -41.310 | 79.207 |
| nashb | -28.6803 | 1.03618 | -0.042354 | -41.308 | 79.209 |
| bfgs | -25.3920 | 1.01751 | -0.043002 | -35.760 | 82.639 |
| CG | -25.3920 | 1.01751 | -0.043002 | -35.760 | 82.639 |
| Nelder-Mead | -25.3920 | 1.01751 | -0.043002 | -35.760 | 82.639 |
| lbfgsb3 | -25.3920 | 1.01751 | -0.043002 | -35.760 | 82.639 |
| hjnkb | -13.2112 | 0.96400 | -0.031632 | -39.492 | 71.582 |
| bobyqa | -1.1530 | 0.91213 | -0.018279 | -31.496 | 57.114 |
| newuoa | -1.1312 | 0.91192 | -0.018244 | -31.399 | 57.140 |
| spg | -1.1713 | 0.91260 | -0.017798 | -31.549 | 56.304 |
| nlm | -1.1054 | 0.91246 | -0.017685 | -31.490 | 56.144 |

新一代收敛 TRUE

| 方法 | V1 | V2 | V3 | V4 | V5 | V6 | V7 |
|---|---|---|---|---|---|---|---|
| ucminf | 985.52 | 27 | 23 | NA | 0 | TRUE | |
| Rvmmin | 985.52 | 68 | 23 | NA | 0 | TRUE | |
| nlm1nb | 985.52 | 45 | 24 | NA | 0 | TRUE | |
| nashb | 985.52 | 210 | NA | NA | 1 | FALSE | |
| Rcgmin | 985.52 | 1050 | NA | NA | 0 | FALSE | |
| bfgs | 986.67 | 51 | 51 | NA | 0 | FALSE | |
| CG | 986.67 | 51 | 51 | NA | 0 | FALSE | |
| Nelder-Mead | 986.67 | 51 | 51 | NA | 0 | FALSE | |
| lbfgsb3 | 986.67 | 51 | 51 | NA | 0 | FALSE | |
| hjnkb | 995.02 | 10007 | NA | 16 | 1 | FALSE | |
| bobyqa | 1019.36 | 235 | NA | NA | 0 | FALSE | |
| newuoa | 1039.43 | 217 | NA | NA | 0 | FALSE | |
| spg | 1041.92 | 2764 | NA | 1501 | 1 | FALSE | |
| nlm | 1041.92 | 2764 | NA | NA | 1501 | 1 | FALSE |

| 方法 | kkt2 | xtimes |
|---|---|---|
| ucminf | FALSE | 0.080 |
| Rvmmin | FALSE | 0.068 |
| nlm1nb | FALSE | 0.064 |
| nashb | FALSE | 0.068 |
| Rcgmin | FALSE | 0.116 |
| bfgs | FALSE | 0.132 |
| CG | FALSE | 0.136 |
| Nelder-Mead | FALSE | 0.136 |
| lbfgsb3 | FALSE | 0.136 |
| hjnkb | FALSE | 0.465 |
| bobyqa | FALSE | 0.012 |
| newuoa | FALSE | 0.008 |
| spg | FALSE | 4.280 |
| nlm | FALSE | 0.000 |

读者对 **optimx** 产生的各种结果感到沮丧是可以理解的。然而，最成功的方法（即残差平方和最小的方法）与非线性最小二乘解之间普遍存在一致。

### 13.1.2 应消除哪个参数？

在刚刚完成的计算中，我们选择消除 $b_3$。相比于 $b_4$、$b_5$ 或 $b_7$ 中的任何一个，选择这个有什么理由吗？事实证明，选择可能很重要。特别是，当消除 $b_6$ 时，通过 `nlfb()` 或 **optimx** 得到的最佳非线性最小二乘解的残差平方和为 1008.334。这显然与消除任何其他参数时找到的最优值 985.5175 不接近。尝试全为 1 的起始向量确实允许 **optimx** 的两种方法找到较低的值，但 `nlfb()` 仍然停留在较高的残差平方和上。无约束参数 $b_6$ 在数值上最大，在消除 $b_3$ 时，它作为除数出现。当我们消除 $b_6$ 时，相当小的 $b_3$ 是我们的除数，优化过程中的不幸步骤可能会导致除以零的风险。然而，这个问题似乎不影响 $b_5$ 的消除，$b_5$ 的数量级也相当大。

### 13.1.3 缩放和中心化？

在开发此示例的过程中，我探索了关于变量中心化的常规建议，即减去它们的均值。对于线性回归，这通常可以稳定计算，并将正规方程（或其等价形式）的维度减少 1。也可以通过除以标准差来标准化变量。

然而，在本示例中，对变量进行中心化或标准化会引入一个使约束复杂化的变化。除非这种稳定能带来非常大的优势，否则我会避免使用它。然而，简单的 10 的幂缩放是有用的，无需进行代数操作。我发现，如果按以下方式分别将数据列相乘来缩放，那么所有四种待消除参数的选择都能用 **optimx** 得到至少一个满意的解：

- 1e+00
- 1e-02
- 1e-01
- 1e-03
- 1e+02
- 1e+00

然而，消除 $b_6$ 仍然未能得到非线性最小二乘解。

### 13.1.4 非线性规划包

让我们尝试使用包 **alabama** 的 `constrOptim.nl()` 和 `auglag()` 增广拉格朗日方法，以及 **Rsolnp** 的 `solnp()` 函数。这些方法都可以处理不等式约束，但目前我们将仅使用等式约束功能。再次提醒，不同函数的调用语法并未标准化，特别是要注意 `solnp()` 的 `eqB` 字段。我们在代码中包含了雅可比计算，但不一定使用它。请注意，还有一个包 **Rdonlp2**，它是 Peter Spellucci 的 DONLP2 非线性规划代码的接口。然而，这个 R-forge 包存在许可限制，因此我不愿在此处深入使用它。以下是其他代码的设置。

```
resall <- function(x, data) {
b1 <- x[1]
b2 <- x[2]
b3 <- x[3]
b4 <- x[4]
b5 <- x[5]
b6 <- x[6]
res <- dtastwo * b2 + dtasthree * b1 + dtasfour * b4 + dtasfive *
               b5 + dtasix * b6 + b1 + dtasone
return(res)
}
jacall <- function(x, dta) {
  b1 <- x[1]
  b2 <- x[2]
  b3 <- x[3]
  b4 <- x[4]
  b5 <- x[5]
  b6 <- x[6]
  nobs <- dim(dta)[1]
  u <- cbind(rep=1, nobs, -dtastwo, -dtasthree, -dtasfour,
             -dtasfive, -dtasix)
}
ssall <- function(x, dta) {
  res <- resall(x, dta)
  sum(res * res)
}
stones <- rep(1, 6) # trivial start
names(stones) <- c("b1", "b2", "b3", "b4", "b5", "b6")
ston <- ssall(nummod) # unconstrained parameter start
```

我们不会展示所有输出，因为输出量相当大。对于起始值 stones，constrOptim.nl()、auglag() 和 solnp() 的调用序列如下。

```
require(alabama)
adlabc <- constrOptim.nl(par = stones, fn = ssall, heq = conv,
    tol = hn)
auglag <- auglag(stones, fn = ssall, heq = conv, dta = hn)
require(Rsolnp)
asolnp <- solnp(stones, fun = ssall, eqfun = conv, eqB = c(0),
    dta = hn)
```

```
## Loading required package: alabama
##
## Start from all ones -- constrOptim.nl
## b1 b2 b3 b4 b5
## -21.673745 1.005383 0.016668 -0.051264 -30.666798
## b6
## 94.321144
## constrOptim.nl sumsquares = 1003.8 constr. violation= 7.8447e-08
```

```
## Start from unconstrained model -- constrOptim.nl
## (Intercept) two three four five
## -16.404246 0.979924 0.018991 -0.043194 -37.568187
## six
## 85.940314
## constrOptim.nl sumsquares = 997.18 constr. violation= 9.2954e-08
```

```
## Start from all ones -- auglag
## b1 b2 b3 b4 b5
## -13.694176 0.968233 0.014537 -0.045940 -28.667509
## b6
## 90.596584
## auglag: sumsquares = 1005.3 constr. violation= 1.9809e-11
```

```
## Start from unconstrained model -- auglag
## (Intercept) two three four five
## -18.188436 0.982143 0.018380 -0.042621 -37.150893
## six
## 86.147218
## auglag: sumsquares = 993.04 constr. violation= 1.3769e-08
```

```
## Loading required package: Rsolnp
## Loading required package: truncnorm
## Loading required package: parallel
## Start from all ones -- solnp
## b1 b2 b3 b4 b5
## 15.3698499 0.9193906 0.1548982 0.0078678 -55.1476935
## b6
## -2.801146
## solnp: sumsquares = 1008.3 constr. violation= -8.043e-13
## Start from unconstrained model -- solnp
## (Intercept) two three four five
## -28.728953 1.036451 0.022111 -0.042383 -41.326619
## six
## 79.215658
## solnp: sumsquares = 995.52 constr. violation= 2.5975e-12
```

结果再次不一致。请注意，`auglag()` 可以接受不可行的起始参数，而 `constrOptim.nl()` 要求起始值满足约束条件。

### 13.1.5 递增惩罚的顺序应用

惩罚函数是另一种尝试施加约束的方法，尽管是近似的。我们从原始目标函数构建一个目标函数，然后添加约束违反的正函数的某个加权倍数。在我们的情况中，约束是等式，因此我们对其值取平方。我们使用因子 pen 进行缩放，其默认值为 100，但它是我们接下来修改后的目标函数的一个参数。

为了自动化此过程，我们从 pen=10 开始，并依次增加它，直到残差平方和在迭代之间不再变化。当然，这并非一种保证有效的过程。

```
hassanp.f <- function(x, pen = 100, dta) {
mod <- x[1] + x[2] * dta@two + x[3] * dta@three + x[4] *
dta@four + x[5] * dta@five + x[6] * dta@six
```

