

## 输出 7.5a：显示分页的详细列表（部分列已省略）

| Obs | 路径 | 类型 | 标签 | 分页 |
|---|---|---|---|---|
| 1 | \Tabulate#1 | 目录 | Tabulate 过程 | |
| 2 | \Tabulate#1\Report#1 | 目录 | 交叉汇总报告 | |
| 3 | \Tabulate#1\Report#1\Table#1 | 表格 | 表 1 | 之前 |
| 4 | \Tabulate#1\Report#1\Table#2 | 表格 | 表 2 | 之前 |
| 5 | \Tabulate#1\Report#1\Table#3 | 表格 | 表 3 | 之前 |

![](img/5e72b5a251c4c39180ac865deb58499c_209_0.png)

一个对象之前和之后最多只能各有一个分页。多次运行 OBPAGE 不会创建额外的空白页。

程序 7.6 展示了更多分页示例，这次包括分页后的情况。

## 程序 7.6：列出分页

```
ods html file='pbtest.html';
title "Page Breaks";
proc document name=example(write);
copy mylib.first.document#1#1 bygroup1^height to ^;
copy mylib.first.document#1#1 bygroup2^height to ^;
run;

dir height#1;
obpage moments / after;
obpage basicmeasures;
dir ^^;
dir
list; /levels=all details;
run;
replay;
num;
quit;
ods html close;
```

- 在对象之后添加分页。OBPage_object_ 会插入分页前分页。
- 第二条 OBPAGE 语句在 BasicMeasures 对象开头插入一个分页。这两个分页会合并为一个，您可以通过重播文档自行验证。

## 输出 7.6：更多分页

| Obs | 路径 | 类型 | 字节大小 | 创建时间 | 修改时间 | 符号链接 | 模板 | 标签 | 分页 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Weight#1 | 目录 | | 11APR2012:23:25:47 | 11APR2012:23:25:47 | | | Height | |
| 2 | Weight#1Moments#1 | 表格 | 619 | 11APR2012:23:25:47 | 11APR2012:23:25:47 | | base univariate Moments | 矩 | 之前和之后 |
| 3 | Weight#1\Weight#1Measures#1 | 表格 | 526 | 11APR2012:23:25:47 | 11APR2012:23:25:47 | | base univariate Measures | 位置和变异性的基本措施 | 之前 |
| 4 | Weight#1\TestsForLocation#1 | 表格 | 578 | 11APR2012:23:25:47 | 11APR2012:23:25:47 | | base univariate Location | 位置检验 | |
| 5 | Weight#1Quantiles#1 | 表格 | 601 | 11APR2012:23:25:47 | 11APR2012:23:25:47 | | base univariate Quantiles | 分位数 | |
| 6 | Weight#1ExtremeObs#1 | 表格 | 412 | 11APR2012:23:25:47 | 11APR2012:23:25:47 | | base univariate ExtObs | 极端观测值 | |
| 7 | Weight#2 | 目录 | | 11APR2012:23:25:47 | 11APR2012:23:25:47 | | | Height | |
| 8 | Weight#2Moments#1 | 表格 | 621 | 11APR2012:23:25:47 | 11APR2012:23:25:47 | | base univariate Moments | 矩 | 之前 |
| 9 | Weight#2\Weight#2Measures#1 | 表格 | 526 | 11APR2012:23:25:47 | 11APR2012:23:25:47 | | base univariate Measures | 位置和变异性的基本措施 | |
| 10 | Weight#2\TestsForLocation#1 | 表格 | 578 | 11APR2012:23:25:47 | 11APR2012:23:25:47 | | base univariate Location | 位置检验 | |
| 11 | Weight#2Quantiles#1 | 表格 | 601 | 11APR2012:23:25:47 | 11APR2012:23:25:47 | | base univariate Quantiles | 分位数 | |
| 12 | Weight#2ExtremeObs#1 | 表格 | 412 | 11APR2012:23:25:47 | 11APR2012:23:25:47 | | base univariate ExtObs | 极端观测值 | |

## 在某些过程中，OBPAGE 语句可能会被忽略

如果过程的模板中有其自己的 NEWPAGE 语句，则该语句会替换文档中的分页指令。在这种情况下，必须通过编辑模板来禁用 NEWPAGE 属性。模板在第 11 章“使用模板”中介绍。但是，由于 SQL 过程非常流行，这里以及模板章节中都对其进行了说明。SQL 过程的分页问题在第 11 章中得到解决。

## 程序 7.7：调整分页

```
Program 7.7: Adjusting the Pagination
ods pdf file="program 7.7.pdf";
proc document name=my.lib.chap7;
title 'Replay #1 - Paging';
dir example\eg;
obpage parameterestimates;
run;
replay / activetitle;
run;
quit;
ods pdf close;
```

ACTIVETITLE 选项确保 TITLE 语句显示为此示例设置的标题，而不是将对象保存到文档时生效的标题。

## 输出 7.7：示例报告的修改后分页

![](img/5e72b5a251c4c39180ac865deb58499c_211_0.png)

## OB TITLE 语句

OB TITLE 语句修改保存的输出对象的标题。保存对象的标题是对象首次发送到 ODS DOCUMENT 目标时 TITLE<n> 的值。

### OB TITLE 语句的语法

```
OB TITLE<n> path [ <text> | SHOW]
```

与 TITLE 语句一样，n 的默认值为 1，如果省略 TEXT 参数，则保存的标题设置为空。同样，与全局 TITLE 语句一样，如果设置空标题，还会擦除所有编号更高的标题。程序 7.8 演示了如何为名为 Parameterestimates 的输出对象添加一些标题。

### 文本大小限制

```
<n> can go as high as 10 for the OB TITLE, OBSTITLE, OBANOTE, OBBNOTE, and OBFOOTN statements.
The text string may have no more than 32,767 characters.
```

说明 SHOW 选项的示例从第 7.11 程序之后的专门章节开始。

## 程序 7.8：设置示例报告中的标题

```
ods pdf file="program7_8.pdf";
proc document name=my.lib.chap7;
title Replay #2;
list example\by\groups;
run;
dir example\reg;
obpage parameterestimates;
OB TITLE1 parameterestimates#1 "Parameter Estimates";
OB TITLE2 parameterestimates#1 "Basic Model, no interactions";
OB TITLE3 parameterestimates#1 "Normal Error Assumed";
replay;
run;
quit;
ods pdf close;
```

- 此程序的第一条语句是 LIST 语句，用于提醒您文件夹中 BY 组的排序方式。当然，BY 行也会传达相同的信息。
- OB TITLE 语句创建更新后的标题。对象的标题显示为输出 7.8。这些语句仅更新了一个对象的标题——即 SEX=F 的 parameterestimates 对象。

## 输出 7.8：更新标题

参数估计
基本模型，无交互作用
假设正态误差

REG 过程
模型：MODEL1
因变量：Weight
Sex=F

| 变量 | DF | 参数估计 | 标准误 | t 值 | Pr > \|t\| |
|---|---|---|---|---|---|
| 截距 | 1 | -117.36980 | 41.04734 | -2.86 | 0.0244 |
| Height | 1 | 3.42441 | 0.67542 | 5.07 | 0.0014 |

Weight 的拟合图

如果如程序 7.9 所示使用 OB TITLE2 语句擦除第二个标题，则第三个标题也会被擦除，如输出 7.9 所示。

```
Program 7.9: Deleting Titles
ods pdf file="program_7_9.pdf";
options nodate;
proc document name=mylib.chap7;
dir example\reg;
OB TITLE2 parameterestimates#1;
run;
replay;
run;
quit;
ods pdf close;
```

如果希望第二个标题为空白，以显示第一个和第三个标题之间的垂直间距，请在定义编号更高的标题之前将其设置为空白，如程序 7.10 所示。

```
Program 7.10: Blank Titles
ods pdf file="program_7_10.pdf";
options nodate;
proc document name=mylib.chap7;
title Replay #2;
dir example\reg;
OB TITLE1 parameterestimates#1 "Parameter Estimates";
setlabel parameterestimates#1 "Parameters: Sex=F";
OB TITLE2 parameterestimates#1;
OB TITLE3 parameterestimates#1 "Normal Error Assumed";
replay;
run;
quit;
ods pdf close;
```

## 输出 7.9：空白第二个标题

![](img/5e72b5a251c4c39180ac865deb58499c_213_0.png)

如果您希望在不更改文档的情况下一次性更改标题，可以使用 TITLE<n> 语句设置标题，然后使用带有 / ACTIVETITLE 选项的 REPLAY 语句。此选项在第 5 章“REPLAY 语句”中曾被提及，但未附有示例。现在是演示此选项的时候了。在 REPLAY 语句中使用 / ACTIVETITLE 选项时，将使用当前 SAS 标题替代存储的标题。程序 7.11 显示了打印 SEX=M 的图时的活动标题。

```
Program 7.11: The ACTIVETITLE Option Uses Global SAS TITLE Values for Replay
ods pdf file="program_7.11.pdf";
options nodate;
proc document name=mylib.chap7;
   title1 'Replay #3: Demonstrating the Active Title';
   title2 'Fit Plot for Sex=M only';
   dir examples\reg;
   replay fitplotreg / activetitle;
   replay;
   quit;
ods pdf close;
```

## 输出 7.10：当前 SAS 标题

![](img/5e72b5a251c4c39180ac865deb58499c_214_0.png)

