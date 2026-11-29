

## 7.8 调试宏错误

许多人发现编写宏并不困难。然而，调试宏则是另一回事。本节介绍了简化调试过程的技术。

**避免宏错误**

尽可能先使用标准 SAS 代码开发程序。然后，在代码无错误后，逐个功能添加宏逻辑。添加 %MACRO 和 %MEND 语句。当这些语句正常工作后，逐个添加宏变量，以此类推，直到宏完成且无错误。

**引号问题**

宏处理器不会解析单引号内的宏。为规避此问题，每当引用宏或宏变量并希望 SAS 解析它时，请使用双引号。例如，下面是两个包含名为 &MONTH 的宏变量的 TITLE 语句。如果 &MONTH 的值为 January，则带双引号的标题中 SAS 会将 January 替换进去，而带单引号的标题则不会。

| 原始语句 | 解析后的语句 |
|---|---|
| TITLE 'Report for &month'; | TITLE 'Report for &month'; |
| TITLE "Report for &month"; | TITLE "Report for January"; |

**调试宏的系统选项**

这五个系统选项会影响 SAS 在日志中写入的消息类型。默认设置以粗体显示。

| 选项 | 替代项 | 说明 |
|---|---|---|
| **MERROR** | NOMERROR | 启用此选项后，如果调用 SAS 找不到的宏，SAS 会发出警告。 |
| **SERROR** | NOSERROR | 启用此选项后，如果使用 SAS 找不到的宏变量，SAS 会发出警告。 |
| **MLOGIC** | NOMLOGIC | 启用此选项后，SAS 会在日志中打印宏执行的详细信息。 |
| **MPRINT** | NOMPRINT | 启用此选项后，SAS 会在日志中打印宏生成的标准 SAS 代码。 |
| **SYMBOLGEN** | NOSYMBOLGEN | 启用此选项后，SAS 会在日志中打印宏变量的值。 |

虽然您希望 MERROR 和 SERROR 选项始终处于开启状态，但您可能只想在调试时逐个开启 MLOGIC、MPRINT 和 SYMBOLGEN，因为它们往往会使日志难以阅读。要开启（或关闭）它们，请使用 OPTIONS 语句，例如：

```
OPTIONS MPRINT NOSYMBOLGEN NOMLOGIC;
```

**MERROR 消息**

如果 SAS 找不到宏，且 MERROR 选项处于开启状态，则 SAS 会打印此消息：

```
WARNING: Apparent invocation of macro SAMPLE not resolved.
```

检查宏名称是否拼写错误。

**SERROR 消息**

如果 SAS 在开放代码中难以解析宏变量，且 SERROR 选项处于开启状态，则 SAS 会打印此消息：

```
WARNING: Apparent symbolic reference FLOWER not resolved.
```

检查宏变量名称是否拼写错误。如果名称拼写正确，则作用域可能有误。检查是否在宏外部使用了局部变量。有关局部宏变量和全局宏变量的定义，请参见第 7.1 节。

**MLOGIC 消息**

当 MLOGIC 选项处于开启状态时，SAS 会在日志中打印描述宏处理器操作的消息。下面是一个名为 %SAMPLE 的宏：

```
%MACRO sample(flowertype=);
    PROC PRINT DATA = flowersales;
        WHERE Variety = "&flowertype";
    RUN;
%MEND sample;
```

如果使用 MLOGIC 选项运行 %SAMPLE，您的日志将如下所示：

```
24     OPTIONS MLOGIC;
25     %sample(flowertype=Anthurium)
MLOGIC(SAMPLE):  Beginning execution.
MLOGIC(SAMPLE):  Parameter FLOWERTYPE has value Anthurium
MLOGIC(SAMPLE):  Ending execution.
```

**MPRINT 消息**

当 MPRINT 选项处于开启状态时，SAS 会在日志中打印显示宏生成的 SAS 语句的消息。如果使用 MPRINT 选项运行 %SAMPLE，您的日志将如下所示：

```
36     OPTIONS MPRINT;
37     %sample(flowertype=Anthurium)
MPRINT(SAMPLE):   PROC PRINT DATA = flowersales;
MPRINT(SAMPLE):   WHERE Variety = "Anthurium";
MPRINT(SAMPLE):   RUN;
```

**SYMBOLGEN 消息**

当 SYMBOLGEN 选项处于开启状态时，SAS 会在日志中打印显示每个宏变量解析后值的消息。如果使用 SYMBOLGEN 选项运行 %SAMPLE，您的日志将如下所示：

```
30     OPTIONS SYMBOLGEN;
31     %sample(flowertype=Anthurium)
SYMBOLGEN:  Macro variable FLOWERTYPE resolves to Anthurium
```

# 8

> “图表揭示发现，如同花苞绽放鲜花。”

亨利·D·哈伯德

摘自 Willard Cope Brinton 1939 年著作《图表呈现》。

# 第 8 章

# 可视化您的数据

- 8.1 ODS 图形概念 228
- 8.2 创建条形图 230
- 8.3 创建直方图和密度曲线 232
- 8.4 创建箱线图 234
- 8.5 创建散点图 236
- 8.6 创建系列图 238
- 8.7 创建拟合曲线 240
- 8.8 控制轴和参考线 242
- 8.9 控制图例和插图 244
- 8.10 自定义图表属性 246
- 8.11 创建分面图 248
- 8.12 指定图像属性和保存图形输出 250

## 8.1 ODS 图形概念

ODS 图形旨在以最小的努力为您提供高质量的图表。正如您所料，ODS 图形是输出传递系统的扩展，但它创建的是图表而非表格输出，并且使用与 ODS 表格输出相同的目标和样式来生成图表。从 SAS 9.3 开始，ODS 图形是 Base SAS 的一部分，因此您无需许可任何其他产品。¹

**在统计过程中使用 ODS 图形**

超过 80 个统计过程能够使用 ODS 图形生成图表。其中包括来自 Base SAS、SAS/STAT、SAS/ETS 和 SAS/QC 的过程。² 运行这些过程时，ODS 图形将生成专门针对该类型分析设计的图表。

从 SAS 9.3 开始，在 Microsoft Windows 和 UNIX 的 SAS 窗口环境中，ODS 图形默认处于开启状态。在批处理模式或其他操作环境中运行时，ODS 图形默认处于关闭状态。要启用此功能，请在任何统计过程之前将此语句插入您的程序中：

```sas
ODS GRAPHICS ON;
```

支持 ODS 图形的统计过程将随后创建相应的图表。

您无需关闭 ODS 图形，但如果您希望关闭它（无论是为了加快程序运行速度，还是仅仅因为您不需要图表），请使用此语句：

```sas
ODS GRAPHICS OFF;
```

请注意，ODS GRAPHICS 不是目标（如 HTML 或 PDF）。您打开和关闭 ODS 目标；您开启或关闭 ODS GRAPHICS。

**使用 ODS 图形创建独立图表**

ODS 图形还包括一组旨在创建独立图表（即未嵌入统计过程输出的图表）的过程。SGPLOT 和 SGPanel 过程就是其中两个。由于这些过程始终生成图表，即使在批处理模式下，您也不需要指定 ODS GRAPHICS ON 语句。但是，仍有可能需要使用此语句来指定图形选项。

SGPLOT 过程创建单单元图表，而 SGPanel 可以根据分类变量创建多单元图表。各种类型的图表分为三大类。

| 类别 | 图表类型 |
| :--- | :--- |
| X Y 图 | band, bubble, ellipse, high-low, loess, needle, penalized B-spline, regression, scatter, series, step, 和 vector |
| 连续分布 | box, density, 和 histogram |
| 分类分布 | dot, bar, 和 line |

在同一类别中，只要组合合理，您可以叠加多个图表。本章介绍最常见的图表类型。其他图表使用类似的语法和选项。

**ODS 目标**

从 SAS 9.3 开始，在 Microsoft Windows 和 UNIX 的 SAS 窗口环境中，您的图表默认将以 HTML 渲染。在批处理模式和其他操作环境中运行时，传统的 LISTING 目标仍然是默认目标。有关控制目标的信息，请参见第 5 章。

**保存图表**

同样从 SAS 9.3 开始，图表被写入您的 WORK 库，因此在退出 SAS 时会被删除。这很好，因为它可以防止磁盘被旧图表杂乱堆积。有关如何保存图表的信息，请参见第 8.12 节。

**图表样式**

ODS 样式模板控制输出的整体外观。您可以对图表和表格输出使用相同的样式模板。但是，某些样式比其他样式更适合统计图形。下表列出了推荐用于统计结果的样式。

| 所需输出 | 样式名称 | 目标默认值 |
|---|---|---|
| 彩色 | ANALYSIS | |
| | HTMLBLUE | HTML |
| | LISTING | LISTING（仅图表） |
| | PRINTER | PRINTER, PDF, PS |
| | RTF | RTF |
| | STATISTICAL | |
| 灰度 | JOURNAL | |
| 黑白 | JOURNAL2 | |

您可以在目标的 ODS 语句中使用 STYLE= 选项为图表指定样式。例如，要在 LISTING 目标中生成灰度图形，请使用此语句：

```
ODS LISTING STYLE = JOURNAL;
```

对于 LISTING 目标，STYLE= 选项仅适用于图形输出；表格输出仍以文本呈现。请记住，每个目标都有关联的默认样式，因此如果更改图表的目标，其外观也可能随之改变。

**查看 ODS 图形**

在 SAS 窗口环境中生成 ODS 图形时，结果查看器窗口通常会打开并显示您的结果。但是，使用 LISTING 目标时，图表不会自动显示。您可以通过在结果窗口中双击其图表图标来查看任何图表。³

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_245_0.png)

¹ ODS 图形与 SAS/GRAPH 不同。SAS/GRAPH 需单独许可并生成更多类型的图表。SAS/GRAPH 生成的图表基于设备；ODS 图形生成的图表基于模板。

² SAS/STAT、SAS/ETS 和 SAS/QC 需单独许可。

³ 如果您已启用可编辑图表（使用 SGE=ON 选项），则还可以从结果窗口打开 ODS 图形编辑器。有关详细信息，请参见 SAS 帮助和文档。

