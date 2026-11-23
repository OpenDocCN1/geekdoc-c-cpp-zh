

## 管理输出

Although the primary function of the DOCUMENT procedure is replaying output without re-running the original analysis, another important function that it provides is the ability to manage your output. This section of the quickstart guide begins with learning a document’s contents, and displaying a table of contents using the LIST statement.

虽然 DOCUMENT 过程的主要功能是在不重新运行原始分析的情况下重播输出，但它提供的另一个重要功能是管理输出的能力。本快速入门指南的这一部分从了解文档的内容开始，并使用 LIST 语句显示目录。

### Program 1.11: Creating a Summary Table of Contents

### 程序 1.11：创建摘要目录

```
proc document name=mylib.quickstart;
list; * one line for each proc *
run;
quit;
```

### Output 1.4: High Level Overview of the Document

### 输出 1.4：文档的高级概览

| Listing of: Mylib.Quickstart\ |
|---|
| Order by: Insertion |
| Number of levels: 1 |

| Obs | Path | Type |
|---|---|---|
| 1 | Contents#1 | 目录 |
| 2 | Univariate#1 | 目录 |
| 3 | Means#1 | 目录 |
| 4 | Freq#1 | 目录 |

The ODS document item store actually contains a complete directory structure, and there are multiple levels of directories in a typical one. To see the entire directory tree, use the LEVELS=ALL option, which shows all levels down to the procedure output level. The DETAILS option shows additional fields, such as when the output was created. For more information about the fields shown in the DETAILS statement, see Chapter 4, “Listing the Documents Using the DOCUMENT Procedure” as well as Chapter 10, “Working with Links” and Chapter 11, “Working with Templates.”

ODS 文档项存储实际上包含完整的目录结构，典型的文档中有多个目录层级。要查看完整的目录树，请使用 LEVELS=ALL 选项，它会显示一直到过程输出层级的所有层级。DETAILS 选项显示其他字段，例如输出的创建时间。有关 DETAILS 语句中显示的字段的更多信息，请参见第 4 章“使用 DOCUMENT 过程列出文档”以及第 10 章“使用链接”和第 11 章“使用模板”。

### Program 1.12: Creating a More Detailed Listing

### 程序 1.12：创建更详细的列表

```
proc document name=mylib.quickstart;
list /levels=all details;
quit;
```

Output 1.5 shows the results. Here are a few features worth noting. The listing shows every element that is stored in the document. The actual output that you would see if you replayed the document is listed as type TABLE. TABLE is one of several types of output objects that can be stored in the document. Each entry for a table also shows its size and its full path. The list also shows every directory and subdirectory, along with a descriptive label. If you look at the full path for an output object, such as observation #10, the last entry in the path is the ODS name of the object. You can see the familiar moments object along with the ExtremeObs that were featured in Program 1.10 and Program 1.8, respectively.

输出 1.5 显示了结果。以下是几个值得注意的特点。该列表显示存储在文档中的每个元素。如果重播文档，您将看到的实际输出被列为类型 TABLE。TABLE 是可以存储在文档中的多种输出对象类型之一。表的每个条目还显示其大小和完整路径。列表还显示每个目录和子目录，并附带描述性标签。如果查看输出对象（例如观测值 #10）的完整路径，路径中的最后一项是该对象的 ODS 名称。您可以看到熟悉的 moments 对象，以及分别在程序 1.10 和程序 1.8 中介绍的 ExtremeObs。

### Output 1.5: The Detailed Listing with All Levels Shown

### 输出 1.5：显示所有层级的详细列表

| Obs | Path | Type | Size in Bytes | Label |
|---|---|---|---|---|
| 1 | \\Contents#1 | 目录 | | 内容过程 |
| 2 | \\Contents#1\\DataSet#1 | 目录 | | WORK.CARS |
| 3 | \\Contents#1\\DataSet#1\\Attributes#1 | 表 | 716 | 属性 |
| 4 | \\Contents#1\\DataSet#1\\EngineHost#1 | 表 | 563 | 引擎/主机信息 |
| 5 | \\Contents#1\\DataSet#1\\Variables#1 | 表 | 557 | 变量 |
| 6 | \\Contents#1\\DataSet#1\\Sortedby#1 | 表 | 309 | 排序依据 |
| 7 | \\Univariate#1 | 目录 | | 单变量过程 |
| 8 | \\Univariate#1\\ByGroup#1 | 目录 | | 原产地=Asia 类型=SUV |
| 9 | \\Univariate#1\\ByGroup#1\\MSRP#1 | 目录 | | MSRP |
| 10 | \\Univariate#1\\ByGroup#1\\MSRP#1\\Moments#1 | 表 | 613 | 矩 |
| 11 | \\Univariate#1\\ByGroup#1\\MSRP#1\\BasicMeasures#1 | 表 | 522 | 位置和变异性的基本措施 |
| 12 | \\Univariate#1\\ByGroup#1\\MSRP#1\\TestsForLocation#1 | 表 | 574 | 位置检验 |
| 13 | \\Univariate#1\\ByGroup#1\\MSRP#1\\Quantiles#1 | 表 | 597 | 分位数 |
| 14 | \\Univariate#1\\ByGroup#1\\MSRP#1\\ExtremeObs#1 | 表 | 408 | 极端观测值 |

## Changing Titles and Footnotes

## 更改标题和脚注

If you notice in the detailed listing, you see directories and output objects. Output objects include TABLE and GRAPH objects, although there are other kinds as well. Everything that is discussed for these two types of output carries over to the others. For the record, there are also the following types of output that can be stored in a document.

在详细列表中，您会注意到目录和输出对象。输出对象包括 TABLE 和 GRAPH 对象，当然还有其他类型。针对这两种输出类型讨论的所有内容均适用于其他类型。为方便记录，还可以将以下类型的输出存储在文档中。

- REPORT
- CROSSTAB
- EQUATION

Output objects have their own titles and footnotes that can be changed with the OBTITLE and OBFOOTN statement. Program 1.13 shows how to change a title. Once changed, that title stays stored with the document until it is changed again. When you replay, the title that is stored with the object usually takes precedence over the active SAS title. (This behavior can be overruled. This is covered in Chapter 5, “The REPLAY Statement.” See the discussion on the ACTIVETITLE option.)

输出对象有自己的标题和脚注，可以使用 OBTITLE 和 OBFOOTN 语句进行更改。程序 1.13 演示了如何更改标题。更改后，该标题将一直与文档一起存储，直到再次更改。重播时，与对象一起存储的标题通常优先于当前的 SAS 标题。（可以覆盖此行为。这在第 5 章“REPLAY 语句”中介绍。请参阅 ACTIVETITLE 选项的讨论。）

### Program 1.13: Changing a Title and Replaying It

### 程序 1.13：更改标题并重播

```
proc document name=mylib.quickstart;
obtitle \Univariate\By Group #1\MSRP\#1Moments\#1 "Manufacturer's
Suggested Retail Price";
replay \Univariate\By Group #1\MSRP\#1Moments\#1;
run;
quit;
```

In this example, in order to get the object name into the statement, the author cut and pasted the pathname directly from the output window. Seeing how output objects can be rather long, it won’t surprise you to know that there are easier and shorter ways to specify output objects. However, cutting and pasting is reasonable if you are changing only one or two output objects at a time. Some of these other methods will be discussed in Chapter 6, “Managing Folders” and Chapter 7, “Customizing Output.” Output 1.6 shows the output with the new title in place.

在此示例中，为了将对象名称放入语句中，作者直接从输出窗口剪切并粘贴了路径。既然输出对象可能相当长，您不会惊讶地发现，有更简单、更短的方法来指定输出对象。但是，如果一次只更改一两个输出对象，剪切和粘贴是合理的。这些其他方法中的一些将在第 6 章“管理文件夹”和第 7 章“自定义输出”中讨论。输出 1.6 显示了应用新标题后的输出。

![](img/5e72b5a251c4c39180ac865deb58499c_42_0.png)

## Using Folders

## 使用文件夹

You can create your own folders and subfolders using the MAKE statement, and then instruct the DOCUMENT destination to save your output to your new directory. Program 1.14 shows the creation of a new directory, and saving output to it.

您可以使用 MAKE 语句创建自己的文件夹和子文件夹，然后指示 DOCUMENT 目标将输出保存到新目录中。程序 1.14 演示了如何创建新目录并将输出保存到其中。

### Program 1.14: Saving Output to a User-created Directory

### 程序 1.14：将输出保存到用户创建的目录

```
proc document name=mylib.quickstart;
make summaries;
run;
quit;
ods document name=mylib.quickstart dir=(path=summaries);
proc report nwd data=cars;
column origin type msrp;
define origin / group order=data;
define type / group order=data;
define msrp / analysis mean;
run;
ods document close;
/* now open the document for viewing */
proc document name=mylib.quickstart;
list summaries; /* omitting sequence no defaults to highest */
run;
quit;
```

Output 1.7 shows how the document now appears, with the summaries#1 directory and the output for the REPORT procedure inside that. There are three levels to this directory, and the actual table is at the third level. Sometimes you need to look carefully at the document produced so that you can find your output. It might be structured differently than you expect at first.

输出 1.7 显示了文档当前的外观，其中包含 summaries#1 目录以及该目录内的 REPORT 过程输出。此目录有三个层级，实际表位于第三个层级。有时您需要仔细查看生成的文档，以便找到输出。它的结构可能与您最初预期的不同。

### Output 1.7: Showing Folder for REPORT Procedure Nested in Summaries#1

### 输出 1.7：显示嵌套在 Summaries#1 中的 REPORT 过程文件夹

| Listing of: \MyLib.Quickstart\summaries#1 |
|---|
| Order by: Insertion |
| Number of levels: All |

| Obs | Path | Type | Size in Bytes | Label |
|---|---|---|---|---|
| 1 | \summaries#1\Report#1 | 目录 | | 报表过程 |
| 2 | \summaries#1\Report#1\Report#1 | 目录 | | 详细和/或汇总报表 |
| 3 | \summaries#1\Report#1\Report#1\Report#1 | 表 | 1406 | |

If you want to replay the report, and only the report, any of the following three commands shown in Program 1.15 would help. Program 1.15 also features several statements used in the same DOCUMENT procedure call. Each is separated by a RUN statement. The second REPLAY statement omits the sequence number #1. If omitted, the sequence number will default to the most recent version of the output.

如果您只想重播报表，程序 1.15 中显示的以下三个命令中的任何一个都有帮助。程序 1.15 还展示了在同一 DOCUMENT 过程调用中使用的多个语句。每个语句由 RUN 语句分隔。第二个 REPLAY 语句省略了序列号 #1。如果省略，序列号将默认为输出的最新版本。

### Program 1.15: Replaying the Report

### 程序 1.15：重播报表

```
proc document name=mylib.quickstart;
replay summaries#1;
replay;
run;
replay Summaries#1\Report; /* Report becomes Report#1 */
run;
replay Summaries#1\Report#1\Report#1;
run;
quit;
```

When you are searching on the value of the path, the search is case sensitive. However, the pathname itself is case insensitive.

在按路径值搜索时，搜索区分大小写。但是，路径本身不区分大小写。

Thus, the following statement will still replay correctly.

因此，以下语句仍可正确重播。

```
replay summaries#1 report#1 report#1;
run;
```

By contrast, when you compare the _PATH_ variable to a string constant, as in Program 1.10, the string must match exactly, including case.

相比之下，当将 _PATH_ 变量与字符串常量进行比较时（如程序 1.10 所示），字符串必须完全匹配，包括大小写。

