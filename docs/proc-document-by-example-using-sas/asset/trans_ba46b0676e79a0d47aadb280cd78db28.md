

## 标记目录

列出：\Mylib.Firstdoc\
排序方式：插入
级别数：1

| 路径 | 类型 | 字节大小 | 模板 | 标签 |
|---|---|---|---|---|
| \Univariate#1 | 目录 | | | 单变量过程 |
| \Freq#1 | 目录 | | | 频数过程 |
| \special#1 | 目录 | | | 与 SASHELP.AIR 相关的所有分析 |
| \Reg#1 | 目录 | | | 模型为 weight = height + error，按性别分组 |
| \Reg#2 | 目录 | | | 与 Reg#1 相同的模型，不按性别分组 |

## 使用 SETLABEL= 标记整个文档

程序 4.25 演示了 SETLABEL 也可以标记整个文档，就像 DOC 语句中的 LABEL= 选项或 PROC DOCUMENT 语句中的 LABEL= 选项一样。

## 绝对路径名和相对路径名

本示例还介绍了绝对路径名。绝对路径名只是一个反斜杠，后跟文档名，再后跟该文档内的路径名。绝对路径名 \mylib.firstdoc\ 指定 MYLIB.FIRSTDOC 的根目录。如果当前文档由 DOCUMENT 过程的 NAME= 选项指定，则根目录可以写为 \。简而言之，任何以反斜杠开头的路径都是绝对路径名。

相对路径名没有前导反斜杠。因此，它是相对于当前目录进行解释的。如果当前目录是 \snapshot#1，相对路径是 reports#1，则等效的绝对路径名是 \snapshot#1\reports#1。

绝对路径名的一个应用是标记文档，即使它不是当前文档或不存在当前文档。

## 程序 4.25：SETLABEL 也可以将文档整体标记

```
ods html file='program_4.25.html';
proc document ;
/* no current document needed for this example */
/* setlabel \mylib.firstdoc\ First Document : Analysis of SASHELP.CLASS; */
setlabel \mylib.quickstart\ Quick Start : Analysis of SASHELP.CARS;
doc;
run;
quit;
ods html close;
```

## 重要：标签不是标题

![](img/5e72b5a251c4c39180ac865deb58499c_125_0.png)

标签是元数据。不要混淆对象标签（即使用 SETLABEL 创建的标签）与 SAS TITLE_n 语句中的标题。这些标签永远不会出现在 TITLE_n 标题中。

虽然路径标签（或简称标签）是元数据，但它们可以在某些显示元数据的文件格式中出现。一个示例是 PDF 目标。在这种情况下，标签可以作为 PDF 内位置的书签出现。

您可以根据使用 SETLABEL 语句创建的标签进行搜索。如程序 4.26 所示，编写 WHERE 子句以搜索文档：

```
Program 4.26: Searching by Label
ods html file="program4_26.html";
proc document name=mylib.firstdoc;
setlabel first _First Attempt;
list ^(where=(_label_="First Attempt"));
run;
quit;
```

您可能会发现这比搜索 ODS 名称更容易，因为标签可以反映您的偏好或您团队的命名约定。

## 输出 4.17：带有特定标签的所有对象

![](img/5e72b5a251c4c39180ac865deb58499c_125_1.png)

该列表仅显示名为 First Attempt 的文件夹。这不包括其子文件夹。出于设计考虑，文件夹的标签绝不会以任何方式影响其子文件夹的标签。程序 4.27 所示的 FREQ#1 文件夹的详细列表证明了这一点。

```
Program 4.27: Labels of Folders and Subfolders are Independent of One Another
/* program 4.27 */
ods html file="program4_26.html";
title "Labels do not cascade";
proc document name=mylib.firstdoc;
setlabel first _First Attempt;
list ^(where=(_path_ ? 'Freq'))/levels=all details;
run;
quit;
ods html close;
```

输出 4.18 显示了 LIST 语句的输出。

列出：\MyLib.Firstdoc(where=(_path_ contains 'Freq'))
排序方式：插入
级别数：全部

| 路径 | 类型 | 字节大小 | 模板 | 标签 |
|---|---|---|---|---|
| \Freq#1 | 目录 | | | 首次尝试 |
| \Freq#1\Table1#1 | 目录 | | | 表：性别 |
| \Freq#1\Table1#1\OneWayFreqs#1 | 表 | 423 | Base.Freq.OneWayFreqs | 单向频数 |

能够创建自己的标签并使用 WHERE= 选项搜索它们，为组织 SAS 过程输出提供了一个强大的工具。

## 摘要

本章向您展示了如何调用 DOCUMENT 过程以查看其中存储了哪些 SAS 输出。作者认为，管理存储的 SAS 输出与重播它同样重要。输出应该易于查找，并且无需重播也应同样容易确定存储输出的含义和目的。如果您的打印输出将近一千页长，proc document:replay.run.quit; 这句口诀对您帮助不大。

因此，有必要管理打印输出的大小。这的前提是能够列出您计划打印的输出。这就是为什么 LIST 章节出现在 REPLAY 章节之前的原因。

您可以通过多种方式管理列表的大小。您可以仅列出特定文件夹。您可以通过使用 WHERE 语句来选择文件夹位置的子集。最后，您可以使用 LEVELS= 选项控制要显示的文件夹级别数。

您可以使用文档列表来预览您最终将重播的输出，也可以打印 LIST 语句的输出以用作目录，并将其作为报告的一部分。

最后，如果没有一些易于阅读的标签，带有 ODS 名称和许多序列号的列表将难以阅读。SETLABEL 命令将标记任何路径。您必须使用 DETAILS 选项才能在文档列表中查看标签。

LIST 语句将证明对于预览将要重播的内容很有用。您将在下一章中了解 REPLAY 命令。

快速检查答案：所有序列号都是 #1。序列号在井号（#）之后。井号之前的任何数字都是文件夹名称的一部分。例如，BYGROUP31415#1 的名称为 BYGROUP31415，序列号为 1。

## 第 5 章：REPLAY 语句

- 简介
- 重播工作原理
- REPLAY 语句语法
- 重播到所有打开的目标
  - DEST= 选项
- 重播到多个目标
- 按不同顺序重播
  - LEVELS= 选项
- 使用 ACTIVETITLE 和 ACTIVEFOOTN 选项覆盖标题
- 使用 WHERE= 子句重播
- 重播输出对象的子集
- 示例：重新排序 BY 分组的输出
- 使用临时格式重播输出
- 临时格式还是永久格式？
- 摘要

## 简介

REPLAY 语句以多种样式和布局重新创建您的原始输出。REPLAY 语句将文档项存储中的输出发送到 ODS 目标，而无需重新运行原始 SAS 分析。

虽然 SAS 格式及其与文档重播的交互并非 REPLAY 讨论的核心部分，但本章对此进行了探讨，因为用户关心输出重播是否与原始输出忠实一致。格式是该讨论的重要组成部分。文档存储临时格式，并在每次重播文档时在 WORK 库中重建它们。

值得再次强调的是，尽管有各种花哨的功能，使用 DOCUMENT 过程也很简单，如下所示：

```
"proc document; replay; run; quit."
```

## 重播工作原理

为了重播输出对象，ODS 必须组装多个要素。构想重播过程的一种方法是使用图 5.1 中的模型。确实，有少数 SAS 过程不完全遵循此模型。然而，重点是构想一个大多数时间都有效的过程，以便您可以看到每个方面的作用。例如，格式并非字面上与输出对象一起存储。重播输出的外观取决于两个广泛因素：文档本身中存储的内容以及当前 SAS 会话中指定的内容。

从输出对象开始，该模型显示每个输出对象由以表格格式存储的数据组成：使用的模板、标题、脚注、分页符和 SAS 格式。模板可以与文档一起内部存储，也可以存储在 SAS 的单独部分中。ODS 文档存储预格式化数据。也就是说，它存储不带图 5.1 右侧框中样式元素的数据。

图 5.1：REPLAY 重建输出所需的信息

![](img/5e72b5a251c4c39180ac865deb58499c_130_0.png)

预格式化数据就像冻干蔬菜。我感谢 Cynthia Zender 提供以下生动的类比：将其变成精致菜肴取决于您从冰箱中取出时向其中添加了什么。冰箱是您的文档，香料和额外成分是您的样式元素。您可以简单地解冻并上菜；这对应于直接重播。 nevertheless，您也可以添加其他酱汁，或将其与其他菜肴结合。这对应于模板和样式在重播时如何增加文档的外观。

成功以所需外观重播文档的关键在于了解输出的哪些元素存储在文档本身中，哪些元素基于重播时的系统状态。为了填充创建格式化输出所需的详细信息，ODS 使用在执行 REPLAY 语句时生效的模板和样式。通常，对于文档的初学者用户，这些设置与最初将输出发送到 DOCUMENT 目标时使用的设置相同。因此，输出将如同

