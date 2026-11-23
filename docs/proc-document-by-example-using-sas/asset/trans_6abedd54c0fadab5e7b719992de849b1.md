

## 第 9 章：将数据导入文档

- 概述
- 文档并非 SAS 库
- IMPORT 语句
- 示例数据
- 导入数据集
- 导入文本文件
- 将数据及其模板导入文档
- 摘要

### 概述

在上一章中，您了解了如何将存储在文档中的 SAS 过程输出导出到 SAS 数据集。在本章中，您将学习如何将 SAS 数据集作为输出对象导入文档。您还将学习如何导入图形段目录 (GRSEG)。最后，您将学习如何将文本文件直接导入文档。此功能是 SAS 9.3 中的新功能。这使得将每个程序日志及其输出一起存储变得方便。当您将日志与输出一起存储时，您就使其他人更容易审查和理解您的工作。

在其他情况下，导入可能很有用：在撰写报告的过程中，您可能需要引用数据的来源。在报告开头打印一个小型摘要表作为报告介绍的一部分可能很有用。通过将数据集导入存储相关展品的目录中，您可以轻松地重播该表，以及同一文件夹中的其他支持展品。

有关导入 GRSEG 条目的信息，请参见本书的附录。

### 文档并非 SAS 库

在考虑是否将数据集导入文档时，请牢记 ODS 文档的目的：一起重播相关的插图，以便有效地表达观点（当然，不重新运行原始分析）。因此，即使不考虑性能问题，将大型表格存储在文档中也是不明智的，因为重播输出时可能会生成庞大的文件。请记住：文档并非旨在替代 SAS 库。此外，文档不会在文档中存储原始数据集名称，尽管您可以始终使用 SETLABEL 命令手动为导入的数据集添加标签。

### IMPORT 语句

以下是 IMPORT 语句的语法：

```
IMPORT DATA=data-set-name | GRSEG = Graphics segment entry | TEXTFILE= TO path/
positioning argument;
```

必须使用 DATA=、GRSEG= 或 TEXTFILE= 来导入相应的对象。导入 GRSEG 条目将在附录中介绍。

### 示例数据

作为将数据集导入文档的第一个示例，请考虑需要包含在报告中的小型参考表的情况。程序 9.1 展示了如何通过存储项目中使用的数据集名称来使项目文档更加轻松。当人们重播文档时，他们可以看到此表以及您重播的其他输出。这样的表有助于让其他人了解用于创建分析的关键数据集。存储在文档中的其他有用示例可能是一个解释您使用的代码含义的表。

```
Program 9.1: A Reference Table for Importing into a Document
data setsused;
   label dsname = 'Data Set Name' comment = 'Description';
   length dsname $31 comment $60;
   infile datalines truncover;
   input dsname &$30. comment &$60.;
   datalines;
sashelp.fitness   Fitness Data
sashelp.snacks   Promotion Effectiveness Data for Snacks
sashelp.classfit   Fitness Data for the SASHELP.CLASS folks!
   ;
   run;

ods html style=htmlblue;
title 'Data Sets Used for This Project';
proc print data=sasused noobs;
run;
```

输出 9.1：小型参考表

| 数据集 | 注释 |
|---|---|
| sashelp.fitness | 健身数据 |
| sashelp.snacks | 零食促销效果数据 |
| sashelp.classfit | SASHELP.CLASS 人群的健身数据 |
| sashelp.cars | 汽车里程数据 |

### 导入数据集

程序 9.2 将数据集导入文档 MYLIB.CARS，如第 1 章“介绍和快速入门指南”中所示，将数据集插入到文档末尾的默认位置。

```
Program 9.2: Importing a Data Set into MYLIB.CARS
ods html file="program_9_2.html";
proc document name=mylib.quickstart;
   make reference_tables;
   setlabel reference_tables "Useful lookup table";
   import DATA=sasuser.tblused;
   run;
setlabel reference "Exhibit 1: Tables used in Analysis";
title;
list / details;
run;
quit;
ods html close;
```

每个 DOCUMENT 语句都必须包含一个路径参数，在本例中为 \tblused1。必须强调的是，提供路径没有默认值，并且它与导入的文件名或 SAS 文件句柄不同。由于未给出定位参数，数据集将插入到当前文件夹的最后一个位置。因为重播文档时顺序很重要，您必须指定一个位置参数（或接受默认值，即将其放在文件夹末尾）。

为路径选择一个易于记忆和易于输入的名称很有帮助，但它不必与数据集名称相同。请记住，您可以使用 SETLABEL 语句为所导入表格的性质提供额外文档。

程序 9.2 的输出显示了带有已导入表集的文档列表。一旦数据被导入，文档就会将其视为任何其他类型为表的输出对象。就实际目的而言，文档不在乎这个表曾经是一个 SAS 数据集。您现在可以对导入的表执行任何可以对任何其他输出对象执行的操作。

### 输出 9.2：带有已导入表集的文档

| 列出: \Mylib.Quickstart\ |
|---|
| 排序方式: 插入 |
| 层级数: 1 |

| Obs | 路径 | 类型 | 字节大小 | 标签 |
|---|---|---|---|---|
| 1 | \Contents#1 | 目录 | | 内容过程 |
| 2 | \Univariate#1 | 目录 | | 单变量过程 |
| 3 | \Means#1 | 目录 | | 均值过程 |
| 4 | \reference#1 | 表 | 344 | 分析中使用的表格展品 1 |

```
Program 9.3: Viewing the Table
ods html file='program_9.3.html';
proc document name=mylib.quickstart;
replay reference_tables.obsissued:
run;
quit;
ods html close;
```

如输出 9.3 所示，结果与原始表几乎相同，但有一个区别。尽管使用 NOOBS 选项打印了数据集以抑制观察编号，但它们仍然存在。这不是一个错误。为什么 OBS 列会出现在这里？数据集使用模板 BASE.DOCUMENT.TABLE 在文档中维护，该模板包含观察编号 (obs) 列。要删除这些观察编号，需要知道如何修改模板，这在第 11 章“使用模板”中介绍。

### 导入文本文件

从 SAS 9.3 开始，您可以将文本文件直接导入文档。此外，您可以打印带有其他上下文（例如标题）的文本文件。它们使用一种特殊模式打印，该模式看起来有点像 SAS LISTING 输出，使用等宽字体。

例如，程序 9.4 展示了如何通过 PRINTTO 过程将 SAS 日志文件保存到外部文件，然后将其导入文档。后续示例中概述的一个可能应用展示了如何将生成某些输出的日志存储在文档中靠近该输出的位置。此程序假设 SAT 分数数据集已读入 WORK 库。完成此操作的 DATA 步骤代码位于本书的作者页面上，也可在《使用 Base SAS 软件的逐步编程》中找到。

由于此演示导入 SAS 日志，程序 9.4 运行一些示例分析以创建日志和文档。PRINTTO 过程将日志文件重定向到外部文件。

```
Program 9.4: Creating a Log and a Document
filename mylog 'program9_4.log'; * point to log file */
proc printto log=mylog new; * route log to file */
run;
ods document name=mylib.write(dir=(path=summaries label='Routine Summaries'));
/* some summary data-checking code */
proc means data=sat_scores mean nmiss max min;
class gender year test;
var satScore;
run;
proc freq data=sat_scores;
tables gender year test;
run;
ods document close;
proc printto;
run;
filename mylog clear; * deassign file to make sure its unlocked */
```

显示 9.1 是一个日志，显示程序 9.4 中的 PRINTTO 语句已完成，因此日志已存储在文档中。

### 显示 9.1：将日志导出到文件

```
388 filename mylog 'program9_5.log'; /* point to log file */
389 proc printto log=mylog; * route log to file */
390 run;
NOTE: PROCEDURE PRINTTO used (Total process time):
real time 0.00 seconds
cpu time 0.00 seconds
404 filename mylog clear;
NOTE: Fileref MYLOG has been deassigned.
```

现在日志已作为文件可用，您可以将其导入文档。程序 9.5 捕获日志。ODS HTML 语句中的 NEWFILE=NONE 行使所有输出保留在同一页面上。

```
Program 9.5: Capturing the Log
ods html file='program9_5.html' newfile=none;
proc print name=mylib.sat;
make logs;
```

