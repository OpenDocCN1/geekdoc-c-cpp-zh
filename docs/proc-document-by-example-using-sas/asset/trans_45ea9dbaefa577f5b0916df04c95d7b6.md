

## 使用 ACTIVETITLE 和 ACTIVEFOOTN 选项覆盖标题

ACTIVETITLE 和 ACTIVEFOOTN 选项指示 SAS 使用当前 TITLE 和 FOOTNOTE 语句中的标题和脚注，而不是存储在 ODS 文档中的输出所带的标题和脚注。

在讨论使用 OBANOTE 语句对输出进行注释后，这些选项将变得更加有用。本章未显示示例，但在第 7 章“自定义输出”中有所介绍。

## 使用 WHERE= 子句重播

与 LIST 语句类似，在指定文档路径以对 ODS 输出进行子集化时，可以使用 WHERE= 选项。WHERE= 选项的语法在第 4 章“使用 DOCUMENT 过程列出文档”中已讨论。要指定感兴趣的路径，该章还列出了由前导和尾随下划线字符的特殊文档变量。您可以使用这些 WHERE= 子句为 REPLAY 语句选择输出。程序 5.4 演示了如何在路径名上组合 REPLAY 和 WHERE 选项。

```
Program 5.4: Replaying Using the WHERE Option
ods html(id=serious file) program5_4.html style=analysis;
ods pdf file="program5_4.pdf";
ods tagsets.excelxp file="program5_4.xml";
proc document name=mylib.firstdoc(read);
replay reg / dest=tags=excelbp;
run;

replay univariate(where=(_name_ = 'Moments'))
/ dest=html;
run;

replay univariate(where=(_path_ ? 'Height'))
/ dest=html;
run;

replay reg where=(sex='F') / dest=pdf;
run;
quit;
ods _all_ close;
```

请注意，与根本没有 WHERE 选项相比，这样可以更好地控制哪些输出发送到哪些目标。

在程序 5.4 中，REG 过程的输出被发送到电子表格目标，UNIVARIATE 过程的 Moments 输出被发送到 ID=blush 的 HTML 目标，Height 变量的输出被专门发送到 ID=serious 的 HTML 目标，而限制为 Sex=F 的 REG 过程输出被发送到 PDF 目标。请注意 WHERE 选项中 BY 变量 SEX 的用法。仅可在 WHERE 选项中使用原始分析中作为 BY 变量的一个变量。

此规则有个例外。如果要重播的对象是单个输出对象，则可以使用该输出对象中的任何变量作为 WHERE= 选项中的变量。本章后面的程序 5.8 演示了这一点。

## 重播输出对象的子集

SAS 9.3 通过允许重播输出对象的任何部分，扩展了 WHERE= 选项的适用范围。新关键字如下：_MIN_、_MAX_ 和 _OBS_。这些关键字仅用于 WHERE= 表达式。这些新关键字在表 5.1 中定义。此外，这些关键字仅可用于输出对象的 WHERE= 选项。

### 表 5.1：行子集变量

| 变量 | 说明 |
|---|---|
| _MIN_ | 第一个观测值的同义词，即输出中按显示顺序的顶行。_MIN_ 始终等于 1。 |
| _MAX_ | 输出对象中的观测值数量。 |
| _OBS_ | 指要打印的观测值编号。 |
| 变量名 | 存储输出表中的变量名。例如，用于生成输出表的 BY 组变量属于此类别。 |

直观指南可能会使此更清晰。显示 5.2 在实际表格的上下文中展示了这些定义。

### 显示 5.2：行子集示例

![](img/5e72b5a251c4c39180ac865deb58499c_141_0.png)

基本上，对输出对象的行进行子集化可以完全类似于您习惯用于对 SAS 表进行子集化的方式。但是请注意，不支持删除列。要使用此技术，您需要引用输出对象，而不是目录。在程序 5.4 中，要重播的输出对象是 UNIVARIATE 过程的 Height 分位数。有几种方法可以获取这些路径名；对于短作业，最简单的方法可能是使用 LIST 语句，然后将结果剪切并粘贴到代码中。

程序 5.5 演示了如何获取这些路径名。

```
Program 5.5: Replaying the First Row of an Output Object
proc document name=mylib.firstdoc;
title "Replaying Part of an ODS Table";
replay univariate1#bygroup1#Height#1#quantiles
(where=(_obs_ = 1)) / activate;
replay univariate1#bygroup2#Height#1#quantiles
(where=(_obs_ = 1));
run;
quit;
```

这将打印 SEX=F 和 SEX=M 的高度分位数表的第一行。分位数表的布局方式是最大值为第一行，因此它打印最大值。输出 5.4 显示了此效果。

### 输出 5.4：重播第一行

![](img/5e72b5a251c4c39180ac865deb58499c_142_0.png)

如果您不想记住完整的路径名，也可以尝试使用 WHERE= 选项列出路径，如程序 5.6 所示。严格来说，程序 5.6 应该放在 LIST 语句的讨论中，但在重播时，一个常见问题是确保您有有效的对象可重播。使用 LIST 语句可帮助您精确定位文档将重播的内容，当您将 LIST 语句替换为 REPLAY 语句时。暂时，您可以从 LIST 输出中剪切并粘贴，以在 DOCUMENT 过程代码中使用路径名。

### 程序 5.6：重播哪个路径？

```
ods html file=program_5.6.html;
proc document name=my_lib.firstdoc;
title 'Replaying Part of an ODS Table.';
list where=(where=(upcase( path ) ? 'HEIGHT' and upcase( name ) = 'QUANTILES' and upcase( type )='TABLE')) / levels=all bygroups;
run;
quit;
ods html close;
```

ODS 路径名区分大小写；使用 UPCASE 函数可以消除搜索时的顾虑。

### 输出 5.5：使用 LIST 语句获取输出对象的路径

| 列出的内容：MyLib.FirstDoc.Univariate#1(where=(UPCASE(_path_) contains 'HEIGHT' and (UPCASE(_name_)='QUANTILES') and (UPCASE(_type_)='TABLE'))) |
|---|
| 排序方式：插入 |
| 级别数：全部 |
| Obs | 路径 | 类型 | 性别 |
|---|---|---|---|
| 1 | \Univariate#1\ByGroup1\#1\Height#1\Quantiles#1 | 表 | F |
| 2 | \Univariate#1\ByGroup2\#1\Height#1\Quantiles#1 | 表 | M |

程序 5.7 展示了如何在 WHERE= 子句中使用 _OBS_、_MAX_ 和 _MIN_ 来打印表格的最后五行的另一个示例。

```
Program 5.7: Replaying the Last Five Rows of a SAS Table
proc document name=mylib.firstdoc;
title 'Replaying Part of an ODS Table';
replay univariate#1\bygroup1#1\height#1\quantiles#1 (where=(_obs_ >= _max_ - 5));
run;
quit;
```

### 输出 5.6：输出对象的最后五行

UNIVARIATE 过程
变量：Height

性别=F

| 分位数 | 估计值 |
|---|---|
| 50% 中位数 | 62.5 |
| 25% Q1 | 56.5 |
| 10% | 51.3 |
| 5% | 51.3 |
| 1% | 51.3 |
| 0% 最小值 | 51.3 |

## 重播 MEANS 表的部分内容

在程序 5.8 中，PROC MEANS 输出的行被选择性地重播。虽然此示例将使用 OUTPUT 目标再次介绍，但此处也有介绍。此方法很方便，因为当您只想创建输出的子集时，不必经过创建其他 SAS 文件的步骤。此功能是 SAS 9.3 中的新功能。为求多样化，此示例演示了 PDF 输出，尽管此功能与所有目标均等效。

### 程序 5.8：重播输出表的一部分

```
ods pdf file="programs\8.pdf";
proc document name=mylib.quickstart;
replay means\summary(where=(type='SUV'));
run;
quit;
ods pdf close;
```

输出 5.7 中的 PDF 输出显示，仅生成与 SUV 相关的输出。请注意，程序 5.8 使用了“type=SUV”。在此示例中，变量 TYPE 指输出表中名为 type 的变量。有一个名为 _TYPE_ 的 ODS 文档变量，也可以在 WHERE 语句中使用。

### 输出 5.7：输出 MEANS 过程输出的子集

| 原产地 | 类型 | 观测数 | 变量 | 标签 | 缺失数 | 平均值 | 最大值 | 最小值 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 亚洲 | SUV | 25 | MSRP | | 0 | 29569.00 | 64800.00 | 17163.00 |
| | | | Invoice | | 0 | 26916.48 | 56455.00 | 16949.00 |
| | | | EngineSize | 发动机大小 (L) | 0 | 3.4720000 | 5.6000000 | 2.0000000 |
| | | | Cylinders | | 0 | 6.0000000 | 8.0000000 | 4.0000000 |
| | | | Horsepower | | 0 | 214.1600000 | 325.0000000 | 130.0000000 |
| | | | MPG_City | MPG (城市) | 0 | 17.3200000 | 22.0000000 | 13.0000000 |
| | | | MPG_Highway | MPG (高速公路) | 0 | 21.6800000 | 27.0000000 | 17.0000000 |
| | | | Weight | 重量 (LBS) | 0 | 4108.04 | 5590.00 | 3020.00 |
| | | | Wheelbase | 轴距 (IN) | 0 | 108.0400000 | 129.000000 | 98.0000000 |
| | | | Length | 长度 (IN) | 0 | 184.8400000 | 208.0000000 | 163.0000000 |
| 欧洲 | SUV | 10 | MSRP | | 0 | 48346.00 | 76870.00 | 25995.00 |
| | | | Invoice | | 0 | 44291.30 | 71540.00 | 23969.00 |
| | | | EngineSize | 发动机大小 (L) | 0 | 3.9500000 | 5.0000000 | 2.5000000 |
| | | | Cylinders | | 0 | 7.2000000 | 8.0000000 | 6.0000000 |
| | | | Horsepower | | 0 | 263.1000000 | 340.0000000 | 174.0000000 |

## 重播输出对象部分需要谨慎

在 REPLAY 语句中使用 WHERE= 选项对输出对象进行子集化的方法，在您自己将表导入文档时效果最佳。如果您彻底了解 ODS 用于存储输出的底层表格格式，此技术也能为您带来好处。通常，ODS 以与打印输出不相似的布局存储信息。请考虑程序 5.9，它将 MEANS 过程的输出添加到文档中。

### 程序 5.9：过程代码的存储方式可能与其显示方式不同

```
ods document name=mylib.firstdoc;
proc means data=sashelp.class;
class sex;
run;
ods document close;
ods html file=program5_9.html;
proc document name=mylib.firstdoc;
setlabel means#1 'Demonstration of Subsetting from Chapter 5';
run;
ods output summary=example;
replay means\summary(where=(_obs_ = 1));
run;
ods output close;
quit;
```

