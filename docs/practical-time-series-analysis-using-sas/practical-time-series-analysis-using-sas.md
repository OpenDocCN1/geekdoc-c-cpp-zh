# SAS 时间序列分析实用指南








# 前言

很长一段时间，本书的工作标题是 _黑箱。SAS 时间序列分析方法_。但为了使本书看起来更严肃，我将标题改为 _使用 SAS 进行实用时间序列分析_。然而，基本理念一直是将 SAS 视为一个黑箱，从时间序列中提取诸如预测等信息，而无需指定统计模型。这一点很重要，因为人人都知道，对于非统计学家来说，时间序列分析是一项复杂的任务。本书适合任何需要生成季节调整序列或预测，或从观测序列中提取简单知识而无需付出太多努力的人。

本书还试图稍微打开黑箱，看看里面有什么。我确信有些读者可能希望尽快关闭这个黑箱，直接进行如何执行实际分析的详细描述。但其他读者可能想了解所有 PROC 背后到底发生了什么。因此，我曾在哥本哈根大学经济学学士和硕士课程的理论与实践分析课程中使用过本文的早期版本。

多年前，我写了一本教科书（丹麦语），关于使用 Box-Jenkins 方法进行时间序列分析，并应用 PROC ARIMA。那是打孔卡的时代。计算机时间是个问题，用户必须仔细指定所有模型，查看自相关函数等。如今，这已多余，PROC VARMAX 在一秒钟内就能完成这项工作。当时，简单的预测方法存疑，但随着 PROC ESM 提供的更灵活性，它们现在已成为最佳实践。此外，当时卡尔曼滤波对非工程师来说完全不可及。现在，每个人都可以在不知道已应用卡尔曼滤波的情况下获得有用的洞察。PROC UCM 仅提供了一种直观的编码方式，结果以令人印象深刻的图表呈现。

所有这些用户友好的可能性！我要声明自己是 SAS 软件统计功能持续发展的崇拜者。

# 软件

本书中呈现的代码与 SAS 9.3 及 SAS/STAT 12.1 完全兼容。

# 作者页面

本书中讨论的示例程序和数据集可在我的作者页面找到：[作者页面](http://support.sas.com/publishing/authors/milhoj.html)。

Anders Milhøj

2013 年 3 月

# 第一部分：时间序列作为分析对象

## 第 1 章 时间序列数据

- 1.1 时间序列问题 ...... 3
- 1.2 时间序列类型：理论考虑 ...... 4
- 1.3 时间序列类型：实际考虑 ...... 4
- 1.4 SAS 中的时间序列过程 ...... 5
- 1.5 本书使用的数据参考文献 ...... 6

### 1.1 时间序列问题

观测到的时间序列是记录在特定时间点的一组值。本书包含许多实用序列，说明时间序列分析相关的丰富领域。以下时间序列用作示例：

- - 北极地区冰盖覆盖率 - 每日观测
- - 瑞士商业指标 - 每月观测
- - 英国失业率 - 每月观测
- - 丹麦生育率 - 每年观测
- - 美国公民在丹麦酒店的过夜住宿次数 - 每月观测
- - 美国电子商务量 - 季度观测

本节的简短附录包含这些序列来源的具体参考文献。这些序列可在作者的网页上找到。

关于在 SAS 中处理时间序列的章节中简要引用了另外三个时间序列。这些示例是不适合由 SAS 时间序列过程分析的序列：

- - 复印机复印件数量 - 不规则观测
- - 婴儿左臂的运动 - 每秒观测 60 次
- - 高速公路上汽车的速度 - 在不规则时间点观测

这些序列在本书中未分析，也不包含在作者的网页上。

与特定时间点的关系引发了特殊考虑，这些考虑对其他类型的数据集无关。时间序列通常在时间上接近的观测之间表现出高度依赖性，但这种依赖性在时间跨度较长的观测之间会减弱。这与许多其他统计分析形成对比，后者通常假设所有观测完全独立。依赖性意味着，对某个观测期的时间序列的了解会对最后一次可用观测后的时间序列产生一些看法。这是预测的基本原理：过去提供关于未来的信息。事实上，许多实际时间序列分析都是为了生成预测而进行的。这是第 3 部分的基本主题。

时间序列观测可能包含由于天气条件而产生的季节性模式（例如，冰淇淋月销量序列）。同样，一周内销量的变化或每小时登记的



一天中的电力消耗也表现出季节性变化。通常这种季节性变化只是一种麻烦，因为分析人员关注的是潜在趋势。一个典型的例子是失业率的时间序列，它当然受天气影响。然而，因为通常的季节性变化无法反映国民经济的状况，因此需要季节调整后的时间序列来评论或应对真实的失业情况。这是第4部分的基本主题。

在时间序列数据的统计分析中，分析的目的是深入了解生成数据的潜在机制。时间序列理论提供了许多工具，非统计人员应用起来有些困难，因为它们需要一些相当高级的数学技能。但如果用户只需要趋势和季节性的估计，则所需精力较少。当与变化幅度的粗略概念相结合时，估计可以形成对数据序列的基本理解，这足以规划未来活动。将一个序列分解为几个序列的和是一项非常容易的任务，每个序列描述观察序列的一个基本属性，如趋势、季节性成分、与其他序列的关系等。这是第5部分的基本主题。

### 1.2 时间序列类型：理论考量

在数学中，时间序列通常表示为X，其中X是例如室外温度的值，下标t以某种方式表示时间。对于数学理论，时间的精确定义无关紧要，字母t通常取值为1、2、3等等，或者可能是所有实数，这并不能说明时间索引真正意味着什么。

许多像室外温度这样的时间序列在所有时间点上都有定义，数学家将它们表示为连续时间时间序列。对于这类序列，时间索引理论上可以是所有实数、所有正实数或实数区间。

其他时间序列，例如总零售额，以月度总计形式发布，很难想象这些销售额可以被视为可以现实地在连续时间中定义的现象。数学家将此类序列表示为离散时间时间序列。如果离散时间序列在相等间隔的时间点上观察（例如，每月总销售额），则称为等距时间序列。出于时间考虑，此类序列可以将t = 1用于第一个观测值，并让索引取到t = T的所有整数值作为最后一个观测值。然后预测被定义为时间t = T + 1、t = T + 2等的期望值。对于数学分析，从t = 1到t = T的时间窗口通常扩展到所有正整数，甚至包括负数在内的所有整数值。

在实际分析中，无限过去的概念是没有意义的，甚至无限未来也难以关联，但在数学理论中，这些概念非常有趣。数学理论提供了确保应用方法有效性和一致性的定理，例如收敛性和一致性结果。这些结果很重要，因为它们实际上支撑并证明了本书中所有实际方法。然而，由于本书侧重于使用SAS分析时间序列的实际方面，我通常避免此类纯理论概念。

### 1.3 时间序列类型：实际考量

本书中使用的SAS过程背后的所有算法都基于序列是离散且等距的假设。在实际中，这意味着例如12年的月度数据时间序列被视为观测值X1、... X144，然后预测是X145、X146等的期望值。你必须牢记，第一个观测值是例如1995年1月，最后一个观测值是2006年12月。这个时间范围意味着预测是2007年1月，等等。每次你查看这些数据用于预测、绘图等时，都必须跟踪从观测编号到相应时间点的转换。对于实际应用，更好的策略是将此对应关系作为数据集的一个元素指定，通过将t定义为适当的时间点来实现。SAS提供了丰富的日期时间格式，结合时间序列处理的函数和过程，为以适合即时展示的方式标记时间索引提供了基础。这在第2章中有所演示。

许多观测序列最初并非作为等距离散时间序列生成，但在应用SAS过程之前必须以各种方式进行转换。本书第2部分介绍了SAS提供的一些处理时间序列数据的设施，以便将数据转换为便于进一步分析的SAS数据集。第3章专门介绍时间序列的聚合，包括一个示例，通过累积将不同日子的销售额转换为月度总销售额序列。第4章同样描述了如何对某些观测值因某种原因缺失的时间序列进行插值。这种情况可能出现在温度测量中，如果测量设备在某些计划观测中出现故障。通过结合聚合和插值，不规则采样的连续时间序列可以转换为离散、等距时间序列。第13章中的数据示例通过应用多个聚合和插值层次说明了所有这些内容。

### 1.4 SAS中的时间序列过程

SAS/ETS®软件专门用于计量经济和时间序列（ETS）分析。SAS/ETS包括PROC TIMESERIES和PROC EXPAND等过程，用于实际处理时间序列数据，例如聚合和插值。这两个过程是第2部分的主题，该部分还包括SAS如何处理日期时间变量和时间序列数据的概述。

SAS/ETS还包含用于计量经济模型统计分析和时间序列分析的过程。即使其中许多过程是专门为计量经济分析设计的，但底层统计方法对许多其他科学领域（如地球科学、医学等）也具有重要相关性。

在本书中，主要主题是来自SAS/ETS的简单时间序列分析过程。所涵盖的过程都易于使用，不需要太多编程。这些分析并非旨在为数据序列得出完全指定的统计模型。其目的是表明，获得有用的结果（如预测和趋势判断）很容易，因为SAS/ETS中的许多过程正是为此目的而设计的。事实证明，这可以在不进行冗长统计建模的情况下完成。算法配合相当简单的想法，可以帮助你获得与更复杂、更昂贵的模型构建结果完全可比的结果。

本书中介绍的SAS/ETS过程如下：

- PROC ESM（用于预测的最新过程；参见第3部分）
- PROC X12（用于季节性调整；参见第4部分）
- PROC UCM（用于未观测成分模型；参见第5部分）

PROC AUTOREG、PROC ARIMA和PROC VARMAX（专为基于模型的计量经济分析而设计）在第7章中简要提及。这样做主要是为了建立本书所关注的实用技术与更严谨统计方法之间的联系，但你可以将第7章中给出的概述作为普通基于模型的时间序列分析的入门。

当然，本书不可能涵盖这些过程提供的所有功能。如需更多信息，应参阅SAS Help，它随SAS安装一起提供，或包含在SAS支持网站上。如有疑问，请特别查阅SAS Help中的语法以获取确切答案。

你可以使用SAS/ETS中的其他时间序列过程进行几乎相同的分析，但从不同角度和不同侧重点出发。此外，许多过程在一定程度上重叠，因此选择“正确”的过程通常无关紧要。

在第7章中，对Box-Jenkins类时间序列模型进行了非常简短的回顾，作为简短的介绍。本节的主要目的是澄清本书中介绍的自动方法与更复杂、更详细的计量经济时间序列模型在多大程度上密切相关。本节作为一种论据，支持这样的观点：在许多方面，本书所涵盖过程中的自动模型使得使用更复杂的过程变得多余。在第7章中，应用PROC VARMAX以推导出与更直观的预测算法并行的ARIMA模型预测。PROC



VARMAX 包含一些用于模型选择的设施，使 Box-Jenkins 建模变得容易，是一个相对较新的过程，专为对多变量时间序列进行更高级的分析而设计。这里对它的讨论绝非全面的描述。其他时间序列分析过程包括 PROC ARIMA 和 PROC AUTOREG，Brocklebank 和 Dickey (2003) 对其进行了详细讨论。

### 1.5 References for Data Used in this Book

### 1.5 本书使用的数据参考

This section presents brief references to the series that are used in the various examples in this book. All series are downloaded at some point and later revisions of the series are not incorporated in the examples. The focus is on applications and not on specific conclusions about the series and their impact. They are analyzed without any political or economic viewpoints to ensure that the presentation is neutral and purely technical.

本节简要介绍本书各示例中使用的时间序列。所有序列在某个时间点下载，序列的后续修订未并入示例中。重点在于应用，而非对序列及其影响的具体结论。分析不包含任何政治或经济观点，以确保表述中立且纯粹技术性。

Time series examples soon become by nature obsolete. Even forecasting experiments where more recent observations are compared with forecasts begin to seem like historical exercises after a while. Keeping this in mind, forecasts in this book are in no way suggested to be the future realizations of the time series.

时间序列示例本质上很快就会过时。即使是将较新观测值与预测进行比较的预测实验，过一段时间后也开始像历史练习。请记住，本书中的预测绝不暗示是时间序列的未来实现。

The series are available at the author's web page (http://support.sas.com/publishing/authors/millhoj.html). The series are used as a member of the library SASTS (for SAS Time Series) in all code in this book.

这些序列可在作者的网页上找到（http://support.sas.com/publishing/authors/millhoj.html）。本书所有代码中，这些序列均作为库 SASTS（SAS 时间序列）的成员使用。

In the book, two Danish series are applied.

本书中应用了两个丹麦序列。

- Danish fertility - Yearly observations
- Number for overnight stays at Danish hotels by US citizens - Monthly observations.

- 丹麦生育率 - 年度观测值
- 美国公民在丹麦酒店的过夜住宿数量 - 月度观测值。

Both of the above series are published by the Danish Statistical Office Danmarks Statistik as a part of this institution's database system named Statistikbanken. The web page is located at http://dst.dk/, and the English version of the database home page is http://www.statbank.dk/statbank5a/default.asp?w=1920.

上述两个序列均由丹麦统计局 Danmarks Statistik 发布，作为该机构名为 Statistikbanken 的数据库系统的一部分。网页位于 http://dst.dk/，数据库主页的英文版位于 http://www.statbank.dk/statbank5a/default.asp?w=1920。

The following time series are also used in this book:

本书中还使用了以下时间序列：

- Ice coverage in the Arctic areas - Daily observations

- 北极地区冰盖覆盖率 - 每日观测值

This series is published by NASA. This particular series is available at http://polar.gsfc.nasa.gov/datasets/Np_29yrs_78-07_area.txt. The last column is the total sea area covered with ice.

该系列由 NASA 发布。该特定系列可在 http://polar.gsfc.nasa.gov/datasets/Np_29yrs_78-07_area.txt 上找到。最后一列是覆盖冰的海域总面积。

- The Swiss Business Indicator - Monthly observations

- 瑞士商业指标 - 月度观测值

This series is published by OECD, along with similar series for many other countries. See http://stats.oecd.org/. You can download the actual series from http://stats.oecd.org/Index.aspx?DataSetCode=MEI_CLI#

该系列由 OECD 发布，同时还发布许多其他国家的类似系列。参见 http://stats.oecd.org/。您可以从 http://stats.oecd.org/Index.aspx?DataSetCode=MEI_CLI# 下载实际系列。

- Unemployment in UK - Monthly observations

- 英国失业率 - 月度观测值

This series is published by the Organisation for Economic Co-operation and Development (OECD), along with similar series for many other countries. See http://stats.oecd.org/, where many labor market series, including unemployment series, are published. This particular series is from the database Registered Unemployed and Job Vacancies (MEI).

该系列由经济合作与发展组织 (OECD) 发布，同时还发布许多其他国家的类似系列。参见 http://stats.oecd.org/，其中发布了许多劳动力市场系列，包括失业系列。该特定系列来自数据库 Registered Unemployed and Job Vacancies (MEI)。

- Volume of US E-Commerce - Quarterly observations

- 美国电子商务量 - 季度观测值

The series is published by the United States Bureau of the Census. It is located at http://www.census.gov/. The specific series is found at http://www.census.gov/retail/index.html#ecommerce. This web page also gives the total retail sales, which is used as the independent variable in a regression-style model in Chapter 12.

该系列由美国人口普查局发布。其位于 http://www.census.gov/。特定系列位于 http://www.census.gov/retail/index.html#ecommerce。该网页还提供总零售额，该总零售额在第 12 章中作为回归式模型的自变量使用。

# Part 2: Time Series in SAS

# 第 2 部分：SAS 中的时间序列

- Chapter 2: Datetime Variables in SAS .................................... 9
- Chapter 3: Aggregation Using PROC TIMESERIES ......................... 19
- Chapter 4: Interpolation Using PROC EXPAND ........................... 23

- 第 2 章：SAS 中的日期时间变量 .................................... 9
- 第 3 章：使用 PROC TIMESERIES 进行聚合 ......................... 19
- 第 4 章：使用 PROC EXPAND 进行插值 ........................... 23

## Chapter 2: Datetime Variables in SAS

## 第 2 章：SAS 中的日期时间变量

- 2.1 Datetime Variables ........................ 9
- 2.2 Output Formats ........................... 9
- 2.3 Importing Datetime Variables ............. 12
- 2.4 Handling Datetime Variables .............. 14
- 2.5 Time Series Data Sets .................... 16

- 2.1 日期时间变量 ........................ 9
- 2.2 输出格式 ........................... 9
- 2.3 导入日期时间变量 ............. 12
- 2.4 处理日期时间变量 .............. 14
- 2.5 时间序列数据集 .................... 16

### 2.1 Datetime Variables

### 2.1 日期时间变量

When working with time series data, it is important to completely control the actual points in time for the observations. Our calendar is defined in a very messy, unsystematic way, but graphs and output from analyses should present dates and times in a layout that is easily understood by everyone. This chapter gives a brief presentation of the many facilities (formats, functions, and so on) that SAS provides in order to help you handle date-time observations in the correct way.

处理时间序列数据时，完全控制观测值的实际时间点非常重要。我们的日历定义得非常混乱、不系统，但图表和分析输出应以易于每个人理解的布局呈现日期和时间。本章简要介绍 SAS 提供的许多设施（格式、函数等），以帮助您以正确的方式处理日期时间观测值。

In a SAS data set, a date is coded as the number of days since January 1, 1960. The number zero (0) represents January 1, 1960, the number 1 represents January 2, and 365 represents the date December 31, 1960 (because the year 1960 was a leap year). New Year's Eve, 2007, is represented by the number 17531. Dates before 1960 are expressed by negative numbers; for example, -1 represents December 31, 1959. Variables that include both a date and the precise time of day are expressed as the number of seconds since the exact turn of the year 1959/1960. Even fractions of seconds are allowed.

在 SAS 数据集中，日期被编码为自 1960 年 1 月 1 日以来的天数。数字零 (0) 表示 1960 年 1 月 1 日，数字 1 表示 1 月 2 日，365 表示 1960 年 12 月 31 日（因为 1960 年是闰年）。2007 年除夕夜由数字 17531 表示。1960 年之前的日期用负数表示；例如，-1 表示 1959 年 12 月 31 日。同时包含日期和精确时刻的变量表示为自 1959/1960 年跨年那一刻以来的秒数。甚至允许秒的分数。

Such numbers are meaningless at first glance, but thanks to the rich variety of formats provided by SAS, they can be expressed as normal dates in many ways and in many languages. These facilities allow for importing, handling, and exporting (for example, printing) SAS datetime variables. In this book, only a few datetime formats are applied. For more information, see Morgan (2006).

这些数字乍看之下毫无意义，但多亏了 SAS 提供的丰富格式，它们可以以多种方式和多种语言表示为普通日期。这些设施允许导入、处理和导出（例如打印）SAS 日期时间变量。本书中只应用了少数几种日期时间格式。有关更多信息，请参见 Morgan (2006)。

### 2.2 Output Formats

### 2.2 输出格式

Through output formats, SAS results are presented in a readable way. A number representing an amount in dollars is printed including a dollar sign ($), and percentages are printed using a percent sign (%). The numbers of digits and other items in presentations are also handled by a rich variety of formats. The cryptic definition of dates and times as the number of days or seconds since New Year's Eve 1959 are similarly translated to meaningful dates and times using special output formats. Such output formats change only how numbers are printed; the underlying number is unaffected.

通过输出格式，SAS 结果以可读的方式呈现。表示美元金额的数字打印时包含美元符号 ($)，百分比使用百分号 (%) 打印。呈现中的位数和其他项目也由丰富的格式处理。将日期和时间隐晦地定义为自 1959 年除夕夜以来的天数或秒数，同样使用特殊输出格式翻译为有意义的日期和时间。此类输出格式仅更改数字的打印方式；底层数字不受影响。

When dates are printed in a monthly format, the actual date is suppressed. This means that all days in January 2010 are written as JAN10. But suppose some day of the month has to be included in the SAS data set variable, perhaps as the 15th of each month. Easy ways to construct date variables are presented in Sections 2.3 and 2.4.

当日期以月度格式打印时，实际日期被隐藏。这意味着 2010 年 1 月的所有天都写为 JAN10。但是，假设月份中的某一天必须包含在 SAS 数据集变量中，也许是每月的 15 日。第 2.3 节和第 2.4 节介绍了构建日期变量的简便方法。

Monthly data could be formatted by the monyy7. format. Note that all formats in SAS end with a period. This gives an American English format to the month, with a three-letter abbreviation of the name of the month and a four-digit number for the year, such as JAN2010, which is a useful compressed form for applications in graphical presentations. If the number 7 is changed to 5, the format monyy5. renders only the last two digits of

the year, such as JAN10 for January 2010. Usually, this provides a clear notation, but for series that consist of hundreds of years, it is, of course, ambiguous.

月度数据可以使用 monyy7. 格式进行格式化。请注意，SAS 中的所有格式都以句点结尾。这为月份提供了美式英语格式，包含月份名称的三个字母缩写和四位数字的年份，例如 JAN2010，这是图形化呈现应用中有用的压缩形式。如果将数字 7 改为 5，格式 monyy5. 仅呈现年份的最后两位数字，

例如 2010 年 1 月的 JAN10。通常，这提供了清晰的表示法，但对于包含数百年的系列，当然是歧义的。

Often the format is coded in the very construction of the data set, which means that the user does not even have to think about the formatting of date variables. But formats could also be applied in procedure steps such as in the simple application shown in Program 2.1. This program merely prints the observations in the data set of overnight stays by US citizens at hotels in Denmark. This data set is used in later chapters of this book.

通常，格式在数据集的构建过程中就已编码，这意味着用户甚至不必考虑日期变量的格式化。但格式也可以在过程步骤中应用，例如 Program 2.1 所示的简单应用。该程序仅打印美国公民在丹麦酒店过夜住宿数据集中的观测值。该数据集在本书后续章节中使用。

### Program 2.1 Inclusion of a format in a procedure call

### Program 2.1 在过程调用中包含格式

```
PROC PRINT data=sassts.hotel;
   var date;
   format date monyy5.;
   run;
```

In this book, the formats are coded in the data sets. A specification of a format is not necessary in procedure calls, so you don't have to worry about formats. Again, see Morgan (2006) for more details.

在本书中，格式在数据集中编码。过程调用中不需要指定格式，因此您不必担心格式。有关更多详细信息，请再次参见 Morgan (2006)。

A useful format that includes the date is mmddyy10., which presents the date in an American English way (12/31/2007). If the number of places in the format (the number 10) is reduced, the text becomes shorter. The shortest version is mmddyy6., which removes the slashes and the first two digits for the year, so that it is printed as 123107. These formats are illustrated by Program 2.2.

一个包含日期的有用格式是 mmddyy10.，它以美式英语方式呈现日期（12/31/2007）。如果格式中的位数（数字 10）减少，文本会变短。最短版本是 mmddyy6.，它删除斜杠和年份的前两位数字，因此打印为 123107。Program 2.2 说明了这些格式。

### Program 2.2 Inclusion of a detailed date format in a procedure call

### Program 2.2 在过程调用中包含详细日期格式

```
PROC PRINT data=sassts.arctic_ice_daily;
   var date;
   format date mmddyy6.;
   run;
```

SAS also includes formats for presenting dates in styles other than American English. A sequence of formats with the prefix EUR presents dates in the European style. European SAS installations automatically invoke options like dflang=German or dflang=Danish, which write dates in a German or Danish style. Users who often switch between European languages could use this facility to apply the same format with the prefix EUR and change the DFLANG option to the relevant language. The formats corresponding to monyy5. and monyy7. are eurdfmon5. and eurdfmon7. These formats are illustrated by Program 2.3.

SAS 还包括以非美式英语风格呈现日期的格式。带有 EUR 前缀的一系列格式以欧洲风格呈现日期。欧洲 SAS 安装会自动调用 dflang=German 或 dflang=Danish 等选项，这些选项以德语或丹麦语风格写入日期。经常在欧洲语言之间切换的用户可以使用此设施，应用带有 EUR 前缀的相同格式，并将 DFLANG 选项更改为相关语言。与 monyy5. 和 monyy7. 对应的格式是 eurdfmon5. 和 eurdfmon7. Program 2.3 说明了这些格式。

### Program 2.3 Inclusion of European date formats in procedure calls

### Program 2.3 在过程调用中包含欧洲日期格式

```
options dflang=German;
PROC PRINT data=sassts.hotel;
   var date;
   format date eurdfmon7.;
   run;
options dflang=Danish;
PROC PRINT data=sassts.hotel;
   var date;
   format date eurdfmon5.;
   run;
```

The output from this program writes March 2010 as Mrz2010 for German and mar10 for Danish (in Danish the name of a month is not capitalized).

此程序的输出将 2010 年 3 月写为德语的 Mrz2010 和丹麦语的 mar10（在丹麦语中，月份名称不大写）。

Another possibility is to apply specific formats that are made for the language in question. These formats typically have a prefix like DEU (for German) and DAN (for Danish). This, however, means that the relevant language should be specified every time a format for dates in local language is applied. Program 2.4 renders exactly the same output as Program 2.3.

另一种可能性是应用专为特定语言制作的格式。这些格式通常带有 DEU（德语）和 DAN（丹麦语）等前缀。然而，这意味着每次应用本地语言的日期格式时，都应指定相关语言。Program 2.4 生成与 Program 2.3 完全相同的输出。





### 程序 2.4 包含特定于国家的日期格式

```sas
PROC PRINT data=sassts.hotel;
   var date;
   format date deudfm7.;
PROC PRINT data=sassts.hotel;
   var date;
   format date danfm5.;
run;
```

使用带有 EUR 前缀的格式也可以获取本地语言的日期值。例如，格式 eurdfdd10. 在月份之前写出日期。2007 年除夕夜变为 31.12.2007，这是大多数欧洲语言的标准格式。

另一种可能性是使用一组带有 NL 前缀的格式。这些格式由 LOCALE 选项的值确定。程序 2.5 中显示的一个示例是格式 nldate12.，在法语安装中呈现为 31/12/07。与 EUR 前缀一样，其目的是使语言之间的切换变得容易。

### 程序 2.5 自动生成的特定于国家的日期格式的应用

```sas
options locale=French;
PROC PRINT data=sassts.arctic_ice_daily;
   var date;
   format date nldate12.;
run;
```

日期时间变量的时间部分定义为自 1959/1960 年新年以来的秒数。单独的时间部分可以由格式 tod12. 写出，该格式缩写 Time Of Day。同样，以小时、分钟和秒表示的日期和时间信息可以由格式 datetime20 写出。这些数字可以根据输出设计中所需的缩写程度进行变化。程序 2.6 显示了原始数据集中同一日期时间变量的不带日期的时间以及日期和时间的组合。此外，代码中实际应用的秒数作为未分配格式的变量 d3 打印；请参见输出 2.1。如果需要为指定为日期时间变量但未引用时间的变量获取日期，仅应用特定格式是不够的。相反，应使用函数 datepart 提取日期，该函数将自 1960 年以来的秒数转换为自 1960 年以来的天数。

### 程序 2.6 各种日期时间格式的应用

```sas
data speed1;
   set sasts.speed(obs=10);
   dt=d2;dt2=dt;dt3=dt;
PROC PRINT data=speed1 noobs;
   var d1-d3;
   format d1 tod12.;
   format d2 datetime20.;
run;
```

### 输出 2.1 使用不同格式打印的日期时间变量

| d1 | d2 | d3 |
|---|---|---|
| 15:25:51 | 26JUN2002:15:25:51 | 1340724351 |
| 15:25:54 | 26JUN2002:15:25:54 | 1340724354 |
| 15:25:57 | 26JUN2002:15:25:57 | 1340724357 |
| 15:25:59 | 26JUN2002:15:25:59 | 1340724359 |
| 15:25:59 | 26JUN2002:15:25:59 | 1340724359 |
| 15:26:02 | 26JUN2002:15:26:02 | 1340724362 |
| 15:26:05 | 26JUN2002:15:26:05 | 1340724365 |
| 15:26:08 | 26JUN2002:15:26:08 | 1340724368 |
| 15:26:10 | 26JUN2002:15:26:10 | 1340724370 |
| 15:26:15 | 26JUN2002:15:26:15 | 1340724375 |

格式还允许指定时间，包括秒的小数部分。一个示例是婴儿动作的数据集，其中左臂的动作每秒记录 60 次。程序 2.7 打印了该数据集的一小部分，输出的相关部分显示在输出 2.2 中。在此示例中，日期无关紧要。默认情况下，日期设置为零，在 SAS 术语中这意味着 date20.3 格式将日期写为 1960 年 1 月 1 日。秒的小数部分使用三位小数写出，如格式所指定。该数据集非常大，因此通过在过程调用行中应用 firstobs=12345 obs=12349 选项，仅打印五个观测值。

### 程序 2.7 同时使用时间格式和日期时间格式进行打印

```sas
PROC PRINT data=sasts.baby (firstobs=12345 obs=12349);
var time;
format time tod12.3;
run;
PROC PRINT data=sasts.baby (firstobs=12345 obs=12349);
var time;
format time datetime20.3;
run;
```

### 输出 2.2 程序 2.7 的打印输出

| Obs | time |
|---|---|
| 12345 | 00:03:25.733 |
| 12346 | 00:03:25.750 |
| 12347 | 00:03:25.767 |
| 12348 | 00:03:25.783 |
| 12349 | 00:03:25.800 |

| Obs | time |
|---|---|
| 12345 | 01JAN60:00:03:25.733 |
| 12346 | 01JAN60:00:03:25.750 |
| 12347 | 01JAN60:00:03:25.767 |
| 12348 | 01JAN60:00:03:25.783 |
| 12349 | 01JAN60:00:03:25.800 |

### 2.3 导入日期时间变量

使用 SAS 中的各种导入引擎从 SAS 以外的软件产品导入数据时，大多数日期时间变量都会被识别并转换为带有便捷格式的适当 SAS 日期时间变量。通常用户无需做任何事情，因为转换是自动完成的。由于其他软件产品的变化，这些可能性会随着 SAS 版本的更迭而不断变化。这意味着任何关于此主题的书籍都会很快过时；您应参考最新的 SAS 帮助以获取更多信息。从技术上讲，日期变量的读取由 informat ANYDTDTE 完成，它尝试以有意义的方式将实际文本和数字转换为日期。这样，数字 12252001 很容易被识别为 2001 年圣诞节，并转换为 SAS 表示日期的方式（自 1960 年 1 月 1 日以来的天数）的日期变量。

某些数据源以 SAS 不能立即识别的样式呈现日期。一种可能性是考虑 DATESTYLE 选项的其他设置。该选项影响写出日期和月份部分的顺序。在美式英语安装中，默认值为 DATESTYLE=MDY，而在欧洲使用 DATESTYLE=DMY。如果使用欧洲安装的 SAS 的用户尝试读取美式日期变量，则 ANYDTDTE 格式在不特定使用选项 DATESTYLE=MDY 的情况下无法工作。

将四位数年份缩写为仅两位数是歧义的。选项 yearcutoff 告诉如何将两位数读作年份。选项值 yearcutoff=1932 指定两位数 32 或更大表示二十世纪的年份（例如，41 表示 1941 年），但不超过且包括 31 的两位数表示 2000 年之后的年份（18 表示 2018 年）。默认值为 yearcutoff=1920。

在程序 2.8 中，ANYDTDTE informat anydtdte20. 应用于三行明显表示日期值的输入。最后一行仅指定月份 12 月，未指定日期，因此日期设置为 12 月 1 日；请参见输出 2.3。

### 程序 2.8 使用自动输入格式输入日期变量

```sas
data d3;
   input date1 anydtdte20.;
   format date1 date10.;
   datalines;
12022005
122005
dec05
;
run;
PROC PRINT;
run;
```

### 输出 2.3 日期变量自动输入的结果

| Obs | date1 |
|---|---|
| 1 | 02DEC2005 |
| 2 | 20DEC2005 |
| 3 | 01DEC2005 |

如果在设置选项 datestyle=dmy 的欧洲安装中应用与程序 2.8 相同的代码，结果会不同。第一行的结果是 2 月 12 日，而不是 12 月 2 日。

### 输出 2.4 欧洲安装中日期变量自动输入的结果

| Obs | date1 |
|---|---|
| 1 | 12FEB2005 |
| 2 | 20DEC2005 |
| 3 | 01DEC2005 |

ANYDTDTE 这个名称是 ANY DateTime DaTE 的缩写，因为即使也给出了时间信息，它也会提取导入的日期部分。同样，ANYDTDTM (ANYDate Date Time) informat 提取日期时间部分，ANYDTTIME (ANY Date TIME) informat 仅提取时间部分并忽略日期。

程序 2.9 显示了灵活的 ANYDTDTM informat 的一个示例（包括一天中的时间，使用与美式安装相同的选项 datestyle=mdy），其结果为输出 2.5。

### 程序 2.9 使用灵活输入格式输入日期时间变量

```sas
data s1;
   input dt ANYDTDTM25.;
   format dt datetime25.10;
   datalines;
06-06-02:15:25:51
06/06/02/15/25/54
11-06-02,15:25:57
06.11.02, 15.25.59
06062002.15.25.59
;
run;
PROC PRINT;
run;
```

### 输出 2.5 程序 2.8 的输出

| Obs | dt |
|:---:|:---|
| 1 | 06JUN02:15:25:51 |
| 2 | 06JUN02:15:25:54 |
| 3 | 06NOV02:15:25:57 |
| 4 | 11JUN02:15:25:59 |
| 5 | 06JUN02:15:25:59 |

当日期变量通过 SAS 提供的某些自动渠道导入时，变量会使用适合美式英语的标准格式定义。可以轻松将此日期时间格式更改为本地语言样式或更紧凑的形式，例如在需要将值作为图形呈现上的刻度标记且物理空间不允许长文本的情况下。

在某些情况下，您必须在开始时创建日期时间变量，并在一系列 DATA 步骤中指定格式，如下一节所述。

### 2.4 处理日期时间变量

SAS 提供了许多函数来操作日期时间值。如果变量 date 表示日期，则日期、月份、季度和年份由函数 day、month、qtr 和 year 提取。同样，小时、分钟和秒可以由名称显而易见的 SAS 函数提取。日期时间变量的日期由函数 datepart 提取。程序 2.10 中的代码是一个示例，它构建了一个图（如图 2.1 所示），展示了美国电子商务价值的季度数字。它以一种使季节性显而易见的方式这样做，并还显示了电子商务日益增长的重要性。此示例在本书后续章节中继续。

### 程序 2.10 按年份绘制季度数据

```sas
data a;
   set sasets.E_commerce;
   yy=year(date);
   q=qtr(date);
run;
PROC SGPLOT data=a;
   series x=q y=E_commerce/markers group=yy;
   xaxis values=(1 to 4 by 1);
   where yy<2010 and yy>2005;
run;
quit;





### 图 2.1 美国电子商务四年季度图

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_23_0.png)

另一个示例是从复印机计数器位置读数中提取日、月和年。（参见程序 2.11。）此场景在第 3 章和第 4 章中作为示例。打印输出的一部分显示在输出 2.6 中。

### 程序 2.11 使用 SAS 函数从日期变量中提取日、月和年

```
data a;
   set sasrs.copy_machine;
   day_part=day(date);
   month_part=month(date);
   year_part=year(date);
   run;
   proc print;
   run;
```

### 输出 2.6 程序 2.11 的部分打印输出

| 观测值 | 日期 | 计数器 | 日部分 | 月部分 | 年部分 |
|---|---|---|---|---|---|
| 1 | 05MAY94 | 613281 | 5 | 5 | 1994 |
| 2 | 31AUG94 | 692412 | 31 | 8 | 1994 |
| 3 | 05SEP94 | 699328 | 5 | 9 | 1994 |
| 4 | 03OCT94 | 727574 | 3 | 10 | 1994 |
| 5 | 07OCT94 | 744646 | 7 | 10 | 1994 |

日期时间变量可以通过特殊的 SAS 函数构造，例如 mdy 函数，该函数根据日、月和年信息生成日期值。此类函数非常有用，因为许多数据源以非标准方式表示日、月和年，您需要手动构造日期时间变量。程序 2.12 中给出了一个示例，其中变量 date1 将单个日期指定为数字 12202005。从此数字中，通过数学函数提取日、月和年，并可使用 mdy 函数构造日期变量。结果随后以欧洲和美国两种格式在输出 2.7 中打印。在此示例中，可以轻松看出，当应用选项 datestyle=dmy 时，informat anydtdte20. 也可以完成此任务。

### 程序 2.12 日期变量的手动编码

```
data d1;
   input date1;
   datalines;
   12202005
   ;
   run;
   data d2;
   set d1;
   format date ddmmyy10. ;
   format date_letters WORDDATE18. ;
   year=date1-Floor(date1/10000)*10000;
   day=(date1-year)/10000-Floor((date1-year)/1000000)*100;
   mon=(date1-day*10000-year)/1000000;
   date=mdy(mon,day,year);
   date_letters=date;
   PROC PRINT;
   run;
```

### 输出 2.7 以多种方式书写相同日期

| 观测值 | 日期1 | 日期 | 日期字母 | 年 | 日 | 月 |
|---|---|---|---|---|---|---|
| 1 | 12202005 | 20/12/2005 | 2005年12月20日 | 2005 | 20 | 12 |

### 2.5 时间序列数据集

时间序列数据通常以数据集形式呈现，包含一个用于表示时间点的唯一变量，例如日期。此外，数据集按照此时间索引排序。如果不是这种情况，可以使用 PROC SORT 轻松获得正确顺序。本书中使用的大多数 SAS 过程在某种程度上都假设情况如此，即使某些过程能够在规定分析之前转换数据（例如通过对数变换）。但由于其他过程默认数据集结构良好，本节介绍了如何将数据集更改为正确格式的一些提示。

许多时间序列以股票值形式给出。第 3.2 节中使用的一个示例是复印机计数器的观测值，其中有趣的数字——机器实际制作的副本数量——必须作为两个连续观测值之间的差值来推导。另一个示例是股票指数系列，其中投资获得的回报再次定义为两个指数值之间的差值。

此类差值可以通过 dif 函数找到，该函数计算实际观测值与前一观测值之间的差。此结果仅在数据集按时间排序时才有意义，例如程序 2.13 中的英国失业率时间序列。程序 2.13 中的代码展示了 lag 函数的示例，该函数返回前一观测值的值。这些 SAS 函数可以通过包含数字来扩展。例如，对于月度数据，函数 lag12 返回 12 个月（一年）前的观测值，而 dif12 计算当前值与一年前值之间的差值。

### 程序 2.13 使用差值和滞后值转换时间序列

```
data changes;
set sassts.UKunemployment;
monthly_change=dif(unemployment);
yearly_change=dif12(unemployment);
previous_month=lag(unemployment);
previous_year=lag12(unemployment);
run;
```

对于日期变量，这些函数返回天数，因为日期的底层数字是自 1960 年以来的天数。如果您需要两个日期之间的月数，可以使用特定函数。intck 函数返回两个时间点之间的周数、月数等。例如，如果间隔指定为 'month'，则该函数返回月份偏移数，如程序 2.14 所示。结果显示在输出 2.8 中。

### 程序 2.14 计算两个日期之间的时间跨度

```
data a;
set sassts.copy_machine;
days=dif(date);
week=intck( 'week', lag(date),date);
month=intck( 'month', lag(date),date);
run;
PROC PRINT;
run;
```

### 输出 2.8 程序 2.14 的部分打印输出

| 观测值 | 日期 | 计数器 | 天数 | 周 | 月 |
|---|---|---|---|---|---|
| 1 | 05MAY94 | 613281 | . | . | . |
| 2 | 31AUG94 | 692412 | 118 | . | 3 |
| 3 | 05SEP94 | 699328 | 5 | 1 | 1 |
| 4 | 03OCT94 | 727574 | 28 | 4 | 1 |
| 5 | 07OCT94 | 744646 | 4 | 0 | 0 |
| 6 | 17NOV94 | 797014 | 41 | 6 | 1 |
| 7 | 23NOV94 | 831172 | 6 | 1 | 0 |
| 8 | 12DEC94 | 850811 | 16 | 3 | 1 |
| 9 | 28DEC94 | 872430 | 16 | 2 | 0 |
| 10 | 30DEC94 | 876663 | 2 | 0 | 0 |
| 11 | 04JAN95 | 882419 | 5 | 1 | 1 |
| 12 | 05JAN95 | 883065 | 1 | 0 | 0 |
| 13 | 31JAN95 | 912541 | 26 | 4 | 0 |

## 第 3 章：使用 PROC TIMESERIES 进行聚合

- 3.1 聚合 ....................................................................................19
- 3.2 PROC TIMESERIES ............................................................................19

### 3.1 聚合

连续系列的观测通常在不同时间点进行采样，从而得到离散等距时间序列。例如，您可以在每个整点记录室外温度。但是，连续时间中的系列（至少在理论上）可以通过某种模拟记录设备观测，也许是画在一张纸上的曲线。此类曲线可以轻松数字化并转换为时间间隔非常短的离散时间系列，例如毫秒。现代技术测量设备基于非常频繁的离散观测生成此类曲线。此类原始数据源在现实中已经采用非常高频观测的离散等距时间序列形式。但是，如果您关注长期方面并且需要将数字聚合到更相关的时间间隔，高频数据系列可能不便于进一步分析。

您可以根据分析的当前兴趣和时间序列的性质以多种方式执行这些聚合。您可以仅使用时间点测量（例如每个整点）来聚合室外温度。但是，整小时内许多观测温度的平均值也可能相关。您可能还对其他可能性感兴趣，例如最大温度或最小温度，甚至是一小时内观测值的标准差数值。

其他时间序列是从事务数据构建的。一个简单示例是一个月内的总销售额系列，定义上是每笔销售的总和。在现代计算机系统中，这些销售被记录为精确到秒级的时间点。还包括所售商品类型和相应金额的信息。为了使用本书中的方法分析此类数据，这些数字必须转换为例如月度销售额系列。

在 SAS 系统中，此聚合由 PROC TIMESERIES 执行，如本章所示。您也可以在分析过程中执行聚合。例如，PROC ESM 用于第二部分中的指数平滑方法预测，将聚合的语句和选项作为过程调用的集成部分。

### 3.2 PROC TIMESERIES

作为不规则观测时间序列的示例，使用了复印机计数器的一系列读数。每次技术人员被叫到机器进行维修或保养时，他都会记录计数器，但由于他到达的时间不规则，这些读数构成了一个杂乱的时间序列。观测到的系列如图 3.1 所示。





### 图 3.1 复印机计数器位置的观察

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_28_0.png)

服务技术人员两次访问之间的时间间隔内，复印机实际制作的副本数量，计算为两次连续访问之间计数器位置的差值。在程序 3.1 中，DATA 步中的 SAS 函数 `dif` 计算出天数的新变量，以及两次访问之间制作的副本数量。副本数量由 PROC SGPLOT 在图 3.2 中绘制，同时还包括两次访问之间的平均副本数量。此类图表也可以由 PROC TIMESERIES 绘制，但由于此过程应用的目的是为其他 SAS 进程的进一步分析派生输出系列，因此该图表是通过 PROC TIMESERIES 外部的单独过程调用绘制的。

### 程序 3.1 生成两次服务访问之间副本数量的代码

```
data a;
   set sasats.copy_machine;
   number=dif(counter);
   days=dif(date);
   average_number=number/days;
run;
PROC SGPLOT data=a;
   series x=date y=number/markers;
   series x=date y=average_number/markers y2axis;
run;
```

### 图 3.2 副本数量图

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_29_0.png)

图 3.2 中绘制的两个时间序列不是等距的，因此为了应用大多数时间序列分析功能，必须对其进行聚合。程序 3.2 中 PROC TIMESERIES 的应用将序列聚合为月度总计，然后由 PROC SGPLOT 绘制；参见图 3.3。

### 程序 3.2 PROC TIMESERIES 的首次应用

```
PROC TIMESERIES data=a out=b;
  id date interval=month accumulate=total setmissing=missing;
  var number;
  run;
PROC SGPLOT data=a;
  series x=date y=number/markers;
  run;
```

时间索引（变量 date）在强制性 id 语句中给出，该语句还包含分析所需聚合类型的相关信息。选项 `setmissing=missing` 指定没有任何观测值的月份应被视为缺失值，在此情况下意味着不存在。然后，聚合后的系列对于 1995 年 5 月至 7 月等没有绘制观测值的月份包含一个空缺。缺失观测值的其他可能性包括 `setmissing=average`，它用所有观测值的总体平均值替换缺失观测值；以及 `setmissing=previous` 或 `setmissing=next`，它们用前一个或下一个可用的观测值替换缺失观测值。对于股票市场报价系列，选项 `setmissing=previous` 是标准做法。

### 图 3.3 由 PROC TIMESERIES 聚合为月度总计的副本数量

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_30_0.png)

在这种情况下，按总计聚合可能不是你想要的，因为如果复印机长期未维护，会产生一个大数值。这会导致许多月份的所有副本都出现在单个月份中。当机器用户在每次服务人员访问后按副本数量付费，但在没有访问的月份不付费时，此结果可能有用。但如果关心复印机的实际使用情况，则需要更加谨慎，最佳方法是插值缺失的月度副本数量。这最好通过插值过程 PROC EXPAND 完成。参见下一章的第 4.2 节，其中继续介绍了关于复印机的示例。

## 第 4 章：使用 PROC EXPAND 进行插值

- 4.1 时间序列插值 ....................................23
- 4.2 PROC EXPAND ....................................................23

### 4.1 时间序列插值

大多数 SAS 过程要求时间序列的观测值在时间上是等距的。这意味着如果缺少一个观测值（例如某个月份没有可用信息），就会出现问题。对于某特定商品的总销售额系列，原则上一个月内没有销售信息意味着该月完全没有销售。但此类缺失观测值可能是由于会计系统中的错误造成的。如果是这样，没有登记并不意味着零值。股票市场中股票的价格通常在每次交易时记录，但在理论上，也可能在其他时间点交易但未记录。仅仅因为没有交易，价格并不为零。医学中也出现类似示例，例如，血糖水平的测量可能由于测量设备的某种错误而缺失。

可以对数据系列进行插值，以找到缺失观测值的合理值。理想情况下，插值是通过包含时间序列实际内容的知识来执行的。或者，可以在 SAS DATA 步中执行简单的手动插值。然而，更正式地，SAS 提供了一个用于插值的过程 PROC EXPAND，将在下一节中描述。

### 4.2 PROC EXPAND

PROC EXPAND 通过简单的曲线拟合方法对时间序列中的缺失观测值进行插值。一种简单的可能性是用直线连接可用观测值图中的点，然后在这些连线上找到缺失值。你可以通过样条曲线拟合在可用点上拟合一条平滑曲线，然后简单地记录从该拟合曲线中缺失的值，从而轻松发展这一想法。

在本节中，继续介绍第 3.2 节中的复印机示例。问题是，在一段时间内制作的副本数量仅在几天到几个月的非常不规则间隔内观测到。这意味着，如第 3.2 节所述，通过 PROC TIMESERIES 进行的聚合无法为没有观测值的月份提供合理的数字。但 PROC EXPAND 的应用将通过其插值功能完成这项工作。

程序 4.1 展示了 PROC EXPAND 的一个应用，该应用通过直线对机器计数器读数系列进行插值。如图 4.1 所示，计数器位置在实际观测值之间的区间内进行线性插值。该方法简单来说就是从曲线上读取值，其中实际观测值由 CONVERT 语句中的 `method=join` 指定的直线连接。计数器位置的插值通过过程调用中的 `to=month` 选项在月度聚合级别上执行。时间索引是过程在 ID 语句中所需的输入，其中变量必须为 SAS 日期时间格式。在 CONVERT 语句中，计数器系列插值后的新名称作为等号后面的变量名给出。最后，原始系列和插值系列在 DATA 步中合并，以便通过 PROC SGPLOT 绘制结果。

### 程序 4.1 PROC EXPAND 的首次应用

```
PROC EXPAND data=sasats.copy_machine out=joinB to=month;
   convert counter=interpolated / method=join;
   id date;
   run;

data d;
   merge sasats.copy_machine joinB;
   by date;
   run;

proc SGPLOT data=d;
   series x=date y=counter/markers;
   series x=date y=interpolated/markers;
   run;
```

### 图 4.1 插值后的计数器位置

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_32_0.png)

对于此示例，最相关的结果是输出系列的一阶差分系列，因为它代表了每月制作副本的插值系列。在程序 4.2 中，这些差分在单独的 DATA 步中由函数 `dif` 计算，然后由 PROC SGPLOT 绘制。

### 程序 4.2 使用程序 4.1 的插值系列计算副本数量

```
data e;
   set joinb;
   number=dif(interpolated);
   run;

PROC SGPLOT data=joinb;
   series x=date y=number/markers;
   run;
```

### 图 4.2 插值为月度频率的副本数量

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_33_0.png)

PROC EXPAND 为输入（原始）系列和输出（插值）系列的转换提供了大量功能。事实上，程序 4.2 中在单独的 DATA 步中创建的差分可以通过选项 `transformout=(dif 1)` 由 PROC EXPAND 作为输出系列的转换生成。参见程序 4.3。这提供了完全相同的输出系列结果。

### 程序 4.3 PROC EXPAND 中转换功能的示例

```
PROC EXPAND data=sasats.copy_machine out=joinB to=month;
   convert counter=number / transformout=(dif 1) method=join;
   id date;
run;
```

PROC EXPAND 还包括用于估计未观测组件（例如趋势和季节性提取）的功能。但是，由于 SAS 为此类分析提供了一个特殊过程 PROC UCM（未观测组件模型），该过程包含更多功能，因此在第 5 部分中使用了 PROC UCM。有关 PROC EXPAND 提供的进一步分析的信息，请参阅 SAS 文档。





# 第3部分：预测

- 第5章：非季节序列的指数平滑 ....................29
- 第6章：基于季节序列指数平滑的预测 ....................55
- 第7章：指数平滑与参数化模型....................75

## 第5章：非季节序列的指数平滑

- 5.1 简单指数平滑 ....................................................................29
- 5.2 二次指数平滑 ....................................................................30
- 5.3 基于指数平滑预测丹麦生育率....................................33
- 5.4 预测误差 ............................................................................................38
- 5.5 丹麦生育率预测的预测误差......................................39
- 5.6 移动平均表示 ....................................................................40
- 5.7 计算预测的置信限....................................................42
- 5.8 应用预测的置信限 ......................................................42
- 5.9 丹麦生育率预测的置信限 ........................................43
- 5.10 确定平滑常数 ............................................................46
- 5.11 在PROC ESM中估计平滑参数........................................47
- 5.12 Holt指数平滑与阻尼趋势法 ...........................49
- 5.13 在PROC ESM中使用阻尼趋势法预测生育率 ...................50
- 5.14 关于预测指数平滑的结语 ......................53

### 5.1 简单指数平滑

当时间序列分析的唯一目的是基于序列本身的历史生成可靠预测时，建立完整的统计模型往往是没有意义的，因为简单直观的技术通常也能同样好地完成这项工作。应用此类方法时，不需要统计学或计量经济学理论知识，研究人员也不必做出许多决定；只需对序列中是否存在季节性或趋势进行明显的考虑即可。

在本节中，我们考虑一个在等距时间索引 t = 1, ..., T 上观察到的时间序列 _X<sub>t</sub>_，并假设唯一目的是为预测视野 i = 1, 2, 3, ... 构建时间序列未来值的预测 \(\hat{X}_{T+i}\)。在本节和下一节中，将介绍一些理论背景。有关使用SAS过程的首个应用，请参见第5.3节。

指数平滑技术常被应用于预测，因为其思想简单且非常直观。此外，该技术易于扩展以涵盖比乍看之下更复杂的情况。因此，指数平滑为预测者提供了一个适用于大多数实际预测问题的合适工具箱。该方法有着悠久的历史。有关早期参考文献，请参见 Brown (1962)。

指数平滑的基本思想是，序列围绕某个平滑曲线变化，该曲线可被视为真实（尽管未观察到）水平，且该水平随时间变化。除去这个真实水平后，实际观测值由每个特定时间点的不规则分量组成。当估计水平表示为 \(\overline{X}_t\) 时，更新水平的基本公式为

```
\(\overline{X}_t = (1-\alpha)\overline{X}_{t-1} + \alpha X_t\) ,
```

其中 \(\alpha\) 是某个平滑常数 \(0 < \alpha < 1\)。为了启动算法，起始值 \(\overline{X}_1\) 定义为 \(\overline{X}_1 = X_1\)。该方法之所以被称为指数平滑，是因为平滑序列被定义为观测值的加权平均，权重呈指数下降。该方法的基本公式易于迭代得到

```
\(\overline{X}_t = (1-\alpha)\big((1-\alpha)\overline{X}_{t-2} + \alpha X_{t-1}\big) + \alpha X_t = ....\)
\(= \sum_{j=0}^{t-2} \alpha(1-\alpha)^j X_{t-j} + (1-\alpha)^{t-1} X_1\),
```

指数平滑将时间 t 的估计真实水平 \(\overline{X}_t\) 定义为平滑分量先前估计值 \(\overline{X}_{t-1}\) 与序列当前观测值 \(X_t\) 的加权平均。\(\alpha\) 的值越小，估计水平 \(\overline{X}_t\) 的图就越平滑，因为实际观测序列的当前值由 \(\alpha\) 加权。在极端情况下 \(\alpha = 0\)，估计真实值变为常数；而对于 \(\alpha = 1\)，根本不进行平滑，且对所有时间 \(t\) 均有 \(\overline{X}_t = X_t\)。

对最后一次观测 \(X_T\) 之后的预测，只需将预测定义为

```
\(\hat{X}_{T+t} = \overline{X}_T\)
```

对于所有预测视野 \(t\)。这会对所有未来值生成一个恒定预测，由于预测算法中未包含任何外部信息，这可能是最佳可能预测。

在许多实际情况下，使用简单指数平滑进行预测看起来就像沿着手工绘制的垂直线进行预测，即通过目测观测期的最新部分来进行。因此，上述计算似乎是多余的，其唯一理由是其客观性和对预测的适用性。在存在趋势或季节性行为的情况下，该方法需要如下节所述的改进。结果表明，这些改进可以通过指数平滑基本公式的替代表述轻松推导出来。

### 5.2 二次指数平滑

当序列沿线性趋势变化时，必须修改该过程。如果将指数平滑的基本公式应用于一个精确的线性函数（即直线 \(X_t = a + bt\)）的时间序列，则不会建立这个原始线性函数。相反，平滑结果会沿着由以下定义的线性函数产生数据点

```
\(\overline{X}_t = a - b\frac{1-\alpha}{\alpha} + bt\)
```

这形成一条与原始直线平行的直线。

这是因为由此公式定义的平滑系列 \(\bar{X}_t\) 满足平滑系列的差分方程

\(\bar{X}_t = (1-\alpha)\bar{X}_{t-1} + \alpha X_t.\)

代入原始线性函数 \(X_t = a + bt\) 得到

\((1-\alpha)\left(a - b\frac{1-\alpha}{\alpha} + b(t-1)\right) + \alpha(a+bt) = (1-\alpha)\left(a + bt - \frac{b}{\alpha}\right) + \alpha(a+bt)\)

\(= a - b\frac{1-\alpha}{\alpha} + bt.\)

可以看出，平滑系列形成一条与观测值形成的直线平行的直线，两者之间的垂直距离由以下给出

\(b\frac{1-\alpha}{\alpha}\)

这仅取决于斜率 b 和平滑常数 \(\alpha\)。当 b > 0 时，这条直线位于观测值形成的直线下方，垂直距离如所示。当然，正确的拟合应包括对这条直线的平移，以使其与观测值形成的直线匹配。这是通过迭代指数平滑的思想来实现的，引入由以下定义的二次平滑系列 \(\bar{\bar{X}}_t\)

\(\bar{\bar{X}}_t = (1-\alpha)\bar{\bar{X}}_{t-1} + \alpha\bar{X}_t.\)

使用相同的平滑常数 \(\alpha\)。这样一来，平滑系列再次被平滑，从而得到二次平滑系列 \(\bar{\bar{X}}_t\)。如果原始观测值（以及由此也包括平滑值）形成直线，则二次平滑系列 \(\bar{\bar{X}}_t\) 同样形成一条与另外两条直线平行且位于其下方的直线（仍为 b > 0），与单次平滑系列 \(\bar{X}_t\) 的直线具有相同的垂直距离

\(b\frac{1-\alpha}{\alpha}\)

到单次平滑系列 \(\bar{X}_t\) 的直线。这意味着这个垂直距离可以计算为单次和平次平滑系列之间的差值：

\((\bar{X}_t - \bar{\bar{X}}_t)\)





在实践中，原始观测值并不构成严格的线性曲线，且计算出的垂直距离随时间变化。在时间索引 \( t \) 处计算出的线性趋势的斜率参数 \( b_t \) 是通过求解方程得到的

\(\left( \overline{X_t} - \overline{\overline{X}_t} \right) = b_t \frac{1 - \alpha}{\alpha}\)

该公式为我们提供了如下估计

\(\hat{b}_t = \frac{\alpha}{1 - \alpha} \left( \overline{X_t} - \overline{\overline{X}_t} \right)\)

用于斜率参数，以及如下数值

\(\overline{X_t} + \left( \overline{X_t} - \overline{\overline{X}_t} \right)\)

作为在时间 \( t \) 处计算出的真实水平的估计。该估计水平以真实水平曲线的形式拟合观测值，该曲线在局部上构成时间索引的线性函数。如果时间序列中存在较长时期的近似线性趋势，但斜率不固定，则此想法非常合适。

如果 \( b < 0 \)，单次平滑序列 \(\overline{X}_t\) 在观测值所定义的直线上方形成一条平行线，两者之间的垂直距离为

\(-b \frac{1 - \alpha}{\alpha}\)

而在此情况下，该距离通过如下方式估计

\(\left( \overline{\overline{X}_t} - \overline{X_t} \right)\)

求解该方程得到相同的估计斜率参数 \(\hat{b}_t\)。

这些从时间序列最后一个观测值计算出的数值构成了通过如下方式预测未来值的基础

\(\hat{X}_{T+t} = \overline{X_T} + \left( \overline{X_T} - \overline{\overline{X}_T} \right) + i \times \frac{\alpha}{1 - \alpha} \left( \overline{X_T} - \overline{\overline{X}_T} \right)\)

通过对双重平滑序列再次平滑来定义三重平滑过程，可以进一步应用此想法。这样，可以完美拟合精确的二次趋势。在实践中，几乎所有曲线趋势都可以通过三重指数平滑来拟合，因为为每个时间索引 \( t \) 拟合参数的二次曲线构成了真实水平曲线的二阶泰勒近似。然而，使用二次曲线进行预测涉及预测水平 \( t \) 的平方，这会导致即使在短期预测水平下预测值也倾向于发散。因此，在大多数情况下，双重指数平滑比三重指数平滑更合理。

需要注意的是，在双重和平滑的实际应用中，为了在预测程序中允许趋势，绝对不需要假设数据中存在精确的线性趋势。仅使用在时间索引 \( T \) 处最后一个观测值的推导值进行预测。该程序允许具有随时间变化斜率的灵活趋势。最近的趋势被外推，预测的成功与否则取决于该趋势在未来延续的时间长度。

### 5.3 使用指数平滑预测丹麦生育率

本示例中考虑的生育率指标是1000名育龄女性预期生育的子女数量。该序列包含1901–2009年的年度观测值，并存储在名为 fertility 的数据集中，其中包含一个名为 fertility 的变量。如图 5.1 所示，时间序列的简单图表明，总体而言生育率呈下降趋势，但在第二次世界大战期间或许出现了一个出乎意料的短暂高峰。然而，近年来，水平已趋稳定，事实上趋势近来呈缓慢上升。当前约为1800的数值表明，丹麦女性平均在50岁时将已生育1.8个子女。（造成这种行为的经济、社会和人口学解释超出了本示例的范围。您可以参考人口学教科书以讨论此类问题。）

### 图 5.1 1000名丹麦女性所生子女数

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_41_0.png)

以下代码展示了使用指数预测的 PROC ESM 简单应用。方法的选择是简单指数平滑，因为这是默认设置。默认情况下，该过程不会向输出窗口打印任何内容，但选项 print=all 要求打印所有可能的输出。通常，这并不重要，对于本示例中的第一个例子，此输出不予评论。该过程使用 SAS 统计图形生成大量图形，但本示例演示了如何将这些预测保存到由选项 outfor=out 创建的新 SAS 数据集 (out) 中。由于未指定库名，该数据集保存在临时库 Work 中。如果实际观测值包含在原始数据集中，则它们将存储在整个观测期的此输出数据集中，但该变量被重命名为 actual。预测值存储在名为 predict 的变量中。对于预测起始年份之前的年份，一步先行预测包含在变量 predict 中。这些值及相应的预测误差也包含在输出数据集中。预测的标准误差和置信限将在本章后面描述。

选项 back=80 指定模型仅基于截至1929年的前29个观测值进行拟合，因为预测期始于最新观测值（即2009年）之前的80年。其余1930年及以后的观测值被保留作为控制。因此，通过选项 lead=80 计算80年的预测。时间索引在 ID 语句中指定；在此例中，时间索引是数据集 Fertility 中的变量 year。该变量必须采用第2章所述的 SAS 日期格式，即使这些格式的优势对于此年度时间序列来说并不重要。

### 程序 5.1 PROC ESM的简单应用

```
proc esm data=sassts.fertility outfor=out
back=80 lead=80 print=all;
id year interval=year;
forecast fertility;
run;

proc sgplot data=out;
series x=year y=actual/ markers;
series x=year y=predict/ markers;
yaxis values=(0 to 4500 by 500);
refline '01JAN1929'D / axis=x;
run;
```

随后，输出数据集中的预测值通过程序 5.1 中的 PROC SGPLOT 进行绘制。同时，实际观测值也被绘制，预测期的开始由一条垂直线标记。请注意 PROC ESM 生成的数据集中观测值和预测值的变量名 actual 和 predict。

对于用于拟合算法的1901–1929年，该方法适应一个缓慢下降的水平。似乎每个预测几乎等于最新观测值。从1930–2009年，预测仅基于1901–1929年的历史值。整个1930–2009年期间的预测是常数，因为这种简单指数平滑中未包含趋势，预测仅形成一条常数线。幸运的是，这在大部分预测期内是一个相当成功的程序，因为丹麦生育率的明显下降趋势实际上在1930年左右停止了。

### 图 5.2 使用简单指数平滑预测生育率序列

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_43_0.png)

图 5.3 给出了相同的结果，但在此例中，通过在 FORECAST 语句中指定 model=double 来包含线性趋势，如下所示：

```
forecast fertility/model=double;
```

这将双重指数平滑指定为预测方法。程序 5.1 的其余部分保持不变。

在拟合期内，拟合效果优于简单指数平滑。下降趋势在1901年至1930年期间与观测序列吻合良好。这是因为一步先行预测始终低于前一年的观测值，且趋势存在，因此接近实际值。但在预测期内，观测序列的趋势在几年后中断，中断后的预测完全具有误导性。





### 图 5.3 使用双指数平滑预测丹麦生育率

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_44_0.png)

为研究简单指数平滑和双指数平滑方法在不同趋势行为时期内的预测性能，现在使用不同的起始点生成预测。以下图表（图 5.4 使用简单指数平滑，图 5.5 使用双指数平滑）是通过连续应用 PROC ESM 生成的，起始点分别为 1930、1940、...、2010。（可以通过在代码中包含带 do 循环的宏来实现，但宏编程的细节超出了本书的范围。有关 SAS 中宏编程的讨论，请参见 Burlew [1998]。）

如图 5.4 所示，使用无趋势的简单指数平滑时，预测函数是常数。在随后几年没有明显趋势的起始点，这很相关；但在趋势明显存在的起始点，这具有高度误导性。同样，从图 5.5 使用双指数平滑进行预测的印象来看，该方法对某些起始点有效，对另一些起始点则具有高度误导性，这取决于趋势的未来行为。

然而，仔细观察表明，使用两种方法预测未来一两年的结果对大多数起始点似乎都合适，即使十年后的观测值与第 10 步远期预测相差甚远。这意味着预测程序对短期预测效果良好，但难以判断简单指数平滑或双指数平滑哪种效果更好。

### 图 5.4 从多个起始点使用简单指数平滑进行预测

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_45_0.png)

### 图 5.5 从多个起始点使用双指数平滑进行预测

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_46_0.png)

到目前为止的主要结论是，这些基于指数平滑的简单预测作为直观经验法则预测的算法很有用，因为它们在短期内表现良好。但只有在预测更长时域且基本假设有效时，它们才有效。简单指数平滑在没有系统趋势的期间能产生良好的预测。双指数平滑适用于趋势近似恒定的期间。但两种方法都不能作为所有起始点的通用方法为你提供可靠的预测。

### 5.4 预测误差

如果仅使用时间序列的过去值来预测观测值，则可以将实际观测值与预测值进行比较，预测误差可作为评估预测精度的基础。

对于所有观测值，实际观测值 X_t 可以与 X^(t-1)+1 进行比较，后者是仅使用截至时间索引 t-1 的时间序列值计算得到的 X_t 预测值。观测值 X_t - X^(t-1)+1 与预测值 X^(t-1)+1 之间的差异构成一系列余项，也称为残差，在时间序列的统计建模中被视为随机的。如果预测程序足够充分，它们应该无系统地变化，因为任何系统性行为都表明时间序列中存在应纳入以改进预测的进一步结构。

在实践中，常见的情况是：将实际观测值 X_t 的图与基于截至时间 t-1 的观测值对时间点 t 进行预测的图（此处记为 X^(t-1)+1）合并绘制，对于指数平滑来说，这看起来像两条平行曲线，因为预测值镜像了前一时刻的观测值。对于丹麦生育率序列，图 5.2 以及在某种程度上图 5.3 中所示的年份，正是将一步先行预测与实际观测值进行比较的情况。这当然对预测是一个重大问题，但在预测 \(\hat{X}_t\) 时仅掌握截至时间 t-1 的观测信息时，这通常是无法避免的。

余项作为构建预测置信限的基础，方法是将余项视为高斯分布。残差的方差通常估计为观测期间的平均平方预测误差。

\(s^2 = \frac{1}{T-1} \sum_{t=2}^T \left(X_t - \hat{X}^{(t-1)+1}\right)^2\)

然后，一个时段先行预测的置信区间按通常公式构建：

\(\hat{X}_{T+1} \pm t_{T-1}(1-\alpha/2)\sqrt{s^2}\)

其中使用 Student's t 分布分位数来对应所选的置信水平 \(\alpha\)。自由度为时间序列长度减 1，但由于观测值数量通常大于 30，也可以采用标准高斯分布的近似。在第 5.7 节中，将构建时域大于 1 的预测的置信限。

### 5.5 丹麦生育率预测的预测误差

为研究预测方法的有效性，你可以绘制余项图。由于未使用 back= 选项，该选项生成的输出数据集还包括整个观测期间一步先行预测的预测误差。程序 5.1 就是这种情况。在输出数据集中，预测误差存储在名为 error 的变量中。该图由 PROC SGPLOT 生成。

图 5.6 中的图显示了双指数平滑在整个观测期间（1901 至 2009 年）所有一步先行预测误差，作为下方曲线。实际观测序列也作为图中的上方曲线显示，以便查看预测误差在哪些期间较大或较小。预测误差能够指示预测性能良好的期间以及该方法具有误导性的期间。很明显，只要趋势持续，该方法效果良好，但如果趋势发生变化，则需要一段时间预测才能重新回到正轨。这一点在 20 世纪 40 年代尤其明显。

### 程序 5.2 绘制预测误差

```
proc esm data=sassts.fertility outfor=out
   lead = 0 print=all;
   id year interval=year;
   forecast fertility/model=double;
run;

proc sgplot data=out;
   series y=actual x=year/ markers;
   series y=error x=year/ markers;
   yaxis values=(-1000 to 4500 by 500);
   refline 0/axis=y;
run;
```

### 图 5.6 双指数平滑的残差

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_48_0.png)

如图 5.6 所示的预测误差似乎呈系统性变化，在长时间内保持相同符号。这表明在许多连续年份中，预测值要么过高，要么过低。统计学家将这种系统性行为称为正自相关，可以对其进行建模以改进预测性能。第 7 章将更详细地探讨这一主题。

### 5.6 移动平均表示

本节首次尝试将指数平滑视为一种特定的时间序列模型。结论是，如果应用得当，指数平滑通常使得更详细的模型构建变得多余。

简单指数平滑的基本公式为，

\(\overline{X}_t = (1-\alpha)\overline{X}_{t-1} + \alpha X_t\)

可以按以下方式考虑。假设一个时段先行预测的预测误差被视为残差 \(\mathcal{E}_t\)，定义为差值

\(\mathcal{E}_t = X_t - \hat{X}_{t|t-1} = X_t - \overline{X}_{t-1}\)

或等价地，

$X_t = \bar{X}_{t-1} + \varepsilon_t .$

然后，从指数平滑的基本公式可得

$$\bar{X}_{t-1} = (1-\alpha)\bar{X}_{t-2} + \alpha X_{t-1} = (1-\alpha)\bar{X}_{t-2} + \alpha(\bar{X}_{t-2} + \varepsilon_{t-1}) = \bar{X}_{t-2} + \alpha \varepsilon_{t-1}$$

接着

$X_t = \bar{X}_{t-2} + \varepsilon_t + \alpha \varepsilon_{t-1} .$

递归应用此过程可得表达式

$X_t = X_1 + \varepsilon_t + \sum_{i=2}^{t-1} \alpha \varepsilon_i .$

该公式的一个明显应用是，当预测时域为 $l$ 时，预测误差的以下表达式：

$X_{T+l} - \hat{X}_{T+l} = \alpha \varepsilon_{T+l} + \cdots + \alpha \varepsilon_{T+l-1} + \varepsilon_{T+l}$

对于双指数平滑，也存在类似公式；然而，它们更复杂。结果为

$$X_t = X_1 + \varepsilon_t + 2\alpha \varepsilon_{t-1} + (2\alpha + \alpha^2)\varepsilon_{t-2} + \cdots + (2\alpha + (t-2)\alpha^2)\varepsilon_2 = \varepsilon_t + \sum_{j=1}^{t-2} (2\alpha + (j-1)\alpha^2)\varepsilon_{t-j} .$$

在时间序列理论中，移动平均模型类定义为

$X_t = \theta_0 + \varepsilon_t - \theta_1 \varepsilon_{t-1} - \cdots - \theta_q \varepsilon_{t-q}$

适用于独立同分布误差项 $\varepsilon_t$ 的序列，其均值为 0，方差为 $\sigma^2$。该模型表示为 MA(q)。尽管平滑时间序列公式的表示并未导致有限数量的误差项，但指数平滑预测方法的应用可以被视为一种拟合高阶移动平均模型。第 7 章将进一步探讨这一想法，该章还包含使用特殊 SAS 程序的实证分析。





### 5.7 计算预测的置信限

第 5.4 节中使用简单指数平滑进行预测期限为 $l$ 的预测时预测误差的表达式可用于推导预测函数的置信限。方差为：

$var\left(X_{T+l} - \hat{X}_{T+l}\right) = var\left(\epsilon_t\right)\left(1+(1-l)\alpha^2\right)$

然后，置信限计算为该方差的平方根乘以 Student's t 分布或标准正态分布的一个分位数，即通常采用的 95% 置信水平的 1.96。可以看出，置信限随预测期限的平方根函数增长。这些结果的基本假设在第 5.8 节中讨论。

同样，从第 5.2 节中双指数平滑的表示可以看出，预测 $l$ 个期后的预测误差为

$X_{T+l} - \hat{X}_{T+l} = X_T + \epsilon_{T+l} + 2\alpha\epsilon_{T+l-1} + (2\alpha + \alpha^2)\epsilon_{T+l-2} + ... + (2\alpha + (i-2)\alpha^2)\epsilon_{T+1}$

意味着双指数平滑的预测方差等于

$var\left(X_{T+l} - \hat{X}_{T+l}\right) = var\left(\epsilon_t\right)\left(1 + 4\alpha^2 + (2\alpha + \alpha^2)^2 + ... + (2\alpha + (i-2)\alpha^2)^2\right)$

将其视为预测期限 $l$ 的函数，这实际上是一个三次多项式。使用该方差的平方根推导出的置信限随后以超过线性的速度扩大。这意味着，即使对于相当短的预测期限，实际中的预测限也不切实际地宽。

主要结论是预测限以快速的速度扩大，当应用包含趋势的方法时，这种扩大速度非常快。如果将允许趋势的方法应用于没有显著趋势的序列，预测限尤其不切实际。对于此类序列，不带趋势的预测方法可能更可取。另一种结论可能是，长期的宽置信限表明长期预测不精确，即使短期预测可靠。

获得预测函数置信限的另一种方法是在线性回归框架内重新考虑设置。简单指数平滑对应于通过观测序列的加权平均来估计均值参数。同样，双指数平滑对应于以时间索引为自变量的回归模型中的加权回归。通过观察自回归展开，这变得显而易见。（参见第 7.1 节。）通过应用标准回归结果，可以以这种方式获得预测限。这种回归方法依赖于与移动平均展开不同的模型假设，因此得到的置信限不同。事实证明，基于回归方法的预测限不具有基于移动平均表示的置信限那样快速扩大的趋势。但即使这是你想要的，对于特定序列来说可能也不切实际，窄置信限当然可能具有误导性。有关这些考虑的讨论，请参见 Brown (1962) 和 Montgomery and Johnson (1976)。

### 5.8 应用预测的置信限

第 5.7 节中置信限的计算依赖于对具有回归分析等基本知识的每个人都熟悉的统计假设。简而言之，预测误差应相互独立，应具有相同的方差，并且为了适当指定置信水平，它们应服从正态分布。在实践中，所有这些假设往往都值得怀疑。

当预测误差的符号存在系统性变化时，独立性假设被违反。对于许多时间序列示例，序列有许多水平转移，预测误差倾向于具有相同的符号，直到预测方法适应了新情况。此外，趋势断点（例如，从上升趋势转为恒定水平）会在趋势分量适应新情况之前提供过高的预测，并且预测误差在长序列观测中将为负。另一种现象是由序列时序变化引起的异常值，这使独立性假设失效。一个例子是销售系列，某个月销售量低可能会在下个月出现高销售量，因为消费者只是推迟了购买。

所有这些示例确实是简单预测方法不足的序列，这意味着预测可以得到改进。在本节中，缺乏独立性被提及为构建置信限背后假设的唯一违反。第 7 章讨论了假设的正式检验，其中还包括一些通过进一步建模来改进此类序列预测的方法。

也可以通过查看预测误差图来验证等方差假设。如果观察期间的变化趋于减少或增加，则该假设被违反。一种补救方法是在应用预测方法之前对序列进行变换。可以使用 PROC ESM 来实现，如第 6.7 节所述。重要的是要记住，预测性能并不严重依赖于等方差假设，如果应用更合适的方法，实际中预测不会发生很大变化。问题主要在于那些由于方差不等而系统性地变得过窄或过宽的预测限。

正态分布误差项的假设在现实世界经济数据中很少满足。通常，分布尾部更重，这意味着大预测误差的概率大于正态分布所指示的概率，且位于分布中间的误差较少。因此，误差方差 var(εt) 变大，置信限比预期更宽，表明纯粹的预测性能。与正态分布相比，过多的观测被视为异常值，因为预测误差超过两倍标准差，即使由于许多大预测误差而估计方差较大。

原因在于，每个观测值（除了可以用正态分布建模的随机项之外）都包含在制定的统计模型中应被视为确定性的组成部分。此类确定性组成部分可能包括罢工、运输问题、天气条件等。在适当的建模中，这些因素是已知的，因此应通过特定的异常值建模来考虑。随机误差分量应仅包含所有真正未知的事件，预测限应考虑这些事件。确定性事件被用作未来预测误差的解释（或也许是借口）。通过简单应用历史预测误差方差计算的预测限较宽。如果观察期间的序列受飓风影响，它们将包含未来飓风的概率。

在应用此类简单预测方法时，预测者可以选择不使用更精确的统计时间序列建模。这通常是一个非常明智的选择，因为当真正目的是产生预测时，花费大量精力建模时间序列的过去值似乎是没有意义的。当然，所有这些对预测假设的偏离都是改进预测的机会，但它们也可能表明实际序列很难正确预测。预测的基本假设是过去的行为包含关于未来将发生什么的信息。违反该假设通常表明，仅使用序列本身的过去观测值来进行适当的预测是困难的，甚至可以说是不可能的。

### 5.9 丹麦生育率预测的置信限

图 5.7 展示了由程序 5.3 生成的 1930 年至 2010 年的预测图。该图中的预测实际上与图 5.2 中的预测相同。程序 5.1 中的预测被存储在一个新数据集中，随后由绘图过程绘制。图 5.7 由 SAS 中的统计图形功能生成，以展示 PROC ESM 提供的绘图可能性。统计图形提供了一种简单的方法来生成带有置信限的预测图。但是，由于程序 5.1 中存储的数据集也


包含预测的标准差和置信限，图 5.2 中的图表也可以通过置信限进行扩展。

选项 plot=all 表示生成所有可用图表。图 5.7 中的图表是模型和预测图表，但你也可以选择仅针对预测期间的图表，或选择许多模型拟合图表中的一个。这些图表将在后面讨论。

图 5.7 将预测显示为带有置信带的简单水平线。置信带由移动平均表示法推导得出，这导致置信限稳步增加。参见第 5.6 节。

### 程序 5.3 绘制预测和置信限

```
ods graphics;
proc esm data=sasasts.fertility outfor=out
    back=80 lead=80 plot=all;
    id year interval=year;
    forecast fertility;
run;
ods graphics off;
```

### 图 5.7 使用简单指数平滑进行预测的置信限

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_52_0.png)

图 5.8 同样通过指定以下语句，展示了使用双指数平滑对 1930 年及以后丹麦生育率的预测：

```
forecast fertility/model=double;
```

由于在用于此预测的最新观测之前的年份中，生育率一直在稳步下降，双指数平滑算法仅得出延续趋势的预测。当然，从长远来看，这些预测具有误导性，但在头四年左右，它们与观测值非常接近。预测限度较宽，几年后下置信限变为负数，从而停止生成的图表。实际上，对于前景为 \(t\) 的预测（即预测 \(t\) 年后的生育率），置信区间的长度约为 \(\sqrt{t}\) 的数量级。可以通过在过程语句中使用选项 alpha=0.2 将这些置信限收窄至 80%。

### 图 5.8 使用双指数平滑的预测置信限

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_53_0.png)

图 5.9 展示了类似的图表，该图表由 PROC ESM 中的双指数平滑生成，以 2009 年的最新观测作为起点。在此情况下，预测是在丹麦生育率水平相对稳定的一段时期之后计算得出的。预测相当恒定，因为双指数平滑提取的趋势几乎为零。

### 图 5.9 带有未来观测置信限的预测

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_54_0.png)

### 5.10 确定平滑常数

各种指数平滑方法的成功在很大程度上取决于平滑算法中权重 \(\alpha\) 的选择。权重参数 \(\alpha\) 接近 0 时，会给以前的观测值和估计水平赋予高权重。因此，所有观测值的预测几乎相同。另一方面，\(\alpha\) 接近 1 的值会给最近的观测值赋予重权，预测看起来会非常波动。

可以通过最小化一步先行预测的误差平方和来估计权重参数

```
\(\sum_{t=2}^{T} \left( X_t - \hat{X}_{(t-1)+1} \right)^2\)
```

估计权重参数值的这一过程模仿了高斯统计模型中参数的估计。从许多方面来说，出于这个原因，它是一个好的程序，并且可以成为时间序列真实统计模型构建的起点。但对于许多实际目的来说，这可能不是一个好主意。时间序列的行为可能会有所不同，而应用指数平滑进行预测背后的整个理念是提供稳健的预测，这些预测不依赖于对底层统计模型的严格假设。实际经验得出结论，权重参数的固定值可能与估计值一样有效。这也可能反映了这样一个事实：当将残差平方和视为平滑常数的函数时，它相当平坦。出于这个原因，平滑常数没有被非常精确地确定。从统计学上讲，这可以在估计的平滑权重的报告标准差中看到。一个结果是，平滑常数的固定值与估计值一样有效。差异没有实际意义。

### 5.11 在 PROC ESM 中估计平滑参数

PROC ESM 包含在指数平滑应用中估计权重参数的功能。在程序 5.1 中，通过添加附加选项 print=estimates 或 print=all 来打印这些估计值，如在应用双指数平滑的程序 5.4 中所示。

### 程序 5.4 使用 PROC ESM 进行双指数平滑

```
ods graphics;
PROC ESM data=sasts.fertility print=estimates plot=all;
   id year interval=year;
   forecast fertility/method=double alpha=0.2;
run;
ods graphics off;
```

权重参数估计为 0.63，如输出 5.1 所示。平滑参数的这一值意味着平滑将近一半的权重给予最近的观测值，另一半给予过去的经验。该参数值是通过将整个观测期 1901–2009 的序列作为拟合期来估计的。生成的图表是图 5.10，由于选项 alpha=0.2，它显示 80% 的置信限。预测形成一条几乎水平的直线，因为序列最新部分的观测值几乎是恒定的。

### 输出 5.1 由 PROC ESM 估计的平滑参数

| 标准参数 | 近似估计 | 误差 | t 值 | Pr > \|t\| |
|---|---|---|---|---|
| 水平/趋势权重 | 0.62858 | 0.03147 | 19.97 | <.0001 |

### 图 5.10 由 PROC ESM 计算的观测值和预测值

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_56_0.png)

图 5.11 展示了当该参数仅针对观测期的一部分（从 1901 年的第一个观测值到不断变化的最后一个观测值）进行估计时的参数估计值。预测形成斜率不同的直线，并且与图 5.5 中展示的预测相同。对于大多数估计期，估计的平滑参数值约为 0.6。但对于少数几个时期，该参数估计为 0.4。这发生在存在明显线性趋势的时期之后，这对应于过去具有较大影响并非常好地确定趋势的情况。

### 图 5.11 各种估计间隔的平滑参数估计值

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_57_0.png)

### 5.12 霍尔特指数平滑和阻尼趋势方法

趋势的一种替代表述是专注于增量序列 \( X_t - X_{t-1} \)，然后通过对这些差异进行指数平滑来估计线性趋势的斜率参数。该方法最初由 Holt (1957) 提出。在具有线性趋势的序列中，这应等于趋势的斜率，加上时间索引 \( t \) 时特定于情况的一些噪声。允许随时间变化的趋势斜率表示为 \( b_t \)。其基本思想是使用当前观测值 \( X_t \) 从前一水平 \( \tilde{X}_{t-1} \) 更新到 \( \tilde{X}_t \) 的真实水平，通过使用指数平滑对前一斜率元素 \( b_{t-1} \) 进行调整。

此外，指数平滑的基本公式被应用于从 \( b_{t-1} \) 的估计更新为实际 \( b_t \) 的估计，作为最后斜率元素 \( b_{t-1} \) 和估计真实水平的当前观测增量 \( \tilde{X}_t - \tilde{X}_{t-1} \) 的平均值。用公式表示，这两个更新方程则变为

```
\(\tilde{X}_t = \alpha X_t + (1 - \alpha)(\tilde{X}_{t-1} + b_{t-1})\)
```

和

```
\( b_t = \gamma(\tilde{X}_t - \tilde{X}_{t-1}) + (1 - \gamma)b_{t-1} \)
```




预测公式为

```
$\hat{X}_{T+i} = \tilde{X}_T + i b_T$.
```

在此表述中，两个更新方程使用了两个加权参数（\(\alpha\) 和 \(\gamma\)）。当然，也可以应用相同的参数值。

这一包含时间相关斜率分量的时间相关水平的思想在第5部分中得到进一步发展。这些章节中讨论的未观测分量模型构成了时间序列统计模型的完整基础，可用于提供更高效的预测。

另一种可能性是将该思想发展为阻尼趋势方法。正如“阻尼趋势”一词所指示的，当预测的时间跨度 \(i\) 较大时，趋势会由指数衰减因子 \(\varphi^i\) 降低

```
$\hat{X}_{T+i} = \tilde{X}_T + b_T \left( \varphi + \varphi^2 + \cdots + \varphi^i \right)$.
```

由于时间跨度 \(i = 1\) 的预测也受因子 \(\varphi\) 的阻尼（因为趋势分量是 \(\varphi b_t\) 而非 \(b_t\)），更新公式调整为

```
$\tilde{X}_t = \alpha X_t + (1-\alpha)\left( \tilde{X}_{t-1} + \varphi b_{t-1} \right)$
```

和

```
$b_t = \gamma(\tilde{X}_t - \tilde{X}_{t-1}) + (1-\gamma)\varphi b_{t-1}$.
```

此方法的优点在于，当将趋势预测到遥远的未来时，它常常会出现不自然的值。例如，下降的线性趋势在较短的时间跨度内可能给出可接受的拟合，但在较长的时间跨度内，对于定义上应为正值的序列，它可能会出现负值。

如果 \(\varphi = 1\)，则无阻尼效果，并执行普通的Holt线性指数平滑。然而，\(\varphi = 0\) 完全不进行平滑，且 \(\varphi = 0\) 的情况等同于令 \(\alpha = 1\) 和 \(\gamma = 1\)。

### 5.13 使用PROC ESM的阻尼趋势方法预测生育率

丹麦生育率的观测时间序列包含许多持续5至15年的趋势期。该生育率序列似乎具有局部依赖性，但五年以上的生育率信息似乎对预测未来价值用处不大。这意味着只有短期预测有价值，而长期预测纯属猜测，因此最好还是依靠关于趋势发展的常识性想法。至少，沿线性趋势的预测从长远来看显然具有误导性，即使它们对短期预测可能有价值。

通过使用阻尼趋势预测方法，可以拟合这种行为，以便沿趋势预测未来几年，而不让趋势在长期预测中继续。阻尼趋势方法已纳入PROC ESM，其中该方法简单表示为 `method=damped-trend`，如程序5.5所示。此处预测是在起始点1970年（处于下降趋势期中间）计算的，这使得该预测方法非常成功。关于长期预测，请参见图5.12。

### 程序5.5 使用PROC ESM进行阻尼趋势预测

```
ods graphics;
PROC ESM data=sashelp.fertility print=estimates plot=all back=40 lead=50;
   id year interval=year;
   forecast fertility method=damptrend alpha=0.2;
run;
ods graphics off;
```

### 图5.12 使用PROC ESM的阻尼趋势方法预测

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_59_0.png)

通过选项print=estimates，估计参数被写入输出窗口。请参见输出5.2。阻尼系数φ的值0.71非常接近1，以至于它允许趋势在许多年内主导预测，但从长远来看，预测函数变得平坦。趋势的平滑系数等于1，这意味着趋势由序列最近观测到的一年增量决定。该参数的标准差较大，因此小于1的平滑参数值也是合理的。这是因为局部趋势相当恒定，斜率系数可以由最新增量或之前观测到的增量来同样好地估计。

### 输出5.2 PROC ESM为阻尼趋势方法估计的平滑参数

| 参数 | 估计值 | 标准误 | t值 | 近似Pr > \|t\| |
|---|---|---|---|---|
| 水平权重 | 0.67545 | 0.18406 | 3.67 | 0.0005 |
| 趋势权重 | 0.99900 | 0.76068 | 1.31 | 0.1936 |
| 阻尼权重 | 0.71289 | 0.14798 | 4.82 | <.0001 |

在图5.13中，对整个观测序列绘制了预测误差。当使用完整数据序列时，阻尼系数\(\phi\)估计为0.64。一个明显的问题是1920年左右的异常值，当时生育率突然变得更加波动，可能是由于在南日德兰与德国统治50年后重归丹麦附近的年份定义生育率时出现问题。这在图5.13所示的预测误差图中非常明显。除这些异常值外，预测误差图表明模型没有问题，因为误差似乎无系统地变化。这一结论由PROC ESM生成的诊断图得到证实。由于这些图依赖于后续章节中涵盖的理论，此处不予讨论。

### 图5.13 由阻尼趋势方法计算的预测残差

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_60_0.png)

图5.14展示了许多起始点的阻尼趋势方法预测。该图显示了估计的阻尼系数\(\phi\)。对于最初的起始点直到1930年，该阻尼因子几乎为1，意味着趋势可以延续多年。值0.999是系数\(\phi\)的最大可能估计值，因为它被限制在1以内。1930年后，稳定的下降趋势结束，阻尼因子被估计为明显小于1的值，约为\(\phi = 0.7\)。这些值允许之前几年的趋势延续一段时间，但几年后的预测变得平坦。

### 图5.14 各种结束点拟合期间的估计阻尼系数

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_61_0.png)

### 5.14 关于预测指数平滑的结语

丹麦生育率这一序列是指数平滑方法难以预测的序列的一个例子。该序列在1901年至1930年左右的第一部分呈现明显的下降趋势，水平从约4000迅速下降到2000。这相当于每名丹麦女性生育的子女数量从接近四个下降到接近两个。1930年后的年份，序列水平在2000左右波动。但水平变化相当迅速，从1940年代约3000的峰值，到1950年代约2500的稳定水平，然后下降到1980年代初的1500。对于最近几年，它在1800左右波动。

在该时期的第一部分，任何自动预测算法都会假设下降趋势继续。但了解序列的实际定义会使这一假设不现实；生育率不可能为负。对于剩余时期，水平在变化，预测在某种程度上必须调整以适应序列的波动水平。可以使用简单指数平滑算法进行调整，但该方法无法将观测序列中的短期趋势期纳入。另一方面，双指数平滑在几年后非常擅长跟上趋势，但随后它会沿此趋势预测到无限远的未来，这对于这个特定的时间序列来说当然是不现实的。

阻尼趋势方法结合了简单指数平滑和双指数平滑的特点。该算法允许观测到的几年趋势继续，但几年后预测中的趋势行为会减弱，预测变为常数。取决于要预测的序列结构，在选择预测方法时请牢记这些因素。




## 第6章：对季节性序列进行指数平滑预测

- 6.1 季节性指数平滑 ....................................55
- 6.2 使用 Winters 方法进行季节性预测 ................56
- 6.3 预测美国公民在丹麦酒店的过夜住宿数量 ....57
- 6.4 使用 PROC ESM 进行加法季节性指数平滑预测 ....61
- 6.5 使用 Winters 方法预测美国零售电子商务................63
- 6.6 使用 PROC ESM 预测电子商务的相对重要性 ............67
- 6.7 使用 PROC ESM 中的变换预测电子商务的相对重要性 ....................................70

### 6.1 季节性指数平滑

季节性因素可以纳入基于指数平滑方法的预测中，方法是扩展指数平滑背后的基本思想，以允许季节性行为。在本节和下一节中，这些方法在理论上进行了概述。随后的章节专门介绍各种示例。这些示例涵盖了许多实际应用，展示了 SAS 过程（如 PROC ESM）提供的功能。

季节性通过引入一个新的乘法季节性因子纳入指数平滑，从而使假设的真实水平为 \(\overline{X}_t \times S_t\)。月度数据的季节性因子 \(S_t\) 取决于月份，索引 \(t\) 可以反映每年五月的一个恒定值。因子 \(\overline{X}_t\) 被视为时间序列在剔除任何季节性后的水平。季节性因子在 1 附近变化，除了月度结构外，不解释实际水平的任何其他内容。为了扩展模型，这些季节性因子变得更加灵活，通过一种与指数平滑形式相同的机制让它们随时间变化。因此，必须引入一个额外的索引，使得 \(S_u(May)\) 表示五月的季节性因子，该因子根据截至时间索引 \(u\) 的时间序列知识计算得出。

使用此表示法，最新观测值 \(X_T\) 之后的预测变为

```
\(\hat{X}_{T+h} = \overline{X}_T \times S_T(May)\)
```

其中时间索引 T + 1 对应五月。

假设 \(t\) 对应五月，水平 \(\overline{X}_t\) 的值通过与指数平滑类似的公式计算

```
\(\overline{X}_t = \alpha \frac{X_t}{S_{t-12}(May)} + (1 - \alpha)\overline{X}_{t-1}\)
```

其中 \( S_{t-12}(May) \) 是五月的季节性分量，仅使用截至时间 t - 12 的观测值计算得出。该公式是对季节性调整后序列 \( \frac{X_t}{S_t} \) 进行简单指数平滑。

同样，当时间索引 t 为五月时，当前观测值的季节性分量 \( S_{t-12}(May) \) 更新为 \( S_t(May) \)，作为先前定义的值与先前计算的估计季节性因子 \( \frac{X_t}{\overline{X}_t} \)（过去年份五月的值）的加权平均值

\( S_t(May) = \omega \frac{X_t}{\overline{X}_t} + (1 - \omega) S_{t-12}(May) \)。

这再次是指数平滑基本思想的应用，这次应用于过去年份五月的估计季节性因子序列 \( \frac{X_t}{\overline{X}_t} \)。对于加权平均，应用了一个新的权重 \( \omega \)，因为季节性的变化可能与水平和趋势的变化不同。接近 0 的 \( \omega \) 值对应于缓慢变化的季节性模式。接近 1 的 \( \omega \) 值对应于非常不稳定的季节性结构。

季节性分量的初始值通常推导为系列中前两个五月的比率除以前 24 个观测值的总体平均值。在观测期包含许多季节性周期的带有季节性的序列中，预测最为可靠。

如果包含趋势，真实水平 \( \overline{X}_t \) 可以轻松替换为通过对季节性调整后观测序列 \( \frac{X_t}{\overline{X}_t} \) 进行双重指数平滑得到的计算真实水平。三重平滑也可以以同样的方式应用。

在 PROC ESM 中，季节性平滑参数与其他平滑参数一起通过最小化观测期内预测误差平方和来估计，如第 5.10 节所述。

另一种可能性是通过使用由 \( \overline{X}_t + S_t \) 定义的加法季节性结构来阐述相同的想法。如果应用此加法版本，则存在精确的移动平均表示，置信限随后易于计算，如第 5.7 节所述。在乘法公式中，不存在这样的表示，置信限是使用近似表示计算的。

### 6.2 使用 Winters 方法进行季节性预测

Holt 的线性指数平滑公式可以与季节性指数平滑的想法相结合。这可以通过在线性平滑算法中使用更新公式，不针对原始序列 \( X_t \)，而是针对季节性调整后序列 \( \frac{X_t}{S_t} \) 来轻松实现，其中 \( S_t \) 是季节性因子。参见第 6.1 节。考虑月度数据并如第 6.1 节一样思考五月，更新方程变为

\(\tilde{X}_t = \alpha \frac{X_t}{S_{t-12}(May)} + (1-\alpha)(\tilde{X}_{t-1} + b_{t-1}),\)

\(b_t = \gamma(\tilde{X}_t - \tilde{X}_{t-1}) + (1-\gamma)b_{t-1}\)

和

\(S_t(May) = \omega \frac{X_t}{\tilde{X}_t} + (1-\omega)S_{t-12}(May).\)

此乘法版本又可以轻松修订为加法版本，方法是用 \(X_t - S_t\) 替换 \(\frac{X_t}{S_t}\) 作为时间索引 \(\epsilon\) 处季节性调整观测值的表达式。乘法版本对于大多数具有清晰趋势分量的系列更可取，因为季节性变化是相对于水平的，而不仅仅是加法分量。参见第 6.5 节中的示例。对于没有任何重要趋势的系列，使用 Winters 方法估计趋势分量会带来沿着巧合拟合的无关紧要趋势进行误导性预测的风险。在这种情况下，加法季节性预测程序更可取，如第 6.4 节所示。

所有此类程序都以 Winters，或 Holt 和 Winters 命名；参见 Harvey (1984)。通常强调预测方法包含三个参数的观点，该方法被称为“Winters 三参数方法。”

### 6.3 预测美国公民在丹麦酒店的过夜住宿数量

在本节中，美国公民在丹麦停留的月度夜晚数量被用作具有季节性结构的时间序列自动预测的示例。该数据系列由丹麦官方统计局提供，基于酒店的报告。当酒店过夜住宿系列作为月度时间序列观测时，会出现明显的季节性模式。夏季月份有大量游客，而冬季月份较少的过夜住宿主要由商务旅行主导。

该系列从 1992 年 1 月观测到 2010 年 5 月，总共 221 个观测值。该系列中存在一些异常值，可能是由于重大会议和政治场合造成的。该系列使用 SGPLOT 过程在图 6.1 中绘制。程序 6.1 还提供了一年内变化的更详细图表，图 6.2。从实际目的来看，时间序列的水平可以被视为恒定，这并不排除在较短年份跨度内存在轻微系统趋势的可能性。季节性模式非常明显，并且几乎年复一年保持不变，即使存在一些不规则情况。这些不规则情况可以被视为异常值，尤其是 2009 年 12 月的观测值，这可能是由于哥本哈根举办了一场甚至美国总统参加的大型国际会议所致。




### 程序 6.1 绘制过夜住宿时间系列

```
PROC SGPLOT data=sasts.hotel;
series x=date y=number_of_nights/markers;
xaxis values=('1jan92'd to '1jan11'd by year);
run;
quit;

PROC SGPLOT data=sasts.hotel;
series x=month y=number_of_nights/markers group=year;
xaxis values=(1 to 12 by 1);
where year<2010 and year>2006;
run;
quit;
```

### 图 6.1 美国公民在丹麦酒店的过夜住宿次数

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_66_0.png)

### 图 6.2 每月过夜住宿次数的季节性结构

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_67_0.png)

在 PROC ESM 中，可通过多种方法生成此季节性时间系列的预测。一种简单的可能性是乘法季节性指数平滑方法，其预测生成方式与第 6.1 节所述简单方法完全相同。该方法通过程序 6.2 中的选项 method=multseasonal 获得。过程中的选项指示将估计的平滑参数写入输出窗口，并在 ODS 图形系统中生成所有相关图表。

### 程序 6.2 在 PROC ESM 中应用乘法指数平滑

```
ods graphics;
PROC ESM data=sassts.hotel print=estimates plot=all lead=24;
id date interval=month ;
forecast number_of_nights/method=multseasonal;
run;
ods graphics off;
```

在此代码中，系列的时间索引在 ID 语句中指定，季节性通过选项 interval=month 指定。选项 lead=24 指定要生成的预测数量。默认值为 lead=12。

平滑算法的权重参数估计值在过程输出中打印（输出 6.1）。此打印选项必须在程序 6.2 的过程调用中指定，因为 PROC ESM 默认不生成打印输出。估计值为 α = 0.11 和 ω = 0.53。根据报告的标准误差判断，这些估计值相当精确，以至于即使估计值 α = 0.11 也是显著为正的。权重 α = 0.11 接近 0，这表明该系列具有相当恒定的水平，因此即使是非常旧的观测值也包含关于当前水平的信息。季节性权重参数 ω = 0.53 与 0 有显著差异，因此允许季节性结构变化。然而，由于该值也远小于 1，季节性因子并非极端波动，而是仅适度变化。

### 输出 6.1 PROC ESM 的平滑参数估计值

乘法季节性指数平滑参数估计值

| 参数 | 估计值 | 标准误差 | t 值 | Pr > \|t\| |
|---|---|---|---|---|
| 水平权重 | 0.11378 | 0.01531 | 7.43 | <.0001 |
| 季节性权重 | 0.52914 | 0.04715 | 11.22 | <.0001 |

### 图 6.3 在 PROC ESM 中通过季节性指数平滑预测过夜住宿次数

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_68_0.png)

预测简单地构成了观测期内季节性模式的延续。因此，它们似乎是对未来值的现实预测。图 6.3 中的置信限随着预测期限的增加而扩大。这是因为它们的定义类似于 ARIMA 模型中的定义，包括差分操作。（参见第 7.5 节。）这意味着对于较大的预测期限，预测误差会累积，这对于包含趋势且偏离趋势似乎持续存在的时间系列来说是自然的。对于此实际系列，不存在趋势，而稳步增加的预测限似乎具有误导性。下一节介绍了 PROC ESM 的过程调用，提供了更现实的预测限。

### 图 6.4 过夜住宿次数一步先行预测的残差图

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_69_0.png)

### 6.4 使用 PROC ESM 进行加法季节性指数平滑预测

PROC ESM 还提供观测期内误差结构的图表。参见图 6.4，该图由程序 6.2 生成。总体情况是，误差符号中没有系统性变化，但存在大量显著的异常值。如前所述，这些异常值可能是由于有大量美国参与者的重大科学或政治会议造成的。

此系列没有趋势行为或水平转移，且每年的季节性变化绝对大小相同。这意味着季节性成分可以指定为加法而非乘法，因为与水平成比例的季节性概念对于此系列无关。指数平滑的加法版本通过 FORECAST 语句中的选项 method=addseasonal 获得，如程序 6.3 所示。

### 程序 6.3 使用 PROC ESM 应用加法季节性指数平滑

```
ods graphics;
PROC ESM data=sassts.hotel print=estimates plot=all lead=24;
id date interval=month;
forecast number_of_nights/method=addseasonal;
run;
ods graphics off;
```

该算法的加法版本给出的预测与第 6.3 节应用的乘法季节性平滑方法几乎相同，但置信限更窄，如图 6.5 所示。预测此系列时，加法版本比乘法版本更合适，因为此系列完全没有趋势。依赖乘法季节性结构的方法适用于存在明显水平转移的系列，例如由于通货膨胀而价格上涨的价格系列或没有明确水平的销售系列。第 6.6 节中的系列是乘法结构为正确选择的系列示例。

### 图 6.5 在 PROC ESM 中使用加法指数平滑预测过夜住宿次数

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_70_0.png)

图 6.6 展示了由 Winters 方法的加法版本生成的三年预测，起始点每四年一个。该图由 SAS 宏绘制，该宏多次应用 PROC ESM。如图 6.6 所示，加法方法至少可提供三年先期的有用预测，因为系列中的季节性结构相当恒定。即使出现微小水平转移，也不存在系统性趋势。

### 图 6.6 无趋势的过夜住宿次数预测

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_71_0.png)

### 6.5 使用 Winters 方法预测美国零售电子商务

本节预测美国零售部门的季度观测值。重点是消费者在电子商务上的支出，使用季度数据。该数据由美国人口普查局发布，作为从 1999 年第四季度开始、至 2010 年第一季度结束的系列。首先，将每年的实际电子商务价值视为图 6.7 所示的系列。季节性很明显，每年第四季度销售额较大。总体情况是明显的上升趋势，这对于以美元计价的系列来说，由于通货膨胀以及美国零售部门电子商务日益普及，是自然而然的。在观测期内，趋势也可能是线性的。然而，自 2008 年第三季度以来，趋势已中断，零售销售保持不变，甚至在下降。这种下降可能由金融危机解释。危机期间季节性模式似乎不稳定。

### 图 6.7 美国电子商务价值

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_72_0.png)

程序 6.4 中的代码用于预测 2008 年和 2009 年的电子商务，并假设未发生危机。数据集中的最后一项观测值为 2010 年第一季度。通过在 SAS 代码中指定选项 back=9，预测仅使用截至 2007 年第四季度的观测值生成。ID 语句指定时间索引变量（date），选项 interval=quarter 指定季节性周期的长度。预测通过使用 Winters 方法计算，该方法同时包含线性趋势和乘法季节性成分。要使用 Winters 方法，请在过程语句中指定选项 method=winters，如程序 6.4 所示。

### 程序 6.4 在 PROC ESM 中应用 Winters 方法预测美国电子商务价值

```
ods graphics;
PROC ESM data=sasasts.E_commerce print=estimates
   plot=(MODELFORECASTS ERRORS) back=9 lead=20;
   id date interval=quarter ;
   forecast E_commerce/method=winters;
run;
ods graphics off;
```





### 图 6.8 使用 PROC ESM 中的 Winters 方法从 2007 年开始预测美国电子商务

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_73_0.png)

在截至 2007 年的观察期内，图 6.8 显示，第四季度的峰值由预测很好地拟合，即使从第三季度到第四季度的绝对跳跃在增加。这一结果支持选择乘法季节性描述，与第 6.4 节中的示例形成对比。

图 6.8 中的预测是基于截至 2007 年第四季度的观察生成的。预测期为 2008 年和 2009 年，在这些年份中，预测值远高于实际销售观测值。如前所述，这些预测误差可以被视为金融危机的影响。在此情况下，观测序列由清晰的线性趋势主导，该趋势由 Winters 方法提取并延续到预测期。预测在 SAS 代码中通过选项 lead=20 绘制了长达五年的预测范围。函数形式由非常严格的季节性成分主导，第四季度的零售销售额很大。这种预测方法的一个重要特征是，季节性成分随着零售销售水平的提高而增加，这是由于趋势成分的作用。对于此数据集，自然期望季节性是相对的而非绝对的。例如，第四季度的销售额比第三季度高 10%，而不是固定金额，例如无论销售水平如何都高出十亿美元。

观察期内的预测误差方差相当小，预测限值（默认情况下为 95%）相当窄。这些窄限值表明预测是可靠的。长期预测的置信限值会变宽，但以一种看似合理的方式。预测性能不佳是由于条件变化，而使用仅将历史数据作为唯一信息的技术程序无法猜测这些变化。因为观察期内与一步先行预测的偏差非常小，置信限值很窄，绝对无法指示不久的将来会出现危机。

由选项 print=estimates 写入输出窗口的参数显示在输出 6.2 中。它们都在 0.5 左右，这意味着各组件的计算几乎对过去值和最近观测值赋予相等的权重。

### 输出 6.2 使用 PROC ESM 中的 Winters 方法估计的参数

| 参数 | 估计值 | 标准误 | t 值 | 近似 Pr > \|t\| |
|---|---|---|---|---|
| 水平权重 | 0.54805 | 0.08436 | 6.50 | <.0001 |
| 趋势权重 | 0.41988 | 0.13571 | 3.09 | 0.0042 |
| 季节权重 | 0.47184 | 0.11908 | 3.96 | 0.0004 |

在图 6.9 中，序列是使用最后一个观测值（即 2010 年第一季度）作为基础进行预测的。这只需从过程语句中删除选项 back=9 即可完成。在一定程度上，危机期间的预测适应了新情况，因此预测几乎等于观测值。然而，在 2009 年第三和第四季度，预测误差很大。预测误差的方差较大，因此置信限值比仅应用危机前信息的图表宽得多。

2010 年剩余季度及随后年份的预测基本上与基于 2007 年的预测形式相同，存在严格的季节性模式和上升趋势。根据这些图表判断，危机导致电子商务上升趋势暂时停滞。在此中断后，预测上升趋势将继续，这很可能是事实。中断趋势的影响也体现在 2012 年电子商务总值的预测中，该值在 50,000 万美元左右波动，而当 2007 年作为基础时，预测值约为 60,000 万美元。

### 图 6.9 从最后一次观测预测电子商务

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_74_0.png)

使用整个时间序列作为基础由 PROC ESM 估计的参数显示在输出 6.3 中。它们远高于仅使用危机前观测值估计时的值。这意味着各组件的计算对过去值赋予的权重较少相等，而对最近观测值赋予的权重大得多。季节性组件的权重参数非常大，因为估计值 0.999 是该参数的最大可能值（该参数被限制在 1 以内）。这个大值必然是由于危机期间的波动行为，预测方法试图适应一种过去经验用处不大的新情况。

### 输出 6.3 PROC ESM 对 Winters 方法参数的估计

| 参数 | 估计值 | 标准误 | t 值 | 近似 Pr > \|t\| |
|---|---|---|---|---|
| 水平权重 | 0.76377 | 0.07527 | 10.15 | <.0001 |
| 趋势权重 | 0.70522 | 0.21331 | 3.31 | 0.0020 |
| 季节权重 | 0.99900 | 0.43346 | 2.30 | 0.0266 |

### 6.6 使用 PROC ESM 预测电子商务的相对重要性

接下来，预测电子商务相对于总零售销售额的序列。该序列在图 6.10 中绘制。主要事实是，它从 2000 年左右的 1% 稳步增加到 2010 年约 4%。电子商务的相对重要性似乎不受金融危机影响。该序列被视为分数序列而非百分比序列，因为该序列将在第 6.7 节中进行转换。

### 图 6.10 电子商务的相对重要性

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_75_0.png)

在此示例中，图 6.11 中预测形成的曲线中的季节性在观察期似乎从相当平滑的正弦曲线变为锯齿状曲线。季节性组件的这种变化由估计参数反映；参见输出 6.4。季节权重参数被估计为最大值 0.999。然后，算法对季节性组件的最近观测值赋予全部权重，忽略过去值。水平参数也使用高权重进行估计，这可能是水平组件不稳定的指标。趋势估计中的权重尽可能低，为 0.001，这表明趋势完全固定，如序列图所示。

### 输出 6.4 PROC ESM 对 Winters 方法参数的估计

| 参数 | 估计值 | 标准误 | t 值 | 近似 Pr > \|t\| |
|---|---|---|---|---|
| 水平权重 | 0.63408 | 0.09984 | 6.35 | <.0001 |
| 趋势权重 | 0.00010000 | 0.02166 | 0.05 | 0.9634 |
| 季节权重 | 0.99900 | 0.32822 | 3.04 | 0.0042 |

### 图 6.11 预测美国零售业中电子商务的相对重要性

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_76_0.png)

尽管图 6.12 所示的观察期内拟合度和预测误差图未显示系统性行为的迹象（这可以被视为改进预测的明显可能性），但该图显示残差中存在一些异方差性。最近几年的预测误差在数值上较大，这影响了计算这些预测置信限值所基于的假设。在第 6.7 节中，该问题将进一步讨论，并应用自然变换的解决方案。

### 图 6.12 相对电子商务一步先行预测的预测误差

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_77_0.png)

即使从统计学角度来看，由于方差增加，拟合度存疑，但预测是成功的，如图 6.13 所示。图 6.13 中的预测是在三个不同的起始时间生成三年预测范围的。与实际观测值相比，预测是精确的。此外，序列稳步上升的趋势与季节结构的类似增加相结合，因此最新年份的季节性波动幅度远大于观察期初期。这一点清楚地反映在预测与实际观测值吻合良好中。

此图表明，PROC ESM 应用的这种预测方法非常灵活，能够适应变化的情况。更标准的统计建模通常依赖于稳定情况的假设，例如平稳时间序列的正式定义。就实际目的而言，PROC ESM 提供的灵活性似乎使进一步的统计分析变得多余。





### 6.7 使用 PROC ESM 中的转换预测电子商务的相对重要性

### 图 6.13 使用 Winters 方法预测电子商务的相对重要性

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_78_0.png)

对于该数据系列，显然乘法公式优于加法公式。在该系列中，季节性变化在系列水平也上升的观察年份中增加，因此该系列中的季节性与系列水平成正比。但在理论上，乘法公式是否最优并不明显，因为该系列按分数定义，其值在 0 到 1 之间。这可能是错误图中出现异常的原因，如第 6.6 节所述。

在营销理论中，建模新产品市场份额时常应用逻辑曲线。逻辑曲线的值在 0 到 1 之间。其两端趋近 0 和 1 时较为平缓，而在分数值接近一半时曲线较为陡峭。对于该分数系列，系列早期（电子商务占总零售销售额百分比较低时）的季节性会因转换而增加。然而，对于较大的百分比，季节性会降低，从而使转换后系列的季节结构更加稳定。这种季节结构更容易被预测方法捕捉。

使用 Winters 方法进行预测要求系列严格为正。如果分数小于一半，逻辑转换会产生负转换值。逻辑转换不能直接与 Winters 方法结合使用，而 Winters 方法正是适用于具有明显趋势和季节性的该系列的正确选择。出于此原因，对系列进行了重新定义，并应用了常规零售销售系列。该系列简单定义为 1 减去电子商务占总零售销售额的比率。该系列在观察期间从 99% 下降到 96%。该系列由程序 6.5 分析。

### 程序 6.5 使用 PROC ESM 中的转换设施进行预测

```
ods graphics;
PROC ESM data=sasets.E_commerce print=estimates
  plot=(MODELFORECASTS ERRORS) lead=20 ;
  id date interval=quarter ;
  forecast Relative_Conventional_Commerce / method=winters
    transform=logistic alpha=0.2;
  run;
ods graphics off;
```

为了查看转换的效果，预测在图 6.14 中绘制，时间跨度长达五年。对于如此长的时间跨度，置信限度较宽。因此，通过选项 alpha=0.2 将其缩小到 80% 置信水平。

### 图 6.14 使用逻辑转换预测常规零售销售的百分比

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_79_0.png)

### 图 6.15 残差直方图

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_80_0.png)

如图 6.15 所示，误差分布呈左偏，反映出观察到的比率相当接近其上限 1。默认情况下，即使应用了某种转换，预测也计算为未来值分布的均值。在误差分布偏斜的情况下（如本例，常规贸易份额不能超过 1，但至少在理论上可能远低于均值），这可能会产生误导。出于此原因，实际预测并未置于置信区间的中间，而是置于一个过低的值。PROC ESM 提供的另一种可能性是，使用预测分布的中位数而非均值作为实际预测。要应用中位数，请在 FORECAST 语句中指定 median 选项。将图 6.16 中使用的此方法与图 6.14 中的期望值方法进行比较表明，图表之间的唯一区别在于预测在置信区域中的位置。如图 6.16 所示，当应用中位数时，预测置于区域的上部，置信水平变得偏斜。

### 图 6.16 按中位数预测转换后的系列

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_81_0.png)

输出 6.5 显示了估计的平滑参数。趋势估计的权重参数实际上等于 1，这意味着趋势是使用最后一个观察值得出的，并拒绝过去值提供的信息。在某种程度上，这一结论也适用于季节性分量估计中的权重。然而，这些权重参数的估计标准差相当大，因此根据报告的估计结果，值更接近 0 也可能同样有效。

### 输出 6.5 PROC ESM 对 Winters 方法参数的估计

| 参数 | 估计值 | 标准误 | t 值 | 近似 Pr > |t| |
|---|---|---|---|---|
| 水平权重 | 0.63609 | 0.05596 | 11.37 | <.0001 |
| 趋势权重 | 0.99900 | 0.20370 | 4.90 | <.0001 |
| 季节权重 | 0.86928 | 0.21652 | 4.01 | 0.000 |

转换似乎对短期预测没有实际意义，但对长期预测很重要。在这个特定示例中，观察到的数据系列和常识直觉都预测，预测应包含明显的下降趋势，因为人们认为电子商务的相对重要性在预测期间也将增加。在展示多年预测时，指定非对称置信限度的可能性很有用。预测者可以获得合理的限度，并避免严格为正系列出现负值。在此示例中，预测者可以避免比率高于 1。

在实践中，这种逻辑转换很少应用；而是使用对数转换。通过使用选项 transform=log 很容易实现，这至少会导致正的下限置信限度，从而避免长期预测中反直觉的负置信限度。在此示例中，一个优势是误差项的非恒定置信限度，如图 6.17 所示。对于该上界有界的系列，当其值接近边界时，只能适度变化，这是自然的。这种限制是因为在该观察系列的头几年，相对常规零售销售额非常接近 1。随着常规销售份额的下降，允许的变化增加，从而导致预测误差的置信带增加。参见图 6.17。

### 图 6.17 由于转换而导致置信限度增加的残差

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_82_0.png)

## 第 7 章：指数平滑与参数化模型

- 7.1 表示为自回归的指数平滑 ........................75
- 7.2 自回归模型............................................................76
- 7.3 拟合自回归模型......................................................77
- 7.4 自相关 ......................................................................78
- 7.5 ARIMA 模型...........................................................................79
- 7.6 在 SAS 中估计 Box-Jenkins ARIMA 模型...................................81
- 7.7 使用 PROC VARMAX 中的拟合 ARMA 模型预测生育率 ...........82
- 7.8 使用 PROC ESM 预测瑞士商业指标 ....................86
- 7.9 使用 PROC VARMAX 拟合瑞士商业指标模型........90

### 7.1 表示为自回归的指数平滑

使用指数平滑构建的预测采用非常简单的算法。事实上，在计算机可用之前，这些预测很容易手工计算。经验通常表明，指数平滑程序的预测性能与更精细、更复杂的方法一样好。因此，它们仍然被频繁使用。

指数平滑程序将预测定义为先前观察值的加权平均，这往往会给最近的观察值赋予最大权重。即使这种精确公式在所有情况下都不存在，在实践中，预测也可以由这样的加权平均密切近似。

例如，简单指数平滑递归定义平滑值为：

```
\(\bar{X}_t = (1-\alpha)\bar{X}_{t-1} + \alpha X_t\)
```

这可以轻松迭代为

```
\(\begin{aligned} \bar{X}_t &= (1-\alpha)\big((1-\alpha)\bar{X}_{t-2} + \alpha X_{t-1}\big) + \alpha X_t = ... \\ &= \sum_{j=0}^{t-2} \alpha(1-\alpha)^j X_{t-j} + (1-\alpha)^{t-1} X_1 \end{aligned}\)
```

因为初始化为 \(\bar{X}_1 = X_1\)。请注意，权重系数之和为 1，这将平滑分量定义为当前和过去观察值的真正加权平均。





最后一次观测的水平估计值 \(\bar{X}_T\)（用于所有预测 horizon \(l\)）表示为观测期内时间序列值的显式平均值，如下所示：

```
\(\hat{X}_{T+l} = \bar{X}_T = \sum_{j=0}^{T-2} \alpha(1-\alpha)^j X_{T-j} + (1-\alpha)^{T-1} X_1\)
```

大多数其他指数平滑方法的预测也采用相同形式，通常可表述为

```
\(\hat{X}_{T+l} = \sum_{j=0}^{T-1} \Pi_j X_{T-j}\)
```

其中系数 \(\Pi_j\) 之和为 1。这些系数是平滑参数 \(\alpha\)（季节性指数平滑情况下也是 \(\alpha\)）的指数衰减函数。这就是将所有这些方法命名为“指数平滑”的原因。

指数平滑是将自回归时间序列模型拟合到数据的一种变体。这些模型中的一些将在后续章节中讨论。

### 7.2 自回归模型

阶数为 \(p\) 的自回归模型，记作 AR(\(p\))，形式如下

```
\(X_t = \mu + \sum_{j=1}^p \phi_j (X_{t-j} - \mu) + \varepsilon_t\)
```

参数 \(\mu\) 是序列的均值，但可以用时间索引的线性函数来替代，以便在模型中纳入趋势。余项 \(\varepsilon_t\) 构成一组期望值为 0 的独立随机变量序列。这种形式的序列也称为白噪声序列。该模型描述的是序列的过去值包含关于序列未来值信息的序列。

AR(\(p\)) 模型中的预测通过以下方式对 horizon \(l = 1, 2, 3 \dots\) 递归推导：

```
\(\hat{X}_{T+l} = \mu + \sum_{j=1}^p \phi_j \left( \hat{X}_{T+l-j} - \mu \right)\)
```

其中，对于 \(l \le j\)，当然会使用实际观测值 \(X_{T+l-j}\)。

参数值 \(\phi_j > 0\) 适用于许多时期内均值偏差符号相同的序列。在回归分析中，这通常表示为正自相关。一个简单的例子是冰淇淋销售。在炎热天气期间，销售可能高于预期；在寒冷天气期间，销售可能低于预期。这种行为与余项之间独立性的标准假设相冲突，并且在缺少某些重要解释变量（例如冰淇淋示例中的室外温度）的统计模型中，这通常被视为模型缺陷。

参数值 \(\phi_j < 0\) 描述的是具有锯齿状行为的序列，即均值的正偏差后跟负偏差。在销售序列中，劳动力市场冲突可能会导致某个月销售下降，但只是将其推迟到下个月。结果，两个月的总销售额保持不变。

事实上，这种自回归模型的定义可以生成许多可能的结果，例如业务周期。第 7.9 节的数据示例仅展示了这些可能性中的一小部分。更彻底的理论阐述超出了本书的范围。这里的要点是，拟合此类参数化模型是为序列构建真实统计和计量经济模型的第一步。

上述自回归模型的表述对应于假设序列存在均值的情况。因此，这些模型对于水平变化的序列（例如许多股票市场序列）无用。在这些情况下，通常可以将一阶差分序列 \(\nabla X_t = X_t - X_{t-1}\) 视为具有常数均值。如果序列由线性趋势主导，则一阶差分围绕斜率参数变化，差分序列同样具有常数均值。

自回归模型可以针对差分序列制定。该技术甚至可以进一步推广，例如再次对差分序列进行差分，或应用第 7.5 节中描述的季节性差分。结果，你会得到非常成功的模型。通过这种方式，自回归建模具有广泛的应用范围。

### 7.3 拟合自回归模型

参数 \(\mu\) 和 \(\varphi_j\) 可以通过最小化残差平方和来估计

```
RSS_p = \sum_{t=p+1}^T \left( X_t - \mu - \sum_{j=1}^p \varphi_j (X_{t-j} - \mu) \right)^2
```

对于月度数据，p 的值应至少为 12，最好为 13，以考虑季节性。

此程序的缺点是，由于参数数量可能相对观测值数量相当大，因此参数估计存在一定的不确定性。然而，许多自回归参数 \(\varphi_j\) 通常不显著，考虑到这一点可以减轻估计负担。可以检验估计的自回归参数 \(\varphi_j\) 是否为 0。通过这种方式，你可以通过应用统计检验来确定滞后阶数 p 的值。

另一种可能性是应用一些最佳拟合的自动准则并推导出最优模型。此类准则包括对小误差方差的奖励，但由于每个参数都会减少残差平方和，仅仅最小化平方和会导致参数过多。为了避免参数过多，会在准则中添加对额外参数的“惩罚”。

常用的准则是赤池信息量准则（AIC）和施瓦茨贝叶斯准则（SBC）。这些准则基于观测时间序列的长度（由 T 表示）、估计中使用的观测数量以及拟合的自回归模型阶数（由 p 表示），定义如下

```
AIC = 2p + T \log(RSS_p)
```

和

```
SBC = p \log(T) + T \log(RSS_p)
```

在大多数实际情况下，惩罚项（第一项）对 SBC 比对 AIC 更严厉，因为所有时间序列的 log(T) > 2。通过自动查找 AR(p) 模型的阶数 p 然后使用估计参数进行预测的方法称为逐步自回归（STEPAR）。

该程序可以在许多方面进行改进和扩展。它可以被视为时间序列统计模型构建过程的起点，而不是易于使用的黑盒程序。参数化时间序列分析的经典参考文献是 Box And Jenkins (1972)。

### 7.4 自相关

独立性假设的违反可以视为观测期内预测误差的简单图。本节简要介绍自相关函数，用于两个目的。首先，预测误差序列的自相关构成了调查误差是否以系统方式行为的基础，这表明预测方法不充分。其次，观测时间序列的自相关函数可用于研究其行为并为序列识别合适的统计模型。

k 阶自相关定义为时间序列值与 k 个时期时间滞后之间的相关性。为了从理论上验证此类定义，假设序列是平稳的，以便相关系数不依赖于时间点而仅依赖于时间滞后 k。对于观测时间序列，此自相关通过以下方式估计

```
r_k = \frac{\sum_{t=k+1}^T (X_t - \bar{X})(X_{t-k} - \bar{X})}{\sum_{t=1}^T (X_t - \bar{X})^2}
```

其中 \(\bar{X}\) 表示观测序列的平均值。即使理论自相关没有意义，也可以计算这种经验自相关。这些估计的自相关定义了 Box and Jenkins (1972) 过程中拟合 ARIMA 模型的方法，用于将 ARIMA 模型拟合到观测时间序列。

计算的预测误差序列自相关通常用于验证预测程序。如果预测误差中存在某种依赖性，可以利用这种依赖性来改进预测，因为这些依赖性被视为与零显著不同的自相关。对于预测误差，重要的是确定这些自相关是否接近零。你可以通过简单查看自相关图来以图形方式做到这一点。更明确的检验程序依赖于自相关方差最多为 T^-1 的结果，但存在更精确的公式。另一种可能性是将计算的自相关平方和定义为检验统计量，可将其用作卡方检验统计量。在第 7.8 节的示例中，自相关函数应用于预测方法的验证，但更高级的检验超出了本书的范围。有关 SAS 框架内时间序列的更多信息，请参见 Brocklebank and Dickey (2003)。





### 7.5 ARIMA 模型

第5.6节讨论的指数平滑方法的所有移动平均表示都是过去预测误差的级数。这些表示的形式为

$$X_t = \sum_{i=0}^{\infty} \psi_i \epsilon_{t-i}, \quad \psi_0 = 1$$

但求和中仅包含有限个项，对应于观测时间序列的长度。项 \(\epsilon_t\) 被视为一组独立同分布的余项，均值为0。在求和中仅包含有限个项（例如 \(q\)）的情况下，该模型表示为 MA(q)。该模型通常写成如下形式

$$X_t = \theta_0 + \epsilon_t - \theta_1 \epsilon_{t-1} - ... - \theta_q \epsilon_{t-q}$$

其中参数 \(\theta_0\) 是均值。余项，即预测误差 \(\epsilon_t\)，可被视为观测值 \(X_t\) 中的意外部分。这可用于移动平均模型的直观解释，因为这些余项的过去值可能轻易影响时间序列的未来值。

与自回归模型类似，移动平均模型可在差分后应用于时间序列。当将 MA(1) 模型拟合到一阶差分序列时，得到的模型具有清晰的解释。如果从时间 \(t-2\) 到时间 \(t-1\) 的变化出乎意料地高（意味着 \(X_{t-1} - X_{t-2}\) 为正，这是由于正误差项 \(\epsilon_{t-1}\) 所致），那么你预期差值 \(X_t - X_{t-1}\) 将为负，如项 \(-\theta_1 \epsilon_{t-1}\) 所预测（假设 \(\theta_1\) 为正）。如果观测到的序列是某种必须发生但时间不固定的活动，这通常是这种情况。一个农业例子是被宰杀的猪的数量。这个数量可能每月都有变化，但由于每只动物都必须被宰杀，某月数量多会导致次月可供宰杀的动物减少。

结果表明，简单指数平滑可以表示为一阶差分序列的 MA(1) 模型，参数为 \(\theta_1 = 1 - \alpha\)。这是因为表达式

$$X_t - X_{t-1} = \epsilon_t - (1-\alpha)\epsilon_{t-1}$$

或等价地

$$X_t = X_{t-1} + \epsilon_t - (1-\alpha)\epsilon_{t-1}$$

递归应用后变为表达式

$$X_t = X_{t-2} + \epsilon_{t-1} - (1-\alpha)\epsilon_{t-2} + \epsilon_t - (1-\alpha)\epsilon_{t-1} = \epsilon_t + \alpha \epsilon_{t-1} - (1-\alpha)\epsilon_{t-2} + X_{t-2}$$

$$= ...$$

$$= X_1 + \epsilon_t + \sum_{i=2}^{t-1} \alpha \epsilon_i.$$

该表达式与第5.6节中简单指数平滑得到的展开式相似。

同样，双指数平滑可以解释为对二阶差分序列应用的二阶移动平均模型，二阶差分序列是差分序列的差分序列。

移动平均模型类可与季节性分量结合，创建更复杂的模型，广泛应用于表现出季节性的序列。一种常应用于季节性时间序列的模型是所谓的航空公司模型（Airline Model），Box 和 Jenkins (1972) 曾将其著名地应用于航空公司乘客时间序列。SAS 文档中经常提到航空公司模型。它具有乘积形式，同时包含季节性差分和普通差分，并表达为后移算子中的多项式。请记住，后移算子 B 定义为

$B X_t = X_{t-1}$

$B^{12} X_t = X_{t-12}$

该模型实际上被表述为具有乘积差分结构的序列模型

$Z_t = (1-B)(1-B^{12}) X_t = (1-B-B^{12}+B^{13}) X_t = X_t - X_{t-1} - X_{t-12} + X_{t-13}$

这是通过对一阶差分进行季节性差分得到的。移动平均部分基本具有相同的形式：

$Z_t = (1-\theta_1 B)(1-\theta_2 B^{12}) \varepsilon_t = (1-\theta_1 B - \theta_2 B^{12} + \theta_1 \theta_2 B^{13}) \varepsilon_t = \varepsilon_t - \theta_1 \varepsilon_{t-1} - \theta_2 \varepsilon_{t-12} + \theta_1 \theta_2 \varepsilon_{t-13}$

作为原始序列 $X_t$ 的模型，该模型通常写成：

$(1-B)(1-B^{12}) X_t = (1-\theta_1 B)(1-\theta_2 B^{12}) \varepsilon_t$

这清楚地解释了为什么该模型被称为乘积季节性移动平均模型。该模型在第9章中应用于更高级方法的季节性调整。

进一步的推广是自回归模型与移动平均模型的组合，允许非常一般的自相关结构。这些模型的基本形式是 ARMA(1,1) 模型：

$X_t = \theta_0 + \varphi_1 X_{t-1} + \varepsilon_t + \theta_1 \varepsilon_{t-1}$

在此记法中，均值为

$\mu = \frac{\theta_0}{1-\varphi_1}$

可以在自回归部分和移动平均部分都添加更多项。添加更多项将导致表示为 ARMA(p,q) 的一般模型。如果还应用差分，则该模型类表示为 ARIMA(p,d,q)，其中 d 是应用的差分次数，通常 d = 0 或 d = 1。如果存在季节性因素，则模型表示为 ARIMA(p,d,q) x ARIMA(P,D,Q)，其中我们假设季节周期为 S 个周期。航空公司模型写作 ARIMA(0,1,1) x ARIMA(0,1,1)。有关更多信息，请参见 Box and Jenkins (1972) 和 Brocklebank and Dickey (2003)。

在预测移动平均序列时，未来误差项未知，并预测为其期望值 0，而过去预测误差被假设为已知。因此，MA(q) 过程中的预测在预测步长 l > q 时等于序列的均值。MA(q) 模型中的预测方差增加到上限

$$ \text{var} \left( X_t \right) = \text{var} \left( \epsilon_t \right) \left( 1 + \theta_1^2 + .. + \theta_q^2 \right) $$

且置信限稳定，增加到上限且不会像第5章中许多应用那样爆炸。

如果移动平均模型的阶数为无穷，则预测不是常数，且预测方差是预测步长的递增函数：

$$ \text{var} \left( \hat{X}_{T+l} \right) = \text{var} \left( \epsilon_t \right) \left( 1 + \psi_1^2 + .. + \psi_l^2 \right) $$

该和可能收敛到有限极限。但在包含趋势或差分运算的所有模型中，它趋向于无穷。通常，所有指数平滑程序的移动平均表示也以非常快的速度增加到无穷。

### 7.6 在 SAS 中估计 Box-Jenkins ARIMA 模型

Box 和 Jenkins (1972) 提出的模型，即季节性 ARIMA 模型，是完全指定的统计模型，可以建立似然函数和最大似然估计。然后使用数值方法进行似然比检验，因为估计量没有显式公式。为此，必须知道模型中各因素的确切阶数（p、q 等），因此需要估计包含许多参数的模型。之后，可以通过应用统计检验来确定估计参数的显著性，从而简化模型。

另一种可能性是通过查看序列的描述性措施来识别更具体的模型。为此，使用序列的估计自相关来识别理论上允许相似自相关函数的 ARMA 模型。在确定确切模型后，可以估计参数。之后，必须检查模型拟合度。这是通过查看估计残差过程的自相关函数来完成的。Box 和 Jenkins (1972) 将整个过程作为建立时间序列适当统计模型的一种可能方法提出。

在 SAS 中，整个 Box 和 Jenkins 设置可在 PROC ARIMA 中使用。（有关此 SAS 过程的参考，请参见 Brocklebank and Dickey [2003]。）使用此方法时，您必须决定模型表述或模型拟合，因此必须向分析中添加额外知识。当仅使用自动方法时，无法添加此额外知识，因为黑盒方法根本不需要任何信息，但它们仍试图尽可能做好工作。缺点是该方法要求分析人员具备特殊技能。因此，这些方法未被广泛应用。

20世纪70年代制定的 Box 和 Jenkins 方法论的优势在于不需要太多计算机时间，但今天这一点已失去重要性。现代计算机可以在一秒钟内估计许多模型的参数并选择最佳方法。您可以使用 PROC AUTOREG 来执行此操作，Brocklebank and Dickey (2003) 也对此进行了描述。SAS 还提供带有图形用户界面的产品，可轻松访问 AUTOREG 过程和本书中描述的预测过程。到 SAS 8 版本时，引入了一种新过程 PROC VARMAX，它包含自动模型 ARIMA 拟合的可能性。该过程（其名称源自“带外生变量的向量自回归移动平均模型”）主要用于多变量时间序列应用。它在第7.9节中应用，并在 Brocklebank and Dickey (2003) 中简要讨论。





季节性调整程序的最新版本 PROC X12 还包括自动 ARIMA 模型拟合的可能性。在调整季节性时间序列时，此过程非常有用；参见第 9 章。即使使用季节性调整程序来生成预测似乎有点别扭，PROC X12 给出的预测质量也很高！

### 7.7 使用 PROC VARMAX 中已拟合 ARMA 模型预测生育率

短期预测可以通过自回归或移动平均模型生成，如第 7.5 节所述。为方便起见，这里简要介绍了使用 PROC VARMAX 对丹麦生育率序列应用这些方法。

PROC VARMAX 的设计目的远不止于拟合单变量 ARIMA 模型，因此对于这样一项小任务，其中一些选项可能显得有点多余。在预测环境中，PROC VARMAX 是使用解释变量生成预测的合适 SAS 过程，这些变量可用作感兴趣序列的领先指标。

程序 7.1 中的代码使用无差分的 ARMA 形式模型生成预测。关键在于 MODEL 语句中未为时间序列指定模型。该过程尝试拟合一组标准模型（实际上，所有可能的 ARMA(p,q) 模型，阶数 p ≤ 5 且 q ≤ 5），然后选择最佳模型。您可以选择最佳拟合模型的准则，但默认选择是 AIC。ID 语句和 interval=year 选项在此应用中用处不大，因为时间索引是简单的整数，但 ID 语句是强制性的。OUTPUT 语句使用与其他预测过程相同的语法。

### 程序 7.1 通过 PROC VARMAX 拟合的 ARIMA 模型进行预测

```
ods graphics;
PROC VARMAX data=sasts.fertility plot=forecasts(all);
   id year interval=year;
   model fertility/method=ml;
   output out=out lead=25;
run;
ods graphics off;
```

该过程得出结论，AR(3) 模型是最佳拟合模型。参数和拟合统计量的值在输出 7.1 中给出。参数通过完全最大似然法拟合，如 method=ml 选项所要求。替代方法是最小二乘估计。

### 输出 7.1 PROC VARMAX 拟合模型的详细信息

| 方程 | 参数 | 估计值 | 标准误 | t 值 | Pr > \|t\| | 变量 |
|---|---|---|---|---|---|---|
| 生育率 | CONST1 | 51.77738 | 31.20690 | 1.66 | 0.1002 | 1 |
| AR1_1_1 | | 0.108126 | 0.09580 | 11.29 | 0.0001 | fertility(t-1) |
| AR2_1_1 | | 0.14535 | 0.14354 | 1.01 | 0.3137 | fertility(t-2) |
| AR3_1_1 | | -0.25346 | 0.09354 | -2.71 | 0.0079 | fertility(t-3) |

创新项 fertility 的方差估计值 7667.75295

信息准则
| 准则 | 值 |
|---|---|
| AICC | 8.984744 |
| HQC | 9.02252 |
| AIC | 8.981784 |
| SBC | 9.082291 |
| FPEC | 7957.102 |

预测在输出窗口中打印，并由 ODS 图形系统绘制。通过指定选项 plot=all 可获得更多图表。在程序 7.1 中，仅通过 plot=forecasts(all) 选项选择预测图表。其他图表有助于在更仔细的 Box-Jenkins 分析中检查模型拟合情况。预测图表包括未来观测值的预测图表，以及观测期内观测值和预测值的图表，最后以预测未来值的图表结束。参见图 7.1。

### 图 7.1 使用 PROC VARMAX 中自动识别的模型预测生育率

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_92_0.png)

滞后 1 自回归参数 1.08 接近 1，这表明带有差分的模型可能更合适。要通过对差分序列拟合模型来进行预测，请向 MODEL 语句添加选项 `dif=(fertility(1))`。在此情况下，拟合过程生成一个 AR(2) 模型。默认情况下，模型指定带有常数项，由于超过一百年的观测值总体呈下降趋势，该常数项被估计为负值但不显著。在预测中，差分序列的这个负常数项显示出严格的负趋势，这显然不现实。在带有差分的模型中，常见做法是将常数项以及因此的差分均值设为 0。只需向 MODEL 语句添加选项 `noint`（即“无截距”）。程序 7.2 然后是预测生育率序列差分的最终程序，无需估计任何常数项。生成的模型是一个 AR(2) 模型，其中参数 φ1 不显著，参数 φ2 显著为正但仍然相当小（φ2 = 0.29）。（参见输出 7.7.2。）结果，图 7.2 中的预测几乎形成一条水平线，看起来像图 7.1 中针对原始序列拟合的 AR(3) 模型的预测。尽管差分序列的拟合模型在理论上更合适，但差分序列的拟合模型的预测行为与原始序列的拟合模型相同。

### 程序 7.2 使用 PROC VARMAX 为一阶差分序列寻找 ARMA 模型

```
ods graphics;
PROC VARMAX data=sashelp.fertility plot=forecasts(all) ;
id year interval=year;
model fertility/method=ml dif=(fertility(1)) noint;
output out=out lead=25;
run;
ods graphics off;
```

### 输出 7.2 使用 PROC VARMAX 对一阶差分序列的 ARMA 模型进行估计

| 方程 | 参数 | 估计值 | 标准误 | t 值 | Pr > \|t\| | 变量 |
|---|---|---|---|---|---|---|
| 生育率 | AR1_1 | 0.14986 | 0.093966 | 1.59 | 0.1150 | fertility(t-1) |
| | AR2_1 | 0.29284 | 0.09337 | 3.14 | 0.0022 | fertility(t-2) |

创新项 fertility 的方差估计值 7975.16115

信息准则
| 准则 | 值 |
|---|---|
| AICC | 9.0035 |
| HQC | 9.023143 |
| AIC | 9.002775 |
| SBC | 9.053028 |
| FPEC | 8125.636 |

### 图 7.2 使用程序 7.2 中用户指定的内容对 PROC VARMAX 进行生育率预测

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_93_0.png)

### 7.8 使用 PROC ESM 预测瑞士商业指标

本节将预测瑞士商业指标的月度数据。该指标定期作为经济合作与发展组织（OECD）网页的一部分发布，源于对瑞士企业经济气候的调查。该序列构造为正面回答百分比与负面回答百分比之差。正数对应积极的经济气候，负数表示消极的经济气候。按定义，该序列限制在 -100 到 +100 之间。

该系列在图 7.3 中绘制，从 1966 年 1 月到 2010 年 7 月共有 535 个观测值。总体呈现一条相当平滑的曲线，在略小于 0 的常数值周围波动。观测值的平均值为 -5.9，对应轻度悲观的趋势。20 世纪 70 年代的石油危机和 2008 年秋季的突发金融危机代表了观测期内最悲观的时期，最小值为 -59.5。尽管该系列定义为月度系列，但乍一看数据中并无明显的季节性。

### 图 7.3 月度瑞士商业指标

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_94_0.png)

程序 7.3 中的代码用于从 2008 年 1 月起使用 PROC ESM 通过指数平滑预测商业指标，假设不发生危机。选项 back=31 告诉过程将 2007 年 12 月的观测值视为估计数据系列中的最后一个观测值，并预测随后几个月的商业指标。数字 31 计算为从 2007 年 12 月到 2010 年 7 月的月份数。通过选项 lead=36 得出三年的预测。





### 程序 7.3 使用 PROC ESM 预测瑞士商业指标

```
ods graphics;
PROC ESM data=sashelp.swiss_business_indicator print=estimates plot=all back=31
lead=36;
id date interval=month;
forecast balance/method=simple;
run;
ods graphics off;
```

### 图 7.4 使用简单指数平滑预测瑞士商业指标

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_95_0.png)

如图 7.4 所示，2008 年至 2010 年的预测值远高于实际观测值，且由于金融危机，实际观测值远低于下置信限。预测值通过选项 method=simple 采用简单指数平滑计算得出，但由于这是默认选项，该选项可以省略。预测值形成一条直线水平线，其水平反映了 2007 年底相当良好的经济状况。

观测期内预测值的误差方差相当小，导致图 7.4 中 95% 水平的置信带相当窄。2007 年底得出的预测表现不佳，是由于条件的变化，而这些变化无法预见。

平滑参数（通过选项 print=estimates 写入输出窗口，如输出 7.3 所示）相当大，α = 0.80。这意味着估计水平主要代表当前观测值，对过去值赋予的权重较小。平滑常数的报告标准差 0.03 表明，α 的估计值是一个明显显著的正值，但也显著小于 1，后者将完全从预测函数中忽略历史值。

### 输出 7.3 由 PROC ESM 估计的平滑参数

| 参数 | 估计值 | 标准误 | t 值 | 近似 Pr > \|t\| |
|---|---|---|---|---|
| 水平权重 | 0.80490 | 0.03091 | 26.04 | <.000 |

接下来，通过从程序中简单删除 back=31 选项，以最后一次观测值（2010 年 7 月）为基础对序列进行预测。（参见图 7.5。）2010 年剩余月份及随后年份的预测再次形成一条恒定线，通常等于最新观测值。

### 图 7.5 使用简单指数平滑预测瑞士商业指标

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_96_0.png)

### 图 7.6 瑞士商业指数指数平滑的预测误差

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_97_0.png)

观测期内的预测误差作为 ESM 过程图形输出的一部分进行绘制。（参见图 7.6。）这些误差表明预测存在系统性行为，因为该方法主要通过复制最新观测值来进行预测。数据序列呈平滑曲线形式。持续上升或下降趋势的长期会导致许多连续月份的预测误差符号相同。预测误差的自相关图也表明预测程序可以改进，因为许多自相关值位于置信带之外。（参见图 7.7。）输出中的其他图表也强调了这一点。

但是，请注意，预测误差的滞后 12 自相关对应于该月度序列的年度季节性模式。这不显著。PROC ESM 中的季节预测功能对改进预测没有帮助，将趋势纳入预测的各种方法也被认为不相关，因为商业指标系列按定义限制在一个区间内。在第 7.9 节中，通过 PROC VARMAX 时间序列过程对该系列应用了逐步自回归预测方法。

### 图 7.7 预测误差的自相关函数

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_98_0.png)

### 7.9 使用 PROC VARMAX 拟合瑞士商业指标模型

在本节中，使用 PROC VARMAX（而非 PROC ESM）来生成瑞士商业指标的预测。该过程为 STEPAR 方法使用现代自动模型选择功能，并包括自动选择 Box-Jenkins ARMA 模型的功能。

如果未指定模型，则默认情况下，该过程将估计阶数最高为 p = 5 和 q = 5 的所有 ARMA(p,q) 模型的参数。然后通过最小化信息准则（如第 7.3 节所述）选择“最佳”模型。在许多情况下，潜在模型列表太大，一些拟议的模型在估计过程中会失败，尤其是当 p > 0 且 q > 0 时，因为参数空间可能条件不佳。出于此原因，本节仅考虑自回归模型，且代码限制为模仿第 7.3 节的逐步自回归拟合预测程序。

程序 7.4 中 PROC VARMAX 的应用生成由阶数最高为 p = 10 的最佳自回归模型产生的预测。预测由 ODS 图形系统绘制，该系统由 ODS GRAPHICS 语句调用。指定了 plot 选项，以便同时绘制以预测结束的观测时间序列值图和仅包含最后一次观测后时期预测的图。但是，仅请求预测图，所有其他潜在图均被忽略。

### 程序 7.4 使用 PROC VARMAX 为瑞士商业指标拟合 ARMA 模型

```
ods graphics;
PROC VARMAX data=sashelp.swiss_business_indicator plot=forecasts(all);
id date interval=month;
model balance=method=ml print=roots minic=(type=sbc p=10 q=0);
output out=outfor lead=120;
run;
```

时间的索引变量在 ID 语句中指定。在程序 7.4 中，该变量名为 date。即使模型中未指定季节性效果，最好也要指定 interval 选项，以确保图表中的水平轴正确打印。

核心语句是 MODEL 语句，其中指定了要预测的变量（balance）并写入所选算法的详细信息。选项 method=ml 指定应用参数的完全最大似然估计，作为最小二乘估计的替代方法。这种估计方法更耗时，但使用现代数值算法，它现在已成为标准。minic=(type=sbc p=10 q=0) 选项指定必须测试最高为 p = 10 的所有可能阶数 p，并选择最佳模型。该选项还通过 q = 0 指定，任何拟议模型中均不包含移动平均分量。在十个可能的自回归模型中，最佳模型由施瓦茨贝叶斯准则（SBC）确定。该准则对过度参数化引入相当严厉的惩罚，但还有其他准则可用。（参见第 7.3 节。）选项 minic= 是 MINimum Information Criterion 的缩写。

预测在输出窗口中打印，并且还通过 OUTPUT 语句中的选项 out=outfor 存储在名为 Outfor 的新数据集中。OUTPUT 语句对预测是强制性的，但指定输出数据集是可选的。另外，要抑制打印输出，请指定 noprint 选项。预测通过 OUTPUT 语句中的选项 lead=120 推导至 120 的前景。这个长前景没有实际用途，但在此用于研究预测函数的长期性能。

最佳模型是 AR(7) 模型，因为信息准则在 p = 7 时达到最低值。准则值在输出（输出 7.4）中打印。从估计参数可以看出，滞后五和滞后六参数不显著，但滞后七参数高度显著。因此，最佳模型是 p = 7。在为该系列构建模型时，也许会偏好四阶模型，以减少估计参数的数量。但是，当估计仅用于预测目的时，包含一些不显著参数不会带来问题。残差方差——即创新方差——作为构建预测置信限的基础，由最大似然方法估计为 22.05，这是比残差平方和更有效的估计量。





### 输出 7.4 PROC VARMAX 执行的模型识别详情

| 滞后阶 | MA 0 |
|---|---|
| AR 0 | 5.8538393 |
| AR 1 | 3.3777805 |
| AR 2 | 3.3646735 |
| AR 3 | 3.3734791 |
| AR 4 | 3.2266229 |
| AR 5 | 3.2221279 |
| AR 6 | 3.1988045 |
| AR 7 | 3.1729933 |
| AR 8 | 3.1187964 |
| AR 9 | 3.19934864 |
| AR 10 | 3.2013158 |

| 方程 | 参数 | 估计值 | 标准误 | t 值 | Pr > \|t\| | 变量 |
|---|---|---|---|---|---|---|
| Balance | CONST1 | -0.44495 | 0.21642 | -2.06 | 0.0403 | 1 |
| | AR1_1_1 | 0.68605 | 0.04300 | 15.96 | 0.0001 | Balance (t-1) |
| | AR2_1_1 | 0.27929 | 0.05246 | 5.32 | 0.0001 | Balance (t-2) |
| | AR3_1_1 | 0.28839 | 0.05372 | 5.37 | 0.0001 | Balance (t-3) |
| | AR4_1_1 | -0.14395 | 0.05508 | -2.61 | 0.0092 | Balance (t-4) |
| | AR5_1_1 | 0.04503 | 0.05385 | 0.84 | 0.4034 | Balance (t-5) |
| | AR6_1_1 | -0.03820 | 0.05241 | -0.73 | 0.4665 | Balance (t-6) |
| | AR7_1_1 | -0.19738 | 0.04356 | -4.53 | 0.0001 | Balance (t-7) |

创新的方差估计
Balance 22.04916

图 7.8 显示了观测值和预测值的图。预测值延续了观测期内序列的循环表现，但几年后趋向于一个恒定水平。观测序列的平均值 \(\mu = -5.89\) 实际上也由该过程估计，但在输出中不太明显，因为估计的模型常数 \(\theta_0 = -0.44\) 是另一种参数化的参数，因此

\(\theta_0 = \mu(1 - \varphi_1 - ... - \varphi_p)\)。

### 图 7.8 使用高阶自回归模型进行预测

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_101_0.png)

### 图 7.9 瑞士商业指标的带循环预测

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_102_0.png)

对于该系列，显然可以利用最近观测值的水平作为历史上的“好经济时期”，并假设这些好时期至少持续几个月，从而对未来几个月进行预测。第 7.8 节中使用的简单指数平滑法通过接近最后观测值的恒定水平进行外推，这对于短期预测是合理的。在预测更长期限时，过去的历史重要性有限，因为历史表明好经济时期很少持续超过几年。根据观测值的总体水平进行长期预测在直觉上似乎是合理的，因为商业指标指数具有恒定定义。本节中的逐步自回归方法以非常便捷的方式将这两种观点结合到单一预测程序中。

在 PROC VARMAX 中，MODEL 语句可以包含线性或二次趋势，即长期预测。要包含此趋势，请在 MODEL 语句中指定选项 `trend=linear` 或 `trend=quad`。同样，可以通过选项 `nseason=12` 包含季节性虚拟变量。

除上述吸引力外，拟合的 AR(7) 模型的预测似乎更有趣甚至更科学，因为它们不像其他预测方法提供的预测那样是简单的水平或趋势直线。这种差异源于自回归模型中预测的行为，该行为是衰减指数和指数衰减正弦周期的组合。研究估计自回归多项式的根可以深入了解周期的行为，例如，可以推导出商业周期的波长。在程序 7.4 中，代码指定 PROC VARMAX 应通过 MODEL 语句中的 `print=roots` 选项在输出窗口中写入这些根。有关进一步的教科书式阐述，请参见 Box and Jenkins (1972)。该系列商业周期的整个主题在第 10.3 节关于未观测分量模型的替代方法中进行了处理。

如果将自回归模型的阶数减少到 p = 4，则前四个预测值之后的长期预测函数只是一种看似均值回归且无周期的形式；见图 7.10。此结果更乏味，但根据置信限来判断，它似乎与 AR(7) 预测函数更有趣的循环形式一样可能。

### 图 7.10 使用 AR(4) 模型预测瑞士商业指标

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_103_0.png)

# 第 4 部分：季节性调整

- 第 8 章：使用普查 X11 方法进行基本调整 ........................99
- 第 9 章：PROC X12 中的其他功能 ............................................115

## 第 8 章：使用普查 X11 方法进行基本调整

- 8.1 季节性....................................................................99
- 8.2 使用普查 X11 进行季节性调整....................................101
- 8.3 美国电子商务的季节性调整....................................103
- 8.4 英国失业率的季节性调整 ................................108

### 8.1 季节性

作为一个激励性示例，考虑美国季度电子商务系列，该系列也在第 6.5 节中作为预测示例应用过。该系列有较大的季节性波动：第四季度的销售额高于前三个季度，这是由于圣诞节前时期消费者的额外活动所致。见图 8.1。但季节性不是常规特征，因为近年来第四季度的峰值非常明显，但在观测期的头几年几乎不可见。似乎不可能通过显式数学公式来指定季节性，因为它每年都有所不同。

在本示例中，季节性仅考虑月度和季度系列。对于每周（当然也包括每日）系列，季节性结构通常证明非常不稳定，因此可靠的季节性调整是不可能的。同样，每小时观测值日内的变化可以被视为季节性，但此类变化不在季节性调整程序的范围之内。相反，可以将各种三角函数拟合到具有长季节周期的时间序列。该方法在第 10 章中关于未观测分量模型进行了描述，并在第 13 章中举例说明。

### 图 8.1 美国电子商务量

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_108_0.png)

季节性调整的目的是推导在不受季节性影响的情况下时间序列的值。然后可以使用调整后的值来比较，例如，第三和第四季度的真实市场情况，尽管很明显，由于季节性，第四季度的销售额始终高于第三季度。同样，通过查看调整后的系列，可以检测出单个观测值中的特定事件，因为通常的季节性影响已被调整掉。

季节性通常源于气象条件，如温度和降雨，这些条件影响几乎所有人类活动。宗教和国家庆祝日也可能影响一个系列。这些可能是日历中的固定日期，例如圣诞节，其影响因是否落在星期日或普通工作日而异。有些宗教节日以非常不系统的方式发生，例如基督教复活节和伊斯兰教斋月，两者都由月相计时，因此与公历不同。对于特定时间序列，还存在其他季节性变化。想想母亲节鲜花的销售（其日期因当地传统而异，因国家而异）。在季节性调整后的系列中，应提取所有此类事件的影响，只保留调整值中的水平影响和特定事件的影响。

当然，季节性调整系列的存在是非常假设性的，因为调整后的系列无法观测，而且人们往往难以相信此类系列的存在。在一个尚未发明圣诞节的世界里，考虑十二月玩具的销售在某种程度上是不现实的。然而，这里提出的季节性调整程序似乎相当直观，并且被广泛接受。

季节性调整值由国家统计办公室定期发布，并受到高度关注。失业率、价格指数等数据对股票交易所和政治进程有重大影响。因此，确保底层计算有效且可信非常重要。它们绝不能受到主观手动更正的影响。





许多官方统计局采用所谓的 X11 方法。该方法由美国人口普查局在长年岁月中不断发展，从 1954 年的第 1 版到 1965 年的 X11。参见，例如，Ladiray 和 Quenneville (2001)。该方法由许多软件提供商实现，并可从美国人口普查局 (2001) 免费获得。在 SAS 中，它最初作为 PROC X11 实现，后来在 PROC X12 中添加了许多改进。这些扩展包括加拿大统计局开发的 X11-ARIMA 方法。参见 Dagum (1988)。即使这些方法相当古老，它们绝非过时。X11 方法仍然构成大多数季节调整的基础。

### 8.2 使用 Census X11 进行季节调整

原始序列 X_t 被视为三个分量之和

X_t = TC_t + S_t + I_t

分量 TC_t 表示趋势循环分量，对应于序列的水平。这个名称反映了该分量旨在同时包含趋势和商业周期。这是必要的，因为许多时间序列包含趋势。例如，经济学和商业中的许多序列由于通货膨胀和经济增长而具有趋势，生物过程中的老化等现象也可以被视为趋势。

在此语境下，周期的概念有些令人困惑。单词“周期”与季节性行为无关，即使许多实际序列一年中的季节性变化看起来像正弦周期。大多数气象测量（如月温度）在图形上看起来像确定性波形。“周期”一词源于经济史中的经济周期理论，其中年度序列中常出现某种循环行为。周期也在其他科学中被观察到，太阳黑子活动近 11 年的周期是一个著名的例子。

然而，在季节调整的语境下，无需区分趋势和循环分量。（关于观察时间序列特定潜在分量的进一步处理，参见第 10 章关于未观察分量模型的内容。）在季节调整设置中，趋势循环分量 TC_t 仅被视为在不存在季节性且没有异常情况发生的假设情境下观测值的实际水平。

不规则分量 I_t 是余项，包含仅指代实际年份中序列实际月份当前观测值的所有内容。它可以被视为观测值中不寻常的部分。它不是序列实际水平的一部分，也不能由季节性行为解释。

季节分量 S_t 可以被视为表示序列中每年同月给定效应的分量。此记法中的下标 t 主要反映月份，意味着对于月度观测，S_t 应只有十二个值，并且应取相同的值，例如每年的五月。然而，实际中时间序列的季节结构从来不会完全恒定，季节分量必然具有一定的时间变化性。一个全球性的例子是苹果的月度价格，它显然受收获季节性影响，但北半球和南半球之间日益增加的贸易倾向于削弱这种季节性。因此，即使季节分量 S_t 记法中的下标 t 仅反映观测的日历月份，S_t 的值也不完全等于 S_{t-12}，而是允许略有不同。

由于趋势循环分量旨在表示序列的水平，在这种加性公式中，分量 S_t 和 I_t 平均应为 0。因此，S_t 的正值仅对应于一年中数值高于总体水平的月份。同样，I_t 的负值对应于一个月份，其中序列的观测值由于某种原因低于预期值（考虑水平和季节效应）。

特定月份 t 的趋势循环分量 TC_t 可以通过简单平均月份 t 前后（例如 12 个月）的序列 X_u（u = t - 12, ..., t + 12）来估计。然而，应使用特殊权重来平衡平均值。在 t 对应五月的情况下，平均值中包含三个五月的观测值，但所有其他月份仅包含两次。平均值定义为：

```
TC_t = \frac{1}{24} X_t + \frac{1}{48} (X_{t-12} + X_{t+12}) + \frac{1}{24} \left( \sum_{i=1}^{11} X_{t+i} + \sum_{i=1}^{11} X_{t-i} \right)
```

在实践中，趋势循环分量 TC_t 的计算不仅仅是通过使用等权重简单平均邻近值来完成。相反，使用加权平均，因为序列平滑理论导致产生理想特性的权重，尤其是关于生成的趋势循环分量 TC_t 的平滑性（“可微性”）。这种移动平均将序列 X_t 转换为平滑曲线，采用基本形式的公式

```
TC_t = \sum_{i=-m}^{m} a_i X_{t-i}
```

其中所有权重 a_i 之和为 1。权重 a_i 通常由 Henderson 公式导出（参见，例如，Ladiray 和 Quenneville (2001)），但其精确定义对用户没有实际意义。出于数学原因，权重 a_i 不一定非负，以便获得平滑的估计趋势曲线。在实践中，项数 k = 2m + 1 选择为某个奇数，季度数据通常为 9，月度序列通常为 13 或 23。移动平均中包含的项越多，估计趋势曲线看起来就越平滑。这在第 9.3 节中讨论。

在观察时间序列的开头和结尾，上述对称平均当然是不可能的。这个问题备受关注，因为最近的值通常是最重要的。对于最后一个观测值，只知道过去年份的观测值，而所有未来的观测值当然都是未知的。这个问题在理论上通过在序列最外部应用特殊权重来规避。另一种可能性是预测序列，以便可以使用预测的未来值计算对称平均。这种可能性包含在季节调整程序中；参见第 9.1 节。如果预测可靠，该程序很有前景。一个后果是，随着更近期的观测值可用，季节调整后的值会发生变化。然而，这是不可避免的，机构通常在其发布政策中对此类修订制定政策。

例如，五月的季节分量可以估计为所有对应于五月月份的 t 的 X_t - TC_t 的平均值。此平均值使用适当的权重计算，遵循先前论证的思路，以获得理论上合理的值。计算通常采用以下形式的平均值进行

```
S_t = \frac{1}{3} (X_t - TC_t) + \frac{2}{9} ((X_{t-12} - TC_{t-12}) + (X_{t+12} - TC_{t+12})) + \frac{1}{9} ((X_{t-24} - TC_{t-24}) + (X_{t+24} - TC_{t+24}))
```

使用实际月份前后两年的区间。直觉上，权重应更多地强调实际观测值。对于最外部的观测值，尤其是最近的观测值，必须调整权重或应用预测值。重要的是要注意，季节分量 S_t 以灵活形式计算，使得 S_t 的估计值非恒定，对应于时间变化的季节结构。另一方面，对五年进行平均会导致估计季节分量对实际观测中的不规则性具有一定的鲁棒性。可以通过更改平均公式中的区间长度来实现这一点。

然后不规则分量最终计算为余项 X_t - TC_t - S_t，使用上述 TC_t 和 S_t 的估计值。如果分量 TC_t 和 S_t 计算得当，不规则分量的此定义反映了仅影响该特定观测的序列中的所有变化。大多数实际序列都有各种异常值。例如，生产数据序列可能在某个月份因劳动力市场冲突而大幅下降。在先前描述的严格分解中，这种下降被视为不规则分量的一部分。但异常低值会导致推导的趋势循环分量取非常低的值，因为它会影响接近异常值的所有月份的移动平均，即使直觉上水平不应受到影响。

此类异常值在算法中通过自动程序检测，然后对其影响进行补偿。这是迭代完成的，即移除定义为 X_t 与 TC_t 和 S_t 初步计算之间极端差异的异常值，从而产生 TC_t 和 S_t 的新计算，以此类推。异常值被检测为不规则分量的极端值，与局部估计的标准差相比较，该标准差仅使用每个观测前后几年的不规则分量值来估计。绝对值大于标准差 1.5 倍的值根本不被视为异常值，绝对值大于标准差 2.5 倍的值被识别为异常值。介于标准差 1.5 倍和 2.5 倍之间的值被视为部分异常值。然后对这些异常值使用修改后的观测值来计算趋势循环分量和季节分量。此修改后的观测值计算为邻近观测值的平均值，对明确异常值的实际观测赋予零权重，对部分异常值赋予降低的权重。

在 X11 算法中，这些修改经过多次迭代，以获得一个稳健的最终结果，该结果能够正确处理实践中遇到的所有类型的季节性时间序列。这种对异常值的仔细校正是 X11 方法的主要特征。实际算法基于 X11 版本之前多年的经验。对于用户来说，所有这些都没有实际意义，细节隐藏在输出中相当不具信息性的表格中。Ladiray 和 Quenneville (2001) 提供了该算法的严格文档。

在实践中，三个分量分解的公式更常表述为乘法表达式，而不是使用加法。这导致以下公式

```
X_t = TC_t × S_t × I_t.
```

这样，特定月份的季节效应被解释为相对效应（例如，增加 10%，而不是绝对效应，如额外销售 100 万美元）。这可以简单地通过使用对数变换来实现，或者计算可以用乘法和除法而不是加法和减法来描述。当然，也可以应用其他变换来稳定原始序列 X_t。此讨论与第 6.4 节中关于适当预测模型的讨论相平行。简而言之，加性变体最适合水平相当恒定的序列，而乘法版本对于具有趋势行为的序列证明更好。

在实践中，你通常希望例如月度时间序列的调整后序列加总等于实际观测到的年度总计。同样，加性版本中的季节分量直觉上应加总为 0，而在乘法版本中季节因子平均应为 1。然而，对数据序列的所有迭代操作并不能保证自动满足此条件。通常通过对估计分量和调整后的值乘以校正因子进行最终修改来实现这一点。

### 8.3 美国电子商务的季节调整

程序 8.1 中的代码是执行季度电子商务序列季节调整所需的最小代码，该序列也在第 6.5 节中讨论过。将变量 date 指定为由 SAS 格式化的日期变量会自动告诉程序数据由季度观测组成。





### Program 8.1 季节性调整的简单代码

```
PROC X12 data=sasts.Ecommerce date=date;
   var Ecommerce;
   x11;
   run;
```

PROC X12 过程的这种标准设置通过使用 X11 语句，采用原始 X11 算法执行季节性调整。提供相同结果的替代方法是应用 PROC X11。季节性调整默认基于乘法分解，不进行进一步的细化。在 TC、Ss 和 Ii 的迭代计算过程中，关于异常值修改的详细信息的各种中间系列将打印到输出窗口。有关这些系列定义的详细信息，请参阅 SAS 文档和 Ladiray 和 Quenneville (2001)。

一些系列也默认在输出中绘制为低质量折线图。该过程不提供季节性调整中原始系列分解的系列高质量图表。ODS 图形系统仅提供自相关、频谱和一些预测的图表，这些图表也由 PROC X12 生成。

为了绘制最有趣的系列，必须使用 OUTPUT 语句将它们存储在新数据集中，如 Program 8.2 所示。

### Program 8.2 将系列输出存储在新数据集中的季节性调整简单代码

```
PROC X12 data=sasts.Ecommerce date=date;
   var Ecommerce;
   x11;
   output out=out a1 d10 d11 d12 d13;
   run;
```

这里，OUTPUT 语句将最相关的系列存储在新数据集 Out 中。输出系列遵循原始 X11 记号命名：

- a1: 原始时间序列 Xt
- d10: 季节性分量 St
- d11: 调整后的系列，定义为 TCt + It，
- d12: 趋势-循环分量 TCt，
- d13: 不规则分量 It，

为了识别输出的系列，命名约定是这些缩写前加上原始系列的变量名。在此情况下，原始系列作为变量 Ecommerce 给出，调整后的系列命名为 Ecommerce_d11。在输出数据集中，变量根据 X11 记号加标签，因此变量 Ecommerce_d11 标记为“表 D11：最终季节性调整数据”。这些系列均使用 Program 8.3 中的代码通过一系列 PROC SGPLOT 应用绘制。

### Program 8.3 使用 PROC SGPLOT 绘制 X12 分解的分量

```
PROC SGPLOT data=Out;
   series x=date y=Ecommerce_A1/markers;
   series x=date y=Ecommerce_D11/markers;
   xaxis values=('1jan99'd to '1jan11'd by year);
   run;
```

```
PROC SGPLOT data=out;
series x=date y=Ecommerce_D10/markers;
xaxis values=('1jan99'd to '1jan11'd by year);
run;
```

```
PROC SGPLOT data=out;
series x=date y=Ecommerce_D12/markers;
xaxis values=('1jan99'd to '1jan11'd by year);
run;
```

```
PROC SGPLOT data=out;
series x=date y=Ecommerce_D13/markers;
xaxis values=('1jan99'd to '1jan11'd by year);
run;
```

图 8.2 是原始系列与最终季节性调整系列的比较，绘制在同一图中。该图清楚地证明季节性调整已完成工作，因为调整后的系列中不再包含任何原始季节性。

### 图 8.2 与季节性调整系列相比的 Ecommerce 原始系列

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_113_0.png)

趋势-循环分量由陡峭的上升趋势主导，由于 2008 年第三季度开始的金融危机出现突然下降，但仅几个季度后趋势又恢复了。参见图 8.3。

### 图 8.3 美国电子商务的趋势-循环分量

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_114_0.png)

季节性分量主要反映该系列在第四季度达到高值。（参见图 8.4。）在此调整程序的乘法版本中，季节因子约为 1.15 的值对应于由于圣诞季节导致电子商务价值增加 15%。从图 8.4 的另一个观察是，第一季度的季节因子在观察期间呈下降趋势。这可能是由于系列的定义，因为随着此类业务的扩展，电子商务付款被更快地登记。

### 图 8.4 美国电子商务的季节性分量

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_115_0.png)

不规则分量在图 8.5 中绘制，呈现一些显著事件。2001 年第三季度的低值 0.96 是最显著的值，这对应于比预期低 4% 的电子商务价值。

### 图 8.5 美国电子商务的不规则分量

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_116_0.png)

该系列在第 9.2 节中重新讨论，其中应用了比 PROC X12 包含的简单季节性调整更高级的分析。此外，使用 PROC UCM 提取未观察分量的可能性在第 12 章中应用于电子商务系列。

### 8.4 英国失业的季节性调整

在本节中，使用 X11 提供的最简单原始技术，对 1955 年 1 月至 2011 年 2 月期间英国每月失业人数的时间序列进行季节性调整。本示例的主要目的是展示该方法的灵活性和通用性。该系列非常长，具有许多变化的水平，包括季节性分量的变化。

该系列在图 8.6 中描绘了整个年份跨度。这个每月时间序列几乎不显示季节性模式，与仅几年数据的更详细图表不同，即使预计冬季月份由于天气导致失业率较高而出现高值。（参见图 8.7。）对看似非季节性行为的合理解释可能是，由于不断变化的经济状况导致的失业水平的基础变化主导了季节性分量。然而，本节中的调整程序给出了另一幅图景。季节性分量显然有巨大影响。

### 图 8.6 英国失业

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_117_0.png)

### 图 8.7 英国失业四年月度数据

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_118_0.png)

### 程序 8.4 每月英国失业系列的季节性调整

```
PROC X12 data=sasas.UK_unemployment date=date;
   var unemployment;
   x11;
   output out=out a1 c17 d10 d11 d12 d13;
   run;
```

最重要的系列通过 OUTPUT 语句存储在输出数据集中以供后续使用。季节性因子在图 8.8 中绘制。失业系列的季节性行为多年来发生了变化。在 20 世纪 50 年代，季节性影响非常明显，冬季月份水平比失业的估计调整水平高出约 20%，夏季月份数值低出约 20%。但从 20 世纪 80 年代左右开始，季节性波动减少到约 +/- 5%。

### 图 8.8 英国失业的季节性分量

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_119_0.png)

在不规则分量中，存在约 +/- 5% 量级的一些异常值。（参见图 8.9。）这些异常值的影响在季节性调整算法中得到补偿，如第 8.2 节所述。在打印输出中，可能异常值的处理由许多系列记录。这些系列通常仅次要感兴趣。有关详细信息，请参阅 SAS 文档，有关更理论的描述，请参阅 Ladiray 和 Quenneville (2001)。

系列的一个示例，C17 系列，由 OUTPUT 语句写入，然后在图 8.10 中绘制。该变量定义为不规则分量实际计算值的权重，以百分比表示。值 100% 对应于在所有计算中具有完全权重的观测值。被完全忽略的观测值的值为 0%。许多观测值被赋予 0% 到 100% 之间的权重，表明它们仅部分包含在计算中；另一部分由相邻观测值的平滑值定义。在大多数实际情况下，该系列提供足够的信息以识别系列的异常值以供进一步研究，无需进行严格的异常值检验。





### 图 8.9 英国失业率的不规则分量

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_120_0.png)

### 图 8.10 调整程序中异常值的校正

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_121_0.png)

本示例的主要教训是，季节性调整程序在漫长的年份中适应新的结构。在传统统计分析中，这个时间序列的模型在某种意义上会被视为静态的，考虑到不断变化的经济气候，这显然是错误的。例如，交易日校正是不可能的，因为很难相信估计的回归系数在长达 55 年的时间里能保持不变。但是，X11 算法包含一个智能的“遗忘”算法。因此，观测期是始于五十年前还是仅几年前，对最近观测值的调整来说并不重要。

## 第 9 章：PROC X12 中的其他功能

- 9.1 使用 PROC X12 进行模型拟合和预测....................115
- 9.2 使用 PROC X12 中的其他功能对美国电子商务数据进行季节性调整....................................................116
- 9.3 过夜住宿人数的季节性调整 ....................................121

### 9.1 使用 PROC X12 进行模型拟合和预测

X11 方法之所以广受欢迎，很大程度上归功于调整算法中对系列异常值的仔细校正。这样一来，这些异常值就不会影响计算出的水平和季节因子，调整也更加精确。一般来说，异常值应作为明显的异常值出现在估计的不规则分量中，而不应通过改变估计的水平、趋势和季节分量来对其进行补偿。通常，这会自动完成，如第 8.2 节所示，无需用户干预。

在许多情况下，异常值是已知现象的一部分，可以提前将其定位，以确保不会被忽略。例如，交通系统中的劳资冲突会在一段时间内影响销售量，但不会从长远上影响季节因子或水平。另一个例子是电视收视率月度数据的季节性调整，在奥运会年份（通常在 7 月或 8 月）可能会有所不同。这些是所谓的加性异常值的示例，仅影响单个或少数几个观测值。其他类型的异常值是由于水平转移导致系列水平永久性转移造成的。一个明显的例子是开设新的生产设施，从而永久性地增加销售量。在 PROC X12 中，您可以指定此类异常值，然后通过虚拟变量对其进行处理。另一种可能性是启动自动异常值检测，最终会得到潜在异常值列表。然后，如果异常值是由于错误造成的，您可以更正这些值，或者在常规季节性调整算法之前将其识别为异常值。

PROC X12 还包括用于校正日历效应的方法。例如，您可以按每月交易日数量校正零售销售系列。这一思想进一步扩展为按每月校正星期一、星期二等的数量。这对于具有明显周模式的系列（例如售出的戏剧门票数量）非常重要。这些功能修正了七天一周与月份天数不同步的事实，以及月份长度不同的事实。闰年的影响也以类似的方式处理。

另一种修正类型是校正由节假日（例如复活节）引起的日历效应。复活节尤其重要，因为它可能落在第一或第二季度。特殊的预定校正主要针对美国市场，例如独立日，如果它落在星期日或交易日，会对系列产生不同的影响。

当地非美国日历中的特殊日子也可以包含在季节性调整中，使用主要用于异常值的已知外部事件校正功能。

X11-ARIMA 方法也是 PROC X12 功能之一。它通过预测时间序列来改进最新观测值的季节性调整，以便可以应用定义估计趋势-循环分量的对称移动平均。预测是通过拟合季节性 ARIMA 模型（也称为 Box-Jenkins 模型；参见 Box and Jenkins [1976]）生成的，如第 7.5 节中所述。您可以提供模型类型的确切规范，但 PROC X12 还提供用于自动选择合适 ARIMA 模型的方法。事实上，PROC X12 可用于时间序列的自动预测，作为 PROC ESM 的替代方案，PROC ESM 在第 6 章中用于季节性时间序列。PROC X12 还以类似于 PROC VARMAX 的方式推导预测，PROC VARMAX 在第 7 章中作为更基于模型的过程介绍。

### 9.2 使用 PROC X12 中的其他功能对美国电子商务数据进行季节性调整

在本节中，美国电子商务的时间序列以多种方式进行季节性调整，包括 PROC X12 提供的改进，作为第 8.2 节中 X11 方法基本季节性调整的扩展。

在第一个应用中，PROC X12 用于获取乘法版本的季节性调整，该版本被视为主导系列的趋势（参见程序 9.1）。PROC X12 的预建模功能将线性回归模型拟合到相关系列。但是，由于季节性调整采用乘法，因此必须将线性模型拟合到对数变换后的系列。该系列对应于原始系列的乘法模型，对其拟合线性模型是通过 TRANSFORM 语句完成的。TRANSFORM 语句还可用于更高级的变换，例如 Box-Cox 变换，以防止异方差性。

### 程序 9.1 利用 PROC X12 的其他功能

```
PROC X12 data=sasts.E_commerce date=date;
   var E_commerce;
   transform function=log;
   automdl ;
   regression predefined=(td);
   outlier;
   forecast lead=7 ;
   ods output ForecastCI=predicted;
   x11;
   output out=out al di10 di11 di12 di13;
   run;
```

REGRESSION 语句用于调整工作日，因为交易日校正（预定义自变量的 td 选项）为星期一、星期二等提供了虚拟变量。例如，如果销售额在星期一最高，则会对系列进行调整，以考虑季度内星期一的数量因日历而异的事实。这些虚拟变量的估计系数在文本输出中打印；参见输出 9.1。其中许多估计值在 5% 检验水平下仅刚好显著，但其影响较低，因为最大的影响是星期六数量带来的 2% 降低。直觉上，对于季度数据，影响应该很小，因为季度内（例如）星期六的数量几乎是恒定的。然而，所有星期几同时效应的组合检验显示显著；参见输出 9.2。

### 输出 9.1 估计参数

| 类型 | 参数 | 是否估计 | 估计值 | 标准误 | t 值 | Pr > \|t\| |
|---|---|---|---|---|---|---|
| 交易日 | MON | 已估计 | 0.01400 | 0.00478 | 2.93 | 0.0065 |
| | TUE | 已估计 | 0.01062 | 0.00463 | 2.29 | 0.0292 |
| | WED | 已估计 | -0.00910 | 0.00455 | -2.00 | 0.0548 |
| | THU | 已估计 | 0.01859 | 0.00675 | 2.75 | 0.0101 |
| | FRI | 已估计 | -0.00059 | 0.00488 | -0.12 | 0.9048 |
| | SAT | 已估计 | -0.01200 | 0.00509 | -2.36 | 0.0262 |
| | SUN(derived)* | 已估计 | -0.02154 | 0.00637 | -3.38 | 0.0028 |
| 常量 | Constant | 已估计 | 0.19756 | 0.03639 | 5.43 | <.0001 |
| 自动识别 | AO 1999Q4 | 已估计 | -0.13291 | 0.02928 | -4.54 | <.0001 |
| | LS 2000Q3 | 已估计 | 0.10928 | 0.02436 | 4.48 | 0.0001 |

### 输出 9.2 组合检验统计量

| 回归效应 | 自由度 | 卡方值 | Pr > 卡方 |
|---|---|---|---|
| 交易日 | 6 | 50.4273 | <.000 |

OUTLIER 语句对观测系列中的异常值提供了比常规 X11 调整过程中自动修正其影响更正式的检验。异常值检验的临界值在输出中打印。它取决于观测值的数量，在本例中有 42 个观测值，其值为 3.59；参见输出 9.3。

### 输出 9.3 异常值检验的临界值

| | |
|---|---|
| 开始 | 1999Q4 |
| 结束 | 2010Q1 |
| 观测数 | 42 |
| 方法 | Add One |
| AO 临界值 | 3.590234 |
| LS 临界值 | 3.590234 |

只有一个观测值被识别为不规则分量具有显著值的观测值，在输出中表示为加性异常值。系数为负，值 -0.13 对应于比预期低约 13% 的电子商务水平。这是 1999Q4 的值，位于观测系列的开头。因此，这种结果可能是由于圣诞节前的电子商务量尚未达到稳定水平所致。此外，检测到一个水平转移，即 2000Q3，其中系列水平似乎永久性地增加了约 11%。

然后，根据这些异常值和确定性日历效应对观测系列进行校正，再应用常规 X11 方法。该系列通过遵循 X11-ARIMA 方法的思路进行预测扩展。

AUTOMDL 语句用于自动识别用于预测目的的时间序列模型，并改进对最新观测值的调整。未指定确切模型；最佳模型在一组常用标准模型中找到。列出的输出显示，本例中选择的模型是 ARIMA(2,0,0)xARIMA(0,1,1) 模型：



(1 - \phi_1 B - \phi_2 B^2)(1 - B^4)X_t = (1 - \Theta_1 B^4)\epsilon_t

这是一个 Box-Jenkins 季节性 ARIMA 模型；参见第 7.5 节。参数在输出 9.4 中估计。

### 输出 9.4 估计的 ARIMA 参数

| 参数 | 滞后 | 估计值 | 标准误 | t 值 | Pr > \|t\| |
|---|---|---|---|---|---|
| 非季节性 AR | 1 | 1.59236 | 0.11473 | 13.88 | <.0001 |
| | 2 | -0.66831 | 0.11972 | -5.58 | <.0001 |
| 季节性 MA | 4 | 0.35247 | 0.14961 | 2.36 | 0.0254 |

您可以使用 ARIMA 语句指定特定的 Box-Jenkins 模型。适用于季度数据的有用航空公司模型，即 ARIMA(0,1,1)xARIMA(0,1,1) 模型

(1 - B)(1 - B^4)X_t = (1 - \Theta_1 B)(1 - \Theta_1 B^4)\epsilon_t

例如，通过用以下 ARIMA 语句替换 AUTOMDL 语句来指定：

```
arima model=(0,1,1) (0,1,1)4 ;
```

即使某个特定模型对某个特定序列拟合更好，通常也更偏好此模型。为此，在 AUTOMDL 语句中使用 acceptdefault 选项：

```
automdl acceptdefault;
```

通过此选项，除非根据标准 Ljung-Box 检验判断模型对某些序列的拟合不可接受，否则接受航空公司模型。参见，例如，Box and Jenkins (1976)。

最重要的系列通过 OUTPUT 语句存储在输出数据集中，然后由 PROC SGPLOT 绘制。调整后的系列表现得像一条平滑曲线，即使按定义它包含不规则分量。（参见图 9.1。）不规则分量由第一个观测值的异常值主导，该值比预期低 13%，对应图中的因子 0.87。（参见图 9.2。）

### 图 9.1 美国电子商务调整后系列与原始系列对比

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_127_0.png)

### 图 9.2 美国电子商务的不规则分量

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_127_1.png)

由 PROC X12 构建的预测在图 9.3 中绘制。它们使用拟合的 ARIMA 模型计算。它们在文本输出中打印，并且此表通过 ODS OUTPUT 语句存储为名为 Predicted 的 SAS 数据集。请注意，此数据集由程序 9.1 中的代码创建，并不是普通 X12 语法中 OUTPUT 语句或输出选项的一部分。此数据集在程序 9.2 中修改为观测数据集，然后使用 PROC SGPLOT 绘制这些预测和数据集中最新年份的数据。但是，名为 Predicted 的数据集同时包含原始系列和对数转换后的系列。只有原始系列的预测值应修改到原始系列。由于对数转换后的值接近 1，SET 语句中的 where=(forecast>100) 选项确保仅选择原始值的预测，因为它们均高于 100。

### 程序 9.2 使用 PROC X12 绘制获得的预测

```
data plot;
  set sasets.Ecommerce predicted(where=(forecast>100)) ;
run;

PROC SGPLOT data=plot;
  series x=date y=Ecommerce/markers;
  series x=date y=forecast/markers ;
  series x=date y=lowercl/lineattrs=(pattern=solid color=black) ;
  series x=date y=uppercl/lineattrs=(pattern=solid color=black) ;
run;
```

### 图 9.3 美国电子商务预测

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_128_0.png)

预测基本上呈上升趋势并带有一些季节性结构。由于模型的乘法性，随着水平升高，季节性偏差也会增加。当然，绘制的 95% 置信限也会随着水平升高而扩大，并且对于较大的预测步长，不确定性增加也会使其扩大。

### 9.3 过夜住宿人数的季节性调整

在本节中，美国公民在丹麦酒店的过夜住宿人数时间系列以多种方式进行季节性调整，包括使用 PROC X12 提供的改进功能。该系列的预测在第 6 章中已考虑。这个月度时间系列显示出明显的季节性模式，夏季月份数值较高，但冬季月份在美国公民在丹麦酒店过夜的人数相当低（他们可能主要是商务旅客）。（参见图 9.4。）该系列从 1992 年 1 月观测到 2010 年 5 月，总共 221 个观测值。

### 图 9.4 美国公民在丹麦的过夜住宿人数

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_129_0.png)

在程序 9.3 中使用 PROC X12 来获取加法版本的季节性调整，在 X11 语句中使用 mode=add 选项，应用此选项是因为没有看到趋势主导该系列。此外，仅搜索加法异常值，因为图 9.4 中没有看到水平转移。这是通过 OUTLIER 语句中的 type=ao 选项实现的。

### 程序 9.3 针对丹麦酒店过夜住宿人数系列的 PROC X12 代码

```
proc X12 data=sasts.hotel date=date;
   var number_of_nights;
   outlier type=ao;
   x11 mode=add force=totals;
   regression predefine=(td easter(1));
   automdl;
   forecast lead=24;
   ods output ForecastCL=predicted;
   output out=Figure9_Sout al d10 d11 d12 d13 d1f;
run;
```

REGRESSION 语句针对工作日和复活节季节进行调整，使用预定义选项括号中给出的预定义解释变量。交易日修正（预定义自变量的 `td` 选项）为星期一、星期二等提供虚拟变量。例如，如果住宿人数在星期五最高，则会根据一个月中星期五的数量是四个还是五个（取决于日历）对系列进行调整。这些虚拟变量的估计系数在文本输出（输出 9.5）中打印，但仅由星期一数量引起的负效应明显显著；其他变量单独考虑时几乎不显著。然而，针对一周所有天数同时效应的 Portmanteau 检验显示显著性；参见输出 9.6。闰年修正不显著。

### 输出 9.5 参数估计

| 类型 | 参数 | Est | 估计值 | 标准误 | t 值 | Pr > \|t\| |
|---|---|---|---|---|---|---|
| 交易日 | MON | Est | -513.01983 | 148.87470 | -3.45 | 0.0007 |
| | TUE | Est | 214.31953 | 145.97670 | 1.47 | 0.1437 |
| | WED | Est | -139.43464 | 140.78199 | -0.99 | 0.3233 |
| | THU | Est | -97.48039 | 141.50101 | -0.70 | 0.4850 |
| | FRI | Est | -78.53027 | 141.53491 | -0.55 | 0.5797 |
| | SAT | Est | 120.84841 | 142.62185 | 0.85 | 0.3979 |
| | SUN(derived)* | Est | 299.08751 | 148.26568 | 2.02 | 0.0451 |
| 闰年 | 闰年 | Est | 331.70303 | 255.52059 | 1.30 | 0.1958 |
| 复活节 | Easter[1] | Est | -782.72813 | 277.26039 | -2.82 | 0.0053 |

### 输出 9.6 Portmanteau 检验

| 回归效应 | 自由度 | Chi-Square | Pr > ChiSq |
|---|---|---|---|
| 交易日 | 6 | 25.0518 | 0.0003 |
| 交易日和闰年回归项的组合 | 7 | 27.0152 | 0.0003 |

复活节假期仅指定为复活节星期日是否在三月或四月的虚拟变量，但可以根据系列的性质更灵活地指定复活节的效应。在 `easter` 选项中，括号中的数字表示这些天的虚拟变量，因此 `easter(3)` 给出复活节星期五、星期六和星期日是否在三月或四月的修正。您可以指定多个 `easter` 选项，这将导致在复活节前交易日活动高且复活节假期期间活动异常低的场景下进行非常灵活的修正。在此示例中，复活节效应在 5% 检验水平下显著，导致包含复活节星期日的月份内过夜住宿人数减少。

OUTLIER 语句比普通 X11 调整过程中提供的对其效果的自动修正，对观测系列中的异常值提供了更正式的检验。异常值检验的临界值在输出中打印，并取决于观测值的数量；在此 221 个观测值的示例中，其值为 3.98。即使此临界值较高，识别出的异常值数量也非常大；参见输出 9.7。多个观测值被识别为不规则分量具有显著值的观测值，在输出中表示为加法异常值。

### 输出 9.7 回归参数

| | AO JUNI1994 | Est | 7678.70830 | 1038.70517 | 7.39 | <.0001 |
| 已识别 | AO JULI1994 | Est | 4978.42816 | 1021.79055 | 4.87 | <.0001 |
| | AO MARI1995 | Est | 4743.64790 | 816.72391 | 5.81 | <.0001 |
| | AO APRI1995 | Est | 3729.43424 | 807.12359 | 4.62 | <.0001 |
| | AO AUGI1996 | Est | 9190.84436 | 831.50829 | 11.05 | <.0001 |
| | AO JUNI1998 | Est | 13302.8630 | 801.69123 | 16.59 | <.0001 |
| | AO AUG2001 | Est | 11295.8582 | 852.85218 | 13.24 | <.0001 |



| AO JUL2002 | Est | -10316.942 | 871.36926 | -11.84 | <.0001 |
| AO JUN2004 | Est | 10134.3570 | 871.71372 | 11.63 | <.0001 |
| AO SEP2004 | Est | -10056.494 | 824.03727 | -12.20 | <.0001 |
| AO MAY2006 | Est | 6257.03345 | 956.47755 | 6.54 | <.0001 |
| AO JUN2006 | Est | 24122.5524 | 1139.15420 | 21.18 | <.0001 |
| AO AUG2007 | Est | -1278.5288 | 319.99939 | -4.00 | <.0001 |
| AO SEP2007 | Est | -3632.0378 | 895.02098 | -4.06 | <.0001 |
| AO DEC2009 | Est | 12837.4758 | 1376.92395 | 9.32 | <.0001 |

AUTOMDL 语句自动识别用于预测目的的时间序列模型，这是对最新观测值调整的改进。由于未指定确切模型，最佳模型在常规标准模型中被找出。在列出的输出中，本示例中选定的模型是 ARIMA(1,0,1)xARIMA(1,1,1) 模型：

```
(1-\phi_t B)(1-\Phi_t B^{12})(1-B^{12}) X_t = (1-\theta_t B)(1-\Theta_t B^{12}) \epsilon_t
```

此模型是 Box-Jenkins 季节性 ARIMA 模型。（参见第 7.5 节。）参数在输出 9.8 中估计。该模型通过自动标准找到，但实际选定哪个模型并不重要。许多季节性 ARIMA 模型对该系列的拟合足够好，可为季节性调整算法中未来观测值的预测提供基础，而拟合模型的精确形式无关紧要。

### 输出 9.8 估计的 ARIMA 参数

| 参数 | 滞后 | 估计值 | 标准误 | t 值 | Pr > \|t\| |
|---|---|---|---|---|---|
| 非季节性 AR | 1 | 0.43488 | 0.08711 | 4.99 | <.0001 |
| 季节性 AR | 12 | -0.51511 | 0.08444 | -6.10 | <.0001 |
| 非季节性 MA | 1 | -0.39935 | 0.08877 | -4.50 | <.0001 |
| 季节性 MA | 12 | -0.86735 | 0.05468 | -15.86 | <.0001 |

在此示例中，您可能希望调整系列中的年度过夜住宿总数等于实际观测到的年度过夜住宿数。这通过 X11 语句中的 force=totals 选项实现：

```
x11 mode=add force=totals;
```

在程序 9.3 中，这些校正作为 D11F 系列存储在输出数据集中。图 9.5 显示了用于进行校正的调整因子。这些校正的阶数最多为 100，与观测系列中约 20000 的最小值相比很小。

### 图 9.5 为获得正确的年度总数而进行的调整

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_132_0.png)

最重要的系列通过 OUTPUT 语句存储在输出数据集中，然后由 PROC SGPLOT 绘制。在输出数据集中，所有系列都命名为 number_of_nights，即原始系列的名称，后跟下划线和系列名称。在此示例中，最终调整后的系列名为 number_of_nights_d11。

图 9.6 展示了使用 PROC X12 获得的估计趋势-循环分量的图。这种季节性调整有些不尽如人意，因为拟合趋势似乎非常波动。在打印输出中（连同估计趋势-循环分量的表格，即 D12 系列），指出该趋势循环是作为“13 项 Henderson 移动平均”计算的。一种可能的补救措施是在此公式中增加移动平均的长度，以获得更平滑的趋势曲线。在 PROC X12 的调用中，这是通过 X11 语句中的 trendma= 选项完成的。长度为 23 的移动平均可通过以下方式获得：

```
x11 mode=add trendma=23;
```

这会产生更现实的平滑趋势。（参见图 9.7。）此外，调整后的系列表现也更平滑，尽管按定义调整后的系列包括不规则分量。（参见图 9.8。）如上所述，不规则分量存在许多极端值，在图 9.9 中清晰可见，尤其是 2006 年 5 月约 23000 的值。这必定是由于某些特殊情况，例如有许多美国参与者的大型会议。图 9.10 所示的季节性分量相当静态，最高值出现在 7 月。仔细观察发现，在观测的 18 年间，6 月的值已从约 20000 次过夜住宿下降到 16000 次。

### 图 9.6 使用默认平滑的趋势-循环分量

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_133_0.png)

### 图 9.7 使用更长平滑平均阶数的趋势-循环分量

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_133_1.png)

### 图 9.8 过夜住宿数的季节性调整值与原始系列的比较

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_134_0.png)

### 图 9.9 过夜住宿数的不规则分量

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_134_1.png)

### 图 9.10 过夜住宿数的季节性分量

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_135_0.png)

PROC X12 构建的预测是使用拟合 ARIMA 模型计算的。它们作为名为 Predicted 的 SAS 数据集存储，该数据集在 PROC X12 的此应用程序的 OUTPUT 语句中指定。此数据集被添加到观测数据集中。然后，使用 PROC SGPLOT 绘制这些预测以及数据集中最新年份的数据。请参见程序 9.4 中的代码。带置信限的预测图显示在图 9.11 中。在带有 ETS 12.1 更新的 SAS 9.3 版本中，此图位于标准输出中，但图 9.5–图 9.10 的系列不会自动生成。

### 程序 9.4 绘制 PROC X12 为过夜住宿数推导的预测

```
data plot;
   set sasets.hotel predicted;

PROC SGPLOT data=plot;
   series x=date y=number_of_nights/markers;
   series x=date y= forecast/markers ;
   series x=date y=lowerCL/lineattrs= (pattern=solid color=black) ;
   series x=date y=upperCL/lineattrs= (pattern=solid color=black) ;
   where date>'31dec2006'd;
run;
```

### 图 9.11 过夜住宿数的预测

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_136_0.png)

这些预测看起来像是观测时间序列的非常可能的延续。由于系列中季节性的估计相当精确，预测的限度似乎非常窄。此外，在观测期内没有趋势的系列被预测为相当静态，从而导致高预期精度。这些预测的质量与在第 6.4 节中使用专用预测程序 PROC ESM 计算的预测质量相同。然而，在实践中，这些预测更多是季节性调整的副产品。值得怀疑的是，是否有任何用户会求助于季节性调整程序来预测时间序列。

# 第 5 部分：未观测分量模型

- 第 10 章：带有未观测分量的模型....................................131
- 第 11 章：使用 PROC UCM 分析丹麦生育率 ............................137
- 第 12 章：使用 PROC UCM 分析美国电子商务 ............................149
- 第 13 章：使用未观测分量分析北极冰盖覆盖率系列....................................161

## 第 10 章：带有未观测分量的模型

- 10.1 基本模型的表述....................................131
- 10.2 ARIMA 表示 ............................................132
- 10.3 模型扩展............................................132
- 10.4 未观测分量模型的估计 ............134
- 10.5 SAS 中的状态空间模型.........................................135

### 10.1 基本模型的表述

本章简要描述了时间序列未观测分量模型的理论，以便为后续章节中讨论的 PROC UCM 的众多功能的应用提供背景。未观测分量模型是一类丰富且灵活的模型，用于数据系列，明确允许时间变化结构，这些结构常作为底层数据生成过程出现在观测数据系列中。绝不能假设此类结构是恒定的。例如，参见 Harvey (1989)。请记住，这些分解的表述方式是，在估计结束时，它们提供一个完全指定的统计模型。这与指数平滑等简单预测方法以及季节性调整背后的分解背后的理念形成对比。这些主要被引入作为实际算法的虚构支持。

在最简单的形式中，一个称为 \( y_t \) 的时间序列被分解为水平项和余项之和，由
\( y_t = \mu_t + \epsilon_t, \epsilon_t \sim N(0, \sigma_\epsilon^2) \)。

水平分量 \( \mu_t \) 被假设由以下方式生成：
\( \mu_t = \mu_{t-1} + \eta_t, \eta_t \sim N(0, \sigma_\eta^2) \),

从时间索引 t = 0（即第一个观测之前）的初始值 \( \mu_0 \) 开始。余项系列 \( \epsilon_t \) 和 \( \eta_t \) 都被假设是独立误差系列，即所谓的白噪声系列。并且进一步假设它们相互独立。在此表达式中，余项 \( \epsilon_t（也称为残差分量）表达了模型未解释的随机分量。这些误差通常被视为测量误差，它们膨胀了 \( \mu_t \) 的观测值，而 \( \mu_t \) 被视为真实状态。方差 \( \sigma_\epsilon^2 \) 的小值表明假设的水平 \( \mu_t \) 系列与观测系列拟合良好。

水平过程 \( \mu_t \) 根据方差 \( \sigma_\eta^2 \) 变化，因此对于方差的小值，水平形成平滑系列，但对于 \( \sigma_\eta^2 \) 的大值，水平是波动的。通过这种方式，波动的观测系列可以建模为具有 \( \sigma_\eta^2 \) 小值和 \( \sigma_\epsilon^2 \)（即误差项的方差）大值的平滑水平系列。在极端情况下，当 \( \sigma_\eta^2 = 0 \) 时水平是常数，但 \( \sigma_\epsilon^2 \) 等于观测系列 \( y_t \) 的方差。然而，也可以将此类系列建模为波动水平系列，该系列以误差项方差的小值被精确观测。

此模型可被视为简单指数平滑背后思想的变体。水平分量可以通过平滑系列 \( \bar{X}_t \) 估计，因为估计算法非常密切相关。（参见第 5 章。）方法之间的区别在于，在未观测分量理论中，the



水平序列实际上被假定为针对当前序列指定的统计模型的一部分。在指数平滑中，平滑分量仅仅是通过使用观测数据序列计算得出的一系列数字。在第10.2节中，该表述被证明与ARIMA(0,1,1)模型相同，方式与指数平滑模拟ARIMA模型构建相同，这在第7章中已得到证明。

这个仅包含一个未观测分量的基本模型，可以推广到包含更多分量（例如趋势和季节性）的模型。不规则分量不仅可以像上面的表述那样建模为简单的独立误差项，还可以包含自相关等时间序列特性。此外，模型可以通过回归项进行扩展，甚至使用时变回归系数，以明确利用已知的解释变量。这些推广在第10.3节中介绍，并在后续章节的各种应用中出现。

### 10.2 ARIMA表示

在这一简短的技术章节中，基本模型被证明实际上等价于时间序列 $y_t$ 的ARIMA(0,1,1)模型。再次考虑基本模型：

$y_t = \mu_t + \epsilon_t, \epsilon_t \sim N(0, \sigma_\epsilon^2),$

$\mu_t = \mu_{t-1} + \eta_t, \eta_t \sim N(0, \sigma_\eta^2)$

通过结合这两个方程，我们看到

$y_t - y_{t-1} = \mu_t + \epsilon_t - (\mu_{t-1} + \epsilon_{t-1}) = \eta_t + \epsilon_t - \epsilon_{t-1}.$

如果我们现在定义 $w_t = \eta_t + \epsilon_t - \epsilon_{t-1}$，我们发现

$\text{var}(w_t) = 2\sigma_\epsilon^2 + \sigma_\eta^2$

和

$\text{cov}(w_t, w_{t-1}) = -\sigma_\epsilon^2.$

差分序列 $y_t - y_{t-1}$ 的一阶自相关则等于 $-\sigma_\epsilon^2 / (2\sigma_\epsilon^2 + \sigma_\eta^2)$，而所有高阶自相关均为0。这意味着序列 $w_t$ 具有移动平均过程的自相关函数

$w_t = \zeta_t - \theta_1 \zeta_{t-1}.$

这里 $\zeta_t$ 表示白噪声序列，但 $\zeta_t$ 的方差和移动平均参数的值是涉及方差 $\sigma_\epsilon^2$ 和 $\sigma_\eta^2$ 的复杂表达式。

### 10.3 模型的扩展

水平序列 $\mu_t$ 可以通过以下定义扩展以包含趋势：

$\mu_t = \mu_{t-1} + \beta_{t-1} + \eta_t, \eta_t \sim N(0, \sigma_\eta^2) \quad \beta_t = \beta_{t-1} + \xi_t, \xi_t \sim N(0, \sigma_\xi^2)$

$\beta_t$ 的正值对应于数据序列中的上升漂移，但实际趋势是时变的，因为上述公式中的实际斜率 $\beta_t$ 允许变化。残差序列 $\eta_t$、$\epsilon_t$ 和 $\xi_t$ 都被假设为相互独立的白噪声序列，这意味着它们各自由同分布的独立随机项组成。它们的方差提供了关于分量稳定性的概念。例如，$\sigma_\epsilon^2 = 0$ 的值给出了具有恒定趋势的模型，但较大的 $\sigma_\epsilon^2$ 值允许趋势波动。

通过类似的定义，可以引入时变季节分量。对于月度观测序列，水平模型通过季节分量扩展为

$y_t = \mu_t + S_t + \epsilon_t$

$S_t = (S_{t-11} + \cdots + S_{t-1}) + \omega_t, \omega_t \sim N(0, \sigma_\omega^2).$

引入季节分量与第8.2节中季节调整程序背后的分解非常相似。区别主要在于视角的变化。在此背景下，未观测分量都具有指定随机过程的形式，但在季节调整算法中，它们主要是假设的分量。季节分量（除噪声项外）总和接近0的实际定义，确保季节分量对估计水平没有影响。

模型还可以通过三角周期进行扩展。在经济史中，所谓的商业周期常出现在长期经济时间序列中，表现为相当规则的振荡。周期分量的基本形式是三角形式：

$C_t = a \cos(\lambda t) + b \sin(\lambda t) = \gamma \cos(\lambda t - \phi)$

这给出了振荡的规则形式。频率 $\lambda$ 表示每单位时间的振荡次数。更直观的数字或许是波长，即两个连续波峰之间的时间间隔长度。该波长等于 $2\pi/\lambda$。阻尼因子是 $\gamma = \sqrt{a^2 + b^2}$，其中数字 $\gamma=1$ 对应于稳定周期。函数第二种表达式中的参数 $\phi$ 是相位移。当然，可以通过随机误差项扩展此类周期分量，使阻尼因子和相位移 $\phi$ 随时间演变。然而，周期长度 $\lambda$ 被假设为固定，因为它通常代表物理世界中的常数，例如年度周期。此随机版本周期的具体公式有些数学性质，此处省略。

此表达式的参数也可以针对特定数据序列进行估计。这样，可以引入太阳黑子活动等现象。此外，允许依赖于多个频率 $\lambda$ 的周期，因为许多周期问题可以纳入模型。傅里叶级数的数学理论表明，这一特性允许使用周期分量对每个周期函数进行参数化。具有长季节长度的时间序列可以使用仅几个周期和仅几个参数拟合得很好。一个例子是每周时间序列数据，它包含长度约为52周的季节结构。该结构可以通过仅几个三角分量拟合，而不是通过52个每周虚拟变量。有关使用观测数据的示例，请参见第13.4节。

除了这些未观测分量外，原始序列还可以通过线性回归形式的自变量进行建模。这样，外部因素（例如每月交易日数量）的预期效应可以作为模型的明确部分纳入，并且残差序列（如 $\epsilon_t, \xi_t$ 等）的变异可以进一步减少。这遵循了包含所有已知效应以减少随机变异的正常统计原理。

在只有一个自变量的情况下，可以通过简单地将回归项添加到 $y_t$ 的模型中来减少随机变异，定义为

$y_t = \mu_t + \gamma x_t + \epsilon_t$

并且仍然在模型中包含水平分量和可能的其他分量。

作为进一步的改进，此回归系数 $\gamma$ 也允许像所有其他分量一样变化：

$y_t = \mu_t + \gamma_t X_t + \epsilon_t$

\(\gamma_t = \gamma_{t-1} + v_t, \quad v_t \sim N(0, \sigma_v^2)\)

这引入了另一个残差系列 \(v_t\)，它被假设为独立、同分布，并且也与模型中先前引入的所有残差系列独立。同样，方差 \(\sigma_v^2 = 0\) 的值对应于回归系数恒定的情况，而方差 \(\sigma_v^2\) 的正值允许时变回归系数。

另一种可能的扩展是允许自变量通过引入样条函数以非线性方式作用，以便可以拟合因变量和自变量之间的任何平滑关系。

所有模型都可以用于预测，假设最终状态也适用于未来观测。水平、趋势、季节分量等被视为静态。例如，具有时变水平和时变状态的模型预测为 h 个时间期后的值为

\(\hat{y}_{T+h} = \hat{\mu}_T + h \times \hat{\beta}_T.\)

许多具有未观测分量的模型可以用Box-Jenkins ARIMA模型表示，但并非所有这些模型的变体都如此。与传统的Box-Jenkins分析相比，未观测分量模型类的建模可能性较少。但未观测分量模型通常比ARIMA模型更直观地识别和表述。因为它们在SAS中易于估计，它们为许多用户提供了时间序列分析的首选框架。建模的目的当然是为了了解观测时间序列的结构。在修正交易日、外部因素和无关不规则效应后，实际水平是多少？序列的季节部分是什么，外部因素如何影响序列？这种洞察可以被视为更正式的参数模型构建过程中的第一个探索性步骤。

### 10.4 未观测分量模型的估计

所有未观测分量模型都是所谓状态空间模型的变体，这些模型常用于统计学的技术应用。它们基于未观测水平分量是真实值这一概念进行定义。不幸的是，这个真实值受到添加到其中的噪声分量的干扰，从而产生观测值。简单的直觉导致这样的结论：各个分量是真实值，只能通过添加一些测量噪声来观测。

未观测分量的概念在技术科学中很突出，例如在信号理论中。对于这些学科中的数据序列，许多误差项很容易被理解为测量误差或噪声。周期分量可以是仅带有各种噪声观测到的无线电信号。对于技术应用，通过移除这些噪声分量来快速估计分量（即噪声的真实状态）就足够了。适当的统计分析无关紧要，因为问题不是科学性的，而只是实际性的。这就是为什么这一类模型的估计往往与其他类型统计模型的估计不同。

这些类型的模型是状态空间模型的特例。例如，参见Durbin and Koopman (2001)。这些模型通常由著名的卡尔曼滤波器的版本进行估计，该算法由许多作者改编，以便在比第7章中介绍的单变量模型复杂得多的模型中实现数值上快速有效的估计方法。（参见de Jong and Chu-Chun-Lin [2003]。）

卡尔曼滤波器用作递归，以便基于对观测值 \(y_1, ..., y_t\) 的了解来计算时间 t 时分量 \(\mu_t\) 的条件分布。这些观测值在观测时间 t 时是已知的。但是，估计时间 t 时未来观测值不可用，因此它们未包含在算法中。这是预测的基本情况；计算中仅使用时间序列的过去值。卡尔曼滤波器主要是一种基于观测序列过去值来预测状态当前和未来值的工具。它被称为滤波器，因为算法在每个时间点



将最新观测值作为输入。然后输出所有未观测分量状态的更新估计值。

使用卡尔曼滤波时，未观测分量及其对应的方差通过连续递归，被估计为多元高斯分布中的条件期望和条件方差。首先，根据每个特定分量的性质，选择适当的初始值，例如第一个观测值或所有观测值的平均值。在递归中，建立下一个观测值 y_t 与分量值（例如，时刻 t 的水平 μ_t）的条件多元分布，条件是基于截至 t - 1 时刻所有先前已知的可用信息。在这个多元分布中，在时刻 t，分量的条件期望和方差（同样条件于系列的新观测值 y_t）被推导为未观测分量（例如，μ_t 和方差）的估计值。这样一来，随着新观测值的到来，整个观测跨度的分量通过连续条件化来估计。算法反映了真实情况，因为每个时点的估计都使用了所有可用信息。

但卡尔曼滤波的思想可以进一步扩展。在其他情况下，重点可能是得到模型分量的最佳估计。例如，时刻 t 的水平分量 μ_t 可以在稍后的时间点进行估计，此时“未来”值 y_{t+1}, ... y_T 也已知。观测系列的这些未来值也包含关于参数的一些信息。从统计学角度来看，重点则从基于截至时间索引 t 的所有先前观测值 y_1, ... y_t 推导 μ_t 的条件分布，转变为基于整个观测集 y_1, ... y_T ... y_T 推导 μ_t 的条件分布。原则上，这种推导是通过向后运行卡尔曼滤波算法，利用所有可用的额外信息，连续更新条件期望来实现的。这种扩展估计称为平滑，与原始卡尔曼滤波算法中的滤波相对。

可以为参数建立似然函数，特别是方差 σ_ε^2 和 σ_η^2，以及回归系数和循环分量的波长。这个似然函数是 y_t 基于所有先前观测值 y_1, ... y_{t-1} 的条件分布的连续正态密度的乘积，因为递归过程输出了该条件分布的期望和方差。这个似然函数依赖于 σ_ε^2、σ_η^2 和 λ 等参数，然后可以通过数值最大化来估计这些参数。

### 10.5 SAS 中的状态空间模型

在 SAS 中，状态空间模型易于应用。它们通过 PROC UCM 进行估计，使用非常简单直观的语法来指定拟议模型中的分量，并生成丰富多样的图形。以下章节展示了 PROC UCM 用于不同结构时间序列的应用示例，以便至少能演示这些过程的许多功能中的一些。

SAS 还包含另一个过程 PROC STATEPACE，它也处理一般状态空间模型。然而，PROC STATEPACE 更通用，其语法更接近第 10.1 节中模型的原始数学表述。由于它需要仔细理解模型表述中的矩阵等内容，因此该过程不如 PROC UCM 易于应用。PROC STATEPACE 作为比更专用的 PROC UCM 更通用的过程的优势，当然在于它允许更通用的系统构建。

## 第 11 章：使用 PROC UCM 分析丹麦生育率

- 11.1 分量估计 ....................................................137
- 11.2 异常值检测............................................................139
- 11.3 模型扩展....................................................142

### 11.1 分量估计

在本节中，PROC UCM 被应用于分析 1901 年至 2009 年丹麦生育率序列。该序列在第 5 章和第 7 章中也被视为指数平滑和其他预测方法的示例。

在 Program 11.1 中应用 PROC UCM 的大部分代码行都是图形和输出分量的规范。在 ID 语句中，指定时间标识变量（在本示例中，为变量 year）。本特定示例的时间序列通过选项 interval=year 指定为年度观测值。要分解的时间序列名称，如同许多其他 SAS 过程一样，在 MODEL 语句中指定。OUTLIER 语句将在下一节中讨论。

### Program 11.1 PROC UCM 中的基本模型

```
ods graphics;
PROC UCM data=sashelp.Fertility;
   id year interval=year;
   model fertility;
   level plot=(filter smooth);
   outlier;
   estimate plot=all;
   forecast lead=24 plot=forecasts alpha=0.1;
   Run;
   ods graphics off;
```

水平分量中噪声序列的估计方差在输出窗口中打印；参见 Output 11.1.1。水平分量中估计创新项的方差 8964 很大。事实上，它比生育率年度变化的方差 8591 还要大，通过应用 PROC UNIVARIATE 可以看出。一个更相关的比较可能是年度差异的未校正平方和（除以观测值数量），它也等于 8964，并且也可以在 PROC UNIVARIATE 提供的输出中看到。实际影响是，拟合水平分量几乎与观测系列相等，残差几乎为零。

| 近似分量 | 参数 | 估计值 | 标准误差 | t 值 | Pr > \|t\| |
|---|---|---|---|---|---|
| 水平 | 误差方差 | 8964.21296 | 1219.9 | 7.35 | < .0001 |

对于水平分量，Program 11.1 中 LEVEL 语句的选项 plot=(filter smooth) 同时绘制了滤波和平滑图。滤波图（图 11.1）仅使用过去的观测值定义，因此仅包含早于但不晚于时刻 t 的观测值来计算时刻 t 的水平。在平滑版本（图 11.2）中，时刻 t 之前和之后的所有观测值都用于计算时刻 t 的水平，从而得到一个更平滑的事后图。这些图看起来非常相似，但由于平滑图基于更多观测值，观测期间的置信限更窄。

预测使用水平的最新观测值定义。由于迄今模型中未纳入趋势，预测形成一条恒定的水平线。对于更长的预测期，置信限较宽，即使在 FORECAST 语句中通过选项 alpha=0.1 指定置信水平为 α = 10%（而不是更常用的默认值 α = 5%）。请注意，在预测期间，滤波图和平滑图中预测的置信限是相同的。这是因为预测基于观测期间的所有可用观测值。

### 图 11.1 由滤波算法估计的生育率系列水平分量

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_146_0.png)

### 图 11.2 由平滑算法估计的水平分量

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_147_0.png)

### 11.2 异常值检测

残差在图 11.3 中绘制。此图（以及其他图）由 ESTIMATE 语句中的选项 plot=all 请求。最显著的残差出现在 1919 年和 1920 年，但 1941 年的正残差和 1960 年代末的负残差也似乎显著。OUTLIER 语句生成正式的异常值检验，如 Output 11.2 所示。在此检验中，对每个观测值应用每个年份的虚拟分量，如果该分量被检验为显著，则该观测值被打印为加性异常值。这些检验排除了潜在异常值对残差和水平分量的影响，因此结果并非对残差图中显示内容的简单复制。打印异常值的估计值是为虚拟分量估计的，该分量旨在补偿异常值。因此，Output 11.2 中估计值的符号与图 11.3 中相应残差的符号相反。如第 5.13 节所述，1919–1920 年的异常值可能是由于丹麦与日德兰南部地区重新统一期间的登记错误造成的。





### 图 11.3 生育率序列拟合水平模型的残差

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_148_0.png)

### 输出 11.2 异常值

| Obs | 年份 | 异常类型 | 估计值 | 标准误 | 卡方值 | 自由度 | Pr > ChiSq |
|---|---|---|---|---|---|---|---|
| 19 | 1919 | 加性异常值 | -268.00000 | 66.948536 | 16.02 | 1 | < .0001 |
| 20 | 1920 | 加性异常值 | 256.00000 | 66.948536 | 14.62 | 1 | 0.0001 |

### 图 11.4 基本模型对生育率序列的拟合与预测

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_149_0.png)

如前所述，1919 年的预测误差最大，但其余年份的拟合似乎良好。然而，仔细观察会发现，预测图（图 11.4）中的预测似乎总是滞后一年反映观测值！我们在第 5.3 节描述的预测中也观察到了这一现象。

ESTIMATE 语句中的 plot=all 选项还会生成一个面板图，即图 11.5。该面板包含残差的直方图和高斯概率图，表明正态分布误差的假设似乎是可接受的。图 11.5 面板中还包含的自相关图显示，滞后一至五阶存在一些正自相关。这意味着该模型只有在若干年的延迟后才能捕捉到生育率的新水平。前两个偏自相关为正，这表明自回归模型可能合适。在本章最后部分，我们将通过为残差纳入二阶自回归模型 AR(2) 来重新讨论这一自相关问题。

### 图 11.5 基本模型拟合的面板图

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_150_0.png)

在文本输出中，水平组件将按 LEVEL 语句中 print 选项的要求打印。您可以使用 ODS 表保存水平组件，以供作为其他序列模型的输入。预测默认会被打印。

### 11.3 模型的扩展

可以通过添加斜率组件来扩展该模型，以指定第 10.3 节中描述的趋势模型。为此，请包含一个 SLOPE 语句，如程序 11.2 所示。程序 11.2 中 SLOPE 和 LEVEL 语句的 plot=smooth 选项指定仅绘制水平组件和斜率组件的平滑版本。如图 11.6 所示，斜率组件根据观测序列中的局部趋势行为变化。斜率组件显示，生育率在头约 30 年呈下降趋势，但在随后约 50 年内生育率保持相对稳定，尽管存在较大波动。在头 30 年，斜率组件显著为负，在此期间生育率以稳定速率下降，但自 1930 年以来，斜率组件变得更加波动。从整体角度看，它可以被视为零，因为直觉上趋势不可能变化得如此之快。

### 图 11.6 平滑算法估计的斜率组件

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_151_0.png)

### 输出 11.3 水平和趋势方差的估计值

| 近似组件 | 参数 | 估计值 | 标准误 | t 值 | Pr > \|t\| |
|---|---|---|---|---|---|
| 水平 | 误差方差 | 7107.72776 | 1181.5 | 6.02 | <.0001 |
| 斜率 | 误差方差 | 212.36822 | 226.06561 | 0.94 | 0.3475 |

如输出 11.3 所示的估计方差表明，斜率的方差不显著。尽管有上述讨论，斜率可以被视为常数而非时变组件。通过在斜率语句中将方差固定为 0 来固定斜率。选项 var=0 将方差参数的初始值设为 0。选项 noest 指定该参数不与其他模型参数一起估计。

```
slope plot=smooth var=0 noest;
```

在这种情况下，斜率参数是一个常数。该常数斜率参数是显著的，如输出 11.4 中最后一次观测的水平和斜率组件状态表所示。估计系数 -21.3 在数值上大于其标准误的两倍。因此，生育率被建模为具有固定的负趋势。当然，这可以被视为对样本期间超过 100 年观测生育率的可接受粗略拟合。但是，在预测方面，查看预测图（图 11.7）时，这似乎不现实。稳定的线性下降生育率意味着丹麦人口很快将灭绝。程序 11.2 原始代码中的时变斜率组件（如图 11.6 所示）在最后几次观测中几乎为零。这对应于预测期间几乎水平的趋势，这更合理，即使方差参数仅为无显著性的正值。

### 输出 11.4 最后一次观测的估计水平和趋势

| 名称 | 估计值 | 标准误 |
|---|---|---|
| 水平 | 1842 | 9.964E-16 |
| 斜率 | -21.2685185 | 8.9190875 |

### 图 11.7 带有恒定趋势的丹麦生育率预测

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_152_0.png)

作为斜率组件的替代方案，您可以将周期组件纳入模型。该组件具有正弦曲线的形式，可由一些人口学考虑来辩护。在代码中，只需包含一个 CYCLE 语句即可轻松实现，如程序 11.3 所示。

### 程序 11.3 在 PROC UCM 中包含周期组件

```
ods graphics;
PROC UCM data = sasets.Fertility;
id year interval = year;
model fertility;
irregular;
cycle plot=smooth;
outlier;
estimate plot=all;
forecast lead=100 plot=forecasts alpha=0.1;
run;
ods graphics off;
```

这会产生一个波长为 53.6 年的周期，这太长，无法提供清晰的人口学解释。（参见输出 11.5。）波长可用作该序列头 50 年趋势行为的近似。阻尼因子估计为 1，在预测图（图 11.8）中明显是一个正弦曲线。该图将预测期延长至 100 年，以使预测特性更加明显。

### 输出 11.5 周期和水平方差的估计值

| 近似组件 | 参数 | 估计值 | 标准误 | 近似 t 值 | Pr > \|t\| |
|---|---|---|---|---|---|
| 水平 | 误差方差 | 7885.40044 | 1083.5 | 7.28 | <.0001 |
| 周期 | 阻尼因子 | 1.00000 | 0.0001376 | 7265.32 | <.0001 |
| 周期 | 周期 | 53.57975 | 4.20579 | 12.74 | <.0001 |
| 周期 | 误差方差 | 0.27539 | 0.31355 | 0.88 | 0.3798 |

### 图 11.8 使用周期模型对生育率序列进行预测

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_154_0.png)

如本章第一部分所述，仅将水平作为唯一组件的模型中存在一些自相关问题。自相关也存在于包含周期组件的模型和固定趋势斜率模型中。但在具有时变斜率的更灵活模型中，自相关问题消失了。PROC UCM 可以以多种方式将自相关引入模型，关于非观测组件模型的其他章节中对此进行了举例说明。在此分析中，滞后生育率变量（即模型中的因变量）被包含在 DEPLAG 语句中。该语句仅包含一个滞后，由选项 lag=1 指定。参见程序 11.4。

### 程序 11.4 在 PROC UCM 中包含滞后项

```
ods graphics;
PROC UCM data = sasts.Fertility;
id year interval = year;
model fertility;
deplag lag=1;
level plot=smooth;
outlier;
estimate plot=all;
forecast lead=100 plot=forecasts alpha=0.1;
run;
ods graphics off;
```

在程序 11.4 应用的 ESTIMATE 语句中，通过 plot=all 选项指定了所有可用图。其中包括一个更详细的自相关检验图，以对数坐标显示 p 值，并清楚地标出了检验中最显著的有趣水平。可以清楚地看到，图 11.9 中所有滞后项的这些检验的 p 值均在 1% 界限或以下，这意味着仅用因变量的一个滞后仍未解决自相关问题。





### 图 11.9 对数尺度下自相关检验的 p 值检验

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_155_0.png)

该数据系列的自相关问题可以通过包含两个滞后项而不是仅包含一个因变量的滞后项来解决，该操作由以下语句提供：

```
deplag lag=2;
```

lag=1 参数不显著，但 lag=2 参数明显显著；请参见输出 11.6。无自相关的白噪声检验显示 p 值明显高于 10%，且模型拟合被接受。（参见图 11.10。）然而，生成的模型更多是描述性的而非可解释的，因为对 lag=2 参数的严格解释是丹麦女性每两年生育一次。预测绝对不优于第 5.3 节中由 PROC ESM 计算的预测，后者是一种更简单的预测程序。

### 输出 11.6 估计的滞后参数和水平成分方差

| 近似分量 | 参数 | 估计值 | 标准误 | t 值 | Pr > \|t\| |
|---|---|---|---|---|---|
| 水平 | 误差方差 | 7824.68635 | 1074.8 | 7.28 | < .0001 |
| 因变量滞后 | Phi_1 | 0.14886 | 0.09277 | 1.60 | 0.1086 |
| 因变量滞后 | Phi_2 | 0.29284 | 0.09249 | 3.17 | 0.0015 |

### 图 11.10 包含两个滞后项的模型残差的自相关检验

### 生育率残差白噪声检验 P 值

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_156_0.png)

## 第 12 章：使用 PROC UCM 分析美国电子商务

- 12.1 分量估计 ....................149
- 12.2 回归分量 ............................155
- 12.3 模型拟合 ........................................158

### 12.1 分量估计

本章将 PROC UCM 应用于电子商务序列的分析，该序列在第 6.5 节中也曾被考虑。PROC UCM 的此应用旨在展示该过程的一些更高级建模能力，包括使用自变量。然而，在程序 12.1 所示的第一个应用中，仅使用一个简单的水平-趋势模型（也在第 11 章中使用）与季节分量相结合。三个分量由 LEVEL、SLOPE 和 SEASON 语句指定。在 SEASON 语句中，季节长度指定为 4，因为该序列是季度数据。绘图选项已设置，以便仅绘制平滑的分量估计值。

```
Program 12.1 Decomposition by PROC UCM into a level, a trend, and a seasonal component
ods graphics;
PROC UCM data=sasets.E_commerce;
   id date interval=quarter;
   model E_commerce;
   level plot=smooth checkbreak;
   slope plot=smooth;
   season length=4 plot=smooth s_annual);
   outlier ;
   estimate plot=(panel);
   forecast lead=24 plot=forecasts alpha=0.1;
   run;
ods graphics off;
```

在图 12.1 中，结果似乎有些令人失望。在 2007–2010 年金融危机期间，斜率分量变化迅速，斜率在两个季度内从显著正变为显著负。通过查看图 12.2 所示的估计水平序列，可以将此结果解释为危机的影响。与第 11 章中的生育率示例一样，这并非自然预期的结果。直觉上，趋势必须具有持续性，即使它随时间变化，也只允许很小的波动。换句话说，斜率分量的估计方差过高。可以通过为斜率分量的方差指定较低值来补救此问题。

### 图 12.1 程序 12.1 估计的斜率分量

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_158_0.png)

### 图 12.2 使用程序 12.1 估计的水平成分

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_158_1.png)

### 输出 12.1 估计的分量方差和拟合统计量

| 近似分量 | 参数 | 估计值 | 标准误 | t 值 | Pr > \|t\| |
|---|---|---|---|---|---|
| 水平 | 误差方差 | 5285.26022 | 526162.5 | 0.01 | 0.9920 |
| 斜率 | 误差方差 | 324902 | 291936.4 | 1.11 | 0.2657 |
| 季节 | 误差方差 | 203445 | 86369.6 | 2.36 | 0.0185 |

| 基于残差的拟合统计量 |
|---|
| 均方误差 | 2154291 |
| 均方根误差 | 1467.75038 |
| 平均绝对百分比误差 | 4.41064 |
| 最大百分比误差 | 11.28691 |
| R-Square | 0.98121 |
| 调整后 R-Square | 0.98010 |
| 随机游走 R-Square | 0.87429 |
| Amemiya 调整后 R-Square | 0.97789 |

输出 12.1 给出了估计参数和模型拟合的一些诊断信息。斜率和水平成分的方差均不显著。拟合几乎完美，R^2 = 0.98。这清楚地表明模型参数过多，导致过于完美的拟合，模型所提供的信息不超过观测序列本身。一种可能性是在数值估计算法中固定某个方差。在下面的语句中，斜率被固定为常数值，因为斜率过程的创新方差固定为 0。这样一来，对于电子商务量，包含了一个固定线性趋势的模型，尽管截距是变化的。

```
slope plot=smooth var=0 noest;
```

这可能是这些数据的一个合理可能性，但也有可能指定一个正方差（但小于输出 12.1 中的估计值）效果会更好。通过以下方式指定方差为 10000：

```
slope plot=smooth var=10000 noest;
```

对于此规范，参数估计似乎合理，拟合并不差多少；请参见输出 12.2。斜率分量变化很小，因此趋势更加稳定；请参见图 12.3。水平图（图 12.4）更精确地模拟了电子商务增长可能的潜在趋势，2009 年左右呈现更清晰的 U 形。此外，预测期间的置信区间比图 12.2 中的情况要小得多，后者将估计趋势纳入了模型。

### 图 12.3 使用小固定方差估计的斜率分量

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_160_0.png)

### 图 12.4 使用小斜率分量方差估计的水平成分

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_160_1.png)

### 输出 12.2 固定斜率分量方差模型中的水平和季节分量方差

自由参数的最终估计

| 近似分量 | 参数 | 估计值 | 标准误 | t 值 | Pr > \|t\| |
|---|---|---|---|---|---|
| 水平 | 误差方差 | 821546 | 260935.8 | 3.15 | 0.0016 |
| 季节 | 误差方差 | 168271 | 66804.7 | 2.52 | 0.0118 |

基于残差的拟合统计量

| 统计量 | 值 |
|---|---|
| 均方误差 | 2148076 |
| 均方根误差 | 1465.63158 |
| 平均绝对百分比误差 | 4.57456 |
| 最大百分比误差 | 9.31656 |
| R-Square | 0.98126 |
| 调整后 R-Square | 0.98073 |
| 随机游走 R-Square | 0.87465 |
| Amemiya 调整后 R-Square | 0.97912 |

如果通过选项 var=0 和 noest 固定斜率分量，则斜率为常数，估计值 850 将作为输出 12.3 表格中最后一观测值的估计值打印。结论是，电子商务价值每季度稳步增长 8.5 亿美元，已调整季节性变化。这一趋势部分归因于通货膨胀和经济增长，但也反映了观测期间电子商务日益重要的地位。

### 输出 12.3 完全固定斜率情况下最后一观测值的水平和斜率分量估计

趋势信息（基于最终状态）

| 名称 | 估计值 | 标准误 |
|---|---|---|
| 水平 | 39079.26529 | 525.83297 |
| 斜率 | 850.2624813 | 148.30879 |

预测图（图 12.5）在观测期呈现合理的拟合。未来几年的预测也似乎可以接受，即使固定线性趋势延伸到无限未来也是不可能的。





### 图 12.5 使用 PROC UCM 预测美国电子商务

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_162_0.png)

SEASON 语句中的选项 plot=(smooth s annual) 指定绘制季节性分量的平滑估计值，并将每个季度的虚拟变量与年份一起绘制，以便观察季节性结构随年份的变化。对于两个图，均指定了平滑版本。如果需要滤波版本，请将选项更改为 plot=(filter s annual)。这些图显示于图 12.6 和 12.7 中，每个图仅显示两个季度的图。在数据集中，第一个可用观测值是 1999 年第四季度的电子商务数据。因为这是第一个估计的虚拟变量，所以它被标记为季节性因子 1（尽管它是第四季度），因此被绘制为图 12.6 中两个图的第一个图。第四季度的虚拟变量从 2000 年到 2010 年迅速增加，这可能表明越来越多的圣诞礼物是通过互联网由典型美国家庭购买的。推测在早期，电子商务主要由其他类型的商品使用，或许并非由典型美国家庭使用。季节性虚拟变量定义为随机变量，在四个季度的序列中总和几乎为 0。（参见第 10.3 节。）第四季度虚拟变量增加的事实导致其他三个虚拟变量减少。这种效应在第一季度最大，即图 12.6 的第二个图。

### 图 12.6 第四季度和第一季度的季节性分量

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_163_0.png)

### 图 12.7 第二季度和第三季度的季节性分量

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_163_1.png)

### 12.2 回归分量

在以下应用中，演示了 PROC UCM 为在模型中包含回归项所提供的各种可能性。在建模电子商务量时，将总零售额作为自变量包含在内。如程序 12.2 所示，自变量以常数回归系数包含在内，如同通常的线性回归模型。自变量只需在 MODEL 语句中指定。当然，也可以使用相同的语法包含多个自变量，如同 SAS 中的其他回归过程。

### 程序 12.2 在 PROC UCM 中包含自变量回归变量

```
ods graphics;
PROC UCM data=sasets.E_commerce;
   id date interval=quarter;
   model E_commerce=total_retail;
   level plot=smooth;
   slope plot=smooth var=0 noest;
   season length=4 plot=smooth;
   outlier ;
   estimate plot=(panel residual);
   forecast lead=24 plot=forecasts alpha=0.1;
run;
ods graphics off;
```

### 输出 12.4 估计的回归系数和分量方差

| 大致分量 | 参数 | 估计值 | 标准误 | 大致 t 值 | 大致 Pr > \|t\| |
|---|---|---|---|---|---|
| 水平 | 误差方差 | 300788 | 100024.5 | 3.01 | 0.0026 |
| 季节性 | 误差方差 | 159410 | 53306.7 | 2.99 | 0.0028 |
| Total_retail | 系数 | 0.03873 | 0.0058734 | 6.59 | <.0001 |

回归系数与分量方差一起估计；参见输出 12.4。参数估计表显示，值 0.039 明显显著。它表明电子商务量约占总零售价值的 4%。斜率分量被估计为常数，因为该分量的方差固定为 0。斜率的值在输出 12.5 中给出为 633，略低于不包含自变量的模型中的值 850，如输出 12.3 所示。由于该模型中的斜率分量描述了电子商务日益增长的重要性，因此回归仅描述了与总零售额成比例的电子商务部分。这部分可能是由于通货膨胀、经济增长或以相同方式影响两个序列的其他因素造成的。然后，这种回归解释了为什么斜率从每年稳定增加 850 亿美元减少到仅 633 亿美元。该模型规范中的季节性分量允许电子商务和总零售额具有不同的季节性结构。同样，显著的上升趋势对应于电子商务相对于总零售额更快速的增长。

### 输出 12.5 完全固定斜率的最后观测值的水平和斜率分量估计

| 名称 | 估计值 | 标准误 |
|---|---|---|
| 水平 | 2014.52558 | 5645.98 |
| 斜率 | 632.9412566 | 92.546612 |

显然，模型必须考虑到观察期内电子商务相对于总零售价值的重要性有所增加。如果允许回归系数随时间变化，则可以将此事实纳入模型。这是通过在程序 12.3 中使用 RANDOMREG 语句来实现的，作为程序 12.2 中 MODEL 语句指定的固定回归的替代方案。通过将水平的方差设置为 0 来固定水平，以避免过度参数化，并且不包含斜率分量。趋势仅由自变量（即总零售额）描述，总零售额呈上升趋势。电子商务日益增长的重要性现在由随时间变化的回归系数描述。

### 程序 12.3 在 PROC UCM 中允许随时间变化的回归系数

```
ods graphics;
PROC UCM data=sasets.e_commerce;
  id date interval=quarter;
  model E_commerce;
  randomreg Total_retail /plot=smooth;
  level plot=smooth var=0 noest;
  season length=4 plot=smooth;
  outlier ;
  estimate plot=(panel residual);
  forecast lead=24 plot=forecasts alpha=0.1;
  run;
ods graphics off;
```

随时间变化的回归系数的平滑版本由 plot=smooth 选项绘制。请注意，此选项在 RANDOMREG 语句前必须加斜杠（/），但 LEVEL、SLOPE 或 SEASON 语句中的选项不需要斜杠。回归系数的图（图 12.8）显示，系数从 2000 年的 0.03（即总零售额的 3%）增加到 2010 年的 0.06。如果在代码中包含斜率分量，则回归系数会变得更加恒定，值仅从 0.036 上升到 0.040。

图 12.9 所示的季节性分量随年份变化。事实上，季节性尖峰已从第一季度移至第四季度。请记住，该模型中的季节性不是针对电子商务本身的值，而是针对使用总零售额作为输入变量的回归中的残差。这意味着图 12.9 的解释与图 12.6 和 12.7 的解释不同。这些不同解释的一个可能原因是跟踪电子商务量存在问题。近年来，实际交易被观察到的时间反映了其实际发生的时间，而在以前年份，归因于圣诞销售的电子商务可能要到下一年初才会被登记。

### 图 12.8 随时间变化的回归系数

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_165_0.png)

### 图 12.9 具有随时间变化回归系数的模型中的季节性分量

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_166_0.png)

### 12.3 模型拟合

残差与用于模型拟合的诊断图面板一起绘制，如 ESTIMATE 语句中的 `plot=(panel residual)` 选项所指定。（参见图 12.10 和 12.11。）从残差图面板来看，模型拟合似乎是可以接受的，因为似乎不存在自相关问题。此外，正态性假设似乎也是可以接受的。

### 图 12.10 提前一个季度的预测误差

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_167_0.png)

### 图 12.11 模型拟合的诊断图

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_167_1.png)





残差图，图 12.10，可能表明存在一些异方差性问题，因为残差的方差似乎随年份增加。第二个观测值的残差在数值上很大，但这可能是由于预热问题造成的，且没有任何计量经济学上的重要性。估计的季节性分量具有增加的振幅，这也表明存在异方差性。（参见图 12.9。）然而，这是自然的。将残差和季节性描述为相对特征而非绝对术语，更为现实。

在大多数计量经济学建模中，这种增加的变化通常需要对数变换。然而，PROC UCM 不提供乘法版本或其他变换可能性，不像 PROC ESM 用于指数平滑，PROC X12 用于季节调整那样。在 PROC UCM 的应用中，多重性建模的唯一可能性是对经过对数变换的序列进行建模，然后再通过指数函数进行逆变换。

PROC UCM 中的所有时间变化分量、系数等在很大程度上使得此类变换在模型构建中变得多余，如本节中的应用所示。允许模型的每个部分随时间演变，使得在寻找有用结果的过程中，齐次性和平稳性条件变得不必要。此外，在许多情况下，需要以原始尺度获得结果。通过对数变换和指数逆变换获得的结果很难向非数学受众传达，而非数学受众通常只要求结果。

出于这个原因，如果您需要结果但又不想最终得到一个经过彻底测试的真正的统计建模，PROC UCM 是一个安全的选择。此外，易于编码和产生的丰富图形是 PROC UCM 非常有吸引力的特性。

## 第 13 章：使用未观测分量模型对北极冰盖序列进行分析

- 13.1 时间序列 ....................................................161
- 13.2 汇总为年度平均值 ............................161
- 13.3 汇总为月度平均值 ...........................168
- 13.4 汇总为周度平均值.............................173
- 13.5 汇总为每两天观测一次的序列 ......179
- 13.6 每日序列分析....................................181
- 13.7 结语 .............................................185

### 13.1 时间序列

在本章中，未观测分量模型的思想被应用于北极海洋总冰盖的一系列观测值。该系列包含从 1978 年 11 月 1 日至 1987 年 8 月 19 日每两天进行一次的观测。在那之后，它包含每日观测直到 2007 年底。该系列被汇总到多个层次，以展示 PROC UCM 提供的各种可能性。汇总是使用 PROC TIMESERIES 执行的，如第 3.2 节所述，但非常简短的代码被重复，以便清楚每次调用 PROC UCM 时应用的是哪个汇总层次。

### 13.2 汇总为年度平均值

在程序 13.1 中，通过应用 PROC TIMESERIES 将该系列汇总为年度平均值。由于只有 1978 年最后两个月的冰盖数据可用，因此无法计算 1978 年全年的平均冰盖。在 PROC TIMESERIES 的应用中，这意味着 WHERE 语句删除了 1979 年 1 月 1 日之前的观测值，这展示了 SAS 设施在处理日期变量方面的灵活性。最终的年度平均值系列包括 1979–2007 年的数据，总共产生 29 个观测值。

PROC UCM 需要一个 ID 语句来指定时间变量，该变量应为 SAS 日期变量。此外，您应使用此类间隔的正确 SAS 表示法指定间隔。程序 13.1 中 PROC UCM 的应用拟合了一个同时包含时间变化水平分量和时间变化斜率分量的模型，使用第 10.2 节中描述的模型。已拟合水平和斜率分量的平滑版本被绘制出来。ESTIMATE 语句中的选项 plot=(residual panel) 会生成由残差形成的时间序列图、残差自相关的面板图，以及残差的直方图和正态概率图。

### 程序 13.1 对年度汇总冰盖序列应用 PROC UCM

```
PROC TIMESERIES data=sasts.Arctic_ice_daily out=Arctic_ice_yearly;
  id date interval=year accumulate=average;
  var_numeric;
  where date > '31dec1978'd;
  run;

  ods graphics;
  PROC UCM data=Arctic_ice_yearly;
    id date interval=year;
    model Total=Arctic;
    level plot=smooth;
    slope plot=smooth;
    estimate plot=(residual panel);
    forecast lead=10 plot=all alpha=0.1;
    run;

  ods graphics off;
```

两个拟合分量的余项估计方差在文本输出中打印；参见输出 13.1。斜率分量的误差方差非常接近 0，这意味着斜率系数在整个时间段内几乎是常数。水平分量的误差项相当大，因为水平在观测期间有所变化。

### 输出 13.1 水平和斜率分量方差的估计值

| 分量 | 参数 | 估计值 | 近似标准误 | t 值 | 近似 Pr > \|t\| |
|---|---|---|---|---|---|
| 水平 | 误差方差 | 69478129092 | 1.89096E10 | 3.67 | 0.0002 |
| 斜率 | 误差方差 | 9811.72247 | 5057544.1 | 0.00 | 0.9985 |

出于这个原因，斜率误差方差在 SLOPE 语句中通过选项 variance=0 和 noest 被固定。

```
slope plot=smooth variance=0 noest;
```

### 图 13.1 具有固定斜率参数的模型中的预测

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_171_0.png)

在此应用中，水平分量的方差显著为正，且水平分量仅带有很小的残差地跟随观测序列。为了让人了解模型拟合情况，FORECAST 语句中指定了预测图。预测通过选项 alpha=0.1 以 90% 置信限绘制，而不是默认的 95% 置信；参见图 13.1。模型结构由负趋势主导，这在预测期也很明显。在打印输出中，斜率分量的估计值出现；参见输出 13.2。由于该值大约是其标准差的 1.5 倍，斜率不显著，但这可能是由于观测值数量相当少。

### 输出 13.2 最后一次观测的水平和斜率分量估计值

趋势信息（基于最终状态）

| 名称 | 估计值 | 标准误 |
| :--- | :--- | :--- |
| 水平 | 8717149.282 | 0.0039063 |
| 斜率 | -61676.9409 | 49814.238 |

### 图 13.2 具有固定斜率参数的模型的拟合

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_172_0.png)

用于判断模型拟合的面板图，图 13.2，清楚地表明存在自相关问题，因为一阶自相关显著为负。PROC UCM 可以以多种方式建模此类自相关，本章展示了其中的多种方法。一种可能性是使用 AUTOREG 语句将自回归分量叠加到模型中。然而，这将一个新的随机分量引入模型，对于如此短的序列来说，这多了一个。因此，更可取的是通过将其方差固定为 0 来同时将水平分量固定为常数值。生成的代码见程序 13.2。

### 程序 13.2 在年度汇总序列的应用中包含自回归分量

```
ods graphics;
PROC UCM data=Arctic_ice_yearly;
id date interval=year;
model Total_Arctic;
autoreg plot=smooth;
level plot=smooth variance=0 noest;
slope plot=smooth variance=0 noest;
estimate plot=all;
forecast lead=10 plot=all alpha=0.1;
run;
ods graphics off;
```

对于 ESTIMATE 和 FORECAST 语句，都会构建所有可用图。一个示例是平滑趋势图，如图 13.3 所示，该图绘制了观测值和水平/斜率分量，后者在预测期内继续。负趋势清晰可见，拟合似乎合理，但对于最后三个观测值，趋势似乎比观测期初更陡峭。在第一次尝试建模趋势时，使用了时间变化斜率，因为趋势似乎有所变化。但只有三个观测值太少，无法捕捉新趋势。出于这个原因，在允许同时具有时间变化-



水平和斜率各异，这三个观测值由水平分量建模，而非由变化的斜率参数建模。

自回归分量如图 13.4 所示。自回归参数估计为 0.35。这是正的，以便拟合残差符号中的系统性行为，例如 1997 年至 2004 年的许多正残差以及最后三个观测值的负残差。

### 图 13.3 带自回归分量模型中估计的固定趋势

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_173_0.png)

### 图 13.4 估计的自回归分量

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_174_0.png)

该模型结构与第一个模型不同。水平分量和斜率分量均固定，使得自回归分量成为模型中唯一的随机元素。该分量是平稳的，这就是图 13.5 中置信区间更短的原因。尽管在 Program 13.1 的动态规范中连续添加创新项会导致图 13.1 中在较大预测期限下预测方差无限增加，但对于平稳分量，预测方差有上限。参见图 13.5，该图还显示了自回归作为预测函数小曲率的影响。

### 图 13.5 带自回归分量模型中的预测

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_175_0.png)

自相关问题通过添加该分量得到解决。ESTIMATE 语句中 plot-all 选项指定的众多图表中，包含一个白噪声检验图，用于检验假设：各单独滞后的残差序列自相关均为 0（参见图 13.6）。这些检验的 p 值均高于 10%，因为所有估计的自相关均低于 0.1 水平线。请注意，滞后 1 和 2 的残差自相关已从检验中排除，由图表中的阴影部分指示。这样做的原因是，拟合的自回归模型旨在解释这些自相关。

### 图 13.6 零自相关的检验 p 值

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_176_0.png)

### 13.3 聚合至月平均值

在 Program 13.3 中，观测序列首先由 PROC TIMESERIES 聚合为月平均值序列，随后将 PROC UCM 应用于得到的月度序列。积分阶数由 ID 语句中的选项 interval=month 指定，同时指定时间索引变量 date 的名称。模型中必须包含季节分量。季节分量的参数固定，因为方差由选项 var=0 和 noest 设置为 0。此外，水平和斜率均固定，因此唯一的随机分量是不规则分量。该模型是趋势线与固定月度虚拟参数之和，再加上一系列独立同分布变量。趋势线和季节虚拟参数的参数从数据中估计。然而，该模型中的不规则分量不同于常规回归设置中的余项，因此也存在残差。

### Program 13.3 对北极冰覆盖月度聚合序列应用 PROC UCM

```
PROC TIMESERIES data=sasts.Arctic_ice_daily out=Arctic_ice_monthly;
  id date interval=month accumulate=average;
  var numeric;
run;

ods graphics;
PROC UCM data=Arctic_ice_monthly plots=all;
  id date interval=month;
  model Total_Arctic;
  irregular
    level var=0 noest;
    slope var=0 noest;
    season length=12 print=smooth var=0 noest;
estimate extradiffuse=3;
forecast lead=120 plot=all alpha=0.1;
run;
ods graphics off;
```

不规则分量的方差在自由参数估计表中打印。固定水平和斜率参数在观测期最后一次观测的状态表中打印。这些表在 Output 13.3 中显示。由于这些参数对所有观测均为常数，这些值可视为估计参数，输出中也提供了标准差。负斜率高度显著。由于该斜率为常数，随其他所有图表一起请求的平滑斜率图只是一条直线水平线，这当然是无信息量的。

### Output 13.3 带不规则分量及固定水平和斜率分量模型中的估计

| 分量 | 参数 | 估计值 | 标准误 | t 值 | 近似 Pr > \|t\| |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 不规则 | 误差方差 | 1.103535E11 | 8501316590 | 12.98 | < .0001 |
| | | | | | |
| | 趋势信息（基于最终状态） | | | | |
| | 名称 | 估计值 | 标准误 | | |
| | 水平 | 9301311.611 | 35446.83 | | |
| | 斜率 | -3789.14029 | 175.80441 | | |

季节分量仅为 12 个虚拟参数，由 print=smooth 选项在文本输出中打印。Output 13.4 包含前 12 个值，因为其余观测值的数字是简单的重复。这 12 个估计值在文本输出中每年重复一次。它们也被绘制出来，但由于整个观测期相当长，水平轴太短，无法在图中看到任何细节。一年中的 12 个季节虚拟参数之和为 0。否则，季节分量将影响水平和斜率分量。

### Output 13.4 估计的固定季节分量

| 观测值 | 日期 | 分量估计值 | 标准误 | 90% 置信限 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | NOV1978 | -471369.006 | 58144.037 | -567007.436 -375730.576 10140657.8 |
| 2 | DEC1978 | 1437257.244 | 58144.037 | 1341618.814 1532895.673 11944611.31 |
| 3 | JAN1979 | 2738305.526 | 59051.247 | 2641174.868 2835436.183 13317814.13 |
| 4 | FEB1979 | 3449759.999 | 59049.153 | 3352632.785 3546887.213 13996304.43 |
| 5 | MAR1979 | 3534418.629 | 59047.583 | 3437293.998 3631543.260 14085632.38 |
| 6 | APR1979 | 2935865.583 | 59046.536 | 2838742.674 3032988.492 13471874.53 |
| 7 | MAY1979 | 1639082.995 | 59046.013 | 1541860.947 1736305.043 12214781.93 |
| 8 | JUN1979 | -277742.971 | 59046.296 | -374865.119 -180620.823 10447391.93 |
| 9 | JUL1979 | -2875745.73 | 59046.536 | -2972868.64 -2778622.82 7805637.94 |
| 10 | AUG1979 | -4531772.75 | 59047.583 | -4628897.38 -4434648.12 6188908.13 |
| 11 | SEP1979 | -4791423.89 | 59049.15 | -4888551.11 -4694296.68 5743985.33 |
| 12 | OCT1979 | -2842595.93 | 59051.247 | -2939726.58 -2745465.27 7320304.60 |

在 Program 13.3 中，所有可用图表均由过程调用中的 plots=all 选项构建。这些图表中的许多以不同方式讲述同一个故事（例如，冰覆盖率在下降，且序列包含主要季节分量）。这在趋势图（图 13.7）中可见。该图显示趋势线和观测值，由于季节变化，观测值以系统性方式偏离趋势线。

### 图 13.7 具有明显季节模式的月度数据模型中的趋势

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_178_0.png)

ESTIMATE 语句中的选项 extradiffuse=3 将前三个残差从残差图和残差诊断检验中排除。这是因为，仅在少数几次观测后，估计程序无法适应实际情况，使得这些前几个残差变得可疑。然而，视情况而定，排除的另一个原因可能是，首次观测的测量变异度大于序列的其余部分。对于该序列，前三个残差在数值上较大，且其标准差非常大，以至于干扰了模型检验。此外，无法通过提供的图表判断模型拟合优劣，因为垂直轴会变得太长，无法容纳这些残差的置信限。

排除前三个残差后的残差图（图 13.8）呈现出一幅混乱的图景。序列很长，但主要发现是最后几个残差显著为负，这意味着趋势无法捕捉观测期最后几年更加加速的去冰过程。关于残差分布，这些较大的负值导致左尾较厚，这在残差面板图左上角的概率图（图 13.9）中清晰可见。因此，分布不服从正态分布。

残差图（图 13.8）的另一个发现是，残差符号在某种程度上是系统性的，因为许多连续残差具有相同的符号。这是可以预期的。有些冬天寒冷而另一些冬天温暖是常见的，这会导致许多连续月份出现大量或少量冰覆盖。





这些现象在统计学上由自相关性的概念来解释，这意味着相邻月份的残差呈正相关。自相关图显示在图 13.9 的残差面板图中。面板左下角的自相关函数显示呈指数衰减的自相关。面板右下角的偏自相关函数显示具有约 0.7–0.8 值的独特一阶偏自相关。其余的偏自相关似乎不显著。这种行为是识别一阶自回归模型 AR(1) 的标准图景，如第 7 章所述。二阶偏自相关也可能显著。结合自相关函数整体图景中的循环行为，这可能表明二阶自回归 AR(2) 是一个更好的模型。

图 13.8 程序 13.3 中模型的预先一步预测误差

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_179_0.png)

图 13.9 模型拟合图

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_180_0.png)

由于模型包含不规则分量，一种简单的可能性是将此分量指定为自回归噪声序列，而不是作为其他模型分量之上的独立随机项分量。二阶自回归模型由 IRREGULAR 语句中的选项 p=2 指定。

```
irregular p=2;
```

所有季节性 ARMA 模型都可以以这种方式指定不规则分量。借助这些功能，PROC UCM 可以被视为 SAS 中其他计量经济时间序列过程的替代方案，例如 PROC AUTOREG、PROC ARIMA 和 PROC VARMAX。航空公司模型平稳部分的 ARMA(0,1)xARMA(0,1) 由以下代码中的 IRREGULAR 语句指定。完整航空公司模型 ARMA(0,1,1)xARMA(0,1,1) 的差异由 DEPLAG 语句指定。参见第 7 章。

```
deplag lags=(1) (12) phi=1 1 noest;
irregular q=1 sq=1 s=12;
```

在 5% 水平下检验时，估计的二阶参数显著，但其数值接近 0，因此在实践中，是否包含此项对模型拟合没有影响。参见输出 13.5。

输出 13.5 AR(2) 不规则分量的估计值

| 分量 | 参数 | 估计值 | 近似标准误 | t 值 | 近似 Pr > \|t\| |
|---|---|---|---|---|---|
| 不规则 | 误差方差 | 47299277372 | 36438955337 | 12.98 | <.0001 |
| 不规则 | AR_1 | 0.84429 | 0.05229 | 16.14 | <.0001 |
| 不规则 | AR_2 | -0.11880 | 0.05441 | -2.18 | 0.0290 |

对于仅包含一阶自回归项的模型（由选项 p=1 指定），自相关检验在滞后 1 处显示出一定的显著性，但在 1% 检验水平下不显著，其余滞后的拟合被接受。参见图 13.10。

图 13.10 检验带有 AR(1) 项的模型中残差自相关为零

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_181_0.png)

### 13.4 聚合至周平均值

对于周数据，季节性当然也存在。然而，用于月数据的虚拟变量季节性规范需要估计 52 个参数，每年每周一个。这可以如程序 13.4 所示来完成。得到的季节性结构由数据期间每周的一个估计值组成，其形式看起来非常规则，类似于正弦曲线。很明显，可以利用这种规则性轻松减少自由参数的数量。参见图 13.11。

程序 13.4 对北极冰覆盖周聚合序列应用 PROC UCM

```
PROC TIMESERIES data=sasts.Arctic_ice_daily out=Arctic_ice_weekly;
id date interval=week accumulate=average;
var _numeric_;
run;

ods graphics;
PROC UCM data=Arctic_ice_weekly plots=all;
id date interval=week;
model Total_Arctic;
irregular ;
level var=0 noest;
slope var=0 noest;
season length=52 ;
estimate;
ods graphics off;
```

图 13.11 估计的季节性分量，由 52 个周虚拟变量组成

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_182_0.png)

用正弦波对季节性分量进行的替代参数化，对于仅取决于气象条件的季节性行为的时间序列通常很有用。在假设一年恰好包含 52 周的前提下，可以在数学上证明，每个季节性虚拟变量模型都等效于一个包含各种周期的正弦波的模型，这些周期构成了 52 周季节长度的谐波。谐波的周期长度为 52、52/2、52/3、52/4、... 2。这些正弦波由具有不同系数的余弦和正弦组成。在 PROC UCM 中，可以使用 SEASON 语句通过正弦波对季节性分量进行参数化。通过仅包含其中几个谐波，可以大幅减少估计参数的数量。

其他由于人类活动而具有季节性行为的序列，例如电子商务交易量，包含由于与天气条件完全无关的活动而产生的季节性（例如，圣诞节期间的购买）。在这些情况下，通过正弦波进行参数化可能需要太多谐波，使这种季节性规范不那么有吸引力。如果周数据包含气象季节性之外的此类季节（例如，情人节的影响），可以通过在回归类型模型中使用自变量将其纳入模型。剩余的季节性变化可以使用仅几个正弦波进行参数化。

程序 13.5 通过谐波对季节性变化进行参数化的编码

```
PROC TIMESERIES data=sasts.Arctic_ice_daily out=Arctic_ice_weekly;
id date interval=week accumulate=average;
var _numeric_;
run;
```

```
ods graphics;
PROC UCM data=Arctic_ice_weekly plots=all;
id date interval=week;
model Total_Arctic;
irregular ;
level var=0 noest;
slope var=0 noest;
season length=52 type=trig print-harmonics ;
estimate;
run;
ods graphics off;
```

对于周数据序列，程序 13.5 在不切实际地假设一年恰好包含 52 周的前提下，指定了使用正弦波的季节性分量。在此代码中，将打印所有谐波——周期长度——的权重。结果表明，只有 1 和 2，也许还有周期 5 是显著的。参见输出 13.6。模型中仅包含前两个谐波，通过以下语句中的 keep 参数实现：

```
season length=52 type=trig print-harmonics keep=1 2;
```

以减少参数的数量（keep 源自“keep harmonics”）。

输出 13.6 周聚合序列所有谐波分量的估计值

基于最终状态的三角季节谐波分析

| 名称 | 季节长度 | 谐波 | 周期 | Chi-Square | DF | Pr > ChiSq |
|:---|:---|:---|:---|:---|:---|:---|
| 季节 | 52 | 1 | 52.00000 | 8988.83 | 2 | <.0001 |
| 季节 | 52 | 2 | 26.00000 | 232.46 | 2 | <.0001 |
| 季节 | 52 | 3 | 17.33333 | 1.97 | 2 | 0.3730 |
| 季节 | 52 | 4 | 13.00000 | 5.99 | 2 | 0.0499 |
| 季节 | 52 | 5 | 10.40000 | 6.91 | 2 | 0.0316 |
| 季节 | 52 | 6 | 8.66667 | 2.55 | 2 | 0.2796 |
| 季节 | 52 | 7 | 7.42857 | 2.17 | 2 | 0.3387 |
| 季节 | 52 | 8 | 6.50000 | 0.31 | 2 | 0.8570 |
| 季节 | 52 | 9 | 5.77778 | 0.42 | 2 | 0.8113 |
| 季节 | 52 | 10 | 5.20000 | 0.30 | 2 | 0.8624 |
| 季节 | 52 | 11 | 4.72727 | 0.07 | 2 | 0.9646 |
| 季节 | 52 | 12 | 4.33333 | 0.17 | 2 | 0.9180 |
| 季节 | 52 | 13 | 4.00000 | 0.11 | 2 | 0.9451 |
| 季节 | 52 | 14 | 3.71429 | 0.05 | 2 | 0.9754 |
| 季节 | 52 | 15 | 3.46667 | 0.07 | 2 | 0.9667 |
| 季节 | 52 | 16 | 3.25000 | 0.00 | 2 | 0.9984 |
| 季节 | 52 | 17 | 3.05882 | 0.07 | 2 | 0.9637 |
| 季节 | 52 | 18 | 2.88889 | 0.04 | 2 | 0.9793 |
| 季节 | 52 | 19 | 2.73684 | 0.01 | 2 | 0.9957 |
| 季节 | 52 | 20 | 2.60000 | 0.00 | 2 | 0.9995 |
| 季节 | 52 | 21 | 2.47619 | 0.00 | 2 | 0.9995 |
| 季节 | 52 | 22 | 2.36364 | 0.07 | 2 | 0.9666 |
| 季节 | 52 | 23 | 2.26087 | 0.02 | 2 | 0.9882 |
| 季节 | 52 | 24 | 2.16667 | 0.02 | 2 | 0.9893 |
| 季节 | 52 | 25 | 2.08000 | 0.01 | 2 | 0.9964 |
| 季节 | 52 | 26 | 2.00000 | 0.01 | 1 | 0.9085 |

另一个问题是季节长度不是整数。精确来说，一年持续 365.24 天，因此根据天文学，周数为 365.24/7 = 52.18，这是一个非整数。可以通过应用循环分量而不是季节性分量来考虑这一点，以谐波正弦波的形式参数化季节性，如本序列所示。基本版本只是在 PROC UCM 中应用一个 CYCLE 语句，而不带周期长度等选项。打印和绘图选项是必要的，但要完成工作，只需要一个词：

```
cycle;
```

在打印输出中，将打印周期长度、阻尼因子和分量方差，以及水平和斜率的其他模型参数，例如。参见输出 13.7。

输出 13.7 具有单个循环分量的模型的估计值

| 分量 | 参数 | 估计值 | 标准误 | t 值 | 近似 Pr > \|t\| |
|---|---|---|---|---|---|
| 不规则 | 误差方差 | 122348 | 2484385.5 | 0.05 | 0.9607 |
| 循环 | 阻尼因子 | 0.99846 | 0.0008580 | 1163.64 | <.0001 |
| 循环 | 周期 | 51.25598 | 0.43406 | 118.08 | <.0001 |
| 循环 | 误差方差 | 28696092482 | 1.59214E10 | 1.80 | 0.0715 |

值得注意的是，周期长度非常接近每年的精确周数。通过这种方式，可以检验每年 52 周的假设，尽管这当然很荒谬。为了将所有可用知识纳入模型，此事实应作为固定数值而非随机元素使用。在 PROC UCM 的下一个应用中，周期长度通过 CYCLE 语句中的 noest 选项固定为精确值 365.24/7 = 52.18，以指定哪个参数被排除在估计算法之外。

```
cycle period=52.18 noest=period;
```

估计的阻尼因子非常接近 1，实际上与 1 无显著差异。这符合这样的假设：年度变化的影响取决于来自太阳的加热，而太阳由于地球自转具有恒定的季节性变化。但也有可能季节性影响与冰覆盖成正比，因为冰覆盖以绝对值测量，但在观测期间冰覆盖也在下降。在未观测分量模型中，这会导致小于 1 的阻尼因子。





通过从估计中排除一个额外参数，阻尼因子被固定为数字 1。

```
cycle period=52.18 rho=1 noest=(rho period);
```

循环分量的方差似乎也不显著，表明季节结构是固定的且不随时间变化，这在上下文中相当自然。输出 13.8 中的结果基于完全固定的循环分量，通过：

```
cycle period=52.18 rho=1 variance=0 noest=(rho period variance);
```

在 PROC UCM 的应用中，可以包含许多循环分量。如果在没有任何限制的情况下再加入一个循环，二阶谐波（即半年）实际上几乎会被复制，因为周期长度被估计为大约 28 周。更合理的做法是将此循环固定到正确的周期长度，即每年周数的一半（26.09）。然后指定循环分量，以使用 SEASON 语句中的三角参数化（仅包含两个谐波，但周期长度更符合精确的物理条件）获得与代码相同的结果。

```
cycle period=52.18 rho=1 variance=0 noest=(rho period variance);
cycle period=26.09 rho=1 variance=0 noest=(rho period variance);
```

在此模型中，存在自相关问题。为了展示 PROC UCM 的广泛功能，这些问题在程序 13.6 中通过 DEPLAG 语句得到解决。使用该语句，观测序列的滞后值被作为自变量包含在模型中。在此代码中，不规则分量使用一阶自回归模型。估计参数显示在输出 13.8 中。

### 程序 13.6 在冰覆盖率每周观测的模型中引入滞后变量

```
ods graphics;
PROC UCM data=Arctic_ice_weekly plots=all;
id date interval=week;
model Total_Arctic;
deplag lagl=1;
irregular p=1;
harmon p=12;
slope var=0 noest;
cycle period=52.18 rho=1 variance=0 noest=(rho period variance);
cycle period=26.09 rho=1 variance=0 noest=(rho period variance);
estimate;
run;
ods graphics off;
```

### 输出 13.8 程序 13.6 指定模型的估计值

| 分量 | 参数 | 估计值 | 近似标准误 | t 值 | 近似 Pr > \|t\| |
|---|---|---|---|---|---|
| Irregular | Error Variance | 21116262241 | 771832904 | 27.36 | <.0001 |
| Irregular | AR_1 | 0.40947 | 0.04085 | 10.02 | <.0001 |
| DepLag | Phi_1 | 0.80313 | 0.02656 | 30.24 | <.0001 |

| 分量 | 自由度 | Chi-Square | Pr > ChiSq |
|---|---|---|---|
| Irregular | 1 | 1.05 | 0.3048 |
| Level | 1 | 21024.4 | <.0001 |
| Slope | 1 | 142.02 | <.0001 |
| Cycle_1 | 2 | 11204.4 | <.0001 |
| Cycle_2 | 2 | 549.29 | <.0001 |

| 名称 | 估计值 | 标准误 |
|---|---|---|
| Level | 1826547.322 | 12597.057 |
| Slope | -170.892466 | 14.340027 |

| 名称 | 类型 | 周期 | 频率 | 阻尼因子 | 最终振幅 | 相对于水平的百分比 |
|---|---|---|---|---|---|---|
| Cycle_1 | Deterministic | 52.18000 | 0.12041 | 1.00000 | 937350 | 51.31813 |
| Cycle_2 | Deterministic | 26.09000 | 0.24083 | 1.00000 | 202294 | 11.07519 |

残差面板（图 13.12）显示，自相关接近 0，且残差由正态分布很好地描述。

### 图 13.12 具有两个循环分量的每周汇总序列模型的拟合

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_187_0.png)

### 13.5 汇总至每两天观测一次的序列

观测序列的第一部分每两天观测一次。汇总至每两天观测一次的序列是不进行插值所能达到的最高频率。在程序 13.7 中，此汇总通过应用 PROC TIMESERIES 实现，使用汇总级别 day2，在 SAS 命名约定中表示每两天一次。在 PROC UCM 中，ID 语句中连续观测之间的间隔也表示为 day2。与每周数据的应用一样，季节性由两个周期长度固定的循环建模，分别对应一年和半年。对于每两天观测一次的序列，完整的年度周期长度为 365.24/2 = 182.62，半年为 365.24/4 = 91.31。循环语句中的方差设置为 0，因此振幅被估计为常数而非随时间变化的分量。请注意，现在循环的所有三个参数都从估计中排除。此外，通过对不规则分量使用一阶自回归模型，在模型规范中包含自相关。代码如程序 13.7 所示。

### 程序 13.7 分析汇总至每两天一次的冰覆盖率序列

```
PROC TIMESERIES data=sasts.Arctic_ice_daily out=Arctic_ice_day2;
   id date interval=day2 accumulate=average;
   var numeric_;
run;
ods graphics;
PROC UCM data=Arctic_ice_day2 plots=all;
   id date interval=day2;
   model Total_Arctic;
   irregular p=1;
   level var=0 noest;
   slope ;
cycle period=182.62 rho=1 variance=0 noest=(rho period variance);
cycle period=91.31 rho=1 variance=0 noest=(rho period variance);
estimate;
run;
ods graphics off;
```

总拟合最好通过平滑水平图（图 13.13）显示。该模型具有随时间变化的斜率，因为该参数未通过将其方差固定为 0 而限制为常数。对于此汇总级别，这很成功，因为观测数量多于之前的年度或月度数据序列。如图 13.14 所示，斜率系数变得越来越负，因为图 13.13 中的下降趋势加速。自相关图显示残差序列中存在一些自相关，但如果通过令 p=2 引入额外滞后，估计算法将变得不稳定。

### 图 13.13 从每两天观测一次的序列中提取的水平分量

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_188_0.png)

### 图 13.14 每两天观测一次的序列的随时间变化的斜率分量

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_189_0.png)

### 13.6 每日序列分析

在本节中，分析整个观测期间的每日观测。首先，通过应用 PROC TIMESERIES 或 PROC EXPAND，将序列从每两天观测一次汇总（或更确切地说，插值）为观测期间第一部分的每日观测。当然，猜测未观测值有些牵强，但可以通过各种算法进行插值，如第 4 章中更详细地描述。

如程序 13.8 所示的第一个应用中，汇总通过使用 PROC TIMESERIES 进行简单平均值计算完成。由于无法计算没有任何观测的日期的平均值，这些日期在输出数据集中设置为缺失值。但是，PROC UCM 允许缺失值，只要 ID 语句中的变量（这里是变量 date）对所有日期都存在。这样，数据集中的观测数量为 10653，但由于 1607 个观测值缺失，实际观测数量为 9046。请注意，此应用仅使用观测值，未应用导致自制观测的插值。

### 程序 13.8 对所有可用观测应用 PROC UCM

```
PROC TIMESERIES data=sasts.Arctic_ice_daily out=Arctic_ice_day1;
   id date interval=day accumulate=average;
   var numeric;
run;

ods graphics;
PROC UCM data=Arctic_ice_day1 plots=all;
   id date interval=day;
   model Total_Arctic;
   irregular p=2;
level var=0 noest;
slope ;
cycle period=365.24 rho=1 variance=0 noest=(rho period variance);
cycle period=182.62 rho=1 variance=0 noest=(rho period variance);
estimate;
forecast lead=3650;
run;
ods graphics off;
```

另一种可能性是通过 PROC EXPAND 插值缺失观测，如程序 13.9 所示。默认情况下，此插值通过对观测值拟合样条函数，然后沿此曲线预测缺失观测来完成。从时间序列分析的角度来看，这是对观测序列的另一种平滑。得到的序列在日间基础上应比原始序列更平滑（即使原始序列未观测）。在模型拟合中，这意味着不规则分量和拟合分量中的创新方差变得不那么重要。

结果发现，估计算法变得不稳定，导致自回归参数的非平稳解。出于此原因，在程序 13.9 的 IRREGULAR 语句中指定了自回归参数的初始值（来自程序 13.8 的估计值），以改善估计的收敛性。

### 程序 13.9 将冰覆盖率插值至每日观测

```
PROC EXPAND data=sasts.Arctic_ice_daily out=Arctic_ice_day1_spline to=day;
    id date;
run;
ods graphics;
PROC UCM data=Arctic_ice_day1_spline plots=all;
    id date interval=day;
    model Total_Arctic;
    irregular p=2 ar1=.26 -0.28;
    irregular ir0 noest;
    level ;
    slope ;
    cycle period=365.24 rho=1 variance=0 noest=(rho period variance);
    cycle period=182.62 rho=1 variance=0 noest=(rho period variance);
    estimate;
run;
ods graphics off;
```

程序 13.8 和程序 13.9 的结果非常相似。观测数量庞大，执行时间较长，尤其是因为过程调用中的选项 plots=all 请求了所有可用图表。但是，可以提取一个由负趋势主导的有意义的总体水平分量。图 13.15 展示了基于程序 13.8 且未进行插值观测的水平。对于使用插值（如程序 13.9）的估计，相同的趋势图更“蓬松”。





### 图 13.15 所有可用每日观测序列的估计水平分量

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_191_0.png)

残差似乎服从正态分布，尽管图 13.16 的残差诊断面板中显示了一些异常值。自相关虽然很小，但由于观测数量非常大，仍然具有显著性。残差序列图（图 13.17）清楚地表明，1987 年后的方差小于之前。这必然是由于观测频率从每隔一天改为每天所致。

### 图 13.16 所有可用每日观测模型的模型拟合

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_192_0.png)

### 图 13.17 每日一步先行预测误差

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_192_1.png)

### 输出 13.9 每日数据模型中的异常值

| 观测号 | 日期 | 中断类型 | 估计值 | 标准误 | 卡方值 | 自由度 | Pr > ChiSq |
|---|---|---|---|---|---|---|---|
| 2145 | 14SEP1984 | 加性异常值 | 618381 | 56003.833 | 121.92 | 1 | <.0001 |
| 2143 | 12SEP1984 | 加性异常值 | -386713 | 56003.833 | 47.68 | 1 | <.0001 |
| 2147 | 16SEP1984 | 加性异常值 | -355565 | 56003.833 | 40.31 | 1 | <.0001 |
| 3525 | 25JUN1988 | 加性异常值 | 180860 | 32116.205 | 31.71 | 1 | <.0001 |
| 3895 | 30JUN1989 | 加性异常值 | 178930 | 32116.205 | 31.04 | 1 | <.0001 |

最重要的三个异常值均来自 1984 年 9 月；参见输出 13.9。由于 PROC UCM 允许缺失观测，如程序 13.10 所示，这些异常值可以轻松从输入数据集中删除。另一种可能性是使用 PROC EXPAND 用插值替换这些异常值。在这种情况下，以其他方式抑制异常值对所得估计值没有任何改变。事实证明，这些未观测分量模型背后的算法对异常值具有鲁棒性，至少对于像这样的长时间序列而言是如此。

### 程序 13.10 删除异常值

```
data a;
 set sasts.Arctic_ice_daily;
 if date>'11sep1984'd and date<'17sep1984'd then Total_Arctic=.;
 run;
 PROC TIMESERIES data=a out=Arctic_ice_daily;
 id date_interval=day accumulate=average;
 var _numeric_;
 run;
 ods graphics;
 PROC UCM data=Arctic_ice_daily plots=all;
 id date_interval=day;
 model Total_Arctic;
 irregular p=2 ar=0.126 -0.28;
 level var=0 noest;
 slope ;
 cycle period=365.24 rho=1 variance=0 noest=(rho period variance) ;
 cycle period=182.62 rho=1 variance=0 noest=(rho period variance) ;
 estimate ;
 forecast lead=3650;
 run;
 ods graphics off;
```

### 13.7 结语

在本章中，PROC UCM 被应用于同一序列的多个聚合层级。对于这个特定序列，冰覆盖的长期特性可能是最有趣的主题。这意味着，从数据中提取有意义的水平和趋势是分析的最重要结果。然而，当聚合为仅年度观测时，序列太短，所得估计趋势曲线不尽理想。

当聚合到更高频率时，观测数量增加，但代价是季节性成为一个额外问题。对于月度数据，这种季节性可以用虚拟变量成功建模。这种方法从数据序列中提取有意义的趋势曲线，因为它基于季节调整后的月度序列的更多观测，而不是基于年度序列。

对周数据进行聚合时，估计季节性周虚拟变量似乎不现实，因为每年的周数较多。这似乎会导致参数过多，但在实践中，结果似乎是可以接受的。另一个问题是，一年中的周数不是恒定整数，使得用正弦函数进行参数化似乎更具吸引力。一种可能性是用正弦函数建模季节性，因为底层季节性的天气条件年复一年保持稳定且非常规律，取决于一年中正午太阳在地平线上的角度。无论哪种情况，提取的趋势曲线都是现实的，每周观测序列的预测图和拟合趋势曲线清楚地表明，在荒野中发现了一个明确的趋势。

当聚合到每隔一天或每天的观测时，估计变得不稳定，一些估计结果具有误导性。这可能是由于异常值或机器资源不足造成的，但大多数问题可以通过对迭代估计算法的参数进行巧妙初始化，或将一些参数固定在合理数值来解决。

对于聚合层级，异常值被平滑。它们是通过平均值构建的，因此不会带来问题。异常值对于高频序列更为重要。

如果分析目的是研究冰覆盖的长期行为，那么每日数据的短期动态完全无关紧要。这意味着，例如，为长期模型的残差估计自回归模型来解决问题是无用的。因此，希望获得一个在各方面都具有可接受拟合度的最终模型过于雄心勃勃。如所示，这些未观测分量模型背后的方法对序列中的异常值等短期事件具有鲁棒性。它们还能对趋势和水平进行合理估计，即使所得模型在某些维度上无效。

# 参考文献

- Box, G.E.P. 和 Jenkins, G.M. (1976), 时间序列分析：预测与控制，修订版，旧金山：Holden-Day.
- Brocklebank, J. C. 和 Dickey, D. A. (2003), SAS 时间序列预测，第二版，北卡罗来纳州卡里：SAS Institute Inc.
- Brown, R.G. (1963), 离散时间序列的平滑、预测与预估，新泽西州恩格尔伍德克利夫斯：Prentice-Hall.
- Burlew, M.M. (1998), SAS 宏编程简易指南，北卡罗来纳州卡里：SAS Institute Inc.
- Dagum, E. B. (1988), X-11-ARIMA/88 季节调整方法：基础与用户手册，渥太华：加拿大统计局.
- Durbin, J. 和 Koopman, S. J. (2001), 基于状态空间方法的时间序列分析，牛津：牛津大学出版社.
- Harvey, A.C. (1984). 统计预测程序的统一视角。预测杂志，第 3 卷，第 3 期，245-275.
- Harvey, A. C. (1989), 预测、结构时间序列模型与卡尔曼滤波，剑桥：剑桥大学出版社.
- Holt, C. C. (1957), "利用指数加权移动平均预测季节性和趋势," O.N.R. 研究备忘录 52/1957。卡内基理工学院。转载于《国际预测杂志》(2004)，第 20 卷，第 1 期，5–10.
- de Jong, P. 和 Chu-Chun-Lin, S. (2003), "带有未知初始条件的平滑," 时间序列分析杂志，第 24 卷，第 2 期，141–148.
- Ladiray, D. 和 Quenneville, B. (2001), 基于 X-11 方法的季节调整，纽约：Springer-Verlag.
- Montgomery, D.C. 和 Johnson, L.A. (1976), 预测与时间序列分析，纽约：McGraw-Hill.
- Morgan, D.P. (2006), SAS 日期和时间基本指南，北卡罗来纳州卡里：SAS Institute Inc.
- 美国人口普查局 (2001b), X-12-ARIMA 参考手册，版本 0.2.8，华盛顿特区.
- Winters, P.R. (1960), "利用指数加权移动平均预测销售," 管理科学，第 6 卷，第 3 期，324-342.

# 索引

- A
- 加性异常值
- 约 115
- 丹麦生育率示例 139–140
- 美国公民在丹麦酒店的过夜住宿
- 示例 121–122
- 电子商务示例 117
- 时间序列聚合
- 约 19, 161
- 聚合至月平均值 168–173
- 聚合至每隔一天观测的序列
- 179–181
- 聚合至周平均值 173–179
- 聚合至年平均值 161–168
- 每日序列分析 181–185
- TIMESERIES 过程支持 19–22
- AIC (赤池信息量准则) 77
- 航空公司模型 80
- 赤池信息量准则 (AIC) 77
- ALPHA= 选项
- FORECAST 语句 (ESM) 45
- FORECAST 语句 (UCM) 138, 163
- ANYDTDTE 格式 12–13
- ANYDTDTEn 格式 13, 16
- ANYDTTME 格式 13
- 北极冰盖覆盖示例
- 约 185–186
- 聚合至月平均值 168–173
- 聚合至每隔一天观测的序列
- 179–181
- 聚合至周平均值 173–179
- 聚合至年平均值 161–168
- 每日序列分析 181–185
- ARIMA (Box-Jenkins) 模型
- 约 79–82
- 季节调整与 116–118, 123–127
- 未观测分量模型与 132, 134
- ARIMA 过程
- 约 5
- ARIMA (Box-Jenkins) 模型与 81
- ARMA 模型与 172
- ARIMA 语句, X12 过程 118
- ARMA 模型
- 北极冰盖覆盖示例 172
- 丹麦生育率示例 82–85
- 瑞士商业指标示例 90–95
- 自相关 78, 81
- AUTOMDL 语句, X12 过程 117–118, 123
- AUTOREG 过程
- 约 5
- ARIMA (Box-Jenkins) 模型与 81
- ARMA 模型与 172
- AUTOREG 语句, UCM 过程 164

- 自回归模型
- 约 76–77
- 北极冰盖覆盖示例 171–173
- 指数平滑与 75–76
- 拟合 77–78

- B
- BACK= 选项, ESM 过程 34, 66, 86–87
- Box-Cox 变换
- Box-Jenkins ARIMA 模型
- 约 79–82
- 季节调整与 116–118, 123–127
- 未观测分量模型与 132, 134

- C
- 人口普查局 X11 方法
- 参见 X11 方法
- 置信限
- 应用于预测 42–43
- 用于预测的计算 42
- 示例计算 43–46
- 丹麦生育率示例 43–46
- 连续时间序列 4
- CONVERT 语句, EXPAND 过程
- METHOD= 选项 23
- TRANSFORMOUT= 选项 25
- CYCLE 语句, UCM 过程 145, 176–177
- 周期、趋势与商业 101–103, 124–125

- D
- 阻尼趋势方法 49–51
- 丹麦生育率示例
- 分量估计 137–139
- 预测置信限 43–46
- 使用 ESM 估计平滑参数
- 过程 47–49
- 预测误差 38–40
- 指数平滑预测 33–38
- 使用阻尼趋势方法预测 50–51
- 使用拟合 ARMA 模型预测 82–85
- 模型扩展 142–148
- 异常值检测 139–142
- UCM 过程与 137–148
- 美国公民在丹麦酒店的过夜住宿示例
- 指数平滑与 57–61
- 季节调整与 121–128
- 数据集、日期时间变量与 16–17
- 过程调用中的日期格式 10–11
- DATEPART 函数 11, 14
- DATESTYLE 系统选项 13, 16
- 日期时间变量
- 约 9
- 计算日期之间的时间跨度 17
- 从日期变量提取数据示例 15
- 处理 14–16
- 导入 12–14
- 输出格式 9–12





### datetime 变量（续）
- 按年绘制季度数据示例 14–15
- 时间序列数据集和 16–17
- DATETIME20. 格式 11
- DATETIME20.3 格式 12
- 删除异常值 185

### DEPLAG 语句，UCM 过程
- 关于 177
- ARMA 模型和 172
- LAG= 选项 146–147

### DIF 函数 16–17, 20

### DIF= 选项，MODEL 语句 (VARMAX) 84

### DIF12 函数 16–17

### 离散时间序列 4

### 美元符号 ($) 9

### 双指数平滑
- 关于 30–33
- 丹麦生育率示例 36, 45
- 预测方差 42

## E

### 电子商务示例
- ESM 过程支持 63–74
- 分量估计 149–155
- 模型拟合 158–160
- 回归分量 155–158
- 季节调整 103–108, 116–120
- UCM 过程和 149–160
- Winters 方法 63–68
- X11 方法和 103–108
- X12 过程和 116–120

### ESM 过程
- 另请参阅 FORECAST 语句，ESM 过程
- 关于 5
- BACK= 选项 34, 66, 86–87
- 阻尼趋势方法 50–51
- 丹麦生育率示例 33–36, 43–53
- 美国公民在丹麦酒店过夜示例 59–63
- 电子商务示例 63–74
- 估计平滑参数 47–49
- ID 语句平滑参数 47–49
- LEAD= 选项 65
- OUTFORE= 选项 33–34
- PLOT= 选项 44
- PRINT= 选项 33–34, 47, 51, 66, 87
- 瑞士商业指标示例 86–90
- 转换设施 70–74
- UCM 过程和 147, 160
- Winters 方法 63–68
- X12 过程和 116, 128

### ESTIMATE 语句，UCM 过程
- 关于 146, 158, 164
- EXTRADIFFUSE= 选项 170
- PLOT= 选项 139, 141, 146, 158, 161, 167

### EURDFD10. 格式 11

### EURDFMY5. 格式 10

### EURDFMY7. 格式 10

### EXPAND 过程
- 关于 5, 23
- 北极冰盖覆盖率示例 181–182, 185
- CONVERT 语句 23, 25
- 时间序列聚合示例 22
- TO= 选项 23

### 指数平滑
- 关于 29–30, 53, 55–56
- 加法平滑 61–63
- 预测置信限 42–43
- 基本公式 40–41
- 计算预测置信限 42
- 阻尼趋势方法 49–53
- 丹麦生育率示例 33–40, 44
- 美国公民在丹麦酒店过夜示例 57–61
- 确定平滑常数 46–47
- 双指数平滑 30–33, 56, 42
- ESM 过程支持 61–63, 67–74
- 在 ESM 过程中估计平滑参数 47–49
- Holt 方法 49–50
- 移动平均和 40–41
- 非季节性 29–53
- 参数化模型与 75–95
- 电子商务示例的相对重要性 67–74
- 季节性 55–74
- 美国零售电子商务示例 63–67
- Winters 方法 55–56, 63–68

### EXTRADIFFUSE= 选项，ESTIMATE 语句 (UCM) 170

## F

### 生育率示例
- 另请参阅 丹麦生育率示例

### FIRSTOBS= 选项，PRINT 过程 12

### FORCE= 选项，X11 语句 (X12) 123

### 预测误差
- 另请参阅 预测误差

### FORECAST 语句，ESM 过程
- ALPHA= 选项 45
- MEDIAN 选项 72
- METHOD= 选项 50–51, 59, 61, 64, 87
- MODEL= 选项 35, 44
- TRANSFORM= 选项 74

### FORECAST 语句，UCM 过程
- 关于 138, 163–164
- ALPHA= 选项 138, 163

### 预测
- 应用置信限 42–43
- 计算置信限 42
- 丹麦生育率示例的置信限 43–46
- 非季节性序列的指数平滑 29–53
- 季节性序列的指数平滑 55–74
- 指数平滑与参数化模型 75–95
- X12 过程和 115–116

### 格式，在过程调用中包含 10–12

## G

### 高斯分布
- 丹麦生育率示例 39
- 未观测分量模型 135

## H

### Henderson 移动平均 124

### Holt 指数平滑方法 49–50

## I

### ID 语句
- ESM 过程 64
- TIMESERIES 过程 168, 179
- UCM 过程 137, 161, 168, 181
- VARMAX 过程 82

### 导入 datetime 变量 12–14

### INTK 函数 17

### 时间序列插值 23–26

### INTERVAL= 选项
- ID 语句 (ESM) 64
- ID 语句 (TIMESERIES) 168, 179
- ID 语句 (UCM) 137, 168, 181
- ID 语句 (VARMAX) 82

### IRREGULAR 语句，UCM 过程 172, 182

## K

### 卡尔曼滤波 134–135

### KEEPH= 选项，SEASON 语句 (UCM) 175

## L

### LAG= 选项，DEPLAG 语句 (UCM) 146–147

### LAG12 函数 16–17

### LEAD= 选项
- ESM 过程 65
- OUTPUT 语句 (VARMAX) 91

### LEVEL 语句，UCM 过程
- 关于 149, 157
- PLOT= 选项 138, 142
- PRINT= 选项 142

### 似然函数 81, 135

### 似然比检验 81

### Ljung-Box 检验 118

## M

### 最大似然估计 81

### MEDIAN 选项，FORECAST 语句 (ESM) 72

### METHOD= 选项
- CONVERT 语句 (EXPAND) 23
- FORECAST 语句 (ESM) 50–51, 59, 61, 64, 87
- MODEL 语句 (VARMAX) 91

### MINIC= 选项，MODEL 语句 (VARMAX) 91

### 缺失值
- 自回归模型和 76
- EXPAND 过程和 23
- TIMESERIES 过程和 21–22, 181–182
- UCM 过程和 185

### MMDDYY6. 格式 10

### MMDDYY10. 格式 10

### MODE= 选项，X11 语句 (X12) 121

### 模型拟合
- ARMA 模型 82–85
- 自回归模型 77–78
- X12 过程和 115–116

### MODEL= 选项，FORECAST 语句 (ESM) 35, 44

### MODEL 语句，UCM 过程 137, 156

### MODEL 语句，VARMAX 过程 关于 82
- DIF= 选项 84
- METHOD= 选项 91
- MINIC= 选项 91
- NOINT 选项 84
- NSEASON= 选项 94
- PRINT= 选项 94
- TREND= 选项 94

### 月平均值，聚合至 168–173

### MONYY5. 格式 9–10

### MONYY7. 格式 9–10

### 移动平均 40–41, 124

## N

### NLDATE12. 格式 11

### NOEST 选项
- SEASON 语句 (UCM) 168
- SLOPE 语句 (UCM) 143, 151–153, 162

### NOINT 选项，MODEL 语句 (VARMAX) 84

### 非季节性指数平滑 关于 29–30, 53
- 应用预测置信限 42–43
- 基本公式 40–41
- 计算预测置信限 42
- 阻尼趋势方法 49–53
- 丹麦生育率示例 33–40, 44
- 确定平滑常数 46–47
- 双指数平滑 30–33, 56, 42
- 在 ESM 过程中估计平滑参数 47–49
- Holt 方法 49–50
- 移动平均和 40–41

### NOPRINT 选项，OUTPUT 语句 (VARMAX) 91

### 正态分布，在指数平滑中 42

### NSEASON= 选项，MODEL 语句 (VARMAX) 94

## O

### OBS= 选项，PRINT 过程 12

### ODS 图形系统 91, 104

### ODS OUTPUT 语句 120

### OECD (经济合作与发展组织) 86

### 经济合作与发展组织 (OECD) 86

### OUT= 选项，OUTPUT 语句 (VARMAX) 91

### OUTFORE= 选项，ESM 过程 33–34

### OUTLIER 语句
- UCM 过程 137, 139
- X12 过程 121–122

### 异常值
- 加法 115, 117, 121–122, 139–140
- 北极冰盖覆盖率示例 185–186
- 删除 185
- 指数平滑 43, 57, 61
- UCM 过程和 139–142
- X11 方法和 103–104, 111, 113, 115
- X12 过程和 115–118, 121–122

### datetime 变量的输出格式 9–12

### OUTPUT 语句
- VARMAX 过程 82, 91
- X12 过程 104–108, 110–113, 118–120, 124–128

## P

### 参数化模型与指数平滑 75–95

### 百分号 (%) 9

### 句点 (.) 9

### PLOT= 选项
- ESM 过程 44
- ESTIMATE 语句 (UCM) 139, 141, 146, 158, 161, 167
- LEVEL 语句 (UCM) 138, 142
- RANDOMREG 语句 (UCM) 157
- SEASON 语句 (UCM) 154
- SLOPE 语句 (UCM) 142
- VARMAX 过程 83

### PLOTS= 选项，UCM 过程 169, 182

### 预测误差
- 丹麦生育率示例 34, 39–40, 52
- 美国公民在丹麦酒店过夜示例 61
- 电子商务示例 66, 69, 72, 74
- 指数平滑 38–39
- 瑞士商业指标 89–90

### PRINT= 选项
- ESM 过程 33–34, 47, 51, 66, 87
- LEVEL 语句 (UCM) 142
- MODEL 语句 (VARMAX) 94
- SEASON 语句 (UCM) 169

### PRINT 过程
- FIRSTOBS= 选项 12
- OBS= 选项 12

### 过程调用，包含格式在 10–12

## R

### RANDOMREG 语句，UCM 过程
- 关于 156–157
- PLOT= 选项 157

### 回归系数 155–158

### REGRESSION 语句，X12 过程 116, 122

## S

### SAS/ETS 软件 5

### SBC (施瓦茨贝叶斯信息准则) 77, 91

### 施瓦茨贝叶斯信息准则 (SBC) 77, 91

### SEASON 语句，UCM 过程
- 关于 149, 157, 174, 177
- KEEPH= 选项 175
- NOEST 选项 168
- PLOT= 选项 154
- PRINT= 选项 169
- VAR= 选项 168

### 季节调整
- 未观测分量模型和 133
- X11 方法用于 99–113
- X12 过程和 115–128

### 季节性指数平滑
- 关于 55–56
- 加法平滑 61–63
- 美国公民在丹麦酒店过夜示例 57–61
- 电子商务示例 63–74
- ESM 过程支持 61–63, 67–74
- Winters 方法 55–56, 63–68

### 季节性 99–101

### SET 语句 120

### SETMISSING= 选项，TIMESERIES 过程 21

### SGPLOT 过程
- 丹麦生育率示例 33–34, 39–40
- 美国公民在丹麦酒店过夜示例 57–58, 124–128
- 电子商务示例 104–105, 118–120
- 时间序列聚合示例 20–21
- 时间序列插值示例 24

### SLOPE 语句，UCM 过程
- 关于 149, 157
- NOEST 选项 143, 151–153, 162
- PLOT= 选项 142
- VAR= 选项 143, 151–153, 162

### 平滑常数 46–47

### 平滑参数，ESM 过程 47–49

### SORT 过程 16–17

### 状态空间模型 135

### STATESSPACE 过程 135

### 统计图形设施 43–44

### STEPwise 自回归 (STEPAR) 方法 78, 90

### Student's t 分布 39, 42





- 瑞士商业指标示例
- ESM 过程和 86–90
- VARMAX 过程和 90–95

## T

- 过程调用中的时间格式 12
- 时间序列
- 补充信息 6
- 聚合 19–22, 161–186
- 日期时间变量 9–18
- 示例 3–4
- 插值 23–26
- 支持的 SAS 过程 5–6
- 趋势 101–103, 124–125
- 类型 4–5
- TIMESERIES 过程
- 关于 5, 161
- 聚合示例 19–22, 161–186
- ID 语句 168, 179
- SETMISSING= 选项 21
- WHERE 语句 161
- TO= 选项，EXPAND 过程 23
- TODI2. 格式 11
- TRANSFORM= 选项，FORECAST 语句 (ESM) 74
- TRANSFORM 语句，X12 过程 116
- TRANSFORMOUT= 选项，CONVERT 语句 (EXPAND) 25
- TREND= 选项，MODEL 语句 (VARMAX) 94
- TRENDMA= 选项，X11 语句 (X12) 124
- 时间序列中的趋势 101–103, 124–125
- TYPE= 选项，OUTLIER 语句 (X12) 121

## U

- UCM 过程
- 另请参见 ESTIMATE 语句，UCM 过程
- 另请参见 SEASON 语句，UCM 过程
- 另请参见 SLOPE 语句，UCM 过程
- 关于 5, 25
- 北极冰盖覆盖示例 161–185
- AUTOREG 语句 164
- CYCLE 语句 145, 176–177
- 丹麦生育率示例 137–148
- DEPLAG 语句 146–147, 172, 177
- 电子商务示例 108, 149–160
- FORECAST 语句 138, 163–164
- ID 语句 137, 161, 168, 181
- IRREGULAR 语句 172, 182
- LEVEL 语句 138, 142, 149, 157
- MODEL 语句 137, 156
- OUTLIER 语句 137, 139
- PLOTS= 选项 169, 182
- RANDOMREG 语句 156–157
- 状态空间模型和 135
- TIMESERIES 过程和 161
- 未观测成分模型和 131
- 英国失业示例 108–113

- UNIVARIATE 过程 137
- 未观测成分模型
- 关于 131–132
- 北极冰盖覆盖示例 161–186
- ARIMA 表示 132
- 丹麦生育率示例 137–148
- 电子商务示例 149–160
- 估计 134–135
- 扩展 132–134
- 状态空间模型和 135

## V

- VAR= 选项
- SEASON 语句 (UCM) 168
- SLOPE 语句 (UCM) 143, 151–153, 162
- VARMAX 过程
- 关于 5–6
- ARIMA (Box-Jenkins) 模型和 81–82
- ARMA 模型和 172
- 丹麦生育率示例 82–85
- 拟合的 ARMA 模型和 82–85
- ID 语句 82
- MODEL 语句 82, 84, 91, 94
- OUTPUT 语句 82, 91
- PLOT= 选项 83
- 瑞士商业指标示例 90–95
- X12 过程和 116

## W

- 周平均值，聚合至 173–179
- WHERE= 选项，SET 语句 120
- WHERE 语句，TIMESERIES 过程 161
- Winters 方法
- 美国公民在丹麦酒店的过夜住宿
- 示例 62–63
- 电子商务示例 63–68
- 用于季节性预测 56–57
- 转换和 70

## X

- X11-ARIMA 方法，X12 过程 101, 116–117
- X11 方法
- 关于 101–103
- 电子商务示例 103–108
- “遗忘”算法 113
- 异常值和 115
- 英国失业示例 108–113
- X11 过程 101, 104
- X11 语句，X12 过程 123
- MODE= 选项 121
- TRENDMA= 选项 124
- X12 过程
- 关于 5, 115–116
- ARIMA (Box-Jenkins) 模型和 116
- ARIMA 语句 118
- AUTOMDL 语句 117–118, 123

## X12 过程（续）

- 美国公民在丹麦酒店的过夜住宿
- 示例 121–128
- 电子商务示例 104, 108, 116–120
- 模型拟合和预测，115–116
- OUTLIER 语句 121–122
- OUTPUT 语句 104–108, 110–113, 118–120, 124–128
- REGRESSION 语句 116, 122
- 季节性调整和 116–128
- TRANSFORM 语句 116
- UCM 过程和 160
- 英国失业示例 110–113
- X11-ARIMA 方法 101, 116–117
- X11 语句 121, 123–124

## Y

- 年平均值，聚合至 161–168

## 符号

- . (句点) 9
- % (百分号) 9
- $ (美元符号) 9

# 通过 SAS 图书加速您的 SAS® 知识

了解我们的作者及其图书，下载免费章节，访问示例代码和数据，更多内容请访问 support.sas.com/authors。

浏览我们的完整目录，找到适合您的其他图书，请访问 support.sas.com/bookstore。

订阅我们的月度电子通讯，获取有关新图书、文档和技巧的最新信息——直接发送到您的邮箱——请访问 support.sas.com/sbr。

按版本和产品分类浏览和搜索免费 SAS 文档，请访问 support.sas.com/documentation。

电子邮件：sasbook@sas.com 电话：800-727-3228

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_203_0.png)

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_203_1.png)

