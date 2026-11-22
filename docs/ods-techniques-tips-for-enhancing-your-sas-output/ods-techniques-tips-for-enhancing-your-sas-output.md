# ODS 技巧：SAS 输出增强指南


![](img/04d1444625f83101f990f6a952c7f087_4_0.png)

## 通过 SAS 图书深入了解您的 SAS® 软件。

在通往知识与能力的旅程中，发现您所需的一切。


## 关于本书

## 目的

本书演示了可在 ODS 中用于增强报表的各种技巧和窍门。书中的每个技巧都相互独立，因此各部分可以按任意顺序阅读。许多技巧旨在鼓励读者在文档中进一步探索 ODS 功能。

## 本书适合您吗？

本书的受众是至少具备一些 ODS 知识的用户。本书不旨在教授 ODS；其目的是提供有趣的小代码片段供您尝试，并用作开发的基础。

## 先决条件

本书假设您至少具备 ODS 的基本知识。

## 关于示例

## 开发本书内容所用的软件

所有示例均使用 SAS 9.4。

## 示例代码和数据

本书中使用的所有数据均存在于 SASHELP 中。代码可从作者页面下载。

您可以通过链接到作者页面 http://support.sas.com/publishing/authors 来访问本书的示例代码和数据。选择作者姓名。然后，查找本书的封面缩略图，并选择“示例代码和数据”以显示本书中包含的 SAS 程序。

有关提供示例代码和数据的所有图书的字母列表，请参阅 http://support.sas.com/bookcode。选择标题以显示图书的示例代码。

如果无法通过网站访问代码，请发送电子邮件至 saspress@sas.com。

## 输出和图形

所有输出均使用 ODS 生成。

## 其他资源

SAS 为您提供丰富的资源，帮助您培养 SAS 技能，探索并充分发挥 SAS 软件的强大功能。无论您身处专业还是学术环境，我们都有学习产品可帮助您最大限度地利用 SAS 投资。

| 书店 | http://support.sas.com/bookstore/ |
| 培训 | http://support.sas.com/training/ |
| 认证 | http://support.sas.com/certify/ |
| SAS 全球学术计划 | http://support.sas.com/learn/ap/ |





| SAS OnDemand | http://support.sas.com/learn/ondemand/ |
|---|---|
| 或 | |
| 知识库 | http://support.sas.com/resources/ |
| 支持 | http://support.sas.com/techsup/ |
| 培训和书店 | http://support.sas.com/learn/ |
| 社区 | http://support.sas.com/community/ |

## 保持联系

我们期待您的来信。我们欢迎提出问题、意见和疑虑。如果您想就某本特定图书与我们联系，请在通信中注明图书标题。

## 通过 SAS Press 联系作者

通过电子邮件：saspress@sas.com
通过网页：http://support.sas.com/author_feedback

## SAS 图书

要获取 SAS 提供的图书完整列表，请访问 http://support.sas.com/bookstore。
电话：1-800-727-3228
传真：1-919-677-8166
电子邮件：sasbook@sas.com

## SAS 图书报告

通过订阅 SAS 图书报告月度电子通讯，接收所有新 SAS 出版物的最新信息。请访问 http://support.sas.com/sbr。

## 关于作者

![](img/04d1444625f83101f990f6a952c7f087_13_0.png)

Kevin D. Smith 自 1997 年起一直是 SAS 的软件开发人员。在此期间的大部分时间里，他一直支持 PROC TEMPLATE 和其他底层 ODS 技术。Kevin 在众多 SAS 全球论坛以及地区和地方 SAS 用户组上发表过演讲，演讲系列名为“从零开始”，旨在帮助任何级别的用户掌握各种 ODS 技术。Kevin 也是 SAS 支持网站上许多 ODS 技巧表的作者。

要了解更多关于这位作者的信息，请访问他的作者页面 http://support.sas.com/publishing/authors/smith_kevin.html。

在那里，您可以下载免费图书摘录，访问示例代码和数据，阅读最新评论，获取更新等。

## 致谢

我要感谢所有提供了精彩反馈并帮助本书比仅凭我个人能力所能做到的更出色的技术审稿人。

- David Kelley
- Scott Huntley
- Chevell Parker
- Bari Lawhorn
- Kathryn McLawhorn
- Cynthia Zender

我还要特别感谢 David Kelley 为 ODS Document 和 PROC DOCUMENT 提供的想法和技巧，以及 Scott Huntley，他帮助我解决了许多 ODS 打印机系列的技巧。

# 第 1 章：简介

本书是一本面向所有级别 SAS 输出传递系统（ODS）用户的技巧集。它按类别划分，例如常规 ODS 技巧、表格、样式以及热门 ODS 目标的章节。您可以按任意顺序阅读这些章节。

每个技巧都简要说明了该技巧的作用以及您为何想要使用它。它还展示了代码和示例输出，因此您可以简单地复制粘贴代码来尝试。这些技巧是独立的，因此每个技巧的代码都可以独立执行。这使得每个技巧都成为一种独立的学习体验。

虽然您可能不会使用本书中的每一个技巧，但您肯定会发现许多可以用来增强 ODS 报告的技术和诀窍。此外，本书不打算作为参考手册。它是激发您报告中新想法的一种方式。要了解本书中使用的语句和选项的完整描述，您应参考 SAS 9.4 输出传递系统用户指南。

# 第 2 章：常规技巧

- 控制您的 ODS 输出
- ODS 三明治
- 始终使用 ODS CLOSE
- 一次关闭所有 ODS 目标
- 交错 ODS 目标
- 运行单个目标的多个实例
- 显示输出对象信息
- 选择和排除输出对象
- 挂起 ODS 目标
- 查询打开的 ODS 目标信息
- 创建输出数据集
- 使用 ODS 内联函数和格式
- 插入特殊字符
- 使用 Internet 服务生成输出
- 电子邮件发送输出
- 将输出发送到 FTP 服务器
- ODS 路径宏变量
- 设置输出文件的默认路径
- 将 ODS 输出导出为“字符”分隔值

本节包含涵盖输出传递系统（ODS）所有方面的技巧。它包括适用于所有 ODS 目标或全局影响 ODS 的语句和选项。

## 控制您的 ODS 输出

ODS 提供了许多选项和技术来控制您的输出。本节描述了使用一些常见和不常见技术控制 ODS 目标的各种方法。

## ODS 三明治

ODS 三明治是用于描述打开和关闭 ODS 目标的语句的术语。ODS 三明治是 ODS 中最基本的概念，如果您以前使用过 ODS，那么您很可能已经熟悉这种技术。

这种技术非常简单。您使用一条语句打开 ODS 目标，然后使用另一条语句关闭目标。打开目标会导致从该点开始的所有 SAS 输出都呈现到该目标。关闭它会导致目标关闭，并阻止更多 SAS 输出发送到该目标。

如果您自第 8 版以来使用过 SAS，那么您已经在使用这种技术的至少一部分，即使您没有意识到这一点。直到 SAS 9.3，列表目标在启动 SAS 会话时会由 SAS 自动打开。这基本上与调用以下命令相同：

```
ODS LISTING;
```

此语句打开列表目标，从此点开始的任何过程或 DATA 步骤输出都将发送到列表目标。要关闭目标并完成 ODS 三明治，您将按如下方式使用 ODS CLOSE 命令：

```
ODS LISTING CLOSE;
```

在 SAS 9.3 (DMS) 中，默认目标已更改为 HTML。HTML 的 ODS 三明治如下所示：

```
ODS HTML;
```

```
...procedure and/or DATA step code...
```

```
ODS HTML CLOSE;
```

这种相同的技术适用于所有 ODS 目标（例如，PDF、RTF、Tagsets.ExcelXP、PowerPoint 等）。事实上，没有什么能阻止您一次生成多个输出。我们将以一个代码示例结束此技巧，该示例演示了使用多个目标的 ODS 三明治技术。

```
ODS HTML;
ODS PDF;
ODS RTF;

PROC PRINT DATA=sashelp.class(OBS=5);
RUN;

ODS RTF CLOSE;
ODS PDF CLOSE;
ODS HTML CLOSE;
```

### 图 2.1：由多个目标同时生成的输出

### SAS 系统

| 观测 | 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|---|
| 1 | Alfred | M | 14 | 69.0 | 112.5 |
| 2 | Alice | F | 13 | 56.5 | 84.0 |
| 3 | Barbara | F | 13 | 65.3 | 98.0 |
| 4 | Carol | F | 14 | 62.8 | 102.5 |
| 5 | Henry | M | 14 | 63.5 | 102.5 |

### SAS 系统

| 观测 | 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|---|
| 1 | Alfred | M | 14 | 69.0 | 112.5 |
| 2 | Alice | F | 13 | 56.5 | 84.0 |
| 3 | Barbara | F | 13 | 65.3 | 98.0 |
| 4 | Carol | F | 14 | 62.8 | 102.5 |
| 5 | Henry | M | 14 | 63.5 | 102.5 |

### SAS 系统

| 观测 | 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|---|
| 1 | Alfred | M | 14 | 69.0 | 112.5 |
| 2 | Alice | F | 13 | 56.5 | 84.0 |
| 3 | Barbara | F | 13 | 65.3 | 98.0 |
| 4 | Carol | F | 14 | 62.8 | 102.5 |
| 5 | Henry | M | 14 | 63.5 | 102.5 |

## 始终使用 ODS CLOSE

ODS 三明治的一个常见陷阱是忘记关闭目标。在使用 ODS 时，您可能已经注意到，在某些目标中，打开 ODS 目标并运行一些过程后，输出文件中有内容，即使不关闭 ODS 目标也可以打开文件。不要假设因为这有时有效，就不需要 ODS CLOSE 语句。

如果您不显式关闭每个目标，可能会得到一个不完整的输出文件，这可能导致文件无法打开，或者不包含您预期的所有输出。所以请记住，始终关闭所有 ODS 目标。

## 一次关闭所有 ODS 目标

如果您在 SAS 程序中频繁更改目标，使用 ODS CLOSE 语句可能会变得繁琐，因此有一个快捷方式可以一次关闭所有 ODS 目标（包括列表）。执行此操作的语句如下所示。

```
ODS_ALL_CLOSE;
```

这用于替代独立关闭每个目标。例如，您可能希望避免使用以下代码来打开和关闭多个 ODS 目标：

```
ODS HTML;
ODS PDF;
ODS RTF;

PROC PRINT DATA=sashelp.class(OBS=5);
RUN;

ODS RTF CLOSE;
ODS PDF CLOSE;
ODS HTML CLOSE;
```

您可以简单地这样做。

```
ODS HTML;
ODS PDF;
ODS RTF;

PROC PRINT DATA=sashelp.class(OBS=5);
RUN;

ODS_ALL_CLOSE;
```





请记住，这也会关闭 SAS 中默认打开的任何目标。因此，如果会话开始时 SAS 打开了列表目标，它也会被关闭。为确保列表目标保持打开状态，这是一种常见的惯用法。

```
ODS _ALL_ CLOSE;
ODS LISTING;
```

## 交错 ODS 目标

我们之前的技巧中的所有示例都假设所有 ODS 目标同时开始和结束。不过，情况不一定非得如此。您可以独立地打开和关闭每个 ODS 目标。这最容易通过一个示例来展示。

假设我们有一个包含三个过程输出的报告。我们希望整个报告呈现为 HTML，但只需要第二个过程的输出为 PDF。为此，我们只需将 ODS HTML 的开始和结束语句放在整个报告周围，将 ODS PDF 的开始和结束语句仅放在第二个过程周围，如下所示。

```
ODS HTML;
```

```
PROC CONTENTS DATA=sashelp.class;
RUN;
```

```
ODS PDF;
```

```
PROC PRINT DATA=sashelp.class(OBS=3);
RUN;
```

```
ODS PDF CLOSE;
```

```
PROC MEANS DATA=sashelp.class;
VAR age;
RUN;
```

```
ODS HTML CLOSE;
```

图 2.2 和图 2.3 分别显示了生成的 HTML 和 PDF 输出。请注意，HTML 输出的表格比 PDF 输出多，因为 ODS PDF 仅用于 PROC PRINT 输出。

### 图 2.2：HTML 输出

| 数据集名称 | SASHELP.CLASS | 观察数 | 19 |
|---|---|---|---|
| 成员类型 | DATA | 变量数 | 5 |
| 引擎 | V9 | 索引数 | 0 |
| 创建时间 | 08/10/2013 13:29:13 | 观察长度 | 40 |
| 上次修改时间 | 08/10/2013 13:29:13 | 已删除观察数 | 0 |
| 保护 | | 压缩 | NO |
| 数据集类型 | | 已排序 | NO |
| 标签 | Student Data | | |
| 数据表示 | Windows_32 | | |
| 编码 | utf-8 ASCII (ANSI) | | |

| 数据集页大小 | 65536 |
|---|---|
| 数据集页数 | 1 |
| 第一个数据页 | 1 |
| 每页最大观察数 | 1632 |
| 第一个数据页中的观察数 | 19 |
| 数据集修复次数 | 0 |
| ExtendObsCounter | YES |
| 文件名 | C:\...\class.sas7bdat |
| 创建版本 | 9.04.01M3 |
| 创建主机 | X64_SRV |

| # | 变量 | 类型 | 长度 |
|---|---|---|---|
| 3 | Age | Num | 8 |
| 4 | Height | Num | 8 |
| 1 | Name | Char | 8 |
| 2 | Sex | Char | 1 |
| 5 | Weight | Num | 8 |

| 观察数 | Name | Sex | Age | Height | Weight |
|---|---|---|---|---|---|
| 1 | Alfred | M | 14 | 69.0 | 112.5 |
| 2 | Alice | F | 13 | 56.5 | 84.0 |
| 3 | Barbara | F | 13 | 65.3 | 98.0 |

| N | 均值 | 标准差 | 最小值 | 最大值 |
|---|---|---|---|---|
| 19 | 13.3157895 | 1.492722 | 11.0000000 | 16.0000000 |

### 图 2.3：PDF 输出

SAS 系统

| 观察数 | Name | Sex | Age | Height | Weight |
|---|---|---|---|---|---|
| 1 | Alfred | M | 14 | 69.0 | 112.5 |
| 2 | Alice | F | 13 | 56.5 | 84.0 |
| 3 | Barbara | F | 13 | 65.3 | 98.0 |

## 运行一个目标的多个实例

除了能够同时运行多个 ODS 目标外，您还可以运行单个 ODS 目标的多个实例。如果您希望以一种格式创建报告的不同子集，或者希望以相同格式但不同样式创建报告，这将非常有用。

实现此方法的方式是为目标的每个实例赋予一个唯一标识符。该标识符放在目标名称后面的括号中。下面是一个示例，展示如何同时创建两个 HTML 报告，但使用不同的样式，并且仅在第二个 HTML 文件中包含报告的一部分。

```
ODS HTML(1) FILE='one.html';

PROC CONTENTS DATA=sashelp.class;
RUN;
```

```
ODS HTML(2) STYLE=styles.journal FILE='two.html';

PROC PRINT DATA=sashelp.class(OBS=3);
RUN;
```

```
ODS HTML(1) CLOSE;
```

```
PROC MEANS DATA=sashelp.class;
```

```
VAR age;
```

```
RUN;
```

```
ODS HTML(2) CLOSE;
```

图 2.4 和图 2.5 显示了两个 HTML 报告的输出。

### 图 2.4：ODS HTML(1) 的输出

SAS 系统
CONTENTS 过程

| 数据集名称 | SASHELP.CLASS | 观察数 | 19 |
|---|---|---|---|
| 成员类型 | DATA | 变量数 | 5 |
| 引擎 | V9 | 索引数 | 0 |
| 创建时间 | 05/19/2013 19:29:13 | 观察长度 | 40 |
| 上次修改时间 | 05/19/2013 19:29:13 | 已删除观察数 | 0 |
| 保护 | | 压缩 | NO |
| 数据集类型 | | 已排序 | NO |
| 标签 | Student Data | | |
| 数据表示 | WINDOWS_32 | | |
| 编码 | us-ascii ASCII (ANSI) | | |

引擎/主机相关信息

| 数据集页大小 | 66536 |
|---|---|
| 数据集页数 | 1 |
| 第一个数据页 | 1 |
| 每页最大观察数 | 1632 |
| 第一个数据页中的观察数 | 19 |
| 数据集修复次数 | 0 |
| ExtendObsCounter | YES |
| 文件名 | C:\SASv9\sasuser\wv\mva-v40\sas_data\vsdlib\content\sashelp\class.sas7bdat |
| 创建版本 | 9.04.01M0 |
| 创建主机 | NET_SRV |

变量和属性的字母列表

| # | 变量 | 类型 | 长度 |
|---|---|---|---|
| 3 | Age | Num | 8 |
| 4 | Height | Num | 8 |
| 1 | Name | Char | 8 |
| 2 | Sex | Char | 1 |
| 5 | Weight | Num | 8 |

SAS 系统

| 观察数 | Name | Sex | Age | Height | Weight |
|---|---|---|---|---|---|
| 1 | Alfred | M | 14 | 69.0 | 112.5 |
| 2 | Alice | F | 13 | 56.5 | 84.0 |
| 3 | Barbara | F | 13 | 65.3 | 98.0 |

### 图 2.5：ODS HTML(2) 的输出

| 观察数 | Name | Sex | Age | Height | Weight |
|---|---|---|---|---|---|
| 1 | Alfred | M | 14 | 69.0 | 112.5 |
| 2 | Alice | F | 13 | 56.5 | 84.0 |
| 3 | Barbara | F | 13 | 65.3 | 98.0 |

SAS 系统
MEANS 过程

| N | 均值 | 标准差 | 最小值 | 最大值 |
|---|---|---|---|---|
| 19 | 13.3157895 | 1.4926722 | 11.0000000 | 16.0000000 |

## 显示输出对象信息

ODS 输出的每个对象都有由创建它的过程关联的信息，例如输出对象名称和标签、模板名称以及对象路径。这些信息可以与其他 ODS 语句和过程配合使用，以自定义您的报告。

要启用输出对象跟踪，只需运行以下命令。

```
ODS TRACE ON;
```

您还可以使用 LABEL 选项打开标签路径，如下所示。

```
ODS TRACE ON / LABEL;
```

下面的代码演示了如何跟踪输出对象信息。

```
ODS TRACE ON / LABEL;
PROC MEANS DATA=sashelp.class;
VAR age;
RUN;
```

此程序代码的列表和日志显示为输出 2.1。

### 输出 2.1：输出对象跟踪信息

已添加输出：
----------------
名称：Summary
标签：汇总统计信息
模板：base.summary
路径：Means.Summary
标签路径：'MEANS 过程'.'汇总统计信息'
----------------

## 选择和排除输出对象

有时您可能希望排除过程中的某些输出，或者相反，仅显示某些输出。可以使用 ODS SELECT 和 ODS EXCLUDE 语句来实现此目的。

此方法分为两步。首先，使用 ODS TRACE ON; 打开输出对象跟踪，以获取您要选择或排除的输出对象的名称，然后使用 ODS SELECT/EXCLUDE 语句启用或禁用它。

我们在“显示输出对象信息”技巧中看到了使用 ODS TRACE ON 的示例。我们将在以下代码中将其与 PROC CONTENTS 一起使用：

```
/* First pass to get output object names */

ODS TRACE ON;

PROC CONTENTS DATA=sashelp.class;
RUN;

/* Select just the Variables output object */

ODS SELECT Variables;

ODS HTML;
PROC CONTENTS DATA=sashelp.class;

RUN;
ODS HTML CLOSE;
```

图 2.6 显示了输出。如您所见，这次我们只收到一个输出对象。

### 图 2.6：ODS SELECT 语句演示

![](img/04d1444625f83101f990f6a952c7f087_28_0.png)

现在让我们尝试仅排除 Variables 对象。

```
ODS EXCLUDE Variables;
ODS HTML;
PROC CONTENTS DATA=sashelp.class;
RUN;
ODS HTML CLOSE;
```

图 2.7 显示了上述代码的输出。

### 图 2.7：ODS EXCLUDE 语句演示

SAS 系统
CONTENTS 过程

| 数据集名称 | SASHELP.CLASS | 观察数 | 19 |
|---|---|---|---|
| 成员类型 | DATA | 变量数 | 5 |
| 引擎 | V9 | 索引数 | 0 |
| 创建时间 | 08/19/2013 19:29:13 | 观察长度 | 40 |
| 上次修改时间 | 08/19/2013 19:29:13 | 已删除观察数 | 0 |
| 保护 | | 压缩 | NO |
| 数据集类型 | | 已排序 | NO |
| 标签 | Student Data | | |
| 数据表示 | WINDOWS_32 | | |
| 编码 | wlatin1 ASCII (ANSI) | | |

| 数据集页大小 | 65536 |
|---|---|
| 数据集页数 | 1 |
| 第一个数据页 | 1 |
| 每页最大观察数 | 1632 |
| 第一个数据页中的观察数 | 19 |
| 数据集修复次数 | 0 |
| ExtendObsCounter | YES |
| 文件名 | C:\SASv9\sasuser\v94\mva\w940\sas_data\dvdid\nt\dem\isashelp\class.sas7bdat |
| 创建版本 | 9.04.01M0 |
| 创建主机 | NET_SRV |

SELECT/EXCLUDE 语句不仅限于一个名称。您可以指定任意数量的输出对象。但是，除非使用 PERSIST 选项，否则该列表会在每个过程后重置。

尽管 SELECT 语句和 EXCLUDE 语句都存在，但您绝不应该尝试同时使用它们。该行为是未定义的。

## 挂起 ODS 目标

虽然 ODS 中并没有确切的“暂停”按钮，但您可以通过将 ODS SELECT 和 ODS EXCLUDE 与 ALL 和 NONE 关键字一起使用，来有效实现该行为。您可以使用以下命令关闭 ODS 中的所有输出对象：

```
ODS SELECT NONE;
```

或者等效地：



ODS EXCLUDE ALL;

如果执行其中任一语句，您将不再看到 ODS 目标生成的任何输出。要重新启用输出，请使用：

```
ODS SELECT ALL;
```

或者：

```
ODS EXCLUDE NONE;
```

上述语句对 ODS 具有全局作用，会挂起/启用所有 ODS 目标。您也可以通过在“ODS”后面加上目标名称来挂起/启用单个 ODS 目标。例如，要挂起所有 PDF 输出，但保持其他所有目标不变，请使用：

```
ODS PDF EXCLUDE ALL;
```

要重新启用 PDF 输出，请按如下方式使用 EXCLUDE NONE：

```
ODS PDF EXCLUDE NONE;
```

下面是一个完整示例，一开始会生成 PDF 和 HTML。随后我们使用 `ODS PDF EXCLUDE ALL;` 挂起 PDF 输出，稍后再使用 `ODS PDF EXCLUDE NONE;` 重新启用它。在此期间，HTML 始终接收所有输出。

```
ODS HTML;
ODS PDF STARTPAGE=NO;

PROC PRINT DATA=sashelp.class(obs=3);
RUN;
```

```
ODS PDF EXCLUDE ALL;
```

```
PROC MEANS DATA=sashelp.class;
   VAR age;
RUN;
```

```
PROC MEANS DATA=sashelp.class;
   VAR height weight;
RUN;
```

```
ODS PDF EXCLUDE NONE;
```

```
PROC REPORT DATA=sashelp.class(obs=3);
RUN;
```

```
ODS HTML CLOSE;
ODS PDF CLOSE;
```

图 2.8 和 2.9 显示了上述代码生成的 ODS HTML 和 ODS PDF 输出。

## 图 2.8：显示所有表格的 ODS HTML 输出

## SAS 系统

| 观测数 | 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|---|
| 1 | Alfred | M | 14 | 69.0 | 112.5 |
| 2 | Alice | F | 13 | 56.5 | 84.0 |
| 3 | Barbara | F | 13 | 65.3 | 98.0 |

## SAS 系统
### MEANS 过程

分析变量：年龄

| N | 均值 | 标准差 | 最小值 | 最大值 |
|---|---|---|---|---|---|
| 19 | 13.3157895 | 1.4926722 | 11.0000000 | 16.0000000 |

## SAS 系统
### MEANS 过程

| 变量 | N | 均值 | 标准差 | 最小值 | 最大值 |
|---|---|---|---|---|---|
| 身高 | 10 | 62.3368421 | 5.1270752 | 51.3000000 | 72.0000000 |
| 体重 | 19 | 100.0263158 | 22.7739335 | 50.5000000 | 150.0000000 |

## SAS 系统

| 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|
| Alfred | M | 14 | 69 | 112.5 |
| Alice | F | 13 | 56.5 | 84 |
| Barbara | F | 13 | 65.3 | 98 |

## 图 2.9：仅显示未排除表格的 ODS PDF

## SAS 系统

| 观测数 | 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|---|
| 1 | Alfred | M | 14 | 69.0 | 112.5 |
| 2 | Alice | F | 13 | 56.5 | 84.0 |
| 3 | Barbara | F | 13 | 65.3 | 98.0 |

| 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|
| Alfred | M | 14 | 69 | 112.5 |
| Alice | F | 13 | 56.5 | 84 |
| Barbara | F | 13 | 65.3 | 98 |

## 查询打开的 ODS 目标信息

有时您可能希望查询 ODS 以查看当前哪些目标处于打开状态。有一个内置的数据集视图允许您执行此操作，它名为 SASHELP.VDEST。此视图可用作 DATA 步骤或过程的输入数据集。下面是一个示例，仅打印打开的目标信息。我们将先打开几个目标，以便有内容可报告。

```
/* Close everything out and start fresh */
ODS _ALL_ CLOSE;

/* Open a few destinations */
ODS LISTING;
ODS PDF;
ODS RTF;
ODS HTML;

/* Print the contents of SASHELP.VDEST */
PROC PRINT DATA=sashelp.vdest;
RUN;

/* Close all destinations */
ODS _ALL_ CLOSE;
```

输出 2.2 显示了 PROC PRINT 的输出。

## 输出 2.2：SASHELP.VDEST 的 PROC PRINT 呈现

| 观测数 | 目标 | 样式 |
|---|---|---|
| 1 | LISTING | Listing |
| 2 | PDF | Pearl |
| 3 | RTF | Rtf |
| 4 | HTML | HTMLBlue |

## 创建输出数据集

您可以通过使用 ODS 输出目标来捕获几乎每个过程的输出数据。此目标与其他目标略有不同，因为它不创建可查看的文件，而是创建一个 SAS 数据集。打开 ODS 输出目标的语法如下：

```
ODS OUTPUT output-object-name=data-set-spec;
```

其中 output-object-name 是输出对象的名称，data-set-spec 是输出数据集的名称和选项。

输出对象的名称可以通过 ODS TRACE 获取（有关更多信息，请参阅“显示输出对象信息”提示）。基本上，您打开 ODS 跟踪以获取输出对象名称并运行 SAS 程序。输出对象名称将出现在跟踪信息中。

数据集名称是任意的。您可以指定任何想要的数据集名称。您也可以像往常一样在括号中指定数据集选项。

下面是一个使用 PROC CONTENTS 的简单示例。该示例首先打开 ODS 跟踪以显示输出对象名称，然后再次运行 PROC CONTENTS 以捕获输出数据集。在此示例中，我们通过在输出数据集选项中使用 KEEP= 仅保留 Variable 和 Type 列。

```
/* Get the output object name */
ODS TRACE ON;
PROC CONTENTS DATA=sashelp.class;
RUN;
ODS TRACE OFF;
```

```
/* Open the Output destination and
run the procedure again to capture the data set */
ODS OUTPUT Variables=MyDataSet(KEEP=Variable Type);
PROC CONTENTS DATA=sashelp.class;
RUN;

/* Print out the output data set */
ODS HTML;
PROC PRINT DATA=MyDataSet;

RUN;
ODS HTML CLOSE;
```

图 2.10 显示了上述代码的输出。

## 图 2.10：ODS 输出数据集的 PROC PRINT 呈现

![](img/04d1444625f83101f990f6a952c7f087_35_0.png)

## 使用 ODS 内联函数和格式

在 ODS 存在的大部分时间里，样式只能应用到表格单元格级别。如果您希望在单元格内应用格式，则必须将目标特定的字符串放入数据中，这些字符串随后会嵌入到输出文件中。问题在于，必须为每个目标创建不同的数据。此外，某些目标（如 PDF）是二进制文件，从数据集中嵌入信息几乎是不可能的。为了缓解这种情况，ODS 允许您以与目标无关的方式嵌入特殊函数和格式调用，以便它们可以跨目标支持。

内联函数的一般语法如下：

```
ods-escape-char{function arguments}
```

其中 ods-escape-char 是用户指定的字符，用于指示内联函数的开始，function 是函数名称，arguments 是函数参数。

ODS 转义字符只是您指定的一个单字符，用于指示内联函数调用的开始。它可以是任何字符，但您应选择数据中不存在的字符。要告诉 ODS 您将使用哪个字符，请使用 ODS ESCAPECHAR 语句。下面是一个将转义字符设置为插入符号 (^) 的 ODS ESCAPECHAR 语句示例。

```
ODS ESCAPECHAR '^';
```

函数名称由 ODS 指定，包括 dagger（dagger 字符）、sigma（sigma 字符）、Unicode（Unicode 字符）、super（上标）、sub（下标）、raw（目标特定格式）和 style（字体和颜色样式）等。最常见的内联函数是 style。我们将在此处介绍该函数。用于插入特殊字符和加重字符的其他内联函数将在后续提示中介绍。

要为报告添加内联样式，只需使用上面显示的一般语法，并将 'style' 作为函数名称。style 函数的参数是样式覆盖和要样式化的文本。样式覆盖的格式与 ODS 模板和 Base 报告过程中的 STYLE= 相同。您可以指定样式元素名称、样式覆盖或两者。下面是一个添加了内联格式的标题示例。

```
/* Set the ODS escape character */
ODS ESCAPECHAR '^';
```

```
ODS PDF;
ODS HTML;
```

```
/* Add inline function syntax to text */
TITLE 'This is the ^{style dataemphasis First} title';
TITLE2 'This is the ^{style [color=red] Second} title';
TITLE3 'This is the ^{style datafixed|color=blue} Third} title';
```

```
PROC PRINT DATA=sashelp.class(obs=3);
RUN;





ODS HTML CLOSE;
ODS PDF CLOSE;

图 2.11 和 2.12 分别显示了 ODS HTML 和 ODS PDF 的输出。

图 2.11: 演示内联格式的 ODS HTML 输出

![](img/04d1444625f83101f990f6a952c7f087_37_0.png)

图 2.12: 演示内联格式的 ODS PDF 输出

![](img/04d1444625f83101f990f6a952c7f087_37_1.png)

您不仅可以在标题中使用内联函数。所有标题和数据元素都经过相同的处理，因此您可以通过在数据值中使用内联函数语法，在数据单元格中添加类似的格式。

## 插入特殊字符

将特殊字符插入报表中使用的是前一条提示中描述的内联函数语法。有几个用于更常见特殊字符的内置函数名称。此外，还有一个 unicode 函数用于插入任意 Unicode 字符。最常用的特殊字符是希腊字符。它们只需按字符名称拼写即可使用（例如，ALPHA、BETA、GAMMA、DELTA 等）。对于大写字符，在名称后添加“_U”作为后缀（即 ALPHA_U、BETA_U、GAMMA_U、DELTA_U 等）。例如，要打印 Alpha 字符，您可以在标题或数据字符串中输入以下内容。

```
^unicode alpha}
```

这假设您的 ODS 转义字符设置为 '^'。

对于任意 Unicode 字符，您可以在 unicode 函数中指定 Unicode 十进制值。十进制值可以在互联网上的许多地方获得，例如 http://www.unicode-table.com/。假设我们想要打印一个对勾。该字符的 Unicode 值为 2714（有更多 Unicode 对勾，但这个可用于我们的示例）。然后我们按以下方式使用 unicode 函数来打印对勾。

```
^unicode 2714}
```

您可能感兴趣的其他常见代码包括大于或等于 (2265)、小于或等于 (2264) 和不等于 (2260)。让我们将对勾字符放入一些 SAS 代码中，以便运行并查看结果。

```
/* Set the ODS escape character */
ODS ESCAPECHAR '^';
```

```
/* Create a title with a check mark character in it */
TITLE '^{unicode 2714} Class Information';
```

```
/* Generate some output */
ODS PDF;
```

```
PROC PRINT DATA=sashelp.class(obs=3);
RUN;
```

```
ODS PDF CLOSE;
```

图 2.13 显示输出。

图 2.13: 标题中包含对勾字符的 ODS PDF

## 班级信息

| 观测数 | 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|---|
| 1 | Alfred | M | 14 | 69.0 | 112.5 |
| 2 | Alice | F | 13 | 56.5 | 84.0 |
| 3 | Barbara | F | 13 | 65.3 | 98.0 |

## 使用 Internet 服务生成输出

将输出生成到文件是使用 ODS 最常见的方式，但有时您可能希望通过电子邮件自动发送报表或将其发布到 FTP 服务器。本节演示这些技术。

### 通过电子邮件发送输出

这与其说是 ODS 技巧，不如说是 FILENAME 技巧。您可以创建一个向电子邮件而非普通文件写入的 fileref。然后在 ODS 目标的 FILE= 选项上使用此 fileref。不过，您首先应该配置电子邮件服务器。可以使用 EMAILSYS 和 EMAILHOST 系统选项完成此操作。

```
OPTIONS EMAILSYS=SMTP EMAILHOST='mail.company.com';
```

然后使用 FILENAME 语句创建基于电子邮件的 fileref。

```
FILENAME eoutput EMAIL TO='my.address@myemail.com'
SUBJECT='Here is a copy of my report'
FROM='me@myemail.com'
CONTENT_TYPE='text/html';
```

这将创建名为“eoutput”的 fileref。现在您可以在 ODS HTML 语句上使用它来发送报表。

```
ODS HTML FILE=eoutput;
PROC PRINT DATA=sashelp.class(OBS=3);
RUN;
ODS HTML CLOSE;
```

要将报表作为附件而非 HTML 格式消息发送，请使用以下代码。当您想要发送邮件客户端无法原生读取（如 HTML 或纯文本）的报表时，这很有用。您会希望对 PDF 或 RTF 等输出格式使用此技术来邮寄输出。这是一个两步过程。第一步是创建输出；第二步是使用 DATA 步骤发送它。

```
/* Create output file */
ODS PDF FILE='attachment.pdf';
PROC PRINT DATA=sashelp.class(OBS=3);
RUN;
ODS PDF CLOSE;
```

```
/* Email it as an attachment */
FILENAME attach EMAIL TO='my.address@myemail.com'
     SUBJECT='See attachment for my report'
     FROM='me@myemail.com'
     ATTACH='attachment.pdf'
     CONTENT_TYPE='application/pdf';
```

```
DATA _NULL_;
FILE attach;
PUT 'Here is the report I promised you.';
RUN;
```

图 2.14 显示邮件客户端中 HTML 报表的屏幕截图。

图 2.14: Apple Mail 显示 ODS HTML 格式的电子邮件消息

![](img/04d1444625f83101f990f6a952c7f087_41_0.png)

### 将输出发送到 FTP 服务器

除了能够将输出发送到电子邮件（如前一条提示所示）之外，您还可以将输出发送到 FTP 服务器。此技术与电子邮件技术类似，只是在 FILENAME 语句中使用 FTP 访问方法而非电子邮件。为此，您的 FILENAME 语句将如下所示。

```
FILENAME ftpout FTP '/path/to/remote/file.html'
    HOST='ftp.server.com'
    USER='username' PASS='password'
    RECFM=S; * PROMPT DEBUG;
```

与之前一样，我们在 ODS 目标语句的 FILE= 选项中使用此 fileref。

```
ODS HTML FILE=ftpout;
```

```
PROC PRINT DATA=sashelp.class(OBS=3);
RUN;
```

```
ODS HTML CLOSE;
```

如果需要，可以使用 PROMPT 选项提示输入登录信息。如果遇到问题，可以使用 DEBUG 选项显示有关 FTP 连接的信息。输出 2.3 显示启用 DEBUG 选项时的日志输出。

### 输出 2.3: 使用 FTP libname 引擎进行 ODS 输出时 SAS 日志中的调试输出

```
NOTE: Writing HTML Body file: FTPOUT
NOTE: 220 (vsFTPd 2.0.1)
NOTE: <<< 220 (vsFTPd 2.0.1)
NOTE: >>> USER username
NOTE: <<< 331 Please specify the password.
NOTE: >>> PASS XXXXXXXXX
NOTE: <<< 230 Login successful.
NOTE: >>> PORT 10,40,11,189,221,70
NOTE: <<< 200 PORT command successful. Consider using PASV.
NOTE: >>> TYPE I
NOTE: <<< 200 Switching to Binary mode.
NOTE: >>> PWD
NOTE: <<< 257 "/users/username"
NOTE: >>> STOR file.html
NOTE: <<< 150 Ok to send data.
NOTE: User username has connected to FTP server on Host ftp.server.com .
...
NOTE: <<< 226 File receive OK.
NOTE: >>> QUIT
```

除了标准 FTP 之外，还可以以类似的方式使用 SFTP 访问方法写入 SFTP 服务器。

## ODS 路径宏变量

ODS 路径保存可用于表格、样式、图形和标记集模板的所有模板存储位置。默认 ODS 路径为 SASUSER.TEMPLAT(UPDATE) SASHELP.TMPLMST(READ)，其中 SASUSER.TEMPLAT 用于存储您的个人模板，SASHELP.TMPLMST 保存随 SAS 附带的模板。一些用户会更改 ODS 路径，以便将模板存储在其他可能与站点其他用户共享的位置。其他用户可能会更改路径以临时从某个位置加载模板，然后将其改回。

这种临时更改 ODS 路径的最后一种技术可能会引起一些麻烦，因为要将其改回之前的状态，您需要知道最初的路径是什么。您可以使用以下语句打印 ODS 路径信息。

```
ODS PATH SHOW;
```

但是，这对自动化流程没有帮助，因为它只是输出到日志。幸运的是，有一个只读宏变量包含 ODS 路径信息。宏变量名为 SYSODSPATH。它不仅包含路径信息，而且使用与 ODS PATH 语句相同的语法。以下是 '%PUT &SYSODSPATH;' 的输出。

```
SASUSER.TEMPLAT(UPDATE) SASHELP.TMPLMST(READ)
```

以下是使用 SYSODSPATH 宏变量替换 ODS PATH 的示例。

```
/* Display default path */
ODS PATH SHOW;
```

```
/* Store a copy of the current ODS path */
%LET MYPATH=&SYSODSPATH;
```

```
/* Change the path to something else */
ODS PATH SASHELP.TMPLMST(READ);
ODS PATH SHOW;
```

```
/* ... Do operations that require new path ... */
```

```
/* Change the ODS path back to the initial value */
ODS PATH &MYPATH;
ODS PATH SHOW;
```

以下是日志输出，显示 ODS 路径已更改并已更改回来。显然，您会在更改路径和将其设置回来之间运行任何需要备用 ODS 路径的代码。这并不是每个人都需要做的事情，但在需要时这是一个实用的技巧。

以下是原始 ODS 路径：



- 1. SASUSER.TEMPLATE(UPDATE)
- 2. SASHELP.TMPLMLST(READ)

这里是显式设置后的路径：

- 1. SASHELP.TMPLMLST(READ)

这是使用宏变量内容设置后的路径：

- 1. SASUSER.TEMPLATE(UPDATE)
- 2. SASHELP.TMPLMLST(READ)

## 设置输出文件的默认路径

通常情况下，ODS 的输出文件会进入启动 SAS 的目录。不过，这并不总是你希望文件存放的目录。你可以在 ODS 目标语句中为每个输出文件添加完整路径，如下面的代码所示，但这非常繁琐且容易出错。

```
ODS RTF FILE='/path/to/my/directory/file.rtf';
ODS HTML FRAME='/path/to/my/directory/file.html'
CONTENTS='/path/to/my/directory/contents.html'
BODY='/path/to/my/directory/body.html';
```

ODS 目标语句（仅限 RTF 系列和标记系列）上有一个选项，可以大大简化此过程并减少出错的可能性。这个选项就是 PATH= 选项。与其在每个文件名选项中放入整个目录，不如只放文件名本身。然后在 PATH= 选项中，指定应预置到所有文件名前的目录。使用此选项，上面的代码变成如下所示。

```
ODS RTF PATH='/path/to/my/directory/' FILE='file.rtf';
ODS HTML PATH='/path/to/my/directory/'
FRAME='file.html' CONTENTS='contents.html'
BODY='body.html';
```

如果你有多个使用相同 PATH= 的 ODS 语句，可以使用宏变量进一步简化。

```
%LET MYPATH=/path/to/my/directory/;
ODS RTF PATH="&MYPATH" FILE='file.rtf';
ODS HTML PATH="&MYPATH"
FRAME='file.html' CONTENTS='contents.html'
BODY='body.html';
```

除了内容文件进入 PATH= 目录外，图形也会进入此目录。对于不支持 PATH= 的目标，你可以使用 GPATH= 为图形文件指定单独的目录。

## 将 ODS 输出导出为“字符”分隔值

当大多数用户听到 CSV 这个术语时，他们可能会想到“逗号分隔值”。在 ODS 中，有一个名为 TAGSETS.CSV 的目标。虽然这个名称中的 C 最初代表逗号，但分隔符字符可以通过选项配置，因此我喜欢称其为字符分隔值，以提醒人们不必使用逗号。

获取 ODS 输出的逗号分隔值文件的最简单方法是使用带有 ODS 三明治技术的 TAGSETS.CSV 目标。

```
ODS TAGSETS.CSV FILE='output.csv';

PROC PRINT DATA=sashelp.class(OBS=5);
RUN;

ODS TAGSETS.CSV CLOSE;
```

输出将如输出 2.4 所示。

**输出 2.4：逗号分隔值输出**

| 观测 | 姓名 | 性别 | 年龄 | 身高 | 体重 |
| --- | --- | --- | --- | --- | --- |
| 1 | Alfred | M | 14 | 69.0 | 112.5 |
| 2 | Alice | F | 13 | 56.5 | 84.0 |
| 3 | Barbara | F | 13 | 65.3 | 98.0 |
| 4 | Carol | F | 14 | 62.8 | 102.5 |
| 5 | Henry | M | 14 | 63.5 | 102.5 |

你不必使用逗号来分隔文件中的数据点：使用 DELIMITER 选项，我们可以将字符更改为任何想要的字符。下面的代码演示了一个由和号（&）分隔的文件。

```
ODS TAGSETS.CSV FILE='output.txt' OPTIONS(DELIMITER='&');

PROC PRINT DATA=sashelp.class(OBS=5);
RUN;

ODS TAGSETS.CSV CLOSE;
```

此程序代码生成输出 2.5。

**输出 2.5：使用和号作为分隔符的字符分隔值输出**

```
"Obs"&"Name"&"Sex"&"Age"&"Height"&"Weight"
"1"&"Alfred"&"M"&14&69.0&112.5
"2"&"Alice"&"F"&13&56.5&84.0
"3"&"Barbara"&"F"&13&65.3&98.0
"4"&"Carol"&"F"&14&62.8&102.5
"5"&"Henry"&"M"&14&63.5&102.5
```

有许多其他选项可以控制 CSV 文件中的内容。要获取这些其他选项的文档，请使用 OPTIONS(DOC='HELP') 选项运行目标。

```
ODS TAGSETS.CSV FILE='output.txt' OPTIONS(DOC='HELP');
```

# 第 3 章：表格和文本技巧

- 过程特定的表格功能
- 创建一次性表格
- 控制 PROC PRINT 中的空行
- 在 PROC REPORT 中创建跨行
- 防止 PROC TABULATE 中的单元格合并
- 使用 DATA_NULL_ 创建表格
- 一次性设置所有基于模板的表格的样式
- 使用报告编写接口创建临时表格
- 生成项目符号列表和文本块
- 创建项目符号列表
- 创建嵌套列表
- 创建文本块

在本章中，我们将回顾一些增强表格结构、创建文本块和生成项目符号列表的技巧。其中一些技巧实际上是 Base 报告过程的技巧，但这些选项存在是为了增强 ODS 报告，因此它们似乎很适合这样一本书。

## 过程特定的表格功能

所有 Base 报告过程都有自己的一组用于增强表格结构的功能。以下部分演示了其中一些功能。

### 创建一次性表格

有时你希望创建一个只打印一次的表格，并且已经准备好数据集。你可能会使用 PROC REPORT 或 PROC PRINT 来完成此操作，但如果你想创建任意的表格标题结构，或者想做一些不寻常的事情，例如每个单元格中有多个数据值，那么还有另一个可能有用的替代方案。

如果你使用 PROC ODSSTABLE，则可以使用这些功能。PROC ODSSTABLE 是 PROC TEMPLATE 表格语法的薄封装。PROC ODSSTABLE 内部的语法与表格模板语法相同；它只是添加了一个 DATA= 选项，用于传入要绑定到模板的数据集。

我们不可能在一个技巧中回顾整个表格模板语法，但我们可以回顾基础知识，并展示如何创建超出 PROC REPORT 和 PROC PRINT 所能实现的自定义表格标题结构。

如果不带任何语句或选项使用 PROC ODSSTABLE，它的行为很像 PROC REPORT 或 PROC PRINT，即它只是打印数据集中的所有列。

```
PROC ODSSTABLE DATA=sashelp.class(OBS=3);
RUN;
```

我们可以使用标题模板语法添加自定义标题。下面是一个包含跨越整个表格宽度的表格标题的报告示例。

```
PROC ODSSTABLE DATA=sashelp.class(OBS=3);
DEFINE HEADER header1;
    TEXT 'Class Information';
END;
RUN;
```

**图 3.1：带有表格标题的 PROC ODSSTABLE 输出**

班级信息

| 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|
| Alfred | M | 14 | 69 | 112.5 |
| Alice | F | 13 | 56.5 | 84 |
| Barbara | F | 13 | 65.3 | 98 |

要创建仅跨越某些列的标题，请在标题模板中使用 START= 和 END= 属性。例如，如果我们想创建一个仅从 Age 跨越到 Weight 的标题，可以将上面的代码扩展为如下内容。

```
PROC ODSSTABLE DATA=sashelp.class(OBS=3);
DEFINE HEADER header1;
    TEXT 'Class Information';
END;
DEFINE HEADER header2;
    TEXT 'Specifications';
    START = Age END = Weight;
END;
RUN;
```

然后我们将得到图 3.2 中的输出。

**图 3.2：带有跨列标题的 PROC ODSSTABLE 输出**

| 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|
| Alfred | M | 14 | 69 | 112.5 |
| Alice | F | 13 | 56.5 | 84 |
| Barbara | F | 13 | 65.3 | 98 |

请注意，我们的标题引入了一个间隙，但 ODS 会拉伸 Name 和 Sex 标题以填充它。你可以添加任意数量的标题。它们会继续相互堆叠，并在累积时填充空间。使用表格标题和 START= 及 END= 属性，你可以创建想要的任何表格标题结构。

## 控制 PROC PRINT 中的空行

PROC PRINT 可以在指定间隔处插入空行。此功能可以通过在表格中创建隐式分组来使报告更易读。除了插入空行外，你还可以在空行上设置样式属性以强调它。在与 listing 以外的目标一起使用此功能时，计数器在每个 BY 组后重置。让我们从每 3 行后插入一个空行的简单示例开始。

```
PROC PRINT BLANKLINE=3 DATA=sashelp.class(OBS=9);
RUN;
```

请注意上面代码中的 BLANKLINE =3。图 3.3 显示了该代码的输出。

**图 3.3：使用 BLANKLINE= 选项的 PROC PRINT**

| 观测 | 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|---|
| 1 | Alfred | M | 14 | 69.0 | 112.5 |
| 2 | Alice | F | 13 | 56.5 | 84.0 |
| 3 | Barbara | F | 13 | 65.3 | 98.0 |
| | | | | | |
| 4 | Carol | F | 14 | 62.8 | 102.5 |
| 5 | Henry | M | 14 | 63.5 | 102.5 |
| 6 | James | M | 12 | 57.3 | 83.0 |
| | | | | | |
| 7 | Jane | F | 12 | 59.8 | 84.5 |
| 8 | Janet | F | 15 | 62.5 | 112.5 |
| 9 | Jeffrey | M | 13 | 62.5 | 84.0 |

要将样式应用于空行，请使用类似于数据集选项的语法，即在以空格分隔的键值对列表周围使用括号。两个关键字选项是 COUNT= 和 STYLE=。COUNT= 只是一个整数，指示每个空行之间的行数。STYLE= 是用于在模板和报告过程的语句上应用样式元素和覆盖的同一 STYLE= 选项。那里



在此上下文中，除了 BACKGROUNDCOLOR 之外，没有多少有意义的样式属性。下面是一个示例，它在每 3 行之后打印一个空行，并将该行的背景色设为红色。

```
PROC PRINT BLANKLINE=(COUNT=3
                 STYLE={BACKGROUNDCOLOR=RED})
                 DATA=sashelp.class(OBS=9);
RUN;
```

图 3.4 显示了带有彩色行的输出。

### 图 3.4: 使用带样式的 BLANKLINE= 选项的 PROC PRINT 输出

| Obs | 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|---|
| 1 | Alfred | M | 14 | 69.0 | 112.5 |
| 2 | Alice | F | 13 | 56.5 | 84.0 |
| 3 | Barbara | F | 13 | 65.3 | 98.0 |
| 4 | Carol | F | 14 | 62.8 | 102.5 |
| 5 | Henry | M | 14 | 63.5 | 102.5 |
| 6 | James | M | 12 | 57.3 | 83.0 |
| 7 | Jane | F | 12 | 59.8 | 84.5 |
| 8 | Janet | F | 15 | 62.5 | 112.5 |
| 9 | Jeffrey | M | 13 | 62.5 | 84.0 |

## 在 PROC REPORT 中创建跨行

默认情况下，PROC REPORT 会将分组或排序变量中的重复值置空。这在列表输出中呈现出跨行的外观，但在使用表格边框的其他目标中，效果并不理想。不过，PROC REPORT 中有一个选项允许你合并这些置空的单元格，使它们显示为单个表格单元格。该选项称为 SPANROWS。使用此选项非常简单。下面是一个示例。

```
PROC REPORT SPANROWS DATA=sashelp.class(OBS=8);
     COL sex name age height weight;
     DEFINE sex / ORDER;
RUN;
```

图 3.5 显示了上述代码的输出，展示了表格左侧的跨行效果。

### 图 3.5: 使用 SPANROWS 选项的 PROC REPORT

| 性别 | 姓名 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|
| F | Alice | 13 | 56.5 | 84 |
| | Barbara | 13 | 65.3 | 98 |
| | Carol | 14 | 62.8 | 102.5 |
| | Jane | 12 | 59.8 | 84.5 |
| | Janet | 15 | 62.5 | 112.5 |
| M | Alfred | 14 | 69 | 112.5 |
| | Henry | 14 | 63.5 | 102.5 |
| | James | 12 | 57.3 | 83 |

## 防止 PROC TABULATE 中的单元格合并

默认情况下，当 PROC TABULATE 在表格左侧有类变量标题时，它会在表格中创建一个额外行，该行必须由第一行数据单元格跨行。这种添加导致第一行数据单元格比表格其余部分的单元格更大。在许多目标中，它还会将实际数据值有效地放在第一行数据行中，下方有一个空白数据行（尽管在视觉上并非如此，因为渲染器会跨行单元格并将数据值底部对齐）。

一个特别成问题的目标是 ExcelXP。因为数据值进入第一行，这可能会导致引用单元格的公式出现问题。为绕过此问题，PROC TABULATE 有一个名为 NOCELLMERGE 的选项。该选项导致第一行的数据单元格为空，数据值进入第二行，且没有任何跨行效果。

下面是一个使用 NOCELLMERGE 选项的示例。数据单元格被着色为红色，以显示它们不再跨越前两行。

```
PROC TABULATE DATA=sashelp.class;
CLASS sex age;
TABLE sex*{style={backgroundcolor=red}} all, age
/ NOCELLMERGE;
RUN;
```

图 3.6 显示了此代码的输出。

### 图 3.6: 使用 NOCELLMERGE 选项的 PROC TABULATE

| | 11 | 12 | 13 | 14 | 15 | 16 |
|---|---|---|---|---|---|---|
| 性别 | N | N | N | N | N | N |
| F | 1 | 2 | 2 | 2 | 2 | 2 |
| M | 1 | 2 | 1 | 2 | 2 | 1 |
| 全部 | 2 | 5 | 3 | 4 | 4 | 1 |

## 使用 DATA__NULL__ 创建表格

许多用户熟悉使用 DATA__NULL__ 创建输出，但这种方式不太符合 ODS 规范。这涉及使用 PUT 语句输出临时数据值。从 DATA step 创建表格的更 ODS 友好方式是使用 FILE PRINT ODS 语句。

此语句与表格模板配合使用，以创建由 DATA step 驱动的表格。我们在“创建一次性表格”中简要讨论过表格模板。在那里，我们使用 PROC ODSTABLE 创建了带有任意表格标题的表格。由 DATA step 驱动的表格模板的优势在于，可以在表格呈现过程中使用 DATA step 内的逻辑来修改数据值。

下面是使用 DATA__NULL__ 呈现表格的最基本用法。首先，使用 PROC TEMPLATE 创建表格模板。然后，DATA step 在 FILE PRINT ODS 语句中使用该模板来指示表格的外观。

```
PROC TEMPLATE;
  DEFINE TABLE mytable;
END;
RUN;
```

```
DATA__NULL__;
  SET sashelp.class(OBS=3);
  FILE PRINT ODS=(TEMPLATE='mytable');
  PUT _ODS_;
RUN;
```

上述代码生成的报告如图 3.7 所示。

### 图 3.7: 使用 DATA__NULL__ 呈现表格模板

| 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|
| Alfred | M | 14 | 69 | 112.5 |
| Alice | F | 13 | 56.5 | 84 |
| Barbara | F | 13 | 65.3 | 98 |

由于我们的表格模板为空，它只是使用所有默认设置。我们可以像在“创建一次性表格”中那样为表格添加标题，但由于我们在 DATA step 中，我们将演示一种仅在此上下文中才能实现的功能。

在创建表格的过程中，可以在 DATA step 中修改或生成数据值。这可能包括汇总、填充缺失值、添加空行等。选项实际上只受你想象力的限制，只要它们仍然符合表格的列结构即可。下面是一个示例，用于创建数据中数值列的汇总行。请注意，在此示例中，我们还使用 COLUMN 语句来限制显示的列，因为我们在 DATA step 中使用了不希望在每个观察值处显示的其他变量。

```
PROC TEMPLATE;
DEFINE TABLE mytable;
    COLUMN name sex age height weight;
END;
RUN;
```

```
DATA_NULL_;
SET sashelp.class(OBS=3) END=last;
FILE PRINT ODS=(TEMPLATE='mytable');
agetotal + age;
heighttotal + height;
weighttotal + weight;
PUT _ODS_;
IF last THEN DO;
    PUT _ODS_ @1 'Total'
        @2 ' '
        @3 agetotal
        @4 heighttotal
        @5 weighttotal;
END;
RUN;
```

图 3.8 显示了上述代码的输出。

### 图 3.8: 在使用表格模板时在 DATA_NULL_ 中创建汇总行

| 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|
| Alfred | M | 14 | 69 | 112.5 |
| Alice | F | 13 | 56.5 | 84 |
| Barbara | F | 13 | 65.3 | 98 |
| 总计 | | 40 | 190.8 | 294.5 |

## 一次性设置所有基于模板的表格的样式

有时，一次性向所有现有表格模板添加某些内容会很有用。这么做最常见的原因可能是创建交替颜色的行。为单个表格模板做到这一点并不困难；代码如下：

```
PROC TEMPLATE;
DEFINE TABLE mytable;
    CELLSTYLE MOD(_ROW_,2) AS {BACKGROUNDCOLOR=WHITE},
                  1 AS {BACKGROUNDCOLOR=GRAY};
END;
RUN;
```

CELLSTYLE-AS 语句会为表格中的每个数据单元格调用。_ROW_ 变量是一个内置变量，每行递增一次。AS 后面的值是要应用的样式覆盖。每个用逗号分隔的条件会被测试，直到找到一个为真的条件，然后应用样式覆盖。一旦找到为真的条件，处理即停止。上述代码在结尾使用了一个简单的技巧。使用条件 1 来确保最后一个条件始终为真。这产生了默认情况的效果。

虽然此代码对我们的单个表格模板有效，但我们希望对 SAS 中所有基于模板的表格实现交替颜色。为此，我们使用一个名为 Base.Template.Table 的特殊模板。此表格模板是所有表格模板的父级。它默认不存在，但如果你定义它，它将自动添加到 SAS 所用所有表格模板的父级链中。要定义一个实现交替行颜色的 Base.Template.Table，你需要将上述代码中的“mytable”更改为 Base.Template.Table，如下所示。

```
PROC TEMPLATE;
DEFINE TABLE Base.Template.Table;
    CELLSTYLE MOD(_ROW_,2) AS {BACKGROUNDCOLOR=WHITE},
                  1 AS {BACKGROUNDCOLOR=VERY LIGHT GRAY};
END;
```





RUN;

定义此模板后，所有基于模板的表（所有非PRINT、非REPORT、非TABULATE和非FREQ CROSSTABS表）都将具有交替行颜色。图3.9显示了PROC CONTENTS的Engine/Host表。

## 图 3.9：使用Base.Template.Table创建交替行颜色

| Engine/Host Dependent Information |
|---|
| 数据集页面大小 | 65536 |
| 数据集页面数 | 1 |
| 第一个数据页 | 1 |
| 每页最大观测数 | 1632 |
| 第一个数据页中的观测数 | 19 |
| 数据集修复次数 | 0 |
| ExtendObsCounter | YES |
| 文件名 | C:\SASv9\sasgen\wky\mva-v940isas_dvdsid\windnt\en\sashelp\class.sas7bdat |
| 创建版本 | 9.0401M0 |
| 创建主机 | NET_SRV |

使用相同的技术，还可以更改其他样式属性。您也可以更改条件以执行不同类型的交替，甚至使条件依赖于原始样式元素名称(_STYLE_)。

## 使用报告编写接口创建临时表

虽然使用表模板和DATA _NULL_可以获得相当定制的表（如我们在之前的技巧中所示），但有时您确实需要对表结构进行完全控制。实现此目的的唯一方法是使用报告编写接口（RWI）。这种基于DATA步骤的接口本质上是ODS表构建方法的直接链接。您需要自行创建表、行和单元格。由于您需要负责整个表结构，代码可能会变得冗长，但它将允许您执行任何所需操作。主要的表构建方法如下：

```
/* Start and end a table */
obj.TABLE_START(args) and obj.TABLE_END(args)
```

```
/* Start and end a table head section */
obj.HEAD_START(args) and obj.HEAD_END(args)
```

```
/* Start and end a table body section */
obj.BODY_START(args) and obj.BODY_END(args)
```

```
/* Start and end a table foot section */
obj.FOOT_START(args) and obj.FOOT_END(args)
```

```
/* Start and end a table row */
obj.ROW_START(args) and obj.ROW_END(args)
```

```
/* Create a table cell */
obj.FORMAT_CELL(args)
```

这些方法中的每一个都接受STYLE_ELEM和/或STYLE_ATTR参数，以分别指定该项目使用的样式元素或样式属性。FORMAT_CELL方法接受一个DATA参数，可以是字符串、数字或变量名。它还接受COLUMN_SPAN和ROW_SPAN，以指定单元格应跨越多少列或行。当然，这些方法还有更多选项本技巧不会涵盖，但仅凭这几个选项就能让您受益匪浅。让我们来看一个示例。

```
DATA _NULL_;
   SET sashelp.class(obs=3) end=last;

/* Do table start and header section
   on first observation */
IF _N_ = 1 THEN DO;
   /* Instantiate the odsout object */
   DECLARE odsout obj();

   /* Start table */
   obj.TABLE_START();
   obj.HEAD_START();
   obj.ROW_START();
   obj.FORMAT_CELL(
      DATA: 'Class Information',
      COLUMN_SPAN: 3
   );
   obj.ROW_END();
   obj.HEAD_END();
   obj.BODY_START();
END;

/* Create data rows */
obj.ROW_START();
/* Name cell spans whole table */
obj.FORMAT_CELL(
DATA: name,
COLUMN_SPAN: 3
);
obj.ROW_END();

obj.ROW_START();
/* Data cells */
obj.FORMAT_CELL(DATA: age);
obj.FORMAT_CELL(DATA: height);
obj.FORMAT_CELL(DATA: weight);
obj.ROW_END();

/* Close off the table at the last observation */
IF last THEN DO;
obj.BODY_END();
obj.TABLE_END();
END;

RUN;
```

图3.10显示了上述示例的输出。如您所见，这种构建表的方法允许您做几乎任何想做的事情，只要您愿意花时间逐个单元格构建表。

## 图 3.10：使用报告编写接口生成的输出

| Class Information | | |
|---|---|---|
| Alfred | | |
| 14 | 69 | 112.5 |
| Alice | | |
| 13 | 56.5 | 84 |
| Barbara | | |
| 13 | 65.3 | 98 |

ODS最近新增的功能之一是能够创建项目符号列表和文本块。虽然您可以使用标题、脚注或ODS TEXT创建一些文本效果，但PROC ODSLIST和PROC ODSTEXT为您的文本输出提供了更多控制。

## 创建项目符号列表

传统上，ODS输出仅包含表和图形，但从SAS 9.3开始，您也可以创建文本块和项目符号列表。接下来的几个技巧将重点介绍这些新的输出类型。其中最简单的是由PROC ODSLIST创建的项目符号列表。创建项目符号列表最简单（也可能最常见）的方法是创建仅使用静态文本的列表。下面是使用静态字符串的非常简单的列表结构。

```
PROC ODSLIST;
ITEM 'Apples';
ITEM 'Oranges';
ITEM 'Bananas';
RUN;
```

此列表的输出如图3.11所示。

## 图 3.11：PROC ODSLIST输出

![](img/04d1444625f83101f990f6a952c7f087_58_0.png)

PROC ODSLIST中的每个ITEM语句都在项目符号列表中创建一个项目。ITEM语句的参数是一个SAS表达式，因此可以包含变量名以及DATA步骤函数。要使用变量名，我们需要一个数据集。与大多数其他过程一样，PROC ODSLIST有一个DATA=选项。下面是一个使用数据集和更复杂的SAS表达式作为项目内容的示例。

```
PROC ODSLIST DATA=sashelp.class(OBS=3);
ITEM name || ': '
    PUT(age, BEST.) || ' '
    PUT(height, BEST.) || ' '
    PUT(weight, BEST.);
RUN;
```

将数据集与PROC ODSLIST一起使用时，数据集中的每个观测都会导致呈现PROC ODSLIST块的全部内容。因此，如果在块中放置多个ITEM语句，则每个观测将获得相应数量的项目。图3.12显示了上述示例的输出。

## 图 3.12：使用SAS表达式的PROC ODSLIST输出

![](img/04d1444625f83101f990f6a952c7f087_59_0.png)

## 创建嵌套列表

在上一个技巧中，我们介绍了项目符号列表的基本用法。嵌套列表可能会引起一些混淆，因此它们有自己的技巧。ITEM语句实际上有两种用法，具体取决于如何使用。在上一个技巧中，参数是一个SAS表达式，语句到此结束。为了实现嵌套列表，项目也需要能够嵌套。这需要一个以END语句结束的ITEM语句。使用这种类型的项目时，不能有SAS表达式。

基本规则是这样：如果项目带有SAS表达式，则项目块在该语句处结束；如果项目没有SAS表达式，则项目以END语句结束。这听起来比实际更复杂，所以让我们来看一个示例。我们已经见过带有SAS表达式（且无END语句）的ITEM语句，那么让我们来看看一个以END语句结束的项目。

```
PROC ODSLIST;
    ITEM;
        P 'Apples';
        P 'Oranges';
        P 'Bananas';
    END;
END;
```

此代码不是创建三个项目，而是创建一个包含三个段落的项目。为了嵌套列表，您将使用一个ITEM / END块，并在其中嵌套一个LIST / END块。在几乎所有情况下，都应该用P元素开始ITEM块，以指示该项目的内容。如果不这样做，您将得到一个在嵌套列表上方没有文本的项目符号。以下是格式化嵌套列表的正确方法。

```
PROC ODSLIST;
    ITEM;
    P 'Apples';
    LIST;
    ITEM 'Macintosh';
    ITEM 'Braeburn';
    ITEM 'Pink Lady';
    END;
    END;
ITEM 'Oranges';
ITEM 'Bananas';
RUN;
```

此代码的输出如图3.13所示。

## 图 3.13：来自PROC ODSLIST的嵌套列表

![](img/04d1444625f83101f990f6a952c7f087_60_0.png)

## 创建文本块

除了能够创建项目符号列表外，您还可以创建称为“文本块”的段落和列表组合。这是处理列表和文本的更常见方式，因为它比PROC ODSLIST更灵活。在文本块中，您可以做的最简单的事情是使用PROC ODSTEXT创建单个段落的文本。

```
PROC ODSTEXT;
P 'A single paragraph of text.';
RUN;
```

当然，您也可以在同一文本块中创建多个段落。

```
PROC ODSTEXT;
P 'The first paragraph of text.';
P 'The second paragraph of text.';
P 'The third paragraph of text.';
```





```
RUN;
```

图 3.14 显示了上述代码的输出。

### 图 3.14: 由 PROC ODSTEXT 创建的文本段落

![](img/04d1444625f83101f990f6a952c7f087_61_0.png)

如前所述，列表也可以与段落结合使用。列表的语法与 PROC ODSLIST 中相同。以下是同时使用段落和列表的示例。

```
PROC ODSTEXT;
  P 'Apples';
  LIST;
    ITEM 'Macintosh';
    ITEM 'Braeburn';
    ITEM 'Pink Lady';
  END;
  P 'Oranges';
  P 'Bananas';
RUN;
```

与 PROC ODSLIST 一样，您可以将数据集与 PROC ODSTEXT 一起使用。同样，对于每个观测值都会生成整个文本块。以下是使用数据集的小示例。

```
PROC ODSTEXT DATA=sashelp.class(OBS=3);
  P name || ': ' ||
    PUT(age, BEST.) || ' ' ||
    PUT(height, BEST.) || ' ' ||
    PUT(weight, BEST.);
RUN;
```

此代码的输出如图 3.15 所示。

### 图 3.15: 使用数据集的 PROC ODSTEXT 输出

Alfred: 14 69 112.5
Alice: 13 56.5 84
Barbara: 13 65.3 98

# 第 4 章：样式技巧

- 基础入门
- 生成所有样式的示例
- 创建简单样式
- 创建简单 CSS 样式
- 确定要使用的正确样式元素
- 处理边框和填充
- 使用 CELLPADDING 而非 PADDING
- 什么是 BORDERSPACING 和 BORDERCOLLAPSE？
- 单独控制边框
- 交替表格行颜色
- 使用 RGBA 颜色
- 高级交通灯功能
- 使用 CSS
- 引用 CSS 样式
- 从 CSS 导入 CSS
- 基于 CSS 中媒体类型的样式选择
- CSS 颜色模型
- 显示 ODS 的文档对象模型
- 在 CSS 中为打印机目标设置全局字体
- 在 CSS 中使用 ID
- CSS 中的分组样式

自 ODS 诞生以来，样式一直是一个重要话题。样式中可能存在一些棘手的领域，但掌握它们的回报是巨大的。真正使您的报告与众不同的最佳方式就是使用样式。我们为此目的在本书中编纂了一些有效的样式技巧。

## 基础入门

在深入那些更深奥的技巧之前，我们将先了解在 ODS 中使用样式的一些基础知识。这包括查看 SAS 免费提供的样式以及学习如何编写自己的样式。

## 生成所有样式的示例

您的 SAS 安装中包含数十个样式模板。如果您只是想查看每个模板的示例，这可能有点令人望而生畏。然而，这正是 SAS 宏擅长的领域！

以下是一个使用 SAS 宏来实现上述描述的 SAS 作业。此代码创建一个名为 styles.html 的文件，它是各种 ODS 目标中所有可用样式的可点击索引。

```
ODS HTML FILE = "styles.html";

PROC ODSTABLE DATA = sashelp.vstyle;
    COLUMN library style links libname memname;
    DEFINE library;
        HEADER = 'Library';
        COMPUTE AS libname || ' || ' memname;
    END;
    DEFINE links;
        HEADER = 'Samples';
        COMPUTE AS
            '<a href=""' || TRIM(style) || '.html">HTML</a> ' ||
            '<a href=""' || TRIM(style) || '.pdf">PDF</a> ' ||
            '<a href=""' || TRIM(style) || '.rtf">RTF</a> ' ||
            '<a href=""' || TRIM(style) || '.xls">ExcelXP</a> ';
    END;
    DEFINE libname;
        PRINT = OFF;
    END;
    DEFINE memname;
        PRINT = OFF;
    END;
RUN;
```

```
ODS HTML CLOSE;
```

```
%MACRO generateods();
    ODS HTML FILE = "&style..html" STYLE = &style;
    ODS PDF FILE = "&style..pdf" STYLE = &style;
    ODS RTF FILE = "&style..rtf" STYLE = &style;
    ODS TAGSETS.EXCELXP FILE = "&style..xls" STYLE = &style;
    PROC CONTENTS DATA = sashelp.class; RUN;
    ODS TAGSETS.EXCELXP CLOSE;
    ODS RTF CLOSE;
```

```
ODS PDF CLOSE;
ODS HTML CLOSE;
%MEND;
```

```
* Print a sample of each style;
DATA _NULL_;
SET sashelp.vstyle;
CALL SYMPUT('style', TRIM(style));
CALL EXECUTE('%generateods');
RUN;
```

图 4.1 显示了您将看到的输出类型的一小部分示例。

### 图 4.1: SAS 提供的样式模板示例

![](img/04d1444625f83101f990f6a952c7f087_66_0.png)

![](img/04d1444625f83101f990f6a952c7f087_66_1.png)

![](img/04d1444625f83101f990f6a952c7f087_66_2.png)

在列出样式模板时，您可能会注意到一些带有‘printer’后缀。这些样式模板仅用于 ODS 打印机目标。取决于样式模板中使用了哪些功能，它们在某些目标中的效果可能比在其他目标中更好。

## 创建简单样式

大多数时候，当人们开始谈论 PROC TEMPLATE 样式时，他们会告诉您像这样做。

```
PROC TEMPLATE;
DEFINE STYLE MyStyle;
PARENT = Styles.HTMLBlue;
...
END;
RUN;
```

他们首先建议使用继承来开始，然后只更改您想更改的部分。如果您只想更改一两个东西，这种方法可以奏效，但大多数时候它会导致更多工作。不可避免地，您会遇到一些奇怪的继承问题，并不得不通过多个层级的样式模板来追踪它。这就是为什么，大多数时候，我从头开始编写样式。这实际上比听起来更容易。

绝大多数情况下，所有 ODS 报告中 95% 使用的样式元素只有几十个。许多表格报告仅使用以下样式元素：body、systemtitle、systemfooter、table、data、header 和 rowheader。这意味着，对于大多数报告，您只需定义这些样式元素即可使其看起来良好。

以下是一个非常小的样式模板，它不使用继承，但仍能生成外观良好的输出。

```
PROC TEMPLATE;
DEFINE STYLE MyStyle;
CLASS body /
    FONTFAMILY = arial
    FONTSIZE = 11pt
    BACKGROUNDCOLOR = WHITE
    COLOR = BLACK
;
CLASS systemtitle, systemfooter /
    FONTFAMILY = arial
    FONTSIZE = 13pt
    FONTWEIGHT = BOLD
    COLOR = DARK BLUE
;
CLASS table, data, header, rowheader /
    BORDERSPACING = 0
    BORDERCOLLAPSE = COLLAPSE
    BORDERWIDTH = 1pt
    BORDERCOLOR = DARK GRAY
    BORDERSTYLE = SOLID
    FONTFAMILY = arial
    FONTSIZE = 11pt
    COLOR = BLACK
    PADDING = 7px
;
CLASS header, rowheader /
FONTSIZE = 12pt
FONTWEIGHT = BOLD
COLOR = DARK BLUE
BACKGROUNDCOLOR = VERY LIGHT GRAY
;
END;
RUN;
```

就这样。大约 30 行代码，您的大多数报告都能正常工作。图 4.2 显示了使用此新样式的一些 HTML 输出。

### 图 4.2: 使用简单 PROC TEMPLATE 样式的 ODS HTML

![](img/04d1444625f83101f990f6a952c7f087_68_0.png)

| 观测值 | 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|---|
| 1 | Alfred | M | 14 | 69.0 | 112.5 |
| 2 | Alice | F | 13 | 56.5 | 84.0 |
| 3 | Barbara | F | 13 | 65.3 | 98.0 |
| 4 | Carol | F | 14 | 62.8 | 102.5 |
| 5 | Henry | M | 14 | 63.5 | 102.5 |

一旦做到这一步，您可以检查是否需要任何样式元素。对于 HTML 输出，您可能已经注意到过程标题没有样式。这需要定义 proctitle 样式元素。如果您运行 PDF，您会注意到页码和日期没有样式。这需要定义 pageno 和 bodydate 样式元素。

添加这些缺失的部分后，您将拥有一个适用于此报告的样式。如果您添加需要其他样式元素的新输出，可以简单地将其添加进去。您将不再有来源不明的神秘样式属性。

## 创建简单 CSS 样式

前一个技巧介绍了如何使用 PROC TEMPLATE 创建不带继承的样式。事实上，一旦移除了 PROC TEMPLATE 的样式模板继承，它的行为就更像层叠样式表（CSS）。由于 ODS 也支持 CSS，您可以同样轻松地使用 CSS 语法重写该 PROC TEMPLATE 样式定义。您甚至可以利用 CSS 中的一些语法快捷方式使其更简洁。

以下是与前一个技巧中 PROC TEMPLATE 样式模板对应的 CSS 代码。

```
.body {
    font: 11pt arial;
    background-color: white;
    color: black;
}
.systemtitle, .systemfooter {
    font: bold 13pt arial;
    color: #0000bd;
}
.table, .data, .header, .rowheader {
    border-spacing: 0;
    border-collapse: collapse;
    border: 1px solid #5e5e5e;
    font: 11pt arial;
    color: black;
    padding: 7px;
}
.header, .rowheader {
    font-size: 12pt;
    font-weight: bold;
    color: #0000bd;
    background-color: #d4d4d4;
}
```

如您所见，使用 CSS 快捷属性，可以将代码量缩减到接近 20 行。要使用 CSS 而不是 PROC TEMPLATE 样式，请使用 CSSSTYLE= 选项


如下所示。

```
ODS HTML CSSSTYLE='myfile.css';
```

以下是使用 CSS 样式的输出。

### 图 4.3: 使用简单 CSS 样式的 ODS HTML 输出

![](img/04d1444625f83101f990f6a952c7f087_70_0.png)

## 确定要使用的正确样式元素

前几条技巧都依赖于能够确定正在使用哪个样式元素，以便可以定义它们来创建最小样式模板。如果您经常使用样式，并且已经知道哪个样式元素名称对应报表中的区域，这很容易；但如果您是初学者呢？有一个名为 TAGSETS.STYLE_POPUP 的 ODS 目标可以帮助您做到这一点。

虽然它有点过时且仅适用于 Microsoft Internet Explorer，但 TAGSETS.STYLE_POPUP 的输出仍然非常有用。它会创建一个带有额外 JavaScript 的 HTML 文件，用于显示样式信息。您只需像往常一样运行报表，并添加 TAGSETS.STYLE_POPUP 输出（调用方式如下）。

```
ODS TAGSETS.STYLE_POPUP FILE='popup.html';
...
ODS TAGSETS.STYLE_POPUP CLOSE;
```

输出将看起来就像标准 HTML 输出一样，但当您将光标悬停在报表上时，将显示一个工具提示，告知您高亮区域所使用的样式元素名称。如果在工具提示开头看到 r、l 或 c，可以忽略它。这仅表示对齐方式。

除了工具提示外，您还可以单击报表的高亮区域，查看该样式元素的 PROC TEMPLATE 代码会是什么样子。这并不是输入的完美表示，因为转换过程中会丢失一些样式信息，但它确实能让您非常接近地了解原始样式代码的样子。

图 4.4 显示了一个 TAGSETS.STYLE_POPUP 示例报表，其中弹出窗口显示了单击的样式元素。

### 图 4.4: TAGSETS.STYLE_POPUP 示例输出

```
STYLE rowheader /
   FONT_FACE = "Arial, 'Albany AMT', Helvetica,",
   FONT_SIZE = 2;
   FONT_WEIGHT = bold;
   FONT_STYLE = roman;
   FOREGROUND = cx112277;
   BACKGROUND = cxedd2f9
;
```

## SAS 系统

| Obs | Name | Sex | Age | Height | Weight |
|---|---|---|---|---|---|
| 1 | Alfred | M | 14 | 69.0 | 112.5 |
| 2 | Alice | F | 13 | 56.5 | 84.0 |
| 3 | Barbara | F | 13 | 65.3 | 98.0 |
| 4 | Carol | F | 14 | 62.8 | 102.5 |
| 5 | Henry | M | 14 | 63.5 | 102.5 |
| 6 | rowheader | M | 12 | 57.3 | 83.0 |
| 7 | Jane | F | 12 | 59.8 | 84.5 |
| 8 | Janet | F | 15 | 62.5 | 112.5 |
| 9 | Jeffrey | M | 13 | 62.5 | 84.0 |
| 10 | John | M | 12 | 59.0 | 99.5 |
| 11 | Joyce | F | 11 | 51.3 | 50.5 |
| 12 | Judy | F | 14 | 64.3 | 90.0 |
| 13 | Louise | F | 12 | 56.3 | 77.0 |
| 14 | Mary | F | 15 | 66.5 | 112.0 |
| 15 | Philip | M | 16 | 72.0 | 150.0 |
| 16 | Robert | M | 12 | 64.8 | 128.0 |
| 17 | Ronald | M | 15 | 67.0 | 133.0 |
| 18 | Thomas | M | 11 | 57.5 | 85.0 |

## 处理边框和填充

边框和填充是密切相关的主题，因此我们将它们归入同一节。边框当然是围绕框（例如表格单元格、段落等）外边缘的线条。填充是单元格内容与边框之间的空间。边框和填充存在一些会引起混淆的问题，因此我们在此进行介绍。

## 使用 CELLPADDING 与 PADDING

关于 CELLPADDING 和 PADDING 样式属性之间的区别，有时会存在一些混淆。这个问题出现得足够频繁，我们认为提供一个相关技巧会很有帮助。从技术上讲，CELLPADDING 并不真正是一个样式属性。它是一个 HTML 表格属性，过去曾用于 HTML 表格以指示表格内单元格周围的填充，但这种应用填充的方法已经相当过时了。填充样式属性借鉴自 CSS，指的是任何框（单元格、段落等）内部内容与该框边框之间的空间。

您可以通过在表格的单元格上使用 PADDING 来模拟表格上的 CELLPADDING。事实上，在 SAS 9.2 中，这两个属性被别名在一起，因为这似乎无害（表格不能有填充，且除了表格之外没有其他东西具有单元格填充）。然而，在 SAS 9.3 中这一做法被撤销了，因为某些网络浏览器仍会尝试将填充应用于表格，导致奇怪的结果。

区分两者的主要原因是 HTML5 不支持 CELLPADDING，CSS 也不支持。要在表格中实现填充，需要在表格单元格上使用 PADDING 样式属性。

以下是使用 PROC TEMPLATE 样式向单元格应用填充的传统方法。

```
CLASS table /
    CELLPADDING = 5px
;
```

在 CSS 中，您应改为执行以下操作。

```
.data, .header, .rowheader {
    padding: 5px;
}
```

另一种方法是引用数据表格内部的 TD 和 TH 元素。

```
.table th, .table td {
    padding: 5px;
}
```

如果您使用 HTML5，最好使用 CSS 方法来应用填充。PADDING 属性在 PROC TEMPLATE 样式中也可用。您可以按照以下方式将此处的第一个 CSS 示例重写为 PROC TEMPLATE 语法。

```
CLASS data, header, rowheader /
    PADDING = 5px;
```

PADDING 属性相对于 CELLPADDING 的一个好处是，可以使用 PADDINGTOP、PADDINGBOTTOM、PADDINGLEFT 和 PADDINGRIGHT 为单元格的每一侧设置不同的填充值。有时，当左侧和右侧填充略大于顶部和底部填充时，表格看起来会更美观。这些填充属性允许您创建这种效果。

## 什么是 BORDERSPACING 和 BORDERCOLLAPSE？

除了前一条技巧中的填充问题外，BORDERSPACING 和 BORDERCOLLAPSE 也是混淆的另一个来源。BORDERSPACING 与 CELLSPACING 完全相同。这两个属性仍然有效，但新术语借鉴自 CSS 术语。BORDERSPACING 指的是表格中单元格之间的空间量。将其设置为零会导致相邻单元格的边框紧密相邻。

使用边框和 BORDERSPACING=0 时的一个问题是，您永远无法获得单像素宽度的边框。相邻单元格的边框会相互抵触，您将得到双倍宽度的边框。虽然繁琐，但可以只在单元格的顶部和左侧添加边框，然后在表格的底部和右侧添加边框，这样在移除边框间距后，它们可以拼合在一起，营造出单像素边框的外观。这显然不是最佳解决方案。

BORDERCOLLAPSE 属性是为了缓解上述问题而创建的。当 BORDERCOLLAPSE 设置为 COLLAPSE 时，相邻边框应合并为单个边框。根据 CSS 规则确定哪个边框更复杂，只会显示其中一个边框。在撰写本文时，只有 ODS HTML 支持此样式属性。

## 单独控制边框

大多数时候，当我们指定边框时，希望在整个表格周围统一应用。但也有情况是，我们只希望在单元格的特定侧面添加边框，或者希望某些边框的样式或颜色不同。为此，ODS 为每个边框侧面、颜色和样式提供了属性。整体边框样式为：

- BORDERWIDTH
- BORDERCOLOR
- BORDERSTYLE

单独的边框样式为：

- BORDERTOPWIDTH
- BORDERTOPCOLOR
- BORDERTOPSTYLE
- BORDERRIGHTWIDTH
- BORDERRIGHTCOLOR
- BORDERRIGHTSTYLE
- BORDERBOTTOMWIDTH
- BORDERBOTTOMCOLOR
- BORDERBOTTOMSTYLE
- BORDERLEFTWIDTH
- BORDERLEFTCOLOR
- BORDERLEFTSTYLE

这些边框属性中的每一个都对应 CSS 样式属性（CSS 属性名在每个单词之间使用连字符；例如 border-top-width、border-top-color 等）。这些单独的边框样式属性在突出显示特定数据单元格或在表格内创建分区时非常有用。

以下是根据数据值突出显示单元格的简单示例。

```
PROC ODSSTABLE DATA=sashelp.class(OBS=10);
   COLUMN name age sex height weight;
   DEFINE COLUMN age;
   CELLSTYLE _VAL_ > 12 AS {BORDERLEFTWIDTH=2pt
      BORDERLEFTSTYLE=SOLID
      BORDERLEFTCOLOR=RED
      BORDERRIGHTWIDTH=2pt
      BORDERRIGHTSTYLE=SOLID
      BORDERRIGHTCOLOR=RED};
   END;
   RUN;
```

图 4.5 显示了上述代码的输出。

### 图 4.5: 单独的边框控制




| 姓名 | 年龄 | 性别 | 身高 | 体重 |
| :--- | :--- | :--- | :--- | :--- |
| Alfred | 14 | 男 | 69 | 112.5 |
| Alice | 13 | 女 | 56.5 | 84 |
| Barbara | 13 | 女 | 65.3 | 98 |
| Carol | 14 | 女 | 62.8 | 102.5 |
| Henry | 14 | 男 | 63.5 | 102.5 |
| James | 12 | 男 | 57.9 | 83 |
| Jane | 12 | 女 | 59.8 | 84.5 |
| Janet | 15 | 女 | 62.5 | 112.5 |
| Jeffrey | 13 | 男 | 62.5 | 84 |
| John | 12 | 男 | 59 | 99.5 |

## 交替表格行颜色

人们喜欢在表格中看到的一种常见效果是交替行颜色。在 SAS 中实现此效果有多种方法，具体取决于过程是否使用表模板（PROC PRINT、PROC REPORT、PROC TABULATE），或者您是否希望使用基于样式模板的方法。

基于表模板的方法适用于所有使用表模板的过程。这包括除 PROC PRINT、PROC REPORT 和 PROC TABULATE 之外的所有过程。它使用 CELLSTYLE AS 语句和 _ROW_ 变量将样式覆盖应用于每一行。您不希望修改所使用的每个表模板，那么如何将其应用于所有表模板呢？

有一个名为 Base.Template.Table 的特殊模板，它是所有表模板的父模板。默认情况下它不存在，但定义后会自动被检测并使用。要创建一个生成交替行颜色的 Base.Template.Table 模板，可以按如下方式定义它。

```
PROC TEMPLATE;
DEFINE TABLE Base.Template.Table;
CELLSTYLE MOD(_ROW_,2) AS
{BACKGROUNDCOLOR=VERY LIGHT GRAY};
END;
RUN;
```

下次运行报告时，所有基于模板的表格都应具有交替行颜色。

## 图 4.6：在表模板中使用 CELLSTYLE AS 实现交替行颜色

| # | 变量 | 类型 | 长度 |
|---|---|---|---|
| 3 | 年龄 | 数值 | 8 |
| 4 | 身高 | 数值 | 8 |
| 1 | 姓名 | 字符 | 8 |
| 2 | 性别 | 字符 | 1 |
| 5 | 体重 | 数值 | 8 |

完成报告后如果不再需要交替颜色，可以按如下方式删除模板。

```
PROC TEMPLATE;
   DELETE Base.Template.Table;
RUN;
```

交替颜色的第二种方法用于 Base 报告过程。只有 PROC REPORT 具有实现此功能的方法，它利用计算块。具体形式如下。

```
PROC REPORT NOWD DATA=sashelp.class;
   COL name age sex height weight;
   COMPUTE name;
      bg + 1;
      IF MOD(bg, 2) then
         CALL DEFINE(_ROW_, 'style',
            'STYLE={BACKGROUNDCOLOR=VERY LIGHT GRAY}');
   ENDCOMP;
RUN;
```

此代码的输出如图 4.7 所示。

## 图 4.7：PROC REPORT 中的交替行颜色

| 姓名 | 年龄 | 性别 | 身高 | 体重 |
|---|---|---|---|---|
| Alfred | 14 | 男 | 69 | 112.5 |
| Alice | 13 | 女 | 56.5 | 84 |
| Barbara | 13 | 女 | 65.3 | 98 |
| Carol | 14 | 女 | 62.8 | 102.5 |
| Henry | 14 | 男 | 63.5 | 102.5 |

最后，您可以使用一种基于样式的方法，该方法适用于基于模板和非基于模板的表格。样式方法确实使用 CSS，因此您需要将此代码添加到 CSS 文件中，或使用 IMPORT 语句将其导入到 PROC TEMPLATE 样式中。您需要的关键 CSS 代码如下。

```
.table tbody tr:nth-child(even) td {
background-color: #e5e5e5;
}
```

代码中的 ‘.table tbody’ 指定此效果仅应发生在数据表格的主体部分。接下来是行规范：tr:nth-child(even)。这表示仅应对父元素（tbody）中的偶数行进行处理。最后，td 表示表格数据单元格（这排除了 Obs 列，因为它是 th 标签）。使用 td 部分是因为并非所有 ODS 目标都允许对行进行样式设置；样式需要应用于单元格。将此添加到 CSS 样式中将产生图 4.8 所示的效果。

## 图 4.8：CSS 中的交替颜色

| 观测数 | 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|---|
| 1 | Alfred | 男 | 14 | 69.0 | 112.5 |
| 2 | Alice | 女 | 13 | 56.5 | 84.0 |
| 3 | Barbara | 女 | 13 | 65.3 | 98.0 |
| 4 | Carol | 女 | 14 | 62.8 | 102.5 |
| 5 | Henry | 男 | 14 | 63.5 | 102.5 |

根据您的需求，可以选择任意一种交替颜色方法。基于样式的方法几乎可以通用，但要求使用基于 CSS 的样式。其他两种方法仅适用于所述的特定情况。选择权在您。

## 使用 RGBA 颜色

RGBA（红、绿、蓝、透明度）颜色与 RGB（红、绿、蓝）颜色非常相似，只是增加了一个 alpha 分量。此 alpha 分量允许您设置该颜色的不透明度。那么，能够使用半透明颜色有什么好处呢？当您使用重叠颜色，或将 RGBA 颜色放在背景图像之上时，它可以让您创建一些非常酷的效果。后一种示例是我在报告中最喜欢做的事情之一，可以让报告真正脱颖而出。

RGB 和 RGBA 颜色的指定方式非常相似。它们为每个分量使用 00-ff（0-255 十进制）的十六进制值。您可能见过以 # 字符开头的 RGB 格式颜色。

```
COLOR = #e5e5e5
```

RGBA 颜色的指定方式相同，但需要 ‘RGBA’ 前缀和一个用于 alpha 的额外分量。

```
COLOR = RGBAe5e5e580
```

让我们举一个例子，使用带有背景图像和交替颜色的表格。颜色将是 RGBA 颜色，以便我们仍然可以看到背景图像透过显示。

```
PROC ODSTABLE DATA=sashelp.class(OBS=12);
STYLE={BACKGROUNDIMAGE=’bgimage.jpg’};
CELLSTYLE MOD(_ROW_,2) AS
    {BACKGROUNDCOLOR=RGBAe5e5e5a0},
    1 AS {BACKGROUNDCOLOR=RGBA0d0d0d0a0};
RUN;
```

图 4.9 显示了输出。如您所见，我们仍然可以透过单元格颜色看到背景图像，从而产生非常酷的效果。

## 图 4.9：带有背景图像的 RGBA 背景颜色

| 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|
| Alfred | 男 | 14 | 69 | 112.5 |
| Alice | 女 | 13 | 56.5 | 84 |
| Barbara | 女 | 13 | 65.3 | 98 |
| Carol | 女 | 14 | 62.8 | 102.5 |
| Henry | 男 | 14 | 63.5 | 102.5 |
| James | 男 | 12 | 57.3 | 83 |
| Jane | 女 | 12 | 59.8 | 84.5 |
| Janet | 女 | 15 | 62.5 | 112.5 |
| Jeffrey | 男 | 13 | 62.5 | 84 |
| John | 男 | 12 | 59 | 99.5 |
| Joyce | 女 | 11 | 51.3 | 50.5 |
| Judy | 女 | 14 | 64.3 | 90 |

应注意的是，只有 HTML 和打印机支持 RGBA 颜色，且只有 HTML 支持表格上的背景图像。不过，您可以在 HTML 和打印机的主体上使用背景图像以产生有趣的效果。

## 高级交通灯功能

许多人在 Base 报告过程中实现了 _交通灯_ 功能，但表模板还有一些您可能不知道的高级交通灯功能。PROC ODSTABLE（基于表模板）支持其他任何过程都无法实现的某些交通灯功能。首先，我们将介绍可在样式模板中使用且适用于所有过程的一些函数，然后介绍特殊的 PROC ODSTABLE 格式化功能。

样式模板中有一些特殊函数，可用于创建更动态的样式属性值。这些函数是 SYMGET(...) 和 RESOLVE(...)。两者都与宏相关。SYMGET('macro-var') 仅获取指定的宏变量。RESOLVE('&macro-var') 与 SYMGET('macro-var') 执行相同的操作。但是，RESOLVE('%macro') 会调用指定的宏并返回结果。在此最后一个函数中，当前单元格的值设置在 _&VAL_ 中。

SYMGET('macro-var') 和 RESOLVE('&macro-var') 并不十分令人兴奋。它们只能获取静态宏变量并返回值。这可能有用，但不会允许您执行数据依赖的样式设置。不过，如果需要，它将允许您参数化样式。

RESOLVE('%macro') 则更加有趣。您可以编写一个宏，使用 &_VAL_ 来确定要为样式属性返回哪个值。以下是一个简单示例。

```
%MACRO weights;
 %IF _VAL_ > 80 %THEN bold;
 %ELSE medium;
 %MEND;
```

```
ODS HTML;
 PROC ODSTABLE DATA=sashelp.class(OBS=7);
 COLUMN name age sex height weight;
 DEFINE COLUMN weight;
 STYLE = {FONTWEIGHT = RESOLVE('%weights') };
 END;
 RUN;
```

```
ODS HTML CLOSE;
```

## 图 4.10：使用 RESOLVE( ) 计算 FONTWEIGHT

| 姓名 | 年龄 | 性别 | 身高 | 体重 |
|---|---|---|---|---|
| Alfred | 14 | 男 | 69 | 112.5 |
| Alice | 13 | 女 | 56.5 | 84 |
| Barbara | 13 | 女 | 65.3 | 98 |
| Carol | 14 | 女 | 62.8 | 102.5 |
| Henry | 14 | 男 | 63.5 | 102.5 |
| James | 12 | 男 | 57.3 | 83 |
| Jane | 12 | 女 | 59.8 | 84.5 |

SYMGET 和 RESOLVE 函数可用于样式覆盖或样式模板，并且适用于所有过程。下一个函数仅适用于表模板。

EXPRESSION(...) 函数具有一些 SYMGET 和 RESOLVE 无法实现的附加功能。它可以引用数据集中的所有变量，而不仅仅是当前数据值。这使您能够根据多个数据值实现条件交通灯。





传递给 EXPRESSION(...) 函数的值是一个标准 SAS 表达式，同样可以访问所有 DATA step 函数。唯一的要求是为样式属性返回适当类型的值。

下面是一个示例。

```
ODS HTML;
PROC ODSTABLE DATA=sashelp.class;
COLUMN name age sex height weight bmi;
DEFINE COLUMN name;
STYLE = {FONTSTYLE =
EXPRESSION('CHOOSE((((weight / (height * height) *
703) > 18) + 1, "ROMAN", "ITALIC")')
};
END;
RUN;
ODS HTML CLOSE;
```

### 图 4.11：使用 EXPRESSION() 计算 FONTSTYLE

| 姓名 | 年龄 | 性别 | 身高 | 体重 |
|---|---|---|---|---|
| Alfred | 14 | M | 69 | 112.5 |
| Alice | 13 | F | 56.5 | 84 |
| Barbara | 13 | F | 65.3 | 98 |
| Carol | 14 | F | 62.8 | 102.5 |
| Henry | 14 | M | 63.5 | 102.5 |
| James | 12 | M | 57.3 | 83 |
| Jane | 12 | F | 59.8 | 84.5 |

## 使用 CSS

使用 CSS 编写样式对 ODS 来说还比较新。它提供了许多使用 PROC TEMPLATE 样式无法实现的功能，因此值得学习。好消息是 CSS 是 Web 标准，因此你可以使用任何来源的文档来了解 CSS 一般知识。CSS 有一些 SAS 扩展，允许你在样式表中访问内部 SAS 信息。下面的技巧中介绍了其中的一些细节。

### 引用 CSS 样式

我们已经看到过一些使用 CSSSTYLE= 选项（而非 STYLE= 选项）将 CSS 格式化样式与 ODS 一起使用的示例。到目前为止，我们只展示了可以使用文件名。但是，你也可以使用 filerefs 和 URLs。Filerefs 是在 SAS 中访问文件的一种相当标准的方式，它们与 CSSSTYLE= 的工作方式相同。你只需将 fileref 作为 CSSSTYLE= 的参数，而不是包含文件名的字符串。

使用 filerefs 可以提供很大的灵活性，甚至允许你引用 URLs。但是，创建 filerefs 有时只是一个不必要的额外步骤。CSSSTYLE= 选项直接接受 URLs。因此，与其创建 fileref 并将其与 CSSSTYLE= 一起使用，不如直接这样做：

```
ODS HTML CSSSTYLE='http://myserver.com/styles/style.css';
```

这样可以让你将 ODS CSS 文件与其他 CSS 文件一起存储在常规 Web 服务器空间中。

### 从 CSS 导入 CSS

之前的技巧展示了以各种方式导入 CSS 文件。但是，这些方法中的每一种都只能访问单个 CSS 文件。很多时候，CSS 文件以模块化方式编写，每个模块都保存在不同的文件中。由于 CSSSTYLE= 只接受单个文件，这可能会成为一个问题。但是，CSS 本身有一个解决方案：@import 规则。

@import 规则允许你从 CSS 文件导入 CSS 文件，从而使内容看起来就像来自单个文件一样。下面是一个示例。假设我们有三个 CSS 文件。第一个是 CSS 重置文件，它将所有常见样式元素重置为标准值（reset.css）。第二个是公司 CSS 文件，它包含公司的样式（company.css）。第三个是我们的一组个人样式（personal.css）。

为了使所有这些看起来都来自同一个 CSS 文件，我们在新的 CSS 文件（mystyle.css）中按如下方式使用 @import 规则。

```
@import url('reset.css');
@import url('company.css');
@import url('personal.css');
```

现在我们可以使用 CSSSTYLE= 引用这个新的 CSS 文件，以包含所有子 CSS 文件。

```
ODS HTML CSSSTYLE='mystyle.css';
```

请注意，如果并非所有 CSS 文件都在同一目录中，则 @import 规则中 CSS 文件的路径相对于主 CSS 文件。

### 基于 CSS 中媒体类型的样式选择

为各种 ODS 目标编写样式时的一个常见问题是，并非所有样式属性在所有目标中都同样有效。此外，有时你希望在网页上使用字体颜色，但在打印表单中不希望使用这些颜色。这通常会导致编写一种并非真正适合所有目标的样式，或者创建多个样式（每个目标一个优化的样式）。但是，使用 CSS，你可以使用媒体类型来编写一个包含每个目标优化的单一样式。

在 SAS 9.4 之前，媒体类型必须在 ODS 目标的语句中显式指定，如下所示。

```
ODS HTML CSSSTYLE='mystyle.css'(web);
ODS PDF CSSSTYLE='mystyle.css'(print);
```

媒体类型只是 CSS 文件名后括号内的一组空格分隔的名称。CSS 规范中有一些媒体类型的标准名称，但 ODS 允许你使用任何希望的名称。它们只需与 CSS 文件本身中使用的名称匹配即可。上面的 SAS 代码选择了 CSS 文件中的媒体类型，但 CSS 看起来是什么样的呢？下面是一个小示例。CSS 文件的大部分将是全局的，并应用于两个目标，但创建了“web”和“print”媒体类型，仅应用于请求它们的目标。

```
/* global styles */
.body {
background-color: white;
color: black;
font: 11pt arial;
}

.table, .table th, .table td {
border: 1px solid gray;
}

.table th, .table td {
padding: 5px 8px;
font: 11pt arial;
}

/* web styles */
@media web {
.table th {
background-color: #800000;
color: white;
}
.table td {
background-color: #e5e5e5;
}
}

/* print styles */
@media print {
.table th, table td {
font: 11pt times;
}
.table th {
font-weight: bold;
}
}
```

你可以在上面的代码中看到，有用 @media 标记的部分，这些部分被命名并在花括号中分组。只有在指定给定名称的媒体类型时，这些组内的样式才会应用。在此示例中，我们有名为“web”和“print”的部分，它们对应于前面代码块中 ODS 目标语句上指定的媒体类型。

媒体类型的名称完全是任意的。你可以随意创建任意数量的名称，并在 CSSSTYLE= 选项中一次最多选择 10 个。在 SAS 9.4 中，事情变得更简单一些，因为 ODS 打印机目标会自动设置“print”媒体类型，因此你不需要显式指定它。你只需在 CSS 文件中添加一个“@media print”部分，ODS 打印机目标就会自动包含它。

### CSS 颜色模型

如果你认为在 PROC TEMPLATE 样式中指定颜色的方法已经很多了（RGB、RGBA 以及所有 SAS/GRAPH 颜色变体），那你还没见过什么呢。CSS 提供了许多指定颜色的方法，因此总会有一种让你满意的方法。

为了快速总结 ODS CSS 文件中支持的所有颜色模型，以下是一个列表。

- #RGB
- #RRGGBB
- RGB(R, G, B)
- RGBA(R, G, B, A)
- CMYK(C, M, Y, K)
- CMYKA(C, M, Y, K, A)
- HSL(H, S, L)
- HSLA(H, S, L, A)

除此之外，CSS 指定了许多标准颜色名称（包括 aqua、black、blue、fuchsia、gray 等）。并且 ODS 像许多浏览器一样，支持 X11 系统使用的大量颜色名称列表（包括 AliceBlue、AntiqueWhite、Aqua、Azure 等）。CSS 和 X11 颜色的列表和示例可以在网上找到。

指定颜色的方法有很多。虽然你可以在网上的许多地方找到关于这些颜色的文档，但让我们在此简要介绍一下。

#RGB 和 #RRGGBB 可能看起来很熟悉。它们只是带有 # 前缀的红、绿、蓝分量颜色。在三字母形式中，R、G 和 B 是 0-f 的十六进制值。在六字母版本中，RR、GG 和 BB 是 00-ff 的十六进制值。在这两种情况下，表示的值范围都是 0-255 十进制，其中 0 表示该分量没有贡献，而 255 表示该分量的 100% 贡献。

RGB(...) 和 RGBA(...) 形式也允许你指定红、绿、蓝分量，但值与十六进制版本不同。每个颜色分量的值必须用十进制（0-255）或百分比（0%-100%；必须包含百分号）来指定。Alpha 值可以使用 0%-100% 的百分比或 0-1 的小数来指定。以下是一些示例。

```
rgb( 0, 80, 255 )
rgb( 10%, 20%, 5% )
rgba( 255, 255, 0, 50% )
rgba( 50%, 50%, 100%, 0.8 )
```

CMYK(...) 和 CMYKA(...) 颜色与 RGB(...) 形式非常相似，但它们只接受每个颜色分量的百分比。Alpha 值仍然可以是百分比或小数。请注意，ODS 不原生支持 CMYK 颜色。它们在内部转换为相对等效的 RGB 颜色。





```
cmyk( 0%, 25%, 10%, 80% )
cmyka( 20%, 15%, 5%, 50%, 0.5 )
```

HSL(...) 和 HSLA(...) 颜色与其他模型有很大不同。它们是 RGB 颜色方案中点的柱坐标表示。色调 (H) 使用 0-360 的值来指定，对应于从红色开始的色轮上的 360 度。绿色为 120，蓝色为 240。饱和度 (S) 和亮度 (L) 值为 0%-100% 的百分比。Alpha 同样是百分比或小数。

```
hsl( 0, 100%, 50% )
hsl( 120, 75%, 75% )
hsla( 120, 100%, 25%, 0.5 )
```

## 显示 ODS 的文档对象模型

传统 PROC TEMPLATE 样式与 ODS 中 CSS 之间最大的区别在于选择报告区域的方式。传统样式只是将样式元素名称与报告的每个区域关联起来（如 TAGSETS.STYLE_POPUP 技巧中所述）。然而，CSS 要复杂得多（且功能强大）。它仍然使用传统样式中的样式元素名称，但这只是可用于选择区域的众多部分之一。

那么，为什么我需要比样式元素名称更多的信息呢？其他信息片段使您能够以更具体的方式选择报告的部分。我们在交替颜色技巧中已经看到，可以使用 CSS :nth-child 伪类来选择表格中的交替行。您还可以根据标签名称以及 ID（即锚）来选择区域。此外，还有许多元素属性可用于选择特定区域，例如按变量名和值、过程名、输出对象名等。

CSS 通常被视为一种仅用于 HTML 的 Web 技术。在为 HTML 文档添加样式时，很容易打开源文件并查看可用于 CSS 选择器的元素、类和属性。然而，在 ODS 中，所有这些信息都在内存中。那么，如何访问它呢？您可以使用 ODS TRACE DOM 语句。

ODS TRACE DOM 语句与 ODS TRACE ON 语句非常相似。ODS TRACE DOM 语句不是显示输出对象信息，而是打印 ODS 内部文档对象模型 (DOM) 的类 HTML 表示。然后，您可以使用它来查看可用于 CSS 选择器的元素、类、属性等。

显示 ODS DOM 的最简单形式是通过全局语句。

```
ODS TRACE DOM;
```

这将为所有目标启用 DOM 跟踪，并且它们都会打印到日志中。如果您只打开一个或两个目标，这没问题，但很快就会变得混乱。另一种方法是在目标上使用 DOM 选项。

```
ODS HTML DOM;
ODS PDF DOM;
```

不过，这仍然会打印到日志中，因此与其他日志消息混杂在一起时可能难以阅读。为缓解此问题，您可以将 DOM 输出发送到文件。

```
ODS HTML DOM='htmldom.html';
ODS PDF DOM='pdfdom.html';
```

有了这个 DOM 文件后，您可以在所选编辑器中打开它，以检查并确定要用于为报告应用样式的部分。

## 在 CSS 中为打印机目标设置全局字体

为打印机目标编写样式时的一个问题是，您需要确保为使用的每个样式元素指定字体。如果打印机目标找不到字体，它将回退到使用 Courier。在为 HTML 目标编写样式时，这不那么明显，因为 Web 浏览器会从 body 元素向下级联字体属性。然而，CSS 中有一个巧妙的技巧，允许您为文档中的每个区域指定样式属性。此技巧使用了“通用选择器”。

与其他选择器（如类选择器 (.body, .table)、元素名称选择器 (th, td, table)、ID 选择器 (#IDX1, #IDX2) 或属性选择器 ([proc=print], [byvar1=age])）不同，通用选择器不会缩小所选内容的范围，它只是选择一切。这可能看起来不太有用，但它确实在解决打印机目标字体问题时很有用。CSS 中的通用选择器只是一个星号 (*)。为处理打印机字体问题，我们可以在 CSS 文件顶部使用通用选择器指定字体。

```
* {
 font: 11pt arial;
}
```

需要注意的是，并非所有目标都需要使用全局选择器来选择字体，因此应使用媒体类型规则将其范围限定为仅适用于需要的目标（媒体类型在之前的技巧中介绍过）。通常，通用字体规则应按如下方式指定。

```
@media print {
 * {
 font: 11pt arial;
 }
 }
```

## 在 CSS 中使用 ID

ID（在 ODS 中称为锚）是 CSS 中选择区域的一种非常常见的方法。唯一的诀窍是将 ID 放入报告中，以便可以通过 CSS 属性对其进行寻址。将 ID 插入 ODS 输出的方法是在 ODS 语句上使用 ANCHOR= 选项，如下所示。

```
ODS ANCHOR='MyID';
```

这将在下一个输出对象的 ODS DOM 中插入一个 ID。您可以通过使用 ODS TRACE DOM 语句或在 ODS 目标的语句上使用 DOM 选项来查看 ODS DOM。以下是一个使用 ODS HTML 的小示例。它运行两个过程，并在每个过程上放置一个 ID。

```
ODS HTML;
ODS ANCHOR='print';
PROC PRINT DATA=sashelp.class(OBS=3);
RUN;
ODS ANCHOR='report';
PROC REPORT DATA=sashelp.class(OBS=3);
RUN;
ODS HTML CLOSE;
```

现在 ID 已设置在输出对象上，我们可以在 CSS 样式中使用它们来寻址这些部分，并为每个部分应用不同的样式。

```
/* global styles */
.body {
background-color: white;
color: black;
font: 11pt arial;
}
.table, .table td, .table th {
border-spacing: 0;
border-collapse: collapse;
border: 1px solid gray;
}
.table td, .table th {
padding: 5px 8px;
font: 11pt arial;
}
```

```
/* proc print styles */
#print .table th {
background-color: black;
color: white;
}
```

```
/* proc report styles */
#report .table th {
background-color: gray;
color: black;
}
```

现在我们可以按如下方式在 ODS HTML CSSSTYLE= 选项中使用此内容。

```
ODS HTML CSSSTYLE='mystyle.css';
```

...

```
ODS HTML CLOSE;
```

与之前相同的过程和锚代码，但使用此 CSS 信息，我们的输出如图 4.12 所示。请注意，PROC PRINT 和 PROC REPORT 表格有不同颜色的标题，这是使用文档中设置的 ID 实现的。

## 图 4.12：在 CSS 中使用 ID 来限定样式属性

![](img/04d1444625f83101f990f6a952c7f087_91_0.png)

## CSS 中的 BY 组样式

基于 CSS 的样式的另一个不错的功能是，BY 组信息作为属性在 ODS DOM 中公开。事实上，DOM 中有许多与 BY 组相关的属性，包括 byline、byvar（以及 byvar1、byvar2 等）、byval（以及 byval1、byval2 等）和 byiter（以及 byiter1、byiter2 等）。byvar 和 byval 属性在一个字符串中包含所有 BY 变量和 BY 值，而编号版本（byvar1、byvar2、byval1、byval2 等）包含单个值。byiter 属性用于创建不依赖于实际数据值的通用 BY 组引用；我们稍后将介绍这些内容。

由于 BY 组信息作为属性在 ODS DOM 中公开，我们使用 CSS 的属性语法来寻址它们。基本语法如下：

```
[ attribute-name = attribute-value ]
```

让我们从一个简单的示例开始。

```
PROC SORT DATA=sashelp.class OUT=class;
  BY sex;
RUN;

ODS HTML DOM;
```

```
PROC PRINT DATA=class;
BY sex;
RUN;

ODS HTML CLOSE;
```

如果您查看 ODS DOM，会注意到 BY 组属性始终位于输出对象上。在 CSS 中使用属性选择器时，最好同时使用类或元素选择器，因为属性引用开销较大。由于输出对象使用 "oo" 类，我们可以按如下方式寻址我们的两个 BY 组。

```
.oo[byval=m] {
...
}
```

```
.oo[byval=f] {
...
}
```

这将成为我们为每个 BY 组提供不同样式的基础。我们只需要添加选择器的其余部分来寻址表格单元格，并加入一些不同的样式属性。

```
/* global styles */
.body {
background-color: white;
color: black;
font: 11pt arial;
}
.table, .table td, .table th {
border-spacing: 0;
border-collapse: collapse;
border: 1px solid gray;
}
.table td, .table th {
padding: 5px 8px;
font: 11pt arial;
}
```





/* byval=m styles */
.oo[byval=m] .table th {
background-color: black;
color: white;
}

/* byval=f styles */
.oo[byval=f] .table th {
background-color: gray;
color: black;
}

如果使用 CSSSTYLE= 将此 CSS 文件应用于我们的 ODS HTML 语句，将得到以下输出。

图 4.13：为每个 BY 组更改样式属性

![](img/04d1444625f83101f990f6a952c7f087_93_0.png)

这很棒，但它确实将我们的 CSS 规则与数据本身绑定在一起。如果能将 CSS 泛化，使其适用于其他具有两个 BY 值的数据集，那将很好。为此，我们可以使用 byiter 属性。byiter 属性仅针对每个 BY 值递增。这样，您可以使用 1、2、3 等，而不是 'm'、'f' 等。使用 byiter 重写上面的输出对象 CSS 代码如下。

/* first by value styles */
.oo[byiter=1] .table th {
    background-color: black;
    color: white;
}

/* second by value styles */
.oo[byiter=2] .table th {
    background-color: gray;
    color: black;
}

现在，此样式代码可用于任何具有两个 BY 值的数据集。当然，可以通过添加更多 CSS 部分来扩展到更多 BY 值，并通过使用 byiter1、byiter2 等来扩展更多 BY 变量。

# 第 5 章：HTML 技巧

- HTML3 vs HTML4 vs HTML5
  - ODS HTML 3
  - ODS HTML 4
  - ODS HTML 5
- 层叠样式表技巧
  - 生成外部 CSS 文件
  - 指定您自己的 CSS 文件
  - 指定多个 CSS 文件
- 设置文档标题
- 创建文档片段
- 在文档前言中插入任意标记
- 使用外部资源
  - 使用 Web 字体
  - 链接到您自己的自定义 JavaScript
- 更改图表使用的图像格式
- 背景效果
  - 在表格上使用背景图像
  - 使用渐变背景
- 保留空白
- ODS HTML5 技巧
  - 关闭内联 SVG
  - 内联位图图像
  - 内联所有样式属性

自早期以来，ODS 中 HTML 就有几个变体。每个版本都有一些显著差异。我们将在第一个技巧中介绍一些差异，然后介绍一些您可能不知道可以实现的实用技巧。

## HTML3 与 HTML4 与 HTML5

HTML 已以各种形式存在相当长一段时间。ODS 支持的第一个版本是版本 3。在那个年代，微软 Internet Explorer 和 Netscape Navigator 的浏览器大战催生了许多专有功能，每个浏览器供应商都使用这些功能来使其浏览器对用户更具吸引力。ODS 的 HTML 3 实现也包含了一些这些功能。当 HTML 4 推出时，层叠样式表 (CSS) 得到了浏览器更好的支持，许多专有元素和属性开始逐渐淡出。那个时代也带来了浏览器中 JavaScript 实现的一致性。现在 HTML 5 正在成为新标准，所有浏览器都预期能够友好协作并遵循规范。

由于规范和浏览器对各种功能的支持发生了变化，每个 ODS HTML 变体也具有不同的功能。以下是每个 ODS HTML 版本的行为。我犹豫是否将这些分类为“优点”和“缺点”，因为取决于您的观点，它们可能属于任一类别。

## ODS HTML 3

- 所有样式信息均为内联，这允许您将文件的部分内容复制到其他文档中，同时保留样式信息，但也会使文件体积膨胀
- CSS 支持有限
- 与现代网页相比，可能看起来笨拙
- ODS HTML3 处于维护模式，因此新发现的错误不太可能被修复

## ODS HTML 4

- 良好的 CSS 支持
- 迄今为止最经过测试和使用的 ODS HTML 实现。它多年来一直是 SAS 的默认 HTML 输出。
- 过渡性 DTD 可能导致 Microsoft Internet Explorer 中出现呈现不一致

## ODS HTML 5

- 出色的 CSS 支持
- 浏览器之间更好的一致性
- HTML 输出中最新且测试最少的（至少在撰写时是这样）
- 仅使用规范中的元素和属性；没有专有浏览器功能
- 默认使用内联 SVG 进行图形显示，以便整个报告在一个文件中
- 可以以内联样式模式运行，以模仿 HTML3 将 HTML 部分复制并粘贴到另一文档中的功能

根据您的目标，您可能会倾向于选择某个版本的 ODS HTML 而不是另一个。但是，随着每个版本的推出，之前的版本往往支持较少，因此在选择时请牢记这一点。通常，不鼓励使用 HTML3，因为它长期处于维护模式。HTML5 在功能上与 HTML4 非常相似，但清理了多年来积累的许多混乱细节。

## 层叠样式表技巧

有多种方法可以将层叠样式表 (CSS) 与 ODS HTML 一起使用。ODS HTML 将 CSS 用作输入格式，但也将其用作供 Web 浏览器解释的输出格式。以下技巧演示了这两种用途，以及如何同时使用它们来增强您的报告。

## 生成外部 CSS 文件

默认情况下，当您使用 HTML4 或 HTML5 时，层叠样式表 (CSS) 信息会嵌入在 HTML 文件顶部。如果您希望所有信息都在一个文件中以便通过电子邮件发送或出于其他原因，此信息很有帮助；但如果您希望保持文件大小较小或在报告之间共享样式表，则不太理想。CSS 的创建初衷是将文件中的样式信息与内容分开，因此虽然可以嵌入，但这似乎违背了规范的精神。幸运的是，您可以选择将样式表嵌入 ODS HTML 文件，或生成外部样式表。

控制生成外部样式表的选项是 STYLESHEET=。它接受文件名或 fileref。以下是将 STYLESHEET= 选项与 ODS HTML 一起使用的示例。

```
ODS HTML STYLESHEET='test.css';

PROC PRINT DATA=sashelp.class(OBS=5);
RUN;

ODS HTML CLOSE;
```

无论使用嵌入式样式表还是外部样式表，呈现的输出都会相同，但文件中的标记会不同。以下是带有嵌入式样式表的 HTML 文件片段。

```
<style type="text/css">
<!--
.aftercaption
{
background-color: #FAFBFE;
border-spacing: 0px;
color: #112277;
font-family: Arial, 'Albany AMT', Helvetica, Helv;
font-size: x-small;
font-style: normal;
font-weight: bold;
padding-top: 4pt;
}
.batch
{
background-color: #FAFBFE;
border: 1px solid #C1C1C1;
border-collapse: separate;
border-spacing: 1px;
color: #000000;
font-family: 'SAS Monospace', 'Courier New', Courier, monospace;
font-size: x-small;
font-style: normal;
font-weight: normal;
padding: 7px;
}
.beforecaption
{
background-color: #FAFBFE;
border-spacing: 0px;
color: #112277;
font-family: Arial, 'Albany AMT', Helvetica, Helv;
font-size: x-small;
font-style: normal;
font-weight: bold;
}
...
</style>
```

这是使用外部样式表的 HTML 片段。

```
<link rel="stylesheet" type="text/css" href="test.css">
```

## 指定您自己的 CSS 文件

在前一个技巧中，我们向您展示了如何从 ODS 生成 CSS 文件。但是，该 CSS 文件不包含与嵌入式 CSS 文件不同的信息。不过，还有另一个选项：指向 ODS 未生成的外部样式表。编写自定义 CSS 文件的好处是，您可以使用 ODS 不支持的 CSS 功能，例如供应商特定属性、影响交互行为的伪类，或尚未进入您 SAS 版本的功能。

要链接到您自己的 CSS 文件，您仍然使用 STYLESHEET= 选项，如同前一个技巧中一样。但是，在这种情况下，您需要指定 URL= 子选项。您不需要指定要生成的文件名，因为您只是想使用现有的 CSS 文件。





ODS HTML STYLESHEET=(URL='mystyle.css');

PROC PRINT DATA=sashelp.class(OBS=5);
RUN;

ODS HTML CLOSE;

运行此代码后，您将在 HTML 中得到一个指向您自己的 CSS 文件的链接，而不是 ODS 生成的 CSS。

以下是我们将在示例中使用的一个简单 CSS 文件。

```
.body {
    font-family: arial;
    color: white;
}

.table {
    border-spacing: 0;
    border-collapse: collapse;
}

.table th, .table td {
    border: 1px solid #404040;
    padding: 4px 8px;
}

.table th {
    background-color: black;
    font-weight: bold;
}

.table td {
    background-color: #909090;
}
```

在 STYLESHEET=(URL='...') 子选项中使用此文件，可得到图 5.1 中的输出。

## 图 5.1: 使用自定义 CSS 文件的 ODS HTML 输出

| 观测数 | 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|---|
| 1 | Alfred | M | 14 | 69.0 | 112.5 |
| 2 | Alice | F | 13 | 56.5 | 84.0 |
| 3 | Barbara | F | 13 | 65.3 | 98.0 |
| 4 | Carol | F | 14 | 62.8 | 102.5 |
| 5 | Henry | M | 14 | 63.5 | 102.5 |

通常，当您引用自己的样式表时，它们会位于通过 Web 服务器加载的另一个位置。您在 URL= 中指定的位置可以是 Web 浏览器能识别的任何格式。最常见的格式如下示例所示的 HTTP URL。

```
ODS HTML STYLESHEET=(
URL='http://myserver.com/styles/mystyle.css');
```

## 指定多个 CSS 文件

在之前的技巧中，您学习了如何链接到外部 CSS 文件。在使用 HTML 时，链接到多个 CSS 文件是非常常见的。虽然可以在 CSS 本身中使用导入语句来实现这一点，但 ODS HTML 为您提供了在 HTML 标记本身中生成多个 link 元素的选项。

指定多个 CSS 文件的工作方式与指定单个 CSS 文件类似，唯一的区别是包含外部样式表引用的字符串是一个由空格分隔的文件名（甚至是 URL）列表。以下是一个简单示例。

```
ODS HTML STYLESHEET=(URL='reset.css company.css
mystyle.css');
```

如前所述，您也可以使用指向 Web 服务器上位置的 URL。

```
ODS HTML STYLESHEET=(
URL=http://myserver.com/styles/reset.css
http://myserver.com/styles/company.css
http://myserver.com/styles/mystyle.css');
```

顺便说一句，除了外部样式表之外，使用 ODS 生成的样式表也没有任何理由不行。以下示例生成了一个 ODS 样式表，并将其与其他 CSS 文件一起链接。

```
ODS HTML STYLESHEET='odsstyle.css'(
    URL=http://myserver.com/styles/reset.css
    http://myserver.com/styles/company.css
    http://myserver.com/styles/mystyle.css
    odsstyle.css');
```

## 设置文档标题

默认情况下，ODS HTML 输出将文档标题设置为“SAS Output”。此标题通常显示在 Web 浏览器标题栏或文档标签页中，并被搜索引擎用于确定与搜索查询的相关性。因此，将标题设置为更有用的内容是个好主意。

更改文档标题有两种形式，具体取决于是否使用框架。如果不使用框架文件（即仅使用正文文件），则会在 FILE 选项上使用 TITLE= 子选项。这大致如下所示。

```
ODS HTML FILE='out.html'(TITLE='2013 Financial Report');
PROC PRINT DATA=sashelp.class(OBS=5);
RUN;
ODS HTML CLOSE;
```

图 5.2 显示了带有指定标题的浏览器截图。请注意，文档标题显示在浏览器顶部的标签页中。

## 图 5.2: 设置显式文档标题

![](img/04d1444625f83101f990f6a952c7f087_102_0.png)

如果您使用框架文件，则标题需要放在该文件上，而不是正文文件上，以便 Web 浏览器能正确显示它。

```
ODS HTML FRAME='out.html'(TITLE='2013 Financial Report')
BODY='body.html' CONTENTS='contents.html';

PROC PRINT DATA=sashelp.class(OBS=5);

RUN;

ODS HTML CLOSE;
```

图 5.3 是使用框架文件的输出截图。

## 图 5.3: 使用框架时设置显式文档标题

![](img/04d1444625f83101f990f6a952c7f087_102_1.png)

## 创建文档片段

有时，您可能希望将 ODS HTML 报表中的表格嵌入到另一个 HTML 文档中。虽然您可以按常规方式生成文件，然后在源代码中查找表格，再复制粘贴，但有一种更简单的方法。FILE=（或 BODY=）选项包含 NO_TOP_MATTER= 和 NO_BOTTOM_MATTER=（或 NOTOP= / NOBOT=）子选项，分别用于抑制文档前言和结尾。这样，您将得到一个可以包含在已具有前言和结尾标记的另一个文档中的文件。

通常 NOTOP 和 NOBOT 会一起使用，如下所示。

```
ODS HTML FILE='out.html'(NOTOP NOBOT);

PROC PRINT DATA=sashelp.class(OBS=5);
RUN;

ODS HTML CLOSE;
```

与创建完整的 HTML 文档不同，这会生成如下所示的文档片段，您可以将其粘贴到另一个 HTML 文档中。

```
<div class="branch">
<a name="IDX"></a>
<table class="systitleandfootercontainer" width="100%"
     cellspacing="1" cellpadding="1" rules="none"
     frame="void" summary="Page Layout">
<tr>
<td class="c systemtitle">The SAS System</td>
</tr>
</table><br>
</div>
<div align="center">
<table class="table" cellspacing="0" cellpadding="5"
     rules="all" frame="box"
     summary="Procedure Print: Data Set SASHELP.CLASS">
...
</table>
</div>
</div>
<br>
</div>
```

## 在文档前言中插入任意标记

HTML 中的 head 容器可以包含各种元素，例如 title、base、link、style、script 和 meta。其中许多元素可以通过其他 ODS HTML 选项访问，但您可能希望无需经过 ODS HTML 选项，直接将大段标记插入到文档中。这可以通过 ODS HTML 语句上的 HEADTEXT= 选项来完成。

此选项的用法非常简单。

```
ODS HTML HEADTEXT='Text to insert into the head';
```

使用 HEADTEXT= 的一个示例是添加仅与 HTML 目标相关的额外样式信息。它可能包括控制交互行为的 CSS 更改，或者对报表某些视觉方面的全局更改。

一种常见的做法是根据光标是否悬停在链接上来更改超链接的行为。这不是任何 ODS 功能直接提供的功能，但我们可以使用 HEADTEXT= 添加该行为。

以下是我们需要进行更改的 CSS 代码。

```
<style>
a:link { text-decoration: none}
a:visited { text-decoration: none}
a:active { text-decoration: underline }
a:hover { text-decoration: underline; color: red}
</style>
```

我们可以在 HEADTEXT= 选项中指定此代码，以将其嵌入到 HTML 文档的 head 区域中。

```
ODS HTML HEADTEXT='
<style>
a:link { text-decoration: none}
a:visited { text-decoration: none}
a:active { text-decoration: underline }
a:hover { text-decoration: underline;
color: red}
</style>';
PROC REPORT DATA=sashelp.class(OBS=5);
COLUMN name age height weight;
DEFINE name / STYLE={URL='http://www.sas.com'};
RUN;
ODS HTML CLOSE;
```

图 5.4 显示了文档的外观。请注意，光标悬停的链接是红色并带有下划线，而其他链接则没有这些样式。

## 图 5.4: 向 ODS HTML 文件顶部添加任意标记

![](img/04d1444625f83101f990f6a952c7f087_105_0.png)

## 使用外部资源

HTML 有许多第三方资源可用，例如 Web 字体和 JavaScript。这些是增强 ODS 报表的绝佳资源。在以下部分中，我们将向您展示如何在报表中使用它们。

## 使用 Web 字体

HTML 报表中棘手的一点是，需要确保客户端计算机拥有样式设计师计算机上的所有字体。字体不会嵌入 HTML 中，因此如果查看报表的人没有安装引用的字体，那么报表的外观将与设计师看到的不同。解决此问题的一种方法是


是使用第三方Web字体。网上有许多地方提供字体，现代Web浏览器可以直接使用它们，而无需在您的机器上安装它们。

这些Web字体最常见的存储库之一是Google Fonts（http://www.google.com/fonts/）。Google拥有数百种开源字体，您可以在HTML中引用它们。您可以使用关于引用多个样式表的技巧，在报告中利用Web字体。只需访问上述网址的Google Fonts，浏览并找到您喜欢的字体，然后单击“Quick-use”按钮以显示您需要包含字体的CSS链接。

在我们的示例中，我们将使用Roboto字体。Google告诉我们，报告的链接代码需要如下所示：

```
<link rel='stylesheet' type='text/css'
 href='http://fonts.googleapis.com/css?family=Roboto'>
```

我们可以通过在STYLESHEET=(URL='...')选项中指定上述href=属性值，在报告中获得这样的链接元素，如下所示。

```
ODS HTML STYLESHEET='odsstyle.css'(
 URL=http://fonts.googleapis.com/css?family=Roboto
 odsstyle.css');
```

虽然此代码将Web字体链接到我们的页面，但我们需要更新样式以使用这些字体。由于ODS HTML默认使用styles.HTMLBlue样式，我们必须更改该样式以使用Roboto字体。

```
PROC TEMPLATE;
DEFINE STYLE MyStyle;
 PARENT = styles.htmlblue;
 CLASS fonts / 
 'docFont' = ('Roboto', 2)
 'headingFont' = ('Roboto', 2, bold)
 ;
END;
RUN;
```

我们现在必须在ODS HTML语句中使用这个新样式。

```
ODS HTML STYLE=MyStyle STYLESHEET='odsstyle.css'(
URL="http://fonts.googleapis.com/css?family=Roboto
odsstyle.css
PROC PRINT DATA=sashelp.class;
RUN;
ODS HTML CLOSE;
```

## 图 5.5：使用Web字体的ODS HTML输出

![](img/04d1444625f83101f990f6a952c7f087_107_0.png)

使用此技术，我们不必担心客户端机器上安装了哪些字体。它们将直接从Google（或您使用的任何Web字体供应商）下载并使用。

## 链接到您自己的自定义JavaScript

ODS生成的JavaScript文件仅用于与目录配合，以展开和折叠条目树。您可能有一些自己的JavaScript代码，希望将其包含在报告中以增强其功能。我们将使用ODS HTML语句上的HEADTEXT=选项来包含我们的自定义JavaScript，就像在前一个技巧中包含样式信息一样。

我们将使用以下代码来包含JavaScript文件。

```
ODS HTML HEADTEXT="<script type="text/javascript"
href="myscript.js"></script>";
```

当然，您可以在href属性中使用完整URL。您还可以在字符串中指定多个script元素，以包含JavaScript框架、插件等。

在HTML中使用JavaScript的方法数不胜数。我们显然无法在此全部介绍，但这里有一个示例，介绍了名为tablecloth的jQuery插件（http://tableclothjs.com/）。该插件为您的表格提供各种样式更新，并使列可排序。由于HEADTEXT=选项允许的字符数有限，我们不得不使用一些技巧来加载所有JavaScript文件。

我们的HEADTEXT=选项将如下所示：

```
ODS HTML HEADTEXT='
<link href="http://server.com/jquery/assets/css/
tablecloth.css" rel="stylesheet">
<script src="http://server.com/jquery/assets/js/
jquery-1.7.2.min.js"></script>
<script src="http://server.com/jquery/tables.js">
</script>';
```

当然，URL中的换行符只是为了使它们适合本书格式。在您的SAS文件中，它们应该是连续的。link元素用于包含tablecloth插件提供的CSS文件。第一个script元素加载jQuery框架。第二个script元素加载我们将要编写的JavaScript文件。如下所示。

```
$(document).ready(function() {
var base = 'http://server.com/jquery/assets/js/';
var needed = 4;
function load() {
needed -= 1;
if ( !needed ) {
$(".table").tablecloth({
theme: 'paper',
striped: true,
sortable: true,
condensed: true
});
}
}
$.getScript(base + 'bootstrap.js', load);
$.getScript(base + 'jquery.metadata.js', load);
$.getScript(base + 'jquery.tablesorter.min.js', load);
$.getScript(base + 'jquery.tablecloth.js', load);
});
```

如果您以前从未见过JavaScript或使用过jQuery，这可能有点令人困惑。第一行仅在HTML文档由浏览器完全加载后调用内部函数。内部函数加载四个JavaScript文件（使用$.getScript）。这四个JavaScript文件包含tablecloth插件代码。由于$.getScript异步运行，我们使用另一个函数（load）作为$.getScript的回调函数，以跟踪已加载的JavaScript文件数量。一旦所有四个文件都加载完毕，我们就会在所有带有class="table"（即.table）的元素上触发tablecloth插件。

当您使用PROC PRINT运行上述ODS HTML命令时，输出将如图5.6所示。

## 图 5.6：为您的ODS HTML添加JavaScript效果

![](img/04d1444625f83101f990f6a952c7f087_109_0.png)

请注意，外观与SAS默认样式有些许不同。表格行是交替颜色，列标题可单击，以便对列进行排序。

## 更改图表使用的图像格式

默认情况下，HTML3和HTML4对图表使用名为PNG的位图图形格式。另一方面，HTML5支持内联SVG，并将其用作默认格式。根据您的需求，您可能希望将默认格式更改为其他格式。更改图表格式实际上有两种方法，具体取决于您使用的是传统图表还是较新的基于模板的统计图形。

对于传统图表，您将使用GOPTIONS语句更改图形设备。HTML中常用的设备包括GIF、JPEG、PNG、SVG、JAVA或ACTIVEX。要将图形设备设置为GIF，请使用以下内容。

```
GOPTIONS DEVICE=GIF;
```

统计图形使用不同的语句来更改图像格式：ODS GRAPHICS语句。它们支持一组不同的格式，因此您应该查看SAS文档以确定所需格式是否可用。使用ODS GRAPHICS语句设置图像格式如下。

```
ODS GRAPHICS ON / IMAGEFMT=GIF;
```

以下示例将传统图表和统计图表都更改为GIF图像格式。

```
ODS GRAPHICS ON / IMAGEFMT=GIF;
GOPTIONS DEVICE=GIF;
```

```
ODS HTML3 FILE='html3.html';
ODS HTML FILE='html.html';
ODS HTML5 FILE='html5.html';
```

```
PROC GCHART DATA=sashelp.class;
WHERE NAME IN("Alice" "Carol" "Jane" "John" "Mary");
VBAR NAME / SUMVAR=height WIDTH=10;
RUN;
QUIT;
```

```
ODS SELECT FitPlot;
PROC REG DATA=sashelp.Class;
MODEL weight=height;
QUIT;
```

```
ODS _ALL_CLOSE;
```

由于大多数图形格式在浏览器中看起来都一样，显示可视输出在这里帮助不大。但是，如果您查看文件中的标记，您会看到这些元素引用的是GIF格式的图像，而不是默认格式。

## 背景效果

HTML中的背景可以由颜色、图像甚至渐变组成。在表格的各个层（例如，表格、行、单元格）中组合这些组件，可以产生一些非常有趣的效果。我们将在以下部分展示其中一些技术。

## 在表格上使用背景图像

我们都见过在HTML文档的body上，甚至可能是表格单元格上使用背景图像。但您知道吗，也可以在表格上使用背景图像？这可以创造一些非常有趣的效果，尤其是当与单元格上的RGBA颜色结合使用时。

在表格上放置背景图像的最简单方法是在ODS HTML使用的样式中设置一个。此代码如下所示。

```
PROC TEMPLATE;
 DEFINE STYLE MyStyle;
  PARENT = styles.htmlblue;
  CLASS Table /
   BACKGROUNDIMAGE = 'bgimage.jpg'
  ;
 END;
RUN;
```

虽然这有效且相当直接，但并不总是最有用的，因为它会将背景图像添加到报告中的每个表格。可以这样使用此效果，但当背景图像与表格中的数据相关时，它才真正有用。基本报告过程可以对单个表格应用样式覆盖。每个过程的方法略有不同。以下是每个过程的基本语法。

```
PROC PRINT STYLE(table)={BACKGROUNDIMAGE='bgimage.jpg'};
RUN;
```

```
PROC REPORT STYLE(table)={BACKGROUNDIMAGE='bgimage.jpg'};
RUN;
```

```
PROC TABULATE;
 TABLE ... / STYLE={BACKGROUNDIMAGE='bgimage.jpg'};
RUN;
```




SAS 提供的大多数样式模板都在单元格中使用颜色。因此，如果您使用其中任何一个模板，就必须删除单元格颜色，或使用 RGBA 颜色将其更改为半透明；否则，您将无法看到表格上的背景图像，因为它会被覆盖。

```
PROC TEMPLATE;
DEFINE STYLE MyStyle;
PARENT = styles.htmlblue;
CLASS Data /
BACKGROUNDCOLOR = RGBAFFFFFF80
;
END;
RUN;
```

下面是一个展示效果的实际示例。

```
ODS HTML STYLE=MyStyle;
PROC PRINT DATA=sashelp.class(OBS=12)
STYLE(table)={BACKGROUNDIMAGE="bgimage.jpg"};
RUN;
ODS HTML CLOSE;
```

图 5.7 显示了输出结果。

### 图 5.7：表格上的背景图像

| 观测数 | 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|---|
| 1 | Alfred | M | 14 | 69.0 | 112.5 |
| 2 | Alice | F | 13 | 56.5 | 84.0 |
| 3 | Barbara | F | 13 | 65.3 | 98.0 |
| 4 | Carol | F | 14 | 62.8 | 102.5 |
| 5 | Henry | M | 14 | 63.5 | 102.5 |
| 6 | James | M | 12 | 57.3 | 83.0 |
| 7 | Jane | F | 12 | 59.8 | 84.5 |
| 8 | Janet | F | 15 | 62.5 | 112.5 |
| 9 | Jeffrey | M | 13 | 62.5 | 84.0 |
| 10 | John | M | 12 | 59.0 | 99.5 |
| 11 | Joyce | F | 11 | 51.3 | 50.5 |
| 12 | Judy | F | 14 | 64.3 | 90.0 |

## 使用渐变背景

在撰写本文时，渐变仍然有些不稳定，因为它们尚未达到 W3C 的推荐状态。因此，大多数浏览器尚不支持 W3C 文档化的渐变属性值。此外，由于 ODS HTML5 避免使用特定于浏览器的代码，目前只有 ODS HTML4 支持渐变背景。

渐变在 BACKGROUNDIMAGE 样式属性中指定。渐变主要有两种类型：线性渐变和径向渐变。径向渐变更复杂且较少使用，因此本技巧不予介绍。线性渐变的语法如下：

```
linear-gradient([ angle,] color-stop[, color-stop]+ )
```

角度是一个数值，例如 45deg、60deg 等，或者是 left/right 和 top/bottom 关键字的组合，用于指示渐变的起点。颜色停止是颜色与可选尺寸（通常是百分比）的配对，用于指示该颜色在渐变中的位置。

下面是一个示例，将渐变背景应用于报告中所有 Header 和 RowHeader 区域。

```
PROC TEMPLATE;
DEFINE STYLE MyStyle;
PARENT = styles.htmlblue;
CLASS Header, RowHeader /
BACKGROUNDIMAGE =
'linear-gradient(top, gray, white 40%)'
;
END;
RUN;

ODS HTML STYLE=MyStyle;

PROC PRINT DATA=sashelp.class(OBS=5);
RUN;

ODS HTML CLOSE;
```

图 5.8 显示了上述代码的输出结果。

### 图 5.8：使用渐变背景

![](img/04d1444625f83101f990f6a952c7f087_114_0.png)

## 保留空白字符

有时您可能希望保留数据单元格中的空白字符。通常，网络浏览器会将所有空白字符折叠为单个字符。但是，有一个属性允许您指示希望以不同方式处理空白字符。它就是名副其实的 WHITESPACE 样式属性。

WHITESPACE 的两个最常见值是 NOWRAP 和 PRE。NOWRAP 仍然会折叠空白字符，但不会将内容换行。PRE 不会折叠空白字符，并且仅在数据中原本存在的位置插入换行符。

下面是使用 NOWRAP 的示例。假设您有一个数据集，其中某些列您不希望出现换行。可以使用 WHITESPACE=NOWRAP 来防止这种情况。

下面是使用 PROC PRINT 的示例。

```
DATA addresses;
INPUT name $24. ip $16. location $8. os $12. comment $60.;
DATALINES;
braeburn.sas.com      10.10.123.1   R1123   Windows   Dual
2GHz, 8GB RAM, 2TB Hard Drive
pinklady.sas.com      10.10.123.2   CB113   Linux     Dual
2GHz, 16GB RAM, 1TB Hard Drive
red.sas.com           10.10.123.34  S2222   Linux     Dual
2.2GHz, 16GB RAM, 1TB Hard Drive
golden.sas.com        10.10.123.46  T2037   Linux     Dual
2GHz, 8GB RAM, 2TB Hard Drive
grannysmith.sas.com   10.10.123.67  V101    OSX
2.3GHz, 16GB RAM, 1TB Hard Drive
;
RUN;

ODS HTML;

PROC PRINT DATA=addresses;
   VAR name ip location os comment /
   STYLE={WHITESPACE=NOWRAP};

RUN;

ODS HTML CLOSE;
```

图 5.9 显示了输出结果。

### 图 5.9：控制空白字符行为

![](img/04d1444625f83101f990f6a952c7f087_116_0.png)

如果您没有使用 NOWRAP 并且窗口大小被调小，您将看到如图 5.10 所示的情况。

图 5.10：具有默认空白字符行为的 ODS HTML 输出

![](img/04d1444625f83101f990f6a952c7f087_116_1.png)

## ODS HTML5 技术

ODS HTML5 添加了以前 ODS HTML 变体所没有的一些功能。以下部分将介绍其中一些功能。

### 关闭内联 SVG

默认情况下，HTML5 对图表使用内联 SVG。这意味着 SVG 内容实际上是写在 HTML 文件本身中的。如果您希望将 HTML 文件作为电子邮件附件发送，并且不想同时附加一堆图表文件，这很不错；它是自包含的。但是，您可能不希望图表出现在 HTML 文件中。HTML5 目标有几个选项用于处理 SVG 文件。此设置在 OPTIONS 参数的 SVG_MODE 子选项中指定。

SVG_MODE 选项可以设置为 LINK、IMG、EMBED、OBJECT 或 INLINE。LINK 意味着创建指向图像的超链接，但不显示图像本身。IMG、EMBED 和 OBJECT 分别表示应使用 ``、`<embed>` 或 `<object>` 元素。最后，INLINE 意味着内联图像（这是默认设置）。

要更改 SVG 以使用 `` 元素，请执行以下操作。

```
ODS HTML5 OPTIONS(SVG_MODE='IMG');
```

其他选项值的工作方式相同。应注意，浏览器对每种元素类型的支持程度各不相同，您应检查所支持的浏览器是否与所使用的元素兼容。

由于内联显示图像或使用其他元素看起来是一样的，这里不显示输出结果。

### 内联位图图像

虽然 SVG 图像在 HTML5 中是内联的，但位图图像不是。如果您在电子邮件中发送 HTML 文件，其中一些图像是内联的而另一些不是，处理起来会很麻烦。虽然这并不广为人知，但可以使用数据 URL 在 HTML 中内联位图图像。ODS HTML5 使内联位图变得容易。这再次通过 OPTIONS 设置来完成：BITMAP_MODE。

BITMAP_MODE 采用与 SVG_MODE 相同的值（如前一个技巧中讨论的）。它们是 LINK、IMG、EMBED、OBJECT 和 INLINE。默认情况下使用 IMG。要启用内联位图，请使用以下命令。

```
ODS HTML5 OPTIONS(BITMAP_MODE='INLINE');
```

在 HTML5 中使用此命令时，它会对位图图像进行 base-64 编码并将其转换为数据 URL。由于 base-64 编码，此转换会导致图像中的数据大小增加；一些浏览器限制数据 URL 的大小，因此您需要确保图像足够小，以便浏览器可以处理。

与前一个技巧一样，默认 BITMAP_MODE 设置的输出与 INLINE 设置的输出看起来一样，因此这里不显示输出结果。

### 内联所有样式属性

与 HTML4 类似，HTML5 对大部分样式使用 CSS。这将样式信息与实际报告内容分开。另一方面，HTML3 使用内联样式完成所有样式设置。如果您想将 HTML 文件的部分内容复制并粘贴到另一文档中并保留样式，您可能希望采用 HTML3 的行为。但是，由于 HTML3 极其陈旧且支持有限，通常不建议依赖它。但是，有一个技巧可以让 HTML5 以类似的方式运行。

虽然 HTML5 确实使用基于 CSS 的样式，但与 HTML4 不同，如果您在 HTML5 中更改样式，它会切换到内联样式模式，以尝试尽可能好地处理样式更改。文档的整体主体仍将使用 CSS 完成，但报告内容将使用内联样式。具体操作如下。

```
/* Open HTML5 */
ODS HTML5 STYLE=Default;

/* Change the style to the one we really want */
ODS HTML5 STYLE=HTMLBlue;

PROC PRINT DATA=sashelp.class(OBS=5);

RUN;

ODS HTML5 CLOSE;
```

您会注意到，上面的代码中调用了两次 ODS HTML5。第一次启动 ODS HTML5 并写入样式表。第二次更改样式并强制 HTML5 进入内联样式模式。在第一次中指定不同样式的唯一原因是为了展示下面的屏幕截图中表格、标题等的样式确实发生了变化。在实际应用中，您可以直接省略第一个 STYLE=。

图 5.11 显示了上述代码的输出结果。请注意，文档主体是深灰色（来自 Default）。标题和表格使用 HTMLBlue 方案。如果您查看 HTML 标记本身，会看到表格和标题上到处都是内联样式。

### 图 5.11：使用所有内联样式的 ODS HTML5 输出





The SAS System

| 观察数 | 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|---|
| 1 | Alfred | M | 14 | 69.0 | 112.5 |
| 2 | Alice | F | 13 | 56.5 | 84.0 |
| 3 | Barbara | F | 13 | 65.3 | 98.0 |
| 4 | Carol | F | 14 | 62.8 | 102.5 |
| 5 | Henry | M | 14 | 63.5 | 102.5 |

# 第 6 章：打印技巧

- 无布局的多列输出
- 分页和页面方向
  - 更改页面方向
  - 控制分页
- ODS PDF 中的样式
  - 使用基于 CSS 的样式
  - 安装自定义字体
  - 添加背景图像和水印效果
- 创建表格位图
- 向 PDF 文档添加元数据
- 创建安全的 PDF 文档
- 指定初始 PDF 页面视图

打印目标实际上是一组可以输出 PDF、Postscript 或 PCL 的目标。大多数人可能最常使用 PDF 目标，但此处讨论的技巧适用于大多数输出类型，除非另有说明。

## 无布局的多列输出

如果您只希望打印输出中包含多个列，则无需使用 ODS 的布局功能；简单的 COLUMNS= 选项可能就是您所需的全部。使用 COLUMNS= 的基本语法如下。

```
ODS PDF COLUMNS = integer;
```

如您所见，这非常简单。以下是一个小型测试用例。

```
ODS PDF COLUMNS=3;
PROC PRINT DATA=sashelp.cars NOOBS;
    VAR make model;
RUN;
ODS PDF CLOSE;
```

图 6.1 显示了上述代码的输出。

### 图 6.1：使用 COLUMNS= 的多列输出

The SAS System

| 制造商 | 型号 | 制造商 | 型号 | 制造商 | 型号 |
|---|---|---|---|---|---|
| Acura | MDX | BMW | 530i 4dr | Chevrolet | Malibu LS 4dr |
| Acura | RSX Type S 2dr | BMW | 545i 4dr | Chevrolet | Monte Carlo LS 2dr |
| Acura | TSX 4dr | BMW | 745i 4dr | Chevrolet | Impala LS 4dr |
| Acura | TL 4dr | BMW | 745Li 4dr | Chevrolet | Impala SS 4dr |
| Acura | 3.5 RL 4dr | BMW | M3 coupe 2dr | Chevrolet | Malibu LT 4dr |
| Acura | 3.5 RL w/Navigation 4dr | BMW | M3 convertible 2dr | Chevrolet | Monte Carlo SS 2dr |
| Acura | NSX coupe 2dr manual S | BMW | 24 convertible 2.5i 2dr | Chevrolet | Astro |
| Audi | A4 1.8T 4dr | BMW | 24 convertible 3.0i 2dr | Chevrolet | Venture LS |
| Audi | A4 1.8T convertible 2dr | BMW | 325i Sport | Chevrolet | Corvette 2dr |

您可以拥有的列数没有技术限制，但必须将其保持在足够低的数量，以便表格适合可用空间，页面上的列将被等分。

## 分页和页面方向

ODS PDF 对分页和页面方向提供了大量控制。分页通常由过程控制，但 ODS PDF 允许您覆盖过程行为。此外，ODS PDF 允许您按页面控制页面方向。以下各节将介绍这些技术。

## 更改页面方向

控制页面方向已有段时间了。但是，在 SAS 9.3 中，您可以在每个过程后更改方向。更改方向的选项可在系统 OPTIONS 语句上使用，而不是 ODS PDF 语句。语法为：

```
OPTIONS ORIENTATION = PORTRAIT | LANDSCAPE ;
```

在过程之间更改方向只是将过程代码与 OPTIONS ORIENTATION= 选项交错使用的问题。以下是一个简单示例。

```
OPTIONS ORIENTATION=PORTRAIT;
```

```
ODS PDF;
```

```
PROC PRINT DATA=sashelp.class;
```

```
RUN;
OPTIONS ORIENTATION=LANDSCAPE;
ODS SELECT variables;
PROC CONTENTS DATA=sashelp.class;
RUN;
OPTIONS ORIENTATION=PORTRAIT;
PROC MEANS DATA=sashelp.class;
VAR AGE HEIGHT WEIGHT;
RUN;
ODS PDF CLOSE;
```

图 6.2 显示了上述代码的输出。已向下滚动，以便您可以在窗口中看到所有三页的部分内容。

### 图 6.2：在文件中更改页面方向

| 观察数 | 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|---|
| 14 | Mary | F | 15 | 66.3 | 112.0 |
| 15 | Philip | M | 16 | 72.0 | 150.0 |
| 16 | Robert | M | 12 | 64.8 | 128.0 |
| 17 | Ronald | M | 15 | 67.0 | 133.0 |
| 18 | Thomas | M | 11 | 57.5 | 85.0 |
| 19 | William | M | 15 | 66.5 | 112.0 |

SAS 系统 CONTENTS 过程

| # | 变量 | 类型 | 长度 |
|---|---|---|---|
| 3 | Age | Num | 8 |
| 4 | Height | Num | 8 |
| 1 | Name | Char | 8 |
| 2 | Sex | Char | 1 |
| 5 | Weight | Num | 8 |

SAS 系统 MEANS 过程

| 变量 | 观察数 | 均值 | 标准差 | 最小值 | 最大值 |
|---|---|---|---|---|---|
| Age | 19 | 13.3157895 | 1.4506722 | 11.0000000 | 16.0000000 |
| Height | 19 | 62.3368421 | 5.1270752 | 51.5000000 | 72.0000000 |
| Weight | 19 | 100.0263158 | 22.7730335 | 50.5000000 | 150.0000000 |

## 控制分页

默认情况下，过程控制分页。通常每个过程前都有一个分页，但过程也可能在各种情况下插入分页。根据您获得的分页数量，由于过程后的额外空白区域，您的输出可能会包含许多不需要的页面。您也可能希望插入自己的分页，而不是由过程选择的分页。如果要消除一些额外的空白区域或手动插入分页，可以使用 STARTPAGE= 选项。

STARTPAGE= 选项接受三个值：YES、NO 和 NOW。YES 是默认值，允许分页在其自然位置发生。NO 表示您不希望任何由过程指示的分页。NOW 是您用于调用手动分页的值。

由于您已经知道 STARTPAGE=YES 的样子（它是默认值），我们将查看使用 STARTPAGE=NO 的一些输出。

```
ODS PDF STARTPAGE=NO;
```

```
PROC PRINT DATA=sashelp.class(OBS=2);
RUN;
```

```
PROC PRINT DATA=sashelp.cars(OBS=2);
VAR make model type msrp invoice;
RUN;
```

```
PROC PRINT DATA=sashelp.shoes(OBS=2);
RUN;
```

```
ODS PDF CLOSE;
```

图 6.3 显示了输出。

### 图 6.3：使用 STARTPAGE=NO 抑制分页

![](img/04d1444625f83101f990f6a952c7f087_125_0.png)

让我们生成相同的报告，但使用 STARTPAGE=NOW 添加手动分页。

```
ODS PDF STARTPAGE=NO;
```

```
PROC PRINT DATA=sashelp.class(OBS=2);
RUN;
```

```
PROC PRINT DATA=sashelp.cars(OBS=2);
VAR make model type msrp invoice;
RUN;
```

```
ODS PDF STARTPAGE=NOW;
```

```
PROC PRINT DATA=sashelp.shoes(OBS=2);
RUN;
```

```
ODS PDF CLOSE;
```

图 6.4 显示了此代码的输出。

### 图 6.4：使用 STARTPAGE=NOW 的手动分页

The SAS System

| 观察数 | 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|---|
| 1 | Alfred | M | 14 | 69.0 | 112.5 |
| 2 | Alice | F | 13 | 56.5 | 84.0 |

| 观察数 | 型号 | 类型 | 建议零售价 | 发票价 |
|---|---|---|---|---|
| 1 | Acura MDX | SUV | $36,645 | $33,337 |
| 2 | Acura RDX Type S 2-dr | Sedan | $23,020 | $21,761 |

The SAS System

| 观察数 | 区域 | 产品 | 子公司 | 商店数 | 销售额 | 库存 | 退货 |
|---|---|---|---|---|---|---|---|
| 1 | Africa | Boot | Addis Ababa | 12 | $20,761 | $101,821 | $790 |
| 2 | Africa | Men's Casual | Addis Ababa | 4 | $67,242 | $118,626 | $2,284 |

请注意，在表格之间抑制分页时，您也会抑制可能出现在那里的标题和页脚，因为正是分页本身导致了这些内容的出现。

## ODS PDF 中的样式

每个 ODS 目标都有其自身可用于样式的技术。本节介绍一些 ODS PDF 特定的技术。

## 使用基于 CSS 的样式

包含此技巧是因为大多数人假设 CSSSTYLE= 选项仅适用于 HTML，因为 CSS 通常被视为“Web 技术”。但是，在 ODS 中，CSS 只是样式属性的另一种语法。CSS 选择器语法可能是为 HTML 和 XML 编写的，但在 ODS 中可以找到对应内容（请参阅“样式技巧”中的“显示 ODS 的文档对象模型”）。

使用 ODS DOM，我们可以创建应用于 PDF 区域的 CSS 选择器，就像在 HTML 中一样。ODS PDF DOM 中的大多数元素和结构与 ODS HTML DOM 相同，因此这更加容易。以下是“创建简单 CSS 样式”技巧中使用的相同 CSS 代码。

```
.body {
font: 11pt arial;
background-color: white;
color: black;
}
```

```
.systemtitle, .systemfooter {
font: bold 13pt arial;
color: #0000bd;
}
```

```
.table, .data, .header, .rowheader, .footer, .rowfooter {
border-spacing: 0;
border-collapse: collapse;
border: 1px solid #5e5e5e;
font: 11pt arial;
color: black;
padding: 7px;
}
```

```
.header, .rowheader, .footer, .rowfooter {
font-size: 12pt;
font-weight: bold;
color: #0000bd;
}
```





background-color: #d4d4d4;
}

我们可以像使用 ODS HTML 一样轻松地将其与 ODS PDF 一起使用，方法是使用 CSSSTYLE= 选项。

```
ODS PDF CSSSTYLE='mystyle.css';
PROC PRINT DATA=sashelp.class(OBS=6);
RUN;
ODS PDF CLOSE;
```

图 6.5 显示了输出。

### 图 6.5: 将 CSSSTYLE= 与 ODS PDF 一起使用

![](img/04d1444625f83101f990f6a952c7f087_128_0.png)

您可能已经注意到，日期和页码的样式不够美观。这是因为上面的 CSS 中没有针对日期或页码的部分。我们可以轻松添加它们。

```
.pageno, .bodydate {
    font: italic 8pt arial;
}
```

图 6.6 显示了新的输出。

### 图 6.6: 带有样式日期和页码的 ODS PDF 输出

![](img/04d1444625f83101f990f6a952c7f087_129_0.png)

另一种确保所有内容都有字体的方法在 Style Tips 章节的“为打印机目标设置全局字体”技巧中有所描述。

## 安装自定义字体

如果在安装 SAS 后在系统中安装了新字体，则该字体可能无法立即用于打印机目标。要向 SAS 注册字体，您可以使用 PROC FONTREG。在 Windows 上，此过程非常简单：调用以下内容以重新加载系统中的所有字体。

```
PROC FONTREG MODE=ALL;
    FONTPATH 'c:\windows\fonts';
RUN;
```

此代码假设您的系统字体目录为 c:\windows\fonts。如果您不知道系统字体目录的路径，可以改为提交以下代码。

```
PROC FONTREG MODE=ALL;
    FONTPATH "%SYSGET(SYSTEMROOT)\fonts";
RUN;
```

%SYSGET(SYSTEMROOT) 宏调用将查找系统目录的位置。对于非 Windows 环境，您可以根据字体格式，使用 TRUETYPE 或 TYPE1 语句来替代 FONTPATH 语句。

```
PROC FONTREG MODE=ALL;
TRUETYPE '/path/to/my/fonts';
RUN;
```

运行 PROC FONTREG 后，您应该能够在 ODS 打印机目标中使用新字体。

## 添加背景图像和水印效果

可以将背景图像添加到文档中，以增加报告的趣味性或创建水印效果。当与 RGBA 颜色（在 Style Tips 章节中讨论）结合使用时，背景图像尤其有效。要向文档添加背景图像，请在样式模板中使用 Body 样式元素。由于我们只想更改一个样式属性，因此从默认打印样式继承通常是进行添加的最简单方法。

```
PROC TEMPLATE;
DEFINE STYLE MyStyle;
   PARENT = styles.pearl;
   CLASS Body /
      BACKGROUNDIMAGE = 'bgimage.jpg'
   ;
END;
RUN;
```

现在我们在 STYLE= 语句中引用该样式。以下是示例。

```
ODS PDF STYLE=MyStyle;
PROC PRINT DATA=sashelp.class(OBS=6);
RUN;
ODS PDF CLOSE;
```

图 6.7 显示了输出。

### 图 6.7: 文档上的背景图像

### SAS 系统

| 观测数 | 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|---|
| 1 | Alfred | M | 14 | 69.0 | 112.5 |
| 2 | Alice | F | 13 | 56.5 | 84.0 |
| 3 | Barbara | F | 13 | 65.3 | 98.0 |
| 4 | Carol | F | 14 | 62.8 | 102.5 |
| 5 | Henry | M | 14 | 63.5 | 102.5 |
| 6 | James | M | 12 | 57.3 | 83.0 |

您会注意到表格本身是不透明的，因此无法看到背景中的完整图像。但是，如果将表格中的颜色更改为 RGBA 颜色，则可以设置颜色的透明度，以便背景图像显示出来。在此示例中，我们的工作非常简单。数据单元格、标题单元格和系统标题都只有白色背景。以下是使用 RGBA 颜色设置透明度的新样式。

```
PROC TEMPLATE;
DEFINE STYLE MyStyle;
PARENT = styles.pearl;
CLASS Body /
BACKGROUNDIMAGE = 'bgimage.jpg'
;
/* make this completely transparent */
CLASS SystemTitle /
BACKGROUNDCOLOR = RGBAfffff00
;
/* make these semi-transparent */
CLASS Data, Header, RowHeader /
BACKGROUNDCOLOR = RGBAfffffd0
;
END;
RUN;
```

图 6.8 显示了运行与之前相同报告的输出。有关 RGBA 颜色的更多信息，请参阅 Style Tips 章节中的“使用 RGBA 颜色”。

### 图 6.8: 带有文档背景图像的单元格上的 RGBA 颜色

![](img/04d1444625f83101f990f6a952c7f087_132_0.png)

## 创建表格的位图

通常，当我们想到表格时，我们假设用于查看表格的应用程序或设备将支持表格渲染。在大多数情况下，这是事实。但是，如果您不希望应用程序以本地方式渲染表格，该怎么办？也许您想在另一个文档中使用由 SAS 渲染的表格，但仍希望它看起来像是由 SAS 渲染的表格。您可以通过使用 ODS PRINTER 目标来完成此任务。

打印机目标不仅可以处理 PDF 和 Postscript。它可以写入 SAS 支持的任何通用打印机设备，其中包括一些位图格式（GIF、PNG）。要使用它们，请在 OPTIONS 语句中使用 PRINTERPATH= 选项，尽管在 SAS 9.4 中，此功能仍处于预生产阶段。以下是基本语法。

```
OPTIONS PRINTERPATH = ( printer-type fileref );
```

PRINTERPATH 的值由两部分组成：要使用的通用打印机类型和输出文件的 fileref。我们将演示创建 PNG 格式图像的示例。以下是我们的代码。

```
FILENAME pngfile 'mytable.png';
OPTIONS PRINTERPATH=(PNG pngfile) NONUMBER NODATE;
/* delete titles and footnotes so we just get a table */
TITLE;
FOOTNOTE;
ODS PRINTER;
PROC PRINT DATA=sashelp.class;
RUN;
ODS PRINTER CLOSE;
```

运行此代码后，我们的表格将保存在名为 mytable.png 的文件中。图 6.9 显示了输出文件。

### 图 6.9: 表格的位图图像

| 观测数 | 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|---|
| 1 | Alfred | M | 14 | 69.0 | 112.5 |
| 2 | Alice | F | 13 | 56.5 | 84.0 |
| 3 | Barbara | F | 13 | 65.3 | 98.0 |
| 4 | Carol | F | 14 | 62.8 | 102.5 |
| 5 | Henry | M | 14 | 63.5 | 102.5 |
| 6 | James | M | 12 | 57.3 | 83.0 |
| 7 | Jane | F | 12 | 59.8 | 84.5 |
| 8 | Janet | F | 15 | 62.5 | 112.5 |
| 9 | Jeffrey | M | 13 | 62.5 | 84.0 |
| 10 | John | M | 12 | 59.0 | 99.5 |
| 11 | Joyce | F | 11 | 51.3 | 50.5 |
| 12 | Judy | F | 14 | 64.3 | 90.0 |
| 13 | Louise | F | 12 | 56.3 | 77.0 |
| 14 | Mary | F | 15 | 66.5 | 112.0 |
| 15 | Philip | M | 16 | 72.0 | 150.0 |
| 16 | Robert | M | 12 | 64.8 | 128.0 |
| 17 | Ronald | M | 15 | 67.0 | 133.0 |
| 18 | Thomas | M | 11 | 57.5 | 85.0 |
| 19 | William | M | 15 | 66.5 | 112.0 |

要使图像仅包含表格，您可以调整页边距并使页面大小与表格匹配。但是，更简单的方法可能是使用第三方图像工具自动裁剪掉周围的空白区域。

PDF 文档中的元数据由作者、标题、主题和关键字等属性组成。这些值不会显示在文档中，但嵌入在文档的属性中。它们可以用于在支持基于元数据字段搜索的文件管理系统中跟踪文档。可以在 Adobe Reader 中通过“文件” => “属性...”菜单选择调用的对话框中查看这些属性。

设置文档元数据非常简单。您使用 AUTHOR=、KEYWORDS=、SUBJECT= 和 TITLE= 选项。每个选项都接受一个带引号的字符串。以下是示例。

```
ODS PDF AUTHOR='John Doe'
    KEYWORDS='statistics students age'
    SUBJECT='Demographic information for students'
    TITLE='Current Student Information';

PROC PRINT DATA=sashelp.class;
RUN;

ODS PDF CLOSE;
```

如前所述，我们不会在文档中直观地看到这些字段。我们必须转到“文件” => “属性...”才能查看它们。图 6.10 显示了 Adobe Reader 中显示上述代码元数据的对话框。

### 图 6.10: Adobe Reader 的文档属性对话框

![](img/04d1444625f83101f990f6a952c7f087_135_0.png)

## 创建受保护的 PDF 文档

某些业务领域要求文档可受保护。但是，大多数文档类型没有内置的安全方法。它们通常依赖于硬盘加密或使用某种支持安全的软件容器。另一方面，PDF 确实有保护文档的选项。

SAS 客户可用于保护 PDF 文档的选项有很多，但主要的是 OPTIONS PDFPASSWORD= 和 OPTIONS PDFSECURITY=。您会注意到，这些是系统选项，而不是 ODS PDF 选项。这意味着它们将应用于每个 ODS PDF 文档，直到被关闭为止。

第一个选项 PDFPASSWORD 可设置最多两个密码。语法如下。

```
OPTIONS PDFPASSWORD = ( OPEN='password' )
```



OWNER='password');

打开密码允许读取文件。所有者密码允许对其进行完全读写访问。每个密码可以单独指定，或者两者都可以设置。唯一的要求是，如果两者都使用，它们不能设置为相同的值。

除了PDFPASSWORD选项外，还必须指定PDFSECURITY=系统选项。该选项的值为HIGH、LOW和NONE。LOW安全性使用40位加密。HIGH安全性使用128位加密。您的选择取决于查看应用程序的支持和/或文件大小的增加（128位加密会导致比40位加密更大的文件）。

请注意，必须同时设置PDFPASSWORD=和PDFSECURITY=，才能启用文档的密码保护。以下是设置受密码保护的PDF文件的典型OPTIONS语句。

```
OPTIONS PDFSECURITY = HIGH
    PDFPASSWORD = ( OPEN = 'jury13spoon'
                    OWNER = 'candy#run' );
```

调用后，上述语句将导致ODS生成的所有PDF文档均为128位加密。读取访问密码是jury13spoon，读写访问密码是candy#run。

还有其他影响PDF文档访问的系统选项。PDFCOPY=选项允许您指定是否允许复制PDF文档中的内容。有关其他PDF选项的更多信息，请参阅SAS Base文档，例如SAS系统选项：参考。

## 指定初始PDF页面视图

除了上一条提示中讨论的PDF安全性之外，还有一个系统选项允许您设置PDF文档的初始页面视图。该选项称为PDFPAGEVIEW=，其值为DEFAULT、ACTUAL、FITPAGE、FITWIDTH和FULLSCREEN。ACTUAL将视图设置设置为100%。FITPAGE确保可见一整页。FITWIDTH设置视图，使页面宽度跨越整个窗口。FULLSCREEN导致文档以全屏模式打开。

以下是示例。

```
OPTIONS PDFPAGEVIEW=ACTUAL;
ODS PDF;
```

```
PROC PRINT DATA=sashelp.class;
RUN;

ODS PDF CLOSE;
```

在Adobe Reader中打开时，输出如图6.11所示。

### 图 6.11：PDFPAGEVIEW设置为ACTUAL的ODS PDF

![](img/04d1444625f83101f990f6a952c7f087_137_0.png)

如果将PDFPAGEVIEW=的值更改为FITPAGE，则得到图6.12所示的输出。

### 图 6.12：PDFPAGEVIEW设置为FITPAGE的ODS PDF

## SAS系统

| 观察 | 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|---|
| 1 | Alfred | M | 14 | 69.0 | 112.5 |
| 2 | Alice | F | 13 | 56.5 | 84.0 |
| 3 | Barbara | F | 13 | 65.3 | 98.0 |
| 4 | Carol | F | 14 | 62.8 | 102.5 |
| 5 | Henry | M | 14 | 63.5 | 102.5 |
| 6 | James | M | 12 | 57.3 | 83.0 |
| 7 | Jane | F | 12 | 59.8 | 84.5 |
| 8 | Janet | F | 15 | 62.5 | 112.5 |
| 9 | Jeffrey | M | 13 | 62.5 | 84.0 |
| 10 | John | M | 12 | 59.0 | 99.5 |
| 11 | Joyce | F | 11 | 51.3 | 50.5 |
| 12 | Judy | F | 14 | 64.3 | 90.0 |
| 13 | Louise | F | 12 | 56.3 | 77.0 |
| 14 | Mary | F | 15 | 66.5 | 112.0 |
| 15 | Philip | M | 16 | 72.0 | 150.0 |
| 16 | Robert | M | 12 | 64.8 | 128.0 |
| 17 | Ronald | M | 15 | 67.0 | 133.0 |
| 18 | Thomas | M | 11 | 57.5 | 85.0 |
| 19 | William | M | 15 | 66.5 | 112.0 |

# 第 7 章：Excel 技巧

- 比较ODS Excel格式
- TAGSETS.EXCELXP
- TAGSETS.MSOFFICE2K
- HTML
- TAGSETS.CSV
- 显示帮助
- 使用Excel格式
- 保留前导零
- 替代解决方案
- TAGSETS.EXCELXP技巧
- 在TAGSETS.EXCELXP中使用Excel公式
- 手动控制工作表名称
- 在工作表名称中使用BY组信息
- 在Excel中使用图形输出
- 在PROC TABULATE中防止单元格合并
- 更多Excel Tagsets在线

实际上，有几种方法可以将ODS输出导入Excel。主要方法是TAGSETS.EXCELXP目标、TAGSETS.MSOFFICE2K目标，以及将ODS HTML导入Excel。每种方法都有优缺点，因此您可能需要根据当前的报告需求选择一种。TAGSETS.EXCELXP是唯一生成实际Excel文档的目标。其他两种只是被导入的HTML变体。

## 比较ODS Excel格式

您还记得简介中介绍的几种创建用于Excel的ODS输出的方法。那么，您如何知道该使用哪一种呢？本节描述了每种方法的功能。根据您的需求，此列表应该为您提供一个良好的起点。

## TAGSETS.EXCELXP

作为Excel输入格式，TAGSETS.EXCELXP是受支持最好的ODS输出。它具有许多通过OPTIONS(...)选项公开的功能（有关如何显示这些选项，请参见下一条提示）。它支持多工作表工作簿、嵌入Excel格式和公式的方法、大量打印设置选项以及许多用于控制标题/脚注行为的选项。缺点是，它不支持任何类型的图像（由于所使用的XML文件格式的限制）。

## TAGSETS.MSOFFICE2K

TAGSETS.MSOFFICE2K输出实际上是HTML，其中添加了一些额外信息，以帮助Excel正确导入文档，并为格式和公式等本机Excel功能添加支持。它与样式和图像配合使用效果良好。它还允许您嵌入本机Excel格式，但不会创建多个工作表。

## HTML

使用ODS HTML将数据输入Excel更多是一种不得已的办法。Excel会导入文件，但不会涉及任何本机Excel功能。

## TAGSETS.CSV

您可以用来将数据导入Excel的另一种格式是来自TAGSETS.CSV的逗号分隔值（CSV）。这是一种非常简化的方法，因为您将无法获得任何样式信息、图表或本机Excel功能。

## 显示帮助

用于创建Excel输出的所有三个目标（TAGSETS.EXCELXP、TAGSETS.MSOFFICE2K和HTML）都具有用于显示选项的内置帮助系统。HTML和TAGSETS.MSOFFICE2K没有太多内容可显示，但TAGSETS.EXCELXP有几十个选项。显示帮助信息的语法如下。

```
ODS TAGSETS.EXCELXP OPTIONS(DOC='help') FILE='help.xml';
```

```
ODS TAGSETS.MSOFFICE2K OPTIONS(DOC='help')
FILE='help.xls';
```

```
ODS HTML OPTIONS(DOC='help');
```

前两个中的FILE=选项是必需的，尽管此时我们并未生成任何输出。请注意，此帮助信息仅适用于在OPTIONS(...)选项中指定的选项，而不适用于FILE=、STYLE=等语句选项。

## 使用Excel格式

使用本机Excel格式通常是人们在将ODS输出导出到Excel时想要做的第一件事。幸运的是，TAGSETS.EXCELXP和TAGSETS.MSOFFICE2K都有方法可让您将真正的Excel格式传递给文档以供Excel使用。然而，这两种方法有些不同。

对于TAGSETS.EXCELXP，将格式传递给文档的方法是使用TAGATTR=样式属性。这是一个带引号的字符串，除了格式之外还接受各种本机Excel构造。将格式传递给文档的语法如下。

```
TAGATTR = "format:excel-format"
```

此样式属性如何应用于报告中的相应列取决于您使用的过程。每个Base报告过程都有自己的语法来应用样式覆盖。本示例将使用PROC PRINT。

```
ODS TAGSETS.EXCELXP FILE='test.xml';
```

```
PROC PRINT DATA=sashelp.class;
    VAR name / STYLE(COLUMN)={TAGATTR='format:@'};
    VAR age / STYLE(COLUMN)={TAGATTR='format:###'};
    VAR height / STYLE(COLUMN)={TAGATTR='format:###.00'};
    VAR weight / STYLE(COLUMN)={TAGATTR='format:###.00'};
RUN;
```

```
ODS TAGSETS.EXCELXP CLOSE;
```

### 图 7.1：在TAGSETS.EXCELXP中使用本机Excel格式

![](img/04d1444625f83101f990f6a952c7f087_141_0.png)

对于TAGSETS.MSOFFICE2K，必须改用HTMLSTYLE=样式属性并配合mso-number-format参数。我们将制作一个类似上面的表格，但这次将使用PROC REPORT。

```
ODS TAGSETS.MSOFFICE2K FILE='test.xls';

PROC REPORT DATA=sashelp.class;
    DEFINE name /
        STYLE(COLUMN)={HTMLSTYLE='mso-number-format:\@'};
    DEFINE age /
        STYLE(COLUMN)={HTMLSTYLE='mso-number-format:###'};
    DEFINE height /
        STYLE(COLUMN)={HTMLSTYLE='mso-number-format:###.00'};
    DEFINE weight /
        STYLE(COLUMN)={HTMLSTYLE='mso-number-format:###.00'};
RUN;

ODS TAGSETS.MSOFFICE2K CLOSE;
```

### 图 7.2：在TAGSETS.MSOFFICE2K中使用本机Excel格式





| 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|
| Alfred | 男 | 14 | 69.00 | 112.50 |
| Alice | 女 | 13 | 56.50 | 84.00 |
| Barbara | 女 | 13 | 65.30 | 98.00 |
| Carol | 女 | 14 | 62.80 | 102.50 |
| Henry | 男 | 14 | 63.50 | 102.50 |
| James | 男 | 12 | 57.30 | 83.00 |
| Jane | 女 | 12 | 59.80 | 84.50 |
| Janet | 女 | 15 | 62.50 | 112.50 |
| Jeffrey | 男 | 13 | 62.50 | 84.00 |
| John | 男 | 12 | 59.00 | 99.50 |
| Joyce | 女 | 11 | 51.30 | 50.50 |
| Judy | 女 | 14 | 64.30 | 90.00 |
| Louise | 女 | 12 | 56.30 | 77.00 |
| Mary | 女 | 15 | 66.50 | 112.00 |
| Philip | 男 | 16 | 72.00 | 150.00 |
| Robert | 男 | 12 | 64.80 | 128.00 |

## 保留前导零

在 Excel 中使用带前导零的字段时，一个常见问题是单元格通常会被转换为数字，而 Excel 会去掉前导零。这很可能不是你想要的结果。幸运的是，解决方法相当简单。我们可以强制 Excel 使用一种原生的 Excel 格式来保留前导零。

在上一个技巧中，我们展示了如何在 TAGSETS.EXCELXP 和 TAGSETS.MSOFFICE2K 中设置列的 Excel 格式。我们将在这里使用相同的方法，将前导零列的 Excel 格式设置为 ‘@’（纯文本格式）。

```
DATA items;
INPUT id $3. name $10.;
DATALINES;
001 Item One
002 Item Two
003 Item Three
;
RUN;
```

```
/* no format set – leading zeros disappear */
ODS TAGSETS.EXCELXP FILE='test1.xml';

PROC PRINT DATA=items;
   VAR id;
   VAR name;
   RUN;

ODS TAGSETS.EXCELXP CLOSE;
```

```
/* text format set – leading zeros stay */
ODS TAGSETS.EXCELXP FILE='test2.xml';

PROC PRINT DATA=items;
   VAR id / STYLE={TAGATTR='format:@'};
   VAR name;
   RUN;

ODS TAGSETS.EXCELXP CLOSE;
```

下面是显示前导零消失（图 7.3）以及使用 Excel 格式保留前导零（图 7.4）的输出。

### 图 7.3: 前导零被抑制

![](img/04d1444625f83101f990f6a952c7f087_144_0.png)

### 图 7.4: 前导零被保留

![](img/04d1444625f83101f990f6a952c7f087_145_0.png)

对于 TAGSETS.MSOFFICE2K，你将使用 HTMLSTYLE='mso-number-format:@'，而不是上面的 TAGATTR= 语法。

## 替代方案

在上一个技巧中，我们展示了如何通过将单元格的 Excel 格式设置为 @（纯文本格式）来保留前导零。这确实有效，但也有一个副作用。当 Excel 看到一个仅包含数字字符的单元格时，它假设该单元格应转换为数字。当这种情况发生时，你会在单元格的左上角看到一个小三角形，表明 Excel 认为有些不对劲。有一种替代在 Excel 中使用纯文本格式的方法，既能保留前导零，又能让 Excel 满意。

在本例中，我们将使用的格式全是零。使其工作的唯一诀窍是确保你输入的零的数量与数据列的宽度相同。在我们的数据中，带前导零的列包含 3 位数值，因此我们的 Excel 格式将是 “000”。下面是代码。

```
DATA items;
INPUT id $3. name $10.;
DATALINES;
001 Item One
002 Item Two
003 Item Three
;
RUN;
```

```
ODS TAGSETS.EXCELXP FILE='test.xml';

PROC PRINT DATA=items;
VAR id / STYLE={TAGATTR='format:000'};
VAR name;
RUN;

ODS TAGSETS.EXCELXP CLOSE;
```

图 7.5 显示了输出。请注意，我们仍然有前导零，但由于列是真正的数字，Excel 不会在左上角显示警告三角形。只需记住将 Excel 格式中的零的数量与数据列中的位数匹配即可。

### 图 7.5: 在保持数据单元格为数字的同时保留前导零

![](img/04d1444625f83101f990f6a952c7f087_146_0.png)

## TAGSETS.EXCELXP 技巧

TAGSETS.EXCELXP 目标有许多选项来控制其行为。这里不可能全部涵盖，因此我们只选取了几个常见问题进行介绍。

## 在 TAGSETS.EXCELXP 中使用 Excel 公式

除了 Excel 格式之外，Excel 公式可能是 ODS 输出中下一个最受欢迎的功能。实际上，有两种方法可以将公式放入 ODS 输出中。第一种与嵌入格式的方式非常相似。第二种是将公式放入数据集中。我们将在本技巧中介绍这两种方法。

第一种方法就像在 Excel 中嵌入格式一样。我们将使用 TAGATTR= 样式属性，但在字符串值中使用 formula: 而不是 format:。下面是一个在 Excel 公式中计算身体质量指数 (BMI) 的示例。请注意，你必须使用相对单元格引用（R1C1 表示法），而不是绝对引用（A1 表示法）。

```
ODS TAGSETS.EXCELXP FILE='test.xml';

PROC REPORT DATA=sashelp.class;
COLUMN name sex age height weight bmi;
DEFINE bmi / COMPUTED FORMAT=BEST4. STYLE={
TAGATTR='formula:(RC[-1]*703)/(RC[-2]*RC[-2])'
};
COMPUTE bmi;
bmi = 0; * insert dummy value;
ENDCOMP;
RUN;
ODS TAGSETS.EXCELXP CLOSE;
```

### 图 7.6: 使用样式覆盖应用 Excel 公式

![](img/04d1444625f83101f990f6a952c7f087_147_0.png)

插入 Excel 公式的第二种方法是将公式放入数据列本身。我们将使用与上面相同的 BMI 示例，但这次，我们将把公式放入数据中。这里的诀窍是将等号 (=) 作为数据值的第一个字符插入。这向 TAGSETS.EXCELXP 指示该数据值是一个公式。

```
ODS TAGSETS.EXCELXP FILE='test.xml';
PROC REPORT DATA=sashelp.class;
COLUMN name sex age height weight bmi;
DEFINE bmi / COMPUTED STYLE={TAGATTR='format:#0.0'};
COMPUTE bmi / CHARACTER LENGTH=30;
bmi = '(RC[-1]*703)/(RC[-2]*RC[-2])';
ENDCOMP;
RUN;

ODS TAGSETS.EXCELXP CLOSE;
```

你会注意到，在这种情况下，我们也使用了 Excel 格式，因为 SAS 只能将公式解释为字符串。当然，你也可以将公式放入数据集变量中，而不是计算列。图 7.7 显示了输出。

### 图 7.7: 使用数据值应用 Excel 公式

![](img/04d1444625f83101f990f6a952c7f087_148_0.png)

## 手动控制工作表名称

TAGSETS.EXCELXP 会尽力根据工作表间隔和输出对象信息生成有意义的工作表名称。但是，很可能有时你希望设置自己的工作表名称。这可以通过使用 SHEET_NAME= 选项来实现。如果你手动控制工作表名称，你可能还希望手动控制工作表生成。在 SHEET_NAME= 选项之外向选项中添加 SHEET_INTERVAL='none' 将导致在下一个输出时生成新工作表。下面是一个示例。

```
ODS TAGSETS.EXCELXP FILE='test.xml'
OPTIONS( SHEET_INTERVAL='none'
SHEET_NAME='Class Information' );
PROC PRINT DATA=sashelp.class;
RUN;

PROC CONTENTS DATA=sashelp.class;
RUN;

ODS TAGSETS.EXCELXP
OPTIONS( SHEET_INTERVAL='none'
SHEET_NAME='Car Information' );

PROC PRINT DATA=sashelp.cars;
RUN;

PROC CONTENTS DATA=sashelp.cars;
RUN;

ODS TAGSETS.EXCELXP CLOSE;
```

### 图 7.8: TAGSETS.EXCELXP 中的工作表名称

![](img/04d1444625f83101f990f6a952c7f087_149_0.png)

## 在工作表名称中使用 BY 组信息

如果你在报告中使用 BY 组并设置 SHEET_INTERVAL='bygroup'，TAGSETS.EXCELXP 将尝试使用 BY 组信息生成合理的工作表名称。下面是一个示例。

```
ODS TAGSETS.EXCELXP FILE='test.xml'
OPTIONS( SHEET_INTERVAL='bygroup' );

PROC SORT DATA=sashelp.class OUT=class;
BY age;
RUN;

PROC PRINT DATA=class;
BY age;
RUN;

ODS TAGSETS.EXCELXP CLOSE;
```

### 图 7.9: 由 BY 组信息控制的工作表名称

![](img/04d1444625f83101f990f6a952c7f087_150_0.png)

不过，这可能不是你偏好的工作表名称。你可以在工作表名称中使用 #BYVAL1、#BYVAL2、#BYVAR1、#BYVAR2 等参数来创建基于 BY 组信息的自定义名称。

```
ODS TAGSETS.EXCELXP FILE='test.xml'
OPTIONS( SHEET_INTERVAL='bygroup'
SHEET_NAME='#BYVAL1 Years Old');

PROC SORT DATA=sashelp.class OUT=class;
BY age;
```



RUN;

PROC PRINT DATA=class;
BY age;
RUN;

ODS TAGSETS.EXCELXP CLOSE;

图 7.10 显示了本示例的输出。请注意，工作表名称包含当前的 BY 值。

### 图 7.10: 包含 BY 组信息的显式工作表名称

![](img/04d1444625f83101f990f6a952c7f087_151_0.png)

## 在 Excel 中使用图形输出

我们已经提到，由于 TAGSETS.EXCELXP 使用的 XML 格式存在限制，您无法在这些文档中使用图像。但是，TAGSETS.MSOFFICE2K 和 HTML 都是基于 HTML 的输出，可以引用图像。当导入到 Excel 时，引用的图像也会被导入。下面是一个创建表格和图表的示例。

```
ODS TAGSETS.MSOFFICE2K FILE='test.xls';

PROC PRINT DATA=sashelp.class;
RUN;

PROC SGPLOT DATA=sashelp.class;
HISTOGRAM HEIGHT;
DENSITY HEIGHT;
DENSITY HEIGHT / TYPE=KERNEL;
RUN;
ODS TAGSETS.MSOFFICE2K CLOSE;
```

当您使用 Excel 打开输出文件时，它将把表格和图表都导入到工作表中。图 7.11 显示了输出。

### 图 7.11: 使用 TAGSETS.MSOFFICE2K 在 Excel 中输出图形

![](img/04d1444625f83101f990f6a952c7f087_152_0.png)

## 防止 PROC TABULATE 中的单元格合并

此技巧在“表格和文本技巧”章节中已经介绍过，但由于它与 TAGSETS.EXCELXP 的使用十分相关，我们认为在此重述是必要的。如我们第一次提到的，当 PROC TABULATE 在表格左侧有类变量标题时，它会创建另一行，该行由第一行数据跨行合并。由于 Excel 使用网格存储数据，这可能会导致引用相对单元格的公式出现问题，或者您可能只是不喜欢它在 Excel 中的显示效果。要关闭这种单元格合并，可以在 PROC TABULATE 的 TABLE 语句中使用 NOCELLMERGE 选项。下面是一个示例。

```
PROC TABULATE DATA=sashelp.class;
CLASS sex age;
TABLE sex*{style={backgroundcolor=red}} all, age
/ NOCELLMERGE;
RUN;
```

图 7.12 显示了输出。

### 图 7.12: 使用 NOCELLMERGE 防止 PROC TABULATE 中的单元格合并

![](img/04d1444625f83101f990f6a952c7f087_153_0.png)

## 更多在线 Excel 标记集

它们不在默认的 SAS 安装中，但 SAS 支持网站上还有一些可用的标记集，您可能也希望了解一下。第一个是 TAGSETS.MSOFFICE2K_X（由于 URL 可能会更改，我们不会在此放置链接，但您可以在 http://support.sas.com/ 上搜索 "msoffice2k_x" 来找到该标记集）。这个标记集是标准 TAGSETS.MSOFFICE2K 的扩展。它添加了许多选项，包括一些仅在 TAGSETS.EXCELXP 中才有的选项。新增功能包括多个工作表、标题和脚注控制以及打印和显示设置。有了这些新增功能，TAGSETS.MSOFFICE2K_X 在功能上更接近 TAGSETS.EXCELXP，同时还保留了导入图像的能力。

另一个专门针对 Excel 的标记集资源是 TAGSETS.TABLEEDITOR。同样，该标记集可在 support.sas.com 网站上找到。您可以通过关键字搜索 "tableeditor" 来找到它。虽然表格编辑器标记集的许多选项是用于 HTML 查看的，但也添加了几个选项来造福 Excel。这些选项包括工作表名称、自动筛选、显示设置和数据透视表等功能。此外，由于该标记集也是基于 HTML 的，文档中引用的任何图像都将由 Excel 导入。

# 第 8 章：ODS 文档技巧

- 自定义报表结构
  - 创建完全自定义的目录
  - 在文档窗口中记录操作
  - 使用链接创建自定义目录
  - 使用链接创建汇总报表
- 在文档中使用 WHERE 子句
- 模板和动态变量
  - 显示文档中对象使用的模板
  - 显示输出对象使用的动态变量
  - 重放期间交换模板
- 直接访问文档输出对象中的数据
- 将纯文本对象插入文档
- 使用 CALL EXECUTE 操作文档

ODS 文档是一个更抽象的概念。它不会生成您用应用程序查看的输出。它将过程生成的所有输出对象和信息存储到一个项存储中。然后可以通过其他 ODS 目标稍后重放这些对象，而无需访问原始过程或数据。它更像是一个元目标，使您能够以简单的 ODS 选项无法实现的方式自定义报表。

## 自定义报表结构

ODS 文档允许您以其他任何 ODS 功能都无法实现的方式更改报表结构。更改报表结构的一个好处是，您可以完全控制 HTML 和 PDF 等目标中目录的结构。以下各部分展示了控制报表结构的各种技术。

## 创建完全自定义的目录

默认情况下，ODS HTML、打印机系列目标和 RTF 目标使用的目录信息来自过程。有一些选项，例如 ODS PROCLABEL=，允许您稍微更改它，但大部分情况下，您只能使用该结构。有一个工具允许您更改目录中的所有内容，该工具就是 ODS DOCUMENT。

我们需要做的第一件事是创建一个 ODS DOCUMENT 来使用。下面是一个基本示例。

```
ODS DOCUMENT NAME=mydoc;
PROC PRINT DATA=sashelp.class;
RUN;
PROC CONTENTS DATA=sashelp.class;
RUN;
ODS DOCUMENT CLOSE;
```

要查看文档的结构，请在 SAS 图形界面的运行框中键入“odsdoc”。您将看到类似图 8.1 的内容（在顶级上使用“全部展开”右键菜单选择之后）：

### 图 8.1: ODS 文档窗口中的报表结构

![](img/04d1444625f83101f990f6a952c7f087_156_0.png)

您在此处看到的结构会镜像到任何生成目录的 ODS 目标的目录中。这意味着您在此处所做的任何更改也会反映在目录中。使用右键菜单选项和拖放，您可以在文档窗口中完全重新排列文档结构。图 8.2 显示了编辑后的示例。

### 图 8.2: 编辑后的新报表结构

![](img/04d1444625f83101f990f6a952c7f087_157_0.png)

现在，如果我们将此文档重放到支持目录的目标，我们将看到新结构。

```
ODS HTML FRAME="test.html" CONTENTS="testc.html"
     BODY="testb.html";

PROC DOCUMENT NAME=mydoc;
     REPLAY;
RUN;
QUIT;

ODS HTML CLOSE;
```

图 8.3 显示了带有新目录结构的输出。

### 图 8.3: 反映编辑后报表结构的 ODS HTML 目录结构

![](img/04d1444625f83101f990f6a952c7f087_158_0.png)

## 在文档窗口中记录操作

在上一个技巧中，您学习了如何使用文档窗口修改目录。这非常方便，但有一个主要缺点。如果您再次生成文档，所有修改都将丢失，您将不得不手动复制所有更改。幸运的是，有一种方法可以记录您的操作，以便您可以重新应用它们。如果您选择文档窗口并在 **“视图”** 菜单下查看，您会看到一个名为 **“文档记录器”** 的选项。选择此选项后，会弹出一个新窗口。这是一个代码窗口，包含您可以运行的 PROC DOCUMENT 代码，以复制您通过用户界面执行的操作。

如果您打开文档记录器并执行上一个技巧中的相同修改，您将得到以下代码。

```
PROC DOCUMENT;

DOC NAME=Work.Mydoc;

COPY \Attributes#1 TO \Attributes#1;

COPY \EngineHost#1 TO \EngineHost#1;

COPY \Variables#1 TO \Variables#1;

COPY \Print#1\Print#1 TO \Print#2;

DELETE \Print#1;

DELETE \Contents#1;
```


```
QUIT;
```

你现在可以将这段 SAS 代码粘贴到程序末尾，这样每当你生成新文档时，结构也会恢复到所需的形式。

## 使用链接创建自定义目录

在之前的技巧中，我们了解了如何使用 Documents 窗口修改目录，以及如何使用 PROC DOCUMENT 记录和重播这些操作。我们还提到，在再次运行报告时，会丢失在 Documents 窗口中所做的修改。另一种解决方案不需要修改文档并记录操作。此解决方案使用新文档中的链接。

与修改现有文档不同，你可以创建一个仅包含指向原始输出对象的指针的新文档。这样，你就不必担心在原始报告重新生成后重播修改。我们将使用之前技巧中的同一文档作为源材料。使用 PROC DOCUMENT 的 LINK、MAKE 和 SETLABEL 命令，我们可以创建所需的结构，然后链接到原始文档的输出对象。请注意，此处我们使用 WRITE 访问方法，以确保我们正在创建新文档，而不是追加到现有文档中。

```
PROC DOCUMENT NAME=newdoc(WRITE);
MAKE myreport;
SETLABEL myreport 'My Report';

DIR myreport;
LINK '\work.mydoc\contents\dataset\attributes' to obj1;
SETLABEL obj1 'Variable Attributes';

LINK '\work.mydoc\contents\dataset\enginehost' to obj2;
SETLABEL obj2 'Other Information';

LINK '\work.mydoc\contents\dataset\variables' to obj3;
SETLABEL obj3 'Variables';

LINK '\work.mydoc\print\print' to obj4;
SETLABEL obj4 'Hi There';

RUN;
```

我们现在有了一个引用原始文档中输出对象的新文档。如果我们将此文档重播到支持目录的目标，我们将看到与之前技巧相同的结果。

```
ODS HTML FRAME="test.html" CONTENTS="testc.html"
       BODY="testb.html";
```

```
PROC DOCUMENT NAME=newdoc;
       REPLAY;
RUN;
QUIT;
```

```
ODS HTML CLOSE;
```

### 图 8.4：使用带有链接的 ODS 文档创建的自定义目录结构

![](img/04d1444625f83101f990f6a952c7f087_160_0.png)

## 使用链接创建汇总报告

之前的技巧演示了如何使用链接创建具有自定义结构的新报告。但是，没有理由不能使用相同的技术来创建由多个其他报告汇总而成的新报告。该方法与之前的技巧完全相同，但使用多个源文档。让我们先创建新的源文档。

```
ODS DOCUMENT NAME=doc1;
PROC MEANS DATA=sashelp.class;
VAR height weight;
RUN;
ODS DOCUMENT CLOSE;
```

```
ODS DOCUMENT NAME=doc2;
PROC CONTENTS DATA=sashelp.class;
RUN;
ODS DOCUMENT CLOSE;
```

现在我们有多个源文档可用，让我们创建一个引用其中输出对象的新文档。

```
PROC DOCUMENT NAME=newdoc(WRITE);
MAKE report;
SETLABEL report 'Aggregate Report';
DIR report;
```

```
LINK \work.doc1\means\summary to obj1;
SETLABEL obj1 'Height and Weight Means';
```

```
LINK \work.doc2\contents\dataset\variables to obj2;
SETLABEL obj2 'Variable Information';
RUN;
```

现在我们可以重播此文档以创建汇总报告。

```
ODS HTML;
PROC DOCUMENT NAME=newdoc;
REPLAY;
RUN;
QUIT;
```

```
ODS HTML CLOSE;
```

这种技术是将多个人的文档中的信息汇总到一个报告中的好方法。

### 图 8.5：使用多个 ODS 文档的汇总报告

![](img/04d1444625f83101f990f6a952c7f087_162_0.png)

## 在文档中使用 WHERE 子句

PROC DOCUMENT 中的许多语句都支持 WHERE 子句，以便你可以有条件地对文档中的对象进行操作。这些语句包括 DELETE、LIST、MOVE TO 和 REPLAY。这些 WHERE 子句还包括对许多内置变量的访问。这些变量包括 _LABEL_、_LABELPATH_、_NAME_、_PATH_、_SEQNO_、_TYPE_，以及几个包含创建和修改日期和时间的变量。列表还包括报告中的任何 BY 变量。

WHERE 子句可用于基于内置变量对报告进行子集化。这为你提供了更动态的报告子集控制。让我们从包含 BY 组信息的文档开始。

```
ODS DOCUMENT NAME=mydoc(WRITE);
```

```
PROC SORT DATA=sashelp.class OUT=class;
BY age;
RUN;
```

```
PROC PRINT DATA=class;
BY age;
RUN;
```

```
ODS DOCUMENT CLOSE;
```

现在我们可以使用 WHERE 子句重播此文档，仅打印我们想要查看的 BY 组。

```
ODS HTML;
PROC DOCUMENT NAME=mydoc;
REPLAY ^(WHERE=( age > 12 ));
RUN;
QUIT;
ODS HTML CLOSE;
```

上述语句中的 ^ 简单地指“当前目录”，在此情况下是根文档目录。WHERE 子句表示仅应重播具有 BY 变量 age > 12 的输出对象。图 8.6 显示了输出。

### 图 8.6：使用 WHERE 子句重播以创建自定义报告

![](img/04d1444625f83101f990f6a952c7f087_163_0.png)

PROC DOCUMENT 有一些用于显示报告中对象信息的有趣功能。其中两项是 1) 用于呈现对象的模板和 2) 传递到模板以控制条件行为的动态变量。如果你试图在模板级别自定义对象，这些信息会很有用。以下部分将介绍这些 PROC DOCUMENT 功能。

## 显示文档中对象使用的模板

创建文档时，与每个输出对象关联的模板不会存储在文档中（PROC PRINT、PROC REPORT、PROC TABULATE 和统计图形过程等特殊情况除外）。仅将对模板的引用写入文档。因此，文档写入时 ODS 路径中的模板可能与重播文档时使用的模板不同。

你可以通过在 PROC DOCUMENT 中使用 OBTEMPL 语句来获取输出对象当前模板的源代码。以下是示例。

```
/* generate a document */
ODS DOCUMENT NAME=mydoc;
PROC MEANS DATA=sashelp.class;
RUN;
ODS DOCUMENT CLOSE;
```

```
PROC DOCUMENT NAME=mydoc;
/* list the document paths to find the one we want */
LIST / LEVELS=ALL;
RUN;
```

```
/* display the template of the output object */
OBTEMPL \means#1\summary#1;
RUN;
```

以下是上述代码的模板部分列表。

```
proc template;
  define table base.summary;
    notes "Summary table for MEANS and SUMMARY";
    dynamic clmpt one_var_name one_var_label
    one_var _double_space_;
    column class nobs id type ways (varname) (label)
    (min) (max) (range) (n) (nmiss) (sumwgt)
    (sum) (mean) (uss) (css) (var) (stdev) (cv)
    (stderr) (t) (probt) (lclm) (uclm) (skew) (kurt)
    (median) (mode) (q1) (q3) (qrange) (p1) (p5)
    (p10) (p20) (p25) (p30) (p40) (p50) (p60)
    (p70) (p75) (p80) (p90) (p95) (p99);
header h;
```

```
define h;
text "Analysis Variable : " one_var_name
    "" "one_var_label;
space = 1;
just = C;
print = one_var;
spill_margin;
end;
```

...

```
required_space = 5;
control = _control_;
double_space = _double_space_;
underline;
overline;
byline;
use_format_defaults;
split_stack;
use_name;
order_data;
classlevels;
end;
run;
```

## 显示输出对象使用的动态变量

SAS 提供的许多用于生成表格和统计图形的模板都使用一种称为 *动态变量* 的功能。这些变量由过程传递到模板，以便根据过程选项在模板中调用条件行为，或者传递可打印信息，以便表格标题不会那么通用。没有直接查看这些变量值的方法，因此如果你试图确定正在传递哪些变量来解读模板中的某些行为，以前没有选择。但是，使用 PROC DOCUMENT，我们现在可以显示这些变量的值。

```
/* create document with ods graphics */
ODS DOCUMENT NAME=mydoc(WRITE);

ODS GRAPHICS ON;
PROC REG DATA=sashelp.class;
   MODEL weight=height;
RUN;

ODS DOCUMENT CLOSE;
```

```
PROC DOCUMENT NAME=mydoc;
   LIST / LEVELS=ALL;
RUN;
```

```
/* display graph dynamic variables */
OBDYNAM \Reg#1\Model#1#ObswiseStats#1
   \Weight#1\FitPlot#1;
RUN;
```

以下是与图表关联的变量的部分列表。请注意，统计图形使用大量动态变量。表格通常没有这么多动态变量。

| 名称 | 值 | 类型 |
| :--- | :--- | :--- |
| _SHOWCLM | 1 | 数据 |
| _SHOWCLI | 1 | 数据 |
| _WEIGHT | 0 | 数据 |
| _SHOWSTATS | 1 | 数据 |
| _NSTATSCOLS | 2 | 数据 |
| _SHOWN OBS | 1 | 数据 |
| _NOBS | 19 | 数据 |
| _SHOWTOTFREQ | 0 | 数据 |





| 变量 | 值 | 类型 |
| :--- | :--- | :--- |
| _TOTFREQ | 19 | 数据 |
| _SHOWNPARM | 1 | 数据 |
| _NPARM | 2 | 数据 |
| _SHOWEDF | 1 | 数据 |
| _EDF | 17 | 数据 |
| _SHOWMSE | 1 | 数据 |

## 在回放期间交换模板

以前，您了解到，除特殊情况外，文档中对象使用的模板只是被引用，而不是被存储。这意味着回放期间使用的模板可能与创建文档时使用的模板不同。我们可以利用这一事实来创建自定义报告，甚至在回放时以完全不同的形式查看数据。

实现此目的的一种方法是以常规方式创建文档，然后更改 ODS 路径，使新模板在路径中位于原始模板之前，然后回放文档。这种方法可行，但有点笨拙。幸运的是，在 SAS 9.4 中，PROC DOCUMENT 的 REPLAY 语句的路径组件中添加了一个新选项。使用此新选项，我们可以在不更改 ODS 路径的情况下使用不同的模板进行回放。

```
/* turn on tracing so we can get the template name */
ODS TRACE ON;

/* generate a document */
ODS DOCUMENT NAME=mydoc(WRITE);
ODS GRAPHICS ON;
PROC REG DATA=sashelp.class;
   MODEL weight=height;
RUN;
ODS DOCUMENT CLOSE;
```

```
/* define table using same name as the template
we want to replace. in this case, we are creating
a table using all of the default attributes */
PROC TEMPLATE;
   DEFINE TABLE Stat.REG.Graphics.Fit / STORE=work.xxx;
END;
RUN;

ODS HTML;

PROC DOCUMENT NAME=mydoc;
/* replay using standard template */
REPLAY \Reg#1\MODEL1#1\ObswiseStats#1
\Weight#1\FitPlot#1;

/* replay using our new non-graph template */
REPLAY \Reg#1\MODEL1#1\ObswiseStats#1
\Weight#1\FitPlot#1(STORE=work.xxx);
RUN;

ODS HTML CLOSE;
```

图 8.7 显示了输出。请注意，原始对象是图形，但新模板是表格模板，因此表示形式发生了巨大变化。

图 8.7: 为对象的两种不同表示交换模板

![](img/04d1444625f83101f990f6a952c7f087_169_0.png)

| 上限 95% CL 均值 | 下限 95% CL 均值 | 身高 | 预测值 | 上限 95% CL 预测 | 下限 95% CL 预测 | 体重 | 观察编号 |
|---|---|---|---|---|---|---|---|
| 105.276930 | 110.541694 | 60.000000 | 120.530910 | 101.506703 | 130.540567 | 112.300000 | 1.000000 |
| 65.208030 | 66.206553 | 65.000000 | 77.280825 | 102.268272 | 82.130512 | 84.300000 | 2.000000 |
| 117.892833 | 105.260253 | 66.300000 | 111.579758 | 136.038440 | 87.508678 | 89.300000 | 3.000000 |
| 107.289320 | 96.375544 | 62.300000 | 101.842542 | 126.136838 | 77.526327 | 102.300000 | 4.000000 |
| 110.546938 | 58.862089 | 63.500000 | 134.501642 | 178.865103 | 90.237969 | 152.300000 | 5.000000 |
| 89.107142 | 72.627489 | 67.300000 | 80.397616 | 106.209316 | 54.674668 | 93.300000 | 6.000000 |
| 82.206973 | 64.520830 | 65.000000 | 90.135052 | 114.628203 | 65.679278 | 94.300000 | 7.000000 |
| 106.288191 | 82.220793 | 62.000000 | 100.302478 | 124.903745 | 76.391211 | 112.300000 | 8.000000 |
| 102.591161 | 90.225735 | 62.200000 | 100.902473 | 124.063745 | 76.391201 | 94.300000 | 9.000000 |
| 53.952483 | 86.479251 | 59.000000 | 97.715867 | 111.568614 | 82.461521 | 99.300000 | 10.000000 |
| 70.182305 | 43.954363 | 61.300000 | 56.993334 | 84.103170 | 29.838368 | 53.300000 | 11.000000 |
| 113.419854 | 101.841692 | 64.300000 | 107.680278 | 132.076187 | 92.290269 | 93.300000 | 12.000000 |
| 82.619621 | 67.026059 | 63.000000 | 78.498846 | 101.662450 | 51.141422 | 77.300000 | 13.000000 |
| 123.234070 | 108.462219 | 65.000000 | 110.259551 | 140.076411 | 91.230778 | 112.300000 | 14.000000 |
| 149.545303 | 125.001159 | 72.000000 | 137.703261 | 164.154093 | 111.222619 | 153.300000 | 15.000000 |
| 119.889893 | 103.570593 | 64.000000 | 109.303243 | 134.078420 | 85.132061 | 129.300000 | 16.000000 |
| 125.645956 | 110.771213 | 67.000000 | 118.208110 | 143.038534 | 93.382666 | 133.300000 | 17.000000 |
| 88.724601 | 73.500043 | 57.300000 | 81.137522 | 106.023118 | 56.252928 | 85.300000 | 18.000000 |
| 123.324973 | 105.482219 | 66.000000 | 110.259551 | 140.076411 | 91.598778 | 112.300000 | 19.000000 |

## 直接访问文档输出对象中的数据

您已了解，可以根据所使用的模板以不同方式查看数据。您甚至可以运行前面的程序，并使用 ODS OUTPUT 目标将数据捕获到数据集中。但是，还有一种方法可以使用 SASEDOC 库引擎直接查看存储在文档中的数据。

SASEDOC 库引擎与 LIBNAME 语句配合使用。您只需使用 SASEDOC 引擎设置一个新的库名，并指定 ODS 文档中文件夹的路径。之后，该文件夹中的所有输出对象都将作为给定库名下的数据集可用。让我们看一个示例。我们将使用上一个示例中的图形路径（请注意，必须在开头包含文档位置，并从末尾删除输出对象名称）。

```
LIBNAME mylib SASEDOC
'work.mydoc\Reg#1\MODEL1#1\ObswiseStats#1\Weight#1';
```

现在我们已经设置好了库名，可以在想要的任何过程中使用它。

```
ODS HTML;

PROC PRINT DATA=mylib.fitplot(DOC_SEQNO=1);
RUN;

ODS HTML CLOSE;
```

我们还在上面指定了 DOC_SEQNO= 选项。在这种情况下不需要它，因为我们想要序列号为 1 的对象，但如果您想要仅按序列号不同的不同对象，这就是指定它的方法。图 8.8 显示了输出。

图 8.8: 使用 SASEDOC 库引擎访问数据

| 观察 | UpperCLMean | LowerCLMean | _INDEPVAR1 | PredictedValue | UpperCL | LowerCL | DepVar | 观察值 |
|---|---|---|---|---|---|---|---|---|
| 1 | 135.071 | 116.942 | 69.000 | 126.006 | 151.387 | 100.646 | 112.500 | 1.000 |
| 2 | 85.630 | 68.907 | 56.500 | 77.268 | 102.386 | 52.150 | 84.000 | 2.000 |
| 3 | 117.869 | 105.260 | 65.300 | 111.560 | 136.094 | 87.066 | 98.000 | 3.000 |
| 4 | 107.269 | 96.375 | 62.800 | 101.822 | 126.138 | 77.526 | 102.500 | 4.000 |
| 5 | 110.141 | 98.982 | 63.500 | 104.562 | 128.895 | 80.228 | 102.500 | 5.000 |
| 6 | 88.108 | 72.667 | 57.300 | 80.388 | 105.299 | 55.476 | 83.000 | 6.000 |
| 7 | 96.231 | 84.040 | 59.800 | 90.135 | 114.592 | 65.678 | 84.500 | 7.000 |
| 8 | 106.099 | 95.226 | 62.500 | 100.662 | 124.964 | 76.361 | 112.500 | 8.000 |
| 9 | 106.099 | 95.226 | 62.500 | 100.662 | 124.964 | 76.361 | 84.000 | 9.000 |
| 10 | 93.552 | 80.479 | 59.000 | 87.016 | 111.587 | 62.445 | 99.500 | 10.000 |
| 11 | 79.182 | 43.804 | 51.300 | 56.993 | 84.103 | 29.883 | 50.500 | 11.000 |
| 12 | 113.520 | 101.842 | 64.300 | 107.681 | 132.075 | 83.286 | 90.000 | 12.000 |
| 13 | 85.017 | 67.960 | 56.300 | 76.488 | 101.662 | 51.315 | 77.000 | 13.000 |
| 14 | 123.335 | 109.182 | 66.500 | 116.259 | 140.978 | 91.539 | 112.000 | 14.000 |
| 15 | 149.545 | 125.861 | 72.000 | 137.703 | 164.184 | 111.223 | 150.000 | 15.000 |
| 16 | 115.690 | 103.571 | 64.800 | 109.630 | 134.078 | 85.182 | 128.000 | 16.000 |
| 17 | 125.645 | 110.771 | 67.000 | 118.208 | 143.034 | 93.383 | 133.000 | 17.000 |
| 18 | 88.755 | 73.600 | 57.500 | 81.167 | 106.032 | 56.303 | 85.000 | 18.000 |
| 19 | 123.335 | 109.182 | 66.500 | 116.259 | 140.978 | 91.539 | 112.000 | 19.000 |

## 将纯文本对象插入文档

通常，对象是使用 SAS 过程输入到 ODS 文档中的，但还有一种方法是使用 PROC DOCUMENT 的 IMPORT TO 语句。IMPORT TO 语句采用 TEXTFILE= 选项，该选项接受文件名或 fileref。然后将此文本文件导入文档，并可以像任何其他输出对象一样进行回放。下面是一个示例。首先，我们需要一个要导入的文本文件。我们将以下内容保存在一个文件中。

> 从未犯过错误的人从未尝试过任何新事物。
> -- 阿尔伯特·爱因斯坦

现在可以按如下方式将此文本文件导入文档。

```
PROC DOCUMENT NAME=mydoc(WRITE);
IMPORT TEXTFILE='einstein.txt' TO einstein;
RUN;
```

如果列出文档的内容，将看到新对象。





```
PROC DOCUMENT NAME=myodoc;
LIST;
RUN;
```

以下是清单。

Listing of: \Work.Mydoc\
Order by: Insertion
Number of levels: 1

| Obs | 路径 | 类型 |
| --- | --- | --- |
| 1 | einstein#1 | 批处理 |

我们也可以将其重播到目标。

```
ODS HTML;
PROC DOCUMENT NAME=myodoc;
REPLAY;
RUN;
ODS HTML CLOSE;
```

图 8.9 显示了输出的样子。

## 图 8.9: 从 ODS 文档重播纯文本输出

![](img/04d1444625f83101f990f6a952c7f087_172_0.png)

## 使用 CALL EXECUTE 操作文档

此技巧既关乎 CALL EXECUTE 函数，也关乎文档，但它演示了一种以更自动化方式处理文档的方法。在此技巧中，我们将捕获 PROC DOCUMENT 的 LIST 语句的内容，并使用 DATA 步遍历它。在 DATA 步中，我们可以使用 CALL EXECUTE 对文档中的每个路径进行操作。这听起来比实际更简单，但需要几个步骤，因此让我们来看一些代码。

下面的代码执行上述步骤。文档中为每个路径调用的宏将从输出对象中剥除所有标题、脚注、注释和分页符。

```
/* create a document */
ODS HTML FILE='before.html';
ODS DOCUMENT NAME=mydoc(WRITE);
PROC CONTENTS DATA=sashelp.class;
RUN;
PROC MEANS DATA=sashelp.class;
VAR height weight;
RUN;
ODS DOCUMENT CLOSE;
ODS HTML CLOSE;
```

```
/* list the contents of the document to a data set */
PROC DOCUMENT NAME=mydoc;
ODS OUTPUT properties=doclist;
LIST / LEVELS=ALL;
RUN;
```

```
/* strip all notes, titles, and page breaks */
/*%macro strip_obj( docname, path );*/
PROC DOCUMENT NAME=&docname;
OBBNOTE &path;
OBANOTE &path;
OBTITLE &path;
OBSTITLE &path;
OBFOOTN &path;
OBPAGE &path / DELETE;
OBPAGE &path / AFTER DELETE;
RUN;
```

%mend strip_titles;

/* loop over data and call macro on each path */
DATA _NULL_;
SET doclist;
IF type ~= 'Dir' THEN
CALL EXECUTE("%strip_obj( mydoc, ' || path || ')");
RUN;
```

```
/* replay the document */
ODS HTML FILE='after.html';
PROC DOCUMENT NAME=mydoc;
REPLAY;

RUN;
ODS HTML CLOSE;
```

图 8.10 显示了在使用 CALL EXECUTE 处理文档之前的输出。

## 图 8.10: 剥除标题、注释和分页符之前的报告

### SAS 系统
### CONTENTS 过程

| 数据集名称 | SASHELP.CLASS | 观测数 | 19 |
|---|---|---|---|
| 成员类型 | DATA | 变量数 | 5 |
| 引擎 | V9 | 索引数 | 0 |
| 创建时间 | 06/19/2013 19:29:13 | 观测长度 | 40 |
| 上次修改时间 | 06/19/2013 19:29:13 | 已删除观测数 | 0 |
| 保护 | | 压缩 | NO |
| 数据集类型 | | 已排序 | NO |
| 标签 | Student Data | | |
| 数据表示 | WINDOWS_32 | | |
| 编码 | utf-8 ASCII (ANSI) | | |

### 引擎/主机相关信息

| 数据集页大小 | 65536 |
|---|---|
| 数据集页数 | 1 |
| 第一个数据页 | 1 |
| 每页最大观测数 | 1632 |
| 第一个数据页中的观测数 | 19 |
| 数据集修复次数 | 0 |
| ExtendObsCounter | YES |
| 文件名 | C:\SAS\sasuser\v94\...\sashelp\class.sas7bdat |
| 创建版本 | 9.0401M0 |
| 创建主机 | NET_SRV |

### 变量及其属性的字母列表

| # | 变量 | 类型 | 长度 |
|---|---|---|---|
| 3 | Age | Num | 8 |
| 4 | Height | Num | 8 |
| 1 | Name | Char | 8 |
| 2 | Sex | Char | 1 |
| 6 | Weight | Num | 8 |

### SAS 系统
### MEANS 过程

| 变量 | N | 均值 | 标准差 | 最小值 | 最大值 |
|---|---|---|---|---|---|
| Height | 19 | 62.3368421 | 5.1270752 | 51.0000000 | 72.0000000 |
| Weight | 19 | 100.2631579 | 22.7736336 | 50.0000000 | 150.0000000 |

图 8.11 显示了之后的输出。请注意，所有标题和分页符都已消失。

## 图 8.11: 使用 CALL EXECUTE 剥除标题、注释和分页符后的报告

| 数据集名称 | SASHELP.CLASS | 观测数 | 19 |
|---|---|---|---|
| 成员类型 | DATA | 变量数 | 5 |
| 引擎 | V9 | 索引数 | 0 |
| 创建时间 | 06/19/2013 19:29:13 | 观测长度 | 40 |
| 上次修改时间 | 06/19/2013 19:29:13 | 已删除观测数 | 0 |
| 保护 | | 压缩 | NO |
| 数据集类型 | | 已排序 | NO |
| 标签 | Student Data | | |
| 数据表示 | WINDOWS_32 | | |
| 编码 | wlatin1 ASCII (ANSI) | | |

### 引擎/主机相关信息

| 引擎/主机相关信息 | |
|---|---|
| 数据集页大小 | 65536 |
| 数据集页数 | 1 |
| 第一个数据页 | 1 |
| 每页最大观测数 | 1632 |
| 第一个数据页中的观测数 | 19 |
| 数据集修复次数 | 0 |
| ExtendObsCounter | YES |
| 文件名 | C:\SAS\...\sashelp\class.sas7bdat |
| 创建版本 | 9.0401M0 |
| 创建主机 | X64_SRV |

### 变量及其属性的字母列表

| 变量及其属性的字母列表 | | | |
|---|---|---|---|
| # | 变量 | 类型 | 长度 |
| 3 | Age | Num | 8 |
| 4 | Height | Num | 8 |
| 1 | Name | Char | 8 |
| 2 | Sex | Char | 1 |
| 5 | Weight | Num | 8 |

| 变量 | N | 均值 | 标准差 | 最小值 | 最大值 |
|---|---|---|---|---|---|
| Height | 19 | 62.3368421 | 5.1270752 | 51.3000000 | 72.0000000 |
| Weight | 19 | 100.0263158 | 22.7733936 | 50.5000000 | 150.0000000 |

# 索引

## 符号

^ 符号 27–28

## A

- 直接访问文档输出对象中的数据 137–138
- 操作，在文档窗口中记录 128
- 临时表，使用报告编写界面 38–40
- 添加
  - 背景图像 103–105
  - 向 ODS HTML 添加 JavaScript 效果 84–85
  - 向 PDF 文档添加元数据 106–107
  - 水印效果 103–105
- 创建汇总报告 130–131
- ANCHOR= 选项 67
- 属性 92–93
  - 另请参阅特定属性
- AUTHOR= 选项 107

## B

- 背景效果
  - 在表格上使用背景图像 58–59
  - 使用渐变背景 88–89
- 背景图像
  - 添加 103–105
  - 在表格上使用 58–59
- BACKGROUNDIMAGE 属性 88
- BITMAP_MODE 子选项，OPTIONS 语句 92
- 位图
  - 创建表格的位图 105–106
  - 内联 92
- 空行，在 PRINT 过程中控制 31–33
- 生成文本块 40–42
- BODY= 选项 80
- BORDERCOLLAPSE 属性 54
- 边框和填充
  - 关于 52
  - BORDERCOLLAPSE 属性 54
  - BORDERSPACING 属性 54
  - CELLPADDING 属性 52–53
  - PADDING 属性 52–53
- BORDERSPACING 属性 54
- 生成项目符号列表 40–44

## C

- 使用 CALL EXECUTE 操作文档 140–142
- 层叠样式表 (CSS)
  - 在其中交替行颜色 56–57
  - 颜色模型 64–65
  - 创建样式 49–50
  - 显示文档对象模型 65–66
  - 生成外部 CSS 文件 75–76
  - 在其中按 BY 组设置样式 69–71
  - 从 CSS 导入 62
  - 引用 CSS 样式 62
  - 在其中基于媒体类型选择样式 63–64
  - 在其中为打印机目标设置全局字体 66–67
  - 指定多个 CSS 文件 78
  - 指定您自己的 CSS 文件 76–78
  - 使用 61
  - 在其中使用 ID 67–68
  - 在其中使用样式 100–102
- 在 TABULATE 过程中防止单元格合并 34–35, 123
- CELLPADDING 属性 52–53
- CELLSTYLE_AS 语句 37, 55–56
- 更改
  - 图表使用的图像格式 85–86
  - 页面方向 96–97
- 关闭所有 ODS 目标 6
- CMYK(...) 64
- CMYKA(...) 64
- CSS 中的颜色模型 64
- COLUMN 语句 36
- COLUMNS= 选项 95–96
- COLUMN_SPAN 39
- 比较 Excel 格式 111–112
- CONTENTS 过程 7, 9, 12, 38
- 控制
  - PRINT 过程中的空行 31–32
  - 单独控制边框 54–55
  - ODS (输出传递系统) 3–27
  - 分页符 96, 98–100
  - 手动控制工作表名称 119–120
- COUNT= 选项 32
- 创建
  - 汇总报告 130–131
  - 表格位图 105–106
  - 文本块 40–44
  - 项目符号列表 40–43
  - CSS 样式 49–50
  - 自定义目录 125-130
  - 文档片段 80
  - 外部 CSS 文件 75–76
  - 嵌套列表 41–42
  - 一次性表格 29–31
  - 输出数据集 17–18
  - 使用 Internet 服务生成输出 21–24
  - 样式示例 46–50
  - 安全 PDF 文档 108
  - REPORT 过程中的跨行 33–34
  - 样式 46–50
  - 使用 DATA_NULL_ 创建表格 35–37
- CSS (层叠样式表)
  - 在其中交替行颜色 65
  - 颜色模型 64–65
  - 创建样式 46–48
  - 显示文档对象模型 65–66
  - 生成外部 CSS 文件 75–76
  - 在其中按 BY 组设置样式 69–71
  - 从 CSS 导入 61
  - 引用 CSS 样式 62
  - 在其中基于媒体类型选择样式 63–64
  - 在其中为打印机目标设置全局字体 66–67
  - 指定多个 CSS 文件 78
  - 指定您自己的 CSS 文件 76–77
  - 使用 61–71
  - 在其中使用 ID 67–69
  - 在其中使用样式 100–102
- CSSSTYLE= 选项 62, 64, 70, 100-102
- 安装自定义字体 103
- 自定义报告结构 125–131

## D

- 数据，直接访问文档输出对象中的数据 137–138
- DATA 参数 39
- DATA= 选项 41
- DATA 步 16, 35-36, 140-142
- 使用 DATA_NULL_ 创建表格 35–37
- DEBUG 选项 23
- DELIMITER 选项 27
- 目标
  - 关闭所有 4–6
  - 交错 7–8
  - 查询打开的 16–17
  - 运行一个目标的多个实例 8–11





- 挂起 14-16
- 确定正确的样式元素 51-52
- 显示
    - 文档对象模型 65-66
    - 输出对象使用的动态变量 134-135
    - Excel 中的帮助 112
    - 输出对象信息 11-12
    - 对象使用的模板 133-134
- DOC_SEQNO= 选项 137-138
- 文档对象模型，显示 65-66
- DOCUMENT 过程
    - 关于 128
    - 显示输出对象使用的动态变量 134-135
    - 显示文档中对象使用的模板 133-134
    - IMPORT TO 语句 138-140
    - 将纯文本对象插入文档 138-140
    - LIST 语句 140-142
    - OBTEMPL 语句 133
    - 使用 CALL EXECUTE 对文档进行操作 140-142
    - REPLAY 语句 135-137
    - 回放期间交换模板 135-137
    - 使用链接创建自定义目录 128-130
    - WHERE 子句 131-132
- 文档记录器 128
- 文档
    - 另请参见 ODS 文档
    - 创建片段 80
    - 在前言中插入任意标记 80-82
    - 将纯文本对象插入文档中 138-140
    - 使用 CALL EXECUTE 对文档进行操作 140-142
    - PDF 106-110
    - 设置标题 78-79
    - 动态变量 133-137

## E

- EMAILHOST 选项 21-22
- 电子邮件输出 21-23
- EMAILSYS 选项 21-22
- END= 属性 30-31
- END 语句 41-43
- 转义字符 18
- Excel (Microsoft)
    - 另请参见 TAGSETS.EXCELXP
    - 关于 111
    - 比较格式 111-112
    - 手动控制工作表名称 119-120
    - 显示帮助 119-120
    - 格式 111-112, 113-114
    - 保留前导零 115-117
    - 防止 TABULATE 过程中的单元格合并 123
    - 在线标签集 123-124
    - 在工作表名称中使用 BY 组信息 120-121
    - 在其中使用图形输出 122
- 排除输出对象 12-14
- 将 ODS 输出导出为“字符”分隔值 27-28
- EXPRESSION(...) 函数 60-61
- 生成外部 CSS 文件 75-76
- 外部资源
    - 链接到您自己的自定义 JavaScript 84-85
    - 使用 82-85
    - Web 字体 82-83

## F

- FILE= 选项 78-80, 112
- FILE PRINT ODS 语句 35-37
- FILENAME 语句 21-22, 23-24
- FONTPATH 语句 103
- FONTREG 过程 103
- 安装自定义字体 103
- FORMAT_CELL 方法 39
- Excel 格式 111-112, 113-114
- 将输出发送到 FTP 服务器 23-24

## G

- 生成
    - 汇总报表 130-131
    - 表格位图 105-106
    - 文本块 40-44
    - 项目符号列表 40-44
    - CSS 样式 49-50
    - 自定义目录 125-127, 128-130
    - 文档片段 80
    - 外部 CSS 文件 75-76
    - 嵌套列表 41-43
    - 一次性表格 29-31
    - 输出数据集 17-18
    - 使用 Internet 服务生成的输出 21-24
    - 样式示例 46-47
    - 安全 PDF 文档 108
    - REPORT 过程中的跨行 33-34
    - 样式 48-49
    - 使用 DATA_NULL_ 的表格 35-37
- GIF 格式 86
- 在 CSS 中为打印机目标设置全局字体 66-67
- Google Fonts (网站) 82-83
- GOPTIONS 语句 86
- 渐变背景 88-89
- 在 Excel 中使用图形输出 122
- GRAPHICS 语句 86
- 更改图表使用的图像格式 85-86

## H

- HEADTEXT= 选项 81-82, 84-85
- 在 Excel 中显示帮助 112
- HSL(...) 65
- HSLA(...) 65
- HTML
    - 关于 112
    - 背景效果 86-89
    - 层叠样式表 (CSS) 75-78
    - 更改图表使用的图像格式 85-86
    - 创建文档片段 80
    - 生成外部 CSS 文件 75-76
    - 内联所有样式属性 92-93
    - 内联位图图像 92
    - 在文档前言中插入任意标记 80-82
    - 链接到自定义 JavaScript 84-85
    - ODS HTML5 技术 91-93
    - 保留空白 89-91
    - 设置文档标题 78-79
    - 指定 CSS 文件 76-78
    - 关闭内联 SVG 91-92
    - 在表格上使用背景图像 87-88
    - 使用外部资源 82-85
    - 使用渐变背景 88-89
    - 版本 73-75
    - Web 字体 82-83
- HTMLSTYLE= 属性 114

## I

- 在 CSS 中使用 ID 67-69
- 图像
    - 添加到背景 103-105
    - 位图 92, 105-106
    - 更改图表使用的格式 85-86
    - 在表格上使用背景图像 87-88
- IMPORT TO 语句，DOCUMENT 过程 138-140
- 从 CSS 导入 CSS 62
- 内联函数的一般语法 18-19
- 向报表添加内联样式 19-20
- 关闭内联 SVG 91-92
- 内联
    - 所有样式属性 92-93
    - 位图图像 92
- 插入
    - 在文档前言中插入任意标记 80-82
    - 将纯文本对象插入文档 138-140
    - 特殊字符 20-21
- 安装自定义字体 103
- 交错 ODS 目标 7-8
- 使用 Internet 服务生成输出 21-24
- ITEM 语句 41-43

## J

- 链接到您自己的自定义 JavaScript 84-85
- jQuery 插件 84-85

## K

- KEYWORDS= 选项 107

## L

- LABEL 选项，ODS TRACE ON 语句 11-12
- 保留前导零 115-116
- 链接
    - 使用链接创建汇总报表 130-131
    - 使用链接创建自定义目录 128-130
    - 链接到您自己的自定义 JavaScript 84-85
- LIST 语句，DOCUMENT 过程 140-142

## M

- 在文档前言中插入标记 80-82
- 向 PDF 文档添加元数据 106-107
- Microsoft Excel
    - 另请参见 Excel (Microsoft)
- 无布局的多列输出 95-96

## N

- 创建嵌套列表 41-43
- FILE= 选项的 NO_BOTTOM_MATTER= 子选项 80
- TABULATE 过程的 NOCELLMERGE 选项 34, 123
- FILE= 选项的 NO_TOP_MATTER= 子选项 80
- NOWRAP 值 89-90

## O

- OBTEMPL 语句，DOCUMENT 过程 133
- ODS (输出传递系统) 133
    - 另请参见特定主题
    - 控制 3-16
    - 创建输出数据集 17
    - 显示输出对象信息 11-12
    - 电子邮件输出 21-23
    - 排除输出对象 12-14
    - 将 ODS 输出导出为“字符”分隔值 27-28
    - 使用 Internet 服务生成输出 21-24
    - 插入特殊字符 20-21
    - 交错 ODS 目标 7-8
    - ODS CLOSE 语句 6
    - ODS 路径宏变量 24-26
    - ODS 三明治 4-5
    - ODS_ALL_CLOSE 语句 6-7
    - 查询打开的 ODS 目标信息 16-17
    - 运行多个 ODS 目标 8-11
    - 选择输出对象 12-14
    - 将输出发送到 FTP 服务器 23-24
    - 设置输出文件的默认路径 26
    - 挂起 ODS 目标 14-16
    - 使用 ODS 内联函数和格式 18-21
- ODS CLOSE 语句 6
- ODS 目标
    - 关闭所有 6-7
    - 交错 7-8
    - 查询打开的 16-17
    - 运行一个的多个实例 8-11
    - 挂起 14-16
- ODS 文档
    - 关于 125
    - 直接访问文档输出对象中的数据 137-138
    - 创建汇总报表 130-131
    - 创建自定义目录 125-127, 128-130
    - 自定义报表结构 125-131
    - 显示输出对象使用的动态变量 134-135
    - 显示对象使用的模板 133-134
    - 动态变量 133-137
    - 将纯文本对象插入文档 138-140
    - 使用 CALL EXECUTE 对文档进行操作 140-142
    - 在 Documents 窗口中记录操作 128
    - 回放期间交换模板 135-137
    - 模板 133-137
    - 在其中使用 WHERE 子句 131-132
- ODS DOM 67
- ODS EXCLUDE ALL; 命令 14
- ODS EXCLUDE NONE; 命令 14
- ODS EXCLUDE 语句 12-14, 14-16
- ODS HTML CLOSE; 命令 4
- ODS HTML; 命令 4, 67, 100-102
- ODS HTML CSSSTYLE= 选项 68-69
- ODS HTML 语句 70-71, 78
- ODS HTML3 74
- ODS HTML4 74
- ODS HTML5
    - 关于 74
    - 内联所有样式属性 92-93
    - 内联位图图像 92
    - 技术 91-93
    - 关闭内联 SVG 91-92
- ODS LISTING CLOSE; 命令 4-5
- ODS LISTING; 命令 4-5
- ODS 路径宏变量 24-26
- ODS PATH 语句 24-26
- ODS PDF EXCLUDE ALL; 命令 14
- ODS PDF EXCLUDE NONE; 命令 14
- ODS PDF 语句 96-97, 100-105
- ODS PRINTER 目标 105
- ODS 三明治 4-5
- ODS SELECT ALL; 命令 14
- ODS SELECT NONE; 命令 14
- ODS SELECT 语句 12-14, 14-16
- ODS TRACE 17
- ODS TRACE DOM 语句 66-67
- ODS TRACE ON 语句 11-14, 66
- ODS_ALL_CLOSE; 语句 6-7
- ODSLIST 过程 40-43, 43-44
- ODSTABLE 过程 29-31, 35-37, 60
- ODSTEXT 过程 43-44
- 创建一次性表格 29-31
- 在线标签集 123-124
- 使用 CALL EXECUTE 对文档进行操作 140-142
- 选项
    - 另请参见特定选项
    - OPTIONS PDFPASSWORD= 选项 108
    - OPTIONS PDFSECURITY= 选项 108
    - OPTIONS 语句 91-92, 96-97, 105-106, 112
- 页面方向 96-98
- 输出
    - 电子邮件 21-23
    - 导出为“字符”分隔值 27-28
    - 使用 Internet 服务生成 21-24
    - 发送到 FTP 服务器 23-24
- 创建输出数据集 17-18
- 输出传递系统
    - 另请参见 ODS (输出传递系统)
- 设置输出文件的默认路径 26
- 输出对象
    - 显示 11-12





- 排除 12-14
- 选择 12-14

## P

- 填充
- 另请参阅 边框和填充
- PADDING 属性 52-53
- 控制分页 96, 98-100
- 更改页面方向 96-97
- PATH= 选项 26
- PDF 文档
  - 向其中添加元数据 106-107
  - 创建受保护的 108
  - 指定初始页面视图 109-110
- PDF ESCAPECHAR 语句 18
- PDF PASSWORD= 选项 108
- PDFPAGEVIEW= 选项 109-110
- PDFSECURITY= 选项 108
- 将纯文本对象插入到文档中 138-140
- PNG 格式 86
- PRE.NOWRAP 值 89-91
- 保留
  - 前导零 115-117
  - 空白 89-91
- 防止 TABULATE 过程中的单元格合并 34-35, 123
- PRINT 过程
  - 向 ODS HTML 添加 JavaScript 效果 84-85
  - 控制其中的空白行 31-33
  - 使用它创建一次性表格 29
  - 保留空白 89-91
  - 使用 Excel 格式 113
  - 在 CSS 中使用 IDS 68-69
- PRINTERPATH= 选项，OPTIONS 语句 105-106
- 打印机
  - 添加背景图像 103-105
  - 向 PDF 文档添加元数据 106-107
  - 添加水印效果 103-105
  - 创建表格的位图 105-106
  - 创建受保护的 PDF 文档 108
  - 安装自定义字体 103
  - 无布局的多列输出 95-96
  - 方向 96-97
  - 分页 96, 98-100
  - 指定初始 PDF 页面视图 109-110
  - ODS PDF 中的样式 100-105
  - 使用基于 CSS 的样式 100-102
- 过程
  - 另请参阅 特定过程

## Q

- PROCLABEL= 选项 125
- PROMPT 选项 24
- 查询打开的 ODS 目标信息 16-17

## R

- 在“文档”窗口中记录操作 128
- 重放期间交换模板 135-137
- REPLAY 语句，DOCUMENT 过程 135-137
- REPORT 过程
  - 更改其中的行颜色 57
  - 使用它创建一次性表格 29
  - 在其中创建跨行 33-34
  - SPANROWS 选项 33-34
  - 使用 Excel 格式 113-114
  - 在 CSS 中使用 IDS 68-69
- 报告编写界面，使用临时表格 38-40
- 报告
  - 汇总 130-131
  - 自定义结构 125-131
- RESOLVE(...) 函数 59-60
- RGB(...) 64-65
- RGBA(...) 58-59
- RGBA 颜色 82-83
- Roboto 字体 82-83
- ROW_SPAN 52
- 运行一个目标的多个实例 8-11

## S

- SAS 9.4 Output Delivery System 用户指南 1
- SAS 系统选项：参考 108
- SASEDOC 库库名 137-138
- SASHELP.VDEST 数据集视图 16
- 选择
  - 输出对象 12-14
  - 在 CSS 中基于媒体类型选择样式 63-64
- 将输出发送到 FTP 服务器 23-24
- 设置
  - 输出文件的默认路径 26
  - 文档标题 89-99
  - 在 CSS 中为打印机目标设置全局字体 66-67
- SHEET_INTERVAL= 选项 119, 120-121
- SHEET_NAME= 选项 119
- 在 REPORT 过程中创建跨行 33-34
- SPANROWS 选项，REPORT 过程 33-34

## T

- 插入特殊字符 20-21
- 指定
  - 初始 PDF 页面视图 109-110
  - 多个 CSS 文件 78
  - 你自己的 CSS 文件 76-78
- START= 属性 30-31
- STARTPAGE= 选项 98-100
- 样式
  - 高级交通灯功能 59-61
  - 交替表格行颜色 56-58
  - BORDERCOLLAPSE 属性 54
  - 边框 52-55
  - BORDERSPACING 属性 54
  - CELLPADDING 属性 52-53
  - 单独控制边框 54-55
  - 创建 48-49
  - 创建 CSS 49-50
  - CSS 61-71
  - CSS 颜色模型 64-65
  - 确定要使用的正确样式元素 51-52
  - 显示文档对象模型 65-66
  - 生成示例 46-47
  - 在 CSS 中按 BY 组设置样式 69-71
  - 从 CSS 导入 CSS 62
  - 在 ODS PDF 中 100-105
  - 填充 52-55
  - PADDING 属性 52-53
  - 引用 CSS 样式 62
  - RGBA 颜色 58-59
  - 在 CSS 中基于媒体类型选择 63-64
  - 在 CSS 中为打印机目标设置全局字体 66-67
  - 使用基于 CSS 的 100-102
  - 在 CSS 中使用 ID 67-69
- STYLE= 选项 32-33, 104
- STYLE_ATTR 参数 39
- STYLE_ELEM 参数 39
- STYLESHEET= 选项 75-76, 76-78
- 设置基于模板的表格样式 37-38
- SUBJECT= 选项 106-107
- 挂起 ODS 目标 14-16
- SVG_MODE 子选项，OPTIONS 语句 91-92
- 重放期间交换模板 135-137
- SYMGET(...) 函数 59-60
- %SYSGET 宏 103
- SYSOODSPATH 宏变量 24-26
- 目录 125-127, 128-130

- tablecloth jQuery 插件 84-85

- 表格
  - 使用报告编写界面的临时表格 38-40
  - 交替行颜色 56-58
  - 控制 PRINT 过程中的空白行 31-33
  - 创建其位图 105-106
  - 创建一次性表格 29-31
  - 在 REPORT 过程中创建跨行 33-34
  - 使用 DATA_NULL_ 创建 35-37
  - 防止 TABULATE 过程中的单元格合并 34-35
  - 设置基于模板的样式 37-38
  - 在其中使用背景图像 87-88

- TABULATE 过程
  - NOCELLMERGE 选项 34-35, 123
  - 防止其中的单元格合并 34-35, 123-124

- TAGGATTR= 属性 113, 115, 117-118

- 标记集 123-124

- TAGSETS.CSV 目标 27-28, 112

- TAGSETS.EXCELXP
  - 关于 112, 123
  - 手动控制工作表名称 119-120
  - 显示帮助 112
  - 保留前导零 115-116
  - 防止 TABULATE 过程中的单元格合并 123
  - 使用 113-114
  - 在工作表名称中使用 BY 组信息 120-121
  - 在其中使用 Excel 公式 117-119
  - 在 Excel 中使用图形输出 122

- TAGSETS.MSOFFICE2K
  - 关于 112, 113-114
  - 保留前导零 115-116
  - 在 Excel 中使用图形输出 123-124

- TAGSETS.MSOFFICE2K_X 123-124

- TAGSETS.STYLE_POPUP 目标 51-52

- TEMPLATE 过程
  - 关于 29, 35
  - 将填充应用于单元格 53
  - 创建 CSS 样式 49-50
  - 创建样式 48-49
  - CSS 颜色模型 64-65
  - 显示文档对象模型 65-66

- 基于模板的表格，设置样式 37-38

- 模板
  - 显示对象使用的模板 133-134
  - 重放期间交换 135-136

- 文本块 40-41

- TEXTFILE= 选项 138-140

- TITLE= 选项 107

- TITLE= 子选项，FILE 选项 21-22

- 交通灯 59-61

- 关闭内联 SVG 91-92

## V

- 变量，动态 133-137

## W

- 水印效果 103-105
- 利用 Web 字体 82-83
- 在文档中使用 WHERE 子句 131-132
- 保留空白 89-91
- WHITESPACE 属性 89-91
- WRITE 访问方法 129

## Contents

- 1. 关于本书
- 2. 关于作者
- 3. 致谢
- 4. 第 1 章：简介
- 5. 第 2 章：常规提示

- 1. 控制 ODS 输出
  - 1. ODS 三明治
  - 2. 始终使用 ODS CLOSE
  - 3. 一次关闭所有 ODS 目标
  - 4. 交错 ODS 目标
  - 5. 运行一个目标的多个实例
  - 6. 显示输出对象信息
  - 7. 选择和排除输出对象
  - 8. 挂起 ODS 目标
- 2. 查询打开的 ODS 目标信息
- 3. 创建输出数据集
- 4. 使用 ODS 内联函数和格式
  - 1. 插入特殊字符
- 5. 使用 Internet 服务生成输出
  - 1. 电子邮件输出
  - 2. 将输出发送到 FTP 服务器
- 6. ODS 路径宏变量
- 7. 设置输出文件的默认路径
- 8. 将 ODS 输出导出为“字符”分隔值

- 6. 第 3 章：表格和文本提示
- 1. 过程特定的表格功能
- 2. 创建一次性表格
- 3. 控制 PROC PRINT 中的空白行
- 4. 在 PROC REPORT 中创建跨行
- 5. 防止 PROC TABULATE 中的单元格合并
- 6. 使用 DATA_NULL_ 创建表格
- 7. 一次设置所有基于模板的表格样式
- 8. 使用报告编写界面的临时表格
- 9. 生成项目符号列表和文本块
- 10. 创建项目符号列表
- 11. 创建嵌套列表
- 12. 创建文本块

## 7. 第 4 章：样式提示

- 1. 从基础入门
  - 1. 生成所有样式的示例
  - 2. 创建简单样式
  - 3. 创建简单 CSS 样式
  - 4. 确定要使用的正确样式元素
- 2. 处理边框和填充
  - 1. 使用 CELLPADDING 与 PADDING
  - 2. 什么是 BORDERSPACING 和 BORDERCOLLAPSE?
  - 3. 单独控制边框
- 3. 交替表格行颜色
- 4. 使用 RGBA 颜色
- 5. 高级交通灯功能
- 6. 使用 CSS
  - 1. 引用 CSS 样式
  - 2. 从 CSS 导入 CSS
  - 3. 在 CSS 中基于媒体类型的样式选择
  - 4. CSS 颜色模型
  - 5. 显示 ODS 的文档对象模型
  - 6. 在 CSS 中为打印机目标设置全局字体
  - 7. 在 CSS 中使用 ID
  - 8. 在 CSS 中按 BY 组设置样式

## 8. 第 5 章：HTML 提示

- 1. HTML3 与 HTML4 与 HTML5
  - 1. ODS HTML 3
  - 2. ODS HTML 4
  - 3. ODS HTML 5
- 2. 层叠样式表提示
  - 1. 生成外部 CSS 文件
  - 2. 指定你自己的 CSS 文件
  - 3. 指定多个 CSS 文件
- 3. 设置文档标题
- 4. 创建文档片段
- 5. 在文档前言中插入任意标记
- 6. 使用外部资源
  - 1. 利用 Web 字体
  - 2. 链接到你自己的自定义 JavaScript
- 7. 更改图表使用的图像格式
- 8. 背景效果
  - 1. 在表格上使用背景图像
  - 2. 使用渐变背景
- 9. 保留空白
- 10. ODS HTML5 技术
  - 1. 关闭内联 SVG





- 2. 内联位图图像
- 3. 内联所有样式属性

## 9. 第 6 章：打印机技巧

- 1. 无布局的多列输出
- 2. 分页和方向

  - 1. 更改页面方向
  - 2. 控制分页
  - 3. ODS PDF 中的样式

    - 1. 使用基于 CSS 的样式
    - 2. 安装自定义字体
    - 3. 添加背景图像和水印效果
    - 4. 创建表格的位图
    - 5. 向 PDF 文档添加元数据
    - 6. 创建安全的 PDF 文档
    - 7. 指定初始 PDF 页面视图

## 10. 第 7 章：Excel 技巧

- 1. 比较 ODS Excel 格式

  - 1. TAGSETS.EXCELXP
  - 2. TAGSETS.MSOFFICE2K
  - 3. HTML
  - 4. TAGSETS.CSV

- 2. 显示帮助
- 3. 使用 Excel 格式
- 4. 保留前导零

  - 1. 替代解决方案

- 5. TAGSETS.EXCELXP 技巧

  - 1. 在 TAGSETS.EXCELXP 中使用 Excel 公式
  - 2. 手动控制工作表名称
  - 3. 在工作表名称中使用 BY 组信息

- 6. 在 Excel 中使用图形输出
- 7. 在 PROC TABULATE 中防止单元格合并
- 8. 更多在线 Excel Tagsets

## 11. 第 8 章：ODS 文档技巧

- 1. 自定义报表结构

  - 1. 创建完全自定义的目录
  - 2. 在文档窗口中记录操作
  - 3. 使用链接创建自定义目录
  - 4. 使用链接创建汇总报表

- 2. 在文档中使用 WHERE 子句
- 3. 模板和动态变量

  - 1. 显示文档中对象使用的模板
  - 2. 显示输出对象使用的动态变量
  - 3. 回放期间交换模板
  - 4. 直接访问文档输出对象中的数据

- 5. 将纯文本对象插入文档
- 6. 使用 CALL EXECUTE 操作文档

## 12. 索引

