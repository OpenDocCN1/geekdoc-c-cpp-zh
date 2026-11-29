
以下程序读取数据，并使用 PROC FREQ 请求一个双向频数表。TABLES 语句中的 PLOTS=FREQPLOT 选项会生成频数图。向 FREQPLOT 添加 TWOWAY=GROUPHORIZONTAL 选项会生成水平分组的条形，而不是垂直分组。FORMAT 过程创建格式，这些格式通过 FREQ 过程中的 FORMAT 语句应用于 BusType 和 OnTimeOrLate 变量。这为图形提供了更具描述性的标签。

```sas
DATA bus;
INFILE 'c:\MyRawData\Bus.dat';
INPUT BusType $ OnTimeOrLate $ @@;
RUN;
PROC FORMAT;
VALUE $type 'R'='Regular'
'E'='Express';
VALUE $late 'O'='On Time'
'L'='Late';
RUN;
PROC FREQ DATA = bus;
TABLES BusType * OnTimeOrLate / PLOTS=FREQPLOT (TWOWAY=GROUPHORIZONTAL);
FORMAT BusType $type. OnTimeOrLate $late.;
RUN;
```

这是图形。请注意，输出的表格部分（频数表）未显示。

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_283_0.png)

## 9.8 使用 PROC CORR 检查相关性

CORR 过程包含在 Base SAS 软件中，用于计算相关性。相关系数衡量两个变量之间线性关系的强度。如果两个变量完全无关，它们的相关性为 0。如果两个变量具有完全线性关系，它们的相关性为 1.0 或 -1.0。在现实生活中，相关性介于这些数值之间。PROC CORR 的基本语句非常简单：

```sas
PROC CORR;
```

这两个词告诉 SAS 计算所有可能的数值变量对之间的相关性。你可以添加 VAR 和 WITH 语句来指定变量：

```sas
VAR variable-list;
WITH variable-list;
```

在 VAR 语句中列出的变量出现在相关表的顶部，而在 WITH 语句中列出的变量出现在表的侧面。如果你使用 VAR 语句但没有 WITH 语句，则变量会同时出现在顶部和侧面。

默认情况下，PROC CORR 计算 Pearson 积矩相关系数。你可以向 PROC 语句添加选项以请求非参数相关系数。下面语句中的 SPEARMAN 选项告诉 SAS 计算 Spearman 等级相关，而不是 Pearson 相关：

```sas
PROC CORR SPEARMAN;
```

其他选项包括 HOEFFDING（用于 Hoeffding D 统计量）和 KENDALL（用于 Kendall tau-b 系数）。

**示例** 统计班上的每个学生记录了三个值：考试分数、考试前一周看电视的小时数，以及同一周锻炼的小时数。以下是原始数据：

```text
56 6 2   78 7 4   84 5 5   73 4 0   90 3 4
44 9 0   76 5 1   87 3 3   92 2 7   75 8 3
85 1 6   67 4 2   90 5 5   84 6 5   74 5 2
64 4 1   73 0 5   78 5 2   69 6 1   56 7 1
87 8 4   73 8 3   100 0 6  54 8 0   81 5 4
78 5 2   69 4 1   64 7 1   73 7 3   65 6 2
```

注意，每行包含五名学生的数据。以下程序从名为 Exercise.dat 的文件中读取原始数据，然后使用 PROC CORR 计算相关性：

```sas
DATA class;
   INFILE 'c:\MyRawData\Exercise.dat';
   INPUT Score Television Exercise @@;
RUN;

PROC CORR DATA = class;
   VAR Television Exercise;
   WITH Score;
   TITLE 'Correlations for Test Scores';
   TITLE2 'With Hours of Television and Exercise';
RUN;
```

以下是 PROC CORR 的报告：

**考试成绩的相关性**

**与看电视和锻炼小时数的相关性**

**CORR 过程**

|  |  |
|---|---|
| WITH 变量: | Score |
| VAR 变量: | Television Exercise |

**简单统计量**

| 变量 | N | 均值 | 标准差 | 总和 | 最小值 | 最大值 |
|---|---:|---:|---:|---:|---:|---:|
| Score | 30 | 74.63333 | 12.58484 | 2239 | 44.00000 | 100.00000 |
| Television | 30 | 5.10000 | 2.33932 | 153.00000 | 0 | 9.00000 |
| Exercise | 30 | 2.83333 | 1.94906 | 85.00000 | 0 | 7.00000 |

**❶ Pearson 相关系数，N = 30**
**❷ 在 H0: Rho=0 下 Prob > |r|**

|  | Television | Exercise |
|---|---:|---:|
| Score | ❶ -0.55390<br>❷ 0.0015 | ❶ 0.79733<br>❷ <.0001 |

该报告首先给出每个变量的描述性统计量，然后列出相关矩阵，其中包含：❶ 相关系数（在本例中为 Pearson），以及 ❷ 在假定总体相关性为零的情况下，每个相关系数获得更大绝对值的概率。

在这个例子中，看电视的小时数和锻炼的小时数都与考试分数相关，但锻炼呈正相关，而看电视呈负相关。这意味着看电视更多的学生往往分数较低，而花更多时间锻炼的学生往往分数较高。

## 9.9 使用 PROC CORR 创建统计图形

CORR 过程评估变量对之间线性关系的强度。表格输出给出相关系数和其他简单统计量，使用 ODS Graphics 还可以将关系可视化。默认情况下不会生成图形，因此你需要使用 PLOTS= 选项指定所需的图形。以下是带有 PLOTS 选项的 PROC CORR 的一般形式：

```sas
PROC CORR PLOTS = (plot-list);
   VAR variable-list;
   WITH variable-list;
RUN;
```

### 图形请求

CORR 过程可以生成两种类型的图形：

- `SCATTER` 为变量对创建散点图。预测椭圆或置信椭圆会叠加在图上。
- `MATRIX` 为所有变量创建散点图矩阵。

### 图形选项

默认情况下，散点图包含新观测值的预测椭圆。如果你想要均值的置信椭圆，则在散点图上指定 ELLIPSE=CONFIDENCE 选项：

```sas
PROC CORR PLOTS = SCATTER(ELLIPSE = CONFIDENCE);
```

如果你不希望散点图上出现任何椭圆，则使用 ELLIPSE=NONE 选项。

如果没有 WITH 语句，则矩阵图将显示对称图形，所有变量组合会出现两次。默认情况下，矩阵中的对角线单元格为空。如果你对矩阵图使用 HISTOGRAM 选项，则将为每个变量生成直方图，并沿对角线显示。

```sas
PROC CORR PLOTS = MATRIX(HISTOGRAM);
```

**示例** 以下是上一节中关于统计班学生的数据。对于每个学生，我们有考试分数、考试前一周看电视的小时数，以及同一周锻炼的小时数。每行包含五名学生的数据。

```text
56 6 2 78 7 4 84 5 5 73 4 0 90 3 4
44 9 0 76 5 1 87 3 3 92 2 7 75 8 3
85 1 6 67 4 2 90 5 5 84 6 5 74 5 2
64 4 1 73 0 5 78 5 2 69 6 1 56 7 1
87 8 4 73 8 3 100 0 6 54 8 0 81 5 4
78 5 2 69 4 1 64 7 1 73 7 3 65 6 2
```

以下程序读取数据，并使用上一节中所示的相同 PROC CORR 语句，只是同时请求散点图和矩阵图：

```sas
DATA class;
   INFILE 'c:\MyRawData\Exercise.dat';
   INPUT Score Television Exercise @@;
RUN;
PROC CORR DATA = class PLOTS = (SCATTER MATRIX);
   VAR Television Exercise;
   WITH Score;
   TITLE 'Correlations for Test Scores';
   TITLE2 'With Hours of Television and Exercise';
RUN;
```

该程序生成三个图形：Score 对 Television 的散点图、Score 对 Exercise 的散点图（未显示），以及散点图矩阵。

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_287_0.png)

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_287_1.png)

## 9.10 使用 PROC REG 进行简单回归分析

REG 过程通过最小二乘法拟合线性回归模型，是执行回归分析的众多 SAS 过程之一。PROC REG 是 SAS/STAT 的一部分，SAS/STAT 需要从 Base SAS 软件单独授权。我们将展示一个简单回归分析的示例，使用连续数值变量且仅有一个回归变量。但是，PROC REG 能够使用多种模型选择方法（包括逐步回归、向前选择和向后剔除）分析具有多个回归变量的模型。SAS/STAT 中的其他过程将执行非线性和逻辑回归。在 SAS/ETS 中，你会找到用于时间序列分析的过程。如果你不确定需要哪种类型的分析，或者不熟悉基本统计原理，我们建议你向受过训练的统计学家寻求建议，或参考一本优秀的统计教材。

REG 过程只有两个必需语句。它必须以 PROC REG 语句开始，并具有指定分析模型的 MODEL 语句。以下显示了 REG 过程的一般形式：

```sas
PROC REG;
   MODEL dependent = independent;
```

在 MODEL 语句中，因变量列在等号左侧，自变量（或回归变量）列在右侧。

**示例** 在你小邻居的 T 球比赛中（球员从球座顶部击球，而不是由投手投球），他对你说：“从他们的身高就能看出他们能把球打多远。”为了给他上一堂小小的统计实践课，你决定检验他的假设。你收集了 30 名球员的数据，以英寸为单位测量他们的身高，并以英尺为单位记录三次击球中最远的一次。以下是数据。注意，一行中列出了多名球员的数据：

```text
50 110  49 135  48 129  53 150  48 124  50 143  51 126  45 107
53 146  50 154  47 136  52 144  47 124  50 133  50 128  50 118
48 135  47 129  45 126  48 118  45 121  53 142  46 122  47 119
51 134  49 130  46 132  51 144  50 132  50 131
```

以下程序读取数据并执行回归分析。在 MODEL 语句中，Distance 是因变量，Height 是自变量。

```sas
DATA hits;
   INFILE 'c:\MyRawData\Baseball.dat';
   INPUT Height Distance @@;
RUN;
* Perform regression analysis;
PROC REG DATA = hits;
   MODEL Distance = Height;
   TITLE 'Results of Regression Analysis';
RUN;
```

REG 过程默认生成表格结果和若干图形。这里仅显示表格结果；显示图形结果的示例见下一节。表格输出的第一部分是方差分析部分，它提供有关模型拟合数据效果的信息：
