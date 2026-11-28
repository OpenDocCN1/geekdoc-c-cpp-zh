

我们可以通过使用 PROC LIFETEST 为三种事件类型中的每一种估计 log-log 生存函数，来对该假设进行图形检验。如果风险是成比例的，log-log 生存函数应该严格平行。我们可以先为每种事件类型创建单独的数据集，其中变量 EVENT 等于 1（如果发生了该事件）或 0（否则），从而获得这些函数的图形。然后，我们将三个数据集合并为一个名为 COMBINE 的单一数据集。最后，我们运行 PROC LIFETEST，按变量 TYPE 分层（该变量区分三个数据集），并使用 PLOTS=LLS 选项请求 log-log 生存函数。代码如下：

```
DATA const;
SET leaders;
event=(lost=1);
type=1;
DATA nat;
SET leaders;
event=(lost=2);
type=2;
DATA noncon;
SET leaders;
event=(lost=3);
type=3;
DATA combine;
SET const nat noncon;
PROC LIFETEST DATA=COMBINE PLOTS=LLS;
TIME years*event(0);
STRATA type;
RUN;
```

### 输出 6.1 三种退出类型的 log-log 生存图，LEADERS 数据集

![](img/8a13a9492d23e0b10e2b3941379c32d0_218_0.png)

输出 6.1 显示了三种事件类型的 log-log 生存曲线。宪政退出和非宪政退出的曲线几乎无法区分。不出所料，自然死亡的曲线远低于另外两条曲线。此外，自然死亡曲线在后期年份趋向于与另外两条曲线靠近，这反对比例性假设。

我们还可以使用第 3 章中描述的 PROC LIFETEST 的核平滑选项来检查平滑风险图：

```
ODS GRAPHICS ON;
PROC LIFETEST DATA=combine PLOTS=H(BW=10);
TIME years*event(0);
STRATA type;
RUN;
ODS GRAPHICS OFF;
```

在输出 6.2 中，我们看到宪政退出和非宪政退出的平滑风险函数非常相似，除了第 15 年之后。此年后宪政退出风险的急剧增加或许可以忽略不计，因为在较晚的时间点上标准误差也会变大。另一方面，这可能表明许多政府对领导人在权力上的年限有宪法限制。正如所料，自然死亡的风险要低得多，但随时间逐渐增加（除了最后阶段，同样，估计值不太可靠）。

### 输出 6.2 三种退出类型的平滑风险函数

![](img/8a13a9492d23e0b10e2b3941379c32d0_219_0.png)

Cox 和 Oakes (1984) 在方程 (6.6) 中提出了比例风险假设的参数检验。考虑模型

```
log h_j(t) = \alpha_0(t) + \alpha_j + \beta_j t, \quad j = 1, 2, ... (6.7)
```

如果对所有 j 都有 \beta_j = \beta，则比例风险假设成立。否则，该模型表明任何两种事件类型的 log-风险随时间线性分化。Cox 和 Oakes 表明，如果有两种事件类型，方程 (6.7) 隐含了事件类型的二元逻辑回归模型，以事件时间作为自变量。在比例风险假设下，时间的系数将为 0。

对于两种以上的事件类型，方程 (6.7) 隐含了事件类型的 *多元* logit 模型。使用 PROC LOGISTIC 估计该模型的方法如下：

```
PROC LOGISTIC DATA=leaders;
WHERE lost NE 0;
MODEL lost=years / LINK=GLOGIT;
RUN;
```

请注意，在观察终止时仍在进行的领导任期（LOST=0）被排除在分析之外。LINK=GLOGIT 选项指定无序多元 logit 模型（而不是默认的累积 logit 模型）。输出 6.3 显示了输出的选定部分。

### 输出 6.3 使用 PROC LOGISTIC 进行比例性检验

### 类型 3 效应分析

| 效应 | DF | Chi-Square | Pr > ChiSq |
| :--- | :--- | :--- | :--- |
| years | 2 | 17.8915 | 0.0001 |

### 最大似然估计分析

| 参数 | Lost | DF | 估计值 | 标准误 | Wald Chi-Square | Pr > ChiSq |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Intercept | 1 | 1 | 0.0134 | 0.1432 | 0.0088 | 0.9253 |
| Intercept | 2 | 1 | -2.5393 | 0.3141 | 65.3689 | <.0001 |
| years | 1 | 1 | -0.00391 | 0.0267 | 0.0215 | 0.8834 |
| years | 2 | 1 | 0.1394 | 0.0359 | 15.0990 | 0.0001 |

首先看 TYPE 3 表，我们看到 YEARS 的效应高度显著，表明拒绝比例性假设。输出下半部分的系数告诉我们哪些风险函数是成比例的，哪些不是。YEARS 的第一个系数是类型 1（宪政退出）与类型 3（非宪政退出）之间对比的 β 系数。卡方统计量极小，表明无法拒绝这两种风险类型的比例性。此外，系数也接近 0，这表明这两种事件类型的风险函数几乎相同。另一方面，第二个 YEARS 系数高度显著。该系数是类型 2 风险（自然死亡）与类型 3 风险（非宪政退出）之间的对比。其值告诉我们，自然死亡的风险随时间增加的速度远快于非宪政退出的风险；具体来说，它们的比率每年增加约 15%（计算为 100(exp(0.1394)-1))。

## 通过 COX 模型分析协变量效应

我们刚刚看到证据表明，自然死亡的风险低于其他两种退出类型，但随时间增加得更快。另一方面，宪政退出和非宪政退出的风险函数几乎无法区分。我们现在通过为每种类型拟合 Cox 模型，来检查协变量的效应在不同事件类型之间是否相同或不同。为此的 SAS 程序如下：

```
PROC PHREG DATA=leaders;
MODEL years*lost(0)=manner start military age conflict
loginc growth pop land literacy;
STRATA region;
PROC PHREG DATA=leaders;
MODEL years*lost(0,1,2)=manner start military age conflict
loginc growth pop land literacy;
STRATA region;
PROC PHREG DATA=leaders;
MODEL years*lost(0,1,3)=manner start military age conflict
loginc growth pop land literacy;
STRATA region;
PROC PHREG DATA=leaders;
MODEL years*lost(0,2,3)=manner start military age conflict
loginc growth pop land literacy;
STRATA REGION;
RUN;
```

第一个模型将所有事件类型视为相同。我包含该模型是为了比较，也为了我们稍后将要查看的一些假设检验。第二个模型通过将类型 1 和 2 视为删失来关注类型 3。接下来是针对类型 2 的模型，将类型 1 和 3 视为删失，以及针对类型 1 的模型，将类型 2 和 3 视为删失。请注意，我已按地区分层。或者，我可以创建三个虚拟变量来表示四个地区，并将它们纳入模型。然而，分层限制较少，因为它允许地区与时间之间的交互作用，如第 5 章所示。

在输出 6.4 中，我们看到当不对不同类型的退出进行区分时会发生什么。按常规标准，有四个变量具有统计显著性。最强的效应是入职年龄，年龄每增加一岁，离职风险增加 2%。此外，回顾第 5 章，如果入职年龄是 Cox 模型中的协变量，其系数实际上可以解释为年龄作为时间依赖协变量的效应。我们还看到

- 通过非宪政手段上台的领导人（MANNER=1）离职风险高出 44%
- 人均 GNP 更高（LOGINC）的国家的领导人离职风险较低
- 自 1960 年以来，离职风险每年下降约 1.6%（START）

GNP 的对数的系数（-0.1710）需要稍作解释。如果回归模型中的风险和协变量都取对数，则可以将系数（无需转换）解释为协变量（按其原始度量）每增加 1% 时风险的百分比变化。因此，我们得出结论：人均 GNP 每增加 1%，离职风险下降 0.17%。

### 输出 6.4 任何方式退出的 PROC PHREG 分析

检验全局零假设：BETA=0

| 检验 | Chi-Square | DF | Pr > ChiSq |
| :--- | :--- | :--- | :--- |
| 似然比 | 29.9069 | 10 | 0.0009 |
| Score | 29.5835 | 10 | 0.0010 |
| Wald | 29.3945 | 10 | 0.0011 |

最大似然估计分析

| 参数 | DF | 参数估计值 | 标准误 | Chi-Square | Pr > ChiSq | 风险比 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| manner | 1 | 0.36403 | 0.15412 | 5.5787 | 0.0182 | 1.439 |
| start | 1 | -0.01591 | 0.00815 | 3.8129 | 0.0509 | 0.984 |
| military | 1 | -0.22510 | 0.16251 | 1.9186 | 0.1660 | 0.798 |
| age | 1 | 0.02016 | 0.00555 | 13.1731 | 0.0003 | 1.020 |
| conflict | 1 | 0.12052 | 0.13175 | 0.8368 | 0.3603 | 1.128 |

