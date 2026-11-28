# SAS 统计图形：图形模板语言和统计图形过程入门指南







![](img/73fc1b1d55e23d32ddfff31af7aa2858_0_0.png)






# 前言

有效的图形对于现代统计分析不可或缺。它们揭示了在表格输出中不易察觉的模式、差异和不确定性。图形会引发问题，刺激更深入的调查，并为报告和演示文稿增加视觉清晰度和丰富内容。

使用统计图形有三种主要方式：

- 探索您的数据。许多统计分析都从生成简单的数据图形开始，例如散点图、直方图和箱线图。
- 分析您的数据。图形结果是现代统计分析结果的组成部分。
- 展示您的数据。统计分析的最终结果通常以图形形式展示。展示图形可能与分析的图形结果相同，也可以以多种方式进行自定义。

SAS系统提供了许多用于创建统计图形的工具。在许多情况下，可以使用多种工具来制作图形。

- 自动创建的图形。使用SAS 9.2，统计图形是通过输出传递系统(ODS)的扩展创建的。ODS管理过程输出，并允许您将其显示在各种目标中，例如HTML和RTF。使用ODS统计图形（简称ODS图形），统计过程生成图形就像生成表格一样自动，并且图形在ODS输出中与表格集成。您只需使用`ods graphics on`语句启用ODS图形，即可获得默认图形输出。某些图形要求您额外指定一个或多个简单选项。
- SG过程。SG（统计图形）过程SGPLOT、SGSCATTER和SGPANEL提供了简单便捷的语法，用于生成多种类型的统计图形。它们特别适合于探索和展示数据。
- GTL。GTL（图形模板语言）和PROC SGRENDER提供了强大的语法，用于创建自定义图形。您还可以修改SAS为SAS/STAT过程提供的模板，以创建自定义结果。

表1概述了ODS图形功能。

## 表 1 ODS 图形功能摘要

| 图形任务 | 受众 | 使用什么 | 应学习什么 | 类别 |
|---|---|---|---|---|
| ✓ 在统计分析的上下文中创建图形 | 统计用户 | 支持ODS图形的SAS/STAT、SAS/ETS、SAS/QC和Base SAS中的统计过程 | 指定ODS GRAPHICS ON；图形随后默认创建或使用过程选项创建，这些选项在过程章节中有记录 | 最少图形语法 |
| 为论文或演示文稿增强特定图形 | 统计和普通SAS用户 | ODS图形编辑器 | 如何请求可编辑图形、调用编辑器、使用点击式功能；请参阅SAS/GRAPH: ODS图形编辑器用户指南 | 最少图形语法 |
| ✓ 为数据探索或自定义显示创建独立图形 | 统计和普通SAS用户 | SAS/GRAPH中的SGPLOT、SGPANEL、SGSCATTER过程 | SG过程语法；请参阅SAS/GRAPH: 统计图形过程指南 | 部分语法 |
| ✓ 更改图形和表格的整体一致外观 | 统计和普通SAS用户 | ODS样式 | ODS目标语句中的STYLE=选项 | 部分语法 |
| ✓ 为论文和演示文稿保存和管理图形 | 统计和普通SAS用户 | ODS GRAPHICS选项，ODS目标选项 | 如何指定大小和分辨率；如何命名和访问图像文件 | 部分语法 |
| ✓ 对统计过程生成的图形进行持久更改（每次运行程序时应用） | 高级SAS程序员 | SAS提供的图形模板的用户修改 | 图形模板语言和PROC TEMPLATE的基本功能；请参阅SAS/GRAPH: 模板语言参考 | 部分语法 |
| 创建高度自定义的独立图形 | 高级SAS程序员 | ODS图形设计器 | 用于创建图形模板的GUI | 图形编程 |
| ✓ 创建高度自定义的独立图形 | 高级SAS程序员 | 用户编写的图形模板 | 图形模板语言、PROC TEMPLATE和PROC SGRENDER；请参阅SAS/GRAPH模板语言参考和SAS/GRAPH: 图形模板语言用户指南 | 图形编程 |

✓ 在本书中讨论

## 图 1 由 PROC GLM 创建的拟合图

![](img/73fc1b1d55e23d32ddfff31af7aa2858_7_0.png)

## 图 2 ANOVA和拟合统计量

GLM过程

因变量：Weight

| 来源 | DF | 平方和 | 均方 | F值 | Pr > F |
|---|---|---|---|---|---|
| Model | 1 | 7193.249119 | 7193.249119 | 57.08 | <.0001 |
| Error | 17 | 2142.487723 | 126.028690 | | |
| Corrected Total | 18 | 9335.736842 | | | |

| R-Square | Coeff Var | Root MSE | Weight Mean |
|---|---|---|---|
| 0.770507 | 11.22330 | 11.22625 | 100.0263 |

SAS/STAT过程自动生成的图形适合用于报告。但是，您可能希望先对其进行自定义（例如，使用点击式ODS图形编辑器）。（请参阅SAS/GRAPH: ODS图形编辑器用户指南。）本书主要介绍GTL及其在创建自定义图形中的应用。它还介绍了SG过程，并展示了以多种方式制作大多数图形的方法。SG过程比GTL更易于使用，但功能较弱且灵活性较低。本文提供了简单和复杂的示例，帮助您开始使用GTL和SG过程创建现代统计图形。1

1 重点在于代码和图形，而非数据或结果。





## 图 3 由 PROC SGPLOT 创建的拟合图

![](img/73fc1b1d55e23d32ddfff31af7aa2858_8_0.png)

ODS Graphics 在 SAS/STAT、Base SAS、SAS/ETS、SAS/QC、SAS/GRAPH 及其他产品的过程中可用。ODS Graphics 功能需要 SAS/GRAPH 软件。以下步骤创建图 1 中显示的回归拟合图，以及图 2 中的 ANOVA 表和拟合统计量：

```
ods graphics on;

proc glm data=sashelp.class;
   model weight = height;
run;
```

基本 ODS Graphics 功能在许多地方都有讨论，包括“ODS 统计图形入门”（SAS/STAT 用户指南）。每个使用 ODS Graphics 的 SAS/STAT、SAS/QC、Base SAS 和 SAS/ETS 过程的文档章节都提供示例、每个过程生成哪些图形的信息，以及制作每个图形所需的语法（如果有）。

ODS Graphics 不仅提供一种从分析过程中自动生成图形的方式，还提供两种强大的方式来生成自定义图形。首先，有 SG 过程。这些过程是 PROC SGPLOT、PROC SGSCATTER 和 PROC SGPANEL。² 它们提供高级语法，用于生成散点图、直方图、条形图、箱线图、散点图矩阵以及许多其他类型的统计图形。您可以使用这些过程来代替 PROC GPLOT、PROC GCHART 和其他旧版 SAS/GRAPH 过程。SG 过程专为统计工作设计，并直接在其中内置了统计计算功能。例如，以下步骤生成一个带有线性回归线、置信限和预测限的散点图，与 PROC GLM 生成的图形非常相似：

```
proc sgplot data=sashelp.class;
   title 'Fit Plot for Weight';
   reg y=weight x=height / cli clm;
run;
```

结果显示在图 3 中。图 2 和图 4 中的图形在显示置信限的带的透明度程度上有所不同，以及图例中条目的顺序和标签上有所不同。

除了 SG 过程，ODS Graphics 还为您提供图形模板语言、PROC TEMPLATE 和 PROC SGRENDER。3

GTL 是一种用于定义图形或图形面板布局和组成的强大语言。您可以使用它来制作非常简单和非常复杂的图形。它是 SAS 过程用于定义其 ODS Graphics 的同一种语言。提供 ODS Graphics 的 SAS 过程为每个图形都有一个用 GTL 编写的模板。您也可以使用 GTL 和 PROC TEMPLATE 来创建和编译图形模板。然后，您可以使用 PROC SGRENDER 根据图形模板中提供的指令，从 SAS 数据集生成图形。例如，以下步骤生成一个带有线性回归线、置信限和预测限的散点图，与 PROC GLM 生成的图形完全相同：

```
proc template;
   define statgraph FitPlot;
      begingraph;
         entrytitle 'Fit Plot for Weight';
         layout overlay /
            modelband "clmband" / display=(outline)
               outlineattrs=GraphPredictionLimits
               name='cl' legendlabel='95% Prediction Limits'
               datatransparency=0.5;
         modelband "clmband" /
            fillattrs=GraphConfidence
            name='clm' legendlabel='95% Confidence Limits'
            datatransparency=0.5;
         scatterplot y=weight x=height;
         regressionplot y=weight x=height / name='reg'
            clm='clmband' cli='cliband' legendlabel='Fit';
         discretelegend 'reg' 'clm' 'cli';
      endlayout;
   endgraph;
run;
```

```
proc sgrender data=sashelp.class template=FitPlot;
run;
```

3 过程名称“SGRENDER”以“SG”开头；但是，“SG 过程”这一短语通常仅指 SGPLOT、SGSCATTER 和 SGPANEL 过程。

## 图 4 使用 GTL 创建的拟合图

![](img/73fc1b1d55e23d32ddfff31af7aa2858_10_0.png)

结果显示在图 4 中。本示例中使用的图形模板语句和选项在本书中详细说明。

这三个示例说明了一个重要点。在大多数情况下，您可以简单地启用 ODS Graphics 并使用分析过程来生成图形。当您需要额外图形或自定义图形时，通常可以使用 SG 过程来获得所需内容。但是，您始终可以使用 GTL 来精确指定所需内容。使用 GTL 几乎总是更费力，但它提供了最大的功率。SG 过程和 ODS Graphics 在《SAS/GRAPH：图形模板语言用户指南》、《SAS/GRAPH：统计图形过程指南》和《SAS/GRAPH 模板语言参考》中有文档记录。

本书按图形类型组织。创建相同图形的替代方法一起并行呈现。本书以温和、并行且示例驱动的方式介绍了 GTL 和 SG 过程。大多数图形至少以两种方式生成。一个图形使用 GTL 创建。只要可能，另一个图形则使用 SG 过程中的一种更直接地创建。某些图形也由 SAS/STAT 过程生成，或带有其他选项。每个示例都提供用于入门 GTL 和 SG 过程的原型代码。提供了 SGPLOT、SGSCATTER 和 SGPANEL 过程可生成的所有基本图形的示例。虽然您不需要编写模板来制作许多有用的图形，但理解 GTL 使您能够创建 SG 过程无法生成的自定义图形。它还可帮助您修改 SAS 提供的有时复杂的模板。

提供了 GTL 中所有主要语句的示例。这些语句可分类如下：

- 图形语句指定许多常用显示，包括散点图、直方图、等高线图、曲面图和箱线图。
- 布局语句指定图形组件的排列。
- 文本语句指定伴随图形元素的描述。
- 控制语句指定条件或迭代控制流。

本书关于图形，而非统计。会创建和显示统计图形，但本书不讨论解释或数据分析的复杂性。它使用简单的数据集，通常是大多数 SAS 用户熟悉的 Sashelp.Class 数据集。根据需要使用其他数据集。目标是向您展示如何制作图形，而不是解释为什么要这样做或之后该做什么。

## GTL 在 SAS 中的作用

重要的是要理解，GTL 是 SAS 为内部使用而开发的语言。SAS 过程编写者使用 GTL 来制作分析过程自动输出的图形。您可以使用相同的 GTL 来制作您的图形。GTL 的开发旨在成为一种全面的语言，用于捕获潜在非常复杂图形的定义。虽然 SAS 向您提供这种语言，但它并非旨在成为远离长期 SAS 用户熟悉语法的明显一步。它是一种新的、不同的语言。话虽如此，随着您对 GTL 的经验增加，您会发现它并不难使用。您肯定会发现，如果您是经验丰富的 SAS 用户，它与您可能预期的有所不同。这在附录 B“了解 GTL 的一些技巧和技术”中有更详细的讨论。如果您发现模板的工作方式与您预期的不符，您可能在附录中找到答案。

## 浏览本书

本书的大部分内容假设您已经熟悉将 ODS Graphics 与 SAS 分析过程一起使用，但不熟悉 SG 过程或 GTL。如果您不熟悉 ODS Graphics 语句、样式、目标等，请参见第 187 页的“ODS Graphics 简介”以获取介绍。您可以在“使用 ODS 进行统计图形”（SAS/STAT 用户指南）中找到更详细的介绍。

附录 B“了解 GTL 的一些技巧和技术”为您提供了关于 GTL 的一些背景信息。当您开始编写自己的模板时，理解这些概念非常重要。后续部分说明了制作不同类型图形的方法，并说明了 GTL 和 SG 过程中的一个或多个语句。常见语句（DEFINE、BEGINGRAPH、LAYOUT OVERLAY 等）仅在“散点图”部分（第 2 页）中详细说明。后续示例假设您已阅读此第一个示例。您还应在继续其他示例之前阅读第 6 页的“回归拟合图”部分。除此之外，您不需要按顺序阅读每个部分。但是，如果您遇到不熟悉的语句，可以使用索引查找其他及更早的示例。4





以下列表可帮助您找到说明每种图表类型的章节：

- “条形图” 第 27 页
- “块图” 第 77 页
- “箱线图” 第 44 页
- “气泡图” 第 56 页
- “连续图例” 第 72 页
- “等高线图” 第 70 页
- “等高线图和散点图叠加” 第 74 页
- “数据面板” 第 106 页
- “密度图” 第 36 页
- “点图” 第 50 页
- “椭圆” 第 52 页
- “边缘图” 第 38 页
- “分组回归拟合图” 第 13 页
- “直方图” 第 32 页
- “折线图” 第 62 页
- “LOESS 拟合图” 第 9 页
- “针图” 第 65 页
- “惩罚 B-样条拟合图” 第 11 页
- “回归拟合图” 第 6 页
- “带置信区间和预测界限的回归拟合图” 第 15 页
- “残差面板” 第 95 页
- “散点图” 第 2 页
- “散点图矩阵” 第 86 页
- “系列图” 第 49 页
- “阶梯图” 第 66 页
- “三维直方图” 第 82 页
- “三维曲面图” 第 80 页
- “矢量图” 第 68 页

熟悉几种基本图表类型后，您可以在以下章节中阅读更多其他主题的内容：

- “针对分组的临时样式修改” 第 146 页
- “全彩色样式” 第 145 页
- “BY 分组” 第 183 页
- “更改标题和轴标签” 第 159 页
- “更改由动态变量设置的标题和轴标签” 第 162 页
- “生存图中的颜色更改” 第 148 页
- “条件模板逻辑” 第 175 页
- “垂线” 第 40 页
- “动态变量和图表模板修改” 第 153 页
- “栅格布局和面板” 第 173 页
- “图例” 第 170 页
- “修改颜色、线条、标记、轴和参考线” 第 167 页
- “ODS 样式” 第 116 页
- “面板显示” 第 179 页
- “文本插入和特殊字符” 第 23 页
- “直接样式修改” 第 149 页

本书的许多章节涉及除所提及的特定图表类型之外的主题。下表列出了一些其他主题以及涉及这些主题的书中章节：

## 表 2 与图表以外主题的交叉引用

| 主题 | 章节 |
|---|---|
| 轴标签和短标签，动态变量存在性评估，数据对象，标题和脚注修改，向图表添加项目或日期，宏变量，使用系统标题和脚注 | “更改由动态变量设置的标题和轴标签” 第 162 页 |
| 带图，系列图，图例 | “带置信区间和预测界限的回归拟合图” 第 15 页 |
| 单元格和单元格标题，侧边栏，标记字符，LAYOUT LATTICE 语句属性，公共轴和轴标签 | “残差面板” 第 95 页 |
| 颜色渐变，样式修改 | “等高线图” 第 70 页 |
| 复杂模板 | “条件模板逻辑” 第 175 页 |
| 计算变量，数据对象 | “图例” 第 170 页 |
| 控制轴附近的空白，指定刻度，控制查看的数据区域，设置轴标签，更改标记类型和大小 | “散点图” 第 2 页 |
| 控制分组级别顺序，共享轴 | “数据面板” 第 106 页 |
| 创建全彩色样式 | “分组回归拟合图” 第 13 页 |
| 设计高度和宽度，LAYOUT LATTICE 语句属性，间距（图表之间的空间），编写模板时使用宏语言 | “散点图矩阵” 第 86 页 |
| EVAL 函数，布尔表达式，观测值选择 | “垂线” 第 40 页 |
| EVAL 函数，参数化语句，透明度 | “条形图” 第 27 页 |
| 直方图，核密度估计 | “密度图” 第 36 页 |
| 宏变量，刻度增量计算，指定刻度值，控制查看的数据区域，参数化语句，隐藏散点图，纵横比，MVAR 和 NMVAR 语句 | “气泡图” 第 56 页 |
| 修改使用 LINK 语句创建的模板 | “BY 分组” 第 183 页 |
| ODS 跟踪输出，SAS 提供的模板源，Unicode，希腊字母 | “更改标题和轴标签” 第 159 页 |
| 参数化线（对角参考线），正方形图，轴标签，将 SAS 提供的模板与 PROC SGRENDER 一起使用 | “动态变量和图表模板修改” 第 153 页 |
| 参数化语句 | “箱线图” 第 44 页 |
| 参数化语句，宏变量 | “直方图” 第 32 页 |
| 参考线，轴抑制 | “修改颜色、线条、标记、轴和参考线” 第 167 页 |
| 参考线，线条属性，等轴 | “矢量图” 第 68 页 |
| 语句顺序，主语句，控制查看的数据区域，更改标记类型和大小 | “等高线图和散点图叠加” 第 74 页 |
| Unicode，下标，上标，希腊字母，\(\hat{\mu}\)，宏变量，栅格布局 | “文本插入和特殊字符” 第 23 页 |
| 使用 SG 过程编写模板，抑制自动图例 | “回归拟合图” 第 6 页 |

## 致谢

我要感谢 Robert Rodriguez 和 Robert Derr 对本书早期草稿的有益意见。我也要感谢我的编辑 George McDaniel 和 Caroline Brickley。最后，我要感谢我的同事 Jeff Cartier，他不幸在本书第一稿写成后不久去世。Jeff 编写了 SAS/STAT 开发者（如我本人）用来学习 GTL 的大部分 ODS Graphics 文档。

## 关于本书

## 目的

本书介绍了图形模板语言 (GTL) 和统计图形 (SG) 过程 SGPLOT、SGSCATTER 和 SGPANEL。此 GTL 使您能够使用强大的语言制作各种现代统计图形。SG 过程使您能够使用更简单但功能较弱的语法制作一组较有限的图形。

## 本书适合您吗？

如果您是 SAS/GRAPH、SAS/STAT 或 SAS/ETS 用户且需要创建图形，那么本书适合您。

## 本书范围

本书介绍了 GTL 和 SG 过程中的所有主要语句。它展示了如何制作各种统计图形。但是，本书不讨论基础统计方法、数据分析或结果解释。

## 本书使用的排版约定

本书使用多种字体样式来呈现信息。下列列表说明了本书中使用的排版约定的含义：

- roman 是大多数文本使用的标准字体样式。
- UPPERCASE ROMAN 用于文本中出现的 SAS 选项和其他 SAS 语言元素。但是，您可以在自己的 SAS 程序中以小写、大写或两者的混合形式输入这些元素。
- MonoSpace 用于文本中出现的较长 SAS 选项、语句和语句片段。文本通常为小写或混合大小写。但是，您可以在自己的 SAS 程序中以小写、大写或两者的混合形式输入这些元素。
- oblique 用于语法定义中选项的用户提供值。在文本中，这些值以斜体书写。
- Helvetica 用于文本中出现的变量和数据集名称。
- monospace 用于示例代码。本书通常对 SAS 代码使用小写或混合大小写字体。

## 开发本书所用的软件

- GTL 和 SG 过程是 SAS/GRAPH 软件的一部分。
- 许多示例使用 SAS/STAT 软件来准备用于显示的数据集。

## 本书使用的数据和程序

本书使用的数据和程序可从此书的配套网站获取：http://support.sas.com/publishing/authors/kuhfeld.html。

## 作者页面

每位 SAS Press 作者都有一个作者页面，其中包含多个与作者相关的功能，包括传记以及即将出版书籍和其他书籍的书籍描述。其他功能包括联系信息、示例章节和示例代码及数据的链接、活动以及偶尔的额外内容。

您可以从 http://support.sas.com/publishing/authors 访问作者页面。

## 示例代码——本书示例触手可得

您可以通过 http://support.sas.com/authors 上的作者页面访问本书的示例程序。选择作者以显示相应的作者页面，选择相应的书籍，然后单击“示例代码和数据”。有关提供示例代码的所有书籍的字母顺序列表，请参见 http://support.sas.com/bookcode。选择标题以显示书籍的示例代码。如果您无法通过网站访问代码，请发送电子邮件至 saspress@sas.com。





## Additional Resources

SAS 为您提供丰富多样的资源，帮助您提升 SAS 技能，充分发掘并运用 SAS 软件的全部功能。无论您身处专业还是学术领域，我们都有学习产品可助您最大限度地发挥 SAS 投资效益。

| 书店 | http://support.sas.com/publishing/ |
| 培训 | http://support.sas.com/training/ |
| 认证 | http://support.sas.com/certify/ |
| 知识库 | http://support.sas.com/resources/ |
| 支持 | http://support.sas.com/techsup/ |
| 学习中心 | http://support.sas.com/learn/ |
| 社区 | http://support.sas.com/community/ |

## 评论或问题？

如果您对本书有任何评论或疑问，可通过 SAS 按以下方式联系作者：

Mail:
SAS Institute Inc.
SAS Press
Attn: Warren F. Kuhfeld
SAS Campus Drive
Cary, NC 27513

E-mail: saspress@sas.com

Fax: (919) 677-4444

请在来信中注明书名。

如需获取 SAS Press 提供的图书完整列表，请访问 http://support.sas.com/publishing。

SAS 出版新闻：

通过订阅 SAS 出版新闻月度电子通讯，可通过电子邮件接收所有新 SAS 出版物的最新信息。请访问 http://support.sas.com/subscribe。

# 第 1 章

## GTL 和 SG 过程

### 目录

- 1.1 散点图 . . . . . . . . . . . . . . . . . . . . . . . . . . 2
- 1.2 回归拟合图 . . . . . . . . . . . . . . . . . . . . . . 6
- 1.2.1 Loess 拟合图 . . . . . . . . . . . . . . . . . . . . . . . . 9
- 1.2.2 惩罚 B-样条拟合图 . . . . . . . . . . . . . . . . 11
- 1.2.3 分组回归拟合图 . . . . . . . . . . . . . . . . 13
- 1.2.4 带置信区间和预测限的回归拟合图 . . 15
- 1.2.5 文本插入和特殊字符 . . . . . . . . . . . . . 23
- 1.3 条形图 . . . . . . . . . . . . . . . . . . . . . . . . . . . 27
- 1.4 直方图 . . . . . . . . . . . . . . . . . . . . . . . . . . . 32
- 1.5 密度图 . . . . . . . . . . . . . . . . . . . . . . . . . . . 36
- 1.5.1 边缘图 . . . . . . . . . . . . . . . . . . . . . . . . . 38
- 1.5.2 落线 . . . . . . . . . . . . . . . . . . . . . . . . . 40
- 1.6 箱线图 . . . . . . . . . . . . . . . . . . . . . . . . . . . . 44
- 1.7 系列图 . . . . . . . . . . . . . . . . . . . . . . . . . . 49
- 1.8 点图 . . . . . . . . . . . . . . . . . . . . . . . . . . . . 50
- 1.9 椭圆 . . . . . . . . . . . . . . . . . . . . . . . . . . . . 52
- 1.10 气泡图 . . . . . . . . . . . . . . . . . . . . . . . . . . 56
- 1.11 折线图 . . . . . . . . . . . . . . . . . . . . . . . . . . . 62
- 1.12 针图 . . . . . . . . . . . . . . . . . . . . . . . . . . . 65
- 1.13 阶梯图 . . . . . . . . . . . . . . . . . . . . . . . . . . . 66
- 1.14 矢量图 . . . . . . . . . . . . . . . . . . . . . . . . . . . 68
- 1.15 等值线图 . . . . . . . . . . . . . . . . . . . . . . . . . 70
- 1.15.1 连续图例 . . . . . . . . . . . . . . . . . . . . . 72
- 1.15.2 等值线图和散点图叠加 . . . . . . . . . . . . 74
- 1.16 块图 . . . . . . . . . . . . . . . . . . . . . . . . . . 77
- 1.17 三维曲面图 . . . . . . . . . . . . . . . . . . . . . . . . . 80
- 1.18 三维直方图 . . . . . . . . . . . . . . . . . . . . . . . . . 82
- 1.19 参考文献 . . . . . . . . . . . . . . . . . . . . . . . . . . 84

![](img/73fc1b1d55e23d32ddfff31af7aa2858_20_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_20_1.png)

本章介绍了 GTL（图形模板语言）和 SG（统计图形）过程。各章节分别介绍不同类型的图表，首先是散点图和拟合图的章节。前几个示例比后面的示例详细得多，因此您在继续阅读后续示例之前，应先阅读前几个示例。具体来说，常见语句（DEFINE、BEGINGRAPH、LAYOUT OVERLAY 等）仅在第 2 页的“散点图”章节中详细说明。后续示例假设您已阅读本示例。您还应在继续阅读其他示例之前，阅读第 6 页的“回归拟合图”章节。除此之外，您无需按顺序阅读每个章节。但是，如果您遇到不熟悉的语句，可以使用索引查找其他更早的示例。早期示例更详细地介绍了基础知识，而后期示例则揭示了 GTL 和 SG 过程更多的细微差别和强大功能。

## 1.1 散点图

散点图是使用笛卡尔坐标显示两个定量变量的图形。数据显示为一组点，每个点的一个变量值位于水平轴上，另一个变量值位于垂直轴上。以下步骤创建一个图形模板，可用于创建 Sashelp.Class 数据集的散点图：

```
proc template;
   define statgraph classscatter;
   begingraph;
      entrytitle 'Weight By Height';
      layout overlay;
         scatterplot y=weight x=height;
      endlayout;
   endgraph;
end;
run;
```

定义新模板的 PROC TEMPLATE 步骤以 PROC TEMPLATE 语句开头，后跟一个或多个以 DEFINE 语句开头、以 END 语句结尾的语句块。最终的 RUN 语句不是必需的。当 SAS 遇到与 DEFINE 语句匹配的 END 语句时，会编译每个模板。

与所有图形模板一样，此模板以 DEFINE STATGRAPH 语句开头，后跟模板名称。在此示例中，创建了一个名为 classscatter 的图形模板。本示例中的下一条语句是 BEGINGRAPH 语句。它提供了一个位置，用于指定影响图形大小、图形边框和图形背景颜色的选项。构建图形的大多数语句都在 BEGINGRAPH/ENDGRAPH 块内指定。1 图形标题在 GTL 中通过 ENTRYTITLE 语句指定，该语句紧跟在 BEGINGRAPH 语句之后。系统标题（在 TITLE 和 TITLE n 语句中指定的标题）和系统脚注不会作为图形的一部分出现。

对于单个图表（与包含两个或多个图表的面板相对），下一条语句通常是 LAYOUT OVERLAY 语句。它配有 ENDLAYOUT 语句，创建图表的语句位于两者之间。LAYOUT OVERLAY 语句提供了一个位置，用于指定控制刻度、刻度标签、轴、轴类型、轴标签、网格等的选项。在此示例中，未指定任何选项。

唯一的图形语句是 SCATTERPLOT 语句，它将变量 Weight 绘制在 Y 轴上，将变量 Height 绘制在 X 轴上。您可以使用此模板通过以下步骤创建散点图：

```
proc sgrender data=sashelp.class template=classscatter;
run;
```

PROC SGRENDER 步骤仅包含数据集规范和模板规范。其余所有指令都在模板中。结果显示在图 1.1 中。

或者，您可以使用 PROC SGPLOT 而无需创建模板来制作此图，方法如下：

```
proc sgplot data=sashelp.class;
   title 'Weight By Height';
   scatter y=weight x=height;
run;
```

输入 SAS 数据集在 DATA= 选项中指定，标题在 TITLE 语句中指定。SCATTER 语句用于构建图表，将变量 Weight 放在 Y 轴上，将变量 Height 放在 X 轴上。结果显示在图 1.2 中。两个图表相同。当您可以使用简单的 SG 过程步骤来制作所需图表时，应该这样做。GTL 对于简单图表来说更复杂，但它使您能够制作无法使用 SG 过程制作的更复杂图表。此处提供了简单的 GTL 示例，以帮助您创建更复杂的图表。





![](img/73fc1b1d55e23d32ddfff31af7aa2858_22_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_22_1.png)

以下步骤在更改默认轴和其他选项的同时创建散点图：

```
proc template;
  define statgraph classscatter;
    begingraph;
      entrytitle 'Weight By Height';
      layout overlay /
        xaxisopts=(offsetmin=0.05 offsetmax=0.05 label='Class Height')
        yaxisopts=(offsetmin=0.05 offsetmax=0.05 label='Class Weight'
        linearopts=(tickvaluesequence=(start=50
        end=150 increment=25) viewmin=50));
      scatterplot y=class height x=class height / datalabel=name
        markerattrs=(symbol=circlefilled
        color=black size=3px);
    endlayout;
  endgraph;
end;
run;
```

```
proc sgplot data=sashelp.class;
  title 'Weight By Height';
  scatterplot y=weight x=height / datalabel=name
    markerattrs=(symbol=circlefilled
    color=black size=3px);
  xaxis offsetmin=0.05 offsetmax=0.05 label='Class Height';
  yaxis offsetmin=0.05 offsetmax=0.05 label='Class Weight'
    values=(50 to 150 by 25);
run;
```

轴选项在 GTL 的 LAYOUT OVERLAY 语句以及 PROC SGPLOT 的 XAXIS 和 YAXIS 语句中指定。在两个图和两个轴上，都指定了偏移量，以便每个轴的前 5% (OFFSETMIN=0.05) 和后 5% (OFFSETMAX=0.05) 留空。从美学角度来看，在轴和图中的点之间留出少量间隔通常很美观。在两个图中，都使用 LABEL= 选项为 X 轴和 Y 轴指定了轴标签。刻度值使用以下选项指定：linearopts=(tickvaluesequence=(start=50 end=150 increment=25) viewmin=50)。选项名 LINEAROPTS= 是因为对数轴的选项指定方式与普通线性轴的选项不同。此组选项生成从 50 到 150、增量为 25 的刻度。但是，如果刻度远超出数据范围，ODS Graphics 不会自动使用所有刻度。选项 VIEWMIN=50 确保显示最小刻度。如果没有此选项，这些数据的第一个刻度将不显示。还有一个未在此示例中使用的 VIEWMAX= 选项。在 PROC SGPLOT 的 SCATTER 语句中，使用 VALUES=(50 TO 150 BY 25) 选项请求相同的刻度。选项 DATALABEL=Name 使用 Name 变量对点进行标记。选项 markerattrs=(symbol=circlefilled color=black size=3px) 指定黑色填充圆形标记，大小为三像素。结果显示在图 1.3 和图 1.4 中。两个图相同。

下一部分从散点图开始，并向其中添加回归拟合函数。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_24_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_24_1.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_24_2.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_24_3.png)

## 1.2 回归拟合图

回归拟合图由两个定量变量的散点图以及叠加的线性或非线性拟合函数组成。Y 轴上的值通常使用最小二乘法从 X 和 Y 变量计算得出，尽管后续示例中说明了其他方法。以下步骤显示了一个可用于创建 Sashelp.Class 数据集散点图及线性回归拟合线的模板：

```
proc template;
   define statgraph classreg;
      begingraph;
         entrytitle 'Linear Regression';
         layout overlay;
            scatterplot y=weight x=height;
            regressionplot y=weight x=height;
         endlayout;
      endgraph;
   end;
run;
```

SCATTERPLOT 语句在 Y 轴上绘制变量 Weight，在 X 轴上绘制变量 Height。REGRESSIONPLOT 语句默认通过 Y 轴上由变量 Weight 定义、X 轴上由变量 Height 定义的点拟合一条直线。可以使用此模板，通过以下步骤创建图形：

```
proc sgrender data=sashelp.class template=classreg;
run;
```

结果显示在图 1.5 中。

或者，可以按照以下方式使用 PROC SGPLOT 创建此图：

```
proc sgplot data=sashelp.class noautolegend;
   title 'Linear Regression';
   reg y=weight x=height;
run;
```

在此示例中，单个 REG 语句同时提供散点图和拟合线，其语法与 GTL 中的 REGRESSIONPLOT 语句类似。NOAUTOLEGEND 语句与 PROC SGPLOT 一起使用，以抑制自动生成的图例的显示。结果显示在图 1.6 中。两个图相同。

带有 DEGREE=3 选项的 REGRESSIONPLOT 语句通过变量定义的点找到一个三次多项式拟合函数。可以指定 DEGREE=2 以用于二次拟合函数。普通线性回归的默认次数为 1。以下步骤创建一个三次拟合函数：

```
proc template;
   define statgraph classreg;
      begingraph;
         entrytitle 'Cubic Fit Function';
         layout overlay;
            scatterplot y=weight x=height;
            regressionplot y=weight x=height / degree=3;
         endlayout;
      endgraph;
   end;
run;
```

```
proc sgrender data=sashelp.class template=classreg;
run;
```

```
proc sgplot data=sashelp.class noautolegend;
   title 'Cubic Fit Function';
   reg y=weight x=height / degree=3;
run;
```

这些步骤的结果显示在图 1.7 和图 1.8 中。两个图相同。

SG 过程通过在 GTL 中编写模板并使用它来生成图形。PROC SGPLOT 和 PROC SGPANEL 在 PROC 语句上有一个 TMPLOUT= 选项，用于将生成的模板写入文件。可以查看该模板，甚至可以使用或修改它以供 PROC SGRENDER 使用。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_26_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_26_1.png)

以下步骤说明此选项：

```
proc sgplot data=sashelp.class noautolegend tmplout='fitmplt.sas';
   title 'Cubic Fit Function';
   reg y=weight x=height / degree=3;
run;
```

生成的模板显示在图 1.11 中，它与本示例中使用的模板非常接近。

### 图 1.11 拟合图生成的模板

```
proc template;
   define statgraph sgplot;
      begingraph;
      EntryTitle "Cubic Fit Function" /;
      layout overlay;
         ScatterPlot X=Height Y=Weight / primary=true;
         Regression Plot X=Height Y=Weight / NAME="REG" LegendLabel="Regression" Degree=3;
      endlayout;
   endgraph;
end;
run;
```

当需要对结果进行更显式的控制并需要更详细的结果时，可以使用 SAS/STAT 过程来创建拟合图。拟合图由包括 REG、GLM 和 TRANSREG 在内的多个过程直接创建。以下步骤直接使用 PROC REG 和 PROC GLM 创建拟合图，并生成图 1.9 和图 1.10：

```
ods graphics on;
proc reg data=sashelp.class;
   model weight = height;
run;
proc glm data=sashelp.class;
   model weight = height;
run;
```

![](img/73fc1b1d55e23d32ddfff31af7aa2858_27_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_27_1.png)

### 1.2.1 Loess 拟合图

Loess 拟合图由两个定量变量的散点图以及叠加的非线性拟合函数组成。Loess 拟合函数是使用非参数局部加权散点图平滑技术（Cleveland, Devlin, and Grosse 1988）找到的。以下步骤展示了如何在散点图上显示 Loess 拟合：

```
proc template;
   define statgraph classloess;
      begingraph;
         entrytitle 'Loess Fit Function';
         layout overlay;
            scatterplot y=weight x=height;
            loessplot y=weight x=height;
         endlayout;
      endgraph;
   end;
run;
```

```
proc sgrender data=sashelp.class template=classloess;
run;
```

```
proc sgplot data=sashelp.class noautolegend;
   title 'Loess Fit Function';
   loess y=weight x=height;
run;
```

GTL 中的 LOESSPLOT 语句和 PROC SGPLOT 中的 LOESS 语句通过 Y 轴上由变量 Weight 定义、X 轴上由变量 Height 定义的点拟合一个非参数回归函数。NOAUTOLEGEND 语句与 PROC SGPLOT 一起使用，以抑制自动生成的图例的显示。这些步骤的结果显示在图 1.12 和图 1.13 中。





![](img/73fc1b1d55e23d32ddfff31af7aa2858_28_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_28_1.png)

当您需要对结果进行更明确的控制，并且关注对数据进行详细的统计分析，而不仅仅是带拟合函数的图表时，可以使用 PROC LOESS 创建这些图。

以下数据集包含复活节岛与澳大利亚达尔文之间 168 个月期间的月平均大气压差测量值（美国国家标准与技术研究院 1998）：

```
data ENSO;
   input Pressure @@;
   Month=_N_;
   format Pressure 4.1;
   format Month 3.0;
   datalines;
12.9 11.3 10.6 11.2 10.9  7.5  7.7 11.7
... more lines ...
;

```

可以使用以下语句以两种不同的方式为这些数据计算 loess 拟合：

```
ods graphics on;

proc loess data=ENSO;
   model Pressure=Month;
   run;

proc loess data=ENSO;
   model Pressure=Month / select=AICC(global) ;
   run;

```

这些步骤的结果显示在图 1.14 和图 1.15 中。图 1.14 中的图表示局部最优，图 1.15 中的图表示全局最优。有关 loess 和此示例的更多信息，请参见“LOESS 过程”（SAS/STAT 用户指南）。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_29_0.png)

### 1.2.2 惩罚 B 样条拟合图

惩罚 B 样条拟合图由两个定量变量的散点图以及叠加的非线性拟合函数组成。惩罚 B 样条拟合函数是使用一种灵活的方法（Eilers and Marx 1996）找到的，该方法会自动选择最小化修正 AIC 准则 AICC 的平滑参数。以下步骤展示了如何制作惩罚 B 样条拟合图：

```
proc template;
   define statgraph classpbs;
      begingraph;
         entrytitle 'Penalized B-Spline Fit Function';
         layout overlay;
            scatterplot y=weight x=height;
            pbsplineplot y=weight x=height;
         endlayout;
      endgraph;
   end;
run;
```

```
proc sgrender data=sashelp.class template=classpbs;
run;
```

```
proc sgplot data=sashelp.class noautolegend;
   title 'Penalized B-Spline Fit Function';
   pbspline y=weight x=height;
run;
```

GTL 中的 PBSPLINE 语句和 PROC SGPLOT 中的 PBSPLINE 语句会通过 Y 轴上变量 Weight 和 X 轴上变量 Height 定义的点，拟合一条使用自动选择平滑参数的平滑函数。这些步骤的结果显示在图 1.16 和图 1.17 中。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_30_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_30_1.png)

当您需要对结果进行更明确的控制，并且关注对数据进行详细的统计分析，而不仅仅是带拟合函数的图表时，可以使用 PROC TRANSREG 创建这些图。

以下数据集包含复活节岛与澳大利亚达尔文之间 168 个月期间的月平均大气压差测量值（美国国家标准与技术研究院 1998）：

```
data ENSO;
   input Pressure @@;
   Month=_N_;
   format Pressure 4.1;
   format Month 3.0;
   datalines;
12.9 11.3 10.6 11.2 10.9 7.5 7.7 11.7

   ... more lines ...
   ;
```

可以使用以下语句以两种不同的方式为这些数据计算惩罚 B 样条拟合：

```
ods graphics on;

proc transreg data=enso;
   model identity(pressure) = pbspline(month) ;
   run;

proc transreg data=enso;
   model identity(pressure) = pbspline(month / sbc lambda=2 10000 range) ;
   run;
```

这些步骤的结果显示在图 1.18 和图 1.19 中。图 1.18 中的图表示全局最优，图 1.19 中的图表示局部最优。有关惩罚 B 样条和此示例的更多信息，请参见“TRANSREG 过程”（SAS/STAT 用户指南）。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_31_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_31_1.png)

### 1.2.3 分组回归拟合图

之前的示例展示了几种带有单个定量因变量和单个定量自变量的拟合图。本示例使用的模型还包含一个分类或组变量，并为每个组拟合具有单独截距和函数的模型。以下步骤为男性和女性分别生成一个三次拟合函数：

```
proc sort data=sashelp.class out=class;
  by sex;
run;

proc template;
  define statgraph classgroup;
    begingraph;
      entrytitle 'Separate Fit By Sex';
      layout overlay;
        scatterplot y=weight x=height / group=sex;
        regressionplot y=weight x=height / group=sex degree=3
          discretelegend 'reg' / title='Sex';
      endlayout;
    endgraph;
  end;
run;
```

```
proc sgrender data=class template=classgroup;
run;

proc sgplot data=class;
  title 'Separate Fit By Sex';
  reg y=weight x=height / group=sex degree=3;
run;
```

![](img/73fc1b1d55e23d32ddfff31af7aa2858_32_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_32_1.png)

结果显示在图 1.20 和图 1.21 中。SCATTERPLOT 语句和 REGRESSIONPLOT 语句中的 GROUP= 选项用于使用 ODS 样式中指定的规则显示每组观测值。使用本书默认样式 STATISTICAL 样式时，女性显示为蓝色圆点并带有蓝色实线拟合函数，男性显示为红色加号并带有红色虚线拟合函数。对每组分别进行计算。因此，输入数据集必须按组变量排序。REGRESSIONPLOT 语句使用 NAME=’reg’ 选项指定一个名称。该名称在 DISCRETELEGEND 语句中指定以生成图例。SCATTERPLOT 语句也可以提供一个名称，并可在 DISCRETELEGEND 语句中指定。但是，对于这种类型的图，拟合函数与其对应的点颜色相同，因此 REGRESSIONPLOT 语句的图例就足够了。DISCRETELEGEND 语句中的 TITLE= 选项为图例提供标题。在 PROC SGPLOT 中，带有 GROUP= 选项的 REG 语句会创建散点图、拟合函数和图例。这些图是相同的。

以下步骤制作相同的图，但这次使用 ModStyle SAS 自动调用宏来创建仅颜色样式：

```
%modstyle(parent=statistical, name=StatColor)
ods listing style=StatColor;
proc sgrender data=class template=classgroup;
run;
proc sgplot data=class;
title 'Separate Fit By Sex';
reg y=weight x=height / group=sex degree=3;
run;
```

结果显示在图 1.22 和图 1.23 中。两组的标记均为圆点，线型为实线。两个图是相同的。您也可以使用此宏为每组指定颜色、线型和标记符号。有关 ModStyle 宏的更多信息，请参见第 145 页的“全彩色样式”部分。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_33_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_33_1.png)

### 1.2.4 带置信限和预测限的回归拟合图

本示例介绍带图和系列图。带图用于以填充带的形式显示置信限。系列图是连接一系列点（例如预测值）的函数，可用于显示拟合函数。以下步骤说明了创建 ODS 图形的 SAS/STAT 过程为您自动完成了多少工作，PROC SGPLOT 为您自动完成了多少工作，以及如果您想在 PROC TEMPLATE 或 PROC SGPLOT 中通过自行指定每个图形组件来创建相同或类似的图，您需要完成多少工作。以下步骤创建带置信限和预测限的三次拟合图：

```
ods graphics on;
proc transreg data=sashelp.class;
model identity(weight) = spline(height);
output out=class clm cli p;
run;
```

```
proc sgplot data=sashelp.class;
title 'Cubic Fit';
reg y=weight x=height / degree=3 cli clm;
run;
```

第一个图由 PROC TRANSREG 自动创建，并显示在图 1.24 中。只需要 PROC 和 MODEL 语句。OUTPUT 语句及其选项创建用于后续步骤的输出数据集，但制作拟合图不需要它们。第二个图直接在 PROC SGPLOT 中创建，并显示在图 1.25 中。REG 语句中的 CLI 选项（单个预测值的置信限）生成外带（预测限），CLM 选项（平均预测值的置信限）生成内带（置信限）。

这两个图相似但不完全相同。标题不同，图例顺序不同，拟合函数的标签也不同。此外，PROC SGPLOT 自动创建更平滑的



通过为插值计算预测值、置信度和预测限来工作。PROC TRANSREG 默认仅为每个观察到的 X 值计算这些值。这种差异通常仅在小型数据集（例如本示例中使用的数据集）中才会显现。

以下步骤使用 PROC TRANSREG 的输出数据集，并通过分别手动请求散点图、拟合函数、预测限和置信限（每个使用单独的语句）来生成相同的图表：

```
proc template;
   define statgraph classfit;
      begingraph;
         entrytitle 'Cubic Fit';
         layout overlay;
            bandplot limitupper=cmweight limitlower=cmweight x=height /
               connectorder=axis outlineattrs=GraphConfidence
               name='95% Confidence Limits';
            bandplot limitupper=ciweight limitlower=cilweight x=height /
               connectorder=axis display=(outline)
               outlineattrs=GraphPredictionLimits
               name='95% Prediction Limits';
            scatterplot y=weight x=height;
            seriesplot y=pweight x=height / name='Fit' legendlabel='Fit'
               connectorder=xaxis lineattrs=GraphFit;
            discretelegend 'Fit' '95% Confidence Limits'
               '95% Prediction Limits';
         endlayout;
      endgraph;
   end;
run;
```

```
proc sgrender data=class template=classfit;
run;
```

```
proc sort data=class out=sorted;
   by height;
run;
```

```
proc sgplot data=sorted;
   title 'Cubic Fit';
   band upper=cmweight lower=cmweight x=height /
      fillattrs=GraphConfidence
      name='b1' legendlabel='95% Confidence Limits';
   band upper=ciweight lower=cilweight x=height /
      nofill lineattrs=GraphPredictionLimits
      name='b2' legendlabel='95% Prediction Limits';
   scatterplot y=weight x=height;
   series y=pweight x=height / legendlabel='Fit' lineattrs=GraphFit name='f';
   keylegend 'f' 'b1' 'b2';
run;
```

以下 GTL 语句生成置信限：

```
bandplot limitupper=cmuweight limitlower=cmlweight x=height / connectorder=axis outlineattrs=GraphConfidence name='95% Confidence Limits';
```

在 X 轴变量 Height 的范围内，下限变量 cmlweight 和上限变量 cmuweight 之间显示一个填充的带。CONNECTORDER=AXIS 选项沿 X 轴从左到右连接数据点。OUTLINEATTRS= 选项为轮廓指定 GraphConfidence 样式元素。NAME= 选项提供语句名称，以便可以将置信限信息添加到图例中。

以下 GTL 语句生成预测限：

```
bandplot limitupper=ciuweight limitlower=cilweight x=height / connectorder=axis display=(outline) outlineattrs=GraphPredictionLimits name='95% Prediction Limits';
```

在 X 轴变量 Height 的范围内，下限变量 cilweight 和上限变量 ciuweight 之间显示限值。CONNECTORDER=AXIS 选项沿 X 轴从左到右连接数据点。DISPLAY= 选项用于仅显示带的轮廓而不是整个带。OUTLINEATTRS= 选项为轮廓指定 GraphPredictionLimits 样式元素。NAME= 选项提供语句名称，以便可以将预测限信息添加到图例中。

以下 GTL 语句生成散点图：

```
scatterplot y=weight x=height;
```

它在 Y 轴上绘制变量 Weight，在 X 轴上绘制变量 Height。

以下 GTL 语句生成带有拟合函数的系列图：

```
seriesplot y=pweight x=height / name='Fit' legendlabel='Fit' connectorder=axis lineattrs=GraphFit;
```

预测值之前已由 PROC TRANSREG 计算，因此 SERIESPLOT 语句仅将它们连接起来以提供拟合函数。图例的标签为 'Fit'。LINEATTRS= 为拟合线指定 GraphFit 样式。与 BANDPLOT 语句一样，指定了 CONNECTORDER=AXIS 和 NAME= 选项。

以下 GTL 语句从三个命名语句生成图例：

```
discretelegend 'Fit' '95% Confidence Limits' '95% Prediction Limits';
```

结果显示在图 1.26 中。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_36_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_36_1.png)

PROC SGPLOT 中的 BAND 语句要求数据集按 X 轴变量 Height 排序。因此，下一个图表的第一步是 PROC SORT。PROC SGPLOT 中的第一个绘图语句如下：

```
band upper=cmweight lower=cmlweight x=height / fillattrs=GraphConfidence name='b1' legendlabel='95% Confidence Limits';
```

在 X 轴变量 Height 的范围内，下限变量 cmlweight 和上限变量 cmweight 之间显示一个填充的带。FILLATTRS= 选项为填充（带）指定 GraphConfidence 样式元素。NAME= 选项提供语句名称，以便可以将置信限信息添加到图例中。LEGENDLABEL= 选项提供与置信限信息一起在图例中显示的文本。

以下 PROC SGPLOT 语句生成预测限：

```
band upper=ciuweight lower=cilweight x=height / nofill lineattrs=GraphPredictionLimits name='b2' legendlabel='95% Prediction Limits';
```

在 X 轴变量 Height 的范围内，下限变量 cilweight 和上限变量 ciuweight 之间显示限值。NOFILL 选项仅生成轮廓而不是带。LINEATTRS= 选项为轮廓指定 GraphPredictionLimits 样式元素。NAME= 选项提供语句名称，以便可以将预测限信息添加到图例中。LEGENDLABEL= 选项提供与预测限信息一起在图例中显示的文本。

以下 PROC SGPLOT 语句生成散点图：

```
scatterplot y=weight x=height;
```

它在 Y 轴上绘制变量 Weight，在 X 轴上绘制变量 Height。

以下 PROC SGPLOT 语句生成带有拟合函数的系列图：

```
series y=pweight x=height / legendlabel='Fit' lineattrs=GraphFit name='f';
```

### 图 1.28 预测限轮廓

![](img/73fc1b1d55e23d32ddfff31af7aa2858_37_0.png)

### 图 1.29 置信样式元素

![](img/73fc1b1d55e23d32ddfff31af7aa2858_37_1.png)

预测值之前已由 PROC TRANSREG 计算，因此它仅将它们连接起来以提供拟合函数。图例的标签为 'Fit'。LINEATTRS= 为拟合线指定 GraphFit 样式。与 BAND 语句一样，指定了 NAME= 选项。

以下 PROC SGPLOT 语句从三个命名语句生成图例：

```
keylegend 'f' 'b1' 'b2' ;
```

结果显示在图 1.27 中。

PROC SGPLOT 中的 REG 语句和 GTL 中的 REGPLOT 语句都接受以下选项以及许多其他选项：

- ALPHA=0.05（默认值）生成 95% 置信限和预测限。要生成 99% 置信限和预测限，请指定 ALPHA=0.01。

- CURVELABEL='string' 为回归函数指定标签。

之前的步骤使用 GTL、PROC TEMPLATE 和 PROC SGRENDER 显示由另一个过程（PROC TRANSREG）计算的回归结果。接下来的一系列步骤在 GTL、PROC TEMPLATE 和 PROC SGRENDER 内部完成所有计算并显示结果。以下示例说明了 MODELBAND 语句，以及使用和覆盖样式元素来控制置信限和预测限外观的技术。

以下步骤创建图 1.28：

```
proc template;
   define statgraph classfit1;
      begingraph;
         entrytitle 'Cubic Fit';
         layout overlay;
            modelband "cliband" / display=(outline);
            modelband "clmband";
            scatterplot y=y x=x;
            regressionplot y=y x=x / degree=3
               clm="clmband" cli="cliband";
         endlayout;
      endgraph;
   end;
run;

proc sgrender data=sashelp.class template=classfit1;
run;
```

带有 CLM="clmband" 选项的 REGRESSIONPLOT 语句根据名为 "clmband" 的 MODELBAND 语句上指定的选项显示置信限。此 MODELBAND 语句没有选项，因此会生成默认带图，该图由无轮廓的填充带组成。同样，CLM="cliband" 选项根据名为 "cliband" 的 MODELBAND 语句上指定的选项显示预测限。此 MODELBAND 语句指定要显示带的轮廓，但不填充带。语句按在模板中指定的顺序执行。先绘制预测限，然后是置信限，接着是散点图，最后是拟合函数。放置在后面的图元素可能会遮挡先前放置的图元素。因此，您不希望最后绘制带图，因为您将无法看到拟合函数和许多点。

以下步骤创建图 1.29：

```
proc template;
   define statgraph classfit2;
      begingraph;
         entrytitle 'Cubic Fit';
         layout overlay;
            modelband "cliband" / fillattrs=GraphConfidence;
            modelband "clmband" / fillattrs=GraphConfidence2;
            scatterplot y=y x=x;
            regressionplot y=y x=x / degree=3
               clm="clmband" cli="cliband";
         endlayout;
      endgraph;
   end;
run;

proc sgrender data=sashelp.class template=classfit2;
run;
```

在此示例中，FillAttrs=GraphConfidence 选项使用 GraphConfidence 样式元素来控制预测限的外观，而 FillAttrs=GraphConfidence2 选项使用 GraphConfidence2 样式元素来控制置信限的外观。





### 图 1.30 轮廓、填充、透明度

![](img/73fc1b1d55e23d32ddfff31af7aa2858_39_0.png)

### 图 1.31 样式元素覆盖

![](img/73fc1b1d55e23d32ddfff31af7aa2858_39_1.png)

以下步骤创建图 1.30：

```
proc template;
   define statgraph classfit3;
      begingraph;
      entrytitle 'Cubic Fit';
      layout overlay;
      modelband "cliband" / outlineattrs=GraphPredictionLimits
         display=(outline)
         datatransparency=0.5;
      modelband "clmband" / fillattrs=GraphConfidence
         datatransparency=0.5;
      scatterplot y=weight x=height;
      regressionplot y=weight x=height / degree=3
         clm="clmband" cli="cliband";
      endlayout;
   endgraph;
end;
run;

proc sgrender data=sashelp.class template=classfit3;
run;
```

图 1.30 的样式与 PROC TRANSREG 直接生成的图（如图 1.24 所示）以及 PROC SGPLOT 直接生成的图（如图 1.25 所示）相似。由于 DISPLAY=(OUTLINE) 选项，预测限显示为没有填充的轮廓。线条样式由 OutlineAttrs=GraphPredictionLimits 选项控制，该选项使用 GraphPredictionLimits 样式元素，在该样式中指定虚线。DATATRANSPARENCY=0.5 选项指定使带和轮廓的透明度为默认值的 50%。由于 DISPLAY= 选项的默认设置 DISPLAY=(FILL)，置信限显示为没有轮廓的带。填充样式由 FillAttrs=GraphConfidence 选项控制，该选项使用 GraphConfidence 样式元素。

以下步骤创建图 1.31：

```
proc template;
   define statgraph classfit4;
      begingraph;
         entrytitle 'Cubic Fit';
         layout overlay;
            modelband "cliband" /
               outlineattrs=GraphPredictionLimits (pattern=solid)
               display=(outline)
               datatransparency=0.5 ;
            modelband "clmband" /
               fillattrs=GraphConfidence (color=cx88AAAA)
               datatransparency=0.5 ;
            scatterplot y=weight x=height;
            regressionplot y=weight x=height / degree=3
               clm='clmband' cli='cliband';
         endlayout;
      endgraph;
   end;
run;

proc sgrender data=sashelp.class template=classfit4;
run;
```

这些步骤与前面的步骤类似。但是，GraphPredictionLimits 样式元素的一部分被覆盖，即线条模式。选项 OutlineAttrs=GraphPredictionLimits (Pattern=Solid) 使用 GraphPredictionLimits 元素中的所有样式元素（默认线条样式除外）来创建预测限。同样，FillAttrs=GraphConfidence (Color=cx88AAAA) 选项覆盖 GraphConfidence 样式元素的颜色。所有颜色都可以采用 CXrrggbb 形式的值指定，其中最后六个字符指定十六进制范围 00 到 FF（或十进制 0 到 255）上的 RGB（红、绿、蓝）值。HLS（色相/亮度/饱和度）颜色规范以及 SAS/GRAPH 中可用的所有其他颜色规范在 ODS Graphics 中也可用。

### 图 1.32 带 GTL 的内嵌文本

![](img/73fc1b1d55e23d32ddfff31af7aa2858_41_0.png)

### 图 1.33 带 GTL 的特殊字符

![](img/73fc1b1d55e23d32ddfff31af7aa2858_41_1.png)

### 图 1.34 带 PROC SGPLOT 的特殊字符

![](img/73fc1b1d55e23d32ddfff31af7aa2858_41_2.png)

### 图 1.35 带 GTL 的替代语法

![](img/73fc1b1d55e23d32ddfff31af7aa2858_41_3.png)

### 1.2.5 文本内嵌和特殊字符

本节展示如何将文本插入图中，包括带上标（R²）的文本和带特殊字符的希腊字母（μ̂）。该图是第 6 页“回归拟合图”部分中的三次拟合函数。以下步骤使用三次多项式模型运行 PROC TRANSREG，并创建包含回归拟合统计量（包括 R 平方和因变量均值）的 ODS 输出数据集：

```
proc transreg data=sashelp.class ss2;
   ods output fitstatistics=fs;
   model identity(weight) = spline(height) ;
run;
```

以下步骤将 R 平方存储在宏变量 R2 中，将均值存储在宏变量 Mean 中：

```
data _null_;
 set fs;
 if n_ = 1 then call symputx('R2', put(value2, 4.2), 'G');
 if n_ = 2 then call symputx('mean', put(value1, best6.), 'G');
 run;
```

R 平方值采用 4.2 格式存储，均值采用 BEST6. 格式存储。两者均存储在全局宏符号表中。这些值将在后续步骤中作为内嵌文本条目插入到图中。

以下步骤创建在左上角显示 R 平方和均值的图：

```
proc template;
 define statgraph classreg1;
  mvar r2 mean;
  begingraph;
   entrytitle 'Cubic Fit Function';
   layout overlay;
    entry halign=left 'R' {sup '2'} ' = ' r2
          ", Mean = " mean / valign=top;
    scatterplot y=weight x=height /
         regressionplot y=weight x=height / degree=3;
   endlayout;
  endgraph;
 end;
run;

proc sgrender data=sashelp.class template=classreg1;
run;
```

MVAR 语句指定两个宏变量 R2 和 Mean，以便它们可以在模板的其他部分中使用。本示例中的 ENTRY 语句在图的左上角添加一行文本，内容包括“R2”、等号、格式化的 R 平方值、逗号和空格、“Mean =”以及均值。内嵌文本条目由 ENTRY 语句上的一系列值创建，包括常量文本、特殊字符和从宏变量中检索的值。语法 ‘R’ {sup ‘2’} 展示了上标的语法。（同样，下标的语法如下：‘x’ {sub ‘i'}。）请注意，宏变量未指定与符号。因此，它们的值不会在 PROC TEMPLATE 编译模板之前立即检索；相反，值是在运行 PROC SGRENDER 时检索。这种方法使您可以创建一次模板，并针对两个统计量的不同值重复用于不同的分析。另请注意，规范 {sup ‘2’} 未出现在引号中。如果它出现在引号中，则图中将出现“{sup ‘2'}”而不是“2”。结果显示在图 1.32 中。

以下步骤将相同信息插入图中，但有两点不同：

```
proc template;
   define statgraph classreg2;
   mvar r2 mean;
   begingraph;
      entrytitle 'Cubic Fit Function';
      layout overlay /
         layout gridded / autoalign=(topleft topleft
                              bottomright bottomleft) ;
         entry 'R' (sup '2') ' = ' r2;
         entry " (*ESC*){unicode mu} (*ESC*){unicode hat} = " mean /
            textattrs=GraphValueText(family=GraphUnicodeText:FontFamily);
      endlayout;
      scatterplot y=weight x=height;
      regressionplot y=weight x=height / degree=3;
   endgraph;
end;
run;
```

```
proc sgrender data=sashelp.class template=classreg2;
run;
```

此步骤的结果显示在图 1.33 中。在本示例中，文本分为两行，且均值由 "$\hat{\mu}$" 而不是 "Mean" 标记。LAYOUT GRIDDED 语句将两个 ENTRY 语句分组，使它们能够作为一个组移动和定位，彼此紧随其后。您可以在 LAYOUT 和 ENDLAYOUT 语句之间放置任意数量的 ENTRY 语句。LAYOUT GRIDDED 语句有多个选项。例如，您可以指定 OPAQUE=TRUE、BORDER=TRUE 和 BACKGROUNDCOLOR=style-reference | color 选项来创建带有背景和颜色的不透明框。在本示例中，AUTOALIGN= 选项用于指定首选位置列表。ODS Graphics 将条目放置在列表中第一个可用位置。在本示例中，右上角有数据，因此条目放置在左上角。

第二个 ENTRY 语句使用出现在引号中的规范 (*ESC*){UNICODE mu} (*ESC*) {UNICODE hat} 来指定 "$\hat{\mu}$"。特殊字符作为带有转义序列的 Unicode 字符指定。(*ESC*) 规范是一个标志，指示后面跟有特殊字符。(*ESC*) 规范的使用将在本节后面讨论。目前，只需注意 (sup '2') 规范未加引号且未转义，而 Unicode 规范加引号且已转义。TEXTATTRS= 选项指定使用包含 Unicode 字符的字体。请注意，两行的字体不同。另请注意，添加了额外空白以稍微更好地对齐每行的各个部分。

希腊字母按以下方式指定：{UNICODE letter}。小写希腊字母按名称指定（例如，ALPHA、BETA、GAMMA、... OMEGA）。大写希腊字母在名称后附加 _U 来指定（例如，ALPHA_U、BETA_U、GAMMA_U、... OMEGA_U）。其他关键字包括 BAR、BAR2、HAT、TILDE 和 PRIME。这些 Unicode 值属于名为组合（非间距）变音符号的 Unicode 范围。这意味着它们被绘制为叠加在前一个字符上，而不是在下一个位置。这些字符应始终紧跟在要覆盖的字符之后。因此，{UNICODE MU}{UNICODE HAT}（正确）不同于 {UNICODE HAT}{UNICODE MU}（顺序颠倒且不正确），也不同于 {UNICODE MU} {UNICODE HAT}（包含空格，因此也不正确）。




Unicode 联盟（http://unicode.org/）在 http://www.unicode.org/charts/charindex.html 上提供了一个字符代码页面。

以下步骤使用 PROC SGPLOT 并生成图 1.34 中显示的图表，该图表与图 1.33 中显示的图表类似，图 1.33 是在前面的步骤中通过 PROC TEMPLATE 和 PROC SGRENDER 创建的：

```sas
proc sgplot data=sashelp.class noautolegend;
   title 'Cubic Fit Function';
   inset "R(&RSC{) (sup '2') = &r2"
      "(*ESC*){unicode mu} = &ESC*){unicode hat} = &mean" /
      position=topleft;
   reg y=weight x=height / degree=3;
run;
```

本示例中使用 INSET 语句来生成两个条目，因为指定了两个带引号的字符串。在 INSET 语句中（与 GTL 中的 ENTRY 语句不同），每个字符串形成一行，并且每个字符串都必须完全加引号，即使提供了特殊字符。每个 Unicode、上标和下标规范都必须转义，因为每个规范都必须出现在带引号的字符串中。这就是 ODS Graphics 知道即将出现特殊字符的方式。否则，这些规范中的每一个都将“原样”出现在图中。由于 PROC SGPLOT 不像 GTL 那样有 MVAR 语句，宏变量出现在双引号内并带有与符号。它们的值在运行 PROC SGPLOT 时解析。请注意，规范 "R(&RSC{) (sup '2') = &r2" 包含外部双引号和内部单引号。需要使用外部双引号，以便宏变量能够解析。内部引号也可以使用双引号，但必须将它们加倍，以免结束字符串（例如，如下所示："R(&RSC{) (sup ""2"") = &r2"）。PROC SGPLOT 中不需要 TEXTATTRS= 选项。遇到 Unicode 字符时，它会自动切换到相应的字体。

本示例的最后一步使用 PROC TEMPLATE 和 PROC SGRENDER 生成不带任何转义字符的图表。以下步骤生成图 1.35：

```sas
proc template;
   define statgraph classreg3;
      mvar r2 mean;
      begingraph;
         entrytitle 'Cubic Fit Function';
         layout overlay;
            layout gridded / autoalign=(topright topleft
                                 bottomright bottomleft);
               entry 'R' (sup '2') ' = ' r2;
               entry ' (unicode mu){unicode hat} ' = ' mean /
                  textattrs=GraphValueText(family=GraphUnicodeText:FontFamily);
            endlayout;
            scatterplot y=weight x=height;
            regressionplot y=weight x=height / degree=3;
         endlayout;
      endgraph;
   end;
run;
```

```sas
proc sgrender data=sashelp.class template=classreg3;
run;
```

### 图 1.36 带自定义模板的条形图

![](img/73fc1b1d55e23d32ddfff31af7aa2858_45_0.png)

### 图 1.37 使用 PROC SGPLOT 的条形图

![](img/73fc1b1d55e23d32ddfff31af7aa2858_45_1.png)

### 图 1.38 带自定义模板的条形图

![](img/73fc1b1d55e23d32ddfff31af7aa2858_45_2.png)

### 图 1.39 使用 PROC SGPLOT 的条形图

![](img/73fc1b1d55e23d32ddfff31af7aa2858_45_3.png)

## 1.3 条形图

条形图是一个带有矩形条的图表，其长度与所表示的值成正比（例如，均值、百分比、总和等）。条形图用于比较分类变量两个或多个水平上定量变量的值。以下步骤生成按车辆类型划分的里程水平条形图：

```sas
proc template;
   define statgraph barchart;
   begingraph;
      entrytitle 'Average Highway Mileage';
      layout overlay;
         barchart x=type y=mpg_highway / stat=mean orient=horizontal;
      endlayout;
   endgraph;
end;
run;
```

```sas
proc sort data=sashelp.cars out=cars;
   by descending type;
run;

proc sgrender data=cars template=barchart;
run;

proc sgplot data=sashelp.cars;
   title 'Average Highway Mileage';
   hbar type / response=mpg_highway stat=mean;
run;
```

在 GTL 中，BARCHART 语句与 ORIENT=HORIZONTAL 选项一起创建水平条形图。使用 STAT=MEAN 选项时，X= 离散变量的每个类别都会显示 Y= 变量的均值。STAT= 的选项包括：FREQ、PCT、SUM 和 MEAN。在运行 PROC SGRENDER 之前对数据进行排序，以便车辆类型将以 PROC SGPLOT 使用的相同排序顺序出现。如果没有此步骤，车辆类型将以它们在原始数据集中出现的顺序出现。PROC SORT 需要按降序对数据进行排序，这将按从上到下的字母顺序显示条形。PROC SGPLOT 使用 HBAR 语句，在斜杠前首先指定离散变量，并在 RESPONSE= 选项中指定响应变量。STAT= 的选项包括：FREQ、SUM 和 MEAN。结果显示在图 1.36 和图 1.37 中。

以下步骤生成按车辆类型划分的里程垂直条形图：

```sas
proc template;
   define statgraph barchart;
      begingraph;
         entrytitle 'Average Highway Mileage';
         layout overlay;
            barchart x=type y=mpg_highway / stat=mean;
         endlayout;
      endgraph;
   end;
run;

proc sort data=sashelp.cars out=cars;
   by type;
run;

proc sgrender data=cars template=barchart;
run;

proc sgplot data=sashelp.cars;
   title 'Average Highway Mileage';
   vbar type / response=mpg_highway stat=mean;
run;
```

PROC SORT 用于按升序对数据进行排序，这将按从左到右的字母顺序显示条形。此处的其他选项是前面步骤中选项的明显变体。在 GTL 中，默认方向是 ORIENT=VERTICAL，在 PROC SGPLOT 中，VBAR 语句生成垂直条形图。结果显示在图 1.38 和图 1.39 中。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_47_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_47_1.png)

以下步骤使用 NUMSTD=2 和 LIMITSTAT=STDERR 选项向垂直条形图添加显示两个标准误差的误差棒：

```sas
proc sgplot data=sashelp.cars noautolegend;
   title 'Average Mileage by Vehicle Type';
   vbar type / response=mpg_highway stat=mean numstd=2 limitstat=stderr;
   footnote justify=left 'Error Bars Show 2 Standard Errors';
run;
```

此步骤的结果未显示，但它们与图 1.40 中显示的图表几乎相同。

前面的条形图示例为 ODS Graphics 提供原始数据以及每个组中的多个观测值。ODS Graphics 通过 PROC SGRENDER 中的 BARCHART 语句或 PROC SGPLOT 中的 VBAR 或 HBAR 语句执行计算以获取均值、百分比或其他统计量并生成结果。本节其余部分仅将 PROC TEMPLATE 和 PROC SGRENDER 与 BARCHARTPARM 语句一起使用。名称中包含“PARM”的语句不会执行汇总数据的计算。您提供一个数据集，每个组一个观测值以及需要显示的信息。使用 BARCHARTPARM 语句的优点是您可以精确控制组的创建方式。您可以使用 PROC SUMMARY 或 PROC MEANS 等过程从原始数据创建此数据集。以下步骤使用 BARCHARTPARM 语句生成显示带误差棒的组均值的条形图：

```sas
proc summary data=sashelp.cars nway;
   class type;
   var mpg_highway;
   output out=mileage mean=mean stderr=stderr;
run;
```

```sas
proc template;
   define statgraph barchartparm;
      begingraph;
         entrytitle   "Average Mileage by Vehicle Type";
         entryfootnote halign=left textattrs=GraphValueText
            "Error Bars Show 2 Standard Errors";
      layout overlay;
         barchartparm x=type y=mean /
            errorlower=eval(mean - 2 * stderr)
            errorupper=eval(mean + 2 * stderr);
      endlayout;
      endgraph;
   end;
run;

proc sgrender data=mileage template=barchartparm;
run;
```

结果显示在图 1.40 中。在 GTL 中，ENTRYTITLE 语句提供标题，ENTRYFOOTNOTE 语句提供脚注。ENTRYFOOTNOTE 语句上指定的选项用于控制脚注的位置和外观。HALIGN=LEFT 选项将脚注左对齐；默认值为居中。TEXTATTRS= 选项使用 GraphValueText 样式元素显示脚注。GraphFootnoteText 样式元素是默认值，在 STATISTICAL 样式中使用斜体字体。

BARCHARTPARM 语句在 X= 选项上指定变量 Type，在 Y= 选项上指定变量 Mean。这些变量在 PROC TEMPLATE 语句之后的 PROC SUMMARY 步骤中计算。GTL 可以执行计算并使用输入数据的函数形式的变量。这些计算始终在 EVAL 函数的上下文中执行。此 BARCHARTPARM 语句使用以下语法创建下限和上限误差棒：ErrorLower=eval(Mean - 2 * StdErr) ErrorUpper=eval(Mean + 2 * StdErr)。变量 Mean 和 StdErr 由 PROC SUMMARY 计算。EVAL 函数中的表达式从均值中加减两个标准误差以生成误差棒。

PROC SUMMARY 创建带有描述性统计量的输出数据集。NWAY 选项仅输出 n-way（在此例中为 one-way）频数。这会抑制创建带有总体均值的观测值。CLASS 语句变量 Type 的每个级别都会创建一个观测值，并从变量 MPG_Highway 计算组均值。均值存储在变量 Mean 中，标准误差存储在变量 StdErr 中。PROC SGRENDER 生成图 1.40。




以下步骤使用 ORIENT=HORIZONTAL 选项并创建在图 1.41 中显示的水平条形图：

```
proc template;
   define statgraph barchartparm;
  begingraph;
     entrytitle "Average Mileage by Vehicle Type";
     entryfootnote halign=left textattrs=GraphValueText
        "Error Bars Show 2 Standard Errors";
  layout overlay;
     barchartparm x=type y=mean / orient=horizontal
        datatransparency=0.75
        errorlower=eval(mean - 2 * stderr)
        errorupper=eval(mean + 2 * stderr);
  endlayout;
  endgraph;
end;
run;
```

```
proc sgrender data=mileage template=barchartparm;
run;
```

在此步骤中，指定了 DATATRANSPARENCY=0.75 选项，使条形的透明度为默认值的 75%。值范围从 0 到 1，值越接近 1，条形越接近不可见。默认值为 DATATRANSPARENCY=0。

### 图 1.42 带自定义模板的直方图

![](img/73fc1b1d55e23d32ddfff31af7aa2858_50_0.png)

### 图 1.43 带 PROC SGPLOT 的直方图

![](img/73fc1b1d55e23d32ddfff31af7aa2858_50_1.png)

### 图 1.44 带标准轴的直方图

![](img/73fc1b1d55e23d32ddfff31af7aa2858_50_2.png)

### 图 1.45 带箱端刻度的直方图

![](img/73fc1b1d55e23d32ddfff31af7aa2858_50_3.png)

## 1.4 直方图

直方图以条形形式显示表格化的频数、百分比或比例。每个条形代表定量变量的一个不重叠区间。以下步骤生成直方图并显示 Sashelp.Class 数据集中体重的分布：

```
proc template;
   define statgraph classhist;
  begingraph;
     entrytitle 'Distribution of Weight';
     layout overlay;
        histogram weight;
     endlayout;
  endgraph;
end;
run;
```

```
proc sgrender data=sashelp.class template=classhist;
run;
proc sgplot data=sashelp.class;
title 'Distribution of Weight';
histogram weight / showbins;
run;
```

GTL 和 PROC SGPLOT HISTOGRAM 语句都指定要显示的变量。在 PROC SGPLOT 中，SHOWBINS 选项指定使用值箱的中点来创建水平轴的刻度标记。默认情况下，刻度标记基于最小值和最大值以固定间隔创建。

结果显示在图 1.42 和图 1.43 中。两个图表相同。

以下步骤创建未分箱轴的直方图：

```
proc template;
define statgraph classhist;
begingraph;
entrytitle 'Distribution of Weight ';
layout overlay;
histogram weight / binaxis=false;
endlayout;
endgraph;
end;
run;
```

```
proc sgrender data=sashelp.class template=classhist;
run;
```

```
proc sgplot data=sashelp.class;
title 'Distribution of Weight';
histogram weight;
run;
```

两个图表相同，其中一个显示在图 1.44 中。刻度基于增量从最小值到最大值，所有这些都与箱宽无关。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_52_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_52_1.png)

以下步骤生成在每个箱末端带有箱标签的直方图：

```
proc template;
   define statgraph classhist;
   begingraph;
      entrytitle 'Distribution of Weight';
      layout overlay;
         histogram weight / endlabels=true;
      endlayout;
   endgraph;
   end;
run;

proc sgrender data=sashelp.class template=classhist;
run;
```

结果显示在图 1.45 中。

前面的直方图示例为 ODS Graphics 提供原始数据以及每个数据范围中的多个观测值。ODS Graphics 执行计算并生成结果。本节其余部分仅将 PROC TEMPLATE 和 PROC SGRENDER 与 HISTOGRAMPARM 语句一起使用。该语句要求数据已汇总。您提供一个每个条形一个观测值以及需要显示的信息的数据集。使用 HISTOGRAMPARM 语句的优点是您可以精确控制数据的分组方式。您可以使用 PROC FREQ 等过程从原始数据创建此数据集。以下步骤使用 HISTOGRAM 语句生成直方图：

```
data class;
   set sashelp.class;
   w1 = round(weight - 10, 20) + 10;
   w2 = round(weight, 25);
   label w1 = 'Weight' w2 = 'Weight';
run;
```

```
proc freq data=class;
  tables w1 / out=freqs1 noprint;
  tables w2 / out=freqs2 noprint;
run;
```

```
proc template;
  define statgraph classhist;
    mvar x;
    begingraph;
      entrytitle 'Distribution of Weight';
      layout overlay;
        histogramparm x=x y=count;
      endlayout;
    endgraph;
  end;
run;
```

```
%let x = w1;
proc sgrender data=freqs1 template=classhist;
run;
```

```
%let x = w2;
proc sgrender data=freqs2 template=classhist;
run;
```

第一个 DATA 步骤创建两个新变量 W1 和 W2。变量 W1 包含每个人的体重，四舍五入后，四舍五入值之间的增量为 20。每个四舍五入值都是 10 的倍数（50、70、90 ...），但不是 20 的倍数（40、60、70 ...）。这是通过减去 10、四舍五入到最近的 20 的倍数，然后向四舍五入值加上 10 来实现的。变量 W2 包含每个人的体重，四舍五入到最近的 25 的倍数。PROC FREQ 用于对两个变量中每个体重组的值数量进行汇总。结果存储在 SAS 数据集的 Count 变量中。

HISTOGRAMPARM 语句在 Y= 选项上指定每个区间的频数变量。X= 选项指定包含区间中点的变量。在此示例中，而不是命名数据集中的变量，规范 X=X 指定宏变量 X。MVAR 语句指定在运行 PROC SGRENDER 时（或者更一般地说，在使用模板的过程运行时，而不是在运行 PROC TEMPLATE 时）检索宏变量 X 的值。请注意，宏变量在指定时不带 & 符号。因此，它们的值不会在 SAS 通常处理宏变量并执行替换时进行替换。在运行第一个 PROC SGRENDER 步骤时，宏变量 X 的值为 W1，因此 X= 规范实际上变为 X=W1。对于第二个 PROC SGRENDER 步骤，X= 规范实际上变为 X=W2。使用 MVAR 语句而不是直接规范，以便同一模板可用于生成两个图表，一个用于 W1，另一个用于 W2。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_54_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_54_1.png)

## 1.5 密度图

概率密度函数描述样本空间中每个点的概率密度。随机变量落在给定集合内的概率由该集合上的密度积分给出。常见的概率密度函数包括正态分布、卡方分布、F 分布和 Student t 分布。核密度估计是一种非参数方法，用于估计随机变量的概率密度函数。以下步骤生成直方图和核密度函数，并显示 Sashelp.Class 数据集中体重的分布：

```
proc template;
   define statgraph classhistden;
      begingraph;
         entrytitle 'Distribution of Weight';
         layout overlay;
            histogram weight;
            densityplot weight / kernel();
         endlayout;
      endgraph;
   end;
run;
```

```
proc sgrender data=sashelp.class template=classhistden;
run;
```

```
proc sgplot data=sashelp.class noautolegend;
   title 'Distribution of Weight';
   histogram weight / showbins;
   density weight / type=kernel;
run;
```

两个过程都有与之前一样的 HISTOGRAM 语句。在 GTL 中，DENSITYPLOT 语句使用规范 KERNEL() 创建核密度。在 PROC SGPLOT 中，DENSITY 语句使用规范 TYPE=KERNEL 创建核密度。结果显示在图 1.48 和图 1.49 中。

以下步骤生成直方图和正态密度函数，并显示 Sashelp.Class 数据集中体重的分布：

```
proc template;
define statgraph classhistden2;
    begingraph;
        entrytitle 'Distribution of Weight ';
        layout overlay;
            histogram weight;
            densityplot weight / normal();
        endlayout;
    endgraph;
end;
run;
```

```
proc sgrender data=sashelp.class template=classhistden2;
run;
```

```
proc sgplot data=sashelp.class noautolegend;
    title 'Distribution of Weight';
    histogram weight / showbins;
    density weight / type=normal;
run;
```

这些步骤的结果与之前的步骤仅在密度函数的形状上有所不同，未显示。

当您希望更明确地控制结果，并且对数据进行详细统计分析而不仅仅是生成图表时，可以使用 PROC UNIVARIATE 或 PROC KDE 直接创建直方图并执行核密度估计。

以下步骤使用 PROC KDE 和 PROC UNIVARIATE 执行单变量和双变量核密度估计：

```
ods graphics on;
proc kde data=sashelp.class;
    univariate weight;
run;
```

```
proc kde data=sashelp.class;
    bivar height weight;
run;
```



```
proc univariate data=sashelp.class;
   var weight;
   histogram weight / kernel normal;
run;
```

```
proc univariate data=sashelp.class;
   class sex;
   var weight;
   histogram weight / kernel normal;
run;
```

这些步骤的结果显示在图 1.50、图 1.51、图 1.52 和图 1.53 中。有关核密度估计和 PROC KDE 的更多信息，请参阅“KDE 过程”（SAS/STAT 用户指南）。有关 PROC UNIVARIATE 的更多信息，请参阅 Base SAS 过程指南：统计过程。

### 1.5.1 边缘图

边缘图由小垂直线组成，用于显示图表底部每个单独数据值的位置。边缘图最常叠加在其他图表（如直方图）上。以下步骤创建直方图、核密度函数和边缘图：

```
proc template;
   define statgraph classhistden;
      begingraph;
         entrytitle 'Distribution of Weight';
         layout overlay;
            histogram weight;
            densityplot weight / kernel();
            fringeplot weight;
         endlayout;
      endgraph;
   end;
run;
```

```
proc sgrender data=sashelp.class template=classhistden;
run;
```

结果显示在图 1.54 中。PROC SGPLOT 中不提供边缘图。

### 图 1.50 PROC KDE 单变量密度

![](img/73fc1b1d55e23d32ddfff31af7aa2858_57_0.png)

### 图 1.51 PROC KDE 双变量密度

![](img/73fc1b1d55e23d32ddfff31af7aa2858_57_1.png)

### 图 1.52 PROC UNIVARIATE 直方图

![](img/73fc1b1d55e23d32ddfff31af7aa2858_57_2.png)

### 图 1.53 PROC UNIVARIATE 分组直方图

![](img/73fc1b1d55e23d32ddfff31af7aa2858_57_3.png)

### 图 1.54 直方图、密度和边缘图

![](img/73fc1b1d55e23d32ddfff31af7aa2858_57_4.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_58_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_58_1.png)

### 1.5.2 下降线

本节展示如何向图表添加下降线。下降线是从图表中的一点到某个坐标轴的线。本节的第二部分还展示了表达式的一些创造性用法。以下步骤创建正态密度函数，并在 –3、–2、–1、0、1、2 和 3 处绘制垂直下降线：

```
data x(drop=c);
 c = sqrt( 2 * constant('pi') );
 do x = -4 to 4 by .05;
   y = exp(-0.5 * x ** 2) / c;
   if -3.5 le x le 3.5 and abs(x - round(x)) < 1e-8 then z = y;
   else z = . ;
   output;
 end;
run;

proc template;
   define statgraph normal;
   begingraph;
   entrytitle 'Normal Density Function';
   layout overlay;
   seriesplot x=x y=y / lineattrs=graphfit;
   dropline x=x y=z / dropto=x;
   endlayout;
   endgraph;
end;
run;

proc sgrender data=x template=normal;
run;
```

DATA 步骤创建正态密度函数的 X 和 Y 坐标，y = e^{-1/2 x^2} / \sqrt{2\pi}。它还创建一个变量 z，当 x 是 -3 到 3 范围内的整数时，z 等于 y。变量 z 包含下降线的 Y 轴坐标，而变量 x 的所有其他值均为缺失值。更准确地说，当 x 在 -3.5 到 3.5 范围内，且 x 与 x 四舍五入到最近整数的绝对差小于 1E-8 时，变量 z 会存储非缺失值。

模板包含一个 SERIESPLOT 语句，它使用 GraphFit 样式元素绘制正态密度函数。在 STATISTICAL 样式中，这会生成比默认函数更粗的函数。DROPLINE 语句由于 DROPTO=X 选项，从 XY 坐标向 X 轴绘制线条。该图由 PROC SGRENDER 生成，结果显示在图 1.55 中。

下一个示例的目的不是向你展示应该如何做事；而是向你展示可能如何做事。它大量依赖 EVAL 函数中的表达式，该函数在前面的示例中以简单方式使用过。这个下一个示例仅使用包含正态密度函数 X 和 Y 坐标的数据集，并通过表达式生成其所需的所有其他信息。在 DATA 步骤中生成所有这些信息会更容易。然而，看到无需 DATA 步骤即可完成此操作是有启发性的。当你修改 SAS 为与 SAS 分析过程配合使用而提供的模板时，不能向数据对象添加新列。你只能使用过程提供的信息。此示例创建带有下降线的正态密度函数，类似于前面的示例。然而，它还为每条线提供一个标签，显示落在下降线下方的曲线下面积比例，并隐藏轴标签。以下步骤创建显示在图 1.56 中的图表：

```
data x(drop=c);
   c = sqrt(2 * constant('pi'));
   do x = -4 to 4 by 0.05;
      y = exp(-0.5 * x ** 2) / c;
      output;
   end;
run;
```

```
proc template;
   define statgraph normal;
      begingraph;
         entrytitle 'Normal Density Function';
         layout overlay;
            seriesplot x=x y=y / lineattrs=graphfit;
            scatterplot x=eval((log(-3.5 le x le 3.5 and
               abs(x - round(x)) < 1e-8) + 1) * x - 0.5)
               y=eval(0 * x + 0.04) /
               markercharacter=eval(put(probnorm(x), 4.3));
            dropline x=x y=eval((log(-3.5 le x le 3.5 and
               abs(x - round(x)) < 1e-8) + 1) * y) / dropto=x;
         endlayout;
      endgraph;
   end;
run;
```

```
proc sgrender data=x template=normal;
label x = '00'x y = '00'x;
run;
```

DATA 步骤使用正态密度函数创建变量 x 和 y。SERIESPLOT 语句显示此函数，并与本节第一部分中的 SERIESPLOT 语句匹配。DROPLINE 语句现在指定形式为 Y=EVAL(...) 的表达式，而不是像先前所示的 Y=Z 这样的列。该表达式如下：

```
eval( (log(-3.5 le x le 3.5 and abs(x - round(x)) < 1e-8) + 1) * y )
```

该表达式的一部分如下：

```
-3.5 le x le 3.5 and abs(x - round(x)) < 1e-8
```

这与先前步骤中 IF 语句使用的表达式匹配。当 x 是 –3 到 3 范围内的整数时，此布尔（或逻辑）表达式为真（或 1），对于其他每个值则为假（或 0）。为示例说明，如果将此表达式替换为其可能结果，“0 或 1”，则得到以下内容：

```
eval( (log(0 or 1) + 1) * y )
```

当布尔表达式为真或 1 时，表达式 (log(0 or 1) + 1) 变为 (log(1) + 1)，即 0 + 1 = 1。当布尔表达式为假或 0 时，表达式 (log(0 or 1) + 1) 变为 (log(0 or 1) + 1)，即缺失值加 1 仍为缺失值（或“.”）。公式 (log( 布尔表达式 ) + 1) 在表达式为真时求值为 1，在表达式为假时求值为缺失值。因此，乘积 (log( 布尔表达式 ) + 1) * 其他表达式 在布尔表达式为真时变为其他表达式，否则为缺失值。你可以使用这种公式，仅在 GTL 语句中选择某些观测值进行处理，这些语句不提供 FREQ= 选项或其他观测值选择机制。带有此表达式的 DROPLINE 语句产生与本节第一部分中使用的更简单 DROPLINE 语句相同的结果。

模板包含一个新语句，即 SCATTERPLOT 语句，用于显示每条下降线之前的曲线下面积。SCATTERPLOT 语句如下：

```
scatterplot x=eval( (log(-3.5 le x le 3.5 and abs(x - round(x)) < 1e-8) + 1) * x - 0.5)
y=eval(0 * x + 0.04) /
markercharacter=eval( put(probnorm(x) , 4.3)) ;
```

目标是将概率值（或曲线下面积）放置在每条线的左侧，并稍微位于 X 轴上方，以免与密度函数冲突。像之前一样简化，X= 选项使用以下表达式：

```
eval( (log(0 or 1) + 1) * x - 0.5)
```

当表达式为真时（x 是 –3 到 3 范围内的整数），结果为 x – 0.5，否则为缺失值。此表达式为显示曲线下面积的散点图提供 X 坐标。Y 轴坐标为 y=eval( 0 * x + 0.04)，生成恒定 Y 坐标 0.04。不接受 Y=0.04 或 Y=EVAL(0.04) 等更简单的表达式，因此你可以指定一个



通过向变量的 0 倍加上一个常数来得到常数。MARKERCHARACTER= 选项指定一个用于替代符号显示的标签。该值或表达式可以是字符型或数值型，因此你可以直接指定：MarkerCharacter=Eval(ProbNorm(x))。不过，这样会产生比你需要的更多的小数位数。PUT 函数用于将概率或曲线下面积格式化为 4.3 格式。

图 1.56 在坐标轴上没有标签。这是通过在 PROC SGRENDER 步骤中指定的语句 label x='00'x y='00'x 实现的。这将两个变量的标签设置为以十六进制常数指定的空值。或者，你可以在 LAYOUT OVERLAY 语句中指定选项 xaxisOpts=(Display=(Line Ticks TickValues)) yaxisOpts=(Display=(Line Ticks TickValues))。

你还可以对该图进行其他操作。请注意，图 1.55 和图 1.56 都没有显示精确的几何形状。也就是说，两者的 Y 轴上 y = 0 都不与 X 轴对应。你可以在 LAYOUT OVERLAY 语句中指定 yAxisOpts=(OffsetMin=0) 来纠正此问题。虽然这修复了几何问题，但会使 -3 和 3 处的垂线难以看清。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_62_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_62_1.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_62_2.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_62_3.png)

## 1.6 箱线图

箱线图通过五数概括（最小值、二十五百分位数、中位数、七十五百分位数和最大值）显示数据组的分布。可选地，还可以显示均值和异常值。以下步骤生成按性别分组的体重垂直箱线图：

```
proc template;
   define statgraph classbox;
   begingraph;
      entrytitle 'Distribution of Weight By Sex';
      layout overlay;
         boxplot y=weight x=sex;
      endlayout;
   endgraph;
end;
run;
```

```
proc sgrender data=sashelp.class template=classbox;
run;
```

```
proc sgplot data=sashelp.class noautolegend;
title 'Distribution of Weight By Sex';
vbox weight / category=sex;
run;
```

```
proc sgrender data=sashelp.class template=classbox;
run;
```

```
proc sgplot data=sashelp.class noautolegend;
title 'Distribution of Weight By Sex';
vbox weight / category=sex;
run;
```

在 GTL 中，BOXPLOT 语句请求一个垂直箱线图，X= 选项命名分类变量，Y= 选项命名定量变量。在 PROC SGPLOT 中，VBOX 语句请求一个垂直箱线图，定量变量在斜杠之前指定，分类变量在 CATEGORY= 选项中指定。结果显示在图 1.57 和图 1.58 中。结果相同，只是类别顺序不同。在 GTL 中，类别按输入数据集中的顺序出现。在 PROC SGPLOT 中，类别按排序顺序出现。

以下步骤生成按性别分组的体重水平箱线图：

```
proc template;
define statgraph classbox;
begingraph;
entrytitle 'Distribution of Weight By Sex';
layout overlay;
boxplot y=weight x=sex / orient=horizontal;
endlayout;
endgraph;
end;
run;
```

```
proc sgrender data=sashelp.class template=classbox;
run;
```

```
proc sgplot data=sashelp.class noautolegend;
title 'Distribution of Weight By Sex';
hbox weight / category=sex;
run;
```

这里的选项是前面步骤中选项的明显变体。结果显示在图 1.59 和图 1.60 中。

你也可以使用 PROC BOXPLOT 生成箱线图。以下步骤生成垂直和水平箱线图：

```
ods graphics on;
proc sort data=sashelp.class out=class;
by sex;
run;
proc boxplot data=class;
plot weight*sex;
run;
```

### 图 1.61 使用 PROC BOXPLOT 的垂直箱线图

![](img/73fc1b1d55e23d32ddfff31af7aa2858_64_0.png)

### 图 1.62 使用 PROC BOXPLOT 的水平箱线图

![](img/73fc1b1d55e23d32ddfff31af7aa2858_64_1.png)

```
proc boxplot data=class;
   plot weight*sex / horizontal;
run;
```

结果显示在图 1.61 和图 1.62 中。有关 PROC BOXPLOT 的更多信息，请参阅“BOXPLOT 过程”（SAS/STAT 用户指南）。

前面的箱线图示例为 ODS Graphics 或 PROC BOXPLOT 提供原始数据，并且每个组中有多个观测值。ODS Graphics 或 PROC BOXPLOT 执行计算以获取统计信息并生成结果。本节其余部分仅将 PROC TEMPLATE 和 PROC SGRENDER 与 BOXPLOTPARM 语句结合使用。该语句需要汇总数据，而不是原始数据。你提供一个数据集，每个组每个统计量包含一个观测值以及需要显示的信息。使用 BOXPLOTPARM 语句的优势是你可以对计算进行精确控制。你可以使用 PROC UNIVARIATE 等过程从原始数据创建此数据集。

以下步骤创建 BOXPLOTPARM 语句所需的输入数据集：

```
proc univariate data=sashelp.class;
   var weight;
   class sex;
   ods output quantiles=q;
run;

data q2;
   set q;
   quantile = scan(quantile, 2, ' ');
   if quantile ne ' ' ;
run;

proc print;
run;
```

![](img/73fc1b1d55e23d32ddfff31af7aa2858_65_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_65_1.png)

运行 PROC UNIVARIATE 以获取分类变量 Sex 各级别中变量 Weight 的分位数（最小值、二十五百分位数、中位数、七十五百分位数和最大值）。ODS OUTPUT 语句用于创建包含分位数信息的输出数据集。该数据集不是 BOXPLOTPARM 语句所期望的格式，因此使用 DATA 步骤将数据转换为适当的形式。在 PROC UNIVARIATE 表和 ODS 输出数据集中，有一个名为 Estimate 的变量包含分位数，还有一个名为 Quantile 的变量包含分位数标签，标签如下：100% Max、99%、95%、90%、75% Q3、50% Median、25% Q1、10%、5%、1%、0% Min。基本箱线图只需要 Max、Q3、Median、Q1 和 Min 统计量，并且只期望这些标签（即不带“n%”部分）。DATA 步骤语句 quantile = scan(quantile, 2, ' ') 仅提取由空格分隔的第二个值。这将创建 BOXPLOTPARM 语句所期望的标签。大写、小写和混合大小写值同样有效。语句 if quantile ne ' ' 丢弃标签为空的观测值，只保留标记为 Max、Q3、Median、Q1 和 Min 的值。这些值显示在图 1.65 中。其他统计量可能包括：MEAN（数据均值）、OUTLIER（位于下限和上限栅栏之外的观测值）、FAROUTLIER（位于下限和上限远栅栏之外的观测值）和 STD（标准差）。

### 图 1.65 参数化箱线图的输入

按性别分组的体重分布

| Obs | 变量名 | 性别 | 分位数 | 估计值 |
|---|---|---|---|---|
| 1 | Weight | F | Max | 112.50 |
| 2 | Weight | F | Q3 | 102.50 |
| 3 | Weight | F | Median | 90.00 |
| 4 | Weight | F | Q1 | 84.00 |
| 5 | Weight | F | Min | 50.50 |
| 6 | Weight | M | Max | 150.00 |
| 7 | Weight | M | Q3 | 128.00 |
| 8 | Weight | M | Median | 107.25 |
| 9 | Weight | M | Q1 | 85.00 |
| 10 | Weight | M | Min | 83.00 |

以下步骤生成按性别分组的体重箱线图，如图 1.63 所示：

```
proc template;
   define statgraph boxplotparm1;
      begingraph;
         entrytitle "Class Data Set Weights";
         layout overlay;
            boxplotparm y=estimate x=sex stat=quantile;
         endlayout;
      endgraph;
   end;
run;

proc sgrender data=q2 template=boxplotparm1;
run;
```

BOXPLOTPARM 语句在 Y= 选项中指定分位数和其他统计量，在 X= 选项中指定组，在 STAT= 选项中指定统计量的标签。以下步骤创建不带填充的水平箱线图并生成图 1.64：

```
proc template;
   define statgraph boxplotparm2;
      begingraph;
         entrytitle "Class Data Set Weights";
         layout overlay;
            boxplotparm y=estimate x=sex stat=quantile /
               orient=horizontal display=(median);
         endlayout;
      endgraph;
   end;
run;

proc sgrender data=q2 template=boxplotparm2;
run;
```

选项 ORIENT=HORIZONTAL 创建水平箱线图。DISPLAY= 选项的默认值为 DISPLAY=STANDARD，这与 DISPLAY=(CAPS FILL MEAN MEDIAN OUTLIERS) 相同。选项 DISPLAY=(MEDIAN) 在框中显示中位数，而不填充框，也不显示线条上的端盖，或均值或异常值（如果已提供的话）。





![](img/73fc1b1d55e23d32ddfff31af7aa2858_67_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_67_1.png)

## 1.7 系列图

系列图是两个定量变量的图形显示，其中点通过直线段连接，且通常不单独显示点。当点彼此靠近时，结果看起来可以是一条平滑曲线。系列图用于显示回归拟合函数和随时间变化的趋势。以下步骤为三只股票中的每一只生成系列图：

```
proc template;
   define statgraph seriesplot;
   begingraph;
      entrytitle 'Stock Trends';
      layout overlay;
         seriesplot x=date y=close / group=stock name='stocks';
         discretelegend 'stocks' / title='Stock';
      endlayout;
   endgraph;
end;
run;
```

```
proc sgrender data=sashelp.stocks template=seriesplot;
run;
```

```
proc sgplot data=sashelp.stocks;
   title 'Stock Trends';
   series x=date y=close / group=stock;
run;
```

GTL中的SERIESPLOT语句和PROC SGPLOT中的SERIES语句连接X轴上X=Date变量和Y轴上Y=Close变量的数据点，针对分类GROUP=Stock变量中的每个值。SERIESPLOT语句被命名，以便生成标题为'Stock'的图例。在PROC SGPLOT中，图例会自动生成。结果显示在图1.66和图1.67中。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_68_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_68_1.png)

## 1.8 点图

点图显示从定量变量计算出的每个分类或分组变量水平的汇总统计量。以下步骤展示了生成点图的两种方法：

```
proc means data=sashelp.class noprint nway;
   var height;
   class age;
   output out=class mean=height lclm=lower uclm=upper;
   label height = 'Height (Mean)';
run;

proc template;
   define statgraph dotplot;
      begingraph;
         entrytitle 'Average Height By Age';
         layout overlay / yaxisopts=(type=discrete griddisplay=on
            reverse=true);
         scatterplot y=age x=height / errorlower=lower xerrorupper=upper
            markerattrs=(symbol=circlefilled) name='dot';
         legendlabel='Height (Mean), 95% Confidence Limits';
         discretelegend 'dot';
         endlayout;
      endgraph;
   end;
run;
```

```
proc sgrender data=class template=dotplot;
run;
```

```
proc sgplot data=sashelp.class;
   title 'Average Height By Age';
   dot age / response=height stat=mean limits=both;
run;
```

在PROC SGPLOT中，DOT语句用于为斜杠前指定的变量Age的各个水平生成RESPONSE=Height变量的点图。每个年龄显示平均身高，以及两个方向的置信限。结果显示在图1.69中。

GTL没有点图语句；但是，一旦数据用PROC MEANS处理过，SCATTERPLOT语句就拥有所有所需的选项。PROC MEANS用于创建输出数据集，其中包含每个年龄组的平均身高和另外两个变量。变量Lower包含置信区间的下限，变量Upper包含置信区间的上限。此外，还为平均身高提供了标签，与PROC SGPLOT自动生成的标签一致。LAYOUT OVERLAY语句选项YAXISOPTS=(TYPE=DISCRETE)指定X轴是离散的（而默认轴是线性的）。YAXISOPTS=(REVERSE=TRUE)选项反转Y轴，使得沿Y轴垂直向上移动时值递减而非递增。

SCATTERPLOT语句用于显示分类变量Y=Age各水平的响应变量X=Height。误差棒绘制在XERRLOWER=Lower变量的值到XERRUPPER=Upper变量的值的范围内。由于选项MARKERATTRS=(SYMBOL=CIRCLEFILLED)，均值显示为实心填充圆。该语句被命名，以便可以生成图例。提供了一个图例标签，与PROC SGPLOT自动显示的图例标签匹配。结果显示在图1.68中。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_70_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_70_1.png)

## 1.9 椭圆

当数据服从双变量正态分布时，可以计算并显示总体均值的置信椭圆或新观测值的预测椭圆。区域椭圆是总体中预测新观测值的一个区域。它还近似包含指定百分比总体的一个区域。椭圆指示两个标准化变量之间的相关性。以下步骤生成带有95%预测椭圆的散点图：

```
proc template;
   define statgraph ellipse;
   begingraph;
      entrytitle 'Prediction Ellipse';
      layout overlay;
         scatterplot x=height y=weight;
         ellipse x=height y=weight / type=predicted
            legendlabel='95% Prediction Ellipse' name='ellipse';
         discretelegend 'ellipse' / location=inside
            halign=right valign=bottom;
      endlayout;
   endgraph;
end;
run;

proc sgrender data=sashelp.class template=ellipse;
run;

proc sgplot data=sashelp.class;
   title 'Prediction Ellipse';
   scatter x=height y=weight;
   ellipse x=height y=weight;
   keylegend / location=inside position=bottomright;
run;
```

在GTL中，SCATTERPLOT语句用于显示分类变量Y=Weight各水平的响应变量X=Height。ELLIPSE语句用于显示95%预测椭圆。ELLIPSE语句被命名，以便它可以出现在图例中，并提供了图例标签。DISCRETELEGEND语句将图例放在图内，水平位于右侧，垂直位于底部。

在PROC SGPLOT中，SCATTER语句用于显示分类变量Y=Weight各水平的响应变量X=Height。ELLIPSE语句用于显示95%预测椭圆。KEYLEGEND语句用于将图例放在图内的右下角。结果显示在图1.70和图1.71中。

两个图的区别在于，PROC SGPLOT默认将散点图和椭圆的信息都放在图例中。然而，图模板仅将椭圆信息放在图中。以下步骤生成的图与使用GTL生成的图完全相同：

```
proc sgplot data=sashelp.class;
 title 'Prediction Ellipse';
 scatter x=height y=weight;
 ellipse x=height y=weight / name='e';
 keylegend 'e' / location=inside position=bottomright;
 run;
```

由于KEYLEGEND语句中只指定了一个语句名称，因此图中仅出现椭圆的图例。此步骤的结果未显示。

前面的椭圆示例为ODS Graphics提供原始数据，ODS Graphics执行计算并生成结果。本节其余部分仅将PROC TEMPLATE和PROC SGRENDER与ELLIPSEPARM语句一起使用。ELLIPSEPARM语句要求您提供绘制每个椭圆所需的所有参数。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_72_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_72_1.png)

以下步骤使用ELLIPSEPARM语句生成一些椭圆，仅为了说明椭圆是如何定义的以及该语句如何工作：

```
data x;
   major = 0.5;
   minor = 0.25;
   input slope x y;
   l = slope;
datalines;
-1.00  -1  -1
-0.75  -1  0
-0.50  -1  1
-0.25   0  1
 0.00   1  1
 0.25   1  0
 0.50   1 -1
 0.75   0 -1
 1.00   0  0
;
proc template;
   define statgraph ellipse;
      begingraph;
         layout overlayequated / equatetype=square;
            scatterplot x=x y=y / markercharacter=l;
            ellipseparm semimajor=major semiminor=minor slope=slope
               xorigin=x yorigin=y;
         endlayout;
      endgraph;
   end;
run;
proc sgrender data=x template=ellipse;
run;
```




结果在图 1.72 中显示。椭圆由五个参数定义，且必须全部在 ELLIPSEPARM 语句中指定。值可以是常量，也可以是数据集中的变量。考虑图 1.72 中显示在图表左下角的椭圆。它以 X=–1 和 Y=–1 为中心。这些 X 和 Y 坐标是前两个参数。如果你要通过这个 (X, Y) 点向椭圆上离 X 和 Y 最远的两个点画一条线，这条线的斜率将是 –1。这条线长度的一半是半长轴参数值。连接椭圆上两个点且与半长轴线垂直的线长度的一半是半短轴参数值。当半长轴参数等于半短轴参数时，椭圆是圆，斜率无关紧要。以 (–1,–1) 坐标为中心的椭圆斜率为 –1，因为这是长轴的斜率。长轴长度为 2 × 0.5，短轴长度为 2 × 0.25。图 1.72 中椭圆的形状仅在斜率上有所不同。从左下角开始，顺时针绕一圈然后结束于中间，斜率范围从 –1 到 1。

用于制作此图的 LAYOUT 语句如下：

```
layout overlayequated / equatetype=square;
```

此布局旨在生成具有等轴的方形图表。但是，椭圆等图表元素可能导致轴被填充，从而变成矩形而非方形。尽管如此，一个轴上的一个厘米代表与另一个轴上的一个厘米相同的数据范围，且两个轴具有相同的刻度和数据范围。如果这些轴未被等轴，椭圆的几何形状将无法在图表中正确显示。这在图 1.73（由后续步骤创建）中最为明显，圆将显示为椭圆。SCATTERPLOT 语句使用 MARKERCHARACTER= 选项显示包含斜率的标签变量 L，而不是标记。ELLIPSEPARM 语句指定五个参数的输入数据集变量。

以下步骤创建一系列具有不同参数的椭圆：

```
data y;
   input slope major minor x y;
   l = put(major, 2.1) || ' , ' || put(minor, 2.1) || ' , ' || put(slope, 5.2);
   datalines;
-1.00 .4 .2 -1 -1
-0.75 .4 .3 -1 0
-0.50 .4 .4 -1 1
-0.25 .5 .3 0 1
 0.00 .5 .4 0 1
 0.25 .5 .3 0 1
 0.25 .5 .5 1 0
 0.50 .6 .2 1 -1
 0.75 .6 .4 0 -1
 1.00 .6 .6 0 0
;
```

```
proc sgrender data=y template=ellipse;
run;
```

每个椭圆内部的标签由半长轴参数、半短轴参数和斜率组成。结果在图 1.73 中显示。

下一节使用 ELLIPSEPARM 语句制作气泡图。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_74_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_74_1.png)

## 1.10 气泡图

气泡图是两个定量变量的散点图，其中符号为圆，每个圆的面积或直径传达第三个定量变量的值。³ GTL 和 SG 过程目前尚未提供制作气泡图的直接机制。但是，使用 ELLIPSEPARM 语句并稍作额外工作，您可以使用 PROC TEMPLATE、GTL 和 PROC SGRENDER 来制作气泡图。

在使用 GTL 制作气泡图之前，您必须了解 X 和 Y 变量的范围，并且必须为每个点计算圆的半径。这必须做两次，每个轴变量一次。每个点都有 X 坐标和 Y 坐标，并且 X 和 Y 变量有范围。在大多数情况下，这两个范围不同，X 和 Y 可以有不同的比例尺。因此，每个气泡都被绘制为椭圆，斜率为零，半长轴参数对应沿 X 轴的半径，半短轴参数对应沿 Y 轴的半径。

以下语句为后续步骤提供初始规范：

```
%let title = Weight by Height with Age Grouped by Sex;
%let data = sashelp.class;
%let xvar = height;
%let yvar = weight;
%let opts = group=sex;
%let bubblevar = age - 10;
%let function = sqrt;
%let scale = 0.01;
```

> ³一些专家建议使用面积比使用半径更合适。

本示例中的输入通过宏变量指定，以便您可以在顶部指定所有输入。%LET 语句之后，程序是通用的，对于典型的气泡图不需要修改。使用宏变量 Title 指定标题，Data 指定输入 SAS 数据集，xVar 指定 X 轴变量，yVar 指定 Y 轴变量，Opts 指定 ELLIPSEPARM 语句的选项。在此示例中，GROUP=Sex 选项在图中以不同方式显示男性和女性。使用 STATISTICAL 样式时，女性显示为红色，男性显示为蓝色。使用宏变量 BubbleVar 指定与气泡一起显示的第三个变量。您也可以指定表达式。在此示例中，年龄从 11 开始，因此表达式 age - 10 为最年轻的班级成员创建面积与 1 成比例的气泡。使用宏变量 Function 指定气泡变量的函数。当您希望气泡变量的值按面积显示时，使用平方根函数；当您希望气泡变量的值按半径显示时，将函数设置为空白或空值。最后一个参数是控制整体气泡大小的比例因子。使用较大的比例因子来制作更大的气泡。

以下步骤为每个轴计算最小值和最大值、范围、最小刻度、最大刻度和刻度增量：

```
proc means data=&data noprint;
output out=_minmax min(&xvar &yvar)=mx my max(&xvar &yvar)=mxx mxy;
run;
```

```
data _null_;
set _minmax;
range = max(mxx - mx, 1e-16);
inc = 10 ** ceil(log10(range) - 1.0);
if range / inc >= 7.5 then inc = inc * 2;
if range / inc <= 2.5 then inc = inc / 2;
if range / inc <= 2.5 then inc = inc / 2;
call symputx('_xmin', floor(mx / inc) * inc);
call symputx('_xmax', ceil(mxx / inc) * inc);
call symputx('_xinc', inc);
```

```
range = max(mxy - my, 1e-16);
inc = 10 ** ceil(log10(range) - 1.0);
if range / inc >= 7.5 then inc = inc * 2;
if range / inc <= 2.5 then inc = inc / 2;
if range / inc <= 2.5 then inc = inc / 2;
call symputx('_ymin', floor(my / inc) * inc);
call symputx('_ymax', ceil(mxy / inc) * inc);
call symputx('_yinc', inc);
```

这些步骤是必要的，因为除非您了解并控制图表的大小以及每个轴的数据范围，否则无法在图表中绘制圆。您可以通过显式设置每个轴的最小和最大刻度来实现这一点。PROC MEANS 计算 X 和 Y 轴变量的最小值（mx 和 my）和最大值（mxx 和 mxy），并将它们存储在 SAS 数据集中。DATA 步骤读取这些值并计算刻度。首先，计算 X 轴的范围。如果范围小于 1E-16，则将其设置为 1E-16，以避免在下一条语句中对零取对数。

下一条语句初始化 inc，即刻度增量。该语句创建一个是 10 的幂的增量（例如，1、10、100、.01、.1 等等）。如果刻度太多，则将增量乘以 2，从而得到是 10 的幂两倍的增量（例如，2、20、200、.2、.02 等等）。如果刻度太少，则将增量除以 2，从而得到是 10 的幂 0.5 倍的增量（例如，5、50、.50、.05、.005 等等）。如果刻度仍然太少，则再次将增量除以 2，从而得到是 10 的幂 0.25 倍的增量（例如，.25、25、2.5、.025、.0025 等等）。

最小刻度是小于或等于最小值的第一个增量倍数。最大刻度是大于或等于最大值的第一个增量倍数。这些值使用 CALL SYMPUTX 例程存储在宏变量中，并且该过程对 Y 轴重复。宏变量名称选择以两个下划线开头，以最大限度地减少这些名称与您的任何宏变量名称冲突的可能性。

以下步骤创建气泡图模板：

```
proc template;
   define statgraph bubbleplot;
      begingraph;
         entrytitle "title";
         layout overlay /
            xaxisopts=(linearopts=
               (viewmin=&_xmin viewmax=&_xmax
               tickvaluesequence=(start=&_xmin
               end=&_xmax increment=&_xinc))
            yaxisopts=(linearopts=
               (viewmin=&_ymin viewmax=&_ymax
               tickvaluesequence=(start=&_ymin
               end=&_ymax increment=&_yinc));
            scatterplot x=xvar y=yvar / datatransparency=1;
            ellipseparm semimajor=&_a1 semiminor=&_a2 slope=0
               xorigin=&xvar yorigin=&yvar /
               outlineattrs=(pattern=solid)
            endlayout;
      endgraph;
   end;
run;
```

LAYOUT OVERLAY 语句为每个轴指定最小和最大刻度以及刻度增量。Y 轴采用相同的方法，因此此处仅解释 X 轴选项。X 轴使用以下选项来控制轴：

```
xaxisopts=(linearopts=(viewmin=&_xmin viewmax=&_xmax tickvaluesequence=(start=&_xmin end=&_xmax increment=&_xinc)))
```

刻度信息在 XAXISOPTS=() 选项中的 LINEAROPTS=() 选项中指定。起始刻度、停止刻度和增量分别在 START=、END= 和 INCREMENT= 选项中指定。DATA 步骤中计算的宏变量提供这些值。但是，这些选项不足以控制每个轴沿线的数据范围。选项 VIEWMIN=&_xmin 和 VIEWMAX=&_xmax 指定 X 轴的外部范围。A


按增量指定从 start 到 end 的刻度规范，不能保证生成的轴以 start 开头或以 end 结尾，除非这些值也在 VIEWMIN= 和 VIEWMAX= 选项中指定。如果没有这些选项，当数据仅跨越刻度值的一个子集时，刻度可能会被丢弃。

ELLIPSEPARM 语句用于创建气泡图。但是，它必须叠加在非参数化图上。因此，使用具有完全透明度（DATATRANSPARENCY=1）的 SCATTERPLOT 语句将气泡图叠加在不可见的散点图上。或者，您可以使用 SCATTERPLOT 语句在每个气泡的中心放置标识信息。在 ELLIPSEPARM 语句中，XORIGIN= 和 YORIGIN= 选项用于指定每个圆的中心坐标。两个散点图变量（在此示例中为 Weight 和 Height）通过宏变量指定。斜率与圆无关，因此指定斜率为零。SEMIMAJOR= 和 SEMIMINOR= 选项指定形成圆所需的椭圆的两个参数。它们在下一步中计算，并作为变量添加到输入 SAS 数据集中。

椭圆的五个必需参数在斜杠之前的 ELLIPSEPARM 语句中指定。椭圆的参数从第 54 页开始详细说明。斜杠之后，任何其他选项都使用 &Opts 宏变量指定。此外，选项 OutlineAttrs= (pattern=solid) 用于绘制实心圆。当存在多个组时，将使用 GraphData 样式元素中的线型，这些线型为除第一个圆外的所有圆指定各种虚线模式。

以下步骤计算半长轴和半短轴参数并创建图表：

```
data _minmax;
  set &data;
  __a1 = &yscale * (&__xmax - &__xmin) * &function(max(&bubblevar, 1e-16)) *
         (480 / 640);
  __a2 = &yscale * (&__ymax - &__ymin) * &function(max(&bubblevar, 1e-16));
run;

proc sgrender data=_minmax template=bubbleplot;
run;
```

结果显示在图 1.73 中。此图在 Y 轴上显示定量变量 Weight，在 X 轴上显示定量变量 Height，在气泡大小中显示定量变量 Age，并通过气泡颜色差异显示定性变量 Sex。

半长轴和半短轴参数针对输入数据集中的每个点计算，并存储在变量 __a1 和 __a2 中。变量名选择以两个下划线开头，以最大限度地减少这些名称与您的任何变量名冲突的可能性。首先考虑变量 __a2。它首先取气泡变量表达式和 1E-16 的最大值，以确保无效数据不会传递给平方根函数。宏变量 Function 的值为 SQRT。由于面积是半径平方乘以 π，并且我们希望气泡面积与气泡变量相关，因此取气泡变量表达式的平方根。然后乘以 Y 轴上的值的范围。此乘积再乘以一个缩放因子（在此示例中为 0.01）以微调气泡大小。您可以修改此缩放因子以均匀拉伸或收缩气泡。X 轴的计算与 Y 轴相同，只是多了一次乘法。默认情况下，图表设计为高 480 像素、宽 640 像素的大小。X 轴计算按 480/640 = 3/4 的比例进行调整，以考虑轴长度的差异。此调整基于 480×640 的外部框大小，而不是未知的图表大小，因此是近似值，特别是对于较小的图表，可能需要进行调整。PROC SGRENDER 使用自定义模板和包含原始数据和椭圆参数的新数据集来生成图表。

以下参数与前面的参数仅在宏变量 Function 的值中删除了平方根函数这一点有所不同：

```
%let title = Weight by Height with Age Grouped by Sex;
%let data = sashelp.class;
%let xvar = height;
%let yvar = weight;
%let opts = group=sex;
%let bubblevar = age - 10;
%let function = ;
%let scale = 0.01;
```

使用此组规范和与之前相同的代码，结果显示在图 1.75 中。由于未使用平方根变换，图 1.75 中的圆比图 1.74 中的圆更大，并且增长速度更快。

本示例中的模板也可以改为如下编写：

```
proc template;
   define statgraph bubbleplot;
      nmvar _xmin _xmax _xinc _ymin _ymax _yinc;
      mvar title xvar yvar;
      begingraph;
         entrytitle title;
         layout overlay /
            xaxisopts=(linearopts=(
               viewmin=_xmin viewmax=_xmax
               tickvaluesequence=(start=_xmin
               end=_xmax increment=_xinc)))
            yaxisopts=(linearopts=(
               viewmin=_ymin viewmax=_ymax
               tickvaluesequence=(start=_ymin
               end=_ymax increment=_yinc)));
         scatterplot x=xvar y=yvar / datatransparency=1;
         ellipseparm semimajor=_a1 semiminor=_a2 slope=0
            xorigin=xvar yorigin=yvar /
            outlineattrs=(pattern=solid)
            opts;
         endlayout;
      endgraph;
   end;
run;
```

此版本使用 NMVAR 语句命名值为数值的宏变量，并使用 MVAR 语句命名值为字符的宏变量。宏变量名称中的 & 已被删除，其值在 PROC SGRENDER 运行时检索，而不是在 PROC TEMPLATE 编译模板之前检索。但是，请注意，由于 Opts 宏变量可能包含一个或多个选项名称及其值，因此此方法在此无法完全实现。MVAR、NMVAR 和 DYNAMIC 变量不能以这种方式使用；因此，必须将 & 与 Opts 一起使用，并且必须为每个新气泡图重新编译模板。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_80_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_80_1.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_80_2.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_80_3.png)

## 1.11 折线图

折线图显示按有序分类变量的每个级别计算的定量变量的汇总统计信息。图中的点通过线段连接。以下步骤生成带有 95% 置信限的垂直折线图：

```
proc means data=sashelp.class noprint nway;
   var height;
   class age;
   output out=class mean=height lclm=lower uclm=upper;
   label height = 'Height (Mean)';
run;
```

```
proc template;
define statgraph vline;
begingraph;
    entrytitle 'Average Height By Age';
    layout overlay / xaxisopts=(type=discrete);
        seriesplot x=age y=height /
            legendlabel='Height (Mean), 95% Confidence Limits' name='vline';
        scatterplot x=age y=height / markerattrs=(size=0)
        errorupper=upper errorlower=lower;
        discreteattrlegend 'vline';
    endlayout;
endgraph;
end;
run;
```

```
proc sgrender data=class template=vline;
run;
```

```
proc sgplot data=sashelp.class;
    title 'Average Height By Age';
    vline age / response=height stat=mean limits=both;
run;
```

在 PROC SGPLOT 中，VLINE 语句用于为斜杠之前指定的变量 Age 的各个级别创建 RESPONSE=Height 变量的垂直折线图。每个年龄均显示平均身高，并附有两个方向的置信限。结果显示在图 1.77 中。

GTL 没有垂直折线图语句。但是，在使用 PROC MEANS 处理数据后，SCATTERPLOT 和 SERIESPLOT 语句具备所有所需的选项。PROC MEANS 用于创建输出数据集，该数据集包含每个年龄组的平均身高和另外两个变量。变量 Lower 包含置信区间的下限，变量 Upper 包含置信区间的上限。此外，为平均身高提供了一个标签，该标签与 PROC SGPLOT 自动生成的标签相同。LAYOUT OVERLAY 语句选项 XAXISOPTS=(TYPE=DISCRETE) 指定 X 轴为离散轴（而默认轴为线性轴）。SCATTERPLOT 语句用于显示 Y=Age 分类变量各个级别的 X=Height 响应变量。但是，由于 MARKERATTRS=(SIZE=0) 的规范，点本身不显示。误差棒在 YERRORLOWER=lower 变量的值到 YERRORUPPER=Upper 变量的值范围内绘制。均值显示为系列图。由于该年龄组只有一个观测值，因此平均年龄 16 不显示条形。SERIESPLOT 语句已命名，以便可以生成图例。提供了一个与 PROC SGPLOT 自动显示的图例标签匹配的图例标签。结果显示在图 1.76 中。





以下步骤生成带有95%置信限的水平线图：

```
proc means data=sashelp.class noprint nway;
  var height;
  class age;
  output out=class mean=height lclm=lower uclm=upper;
  label height = 'Height (Mean)';
run;
```

```
proc template;
  define statgraph hline;
    begingraph;
      entrytitle 'Average Height By Age';
      layout overlay / yaxisopts=(type=discrete reverse=true);
        seriesplot x=height y=age /
          legendlabel='Height (Mean), 95% Confidence Limits'
          name='hline';
        scatterplot x=height y=age / markerattrs=(size=0)
          xerrlower=lower xerrupper=upper;
        discretelegend 'hline';
      endlayout;
    endgraph;
  end;
run;
```

```
proc sgrender data=class template=hline;
run;
```

```
proc sgplot data=sashelp.class;
  title 'Average Height By Age';
  hline age / response=height stat=mean limits=both;
run;
```

生成水平线图的步骤与生成垂直线图的步骤是显而易见的变体。结果显示在图1.78和图1.79中。

### 图 1.80 带自定义模板的针形图

![](img/73fc1b1d55e23d32ddfff31af7aa2858_83_0.png)

### 图 1.81 带 PROC SGPLOT 的针形图

![](img/73fc1b1d55e23d32ddfff31af7aa2858_83_1.png)

## 1.12 针形图

针形图是一种散点图，其中每个点显示为连接水平轴和点坐标的线。以下步骤生成针形图：

```
proc template;
   define statgraph needle;
  begingraph;
     entrytitle 'Stock Trends';
     layout overlay;
        needleplot x=date y=close;
     endlayout;
  endgraph;
end;
run;
```

```
proc sgrender data=sashelp.stocks template=needle;
run;
```

```
proc sgplot data=sashelp.stocks;
   title 'Stock Trends';
   needle x=date y=close;
run;
```

在GTL中，NEEDLEPLOT语句为X轴上的X=Date变量和Y轴上的Y=Close变量生成针形图。在PROC SGPLOT中，NEEDLE语句使用相同的选项生成针形图。结果显示在图1.80和图1.81中。对于较稀疏的数据集，清晰的线条可见。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_84_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_84_1.png)

## 1.13 阶梯图

系列图是两个定量变量的图形显示，其中点由水平线和垂直线的组合连接。点在线上以最佳方式显示。该功能类似于一组楼梯，具有水平踏步和垂直踢面，但没有对角线。您可以选择垂直线段从一个点上升到另一个点，或在两点之间的中间上升。以下步骤生成阶梯图：

```
proc means data=sashelp.class noprint nway;
   var weight;
   class height;
   output out=class mean=weight lclm=lower uclm=upper;
   label weight = 'Mean Weight';
run;

proc template;
   define statgraph step;
      begingraph;
         entrytitle 'Average Weight by Height';
         layout overlay;
            stepplot x=height y=weight / display=(markers)
               markerattrs=(size=3px) ;
         endlayout;
      endgraph;
   end;
run;

proc sgrender data=class template=step;
run;
```

```
proc sgplot data=class;
   title 'Average Weight by Height';
   step x=height y=weight;
run;
```

在GTL中，STEPPLOT语句连接X轴上的X=Height变量和Y轴上的Y=Weight变量的数据点。结果显示在图1.82中。在PROC SGPLOT中，STEP语句使用相同的选项连接数据点。结果显示在图1.83中。

这些图表不同，因为在GTL中指定了选项DISPLAY=(MARKERS) MARKERATTRS=(SIZE=3PX)。这些选项使用3像素符号在均值处显示标记。STATISTICAL样式中的默认标记是5像素圆圈。以下步骤使用PROC SGPLOT创建与PROC SGRENDER创建的相同图表。

```
proc sgplot data=class;
   title 'Average Weight by Weight';
   step x=height y=weight / markers markerattrs=(size=3px);
run;
```

此步骤的结果未显示，但它们与图1.82匹配。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_86_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_86_1.png)

## 1.14 矢量图

矢量图是两个定量变量的图形显示，其中每个点由从原点发出并终止于该点的矢量或线表示。参考线是贯穿图表宽度的水平或垂直线。以下步骤生成带有来自某些对应分析结果的参考线的矢量图：

```
data corresp;
   input Type $ Name $ 5-25 Dim1 Dim2;
   label dim1 = 'Dimension 1' dim2 = 'Dimension 2';
   datalines;
OBS   Married        -0.02783    0.01339
OBS   Married with Kids  0.19912   0.00639
OBS   Single         -0.17160    0.00762
OBS   Single with Kids -0.01440  -0.19470
VAR   American        0.18472   -0.01660
VAR   European        0.00129    0.10734
VAR   Japanese       -0.14278   -0.01630
;
proc template;
   define statgraph vector;
      begingraph;
         entrytitle 'Automobile Owners and Auto Attributes';
         layout overlayequated / equatetype=fit;
            referenceline x=0;
            referenceline y=0;
            vectorplot y=dim2 x=dim1 xorigin=0 yorigin=0 /
               datalabel=name group=type lineattrs=(pattern=solid);
         endlayout;
      endgraph;
   end;
run;
```

```
proc sgrender data=corresp template=vector;
run;
```

```
proc sgplot data=corresp noautolegend;
 title 'Automobile Owners and Auto Attributes';
 refline 0 / axis=x;
 refline 0 / axis=y;
 vector x=dim1 y=dim2 / datalabel=name group=type lineattrs=(pattern=solid) ;
 run;
```

GTL REFERENCELINE语句选项和PROC SGPLOT REFLINE语句在X轴和Y轴上的0处生成参考线。参考线语句在矢量图语句之前指定，以便先绘制参考线，再绘制矢量。这样，如果有任何冲突，参考线位于背景中，并被矢量图中的信息覆盖。

在GTL中，VECTORPLOT语句生成矢量，从原点（XORIGIN=0 YORIGIN=0）发出，并结束于X轴上X=Dim1变量和Y轴上Y=Dim2变量指定的坐标。矢量由DATALABEL=Name变量的值标记。有两组观测值由GROUP=Type变量区分。LINEATTRS=(PATTERN=SOLID)选项生成实线矢量。默认情况下，使用STATISTICAL样式，矢量使用组线样式，红色矢量为虚线。LAYOUT语句如下：

```
layout overlayequated / equatetype=fit;
```

此布局生成具有等比轴的图表，其中一个轴上的一厘米代表与另一轴上一厘米相同的数据范围。轴的长度被拉伸以适应外部框。结果显示在图1.84中。

在PROC SGPLOT中，VECTOR语句生成矢量，从原点发出，并结束于X轴上X=Dim1变量和Y轴上Y=Dim2变量指定的坐标。矢量由DATALABEL=Name变量的值标记。有两组观测值由GROUP=Type变量区分。LINEATTRS=(PATTERN=SOLID)选项生成实线矢量。默认情况下，使用STATISTICAL样式，矢量使用组线样式，红色矢量为虚线。结果显示在图1.85中。

这两个图表相似但略有不同。差异是由于图1.84中的等比轴与图1.85中的标准非等比轴造成的。PROC SGPLOT不支持等比轴。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_88_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_88_1.png)

## 1.15 轮廓图

轮廓图显示三个定量变量。X和Y轴变量形成规则的矩形网格，Z变量的值以随Z范围变化的色调显示。轮廓图可用于显示概率密度函数、曲面和地形。以下步骤创建曲面z = xy(x² − y²)/(α² + y²)（当x=0且y=0时z=0）和双变量正态密度函数的轮廓图：

```
proc template;
   define statgraph contour;
      mvar title;
      begingraph;
         entrytitle title;
         layout overlayequated / equatetype=square
            xaxisopts=(offsetmin=0 offsetmax=0)
            yaxisopts=(offsetmin=0 offsetmax=0) ;
         contourplotparm x=x y=y z=z;
         endlayout;
      endgraph;
   end;
run;
```





```sas
data swirl;
do x = -5 to 5 by 0.1;
   do y = -5 to 5 by 0.1;
      z = x * x + y * y;
      if z > 1e-16 then z = x * y * (x * x - y * y) / z;
      output;
   end;
end;
run;
```

```sas
data normal;
do x = -2 to 2 by 0.1;
   do y = -2 to 2 by 0.1;
      z = 0.164 * exp(-0.5 * ((x + y * 0.25) * x + (x * 0.25 + y) * y));
      output;
   end;
end;
run;
```

```sas
%let title = Contour Plot of the Swirl Data;
proc sgrender data=swirl template=contour;
run;
```

```sas
%let title = Contour Plot of a Bivariate Normal Density;
proc sgrender data=normal template=contour;
run;
```

结果显示在图 1.86 和图 1.87 中。这两个图均由 GTL 和 PROC SGRENDER 创建。虽然 PROC SGPLOT 和其他 SG 过程可以创建丰富多样的图形，但它们无法创建使用 GTL 可以创建的每一种图形。特别是，SG 过程无法创建等高线图。此外，PROC SGPLOT 无法用于创建等比坐标轴，即一个坐标轴上的一厘米表示的数据范围与另一个坐标轴上的一厘米表示的数据范围相同。

此模板包含带有选项 EQUATETYPE=SQUARE 的 LAYOUT OVERLAYEQUATED 语句。这将创建一个正方形的等比图。默认情况下，使用 LAYOUT OVERLAYEQUATED 语句时，坐标轴是等比的，但图形是矩形的。选项 xaxisopts=(offsetmin=0 offsetmax=0) yaxisopts=(offsetmin=0 offsetmax=0) 用于确保等高线边缘与坐标轴之间没有额外的空白。默认情况下，边缘可能会出现小偏移或空白。CONTOURPLOTPARM 语句指定 X 轴变量 X 和 Y 轴变量 Y，以及密度变量 Z。MVAR 语句用于在运行 PROC SGRENDER 时（而不是在运行 PROC TEMPLATE 时）设置标题。

### 图 1.88 涡旋数据的等高线

![](img/73fc1b1d55e23d32ddfff31af7aa2858_90_0.png)

### 图 1.89 二元正态密度的等高线

![](img/73fc1b1d55e23d32ddfff31af7aa2858_90_1.png)

### 1.15.1 连续图例

本示例是前一个示例的延续。以下步骤使用自定义样式创建带有连续图例的等高线图：

```sas
proc template;
   define style mystyle;
      parent = Styles.statistical;
      class ThreeColorRamp /
         endcolor = CX6666FF
         neutralcolor = CXFFFFFF
         startcolor = CXFF6666
      end;
   end;
end;

define statgraph contour;
   mvar title;
   begingraph;
      entrytitle title;
      layout overlayequated / equatetype=square
         xaxisopts=(offsetmin=0 offsetmax=0)
         yaxisopts=(offsetmin=0 offsetmax=0);
      contourplotparm x=x y=y z=z / name='cont' ;
      continuouslegend 'cont';
   endlayout;
endgraph;
end;

run;

ods listing style=mystyle;
```

```sas
%let title = Contour Plot of the Swirl Data;
proc sgrender data=swirl template=contour;
run;
```

```sas
%let title = Contour Plot of a Bivariate Normal Density;
proc sgrender data=normal template=contour;
run;
```

```sas
ods listing;
```

结果显示在图 1.88 和图 1.89 中。连续图例由 CONTINUOUSLEGEND 语句创建，名称为 'cont'，该名称也在 CONTOURPLOTPARM 语句的 NAME= 选项中指定。连续图例默认垂直显示在图形的右侧。它显示变量值与一系列颜色之间的映射，在此示例中为从红色到品红再到蓝色。您也可以将连续图例与散点图和其他类型的图形一起使用。例如，您可以在 Y 轴和 X 轴上创建两个变量 y 和 x 的散点图，并使用颜色来显示第三个变量 z。

图 1.88 和图 1.89 中的颜色与图 1.90 和图 1.91 中的颜色不同，这是因为重新定义了 ThreeColorRamp 样式元素，该元素默认控制等高线图的颜色。使用语句 define style mystyle 创建了一个新的 ODS 样式 MYSTYLE。由于选项 PARENT=STYLES.STATISTICAL，该样式从 STATISTICAL 样式继承其属性。CLASS 语句提供新的颜色渐变定义和新颜色。颜色以 CXrrggbb 形式的值指定，其中最后六个字符指定十六进制刻度 00 到 FF（或十进制 0 到 255）上的 RGB（红色、绿色、蓝色）值。起始色、中性色和结束色分别设置为 CXFF6666（红色，但比纯红色 CXFF0000 更接近白色）、CXFFBBFF（品红色，但比纯品红色 CXFF00FF 更接近白色）、CX6666FF（蓝色，但比纯蓝色 CX0000FF 更接近白色）。请注意，此处使用的品红色色调比此处使用的红色或蓝色色调含有更多的白色。新样式在带有 STYLE= 选项的 ODS LISTING 语句中指定。最后，不带 STYLE= 选项的 ODS LISTING 语句恢复默认样式。

这是更改样式的典型方法。您创建一个从现有样式继承并仅更改一项或几项内容的新样式。CONTOURPLOTPARM 语句中 COLORMODEL= 选项的默认值为 COLORMODEL=ThreeColorRamp，由此您知道要更改哪个样式元素。您可以通过提交以下步骤来了解如何更改它：

```sas
proc template;
   source styles.default;
   source styles.statistical;
run;
```

从下往上搜索结果中 ThreeColorRamp 的定义，并将其复制并替换为您想要的定义。如果您不知道样式的继承结构，只需使用一个 SOURCE 语句，查找父样式（如果有），并重复该过程，直到找到最终父样式。用于统计图形的大多数样式都从 DEFAULT 样式继承。某些元素是间接定义的。例如，结束色的定义为：endcolor = GraphColors('gramp3cend')。随后的搜索显示 'gramp3cend' = cx667FA2，这是一种蓝色色调。

### 图 1.90 二元正态密度的等高线

![](img/73fc1b1d55e23d32ddfff31af7aa2858_92_0.png)

### 图 1.91 二元正态密度和样本

![](img/73fc1b1d55e23d32ddfff31af7aa2858_92_1.png)

### 1.15.2 等高线图和散点图叠加

本示例是前一个示例的延续，并说明了模板编写的几个重要要点。在第一部分中，SCATTERPLOT 语句被添加到 CONTOURPLOTPARM 语句之前。您将看到，这种特定的规范叠加了散点图和等高线图，但方式并不理想。以下步骤创建图 1.90：

```sas
proc template;
   define statgraph contourplotparm;
      mvar title;
      begingraph;
         entrytitle title;
         layout overlayequated / equatetype=square
            xaxisopts=(offsetmin=0 offsetmax=0)
            yaxisopts=(offsetmin=0 offsetmax=0) ;
            scatterplot x=a y=b / markerattrs=(size=1px) ;
            contourplotparm x=x y=y z=z;
         endlayout;
      endgraph;
   end;
run;

data normal;
   do x = -4 to 4 by 0.1;
      do y = -4 to 4 by 0.1;
         z = 0.164 * exp(-0.5 * ( (x + y * 0.25) * x + (x * 0.25 + y) * y)) ;
         output;
      end;
   end;
run;
```

```sas
data sample(drop=i);
do i = 1 to 10000;
  a = normal (104) ;
  b = -0.25 * a + sqrt(1 - 0.25 ** 2) * normal (104) ;
  output;
end;
run;
```

```sas
data normal;
merge normal sample;
run;
```

```sas
proc sgrender data=normal template=contourplotparm;
run;
```

在此示例中，有四个变量被绘制，即 X 和 Y（与前一个示例相同），以及 A 和 B，它们包含来自二元正态分布的随机样本。图 1.90 显示的图在坐标轴上具有 'a' 和 'b'（散点图变量名），并且等高线与坐标轴之间有空白。但是，散点图本身未显示。尽管此示例中使用的 GTL 语法完全有效，但由于本节其余部分讨论的几个原因，它并未生成最理想的图形。同时显示散点图和等高线图的图形显示在图 1.91 中，并由以下步骤生成：

```sas
proc template;
  define statgraph contourplotparm;
    mvar title;
    begingraph;
      entrytitle title;
      layout overlayequated / equatetype=square
        commonaxisopts=(viewmin=-4 viewmax=4)
        xaxisopts=(offsetmin=0 offsetmax=0)
        yaxisopts=(offsetmin=0 offsetmax=0);
        contourplotparm x=x y=y z=z / contourtype=gradient;
        scatterplot x=a y=b / markerattrs=(size=1px);
        contourplotparm x=x y=y z=z / contourtype=labelledline;
      endlayout;
    endgraph;
  end;
run;
```

```sas
data normal;
do x = -4 to 4 by 0.1;
do y = -4 to 4 by 0.1;
z = 0.164 * exp(-0.5 * ((x + y * 0.25) * x + (x * 0.25 + y) * y)) ;
output;
end;
end;
run;
```

```sas
data sample(drop=i);
do i = 1 to 10000;
a = normal (104) ;
b = -0.25 * a + sqrt(1 - 0.25 ** 2) * normal (104) ;
output;
end;
run;
```



```
data normal;
merge normal sample;
run;
proc sgrender data=normal template=contourplotparm;
run;
```

图 1.90 中的图形是通过先创建散点图（因为 SCATTERPLOT 语句排在第一位），然后在散点图上创建轮廓图来生成的。语句按其在模板中指定的顺序执行。图 1.90 中创建了散点图，但它会被轮廓图完全覆盖。在图 1.91 中，先写入轮廓图，因此散点图可见，然后轮廓线在轮廓图和散点图之上绘制。在图 1.90 中，SCATTERPLOT 语句是主图语句，因为它在布局中首先指定。默认轴特征（轴类型、轴标签等）由主图设置。当语句顺序颠倒以创建图 1.91 时，CONTOURPLOTPARM 语句成为主图，轴标签为 'x' 和 'y'，而不是 'a' 和 'b'。或者，可以通过在斜杠后指定选项 PRIMARY=TRUE 将任何图语句指定为主图。

图 1.90 使用选项 xAxisOpts=(OffsetMin=0 OffsetMax=0) yAxisOpts=(OffsetMin=0 OffsetMax=0) 生成，以消除数据值与轴之间的空白。在图 1.91 中，还指定了选项 CommonAxisOpts=(ViewMin=-4 ViewMax=4)。在图 1.90 中，两轴最大值 4 附近的轴与轮廓图之间有一些额外的空白。图 1.91 中不会发生这种情况。差异的原因是随机样本包含略超出 -4 到 4 范围的值，而该范围用于总体分布。为图 1.91 指定的选项 CommonAxisOpts=(ViewMin=-4 ViewMax=4) 确保不显示这些值且不添加额外空白。当存在压缩其他点显示的异常值时，这些选项也很有用。

选项 MarkerAttrs=(Size=1px) 用于创建 1 像素标记。散点图包含 10,000 个点，较大的标记（例如默认的 7 像素标记）太大，无法适当显示样本和总体。

数据集 Normal 包含 5 个变量。变量 X、Y 和 Z 包含 6561 个非缺失值，而变量 A 和 B 包含 10,000 个非缺失值。因此，变量 X、Y 和 Z 包含一块 3439 个缺失值。这不是问题，当不同图形叠加时，某些变量包含大块缺失值并不罕见。

当图形显示包含多个组件时，输入数据集有两种基本结构。图 1.20、图 1.21、图 1.66、图 1.67 等图形使用 GROUP= 变量在同一图中显示多组观测值。不同组的数据堆叠在相同的变量中，模板中使用单个绘图语句。相比之下，在本示例中，生成不同的图形类型，使用多个绘图语句，并使用输入数据集中的单独变量来制作每个图。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_95_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_95_1.png)

## 1.16 块图

块图通过提供一组颜色来突出和区分所绘制变量的间隔，从而直观地增强叠加图。以下步骤在块图上创建拟合图：

```
data ENSO;
 input Pressure @@;
 Month = _N_;
 Year = ceil(month / 12);
 ElNino = ceil(month / 42);
 format Pressure 4.1;
 format Month 3.0;
 datalines;
 12.9 11.3 10.6 11.2 10.9 7.5 7.7 11.7
 12.9 14.3 10.9 13.7 17.1 14.0 15.3 8.5
 5.7 5.5 7.6 8.6 7.3 7.6 12.7 11.0
 12.7 12.9 13.0 10.9 10.4 10.2 8.0 10.9
 ... more lines ... 
 ;
```

```
proc template;
   define statgraph block;
      begingraph;
         entrytitle 'Annual Cycle of Pressure Differences';
         layout overlay;
            blockplot x=month block=year / valuealign=bottom
               datatransparency=0.75 display=(fill values);
            scatterplot y=pressure x=month;
            pbsplineplot y=pressure x=month;
         endlayout;
      endgraph;
   end;
run;
```

```
proc sgrender data=enso template=block;
run;
```

结果在图 1.92 中显示。ENSO 数据集包含一个名为 Year 的变量，其值为 1 到 14 范围内的整数。块图使用与附近其他颜色可区分的颜色显示每年（尽管颜色最终可能会重复）。X 轴变量是 month，与散点图和惩罚 B 样条图中的相同。由于 DISPLAY= 选项指定了 VALUES，因此显示 Year 变量的值。由于指定了选项 VALUEALIGN=BOTTOM，因此它们显示在图表底部。默认情况下，标准显示为无标签的未描边填充带。值显示的位置由选项 VALUEHALIGN=LEFT | CENTER | RIGHT | START 和 VALUEALIGN=TOP | CENTER | BOTTOM 控制。

以下步骤在 42 个月厄尔尼诺循环的块图上创建拟合图，该图在图 1.93 中显示：

```
proc template;
   define statgraph block2;
      begingraph;
         entrytitle 'El Ni (*ESC*){unicode "00F1"x}o '
            'Cycle of Pressure Differences';
         layout overlay / axisopts=(offsetmin=0 offsetmax=0);
            blockplot x=month block=elnino /
               datatransparency=0.75 display=(fill outline);
            scatterplot y=pressure x=month;
            pbsplineplot y=pressure x=month;
         endlayout;
      endgraph;
   end;
run;
```

```
proc sgrender data=enso template=block2;
run;
```

在图 1.92 中，由于选项 DISPLAY=(FILL VALUES)，每年都会显示带有填充区域的值。X 轴两端的框比其他框稍大。在图 1.93 中，不显示值，并且由于选项 DISPLAY=(FILL OUTLINE)，每个循环都显示带描边的填充区域。由于规范 xaxisopts=(offsetmin=0 offsetmax=0)，所有框宽度相同。这里存在权衡。在图 1.92 中，框并不都统一，但两侧有标记的空间，标记居中于每年的开始和结束，因此会超出年份。在图 1.93 中，框是统一的，但极端标记被裁剪。在两个图中，都指定了选项 DATATRANSPARENCY=0.75，因此框的透明度为默认值的 75%。这会产生较浅的框和更微妙的效果。在图 1.93 中，unicode 规范 (*ESC*){unicode "00F1"x} 在标题中的 "El Niño" 里创建字母 "n"。引号字符串后跟 "/x" 表示该值被解释为十六进制常量。Unicode 联盟 (http://unicode.org/) 在 http://www.unicode.org/charts/charindex.html 提供字符代码页面。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_98_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_98_1.png)

## 1.17 三维曲面图

三维曲面图是将三维曲面（如双变量概率密度函数或其他数学曲面）投影到平面上。曲面的形状可以使用线条、颜色和阴影，或两者兼用来显示。以下步骤创建双变量正态密度函数的曲面图，并在图 1.94 中显示结果：

```
data normal;
   do x = -2 to 2 by 0.1;
      do y = -2 to 2 by 0.1;
         z = 0.164 * exp(-0.5 * ((x + y * 0.25) * x + (x * 0.25 + y) * y));
         output;
      end;
   end;
run;

proc template;
   define statgraph surfaceplotparm1;
      begingraph;
         entrytitle "Surface Plot of Normal Density Function";
         layout overlay3d;
            surfaceplotparm x=x y=y z=z;
         endlayout;
      endgraph;
   end;
run;
```





proc sgrender data=normal template=surfaceplotparm1;
run;

LAYOUT OVERLAY3D 语句用于创建三维图（例如三维曲面图）。SURFACEPLOTPARM 语句根据 X=、Y= 和 Z= 选项中指定的 X 轴、Y 轴和 Z 轴变量创建曲面。默认情况下，会绘制完整的立方体框架，并以全色和网格线显示曲面。这对应于默认选项 SURFACETYPE=FILLGRID。其他选项包括仅用于填充的 SURFACETYPE=FILL 和仅用于线框网格的 SURFACETYPE=WIREFRAME。

The following steps create a surface plot and display the results in Figure 1.95:

```
proc template;
   define statgraph surfaceplotparm2;
      begingraph;
         entrytitle "Surface Plot of Normal Density Function";
         layout overlay3d / cube=false;
            surfaceplotparm x=x y=y z=z / surfacetype=wireframe
               fillattrs=(color=black);
         endlayout;
      endgraph;
   end;
run;
```

```
proc sgrender data=normal template=surfaceplotparm2;
run;
```

LAYOUT OVERLAY3D 语句上的 CUBE=FALSE 选项禁止显示完整的立方体框架。SURFACETYPE=WIREFRAME 选项禁止填充，FILLATTRS=(COLOR=BLACK) 选项将线框网格的颜色设置为黑色。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_100_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_100_1.png)

## 1.18 三维直方图

三维直方图以实心条形显示交叉表、百分比、密度等表格数据。每个条形表示两个定量变量的不重叠区间。生成的三维表示被投影到平面上进行显示。以下步骤创建双变量正态密度函数的三维直方图，并在图 1.96 中显示结果：

```
data normal;
   do x = -4 to 4 by 0.5;
      do y = -4 to 4 by 0.5;
         z = 0.164 * 0.5 * exp(-0.5 * ((x + y * 0.25) * x + (x * 0.25 + y) * y));
         output;
      end;
   end;
run;

proc template;
   define statgraph bhistogram1;
      begingraph;
         entrytitle "Bivariate Normal Density";
         layout overlay3d / cube=false;
            bhistogram3dparm x=x y=y z=z;
         endlayout;
      endgraph;
   end;
run;

proc sgrender data=normal template=bhistogram1;
run;
```

LAYOUT OVERLAY3D 语句用于创建三维图。LAYOUT OVERLAY3D 语句上的 CUBE=FALSE 选项禁止显示完整的立方体框架。BIHISTOGRAM3DPARM 语句根据 X=、Y= 和 Z= 选项中指定的 X 轴、Y 轴和 Z 轴变量创建三维直方图。名称中包含“PARM”的语句不会执行汇总数据的计算。它们陈述的是已汇总并适合显示的结果。在此示例中，数据集提供了 X 和 Y 值的完整网格，两个方向的网格增量均为 0.5。下一个示例展示了如何处理尚未采用此形式的数据。

The following steps create a three-dimensional histogram of a random sample of observations from a bivariate normal distribution and display the results in Figure 1.97:

```
data sample(drop=i);
   do i = 1 to 100000;
      x = normal(104);
      y = -0.25 * x + sqrt(1 - 0.25 ** 2) * normal(104);
      output;
   end;
run;
```

```
data sample2;
   set sample;
   x = round(x, 0.5);
   y = round(y, 0.5);
run;
```

```
proc summary data=sample2 nway completetypes;
   class x y;
   var y;
   output out=sample3(keep=x y z) n=z;
run;
```

```
proc template;
   define statgraph bihistogram2;
      begingraph;
         entrytitle "Bivariate Normal Density";
         layout overlay3d / cube=false zaxisopts=(griddisplay=on) ;
            bihisto3dparm x=x y=y z=z / display=all;
         endlayout;
      endgraph;
   end;
run;
```

```
proc sgrender data=sample3 template=bihistogram2;
run;
```

第一个 DATA 步骤创建随机观测值样本。第二个 DATA 步骤将它们四舍五入到 0.5 的最近倍数。PROC SUMMARY 步骤统计每对四舍五入后的 X 和 Y 值出现的次数。NWAY 选项仅输出 n 方（在此例中为双向）频数。COMPLETETYPES 选项创建分类变量的所有可能组合，即使该组合未出现在输入数据集中。此选项是必需的，因为 BIHISTOGRAM3DPARM 选项要求完整网格。每对 X 和 Y 值的观测数存储在 N= 选项中指定的变量 Z 中。

在 GTL 中，LAYOUT OVERLAY3D 语句中的 zAxisOpts=(GridDisplay=On) 选项沿垂直轴或 Z 轴显示网格线。BIHISTOGRAM3DPARM 语句中的 DISPLAY=ALL 选项显示带边框和填充的箱。默认情况下，生成无边框的填充箱（如图 1.96 所示）。

## 1.19 参考文献

Cleveland, W. S., Devlin, S. J., and Grosse, E. (1988), “局部拟合回归,” 计量经济学杂志, 37, 87–114.

Eilers, P. H. C. and Marx, B. D. (1996), “基于 B 样条和惩罚的灵活平滑,” 统计科学, 11, 89–121, 附有讨论.

Kuhfeld, W. F. (2009), “在 SAS 9.2 中修改 ODS 统计图形模板,” http://support.sas.com/rnd/app/papers/modtmplt.pdf.

National Institute of Standards and Technology (1998), “统计参考数据集,” http://www.nist.gov/srd/index.htm, 最后访问日期 2010 年 1 月 29 日.

SAS Institute Inc. (2008), Base SAS 9.2 过程指南：统计过程, Cary, NC: SAS Institute Inc.

# 第 2 章

## 面板

### 目录

- 2.1 散点图矩阵 ........................ 86
- 2.2 残差面板 ........................ 95
- 2.3 数据面板 ........................ 106

![](img/73fc1b1d55e23d32ddfff31af7aa2858_104_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_104_1.png)

## 2.1 散点图矩阵

散点图矩阵是散点图及可能的其他图类型的矩形显示。散点图矩阵通常为变量列表提供所有可能的散点图，并在矩阵对角线上显示单变量分布信息。以下步骤使用自定义模板和 PROC SGRENDER 以及 PROC SGSCATTER 创建散点图矩阵：

```
proc format;
   value specname 1='Setosa ' 2='Versicolor' 3='Virginica ';
run;

data iris;
   input SepalLength SepalWidth PetalLength PetalWidth Species @@;
   format Species specname.;
   label SepalLength='Sepal Length' SepalWidth = 'Sepal Width'
         PetalLength='Petal Length' PetalWidth = 'Petal Width';
datalines;
50 33 14 02 1 64 28 56 22 3 65 28 46 15 2 67 31 56 24 3
... more lines ... ;
```

```
proc template;
   define statgraph matrix;
      begingraph / designheight=defaultdesignwidth;
         entrytitle 'Fisher Iris Data';
         layout gridded;
            scatterplotmatrix petallength petalwidth sepallength /
               ellipse=(type=mean) diagonal=(histogram normal kernel);
         endlayout;
      endgraph;
   end;
run;
```

```
proc sgscatter data=iris(where=(species eq 3))
   template=matrix;
run;
```

```
proc sgscatter data=iris(where=(species eq 3));
   title 'Fisher Iris Data';
   matrix petallength petalwidth sepallength /
      ellipse=(type=mean) diagonal=(histogram normal kernel);
run;
```

BEGINGRAPH 语句具有 DESIGNHEIGHT=DEFAULTDESIGNWIDTH 选项，该选项将包含图形的外框高度设置为默认框宽度。默认设计宽度为 640 像素，默认设计高度为 480 像素。因此，DESIGNHEIGHT=DEFAULTDESIGNWIDTH 和 DESIGNHEIGHT=640px 等效。图形实际上可以生成任何大小，但默认情况下，其设计高度为宽度的 480/640 = 3/4。选项 DESIGNHEIGHT=DEFAULTDESIGNWIDTH 用于创建大型正方形图形，设计尺寸为 640 像素乘 640 像素。SAS/STAT 模板中的其他常见尺寸包括 DESIGNWIDTH=DEFAULTDESIGNHEIGHT（480 像素乘 480 像素的正方形设计）和 DESIGNHEIGHT=360px（适合生成两个并排正方形图形）。

所有图形模板都必须包含 LAYOUT 语句。通常使用 LAYOUT OVERLAY 语句或 LAYOUT LATTICE 语句。但是，此模板使用 LAYOUT GRIDDED 语句以及 SCATTERPLOTMATRIX 语句。与之前讨论的所有绘图语句不同，SCATTERPLOTMATRIX 语句不能在 LAYOUT OVERLAY 块中指定。SCATTERPLOTMATRIX 语句指定要绘制的变量。它还指定选项，以在对角线上生成直方图，以及正态和核密度函数和非对角线图中均值的置信椭圆。结果显示在图 2.1 中。

在 SG 过程中，使用 PROC SGSCATTER 和 MATRIX 语句生成散点图矩阵。之前的示例大量依赖 PROC SGPLOT。这是因为之前的示例生成单个图。当您想要创建由多个图组成的面板时，可以使用 PROC SGSCATTER。其余语法与 GTL 中的 SCATTERPLOTMATRIX 语句相同。结果显示在图 2.2 中。





以下步骤创建更多图表；不过，这次创建的是一个 1×3 矩阵和一个 2×2 矩阵的图表：

```
proc template;
   define statgraph compare1;
      begingraph;
         entrytitle 'Fisher Iris Data';
         layout gridded;
            scatterplotmatrix petalwidth sepallength sepalwidth /
               rowvars=(petallength);
         endlayout;
      endgraph;
   end;
end;
run;
```

```
proc sgscatter data=iris template=compare1;
run;
```

```
proc sgscatter data=iris;
   title 'Fisher Iris Data';
   compare y=petallength x=(petalwidth sepallength sepalwidth);
run;
```

```
proc template;
   define statgraph compare2;
      begingraph / designheight=defaultdesignwidth;
         entrytitle 'Fisher Iris Data';
         layout gridded;
            scatterplotmatrix sepallength sepalwidth /
               rowvars=(petallength petalwidth);
         endlayout;
      endgraph;
   end;
end;
run;
```

```
proc sgscatter data=iris template=compare2;
run;
```

```
proc sgscatter data=iris;
   title 'Fisher Iris Data';
   compare y=(petallength petalwidth) x=(sepallength sepalwidth);
run;
```

在 GTL 中，ROWVARS= 选项指定矩阵行中出现的变量，斜杠前指定的变量出现在列中。在 PROC SGSCATTER 中，Y= 选项指定矩阵行中出现的变量，X= 选项指定矩阵列中出现的变量。结果显示在图 2.3、图 2.4、图 2.5 和图 2.6 中。在所有四个图中，组件图共享每对图中共有变量的坐标轴。

这些图表不完全相同。GTL 使用一种系统，其中刻度、刻度标签和坐标轴标签在两侧交替显示。相比之下，PROC SGSCATTER 始终在左侧和底部标记坐标轴。接下来将探讨这些图表之间的差异。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_107_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_107_1.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_107_2.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_107_3.png)

SG 过程通过在 GTL 中编写模板，然后使用它来生成图表。PROC SGPLOT 和 PROC SGPANEL 在 PROC 语句上有一个选项，即 TMPLOUT= 选项，用于将生成的模板写入文件。您可以查看该模板，甚至可以将其用于 PROC SGRENDER 或对其进行修改。以下步骤演示了此选项：

```
proc sgscatter data=iris tmplout='template.sas';
    title 'Fisher Iris Data';
    compare y=(petallength petalwidth) x=(sepallength sepalwidth);
run;
```

生成的模板显示在图 2.7 中。很明显，带有 COMPARE 语句的 PROC SGSCATTER 创建这些图表的方法与 GTL 中的 SCATTERPLOTMATRIX 语句有很大不同。

### 图 2.7 COMPARE 语句生成的模板

```
proc template;
   define statgraph sgscatter;
   begingraph / designheight=640 designwidth=640;
   EntryTitle "Fisher Iris Data";
   layout lattice / pad=(top=5) columns=2 columnDataRange=union rowDataRange=union;
      ColumnAxes;
      ColumnAxes / displaysecondary=none;
      ColumnAxes / displaysecondary=none;
      EndColumnAxes;
      RowAxes;
      RowAxis / displaysecondary=none;
      RowAxis / displaysecondary=none;
      EndRowAxes;
      ScatterPlot X=SepalLength Y=PetalLength / primary=true;
      ScatterPlot X=SepalLength Y=PetalLength / primary=true;
      ScatterPlot X=SepalLength Y=PetalWidth / primary=true;
      ScatterPlot X=SepalWidth Y=PetalWidth / primary=true;
   endlayout;
endgraph;
end;
run;
```

如果您想创建一个图表，并且知道如何使用 SG 过程中的某个过程来创建类似您想要的图表，那么您可以使用 SG 过程生成一个模板，并将其作为起点。然后您可以对其进行修改，以获得您想要的精确结果。这可能比从头开始编写模板更容易。

以下步骤生成一个独立图表面板，每个图表都有单独且独立的坐标轴：

```
proc template;
   define statgraph scatter;
      begingraph / designheight=defaultdesignwidth;
      entrytitle "Fisher Iris Data";
      layout lattice / rows=2 columns=2 rowgutter=10 columngutter=10;
      scatterplot x=petalwidth y=petallength;
      scatterplot x=sepalwidth y=sepallength;
      scatterplot x=sepallength y=petallength;
      scatterplot x=sepalwidth y=petalwidth;
      endlayout;
   endgraph;
end;
run;

proc sgrender data=iris template=scatter;
run;
```

![](img/73fc1b1d55e23d32ddfff31af7aa2858_109_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_109_1.png)

```
ods graphics on / height=640px width=640px;

proc sgscatter data=iris;
   title 'Fisher Iris Data';
   plot petallength * petalwidth sepallength * sepalwidth
        petallength * sepallength petalwidth * sepalwidth;
run;

ods graphics on / reset=all;
```

在 GTL 中，LAYOUT LATTICE 语句用于创建多个图表的面板。这个特定面板有两行、两列和四个 SCATTERPLOT 语句。默认情况下，行和列之间没有间距。在此模板中，选项 ROWGUTTER=10 在行之间插入 10 像素，选项 COLUMNGUTTER=10 在列之间插入 10 像素。不过请注意，这里的 10 像素是相对于图表的设计大小（默认情况下为 480px × 640px，此处由于设计高度设置为默认设计宽度，因此为 640px × 640px）。如果图表被缩小，则这 10 像素会相应缩小。四个 SCATTERPLOT 语句创建四个图表。结果显示在图 2.8 中。

在 PROC SGSCATTER 中，PLOT 语句包含要绘制的每对变量列表，每对之间用星号分隔。ODS GRAPHICS 语句指定 HEIGHT=640PX，以便图表大小与图 2.8 中的图表匹配。最后的 ODS GRAPHICS 语句恢复默认高度。结果显示在图 2.9 中。两个面板是相同的。

### 图 2.10 带自定义模板的图表面板

![](img/73fc1b1d55e23d32ddfff31af7aa2858_110_0.png)

### 图 2.11 带 PROC SGSCATTER 的图表面板

![](img/73fc1b1d55e23d32ddfff31af7aa2858_110_1.png)

以下模板与用于创建图 2.8 的模板等效：

```
proc template;
   define statgraph scatter;
      begingraph;
         entrytitle "Fisher Iris Data";
         layout lattice / rows=2 columns=2 rowgutter=10 columngutter=10;
            layout overlay;
               scatterplot x=petalwidth y=petallength;
            endlayout;
            layout overlay;
               scatterplot x=sepalwidth y=sepallength;
            endlayout;
            layout overlay;
               scatterplot x=sepallength y=petallength;
            endlayout;
            layout overlay;
               scatterplot x=sepalwidth y=petalwidth;
            endlayout;
         endgraph;
      end;
   run;
```

如果您希望在每个图表中包含多个绘图语句，则需要一个 LAYOUT OVERLAY 语句来对其进行分组。以下步骤演示了这一点：

```
proc template;
   define statgraph scatter;
   begingraph / designheight=defaultdesignwidth;
      entrytitle "Fisher Iris Data";
      layout lattice / rows=2 columns=2 rowgutter=10 columngutter=10;
         layout overlay;
            scatterplot x=petalwidth y=petallength;
            ellipse x=petalwidth y=petallength / type=predicted;
            pbsplineplot x=petalwidth y=petallength;
         endlayout;
         layout overlay;
            scatterplot x=sepalwidth y=sepallength;
            ellipse x=sepalwidth y=sepallength / type=predicted;
            pbsplineplot x=sepalwidth y=sepallength;
         endlayout;
         layout overlay;
            scatterplot x=sepallength y=petallength;
            ellipse x=sepallength y=petallength / type=predicted;
            pbsplineplot x=sepallength y=petallength;
         endlayout;
         layout overlay;
            scatterplot x=sepalwidth y=petalwidth;
            ellipse x=sepalwidth y=petalwidth / type=predicted;
            pbsplineplot x=sepalwidth y=petalwidth;
         endlayout;
      endgraph;
   end;
run;
```

```
proc sgrender data=iris(where=(species=3)) template=scatter;
run;
```

```
ods graphics on / height=640px width=640px;
```

```
proc sgscatter data=iris(where=(species=3));
   title 'Fisher Iris Data';
   plot petallength * petalwidth sepallength * sepalwidth
         petallength * sepallength petalwidth * sepalwidth /
         ellipse=(type=predicted) pbspline;
run;
```

```
ods graphics on / reset=all;
```



每个 LAYOUT OVERLAY 块包含三个绘图语句。PROC SGSCATTER 步骤只需添加以下选项即可生成相同的图形：ellipse=(type=predicted) pbspline。之前示例中讨论的许多语句的选项可在 PLOT 和 COMPARE 语句中使用。结果显示在图 2.10 和图 2.11 中。

您可以使用宏语言来简化编写此类模板，例如：

```
proc template;
   define statgraph scatter4;
   begingraph / designheight=defaultdesignwidth;
      entrytitle "Fisher Iris Data";
      layout lattice / rows=2 columns=2 rowgutter=10 columngutter=10;
         %macro layout(v1,v2);
            layout overlay;
               scatterplot x=&v1 y=&v2;
               ellipse x=&v1 y=&v2 / type=predicted;
               pbsplineplot x=&v1 y=&v2;
            endlayout;
         %mend;
         %layout(petalwidth, petallength)
         %layout(sepalwidth, sepallength)
         %layout(sepallength, petallength)
         %layout(sepalwidth, petalwidth)
      endlayout;
   endgraph;
end;
run;
```

此步骤生成用于制作图 2.10 的相同模板。

### 图 2.12 基本残差面板

![](img/73fc1b1d55e23d32ddfff31af7aa2858_113_0.png)

## 2.2 残差面板

本示例使用 PROC GLM 拟合线性模型，然后使用 PROC TEMPLATE、GTL 和 PROC SGRENDER 将残差作为每个预测变量的函数进行显示。本示例介绍了 CELL、ENDCELL、CELLHEADER、ENDCELLHEADER、SIDEBAR 和 ENDSIDEBAR 语句，并展示了如何构建通用轴和轴标签。以下步骤使用 PROC GLM 拟合线性模型，并创建名为 Res 的输出数据集，该数据集包含所有分析变量以及一个新变量 r（其中包含残差）：

```
proc glm data=sashelp.class;
   class sex;
   model weight = height age sex;
   output out=res r=r;
run;
```

该线性模型包含两个定量连续预测变量（Height 和 Age）以及一个分类预测变量（Sex）。连续预测变量的残差以散点图显示，分类预测变量的残差以箱线图显示。

以下步骤创建一个 2x2 网格形式的模板，包含三个残差图，每个预测变量对应一个：

```
proc template;
   define statgraph res;
   begingraph;
   entrytitle 'Residuals by Predictor';

   layout lattice / rows=2 columns=2;

   layout overlay;
   scatterplot y=r x=height / markercharacter=sex group=sex;
   loessplot y=r x=height;
   endlayout;

   layout overlay;
   boxplot y=r x=sex;
   endlayout;

   layout overlay;
   scatterplot y=r x=age / markercharacter=sex group=sex;
   loessplot y=r x=age;
   endlayout;

   endlayout;
   endgraph;
end;
run;
```

此模板是一个起点，并经过多次改进以说明各种语句、选项和功能。在 LAYOUT LATTICE 块中包含三个 LAYOUT OVERLAY 块。第一个 LAYOUT OVERLAY 块创建残差作为 Height 变量函数的散点图。每个观测值显示为女性的红色 'F' 或男性的蓝色 'M'。符号来自 MARKERCHARACTER=SEX 选项，颜色来自 GROUP=SEX 选项。颜色按数据顺序分配，而非按字母顺序（在数据集中 'M' 排在 'F' 之前）。一个 loess 拟合图叠加在散点图上，以查看残差中是否存在任何系统性模式。第二个 LAYOUT OVERLAY 块为男性和女性分别创建残差箱线图。第三个 LAYOUT OVERLAY 块与第一个类似，但针对的是 Age 变量。以下步骤创建该图，该图显示在图 2.12 中：

```
proc sgrender data=res template=res;
   label r = 'Residual';
run;
```

### 图 2.13 带标题和标签的面板

![](img/73fc1b1d55e23d32ddfff31af7aa2858_115_0.png)

以下 PROC TEMPLATE 步骤与前一个类似，只不过现在每个图都有一个标题，每个 Y 轴都在模板中明确设置了标签：

```
proc template;
   define statgraph res;
   begingraph;
      entrytitle 'Residuals by Predictor';
      layout lattice / rows=2 columns=2;

      layout overlay / yaxisopts=(label='Residual');
         entry "Continuous" / location=outside;
         scatterplot y=r x=height / markercharacter=sex group=sex;
         loessplot y=r x=height;
      endlayout;

      layout overlay / yaxisopts=(label='Residual');
         entry "Categorical" / location=outside;
         boxplot y=r x=sex;
      endlayout;

      layout overlay / yaxisopts=(label='Residual');
         entry "Continuous" / location=outside;
         scatterplot y=r x=age / markercharacter=sex group=sex;
         loessplot y=r x=age;
      endlayout;

   endlayout;
endgraph;
end;
run;
```

LAYOUT OVERLAY 块内带有 LOCATION=OUTSIDE 选项的 ENTRY 语句为每个图创建标题。每个 LAYOUT OVERLAY 语句中的 YaxisOpts=(label='Residual') 选项创建标签。以下步骤创建该图，该图显示在图 2.13 中：

```
proc sgrender data=res template=res;
run;
```

前一个 PROC TEMPLATE 步骤使用 ENTRY 语句为每个图创建了标题。如果需要多个标题，以下步骤所示的方法效果更好：

```
proc template;
  define statgraph res;
    begingraph;
      layout lattice / rows=2 columns=2;

      cell;
        cellheader;
          entry "Continuous" / textattrs=(weight=bold) ;
          entry "Predictor" / textattrs=(weight=bold) ;
        endcellheader;

        layout overlay / yaxisopts=(label='Residual') ;
          scatterplot y=r x=height / markercharacter=sex group=sex;
          loessplot y=r x=height;
        endlayout;
      endcell;

      cell;
        cellheader;
          entry "Categorical" / textattrs=(weight=bold) ;
          entry "Predictor" / textattrs=(weight=bold) ;
        endcellheader;

        layout overlay / yaxisopts=(label='Residual') ;
          boxplot y=r x=sex;
        endlayout;
      endcell;

      cell;
        cellheader;
          entry "Continuous" / textattrs=(weight=bold) ;
          entry "Predictor" / textattrs=(weight=bold) ;
        endcellheader;

        layout overlay / yaxisopts=(label='Residual') ;
          scatterplot y=r x=age / markercharacter=sex group=sex;
          loessplot y=r x=age;
        endlayout;
      endcell;

      endlayout;
    endgraph;
  end;
run;
```

### 图 2.14 使用单元格的面板

![](img/73fc1b1d55e23d32ddfff31af7aa2858_117_0.png)

在此模板中，每个 LAYOUT OVERLAY 块都包装在 CELL 语句块中，该块以 CELL 语句开始并以 ENDCELL 语句结束。在 CELL 语句块内是 CELLHEADER 语句块，该块以 CELLHEADER 语句开始并以 ENDCELLHEADER 语句结束。在其中可以提供一个或多个标题，每个标题都在 ENTRY 语句中。您可以使用多个带有 LOCATION=OUTSIDE 的 ENTRY 语句且不使用 CELL 块；但是，使用此方法标题之间的间距更好。以下步骤创建该图，该图显示在图 2.14 中：

```
proc sgrender data=res template=res;
run;
```

以下 PROC TEMPLATE 步骤为残差面板创建模板，但这次在图之间插入了额外的空间：

```
proc template;
  define statgraph res;
  begingraph;
    entrytitle 'Residuals by Predictor';
    layout lattice / rows=2 columns=2 rowgutter=20 columngutter=100;

    layout overlay / yaxisopts=(label='Residual');
      entry "Continuous" / location=outside;
      scatterplot y=r x=height / markercharacter=sex group=sex;
      loessplot y=r x=height;
    endlayout;

    layout overlay / yaxisopts=(label='Residual');
      entry "Categorical" / location=outside;
      boxplot y=r x=sex;
    endlayout;
  endgraph;
end;
run;





### 图 2.15 带间距的面板

![](img/73fc1b1d55e23d32ddfff31af7aa2858_118_0.png)

```
layout overlay / yaxisopts=(label='Residual');
entry "Continuous" / location=outside;
scatterplot y=r x=age / markercharacter=sex group=sex;
loessplot y=r x=age;
endlayout;
endlayout;
end;
end;
run;
```

图 2.12 至图 2.14 中的图表都与其面板中的其他图表紧密相邻。该模板在 LAYOUT LATTICE 语句上使用 RowGutter=20 和 ColumnGutter=100 选项，在每行图表之间插入 20 像素的空白，在每列图表之间插入 100 像素的空白。以下步骤创建该图表，如图 2.15 所示：

```
proc sgrender data=res template=res;
run;
```

以下步骤添加了多个新功能，包括通用轴标签：

```
proc template;
   define statgraph res;
      begingraph;
      entrytitle 'Residuals by Predictor';
      layout lattice / rows=2 columns=2 rowgutter=20 columngutter=20;

      layout overlay / yaxisopts=(offsetmin=0.1 offsetmax=0.1)
                       xaxisopts=(offsetmin=0.1 offsetmax=0.1
                       display=(line ticks tickvalues));
      scatterplot y=r x=height / markercharacter=sex group=sex;
      loessplot  y=r x=height;
      endlayout;

      layout overlay / yaxisopts=(display=(line ticks tickvalues));
      boxplot y=r x=sex;
      endlayout;

      layout overlay / yaxisopts=(offsetmin=0.1 offsetmax=0.1)
                       xaxisopts=(offsetmin=0.1 offsetmax=0.1
                       display=(line ticks tickvalues));
      scatterplot y=r x=age / markercharacter=sex group=sex;
      loessplot  y=r x=age;
      endlayout;

      sidebar / align=left;
      entry "Residual" / rotate=90;
      endsidebar;

      sidebar / align=bottom;
      entry "Analysis of the Class Data Set – July 25, 2009" /
      textattrs=(weight=bold) ;
      endsidebar;

      endlayout;
   endgraph;
end;
run;
```

每个 LAYOUT OVERLAY 语句都带有 yAxisOpts=display=(line ticks TickValues()) 选项，与默认设置不同之处在于省略了轴标签。不再使用单独的轴标签，而是通过以下语句将单个标签放置在最左侧或“侧边栏”区域：

```
sidebar / align=left;
   entry "Residual" / rotate=90;
endsidebar;
```

### 图 2.16 通用轴标签

![](img/73fc1b1d55e23d32ddfff31af7aa2858_120_0.png)

标签 "Residual" 打印在左侧并旋转 90 度以垂直打印。带有 ALIGN=BOTTOM 的附加侧边栏用于在显示底部生成注释，尽管使用 ENTRYFOOTNOTE 语句可以更轻松地完成此操作。侧边栏信息可以放置在图表的顶部、底部、左侧和右侧。该模板中的其他选项包括 LAYOUT LATTICE 语句中的 ROWGUTTER=20 和 COLUMNGUTTER=20，用于在每个图表之间放置 20 像素的空白。选项 xAxisOpts=(OffsetMin=0.1 OffsetMax=0.1) 和 yAxisOpts=(OffsetMin=0.1 OffsetMax=0.1) 在极端数据值和轴之间添加空白（大约 10%），这对于某些图表可以改善显示效果。

以下步骤创建该图表，如图 2.16 所示：

```
proc sgrender data=res template=res;
run;
```

以下 PROC TEMPLATE 步骤用每行图表的通用标签替换侧边栏中的通用轴标签，并同时使用左侧图表的刻度标记和刻度标签作为右侧图表的刻度标记和刻度标签：

```
proc template;
  define statgraph res;
    begingraph;
      entrytitle 'Residuals by Predictor';
      layout lattice / rows=2 columns=2 rowgutter=20
        rowdatarange=unionall;
      rowaxes;
        rowaxis / label="Residual";
        rowaxis / label="Residual";
      endrowaxes;
      layout overlay / xaxisopts=(offsetmin=0.1 offsetmax=0.1)
yaxisopts=(offsetmin=0.1 offsetmax=0.1);
      scatterplot y=r x=height / markercharacter=sex group=sex;
      loessplot y=r x=height;
      endlayout;

      layout overlay;
      boxplot y=r x=sex;
      endlayout;

      layout overlay / xaxisopts=(offsetmin=0.1 offsetmax=0.1)
      yaxisopts=(offsetmin=0.1 offsetmax=0.1);
      scatterplot y=r x=age / markercharacter=sex group=sex;
      loessplot y=r x=age;
      endlayout;
      endlayout;
      endgraph;
run;
```

### 图 2.17 通用轴

![](img/73fc1b1d55e23d32ddfff31af7aa2858_121_0.png)

LAYOUT LATTICE 语句具有 ROWDATARANGE=UNIONALL 选项，用于创建通用 Y 轴。以下语句创建通用轴的标签：

```
rowaxes;
rowaxis / label="Residual";
rowaxis / label="Residual";
endrowaxes;
```

每行都有一个 ROWAXIS 语句。同样，还有 COLUMNAXES、COLUMNAXIS 和 ENDCOLUMNAXES 语句，但此处未显示。

### 图 2.18 栅格布局

![](img/73fc1b1d55e23d32ddfff31af7aa2858_122_0.png)

以下步骤创建该图表，如图 2.18 所示：

```
proc sgrender data=res template=res;
run;
```

此示例的最后一部分说明了栅格布局与分栏布局之间的区别。以下两个模板与用于创建图 2.12 的模板类似，但已移除了 loess 拟合以及所有额外选项和语句。此外，箱线图已从第一行移至第二行。以下两个模板仅在第一个使用 LAYOUT LATTICE 语句（与之前相同），而第二个使用 LAYOUT GRIDDED 语句方面有所不同：

```
proc template;
   define statgraph res1;
   begingraph;
      entrytitle 'Residuals by Predictor';
      layout lattice / rows=2 columns=2;
         scatterplot y=r x=height / markercharacter=sex group=sex;
         scatterplot y=r x=age / markercharacter=sex group=sex;
         boxplot y=r x=sex;
      endlayout;
   endgraph;
end;
run;
```

### 图 2.19 分栏布局

![](img/73fc1b1d55e23d32ddfff31af7aa2858_123_0.png)

```
define statgraph res2;
  begingraph;
    entrytitle 'Residuals by Predictor';
    layout gridded / rows=2 columns=2;
      scatterplot y=r x=height / markercharacter=sex group=sex;
      scatterplot y=r x=age / markercharacter=sex group=sex;
      boxplot y=r x=sex;
    endlayout;
  endgraph;
end;
run;
```

以下步骤使用这些模板创建图 2.18 和图 2.19：

```
proc sgrender data=res template=res1;
   label r = 'Residual';
run;
```

```
proc sgrender data=res template=res2;
   label r = 'Residual';
run;
```

栅格布局在图表之间对齐绘图区域和刻度显示区域，以便于比较。图 2.18 中的箱线图与按身高绘制的残差散点图具有共同的刻度显示区域。相比之下，使用图 2.19 中的分栏布局时，轴是独立的。在许多情况下，栅格布局提供的对齐更可取。在某些情况下则不然，此时应改用分栏布局。

### 图 2.20 带自定义模板的数据面板

![](img/73fc1b1d55e23d32ddfff31af7aa2858_124_0.png)

## 2.3 数据面板

数据面板是一个图表矩阵，每个分类变量的每个级别（或两个或多个分类变量级别的每个组合）对应一个图表。以下步骤使用 GTL 和 PROC SGRENDER 以及 PROC SGPANEL 生成散点图数据面板：

```
proc template;
   define statgraph panel;
   begingraph;
      layout datapanel classvars=(make) / rows=2 columns=3;
      layout prototype;
      scatterplot x=mpg_city y=mpg_highway;
      endlayout;
      endlayout;
   endgraph;
end;
run;
```

```
proc sgrender data=sashelp.cars(where=(origin='Europe')) template=panel;
run;
```

```
proc sgpanel data=sashelp.cars(where=(origin='Europe')) ;
   title 'Cars by Make';
   panelby make / rows=2 columns=3;
   scatter x=mpg_city y=mpg_highway;
run;
```

结果显示在图 2.20 和图 2.21 中。对于此数据子集，分类变量 Make 有 10 个级别。包含六个图表（两行三列）的数据面板


### 图 2.21 使用 PROC SGPANEL 的数据面板

![](img/73fc1b1d55e23d32ddfff31af7aa2858_125_0.png)

请求后，每个步骤生成两个面板，一个包含前六个图形，另一个包含剩余四个图形。每个图形的坐标轴和刻度与面板内外的其他所有图形相同。在一个面板中，同一行中的图形共享公共 Y 轴，同一列中的图形共享公共 X 轴。分类变量的级别显示为每个图形上方的标题。

在 GTL 中，数据面板通过 LAYOUT DATAPANEL 语句指定，一个或多个分类变量在 CLASSVARS= 选项中指定，行数和列数在 ROWS= 和 COLUMNS= 选项中指定。必须在 LAYOUT DATAPANEL 块中指定一个 LAYOUT PROTOTYPE 块。一个或多个绘图语句（在此例中为 SCATTERPLOT 语句）在 LAYOUT PROTOTYPE 块内指定。这些语句定义要放置在面板每个单元格中的公共图形元素。每个图形的构建方式相同，但针对分类变量的不同级别。

相比之下，第 95 页“残差面板”部分中使用了带有两行和两列的 LAYOUT LATTICE 语句。使用栅格布局时，需要四个图形规范，因为模板生成包含四个图形的面板。另外，使用数据面板布局时，针对分类变量的不同级别绘制一个 Y 轴变量和一个 X 轴变量。相比之下，在栅格布局中，每个图形的每个轴上可能出现不同的变量，没有分类变量，并且面板中的每个图形可以与其他每个图形的类型不同。

PROC SGPANEL 是用于创建数据面板的 SG 过程。PANELBY 语句指定分类变量 Make 以及行数和列数。SCATTER 语句生成散点图。

图 2.20 是使用 GTL 和 PROC SGRENDER 创建的，图形按分类变量 Make 的级别按字母顺序排序显示。这是因为级别在数据集中出现的顺序即为此顺序。图 2.21 是使用 PROC SGPANEL 创建的，图形按字母顺序或排序顺序显示，因为这是 PROC SGPANEL 的行为。如果您需要除排序顺序以外的任何顺序，则必须使用 GTL 和 PROC SGRENDER，并将数据按所需顺序排列。您不需要将整个数据集按该顺序排序；只需前几个观测值按正确顺序排列即可。控制顺序的一种方法是在数据集前部创建新观测值，除分类变量外所有变量均为缺失值。为每个级别创建一个观测值，并按希望图形出现的顺序插入它们。例如，您可以执行以下操作按降序大小排序：

```
data cars;
if _n_ = 1 then do;
type = 'Truck '; output;
type = 'SUV '; output;
type = 'Wagon '; output;
type = 'Sedan '; output;
type = 'Sports '; output;
type = 'Hybrid '; output;
end;
set sashelp.cars;
output;
run;
```

接下来的三个示例使用相同的数据集和两个分类变量。第一个示例以类似之前的方式使用 PROC SGPANEL 并生成图 2.22。第二个示例以类似之前的方式使用 LAYOUT DATAPANEL 语句并生成图 2.23。对于此类数据，另一种布局是 LAYOUT DATALATTICE 语句。第三个示例使用 LAYOUT DATALATTICE 语句并生成图 2.24。

在开始下一个示例之前，以下是 LAYOUT DATAPANEL 和 LAYOUT DATALATTICE 语句的一些示例：

```
layout datapanel classvars=(cylinders type) / rows=2 columns=3;
layout datalattice columnvar=type rowvar=cylinders / rows=2 columns=3;
```

它们的区别在于，LAYOUT DATAPANEL 语句不为分类变量分配特定的行或列角色。相比之下，在 LAYOUT DATALATTICE 语句中，变量 Type 在 COLUMNVAR= 选项中指定，变量 Cylinders 在 ROWVAR= 选项中指定。图 2.23 和图 2.24 中的图形说明了两种不同布局生成的图形显示。

以下步骤再次使用 PROC SGPANEL 创建数据面板显示，并生成图 2.22：

```
proc sgpanel data=sashelp.cars(where=(cylinders in (4, 6)));
title 'Cars by Cylinders and Type';
panelby cylinders type / rows=2 columns=3 sparse;
scatter x=mpg_city y=mpg_highway;
run;
```

### 图 2.22 使用 PROC SGPANEL 的数据面板

![](img/73fc1b1d55e23d32ddfff31af7aa2858_127_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_127_1.png)

以下步骤使用 LAYOUT DATAPANEL 语句和 PROC SGRENDER 创建图 2.23：

```
proc template;
   define statgraph panel;
      begingraph;
         layout datapanel classvars=(cylinders type) /
            rows=2 columns=3 sparse=true;
         layout prototype;
            scatterplot x=mpg_city y=mpg_highway;
         endlayout;
         endlayout;
      endgraph;
   end;
run;

proc sgrender data=sashelp.cars(where=(cylinders in (4, 6)))
   template=panel;
run;
```

前面的 SGPANEL 和 LAYOUT DATAPANEL 语句示例的语法与之前的数据面板示例非常相似。但是，现在每个列表中有两个分类变量，而不是一个。唯一的其他区别是在模板的 LAYOUT DATAPANEL 语句中添加了 SPARSE=TRUE 选项，以及在 PROC SGPANEL 的 PANELBY 语句中添加了 SPARSE 选项。这些选项使过程能够为输入数据集中不存在的分类变量交叉组合创建空单元格。默认情况下，不会创建空单元格。SPARSE 选项的效果由“Cylinders=6 Type=Hybrid”空图显示。

### 图 2.23 使用 LAYOUT DATAPANEL 的数据面板

![](img/73fc1b1d55e23d32ddfff31af7aa2858_128_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_128_1.png)

### 图 2.24 使用 LAYOUT DATALATTICE 的数据面板

![](img/73fc1b1d55e23d32ddfff31af7aa2858_128_2.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_128_3.png)

以下步骤为相同两个分类变量的组合创建图形，但这次在 GTL 中使用 LAYOUT DATALATTICE 语句：

```
proc template;
   define statgraph lattice;
      begingraph;
         layout datalattice columnvar=type rowvar=cylinders /
            rows=2 columns=3;
            layout prototype;
               scatterplot x=mpg_city y=mpg_highway;
            endlayout;
         endlayout;
      endgraph;
   end;
run;

proc sgrender data=sashelp.cars(where=(cylinders in (4, 6)))
   template=lattice;
run;
```

结果显示在图 2.24 中。图 2.23 显示使用 LAYOUT DATAPANEL 语句的结果，图 2.24 显示使用 LAYOUT DATALATTICE 语句的结果。在图 2.23 中，每个图形都有一个标题，显示两个分类变量的名称和级别。请记住，指定分类变量的 LAYOUT DATAPANEL 语句语法为：ClassVars=(cylinders type)。在图 2.24 中，每个图形都有一个标题，仅显示变量 type 的名称及其级别，以及一个行标题，显示变量 Cylinders 的名称及其级别。请记住，指定分类变量的 LAYOUT DATALATTICE 语句语法为：ColumnVar=type RowVar=cylinders。所有图形都具有相同的坐标轴。

当您有一个分类变量并且希望图形显示中只有一行面板时，可以使用 LAYOUT DATALATTICE 语句。当您有一个分类变量并且希望图形显示中有多行面板时（例如图 2.20），您不能使用 LAYOUT DATALATTICE 语句，而必须改用 PROC SGPANEL 或 LAYOUT DATAPANEL 语句。当您有两个分类变量，并且希望显示图 2.24 中的行和列标题效果时，请使用 LAYOUT DATALATTICE 语句。对于大多数其他用途，您将希望改用 PROC SGPANEL 或 LAYOUT DATAPANEL 语句。

您可以通过在 PANELBY 语句中使用 LAYOUT=LATTICE 选项，使用 PROC SGPANEL 获得与 LAYOUT DATALATTICE 语句相同的行和列标题，如下所示：

```
proc sgpanel data=sashelp.cars(where=(cylinders in (4, 6)));
   title 'Cars by Type and Cylinders';
   panelby type cylinders / rows=2 columns=3 sparse layout=lattice;
   scatter x=mpg_city y=mpg_highway;
run;
```

此步骤的结果未显示。





![](img/73fc1b1d55e23d32ddfff31af7aa2858_130_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_130_1.png)

以下步骤为鸢尾花数据集中的每个物种创建散点图：

```
proc template;
   define statgraph panel;
      begingraph / designheight=defaultdesignwidth;
      layout datapanel classvars=(species) / rows=2 columns=2
         rowdatarange=union columndatarange=union;
      layout prototype;
         scatterplot x=petallength y=petalwidth;
      endlayout;
      endlayout;
   endgraph;
end;
run;
```

```
proc sgpanel data=sashelp.iris;
   title 'Fisher Iris Data';
   panelby species;
   scatter x=petallength y=petalwidth;
run;
```

```
proc sgrender data=sashelp.iris template=panel;
run;
```

结果如图 2.25 和图 2.26 所示。在模板中，指定了选项 RowDataRange=union ColumnDataRange=union，以便 ODS Graphics 为每一行和每一列创建单独的坐标轴刻度。PANELBY 语句中用于控制行和列坐标轴缩放的选项是 UNISCALE= 选项，本示例中未使用该选项。图 2.25 和图 2.26 之间的差异是由于缩放选项的指定所致。

还应注意，从 SAS 9.2 开始，计算图语句（例如，BOXPLOT、DENSITYPLOT、ELLIPSE、HISTOGRAM、LOESSPLOT、MODELBAND、PBSPLINEPLOT 和 REGRESSIONPLOT）不能用于嵌套在 LAYOUT DATAPANEL 和 LAYOUT DATALATTICE 块内的 LAYOUT PROTOTYPE 块中。这在未来的 SAS 版本中可能会更改。然而，等效语句在 PROC SGPANEL 中是允许的。

# 第 3 章

## 样式模板

| 3.1 | ODS 样式 | 116 |
| --- | --- | --- |
| 3.2 | ODS 样式修改 | 126 |
| 3.3 | 颜色和组 | 140 |
| 3.4 | 全颜色样式 | 145 |
| 3.5 | 针对组的临时样式修改 | 146 |
| 3.6 | 生存图中的颜色更改 | 148 |
| 3.7 | 直接样式修改 | 149 |
| 3.8 | 参考文献 | 152 |

ODS 样式控制所有图表和表格的颜色和一般外观。样式由样式元素组成，用于控制图表的特定方面（例如，标题的字体、参考线的颜色、回归拟合线的样式等）。图表由三个来源构成：数据对象（在分析过程的情况下）或 SAS 数据集（在 PROC SGRENDER 或 SG 过程的情况下）、图表模板和样式模板。以下步骤从名为 ClassScatter 的图表模板、名为 STATISTICAL（具有名为 Styles.Statistical 的样式模板）的样式以及名为 Sashelp.Class 的 SAS 数据集创建散点图：

```
proc template;
   define statgraph classscatter;
      begingraph;
         entrytitle 'Weight By Height';
         layout overlay;
            scatterplot y=weight x=height / markerattrs=GraphData2;
         endlayout;
      endgraph;
   end;
run;

ods listing style=statistical;
proc sgrender data=sashelp.class template=classscatter;
run;
```

结果未显示，但散点图中标记的外观由 STATISTICAL 样式中的 GraphData2 样式元素控制。

本章描述了样式的组成部分以及它们之间的一些差异。第 116 页的“ODS 样式”部分解释了样式和样式模板的一些基础知识。第 126 页的“ODS 样式修改”部分展示了可用于修改单个样式元素的 PROC TEMPLATE 步骤。第 140 页的“颜色和组”部分解释了颜色、GraphData 样式元素，以及如何使用样式来控制观测值组的显示（例如，按性别或其他分类变量分组的数据）。第 145 页的“全颜色样式”部分解释了如何构建仅通过颜色（而非标记或线条差异）来区分组的样式。第 148 页的“生存图中的颜色更改”部分演示了如何修改 Kaplan-Meier 生存图中的颜色。第 149 页的“直接样式修改”部分详细介绍了颜色，并提供了更多样式修改示例。

## 3.1 ODS 样式

样式的定义由样式模板提供。以下步骤列出所有样式模板的名称：

```
proc template;
list styles;
run;
```

此步骤的结果未显示，但列表中包含的几个样式模板有：Styles.Analysis、Styles.Default、Styles.Journal、Styles.Journal2、Styles.Listing、Styles.Rtf 和 Styles.Statistical。这些模板定义了最常用于统计工作的样式。STATISTICAL 样式在 SAS/STAT 文档和本书中默认使用。

以下步骤显示 STATISTICAL 样式模板：

```
proc template;
source styles.statistical;
run;
```

结果的前两行如下：

```
define style Styles.Statistical;
parent = styles.default;
```

STATISTICAL 样式的父级是 DEFAULT 样式，因此 STATISTICAL 样式从 DEFAULT 样式继承了许多属性。以下步骤显示 DEFAULT 样式：

```
proc template;
source styles.default;
run;
```

结果不包含 PARENT= 选项，因此 STATISTICAL 样式只有一个父级，即 DEFAULT 样式。STATISTICAL 样式首先由 DEFAULT 样式定义，但 DEFAULT 样式的某些方面被覆盖。STATISTICAL 样式中与图形相关的第一部分是以下字体声明：

```
style Graph Fonts /
   'GraphDataFont' = ("<sans-serif>, <MTsans-serif>",7pt)
   'GraphUnicodeFont' = ("<MTsans-serif-unicode>",9pt)
   'GraphValueFont' = ("<sans-serif>, <MTsans-serif>",9pt)
   'GraphLabelFont' = ("<sans-serif>, <MTsans-serif>",10pt)
   'GraphFootnoteFont' = ("<sans-serif>, <MTsans-serif>",10pt,italic)
   'GraphTitleFont' = ("<sans-serif>, <MTsans-serif>",11pt,bold)
   'GraphAnnoFont' = ("<sans-serif>, <MTsans-serif>",10pt);
```

DEFAULT 样式中的对应项如下：

```
class Graph Fonts
   "Fonts used in graph styles" /
   'GraphDataFont' = ("<sans-serif>, <MTsans-serif>",7pt)
   'GraphUnicodeFont' = ("<MTsans-serif-unicode>",9pt)
   'GraphValueFont' = ("<sans-serif>, <MTsans-serif>",9pt)
   'GraphLabelFont' = ("<sans-serif>, <MTsans-serif>",10pt,bold)
   'GraphFootnoteFont' = ("<sans-serif>, <MTsans-serif>",10pt)
   'GraphTitleFont' = ("<sans-serif>, <MTsans-serif>",11pt,bold)
   'GraphAnnoFont' = ("<sans-serif>, <MTsans-serif>",10pt);
```

GraphDataFont 用于点和线标签，GraphUnicodeFont 用于特殊符号，GraphValueFont 用于刻度和图例标签，GraphLabelFont 用于坐标轴标签，GraphFootnoteFont 用于脚注，GraphTitleFont 用于标题，GraphAnnoFont 用于注释。在 DEFAULT 样式中，坐标轴标签为粗体，而在 STATISTICAL 样式中，坐标轴标签不是粗体。在 DEFAULT 样式中，脚注为斜体，而在 STATISTICAL 样式中，脚注不是斜体。两种样式都为标题使用粗体字体，且该字体大于其他字体。

查看 RTF 样式中用于表格和其他非图形输出的字体也很有启发，因为该样式元素显示了额外的字体规范。RTF 样式中的 Fonts 样式元素如下：

```
style Fonts /
   'TitleFont2' = ("<serif>, Times Roman",12pt,bold italic)
   'TitleFont' = ("<serif>, Times Roman",13pt,bold italic)
   'StrongFont' = ("<serif>, Times Roman",10pt,bold)
   'EmphasisFont' = ("<serif>, Times Roman",10pt,italic)
   'FixedEmphasisFont' = ("<monospace>, Courier",9pt,italic)
   'FixedStrongFont' = ("<monospace>, Courier",9pt,bold)
   'FixedHeadingEmphasisFont' = ("<monospace>, Courier",9pt,bold)
   'BatchFixedFont' = ("SAS Monospace, <monospace>, Courier", 6.7pt)
   'FixedFixed' = ("<monospace>, Courier",9pt)
   'headingEmphasisFont' = ("<serif>, Times Roman",11pt,bold italic)
   'headingFont' = ("<serif>, Times Roman",11pt,bold)
   'docFont' = ("<serif>, Times Roman",10pt);
```




如果您喜欢 STATISTICAL 样式，但更喜欢 DEFAULT 样式的字体，可以按如下方式创建名为 MYSTYLE 的新样式：

```sas
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphFonts
         "Fonts used in graph styles" /
         'GraphDataFont' = ("<sans-serif>, <MTsans-serif>",7pt)
         'GraphUnicodeFont' = ("<MTsans-serif>unicode>",9pt)
         'GraphValueFont' = ("<sans-serif>, <MTsans-serif>",9pt)
         'GraphLabelFont' = ("<sans-serif>, <MTsans-serif>",10pt,bold)
         'GraphFootnoteFont' = ("<sans-serif>, <MTsans-serif>",10pt)
         'GraphTitleFont' = ("<sans-serif>, <MTsans-serif>",11pt,bold)
         'GraphAnnoFont' = ("<sans-serif>, <MTsans-serif>",10pt);
   end;
run;
```

您可以使用以下步骤来比较这三种样式：

```sas
ods listing style=default;

proc sgplot data=sashelp.class;
   title 'Class';
   footnote 'Default Style';
   reg y=weight x=height / datalabel=name;
run;
```

```sas
ods listing style=statistical;

proc sgplot data=sashelp.class;
   title 'Class';
   footnote 'Statistical Style';
   reg y=weight x=height / datalabel=name;
run;
```

```sas
ods listing style=mystyle;

proc sgplot data=sashelp.class;
   title 'Class';
   footnote 'MyStyle Style';
   reg y=weight x=height / datalabel=name;
run;
```

```sas
ods listing;
```

结果显示在图 3.1、图 3.2 和图 3.3 中。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_137_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_137_1.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_137_2.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_137_3.png)

或者，您可以只修改一些元素，而不必全部重新定义，如下所示：

```sas
proc template;
   define style mybold;
      parent = styles.statistical;
      style GraphFonts from GraphFonts /
         'GraphDataFont' = ("<sans-serif>, <MTsans-serif>",5pt,bold)
         'GraphLabelFont' = ("<sans-serif>, <MTsans-serif>",10pt,bold)
         'GraphFootnoteFont' = ("<sans-serif>, <MTsans-serif>",10pt,bold);
   end;
run;
```

```sas
ods listing style=mybold;
```

```sas
proc sgplot data=sashelp.class;
   title 'Class';
   footnote 'MyBold Style';
   reg y=weight x=height / datalabel=name;
run;
```

```sas
ods listing;
footnote;
```

结果显示在图 3.4 中。语句 STYLE style-element FROM existing-style-element 创建一个样式元素，该元素从现有样式元素继承某些特性，同时覆盖其中的一些特性。它等效于语句：CLASS style-element。MYBOLD 样式将数据值（点标签）的字体设置为粗体，并设置为比默认值更小的五磅字体。坐标轴标签和脚注字体也设置为粗体。

以下步骤展示如何更改字体类型：

```sas
proc template;
   define style myfonts;
      parent = styles.statistical;
      style GraphFonts from GraphFonts /
         'GraphDataFont' = ("Arial",7pt)
         'GraphLabelFont' = ("Times New Roman",10pt)
         'GraphFootnoteFont' = ("Courier New",10pt);
   end;
run;
```

未显示使用此样式的结果。

STATISTICAL 样式中与图形相关的下一部分是以下颜色声明：

style GraphColors /

| 属性 | 颜色值 |
|------|--------|
| gablock | cxF5F5F0 |
| gblock | cxDFE6EF |
| gcclipping | cxDC531F |
| gclipping | cxE7774F |
| gcstars | cx445694 |
| gstars | cxCAD585 |
| gcruntest | cxE7774F |
| gruntest | cxE6E6CC |
| gccontrolim | cxCCCC97 |
| gcontrolim | cxFFFFFF |
| gdata | cxCAD5E5 |
| gcdata | cx445694 |
| goutlier | cx89BCEF |
| gcoutlier | cx000000 |
| gfit2 | cxDC531F |
| gfit | cx667FA2 |
| gcfit2 | cxDC531F |
| gcfit | cx667FA2 |
| gconfidence2 | cxB3D5CD |
| gconfidence | cxB9CFE7 |
| gconfidence2 | cxE335CD |
| gconfidence | cxB3D5CD |
| gpredict | cx667FA2 |
| gcpredict | cx445694 |
| gpredictlim | cx7486C4 |
| gcpredictlim | cx7486C4 |
| gerror | cxCA5E3D |
| gcerror | cxA33708 |
| gpreferencelines | cxA5A5A5 |
| gheader | colors('docbg') |
| gconramp3cend | cxFF3A2E |
| gconramp3cneutral | cxEBC79E |
| gconramp3cstart | cx445694 |
| gramp3cend | cx667FA2 |
| gramp3cneutral | cxFFFFFF |
| gramp3cstart | cxABF5A6 |
| gconramp2cend | cxA23A23 |
| gconramp2cstart | cxFF1FEF |
| gramp2cend | cx445694 |
| gramp2cstart | cxF3F5FC |
| gtext | cx000000 |
| glabel | cx000000 |
| gborderlines | cxD1D1D1 |
| goutlines | cx000000 |
| ggrid | cxE6E6E6 |
| gaxis | cxA5A5A5 |
| gshadow | cxB8F8F8 |
| gfloor | cxCDCAD9 |
| glegend | cxFFFFFF |
| gwalls | cxFFFFFF |
| gcdata12 | cxF9DA04 |
| gdata12 | cxDDD17E |
| gcdata11 | cx83BEF3 |
| gdata11 | cxB7AEF1 |
| gcdata10 | cx47A82A |
| gdata10 | cx87C873 |
| gcdata9 | cxD17800 |
| gdata9 | cxCF97A8 |
| gcdata8 | cxB26084 |
| gdata8 | cxCD7BA1 |
| gcdata7 | cx2597FA |
| gdata7 | cx948DE1 |
| gcdata6 | cx7F8E1F |
| gdata6 | cxBAB5C5 |
| gcdata5 | cx9D3CDB |
| gdata5 | cxB699CD |
| gcdata4 | cx543005 |
| gdata4 | cxA9865B |
| gcdata3 | cx01665E |
| gdata3 | cx66A540 |
| gcdata2 | cxA2232E |
| gdata2 | cx055B5B |
| gcdata1 | cx445694 |
| gdata1 | cx6F7EB3 |

颜色元素有两种类型。许多颜色元素以 `gc` 开头，其中 `g` 代表 graph，`c` 代表 contrast。对比色适用于标记和线条。以 `g`（代表 graph）开头但不带 `c` 的颜色适用于填充区域，例如置信带和轮廓图。

这些样式元素控制图中典型点（`gdata`、`gcdata`）、离群值（`goutlier`、`gcoutlier`）、回归拟合函数或正态密度函数（`gfit`、`gcfit`）、次要拟合函数或核密度函数（`gfit2`、`gcfit2`）、置信限（`confidence2`、`gconfidence`、`gcconfidence2`、`gcconfidence`）、预测限（`gpredlimit`、`gcpredict`、`gpredictlim`、`gcpredictlim`）、参考线（`greferencelines`）、用于轮廓图和连续图例的三色渐变（`gconramp3cend`、`gconramp3cneutral`、`gconramp3cstart`、`gramp3cend`、`gramp3cneutral`、`gramp3cstart`）、双色渐变（`gconramp2cend`、`gconramp2cstart`、`gramp2cend`、`gramp2cstart`），以及使用 GROUP= 选项的第一组到第十二组观测值（`gcdata1`、`gcdata1`、`gcdata2`、`gcdata2`、...、`gcdata11`、`gcdata11`、`gcdata12`、`gcdata12`）的颜色。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_141_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_141_1.png)

以下步骤对 STATISTICAL 样式进行两项更改：

```sas
proc template;
   define style mycolor;
      parent = styles.statistical;
      class GraphFonts /
         'GraphFootnoteFont' = ("<sans-serif>, <MTsans-serif>",10pt);
      class GraphColors /
         'gcfit' = blue
         'gcfit2' = red;
   end;
run;
```

脚注的默认字体被替换为非斜体字体，用于两条拟合线的对比色被替换为纯蓝色和纯红色。以下步骤展示了同时使用 STATISTICAL 样式和新 MYCOLOR 样式的两个密度估计：

```sas
ods listing style=statistical;

proc sgplot data=sashelp.class;
   title 'Class';
   footnote 'Statistical Style';
   histogram weight;
   density weight / type=normal;
   density weight / type=kernel;
run;
```

```sas
ods listing style=mycolor;
proc sgplot data=sashelp.class;
   title 'Class';
   footnote 'MyColor Style';
   histogram weight;
   density weight / type=normal;
   density weight / type=kernel;
run;
ods listing;
footnote;
```

结果显示在图 3.5 和图 3.6 中。

PROC SGPLOT 使用 GTL 生成用于生成此图的模板。它生成的两条语句如下：

```sas
DensityPlot Weight / LineAttrs=GraphFit normal ()
   LegendLabel="Normal" NAME="DENSITY";
DensityPlot Weight / LineAttrs=GraphFit2 kernel()
   LegendLabel="Kernel" NAME="DENSITY1";
```

默认情况下，PROC SGPLOT 识别到两个 DENSITY 语句生成需要区分的函数，并使用 GraphFit 和 GraphFit2 样式元素来设置线条属性。

STATISTICAL 样式中未定义其他图形样式元素。特别是，未定义样式元素 GraphFit 和 GraphFit2。它们的定义以及许多其他定义位于父级 DEFAULT 样式中。它包含以下两条语句：

```sas
class GraphFit /
   linethickness = 2px
   linestyle = 1
   markersize = 7px
   markersymbol = "circle"
   contrastcolor = GraphColors('gcfit')
   color = GraphColors('gcfit');
```

```sas
class GraphFit2 /
   linethickness = 2px
   linestyle = 4
   markersize = 7px
   markersymbol = "x"
   contrastcolor = GraphColors('gcfit2')
   color = GraphColors('gcfit2');
```

第一个 DENSITYPLOT 语句指定选项 LINEATTRS= 并引用 GraphFit 样式元素。DEFAULT 样式指定 GraphFit 样式元素的定义，且未被 STATISTICAL 样式或 MYCOLOR 样式覆盖。DEFAULT 样式为拟合线设置对比色（线条颜色），如下所示：contrastcolor = GraphColors('gcfit')。使用 GraphColors 中定义的 gcfit 的值。DEFAULT


样式按以下方式设置此颜色：`'gcfit' = cx003178`。STATISTICAL 样式覆盖 DEFAULT 样式定义，并按以下方式设置颜色：`'gcfit' = cx667FA2`。MYCOLOR 样式覆盖 STATISTICAL 样式定义，并按以下方式设置颜色：`'gcfit' = blue`。这就是线条变为蓝色的原因。第二条拟合线变为红色的解释类似。

可以通过以下步骤获得相同的结果：

```
proc template;
   define style mycolor;
      parent = styles.statistical;
      class GraphFonts /
         'GraphFootnoteFont' = ("<sans-serif>, <MTsans-serif>",10pt);
      class GraphFit / contrastcolor = blue;
      class GraphFit2 / contrastcolor = red;
   end;
run;

ods listing style=mycolor;
proc sgplot data=sashelp.class;
   title 'Class';
   footnote 'MyColor Style';
   histogram weight;
   density weight / type=normal;
   density weight / type=kernel;
run;

footnote;
```

这些步骤的结果未显示，但它们与图 3.6 完全匹配。在此例中，MYCOLOR 样式的两个版本完全等效。但是，如果 gcfit 和 gcfit2 颜色在多个位置中使用，则两个版本将不等效。

样式修改的挑战之一是知道要更改什么。以下步骤生成两条线性回归拟合线，一条针对男性，一条针对女性：

```
ods listing style=mycolor;
proc sgplot data=sashelp.class;
   reg yweight x=height / datalabel=name group=sex;
run;

ods listing;
```

此步骤的结果未显示，但它们不受此样式更改的影响。由于两个拟合函数来自 GROUP= 选项，因此控制两组外观的是 GraphData1 和 GraphData2 样式元素，而不是 GraphFit 和 GraphFit2 样式元素。

在本节中，我们看到 STATISTICAL 样式设置颜色，但它不会更改使用这些颜色的样式元素。相反，它依赖于这些样式元素间接从 GraphColor 样式元素获取颜色。同样，GraphFonts 样式元素在 STATISTICAL 样式中定义，并由 DEFAULT 样式在以下等样式元素中使用：

```
class GraphTitleText /
   font = GraphFonts('GraphTitleFont')
   color = GraphColors('gtext');
```

要确切了解样式的定义方式，唯一的方法是使用 PROC TEMPLATE 和 SOURCE 语句来查看它及其父样式。但是，以下步骤显示 DEFAULT 样式（因而也包括 STATISTICAL 样式）的主要图形组件。在某些情况下，添加了关于你可能希望修改样式的方式的注释。在大多数情况下，你应该保持样式不变。但是，如果你确实想更改某些内容，接下来的几节将提供帮助。后续步骤提供关于几种常用于统计工作的其他样式的信息。

## 3.2 ODS 样式修改

本节提供一系列步骤，用于修改 STATISTICAL 样式的离散部分。你可以更改 PARENT= 选项来修改其他样式。

你可以通过修改以下样式定义来修改图表墙或坐标轴界定的背景区域：

```
proc template;
  define style mystyle;
    parent = styles.statistical;
    class GraphWalls /
      linethickness = 1px
      linestyle = 1
      frameborder = on
      contrastcolor = GraphColors('gaxis')
      backgroundcolor = GraphColors('gwalls')
      color = GraphColors('gwalls');
  end;
run;
```

你可以通过修改以下样式定义来修改坐标轴：

```
proc template;
  define style mystyle;
    parent = styles.statistical;
    class GraphAxisLines /
      tickdisplay = "outside"
      linethickness = 1px
      linestyle = 1
      contrastcolor = GraphColors('gaxis')
      color = GraphColors('gaxis');
  end;
run;
```

你可以通过修改以下样式定义来修改网格线：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphGridLines /
         displayopts = "auto"
         linethickness = 1px
         linestyle = 1
         contrastcolor = GraphColors('ggrid')
         color = GraphColors('ggrid');
   end;
run;
```

LAYOUT OVERLAY 语句具有以下选项：xAxisOpts=(GridDisplay=Auto_On) yAxisOpts=(GridDisplay=Auto_On)。GRIDDISPLAY= 的其他值包括 ON 和 OFF。如果你非常喜欢网格，可以通过指定 displayopts = "on" 来修改样式模板，以便在除图表模板中指定了 GridDisplay=Off 的情况外，到处都显示网格。如果你不喜欢网格，则可以通过指定 displayopts = "off" 来修改样式模板，以便在除图表模板中指定了 GridDisplay=On 的情况外，到处都禁止显示网格。网格的线条样式为样式 1，即实线。你可以指定 LineStyle = 2 来获取虚线网格。还有许多其他线条样式可用。

你可以通过修改以下样式定义来修改柱状图、箱线图、椭圆和直方图等填充区域的轮廓属性：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphOutlines /
         linethickness = 1px
         linestyle = 1
         contrastcolor = GraphColors('goutlines')
         color = GraphColors('goutlines');
   end;
run;
```

你可以通过修改以下样式定义来修改边框线，例如图表墙周围的边框和图例边框：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphBorderLines /
         linethickness = 1px
         linestyle = 1
         contrastcolor = GraphColors('gborderlines')
         color = GraphColors('gborderlines');
   end;
run;
```

你可以通过将 LineThickness 设置为 0px 来消除边框。

你可以通过修改以下样式定义来修改参考线：

```
proc template;
    define style mystyle;
        parent = styles.statistical;
        class GraphReference /
            linethickness = 1px
            linestyle = 1
            contrastcolor = GraphColors('greferencelines');
    end;
run;
```

你可以通过修改以下样式定义来修改标题的外观：

```
proc template;
    define style mystyle;
        parent = styles.statistical;
        class GraphTitleText /
            font = GraphFonts('GraphTitleFont')
            color = GraphColors('gtext');
    end;
run;
```

你可以通过修改以下样式定义来修改脚注的外观：

```
proc template;
    define style mystyle;
        parent = styles.statistical;
        class GraphFootnoteText /
            font = GraphFonts('GraphFootnoteFont')
            color = GraphColors('gtext');
    end;
run;
```

你可以通过修改以下样式定义来修改点和线标签：

```
proc template;
    define style mystyle;
        parent = styles.statistical;
        class GraphDataText /
            font = GraphFonts('GraphDataFont')
            color = GraphColors('gtext');
    end;
run;
```

你可以通过修改以下样式定义来修改坐标轴标签和图例标题：

```
proc template;
    define style mystyle;
        parent = styles.statistical;
        class GraphLabelText /
            font = GraphFonts('GraphLabelFont')
            color = GraphColors('glabel');
    end;
run;
```

你可以通过修改以下样式定义来修改刻度和图例值的字体：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphValueText /
         font = GraphFonts('GraphValueFont')
         color = GraphColors('gtext');
   end;
run;
```

你可以通过修改以下样式定义来修改特殊字符的 Unicode 文本：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphUnicodeText /
         font = GraphFonts('GraphUnicodeFont');
   end;
run;
```

你可以通过修改以下样式定义来修改图表背景：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphBackground /
         backgroundcolor = colors('docbg')
         color = colors('docbg');
   end;
run;
```

你可以通过修改以下样式定义来修改 3D 图表的底面：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphFloor /
         backgroundcolor = GraphColors('gfloor')
         color = GraphColors('gfloor');
   end;
run;
```

你可以通过修改以下样式定义来修改图例背景：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphLegendBackground /
         backgroundcolor = GraphColors('glegend')
         color = GraphColors('glegend');
   end;
run;





可以通过修改以下样式定义来修改图例标题的背景：

```
proc template;
  define style mystyle;
    parent = styles.statistical;
    class GraphHeaderBackground /
      backgroundcolor = GraphColors('gheader')
      color = GraphColors('gheader');
  end;
run;
```

可以通过修改以下样式定义来修改未分组数据项的线条、标记和颜色：

```
proc template;
  define style mystyle;
    parent = styles.statistical;
    class GraphDataDefault /
      endcolor = GraphColors('gramp3cend')
      neutralcolor = GraphColors('gramp3cneutral')
      startcolor = GraphColors('gramp3cstart')
      markersize = 7px
      markersymbol = "circle"
      linethickness = 1px
      linestyle = 1
      contrastcolor = GraphColors('gcdata')
      color = GraphColors('gdata');
  end;
run;
```

当使用 GROUP= 选项时，可以通过修改 GraphData1 到 GraphData12 样式定义来修改第 1 组到第 12 组的显示。在以下十二个定义中，定义了七个标记符号、11 种线型和 12 种颜色。随着组数增加，这些样式元素会循环使用。例如，第八组使用 GraphData1 标记符号。如果有超过 12 个组，可以定义其他 GraphData n 样式元素。这将在本节后面讨论。

可以通过修改以下样式定义来修改第 1 组的显示：

```
proc template;
  define style mystyle;
    parent = styles.statistical;
    class GraphData1 /
      markersymbol = "circle"
      linestyle = 1
      contrastcolor = GraphColors('gcdata1')
      color = GraphColors('gdata1');
  end;
run;
```

有关显示 GraphData n 和其他几个样式元素的示例，请参见图 3.7 和图 3.8。

可以通过修改以下样式定义来修改第 2 组的显示：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphData2 /
         markersymbol = "plus"
         linestyle = 4
         contrastcolor = GraphColors('gcdata2')
         color = GraphColors('gdata2');
   end;
run;
```

可以通过修改以下样式定义来修改第 3 组的显示：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphData3 /
         markersymbol = "x"
         linestyle = 8
         contrastcolor = GraphColors('gcdata3')
         color = GraphColors('gdata3');
   end;
run;
```

可以通过修改以下样式定义来修改第 4 组的显示：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphData4 /
         markersymbol = "triangle"
         linestyle = 5
         contrastcolor = GraphColors('gcdata4')
         color = GraphColors('gdata4');
   end;
run;
```

可以通过修改以下样式定义来修改第 5 组的显示：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphData5 /
         markersymbol = "square"
         linestyle = 14
         contrastcolor = GraphColors('gcdata5')
         color = GraphColors('gdata5');
   end;
run;
```

可以通过修改以下样式定义来修改第 6 组的显示：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphData6 /
         markersymbol = "asterisk"
         linestyle = 26
         contrastcolor = GraphColors('gcdata6')
         color = GraphColors('gdata6');
   end;
run;
```

可以通过修改以下样式定义来修改第 7 组的显示：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphData7 /
         markersymbol = "diamond"
         linestyle = 15
         contrastcolor = GraphColors('gcdata7')
         color = GraphColors('gdata7');
   end;
run;
```

可以通过修改以下样式定义来修改第 8 组的显示：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphData8 /
         linestyle = 20
         contrastcolor = GraphColors('gcdata8')
         color = GraphColors('gdata8');
   end;
run;
```

可以通过修改以下样式定义来修改第 9 组的显示：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphData9 /
         linestyle = 41
         contrastcolor = GraphColors('gcdata9')
         color = GraphColors('gdata9');
   end;
run;
```

可以通过修改以下样式定义来修改第 10 组的显示：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphData10 /
         linestyle = 42
         contrastcolor = GraphColors('gcdata10')
         color = GraphColors('gdata10');
   end;
run;
```

可以通过修改以下样式定义来修改第 11 组的显示：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphData11 /
         linestyle = 2
         contrastcolor = GraphColors('gcdata11')
         color = GraphColors('gdata11');
   end;
run;
```

可以通过修改以下样式定义来修改第 12 组的显示：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphData12 /
         contrastcolor = GraphColors('gcdata12')
         color = GraphColors('gdata12');
   end;
run;
```

可以通过修改以下样式定义来修改双色渐变，该渐变用于带有连续颜色响应的渐变轮廓、曲面、标记和数据标签：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class TwoColorRamp /
         endcolor = GraphColors('gramp2cend')
         startcolor = GraphColors('gramp2cstart');
   end;
run;
```

可以通过修改以下样式定义来修改三色渐变，该渐变用于带有连续颜色响应的渐变轮廓、曲面、标记和数据标签：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class ThreeColorRamp /
         endcolor = GraphColors('gramp3cend')
         neutralcolor = GraphColors('gramp3cneutral')
         startcolor = GraphColors('gramp3cstart');
   end;
run;
```

可以通过修改以下样式定义来修改替代三色渐变，该渐变用于带有分段范围颜色响应的线条轮廓、标记和数据标签：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class ThreeColorAltRamp /
         endcolor = GraphColors('gconramp3cend')
         neutralcolor = GraphColors('gconramp3cneutral')
         startcolor = GraphColors('gconramp3cstart');
   end;
run;
```

可以通过修改以下样式定义来修改异常值的属性：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphOutlier /
         linethickness = 2px
         linestyle = 42
         markersize = 7px
         markersymbol = "circle"
         contrastcolor = GraphColors('gcoutlier')
         color = GraphColors('goutlier');
   end;
run;
```

可以通过修改以下样式定义来修改主拟合函数：

```
proc template;
  define style mystyle;
    parent = styles.statistical;
    class GraphFit /
      linethickness = 2px
      linesize = 1
      markersize = 7px
      markersymbol = "circle"
      contrastcolor = GraphColors('gcfit')
      color = GraphColors('gfit');
  end;
run;
```

可以通过修改以下样式定义来修改次要拟合函数：

```
proc template;
  define style mystyle;
    parent = styles.statistical;
    class GraphFit2 /
      linethickness = 2px
      linesize = 4
      markersize = 7px
      markersymbol = "X"
      contrastcolor = GraphColors('gcfit2')
      color = GraphColors('gfit2');
  end;
run;
```

可以通过修改以下样式定义来修改主拟合置信区间：

```
proc template;
  define style mystyle;
    parent = styles.statistical;
    class GraphConfidence /
      linethickness = 1px
      linesize = 1
      markersize = 7px
      markersymbol = "triangle"
      contrastcolor = GraphColors('gcconfidence')
      color = GraphColors('gconfidence');
  end;
run;




可以通过修改以下样式定义来修改二次拟合置信区间：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphConfidence2 /
         linethickness = 1px
         linesize = 4
         markersize = 7px
         markersymbol = "diamond"
         contrastcolor = GraphColors ('gcconfidence2')
         color = GraphColors ('gconfidence2');
   end;
run;
```

可以通过修改以下样式定义来修改预测线：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphPrediction /
         linethickness = 2px
         linesize = 4
         markersize = 7px
         markersymbol = "plus"
         contrastcolor = GraphColors ('gcpredict')
         color = GraphColors ('gpredict');
   end;
run;
```

可以通过修改以下样式定义来修改预测限：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphPredictionLimits /
         linethickness = 1px
         linesize = 2
         markersize = 7px
         markersymbol = "chain"
         contrastcolor = GraphColors ('gcpredictlim')
         color = GraphColors ('gpredictlim');
   end;
run;
```

可以通过修改以下样式定义来修改误差线或误差条填充：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphError /
         linethickness = 1px
         linesize = 1
         markersize = 7px
         markersymbol = "asterisk"
         contrastcolor = GraphColors('cgerror')
         color = GraphColors('gerror');
   end;
run;
```

可以通过修改以下样式定义来修改箱线图的显示选项：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphBox /
         capstyle = "serif"
         connect = "mean"
         displayopts = "fill caps median mean outliers";
   end;
run;
```

可以通过修改以下样式定义来修改箱线图中位数的显示：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphBoxMedian /
         linestyle = 1
         linethickness = 1px
         contrastcolor = GraphColors('gcdata');
   end;
run;
```

可以通过修改以下样式定义来修改箱线图均值的显示：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphBoxMean /
         markersize = 9px
         markersymbol = "diamond"
         contrastcolor = GraphColors('gcdata');
   end;
run;
```

可以通过修改以下样式定义来修改箱线图须线的显示：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphBoxWhisker /
         linestyle = 1
         linethickness = 1px
         contrastcolor = GraphColors('gcdata');
   end;
run;
```

可以通过修改以下样式定义来修改直方图的组成：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphHistogram /
         displayopts = "fill outline";
   end;
run;
```

可以通过修改以下样式定义来修改椭圆：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphEllipse /
         displayopts = "outline";
   end;
run;
```

可以通过修改以下样式定义来修改带图：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphBand /
         displayopts = "fill";
   end;
run;
```

可以通过修改以下样式定义来修改等高线图：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphContour /
         displayopts = "LabeledLineGradient";
   end;
run;
```

可以通过修改以下样式定义来修改块图：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphBlock /
         color = GraphColors('gblock');
   end;
run;
```

可以通过修改以下样式定义来修改替代块图的显示：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphAltBlock /
         color = GraphColors('gablock');
   end;
run;
```

可以通过修改以下样式定义来修改注释线：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphAnnoLine /
         linestyle = 1
         linethickness = 2px
         contrastcolor = GraphColors('gcdata');
   end;
run;
```

可以通过修改以下样式定义来修改注释文本：

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphAnnoText /
         font = GraphFonts('GraphAnnoFont')
         color = GraphColors('gtext');
   end;
run;
```

可以通过修改以下样式规范来修改注释形状：

```
proc template;
   define style mystyle;
      class GraphAnnoShape /
         markersize = 12px
         markersymbol = "starfilled"
         linethickness = 2px
         linestyle = 1
         contrastcolor = GraphColors('gcdata')
         color = GraphColors('gdata');
      parent = styles.statistical;
   end;
run;
```

DEFAULT 样式包含其他图形样式元素以及许多非图形样式元素。您可以将 PROC TEMPLATE 与 SOURCE 语句一起使用以查看所有元素。在大多数方面，STATISTICAL、LISTING 和 ANALYSIS 样式与 DEFAULT 样式相似，但它们使用不同的颜色和字体。RTF 样式使用不同的字体和少量不同的颜色。

## 3.3 颜色和分组

本节讨论并显示颜色、GraphData_n_ 样式元素，以及如何在分组数据的图形中使用它们来显示颜色。

JOURNAL 样式是一种非颜色样式，专为用于黑白媒体（例如期刊和非彩色打印机）而设计。因此，其组颜色均为灰色的不同深浅。当红、绿、蓝分量均设置为 '00' 时，颜色为黑色；当它们均设置为 FF 时，颜色为白色；当它们以其他方式全部相同时，颜色为灰色的某个深浅。JOURNAL 样式的组颜色为：'gdata1' = CXbfbfbf，'gdata2' = CX828282，'gdata3' = CX595959，'gdata4' = CX303030，'gdata5' = CXcfcfcf，'gdata6' = CXc1c1c1，'gdata7' = CXababab，'gdata8' = CX969696，'gdata9' = CX6e6e6e，'gdata10' = CX454545，'gdata11' = CXe1e1e1，'gdata12' = CX080808，其对比颜色均为黑色 (cx000000)。JOURNAL 样式还重新定义了所有 GraphData_n_ 样式元素，使每个元素都具有不同的符号。回顾 DEFAULT 样式，并非所有 GraphData_n_ 样式元素都定义了标记。JOURNAL 样式的部分内容如下：

```
style GraphData1 from GraphData1 /
   markersymbol = "circle";
style GraphData2 from GraphData2 /
   markersymbol = "plus";
.
.
.
style GraphData12 from GraphData12 /
   markersymbol = "tack";
```

JOURNAL2 样式的完整定义如下：

```
define style Styles.Journal2;
   parent = styles.journal;
   style GraphHistogram from GraphComponent /
      displayopts = "outline";
   style GraphEllipse from GraphComponent /
      displayopts = "outline";
   style GraphBand from GraphComponent /
      displayopts = "outline";
   style GraphBox from GraphComponent /
      displayopts = "caps median mean outliers"
      connect = "mean"
      capstyle = "serif";
end;
```

它继承自 JOURNAL 样式，而 JOURNAL 样式继承自 DEFAULT 样式。它与 JOURNAL 样式的不同之处在于，JOURNAL2 样式仅为 JOURNAL 样式中填充的区域提供轮廓。

您可以使用以下程序查看 DEFAULT 样式中多个样式元素的颜色和其他属性：

```
proc format;
   value vf 5 = 'GraphValueText';
run;

data x;
   array y[20] y0 - y19;
   do x = 1 to 20; y[x] = x - 0.5; end;
   do x = 0 to 10 by 5; output; end;
   label y0 = 'GraphLabelText' x = 'GraphLabelText';
   format x y0 vf.;
run;
```




### 图 3.7 DEFAULT 样式中样式元素的属性

![](img/73fc1b1d55e23d32ddfff31af7aa2858_160_0.png)

```
%macro 1(i1, i1);
reg y&xi x=x / lineattrs=&i1 markerattrs=&i1 curvelabel= " &i1"
curvelabelpos=max;
%mend;

ods listing style=default;
proc sgplot noautolegend;
title "GraphTitleText";
%macro d; %do i = 1 %to 12;
reg y=y&eval(19-&i) x=x / lineattrs=GraphData&i markerattrs=GraphData&i
curvelabel= " GraphData&i" curvelabelpos=max;
%end; %mend; %d
%i(19, GraphDataDefault)
%i( 6, GraphFit)
%i( 5, GraphFit2)
%i( 4, GraphPredictionLimits)
%i( 3, GraphConfidence)
%i( 2, GraphGridLines)
%i( 1, GraphOutlier)
%i( 0, GraphReference)
xaxis values=(0 5 10);
run;
```

图 3.7 中的结果显示了 DEFAULT 样式中多个元素的属性。请注意，GraphData1 到 GraphData7 样式元素定义了标记符号。样式元素 GraphData8 到 GraphData12 使用 GraphDataDefault 样式元素中的默认圆圈。但是，如果指定了 GROUP= 变量，则标记符号会循环，组 8 显示圆圈，组 9 显示加号，依此类推。这将在下一个示例中进一步说明。

### 图 3.8 组中标记和线以不同周期循环

![](img/73fc1b1d55e23d32ddfff31af7aa2858_161_0.png)

当存在组或分类变量时，用于区分组的颜色、标记和线条是从样式中定义的 GraphData 元素派生的。在 DEFAULT 样式中，这些元素是 GraphData1 到 GraphData12。尽管 DEFAULT 样式中只定义了十二个 GraphData 样式元素，但可以有任意数量的组。以下步骤创建包含 40 个组的数据集，每组显示一条线，并生成图 3.8：

```
data x;
do y = 40 to 1 by -1;
   group = 'Group' || put (41 - y, 2.);
   do x = 0 to 10 by 5;
      if x = 10 then do; z = 11; l = group; end;
      else       do; z = .;  l = ' ' ; end;
      output;
   end;
end;
run;
```

```
proc sgplot data=x;
   title 'Colors, Markers, Line Patterns for Groups';
   series y=y x=x / group=group markers;
   scatter y=y x=x / group=group markerchar=1;
run;

ods listing;
```

图 3.8 中的颜色、标记和线型以循环方式重复。图 3.7 中的 GraphData1 – GraphData8 线与图 3.8 中的 Group1 – Group8 线完全匹配。之后，由于分组样式定义的循环构造，存在差异。这将在下一部分说明。

DEFAULT 样式仅在 GraphData1 到 GraphData7 中定义标记符号。这七个标记是：圆圈、加号、X、三角形、正方形、星号和菱形。在图 3.7 的显式样式引用中，实际符号（当未指定符号时）是圆圈。这就是你看到的 GraphData8 到 GraphData12 的情况。在图 3.8 中，带有组变量时，符号会以循环方式重复。因此，Group1、Group8、Group15 等全都是圆圈。同样，Group2、Group9、Group16 等全都是加号。DEFAULT 样式为 GraphData1 到 GraphData11 定义了 11 种不同的线型：1、4、8、5、14、26、15、20、41、42 和 2。因此，Group1、Group12、Group23 等都具有相同的线型，即实线。同样，Group2、Group13、Group24 等都具有线型 4。有十二种不同的颜色，因此 Group1、Group13、Group25 等都具有相同的颜色。总体而言，在任何组合重复之前，共有 12 × 11 × 7 = 924 种颜色/线/标记组合。您可以使用 ModStyle SAS 自动调用宏（参见第 145 页的“全颜色样式”部分）来方便地更改这些样式属性。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_163_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_163_1.png)

## 3.4 全颜色样式

一组特定的样式元素允许您修改图中观测值组的区分方式。这些是 GraphData 样式元素（GraphData1 到 GraphData12）。在大多数情况下，通过 ModStyle SAS 自动调用宏修改这些元素比直接修改样式更容易。1 第一个示例说明了使用此宏。

许多样式旨在生成彩色图，即使将图发送到黑白打印机，您也可以区分线条、函数和观测值组。因此，线条和标记不仅在颜色上不同，而且在模式和符号上也不同。您可以使用 ModStyle 自动调用宏，通过修改父样式并重新排序 GraphData 样式元素中的颜色、线型和标记符号来创建新样式（例如，STATCOLOR）。

当您仅指定父样式和新样式名称，并对所有其他选项使用默认值时，ModStyle 宏会创建一个仅使用颜色来区分组的新样式。后续组中的线条和标记与第一组中的线条和标记匹配。以下示例创建一个包含两个组的图，首先使用 STATISTICAL 样式，然后使用通过 ModStyle 宏默认使用创建的仅颜色样式：

```
proc transreg data=sashelp.class;
model identity(weight) = class(sex / zero=none) | identity(height);
run;
```

```
%modstyle(parent=statistical, name=StatColor)
```

```
ods listing style=StatColor;
```

```
proc transreg data=sashelp.class;
model identity(weight) = class(sex / zero=none) | identity(height);
run;
```

1 ModStyle 宏由 SAS 的 Bob Derr 编写，有关信息可在 Kuhfeld (2009) 中找到。

### 图 3.11 性别样式

![](img/73fc1b1d55e23d32ddfff31af7aa2858_164_0.png)

### 图 3.12 临时样式

![](img/73fc1b1d55e23d32ddfff31af7aa2858_164_1.png)

使用 STATISTICAL 样式的图显示在图 3.9 中，使用新样式的图显示在图 3.10 中。在两个图中，女性均由蓝色圆圈和蓝色实线表示。在第一个图中，男性由红色加号和红色虚线表示，而在第二个图中，男性和女性组仅在颜色上有所不同。

## 3.5 针对组的临时样式修改

样式是通用的；它们不是为具有常见颜色关联的特定类型数据而设计的，例如蓝色与男性。以下步骤修改 STATISTICAL 样式的线型、标记和颜色，并创建一个新样式，其中男性的点显示为蓝色：

```
*modstyle(parent=statistical, name=GenderStyle, type=CLM,
colors=red blue, fillcolors=red blue,
markers=plus circle, linestyles=solid solid)
```

第一组（女性，因为 F 在 M 之前）的颜色设置为红色，第二组的颜色设置为蓝色。2 COLORS= 选项控制线条和标记颜色，FILLCOLORS= 选项控制置信限的颜色。由于应用了透明度，预测和置信限的实际颜色较浅。女性的标记是加号，男性的标记是圆圈。两组的线型均为实线。TYPE=CLM 选项指定颜色 C、线条 L 和标记 M 同时变化。以下步骤使用新样式并创建图 3.11：

```
ods listing style=GenderStyle;
proc transreg data=sashelp.class;
   model identity(weight) = class(sex / zero=none) | identity(height) ;
run;
```

2 此示例使用 PROC TRANSREG，它将 CLASS 变量的级别按字母顺序排序（先 F 后 M）。PROC SGPLOT 用户需要对数据集进行排序，以确保 F 在 M 之前。

以下步骤修改 STATISTICAL 样式的线型、标记和颜色，创建一个新样式，并使用它来创建图 3.12：

```
%modstyle(parent=statistical, name=GenderStyle, type=CIM,
colors=GraphColors("gcdata1") GraphColors("gcdata2")
green cx543005 cx9D3CD8 cx7F8FE1 cx2597FF cxa26084
cxd17800 cx47A82A cx3B8E3F cx9F9DA0 magenta, cxa26084
fillcolors=colors,
linestyles=Solid ShortDash MediumDash LongDash MediumDashShortDash
DashDashDot DashDotDot Dash LongDashShortDash Dash Dot
ThinDot ShortDashDot MediumDashDotDot,
markers=ArrowDown Asterisk Circle CircleFilled Diamond
DiamondFilled GreaterThan Hash HomeDown Ibeam Plus
Square SquareFilled Star StarFilled Tack Tilde
Triangle TriangleFilled Union X Y Z)
ods listing style=GenderStyle;
proc transreg data=sashelp.class;
model identity(weight) = class(sex / zero=none) | identity(height);
run;
```

更改的样式元素多于图中显示的元素。但是，本示例中的 ModStyle 宏选项说明了您在更改 GraphData n 元素时拥有的某些灵活性。您可以按名称或 cxrrggbb 值指定颜色，也可以使用样式中预定义的颜色。当您希望填充颜色与 COLORS= 选项中指定的颜色匹配时，可以指定 FILLCOLORS=COLORS。有多种不同的线型和标记可供您使用。





![](img/73fc1b1d55e23d32ddfff31af7aa2858_166_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_166_1.png)

## 3.6 生存图中的颜色更改

第 175 页的“条件模板逻辑”一节讨论了通过更改三个 ENTRYTITLE 语句将生存估计图的标题更改为“Kaplan-Meier Plot”。本节假设已进行该更改。以下示例使用 PROC LIFETEST 生成带有风险中受试者数量和多个生存曲线比较的生存图：

```
proc format;
   value risk 1='ALL' 2='AML-Low Risk' 3='AML-High Risk';
run;

data BMT;
   input Group T Status @@;
   format Group risk.;
   label T='Disease Free Time';
   datalines;
1 2081 0 1 1602 0 1 1496 0 1 1462 0 1 1433 0
1 1377 0 1 1330 0 1 996 0 1 226 0 1 1199 0
... more lines ...

3 113 1 3 363 1
;

proc lifetest data=BMT plots=survival(atrisk=0 to 2500 by 500);
   time T * Status(0);
   strata Group / test=logrank adjust=sidak;
run;
```

结果显示在图 3.13 中。

以下步骤使用 ModStyle 宏将生存曲线的颜色更改为纯蓝色、红色和绿色，并重新生成图表：

```
%modstyle(parent=statistical, name=SurvivalStyle,
colors=blue red green)
ods listing style=SurvivalStyle;
proc lifetest data=BMT plots=survival(atrisk=0 to 2500 by 500);
time T * Status(0);
strata Group / test=logrank adjust=sidak;
run;
```

结果显示在图 3.14 中。

## 3.7 直接样式修改

本示例直接修改样式模板。首先使用 PROC TEMPLATE 显示要更改的样式：

```
proc template;
source styles.statistical;
run;
```

结果的前两行如下：

```
define style Styles.Statistical;
parent = styles.default;
```

STATISTICAL 样式从 DEFAULT 样式继承了许多元素。前面的行之后是许多行，指定了父级 DEFAULT 样式与 STATISTICAL 样式之间的差异。要更完整地了解 STATISTICAL 样式的定义，还需要查看其父级，如下所示：

```
proc template;
source styles.default;
run;
```

结果的一小部分如下：

```
class GraphColors
'gcdata' = cx000000
'gdata' = cxB9CFE7
...
'gcdata1' = cx2A25D9
...
'gcdata1' = cx7C95CA;
...
```

```
class GraphDataDefault /
   endcolor = GraphColors('gramp3cend')
   neutralcolor = GraphColors('gramp3cneutral')
   startcolor = GraphColors('gramp3cstart')
   markersize = 7px
   markersymbol = "circle"
   linethickness = 1px
   linestyle = 1
   contrastcolor = GraphColors('gcdata')
   color = GraphColors('gdata');
class GraphData1 /
   markersymbol = "circle"
   linestyle = 1
   contrastcolor = GraphColors('gcdata1')
   color = GraphColors('gdata1');
class GraphData2 /
   markersymbol = "plus"
   linestyle = 4
   contrastcolor = GraphColors('gcdata2')
   color = GraphColors('gdata2');
...
```

前面结果中显示的样式元素未直接在 STATISTICAL 样式中指定，因此来自父级 DEFAULT 样式。GraphDataDefault 类定义默认标记、标记大小、线型、线宽、标记和线颜色以及其他颜色。GraphData1 和 GraphData2 类定义前两组的默认外观。可以按以下方式将十六进制颜色转换为十进制：

```
data x;
input cx $2. (Red Green Blue) (hex2.);
datalines;
cx2A25D9
cx7C95CA
;
proc print;
run;
```

结果显示在图 3.15 中。（或者，可以使用 PROC PRINT 和语句 format red green blue hex2 将十进制转换为十六进制。）

### 图 3.15 样式中的颜色

| 观测值 | cx | 红色 | 绿色 | 蓝色 |
|---|---|---|---|---|
| 1 | cx2A25D9 | 42 | 37 | 217 |
| 2 | cx7C95CA | 124 | 149 | 202 |

可以看出，两种颜色都以蓝色分量为主。第一个值（应用于填充区域的颜色）是更纯正的蓝色；对比色（应用于标记和线条）来自其他颜色的贡献更大。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_169_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_169_1.png)

可以创建一个新样式来更改样式元素的某些方面。例如，以下语句更改 GraphDataDefault 样式元素：

```
proc template;
   define style = Styles.MyStyle;
      parent = Styles.statistical;
      class GraphDataDefault /
         endcolor = GraphColors('gramp3cend')
         neutralcolor = GraphColors('gramp3cneutral')
         startcolor = GraphColors('gramp3cstart')
         markersize = 7px
         markersymbol = "square"
         linethickness = 1px
         linestyle = 1
         contrastcolor = blue
         color = cyan;
   end;
run;
```

以下步骤使用 LISTING 目标中的旧样式和新样式：

```
ods graphics on;
   ods listing style=statistical;

   proc transreg data=sashelp.class;
      model identity(weight) = pbspline(height) ;
   run;

   ods listing style=MyStyle;

   proc transreg data=sashelp.class;
      model identity(weight) = pbspline(height) ;
   run;
```

结果显示在图 3.16 和图 3.17 中。可以在图中看到，样式更改会影响标记形状和颜色。虽然可以进行任何想要的样式更改，但请注意，此类临时更改可能与样式中的其他颜色和元素不协调。例如，颜色可能会冲突，标记和线型可能会重复。

## 3.8 参考文献

Kuhfeld, W. F. (2009), “在 SAS 9.2 中修改 ODS 统计图形模板,” http://support.sas.com/rnd/app/papers/modtmplt.pdf.

# 第 4 章

## 图形模板修改

### 目录

| 节 | 标题 | 页码 |
|---|---|---|
| 4.1 | 动态变量和图形模板修改 | 153 |
| 4.2 | 更改标题和轴标签 | 159 |
| 4.3 | 更改由动态变量设置的标题和轴标签 | 162 |
| 4.4 | 修改颜色、线条、标记、轴和参考线 | 167 |
| 4.5 | 图例 | 170 |
| 4.6 | 栅格布局和面板 | 173 |
| 4.7 | 条件模板逻辑 | 175 |
| 4.8 | 分组显示 | 179 |
| 4.9 | BY 组 | 183 |
| 4.10 | 参考文献 | 185 |

本章解释如何修改 SAS 提供的模板。

## 4.1 动态变量和图形模板修改

本节以及本书其余部分中的许多其他部分，将探讨 SAS 提供的一些图形模板，展示它们的共同点和不同点，并展示修改它们的方法，从而允许你自定义 SAS 生成的图形。了解如何自定义 SAS 生成的图形也有助于你在编写自己的模板时学习 GTL 的相关方面。首先讨论的几个模板之所以被选中，是因为它们较小，并为模板修改提供了互补的见解。SAS 提供的大多数模板比这些更复杂。

SAS 为统计过程提供的默认模板通常冗长且复杂，因为它们为 ODS Graphics 提供了关于图形构建的全面详细信息。它们包含之前示例中看到的许多相同语句。但是，它们通常包含之前示例中未出现的语句。编写自己的模板时通常不需要某些语句，但它们对于 SAS 提供的模板很重要。本节重点介绍 DYNAMIC 语句，并还介绍 NOTES 和 LINEPARM 语句。

本书其余部分假设以下语句生效：

```
ods path (prepend) work.templat(update);
ods graphics on;
ods trace on;
```

ODS PATH 语句将修改后的模板存储在 SAS WORK 库中，以便在 SAS 会话结束时将其删除。ODS GRAPHICS 语句启用 ODS 图形，以便分析过程自动生成图形。ODS TRACE 语句启用 ODS 跟踪输出，以便在 SAS 日志中显示有关每个图形和表（包括图形或表名称和模板名称）的信息。

以下模板是 SAS 为统计过程提供的最简单的图形模板之一：

```
define statgraph Stat.MDS.Graphics.Fit;
  notes "MDS Fit Plot";
  dynamic head;
  begingraph / designheight=defaultdesignheight;
    entrytitle HEAD;
    layout overlayequated / equatetype=square;
      scatterplot y=FITDIST x=FITDIST / markerattrs=(size=5px);
      lineparm slope=1 x=0 y=0 / extend=true lineattrs=GRAPHREFERENCE;
    endlayout;
  endgraph;
end;
```

此模板由 SAS 为 MDS 过程提供，它创建两个变量 FitData 和 FitDist 的散点图，并附带一条通过原点的对角参考线。NOTES 语句解释模板的用途，不影响图形的任何方面。DYNAMIC 语句提供一个动态变量 Head，该变量未由过程设置，用于在过程运行时自定义模板。这类似于之前示例中使用的 MVAR 和 NMVAR 语句。在之前的示例中，你指定 MVAR 或 NMVAR 语句，然后设置宏变量供模板在过程运行时使用。在 SAS 提供的模板中，使用 DYNAMIC 语句时，SAS 过程会设置动态变量供模板在过程运行时使用。如果条目标题是常量，则会直接在模板中指定。它未直接设置，因为它可能因分析性质而异。

包含图形的框是正方形，因为 BEGINGRAPH 语句上的选项 DESIGNWIDTH=DEFAULTDESIGNHEIGHT 将设计宽度设置为默认设计高度。LAYOUT OVERLAYEQUATED 语句连同选项 EQUATETYPE=SQUARE 生成一个正方形图，其中轴被等比例设置，因此一个轴上的一个厘米表示的数据范围与另一个轴上的一个厘米相同。图形标题由动态变量 Head 的运行时求值提供。此图包含数百甚至数千个点并不罕见，因此指定了五像素标记，这比大多数样式中默认使用的七像素标记更小。

LINEPARM 语句绘制对角参考线，该线显示完美拟合线。选项 X=0 和 Y=0 指定线上一点的坐标，选项 SLOPE= 指定斜率。斜率为 1 提供一条对角线。这些参数的值可以是常量，



动态变量，或宏变量。选项 EXTEND=TRUE 将线条绘制到坐标轴上，忽略任何偏移区域。LINEATTRS= 选项指定 GraphReference 样式元素，以便线条与 REFERENCELINE 语句绘制的默认参考线具有相同的样式。请注意，线条是在散点图之后绘制的，因为其语句位于最后。如果语句顺序相反，大多数或全部线条将在大型分析中被遮挡。

以下语句显示了另一个较简单的模板定义——PROC KDE 中可用的散点图定义：

```
proc template;
   define statgraph Stat.KDE.Graphics.ScatterPlot;
      dynamic _VAR1NAME _VAR1LABEL _VAR2NAME _VAR2LABEL;
      BeginGraph;
         EntryTitle "Distribution of " _VAR1NAME " by " _VAR2NAME;
         layout Overlay / xaxisopts=(offsetmin=0.05 offsetmax=0.05)
            yaxisopts=(offsetmin=0.05 offsetmax=0.05) ;
            ScatterPlot x=x y=y / markerattrs=GRAPHDATADEFAULT;
         EndLayout;
      EndGraph;
   end;
run;
```

已添加 PROC TEMPLATE 和 RUN 语句，以展示如果要修改模板，应如何编译该模板。

DYNAMIC 语句指定四个动态变量。动态变量 _Var1Name 和 _Var2Name 分别包含 X 和 Y 变量的名称。动态变量 _Var1Label 和 _Var2Label 包含标签。名称用于标题中。标签未在任何地方使用，但您可以修改模板以使用它们。

修改模板有两种方法，下面均有示例。首先，您可能希望修改模板以供其编写所用的过程（PROC KDE）使用。方法是修改并编译模板，然后运行过程以使用修改后的模板。或者，您可能希望使用 PROC SGRENDER 在过程之外使用该模板。

以下步骤使用 PROC KDE 和一个修改后的模板，该模板使用变量标签而非变量名称：

```
proc template;
   define statgraph Stat.KDE.Graphics.ScatterPlot;
      dynamic _VAR1NAME _VAR1LABEL _VAR2NAME _VAR2LABEL;
      BeginGraph;
         EntryTitle "Distribution of " _VAR1LABEL " by " _VAR2LABEL;
         layout Overlay / xaxisopts=(offsetmin=0.05 offsetmax=0.05)
            yaxisopts=(offsetmin=0.05 offsetmax=0.05) ;
            ScatterPlot x=x y=y / markerattrs=GRAPHDATADEFAULT;
         EndLayout;
      EndGraph;
   end;
run;
```

![](img/73fc1b1d55e23d32ddfff31af7aa2858_174_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_174_1.png)

```
proc kde data=sashelp.class;
bivar height weight / plots=scatter;
label height = 'Height in Inches' weight = 'Weight in Pounds';
run;
```

结果显示在图 4.1 中。此模板修改非常简单直接。包含变量标签的动态变量在条目标题中用于替代包含变量名称的动态变量。

以下步骤修改原始模板，以便在 PROC KDE 之外使用，但使用的是由 PROC KDE 用于生成图表的数据对象所创建的数据集：

```
proc template;
define statgraph Stat.KDE.Graphics.ScatterPlot;
dynamic _VAR1NAME _VAR1LABEL _VAR2NAME _VAR2LABEL;
BeginGraph;
EntryTitle _VAR1NAME " by " _VAR2NAME;
layout Overlay / xaxisopts=(offsetmin=0.05 offsetmax=0.05)
yaxisopts=(offsetmin=0.05 offsetmax=0.05)
ScatterPlot x=X y=Y / markerattrs=GRAPHDATADEFAULT;
EndLayout;
EndGraph;
end;
run;
```

```
ods graphics on;
proc kde data=sashelp.class;
ods output scatterplot=sp;
bivar height weight / plots=scatter;
run;
```

```
proc sgrender data=sp template=Stat.KDE.Graphics.ScatterPlot;
dynamic _VAR1NAME='Student Height' _VAR2NAME='Student Weight';
run;
```

![](img/73fc1b1d55e23d32ddfff31af7aa2858_175_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_175_1.png)

结果显示在图 4.2 中。PROC KDE 中的 ODS OUTPUT 语句将 PROC KDE 创建并用于生成图表的数据对象输出到 SAS 数据集中。然后，该数据集连同修改后的模板一起作为输入提供给 PROC SGRENDER。原始模板同样可以轻松使用。PROC SGRENDER 的此用法与之前看到的用法不同，因为此模板包含动态变量。必须在 PROC SGRENDER 中提供 DYNAMIC 语句以设置动态变量的值。请注意，模板中提到的所有动态变量都不需要设置。只需设置需要的变量即可。在此示例中，即两个变量名称。这两个动态变量的值出现在标题中。DYNAMIC 语句中指定的值不是有效的 SAS 变量名，但这无关紧要，因为动态变量仅用于提供标题文本。您可以按如下方式修改模板，以便在 PROC KDE 之外使用，但使用原始 Class 数据集：

```
proc template;
   define statgraph Stat.KDE.Graphics.ScatterPlot;
   dynamic _VAR1NAME _VAR1LABEL _VAR2NAME _VAR2LABEL;
   BeginGraph;
      EntryTitle _VAR1NAME " by " _VAR2NAME;
      layout Overlay / xaxisopts=(offsetmin=0.05 offsetmax=0.05)
                       yaxisopts=(offsetmin=0.05 offsetmax=0.05);
      ScatterPlot x=height y=weight / markerattrs=GRAPHDATADEFAULT;
      EndLayout;
   EndGraph;
end;
run;
```

```
proc sgrender data=sashelp.class template=Stat.KDE.Graphics.ScatterPlot;
   dynamic _VAR1NAME='Student Height' _VAR2NAME='Student Weight';
run;
```

结果显示在图 4.3 中。在此步骤中，SCATTERPLOT 语句已修改为指定 X=HEIGHT 和 Y=WEIGHT，而不是原始的 X=X 和 Y=Y。

以下步骤以非常不同的方式修改模板，以便在 PROC KDE 之外使用，但使用原始 Sashelp.Class 数据集：

```
proc template;
   define statgraph Stat.KDE.Graphics.ScatterPlot;
      dynamic _VAR1NAME _VAR1LABEL _VAR2NAME _VAR2LABEL x y;
      BeginGraph;
         EntryTitle _VAR1NAME " by " _VAR2NAME;
         layout Overlay / xaxisopts=(offsetmin=0.05 offsetmax=0.05)
                            yaxisopts=(offsetmin=0.05 offsetmax=0.05);
            ScatterPlot x=X y=Y / markerattrs=GRAPHDATADEFAULT;
         EndLayout;
      EndGraph;
   end;
run;
```

```
proc sgrender data=sashelp.class template=Stat.KDE.Graphics.ScatterPlot;
   dynamic _VAR1NAME='Student Height' _VAR2NAME='Student Weight'
           x='height' y='weight';
run;
```

结果显示在图 4.4 中。原始模板是为两个名为 X 和 Y 的数据对象列编写的。数据集包含两个名为 Height 和 Weight 的变量。您可以通过在模板定义中将 X 和 Y 添加为动态变量，然后在 PROC SGRENDER 步骤的 DYNAMIC 语句中添加 x='height' y='weight'，使此模板与原始数据集配合使用。这比直接更改此模板中的 X= 和 Y= 规范更为复杂。但是，如果这是一个复杂模板，且相同的列在多个位置使用，那么这种方法会更简单。

![](img/73fc1b1d55e23d32ddfff31af7aa2858_177_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_177_1.png)

## 4.2 更改标题和轴标签

此示例展示了如何在非常简单的模板上下文中更改标题和轴标签。以下步骤运行 PROC FACTOR 并生成图 4.5 中显示的特征值（或碎石）图：

```
proc factor data=sashelp.cars plots(unpack)=scree;
run;
```

plots(unpack)=scree 选项单独生成碎石图——即将其从通常作为包含方差解释图的双图面板一部分的位置“解包”出来。

碎石图的 ODS 跟踪输出如下：

```
Name:    ScreePlot
Label:   Scree Plot
Template: Stat.Factor.Graphics.ScreePlot1
Path:    Factor.InitialSolution.ScreeAndVarExp.ScreePlot
```

以下语句显示碎石图的图形模板：

```
proc template;
source Stat.Factor.Graphics.ScreePlot1;
run;
```





The template source statements are as follows:

```
define statgraph Stat.Factor.Graphics.ScreePlot1;
notes "Scree Plot for Extracted Eigenvalues";
BeginGraph / designheight=DefaultDesignHeight;
  Entrytitle "Scree Plot" / border=false;
  layout overlay / yaxisopts=(label="Eigenvalue" gridDisplay=auto_on)
    xaxisopts=(label="Factor" linearopts=(integer=true));
    seriesplot y=EIGENVALUE x=NUMBER / display=ALL;
  endlayout;
EndGraph;
end;
```

BEGINGRAPH 语句上的 DESIGNWIDTH=DEFAULTDESIGNHEIGHT 选项指定包含图形的外框应为正方形，其宽度等于默认图形高度。这会创建一个设计尺寸为 480 像素宽 × 480 像素高的图形。默认设计尺寸为 640 像素宽 × 480 像素高。ENTRYTITLE 语句提供图形标题，在此例中为 "Scree Plot"。BORDER=FALSE 选项指定标题不显示边框。实际上，这是默认行为，因此该选项是不必要的。但是，在 SAS 提供的模板中看到默认规范并不罕见。

The LAYOUT OVERLAY statement provides the label "Eigenvalue" for the vertical or Y axis, provides the label "Factor" for the horizontal or X axis, specifies that grid lines should be produced for the Y axis when the output style favors grids, and specifies that the X axis ticks must be integers. The LINEAROPTS= option is used for options specific to standard axes that depict a linear scaling (as opposed to LOGOPTS=, which is used for log-scale axes).

LAYOUT OVERLAY 语句为垂直轴（Y 轴）提供标签 "Eigenvalue"，为水平轴（X 轴）提供标签 "Factor"，指定当输出样式偏好网格时应为 Y 轴生成网格线，并指定 X 轴刻度必须为整数。LINEAROPTS= 选项用于特定于描绘线性缩放的标准轴的选项（与用于对数刻度轴的 LOGOPTS= 相对）。

The graph is a series plot. The Y axis column in the ODS data object is named EigenValue, and the X axis column in the ODS data object is named NUMBER (the factor number). The standard series plot display is a series of lines, but the DISPLAY=ALL option additionally displays the markers (in this case, circles) for the data values.

该图为系列图。ODS 数据对象中的 Y 轴列名为 EigenValue，X 轴列名为 NUMBER（因子编号）。标准系列图显示为一系列线条，但 DISPLAY=ALL 选项还会显示数据值的标记（在此例中为圆圈）。

Notice that the title and the axis labels are all specified directly as literal character strings in this template. You can change any of them and submit the results to SAS. From then on, until you change or delete your custom template in Work.Templat or until you end your SAS session, you will see your customization whenever you run PROC FACTOR.

请注意，此模板中的标题和轴标签均直接作为字符串指定。您可以更改其中任何一项并将结果提交给 SAS。从那时起，直到您在 Work.Templat 中更改或删除自定义模板，或结束 SAS 会话，每次运行 PROC FACTOR 时都会看到您的自定义内容。

The following example adds a PROC TEMPLATE statement and a RUN statement, changes the title and an axis label, specifies explicit tick values, and removes the grid and the unnecessary BORDER= option.

以下示例添加了 PROC TEMPLATE 语句和 RUN 语句，更改了标题和一个轴标签，指定了显式刻度值，并删除了网格和不必要的 BORDER= 选项。

```
proc template;
  define statgraph Stat.Factor.Graphics.ScreePlot1;
    notes "Scree Plot for Extracted Eigenvalues";
    BeginGraph / designheight=DefaultDesignHeight;
      Entrytitle "Eigenvalue ((=ESC){unicode Lambda} Plot)";
      layout overlay / yaxisopts=(label="Eigenvalue")
        xaxisopts=(label="Factor Number"
          linearopts=(tickvaluelist=(1 2 3 4 5 6 7 8 9 10)));
        seriesplot y=EIGENVALUE x=NUMBER / display=ALL;
      endlayout;
    EndGraph;
  end;
run;
```

The title now contains the Greek letter λ, which is specified as an escape sequence followed by a Unicode specification. The tick value list is specified in full because the GTL does not accept standard SAS shorthand lists. The only output from this step is the following log note:

标题现在包含希腊字母 λ，其指定方式为转义序列后跟 Unicode 规范。刻度值列表完整指定，因为 GTL 不接受标准 SAS 简写列表。此步骤的唯一输出是以下日志注释：

```
NOTE: STATGRAPH 'Stat.Factor.Graphics.ScreePlot1' has been saved to: WORK.TEMPLAT
```

The following step uses the new template to create a scree plot and produces Figure 4.6:

以下步骤使用新模板创建碎石图并生成图 4.6：

```
proc factor data=sashelp.cars plots(unpack)=scree;
run;
```

The following step restores the default template:

以下步骤恢复默认模板：

```
proc template;
delete Stat.Factor.Graphics.ScreePlot1;
run;
```

The only output from this step is the following log note:

此步骤的唯一输出是以下日志注释：

```
NOTE: 'Stat.Factor.Graphics.ScreePlot1' has been deleted from: WORK.TEMPLAT
```

### 图 4.7 默认箱线图

![](img/73fc1b1d55e23d32ddfff31af7aa2858_180_0.png)

### 图 4.8 检查动态变量

![](img/73fc1b1d55e23d32ddfff31af7aa2858_180_1.png)

## 4.3 更改由动态变量设置的标题和轴标签

In the previous example, the title and both axis labels are specified directly as literal strings in the template. In this example, the procedure provides the title and axis labels at run time. The following step uses the GLIMMIX procedure to create the box plot in Figure 4.7:

在前一个示例中，标题和两个轴标签均直接作为字符串在模板中指定。在此示例中，过程在运行时提供标题和轴标签。以下步骤使用 GLIMMIX 过程创建图 4.7 中的箱线图：

```
proc glimmix data=sashelp.class plots=boxplot;
  class sex;
  model height = sex;
run;
```

The trace output for the box plot is as follows:

箱线图的跟踪输出如下：

```
Name: BoxPlot
Label: Residuals by Sex
Template: Stat.Glimmix.Graphics.BoxPlot
Path: Glimmix.Boxplots.BoxPlot
```

The following statements display the graph template for the box plot:

以下语句显示箱线图的图形模板：

```
proc template;
  source Stat.Glimmix.Graphics.BoxPlot;
run;
```

The template source statements are as follows:

模板源语句如下：

```
define statgraph Stat.Glimmix.Graphics.BoxPlot;
  dynamic _TITLE _YVAR _SHORTYLABEL;
  BeginGraph;
    entrytitle _TITLE;
    layout overlay / yaxisopts=(gridDisplay=auto_on shortlabel=_SHORTYLABEL)
    xaxisopts=(discreteopts=(tickvaluefitpolicy=rotatethin)) ;
boxplot y=_YVAR x=LEVEL / labelvar=on datalabel=OUTLABEL
primary=true freq=FREQ;
endlayout;
EndGraph;
end;
```

The procedure uses dynamic variables to provide text strings and option values to the template. In this case, the dynamic variables are a title, a variable name for the Y axis, and a short variable label for the Y axis. Note that dynamic variables cannot provide any arbitrary syntax. For example, they can provide title text and values of options, but not option names, statement names, layout names, and so on.

过程使用动态变量向模板提供文本字符串和选项值。在此例中，动态变量为标题、Y 轴的变量名和 Y 轴的短变量标签。请注意，动态变量不能提供任意语法。例如，它们可以提供标题文本和选项值，但不能提供选项名、语句名、布局名等等。

Axes can have labels and optionally short labels. The label is displayed if there is sufficient space. Otherwise, the short label is used instead. Axis labels (and short labels) can be specified in the template with a literal string, in the template through a dynamic variable, or implicitly. The axis label comes from the first source that provides a value: the LABEL= option in the template (or the SHORTLABEL= option), the data object column label, or the data object column name.

轴可以有标签，也可以有可选的短标签。如果有足够空间，则显示标签。否则，改用短标签。轴标签（及短标签）可以在模板中以字符串指定，可以在模板中通过动态变量指定，也可以隐式指定。轴标签来自第一个提供值的来源：模板中的 LABEL= 选项（或 SHORTLABEL= 选项）、数据对象列标签或数据对象列名。

As a SAS user, you cannot peek into the SAS procedure code to see how the dynamic variables, column names, and column labels are set. However, you can do a bit of detective work to learn about these things. The following steps illustrate one approach:

作为 SAS 用户，您无法查看 SAS 过程代码以了解动态变量、列名和列标签是如何设置的。但是，您可以进行一些侦查工作来了解这些内容。以下步骤说明了一种方法：

```
proc template;
  define statgraph Stat.Glimmix.Graphics.BoxPlot;
    dynamic _TITLE _YVAR _SHORTYLABEL;
    BeginGraph;
      entrytitle _TITLE;
      entrytitle "exists? " eval(exists( _yvar ) " _yvar: " _yvar;
      entrytitle "exists? " eval(exists( _shortylabel))
        "_shortylabel = " _shortylabel;
      layout overlay / yaxisopts=(gridDisplay=auto_on shortlabel=_SHORTYLABEL)
        xaxisopts=(discreteopts=(tickvaluefitpolicy=rotatethin));
      boxplot y=_YVAR x=LEVEL / labelvar=on datalabel=OUTLABEL
        primary=true freq=FREQ;
    endlayout;
  EndGraph;
end;

proc glimmix data=sashelp.class plots=boxplot;
  class sex;
  ods output boxplot=bp;
  model height = sex;
run;

proc contents p;
  ods select position;
run;
```

The graph is displayed in Figure 4.8, and the data object contents are displayed in Figure 4.9. The first graph is unmodified and simply displays the value of the _Title dynamic variable. Following that, this template is temporarily modified by adding two new ENTRYTITLE statements to report on both the existence and the value of two of the dynamic variables. The expression eval( exists( dynamic-variable )) resolves to 1 (for true) when the dynamic variable is set by the procedure and 0 (for false) when it is not set. It is not unusual for a procedure to conditionally set dynamic variables. A specification of option=dynamic is ignored when the dynamic variable does not exist. After the existence information is displayed, the value (if any) is displayed.

图形在图 4.8 中显示，数据对象内容在图 4.9 中显示。第一个图未修改，仅显示 _Title 动态变量的值。随后，通过添加两个新的 ENTRYTITLE 语句临时修改了此模板，以报告两个动态变量的存在性和值。表达式 eval( exists( dynamic-variable )) 在动态变量由过程设置时解析为 1（真），在未设置时解析为 0（假）。过程有条件地设置动态变量并不罕见。当动态变量不存在时，option=dynamic 的规范会被忽略。显示存在性信息后，会显示值（如果有）。

### 图 4.9 数据对象内容

| # | 变量 | 类型 | 长度 | 格式 | 标签 |
|---|---|---|---|---|---|
| 1 | BOX_YVAR_X_LEVEL_DATALABEL_O_Y | Num | 8 | | Residual |
| 2 | BOX_YVAR_X_LEVEL_DATALABEL_O_ST | Char | 10 | | |
| 3 | BOX_YVAR_X_LEVEL_DATALABEL_O_X | Char | 1 | | Sex |
| 4 | BOX_YVAR_X_LEVEL_DATALABEL_O_DL | Num | 8 | BEST8. | Index |
| 5 | Residual | Num | 8 | | |
| 6 | Level | Char | 1 | | Sex |
| 7 | OutLabel | Num | 8 | BEST8. | Index |

Figure 4.8 shows that the Y axis column is Residual and the short X axis label is undefined. The PROC CONTENTS information confirms that the data object has a column called Residual for the Y axis and a column called Level with a label of "Sex" for the X axis. The Y axis column name and the X axis column label become the axis labels. The contents information also displays other columns in the data object.1

图 4.8 显示 Y 轴列为 Residual，短 X 轴标签未定义。PROC CONTENTS 信息确认数据对象有一个名为 Residual 的列用于 Y 轴，以及一个名为 Level 且标签为 "Sex" 的列用于 X 轴。Y 轴列名和 X 轴列标签成为轴标签。内容信息还显示数据对象中的其他列。1

There are a number of ways that you can modify templates beyond simply adding or replacing text. For example, you can use the dynamic variables that are provided in creative ways, such as using the title as a label for the Y axis: yaxisopts=(label=title . . . ).

修改模板的方式不仅限于添加或替换文本。例如，您可以以创造性方式使用提供的动态变量，例如将标题用作 Y 轴的标签：yaxisopts=(label=title . . . )。

1 Data objects come in many varied forms. You should not expect them to be pretty or well organized for display or subsequent processing. Although you can process them in any way you choose, they are designed for input to one or more templates and very little else. On some occasions, extra columns or extra dynamic variables might be created but not used. These represent cases where the procedure writer recognized possibilities for future processing and tried to facilitate them. They might be helpful when they occur, but most data objects or templates do not have such information. This data object has a number of manufactured and verbose names. You often see names like these when the values that are plotted are statistics of some sort or are computed by ODS Graphics.

数据对象有多种多样的形式。您不应指望它们外观美观或组织良好以供显示或后续处理。尽管您可以按任意方式处理它们，但它们主要设计用于输入到一个或多个模板，除此之外用途不大。在某些情况下，可能会创建但未使用额外的列或额外的动态变量。这些代表过程编写者认识到未来处理的可能性并试图促进这些可能性的情况。它们在出现时可能有所帮助，但大多数数据对象或模板不包含此类信息。此数据对象有许多人为生成且冗长的名称。当绘制的值是某种统计量或由 ODS Graphics 计算时，您经常会看到这样的名称。





![](img/73fc1b1d55e23d32ddfff31af7aa2858_183_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_183_1.png)

下一个示例将替换 X 轴标签并添加脚注（使用适合脚注或第二行标题的字体，水平左对齐），两者均通过宏变量实现，如下所示：

```
proc template;
   define statgraph Stat.Glimmix.Graphics.BoxPlot;
      dynamic _TITLE _YVAR _SHORTYLABEL;
      mvar datetag xlabel;
      BeginGraph;
         entrytitle _TITLE;
         entryfootnote halign=left textattrs=graphvaluetext datetag;
         layout overlay / yaxisopts=(gridDisplay=auto_on shortlabel=_SHORTYLABEL)
            xaxisopts=(label=xlabel
            discreteopts=(tickvaluefitpolicy=rotatethin));
         boxplot y=_YVAR x=LEVEL / label=on datalabel=OUTLABEL
            primary=true freq=FREQ;
      endlayout;
   EndGraph;
end;
run;

%let DateTag = Acme 01Apr2008;
%let xlabel = Gender;

proc glimmix data=sashelp.class plots=boxplot;
   class sex;
   ods output boxplot=bp;
   model height = sex;
run;
```

新图表显示在图 4.10 中。

在此示例中，有一个新脚注，其内容来自宏变量 DateTag 的值。DateTag 在 MVAR（宏变量）语句中指定。使用 MVAR 语句时，模板会被编译，并且当过程使用模板时，宏变量的值会被替换。这种方法允许你只需修改并编译一次模板，然后就可以使用宏变量的不同值反复使用该模板，而无需重新编译模板。

当你在 Sasuser.Templat 或其他永久项存储中进行持久更改时，通常使用这种方法。另一种方法是使用以下语句，而无需使用 MVAR 语句：

```
entryfootnote "&datetag";
```

在这种方法中，模板在编译时被编译，宏变量的值在编译时被替换。除非重新编译模板，否则在这种方法中值无法更改。在这种情况下，方法无关紧要，因为模板被编译并立即使用。

X 轴标签通过宏变量 xlabel 设置为 "Gender"。X 轴更改是临时的，因此此类更改通常是临时进行的。

以下步骤恢复默认模板：

```
proc template;
delete Stat.Glimmix.Graphics.BoxPlot;
run;
```

如果你的唯一目标是添加或更改脚注或标题，则有一个更简单的替代机制。SAS 提供了一个新的自动调用宏 %ModTmplt，你可以使用它来实现此目的（Kuhfeld 2009）。该宏在以下示例中使用。

```
title;
footnote 'halign=left textattrs=graphvaluetext "Acme 01Apr2008" ';
%modtmplt(template=Stat.Glimmix.Graphics.BoxPlot, steps=t,
          options=titles noquotes)
footnote;
proc glimmix data=sashelp.class plots=boxplot;
   class sex;
   ods output boxplot=bp;
   model height = sex;
run;
%modtmplt(template=Stat.Glimmix.Graphics.BoxPlot, steps=d)
```

TITLE 语句清除默认标题 "The SAS System"。FOOTNOTE 语句提供脚注，并附带选项，用于将脚注放置在左侧，使用用于值的字体。%ModTmplt 宏修改箱线图模板。只运行一个宏步骤；即模板修改步骤（STEPS=T）。OPTIONS=TITLES 将 SAS 系统标题和脚注（即在 TITLE 和 FOOTNOTE 语句中指定的标题和脚注）添加到现有图表标题和脚注中。OPTIONS=NOQUOTES 将脚注从 FOOTNOTE 语句移动到 ENTRYFOOTNOTE 语句，但不带外部引号。如果你想在 TITLE 或 FOOTNOTE 语句中指定 ENTRYTITLE 或 ENTRYFOOTNOTE 选项，则必须指定此选项。下一个 FOOTNOTE 语句清除脚注，使其仅影响箱线图模板，而不会以其他方式影响分析。PROC GLIMMIX 生成图表。对宏的最后一次调用删除修改后的模板（STEPS=D）。结果显示在图 4.11 中。

## 4.4 修改颜色、线条、标记、轴和参考线

此示例展示了如何更改轴和图表内部（包括线条和标记）。以下模板源出现在第 153 页的“动态变量和图表模板修改”部分中：

```
define statgraph Stat.KDE.Graphics.ScatterPlot;
dynamic _VAR1NAME _VAR1LABEL _VAR2NAME _VAR2LABEL;
BeginGraph;
   EntryTitle "Distribution of " _VAR1NAME " by " _VAR2NAME;
   layout Overlay / xaxisopts=(offsetmin=0.05 offsetmax=0.05)
      yaxisopts=(offsetmin=0.05 offsetmax=0.05);
   ScatterPlot x=X y=Y / markerattrs=GRAPHDATADEFAULT;
   EndLayout;
endGraph;
end;
```

条目标题是常量文本和提供变量名称的动态变量的混合体。过程编写者为你提供了额外的动态变量，用于提供变量标签。此模板还指定了偏移选项。这些选项常用于散点图和其他图表。它们在指定轴的左侧或底部（OFFSETMIN=）以及右侧或顶部（OFFSETMAX=）添加少量空白空间。SCATTERPLOT 语句有一个 MARKERATTRS= 选项，引用 GraphDataDefault 样式元素。该样式元素还控制线条颜色和粗细。

以下语句交换 Y 和 X 轴变量，在标题中使用变量标签而非变量名称，更改标记特征，添加非线性惩罚 B 样条拟合函数，并添加网格：

```
proc template;
   define statgraph Stat.KDE.Graphics.ScatterPlot;
      dynamic _VAR1NAME _VAR1LABEL _VAR2NAME _VAR2LABEL;
      BeginGraph;
         EntryTitle "Distribution of " _VAR2LABEL " by " _VAR1LABEL;
         layout Overlay /
            xaxisopts=(offsetmin=0.05 offsetmax=0.05 griddisplay=on)
            yaxisopts=(offsetmin=0.05 offsetmax=0.05 griddisplay=on);
            pbsplineplot x=y y=x / lineattrs=(color=red pattern=2 thickness=1);
            ScatterPlot x=y y=x / markerattrs=(color=green size=5px
               symbol=starfilled weight=bold);
      EndLayout;
   EndGraph;
end;
run;

proc kde data=sashelp.class;
   label height = 'Class Height' weight = 'Class Weight';
   bivar height weight / plots=scatter;
run;
```

结果显示在图 4.12 中。

请注意，PROC KDE 步骤中添加变量标签也会更改轴标签，因为模板中未显式指定轴标签。PBSPLINEPLOT 语句包含 LINEATTRS= 选项，用于指定拟合函数的颜色（红色）、样式（2，虚线）和粗细（1 像素）。SCATTERPLOT 语句包含 MARKERATTRS= 选项，用于指定标记或符号的颜色（绿色）、大小（5 像素）、符号（实心星）和粗细（加粗）。

下一步的起点是原始 PROC KDE 散点图模板，而非修改后的模板。此示例的目标是生成图 4.13 中显示的散点图，其轴穿过数据中心。以下步骤创建一个高度修改的散点图：

```
proc template;
   define statgraph Stat.KDE.Graphics.ScatterPlot;
      dynamic _VAR1NAME _VAR1LABEL _VAR2NAME _VAR2LABEL;
      BeginGraph;
         EntryFootNote "Distribution of " _VAR1NAME " by " _VAR2NAME;
         EntryFootNote "with a Cubic Fit Function";
         layout Overlay / walldisplay=none
            xaxisopts=(display=(label))
            yaxisopts=(display=(label))
            referenceline y=eval(mean(y)) ;
            referenceline x=eval(mean(x));
            ScatterPlot x=x y=y / markerattrs=GRAPHDATADEFAULT;
            regressionplot x=x y=y / degree=3;
         EndLayout;
      EndGraph;
   end;
run;

proc kde data=sashelp.class;
bivar height weight / plots=scatter;
run;
```

通过添加 MVAR 语句来使用平均身高和平均体重，从而修改模板。具体来说，每个轴的平均值处会显示一条参考线。标题更改为脚注，并添加了第二个脚注。LAYOUT OVERLAY 语句现在具有 WALLDISPLAY=NONE 选项以隐藏轴，每个轴上仅显示标签。还添加了一个三次多项式拟合函数。结果显示在图 4.13 中。

LAYOUT OVERLAY 块中有四条语句。这些语句按照在 LAYOUT OVERLAY 块中指定的顺序执行。参考线首先显示。因此，任何与参考线重合的点或函数都会显示在参考线之上。同样，在重合处，拟合函数会显示而不是点。如果你偏好其他效果，可以更改语句的顺序。该图没有轴、没有刻度、没有刻度标签，也没有墙面。（墙面是图表轴内部的区域，其颜色可以与轴外部的背景颜色不同。）相反，该图仅在平均值处有参考线和轴标签。可以尝试许多变体。出于篇幅考虑，讨论了几种变体，但未显示其结果。

以下语句显示左侧和底部轴（但不显示顶部轴或右侧轴），并且轴外部的颜色与内部颜色匹配：

```
layout Overlay / walldisplay=none;
```

以下语句显示所有四个轴，并且轴外部的颜色与内部颜色匹配：

```
layout Overlay / walldisplay=(outline) ;
```

以下语句抑制所有轴信息（轴、刻度、刻度标签、轴标签和墙面）：

```
layout Overlay / walldisplay=none
axisopts=(display=none) yaxisopts=(display=none) ;
```



![](img/73fc1b1d55e23d32ddfff31af7aa2858_188_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_188_1.png)

## 4.5 图例

本节创建带有图例的图。以下步骤运行 GLM 过程并生成残差直方图：

```
proc glm plots=diagnostics(unpack) data=sashelp.class;
   model weight = height;
   ods output residualhistogram=hr;
run;
```

```
proc contents p;
   ods select position;
run;
```

此类图表（如图 4.14 所示）在许多过程中都有使用。

残差直方图的跟踪输出如下：

名称: ResidualHistogram
标签: Residual Histogram
模板: Stat.GLM.Graphics.ResidualPlots.ResidualHistogram
路径: GLM.ANOVA.Weight.DiagnosticPlots.ResidualHistogram

以下语句显示残差直方图的图形模板：

```
proc template;
   source Stat.GLM.Graphics.ResidualHistogram;
run;
```

模板源语句如下：

```
define statgraph Stat.GLM.Graphics.ResidualHistogram;
   notes "Residual Histogram with Overlayed Normal and Kernel";
   dynamic Residual _DEPNAME;
   BeginGraph;
      entrytitle "Distribution of Residuals" " for " _DEPNAME;
      layout overlay / xaxisopts=(label="Residual")
         yaxisopts=(label="Percent");
         histogram RESIDUAL / primary=true;
         densityplot RESIDUAL / name="Normal" legendlabel="Normal"
            lineattrs=GRAPHFIT;
         densityplot RESIDUAL / kernel() name="Kernel" legendlabel="Kernel"
            lineattrs=GRAPHFIT2;
         discretelegend "Normal" "Kernel" / across=1 location=inside
            autoalign=(topright topleft top);
      endlayout;
   EndGraph;
end;
```

此图形模板创建残差直方图。直方图上方是正态密度图，两者上方是核密度图。此外，图例位于图形内部。首选位置在右上角，但如果图例与右上角的直方图或函数存在冲突，ODS Graphics 会自动将图例重新定位到左上角或顶部中心。

ENTRYTITLE 语句指定标题，标题由文本和包含因变量名称的动态变量组成。LAYOUT OVERLAY 语句指定两个轴的标签。由于此模板中的标签始终不变，因此它们直接在模板中指定。HISTOGRAM 语句从名为 Residual 的数据对象列创建直方图。它是叠加图中的主语句。主语句中的数据列确定默认轴类型和默认轴标签。默认情况下，第一个图形语句是主语句。因此，在此情况下不需要 PRIMARY= 选项。当您希望除第一个语句以外的语句控制轴时，必须指定 PRIMARY=TRUE。正态密度图的颜色、宽度和线条样式来自 GraphFit 样式元素（在此样式中为蓝色和实线），核密度图的颜色、宽度和线条样式来自 GraphFit2 样式元素（在此样式中为红色和虚线）。所有图均基于同一数据对象列 Residual，核密度图使用查找核密度的默认选项。

数据对象的内容在图 4.16 中显示。从原始输入变量 Residual 开始，HISTOGRAM 和两个 DENSITYPLOT 语句创建了另外六个变量。密度图的 X 轴和 Y 轴变量为 BIN_RESIDUAL__X 和 BIN_RESIDUAL__Y；正态密度图的变量为 NORMAL_RESIDUAL__X 和 NORMAL_RESIDUAL__Y；核密度图的变量为 KERNEL_RESIDUAL__X 和 KERNEL_RESIDUAL__Y。如果您显示从此数据对象创建的输出数据集，将看到变量的非缺失值数量不相同。例如，直方图值的数量比其他变量少得多。在此情况下，计算的密度值比原始残差多得多。数据对象通常由大小差异很大的部分构建。

### 图 4.16 残差直方图数据对象的内容

| # | 变量 | 类型 | 长度 | 标签 |
|---|---|---|---|---|
| 1 | Dependent | Char | 8 | |
| 2 | BIN_RESIDUAL_X | Num | 8 | Residual |
| 3 | BIN_RESIDUAL_Y | Num | 8 | Percent |
| 4 | NORMAL_RESIDUAL_X | Num | 8 | Residual |
| 5 | NORMAL_RESIDUAL_Y | Num | 8 | Percent |
| 6 | KERNEL_RESIDUAL_X | Num | 8 | Residual |
| 7 | KERNEL_RESIDUAL_Y | Num | 8 | Percent |
| 8 | Residual | Num | 8 | |

其余所有选项均涉及图例。离散图例由 DISCRETELEGEND 语句生成。相比之下，当点或表面颜色作为第三个变量的函数连续变化时，使用连续图例生成颜色“温度计”图例（参见第 72 页的“连续图例”部分）。图例由两个 DENSITYPLOT 语句中各自的 NAME= 选项命名的“Normal”和“Kernel”语句构建。这两个图例组件的标签来自 LEGENDLABEL= 选项。由于 ACROSS=1 选项，图例每行只有一个组件。

以下步骤通过将图例移到图形外部并删除 ACROSS= 选项来修改图形，该选项在此图中生成具有一行和两个条目的图例：

```
proc template;
   define statgraph Stat.GLM.Graphics.ResidualHistogram;
      notes "Residual Histogram with Overlaid Normal and Kernel";
      dynamic Residual _DEPNAME;
      BeginGraph;
         entrytitle "Distribution of Residuals " " for " _DEPNAME;
         layout overlay / xaxisopts=(label="Residual")
            yaxisopts=(label="Percent");
         histogram RESIDUAL / primary=true;
         densityplot RESIDUAL / name="Normal"
            legendlabel="Normal" lineattrs=GRAPHFIT;
         densityplot RESIDUAL / kernel()
            name="Kernel" legendlabel="Kernel" lineattrs=GRAPHFIT2;
         discretelegend "Normal" "Kernel";
      endGraph;
   end;
run;
```

```
proc glm plots=diagnostics (unpack) data=sashelp.class;
   model weight = height;
run;
```

结果显示在图 4.15 中。

## 4.6 栅格布局和面板

迄今为止，SAS 提供的模板很简单，因为它们生成只有一个面板的图。这些模板由一个包含一个或多个绘图语句的 LAYOUT OVERLAY 块组成。但是，许多图表在单个显示中包含两个或多个面板。例如，图 4.5 显示的碎石图默认是双面板显示的一部分。当您运行不带 UNPACK 选项的 PROC FACTOR 时会生成它，如下所示：

```
proc factor data=sashelp.cars plots=scree;
run;
```

图表显示在图 4.17 中。

跟踪输出（未显示）表明模板名为 Stat.Factor.Graphics.ScreePlot2。模板源语句的略微简化版本如下：

```
define statgraph Stat.Factor.Graphics.ScreePlot2;
notes "Scree and Proportion Variance Explained Plots";
BeginGraph / DesignHeight=360px;
layout lattice / rows=1 columns=2 columngutter=30;
layout overlay / yaxisopts=(label="Eigenvalue") gridDisplay=auto_on
xaxisopts=(label="Factor") linearopts=(include=true));
entry "Scree Plot" / textattrs=GRAPHLABELTEXT location=outside;
seriesplot y=EIGENVALUE x=NUMBER / display=ALL;
endlayout;
layout overlay / yaxisopts=(label="Proportion") gridDisplay=auto_on
xaxisopts=(label="Factor") linearopts=(integer=true));
entry "Variance Explained" / textattrs=GRAPHLABELTEXT
location=outside;
seriesplot y=PROPORTION x=NUMBER / display=ALL legendlabel=
"Proportion" name="Proportion";
seriesplot y=CUMULATIVE x=NUMBER / lineattrs=GRAPHDATADEFAULT (
pattern=dot) display=ALL Legendlabel="Cumulative" name=
"Cumulative" primary=true;
discretelegend "Cumulative" "Proportion" / across=1 border=1;
endlayout;
endlayout;
EndGraph;
end;
```

模板以 BEGINGRAPH 语句开始。大多数模板不包含整个图形区域的特定数值大小。此模板包含，以便生成的两个图表近似为正方形。在默认大小下，图表又高又窄。请注意，大小是“设计高度”而非硬编码大小。图表的设计高度为 360 像素，但可以拉伸或缩小到其他大小，同时保持宽高比。

下一层是 LAYOUT LATTICE 块，它创建具有一行两列的显示。栅格布局中经常指定行和列间距。COLUMNGUTTER=30 选项确保两列图表之间有 30 像素的间距。（默认情况下，图表之间的间距比这更近。）栅格布局内部有两个 LAYOUT OVERLAY 块，每个用于



图。每个 LAYOUT OVERLAY 块的设计方式与其在单面板显示中设计时大致相同。但是，在实践中，“未打包的图表”（在单个面板中生成的图表）与将同一图表与其他图表一起打包到显示中的图表不同，这并不罕见。

### 图 4.17 包含两个图表的面板

![](img/73fc1b1d55e23d32ddfff31af7aa2858_192_0.png)

在某些情况下，由于未打包图表中的空间增加，未打包图可能包含更多图表元素。分面图中的一个区别是标题。在此示例中，目标是拥有两个标题，每个图表一个，且没有总标题。因此，没有 ENTRYTITLE 语句。相反，有两个 ENTRY 语句，它们使用 GraphLabelText 样式元素将标题放置在每个图表的外部（上方）。默认情况下，如果没有此样式规范，文本会更小，且看起来不像其他标题。LOCATION=OUTSIDE 选项是某些模板中指定的未记录选项的一个示例。

最后的 SERIESPLOT 语句指定了 lineattrs=GraphDataDefault (pattern=dot) 选项。该语句生成的线条属性由 GraphDataDefault 样式元素控制。但是，样式的一个方面（即线条模式）被覆盖，改用虚线。PATTERN= 是 LINEATTRS= 选项中的一个选项，而不是样式元素的名称（后者是 MarkerSymbol）。由于 GraphDataDefault 是第二个叠加布局中第一个系列图的默认样式，第二个系列图中的规范确保两个系列具有相同的样式（除了一个方面），以便它们可以在图例中区分。大多数 SAS/STAT 模板不会像这样硬编码图表元素（虚线）；通常它们严格使用样式元素。但是，偶尔您会看到显式规范。例如，LOESS 和 TRANSREG 过程使用 MarkerAttrs=GraphData1 (symbol=star size=15) 规范来标记正在优化的函数的最小值。此规范生成一个大星号。像 SIZE=15 这样的数值大小是设计大小；它们可以拉伸或缩小到其他大小，同时保持宽高比。

您可以对该模板进行许多修改。您可以更改标题、轴标签、颜色、标记等。所有这些在本书的其他部分都有说明。您可以交换布局的顺序并将方差解释图放在第一位；您可以提供总标题；等等。但是，与其执行熟悉或显而易见的更改，本书的其余部分专注于理解 GTL 的其他方面以及您可能遇到的复杂模板。

## 4.7 条件模板逻辑

本示例解释了带有条件逻辑和嵌套 IF 语句的模板的布局。在确定要修改模板的哪一部分时，您可能需要了解条件模板逻辑。LIFETEST 过程的生存估计图具有长而复杂的模板，其中包含嵌套 IF 语句。我们此时假设您知道如何运行该过程并找到模板的名称。模板的一小部分如下：

```
define statgraph Stat.Lifetest.Graphics.ProductLimitSurvival;
  dynamic . . ;
BeginGraph;
  if (NSTRATA=1)
    if (EXISTS(STRATUMID))
      entrytitle "Product-Limit Survival Estimate " " for " STRATUMID;
    else
      entrytitle "Product-Limit Survival Estimate";
    endif;
  if (PLOTATRISK)
    entrytitle "with Number of Subjects at Risk" / textattrs=
      GRAPHVALUETEXT;
  endif;
  layout overlay . . ;
    . . ;
  endlayout;
  else
    entrytitle "Product-Limit Survival Estimates";
    if (EXISTS(SECONDTITLE))
      entrytitle SECONDTITLE / textattrs=GRAPHVALUETEXT;
    endif;
    layout overlay . . ;
      . . ;
    endlayout;
  endif;
EndGraph;
end;
```

即使在大部分细节被删除后以这种方式显示，此布局也令人困惑。在原始的 145 行形式中，它更加令人困惑。要理解此模板的布局，您必须仔细评估 IF、ELSE、ENDIF 结构。以下步骤显示了手动重新缩进的结构，并删除了更多细节并添加了更多空白：

```
define statgraph Stat.Lifetest.Graphics.ProductLimitSurvival;
   dynamic . . ;
   BeginGraph;
   if (NSTRATA=1)
      if (EXISTS(STRATUMID)) entrytitle . . ;
      else entrytitle . . ;
      endif;

      if (PLOTATRISK) entrytitle . . ;
      endif;

      layout overlay . . .;
         . . .
      endlayout;

   else

      entrytitle . . ;

      if (EXISTS(SECONDTITLE)) entrytitle . . ;
      endif;

      layout overlay . . .;
         . . .
      endlayout;

   endif;
   EndGraph;
end;
```

IF 和 ELSE 语句的执行方式与 DATA 步中同名语句不同。没有 DO 和 END 语句。当第一个 IF 条件为真时，第一个 IF 语句下的语句将被执行，直到控制到达相同缩进级别的 ELSE 语句。ELSE 块中的语句包括 ELSE 下方一直到相同级别的 ENDIF 语句的所有内容。在第一个 IF 块内，如果条件为真，则提供一个标题。否则，会提供一个不同的标题，并且该块以第一个 ENDIF 语句结束。

如果只有一个分层 (NSTRATA=1)，则图表由两个条件标题中的一个、随后是一个条件第二标题，以及在布局中定义的图表组成。如果有多个分层，则图表由一个无条件标题、一个条件第二标题以及在不同布局中定义的图表组成。有时，理解模板结构的最简单方法就是像这里所做的那样：复制模板并删除细节，直到只剩下整体结构的轮廓。然后利用这些知识返回来评估和修改完整的模板。

以下提供了类似的手动重新编辑和精简，这次专注于标题：

```
define statgraph Stat.Lifetest.Graphics.ProductLimitSurvival;
   dynamic . . ;
   BeginGraph;
   if (NSTRATA=1)
      if (EXISTS(STRATUMID))
      entrytitle "Product-Limit Survival Estimate" " for " STRATUMID;
      else
      entrytitle "Product-Limit Survival Estimate";
      endif;
   if (PLOTATRISK)
      entrytitle "with Number of Subjects at Risk" / textattrs=GRAPHVALUETEXT;
      endif;
   .
   .
   else
      entrytitle "Product-Limit Survival Estimates";
      if (EXISTS(SECONDTITLE))
      entrytitle SECONDTITLE / textattrs=GRAPHVALUETEXT;
      endif;
   .
   .
   endif;
   EndGraph;
end;
```

您可以看到，标题可以来自字符串、动态变量或两者兼而有之。如果您不确定输出中显示哪个标题，可以通过添加一些文本来临时显示标题，以清楚地表明是哪个。以下语句展示了如何操作：

```
entrytitle "(1) Product-Limit Survival Estimate" " for " STRATUMID;
entrytitle "(2) Product-Limit Survival Estimate";
entrytitle "(3) with Number of Subjects at Risk" / textattrs=GRAPHVALUETEXT;
entrytitle "(4) Product-Limit Survival Estimates";
entrytitle "(5) " SECONDTITLE / textattrs=GRAPHVALUETEXT;
```

如果您提交带有此类标题的完整模板，您可以清楚地看到是否使用了某个标题以及它在哪里使用。您可以将相同的技术应用于轴标签、图例标签以及模板中的任何其他文本。然后，您可以删除识别编号，修改感兴趣的文本，并提交修改后的模板。例如，您可能希望将第一个、第二个和第四个标题更改为 "Kaplan-Meier 图"。请注意，在模板中查找并更改第一个条目标题并不总是足够。

在之前的示例中，ENTRY 语句指定了样式元素 GraphLabelText，以便条目文本看起来像标题。在此模板中，ENTRYTITLE 语句指定了样式元素 GraphValueText，以便第二标题从属于第一标题行（根据样式，不那么粗或更小）。





IF、ELSE 和 ENDIF 语句不能随意使用。条件性的 GTL 代码必须完整。例如，以下语句会产生错误：

```
if ( exists(SQUAREPLOT) ) /* Wrong! */
    layout overlayequate / equatetype=square; /* Wrong! */
else
    layout overlay; /* Wrong! */
endif; /* Wrong! */
scatterplot x=XVAR y=YVAR; /* Wrong! */
endlayout; /* Wrong! */
```

以下语句是正确的：

```
if ( exists(SQUAREPLOT) )
    layout overlayequate / equatetype=square;
    scatterplot x=XVAR y=YVAR;
endlayout;
else
    layout overlay;
    scatterplot x=XVAR y=YVAR;
endlayout;
endif;
```

错误示例试图有条件地执行完整语句，但只有完整的布局（而不仅仅是完整的布局语句）才能有条件地执行。还要注意，IF 条件决定图中绘制的内容，而不是为数据对象计算的内容。例如，以下步骤试图无论 LOESSPLOT 动态变量是否定义都计算 LOESS 拟合：

```
if ( exists(LOESSPLOT) )
    loessplot y=LOESS x=X;
endif;
```

由于 LOESS 拟合计算开销较大，过程编写者采用不同的方法，仅在需要时才有条件地计算结果。如果 LOESS 或 X 中任何一个是未定义为数据对象列名的动态变量，则不会执行计算。

## 4.8 分面显示

### 图 4.18 REG 过程的诊断面板

![](img/73fc1b1d55e23d32ddfff31af7aa2858_197_0.png)

本示例讨论如何理解包含多个图表的分面显示的整体结构，以及如何隔离您可能想要修改的单个图表。以下步骤拟合回归模型并显示一组模型拟合诊断：

```
ods graphics on;

proc reg data=sashelp.class;
   model weight = height;

run; quit;
```

诊断面板在图 4.18 中显示。

诊断面板模板 Stat.Reg.Graphics.DiagnosticsPanel 的呈现版本共有 271 行。其中一小部分如下：

```
define statgraph Stat.Reg.Graphics.DiagnosticsPanel;
notes "Diagnostics Panel";
dynamic .. ;
BeginGraph / designheight=defaultDesignWidth;
   entrytitle .. ;
   layout lattice / columns=3 rowgutter=10 columngutter=10
      shrinkfonts=true rows=3;
      layout overlay .. scatterplot .. endlayout;
      layout overlay .. scatterplot .. endlayout;
      layout overlay .. scatterplot .. endlayout;
      layout overlay .. scatterplot .. endlayout;
      layout overlayequate .. scatterplot .. endlayout;
      layout overlay .. needleplot .. endlayout;
      layout overlay .. histogram .. densityplot .. endlayout;
      layout lattice / columns=2 rows=1 rowdatarange=unionall columngutter=0;
      ...
      layout overlay .. scatterplot .. endlayout;
      ...
      layout overlay .. scatterplot .. endlayout;
      ...
   endlayout;
   ...
   layout overlay;
   layout gridded / columns= NSTATSCOLS valign=center border=TRUE
      BackgroundColor=GraphWalls:Color Opaque=true;
      ... entry halign=left "Observations" / valign=top;
      ... entry halign=right eval (PUT(_NOBS,BEST6.)) / valign=top;
      ...
   endLayout;
   ...
   endif;
   ...
   endlayout;
EndGraph;
end;
```

分面显示体积较大且呈正方形（尽管相对于本书默认尺寸已大幅缩小），其高度设计为等于默认宽度。它为显示区域提供了单个总标题。它由一个 3×3 的九项网格组成。前八个面板是图表，最后一个是统计表。在叠加布局中定义的图表按从左到右、从上到下的顺序填充显示区域。前四个图表是普通散点图；第五个是等轴散点图，两个轴都等比例缩放以表示相同的数据范围；第六个是针图；第七个是直方图和密度图的叠加；第八个是另一个网格，由两个散点图组成；外层网格中的第九个也是最后一个面板是一个包含统计名称及其值的网格。最外层网格指定了 SHRINKFONTS=TRUE 选项。该选项通常在外层网格中指定，用于在图表尺寸缩小时缩小字体。如果没有此选项，图 4.18 等缩小版本的显示中的文本通常会过大。

即使整体模型非常庞大，您也通常可以找到并隔离易于理解的小型模板组件。例如，显示残差和预测值的第一个图表是根据以下布局创建的：

```
layout overlay / xaxisopts=(shortlabel='Predicted');
   referenceline y=0;
   scatterplot y=RESIDUAL x=PREDICTEDVALUE / primary=true datalabel=
      _OUTLEVLABEL rolename=(_tip1=OBSERVATION _id1=ID1 _id2=ID2 _id3=
      ID3 _id4=ID4 _id5=ID5) tip=(y x _tip1 _id1 _id2 _id3 _id4 _id5);
endlayout;
```

当动态变量 _OutlevLabel 存在时，DATALABEL= 选项为标记提供标签。ROLENAME= 和 TIP= 选项在 HTML 中创建工具提示。工具提示是在 HTML 输出中，当鼠标指针悬停在图表某部分上时出现的文本框。提示是为 Y 轴列、X 轴列以及附加列 _tip1 和 _id1 到 _id5 生成的。列 x 和 y 具有作为轴变量的预定义角色。相比之下，其他提示是为通过 ROLENAME= 选项标识的列提供的。您必须为没有自动角色（例如轴列）的列提供角色名称，并在 TIP= 选项中使用角色名称而不是列名称。您可以通过添加、删除或更改这些列表中指定的列来修改工具提示。这些选项通常在图表模板中指定，用于显示与数据一一对应的数据或计算值（例如，自变量、因变量、预测值、残差、杠杆值以及过程 ID 语句中指定的变量）。

构成第九个面板的网格布局的一部分如下（经过一些手动缩进调整后）：

```
if (_SHOWNOBS^=0)
   entry halign=left "Observations" / valign=top;
   entry halign=right eval (PUT(_NOBS,BEST6.)) / valign=top;
endif;
if (_SHOWTOTFREQ^=0)
   entry halign=left "Total Frequency" / valign=top;
   entry halign=right eval (PUT(_TOTFREQ,BEST6.)) / valign=top;
endif;
if (_SHOWNPARM^=0)
   entry halign=left "Parameters" / valign=top;
   entry halign=right eval (PUT(_NPARM,BEST6.)) / valign=top;
endif;
```

不要依赖 PROC TEMPLATE 和 SOURCE 语句提供的缩进来查看模板的结构。请自行重新缩进模板以使其更清晰。每个统计量都根据动态变量有条件地添加到显示中。首先在左侧显示标签，然后在右侧显示值。在这样的表格中，您可以更改标签、更改格式、删除统计量或重新排序它们。

第四个图表（即残差的正态分位数图，显示在面板的第二行第一列）的布局如下：

```
layout overlay / yaxisopts=(label="Residual" shortlabel="Resid")
   xaxisopts=(label="Quantile");
   lineparm slope=eval (STDDEV(RESIDUAL)) y=eval (MEAN(RESIDUAL)) x=0
      / extend=true linattrs=GRAPHREFERENCE;
   scatterplot y=eval (SORT(DROPMISSING(RESIDUAL))) x=eval (
      PROBIT( (NUMERATE( SORT(DROPMISSING(RESIDUAL))) - 0.375) /
      (0.25 + N(RESIDUAL))) / markerattrs=GRAPHDATAFALLBACK
      primary=true rolename=(s=eval (SORT(DROPMISSING(RESIDUAL)))
      nq=eval (PROBIT( (NUMERATE( SORT(DROPMISSING(RESIDUAL)))
      -0.375) / (0.25 + N(RESIDUAL))))) tiplabel=(nq="Quantile" s="Residual")
   tip=(nq s);
endlayout;
```

同样，此代码已手动重新格式化。PROC TEMPLATE SOURCE 语句难以处理此类复杂代码。除了缩进问题外，PROC TEMPLATE 有时会在名称中间断行。在生成的代码可以再次由 PROC TEMPLATE 编译之前，必须手动修复这些问题。

由于高度依赖表达式求值，此模板与之前展示的模板不同。GTL 提供了一系列可用于创建图表的函数。LINEPARM 语句生成一条斜率为残差标准差的对角参考线。给定斜率和一点即可确定一条直线。Y= 选项提供点的 Y 坐标，即残差的均值。X= 选项提供同一点的 X 坐标，即 0。当 X=0 时，Y= 提供截距。散点图由 Y 轴上的排序残差（忽略缺失值）和 X 轴上的正态分位数组成。这些数量也作为工具提示提供。函数和表达式必须始终包装在 EVAL 函数中。





![](img/73fc1b1d55e23d32ddfff31af7aa2858_201_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_201_1.png)

## 4.9 BY 组

当使用一个或多个 BY 变量运行 SAS 过程时，SAS 在输出的每个页面顶部提供 BY 组信息（例如，“Sex=F”和“Sex=M”）。此信息不会出现在每个表和每个图中；它只出现在每个页面上。如果您需要在每个图上显示 BY 组信息，则需要修改模板。例如，您可以添加以下语句：

```
mvar byline;
entryfootnote halign=left textattrs=graphvaluetext byline;
```

当将这些语句添加到模板时，宏变量 ByLine 的值将显示为左对齐的脚注。脚注的大小、字体和外观来自 GraphValuetext 样式元素，该元素用于刻度和图例标签。由于使用了宏变量，您可以只修改一次模板，然后为每个 BY 组重复使用它。要使用该模板，您必须识别每个 BY 组，提取 BY 变量名称和值，将它们存储在宏变量中，并仅针对相关的 BY 组运行过程。您可以使用宏和宏 DO 循环来自动化此过程。ModTmplt 宏会为您完成所有这些操作。

以下步骤使用 BY 语句运行 PROC GLM，并为每个组生成单独的拟合图：

```
proc sort data=sashelp.class out=class;
by sex;
run;

proc glm data=class;
model weight = height;
by sex;
ods select fitplot;
run;
```

此步骤的图形结果未显示，但第一个 BY 组的跟踪输出如下：

```
Output Added:

Name:      FitPlot
Label:     Fit Plot
Template:  Stat.GLM.Graphics.Fit
Path:      GLM.ByGroup1.ANOVA.Weight.FitPlot
----------------
```

以下步骤显示拟合图的模板：

```
proc template;
   source Stat.GLM.Graphics.Fit;
run;
```

结果如下：

```
link Stat.GLM.Graphics.Fit to Common.Zreg.Graphics.Fit;
```

有些模板只是指向其他模板的链接。GLM 模板是指向其他过程共享的公共模板的链接。您有两种选择。您可以复制公共模板，将名称更改为与 GLM 模板匹配，然后对其进行修改。或者，您可以直接修改公共模板。本示例采用前一种方法。以下步骤显示公共模板：

```
proc template;
   source Common.Zreg.Graphics.Fit;
run;
```

结果的部分内容如下：

```
define statgraph Common.Zreg.Graphics.Fit;
   dynamic _PREDLABEL _CONFLABEL _DEPLABEL _DEPNAME _INDLABEL
      _SHORTIDLABEL _OBSNUM Y _XVAR _UCL _LCL _UCLM _LCLM _TITLE
      _Y_OBS _XVAR_OBS _PREDICTED _UCL_OBS _LCL_OBS _UCLM_OBS
      _LCLM_OBS _FREQ _WEIGHT _ID1 _ID2 _ID3 _ID4 _ID5;
   BeginGraph;
      entrytitle _TITLE " for " _DEPNAME;
      ...
   EndGraph;
end;
```

您可以按如下方式创建 GLM 模板：

```
proc template;
   define statgraph Stat.GLM.Graphics.Fit;
   dynamic _PREDLABEL _CONFLABEL _DEPLABEL _DEPNAME _INDLABEL
      _SHORTIDLABEL _OBSNUM Y _XVAR _UCL _LCL _UCLM _LCLM _TITLE
      _Y_OBS _XVAR_OBS _PREDICTED _UCL_OBS _LCL_OBS _UCLM_OBS
      _LCLM_OBS _FREQ _WEIGHT _ID1 _ID2 _ID3 _ID4 _ID5;
   BeginGraph;
      entrytitle _TITLE " for " _DEPNAME;
      .
      .
      .
   EndGraph;
end;
run;
```

以下步骤将 MVAR 和 ENTRYFOOTNOTE 语句添加到模板中，并针对每个 BY 组运行两次 PROC GLM：

```
%macro mygraph;
   proc glm data=_bydata;
      model weight = height;
      ods select fitplot;
%mend;
```

```
%modtmplt (by=sex, data=class, template=Stat.GLM.Graphics.Fit)
```

结果显示在图 4.19 和图 4.20 中。ModTmplt 宏要求您提供一个名为 MyGraph 的 SAS 宏，其中包含需要运行的 SAS 过程。请注意，BY 和 RUN 语句 _未_ 在 MyGraph 宏中指定。ModTmplt 宏会构建并提供它们。还请注意，您必须在 MyGraph 宏的过程调用中使用 DATA= BYDATA 选项（数据集名称以两个下划线开头），并在 ModTmplt 宏的 DATA= 选项中指定实际输入数据集。ModTmplt 宏一次使用一个 BY 组的信息构建 _BYDATA 数据集。如果有多个 BY 变量，请在 BY= 选项中指定其他 BY 变量。如果有更多 BY 组，则无需更改任何内容。

您可以按如下方式在标题而不是脚注中显示 BY 组信息：

```
%modtmplt (by=sex, data=class, statement=entrytitle,
   template=Stat.GLM.Graphics.Fit)
```

此步骤的结果未显示。此步骤添加带有 BY 信息的第二行标题。还有其他宏选项可用。有关更多信息和选项，请参见 Kuhfeld (2009)。该宏在脚注而不是标题中显示 BY 行，因为大多数图表已经有标题，而很少有脚注。与在标题中相比，BY 行在脚注中不那么突兀。

## 4.10 参考文献

Kuhfeld, W. F. (2009), “在 SAS 9.2 中修改 ODS 统计图形模板,” http://support.sas.com/rnd/app/papers/modtmplt.pdf.

# 附录 A

## ODS 图形简介

### 目录

| 节 | 描述 | 页码 |
|---|---|---|
| A.1 | ODS 目标 | 188 |
| A.2 | 访问单个图形 | 188 |
| A.3 | 指定图形的大小和分辨率 | 189 |
| A.4 | PLOTS= 选项 | 189 |
| A.5 | 在 SAS 窗口环境中查看图形 | 191 |
| A.6 | 确定图形名称和标签 | 191 |
| A.7 | 默认模板存储和 ODS 路径 | 191 |
| A.8 | 修改图形 | 193 |
| A.9 | 数据对象 | 194 |
| A.10 | 推荐阅读 | 194 |

通过指定以下语句调用 ODS 图形：

```
ods graphics on;
```

ODS 图形对所有过程步骤保持有效，直到您使用以下语句将其关闭：

```
ods graphics off;
```

一旦调用了 ODS 图形，使用过程创建图形输出就像创建表格输出一样简单。您可以按如下方式控制输出：

- ODS 目标语句（例如 ODS HTML 或 ODS RTF）指定图形显示位置。
- ODS SELECT 和 ODS EXCLUDE 语句从输出中选择和排除图形。
- ODS OUTPUT 语句从用于创建图的数据对象创建 SAS 数据集。
- 过程选项指定要创建哪些图。对于每个过程，这些选项在过程章节的语法部分中有说明。通常，您使用 PLOTS= 选项来控制所有图。可用图在 ODS 图形部分中列出，该部分位于每个过程章节的详细信息部分中。许多图默认生成。
- ODS 样式控制所有图和表的一般外观和一致性。
- ODS 模板控制每个图的布局和细节。

## A.1 ODS 目标

ODS 可以将图形和表发送到多个不同的目标，包括 RTF（富文本格式）、HTML（超文本标记语言）、LISTING（SAS LISTING 目标）、DOCUMENT（ODS 文档）和 PDF（可移植文档格式）。您使用 ODS 语句打开目标，如以下示例所示：

```
ods html body='b.htm';
ods rtf;
ods listing;
ods document name=MyDoc(write);
ods pdf file='contour.pdf';
```

您可以单独关闭目标或一次性全部关闭，如以下示例所示：

```
ods html close;
ods rtf close;
ods listing close;
ods document close;
ods pdf close;
ods _all_ close;
```

对于大多数 ODS 目标（例如 HTML、RTF 和 PDF），图形和表在输出中集成，您使用适当的查看器（例如用于 HTML 的 Web 浏览器）查看输出。但是，默认的 LISTING 目标不同。如果在 SAS 窗口环境中使用 LISTING 目标，您可以通过单击结果窗口中的图标来单独查看图形。此操作会调用主机相关的图形查看器（例如 Windows 上的 Microsoft Photo Editor）。使用 ODS 图形生成的图形不会与图窗口中的传统图形一起显示。

如果在 SAS 窗口环境中并且您更喜欢查看集成输出，则应指定 HTML 或 RTF 等目标。同时，您可以通过关闭 LISTING 目标来防止输出窗口出现，如以下语句所示：

```
ods listing close;
ods html;
```

每个打开的目标都会创建一个图。打开新目标时，应关闭不需要的所有目标。关闭目标可以使作业运行得更快且占用资源更少，因为生成的图更少。

## A.2 访问单个图形

如果您正在撰写论文或创建演示文稿，则需要单独访问图形。根据 ODS 目标，有多种方法可以做到这一点。三种特别有用的方法如下：

- 如果您正在查看 RTF 输出，可以直接从查看器中将图形复制并粘贴到 Microsoft Word 文档或 Microsoft PowerPoint 幻灯片中。





- 如果您正在查看 HTML 输出，可以从查看器中复制并粘贴图表，也可以右键单击图表并将其保存到文件。从 RTF 复制和粘贴更可取，因为默认分辨率高于 HTML。

- 您可以将图表保存为图像文件，然后将其插入到论文或演示文稿中。例如，您可以将图表保存为 PNG 文件，并将其插入到使用 LaTeX 编写的论文或 HTML 文档中。

您可以在 ODS GRAPHICS 语句中指定图形图像格式和文件名。例如，在生成多个图表的过程步骤之前提交以下语句，可将图表保存为名为 `myname.ps`、`myname1.ps` 等的 PostScript 文件：

```
ods listing close;
ods latex;
ods graphics on / imagefmt=ps imagename='myname';
```

如果您正在使用 LISTING 目标和 SAS 窗口环境，也可以从默认查看器复制到 Microsoft Word 文档或 Microsoft PowerPoint 幻灯片中。

## A.3 指定图表的大小和分辨率

在为论文或演示文稿创建图表时，需要考虑的两个因素是图表的大小及其分辨率。您可以在 ODS GRAPHICS 语句中指定图表的大小。以下示例展示了更改图表大小的典型方法：

```
ods graphics on / width=6in;
ods graphics on / height=4in;
ods graphics on / width=4.5in height=3.5in;
```

您可以在任何 ODS 目标语句中使用 IMAGE_DPI= 选项更改分辨率，如以下示例所示：

```
ods html image_dpi=300;
```

使用 HTML 和 LISTING 目标创建的图表的默认分辨率为 100 DPI（每英寸点数），而使用 RTF 目标的默认分辨率为 200 DPI。提高分辨率通常可以提高图表质量，但也会增加图像文件的大小。

## A.4 PLOTS= 选项

每个生成 ODS 图形的统计过程都有一个 PLOTS= 选项，用于选择图表并指定一些选项。PLOTS= 选项的语法如下：

```
PLOTS <(global-plot-options)> <= plot-request <(options)>>
PLOTS <(global-plot-options)> <= (plot-request <(options)> <... plot-request <(options)>>)
```

PLOTS= 选项对所有统计过程都有通用的整体语法，但特定的全局绘图选项、绘图请求和绘图选项因过程而异。您可以使用 PLOTS= 选项控制的内容有限。大多数图形细节由图表模板或样式控制。

PLOTS= 选项通常在 PROC 语句中指定。但是，对于某些过程，只有在指定了其他语句时，某些分析（因此某些图表）才会出现。这些过程通常在该其他语句中也有一个 PLOTS= 选项。

最简单的 PLOTS= 选项规范形式为 PLOTS=plot-request 或 PLOTS=(plot-requests)。当有多个绘图请求时，绘图请求列表必须出现在括号中。每个绘图请求要么请求一个图表（例如，RESIDUALS），要么为您提供一个指定图表特定选项的位置（例如，DIAGNOSTICS(UNPACK)）。接下来将解释一些简单且典型的绘图请求：

- PLOTS=ALL 请求与分析相关的所有图表。
- PLOTS=NONE 仅为该步骤禁用 ODS 图形。
- PLOTS=RESIDUALS 请求在建模过程（例如 PROC REG）中生成残差图。
- PLOTS=RESIDUALS(SMOOTH) 请求残差图以及平滑拟合函数。
- PLOTS=(TRACE AUTOCORR) 请求在具有贝叶斯分析选项的过程中生成迹线图和自相关图。

全局绘图选项出现在选项名称之后、等号之前的括号中。这些选项影响许多或所有图表。UNPACK 选项是一种常用的全局绘图选项。它指定通常每个面板生成多个图表（或“打包”）的图表应被解包，并在多个面板中显示，每个面板包含一个图表。规范 PLOTS(UNPACK)=(plot-requests) 解包所有分面图表。当您只想解包某些图表时，UNPACK 选项也可用作绘图请求中的选项。例如，选项 plots (diagnostics (unpack) partial predictions) 仅解包诊断面板。在某些情况下，解包的图表包含较小打包版本中没有的其他信息。UNPACK 选项并非适用于所有绘图请求；它不适用于默认具有多个面板的图表。

另一种常用的全局绘图选项是 ONLY 选项。许多过程会生成默认图表，并且可以在 PLOTS= 选项中请求其他图表。指定 PLOTS=(plot-requests) 而省略默认图表并不会阻止默认图表的生成。ONLY 选项用于您只想查看绘图请求列表中特定列出的图表时。不生成默认图表的过程通常不提供 ONLY 选项。您可以使用 ODS SELECT 和 ODS EXCLUDE 来选择和排除图表，但在某些情况下，ONLY 选项更方便。通常，使用 PLOTS(ONLY)= 选项选择图表更高效，因为过程不会为 PLOTS(ONLY)= 选项排除的图表执行额外工作来生成图表。相比之下，ODS SELECT 和 ODS EXCLUDE 的作用是在过程完成生成图表的工作之后才生效。

## A.5 在 SAS 窗口环境中查看图表

查看使用 ODS 创建的图形的机制可能因您的操作系统、计算机上安装的查看器以及您选择的 ODS 目标而异。如果您未指定 ODS 目标，则默认使用 LISTING 目标。如果您正在使用 SAS 窗口环境，请转到“结果”窗口并找到相应图表的图标。您可以双击图表图标，在计算机上为相应图像文件类型配置的默认查看器中显示图表。

如果您正在使用 SAS 窗口环境并指定 HTML 目标，则结果在生成时默认显示在 SAS 结果窗口中。根据您的配置，此语句也可适用于 PDF 和 RTF 目标。如果您正在使用 LaTeX 或 PS 目标，则必须使用 PostScript 查看器，例如 GSview。有关不同操作系统中窗口环境的信息，请参阅该操作系统的 SAS Companion。

如果您不想在生成结果时查看结果，请从主 SAS 窗口顶部的菜单中选择“工具” > “选项” > “首选项”。然后，在“结果”选项卡中，您可以取消选中“生成时查看结果”复选框。

## A.6 确定图表名称和标签

过程会为使用 ODS 图形创建的每个图表分配一个名称。这样，您就可以像引用 ODS 表一样引用 ODS 图表。您可以通过多种方式确定图表的名称：

- 您可以在使用 ODS 图形的过程章节的 ODS 图形部分中查找图表名称。
- 您可以使用“结果”窗口查看 SAS 会话中创建的 ODS 图表的名称。
- 您可以使用 ODS TRACE ON 语句列出 SAS 会话创建的图表名称。该语句会在 SAS 日志中（或可选地在 SAS LISTING 中）为每个生成的图表添加标识信息。

图表名称与包含图表的图像文件的名称不同。

## A.7 默认模板存储和 ODS PATH

SAS 将某些类型的信息存储在称为项存储的数据集中。由 PROC TEMPLATE 编译的模板存储在称为模板存储的项存储中。SAS 提供的默认表、图表和样式模板存储在模板存储 Sashelp.Tmplmst 中。默认情况下，如果您修改模板，它将存储在模板存储 Sasuser.Template 中。默认情况下，ODS



searches Sasuser.Templat for templates, and then it searches Sashelp.Tmplmst if it does not find the requested template in Sasuser.Templat. You can see the list of template stores by submitting the following statement:

```
ods path show;
```

Here are the results:

Current ODS PATH list is:

- 1. SASUSER.TEMPLAT (UPDATE)
- 2. SASHELP.TMPLMLST (READ)

With this default path, SAS always finds the templates that it provides in Sashelp.Tmplmst unless you stored a modified template in Sasuser.Templat. In that case, it finds and uses your modified template in Sasuser.Templat. To see a list of all of the templates that you have modified, submit the following statements:

```
proc template;
   list / store=sasuser.templat;
run;
```

You can delete any template that you modified (so that ODS finds the default template that SAS supplied) by specifying it on a DELETE statement, as in the following example:

```
proc template;
   delete Stat.REG.Graphics.ResidualPlot;
run;
```

ODS never deletes the template in Sashelp.Tmplmst, so you can safely run the preceding step, even if the template you specify does not exist in Sasuser.Templat. You can run the following step to delete the entire Sasuser.Templat template store of customized templates so that ODS uses only the SAS supplied templates:

```
ods path sashelp.tmplmst (read);
proc datasets library=sasuser;
   delete template(memtype=itemstor);
run;
ods path reset;
```

You can restore the default template path in either of the following equivalent ways:

```
ods path sasuser.templat (update) sashelp.tmplmst (read);
ods path reset;
```

It is good practice to delete templates that you have customized when you are done with them, so that they are not unexpectedly used later.

You can modify the path and insert a Work item store in front of the default path in either of the following equivalent ways:

```
ods path work.template(update) sasuser.template(update) sashelp.tmplmst (read) ;
ods path (prepend) work.template(update) ;
```

You can see the list of template item stores by submitting the following statement:

```
ods path show;
```

The results are as follows:

```
Current ODS PATH list is :
```

- 1. WORK.TEMPLATE (UPDATE)
- 2. SASUSER.TEMPLATE (UPDATE)
- 3. SASHELP.TMPLMST (READ)

With this path, any template that you submit is stored in Work.Template, which is deleted at the end of your SAS session.

The following statements illustrate how you can specify a permanent item store for your use and for the use of others:

```
libname mytpl 'C:\MyTemplatelibrary';
ods path (prepend) mytpl.template(update) ;
```

Now, when you run PROC TEMPLATE, SAS creates an item store in the directory you specified in the LIBNAME statement.

## A.8 修改您的图表

虽然 ODS Graphics 旨在自动创建高质量的统计图表，但偶尔您可能需要修改图表。有两种修改方式，具体取决于您想要的更改是取决于数据且即时的（针对您为论文或演示文稿准备的特定图表），还是持久的（每次运行过程时都应用于图表）。您可以使用 ODS Graphics Editor 进行即时的临时更改，它提供点击式界面。您可以通过修改特定图表的 ODS 图表模板来进行持久更改。图表模板是用图形模板语言（GTL）编写的程序，用于指定图表的布局和详细信息。

您可以使用 ODS Graphics Editor 自定义标题和标签、注释数据点、添加文本以及更改图表元素的属性。修改图表后，您可以将其保存为 PNG 图像文件或 SGE 文件，SGE 文件会保留编辑上下文。您可以使用 ODS Graphics Editor 打开 SGE 文件并恢复编辑。

在 SAS 窗口环境中，您可以调用 ODS Graphics Editor，前提是 LISTING 目标已打开，并且您已启用 ODS Graphics 以创建可编辑的图表。

## A.9 数据对象

图表由数据组件（或数据对象）、图表模板和样式模板构成。过程提供一张用于绘图的数据值和统计结果表。数据对象和模板共同构成一个输出对象，ODS 在一个或多个输出目标中显示该对象。您可以使用 ODS OUTPUT 语句从底层数据对象创建 SAS 数据集。您可以使用 PROC PRINT 和 PROC CONTENTS 显示数据集及其变量，以了解数据对象及其行和列。

## A.10 推荐阅读

有关 ODS、ODS Graphics、GTL 和 SAS/STAT 软件的更多信息，可在 Web 上查阅：

- http://support.sas.com/documentation/
- http://support.sas.com/documentation/onlinedoc/base/index.html
- http://support.sas.com/documentation/onlinedoc/graph/index.html
- http://support.sas.com/documentation/onlinedoc/stat/index.html

要了解有关 ODS 的更多信息，请参见“使用输出传递系统”(*_SAS/STAT 用户指南_*)。

要了解有关 ODS Graphics 的更多信息，请参见“使用 ODS 进行统计图形”(*_SAS/STAT 用户指南_*)。

要了解 ODS Graphics 的入门信息，请参见文档部分“ODS 统计图形入门”(*_SAS/STAT 用户指南_*)。

要查看完整的 ODS 文档，请参见 *_SAS 输出传递系统：用户指南_*。

要查看完整的 GTL 文档，请参见 *_SAS/GRAPH：图形模板语言用户指南_* 和 *_SAS/GRAPH 模板语言参考_*。

要查看有关图形编辑器的完整文档，请参见 *_SAS/GRAPH：ODS 图形编辑器用户指南_*。

要了解有关统计图形过程的信息，请参见 *_SAS/GRAPH：统计图形过程指南_*。

# 附录 B

## 了解 GTL 的一些技巧和技术

图形模板语言提供了一种强大且通用的语法来创建图表。但是，如果您是经验丰富的 SAS 程序员，您会发现，您在 SAS 其他部分中培养并派上用场的一些习惯和见解，可能不会如您预期的那样顺利迁移到 GTL。理解这一点将在您以后编写自己的模板且事情不如预期运行时提供帮助。以下示例说明了这一点。

接下来的步骤使用 PROC TEMPLATE、GTL、SG 过程和 PROC KDE。我们将先对 GTL 进行最简要的概述。大部分 GTL 和过程语法将在稍后详细说明。目前，无需担心理解完整的语法。关键部分将在需要时解释，其余部分可以稍后再看。以下用 GTL 编写的模板说明了完全功能图表模板的基本组件：

```
proc template;
   define statgraph Stat.KDE.Graphics.ScatterPlot;
      BeginGraph;
         Layout Overlay;
            ScatterPlot x=X y=Y;
         EndLayout;
      EndGraph;
   end;
run;
```

PROC TEMPLATE 中的图表模板定义以 DEFINE STATGRAPH 语句开始，以 END 语句结束。每个图表模板中都嵌入了 BEGINGRAPH/ENDGRAPH 块，而该块中嵌入了一个或多个 LAYOUT 块。每个布局包含一个或多个用于创建图表的语句。BEGINGRAPH/ENDGRAPH 块还可以包含条目标题和条目脚注。

现在，为了更好地理解 GTL 与其他 SAS 语法之间的差异，请考虑指定不存在变量的以下步骤：

```
proc print data=sashelp.class;
   var MyMadeUpVariable;
run;
```

运行此步骤时，SAS 会生成以下错误消息：

```
ERROR: Variable MYMADEUPVARIABLE not found.
```

另请考虑以下步骤，它们也指定不存在的变量（或者更准确地说，是底层表或“数据对象”中不存在的列）：

```
proc template;
   define statgraph Stat.KDE.Graphics.ScatterPlot;
      BeginGraph;
         layout Overlay;
            ScatterPlot x=X y=Y;
            SeriesPlot x=MyMadeUpVariable y=Y;
         EndLayout;
      EndGraph;
   end;
run;

proc kde data=sashelp.class;
   bivar height weight / plots=scatter;
run;
```

PROC KDE 是一种 SAS/STAT 过程，用于执行核密度估计，并还会生成两个名为 X 和 Y 的数据对象列的散点图，这两个列是从输入数据中创建的。它使用模板 Stat.KDE.Graphics.ScatterPlot。SAS 提供的模板中添加了 SERIESPLOT 语句。系列图的模板定义指定了一个名为 MyMadeUpVariable 的不存在的列。不会生成任何错误消息。首先，在 PROC TEMPLATE 运行时无法发出错误，因为 PROC TEMPLATE 无法查看数据对象来了解 x、y 和 MyMadeUpVariable 是否存在。其次，PROC KDE 或 ODS Graphics 不会发出错误。这是出于设计考虑。不会发出错误，是因为此模板没有问题。模板指定不存在的值是完全合法的（另一个示例见第 178 页）。发生这种情况时，图表的该部分会直接丢弃，而不会显示注释、错误或警告。模板语言旨在实现最大灵活性和通用性。此模板可用于创建散点图（当 x 和 y 都存在时）、系列图（当 MyMadeUpVariable 和 y 存在时）或两者（当 x、MyMadeUpVariable 和 y 都存在时）。不需要条件逻辑；一切都会自动发生，并且是出于设计考虑。但是，也有一个缺点。当您拼写错误名称时，可能无法获得帮助您找出问题所在的消息，因为就 SAS、ODS 和 GTL 而言，一切都没有出错。

GTL 以这种方式工作很重要。SAS 过程对每组输入数据（无论合理还是不合理）都使用图表模板。如果模板需要额外的语句和逻辑来处理每个不合理的数据集或选项组合，那么它会复杂得多。相反，不存在的变量、全为缺失值或以其他方式无效的变量会被丢弃，会生成一个合理的图表，并且过程会安静地运行，而不会显示关于发生了什么的令人困惑的消息。GTL 工作正确，并且工作合理，但当您出错时，它可能不会按您预期的方式工作。




现在考虑以下步骤，它们再次指定了一个不存在的数据对象列：

```
proc template;
   define statgraph ScatterPlot;
     BeginGraph;
       layout Overlay;
         ScatterPlot x=height y=weight;
         SeriesPlot x=MyMadeUpVariable y=weight;
       EndLayout;
     EndGraph;
   end;
run;
```

```
proc sgrender data=sashelp.class template=scatterplot;
run;
```

> 警告：SeriesPlot 语句不会被绘制，因为
>          一个或多个必需参数未提供。

PROC SGRENDER 正在说明它缺少一个或多个必需参数（X= 和 Y= 选项），因此系列图未被绘制。两个选项都已指定，但其中一个是用不存在的列指定的，因此该规范会被丢弃，仿佛根本未指定过一样。你可能在想，为什么 SAS 对第一种情况不打印任何内容，而对第二种情况却打印警告。GTL 是 SAS 过程编写者用于生成图形的语言。当模板由分析过程使用时，ODS Graphics 假设不存在的规范是出于设计目的，因此过程会安静运行，丢弃不存在的部分。但是，当使用 PROC SGRENDER 时，ODS Graphics 假设正在使用用户编写的模板，因此会打印更详细的错误消息。理解这一区别在你编写和修改模板时将非常有帮助。特别是当你修改 SAS 提供的模板时，你不能仅依赖警告和错误消息来帮助你理解当图形输出不正确时出了什么问题。相反，你必须依赖对 GTL 及其工作原理的深入理解。当你为 PROC SGRENDER 编写自己的模板时，通常会得到更有帮助的消息，但你仍然不能仅依赖 SAS 消息。

GTL 与其他 SAS 语法的不同之处不止这些。大多数 SAS 过程有两种类型的选项。关键字选项采用 keyword=value 的形式。示例包括 DATA=SAS-data-set、ORDER=DATA 和 PLOTS=ALL。另一种类型的选项由选项名称组成，但没有等号或值。这些选项本质上是布尔值（true、false）。默认情况下，未指定该选项；你可以指定该选项以否定默认行为。例如，默认情况下，PROC PRINT 不显示变量标签，但你可以指定 LABELS 选项来查看标签。默认情况下，PROC MEANS 显示其输出，但你可以指定 NOPRINT 选项来抑制此显示。

相比之下，GTL 仅使用关键字选项：keyword=value。即使是布尔选项也是关键字选项，并采用 keyword=TRUE|FALSE 的形式。例如，用于指定图是否为主图的选项通过指定 PRIMARY=TRUE 或 PRIMARY=FALSE 来控制。这些选项中有些默认值为 true，有些默认值为 false。

GTL 也不接受其他 SAS 语法那样的列表，且 GTL 中的语法有时比较冗长。例如，旧版 SAS/GRAPH 语句 axis1 order=(0 to 50 by 10) 指定刻度值为 0、10、20、30、40 和 50。在 GTL 中，此选项指定如下：xaxisopts=(linearopts=(tickvaluesequence=(start=0 end=50 increment=10)))。但是，虽然语法可能比较冗长，但 ODS Graphics 和 SG 过程为你完成了大量工作，因此 ODS Graphics 模板程序通常比旧版 SAS/GRAPH 程序更短、更易于编写。

在 GTL 中，你无法指定类似以下列表的语句：dynamic x1-x6 y1-y6。你的选择包括手动指定（dynamic x1 x2 x3 x4 x5 x6 y1 y2 y3 y4 y5 y6）或使用宏语言（dynamic %macro 1; %do i = 1 %to 6; x&i y&i %end; %mend; %nl）。

SAS 提供的模板有时使用 SAS 宏语言编写。例如，以下是 SAS 提供的一个模板的子集，以最初使用 SAS 宏编写的方式显示：

```
define statgraph Stat.Transreg.Graphics.PBSplineCriterion;
   notes "Penalized B-spline (CV,GCV,AIC,AICC,SBC) * Lambda Plots";
   %macro plot;
   dynamic %do i = 1 %to 6; s&i %end; nplots nrows ncols head height;
   begingraph / designheight=height;
      entrytitle head;
      layout lattice / columns=ncols rows=nrows order=packed;
      %do i = 1 %to 6;
         if(&i <= nplots)
            layout overlay;
               scatterplot y = y&i x = x&i / primary=true tip=(y x)
                  tiplabel=(x="Lambda");
               entry (Unicode Lambda) " = " s&i /
                  autoalign=(topleft topleft bottomright bottomleft
                             right left top bottom);
            endlayout;
         endif;
      %end;
      endlayout;
   %mend; %plot;
   end;
run;
```

此模板创建最多六个图的网格布局，按 2 行 3 列排列。每个图由一个 LAYOUT OVERLAY 块定义，其中包含用于创建图的 SCATTERPLOT 语句，以及用于在图中以嵌入文本形式显示平滑参数的 ENTRY 语句。请注意，使用宏 do 循环来展开原始变量列表。（未缩减的模板有更多动态变量，并使用了语句：dynamic %do i = 1 %to 6; s&i t&i t&i %end; ....）另外，使用宏 do 循环来生成六个叠加布局，分别对应 x1,y1,s1 到 x6,y6,s6。

当你显示此模板定义时，SAS 显示的语法如下：

```
define statgraph Stat.Transreg.Graphics.PBSplineCriterion;
notes "Penalized B-spline (CV,GCV,AIC,AICC,SBC) * Lambda Plots";
dynamic s1 s2 s3 s4 s5 s6 plots rows nocols head height;
begingraph / designheight=height;
   entrytitle HEAD;
   layout lattice / columns=NCOLS rows=NROWS order=packed;
   if (1 <= NPLOTS)
      layout overlay;
         scatterplot y=X1 x=X1 / primary=true tip=(y x) tiplabel=(x="Lambda");
         entry { Unicode LAMBDA } = " S1" / autoalign=(topright topleft
            bottomright bottomleft right left top bottom);
      endlayout;
   endif;
   if (2 <= NPLOTS)
      layout overlay;
         scatterplot y=X2 x=X2 / primary=true tip=(y x) tiplabel=(x="Lambda");
         entry { Unicode LAMBDA } = " S2" / autoalign=(topright topleft
            bottomright bottomleft right left top bottom);
      endlayout;
   endif;
   if (3 <= NPLOTS)
      layout overlay;
         scatterplot y=X3 x=X3 / primary=true tip=(y x) tiplabel=(x="Lambda");
         entry { Unicode LAMBDA } = " S3" / autoalign=(topright topleft
            bottomright bottomleft right left top bottom);
      endlayout;
   endif;
   if (4 <= NPLOTS)
      layout overlay;
         scatterplot y=X4 x=X4 / primary=true tip=(y x) tiplabel=(x="Lambda");
         entry { Unicode LAMBDA } = " S4" / autoalign=(topright topleft
            bottomright bottomleft right left top bottom);
      endlayout;
   endif;
   if (5 <= NPLOTS)
      layout overlay;
         scatterplot y=X5 x=X5 / primary=true tip=(y x) tiplabel=(x="Lambda");
         entry { Unicode LAMBDA } = " S5" / autoalign=(topright topleft
            bottomright bottomleft right left top bottom);
      endlayout;
   endif;
   if (6 <= NPLOTS)
      layout overlay;
         scatterplot y=X6 x=X6 / primary=true tip=(y x) tiplabel=(x="Lambda");
         entry { Unicode LAMBDA } = " S6" / autoalign=(topright topleft
            bottomright bottomleft right left top bottom);
      endlayout;
   endif;
   endlayout;
endgraph;
end;
```

有关显示模板语法的示例，请参见第 159 页的“更改标题和轴标签”部分。

在 PROC TEMPLATE 编译模板之前，宏语言会展开变量列表并生成六个叠加块。然后 PROC TEMPLATE 编译模板并存储结果。接着，你使用 PROC TEMPLATE 从编译后的模板（而非原始源）重新生成模板源。此过程可能会更改间距、删除注释并更改大小写。当你查看 SAS 提供的模板时，重要的是要理解它们在开发时可能看起来非常不同。SAS 提供的一些模板比这个长得多。然而，它们通常比乍一看可能显示的要简单得多。虽然此版本的模板肯定比原始宏版本更长，但它具有相同的简单组织结构：一个包含六个布局的网格，每个布局定义一个散点图。

重要的是要理解，GTL 是 SAS 为内部使用而开发的语言。它被开发为一种全面的语言，用于捕获潜在非常复杂图形的定义。虽然 SAS 向你提供此语言，但它并非旨在作为远离长期 SAS 用户熟悉语法的显而易见的一步。它是一种新的、不同的语言。话虽如此，你会发现，当你熟练掌握 GTL 后，它并不难使用。它只是在某些方面与你如果是经验丰富的 SAS 用户所预期的不同。




# Index

- ANALYSIS 样式, 140
- 纵横比, 60, 173, 174
- AUTOALIGN= 选项
  - LAYOUT GRIDDED, 25, 26
- 轴
  - 标签, 160, 163
  - 抑制, 169
- BAND
  - PROC SGPLOT, 16
- BANDPLOT
  - CONNECTORDER= 选项, 16, 17
  - GTL 语句, 16
  - NAME= 选项, 16, 17
  - OUTLINEATTRS= 选项, 16, 17
- 柱状图, 27
- BARCHART
  - GTL 语句, 27, 28
  - ORIENT= 选项, 27
  - STAT= 选项, 27, 28
- BARCHARTPARM
  - DATATRANSPARENCY= 选项, 31
  - ERRORLOWER= 选项, 29, 31
  - ERRORUPPER= 选项, 29, 31
  - GTL 语句, 29, 31
  - ORIENT= 选项, 31
- BEGINGRAPH
  - DESIGNHEIGHT= 选项, 87, 88, 90, 93, 94, 112, 173
  - DESIGNWIDTH= 选项, 154, 160
  - GTL 语句, 2, 87, 88, 90, 93, 94, 112, 154, 160, 173
- BIHISTOGRAM3DPARM
  - DISPLAY= 选项, 83
  - GTL 语句, 82, 83
- BINAXIS= 选项
  - HISTOGRAM, 33
- 块图, 77
- BLOCKPLOT
  - DATATRANSPARENCY= 选项, 78
  - DISPLAY= 选项, 78
  - GTL 语句, 78
  - VALUEVALIGN= 选项, 78
- 布尔表达式, 42
- 边框消除, 127
- 箱线图, 44
- BOXPLOT
  - DATALABEL= 选项, 163, 165
  - FREQ= 选项, 163, 165
  - GTL 语句, 44, 95, 96, 97, 99, 101, 103–105, 162, 163, 165
  - LABELFAR= 选项, 163, 165
  - ORIENT= 选项, 45
  - PRIMARY= 选项, 163, 165
- BOXPLOT 过程, 另见 PROC BOXPLOT
- BOXPLOTPARM
  - DISPLAY= 选项, 48
  - GTL 语句, 48
  - ORIENT= 选项, 48
- 气泡图, 56
- CELL
  - GTL 语句, 98
- CELLHEADER
  - GTL 语句, 98
- CLASS
  - style 语句, 72, 117, 118, 123–140, 149, 151
- CLI= 选项
  - REGRESSIONPLOT, 20–22
- CLM= 选项
  - REGRESSIONPLOT, 20–22
- COLOR= 选项
  - PBSPLINEPLOT, 168
  - SCATTERPLOT, 4, 168
- 颜色和对比色, 122
- COLUMNGUTTER= 选项
  - LAYOUT LATTICE, 90, 92–94, 99, 101, 173
- COLUMNS= 选项
  - LAYOUT GRIDDED, 105
  - LAYOUT LATTICE, 90, 92–94, 96–99, 101, 102, 104, 173
- COMPARE
  - PROC SGSCATTER, 88, 89
- 置信限, 15
- CONNECTORDER= 选项
  - BANDPLOT, 16, 17
  - SERIESPLOT, 16
- 连续图例, 72, 172
- CONTINUOUSLEGEND
  - GTL 语句, 72
- 轮廓图, 70, 72, 74
- CONTOURPLOTPARM
  - GTL 语句, 70, 72, 74, 75
  - NAME= 选项, 72
- 对比色和颜色, 122
- Cxrrggbb 颜色, 22, 73
- 数据对象, 41, 158, 164, 171, 172, 187, 194, 197
- 数据面板, 106
- DATALABEL= 选项
  - BOXPLOT, 163, 165
  - SCATTERPLOT, 4
  - VECTORPLOT, 68
- DATALATTICE, 另见 LAYOUT DATALATTICE
- DATAPANEL, 另见 LAYOUT DATAPANEL
- DATATRANSPARENCY= 选项
  - BARCHARTPARM, 31
  - BLOCKPLOT, 78
  - MODELBAND, 21, 22
  - SCATTERPLOT, 58, 60
- DEFAULT 语句, 73, 116, 117, 124, 126, 140–144, 149, 150
- DEFINE STATGRAPH
  - GTL 语句, 2
- DEGREE= 选项
  - REGRESSIONPLOT, 7, 13, 20–22, 24–26, 168
- DELETE
  - PROC TEMPLATE, 161, 166, 192
- DENSITY
  - PROC SGPLOT, 36, 37, 123–125
  - TYPE= 选项, 36, 37, 123–125
  - 密度图, 36
- DENSITYPLOT
  - GTL 语句, 36–38, 171, 172
  - KERNEL 选项, 36, 38, 172
  - LEGENDLABEL= 选项, 172
  - LINEATTRS= 选项, 172
  - NAME= 选项, 172
  - NORMAL 选项, 37
- 设计大小, 87, 88, 90, 93, 94, 112, 154, 160, 173
- DESIGNHEIGHT= 选项
  - BEGINGRAPH, 87, 88, 90, 93, 94, 112, 173
- DESIGNWIDTH= 选项
  - BEGINGRAPH, 154, 160
- 目标
  - DOCUMENT, 188
  - HTML, v, 181, 187–189, 191
  - LATEX, 191
  - Listing, 73, 151, 188, 189, 191, 193
  - PS, 191
  - RTF, v, 187–189, 191
- DIAGONAL= 选项
  - SCATTERPLOTMATRIX, 87
- 离散图例, 13, 16, 49, 50, 52, 63, 64, 171–173
- DISCRETELEGEND
  - GTL 语句, 13, 16, 49, 50, 52, 63, 64, 171, 173
  - HALIGN= 选项, 52
  - LOCATION= 选项, 52
  - TITLE= 选项, 13
  - VALIGN= 选项, 52
- DISCRETEOPTS= 选项
  - LAYOUT OVERLAY, 162, 163, 165
- DISPLAY= 选项
  - BIHISTOGRAM3DPARM, 83
  - BLOCKPLOT, 78
  - BOXPLOTPARM, 48
  - LAYOUT OVERLAY, 101
  - MODELBAND, 21, 22
  - SERIESPLOT, 160
  - STEPLOT, 66
- DOCUMENT 目标, 188
- DOT
  - PROC SGPLOT, 50
  - 点图, 50
  - 每英寸点数, 189
  - DPI, 189
  - 放射线, 40
- DROPLINE
  - DROPO= 选项, 40, 41
  - GTL 语句, 40, 41
- DROPO= 选项
  - DROPLINE, 40, 41
- DYNAMIC
  - GTL 语句, 154–158, 162, 163, 165, 167, 168, 171, 172
  - PROC SGRENDER, 156–158
  - 动态变量, 153
- 消除图表边框, 127
- ELLIPSE
  - GTL 语句, 52, 93, 94
  - LEGENDLABEL= 选项, 52
  - NAME= 选项, 52
  - PROC SGPLOT, 52, 53
  - TYPE= 选项, 52, 93, 94
- ELLIPSE= 选项
  - SCATTERPLOTMATRIX, 87
- ELLIPSEPARM
  - GTL 语句, 54, 58, 60
  - OUTLINEATTRS= 选项, 58, 60
  - 椭圆, 52
- ELSE
  - GTL 语句, 175–178
- END= 选项
  - LAYOUT OVERLAY, 4, 58, 60
- ENDLAYOUTS= 选项
  - HISTOGRAM, 34
- ENTRY
  - GTL 语句, 24–26, 97–99, 101
  - LOCATION= 选项, 97
  - TEXTATTRS= 选项, 25, 26, 98
  - VALIGN= 选项, 24
- ENTRYFOOTNOTE
  - GTL 语句, 29, 165
  - HALIGN= 选项, 29, 165
  - TEXTATTRS= 选项, 29, 165
- ENTRYTITLE
  - GTL 语句, 2, 78, 160
- 等轴, 54, 55, 68-70, 72, 74, 75, 154
- 等轴和 PROC SGPLOT, 69, 71
- ERRORLOWER= 选项
  - BARCHARTPARM, 29, 31
- ERRORUPPER= 选项
  - BARCHARTPARM, 29, 31
- 转义序列, 25, 26, 78, 160
- EVAL 函数, 29-31, 41, 42, 163, 168
- FILLATTRS= 选项
  - MODELBAND, 21, 22
  - SURFACEPLOTPARM, 81
- 拟合图
  - 置信限, 15
  - 分组, 13
  - LOESS, 9
  - 惩罚 B 样条, 11
  - 预测限, 15
  - 回归, 6, 15
- 字体, 117
- FREQ= 选项
  - BOXPLOT, 163, 165
- 边缘图, 38
- FRINGE PLOT
  - GTL 语句, 38
- 图表
  - 柱状图, 27
  - 块图, 77
  - 箱线图, 44
  - 气泡图, 56
  - 分组, 183
  - 轮廓图, 70, 72, 74
  - 数据面板, 106
  - 密度图, 36
  - 点图, 50
  - 椭圆, 52
  - 边缘图, 38
  - 分组回归拟合图, 13
  - 直方图, 32
  - 折线图, 62
  - LOESS 拟合图, 9
  - 针形图, 65
  - 惩罚 B 样条拟合图, 11
  - 回归拟合图, 6, 15
  - 残差面板, 95
  - 散点图, 2
  - 散点图矩阵, 86
  - 系列图, 49
  - 阶梯图, 66
  - 三维直方图, 82
  - 三维曲面图, 80
  - 矢量图, 68
- 图像格式, 189
- 图表模板, 3
- GraphAltBlock
  - 样式元素, 139
- GraphAnnoLine
  - 样式元素, 139
- GraphAnnoShape
  - 样式元素, 140
- GraphAnnoText
  - 样式元素, 139
- GraphAxisLines
  - 样式元素, 126
- GraphBackground
  - 样式元素, 129
- GraphBand
  - 样式元素, 138
- GraphBlock
  - 样式元素, 139
- GraphBorderLines
  - 样式元素, 127
- GraphBox
  - 样式元素, 137
- GraphBoxMean
  - 样式元素, 137
- GraphBoxMedian
  - 样式元素, 137
- GraphBoxWhisker
  - 样式元素, 138
- GraphColors
  - 样式元素, 123
- GraphConfidence
  - 样式元素, 135
- GraphConfidence2
  - 样式元素, 136
  - 样式元素用法, 20
- GraphContour
  - 样式元素, 138
- GraphData1
  - 样式元素, 130
- GraphData2
  - 样式元素, 131
- GraphData3
  - 样式元素, 131
- GraphData4
  - 样式元素, 131
- GraphData5
  - 样式元素, 131
- GraphData6
  - 样式元素, 132
- GraphData7
  - 样式元素, 132
- GraphData8
  - 样式元素, 132
- GraphData9
  - 样式元素, 132
- GraphData10
  - 样式元素, 133
- GraphData11
  - 样式元素, 133
- GraphData12
  - 样式元素, 133
- GraphDataDefault
  - 样式元素, 130, 168
  - 样式元素用法, 155-158, 167, 173
- GraphDataText
  - 样式元素, 128
- GraphEllipse
  - 样式元素, 138
- GraphError
  - 样式元素, 137
- GraphFit
  - 样式元素, 124, 125, 135
  - 样式元素用法, 16-18, 171, 172
- GraphFit2
  - 样式元素, 124, 125, 135
  - 样式元素用法, 171, 172
- GraphFloor
  - 样式元素, 129
- GraphFonts
  - 样式元素, 117, 118, 123, 125
- GraphFootnoteText
  - 样式元素, 128
- GraphGridLines
  - 样式元素, 127
- GraphHeaderBackground
  - 样式元素, 130
- GraphHistogram
  - 样式元素, 138
- GraphLabelText
  - 样式元素, 128
  - 样式元素用法, 173
- GraphLegendBackground
  - 样式元素, 129
- GraphOutlier
  - 样式元素, 134
- GraphOutlines
  - 样式元素, 127
- GraphPrediction
  - 样式元素, 136
- GraphPredictionLimits
  - 样式元素, 136
  - 样式元素用法, 16-18, 21, 22
- GraphReference
  - 样式元素, 128
  - 样式元素用法, 154
- GraphTitleText
  - 样式元素, 125, 128
- GraphUnicodeText
  - 样式元素, 129
- GraphValueText
  - 样式元素, 129
  - 样式元素用法, 25, 26, 29, 31
  - 样式元素用法, 165, 166
- GraphWalls
  - 样式元素, 126
- 希腊字母, 25
- GRIDDED, 另见 LAYOUT GRIDDED
- GRIDDISPLAY= 选项
  - LAYOUT OVERLAY, 50, 160, 162, 163, 165, 168, 173
- 网格, 127
- GROUP= 选项
  - REGRESSIONPLOT, 13
  - SCATTERPLOT, 13, 96-98, 100, 101, 103, 104
  - SERIESPLOT, 49
  - VECTORPLOT, 68
- 分组回归拟合图, 13
- GTL 语句
  - BANDPLOT, 16
  - BARCHART, 27, 28
  - BARCHARTPARM, 29, 31
  - BEGINGRAPH, 2, 87, 88, 90, 93, 94, 112, 154, 160, 173
  - BIHISTOGRAM3DPARM, 82, 83
  - BLOCKPLOT, 78
  - BOXPLOT, 44, 55, 96, 97, 99, 101, 103-105, 162, 163, 165
  - BOXPLOTPARM, 48
  - CELL, 98
  - CELLHEADER, 98
  - CONTINUOUSLEGEND, 72
  - CONTOURPLOTPARM, 70, 72, 74, 75
  - DEFINE STATGRAPH, 2
  - DENSITYPLOT, 36-38, 171, 172
  - DISCRETELEGEND, 13, 16, 49, 50, 52, 63, 64, 171, 173
  - DROPLINE, 40, 41
  - DYNAMIC, 154-158, 162, 163, 165, 167, 168, 171, 172
  - ELLIPSE, 52, 93, 94
  - ELLIPSEPARM, 54, 58, 60





### ELSE
- 175–178

### ENTRY
- 24–26, 97–99, 101

### ENTRY FOOTNOTE
- 29, 165

### ENTRY TITLE
- 2, 78, 160

### FRINGE PLOT
- 38

### HISTOGRAM
- 32–34, 36–38, 172

### HISTOGRAM PARM
- 34, 35

### IF
- 175–178

### LAYOUT DATALATTICE
- 108, 111

### LAYOUT DATAPANEL
- 106, 108, 109, 112

### LAYOUT GRIDDED
- 25, 26, 105
- AUTOALIGN= 选项, 25, 26
- COLUMNS= 选项, 105
- GTL 语句, 25, 26, 105
- ROWS= 选项, 105

### LAYOUT LATTICE
- 90, 92–94, 96–99, 101, 102, 104, 173
- COLUMNGUTTER= 选项, 90, 92–94, 99, 101, 173
- COLUMNS= 选项, 90, 92–94, 96–99, 101, 102, 104, 173
- GTL 语句, 90, 92–94, 96–99, 101, 102, 104, 173
- ROWDATARANGE= 选项, 102
- ROWGUTTER= 选项, 90, 92–94, 99, 101, 102
- ROWS= 选项, 90, 92–94, 96–99, 101, 102, 104, 173

### LAYOUT OVERLAY
- 2, 4, 50, 58, 60, 63, 64, 78, 98, 99, 101, 103, 155–158, 160, 162, 163, 165, 167, 168, 171–173
- DISCRETEOPTS= 选项, 162, 163, 165
- DISPLAY= 选项, 101
- END= 选项, 4, 58, 60
- GRIDDISPLAY= 选项, 50, 160, 162, 163, 165, 168, 173
- GTL 语句, 2, 4, 50, 58, 60, 63, 64, 78, 98, 99, 101, 103, 155–158, 160, 162, 163, 165, 167, 168, 171–173
- INCREMENT= 选项, 4, 58, 60
- INTEGER= 选项, 160
- LABEL= 选项, 4, 97–99, 160, 165, 171–173, 182
- LINEAROPTS= 选项, 4, 58, 60, 160, 173
- OFFSETMAX= 选项, 4, 78, 101, 103, 155–158, 167, 168
- OFFSETMIN= 选项, 4, 78, 101, 103, 155–158, 167, 168
- REVERSE= 选项, 50, 64
- SHORTLABEL= 选项, 162, 163, 165, 181, 182
- START= 选项, 4, 58, 60
- TICKVALUEFITPOLICY= 选项, 162, 163, 165
- TICKVALUELIST= 选项, 160
- TICKVALUESEQUENCE= 选项, 4, 58, 60
- TYPE= 选项, 50, 63, 64
- VIEWMAX= 选项, 58, 60
- VIEWMIN= 选项, 4, 58, 60
- WALLDISPLAY= 选项, 168, 169
- XAXISOPTS= 选项, 4, 58, 60, 63, 78, 101, 103, 155–158, 163, 167, 168, 171–173, 181, 182
- YAXISOPTS= 选项, 4, 50, 58, 60, 64, 97–99, 101, 103, 155, 160, 162, 163, 165, 167, 168, 173, 182

### LAYOUT OVERLAY3D
- 80–83
- GTL 语句, 80–83

### LAYOUT OVERLAY EQUATED
- 54, 55, 68–70, 72, 74, 75, 154
- GTL 语句, 54, 55, 68–70, 72, 74, 75, 154

### LAYOUT PROTOTYPE
- 106, 109, 111, 112
- GTL 语句, 106, 109, 111, 112

### LINEPARM
- 154
- GTL 语句, 154

### LOESS PLOT
- 9, 96–99, 101, 103

### MODEL BAND
- 20–22

### MVAR
- 24–26, 34, 60, 70, 72, 74, 75, 165
- GTL 语句, 24–26, 34, 60, 70, 72, 74, 75, 165

### NEEDLE PLOT
- 65

### NMVAR
- 60
- GTL 语句, 60

### NOTES
- 154, 160, 171–173
- GTL 语句, 154, 160, 171–173

### B-SPLINE PLOT
- 11, 78, 93, 94, 168
- GTL 语句, 11, 78, 93, 94, 168

### REFERENCE LINE
- 68, 168

### REGRESSION PLOT
- 6, 7, 13, 20–22, 24–26, 168

### ROWAXES
- 102, 103
- GTL 语句, 102, 103

### SCATTER PLOT
- 2, 4, 6, 7, 9, 11, 13, 16, 20–22, 24–26, 41, 50, 52, 54, 58, 60, 63, 64, 75, 78, 90, 92–94, 96–99, 101, 103–106, 109, 111, 112, 155–158, 167, 168

### SCATTER PLOT MATRIX
- 87, 88

### SERIES PLOT
- 16, 40, 41, 49, 63, 64, 160, 173

### SIDE PLOT
- 101

### STEP PLOT
- 66

### SURFACE PLOT PARM
- 80, 81

### VECTOR PLOT
- 68

### HALIGN= 选项
- DISCRETE LEGEND, 52
- ENTRY FOOTNOTE, 29, 165

### HBAR
- PROC SGPLOT, 28

### HBOX
- PROC SGPLOT, 45

### height
- 189

### HISTOGRAM
- BINAXIS= 选项, 33
- END LABELS= 选项, 34
- GTL 语句, 32–34, 36–38, 172
- PRIMARY= 选项, 172
- PROC SGPLOT, 32, 33, 36, 37, 123–125
- SHOW BINS 选项, 32, 36, 37
- histogram, 32
- three-dimensional, 82

### HISTOGRAM PARM
- GTL 语句, 34, 35

### HLINE
- PROC SGPLOT, 64

### HTML 目标
- v, 181, 187–189, 191

### IF
- GTL 语句, 175–178

### IMAGE DPI= 选项
- 189

### INCREMENT= 选项
- LAYOUT OVERLAY, 4, 58, 60

### individual graph access
- 188

### infinite
- 参见 loop

### INSET
- PROC SGPLOT, 26

### inset text
- 23

### INTEGER= 选项
- LAYOUT OVERLAY, 160

### item store
- 191

### JOURNAL 样式
- 140, 141

### JOURNAL2 样式
- 141

### KDE 过程
- 参见 PROC KDE

### KERNEL 选项
- DENSITY PLOT, 36, 38, 172

### KEYLEGEND
- PROC SGPLOT, 16, 52, 53

### label
- axis, 160, 163
- short, 163

### LABEL= 选项
- LAYOUT OVERLAY, 4, 97–99, 160, 165, 171–173, 182

### LABELFAR= 选项
- BOX PLOT, 163, 165

### labels
- null, 42

### LATEX 目标
- 191

### LATTICE
- 参见 LAYOUT LATTICE

### LAYOUT DATALATTICE
- GTL 语句, 108, 111

### LAYOUT DATAPANEL
- GTL 语句, 106, 108, 109, 112

### LAYOUT GRIDDED
- AUTOALIGN= 选项, 25, 26

### legend
- continuous, 72, 172
- discrete, 13, 16, 49, 50, 52, 63, 64, 171–173
- inside, 52, 171

### LEGENDLABEL= 选项
- DENSITYPLOT, 172
- ELLIPSE, 52
- SCATTERPLOT, 50
- SERIESPLOT, 16

### line
- drop, 40
- plot, 62
- reference, 68

### LINEAROPTS= 选项
- LAYOUT OVERLAY, 4, 58, 60, 160, 173

### LINEATTRS= 选项
- DENSITYPLOT, 172
- PBSPLINEPLOT, 168
- SERIESPLOT, 16, 40, 41
- VECTORPLOT, 68

### LINEPARM
- GTL 语句, 154

### LINK
- PROC TEMPLATE, 184

### LISTING
- 目标, 73, 151, 188, 189, 191, 193
- 样式, 140

### LOCATION= 选项
- DISCRETELEGEND, 52
- ENTRY, 97

### LOESS
- PROC SGPLOT, 9

### loess fit plot
- 9

### LOESSPLOT
- GTL 语句, 9, 96–99, 101, 103

### loop
- 参见 infinite

### macro
- ModStyle, 14, 145–147, 149
- ModTmplt, 166, 185
- variables, 24–26, 34, 35, 60, 61, 70, 72, 74, 75, 165

### MARKERATTRS= 选项
- SCATTERPLOT, 4, 50, 63, 64, 74, 75, 155–158, 168
- STEPPLOT, 66

### MARKERCHARACTER= 选项
- SCATTERPLOT, 41, 96–98, 100, 101, 103, 104

### MATRIX
- PROC SGSCATTER, 87

### MODELBAND
- DATATRANSPARENCY= 选项, 21, 22
- DISPLAY= 选项, 21, 22
- FILLATTRS= 选项, 21, 22
- GTL 语句, 20–22
- OUTLINEATTRS= 选项, 21, 22

### ModStyle 宏
- 14, 145–147, 149

### ModTmplt 宏
- 166, 185

### MVAR
- GTL 语句, 24–26, 34, 60, 70, 72, 74, 75, 165

### name of a graph
- 191

### NAME= 选项
- BANDPLOT, 16, 17
- CONTOURPLOTPARM, 72
- DENSITYPLOT, 172
- ELLIPSE, 52
- REGRESSIONPLOT, 13
- SERIESPLOT, 50
- SCATTERPLOT, 16, 49

### NEEDLE
- PROC SGPLOT, 65

### needle plot
- 65

### NEEDLEPLOT
- GTL 语句, 65

### NMVAR
- GTL 语句, 60

### NOAUTOLEGEND 选项
- PROC SGPLOT, 7–9, 11, 26, 44, 45, 68

### NORMAL 选项
- DENSITYPLOT, 37

### NOTES
- GTL 语句, 154, 160, 171–173

### null labels
- 42

### observation selection
- 42

### ODS EXCLUDE 语句
- 187

### ODS GRAPHICS 语句
- 154, 187

### ODS OUTPUT 语句
- 23, 46, 156, 163, 165, 166, 170, 187, 194

### ODS PATH 语句
- 154, 191–193

### ODS SELECT 语句
- 187

### ODS TRACE 语句
- 154, 191

### OFFSETMAX= 选项
- LAYOUT OVERLAY, 4, 78, 101, 103, 155–158, 167, 168

### OFFSETMIN= 选项
- LAYOUT OVERLAY, 4, 78, 101, 103, 155–158, 167, 168

### order of statements
- 20, 76, 155, 169

### ORIENT= 选项
- BARCHART, 27
- BARCHARTPARM, 31
- BOXPLOT, 45
- BOXPLOTPARM, 48

### OUTLINEATTRS= 选项
- BANDPLOT, 16, 17
- ELLIPSEPARM, 58, 60
- MODELBAND, 21, 22

### OVERLAY
- 参见 LAYOUT OVERLAY

### OVERLAY3D
- 参见 LAYOUT OVERLAY3D

### OVERLAY EQUATED
- 参见 LAYOUT OVERLAY EQUATED

### PANELBY
- PROC SGPANEL, 106, 108, 111, 112

### PARENT= 选项
- style statement, 72, 116, 118, 120, 123, 125–141, 149, 151

### PATTERN= 选项
- PBSPLINEPLOT, 168

### PBSPLINE
- PROC SGPLOT, 11

### PBSPLINEPLOT
- COLOR= 选项, 168
- GTL 语句, 11, 78, 93, 94, 168
- LINEATTRS= 选项, 168
- PATTERN= 选项, 168
- THICKNESS= 选项, 168

### penalized B-spline fit plot
- 11

### PLOT
- PROC SGSCATTER, 91, 93

### PLOTS= 选项
- 189, 190

### PostScript
- 189

### prediction limits
- 15

### PRIMARY= 选项
- BOXPLOT, 163, 165
- HISTOGRAM, 172

### PROC BOXPLOT
- 45, 46

### PROC KDE
- 37, 155, 156, 168, 196

### PROC SGPANEL
- PANELBY, 106, 108, 111, 112
- SCATTER, 106, 108, 111, 112

### PROC SGPLOT
- BAND, 16
- DENSITY, 36, 37, 123–125
- DOT, 50
- ELLIPSE, 52, 53
- HBAR, 28
- HBOX, 45
- HISTOGRAM, 32, 33, 36, 37, 123–125
- HLINE, 64
- INSET, 26
- KEYLEGEND, 16, 52, 53
- LOESS, 9
- NEEDLE, 65
- NOAUTOLEGEND 选项, 7–9, 11, 26, 44, 45, 68
- PBSPLINE, 11
- REFPLINE, 68
- REG, viii, 7, 8, 13–15, 26, 118, 120, 125
- SCATTER, 3, 4, 16, 52, 53, 143
- SERIES, 16, 49, 143
- STEP, 67
- TMPLOUT= 选项, 8
- VBAR, 28
- VBOX, 44
- VECTOR, 68
- VLINE, 63
- XAXIS, 4
- YAXIS, 4

### PROC SGRENDER
- 3
- DYNAMIC, 156–158

### PROC SGSCATTER
- COMPARE, 88, 89
- MATRIX, 87
- PLOT, 91, 93
- TMPLOUT= 选项, 89

### PROC TEMPLATE
- DELETE, 161, 166, 192
- LINK, 184
- SOURCE, 73, 116, 149, 159, 162, 171, 184

### PROC UNIVARIATE
- 37, 38, 46

### PROTOTYPE
- 参见 LAYOUT PROTOTYPE

### PS 目标
- 191

### reference line
- 68

### REFERENCELINE
- GTL 语句, 68, 168

### REFLINE
- PROC SGPLOT, 68

### REG
- PROC SGPLOT, viii, 7, 8, 13–15, 26, 118, 120, 125, 120, 125

### regression fit plot
- 6, 15

### REGRESSIONPLOT
- CLI= 选项, 20–22
- CLM= 选项, 20–22
- DEGREE= 选项, 7, 13, 20–22, 24–26, 168
- GROUP= 选项, 13
- GTL 语句, 6, 7, 13, 20–22, 24–26, 168
- NAME= 选项, 13

### residual panel
- 95

### resolution
- 189

### Results window
- 191

### REVERSE= 选项
- LAYOUT OVERLAY, 50, 64

### RGB (red, green, blue) color
- 22

### ROWAXES
- GTL 语句, 102, 103

### ROWDATARANGE= 选项
- LAYOUT LATTICE, 102

### ROWGUTTER= 选项
- LAYOUT LATTICE, 90, 92–94, 99, 101, 102

### ROWS= 选项
- LAYOUT GRIDDED, 105
- LAYOUT LATTICE, 90, 92–94, 96–99, 101, 102, 104, 173

### ROWVARS= 选项
- SCATTERPLOTMATRIX, 88

### RTF
- 目标, v, 187–189, 191
- 样式, 117, 140

### SCATTER
- PROC SGPANEL, 106, 108, 111, 112
- PROC SGPLOT, 3, 4, 16, 52, 53, 143

### scatter plot
- 2

### scatter plot matrix
- 86

### SCATTERPLOT
- COLOR= 选项, 4, 168
- DATALABEL= 选项, 4
- DATATRANSPARENCY= 选项, 58, 60
- GROUP= 选项, 13, 96–98, 100, 101, 103, 104
- GTL 语句, 2, 4, 6, 7, 9, 11, 13, 16, 20–22, 24–26, 41, 50, 52, 54, 58, 60, 63, 64, 75, 78, 90, 92–94, 96–99, 101, 103–106, 109, 111, 112, 155–158, 167, 168
- LEGENDLABEL= 选项, 50
- MARKERATTRS= 选项, 4, 50, 63, 64, 74, 75, 155–158, 168
- MARKERCHARACTER= 选项, 41, 96–98, 100, 101, 103, 104
- NAME= 选项, 50
- SIZE= 选项, 4, 168
- SYMBOL= 选项, 4, 168
- XERRORLOWER= 选项, 50, 64
- XERRORUPPER= 选项, 50, 64
- XERRORLOWER= 选项, 63

### SCATTERPLOTMATRIX
- DIAGONAL= 选项, 87
- ELLIPSE= 选项, 87
- GTL 语句, 87, 88
- ROWVARS= 选项, 88

### selection
- observation, 42

### SERIES
- PROC SGPLOT, 16, 49, 143

### series plot
- 49

### SERIESPLOT
- CONNECTORDER= 选项, 16





- DISPLAY= 选项, 160
- GROUP= 选项, 49
- GTL 语句, 16, 40, 41, 49, 63, 64, 160, 173
- LEGENDLABEL= 选项, 16
- LINEATTRS= 选项, 16, 40, 41
- NAME= 选项, 16, 49
- SGPANEL 过程, 参见 PROC SGPANEL
- SGPLOT 过程, 参见 PROC SGPLOT
- SGRENDER 过程, 参见 PROC SGRENDER
- SGSCATTER 过程, 参见 PROC SGSCATTER
- 短标签, 163
- SHORTLABEL= 选项
  - 布局叠加, 162, 163, 165, 181, 182
- SHOWBINS 选项
  - 直方图, 32, 36, 37
- 侧边栏
  - GTL 语句, 101
- 大小, 189
- SIZE= 选项
  - 散点图, 4, 168
- 来源
  - PROC TEMPLATE, 73, 116, 149, 159, 162, 171, 184
- 特殊字符, 23
- 正方图, 54, 55, 70, 72, 74, 75, 154
- START= 选项
  - 布局叠加, 4, 58, 60
- STAT= 选项
  - 柱状图, 27, 28
- 语句顺序, 20, 76, 155, 169
- STATISTICAL 样式, 14, 41, 57, 67, 73, 116, 117, 121, 123–126, 140, 145–147, 149, 150
- 步骤
  - PROC SGPLOT, 67
- 阶梯图, 66
- STEPPLOT
  - DISPLAY= 选项, 66
  - GTL 语句, 66
  - MARKERATTRS= 选项, 66
- 样式
  - 样式语句, 117, 120, 121, 140, 141
  - 样式
    - ANALYSIS, 140
    - DEFAULT, 73, 116, 117, 124, 126, 140–144, 149, 150
    - JOURNAL, 140, 141
    - JOURNAL2, 141
    - LISTING, 140
    - RTF, 117, 140
    - STATISTICAL, 14, 41, 57, 67, 73, 116, 117, 121, 123–126, 140, 145–147, 149, 150
  - 样式元素
    - GraphAltBlock, 139
    - GraphAnnoLine, 139
    - GraphAnnoShape, 140
    - GraphAnnoText, 139
    - GraphAxisLines, 126
    - GraphBackground, 129
    - GraphBand, 138
    - GraphBlock, 139
    - GraphBorderLines, 127
    - GraphBox, 137
    - GraphBoxMean, 137
    - GraphBoxMedian, 137
    - GraphBoxWhisker, 138
    - GraphColors, 123
    - GraphConfidence, 135
    - GraphConfidence2, 136
    - GraphContour, 138
    - GraphData1, 130
    - GraphData2, 131
    - GraphData3, 131
    - GraphData4, 131
    - GraphData5, 131
    - GraphData6, 132
    - GraphData7, 132
    - GraphData8, 132
    - GraphData9, 132
    - GraphData10, 133
    - GraphData11, 133
    - GraphData12, 133
    - GraphDataDefault, 130, 168
    - GraphDataText, 128
    - GraphEllipse, 138
    - GraphError, 137
    - GraphFit, 124, 125, 135
    - GraphFit2, 124, 125, 135
    - GraphFloor, 129
    - GraphFonts, 117, 118, 123, 125
    - GraphFootnoteText, 128
    - GraphGridLines, 127
    - GraphHeaderBackground, 130
    - GraphHistogram, 138
    - GraphLabelText, 128
    - GraphLegendBackground, 129
    - GraphOutlier, 134
    - GraphOutlines, 127
    - GraphPrediction, 136
    - GraphPredictionLimits, 136
    - GraphReference, 128
    - GraphTitleText, 125, 128
    - GraphUnicodeText, 129
    - GraphValueText, 129
    - GraphWalls, 126
    - ThreeColorAllRamp, 134
    - ThreeColorRamp, 72, 134
    - TwoColorRamp, 133
- 样式元素用法
  - GraphConfidence, 16–18, 20–22
  - GraphConfidence2, 20
  - GraphDataDefault, 155–158, 167, 173
  - GraphFit, 16–18, 171, 172
  - GraphFit2, 171, 172
  - GraphLabelText, 173
  - GraphPredictionLimits, 16–18, 21, 22
  - GraphReference, 154
  - GraphValueText, 25, 26, 29, 31
  - GraphValueText, 165, 166
- 样式修改, 72, 116, 118, 120, 123, 125–141, 149, 151
- 样式语句
  - CLASS, 72, 117, 118, 123–140, 149, 151
  - PARENT= 选项, 72, 116, 118, 120, 123, 125–141, 149, 151
  - STYLE, 117, 120, 121, 140, 141
- 样式模板, 115
- 下标, 24
- 上标, 25
- 曲面图
  - 三维, 80
- SURFACEPLOTPARM
  - FILLATTRS= 选项, 81
  - GTL 语句, 80, 81
  - SURFACETYPE= 选项, 81
- SURFACETYPE= 选项
  - SURFACEPLOTPARM, 81
- SYMBOL= 选项
  - 散点图, 4, 168
- 模板
  - 使用 PROC SGPLOT 创建, 8
  - 使用 PROC SGSCATTER 创建, 89
  - 图, 3
  - 样式, 115
- TEMPLATE 过程, 参见 PROC TEMPLATE
- 模板存储, 191
- 文本插入, 23
- TEXTATTRS= 选项
  - 条目, 25, 26, 98
  - 条目脚注, 29, 165
- THICKNESS= 选项
  - PBSPLINEPLOT, 168
- 三维
  - 直方图, 82
  - 曲面图, 80
- ThreeColorAllRamp
  - 样式元素, 134
- ThreeColorRamp
  - 样式元素, 72, 134
- TICKVALUEFITPOLICY= 选项
  - 布局叠加, 162, 163, 165
- TICKVALUELIST= 选项
  - 布局叠加, 160
- TICKVALUESEQUENCE= 选项
  - 布局叠加, 4, 58, 60
- TITLE= 选项
  - 离散图例, 13
- TMPLOUT= 选项
  - PROC SGPLOT, 8
  - PROC SGSCATTER, 89
- 工具提示, 181
- 跟踪输出, 154, 159, 191
- TwoColorRamp
  - 样式元素, 133
- TYPE= 选项
  - 密度, 36, 37, 123–125
  - 椭圆, 52, 93, 94
  - 布局叠加, 50, 63, 64
- Unicode, 25, 26, 78, 117, 118, 129, 160
- UNIVARIATE 过程, 参见 PROC UNIVARIATE
- 未打包图, 159
- VALIDGN= 选项
  - 离散图例, 52
  - 条目, 24
- VALUEALIGN= 选项
  - 块图, 78
- VBAR
  - PROC SGPLOT, 28
- VBOX
  - PROC SGPLOT, 44
- VECTOR
  - PROC SGPLOT, 68
- 矢量图, 68
- VECTORPLOT
  - DATALABEL= 选项, 68
  - GROUP= 选项, 68
  - GTL 语句, 68
  - LINEATTRS= 选项, 68
- VIEWMAX= 选项
  - 布局叠加, 58, 60
- VIEWMIN= 选项
  - 布局叠加, 4, 58, 60
- VLINE
  - PROC SGPLOT, 63
- WALLDISPLAY= 选项
  - 布局叠加, 168, 169
- 宽度, 189
- 窗口环境, 191
- XAXIS
  - PROC SGPLOT, 4
- XAXISOPTS= 选项
  - 布局叠加, 4, 58, 60, 63, 78, 101, 103, 155–158, 163, 167, 168, 171–173, 181, 182
- XERRORLOWER= 选项
  - 散点图, 50, 64
- XERRORUPPER= 选项
  - 散点图, 50, 64
- YAXIS
  - PROC SGPLOT, 4
- YAXISOPTS= 选项
  - 布局叠加, 4, 50, 58, 60, 64, 97–99, 101, 103, 155, 160, 162, 163, 165, 167, 168, 173, 182
- YERRORLOWER= 选项
  - 散点图, 63
- YERRORUPPER= 选项
  - 散点图, 63

