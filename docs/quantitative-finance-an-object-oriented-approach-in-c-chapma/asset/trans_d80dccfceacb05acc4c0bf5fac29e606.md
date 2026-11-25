

```cpp
template <class target_price_process,
          class controlvariate_price_process,
          class random_variable>
double MCControlVariateMapping<target_price_process,
                               controlvariate_price_process,
                               random_variable>::
    mapping(random_variable x)
{
    return target.mapping(x) - controlvariate.mapping(x)
           + controlvariate_values_sum;
}

template <class target_price_process,
          class controlvariate_price_process,
          class random_variable>
double MCControlVariateMapping<target_price_process,
                               controlvariate_price_process,
                               random_variable>::
    mappingArray(random_variable x)
{
    return target.mappingArray(x) - controlvariate.mappingArray(x)
           + controlvariate_values;
}
```

清单 7.15：为模板类 MCControlVariateMapping 实现 mapping()（用于标量收益）和 mappingArray() 的代码

且 g(U) 方差相近，并令 a = 0, b = 1，我们可以用下式替代蒙特卡洛估计量 (7.2)

\[
\hat{I}_N = \left( \frac{1}{N} \sum_{i=1}^N (f(u_i) - g(u_i)) \right) + E[g(U)]
\] (7.50)

以及两个高度相关随机变量 f(U) 和 g(U) 的差值方差远低于 f(U) 单独的方差：

\[
\text{Var}[f(U) - g(U)] = \text{Var}[f(U)] + \text{Var}[g(U)] - 2\rho\sqrt{\text{Var}[g(U)]\text{Var}[f(U)]}
\] (7.51)

其中 \(\rho\) 是 f(U) 和 g(U) 之间的相关系数。

这种控制变量方差减小方法在类模板 MCControlVariateMapping 中实现，它可以在“普通”蒙特卡洛实现中替代 MCMapping，因为它提供了公共成员函数 mapping() 和 mappingArray()，用于将随机变量映射为折现收益。如前所述，“普通”映射（因此也是 f(·)）封装了模型、折现和收益。第二个“普通”映射表示 g(·)，并封装控制变量模型、折现和收益。MCControlVariateMapping 将两个普通映射结合在一起，封装 f(·)、g(·) 和控制变量计算

(7.50)。因此控制变量 \( g() \) 可能在其“模型”（即输入随机变量如何映射为基础金融变量的实现）、折现或收益方面与目标 \( f()\) 不同；唯一要求是 \( E[g(U)] \) 精确已知，且 \( f(U) \) 和 \( g(U) \) 高度相关。

因此 MCControlVariateMapping 的构造函数为

```
MCControlVariateMapping(
    MCMapping<target_price_process,
    random_variable>& xtarget,
    MCMapping<controlvariate_price_process,random_variable>&
    xcontrolvariate,
    const Array<double,1>& xcontrolvariate_values)
```

其中 target_price_process 和 controlvariate_price_process 可以不同，但必须由相同的 random_variable 驱动。构造函数参数 xcontrolvariate_values 包含 E[g(U)] 的精确值，通常可能是一个向量。

实现 mapping()（用于标量收益）和 mappingArray()（用于向量值收益）的代码见清单 7.15，MCControlVariateMapping 的完整实现可在网站上的文件 MCEngine.hpp 中找到。

在金融蒙特卡洛模拟中使用控制变量的教科书示例是算术平均（或亚洲）期权的情况。该期权在 Black/Scholes 模型中没有封闭形式定价公式，因为对数正态随机变量的算术平均不是对数正态分布。然而，几何平均是对数正态分布且与算术平均高度相关，因此几何平均期权可以用封闭形式定价，并为算术平均期权提供有效的控制变量。

使用 MCControlVariateMapping 对基础股票价格算术平均的看涨期权进行定价的代码，即收益为

\[
\max \left( 0, \frac{1}{n} \sum_{j=1}^n S(t_j) - K \right)
\]

用于在离散日期 \( t_j \) 上观察到的基础股票价格 \( S(\cdot) \)，见网站上的文件 CVTest.cpp。几何平均的封闭式解使用第 4.3 节中的“Quintessential Option Pricing Formula”计算。基于模板的方法使得在“普通”版本（情况 1）、带反向采样（情况 2）、带控制变量（情况 3）以及同时带反向采样和控制变量（情况 4）下实现蒙特卡洛模拟变得容易。表 7.3 比较了所有四种情况。对于给定的模拟次数，反向采样和控制变量方差减小各使计算工作量增加约两倍，因此为了使结果可比，表格中每一行的情况 2 和 3 涉及的模拟次数是情况 1 的一半，情况 4 涉及的模拟次数是情况 1 的四分之一。使用控制变量

| 路径数 | MC 值 | 置信区间宽度 | MC 值 | 置信区间宽度 |
|---|---|---|---|---|
| 200 | 20.4445 | 9.8290 | 14.4162 | 5.0281 |
| 800 | 15.9943 | 3.6264 | 16.1170 | 2.7406 |
| 3200 | 16.4933 | 1.8148 | 16.0282 | 1.4640 |
| 12800 | 16.2209 | 0.8862 | 16.1802 | 0.7528 |
| 51200 | 16.1333 | 0.4409 | 16.0277 | 0.3741 |
| 204800 | 15.9870 | 0.2189 | 16.0116 | 0.1866 |
| 819200 | 16.0712 | 0.1103 | 16.0925 | 0.0939 |
| 3276800 | 16.0996 | 0.0553 | 16.0591 | 0.0467 |

| 路径数 | MC 值 | 置信区间宽度 | MC 值 | 置信区间宽度 |
|---|---|---|---|---|
| 200 | 16.6326 | 1.7580 | 15.9488 | 0.9979 |
| 800 | 16.2901 | 1.0580 | 16.0943 | 0.8569 |
| 3200 | 15.9721 | 0.4697 | 16.1298 | 0.4842 |
| 12800 | 16.0441 | 0.2420 | 16.1502 | 0.2278 |
| 51200 | 16.1128 | 0.1248 | 16.1698 | 0.1161 |
| 204800 | 16.0941 | 0.0605 | 16.1092 | 0.0558 |
| 819200 | 16.1015 | 0.0304 | 16.0819 | 0.0270 |
| 3276800 | 16.1004 | 0.0152 | 16.0899 | 0.0136 |

| 路径数 | Case 1/2 | Case 1/3 | Case 1/4 | Case 3/4 |
|---|---|---|---|---|
| 200 | 1.9548 | 5.5911 | 9.8500 | 1.7617 |
| 800 | 1.3232 | 3.4277 | 4.2320 | 1.2346 |
| 3200 | 1.2396 | 3.8637 | 3.7478 | 0.9700 |
| 12800 | 1.1773 | 3.6625 | 3.8903 | 1.0622 |
| 51200 | 1.1788 | 3.5320 | 3.7992 | 1.0757 |
| 204800 | 1.1730 | 3.6164 | 3.9217 | 1.0844 |
| 819200 | 1.1744 | 3.6240 | 4.0896 | 1.1285 |
| 3276800 | 1.1825 | 3.6289 | 4.0691 | 1.1213 |

表 7.3 对在 11 个等间距时间点上观察到的股票价格算术平均的行权价为 102、期限为 2.25 年的看涨期权进行定价。模型为 Black/Scholes，初始股票价格 100，波动率 63.64%，利率 5%。定价采用“普通”蒙特卡洛（情况 1）、带反向采样（情况 2）、带控制变量（情况 3）以及同时带反向采样和控制变量（情况 4）进行。“CI width”指围绕蒙特卡洛估计量的 95% 置信区间的宽度。

使用控制变量可使精度提高约 3.6 倍（不带反向采样）和 4 倍（带反向采样），这意味着在给定精度下，计算时间分别减少约 13 倍和 16 倍。

## 7.6.3 最优控制变量权重

可以注意到 (7.50) 可推广为

\[
\hat{I}_N = \left( \frac{1}{N} \sum_{i=1}^N (f(u_i) - \beta g(u_i)) \right) + \beta E[g(U)]
\] (7.52)

\(\beta\) 的最优选择可最小化 \(\text{Var}[f(U) - \beta g(U)]\)，换句话说，\(\beta\) 是将 f(u) 对 g(u) 进行线性回归的斜率，因此由下式给出

\[
\beta = \frac{\text{Cov}[f(U), g(U)]}{\text{Var}[g(U)]}
\] (7.53)

以这种方式选择最优 \(\beta\) 来计算 (7.52)，原始蒙特卡洛估计量 (7.2) 的方差将按以下因子减小

\[
1 - (\text{Corr}[f(U), g(U)])^2
\] (7.54)

其中 \(\text{Corr}[f(U), g(U)]\) 是 f(U) 和 g(U) 之间的相关系数。换句话说，为了使用“普通”估计量 (7.2) 达到与 (7.52) 相同的精度，需要进行 \(1/(1 - (\text{Corr}[f(U), g(U)])^2)\) 倍的模拟次数。

通常，f(U) 和 g(U) 之间的协方差 \(\text{Cov}[f(U), g(U)]\) 无法解析得知，因此我们必须使用方差和协方差的样本估计来计算 \(\beta\)，令

\[
\bar{f} = \frac{1}{N} \sum_{i=1}^N f(u_i)
\]

\[
\bar{g} = \frac{1}{N} \sum_{i=1}^N g(u_i)
\]

\[
\hat{\beta}_N = \frac{\sum_{i=1}^N (f(u_i) - \bar{f})(g(u_i) - \bar{g})}{\sum_{i=1}^N (g(u_i) - \bar{g})^2}
\] (7.55)

如果 \(\hat{I}_N\) 和 \(\hat{\beta}_N\) 在同一组模拟中计算，使用 \(\hat{\beta}_N\) 代入 (7.52) 会引入一些偏差。如果 \(\hat{\beta}_N\) 在独立（可能更小）的模拟集上单独于 \(\hat{I}_N\) 计算，则可避免此偏差。

(7.52) 可进一步推广以允许多个控制变量，即

\[
\hat{I}_N = \left( \frac{1}{N} \sum_{i=1}^N \left( f(u_i) - \sum_{j=1}^J \beta_j g_j(u_i) \right) \right) + \sum_{j=1}^J \beta_j E[g_j(U)]
\] (7.56)

