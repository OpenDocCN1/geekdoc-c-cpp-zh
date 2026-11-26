

| RowId | Description |
|---|---|
| 0 | DATA 数据 |
| Source | ORGANICS |
| 1 | RESPONSEVAR 响应 |
| Variable | TargetBuy |
| 2 | DIST 分布 |
| 3 | LINK 链接 |
| Function | Logit |
| 4 | TECH 优化技术 带稜脊的牛顿-拉夫逊法 |

## [Nobs]
### 观测数量

| RowId | Description | Value |
|---|---|---|
| 0 | NREAD 读取的观测数量 | 1688948.0 |
| 1 | NUSED 使用的观测数量 | 1574340.0 |

## [ResponseProfile]
### 响应概况

| OrderedValue | Outcome TargetBuy | Freq | Modeled |
|---|---|---|---|
| 0 | 1 已购买 已购买 | 387600.0 | * |
| 1 | 2 否 否 | 1186740.0 | |

## [ConvergenceStatus]
### 收敛状态

| Reason | Status | MaxGrad |
|---|---|---|
| 0 | 收敛准则 (GCONV=1E-8) | 0 4.419888e-08 |

## [Dimensions]
### 维度

| RowId | Description | Value |
|---|---|---|
| 0 | NDESIGNCOLS 设计中的列数 | 4 |
| 1 | NEFFECTS 效应数量 | 4 |
| 2 | MAXEFCOLS 最大效应列数 | 1 |
| 3 | DESIGNRANK 设计秩 | 4 |
| 4 | OPTPARM 优化中的参数数量 | 4 |

## [GlobalTest]
### 检验全局零假设: BETA=0

| Test | DF | ChiSq | ProbChiSq |
|---|---|---|---|
| 似然比 | 3 | 149251.090674 | 0.0 |

## [FitStatistics]
### 拟合统计量

| RowId | Description | Value |
|---|---|---|
| 0 | M2LL -2 对数似然 | 1.608090e+06 |
| 1 | AIC AIC（越小越好） | 1.608098e+06 |
| 2 | AICC AICC（越小越好） | 1.608098e+06 |
| 3 | SBC SBC（越小越好） | 1.608147e+06 |

## [ParameterEstimates]
### 参数估计

| Effect | Parameter | ParmName | DF | Estimate | StdErr | ChiSq | ProbChiSq |
|---|---|---|---|---|---|---|---|
| Intercept | Intercept | Intercept | 1 | 1.755274 | 0.057092 | 945.232627 | 1.442299e-207 |
| DemAge | DemAge | DemAge | 1 | -0.057438 | 0.000158 | 131358.158671 | 0.000000e+00 |
| purchase_3mon | purchase_3mon | purchase_3mon | 1 | -0.000002 | 0.000055 | 0.000866 | 9.765250e-01 |
| purchase_6mon | purchase_6mon | purchase_6mon | 1 | 0.000035 | 0.000039 | 0.990883 | 3.195267e-01 |

## [Timing]

## 任务计时

| RowId | SETUP | Task | Time | RelTime |
|---|---|---|---|---|
| 0 | SETUP | 设置和解析 | 0.017694 | 0.058605 |
| 1 | LEVELIZATION | 水平化 | 0.027966 | 0.092627 |
| 2 | INITIALIZATION | 模型初始化 | 0.000611 | 0.002024 |
| 3 | SSCP | SSCP 计算 | 0.017766 | 0.058843 |
| 4 | FITTING | 模型拟合 | 0.233353 | 0.772892 |
| 5 | CLEANUP | 清理 | 0.002567 | 0.008502 |
| 6 | TOTAL | 总计 | 0.301922 | 1.000000 |

在前面的示例中，我们构建了一个逻辑回归，以使用三个连续预测器 Age、最近 3 个月购买金额和最近 6 个月购买金额来预测购买有机食品的概率（Pr(TargetBuy = Bought)）。您也可以将分类预测器添加到逻辑回归中。它们必须同时在 inputs 参数和 nominals 参数中指定。

```
In [3]: organics.logistic(
    ...:     target = 'TargetBuy',
    ...:     inputs = ['DemAge', 'Purchase_3mon',
    ...:             'Purchase_6mon', 'DemGender',
    ...:             'DemHomeowner'],
    ...:     nominals = ['DemGender', 'DemHomeowner'],
    ...:     display = {'names': ['ParameterEstimates']})
    ...: )
```

NOTE: 收敛准则 (GCONV=1E-8) 已满足。

Out[3]:

## [ParameterEstimates]
### 参数估计

| Effect | Parameter | ParmName | DF | Estimate | StdErr | ChiSq | ProbChiSq |
|---|---|---|---|---|---|---|---|
| Intercept | Intercept | Intercept | 1 | 0.353349 | 0.059586 | 35.165819 | 3.027918e-09 |
| DemAge | DemAge | DemAge | 1 | -0.056478 | 0.000162 | 120824.157416 | 0.000000e+00 |
| purchase_3mon | purchase_3mon | purchase_3mon | 1 | 0.000009 | 0.000057 | 0.024229 | 8.763032e-01 |
| purchase_6mon | purchase_6mon | purchase_6mon | 1 | 0.000037 | 0.000040 | 0.819283 | 3.653900e-01 |
| DemGender | F | DemGender_F | 1 | 1.817158 | 0.007381 | 60608.910532 | 0.000000e+00 |
| DemGender | M | DemGender_M | 1 | 0.857905 | 0.008216 | 10904.528993 | 0.000000e+00 |
| DemGender | U | DemGender_U | 0 | 0.000000 | NaN | NaN | NaN |
| DemHomeowner | No | DemHomeowner_No | 1 | 0.000320 | 0.004226 | 0.005725 | 9.396871e-01 |
| DemHomeowner | Yes | DemHomeowner_Yes | 0 | 0.000000 | NaN | NaN | NaN |

在前面的示例中，我们还使用 display 选项仅选择参数估计输出表。对于每个分类预测器，逻辑动作会为预测器的不同水平构建虚拟指示器，并将其用作线性项。例如，如果一位消费者年龄为 30 岁，过去六个月和三个月分别购买了 1,200 美元和 500 美元的商品，是男性，且目前没有拥有房屋，那么购买有机食品的预测概率为 39.65%。

$t=0.3533 - 0.056 \times 30 + 0.000008864 \times 500 + 0.000003651 \times 1200 + 0.857905 + 0.000320$

$P_{event} = \frac{1}{1+e^{-t}} = 39.65\%$

下表总结了逻辑动作返回的输出表。

| Table Name | Description |
| :--- | :--- |
| NObs | 读取和使用的观测数量。默认情况下，缺失值被排除。 |
| ResponseProfile | 响应变量的频数分布。事件水平用星号 (*) 标记。 |
| ConvergenceStatus | 参数估计的收敛状态。 |
| Dimension | 模型的维度，包括效应数量和参数数量。 |
| GlobalTest | 一种用于衡量整体模型拟合优度的似然比检验。 |
| FitStatistics | 模型的拟合统计量，例如对数似然（乘以 -2）、AIC、AICC 和 BIC。 |
| ParameterEstimates | 逻辑回归参数的估计。 |
| Timing | GLM 动作调用的子任务计时。 |

在 Python 中，您可以先定义逻辑模型，然后逐步添加选项，这样在只需更改逻辑模型中的少数几个选项时，可以重用大量代码。前面的逻辑动作代码可以重写如下：

```
In [4]: all_preds = ['DemAge', 'Purchase_3mon',
'Purchase_9mon', 'DemGender',
'DemHomeowner']
all_cats = ['DemGender', 'DemHomeowner']
```

```
model1 = organics.Logistic()
model1.nominals = all_cats
model1.target = 'TargetBuy'
model1.inputs = all_preds
model1.display.names = ['ParameterEstimates']

model1()
```

在前面的示例中，首先，我们定义一个新的逻辑模型 model1，然后逐步添加类效应列表（model1.nominals）、响应变量（model1.target）和效应列表（model1.inputs）。逻辑动作默认使用 logit 链接函数，但您始终可以使用自己的事件选择将其替换。在以下示例中，我们重用前面示例中的 model1 定义，并将链接函数更改为 PROBIT：

```
In [5]: model1.link = 'PROBIT'
model1.display.names = ['ResponseProfile',
'ParameterEstimates']
model1()
```

NOTE: 收敛准则 (GCONV=1E-8) 已满足。

Out[5]:

## [ResponseProfile]
### 响应概况

| | OrderedValue | Outcome | TargetBuy | Freq | Modeled |
|---|---|---|---|---|---|
| 0 | 1 | 已购买 | 已购买 | 387600.0 | * |
| 1 | 2 | 否 | 否 | 1186740.0 | |

## [ParameterEstimates]
### 参数估计

| Effect | Parameter | ParmName | DF | Estimate | StdErr | ChiSq | ProbChiSq |
|---|---|---|---|---|---|---|---|
| Intercept | Intercept | Intercept | 1 | 0.447991 | 0.072359 | 38.330834 | 5.971168e-10 |
| DemAge | DemAge | DemAge | 1 | -0.056478 | 0.000162 | 120823.996353 | 0.000000e+00 |
| purchase_3mon | purchase_3mon | purchase_3mon | 1 | 0.000071 | 0.000049 | 2.074100 | 1.498183e-01 |
| purchase_9mon | purchase_9mon | purchase_9mon | 1 | -0.000026 | 0.000029 | 0.811013 | 3.678210e-01 |
| DemGender | F | DemGender_F | 1 | 1.817162 | 0.007381 | 60609.158117 | 0.000000e+00 |
| DemGender | M | DemGender_M | 1 | 0.857905 | 0.008216 | 10904.528278 | 0.000000e+00 |
| DemGender | U | DemGender_U | 0 | 0.000000 | NaN | NaN | NaN |
| DemHomeowner | No | DemHomeowner_No | 1 | 0.000318 | 0.004226 | 0.005669 | 9.399814e-01 |
| DemHomeowner | Yes | DemHomeowner_Yes | 0 | 0.000000 | NaN | NaN | NaN |

迄今为止我们构建的逻辑回归模型仅训练模型，而不实际使用模型进行预测（即估计 P(event)）。您必须为逻辑动作指定一个输出表，以便对输入表中的观测进行评分。默认情况下，casout 表仅包含预测值，但您可以使用 copyvars 选项将输入表中的某些列复制到 casout 表。您可以使用 copyvars='all' 将所有列复制到 casout 表。

```
In [6]: result1 = conn.CASTable('predicted', replace=True)
```

