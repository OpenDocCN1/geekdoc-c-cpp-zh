

### 7.4 摘要

第7章展示了多重插补在两个案例研究中的应用。在第一个案例研究中，我们将完整病例分析的设计调整后的逻辑回归结果与同一数据集（使用多重插补处理的HRS 2006数据集）的设计调整后的逻辑回归结果进行比较。该比较调查了对缺失数据不采取任何措施与在复杂样本设计数据集中使用多重插补来处理缺失数据问题之间的影响。

第二个案例研究介绍了缺失数据的多重插补以及随后对癫痫纵向观察和临床试验中治疗影响的分析。我们介绍这些案例研究，为日常工作中处理类似复杂缺失数据问题的分析人员提供实用指导。

## 第8章：为PROC MIANALYZE准备数据集

- 8.1 为在PROC MIANALYZE中使用而准备数据集
- 8.2 大联盟棒球运动员薪水的插补
- 8.3.1 为在PROC MIANALYZE中使用而准备的PROC GLM输出数据集
- 8.3.2 为在PROC MIANALYZE中使用而准备的PROC MIXED输出数据集
- 8.4 NCS-R数据的插补
- 8.5 为在PROC MIANALYZE中使用而准备的PROC SURVEYPHREG输出数据集
- 8.6 摘要

### 8.1 为在PROC MIANALYZE中使用而准备数据集

第8章介绍了基于MLB棒球运动员薪水数据集的两个分析以及基于国家共病调查-复制（NCS-R）数据集的第三个分析。本章的重点是演示MI步骤2输出数据集的准备，以便随后输入到PROC MIANALYZE的“合并”步骤（步骤3）。

PROC MIANALYZE可用于对各种SAS标准和SURVEY过程进行多重插补估计和推断。但是，根据标准或SURVEY过程产生的输出类型，为随后输入到PROC MIANALYZE而准备输出数据集的方法可能有所不同。本章中的案例研究将重点介绍多种常用SAS分析过程输出数据集的特殊准备工作。

可以读入PROC MIANALYZE的数据集类型在过程文档的“输入数据集”部分中有详细说明。作为回顾，以下文本重复了SAS/STAT MIANALYZE文档中关于单变量和多变量推断的输入数据集类型的选定信息。

您可以根据请求的推断类型指定输入数据集。对于单变量推断，可以使用以下选项之一：

- DATA= 数据集
- DATA=EST、COV或CORR数据集
- PARMS= 数据集

对于多变量推断（包括对参数的线性假设检验），可以使用以下选项组合之一：

- DATA=EST、COV或CORR数据集
- PARMS= 和 COVB= 数据集
- PARMS=、COVB= 和 PARMINFO= 数据集
- PARMS= 和 XPXI= 数据集

对于基于置信区间或Student t检验的单变量推断（参见第2.5.2节），输入到PROC MIANALYZE所需的统计量是参数估计值，以及显式或推导的标准误差，即标准误差（显式）或可以从中推导标准误差的协方差矩阵。对于涉及多参数假设Wald F检验的多变量推断（参见第2.6节），需要参数估计值和参数估计值的协方差矩阵来生成线性假设检验。表8.1中概述的数据集组合展示了如何组织这些信息。

### 8.2 大联盟棒球运动员薪水的插补

对于在第8.3.1节和第8.3.2节中介绍的两个回归示例，我们使用在第5章中最初介绍的MLB薪水数据集。对于这两个示例，只有球员薪水（SALARY）需要插补。

在这些示例中，我们使用以下变量：

- BATTING_AVERAGE：打击率，连续且完全观察
- ON_BASE_PERCENTAGE：上垒率，连续且完全观察
- HOMERUNS：本垒打数，连续且完全观察
- RUNS_BATTED_IN：打点数，连续且完全观察
- WALKS：保送数，连续且完全观察
- STRIKE_OUTS：三振数，连续且完全观察
- STOLEN_BASES：盗垒数，连续且完全观察
- ERRORS：失误数，连续且完全观察
- ARBITRATION：球员是否处于仲裁过程的指示器，二进制（0=否，1=是）且完全观察
- IMPUTE_SALARY：薪水插补值的指示器，在数据步骤中创建的二进制变量
- SALARY：1992年薪水（千美元），连续且存在一些缺失数据

第一步是使用默认MCMC方法和SEED、ROUND、MIN及MAX选项对SALARY变量的缺失数据进行插补，并将输出数据集保存到outc8ex1。接下来，创建一个名为ERRORS_CAT的分类变量，其值为1=9+失误和2=0-8失误（1992年）。此新数据集存储为outc8ex1_1，并将在第8.3.1节和第8.3.2节中使用。

```
proc mi data=c8_ex1 out=outc8ex1 seed=2012 nimpute=5
round=.01
min= 109
max= 6100;
var Batting_average On_base_percentage HomeRuns
Runs_batted_in Walks Strike_Outs Stolen_bases Errors
arbitration;
run;

data outc8ex1_1;
set outc8ex1;
if errors >= 0 and errors <=8 then errors_cat=2;
else if 9 <= errors then errors_cat=1;
run;
```

### 8.3.1 为在PROC MIANALYZE中使用而准备的PROC GLM输出数据集

示例8.3.1输入由PROC MI生成的outc8ex1_1数据集，并使用PROC GLM执行线性回归分析。该分析估计球员薪水（SALARY）对上垒率（ON_BASE_PERCENTAGE）、本垒打数（HOMERUNS）、失误数（ERRORS_CAT）以及球员是否参与仲裁（ARBITRATION）的线性回归。ERRORS_CAT在CLASS语句中声明为分类变量。请注意，必须在PROC GLM的MODEL语句中包含SOLUTIONS选项，以获得基于参考类别方法的ERRORS_CAT变量固定效应回归参数估计值，该变量在CLASS语句中使用。默认情况下，当PROC GLM输出参数估计值时，最高编号类别ERRORS_CAT=2将作为参考类别。

ODS OUTPUT语句创建一个名为glmest的参数估计数据集。此数据集包含回归参数估计值和标准误差，这些是PROC MIANALYZE在MI“合并步骤”（即本书中提到的步骤3）中所需的必要输入。

```
proc glm data=outc8ex1_1;
class errors_cat;
model salary = on_base_percentage homeruns errors_cat
arbitration /solution;
ods output parameterestimates=glmest;
by _imputation_ ;
run;
proc print data=glmest;
run;
```

### 输出8.1：“glmest”数据集的部分打印输出（M=5中的插补重复1和2）

| Obs | _Imputation_ | 因变量 | 参数 | 估计值 | 偏差 | 标准误 | t值 | 概率 |
|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 薪水 | 截距 | -858.368390 | 1 | 359.447219 | -2.39 | 0.0175 |
| 2 | 1 | 薪水 | 上垒率 | 4695.492116 | 0 | 1139.509632 | 4.12 | <.0001 |
| 3 | 1 | 薪水 | 本垒打 | 74.812057 | 0 | 5.777662 | 12.95 | <.0001 |
| 4 | 1 | 薪水 | 失误类别 1 | -48.796042 | 1 | 113.552840 | -0.43 | 0.6677 |
| 5 | 1 | 薪水 | 失误类别 2 | 0.000000 | 1 | . | . | . |
| 6 | 1 | 薪水 | 仲裁 | 492.279183 | 0 | 302.237807 | 1.63 | 0.1043 |
| 7 | 2 | 薪水 | 截距 | -859.625521 | 1 | 365.713107 | -2.62 | 0.0091 |
| 8 | 2 | 薪水 | 上垒率 | 4972.315755 | 0 | 1159.373579 | 4.20 | <.0001 |
| 9 | 2 | 薪水 | 本垒打 | 77.184899 | 0 | 5.878378 | 13.13 | <.0001 |
| 10 | 2 | 薪水 | 失误类别 1 | -15.609539 | 1 | 115.532296 | -0.14 | 0.8922 |
| 11 | 2 | 薪水 | 失误类别 2 | 0.000000 | 1 | . | . | . |
| 12 | 2 | 薪水 | 仲裁 | 487.766396 | 0 | 307.508217 | 1.59 | 0.1136 |

输出8.1详细说明了M=5插补重复数据集中前两个的回归输出结构和内容。变量PARAMETER包含截距项和线性回归模型中每个自变量的标签。请注意，ERRORS_CAT变量在回归模型的GLM输出中由2个指示变量表示。类别2是建模此分类预测器效应的参考类别，因此其估计值为0.0，标准误差和相应的Student t统计量为缺失值。

变量PARAMETER的值由根预测器名称ERRORS_CAT、空格和指示变量编号（1或2）组成。因为“errors_cat 1”和“errors_cat 2”是

