

| Obs | Path | Type | Size in Bytes | Created | Modified | Symbolic Link | Template | Label | Page Break |
|---|---|---|---|---|---|---|---|---|---|
| 1 | \Univariate#1 | 目录 | | 14AUG2012:05:45:01 | 14AUG2012:05:45:02 | | | 单变量过程 | |
| 2 | \Freq#1 | 目录 | | 14AUG2012:05:45:02 | 14AUG2012:05:45:02 | | | 频数过程 | |
| 3 | \special#1 | 目录 | | 14AUG2012:05:45:02 | 14AUG2012:05:45:02 | | | 所有涉及 SASHELP.AIR 的分析 | |

NAME= 选项提供您要管理的当前文档的名称。如果您输入的文档名称尚不存在，则会使用该名称创建一个空文档，并且该空文档将成为当前文档。

## LABEL= 选项

LABEL= 选项是为文档添加描述性标签的几种方法之一。本章介绍的其他两种方法分别在根目录中使用 SETLABEL 语句，以及在 DOC 语句中使用 LABEL= 选项。您将在本章后面看到其他两种方法的示例。以下是 LABEL= 语句选项的语法：

```
LABEL="label-text" | 'label-text'
```

回到文档标记的问题，程序 4.2 演示了如何重新标记现有文档。

```
Program 4.2: Relabeling an Existing Document
proc document name=mylib.firstdoc label="Let's call this the
SASHELP.CLASS analysis, part 1";
doc lib=mylib;
run;
quit;
```

此 DOC 语句将生成 LIB= 选项指定的库中所有文档的列表。有关 DOC 语句的完整讨论，请参见第 6 章“管理文件夹”中的“使用 DOC 语句浏览文档集合”。输出 4.2 显示了库中的现有文档，以及新应用于 MYLIB.FIRSTDOC 的标签。

## 输出 4.2：验证标签是否成功应用

### 已应用标签的文档列表

| Obs | Name | Label |
|---|---|---|
| 1 | Mylib.Firstdoc | 让我们将此称为 SASHELP.CLASS 分析，第 1 部分。 |
| 2 | Mylib.Quickstart | |

## 交互式运行文档过程

DOCUMENT 过程以交互方式运行。这意味着，在执行该过程时，DOCUMENT 过程假设您将提交多个语句。对您的代码最重要的影响是，您必须提交 RUN 语句，以便 DOCUMENT 过程接受您的语句。然后，它将处理自上一个 RUN 语句或自过程启动以来发出的所有语句。两个 RUN 语句之间（或 DOCUMENT 过程语句与 RUN 语句之间）存在的代码称为 RUN 组。此定义也适用于其他过程。它不仅限于 DOCUMENT 过程。

本章中的每个示例都编写为可作为独立单元运行。但是，不必像本章程序中指示的那样频繁提交 PROC DOCUMENT 和 QUIT 语句。附录中展示了在交互式环境中提交语句时 DOCUMENT 过程的示例。无论您是以交互方式运行代码，还是将代码提交到远程服务器，都应了解 RUN 组。在 DOCUMENT 过程运行期间，您提交的任何代码都将被视为 DOCUMENT 过程代码，直到遇到 QUIT 语句。RUN 组将在示例中出现时予以指出。如果在每个命令后执行 RUN 语句，则可以确保所有语句都已执行。

## 访问模式

PROC DOCUMENT 语句具有您在上一章中了解的两种访问模式，以及读取模式。

读取模式可能是列出和重播现有工作最安全的模式。尽管您受到限制，无法对标题或文档属性进行任何更改，但您也可以放心，因为知道自己无法更改文档。

写入访问模式用于创建新文档，或清空文档并重新开始。记住此模式的一种方法是将其视为覆盖模式。当您可能希望从头开始时，写入模式非常有用。

更新访问模式是默认访问模式。它允许您更改文档的结构、复制文件夹，以及添加注释和标注以及设置子目录的标签。

## LIST 语句

以下是 LIST 命令的语法：

```
LIST path1,path2,...,pathn / options;
```

本章介绍了以下选项：

- LEVELS=n|ALL
- BYGROUPS
- DETAILS
- ORDER=DATE|INSERT|ALPHA

还有一个 FOLLOW 选项，将在第 10 章“使用链接”中介绍。

## LIST 语句的简单调用

程序 4.3 说明了在文档中可能使用的 LIST 语句选项的最简单用法。该程序使用在第 3 章“ODS DOCUMENT 目标”中程序 3.1 和 3.4 创建的文档。

```
Program 4.3: Top-Level List of a Document
title "Simple Listing of MYLIB.FIRSTDOC";
proc document name=mylib.firstdoc;
list;
run;
quit;
```

输出是所有文件夹的列表，每个过程一个文件夹，如输出 4.3 所示。

## 输出 4.3：简单 LIST 语句的输出

| MYLIB.FIRSTDOC 的简单列表 |
| --- |
| 列出的内容：Mylib.Firstdoc\ |
| 排序方式：插入顺序 |
| 层级数：1 |
| Obs | Path | Type |
| 1 | Univariate#1 | 目录 |
| 2 | Freq#1 | 目录 |
| 3 | special#1 | 目录 |

回到 LIST 语句的输出，请注意，每个 SAS 过程都存储在其自己的目录中，并且 REG 过程的输出有两个目录。原因是第 3 章“ODS DOCUMENT 语句”中的原始程序执行了两次 REG 过程。每个过程除了目录中显示的路径名之外，后面还有一个序列号，以使其唯一。另请注意，正在列出的目录名称位于输出的顶部。

## 序列号

序列号在上一章中已简要提及，现在需要更详细地讨论。ODS 文档会为每个路径名组件附加一个序列号，以确保路径名保持唯一。这样，ODS 文档就可以存储多个同名文件夹，如程序 4.4 所示。

```
Program 4.4: Illustrating Sequence Numbers
ods document name=mylib.firstdoc;
/* re-run program 3.1 again if necessary */
proc reg data=class;
   by sex;
   model weight = age height;
   run;
   quit;
proc reg data=class;
   model weight = age height sex;
   run;
   quit;
ods document close;
```

在此程序中，第一个 reg 条目 reg#1 被分配序列号 #1。第二个文件夹（保存 REG 过程的输出）reg#2 被分配序列号 #2。每次在 ODS 将存储过程输出的文件夹中运行与现有文件同名的过程时，序列号都会增加。

除非删除所有同名条目，否则序列号永远不会被重复使用。在这种情况下，序列计数器将恢复为 1。由于您在本章中不会删除任何内容，因此此现象的相应示例推迟到第 6 章“管理文件夹”。

程序 4.5 创建另一个示例文档，其中包含 REG 过程输出的多个副本。无需了解这些过程中的代码旨在做什么；只需理解这可能代表一种常见场景即可。

```
Program 4.5: Several Folders Might Have the Same Name
ods document name=mylib.morecars;
ods html file="program4_5.html";
libname mylib "c:\users\Michael\DocumentBook";
proc sort data=sashelp.cars out=work.cars;
/* nothing against Hybrids, I promise! */
   where upcase(type) ne 'HYBRID';
   by origin type;
   run;
title "Explore inverse relationship between weight and mileage";
   data cars;
   set cars;
   invw = 1/weight;
   run;
proc reg data=cars;
   model mpg_highway = invw;
   run;
   quit;
title "Are people paying more for high mileage?";
proc reg data=cars;
   model msp = mpg_highway;
   run;
   quit;
title "Maybe it's something else";
proc reg data=cars;
   model msp = mpg_highway weight horsepower cylinders;
   run;
   quit;
```

