

![](img/8b39554766b5ae2263c68dd2c62fa4d6_304_0.png)

图 9.23 (a) 酒精参与的估计概率随驾驶员年龄变化的图。 (b) 来自 25 个自助样本的估计（参见第 9.6.1 节）。

这两个方程没有解析解，因此必须使用数值算法来找到估计值 \(\hat{\alpha}\) 和 \(\hat{\beta}\)。例如，R 使用一种称为迭代重加权最小二乘的过程；寻找函数零点的牛顿法的多变量版本；对于学习过线性代数的人来说，它使用 \(\ln L(\alpha, \beta)\) 的梯度和黑塞矩阵。

## 示例 9.12 对于宾夕法尼亚州的 FARS 死亡数据，估计的逻辑回归方程为

```
$$\ln \left( \frac{\hat{p}}{1 - \hat{p}} \right) = -0.123 - 0.029x$$
```

（参见图 9.23）。对于一名 25 岁的驾驶员，酒精参与的估计概率为

```
$$\hat{p} = \frac{e^{-0.123 - 0.029 \times 25}}{1 + e^{-0.123 - 0.029 \times 25}} = 0.3$$
```

以及酒精参与与未参与的比值为

```
$$\frac{\hat{p}}{1 - \hat{p}} = e^{-0.123 - 0.029 \times 25} = 0.428.$$
```

同样，我们发现 35 岁驾驶员酒精参与的比值为 \(\hat{p}_2 / (1 - \hat{p}_2) = 0.32\)。比值比为 \(0.428 / 0.32 = 1.34\)。25 岁驾驶员致命事故中酒精参与的比值是 35 岁驾驶员致命事故中酒精参与比值的 1.34 倍。或者说，25 岁驾驶员致命事故中酒精参与的比值比 35 岁驾驶员致命事故中酒精参与的比值高 34%。

## R 注：

FARS 数据存储在名为 Fatalities.csv 的文件中。在 R 中，使用 glm 命令执行逻辑回归。语法与 lm 命令类似，只是必须指定 Y 变量服从二项分布（伯努利分布）：

```
> glm(Alcohol ~ Age, data = Fatalities, family = binomial)
...
Coefficients:
(Intercept)      Age
-0.12262    -0.02898
x <- seq(71, 91, length=500)   # vector spanning the age range
y <- exp(-.123-.029*x) / (1+exp(-.123-.029*x))
plot(x, y, type = "l", ylim = c(0,1), xlab = "age",
     ylab = "Probability of alcohol")
points(Fatalities$Age, Fatalities$Alcohol) # observations
```

## 示例 9.13

假设一家医院进行一项研究，以查看患者是否感染（y = 1 表示是）与其住院天数（x，以天为单位）之间是否存在关联。对其数据进行的逻辑回归给出

\(\ln\left(\frac{\hat{p}}{1-\hat{p}}\right) = -1.942 + 0.023x.\)

如果有人在该医院多住一周，感染的比值如何变化？

### 解答

要比较比另一位患者多住 \(\Delta x = 7\) 天的人的感染比值，计算 \(e^{0.023 \cdot 7} = 1.175\)。因此，多住一周会使感染比值增加约 17.5%。或者，我们可以这样表述这一结果：在医院多住 7 天，感染比值就会增加 1.175 倍。

逻辑回归是广义线性模型的一个特例；另一种常见版本是泊松回归，其中 Y 服从均值为 \(\exp(\alpha + \beta x)\) 的泊松分布；详情见 Collett (2003)、Dobson (2002)、Kutner et al. (2005)、McCullagh and Nelder (1989)。我们中的一位（Hesterberg）在 Google 咨询一个项目，利用泊松回归根据一天中的时间和一周中的天数预测数十亿个搜索短语的网络流量。流量超过预测的搜索可能会被标记用于 Google Trends。例如，2010 年 11 月 21 日的一个热门搜索是“ben roethlisberger punched.”

## 9.6.1 逻辑回归的推断

逻辑回归中的标准误基于与第 9.4 节相似的假设；我们假设如下：

- x 值是固定的，不是随机的。
- x 值与 log(p/(1 - p)) 之间的关系是线性的。
- Y 值服从参数为 p_i 的伯努利分布。
- Y 值相互独立。

我们将依赖软件来计算系数和预测值（p̂）的标准误。

可以使用标准误来生成置信区间、t 统计量、P 值和假设检验，但需警告，样本量可能需要相当大，这些结果才准确。某些软件会计算 t 统计量，但却令人钦佩地拒绝打印基于这些 t 统计量的 P 值，因为这些 P 值不可信。

或者，我们可以使用自助法来估计标准误和置信区间。我们对个体进行重采样，即重采样配对值（年龄，酒精）。对于每个自助数据集，我们估计逻辑回归参数并计算所需的预测值。图 9.23b 显示了 25 个自助样本的预测值。这大致说明了变异性，并表明一些分布是偏斜的——例如，80 岁时酒精参与概率的预测值大多接近零，但也有少数较大的值。

图 9.24 显示了 1000 个自助样本中 β 的直方图和正态分位数图，图 9.25 显示了 20 岁时酒精参与概率的直方图和正态分位数图。

![](img/8b39554766b5ae2263c68dd2c62fa4d6_306_0.png)

**图 9.24** β 的直方图和正态分位数图，β 是酒精参与与驾驶员年龄之间的逻辑回归斜率系数。

![](img/8b39554766b5ae2263c68dd2c62fa4d6_307_0.png)

图 9.25 20 岁时参与概率的直方图和正态分位数图。

β 的自助百分位置信区间为 (-0.056, -0.008)，20 岁时酒精参与预测的置信区间为 (0.20, 0.47)。这些区间相当宽，概率范围为 20%-47%，斜率比值为 7:1。为作比较，我们指出基于公式标准误的区间类似：β 为 (-0.056, -0.002)，概率为 (0.187, 0.475)。

## R 注：

从 glm 对象中提取系数的命令是 coef。plogis 命令是逻辑随机变量的累积分布函数，是计算 exp(x)/(1+exp(x)) 的便捷方法。

```
fit <- glm(Alcohol ~ Age, data = Fatalities, family = binomial)
data.class(fit) # is a "glm" object, so for help use:
help(glm)

fit
coef(fit) # prints the coefficients and other basic info
summary(fit) # gives standard errors for coefficients, etc.

x <- seq(17, 91, lengths=500) # vector spanning the age range
# compute predicted probabilities
y1 <- exp(-.123 - .029*x) / (1+exp(-.123-.029*x))
y2 <- plogis(coef(fit)[1] + coef(fit)[2] * x)

plot(Fatalities$Age, Fatalities$Alcohol,
     ylab = "Probability of alcohol")
lines(x, y2)

# Full bootstrap - slope coefficient, and prediction at age 20
N <- 10^3
n <- nrow(Fatalities)              # number of observations
alpha.boot <- numeric(N)
beta.boot <- numeric(N)
pPred.boot <- numeric(N)

for (i in 1:N) {
  index <- sample(n, replace = TRUE)
  Fatal.boot <- Fatalities[index, ]   # resampled data
  fit.boot <- glm(Alcohol ~ Age, data = Fatal.boot,
                  family = binomial)
  alpha.boot[i] <- coef(fit.boot)[1]   # new intercept
  beta.boot[i] <- coef(fit.boot)[2]    # new slope
  pPred.boot[i] <- plogis(alpha.boot[i] + 20 * beta.boot[i])
}

quantile(beta.boot, c(.025, .975))   # 95% percentile intervals
quantile(pPred.boot, c(.025, .975))

par(mfrow=c(2,2))                    # set layout
hist(beta.boot, xlab = "beta*", main = "**")
qqnorm(beta.boot, main = "**")
qqnorm(pPred.boot, main = "**")
hist(pPred.boot, xlab = "p*", main = "**")
# Figures in the text also use abline to add lines, and legend.
par(mfrow=c(1,1))                    # reset layout
```

predict 命令也可用于给出预测值。predict 的必需参数是模型对象（glm 命令的输出）和一个包含你希望进行预测的解释变量值的数据框。默认情况下，predict 返回预测的 a + bx。要获得预测概率，请提供参数 type = "response"。我们通过复现图 9.23 来说明 predict 的用法：

```
help(predict.glm)                    # for more help on predict

n <- nrow(Fatalities)                # number of observations
x <- seq(17, 91, length=500)         # vector spanning the age range
df.Age <- data.frame(Age = x)        # data frame to hold
# explanatory variables, will use this for making predictions

plot(Fatalities$Age, Fatalities$Alcohol,
     ylab = "Probability of alcohol")
for (i in 1:25) {
  index <- sample(n, replace = TRUE)
  Fatal.boot <- Fatalities[index, ]   # resampled data
```

