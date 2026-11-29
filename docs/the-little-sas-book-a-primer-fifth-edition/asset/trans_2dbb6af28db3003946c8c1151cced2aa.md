

## 9.5 使用 PROC TTEST 创建统计图

TTEST 过程使用 ODS Graphics 生成若干图形，帮助你将数据可视化，包括直方图、箱图和 Q-Q 图。许多图形默认生成，但你可以使用 PROC TTEST 语句中的 PLOTS 选项来控制创建哪些图形。以下是带绘图选项的 PROC TTEST 语句的一般形式：

```sas
PROC TTEST PLOTS = (plot-request-list);
```

**绘图请求** 你可以使用的图形取决于你所请求的比较类型。以下是你可以为单样本、双样本和配对 *t* 检验请求的图形：

- ALL — 请求所有适用的图形。
- BOXPLOT — 创建箱图。
- HISTOGRAM — 创建叠加了正态曲线和核密度曲线的直方图。
- INTERVALPLOT — 创建均值的置信区间图。
- NONE — 抑制所有图形。
- QQPLOT — 创建正态分位数-分位数（Q-Q）图。
- SUMMARYPLOT — 创建一个同时包含直方图和箱图的图形。

以下图形也可用于配对 *t* 检验：

- AGREEMENTPLOT — 创建一致性图。
- PROFILESPLOT — 创建轮廓图。

**排除自动生成的图形** 默认情况下，QQPLOT 和 SUMMARYPLOT 图形会为单样本、双样本和配对 *t* 检验自动生成。对于配对 *t* 检验，AGREEMENTPLOT 和 PROFILESPLOT 也会默认生成。如果你在 plot-list 中选择了特定的图形，默认图形仍会被创建，除非你添加 ONLY 全局选项：

```sas
PROC TTEST PLOTS(ONLY) = (plot-request-list);
```

**示例** 以下数据给出了女子 50 米自由泳半决赛和决赛的完成时间。每位游泳运动员的姓名首字母后面依次是决赛时间和半决赛时间（以秒为单位）。每行数据包含四位游泳运动员的时间。

```text
RK 24.05 24.07 AH 24.28 24.45 MV 24.39 24.50 BS 24.46 24.57
FH 24.47 24.63 TA 24.61 24.71 JH 24.62 24.68 AV 24.69 24.64
```

以下程序读取原始数据，使用配对 *t* 检验来检验半决赛时间与决赛时间之间的均值差异，并且只请求 Summary 图和 QQ 图。

```sas
DATA Swim;
   INFILE 'c:\MyRawData\Olympic50mSwim.dat';
   INPUT Swimmer $ FinalTime SemiFinalTime @@;
RUN;
PROC TTEST DATA=Swim PLOTS(ONLY) = (SUMMARYPLOT QQPLOT);
   TITLE '50m Freestyle Semifinal vs. Final Results';
   PAIRED SemiFinalTime * FinalTime;
RUN;
```

以下是 Q-Q 图和 Summary 图的结果。配对 *t* 检验的表格结果已在前一节中给出。

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_279_0.png)

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_279_1.png)

## 9.6 使用 PROC FREQ 检验分类数据

PROC FREQ 是 Base SAS 软件的一部分，可为分类数据生成许多统计量。其中最著名的是卡方。PROC FREQ 最常见的用途之一是检验两个变量之间不存在关联的假设。另一个用途是计算关联度量，它表明变量之间关系的强度。PROC FREQ 的基本形式为

```sas
PROC FREQ;
TABLES variable-combination / options;
```

**选项** 以下是可用的一些统计选项：

- **AGREE** 请求分类一致性的检验和度量，包括 McNemar 检验、Bowker 检验、Cochran Q 检验和 kappa 统计量。
- **CHISQ** 请求独立性卡方检验和关联度量。
- **CL** 请求关联度量的置信限。
- **CMH** 请求 Cochran-Mantel-Haenszel 统计量，通常用于分层双向表。
- **EXACT** 请求大于 2x2 的表的 Fisher 精确检验。
- **MEASURES** 请求关联度量，包括 Pearson 和 Spearman 相关系数、gamma、Kendall tau-b、Stuart tau-c、Somer's D、lambda、优势比、风险比和置信区间。
- **RELRISK** 请求 2x2 表的相对风险度量。
- **TREND** 请求 Cochran-Armitage 趋势检验。

**示例** 有一天，你那位乘公交车上班的邻居抱怨说，常规公交车通常晚点。他说快速公交车通常很准时。你意识到这是分类数据，于是决定检验公交车类型与是否准时到达之间是否真的存在关系。你收集了公交车类型（E 表示快速车，R 表示常规车）和准时情况（L 表示晚点，O 表示准时）的数据。每行数据包含若干个观测。

```text
E O E L E L R O E O R O E O R L O R L R O E O R L O E O R L R O E O L
E O R L E L E O R L E O R L O R L O E O E O E O L
E O E O R L R L R O L E O R L O E O E O E O L
```

以下程序读取原始数据，并运行带 CHISQ 选项的 PROC FREQ：

```sas
DATA bus;
  INFILE 'c:\MyRawData\Bus.dat';
  INPUT BusType $  OnTimeOrLate $ @@;
RUN;
PROC FREQ DATA = bus;
  TABLES BusType * OnTimeOrLate / CHISQ;
  TITLE;
RUN;
```

结果显示，常规公交车晚点的比例为 61.90%，而快速公交车晚点的比例仅为 24.14%。假设公交车类型和到达时间是相互独立的，那么仅凭随机性得到这么大或更大的卡方值的概率为 0.0071。因此，数据确实支持公交车类型与到达时间之间存在关联这一观点。Fisher 精确检验给出了相同的结论，其 p 值为 0.0097。

The FREQ Procedure

Table of BusType by OnTimeOrLate

| BusType | OnTimeOrLate |  |  |  |
|---|---|---|---|---|
|  | L | O | Total |  |
| Frequency<br>Percent<br>Row Pct<br>Col Pct |  |  |  |  |
| E |  | 7<br>14.00<br>24.14<br>35.00 | 22<br>44.00<br>75.86<br>73.33 | 29<br>58.00 |
| R |  | 13<br>26.00<br>61.90<br>65.00 | 8<br>16.00<br>38.10<br>26.67 | 21<br>42.00 |
| Total |  | 20<br>40.00 | 30<br>60.00 | 50<br>100.00 |

Statistics for Table of BusType by OnTimeOrLate

| Statistic | DF | Value | Prob |
|---|---|---|---|
| Chi-Square | 1 | 7.2386 | 0.0071 |
| Likelihood Ratio Chi-Square | 1 | 7.3364 | 0.0068 |
| Continuity Adj. Chi-Square | 1 | 5.7505 | 0.0165 |
| Mantel-Haenszel Chi-Square | 1 | 7.0939 | 0.0077 |
| Phi Coefficient |  | -0.3805 |  |
| Contingency Coefficient |  | 0.3556 |  |
| Cramer's V |  | -0.3805 |  |

Fisher's Exact Test

|  |  |
|---|---|
| Cell (1,1) Frequency (F) | 7 |
| Left-sided Pr <= F | 0.0081 |
| Right-sided Pr >= F | 0.9987 |
| Table Probability (P) | 0.0067 |
| Two-sided Pr <= P | 0.0097 |

Sample Size = 50

## 9.7 使用 PROC FREQ 创建统计图

FREQ 过程使用 ODS Graphics 生成若干图形，帮助你将数据可视化，包括频数图、优势比图、一致性图、偏差图，以及两种带 Kappa 统计量和置信限的图形。以下是带绘图选项的 PROC FREQ 的一般形式：

```sas
PROC FREQ;
   TABLES variable-combination / options PLOTS = (plot-list);
RUN;
```

**绘图请求** 你可以使用的图形取决于你所请求的表的类型。例如，DEVIATIONPLOT 仅在 TABLES 语句上使用 CHISQ 选项时可用于单向表。以下是你可以请求的图形，以及所需的选项（如果有）和表类型请求：

| Plot Name | Table type | Require option on TABLES statement |
|---|---|---|
| AGREEPLOT | two-way | AGREE |
| CUMFREQPLOT | one-way |  |
| DEVIATIONPLOT | one-way | CHISQ |
| FREQPLOT | any request |  |
| KAPPAPLOT | three-way | AGREE |
| ODDSRATIOPLOT | hx2x2 | MEASURES or RELRISK |
| RELRISKPLOT | hx2x2 | MEASURES or RELRISK |
| RISKDIFFPLOT | hx2x2 | RISKDIFF |
| WTKAPPAPLOT | hxrxr (r>2) | AGREE |

要生成 CUMFREQPLOT 或 FREQPLOT，你必须在 TABLES 语句的 PLOTS= 选项中指定它。否则，如果你在 TABLE 语句中没有指定任何图形，那么与你请求的表相关联的所有图形都将默认生成。

**绘图选项** 有许多选项可用于控制所生成图形的外观。有关选项的完整列表，请参见 SAS Help and Documentation。例如，FREQPLOT 有一些选项可控制双向表的图形布局。默认情况下，条形是垂直分组的。要将条形水平分组，使用

```sas
TABLES variable1 * variable2 / PLOTS = FREQPLOT(TWOWAY = GROUPHORIZONTAL);
```

要将条形堆叠起来，使用 TWOWAY=STACKED 选项。

**示例** 本示例使用与上一节关于公交车准时情况相同的数据。每行数据包含若干条关于公交车类型（E 表示快速车，R 表示常规车）和准时情况（L 表示晚点，O 表示准时）的观测。

```text
E O E L E L R O E O E O E O R L R O R L R O E O R L E O R L R O E O
E O R L E L E O R L E O R L E O R L E O R L E O E O E O E O E L
E O E O R L R L R O R L E L E O R L R O E O E O E O E L R O R L
```

