

## 第 3 章：ODS DOCUMENT 语句

- 引言
- ODS DOCUMENT 语句
- NAME= 选项
  - 示例：在顶层存储输出
  - 将 ODS TRACE 输出与 ODS 文档路径进行比较
- DIR= 选项
  - 路径名的行为
- CATALOG= 选项
- 使用访问选项（写入和更新）
- 示例：回顾您的进度
- 摘要

### 引言

现在您已了解上一章中介绍的 ODS 文档的概念和布局，下一步是讨论更改 ODS DOCUMENT 目标行为的其他方法。本章的目标是向您展示如何使用 DOCUMENT 语句打开和关闭 DOCUMENT 目标，以及如何将 SAS 输出定向到特定文件夹中存储。

您还可以使用 DOCUMENT 语句在目标仍然打开时更改其某些行为方面。本章还讨论了写入和更新访问模式之间的关键区别。更新模式是默认模式。每次打开 DOCUMENT 目标时，它都会累积 SAS 输出而不删除现有输出。写入访问模式在发送输出到文件夹之前会删除文件夹中的任何内容。

### ODS DOCUMENT 语句

通过 ODS DOCUMENT 目标打开 ODS 文档以接收输出的语法如下：

ODS DOCUMENT 语句的语法

```
ODS DOCUMENT
NAME=<libref.>member-name <(access-option)> |
DIR=(<PATH=path<(access-option)> <LABEL="label">> ) |
<CATALOG=permanent-catalog | _NULL_>;
ODS DOCUMENT action;
```

### NAME= 选项

NAME= 选项指定 ODS 文档所在或将要位于的 SAS 库名和成员名。打开文档时需要 NAME 选项。您通过运行带有 NAME= 选项的 ODS DOCUMENT 语句来打开 DOCUMENT 目标。

在本章中，您将创建一个名为 mylib.firstdoc 的文档。

### 示例：在顶层存储输出

您使用 NAME= 选项打开 ODS DOCUMENT 语句。一旦文档打开并等待接收输出，第一步就是将一些数据存储在其中。您可以使用任何创建输出的 SAS 过程代码，包括 DATA 步中的 ODS。DATA 步中的 ODS 被归类为 SAS 过程代码；系统将 DATA 步中的 ODS 视为由 DATASTEP 过程生成。一旦打开文档，它就会将输出插入默认文件夹。一个示例将使此更清晰。

本讨论中使用的数据集是按 SEX 排序的 SASHELP.CLASS。程序 3.1 演示了如何将输出添加到文档中。

```
Program 3.1: Adding Output to a Document
/* The sort procedure just creates data, and no ODS output. */
/* The sort can be run before or after the ODS Document statement.*/
ods trace on; ①
ods document name=mylib.firstdoc;
proc sort data=sashelp.class out=class;
by sex;
run;
proc univariate data=class;
by sex;
var height age;
run;
proc freq data=class;
table sex;
run;
ods document close; ②
```

- ① 随着您向文档添加更多输出，查看 ODS 文档中的路径位置与 ODS 输出的路径之间的对应关系将很有帮助。运行 UNIVARIATE 和 FREQ 过程会将这些过程的输出添加到文档中。您可以将任何 SAS 过程输出放入文档中，以及 DATA 步中 ODS 的输出。

- ② 请记住关闭文档。如果保持打开状态，文档会在您可能已经忘记打开它很久之后继续累积输出。大型文档会对系统造成 I/O 负担并导致其运行速度变慢。因此，请务必关闭文档。

运行程序 3.1 后，您将拥有一个文档，其输出存储在文件夹系统中，如显示 3.1 所示。

### 显示 3.1：MYLIB.FIRSTDOC 的文件夹结构视图

![](img/5e72b5a251c4c39180ac865deb58499c_72_0.png)

在 ODS 文档的默认行为中，输出按创建顺序添加到文档中。变量 SEX 的 BY 组按字母顺序存储：首先是 SEX=F，然后是 SEX=M 的输出。（为节省空间，SEX=M 的输出未展开。）

查看文档中存储的文件夹和输出的另一种方法是使用 DOCUMENT 过程中的 LIST 语句。虽然您将在第 4 章“使用 DOCUMENT 过程列出文档”中阅读 LIST 语句的完整讨论，但您已在快速入门指南中见过足够的 LIST 语句，因此程序 3.2 应该不难理解。

```
proc document name=mylib.firstdoc;
ods html file="program3_2.html";
list /levels=all;
run;
quit;
ods html close;
```

程序 3.2 生成的文档结构如输出 3.1a 所示，它展示了输出在项存储中的实际排列方式。它是与显示 3.1 中所示概念图相对应的布局。输出 3.1a 还展示了文档作为嵌套文件夹的布局，由 TYPE=DIR 表示，一直到最底层。在文件夹层次结构的最底层，您可以找到实际存储的过程输出，由 TABLE 或 GRAPH 表示（或者可能是其他，但 TABLE 和 GRAPH 对本书中的示例来说已足够）。

输出 3.1a：文档树结构的另一种视图

| 列出：\Mylib.Firstdoc\ | | |
| 按：插入顺序 | | |
| 层级数：全部 | | |
| 观察数 | 路径 | 类型 |
| 1 | \Univariate#1 | 目录 |
| 2 | \Univariate#1\ByGroup1#1 | 目录 |
| 3 | \Univariate#1\ByGroup1#1\Height#1 | 目录 |
| 4 | \Univariate#1\ByGroup1#1\Height#1\Moments#1 | 表 |
| 5 | \Univariate#1\ByGroup1#1\Height#1\BasicMeasures#1 | 表 |
| 6 | \Univariate#1\ByGroup1#1\Height#1\TestsForLocation#1 | 表 |
| 7 | \Univariate#1\ByGroup1#1\Height#1\Quantiles#1 | 表 |
| 8 | \Univariate#1\ByGroup1#1\Height#1\ExtremeObs#1 | 表 |
| 9 | \Univariate#1\ByGroup1#1\Age#1 | 目录 |
| 10 | \Univariate#1\ByGroup1#1\Age#1\Moments#1 | 表 |
| 11 | \Univariate#1\ByGroup1#1\Age#1\BasicMeasures#1 | 表 |
| 12 | \Univariate#1\ByGroup1#1\Age#1\TestsForLocation#1 | 表 |
| 13 | \Univariate#1\ByGroup1#1\Age#1\Quantiles#1 | 表 |
| 14 | \Univariate#1\ByGroup1#1\Age#1\ExtremeObs#1 | 表 |

### 将 ODS TRACE 输出与 ODS 文档路径进行比较

路径名称是根据 ODS 路径选择的，ODS TRACE 设置为 ON 时，该路径始终显示在日志中。输出 3.1a 中观察 4 对应的跟踪如输出 3.1b 所示。

输出 3.1b：ODS TRACE 输出

```
Output Added:
Name:      Moments
Label:     Moments
Template:  base.univariate.Moments
Path:      Univariate.ByGroup1.Height.Moments
---------------------------------------
```

比较输出 3.1a 和输出 3.1b。路径名与文档路径之间存在直接对应关系。唯一的区别是点已更改为反斜杠，并添加了自动序列号。您将在第 4 章中了解序列编号系统的工作原理。为了查看您的文档，只需注意它们是路径的一部分。请注意，输出 3.1a 中的所有观察的序列号均等于 #1。

在默认行为中，SAS 输出被添加到文档的顶层。每个 SAS 过程都有自己的文件夹，按创建顺序插入文档中。每个输出的路径名基于 ODS 输出路径。

现在您已保存文档，可能希望重播它以确保重播正常工作。标准代码如程序 3.3 所示：

程序 3.3：确保输出仍然存在

```
proc document name=mylib.firstdoc;
replay;
run;
quit;
```

此程序的输出有几页长，未显示，但与程序 3.1 的输出相同。存储和重播 ODS 统计图形与表格输出一样容易。

### DIR= 选项

您不仅限于将输出存储在文档的顶层。通常，您会预先知道希望将 SAS 输出存储在哪个文件夹中。DIR= 选项使使用 DOCUMENT 语句将 SAS 输出分配到特定文件夹变得容易。

为刷新您的记忆，以下是 DIR= 选项的语法：

```
DIR=(PATH=path<(access-option)> <LABEL="label"> )
```

程序 3.4 演示了如何选择另一个文件夹，在此示例中为 March2012 文件夹，来存储您的工作。

```
Program 3.4: Saving Output to a Custom Folder
ods trace on;
ods document name=mylib.seconddoc dir=(path=march2012);
proc univariate data=class;
by sex;
var height age;
run;
proc freq data=class;
table sex;
run;
ods document close;
proc document name=mylib.seconddoc;
list / levels=all;
run;
quit;
```

此程序的输出显示文件夹布局。它与显示 3.1 所示相同，只是现在文件夹存储在 March2012 文件夹中，而不是顶层文件夹中。

显示 3.2 显示布局。存储 UNIVARIATE 过程输出的文件夹内容与显示 3.1 相同，有一个例外：这些相同的文件夹现在作为 March2012 文件夹的子文件夹存储。此技术的一个应用是，如果您需要生成月度报告，DIR= 选项使在单个文档中保持相关 SAS 输出井井有条变得容易。

![](img/5e72b5a251c4c39180ac865deb58499c_75_0.png)

DIR= 选项的一个应用是允许您反复更改目录，而无需关闭并重新打开 DOCUMENT 目标。程序 3.5 展示了对数据集进行微型分析的大纲，并创建三个目录：快照表、图形和分析。您使用 DIR= 选项调用 DOCUMENT 语句以更改当前文件夹，以便每个输出都进入您认为最合适的文件夹。

```
Program 3.5: Creating Multiple Directories Using the ODS DOCUMENT Statement
ods document name=sample_doc dir=(path=snapshot_tables label="Get Counts by categories");
proc freq data=work.cars;
```

