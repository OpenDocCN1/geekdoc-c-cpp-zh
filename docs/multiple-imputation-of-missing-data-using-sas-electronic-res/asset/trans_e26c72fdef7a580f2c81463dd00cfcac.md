

在这个框架中，被调查个体（例如，NHANES 舒张压测量值）的 $y$ 值（或 $y$ 的函数）对具有实质性意义的协变量（$x$）的固定效应、个体所属设计分层的固定效应（$\gamma_{str}$）以及嵌套于分层之内的 PSU 聚类的随机效应（$u_{cl(str)}$）进行回归。观测单位（索引为“$i$”）嵌套于聚类（$cl$）和分层（$str$）之中：

```
$y_i = \beta x_i + \gamma_{str,i} + u_{cl(str)i} + \epsilon_{i(str,cl)}$
```

从理论上讲，层次贝叶斯方法是在该混合效应回归模型下对 $y$ 的缺失值进行多重插补的一种灵活方法选择。对这些方法的研究仍在进行中（Gelman et al. 1995; van Buuren, 2011），但迄今为止，实证研究和模拟研究尚未为我们提供关于如何在一般实践中应用该方法的明确指导，PROC MI 也无法实现这种用于复杂样本调查数据多重插补的高度复杂的方法。

遵循 Reiter, Raghunathan, and Kinney (2006)、Schenker et al. (2006) 和 Rubin (1996)，本文所有调查数据示例中将采用的做法是在插补模型中将复杂样本设计的分层、聚类和权重作为固定效应纳入。不幸的是，对于具有多分层且每个分层包含两个或更多聚类的复杂样本设计，采用带有分层虚拟变量以及分层与聚类虚拟变量交互项的完整“固定效应”规范（以反映聚类在分层内的嵌套关系）可能需要估计过多参数，导致模型拟合不稳定或收敛失败。该方法可能适用于仅有 H=15 个一级分层的 NHANES。然而，当将针对复杂样本设计特征的完全指定固定效应模型应用于基于国家共病调查-复制（NCS-R，H=42 个一级分层）或健康与退休调查（HRS，H=56）的 MI 示例时，模型拟合更有可能变得不稳定或失败。

从实证角度看，以下简化模型（仅包含权重的固定效应以及分层 × 聚类交互项）表现良好，通常能避免在估计设计参数的完整固定效应模型时有时会遇到的不稳定性问题：

```
y_i = \beta x_i + \delta w_i + \gamma_{\text{strata x cluster,i}} + \epsilon_i
where :
W_i = the survey analysis weight for case i = 1,..., n;
\gamma_{\text{strata x cluster,i}} = fixed effect corresponding to the stratum / cluster to which the case belongs.
```

上述表达式代表了我们将在本文中用于所有基于复杂样本数据的 PROC MI 示例的设计变量虚拟变量编码的一般形式。将此方法用于在 SAS MI 过程中纳入复杂设计的实现非常直接。我们将在此使用 NHANES 2009–2010 数据集进行说明。

在本示例中，我们的分析目标是基于 2009–2010 年 NHANES 家庭访谈样本中受访者的数据，估计美国所有年龄段男性和女性的家庭收入与贫困线比率（INDFMPIR）的均值。插补模型中包含的其他 NHANES 协变量为：性别（RIAGENDR）、年龄（RIDAGEYR）以及种族/族裔（RIDRETH1）。我们首先根据前文关于在插补模型中纳入设计变量和分析权重的建议，概述并执行分析步骤。然后我们对 MI 分析进行两次复制：一次是在指定插补模型时忽略设计变量和权重，另一次是在插补模型中包含分层和聚类，但使用 PROC MI 中的 FREQ 语句将权重纳入用于推导预测分布中回归和判别分类参数的估计公式中。本示例通过比较这三种处理设计变量的方法的结果，展示了最终结果对插补过程中设计变量处理方式的示例特异性敏感性。

我们通过创建一个新的分类变量来开始对 NHANES 数据的 MI 分析，该变量是公共用户数据集中提供的 NHANES 一级分层和聚类代码的组合。下面的语句是较大数据步骤的一部分，但展示了如何轻松创建组合变量：

```
descode=sdmvstra*10 + sdmvpsu;
```

我们说明了一种方法：将两位分层代码（SDMVSTRA）和一位 PSU 或聚类代码（SDMVPSU）连接起来，创建一个新变量（DESCODE），该变量对每个分层和 PSU 代码组合具有一个分类级别。（任何可比的程序都可以，只要它为每个分层和聚类组合生成唯一类别。）只要复杂设计变量上没有缺失数据，此方法效果良好。如果在这些关键变量中的任何一个或调查权重上发现缺失数据，在进行多重插补之前**必须**解决此问题。

在本示例中，采用 PROC MI 的单调回归方法对家庭收入与贫困比率变量 INDFMPIR 的缺失值进行插补。除了其他分类预测变量外，构建的 DESCODE 在 CLASS 语句中声明，以确保 SAS 会为每个分层和聚类组合生成所需的虚拟变量。DESCODE 变量和连续的 NHANES 访谈权重变量（WTINT2YR）包含在 PROC MI VAR 语句中，以确保它们将被用作收入与贫困比率缺失值回归插补中的预测变量。

与往常一样，我们首先使用带有 NIMPUTE=0 选项和 VAR 语句的 PROC MI 检查所选变量的缺失数据模式。

```
proc mi data=c4_ex1 nimpute=0;
var riagendr ridreth1 ridageyr descode wtint2yr
indfmpir;
run;
```

输出 4.1：NHANES 2009–2010 子集的缺失数据模式

| 组 | RIAGENDR | RIDRETH1 | RIDAGEYR | descode | WTINT2YR | INDFMPIR | 频数 | 百分比 | RIAGENDR | RIDRETH1 | RIDAGEYR | descode | WTINT2YR | INDFMPIR |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | X | X | X | X | X | X | 9641 | 90.55 | 1.951020 | 2.773823 | 32.324614 | 815.404675 | 22677 | 2.228267 |
| 2 | X | X | X | X | X | . | 996 | 9.45 | 1.522916 | 2.499588 | 32.245840 | 822.371464 | 24223 | . |

由于缺失数据模式显示（输出 4.1）显示出单调缺失数据结构，因此使用带有单调回归方法的 PROC MI 对 INDFMPIR 变量的缺失数据进行插补。插补模型中包括性别、种族/族裔、年龄、组合设计变量以及两年访谈权重。

```
proc mi data=c4_ex1 nimpute=5 seed=41
out=nhanes0910_fullcomplex_reg;
class riagendr ridreth1 ridageyr descode;
monotone regression (indfmpir);
var riagendr ridreth1 ridageyr descode wtint2yr
indfmpir;
run;
```

五次（NIMPUTE=5）重复的插补 NHANES 数据集被写入工作输出文件 nhanes0910_fullcomplex_reg。

### 4.4 在 MI 分析和推断步骤中纳入复杂样本设计

复杂样本数据对确保 MI 分析步骤中生成的估计值及其相关推断具有稳健性并能正确反映分层、聚类和加权的影响提出了两项特殊要求。这两项要求是：1) 应使用适当的 SAS SURVEY 过程为每个 m=1,...,M 重复插补数据集生成所需的估计值和标准误；2) 必须在 PROC MIANALYZE 中使用 EDF 选项，以确保正确确定用于构建感兴趣总体统计量的 MI 置信区间的完整数据自由度。

我们演示使用 SURVEYMEANS 过程为比率生成性别特异的均值和标准误：

