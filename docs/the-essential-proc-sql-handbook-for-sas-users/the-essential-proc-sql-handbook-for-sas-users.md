# SAS 用户必备 PROC SQL 手册


## 在线示例——本书示例触手可及

### 配套网站

你可以通过链接到本书的配套网站来访问本书的示例程序：support.sas.com/companionsites。选择书名以显示其配套网站，然后选择“示例代码”以显示本书所含的 SAS 程序。

### 匿名 FTP

你可以使用匿名 FTP 下载 ASCII 文件和二进制文件（传输格式的 SAS 数据集库）。要使用匿名 FTP，请连接到 FTP.SAS.COM，并在提示时输入以下响应：

```
Name (ftp.sas.com:user-id): anonymous
Password: <your e-mail address>
```

登录后，将一个或多个示例程序文件下载到你的本地目录：

```
get /pub/publications/A##### <your-local-filename>
(for ASCII files) or
get /pub/publications/B##### <your-local-filename>
(for binary files)
```

其中 ##### 是出现在书籍封面上的 5 位订单号。如果你需要所有可用示例文件的列表，请下载文件 /pub/publications/index。

### SASDOC-L 邮件列表服务

通过 SASDOC-L 邮件列表服务，你可以下载本书示例程序的 ASCII 文件。订阅 SASDOC-L 后，当一本新书的示例程序可用时，你还会收到通知。

要订阅 SASDOC-L，请向 LISTSERV@VM.SAS.COM 发送一封主题行为空白的电子邮件。邮件正文应为

```
SUBSCRIBE SASDOC-L <firstname lastname>
```

要下载某本书的文件，请将此消息发送至 SASDOC-L@VM.SAS.COM：

```
get A##### examples sasdoc-l
```

其中 ##### 是出现在书籍封面上的 5 位订单号。

### 意见或问题？

如果你对本书有意见或问题，可以通过 SAS 联系作者：

**邮寄：** SAS Institute Inc.  
SAS Press  
收件人：<作者姓名>  
SAS Campus Drive  
Cary, NC 27513

**电子邮件：** saspress@sas.com

**传真：** (919) 531-9439

请在通信中附上书名。

请参阅本书最后几页，了解可通过 **SAS Press** 获得的完整书目，或访问 support.sas.com/pubs。

## 专家评价

> “Katherine 针对整个行业对 SAS® 的需求，贡献了一本备受期待的参考书，从初学者到专家都能从中受益。她以娴熟的技巧将复杂的主题简化为分步格式，同时用易于理解的示例令我们满意。我发现她的方法恰当、直接，且易于理解。……我强烈推荐这部优秀的书稿用于培训以及使用 SAS。”
>
> **Greg H. Smith，OCP DBA**  
> **首席讲师——DBA 与 DA 课程**  
> **SAIT（南阿尔伯塔理工学院）**

> “第 6 章中关于 SQL 优化器以及在查询中使用索引的部分，完美地展示了一个分析人员通常难以理解（因而常被忽视）、但对编写高效代码至关重要的概念。本书清晰地阐述了优化器和索引主题，并提供了良好的查询示例以及如何解读 SAS® 日志……Katherine 在书中说明 PROC SQL 对 SAS 有多么强大和重要，以及在执行数据库任务时，它通常比使用其他 SAS 代码更高效。”
>
> *《SAS® 用户 PROC SQL 实用手册》是 SQL 程序员（从新手到专家）初次在 SAS 环境中工作时的理想参考书。这本书将成为我们数据质量组内 PROC SQL 的唯一来源参考书。*
>
> **Sean O'Neill**  
> **副总裁——数据质量管理**  
> **Citi Cards，信息业务**

> “我认为这本书非常有趣且富于教育意义。它的逻辑递进很适合作为教育教科书。我可能会把这本书加入课程，但肯定会推荐它作为我 DBA 课程的另一本参考教科书。”
>
> **Mark Perry，Oracle 数据库管理员**  
> **（DBA）课程协调人**  
> **南阿尔伯塔理工学院（SAIT）**




## 前言

本书旨在向使用特定数据库 SQL 并希望尝试使用 SAS 的程序员介绍 PROC SQL。对于已有 SAS 经验的读者，它是对强大 PROC SQL 工具包的介绍。书中提供了一些将 PROC SQL 语句与 SAS 过程和 DATA 步语句进行比较的示例。不过，重点是如何使用 PROC SQL 完成常见任务。

对于熟悉特定数据库 SQL 的读者，它温和地介绍了 SAS 所提供的灵活性。在单个 SAS 会话中，用户可以同时连接到多个数据库，发出查询，并享受 SAS 特有的额外灵活性和功能。尽管本书不涉及其他 SAS 过程和 Base SAS，但确实介绍了一些 PROC SQL 之外的 SAS 概念。

对于所有用户，书中都有 PROC SQL 每个特性的示例以及大量提示和技巧。书中对数据库概念的覆盖足够充分，因此你在使用 PROC SQL 访问存储在关系数据库中的表时不应有困难。书中提供了关于 SQL 直通功能和 SAS/ACCESS LIBNAME 引擎的信息。

书末提供了快速参考。在本节中，你将找到本书所介绍的每个主要概念和术语的关键细节，并附有页码引用。

## 技术说明

本书始终使用一组适用于一家小型虚构图书出版公司 Bluesky Publishing 的表及其数据。表名已用斜体表示，以便在书面段落中加以区分。表结构和数据的详细信息见附录 A，“Bluesky Publishing 表”。

在程序示例中，为便于阅读，添加了大写、缩进和空格。PROC SQL 语句不区分大小写；只有 SQL 语句中包含的引号字符串区分大小写。在 SQL 语句中，关键字、别名以及其他未由引号、括号或逗号等分隔符分隔的字符元素之间以及之后需要一个空格。为便于阅读而添加的额外空格不会影响 SQL 语句的执行。

为完整起见，示例中在适当位置包含了 PROC SQL、QUIT、LIBNAME 和 TITLE 语句。PROC SQL 语句调用 SQL 过程，随后每条以分号结尾的语句都会被执行。PROC SQL 保持活动状态，直到遇到 QUIT 语句。

LIBNAME 语句可以在 PROC SQL 语句之前或之后发出。除非被清除或发出另一个更改 libref 的 LIBNAME 语句，否则它将在整个 SAS 会话期间保持有效。TITLE 语句也可以在 PROC SQL 语句之前或之后发出，并持续有效直到被更改。

提供语法时，省略号（…）用于表示同一选项重复任意次数。单个竖线（|）用于分隔各项，每一项都是有效选项。可选子句在语句语法中用尖括号（<>）括起。

在本书使用的代码中，除非另有说明，SAS 会话开始时发出了以下 OPTIONS 语句，以控制本书中所示的 PROC SQL 输出。

```
OPTIONS linesize=256 nocenter nonumber stimer nodate;
```

本书中包含的所有 PROC SQL 语句均在 SAS 8 和 SAS 9 中运行过。SAS 9 中的测试在截至并包括 SAS 9.1.2（TS1M2）的所有版本中进行。SAS 9 中对 PROC SQL 的增强在第 8 章“SAS 9 中的 PROC SQL 增强”中概述。本书中的大多数 SQL 语句也可以在早期 SAS 版本（如 SAS 6 或 7）中运行。

# 第 1 章

# PROC SQL 简介

- 一点历史 2
- PROC SQL 语句 3
- 为什么要学习 PROC SQL？ 3
  - 适合你需求的报表 4
  - 创建的能力 4
  - 易于维护 5
  - 安全性 5
  - 数据完整性检查 6
  - 优化的性能 6
- 适应性 7
  - 变化环境中的灵活性 7
  - 表合并和笛卡尔积 7
  - 模糊逻辑 7
  - 基于存储数据构建的条件 8
  - 在 SAS 会话中操作数据库 8
  - 交互式和基于 Web 的应用程序 9
- 何时不使用 PROC SQL 9
- PROC SQL 的优势 10

## 一点历史

SQL 是一种强大、灵活、第四代子语言，能够通过少量简单语句实现复杂处理。因为 SQL 是一种非过程化语言，你只需指出期望的结果，而无需概述达到该结果所需的每个步骤。SQL 语句允许使用类英语语句对关系数据库系统进行完整的创建、维护和报表。

20 世纪 70 年代中期，结构化查询语言（SQL）由 IBM 位于加利福尼亚州圣何塞的研究人员开发，以支持一种新的关系数据库模型。1970 年 6 月，IBM 研究人员 E. F. Codd 博士在一篇题为“大型共享数据银行的关系数据模型”的论文中发表了他的数据管理数学理论。他的思想促成了一种新的数据存储结构形式的定义，即由行和列组成的表。关系数据库模型由此从表和表之间的关系中诞生。

SQL 旨在支持访问存储在关系数据库中的数据。它允许你创建、更改和删除表，以及修改或删除现有记录，或向表中添加新记录。

到 20 世纪 80 年代末和 90 年代初，每个数据库供应商都有自己的 SQL 版本。为了尽量减少不一致性并提供 SQL 语句的可移植性，美国国家标准学会（ANSI）制定了一套适用于该语言的国际标准。自 1986 年以来，ANSI 已发布若干标准，包括 SQL-89、SQL-92、SQL-99 和 SQL-2003。

每个后续 SQL 语言版本都会扩展功能。然而，SQL 语言的基础大多保持不变。例如，符合 ANSI SQL-92 标准的供应商也符合 SQL-99 核心功能标准。

SQL 的强大功能和易用性使其如今被用于数百种数据库产品。Oracle、Microsoft、Sybase 和 IBM 等公司在其数据库产品中大量依赖 SQL，无论操作系统如何。因此，如今任何从事数据库工作的人都必须精通 SQL。ANSI 标准产生了一组或多或少通用的语句，每个供应商都商定了其功能。然而，每种 SQL 方言中都能发现许多不同的思想和语法差异。

PROC SQL 在 SAS 8 中经历了重大变化，产生了一个更通用的过程，并且更贴近 ANSI SQL-92 标准。新版本通过 Base SAS 的元素扩展了 SQL 语言的功能。

## PROC SQL 语句

SQL 中大约有 40 条语句，可以分成几类。数据定义语言（DDL）语句（如 CREATE、ALTER 和 DROP）用于创建和维护关系数据库中的表以及索引和视图等其他对象。数据操纵语言（DML）语句（如 SELECT、INSERT、UPDATE 和 DELETE）用于检索和维护表数据行。最后一组语句 COMMIT、ROLLBACK、GRANT 和 REVOKE 都是数据控制语言（DCL）语句，专注于数据库安全。

本书重点介绍支持数据报表或选择以及表和视图创建与维护的 DDL 和 DML 语句。只需了解七条语句，你就能掌握 SQL 的强大功能。

## 为什么要学习 PROC SQL？

为什么要学习 PROC SQL，而不是继续使用 SAS 编程语言和标准过程？单条 SELECT 语句可以涵盖选择、操纵、合并、排序、汇总、过滤和报表过程，从而省去程序中的多个 SAS 过程和 DATA 步。

你会发现，可以将许多已经掌握的概念应用到 PROC SQL 中。无论是从数据集还是数据库中检索数据，SQL 过程都将一切视为由行和列组成的二维表。这类似于 SAS 数据集，其中观测是行，变量是列。

SQL 过程可以用单条 SQL 语句完成许多任务，而更传统的 SAS 解决方案可能涉及多个 SAS 过程和 DATA 步。

**提示：** 在 PROC SQL 中生成的表可以像数据集一样在 DATA 步中被引用。反之亦然；在 DATA 步中创建的数据集可以在 PROC SQL 中使用。

PROC SQL 允许你从 SAS 会话中修改和维护数据库中的表。修改现有记录、添加新记录和删除记录的语句都可以包含在 PROC SQL 语句中，并通过 SQL 直通功能或 LIBNAME 引擎应用。



SQL 语句的紧凑性使得在数据发生变化时能够快速更新程序代码。SQL 语句还可以包含宏变量，从而生成一个可以动态更新的通用程序。

## 适合您需求的报表

PROC SQL 查询无需调用任何其他过程即可生成汇总、排序的报表。SELECT 语句会自动生成打印输出，无需使用 PRINT 过程。SELECT 语句还能对结果集排序，无需调用 PROC SORT。

SAS 标准格式以及在 PROC FORMAT 中创建的用户自定义格式都可以在 SELECT 语句中应用。

可以为 SELECT 语句生成的报表指定输出传送系统（ODS）目标。使用 ODS 语句，单个 SELECT 语句可以生成多个格式化报表，例如 HTML 和 PDF 报表。还可以指定文档目标，从而提供灵活的输出选项，而无需重新执行查询。

TEMPLATE 过程可用于为报表创建自定义样式。其他 SAS 过程（如 PROC TABULATE 和 PROC REPORT）可以对 SQL 过程创建的表进行操作。

**提示：** 除非您指定 NOPRINT 选项，否则简单的 SELECT 语句会生成打印报表。作为 CREATE、ALTER 或 UPDATE 语句中子查询一部分的 SELECT 语句不会生成输出。在这些情况下，SELECT 语句返回的输出将用作 CREATE、ALTER 或 UPDATE 语句的输入。

## 创建的能力

PROC SQL 的 CREATE 语句可在 SAS 会话中创建数据库或本地 SAS 库中的表、视图和 SAS 数据集。在数据库中工作的用户需要具有适当的权限，才能在数据库中执行 CREATE 语句。新表可以在数据库中创建，也可以存储在本地 SAS 数据库中。

PROC SQL 中提供了若干用于创建表的选项。可以指定每一列和列修饰符，其方式与在 DATA 步中建立数据集中的空字段大致相同。不过，也可以使用现有表或数据集的结构作为模板来创建表，但保留一个空表。或者，CREATE 语句可以模仿 DATA 步的数据集创建过程，从现有表或数据集中同时获取结构和数据。

视图提供了选择性地允许用户查看一个或多个表和数据集中的列与行信息的能力。视图可以由复杂的 SELECT 语句生成，该语句从一个或多个表或数据集中检索信息。不过，您对视图发出的是一个简单的 SELECT 语句，由于每次查询视图时都会重新创建视图，因此检索到的是最新信息。视图的动态特性使其在报表应用程序中极具价值。

**提示：** 数据库中的大多数表创建都可以使用 PROC SQL 语句完成。如果需要额外的数据库特定语句，可以使用 SQL 直通功能将其直接传递给关系数据库管理系统（RDBMS）进行处理。只有具有适当数据库权限的用户才能成功提交 CREATE 语句。

## 易于维护

ALTER、INSERT、UPDATE、DROP 和 DELETE 等 PROC SQL 语句可用于向表中添加新数据以及修改或更新现有数据。在 SAS 会话中，具有适当数据库权限的用户可以维护数据库中的表以及存储在本地 SAS 库中的表和数据集。

可以直接使用 INSERT 语句向表中添加新行，也可以从任何活动库（包括数据库）中的一个或多个表或数据集中获取行。可以设置一个或多个条件，限制从其他来源获取的行。

在 PROC SQL 中，单个 UPDATE 语句即可将更改应用于表中的现有行，而无需创建新表或数据集。通过基于同一表或其他表中值的 WHERE 子句条件，可以限制 UPDATE 语句修改的行。此外，还可以轻松地将一个或多个其他数据集或表中的记录应用为更新。

还可以使用 ALTER 语句更改现有表和数据集，以包含额外的列并添加诸如标签或格式之类的列修饰符。在每种情况下，工作都是在现有表上完成的，无需创建新表或数据集。

## 安全性

将特殊关键字 USER 添加到 PROC SQL 的 INSERT 或 UPDATE 语句中，可用于将与该操作关联的用户 ID 存储在表中。此类语句可以由特定事件触发，在应用程序的后台执行，从而创建有效的审计表。还可以将 SAS 会话中收集的日期和其他信息添加到该条目中。

数据库安全性同样得到维护。用户必须具有适当的安全性，才能在数据库中创建表、视图和索引。只有具有适当数据库权限的用户才能成功提交 INSERT、UPDATE、ALTER 和 DELETE 语句。此外，只有对表具有读取权限的用户才能使用 SELECT 语句从这些表或基于这些表构建的视图中生成报表。

## 数据完整性检查

主键、外键、检查、唯一和非空等完整性约束既可以在创建表时添加，也可以稍后使用 ALTER 语句添加。一旦设置，它们会自动检查所有传入的数据值。

主键完整性约束在数据输入表的一个或多个列时检查重复值。外键完整性约束可防止数据输入到某个表的列中，除非该值已存在于另一个表中。这种形式的约束对于确保传入数据的每一行都具有有效的代码（例如州缩写）非常有用。

检查完整性约束可用于根据一个或多个条件检查所有传入数据。例如，它可用于将传入数据限制在特定日期范围内。NOT NULL 完整性约束可用于防止输入空值。

通过指定引用操作，外键约束可以轻松地同步两个表或数据集中共有的列值。当父表或引用表中的值被修改时，链接表或子表中的值会自动以相同方式修改。此外，可以设置该约束，使得当链接的父表中的值被删除时，子表中的值更改为缺失值。

## 优化的性能

PROC SQL 优化器会自动制定以尽可能高效的方式执行 SQL 语句的计划。可以构建索引以提供更好的查询性能。此外，还可以将指令作为语句选项添加到优化器中。

当表存储在一个或多个数据库以及本地 SAS 库中时，性能优化尤为重要。SQL 优化器会确定应将处理转移到数据库还是由 SAS 处理。诸如 SAS 9 中新增的 DBMASTER 之类的选项可协助优化器高效处理涉及位于不同数据库位置的表的查询。

## 适应性

## 变化环境中的灵活性

我们都知道如今公司的计算环境是多么不稳定。您的公司可能会决定使用 Sybase 而不是 DB2 来实现新的数据仓库。可能会引入新的软件包来从您的 Oracle 数据库生成报表。

如果您使用 SAS/ACCESS LIBNAME 语句连接到数据库，那么无论使用哪种数据库，唯一需要更改的就是建立数据库连接所需的 LIBNAME 连接字符串。

使用熟悉的 SAS 界面，您可以轻松创建新表并更新和检索数据。无需学习其他产品或界面，例如 Oracle SQL*Plus 或 ISQL。此外，使用 SQL 提取的信息可直接用于 SAS DATA 步或其他 SAS 过程中的进一步处理。

SAS PROC SQL 允许您应用标准的 SAS 输出格式和标签选项以及几乎所有 SAS 函数。事实上，如果您是 SAS 程序员，您对 SQL 语句的了解已经比大多数其他程序员更多了！

## 表合并与笛卡尔积

SQL 的优势之一在于它能够连接或合并两个或多个表，生成包含来自一个或多个表数据的结果集或新表。还可以从被连接表中的任何列构建条件。与 SAS 数据集合并不同，表无需按键变量预先排序或建立索引即可完成连接。使用 PROC SQL，过程会在同一步中对表进行排序和合并。

在 SQL 中有多种方法可以完成连接或合并。可以匹配两个或多个表中某一列中的公共值。不过，也可以生成所有表的所有行的所有组合构成的笛卡尔积。

还可以使用外连接来连接两个或多个表，外连接会检索出一个或两个表中不匹配的行以及唯一匹配的行。集合运算提供了基于交集、并集和例外运算的额外合并或连接功能。

## 模糊逻辑

可以将广泛的条件应用于 SQL 查询，从而限制查询检索或操作的行。然而，我们常常希望应用的条件无法使用 =、< 或 > 等数学运算符以简单的方式编写。




PROC SQL 的 WHERE 子句可以包含需要模糊逻辑或不精确匹配的条件。

模糊逻辑可以应用于 SQL 查询中的模式匹配标准。SAS 函数（如 `SCAN` 和 `CONTAINS`）允许我们解析字符串以包含各种字符。`LIKE` 操作符可以与通配符符号配合使用，将字符串匹配限制在列值中的特定位置。对于基于范围的条件，可以使用 `BETWEEN` 操作符来设定界限。

PROC SQL 还可以在查询的 WHERE 子句中包含 SAS `SOUNDEX` 函数。此函数将匹配那些听起来与给定值相似的列值。

## 基于存储数据构建的条件

子查询提供了一种计算或检索一个或多个值的能力，这些值随后被替换到 WHERE 子句中。从本质上讲，它们允许在查询运行时构建报告条件。子查询首先被执行，向主查询返回一个或多个值。

## 在 SAS 会话中操作数据库

SQL 过程的一个优势是它能够通过与数据库的连接（通过 SAS/ACCESS 和 SQL Pass-Through 设施）来建立连接。无论数据库位于何处，PROC SQL 语句都可以在 SAS 会话中以交互方式直接提交给数据库。例如，可以从客户端机器访问数据库服务器，或者数据库可以分布在多台机器之间。

此外，单个 SAS 会话可以支持到一个或多个数据库的多个连接，从而为数据仓库的提取、转换和加载过程及其他应用提供多源数据交付。SAS 过程和 DATA 步骤可以无缝组合数据库表和存储在本机 SAS 库中的数据集中。

## SQL Pass-Through 设施

SAS 更进一步，通过纳入从 SAS 会话内部生成并直接针对各种数据库系统执行 SQL 语句的能力，将此新工具推向了新的高度。SQL Pass-Through 设施使用户能够从数据库中检索信息并将其整合到 SAS 数据集中，所有这些操作都在熟悉的 SAS 环境中完成。

首先，特定于数据库的 `CONNECT` 语句打开与数据库的通信。然后，SAS 将 SQL 语句传递给数据库执行，并将结果返回到 SAS 会话。最后，`DISCONNECT` 语句关闭数据库连接。

## SAS/ACCESS LIBNAME 语句

从 SAS 8 开始，随着 LIBNAME 语句的增强，连接数据库变得更加容易。在使用 PROC SQL 和 SAS/ACCESS 时，导出和导入步骤被消除了。LIBNAME 语句提供了连接数据库的手段，这些表可以由 DATA 步骤或 PROC SQL 直接访问。此外，存储在本机 SAS 库中的数据集可以使用表之间共有的字段与存储在两个不同数据库系统中的表中的记录进行匹配。

LIBNAME 语句指定建立数据库连接所需的参数，并将该连接与一个库引用（libref）相关联。一旦分配，库引用可以作为两级名称的一部分在任何 SAS 过程或 DATA 步骤中使用。此外，视图可以存储嵌入的 LIBNAME 语句，使用户看不到数据库连接。

## 交互式和网络应用程序

互联网和内部网驱动的应用程序可以使用提供对表和数据集（无论是在本机 SAS 库中还是在数据库中）访问权限的 htSQL 输入文件来包含 SQL 语句。此外，通过交互式网页传递的参数可以轻松构建完整的 SQL 语句。

在 SAS/AF FRAME 入口和 webAF 中，对象可以通过使用 SQL 过程从本机 SAS 库或数据库中检索的数据来填充。通过 FRAME 对象传递的参数也可以用于设置 SQL 语句中使用的条件。

使用 SQL 查询从表或数据集中检索的值也可以轻松地使用 INTO 子句绑定到宏变量。这些变量可以传递给 FRAME 源代码或任何其他 SAS 程序中的宏程序。

## 何时不使用 PROC SQL

SQL 过程不直接读取或写入文本文件。它也不适合使用流内记录图像创建数据集。

SAS DATA 步骤提供了数据文件中常见的大量分隔符和其他格式选项。在将可能包含缺失值的文件（如电子表格）导入 SAS 时，它提供了更多的灵活性。SAS INPUT 语句还允许使用命名输入。

虽然 PROC SQL 的 INSERT 语句可用于向表或数据集中添加行，但每行都需要一个 VALUES 关键字，并且完整的记录必须用括号括起来。此外，所有字符和缺失变量必须用引号括起来。由于许多导入的文件充其量在字段之间有一个分隔符，INSERT 语句所需的额外语法会显著增加数据导入的工作量。

如果你试图将固定宽度的列数据导入 SAS，SAS DATA 步骤是你唯一的解决方案。PROC SQL 不允许在 INSERT 语句中使用位置列引用。

## PROC SQL 的优势

无论其功能如何，SQL 都是当今每个数据库的重要组成部分。它用于事务数据库，也用于支持数据Mining活动的数据仓库和数据集市。你在 SAS 中学习 PROC SQL 所投入的努力为你提供了一种可以在 SAS 以外的环境中使用的技能。完成本书后，你将准备好处理贵公司决定实施的任何数据库系统中的报告、表创建和维护工作。

![](img/7f8c1489153dfbbd285318e55a852e80_22_0.png)

# 第 2 章

# 使用 PROC SQL

- PROC SQL 概念 12
  - 表结构 12
  - PRIMARY KEY、FOREIGN KEY 及其他约束 13
- PROC SQL 与 SAS DATA Step 对比 20
- PROC SQL 命名约定 25
  - 保留字 25
- PROC SQL 注释 27
- LIBNAME 语句 28
- DESCRIBE 语句 30
- 使用数据库 31
  - SAS/ACCESS LIBNAME 语句 31
  - SQL Pass-Through 设施 33
- PROC SQL 选项 35
  - 在 PROC SQL 中使用 SAS 数据集选项 38
  - PROC SQL 用户的重要 SAS 系统选项 40
- PROC SQL 输出选项 41
  - ODS 目的地 42
  - 第三方格式化目的地 42

## PROC SQL 概念

SQL 语言的开发旨在允许对在关系数据模型中存储的表执行选择数据和插入新信息行等操作。关系数据模型最初由 Edgar F. Codd 博士描述（Codd, 1970）。它描述了定义数据库的组织结构和关系。

关系数据库使用表来存储信息，这些表可以通过键相互关联。关系数据库的一条严格规则是表中的每一行信息必须是唯一的。这通过每行的主键或唯一标识符要求来强制实施。

在 SAS 中，SQL 语句是 SQL 过程的一部分。PROC SQL 可用于使用 SAS/ACCESS 或 SQL Pass-Through 设施来操作数据库中的表。然而，PROC SQL 也可用于创建和维护表，以及从存储在本机 SAS 库中的表和数据集中进行报告。

### 表结构

表和 SAS 数据集具有相同的结构；两者都包含数据值和关于这些值的描述性信息。PROC SORT 语句可以应用于表或数据集；如果需要，排序后的结果可以保存。

**提示：** 无论使用表还是数据集，你指的是同一件事。两者都有结构、数据值以及关于这些值的描述性信息。

表包含与数据集观测值相同的行。每行包含一个或多个数据列或数据集变量。给定行中某列的值被称为字段。这等同于 SAS 观测变量值。为列分配一种数据类型，如字符型、数值型或日期型。数据类型决定表中每列允许的字段值。

**提示：** 当表中的新列被分配 DATE 数据类型时，插入该列的数据以对应内部日期的数值形式存储。内部日期在不同系统之间有所不同。在 SAS 中，日期存储为 1960 年 1 月 1 日与指定日期之间的天数。

如果你希望对列应用日期函数或在 SQL 语句中使用日期作为选择条件的一部分，必须声明列具有 DATE 数据类型。

在使用 PROC SQL 语句中的日期时，可以应用 SAS 输入格式（informats）和输出格式（formats）。但是，在针对 RDBMS 表提交的 SQL 查询中使用日期时必须小心。例如，在查询 Sybase 表时


你可能会使用“21JAN2004”这样的日期格式，而在 Oracle 中编写的查询则可能使用‘01-JAN-04’这样的格式。

**注意：** 如果日期中未包含世纪，系统将应用 SAS 或 RDBMS 的默认世纪。

Blue Sky Publishing 公司 *stock* 表中的三条记录或行显示在下表中。表中每行都定义了三个变量或列。第三行中 category 列的值或字段为 *arts*。

**表名：STOCK**

| ISBN | title | category |
|---|---|---|
| 1-7890-1072-1 | Decorative Arts | arts |
| 1-7890-2878-7 | The Ultimate Philosophy | arts |
| 1-7890-1256-2 | Democracy in America | arts |

*行*：第一行；*列*：ISBN/title/category；*字段*：category 值。

## 主键、外键及其他约束

约束是 PROC SQL 的一个重要方面，特别是在处理数据库表时。PRIMARY KEY（主键）和 FOREIGN KEY（外键）等约束用于促进表连接，而 FOREIGN KEY、CHECK 和 UNIQUE 约束则提供自动数据验证机制。这些约束在生产数据库和数据仓库中很常见。它们也常见于交互式应用中，用于检查用户输入的传入值，或提供用户可从中选择值的列表。

**提示：** 约束应当谨慎应用，因为它们对性能既有负面影响也有正面影响。例如，当添加 PRIMARY KEY 等约束时自动生成的索引可能会增强表连接和 WHERE 子句过滤器的处理速度。然而，每次修改数据值或向已应用约束的列输入新数据值时，都必须检查约束条件。对于非常大的表或具有许多约束的表，处理时间可能会有显著增加。

许多约束与表相关联，以强制执行修改现有数据和表列中传入数据值的特定规则。其他约束则防止你在先删除约束之前删除表。因此，约束的存在会影响在 PROC SQL 中发布的语句。

无论约束存储在哪里，都可以将其应用于在 PROC SQL 或其他语言中创建的表中的列。

提示：可以在创建表时指定约束，或者使用 PROC SQL 中的 ALTER 语句将其应用于现有表。或者，可以使用 PROC DATASETS。

SAS/ACCESS 和 SQL Pass-Through 设施用户：为了在数据库中为现有表添加约束，你必须拥有适当的权限。

### PRIMARY KEY 约束

主键是表中一组一个或多个列，它们共同在该表内唯一识别特定行。正是通过主键进行唯一识别的这一特性，将关系数据库与其他存储形式区分开来。

提示：主键列会自动创建索引。

一个表只允许一个 PRIMARY KEY 约束。一旦为主键分配了列，该列中的所有值必须是唯一的。可以将多个列一起指定为复合主键。在这种情况下，这些列中的值组合对于表中的每一行必须是唯一的。在下表中，客户编号唯一识别一个客户；因此，它被赋予了主键的角色。

提示：PRIMARY KEY 约束还阻止向该列插入空值。

表名：CLIENT

| clientno | company | phone |
|---|---|---|
| 1001 | University of Texas | 512-495-4370 |
| 2010 | Chicago State University | 312-756-7890 |
| 3007 | Heffers Booksellers | 01223-568568 |

![](img/7f8c1489153dfbbd285318e55a852e80_25_0.png)

但如果单个列不足以唯一识别表中的一行呢？在下表显示的 *orders* 表中，存储了 Blue Sky Publishing 公司的发票信息。你可能会根据表中的第一行认为发票编号是此表主键的良好选择。然而，接下来的三行具有相同的发票编号和订购日期。因为每张发票代表几个书籍订单，所以必须同时使用发票编号和产品代码才能唯一识别该表中的一行。这被称为复合主键。

表名：ORDERS

| invoice | prodcode | ord_date | clientno |
|---|---|---|---|
| 030207-01 | 300456 | 7-Feb-03 | 1001 |
| 030506-01 | 300680 | 6-May-03 | 1001 |
| 030506-01 | 400178 | 6-May-03 | 1001 |
| 030506-01 | 500120 | 6-May-03 | 1001 |

![](img/7f8c1489153dfbbd285318e55a852e80_26_0.png)

提示：在 SAS 版本 8 和 9 中，本节中讨论的每个约束都可以在 PROC SQL 内部构建。如果你使用的是早期版本的 SAS，CREATE INDEX 语句提供了创建约束的多个选项。有关 CREATE INDEX 语句的更多信息，请查阅你的 SAS 文档。

当你希望确保某列中不存在重复项时，PRIMARY KEY 约束可能非常有用。所有与 PRIMARY KEY 约束生效列中现有数据匹配的传入数据都将被拒绝。如果 PRIMARY KEY 约束构建在多个列上，所有与这些列组合匹配的传入数据都将被拒绝。

提示：在加载必须具有唯一值的大型数据文件时，利用 PRIMARY KEY 或 UNIQUE 约束。如果你不希望有额外的处理开销，可以在数据加载后删除 PRIMARY KEY 约束。

### FOREIGN KEY 约束

FOREIGN KEY 约束将表中的一个列链接到第二个引用表中的一个列。列的数据类型必须匹配，并且第二个表中的列必须已定义 PRIMARY KEY 约束。

提示：单个表可以定义多个 FOREIGN KEY 约束；然而，其中没有列可以同时也与 PRIMARY KEY 约束相关联。

考虑如何将 Blue Sky Publishing 公司的客户与其所有订单详细信息相关联。订单和客户信息存储在单独的表中，因此必须一起考虑这些表。如果我们在 orders 表和 customer 表中都包含公共值的列中识别出一个列，我们就可以在表之间建立关系。这种关系被称为连接，并将在后面讨论。

表名：ORDERS

| invoice | prodcode | clientno |
|---|---|---|
| 030207-01 | 300456 | 1001 |
| 030506-01 | 300680 | 1001 |
| 030506-01 | 400178 | 1001 |
| 030506-01 | 500120 | 1001 |

表名：CLIENT

| clientno | Company |
|---|---|
| 1001 | University of Texas |
| 2010 | Chicago State University |
| 3007 | Heffers Booksellers |
| 4008 | National University of Sydney |

![](img/7f8c1489153dfbbd285318e55a852e80_27_0.png)

请注意，orders 表具有一个不同于客户表的主键或唯一标识符。比较每个表中的 clientno 列。orders 表中的 clientno 列包含与客户表中 clientno 列通用的值。orders 表中的 clientno 列被称为外键，因为它与另一个表中的键值相关。这有点像拥有别人酒店房间的钥匙。如果你知道此人入住的酒店（表）和房间号（外键列），你就可以访问该房间。

**注意：** 通过外键关系链接的每个列的数据类型必须相同，以便在 SAS 中连接表。

一个表可以拥有多个外键，使其能够与多个表相关联。此外，一个列可以作为主键和外键的双重功能，如 client 表和 address 表中所示。这种类型的表关系在数据仓库中很常见，其中查找表用于描述主数据表中包含的各种代码。





表名：ORDERS

| 发票编号 | 产品代码 | 客户编号 |
|---|---|---|
| 030207-01 | 300456 | 1001 |
| 030506-01 | 300680 | 1001 |
| 030506-01 | 400178 | 1001 |
| 030506-01 | 500120 | 1001 |

表名：CLIENT

| 客户编号 | 公司名称 |
|---|---|
| 1001 | University of Texas |
| 2010 | Chicago State University |
| 3007 | Heffers Booksellers |
| 4008 | National University of Sydney |

![](img/7f8c1489153dfbbd285318e55a852e80_28_0.png)

表名：STOCK

| ISBN | 产品代码 |
|---|---|
| 1-7890-1072-1 | 300678 |
| 1-7890-2878-7 | 300456 |
| 1-7890-1256-2 | 300289 |
| 1-7890-5477-x | 300680 |

表名：ADDRESS

| 客户编号 | 地址 |
|---|---|
| 1001 | 6015 Pine Street |
| 2010 | 951 South King Drive |
| 3007 | 200 Trinity St. |
| 4008 | 6D Lor Ampas |

![](img/7f8c1489153dfbbd285318e55a852e80_28_1.png)

主键到外键的链接通常被称为父/子关系；除非在父表中存储了相应的值，否则子表的列中不能存在该值。

以下示例展示了创建两个表 *orders* 和 *stock* 的 SQL 语句。产品代码列（prodcode，即 stock 表中的主键约束）通过外键用于强制 orders 表中产品代码列的值。请注意，参与引用完整性约束的两个表中的列具有相同的数据类型。

```sql
CREATE table stock (
    ISBN char(13),
    title char(50),
    auth_fst char(10),
    auth_lst char(15),
    category char(20),
    reprint char(1),
    stock                 num,
    yrPubl                num,
    prodCode              char(6),
    price                 num,
constraint stock_pk primary key(prodcode)
);
CREATE table orders (
    prodCode          char(6),
    ord_date          date,
    quantity          num,
    totsale           num,
    currency          char(3),
    delcode           char(3),
    clientNo          num,
    invoice           char(10),
constraint prod_fk foreign key(prodcode) references stock
    on delete set null on update cascade
);
```

一旦建立了外键约束，输入到该列中的每个值都必须存在于引用表的链接列中。

**提示：** 若要查看如何通过主键-外键关系将列中的公共值链接起来，从而创建并填充一组表的示例，请参阅第 6 章“创建和管理表与视图”中的“将所有内容整合在一起”示例。

## 数据完整性

外键有助于在加载数据时确保数据完整性。某列的所有允许值都存储在单独的验证表中，该表通过外键关系与主表链接。*stock* 表充当 *orders* 表的验证表。通过建立在产品代码（prodcode）列上的外键关系，只能输入 *stock* 表中存在相应产品代码的订单。

**提示：** 向具有主键和外键链接的表中插入数据需要仔细考虑。通常，首先向包含控制外键的表中输入条目。例如，在 *orders* 表中输入某产品的条目之前，必须先在 *stock* 表中输入该产品的代码。有关创建表和插入数据的更多信息，请参阅第 6 章“创建和管理表与视图”。

外键常用于交互式应用程序中，允许用户从列表或菜单中选择选项。列表中的项目通常取自包含唯一条目以及与每个条目相关的描述性详情的验证表。与每本书相关的详细信息存储在 *stock* 表中。为了访问此信息，您需要在 *stock* 表和 *orders* 表之间创建一个连接。这确保了当报告中包含与库存相关的描述和其他信息时的一致性。它还能控制存储需求，因为主表仅存储与验证表条目匹配的代码，而不是与该条目相关的所有详细信息。

**提示：** 验证代码表非常适合交互式应用程序，因为下拉菜单可以用该表中的标签或代码进行填充。

在数据仓库中实现外键以建立事实表和维度表之间的关系。事实表存储测量数据，而维度表提供与存储在维度表中的代码相关的描述性详细信息。这里提到的验证代码表在数据仓库中即为维度表。

**提示：** 如果您使用数据仓库，可能听说过星型模式和雪花模式。这些是常用的模型，严重依赖于维度表和事实表之间的主键和外键关系。

### UNIQUE 约束

UNIQUE 约束强制要求列中的每个条目在该列内都是唯一的。主键约束默认也是 UNIQUE 约束。UNIQUE 约束可以应用于表中的单个列或多个列的组合。单个表可以定义多个 UNIQUE 约束。

**提示：** 主键和 UNIQUE 约束有什么区别？这两种约束都会自动生成索引并防止列或列组合中出现重复值。然而，一个表只能有一个主键，而允许任意数量的 UNIQUE 约束。UNIQUE 约束还允许列或列组合中存在单个 null 值，而主键约束则不允许。

在包含 null 或缺失值的列上创建 UNIQUE 约束会导致一种有趣的情况。在 SAS 系统中，数值型 null 值小于所有非 null 值；字符型 null 值由空格字符串指定。这些 null 值的每种表示形式仍然是一种形式的值。因此，具有 UNIQUE 约束的列将允许该列内有一个 null 值。

### CHECK 约束

CHECK 约束是用于验证传入值的标准。它类似于 SELECT 语句中的 WHERE 子句或 Base SAS 中的 IF 语句。

单个表中可以包含任意数量的 CHECK 约束。CHECK 约束可以引用表中的多个列。

值范围、值列表或值集都可以包含在 CHECK 约束中。将传入值与标准进行检查必须解析为 true。否则，SAS 日志中会发出约束违规警告。

CHECK 约束也可以应用于已加载数据行的现有表。在这种情况下，受影响列中存储的每个值都会进行检查，如果某个值不满足 CHECK 约束的标准，则应用约束将失败。

**提示：** CHECK 约束在加载数据时非常有用。它们提供了一种简单的方法来确认传入数据位于预期范围内。

### NOT NULL 约束

此约束防止向列中插入 null 值。它并不确保输入了该列的唯一值。单个表中可以定义任意数量的 NOT NULL 约束。然而，每个 NOT NULL 约束只能应用于单个列。它自动应用于被指定为主键或外键的列。

**提示：** NOT NULL 约束可以与其他约束（如 UNIQUE）组合使用。

## PROC SQL 与 SAS DATA 步

PROC SQL 完成了传统 SAS DATA 步和过程中的许多相同任务，通常用显著减少的语句和过程调用数量来实现。在某些情况下，使用 PROC SQL 也可以提高性能。

让我们先通过使用 PROC SQL 和 SAS DATA 步来完成一个相当简单的任务开始。在这个示例中，PROC SQL 用于生成蓝天出版公司（Bluesky Publishing Company）销售信息的报告。下面的示例程序展示了使用更传统的 DATA 和 PROC 步集合完成相同任务的过程。两组编程代码都合并两个数据集，创建一个新变量，计算汇总统计量，并打印有序的结果集。

```
TITLE1  "Sales Information by Product Code and Author";
TITLE2  "January 1, 2004 to May 31, 2004";

OPTIONS linesize=256 nocenter nonumber stimer nodate;

PROC SQL stimer;
```



```sas
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

SELECT stock.prodcode "Product Code" format=$15.,
       stock.auth_lst "Author" format=$15.,
       avg(orders.quantity) as mqty "Average Quantity"
              format=6.0,
       avg(stock.price) as mprice "Average Price"
              format=comma10.2,
       sum(orders.quantity*stock.price) as smprice
              "Quantity * Price" format=comma10.2
FROM   bluesky.orders, bluesky.stock
WHERE  orders.ord_date between '01JAN2004'd and
       '31MAY2004'd
       and stock.prodcode = orders.prodcode
GROUP BY stock.prodcode, stock.auth_lst
ORDER BY stock.auth_lst;
```

**按产品代码和作者统计的销售信息**

2004年1月1日至2004年5月31日

| 产品代码 | 作者 | 平均数量 | 平均价格 | 数量 * 价格 |
|---|---:|---:|---:|---:|
| 400345 | Barry | 25 | 86.00 | 2,150.00 |
| 200145 | Bishop | 700 | 56.25 | 39,375.00 |
| 200507 | Bole | 20 | 74.50 | 1,490.00 |
| 100890 | Clark | 260 | 69.00 | 17,940.00 |
| 100406 | Davis | 45 | 15.00 | 675.00 |
| 600125 | Dixon | 712 | 6.95 | 4,948.40 |
| 300456 | Johnson | 55 | 9.50 | 522.50 |
| 600489 | Lillard | 25 | 5.50 | 137.50 |
| 500500 | Marossy | 70 | 23.50 | 1,645.00 |
| 400100 | Miller | 350 | 43.75 | 15,312.50 |
| 600780 | Paul | 103 | 8.60 | 885.80 |
| 400128 | Perry | 1230 | 34.00 | 41,820.00 |
| 100345 | Sharp | 180 | 65.00 | 11,700.00 |
| 500238 | Wilson | 200 | 22.25 | 4,450.00 |

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore";

PROC sort data=bluesky.stock;
    by prodcode;

PROC sort data=bluesky.orders;
    by prodcode;

DATA mrdata;
    merge bluesky.stock bluesky.orders;
    by prodcode;
    keep prodcode auth_lst quantity price totprice;
    if ord_date >= '01JAN2004'd and ord_date <= '31MAY2004'd;
    Totprice = price*quantity;

PROC SUMMARY data=mrdata nway;
    class prodcode auth_lst;
    var quantity price totprice;
    output out=newstuff mean= mnqty mnprice mntprice
        sum=sqty sqprice sqtprice;

PROC sort data=newstuff;
    by auth_lst;

PROC print data=newstuff noobs label;
    var prodcode auth_lst mnqty mnprice sqtprice ;
    label prodcode = 'Product Code'
        auth_lst = 'Author'
        mnqty = 'Average Quantity'
        mnprice = 'Average Price'
        sqtprice = 'Quantity * Price';
    format prodcode auth_lst $15. mnqty 6. mnprice
        comma10.2 sqtprice comma10.2;
    TITLE1 "Sales Information by Product Code and Author";
    TITLE2 "January 1, 2004 to May 31, 2004";

RUN;
```

按产品代码和作者统计的销售信息

2004年1月1日至2004年5月31日

| 产品代码 | 作者 | 平均数量 | 平均价格 | 数量 * 价格 |
| --- | --- | --- | --- | --- |
| 400345 | Barry | 25 | 86.00 | 2,150.00 |
| 200145 | Bishop | 700 | 56.25 | 39,375.00 |
| 200507 | Bole | 20 | 74.50 | 1,490.00 |
| 100890 | Clark | 260 | 69.00 | 17,940.00 |
| 100406 | Davis | 45 | 15.00 | 675.00 |
| 600125 | Dixon | 712 | 6.95 | 4,948.40 |
| 300456 | Johnson | 55 | 9.50 | 522.50 |
| 600489 | Lillard | 25 | 5.50 | 137.50 |
| 500500 | Marossy | 70 | 23.50 | 1,645.00 |
| 400100 | Miller | 350 | 43.75 | 15,312.50 |
| 600780 | Paul | 103 | 8.60 | 885.80 |
| 400128 | Perry | 1230 | 34.00 | 41,820.00 |
| 100345 | Sharp | 180 | 65.00 | 11,700.00 |
| 500238 | Wilson | 200 | 22.25 | 4,450.00 |

**提示：** PROC SQL 是一个交互式过程或 RUN 组。一旦调用，它会保持活动状态，直到用 QUIT 语句终止或遇到步骤边界。在 SQL 过程中不需要 RUN 语句。

尽管报告相同，但上面显示的程序之间存在几个显著差异。注意，SQL 查询无需调用任何其他过程即可生成汇总且排序的报告。SELECT 语句会自动生成打印输出，从而无需 PRINT 过程。两个程序都对报告应用了格式，尽管方法不同。

**提示：** 简单的 SELECT 语句会生成打印报告，除非你指定 NOPRINT 选项。本章后面将包含有关选项的更多信息。

两个程序之间的另一个重要区别是它们对系统资源的使用。两个数据集或表都很小；orders 和 stock 表分别有 40 和 30 个观测。然而，如果你将下一个示例中显示的 SAS 日志部分与后面第二个示例中显示的部分进行比较，你会发现 SQL 过程使用了 0.03 秒的 CPU 时间，而 DATA 步骤和 SORT 过程总共使用了 0.27 秒。尽管性能差异并不总是明显，但编写良好的 SQL 查询应该需要更少的资源。

## SAS 日志：

```
NOTE: SQL Statement used (Total process time):
    real time    0.03 seconds
    cpu time     0.03 seconds

NOTE: There were 30 observations read from the data set
    BLUESKY.STOCK.
NOTE: The data set BLUESKY.STOCK has 30 observations and 10
    variables.
NOTE: PROCEDURE SORT used (Total process time):
    real time    0.04 seconds
    cpu time     0.04 seconds
```

## SAS 日志：

```
NOTE: There were 40 observations read from the data set
    BLUESKY.ORDERS.
NOTE: The data set BLUESKY.ORDERS has 40 observations and 8
    variables.
NOTE: PROCEDURE SORT used (Total process time):
    real time    0.04 seconds
    cpu time     0.04 seconds

NOTE: There were 30 observations read from the data set
    BLUESKY.STOCK.
NOTE: There were 40 observations read from the data set
    BLUESKY.ORDERS.
NOTE: The data set WORK.MRGDATA has 16 observations and 5
    variables.
NOTE: DATA statement used (Total process time):
    real time    0.07 seconds
    cpu time     0.06 seconds

NOTE: There were 16 observations read from the data set
    WORK.MRGDATA.
NOTE: The data set WORK.NEWSTUFF has 14 observations and 10
    variables.
NOTE: PROCEDURE SUMMARY used (Total process time):
    real time    0.05 seconds
    cpu time     0.06 seconds

NOTE: There were 14 observations read from the data set
      WORK.NEWSTUFF.
NOTE: The data set WORK.NEWSTUFF has 14 observations and 10
      variables.
NOTE: PROCEDURE SORT used (Total process time):
      real time           0.04 seconds
      cpu time            0.05 seconds

NOTE: There were 14 observations read from the data set
      WORK.NEWSTUFF.
NOTE: PROCEDURE PRINT used (Total process time):
      real time           0.02 seconds
      cpu time            0.02 seconds
```

## PROC SQL 命名约定

允许使用最长 32 个字符的表名、列名和别名。存储在关系数据库系统中的表中的列名受数据库限制，不会被 SAS 覆盖。

有效的 SAS 名称规则摘要如下：

- 名称中允许使用最多 32 个字母数字字符和下划线 (_)。
- 允许混合大小写。
- 名称必须以字符或下划线开头。

## 保留字

在 PROC SQL 语句中，有几个关键字具有特殊含义。在 ANSI 标准 SQL 中，这些关键字是保留的，这意味着它们不能用作列名或表名。

**SAS/ACCESS 和 SQL 直通功能用户：** ANSI 标准保留所有 SQL 关键字，无论上下文如何。然而，每个 RDBMS 对标准的遵循方式不同。有关使用 PROC SQL 访问数据库的更多信息，请参阅附录 C，“字典表描述”。

PROC SQL 对关键字采取更宽松的方法，保留的关键字很少，并允许在某些情况下使用，但在其他情况下不允许。以下总结了保留字：

- **CASE** 关键字用于启动 **CASE** 表达式。你不能在 **SELECT** 语句中用它来指示列名；但是，它可以作为 **SELECT** 子句中的列别名，或作为 **FROM** 子句中的表别名。可以使用 **CREATE** 语句创建名为 **CASE** 的列，但这存在问题。尽管表可能包含名为 *case* 的列，但只有在使用星号时才能在 **SELECT** 语句中引用它。有关 **CASE** 表达式的详细信息，请参阅第 3 章，“理解 **SELECT** 语句。”

- 下面列出的关键字通常不能用作 **FROM** 子句中的表别名；但是，它们可以用作表名以及列名和列或表达式别名：

|  |  |  |
|---|---|---|
| AS | INNER | OUTER |
| EXCEPT | INTERSECT | RIGHT |
| FROM | JOIN | UNION |
| FULL | LEFT | WHEN |
| GROUP | ON | WHERE |
| HAVING | ORDER |  |

**提示：** 本章后面提到的 DQUOTE=ANSI 选项可用于处理不符合 SAS 准则的名称。此选项还允许你在 SELECT 语句中包含诸如 CASE 之类的保留字。

**注意：** 将关键字用作列名和表名会使查询难以理解和调试。考虑使用 SAS RENAME= 选项替换列关键字名称，以便在 PROC SQL 中使用。请记住，你可以在报告中创建列标题或别名，以用另一个名称标识该列。

- **USER** 关键字保留用于当前用户 ID。如果在 **SELECT** 语句中引用它，则 **SELECT** 语句检索的每一行都会显示一次用户 ID。默认情况下，该列没有标签，但可以为其应用标签或标题。

**提示：** USER 关键字在创建审计跟踪记录时非常有用。可以创建一个程序，自动将发出某些语句的个人的用户 ID 添加到表或数据集中。





## PROC SQL 注释

可以在 SQL 语句中添加 /*注释 */ 形式的注释。下面的代码给出了这种注释形式的两个示例。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT *
FROM bluesky.orders /*This is also a comment*/
/*Here is a comment within a SELECT statement on its own line*/
WHERE prodcode = '500500';
```

这种形式的注释还有助于临时移除 SQL 语句中的某些部分。例如，在下面的代码中，有几个条件因为被包含在注释部分中而不再参与处理。

提示：PROC SQL 中的注释添加方式与你 SAS 程序其余部分的注释相同。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT *
FROM bluesky.orders
WHERE prodcode = '500500' /*or prodcode = '400128' or prodcode
= '400345'*/;

SELECT prodcode
FROM bluesky.stock;
```

另一种注释形式以星号开头，以分号结尾。这类注释总是单独占一行，与 SQL 语句分开。下面的代码给出了这种注释形式的一个示例。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT prodcode
FROM bluesky.stock;
*This is an alternate form of comment;
```

## LIBNAME 语句

*一般形式：*

```text
LIBNAME libref directory-path filename | RDBMS connection parameters;
```

一个或多个 LIBNAME 语句可以位于 PROC SQL 语句之前或之后，用于为当前会话建立一组库。一旦定义了库，存储在这些库中的所有对象都可以供 SAS 会话使用。LIBNAME 语句的语法及其在 SQL 过程中的用法与 Base SAS 中相同。

当你建立 SAS 会话时，会创建一个默认的 WORK 存储位置，用于存放会话期间创建的所有数据集、表和其他文件。当前 SAS 会话结束时，WORK 库中的内容会被清除。

**提示：** 如果在 LIBNAME 语句中指定了 USER 库，它就会成为 SAS 会话的默认库，覆盖 WORK 库。设置 USER 库会很有帮助，这样你就不必在每次想要永久保存数据集或表时都记得使用两级名称。在这种情况下，若要访问 WORK 库，你需要把 WORK 作为一级名称添加进去。

LIBNAME 语句将一个磁盘存储位置与一个别名或 libref 关联起来，该 libref 在你的 SAS 会话期间保持有效。与 WORK 库不同，存储在此位置的所有文件在 SAS 会话结束后仍然保持完整。

**提示：** 使用 CLEAR 选项可以在 SAS 会话进行期间清除将 libref 名称与磁盘存储位置关联起来的 LIBNAME 语句：

```text
LIBNAME bluesky CLEAR;
```

如果你想清除所有库引用，请添加 _ALL_ 关键字。

```text
LIBNAME bluesky _ALL_CLEAR;
```

若要引用存储在永久库位置中的表，或在库中创建新的数据集或表，你需要同时使用一级名称和二级名称。一级名称指 LIBNAME 语句中引用的 libref 名称；二级名称标识库中的具体表。

**提示：** 在 DATA 步和 SAS 过程中创建的永久和临时 SAS 数据集都可以供 SQL 过程使用。在 SAS 9 之前的版本中工作时，你使用两级名称来访问永久数据集。从 SAS 9 开始，你可以通过物理文件名访问永久数据集。

下面展示了在 BLUESKY 库中存储一个新建的名为 *orders* 的表的示例。除非使用 SAS 命令或系统命令将其删除，否则该表将永久存储在 LIBNAME 语句所指定的目录位置中。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

CREATE table bluesky.neworder
    (prodcode char(6),
     ord_date date,
     quantity num);
```

后续对存储在永久库中的表的引用通过两级名称进行，如下所示。请注意，这里没有重复 LIBNAME 语句。一旦发出了 LIBNAME 语句，它会在整个当前 SAS 会话期间持续有效，即使 SQL 过程被终止也是如此。

```sql
SELECT    prodcode, ord_date, quantity
FROM      bluesky.orders
WHERE     quantity > 500;
```

| prodcode | ord_date | quantity |
|---|---|---|
| 500120 | 06MAY03 | 600 |
| 200345 | 10NOV03 | 1400 |
| 300680 | 20OCT03 | 2900 |
| 100340 | 09JAN03 | 800 |
| 500120 | 06SEP03 | 1000 |
| 200145 | 12APR04 | 700 |
| 400128 | 12APR04 | 1230 |
| 600125 | 05MAY04 | 600 |
| 200678 | 12JUN04 | 5000 |
| 100601 | 23JUL04 | 590 |
| 400102 | 23JUL04 | 1500 |

提示：若要在 Windows 中引用网络目录，请使用以下形式：

```text
LIBNAME name '\\host\directory\subdirectory';
```

例如，如果 Columbus 是存储共享文件夹 sas 的机器名称，那么将 MYSQL 指定给该位置的 LIBNAME 语句如下所示：

```text
LIBNAME MYSQL '\\columbus\shared sas\tables';
```

## DESCRIBE 语句

DESCRIBE 语句提供表或视图的概览。它汇总了所有列及其对应的格式、数据类型和标签。此外，还会显示与该表关联的任何索引和约束。

一般形式：

```text
DESCRIBE TABLE <libref>.table | view;
```

下面是对 Bluesky 出版公司的 orders 表运行 DESCRIBE 语句的示例。输出中报告了该表以及与订单日期（ord_date）列关联的索引的 CREATE 语句。同时报告了与产品代码（prodcode）和发票列关联的 PRIMARY KEY 约束的详细信息。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore";
DESCRIBE TABLE bluesky.orderPend;
```

SAS 日志：

```text
1221 describe table bluesky.orderPend;
NOTE: SQL table BLUESKY.ORDERPEND was created like:
create table BLUESKY.ORDERPEND (bufsize=8192)
(
prodCode char(6),
ordDate num format=DATE. informat=DATE.,
quantity num,
costsale num format=COMMA10.2,
currency char(3),
delCode char(3) label='Delivery Code',
clientNo num,
invoice char(10)
);
create index ord_date on BLUESKY.ORDERPEND(ord_date);
create unique index prodinv_pk on
    BLUESKY.ORDERPEND(prodCode, invoice);
```

完整性约束的字母顺序列表

| # | 完整性约束 | 类型 | 变量 |
|---|---|---|---|
| 1 | prodinv_pk | 主键 | prodCode invoice |

提示：有关使用索引的详细信息，请参阅第 6 章“创建和管理表与视图”。

## 使用数据库

PROC SQL 可用于通过 SAS/ACCESS 或 SQL 直通功能（SQL Pass-Through Facility）建立的连接，访问存储在数据库中的表和其他对象。

### SAS/ACCESS LIBNAME 语句

从 SAS 8 开始，LIBNAME 语句既可以引用磁盘位置，也可以引用特定的关系数据库。这种链接是通过安装适用于相应 RDBMS 的 SAS/ACCESS 产品来实现的。每个 RDBMS 都有一套不同的连接选项，这些选项随该产品的 SAS/ACCESS 文档一起提供。

一般形式：

```text
LIBNAME libref RDBMS
SAS/ACCESS engine RDBMS specific connection options;
```

### SAS/ACCESS 与 SQL 直通功能用户

关于 SAS/ACCESS LIBNAME 语句中所用连接选项的信息，见附录 C“数据库用户信息”。

SAS/ACCESS LIBNAME 语句支持 DB2、Oracle、Informix、Teradata、OLE DB、Sybase、ODBC 和 PC 文件。

SAS/ACCESS 到 CA-OpenIngres 的接口在 9 版中已停止提供。此外，VM 下 DB2 和 Oracle 的 SAS/ACCESS 接口，以及 Alpha/OpenVMS、OS/2 和 OpenVMS VAX 平台下的 Rdb 接口也已停止提供。

在 Windows 环境中，Microsoft SQL Server 数据库通过 ODBC 访问。SAS 9 版引入了在 UNIX 环境中使用 SQL 直通功能访问 Microsoft SQL Server 数据库的能力。

SAS/ACCESS LIBNAME 引擎 PC files 在 SAS 9.1 版中新增，用于 Microsoft Access 和 Excel。

下面是一个 LIBNAME 语句的示例，它引用了名为 master 的 Oracle 数据库中名为 bluesky 的模式。用户名和密码包含在 LIBNAME 语句中。默认情况下，模式由该用户所拥有的对象组成，在本例中即 scott 的模式。这里使用 schema 选项来开放对 bluesky 所拥有的对象集合的访问。只有用户 scott 在 bluesky 模式中被授予访问权限的那些对象才可用。

```text
LIBNAME bluesky ORACLE
user = scott password = tiger path = master schema =
bluesky;
```

后续对永久表的引用同时包含一级名称和二级名称。一级名称指 LIBNAME 语句中引用的库名称。二级名称标识数据库中的具体表。

**提示**：一个 SAS 会话中可以发出多个 LIBNAME 语句，从而链接到一个或多个数据库位置和 SAS 数据图书馆。

如果 LIBNAME 语句引用的是数据库，那么表将存储在该数据库中。下面展示了在存储于 master 数据库中的 bluesky 模式下创建名为 orders 的表的示例。CREATE 语句由用户 scott 执行；只有当该用户在数据库中具有必要的权限时才会成功。新建的表将属于 bluesky 模式。

除非设置了 SCHEMA 选项，否则使用 PROC SQL 创建的所有数据库对象都与 LIBNAME 语句中所示用户的模式关联。模式是某个用户所拥有的对象的集合。从本质上讲，每个数据库对象都有一个两级名称，其中用户 ID 用作限定符。默认情况下，每次连接数据库时你都在自己的模式中工作。





```sas
LIBNAME bluesky ORACLE
        user = scott password = tiger path = master schema =
        bluesky;

CREATE table bluesky.neworder
        (procode char(6),
         ord_date date,
         quantity num);
```

在许多情况下，用户希望操作的对象关联的是另一个模式（schema）。LIBNAME 语句中的 SCHEMA 选项用于将数据库中已有的模式设置为默认模式。

使用 SAS/ACCESS LIBNAME 语句操作数据库的相关信息见附录 C“数据库用户信息”。

当通过 LIBNAME 语句建立 DBMS 连接时，所有 PROC SQL 语句都由 LIBNAME 语句中指定的用户执行。该用户必须具备创建表所需的权限，才能成功执行上面所示的 PROC SQL 语句。尽管表是在数据库中创建的，但 CREATE TABLE 语句中使用的是 SAS 专用的 SQL，而不是数据库专用的 SQL。在本例中，使用的是 SAS 数据类型而非 Oracle 数据类型。

### SAS/ACCESS 用户

从 SAS 9 开始，不再推荐使用 SAS/ACCESS 视图。可以使用 CV2VIEW 过程将 SAS/ACCESS 视图转换为 PROC SQL 视图。有关 PROC SQL 视图的更多信息见第 6 章“创建和管理表与视图”。

### SQL 直通功能（SQL Pass-Through Facility）

SQL 直通功能使用户能够从数据库中检索信息并将其合并到 SAS 数据集和表中，而这一切都可以在熟悉的 SAS 环境中完成。首先，数据库专用的 CONNECT 语句与数据库建立通信。然后 SAS 将 SQL 语句传递给数据库执行，并将结果返回给 SAS 会话。最后，DISCONNECT 语句关闭数据库连接。

再次考虑下一个示例中所示的任务。如果库存和销售数据存储在数据库中该怎么办？一种选择是从数据库中提取所需数据，并将其存储到可导入 SAS 的格式化文件中。

SQL 直通功能提供了在 SAS 会话中提交数据库专用 SQL 语句的能力。下面给出了使用 SQL 直通功能从 Oracle 数据库检索数据的示例。与数据库通信所需的附加语句和语法已高亮显示。

```sas
PROC SQL;

CONNECT to oracle (user=scott password=tiger path=master);

TITLE1 "Sales Information by Product Code and Author";
TITLE2 "January 1, 2003 to May 31, 2003";

SELECT    prodcode "Product Code" format=$15.,
          auth_lst "Author" format=$15.,
          mnqty "Average Quantity" format=comma8.,
          mnpric "Average Price" format=comma10.2,
          smprice "Quantity * Price" format=comma10.2
FROM connection to oracle /* determines records returned to the
SAS session*/
     *inner SELECT statement executed by database;

   (SELECT stock.prodcode ,
           stock.auth_lst ,
           avg(orders.quantity) as mnqty ,
           avg(stock.price) as mnpric,
           sum(orders.quantity*stock.price) as smprice
    FROM   bluesky.orders, bluesky.stock
    WHERE  orders.ord_date between '01-JAN-2003' and
           '31-MAY-2003'
           and stock.prodcode = orders.prodcode
    GROUP BY stock.prodcode, stock.auth_lst
    ORDER BY stock.auth_lst);

DISCONNECT from oracle;
QUIT;
```

你会注意到，内层 SELECT 语句中的语法与前面“PROC SQL 与 SAS DATA 步”一节中所示的 PROC SQL SELECT 语句语法不同。传递给关系数据库系统的查询必须与该 DBMS 原生的 SQL 保持一致。

**提示：** 第 3 章“理解 SELECT 语句”将详细介绍 SELECT 语句。

## PROC SQL 选项

有各种各样的 SAS 系统和数据集选项可用于自定义 PROC SQL 会话。SAS 选项的完整讨论见《SAS 语言参考：字典》（SAS Language Reference: Dictionary）。常用的 PROC SQL 选项以及在 SQL 中行为不同的选项汇总在下表中。

| 选项 | 默认 | 说明 |
|---|---|---|
| DQUOTE=ANSI |  | 双引号内的值被视为变量。该选项允许你使用保留字、DBMS 名称以及其他不符合 SAS 规范的名称。 |
| DQUOTE=SAS | √ | 将双引号内的所有值视为字符串。 |
| NOERRORSTOP¹ | √ | 指示 PROC SQL 在遇到错误时继续执行并检查所有语句语法。 |
| ERRORSTOP |  | 指示 PROC SQL 在遇到错误时停止执行，但检查所有语句语法。 |
| NOEXEC |  | 验证 SQL 语句的语法但不执行该语句。替代选项是 EXEC（默认）。 |
| FEEDBACK |  | 在展开所有视图引用后显示 SQL 语句；还会将 SELECT 语句中的星号展开为列列表。 |
| `FLOW=<n <m>>²` |  | 长度超过 n 的字符列值会流动到多行。如果同时指定了 n 和 m，则宽度会在两个值之间浮动，以平衡布局。替代选项是 NOFLOW（默认）。 |
| INOBS=n |  | 将 FROM 子句中列出的所有表读取的行数限制为 n。 |
| LOOPS=n |  | 将内层循环的迭代次数限制为 n；有关该选项及其配套宏选项 SQLOOPS 的更多信息见第 7 章“构建交互式应用程序”。 |
| OUTOBS=n |  | 将输出中的行数限制为 n。该选项还可用于设置从另一个表检索并插入到表中的行数。 |
| NOPRINT |  | 不打印 SQL 过程生成的输出；常用于宏变量的赋值。替代选项是 PRINT（默认）。 |
| PROMPT |  | 每次达到 INOBS、OUTOBS 或 LOOPS 选项指定的数目时，PROC SQL 都会提示你停止或继续。 |
| NOPROMPT | √ | 当达到 INOBS、OUTOBS 或 LOOPS 施加的限制时，PROC SQL 停止处理。 |
| SORTSEQ=sort-table |  | 为 ORDER BY 子句指定一个不同于系统默认排序规则的排序序列。 |
| SORTMSG |  | 与 PROC SQL 排序操作相关的消息将报告在日志中。替代选项是 NOSORTMSG（默认）。 |
| STIMER³ |  | 在 PROC SQL 中发出的每条语句执行后报告实际时间和 CPU 时间信息。 |
| NOSTIMER | √ | 报告在一次 PROC SQL 调用期间发出的所有语句合并后的实际时间和 CPU 时间信息。 |
| THREADS⁴ | √ | 指示 PROC SQL 在可用时使用线程处理。 |
| NOTHREADS⁴ |  | 指示 PROC SQL 不使用线程处理，即使线程处理可用。 |
| UNDO_POLICY=REQUIRED | √ | 撤销到出错点为止已完成的所有插入或更新。 |
| UNDO_POLICY=NONE |  | 保留所有插入和更新。 |
| UNDO_POLICY=OPTIONAL⁵ |  | 发生错误时，只撤销那些能够可靠撤销的更新或插入。 |
| NUMBER⁶ |  | 在输出中显示行号。替代选项是 NONUMBER（默认）。 |

¹ 在批处理模式下运行时，默认为 ERRORSTOP。
² FLOW 不会将长度超过 SELECT 语句中格式所指定长度的字符列值换行。
³ 还必须设置 STIMER 系统选项。更多信息参见下文的系统选项一节。
⁴ 一旦在 PROC SQL 语句或 RESET 语句上设置了 THREADS|NOTHREADS，就无法恢复为默认值，除非先终止 PROC SQL。
⁵ 如果其他更改也会受到影响，则无法完成撤销。如果未执行 UNDO 操作，PROC SQL 会发出错误消息。
⁶ SAS 系统选项 NUMBER 用于控制是否在每页顶部显示页码。

提示：PROC OPTIONS 提供 SAS 系统选项的详细信息，包括当前值。可以报告所有系统选项、一组选项或单个选项。详情请参阅《SAS 语言参考：字典》。

如果使用 THREADS 选项，而另一个程序已将该 SAS 数据集打开以进行读取、写入或更新，则使用该数据集的 SQL 语句可能会失败。日志中会写入一条指示语句失败的消息。

选项可以列在调用 PROC SQL 过程的语句上，也可以在该过程运行之前或之后单独设置在 SAS OPTIONS 语句上。但是，OPTIONS 语句只设置 SAS 系统级选项。

注意：OPTIONS 语句设置的是 SAS 系统选项。如果你指定 OPTIONS=NUMBER，你打开的是页码。而另一方面，语句 PROC SQL NUMBER 打开的是行编号。

要在不退出并重新运行过程的情况下更改特定的 PROC SQL 选项，请使用 RESET 语句。例如，可以在 SQL 过程内部发出语句 RESET NUMBER。

在下面的代码中，PROMPT 和 OUTOBS 选项设置在 PROC SQL 语句上。执行第一个 SELECT 语句后，使用 RESET 语句更改 OUTOBS 值。在未指定值的情况下，OUTOBS 选项会恢复为其默认值。但请注意，无论是否指定值，该选项都需要一个等号。

```sas
PROC SQL PROMPT OUTOBS=10;
LIBNAME bluesky "C:\mymdata\bluesky bookstore";
SELECT * FROM bluesky.orders;
RESET outobs=;
SELECT * FROM bluesky.orders;
```

提示：在上面的示例中，带有 OUTOBS 选项的 RESET 语句用于将观测数重置为默认值 MAX。也可以使用带有 OUTOBS=MAX 的 RESET 语句作为替代。使用 option= 形式的 RESET 语句的好处是，你不必知道该选项的默认值。




## 在 PROC SQL 中使用 SAS 数据集选项

除 SAS 系统选项和 SQL 过程选项外，大多数 SAS 数据集选项也可应用于 SQL 语句中引用的表和视图。诸如 RENAME=、OBS=、KEEP= 和 DROP= 之类的数据集选项，为 SQL 语句提供了额外的功能。

数据集选项紧跟在 SELECT 语句 FROM 子句中的表之后指定。它们既可以用于独立的 SELECT 语句，也可以用于与 CREATE TABLE 或 CREATE VIEW 语句结合使用的 SELECT 语句。

下面的代码给出了一个使用数据集选项 OBS= 和 DROP= 的 SELECT 语句示例。OBS= 选项用于将检索的行数限制为三行，而 DROP= 选项用于限制所报告的列。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT *
FROM bluesky.orders(obs=3 drop=delcode);
```

| prod_code | ord_date | quantity | totsale | currency | clientNo | invoice |
|---|---|---|---|---|---|---|
| 100340 | 09JAN03 | 800 | 14400 | CAD | 8003 | 030109-01 |
| 100340 | 12JUN04 | 20 | 360 | CAD | 8003 | 042122-01 |
| 100345 | 10MAR04 | 180 | 11700 | EUR | 7008 | 040310-01 |

**提示：** 当你希望从一个具有许多列的表中报告除少数几列之外的所有列时，DROP= 数据集选项非常有用。如果不使用 DROP= 选项，则报告中要包含的每一列都必须列在 SELECT 子句上。

在下面的代码中，使用 BLUESKY 库中的 orders 表作为结构和数据的来源，在 WORK 库中创建了一个新的 orders 表。OBS= 数据集选项将新表从原始表中取用的行数限制为十行。DROP= 选项使原始表中的 currency 和 delivery code（delcode）列被排除在新表之外。这两个选项都不会影响原始表；只有新创建的表会受到影响。

```sas
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

CREATE table orders
   AS SELECT *
   FROM bluesky.orders(drop=currency delcode obs=10);

SELECT *
FROM orders;
```

```text
409  PROC SQL;
410  CREATE table orders
411  AS SELECT *
412  FROM bluesky.orders(drop=currency delcode obs=10);
```

NOTE: Table WORK.ORDERS created, with 10 rows and 6 columns.

```sas
SELECT *
FROM orders;
```

| prod_code | ord_date | quantity | totsale | clientNo | invoice |
|---|---|---|---|---|---|
| 300456 | 07FEB03 | 300 | 2850 | 1001 | 030207-01 |
| 300680 | 06MAY03 | 150 | 2175 | 1001 | 030506-01 |
| 400178 | 06MAY03 | 500 | 32875 | 1001 | 030506-01 |
| 500120 | 06MAY03 | 600 | 20700 | 1001 | 030506-01 |
| 200345 | 10NOV03 | 1400 | 76972 | 4008 | 031110-01 |
| 300680 | 20OCT03 | 2900 | 3390 | 2010 | 031020-01 |
| 400100 | 15MAR03 | 125 | 5468.75 | 4008 | 030315-01 |
| 400128 | 11APR03 | 200 | 6800 | 7008 | 030411-01 |
| 400100 | 11APR03 | 200 | 8750 | 5005 | 030411-01 |
| 600125 | 24JUN03 | 350 | 2432.5 | 3007 | 030624-01 |

**提示：** 如果你使用 KEEP= 数据集选项来控制新表中的列，则原始表中列的顺序会被保留。如果你希望更改表中列的默认顺序，则必须在 SELECT 子句上按所需的顺序列出这些列。

关于从现有表创建新表的更多信息，请参见第 6 章“创建和管理表与视图”。

仅与权限相关的数据集选项，如 PW=、ALTER=、READ= 和 WRITE=，可以在引用视图的 SELECT 语句中使用。在下面的代码中，在 WORK 库中创建了一个名为 ordview 的新视图，并为读取访问分配了密码 dog。当在 SELECT 语句中访问该视图时，使用数据集选项 PW= 来提供所需的密码。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

CREATE VIEW ordview
AS SELECT *
FROM bluesky.orders(read=dog);

SELECT *
FROM ordview(pw=dog);
```

**提示：** 在从视图或数据字典表检索数据的 SELECT 语句中，你不能使用除与权限相关的数据集选项之外的其他数据集选项。不过，你可以在 CREATE VIEW 语句中引用的 SELECT 语句里使用数据集选项。关于视图的更多信息请参见第 6 章“创建和管理表与视图”。数据字典表在第 7 章“构建交互式应用程序”和附录 B“字典表说明”中介绍。

SAS/ACCESS 和 SQL 直通功能（Pass-Through）的用户：你不能将 SAS 数据集选项应用于通过 SQL 直通功能传递给数据库进行处理的 SQL 语句。要限制所处理的观测数，应使用 PROC SQL 选项 NOOBS= <number> 来代替 OBS= <number>。

如果使用 SAS/ACCESS LIBNAME 引擎，大多数 SAS 数据集选项都适用。关于使用 SAS/ACCESS 和 SQL 直通功能时可用选项的更多信息，请参见附录 C“数据库用户信息”。

## 对 PROC SQL 用户而言重要的 SAS 系统选项

### BUFSIZE 选项

*一般形式：*

```text
BUFSIZE=n | nK | nM | nG | MIN | MAX | hexX
```

BUFSIZE 选项指定在该会话期间创建的表所关联的永久页大小。页大小设定一次传输到一个缓冲区中的数据量。系统会自动为 BUFSIZE 设置一个适合你的操作环境的默认值。会话期间可用的缓冲区数量由 BUFNO 选项确定。该选项默认设置为 1。

在 OPTIONS 语句中，BUFSIZE 值可以设置为以字节（n）、千字节（K）、兆字节（M）或吉字节（G）为单位的大小。如果需要，你可以为你的操作系统指定最小值（MIN）或最大值（MAX），或者指定一个十六进制（HEX）值。

**提示：** 与其设置一个最小大小，不如设置 BUFSIZE=0，让 SAS 自动设置一个适合你的操作系统的默认页大小。

创建表时，如果默认值不合适，可为该表指定一个 BUFSIZE 值。为表指定的 BUFSIZE 值在表创建后无法更改。不过，会话的 BUFSIZE 值可以随时通过 OPTIONS 语句更改。

**提示：** 默认的 BUFSIZE 值可优化对表的顺序访问。通过更改 BUFSIZE 值，可以改进对表的直接（随机）访问性能。你的操作环境的 SAS 文档中包含有关默认设置以及直接访问设置的信息。

### STIMER 选项

在 PROC SQL 和 SAS 系统两个级别上都有一个 STIMER 选项，它控制是否在日志中报告 CPU 和真实时间信息。只有在同时设置了 SAS 系统选项 STIMER 时，PROC SQL 中发出的每个语句的真实时间和 CPU 时间才会报告到 SAS 日志中。如果你只使用 SAS 系统选项，则会在过程终止时报告整个过程的时间信息。

## PROC SQL 输出选项

PROC SQL 的 SELECT 语句会自动生成用于报告目的的输出，并且可以使用标准 SAS 选项来应用标题、格式和题头。该输出还可以用作其他 SAS 过程和 DATA 步的输入。可以在 PROC SQL 语句中指定 NOPRINT 选项，以禁止打印结果集。

**提示：** 关于 PROC SQL 中标题和格式选项的信息，请参见第 3 章“理解 SELECT 语句”。

PROC SQL 的输出可以使用输出交付系统（ODS）来格式化，这是自 SAS 7 起提供的一种替代方案。好处是什么？更广泛的范围输出和格式选项，尤其是在需要从一个或多个 SAS 过程派生出报告的一个或多个版本时，这一点尤其有价值。在过去，必须为每个报告创建并运行程序的多个版本。

**提示：** 你是否经常发现自己为了对格式或输出顺序做小改动而重新运行一个冗长的 SAS 程序？ODS 允许你在一个步骤中格式化所有输出，并操纵输出的顺序和内容。我发现它在同时生成分析报告的两个版本（HTML 版和更正式的硬拷贝版）时特别有用。

## ODS 目标

使用 ODS 时，你的输出有三个可能的目标：SAS 输出清单、SAS 文档或 SAS 数据集。

ODS 的 SAS 输出清单目标在 SAS 会话开始时默认始终被指定。除少数例外，本书示例中包含的输出清单都是由默认的 ODS 清单选项生成的。

ODS 提供了创建 SAS 文档的能力，其中只包含按指定顺序排列的所需输出。来自各种 SAS 过程的输出可以在 SAS 文档中按任意顺序组合，而不必考虑它们运行的顺序。此外，输出可以被复制或删除，从而无需重新运行程序即可生成最终报告的不同版本。可以为整个文档设置格式，从而无需重新运行程序来重新格式化输出的一个或多个部分，并确保外观和感觉的一致性。

最后，可以使用 ODS output 目标生成一个输出数据集。当使用诸如 PROC PRINT 这类只生成输出而不生成数据集的过程时，这一替代方案很有帮助。

**提示：** 更多 ODS 信息和示例请参见第 8 章“SAS 9 中的 PROC SQL 增强功能”。有关使用 ODS 的更多细节，请参阅 SAS 客户支持网站和 SAS 9 产品文档。

## 第三方格式化目标

使用 ODS，可以使用诸如 HTML 或 XML 之类的标记语言生成过程输出，从而可以通过 Web 分发你的报告。标记选项极其灵活；你可以使用现有的标记语言标签，或创建自己的标签以满足独特需求。这一功能以及定义你自己样式的功能，由 PROC TEMPLATE 提供。



在下面的代码中，会从 PROC SQL 输出生成一个名为 order.html 的 HTML 文件。此查询生成一个表，按书名显示芝加哥州立大学订购的每种图书的总数量。报告的字体、颜色和其他格式取自预定义样式 BarrettsBlue。

```
ODS html file='order.html' style=BarrettsBlue nogtitle;
TITLE "Orders placed by Chicago State University";
LIBNAME bluesky 'C:\mdata\bluesky bookstore\';

SELECT s.title label="Book Title", sum(o.quantity) "Quantity*"
FROM bluesky.orders o, bluesky.stock s, bluesky.client c
WHERE o.clientno=c.clientno and c.company='Chicago State
University' and o.prodcode = s.prodcode
GROUP BY s.title;

ODS html close;
```

**提示：** 为什么要控制 HTML 文件名？在动态网页或应用程序中，您可能希望用户选择要显示的报表。如果每个报表都存储在具有唯一名称的单独 HTML 文件中，就可以将适当的报表链接到呈现给用户的每个选项。

或者，可以在 ODS 语句上设置字体、颜色和高度等样式属性。这些样式属性会应用于所有输出，直到遇到 ODS HTML CLOSE 语句为止。可以在 TITLE 等语句上覆盖样式属性。在下面的代码中，BarrettsBlue 样式被设置为输出的整体样式，但该预定义样式的字体和颜色属性会为标题覆盖。

```
ODS html file='order.html' style=BarrettsBlue nogtitle;
TITLE font=italic bold color=black "Orders placed by Chicago State University";
```

**提示：** 有许多预定义样式可用。使用以下查询可获取 ODS 样式列表：

```
PROC SQL;
SELECT style
FROM dictionary.styles;
```

有关字典表的更多信息见第 7 章“构建交互式应用程序”和附录 B“字典表说明”。PROC TEMPLATE 过程也可用于获取样式列表或创建新样式。有关 PROC TEMPLATE 的信息见第 8 章“SAS 9 中的 PROC SQL 增强”。

通常需求更简单；您可能希望将 SAS 输出包含在 Microsoft Word 文档中以用于报告。富文本格式（RTF）目标通过调整 SAS 中的列宽，使表格在 Word 文档页面上达到最佳适配，从而为 Word 中的表格提供更好的结果。

可以通过 PRINTER 目标创建便携式 Adobe PDF 和 PostScript 文件。PDF 文件可以轻松作为下载选项嵌入网页，从而可以将 SAS 生成的报告分发给全球受众。

![](img/7f8c1489153dfbbd285318e55a852e80_56_0.png)

# 第 3 章

# 理解 SELECT 语句

- SELECT 语句 46
- SQL 直通式设施 SELECT 语句 50
- SELECT 和 FROM 子句 52
- SELECT 子句 54
- FROM 子句 69
- WHERE 子句 72
  - 比较运算符 74
  - 逻辑（布尔）运算符 76
  - IN 运算符 81
  - 单一函数 83
  - BETWEEN-AND 运算符 83
  - IS NULL 或 IS MISSING 运算符 85
  - LIKE 运算符 86
  - 字符串比较运算符 92
  - CONTAINS 运算符 93
  - SOUNDS-LIKE 运算符 95
  - 复杂查询 95
- ORDER BY 子句 97
- GROUP BY 子句 102
- HAVING 子句 115
  - 重新合并汇总统计量 121
- ON 子句 123
- USING 子句 125
- INTO 子句 127
- 综合应用 128

## SELECT 语句

在 PROC SQL 提供的所有语句中，SELECT 语句可能是最常用的。SELECT 语句也称为查询，允许您对存储在表或数据集中的信息进行子集选取、汇总、处理和报告。

在最简单的形式中，它会报告表的全部内容，列出每一列的内容。但是，当添加其他子句和选项时，它允许使用复杂的查询形式，仅列出某些列或行。此外，SELECT 语句还允许我们将表和数据集连接在一起。当两个或多个表连接在一起时，我们可以同时从中提取信息。连接可以包括存储在数据库系统中的表以及 SAS 原生库中的表。

如果您查看上面 SELECT 语句的一般形式，会注意到只有 SELECT 和 FROM 子句是必需的；所有其他子句都是可选的。SELECT 子句指示要检索的一列或多列，而 FROM 子句指示存储这些列的表或视图。

**提示：** SELECT 语句和 SELECT 子句同时存在会使许多用户感到困惑。SELECT 语句由一个或多个子句组成，并以分号结尾。它至少包含一个 SELECT 子句和一个 FROM 子句。

一般形式：

```sql
<PROC SQL;>
SELECT <DISTINCT> * |<table | alias>.<column>|expression
       <<table|alias>.<column>|expression ...>
<INTO>    clause>
<FROM>    <libref>.<table <alias> <JOIN operator> <libref>.<table <alias>
<ON>      clause>
<WHERE>   clause>
<GROUP BY> clause>
<HAVING>  clause>
<ORDER BY> clause>
<USING>   clause>
;
<QUIT;>
```

提示：只有在尚未调用该过程时才需要 PROC SQL 语句。该过程会一直有效，直到处理 QUIT 语句为止。

语法说明：

- 每一行表示 SELECT 语句中的一个独立子句。
- 每个子句在 SELECT 语句中出现的顺序是固定的。
- 子句中的可选子句、关键字或项用尖括号（<>）括起来。
- 关键字以大写形式显示。
- 竖线（|）表示一组选项。
- 如果子句中可以包含同一项的多次重复，则使用省略号。
- 列是表中的单个变量，而表达式包含函数或由运算符连接的两个或多个列。例如，一列乘以另一列将构成一个表达式。
- 使用单个分号（;）结束 SELECT 语句。

上述子句在 SELECT 语句中出现的顺序不能更改。如果子句顺序错误，您收到的错误消息可能含糊不清。下一个示例展示了一个 SELECT 语句，其中 ORDER BY 和 FROM 子句被颠倒，以及由此产生的 SAS 错误消息。系统会指示存在语法错误。但是，语句顺序并未被列为可能原因之一。在此示例中，ORDER BY 过程语句被解释为 SELECT 子句中的三列，并且各列之间缺少必需逗号。有关包含列列表的 SELECT 子句的正确语法的详细信息将在下一节中介绍。

```
LIBNAME bluesky 'C:\\mydata\\bluesky bookstore\\';

SELECT    *
ORDER BY prodcode
FROM bluesky.orders;
```

SAS 日志：

```
256  SELECT  *
257  ORDER BY prodcode
258  FROM bluesky.orders;
        ------
        22
        76
ERROR 22-322: Syntax error, expecting one of the following: ',',
FROM, INTO.

ERROR 76-322: Syntax error, statement will be ignored.
```

**提示：** 与 SQL 相关的 SAS 和 RDBMS 语法错误可能含糊不清。请先检查语句顺序；然后从下划线错误消息指示符之前的子句开始，检查语句中每个子句的语法。

一个简单的 SELECT 语句可能如下所示：

```
SELECT    *
FROM      reprint;
```

该语句将返回存储在 SAS work 库中的名为 *reprint* 的表的所有列信息。输出如下所示。

| 重印表 | 截止值 |
| :--- | :--- |
| A | 0 |
| B | 10 |
| C | 50 |
| D | 100 |
| E | 500 |
| F | 1000 |

将上一个 SELECT 语句与下面这个具有更多选项的语句进行比较。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

SELECT   currency "Currency", mean(exchrate) "Average",
         max(exchrate) "Maximum", min(exchrate) "Minimum"
FROM     bluesky.currency
WHERE    currency IN ('CAD', 'EUR', 'SGD')
GROUP BY currency;
```

> **提示：** 已为列添加标签，使报告更易于阅读。有关标签的更多信息将在本章后面介绍。

此 SELECT 语句返回 currency 表中的值；但在此实例中，该表位于由 bluesky 引用的永久库位置。SELECT 子句现在指示要包含在报告中的特定列集。还会从表中的两列计算一个新值。此外，使用 WHERE 子句限制从表中检索的行。最后，结果按 currency 变量分组。输出如下所示。

| 币种 | 平均值 | 最大值 | 最小值 |
| :--- | :--- | :--- | :--- |
| CAD | 1.37798 | 1.54145 | 1.2966 |
| EUR | 0.858131 | 0.9416 | 0.79293 |
| SGD | 1.728042 | 1.77712 | 1.68325 |



## SQL 直通功能 SELECT 语句

如果你使用的是 SQL 直通功能，语法会略有变化。直通功能包含一个外层 SELECT 语句，用于控制从数据库返回的结果中，哪些列和行可在 SAS 会话中使用或报告。外层 SELECT 语句中包含的子句和选项特定于 PROC SQL。

内层 SELECT 语句会直接传递给关系数据库进行处理。内层 SELECT 语句中包含的子句和选项特定于所连接的关系数据库管理系统（RDBMS）。

*一般形式：*

```sql
PROC SQL;
CONNECT TO dbms-name <AS alias>
    (dbms-argument = value
     <dbms-argument=value ...>);

SELECT clause
FROM CONNECTION TO
    dbms-name | alias
(SELECT clause
 FROM <owner>.table <alias>
     <JOIN operator>
     <owner>.table <alias>
     <optional inner SELECT statement clauses>)
    <optional outer SELECT statement clauses>;

DISCONNECT FROM dbms-name | alias;
<QUIT>;
```

**提示：** 内层 SELECT 语句会直接传递给数据库进行处理。因此，它们可能包含 SAS 中不可用的子句，语法也可能不同。详情请参阅你的 RDBMS SQL 文档。

内层和外层 SELECT 语句都可以包含可选子句，例如 WHERE、GROUP BY 和 ORDER BY。外层 SELECT 语句中的可选子句放在内层 SELECT 语句的右括号之后。

下一个示例基于上一个示例中的 SQL 查询。这里显示的内层 SELECT 语句与前面“SELECT 语句”一节中的第三个示例几乎相同。不过，Oracle 专用的 SQL 语言使用关键字 avg 而不是 mean 来计算一列值的平均值。外层 SELECT 子句上的星号会使 SAS 报告执行内层 SELECT 语句后从数据库表返回的所有列。由于外层 SELECT 语句缺少 WHERE 子句，内层 SELECT 语句返回的所有行都会包含在报告中。外层 SELECT 语句中的 ORDER BY 子句由 SAS 在从数据库检索行之后处理。

```sql
PROC SQL;

CONNECT TO ORACLE
(user=scott password=tiger path=master);

SELECT    *
FROM      CONNECTION TO ORACLE

(SELECT   currency "Currency", avg(exchrate) "Average",
          max(exchrate) "Maximum", min(exchrate) "Minimum"
 FROM     bluesky.currency
 WHERE    currency IN ('CAD','GBP','DEM')
 GROUP BY currency
)
ORDER BY currency;

DISCONNECT FROM ORACLE;

QUIT;
```

## SELECT 和 FROM 子句

- SELECT
- INTO
- FROM
- ON
- WHERE
- GROUP BY
- HAVING
- ORDER BY
- USING

一般形式：

```sql
SELECT        <DISTINCT> * | <table qualifier>.<column | expression
              <AS alias> <column-modifier> | constant
              , ...>

FROM          <libref>.<table <alias> <JOIN operator> <libref>.<table
              <alias> , ...>
```

**注意：** 只有在 SELECT 子句中显式命名列时，才能使用列修饰符。如果在 SELECT 子句中使用表示所有列的星号，则无法使用列修饰符。

SELECT 子句包含一个或多个要从表中检索的数据值列的列表。算术、统计和字符函数可以应用于任何列。关于函数用法的讨论见第4章“函数”。

FROM 子句标识包含 SELECT 子句中列出的列的表或多个表。每个 SELECT 语句都必须包含这两个子句，才能从表或数据集生成结果集或报告。下一个示例包含一个查询，该查询在 SELECT 子句中指定产品代码（procode）、订单日期（ord_date）、数量以及总销售价格（totsale）列。尽管表中还有其他列，生成的报告仅包含 orders 表中的这些列。请注意，报告中列的顺序与 SELECT 子句中的列顺序一致。

**提示：** 仅当 SELECT 语句中包含 ON 子句时，才会将连接运算符添加到 FROM 子句中。有关 ON 子句的信息见本章后面部分。

此查询中添加了 WHERE 子句，以限制报告的行数。本章后面将详细介绍 WHERE 子句。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
SELECT prodcode, ord_date, quantity, totsale
FROM bluesky.orders
WHERE ord_date > '01JUL2004'd;
```

| 产品代码 | 订单日期 | 数量 | 总销售额 |
|---|---|---|---|
| 500168 | 20JUL04 | 335 | 11390 |
| 100601 | 23JUL04 | 590 | 15487.5 |
| 400102 | 23JUL04 | 1500 | 82500 |
| 400178 | 23JUL04 | 10 | 657.5 |
| 500116 | 23JUL04 | 400 | 13600 |

**提示：** 也可以在 SELECT 子句中指定字符值和数值。例如，如果需要分隔文件，可以在输出文件中的每一列后面添加逗号。也可以添加常量值，包括数值和字符：

```sql
PROC SQL;
SELECT "Bluesky Publishing Company" ,
".", 2004 , "." ,
ord_date , "." , totsale
FROM bluesky.orders;
```

或者，可以通过在 SELECT 关键字后指定星号（*）来检索表中的所有列，如下例所示。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
SELECT *
FROM bluesky.orders
WHERE ord_date > '01JUL2004'd;
```

| 产品代码 | 订单日期 | 数量 | 总销售额 | 货币 | 代码 | 客户编号 | 发票 |
|---|---|---|---|---|---|---|---|
| 500168 | 20JUL04 | 335 | 11390 | AUD | EXP | 5005 | 040720-01 |
| 100601 | 23JUL04 | 590 | 15487.5 | EUR | EXP | 3007 | 041223-01 |
| 400102 | 23JUL04 | 1500 | 82500 | AUD | EXP | 5005 | 041223-02 |
| 400178 | 23JUL04 | 10 | 657.5 | EUR | EXP | 6090 | 041223-03 |
| 500116 | 23JUL04 | 400 | 13600 | EUR | EXP | 7008 | 041223-04 |

**提示：** 在 SELECT 子句中使用星号选项时，无法为表列指定别名、标签和格式。但是，创建表时与每一列关联的标签和格式将会应用。有关创建表的更多信息，请参见第5章“使用两个或多个表”。

### SELECT 子句

![](img/7f8c1489153dfbbd285318e55a852e80_65_0.png)

*一般形式：*

```sql
SELECT         <DISTINCT> * | <table qualifier>column | expression
               <AS alias> <column-modifier> | constant
               <, ...>
```

SELECT 子句控制传递给结果集的列或表达式。SELECT 子句有多个可用选项。如果将 DISTINCT 关键字添加到 SELECT 子句，它只报告子句中包含的列的唯一值。其处理方式与带 NODUP 选项的 PROC SORT 语句相同。以下代码中的 SELECT 语句生成 Bluesky Publishing Company 的 orders 表中唯一订单日期（ord_date）的报告。

**提示：** PROC SORT 的 NODUP 和 NODUPKEY 选项与 DISTINCT 关键字的工作方式相同。本节包含有关每个推荐用法的讨论。

```sql
LIBNAME    bluesky "C:\mydata\bluesky bookstore\";

SELECT     DISTINCT ord_date
FROM       bluesky.orders
WHERE      ord_date > '01JUL2004'd;
```

| 订单日期 |
|---|
| 20JUL04 |
| 23JUL04 |

如果将多个不同的列或表达式与 DISTINCT 关键字一起包含，则报告将显示列或表达式的所有唯一组合。请注意，下面示例中显示的输出包含 2004 年 7 月 23 日的多个条目。但是，此日期的每个条目都与不同的客户编号关联，从而使订单日期和客户编号的组合是唯一的。

```sql
LIBNAME    bluesky "C:\mydata\bluesky bookstore\";

SELECT     DISTINCT ord_date, clientno
FROM       bluesky.orders
WHERE      ord_date > '01JUL2004'd;
```

| 订单日期 | 客户编号 |
|---|---|
| 20JUL04 | 5005 |
| 23JUL04 | 3007 |
| 23JUL04 | 5005 |
| 23JUL04 | 6090 |
| 23JUL04 | 7008 |




**提示：** 当使用 DISTINCT 关键字时，它应用于 SELECT 子句中的每一列。报表中仅包含所列出列或表达式的唯一组合。如果 SELECT 子句中包含星号，则仅包含具有完整唯一值集合的行。

## PROC SORT 与 SELECT DISTINCT

SORT 过程中有几个选项可以消除结果集中的重复值。SORT 过程的 NODUP、NODUPKEY 和 NODUPRECS 选项提供了与本文所示 DISTINCT 关键字类似的功能。然而，这些过程之间仍存在重要区别。

PROC SORT 会覆盖现有表并消除重复值，除非指定了输出表。在 BY 语句中指定的列中识别重复项，并消除除第一个 BY 组以外的所有行。除非添加 KEEP 或 DROP 选项，否则原始表中的所有列都会保留。或者，可以删除所有列值都重复的行。

带有 DISTINCT 关键字的 PROC SQL SELECT 语句仅从结果集中消除重复项；表本身保持不变。此外，DISTINCT 选项会检查指定列中的重复值，并创建一个仅包含这些列的结果集。

这使得能够运行多个查询来检查不同的重复值。在以下示例中，检查表中订单日期（ord_date）和产品代码（procode）列中的重复项。尽管这些列属于同一个 SELECT 语句的一部分，但每一列都是单独处理的。生成唯一订单日期和书籍产品代码值的计数。然后将这些计数与每列中的总条目数进行比较，以便快速确定每列的唯一值数量。

```sas
LIBNAME   bluesky 'C:\mydata\bluesky bookstore\';

SELECT    count(distinct ord_date)  'Distinct order dates',
          count(ord_date) 'Total number of order dates',
          count(distinct procode) 'Distinct products',
          count(procode) 'Total number of products'
FROM      bluesky.orders;
```

| 唯一订单日期 | 总订单日期 | 唯一产品 | 总产品 |
| --- | --- | --- | --- |
| 23 | 40 | 27 | 40 |

SELECT DISTINCT 还提供了一种简便方法，用于将涉及多表且在同一步骤中检查唯一性的复杂操作整合在一起。考虑下一个示例。在此查询中，四个表连接在一起，以确定按客户国家划分的售出书籍类别。这个单一的 SELECT 语句使用不同的公共列合并四个表，并检索国家和类别的唯一组合。在单个语句中合并两个或更多表、过滤或筛选结果以及报告唯一值的能力是 PROC SQL 所独有的。

```sas
LIBNAME "C:/mydata/bluesky bookstore";
SELECT DISTINCT address.country, stock.category
FROM   bluesky.client, bluesky.orders,
bluesky.address, bluesky.stock
WHERE  client.clientno = address.clientno
and client.clientno = orders.clientno
and orders.procode = stock.procode
and country ne 'USA';
```

| 国家 | 类别 |
| :--- | :--- |
| 澳大利亚 | 计算机 |
| 澳大利亚 | 医学 |
| 加拿大 | 艺术 |
| 加拿大 | 计算机 |
| 加拿大 | 综合 |
| 加拿大 | 医学 |
| 加拿大 | 科学 |
| 法国 | 综合 |
| 法国 | 医学 |
| 法国 | 科学 |
| 德国 | 艺术 |
| 德国 | 工程 |
| 德国 | 医学 |
| 新加坡 | 工程 |
| 新加坡 | 综合 |
| 新加坡 | 医学 |
| 英国 | 艺术 |
| 英国 | 工程 |
| 英国 | 综合 |
| 英国 | 科学 |

作为覆盖当前表的替代方案，PROC SORT 的 OUTPUT 选项提供了一种创建包含排序结果的新表的简便方法。若要使用 PROC SQL 创建一个仅包含 currency 表中 currency 列的唯一值的新表，请在 CREATE TABLE 语句的子查询的 SELECT 子句中添加 DISTINCT 关键字。比较以下等价的 PROC SORT 和 PROC SQL 语句。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

PROC SORT data=bluesky.currency out=new_table(keep=currency) NODUPKEY;
     by currency;
RUN;

* The following PROC SQL statement performs the same task;

LIBNAME bluesky "C:\mydata\bluesky bookstore\";

PROC SQL;

CREATE TABLE new_table
     AS   SELECT DISTINCT currency
          FROM bluesky.currency;

QUIT;
```

**提示：** 子查询是另一个 SQL 语句内部的 SQL 语句。在上面的示例中，SELECT 语句是一个子查询，因为它是 CREATE TABLE 语句的一部分。子查询常用于 SELECT 语句的 WHERE 子句中。有关子查询的更多信息，请参见第 5 章“处理两个或更多表”。

**提示：** 有关 CREATE TABLE 语句的更多细节，请参见第 6 章“创建和管理表和视图”。表连接在第 5 章“处理两个或更多表”中有介绍。

## 列修饰符——标签和格式

使用列标签和格式可以极大地改善通过 SQL 过程生成的报表。这些列修饰符中的一个或两个可以应用于 SELECT 子句中的每一列或表达式。它们也可以为已定义别名的列或表达式指定。

### 格式

任何 SELECT 子句中的列都可以应用标准 SAS 格式和自定义用户定义的 SAS 格式。FORMAT 关键字必须位于格式规范之前。

在下一个示例中，已指定了 SELECT 子句中三列和三个表达式的格式。查询中添加了 WHERE 子句，将报表限制为目前由 Bluesky 出版公司库存的艺术类别书籍。

```sas
LIBNAME   bluesky 'C:\mydata\bluesky bookstore';

TITLE1     'Report of value of Art Books in Stock';
TITLE2     'Bluesky Publishing Company';

SELECT       title FORMAT= $40.,
             stock,
             price FORMAT= dollar10.2,
             stock*price as totprice FORMAT= dollar12.2
FROM         bluesky.stock
WHERE        category = 'arts'
ORDER        by totprice;
```

| 库存艺术书籍价值报表 | | | |
| --- | --- | --- | --- |
| | Bluesky 出版公司 | | |
| | | | |
| 书名 | 库存 | 价格 | 总价格 |
| 终极哲学 | 100 | $9.50 | $950.00 |
| 美国的民主 | 55 | $36.00 | $1,980.00 |
| 地下经济 | 1000 | $14.50 | $14,500.00 |
| 装饰艺术 | 1500 | $16.95 | $25,425.00 |

**提示：** 可以在 TITLE 语句中指定报表标题。这些标题保持有效，直到发出新的 TITLE 语句。通过 ODS 可以提供更多的报表选项。有关 ODS 的信息在第 2 章“使用 PROC SQL”和第 8 章“第 9 版中 PROC SQL 的增强功能”中提供。

将格式应用于列或表达式的规则如下：

- FORMAT 关键字必须位于格式规范之前。
- 为了提高清晰度，在 FORMAT 关键字之后可以指定可选的等号（=）。
- 所有 SAS 标准格式以及在 PROC FORMAT 中创建的用户定义格式均可用。有关 SAS 格式的信息包含在 *SAS Language: Reference: Dictionary* 中；PROC FORMAT 在 *Base SAS Procedures Guide* 中有介绍。

PROC FORMAT 可以与在 SELECT 子句中列出的列关联格式，使用方式与在 Base SAS 中相同。然而，PROC SQL 不认可 GROUP BY 或 ORDER BY 子句中的格式。

在下一个示例中，PROC FORMAT 用于将书籍类别与指定的产品代码范围关联。

```sas
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

PROC FORMAT;
value $category
    'science'='General Science'
    'engineering'='Engineering'
    'arts' = 'General Arts'
    'medicine' = 'Medicine'
    'computer' = 'Information Technology'
    'general' = 'General Interest'
;

PROC SQL;
SELECT    distinct category "Category" format= $category.
FROM      bluesky.stock;
```

| 类别 |
| --- |
| 综合艺术 |
| 信息技术 |
| 工程 |
| 综合兴趣 |
| 医学 |
| 综合科学 |

**提示：** 使用 PROC FORMAT 定义的格式可以包含在 SELECT 语句中，以修改列值的显示外观。然而，ORDER BY 和 GROUP BY 语句中的排序和分组使用的是原始数据值。若要在 ORDER BY 或 GROUP BY 语句中使用格式值，考虑使用 CASE 表达式生成新变量。




格式化值。CASE 表达式以及 ORDER BY 和 GROUP BY 语句的详细信息将在本章稍后部分介绍。

### 标签

可以为每个列或表达式指定一个标题或标签。标签在允许的长度和字符方面具有灵活性。但是，它们只能用于在报告中生成列标题。

在下一个示例中，标签和格式已应用于 SELECT 子句中的列和表达式。LABEL 关键字及其关联的等号都是可选的。如果你仔细检查 SELECT 子句，你会发现 stock 列通过在列名后包含一个带引号的字符串来简单地关联一个标签。另一方面，title 列仅使用 LABEL 关键字。报表标题在 TITLE 语句中指定，方式与其他 Base SAS 过程的标题相同。

```sas
TITLE1    'Report on value of Art Books in Stock';
TITLE2    'Bluesky Publishing Company';

LIBNAME bluesky 'C:\\mydata\\bluesky bookstore\\';

SELECT    title LABEL 'Book Titles' FORMAT= $40.,
          stock 'Qty of Books',
          price LABEL='Book Price' FORMAT= comma10.2,
          stock*price LABEL= 'Stock Value' FORMAT= comma10.2
   FROM    bluesky.stock
   WHERE   category = 'arts';
```

Report on value of Art Books in Stock
Bluesky Publishing Company

| Book Titles | Qty of Books | Book Price | Stock Value |
|---|---:|---:|---:|
| Decorative Arts | 1500 | 16.95 | 25,425.00 |
| The Ultimate Philosophy | 100 | 9.50 | 950.00 |
| Democracy in America | 55 | 36.00 | 1,980.00 |
| The Underground Economy | 1000 | 14.50 | 14,500.00 |

> > **提示：** 标签常与下一节讨论的别名混淆。别名也是在 SELECT 子句中设置的；然而，它们的操作方式非常不同。因此，当你刚开始使用 PROC SQL 编程时，为了更清楚地将它们与别名区分开来，你可能会发现对你所有的标签使用 LABEL= *string* 很有帮助。

我不建议在没有等号的情况下使用 LABEL 关键字，因为这对刚开始学习 SQL 编程的人来说可能会被误认为是列名。如果你想避免额外的打字，请省略 LABEL 关键字，并像上述示例中 stock 列所做的那样，直接在列或表达式名称后添加你的带引号的字符串。

**警告：** 如果你在 ORDER BY 子句中包含一个带引号的标签，SAS 将报告一个警告而不是错误。ORDER BY 子句将带引号的字符串视为出现在每一行中的常数值，并执行查询。

检查你的 SAS 日志中的警告消息总是一个好主意！

适用于标题或标签使用规则如下：

- LABEL 关键字是可选的。
- 可以在 LABEL 关键字后指定一个可选的等号 (=) 以提高清晰度。
- 必须用匹配的单引号或双引号括起来
- 要在文本字符串中包含单引号，你必须用双引号括起整个标题。
- 允许空格和特殊字符，包括 ' , - , / , $ , # 和 @。
- 两者都是大小写敏感的。
- 不包含空格的文本字符串永远不会在多个行之间分割。
- 报告中的列宽将调整为适应标题中最长的文本字符串，除非也指定了 FORMAT 选项。
- 标题将分布在多行中，使用空格来辅助分隔。最长字符串的长度决定了任何单行中出现的最大字符数和空格数。

**提示：** 在创建表格时，可以为表格中的每一列关联格式和标签。这消除了指定 SELECT 语句中的列修饰符的需求。第 6 章，“创建和管理表格和视图”，详细介绍了 CREATE TABLE 语句中可用的选项。

**注意：** 在 CREATE TABLE 语句中添加的格式和标签将永久地与表格关联。每个访问该表格的 SAS 过程都将将这些格式和标签作为该表格的默认值使用。然而，它们可以在 SELECT 语句或诸如 PROC PRINT 等过程中被覆盖。

**SAS/ACCESS 和 SQL Pass-Through 设施用户**：在针对数据库发出的 CREATE TABLE 语句中应用的 SAS 格式、标签和长度不会传递到数据库。关于从 PROC SQL 在数据库内部创建表格的更多详细信息包含在附录 C，“数据库用户信息”中。

### 列或表达式别名的使用

可以为 SELECT 子句中的列或表达式应用别名。当指定别名时，会基于该列或表达式创建一个具有别名名称的新临时变量。别名仅对当前 SQL 语句有效，除非它是在 CREATE TABLE 语句的一部分的 SELECT 子句中被分配的。

> **提示**：如果你将别名分配给 CREATE TABLE 语句中形成子查询的 SELECT 子句中的表达式，该别名将成为新表格中的列名。

一旦分配了别名，它（而不是*原始列或表达式*）可以在其他 SELECT 子句中引用，例如 WHERE 和 ORDER BY 或子查询中。因此，别名可以简化复杂查询，尤其是当 SELECT 子句中包含基于嵌套函数的表达式时。

> **提示**：列标题或标签与列别名之间存在区别。如果你不包含 AS 关键字，你正在将列标签与变量关联。列标签仅用于增强输出，并且不能在 SELECT 语句中引用。

有若干条规则适用于 SELECT 子句中别名的创建：

- 别名必须由 AS 关键字先行。如果省略 AS 关键字，将在 SAS 日志中报告错误消息，如第 65 页 SAS 日志中所示。
- 别名限制为 32 个字符或更少。
- 标准 SAS 变量命名约定适用：
  - 名称中只允许使用字母、数字和下划线。
  - 变量名必须以字母或下划线开头。
- 别名可以在 SELECT 语句的 ORDER BY、GROUP BY、HAVING 和 WHERE 子句中引用。要在 WHERE 或 GROUP BY 子句中包含别名，你必须在其前面加上 CALCULATED 关键字。

在下一个示例中显示的 SELECT 语句中，库存数量 (stock) 乘以单价，以给出总库存价值。别名 totprice 被分配给该计算，并与新计算的变量关联了一个列标题。

**提示：** 可以为 SELECT 子句中的表达式同时关联别名和列标签。如果你将别名分配给表达式并省略列标签，别名将显示在输出中列的上方。

```sql
LIBNAME bluesky 'C:\\mydata\\bluesky bookstore\\';

SELECT    title, stock, price,
          stock*price as totprice 'Total Stock Value'
FROM      bluesky.stock
WHERE     stock > 500
ORDER     by totprice;
```

| title | stock | price | Total Stock Value |
|---|---|---|---|
| Women Writers | 1000 | 8.6 | 8600 |
| Risks in Life - % Gain or Loss? | 1000 | 14.3 | 14300 |
| The Underground Economy | 1000 | 14.5 | 14500 |
| Visual Basic for Beginners | 600 | 34 | 20400 |
| Start a Business Using a Computer | 1000 | 22.25 | 22250 |
| Free Thinking in Mathematics | 900 | 26.25 | 23625 |
| Decorative Arts | 1500 | 16.95 | 25425 |
| Introduction to Computer_Science | 1000 | 32.5 | 32500 |
| Unconventional treatments | 1000 | 55 | 55000 |
| The Art of Computer Programming | 1600 | 34.5 | 55200 |
| Tibetan Medicine | 2000 | 34 | 68000 |
| Book of Science and Nature | 1000 | 69 | 69000 |
| Space Sciences | 1500 | 56.25 | 84375 |
| Engineering Infrastructure Modeling | 2400 | 54.98 | 131952 |
| Managing Water Resources | 6000 | 45 | 270000 |

**提示：** 如果未将别名分配给 SELECT 子句中的表达式，生成的列将具有空白标题，除非为该表达式指定了标签。将别名分配给 SELECT 语句中生成的所有计算值是一个好的实践。虽然标签可以改善报表的外观，但它不能用于 SELECT 语句中的其他子句。





如果省略 AS 关键字，SELECT 语句将失败，并且错误信息会写入 SAS 日志，如下一个示例所示。在 PROC SQL 中，每个指定的列标签都需要用引号括起来的字符串。只有别名不加引号，并且它们前面必须有 AS 关键字。

### SAS 日志：

```sas
432 PROC SQL;
433 SELECT title, stock, price,
434        stock*price totprice
          --------
          22
ERROR 22-322: Syntax error, expecting one of the following: !, !!, &, *, **, +, ',', -, '.', /, <, <=, <>, =, >, >=, ?, AND, AS, CONTAINS, EQ, EQT, GE, GET, GT, GTT, LE, LET, LIKE, LT, LTT, NE, NET, OR, ^=, |, ||, ~=.
435 FROM      bluesky.stock
436 WHERE     stock > 500
437 ORDER     by totprice;
```

> **提示：** 在 SELECT 子句中，列标签需要加引号；列别名前面必须有 AS 关键字。

上一个示例列出了 *stock* 表中的所有行（观测）。别名也可以用在 WHERE 子句中以限制输出的行。如以下示例所示，该别名前面必须有 CALCULATED 关键字。关于 WHERE 子句的更详细讨论可以在本章后面的章节中找到。

```sas
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

SELECT    title, stock,
          price,
          stock*price as totprice
FROM      bluesky.stock
WHERE     CALCULATED totprice < 3000;
```

| title | stock | price | totprice |
|---|---|---|---|
| Democracy in America | 55 | 36 | 1980 |
| The Ultimate Philosophy | 100 | 9.5 | 950 |
| National Library of Medicine | 35 | 65.75 | 2301.25 |
| Medications and Maintenance | 30 | 86 | 2580 |
| Computer: Beginners Guide | 100 | 23.5 | 2350 |
| The Maestro | 100 | 6.95 | 695 |
| Mountaineering Skills | 200 | 5.5 | 1100 |

**提示：** CALCULATED 关键字告诉 SAS，该变量不是表中的列，而是由 SELECT 子句生成的变量。这是必要的，因为 WHERE 子句在 SELECT 子句之前被处理。因此，除非包含 CALCULATED 关键字，否则 SELECT 子句中创建的表达式对 WHERE 子句来说是不可知的。

## CASE 表达式

*一般形式：*

```text
CASE <variable>
WHEN condition THEN value|column|expression|query
<WHEN condition THEN value|column|expression|query>
<ELSE column|value|expression|query >
END
```

**提示：** ELSE 子句是可选的。如果 CASE 表达式中未包含 ELSE 子句，则对于不满足 CASE 表达式中任何 WHEN 条件的所有值，都将使用缺失值。SAS 日志中将写入以下注释：

注释：CASE 表达式没有 ELSE 子句。WHEN 子句未涵盖的情况将导致 CASE 表达式的值为缺失值。

**注意：** 如果查询中包含嵌套的 CASE 表达式，很容易忘记 ELSE 子句。

CASE 表达式的准则如下：

-   关键字 CASE 开始表达式，关键字 END 结束表达式。
-   在 WHEN 关键字之后，CASE 表达式中可以包含一个或多个条件。
-   ELSE 关键字可用于为不满足 WHEN 关键字之后所设条件的每一行设置列的值。
-   在 WHEN 或 ELSE 关键字之后，可以包含现有表中的列、常量值、表达式或子查询。
-   CASE 表达式中包含的子查询必须遵循标准准则。

**提示：** 关于子查询的信息，以及 CASE 表达式与子查询结合使用的示例，见第 5 章“使用两个或多个表”。

在下一个示例中，CASE 表达式用于格式化存储在 *Bluesky stock* 表中的图书类别。本示例中给出的 CASE 表达式的运行方式与 PROC FORMAT 相同。注意，有六本书没有指定类别。由于缺少 ELSE 关键字和值，除非与某个 WHEN 条件完全匹配，否则类别将为缺失值。

```sas
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

SELECT    CASE category
          when 'general' then 'General Subjects'
          when 'arts' then 'Arts and Philosophy'
          when 'science' then 'General Science'
          when 'medicine' then 'Medicine and Pharmacology'
          when 'engineering' then 'Engineering'
          end 'Book Category',
          category, count(prodcode) "Number of Books"
FROM      bluesky.stock
GROUP BY  category;
```

| 图书类别 | category | 图书数量 |
|---|---|---|
| Arts and Philosophy | arts | 4 |
|  | computer | 6 |
| Engineering | engineering | 4 |
| General Subjects | general | 5 |
| Medicine and Pharmacology | medicine | 6 |
| General Science | science | 5 |

**提示：** 上一个示例中报表里的行顺序由 category 值控制，而不是由 CASE 表达式中为每个类别指定的图书类别标签控制。因此，空白的图书类别显示在“Arts and Philosophy”之后，因为它的 category 值为“computer”。

下一个示例中的 CASE 表达式添加了 ELSE 关键字和值“Not Categorized”。所有与某个 WHEN 值不匹配的 category 值都将自动设置为 ELSE 值。

```sas
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

SELECT   CASE category
         when 'general' then 'General Subjects'
         when 'arts' then 'Arts and Philosophy'
         when 'science' then 'General Science'
         when 'medicine' then 'Medicine and Pharmacology'
         when 'engineering' then 'Engineering'
         else 'Not Categorized'
         end "Product Category",
         category, count(prodcode) "Number of Books"
FROM     bluesky.stock
GROUP BY category;
```

| 产品类别 | category | 图书数量 |
|---|---|---|
| Arts and Philosophy | arts | 4 |
| Not Categorized | computer | 6 |
| Engineering | engineering | 4 |
| General Subjects | general | 5 |
| Medicine and Pharmacology | medicine | 6 |
| General Science | science | 5 |

SAS/ACCESS 和 SQL 直通功能用户：并非所有版本的数据库都允许在 SQL 中使用 CASE 表达式。在某些情况下，存在类似的功能，例如 Oracle 中的 DECODE 函数。在其他情况下，CASE 表达式可在基于 SQL 的数据库专用过程语言（如 PL/SQL 或 Transact-SQL）中使用。

## FROM 子句

![img](img/7f8c1489153dfbbd285318e55a852e80_80_0.png)

FROM 子句指明 SELECT 语句可用的列来自哪个表或多个表。并非所有列都必须位于单个表中，因为 WHERE 或 ON 子句可以将两个或多个表连接在一起。但是，当两个或多个表中出现同名列时，必须指明作为该列来源的表。

**提示：** 表也可以通过 WHERE 子句，或通过 FROM 子句与 ON 子句结合使用来连接或关联。连接在第 5 章“使用两个或多个表”中有详细讨论。

注意下一个示例中，SAS 库名仅在 FROM 子句中引用。SELECT 子句中每一列的前缀仅指表名。只有当 FROM 子句中引用的多个表中存在同名列时，才需要包含此前缀。在这种情况下，需要前缀来指明哪个表是该列的来源。例如，下一个示例中的 WHERE 子句引用了一个名为 clientno 的列，该列同时存在于 client 表和 orders 表中。为了区分它们，列名前加上了表限定符。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT    orders.prodcode, orders.ord_date,
          orders.quantity, orders.totsale,
          client.cont_fst, client.cont_lst
FROM      bluesky.orders,
          bluesky.client
WHERE     orders.clientno = client.clientno
          and ord_date > '01JUL2004'd;
```

| prodcode | ord_date | quantity | totsale | cont_fst | cont_lst |
|---|---|---|---|---|---|
| 500168 | 20JUL04 | 335 | 11390 | Emily | Baird |
| 100601 | 23JUL04 | 590 | 15487.5 | Marge | Wallace |
| 400102 | 23JUL04 | 1500 | 82500 | Emily | Baird |
| 400178 | 23JUL04 | 10 | 657.5 | Gary | Smith |
| 500116 | 23JUL04 | 400 | 13600 | Curtis | Jennings |

如果你改用表别名，PROC SQL 语句会更容易理解，也更简单。下一个示例包含与上一个示例相同的 SQL 语句，但这里我们为每个表使用一个简单的单字母别名。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT    o.prodcode, o.ord_date,
          o.quantity, o.totsale,
          c.cont_fst, c.cont_lst
FROM      bluesky.orders AS o,
          bluesky.client c
WHERE     o.clientno = c.clientno;
```




虽然并非严格必要，但将表别名用作每个列的前缀（而不仅仅是公共列的前缀）可以提高可读性。如果信息取自两个或更多表，这一点尤其成立。

可以使用完整表名或其别名作为列的前缀。但是，如果 SELECT 子句列出了许多列，则首选别名，因为这样可以将查询长度保持在最小，并且更容易区分列名和表名。

在 SELECT 子句中，将别名与列或表达式关联时，AS 关键字是必需的。但是，在 FROM 子句中指定别名时，可以省略 AS 关键字。在上面的示例中，*orders* 表的别名前面有 AS 关键字，而 *client* 表的别名没有；两者同样正确。

在 FROM 子句中，最常见的错误是当 FROM 子句中出现多个表时，表名之间遗漏逗号。

在本书中，通常会加上完整表名以消除任何混淆。但是，在编程时，我始终只使用表名以及一个或两个字符的别名，并省略 AS 关键字。因此，我可以轻松地快速检查 FROM 子句中是否有成对的值后跟逗号：

```
FROM bluesky.stock s, bluesky.orders o, bluesky.client c,
    bluesky.address a
```

本章下一节将更详细地讨论 WHERE 子句。从两个或更多表中选择数据的内容在第 5 章“使用两个或更多表”中介绍。

表别名的命名准则如下：

- 表别名仅在其所指定的 SELECT 语句中有效。
- 外层 SELECT 语句中的表别名可以在相关子查询中引用。有关相关子查询的更多信息，请参见第 5 章“使用两个或更多表”。
- 可以在表名与其别名之间包含可选的 AS 关键字。
- 适用 SAS 变量命名约定。
- 别名不区分大小写。
- 如果为表定义了别名，仍然可以将表名用作列标识的一部分。
- FROM 子句中的表并非都必须有别名。
- 如果两个或更多表具有公共列名，则表别名是必需的；这是为了区分该列来自哪个表。

## WHERE 子句

- SELECT
- INTO
- FROM
- ON
- **WHERE**
- GROUP BY
- HAVING
- ORDER BY
- USING

一般形式：

```
WHERE     <CALCULATED> alias | column | expression
          COMPARISON OPERATOR
          constant |<CALCULATED> alias
          |column|expression|subquery
          <LOGICAL OPERATOR condition...>
```

WHERE 子句确定将从两个或更多表中检索哪些观测。在简单的 PROC SQL 查询中，WHERE 子句包含一个或多个条件或准则，列值必须满足这些条件或准则，否则该行将被排除在结果集之外。

WHERE 子句可以将 FROM 子句中列出的表所定义的任何列用作条件的一部分。不需要将 WHERE 子句中的列包含在 SELECT 子句中。下一个示例展示了一个带有简单 WHERE 子句的 SELECT 语句。请注意，条件是基于订购的图书数量构建的；但是，输出中仅包含产品代码（prodcode）和订购日期（ord_date）。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT    prodcode, ord_date
FROM      bluesky.orders
WHERE     quantity >= 500;
```

| prodcode | ord_date |
|---|---|
| 100340 | 09JAN03 |
| 100601 | 23JUL04 |
| 200145 | 12APR04 |
| 200345 | 10NOV03 |
| 200345 | 27SEP03 |
| 200678 | 12JUN04 |
| 300680 | 20OCT03 |
| 400102 | 23JUL04 |
| 400128 | 12APR04 |
| 400178 | 06MAY03 |
| 500120 | 06MAY03 |
| 500120 | 06SEP03 |
| 600125 | 05MAY04 |

提示：当在 SELECT 语句中添加 WHERE 子句时，SQL 优化器会在可用时使用索引来提高查询性能。有关优化器的信息，请参见第 6 章“创建和管理表与视图”。

WHERE 子句还可以包含 SELECT 子句中定义的表达式。要么必须完整重新键入该表达式，要么可以使用 CALCULATED 关键字以及 SELECT 子句中分配给该表达式的别名。使用 CALCULATED 关键字可以大大简化 WHERE 子句，这是推荐的方法。

提示：WHERE 子句在 SELECT 子句之前处理，因此 SELECT 子句中包含的表达式是未知的。需要使用 CALCULATED 关键字将处理器引导到 SELECT 子句以解析别名。

下一个示例展示了在 WHERE 子句中将 CALCULATED 关键字与表达式一起使用。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT title, stock*price as totprice
FROM bluesky.stock
WHERE CALCULATED totprice < 3000;
```

| 标题 | 总价 |
|---|---|
| 美国的民主 | 1980 |
| 终极哲学 | 950 |
| 国家医学图书馆 | 2301.25 |
| 药物与维护 | 2580 |
| 计算机：初学者指南 | 2350 |
| 大师 | 695 |
| 登山技巧 | 1100 |

**提示：** WHERE 子句可以包含 SELECT 子句中未包含的列。列可以取自 FROM 子句中列出的任何表。

## 比较运算符

可以使用比较运算符将列值与数值或字符值或另一个列值进行比较，从而构建简单条件。下表汇总的比较运算符与 SAS 语言中使用的运算符类似。

### 比较运算符

| 符号 | 助记符等效 | 定义 |
|---|---|---|
| = | EQ | 等于 |
| ^= | NE | 不等于 |
| ¬= | NE | 不等于 |
| ~= | NE | 不等于 |
| <> | NE | 不等于 |
| > | GT | 大于 |
| < | LT | 小于 |
| >= | GE | 大于等于 |
| <= | LE | 小于等于 |

> **比较运算符** 的优先级始终高于逻辑运算符，除非使用括号。

有几种可能的符号可用于表示“非”，这些符号可以组合使用，例如 NE 或“不等于”。每种都同样正确，尽管并非所有符号都适合你的终端或你的键盘上可用。下一节将列出这些符号（逻辑运算符）的完整清单。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";
```

```
SELECT prodcode 'Product Code', ord_date 'Date Ordered' format=date9.,
quantity 'Quantity' format=comma8.0, totalsale 'Order Total'
format=comma10.2
FROM bluesky.orders
WHERE ord_date = '10MAR2004'd;
```

| 产品代码 | 订购日期 | 数量 | 订单总额 |
|---|---|---|---|
| 100345 | 10MAR2004 | 180 | 11,700.00 |
| 400100 | 10MAR2004 | 350 | 15,312.50 |
| 500500 | 10MAR2004 | 70 | 1,645.00 |
| 600125 | 10MAR2004 | 100 | 1,250.00 |

> **提示：** 熟悉 SAS 语言的人可能会注意到，通常用于表示两个值之间 MAX 比较的尖括号（<>），在这里被包含在 WHERE 子句中作为 NE 的等价物。MIN（><）和 MAX（<>）比较运算符在 PROC SQL 中均无效。

用于 GE 和 LE 的 => 和 <= 比较运算符在 Base SAS 中可用，以兼容以前的版本，但在 PROC SQL 中无效。在 PROC SQL 中，等号必须位于大于号或小于号之后，如前面的比较运算符表所示。

SAS 9 中引入了一个新的字符比较运算符 =:。它允许你查找字符串的第一个字符与指定字符匹配的实例。此运算符在 PROC SQL 中无效。在 PROC SQL 中，子字符串（SUBSTR 或 SUBSTRN）函数提供相同的功能。下一个示例提供了一个使用 =: 运算符的 DATA 步示例以及等效的 PROC SQL 语句。



```
LIBNAME bluesky "C:\mydata\bluesky bookstore";
* The names data set would contain only those clients whose first name begins with A;
```

```
DATA names;
SET bluesky.client;
IF cont_fst = 'A';
RUN;
* The following substring function would give the same results;
```

```
PROC SQL;
SELECT *
FROM bluesky.client
WHERE SUBSTR(cont_fst,1,1) = 'A';
```

**提示：** SAS 9 中引入了新的子字符串函数 SUBSTRN。它处理非正数和缺失的长度与位置值的方式不同于其前身 SUBSTR 函数。SUBSTR 函数仍然可用。有关版本 9 中引入的功能的更多信息，请参见第 8 章“版本 9 中的 PROC SQL 增强”。

## 逻辑（布尔）运算符

逻辑或布尔运算符可用于将一系列条件连接在一起。有两个主要运算符，AND 和 OR，并且每个运算符都可以与 NOT 运算符组合。运算符符号及其助记符等价形式如下表所示：

| 符号 | 助记符等价形式 |
| :--- | :--- |
| & | 与 |
| \|, \|\| | 或 |
| ! | 非 |
| ^ | 非 |
| ~ | 非 |

![](img/7f8c1489153dfbbd285318e55a852e80_87_0.png)

这些运算符会使表达式求值为 TRUE 或 FALSE。当使用 AND 运算符连接两个条件时，只有两个条件都为 TRUE，该观测或行才会包含在报告中。下一个示例展示了一个 WHERE 子句，用于限制从 orders 表中检索的行。只有同时满足涉及数量和订购日期的两个条件，才能在 SAS 输出中报告该行。

```
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

SELECT prodcode 'Product Code',
       ord_date 'Date Ordered' format=date9.,
       quantity 'Quantity' format=comma8.0,
       totsale 'Order Total' format=comma10.2
FROM bluesky.orders
WHERE quantity > 200 and ord_date = '10MAR2004'd;
```

| 产品代码 | 订购日期 | 数量 | 订单总额 |
|---|---|---|---|
| 400100 | 10MAR2004 | 350 | 15,312.50 |

然而，如果 WHERE 子句中包含两个由 OR 运算符连接的条件，则只需两个条件中的一个为真。在下一个示例中，订购数量必须大于 1000，或者订购日期必须为 2004 年 3 月 10 日。

```
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

SELECT prodcode 'Product Code',
       ord_date 'Date Ordered' format=date9.,
       quantity 'Quantity' format=comma8.0,
       totsale 'Order Total' format=comma10.2
FROM bluesky.orders
WHERE quantity > 1000 or ord_date = '10MAR2004'd;
```

| 产品代码 | 订购日期 | 数量 | 订单总额 |
|---|---|---|---|
| 200345 | 10NOV2003 | 1,400 | 76,972.00 |
| 300680 | 20OCT2003 | 2,900 | 3,390.00 |
| 100345 | 10MAR2004 | 180 | 11,700.00 |
| 400100 | 10MAR2004 | 350 | 15,312.50 |
| 500500 | 10MAR2004 | 70 | 1,645.00 |
| 600125 | 10MAR2004 | 100 | 1,250.00 |
| 400128 | 12APR2004 | 1,230 | 41,820.00 |
| 200678 | 12JUN2004 | 5,000 | 225,000.00 |
| 400102 | 23JUL2004 | 1,500 | 82,500.00 |

由 AND 运算符连接的条件会在由 OR 运算符连接的条件之前求值。使用括号时，括号内的表达式或条件会先求值。

使用逻辑运算符连接两个以上的条件可能会导致非常复杂的条件集。特别是在复杂条件集中使用 OR 或 NOT 运算符时，查询可能难以正确编写，结果也可能难以解释。在这些情况下，强烈建议使用括号，以确保条件的正确处理顺序。

提示：如果要检查某列是否匹配多个值，下一节介绍的 IN 运算符比 OR 运算符是更好的选择。

接下来两个示例展示了使用括号时 SQL 查询结果可能有何不同。在以下示例中，行必须满足以下条件之一才能包含在报告中：

- 1. 数量大于 1000，且订购日期为 2004 年 3 月 10 日。
- 2. 订购日期为 2004 年 7 月 23 日。

```
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

SELECT    prodcode 'Product Code' ,
          ord_date 'Date Ordered' format=date9.,
          quantity 'Quantity' format=comma8.0,
          totsale 'Order Total' format=comma10.2
FROM      bluesky.orders
WHERE     quantity > 1000 and ord_date = '10MAR2004'd
          or ord_date = '23JUL2004'd;
```

| 产品代码 | 订购日期 | 数量 | 订单总额 |
|---|---|---|---|
| 100601 | 23JUL2004 | 590 | 15,487.50 |
| 400102 | 23JUL2004 | 1,500 | 82,500.00 |
| 400178 | 23JUL2004 | 10 | 657.50 |
| 500116 | 23JUL2004 | 400 | 13,600.00 |

在 ord_date 条件周围添加括号后，运算符的处理顺序被覆盖。在下一个示例中，行必须同时满足以下两个条件才能包含在报告中：

- 1. 订购日期为 2004 年 3 月 10 日或 2004 年 7 月 23 日。
- 2. 数量必须大于 1000。

```
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

SELECT prodcode 'Product Code',
       ord_date 'Date Ordered' format=date9.,
       quantity 'Quantity' format=comma8.0,
       totsale 'Order Total' format=comma10.2
FROM bluesky.orders
WHERE quantity > 1000
      and (ord_date = '10MAR2004'd
      or ord_date = '23JUL2004'd);
```

| 产品代码 | 订购日期 | 数量 | 订单总额 |
|---|---|---|---|
| 400102 | 23JUL2004 | 1,500 | 82,500.00 |

下一个示例展示了一个可能出现的问题。请注意，尽管 WHERE 子句中列出的条件旨在将结果限制为仅两个日期下的订单，但报告了所有行。原因是什么？WHERE 子句中的一个条件中省略了 ord_date 列名。

**警告：** 为同一列创建使用多个 OR 运算符的 WHERE 子句时要小心。如果忘记包含列名，WHERE 子句中的值将作为字符或数字字面量求值。由于这始终为真，因此每一行都满足条件。

更糟的是，由于语句的语法正确，SAS 日志不会记录错误或警告消息。

```
PROC SQL;
OPTIONS obs=10;
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

SELECT prodcode 'Product Code',
       ord_date 'Date Ordered' format=date9.,
       quantity 'Quantity' format=comma8.0,
       totsale 'Order Total' format=comma10.2
FROM bluesky.orders
WHERE quantity > 1000 and
      ord_date = '10MAR2004'd or '23JUL2004'd;

QUIT;
```

| 产品代码 | 订购日期 | 数量 | 订单总额 |
| :--- | :--- | :--- | :--- |
| 300456 | 07FEB2003 | 300 | 2,850.00 |
| 300680 | 06MAY2003 | 150 | 2,175.00 |
| 400178 | 06MAY2003 | 500 | 32,875.00 |
| 500120 | 06MAY2003 | 600 | 20,700.00 |
| 200345 | 10NOV2003 | 1,400 | 76,972.00 |
| 300680 | 20OCT2003 | 2,900 | 3,390.00 |
| 400100 | 15MAR2003 | 125 | 5,468.75 |
| 400128 | 11APR2003 | 200 | 6,800.00 |
| 400100 | 11APR2003 | 200 | 8,750.00 |
| 600125 | 24JUN2003 | 350 | 2,432.50 |

**提示：** 在上面的示例中添加了 OPTIONS OBS=10 语句，以将报告的结果限制为 10 行。此查询返回 `orders` 表中的每一行。

该选项在整个 SAS 会话中保持有效，无论您运行的是 PROC SQL 还是其他 DATA 步或过程。要重置该选项以便返回所有行，请在 SELECT 语句之前添加语句 OPTIONS OBS=MAX。

您可能想知道为什么第一个条件“quantity > 1000”被忽略了。回想一下，AND 运算符会在 OR 运算符之前处理。省略 ord_date 列名会导致对字面量（'23JUL2004'd）求值。由于此条件对每一行都为 TRUE，并且它通过 OR 与数量条件相连，因此报告每一行。

下一个示例展示了一个 WHERE 子句，其中某个条件中省略了列名。但是，在这种情况下，订购日期条件被括在括号中。尽管对于每一行，括号内的条件仍然得到 TRUE 结果，但括号会覆盖 AND 和 OR 运算符的正常处理顺序，只有同时满足第一个条件的行才会包含在报告中。



# 第 3 章 理解 SELECT 语句

LIBNAME bluesky "C:\mydata\bluesky bookstore";
SELECT prodcode 'Product Code',
ord_date 'Date Ordered' format=date9.,
quantity 'Quantity' format=comma8.0,
totsale 'Order Total' format=comma10.2
FROM bluesky.orders
WHERE quantity > 1000 AND
(ord_date='10MAR2004'd OR ord_date='12JUN2004'd);

| 产品代码 | 订购日期 | 数量 | 订单总额 |
| --- | --- | --- | --- |
| 200345 | 10NOV2003 | 1,400 | 76,972.00 |
| 300680 | 20OCT2003 | 2,900 | 3,390.00 |
| 400128 | 12APR2004 | 1,230 | 41,820.00 |
| 200678 | 12JUN2004 | 5,000 | 225,000.00 |
| 400102 | 23JUL2004 | 1,500 | 82,500.00 |

## IN 运算符

IN 比较运算符可以减少输入量和混淆。请考虑下一个示例中所示的 WHERE 子句。如后续示例所示，使用 IN 运算符可以更简洁地编写相同的条件。

LIBNAME bluesky "C:\mydata\bluesky bookstore";
SELECT prodcode 'Product Code',
ord_date 'Date Ordered' format=date9.,
quantity 'Quantity' format=comma8.0,
totsale 'Order Total' format=comma10.2
FROM bluesky.orders
WHERE quantity >= 1000 and
(ord_date='10MAR2004'd or ord_date= '23JUL2004'd
or ord_date= '12JUN2004'd or ord_date= '12APR2004'd
or ord_date= '12MAY2004'd);

LIBNAME bluesky "C:\mydata\bluesky bookstore";
SELECT prodcode 'Product Code',
ord_date 'Date Ordered' format=date9.,
quantity 'Quantity' format=comma8.0,
totsale 'Order Total' format=comma10.2
FROM bluesky.orders
WHERE quantity >= 1000 and
ord_date IN ('10MAR2004'd,'23JUL2004'd,
'12JUN2004'd,'12APR2004'd,'12MAY2004'd);

| 产品代码 | 订购日期 | 数量 | 订单总额 |
|---|---|---|---|
| 400128 | 12APR2004 | 1,230 | 41,820.00 |
| 200678 | 12JUN2004 | 5,000 | 225,000.00 |
| 400102 | 23JUL2004 | 1,500 | 82,500.00 |

注意，使用 IN 运算符有几个优点。首先，ord_date 条件更易于编写和理解。其次，我们消除了第一个 WHERE 子句中因连接 quantity 和 ord_date 条件的逻辑运算符而包含的括号。尽管并非总是可行，但使用 IN 运算符通常会使整个 WHERE 子句更简单。

助记符 NOT 运算符可以与 IN 运算符结合使用，以增加功能。在下一个示例中，WHERE 子句已被重写，以排除括号中列出的订购日期。

LIBNAME bluesky 'C:\mydata\bluesky bookstore\';
SELECT prodcode 'Product Code',
ord_date 'Date Ordered' format=date9.,
quantity 'Quantity' format=comma8.0,
totsale 'Order Total' format=comma10.2
FROM bluesky.orders
WHERE quantity >= 1000 and
(ord_date NOT IN('10MAR2004'd,'23JUL2004'd,'12JUN2004'd,
'12APR2004'd,'12MAY2004'd));

| 产品代码 | 订购日期 | 数量 | 订单总额 |
|---|---|---|---|
| 200345 | 10NOV2003 | 1,400 | 76,972.00 |
| 300680 | 20OCT2003 | 2,900 | 3,390.00 |
| 500120 | 06SEP2003 | 1,000 | 34,500.00 |

## 单函数

诸如 SCAN 和 FLOOR 这类每行产生一个值的单函数允许在 WHERE 子句中使用。下一个示例给出了在 WHERE 子句中使用 SCAN 函数的示例，通过 ISBN 编号限制报告的图书。SCAN 函数使用短横线 (-) 作为分隔符，将 ISBN 分隔成“单词”或片段。仅报告第四段中包含数字 2 的图书，例如 1-7890-1209-2。

有关单函数的更多信息，请参阅第 4 章“函数”。此外，有关函数用法的全面信息包含在《SAS 语言参考：字典》中。

LIBNAME bluesky 'C:\mydata\bluesky bookstore\';
SELECT title, category, stock
FROM bluesky.stock
WHERE scan(isbn,3) = '1209';

| 标题 | 类别 | 库存 |
|---|---|---|
| The Art of Computer Programming | computer | 1600 |

**提示：** 注意，上一个示例中的 WHERE 子句包含一个未在 SELECT 子句中列出的列。SELECT 子句指定要报告或显示的列，而 WHERE 子句使用未显示的列来限制从表中所选的行。与其他 SAS 报告过程和工具一样，不必在报告中包含用于操纵或限制输出的所有变量。

## BETWEEN-AND 运算符

WHERE 子句条件通常检查给定范围内的值。该条件可以使用 LESS THAN 和 GREATER THAN 运算符的组合来构建。然而，使用 BETWEEN-AND 运算符来建立条件通常更容易。

以下两个 WHERE 子句是等效的：

WHERE variable >= value AND variable <= value

WHERE variable BETWEEN value AND value

BETWEEN-AND 运算符定义一个包含端点的范围。下一个示例中的报告包括 2003 年 2 月 1 日至 2003 年 4 月 30 日（含）之间下的订单。

LIBNAME bluesky "C:\mydata\bluesky bookstore\";
SELECT prodcode, ord_date, clientno
FROM bluesky.orders
WHERE ord_date between '01FEB2003'd and '30APR2003'd;

| 产品代码 | 订购日期 | 客户编号 |
|---|---|---|
| 300456 | 07FEB03 | 1001 |
| 300456 | 07FEB03 | 3007 |
| 400100 | 15MAR03 | 4008 |
| 400100 | 11APR03 | 5005 |
| 400128 | 11APR03 | 7008 |

与 GREATER THAN 和 LESS THAN 运算符一样，BETWEEN-AND 可以与 NOT 结合使用。范围同样是包含端点的，结果是范围之外的行。在下一个示例中，添加了 NOT 关键字，生成 2003 年 2 月 1 日之前和 2004 年 4 月 30 日之后的所有订单报告。报告中的行数已通过 OBS=10 选项限制为 10。

PROC SQL;
OPTIONS OBS=10;
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
SELECT prodcode, ord_date, clientno
FROM bluesky.orders
WHERE ord_date NOT between '01FEB2003'd and '30APR2004'd;
QUIT;

| 产品代码 | 订购日期 | 客户编号 |
|---|---|---|
| 300678 | 09JAN03 | 8003 |
| 100340 | 09JAN03 | 8003 |
| 600125 | 05MAY04 | 2010 |
| 500127 | 07JUN04 | 2010 |
| 500168 | 20JUL04 | 5005 |
| 400345 | 11MAY04 | 4008 |
| 100890 | 12MAY04 | 3007 |
| 100340 | 12JUN04 | 8003 |
| 200678 | 12JUN04 | 3007 |
| 300289 | 12JUN04 | 6090 |

**提示：** 使用 BETWEEN-AND 运算符时，始终将最低值放在前面，以提高可读性。

## IS NULL 或 IS MISSING 运算符

在前面每个 WHERE 子句示例中，列会与其他列进行比较，或与一个或多个数值或字符值进行比较。然而，如果列值缺失或未定义，则无法评估这样的 WHERE 条件。IS NULL 运算符是 ANSI 标准中用于检查缺失或未定义值的方法。其否定形式 NOT IS NULL 用于仅检索列值非缺失的行。

在下一个示例中，IS NULL 运算符用于查找 *货币* 表中数值汇率（exchrate）列的缺失值。

LIBNAME bluesky 'C:\mydata\bluesky bookstore\';
SELECT *
FROM bluesky.currency
WHERE exchrate is null;

| 货币 | 日期 | 汇率 |
|---|---|---|
| AUD | 01FEB03 | . |
| EUR | 01APR03 | . |

在 PROC SQL 中，可以用 IS MISSING 运算符替代 IS NULL 运算符来搜索未定义的字符值和数值。IS MISSING 和 NOT IS MISSING 运算符还可用于检查 SAS 表和数据集定义的特殊缺失值。尽管 IS MISSING 运算符适用于 PROC SQL，但它并非在所有 SQL 查询中都被普遍接受。

**提示：** NOT IS MISSING 和 NOT IS NULL 也可以写成 IS NOT MISSING 和 IS NOT NULL。我更喜欢将 NOT 放在前面来编写这些运算符，这样我可以更容易地区分这些运算符的否定形式。

下一个示例中的代码使用 IS MISSING 运算符检查 client 表中 fax 列的未定义字符值。

LIBNAME bluesky 'C:\mydata\bluesky bookstore\';
SELECT company,
cont_fst||cont_lst "Contact Name",
phone
FROM bluesky.client
WHERE fax is missing;

| 公司 | 联系人姓名 | 电话 |
|---|---|---|
| Chicago State University | Holee Davis | 312-756-789 |
| National University of Singapore | John Clements | 874-2339 |

**注意：** SAS/ACCESS 或 SQL Pass-Through 设施的用户：在传递给关系数据库系统处理的查询中，必须使用 IS NULL 和 NOT IS NULL 运算符，而不是 IS MISSING 和 NOT IS MISSING 运算符。

**警告：** 当 WHERE 子句包含 IS NULL 或 NOT IS NULL 条件时，并非所有数据库都会使用可用的索引。有关索引使用详细信息以及检查查询执行计划的方法，请查阅数据库系统的文档。

## LIKE 运算符

LIKE 运算符用于便于对包含字符值的列进行模式匹配搜索。如下所示，通配符用于按位置指示字符串中的未知字符。




## 通配符

- `%`：任意 0 个或多个字符组成的序列
- `_`：任意单个字符

LIKE 操作符的使用准则如下：

- 与通配符一并包含的字符必须与列中的值大小写一致。
- 引号内字符串中的字符区分大小写。
- 所有通配符都与字符串一起包含在引号内。
- 通配符可以组合使用。
- 若要搜索通配符本身，需要在 LIKE 条件中添加 ESCAPE 子句。

**提示：** 转义字符自 SAS Release 8.2 起就已可用。关于转义字符的更多信息见本节后续内容。

通配符比其他模式匹配函数（例如 SUBSTRN 或 SCAN）提供了更大的灵活性。后两个函数都要求了解字符串在列值中的位置。而通配符可以替换列中的一个或多个有效字符（包括特殊字符），且不受位置限制。

下一个例子是在 *stock*（库存）表的 title 列中搜索所有包含单词“Computer”的书名。注意，匹配的记录中该单词前后都出现了其他单词。之所以能这样，是因为在字符串“Computer”的前后都包含了百分号（%）通配符。

```sql
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

SELECT    isbn, title, prodcode
FROM      bluesky.stock
WHERE     title like '%Computer%';
```

| ISBN | 书名 | 产品代码 |
| --- | --- | --- |
| 1-7890-1209-0 | 计算机编程艺术 | 500120 |
| 1-7890-1378-x | 计算机新用户指南 | 500127 |
| 1-7890-5634-9 | 使用计算机创业 | 500238 |
| 1-7890-2829-9 | 计算机：初学者指南 | 500500 |
| 1-7890-3473-6 | 计算机科学导论 | 500890 |

**提示：** 当 LIKE 和 NOT LIKE 操作符包含在 WHERE 子句中时，可以使用索引来提升性能。关于索引及其用法的信息见第 6 章“创建和管理表与视图”。

下一个例子展示的是同一条 SELECT 语句，但在单词“Computer”前只有一个 % 通配符。注意，结果报告中只包含库存表中以单词“Computer”结尾的那一个书名。此外，以“Computers”结尾的书名也被排除在外，因为该单词后面多了一个字母。

```sql
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

SELECT   isbn, title, prodcode
FROM     bluesky.stock
WHERE    title like '%Computer';
```

| ISBN | 书名 | 产品代码 |
| --- | --- | --- |
| 1-7890-5634-9 | 使用计算机创业 | 500238 |

**提示：**“%Computer”与“%computer”是有区别的。引号中的字符串区分大小写，只有在大小写和字符（包括空格）完全一致时才算匹配。

若要把未知字符限制为一个字母，则改用下划线（_）通配符。下一个例子展示了使用下划线通配符查找所有长度恰好为 3 个字符且以“EX”开头的配送代码。

```sql
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

SELECT    *
FROM      bluesky.shipping
WHERE     delcode like 'EX_';
```

del

| 代码 | 配送类型 | 费用 |
| --- | --- | --- |
| EXE | 2 日快递 | 15 |
| EXP | 快递邮件 | 10 |
| EXA | 航空快递 | 15 |

被声明为字符类型的表列，如果值的长度小于声明的长度，则该值会用尾部空格补齐。例如，如果你声明一个长度为 3 的字符列，随后往该列中放入一个只含 2 个字符的值，那么这个值会包含一个尾部空格。由于空格被视为有效字符，它们会匹配 _ 通配符。

下一段示例代码中的 WHERE 子句给出了一个使用库存表 title 列的例子。title 列声明的长度为 50，以便容纳各种各样的书名。因此，以“Computer”而非“Computers”结尾的书名也符合条件。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT    isbn, title, prodcode
FROM      bluesky.stock
WHERE     title like '%Computer_';
```

| ISBN | 书名 | 产品代码 |
| --- | --- | --- |
| 1-7890-1378-x | 计算机新用户指南 | 500127 |
| 1-7890-5634-9 | 使用计算机创业 | 500238 |

为避免这种情况，可以对该字符列应用 TRIM 函数，以消除所有尾部空格。修订后的 SELECT 语句及相应的报告见下例。

```sql
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

SELECT isbn, title, prodcode
FROM bluesky.stock
WHERE trim(title) like '%Computer_';
```

| ISBN | 书名 | 产品代码 |
| --- | --- | --- |
| 1-7890-1378-x | 计算机新用户指南 | 500127 |

也可以把多个下划线通配符一起使用，以表示若干个未知字符。下一个例子展示了使用多个下划线符号来精确指示所搜索值前后各有多少个字符。

**提示：** 也可以使用子串（SUBSTR 或 SUBSTRN）函数写出等价的条件。子串函数的完整说明见第 4 章“函数”。

```sql
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

SELECT isbn, title, prodcode
FROM bluesky.stock
WHERE prodcode like '___1__';
```

| ISBN | 书名 | 产品代码 |
| --- | --- | --- |
| 1-7890-1290-2 | 空间科学 | 200145 |
| 1-7890-3891-x | 学校医学教育 | 400100 |
| 1-7890-7893-8 | 非传统疗法 | 400102 |
| 1-7890-5475-3 | 藏医药 | 400128 |
| 1-7890-3479-5 | 国家医学图书馆 | 400178 |
| 1-7890-1209-0 | 计算机编程艺术 | 500120 |
| 1-7890-1378-x | 计算机新用户指南 | 500127 |
| 1-7890-7648-x | Visual Basic 初学者指南 | 500168 |
| 1-7890-4578-9 | 生活中的风险——% 收益还是损失？ | 600123 |
| 1-7890-3007-2 | 大师 | 600125 |

## 转义字符

但是，如果你想查找匹配或包含百分号（%）或下划线（_）通配符本身的条目，该怎么办呢？转义字符会强制把紧随其后的字符按字面含义解释，而不是当作通配符。在添加到 LIKE 条件中的转义子句里，可以指定任意单个字符，或任何求值结果为单个字符的表达式作为转义字符。

> **提示：** 指定的转义字符仅对它所在的那个 LIKE 条件有效。每次需要转义字符时，都必须在转义子句中指定。转义子句通常添加到 SELECT 语句的 WHERE 或 HAVING 子句中。

下一个例子中的 SELECT 语句用于搜索包含下划线（_）和百分号（%）通配符字符的字符串的书名。在第一个 LIKE 条件中，星号是该条件所定义的转义符号。它位于下划线之前，迫使下划线从通配符转换为普通字符。注意，该条件中还包含一个百分号通配符，它不受转义子句的影响。

在第二个 LIKE 条件中，搜索包含百分号的标题时与百分号通配符配合使用。只有紧跟在井号（该条件所定义的转义符号）之前的那个百分号才按字面解释。同一组引号中的第一个和最后一个百分号被当作通配符处理。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT    title
FROM      bluesky.stock
WHERE     title like '%Computer_%' escape '*'
          or title like '%#%%' escape '#';
```

| 书名 |
| --- |
| 10% 的解决方案 |
| 计算机科学导论 |
| 生活中的风险——% 收益还是损失？ |

> **提示：** 觉得容易混淆吗？那就为所有 LIKE 子句选择一个标准的转义字符（例如星号），而不要在 PROC SQL 查询中不断更换转义字符。





## 字符串比较运算符

SAS/ACCESS 和 SQL 直通功能用户：每个关系数据库系统都有一个默认的转义字符。如果你要将 SELECT 语句传递给数据库进行处理，应使用该数据库专用的转义字符，并省略转义子句。

当通过 LIBNAME 语句建立与数据库的连接时，针对数据库发出的 SELECT 语句中可以同时包含转义字符和转义子句。

对于两个长度不同的字符串之间的比较，可以使用截断字符串比较运算符来完成。在比较发生之前，较长的字符串会被截断，以匹配较短字符串的长度。下表汇总了这些新的比较运算符。

| 比较运算符 | 定义 |
|---|---|
| EQT | 等于 |
| GTT | 大于 |
| LTT | 小于 |
| GET | 大于或等于 |
| LET | 小于或等于 |
| NET | 不等于 |

在新的示例中，使用 EQT 比较运算符查找以字母“Medi”开头的书名。传统上，这种部分字符串比较需要使用子字符串函数（SUBSTR 或 SUBSTRN），或者使用带通配符的 LIKE 条件来完成。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

SELECT     title
FROM       bluesky.stock
WHERE      title EQT 'Medi';
```

![](img/7f8c1489153dfbbd285318e55a852e80_103_0.png)

**提示：** 这些比较运算符自 SAS Release 8.2 起提供，只能用于字符串与字符串之间的比较。

**SAS/ACCESS 和 SQL 直通功能用户：** 如果通过 LIBNAME 语句建立了连接，这些比较运算符可以应用于驻留在数据库中的表。但是，由于它们不是 ANSI 标准运算符，因此不能在使用 SQL 直通功能传递给 RDBMS 处理的内部 SELECT 语句中使用。有关将 PROC SQL 与数据库结合使用的更多信息，请参阅附录 C“数据库用户信息”。

## CONTAINS 运算符

CONTAINS 运算符也允许进行模式匹配；但是，它不包含位置元素。它会在整个列值中搜索给定的字符串。只有当列值包含与给定完整字符串完全匹配的内容时，才会检索该列值。

**提示：** CONTAINS 运算符可以用问号 (?) 表示，但这并不直观。我总是很难记住问号是否表示程序中需要我重新检查的内容。

如果列值的大小写不同，或者列在匹配字符串的字符之间包含一个或多个空格，则不会匹配成功。在下一个示例中，WHERE 子句条件将 *stock* 表返回的行限制为书名中包含字符串“Medi”的行。注意，该字符串可以出现在书名的任何位置。但是，第一个字符必须大写。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

SELECT isbn, title, prodcode
FROM bluesky.stock
WHERE title contains 'Medi';
```

| ISBN | 书名 | 产品代码 |
| :--- | :--- | :--- |
| 1-7890-3891-x | Medical Education in School | 400100 |
| 1-7890-5475-3 | Tibetan Medicine | 400128 |
| 1-7890-3479-5 | National Library of Medicine | 400178 |
| 1-7890-3467-1 | Medications and Maintenance | 400345 |

下一个示例中的 SELECT 语句在 WHERE 子句中使用了 CONTAINS 运算符，以便在 address 表的 e-mail 列中搜索通配符下划线。

```sql
LIBNAME bluesky "C:\\mydata\\bluesky bookstore\\";

SELECT    clientno, email
FROM      bluesky.address
WHERE     email contains '_';
```

| 客户编号 | 电子邮箱 |
| --- | --- |
| 6090 | g_smith@home.com |

CONTAINS 运算符还支持搜索百分号 (%) 字符，这是另一个通配符。在下一个示例中，WHERE 子句中使用了 CONTAINS 运算符，从 Bluesky Publishing Company 的库存表中检索书名为“The 10% Solution”的图书。

```sql
LIBNAME bluesky "C:\\mydata\\bluesky bookstore\\";

SELECT    title
FROM      bluesky.stock
WHERE     title contains '%';
```

| 书名 |
| --- |
| The 10% Solution |
| Risks in Life - % Gain or Loss? |

**SAS/ACCESS 和 SQL 直通功能用户：** 如果通过 LIBNAME 语句建立了连接，CONTAINS 运算符也可以应用于驻留在数据库中的表。但是，由于它不是 ANSI 标准运算符，因此不能在使用 SQL 直通功能传递给 RDBMS 处理的内部 SELECT 语句中使用。有关将 PROC SQL 与数据库结合使用的更多信息，请参阅附录 C“数据库用户信息”。

### SOUNDS-LIKE 运算符

SOUNDS-LIKE 运算符 (=*) 在检索可能存在轻微拼写差异的值时很有帮助。它只能应用于包含字符串的列。它使用 Soundex 算法将字符字段列中的每个值与指定的字符串进行比较。虽然它并不总能返回每一种变体，但它可以是一个很有价值的工具，尤其是在检查拼写错误的列值时。

下一个示例展示了对听起来像 Johnson 的作者姓氏的搜索。注意，该 SQL 查询返回了一个发音相似的名字 Jensen。

```
LIBNAME bluesky 'C:\\mydata\\bluesky bookstore\\';

SELECT    title, auth_lst, auth_fst
FROM      bluesky.stock
WHERE     auth_lst =* 'Johnson';
```

| 书名 | 作者姓 | 作者名 |
|---|---|---|
| The Ultimate Philosophy | Johnson | Cory |
| Introduction to Computer_Science | Jensen | April |

**SAS/ACCESS 和 SQL 直通功能用户：** 如果通过 LIBNAME 语句建立了连接，SOUNDS-LIKE 运算符也可以应用于驻留在数据库中的表。但是，由于它不是 ANSI 标准运算符，因此不能在使用 SQL 直通功能传递给 RDBMS 处理的内部 SELECT 语句中使用。有关将 PROC SQL 与数据库结合使用的更多信息，请参阅附录 C“数据库用户信息”。

### 复杂查询

可以构建复杂的 PROC SQL 查询，以从 FROM 子句中包含的两个或多个表或 FROM ON 子句组合中检索信息。将匹配两个或多个表中等价列值的条件添加到 WHERE 子句中，以连接这些表。或者，也可以使用 ON 子句来进行连接。表一旦连接，就会被视为一个大的表，查询中可以引用任意表中的所有列。

**提示：** 第 5 章“使用两个或多个表”详细讨论了表连接。

还可以将使用 FROM 子句中引用的表所包含的任意列组合的附加条件添加到 WHERE 子句中。下一个示例给出了一个包含 4 个表中列的复杂查询示例。WHERE 子句指定了表的连接条件，同时还限制了图书类别和销售数量。注意，WHERE 子句条件中包含的 quantity 列并不属于报表的一部分。

```
LIBNAME bluesky 'C:\\mydata\\bluesky bookstore\\';

SELECT s.title "Title" format=$25.,
       c.company "Customer" format=$35.,
       a.city "Location" format=$12.,
       o.totsale "Total Sale" format=dollar10.2
   FROM bluesky.orders o,
        bluesky.address a,
        bluesky.client c,
        bluesky.stock s
   WHERE o.clientno = a.clientno
     and a.clientno = c.clientno
     and o.prodcode=s.prodcode
     and s.category in ('arts', 'general')
     and o.quantity >=100;
```

| 书名 | 客户 | 地点 | 总销售额 |
|---|---|---|---|
| The Ultimate Philosophy | University of Texas | Austin | $2,850.00 |
| The Underground Economy | University of Texas | Austin | $2,175.00 |
| The Underground Economy | Chicago State University | Chicago | $3,390.00 |
| The Maestro | Chicago State University | Chicago | $8,580.00 |
| The Maestro | Heffers Booksellers | Cambridge | $2,432.50 |
| Women Writers | National University of Singapore | Singapore | $885.80 |
| The Maestro | National University of Singapore | Singapore | $1,250.00 |
| Decorative Arts | Lawrence Books | Vancouver | $4,661.25 |

**SQL 直通功能用户：** 虽然在使用 SQL 直通功能时，内部和外部 SELECT 语句都可以包含 WHERE 子句来筛选数据子集，但子集筛选应在数据库端完成。

内部 SELECT 语句中的 WHERE 子句会限制 SAS 会话中可用的行。外部 SELECT 语句 WHERE 子句中的条件会应用于内部 SELECT 语句返回给 SAS 会话的数据库表行。如果你的数据库非常大，这可能导致性能不佳。





## ORDER BY 子句

SELECT
INTO
FROM
ON
WHERE
GROUP BY
HAVING
ORDER BY
USING;

**通用形式：**

ORDER BY 列|表达式|别名|位置 <ASC|DESC>
            <,列|表达式|别名|位置 <ASC|DESC>...>;

ORDER BY 子句用于对 SELECT 语句检索到的行进行排序。

ORDER BY 子句的准则如下：

-   子句中指定一个或多个表列；列不必包含在 SELECT 子句中即可添加到 ORDER BY 子句。
-   可以引用在 SELECT 子句中分配给列或表达式的别名。
-   可以使用对 SELECT 子句中列的位置引用，而不是使用列名、表达式名称或别名。
-   可以指定 ORDER BY 子句中列出的每个列或表达式的排序顺序为升序或降序。
-   默认排序顺序为升序。
-   可以设置 SORTSEQ 选项来控制排序。可以指定可用选项之一，例如 REVERSE、ASCII 和 SPANISH，或者用户可以使用 TRANTAB 过程创建自己的排序序列。

**提示：** 若要更改存储在原生 SAS 数据集中的表中的数据排序顺序，请选择以下任一章节：

-   使用 PROC SORT 语句中的 OUT 选项，使用相同的名称覆盖现有数据集。
-   使用包含 **ORDER BY** 子句的子查询创建一个新表。

```sql
CREATE TABLE <newtable> as
(SELECT * FROM <original table> ORDER BY <col1,
    col2...coln)
```

有关 CREATE TABLE 语句的更多信息，请参阅第 6 章“创建和管理表和视图”。

PROC SQL 查询结果并不总是按照表中存储的顺序返回。许多与存储和处理相关的因素可能会影响默认顺序。ORDER BY 子句允许您按一个或多个列或表达式对结果进行排序。下一个示例中的代码包含一个 SELECT 语句，该语句按 company 列的值对从 client 表返回的行进行排序。

```sql
LIBNAME   bluesky "C:\mydata\bluesky bookstore\";

SELECT    company "Company", phone "Phone",
          cont_fst "First Name", cont_lst "Last Name"
FROM      bluesky.client
ORDER BY company;
```

| 公司 | 电话 | 名 | 姓 |
|---|---|---|---|
| Chicago State University | 312-756-7890 | Holee | Davis |
| Cosmos 2000 | 33-14-362-1899 | Curtis | Jennings |
| Heffers Booksellers | 01223-568568 | Marge | Wallace |
| Heymann's | 49-30-8252573 | Gary | Smith |
| Lawrence Books | 604-261-3612 | Alan | Caston |
| National University of Singapore | 874-2339 | John | Clements |
| University of Adelaide | 61-8-8303-4402 | Emily | Baird |
| University of Texas | 512-495-4370 | Alice | Eagleton |

如果在 SELECT 子句中为列或表达式使用别名，则可以在 ORDER BY 子句中引用该别名。如果您引用的是复杂函数集合或数学计算的一部分，这特别有用。请注意，在下一个示例中，为每家公司联系人姓氏和名字的连接字符串创建了一个别名。ORDER BY 子句引用该别名，而不是原始的列名。

```sql
LIBNAME   bluesky "C:\mydata\bluesky bookstore\";

SELECT    company "Company", phone "Phone",
          cont_fst||cont_lst as name "Contact Name"
FROM      bluesky.client
ORDER BY name;
```

| 公司 | 电话 | 联系人 | 姓名 |
|---|---|---|---|
| Lawrence Books | 604-261-3612 | Alan | Caston |
| University of Texas | 512-495-4370 | Alice | Eagleton |
| Cosmos 2000 | 33-14-362-1899 | Curtis | Jennings |
| University of Adelaide | 61-8-8303-4402 | Emily | Baird |
| Heymann's | 49-30-8252573 | Gary | Smith |
| Chicago State University | 312-756-7890 | Holee | Davis |
| National University of Singapore | 874-2339 | John | Clements |
| Heffers Booksellers | 01223-568568 | Marge | Wallace |

**提示：** ORDER BY 子句在 SELECT 子句之后执行。因此，在处理 ORDER BY 子句时，SELECT 子句中指定的别名和列顺序是已知的。ORDER BY 子句中只能包含列名、别名或位置引用。

**注意：** 如果标签或标题用引号括起来，并在 ORDER BY 子句中引用它，则在处理期间会从 ORDER BY 子句中移除该标签。SAS 日志中会打印警告消息，但查询处理会继续。

**警告：** 至少一个非必需的排序列引用已从 ORDER BY 引用列表中移除。

ORDER BY 子句中的未加引号字符串，如果既不是别名也不是列名，将生成错误消息，并且查询处理停止。

或者，您可以按 SELECT 子句中的序数位置引用其中的列。下一个示例显示按连接的联系人名称排序；但现在该列是通过其在 SELECT 子句中的位置引用的。它将产生与前一个示例所示相同的结果。

```sas
LIBNAME bluesky "C:\\mydata\\bluesky bookstore\\";

SELECT company "Company", phone "Phone",
       cont_fst||cont_lst as name "Contact Name"
FROM bluesky.client
ORDER BY 3;
```

| 公司 | 电话 | 联系人 | 姓名 |
|---|---|---|---|
| Lawrence Books | 604-261-3612 | Alan | Caston |
| University of Texas | 512-495-4370 | Alice | Eagleton |
| Cosmos 2000 | 33-14-362-1899 | Curtis | Jennings |
| University of Adelaide | 61-8-8303-4402 | Emily | Baird |
| Heymann's | 49-30-8252573 | Gary | Smith |
| Chicago State University | 312-756-7890 | Holee | Davis |
| National University of Singapore | 874-2339 | John | Clements |
| Heffers Booksellers | 01223-568568 | Marge | Wallace |

**提示：** 虽然位置引用可以节省输入，但它可能是一个问题。对 SELECT 子句进行更改——添加列并重新定位它们——以微调报告并不罕见。大多数情况下，我都会忘记对 ORDER BY 子句进行相应的更改。

ORDER BY 子句中列出的列或表达式的数量不限，包括未列在 SELECT 子句中的列。如果未指定排序顺序，结果将按第一个列或表达式升序排序，然后按下一个列排序，依此类推，直到 ORDER BY 子句中列出的所有列都完成排序。

**提示：** 尽管按不存在的列对报告进行排序似乎违反直觉，但在处理交互式应用程序时可以提供额外的灵活性。例如，您可能希望允许用户查看和编辑今天做出的所有条目。查询可以按降序返回适当的行，从最新的交易开始。虽然使用了时间戳来检索和排序结果，但它不会显示在屏幕上。

也可以以不同的方式对 ORDER BY 子句中的每个列进行排序。下一个示例显示了一个复杂的 ORDER BY 子句。这里包含了几个列，每个列的排序方式都不同。排序序列可以描述如下：

1.  输出首先按订单日期降序排序。
2.  如果有多个客户在同一天下订单，则它们在报告中按升序列出。例如，在 2004 年 7 月 23 日，收到了来自四家客户的书籍订单。最小的客户编号出现在最前面，最大的客户编号出现在最后。
3.  如果单个客户在同一天下了多个订单，其订单在报告中按数量降序列出。例如，客户 2010 在 2004 年 4 月 12 日下了 2 个订单。客户购买的书籍数量从最高（1230 本书）到最低（700 本书）显示。

```sql
LIBNAME bluesky 'C:\\mydata\\bluesky bookstore\\';

SELECT    ord_date, clientno, prodcode, quantity
FROM      bluesky.orders
WHERE     ord_date > '01APR2004'd
ORDER BY  ord_date desc, clientno asc, quantity desc;
```

| ord_date | clientno | prodcode | quantity |
|---|---:|---:|---:|
| 23JUL04 | 3007 | 100601 | 590 |
| 23JUL04 | 5005 | 400102 | 1500 |
| 23JUL04 | 6090 | 400178 | 10 |
| 23JUL04 | 7008 | 500116 | 400 |
| 20JUL04 | 5005 | 500168 | 335 |
| 12JUN04 | 3007 | 200678 | 5000 |
| 12JUN04 | 6090 | 300289 | 30 |
| 12JUN04 | 8003 | 100340 | 20 |
| 07JUN04 | 2010 | 500127 | 324 |
| 12MAY04 | 3007 | 100890 | 260 |
| 11MAY04 | 4008 | 400345 | 25 |
| 05MAY04 | 2010 | 600125 | 600 |
| 12APR04 | 2010 | 400128 | 1230 |
| 12APR04 | 2010 | 200145 | 700 |
| 12APR04 | 5005 | 500238 | 200 |
| 12APR04 | 7008 | 600489 | 25 |
| 10APR04 | 6090 | 300456 | 55 |
| 08APR04 | 4008 | 200507 | 20 |

**提示：** 可以在 ORDER BY 子句中的每个列后添加 DESC 或 ASC 关键字，以将该列按降序或升序排序。

默认排序顺序为升序。因此，对于要按升序排序的列，无需在列后添加 ASC 关键字。在上面的示例中，仅为清晰起见，在 clientNo 列后指定了 ASC。

可以在 PROC SQL 语句或 OPTIONS 语句中指定 SORTSEQ 选项，以覆盖 ORDER BY 子句使用的默认排序序列。




空值或缺失值始终位于升序排序列表的开头，以及降序排序结果的末尾。如果使用 SQL Pass-Through 功能，排序过程中对空值或缺失值的处理会根据 RDBMS 的不同而变化。空值可能位于排序结果的开头或末尾。

**提示：** 许多人很难记住 NULL 值在排序序列中出现的位置。将 NULL 值想象为负无穷可能有所帮助。虽然这并不完全准确，但在 SAS 的大多数领域中都适用。

## GROUP BY 子句

```text
SELECT
INTO
FROM
ON
WHERE
GROUP BY
HAVING
ORDER BY
USING;
```

```text
通用形式：

GROUP BY    列 | 表达式 | 别名
            <,...>
```

GROUP BY 子句允许计算在 SELECT 语句中检索的数据类别或数据组的汇总统计量。汇总统计量会为一整列数据生成单个值。汇总统计量的示例包括 SUM、AVG、MIN 和 MAX。

在 SELECT 语句中添加 GROUP BY 子句，其结果类似于带有 BY 语句的 SAS MEANS 和 UNIVARIATE 过程，或 PROC SUMMARY 和 PROC TABULATE 中的类变量。GROUP BY 子句会导致 SELECT 语句的结果按子句中列出的变量或变量的每个不同出现值进行汇总或汇总。

仅当 SELECT 或 HAVING 子句中包含一个或多个汇总函数时，GROUP BY 子句才会被添加到 SELECT 语句中。下一个示例展示了一个 GROUP BY 子句的例子。在这里，显示了每个日期的订单数量以及订单数量的平均值。

**SAS/ACCESS SQL Pass-Through 功能用户注意：** 某些 DBMS 要求，SELECT 子句中列出的未与汇总函数关联的每一列都必须包含在 GROUP BY 子句中。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT    ord_date "Date",
          count(procode) "Count",
          mean(quantity) "Avg Quantity" format=6.1
   FROM   bluesky.orders
   WHERE  ord_date > '01JAN2004'd
   GROUP BY ord_date;
```

| 日期 | 计数 | 平均数量 |
|---|---:|---:|
| 01FEB04 | 2 | 57.5 |
| 07MAR04 | 1 | 45.0 |
| 10MAR04 | 4 | 175.0 |
| 08APR04 | 1 | 20.0 |
| 10APR04 | 1 | 55.0 |
| 12APR04 | 4 | 538.8 |
| 05MAY04 | 1 | 600.0 |
| 11MAY04 | 1 | 25.0 |
| 12MAY04 | 1 | 260.0 |
| 07JUN04 | 1 | 324.0 |
| 12JUN04 | 3 | 1683.3 |
| 20JUL04 | 1 | 335.0 |
| 23JUL04 | 4 | 625.0 |

如果你在 SELECT 或 HAVING 子句中未指定至少一个汇总函数，PROC SQL 将把 GROUP BY 子句解释为 ORDER BY 子句。一条通知此转换的消息将被写入 SAS 日志。下一个示例展示了一个这样的 SELECT 子句以及相应的 SAS 日志消息。

```sas
LIBNAME   bluesky "C:\mydata\bluesky bookstore\";

SELECT    ord_date, clientno, procode, quantity
   FROM   bluesky.orders
   GROUP BY ord_date, clientno;
```

## SAS 日志：

```text
警告：由于相关表表达式中的 SELECT 子句或可选的 HAVING
子句均未引用汇总函数，GROUP BY 子句已被转换
为 ORDER BY 子句。
```

在 SELECT 子句中定义的单一函数表达式可以在 GROUP BY 子句中使用，但如果目标是根据函数的结果进行汇总，则必须通过别名引用它们。如果 GROUP BY 子句中包含的是单一函数或其操作的列，而不是别名，则报表并不总是生成预期的结果。

**提示：** GROUP BY 子句可以包含 SELECT 子句中单一函数表达式的别名。另一方面，汇总函数不能包含在 GROUP BY 子句中。

以下示例显示了 Bluesky Publishing Company 的 *orders* 表的一部分。在 *orders* 表中，2004 年 1 月 1 日至 2004 年 5 月 31 日期间有四个不同月份的相关订单。

| ord_date | clientNo | prodCode | quantity |
|---|---|---|---|
| 01FEB04 | 8003 | 600125 | 12 |
| 01FEB04 | 4008 | 600780 | 103 |
| 07MAR04 | 3007 | 100406 | 45 |
| 10MAR04 | 7008 | 100345 | 180 |
| 10MAR04 | 8003 | 400100 | 350 |
| 10MAR04 | 8003 | 500500 | 70 |
| 10MAR04 | 4008 | 600125 | 100 |
| 08APR04 | 4008 | 200507 | 20 |
| 10APR04 | 6090 | 300456 | 55 |
| 12APR04 | 2010 | 200145 | 700 |
| 12APR04 | 2010 | 400128 | 1230 |
| 12APR04 | 5005 | 500238 | 200 |
| 12APR04 | 7008 | 600489 | 25 |
| 05MAY04 | 2010 | 600125 | 600 |
| 11MAY04 | 4008 | 400345 | 25 |
| 12MAY04 | 3007 | 100890 | 260 |

在下一个示例中，使用 SELECT 子句中的 month 函数从订单日期中提取月份，并为该表达式定义了别名 order_months。分配了一个在 PROC FORMAT 中创建的格式，为每个生成的数字月份值提供标签。order_months 别名包含在 GROUP BY 子句中，结果生成了订单表中每个月的总销售额和平均数量报表。

```sas
/* 创建格式以为报表中的每个月份分配名称*/

PROC FORMAT;
    value monthChar
    1='January'
    2='February'
    3='March'
    4='April'
    5='May'
    ;
```

```sas
/* 运行查询*/
TITLE1   'Average Monthly quantity sold and total sales';
TITLE2   'Between Jan 1, 2004 and May 31, 2004';
```

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT  month(ord_date) as month "Month" format monthChar.,
        sum(totsale) format= comma10.2 "Total Sale" as total,
        mean(quantity) format= comma10.2 "Avg Quantity" as avgqty
FROM    bluesky.orders
WHERE   ord_date between '01JAN2004'd and '31MAY2004'd
GROUP BY month;
```

平均每月销量和总销售额  
2004 年 1 月 1 日至 2004 年 5 月 31 日

| 月份 | 总销售额 | 平均数量 |
|---|---:|---:|
| February | 969.20 | 57.50 |
| March | 30,582.50 | 149.00 |
| April | 88,070.00 | 371.67 |
| May | 28,670.00 | 295.00 |

**提示：** 上一个示例显示了一个通过 SAS 重合并操作生成的报表。如果检查 SAS 日志，你会发现一条注明发生了重合并的注释。

> 注意：该查询需要将汇总统计量重新合并回原始数据。

当需要两次遍历表或视图时，系统会自动执行重合并操作。按指定分组或整个表或视图计算的汇总函数值在第一次遍历中计算并存储。然后，在第二次遍历中，这些值被合并回原始表或视图。有关重合并的更多信息将在本章后面介绍。

以下示例显示在 GROUP BY 子句中包含单一函数。虽然该函数书写正确，且 SELECT 子句中也包含了相同的函数，但结果并非预期。每个月份的平均数量和总销售额值在该表中对应订单月份的每一行中重复出现。如果你将此报表与前面显示的 Bluesky Publishing Company 部分订单表中的原始数据进行比较，你会发现每个月的平均数量和总销售额值是正确的。

```sas
TITLE1 'Average Monthly quantity sold and total sales';
TITLE2 'Between Jan 1, 2004 and May 31, 2004';

LIBNAME bluesky "C:\mydata\bluesky bookstore";

SELECT month(ord_date) as month "Month" format monthChar.,
       sum(totsale) format= comma10.2 "Total Sale" as total,
       mean(quantity) format= comma10.2 "Avg Quantity" as avgqty
FROM bluesky.orders
WHERE ord_date between '01JAN2004'd and '31MAY2004'd
GROUP BY month(ord_date);
```

平均每月销量和总销售额  
2004 年 1 月 1 日至 2004 年 5 月 31 日

| 月份 | 总销售额 | 平均数量 |
|---|---:|---:|
| February | 969.20 | 57.50 |
| February | 969.20 | 57.50 |
| March | 30,582.50 | 149.00 |
| March | 30,582.50 | 149.00 |
| March | 30,582.50 | 149.00 |
| March | 30,582.50 | 149.00 |
| March | 30,582.50 | 149.00 |
| April | 88,070.00 | 371.67 |
| April | 88,070.00 | 371.67 |
| April | 88,070.00 | 371.67 |
| April | 88,070.00 | 371.67 |
| April | 88,070.00 | 371.67 |
| April | 88,070.00 | 371.67 |
| April | 88,070.00 | 371.67 |
| May | 28,670.00 | 295.00 |
| May | 28,670.00 | 295.00 |
| May | 28,670.00 | 295.00 |

**提示：** 为每个数字月份值分配标签的格式 *monthChar* 是在第 62 页示例的 PROC FORMAT 语句中创建的。然而，使用 PROC FORMAT 定义的格式不能指定在 GROUP BY 子句中，GROUP BY 子句也不识别格式化后的值。

一种选择是创建一个小型查找表，将每个数字月份值与标签关联，并将此表连接到订单表。连接将在第 5 章“处理两个或更多表”中讨论。

下一个示例显示了订单日期 (ord_date) 列包含在 GROUP BY 子句中。在这种情况下，报表为表中每个不同的订单日期生成一行。SELECT 子句中的月份函数仅起到修改报表中订单日期显示的作用。由于分组不明显，该报表很难甚至无法解释。




```sql
TITLE1 'Average Monthly quantity sold and total sales';
TITLE2 'Between Jan 1, 2004 and May 31, 2004';

LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT month(ord_date) as months "Month" format monthChar.,
       sum(totsale) format=comma10.2 "Total Sale" as total,
       mean(quantity) format=comma10.2 "Avg Quantity" as avgqty
FROM   bluesky.orders
WHERE  ord_date between '01JAN2004'd and '31MAY2004'd
GROUP BY ord_date;
```

## 平均每月销售数量与总销售额

### 2004年1月1日至2004年5月31日期间

| 月份 | 总销售额 | 平均数量 |
|---|---:|---:|
| 二月 | 969.20 | 57.50 |
| 三月 | 675.00 | 45.00 |
| 三月 | 29,907.50 | 175.00 |
| 四月 | 1,490.00 | 20.00 |
| 四月 | 797.50 | 55.00 |
| 四月 | 85,782.50 | 538.75 |
| 五月 | 8,580.00 | 600.00 |
| 五月 | 2,150.00 | 25.00 |
| 五月 | 17,940.00 | 260.00 |

**提示：** 可以在 GROUP BY 子句中添加未包含在 SELECT 子句中的列；但是，这样会导致 SELECT 语句及其结果更难理解。

当 SELECT 子句中的列与 GROUP BY 子句中的列不一致时，还会出现其他问题。仔细查看下一个示例中的报表。您会注意到，某些日期（如 2004 年 2 月 1 日）的计数和平均数量值现在显示了多个重复的值。然而，除非您仔细检查 SELECT 语句，否则您可能不会意识到与之前的报表相比，此报表中存在额外的子分组级别。此示例中的 GROUP BY 子句包含一个额外的列——clientno——该列未包含在 SELECT 语句中。在这里，我们正在为每个日期计算客户数量，并为每个客户计算订购书籍的平均数量。然而，该报表提供的详细信息不足以进行准确解读。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore";

SELECT ord_date "Date",
count(prodcode) "Count",
mean(quantity) format=comma8.2 "Avg Quantity"
FROM bluesky.orders
WHERE ord_date between '01JAN2004'd and '31MAY2004'd
GROUP BY ord_date, clientno;
```

| 日期 | 计数 | 平均数量 |
| :--- | :--- | :--- |
| 01FEB04 | 1 | 103.00 |
| 01FEB04 | 1 | 12.00 |
| 07MAR04 | 1 | 45.00 |
| 10MAR04 | 1 | 100.00 |
| 10MAR04 | 1 | 180.00 |
| 10MAR04 | 2 | 210.00 |
| 08APR04 | 1 | 20.00 |
| 10APR04 | 1 | 55.00 |
| 12APR04 | 2 | 965.00 |
| 12APR04 | 1 | 200.00 |
| 12APR04 | 1 | 25.00 |
| 05MAY04 | 1 | 600.00 |
| 11MAY04 | 1 | 25.00 |
| 12MAY04 | 1 | 260.00 |

如果我们对 SELECT 语句稍作修改，就可以更轻松地解读报表。修改后的 SELECT 语句显示在下一个示例中，并附有新报表。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore";

SELECT ord_date "Date", clientno "Client",
count(prodcode) "Count",
mean(quantity) format=comma8.2 "Avg Quantity"
FROM bluesky.orders
WHERE ord_date between '01JAN2004'd and '31MAY2004'd
GROUP BY ord_date, clientno;
```

| 日期 | 客户 | 计数 | 平均数量 |
|---|---:|---:|---:|
| 01FEB04 | 4008 | 1 | 103.00 |
| 01FEB04 | 8003 | 1 | 12.00 |
| 07MAR04 | 3007 | 1 | 45.00 |
| 10MAR04 | 4008 | 1 | 100.00 |
| 10MAR04 | 7008 | 1 | 180.00 |
| 10MAR04 | 8003 | 2 | 210.00 |
| 08APR04 | 4008 | 1 | 20.00 |
| 08APR04 | 6090 | 1 | 55.00 |
| 12APR04 | 2010 | 2 | 965.00 |
| 12APR04 | 5005 | 1 | 200.00 |
| 12APR04 | 7008 | 1 | 25.00 |
| 05MAY04 | 2010 | 1 | 600.00 |
| 11MAY04 | 4008 | 1 | 25.00 |
| 12MAY04 | 3007 | 1 | 260.00 |

如果在 GROUP BY 子句中包含在 SELECT 子句中但未与汇总函数关联的列，可能会产生令人困惑的结果。正如上面示例所示，生成的报表同时包含明细信息和汇总信息。汇总统计值是针对 GROUP BY 子句中列出的组计算的，但报表中会为表中的每一行显示单独条目。

比较两个仅在 GROUP BY 子句构成上不同的 SELECT 语句示例。第二个 SELECT 语句中的 GROUP BY 子句包含单个列和订单日期（ord_date）。因此，总销售额和平均数量值是分别为每个订单日期计算的。然而，报表还包含由 SELECT 语句检索到的每个订单的详细信息。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT ord_date "Date", clientno "Client",
       currency "Currency",
       sum(totsale) format=comma10.2 "Total Sale" as total,
       mean(quantity) format=comma10.2 "Avg Quantity" as avgqty
FROM bluesky.orders
WHERE ord_date between '01JAN2004'd and '31MAY2004'd
GROUP BY ord_date;
```

| 日期 | 客户 | 货币 | 总销售额 | 平均数量 |
|---|---|---|---|---|
| 01FEB04 | 4008 | SGD | 969.20 | 57.50 |
| 01FEB04 | 8003 | CAD | 969.20 | 57.50 |
| 07MAR04 | 3007 | EUR | 675.00 | 45.00 |
| 10MAR04 | 8003 | USD | 29,907.50 | 175.00 |
| 10MAR04 | 4008 | SGD | 29,907.50 | 175.00 |
| 10MAR04 | 8003 | CAD | 29,907.50 | 175.00 |
| 10MAR04 | 7008 | EUR | 29,907.50 | 175.00 |
| 08APR04 | 4008 | SGD | 1,490.00 | 20.00 |
| 10APR04 | 6090 | EUR | 797.50 | 55.00 |
| 12APR04 | 7008 | EUR | 85,782.50 | 538.75 |
| 12APR04 | 5005 | AUD | 85,782.50 | 538.75 |
| 12APR04 | 2010 | USD | 85,782.50 | 538.75 |
| 12APR04 | 2010 | USD | 85,782.50 | 538.75 |
| 05MAY04 | 2010 | USD | 8,580.00 | 600.00 |
| 11MAY04 | 4008 | SGD | 2,150.00 | 25.00 |
| 12MAY04 | 3007 | EUR | 17,940.00 | 260.00 |

下一个示例中的 SELECT 语句与前一个示例中显示的完全相同，只是现在 GROUP BY 子句中包含了几个列。请注意，在此报表中，对于给定的订单日期，每个客户和货币都计算了一组单独的汇总统计值。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT ord_date "Date", clientno "Client",
       currency "Currency",
       sum(totsale) format=comma10.2 "Total Sale" as total,
       mean(quantity) format=comma10.2 "Avg Quantity" as avgqty
FROM   bluesky.orders
WHERE  ord_date between '01JAN2004'd and '31MAY2004'd
GROUP BY ord_date, clientno, currency;
```

112 PROC SQL 实用手册

| 日期 | 客户 | 货币 | 总销售额 | 平均数量 |
|---|---|---|---|---|
| 01FEB04 | 4008 | SGD | 885.80 | 103.00 |
| 01FEB04 | 8003 | CAD | 83.40 | 12.00 |
| 07MAR04 | 3007 | EUR | 675.00 | 45.00 |
| 10MAR04 | 4008 | SGD | 1,250.00 | 100.00 |
| 10MAR04 | 7008 | EUR | 11,700.00 | 180.00 |
| 10MAR04 | 8003 | CAD | 15,312.50 | 350.00 |
| 10MAR04 | 8003 | USD | 1,645.00 | 70.00 |
| 08APR04 | 4008 | SGD | 1,490.00 | 20.00 |
| 10APR04 | 6090 | EUR | 797.50 | 55.00 |
| 12APR04 | 2010 | USD | 81,195.00 | 965.00 |
| 12APR04 | 5005 | AUD | 4,450.00 | 200.00 |
| 12APR04 | 7008 | EUR | 137.50 | 25.00 |
| 05MAY04 | 2010 | USD | 8,580.00 | 600.00 |
| 11MAY04 | 4008 | SGD | 2,150.00 | 25.00 |
| 12MAY04 | 3007 | EUR | 17,940.00 | 260.00 |

在之前的几个示例中，SELECT 语句中添加了 WHERE 子句，将订单日期限制在 2004 年 1 月 1 日至 2004 年 5 月 31 日之间。表中的每一行或记录在传递给 GROUP BY 子句进行处理之前，必须首先满足 WHERE 子句中指定的条件。只有满足 *WHERE* 子句条件的行才会包含在 GROUP BY 子句的汇总统计计算中。

然而，要对分组值应用筛选条件，必须添加 HAVING 子句。HAVING 子句在 GROUP BY 子句之后处理，只有满足 HAVING 子句中设定条件的组才会包含在报表中。下一个示例扩展了之前的 SQL 查询，将报表限制为订单日期、客户编号和货币的组合，且平均数量大于 200 且总销售额值大于 10000 的组。HAVING 子句将在下一节中详细讨论。

**提示：** WHERE 子句在 GROUP BY 子句之前处理，而 HAVING 子句在之后处理。不满足 WHERE 子句条件的行会在执行 GROUP BY 子句中指定的聚合操作之前被消除。在行被聚合且汇总函数计算完成后，会检查 HAVING 子句中的条件。如果组不满足条件，则从最终报表中移除该组。




## GROUP BY 子句

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore";
SELECT ord_date "Date", cliendtno "Client",
currency "Currency",
sum(totalsale) format= comma10.2 "Total Sale" as total,
mean(quantity) format= comma10.2 "Avg Quantity" as avgqty
FROM bluesky.orders
WHERE cliendtno NE 4008
and ord_date between '01JAN2004'D and '31MAY2004'D
GROUP BY ord_date, cliendtno, currency;
HAVING avgqty > 200 and total > 10000;
```

| 日期 | 客户 | 币种 | 总销售额 | 平均数量 |
| :--- | :--- | :--- | :--- | :--- |
| 10MAR04 | 8003 | CAD | 15,312.50 | 350.00 |
| 12APR04 | 2010 | USD | 81,195.00 | 965.00 |
| 12MAY04 | 3007 | EUR | 17,940.00 | 260.00 |

当处理 **GROUP BY** 子句时，SQL 优化器会选择执行排序或哈希操作，以辅助数据的分组。如果发生排序操作，结果将首先按列出的第一列进行升序排序，然后从左到右依次按每个附加列排序。在前面两个示例中，报表按它们在 **GROUP BY** 子句中的位置进行升序排序。结果按列 `ord_date` 排序，然后按 `cliendtno`，最后按 `currency` 排序。然而，如果 SQL 优化器执行哈希操作，结果的排序可能不符合预期。

> **提示：** **GROUP BY** 子句生成的结果可能按 **GROUP BY** 子句中的列升序排列，也可能不排列。在处理 **GROUP BY** 子句后结果的排序取决于 SQL 优化器选择的执行方式。优化器可能不会在处理 **GROUP BY** 子句之前完成排序操作。如果报表需要特定的排序顺序，建议始终使用 **ORDER BY** 子句。

有关 SQL 优化器的信息包含在第 6 章“创建和管理表和视图”中。

必须在选择语句中包含 **ORDER BY** 子句，以确保 **GROUP BY** 子句的结果按要求排序。下一个示例显示了一个选择语句，其中既包含 **GROUP BY** 子句又包含 **ORDER BY** 子句，并指定了降序排序顺序。还列出了不带 **ORDER BY** 子句的结果以作对比。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore";

SELECT	eq.ord_date "Date",
	eq.count(prodcode) "Number of Products",
	eq.mean(quantity) format=comma8.2 "Avg Quantity" as avggty
FROM	bluesky.orders
WHERE	eq.ord_date between '01JAN2004'd and '31MAY2004'd
GROUP BY ord_date;
```

| 日期 | 产品数量 | 平均数量 |
|---|---|---|
| 01FEB04 | 2 | 57.50 |
| 07MAR04 | 1 | 45.00 |
| 10MAR04 | 4 | 175.00 |
| 08APR04 | 1 | 20.00 |
| 10APR04 | 1 | 55.00 |
| 12APR04 | 4 | 538.75 |
| 05MAY04 | 1 | 600.00 |
| 11MAY04 | 1 | 25.00 |
| 12MAY04 | 1 | 260.00 |

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore";

SELECT	eq.ord_date "Date",
	eq.count(prodcode) "Number of Products",
	eq.mean(quantity) format=comma8.2 "Avg Quantity" as avggty
FROM	bluesky.orders
WHERE	eq.ord_date between '01JAN2004'd and '31MAY2004'd
GROUP BY ord_date
ORDER BY avggty desc;
```

| 日期 | 产品数量 | 平均数量 |
| --- | --- | --- |
| 05MAY04 | 1 | 600.00 |
| 12APR04 | 4 | 538.75 |
| 12MAY04 | 1 | 260.00 |
| 10MAR04 | 4 | 175.00 |
| 01FEB04 | 2 | 57.50 |
| 10APR04 | 1 | 55.00 |
| 07MAR04 | 1 | 45.00 |
| 11MAY04 | 1 | 25.00 |
| 08APR04 | 1 | 20.00 |

## HAVING 子句

- SELECT INTO FROM ON WHERE GROUP BY 
- > HAVING
- ORDER BY USING;

> **一般形式：**
> 
> **HAVING** 别名 | 列 | 表达式 比较运算符
> 常量 | 别名 | 列 | 表达式
> <逻辑运算符 条件...>

**HAVING** 子句与 **WHERE** 子句类似，用于确定从一个或多个表中选取哪些行进行报告。然而，**HAVING** 子句的条件应用于数据组，而 **WHERE** 子句在分组发生前应用于每一行数据。**WHERE** 子句首先被处理，确定哪些行将被传递给 **GROUP BY** 子句进行进一步处理。然后，根据 **GROUP BY** 子句中的规范对行进行分组。

对于每个组，随后计算 **HAVING** 子句中指示的汇总函数，并根据条件进行评估。只有满足 **HAVING** 子句中列出的条件的那些组才会包含在报表或结果集中。

**提示：** 仅在作为汇总函数的一部分时，才允许在 **HAVING** 子句中使用单个函数。例如：

```sas
HAVING max(round(salary))
```

在此示例中，先应用单函数 ROUND（ROUND 函数），然后将其结果传递给汇总函数 MAX。

然而，以下内容将不被允许：

```sas
HAVING round(salary)
```

**WHERE** 子句和 **HAVING** 子句的对比显示在下表中。

| 特性 | WHERE 子句 | HAVING 子句 |
| :--- | :--- | :--- |
| 用于数值变量的运算符 | 比较运算符、布尔运算符、in、between、is null、is missing | 比较运算符、布尔运算符、IN、BETWEEN、IS NULL、IS MISSING。 |
| 用于字符变量的运算符 | like、sounds like、contains | 仅在与汇总函数一起使用时可用。 |
| 单函数 | 允许。 | 单函数仅在与汇总函数一起使用时才允许包含。 |
| 汇总函数 | 不允许。仅当前面有 CALCULATED 关键字时才允许包含。 | 允许。可以像表中的列一样引用。 |
| 别名 | | |

**提示：** 为什么在 **HAVING** 子句中允许没有 CALCULATED 关键字的别名，而在 **WHERE** 子句中不允许？ **GROUP BY** 子句与 **SELECT** 子句相关联；它从 **SELECT** 子句中获取分组列和汇总函数。它在 **SELECT** 子句之后处理，并且 **SELECT** 子句中分配的所有别名、函数和表达式都是已知的。

另一方面，**WHERE** 子句在使用 **FROM** 和 **FROM-ON** 子句中列出的表的情况下先于 **SELECT** 子句处理。因此，在处理 **WHERE** 子句时，除非包含 CALCULATED 关键字并指引它指向 **SELECT** 子句，否则它不知道 **SELECT** 子句中分配的别名。

虽然可以将 **HAVING** 子句应用于包含汇总函数的任何 **SELECT** 语句，但它通常与 **GROUP BY** 子句配合使用。如果在不包含 **GROUP BY** 子句的情况下包含 **HAVING** 子句，则数据被视为单个组，并根据 **HAVING** 子句中的条件进行评估。单个组的汇总函数结果与 **HAVING** 子句中包含的条件进行比较。如果该组满足条件，则包含在输出中；否则，整个组被排除，并且不生成报表。

**SAS/ACCESS 和 SQL 直接通路设施用户：** 并非所有 RDBMS SQL 语言都允许在不带 **HAVING** 子句的情况下使用 **GROUP BY**。此外，别名可能也可能不被允许在 **GROUP BY** 子句中使用。

下方示例中包含的 **SELECT** 语句计算了 Bluesky 出版订单表中每个日期的总销售额 (totsale) 和平均数量 (quantity)。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT    ord_date "Date",
          sum(totalsale) format= comma10.2 "Total Sale" as total,
          mean(quantity) format= comma10.1 "Avg Quantity" as
          avgqty
FROM      bluesky.orders
GROUP BY ord_date;
```

| 日期 | 总销售额 | 平均数量 |
|---|---:|---:|
| 09JAN03 | 19,061.25 | 537.5 |
| 07FEB03 | 3,325.00 | 175.0 |
| 15MAR03 | 5,468.75 | 125.0 |
| 11APR03 | 15,550.00 | 200.0 |
| 06MAY03 | 55,750.00 | 416.7 |
| 24JUN03 | 2,432.50 | 350.0 |
| 06SEP03 | 34,500.00 | 1,000.0 |
| 27SEP03 | 27,490.00 | 500.0 |
| 20OCT03 | 3,390.00 | 2,900.0 |
| 10NOV03 | 76,972.00 | 1,400.0 |
| 01FEB04 | 969.20 | 57.5 |
| 07MAR04 | 675.00 | 45.0 |
| 10MAR04 | 29,907.50 | 175.0 |
| 08APR04 | 1,490.00 | 20.0 |
| 10APR04 | 797.50 | 55.0 |
| 12APR04 | 85,782.50 | 538.8 |
| 05MAY04 | 8,580.00 | 600.0 |
| 11MAY04 | 2,150.00 | 25.0 |
| 12MAY04 | 17,940.00 | 260.0 |
| 07JUN04 | 8,505.00 | 324.0 |
| 12JUN04 | 226,440.00 | 1,683.3 |
| 20JUL04 | 11,390.00 | 335.0 |
| 23JUL04 | 112,245.00 | 625.0 |

在下一个示例中，上一个示例中的 **SELECT** 语句已修改以包含 **HAVING** 子句。每个订单日期的平均数量和总销售额将根据 **HAVING** 子句中的条件进行评估。只有平均数量超过 600 且总销售额超过 10,000 美元的订单日期才会包含在报表中。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT ord_date "Date",
       sum(totalsale) format= comma10.2 "Total Sale" as total,
       mean(quantity) format= comma10.1 "Avg Quantity" as avgqty
FROM bluesky.orders
GROUP BY ord_date
HAVING avgqty > 600 and total > 10000;
```





| 日期 | 总销售额 | 平均数量 |
|---|---|---|
| 06SEP03 | 34,500.00 | 1,000.0 |
| 10NOV03 | 76,972.00 | 1,400.0 |
| 12JUN04 | 226,440.00 | 1,683.3 |
| 23JUL04 | 112,245.00 | 625.0 |

最后再做一次比较会很有帮助。如果在前面示例所示的 SELECT 语句中，除了 HAVING 子句之外还使用 WHERE 子句，我们会得到另一组结果。下一个示例中的 HAVING 子句应用了与上一个示例相同的条件，但现在会在汇总函数计算之前，对每一行应用一个附加条件。在本例中，客户编号为 3007 的订单被排除在平均值和总计计算之外。因此，报告中的日期更少，参与平均值计算的订单也更少。请注意，2004 年 6 月 12 日未出现在此报告中，并且 2004 年 7 月 23 日的总销售额和平均数量值与上一个报告不同。

```sql
LIBNAME   bluesky 'C:\\mydata\\bluesky bookstore\\';

SELECT    ord_date 'Date',
          sum(totsale) format =comma10.2 'Total Sale' as total,
          mean(quantity) format= comma10.1 'Avg Quantity' as avgqty
FROM      bluesky.orders
WHERE     clientno ne 3007
GROUP BY  ord_date
HAVING    avgqty > 600 and total > 10000;
```

| 日期 | 总销售额 | 平均数量 |
|---|---|---|
| 06SEP03 | 34,500.00 | 1,000.0 |
| 10NOV03 | 76,972.00 | 1,400.0 |
| 23JUL04 | 96,757.50 | 636.7 |

如上所述，可以在不包含 GROUP BY 子句的 SELECT 语句中包含 HAVING 子句。在这种类型的查询中，所有行都归入一个组，并针对该组计算一组汇总函数值。如果组汇总结果满足 HAVING 子句中设置的条件，则报告表中的所有行。但是，如果结果不满足条件，则不报告表中的任何行。

这种“全有或全无”的方法对某些形式的报告很有用。例如，如果平均销售额低于特定阈值，你可能希望从报告中排除整月的销售数据。通常，这类报告使用宏变量或其他形式的变量输入，允许用户交互式地生成 WHERE 或 HAVING 子句条件。

在下一个示例中，展示了一个查询，用于生成来自最近订单日期的订单列表。需要每个订单的详细信息，因此没有包含 GROUP BY 子句。相反，会针对整个组（包括 orders 表中的所有行）计算最大订单日期。HAVING 子句条件将表中每一行的订单日期与组最大值进行比较，以确定该行是否应包含在报告中。

```sql
TITLE1   'Details on most recent sales date';
LIBNAME bluesky "C:\\mydata\\bluesky bookstore\\";

SELECT   ord_date "Date",
         clientno "Client No.",
         totalsale format= comma10.2 "Total Sale",
         quantity format= comma10.2 "Quantity Ordered",
         prodcode "Product code"
FROM     bluesky.orders
HAVING   ord_date = max(ord_date);
```

**最近销售日期的详细信息**

| 日期 | 客户编号 | 总销售额 | 订购数量 | 产品代码 |
|---|---:|---:|---:|---:|
| 23JUL04 | 3007 | 15,487.50 | 590.00 | 100601 |
| 23JUL04 | 5005 | 82,500.00 | 1,500.00 | 400102 |
| 23JUL04 | 6090 | 657.50 | 10.00 | 400178 |
| 23JUL04 | 7008 | 13,600.00 | 400.00 | 500116 |

**提示：** 尽管查询中包含 HAVING 子句，SELECT 子句并不一定需要包含汇总函数。HAVING 子句的条件中必须包含汇总函数；但是，这些相同的汇总函数不必包含在 SELECT 子句中。HAVING 子句限制结果集中的行；SELECT 子句确定结果集中包含的列。

此 SELECT 语句中没有包含 GROUP BY 子句。HAVING 子句作用于单个组，在本例中该组包括 orders 表中的所有行。

## 重新合并汇总统计

包含 GROUP BY 和 HAVING 子句的 SQL 查询可能必须至少两次遍历表。每当汇总函数结果必须与不属于 GROUP BY 子句的列进行比较或一起报告时，就会发生重新合并。

在第一遍中，计算每个组的汇总统计值。然后第二次处理表，将组中每一行的列值与汇总统计值进行比较。本质上，会将一个包含汇总统计值的额外列合并到表中。因此，SAS 日志中会写入一条消息，指示汇总统计值已与原始数据重新合并。有关重新合并过程的更详细信息见第 4 章“函数”。

**提示：** 当 SQL 语句具有不完整或错误的 GROUP BY 或 HAVING 子句时，重新合并常常会在无意中发生。使用这些子句时，务必检查 SAS 日志中是否有以下重新合并消息：

**注意：** 该查询需要将汇总统计值重新合并回原始数据。

下一个示例展示了一个 SELECT 语句，该语句需要将汇总数据与 Bluesky Publishing Company 订单表中的每一行重新合并。我们希望生成一份报告，其中包含特定日期每个客户的销售金额（总计）和订购数量，以及销售额和数量占所有订单总销售额和总数量的百分比。

122 *PROC SQL 手册精要*

```sql
TITLE1 'Orders as percentage of total sales and quantity';

LIBNAME bluesky "C:\mydata\bluesky bookstore\";
SELECT	Ord_date "Date", clientno "Client No.",
		totsale "Total sale", Quantity "Quantity",
		totsale/sum(totsale) format= percent10.
		"Sale as % of total sales ",
		quantity/sum(quantity) format= percent10.
		"Quantity as % of total sales"
FROM	bluesky.orders
WHERE	ord_date between '01JAN2004'd and '31MAY2004'd;
```

该查询旨在报告 *orders* 表中满足 WHERE 子句条件的每一行的若干度量值，而不是一组合并后的度量值。此外，SELECT 子句中的计算要求将每一行的销售额和数量除以这些变量的表总计。因此，SAS 会获取汇总统计值结果，并将其与原始表数据合并。现在表中的每一行都同时包含详细信息和汇总信息，从而可以进行百分比计算。下一个示例展示了该查询的输出。

| 日期 | 客户编号 | 总销售额 | 数量 | 销售额占总销售额的百分比 | 数量占总数量的百分比 |
|---|---:|---:|---:|---:|---:|
| 01FEB04 | 8003 | 83.4 | 12 | 0% | 0% |
| 01FEB04 | 4008 | 885.8 | 103 | 1% | 3% |
| 07MAR04 | 3007 | 675 | 45 | 0% | 1% |
| 10MAR04 | 7008 | 11700 | 180 | 8% | 5% |
| 10MAR04 | 8003 | 15312.5 | 350 | 10% | 9% |
| 10MAR04 | 8003 | 1645 | 70 | 1% | 2% |
| 10MAR04 | 4008 | 1250 | 100 | 1% | 3% |
| 08APR04 | 4008 | 1490 | 20 | 1% | 1% |
| 10APR04 | 6090 | 797.5 | 55 | 1% | 1% |
| 12APR04 | 2010 | 39375 | 700 | 27% | 18% |
| 12APR04 | 2010 | 41820 | 1230 | 28% | 31% |
| 12APR04 | 5005 | 4450 | 200 | 3% | 5% |
| 12APR04 | 7008 | 137.5 | 25 | 0% | 1% |
| 05MAY04 | 2010 | 8580 | 600 | 6% | 15% |
| 11MAY04 | 4008 | 2150 | 25 | 1% | 1% |
| 12MAY04 | 3007 | 17940 | 260 | 12% | 7% |

提示：如果 SELECT 子句中的一个或多个列既不是汇总函数，也不是 GROUP BY 子句的一部分，则会自动发生重新合并。有关重新合并的更多信息见第 4 章“函数”。

## ON 子句

- SELECT
- INTO
- FROM
- ON
- WHERE
- GROUP BY
- HAVING
- ORDER BY
- USING:

| 通用形式： | |
|---|---|
| FROM | <libref>table <alias> |
| | <LEFT JOIN\|RIGHT JOIN\|FULL JOIN\|INNER JOIN> |
| | <libref>table <alias> ... |
| ON | table.column = table.column |
| | <LOGICAL OPERATOR condition> |

ON 子句类似于 WHERE 或 HAVING 子句，因为它包含一个或多个条件，行必须满足这些条件才能包含在输出中。但是，它仅在 SQL 语句需要两个或多个表之间的连接时使用。连接过程将一个表中的列值与另一个表中存储的列值进行匹配。找到匹配项时，来自每个表的行会组合成一行。第 5 章“使用两个或多个表”将详细介绍连接。

FROM 子句必须包含 JOIN 关键字，才能将 ON 子句添加到 SELECT 语句中。ON 子句指定要比较的表列，以便将一个表中的行与另一个表中的行匹配或连接。

提示：WHERE 子句和 ON 子句都可用于指定两个或多个表之间的内连接条件。但是，指定外连接时必须使用 ON 子句。当 SELECT 语句中包含 ON 子句时，FROM 子句必须包含 JOIN 关键字。

下一个示例展示了一个 SQL 查询，该查询使用一个表中的值来确定从另一个表中报告的行。stock 表和 orders 表都有一个包含产品代码（prodcode）的列。请注意，SELECT 子句在两个不同的表名之间包含 JOIN 关键字。ON 子句的第一行指示应在每个表中具有相同产品代码的行之间进行连接。ON 子句的下一行包含一个基于订单日期的条件，该日期来自


orders 表。它用于限制将要连接在一起的行。在此示例中，只有 orders 表中日期介于 2004 年 1 月 1 日和 2004 年 5 月 31 日之间的行，才会与 stock 表中具有匹配产品代码值的行连接。SELECT 子句中的 DISTINCT 关键字可防止最终报告中出现重复信息。最后，添加了一个 ORDER BY 子句，以按 stock 表中的 title 对报告进行排序。

```sql
TITLE   'Books in inventory that were sold between January 1 and
        May 31, 2004';
LIBNAME bluesky 'C:\\mydata\\bluesky bookstore\\';

SELECT DISTINCT isbn, title, category
FROM    bluesky.stock
        JOIN bluesky.orders
ON      stock.prodcode = orders.prodcode
        and orders.ord_date between '01JAN2004'd and '31MAY2004'd
ORDER BY stock.title;
```

**2004 年 1 月 1 日至 2004 年 5 月 31 日期间售出的库存图书**

| isbn | 标题 | 类别 |
|---|---|---|
| 1-7890-4567-3 | 《科学与自然》 | 科学 |
| 1-7890-2829-9 | 《计算机：初学者指南》 | 计算机 |
| 1-7890-1267-8 | 《材料科学》 | 工程 |
| 1-7890-3891-x | 《学校医学教育》 | 医学 |
| 1-7890-3467-1 | 《药物与维护》 | 医学 |
| 1-7890-3278-4 | 《登山技巧》 | 综合 |
| 1-7890-1280-5 | 《科学与技术》 | 科学 |
| 1-7890-5678-0 | 《生物科学》 | 科学 |
| 1-7890-1290-2 | 《空间科学》 | 工程 |
| 1-7890-5634-9 | 《使用计算机创业》 | 计算机 |
| 1-7890-3007-2 | 《大师》 | 综合 |
| 1-7890-2878-7 | 《终极哲学》 | 艺术 |
| 1-7890-5475-3 | 《藏医学》 | 医学 |
| 1-7890-3468-x | 《女性作家》 | 综合 |

ON 子句具有与 WHERE 子句相同的选项和限制。需要注意的最重要限制是，ON 子句中不能包含汇总函数。但是，可以在包含 ON 子句的查询中添加 GROUP BY 和 HAVING 子句。下一个示例展示了一个查询，该查询使用 orders 表中的信息来限制报告中包含的行，从而按图书类别报告订单数量。基于汇总计数函数的条件在 HAVING 子句中指定，而不是在 ON 子句中指定。请注意，以下示例中的查询还包含一个 ORDER BY 子句，该子句按 category 降序对报告的行进行排序。也可以包含 WHERE 子句。

```sql
LIBNAME   bluesky 'C:\mydata\bluesky bookstore\';

SELECT    count(isbn) as orders "No. of Orders",
          category "Category"
FROM      bluesky.stock JOIN bluesky.orders
ON        stock.prodcode = orders.prodcode
          and orders.ord_date between '01JAN2004'd and '31MAY2004'd
GROUP BY  category
HAVING    orders > 1
ORDER BY  category desc;
```

| 订单数 | 类别 |
|---|---|
| 3 | 科学 |
| 3 | 医学 |
| 5 | 综合 |
| 2 | 工程 |
| 2 | 计算机 |

提示：第 5 章“使用两个或多个表”将详细介绍连接。

### USING 子句

- SELECT
- INTO
- FROM
- ON
- WHERE
- GROUP BY
- HAVING
- ORDER BY
- USING

一般形式：

```
USING       LIBNAME <libref> 'directory-path'
            | RDBMS <connection parameters>;
```

**提示：** USING 子句是在 SAS 8 中引入的。它允许将视图永久关联到存储用于创建视图的表的 libref。第 6 章“创建和管理表与视图”将详细讨论视图。

可以将 USING 子句添加到 SELECT 语句中，该语句在创建视图时检索数据。它允许将 LIBNAME 永久存储在视图中，从而无需重新分配库即可自动更新视图数据。

如果在 LIBNAME 语句中指定的是数据库而不是磁盘位置，则会建立与该数据库的连接，使视图能够从存储在数据库中的表中检索行和列。适用于特定数据库的连接参数在 USING 子句中指定。

当 LIBNAME 语句嵌入到 CREATE VIEW 语句中时，libref 关联仅对该语句有效。视图创建后，库引用会被取消分配，任何数据库连接都会终止。

**提示：** 第 2 章“使用 PROC SQL”包含对 LIBNAME 语句选项的完整讨论。使用 SAS/ACCESS LIBNAME 语句连接到数据库的信息见附录 C“数据库用户信息”。第 6 章“创建和管理表与视图”将讨论视图。

下一个示例展示如何使用 Oracle 表作为视图数据的来源来创建视图。视图可以包含一个或多个表中的部分或全部列。还可以施加进一步的条件来限制实际检索的行。

```
CREATE view address AS
   SELECT *
   FROM   oralib.address
   USING  LIBNAME oralib oracle
          user=scott password=tiger path=master schema=bluesky;
```

**提示：** 嵌入在 CREATE VIEW 语句中的 LIBNAME 引用仅对该语句有效。相同的 LIBNAME 引用可以在您的 SAS 会话中使用而不会冲突。

![](img/7f8c1489153dfbbd285318e55a852e80_138_0.png)

一般形式：

```
INTO <macro-variable> <, macro-variable ...>
```

### INTO 子句

INTO 子句使您能够将列值或计算表达式的结果传入宏变量。可以使用查询中的 WHERE 和 HAVING 子句设置选择条件。如果 INTO 子句中指定的宏变量不存在，则会在运行 SQL 查询时创建该变量。

存在一些限制：

- INTO 子句不能成为 CREATE TABLE 或 CREATE VIEW 语句的一部分。INTO 子句不能包含在子查询中。（有关子查询的更多信息，请参阅第 5 章“使用两个或多个表”。）此外，它不能包含在 SQL Pass-Through 设施的内部 SELECT 语句中。
- 宏变量的长度限制为 64K。如果您在 SAS 6 中工作，宏变量的长度限制为 32K。

如果 INTO 子句中引用的宏变量多于检索到的列，就会出现未分配的宏变量。系统会向 SAS 日志写入一条警告消息，指出未分配或多余的宏变量将不会被创建。有关宏以及 INTO 子句用法的更多信息，请参阅第 7 章“构建交互式应用程序”。

> 提示：如果 SELECT 子句中的变量数量与 INTO 子句中的宏变量数量不同，SAS 日志中将出现以下警告：
>
> `WARNING: INTO clause specifies more host variables than columns listed in the SELECT clause. Surplus host variables will not be set.`

## 综合示例

下面的示例中的 SELECT 语句包含本章讨论的大多数常用子句。SELECT 子句包含来自 `client`、`orders` 和 `stock` 表的列，每个表都与一个单字母别名一起列在 FROM 子句中。SELECT 子句中包含两个表达式，使用 SUM 函数计算总销售额和售出图书数量。每个列和表达式都应用了标签和格式，并且为表达式指定了别名。

WHERE 子句指定这些表的连接条件，使用具有相同数据类型的列来链接或匹配表中的公共值。它还将检索的行限制为 2004 年 1 月 1 日至 2004 年 6 月 30 日期间订购的 Arts、Engineering 和 Medicine 类别的图书。信息按图书标题和客户进行分组，并为每个组计算总销售额和总数量。HAVING 子句对每个组进行筛选，将报告限制为总数量超过 100 且总销售额超过 1000 的组。最后，报告按总销售额降序排序。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

    TITLE1    "Arts, Engineering and Medical book orders";
    TITLE2    "Quantity > 100 and Total Sale > $1000";
    TITLE3    "January 1, 2004 to June 30, 2004";
    SELECT    s.title  "Title" format=$30.,
              c.company "Customer" format=$35.,
              sum(o.totsale) as total "Total Sale" format=dollar15.2,
              sum(o.quantity) as qty "Total Qty" format=comma8.
    FROM      bluesky.orders o,
              bluesky.client c,
              bluesky.stock s
    WHERE     o.clientno = c.clientno
              and o.prodcode=s.prodcode
              and s.category in ('arts', 'engineering', 'medicine')
              and o.ord_date between '01JAN2004'd and '30JUN2004'd
    GROUP BY  s.title,  c.company
    HAVING    qty > 100 and total > 1000
    ORDER BY  total desc;
```




## 艺术、工程及医学类图书订单

数量 > 100 且总销售额 > $1000  
2004 年 1 月 1 日至 2004 年 6 月 30 日

| 书名 | 客户 | 总销售额 | 数量 |
| :--- | :--- | :--- | :--- |
| 水资源管理 | Heffers Booksellers | $225,000.00 | 5,000 |
| 藏医学 | 芝加哥州立大学 | $41,820.00 | 1,230 |
| 空间科学 | 芝加哥州立大学 | $39,375.00 | 700 |
| 学校教育中的医学教育 | 劳伦斯书店 | $15,312.50 | 350 |

![](img/7f8c1489153dfbbd285318e55a852e80_142_0.png)

# 第 4 章

# 函数

- SAS 函数和 PROC SQL 131
  - 在 SAS 版本 8 和 9 中引入的 SAS 函数 133
  - PROC SQL 函数名称 134
  - 作为单行函数和汇总函数运行的 SAS 函数 134
  - 在 PROC SQL 中不可用的 SAS 函数 134
  - 仅在 PROC SQL 中可用的函数 135
- 单行函数 135
  - 单行函数参数 140
  - 特殊单行函数 148
- 汇总函数 150
  - 汇总函数参数 154
  - 重新合并汇总函数结果 156

## SAS 函数与 PROC SQL

PROC SQL 支持几乎所有 SAS DATA 步函数，这使得 SAS SQL 语言相比其他特定于数据库的 SQL 产品具有明显的优势。关于每个函数的详细说明都包含在 *SAS Language Reference: Dictionary*（SAS 语言参考：字典）中。

PROC SQL 函数根据它们操作的行数分为两大类。第一类涵盖单行函数，它们为表中的每一行返回一个值。第二类涵盖汇总函数，它们为表中的若干行返回一个值。此外，还有几类可在 PROC SQL 中使用的 SAS 函数。下表总结了它们的使用情况。

| 函数类别 | 单行函数 | 汇总函数 | 不可用 |
|---|---|---|---|
| 算术 | √ | MAX, MIN | |
| 数组 | | | √ |
| 字符 | √ | | |
| 日期和时间 | √ | | |
| 财务 | √ | | |
| 数学 | √ | | |
| 概率 | √ | | |
| 分位数 | √ | | |
| 随机数 | √ | | |
| 样本统计 | KURTOSIS, SKEWNESS | 除单行函数部分提到的那些以外的所有函数 * | |
| 特殊函数 | SYMGET, INPUT, PUT, SOUNDEX | | DIF, LAG |
| 仅限 PROC SQL | COALESCE | | |

* SUMWGT 限制为每行权重为 1

**SAS/ACCESS 和 SQL 直通功能用户：** 传递给关系数据库管理系统（RDBMS）进行处理的 PROC SQL 查询的内部 SELECT 语句可以包含在该数据库的 SQL 语言中有效的任何函数。例如，使用 SQL 直通功能配合 Oracle 时，DECODE 和 NVL 是可用的。

本章讨论的一些函数不能包含在 PROC SQL 查询的内部 SELECT 语句中，因为它们在许多特定于数据库的 SQL 语言中是未知的。

不过，通过自 SAS 版本 8 起可用的 LIBNAME 语句引用存储在数据库中的表时，可以使用这些函数。在这种情况下，SAS 特有的函数会在 SAS 会话内进行处理。

## 在 SAS 版本 8 和 9 中引入的 SAS 函数

在 SAS 版本 8 和 9 中，已添加了多个新函数，并对现有函数进行了修改。每个函数的完整说明都可以在 *SAS Language Reference: Dictionary* 中获取。以下表格简要总结了 SQL 语句中常用的一些新增和修改后的函数。

| 函数名称 | 新增/修改（版本） | 描述 |
|---|---|---|
| BTRIM | 新增 (8.2) | 删除字符串开头、结尾或两端的单个字符。 |
| FOLD | 新增 (8.2) | 更改参数的大小写。 |
| PUT | 修改 | 现在允许对带有格式的值进行对齐。 |
| SCAN | 修改 | 表达式现在可以从右向左以及从左向右进行扫描。 |
| SUBSTRN | 新增 (9.0) | 提供与 SUBSTR 函数相同的功能；但是，它允许结果长度为零。SUBSTR 函数仍可使用。 |

**SAS/ACCESS 和 SQL 直通功能用户：** 使用 SAS/ACCESS LIBNAME 语句时，可以自动将某些 SAS 函数转换为特定于数据库的函数。因此，这些函数的处理将由 RDBMS 处理，性能可能会有所显著提升。SQL 直通功能的内部 SELECT 语句必须使用 RDBMS 支持的函数。请参考 RDBMS 文档了解您的数据库系统中可用的函数。

可以在 PROC SQL 语句中设置选项 SASTTRACE 和 SASTRACELOC 以获取提交给数据库的语句的详细信息。如果为 SASTRACELOC 设置了 SASLOG，则信息将写入 SAS 日志。或者，可以指定目录路径和文件名，以便将跟踪信息重定向到外部文件。

```sas
PROC SQL;
OPTIONS SASTTRACE='...D' SASTRACELOC=SASLOG;
```

## PROC SQL 函数名称

当在 PROC SQL 中使用时，有多个 SAS DATA 步函数可以通过其他名称引用。某些函数的 ANSI SQL 命名标准与 SAS DATA 步函数不同。因此，某些函数在 SQL 查询中可以通过 SAS DATA 步函数名称或 ANSI SQL 标准进行引用。

下表提供了受影响函数的 SAS DATA 步和 ANSI SQL 标准名称。

| 函数名称 | | 在 PROC SQL 中的使用 | 函数描述 |
|---|---|---|---|
| SAS DATA 步 | ANSI SQL | | |
| MEAN | AVG | MEAN, AVG | 算术平均值 |
| N, FREQ | COUNT | N, COUNT, FREQ | 非缺失值的数量 |

## 作为单行函数和汇总函数运行的 SAS 函数

汇总函数可以作为单行函数或汇总函数运行。这些包括大多数样本统计函数，如 MAX、MIN 和 MEAN。

如果这些函数的参数由两个或更多列组成，它们将作为单行函数运行。使用每行中的列值来生成该行的结果。

如果将单个列作为函数的参数提供，则该函数作为汇总函数运行。使用组中每个所选行中该列的值来生成一个结果。

## 在 PROC SQL 中不可用的 SAS 函数

有多个 SAS DATA 步函数对 PROC SQL 用户不可用。PROC SQL 不像 SAS DATA 步那样处理记录。因此，无法引用由 SELECT 语句检索的上一条记录或第 n 条之前的记录。因此，DIF 和 LAG 函数无法在 PROC SQL 中实现。

PROC SQL 对数组处理的 handling 方式也与 SAS DATA 步不同。因此，DIM、HBOUND 和 LBOUND 数组函数在 SQL 查询中不可用。

在 DATA 步处理期间返回宏变量值的 SYMGET 函数不能添加到 SQL 语句中。该函数有 PROC SQL 替代方案，将在第 7 章“构建交互式应用程序”中详细讨论。

## 仅在 PROC SQL 中可用的函数

COALESCE 函数是 ANSI SQL 函数，在 SAS 语言中不可用，但可与 PROC SQL 一起使用。它是一个单行函数，报告在每行中包含在其参数列表中的列中遇到的第一个非缺失值。关于此函数的更多信息将在本章的下一节中提供。

## 单行函数

单行函数是指从函数参数计算出的每行返回一个值的函数。当函数用于 SELECT 语句中时，它基本上会导致创建一个新的变量。如果没有应用别名或标签，报表将不会提供标题。此外，虽然将完整函数包含在 WHERE 子句中作为行选择标准的条件部分，但这可能会变得繁琐。

**提示：** 单行函数参数可以是表列、表达式或其他函数。

以下示例展示了一个简单的单行函数，它包含在 SELECT 和 WHERE 子句中。SELECT 子句中的函数没有应用别名或标题。因此，必须在 WHERE 子句中输入完整函数，并且报表中不会为新值包含列标题。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT title, round(stock*price)
FROM bluesky.stock
WHERE round(stock*price) < 3000;
```




| 书名 |  |
|---|---|
| 《美国的民主》 | 1980 |
| 《终极哲学》 | 950 |
| 《国家医学图书馆》 | 2301 |
| 《药物与保养》 | 2580 |
| 《计算机：初学者指南》 | 2350 |
| 《大师》 | 695 |
| 《登山技巧》 | 1100 |

将上一个 SELECT 语句与下一个示例中所示的语句进行比较。这里为函数应用了别名。注意，WHERE 子句已被修改，以包含对该别名的引用，而不是重复该函数。关键字 CALCULATED 向 SAS 表明，引用的是派生列的别名，而不是列名。该别名还为结果报告中的该列提供了标题。

```sql
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

SELECT title, round(stock*price) as totprice
FROM   bluesky.stock
WHERE  CALCULATED totprice < 3000;
```

| 书名 | 总价 |
|---|---|
| 《美国的民主》 | 1980 |
| 《终极哲学》 | 950 |
| 《国家医学图书馆》 | 2301 |
| 《药物与保养》 | 2580 |
| 《计算机：初学者指南》 | 2350 |
| 《大师》 | 695 |
| 《登山技巧》 | 1100 |

单个函数可以包含在 ORDER BY 子句中。与 WHERE 子句一样，使用别名可以使函数的包含更清晰、更容易。下一个示例展示了一个使用函数的 ORDER BY 子句。注意，尽管在 WHERE 子句中引用函数生成的值之前需要 CALCULATED 关键字，但在 ORDER BY 子句中并不需要它。ORDER BY 子句最后处理，因此它了解整个 SELECT 语句中使用的所有表达式。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT title, round(stock*price) as totprice
FROM bluesky.stock
WHERE CALCULATED totprice < 3000
ORDER BY totprice;
```

| 书名 | 总价 |
|---|---|
| 《大师》 | 695 |
| 《终极哲学》 | 950 |
| 《登山技巧》 | 1100 |
| 《美国的民主》 | 1980 |
| 《国家医学图书馆》 | 2301 |
| 《计算机：初学者指南》 | 2350 |
| 《药物与保养》 | 2580 |

单个函数也可以包含在 GROUP BY 子句中。在 GROUP BY 子句中包含函数需要别名，但不需要 CALCULATED 关键字。下一个示例说明了一个 GROUP BY 子句，它使用别名引用 SELECT 语句中的 SUBSTR 函数值。注意，只有 WHERE 子句包含 CALCULATED 关键字。COUNT 函数是一个汇总函数，用于生成每个组中产品代码（prodcode）值出现次数的计数。本章下一节将讨论汇总函数。

为什么别名允许在 GROUP BY 子句中使用，却不能在 WHERE 子句中使用？这与 SELECT 语句的处理方式有关。首先处理 FROM 子句，确定查询要从中提取数据的表。然后处理转到 WHERE 子句，对来自表的每一行进行检查，以判断哪些行将传递给查询中的其他子句。除非遇到 CALCULATED 关键字，否则 WHERE 子句在处理时不引用 SELECT 子句。因此，在处理时，WHERE 子句并不知道函数及其别名。

另一方面，GROUP BY 子句与 SELECT 子句中的函数相关联。当处理从 WHERE 子句传递到 GROUP BY 子句时，首先按 GROUP BY 列中的值对行进行排序。接下来，针对 GROUP BY 列中每个不同值组，处理 SELECT 子句中的汇总函数。SELECT 子句和 GROUP BY 子句之间的这种关联意味着 GROUP BY 子句知道函数及其别名。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore";
SELECT SUBSTR(auth_last,1,1) as lastinit format=$10.,
count(prodcode) "Count"
FROM bluesky.stock
WHERE CALCULATED lastinit IN ('B','C','D','E','F')
GROUP BY lastinit;
```

| 姓氏首字母 | 计数 |
|----------|-------|
| B        | 3     |
| C        | 1     |
| D        | 2     |
| E        | 1     |
| F        | 2     |

如果你不小心在 GROUP BY 子句中包含了函数而不是别名，你的 SAS 日志中不会收到错误消息；但是，你可能会收到一条注释，表明需要重新合并。下一个示例显示了与上一个示例相同的 SQL 查询，但 GROUP BY 子句中没有别名。注意，每个姓氏首字母组的计数值是正确的；但是，对于 stock 表中满足 WHERE 子句条件的每一行，都有一条记录。GROUP BY 子句被执行以生成每个唯一姓氏首字母的计数，但这些结果随后会与 stock 表中具有该姓氏首字母的每一行进行匹配。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore";

SELECT SUBSTR(auth_last,1,1) as lastinit format=$10.,
count(prodcode) "Count"
FROM bluesky.stock
WHERE CALCULATED lastinit IN ('B','C','D','E','F')
GROUP BY SUBSTR(auth_last,1,1);
```

| 姓氏首字母 | 计数 |
|---|---|
| B | 3 |
| B | 3 |
| B | 3 |
| C | 1 |
| D | 2 |
| D | 2 |
| E | 1 |
| F | 2 |
| F | 2 |

**提示：** 可以将 DISTINCT 关键字添加到 SELECT 子句中，以清理上一个示例中的查询结果。但是，查询性能会受到影响。如果添加了 DISTINCT 关键字，由于不正确的 GROUP BY 子句而发生的重新合并操作并不会被消除。

```sql
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

SELECT DISTINCT SUBSTR(auth_last,1,1) as lastinit format=$10.,
       count(prodcode) 'Count'
FROM   bluesky.stock
WHERE  CALCULATED lastinit IN ('B','C','D','E','F');
```

| 姓氏首字母 | 计数 |
|---|---|
| B | 9 |
| C | 9 |
| D | 9 |
| E | 9 |
| F | 9 |

新用户有时会混淆 DISTINCT 关键字和 GROUP BY 子句的功能。让我们检查一下上面的查询和第 138 页顶部的查询。

DISTINCT 关键字提供来自所有满足 WHERE 子句条件的行的唯一姓氏首字母列表；这些行被视为一个组，并计算整个组的产品代码数量的计数。该组的产品代码数量保持不变；如前一个示例所示，它会针对每个唯一首字母进行报告。

GROUP BY 子句在 WHERE 子句之后立即执行。它按照 GROUP BY 子句中指定的列或表达式，对满足 WHERE 子句条件的行进行分组或分段。本质上，它创建了一个不同或唯一值的列表，就像 DISTINCT 关键字所做的那样。然而，如前一个示例所示，会针对每个唯一姓氏首字母或组计算产品代码数量的计数。每个组的产品代码数量可能不同，如示例中包含的报告所示。

### 单函数参数

许多单函数只需要一个参数，而其他函数需要多个参数。参数可能采用以下几种形式，如下所示。

### 单列值

在最简单的情况下，函数对表中每一行的列值进行操作。对于表中的每一行，查询将为函数计算一个值。下一个示例展示了一个函数，它返回存储在 address 表的 state 列中的每个值的长度。注意，state 缺失的行仍然会为函数返回一个值；对于缺失的字符串，报告的值为 1。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT state, length(state) as length
FROM bluesky.address;
```

| 州 | 长度 |
|---|---|
| TX | 2 |
| IL | 2 |
|  | 1 |
|  | 1 |
|  | 1 |
|  | 1 |
| BC | 2 |

### 基于一个或多个列的表达式

可以先将数学计算应用于某个列，然后再将其作为参数传递给函数。例如，为了获得以另一种货币计价的价格估计值，你可能会在应用 ROUND 函数之前，将每本书的价格乘以货币换算系数，如下一个示例所示。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore";
SELECT   title, ROUND(price * 1.33) "CDN price" format=comma10.2
FROM     bluesky.stock
WHERE    category = 'science';
```

| 书名 | 加元价格 |
| :--- | :--- |
| 《自然与科学之书》 | 92.00 |
| 《数学中的自由思考》 | 35.00 |
| 《科学与技术》 | 20.00 |
| 《生物学》 | 86.00 |
| 《地质学：火山》 | 24.00 |

在接下来的示例中，每本书的加拿大价格乘以存储在不同表中的一列里的汇率。这是一个使用笛卡尔连接的复杂查询，但这里用它来表明表达式可以由一个或多个表中的列组成。第 5 章“使用两个或更多表”将详细介绍连接。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore";
SELECT   title, price format=comma10.2, currency.exchrate,
ROUND(price * currency.exchrate) "CDN price" format=
comma10.2
FROM     bluesky.stock, bluesky.currency
WHERE    currency.cur_date = '01FEB04'd and currency.currency =
'CAD'
and stock.category = 'science';
```



| 标题 | 价格 | 汇率 | CDN 价格 |
| :--- | :--- | :--- | :--- |
| 科学与自然之书 | 69.00 | 1.32906 | 92.00 |
| 数学中的自由思考 | 26.25 | 1.32906 | 35.00 |
| 科学与技术 | 15.00 | 1.32906 | 20.00 |
| 生物科学 | 65.00 | 1.32906 | 86.00 |
| 地质学：火山 | 18.00 | 1.32906 | 24.00 |

**提示：** 笛卡尔连接会生成两个或多个表中的行的完整组合集。一个表中的每一行都会与第二个表中的每一行连接，依此类推。如果查询中包含 WHERE 子句，则只有满足这些条件的行才会包含在连接过程中。第 5 章“使用两个或多个表”更详细地介绍了笛卡尔连接。

### 两个或多个列或表达式参数

有些函数需要多个参数，尽管它们仍然为行计算单个值。参数可以是列、表达式、字符值或数值。

下一个示例说明如何使用 SCAN 函数从存储在 *库存* 表中的 ISBN 值中提取标题标识部分。SCAN 函数的参数包括一个列、一个用户提供的数值，以及一个字符值，该字符值在列值中显示为分隔符或分隔标记。在这个特定示例中，ISBN 值包含连字符，用于分隔 ISBN 中的各个“单词”。该函数返回 ISBN 中的第三个单词，即标题标识符。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

SELECT title format= $30., ISBN format= $15.,
       scan( isbn, 3, '-' ) "Title Identifier" format=$10.
FROM bluesky.stock
WHERE category = 'general';
```

| 标题 | ISBN | 标题标识符 |
|---|---|---|
| 生活中的风险 - 8 收益或损失 | 1-7890-4578-9 | 4578 |
| 大师 | 1-7890-3007-2 | 3007 |
| 希腊及其他 | 1-7890-2390-4 | 2390 |
| 登山技能 | 1-7890-3278-4 | 3278 |
| 女性作家 | 1-7890-3468-x | 3468 |

下一个示例展示了一个函数，其参数是表中的两列。这里使用 RANGE 函数来确定库存图书的数量范围和重印截止水平。在 *库存* 表和 *重印* 表之间进行连接，以获取与 *库存* 表中的截止字母代码关联的数值截止值。第 5 章“使用两个或多个表”详细介绍了表连接。

**提示：** 用作 RANGE 函数参数的两列可以来自不同的表。

**SAS/ACCESS 和 SQL Pass-Through Facility 用户：** RANGE 函数中引用的一个或两个表可以驻留在 DBMS 中。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

TITLE1 "Stock to Cutoff Range for Arts Books";
SELECT title 'Title', RANGE(stock.r.cutoff) 'Range'
FROM bluesky.stock s, bluesky.reprint r
WHERE category = 'arts' and s.reprint=r.reprint;
```

**艺术图书的库存到截止范围**

| 标题 | 范围 |
|---|---|
| 装饰艺术 | 1000 |
| 终极哲学 | 50 |
| 美国的民主 | 5 |
| 地下经济 | 500 |

RANGE 函数是一个可以作为单个函数或汇总函数操作的示例。当 RANGE 函数用于计算两列之间的差异时，它是一个单个函数。但是，如果将单列用作参数，RANGE 函数会为表中的所有行产生一个值。有关汇总函数的更多信息包含在下一节中。

当 RANGE 函数应用于两列时，它被视为单个函数；不能在先前的示例中添加 GROUP BY 子句。但是，如果参数由单列组成，RANGE 函数被视为汇总函数，并且可以将 GROUP BY 子句添加到 SELECT 语句中。

参数还可以由列或表达式以及用户提供的字符表达式组成。在下一个示例中，VERIFY 函数用于检查 *库存* 表中的每个重印代码是否有效。VERIFY 函数会检查列字符与第二个参数或摘录中包含的字符。返回列值中第一个不匹配摘录中列出的字符的位置。如果列值中的每个字符都包含在摘录中列出的字符中，函数返回 0。将别名应用于该函数，以便将函数纳入 WHERE 子句条件。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT  verify(reprint, 'ABCDEF') AS check
FROM    bluesky.stock
WHERE   calculated check > 0;
```

如果所有重印代码都已正确输入到 *库存* 表中，则 SAS 日志将报告以下内容：

注意：未选择任何行。

**提示：** 外键关系强制一个表中的列值存在于第二个表中。如果在 *库存* 表和 *重印* 表中的重印代码列之间建立了外键关系，则只能将 *重印* 表中存在的重印代码输入到 *库存* 表中。

### 嵌套函数

基于函数的复杂计算可以通过将一个函数作为另一个函数的参数来实现。这种函数嵌套为 PROC SQL 查询和 SAS 通常增加了强大的灵活性。嵌套函数时，首先对最内层函数求值。该函数的结果会传递给向外移动的下一个函数。

下一个示例基于本章前面显示的查询。在这种情况下，SCAN 函数用作 SUBSTR 函数的参数。为清晰起见，SCAN 函数以及原始 ISBN 列包含在 SELECT 子句中。首先将 SCAN 函数应用于标记为“scan 函数的 ISBN 参数”的列中显示的 ISBN 值。SCAN 函数的结果包含在标记为“内部 scan 函数的结果”的列中。SCAN 函数返回第三个位置的“单词”，每个单词由短横线 (-) 分隔符分隔。函数结果成为 SUBSTR 函数的第一个参数，从而产生标记为“标题标识符的前 2 个字符”的列中显示的值。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";
SELECT ISBN format= $15, "ISBN argument for scan function",
 scan(isbn,3,'-') "Result of inner scan function"
 format= $10.,
 SUBSTR(scan(isbn, 3, '-'),1,2)
 "First 2 characters of Title Identifier" format= $10.
FROM bluesky.stock
WHERE category = 'general';
```

| scan 函数的 ISBN 参数 | 内部 scan 函数的结果 | 标题标识符的前 2 个字符 |
|---|---|---|
| 1-7890-4578-9 | 4578 | 45 |
| 1-7890-3007-2 | 3007 | 30 |
| 1-7890-2390-4 | 2390 | 23 |
| 1-7890-3278-4 | 3278 | 32 |
| 1-7890-3468-x | 3468 | 34 |

**提示：** SAS/ACCESS 和 SQL Pass-Through Facility 用户：使用 SQL Pass-Through 功能时，RDBMS 无法识别的 SAS 函数可以添加到外部查询中。如果使用 SAS/ACCESS LIBNAME 语句，则可以在 SELECT 语句中包含 SAS 函数，因为 SAS 使用存储在数据库表中的数据来处理查询。

可以嵌套任意数量的函数。但是，需要注意确保从一个函数向另一个函数传递正确类型的参数。例如，需要字符参数的函数应与生成字符参数的函数嵌套。

下一个示例显示了一个 SELECT 语句，其中包含字符函数 LENGTH 和数值函数 INT。在每种情况下，函数参数的数据类型都是错误的。PUT 函数（将数值数据转换为字符形式）与 LENGTH 函数嵌套。向库存值的字符版本添加 LEFT 函数，以在报告中左对齐值。INPUT 函数（将字符数据转换为数值形式）与 INT 函数嵌套。SELECT 语句包含在中提供中间信息的列。请注意，需要 COMPRESS 函数来确保在评估 LENGTH 函数之前消除所有前导空格。PUT 函数会用空格填充所有数值，直到达到所提供字符格式的长度。在此示例中，库存值被转换为长度为 10 的字符串。

```
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

SELECT stock "Numeric Stock value",
       left(put(stock,10.)) "Text Stock value" format=$7.,
       length(put(stock,10.)) "Length of Stock value w/o compression",
       length(compress(put(stock,10.),' ')) "Length of Stock value",
       scan(isbn,3,'-') "Part of Text ISBN" format= $10.,
       input(scan(isbn,3,'-'),4.2) "Numeric ISBN",
       int(input(scan(isbn,3,'-'),4.2)) "Integer portion of ISBN"
FROM       bluesky.stock
WHERE      category = 'general';
```

| 数值库存值 | 文本库存值 | 未压缩的库存值长度 | 库存值长度 | 文本 ISBN 的一部分 | 数值 ISBN | ISBN 的整数部分 |
|---|---|---|---|---|---|---|
| 1000 | 1000 | 10 | 4 | 4578 | 45.78 | 45 |
| 1000 | 1000 | 10 | 4 | 3468 | 34.68 | 34 |
| 398 | 398 | 10 | 3 | 2390 | 23.9 | 23 |
| 200 | 200 | 10 | 3 | 3278 | 32.78 | 32 |
| 100 | 100 | 10 | 3 | 3007 | 30.07 | 30 |

PROC SQL 不执行函数参数的隐式转换。有两个特殊函数可用于将变量从字符转换为数值，反之亦然。




| 函数 | 描述 | 一般形式 |
|---|---|---|
| INPUT | 字符到数值转换 | INPUT(character variable, informat) |
| PUT | 数值到字符转换 | PUT(numeric variable, format) |

当空值传递给第二个函数时，还会出现另一个潜在问题。在许多情况下，空值仍允许函数被求值，而不会生成错误消息。考虑本章前面检查过的这个示例。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT state, length(state) as length
FROM bluesky.address;
```

![](img/7f8c1489153dfbbd285318e55a852e80_158_0.png)

在这种情况下，当对客户表中 state 列包含的空值求值 LENGTH 函数时，返回值为 1。在其他函数（如 AVG、SUM 和 MAX）中，空值会被排除在计算之外。

如果不了解表中的空值，就很难确定报告的结果是否正确。如果 SELECT 语句中包含了复杂的一组嵌套函数，情况尤其如此。当从表中检索大量行时，逐一检查每个值以确保其正确并不可行。请考虑以下建议：

- 在应用函数之前，编写一个查询来检查将用作参数的表列中的空值。
- 打印嵌套函数查询中用作参数的每一列的内容。检查完结果后，可以重新运行查询而不包含这些额外列。
- 确定嵌套函数应返回的值范围。

## 特殊单一函数

### COALESCE 函数

SAS COALESCE 函数是 SAS SQL 过程所特有的。COALESCE 函数返回其参数列表中包括的列中找到的第一个非缺失值。它接受任意数量的列或表达式作为参数，但每个参数必须具有相同的数据类型。它的一般形式如下：

```sql
SELECT COALESCE(<font color="#0000ff">argument1</font>, <font color="#0000ff">argument2</font>...<font color="#0000ff">argument3</font>...)
```

下一个示例展示了将 COALESCE 函数应用于 *address* 表中的多个列。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT city "City", state "State", country "Country",
     coalesce(city, state, country) "Coalesce result"
FROM   bluesky.address;
```

| 城市 | 州 | 国家 | COALESCE 结果 |
|---|---|---|---|
| Austin | TX | USA | Austin |
| Chicago | IL | USA | Chicago |
| Cambridge | | UK | Cambridge |
| Singapore | | Singapore | Singapore |
| Adelaide | | Australia | Adelaide |
| Berlin | | Germany | Berlin |
| Paris | | France | Paris |
| Vancouver | BC | Canada | Vancouver |

**提示：** 如果所有列或表达式的值都是 SAS 缺失值，COALESCE 函数将返回空值或缺失值。

在尝试将来自各种来源的非缺失值合并到单列中时，COALESCE 函数可能非常宝贵。例如，在数据仓库中，客户信息可能来自多个来源或表。将 COALESCE 函数与表连接结合使用，可以利用优先级来源条件从来源中检索信息。

在下一个示例中，COALESCE 函数用于检索每个客户的最早订单日期。在 2003 年 1 月 1 日之前的两年期间向 Bluesky Publishing Company 下达的订单已存储在名为 *order_2001_2002* 的独立表中。当前订单表包括新客户和现有客户下达的订单。如果我们想报告每个客户的最早订单日期，就必须连接这些表。COALESCE 函数用于从订单表中提取第一个非缺失值。如果客户同时存在于两个表中，则较早的 *order_2001_2002* 表优先。

> **提示：** 有关连接的更多信息见第 5 章“使用两个或多个表”。

```sql
LIBNAME bluesky "C:/mydata/bluesky bookstore";

SELECT  coalesce(order_2001_2002.clientno, orders.clientno) as
        combine "Clients",
        coalesce(min(order_2001_2002.ord_date),
        min(orders.ord_date)) format=date9. "Earliest order date"
FROM    bluesky.order_2001_2002 FULL JOIN bluesky.orders
ON      orders.clientno = order_2001_2002.clientno
```

| 客户 | 最早订单日期 |
|---|---|
| 1001 | 05JAN2001 |
| 2010 | 20OCT2003 |
| 3007 | 28FEB2002 |
| 4008 | 15MAR2003 |
| 5005 | 13JUL2002 |
| 6090 | 20APR2001 |
| 7008 | 16JAN2001 |
| 8003 | 09MAR2001 |

COALESCE 函数允许你为可从多个表中获取的变量设置优先级。表被连接，并且作为 COALESCE 函数参数列出的列按优先级顺序排列。在处理数据仓库时，这可能是一个非常宝贵的工具。

## 汇总函数

汇总函数生成单个值。它使用从表中满足 WHERE 子句中设置的选取条件的行中检索到的参数的所有值。如果将 DISTINCT 关键字添加到参数中，则只有满足选取条件的行中的唯一列值才包含在汇总函数的求值中。下一个示例中的 SELECT 语句说明了 DISTINCT 关键字与 COUNT 函数的结合使用。请注意，DISTINCT 关键字可以应用于不同的函数参数。

汇总函数的参数可以是单个列、表达式或单个函数。此外，可以添加 DISTINCT 关键字来消除参数的重复值。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT count(distinct category) "Count of unique categories",
       count(distinct auth_lst) "Count of unique author names",
       count(prodcde) "Count of number of products"
FROM   bluesky.stock;
```

| 唯一类别数 | 唯一作者姓名数 | 产品数量 |
|---|---|---|
| 6 | 30 | 30 |

当汇总函数与 SQL 查询中的 GROUP BY 子句一起使用时，会为 GROUP BY 子句定义的每个组生成函数结果。在下一个示例中，使用 GROUP BY 子句为每个图书类别生成 MIN 和 MAX 价格。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT category "Category",
       min(price) "Minimum Price" format= comma10.2,
       max(price) "Maximum Price" format= comma10.2
FROM   bluesky.stock
GROUP BY category;
```

| 类别 | 最低价格 | 最高价格 |
|---|---|---|
| arts | 9.50 | 36.00 |
| computer | 22.25 | 34.50 |
| engineering | 45.00 | 74.50 |
| general | 5.50 | 14.30 |
| medicine | 34.00 | 86.00 |
| science | 15.00 | 69.00 |

汇总函数不能在 WHERE 子句中引用；WHERE 子句只能限制用于汇总函数计算的行。PROC SQL 在求值汇总函数之前，会纳入满足 WHERE 子句中设置条件的所有行的参数值。下一个示例中的代码重复了上面输出中的上一个 SQL 查询，并添加了一个限制查询范围的 WHERE 子句。请注意，MIN 函数的结果对于 arts 和 science 类别不同，并且 general 类别被排除。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT category "Category",
       min(price) "Minimum Price" format =comma10.2,
       max(price) "Maximum Price" format= comma10.2
FROM   bluesky.stock
WHERE  price > 15
GROUP BY category;
```

| 类别 | 最低价格 | 最高价格 |
|---|---|---|
| arts | 16.95 | 36.00 |
| computer | 22.25 | 34.50 |
| engineering | 45.00 | 74.50 |
| medicine | 34.00 | 86.00 |
| science | 18.00 | 69.00 |

尽管汇总函数不能用于 SELECT 语句中的 WHERE 子句，但它们可以出现在基于子查询构建的 WHERE 子句条件中。下一个示例展示了 WHERE 子句中的子查询内使用汇总函数的一个简单示例。在此示例中，只有价格高于 Bluesky Publishing 销售的所有图书平均价格的书才会传递给汇总函数。

```sql
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

SELECT category "Category",
       min(price) "Minimum Price" format= comma10.2,
       max(price) "Maximum Price" format= comma10.2
FROM bluesky.stock
WHERE price > (SELECT mean(price)
               FROM bluesky.stock)
GROUP BY category;
```

| 类别 | 最低价格 | 最高价格 |
|---|---|---|
| engineering | 45.00 | 74.50 |
| medicine | 43.75 | 86.00 |
| science | 65.00 | 69.00 |

**提示：** 子查询是其他 SELECT 语句中的 SELECT 语句。它们通常用于检索成为 WHERE 条件一部分的单个或多个值。第 5 章“使用两个或多个表”详细介绍了子查询。

为了将条件应用于汇总函数结果，必须使用 HAVING 子句。完整函数可以在 HAVING 子句中重复，但使用别名可以简化该子句。下一个示例重复了我们前面考虑的 SQL 查询。


……（前文省略），但包含一个类似于上一个示例的 HAVING 子句中的准则。请注意，MIN 函数已应用了别名，以便在 HAVING 子句中更易于引用。此处生成的结果与前两个查询生成的结果不同。在本示例中，艺术、科学和通用类别已被排除，因为 MIN 函数的评估值为 15 或更小。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

SELECT   category "Category",
         min(price) as minpr "Minimum Price" format= comma10.2,
         max(price) "Maximum Price" format= comma10.2
FROM     bluesky.stock
GROUP BY category
HAVING   minpr > 15;
```

| Category | Minimum Price | Maximum Price |
|---|---|---|
| computer | 22.25 | 34.50 |
| engineering | 45.00 | 74.50 |
| medicine | 34.00 | 86.00 |

摘要函数只能通过别名在 ORDER BY 子句中引用。下一个示例说明了此功能。

> **提示：** 别名还是标签？别名前面总是有 AS 关键字，但标签则用引号括起来。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

SELECT   category "Category",
         min(price) as minpr "Minimum Price" format= comma10.2,
         max(price) "Maximum Price" format= comma10.2
FROM     bluesky.STOCK
GROUP BY category
ORDER BY minpr;
```

| Category | Minimum Price | Maximum Price |
|---|---|---|
| general | 5.50 | 14.30 |
| arts | 9.50 | 36.00 |
| science | 15.00 | 69.00 |
| computer | 22.25 | 34.50 |
| medicine | 34.00 | 86.00 |
| engineering | 45.00 | 74.50 |

提示：在 ORDER BY 子句中使用 MIN(price) 的别名 minpr 的替代方法是按位置引用该列。在上面的示例中，ORDER BY 子句也可以写为 ORDER BY 2。

摘要函数不能包含在 ON 子句中。ON 子句提供影响两个或多个表中可以连接的行的准则。因此，ON 子句的准则必须针对每一行进行评估；在这种情况下，聚合或摘要值并不合适。有关 ON 子句的更多信息见第 3 章“理解 SELECT 语句”。有关连接表的详细检查见第 5 章“处理两个或更多表”。

### 汇总函数参数

摘要函数汇总或聚合来自所选行的参数中的所有值。参数可以具有如下所述的多种形式。

### 单列值

在最简单的情况下，摘要函数生成一个值，该值来自表中每一行中列参数存储的值。下一个示例显示了一个 SELECT 语句，其中包含三个基于订单表中总销售额（totsale）列的摘要函数。该查询根据表中的所有行为每个函数生成单个值。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

SELECT mean(totsale) "Average sale" format= comma10.2, 
    min(totsale) "Minimum sale" format= comma10.2,
    max(totsale) "Maximum sale" format= comma10.2 
FROM bluesky.orders;
```

| Average sale | Minimum sale | Maximum sale |
|---|---|---|
| 18,770.28 | 83.40 | 225,000.00 |

### 基于一个或多个列的表达式

可以首先对列进行数学计算，然后再将其作为参数传递给函数。在下一个示例中，代码将总售价除以订单数量，作为 MEAN 函数中的参数。

```
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';
SELECT mean(totsale/quantity) "Average book price per order"
format=10.2
FROM bluesky.orders;
```

| Average book price per order |
|---|
| 33.37 |

在下一个示例中，代码还构建了 stock 表中多列的表达式。在此查询中，计算工程类书籍与计算机类书籍的比例。如果括号内的条件为 TRUE，则库存数量乘以 1；如果条件为 FALSE，则乘以 0。然后将此值传递给 SUM 函数。

```
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';
SELECT sum(stock*(category='engineering'))/sum(stock*(category='computer')) format=percent10.
FROM bluesky.stock;
```

| Engineering to Computer |
|---|
| 214% |

### 嵌套函数

摘要函数可以与单函数嵌套，以增加灵活性。匿名单函数首先针对行中的列值进行评估。然后，单函数的结果传递给摘要函数进行计算。在下一个示例中，RANGE 函数包含一个 ROUND 函数作为其参数的一部分。

```
LIBNAME bluesky "C:\mydata\bluesky-books.mdb";
SELECT category, range(round(price)) "PRICE"
FROM bluesky.stock
GROUP BY category;
```

| category | PRICE |
|---|---|
| arts | 26 |
| computer | 13 |
| engineering | 80 |
| general | 9 |
| medicine | 59 |
| science | 34 |

当缺失值涉及摘要函数时，会出现一些有趣的结果。例如，如果你包含一个限制性 WHERE 子句，该子句消除了表中的所有行，那么摘要函数将为 COUNT 或 NMISS 函数返回零值。然而，对于所有其他函数，则返回缺失值。

提示：MEAN 或 AVG 等函数仅基于非缺失值计算值。因此，始终是一个好主意在应用此类函数的列中包含非缺失值的计数。

### 重新合并摘要函数结果

*如果你想将每一行中列的值与摘要函数值进行比较该怎么办？例如，你可能想将库存中所有艺术和科学类别书籍的价格与这些书籍的平均价格进行比较。*

*我们大多数人会分步骤解决这个问题。首先，可以从 stock 表中计算平均价格，并存储在一个名为 average 的新表中。下一步骤和新表的内容显示在下一个示例中。*

```
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';
CREATE table average
AS SELECT avg(price) as avgprice
FROM bluesky.stock
WHERE category in ('arts','science');
SELECT *
FROM average;
```

| avgprice |
|----------|
| 30.02222 |

接下来，stock 表中的每个价格除以 average 表中的平均价格。此处幕后有一个称为笛卡尔连接的特别过程。笛卡尔连接允许 average 表中的单个值成为 price 表中每一行的一部分。SAS 会在没有用户指示的情况下执行笛卡尔连接，并会在 SAS 日志中报告此操作。SQL 查询及其输出和由该查询产生的 SAS 日志消息显示在以下示例中。

> 提示：笛卡尔连接和其他连接在第 5 章“处理两个或更多表”中详细涵盖。

```
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';
SELECT title "Title" , category "Category" ,
price/avgprice "Price/Avg. Price" format= 6.2
FROM bluesky.stock , average
WHERE category IN ('arts','science');
```

SAS 日志：

> NOTE: The execution of this query involves performing one or more Cartesian product joins that cannot be optimized.

| Title | Category | Price/Avg. Price |
|---|---|---|
| Decorative Arts | arts | 0.56 |
| The Ultimate Philosophy | arts | 0.32 |
| Democracy in America | arts | 1.20 |
| The Underground Economy | arts | 0.48 |
| Book of Science and Nature | science | 2.30 |
| Free Thinking in Mathematics | science | 0.87 |
| Science and Technology | science | 0.50 |
| Science of Biology | science | 2.17 |
| Geology: Volcanos | science | 0.60 |

> 提示：作为重新合并的替代方法，可以向 SELECT 语句添加一个或多个子查询。有关子查询的信息包含在第 5 章“处理两个或更多表”中。

SAS/ACCESS 和 SQL 通道设施用户：重新合并过程是 SAS 的独特功能，在原生数据库 SQL 中并未发现。在使用 SQL 通道设施时，考虑在你的内部 SELECT 语句中使用子查询。

虽然分别理解每一步可能最容易理解，但这并不是完成该任务最有效率的方式。如果我们将在同一个查询中包含这两个步骤，SAS 将遍历数据两次，并将摘要函数结果与原始数据连接。这种逻辑过程被称为重新合并。

下一个示例显示了完成前两个步骤的 SELECT 语句。请注意，结果与前面的示例相同。SAS 自动完成两次数据遍历，并将结果与原始表重新合并。确认发生了重新合并过程的消息在 SAS 日志中报告，如示例所示。

```
LIBNAME bluesky 'C:\mydata\bluesky bookstore';
SELECT title "Title", category "Category",
price/avg(price) "Price/Avg. Price" format= 6.2
FROM bluesky.stock
WHERE category IN ('arts','science');
```





| 标题 | 类别 | 价格/平均价格 |
| :--- | :--- | :--- |
| 地质学：火山 | 科学 | 0.60 |
| 生物科学 | 科学 | 2.17 |
| 科学与技术 | 科学 | 0.50 |
| 数学中的自由思考 | 科学 | 0.87 |
| 科学与自然之书 | 科学 | 2.30 |
| 美国的民主 | 艺术 | 1.20 |
| 终极哲学 | 艺术 | 0.32 |
| 装饰艺术 | 艺术 | 0.56 |
| 地下经济 | 艺术 | 0.48 |

## SAS 日志：

注意：该查询需要将汇总统计结果重新合并回原始数据。

关于重新合并过程的最后一点说明：由于涉及单一函数和汇总函数的查询具有复杂性，重新合并有时会意外发生。最好始终检查日志中关于重新合并或笛卡尔连接的信息。如果 SAS 意外执行了其中某个过程，通常表明单一函数和汇总函数的组合不恰当。

# 第 5 章

# 使用两个或多个表

- 连接操作 162
- 准则 162
- FROM-ON 子句连接与 WHERE 子句连接 164
- 内连接 164
- 外连接 204
- 集合运算符 210
- UNION 运算符 214
- OUTER UNION 运算符 218
- EXCEPT 运算符 222
- INTERSECT 运算符 228
- 子查询 231
- 准则 232
- FROM 子句子查询 232
- 返回单个值的子查询 233
- 返回多个值的子查询 239
- 相关子查询 244
- 嵌套子查询 248
- 存在性测试 249
- 量化测试 256
- 综合应用 261

## 连接操作

到目前为止，我们讨论了如何从单个表或数据集中检索和操作数据。但如果你想从多个表中提取数据呢？

SQL 过程的连接操作允许将两个或多个表、视图或数据集视为一个单一实体。SELECT 子句指定来自任一被连接表的一个或多个列。并不要求每个表的列都对通过 SELECT 语句生成的报表有所贡献。表之间的连接可以仅仅是为了使用存储在一个表中的信息来筛选或操作另一个表中的数据。

提示：除非发出 CREATE TABLE AS SELECT 语句，否则连接操作不会创建新的永久表或临时表。

最简单的连接形式可以通过使用 FROM 子句列出若干表来实现，SELECT 子句的列就来自这些表。可以添加可选的 ON 或 WHERE 子句来构建更复杂或更具限制性的连接。

提示：连接可以添加到任何包含查询的 SQL 语句中，例如 SELECT、CREATE、UPDATE 和 INSERT 语句。

SAS/ACCESS 和 SQL 直通功能用户：存储在一个或多个数据库中的表与在 SAS 会话中创建的表或数据集之间可以进行连接。特定于数据库的示例包含在附录 C“数据库用户信息”中。

如果你曾在 SAS DATA 步中使用过 MERGE 语句，那么你已经理解了连接表或数据集的概念。然而，与 SAS DATA 步的合并过程不同，列在合并之前不必使用 PROC SORT 排序。每个表也不需要按同一组同名列进行连接。

注意：在本书中，术语“表”用于指表、视图或数据集。单词“列”用于指列或表达式。

## 准则

若干准则适用于所有形式的连接：

- 用于提取数据的每个表都必须包含在 FROM 子句或 FROM 与 ON 子句的组合中。
- 表可以包括存储在数据库中的表、视图、PROC SQL 生成的表，以及通过 Base SAS 和 SAS 过程生成的 SAS 数据集。
- 无论连接类型如何，都可以使用 WHERE 子句来包含限制性条件。
- 还可以包含其他可选子句，例如 ORDER BY、GROUP BY 和 HAVING。
- 在 FROM 子句中分配的表别名可用于 SQL 查询中的任何子句。
- 如果某个列存在于多个表中，则列名前必须加上表名或其别名作为前缀。SELECT 语句中引用的其他表也可以带有表名或别名前缀。
- 单个 SQL 查询中最多可以连接三十二个表或视图。

**提示：** 当连接许多非常大的表时，大量的变量会增加处理时间。通过将变量限制为所需的变量而不是使用星号，可以提高性能。单个查询中允许的变量最大数量为 32,767。

请记住，SAS 处理器会在 Work 库中创建文件以便于连接。这些文件可能非常大；如果 Work 库中的空间不足，请考虑将查询拆分为多个步骤。

**SAS/ACCESS 和 SQL 直通功能用户：** 只要可能，PROC SQL 会将连接传递给 DBMS，而不是自己执行连接，从而提高性能。有关何时将连接传递给 DBMS 的信息，请参阅附录 C“数据库用户信息”。

连接有几种类型，大致分为内连接和外连接，本章将详细讨论。对于除交叉连接以外的所有连接，SQL 语句中都包含连接条件，指定每个表中的哪些列要连接以及列内容应如何匹配。对于内连接，连接条件可以在 ON 或 WHERE 子句中指定，而在 PROC SQL 中，外连接条件只能在 ON 子句中指定。交叉连接（即笛卡尔积）是一个例外。它们是一种仅通过 FROM 子句创建、不指定连接条件的内连接形式。

**提示：** SQL 优化器在连接处理中的作用在第 6 章“创建和管理表与视图”中介绍，其中还包括有关使用索引优化性能的信息。

## FROM-ON 子句连接与 WHERE 子句连接

ON 子句连接的处理方式与在 WHERE 子句中指定连接条件的连接完全相同。由于 WHERE 子句仅限于内连接，你可能会疑惑为什么要学习 WHERE 子句连接语法，以及何时会选择 WHERE 子句而不是 ON 子句。

与 RDBMS 系统相关的一些 SQL 语言不支持 ON 子句。ON 子句是在 SQL-92 标准语言中引入的，主要用于支持外连接。然而，并非所有随数据库系统提供的商用 SQL 产品都完全符合 SQL-92 标准。例如，Oracle 8 和 8i 版本以及 Sybase 11 版本不支持 ON 子句；但是，DB2 7.1 版本、Microsoft SQL Server 2000 和 Oracle 9i 版本支持 ON 子句。因此，如果你使用 SQL 直通功能，WHERE 子句可能是你唯一的选择。

许多用户发现在连接两个以上的表时，WHERE 子句更直观、更易于使用。然而，其他用户发现在 ON 子句中指定连接条件、在 WHERE 子句中列出其他条件更为合理。在 PROC SQL 中，内连接使用哪种连接形式完全由你决定。如果你还打算使用特定于数据库的 SQL，最好选择与你的数据库一致的形式。

本章将展示这两种连接形式。然而，在整本书中更多地使用了 WHERE 子句连接。只要可能，我就使用 WHERE 子句进行连接，因为我发现在连接两个以上的表时它们更容易构建。此外，我编写的几乎每个查询都已经有一个 WHERE 子句，因此我所有的条件——包括我的连接条件——都包含在一个子句中。

最后一点：熟悉其中一种形式的细微差别和技巧有助于防止错误。根据哪种语法形式对你来说最直观并且满足你大部分的编程需求，在 WHERE 和 ON 子句之间做出选择。然后始终如一地使用它。

## 内连接

内连接将一个表中的行与一个或多个其他表中的行进行匹配。在处理过程中，组合后的行存储在临时表中，SELECT 语句可以列出任何原始表中的列。你可以使用 WHERE 或 ON 子句中设置的可选连接表达式来指定表中的行应如何匹配。通过在 WHERE 子句中包含条件，可以将报表限制为特定的行。




**提示：** 内连接（交叉连接除外）要求用于构造连接的每一列中的数据类型相同。使用 PUT 和 INPUT 函数进行任何必要的数据类型转换。列名、字符数据的长度以及为数值数据声明的小数位数不必匹配。

## 交叉连接

![](img/7f8c1489153dfbbd285318e55a852e80_176_0.png)

```
General form:
FROM    <libref>.<table> <alias>, <libref>.<table> <alias>
        <...>
```

最简单的连接形式是交叉连接。交叉连接通过在 SELECT 语句的 FROM 子句中包含两个或多个表来实现。会创建一个结果集，它将一个表中的所有行与 FROM 子句中命名的一个或多个附加表中的每一行进行匹配。这种类型的结果称为笛卡尔积，因为会生成由每个表贡献的每一行所有可能的组合。

**提示：** 并非所有作者都认为交叉连接是一种真正的连接，因为交叉连接会产生笛卡尔积。我选择将交叉连接视为一种连接，因为它确实像内连接一样起作用，即将一个表中的列与另一个表中的列进行匹配。然而，与其他连接不同，交叉连接不设置连接条件。

下一个示例展示了一个交叉连接的简单示例。SELECT 语句从 client 表和 address 表中检索位于美国的地址的行。如果你仔细观察结果输出，会注意到从 client 表中检索到的每条记录都会针对 address 表中具有美国地址的每条记录重复一次。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
SELECT company, address
FROM bluesky.client, bluesky.address
WHERE country = 'USA';
```

| 公司 | 地址 |
|---|---|
| University of Texas | 6015 Pine Street |
| Chicago State University | 6015 Pine Street |
| Heffers Booksellers | 6015 Pine Street |
| National University of Singapore | 6015 Pine Street |
| University of Adelaide | 6015 Pine Street |
| Heymann's | 6015 Pine Street |
| Cosmos 2000 | 6015 Pine Street |
| Lawrence Books | 6015 Pine Street |
| University of Texas | 951 South King Drive |
| Chicago State University | 951 South King Drive |
| Heffers Booksellers | 951 South King Drive |
| National University of Singapore | 951 South King Drive |
| University of Adelaide | 951 South King Drive |
| Heymann's | 951 South King Drive |
| Cosmos 2000 | 951 South King Drive |
| Lawrence Books | 951 South King Drive |

提示：SQL 优化器不用于交叉连接。SAS 日志中会写入一条确认查询无法优化的消息：

注意：执行此查询涉及执行一个或多个无法优化的笛卡尔积连接。

你可以通过增加 BUFSIZE 选项来提高交叉连接或笛卡尔积连接的性能。有关在 PROC SQL 中工作时可用选项的信息，请参见第 2 章“使用 PROC SQL”。

下图提供了 company 表和 address 表中的几条记录，以帮助说明上面显示的笛卡尔积结果。WHERE 子句将 address 表中选择的行限制为两个高亮显示的行。查询没有限制从 company 表中检索的行；因此，该表中的每一行都成为报告的一部分。上面显示的报告中，company 表中的每一行都列出了两次，对应从 address 表中检索到的每一行。

提示：如何创建这样的表，使每个表中的客户编号相同？有关表的创建、数据的插入以及外键到主键关系的信息，请参见第 6 章“创建和管理表与视图”。

第 5 章 使用两个或多个表

167

| 客户编号 | 公司 |
| :--- | :--- |
| 1001 | University of Texas |
| 2010 | Chicago State University |
| 3007 | Heffers Booksellers |
| 4008 | National University of Singapore |
| 5005 | University of Adelaide |
| 6090 | Heymann's |
| 7008 | Cosmos 2000 |
| 8003 | Lawrence Books |

表名：COMPANY

| 客户编号 | 地址 | 国家 |
| :--- | :--- | :--- |
| 1001 | 6015 Pine Street | USA |
| 2010 | 951 South King Drive | USA |
| 3007 | 200 Trinity St. | UK |
| 4008 | 6D Lor Ampas | Singapore |
| 5005 | 1025 North Terrace | Australia |
| 6090 | Flemmingstr. 270 | Germany |
| 7008 | 190 rue de l’Arc de Triomphe | France |
| 8003 | 359 T 41st at Dunbar | Canada |

表名：ADDRESS

**提示：** SELECT 语句返回的行不会按任何特定顺序报告。它们通常按 SQL 处理器检索它们的顺序报告。使用 ORDER BY 子句控制报告的排序顺序。

## FROM 子句限制

笛卡尔积或交叉连接在 FROM 子句中不使用 JOIN 关键字。如果在 FROM 子句中的两个表之间包含 JOIN 关键字，则需要 ON 子句。然而，交叉连接不比较两个表中的列值；因此，ON 子句不适用。

下一个示例展示了一个简单的 SELECT 语句，它尝试在 FROM 子句中使用 INNER JOIN 关键字在 client 表和 address 表之间实现交叉连接。该语句生成的 SAS 错误消息包含在示例中。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
SELECT company, address
FROM bluesky.client INNER JOIN bluesky.address
WHERE country = 'USA';
```

SAS 日志：

```
513 PROC SQL;
514

515 SELECT company, address
516 FROM bluesky.client INNER JOIN bluesky.address
517 WHERE country = 'USA';

22
76
ERROR 22-322: Syntax error, expecting one of the following: a name, (, AS, ON.

ERROR 76-322: Syntax error, statement will be ignored.
```

> 提示：尽管有时笛卡尔积是可取的，但它通常是由无效的 WHERE 或 ON 子句或缺少 WHERE 子句生成的。在测试查询时，考虑使用 LOOPS 选项来限制 SELECT 语句处理的行数。这样，在检索数百行之前，就可以捕获意外生成的大型笛卡尔积。

```
768 PROC SQL loops = 50;
769 SELECT *
770 FROM bluesky.stock,
771 bluesky.order;
```

注意：执行此查询涉及执行一个或多个无法优化的笛卡尔积连接。
注意：PROC SQL 语句被 LOOPS=50 选项中断。

警告：如果你为 loops 设置的值过低，可能会阻碍连接过程。例如，如果你设置 loops=50，并且连接变量在那些前 50 行中不存在匹配条目，则连接将失败。

## 等值连接（简单连接）

等值连接通过在 WHERE 子句或 ON 子句中指定连接条件，控制两个或多个表中的行如何组合。连接条件指示一个表中出现的哪一列或表达式要与另一个表中的列或表达式连接。SAS 会检查连接所指示的两列中的值是否完全匹配。如果找到匹配，则两行组合或连接在一起，从而可以检索任一表中的列值。

SAS/ACCESS 和 SQL Pass-Through Facility 用户：等值连接通常用于使用主键和外键连接表。外键关系通常是在父表的主键和子表的外键之间构造的；只有存储在父表主键列中的值才能出现在子表的外键列中。因此，基于这些键列构建的等值连接会在两个表的所有行之间产生匹配。

## FROM-WHERE 子句等值连接

- SELECT
- INTO
- FROM
- FROM
- WHERE
- GROUP BY
- HAVING
- ORDER BY
- USING.

```
General

FROM <libref>.<table alias>, <libref>.<table alias>
<,...>

WHERE <table alias>.<column>expression = <table alias>.<column>expression
<LOGICAL OPERATOR condition...>
```

下一个示例中的 SELECT 语句包含一个简单的等值连接。在此示例中，client 表和 orders 表使用 clientno 列中的值连接起来，以在表之间建立链接，并检索所有在 4 月份下达的订单。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";
TITLE1 "Product orders by company";
SELECT o.prodcode "Product Code", o.ord_date "Date Ordered",
c.company "Company"
FROM bluesky.client c, bluesky.order o
WHERE c.clientno = o.clientno
and month(o.ord_date) = 4;
```

提示：除连接过程所需的条件外，还可以将其他条件添加到 WHERE 子句中。连接条件与其他条件之间的链接使用 AND 逻辑运算符建立。





请注意，在上面的示例中，FROM 子句中列出的每个表都分配了一个别名，并且每个列都使用了适当的别名作为前缀。出现在多个表中的列必须包含限定符，通过名称或别名来标识源表。此查询还为 SELECT 子句中的每个列添加了限定符，尽管 orders 表和 client 表中没有一个列是同时存在的。添加限定符是为了提高查询的可读性；它使人们清楚地知道，产品代码和订单日期列存储在 orders 表中，而公司名称存储在 client 表中。

**提示：** 在多个表中出现的同名列必须加以限定。通过为列名添加前缀来引用列的源表，该前缀可以是别名或表名。否则，类似如下的错误消息将被写入您的 SAS 日志：

```
ERROR: Ambiguous reference, column procode is in more than one table.
```

虽然这并非严格必要，但在包含两个或更多连接表的 SQL 查询中，建议将表名或别名作为每个列的前缀。这样可以使查询更具可读性，也更容易调试。为每个表选择一个简单的单字符或双字符别名，以便使语句易于阅读并减少输入量。

下一个示例给出了前一个示例中 SELECT 语句处理步骤的图形表示。图中展示了 orders 表中选定的列，包括四月下单的订单详情，并按产品代码 (procode) 排序。图中还包含了 client 表中每个客户的客户编号 (clientno) 和公司列。当基于 orders 表和 client 表中 clientno 列的值构建连接时，行将按所示方式连接在一起。

**提示：** 虽然 clientno 列名在 orders 表和 client 表中相同，但这并不是连接表所必需的。连接的列必须具有相同的数据类型，但它们的名称和其他列修饰符可以不同。此外，可以对接住列中的一个或多个应用 SUBSTR 或 MAX 等函数。有关函数的信息包含在第 4 章“函数”中。

| clientno | address | country |
|---|---|---|
| 1001 | 6015 Pine Street | USA |
| 2010 | 951 South King Drive | USA |
| 3007 | 200 Trinity St. | UK |
| 4008 | 6D Lor L Amps | Singapore |
| 5005 | 1025 North Terrace | Australia |
| 6090 | Flemmingstr. 270 | Germany |
| 7008 | 190 rue do l' Arc de Triomphe | France |
| 8003 | 359 T 41" at Dunbar | Canada |

| clientno | company |
|---|---|
| 1001 | University of Texas |
| 2010 | Chicago State University |
| 3007 | Heffers Booksellers |
| 4008 | National University of Sydney |
| 5005 | University of Adelaide |
| 6090 | Heymann's |
| 7008 | Cosmos 2000 |
| 8003 | Lawrence Books |

![](img/7f8c1489153dfbbd285318e55a852e80_182_0.png)

| | clientno | company | country | address |
|---|---|---|---|---|
| First Result Set | 1001 | University of Texas | USA | 6015 Pine Street |
| | 2010 | Chicago State University | USA | 951 South King Drive |
| Second Result Set | 1001 | University of Texas | USA | 200 Trinity St. |
| | 2010 | Chicago State University | USA | 200 Trinity St. |
| | 3007 | Heffers Booksellers | UK | 200 Trinity St. |
| | 4008 | National University of Sydney | Singapore | 200 Trinity St. |
| | 5005 | University of Adelaide | Australia | 200 Trinity St. |
| | 6090 | Heymann's | Germany | 200 Trinity St. |
| | 7008 | Cosmos 2000 | France | 200 Trinity St. |
| | 8003 | Lawrence Books | Canada | 200 Trinity St. |

**提示：** 连接产品通常基于构建连接的列进行排序。使用 ORDER BY 子句来控制报告中的排序。

表中可能有多行与另一表中的行匹配或连接。如果您查看示例中高亮的行，会注意到 *orders* 表中有两行的客户编号 (clientno) 值为 5005。当基于 clientno 列连接表时，其中每一行都与 *client* 表中具有相同值的行组合。SQL 查询的结果显示在下一个示例中。

| Product Code | Date Ordered | Company |
| :--- | :--- | :--- |
| 200145 | 12APR04 | Chicago State University |
| 400128 | 12APR04 | Chicago State University |
| 200507 | 08APR04 | National University of Singapore |
| 400100 | 11APR03 | University of Adelaide |
| 500238 | 12APR04 | University of Adelaide |
| 300456 | 10APR04 | Heymann's |
| 400128 | 11APR03 | Cosmos 2000 |
| 600489 | 12APR04 | Cosmos 2000 |

**提示：** 用于构建连接的列或表达式不必包含在报告中。在上面的示例中，客户编号 (clientno) 列用于连接表，但报告中包含的是公司名称而非客户编号。此技术还可用于将存储在一个表中的格式化标签或其他详细信息与另一个表中的值或代码相关联。

部署在数据仓库中的雪花模式和星型模式通常通过连接维度表来翻译事实表中的代码。事实表存储按一个或多个代码或维度分组的度量值。代码的字段描述存储在维度表中。

在 SAS DATA 步骤中，与 MERGE 语句一起使用的 BY 语句会产生相同的结果。

下一个示例给出了一个等效的 DATA 步骤，以实现上述相同的等值连接。这些语句的处理与上面的 SELECT 语句不同。首先使用 PROC SORT 按连接列 clientno 对每个表中的数据排序。在 DATA 步骤中，每个表中具有相同列编号的所有行将被连接或合并。然后使用 IF 语句将数据集限制为四月订单的记录。

**提示：** 当表未预先排序时，PROC SQL 连接可能优于 DATA 步骤合并操作。SQL 优化器具有一个哈希连接选项，该选项使用一种算法，消除了连接操作前对表排序的需求。有关优化查询性能的更多信息包含在第 6 章“创建和管理表和视图”中。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore";

PROC SORT data=bluesky.client;
  by clientno;
RUN;

PROC SORT data=bluesky.order;
  by clientno;
RUN;

DATA MERGEALL;
  MERGE bluesky.client
        bluesky.order
  BY clientno;
  IF month(ord_date) = 4;

LABEL prodcode = 'Product Code'
      company = 'Company'
      ord_date = 'Date Ordered';
RUN;

PROC PRINT noobs label;
  var prodcode ord_date company;
RUN;
```

| Product Code | Date Ordered | Company |
| :--- | :--- | :--- |
| 200145 | 12APR04 | Chicago State University |
| 400128 | 12APR04 | Chicago State University |
| 200507 | 08APR04 | National University of Singapore |
| 400100 | 11APR03 | University of Adelaide |
| 500238 | 12APR04 | University of Adelaide |
| 300456 | 10APR04 | Heymann's |
| 400128 | 11APR03 | Cosmos 2000 |
| 600489 | 12APR04 | Cosmos 2000 |

上述示例使用 AND 运算符将结果限制为两个表中客户编号匹配且订单放置在四月的行。但如果使用 OR 运算符会怎样？

在下一个示例中，一个连接条件与包含 OR 运算符的子集条件相结合。您可能预期只看到匹配的行（client 表中的客户编号与 address 表中的客户编号匹配），对应居住在美国或英国的客户。相反，该查询生成了 client 表中每个客户与 address 表中每个美国或英国地址的笛卡尔积。

**警告：** 在包含连接条件的 WHERE 子句中包含 OR 逻辑运算符可能会产生意外结果。除非精心构建，否则满足任一条件的行之间将生成笛卡尔积。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore";
SELECT c.company, a.address
FROM bluesky.client c, bluesky.address a
WHERE c.clientno = a.clientno
  AND (country = 'USA' OR country = 'UK');
```

| company | address |
|---|---|
| University of Texas | 6015 Pine Street |
| University of Texas | 200 Trinity St. |
| Chicago State University | 951 South King Drive |
| Chicago State University | 200 Trinity St. |
| Heffers Booksellers | 200 Trinity St. |
| National University of Singapore | 200 Trinity St. |
| University of Adelaide | 200 Trinity St. |
| Heymann's | 200 Trinity St. |
| Cosmos 2000 | 200 Trinity St. |
| Lawrence Books | 200 Trinity St. |

上述查询在生成上述示例结果时处理了两个表连接。address 表和 client 表中客户编号匹配的行被连接，并选择了位于美国的客户。然而，client 表中的所有行随后与位于英国的单个地址连接，生成了所有可能唯一组合的笛卡尔积。





表名：ADDRESS

| clientno | address | country |
| --- | --- | --- |
| 1001 | 6015 Pine Street | USA |
| 2010 | 951 South King Drive | USA |
| 3007 | 200 Trinity St. | UK |
| 4008 | 6D Lor Ampas | Singapore |
| 5005 | 102S North Terrace | Australia |
| 6090 | Flemmingstr. 270 | Germany |
| 7008 | 190 rue de l'Arc de Triomphe | France |
| 8003 | 359 T 41st at Dunbar | Canada |

表名：CLIENT

| clientno | company |
| --- | --- |
| 1001 | University of Texas |
| 2010 | Chicago State University |
| 3007 | Heffers Booksellers |
| 4008 | National University of Singapore |
| 5005 | University of Adelaide |
| 6090 | Heymann's |
| 7008 | Cosmos 2000 |
| 8003 | Lawrence Books |

生成笛卡尔积或交叉联接

|  | clientno | company | country | address |
| --- | --- | --- | --- | --- |
| 第一个结果集 | 1001 | University of Texas | USA | 6015 Pine Street |
|  | 2010 | Chicago State University | USA | 951 South King Drive |
| 第二个结果集 | 1001 | University of Texas | USA | 200 Trinity St. |
|  | 2010 | Chicago State University | USA | 200 Trinity St. |
|  | 3007 | Heffers Booksellers | UK | 200 Trinity St. |
|  | 4008 | National University of Singapore | Singapore | 200 Trinity St. |
|  | 5005 | University of Adelaide | Australia | 200 Trinity St. |
|  | 6090 | Heymann's | Germany | 200 Trinity St. |
|  | 7008 | Cosmos 2000 | France | 200 Trinity St. |
|  | 8003 | Lawrence Books | Canada | 200 Trinity St. |

如果按照下一个示例所示的两种写法之一改写该查询，那么运行查询时只报告三行。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\*";
SELECT c.company, a.address
FROM bluesky.client c, bluesky.address a
WHERE c.clientno = a.clientno and country = 'USA'
or c.clientno=a.clientno and country = 'UK';

SELECT c.company, a.address
FROM bluesky.client c, bluesky.address a
WHERE c.clientno = a.clientno and (country = 'USA' or country = 'UK');
```

| company | address |
| --- | --- |
| University of Texas | 6015 Pine Street |
| Chicago State University | 951 South King Drive |
| Heffers Booksellers | 200 Trinity St. |

作为对比，下一个示例中还将该查询改写为一个 DATA 步。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\*";
PROC sort data=bluesky.address;
by clientno;

DATA MERGEALL;
MERGE bluesky.client (in=in1)
bluesky.address (in=in2);
BY clientno;
if (country='USA' or country='UK') and (in1 and in2);

PROC print noobs;
var company address;
RUN;
```

下一个示例说明了一个等值联接。**WHERE** 子句包含一个联接表达式，将 *stock* 表中的产品代码列与 *orders* 表中的产品代码列关联起来。在此查询中，**WHERE** 子句还添加了另一个条件，将检索到的行限制为类别为 arts 或 general 的行。报告中包含重复的书，因为 *stock* 表中的产品代码可能会针对 *orders* 表中不同的日期或客户而重复出现。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

TITLE1 "All general and arts books for which there are orders";

SELECT orders.prodcode "Product Code" format= $15.,
stock.category "Category" format= $10.,
stock.title "Title" format= $40.
FROM bluesky.stock, bluesky.orders
WHERE stock.prodcode = orders.prodcode
AND stock.category IN ('arts', 'general')
ORDER BY stock.category, stock.title;
```

所有有订单的 general 类和 arts 类图书

| Product Code | Category | Title |
| --- | --- | --- |

**提示：** 在包含表联接的查询中，允许使用 GROUP BY、HAVING、INTO 和 ORDER BY 子句。

在下面的示例中，我们使用了相同的查询，但格式略有不同。在这个 SELECT 语句中，为 FROM 子句中列出的每个表都指定了别名。使用别名是可选的，但它可以让查询更易于编写。注意，我们的 WHERE 子句使用 OR 逻辑运算符来构建类别条件。SELECT 子句已被修改为包含 DISTINCT 关键字，这样被订购多次的书在结果集中只会出现一次。最后，ORDER BY 子句采用了位置形式，而不是列名。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";
TITLE1 'All general and arts books for which there are orders';
SELECT DISTINCT o.prodcode "Product Code" format=$15.,
       s.category "Category" format=$10.,
       s.title "Title" format=$40.
FROM bluesky.stock s, bluesky.orders o
WHERE s.prodcode = o.prodcode
  AND (s.category = 'arts' OR s.category = 'general')
ORDER BY 2, 3;
```

| Product Code | Category | Title |
| :--- | :--- | :--- |
| 300678 | arts | Decorative Arts |
| 300289 | arts | Democracy in America |
| 300456 | arts | The Ultimate Philosophy |
| 300680 | arts | The Underground Economy |
| 600489 | general | Mountaineering Skills |
| 600125 | general | The Maestro |
| 600780 | general | Women Writers |

**提示：** 当 WHERE 子句中同时存在联接表达式和其他条件时，建议使用括号。当条件中包含 AND 和 OR 逻辑运算符的组合时尤其如此。

在上述每个示例中，都只联接了两个表。PROC SQL 和 DATA 步的 MERGE 语句都支持多表联接。然而，要创建这样的语句需要多个 DATA 步，并且每个 DATA 步之前都要有相应的 PROC SORT。

下一个示例展示了 PROC SQL 中四个表之间的等值联接。请仔细注意联接条件。联接中使用了 orders 表的两列。stock 表和 orders 表通过产品代码（prodcode）联接，而 orders 表和 client 表在同一个语句中通过客户编号（clientno）联接。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

TITLE1 'Book Orders - First Quarter 2004';

SELECT client.company "Company" format= $30.,
address.city "City" format= $15.,
orders.ord_date "Order Date" ,
stock.title "Title" format= $30.

FROM bluesky.client, bluesky.address,
bluesky.orders, bluesky.stock

WHERE stock.prodcode=orders.prodcode
AND client.clientno=address.clientno
AND orders.clientno=client.clientno
AND ord_date between '01JAN2004'd and '30MAR2004'd

ORDER BY client.company, orders.ord_date;
```

图书订单 - 2004 年第一季度

| Company | City | Order Date | Title |
| --- | --- | --- | --- |
| Cosmos 2000 | Paris | 10MAR04 | Science of Biology |
| Heffers Booksellers | Cambridge | 07MAR04 | Science and Technology |
| Lawrence Books | Vancouver | 01FEB04 | The Maestro |
| Lawrence Books | Vancouver | 10MAR04 | Medical Education in School |
| Lawrence Books | Vancouver | 10MAR04 | Computer: Beginners Guide |
| National University of Singapo | Singapore | 01FEB04 | Women Writers |
| National University of Singapo | Singapore | 10MAR04 | The Maestro |

**提示：** 如果在 SELECT 语句的各个子句之间留出空格，复杂查询会更容易理解。

请将上面的 PROC SQL 示例与下一个示例中所示的、完成相同任务所需的 DATA 步语句和过程进行比较。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

PROC sort data=bluesky.client;
by clientno;

PROC sort data=bluesky.address;
by clientno;

DATA clntadd (keep=clientno company city);
MERGE bluesky.client (in=in1)
bluesky.address (in=in2);
BY clientno;
if in1 and in2;

PROC SORT data=bluesky.stock;
by prodcode;

PROC SORT data=bluesky.orders;
by prodcode;

DATA stkorder(keep=ord_date clientno title);
MERGE bluesky.stock (in=in1)
bluesky.orders (in=in2);
BY prodcode;
if in1 and in2;
if ord_date >= '01JUN2004'd and ord_date <= '30MAR2004'd;

PROC SORT data=stkorder;
by clientno;

PROC SORT data=clntadd;
by clientno;

DATA final;
MERGE stkorder (in=in1)
clntadd (in=in2);
BY clientno;
if in1 and in2;

PROC SORT data=final;
by company ord_date;

PROC print noobs;
var company city ord_date title;
RUN;
```

让我们更仔细地看一看上面示例中所示的联接机制。下图所示的表表示联接中所使用的各个表的部分选定内容。客户编号（clientno）为 *orders*、*client* 和 *address* 表所共有，可用于联接这些表。产品代码（prodcode）为 *orders* 和 *stock* 表所共有，用于联接 *orders* 表和 *stock* 表。注意，*orders* 表被联接了两次，使用两个不同的列 prodcode 和 clientno 将 *orders* 表与 *stock* 表和 *client* 表关联起来。

SQL 优化器为查询确定一个执行计划，该计划基于成本效益规定联接的处理顺序以及每个联接所采用的方法。联接过程中会发生以下情况；不过，SQL 优化器选择处理它们的顺序可能与此处描述的顺序不同：

-   *client* 表 clientno 列中的每个值都与 *address* 表 clientno 列中的值进行核对。匹配的行被组合起来，形成一个同时包含 *address* 表和 *client* 表各列的内部表。在下表中，只有客户编号为 2010、3007 和 4008 的行被联接起来。

-   *orders* 表 clientno 列中的每个值都与 *client* 表 clientno 列中的值进行核对。匹配的行被组合起来，形成一个同时包含 *client* 表和 *orders* 表各列的内部表。在下表中，只有客户编号为 4008 和 3007 的行被联接起来。

-   *orders* 表中的 prodcode 列值与 *stock* 表中的每个 prodcode 值进行比较，将值匹配的行联接在一起。在下表中，只有产品代码为 100345 和 100406 的行被联接起来。

-   最后，将组合后的 *stock-orders* 表与组合后的 *client-orders-address* 表进行比较，联接 clientno 值匹配的行。只报告所有表中满足全部联接条件的那些行。在下表中，只有一行满足所有联接条件：客户编号 3007，剑桥的 Heffers Booksellers，订购产品 100406。

SQL 优化器会评估 MERGE、INDEX 或 HASH 联接方法是否为每个联接提供最佳性能。优化器会制定一个执行计划，其中指定联接的顺序、联接方法以及联接过程的其他方面。要查看执行计划，请在调用 PROC SQL 时使用 _METHOD 选项。有关 SQL 优化器以及执行计划解读的信息见第 6 章“创建和管理表与视图”。




| 产品代码 | 订购日期 | 客户编号 |
|---|---|---|
| 600125 | 01FEB04 | 8003 |
| 600780 | 01FEB04 | 4008 |
| 100406 | 07MAR04 | 3007 |
| 100345 | 10MAR04 | 7008 |

| 客户编号 | 公司 |
|---|---|
| 1001 | 德克萨斯大学 |
| 2010 | 芝加哥州立大学 |
| 3007 | 赫弗斯书店 |
| 4008 | 新加坡国立大学 |

| 产品代码 | 书名 |
|---|---|
| 100340 | 地质学：火山 |
| 100345 | 生物学 |
| 100406 | 科学与技术 |
| 100601 | 数学中的自由思考 |

| 客户编号 | 城市 |
|---|---|
| 2010 | 芝加哥 |
| 3007 | 剑桥 |
| 4008 | 新加坡 |
| 5005 | 阿德莱德 |

提示：在 WHERE 子句中，要在 n 个表之间形成等值连接，所需的表达式数量为 n-1。

## FROM-ON 子句等值连接

```
SELECT
INTO
FROM
WHERE
GROUP BY
HAVING
ORDER BY
USING
```

```
General form:
FROM <libref>.<table alias> <INNER> JOIN <libref>.<table alias>
ON <table alias>.<column> | <expression> = <table alias>.<column> | <expression>
<, table JOIN KEYWORD table ON join condition...>
<LOGICAL OPERATOR condition...>
```

也可以使用 FROM 和 ON 子句构造等值连接。两个表都列在 FROM 子句中，但它们由 JOIN 关键字而不是通常的逗号分隔。JOIN 表达式后面紧跟一个 ON 子句，用于指示要链接或匹配的列。

下一个示例展示了一个查询，它使用 INNER JOIN 关键字和 ON 子句连接 stock 和 orders 表。查询中还添加了一个 WHERE 子句，将所选图书的类别限制为 arts 和 general 类别。添加 DISTINCT 关键字是为了从结果集中消除重复的图书；如果一本书被订购多次，就会出现重复。下一个示例中所示的查询产生的输出与上面示例中的输出相同。

```
TITLE1 "All general and arts books for which there are orders";
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
SELECT DISTINCT orders.prodcode "Product Code" FORMAT=$15.,
stock.category "Category" FORMAT=$10.,
stock.title "Title" FORMAT=$40.
FROM bluesky.stock INNER JOIN bluesky.orders
ON stock.prodcode=orders.prodcode
WHERE stock.category = 'arts' OR stock.category = 'general'
ORDER BY 2,3;
```

| 产品代码 | 类别 | 书名 |
|---|---|---|
| 300678 | 艺术 | 装饰艺术 |
| 300289 | 艺术 | 美国的民主 |
| 300456 | 艺术 | 终极哲学 |
| 300680 | 艺术 | 地下经济 |
| 600489 | 综合 | 登山技巧 |
| 600125 | 综合 | 大师 |
| 600780 | 综合 | 女性作家 |

提示：使用 ON 子句时，有两条重要规则需要记住：

- 只有在 FROM 子句中的两个表之间包含某种形式的 JOIN 关键字时，才允许使用 ON 子句。
- 对于由 JOIN 关键字链接的每两个表，必须有一个 ON 连接条件。

与 WHERE 子句形式的连接一样，ON 子句格式中也可以使用别名。下一个示例包含上述 SQL 查询的一个变体，已改写为使用别名。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
TITLE1 'All general and arts books';
SELECT o.prodcode "Product Code" FORMAT=$15.,
       s.category "Category" FORMAT=$10.,
       s.title "Title" FORMAT=$40.
FROM bluesky.stock s JOIN bluesky.orders o
ON s.prodcode = o.prodcode
WHERE s.category IN ('arts','general')
ORDER BY 2;
```

所有综合类和艺术类图书

| 产品代码 | 类别 | 书名 |
|---|---|---|
| 300680 | 艺术 | 地下经济 |
| 300678 | 艺术 | 装饰艺术 |
| 300456 | 艺术 | 终极哲学 |
| 300680 | 艺术 | 地下经济 |
| 300456 | 艺术 | 终极哲学 |
| 300289 | 艺术 | 美国的民主 |
| 300456 | 艺术 | 终极哲学 |
| 600780 | 综合 | 女性作家 |
| 600489 | 综合 | 登山技巧 |
| 600125 | 综合 | 大师 |
| 600125 | 综合 | 大师 |
| 600125 | 综合 | 大师 |
| 600125 | 综合 | 大师 |

下一个示例给出一个简单的 SELECT 语句，其中包含基于 ON 子句的等值连接。ON 子句规定，将使用 orders 表和 client 表中的 clientno 列来构造连接。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

TITLE1 'Product orders by company';

SELECT orders.prodcode label="Product Code" FORMAT=$8.,
orders.ord_date "Date Ordered" FORMAT=date9.,
client.company "Company" FORMAT=$40.

FROM bluesky.orders JOIN bluesky.client
ON orders.clientno = client.clientno
WHERE month(ord_date)=4
ORDER BY 1;
```

| 产品代码 | 订购日期 | 公司 |
|---|---|---|
| 200145 | 12APR2004 | 芝加哥州立大学 |
| 200507 | 08APR2004 | 新加坡国立大学 |
| 300456 | 10APR2004 | 海曼书店 |
| 400100 | 11APR2003 | 阿德莱德大学 |
| 400128 | 11APR2003 | 宇宙2000 |
| 400128 | 12APR2004 | 芝加哥州立大学 |
| 500238 | 12APR2004 | 阿德莱德大学 |
| 600489 | 12APR2004 | 宇宙2000 |

> **提示：** 关键字 JOIN 和 INNER JOIN 是同义的；大多数程序员认为使用 JOIN 关键字就足够了。

当通过 ON 子句连接多个表时，必须特别小心。请记住，FROM 子句连接表达式中只能引用两个表，并且 ON 子句必须紧随其后。必须将一个或多个附加条件添加到 ON 子句中，以确保每一步连接得到的表能够连接在一起。

下一个示例展示了一个使用 ON 子句的三表连接。在此示例中，*库存* 和 *订单* 表使用产品代码（prodcode）列进行连接。然后，*客户* 表和 *订单* 表使用客户编号（clientno）列进行连接。示例中包含了查询结果。

请注意，第二个 ON 子句添加了另一个连接条件，通过 *prodcode* 和 *clientno* 两列，将第二次连接中的 *订单* 表与第一次连接中的 *订单* 表链接起来。由于 *订单* 表在该子句中被多次引用，因此为其分配了两个不同的别名。

> **提示：** 所有 ON 子句别名和表引用必须在该表出现在 FROM 子句之后才能使用。在下一个示例中，将 *order1* 中的 *prodcode* 列与 *order2* 中的 *prodcode* 链接起来的附加条件不能包含在第一个 ON 子句中，因为 *order2* 别名尚未创建。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
TITLE1 'All General Book Orders - Order, Stock and Client tables';
SELECT    client.company "Company" FORMAT=$20.,
         order2.clientno "Client #" FORMAT=10.,
         order1.prodcode "Product Code" FORMAT=$15.,
         stock.title "Title" FORMAT=$20.
FROM      bluesky.stock JOIN bluesky.orders order1
ON stock.prodcode=order1.prodcode,

      bluesky.client JOIN bluesky.orders order2
ON order2.clientno = client.clientno
AND order1.prodcode = order2.prodcode
AND order1.clientno = order2.clientno
WHERE     stock.category = 'general';
```

所有综合类图书订单 - 订单、库存和客户表

| 公司 | 客户编号 | 产品代码 | 书名 |
| --- | --- | --- | --- |
| 赫弗斯书店 | 3007 | 600125 | 大师 |
| 劳伦斯书店 | 8003 | 600125 | 大师 |
| 国立大学 | 4008 | 600125 | 大师 |
| 芝加哥州立大学 | 2010 | 600125 | 大师 |
| 宇宙2000 | 7008 | 600489 | 登山技巧 |
| 国立大学 | 4008 | 600780 | 女性作家 |

## 第 5 章 使用两个或多个表

**提示：** `JOIN` 表达式必须紧跟一个与该表达式相关的 `ON` 子句。`FROM-ON` 连接表达式之间不存在隐式的 `AND`，因此必须添加附加条件来链接每个连接表达式的结果。

当连接两个以上的表时，会在第一个 `ON` 子句末尾添加一个*逗号*，然后通过另一个 `ON` 子句添加由 `JOIN` 关键字链接的接下来的两个表。

使用 `ON` 子句构造的多表连接既难以编写，也难以理解。在 `WHERE` 子句中指定两个或更多表的连接条件，可以生成可读性更好的查询。你在构造连接时也更不容易出错。

在下一个示例中，使用 `WHERE` 子句构造连接的与上述相同的查询被给出。它既更容易理解，也更容易编写。所有从中提取数据的表都包含在单个 `FROM` 子句中。此外，构造连接所需的全部条件都集中在 `WHERE` 子句中，并且每个表只被引用一次。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

SELECT client.company "Company" FORMAT=$20.,
orders.clientno "Client #" FORMAT=10.,
orders.prodcode "Product Code" FORMAT=$15.,
stock.title "Title" FORMAT=$20.
FROM bluesky.stock, bluesky.orders,
bluesky.client
WHERE orders.clientno = client.clientno
and stock.prodcode=orders.prodcode
and stock.category = 'general';
```

| 公司 | 客户编号 | 产品代码 | 书名 |
| --- | --- | --- | --- |
| 芝加哥州立大学 | 2010 | 600125 | 大师 |
| 宇宙2000 | 7008 | 600489 | 登山技巧 |
| 赫弗斯书店 | 3007 | 600125 | 大师 |
| 劳伦斯书店 | 8003 | 600125 | 大师 |
| 国立大学 | 4008 | 600125 | 大师 |
| 国立大学 | 4008 | 600780 | 女性作家 |



下一个示例说明了使用 SQL Pass-Through Facility 在名为 *master* 的 Oracle 数据库中进行 *orders* 表和 *stock* 表之间的等值连接。内部 Pass-Through SQL 语句中 WHERE 子句的条件将连接这些表，并限制从 FROM 子句中引用的数据库表中检索的行。然后，这些行会被传递到 SAS 会话，由外部 SELECT 语句进行处理。

内部特定于数据库的 SELECT 语句与 SAS 解释的外部 SELECT 语句之间存在几个重要差异。请注意，WHERE 子句中的日期是以 Oracle 能理解的格式呈现的，而不是 SAS 格式。此外，用于报告格式化的 SAS 选项包含在外部 SELECT 语句中，而不是内部语句中。

**SQL Pass-Through Facility 用户：** 尽管在使用 SQL Pass-Through Facility 时，内部和外部 SELECT 语句都可以包含 WHERE 子句来筛选数据，但应在数据库端进行筛选。

内部 SELECT 语句中的 WHERE 子句限制了可供 SAS 会话使用的行数。外部 SELECT 语句中 WHERE 子句的条件应用于内部 SELECT 语句返回给 SAS 会话的数据库表行。如果数据库非常大，这可能会导致您的 SAS 会话产生大量的资源需求且性能低下。

```
PROC SQL;
    CONNECT to oracle (user=scott password=tiger path=master);

    TITLE1 "Sales Information by Product Code and Author";
    TITLE2 "January 1, 2004 to May 31, 2004";

    SELECT prodcode "Product Code" format=$15.,
    auth_lst "Author" format=$15.,
    mqty "Average Quantity" format=comma8.2,
    mprice "Average Price" format=comma10.2,
    smprice "Quantity * Price" format=comma10.2
    FROM connection to oracle /* determines records returned to the SAS session*/
    (SELECT stock.prodcode,
    stock.auth_lst,
    avg(orders.quantity) as mqty,
    avg(stock.price) as mprice,
    sum(orders.quantity*stock.price) as smprice
    FROM bluesky.orders, bluesky.stock
    WHERE orders.ord_date between '01-JAN-2004' and '31-MAY-2004'
    and stock.prodcode = orders.prodcode
    GROUP BY stock.prodcode, stock.auth_lst
    ORDER BY stock.auth_lst);

DISCONNECT from oracle;
QUIT;
```

**提示：** 您会注意到内部 SELECT 语句中的语法与下一个示例中所示的 PROC SQL SELECT 语句语法不同。传递给 DBMS 的查询必须与该 DBMS 原生的 SQL 保持一致。在许多情况下，差异很小；如果收到错误消息，请检查是否使用了正确的语法。

在下一个示例中，上面 SQL Pass-Through Facility 示例中显示的相同查询使用 SAS/ACCESS LIBNAME 语句展示。

```
LIBNAME oralib ORACLE
   user=scott password=tiger path=master schema=bluesky;
   TITLE1 "Sales Information by Product Code and Author";
   TITLE2 "January 1, 2004 to May 31, 2004";
   SELECT stock.prodcode "Product Code" format=$15.,
            stock.auth_lst "Author" format=$15.,
            avg(orders.quantity) as mqty "Average Quantity"
            format=comma8.,
            avg(stock.price) as mprice "Average Price" format=comma10.2,
            sum(orders.quantity*stock.price) as smprice "Quantity *
            Price" format=comma10.2
   FROM oralib.orders, oralib.stock
   WHERE orders.ord_date between '01JAN2004'd and '31MAY2004'd
      and stock.prodcode = orders.prodcode
   GROUP BY stock.prodcode, stock.auth_lst
   ORDER BY stock.auth_lst;
```

**提示：** 将此查询与最后一个示例进行比较。请注意，WHERE 子句中的日期现在以 SAS 格式呈现，并且报告的 SAS 格式化选项包含在 SELECT 语句中。尽管数据是从存储在 Oracle 数据库中的两个表检索的，但查询本身由 SAS 解释和处理。

LIBNAME 语句在连接存储在不同位置中的表时提供了灵活性。在下一个示例中，存储在原生 SAS 库中的 *stock* 表连接到 Oracle 数据库中的当前 *orders* 表和存储在 Microsoft SQL Server 数据库中的归档 *orders* 表。针对 Oracle 和 SQL Server 数据库的 LIBNAME 语句包含适合每个数据库系统的连接参数。SELECT 语句使用在每个 LIBNAME 语句中分配的库引用来指示 FROM 子句中表的位置。

```
LIBNAME oralib ORACLE
   user=scott password=tiger path=master schema=bluesky;

LIBNAME bluesky "C:\mydata\bluesky bookstore\*";

LIBNAME sqlsrv ODBC
   datasrc='bluesky' user=wayne password=john;
```

```
TITLE1 "Sales Information by Product Code and Author";
TITLE2 "January 1, 2004 to May 31, 2004";
TITLE3 "Compared to same period in 2002";

SELECT stock.prodcode "Product Code" format=$15.,
   stock.auth_lst "Author" format=$15.,
   avg(orders.quantity) as mngty2004
   "Average Quantity (2004)" format=comma8.,
   avg(order_2001_2002.quantity) as mngty2002
   "Average Quantity (2002)" format=comma8.,
   avg(stock.price) as mprice "Average Price" format=comma10.2,
   sum(orders.quantity*stock.price) as mprice2004
   "Quantity * Price (2004)" format=comma10.2,
   sum(order_2001_2002.quantity*stock.price) as mprice2002
   "Quantity * Price (2002)" format=comma10.2
FROM oralib.orders, bluesky.stock, sqlsrv.order_2001_2002
WHERE orders.ord_date between '01JAN2004'd and '31MAY2004'd
   and order_2001_2002.ord_date between '01JAN2002'd and
   '31MAY2002'd
   and stock.prodcode = orders.prodcode
   and stock.prodcode = order_2001_2002.prodcode
GROUP BY stock.prodcode, stock.auth_lst;
ORDER BY stock.auth_lst;
```

按产品代码和作者划分的销售信息

2004 年 1 月 1 日至 2004 年 5 月 31 日

与 2002 年同期相比

| 产品代码 | 作者 | 平均数量 (2004) | 平均数量 (2002) | 平均价格 | 数量 * 价格 (2004) | 数量 * 价格 (2002) |
|---|---|---|---|---|---|---|
| 200145 | Bishop | 700 | 363 | 56.25 | 78,750.00 | 40,781.25 |
| 600125 | Dixon | 237 | 100 | 6.95 | 4,948.40 | 2,085.00 |
| 600780 | Paul | 103 | 100 | 8.60 | 885.80 | 860.00 |

**提示：** 本章中讨论的每个连接都可以应用于存储在数据库中的表以及存储在 SAS 原生库中的表。有关连接存储在一个或多个数据库中的表的详细信息，将在附录 C “数据库用户信息” 中更详细地介绍。

## 非等值连接

可以使用比较过程而不是链接相等值来连接两个表。这些类型的连接被称为非等值连接，因为它们使用除等号以外的数学或比较运算符。

**注意：** SQL 优化器在等值连接上表现最好。使用非等值连接时，您会发现处理时间通常会增加。建议改用稍后在本章中介绍的子查询。

WHERE 子句和 ON 子句都可以与 FROM 子句一起使用来构建非等值连接。

### FROM-WHERE 子句非等值连接

![](img/7f8c1489153dfbbd285318e55a852e80_203_0.png)

下一个示例说明了一个简单的非等值连接。在此查询中，检索一个表中所有库存数量（stock）小于或等于该产品重印类别（cutoff）截止值的行。除了非等值连接外，WHERE 子句中还包含了一个等值连接。该等值连接用于将两个表中的重印代码匹配在一起，以确定特定书籍的重印截止值。然后，*stock* 表中的当前库存数量（stock）与 *reprint* 表中的重印截止值（cutoff）进行比较。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";
TITLE1 'Book Titles to be Reprinted';
SELECT stock.title "Title" format=$40.
FROM bluesky.stock, bluesky.reprint
WHERE stock.reprint = reprint.reprint
AND stock.stock LE reprint.cutoff;
```

| 将要重印的书籍标题 |
|---|
| 标题 |
| Book of Science and Nature |
| Materials Science |
| Start a Business Using a Computer |
| Computer: Beginners Guide |
| Risks in Life - % Gain or Loss? |





## 第 5 章 使用两个或多个表

下图展示了*stock*（库存）表的一部分和完整的*reprint*（重印）表，用以说明非等值连接（non-equijoin）的机制。WHERE 子句中的第一个连接表达式匹配两个表中的 reprint 列值。随后将 stock 值与 cutoff 值进行比较，以确定哪些行将包含在报告中。只有下图所示*stock*表部分中标出的四行满足非等值连接的条件。在每种情况下，它们的库存量都小于或等于该重印类别的 cutoff 值。

![](img/7f8c1489153dfbbd285318e55a852e80_204_0.png)

将上一个示例的结果与 PROC FREQ 生成的输出进行比较。在下一个示例中，产品格式再次与*stock*表的 proccode 列关联。由于包含了 *order*=formatted 选项，报告按产品类别对书籍数量进行分组。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

PROC FREQ data=bluesky.stock order=formatted;
TABLES procode;
FORMAT proccode $procot.;
RUN;
```

![](img/7f8c1489153dfbbd285318e55a852e80_204_1.png)

这种格式化可以通过表连接在 PROC SQL 中实现。在下一个示例中，一个名为 prodlabel 的新表存储与每个产品代码范围关联的标签。计数和百分比在上面生成 PROC FREQ 输出的部分所用的 SELECT 语句中计算。在 stock 表中的产品代码与 prodlabel 表中分别表示每个产品代码范围低值和高值的列 prodcode_low 和 prodcode_high 之间构建了两个非等值连接。这些连接为 stock 表中的每个产品代码检索相应的标签。

WHERE 子句中包含了一个 INPUT 函数，用于将 stock 表中的产品代码（一个字符字段）转换为数值。PROC SQL 中不会自动进行数据转换，参与连接的列必须具有相同的数据类型。列之间的连接在函数返回结果之后进行处理。

**提示：** 参与连接的列可以包含函数。如果你还记得第4章“函数”，PROC SQL 中不会自动进行数据转换。连接要求列具有相同的数据类型，因此如有必要，必须为列添加 INPUT 或 PUT 函数。

```
PROC SQL;

LIBNAME bluesky "C:\mydata\bluesky bookstore";

CREATE table bluesky.prodlabel
(prodcode_low num,
prodcode_high num,
description char (25)
);

INSERT into bluesky.prodlabel
values (100000,200000,'General Science')
values (200000,300000,'Engineering')
values (300000,400000,'General Arts')
values (400000,500000,'Medicine')
values (500000,600000,'Information Technology')
values (600000,700000,'General Interest');

SELECT description, count(prodcode) as Frequency,
count(prodcode)/ (select count(prodcode) from
bluesky.stock) as Percent
format=percent8.2

FROM bluesky.stock, bluesky.prodlabel
WHERE input(prodcode, 6.) >= prodcode_low and
input(prodcode, 6.) <= prodcode_high

GROUP BY description;

QUIT;
```

| description | Frequency | Percent |
| --- | --- | --- |
| Engineering | 4 | 13.33% |
| General Arts | 4 | 13.33% |
| General Interest | 5 | 16.67% |
| General Science | 5 | 16.67% |
| Information Technology | 6 | 20.00% |
| Medicine | 6 | 20.00% |

**提示：** 本示例中使用的 SELECT 语句包含本章后面以及第6章“创建和管理表与视图”中讨论的几个概念。

-   用于创建和填充查找表的 CREATE 和 INSERT 语句在第6章中讨论。
-   SELECT 子句包含一个子查询，用于检索总计数以计算百分比。可以添加额外的子查询来计算累积频数和百分比。关于子查询的信息在本章后面介绍。

### FROM-ON 子句连接

-   **SELECT**
-   **INTO**
-   **FROM**
-   **ON**
-   **WHERE**
-   **GROUP BY**
-   **HAVING**
-   **ORDER BY**
-   **USING:**

一般形式：

```
FROM <libref>.<table>.<alias> <INNER> <JOIN> <libref>.<table>.<alias>

ON <table>.<alias>.<column> | expression
OPERATOR <table>.<alias>.<column> | expression
[ table <JOIN KEYWORD table> <ON join condition...> ]
[ LOGICAL OPERATOR condition... ]
```

下一个示例展示了相同的连接，但这次是使用 **on** 子句创建的。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

TITLE1 'Book Titles to be Reprinted';

SELECT     stock.title "Title" format= $40.
FROM       bluesky.stock JOIN bluesky.reprint
ON         stock.stock LE reprint.cutoff
AND        stock.reprint = reprint.reprint;
```

![](img/7f8c1489153dfbbd285318e55a852e80_207_0.png)

正如等值连接可以与非等值连接结合使用一样，通过使用 **AND** 或 **OR** 运算符将每个非等值连接连接起来，可以在 **SELECT** 语句中包含多个非等值连接。

在下一个示例中，有两个非等值连接用于报告必须重印的书籍。这两个非等值连接设定了书籍必须重印的条件。*reprint* 表和 *stock* 表在重印代码列上进行连接。只有*stock*表中实际库存量或略微减少的库存量（90%）小于或等于与该重印代码关联的 cutoff 值的那些行才满足连接条件。注意，用于将实际库存量减少到该数量 90% 的表达式包含在 **ON** 子句中。该查询生成的报告包含在示例中。

**提示**：在所有类型的连接中，**ON** 或 **WHERE** 子句中的连接表达式既可以使用列，也可以使用表达式。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

TITLE1 'Book Titles to be Reprinted';
SELECT stock.title "Title" format= $40.,
stock.stock "Stock On-hand" format= 6.,
round(stock.stock*.9) "Stock on-hand less 10%" format= 6.,
reprint.cutoff "Reprint Cutoff" format= 6.

FROM bluesky.stock JOIN bluesky.reprint

ON (stock.stock LE reprint.cutoff
OR round(stock.stock*.9) le reprint.cutoff)
AND stock.reprint = reprint.reprint;
```

| Title | Stock On-hand | Stock On-hand less 10% | Reprint Cutoff |
| :--- | :--- | :--- | :--- |
| Book of Science and Nature | 1000 | 900 | 1000 |
| Materials Science | 50 | 45 | 50 |
| Democracy in America | 55 | 50 | 50 |
| Start a Business Using a Computer | 1000 | 900 | 1000 |
| Computer: Beginners Guide | 100 | 90 | 100 |
| Risks in Life - & Gain or Loss? | 1000 | 900 | 1000 |

> **提示：** 你可能会发现在 WHERE 子句中创建和阅读非等值连接要容易得多。即使只有两个表，上面示例中的 ON 子句也难以阅读。

## 自连接

也可以将表与自身连接。这种连接称为自连接（self-join）或自反连接（reflexive join）。它允许你使用从第一次遍历该表时所选信息来第二次搜索该表。自连接在操作方式上与子查询密切相关。子查询通常更易于使用，并且它们能够完成许多相同的任务。本章后面将详细介绍子查询。

**表：CONTACTS**

| Clientno | Name | Department | Company |
| --- | --- | --- | --- |
| 100 | John Stuart | Book Store | 204 |
| 101 | Randy Hycal | Law Library | 203 |
| 102 | Marissa Stone | Medical Library | 203 |
| 203 | University of Adelaide | Purchasing | 203 |
| 103 | Michael Masters | Law Library | 204 |
| 204 | University of Texas | Purchasing | 204 |

当从具有递归关系的表中选择行时，该表会被访问两次。如果使用自连接，该表会在 FROM 子句中列出两次，并且每次应用不同的别名。下面的查询旨在生成每个公司内所有客户的名称和部门以及大学的名称。但是，它将大学排除在客户之外。

```
SELECT b.name 'Client', a.name 'Contact', a.department 'Department'
FROM contacts a, contacts b
WHERE a.company = b.company
AND b.clientno = b.company
AND a.clientno <> b.company
ORDER BY b.name;
```

| Client | Contact | Department |
| --- | --- | --- |
| University of Adelaide | Marissa Stone | Medical Library |
| University of Adelaide | Randy Hycal | Law Library |
| University of Texas | John Stuart | Book Store |
| University of Texas | Michael Masters | Law Library |





**SAS/ACCESS 和 SQL 通道设施用户**：自连接和子查询通常应用于采用递归关系设计的数据库表。

## FROM-WHERE 子句自连接

![](img/7f8c1489153dfbbd285318e55a852e80_210_0.png)

|  |  |
|---|---|
| **通用形式：** |  |
| **FROM** | `<libref>table 别名 , <libref>table 别名` |
|  | `<...<libref>table 别名...> ` |
| **WHERE** | `table[别名, 列]表达式 = table[别名, 列]表达式` |
|  | `<逻辑运算符 条件...>` |

在使用自连接的查询中，FROM 子句引用了该表两次。为了区分这两个引用，需为每个引用分配不同的别名。

**提示：** 虽然别名通常是可选的，但在自连接中是强制要求的。

考虑生成一份关于所有被多个客户订购的书籍的报告。一种选择是使用 BY GROUP 处理。以下是一个 SAS 程序示例，用于确定产品代码和客户号码的组合是否唯一。

```sas
LIBNAME bluesky "C:/mydata/bluesky bookstore";

PROC SORT data=bluesky.orders;
    by prodcode clientno;

* Use by variable processing of prodcode and clientno in the
orders table;
DATA temp;
SET bluesky.orders;
BY prodcode clientno;

* Delete those records for which there is a single entry ie only
one client order;

if first.prodcode and last.prodcode
    then delete;

* If the same client ordered the book delete the record;

if first.clientno and not last.clientno
    then delete;

if last.clientno and not first.clientno
    then delete;

* Count the number of clients per prodcode;

if first.prodcode then count=0;
count+1;

* Output the last product code record to obtain the highest
  count;

if last.prodcode then output;

* Eliminate duplicate product codes;

PROC SORT nodupkey data=temp;
    by prodcode;

* Print the results;

PROC PRINT data=temp;
    var prodcode count;
RUN;
```

|  | 产品 |  |  |
|---|---|---|---|
| 观测值 | 代码 | 计数 |  |
| 1 | 200345 | 2 |  |
| 2 | 300456 | 3 |  |
| 3 | 300680 | 2 |  |
| 4 | 400100 | 3 |  |
| 5 | 400128 | 2 |  |
| 6 | 400178 | 2 |  |
| 7 | 600125 | 4 |  |

现在考虑如何使用 SQL 过程来完成此任务。在标准 SQL 查询中，表的每一行都会根据 WHERE 条件进行检查。符合条件的行将被包含在报告中。SQL 处理不支持当前行与紧随其前或后一行之间的值比较。

## 第 5 章 使用两个或多个表 201

一种可能的解决方案涉及使用 GROUP BY 子句和 HAVING 子句。在下一个示例中，GROUP BY 子句生成了与 *orders* 表中每个产品代码关联的唯一客户编号的数量统计。每个组都会被检查，仅选择由多个客户订购的书籍。SAS 会自动将汇总计数与原始数据重新合并，以确定哪些组满足 HAVING 子句中设定的条件。

```sas
PROC SQL;
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
TITLE1 'Books ordered by multiple clients';
TITLE2 'With Group by clause';
SELECT prodcode,
count(distinct clientno) as clients "Number of clients"
FROM bluesky.orders
GROUP BY prodcode
HAVING clients > 1;
```

![](img/7f8c1489153dfbbd285318e55a852e80_212_0.png)

下一个示例给出了一个包含自连接的查询，其生成的结果与上述结果相同。请注意，FROM 语句列出了 *orders* 表两次，每次使用不同的别名。这使得我们基本上能够对表中的每一行进行并排比较。由于 *orders* 表中的每个列现在出现了两次，因此在 SELECT 子句中包含的每个列都需要一个别名作为前缀。

**提示：** 反射连接或自连接允许您获取表的一个或多个副本，并将每个副本视为独立的表。每个副本必须分配唯一的别名。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore";
TITLE1 'Books ordered by multiple clients';
SELECT order1.prodcode 'Product Code',
count(distinct order1.clientno) "Clients"
FROM bluesky.orders order1,
bluesky.orders order2
WHERE order1.prodcode = order2.prodcode
AND order1.clientno NE order2.clientno
GROUP BY order1.prodcode;
```

![](img/7f8c1489153dfbbd285318e55a852e80_213_0.png)

**提示：** 自连接可以构建在等值连接、非等值连接或这些连接的组合中。查询中还可以包含其他类型的连接。

下图提供了 *orders* 表的一部分，以展示 SELECT 语句的处理过程。为了清晰起见，已包含订单日期。如果您查看这两个表格，会注意到有三个不同客户对产品代码 300456 的订单。当表格并排比较时，这些行中的每一行都满足上述 WHERE 子句中指定的条件。它们具有相同的产品代码 (prodcode) 值，但客户编号 (clientno) 不同。如果在 count 函数中添加 DISTINCT 关键字之前是 6 个客户，那么满足 WHERE 子句设定条件的所有行都会被报告。

| ord_date | prodcode | clientno |
|---|---|---|
| 09JAN03 | 100340 | 8003 |
| 07FEB03 | 300456 | 1001 |
| 07FEB03 | 300456 | 3007 |
| 10APR04 | 300456 | 6090 |
| 12JUN04 | 100340 | 8003 |

| ord_date | prodcode | clientno |
|---|---|---|
| 09JAN03 | 100340 | 8003 |
| 07FEB03 | 300456 | 1001 |
| 07FEB03 | 300456 | 3007 |
| 10APR04 | 300456 | 6090 |
| 12JUN04 | 100340 | 8003 |

## FROM-ON 子句自连接

- SELECT
- INTO
- FROM
- ON
- WHERE
- GROUP BY
- HAVING
- ORDER BY
- USING

通用形式：

```text
FROM
ON
<libref>.<table> <alias> <INNER>JOIN <libref>.<table> <alias>
table|alias.column | expression
OPERATOR table|alias.column | expression
<, table JOIN KEYWORD table ON join condition...>
<LOGICAL OPERATOR condition...>
```

ON 子句也可以用于构建自连接。以下示例提供了上述查询，在 ON 子句中同时指定了等值连接和非等值连接。这里也需要别名，因为同一表在 FROM 和 ON 子句中被引用了两次。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore";
TITLE1 'Books ordered by multiple clients - ON clause';
SELECT order1.prodcode "Product Code",
       count(distinct order1.clientno) "Clients"
FROM bluesky.orders order1 JOIN bluesky.orders order2
ON order1.prodcode=order2.prodcode
   AND order1.clientno NE order2.clientno
GROUP BY order1.prodcode;
```

|  |  | 由多个客户订购的书籍 - ON 子句 |  |
|---|---|---|---|
| 产品 | 代码 | 客户数 |  |
|  | 200345 | 2 |  |
|  | 300456 | 3 |  |
|  | 300680 | 2 |  |
|  | 400100 | 3 |  |
|  | 400128 | 2 |  |
|  | 400178 | 2 |  |
|  | 600125 | 4 |  |

提示：如果自连接是查询中唯一的连接，那么 WHERE 和 FROM-ON 子句在可读性方面大致相同。您应该选择自己最熟悉的形式。

## 外部连接

外部连接允许报告一个表中没有对应值的行。从一个表中检索所有行，并与另一个表中的匹配行一起报告。这些类型的连接要求在处理期间用不匹配另一表的行来增强一个或两个表。

提示：外部连接要求用于构建连接的每个列使用相同的数据类型。字符数据的名称、长度或数值数据类型声明的小数位数不需要匹配。请记住，INPUT 和 PUT 函数可用于转换列的数据类型。

外部连接有三种形式：右外连接、左外连接和全外连接。left 和 right 关键字指的是表名相对于 JOIN 关键字的位置。SQL 过程中的外部连接必须使用 FROM 和 ON 子句来构建。

提示：在 PROC SQL 中，不能使用 WHERE 子句构建外部连接。

SAS/ACCESS 和 SQL 通道设施用户：许多数据库关联的 SQL 产品支持在 WHERE 子句中使用外部连接条件。有关更多信息，请参阅与您 RDBMS 相关的文档。




## 左外连接和右外连接

一般形式：

```
SELECT
INTO
FROM
ON
WHERE
GROUP BY
HAVING
ORDER BY
USING;
```

- `FROM <table><alias> LEFT JOIN | RIGHT JOIN`
  - `<table> <alias>`
- `ON <table[alias.]column | expression`
  - `OPERATOR <table[alias.]column | expression`
  - `<table[alias JOIN KEYWORD table[alias ON join condition]...>`
  - `<LOGICAL OPERATOR condition...>`

如果指定了左连接或右连接，则将检索出一张表中的所有记录。无论被连接的表中是否存在该记录的匹配值，情况都是如此。如果指定了左连接，将检索出连接关键字左侧表中的所有行；如果指定了右连接，将检索出连接关键字右侧表中的所有行。

> **提示：** 左连接和右连接有什么区别？它们都会检索出在等值连接中本会被排除的行。即使第二张表中没有对应条目，仍会检索出一张表中的行。

LEFT 和 RIGHT 关键字指示相对于连接关键字而言，要检索出所有行的表所处的位置。

下一个示例展示了 Bluesky 出版公司的 *stock* 表和 *orders* 表之间的标准等值连接。该查询将报告限定为 Bluesky 出版公司，并限定为客户已下订单的一般类别图书。报告包含售出图书数量和销售总额的详细信息。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\*";
TITLE1 'Sales of General Category Books';
SELECT stock.title "Title" format $40., sum(orders.quantity) "# Sold" format 8.0,
sum(orders.totsale) "Total Sale" format Dollar10.2
FROM bluesky.stock INNER join bluesky.orders
ON stock.prodcode= orders.prodcode
WHERE stock.category='general'
GROUP BY stock.title;
```

### 一般类别图书的销售情况

| 书名 | 销量 | 销售总额 |
| :--- | :--- | :--- |
| Mountaineering Skills | 25 | $137.50 |
| The Maestro | 1062 | $12,345.90 |
| Women Writers | 103 | $885.80 |

但是，如果你希望报告包含所有一般类别的图书，包括那些尚未被订购的图书，该怎么办呢？上一个示例中的等值连接排除了 stock 表中在 orders 表中没有对应记录的所有行。等值连接的条件规定，图书必须至少在 orders 表中出现一次，否则不会被检索出来。

下面给出了 stock 表中的一般类别图书，以及 orders 表的一部分，其中显示了针对一般图书所下的订单。stock 表中高亮显示的行是在 orders 表中没有对应记录的图书条目。因此，它们没有包含在前一个示例所示的报告中。要正确检索所有图书并报告所有订单，需要使用外连接。

**表名：STOCK**

| prodcode | category | title |
| :--- | :--- | :--- |
| 600123 | general | Risks in Life - % Gain or Loss |
| 600780 | general | Women Writers |
| 600451 | general | Greece and Beyond |
| 600489 | general | Mountaineering Skills |
| 600125 | general | The Maestro |

**表名：ORDERS**

| prodcode | quantity | totsale |
| :--- | :--- | :--- |
| 600125 | 350 | 2432.50 |
| 600125 | 12 | 83.40 |
| 600780 | 103 | 885.80 |
| 600125 | 100 | 1250.00 |
| 600489 | 25 | 137.50 |
| 600125 | 600 | 8580.00 |

在下一个示例中，查询被改写为包含左外连接。生成的报告现在显示了 BlueSky 出版公司库存中所有一般类别的书名，以及相应的销售详情。stock 表可能包含与 orders 表中记录不匹配的记录。stock 表位于连接关键字的左侧；因此需要左连接。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

TITLE1 'Sales of General Category Books';

SELECT stock.title "Title" format= $40.,
        sum(orders.quantity) "# Sold" format= 8.0,
        sum(orders.totsale) "Total Sale" format= Dollar10.2
FROM bluesky.stock LEFT JOIN bluesky.orders
     ON stock.prodcode = orders.prodcode
WHERE stock.category='general'
GROUP BY stock.title;
```

![](img/7f8c1489153dfbbd285318e55a852e80_218_0.png)

> **提示：** 即使 LEFT JOIN 关键字之前的表中各行在与其连接的表中没有对应条目，也会报告这些行。如果在 FROM 子句中颠倒 *stock* 表和 *orders* 表的位置，该查询可以改写为使用右连接。

在检查表的完整性时，这些形式的连接会很有用。例如，如果 *orders* 表中误录了一本 *stock* 表中未列出的图书，等值连接将无法揭示该错误。在下一个示例中，*stock* 表与 *orders* 表之间的右连接使我们能够检查出包含 *stock* 表中不存在的产品代码的订单。注意，结果中包含一条有销售信息但缺少书名的记录。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

TITLE1 'All general and missing book category orders and stock';

SELECT   stock.title "Title" format= $40.,
         sum(orders.quantity) "# Sold" format= 8.0,
         sum(orders.totsale) "Total Sale" format= Dollar10.2

FROM     bluesky.stock RIGHT JOIN bluesky.orders
         ON stock.prodcode = orders.prodcode

WHERE    stock.category IN ('', 'general')
GROUP BY stock.title;
```

### 所有一般类别及缺失类别的图书订单与库存

| 书名 | 销量 | 销售总额 |
| :--- | :--- | :--- |
| Mountaineering Skills | 400 | $13,600.00 |
| The Maestro | 25 | $137.50 |
| Women Writers | 1062 | $12,345.90 |
|  | 103 | $885.80 |

> **注意：** 如果你在用于检查数据完整性错误的查询中添加 WHERE 子句，则必须构建你的条件，使缺失或错误的条目能够满足该条件。如果不把空类别添加到上一个示例的 IN 值中，那么在 *stock* 表中没有条目的图书——正是我们要查找的那些——将不满足条件。在检查表的完整性时，通常更容易的做法是不使用 WHERE 子句条件。

> **提示：** 为防止出现针对不存在图书的订单，可以在 *stock* 表和 *orders* 表的 prodcode 列之间建立外键关系。有关使用外键保证数据完整性的更多信息，请参阅第 6 章“创建和管理表与视图”。

## 全外连接

![](img/7f8c1489153dfbbd285318e55a852e80_220_0.png)

一般形式：

```
FROM <libref>table<alias> FULL JOIN <libref>table<alias>
ON <table/alias.column> expression
OPERATOR <table/alias.column| expression
<, table/alias JOIN KEYWORD table/alias ON join condition...>
<LOGICAL OPERATOR condition...>
```

全外连接包含两个表中各自没有匹配行的那些行。本质上，它是对每个表中所有行的完整记录，并在有可用值时给出列值。如果将修改后的 orders 表用作全连接的一部分，我们就能很容易地看出会发生什么。注意，在下一个示例中，stock 表中没有条目的图书和 orders 表中没有条目的图书都包含在此报告中。

> **提示：** 全外连接和笛卡尔积有什么区别？笛卡尔积将一张表中的每一行与另一张表中的每一行相匹配。查询返回的行数始终等于第一张表的行数乘以第二张表的行数。

全外连接根据连接条件匹配两个表中的行，并为那些没有匹配的行包含额外的条目。如果没有关于用于构建连接的列中所存储值的详细信息，就无法预测查询返回的行数。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

TITLE1 'All general and missing book category orders and stock';

SELECT stock.title "Title" format=$40.,
 sum(orders.quantity) "# Sold" format=8.0,
 sum(orders.totsale) "Total Sale" format=Dollar10.2
FROM bluesky.stock FULL JOIN bluesky.orders
 ON stock.prodcode = orders.prodcode
WHERE stock.category IN ('', 'general')
GROUP BY stock.title;
```



所有通用类别和缺失图书类别的订单与库存

| 标题 | 售出数量 | 总销售额 |
| :--- | :--- | :--- |
|  | 400 | $13,600.00 |
| 希腊及其他 | - | - |
| 登山技巧 - | 25 | $137.50 |
| 生活中的风险 - 收益或损失百分比？ | - | - |
| 大师 | 1062 | $12,345.90 |
| 女性作家 | 103 | $885.80 |

**提示：** 当指定 FULL 联接时，会报告两个表中满足 WHERE 子句中设置的所有条件的所有行，包括那些在与其联接的表中没有对应条目的行。

## SET 运算符

SET 运算符提供了另一种联接表的方法。当查询中包含复杂的选择条件时，它们也有助于合并来自多个表的结果。此外，它们比自联接和许多外联接操作更容易理解。

**提示：** SET 操作不会更改或删除任何表中的行。可以使用第 6 章“创建和管理表与视图”中讨论的 CREATE TABLE AS 语句，根据 SET 操作的结果创建新表。

通过 PROC SQL 可以使用若干 SET 运算符，包括 UNION、OUTER UNION、EXCEPT 和 INTERSECT。合并操作的性质取决于所使用的 SET 运算符。SELECT 表达式通常被称为表表达式，因为每个表达式都基于一个或多个条件提供来自表的结果或行集。

**提示：** 表联接可以包含在用于与 SET 运算符结合使用的一个或多个 SELECT 表达式中。联接会先被处理，生成的行集随后传递给 SET 操作。SET 操作接下来连接这些行集以生成结果集。

包含集合运算符的查询或 SELECT 语句具有两个或更多 SELECT 表达式，如下所示。每个 SELECT 表达式都会单独求值，生成的行集会被合并以产生结果集。只有每个 SELECT 表达式中列出的列才会成为传递给 SET 操作的行集的一部分。可以使用可选的 ORDER BY 语句对最终结果集进行排序。

### 一般形式：

```
SELECT expression
SET OPERATOR <ALL>
SELECT expression
<SET OPERATOR <ALL>
SELECT expression>…
<ORDER BY>
;
```

对于每个 SELECT 表达式的 SELECT 子句中列数不同的表之间的 SET 操作，会使用虚拟列进行处理。列数较少的表会在处理期间被修改为包含一个或多个虚拟列。每个虚拟列都填充为空值，并被赋予与 SELECT 子句中列数较多的表按位置匹配的列相同的类型。

**提示：** 尽管 PROC SQL 允许对 SELECT 子句中列数不同的表执行 SET 操作，但向表添加虚拟列会增加该操作的内存需求。如果处理时间或内存需求成为问题，请考虑创建具有所需结构的视图或表，以用于 SET 操作。

检查 SAS 日志中是否有警告消息，报告一个或多个表已被扩展：

```
WARNING: A table has been extended with null columns to
perform the UNION set operation.
```

在下一个示例中，首先基于客户编号创建当前订单表和历史订单表 *orders* 与 *order_2001_2002* 的交集。然后对生成的行集（即同时出现在当前订单表和历史订单表中的客户编号）与 *client* 表执行并集操作，以获取每个客户编号的公司名称。交集操作基于单个公共列和客户编号。然而，并集操作还涉及来自 *client* 表的一个额外列，该列不存在于交集结果集中。SAS 日志报告，为了完成并集操作，一个表已被扩展以包含一个额外列（company），该列填充为空值。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

TITLE1 'Clients for which there are orders in both order tables';

SELECT clientno
FROM bluesky.orders

INTERSECT

SELECT clientno
FROM bluesky.order_2001_2002

UNION

SELECT distinct clientno, company
FROM bluesky.client;
```

> 警告：一个表已被扩展了空列，以执行 UNION 集合操作。

**SAS/ACCESS 和 SQL Pass-Through Facility 用户：** 集合操作的 ANSI 标准要求，除非使用 OUTER UNION 运算符，否则每个表达式中 SELECT 子句包含的列的数量和数据类型必须相同。要绕过此限制，请将 SET 操作放在 SQL Pass-Through Facility 的外层 SELECT 语句中，或使用 SAS/ACCESS LIBNAME 语句。

一个 SELECT 语句可以包含通过 SET 运算符联接的两个以上 SELECT 表达式。无论通过 SET 运算符联接的 SELECT 表达式对的数量是多少，SAS 每次只处理两行，并从该操作生成新的行集。第一个集合操作生成的行集会成为下一个集合操作的输入。

> **提示：** 如果单个 SELECT 语句中包含两个以上集合运算符，则先求值 INTERSECT 操作。所有其他集合操作具有相同的优先级；它们按出现顺序处理。

在下一个示例中，使用多个 INTERSECT 操作生成一份报告，列出在 2001-2002 和 2003-2004 期间均订购过的通用类别图书的所有产品代码。首先执行针对 *stock* 和 *order_2001_2002* 表的 SELECT 表达式所产生行之间的交集操作。然后将第一个交集操作生成的行集与 *orders* 表的行进行比较，以生成报告。报告中仅包含三个表共有的行和列。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

TITLE1    'General category books ordered
            in 2001-2002 and 2003-2004';
            SELECT  *
            FROM bluesky.stock
            WHERE category = 'general'
INTERSECT corr
            SELECT  *
            FROM bluesky.order_2001_2002
INTERSECT corr
            SELECT  *
            FROM bluesky.orders;
```

| 2001-2002 和 2003-2004 期间订购的通用类别图书 |
| :--- |
| 产品 |
| 代码 |
| 600125 |
| 600489 |
| 600780 |

**提示：** 尽管上述每个 SELECT 表达式的 SELECT 子句中都出现了星号，但报告中只出现一列。CORR 关键字指示 SAS 按名称匹配每个表中的列。由于每个表中只有一个同名列（prodcode），因此它是报告中唯一的列。

默认情况下，除 OUTER UNION 外，所有 SET 运算符都会从 SET 操作的合并结果中消除重复值。必须指定 ALL 关键字才能覆盖此默认行为。当 SET 运算符应用于 SELECT 语句时，会再次遍历结果集以检查重复值。此额外处理可能会略微降低性能。因此，每当不需要消除重复值时，都应添加 ALL 关键字。

提示：除 OUTER UNION 外，所有 SET 操作都会从最终结果集中删除重复值。如果重复值不会造成问题，应添加 ALL 关键字，以防止额外处理，从而避免对性能产生不利影响。

## UNION 运算符

### 一般形式：

```
UNION <ALL><CORRESPONDING|CORR>
```

UNION 运算符报告由通过一个 SELECT 语句检索的行与通过第二个 SELECT 语句检索的行拼接而形成的唯一结果。结果集中要包含的列由第一个 SELECT 语句确定；从每个 SELECT 语句执行中检索的行都包含在结果集中。公共列会被合并，由各表提供值。默认情况下，所有重复行都会从结果集中消除。

每个 SELECT 语句的 SELECT 子句列出各表中要包含在由 SET 运算符处理的行集中的列。默认情况下，SAS 会根据它们在 SELECT 子句中的位置，将第一个表中的每一列与第二个表中的一列进行匹配。在可用的情况下，结果集的列和列名派生自第一个 SELECT 语句中的表。如果第一个 SELECT 语句中包含未命名的表达式，SAS 将尝试使用第二个表为该列命名。但是，如果第二个 SELECT 语句中的表达式未分配名称，则结果集中不会包含名称。

提示：为避免混淆，尤其是在处理两个以上表之间的 UNION 运算符时，应尽可能在第一个 SELECT 子句中包含所有格式、别名和标签。

在下一个示例中，UNION 集合运算符用于合并两个 SELECT 语句的结果，每个 SELECT 语句都包含表联接和 CASE 表达式。每个 SELECT 语句的 clientno 和 county 列都被分配了不同的标签。然而，基于应用于客户编号（clientno）的子字符串（SUBSTR 或 SUBSTRN）函数结果的 CASE 表达式仅在第二个 SELECT 语句中命名。请注意，结果集使用第一个 SELECT 语句的列标签，但未命名的 CASE 表达式除外，它采用第二个语句中的标签 Client Category。

提示：已向 CASE 表达式添加 LABEL= 关键字，以避免混淆基于每个 CASE 条件分配的字符值与应用于结果的标签或标题。通常建议包含

提示：除 OUTER UNION 外，所有 SET 操作都会从最终结果集中删除重复值。如果重复值不会造成问题，应添加 ALL 关键字，以防止额外处理，从而避免对性能产生不利影响。




在编写复杂查询时，若可能出现混淆情况，可使用可选的关键字或注释。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore";
```

```sql
TITLE1 'Client orders in US dollars or Clients located in the USA';
TITLE2 'Between January 1, 2004 and August 30, 2004';
```

```sql
SELECT orders.clientno "Client", country "Country",
CASE(SUBSTR(put(orders.clientno,4.),4,1))
when '0' then 'Discount = 7%'
when '1' then 'No discount'
else 'Discount = 5%'
end
FROM bluesky.orders, bluesky.address
WHERE orders.clientno = address.clientno
AND currency = 'USD'
AND ord_date between '01JAN2004'd and '30AUG2004'd
```

```sql
UNION
SELECT client.clientno 'Client Number', country 'Cntry',
CASE(SUBSTR(put(client.clientno,4.),4,1))
when '0' then 'Discount = 7%'
when '1' then 'No discount'
else 'Discount = 5%'
end LABEL='Client Category'
FROM bluesky.client, bluesky.address
WHERE client.clientno = address.clientno
AND country = 'USA';
```

| 客户 | 国家 | 客户类别 |
| :--- | :--- | :--- |
| 1001 | 美国 | 无折扣 |
| 2010 | 美国 | 折扣 = 7% |
| 8003 | 加拿大 | 折扣 = 5% |

**提示：** 紧跟在 UNION 运算符之前的 SELECT 表达式控制 UNION 操作输出的列。优先使用第一个 SELECT 子句中的别名和标签。只有当第一个 SELECT 子句中的表达式没有关联的别名或标签时，才会使用第二个 SELECT 子句中的别名和标签。

作为对比，在同一查询作为单个 SELECT 语句连接*地址*、*客户*和*订单*表的情况，请参见下一个示例。WHERE 子句的条件比前一个示例中显示的要复杂得多；因此，更容易出错。请注意，为了消除重复记录，在 SELECT 语句中添加了 DISTINCT 关键字。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore";
TITLE1 'Client orders in US dollars or Clients located in the USA';
TITLE2 'Between January 1, 2004 and August 30, 2004';
SELECT DISTINCT orders.clientno, country,
CASE(SUBSTR(put(orders.clientno,4.),4,1))
when '0' then 'Discount = 7%'
when '1' then 'No discount'
else 'Discount = 5%'
end LABEL='Client Category'
FROM bluesky.address, bluesky.client, bluesky.orders
WHERE address.clientno = client.clientno
AND orders.clientno = client.clientno
AND (currency = 'USD'
AND orders.ord_date
between '01JAN2004'd and '30AUG2004'd)
OR country = 'USA';
```

客户以美元下单或位于美国的客户
在2004年1月1日和2004年8月30日之间

| 客户编号 | 国家 | 客户类别 |
|:---------:|:-------:|:------:|
| 1001 | 美国 | 无折扣 |
| 2010 | 美国 | 折扣 = 7% |
| 8003 | 加拿大 | 折扣 = 5% |

集合并集和连接操作各有优缺点。在前面的示例中，每个 SELECT 语句都包含单个连接操作，因此 WHERE 子句中的条件不那么复杂。但是，CASE 表达式的重复使其变得更加繁琐。在后一个示例中，查询更简洁，但 WHERE 子句很复杂。AND 和 OR 运算符的组合可能很棘手，而且使用 DISTINCT 关键字的必要性并不明显。

**提示：** 通常，当涉及的列不需要操作时，我会使用集合并集操作。当我有复杂的条件且每个表的条件都不同时，我也会使用它们。

## ALL 关键字

ALL 关键字会改变重复行的处理方式。默认情况下，union 操作会消除结果集中的重复行。如果添加了 ALL 关键字，则用于 union 操作的所有行集中的所有行都将包含在结果集中。union 操作的其他方面保持不变。下面的示例包含了一个经过修改以包含 ALL 关键字的早期查询，以及该查询产生的结果集。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore";
TITLE1 'Client orders in US dollars or Clients located in the USA';
TITLE2 'Between January 1, 2004 and August 30, 2004';
SELECT orders.clientno 'Client', country 'Country',
CASE(SUBSTR(put(orders.clientno,4.),4,1))
when '0' then 'Discount = 7%'
when '1' then 'No discount'
else 'Discount = 5%'
end
FROM bluesky.orders, bluesky.address
WHERE orders.clientno = address.clientno
AND currency = 'USD'
AND ord_date between '01JAN2004'd and '30AUG2004'd
UNION ALL
SELECT client.clientno 'Client Number', country 'Cntry',
CASE(SUBSTR(put(client.clientno,4.),4,1))
when '0' then 'Discount = 7%'
when '1' then 'No discount'
else 'Discount = 5%'
end LABEL='Client Category'
FROM bluesky.client, bluesky.address
WHERE client.clientno = address.clientno
AND country = 'USA';
```

| 客户 | 国家 | 客户类别 |
| :--- | :--- | :--- |
| 2010 | 美国 | 折扣 = 7% |
| 2010 | 美国 | 折扣 = 7% |
| 2010 | 美国 | 折扣 = 7% |
| 2010 | 美国 | 折扣 = 7% |
| 8003 | 加拿大 | 折扣 = 5% |
| 1001 | 美国 | 无折扣 |
| 2010 | 美国 | 折扣 = 7% |

**提示：** 另一种消除上述示例中结果集内重复行的方法是向第一个 SELECT 表达式添加 DISTINCT 关键字。在某些情况下，必须在多个 SELECT 表达式中添加 DISTINCT 关键字。使用 UNION 代替 UNION ALL 是确保结果集中行唯一的更简单的方法。

## OUTER UNION 运算符

一般形式：

```sql
OUTER UNION <CORRESPONDING|CORR>
```

外部 union 以与 UNION 运算符非常相似的方式结合两个或更多表中的信息。然而，使用外部 union 时，所有满足 SELECT 表达式条件的行都会连接并包含在输出中。除非添加 CORR 关键字，否则从每个表中选择的列是分别报告的。

**提示：** ALL 关键字不适用于 OUTER UNION 操作。

为了展示这些集合运算符之间的差异，下一个示例包含了上一部分中显示的相同 SELECT 语句，但排除了 CASE 表达式。OUTER UNION 运算符取代了 UNION 运算符。报告的客户编号与通过 UNION 操作获得的相同；然而，它们的组织方式不同。报告的前两列显示了从订单表检索的数据，而接下来两列包含从*地址*表检索的数据。请注意，列的标签仍然仅取自第一个 SELECT 表达式。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore";
TITLE1 'Client orders in US dollars or Clients located in the USA';
SELECT orders.clientno "Client", country "Country"
FROM bluesky.orders, bluesky.address
WHERE orders.clientno = address.clientno
AND currency = 'USD'
AND ord_date between '01JAN2004'd and '30AUG2004'd
OUTER UNION
SELECT client.clientno "Client Number", country "Cntry"
FROM bluesky.client, bluesky.address
WHERE client.clientno = address.clientno
AND country = 'USA';
```

客户以美元下单或位于美国的客户

| 客户 | 国家 | 客户编号 | 国家 |
| :----- | :------ | :------------ | :---- |
| 2010 | 美国 | . | |
| 2010 | 美国 | . | |
| 2010 | 美国 | . | |
| 2010 | 美国 | . | |
| 8003 | 加拿大 | . | |
| . | | 1001 | 美国 |
| . | | 2010 | 美国 |

OUTER UNION 运算符的使用方式与 DATA 步骤中的 SET 选项非常相似。两个检索的行集被连接起来，形成一个公共结果集，该结果集仍然将行在一定程度上分开处理。

### CORR 关键字

如果我们将 CORR 关键字添加到 OUTER UNION 运算符中，对应的列将被合并。下一个示例显示了前一个查询的修改版本，其中对应列被叠加。每个 SELECT 表达式中的对应列都被分配了相同的别名。为了清晰起见，每个 SELECT 子句中选择的列的标签被标记为不同，以表明报告中的列标签是从第一个 SELECT 表达式派生的。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore";
TITLE1 "Client orders in US dollars or Clients located in the USA";
SELECT o.clientno as client "Client1", country as country "Country1"
FROM bluesky.orders o, bluesky.address a
WHERE o.clientno = a.clientno
AND currency = 'USD'
AND ord_date between '01JAN2004'd and '30AUG2004'd
OUTER UNION CORR
SELECT c.clientno as client "Client2", a.country as country "Country2"
FROM bluesky.client c, bluesky.address a
WHERE c.clientno = a.clientno
AND country = 'USA';
```

客户以美元下单或位于美国的客户

客户1 国家1

2010 美国
2010 美国
2010 美国
2010 美国
8003 加拿大
1001 美国
2010 美国

关于 CORR 关键字，当表连接也是参与集合操作的一个或多个 SELECT 表达式的一部分时，有几个重要的要点需要注意。

如果在两个 SELECT 子句中都为公共列别名添加表限定符，SAS 将认为这些列是不同的。如果在每个 SELECT 子句中分配不同的列别名，则这些列不会被叠加。然而，每个列的标签或标题可以不同。




在接下来的示例中，每个 SELECT 表达式中的 client 列都添加了不同的别名；但是，相应列的标签相同。orders 和 client 表都已分配别名，但 address 表没有。添加到 country 列的表限定符导致这些列被单独报告，尽管列名和别名相同。client 列被单独报告，因为每列都被分配了不同的别名。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

TITLE1 'Client orders in US dollars or Clients located in the USA';

SELECT o.clientno as client1 "Client", address.country "Country"
FROM   bluesky.orders o, bluesky.address
WHERE  o.clientno=address.clientno
       AND currency = 'USD'
       AND ord_date between '01JAN2004'd and '30AUG2004'd

OUTER UNION CORR

SELECT c.clientno as client2 "Client", address.country "Country"
FROM   bluesky.client c, bluesky.address
WHERE  c.clientno = address.clientno
       AND address.country ='USA' ;
```

|  | 客户1 | 国家 | 客户2 | 国家 |
|---|---|---|---|---|
|  | 2010 | 美国 | . | . |
|  | 2010 | 美国 | . | . |
|  | 2010 | 美国 | . | . |
|  | 2010 | 美国 | . | . |
|  | 8003 | 加拿大 | . | . |
|  | . | . | 1001 | 美国 |
|  | . | . | 2010 | 美国 |

**提示：** 如果不同表中的两列具有相同名称，只要没有添加表限定符，SAS 就会将它们视为公共列。如果为每列分配了不同的别名，它们将不再被视为公共列。

如果某列存在于 SELECT 语句的 FROM 子句中列出的两个或更多表中，则需要一级名称或表限定符。在这种情况下，你无法避免在 SELECT 子句中为列添加表限定符。

我的建议是，始终为你希望叠加的列添加匹配的别名，以避免问题。

## EXCEPT 运算符

*一般形式：*

```
EXCEPT <ALL> <CORRESPONDING|CORR>
```

上面描述的 UNION 运算符组合两个 SELECT 表达式的结果。然而，EXCEPT 运算符用于比较两个或多个 SELECT 表达式返回的行，并生成一个结果集，其中仅包含不常见的行。

如果将 CORR 关键字添加到 EXCEPT 运算符，查询将按照上一节中 UNION CORR 运算符所述进行处理。CORR 关键字指示 SAS 在确定要比较哪些列时，使用每列的名称而不是其在 SELECT 子句中的位置。

下一个示例包含上面“OUTER UNION 运算符”一节中所示 SELECT 表达式的稍作修改版本。但是，在这种情况下，两个 SELECT 表达式之间使用 EXCEPT 运算符。使用 EXCEPT 运算符将结果集限制为那些不在美国境内、但在 2004 年 1 月 1 日至 2004 年 8 月 30 日期间以美元货币下订单的客户。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

TITLE1  'Client orders in US dollars';
TITLE2  'For clients located outside of the USA';

SELECT    orders.clientno as client, country
FROM      bluesky.orders, bluesky.address
WHERE     orders.clientno=address.clientno
          AND currency = 'USD'
          AND ord_date between '01JAN2004'd and
                            '30AUG2004'd
EXCEPT
SELECT  client.clientno as client, country
FROM    bluesky.client, bluesky.address
WHERE   client.clientno = address.clientno
          AND country ='USA' ;
```

以美元计价的客户订单
位于美国境外的客户

| 客户 | 国家 |
|---|---|
| 加拿大 |  |

应用于处理此 SELECT 语句的逻辑似乎很直接，但在使用 EXCEPT 运算符时会出现许多错误。该查询已被拆分为两个独立的 SELECT 语句，以准确显示 EXCEPT 运算符比较了哪些行。在下一个示例中，第一个 SELECT 表达式作为独立 SELECT 语句运行时，返回在两个日期之间以美元货币下订单的所有客户。检索到两个客户；每个客户被报告多次，因为客户在指定期间内下了多个产品订单。为清晰起见，包含了订单日期（ord_date）和产品代码（prodcode）。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

TITLE1  'Client orders in US dollars';

SELECT    orders.clientno as client, country, ord_date, prodcode
FROM      bluesky.orders, bluesky.address
WHERE     orders.clientno=address.clientno
          AND currency = 'USD'
          AND ord_date between '01JAN2004'd and '30AUG2004'd;
```

| 客户 | 国家 | 订单日期 | 产品代码 |
|---|---|---|---|
| 2010 | 美国 | 07JUN04 | 500127 |
| 2010 | 美国 | 05MAY04 | 600125 |
| 2010 | 美国 | 12APR04 | 200145 |
| 2010 | 美国 | 12APR04 | 400128 |
| 8003 | 加拿大 | 10MAR04 | 500500 |

第二个 `SELECT` 表达式检索位于美国的所有客户。如果单独运行，它会生成本示例中显示的结果。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

TITLE1 'Clients located in the United States';

SELECT client.clientno as client, country
FROM bluesky.client, bluesky.address
WHERE client.clientno = address.clientno
and country = 'USA';
```

| 客户 | 国家 |
|---|---|
| 1001 | 美国 |
| 2010 | 美国 |

现在考虑当两个 `SELECT` 表达式由 EXCEPT 运算符连接时会发生什么。检索到的客户 2010 的行是两个行集共有的；因此，该客户不包含在最终结果集中。客户 8003 位于加拿大，并且不包含在第二个 `SELECT` 表达式的行集中；因此，它满足条件。但是，为什么客户 1001 包含在最终结果集中？第二个 `SELECT` 表达式生成的行集仅用于设置从第一个 `SELECT` 表达式检索的行必须通过的标准。第二个 `SELECT` 表达式检索的任何行都不会传递到结果集。

必须仔细考虑 SELECT 语句的呈现顺序。除第一个 SELECT 语句外，所有 SELECT 语句检索的行仅用于比较目的。如果颠倒 SELECT 语句，将得到不同的结果。

下一个示例呈现与第 223 页上相同的查询。但是，SELECT 表达式已被颠倒。客户 1001 和 2010 都位于美国，因此它们由第一个 SELECT 表达式检索。然后将这些行与包含客户 2010 和 8003 的第二个行集进行比较。只有从第一个 SELECT 表达式检索且未被第二个 SELECT 表达式检索的客户才满足 EXCEPT 标准。因此，仅报告客户 1001。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";
TITLE1 'Clients located in the United States';
TITLE2 'Who did not use USD or place order between Jan 1 - Aug 30, 2004';
SELECT client.clientno as client, country
FROM bluesky.client, bluesky.address
WHERE client.clientno = address.clientno
and country = 'USA'
EXCEPT
SELECT orders.clientno as client, country
FROM bluesky.orders, bluesky.address
WHERE orders.clientno = address.clientno
and currency = 'USD'
and ord_date between '01JAN2004'd and '30AUG2004'd ;
```

位于美国的客户
未使用美元或未于 2004 年 1 月 1 日至 8 月 30 日期间下订单的客户

| 客户 | 国家 |
|---|---|
| 1001 | 美国 |

### ALL 关键字

如果将 ALL 关键字添加到 EXCEPT 运算符，查询的处理方式会改变。第一个 SELECT 表达式生成的行集仍与第二个 SELECT 表达式生成的行集进行比较。但是，第一个行集中所有在第二个行集中具有匹配值的行并非都会被消除；相反，第一个行集和第二个行集之间匹配行的数量变得重要。两个行集中每一对匹配的行都会被消除，而第一个行集中没有匹配行的行会传递到结果集。

下一个示例呈现与第 223 页上相同的查询。但是现在，ALL 关键字已添加到 EXCEPT 运算符。如果将这些结果与早期查询的结果进行比较，你会注意到现在报告了客户 2010 和 8003。客户 8003 包含在输出中，因为它在第二个行集中没有匹配条目。另一方面，客户 2010 在两个行集中都出现；第一个行集中该客户有四行，第二个行集中有一行。只有第一个行集和第二个行集中客户 2010 的单个匹配行对会从结果集中消除。其余三行不匹配，并传递到结果集。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

TITLE1 'Client orders in US dollars';
TITLE2 'For clients located outside of the USA';

SELECT orders.clientno as client, country
FROM bluesky.orders, bluesky.address
WHERE orders.clientno=address.clientno
AND currency = 'USD'
AND ord_date between '01JAN2004'd and
'30AUG2004'd
EXCEPT all
SELECT client.clientno as client, country
FROM bluesky.client, bluesky.address
WHERE client.clientno = address.clientno
AND country = 'USA';
```



第5章 使用两个或多个表 227

以美元计价的客户订单
适用于位于美国境外的客户

| 客户 | 国家 |
|---|---|
| 2010 | 美国 |
| 2010 | 美国 |
| 2010 | 美国 |
| 8003 | 加拿大 |

**提示：** 若要包含两个或多个行集中的所有行，但要排除这些行集中共有的行，请添加 ALL 关键字。如果不使用 ALL 关键字，则只报告第一个行集中与第二个行集中的任何行都不匹配的行。

让我们更仔细地看一下处理过程。下图显示了每个 SELECT 表达式的结果。请记住，只报告第一个行集中的行；第二个行集中的行仅用于比较。第一个行集中高亮显示的行在第二个行集中有匹配项。第一个行集中客户 2010 的一行与第二个行集中的行匹配。因此，它被消除。该客户剩余的三个行在第二个行集中没有匹配记录，因此它们包含在报告中。客户 8003 在第二个行集中没有匹配项；因此，它被传递到结果集中。

**来自第一个 SELECT 表达式的行集**

| 客户 | 国家 | 订单日期 | 产品代码 |
| :--- | :--- | :--- | :--- |
| 2010 | 美国 | 12APR04 | 200145 |
| 2010 | 美国 | 12APR04 | 400128 |
| 2010 | 美国 | 05MAY04 | 600125 |
| 2010 | 美国 | 10MAR04 | 500127 |
| 8003 | 加拿大 | 10JUN04 | 500127 |

**来自第二个 SELECT 表达式的行集**

| 客户 | 国家 |
| :--- | :--- |
| 1001 | 美国 |
| 2010 | 美国 |

**提示：** 当查询中使用 EXCEPT ALL 时，一行包含在结果集或报告中的次数等于第一个行集中的行数减去第二个行集中匹配的行数。

## INTERSECT 运算符

*一般形式：*

```
INTERSECT <ALL> -<CORRESPONDING|CORR>
```

当只需要两个或多个 SELECT 表达式检索到的公共行时，使用 INTERSECT 运算符。除非包含 CORR 关键字，否则将使用 SELECT 子句中的列位置来确定两个表中的哪些列是共享的。

与其他一些集合运算符相比，使用 INTERSECT 运算符更不容易出错，因为每个 SELECT 表达式检索到的行都会对结果集产生贡献。SELECT 表达式的排列顺序不会影响结果，除非使用 ALL 关键字。

> **注意：** 如果列包含在一个 SELECT 子句中而不包含在另一个 SELECT 子句中，则结果集中不会包含任何行。交集操作要求从每个表中选择的行在列名和列值方面完全相同。

在下一个示例中，显示了前面示例中使用的 SELECT 表达式，但两个表达式之间有一个 INTERSECT 运算符。如前一个示例所示，只有客户 2010 存在于每个 SELECT 表达式产生的行集中。因此，它是报告或结果集中包含的唯一一行。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\\";

TITLE1 'Client orders in US dollars';
TITLE2 'From US-based clients';

SELECT orders.clientno as client, country
FROM bluesky.orders, bluesky.address
WHERE orders.clientno=address.clientno
AND currency = 'USD' AND ord_date
between '01JAN2004'd
AND '30AUG2004'd
INTERSECT

SELECT client.clientno as client, country
FROM bluesky.client, bluesky.address
WHERE client.clientno = address.clientno
AND country = 'USA' ;
```

以美元计价的客户订单
来自美国客户的订单

| 客户 | 国家 |
|---|---|
| 2010 | 美国 |

### ALL 关键字

默认情况下，INTERSECT 集合操作生成的结果集只包含成功满足条件的不同行。如果使用 ALL 关键字，则第一个 SELECT 表达式产生的行与第二个 SELECT 表达式生成的行集进行一对一匹配。SELECT 表达式的顺序很重要，因为第二个行集中匹配的行数决定了传递给结果集的行数。

下一个示例说明了不带 ALL 关键字的 INTERSECT 操作以及生成的报告。为了有效说明添加 ALL 关键字后发生的处理差异，为 Bluesky 地址表添加了客户 2010 的第二个地址。示例中包含了用于添加新地址的 INSERT 语句。有关 INSERT 语句的更多信息，请参见第6章“创建和管理表与视图。”

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

TITLE1 'Clients in the address and orders tables';

INSERT into bluesky.address
    values (2010, '121 East 61 Street',
            'New York', 'NY', '10022', 'USA', ' ');

    SELECT *
    FROM bluesky.address

INTERSECT CORR

    SELECT *
    FROM bluesky.orders;
```

地址表和订单表中的客户

| 客户编号 |
|:---------|
| 1001     |
| 2010     |
| 3007     |
| 4008     |
| 5005     |
| 6090     |
| 7008     |
| 8003     |

尽管 *address* 表中客户 2010 有两行，但只报告一次客户编号。将上面的结果与下一个示例中所示的相同查询但添加了 *ALL* 关键字的结果进行比较。在此报告中，客户 2010 被报告两次，*address* 表中每出现一次就报告一次。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";
TITLE1 'Clients in both the address and orders tables';
SELECT     *
FROM       bluesky.address
INTERSECT CORR ALL
SELECT     *
FROM       bluesky.orders;
```

**提示：** 想知道为什么尽管 *SELECT* 子句中使用了星号，报告仍包含 *clientno* 吗？*INTERSECT* 操作只返回每个贡献行集共有的列。

地址表和订单表中的客户

| 客户编号 |
|---|
| 1001 |
| 2010 |
| 2010 |
| 3007 |
| 4008 |
| 5005 |
| 6090 |
| 7008 |
| 8003 |

## 子查询

包含子查询的 SQL 语句在许多方面类似于包含连接的 SQL 语句。在这两种情况下，目标都是检索或以其他方式使用来自一个或多个表的信息，以控制从另一个表中检索的行。此外，使用连接和子查询的 SQL 查询的性能类似。

许多用户，尤其是刚开始使用 SQL 的用户，发现子查询比连接更难理解和构建。那么为什么要使用子查询呢？尽管连接操作提供了一种强大的工具，但子查询相比连接具有一些独特的优势。子查询可用于将表中的每一行与从另一个表或同一表中检索或计算的单个值进行比较。还可以轻松地将 SELECT 语句中的每个变量与从另一个表中检索到的一组值进行比较。此外，还可以构建复杂的嵌套子查询，其中每个语句都依赖于嵌套语句或其他语句的结果。

232  《PROC SQL 基本手册》

### 指南

- 子查询通常包含在 SELECT、UPDATE 或 INSERT 语句的 SELECT、WHERE 或 HAVING 子句中。
- 包含子查询的 SELECT 语句称为外层查询。子查询通常称为内层查询。
- 子查询必须返回单个值或单列值。只有当子查询是存在性测试的一部分时，才能使用星号。
- 所有有效的 SELECT 语句都可以用于子查询，但不允许使用 ORDER BY 或 INTO 子句。
- 子查询可以引用其他子查询。嵌套子查询从最内层子查询向外处理。
- 子查询可以包含在 WHERE 或 HAVING 子句中运算符的右侧或左侧。本章中包含的所有查询都将子查询写在运算符的右侧，以便为 SQL Pass-Through Facility 用户提供适当的示例。

**SAS/ACCESS 和 SQL Pass-Through Facility 用户：** 在 ANSI-92 标准中，子查询允许出现在运算符的左侧和右侧。采用其他标准的数据库系统只允许子查询出现在运算符的右侧。

### FROM 子句子查询

尽管子查询可以包含在 FROM 子句中，但它不会产生预期的结果。这种形式的子查询不会生成一个或多个值来与外层查询中的变量进行比较。相反，它会生成一个视图，外层查询从该视图中提取数据。

> **提示：** FROM 子句中的子查询会生成内联视图（IN-LINE VIEW），第6章“创建和管理表与视图”会更详细地介绍这一主题。本章只讨论 WHERE 和 HAVING 子句中的子查询。

下一个示例显示了一个在 FROM 子句中包含子查询的 SELECT 语句。子查询中的 SELECT 语句从名为 *members* 的字典表中检索满足 WHERE 子句条件的 Bluesky 库中的表名（memname）。子查询只返回 *orders* 表，并添加了 **Bluesky** 前缀。您可能期望外层查询现在读作 SELECT * FROM **BLUESKY.ORDERS**，并返回 *orders* 表的所有行。但是，外层 SELECT 子句不


检索表的内容，而是检索由内部查询产生的所有行。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

SELECT     *
FROM       (SELECT `bluesky`.||.||.||.||.||.||.||.
FROM         dictionary_members
WHERE        memname like "ORDERS" and memtype = "DATA"
and          libname = 'BLUESKY' );
```

![](img/7f8c1489153dfbbd285318e55a852e80_244_0.png)

**提示：** 子查询从数据字典的*成员*（members）表中选择表名。第 7 章“构建交互式应用程序”将详细介绍数据字典，附录 B“字典表说明”中包含更多信息。

## 返回单个值的子查询

```
SELECT 
INTO 
FROM 
ON 
WHERE 
GROUP BY 
HAVING 
ORDER BY 
USING;
```

*一般形式：*

- **WHERE**
  - <table/alias>.<column/expression> =
  - (SUBQUERY EXPRESSION)
  - <LOGICAL OPERATOR condition...>
- **HAVING**
  - <table/alias>.<column/expression> =
  - (SUBQUERY EXPRESSION)
  - <LOGICAL OPERATOR condition...>

**提示：** 请注意，子查询中不允许使用 ORDER BY 和 INTO 子句。在子查询中包含 ORDER BY 子句会导致出现错误消息，查询处理将停止。但是，如果在子查询中包含 INTO 子句，则会生成以下警告消息，并且处理将继续：

```
WARNING: INTO clause that is not in the outermost query 
block will be ignored.
```

最简单的子查询形式涉及将一个表中每一行的值与另一个表进行比较。使用单独的 SELECT 语句从另一个表中检索单个特定值。这提供了最大的灵活性和程序可重用性。无需将某个值硬编码到 SELECT 语句中，而是根据需要检索特定的值。

下一个示例展示了一个查询，它生成某巴黎客户所下所有发票的报告。它假设必须先检索出该巴黎客户的客户编号，然后才能生成报告。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT invoice,prodcode,ord_date
FROM   bluesky.orders

WHERE  clientno = (SELECT clientno
                   FROM   bluesky.address
                   WHERE  city= 'Paris');
```

|  | 产品 |  |  |  |
|---|---|---|---|---|
|  | 发票 | 代码 | 订单日期 |  |
|  | 040310-01 | 100345 | 10MAR04 |  |
|  | 030411-01 | 400128 | 11APR03 |  |
|  | 041223-04 | 500116 | 23JUL04 |  |
|  | 040412-03 | 600489 | 12APR04 |  |

WHERE 子句中括号内包含的子查询部分确定该巴黎客户的客户编号。当处理外部 SELECT 语句时，子查询将被替换为检索到的客户编号（clientno）值。此时，在内部，外部 SELECT 语句将如下所示。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT invoice,prodcode,ord_date
FROM   bluesky.orders
WHERE  clientno = 7008;
```

|  | 发票 | 产品代码 | 订单日期 |  |
|---|---|---|---|---|
|  | 040310-01 | 100345 | 10MAR04 |  |
|  | 030411-01 | 400128 | 11APR03 |  |
|  | 041223-04 | 500116 | 23JUL04 |  |
|  | 040412-03 | 600489 | 12APR04 |  |

**提示：** WHERE 子句条件中与 EQUAL 运算符配合使用的子查询必须返回单个值。在上面的示例中，子查询只能检索出一个巴黎客户。如果子查询返回多个值，则会将以下错误消息打印到 SAS 日志中，并且不会处理该查询：

```
ERROR: Subquery evaluated to more than one row.
```

尽管子查询 SELECT 语句返回的值可能是单个特定值，但它往往是诸如 MAX 或 AVG 之类的汇总函数的结果。请考虑如何生成一份报告，详细列出所有高于所收全部图书订单平均规模或平均金额的客户订单。可以编写一个查询，先获取公司的平均图书订单规模和销售额，再用这些结果生成客户订单报告。生成该报告所需的查询集合以及每个查询的结果如下一个示例所示。

**步骤 1：计算现有订单的平均数量和总销售额。**

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT   round(avg(quantity)) "Average Order",
         round (avg(totsale)) "Average Total Sale"
FROM     bluesky.orders;
```

| 平均订单 | 平均总销售额 |
|---|---|
| 538 | 18770 |

**步骤 2：** 将所有订单与平均值进行比较。

```
SELECT clientno "Client", invoice "Invoice",
ord_date "Order Date" format=date10.,
quantity "Quantity" format=comma5.,
totsale "Total Sale" format=dollar12.2
FROM bluesky.orders
WHERE quantity GE 538 OR totsale GE 18770;
```

| 客户订单（美元） |  |  |  |  |
|---|---|---|---|---|
| 位于美国境外的客户 |  |  |  |  |
| 客户 | 发票 | 订单日期 | 数量 | 总销售额 |
| 1001 | 030506-01 | 06MAY2003 | 500 | $32,875.00 |
| 1001 | 030506-01 | 06MAY2003 | 600 | $20,700.00 |
| 4008 | 031110-01 | 10NOV2003 | 1,400 | $76,972.00 |
| 2010 | 031020-01 | 20OCT2003 | 2,900 | $3,390.00 |
| 8003 | 030109-01 | 09JAN2003 | 800 | $14,400.00 |
| 1001 | 030906-01 | 06SEP2003 | 1,000 | $34,500.00 |
| 6090 | 030927-01 | 27SEP2003 | 500 | $27,490.00 |
| 2010 | 040412-01 | 12APR2004 | 700 | $39,375.00 |
| 2010 | 040412-01 | 12APR2004 | 1,230 | $41,820.00 |
| 2010 | 040505-01 | 05MAY2004 | 600 | $8,580.00 |
| 3007 | 041212-02 | 12JUN2004 | 5,000 | $225,000.00 |
| 3007 | 041223-01 | 23JUL2004 | 590 | $15,487.50 |
| 5005 | 041223-02 | 23JUL2004 | 1,500 | $82,500.00 |

然而，图书订单会随时间变化，因此平均订单规模和平均总销售额也会变化。将上述两项任务合并到单个语句中的查询，可以方便地针对任何时间段生成报告。下一个示例包含一个 SELECT 语句，其中含有两个子查询，它们生成与上面示例中相同的报告。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

TITLE 'Order details for above-average sales and quantity';
SELECT client "Client", invoice "Invoice",
order_date "Order Date" format=date10.,
quantity "Quantity" format=comma5.,
totsale "Total Sale" format=dollar12.2
FROM bluesky.orders
WHERE quantity GE (SELECT round(avg(quantity))
FROM bluesky.orders)

OR totsale GE (SELECT round(avg(totsale))
FROM bluesky.orders);
```

| 高于平均销售额和数量的订单详情 |  |  |  |  |
|---|---|---|---|---|
| 1001 | 030506-01 | 06MAY2003 | 500 | $32,875.00 |
| 1001 | 030506-01 | 06MAY2003 | 600 | $20,700.00 |
| 4008 | 031110-01 | 10NOV2003 | 1,400 | $76,972.00 |
| 2010 | 031020-01 | 20OCT2003 | 2,900 | $3,390.00 |
| 8003 | 030109-01 | 09JAN2003 | 800 | $14,400.00 |
| 1001 | 030906-01 | 06SEP2003 | 1,000 | $34,500.00 |
| 6090 | 030927-01 | 27SEP2003 | 500 | $27,490.00 |
| 2010 | 040412-01 | 12APR2004 | 700 | $39,375.00 |
| 2010 | 040412-01 | 12APR2004 | 1,230 | $41,820.00 |
| 2010 | 040505-01 | 05MAY2004 | 600 | $8,580.00 |
| 3007 | 041212-02 | 12JUN2004 | 5,000 | $225,000.00 |
| 3007 | 041223-01 | 23JUL2004 | 590 | $15,487.50 |
| 5005 | 041223-02 | 23JUL2004 | 1,500 | $82,500.00 |

子查询绕过了对 SELECT 语句中包含汇总函数的许多限制。如果您还记得，汇总函数不能用作 WHERE 子句条件的一部分。然而，如上例所示，WHERE 子句中的两个子查询都包含汇总函数。先处理子查询，分别得到 505 和 21560 这两个单个值，随后再将 `orders` 表的数量值与它们进行比较。

**提示：** 诸如这里的 ROUND 函数之类的汇总函数只能包含在 SELECT 语句的 HAVING 和 SELECT 子句中，无论它属于外部查询还是内部子查询。在此示例中，先对子查询求值，返回一个单个值以代入 WHERE 子句条件中。当处理 WHERE 子句时，看到的是返回的值，而不是汇总函数。

尽管可以使用联接来实现这一结果，但带子查询的 SELECT 语句提供了更简单的解决方案。下一个示例给出了一个可能的查询，它会产生与上面的子查询相同的结果。请注意，该联接是通过关联发票和产品代码两列来实现的。这是必要的，因为只有这两列的组合才能唯一标识表中的每一行。该查询还包含一个 HAVING 子句，它允许在外部查询中包含汇总函数。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";
SELECT   order1.clientno, order1.invoice,
         order1.ord_date,
         order1.quantity,order1.totsale format=dollar10.2
FROM     bluesky.orders order1,
         bluesky.orders order2
WHERE    order1.invoice = order2.invoice
and      order1.prodcode = order2.prodcode
HAVING   order1.quantity >= round(avg(order2.quantity))
OR       order1.quantity >= round(avg(order2.totsale));
```




| clientNo | invoice | ord_date | quantity | totSale |
|----------|---------|----------|----------|---------|
| 8003 | 030109-01 | 09JAN03 | 800 | $14,400.00 |
| 3007 | 041223-01 | 23JUL04 | 590 | $15,487.50 |
| 2010 | 040412-01 | 12APR04 | 700 | $39,375.00 |
| 4008 | 031110-01 | 10NOV03 | 1400 | $76,972.00 |
| 3007 | 041212-02 | 12JUN04 | 5000 | $225,000.00 |
| 2010 | 031020-01 | 20OCT03 | 2900 | $3,390.00 |
| 5005 | 041223-02 | 23JUL04 | 1500 | $82,500.00 |
| 2010 | 040412-01 | 12APR04 | 1230 | $41,820.00 |
| 1001 | 030506-01 | 06MAY03 | 600 | $20,700.00 |
| 1001 | 030906-01 | 06SEP03 | 1000 | $34,500.00 |
| 2010 | 040505-01 | 05MAY04 | 600 | $8,580.00 |

**提示：** 本示例使用了 SAS 的重新合并（remerging）功能。平均值在遍历表格的第一遍中计算得出，然后这些结果会自动与*orders*表重新合并，作为一个额外的列值。

## 返回多个值的子查询

```
SELECT INTO FROM
► WHERE
► GROUP BY
► HAVING
► ORDER BY USING
```

通用形式：

```
**WHERE** <tablealias>.columnexpression IN
(SUBQUERY EXPRESSION)
<LOGICAL OPERATOR condition...>
**HAVING** <tablealias>.expression IN (SUBQUERY EXPRESSION)
<LOGICAL OPERATOR condition...>
```

上一节中的子查询示例均只返回单个值，但子查询也可以从单个列返回多个值。下一个示例展示了一个返回多个客户编号的子查询。WHERE 子句通过使用 IN 运算符代替 EQUAL（等于）运算符，允许子查询产生多个值。

```
LIBNAME bluesky "c:\mydata\bluesky bookstore";

TITLE1 'All orders for customers in the USA';

SELECT clientno, ord_date, invoice
  FROM   bluesky.orders
  WHERE clientno IN (SELECT clientno
                      FROM bluesky.address
                      WHERE country = 'USA');
```

来自美国客户的所有订单

| clientno | ord_date | invoice    |
| :------: | :------: | :--------- |
|   2010   | 12APR04  | 040412-01  |
|   1001   | 07FEB03  | 030207-01  |
|   1001   | 06MAY03  | 030506-01  |
|   2010   | 20OCT03  | 031020-01  |
|   2010   | 12APR04  | 040412-01  |
|   1001   | 06MAY03  | 030506-01  |
|   1001   | 06MAY03  | 030506-01  |
|   1001   | 06SEP03  | 030906-01  |
|   2010   | 07JUN04  | 040607-01  |
|   2010   | 05MAY04  | 040505-01  |

提示：如果不确定子查询是否可能返回多个值，请使用 IN 运算符而不是 EQUAL 运算符。

上一个示例中的子查询首先被执行，其结果被替换到 WHERE 子句中。只有那些满足由子查询生成的 WHERE 子句条件的订单表中的行才会被选中，如下一个示例所示。

ORDERS 表：突出显示外层查询结果的示例行

| clientno | ord_date | invoice |
| :--- | :--- | :--- |
| 1001 | 07FEB03 | 030207-01 |
| 1001 | 06MAY03 | 030506-01 |
| 1001 | 06MAY03 | 030506-01 |
| 1001 | 06MAY03 | 030506-01 |
| 4008 | 10NOV03 | 031110-01 |
| 2010 | 20OCT03 | 031020-01 |
| 4008 | 15MAR03 | 030315-01 |
| 7008 | 11APR03 | 030411-01 |
| 5005 | 11APR03 | 030411-01 |

内层查询的结果

| clientno |
| :--- |
| 1001 |
| 2010 |

下一个示例给出了一个更复杂的子查询。这里在订单表和客户表之间进行连接，以便在报告中显示公司名称而不是客户编号。此 SQL 语句语法中有几个重要的方面值得回顾。请注意，外层或主查询中的并非所有列名都带有表名前缀。

正如本章前面所讨论的，如果列名出现在多个表中，则需要使用表名。为了清晰起见，SELECT 语句中的其他列也经常添加表名前缀。然而，在下一个示例中，内层查询和外层查询的 SELECT 子句中均未包含表限定符，虽然 address 表在两个查询中都被引用，但也无需使用表限定符。给出此示例是为了展示子查询的独立性。

请记住，子查询首先被处理，返回的值在外层查询处理之前被替换到外层查询中。在处理时，SAS 仅看到子查询而看不到外层查询。子查询 SELECT 子句中列出的所有列都被假定属于最近的 FROM 子句中引用的表。因此，除非包含连接操作，否则在内层查询中无需包含表限定符。当外层查询执行时，看到的是子查询的值，而不是子查询本身。

在处理查询时，如果同一个列名包含在多个表中，必须用表名来限定列。否则，SAS 日志中将写入类似以下内容的错误消息：

```
ERROR: Ambiguous reference, column clientno is in more than one table.
```

然而，在子查询内部，所有列都被假定属于最近的 FROM 子句中的表，即内层查询中的 FROM 子句。因此，对于内层查询 SELECT 子句中可能在外层查询的某个表中找到的列，无需进行限定。

提示：限定列永远不会出错。许多 SQL 程序员在处理多个表时，无论查询是否包含子查询，都会习惯性地为查询中的所有表名添加表限定符。如果你对表使用有意义但简短的别名，为每一列添加限定符所付出的额外努力微乎其微。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";
TITLE1 'All orders for customers in the USA';
SELECT client.company, orders.ord_date, orders.invoice
FROM bluesky.orders, bluesky.client
WHERE orders.clientno IN (SELECT clientno
                           FROM bluesky.address
                           WHERE country = 'USA')
AND orders.clientno = client.clientno;
```

| company | ord_date | invoice |
|---|---|---|
| University of Texas | 07FEB03 | 030207-01 |
| University of Texas | 06MAY03 | 030506-01 |
| University of Texas | 06MAY03 | 030506-01 |
| University of Texas | 06MAY03 | 030506-01 |
| University of Texas | 06SEP03 | 030906-01 |
| Chicago State University | 20OCT03 | 031020-01 |
| Chicago State University | 12APR04 | 040412-01 |
| Chicago State University | 12APR04 | 040412-01 |
| Chicago State University | 05MAY04 | 040505-01 |
| Chicago State University | 07JUN04 | 040607-01 |

单个 `SELECT` 语句可以包含多个子查询。在下一个示例中，数量和客户编号的标准都来自子查询。*orders*表中的数量与所有订单的平均数量（单个值）进行比较，以找出仅高于平均值的订单。客户再次被限制为美国的客户，通过将*orders*表中的每个客户编号与*address*表进行比对来实现。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

TITLE1  'Above-average orders for US Customers';
TITLE2  'Based on average for all customer orders';
SELECT  clientno "Client", invoice "Invoice#", ord_date "Date", quantity "Quantity", totalsale "Sale_Total"
FROM    bluesky.orders ord1
WHERE   quantity GE (SELECT round(avg(quantity))
                     FROM bluesky.orders ord2)
  AND   clientno IN (SELECT clientno
                     FROM bluesky.address
                     WHERE country = 'USA');
```

美国客户高于平均值的订单

基于所有客户订单的平均值

| Client | Invoice# | Date | Quantity | Sale Total |
|---|---|---|---|---|
| 1001 | 030506-01 | 06MAY03 | 600 | 20700 |
| 2010 | 031020-01 | 20OCT03 | 2900 | 3390 |
| 1001 | 030906-01 | 06SEP03 | 1000 | 34500 |
| 2010 | 040412-01 | 12APR04 | 700 | 39375 |
| 2010 | 040412-01 | 12APR04 | 1230 | 41820 |
| 2010 | 040505-01 | 05MAY04 | 600 | 8580 |

**提示：** 使用 `IN` 运算符编写的子查询通常比连接操作更容易编写和理解。子查询提供的另一个优势是能够将 `WHERE` 子句中的列或表达式与汇总函数的结果进行比较。除非在 `SELECT` 语句中包含子查询，否则汇总函数仅限于在 `SELECT` 和 `HAVING` 子句中使用。





## 相关子查询

- SELECT
- INTO
- ON
- WHERE
- GROUP BY
- HAVING
- ORDER BY
- USING

```
General form:
FROM <libref>.<table> <alias>
WHERE <tablealias>.<column> expression OPERATOR
(SUBQUERY EXPRESSION)
<LOGICAL OPERATOR condition...>

HAVING <tablealias>.<expression> OPERATOR
(SUBQUERY EXPRESSION)
<LOGICAL OPERATOR condition...>
```

### 子查询表达式：

```
(SELECT clause
FROM <libref>.<table> <alias>
<ON clause>

WHERE <tablealias>.<column> expression = <tablealias>.<column> expression
<LOGICAL OPERATOR condition...>

<GROUP BY clause>

<HAVING <tablealias>.<expression> = <tablealias>.<expression>
<LOGICAL OPERATOR condition...>>
```

> 注意：子查询中高亮显示的别名引用的是外层查询中的表别名，如上面的主语法描述所示。

在之前的示例中，子查询用于返回一个值或一组值，以便与 WHERE 子句条件中的某个列进行比较。在每种情况下，子查询都是 SQL 语句中一个独立的部分。然而，子查询也可以引用属于外层（主）查询的列值。这类子查询被称为相关子查询，因为每次执行子查询时，子查询返回的值都会与外层查询返回的值进行比较或关联。这些子查询不会独立于主查询而被处理。此外，它们也不是在主（外层）查询执行之前只处理一次。相反，每当外层查询中的列值发生变化时，它们就会被处理一次。

> **提示：** 相关子查询只能返回单列的值；SELECT 子句中只能包含一个列或一个汇总函数。在 WHERE 子句中用于建立外层查询所返回的行与子查询值之间关系的那个列，也会被隐式地检索出来。

下一个示例展示了一个相关子查询，它基于前一个示例中的查询。在前面的查询中，子查询计算出了 Bluesky Publishing 所有订单的单个平均订购数量和金额。随后，这个平均值被依次与 `orders` 表中每一行的订单数量进行比较。该子查询只执行了一次，并且完全独立于外层（主）查询。

而在下一个示例中，内层查询则为每个客户返回一个平均值和销售金额。`orders` 表中的每一行仍然会与平均订单数量进行比较，但现在平均值会随着每个客户而变化。为了处理这条 SQL 语句，子查询必须执行多次。对于从 `orders` 表某一行中读取到的每个客户编号，子查询都会重新计算平均值和销售金额。

> **提示：** 列关联必须在 WHERE 子句中指定。ON 子句要求 FROM 子句中包含 JOIN 关键字并连接两个表。把表添加到内层子查询的 FROM 子句中，会在子查询内部生成一个新的连接。然而，子查询的作用是把外层查询所引用的表中的列与内层查询中的表进行连接或关联。

```
LIBNAME bluesky "C:/mydata/bluesky bookstore";
TITLE1 'Order details for above-average order size or sale amount';
TITLE2 'by Customer';

SELECT clientno "Client", invoice "Invoice#", 
       ord_date "Date" format=date9., quantity "Qty" format=comma8.,
       totalsale "Sale Total" format = dollar12.2
FROM   bluesky.orders ord
WHERE  quantity GE (SELECT round(avg(quantity))
                    FROM  bluesky.orders
                    WHERE  orders.clientno = ord.clientno )

OR totalsale GE (SELECT round(avg(totalsale))
                 FROM  bluesky.orders
                 WHERE  orders.clientno = ord.clientno )
ORDER BY clientno;
```

| 客户 | 发票号 | 日期 | 数量 | 销售总额 |
|---|---|---|---|---|
| 1001 | 030506-01 | 06MAY2003 | 500 | $32,875.00 |
| 1001 | 030506-01 | 06MAY2003 | 600 | $20,700.00 |
| 1001 | 030906-01 | 06SEP2003 | 1,000 | $34,500.00 |
| 2010 | 040412-01 | 12APR2004 | 1,230 | $41,820.00 |
| 2010 | 040412-01 | 12APR2004 | 700 | $39,375.00 |
| 2010 | 031020-01 | 20OCT2003 | 2,900 | $3,390.00 |
| 3007 | 041212-02 | 12JUN2004 | 5,000 | $225,000.00 |
| 4008 | 031110-01 | 10NOV2003 | 1,400 | $76,972.00 |
| 5005 | 041223-02 | 23JUL2004 | 1,500 | $82,500.00 |
| 6090 | 030927-01 | 27SEP2003 | 500 | $27,490.00 |
| 7008 | 041223-04 | 23JUL2004 | 400 | $13,600.00 |
| 7008 | 040310-01 | 10MAR2004 | 180 | $11,700.00 |
| 8003 | 030109-01 | 09JAN2003 | 800 | $14,400.00 |
| 8003 | 030109-01 | 09JAN2003 | 275 | $4,661.25 |
| 8003 | 040310-02 | 10MAR2004 | 350 | $15,312.50 |

已为外层查询中引用的 orders 表指定了一个别名，以便把它与内层查询中的 orders 表区分开来。由于每个内层查询 FROM 子句中的别名都是可选的，因此本示例中没有包含它们。

**提示：** 当在内层查询和外层查询中引用同一个表时，必须为这些查询的公共列指定别名。

你会注意到，在前面的示例中，内层查询和外层查询的 SELECT 子句中的列都没有用表名加以限定。在处理子查询时，所有列都被假定属于最近的 FROM 子句中的表。例如，当处理检索平均销售总额（totalsale）的内层查询时，这些列被假定取自内层查询的 FROM 子句中包含的 orders 表。

正如前一节所讨论的，可以在整个查询中常规地使用限定列名。在大多数情况下，这会让查询更容易阅读。不过，我发现使用相关子查询时，如果只限定那些相关的列，SQL 语句往往更容易理解。

下一个示例以图形方式展示了内层查询和外层查询的处理步骤。外层查询的每一行都会与内层查询中对应的值进行比较。当外层查询的客户编号（clientno）发生变化时，就会计算该客户编号对应的平均值。例如，平均数量为 510、平均销售总额为 $18,620，会与 *orders* 表中客户编号值为 **1001** 的每一行进行比较。外层查询结果表中高亮显示的行将被纳入报告。当 *orders* 表中的客户编号值变为 2010 时，子查询将重新执行，以根据该客户的订单计算平均值。

**提示：** 每次执行内层子查询时，都会返回一个值，用于与外层表当前行的列值进行比较。因此，可以在相关子查询中使用 =、< 和 > 等运算符。

![](img/7f8c1489153dfbbd285318e55a852e80_258_0.png)

| clientno | ord_date | totalsale | quantity |
| :--- | :--- | :--- | :--- |
| 1001 | 07FEB03 | 2850.00 | 300 |
| **1001** | **06MAY03** | **2175.00** | **150** |
| **1001** | **06MAY03** | **32875.00** | **500** |
| **1001** | **06MAY03** | **20700.00** | **600** |
| 4008 | 10NOV03 | 76792.00 | 1400 |
| 2010 | 20OCT03 | 3390.00 | 2900 |
| 4008 | 15MAR03 | 5468.75 | 125 |
| 7008 | 11APR03 | 6800.00 | 200 |
| 5005 | 11APR03 | 8750.00 | 200 |

![](img/7f8c1489153dfbbd285318e55a852e80_258_1.png)

| clientno | 平均数量 |
| :--- | :--- |
| 1001 | 510 |

![](img/7f8c1489153dfbbd285318e55a852e80_258_2.png)

| clientno | 平均销售总额 |
| :--- | :--- |
| 1001 | 18620 |

如上例所示，相关子查询不再独立于外层查询。相反，每个内层查询都引用了一个存在于外层查询中的列。在我们的示例中，*orders* 表既是外层查询的来源表，也是每个子查询的来源表。

**提示：** 使用相关子查询时，子查询（内层查询）会执行多次，外层查询表中的每一行执行一次。为了优化相关子查询的性能，应仔细构造外层查询，确保从表中剔除所有不必要的行。此外，为内层查询表建立索引也可能带来好处。有关索引的更多信息见第 6 章“创建和管理表与视图”。

每次执行子查询时，外层表中的值和子查询的结果都会存储在索引缓存中。如果在外层表的另一行中遇到相同的值，就会从缓存中检索结果，而不再重新执行子查询。

### 嵌套子查询

上面的示例都包含这样的子查询：它们用于生成一个或多个值，并将其纳入外层查询的 WHERE 或 HAVING 子句。每个子查询还可以调用另一个子查询，为内层查询的 WHERE 或 HAVING 子句建立条件。下一个示例展示了前述情形的修改版本。在这个示例中，不是计算所有客户的平均订购数量，而是把平均值应用于某个子查询所返回的结果。检索美国客户编号的子查询，嵌套在计算该客户群平均数量的子查询内部。

```
LIBNAME bluesky 'C:\mydata\bluesky bookstore';

TITLE1    'Above-average orders for US Customers';
TITLE2    'Based on average for all US customers';
SELECT    clientno "Client", invoice "Invoice#",
         ord_date "Date", quantity "Quantity" format=comma6.,
         totalsale "Sale Total" format=dollar10.2
FROM      bluesky.orders ord
WHERE     quantity GE
          (SELECT round(avg(quantity))
           FROM bluesky.orders ord2
           WHERE ord2.clientno IN (SELECT clientno
                                   FROM bluesky.address
                                   WHERE country = 'USA'))
          AND clientno IN (SELECT clientno
                           FROM bluesky.address
                           WHERE country = 'USA');
```





### 美国客户高于平均值的订单

基于所有美国客户的平均值

| 客户 | 发票号 | 日期 | 数量 | 销售总额 |
|:-----|:-------|:-----|:-----|:---------|
| 2010 | 031020-01 | 20OCT03 | 2,900 | $3,390.00 |
| 1001 | 030906-01 | 06SEP03 | 1,000 | $34,500.00 |
| 2010 | 040412-01 | 12APR04 | 1,230 | $41,820.00 |

## 存在性测试

![](img/7f8c1489153dfbbd285318e55a852e80_260_0.png)

**通用形式：**

**WHERE** `<表|.别名>.<列|表达式 EXISTS | NOT EXISTS (子查询表达式)` <逻辑运算符 条件...>

**HAVING** `<表|.别名>.<表达式 EXISTS | NOT EXISTS (子查询表达式)` <逻辑运算符 条件...>

有一个特殊运算符 EXISTS 可用于子查询。EXISTS 运算符根据子查询是否检索到任何行，将其右侧的子查询评估为 **TRUE** 或 **FALSE**。子查询本身不向外部查询返回任何值。相反，子查询检索到一行即导致子查询评估为 TRUE，并允许外部查询进行处理。

**提示**：EXISTS 或 NOT EXISTS 测试只能评估为 TRUE 或 FALSE。结果不可能为 NULL。

下一个示例展示了一个使用 EXISTS 运算符的简单子查询。注意，EXISTS 运算符前面没有列或表达式。如果子查询返回结果，WHERE 子句将评估为 TRUE。在此示例中，如果收到单笔订单且某本书的售价低于 $50 且数量超过 300 本，则 *stock* 表中所有行的标题、ISBN 和 prodcode 都会被报告。

```
LIBNAME bluesky "C:\mdata\bluesky bookstore";
SELECT title, isbn, prodcode
FROM bluesky.stock
WHERE exists (SELECT *
FROM bluesky.orders
WHERE totalsale le 15000 and quantity > 300);
```

**提示**：如果子查询出现在 EXISTS 运算符的右侧，子查询不会返回一列值。相反，子查询检索到至少一行会导致存在性测试评估为 TRUE。因此，SELECT 语句中列名的选择是任意的，也可以包含星号代替。

当关联子查询与 EXISTS 运算符结合使用时，其运作方式类似；然而，有一个区别。stock 表中每行的产品代码 (prodcode) 都会被检查，以确定内部查询中是否存在或检索到具有对应产品代码的行。只有那些产品代码存在于子查询结果集中的行才会被报告。

下一个示例展示了一个关联子查询和 EXISTS 运算符。该查询与上一个示例中展示的查询相同，只是额外添加了一个将外部查询和内部查询关联起来的 WHERE 子句条件。这种关联或链接导致存在性测试针对 stock 表中的每个产品代码进行评估。只有那四个具有满足子查询中设定的条件的对应产品代码值的行评估为 TRUE，并包含在报告中。

```
LIBNAME bluesky "C:\mdata\bluesky bookstore";
TITLE1 'Books less than $50 that sold more than 100 copies';
SELECT title, isbn, prodcode
FROM bluesky.stock
WHERE exists (SELECT *
FROM bluesky.orders
WHERE totalsale le 5000 and quantity > 100
and orders.prodcode = stock.prodcode);
```

售价低于 $50 且销量超过 100 本的书

| 标题 | isbn | 产品<br>代码 |
|---|---|---|
| 装饰艺术 | 1-7890-1072-1 | 300678 |
| 终极哲学 | 1-7890-2878-7 | 300456 |
| 地下经济 | 1-7890-5477-x | 300680 |
| 使用计算机创办企业 | 1-7890-5634-9 | 500238 |
| 女性作家 | 1-7890-3468-x | 600780 |
| 大师 | 1-7890-3007-2 | 600125 |

存在性测试的替代方案是不存在性测试，这是通过添加 NOT 关键字来实现的。只有当子查询评估为 FALSE 时，外部查询才能检索行。

下一个示例包含与上一个示例中相同的子查询，只是添加了 NOT 关键字。该查询不从 stock 表中检索任何行，因为子查询评估为 TRUE。换一种说法，orders 表中存在 WHERE 子句条件为 TRUE 的行。行的存在意味着不存在性测试失败，因此外部查询无法检索 stock 表中的任何行。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

SELECT  title, isbn, prodcode
FROM    bluesky.stock
WHERE   not exists (SELECT *
        FROM    bluesky.orders
        WHERE   sale le 15000 and quantity > 100);
```

## SAS 日志：

> 注意：未选择任何行。

如果改用关联子查询，结果将大不相同。在下一个示例中，子查询中添加了一个 WHERE 子句，将内部查询和外部查询关联或链接起来。因此，stock 表中的每一行都会被检查，以确定子查询中是否存在具有对应产品代码的行。只有在子查询中缺少对应行时，不存在性测试才会通过。在此示例中，*stock* 表中除示例中显示的四行以外的所有行都通过不存在性测试。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

SELECT   title, isbn, prodcode
FROM     bluesky.stock
WHERE    not exists (SELECT    *
                    FROM         bluesky.orders
                    WHERE    totalsale le 15000 and quantity > 100
                    AND      stock.prodcode = orders.prodcode);
```

| 标题 | ISBN | 产品代码 |
|---|---|---|
| 美国的民主 | 1-7890-1256-2 | 300289 |
| 计算机程序设计艺术 | 1-7890-1209-0 | 500120 |
| 计算机科学导论 | 1-7890-3473-6 | 500890 |
| 计算机：初学者指南 | 1-7890-2829-9 | 500500 |
| 工程基础设施建模 | 1-7890-3245-8 | 200345 |
| 空间科学 | 1-7890-1290-2 | 200145 |
| 水资源管理 | 1-7890-5698-5 | 200678 |
| 材料科学 | 1-7890-1267-8 | 200507 |
| 生命风险 - 是得是失？ | 1-7890-4578-9 | 600123 |
| 希腊及超越 | 1-7890-2390-4 | 600451 |
| 登山技巧 | 1-7890-3278-4 | 600489 |
| 10% 的解决方案 | 1-7890-4578-9 | 400457 |
| 药物与维护 | 1-7890-3467-1 | 400345 |
| 非常规疗法 | 1-7890-7893-8 | 400102 |
| 国家医学图书馆 | 1-7890-3479-5 | 400178 |
| 科学与自然之书 | 1-7890-4567-3 | 100890 |
| 数学中的自由思考 | 1-7890-3478-7 | 100601 |
| 科学与技术 | 1-7890-1280-5 | 100406 |

**提示**：星号也可以用于与 NOT EXISTS 运算符结合的子查询的 SELECT 子句中。

下一个示例展示了一个使用 NOT EXISTS 运算符来确定在所示日期之间是否有未下过订单的客户的 SELECT 语句。内部子查询和外部子查询通过子查询 WHERE 子句中的客户号条件进行关联或链接。子查询仍然检查 orders 表中两个日期之间是否存在订单。然而，现在针对每个客户号检查不存在性。因此，每个在指定日期之间未下订单的客户都会被分配一个 FALSE 结果并通过不存在性测试。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
TITLE1 'Clients who did not order books';
TITLE2 'Between January 1, 2004 and April 30, 2004';
SELECT    client.clientno, address.email
FROM      bluesky.address, bluesky.client
WHERE     not exists (SELECT *
                      FROM   bluesky.orders
                      WHERE  ord_date between '01JAN2004'D and
                             '30APR2004'D
                      AND  orders.clientno = client.clientno)
          AND address.clientno = client.clientno;
```

未订购书籍的客户
在 2004 年 1 月 1 日至 2004 年 4 月 30 日之间

| 客户号 | 邮箱              |
|--------|-------------------|
| 1001   | eagleton@usa.com   |

**提示**：基于 EXISTS 和 NOT EXISTS 运算符构建的条件可以是包含其他条件的 WHERE 子句的一部分。

下一个图给出了使用关联子查询时 EXISTS 或 NOT EXISTS 测试处理过程的图形化表示。首先处理关联子查询并检索一组值。然后，外部查询针对每个客户号检查子查询结果集中是否存在/不存在行。




步骤 1：处理内部查询

步骤 2：检查 *client* 表中的每个 *clientno* 值，以确定内部查询结果中是否存在该 *clientno* 的记录。

### ORDERS 表

| clientno | ord_date |
| :--- | :--- |
| 8003 | 01FEB04 |
| 4008 | 01FEB04 |
| 3007 | 07MAR04 |
| 7008 | 10MAR04 |
| 8003 | 10MAR04 |
| 8003 | 10MAR04 |
| 4008 | 10MAR04 |
| 4008 | 08APR04 |
| 6090 | 10APR04 |
| 2010 | 12APR04 |
| 2010 | 12APR04 |
| 5005 | 12APR04 |
| 7008 | 12APR04 |

### 每个 *clientno* 与子查询结果（CLIENT 表）的比较

| clientno | 存在 | 不存在 |
| :--- | :--- | :--- |
| 1001 | FALSE | TRUE |
| 2010 | TRUE | FALSE |
| 3007 | TRUE | FALSE |
| 4008 | TRUE | FALSE |
| 5005 | TRUE | FALSE |
| 6090 | TRUE | FALSE |
| 7008 | TRUE | FALSE |
| 8003 | TRUE | FALSE |

**提示：** 只有在使用相关子查询时，TRUE 或 FALSE 的求值才会逐行进行。

存在性测试也可以包含在 HAVING 子句中。在这种情况下，子查询的 WHERE 子句将子查询中引用的表的一列值与 GROUP BY 值相关联。

下一个示例展示了一个相关子查询以及使用 HAVING 子句的存在性测试。外层查询使用 GROUP BY 子句为 *currency* 表中的每种货币生成汇总统计信息。子查询使用高亮显示的 WHERE 子句在内部查询和外部查询的货币值之间建立链接。生成的查询仅针对在 *orders* 表中有记录的货币报告组统计信息。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore";

TITLE1 'Currency information';
TITLE2 'for orders of $250,000 or more';
TITLE3 'April 1, 2003 to March 31, 2004';

SELECT currency "Currency", min(exchrate) "Min" format=12.2,
       max(exchrate) "Max" format=12.2,avg(exchrate) "Avg"
       format=12.2
FROM bluesky.currency cl
GROUP BY currency
HAVING exists (SELECT *
               FROM bluesky.orders
               WHERE orders.currency=c1.currency
               and ord_date between '01APR2003'd and
               '31MAR004'd
               GROUP BY currency
               HAVING sum(totsale) ge 25000);
```

### 货币信息
针对金额达到 250,000 美元或以上的订单
2003 年 4 月 1 日至 2004 年 3 月 31 日

| 货币 | 最小值 | 最大值 | 平均值 |
| :--- | :--- | :--- | :--- |
| EUR | 0.79 | 0.94 | 0.86 |
| SGD | 1.68 | 1.78 | 1.73 |
| USD | 1.00 | 1.00 | 1.00 |

如果在下一个示例中仔细查看 orders 表中按货币汇总的销售额和数量总计，上一个示例的结果就会变得清晰。存在性测试仅对美元、新加坡元和欧元货币求值为 TRUE，因为这些货币的总销售额均达到或超过 25,000 美元。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore";

TITLE1 'Order totals for each currency';

SELECT currency, sum(totsale) as total format=comma10.2
FROM bluesky.orders
WHERE ord_date between '01APR2003'd and '31MAR004'd
GROUP BY currency;
```

### 每种货币的订单总计

| 货币 | 总计 |
| :--- | :--- |
| AUD | 8,750.00 |
| CAD | 15,395.90 |
| EUR | 49,097.50 |
| SGD | 79,107.80 |
| USD | 95,285.00 |

**提示：** 子查询中可以同时包含 GROUP BY 和 HAVING 子句。相关子查询通过子查询的 WHERE 子句在内部查询和外部查询之间建立。

## 量化测试

- SELECT
- INTO
- FROM
- ON
- WHERE
- GROUP BY
- HAVING
- ORDER BY
- USING:

一般形式：

```sql
WHERE <tablealias>.<column>expression OPERATOR ANY/ALL (SUBQUERY EXPRESSION) <LOGICAL OPERATOR condition...>

HAVING <tablealias>.<expression OPERATOR ANY/ALL (SUBQUERY EXPRESSION) <LOGICAL OPERATOR condition...>
```

当 SQL 语句中包含子查询时，还可以使用另一种使用 ANY 和 ALL 运算符的特殊测试形式。这些运算符用于 WHERE 子句或 HAVING 子句中的列或表达式与子查询之间。它们与 IN 运算符类似，因为它们允许将列或表达式的值与一组列出的值进行比较。

如果将 EQUAL 运算符与 ANY 运算符一起使用，该比较类似于包含 IN 运算符和值列表的条件。但是，ANY 和 ALL 运算符都允许针对子查询返回的值进行大于和小于等比较。例如，可以测试列或表达式，以确保其值大于子查询返回的所有值。

**提示：** 量化测试与存在性测试之间的一个重要区别是，量化测试在子查询中检索一列值，而存在性测试只是求值为 TRUE 或 FALSE。因此，存在性测试子查询的 SELECT 子句中可以包含星号，但量化测试子查询的 SELECT 子句中必须指定单列。

## ANY 运算符

ANY 运算符将运算符左侧的值与子查询返回的值列表进行比较，并判断条件是否为 TRUE 或 FALSE。对于外层查询中的至少一个值，条件必须求值为 TRUE，SELECT 语句才会执行。

如果使用相关子查询，则会逐行进行比较。只有当该行中的值使条件求值为 TRUE 时，该行才能包含在报告或结果集中。

下一个示例展示了 ANY 运算符与 EQUAL 运算符一起使用。WHERE 子句将外层查询检索到的每个客户编号与子查询返回的值列表进行比较。如果客户编号在列表中，则条件求值为 TRUE，该行将包含在报告中。在此示例中，子查询返回除客户编号 1001 之外的所有客户编号。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore";

SELECT client.clientno, address.email
FROM bluesky.address, bluesky.client
WHERE client.clientno = ANY (SELECT clientno
                             FROM bluesky.orders
                             WHERE ord_date between
                                     '01JAN2004'D and
                                     '30APR2004'D)
AND address.clientno = client.clientno;
```

### clientno / 电子邮件

| clientno | 电子邮件 |
| :--- | :--- |
| 2010 | Hdavis@cat.org |
| 3007 | allace@unimedia.net |
| 4008 | clements@biz.comp |
| 5005 | ebaird@ood.people |
| 6090 | g_smith@home.com |
| 7008 | cjennings@medien.princ |
| 8003 | acaston@usa.com |

下一个示例展示了相反的操作。您可能会对结果感到惊讶，因为直觉上您可能期望只报告客户编号 1001。但是，client 表中的每一行都会被返回。NE ANY 运算符提出的问题是：子查询结果集中是否存在某个 clientno 值，使得 orders 表中的 clientno 与之不匹配。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore";
SELECT client.clientno, address.email
FROM bluesky.address, bluesky.client
WHERE client.clientno NE ANY (SELECT clientno
                              FROM bluesky.orders
                              WHERE ord_date between '01JAN2004'D
                                and '30APR2004'D)
AND address.clientno = client.clientno;
```

### clientno / 电子邮件

| clientno | 电子邮件 |
| :--- | :--- |
| 1001 | eagleton@usa.com |
| 2010 | Hdavis@cat.org |
| 3007 | allace@unimedia.net |
| 4008 | clements@biz.comp |
| 5005 | ebaird@ood.people |
| 6090 | g_smith@home.com |
| 7008 | cjennings@medien.princ |
| 8003 | acaston@usa.com |

下图以图形方式表示了上述查询中发生的情况。client 表中的每一行都会与子查询检索到的客户编号集合进行比较。如果发现不相等的值，则条件求值为 TRUE，该行会被传递到结果集中。处理会继续，将 client 表中的每个客户编号与子查询结果集中的客户编号进行比较。例如，client 表中高亮显示的客户编号 1001 求值为 TRUE，因为它与子查询结果集中的客户编号 8003 不匹配。

**步骤 1：处理内部查询**

**步骤 2：针对内部查询结果检查 *client* 表中的每个 clientno 值，以查找至少一个不相等的值。如果找到单个不相等的值，则 NE ANY 测试为 TRUE，并返回该值。**

### 来自 ORDERS 表的子查询结果集

| clientno | ord_date |
| :--- | :--- |
| 8003 | 01FEB03 |
| 4008 | 01FEB03 |
| 3007 | 07MAR03 |
| 7008 | 10MAR03 |
| 8003 | 10MAR03 |
| 8003 | 10MAR03 |
| 4008 | 10MAR03 |
| 4008 | 08APR03 |
| 6090 | 10APR03 |
| 2010 | 12APR03 |
| 2010 | 12APR03 |
| 5005 | 12APR03 |
| 7008 | 12APR03 |

### 每个 clientno 与子查询结果（CLIENT 表）的比较

| clientno | NE ANY | 不匹配的示例 clientno 值 |
| :--- | :--- | :--- |
| 1001 | TRUE | 8003 |
| 2010 | TRUE | 8003 |
| 3007 | TRUE | 8003 |
| 4008 | TRUE | 8003 |
| 5005 | TRUE | 8003 |
| 6090 | TRUE | 8003 |
| 7008 | TRUE | 8003 |
| 8003 | TRUE | 4008 |

**提示：** NE ANY 测试也可以写成 NOT *column-name* = ANY (SELECT ...)。不过，更推荐使用更标准的 *column-name* NE ANY (SELECT ...) 形式，因为它使查询更易于理解。

**注意：** NE 或 NOT 量化测试可能会降低性能，因为它们通常无法被 SQL 优化器优化。



当其他运算符（如 `<, >, GE, and LE`）与 ANY 结合时，会发生相同的值比较。例如，外部查询中该列的每个值都会与子查询结果集中每一行的值进行检查，以确定是否至少有一个值大于或小于当前外部查询值。

## ALL 运算符

如果某个条件基于 ALL 运算符构建，则测试必须对子查询结果集中的所有值求值为 TRUE。运算符左侧的值会与子查询返回的值列表进行比较，并求值为 TRUE 或 FALSE。如果每个比较都求值为 TRUE，则该行进入结果集；否则，处理继续到外部查询中的下一个值。

下一个示例展示了一个使用 ALL 定量测试的查询。在此查询中，我们要查找 *订单* 表中的最高销售总额。*订单* 表中的每个 totalsale 值都会与子查询从同一表中检索到的所有 totalsale 值进行检查。当与 *订单* 表中的每个值比较时，只有最高的销售总额求值为 TRUE。

```sas
libname bluesky "C:\mydata\bluesky bookstore";

SELECT clientno, totalsale, quantity
FROM bluesky.orders
WHERE orders.totsale >= ALL (SELECT totalsale
FROM bluesky.orders);
```

| 客户编号 | 销售总额 | 数量 |
|:---------:|:---------:|:--------:|
| 3007 | 225000 | 5000 |

> **注意：** 如果在上面的示例中使用 `> ALL` 而不是 `>= ALL`，将不会检索到任何行。要大于子查询检索到的列值整个列表，需要一个不在 *订单* 表中的值。使用 `>=` 运算符，我们从 *订单* 表中选择大于其他所有值的值。

ALL 运算符也可以与 NOT 关键字一起使用。下一个示例给出一个查询，旨在仅报告那些在 *订单* 表中没有匹配条目的客户。如果你还记得，在处理 ANY 和 ALL 定量测试期间，外部查询中的每个值都会与内部查询中的每个值进行比较，并求值为 TRUE 或 FALSE。因此，如果使用 ALL 运算符，只有客户 1001 求值为 TRUE，因为该客户在指定时间段内没有下订单。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore";

SELECT client.clientno, address.email
FROM bluesky.address, bluesky.client
WHERE client.clientno NE ALL (SELECT clientno
                              FROM bluesky.orders
                              WHERE ord_date BETWEEN '01JAN2004'D
                                   AND '30APR2004'D)
      AND address.clientno = client.clientno;
```

| 客户编号 | 电子邮件 |
|---|---|
| 1001 | eagleton@usa.com |

**提示：** 我更喜欢使用 NOT IN 运算符而不是 NE ALL 运算符。我发现问“它不在列表中吗？”比问“它不等于列表中的任何值吗？”更直观。

## 综合应用

下一个示例结合了本章涵盖的许多概念。该查询生成一份报告，概述位于美国的大学订购的图书数量高于平均水平的订单详细信息。这里同时使用了 FROM-ON 和 WHERE 子句连接。FROM-ON 子句连接用于外部查询，WHERE 子句连接用于第三个查询。

每个大学订单的订单数量使用相关子查询与该客户的平均订单数量进行比较。该子查询使用另一个子查询生成位于美国的大学客户列表。使用 INTERSECT 集合运算符，将美国客户的客户编号与公司名称包含“university”的客户编号进行比较。然后，使用 =ANY 运算符将 *订单* 表中的客户编号与最内层子查询返回的客户编号列表进行比较。

第二个子查询用于将外部查询中报告的行限制为适当的客户。该子查询包括 *客户* 表和 *地址* 表之间的内连接，以确定位于美国的大学客户。

**提示：** 子查询中包含的 INTERSECT 和 JOIN 操作可以互换使用。=ANY 和 IN 运算符也是如此。

```sas
libname bluesky "C:\mydata\bluesky bookstore";

title1 'Above-average orders by Universities in the United States';

SELECT c.company AS university "University" format=$25.,
     count(invoice) "Number of Invoices",
     count(prodcode) "Book titles ordered",
     max(quantity) "Maximum Quantity" format=comma8.,
     min(quantity) "Minimum Quantity" format=comma8.,
     max(totsale) AS maxsale "Maximum Sale Total" format=dollar10.2,
     min(totsale) "Minimum Sale Total" format=dollar10.2
FROM    bluesky.orders ord1 JOIN bluesky.client c
ON      ord1.clientno = c.clientno
WHERE   quantity GE
        (SELECT avg(round(quantity))
         FROM    bluesky.orders ord2
         WHERE   ord2.clientno =ANY (SELECT clientno
                                     FROM    bluesky.address
                                     WHERE   country = 'USA'
                                     INTERSECT
                                     SELECT clientno
                                     FROM    bluesky.client
                                     WHERE   company LIKE
                                             '%university%'
                                    )
         AND     ord2.clientno = ord1.clientno)
        AND     ord1.clientno IN (SELECT address.clientno
                                  FROM    bluesky.address, bluesky.client
                                  WHERE   country = 'USA'
                                        AND address.clientno = client.clientno
                                        AND company LIKE '%university%'
                                 )
GROUP BY university
ORDER BY maxsale;
```

### 美国大学的高于平均水平的订单

| 大学 | 发票数量 | 订购的图书书名数 | 最大数量 | 最小数量 | 最大销售总额 | 最小销售总额 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| University of Texas | 2 | 2 | 1,000 | 600 | $34,500.00 | $20,700.00 |
| Chicago State University | 2 | 2 | 2,900 | 1,230 | $41,820.00 | $3,390.00 |

# 第 6 章

# 创建和管理表与视图

- 为什么使用表和视图？ 266
- 创建表 271
  - 新表定义 272
  - 使用现有表结构 286
  - 使用现有表结构和数据 287
- 创建视图 292
  - 指南 293
  - USING 子句 297
  - 内联视图 299
- 有效使用索引 302
  - 创建索引 302
  - SQL 优化器 307
  - 维护索引 325
- 修改表和视图 331
  - ALTER 语句 332
  - INSERT 语句 348
  - UPDATE 语句 362
- DELETE 语句 368
- DROP 语句 371
- 综合应用 376

## 为什么使用表和视图？

表的格式化行和列结构非常适合广泛的报表需求。表在关系数据库系统中用于存储数据，并且可以在 SAS/ACCESS 和 SQL Pass-Through 功能中引用。在 SAS 系统中，可以构建表以容纳通过 DATA 步或 SQL 过程中的查询生成的数据。

可以在表的一个或多个列上施加约束。这些约束可用于建立 RDBMS 中表之间的关系，或检查传入数据的空值或唯一性。

正如本书前面几章所示，SQL 过程可用于通过连接和集合运算简化数据合并过程。使用各种 SELECT 语句子句，可以轻松地从一张或多张表中的数据生成摘要信息。然而，对摘要信息的需求通常会导致复杂的查询，其中包含许多计算、GROUP BY 子句、连接和子查询。视图存储查询，从而无需重新构建 SELECT 语句即可检索最新信息。

将摘要统计信息与一个或多个最新数据集中的记录合并的问题并不少见。通常，SAS 用户会尝试将统计度量与数据集中的某个值进行比较。在下一个示例中，检查值取决于订单总数，以及订单数量与库存百分比的比较。书籍的均值和总和值是必要的，因为并非所有书籍都曾被订购多次。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore";
PROC SUMMARY data=bluesky.orders nway;
class prodcode;
var quantity;
id quantity;
output out=bluesky.ord_stat n=nqtycnt mean=qtytmean sum=qtytsum;

PROC SORT data=bluesky.stock;
by prodcode;
```



## 数据步示例

```sas
DATA BLUESKY.STKORD;
MERGE bluesky.ord_stat bluesky.stock (in=in1);
by prodcode;
```

```sas
* include only orders with matching records in the stock table;
if in1;

if qtycnt > 1 then
  ord_qty=qtysum;
else
  ord_qty= quantity;

qtymean= round(qtymean);

if qtymean ge stock*.75 then
do;
  if ord_qty ge (stock*.9) then check=90;
  else
  if ord_qty ge (stock*.75) then check = 75;
  else
  if ord_qty ge (stock*.5) then check=50;
  else
    check = 0;
    output;
end;
```

```sas
PROC PRINT noobs label;
TITLE 'Product Stock Check Report';
var title prodcode stock qtycnt ord_qty qtymean check;
LABEL title = 'Title'
  prodcode = 'Prodcode'
  stock = 'Stock'
  qtycnt = '# of Orders'
  ord_qty = 'Order size'
  qtymean = 'Avg. Order'
  check = '% of Stock';
RUN;
```

### 产品库存检查报告

| 标题 | 产品代码 | 库存 | 订单数 | 订单量 | 平均订单 | 库存百分比 |
|:-----|:-----|:-----|:-----|:-----|:-----|:-----|
| 地质学：火山 | 100140 | 400 | 2 | 820 | 410 | 90 |
| 水资源管理 | 200578 | 6000 | 1 | 5000 | 5000 | 75 |
| 终极哲学 | 300456 | 100 | 3 | 405 | 135 | 90 |
| 地下经济 | 300680 | 1000 | 2 | 3050 | 1525 | 90 |
| 学校教育中的医学教育 | 400100 | 300 | 3 | 675 | 225 | 90 |
| 非常规治疗 | 400102 | 1000 | 1 | 1500 | 1500 | 90 |
| 国家医学图书馆 | 400178 | 35 | 2 | 510 | 255 | 90 |
| 药物与维护 | 400345 | 30 | 1 | 25 | 25 | 75 |
| 计算机新用户指南 | 500127 | 350 | 1 | 324 | 324 | 90 |
| 大师 | 600125 | 100 | 4 | 1062 | 266 | 90 |

可以构建一个表来保存汇总信息，这样就不必为了报告部分汇总信息而重新运行整个查询。创建后，就可以针对新表发出简化的 SELECT 语句。只有在需要新的汇总信息时，才必须重新创建汇总表。在汇总信息不常变化的环境中，这种解决方案会非常适用。

或者，可以从此类查询构建虚拟表或视图。视图在 SELECT 语句中的引用方式与表相同。每次访问视图时，它们都会使用源表中的当前信息进行更新。只存储用于构建视图的查询，当视图在 SELECT 语句中被引用时，该查询会重新运行。当信息必须保持最新，但生成日常报告又需要复杂查询时，视图通常是理想的解决方案。

> 提示：视图在 SELECT 语句中引用时生成，因此它们始终包含最新信息。

在下一个示例中，从 stock 和 orders 表创建一个名为 stats 的视图，其中包含库存详细信息以及汇总信息。方括号内的 SELECT 语句完成与上一个示例中 DATA 步相同的任务，为视图提供列和行。添加了一个嵌套的 CASE 表达式来生成 check 变量的值。每次针对视图发出 SELECT 语句时，视图都会使用当前的 stock 和 orders 表生成。

## 第 6 章 创建和管理表与视图

```sas
PROC SQL;
LIBNAME bluesky "C:\mydata\bluesky bookstore";
```

```sas
CREATE VIEW bluesky.stats AS
(SELECT  title 'Title' format=$30.,
    stock.procode 'Procode', stock 'Stock',
    round(mean(quantity)) as qtymean 'No. of Orders',
    sum(quantity) as ord_qty 'Order size',
    count(quantity) as qtycnt 'Avg. Order',
    CASE when (CALCULATED qtymean GE stock*.75) then
        CASE when (CALCULATED ord_qty GE stock*.9)
           then 90
    when (CALCULATED ord_qty GE stock*.75)
        then 75
    when (CALCULATED ord_qty GE stock*.5)
        then 50
    END
    ELSE 0
    END as check '% of Stock'
    FROM    bluesky.stock, bluesky.orders
    WHERE   stock.procode = orders.procode
    GROUP BY stock.procode, title, stock
    HAVING  qtymean >= (stock*.75)
);
```

```sas
SELECT *
FROM    bluesky.stats;
```

### 产品库存检查报告

| 标题 | 产品代码 | 库存 | 订单数 | 订单量 | 平均订单 | 库存百分比 |
| --- | --- | --- | --- | --- | --- | --- |
| 地质学：火山 | 100340 | 400 | 2 | 820 | 410 | 90 |
| 水资源管理 | 200678 | 6000 | 1 | 5000 | 5000 | 75 |
| 终极哲学 | 300456 | 100 | 3 | 405 | 135 | 90 |
| 地下经济 | 300680 | 1000 | 2 | 3050 | 1525 | 90 |
| 学校教育中的医学教育 | 400100 | 300 | 3 | 675 | 225 | 90 |
| 非常规治疗 | 400102 | 1000 | 1 | 1500 | 1500 | 90 |
| 国家医学图书馆 | 400178 | 35 | 2 | 510 | 255 | 90 |
| 药物与维护 | 400345 | 30 | 1 | 25 | 25 | 75 |
| 计算机新用户指南 | 500127 | 350 | 1 | 324 | 324 | 90 |
| 大师 | 600125 | 100 | 4 | 1062 | 266 | 90 |

**提示：** 在上面的示例中添加了 CALCULATED 关键字，以便将每个汇总函数的别名包含在 CASE 表达式中。CALCULATED 关键字消除了在 SELECT 语句中多次使用同一表达式时需要重复该表达式的需求。当遇到 CALCULATED 关键字和别名时，处理过程中会自动替换为 SELECT 子句中与该别名关联的表达式。

视图在需要为不同用户组创建表的子集时也很有用。使用视图，可以控制用户可访问的列和行，同时仍可从表中获取当前信息。

针对视图发出的 UPDATE 和 DELETE 语句仅作用于底层表中包含在视图中的行。UPDATE 和 DELETE 语句影响的行也仅限于视图中表示的行。INSERT 语句仅向视图的一部分列添加新数据。

**提示：** 使用视图时，用户仍然是在操作底层表；可以通过视图向表中添加数据并修改现有值。

**注意：** 针对视图发出的 DELETE 语句将删除底层表中的行，即使视图中仅包含表的部分选定列。

在下一个示例中，为 Bluesky 书店中负责打印艺术类图书的人员创建一个视图。该视图仅包含艺术类图书，不包含与订单相关的任何销售信息。当需要报告时，针对视图发出简单的 SELECT 语句，并显示最新信息。请注意，报告中的列标签是 CREATE VIEW 语句中指定的标签。

**提示：** 创建视图时与列关联的标签、别名和格式会被存储。如果您需要为不同用户组使用不同的格式或标签，请考虑为每个组创建包含其偏好的视图。

```sql
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

CREATE VIEW bluesky.arts AS
  (SELECT    title 'Title' format=$25.,
             stock.prodcode 'Prodcode', stock 'Stock',
             quantity 'Order Qty', ord_date 'Order Date'
     FROM      bluesky.stock, bluesky.orders
     WHERE     stock.prodcode = orders.prodcode
       and category = 'arts');

SELECT *
FROM   bluesky.arts
ORDER  BY title;
```

| 标题 | 产品代码 | 库存 | 订单量 | 订单日期 |
|---|---|---|---|---|
| 装饰艺术 | 300678 | 1500 | 275 | 03年1月9日 |
| 《美国的民主》 | 300289 | 55 | 30 | 04年6月12日 |
| 终极哲学 | 300456 | 100 | 55 | 04年4月10日 |
| 终极哲学 | 300456 | 100 | 300 | 03年2月7日 |
| 终极哲学 | 300456 | 100 | 50 | 03年2月7日 |
| 地下经济 | 300680 | 1000 | 2900 | 03年10月20日 |
| 地下经济 | 300680 | 1000 | 150 | 03年5月6日 |

**提示：** 视图的作用很像表上的遮罩，因为它控制可通过 SELECT 语句访问的列和行。

当您希望对用户隐藏表中的行和/或列或自动执行计算时，视图会非常有用。例如，您可能希望为用户创建一个视图，将电子邮件地址和电话号码限制为仅非管理人员可见（受限行），并保护工资不被查看（隐藏列）。该视图还可以根据存储的出生日期信息自动计算员工年龄。

## 创建表

创建表时，有三种选项可用。首先，可以完整地定义表，并指明列名和数据类型。其次，新表可以基于现有表具有结构。第三，新表的结构可以基于


可以使用现有的表以及该表中的数据行来填充新表。如果指定了 libref，则新创建的表将是永久性的。

**SAS/ACCESS 和 SQL 直通设施用户：** 使用 PROC SQL 在数据库中创建表时遇到困难？在数据库中成功创建表需要拥有创建对象的权限。修改您的 CREATE 语句，使新创建的表位于原生 SAS 库中，而不是数据库中。如果修改后的语句成功执行，则缺乏适当的权限就是您无法在数据库中创建表的原因。请联系您的数据库管理员，为您的用户账户添加必要的权限。

无论 CREATE 语句采用何种形式，在表创建之后都可以使用 INSERT 语句来添加数据行。也可以对表应用 ALTER 语句来更改其结构。

## 新表定义

*通用形式：*

```
CREATE TABLE table-name
( column-name data type <column modifier>
<,column-name data type <column modifier>...>
);
```

*数据类型：*

```
CHARACTER| CHAR| VARCHAR <width>
INTEGER| INT| SMALLINT
DECIMAL| DEC| NUMERIC| FLOAT <width <,ndec>>
REAL| DOUBLE PRECISION
DATE
```

*列修饰符：*

```
INFORMAT=informat w.d
FORMAT=format w.d
LABEL='label'
LENGTH=length
```

CREATE 语句可用于创建指定每个列名和数据类型的表。可以应用可选的列修饰符来指定列的默认标签或格式。新创建的表不包含任何数据行。将在本章后面详细介绍的 INSERT 语句用于向表中添加行。

也可以通过 DATA 步或 PROC APPEND 添加新行。PROC APPEND 可以引用 SAS 数据集或 SQL 表或视图作为新行的源或目标。在以下示例中，表 *orders* 中的行被添加到名为 *neworders* 的表中：

```
PROC APPEND base=bluesky.neworders data=bluesky.orders;
run;
```

**SAS/ACCESS 和 SQL 直通设施用户：** PROC APPEND 也可用于向位于数据库中的表添加数据。

列名必须是 SAS 系统允许的列名。列名长度最多为 32 个字符，且必须遵循 SAS 变量命名约定。

仅仅因为某事被允许并不意味着它是个好主意。避免在表中将 ANSI 保留字用作列名。它们会引起混淆，并使您的查询难以调试。根据 ANSI-92 标准的保留字包含在第二章“使用 PROC SQL”中。

**SAS/ACCESS 和 SQL 直通设施用户：** 由保留字（如 max 或 mean）组成的列名和表名可能不被允许用于位于 RDBMS 中的表。这取决于 RDBMS 遵循 ANSI-92 标准的程度。

### 数据类型

SAS 系统支持的所有数据类型都可以用于 CREATE TABLE 语句。然而，在指定数据类型时，有几个重要的点需要记住。

如果指定字符数据类型，除非定义中包含宽度，否则宽度默认为八。存储在定义为 CHARACTER 的列中的数据值会用空格填充至定义的宽度。

所有数值数据类型，如 INTEGER、DECIMAL、REAL、DATE 和 FLOAT，都被视为 SAS 数据类型 NUMERIC。即使列定义中包含了宽度和小数位数，数值列总是以允许的最大精度创建。但是，可以在 DATA 步中提交 LENGTH 语句来减少分配给它的存储空间。

**提示：** 在 SAS 系统中，日期是带有 DATE informat 或 format 的数值数据类型。大多数数据库系统中存在一种称为 DATE 的独立数据类型。一些数据库中还可以找到其他 DATE 数据类型，如 TIME 和 TIMESTAMP。关于 SAS 数据类型的详细信息请参阅 *SAS Language Reference: Concepts*。

**SAS/ACCESS 和 SQL 直通设施用户：** 数据类型定义因数据库系统而异。在定义大多数与数据库相关的商业 SQL 产品列时常用的宽度和小数位数（*ndec*）参数在 SAS 中被忽略。此外，列属性和允许列名的长度可能不同。

附录 C“数据库用户信息”包含 ANSI 标准 SQL-92 命名指南和数据类型。每个 DBMS 内还有其他数据类型可用，用户应查阅适合其特定数据库的参考资料。

下一个示例展示了用于生成蓝天空出版公司（Bluesky Publishing Company）中 *orders* 表的 CREATE TABLE 语句。

```
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

CREATE TABLE BLUESKY.ORDERS (BUFSIZE=8192) (
    prodCode   char(6),
    ord_date   date,
    quantity   num,
    totsale    num,
    currency   char(3),
    delCode    char(3),
    clientNo   num,
    invoice    char(10) );
```

**提示：** 在创建表时，可以设置指定表永久缓冲区页面大小的 BUFSIZE 值。它作为括号添加在表名之后，如本例所示。

### 列修饰符：标签、输入格式和输出格式

无论数据类型如何，都可以将列标签、输入格式和输出格式应用于所有列。关于标签的更多信息在第三章“理解 SELECT 语句”中提供。输入格式和输出格式在 *SAS Language Reference: Dictionary* 中详细描述。

**提示：** 在创建表时，可以将超过 32 个字符的标签与列关联。如果您希望将 ANSI 保留字与您的列关联，最好将其用作标签而不是列名。

在迄今呈现的各章节中，列的标签和格式已在用于生成报告的 SELECT 子句中指定。下一个示例包含一个简单的 SELECT 语句，报告客户 1001 的订单详细信息。SELECT 子句中包括的列标签和格式应用于报告，如示例所示。

```
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

TITLE1 'Order information for client 1001';

SELECT PRODCODE 'Product Code',
       ord_date 'Order Date' format=DATE10.,
       quantity 'Quantity',
       totsale 'Total Sale' format=dollar10.2,
       currency 'Currency',
       delCode 'Delivery Code',
       clientNo 'Client Number',
       invoice 'Invoice'
   FROM bluesky.orders
   WHERE clientno = 1001;
```

客户 1001 的订单信息

| 产品代码 | 订单日期 | 数量 | 销售总额 | 货币 | 交付代码 | 客户编号 | 发票 |
|---|---|---|---|---|---|---|---|
| 300456 | 07FEB2003 | 300 | $2,850.00 | USD | UPS | 1001 | 030207-01 |
| 300680 | 06MAY2003 | 150 | $2,175.00 | USD | EXE | 1001 | 030506-01 |
| 400178 | 06MAY2003 | 500 | $32,875.00 | USD | UPS | 1001 | 030506-01 |
| 500120 | 06MAY2003 | 600 | $20,700.00 | USD | UPS | 1001 | 030506-01 |
| 500120 | 06SEP2003 | 1000 | $34,500.00 | USD | UPS | 1001 | 030906-01 |

然而，在创建表时，可以为一组标签和格式分配给表中的所有列。这消除了需要在查询的 SELECT 子句中指定格式和标签的需要。

**SAS/ACCESS 和 SQL 直通设施用户：** 不能为存储在数据库中的表指定列修饰符。但是，可以将它们添加到基于存储在数据库中的表构建的 CREATE VIEW 语句中。

在下一个示例中，前文“数据类型”部分示例中显示的订单表的 CREATE TABLE 语句已修改为包含格式和标签列赋值。一个简单的 SELECT 语句生成了此处显示的报告。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

CREATE TABLE bluesky.new_order (
    prodCode char(6) label = 'Product Code',
    ord_date date label = 'Order Date' format=DATE10.,
    quantity num label = 'Quantity',
    totsale num label = 'Total Sale' format=dollar10.2,
    currency char(3) label = 'Currency',
    delCode char(3) label = 'Delivery Code',
    clientNo num label = 'Client Number',
    invoice char(10) label = 'Invoice'
);

INSERT into bluesky.new_order
    SELECT * from bluesky.orders;

TITLE 'Order Information for Client 8003';
SELECT *
FROM bluesky.new_order
WHERE clientno=8003;
```

客户 8003 的订单信息

| 产品代码 | 订单日期 | 数量 | 销售总额 | 货币 | 交付代码 | 客户编号 | 发票 |
|---|---|---|---|---|---|---|---|
| 300678 | 09JAN2003 | 275 | $4,661.25 | CAD | GRN | 8003 | 030109-01 |
| 100340 | 09JAN2003 | 800 | $14,400.00 | CAD | UPS | 8003 | 030109-01 |
| 600125 | 01FEB2004 | 12 | $83.40 | CAD | GRN | 8003 | 040101-01 |
| 400100 | 10MAR2004 | 350 | $15,312.50 | CAD | EXA | 8003 | 040310-02 |
| 500500 | 10MAR2004 | 70 | $1,645.00 | USD | EXA | 8003 | 040310-02 |
| 100340 | 12JUN2004 | 20 | $360.00 | CAD | GRN | 8003 | 041212-01 |





**提示：** 本示例包含一条用于填充新表以生成报告的 INSERT 语句，该报告展示了新的标签和格式。本章后文将对 INSERT 语句进行更多介绍。

如前例所示，使用列修饰符有几个优点。生成报告所需的 SELECT 语句已大大简化，因为标注和格式的负担已从用户身上移除。此外，从表中生成的每个报告都会应用一致的标签和格式。

**提示：** 列修饰符可以在表创建后，通过本章后文介绍的 ALTER TABLE 语句分配给列。

可以通过在 SELECT 子句中分配新属性来覆盖列修饰符。

## 约束

CREATE TABLE 语句允许两种形式的约束指定：内联约束和行外约束。内联约束是指定在同一行上的列名和列修饰符中的约束。行外约束是在所有列设置完毕后指定的约束。

### 内联约束指定

通用形式：

```
CREATE TABLE table-name
( column-name data type <column modifier> <column-constraint>
<, ...>
);
```

列约束：

```
PRIMARY KEY <message-options>
```

```
FOREIGN KEY references <table-name>
<ON UPDATE referential-action
ON DELETE referential-action
message-options>
```

```
CHECK (WHERE clause criteria) <message-options>
```

```
NOT NULL <message-options>
```

```
UNIQUE <message-options>
```

消息：
MESSAGE= 消息字符串
MSGTYPE= NEWLINE | USER

引用操作：
CASCADE | RESTRICT | SET NULL

列修饰符包括本章前文详细讨论的表中与列关联的数据类型、informat 和默认标签。列修饰符和约束都可以添加到 CREATE TABLE 语句中指定的每个列。

在下一个示例中，使用与 Bluesky 出版公司的 *reprt* 和 *stock* 表相同的结构，创建了两个名为 *newreprt* 和 *newstock* 的新表。在创建时向每个表添加了几个约束。*newreprt* 表在 reprt 列中有一个主键，防止在该列中输入重复值。*newstock* 表在 ISBN 列中有一个主键，并在 stock 和出版年份（yrpubl）列中各有一个检查约束。此外，它还有一个外键约束，将 reprt 列的值与 *newreprt* 表的 reprt 列关联。

**提示：** 约束也在第 2 章“使用 PROC SQL”中讨论。

```sql
CREATE table newreprt
    (reprt char(1) primary key,
     cutoff      num
    );

CREATE table newstock
    (isbn            char(13) primary key,
     title           char(50),
     auth_fst        char(10),
     auth_lst        char(15),
     category        char(20),
     reprt           char(1) references work.newreprt
                     on update cascade on delete set null
                     message="Violates Foreign Key - check
                     referent value. ", msgtype=user,
     stock           num check ((yrpubl > 1990 and stock >=25)
                     or (yrpubl <= 1990 and stock
                     >=10)),
     yrpubl          num check(yrpubl > 1900),
     procode         char(6) unique,
     price           num not null
    );
```

可以使用 MESSAGE= 选项将最多 250 个字符的可选消息与约束关联。MSGTYPE=NEWLINE 的默认设置导致指定的消息以及与该约束相关的默认错误消息都在约束被违反时报告到 SAS 日志中。如果指定了 MSGTYPE=USER，则错误消息的 SAS 部分被抑制，当约束被违反时，只有指定的消息打印在 SAS 日志中。

**提示：** 可以为每个约束设置消息。当约束被违反时，这些消息会报告到 SAS 日志中。如果您内联创建约束，添加消息是个好主意，因为会自动为每个约束分配无意义的默认约束名称。

在本章后文的“消息”部分，您将找到针对每个新创建的表发出的 DESCRIBE 语句的输出。请注意，SAS 日志中的 CREATE 语句不引用约束；相反，现在包含了一个详述表约束的单独部分。约束报告的详细信息将在下文讨论。

为这些表自动创建了几个索引。为主键列以及具有 UNIQUE 约束的列创建了一个唯一索引。还自动为外键列创建了一个非唯一索引。外键列可能包含重复值；然而，外键约束引用的表列必须包含唯一值。在此示例中，已对 *reprt* 表的 *reprt* 列（引用表或父表）应用了主键约束，以强制唯一性。

### 约束名称和类型

每个约束都被分配了一个以下划线开头并表示约束类型的一组字母的名称。例如，*reprt* 表中的主键约束被分配的名称为 `_PK0001_`。约束名称中的数字部分会根据每个相同类型的完整性约束递增 1。例如，*stock* 表中的检查约束被分配的名称为 `_CK0001_` 和 `_CK0002_`。

行外约束指定允许在创建时为约束分配描述性名称。如果一个表中有两个或更多相同的约束，使用行外约束是个好主意。至少，应该为每个约束关联一个唯一消息，以便在发生违规时区分它们。行外约束将在下一节讨论。

**SAS/ACCESS 和 SQL 直通功能用户：** 在 DB2 中创建唯一约束时，DISTINCT 关键字替代 UNIQUE。

### 变量和 WHERE 子句

指出了放置约束的列或变量。然而，请注意，检查约束不引用列；而是包含了一个 WHERE 子句，该子句指示了即将发生的更改或传入数据所依据的标准。此示例中使用的检查约束展示了这种形式约束标准的复杂性。

**提示：** 所有有效的 WHERE 子句标准都可以添加到 CHECK 约束中。

### 引用和引用操作

对于外键约束，使用两级名称指示引用表或父表。包括一个 ON UPDATE 操作和一个 ON DELETE 操作。*reprt* 表是引用表或父表，*stock* 表是子表。每个表中的 reprt 列通过外键约束链接。

![](img/7f8c1489153dfbbd285318e55a852e80_291_0.png)

当引用表列中的值被更新或删除时，有几个与链接列中的操作相关的选项。这些引用操作维护了链接列中数据的完整性。

- RESTRICT：如果引用表或父表列中的值出现在子表的一行或多行的链接列中，则不能删除或更改该值。
- SET NULL：如果引用表或父表中的值被删除或修改，子表中链接列中的匹配值将更改为 NULL。
- CASCADE：对引用表或父表中值的更改将应用于子表中链接列的每个匹配值。此选项仅适用于 SAS Version 8 及更高版本中的 UPDATE 语句。

上述外键约束中讨论的 CASCADE 选项用于在引用表或父表中的键值使用 UPDATE 语句修改时，调整子表。如果引用表中的键值被删除，并且 SET NULL 选项生效，则子表中所有匹配的条目都设为 null。这样，两个表始终同步。




在本例中，如果删除 *reprint* 表中的某个 reprint 值，则 *stock* 表中对应的 reprint 值将被设置为 NULL。对 *reprint* 表中 reprint 值的更改将导致 *stock* 表中所有对应 reprint 值发生相同的更改。

## 消息

已为外键约束指定了一条消息。如果用户尝试修改现有数据或插入违反外键约束的新数据，此消息将输出到 SAS 日志。MSGTYPE=USER 选项会抑制默认的 SAS 错误消息；只有指定的消息才会报告到 SAS 日志。

## SAS 日志

```text
1065  describe table newreprint;
NOTE: SQL table WORK.NEWREPRINT was created like:

create table WORK.NEWREPRINT( bufsize=4096 )
  (
    reprint char(1),
    cutoff num
  );
create unique index reprint on WORK.NEWREPRINT(reprint);
```

**按字母顺序排列的完整性约束列表**

| # | 完整性约束 | 类型 | 变量 | 引用 | 删除时 | 更新时 |
|---|---|---|---|---|---|---|
| 1 | PK0001 | 主键 | reprint | | | |
| 2 | PK0001 | 引用 | reprint | WORK.NEWSTOCK | 置空 | 级联 |

```sql
1066  describe table newstock;
NOTE: SQL table WORK.NEWSTOCK was created like:

create table WORK.NEWSTOCK( bufsize=12288 )
(
  isbn char(13),
  title char(50),
  auth_fst char(10),
  auth_lst char(15),
  category char(20),
  reprint char(1),
  stock num,
  yrpubl num,
  prodcode char(6),
  price num
);
create unique index prodcode on WORK.NEWSTOCK(prodcode);
create index reprint on WORK.NEWSTOCK(reprint);
create unique index isbn on WORK.NEWSTOCK(isbn);
```

**按字母顺序排列的完整性约束列表**

| # | 完整性约束 | 类型 | 变量 | WHERE 子句 | 引用 | 删除时 | 更新时 | 用户消息 | 消息类型 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CK0001 | 检查 | | ((yrpubl>1990) and (stock>=25)) or ((yrpubl<=1990) and (stock>=10)) | | | | | |
| 2 | CK0002 | 检查 | yrpubl | yrpubl>1900 | | | | | |
| 3 | FK0001 | 外键 | reprint | | WORK.NEWREPRINT | 置空 | 级联 | 违反外键用户 -check reprint 值。 | |
| 4 | NM0001 | 非空 | price | | | | | | |
| 5 | PK0001 | 主键 | isbn | | | | | | |
| 6 | UN0001 | 唯一 | prodcode | | | | | | |

## 行外约束规范

一般形式：

```sql
CREATE TABLE    table-name
( column-name    data type <column modifier>
<,...>

CONSTRAINT    constraint-name constraint
);
```

约束：

```text
PRIMARY KEY <message-options>

FOREIGN KEY references <table-name>
    <ON UPDATE referential-action
    ON DELETE referential-action
    message-options>
CHECK (WHERE clause criteria) <message-options>

NOT NULL <message-options>

UNIQUE <message-options>
```

消息：

```text
MESSAGE= message string
MSGTYPE= NEWLINE | USER
```

引用动作：

```text
CASCADE | RESTRICT | SET NULL
```

指定行外约束有几个优点，也就是说，在 CREATE TABLE 语句末尾指定约束，而不是与列定义在同一行指定。首先，可以为约束指定最多 32 个字符的名称。当 SAS 日志报告约束违规错误时，这可以更容易地识别有问题的数据值，尤其是当同一约束类型应用于单个表中的多个列时。例如，在单个表中存在多个 NOT NULL 或 CHECK 约束并不罕见。

行外约束还允许在多个列上创建约束，例如复合主键所需的那样。

**提示：** 有意义的约束名称使约束报告和错误更易于解释。将与该约束关联的列名的一部分与诸如 PK 或 CK 的标识符结合使用是个好主意。对于复合键，通常使用一个名称，该名称按列在键中出现的顺序包含每个列的一部分。列的顺序会影响查询优化。本章后面将介绍有关索引和 SQL 优化器的信息。

下一个示例展示了创建一个 orders 表，其中几个约束以行外方式创建。示例中包含由 DESCRIBE 语句生成的 SAS 日志报告。

```sql
CREATE table ORDERS
(
    PRODCODE char(6),
    ORD_DATE num format=DATE. informat=DATE.,
    QUANTITY num,
    TOTSALE num,
    CURRENCY char(3),
    DELCODE char(3),
    CLIENTNO num,
    INVOICE char(10),

    CONSTRAINT pk_prod_invoice PRIMARY KEY(prodcode,invoice),
    CONSTRAINT date_chk CHECK(ord_date > '01JAN2004'D),
    CONSTRAINT qty_null NOT NULL(quantity),
    CONSTRAINT totsale_null NOT NULL(totsale),
    CONSTRAINT clientno_null NOT NULL(clientno)
);
DESCRIBE table orders;
```

## SAS 日志

```text
NOTE: SQL table WORK.ORDERS was created like:
CREATE table WORK.ORDERS( bufsz=8192 )
(
 PROD CODE char(6),
 ORD_DATE num format=DATE. informat=DATE.,
 QUANTITY num,
 TOT SALE num,
 CURRENCY char(3),
 DELCODE char(3),
 CLIEN I NO num,
 INVOICE char(10)
);
create unique index pk_prod_invoice on WORK.ORDERS(PRODCODE, INVOICE);
```

**按字母顺序排列的完整性约束列表**

| # | 完整性约束 | 类型 | 变量 | WHERE 子句 |
|---|---|---|---|---|
| 1 | clientno_null | 非空 | CLIENTNO | |
| 2 | date_chk | 检查 | | ORD_DATE>'01JAN2004'D |
| 3 | pk_prod_invoice | 主键 | PRODCODE, INVOICE | |
| 4 | qty_null | 非空 | QUANTITY | |
| 5 | totalsale_null | 非空 | TOTSALE | |

下一个示例包含一个针对 *orders* 表的 INSERT 语句，其中日期无效。尽管没有为 *orders* 表中的检查约束指定最佳消息，但由于约束的名称，错误消息更易于解释。

当从在一个或多个列中具有完整性约束的表创建视图时，你必须仔细考虑视图的使用方式。例如，如果视图中排除了具有主键约束的列，则针对该视图发出的所有 INSERT 语句都将失败。所有在其中构建了 PRIMARY KEY 和 NOT NULL 约束的列都必须包含在视图中。

```sql
INSERT into orders
values ('500890','21JAN1990'D, 10, 100.00, 'USD', 'UPS', 1001,
 '000121-01');
```

```text
SAS log:
ERROR: Add/Update failed for data set WORK.ORDERS because data
       value(s) do not comply with integrity constraint date_chk.
NOTE:  This insert failed while attempting to add data from VALUES
       clause 1 to the data set.
NOTE:  Deleting the successful inserts before error noted above to
       restore table to a consistent state.
```

**提示：** 本章后面将详细讨论 INSERT 语句。

## 使用现有表结构

*一般形式：*

```sql
CREATE TABLE LIKE table-name <(DROP= column <column ...>>)
```

可以将现有表或数据集用作新表的模板。新表具有与现有表相同的列名和数据类型，但不包含任何数据行。如果现有表中的一个或多个列不需要在新表中，可以将 SAS 数据集选项 *DROP=* 添加到语句中。

在下一个示例中，使用 *client* 表的结构生成一个名为 *newcomp* 的新表。*client* 表中的几个列已从新表中排除。SAS 日志确认已创建新的空表。

```sas
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';
```

```sql
CREATE TABLE BLUESKY.NEWCOMP
    LIKE bluesky.client (DROP=dept phone fax);
```

```text
SAS log:
708  CREATE table bluesky.newcomp
709  LIKE bluesky.client (DROP=dept phone fax);
NOTE: Table BLUESKY.NEWCOMP created, with 0 rows and 5 columns.
```

## 指南

- 新表包含原始表中的所有列，但 DROP 选项后列出的列除外。
- 新表中的列使用原始列的数据类型。




- 分配给原始列的列修饰符会被分配给新表中的列。

## 使用现有表结构和数据

一般形式：

```sas
CREATE TABLE table-name
AS (SELECT statement
<ORDER BY clause>;
```

`CREATE TABLE` 语句可以与 SQL 查询组合使用。这种形式的 `CREATE TABLE` 语句既创建新表，又用数据填充该表。新表的结构将仅限于 SELECT 语句中包含的列。添加到表中的数据行将受你在 `WHERE` 或 `HAVING` 子句中设置的条件限制。

> **提示**：在 `CREATE TABLE` 语句中，为查询或 SELECT 语句加上括号是可选的。不过我建议加上括号，因为它们能使语句更易读。

SAS/ACCESS 和 SQL 直通功能（Pass-Through Facility）的用户：某些数据库在基于现有结构创建表时所使用的语法与此处所示不同。有些情况下必须加括号；另一些情况下，查询位于 `INTO` 关键字之前，后接新表名。更多信息请查阅特定于你的 RDBMS 的 SQL 参考手册。

在下一个示例中，将基于 Bluesky 出版公司的 *client* 表和 *address* 表创建一个名为 *company* 的新表。只有发出 `CREATE TABLE` 语句时表中已有的行才会被插入到新表中。

```sas
LIBNAME bluesky "C:\Mydata\bluesky bookstore";

CREATE TABLE BLUESKY.COMPANY
AS (SELECT    c.company, a.address, a.city,
              a.state, a.zip_post, a.country
      FROM    bluesky.client c, bluesky.address a
      WHERE   c.clientno = a.clientno);

SELECT      *
FROM        bluesky.company;
```

**提示：** 使用一个或多个表中的列和数据创建的表并不与那些底层表相链接。在发出 CREATE 语句之后，对底层表所做的修改和新增数据不会反映到新表中。而视图则依赖于用于创建它们的底层表。因此，视图将始终反映构建该视图的表中的当前数据。本章后面将提供有关视图的更多信息。

### 指南

- 新表只包含查询的 SELECT 子句中列出的列。

- 新表中的列使用原始列或表达式的数据类型。

- 分配给原始列的列修饰符会被分配给新表中的列，除非在查询的 SELECT 子句中被替换。

- 可以在 CREATE TABLE 语句中添加 ORDER BY 子句，用于设定从查询检索到的行加载到新表中的顺序。

- 所有有效的 SELECT 语句或查询均可使用，但存在以下限制：
  - 查询中允许使用 GROUP BY 子句；但是，GROUP BY 子句中的变量不会作为列包含到表中，除非它们也出现在 SELECT 子句中。
  - 查询中不允许使用 ORDER BY 子句。它可以包含在 CREATE TABLE 语句中括号的外面。

下一个示例展示了一个基于更复杂的 SELECT 语句构建的名为 prodchk 的新表。该 SELECT 语句或查询从多个表中提取列和行，并生成汇总统计量。请注意 ORDER BY 和 GROUP BY 子句的位置。查询中有两个 GROUP BY 子句——一个在外层（主）查询中，另一个在内层（子）查询中。然而，ORDER BY 子句是 CREATE TABLE 语句的一部分；它被置于查询括号之外。ORDER BY 子句在 SELECT 语句或查询处理完成后，对新创建的表起作用。CREATE TABLE 语句的查询部分不允许使用 ORDER BY 子句。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore";

CREATE TABLE bluesky.prodchk
AS (SELECT s.title, s.procode,
                max(s.stock) as stock,
                mean(o.quantity) as qtymean,
                count(o.invoice) as salecnt
    FROM        bluesky.orders o,
                bluesky.stock s
    WHERE       o.procde = s.procde
                and o.quantity >(SELECT   mean(o1.quantity)
                                FROM      bluesky.orders o1
                                WHERE     o1.procde=o.procde
                                GROUP BY o1.procde )
    GROUP BY s.title, s.procde)
ORDER BY  procde;
```

如果你没有在 CREATE TABLE 语句的 SELECT 语句外加括号，看起来查询中是允许使用 ORDER BY 子句的。如果把 ORDER BY 子句移到带括号的 CREATE TABLE 语句的查询中，SAS 日志中会报告错误，如下例所示。

### **SAS 日志：**

```text
601   CREATE TABLE bluesky.prodchk
602   AS (SELECT   s.title, s.procde,
603               max(s.stock) as stock,
604               mean(o.quantity) as qtymean,
605               count(o.invoice) as salecnt
606      FROM      bluesky.orders o,
607                bluesky.stock s
608      WHERE     o.procde = s.procde
609                and o.quantity >(SELECT   mean(o1.quantity)
610                                FROM      bluesky.orders o1
611                                WHERE     o1.procde=o.procde
612                                GROUP BY o1.procde )
613
614   GROUP BY s.title, s.procde
615   ORDER BY procde);
        ------
          79
ERROR 79-322: Expecting a ).

615! ORDER BY procde);
        -
          79
ERROR 79-322: Expecting a (.
```

下一个示例给出了新表的描述。变量的数据类型基于该列所取自的表或数据集的数据类型。如果 SELECT 子句中包含基于一个或多个列的表达式，则新表中使用该表达式结果的数据类型。

### **SAS 日志：**

```text
NOTE: SQL table BLUESKY.PRODCHK was created like:

create table BLUESKY.PRODCHK( bufsize=8192 )
(
    title char(50),
    prodCode char(6),
    stock num,
    qtymean num,
    salecnt num
);
```

如果你在 SELECT 子句中使用表达式，应使用 AS 关键字为其指定别名。如果未提供别名，SAS 将为该列指定一个不具描述性的名称，如下面由 DESCRIBE 语句生成的报告所示。

### **SAS 日志：**

```text
create table BLUESKY.STAT( bufsize=8192 )
(
    TITLE char(30),
    PRODCODE num,
    STOCK num,
    _TEMA004 num,
    _TEMG002 num,
    _TEMG003 num
);
```

如果你发现自己处于这种情况，除了删除并重新创建表之外还有若干可选做法。可以使用本章后面讨论 ALTER 语句删除有问题的列并重新添加。另外，也可以使用 SAS DATA 步为列重命名。SELECT 语句提供了 RENAME= 选项；不过它的行为类似于别名或标签，即它不会永久重命名该列：

```sas
SELECT * FROM bluesky.stat (rename=_TEMA004=meanty);
```

基于 stock 表新创建的表类似于 Base SAS SUMMARY 过程的输出。下表中包含了由 prodchk 表生成的报告。

| title | prodCode | stock | qtymean | salecnt |
|---|---|---|---|---|
| 地质学：火山 | 100340 | 400 | 800 | 1 |
| 工程基础设施建模 | 200345 | 2400 | 1400 | 1 |
| 终极哲学 | 300456 | 100 | 300 | 1 |
| 地下经济 | 300680 | 1000 | 2900 | 1 |
| 学校中的医学教育 | 400100 | 300 | 350 | 1 |
| 藏医药 | 400128 | 2000 | 1230 | 1 |
| 国家医学图书馆 | 400178 | 35 | 500 | 1 |
| 计算机程序设计艺术 | 500120 | 1600 | 1000 | 1 |
| 大师 | 600125 | 100 | 475 | 2 |

这种形式的 CREATE TABLE 语句还可用于完成数据类型转换。可以在 SELECT 子句中对某个列应用 INPUT 或 PUT 函数。数据类型转换只会被赋予新表中的该列。

在下一个示例中，将基于 orders 表和 stock 表中的列创建一个名为 prodsmry 的新表。SELECT 子句包含一个 INPUT 函数，它把产品代码（prodecode）列转换为宽度为 4 的数值数据类型。请注意，新创建的数值型产品代码（prodecode）列的别名被包含在 GROUP BY 子句中。DESCRIBE 语句的结果确认新表中产品代码列的数据类型定义为数值型。然而，原始的 orders 表和 stock 表保持不变。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

CREATE TABLE bluesky.prodsmry
   AS (SELECT s.title, input(prodecode,4.) as code, s.stock,
              mean(o.quantity) as qtymean, count(o.quantity) as
              qtycnt
       FROM    bluesky.orders o,
               bluesky.stock s
       WHERE   o.prodecode = s.prodecode
       GROUP BY s.title, code, s.stock);
```





## SAS 日志：

```
NOTE: SQL table BLUESKY.PRODSMRY was created like:

create table BLUESKY.PRODSMRY( bufsize=8192 )
(
  TITLE char(50),
  CODE num,
  STOCK num,
  QTYMEAN num,
  QTYCNT num
);
```

提示：在 CREATE TABLE 语句中使用的 SELECT 语句里指定的数据类型转换，同时适用于列定义和从源表添加到该列的值。

## 创建视图

一般形式：

```
CREATE VIEW <libref>.name
AS (query)
<ORDER BY clause>
<USING LIBNAME libref 'path' | RDBMS connection parameters>
;
```

注意：SELECT 语句或查询周围的括号是可选的。

视图是通过 CREATE 语句的单一形式生成的，该形式同时从现有表获取结构和数据。但是，无论是存储在 WORK 或 USER 库中，还是存储在 LIBNAME 语句中指定的 libref 关联的存储位置中，存储的只是 CREATE 语句，而不是视图本身。视图本质上是动态的，因此，每次引用视图时都会创建它。

视图始终反映其构建所基于的一个或多个表中的当前数据。此外，由于只存储了查询，视图不需要像表那样的存储空间。然而，这些优势是有代价的；每次访问视图时都会涉及处理。如果你的视图是由非常大的表或复杂的查询构建的，你可能会考虑使用表而不是视图，特别是当视图将被频繁访问时。

## 准则

- 尽管视图可以分配给库，但只有 CREATE 语句而不是数据本身是永久存储的。
- 视图仅包含查询的 SELECT 子句中列出的列。
- 如果视图构建所基于的基础表中的列被删除，当访问视图时将报告错误消息。
- 分配给视图源表中列的列修饰符会传递给视图。从视图生成的所有报告都将使用列修饰符，除非在 SELECT 子句中为列分配了新的属性。
- CREATE VIEW 语句中允许使用 ORDER BY 子句。
- 可以添加 USING 子句到 CREATE VIEW 语句中，将 LIBNAME 语句嵌入到视图中。
- 所有有效的 SELECT 语句或查询都可以使用，但以下例外情况适用：
  - 允许使用 GROUP BY 子句；但是，GROUP BY 子句中的变量不会作为列包含在视图中，除非它们也在 SELECT 子句中。
  - 查询中不允许使用 ORDER BY 子句。但是，它可以包含在 CREATE VIEW 语句中。

提示：在第 6 版中创建的视图会在 SAS 程序或 SQL Pass-Through Facility 中引用该视图时，自动转换为在第 7、8 或 9 版中使用。

下一个示例展示了一个用于生成过去 30 天内 Blue Sky 出版公司订单的视图。与该视图关联的查询永久存储在 bluesky 库中；因此，可以在未来的会话中访问它。该视图连接了 *orders* 和 *stock* 表，并将视图中的行限制在当前日期和 30 天前之间。

```
LIBNAME bluesky 'C:\\mydata\\bluesky bookstore';

CREATE VIEW bluesky.ordrpt AS
   (SELECT stock.prodcode 'Product Code', stock.title 'Title',
           orders.invoice 'Invoice', orders.ord_date 'Order Date'
    FROM   bluesky.stock, bluesky.orders
    WHERE  ord_date between DATE() and DATE()-30
          AND stock.prodcode=orders.prodcode
   )
ORDER BY orders.ord_date;
```

**提示**：请记住，用于构建视图的查询周围的括号是可选的。在上面的示例中，它们用于明确表明 ORDER BY 子句是 CREATE VIEW 语句的一部分，而不是查询的一部分。

在 CREATE VIEW 语句中包含 ORDER BY 子句时需要仔细考虑。每次创建视图时，都必须处理排序，从而增加所需的资源和处理时间。

对 *ordrpt* 视图发出的 DESCRIBE 语句包含在下一个示例中。请注意，报告的是用于生成视图的查询，而不是视图的结构。只有在 CREATE 语句中的 SELECT 子句包含特定列而不是星号时，视图中的列名才显而易见。虽然显示了列名，但没有显示数据类型；数据类型与底层表相关联，只有在对底层 *stock* 和 *orders* 表发出 DESCRIBE 语句时才能查看。

**提示**：对视图发出 DESCRIBE 语句时，使用的是关键字 VIEW 而不是 TABLE。字典表可用于根据表或视图的名称提供正确的关键字，为交互式应用程序构建正确形式的 DESCRIBE 语句。有关 SAS 字典表的信息包含在第 7 章“构建交互式应用程序”中。

```
LIBNAME bluesky 'C:\\mydata\\bluesky bookstore';

DESCRIBE VIEW BLUESKY.ORDRPT;
```

## SAS 日志：

```
NOTE: SQL view BLUESKY.ORDRPT is defined as:

   select stock.prodcode label='Product Code', stock.title label='Title',
          orders.invoice label='Invoice', orders.ord_date label='Order
          Date'
   from BLUESKY.STOCK, BLUESKY.ORDERS
   where ord_date between DATE() and DATE()-30 and
         (stock.prodcode=orders.prodcode)
   order by orders.ord_date asc;
```

**提示：** 如果你将上述 SAS 日志中的 SELECT 语句与前一示例中 *ordrpt* 的 CREATE VIEW 语句进行比较，你会注意到语法上的细微差异。SAS 会自动为所有列名添加表限定符，并为包含多个条件的 WHERE 或 HAVING 子句添加括号。

当需要来自视图的报告时，用户输入一个简单的 SELECT 语句。视图在查询时生成；因此，报告中仅包含当前日期前 30 天内的订单。下一个示例展示了 SELECT 语句和生成的报告。

```
LIBNAME bluesky "C:\\mydata\\bluesky bookstore\\";

TITLE1 'Orders placed in the last 30 days';
TITLE2 'Report Date: ' &SYSDATE;

SELECT *
FROM bluesky.ordrpt;
```

过去 30 天内下达的订单
报告日期：11JUL04

| 产品代码 | 标题 | 发票 | 订单日期 |
|---|---|---|---|
| 100340 | Geology: Volcanos | 041212-01 | 12JUN04 |
| 300289 | Democracy in America | 041212-03 | 12JUN04 |
| 200678 | Managing Water Resources | 041212-02 | 12JUN04 |

**提示：** 与 DESCRIBE 语句不同，SELECT 语句不区分视图和表。

当需要复杂的或动态的查询来生成所需的报告时，使用视图会非常有帮助。下一个示例包含一个更复杂的查询，并据此构建了一个视图。此视图包括美国大学订购的平均数量以上书籍的订单详细信息。

```sql
LIBNAME bluesky 'C:\\mydata\\bluesky bookstore';

CREATE VIEW univrpt as
    (SELECT clientno "Client", invoice "Invoice#",
            ord_date "Date", quantity "Quantity",
            totsale "Sale Total" format dollar10.2
     FROM bluesky.orders ord1
     WHERE quantity GE
           (SELECT round(avg(quantity))
            FROM bluesky.orders ord2
            WHERE ord2.clientno =ANY
                  (SELECT clientno
                   FROM bluesky.address
                   WHERE country = 'USA'
                   INTERSECT
                   SELECT clientno
                   FROM bluesky.client
                   WHERE company like '%University%'
                  )
           )
           AND ord2.clientno = ord1.client
    )
    AND clientno IN (SELECT address.clientno
                     FROM bluesky.address JOIN bluesky.client
                     ON address.clientno = client.clientno
                     WHERE country = 'USA'
                     AND company like '%University%'
                    )
;
```

提示：创建视图时，SAS 不会生成任何输出。相反，日志中会报告一条简单消息，表明视图已定义。此消息确认语法正确，底层表存在，并且变量使用正确。

注意：SQL 视图 WORK.UNIVRPT 已定义。




请记住，如果基础表后来被删除，或视图中使用的列被删除，则引用该视图的 SELECT 语句将生成错误消息。当删除 orders 表的 clientno 列，并针对前面示例中创建的 univprt 视图发出 SELECT 语句时，会报告以下错误消息。

## SAS 日志：

```
1405  SELECT * FROM univprt;
ERROR: Column clientno could not be found in the table/view identified
       with the correlation name ORD2.
ERROR: Unresolved reference to table/correlation name ord2.
ERROR: Column clientno could not be found in the table/view identified
       with the correlation name ORD2.
ERROR: Unresolved reference to table/correlation name ord2.
ERROR: Column clientno could not be found in the table/view identified
       with the correlation name ORD1.
ERROR: The following columns were not found in the contributing
       tables: clientno.
```

## USING 子句

可以在包含在 CREATE VIEW 语句中的 SELECT 语句里添加 USING 子句。LIBNAME 语句会随视图永久存储，从而无需重新分配库即可自动更新视图数据。

**提示：** 嵌入在 CREATE VIEW 语句中的 LIBNAME libref 仅对该语句有效。可以在 SAS 会话中使用相同的 libref 而不会冲突。

LIBNAME 语句可以引用数据库或磁盘位置。在下一个示例中，将从 Bluesky Publishing 地址表创建一个名为 newaddress 的视图。在 CREATE VIEW 语句的 USING 子句中，Bluesky libref 与一个磁盘位置关联。每次在 SELECT 语句中引用该视图时，都会将 Bluesky libref 分配给该位置，然后清除。

```
CREATE  view newaddress as
SELECT  *
FROM    bluesky.address
USING   LIBNAME bluesky "C:\mydata\bluesky bookstore\";
```

当在 CREATE VIEW 语句中遇到引用数据库的 USING 子句时，将使用该子句中指定的数据库连接参数建立与数据库的连接。视图处理完成后，库引用会被取消分配，连接也会终止。

**SAS/ACCESS 用户：** 附录 C“数据库用户信息”包含 LIBNAME 语句或 USING 子句中使用的连接参数的详细信息。

在下一个示例中，将使用存储在 Oracle 数据库和 SAS 本地库中的订单相关表创建一个视图。USING 子句使用适合各自的 LIBNAME 语句形式，为数据库和磁盘位置分配 libref。将 libref ORALIB 分配给 Oracle 数据库的 LIBNAME 语句的 SAS/ACCESS 形式包含建立数据库连接所需的参数。相比之下，BLUESKY 库的 LIBNAME 语句仅包含 libref 和路径名。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

CREATE view bluesky.allorders AS
       (SELECT *
        FROM   oralib.orders, bluesky.orders
        USING  libname oralib oracle
               user = scott password = tiger path= master,
               libname bluesky "C:\mydata\bluesky bookstore\");
```

**SAS 日志：**

```
NOTE: SQL view BLUESKY.allorders has been defined.
NOTE: PROCEDURE SQL used (Total process time):
      real time           12.32 seconds
      cpu time             0.77 seconds
```

在下一个示例中，用户像使用任何其他视图一样使用上一个示例中创建的视图，无需额外的关键字、子句或语句即可访问数据库。然而，CREATE VIEW 语句包含一个嵌入式 LIBNAME 语句，该语句连接到 Oracle 数据库。如果在建立数据库连接时遇到问题，可能会生成令用户困惑的错误消息。请注意，错误消息表明无法建立 Oracle 连接；但它没有表明连接参数是 CREATE VIEW 语句中嵌入式 LIBNAME 语句的一部分。事实上，错误消息中没有任何内容会提示用户正在访问视图而不是表。

该问题并不限于数据库连接。如果 CREATE VIEW 语句中的嵌入式 LIBNAME 语句引用了用户访问视图时不可用的磁盘位置，则会生成一条说明库不存在的错误消息。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

PROC SQL;
SELECT *
FROM bluesky.emp;
```

**SAS 日志：**

```
ERROR: ORACLE connection error: ORA-01034: ORACLE not available
ORA-27101: shared memory realm does not exist.
```

**SAS/ACCESS 用户：** 请记住，每次用户访问包含引用数据库的嵌入式 LIBNAME 语句的视图时，都会建立到该数据库的连接。如果由于数据库不可用或已达到最大连接数而无法建立连接，则针对该视图发出的 SELECT 语句将失败。这可能会让用户感到困惑，因为错误消息似乎与提交的 SQL 语句无关。

## 内联视图

**一般形式：**

```
FROM       (query)
```

**注意：** FROM 子句中的查询必须遵循用于生成视图的查询准则。

在上面的示例中，先创建视图，然后针对该视图发出 SELECT 语句以生成报表。但是，当使用内联视图时，可以合并这两个步骤。

用于生成视图的查询包含在 FROM 子句中，而不是视图或表的名称。首先执行 FROM 子句，生成视图，SELECT 子句从该视图中提取其列。以这种方式使用视图时，不会永久存储该视图。相反，它会在查询处理期间动态创建。

下一个示例包含两个内联视图，每个内联视图在示例中都以高亮显示。第一个内联视图被赋予别名“a”，用于生成过去 30 天内每个客户的总销售额和数量。第二个内联视图被赋予别名“c”，用于根据当前订单表中的所有订单生成公司总销售额和数量。在视图“a”中的客户编号与 Bluesky 订单表之间进行等值连接，以将客户总销售额和数量与 30 天总计进行比较。然后，将这些结果与公司总计进行笛卡尔连接。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";
TITLE1 "Comparison of:";
TITLE2 '1. Total Client to Company sales and quantity ';
TITLE3 "2. Comparison of Total Client sales and quantity to Client's last 30 days";
SELECT a.clientno 'Client',
 sum(b.totsale) as csales 'Client Total Sales'
 format=comma10.,
 sum(b.totsale)/sum(c.sales) as csos
 'Percent Company Total Sales' format=percent.,
 sum(a.sales30) as csales30 'Client Sales in last 30 days'
 format=comma10.,
 sum(b.quantity) as cqty 'Client Total quantity'
 format=comma10.,
 sum(b.quantity)/sum(c.quantity) as cqnty 'Percent Company Total Quantity'
 format=percent.,
 sum(a.quantity30) as cqty30 'Client Quantity in last 30 days'
 format=comma10.
FROM (
 SELECT orders.clientno,
 sum(orders.totsale) as sales30,
 sum(orders.quantity) as quantity30
 FROM bluesky.stock, bluesky.orders
 WHERE ord_date between DATE() and DATE()-30
 AND stock.prodcode=orders.prodcode
 group by orders.clientno
) a,
bluesky.orders b,
(select
 sum(totsale) as sales,
 sum(quantity) as quantity
 from bluesky.orders
) c
WHERE a.clientno = b.clientno
GROUP BY a.clientno;
```

上述查询生成的报表显示在下一个示例中。如果没有内联视图，生成此类报表将需要创建临时表，因为分组或汇总变量各自的计算方式不同。

**提示：** 可以从上一个示例中包含的查询创建一个视图，从而更简单地访问，或将变量包含在其他 SAS 过程中。为了按名称引用视图中创建的表达式，必须在创建视图时为表达式分配别名，如上一个示例所示

请记住，别名是通过 AS 关键字分配的。与表达式关联的带引号字符串仅被视为报表的列标题。

比较：
1. 客户与公司总销售额和数量
2. 客户总销售额和数量与客户最近 30 天的比较

| 客户 | 总销售额 | 占公司总销售额百分比 | 客户最近 30 天销售额 | 客户总数量 | 占公司总数量百分比 | 客户最近 30 天数量 |
|---|---:|---:|---:|---:|---:|---:|
| 3007 | 262,010 | 6% | 1,350,000 | 6,295 | 5% | 30,000 |
| 6090 | 30,025 | 1% | 4,320 | 595 | 1% | 120 |
| 8003 | 36,462 | 1% | 2,160 | 1,527 | 1% | 120 |

**提示：** 内联视图不具备使用 CREATE VIEW 语句创建的视图的相同优势。它们不会永久存储，也不能提供简单的 SELECT 语句。相反，它们更像是上一章中描述的子查询。它们会创建一个新临时表，其中包含所有必要的计算，并组合来自一个或多个表的列，而这些操作通常需要多个查询才能完成。




## 索引的有效使用

索引是包含数据值和行指针或标识符的物理结构。当对列建立索引时，该列中的每个数据值都会与指向数据在表中所在行（或行）的指针一起放置在索引中。如果几行具有相同的数据值，则索引会存储一个列表，列出找到该数据值的行位置。

**提示：** 已经按正确顺序排序的数据在创建索引时不需要重新排序。

通过精心设计的索引可以显著提升性能。当查询的 WHERE 子句中包含引用索引列的条件时，会优先访问索引而不是表。索引会识别出包含符合条件的值的行。结果是，只需访问表的一部分即可获取包含在报告中的行。

**提示：** 索引不能应用于视图，因为视图存储的是查询而非物理结构。但是，对视图从中获取数据的底层表进行索引可以提升性能。

索引可能会降低性能。完整性约束会自动建立索引，并且这些索引会与传入行的值进行检查，以确保未违反约束建立的规则。此外，与完整性约束（如主键和外键）相关的索引会在插入新行时更新。

**提示：** 建议在极少变更的列上建立索引是一个好主意。当添加新行或修改值时，索引必须进行检查和/或更新。请记住，索引是为完整性约束自动创建的。

## 创建索引

索引可以在 SQL 过程或 SAS DATA 步中创建。如果在永久表上建立索引，则该索引会被永久存储。或者，也可以为临时表创建索引。该索引仅在当前 SAS 会话期间可用。

**SAS/ACCESS 和 SQL Pass-Through Facility 用户**：除非您对表具有适当的访问权限，否则无法在表上创建唯一约束（索引）。可以在 SQL Pass-Through Facility 中执行 GRANT 命令。

## 简单索引

*通用形式：*

```
CREATE     <UNIQUE> INDEX <index_name>
ON          <LIBREF>.<table (column)>;
```

简单索引是建立在永久表或临时表单个列上的索引。可以将唯一选项应用于索引，以确保列中的每个值都是唯一的。唯一选项将在后面的章节中详细讨论。

简单索引必须与其所建立的列具有相同的名称。创建时，索引与特定的表相关联。因此，具有相同名称的索引可以与不同的表相关联。但是，具有相同名称的两个索引不能与同一个表相关联。

下一个示例显示了为 Bluesky *client* 表中的 clientno 列创建的简单索引。在索引创建语句之后发出的 DESCRIBE 语句会在 SAS 日志中提供有关该表和新索引的信息。

```
LIBNAME bluesky "c:\mydata\bluesky bookstore";

CREATE    INDEX CLIENTNO ON BLUESKY.CLIENT(CLIENTNO);
DESCRIBE  table bluesky.client;
```

### SAS 日志：

```
NOTE: SQL table BLUESKY.CLIENT was created like:
create table BLUESKY.CLIENT( bufsize=12288 )
{
clientNo   num,
company    char(40),
cont_fst   char(10),
cont_lst   char(15),
dept       char(25),
phone      char(25),
fax        char(25)
};
create index clientNo on BLUESKY.CLIENT(clientNo);
```

简单索引可以提高基于索引列条件的查询性能。然而，索引也会使用资源，因为每当列的内容发生变化时它们都会更新。更多的性能相关信息包含在后面的章节中。

## 复合索引

*通用形式：*

```
CREATE    <UNIQUE> INDEX <index_name>
ON        <LIBREF>.<table (column, column,<column...>);
```

SAS 系统不允许复合索引拥有与索引中包含的列之一的相同名称。由于简单索引以列命名，此规则防止了这两种类型索引之间的任何混淆。任何 SAS 允许的名称都可以应用于复合索引。

复合索引可以是任何有效的 SAS 名称，但不能是作为其他索引一部分的列的名称。最好为复合索引分配一个有意义的名称。经常使用的名称是组合各列名称的一部分或指示索引用途的名称。

包含在复合索引中的列不必具有相同的数据类型。例如，包含日期、数字和字符的列可以组合成单个复合索引。

对于特定的列集和列顺序，只能生成一个复合索引。如果您尝试为已存在复合索引的列集创建复合索引，SAS 将在 SAS 日志中报告错误消息。但是，如果指定列的顺序不同，相同的列集可以包含在多个复合索引中。

下一个示例显示了使用相同列集但以不同顺序指定的两个复合索引。请注意，列具有不同的数据类型。

```
LIBNAME    bluesky "C:\mydata\bluesky bookstore\";

CREATE     INDEX orderx
           ON bluesky.orders(ord_date, invoice, clientno);
CREATE     INDEX clientx ON bluesky.orders(clientno,
           ord_date,invoice);
DESCRIBE   table bluesky.orders;
```

### SAS 日志：

```
NOTE: SQL table BLUESKY.ORDERS was created like:

create table BLUESKY.ORDERS( bufsize=8192
  (
    PRODCODE char(6),
    ORD_DATE num format=DATE. informat=DATE.,
    QUANTITY num,
    TOTSALE num,
    CURRENCY char(3),
    DELCODE char(3),
    CLIENTNO num,
    INVOICE char(10)
  );
create index CLIENTX on BLUESKY.ORDERS(CLIENTNO,ORD_DATE,INVOICE);
create index ORDERX on BLUESKY.ORDERS(ORD_DATE,INVOICE,CLIENTNO);
```

**提示：** 列可以是个或多个复合索引的一部分，也可以拥有自己的简单索引。

## 唯一索引

虽然通常创建索引以增强性能，但也可以用于防止列中的重复值。以这种方式创建时，索引用于将完整性约束应用于表列。完整性约束的一种常见形式是主键约束，它确保表的每一行都是唯一标识的。为主键自动生成唯一索引。

**注意：** 当对列应用唯一索引时，允许单个缺失值或空值。但是，主键约束不允许列中甚至有一个空值。还有第二个约束 NOT NULL，也与主键约束相关联。

唯一选项可以应用于简单索引或复合索引。如果构建唯一简单索引，则该列内的值必须是唯一的。然而，当创建唯一复合索引时，组成复合索引的所有列的组合必须是唯一的。对于此类索引，复合索引中包含的任何列内可能存在重复值。

**提示：** UNIQUE 约束和唯一索引的工作方式相同。通常创建索引以强制一组操作的唯一性，然后将其删除。虽然可以使用 ALTER 语句从表中删除 UNIQUE 约束，但在交互式应用程序中，创建然后删除索引而不是操作表结构通常更安全。

如果您尝试在包含重复值的列或列组合上构建唯一索引，错误消息将写入 SAS 日志。如果列包含多个空值或缺失条目，也会生成错误消息。

考虑下一个示例。在 Bluesky Publishing 公司的 *address* 表中创建三个索引的尝试。在每种情况下，指定为唯一的索引都需要列或列内具有唯一值。

### SAS 日志：

```
136 CREATE UNIQUE INDEX state ON bluesky.address(state);
ERROR: Duplicate values not allowed on index STATE for file ADDRESS.

141 CREATE UNIQUE INDEX country ON bluesky.address(country);
ERROR: Duplicate values not allowed on index COUNTRY for file ADDRESS.

139 CREATE UNIQUE INDEX stcentry ON bluesky.address(state,country);
NOTE: Composite index CSC has been defined.
```

*country* 列中索引的失败是由表中两行中出现 USA 造成的。*state* 列中索引的失败是由该列中出现五个空值造成的。但是，请注意，在 *state* 和 *country* 上建立的复合索引是成功的。如果您仔细检查下面的表条目，会发现当 *state* 和 *country* 值结合在一起时，会产生唯一的组合。

表名称：ADDRESS

| 城市 | 州 | 国家 |
| --- | --- | --- |
| Austin | TX | USA |
| Chicago | IL | USA |
| Cambridge | | UK |
| Singapore | | Singapore |
| Adelaide | | Australia |
| Berlin | | Germany |
| Paris | | France |
| Vancouver | BC | Canada |





## SQL 优化器

SQL 优化器会在执行 PROC SQL 时自动调用，它用于确定处理查询的最具成本效益的方法。SQL 优化器会评估对文件进行顺序搜索与使用索引相比，哪种方式在成本上更高效。它还会评估多种连接选项，包括散列连接、索引连接和合并连接。系统会存储与表内值分布相关的统计信息，从而能够更准确地评估最具成本效益的数据访问方法。

SAS/ACCESS 和 SQL 直通功能（SQL Pass-Through Facility）用户：为优化性能，SQL 优化器可能会将连接处理转移到查询所涉及的数据库。附录 C“数据库用户须知”包含有关使用数据库和 PROC SQL 的更多信息。

## MSGLEVEL=

MSGLEVEL= 选项控制写入 SAS 日志的信息级别。当你设置 MSGLEVEL=1 时，更多有关索引使用情况的信息会被写入 SAS 日志，包括是否使用了索引以及选择了哪个索引。在尝试优化性能时，这些信息非常宝贵。

在下一个示例中，给出了一个查询的 SAS 日志，该查询用于检索具有特定重印截止代码的艺术类和科学类图书。由于已设置 MSGLEVEL，日志中指明了 SQL 优化器所选的索引。

```
LIBNAME bluesky "C:\mydata\\bluesky bookstore";

PROC SQL;

CREATE    INDEX reprint on bluesky.stock(reprint);
CREATE    INDEX category on bluesky.stock(category);

OPTIONS msglevel=1;

SELECT    *
FROM      bluesky.stock
WHERE     category in ('arts', 'science') and reprint='A';
```

## SAS 日志：

```
INFO: Index reprint selected for WHERE clause optimization.
NOTE: No rows were selected.
```

## _METHOD

SQL 优化器会制定一个执行计划，其中概述了处理查询的每个步骤，并包含所使用的索引和连接方法。要检查查询的执行计划，可在 PROC SQL 语句中指定 _METHOD。执行计划使用下表所示的代码来指示与每个步骤相关联的操作。

| 模块代码 | 含义 |
|:------------|:--------------------------|
| sqxcta | 创建表并作为 Select 查询 |
| sqxfil | 筛选行 |
| sqxsl | 步骤循环连接（笛卡尔积） |
| sqxjm | 合并连接 |
| sqxjndx | 索引连接 |
| sqxjhash | 散列连接 |
| sqxnstc | 嵌套查询 |
| sqxslt | 选择 |
| sqxsort | 排序 |
| sqxsrc | 来自表的源行 |
| sqxsxbq | 子查询 |
| sqxsxm | 汇总统计（带 Group BY） |
| sqxsxmm | 汇总统计（未分组） |
| sqxuniq | 仅去重行 |

还有另一个选项 _TREE，它可以替代 _METHOD 使用，也可以与 _METHOD 一起使用。_TREE 选项以图形格式生成执行计划。_METHOD 和 _TREE 这两个选项都是 PROC SQL 中未公开文档说明的选项。

在下一个示例中，给出了一个复杂查询及其执行计划。请注意，每个子查询都提供了单独的执行计划。尽管这是一个复杂查询，该计划只包含主要的处理步骤。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
PROC SQL _METHOD;
SELECT clientno "Client", invoice "Invoice*",
ord_date "Date", quantity "Quantity",
totalsale "Sale_Total" format dollar10.2
FROM bluesky.orders ord1
WHERE quantity GE (SELECT avg(quantity)
FROM bluesky.orders ord2
WHERE ord2.clientno =ANY
(SELECT clientno
FROM bluesky.address
WHERE country = 'USA'
INTERSECT
SELECT clientno
FROM bluesky.client
WHERE company like '%University%'
)
AND ord2.clientno = ord1.clientno
)
AND clientno IN (SELECT address.clientno
FROM bluesky.address JOIN bluesky.client
ON address.clientno = client.clientno
WHERE country = 'USA'
AND company like '%University%'
)
;
```

## SAS 日志：

```
NOTE: SQL execution methods chosen are:

    sqxslt
        sqxfil
            sqxsrc( BLUESKY.ORDERS(alias = ORD1) )

NOTE: SQL subquery execution methods chosen are:

    sqxsubq
        sqxsumm
            sqxfil
                sqxsrc( BLUESKY.ORDERS(alias = ORD2) )

NOTE: SQL subquery execution methods chosen are:

    sqxsubq
        sqxnstc
            sqxuniq
                sqxsrc( BLUESKY.ADDRESS )
            sqxuniq
                sqxsrc( BLUESKY.CLIENT )
```

乍看之下，_METHOD 选项生成的输出由于使用了代码而显得难以理解。然而，即使是复杂查询，计划中只包含少数几个代码。此外，当包含子查询时，计划会被划分为逻辑分组。

## WHERE 子句处理

如果 SQL 优化器判定使用索引大约只会从表内选出 15% 或更少的行，那么在 WHERE 子句的处理中就会使用该索引。如果有多个可用索引，SAS 系统将使用能选出最少观测的索引。优化器在评估索引使用情况时所使用的算法，在索引列内的值均匀分布时其预测最为准确。SQL 优化器在 SQL 语句被解析时自动调用；它不需要任何用户干预。

如果某个索引无法提供表中满足 WHERE 子句一组条件的所有行，则该索引不能被使用。如果索引的使用可能会排除掉满足 WHERE 子句中指定条件的行，SAS 系统将拒绝使用该索引。

在下一个示例中，已为 *orders* 表建立了两个索引——一个建立在订单日期列上，另一个建立在客户编号列上。ord_date 索引可用于快速识别满足日期条件的行。然而，通过将表中访问的行限制在指定日期范围内的行，可能会排除掉满足客户编号条件的行。如果使用 clientno 索引来识别具有指定客户编号的行，也会存在同样的问题。因此，此查询不会使用任何一个索引。

```
LIBNAME bluesky "C:\\mydata\\bluesky bookstore\\";
PROC SQL _METHOD;
OPTIONS msglevel=1;

CREATE INDEX ORD_DATE ON BLUESKY.ORDERS(ORD_DATE);
CREATE INDEX clientno ON bluesky.orders(clientno);

SELECT *
FROM bluesky.orders
WHERE (ord_date between '01MAY04'D and '30DEC04'D)
      OR clientno in (1001, 2010);
```

## SAS 日志：

```
NOTE: SQL execution methods chosen are:

    sqxslct
        sqxsrc( BLUESKY.ORDERS )
```

**提示：** 如果你经常使用星号选择表中的所有行，可以考虑在创建表时为每一列添加格式和标签。这样可以避免为了生成更完善的报表而必须在 SELECT 语句中逐一指定各列的问题。

下一个示例展示了会使用索引的多个 WHERE 子句条件。在这种情况下，所有条件都必须为真，因此通过每个索引识别特定行并不会排除掉行。

```
LIBNAME bluesky "C:\Mydata\bluesky bookstore";
PROC SQL _METHOD;
OPTIONS msglevel=1;

CREATE INDEX ORD_DATE ON BLUESKY.ORDERS(ORD_DATE);
CREATE INDEX currency on bluesky.orders(currency);
CREATE INDEX totalsale on bluesky.orders(totalsale);

SELECT    ord_date "Order Date", clientno "Client",
          totalsale "Total Sale" Format=comma8.2
  FROM    bluesky.orders
 WHERE    (ord_date between '01MAY04'D and '30DEC04'D)
          AND totalsale > 300 and currency = 'USD';
```

## SAS 日志：

```
NOTE: SQL execution methods chosen are:

    sqxslct
        sqxsrc( BLUESKY.ORDERS )
    INFO: Index currency selected for WHERE clause optimization.
```

当 WHERE 子句中包含多个条件时，复合索引可能会带来优势。在上面的示例中，为 WHERE 子句条件中使用的列创建了三个索引。运行查询时，SQL 优化器只会选择其中一个索引。然而，由这三列创建的复合索引将允许在所有列内进行索引搜索。复合索引包含所含列的所有可能组合，因此可用于快速识别表中满足 WHERE 子句条件的行。

**提示：** 只有当 WHERE 子句中基于索引所含列的多个条件由 AND 运算符连接时，才能使用复合索引。

复合索引的第一列必须包含在 SQL 查询的条件中，该索引才会被使用。例如，如果复合索引建立在发票号和日期上，那么条件中必须包含发票号。如果 WHERE 子句中只包含日期，那么该索引将不会被使用。

**提示：** 尽管复合索引中的第一列必须包含在 WHERE 条件中，但复合索引中的所有列并非都必须包含在条件中。




## IDXWHERE=YES

设置选项 IDXWHERE=YES 会指示 SQL 优化器在处理 WHERE 子句时使用索引，而不评估它们是否具有成本效益。在下一个示例中，一个简单查询指示 SQL 优化器在处理该查询的 WHERE 子句时使用新创建的 category 索引。注意，这里没有指定索引名称，而是给出了使用索引的指示。索引的选择基于本节后面讨论的标准准则。

提示：如果您使用的是 SAS 8.2，并且 IDXWHERE 选项似乎不起作用，请检查 SAS 网站以获取相应的修补程序。

```
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

PROC SQL;
OPTIONS msglevel=I;

CREATE index category on bluesky.stock(category);

SELECT *
FROM bluesky.stock (idxwhere=yes)
WHERE category = 'arts';
```

SAS 日志：

```
INFO: Data set option (IDXWHERE=YES) forced an index to be used rather
      than a sequential pass for where-clause processing.
INFO: Index category selected for WHERE clause optimization.
```

提示：如果您指定了 IDXWHERE=YES，但不存在可用于优化 WHERE 子句的索引，SAS 日志将报告以下消息：

```
ERROR: IDXWHERE=YES but no index exists for optimizing a where clause.
```

## IDXNAME=

IDXNAME= 选项指示 SQL 优化器在优化查询的 WHERE 子句时使用指定的索引。使用 IDXNAME= 选项，可以为 PROC SQL 语句指定要使用的特定单一索引或复合索引。如果您为某个表列定义了多个索引，并且希望指示优化器使用特定索引，这会很有帮助。

提示：可以使用 IDXNAME 选项指定简单索引或复合索引，以优化查询的 WHERE 子句条件。如果您的 WHERE 子句包含多个条件，请谨慎选择，因为使用此选项只能指定一个索引。

在下一个示例中，*stock* 表的 category 列关联了两个索引：一个名为 *category* 的简单索引和一个名为 *catprod* 的复合索引。优化器选择简单索引来优化 *SELECT* 语句的 *WHERE* 子句。然而，第二个 *SELECT* 语句中的 IDXNAME=*catprod* 选项会强制优化器改用复合索引。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\"; 
PROC SQL; 
OPTIONS msglevel=1; 
CREATE INDEX category on bluesky.stock(category); 
CREATE INDEX catprod on bluesky.stock(category, prodcode); 
SELECT * 
FROM bluesky.stock 
WHERE category = 'arts'; 
SELECT * 
FROM bluesky.stock (idxname=catprod) 
WHERE category='arts';
```

SAS 日志：

3162 SELECT *
3163 FROM bluesky.stock
3164 WHERE category = 'arts';
信息：已选择索引 category 用于 WHERE 子句优化。
3165 SELECT *
3166 FROM bluesky.stock (idxname=catprod)
3167 WHERE category='arts';
信息：已选择索引 catprod 用于 WHERE 子句优化。

SQL 优化器将检查 *WHERE* 子句条件，以确保可以通过命名索引进行优化。如果 *WHERE* 子句条件包含表达式或函数，则无法使用该索引。此外，如果指定了复合索引，该条件必须引用构建索引时所用的第一列。

在下一个示例中，IDXNAME= 选项指示优化器使用一个名为 *prodcat* 的复合索引，该索引建立在 *stock* 表的产品代码列和类别列上。然而，*WHERE* 子句条件包含 *category* 列，而该列是复合索引中的第二列。由于无法使用命名索引来优化查询，因此会生成错误消息。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

CREATE index prodcat on bluesky.stock(procode,category);
SELECT *
FROM bluesky.stock (idxname=prodcat)
WHERE category = 'arts';
```

SAS 日志：

```
ERROR: IDXNAME=procode, but first or only index variable does not
       match any optimizable WHERE clause condition
```

**提示：** 您不能使用 IDXNAME= 来覆盖与索引使用相关的规则。只有在命名索引适用于 WHERE 子句时，才会使用该索引。

如果 SELECT 语句的 WHERE 子句包含比较条件，索引可以提高性能。例如，如果我们想查找 *orders* 表中 2003 年 5 月 6 日的所有条目，我们会使用类似于以下示例中所示的查询。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT *
FROM bluesky.orders
WHERE ord_date = '06MAY03'D;
```

如果订单日期未建立索引，则必须检查表中的每一行，因为 2003 年 5 月 6 日这个日期可能出现在表中的任何位置。如果表非常大，这种全表扫描处理可能会花费很长时间。

**警告：** 即使列中的值按排序顺序存储，涉及检查表中每一行的全表扫描仍会执行。

然而，如果订单日期列已建立索引，则会搜索索引而不是表来查找所需日期。当在索引中找到该值时，行指针会准确指示必须检索表中的哪一行或哪一行范围。无需检查表中的每一行，因为 SAS 准确知道该值的位置。下一个示例显示了与上面相同的查询；但是，在执行查询之前，为 *orders* 表的 ord_date 列创建了一个索引。

```
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';
OPTIONS msglevel=I;
PROC SQL;

CREATE INDEX ord_date ON bluesky.orders(ord_date);

SELECT *
FROM bluesky.orders
WHERE ord_date = '06MAY03'D;
```

**SAS 日志：**

```
113  CREATE INDEX ord_date ON bluesky.orders(ord_date);
NOTE: Simple index ORD_DATE has been defined.

114
115  SELECT *
116  FROM bluesky.orders
117  WHERE ord_date = '06MAY03'D;
INFO: Index ORD_DATE selected for WHERE clause optimization.
```

**提示：** 设置系统选项 MSGLEVEL=I，以便在 SAS 日志中报告索引使用信息。

索引还可用于优化使用 LIKE 和 NOT LIKE 运算符将列值与模式进行比较的 WHERE 子句的性能。当使用 IN 或 BETWEEN 运算符构造 WHERE 子句条件时，也可以使用索引。下一个示例显示了将 *orders* 表返回的行限制为具有特定产品代码的行的查询。procdate 索引用于优化此查询。

```
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

CREATE INDEX PROCDATE ON BLUESKY.ORDERS(PROCDATE);

TITLE1 'Orders of product 300456 and 400345';

SELECT procdate, ord_date, quantity
FROM bluesky.orders
WHERE procdate in ('300456','400345');
```

**SAS 日志：**

```
101  CREATE INDEX PROCDATE ON bluesky.orders(PROCDATE);
NOTE: Simple index PROCDATE has been defined.

102  TITLE1 'Orders of product 300456 and 400345';
103
104  SELECT PROCDATE, ord_date, quantity
105  FROM   bluesky.orders
106  WHERE PROCDATE in ('300456','400345');
INFO: Index PROCDATE selected for WHERE clause optimization.
```

**提示：** 请注意，查询中未引用该索引。如果 SAS 系统确定使用索引可以更高效地处理查询，它将自动使用可用的索引。有两个选项 IDXNAME 和 IDXWHERE 可用于指示 SQL 优化器的索引使用。本节前面已讨论过这些选项。

## 表连接

SQL 优化器有四种可用的连接处理方法：索引查找连接、哈希连接、排序-合并连接和步进循环连接。优化器首先考虑是否可以使用哈希连接或索引查找连接。哈希连接不需要排序或索引；相反，会将两个表中较小表的行加载到内存中，并使用哈希算法处理连接。一个或多个索引的存在使优化器能够评估索引查找连接。如果这两种选项都不可行，则会评估一种在连接表之间生成叉积的排序-合并连接。最后，会考虑效率最低的选项，即生成笛卡尔积的步进循环连接。

当连接表达式中涉及的至少一列已建立索引时，优化器会评估在连接过程中使用索引。如果在一个表中使用多列来构造连接，则应为所有这些列建立索引。SQL 查询优化器将按顺序访问未建立索引的表，并使用索引在第二个表中查找匹配的行值。



**提示：** 考虑为经常参与连接的表创建索引，前提是该表不经常更新。这样可以让 SQL 优化器考虑使用索引查找来优化连接处理。

无需为所有表中的连接列创建索引。只要至少有一个索引可用，SQL 优化器就能评估使用索引的优势。最好为不会频繁变化的表创建索引，以避免因数据变化而检查和/或更新索引所带来的性能开销。

下一个示例展示了一个 SELECT 语句，它将两个表连接在一起，并将报告限制为满足基于相关子查询构建的条件的行。*orders* 表的客户编号（clientno）列和 *stock* 表的产品代码（procode）列已建立索引。然而，优化器在执行查询时使用了这两个索引。

```sql
LIBNAME bluesky 'C:\\mydata\\bluesky bookstore\\';

PROC SQL;
OPTIONS msglevel=I;
CREATE INDEX procode ON bluesky.stock(procode);
CREATE INDEX clientno ON bluesky.orders(clientno);

TITLE1 'Above-average Orders by Client';

SELECT o.procode, o.invoice, s.title, s.yrpubl
FROM bluesky.stock s, bluesky.orders o
WHERE s.procode = o.procode
      and o.totsale > (SELECT mean(o1.totsale)
                       FROM bluesky.orders o1
                       WHERE o1.clientno=o.clientno
                       GROUP BY o1.clientno);
```

## SAS 日志：

```
916 TITLE1 'Above-average Orders by Client';
917

918 SELECT o.procode, o.invoice, s.title, s.yrpubl
919 FROM bluesky.stock s, bluesky.orders o
920 WHERE s.procode = o.procode
921 and o.totsale > (SELECT mean(o1.totsale)
922 FROM bluesky.orders o1
923 WHERE o1.clientno=o.clientno
924 GROUP BY o1.clientno);
INFO: Index clientNo selected for WHERE clause optimization.
INFO: Use of index clientNo for WHERE clause optimization cancelled.
INFO: Index clientNo selected for WHERE clause optimization.
INFO: Use of index clientNo for WHERE clause optimization cancelled.
INFO: Index clientNo selected for WHERE clause optimization.
INFO: Use of index clientNo for WHERE clause optimization cancelled.
INFO: Index clientNo selected for WHERE clause optimization.
INFO: Use of index clientNo for WHERE clause optimization cancelled.
INFO: Index clientNo selected for WHERE clause optimization.
INFO: Use of index clientNo for WHERE clause optimization cancelled.
INFO: Index clientNo selected for WHERE clause optimization.
INFO: Use of index clientNo for WHERE clause optimization cancelled.
INFO: Index clientNo selected for WHERE clause optimization.
INFO: Use of index clientNo for WHERE clause optimization cancelled.
INFO: Index clientNo selected for WHERE clause optimization.
INFO: Use of index clientNo for WHERE clause optimization cancelled.
INFO: Index procode selected for WHERE clause optimization.
```

将上面示例中的索引使用情况与下一个示例中所示的索引使用情况进行比较。这里为 *orders* 表的 *procode* 列生成索引，而不是为 *stock* 表生成索引。*orders* 表的客户编号索引 *clientno* 仍然可用，但其他所有索引都已被删除。请注意，*SQL* 优化器在执行此查询时只选择了客户编号索引。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
PROC SQL;
OPTIONS msglevel=I;

CREATE INDEX PROCODE ON BLUESKY.ORDERS(PROCODE);
CREATE INDEX clientno ON bluesky.orders(clientno);

TITLE1 'Above-average Orders by Client';

SELECT c.company, o.procode, o.invoice, s.title, s.yrpubl
FROM bluesky.stock s, bluesky.orders o, bluesky.client c
WHERE o.clientno = c.clientno and s.procode = o.procode
AND o.totsale > (SELECT mean(o1.totsale)
FROM bluesky.orders o1
WHERE o1.clientno=o.clientno
GROUP BY o1.clientno);
```

## SAS 日志：

```
968 TITLE1 'Above-average Orders by Client';
969

970 SELECT c.company, o.procode, o.invoice
971 FROM bluesky.stock s, bluesky.orders o, bluesky.client c
972 WHERE o.clientno = c.clientno and s.procode = o.procode
973 and o.totsale > (SELECT mean(o1.totsale)
974 FROM bluesky.orders o1
975 WHERE o1.clientno=o.clientno
976 GROUP BY o1.clientno);
INFO: Index clientNo selected for WHERE clause optimization.
INFO: Use of index clientNo for WHERE clause optimization cancelled.
INFO: Index clientNo selected for WHERE clause optimization.
INFO: Use of index clientNo for WHERE clause optimization cancelled.
INFO: Index clientNo selected for WHERE clause optimization.
INFO: Use of index clientNo for WHERE clause optimization cancelled.
INFO: Index clientNo selected for WHERE clause optimization.
INFO: Use of index clientNo for WHERE clause optimization cancelled.
INFO: Index clientNo selected for WHERE clause optimization.
INFO: Use of index clientNo for WHERE clause optimization cancelled.
INFO: Index clientNo selected for WHERE clause optimization.
INFO: Index clientNo selected for WHERE clause optimization.
```

**提示：** 如果查询构造得当，SQL 优化器会在索引能够提升性能时使用索引。在希望引导优化器使用特定索引的情况下，可以使用本章讨论的 IDXWHERE= 和 IDXNAME= 选项。

SQL 优化器可能会选择哈希连接而非索引连接来优化性能。使用哈希连接时，会将两个表中较小表的记录加载到索引缓存中，并生成哈希键。然后处理另一个表中的每一行，将连接变量的值与哈希键进行比较，以确定匹配记录在缓存中的位置。

下一个示例展示了一个从 orders、stock 和 client 表中提取数据的查询。为 client 表和 stock 表的产品代码（procode）和客户编号（clientno）列生成索引。这些表的新增和更改很少发生，因此比 orders 表更适合建立索引。在此示例中，优化器选择使用 stock 表的产品代码索引；执行计划中的 sqxjhsh 代码表明使用了哈希连接处理。

**提示：** 处理哈希连接时，会使用其中一个表来构建一组不同的值或哈希键，然后将另一个表与这些键进行匹配。哈希连接不使用与表关联的索引。

```
LIBNAME bluesky 'C:\mydata\bluesky bookstore';
PROC SQL _method;
OPTIONS msglevel = I;
CREATE INDEX procode ON bluesky.stock(procode);
CREATE INDEX clientno ON bluesky.client(clientno);
TITLE1 'Orders by Client';
SELECT c.company, o.procode, o.invoice, s.title, s.yrpubl
FROM bluesky.stock s, bluesky.orders o, bluesky.client c
WHERE o.clientno = c.clientno
AND s.procode = o.procode;
```

## SAS 日志：

```
NOTE: SQL execution methods chosen are:
sqxclct
sqxjhsh
sqxsrc( BLUESKY.ORDERS(alias = O) )
sqxsrc( BLUESKY.CLIENT(alias = C) )
sqxsrc( BLUESKY.STOCK(alias = S) )
```

**提示：** 连接表时，SQL 优化器还会评估是否使用合并连接。使用合并连接时，会对每个连接变量进行排序，并生成表中行的笛卡尔积。

## 子查询

当 WHERE 语句中包含子查询时，索引也能提升性能。处理这种形式的条件时，会将外部查询中表行的每个值与内部查询生成的单个值或一组值进行比较。当 SELECT 语句中包含子查询时，会先执行该子查询。然后将外部表中每行的列值与子查询返回的值进行比较。因此，外部查询表列上的索引不会影响性能。

**提示：** 在内部查询（而非外部查询）中使用的列上建立索引，可以提升整体性能。

下一个示例展示了如何使用子查询，将 orders 表中的产品代码（procode）与从 stock 表中选出的一组产品代码进行核对。请注意，orders 表的 procode 列上的索引并未用于优化此查询。相反，stock 列上的索引被用于提升内部查询的性能。

```sas
OPTIONS msglevel=I;
PROC SQL;

CREATE INDEX procode ON bluesky.orders(procode);
CREATE INDEX category ON bluesky.stock(category);
CREATE INDEX stock ON bluesky.stock(stock);

TITLE1 'Medicine and Science book orders';
TITLE2 'Stock on-hand between 1000 and 2000';

SELECT procode, ord_date, quantity
FROM bluesky.orders
WHERE procode in (SELECT procode
                  FROM bluesky.stock
                  WHERE category in ('medicine','science')
                  AND stock between 1000 and 2000);
```

SAS 日志：

```
INFO: Index STOCK selected for WHERE clause optimization.
```

下一个示例中的表以图形方式汇总了上一个示例中内部查询和外部查询检索到的行。首先执行内部查询，从 stock 表中检索出符合库存条件的 medicine 和 science 类别图书的三个产品代码。这些值被代入 WHERE 子句，然后检查 orders 表的每一行是否符合 WHERE 子句条件。在所示的示例行中，只有高亮显示的行会被选中。




### ORDERS 表：用于外层查询的示例行

| prodcode | ord_date | quantity |
|---|---|---|
| 300456 | 07FEB03 | 300 |
| 300680 | 06MAY03 | 150 |
| 400178 | 06MAY03 | 500 |
| 500120 | 06MAY03 | 600 |
| 200345 | 10NOV03 | 1400 |
| 300680 | 20OCT03 | 2900 |
| 400100 | 15MAR03 | 125 |
| 400128 | 11APR03 | 200 |
| 400100 | 11APR03 | 200 |

### STOCK 表：内层查询的结果

| prodcode | quantity |
|---|---|
| 400128 | 2000 |
| 400102 | 1000 |
| 100890 | 1000 |

如果 WHERE 子句中包含相关子查询，为与相关联引用进行比较的列建立索引可能会带来好处。对于相关子查询，子查询会针对外层查询的每一行的值进行评估。比较变量是子查询中的列，而常量值是外层查询列的值。因此，属于内层查询一部分的列应建立索引。SQL 优化器不会使用在外层查询表中相关列上建立的索引。

**提示：** 使用相关子查询时，重要的是为属于内层查询一部分的列建立索引，以确保性能得到优化。

下一个示例展示了一个包含相关子查询的查询。已为外层查询中使用的 stock 表的 stock 列建立索引。已为 orders 表的产品代码建立第二个索引，该表属于内层查询的一部分。注意，SQL 优化器已拒绝使用 stock 索引，而选择使用内层查询的 prodcode 索引。

```
OPTIONS msglevel=I;
PROC SQL;
   LIBNAME bluesky "C:\mydata\bluesky bookstore\";

   CREATE INDEX prodcode ON bluesky.orders(prodcode);
   CREATE INDEX stock ON bluesky.stock(stock);

   TITLE1 'Book stocks below average order quantities';

SELECT  prodcode, title, stock, yrpubl
FROM    bluesky.stock s
WHERE   s.stock < (SELECT mean(o.quantity)
                   FROM    bluesky.orders o
                   WHERE   s.prodcode = o.prodcode );
```

### SAS 日志摘录：

```
INFO: Index PRODCODE selected for WHERE clause optimization.
INFO: Use of index PRODCODE for WHERE clause optimization canceled.
INFO: Index PRODCODE selected for WHERE clause optimization.
INFO: Use of index PRODCODE for WHERE clause optimization canceled.
INFO: Index PRODCODE selected for WHERE clause optimization.
INFO: Use of index PRODCODE for WHERE clause optimization canceled.
INFO: Index PRODCODE selected for WHERE clause optimization.
INFO: Use of index PRODCODE for WHERE clause optimization canceled.
INFO: Index PRODCODE selected for WHERE clause optimization.
INFO: Use of index PRODCODE for WHERE clause optimization canceled.
INFO: Index PRODCODE selected for WHERE clause optimization.
INFO: Use of index PRODCODE for WHERE clause optimization canceled.
INFO: Index PRODCODE selected for WHERE clause optimization.
```

**提示：** 上述日志中显示的索引使用选择和取消重复了多次，因为 SQL 语句会针对内层查询的每次执行进行解析。日志中的最后一条记录显示选择了产品代码索引进行优化。对于相关子查询，每当外层查询中的相关值发生变化时，子查询就会执行一次。相关子查询在第 5 章“使用两个或多个表”中介绍。

下一个示例展示与上一个示例相同的查询，但此处建立索引的是 stock 表的产品代码列，而不是 orders 表的产品代码列。注意，SQL 优化器未选择使用新索引。用于删除 orders 表中索引的 DROP 语句将在本章后面详细讨论。

```
LIBNAME bluesky 'C:\\mydata\\bluesky bookstore\\';
PROC SQL;
OPTIONS msglevel=I;

DROP INDEX prodcode ON bluesky.orders;
CREATE INDEX prodcode ON bluesky.stock(prodcode);

TITLE1 'Book stocks below average order quantities';

SELECT  prodcode, title, stock, yrpubl
FROM    bluesky.stock s
WHERE   s.stock < (SELECT mean(o.quantity)
                   FROM    bluesky.orders o
                   WHERE   s.prodcode = o.prodcode );

QUIT;
```

### SAS 日志：

```
294  DROP INDEX prodcode ON bluesky.orders;
NOTE: Index PRODCODE has been dropped.

295  CREATE INDEX prodcode ON bluesky.stock(prodcode);
NOTE: Simple index PRODCODE has been defined.

296
297  TITLE1 'Book stocks below average order quantities';
298
299  SELECT prodcode, title, stock, yrpubl
300    FROM bluesky.stock s
301   WHERE s.stock < (SELECT mean(o.quantity)
302                     FROM bluesky.orders o
303                    WHERE s.prodcode = o.prodcode );
```

以下表格以图形化形式汇总了上一个示例中由内层查询和外层查询检索到的行。内层查询会针对外层查询中的每一行执行一次。当读取 stock 表的第二行时，prodcode 值 300456 会被传递给内层查询执行。从 orders 表中检索到三行，每行的数量都用于计算该产品代码的平均数量。当读取 stock 表的下一行时，prodcode 值会改变，内层查询会重新执行。

### STOCK 表：用于外层查询的示例行

| prodcode | title | stock | yrpubl |
|---|---|---|---|
| 300678 | Decorative Arts | 1500 | 1999 |
| 300456 | The Ultimate Philosophy | 100 | 1999 |
| 300289 | Democracy in America | 55 | 2003 |
| 300680 | The Underground Economy | 1000 | 2000 |
| 500120 | The Art of Computer Programming | 1600 | 1999 |
| 500127 | New User's Guide to Computers | 350 | 2003 |
| 500168 | Visual Basic for Beginners | 1000 | 2002 |
| 500238 | Start a Business Using a Computer | 1000 | 2002 |
| 500890 | Introduction to Computer Science | 100 | 2000 |

### ORDERS 表：内层查询选取的、用于计算 MEAN(QUANTITY) 的行

| prodcode | quantity |
|---|---|
| 300456 | 300 |
| 300456 | 50 |
| 300456 | 55 |

**提示：** 对于相关子查询，相关列始终会被隐式返回，以便与外层查询中相关列的当前值进行比较。

## 维护索引

索引与列值同步，因此如果列中的数据发生变化，就必须修改索引。更改包括修改一个或多个数据值、删除一行或添加新行。在每种情况下，都必须更新索引，以准确反映表列中的当前数据。索引维护会自动进行，并且会使用计算机资源。因此，需要谨慎选择用于索引的列，以确保整体性能最优。频繁更改的表不应建立索引，除非针对此类表的常见查询所带来的性能提升超过维护所需的资源。

对于已存在索引的表，索引更新可以延迟到所有新记录都添加到该表之后。当一个表中有多个已建索引的列时，这可以带来显著的性能提升。

**提示：** 使用 PROC APPEND 或 INSERT 语句的 `INSERT INTO <table-name> AS SELECT` 形式，可将索引更新延迟到所有新行都添加到表或数据集之后。新传入的数据会先排序，然后按顺序插入索引，从而降低处理负载。此处理选项仅适用于索引未与参照完整性约束关联的情况。

唯一索引由于其约束性质，会使用更多的额外资源。一旦创建了唯一索引，所有传入数据都必须遵守该约束施加的限制。每次向表中添加新数据行时，必须先检查索引，以确定新值是否已存在于表中。如果传入值是唯一的，则表和索引都会更新。

**提示：** 主键和外键会自动建立唯一索引。

如果在向表中添加行之后创建唯一索引、FOREIGN KEY 或 PRIMARY KEY 约束，SAS 将检查所有现有行，以确保所添加的约束未被违反。如果在表中发现重复值，SAS 将返回错误消息，并且不会创建索引。

**提示：** 无论更改来自 SQL 过程还是其他来源，SAS 系统都会为对表的所有修改维护索引。




如果索引列被重命名，索引也必须进行修改。简单索引的名称必须与其所基于的列的名称相匹配。因此，如果某个索引列被重命名，关联的简单索引也会被重命名。不过，复合索引可以赋予任意有效的 SAS 名称。如果复合索引中包含的某个列被重命名，该列的名称会在索引内更新，但索引名称保持不变。

如果与索引关联的表或列被删除，该索引也会被自动删除。也可以在不删除列或表的情况下删除索引。关于 DROP INDEX 语句的更多信息将在本章后面给出。

索引不会作为 SAS 库的单独成员存储，而是共同存储在单个索引文件中，该索引文件与数据集具有相同的名称。如果数据集名称更改，索引文件名也会更改。如果关联的数据集被删除，索引文件会被自动删除。

如果对与索引关联的表发出 DESCRIBE 语句，则会显示索引名称和列。下一个示例展示了从 SAS 日志中获取的 orders 表的 DESCRIBE 语句结果。请注意，报告中包含表和索引的 CREATE 语句。

## SAS 日志：

```sas
create table WORK.ORDERS( bufsize=8192 )
(
   prodCode char(6),
   ord_date num format=DATE. informat=DATE.,
   quantity num,
   totsale num,
   currency char(3),
   delCode char(3),
   clientNo num,
   invoice char(10)
);
create index CLIENTNO on WORK.ORDERS(clientNo);
create index ORDERX on WORK.ORDERS(ord_date,invoice,clientNo);
create index CLIENTX on WORK.ORDERS(clientNo,ord_date,invoice);
```

**提示：** work_orders 表是使用 CREATE orders AS (SELECT * from bluesky.orders) 语句创建的，这是本章前面介绍的一种 CREATE 语句形式。只有表结构和数据取自 bluesky.orders；bluesky.orders 表上的索引不会自动添加到新表中。如果查看下一个示例中的输出，你会发现上面显示的索引与 bluesky.orders 表关联的索引不匹配。work_orders 上的索引是在新表创建之后，通过发出 CREATE index 语句为该表生成的。

可以从其他来源获取有关索引的信息。SAS 字典表（在第 7 章“构建交互式应用程序”中有详细介绍）可以被查询以生成汇总报告。字典表的访问方式与 PROC SQL 中的其他视图和表相同。使用字典表的一个优点是可以交互式地生成自定义报告。SELECT 语句所访问的列和表的名称可以在执行 SELECT 语句时从字典表中检索。

在下一个示例中，查询 indexes 字典表以获取 Bluesky 库中所有索引的信息。示例中包含针对 indexes 视图发出的 DESCRIBE 语句输出的一部分，以供参考。这里不是仅查看 orders 表的索引，而是报告 Bluesky 库中所有索引的选定信息。请注意，每个列都有预定义的列标题和格式。在该查询中，已覆盖 memname 列的格式，以生成更紧凑的报告。

```sas
LIBNAME    bluesky "C:\\mydata\\bluesky bookstore\\";

DESCRIBE   table dictionary.indexes;
SELECT     memname format=$10., memtype, name, idxusage,
           indname
FROM       dictionary.indexes
WHERE      libname='BLUESKY'    ;
```

## SAS 日志：

```text
NOTE: SQL table DICTIONARY.INDEXES was created like:

create table DICTIONARY.INDEXES
   (
   libname char(8) label='Library Name',
   memname char(32) label='Member Name',
   memtype char(8) label='Member Type',
   name char(32) label='Column Name',
   idxusage char(9) label='Column Index Type',
   indxname char(32) label='Index Name',
   indxpos num label='Position of Column in Concatenated Key',
   nomiss char(3) label='Nomiss Option',
   unique char(3) label='Unique Option'
   );
```

| 成员名 | 成员类型 | 列名 | 列索引类型 | 索引名 |
|---|---|---|---|---|
| CLIENT | DATA | clientNo | SIMPLE | clientNo |
| ORDERPEND | DATA | ord_date | SIMPLE | ord_date |
| ORDERPEND | DATA | prodcode | COMPOSITE | prodinv_pk |
| ORDERPEND | DATA | invoice | COMPOSITE | prodinv_pk |

**提示：** 可以查询 SAS 字典表以生成自定义报告，其中包含有关库、表、索引和视图的详细信息或汇总信息。有关 SAS 字典表和视图的更多信息，请参见第 7 章“构建交互式应用程序”和附录 B“字典表说明”。

PROC CONTENTS 也可用于获取详细的表或库信息，包括有关索引的信息。下一个示例显示了针对 Bluesky 出版公司的 *orders* 表运行 CONTENTS 过程的结果。请注意，每个复合索引中的列按其在索引中出现的顺序列出。不过，与简单索引关联的列未指明，因为简单索引名称必须与列名匹配。

```sas
LIBNAME bluesky 'C:\\mydata\\bluesky bookstore\\';

PROC CONTENTS data=bluesky.orders;
RUN;
```

## SAS 日志：

CONTENTS 过程

数据集名  BLUESKY.ORDERS                                    观测数        0
成员类型  DATA                                               变量数           8
引擎  V9                                                       索引               6
创建时间  Friday, July 9, 2004 10:38:52 AM        观测长度  56
最后修改时间  Friday, July 9, 2004 10:38:56 AM   已删除观测数  0
保护                                                          压缩            NO
数据集类型                                                       已排序                NO
标签
数据表示  WINDOWS_32
编码  wlatin1 Western (Windows)

引擎/主机相关信息

数据集页大小                8192
数据集页数          2
第一数据页                   1
每页最大观测数                  145
第一数据页中的观测数            0
索引文件页大小              4096
索引文件页数        8
数据集修复次数        0
文件名        C:\mydata\bluesky bookstore\orders.sas7bdat
创建版本        9.0101M0
创建主机           XP_PRO

| 变量 | 类型 | 长度 | 格式 | 输入格式 |
|---|---|---|---|---|
| clientNo | Num | 8 | | |
| currency | Char | 3 | | |
| delCode | Char | 3 | | |
| invoice | Char | 10 | | |
| ord_date | Num | 8 | DATE. | DATE. |
| prodCode | Char | 6 | | |
| quantity | Num | 8 | | |
| totSale | Num | 8 | | |

## 索引及属性的字母顺序列表

| # | 索引 | 唯一值数量 | 变量 |
|---|---|---|---|
| 1 | clientNo | 0 | clientNo |
| 2 | clienttx | 0 | clientNo ord_date invoice |
| 3 | currency | 0 | currency |
| 4 | ord_date | 0 | ord_date |

**提示：** PROC CONTENTS 提供了有关表和视图的大量信息。它可以在单个步骤中对整个库运行，因此在生成项目或程序汇总文档时非常有用。

**注意：** 对于大型库，PROC CONTENTS 报告可能会生成数百页。请考虑使用字典表来生成汇总报告。有关字典表及其关联的 SASHELP 视图的信息，请参见第 7 章“构建交互式应用程序”和附录 B“字典表说明”。

最后，也可以使用 PROC DATASETS 语句查看 SAS 库的所有成员及关联索引。在下一个示例中，显示了 PROC DATASETS 语句以及为 bluesky 库生成到 SAS 日志的报告的一部分。请注意，在此报告中，不包含索引所基于的列等详细信息。

```sas
LIBNAME bluesky "C:\m\data\bluesky bookstore";
PROC DATASETS library=bluesky;
RUN;
```



**SAS 日志：**

```text
Directory

Libref          BLUESKY
Engine          V9
Physical Name   C:\mydata\bluesky bookstore
File Name       C:\mydata\bluesky bookstore


                Member     File
#  Name         Type       Size  Last Modified

1  ADDRESS      DATA       17408  11May04:11:15:52
2  ALLORDERS    VIEW       5120   09Jul04:13:08:14
3  ARTS         VIEW       5120   11May04:11:15:52
4  CLIENT       DATA       25600  09Jul04:13:08:19
   CLIENT       INDEX      9216   09Jul04:13:08:19
5  COMPANY      DATA       17408  11May04:11:15:54
6  CONTACTS     DATA       9216   09Jul04:13:05:50
7  CURRENCY     DATA       5120   02Jul04:16:25:03
```

**提示：** 报告索引和表信息有许多可用选项。我最常使用 DESCRIBE 语句，因为它提供简洁的摘要。我保留一个 SAS 文件，其中包含针对字典表的几个查询（例如前面“维护索引”部分中作为第二个示例展示的那个）。当我需要其他详细信息时，我会从该文件中选取。

## 修改表和视图

创建后，有几种选项可用于修改表。基于修改后的表构建的视图会反映对表所做的许多更改。当表被修改时，索引也会随之改变。

## ALTER 语句

ALTER 语句可用于修改现有表的结构。修改的性质由添加到语句中的子句决定。ADD 子句允许定义新的列或约束。MODIFY 子句用于更改现有列的属性，如格式或标签。还可以使用 DROP 子句从表中删除列和约束。

**提示：** ALTER 语句不能应用于 PROC SQL 视图，因为视图没有存储结构。如果您记得，视图存储了用于创建它的查询。如果视图中包含 USING 子句，则视图的 LIBNAME 语句也会被存储。

要修改视图的结构或嵌入的 LIBNAME 语句，必须删除视图并使用 CREATE 语句重新创建它。

**SAS/ACCESS 和 SQL 直通设施用户：** ALTER 语句仅在某些数据库中允许，并且通常仅在特定版本中可用。例如，ALTER 语句可用于 Oracle 8i 和 Oracle 9i，但在早期版本中不可用。ALTER 语句中的许多子句也仅限于特定数据库。请参阅您的数据库文档以确认是否可以使用特定子句。

**注意：** 您必须在 RDBMS 中具有适当权限才能修改表。

通用形式：

```text
    ALTER TABLE        table-name
    <ADD CONSTRAINT    constraint-name constraint>
    <DROP CONSTRAINT   constraint-name>
    );
```

使用 CREATE TABLE 语句中前面章节讨论的表外完整性约束指定语法，可以使用相同的语法从现有表中删除或添加约束。

**SAS/ACCESS 和 SQL 直通设施用户：** 当从表中删除 FOREIGN KEY 或 PRIMARY KEY 约束时，DB2 用户的 DROP 子句语法会略有变化：

```text
    ALTER TABLE table-name
    DROP FOREIGN KEY constraint-name;
    ALTER TABLE table-name
    DROP PRIMARY KEY;
```

如果向现有表中的列添加完整性约束，则会检查所有当前数据值，以确保没有违反约束。下一个示例中的 ALTER 语句试图向*orders*表的产品代码列添加 UNIQUE 约束。由于表中每本书都有几个订单（由产品代码标识），因此无法将该列应用 UNIQUE 约束。示例中包含了在 SAS 日志中报告的错误信息。

```sas
LIBNAME bluesky "C:\\mydata\\bluesky bookstore\\";

ALTER TABLE BLUESKY.ORDERS
   ADD constraint prod_unique UNIQUE(prodcode);
```

**SAS 日志：**

```text
ERROR: Duplicate values not allowed on index prodCode for file ORDERS.
```

如果删除现有约束，则与该约束关联的所有索引也会被消除。在 UNIQUE 约束之后的第二个示例中，从*newstock*表的产品代码（prodcode）列中移除了 UNIQUE 约束。下一个示例显示了在 ALTER 语句之前与*newstock*表关联的索引。在约束被删除后运行的相同报告包含在第二个示例中。从*indexes*字典表中提取的报告确认，当约束被删除时，与产品代码列关联的唯一约束索引也被删除了。

**提示：** DESCRIBE、PROC CONTENTS 和 PROC DATASETS 都将提供有关索引、约束和约束名称的信息。前面示例中使用的字典表*indexes*提供了有选择性地报告一个或多个表的索引信息的能力。还有两个新出现在 SAS 版本 9 中的字典表提供约束信息：`constraint_column_usage` 和 `constraint_table_usage`。有关字典表的更多信息可以在第 7 章“构建交互式应用程序”和附录 B“字典表描述”中找到。

```sas
CREATE table newstock
   (isbn          char(13) primary key,
    title         char(50),
    auth_fst      char(10),
    auth_lst      char(15),
    category      char(20),
    reprint       char(1) references work.newreprint
                  on update cascade on delete set null
                  message="Violates Foreign Key - check reprint
                  value. "
                  msgtype=user,
    stock         num  check ((yrpubl > 1990 and stock >=25)
                  or (yrpubl <= 1990 and stock >=10)),
    yrpubl    num check(yrpubl > 1900),
    procode   char(6) unique,
    price     num not null
);
```

```sql
SELECT memname format=$10., memtype, name, idxusage, idxname
FROM   dictionary.indexes
WHERE  memname='NEWSTOCK' and libname='WORK';
```

| 成员名称 | 成员类型 | 列名称 | 列索引类型 | 索引名称 |
|---|---|---|---|---|
| NEWSTOCK | DATA | procode | SIMPLE | PROCODE |
| NEWSTOCK | DATA | reprint | SIMPLE | REPRINT |
| NEWSTOCK | DATA | isbn | SIMPLE | ISBN |

```sql
ALTER table newstock
  drop constraint _UN0001_;
```

```sql
SELECT memname format=$10., memtype, name, idxusage, idxname
FROM dictionary.indexes
WHERE memname='NEWSTOCK' and libname='WORK' ;
```

| 成员名称 | 成员类型 | 列名称 | 列索引类型 | 索引名称 |
|---|---|---|---|---|
| NEWSTOCK | DATA | reprint | SIMPLE | REPRINT |
| NEWSTOCK | DATA | isbn | SIMPLE | ISBN |

**提示：** 约束 `_UN0001_` 是使用 CREATE TABLE 语句上的内联约束规范添加到*newstock*表中的。只有使用 CREATE TABLE 语句上的表外约束规范添加的约束，或使用 ALTER 语句添加的约束，才能被分配描述性名称。

## 删除与约束关联的列

如果已为列定义了完整性约束，则无法先不删除约束就从表中删除该列。如果列是复合 PRIMARY KEY 约束的一部分，则必须消除或修改 PRIMARY KEY 约束，以便不再引用标记为删除的列。

在下一个示例中，发出了一系列 ALTER 语句来说明删除与约束关联的列所需的步骤。包含该表的 DESCRIBE 语句以及该语句生成的输出以供参考。第一个 ALTER 语句因与 exchrate 列关联的检查约束而失败。只有在首先使用 ALTER 语句删除约束后，才能删除该列。

```sql
CREATE table currency
    (CURRENCY char(3),
     CUR_DATE num format=DATE. informat=DATE.,
     EXCHRATE num,
     CONSTRAINT pk_currency PRIMARY KEY(currency, cur_date),
     CONSTRAINT exch_ck CHECK(exchrate > 0)
    );

ALTER TABLE currency
    DROP exchrate;

ALTER TABLE currency
    DROP constraint exch_ck;

ALTER TABLE currency
    DROP exchrate;
```

**SAS 日志：**

```text
90    ALTER TABLE currency
91        DROP exchrate;
ERROR: The column named EXCHRATE cannot be dropped because it
        participates in an integrity constraint named exch_ck.
NOTE:  Only a column that doesn't participate in any integrity
       constraint can be dropped.

92    ALTER TABLE currency
93        DROP constraint exch_ck;
NOTE: Integrity constraint exch_ck deleted.
NOTE: Table WORK.CURRENCY has been modified, with 3 columns.
94
95    ALTER TABLE currency
96        DROP exchrate;
NOTE: Table WORK.CURRENCY has been modified, with 2 columns.
```





**提示：** 注意，错误消息并未指明 *exch_ck* 所定义的完整性约束的类型。在定义非内联约束（out-of-line constraint）时可以指定一个有意义的约束名，这样更便于理解错误消息。在本例中，在约束名后加上 CK 有助于在错误消息中将其识别为检查约束（check constraint）。

在为某个表定义了外键之后，删除这些约束的先后顺序就变得重要了。外键在不同表的列之间建立起关系或依赖。必须先删除子表中的 FOREIGN KEY 约束，然后才能删除 FOREIGN KEY 约束所引用的父表（或引用表）中的 PRIMARY KEY 约束。

在下一个示例中，*newstock* 表的 reprint 列依赖于 *newreprint* 表的 reprint 列中的值。*newstock* 表的 reprint 列上定义了一个外键约束，将其与 *newreprint* 表的主键关联起来。

**提示：** 关于如何创建并填充此类关联表的一些思路，请参阅本章末尾的示例。

表：NEWSTOCK（子表）

| isbn | reprint |
|---|---|
| 1-7890-2878-7 | C |
|  | ▲ |
|  | FOREIGN KEY |

表：NEWREPRINT（父表）

| reprint | cutoff |
|---|---|
| C | 50 |
| ▲ |  |

**提示：** 只有当某个表的主键约束没有被另一个表中的外键约束引用时，才能从该表中移除它。在发出删除主键的 ALTER 语句之前，请先删除所有引用该主键的外键约束。

在下表中，发出了 ALTER 语句以删除 *newreprint* 表中的主键。然而，SAS 日志报告了一个错误，因为该主键被 *newstock* 表中的一个 FOREIGN KEY 约束所引用。

```
ALTER table newreprint
  DROP constraint _PK0001_;
```

SAS 日志：

```
NOTE: SQL table WORK.NEWREPRINT was created like:

create table WORK.NEWREPRINT( bufsize=4096 )
(
    reprint char(1),
    cutoff num
);
create unique index reprint on WORK.NEWREPRINT(reprint);

        -----Alphabetic List of Integrity Constraints-----

On                          Integrity                                         On
#   Constraint   Type       Variables   Reference   Delete
Update

1 _PK0001_ Primary Key reprint
  _FK0001_ Referential reprint   WORK.NEWSTOCK Set Null Cascade
8381 ALTER table newreprint
8382   DROP constraint _PK0001_;
ERROR: Unable to delete primary key _PK0001_. It is referenced by one
       or more foreign keys. The foreign key(s) must be deleted
       first.
```

必须先发出删除 FOREIGN KEY 约束的 ALTER 语句，然后才能删除 reprint 表中的 PRIMARY KEY 约束。下一示例中给出了按正确顺序排列所需的 SQL 语句。

```
ALTER table newstock
  DROP constraint _FK0001_;

ALTER table newreprint
  DROP constraint _PK0001_;
```

SAS 日志：

```
1293  PROC SQL;
1294  ALTER table newstock
1295    DROP constraint _FK0001_;
NOTE: Integrity constraint _FK0001_ deleted.
NOTE: Table WORK.NEWSTOCK has been modified, with 10 columns.
1296
1297  ALTER table newreprint
1298    DROP constraint _PK0001_;
NOTE: Integrity constraint _PK0001_ deleted.
NOTE: Table WORK.NEWREPRINT has been modified, with 2 columns.
```

**提示：** DESCRIBE 语句能提供有关约束的宝贵信息，在尝试删除约束时它可以省去许多麻烦。请记住，FOREIGN KEY 约束把两个表连接在一起；一个表中该列的值会影响另一个表。除非数据完整性至关重要，否则最好避免创建外键，因为它们会使表的维护变得复杂。

## ADD 子句

*一般形式：*

```
ALTER    TABLE <libref.>table-name
ADD      column-name          data type <column modifier>
         <, column-name data type <column modifier> ...>;
```

在表创建之后，可以使用 ALTER 语句的 ADD 子句向表中添加额外的列。对于表中当前已有的每一行，新列中会插入一个缺失值或空值。ADD 子句中的列名、数据类型和列修饰符遵循与 CREATE TABLE 语句中所述相同的规范和规则。

下一个示例说明如何使用 ALTER 语句在 Bluesky Publishing Company 的 *reprint* 表中添加一个新列。SAS 日志报告了表的成功修改。DESCRIBE 语句提供了有关 *reprint* 表新结构的更多信息。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

ALTER table bluesky.reprint
  ADD maximum numeric LABEL = 'MAX';

DESCRIBE table bluesky.reprint;
```

SAS 日志：

```
NOTE: SQL table BLUESKY.REPRINT was created like:

create table BLUESKY.REPRINT( bufsize=8192 )
(
   REPRINT char(1),
   CUTOFF num,
   MAXIMUM num label='MAX'
);
```

如果我们查看下一示例中所示的 *reprint* 表所存储的数据，会发现新的 maximum 列是空的。可以使用 UPDATE 语句来更改一行或多行中的缺失值。本章后面将讨论 UPDATE 语句。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT    *
FROM bluesky.reprint;
```

| REPRINT | CUTOFF | MAX |
|---|---|---|
| A | 0 | . |
| B | 10 | . |
| C | 50 | . |
| D | 100 | . |
| E | 500 | . |
| F | 1000 | . |

重要的是要记住，添加列可能会影响为该表建立的视图。如果视图是按名称引用每一列的，那么新列不会自动添加到视图中。然而，如果视图是在 SELECT 子句中使用星号（*）创建的，那么下次访问该视图时就会包含新列。

**提示：** 如果你预计表的结构会频繁变动，尽可能在基于该表创建视图的 SELECT 子句中使用星号（*）选项。

### MODIFY 子句

*一般形式：*

```
ALTER       TABLE <libref.>table-name
MODIFY      column-name data type <column modifier>
            <, column-name data type <column modifier> ...> ;
```

通过 ALTER TABLE 语句的 MODIFY 子句可以修改列的多项特性。这些特性包括现有列的长度、输入格式（informat）、输出格式（format）和标签（label）。此外，还可以调整字符列的宽度。MODIFY 子句也可以应用于约束。

**注意：** 列的数据类型不能更改，只能通过删除并重新创建该列来实现。如果你的查询中经常包含用于更改列数据类型的 INPUT 和 PUT 语句，你可能想考虑更改该列的数据类型，因为转换过程（INPUT/PUT）可能会拖慢处理速度。

有关修改现有列数据类型的一种建议做法，请参阅关于 UPDATE 子句的那一节。

**提示：** 列名不能通过 ALTER TABLE 语句更改。RENAME= 数据集选项用于在 DATA 步中实现这一更改。也可以使用 PROC DATASETS。虽然 RENAME= 选项可以添加到 SELECT 子句中，但它的行为类似于别名，即它仅在 SELECT 语句执行期间临时重命名该列。

如果将包含字符数据的列的宽度改为更小的值，那么表中该列所存储的值会被截断。如果增加该列的宽度，则会在该列存储的字符值后添加空格，将当前值扩展到新的长度。

然而，数值数据类型的列的行为则不同。虽然可以发出 ALTER 语句来更改宽度或小数位数，但存储空间并不会改变。除非在创建表时指定了 LENGTH 修饰符，否则数值总是以最大可用精度和 8 字节的长度存储。如果为列分配的存储空间不足，精度可能会丢失。

在紧随其后的第二个示例中，Bluesky Publishing 的客户表被修改，将 phone 列的长度从 25 缩减为 10。指定为数值数据类型的 clientno 列也被修改，将其宽度缩减为 3。作为参考，请参见紧随其后的第一个示例。这里在修改表之前给出了表的描述和表的内容。

```
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

DESCRIBE TABLE BLUESKY.CLIENT;
SELECT clientno, phone
FROM bluesky.client;
```

SAS 日志：

```
NOTE: SQL table BLUESKY.CLIENT was created like:

create table BLUESKY.CLIENT( bufsize=8192 )
(
   CLIENTNO  num,
   COMPANY   char(25),
   CONT_FST  char(10),
   CONT_LST  char(15),
   DEPT      char(25),
   PHONE     char(25),
   FAX       char(25)
);
```




### SAS 输出：

| clientNo | phone |
|---|---|
| 1001 | 512-495-4370 |
| 2010 | 312-756-7890 |
| 3007 | 01223-568568 |
| 4008 | 874-2339 |
| 5005 | 61-8-8303-4402 |
| 6090 | 49-30-8252573 |
| 7008 | 33-14-362-1899 |
| 8003 | 604-261-3612 |

请注意在下一个示例中，phone 列的内容被截断以适应新的长度。然而，客户编号保持不变。虽然新的表描述中包含了修改后的 phone 列长度，但 clientno 列的值并未被截断为长度 3。

```sql
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

ALTER TABLE BLUESKY.CLIENT
  MODIFY phone char(10);

ALTER table bluesky.client
  MODIFY clientno num(3);

DESCRIBE table bluesky.client;

SELECT clientno, phone
FROM bluesky.client;
```

### SAS 日志：

```text
NOTE: SQL table BLUESKY.CLIENT was created like:

create table BLUESKY.CLIENT( bufsize=8192 )
  (
    CLIENTNO num,
    COMPANY  char(25),
    CONT_FST char(10),
    CONT_LST char(15),
    DEPT     char(25),
    PHONE    char(10),
    FAX      char(25)
  );
```

### SAS 输出：

| clientNo | phone |
|---|---|
| 1001 | 512-495-43 |
| 2010 | 312-756-78 |
| 3007 | 01223-5685 |
| 4008 | 874-2339 |
| 5005 | 61-8-8303- |
| 6090 | 49-30-8252 |
| 7008 | 33-14-362- |
| 8003 | 604-261-36 |

**提示：** 默认情况下，数值变量被分配为 8 字节的长度，以允许 16 位十进制数的最大精度。减少数值列的长度会减少其存储空间，进而可能 adversely affect（不利影响）列中数据值的精度。

在下一个示例中，尝试将 phone 列的宽度恢复为其原始大小。尽管 DESCRIBE 语句的输出确认 phone 列现在的长度为 25 个字符，但列中的电话号码仍保持在截断后的 10 个字符长度。

```sql
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

ALTER table bluesky.client
  MODIFY phone char(25);

DESCRIBE bluesky.client;
SELECT clientno, phone
FROM bluesky.client;
```

### SAS 日志：

```text
create table BLUESKY.CLIENT( bufsize=12288 )
(
  clientNo num,
  company char(25),
  cont_fst char(10),
  cont_lst char(15),
  dept char(25),
  phone char(25),
  fax char(25)
);
```

### SAS 输出：

| clientNo | phone |
| --- | --- |
| 1001 | 512-495-43 |
| 2010 | 312-756-78 |
| 3007 | 01223-5685 |
| 4008 | 874-2339 |
| 5005 | 61-8-8303- |
| 6090 | 49-30-8252 |
| 7008 | 33-14-362- |
| 8003 | 604-261-36 |

**提示：** 修改字符数据列的长度时要小心。如果您设置的列长度小于列中数据所含的长度，数据将被截断且无法恢复。

如果列被修改，索引将自动更新。例如，如果列中所有值都因列长度的缩短而被截断，那么索引将被更新以包含新的截断值。

### DROP 子句

- **通用形式：**

```sql
ALTER    TABLE <libref>.table-name
DROP     column-name <, column-name ...>;
```

DROP 语句可以同时将删除列的内容并将其从表结构中移除。

**SAS/ACCESS 和 SQL Pass-Through Facility 用户：** 在某些数据库中，您不能删除包含值的列。在删除列本身之前，必须删除列内的值。

在下一个示例中，基于现有的 Bluesky *orders* 表创建了一个新表，用于存储 2004 年期间接收的订单。在这个示例中，我们希望新表具有与原始 *orders* 表相同的表结构和数据，但不包含配送信息。实现此任务的一种方法是使用原始表的所有列和数据生成一个新表，然后删除不需要的列。

```sql
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

CREATE  table bluesky.ord2004 AS
   (SELECT *
    FROM   bluesky.orders
    WHERE  year(ord_date) = 2004);

ALTER  table bluesky.ord2004
   DROP  delcode;
```

或者，CREATE TABLE 语句的 SELECT 子句可以列出所有所需的列，如下一个示例中创建 *ord2004* 时所示。

```sql
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

CREATE  table bluesky.ord2004 AS
   SELECT  prodcode, ord_date, quantity, totsale,
           currency, clientno, invoice
   FROM    bluesky.orders
   WHERE   year(ord_date) = 2004;
```

请仔细考虑删除表中列的影响。当删除一个列时，建立在该列上的所有索引也将被删除。这包括复合索引。

在下一个示例中，在新的 ord2004 表的 invoice 和 prodcode 列上构建了一个复合索引。然后，修改该表以删除 invoice 列及其数据。针对该表发出的 DESCRIBE 语句确认 invoice 列不再是表的一部分。请注意，新创建的索引也不存在，尽管 SAS 日志中并未出现关于其删除的消息。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore";

CREATE INDEX invprod on bluesky.ord2004(invoice,prodcode);

ALTER    table bluesky.ord2004
   DROP   invoice;

DESCRIBE table bluesky.ord2004;
```

### SAS 日志：

```text
1031  CREATE INDEX invprod ON bluesky.ord2004(invoice,prodcode);
NOTE: Composite index invprod has been defined.
1032
1033  ALTER    table bluesky.ord2004
1034  DROP     invoice;
NOTE: Table BLUESKY.ORD2004 has been modified, with 6 columns.
1035
1036  DESCRIBE table bluesky.ord2004;
NOTE: SQL table BLUESKY.ORD2004 was created like:

create table BLUESKY.ORD2004( bufsize=8192 )
  (
    prodCode char(6),
    ord_date num format=DATE. informat=DATE.,
    quantity num,
    totsale     num,
    currency char(3),
    clientNo num
  );
```

**提示：** 基于被删除列的简单索引和复合索引会被自动删除，即使在设置了 OPTIONS MSGLEVEL=I 的情况下，SAS 日志中也不会报告消息。

删除列也可能影响视图。如果在 WHERE 或 HAVING 子句条件或 SELECT 子句中引用了被删除列的视图将变为无效。如果 SELECT 子句使用星号引用表中的所有列，则视图不会受到影响。

考虑下一个示例。这里在从该表中消除 currency 列之前，基于 orders 表的列构建了一个视图。当查询该视图时，错误消息会报告到 SAS 日志，并且 SELECT 语句不会被处理。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

CREATE view view2004 AS
   (SELECT prodcode, ord_date, clientno, totsale, currency
    FROM   bluesky.orders
    WHERE  year(ord_date)=2004);

ALTER table bluesky.orders
   DROP currency;

DESCRIBE view view2004;

SELECT *
FROM view2004;
```

### SAS 日志：

```text
1054  CREATE view view2004 AS
1055    (SELECT prodcode, ord_date, clientno, totsale, currency
1056     FROM   bluesky.orders
1057     WHERE  year(ord_date)=2004);
NOTE: SQL view WORK.VIEW2004 has been defined.
1058
1059  ALTER table bluesky.orders
1060    DROP currency;
NOTE: Table BLUESKY.ORDERS has been modified, with 7 columns.
1061
1062  describe view view2004;
NOTE: SQL view WORK.VIEW2004 is defined as:

      select prodcode, ord_date, clientno, totsale, currency
      from BLUESKY.ORDERS
      where YEAR(ord_date)=2004;

1063
1064  SELECT *
1065  FROM view2004;
ERROR: The following columns were not found in the contributing tables:
currency.
```

**提示：** 如果创建视图时包含的列之一随后被删除，则无法重建或查询该视图。使用 SELECT * 而不是列出每个列来创建视图，以避免在底层表结构被修改时产生无效视图。

## INSERT 语句

INSERT 语句用于向表中插入一行或多行新记录。除非表中存在 PRIMARY KEY、FOREIGN KEY 或 NOT NULL 约束，否则可以添加带有或不带一个或多个列数据的新行。稍后可以使用 UPDATE 语句来更改 null 或缺失值。

传入的数据必须满足为表列定义的约束中规定的条件。如果列存在唯一约束或索引，则传入的数据值不得已存储在该列中。除非列是主键，否则允许为已创建唯一索引或约束的列存储单个 null 或缺失值。PRIMARY KEY 约束既强制唯一性，又防止向作为键的一部分的列中添加 null 值。

**提示：** 唯一约束或索引允许在列中存储单个 null 或缺失值。然而，NOT NULL 约束阻止列甚至存储单个 null 或缺失值。这两个约束可以组合在一个列中；或者，NOT NULL 约束和唯一索引可以放置在单个列上。

施加在一个或多个表列上的 PRIMARY KEY 约束阻止向这些列中插入 null 或缺失值，因为它结合了 NOT NULL 和 UNIQUE 约束。

INSERT 语句有两种形式。第一种形式允许将特定值插入表中的单个新行。第二种形式添加一行或多行新数据，数据选自现有表。

**提示：** 一个常见的错误是使用 INSERT 语句向表中已经存在的一行或多行中的列添加值。SAS 不会报告错误消息，而只是使用 INSERT 语句中指定的值在表中创建一个新行。下一节中介绍的 UPDATE 语句用于向现有行添加新数据。



## 插入单个新行

一般形式：

```
INSERT INTO 表名 [列1, 列2 ...]
VALUES      (值1, 值2...)
<VALUES...>;
```

此形式的 INSERT 语句向现有表添加一个或多个新的数据值行。VALUES 关键字后括号内包含的数据值将被添加到对应新行的各列中。

## 指南

- 每个 VALUES 子句为表中的单个新行提供数据。
- 除非在表名后的括号中列出列，否则 VALUES 子句必须包含表中每列的值，且值的顺序须与表中列的顺序一致。可发出 DESCRIBE 语句以确定表内的列顺序。
- 如果在表名后的括号中包含一个或多个列，则值仅插入到指定的列中。VALUES 关键字后括号中的值按顺序插入到所列出的每个列中，其他所有列则填入空值。
- 字符值必须用引号括起来。
- 日期值必须遵循 SAS 日期格式指南。
- 字符型定义列的空值用一对引号或引号内的空白表示。可通过 MISSING 语句指定替代字符。
- 数值型定义列的缺失值用句点表示。可通过 SAS MISSING 语句指定替代字符。

INSERT 语句不适合使用流内记录图像来填充表。下一个示例展示了一条 PROC SQL 建表语句，随后插入了 2 行。请将该 PROC SQL 语句与下面第二个示例中的 SAS DATA 步示例进行比较。

请注意，PROC SQL 的 INSERT 语句需要一个 VALUES 关键字，并且完整记录必须括在一组括号内。此外，所有字符变量都必须用引号括起来。由于大多数导入的文件充其量仅包含字段之间的分隔符，INSERT 语句所要求的额外语法可能会显著增加数据导入的工作量。SAS DATA 步不需要在数据中任何额外的语法或关键字。它提供了数据文件中常见的一系列分隔符和其他格式选项。

**提示：** 在以下示例中，PROC SQL 和 DATA 步用于在 SAS WORK 库中创建同名 *customer* 的相同表或数据集。

```
PROC SQL;
CREATE table customer
     (name char(25),
      address char(20),
      city char(10),
      phone num);

INSERT into customer
     VALUES ('John Smith', '123 West Link Road', 'Seattle',2068701453)
     VALUES('Jane Doe','999 Garden Boulevard','Miami',8134209143);

QUIT;
```

```
DATA customer;
   infile cards DLM = ',' DSD;
        Input name : $25.
              Address : $20.
              City : $10.
              phone
              ;
cards;
John Smith, 123 West Link Road, Seattle, 2068701453
Jane Doe, 999 Garden Boulevard, Miami, 8134209143
;
RUN;
```

使用 PROC SQL INSERT 语句时，缺失值可能会带来一些困难。请注意，在下一个示例中，第一条记录缺失的地址需要一组引号，而第二条记录中缺失的电话号码用句点表示。

```
CREATE table customer
     (name char(25),
      address char(20),
      city char(10),
      phone num);

INSERT into customer
VALUES ('John Smith','','Seattle',2068701453)
VALUES ('Jane Doe','999 Garden Boulevard','Miami',.);
```

下一个示例展示了一种替代形式，允许您指定要插入的变量或列。

```
CREATE table customer
( name char(25),
address char(20),
city char(10),
phone num);

INSERT into customer
SET name='John Smith', city='Seattle', phone=2068701453
SET name='Jane Doe', address='999 Garden Boulevard',
city='Miami';
```

SAS DATA 步处理缺失值更为方便；只需一个空格和一个逗号分隔符即可表示缺失值，如下一个示例所示。由于这是来自电子表格等其他来源的典型输出，DATA 步提供了更大的灵活性。SAS INPUT 语句还允许命名输入，如下方第二个示例所示。

```
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';
```

```
DATA customer;
Infile cards DSD DLM=',', MISSOVER;
Input name : $25.
Address : $20.
City : $10.
phone
;
cards;
John Smith, , Seattle, 2068701453
Jane Doe, 999 Garden Boulevard, Miami,
;
RUN;
```

```
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';
```

```
DATA customer;
    Input name= $25.
       Address= $20.
       City= $10.
       phone =
        ;
cards;
name=John Smith, city=Seattle phone=2068701453
name=Jane Doe address=999 Garden Boulevard city=Miami
       ;
RUN;
```

无论使用 DATA 步还是 INSERT 语句，当向表中插入新行时，表上的所有索引都会被更新。如果存在唯一索引或主键，在添加该行之前，会将传入的数据与该列中的所有其他值进行检查。

下一个示例包含几条用于向蓝天出版公司客户端 7008 的 `orders` 表中添加三条新条目的 INSERT 语句。示例中还包括 DESCRIBE 语句及其输出以供参考。第一条 INSERT 语句中的数量和交付代码缺失，而第二条和第三条语句中所有列都分配了值。

**提示：** 针对视图发出的 INSERT 语句会向底层表添加行，并且必须满足这些表中施加的所有约束。

与 INSERT 语句相关的消息将写入 SAS 日志。虽然前两条 INSERT 语句成功执行，但第三条失败了。表中存在一个针对订单日期、产品代码和发票号的唯一复合索引。第三条 INSERT 语句试图为这些列输入与上一条 INSERT 语句相同的值。这两条语句的订单日期均为 2004 年 11 月 23 日，产品代码为 300678，发票号为 041123-02。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

CREATE UNIQUE INDEX ordprodc on
bluesky.orders(ord_date, productcode, invoice);
CREATE INDEX clientno on bluesky.orders(clientno);
CREATE INDEX ord_date on bluesky.orders(ord_date);

DESCRIBE table bluesky.orders;

INSERT into bluesky.orders
VALUES('508990','23Nov2004'D,.,13000,'EUR','','7008','041123-01');

INSERT into bluesky.orders
VALUES('300678','23Nov2004'D,300,7000,'EUR','UPS',7008,'041123-02');

INSERT into bluesky.orders (prodcode, ord_date, invoice)
VALUES('300678','23Nov2004'D,'041123-02');
```

## SAS 日志：

```
1984
1985  INSERT into bluesky.orders
1986  VALUES('500890','23Nov2004'D,,13000,'FRF','',7008,'041123-01');
NOTE: 1 row was inserted into BLUESKY.ORDERS.

1987
1988  INSERT into bluesky.orders
1989  VALUES('300678','23Nov2004'D,300,7000,'FRF','UPS',7008,'041123-02');
NOTE: 1 row was inserted into BLUESKY.ORDERS.

1990
1991  INSERT into bluesky.orders (prodcode, ord_date, invoice)
1992  VALUES('300678','23Nov2004'D,'041123-02');
ERROR: Duplicate values not allowed on index ORDROD for file ORDERS.
NOTE: This insert failed while attempting to add data from VALUES
      clause 1 to the data set.
NOTE: Deleting the successful inserts before error noted above to
      restore table to a consistent state.
```

**提示：** 如果任何传入数据遇到问题，该行所有数据都将被删除，新行将从表中移除。日志中会写入一条关于该操作的消息。上述 SAS 日志中提到的成功插入指的是在针对索引检查之前，已插入到当前行列中的数据。

要确认 *orders* 表中已添加新条目，必须发出 SELECT 语句。下一个示例包含该查询以及客户端 7008 所有订单的结果报告。

```
LIBNAME  bluesky  "c:\mydata\bluesky bookstore\";
SELECT  *
FROM    bluesky.orders
WHERE   clientno = 7008;
```




| 产品代码 | 订单日期 | 数量 | 总销售额 | 货币 | 发货代码 | 客户编号 | 发票 |
|---|---|---|---|---|---|---|---|
| 400128 | 11APR03 | 200 | 6800 | EUR | UPS | 7008 | 030411-01 |
| 100145 | 10MAR04 | 180 | 11700 | EUR | EXP | 7008 | 040310-01 |
| 600489 | 12APR04 | 25 | 137.5 | EUR | EX | 7008 | 040412-03 |
| 500116 | 23JUL04 | 400 | 13600 | EUR | EXP | 7008 | 040323-04 |
| 500890 | 23NOV04 | | 13000 | EUR | UPS | 7008 | 041123-01 |
| 300678 | 23NOV04 | 300 | 7000 | EUR | UPS | 7008 | 041123-02 |

对 INSERT 语句而言，UNDO_POLICY=REQUIRED 选项处于生效状态，以确保部分成功的 INSERT 语句不会在表中插入不完整的行。当 INSERT 语句中遇到错误时，所有已成功的数据都会从表中回滚或删除。

如果我们尝试在单个 INSERT 语句中插入所有行，UNDO_POLICY 选项会导致不同的结果。在前面的示例中，三条 INSERT 语句中有两条成功。然而，在下一个示例中，没有插入任何行，因为所有行都属于同一个 INSERT 语句。当第三个 VALUES 子句中遇到错误时，前两个 VALUES 子句成功插入的所有数据都会被回滚。

> **提示：** 在前面的示例中，第三条 INSERT 语句指定 VALUES 子句仅为 ORDERS 表中的三列定义了值。在本例中，必须在 VALUES 子句中为该行包含缺失的值，才能纠正错误。

```sql
LIBNAME bluesky 'c:\mydata\bluesky bookstore\';
INSERT into bluesky.orders
VALUES('500890','23Nov2004'D,,13000,'EUR','','7008','041123-01')
VALUES('300678','23Nov2004'D,300,7000,'EUR','UPS',7008,'041123-02')
VALUES('300678','23Nov2004'D,'041123-02');

SELECT *
FROM bluesky.orders
WHERE clientno=7008;
```

SAS 日志：

```
13788 PROC SQL;
13789    INSERT into blueSky_orders
13790    VALUES ('500890', '23Nov2004'D, , ,13000, 'EUR', '', '7008', '041123-01')
13791    VALUES ('300678', '23Nov2004'D, 300, 7000, 'EUR', 'UPS', '7008', '041123-02')
13792    VALUES ('300678', '23Nov2004'D, '041123-02');
13793    ERROR: VALUES clause 3 attempts to insert fewer columns than specified
         after the INSERT table name.
         ERROR: Value 3 of VALUES clause 3 does not match the data type of the
         corresponding column in the object-item list (in the SELECT
         clause).
```

| 产品代码 | 订单日期 | 数量 | 总销售额 | 货币 | 发货代码 | 客户编号 | 发票 |
|---|---|---|---|---|---|---|---|
| 400128 | 11APR03 | 200 | 6800 | EUR | UPS | 7008 | 030411-01 |
| 100145 | 10MAR04 | 180 | 11700 | EUR | EXP | 7008 | 040310-01 |
| 600489 | 12APR04 | 25 | 137.5 | EUR | EX | 7008 | 040412-03 |
| 500116 | 23JUL04 | 400 | 13600 | EUR | EXP | 7008 | 040323-04 |

**提示：** 如果 `INSERT` 语句试图向表中插入多行并且遇到错误，则所有成功的插入都会被删除或回滚。在本例中，现有 *stock* 表中的所有行将作为单个 `INSERT` 语句的一部分插入到 *newstock* 表中。因此，只要遇到一个有问题数据值，就不会插入任何行。

如果为表定义了完整性约束，或者该表通过引用约束与另一个表相关，则在向表中插入新行时必须小心。

在下一个示例中，展示了一条用于在 *stock* 表中插入新书目的 `INSERT` 语句，以及 SAS 日志错误消息。新条目违反了多个约束。首先，库存数量不满足与该列关联的检查约束中规定的最小值。其次，由于新的 ISBN 值已存在于 *newstock* 表中，因此违反了 `PRIMARY KEY` 约束。第三，印刷代码 H 不存在于 *newprint* 表中，导致违反 `FOREIGN KEY` 约束。请注意，SAS 日志仅报告遇到的第一个违规，而不是全部三个。此外，它报告说，由于默认设置了 `UNDO_POLICY=REQUIRED` 选项，任何已成功输入的插入都会被撤销。

**提示：** 即使 INSERT 或 UPDATE 语句违反了多个约束，SAS 日志中也只报告一个约束违规。

```sql
insert into newstock
values ('1-7890-1267-8', 'Alternative therapies', 'Brown',
        'Thomas', 'medicine', 'H',
        5, 1980, '123444', 10.0);
```

SAS 日志：

```
ERROR: Add/Update failed for data set WORK.NEWSTOCK because data value(s) do not comply with integrity constraint _CR0001_
NOTE: This insert failed while attempting to add data from VALUES clause 1 to the data set.
NOTE: Deleting the successful inserts before error noted above to restore table to a consistent state.
```

**提示：** 默认情况下，如果违反完整性约束，整个语句将失败，并且 INSERT 语句中指定的任何行都不会保存到表中。

在下一个示例中，输入相同的条目，但使用不同的 ISBN 和库存值；重印值保持不变。请注意，SAS 日志报告的是创建 FOREIGN KEY 约束时通过 MESSAGE= 选项指定的消息，而不是通常的错误消息。由于消息类型设置为 user，指定的消息会覆盖整个 SAS 错误消息。

```sql
insert into newstock
values ('1-7890-7888-1', 'Alternative therapies', 'Brown', 'Thomas',
        'medicine', 'H',
        10, 1980, '123444', 10.00);
```

SAS 日志：

```
ERROR: Violates Foreign Key - check reprint value.
NOTE: This insert failed while attempting to add data from VALUES clause 1 to the data set.
NOTE: Deleting the successful inserts before error noted above to restore table to a consistent state.
```

**提示：** 为完整性约束添加可选消息，使用户能够了解表中的 INSERT 或 UPDATE 语句失败的原因。设置 MSGTYPE=USER 可用你的消息替换整个 SAS 错误消息。否则，与约束关联的消息会与通常的 SAS 错误消息一起写入 SAS 日志：

```
ERROR: Violates Foreign Key - check reprint value.
Observation was not added/updated because a
matching primary key value was not found for
foreign key _FK0001_.
```

### 从现有表插入一行或多行

*一般形式：*

```
INSERT INTO <libref>.<table-name> (<column list>)
        <query> ;
```

这种形式的 INSERT 语句将现有表中的一行或多行添加到另一个表中。使用 SQL 查询从现有表中选择数据，以填充新行中的列。

**提示：** 如果查询不返回任何行，则 INSERT 语句不会向表中添加任何行；不能向表中添加一行空值。

### 指南

-   查询的 SELECT 子句中列出的列顺序必须与数据插入到的表的列顺序匹配。
-   可以使用所有有效的查询；但是，不能在查询中添加 ORDER BY 子句。
-   与表关联的索引不会更新，直到所有新行都已添加。

**提示：** 如果使用 INSERT INTO 和 VALUES 语句向具有一个或多个索引的表中输入许多新数据行，你可以考虑将行插入临时表。然后，可以使用 INSERT INTO SELECT 语句将新行从临时表添加到最终表中，从而将索引更新延迟到所有行都已输入之后。

下一个示例展示了用于填充名为 *ordsmy* 的新表的 INSERT 语句的查询形式。首先创建该表，然后 INSERT 语句从 *orders*、*client* 和 *currency* 表中添加选定数据行。示例中包含了新表的内容。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
CREATE table bluesky.ordsmry
(company char(25) label='Company',
ord_date date format=DATE9. label='Order Date',
contact varchar(20) label = 'Contact',
totsale num format=dollar10.2 label='Total Sale',
currency char(3) label = 'Currency',
exchrate num format=10.4 label='Exchange Rate');
INSERT into bluesky.ordsmry
SELECT c.company, o.ord_date,
compress(c.cont_fst)||'||'||compress(c.cont_lst),
o.totsale, o.currency, cn.exchrate
FROM bluesky.client c, bluesky.orders o,
bluesky.currency cn
WHERE c.clientno = o.clientno
and o.currency = cn.currency
and month(cn.cur_date) = month(o.ord_date);
SELECT *
FROM bluesky.ordsmry;
```

| 公司 | 订单日期 | 联系人 | 总销售额 | 货币 | 汇率 |
|---|---|---|---|---|---|
| Chicago State University | 12APR2004 | Holee Davis | $39,375.00 | USD | 1.0000 |
| Chicago State University | 12APR2004 | Holee Davis | $41,820.00 | USD | 1.0000 |
| Cosmos 2000 | 11APR2003 | Curtiss Jennings | $6,800.00 | EUR | 0.9208 |
| Heymann's | 10APR2004 | Gary Smith | $797.50 | EUR | 0.9208 |
| Cosmos 2000 | 12APR2004 | Curtiss Jennings | $1,350.00 | EUR | 0.9208 |
| National University of SI | 08APR2004 | John Clements | $1,490.00 | SGD | 1.7771 |
| University of Adelaide | 11APR2003 | Emily Baird | $8,750.00 | AUD | 1.6398 |
| University of Adelaide | 12APR2003 | Emily Baird | $4,450.00 | AUD | 1.6398 |
| University of Texas | 06MAY2003 | Alice Eagleton | $2,175.00 | USD | 1.0000 |
| University of Texas | 06MAY2003 | Alice Eagleton | $32,875.00 | USD | 1.0000 |
| University of Texas | 06MAY2003 | Alice Eagleton | $20,700.00 | USD | 1.0000 |
| Chicago State University | 05MAY2004 | Holee Davis | $8,500.00 | USD | 1.0000 |
| Hoeffers Booksellers | 12MAY2004 | Marge Wallace | $17,940.00 | EUR | 0.8656 |
| National University of SI | 11MAY2004 | John Clements | $2,150.00 | SGD | 1.7357 |
| Chicago State University | 07JUN2004 | Holee Davis | $8,500.00 | USD | 1.0000 |

*下页续*



（续）

| | | | | | |
|---|---|---|---|---|---|
| Heffers Booksellers | 24JUN2003 | Marge Wallace | $2,432.50 | EUR | 0.8534 |
| Heffers Booksellers | 12JUN2004 | Marge Wallace | $225000.00 | EUR | 0.8534 |
| Heymann's | 12JUN2004 | Gary Smith | $1,080.00 | EUR | 0.8534 |
| Lawrence Books | 12JUN2004 | Alan Caston | $360.00 | CAD | 1.3530 |
| Heffers Booksellers | 23JUL2004 | Marge Wallace | $15,487.50 | EUR | 0.8756 |
| Heymann's | 23JUL2004 | Gary Smith | $657.50 | EUR | 0.8756 |
| Cosmos 2000 | 23JUL2004 | Curtis Jennings | $13,600.00 | EUR | 0.8756 |
| University of Adelaide | 20JUL2004 | Emily Baird | $11,390.00 | AUD | 1.5306 |
| University of Adelaide | 23JUL2004 | Emily Baird | $82,500.00 | AUD | 1.5306 |

如果为表定义了完整性约束，则每个传入行都会根据这些约束进行检查，以确保数据值不会违反约束。

在下一个示例中，使用 INSERT 语句从现有的 *Bluesky reprint* 表填充 *newreprint* 表，并显示 SAS 日志消息。传入的六行中的每个 reprint 值都会根据 *newreprint* 表的主键约束进行检查，以确保该值不是表中已存在的值的重复项。SAS 日志报告说，六行已顺利添加到表中。

**提示：** 我经常使用 DATA 步导入数据，然后使用 PROC SQL 对数据进行操作、子集化和报告。可以使用复杂的选择条件，从一个数据集有选择地检索记录，以插入到另一个数据集或表中。此外，两个或更多数据集或表可以为新记录提供信息。

```sas
PROC SQL;
LIBNAME bluesky "C:\mydata\bluesky bookstore";

/* Newreprint and newstock tables were created earlier in this
   chapter. The CREATE statements are repeated here for easy reference */
CREATE table newreprint
           (reprint char(1) primary key,
            cutoff    num
           );
```

```sas
CREATE table newstock
(isbn char(13) primary key,
title char(50),
auth_fst char(10),
auth_lst char(15),
category char(20),
reprint char(1) references work.newreprint
on update cascade on delete set null
message="Violates Foreign Key - check reprint
value. "
msgtype=user,
stock num check ((yrpubl > 1990 and stock >=25)
or (yrpubl <= 1990 and stock
>=10)),
yrpubl num check (yrpubl > 1900),
procode char(6) unique,
price num not null
);

/* Insert new rows into the newreprint table */

INSERT into work.newreprint
SELECT *
FROM bluesky.reprint;
```

## SAS 日志：

```
WARNING: The SQL option UNDO_POLICY=REQUIRED is not in effect. If an error is detected when processing this INSERT statement, that error will not cause the entire statement to fail.
WARNING: PROC SQL was unable to honor the REQUIRED UNDO policy because the data set contains a primary key having one or more foreign keys referencing it that have the SET NULL or CASCADE referential action set. UNDO_POLICY=NONE will be used instead and will override the specified policy in this situation.
NOTE: 6 rows were inserted into WORK.REPRINT.
```

**提示：** *newstock* 表和 *newreprint* 表之间的外键关系要求：添加到 *newstock* 表 reprint 列中的每个值都必须存在于 *newreprint* 表的相应列中。因此，会先向 *newreprint* 表添加值，以避免在向 *newstock* 表添加数据时违反 FOREIGN KEY 约束。

有关创建和填充关联表的完整示例，请参阅本章末尾“综合应用”部分的第一个示例。

前一个示例中 SAS 日志里关于 UNDO_POLICY 的警告，是由于 *newstock* 表中为 *newreprint* 表的 reprint 列定义的外键所关联的引用动作导致的。按照当前设置，如果 *newreprint* 表中的某个再版代码发生更改或被删除，引用动作会导致 *newstock* 表自动更新。我们回想第 2 章，“使用 PROC SQL”，UNDO_POLICY=REQUIRED 选项设置意味着所有在出错点之前已完成的插入或更新都会被撤销。因为这可能与参照完整性动作冲突，所以此表的 UNDO_POLICY 会自动重置为 NONE。

> **提示：** 如果外键与参照完整性动作关联，并且某个表的主键链接到另一张表中定义的 FOREIGN KEY 约束，那么针对该表发出的每个 INSERT 和 UPDATE 语句都会自动将 UNDO_POLICY 设置为 NONE。

在尝试将 BlueSky *stock* 表的行插入 *newstock* 表时，违反了在 ISBN 列上强制唯一性的主键。遇到错误时，整个 INSERT 语句都会回滚，使 *newstock* 表为空。对 BlueSky *stock* 表的检查发现存在重复的 ISBN 号；修改 SELECT 语句以消除具有重复 ISBN 的记录，然后 28 行成功输入表中。

```sas
/* The first insert statement violates the primary key constraint */
INSERT into work.newstock
   SELECT *
   FROM bluesky.newstock;

/* All of the successful inserts are deleted or rolled-back when
the error is encountered */
SELECT *
FROM    work.newstock;

/* If the offending record is eliminated from the incoming rows,
the insert is successful */
INSERT into work.newstock
   SELECT *
   FROM bluesky.stock
   WHERE isbn ne '1-7890-4578-9';
```

## SAS 日志：

```
13328 INSERT into work.newstock
13329 SELECT *
13330 FROM bluesky.stock;
ERROR: Add/Update failed for data set WORK.NEWSTOCK because data
value(s) do not comply with integrity constraint _PK0001_.
NOTE: The deleting the successful inserts before error noted above to
restore table to a consistent state.

13331 SELECT *
13332 FROM work.newstock;
NOTE: No rows were selected.

13333 INSERT into work.newstock
13334 SELECT *
13335 FROM bluesky.stock
13336 WHERE isbn ne '1-7890-4578-9';
NOTE: 28 rows were inserted into WORK.NEWSTOCK.
```

SAS/ACCESS 和 SQL Pass-Through Facility 用户：您必须具有向表中 INSERT 行的适当授权。对表所做的更改必须提交后才会永久生效。操作提交后，其他用户才能看到表中的新行。更多信息请参阅附录 C，“数据库用户信息”。

## UPDATE 语句

UPDATE 语句用于输入或修改表中现有行中一个或多个列的值。UPDATE 语句与 INSERT 语句的不同之处在于，它不会向表中添加新行。

提示：当表被更新时，基于该表创建的视图也会更新。视图在需要时创建。因此，视图报告的数据值始终是最新的。当索引列中的值发生变化时，索引也会自动更新。

*一般形式：*

```
UPDATE <libref.>table-name
SET column = value|column|expression|query | CASE expression
<column>=...
<WHERE condition <LOGICAL OPERATOR condition ...>>;
```

提示：有关 CASE 表达式的详细信息，请参见第 3 章，“理解 SELECT 语句”。

此版本的 UPDATE 语句根据列、值或表达式，将表中一行或多行中的列值重置为新值。可以根据 CASE 表达式中设置的条件的结果，有条件地为列分配新值。可选的 WHERE 子句用于限制数据更改所操作的行。

**SAS/ACCESS 和 SQL Pass-Through Facility 用户：** 您必须具有更新表的适当授权。对表所做的更改必须提交后才会永久生效。操作提交后，其他用户才能看到表中的新行。更多信息请参阅附录 C，“数据库用户信息”。

在下一个示例中，Bluesky 出版公司的 *reprint* 表被修改，以包含一个名为 maximum 的新列。然后发出一个 UPDATE 语句，使用表中现有的 cutoff 列通过表达式为新列生成值。表中每一行都已更新，如示例中包含的报告所示。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

UPDATE BLUESKY.REPRINT
   SET maximum = cutoff*1.50;

SELECT *
FROM bluesky.reprint;
```

| 再版 | 截止值 | 最大值 |
|---|---|---|
| A | 0 | 0 |
| B | 10 | 15 |
| C | 50 | 75 |
| D | 100 | 150 |
| E | 500 | 750 |
| F | 1000 | 1500 |

在上面的示例中，maximum 列对表中的每一行都进行了更新。添加 WHERE 子句可将修改限制在表中的特定行。在下一个示例中，UPDATE 语句用于更新芝加哥州立大学的传真号码。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
```



```sql
UPDATE BLUESKY.CLIENT
   SET fax='312-861-9871'
   WHERE clientno = 2010;

SELECT clientno, company, phone, fax
FROM bluesky.client;
```

| clientNo | company | phone | fax |
|---|---|---|---|
| 1001 | University of Texas | 512-495-4370 | 512-495-4374 |
| 2010 | Chicago State University | 312-756-7890 | 312-861-9871 |
| 3007 | Heffers Booksellers | 01223-568568 | 01223-354936 |
| 4008 | National University of Singapore | 874-2339 | 61-8-8830-4405 |
| 5005 | University of Adelaide | 61-8-8303-4402 | 61-8-8303-4405 |
| 6090 | Heymann's | 49-30-8252573 | 49-30-8242690 |
| 7008 | Cosmo 2000 | 33-14-362-1899 | 33-14-352-1929 |
| 8003 | Lawrence Books | 604-261-3612 | 604-261-3756 |

**注意：** 一个常见的错误是忘记包含 WHERE 子句，从而更新了表中所有行的列值，而不是仅仅更新预期的几行。

列的新值也可以设置为子查询的结果。该子查询必须返回一个单一值，然后使用它来更新表中的列。如果使用关联子查询，则更新的列值对于关联列中的每个值都会不同。

**提示：** 使用关联子查询来更新表列可能会消耗大量资源。可以考虑通过查询创建临时表，然后使用连接来更新该表。

在下一个示例中，向*库存*表添加了一个新列（reorder），用于保存需要重新订购以补充库存的书籍数量。使用 UPDATE 语句根据存储在*订单*、*库存*和*重印*表中的信息为新列添加值。

使用了两个子查询。第一个计算从*订单*表中订购的每本书的总数量。注意，该子查询将*库存*和*订单*表中的产品代码进行关联，以确保对每本书使用适当的订单数量。第二个关联子查询通过将*库存*表中的重印代码与*重印*表连接，来确定每本书的重印截止值。从更新后的表中生成报告，以显示原始库存值和药品类别中每本书所需的重新订购数量。

```sql
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

ALTER table bluesky.stock
    add reorder num;

UPDATE bluesky.stock
    SET reorder = abs(stock-
        (SELECT sum(quantity)
         FROM bluesky.orders
         WHERE orders.prodcode =
               stock.prodcode
        )
      + (SELECT cutoff
         FROM bluesky.reprint
         WHERE reprint.reprint =
               stock.reprint));

SELECT title 'Title', prodcode 'Prod Code', stock 'Original Stock',
       reorder 'To be reordered'
FROM bluesky.stock
WHERE category = 'medicine'
ORDER BY title;
```

| Title | Prod Code | Original Stock | To be reordered |
|---|---|---|---|
| Medical Education in School | 400100 | 300 | 385 |
| Medications and Maintenance | 400345 | 30 | 15 |
| National Library of Medicine | 400178 | 35 | 475 |
| The 10% Solution | 400457 | 400 | . |
| Tibetan Medicine | 400128 | 2000 | 1570 |
| Unconventional treatments | 400102 | 1000 | 550 |

如果您查看上述报告，会发现产品代码为 400457 的书籍缺失了重新订购值。下一个示例包含一个查询，该查询生成报告，显示药品类别中每本书的原始库存值和订单。使用左外连接以确保报告*库存*表中列出的所有医学书籍，无论是否已下订单。

> **提示：** 用于更新另一列值的列中缺失的值可能会产生不满意的结果。可以使用外连接来获得所需的报告或结果集。

报告显示，与产品代码 400457 相关的原始库存值是 400。然而，该书尚未订购。当处理此书的 UPDATE 语句中的表达式时，缺失值导致表达式求值为缺失。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT s.title, s.prodcode, s.stock, sum(o.quantity) 'Orders'
    FROM bluesky.stock s LEFT JOIN bluesky.orders o
    ON stock.prodcode = orders.prodcode
    WHERE s.category = 'medicine'
    GROUP BY s.title, s.prodcode, s.stock
    ORDER BY s.title;
```

| title | prod Code | stock | Orders |
|---|---|---|---|
| Medical Education in School | 400100 | 300 | 675 |
| Medications and Maintenance | 400345 | 30 | 25 |
| National Library of Medicine | 400178 | 35 | 510 |
| The 10% Solution | 400457 | 400 | 1430 |
| Tibetan Medicine | 400128 | 2000 | |
| Unconventional treatments | 400102 | 1000 | 1500 |

> **提示：** 在上述 SELECT 语句中添加了 ORDER BY 子句，以确保本例中的报告与前一例所示报告的排序方式相同。尽管查询中包含 GROUP BY 子句，但它并不总是生成排序后的报告。有关 GROUP BY 子句处理的信息在第 3 章“理解 SELECT 语句”中提供。

上一个 UPDATE 语句的目标是，如果未下订单，则保留当前库存值。使用 CASE 表达式可以实现对列变更的条件应用。CASE 表达式允许根据标准的结果，用单一值更新列。

在下一个示例中，创建了一个名为*reorder*的新表，以促进书籍的重新订购。表结构和数据取自 Bluesky 出版公司的现有*库存*表，并修改以包含一个名为 orders 的新列。然后使用带有 CASE 表达式的 UPDATE 语句有条件地更新 orders 列的值。如果已下订单，则列更新为所有已下订单的总数量。然而，如果该书未售出，则列更新为零。

## 第 6 章 创建和管理表与视图

```
LIBNAME bluesky "C:\mydata\bluesky_bookstore";

CREATE table bluesky.reorder AS
SELECT *
FROM bluesky.stock;

ALTER table bluesky.reorder
ADD orders num;

UPDATE bluesky.reorder
SET orders =
CASE
WHEN (SELECT sum(quantity)
FROM bluesky.orders
WHERE orders.prodcode = reorder.prodcode ) ne.
THEN (SELECT sum(quantity)
FROM bluesky.orders
WHERE orders.prodcode = reorder.prodcode )
ELSE 0
END;
```

> **提示：** 如果 CASE 表达式中没有 ELSE 子句，那么对于不在`orders`表中的书籍，orders 列将包含缺失值。

在下一个示例中，针对新表发出 SELECT 语句，以生成需要重印书籍的报告。将库存中的书籍数量减去订单数量，并与`reprint`表中的截止值进行比较，以确定需要重印的书籍数量。示例中包含该报告。

```
LIBNAME bluesky "C:\mydata\bluesky_bookstore";
TITLE1 'Books to be reprinted';

SELECT title 'Title' format=$40.,
prodcode 'Product Code', stock 'Original Stock',
orders 'Orders', reprint.cutoff 'Cutoff',
abs(stock-reprint.cutoff-orders) as rpt_amt 'Reprint Amt'
FROM bluesky.reorder, bluesky.reprint
WHERE reorder.reprint = reprint.reprint
AND category='medicine'
ORDER BY title;
```

### 需要重印的书籍

| Reprint Title | Product Code | Original Stock | Orders | Cutoff | Amt |
|---|---|---|---|---|---|
| Medical Education in School | 400100 | 300 | 675 | 10 | 385 |
| Medications and Maintenance | 400345 | 30 | 25 | 10 | 5 |
| National Library of Medicine | 400178 | 35 | 510 | 0 | 475 |
| The 10% Solution | 400457 | 400 | 0 | 50 | 350 |
| Tibetan Medicine | 400128 | 2000 | 1430 | 1000 | 430 |
| Unconventional treatments | 400102 | 1000 | 1500 | 50 | 550 |

## DELETE 语句

*一般形式：*

```
DELETE    FROM <libref.>table
   <WHERE   criteria>;
```

DELETE 语句用于从表或视图中删除一行或多行。但是，表的结构保持完好。与表相关的所有索引会自动更新以排除已删除的值。可以删除所有行，也可以仅删除符合 WHERE 子句中设定的条件的行。

**SAS/ACCESS 和 SQL 直通设施用户：** 您必须具有删除表中行的适当授权。对表所做的更改必须提交后才能永久生效。其他用户只有在操作提交后才能在表中看到新行。更多信息请参阅附录 C“数据库用户信息”。

在下一个示例中，ord2004 表中的所有行都被删除。为该表发出的 DESCRIBE 语句确认表的结构完好。然而，针对该表发出的 SELECT 语句没有生成报告。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

DELETE FROM BLUESKY.ORD2004;
DESCRIBE table bluesky.ord2004;

SELECT *
FROM    bluesky.ord2004;
```





SAS 日志：

```
create table BLUESKY.ORD2004( bufsize=8192 )
(
   prodCode char(6),
   ord_date num format=DATE. informat=DATE.,
   quantity num,
   totsale num,
   clientNo num
);
1656
1657   SELECT *
1658   FROM     bluesky.ord2004;
NOTE: No rows were selected.
```

如果在表上建立了视图，随后表中又被删除了行，那么该视图仍然有效。不过，当执行该视图时，将不会检索到任何行。如果您对视图发出 DELETE 语句，则底层表中的行会被删除。在下面的示例中，基于 *stock* 表中包含一个列和 30 行的数据创建了名为 *myview* 的视图。当对视图发出 DELETE 语句时，SAS 日志确认已从 *myview* 视图中删除了 30 行。请注意，日志中并未提及对 *stock* 表执行了任何操作。但是，当对 *stock* 表运行 SELECT 语句时，不会找到任何行。

```
PROC SQL;

CREATE VIEW myview AS
       (SELECT category
        FROM bluesky.stock);

DELETE
FROM   myview;

SELECT *
FROM   bluesky.stock;

SELECT *
FROM   myview;
```

SAS 日志：

```
13897  DELETE FROM myview;
NOTE: 30 rows were deleted from WORK.MYVIEW.

13898
13900  SELECT *
13900  FROM bluesky.stock;
NOTE: No rows were selected.

13901  SELECT *
13902  FROM myview;
NOTE: No rows were selected.
```

**注意：** 如果通过 USING 子句中的嵌入式 LIBNAME 语句创建视图，则底层表的位置并不总是显而易见的。建议限制对底层表的访问，以避免意外删除表中的行。

## 压缩与重用选项

需要注意，当从表中删除一行或多行时，这些行所占用的空间可能仍被分配给该表。对于频繁删除的大型表，这些未使用的空间可能特别成问题。

**提示：** 虽然 COMPRESS 和 REUSE 可以控制浪费的空间，但经常执行 DELETE 语句的表仍会产生浪费空间。定期重建这类表是避免浪费空间的最好办法。

默认情况下，REUSE 和 COMPRESS 选项均设为 NO；被后续删除的行所占用的空间不会被重用，且会为进入的新行向表中增加空间。在下表中（这是蓝天出版社运输表的一部分），显示了 5 条观测值。表中高亮的行代表之前被删除的观测值。虽然这些观测值已不再关联任何数值，但其占用的空间仍被该表使用。

**SAS/ACCESS 与 SQL 直通设施用户：** 每个 RDBMS 都有一种压缩表以回收未使用空间并去碎片化表相关存储空间的方法。这些命令或步骤更多见于 DBA 手册而非 SQL 参考文档中。

**表名：SHIPPING**

| delcode | deltype | charge |
|---|---|---|
| EXE | 2 day Express shipping | 15 |
| UPS | US postal service | 10 |
| EXP | express mail | 10 |
| EXA | express air delivery | 15 |
| GRN | ground delivery | 10 |

如果在创建表时将 REUSE 选项设为 YES 且 COMPRESS 选项设为 YES，则新传入的观测值可以被插入到已删除行释放出的空间中。

提示：只有当表的大小因压缩而减小时，才会发生压缩。在某些情况下，压缩反而会导致表变大。根据我的经验，这种情况最常出现在损坏的表或碎片化的存储中。如果您发现压缩未发生，最好使用类似 `CREATE TABLE <newtable> AS SELECT * from <oldtable>` 形式的语句从旧表创建新表。

## DROP 语句

*一般形式：*

```
    DROP        TABLE | VIEW
                <libref.>table-name | view-name ;

    DROP        INDEX index-name ON|FROM <libref.>table-name;
```

DROP 语句用于永久或临时删除表、视图或索引。对该成员的所有引用都会从数据字典中移除。数据字典在第 7 章“构建交互式应用程序”中详细论述，更多信息见附录 B“字典表描述”。

与表中列相关的索引会在表被删除时自动移除。但是，引用已删除表的视图仍可能继续存在。删除表时，SAS 不会报告表与视图之间的依赖关系。当对视图执行 SELECT 语句时，会出现错误消息，提示该表不存在。

**提示：** 提示表不存在的错误消息可能是由 DROP 语句引起的。但是，此类消息也可能出现在表名拼写错误或指定了错误的 libref 时。在得出最坏结论之前，请仔细检查您的表名和 LIBNAME 语句。

下一个示例展示了针对作为视图源表发出的 DROP 语句的结果。使用 DESCRIBE 语句报告了创建 ordrpt 视图所用的查询。该视图部分构建于蓝天出版社的 stock 表上。删除 stock 表后，重新发出 DESCRIBE 语句。视图仍然存在，并继续引用已删除的表。只有当对视图发出 SELECT 语句时，才会报告错误消息。

```
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

CREATE VIEW bluesky.ordrpt as
    SELECT s.prodcode, s.title, o.invoice, o.ord_date
    FROM   bluesky.orders o JOIN bluesky.stock s
    ON     s.prodcode=o.prodcode
    WHERE  ord_date between DATE() and DATE()-356;

DROP TABLE bluesky.stock;

SELECT *
FROM   bluesky.ordrpt;
```

**SAS 日志：**

```
513  DROP TABLE bluesky.stock;
NOTE: Table BLUESKY.STOCK has been dropped.

514  select *
515 FROM   bluesky.ordrpt;
ERROR: File BLUESKY.STOCK.DATA does not exist.
```

**提示：** 为防止出现问题，最好在删除表后立即删除与该表关联的所有视图。

由于报告要求的变化，经常需要删除并重新创建索引和视图。用于删除视图的 DROP 语句与用于删除表的语句相同。然而，用于删除索引的 DROP 语句必须包含关联表的名称以及索引的名称。与特定表相关的每个索引都必须分配唯一名称，但没有要求在库或 SAS 会话中索引名称必须唯一。

在下一个示例中，针对 *orders* 表发出的 DESCRIBE 语句表明该表关联有一个基于订单日期、产品代码和发票的复合索引。如果我们决定需要基于相同列但列顺序不同的新复合索引，则可以删除现有索引。列顺序很重要，因为只有在 WHERE 子句条件中包含索引的第一列时，才会使用复合索引。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

DESCRIBE table bluesky.orders;
```

SAS 日志：

```
create table BLUESKY.ORDERS( bufsize=8192 )
   (
   PRODCODE char(6),
   ORD_DATE num format=DATE. informat=DATE.,
   QUANTITY num,
   TOTSALE num,
   CURRENCY char(3),
   DELCODE char(3),
   CLIENTNO num,
   INVOICE char(10)
   );

create unique index ORDPROD on
   BLUESKY.ORDERS(ORD_DATE, PRODCODE, INVOICE);
create index CLIENTNO on BLUESKY.ORDERS(CLIENTNO);
create index ORD_DATE on BLUESKY.ORDERS(ORD_DATE);
```

在下一个示例中，原始的 *ordprod* 索引被删除，并使用不同顺序的相同列创建新索引。DESCRIBE 语句确认原复合索引已被删除且新索引已创建。

> **提示：** 在 DROP INDEX 语句中可以使用 ON 或 FROM 关键字。我倾向于使用 ON 关键字，因为它与 CREATE INDEX 语句保持一致。





```sas
LIBNAME bluesky "C:\\mydata\\bluesky bookstore\\";

DROP INDEX ordprod ON bluesky.orders;
CREATE INDEX prodord ON
bluesky.orders(prodcode,ord_date,invoice);

DESCRIBE table bluesky.orders;
```

**SAS 日志：**

```text
create table BLUESKY.ORDERS( bufsize=8192 )
(
  prodCode char(6),
  ord_date num format=DATE. informat=DATE.,
  quantity num,
  totsale num,
  currency char(3),
  delCode char(3),
  clientNo num,
  invoice char(10)
);
create unique index prodord on BLUESKY.ORDERS(prodCode,ord_date,invoice);
create index ord_date on BLUESKY.ORDERS(ord_date);
create index clientNo on BLUESKY.ORDERS(clientNo);
```

**提示：** 构建在表上的视图或索引可以被删除，而无需同时删除关联的表。

## 删除与约束关联的表

如果表具有关联的完整性约束，则无法直接删除该表。在发出 DROP TABLE 语句之前，必须首先使用一系列 ALTER TABLE 语句删除每个约束。此外，如果另一个表中的外键引用了要删除的表，则必须先删除 FOREIGN KEY 约束，然后才能删除引用表。

下一个示例包含了本章早些时候使用的 CREATE 语句，用于创建 *newreprint* 和 *newstock* 表。本章早些时候“Constraints（约束）”部分中包含了使用 DESCRIBE 语句生成的各表的描述。如果对其中任何一个表发出 DROP 语句，错误消息将写入 SAS 日志，如下第二个示例所示。这些表通过 reprint 列上的 FOREIGN KEY 约束相互链接。因此，在删除约束之前，无法删除任何一个表。

```sas
CREATE table newreprint
    (reprint char(1) primary key,
     cutoff    num
    );
```

```sas
CREATE table newstock
    (isbn          char(13) primary key,
     title         char(50),
     auth_fst      char(10),
     auth_lst      char(15),
     category      char(20),
     reprint       char(1) references work.newreprint
                   on update cascade on delete set null
                   message="Violates Foreign Key - check
                   reprint value. "
                         msgtype=user,
     stock         num check ((yrpubl > 1990 and stock >=25)
                   or (yrpubl <= 1990 and stock >=10)),
     yrpubl        num check(yrpubl > 1900),
     procode       char(6) unique,
     price         num not null
    );
```

**SAS 日志：**

```text
1665 DROP table newreprint;
ERROR: A rename/delete/replace attempt is not allowed for a data set
       involved in a referential integrity constraint.
       WORK.NEWREPRINT.DATA
WARNING: Table WORK.NEWREPRINT has not been dropped.
1666 DROP table newstock;
ERROR: A rename/delete/replace attempt is not allowed for a data set
       involved in a referential integrity constraint. WORK.NEWSTOCK.DATA
WARNING: Table WORK.NEWSTOCK has not been dropped.
```

下一个示例包含了删除本章早些时候创建的 newreprint 和 newstock 表所需的语句。首先从 newstock 表中删除 FOREIGN KEY 约束，从而允许删除 newstock 和 newreprint 这两个表。

```sas
PROC SQL;
ALTER table newstock
   DROP constraint _FK0001_;

DROP table newreprint;
DROP table newstock;
```

## 将所有内容结合起来

下一个示例包含了本章讨论的许多语句和概念。使用 CREATE TABLE 语句的各种形式创建了几个表。一个名为 *stock_new* 的新表从现有的 *stock* 表获取其结构和行。对其进行修改，为 title 列添加列修饰符和一个 PRIMARY KEY 约束。另一方面，*currency_new* 表仅从现有的 *currency* 表获取结构。使用 ALTER 语句来为该表创建主键并指定列修饰符。然后使用 INSERT 语句向 *currency_new* 表中添加行。

*orders_new* 表的每一列都在 CREATE TABLE 语句中定义。CREATE TABLE 语句中还指定了多个使用非行内语法的约束。

*shipping_new* 表是使用一系列步骤构建的，旨在创建一个为每个配送代码提供标签和费率的表，并验证 *orders_new* 表输入项的配送代码。创建一个具有单列 delcode 的 *shipping_new* 表，并填充 *orders_new* 表中 delcode 列的唯一值。接下来，修改 *shipping_new* 表，添加两列：配送类型描述 (*deltypes*) 和配送费率 (*charge*)。使用 UPDATE 语句利用 CASE 表达式为每个配送代码分配的描述填充配送类型列。然后使用 WHERE 表达式将不同费率分配给选定的代码，从而将配送费率与每个配送代码关联。

接下来，向 *shipping_new* 表添加主键，为其准备外键关系。然后针对 *orders_new* 表发出 ALTER 语句，添加 FOREIGN KEY 约束，将其配送代码与 *shipping_new* 表的配送代码列链接起来。与 *orders_new* 表关联的每个约束都包含一个用户消息，该消息覆盖了通常在违反约束时生成的 SAS 错误消息。必须在 *shipping_new* 和 *stock_new* 表中创建主键之后，才能生成 *orders_new* 表中的 FOREIGN KEY 约束。

从这一点开始，输入到 *orders* 表中的每个订单的配送代码都会与 *shipping_new* 表进行核对。只有包含存在于 *shipping_new* 表中的配送代码的行才会被添加到 *orders_new* 表中。*orders* 和 *currency_new* 表之间的外键关系用于验证订单的货币代码。只能使用 *currency_new* 表中当前存在的货币代码指定传入 *orders_new* 表的行。

**提示：** 创建 shipping_new 表所使用的步骤可以应用于用于模拟 PROC FORMAT 过程的表。shipping_new 表以与 PROC FORMAT 相同的方式将标签与 orders_new 表中的每个配送代码关联。

该策略也可以应用于数据仓库的 ETL 过程。例如，可以创建表来重新映射代码、存储用于修改值或计算区段的公式。然后使用表连接将源数据转换为通用形式，以加载到数据仓库表中。

接下来，为 orders_new 表创建索引，并构建一个名为 neworders 的视图来连接所有表。该视图从 shipping_new 表获取与配送代码相关的描述性信息，而不是报告代码本身。该视图的内容包含在本部分的第二个示例中。请注意，在创建表或在 ALTER 语句中指定的标签和格式在视图报告中被使用。

修改 shipping_new 表以移除该表中的一个条目，并更新 stock_new 表中的条目。shipping_new 表的 delCode 列是外键关系的一部分。因此，当对 shipping_new 表进行更改时，orders 表会自动更新。

*shipping_new* 和 *orders_new* 表在 delivery code 列上的外键关系阻止了输入带有不存在于 *shipping_new* 表中的配送代码的新订单。创建外键时，为其附加了用户消息。当 INSERT 语句失败时，该用户消息会显示在 SAS 日志中。包含 INSERT 语句和消息的 SAS 日志部分显示在本部分的第三个示例中。

在对 *shipping_new* 表应用更改后，*orders_new* 表显示在第四个示例中。*orders_new* 表中标题为 Unconventional Treatments、产品代码（prodcode）为 400102 的 delCode 值已设为 null。该 null 值取代了 GRN，因为 GRN 值已从 *shipping_new* 表中删除。此外，产品代码 200145（Space Sciences）的 delCode 值反映了从 EXE 更改为 EX2 的 shipping 表更改。

应用所有更新后的视图显示在第五个示例中。请注意，产品代码 400102（Unconventional Treatments）的条目缺失于该视图中。需要外连接才能检索 *orders* 表中 delCode 列值不匹配 *shipping_new* 表的行。必须删除并重新创建视图，使用不同的连接表达式，才能检索与产品代码 400102 关联的行。然而，对表所做的每项更改，包括 *stock_new* 表中的新标题，都包含在视图中。当查询视图时，视图会重新生成，获取参与视图的每个表中的当前数据。




最后，删除每个表。语句的顺序在这里很重要。对于通过此类约束关联的表，必须先删除 FOREIGN KEY 约束，然后才能对它们发出 DROP TABLE 语句。在本例中，stock_new 和 shipping_new 表是 orders_new 表的父表或引用表。通过使用 ALTER 语句从子表 orders_new 中移除 FOREIGN KEY 约束，即可消除这些表之间的外键关系。随后就可以对这三个表执行 DROP TABLE 语句了。

```sas
PROC SQL;
LIBNAME bluesky 'C:\\mydata\\bluesky bookstore\\';
```

```sas
* Create a new stock table using the structure and data of an existing table;
```

```sas
CREATE table bluesky.stock_new
   as (SELECT * from bluesky.stock);
```

```sas
* Add a label and formatting to the title column;
```

```sas
ALTER table bluesky.stock_new
   modify title 'Title' format=$30.;
```

```sas
* Add a primary key to the new table;
```

```sas
ALTER table bluesky.stock_new
   add constraint prodcode_pk primary key (prodcode);
```

```sas
* Create a new currency table using only the structure of an existing table;
```

```sas
CREATE table bluesky.currency_new
   like bluesky.currency;
```

```sas
* Add a primary key to the new table;
```

```sas
ALTER table bluesky.currency_new
   add constraint curr_pk primary key(currency);
```

```sas
* Add a labels and formats to columns in the currency table;
```

```sas
ALTER table bluesky.currency_new
   modify exchrate 'Exchange Rate' format=6.4;
```

```sas
ALTER table bluesky.currency_new
   modify cur_date 'Date';
```

```sas
ALTER table bluesky.currency_new
   modify currency 'Currency';

* Add rows to the new table;

INSERT into bluesky.currency_new
    values('USD','01JUL04'D,1)
    values('EUR','01JUL04'D,0.87561)
    values('SGD','01JUL04'D,1.76712)
    values('AUD','01JUL04'D,1.53064)
    values('CAD','01JUL04'D,1.38795);
```

```sas
* Create the orders table, adding several constraints;

CREATE table bluesky.orders_new (
    prodCode        char(6) 'Product Code',
    ord_date        date 'Order Date',
    quantity        num 'Order Qty' format=comma8.,
    totsale         num 'Total Sale' format=dollar12.2,
    currency        char(3) 'Currency',
    delcode         char(3) 'Delivery Code',
    clientNo        num 'Client No.',
    invoice         char(10) 'Invoice No.',
    constraint orders_pk primary key(invoice)
        message='Violated primary key' msgtype=user,
    constraint sale_nn not null (totsale)
        message='Total sale cannot be null' msgtype=user,
    constraint qty_nn not null (quantity)
        message='Quantity cannot be null' msgtype=user,
    constraint date_ck check (ord_date > '01JAN2004'd)
        message='Date must be after January 1, 2004'
        msgtype=user,
    constraint prodcode_fk foreign key (prodcode) references
        bluesky.stock_new
        on update cascade on delete set null
        message='Book product code not in stock table'
        msgtype=user);
```

```sas
* Add orders to the table;

INSERT into bluesky.orders_new
    values('100601','23Jul2004'D,590,15487.5,'EUR','EXP',3007,
        '041223-01')
    values('400102','23Jul2004'D,1500,82500,'AUD','GRN',5005,
        '041223-02')
    values('400178','23Jul2004'D,10,657.5,'CAD','EXA',6090,
        '041223-03')
    values('600125','23Jul2004',400,13600,'SGD','UPS',7008,  '041223-04')
    values('200145','23Jul2004',700,39375,'USD','EXE',2010,  '041223-05');
```

```sas
* Create a new shipping table with a single column populated with unique values from the
orders delivery code column;
CREATE table bluesky.shipping_new
as select distinct delCode from bluesky.orders_new;
```

```sas
* Alter the shipping table, adding the remaining columns;
ALTER table bluesky.shipping_new
add delType char(25) 'Delivery';
ALTER table bluesky.shipping_new
add charge num 'Cost' format=dollar8.2;
```

```sas
* Add a column modifier to the delCode column;
ALTER table bluesky.shipping_new
MODIFY delCode 'Delivery Code';
```

```sas
* Add additional details to the shipping table;
UPDATE bluesky.shipping_new
set delType = CASE delcode
        WHEN 'EXE' then '2 day Express shipping'
        WHEN 'UPS' then 'US postal service'
        WHEN 'EXP' then 'express mail'
        WHEN 'EXA' then 'express air delivery'
        WHEN 'GRN' then 'ground delivery'
    END;
```

```sas
UPDATE bluesky.shipping_new
set charge = 10
where delcode in ('UPS','GRN','EXP');

UPDATE bluesky.shipping_new
set charge = 15
where delcode in ('EXE','EXA');
```

```sas
* Add a primary key to the shipping table;
ALTER table bluesky.shipping_new
add constraint delcode_pk primary key (delcode);
```

```sas
* Alter the orders table to add another foreign key constraint, linking the orders and shipping tables;
ALTER table bluesky.orders_new
    add constraint del_fk foreign key (delcode) references
    bluesky.shipping_new on update cascade on delete set null
    message='Delivery code not in shipping table' msgtype=user;
```

```sas
* Add indexes to the order date column, often used in WHERE clauses;
CREATE index ord_date on bluesky.orders_new(ord_date);
```

* 创建一个联接这些表的视图
- 报告配送代码的描述，而不是代码
- 从 currency 表中获取汇率；

```sas
CREATE view NewOrders as
(SELECT   n.title, o.ord_date, o.quantity,
           o.totsale, o.currency, c.exchRate,
           s.delType
FROM     bluesky.orders_new o, bluesky.stock_new n,
         bluesky.shipping_new s, bluesky.currency_new c
WHERE    o.prodcode = n.prodcode
         and o.delcode = s.delcode
         and month(o.ord_date) = month(c.cur_date)
         and o.currency = c.currency
);
```

```sas
TITLE 'Current Orders';
SELECT  *
FROM    neworders
ORDER BY title;
```

```sas
* Modify the shipping table, deleting the ground shipping option;
DELETE from bluesky.shipping_new
where delCode= 'GRN';
```

```sas
* Modify the shipping table, updating one of the codes;
UPDATE bluesky.shipping_new
set delCode='EX2'
where delCode='EXE';
```

```sas
* Modify the currency table, updating an exchange rate;
UPDATE bluesky.currency_new
set exchrate= 1.35178
where currency = 'CAD' and cur_date='01JUL04'D;
```

```sas
* Change the title of the Space Science book;
UPDATE bluesky.stock_new
set title= 'The Science of Outer Space'
where title ='Space Sciences';
```

```sas
* Foreign key relationship between the shipping_new and orders_new tables causes the INSERT statement to fail because delivery code is not in shipping table;
INSERT into bluesky.orders_new
values('500890', '25Jul2004'D,250,8125.00,'EUR','GRN',3007,'040725-01');
```

```sas
* INSERT statement `shipping` value of GRN changed to EXE. Order is successfully entered into the orders_new table;
INSERT into bluesky.orders_new
values('500890', '25Jul2004'D,250,8125.00,'EUR','EX2',3007,'040725-01');

TITLE 'New Orders Table';

SELECT *
FROM  bluesky.orders_new;
```

```sas
* View reflects all changes. It does not need to be recreated;
TITLE 'Current Orders - updated';

SELECT *
FROM neworders
ORDER BY title;
```

```sas
* Drop the foreign key constraints so the tables can be dropped;
ALTER table bluesky.orders_new
drop constraint del_fk;
ALTER table bluesky.orders_new
drop constraint prodcode_fk;
```

```sas
* Drop the tables;
DROP table bluesky.stock_new;
DROP table bluesky.shipping_new;
DROP table bluesky.orders_new;
DROP table bluesky.currency_new;
```

## 当前订单

| 标题 配送方式 | 订单日期 | 订单数量 | 总销售额 | 货币 | 汇率 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 《数学中的自由思考》 快递邮件 | 23JUL04 | 590 | $15,487.50 | EUR | 0.8756 |
| 《国家医学图书馆》 航空快递 | 23JUL04 | 10 | $657.50 | CAD | 1.3880 |
| 《空间科学》 两日快递 | 23JUL04 | 700 | $39,375.00 | USD | 1.0000 |
| 《大师》 美国邮政 | 23JUL04 | 400 | $13,600.00 | SGD | 1.7671 |
| 《非常规疗法》 陆运 | 23JUL04 | 1,500 | $82,500.00 | AUD | 1.5306 |

## SAS 日志摘录：

```text
6949  * Foreign key relationship between the shipping_new and
6950  orders_new tables causes the INSERT statement to fail
6951  because delivery code is not in shipping table;
6952
6953  INSERT into bluesky.orders_new
6953  values('500890','25Jul2004'D,250,8125.00,'EUR','GRN',3007,'040725-01');
ERROR: Duplicate value found in shipping table
NOTE: The insert failed while attempting to add data from VALUES
clause 1 to the data set.
NOTE: Deleting the successful inserts before error noted above to
restore table to a consistent state.
6954
```



## 新订单表

| 产品代码 | 订单日期 | 订单数量 | 总销售额 | 货币 | 交付代码 | 客户编号 | 发票编号 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 100601 | 23JUL04 | 590 | $15,487.50 | EUR | EXP | 3007 | 041223-01 |
| 400102 | 23JUL04 | 1,500 | $82,500.00 | AUD | | 5005 | 041223-02 |
| 400178 | 23JUL04 | 10 | $657.50 | CAD | EXA | 6090 | 041223-03 |
| 600125 | 23JUL04 | 400 | $13,600.00 | SGD | UPS | 7008 | 041223-04 |
| 200145 | 23JUL04 | 700 | $39,375.00 | USD | EX2 | 2010 | 041223-05 |
| 500890 | 25JUL04 | 250 | $8,125.00 | EUR | EX2 | 3007 | 040725-01 |

## 当前订单 - 已更新

| 标题 | 订单日期 | 订单数量 | 总销售额 | 货币 | 汇率 | 交付 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 数学中的自由思考 快递邮件 | 23JUL04 | 590 | $15,487.50 | EUR | 0.8756 | |
| 计算机科学导论 2日快递运输 | 25JUL04 | 250 | $8,125.00 | EUR | 0.8756 | |
| 国家医学图书馆 航空快递 | 23JUL04 | 10 | $657.50 | CAD | 1.3518 | |
| 《大师》美国邮政服务 | 23JUL04 | 400 | $13,600.00 | SGD | 1.7671 | |
| 外太空科学 2日快递运输 | 23JUL04 | 700 | $39,375.00 | USD | 1.0000 | |

# 第 7 章

# 构建交互式应用程序

- 验证 SQL 语句 386
- 宏变量的使用 386
  - 为列出的每个宏变量指定单个值 387
  - 用单个宏变量存储一列中的所有值 391
  - 自动宏变量 404
- 用于用户输入的 SAS 组件语言（SCL）411
  - SCL 程序表单 412
- htmSQL 419
  - htmSQL 程序表单 420
  - 变量引用 428
- 字典表 435
  - 成员 438
  - 列 439
  - 表 442
  - 索引 446
  - Constraint_column_usage 447
- 综合运用 448

## 验证 SQL 语句

VALIDATE 选项可用于在不执行查询的情况下检查 SELECT 语句的语法。与语法相关的错误消息仅记录在 SAS 日志中；错误消息的具体性质因主机系统而异。

*一般形式：*

```
VALIDATE 
SELECT *statement*;
```

下面的示例展示了一个 VALIDATE SELECT 语句以及写入 SAS 日志的消息。

```
LIBNAME bluesky "C:\\mydata\\bluesky bookstore\\";
PROC SQL;

VALIDATE
SELECT      *
FROM        bluesky.orders
WHERE       totalsale between 50 and 1000;
```

SAS 日志：

```
NOTE: PROC SQL statement has valid syntax.
```

包含宏变量的 SQL SELECT 语句也可以使用 VALIDATE 语句进行调试。自动宏变量 SQLRC 会被设置为一个状态值，用于指示该语句是否成功。SQLRC 返回代码为 4（警告）或更小，表示程序将正确运行。返回代码为 8 表示严重错误，程序无法执行。有关 SQLRC 变量的更多信息将在下一节中提供。

## 宏变量的使用

SELECT 语句的 INTO 子句将查询执行过程中检索到的值赋给一个或多个宏变量。单个值或整列的内容都可以存储在宏变量中。

> **提示：** DATA 步中的 CALL SYMPUT 例程提供与 PROC SQL 中 INTO 子句相同的功能。

### 为列出的每个宏变量指定单个值

*一般形式：*

```
SELECT
column1 <, column2 ...>
INTO
:macro-variable1 <, macro-variable2 ... >
FROM
<table <alias> ;
```

**准则**

- INTO 子句中指定的每个宏变量都会被赋予一个值。如果 SELECT 语句返回多个值，则宏变量会被赋予第一个返回的值。
- 使用此格式可以指定任意数量的宏变量。
- 单值宏变量可以与其他形式的宏变量组合使用。
- SELECT 子句中的列或表达式数量必须与宏变量数量匹配，否则会生成警告。
- 默认情况下，在存储到宏变量之前不会删除前导和尾随空格。

下一个示例展示了一个 SELECT 语句，它基于 *orders* 表中的列值计算若干汇总统计量。这些统计值存储在一组宏变量中，随后可以传递给宏进行进一步处理。此查询会生成一个报告，便于检查宏变量值，不过除非添加额外选项，否则它不会报告宏变量值。请注意，可以向 SELECT 语句添加格式和标签；这不会影响宏变量赋值。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";
PROC SQL;
SELECT sum(totsale), sum(quantity) ,
mean(totsale/quantity) format= 6.2
INTO :bkskm , :bkamt , :bkprice
FROM bluesky.orders
WHERE ord_date between '01MAR2004'd and '30APR2004'd;
$put Total sales = &bkskm ;
$put Total quantity = &bkamt ;
$put Price per book = &bkprice;
```

SAS 日志：

```
1180 %put Total sales = &bksum;
Total sales = 118652.5
1181 %put Total quantity = &bkamnt;
Total quantity = 2975
1182 %put Price per book = &bkprice;
Price per book = 33.34
```

提示：%PUT 是一个常用的 SAS 语句，用于将注释和变量值写入日志。它在调试程序或在不生成报告的情况下检查值时特别有用。请注意，%PUT 语句中的消息字符串不包含在引号中。

可以在 %PUT 语句上指定 %TRIM 选项，以便在打印前删除宏变量中的尾随空格。

使用此格式赋值的宏变量只能被赋予一个值。在前面的示例中，SELECT 子句仅使用了汇总函数；因此，每个宏变量都会计算出一个值。如果 SELECT 语句检索到多行信息，则每个宏变量都会被赋予从表中检索到的第一行的值。

下一个示例包含一个与上一个示例类似的 SELECT 语句。但是，汇总函数已被移除。SAS 日志报告宏变量 bksum、bkamnt 和 bkprice 的值分别为 675、45 和 15.00。这些值取自 orders 表的第一行，如下面的第二个示例所示。

```
LIBNAME bluesky "C:\\mydata\\bluesky bookstore\\";
PROC SQL;

SELECT   totsale, quantity ,
         totsale/quantity as priceper format= 6.2
INTO     :bksum, :bkamnt, :bkprice
FROM     bluesky.orders
WHERE    ord_date between '01MAR2004'd and '30APR2004'd;

%put Total sales = %trim(&bksum) ;
%put Total quantity = %trim(&bkamnt) ;
%put Price per book = %trim(&bkprice) ;
```

SAS 日志：

```
556 %put Total sales = %trim(&bksm);      
Total sales = 675
557 %put Total quantity = %trim(&bkamt); 
Total quantity = 45
558 %put Price per book = %trim(&bkprice);
Price per book = 15.00
```

|    总销售额    |    数量    |   单价   |
| :--------------: | :------------: | :----------: |
|       675        |       45       |     15.00    |
|      11700       |      180       |     65.00    |
|      15312.5     |       350      |     43.75    |
|       1645       |       70       |     23.50    |
|       1250       |       100      |     12.50    |
|       1490       |       20       |     74.50    |
|       797.5      |       55       |     14.50    |
|       39375      |       700      |     56.25    |
|      41820       |      1230      |     34.00    |
|       4450       |       200      |     22.25    |
|       137.5      |       25       |      5.50    |

提示：在测试包含宏变量的查询时，最好不要为 SQL 过程使用 NOPRINT 选项。当 PRINT 生效时，SELECT 语句的结果会写入输出窗口。这样您可以轻松确认宏变量已被赋予正确的值。

### 宏变量的编号列表

通过编号列表，也可以在一次传递中将表中整列的值赋给一组宏变量。INTO 子句允许三种形式的编号列表：

1. 用连字符（-）两侧表示的宏变量范围
   - INTO :macro-variable1 - :macro-variablen <NOTRIM>
2. 用 THROUGH 关键字表示的宏变量范围
   - INTO :macro-variable1 THROUGH :macro-variablen <NOTRIM>





- 3. 使用 THRU 关键字指示宏变量范围

```sas
INTO :macro-variable1 THRU :macro-variablen<NOTRIM>
```

## 指南

- 单个 SELECT 语句可以使用上述任何关键字或符号包含多个带编号的宏变量列表。
- 带编号的宏变量列表可以与其他形式的宏变量结合使用。
- DISTINCT 选项可应用于 SELECT 子句，使得仅唯一列值存储在每个宏变量中。
- SELECT 子句中列的前 n 行从表中检索并存储在宏变量中。
- 默认情况下，在存储到宏变量之前，前导和尾随空格会被修剪。
- 可以在 INTO 子句中增加 NOTRIM 选项来覆盖默认行为。此选项可以应用于一组宏变量而不适用于另一组，如以下示例所示。

下一个示例展示了一个 INTO 子句，利用所有三种带编号列表的形式来创建二十四个宏变量。从 orders 表中提取的存储客户端编号的六个宏变量集合通过 %PUT 语句写入 SAS 日志。

```sas
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';
PROC SQL;

SELECT clientno, totsale "Total sales", quantity "Total
       quantity",
       totsale/quantity "Price per book" format=6.2
INTO
   :client1-:client6, :bksum1-:bksum6,
   :bkam1 through :bkam6, :bkpr1 thru :bkpr6
FROM
   bluesky.orders
WHERE
   ord_date between '01MAR2004'd and '30APR2004'd;

%put Clients = &client1, &client2, &client3, &client4, &client5,
              &client6;
```

**SAS 日志：**

```text
1934  %put Clients = &client1, &client2, &client3, &client4, &client5,
&client6;
Clients = 3007, 7008, 8003, 8003, 4008, 4008
```

**提示：** 在 %PUT 语句中引用带编号的宏变量列表时，必须明确列出每个宏变量。

## 存储列中所有值的单个宏变量

一般形式：

```sas
SELECT <DISTINCT> column<expression> <column|expression...>
INTO   : macro-variable separated by 'character(s)' <NOTRIM>
       <, ...>
FROM   <libref.>table <alias>;
```

### 指南

- 列中的所有行都存储在一个单个宏变量中。宏变量中的值作为列表存储，使用指定的字符分隔彼此。
- SELECT 语句可以包含多个多值单个宏变量。
- 多值单个宏变量可以与其他形式的宏变量结合使用。
- DISTINCT 选项可应用于 SELECT 子句，使得仅唯一列或表达式值存储在宏变量列表中。
- 默认情况下，在存储到宏变量之前，前导和尾随空格会被修剪。
- NOTRIM 选项可应用于 SELECT 子句中列出的一个列的值，在存储到宏变量之前，而不适用于其他列。

可以使用任何字符作为值之间的分隔符。下一个示例显示了两个单个宏变量。每个宏变量存储由查询选定的表中每行的列值。%PUT 语句导致结果写入 SAS 日志，如下所示。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
PROC SQL;
TITLE1 "Sales information for March 1 to April 30, 2004";

SELECT clientno, totsale "Total sales"
INTO :client separated by ',',
     :bksum separated by ','
FROM bluesky.orders
WHERE ord_date between '01MAR2004'd and '30APR2004'd;

%put Client = &client;
%put Sales = &bksum;
```

2004年3月1日至4月30日的销售信息

| clientNo | Total sales |
|---|---:|
| 3007 | 675 |
| 7008 | 11700 |
| 8003 | 15312.5 |
| 8003 | 1645 |
| 4008 | 1250 |
| 4008 | 1490 |
| 6090 | 797.5 |
| 2010 | 39375 |
| 2010 | 41820 |
| 5005 | 4450 |
| 7008 | 137.5 |

**SAS 日志：**

```text
611  %put Client = &client;
Client = 3007,7008,8003,8003,4008,4008,6090,2010,2010,5005,7008
612  %put Sales = &bksum;
Sales = 675,11700,15312.5,1645,1250,1490,797.5,39375,41820,4450,137.5
```

**提示：** 可以以这种方式访问各种数据字典表，以提供列名称列表作为另一个查询的输入。本章节后面将对数据字典表进行全面讨论，附录 B 中包含更多详细信息，“数据字典表描述”。

全局宏变量在宏外部创建，而局部宏变量在宏内部生成。全局宏变量存储在 SAS 会话启动时创建的全局符号表中；它们可以在 SAS 会话或作业的任何位置引用。另一方面，局部宏变量的值存储在调用宏时创建的局部符号表中。这些变量只能在使用其创建的宏内使用和修改；一旦宏结束，它们就停止存在。

如果在单个宏内同时存在同名的全局和局部宏变量，则使用局部宏变量。还需注意，宏变量驻留在内存中存储的符号表中，并且在运行之间不会清除。

**提示：** 如果您的宏结果与预期不符，请检查宏变量的作用域。在您的 SAS 语句中添加 %PUT _GLOBAL_ 和 %PUT _LOCAL_ 以在 SAS 日志中生成用户定义的局部和全局作用域宏变量的报告。虽然 %PUT _ALL_ 可用于提供局部和全局变量，但它还报告所有自动变量，导致比解决大多数问题所需的信息更多。

SAS 版本 9 新增了两个新的宏函数，%SYMLOCAL 和 %SYMGLOBAL，可用于检查特定宏变量的作用域。有关这些新函数的更多信息，请参阅第 8 章，“版本 9 中的 PROC SQL 增强功能”。

%PUT 有几个可用选项，在处理宏时很有帮助。每个都在下表中有简要描述。在每种情况下，定义的宏变量及其当前值与变量的作用域一起写入 SAS 日志。下面包含了这些语句每个生成的信息的示例。

| 语句 | 写入 SAS 日志的宏符号表 |
|---|---|
| `%PUT _ALL_` | 用户定义和自动宏变量 |
| `%PUT _AUTOMATIC_` | 所有自动宏变量 |
| `%PUT _GLOBAL_` | 用户定义的全局宏变量 |
| `%PUT _LOCAL_` | 用户定义的局部宏变量 |
| `%PUT _USER_` | 用户定义的全局和局部宏变量 |

**提示：** %GLOBAL 和 %LOCAL 语句覆盖宏变量的默认作用域。有关更多信息，请参阅《SAS 宏语言：参考》。

要引用宏变量，请在宏变量名称前添加单个 & 前缀。这允许 SAS 在处理语句时替换宏变量的值。

在 SELECT 语句的 INTO 子句中初始化的宏变量遵循 %LET 宏语句的作用域规则。当处理 INTO 子句时，会为宏变量打开适当的符号表。

通过 INTO 子句分配给宏变量的所有值均被视为使用 BEST12. 格式的文本字符串，并保留大小写。除非指定 NOTRIM 选项，否则在将值分配给宏变量时，前导和尾随空格会被移除。

**提示：** PROC SQL NOPRINT 选项阻止生成查询的结果集。当您仅运行查询以获取一组宏变量值用于输入宏程序时，它很有用。

在下一个示例中，SQL 查询中创建的宏变量被传递给宏程序，该程序生成一份或多份报告。所选期间的总销售额超过 3000 美元，且平均书价超过 25 美元，导致如以下第二个示例所示打印两份报告。

```sas
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';
PROC SQL noprint;

   SELECT sum(totsale), sum(quantity),
          mean(totsale/quantity)
   INTO :bksum, :bkamt, :bkprice
   FROM bluesky.orders
   WHERE ord_date between '01MAR2004'd and '30MAY2004'd;

%macro orderck;
   %if &bkprice > 25.00 %then %do;
      PROC SQL;
         TITLE1 "Average price per book > $25 for the
                 period";
         SELECT ord_date, clientno, prodcode,
                totsale format=comma10.,
                quantity format=comma6.
         FROM bluesky.orders
         WHERE ord_date between '01MAR2004'd and
               '30MAY2004'd;
   %end;
```



```sas
%if &bksum < 10000 %then %do;
    PROC SQL;
        TITLE1 "Total sales < $10,000 for the period";
        SELECT clientno, prodcode,
            totalsale format=comma10.
        FROM bluesky.orders
        WHERE ord_date between '01MAR2004'd and
            '30MAY2004'd;
    %end;
%if &bkamt > 3000 %then %do;
    PROC SQL;
        TITLE1 "Total quantity sold > 3000 for the period";
        SELECT clientno, prodcode,
            quantity format=comma6.
        FROM bluesky.orders
        WHERE ord_date between '01MAR2004'd and
            '30MAY2004'd;
    %end;
```

```sas
%mend orderck;
%orderck;
%put _LOCAL_;
%put _GLOBAL_;
```

## 报告 1：

### 该期间每本书平均价格 > $25

| 订单日期 | 客户编号 | 产品代码 | 总销售额 | 数量 |
|---|---:|---:|---:|---:|
| 08APR04 | 4008 | 200507 | 1,490 | 20 |
| 10APR04 | 6090 | 300456 | 798 | 55 |
| 12APR04 | 2010 | 200145 | 39,375 | 700 |
| 12APR04 | 2010 | 400128 | 41,820 | 1,230 |
| 12APR04 | 5005 | 500238 | 4,450 | 200 |
| 12APR04 | 7008 | 600489 | 138 | 25 |
| 05MAY04 | 2010 | 600125 | 8,580 | 600 |
| 11MAY04 | 4008 | 400345 | 2,150 | 25 |
| 12MAY04 | 3007 | 100890 | 17,940 | 260 |

## 报告 2：

### 该期间销售总量 > 3000

| 客户编号 | 产品代码 | 数量 |
|---|---:|---:|
| 4008 | 200507 | 20 |
| 6090 | 300456 | 55 |
| 2010 | 200145 | 700 |
| 2010 | 400128 | 1,230 |
| 5005 | 500238 | 200 |
| 7008 | 600489 | 25 |
| 2010 | 600125 | 600 |
| 4008 | 400345 | 25 |
| 3007 | 100890 | 260 |

**提示：** 为什么上述查询中有额外的 PROC SQL 调用语句？第一个 PROC SQL 语句包含 NOPRINT 选项，因此 SELECT 语句会为宏变量赋值，并且不生成输出。由于无法提前知道其余 SELECT 语句中哪一条会执行，因此在每条之前都出现一个 PROC SQL 语句。

上一个查询中包含的 %PUT 语句会生成当前已定义的本地和全局宏变量列表，如下所示。注意，除了 INTO 子句创建的宏变量外，还报告了四个额外变量：SQLXOBS、SQLRC、SQLOBS 和 SQLOOPS。这些自动变量在调用 PROC SQL 时创建，并且会作为用户定义变量报告。

**提示：** 本章后面将更详细地讨论 PROC SQL 自动宏变量 SQLXOBS、SQLRC、SQLOBS 和 SQLOOPS。

### SAS 日志：

```text
GLOBAL SQLOBS 9
GLOBAL SQLOOPS 20
GLOBAL BKPRICE 41.81111
GLOBAL SQLXOBS 0
GLOBAL SQLRC 0
GLOBAL BKAMT     3115
GLOBAL BKSUM   116740
```

可以通过使用多个 & 符号间接引用宏变量。在变量名前添加两个 & 符号会使 SAS 在处理语句时将其替换为单个 & 符号。这使得可以在宏中使用前一步骤定义的宏变量。

注意，在下一个示例中，我们现在可以使用循环将多个宏变量的值与一个常量进行比较。每个宏变量都通过索引变量 i 的递增值来引用。每次索引变量增加时，都会引用从表的另一行检索到的宏变量的值。

示例中包含宏程序的 SAS 日志输出，其中显示了客户编号和销售数字列表。%PUT 语句包含在宏程序内的循环中，导致为每个满足条件的行打印单独的条目。

```sas
LIBNAME bluesky 'C:\\mydata\\bluesky bookstore\\';
PROC SQL;

SELECT   clientno, totsale "Total sales" , quantity "Total
         quantity",
         totsale/quantity "Price per book" format=6.2
INTO     :client1 - :client10, :bksum1 - :bksum10,
         :bkam1 through :bkam10, :bkpri thru :bkpri10
FROM     bluesky.orders
WHERE    ord_date between '01MAR2004'd and '30MAY2004'd;

%macro printck;
   %do i=1 %to 10;
      %if &bksum&i > 10000 %then %do;
         TITLE "Client report: Sales < $10,000 for the
                period";
         %put Client =  &client&i Sales = &bksum&i;
      %end;
   %end;
%mend printck;
%printck;
```

### SAS 日志：

| 客户 | 销售额 |
|---|---|
| 6090 | 797.5 |
| 2010 | 39375 |
| 2010 | 41820 |
| 7008 | 137.5 |
| 3007 | 17940 |

在上一个查询中，创建了 10 个宏变量来保存 SELECT 语句检索到的行中的值。然而，如下一个示例所示，该查询实际上返回了 14 行。

**客户报告：该期间销售额 < $10,000**

| 客户编号 | 总销售额 | 总数量 | 每本书价格 |
|---:|---:|---:|---:|
| 4008 | 1490 | 20 | 74.50 |
| 6090 | 797.5 | 55 | 14.50 |
| 2010 | 39375 | 700 | 56.25 |
| 2010 | 41820 | 1230 | 34.00 |
| 5005 | 4450 | 200 | 22.25 |
| 7008 | 137.5 | 25 | 5.50 |
| 2010 | 8580 | 600 | 14.30 |
| 4008 | 2150 | 25 | 86.00 |
| 3007 | 17940 | 260 | 69.00 |

如果修改 SELECT 语句，使其为比查询预期生成的更多的宏变量赋值，那么所有检索到的行都将被容纳。但是，许多宏变量将不会被创建或初始化。如果引用未初始化的宏变量，则会生成警告消息。

下一个示例包含与上一个示例相同的查询。但是，在这个 INTO 子句中创建了 20 个宏变量，尽管 SELECT 语句只检索了 14 行。注意，在查询中创建未赋值的宏变量不会生成警告消息。但是，当 %PUT 语句引用第一个未赋值的宏变量（第 15 个）时，会生成警告。

```sas
LIBNAME bluesky 'C:\\mydata\\bluesky bookstore\\';
PROC SQL;

SELECT clientno, totsale "Total sales" , quantity "Total
       quantity",
       totsale/quantity "Price per book"
   INTO :client1 - :client20, :bksum1 - :bksum20,
        :bkam1 through :bkam20, :bkpr1 thru :bkpr20
   FROM bluesky.orders
   WHERE ord_date between '01MAR2004'd and '30MAY2004'd;
%macro printck;
   %do i=1 %to 20;
      %put Client =  &&client&i;
   %end;
%mend printck;
%printck;
```

### SAS 日志：

```text
Client = 3007
Client = 7008
Client = 8003
Client = 8003
Client = 4008
Client = 4008
Client = 6090
Client = 2010
Client = 2010
Client = 5005
Client = 7008
Client = 2010
Client = 4008
Client = 3007
WARNING: Apparent symbolic reference CLIENT15 not resolved.
Client = &client15
WARNING: Apparent symbolic reference CLIENT16 not resolved.
Client = &client16
WARNING: Apparent symbolic reference CLIENT17 not resolved.
Client = &client17
WARNING: Apparent symbolic reference CLIENT18 not resolved.
Client = &client18
WARNING: Apparent symbolic reference CLIENT19 not resolved.
Client = &client19
WARNING: Apparent symbolic reference CLIENT20 not resolved.
Client = &client20
```

**提示：** 使用 SAS Version 9，现在可以创建带有前导零的宏变量，例如 client01。有关 SAS Version 9 增强功能的更多信息包含在第八章“Version 9 中的 PROC SQL 增强功能”中。

在前一个示例中，每次遇到 %PUT 语句时，未赋值的宏变量都会在 SAS 日志中生成警告，并且处理继续。但是，未赋值的宏变量也可能生成错误消息并停止处理。在下一个示例中，SELECT 语句中赋值了 50 个宏变量，以确保捕获所有行值。问题出现在宏 printck 中，因为将空字符串与数值进行比较。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
PROC SQL;
   SELECT   clientno, totsale "Total sales", quantity "Total
            quantity",
            totsale/quantity "Price per book"
   INTO     :client1 - :client50, :bksum1 - :bksum50,
            :bkam1 through :bkam50, :bkpr1 thru :bkpr50
   FROM     bluesky.orders
   WHERE    ord_date between '01MAR2004'd and '30MAY2004'd;

   %macro printck;
      %do i=1 %to 50;
         %if &bksum&i > 10000 %then %do;
            title "Client report - < $10,000 for the period";
            %put Client =   &client&i  Sales = &bksum&i;
         %end;
      %end;
   %mend printck;
   %printck;
```

### SAS 日志：

```text
Client =   7008  Sales = 11700
Client =   8003  Sales = 15312.5
Client =   6090  Sales = 797.5
Client =   2010  Sales = 39375
Client =   2010  Sales = 41820
Client =   7008  Sales = 137.5
Client =   3007  Sales = 17940
WARNING: Apparent symbolic reference BKSUM15 not resolved.
ERROR: A character operand was found in the %EVAL function or %IF
       condition where a numeric operand is required. The
       condition was: &bksum&i > 10000
ERROR: The macro PRINTCK will stop executing.
```

有多种方法可以解决这个问题。首先，可以将 SELECT 语句检索到的行数赋给单值宏，并在后续宏处理中引用。另一种选择是使用存储检索行数的自动宏变量 SQLOBS。最后，表中的总行数可以从字典表 tables 中获取。





在下一个示例中，处理的第一步包含一个 SELECT 语句，用于统计在相关日期之间从 *orders* 表中检索到的行数。宏变量 numrow 被赋予行计数值，随后在宏 printck 中引用该值以控制循环迭代的次数。编号宏变量列表已扩充，最多可容纳 50 个值。尽管这会导致出现未赋值的宏变量，但不会影响宏的处理。与上一个示例不同，这里没有引用任何未赋值的宏变量，因为 numrow 变量被设置为已赋值宏变量的确切数量。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
PROC SQL;

SELECT count(clientno)
INTO :numrow
FROM bluesky.orders
WHERE ord_date BETWEEN '01MAR2004'd AND '30MAY2004'd;

SELECT clientno, totsale "Total sales", quantity "Total quantity",
       totsale/quantity "Price per book"
INTO :client1 - :client50, :bksum1 - :bksum50,
     :bkam1 - :bkam50, :bkpr1 - :bkpr50
FROM bluesky.orders
WHERE ord_date BETWEEN '01MAR2004'd AND '30MAY2004'd;

%macro printck;
  %do i=1 %to &numrow;
    %if &&bksum&i > 10000 %then %do;
      title "Client report - > $10,000 for the period";
      %put Client = &client&i Sales = &&bksum&i;
    %end;
  %end;
%mend printck;
%printck;
```

这种多步处理在将值传递给宏进行处理时很有用。然而，在宏之外的 SELECT 语句中以这种方式使用宏变量会存在问题。

下一个示例展示了由一条简单的 `SELECT` 语句产生的 SAS 日志输出。该语句将 `stock` 表行数的统计结果赋给名为 `numrow` 的宏变量。请注意，`%PUT` 语句的输出显示在值 30 之前有空格。如果你还记得，当值被赋给宏变量时，所有前导和尾随空格都会被消除。发生了什么？该计数在赋给宏变量时被转换为默认长度为八个字符的文本值。因此，该值中包含了空格。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
PROC SQL;

SELECT count(prodcode)
INTO :numrow
FROM bluesky.stock;

%put The number of rows in the Stock table = &numrow;
```

**SAS 日志：**

```text
The number of rows in the Stock table = 30
```

如果使用该宏变量来控制 `INTO` 子句中创建的宏变量数量，则会产生错误消息。下一个示例包含上面的查询，但现在 `numrow` 宏变量被用作另一条 `SELECT` 语句的一部分。预期结果是在 `INTO` 子句中赋值一系列宏变量 `title1`–`title30`。然而，该转换会生成错误消息并停止处理。这是因为 `numrow` 值被转换为一个字符串，并用空格填充使变量长度达到 8。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
PROC SQL;

SELECT count(prodcode)
INTO :numrow
FROM bluesky.stock;

%put The number of rows in the Stock table = &numrow;

SELECT title
INTO :title1 - :title&numrow;
```

**SAS 日志：**

```text
The number of rows in the Stock table =       30

486  PROC SQL;
487
488  SELECT  title
489  INTO    :title1 - :title&numrow;
NOTE: Line generated by the macro variable "NUMROW".
1    title
     ---
      22
      76
ERROR 22-322: Syntax error, expecting one of the following: ',', FROM, NOTRIM.

ERROR 76-322: Syntax error, statement will be ignored.
```

有多种替代方法可以克服这种情况。诸如 `%SYSVALF` 和 `%EVAL` 之类的函数可用于将宏变量转换为整数或执行整数运算。也可以使用 `%LEFT` 函数来消除前导空格。

**提示：** 可以使用自动宏变量 SQLOBS 来确定观测数，而不使用此处所用的计数。另一种替代方法是查询名为 *tables* 的字典表。两者的详细信息将在本章后面提供。

在下一个示例中，使用 `%SYSVALF` 函数消除了上一个示例中宏变量 numrow 的前导空格问题。将该值转换为整数后，成功生成了编号宏变量列表的终点。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
PROC SQL;

   SELECT  count(prodcode)
   INTO    :numrow
   FROM    bluesky.stock;

   %put The number of rows in the Stock table = &numrow;

   SELECT  title
   INTO    :title1 - :title%SYSVALF(&numrow,integer)
   FROM    bluesky.stock;
```

或者，可以将 `%LEFT` 选项应用于 numrow 宏变量，从而为 INTO 子句中的宏列表创建合适的替换变量。

```sas
%LET numrow = %LEFT(&numrow);
SELECT title
INTO :title1 - :title&numrow
FROM bluesky.stock;
```

**提示：** 还可以采用其他替代方法，例如使用格式选项来设置赋给宏变量的值的长度。不过，`%LEFT` 和 `%SYSVALF` 选项提供了更灵活的解决方案。

## 自动宏变量

SQL 过程在执行每条语句后会设置具有特定值的自动宏变量。与 PROC SQL 相关的自动宏变量有三个：SQLOBS、SQLRC 和 SQLOOPS，它们有助于控制 SQL 语句的执行。这些宏变量中的每一个都存储在全局宏符号表中。在使用 SAS/ACCESS 和 SQL Pass-Through 时，还会为其他自动宏变量赋值。

**提示：** 也可以在屏幕控制语言（SCL）程序中获取 SQLOBS、SQLRC 和 SQLOOPS 的值。本章后面关于 SCL 的部分提供了更多详细信息。

### SQLOBS

SQLOBS 变量会被更新以反映 SQL 过程语句所处理的行数。使用 SELECT、UPDATE、INSERT 和 DELETE 语句时都会更新它。在为一系列宏变量赋值时它非常有用，每个宏变量存储一列值。

下一个示例展示了一个查询，它为每个图书类别生成汇总统计信息。使用一个宏序列来存储每个图书类别的计数和求和函数值。SQLOBS 宏变量用于指示宏序列的范围。SQLOBS 变量的最终值用于设置 bookstat 宏内 DO 循环的终点。

**提示：** 使用 SQLOBS 时不需要 `%SYSVALF` 函数，因为该宏变量在显示时会自动修剪以消除前导空格。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
PROC SQL;

SELECT   category, count(s.category), sum(s.stock),
        sum(o.totsale), sum(o.quantity)
INTO     :cat1 - :cat&sqlobs, :cnt1 - :cnt&sqlobs, :stk1 -
        :stk&sqlobs,
        :sale1 - :sale&sqlobs, :qty1 - :qty&sqlobs
FROM     bluesky.stock s, bluesky.orders o
WHERE    s.prodcode = o.prodcode
GROUP BY category;

%macro bookstat;
%let space = ****;
%do i=1 %to &sqlobs;
  %put Category &i= &&cat&i,
       Number of books = &&cnt&i,
       Total stock = &&stk&i;
  %put   &space Total sales = $ &&sale&i
        &space Total quantity sold = &&qty&i;
  %put;
%end;
%mend;

%bookstat;
```

调用 SQL 过程时，SQLOBS 变量被赋予值 0。因此，如果在发出 PROC SQL 语句后立即创建一系列宏变量，则范围将是 1-0。宏变量范围的终点必须大于起点；1-0 的范围会在 SAS 日志中生成警告消息。下一个示例显示了首次执行上一个查询时出现的消息。

**SAS 日志：**

```text
WARNING: INTO Clause :cat1 thru :cat0 does not specify a valid sequence of
macro variables.
WARNING: INTO Clause :cnt1 thru :cnt0 does not specify a valid sequence of
macro variables.
WARNING: INTO Clause :stk1 thru :stk0 does not specify a valid sequence of
macro variables.
WARNING: INTO Clause :sale1 thru :sale0 does not specify a valid sequence of
macro variables.
WARNING: INTO Clause :qty1 thru :qty0 does not specify a valid sequence of
macro variables.
```




当查询重新执行时，SQLOBS 的值为 6，这是同一 SQL 块中该语句第一次执行所返回的行数。为避免这种情况，应在为编号宏变量列表赋值之前，针对该表执行 SELECT 语句。在下一个示例中，查询中添加了另一个 SELECT 语句，从而为程序的其余部分正确设置 SQLOBS 值。

**提示：** 为确保表中正确的行数存储在 SQLOBS 中，应在执行宏之前立即针对该表发出 SELECT 语句。可以向此 SELECT 语句添加 NOPRINT 选项以消除输出。

**注意：** 终止 SQL 过程的 QUIT 语句将重置 SQLOBS 值。

```sas
libname bluesky "C:\mydata\bluesky bookstore\";
PROC SQL;

SELECT    count(category)
FROM      bluesky.stock s, bluesky.orders o
WHERE     s.prodcode = o.prodcode
GROUP BY category;

SELECT    category, count(s.category), sum(s.stock),
          sum(o.totsale), sum(o.quantity)
INTO      :cat1 - :cat&sqlobs, :cnt1 - :cnt&sqlobs, :stk1 -
          :stk&sqlobs,
          :sale1 - :sale&sqlobs, :qnty1 - :qnty&sqlobs
FROM      bluesky.stock s, bluesky.orders o
WHERE     s.prodcode = o.prodcode
GROUP BY category;

%macro bookcat;
%let space = *****;
%do i=1 %to &sqlobs;
  %put Category &i= &&cat&i,
  Number of books = &&cnt&i,
  Total stock = &&stk&i;
  %put &space Total sales = $ &&sale&i
  &space Total quantity sold = &&qnty&i;
  %put;
%end;
%mend;

%bookcat
```

### SAS 日志：

```
Category 1= arts, Number of books = 7 , Total stock = 3855
***** Total sales = $ 15428.75 ***** Total quantity sold = 3760

Category 2= computer, Number of books = 6 , Total stock = 5250
***** Total sales = $ 81190 ***** Total quantity sold = 2529

Category 3= engineering, Number of books = 5 , Total stock = 12350
***** Total sales = $ 370327 ***** Total quantity sold = 7620

Category 4= general, Number of books = 6 , Total stock = 1600
***** Total sales = $ 13369.2 ***** Total quantity sold = 1190

Category 5= medicine, Number of books = 9 , Total stock = 6000
***** Total sales = $ 196333.8 ***** Total quantity sold = 4140

Category 6= science, Number of books = 6 , Total stock = 3400
***** Total sales = $ 60562.5 ***** Total quantity sold = 1895
```

**提示：** 在以下情况下，SQLOBS 会被设置为零：

- 在 PROC SQL 会话开始时。
- INSERT、DELETE、SELECT 或 UPDATE 语句无法访问表中的行。
- 由于语法错误导致 INSERT、DELETE、SELECT 或 UPDATE 语句失败。

### SQLRC

SQLRC 变量包含一个代码，该代码由 SQL 过程语句的执行返回，用于指示其成功或失败。下表总结了每个值及其含义。

| SQLRC 值 | 含义 | SQL 语句是否执行？ |
|---|---|---|
| 0 | 成功完成 SQL 语句，无错误或警告。 | 是 |
| 4 | 发出警告 | 是 |
| 8 | 遇到错误 | 否 |
| 12 | 遇到内部错误。请报告给 SAS Institute。 | 否 |
| 16 | 运行时遇到用户错误。 | 否 |
| 24 | 运行时遇到系统错误。 | 否 |
| 28 | 运行时遇到内部错误。请报告给 SAS Institute | 否 |

SQLRC 值为 16 的情况很难通过使用 VALIDATE 语句来调试，因为它们是在运行时遇到的。下一个示例包含一个查询，当将 VALIDATE 语句添加到 `SELECT` 语句时，该查询报告语法有效。然而，当运行此查询时，子查询返回多个值，并且 SAS 日志中会报告一条错误消息。

**SAS 日志：**

```
 974  LIBNAME bluesky "C:\mydata\bluesky bookstore";
 975  PROC SQL;

 976  VALIDATE
 977  SELECT *
 978  FROM bluesky.orders
 979  WHERE prodcode = (SELECT prodcode
 980                   FROM bluesky.stock
 981                   WHERE yrpubl = 2002);
 NOTE: PROC SQL: statement has valid syntax.

 982
 983  SELECT *
 984  FROM bluesky.orders
 985  WHERE prodcode = (SELECT prodcode
 986                   FROM bluesky.stock
 987                   WHERE yrpubl = 2002);
 ERROR: Subquery evaluated to more than one row.
```

系统错误也仅在运行时暴露，因为它们涉及诸如磁盘空间之类的系统资源，而这些资源只有在执行语句时才会被访问。

### SQLOOPS

`SQLOOPS` 变量在每次经过 `PROC SQL` 过程时都会更新。它与 `PROC SQL` 语句中的 `LOOPS` 选项相关。尽管 `SQLOOPS` 变量可以以与 `SQLOBS` 大致相同的方式用于分配宏变量序列，但使用它需要谨慎。每次循环经过该过程都会使 `SQLOOPS` 变量递增。因此，这些值远远超过报告产生的行数。

考虑下一个示例。`orders` 表中有 30 行，但 `SQLOOPS` 变量被赋值为 80。执行 `SELECT` 语句将涉及 80 次经过该过程。

**提示：** 检查 SQLOOPS 的值有时有助于确定一个 SQL 查询是否比另一个更高效。如果你还在 PROC SQL 调用语句中添加了 _METHOD 选项，则可以在 SAS 日志中查看每个查询的执行计划。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
PROC sql;

SELECT count(invoice)
   FROM bluesky.orders;
%put Number of loops = &SQLOOPS;
```

### SAS 日志：

```
Number of loops = 57
```

SQLOOPS 变量可用于限制查询消耗过多的计算机资源。这对于可能构建不正确的交互式 SQL 查询非常有帮助。例如，用户可能忘记在连接两个或多个表的 WHERE 子句中包含条件。如果表非常大，笛卡尔连接过程将花费过多时间。

在下一个示例中，*stock* 表中的行数从 *tables* 字典表中检索，并赋给宏变量 *rownum*。或者，也可以对 *stock* 表发出计数函数。*rownum* 变量用于设置后续 SELECT 语句的最大循环次数或经过次数。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
PROC SQL;

SELECT nobs
   INTO :rownum
   FROM dictionary.tables
   WHERE memname = 'STOCK' and libname = 'BLUESKY';
QUIT;

PROC SQL loops = &rownum;
SELECT *
   FROM bluesky.stock,
        bluesky.orders;
```

### SAS 日志：

```
NOTE: The execution of this query involves performing one or more Cartesian
      product joins that can not be optimized.
NOTE: PROC SQL statement interrupted by LOOPS=30 option.
```

**提示：** 上述查询从 tables 字典表中获取 stock 表中的观测数。本章后面将详细讨论字典表。

尽管此选项可能有助于防止无限处理，但 LOOPS 值必须确保不会停止合法处理。%EVAL 函数可与 rownum 宏变量值一起使用，以生成一个 LOOPS 值，该值是某个源表行数的倍数。

在下一个示例中，rownum 变量值乘以 10 以提供循环限制，而不是依赖来自 stock 表的计数。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
PROC SQL loops = %EVAL(&rownum*10);

SELECT *
FROM bluesky.stock,
     bluesky.orders;
```

### SAS 日志：

```
NOTE: The execution of this query involves performing one or more Cartesian
      product joins that can not be optimized.
NOTE: PROC SQL statement interrupted by LOOPS=300 option.
```

宏程序也可以从检查过多循环中受益。在下一个示例中，SQL 过程的循环被限制为 500。在宏 bookcat 中，添加了一项检查，以确保 SQLOBS 值小于循环限制。

**提示：** 上一个示例中添加到 PROC SQL 语句的 LOOPS= n 选项将所有后续 SQL 语句限制为 n 次迭代。在开发复杂程序时，这非常有帮助，尤其是那些使用大型表或数据集的程序。DATA 步中可用的自动变量 _N_ 以相同方式工作，限制通过 DATA 步的迭代次数或循环次数。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
PROC SQL loops = 500;

SELECT category, count(s.category)
FROM bluesky.stock s, bluesky.orders o
WHERE s.prodcode = o.prodcode
GROUP BY category;
```


```sas
SELECT category, count(s.category), sum(s.stock),
       sum(o.totsale), sum(o.quantity)
   INTO :cat1 - :cat&sqlobs, :cnt1 - :cnt&sqlobs, :stk1 -
        :stk&sqlobs,
        :sale1 - :sale&sqlobs, :qnty1 - :qnty&sqlobs
   FROM bluesky.stock s, bluesky.orders o
   WHERE s.prodcode = o.prodcode
   GROUP BY category;

%macro bookcat;
%let space= *****;
%do i = 1 %to &sqlobs;
   %if &sqlobs < loops %then
      %do;
         %put Category &i=  &cat&i,
              Number of books = &cnt&i ,
              Total stock = &stk&i;
         %put &space Total sales = $ &sale&i
              &space Total quantity sold = &qnty&i;
      %end;
   %end;
%mend;
```

## SAS 组件语言 (SCL) 用于用户输入

SAS 组件语言 (SCL)（前身为 SAS 屏幕控制语言）用于开发允许用户交互和输入的程序模块。它用于 SAS/AF、webAF 和 SAS/FSP 中，将程序与 FRAME 条目或图标关联起来。SCL 程序模块中可以包含 SQL 和 Base SAS 语句。

SCL 模块非常适合面向对象的开发。每个模块可以支持单一任务或功能，但可以被多种应用程序或 FRAME 条目复用或访问。此外，与 FRAME 条目关联的 SCL 程序模块可以轻松更改。

窗口变量（Window variables），即与 FRAME 组件（如文本输入框）相关联的变量，允许将用户指定的值传递给 SCL 模块。这些变量还显示由 SCL 程序生成的消息和值。

SAS 宏变量可以在 SCL 程序中引用，从而提供更大的灵活性。在当前会话中定义或存储在自动调用库（autocall libraries）中的宏变量均可在 SCL 程序中使用。

### SCL 程序结构

SCL 程序通常由三个部分或阶段组成，分别完成程序初始化、主处理终止。每个部分中包含一个或多个 SCL 语句。可以在任何 SCL 程序部分中添加额外的带标签的部分。如果标签与 FRAME 组件的名称匹配，则该组件和该部分会建立链接。否则，可以使用指定部分标签的链接语句（link statement）来引导程序执行该部分中包含的语句。

下图展示了一个在 SAS/AF 中构建的简单 FRAME，用于创建新表。有两个文本输入控制对象，一个用于输入新表名（dsn），另一个用于显示程序返回的消息（message）。在此示例中，在 bluesky 库中创建了一个名为 *orders_august* 的新表，并将确认消息发送到 message 文本框。与此 SAS/AF 示例关联的 SCL 程序展示在下图中的示例中。程序各部分的详细讨论见下文。

![](img/7f8c1489153dfbbd285318e55a852e80_423_0.png)

```scl
DECLARE Char(20) newname;

INIT:
    norec = 10;
    model="BLUESKY.ORDERS";
RETURN;

MAIN:
    newname=dsn.text ;
    if (exist('bluesky.'||newname)) then
        message.text = 'Table  '||newname||'  already exists.';
    else
    do;
        call new('bluesky.'||newname,model,norec,'N');
        message.text='Table  '||newname||'  has been created.';
    end;
RETURN;

TERM:
RETURN;
```

**提示：** 在 SAS/AF 中操作之前，已发出以下 LIBNAME 语句：

```
LIBNAME bluesky "c:\mydata\Bluesky bookstore\";
```

此库引用（libref）适用于本节的 SCL 程序的所有程序。

### 变量声明

为在 SCL 程序中使用而创建的变量可以在带标签的部分之外声明为字符型、数值型、列表或对象。在此示例中，用于保存用户在文本输入框（dsn）中输入的窗口变量的变量 *newname* 被声明为字符数据类型。

### INIT 部分

SCL 程序的 INIT 部分用于初始化应用程序。当 FRAME 首次打开时，它仅执行一次。在此期间，变量被初始化，宏变量值被导入，用户传递给 FRAME 条目的值被处理。

在我们的 FRAME SCL 示例的 INIT 部分中，设置了 *norec* 和 *model* 的值。*norec* 和 *model* 均用于 MAIN 部分中的 NEW 函数。

### MAIN 部分

SCL 程序的 MAIN 部分执行模块的任务或功能。字段值被验证，执行计算，并执行 SAS 语句。在此阶段，从 SAS 数据集或外部文件检索值。

每次按下我们 FRAME SCL 示例中的 CREATE 按钮图标时，SCL 程序的 MAIN 部分都会执行。程序使用点表示法将输入到 *dsn* 文本输入框中的字符串值分配给变量 *newname*。当输入字符串时，它构成 *dsn* 文本输入对象的 *text* 属性的值。

**提示：** 点表示法用于访问 SCL 对象的属性，其一般形式为：

```
object_name.attribute_name
```

EXIST 函数用于检查 bluesky 库中是否存在同名表。如果该表不存在，则通过 NEW 函数在 bluesky 库中创建该表。*Bluesky orders* 表作为新表结构的模型，变量 *norec* 控制表中创建的空行数。NEW 和 EXIST 函数的详细信息可在 *SAS Component Language: Reference* 中查阅。

指示表是否已存在或新表已创建的消息显示在 message 文本输入框中。使用点表示法将 message 对象的文本属性分配给相应的消息。

**提示：** SCL 程序的 MAIN 部分在每次选中关联 FRAME 中的 CREATE 按钮时执行。*newname* 变量在此处初始化而不是在 INIT 部分中初始化，以便每次 MAIN 部分执行时，*newname* 变量都会用 *dsn* 文本框中的当前表名进行更新。

### TERM 部分

SCL 程序的最后一个阶段是 TERM 部分。在此处理阶段中，SAS 数据集和外部文件被更新并关闭，创建的 SCL 列表和对象被删除。此外，可以将 SCL 变量值导出到宏变量中，以供其他程序使用。

在我们的 FRAME SCL 示例中，TERM 部分不包含任何语句。在这种情况下，TERM 部分是可选的。

### SCL 程序中的 SQL 语句

SQL 语句可以在 SCL 程序的 SUBMIT 块中使用。该块中包含的语句可以直接传递给 SQL 过程，从而无需 PROC SQL 或 QUIT 语句。

在开始的 SUBMIT 语句中有几个可用选项，包括 CONTINUE 和 STATUS。CONTINUE 选项导致处理在块内语句执行完成后返回到 SCL 程序。处理从 endsubmit 语句后的第一个 SCL 语句重新开始。STATUS 选项给出显示 submit 块状态的消息。

**提示：** 虽然可以在 SUBMIT 块中包含 PROC SQL 和 QUIT 语句，但通过 SCL SUBMIT 语句上的 SQL 选项可以提高处理效率。

下一个示例展示了一个使用 SQL 语句生成列表的 SCL 程序，该列表包含 Bluesky *stock* 表中每个标题的条目。创建了一个名为 *tablist* 的表，并用 Bluesky *stock* 表中的标题填充该表。然后，如下面第二个示例所示，*tablist* 表中的每个观测值都被添加到一个 tables 对象（*tables*）中。

**提示：** OPEN 语句无法访问视图，因此必须创建一个表。

```
INIT;

   submit continue sql;

      DROP table bluesky.tablist;

      CREATE table bluesky.tablist as
         SELECT title
           FROM bluesky.stock;

   endsubmit;

MAIN:
   titles = open('bluesky.tablist','I');
   if titles >0 then
   do;

      nv = attrn(titles,'nobs');
      namenum=varnum(titles,'title');

      tablist=makelist();

      do i = 1 to nv;

         var = fetchobs(titles,i);
         tabname = getvarc(titles,namenum);
         rc = insertc(tablist,tabname,i);

      end;

      tables.items=tablist;
      rc = close(titles);
   end;
```





```
else
  _msg_ = sysmsg();
  RETURN;
TERM:
  RETURN;
```

该列表完全在内存中维护，本质上是动态的。列表的长度取决于条目的数量，而一次显示时无需滚动即可显示的条目数量则取决于列表框的 size 属性。在本例中，使用 ATTRN 函数获取 tablist 表中的观测数，该数值控制要显示的条目数量。tables 对象属性 items 通过点符号被赋值为要显示的条目的值。生成的库存图书列表如下图所示。

提示：INIT 部分仅在调用 FRAME 时执行一次。因此，上述 SQL 过程生成的列表在初始化之后无法再动态更改。

![](img/7f8c1489153dfbbd285318e55a852e80_427_0.png)

## 在 SQL 语句中使用替换变量

输入到 FRAME 中文本输入框等对象中的变量，可以在 SUBMIT 块内的 SQL 语句中引用。当变量包含在 SELECT 语句的子句中时，变量前要加一个 & 符号。如果变量是某个需要字符串的比较的一部分，则变量名和 & 符号要用双引号括起来。

下图对上一个示例进行了扩展，允许用户输入要从 *stock* 表中选择的列名。在本例中，用户输入了作者姓氏列（`auth_lst`）；按下回车键后，列表框会显示 *stock* 表中该列的内容。

![](img/7f8c1489153dfbbd285318e55a852e80_428_0.png)

列名被输入到一个 `name` 属性为 `col` 的文本输入框中，该名称与下一示例所示 FRAME 所关联的 SCL 程序中带标签的 `COL` 部分相匹配。`SUBMIT` 块被包含在带标签的部分中，因此每次文本输入框中的值发生变化时，都会重新发出 `SELECT` 语句。文本输入对象的 `text` 属性通过点符号被赋给 `SELECT` 语句中使用的 *colname* 变量。

```
DCL Char(20) colname;

COL:
  colname = col.text;
  submit continue sql;

    DROP table bluesky.colvalue;

  CREATE table bluesky.colvalue as
  SELECT &colname
    FROM  bluesky.stock;

 endsubmit;
RETURN;

MAIN:
  datasets = open('bluesky.COLVALUE','I');
  if datasets > 0 then
    do;
      nv = attrn(datasets,'NOBS');
      colvalue = makelist();
      do i = 1 to nv;
        var = fetchobs(datasets,i);
        tabname = getvarc(datasets,1);
        rc = insertc(colvalue,tabname,i);
      end;
      tables.items = colvalue;
      rc = close(datasets);
    end;
  else
    _msg_ = sysmsg();
    RETURN;

TERM:
  return;
```

## 宏变量

宏变量的解析发生在编译 SCL 程序时。程序执行时，可以使用 SYMGET 或 SYMGETN 函数检索宏变量的值。

自动宏变量 SQLOOPS、SQLOBS 和 SQLRC 的值可以通过 SYMGET 函数获取。不过，观测数和其他数据集属性也可以通过 ATTRN 函数获取。

**提示：** 如果宏变量名被设置为与窗口变量相同的名称，则必须使用 &&（“与”的布尔符号）将值的解析传递给宏处理器。SYMGET 和 SYMPUT 函数都可用于在执行时检索宏变量的值。

## **CONTROL 语句**

CONTROL 语句用于控制 SCL 程序中带标签的程序部分的执行方式。在带标签的程序部分的 SUBMIT 块中使用 SQL 时，有几个与为窗口变量输入的值相关的选项非常重要。

- 1. **LABEL | NOLABEL**

  窗口变量部分中的语句每次变量值发生变化时都会执行。要使此选项生效，SCL 部分必须与窗口变量对象使用相同的名称作为标签。SCL 程序的 MAIN 部分只有在所有窗口变量部分都成功执行后才会执行。默认情况下，FRAME SCL 程序以 CONTROL LABEL 选项运行。

- 2. **ERROR | NOERROR**

  如果 CONTROL 语句中还包含 ERROR 选项，则当窗口变量值无效时也可以执行语句。默认设置为 CONTROL NOERROR，以防止在遇到无效值时执行 MAIN 部分中的语句。

- 3. **ALWAYS | NOALWAYS**

  当此选项设置为 ALWAYS 时，无论为窗口变量输入的值有效还是无效，MAIN 部分都会执行。当设置 NOALWAYS 选项时，窗口变量值必须有效，并且用户必须按 ENTER 键或功能键才能开始执行 MAIN 部分。默认情况下，SAS/AF 或 FSEDIT 应用程序设置为 NOALWAYS 选项。

有关 CONTROL 语句选项的完整列表，请参阅 SAS Screen Control Language Reference。

**提示：** 每次输入字段值后按下 ENTER 或 RETURN 键或功能键时，MAIN 部分都会执行。

## **htmSQL**

可以通过任何标准浏览器查看的 HTML 页面可以包含 htmSQL 形式的 SQL 查询。这使得用户可以直接从 Web 页面使用 SELECT、INSERT 和 UPDATE 等 SQL 语句动态地与表和视图交互。HTML 页面还可以包含其他语言（如 JavaScript），为 Web 页面添加丰富的功能。

从 Web 页面发出的所有 htmSQL 语句都会提交给 SAS/SHARE 服务器进行处理。用户只需要 Web 浏览器软件。这使得基于 Web 的交互式报表和数据录入系统易于分发。

提示：htmSQL 文件的扩展名为 .hsql；它们既可以通过 HTML 表单或 URL 从 Web 调用，也可以从命令行提示符调用。

## htmSQL 程序形式

htmSQL 输入文件由一个或多个部分组成，每个部分以用花括号括起来的指令开始，以同一指令前加斜杠的形式结束。指令提供有关如何处理 SQL 语句以及如何显示结果的说明。

SQL 语句包含在 htmSQL 输入文件的 QUERY 和 UPDATE 部分中。遇到 SQL 语句时，会将其直接发送到 SAS/SHARE 服务器进行处理。

提示：htmSQL 输入文件可以包含许多 SQL 语句，但每条 SQL 语句必须括在 {sql} 和 {/sql} 之间，并位于 QUERY 或 UPDATE 部分内。

下表汇总了 htmSQL 中用于处理 SQL 语句的指令以及它们可以出现的部分。

| 指令 | 部分 |
|---|---|
| {* } | 查询、更新 |
| {eachrow} | 查询 |
| {error} | 更新 |
| {include} | 不能出现在任何部分内 |
| {label} | 查询、更新 |
| {library} | 查询、更新 |
| {norows} | 查询 |
| {query} | 查询 |
| {sql} | 查询、更新 |
| {success} | 更新 |
| {update} | 更新 |

## **QUERY 部分**

QUERY 部分由 {query} 和 {/query} 指令界定。SAS/SHARE 服务器和可用的库通过 {query} 指令指定，如有需要还可同时指定用户 ID 和密码。每个 QUERY 部分内包含一个或多个 SQL 部分与 EACHROW 部分的组合。QUERY 部分内还可以包含一个可选的 NOROWS 部分。

下一个示例展示了一个 htmSQL 输入文件，其 QUERY 部分包含 SQL、NOROWS 和 EACHROW 部分。一个只含单条 SELECT 语句的 SQL 部分检索 stock 表的行，并在检索过程中对 price 列应用格式。NOROWS 部分仅在查询未检索到任何行时执行。

```text
{*---------------------------------------------------------------------*}
{* File name:     LIST.HSQL                                           *}
{* Description : This htmSQL input file lists the book titles         *}
{*---------------------------------------------------------------------*}

<html>

<head>
  <title>Bluesky Publishing Titles</title>
</head>

<body bgcolor="white">
<center>

<h1>Bluesky Book Titles
</h1>

{*---------------------------------------------------------------------*}
{* start the query section                                            *}
{* connect to the server and use a query to select the entries in     *}
{* the stock table                                                    *}
{*---------------------------------------------------------------------*}

{query server="susieq.shr1"}

  {sql}
    SELECT isbn, title, auth_fst, auth_lst,
           category, stock, yrpubl, prodcode, price format=6.2
    FROM   bluesky.stock
  {/sql}
```




(*---------------------------------------------------------------------*)
(* Set up a norows section which executes if the query does not        *)
(* retrieve any                                                         *)
(* rows                                                                 *)
(*---------------------------------------------------------------------*)

(norows)
  There are no entries in the Bluesky Publishing Stock table.
  <p>Click the <b>New Entry</b> button to enter a book.
  <p>
  <table>
    <tr>
      <td><form action="enter.html" method="post">
        <input type="submit" value="New Entry"></form></td>
    </tr>
  </table>
(/norows)

(*---------------------------------------------------------------------*)
(* Create a table and add column headings                              *)
(*---------------------------------------------------------------------*)
<table border="5">
  <tr>
    <th> ISBN</th>
    <th> Title</th>
    <th> Author </th>
    <th> Category </th>
    <th> Stocked </th>
    <th> Publ. </th>
    <th> Product Code </th>
    <th> Price </th>
  </tr>

(*---------------------------------------------------------------------*)
(* Set up an eachrow section.                                          *)
(* Get the query results one row at a time and place into table        *)
(*---------------------------------------------------------------------*)
(eachrow)
  <tr>
    <td>&isbn</td>
    <td>&title</td>
    <td>&auth_fst &auth_lst</td>
    <td>&category</td>
    <td align=right>&stock</td>
    <td>&yrpubl</td>
    <td>(&amp;procdate)</td>
    <td align=right>(&amp;price)</td>
  </tr>
{ /eachrow}
</table>
<p>

/*------------------------------------------------------*/
/* End the query section                              */
/*------------------------------------------------------*/

{/query}

</center>
</body>
</html>

## SQL 部分

SQL 部分包含单个查询或 SELECT 语句。SELECT 语句可以包括对列名和表名的具体引用，也可以包括在 htmSQL 处理时解析的变量引用。本书中讨论的所有有效 SELECT 语句都可以添加到 SQL 部分。

提示：price 列的格式通过 SQL 部分中 SELECT 语句的 format 选项设置。所有标准 SAS 格式都可以在 SELECT 语句中使用。

## EACHROW 部分

如果 SQL 部分中的查询返回一行或多行，则处理 EACHROW 部分。检索到的结果一次一行地传递给 EACHROW 部分，引用变量将替换为检索到的查询结果当前行中的相应值。然后根据本节中包含的详细信息对结果进行格式化。格式选项可以包括任何有效的 HTML 标签、文本字符串以及列名的变量引用。

下表是上述 htmSQL 输入文件的 EACHROW 部分的结果。所示表格使用 EACHROW 部分中的格式信息逐行构建。

## Bluesky 图书书名

| ISBN | 书名 | 作者 | 类别 | 库存 | 出版年份 | 产品代码 | 价格 |
|---|---|---|---|---|---|---|---|
| 1-7890-1072-1 | 装饰艺术 | Greg Evans | 艺术 | 1500 | 1999 | 300678 | 16.95 |
| 1-7890-2878-7 | 终极哲学 | Cory Johnson | 艺术 | 100 | 1999 | 300456 | 9.50 |
| 1-7890-1256-2 | 美国的民主 | Jeff Thompson | 艺术 | 55 | 2003 | 300289 | 36.00 |
| 1-7890-5477-x | 地下经济 | Arlene Tee | 艺术 | 1000 | 2000 | 300680 | 14.50 |
| 1-7890-1209-0 | 计算机程序设计艺术 | Corinna Keenmon | 计算机 | 1600 | 1999 | 500120 | 34.50 |
| 1-7890-1378-x | 计算机新用户指南 | Jennifer Mathson | 计算机 | 350 | 2003 | 500127 | 26.25 |
| 1-7890-7648-x | Visual Basic 入门 | Denise Kizer | 计算机 | 600 | 2003 | 500168 | 34.00 |
| 1-7890-5634-9 | 用计算机创业 | Roy Wilson | 计算机 | 1000 | 2002 | 500238 | 22.25 |
| 1-7890-3473-6 | 计算机科学导论 | April Jensen | 计算机 | 1000 | 2002 | 500890 | 32.50 |
| 1-7890-2829-9 | 计算机：初学者指南 | Rosanna Marossy | 计算机 | 100 | 2000 | 500500 | 23.50 |
| 1-7890-3245-8 | 工程基础设施建模 | Merrill Frank | 工程 | 2400 | 1999 | 200345 | 54.98 |
| 1-7890-1290-2 | 空间科学 | Ian Bishop | 工程 | 1500 | 2001 | 200145 | 56.25 |
| 1-7890-5698-5 | 水资源管理 | Brian Kerwin | 工程 | 6000 | 2001 | 200678 | 45.00 |
| 1-7890-1267-8 | 材料科学 | Andrew Bole | 工程 | 50 | 2000 | 200507 | 74.50 |
| 1-7890-4578-9 | 生活中的风险——% 收益还是损失？ | Paul Smith | 综合 | 1000 | 2000 | 600123 | 14.30 |
| 1-7890-3468-x | 女性作家 | Alex Paul | 综合 | 1000 | 2000 | 600780 | 8.60 |
| 1-7890-2390-4 | 希腊及更远 | Clark Foutz | 综合 | 398 | 2000 | 600451 | 12.50 |
| 1-7890-3278-4 | 登山技能 | Chris Lillard | 综合 | 200 | 2000 | 600489 | 5.50 |
| 1-7890-3007-2 | 大师 | Alexander Dixon | 综合 | 100 | 2000 | 600125 | 6.95 |
| 1-7890-4578-9 | 10% 解决方案 | Gabe Haney | 医学 | 400 | 1999 | 400457 | 74.65 |
| 1-7890-5475-3 | 藏医 | Wendy Perry | 医学 | 2000 | 2000 | 400128 | 34.00 |
| 1-7890-3467-1 | 药物与维护 | David Barry | 医学 | 30 | 2000 | 400345 | 86.00 |
| 1-7890-7893-8 | 非常规疗法 | Debbie Hedge | 医学 | 1000 | 2003 | 400102 | 55.00 |
| 1-7890-3479-5 | 国家医学图书馆 | Robert Saravit | 医学 | 35 | 2001 | 400178 | 65.75 |
| 1-7890-3891-x | 学校医学教育 | Beth Miller | 医学 | 300 | 2000 | 400100 | 43.75 |
| 1-7890-4567-3 | 科学与自然之书 | Allison Clark | 科学 | 1000 | 2003 | 100890 | 69.00 |
| 1-7890-3478-7 | 数学中的自由思考 | Ken McMurry | 科学 | 900 | 2001 | 100601 | 26.25 |
| 1-7890-1280-5 | 科学与技术 | Kay Davis | 科学 | 200 | 2002 | 100406 | 15.00 |
| 1-7890-5678-0 | 生物学 | Lisa Sharr | 科学 | 500 | 2000 | 100345 | 65.00 |
| 1-7890-2876-0 | 地质学：火山 | Jena Richardson | 科学 | 400 | 2001 | 100340 | 18.00 |

默认情况下，SQL 部分中的查询检索到的所有行都会传递给 EACHROW 部分，并格式化后输出。如果在 eachrow 指令中设置 last=n 选项，则只检索 n 行。或者，可以设置 first=n 选项，指示 EACHROW 部分从检索到的第 n 行开始。

**提示：** last 和 first 选项互斥；如果同时指定两者，则以 EACHROW 指令上后设置的选项为准。

## NOROWS 部分

NOROWS 部分包含当查询未返回任何结果时要处理的一个或多个步骤。消息或操作可以作为 NOROWS 部分的一部分。

下图显示了执行上述 htmlSQL 输入文件的 NOROWS 部分时显示的 HTML 页面。如果按下“New Entry”按钮，则会执行 enter.hsql 输入文件，显示一个可以输入新书的 HTML 页面。

![](img/7f8c1489153dfbbd285318e55a852e80_436_0.png)

**提示：** enter.hsql 程序及相关 HTML 网页包含在本节后面。

## UPDATE 部分

UPDATE 部分由 {update} 和 {/update} 指令界定。SAS/SHARE 服务器和可用库通过 {update} 指令指示，如果需要，还要提供用户 ID 和密码。每个 UPDATE 部分至少需要一个 SQL 部分；还可以包含 ERROR 和 SUCCESS 部分。

在下一个示例中，显示了一个包含 UPDATE 部分的 htmSQL 输入文件，该 UPDATE 部分包括 SQL、SUCCESS 和 ERROR 部分。带有单个 INSERT 语句的 UPDATE 部分将用户交互式输入到 HTML 表单中的图书详细信息添加进去。调用此 htmSQL 文件时，用户输入的值会传递给它。如果 INSERT 语句成功，则执行 SUCCESS 部分；否则执行 error 部分。

```
{*---------------------------------------------------------------------*}
{* File name:    ADD.HSQL                                              *}
{* Description:  This htmSQL input file adds a new book in the         *}
{*               stock table from information entered into            *}
{*               the webpage generated from enter.hsql                *}
{*---------------------------------------------------------------------*}

<html>

<head>
    <title>Bluesky Publishing Company</title>
</head>

<body bgcolor="white">

<h1>Add Stock</h1>

<p>
{*---------------------------------------------------------------------*}
{* start the update section                                            *}
{* connect to the server and use an INSERT statement to add a          *}
{* new book to the stock table                                         *}
{*---------------------------------------------------------------------*}

{update server="susieq:5010"}

    {sql} insert into bluesky.stock
          set isbn={&isbn},
              title={&title},
              auth_fst={&auth_fst},
              auth_lst={&auth_lst},
              category={&category},
              reprint={&reprint},
              stock={&stock},
              yrpubl={&yrPubl},
```



```
prodcode=&{&prodcode},
price=&{&price}
{/sql}

/*---------------------------------------*/
/* set up an error section which executes if the INSERT
/* statement fails
/*---------------------------------------*/

{error}
<b>添加失败。
</b>
{/error}

/*---------------------------------------*/
/* set up a success section which executes if the INSERT statement
/* succeeds
/*---------------------------------------*/

{success}
<b>已为“{$title}”添加条目
</b>
{/success}

{/update}
/*---------------------------------------*/
/* end the update section
/*---------------------------------------*/

</body>
</html>
```

## SQL 部分

UPDATE 部分可以发出 SQL 数据操作语句，包括 ALTER、CREATE、DELETE、DROP、INSERT 和 UPDATE 语句。INSERT 和 UPDATE 语句可以包含具体值，也可以包含变量引用。此外，所有语句都可以包含变量引用，用于替代列名和表名。

**提示：** 通过在 htmSQL 配置文件中指定 READONLY 选项，可以禁用更新操作。

## ERROR 部分

ERROR 部分包含一个或多个在 UPDATE 部分的 SQL 语句失败时处理的步骤。失败由非零返回代码指示。

提示：当遇到非零返回代码时处理的该部分由 sql 指令上设置的 EMPTY 选项控制。此选项的默认设置为“error”，如果遇到失败，处理将转移到 ERROR 部分。如果 empty 选项设置为“success”，如果遇到失败，处理将转移到 SUCCESS 部分。

## SUCCESS 部分

SUCCESS 部分包含一个或多个在 UPDATE 部分的 SQL 语句成功时处理的步骤。成功由返回代码 0 指示。

## 变量引用

包含在查询部分和更新部分中的 SQL 语句可以使用变量引用替代列名。在 SQL 语句传递给 SAS/SHARE 服务器处理之前，会解析所有变量引用。

在下图中，用户输入要添加到 Bluesky Publishing 库存表中的新书的具体信息。当按下 ADD 按钮时，这些值将被传递给前例中显示的 add.hsql 文件，解析 UPDATE 部分中包含的每个变量引用。

![](img/7f8c1489153dfbbd285318e55a852e80_439_0.png)

用于生成上述表单的 htmSQL 输入文件包含在下一个示例中。请注意，此文件包含单个 QUERY 部分，其中包括多个 SQL 部分。SQL 语句提供下拉框的值列表，与标题、作者、类别和重印值相关。作者和标题下拉框仅提供信息，并为用户提供库存表中当前标题和作者的列表。类别和重印下拉框允许用户从列表中为每个项目选择分配的值。

```html
{*----------------------------------------------------------------------*}
{* File name:    ENTER.HSQL                                              *}
{* Description: this htmSQL input file collects the information          *}
{* required to add a new book to the stock table.  The                  *}
{* information here is passed to the add.hsql                           *}
{* file for processing.                                                 *}
{*----------------------------------------------------------------------*}

<html>

<head>
  <title>Bluesky Publishing Company</title>
  <script language="JavaScript" type="text/javascript"
src="/lib/global.js"></script>
</head>

<body bgcolor="white">

{*----------------------------------------------------------------------*}
{* If the ADD button is pressed, the add.hsql file will be              *}
{* processed using the values entered in the form.                      *}
{*----------------------------------------------------------------------*}

<h1>添加新库存</h1>
<p>
<p>

<form action="add.hsql" method="post">

{*----------------------------------------------------------------------*}
{* Start a query section                                                *}
{*----------------------------------------------------------------------*}

{query server="susieq:5010"}

<p>
<left>

<table border="5">

<tr align="left">
    <th> 输入新标题</th>
</tr>

<td align="left">

    <input name="title" size="80" value="">

</td>

(*----------------------------------------------------------------------*)
(* use a query to select all current titles in the stock table          *)
(* and add them to the drop down list for viewing                       *)
(*----------------------------------------------------------------------*)

<td align="left">

{sql}

    SELECT distinct title  as sel
    FROM bluesky.stock
{/sql}

<select name="titles" size="1">
    <option value="" size="100" selected>-    当前标题    -
    {eachrow}
    <option>{&sel}
    {/eachrow}
</select> <br><p>
</td>
</table>

<p>
<p>
<p>

(*----------------------------------------------------------------------*)
(* Create a table for the author names and apply headings               *)
(*----------------------------------------------------------------------*)
<table border="5">

<!-- column headings -->

<tr align="left">
	<th>作者名</th>
	<th>作者姓</th>
</tr>

<td align "left">
	<input name="auth_fst" size="40" value="">
</td>
<td align "left">
	<input name="auth_lst" size="40" value="">
</td>

{/*------------------------------------------*/}
{/* use a query to select all current authors in the stock table  */}
{/* and add them to the drop down list for viewing  */}
{/*------------------------------------------*/}

<td align "left">

{sql}
SELECT distinct (auth_lst||', '||auth_fst) as sel
FROM bluesky.stock
ORDER BY auth_lst, auth_fst
{/sql}

<select name="authors" size="1">
	<option value="" size="40" selected>-> 当前作者 - {eachrow}
	<option >{$sel}
	[/eachrow]
</select> <br><p>

</td>
</table>

{/*------------------------------------------*/}
{/* Create a table for the ISBN & Publication year.  Apply a  */}
{/* heading to each.  */}
{/*------------------------------------------*/}
<p>
<p>
<p>
<p>

<table border="5">

<!-- column headings -->

<tr align="left">
    <th>ISBN</th>
    <th>出版年份</th>
</tr>

<tr>
    <td align="left">
        <input name="isbn" size="60" value=""><br>
    </td>

    <td align="right">
        <input name="yrpubl" size="10" value="">
    </td>
</table>
<p>
<p>
<p>

(*-----------------------------------------------------------------*)
(* Create a table for the Product Code, Stock Printed, Price,      *)
(* Category and reprint cutoff. Apply headings to each text        *)
(* box and drop down box                                           *)
(*-----------------------------------------------------------------*)
<table border="5">

<tr align="left">
    <th>产品代码</th>
    <th>初始印制库存</th>
    <th>价格</th>
    <th>类别</th>
    <th>重印截止日期</th>
</tr>

<td align="left">
    <input name="prodcode" size="20" ><br>
</td>

<td align="left">
    <input name="stock" size="20" ><br>
</td>

<td align "right">
    <input name="price" size="20" ><br>
</td>

{*---------------------------------------------------------------------*}
{* use a query to populate the drop down category list                  *}
{*---------------------------------------------------------------------*}

<td align "left">
    {sql}
        SELECT distinct category as sel
        FROM bluesky.stock
        ORDER BY category
    {/sql}
    <select name="category" size="1">
    <option value="" selected>- 请选择一项 -

    {eachrow}
        <option >{&sel}
    {/eachrow}

    </select> <br><p>
</td>

{*---------------------------------------------------------------------*}
{* use a query to populate the drop down reprint list                   *}
{*---------------------------------------------------------------------*}
<td align "left">
    {sql}
        SELECT reprint as sel
        FROM bluesky.reprint
        ORDER BY reprint
    {/sql}

    <select name="reprint"  size="1">
    <option value="" selected>- 请选择一项 -

    {eachrow}
        <option >{&sel}
    {/eachrow}

    </select> <br><p>

</td>
</tr>
</table>
```





```
</center>
<p>
{*---------------------------------------------------------------------*}
{* create an ADD button which will invoke add.hsql and pass the        *}
{* values                                                              *}
{* entered and selected on this form                                   *}
{*---------------------------------------------------------------------*}
<input type="submit" value="Add"></td>
<input type="reset"   value="Reset Form">
{/query}
</center>
</body>
</html>
```

提示：在测试带有更新部分的 htmSQL 输入文件时，我发现从命令行调用 htmSQL 很方便。这通常比将所有数据输入到表单中（例如前面“添加新库存”表中的表单）更快、更简单。最后所示代码示例中的 htmSQL 输入文件可以通过一条为每个变量引用提供值的命令来处理：

```
htmsql add.hsql "title=The Age of
Reason&auth_fst=Bill&auth_lst=Newman&isbn=1-7890-1162-
2&yrpubl=2003&prodocode=300982&stock=100&price=10.50&
category=arts&reprint=A" >add.html
```

如果更新成功，html 页面将显示成功消息；否则将显示错误消息。

在发出该命令之前，SAS/SHARE 服务器必须处于运行状态。该命令必须在 htmsql 可执行文件所在的目录中发出，或者你必须将 PATH 环境变量设置为该目录。

## 字典表

字典表提供与当前 SAS 会话关联的 SAS 数据逻辑库、数据集、系统选项、宏和外部文件的信息。尽管它们被称为表，但它们实际上是一组动态只读视图，每次访问时都会自动更新。字典表可以在 PROC SQL 查询或视图中像其他表和视图一样被引用。它们也是 SASHELP 视图的基础。

在为字典表编译来自当前 SAS 会话的信息之前，可能会执行一个或多个 SAS 进程，包括创建额外的视图。因此，在构造引用字典表的查询时必须小心。精心构造的 SELECT 语句可以限制返回的变量，并将 WHERE 子句聚焦于仅所需的信息，从而减少处理量。

**提示：** 许多从字典表中选择数据的 SQL 查询也可以通过 SCL 函数获得。只要可能，就应在 submit 块中使用 SCL 函数而不是 SQL 语句，因为 SCL 函数效率更高。有关更多信息，请参阅 SAS Screen Control Language Reference。

DESCRIBE TABLE 语句可以应用于任何字典表，以确定表中的列。字典表中的每一列都关联了一个描述性标签，以便于使用。

下面示例中包含的 SELECT 语句查询 *members* 字典表，以生成 SAS 数据逻辑库中的 SAS 文件列表。列标题是所选列的默认标签。

**提示：** 要查询字典表，请添加 DICTIONARY 作为表限定符；不需要 LIBNAME 语句。

```
PROC SQL outobs=10;

TITLE1   'Dictionary.Members Sample Listing ' ;
SELECT   memname, memtype
FROM     dictionary.members;
```

### Dictionary.Members 示例列表

| 成员名称 | 成员类型 |
| :--- | :--- |
| ADDRESS | DATA |
| ALLORDERS | VIEW |
| ARTS | VIEW |
| CLIENT | DATA |
| COMPANY | DATA |
| CONTACTS | DATA |
| COPYORDERS | DATA |
| CURRENCY | DATA |
| NEWCOMP | DATA |
| NEWORDER | DATA |

**提示：** 许多字典表会返回大量行。如果你想打印某个表的示例列表，请在 PROC SQL 语句中添加 OUTOBS 选项以限制报告的行数。另外，尽可能使用 WHERE 子句，仅选择必要的变量或将搜索限制在特定逻辑库。

**SAS/ACCESS 和 SQL Pass-Through Facility 用户：** 当 SAS 会话中存在活动的 DBMS libref 时，前面的提示尤其重要。否则，你的查询可能会返回整个数据库的信息！

这些字典表在交互式程序中很有用，因为它们提供了有价值的信息。它们会根据当前 SAS 会话的信息进行更新。下表汇总了可用的字典表。SAS 9 版本中新增的所有表都已高亮显示。

| 字典表名称 | 内容说明 |
|---|---|
| catalogs | 目录信息，包括 SASUSER 和 SASHELP 目录的详细信息。 |
| check_constraints | 关于检查约束的信息 |
| columns | 表、视图和 SAS 数据集中定义的列的详细信息。 |
| constraint_column_usage | 与完整性约束关联的列的信息 |
| constraint_table_usage | 与完整性约束关联的表的信息 |
| dictionaries | 所有 DICTIONARY 表的信息 |
| engines | 可用的引擎 |
| extfiles | 逻辑库和目录的目录路径位置。 |
| formats | 当前可访问的格式和输入格式 |
| goptions | 关于当前定义的图形选项的信息 |
| indexes | 为表和 SAS 数据集定义的索引的详细信息。 |
| libnames | 当前定义的 SAS 数据逻辑库 |
| macros | 已定义宏变量的当前设置和作用域。 |
| members | 当前定义的 SAS 数据逻辑库中存储的所有对象的信息 |
| options | 所有 SAS 会话和系统选项的当前设置。 |
| referential_constraints | 关于引用完整性约束的信息 |
| styles | 关于已知 ODS 样式的信息 |
| tables | 关于表和数据集的行/观测数、列和其他详细信息。 |
| table_constraints | 关于已知表中定义的完整性约束的信息 |
| titles | 当前设置的标题和脚注。 |
| views | 所有已定义视图的名称。 |

**提示：** 只有当前 SAS 会话中由 LIBNAME 语句标识的逻辑库才包含在字典表中。不需要标识诸如 SASUSER 或 WORK 之类的标准 SAS 逻辑库。

每个字典表的详细说明见附录 B“字典表说明”。最常访问的表的简要说明和使用示例包含以下部分。

## Members

*members* 字典表包含当前 SAS 会话中定义的每个逻辑库的每个成员的信息。下一个示例包括使用 DESCRIBE 命令生成的 *members* 表的列报告。

```
PROC SQL;
DESCRIBE TABLE dictionary.members;
```

### SAS 日志：

```
NOTE: SQL table DICTIONARY.MEMBERS was created like:

create table DICTIONARY.MEMBERS
  (
    libname char(8) label='Library Name',
    memname char(32) label='Member Name',
    memtype char(8) label='Member Type',
    dbms_memtype char(32) label='DBMS Member Type',
    engine char(8) label='Engine Name',
    index char(32) label='Indexes',
    path char(1024) label='Path Name'
  );
```

**提示：** *members* 字典表中的 dbms_memtype 列是 SAS 9 版本新增的。

下一个示例包括一个 SELECT 语句，用于生成 Bluesky 逻辑库中名称包含 *order* 的成员的基本信息。报告内容包括成员名称和类型，以及路径和关于索引的是/否指示符。为 index 和 path 列添加了格式，以限制每一列的大小。

```
PROC SQL;

TITLE1   'Bluesky library member information - ORDER tables';
SELECT   memname, memtype,
         index format=$10.,path format=$30.
FROM     dictionary.members
WHERE    libname = 'BLUESKY'
         and memname like 'ORDER%';
```

### Bluesky 逻辑库成员信息 - ORDER 表

| 成员名称 | 类型 | 索引 | 路径名称 |
| :--- | :--- | :--- | :--- |
| ALLORDERS | VIEW | no | C:\mydata\bluesky bookstore |
| COPYORDERS | DATA | yes | C:\mydata\bluesky bookstore |
| NEWORDER | DATA | no | C:\mydata\bluesky bookstore |
| NEW_ORDER | DATA | no | C:\mydata\bluesky bookstore |
| ORDER | DATA | no | C:\mydata\bluesky bookstore |
| ORDERPEND | DATA | yes | C:\mydata\bluesky bookstore |
| ORDERS | DATA | no | C:\mydata\bluesky bookstore |
| ORDER_2001_2002 | DATA | no | C:\mydata\bluesky bookstore |
| REORDER | DATA | no | C:\mydata\bluesky bookstore |

> 提示：在尝试匹配 libname、memname 或 memtype 时，WHERE 子句中的封闭字符字符串必须为大写。

## Columns

*columns* 字典表提供 SAS 会话已知的每个表所定义列的详细信息。下一个示例包括使用 DESCRIBE 命令生成的 *columns* 表的列报告。

```
PROC SQL;
DESCRIBE table dictionary.columns;
```

### SAS 日志：

```
NOTE: SQL table DICTIONARY.COLUMNS was created like:

create table DICTIONARY.COLUMNS
(
    libname char(8) label='Library Name',
    memname char(32) label='Member Name',
    memtype char(8) label='Member Type',
    name char(32) label='Column Name',
    type char(4) label='Column Type',
    length num label='Column Length',
    npos num label='Column Position',
    varnum num label='Column Number in Table',
    label char(256) label='Column Label',
```



```sas
format char(49) label='Column Format',
  informat char(49) label='Column Informat',
  idxusage char(9) label='Column Index Type',
  sortedby num label='Order in Key Sequence',
  xtype char(12) label='Extended Type',
  notnull char(3) label='Not NULL?',
  precision num label='Precision',
  scale num label='Scale',
  transcode char(3) label='Transcoded?'
  );
```

**提示：** 高亮显示的列是在 SAS 9 版本中添加到 columns（列）字典表中的。

下一个示例包含一个 SELECT 语句，用于给出 Bluesky 出版公司待处理订单（pending orders）表中各列的信息。与每一列关联的索引类型存储在 *columns* 表的列索引类型（idxusage）列中。如果某个表列同时具有简单索引和复合索引，则索引类型被设置为 BOTH。

```sql
PROC SQL;

TITLE  'Report on Pending Order table columns';
SELECT  name, type, length, idxusage
FROM    dictionary.columns
WHERE   libname = 'BLUESKY' and memname = 'ORDERPEND';
```

待处理订单表的列报告

| 列名 | 列类型 | 列长度 | 列索引类型 |
| :--- | :--- | :--- | :--- |
| prodCode | char | 6 | COMPOSITE |
| ord_date | num | 8 | SIMPLE |
| quantity | num | 8 |  |
| tosale | num | 8 |  |
| currency | char | 3 |  |
| delCode | char | 3 |  |
| clientNo | num | 8 |  |
| invoice | char | 10 | COMPOSITE |

下一个示例展示了由 `columns` 字典表生成的另一份报告。此例中报告的是该表的格式和标签信息。在创建 `ordpend` 表时，为产品代码（prodcode）列永久指定了一个列标签。

**提示：** 有关如何在 CREATE TABLE 语句中为列应用列标签、格式和输入格式的详细信息，请参阅第 6 章“创建和管理表与视图”。

```sql
PROC SQL;

TITLE 'Report on Pending Order table columns';
TITLE2 'Formats and Labels';
SELECT name format=$10., type, format format=$10., informat
      format=$10.,
      label format=$20.
FROM dictionary.columns
WHERE libname = 'BLUESKY' and memname = 'ORDERPEND';
```

![](img/7f8c1489153dfbbd285318e55a852e80_452_0.png)

字典表的值也可以赋给宏变量以供后续使用。在下一个示例中，使用 `columns` 字典表把 `orders` 表中的数值列列表赋给一个宏变量。随后该宏变量在第二个 SELECT 语句中使用，生成如下所示的报告（见紧随其后的第二个示例）。

```sql
PROC SQL;

SELECT name
INTO :collist separated by ','
FROM dictionary.columns
WHERE libname = 'BLUESKY' and memname = 'ORDERS'
   and type = 'num';

%put List of numeric columns in orders table - &collist;
```

## SAS 日志：

List of numeric columns in orders table - ord_date,quantity,totsale,clientNo

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
PROC SQL;

SELECT &collist
FROM bluesky.orders
WHERE ord_date > '01JUL2004'D;
```

| ord_date | quantity | totsale | clientNo |
|---|---|---|---|
| 20JUL04 | 335 | 11390 | 5005 |
| 23JUL04 | 590 | 15487.5 | 3007 |
| 23JUL04 | 1500 | 82500 | 5005 |
| 23JUL04 | 10 | 657.5 | 6090 |
| 23JUL04 | 400 | 13600 | 7008 |

## 表（tables）

*tables* 字典表提供了 SAS 会话所知的各个表的详细信息。该表在为宏程序设置观测数和变量数时非常有用。下一个示例包含一份使用 DESCRIBE 命令生成的、关于 *tables* 字典表各列的报告。

```sql
PROC SQL;
DESCRIBE table dictionary.tables;
```

**SAS 日志：**

注：SQL 表 DICTIONARY.TABLES 的创建方式如下：

```sql
create table DICTIONARY.TABLES
(
 libname char(8) label='Library Name',
 memname char(32) label='Member Name',
 memtype char(8) label='Member Type',
 ddm_memtype char(32) label='DDMS Member Type',
 memlabel char(256) label='Dataset Label',
 typenum char(8) label='Dataset Type',
 cdate num format=DATETIME informat=DATETIME label='Date Created',
 mdate num format=DATETIME informat=DATETIME label='Date Modified',
 nobs num label='Number of Physical Observations',
 obslen num label='Observation Length',
 nvar num label='Number of Variables',
 protect char(3) label='Type of Password Protection',
 compress char(8) label='Compression Routine',
 encrypt char(8) label='Encryption',
 npage num label='Number of Pages',
 filesize num label='Size of File',
 pcompress num label='Percent Compression',
 reuse char(3) label='Reuse Space',
 bufsize num label='Bufsize',
 delobs num label='Number of Deleted Observations',
 nlobs num label='Number of Logical Observations',
 maxvar num label='Longest Variable Name',
 maxlabel num label='Longest Label',
 maxgen num label='Maximum Number of generations',
 gen num label='Generation number',
 attr char(3) label='Dataset Attributes',
 indextpe char(9) label='Type of Indexes',
 datatype char(32) label='Data Representation',
 sortname char(8) label='Name of Collating Sequence',
 sorttype char(4) label='Sorting Type',
 sortchar char(8) label='Character Sorted By',
 reqvector char(24) format=SHEX48 informat=SHEX48 label='Requirements Vector',
 datarepname char(170) label='Data Representation Name',
 encoding char(256) label='Data Encoding',
 audit char(3) label='Audit Trail Active?',
audit_before char(3) label='Audit Before Image',
audit_admin char(3) label='Audit Admin Image',
audit_error char(3) label='Audit Error Image',
audit_data char(3) label='Audit Data Image'
);
```

**提示：** 上面示例中高亮显示的一些新列是在 SAS 9 版本中添加到 *tables* 字典表中的。

下一个示例包含一份报告，列出 bluesky 库中各成员在字典表 *tables* 中的选定列。除了关于变量数的信息外，它还包含观测数和已删除观测数这两列。

```sql
PROC SQL;

SELECT memname, nobs, obslen, nvar, delobs
FROM   dictionary.tables where libname = 'BLUESKY';
```

| 成员名 | 观测数 | 观测长度 | 变量数 | 已删除观测数 |
|---|---:|---:|---:|---:|
| ADDRESS | 23 | 160 | 7 | 14 |
| CLIENT | 16 | 133 | 7 | 8 |
| CURRENCY | 56 | 19 | 3 | 28 |
| ORDERS | 62 | 54 | 8 | 32 |
| ORDRPT | . | 80 | 4 | 0 |
| ORD_DATA | 30 | 64 | 8 | 0 |
| REPRINT | 12 | 9 | 2 | 6 |
| SHIPPING | 10 | 36 | 3 | 5 |
| STOCK | 120 | 139 | 10 | 90 |

仔细查看该表，你会注意到 *ordrpt* 成员没有任何观测，尽管它有四个变量，合计观测（行）长度为八十。*Ordrpt* 是一个视图，因此它并不保存观测。

**提示：** 字典表 *tables* 不会提供视图中的观测数，因为视图是在查询中引用它时才被填充观测的。针对视图执行带计数函数的 SELECT 语句，将报告视图中的观测数。

需要特别注意的是，*观测数* 列可能包含已从表中删除的行。它统计的是占用表中空间的观测数，这不一定等于有值的观测数。除非在首次创建表时指定了 COMPRESS 和 REUSE 选项，否则已删除行所占用的空间不能用于存储表中新传入的行。

**注意：** 要正确地把 *dictionary.tables* 中的逻辑观测数赋给程序中的变量，应执行以下计算：

观测数 - 已删除观测数

其中观测数和已删除观测数是取自 *dictionary.tables* 的列值。

**SAS 9 版本新增 -** *tables* 字典表中新增了一个名为 *nlobs* 的列，它包含逻辑观测数。它存储的是由上述计算得到的逻辑观测数。

在下面的表中，显示了 BlueSky 出版公司 *shipping* 表的一部分及其五条观测。表中高亮显示的行代表先前已从表中删除的观测。这些观测所占用的空间仍被该表使用，尽管它们不再关联任何值。在上面示例中由 *tables* 字典表生成的报告里，*shipping* 表的 *观测数* 报告为十，*已删除观测数* 为五。

**提示：** 计数函数和宏变量 *SQLOBS* 只报告表中未删除的行，因为在 SQL 查询过程中不会访问已删除的行。*SQLOBS* 每从表中读取一行新记录就递增 1。

表名：SHIPPING

| delcode | deltype | charge |
|---------|---------|--------|
| EXE | 2 日快递运输 | 15 |
| | | |
| UPS | 美国邮政服务 | 10 |
| | | |
| EXP | 快递邮件 | 10 |
| EXA | 航空快递 | 15 |
| GRN | 陆运配送 | 10 |

![](img/7f8c1489153dfbbd285318e55a852e80_456_0.png)





## 索引

如果在最初创建表时指定了 REUSE 和 COMPRESS 选项，当删除观察值时，表中分配给某一行或观察值的空间将被释放。在这种情况下，*已删除观察值数*列将始终报告为零。关于这些选项的更多信息包含在第六章“创建和管理表和视图”中 DELETE 部分。

**提示：**只有当压缩后表尺寸减小时，压缩才会发生。在某些情况下，压缩会导致表尺寸变大。根据我的经验，这种情况最常出现在损坏的表或碎片化的存储中。如果您发现压缩未发生，最好使用如下语句从旧表创建新表：CREATE TABLE <newtable> AS SELECT * from <oldtable>。

字典 *indexes* 表提供了关于索引的详细信息，包括其关联的表和列。下一个示例包含了一份使用 DESCRIBE 命令生成的字典 *indexes* 表列的报告。

```sas
PROC SQL;
DESCRIBE table dictionary.indexes;
```

**SAS 日志：**

```text
NOTE: SQL table DICTIONARY.INDEXES was created like:

create table DICTIONARY.INDEXES
  (
   libname char(8) label='Library Name',
   memname char(32) label='Member Name',
   memtype char(8) label='Member Type',
   name char(32) label='Column Name',
   indxusage char(9) label='Column Index Type',
   indxname char(32) label='Index Name',
   indxpos num label='Position of Column in Concatenated Key',
   nomiss char(3) label='Nomiss Option',
   unique char(3) label='Unique Option'
  );
```

下一个示例展示了一份关于在 *Bluesky Publishing* *orders* 表上创建的三个新索引的报告。复合索引的信息包括该列在索引中的位置。由于复合索引中的第一列必须在 WHERE 子句中被引用才能使索引被使用，因此这个位置值非常重要。位置值为零表示复合索引的主列。该位置通过变量的长度递增，从而提供复合索引中下一列的位置。例如，产品代码 (prodcode) 列报告在位置 8，因为主列，订单日期 (ord_date)，在索引中占据位置 0-7。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore";
PROC SQL;

CREATE index ord_date on bluesky.orders(ord_date);
CREATE index clientno on bluesky.orders(clientno);
CREATE unique index ordprod on
bluesky.orders(ord_date, prodcode, invoice);

TITLE 'Report on Orders Table Indexes';
SELECT   name format=$15., idxusage,
         indxname format=$15., indxpos, unique
FROM     dictionary.indexes
WHERE    libname = 'BLUESKY' and memname = 'ORDERS';
```

**订单表索引报告**

| 列名 | 类型 | 索引名 | 列在连接键中的位置 | 唯一选项 |
|---|---|---|---|---|
| ord_date | COMPOSITE | ORDPROD | 0 | yes |
| prodcode | COMPOSITE | ORDPROD | 8 | yes |
| invoice | COMPOSITE | ORDPROD | 14 | yes |
| clientno | SIMPLE | CLIENTNO | - | |
| ord_date | SIMPLE | ORD_DATE | - | |

## Constraint_column_usage

*constraint_column_usage* 字典表（SAS 版本 9 新增）提供了关于约束的详细信息，包括其关联的表和列。下一个示例包含了一份关于 work 库中第六章“创建和管理表和视图”中创建的 newstock 表所关联的约束的报告。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
PROC SQL;

SELECT table_name, column_name, constraint_name
FROM dictionary.constraint_column_usage
WHERE table_catalog = 'WORK' and table_name = 'NEWSTOCK';
```

| 表 | 列 | 约束名称 |
|---|---|---|
| NEWSTOCK | isbn | \_PK0001\_ |
| NEWSTOCK | reprint | \_FK0001\_ |
| NEWSTOCK | stock | \_CK0001\_ |
| NEWSTOCK | yrpubl | \_CK0001\_ |
| NEWSTOCK | yrpubl | \_CK0002\_ |
| NEWSTOCK | price | \_NM0001\_ |

**提示：**与 *newstock* 表关联的约束是内联创建的，因此每个约束都采用了默认名称，其中包括两个代表约束类型的字符和一个数字。可以为离线创建的约束或通过使用 ALTER 语句添加到表中的约束分配有意义的名称。

约束在第六章“创建和管理表和视图”中有详细论述。创建 *newstock* 表使用的语句包含在该章节中。

## 整合所有内容

与下图所示 FRAME 关联的 SCL 程序包含本章讨论的许多概念。每次在文本框中输入库名时，都会生成该库中数据成员列表。此外，还会显示一条确认该库中数据成员数量的消息。

### 显示指定库的所有成员

![](img/7f8c1489153dfbbd285318e55a852e80_460_0.png)

下一个示例中的 SCL 程序包含一个标签节，该标签节与关联 FRAME 中文本输入对象（libnew）的名称相匹配。每当用户输入库名时，标签节 libnew 将被执行，并将在程序中使用输入的值。libnew 对象的文本属性在 SELECT 语句中替换，以从字典表 members 中检索库中成员列表。库成员的数量由自动宏变量 SQLOBS 确定。在 FRAME 中显示适当的消息；使用点表示法将字符串赋值给消息对象的文本属性。

```sas
/* Declare the library name variable assigned from the FRAME object*/
DCL Char(20) lib_name;

/* Initialize the program by creating a table with the necessary data for the list*/

/* Execute labelled section each time the value in the text entry box changes*/

LIBNEW:

/* Assign the current value of the LIBNEW text box to the
lib_name variable*/

lib_name = libnew.text;

/* Submit block with SQL statements sent directly
to SQL processor*/

submit continue SQL STATUS;

/* Drop the table if it exists and recreate it with the
library
name from the text entry box. Use the UPPER function to allow
for user entry of upper, lower or mixed case*/

DROP table bluesky.datlist;

CREATE table bluesky.datlist as
  SELECT memname
  FROM dictionary.members
  WHERE memtype = 'DATA'
    and libname = upper("&LIB_NAME");

endsubmit;

/* Check for a return code which would indicate that the
statement is in error*/

if symget ('SQLRC')>4 then
message.text = 'The SQL statement is not valid';

/* Check the number of observations read in the SELECT
statement*/

if symget ('SQLOBS') = 0 then
message.text = 'There are no DATA members in the library';
ELSE
message.text = 'There are '||symget('SQLOBS')||' DATA members in
the library';

RETURN;

/* Execute the MAIN section of the program*/

MAIN:

  /* Open the table in read-only mode and check that it opens
     (return code > 0) */

  datasets = open('bluesky.DATLIST','I');
  if datasets >0 then

  do;

  /* Obtain attribute information from the table including the
     number of observations and the variable number for the Member
     Name column*/

     nv = attr(datasets,'NOBS');
     namenum=varnum(datasets,'MEMNAME');

  /* Create an empty list*/

     tablist=makelist();

  /* Loop through the observations in the table. Fetch the
     current
     observation, obtain the value of the Member Name column and
     insert
     it into the list*/

  do i = 1 to nv;

     var = fetchobs(datasets,i);
     tabname = getvarc(datasets,namenum);
     rc = insertc(tablist,tabname,1);

  end;

  /* Associate the displayed list with the items from the table*/

  tables.items=tablist;

  /* Close the table and delete the created list*/

  rc = close(datasets);
  rc = dellist(tablist);
end;
```





```
else
    message.text = sysmsg();
RETURN;

/* Terminate the program */

TERM;
RETURN;
```

提示：在 SAS/AF 中工作之前，已发出以下 LIBNAME 语句：

```
LIBNAME bluesky "c:\mydata\Bluesky bookstore\";
```

![](img/7f8c1489153dfbbd285318e55a852e80_464_0.png)

# 第 8 章

# 第 9 版中 PROC SQL 的增强功能

- 使用 PROC SQL 454
  - PROC SQL 选项 454
  - 输出传递系统 (ODS) 455
- 理解 SELECT 语句 461
  - SELECT 子句 461
  - FROM 子句 461
- 函数 462
  - SUBSTRN 函数 462
- 创建和维护表 462
  - 格式 464
- 交互式应用程序 462
  - 宏变量 462
  - 字典表 464
- SAS/ACCESS 接口 465
  - MULTI_DATASRC_OPT 465
  - DBMASTER 466
  - DBSLICE 和 DBSLICEPARM 467

SAS 第 9 版进行了多项增强，以改进 PROC SQL 的功能。如果您正在从 SAS 第 6 版或 SAS 第 7 版迁移，建议回顾在 SAS 第 8 版中引入的功能。为了更紧密地将 PROC SQL 与 ANSI SQL-92 标准联系起来，在 SAS 第 8 版中对 PROC SQL 进行了主要变更。

## 使用 PROC SQL

## PROC SQL 选项

### THREADS 选项

PROC SQL 现在支持排序操作的并行处理。在调用 PROC SQL 时指定 THREADS 选项可启用多线程排序。此选项的默认设置是 THREADS。

### BUFNO 和 BUFSIZE 选项

BUFNO 选项允许指定为处理 SAS 数据集或表分配的缓冲区数量。可以使用 BUFSIZE 选项设置永久缓冲区页面大小。这些选项中的每一个都使用与同名系统选项相同的语法。

在下一个示例中，BUFSIZE 选项被添加到 PROC SQL 中的 CREATE 语句，以便为 *client* 表永久分配缓冲区页面大小。示例中包含了针对新创建的表发出的 DESCRIBE 语句的输出。

```
LIBNAME bluesky "c:\mydata\bluesky bookstore";

CREATE table bluesky.client (bufsize=8704)
    (clientNo num,
     company char(40),
     cont_fst char(10),
     cont_lst char(15),
     dept char(25),
     phone char(25),
     fax char(25)
    );

DESCRIBE table bluesky.client;
```

**SAS 日志：**

```
NOTE: SQL table BLUESKY.CLIENT was created like:

create table BLUESKY.CLIENT( bufsize=8704 )
(
   clientNo num,
   company char(40),
   cont_fst char(10),
   cont_lst char(15),
   dept char(25),
   phone char(25),
   fax char(25)
);
```

## 输出传递系统

输出传递系统（ODS）得到了增强，以在生成自定义报告时提供更大的灵活性。在“第 2 章：使用 PROC SQL”中详细说明了这一点。

### ODS 目的地——DOCUMENT 语句

SAS 第 9 版引入了创建用户自定义内容和顺序的 SAS 文档的功能。从一个或多个过程生成的结果可以输出到 ODS 文档，除了其他目的地（如传统的 SAS 列表和 HTML 格式化报告）。

ODS 文档存储您的程序中每个 SQL 或其他 SAS 过程生成的报告。它允许您交互地将这些结果定向到一个或多个目的地，而无需重新运行该过程。除了 ODS 目的地的输出，ODS 文档还可以按您喜欢的顺序定向到打印、逗号分隔的输出或富文本格式文档。ODS 文档也可以重放或重新运行，以从修改后的过程中生成新的结果。

在下一个示例中，两个 SELECT 语句检索 *orders* 和 *order_2001_2002* 表的内容。示例中包括两个格式化目的地。第一个 SELECT 语句的输出被定向到 HTML 格式化报告，而第二个 SELECT 语句的输出被定向到 PDF 文档。ODS DOCUMENT 语句将每个查询的结果定向到 DOCUMENT 目的地。在每种情况下，也会生成传统的 SAS 列表。

```
PROC SQL;
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
ODS document;
ODS html;
TITLE1 'Orders table ';
SELECT * 
FROM bluesky.orders
ORDER BY ord_date;
ODS html_close;
ODS pdf;
TITLE1 'Historical Orders';
SELECT * 
FROM bluesky.order_2001_2002
ORDER BY ord_date;
ODS pdf_close;
ODS document close;
QUIT;
```

**提示：** 每个 ODS 目的地在输出到该目的地的报告之前启动，并在该目的地不再适用时关闭。在上面的示例中，PROC SQL 调用语句可以出现在 ODS DOCUMENT 或 ODS HTML 语句之前或之后。

执行上述语句后的结果窗口显示在下列图中。对于每个 SELECT 语句，生成了一组查询结果，包括 SAS 列表、ODS 文档，以及根据查询确定的 HTML 或 PDF 文档。ODS 文档包含由 SELECT 语句生成的原始输出。可以从结果窗口将其定向到一种或多种格式化输出形式，从而无需重新运行查询。

![](img/7f8c1489153dfbbd285318e55a852e80_468_0.png)

在下一张图中，第二个查询的 ODS 文档被高亮显示，并单击鼠标右键以显示菜单。菜单上的“打开方式”选项允许选择输出的新目的地。菜单上的“重放”选项重新执行查询，生成新的 SAS 列表。

![](img/7f8c1489153dfbbd285318e55a852e80_468_1.png)

### ODS 第三方、格式化目的地和 TEMPLATE 过程

可以使用 HTML4 和 XML 等标记语言来生成过程输出。为了增加灵活性，SAS 第 9 版引入了 TEMPLATE 过程，允许您创建自己的标记语言标签集或修改现有的标记语言。

查看可用样式模板有三种选择：SQL 和 TEMPLATE 过程以及 SAS 图形用户界面。

在下一个示例中，对 styles 字典表运行了一个 SELECT 语句，检索样式名称。示例中使用 OUTOBS 选项限制报告的行数，提供了部分列表。

```
PROC SQL outobs=10;

SELECT style
FROM dictionary.styles;
```

| 样式名称 |
| --- |
| Styles.Analysis |
| Styles.Astronomy |
| Styles.Banker |
| Styles.BarrettsBlue |
| Styles.Beige |
| Styles.Brick |
| Styles.Brown |
| Styles.Curve |
| Styles.D3d |
| Styles.Default |

或者，下一个示例中显示的 PROC TEMPLATE 可用于生成相同的列表。可以通过添加如下所示的 STATS 选项来请求附加信息，例如创建日期。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

PROC TEMPLATE;
  list styles /
  stats=all;
RUN;
```

PROC TEMPLATE 还可以用于定义新的样式模板。在下一个示例中，创建了一个名为 greenYellow 的新样式，设置了正文和标题的属性。样式定义存储在 bluesky 库中。通过位于报告前面的 ODS 语句，将新样式应用于在 PROC SQL 中创建的报告。

**提示：** 如果您使用选定的样式元素定义样式模板，则所有剩余元素都会分配默认样式属性。SAS 日志中将出现如下消息，指示使用了默认样式属性的位置。

NOTE: Unable to find the "SystemFooter" style element.
Default style attributes will be used.

NOTE: Unable to find the "SysTitleAndFooterContainer" style element.
Default style attributes will be used.

```
PROC TEMPLATE;
define style bluesky.greenYellow;

style body /
    font_face=arial
    font_size=8
    background=darkgreen
    foreground=white;

style SystemTitle /
    font_face=arial
    font_size=10
    foreground=yellow
    font_style=italic;
end;
run;

ODS html style=bluesky.greenYellow;

PROC SQL;
TITLE1 'Current Client List';
SELECT company 'Client Name' format=$30.,
       cat(cont_fst, cont_lst) 'Contact' format=$30.,
       dept 'Department'
FROM bluesky.client;

ODS html close;
```




还可以在 SAS 图形用户界面的 Results 窗口中交互式访问可用的模板样式，如下图所示。此处可以列出 SAS 提供的样式模板和用户定义的样式模板。此外，任何样式模板都可以打开并复制，从而可以快速基于现有样式创建新样式。

-   在 SAS 会话的 Results 窗口中右键单击 Results 项。
-   从下拉菜单中选择 Templates。
-   单击 Styles 文件夹以查看可用的 ODS 样式。

使用 PROC TEMPLATE 在 Bluesky 样式库中创建的用户定义样式也可以列出。它们显示在 `Sasuser.Template` 下以库名命名的文件夹中。

![](img/7f8c1489153dfbbd285318e55a852e80_471_0.png)
![](img/7f8c1489153dfbbd285318e55a852e80_471_1.png)

## 理解 SELECT 语句

### SELECT 子句

使用不同编码的操作环境之间移动数据所需的字符转换或重新映射由 TRANSCODE 选项处理。TRANSCODE 选项的值为 YES 或 NO，作为列修饰符添加到 SELECT 子句中。

### FROM 子句

现在可以通过物理文件名而不是传统的使用 libref 和 tablename 的两级限定符来引用 SAS 数据集和表。这种灵活性在处理交互式应用程序（如 htmSQL）中使用的 SQL 时特别有用。例如，可以使用 JavaScript 定位文件并返回其完整物理位置和名称，然后将其替换到 htmSQL 输入文件中的 SQL 语句中。

在下一个示例中，第一个 SELECT 语句的 FROM 子句中包含完整的目录路径和文件名。第二个 SELECT 语句使用传统的两级限定符从同一个 orders 表中提取数据。这两个查询同样正确。

```sas
SELECT    *
FROM      "C:/mydata/bluesky bookstore/orders.sas7bdat";
```

```sas
LIBNAME bluesky "C:/mydata/bluesky bookstore";
SELECT    *
FROM      bluesky.orders;
```

## 函数

### SUBSTRN 函数

SUBSTRN 函数扩展了子字符串函数（SUBSTR）的功能，并使其更符合 ANSI 标准。与 SUBSTR 函数不同，新的 SUBSTRN 函数允许结果长度为零。这两个子字符串函数的语法相同，并且 SUBSTR 函数仍然可用。

## 创建和维护表

### 格式

格式名称（包括字符格式名称和数值格式名称）的最大长度已增加。字符格式名称的新长度为 31；现在允许数值格式名称的长度最大为 32。

引入了新的输入格式 STIMERw.。它旨在读取时确定时间值的性质，区分小时、分钟和秒。它可用于读取 STIMER 系统选项的输出，该选项提供 PROC SQL 和其他过程的处理时间信息。

## 交互式应用程序

### 宏变量

在 INTO 子句中分配的宏变量现在可以在其名称中包含前导零。下一个示例包含四个宏变量范围，其中每个范围的第一个变量被赋值为 01。因此，该系列中从 1 到 9 的每个宏变量都将具有带前导零的宏变量名称。例如，前两个 client 宏变量将命名为 client01 和 client02。

```sas
SELECT clientno, totsale "Total sales" ,
       quantity "Total quantity",
       totsale/quantity "Price per book"
   INTO   :client01 - :client50, :bksum01 - :bksum50,
          :bkamt01 through :bkamt50, :bkpr01 thru :bkpr50
   FROM   bluesky.orders
   WHERE  ord_date between '01MAR2004'd and '30MAY2004'd;
```

可以使用两个新宏函数之一检查特定宏变量的作用域。函数 %SYMLOCAL 检查宏符号表，以确定其宏变量参数是否在局部作用域内；%SYMGLOBL 用于检查全局宏变量。第三个新函数 %SYMEXIST 检查宏符号表，以确定特定宏变量是否存在于表中。如果宏结果可疑，这些函数对于快速检查单个宏变量的作用域非常有用。

在下面的示例中，%SYMGLOBL 函数包含在宏内的 %IF-%THEN-%ELSE 语句中，用于检查宏变量 bksum 的作用域。如果宏变量 bksum 记录在全局符号表中，该函数的计算结果为 1 或 TRUE；否则，计算结果为 0 或 FALSE。函数的结果决定写入 SAS 日志的消息，示例中包含该日志的一部分。在宏 orderchk 外部的 %PUT 语句中包含 %SYMEXIST 函数，用于检查 bksum 变量是否存在。请注意，写入 SAS 日志的消息前面有一个 1，这是函数计算结果为 TRUE 时返回的值。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
PROC SQL noprint;

SELECT    sum(totsale), sum(quantity) ,
          mean(totsale/quantity)
   INTO    :bksum, :bkamt, :bkprice
   FROM    bluesky.orders
   WHERE   ord_date between '01APR2004'd and '30MAY2004'd;
```

```sas
%macro orderchk;
   %if &bkprice > 25.00 %then %do;
      PROC SQL;
      TITLE2 "Average price per book > $25 for the period";
      SELECT ord_date, clientno, prodcode,
             totsale format=comma10.,
             quantity format=comma6.
         FROM bluesky.orders
         WHERE ord_date between '01APR2004'd and '30MAY2004'd;
   %end;

   %if &bksum < 10000 %then %do;
      PROC SQL;
      TITLE2 "Total sales < $10,000 for the period";
      SELECT clientno, prodcode,
             totsale format=comma10.
         FROM bluesky.orders
         WHERE ord_date between '01APR2004'd and '30MAY2004'd;
   %end;

   %if &bkamt > 3000 %then %do;
      PROC SQL;
      TITLE2 "Total quantity sold > 3000 for the period";
      SELECT clientno, prodcode,
             quantity format=comma6.
         FROM bluesky.orders
         WHERE ord_date between '01APR2004'd and '30MAY2004'd;
   %end;

   %if %SYMGLOBL(bksum) %then %put The macro variable bksum is
      global in scope;
   %else %put The macro variable bksum is local in scope;

%mend orderchk;

%orderchk;
%put %SYMEXIST(bksum) is the value of the function;
```

SAS 日志：

```text
The macro variable bksum is global in scope
1508
1509  %put %SYMEXIST(bksum) is the value of the function;
1 is the value of the function
1510
```

提示：要返回存储在宏符号表中的所有用户定义的全局或局部宏变量，请使用 %PUT _GLOBAL_ 和 %PUT _LOCAL_。有关在宏中使用时非常有用的 %PUT 选项的更多详细信息，请参阅第 7 章，“构建交互式应用程序”。

## 字典表

添加了几个新的字典表和关联的 SASHELP 视图。新字典表及其简要说明汇总在下表中。此外，部分字典表已扩展以包含新列。每个字典表的完整说明可在附录 B，“字典表说明”中找到。

| 字典表名称 | 内容说明 |
| --- | --- |
| check_constraints | 有关检查约束的信息 |
| constraint_column_usage | 有关与完整性约束关联的列的信息 |
| constraint_table_usage | 有关与完整性约束关联的表的信息 |
| dictionaries | 有关所有 DICTIONARY 表的信息 |
| engines | 可用引擎 |
| formats | 当前可访问的格式和输入格式 |
| goptions | 有关当前定义的图形选项的信息 |
| libnames | 当前定义的 SAS 数据逻辑库 |
| referential_constraints | 有关引用约束的信息 |
| styles | 有关已知 ODS 样式的信息 |
| table_constraints | 有关已知表中定义的完整性约束的信息 |

## SAS/ACCESS 接口

已添加新选项，用于在一个或多个表存储在数据库中时帮助优化 SQL 查询。

### MULTI_DATASRC_OPT

MULTI_DATASRC_OPT LIBNAME 选项有助于优化无法传递给 DBMS 进行处理的连接，例如涉及不同数据库中表的连接。当该选项设置为 IN_CLAUSE 时，SAS 会尝试从参与连接的其中一个表中生成一组唯一值。如果两个表都存储在 RDBMS 中，则使用两个表中较小的表来生成 IN 子句。如果连接是在数据库表和存储在磁盘上的表之间进行的，则使用数据库外部的表来创建唯一值的 IN 子句。

在下一个示例中，引用 Oracle 数据库的 LIBNAME 语句将 MULTI_DATASRC_OPT 设置为 IN_CLAUSE。处理查询时，使用两个表中较小的表 address 生成唯一值的 IN 子句。




## DBMaster

DBMASTER 选项被设置为某个表的名称，当 SQL 语句包含来自两个不同数据库的表之间的连接时，SAS 会将该表视为主表。通常，这是两个表中较大的那个。

在下一个示例中，上一个示例中的 SELECT 语句被修改，将两个表中较大的 orders 表指定为连接操作中的主表。

```sql
PROC SQL;

LIBNAME orablue ORACLE
        user=scott password=tiger path=master schema=bluesky;

LIBNAME sqlsrvr ODBC
        datasrc='bluesky' user=wayne password=john;

SELECT o.ord_date, o.totsale, o.clientno, a.city
FROM orablue.orders (dbmaster=yes
     sasdatefmt=(ord_date='date9.')) o,
     sqlsrvr.address a
WHERE o.clientno = a.clientno;
```

**提示：** 当在 FROM 子句中为同一个表设置了多个选项时，它们会出现在括号中，并以空格分隔。

## DBSLICE 和 DBSLICEPARM

DBSLICE 和 DBSLICEPARM 选项与多线程读取相关。由用户设计的、用于为多线程读取生成合适查询组件或分区的 WHERE 子句被设置为 DBSLICE 选项。DBSLICEPARM 选项控制多线程读取的范围和线程数量。

在下一个示例中，DBSLICE 选项用于按订单日期（ord_date）列对 Oracle 数据库中的 *orders* 表进行分区。用于指定 DBSLICE 条件的日期格式因数据库而异。对于提供的每个条件，都会创建 *orders* 表的一个新切片，并且每个切片都由一个单独的线程处理。

```sql
LIBNAME orablue ORACLE
user=scott password=tiger path=master schema=bluesky;
SELECT stock.prodcode "Product Code" format=$15.,
stock.auth_lst "Author" format=$15.,
avg(orders.quantity) as nqty
"Average Quantity" format=comma.,
avg(stock.price) as mprice "Average Price" format=
comma10.2,
sum(orders.quantity*stock.price) as smprice
"Quantity * Price" format= comma10.2
FROM orablue.orders
(DBSLICE='"ord_date<'01-JAN-04'"*ord_date>='01-JAN-04"'),
orablue.stock
WHERE orders.prodcode = stock.prodcode
GROUP BY stock.prodcode, stock.auth_lst;
ORDER BY stock.auth_lst;
```

**提示：** 这些选项仅适用于 DB2 UNIX/PC、ODBC、Oracle、Sybase 和 Teradata。

![](img/7f8c1489153dfbbd285318e55a852e80_480_0.png)

# 附录 A

## Bluesky 出版公司表

## Address（地址）

### 描述

*address* 表包含每个客户的详细地址。每个客户在该表中允许拥有多个地址。因此，表中的一行由客户编号（CLIENTNO）和地址（ADDRESS）的组合唯一标识。

### 列

| 列名 | 数据类型 | 描述 | 关联表 |
| :--- | :--- | :--- | :--- |
| CLIENTNO | 数值 | 客户编号 | CLIENT, ORDERS, ORDER_2001_2002 |
| ADDRESS | 字符 | 街道地址 | |
| CITY | 字符 | 城市 | |
| STATE | 字符 | 州或省 | |
| ZIP_POST | 字符 | 邮政编码 | |
| COUNTRY | 字符 | 国家 | |
| EMAIL | 字符 | 电子邮件地址 | |

### 表内容

| clientNo | address | city | state | ZIP_post | country | email |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1001 | 6015 Pine Street | Austin | TX | 77703-1232 | USA | eagleton@usa.com |
| 2010 | 951 South King Drive | Chicago | IL | 60628 | USA | Hdavis@cat.org |
| 3007 | 200 Trinity St. | Cambridge | | CB23NG | UK | allace@nimedya.net |
| 4008 | 6D Lor Ampas | Singapore | | 328781 | Singapore | cléments@biz.comp |
| 5005 | 102S North Terrace | Adelaide | | 5005 | Australia | ebaïrd@cod.people |
| 6090 | Fierninestr. 270 | Berlin | | 12163 | Germany | g_smith@home.com |
| 7008 | 190 rue de l'Arc de Triumphé | Paris | | 75017 | France | cjennings@medien.print |
| 8003 | 359 T 41st at Dunbar | Vancouver | BC | V5K2C3 | Canada | acaston@usa.com |

## Client（客户）

### 描述

*client* 表包含每个客户的联系信息。单个客户可能有多个联系人。因此，表中的一行由客户编号（CLIENTNO）、姓（LST_NAME）和名（FST_NAME）的组合唯一标识。

### 列

| 列名 | 数据类型 | 描述 | 关联表 |
|---|---|---|---|
| CLIENTNO | 数值 | 客户编号 | ADDRESS, ORDERS, ORDER_2001_2002 |
| COMPANY | 字符 | 客户公司 | |
| CONT_FST | 字符 | 联系人的名 | |
| CONT_LST | 字符 | 联系人的姓 | |
| DEPT | 字符 | 联系人所在部门 | |
| PHONE | 字符 | 联系人的电话号码，含区号 | |
| FAX | 字符 | 联系人的传真号码，含区号 | |

### 表内容

| clientNo | company | cont_fst | cont_lst | dept | phone | fax |
|---|---|---|---|---|---|---|
| 1001 | University of Texas | Alice | Eagleton | Administrative | 512-495-4370 | 512-495-4374 |
| 2010 | Chicago State University | Holee | Davis | Marketing | 312-756-7890 | |
| 3007 | Heffers Booksellers | Margo | Wallace | Sales | 01223-568568 | 01223-354936 |
| 4008 | National University of Singapore | John | Clements | Administrative | 874-2339 | |
| 5005 | University of Adelaide | Emily | Baird | Information technology | 61-8-8303-4402 | 61-8-8830-4405 |
| 6090 | Heymann's | Gary | Smith | marketing | 49-30-8252573 | 49-30-8242690 |
| 7008 | Cosmos 2000 | Curtis | Jennings | Information technology | 33-14-362-1899 | 33-14-352-1929 |
| 8003 | Lawrence Books | Alan | Caston | Information technology | 604-261-3612 | 604-261-3756 |

## Currency（货币）

### 描述

*currency* 表包含美元与其他货币之间的历史汇率。对于每种货币，表中存储的是某个月的平均汇率。表中的每一行由货币（*CURRENCY*）和日期（*CUR_DATE*）唯一标识。

### 列

| 列名 | 数据类型 | 描述 | 关联表 |
|---|---|---|---|
| CURRENCY | 字符（长度 3） | 货币类型 | ORDERS, ORDER_2001_2002 |
| CUR_DATE | 日期 | 货币汇率的日期 | |
| EXCHRATE | 数值 | 货币汇率 | |

### 表内容

| currency | cur_date | exchRate | currency | cur_date | exchRate | currency | cur_date | exchRate |
|---|---|---|---|---|---|---|---|---|
| USD | 1-Jan-03 | 1 | USD | 1-Aug-03 | 1 | USD | 1-Mar-04 | 1 |
| EUR | 1-Jan-03 | 0.94160 | EUR | 1-Aug-03 | 0.89678 | EUR | 1-Mar-04 | 0.81540 |
| SGD | 1-Jan-03 | 1.73628 | SGD | 1-Aug-03 | 1.75323 | SGD | 1-Mar-04 | 1.70165 |
| AUD | 1-Jan-03 | 1.71592 | AUD | 1-Aug-03 | 1.53413 | AUD | 1-Mar-04 | 1.33446 |
| CAD | 1-Jan-03 | 1.54145 | CAD | 1-Aug-03 | 1.39553 | CAD | 1-Mar-04 | 1.32894 |
| USD | 1-Feb-03 | 1 | USD | 1-Sep-03 | 1 | USD | 1-Apr-04 | 1 |
| EUR | 1-Feb-03 | 0.92726 | EUR | 1-Sep-03 | 0.88925 | EUR | 1-Apr-04 | 0.83267 |
| SGD | 1-Feb-03 | 1.74514 | SGD | 1-Sep-03 | 1.74698 | SGD | 1-Apr-04 | 1.68325 |
| AUD | 1-Feb-03 | 1.67930 | AUD | 1-Sep-03 | 1.51142 | AUD | 1-Apr-04 | 1.33851 |
| CAD | 1-Feb-03 | 1.51215 | CAD | 1-Sep-03 | 1.36443 | CAD | 1-Apr-04 | 1.33898 |
| USD | 1-Mar-03 | 1 | USD | 1-Oct-03 | 1 | USD | 1-May-04 | 1 |
| GBP | 1-Mar-03 | 0.92637 | EUR | 1-Oct-03 | 0.85461 | EUR | 1-May-04 | 0.83349 |
| SGD | 1-Mar-03 | 1.75611 | SGD | 1-Oct-03 | 1.73361 | SGD | 1-May-04 | 1.71124 |
| AUD | 1-Mar-03 | 1.66290 | AUD | 1-Oct-03 | 1.44498 | AUD | 1-May-04 | 1.41819 |
| CAD | 1-Mar-03 | 1.47608 | CAD | 1-Oct-03 | 1.32373 | CAD | 1-May-04 | 1.37745 |
| USD | 1-Apr-03 | 1 | USD | 1-Nov-03 | 1 | USD | 1-Jun-04 | 1 |
| EUR | 1-Apr-03 | 0.92075 | EUR | 1-Nov-03 | 0.85405 | EUR | 1-Jun-04 | 0.82327 |
| SGD | 1-Apr-03 | 1.77712 | SGD | 1-Nov-03 | 1.72961 | SGD | 1-Jun-04 | 1.71305 |
| AUD | 1-Apr-03 | 1.63977 | AUD | 1-Nov-03 | 1.39728 | AUD | 1-Jun-04 | 1.43931 |
| CAD | 1-Apr-03 | 1.45820 | CAD | 1-Nov-03 | 1.31250 | CAD | 1-Jun-04 | 1.36025 |
| USD | 1-May-03 | 1 | USD | 1-Dec-03 | 1 | USD | 1-Jul-04 | 1 |
| EUR | 1-May-03 | 0.86563 | EUR | 1-Dec-03 | 0.81372 | EUR | 1-Jul-04 | 0.81557 |





### 表内容（续）

| currency | cur_date | exchRate | currency | cur_date | exchRate | currency | cur_date | exchRate |
|---|---|---|---|---|---|---|---|---|
| SGD | 1-May-03 | 1.73571 | SGD | 1-Dec-03 | 1.71168 | SGD | 1-Jul-04 | 1.71462 |
| AUD | 1-May-03 | 1.54638 | AUD | 1-Dec-03 | 1.35421 | AUD | 1-Jul-04 | 1.40982 |
| CAD | 1-May-03 | 1.38396 | CAD | 1-Dec-03 | 1.31361 | CAD | 1-Jul-04 | 1.32778 |
| USD | 1-Jun-03 | 1 | USD | 1-Jan-04 | 1 |  |  |  |
| EUR | 1-Jun-03 | 0.85341 | EUR | 1-Jan-04 | 0.79411 |  |  |  |
| SGD | 1-Jun-03 | 1.73090 | SGD | 1-Jan-04 | 1.69837 |  |  |  |
| AUD | 1-Jun-03 | 1.50509 | AUD | 1-Jan-04 | 1.30219 |  |  |  |
| CAD | 1-Jun-03 | 1.35297 | CAD | 1-Jan-04 | 1.29680 |  |  |  |
| USD | 1-Jul-03 | 1 | USD | 1-Feb-04 | 1 |  |  |  |
| EUR | 1-Jul-03 | 0.87561 | EUR | 1-Feb-04 | 0.79293 |  |  |  |
| SGD | 1-Jul-03 | 1.76712 | SGD | 1-Feb-04 | 1.68812 |  |  |  |
| AUD | 1-Jul-03 | 1.53064 | AUD | 1-Feb-04 | 1.28946 |  |  |  |
| CAD | 1-Jul-03 | 1.38795 | CAD | 1-Feb-04 | 1.32906 |  |  |  |

## 订单

### 说明

订单表包含 2003 年和 2004 年下达的订单。表中的每一行由客户编号（CLIENTNO）与发票号（INVOICE）的组合唯一标识。

### 列

| 列名 | 数据类型 | 说明 | 关联表 |
|---|---|---|---|
| PRODCODE | 字符 | 图书产品代码 | STOCK |
| ORD_DATE | 日期 | 下单日期 |  |
| QUANTITY | 数值 | 订购的图书数量 |  |
| TOTSALE | 数值 | 订单总价 |  |
| CURRENCY | 字符 | 发票币种 | CURRENCY |
| DELCODE | 字符 | 订单交付方式 | SHIPPING |
| CLIENTNO | 数值 | 客户编号 | CLIENT, ADDRESS |
| INVOICE | 字符 | 发票号 |  |

### 表内容

| prodCode | ord_date | quantity | totalsale | currency | delCode | clientNo | invoice |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 300456 | 7-Feb-03 | 300 | 2850.00 | USD | UPS | 1001 | 030207-01 |
| 300980 | 6-May-03 | 150 | 2175.00 | USD | EXE | 1001 | 030506-01 |
| 400178 | 6-May-03 | 500 | 32875.00 | USD | UPS | 1001 | 030506-01 |
| 500120 | 6-May-03 | 600 | 20700.00 | USD | UPS | 1001 | 030506-01 |
| 200345 | 10-Nov-03 | 1400 | 76972.50 | SGD | EXE | 4008 | 031110-01 |
| 300680 | 20-Oct-03 | 2900 | 3390.00 | USD | UPS | 2010 | 031020-01 |
| 400100 | 15-Mar-03 | 125 | 5468.75 | SGD | EXE | 4008 | 030315-01 |
| 400128 | 11-Apr-03 | 200 | 6800.00 | EUR | UPS | 7008 | 030411-01 |
| 400100 | 11-Apr-03 | 200 | 8750.00 | AUD | UPS | 5005 | 030411-01 |
| 600125 | 24-Jun-03 | 350 | 2432.5 | EUR | EXE | 3007 | 030624-00 |
| 300456 | 7-Feb-03 | 50 | 475.00 | EUR | UPS | 3007 | 030207-02 |
| 300678 | 9-Jan-03 | 275 | 4681.25 | CAD | GRN | 8003 | 030109-01 |
| 100340 | 9-Jan-03 | 800 | 14400.00 | CAD | UPS | 8003 | 030109-01 |
| 500120 | 6-Sep-03 | 1000 | 34500.00 | USD | UPS | 1001 | 030906-01 |
| 200345 | 27-Sep-03 | 500 | 27490.00 | EUR | EXE | 6090 | 030927-01 |
| 600125 | 1-Feb-04 | 12 | 83.40 | CAD | GRN | 8003 | 040101-01 |
| 600780 | 1-Feb-04 | 103 | 885.80 | SGD | EXP | 4008 | 040101-02 |
| 100406 | 7-Mar-04 | 45 | 675.00 | USD | EXP | 3007 | 040307-01 |
| 100345 | 10-Mar-04 | 180 | 11700.00 | EUR | EXP | 7008 | 040310-01 |
| 400100 | 10-Mar-04 | 350 | 15312.50 | CAD | EXA | 8003 | 040310-02 |
| 500500 | 10-Mar-04 | 70 | 1645.00 | USD | EXA | 8003 | 040310-02 |
| 600125 | 10-Mar-04 | 100 | 1250.00 | USD | EXP | 4008 | 040310-04 |
| 200507 | 8-Apr-04 | 20 | 1490.00 | SGD | EXP | 4008 | 040408-01 |
| 300456 | 10-Mar-04 | 55 | 797.50 | EUR | EXP | 6090 | 040410-01 |
| 200145 | 12-Apr-04 | 700 | 39375.00 | USD | EXE | 2010 | 040412-01 |
| 400128 | 12-Apr-04 | 1230 | 41820.00 | USD | EXE | 2010 | 040412-01 |
| 500238 | 12-Apr-04 | 200 | 4450.00 | AUD | EXE | 5005 | 040412-02 |
| 600489 | 12-Apr-04 | 25 | 137.50 | EUR | EX | 7008 | 040412-03 |
| 600125 | 5-May-04 | 600 | 8580.00 | USD | EXE | 2010 | 040505-01 |
| 500127 | 7-Jun-04 | 324 | 8505.00 | USD | EXE | 2010 | 040607-01 |
| 500168 | 20-Jul-04 | 335 | 11390.00 | AUD | UPS | 5005 | 040720-01 |
| 400345 | 11-May-04 | 25 | 2150.00 | SGD | EXP | 4008 | 041101-01 |
| 100890 | 12-May-04 | 260 | 17940.00 | EUR | EXP | 3007 | 041101-02 |
| 100340 | 12-Jun-04 | 20 | 360.00 | CAD | GRN | 8003 | 041212-01 |
| 200678 | 12-Jun-04 | 5000 | 225000.00 | EUR | EXP | 3007 | 041212-02 |
| 300289 | 12-Jun-04 | 30 | 1080.00 | EUR | EXP | 6090 | 041212-03 |
| 100601 | 23-Jul-04 | 590 | 15487.50 | EUR | EXP | 3007 | 041223-01 |
| 400102 | 23-Jul-04 | 1500 | 82500.00 | AUD | EXP | 5005 | 041223-02 |
| 400178 | 23-Jul-04 | 10 | 657.50 | EUR | EXP | 6090 | 041223-03 |
| 500116 | 23-Jul-04 | 400 | 13600.00 | EUR | EXP | 7008 | 041223-04 |

## Order_2001_2002

### 说明

order_2001_2002 表包含 2001 年和 2002 年下达的订单。表中的每一行由客户编号（CLIENTNO）与发票号（INVOICE）的组合唯一标识。

### 列

| 列名 | 数据类型 | 说明 | 关联表 |
|---|---|---|---|
| PRODCODE | 字符 | 图书产品代码 | STOCK |
| ORD_DATE | 日期 | 下单日期 |  |
| QUANTITY | 数值 | 订购的图书数量 |  |
| TOT_SALE | 数值 | 订单总价 |  |
| CURRENCY | 字符 | 发票币种 | CURRENCY |
| DELCODE | 字符 | 订单交付方式 | SHIPPING |
| CLIENTNO | 数值 | 客户编号 | CLIENT, ADDRESS |
| INVOICE | 字符 | 发票号 |  |

### 表内容

| prodCode | ord_date | quantity | totsale | currency | delCode | clientNo | invoice |
|---|---|---|---|---|---|---|---|
| 500120 | 28-Feb-01 | 120 | 4140.00 | GBP | UPS | 3007 | 010228-01 |
| 600451 | 16-Jan-01 | 520 | 6500.00 | FRF | EXE | 7008 | 010416-01 |
| 400457 | 5-Jan-01 | 650 | 48522.50 | USD | UPS | 1001 | 010105-01 |
| 400100 | 5-Jan-01 | 90 | 3937.50 | USD | UPS | 1001 | 010105-01 |
| 100345 | 9-Mar-01 | 1250 | 81250.00 | CAD | EXE | 8003 | 010309-01 |
| 600780 | 30-Mar-01 | 80 | 688.00 | FRF | UPS | 7008 | 010330-01 |
| 400100 | 20-Apr-01 | 125 | 5468.75 | DEM | EXE | 6090 | 010420-01 |
| 400128 | 20-Apr-01 | 200 | 6800.00 | GBP | UPS | 3007 | 010420-02 |
| 500500 | 6-Apr-01 | 200 | 4700.00 | CAD | UPS | 8003 | 010406-01 |
| 500500 | 6-Jun-01 | 475 | 11162.5 | GBP | EXE | 3007 | 010606-01 |
| 200345 | 26-May-01 | 500 | 27490.00 | GBP | UPS | 3007 | 010526-01 |
| 600780 | 9-Jun-01 | 475 | 4085.00 | CAD | GRN | 8003 | 010609-01 |
| 100345 | 21-Aug-01 | 1500 | 97500.00 | CAD | UPS | 8003 | 010821-01 |
| 500120 | 6-Oct-01 | 1000 | 34500.00 | USD | UPS | 1001 | 011006-01 |
| 200345 | 5-Dec-01 | 125 | 6872.50 | DEM | EXE | 6090 | 011205-01 |
| 600125 | 17-Nov-01 | 300 | 2085.00 | CAD | GRN | 8003 | 011117-01 |
| 600780 | 31-Jan-02 | 100 | 860.00 | USD | EXP | 1001 | 020131-01 |
| 300680 | 7-Feb-02 | 125 | 1812.50 | GBP | EXP | 3007 | 020207-01 |
| 300678 | 27-Feb-02 | 950 | 16102.50 | FRF | EXP | 7008 | 020227-01 |
| 200345 | 29-Mar-02 | 300 | 16494.00 | CAD | EXA | 8003 | 020329-01 |
| 200678 | 29-Mar-02 | 70 | 3150.00 | CAD | EXA | 8003 | 020329-01 |
| 600125 | 29-Mar-02 | 100 | 695.00 | CAD | EXP | 8003 | 020329-01 |
| 400178 | 9-Apr-02 | 1000 | 65750.00 | USD | EXP | 1001 | 020409-01 |
| 200145 | 23-Apr-02 | 25 | 1406.25 | DEM | EXP | 6090 | 020423-01 |
| 200145 | 17-May-02 | 700 | 39375.00 | CAD | EXE | 8003 | 020517-01 |
| 100340 | 29-Jun-02 | 1500 | 27000.00 | USD | EXE | 1001 | 020629-01 |
| 100601 | 13-Jul-02 | 200 | 5250.00 | AUD | EXP | 5005 | 020713-01 |
| 600489 | 31-Aug-02 | 25 | 137.50 | FRF | EX | 7008 | 020831-01 |
| 600125 | 5-Sep-02 | 675 | 4691.25 | USD | EXE | 1001 | 020905-01 |
| 200345 | 17-Oct-02 | 985 | 54155.30 | USD | EXE | 1001 | 021017-01 |
| 300680 | 18-Oct-02 | 235 | 3407.50 | DEM | EXP | 6090 | 021018-01 |
| 100340 | 5-Nov-02 | 65 | 1170.00 | AUD | EXP | 5005 | 021105-01 |
| 100340 | 6-Dec-02 | 890 | 16020.00 | GBP | EXP | 3007 | 021206-01 |
| 500500 | 7-Dec-02 | 135 | 3172.50 | CAD | GRN | 8003 | 021207-01 |
| 200678 | 28-Dec-02 | 1200 | 54000.00 | GBP | EXP | 3007 | 021228-01 |

## 重印

### 说明

重印表包含触发图书重印的临界水平的相关详细信息。表中的每一行都是唯一的。

### 列

| 列名 | 数据类型 | 说明 | 关联表 |
|---|---|---|---|
| REPRINT | 字符 | 与临界水平对应的代码 | STOCK |
| CUTOFF | 数值 | 触发图书印次的库存水平 |  |





### 表内容

| reprint | cutOff |
|---|---|
| A | 0 |
| B | 10 |
| C | 50 |
| D | 100 |
| E | 500 |
| F | 1000 |

## 配送

### 说明

配送表包含所有可用的配送选项及每项的费用。表中的每一行都是唯一的。

### 列

| 列名 | 数据类型 | 描述 | 关联表 |
|---|---|---|---|
| DELCODE | 字符型 | 配送代码 | ORDERS, ORDER_2001_2002 |
| DELTYPE | 字符型 | 配送说明 | |
| CHARGE | 数值型 | 配送费用 | |

### 表内容

| delCode | delType | charge |
|---|---|---|
| EXE | 2 天快递 | 15.00 |
| UPS | 美国邮政服务 | 10.00 |
| EXP | 特快邮件 | 10.00 |
| EXA | 航空快递 | 15.00 |
| GRN | 地面配送 | 10.00 |

## 库存

### 说明

库存表包含 Bluesky 出版公司出版的每本书的具体信息。表中的每一行由产品代码（PROD CODE）或 ISBN 唯一标识。

### 列

| 列名 | 数据类型 | 描述 | 关联表 |
|---|---|---|---|
| ISBN | 字符型 | 图书馆标识号 | |
| TITLE | 字符型 | 书名 | |
| AUTH_FST | 字符型 | 作者名 | |
| AUTH_LST | 字符型 | 作者姓 | |
| CATEGORY | 字符型 | 图书类别 | |
| REPRINT | 字符型 | 重印代码 | REPRINT |
| STOCK | 数值型 | 库存册数 | |
| YRPUBL | 数值型 | 出版年份 | |
| PROD CODE | 字符型 | 图书产品代码 | |
| PRICE | 数值型 | 每本书价格 | |

### 表内容

| isbn | title | auth_fst | auth_lst | category | reprint | stock | yrPubl | prodCode | price |
|---|---|---|---|---|---|---|---|---|---|
| 1-7890-1072-1 | 装饰艺术经济 | 格雷格 | 埃文斯 | 艺术 | E | 1500 | 1999 | 300678 | 16.95 |
| 1-7890-2878-7 | 终极哲学 | 科里 | 约翰逊 | 艺术 | C | 100 | 1999 | 300456 | 9.50 |
| 1-7890-1256-2 | 美国的民主 | 杰夫 | 汤普森 | 艺术 | C | 55 | 2003 | 300289 | 36.00 |
| 1-7890-5477-x | 地下经济 | 阿里恩 | 蒂 | 艺术 | E | 1000 | 2000 | 300680 | 14.50 |
| 1-7890-1209-0 | 计算机程序设计艺术 | 科琳娜 | 基蒙 | 计算机 | F | 1600 | 1999 | 500120 | 34.50 |
| 1-7890-1378-x | 计算机新用户指南 | 詹妮弗 | 马森 | 计算机 | D | 350 | 2003 | 500127 | 26.25 |
| 1-7890-7648-x | Visual Basic 入门 | 丹妮丝 | 凯泽 | 计算机 | E | 60 | 2003 | 500168 | 34.00 |
| 1-7890-5634-9 | 用计算机创业 | 罗伊 | 威尔逊 | 计算机 | F | 1000 | 2002 | 500238 | 22.25 |
| 1-7890-3473-6 | 计算机科学：计算机入门 | 阿普丽尔 | 詹森 | 计算机 | D | 1000 | 2002 | 500890 | 32.50 |
| 978-0-7892-0929-9 | 计算机初学者指南 | 罗莎娜 | 马罗西 | 计算机 | D | 100 | 2000 | 500500 | 23.50 |
| 978-0-7892-3245-8 | 工程基础设施建模 | 梅里尔 | 弗兰克 | 工程 | E | 2400 | 1999 | 200345 | 54.98 |
| 978-0-7892-1290-2 | 空间科学 | 伊恩 | 毕晓普 | 工程 | F | 1500 | 2001 | 200145 | 56.25 |
| 978-0-7892-5698-5 | 水资源管理 | 布莱恩 | 克尔温 | 工程 | F | 6000 | 2001 | 200678 | 45.00 |
| 978-0-7892-1267-8 | 材料科学 | 安德鲁 | 博尔 | 工程 | C | 50 | 2000 | 500507 | 74.50 |
| 978-0-7892-4578-9 | 生活中的风险——收益还是损失？ | 保罗 | 史密斯 | 综合 | F | 1000 | 2000 | 600123 | 14.30 |
| 978-0-7892-3468-x | 女性作家 | 亚历克斯 | 保罗 | 综合 | E | 1000 | 2000 | 600780 | 8.60 |
| 978-0-7892-2390-4 | 希腊及更远 | 克拉克 | 福茨 | 综合 | D | 398 | 2000 | 600451 | 12.50 |
| 978-0-7892-3278-4 | 登山技能 | 克里斯 | 利拉德 | 综合 | B | 200 | 2000 | 600489 | 5.50 |
| 978-0-7892-3007-2 | 大师 | 亚历山大 | 狄克逊 | 综合 | B | 100 | 2000 | 600125 | 6.95 |
| 978-0-7892-4578-9 | 10% 解决方案 | 盖布 | 哈尼 | 医学 | C | 400 | 1999 | 400457 | 74.65 |
| 978-0-7892-5475-3 | 藏医学 | 温迪 | 佩里 | 医学 | F | 2000 | 2000 | 400128 | 34.00 |
| 978-0-7892-3467-1 | 药物与维护 | 大卫 | 巴里 | 医学 | B | 30 | 2000 | 400345 | 86.00 |
| 978-0-7892-7893-8 | 非常规疗法 | 黛比 | 赫奇 | 医学 | C | 1000 | 2003 | 400102 | 55.00 |
| 978-0-7892-3479-5 | 国家医学图书馆 | 罗伯特 | 萨拉维特 | 医学 | A | 35 | 2001 | 400178 | 65.75 |
| 978-0-7892-3891-x | 学校医学教育 | 贝丝 | 米勒 | 医学 | B | 300 | 2000 | 400100 | 43.75 |
| 978-0-7892-4567-3 | 科学与自然之书 | 艾莉森 | 克拉克 | 科学 | F | 1000 | 2003 | 100890 | 69.00 |
| 978-0-7892-3478-7 | 数学中的自由思考 | 肯 | 麦克默里 | 科学 | E | 900 | 2001 | 100801 | 26.25 |
| 978-0-7892-1280-5 | 科学与技术 | 凯 | 戴维斯 | 科学 | D | 200 | 2002 | 100406 | 15.00 |
| 978-0-7892-5678-0 | 生物学 | 丽莎 | 舒尔 | 科学 | D | 500 | 2000 | 100345 | 65.00 |
| 978-0-7892-2876-0 | 地质学：火山 | 珍娜 | 理查森 | 科学 | D | 400 | 2001 | 100340 | 18.00 |

# 附录 B

## 字典表说明

每个字典说明都是使用 DESCRIBE 语句生成的，并经过编辑以提高可读性。所有字典表都位于名为 *dictionary* 的 SAS 库中。下面的示例展示了一个 SELECT 语句，用于从 *styles* 字典表中检索所有行。

```
PROC SQL;
TITLE "There is no need to include a libref for the dictionary library";

SELECT *
FROM dictionary.styles;
```

创建关联 SAS 帮助视图所需的 SELECT 语句一并列出，供参考。

**注意：** 对于 SAS 8 版中可用的字典表，SAS 9 版中该表新增的列和相关视图会突出显示。如果整个字典表及相关视图都是 SAS 9 版新增的，则已在表标题中添加相应说明。

## DICTIONARY.CATALOGS

**表说明**

```
libname        char(8)    label='Library Name'
memname        char(32)   label='Member Name'
memtype        char(8)    label='Member Type'
objname        char(32)   label='Object Name'
objtype        char(8)    label='Object Type'
objdesc        char(256)  label='Object Description'
created        num        format=DATETIME label='Date Created'
modified       num        format=DATETIME informat=DATETIME label='Date Modified'
alias          char(32)   label='Object Alias'
level          num        label='Library Concatenation Level'
```

**SAS 帮助视图：**

```
TITLE "SASHELP.VCATALOG";

CREATE view sashelp.vcatalog as
SELECT *
FROM dictionary.catalogs;
```

## CHECK CONSTRAINTS——SAS 9 版新增

**表说明**

```
constraint_catalog   char(32) label='Constraint Catalog'
constraint_schema    char(8)  label='Constraint Schema'
constraint_name      char(32) label='Constraint Name'
check_clause         char(256) label='Check Clause'
```

**SAS 帮助视图：**

```
TITLE "SASHELP.VCHKCON";

CREATE view sashelp.vchkcon as
SELECT *
FROM dictionary.check_constraints;
```

## COLUMNS

**表说明**

| 名称 | 类型 | 标签 |
|---|---|---|
| libname | char(8) | label='Library Name' |
| memname | char(32) | label='Member Name' |
| memtype | char(8) | label='Member Type' |
| name | char(32) | label='Column Name' |
| type | char(4) | label='Column Type' |
| length | num | label='Column Length' |
| npos | num | label='Column Position' |
| varnum | num | label='Column Number in Table' |
| label | char(256) | label='Column Label' |
| format | char(49) | label='Column Format' |
| informat | char(49) | label='Column Informat' |
| idxusage | char(9) | label='Column Index Type' |
| sortedby | num | label='Order in Key Sequence' |
| xtype | char(12) | label='Extended Type' |
| notnull | char(3) | label='Not NULL?' |
| precision | num | label='Precision' |
| scale | num | label='Scale' |
| transcode | char(3) | label='TRANSCODED?' |

**SAS 帮助视图**

```
TITLE 'SASHELP.VCOLUMN';

CREATE view sashelp.vcolumn as
SELECT *
FROM dictionary.columns;
```

## CONSTRAINT COLUMN USAGE——SAS 9 版新增

**表说明**

| 名称 | 类型 | 标签 |
|---|---|---|
| table_catalog | char(8) | label='Libname' |
| table_schema | char(8) | label='Table Schema' |
| table_name | char(32) | label='Table' |
| column_name | char(32) | label='Column' |
| constraint_catalog | char(32) | label='Constraint Catalog' |
| constraint_schema | char(8) | label='Constraint Schema' |
| constraint_name | char(32) | label='Constraint Name' |

**SAS 帮助视图**

```
TITLE 'SASHELP.VCNCOLU';

CREATE view sashelp.vcncolu as
SELECT *
FROM dictionary.constraints_column_usage;
```





## 约束表使用—SAS 9 版新增

### 表说明

| 变量 | 类型 | 标签 |
|---|---|---|
| table_catalog | char(8) | label='Libname' |
| table_schema | char(8) | label='表模式' |
| table_name | char(32) | label='表' |
| constraint_catalog | char(32) | label='约束目录' |
| constraint_schema | char(8) | label='约束模式' |
| constraint_name | char(32) | label='约束名称' |

### SAS 帮助视图

```sas
TITLE "SASHELP.VCNTABU";

CREATE view sashelp.vcntab as
SELECT *
FROM dictionary.constraint_table_usage;
```

## 字典—SAS 9 版新增

### 表说明

| 变量 | 类型 | 标签 |
|---|---|---|
| memname | char(32) | label='成员名称' |
| memlabel | char(256) | label='数据集标签' |
| name | char(32) | label='列名称' |
| type | char(4) | label='列类型' |
| length | num | label='列长度' |
| pos | num | label='列位置' |
| varnum | num | label='表中的列编号' |
| label | char(256) | label='列标签' |
| format | char(49) | label='列格式' |
| informt | char(49) | label='列输入格式' |

### SAS 帮助视图

```sas
TITLE "SASHELP.VDCTNRY";

CREATE view sashelp.vdctnr as
SELECT *
FROM dictionary.dictionaries;
```

## EXTFILES

### 表说明

| 变量 | 类型 | 标签 |
|---|---|---|
| fileref | char(8) | label='文件引用' |
| xpath | char(1024) | label='路径名称' |
| xengine | char(8) | label='引擎名称' |

### SAS 帮助视图

```sas
TITLE 'SASHELP.VEXTFL';

CREATE view sashelp.vextfl as
SELECT *
FROM dictionary.extfiles;
```

## 格式—SAS 9 版新增

### 表说明

| 变量 | 类型 | 标签 |
|---|---|---|
| libname | char(8) | label='库名称' |
| memname | char(32) | label='成员名称' |
| path | char(1024) | label='路径名称' |
| objname | char(32) | label='对象名称' |
| fmtname | char(32) | label='格式名称' |
| fmttype | char(1) | label='格式类型' |
| source | char(1) | label='格式来源' |
| minw | num | label='最小宽度' |
| mind | num | label='最小小数宽度' |
| maxw | num | label='最大宽度' |
| maxd | num | label='最大小数宽度' |
| defw | num | label='默认宽度' |
| defd | num | label='默认小数宽度' |

### SAS 帮助视图

```sas
TITLE 'SASHELP.VVFORMAT';

CREATE view sashelp.vvformat as
SELECT *
FROM dictionary.formats;
```

## GOPTIONS—SAS 9 版新增

### 表说明

| 变量 | 类型 | 标签 |
|---|---|---|
| optname | char(32) | label='选项名称' |
| opttype | char(8) | label='选项类型' |
| setting | char(1024) | label='选项设置' |
| optdesc | char(160) | label='选项描述' |
| level | char(8) | label='选项位置' |
| group | char(32) | label='选项组' |

### SAS 帮助视图

```sas
TITLE 'SASHELP.VGOPT';
CREATE view sashelp.vgopt as
SELECT *
FROM dictionary.goptions;

TITLE 'SASHELP.VALLOPT';
CREATE view sashelp.vallopt as
SELECT *
FROM DICTIONARY.OPTIONS
UNION
SELECT *
FROM DICTIONARY.GOPTIONS;
```

## 索引

### 表说明

| 变量 | 类型 | 标签 |
|---|---|---|
| libname | char(8) | label='库名称' |
| memname | char(32) | label='成员名称' |
| memtype | char(8) | label='成员类型' |
| name | char(32) | label='列名称' |
| idxusage | char(9) | label='列索引类型' |
| idxname | char(32) | label='索引名称' |
| indxpos | num | label='列在串联键中的位置' |
| nomiss | char(3) | label='Nomiss 选项' |
| unique | char(3) | label='唯一选项' |

### SAS 帮助视图

```sas
TITLE 'SASHELP.VINDEX';
CREATE view sashelp.vindex as
SELECT *
FROM dictionary.indexes;
```

## LIBNAMES—SAS 9 版新增

### 表说明

| 变量 | 类型 | 标签 |
|---|---|---|
| libname | char(8) | label='库名称' |
| engine | char(8) | label='引擎名称' |
| path | char(1024) | label='路径名称' |
| level | num | label='库串联级别' |
| fileformat | char(8) | label='默认文件格式' |
| readonly | char(3) | label='只读？' |
| sequential | char(3) | label='顺序访问？' |
| sysdesc | char(1024) | label='系统信息描述' |
| sysname | char(1024) | label='系统信息名称' |
| sysvalue | char(1024) | label='系统信息值' |

### SAS 帮助视图

```sas
TITLE "SASHELP.VLIBNAM";

CREATE view sashelp.vlibnam as
SELECT *
FROM dictionary.libnames;
```

## MACROS

### 表说明

| 变量 | 类型 | 标签 |
|---|---|---|
| scope | char(32) | label='宏作用域' |
| name | char(32) | label='宏变量名称' |
| offset | num | label='宏变量中的偏移量' |
| value | char(200) | label='宏变量值' |

### SAS 帮助视图

```sas
TITLE "SASHELP.VMACRO";

CREATE view sashelp.vmacro as
SELECT *
FROM dictionary.macros;
```

## MEMBERS

### 表说明

| 变量 | 类型 | 标签 |
|---|---|---|
| libname | char(8) | label='库名称' |
| memname | char(32) | label='成员名称' |
| memtype | char(8) | label='成员类型' |
| engine | char(8) | label='引擎名称' |
| index | char(32) | label='索引' |
| path | char(1024) | label='路径名称' |

### SAS 帮助视图

```sas
TITLE "SASHELP.VMEMBER";

CREATE view sashelp.vmember as
SELECT *
FROM dictionary.members;
```

## OPTIONS

### 表说明

- `optname` char(32) label='选项名称'
- `opttype` char(8) label='选项类型'
- `setting` char(1024) label='选项设置'
- `optdesc` char(160) label='选项描述'
- `level` char(8) label='选项位置'
- `group` char(32) label='选项组'

### SAS 帮助视图

```sas
TITLE "SASHELP.VOPTION";
CREATE view sashelp.voption as
SELECT *
FROM dictionary.options;

TITLE "SASHELP.VALLOPT";
CREATE view sashelp.vallopt as
SELECT *
FROM DICTIONARY.OPTIONS
UNION
SELECT *
FROM DICTIONARY.OPTIONS;
```

## 参照约束—SAS 9 版新增

### 表说明

- `constraint_catalog` char(32) label='约束目录'
- `constraint_schema` char(8) label='约束模式'
- `constraint_name` char(32) label='约束名称'
- `unique_constraint_catalog` char(32) label='唯一约束目录'
- `unique_constraint_schema` char(8) label='唯一约束模式'
- `unique_constraint_name` char(32) label='唯一约束名称'
- `match_option` char(8) label='匹配选项'
- `update_rule` char(12) label='更新规则'
- `delete_rule` char(12) label='删除规则'

### SAS 帮助视图

```sas
title "SASHELP.VREFCON";
create view sashelp.vrefcon as
select *
from dictionary.referential_constraints;
```

## STYLES

### 表说明

| 变量 | 类型 | 标签 |
|---|---|---|
| libname | char(8) | label='库名称' |
| memname | char(32) | label='成员名称' |
| style | char(32) | label='样式名称' |
| crdate | num | format=DATETIME informat=DATETIME label='创建日期' |

注意：在 SAS 8 版中，此表中包含一个 NOTES 列。该列在 SAS 9 版中已被移除。

### SAS 帮助视图

无。

## TABLES

### 表说明

| 变量 | 类型 | 标签 |
|---|---|---|
| libname | char(8) | label='库名称' |
| memname | char(32) | label='成员名称' |
| memtype | char(8) | label='成员类型' |
| dbms_memtype | char(8) | label='DBMS 成员类型' |
| memlabel | char(256) | label='数据集标签' |
| typemem | char(8) | label='数据集类型' |
| crdate | num | format=DATETIME informat=DATETIME label='创建日期' |
| modate | num | format=DATETIME informat=DATETIME label='修改日期' |
| nobs | num | label='物理观测数' |
| obslen | num | label='观测长度' |
| nvar | num | label='变量数' |
| protect | char(3) | label='密码保护类型' |
| compress | char(8) | label='压缩例程' |
| encrypt | char(8) | label='加密' |
| npages | num | label='页数' |
| filesize | num | label='文件大小' |
| pcompress | num | label='压缩百分比' |
| reuse | char(3) | label='重用空间' |
| bufsize | num | label='缓冲区大小' |
| delobs | num | label='已删除观测数' |
| nlobs | num | label='逻辑观测数' |
| maxvar | num | label='最长变量名' |
| maxlabel | num | label='最长标签' |
| maxgen | num | label='最大代数' |
| gen | num | label='代数编号' |
| attr | char(3) | label='数据集属性' |
| indxtype | char(9) | label='索引类型' |
| datarep | char(32) | label='数据表示' |
| sortname | char(8) | label='排序序列名称' |
| sorttype | char(4) | label='排序类型' |
| sortchar | char(8) | label='排序字符集' |
| reqvector | char(24) | format=$HEX48 informat=$HEX48 label='需求向量' |





| 列 | 类型 | 标签 |
|---|---|---|
| dataname | char(170) | label='数据表示名称' |
| encoding | char(256) | label='数据编码' |
| audit | char(3) | label='审计跟踪有效' |
| audit_before | char(3) | label='审计前镜像' |
| audit_admin | char(3) | label='审计管理员镜像' |
| audit_error | char(3) | label='审计错误镜像' |
| audit_data | char(3) | label='审计数据镜像' |

### SAS 帮助视图

```
title "SASHELP.VTABLE";
create view sashelp.vtable as
select *
from dictionary.tables;
```

## 表约束条件——SAS 9 版本新增

### 表描述

| 列 | 类型 | 标签 |
|---|---|---|
| table_catalog | char(8) | label='库名' |
| table_schema | char(8) | label='表模式' |
| table_name | char(32) | label='表' |
| constraint_catalog | char(32) | label='约束目录' |
| constraint_schema | char(8) | label='约束模式' |
| constraint_name | char(32) | label='约束名称' |
| constraint_type | char(8) | label='约束类型' |
| is_deferrable | char(1) | label='是否可延迟？' |
| initially_deferred | char(1) | label='初始是否延迟？' |

### SAS 帮助视图

```
title "SASHELP.VTABCON";
create view sashelp.vtabcon as
select *
from dictionary.table_constraints;
```

## 标题

### 表描述

| 列 | 类型 | 标签 |
|---|---|---|
| type | char(1) | label='标题位置' |
| number | num | label='标题编号' |
| text | char(256) | label='标题文本' |

### SAS 帮助视图

```
TITLE "SASHELP.VTITLE";
CREATE VIEW sashelp.vtitle AS
SELECT *
FROM dictionary.titles;
```

## 视图

### 表描述

| 列 | 类型 | 标签 |
|---|---|---|
| libname | char(8) | label="库名称" |
| memname | char(32) | label="成员名称" |
| memtype | char(8) | label="成员类型" |
| engine | char(8) | label="引擎名称" |

### SAS 帮助视图

```
TITLE "SASHELP.VVIEW";
CREATE VIEW sashelp.vview AS
SELECT *
FROM dictionary.views;
```

# 附录 C

## 数据库用户信息

## SQL 直通设施

SQL 直通设施允许通过熟悉的 SAS 接口访问数据库管理系统 (DBMS) 的强大功能。PROC SQL 语句被提交给 DBMS，查询驻留在数据库中的表。除了查询外，SQL 直通设施还可用于创建或修改数据库中的表和索引。还可以从 PROC SQL 发出数据库特定语句。

要使用直通设施，请在通过 PROC SQL 语句调用 SQL 过程后发出 CONNECT 语句。CONNECT 语句建立与数据库的通信，使后续 SQL 语句能够引用该数据库中的表和视图。

### CONNECT 语句

通用形式：

```
CONNECT TO dbms-name <AS alias>
            <connect-statement-arguments>
            <database-connection-arguments>>;
```

每当在 SAS 会话中遇到 CONNECT TO 语句时，都会建立会话与指定数据库之间的通信。单个 SAS 会话可以支持到一个或多个数据库的多个连接，这些数据库可以驻留在本地或远程。每个连接都被分配一个别名，用于在后续 SQL 语句中指定所需的数据库连接。

**提示：** 如果未指定别名，则应用对应于 DBMS 名称的默认别名（例如，ORACLE 或 SYBASE）。当在单个 SAS 会话中建立多个同时连接时，必须为每个连接指定别名。在这种情况下，默认别名仍可用于多个连接中的一个。不过，为了清晰起见，尤其是当处理到同一数据库的多个连接时，我建议在每个数据库连接中都指定别名。

在下一个示例中，使用 CONNECT TO 语句建立与 ORACLE 数据库的连接。外部查询返回从内部 SELECT 语句检索的所有行，该内部 SELECT 语句在数据库的 stock 表上执行。ORDER BY 子句在内部 SELECT 语句的闭合括号之后添加到外部 SELECT 语句中。类似地，还可以将 WHERE 和 GROUP BY 等额外可选子句添加到外部 SELECT 语句中。

```sql
PROC SQL;
CONNECT TO ORACLE AS orablue
   (user=scott password=tiger path=master);

SELECT *
FROM CONNECTION TO orablue
   (SELECT *
    FROM bluesky.stock
   )
ORDER BY title;

DISCONNECT FROM orablue;
```

**提示：** 可以将 ORDER BY、WHERE 和 GROUP BY 等可选子句添加到内部和外部 SELECT 语句中。

### EXECUTE 语句

*通用形式：*

```
EXECUTE (DBMS-specific-SQL-statement) BY dbms-name|alias
```

除 SELECT 以外的语句通过 EXECUTE 语句直接发出到 DBMS。EXECUTE 语句中包含的所有语句都使用数据库特定的 SQL 选项和语法编写。EXECUTE SQL 语句的处理完全由数据库处理。

EXECUTE 语句限于单个 SQL 语句，例如 SELECT、UPDATE 或 GRANT。在向现有表中输入新数据行时，每个 INSERT 语句都需要一个单独的 EXECUTE 语句。

**提示：** EXECUTE 语句提供了从 SAS 会话直接向数据库提交数据库特定 SQL 语句的能力。

### DISCONNECT 语句

*通用形式：*

```
DISCONNECT FROM <dbms-name | alias>
```

发出 DISCONNECT 语句以断开与数据库的连接。如果有多个数据库连接处于活动状态，则必须包含在 CONNECT 语句上分配的数据库别名，否则所有数据库连接都将被终止。

### SAS/ACCESS LIBNAME 语句

从 SAS 版本 8 开始，LIBNAME 语句可用于指定与 DBMS 或传统 SAS 库的连接。建立与数据库连接所需的参数被添加到 LIBNAME 语句或 USING 子句中。

通用形式：

```
LIBNAME libref dbms-name
            <connect-statement-arguments>
            <database-connection-arguments>>;
```

LIBNAME 语句将 libref 与数据库关联，并允许后续 SQL 语句针对该数据库进行操作。建立 SAS 会话与指定数据库之间通信所需的连接参数可以包含在 LIBNAME 语句中。

单个 SAS 会话可以支持多个 LIBNAME 语句，每个语句指定到驻留在本地或远程的数据库的连接。单个 SAS 会话中可以建立到同一数据库的多个连接，也可以建立到不同数据库的连接。

**提示：** LIBNAME 语句将 libref 与数据库关联，除非使用 LIBNAME libref CLEAR 语句清除，否则它在整个 SAS 会话期间保持活动状态。默认情况下，在执行 LIBNAME 语句时建立到 DBMS 的连接。如果设置了 DEFER=YES 选项，则当 SQL 语句包含 libref 和 DBMS 中的表时，才建立到数据库的连接。

遇到 CONNECT 语句时建立数据库连接。当遇到另一个 CONNECT 语句或发出 DISCONNECT 语句时，连接会自动关闭。

在下一个示例中，使用 LIBNAME 语句建立与 ORACLE 数据库的连接。无需像前一个示例中所示那样使用外部和内部查询。相反，SELECT 语句仅通过使用分配给数据库的 libref 作为两级名称的一部分，就在 ORACLE 数据库的 stock 表上执行。

```
LIBNAME orablue ORACLE
user=scott password=tiger path=master schema=bluesky;
```

```
PROC SQL;
SELECT *
FROM orablue.stock;
```

**警告：** 如果程序包含带有用户 ID 和密码的 CONNECT 或 LIBNAME 语句，能够访问您的 SAS 软件程序的人可能会连接到您的数据库。有一些操作系统和/或数据库会检查提交程序的个人用户 ID；然而，许多并不如此。应采用操作系统安全措施，以确保只有授权个人才能访问或提交您的 SAS 软件程序。

### 选定的连接选项

CONNECT 和 LIBNAME 语句有几种可用于处理数据库连接的选项。大多数选项可用于任一语句；然而，有些选项仅可用于 LIBNAME 语句。此外，并非所有数据库连接都支持或使用相同的选项。

您可以在 Base SAS 文档中找到有关 LIBNAME 和 CONNECT 语句所有可用选项的完整讨论。此处包含了特别重要的选项以供参考。

本附录的后续章节介绍了适用于几种常用数据库系统的重要特定连接选项。下面讨论的每个选项都可以添加到 CONNECT 或 LIBNAME 语句中。下表总结了每个选项的可用性。

| 选项 | CONNECT 语句 | LIBNAME 语句 | 不支持的数据库 |
|---|---|---|---|
| DBPROMPT | √ | √ | DB2 z/OS, OLE DB |
| DEFER | √ | √ | DB2 z/OS, OLE DB |
| READBUFF | √ | √ |  |
| DBCOMMIT |  | √ | DB2 z/OS, Teradata, Informix |
| DB_CREATE_TABLE_OPTS |  | √ |  |
| SCHEMA |  | √ | DB2 OS/390 |
| PRESERVE_COL_NAMES |  | √ | Teradata, Sybase |
| PRESERVE_TAB_NAMES |  | √ | Teradata, Sybase |
| PRESERVE_NAMES |  | √ | Teradata, Sybase |

有关 LIBNAME 和 CONNECT 语句所有可用选项的完整讨论，请参见 SAS 文档。





本章后续部分介绍了针对几种常用数据库系统的重要连接选项。下表汇总了各选项的可用性。以下讨论的每个选项都可以添加到 `CONNECT` 或 `LIBNAME` 语句中。

### DBPROMPT 和 DEFER 选项

默认情况下，当启动 `LIBNAME` 或 `CONNECT` 语句时，会建立与 DBMS 的连接。如果在 `LIBNAME` 语句中指定 `DEFER=YES`，则数据库连接将延迟，直到在 SQL 语句中遇到 libref 时才建立。如果此选项在 `CONNECT` 语句中指定，则数据库连接将延迟，直到处理第一个 SQL 直通设施（Pass-Through Facility）语句时才建立。

如果在 `LIBNAME` 或 `CONNECT` 语句中指定 `DBPROMPT=YES` 作为连接参数的替代，则通过交互式提示获取连接 DBMS 所需的参数。

提示：如果设置 `DBPROMPT=YES`，则 `DEFER` 选项的值会自动设置为 `YES`，覆盖默认值。显式设置 `DEFER=NO` 可在处理 `LIBNAME` 语句时建立数据库连接；否则，每次遇到 libref 时都会出现提示。

### READBUFF 选项

`READBUFF` 选项指定要读取到缓冲区中的 DBMS 数据行数。设置此选项后，由于一次调用即可从数据库获取多行数据并读入缓冲区，因此网络流量可能会减少，性能可能会提高。但需要注意的是，使用此选项会增加 SAS 的内存使用量，因为 SAS 在内存中存储这些行。此外，如果数据库中被提取行的表经常发生变化，内存中的数据可能不代表表中存储的最新数据。

### DBCOMMIT 选项

`DBCOMMIT` 选项指定在将更改提交或永久化到数据库之前，由 `UPDATE`、`DELETE` 或 `INSERT` 语句处理的行数。在提交之前所做的所有更改都可以撤销或回滚。将 `DBCOMMIT` 设置为一个数值可能有益，该数值允许您在更改变为永久之前进行检查。

提示：如果 `DBCOMMIT` 设置为零，则在 `PROC SQL` 完成后发出一次提交。如果发生回滚，则自调用 `PROC SQL` 以来使用 `UPDATE`、`DELETE` 或 `INSERT` 语句所做的所有更改都会被撤销。

注意：如果设置了另一个选项 `AUTOCOMMIT=YES`，使用 `UPDATE`、`DELETE` 或 `INSERT` 所做的更改将在执行时立即提交。在这种情况下，无法回滚；必须手动撤销更改。在对表进行全局更改时，我不建议此选项。

### DBCREATE_TABLE_OPTS 选项

此选项强制 `PROC SQL` 将 `CREATE TABLE` 语句及其所有数据库特定子句直接传递给数据库。这在创建使用 SAS 中不可用数据类型的表列时很有用。

### SCHEMA 选项

默认情况下，通过 DBMS 连接访问的模式是 `CONNECT` 或 `LIBNAME` 语句中指定的用户的模式。可以使用 `SCHEMA` 选项设置替代模式。

### PRESERVE_COL_NAMES、PRESERVE_TAB_NAMES 和 PRESERVE_NAMES 选项

`PRESERVE_COL_NAMES` 选项保留列名称中的空格、特殊字符和混合大小写，而 `PRESERVE_TAB_NAMES` 选项对表名称执行相同操作。这两个选项与 `PRESERVE_NAMES` 结合使用。

提示：要使用 SAS 中不允许的列名或表名，请在调用 `PROC SQL` 时将 `DQUOTE=ANSI` 设置为选项。

## Oracle 接口

注意：SAS 6.12 版本只能连接到 Oracle 7.3 和 8.0 版本。连接 Oracle 8i 和 Oracle 9i 需要 SAS 8 或更高版本。

如果用户名和密码包含空格或非字母数字字符，必须用引号括起来。如果省略密码，则使用默认密码 NULL。

### PRESERVE_COMMENTS 选项

`PRESERVE_COMMENTS` 选项允许您将称为提示（hints）的附加信息传递给 Oracle 查询优化器，以指示 Oracle 使用特定的处理方法处理查询。提示以注释形式输入，在 SQL 查询中用 `/*` 和 `*/` 括起来，并直接传递给 Oracle。

提示：要将提示传递给 Oracle，必须在 `LIBNAME` 或 `CONNECT` 语句中包含 `PRESERVE_COMMENTS` 选项。

下一个示例说明了对分配别名为 orablue 的 Oracle 数据库的连接。数据库路径 bluesky 是与 tnsnames.ora 文件中数据库关联的服务名称。在 `SELECT` 关键字后指定提示 INDX，以指示 Oracle 在处理查询时使用产品索引。

```sql
PROC SQL;
CONNECT to oracle as orablue
   (user=scott password=tiger path=bluesky
    preserve_comments buffsize=500);

SELECT *
FROM connection to orablue

   (SELECT /* +indx(product) */
       product, title, stock
    FROM bluesky.stock
    WHERE product = '300456' or product = '300680')
   ;

DISCONNECT from orablue;
```

提示：Oracle 提示始终以加号 (+) 开头。

### BUFFSIZE 选项

`BUFFSIZE` 选项设置每次获取（fetch）从表或视图中检索的行数。默认值是每次获取 250 行，允许的最大值是每次获取 32,767 行。上限取决于可用内存，在大多数情况下，最大行数不切实际。

## Sybase 接口

提示：Sybase 的所有连接参数都是区分大小写的。小写字符串必须用引号括起来。

如果用户名和密码包含空格或非字母数字字符，必须用引号括起来。如果省略密码，则使用默认密码 NULL。

### SYBBUFSZ 选项

`SYBBUFSZ` 参数指定从数据库视图或表检索并写入缓冲区的行数。缓冲区大小由 SAS/ACCESS 接口动态设置，以适应从表或视图读取数据时指定行数的需求。在分配此参数时应考虑可用的系统内存量。如果 `CONNECT` 语句中省略此参数，检索的行不会写入缓冲区，这可能会对性能产生不利影响。

## DB2 接口

提示：DB2 的所有连接参数都是区分大小写的。小写字符串必须用引号括起来。

如果用户名和密码包含空格或非字母数字字符，必须用引号括起来。如果包含用户名，则必须指定密码，除非通过操作系统提供身份验证。

## ODBC、OLE DB 和 SQL Server 接口

关系型和非关系型数据库管理系统都可以通过开放数据库连接（ODBC）进行访问。在 Windows ODBC 管理器中使用适当的驱动程序为数据库定义数据源。

### QUALIFIER 选项

除了 `SCHEMA` 选项外，还可以设置限定符（qualifier），允许使用数据库对象的三段式标识符。

提示：如果在连接数据库时遇到困难，请使用 ODBC 的 `PROMPT` 选项。可以在 `CONNECT` 或 `LIBNAME` 语句中指定，如下所示：

```sql
CONNECT to ODBC (prompt);
LIBNAME bluesky ODBC PROMPT;
```

此选项使用 ODBC 数据源管理器中提供的相同窗口提示您输入数据源、用户名和密码。

## 数据字典

每个 DBMS 都有一个由包含用户以及数据库对象和结构信息的表和视图组成的数据字典。只有经过适当授权的人才能通过 SAS/ACCESS 和 SQL 直通设施访问数据字典。

在下一个示例中，Oracle 用户 system 查询数据字典 *dba_users* 表以获取数据库中的用户列表。限制报告的用户名为 15 个的 `OPTIONS` 语句是在从数据库表检索所有行之后应用的。添加到内部 `SELECT` 语句的 **WHERE** 子句消除了包含美元符号 ($) 的系统相关用户名。外部 `SELECT` 语句中添加了 **ORDER BY** 子句，以从内部 `SELECT` 语句返回给 SAS 会话的行生成排序后的用户名列表。

```sql
PROC SQL;
OPTIONS OBS=15;
CONNECT to oracle as orablue
    (user=system password=manager path=bluesky);
SELECT *
FROM connection to orablue
    (SELECT username
     FROM dba_users
     WHERE username not like ('%$%'))
ORDER BY username;
DISCONNECT from orablue;
```





| 用户名 |
|---|
| ADAMS |
| BLAKE |
| CLARK |
| CTXSYS |
| DBSNMP |
| JONES |
| KATHY |
| MDSYS |
| MTSSYS |
| ORDPLUGINS |
| ORDSYS |
| OUTLN |
| SCOTT |
| SYS |
| SYSTEM |

**提示：** 对数据库中的表发出 SELECT 语句不需要使用 EXECUTE 语句。而是使用 `*SELECT... FROM CONNECTION TO*` 数据库别名来查询数据字典表。`*CREATE TABLE AS SELECT ... FROM CONNECTION TO*` 数据库别名也可用于捕获这些表中包含的信息。

## 数据库权限

### 用户创建和权限

可以使用 SQL Pass-Through Facility 的 EXECUTE 语句创建用户并为其分配权限。通过 EXECUTE 语句发出的所有语句都受数据库安全规则约束。

**提示：** GRANT 语句在 PROC SQL 中不受支持。必须通过 EXECUTE 语句将其提交给数据库。

在下一个示例中，由 `*system*` 用户发出 CREATE 和 GRANT 语句，创建一个新用户 `*taylor*`，并赋予其基本连接权限。以 `*scott*` 用户身份建立一个新的数据库连接，并授予新用户访问 Scott 其中一个表的 SELECT 权限。最后，以新用户身份建立连接，并对 `*emp*` 表执行查询。

```
PROC SQL;

CONNECT to oracle as orablue
        (user=system password=manager path=master);
EXECUTE  (create user taylor identified by tim) by orablue;
EXECUTE  (grant connect, resource to taylor) by orablue;


CONNECT to oracle as ora_scott
        (user=scott password=tiger path=master);
EXECUTE  (grant select on emp to taylor) by ora_scott;


CONNECT to oracle as ora_taylor
        (user=taylor password=tim path=bluesky);

SELECT   *
FROM     connection to ora_taylor
         (SELECT  *
          FROM    scott.emp);

DISCONNECT from orablue;
```

**提示：** 在使用 SQL Pass-Through Facility 时，对象模式（object schema）作为内部 SELECT 语句 FROM 子句中的表限定符进行指定。

使用 SAS/ACCESS LIBNAME 语句时，除非在连接参数中添加 SCHEMA 选项，否则访问的是该用户的默认模式中的对象。

每遇到一个 CONNECT 语句，都会执行一个隐含的 DISCONNECT 语句，关闭到数据库的所有打开的连接。如果遇到类似以下内容的错误消息，请重新发出 CONNECT 语句。

### SAS 日志：

```
70   PROC SQL;
71   EXECUTE(grant select on scott.emp to taylor) by orablue;
ERROR: The ORABLUE engine cannot be found.
ERROR: A connection to the orablue DBMS is not currently
        supported, or is not installed at your site.
```

**提示：** 使用 SQL Pass-Through Facility 时，在 CONNECT 语句后添加 `%PUT &SQLXMSG;` 可以查看在连接尝试失败时返回的更详细的错误消息。

在下一个示例中，向名为 `*northwind*` 的 Microsoft SQL Server 数据库中添加了一个新用户，随后授予该用户访问数据库的权限。然后对 sysusers 表发出 SELECT 语句，以确认新用户已添加到数据库中。请注意，EXECUTE 语句括号中的 SQL 语句与上一个示例中的有很大不同。

```
PROC SQL;

CONNECT to ODBC as sqlsrvr
        (datasrc='bluesky' user=kathy password=kathy);
EXECUTE   (exec sp_addlogin 'wayne', 'john', 'bluesky' ) by sqlsrvr;
EXECUTE   (exec sp_grantdbaccess 'wayne') by sqlsrvr;

SELECT    *
FROM      connection to sqlsrvr
          (SELECT name
           FROM sysusers)
ORDER BY  name;

DISCONNECT from sqlsrvr;
```

**提示：** EXECUTE 语句括号中的所有 SQL 语句都是数据库特定的，用户必须具有执行该语句所需的权限。

## PROC SQL 与 ANSI SQL 92

### ANSI 标准命名约定

ANSI 标准在任何情况下都保留关键字，而 PROC SQL 仅完全保留 CASE 关键字。下表总结了 ANSI 标准下保留的关键字。在 DBMS 中创建表时，这些关键字都不能用作表名或列名。

|   |   |   |
|---|---|---|
| AS | INNER | RIGHT |
| CASE | INTERSECT | UNION |
| EXCEPT | JOIN | USER |
| FROM | LEFT | WHEN |
| FULL | ON | WHERE |
| GROUP | ORDER |   |
| HAVING | OUTER |   |

**提示：** DQUOTE=ANSI 选项允许对数据库中存在的非 SAS 允许列名和表名进行字面解释。双引号字符串内允许所有字符。或者，可以使用 RENAME 选项临时重命名违规的列或表。

### ANSI 标准数据类型

SAS 支持以下表中列出的所有 ANSI 标准数据类型。

|   |   |   |
|---|---|---|
| Bit | Integer | Time |
| Character | Interval | Varbit |
| Date | Numeric | Varchar |
| Decimal | Real |   |
| Double Precision | Smallint |   |
| Float | Timestamp |   |

### SELECT 语句

当使用 SAS/ACCESS LIBNAME 语句连接数据库时，PROC SQL SELECT 语句的写法与对存储在原生 SAS 库中的表发出 SELECT 语句的方式相同。在使用 SQL Pass-Through Facility 时，请记住内部的 SELECT 语句会传递给数据库进行处理，并且必须使用数据库特定的 SQL 编写。外部的 SELECT 语句由 SAS 处理。

### 空值或缺失值

当用于 WHERE 子句中的列存在空值或缺失值时，结果可能会因由 SAS 还是 DBMS 处理该子句而有所不同。ANSI 兼容的 SQL 采用三值逻辑，即包含 NULL 值的比较具有特殊处理规则。任何与 NULL 值比较的值都评估为 NULL。

PROC SQL 遵循 SAS 系统处理缺失值的约定：当数值型 NULL 值与非 NULL 数字比较时，NULL 值小于所有非 NULL 值；当字符型 NULL 值与非 NULL 字符比较时，字符型 NULL 值被视为空格字符串。

下方讨论的 DIRECT_SQL_LIBNAME 选项可用于将处理工作定向到 SAS 或 DBMS（任选其一）。

> **提示：** 在传递给 DBMS 的查询中，必须使用 IS NULL 和 IS NOT NULL 运算符代替 IS MISSING 和 IS NOT MISSING。

### 处理

### 排序

在升序排序中，空值或缺失值始终包含在列表的开头；在降序排序中，空值或缺失值始终包含在排序结果的末尾。如果使用 SQL Pass-Through 设施，排序过程中对空值或缺失值的处理取决于 DBMS。空值可能放置在排序结果的开头或末尾。

### 函数和运算符

SQL 过程允许在 WHERE、HAVING 和 SELECT 子句中使用几个非 ANSI 标准的 SAS 函数和运算符。以下列表总结了 SAS 和 ANSI 函数及运算符之间的差异和限制：

- 近似匹配运算符（=*）、CONTAINS 和 SAS 幂运算符（**）不是 ANSI 标准的一部分。
- 在 ANSI 标准中，使用 <> 运算符而非 NE 或 != 来表示“不等于”（NOT EQUAL）。
- SQL 过程支持不属于 ANSI 标准的汇总函数。
- 自动重新合并汇总函数在 ANSI 标准中不可用。

**提示：** 数组函数以及 DIF 和 LAG 函数不受 PROC SQL 支持。关于 PROC SQL 中单变量函数和汇总函数的完整讨论，请参阅第 4 章“函数”。

以下表格总结了属于 ANSI SQL 92 标准的函数和运算符。列出的每个 ANSI 元素均受 Oracle、DB2、SQL Server 和 Sybase 支持。每个表格中还包括在 PROC SQL 中可用的 ANSI 元素的附加或替代形式。

| ANSI 函数 | 在 PROC SQL 中可用 |
|---|---|
| AVG | AVG, MEAN |
| BIT_LENGTH |  |
| CHARACTER_LENGTH | LENGTH |
| CONVERT |  |
| COUNT | N, COUNT, FREQ |
| EXTRACT | 类似于 SAS 日期和时间函数 |
| LOWER | √ |
| UPPER | √ |
| MAX | √ |
| MIN | √ |
| OCTET_LENGTH |  |
| POSITION | SCAN |
| SUBSTRING | SUBSTR, SUBSTRN ¹ |
| SUM | √ |
| TABLE_NAME |  |
| TABLE_SCHEMA |  |
| TRIM | TRIM, LEFT |
| TRANSLATE |  |

¹ SAS 版本 9。




## ANSI 运算符

| ANSI 运算符 | 在 PROC SQL 中可用 |
|---|---|
| () | √ |
| *, /, +, -, = | √ |
| <, >, <=, >= | √ |
| <> | ^=, ~=, ¬=, <> |
| AND | √ |
| BETWEEN | √ |
| EXISTS | √ |
| IN | √ |
| LIKE | √ |
| NOT | √ |
| NULL | √ |
| OR | √ |
| \|\| | √ |

除上述列出的 ANSI 标准元素外，每种数据库专用的 SQL 语言都包含其自己独有的一组函数和运算符。传递给 DBMS 进行处理的 SELECT 语句可以包含该数据库 SQL 语言中有效的任何函数。

**提示：** 所有 ANSI 标准函数都可以传递给 DBMS 进行处理。要使用 DBMS 不支持的 SAS 函数，请使用下一节中讨论的 DIRECT_SQL 选项强制 SAS 处理这些函数。

### ESCAPE 字符

从 SAS 8.2 版开始，可以指定一个转义字符，以允许使用 LIKE 运算符匹配通配符字符。转义字符强制将下一个字符按字面解释，而不是作为通配符字符。每个关系数据库系统都有一个默认转义字符。LIKE 子句的转义字符可以指定数据库默认值，也可以为 SAS 处理的语句指定替代转义字符。但是，对于包含在 SQL Pass-Through Facility EXECUTE 语句中的 DBMS 专用 SQL 语句，必须使用数据库默认转义字符。

## ORDER BY 子句

默认情况下，ORDER BY 子句按升序对每个列出的列进行排序。可以使用 SORTSEQ 选项为 PROC SQL 设置替代的默认排序序列。此功能不属于 ANSI 标准（SQL2）。

## 使用两个或多个表

PROC SQL 支持所有 ANSI 标准（SQL2）子查询、连接和集合运算符。

PROC SQL 还支持一个额外的 OUTER UNION 运算符。此外，SQL 过程允许对列数不同但数据类型匹配的表执行集合操作。通过在处理该操作时按需创建虚拟列，可以实现这一附加功能。

## 创建和管理表与视图

创建表时，必须应用数据库特定的数据类型。不能添加第 6 章“创建和管理表与视图”中讨论的默认标题和其他列修饰符。

**提示：** PROC SQL 不支持 COMMIT 和 ROLLBACK 语句。这些语句必须使用 EXECUTE 语句提交。

在下图中，名为 *orders* 的表在 Oracle 和 Microsoft SQL Server 数据库中都会创建。数据库连接通过 LIBNAME 语句建立，并使用适合该数据库的连接参数。PROC SQL CREATE 语句中指定的数据类型会被转换为数据库可比较的数据类型。在此示例中，订单日期列已被转换为适合每个数据库的 DATETIME 数据类型。如果您查看写入 SAS 日志的每个表的描述，您会注意到在 Oracle 数据库中，ord_date 列被分配了 DATETIME20. 格式，而在 SQL Server 数据库中被分配了 DATETIME22.3 格式。您还会注意到，为产品代码表列指定的格式和标签在两种情况下都被忽略。

**提示：** DBMS 将 PROC SQL CREATE 语句中指定的 SAS 日期格式转换为 DATE 或 DATETIME 数据类型时，可能会产生意外结果。此时使用的是数据库的默认 DATE 或 DATETIME 数据类型，而不是默认的 SAS DATE 格式。要强制正确解释 SAS 日期，必须使用 SASDATEFMT 数据集选项。有关 SASDATEFMT 的更多信息将在本节后面介绍。

```sas
PROC SQL;
LIBNAME oracle ORACLE user=scott password=tiger path=master schema=bluesky;
CREATE table oracle.orders (
prodCode char(10) format $6. label="Product",
ord_date date,
quantity num,
totsale num,
currency char(3),
delCode char(3),
clientNo num,
invoice char(10));
DESCRIBE table oracle.orders;
```

```sas
LIBNAME sqlsrvr ODBC datasrc='bluesky' user=wayne password=john;
PROC SQL;
CREATE table sqlsrvr.orders (
prodCode char(10) format $6. label="Product",
ord_date date,
quantity num,
totsale num,
currency char(3),
delCode char(3),
clientNo num,
invoice char(10));
DESCRIBE table sqlsrvr.orders;
```

## SAS 日志：

```text
973  DESCRIBE table orablue.orders;
NOTE: SQL table orablue.orders was created like:

   CREATE table orablue.orders (
      PROCCODE char(10) format=$10. informat=$10. label='PRODCODE',
      ORD_DATE num format=DATETIME20. informat=DATETIME20.
      label='ORD_DATE',
      QUANTITY num label='QUANTITY',
      TOTSALE num label='TOTSALE',
      CURRENCY char(3) format=$3. informat=$3. label='CURRENCY',
      DELCODE char(3) format=$3. informat=$3. label='DELCODE',
      CLIENTNO num label='CLIENTNO',
      INVOICE char(10) format=$10. informat=$10. label='INVOICE'
   );

   create table sqlsrvr.orders (
      prodCode char(10) format=$10. informat=$10. label='prodCode',
      ord_date num format=DATETIME22.3 informat=DATETIME22.3
      label='ord_date',
      quantity num label='quantity',
      totsale num label='totsale',
      currency char(3) format=$3. informat=$3. label='currency',
      delcode char(3) format=$3. informat=$3. label='delCode',
      clientNo num label='clientNo',
      invoice char(10) format=$10. informat=$10. label='invoice'
   );
```

**提示：** 在数据库中创建表时，SAS 日志中会出现以下消息：

注意：SAS 变量标签、格式和长度不会写入 DBMS 表。

如果您检查上面示例中的产品代码列描述，您会注意到 CREATE TABLE 语句中指定的标签和格式未应用于数据库表。

使用 SAS/ACCESS 处理日期可能会很棘手：SAS 日期值被假定为与 DBMS 的默认 DATE 或 DATETIME 数据类型相匹配的格式。在下一个示例中，PROC SQL INSERT 语句用于将几行订单信息加载到上一个示例中创建的 Microsoft SQL Server 表中。

尽管这些 INSERT 语句处理时没有错误，但日期设置不正确，如从 orders 表生成的报告所示。

```sql
PROC SQL;
LIBNAME sqlsrvr ODBC datasrc='bluesky' user=wayne password=john;

INSERT into sqlsrvr.orders
values('600125','10mar2004'd,100,1250,'SGD','EXP',4008,'040310-04');

INSERT into sqlsrvr.orders
values('200507','08apr2004'd,20,1490,'SGD','EXP',4008,'040408-01');

INSERT into sqlsrvr.orders
values('300456','10apr2004'd,55,797.5,'EUR','EXP',6090,'040410-01');

INSERT into sqlsrvr.orders
values('200145','12apr2004'd,700,39375,'USD','EXE',2010,'040412-01');

SELECT *
FROM sqlsrvr.orders;
```

| prodCode | ord_date | quantity | totsale | currency | del Code | clientNo | invoice |
|---|---|---|---|---|---|---|---|
| 600125 | 01JAN1960:04:29:00.000 | 100 | 1250 | SGD | EXP | 4008 | 040310-04 |
| 200507 | 01JAN1960:04:29:29.000 | 20 | 1490 | SGD | EXP | 4008 | 040408-01 |
| 300456 | 01JAN1960:04:29:31.000 | 55 | 797.5 | EUR | EXP | 6090 | 040410-01 |
| 200145 | 01JAN1960:04:29:33.000 | 700 | 39375 | USD | EXE | 2010 | 040412-01 |

可以使用 SASDATEFMT 选项在从 DBMS 表的日期列插入或检索行时指定 SAS 日期格式。将下一个示例中的查询和结果与上一个示例中的查询和结果进行比较。已在每个 INSERT 语句中添加 SASDATEFMT 选项，为插入 orders 表的订单日期（ord_date）列的值指定 DATE9. 格式。现在，DBMS 已正确解释新插入行的订单日期。还在 SELECT 语句的 FROM 子句中添加了相同的选项，以控制检索行时日期的显示。如果不使用此选项，日期将使用 DATETIME22.3 SAS 格式显示，该格式是 Microsoft SQL Server 中的默认 DATETIME 数据类型。

```sas
PROC SQL;
   LIBNAME sqlsvr ODBC datasrc='bluesky' user=wayne password=john;

   INSERT into sqlsvr.orders (sasdatefmt=(ord_date='date9.'))
   values('600125','10mar2004'd,100,1250,'SGD','EXP',4008,'040310-04');

   INSERT into sqlsvr.orders (sasdatefmt=(ord_date='date9.'))
   values('200507','08apr2004'd,20,1490,'SGD','EXP',4008,'040408-01');

   INSERT into sqlsvr.orders (sasdatefmt=(ord_date='date9.'))
   values('300456','10apr2004'd,55,797.5,'EUR','EXP',6090,'040410-01');
   INSERT into sqlsvr.orders (sasdatefmt=(ord_date='date9.'))
   values('200145','12apr2004'd,700,39375,'USD','EXE',2010,'040412-01');

   SELECT *
   FROM sqlsvr.orders (sasdatefmt=(ord_date='date9.'));
```

| prodCode | ord_date | quantity | totsale | currency | del Code | clientNo | invoice |
|---|---|---|---|---|---|---|---|
| 600125 | 01JAN1960 | 100 | 1250 | SGD | EXP | 4008 | 040310-04 |
| 200507 | 01JAN1960 | 20 | 1490 | SGD | EXP | 4008 | 040408-01 |
| 300456 | 01JAN1960 | 55 | 797.5 | EUR | EXP | 6090 | 040410-01 |
| 200145 | 01JAN1960 | 700 | 39375 | USD | EXE | 2010 | 040412-01 |
| 600125 | 10MAR2004 | 100 | 1250 | SGD | EXP | 4008 | 040310-04 |
| 200507 | 08APR2004 | 20 | 1490 | SGD | EXP | 4008 | 040408-01 |
| 300456 | 10APR2004 | 55 | 797.5 | EUR | EXP | 6090 | 040410-01 |
| 200145 | 12APR2004 | 700 | 39375 | USD | EXE | 2010 | 040412-01 |




**提示：** 使用 SASDATEFMT 指定 SAS 日期格式可确保数据库正确处理日期。在处理日期值时，应测试 INSERT 语句以确保结果准确。可以考虑将 DBCOMMIT 设置为一个值，使更改在您审阅新行之前不会永久生效。即使尚未提交，也可以在 INSERT 语句之后发出 SELECT 语句来查看新插入的行。在上面的示例中，直到执行 QUIT 语句时，更改才会提交到数据库。

## ROLLBACK 和 COMMIT

PROC SQL 不支持 ROLLBACK 和 COMMIT 语句。要使用这些语句，必须通过 SQL 直通（Pass-Through）功能的 EXECUTE 语句将它们提交给 DBMS。

下一个示例展示了 SAS/ACCESS 与 SQL 直通功能之间的一些差异。在此示例中，以用户 *scott* 的身份连接到 Oracle 数据库，在其模式（schema）中创建一个新 *orders* 表并向该表添加行。请注意，CREATE TABLE 语句包含了 Oracle 特有的数据类型，如 VARCHAR2 和 NUMERIC。此外，INSERT 语句中的订单日期采用了 Oracle 能识别的格式；无需添加 SASDATEFMT 选项。首先插入第一行并执行 COMMIT；然后插入第二行，随后执行 ROLLBACK。

```sql
PROC SQL;
CONNECT to oracle as orablue(user=scott password=tiger
      path=master);

EXECUTE( CREATE table neworder (
    prodCode    varchar2(10) ,
    ord_date    date,
    quantity    numeric,
    totsale     numeric,
    currency    varchar2(3),
    delCode     varchar2(3),
    clientNo    numeric,
    invoice     varchar2(10))
  ) by orablue;

EXECUTE( INSERT into neworder
values('200145','12apr2004',700,39375,'USD','EXE',2010,'0404
12-01')
) by orablue;
EXECUTE( COMMIT) by orablue;

EXECUTE( INSERT into neworder
values('200507','08apr2004',20,1490,'SGD','EXP',4008,'040408
-01')
) by orablue;

EXECUTE( ROLLBACK) by orablue;

SELECT *
FROM CONNECTION TO orablue
(SELECT *
FROM neworder);

DISCONNECT from orablue;
```

SELECT 语句的输出如下所示。表中只有第一行，因为第二条 INSERT 语句被回滚了。回滚只影响第二条 INSERT 语句，因为回滚只会撤销自上次 COMMIT 语句以来发出的语句。

| PRODCODE | ORD_DATE | QUANTITY | TOTSALE | CURRENCY | DELCODE | CLIENTNO | INVOICE |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 200145 | 12APR2004:00:00:00 | 700 | 39375 | USD | EXE | 2010 | 040412-01 |

**提示**：UNDO_POLICY 选项在表更新期间发生错误时提供了 ROLLBACK 语句的部分功能。有关 PROC SQL 选项的更多信息，请参阅第 2 章“使用 PROC SQL”。

## VALIDVARNAME 选项

在早期版本中，长度超过 8 个字符的数据库列名会被自动截断。不过，从 SAS 8 版开始，允许使用最长 32 个字符的变量名。如果您使用为 SAS 6 版或 7 版编写的 PROC SQL 语句，那么在 SAS 9 中无法正确解释视图中存储的超过 8 个字符的变量名引用。

VALIDVARNAME 选项用于控制在本次会话中，SQL 直通功能所使用的 SQL 语句应应用哪个 SAS 版本的变量命名规则。

*一般形式：*

```
options VALIDVARNAME= V7 | V6 | UPPERCASE | ANY
```

自 SAS 7 版起，V7 设置是所有 SAS 版本的默认设置。该设置将通过与 SQL 直通功能访问的数据库表中的列名映射为有效的 SAS 7 版名称。适用于 SAS 7 版名称的规则如下：

- 名称中最多允许使用 32 个字母数字字符和下划线 (_)。
- 允许混合大小写。
- 名称必须以字符或下划线开头。
- 任何非 SAS 字符都会被映射为下划线 (_)。
- 如果截断后出现两个或更多相同的列名，则会在每个重复名称后附加一个计数器 (0,1,2,...)，以创建唯一的名称。

### VALIDVARNAME=UPPERCASE

此设置会使 SQL 语句中引用的所有列名在传递给数据库时转换为大写。

### VALIDVARNAME=ANY

ANY 设置允许 SQL 直通功能语句引用不符合 SAS 命名约定的列名。应用此设置时，包含下划线以外符号的 DBMS 列名会被 SAS 解释为有效名称。

**提示：** 如果在处理早期版本创建的视图时遇到问题，请使用 DESCRIBE VIEW 语句。系统将显示最初用于创建该视图的 PROC SQL 语句，从而便于您轻松重建该视图。

## 优化 PROC SQL 性能

为优化 SQL 过程的性能，某些操作会直接传递给 DBMS 进行处理。当 DBMS 处理 SQL 语句时，只有结果行而非整个表会被传递给 SAS 会话。

提示：使用 SASTRACE=',,,D' 系统选项可获取有关 SQL 语句是由 SAS 全部处理、部分处理，还是传递给 DBMS 处理的信息。可使用 SASTRACELOC=filename 选项将跟踪信息定向到文件：

```
OPTIONS sastrace=',,,D' sastraceloc=dblog
```

如果在 LIBNAME 语句上建立了引用 DBMS 的 libref，或在 SQL 语句中包含 USING 子句，则处理可能会传递给 DBMS。DBMS 或 SAS 控制处理的条件概述如下：

- 通过 SQL 直通功能提交的所有 DBMS 专用语句都由 DBMS 而非 SAS 处理。
- 如果 SAS/ACCESS 能将 SAS 语句转换为 DBMS 专用的 SQL，则该语句由 DBMS 处理。
- 包含 INTO 子句的 SELECT 语句由 SAS 处理。
- 如果在 SELECT 子句中指定了 DISTINCT 运算符，则由 DBMS 处理。唯一行会返回给 SAS 进行进一步处理。
- 只要可能，WHERE 子句的处理都由 SAS 完成。
- 如果 PROC SQL 语句包含数据集选项，则由 SAS 处理该语句。
- 如果 SELECT 语句的写法需要重新合并汇总统计数据，则由 SAS 处理该语句。
- UNION 连接由 SAS 处理。
- 截断比较由 SAS 处理。
- 如果包含 USING 子句的 SELECT 语句中只有部分而非全部函数可以传递给 DBMS 处理，则可将剩余函数转换为 DBMS 专用函数，从而使所有函数都能传递给 DBMS。

**提示：** 如果 DBMS 表中的一个或多个列包含 NULL 值，请仔细检查结果。处理 WHERE 子句时，DBMS 可能会忽略 NULL 值，而 SAS 则不会。有关更多信息，请参阅上文关于 NULL 值的部分。

## 将函数传递给 DBMS

所有 ANSI 标准函数（如 MAX、COUNT 和 MEAN）都可以由 SAS 直接传递给 DBMS。在某些情况下，SAS 可以将仅 SAS 支持的函数转换为 DBMS 已知的等效函数。例如，SAS 的 UPCASE 函数在 DB2 中会被转换为 UCASE 函数，在 Oracle 中会被转换为 UPPER 函数。

**提示：** 本附录前面部分包含了 ANSI 标准函数与 SAS 函数的对照摘要。有关可转换为 DBMS 专用函数的详细信息，请参阅适用于您所用数据库的 Base SAS 文档。

## 将连接传递给 DBMS

当两个或多个表的连接由 DBMS 处理、且只有结果传递给 SAS 会话时，性能可以得到提升。只有连接表中满足连接条件的行会返回给会话，而不是返回每个表中的所有行。

驻留在 DBMS 中的两个或多个表之间的内连接可以由 DBMS 处理。另一方面，外连接必须支持 ANSI 外连接语法，或满足下表所述的条件。

| DBMS | 外连接的条件 |
| --- | --- |
| Informix | 仅两个表之间的外连接 |
| SQL Server 和 ODBC | 包含两个或多个表之间外连接的查询不能同时包含内连接 |
| Sybase | 包含两个或多个表之间外连接的查询不能同时包含 WHERE 子句 |




Oracle 是一个例外，它不支持 ANSI 标准的外连接语法；两个或多个表之间的外连接可以传递给 Oracle 数据库进行处理。当外连接被传递给数据库时，PROC SQL 查询会生成 Oracle 特定的外连接语法。

即使您的连接符合指南要求，数据库管理系统（DBMS）也可能无法处理该连接。DBMS 可能会因各种原因拒绝生成的 SQL 语法，且并非所有原因都是显而易见的。LIBNAME 语句会阻止成功处理。向 DBMS 的传输可能会因以下原因而失败：

-   存储在不同数据库中的表之间的连接无法传递给数据库进行处理。如果您的查询包含引用多个 LIBNAME 语句中某个 DBMS 的 libref，则连接参数（如服务器和用户 ID）必须相同。
-   包含影响锁定等控制选项的 LIBNAME 语句也会阻止查询传递到 DBMS。在指定控制项之前，请仔细考虑其对性能的影响。
-   如果在您的查询中指定了数据集选项，连接也不会传递到 DBMS 进行处理，因为此类选项对于数据库来说是外部的。

**提示：** 如果您的查询满足所有条件但仍未传递到 DBMS 进行处理，请在您的程序中添加 %PUT %SYSDBRC 和 %PUT %SUPERQ(SYSDBMSG) 以获取 DBMS 错误返回码及其含义。虽然也可以使用 %PUT &SYSDBMSG，但 %SUPERQ 会屏蔽可能从 DBMS 返回的任何特殊字符。有关宏变量的更多信息请参阅第 7 章“构建交互式应用程序”。

## DIRECT_SQL 选项

可以设置 LIBNAME 选项 DIRECT_SQL 以阻止 SQL 语句处理的全部或部分传递到 DBMS。默认情况下，DIRECT_SQL=YES 导致 PROC SQL 尝试将 SQL 语句传递给数据库进行处理。该选项的设置摘要见下表。

| DIRECT_SQL 设置 | 效果 |
| :--- | :--- |
| NO | SQL 连接不会传递到 DBMS；但是，其他 SQL 语句可以传递到 DBMS。 |
| NONE | 所有 SQL 均由 SAS 处理。 |
| NOFUNCTIONS | SAS 处理所有函数；SQL 语句中的其他操作或子句可能传递到 DBMS 进行处理。 |
| NOMULTIOUTJOINS | SAS 处理涉及 2 个以上表的外连接；涉及两个表的外连接传递到 DBMS 进行处理。 |
| NOGENSQL | SAS 处理整个 SQL 语句。 |
| NOWHERE | SAS 处理 SQL 语句的 WHERE 子句；其他子句可能传递到 DBMS 进行处理。 |
| YES | 默认值；满足上述条件的连接提交到 DBMS 进行处理。 |

在许多情况下，DIRECT_SQL 设置用于防止 PROC SQL 尝试将查询传递到无法由该 DBMS 处理的 DBMS。例如，可以使用 DIRECT_SQL=NOMULTIOUTJOINS 允许两个表之间的外连接传递到 Informix，但不允许两个以上表之间的外连接传递。如果您记得上面表格之前的表格内容，Informix 会拒绝涉及两个以上表的外连接。

如果本地有可改善 WHERE 子句性能但数据库中不可用的索引，也可以将 DIRECT_SQL 选项设置为 NOWHERE。

## DBINDEX、DBKEY 和 MULTI_DATASRC_OPT 选项

如果连接无法传递到 DBMS 进行处理，当 SAS 处理连接时，它会为连接中涉及的每个表运行单独的查询。默认情况下，SAS 在处理 DBMS 表和 SAS 数据集之间的连接之前会读取整个 DBMS 表。对于大型 DBMS 表，DBKEY、DBINDEX 和 MULTI_DATASRC_OPT 选项会导致获取 DBMS 数据的一个子集用于连接。因此，它们可以提高大型 DBMS 表与较小的 SAS 表之间连接的性能。

**提示：** DBINDEX 的默认值因数据库而异。DB2 OS/390 不可用 DBINDEX。

如果将 DBINDEX=YES 指定为 LIBNAME、数据集或 PROC SQL 选项，系统会搜索查询中连接的所有表中的所有索引。SAS 评估每个索引以确定其是否适用。如果存在与连接列具有相同属性的索引，PROC SQL 将使用该索引。

**提示：** 如果已知存在合适的索引，可以直接通过 DBINDEX='index-name' 指定。

DBKEY 数据集选项指定 FROM 子句中连接表中的键列。SAS 检查 DBMS 表中与键列匹配的值，并且只有这些行才返回给 SAS 进行处理。DBKEY 数据集选项最适合应用于具有与键列相关联的索引的小型表。

**注意：** DBINDEX 和 DBKEY 可能会降低性能。仅在有索引可用时才应使用它们。DBKEY 优先于 DBINDEX，因为 DBINDEX 必须访问系统表以定位所有可用索引。考虑使用 MULTI_DATASRC_OPT 而不是 DBKEY，因为它可能提供更好的性能。

MULTI_DATASRC_OPT = IN_CLAUSE 选项根据较小表中的唯一值创建 IN 子句。然后使用 IN 子句中的值来限制从 DBMS 检索的行。

DBINDEX 和 DBKEY 选项是互斥的；DBKEY 优先于 DBINDEX。如果同时指定了 MULTI_DATASRC_OPT 和 DBKEY，MULTI_DATASRC_OPT 会覆盖 DBKEY。DBCONDITION 选项覆盖所有这些选项。

## DBCONDITION 选项

此选项导致 CREATE VIEW 语句中的选择标准传递到 DBMS 进行处理。与视图相关的 SELECT 语句的 WHERE 子句指定为 DBCONDITION 的值。

在以下示例中，从先前示例中在 Bluesky SQL Server 数据库中创建的 *orders* 表创建了一个视图。指定在 DBCONDITION 选项上的 WHERE 子句直接传递给数据库进行处理。数据库还被指示将订单日期（ord_date）转换为 SAS 日期格式。

```sql
PROC SQL;
CREATE VIEW recent_orders as
    SELECT prodcode "Product Code" , ord_date "Order Date" ,
           quantity "Quantity", totsale "Total Sale", currency
           "Currency",
           delcode "Delivery Code" ,clientno "Client Number"
    FROM   sqlsrvr.orders
           (DBCONDITION= "WHERE ord_date > '01JAN2004'"
            sasdatefmt=(ord_date='date9.'))
    USING LIBNAME sqlsrvr ODBC datasrc='bluesky' user=wayne
           password=john;

    SELECT *
    FROM   recent_orders;
```

| Product Code | Order Date | Quantity | Total Sale | Currency | Delivery Code | Client Number |
|---|---|---|---|---|---|---|
| 600125 | 10MAR2004 | 100 | 1250 | SGD | EXP | 4008 |
| 200507 | 08APR2004 | 20 | 1490 | SGD | EXP | 4008 |
| 300456 | 10APR2004 | 55 | 797.5 | EUR | EXP | 6090 |
| 200145 | 12APR2004 | 700 | 39375 | USD | EXE | 2010 |

**提示：** 如果指定了 DBCONDITION，则 DBINDEX 和 DBKEY 均被忽略。

## 第 2 章：使用 PROC SQL

### PROC SQL 概念

-   PROC SQL 可用于创建、维护和报告表以及其他对象（如视图），这些对象存储在 SAS 永久或工作库中，或存储在关系数据库中。
-   在数据库内工作时，用户需要适当的数据库权限。

### 表结构

-   表由一个或多个列定义，并保存数据行。它们与 SAS 数据集是同义词。
-   索引和约束可以应用于表中的一个或多个列。
-   表可以在 RDBMS 中创建，或在 SAS 永久或 WORK 库中创建。通过 PROC SQL、Base SAS 和其他 SAS 过程访问表。要创建和访问 RDBMS 表，用户必须具有适当的权限。

### 约束

-   可以将几种类型的约束应用于表中的一个或多个列。PROC SQL 可用于在存储在 RDBMS 或 SAS 永久或工作库中的表上构建约束。要对 RDBMS 表应用约束，用户必须具有适当的权限。
-   主键由唯一标识表中一行值的一个或多个列组成。
-   外键强制两个或多个表中常见列值之间的关系。如果在两个存储在不同表中的列之间建立外键关系，则只允许在这些表的该列中出现的值。
-   可以添加 UNIQUE 约束到表中的列，以防止该列中出现重复值。
-   使用 CHECK 约束来根据标准检查传入的列值。
-   NOT NULL 约束防止空值或缺失值输入到列中。

### PROC SQL 与 SAS DATA 步

-   PROC SQL 完成了传统 SAS DATA 步和过程的许多相同任务。但是，语句和过程调用的数量可能会显著减少。

### PROC SQL 命名约定

-   SAS 命名约定适用于 PROC SQL；但是，必须考虑 ANSI 标准保留字。
-   表名、列名和别名可以分配最多 32 个字符的名称，包括字母数字字符和下划线。
-   数据库内表、列和别名的允许名称受 RDBMS 保留字列表的影响。保留字列表取决于数据库系统遵循 ANSI 标准的程度。





### PROC SQL 注释

-   可以按照与向 Base SAS 语句和 SAS 过程添加注释相同的方式，向 PROC SQL 语句添加注释。

### LIBNAME 语句

-   LIBNAME 语句为存储位置指定一个 libref 或名称。
-   后续的 SQL 语句包含两级名称，以访问存储在特定库中的表。

### DESCRIBE 语句

-   DESCRIBE 语句显示与表或视图关联的列、数据类型和索引的信息。

### 使用数据库

-   可以使用 SAS/ACCESS LIBNAME 语句或 SQL 直通（Pass-Through）功能，针对关系数据库系统中存储的表和其他对象（如视图）发出 PROC SQL 语句。

### SAS/ACCESS LIBNAME 语句

-   用于引用数据库时，LIBNAME 语句包含连接字符串。会话中可以包含一个或多个引用数据库位置或磁盘位置的 LIBNAME 语句。
-   具有相应数据库权限的用户可以针对数据库表发出 PROC SQL 语句。
-   选定 RDBMS 的连接字符串详细信息见附录 C，“数据库用户信息”。

### SQL 直通功能

-   也可以使用包含适当连接参数的 CONNECT 语句连接到数据库。DISCONNECT 语句终止与数据库的连接。
-   特定于数据库的 SQL 语句可以传递给数据库；此类语句称为 INNER（内部）语句。用户必须具有在数据库内工作的适当权限。
-   数据库返回的结果集被传回 SAS 会话。称为 OUTER（外部）语句的附加 SQL 语句应用于该结果集。
-   选定 RDBMS 的连接参数详细信息见附录 C，“数据库用户信息”。

### PROC SQL 选项

-   许多 SAS 数据集选项和系统选项都可以在 PROC SQL 中应用。
-   除了标准输出之外，通过 PROC SQL 生成的报表还可以使用输出交付系统（ODS）选项。PROC SQL 的输出也可以用作其他 SAS 过程和 DATA 步的输入。

## 第 3 章：理解 SELECT 语句

### SELECT 语句

-   SELECT 语句（查询）由两个或多个子句组成，这些子句控制从表中报告的列和行。SELECT 语句需要 SELECT 子句和 FROM 子句。所有其他子句都是可选的。
-   子句添加到 SELECT 语句中有固定的顺序。顺序如下：SELECT、INTO、FROM、ON、WHERE、GROUP BY、HAVING、ORDER BY、USING。

### SELECT 子句

-   SELECT 语句的 SELECT 子句（必需）包含一个列表，列出要从一个或多个表中写出的列和表达式的内容。
-   SELECT 子句中的表达式可以包括列、函数、数学表达式或子查询。
-   标准的 SAS 标签和格式选项可以应用于任何列或表达式。
-   可以为 SELECT 子句中的列或表达式指定别名或新变量名。

### FROM 子句

-   FROM 子句（必需）包含 SELECT 子句中指定的列所在的表的名称。
-   FROM 子句中可以引用两级表名，这些表名表示存储在磁盘上或 RDBMS 中的永久表。

### WHERE 子句

-   WHERE 子句（可选）条件或条件集决定 SELECT 语句检索表的哪些行。
-   WHERE 子句可以引用不属于 SELECT 子句一部分的列。
-   如果在 SELECT 子句中创建的表达式和函数包含 CALCULATED 关键字，则可以成为 WHERE 子句条件的一部分。
-   WHERE 子句中允许使用单一函数（single functions）。不允许在 WHERE 子句中使用汇总函数。
-   WHERE 子句可用于指定连接两个或多个表的条件。表连接在第 5 章“使用两个或多个表”中讨论。

### ORDER BY 子句

-   ORDER BY 子句（可选）对检索到的表行进行排序。
-   SORTSEQ 选项可用于修改 ORDER BY 子句处理中使用的默认升序排序顺序。

### GROUP BY 子句

-   GROUP BY 子句（可选）按一个或多个类别划分选定的行，并为每个类别计算汇总函数结果。
-   SELECT 子句中不属于汇总函数的所有列或表达式通常都包含在 GROUP BY 子句中，尽管这并非严格必要。
-   GROUP BY 子句不一定会生成排序的结果列表；如果需要排序，应包含 ORDER BY 子句。

### HAVING 子句

-   HAVING 子句（可选）将筛选条件应用于通过 SELECT 语句的 GROUP BY 子句生成的数据组或类别。
-   WHERE 子句可以与 HAVING 子句结合使用；它用于限制传递给 GROUP BY 子句进行处理的行。
-   HAVING 子句中允许使用汇总函数。

### ON 子句

-   当 FROM 子句包含 JOIN 关键字时，总是包含 ON 子句（可选）。它指定连接两个或多个表的条件。表连接在第 5 章“使用两个或多个表”中讨论。

### USING 子句

-   USING 子句（可选）将 LIBNAME 语句嵌入到作为 CREATE VIEW 语句一部分的 SELECT 语句中。关于视图和 USING 子句的详细信息见第 6 章“创建和管理表与视图”。

### INTO 子句

-   通过使用 INTO 子句（可选），可以将 SELECT 语句检索到的值赋给宏变量。关于宏的详细信息见第 7 章“构建交互式应用程序”。

### SAS/ACCESS 和 SQL 直通功能用户

-   如果使用 SAS/ACCESS 形式的 LIBNAME 语句，则可以直接通过 PROC SQL 访问存储在 RDBMS 中的表。如果通过 USING 子句将 LIBNAME 语句并入 CREATE VIEW 语句，则每次访问该视图时都会建立与数据库的连接。在引用该视图的语句结束后，连接会自动终止。
-   第 3 章“理解 SELECT 表”中包含的 SELECT 语句信息适用于通过 SAS/ACCESS 针对 RDBMS 发出的语句。对于 SQL 直通功能，请务必注意以下几点：
  -   SELECT 语句的子句和选项可以作为外部 SELECT 语句的一部分包含在内。
-   SAS 格式选项只能应用于外部 SELECT 语句的 SELECT 子句中列出的列。
-   内部 SELECT 语句只能包含可由 RDBMS 解析的那些子句和选项。
-   附录 C，“数据库用户信息”，包含适用于 SAS/ACCESS 和 SQL 直通功能用户的 RDBMS 特定信息。

## 第 4 章：函数

### SAS 函数与 PROC SQL

-   PROC SQL 支持大多数 SAS DATA 步函数，并包括一个额外的函数 COALESCE。

### 单行函数

-   单一函数应用于表中每条记录中指定列的值。COALESCE 函数是仅在 PROC SQL 中可用的特殊函数。

### 汇总函数

-   汇总函数为指定的每组数据返回单个值。如果未指定组，则该函数为从表读取的所有记录返回一个值。汇总函数通常与 GROUP BY 子句一起使用。

### 重新合并汇总函数结果

-   SAS 会自动为某个组计算汇总函数，并将该单个值与表中的每条记录合并。

### SAS/ACCESS 和 SQL 直通功能用户

-   使用 SQL 直通功能针对数据库提交的内部 SQL 语句中，并非所有 SAS 支持的函数都可用。但是，可以将它们添加到作用于 RDBMS 返回结果的外部 SELECT 查询中。





- 通过 SAS/ACCESS LIBNAME 语句访问数据库中的表时，所有 SAS 支持的函数均可用。
- 本章在特定函数中包含了部分面向数据库用户的信息；有关 PROC SQL 函数与数据库配合使用的完整讨论，请参阅附录 C“面向数据库用户的信息”。有关 SQL 直通（Pass-Through）功能的内部和外部 SELECT 查询的更多信息，请参阅第 2 章“使用 PROC SQL”和附录 C“面向数据库用户的信息”。

## 第 5 章：使用两个或多个表

### 连接操作

- 通过在 FROM 子句中列出所有源表，或使用 FROM-ON 子句的组合，可以从多个表中提取数据。支持最多 32 个表的连接。
- ON 子句或 WHERE 子句设定用于构造连接的条件。连接分为内连接或外连接。

### 内连接

- 内连接将一个表中的行与另一个表中的行进行匹配。内连接有四种类型：交叉连接、等值连接、非等值连接和自连接。

### 交叉连接（笛卡尔积）

- 交叉连接生成的结果集包含 FROM 子句中列出的两个或多个表的所有可能的行组合。这种形式的连接不要求各表中存在具有相同值的列。

### 等值连接（简单）

- 等值连接生成的结果集仅包含两个或多个表中在一个或多个列上具有匹配值的行。匹配条件在 WHERE 子句中设定。或者，也可以使用 ON 子句来指定用于连接的列。

### 非等值连接

- 非等值连接生成的结果集包含一个表中满足由第二个表所设定条件的行。该条件使用比较运算符书写。第二个表中的行不包含在结果集中。

### 自连接

- 使用自连接或自反连接可以将一个表与自身连接。当需要遍历表以获取一个或多个值，而这些值又成为用于选择表中行的条件的一部分时，这类连接非常有用。它们与子查询类似。

### 外连接

- 外连接以与内连接相同的方式将一个表的行与另一个表的行进行匹配。不过，外连接还包含来自一个表或两个表的未匹配行。外连接有三种类型：左连接、右连接和全连接。

### 左外连接和右外连接

- 左外连接和右外连接生成的结果集包含一个表中与另一个表中的行相匹配的所有行，以及连接表达式中运算符左侧或右侧的表中的未匹配行。

### 全外连接

- 全外连接生成的结果集包含一个表中与另一个表中的行相匹配的所有行，以及两个表中的未匹配行。

### 集合操作

- 集合操作与连接操作或 SAS DATA 步合并操作类似，都是将一个表中检索到的行与另一个表中的行合并为单一数据源。合并的性质由所使用的集合运算符决定。
- 一个 PROC SQL 语句中可以出现一个或多个集合操作，第一个集合操作的结果或行集会被传递给下一个集合操作。
- 可选的 CORRESPONDING（CORR）关键字使 SAS 能够按名称而不是按位置来匹配各表中的列。
- 默认情况下，所有重复行都会被消除；可选的 ALL 关键字可与大多数集合运算符一起使用，以修改对重复行的处理方式。

### 并集（UNION）

- UNION 操作将一个表中检索到的行或行集与另一个表的行或行集连接起来，并报告各自的不重复行。各表提供的公共列值报告在同一列中。
- 除非包含 CORRESPONDING（CORR）关键字，否则所指定列的数据类型必须具有兼容性。
- OUTER UNION 操作将一个表中检索到的行或行集与另一个表的行或行集连接起来，除非添加 CORRESPONDING（CORR）关键字，否则会分别报告每个表的所选列。
- CORRESPONDING（CORR）关键字将一个表的所选列的对应列值与另一个表的对应列值合并。

### 差集（EXCEPT）

- EXCEPT 操作的结果集包含一个表中在所选列上与另一个表没有匹配值的行。

### 交集（INTERSECT）

- INTERSECT 操作的结果集包含一个表中在所选列上与第二个表具有匹配值的行。

### 子查询

- 查询可以在 WHERE 或 HAVING 子句中使用子查询，将其与从另一个表返回的一个或多个值进行比较。比较可以使用数学运算符或 IN 运算符书写。有若干特殊运算符可用于子查询。除非应用存在性测试，否则子查询在其 SELECT 语句中只能引用单个列。

### 返回单个值的子查询

- 通过子查询生成的单个值可以使用 =、> 或 < 等数学运算符与另一个表中的值进行比较。

### 返回多个值的子查询

- 子查询从单个列中选择的多个值可以使用 IN 运算符与另一个表中的值进行比较。

### 相关子查询

- 子查询中生成的值可以针对匹配的列值，以逐行的方式与另一个表中的值进行比较。内部查询和外部查询中的表之间的连接是通过内部查询中的 WHERE 或 ON 子句构造的。

### 嵌套子查询

- 子查询可以引用其他子查询。所有形式的子查询都可用于嵌套。

### 存在性测试

- EXISTS 运算符测试子查询的结果是否存在。如果子查询返回一个或多个值，则存在性测试的结果为 TRUE，并执行外部查询。
- 如果子查询未返回数据，则 NOT EXISTS 运算符的结果为 TRUE。

### 量化测试

- ALL 运算符可以与数学运算符结合使用，将某个值与子查询返回的多个值进行测试。该运算符可与 NOT 一起使用，以表示相反的条件。
- ANY 运算符与数学运算符结合使用时，如果外部表中的值至少满足子查询返回的其中一个值的条件，则结果为 TRUE。该运算符可与 NOT 一起使用，以表示相反的条件。

### SAS/ACCESS 和 SQL 直通功能用户

- 存储在 RDBMS 中的表可以与存储在另一个 RDBMS 中的表或在 SAS 会话中创建的表进行连接。可以设置诸如 DBMASTER 或 ROLE 这类 SAS 9 版新增的选项来提高性能。这些选项在第 8 章“第 9 版中的 PROC SQL 增强功能”中介绍，面向数据库用户的补充信息见附录 C“面向数据库用户的信息”。
- 在不支持 ON 子句的系统中，内连接和外连接的条件在 WHERE 子句中指定。
- 如果 SQL 优化器确定性能会得到改善，连接处理可以传递给 DBMS。有关 SQL 优化器的信息包含在第 6 章“创建和管理表与视图”中。
- OUTER UNION 集合运算符不是 ANSI SQL-92 标准。更多信息请参阅附录 C“面向数据库用户的信息”。

## 第 6 章：创建和管理表与视图

### CREATE 语句

- CREATE 语句用于生成表、视图和索引。
- 表有几种形式的 CREATE 语句可用。可以通过定义结构来创建一个空表，或者使用现有表作为模板。不过，通常表是从一个或多个现有表中选定的列创建的，并用这些表中的数据填充。
- 用于视图的 CREATE 语句可以包含 USING 子句，将 LIBNAME 语句嵌入视图中。每次访问该视图时，都会自动分配 libref。
- 可以使用内联语法或外联语法为表定义主键和外键等约束。只有使用外联语法形式时，才能将名称与约束关联起来。
- 表中每一列的标签和格式可以在创建表时指定。

### 索引

- 对表中的一个或多个列建立索引可以显著提高查询性能。不过，每当建立索引所依据的列中的现有值被修改或添加新值时，索引都会自动更新。
- 为主键、外键和唯一约束会自动创建索引。




- 简单索引基于表中的单个列构建，并且**必须命名**得与该列一致。
- 复合索引基于表中的多个列构建，并且可以带有任何 SAS 允许的名称。

## SQL 优化器

- SQL 优化器将自动评估处理 SQL 查询的最具成本效益的方法。
- 当在 PROC SQL 调用语句中添加 _METHOD 时，SQL 优化器的执行计划会写入 SAS 日志。
- 当在 PROC SQL 调用语句中添加 MSGLEVEL=I 时，SQL 优化器选择的索引会写入 SAS 日志。
- 可以使用 IDXWHERE 选项指示 SQL 优化器使用索引。IDXNAME 选项指示 SQL 优化器使用特定索引。这些选项不能用于覆盖有关索引使用的规则。
- 会评估多种连接方法，包括哈希连接、合并连接和索引连接。只有当连接列中的一个或两个存在索引时，才会考虑索引连接。哈希连接要求至少一个表足够小，可以完全加载到内存中。连接方法会在执行计划中指明。
- 在复合索引中，列的顺序很重要，因为只有当此类索引的第一列包含在 WHERE 或 HAVING 子句中时，SQL 优化器才能选择该索引。

## ALTER 语句

- 表创建后，可以使用 ALTER 语句向其中添加其他列或列修饰符。表中的列也可以删除。

## INSERT 语句

- INSERT 语句用于向现有表添加一行或多行新数据。数据可以从现有表中选择，也可以直接添加。

## UPDATE 语句

- UPDATE 语句用于修改表中某列的现有值。可以使用相同的值或表达式更新整列。或者，更新操作可以仅对选定的行完成。

## DELETE 语句

- DELETE 语句用于删除表中的一行或多行。

## DROP 语句

- DROP 语句用于删除表、索引或视图。它会消除 SAS 系统内对该对象的所有引用。

## SAS/ACCESS 和 SQL Pass-Through Facility 用户

- 这里介绍的语句可应用于关系数据库系统中存储的表和视图。然而，并非所有 SQL 产品都支持所示的语法，也不允许相同的选项。本章包含有关在 RDBMS 中使用这些语句的部分详细信息。附录 C“数据库用户信息”包含更多信息。
- CREATE view 语句的 USING 子句可以引用数据库位置。每次访问该视图时都会建立与数据库的连接。
- 执行表维护语句需要适当的数据库权限。

## 第 7 章：构建交互式应用程序

### 验证 SQL 语句

- VALIDATE 语句可用于检查 PROC SQL SELECT 语句的语法，而无需运行该语句。

### 使用宏变量

- 可以将从 SELECT 语句检索到的变量赋给 INTO 子句中列出的一个或多个宏变量。然后，这些宏变量可用作宏程序的输入参数。

### 自动宏变量

- PROC SQL 会填充若干自动宏变量，这些变量可用于生成有意义的错误消息，或作为控制循环的输入参数。

### 屏幕控制语言（SCL）

- 可以从 SQL 生成的交互式窗口将参数传递给宏程序或 PROC SQL 语句。
- FRAME 组件（例如 SCL 列表）可以从 PROC SQL 语句或数据字典表中获取其值。

### htmSQL

- 使用 htmsQL 可以将 PROC SQL 语句并入 HTML 网页。
- 每个 htmsQL 输入文件包含一个或多个节，其中的 SQL 语句包含在查询节和更新节中。SAS/SHARE 服务器处理 htmsQL 输入文件中包含的所有 SQL 语句。

### 字典表

- SAS 维护一组动态视图作为数据字典，这些视图包含有关 SAS 会话期间可用的所有表、视图和数据集的信息。
- 可以查询字典表，以基于用户输入的参数为程序获取表或列的名称和属性。

### SAS/ACCESS 和 SQL Pass-Through Facility 用户

- 使用 SAS/ACCESS 和 SQL Pass-Through Facility 时，会为其他自动宏变量赋值。附录 C“数据库用户信息”中讨论了这些变量。
- 字典表还提供有关 SAS 会话期间可用的数据库中存储的表和视图的信息。

## 第 8 章：版本 9 中的 PROC SQL 增强功能

### PROC SQL 选项

- 已引入 THREADS 选项，以便在 PROC SQL 中对排序操作进行并行处理。
- 可以使用 BUFNO 选项设置可用于处理 SAS 数据集或表的缓冲区数量。可以使用 BUFSIZE 选项设置永久缓冲区页面大小。

### 输出交付系统（ODS）

- ODS 已得到增强，可为 PROC SQL 和其他 SAS 过程提供更多自定义报表格式。
- DOCUMENT 目标语句提供了一种能力，可以在不重新运行 SAS 过程的情况下，有选择地控制输出哪些结果以及输出格式的性质。
- TEMPLATE 过程可用于创建样式模板，这些模板应用于由 SQL 过程或其他 SAS 过程生成的报表。

### SELECT 子句

- 可以将 TRANSCODE 选项作为列修饰符添加，以转换或重新映射字符。

### FROM 子句

- FROM 子句现在可以包含物理文件名，而不是使用 libref 和 tablename 的传统两级限定符。

### 函数

- 提供了一种名为 SUBSTRN 的新子字符串函数，它允许结果长度为零。SUBSTR 函数仍然可用。

### 创建和管理表与视图

- 格式名称的长度已增加：字符格式和数值格式分别增加到 32 个字符和 31 个字符。

### 宏变量

- 宏变量名称现在可以包含前导零。

### 字典表

- 已引入若干新的字典表，其中许多包含有关约束的信息。

### SAS/ACCESS 接口

- 已引入两个新选项，用于协助优化连接。MULTI_DATASRC_OPT 和 DBMASTER 选项都旨在优化无法传递到数据库进行处理的连接。在每种情况下，用户都可以向 SQL 优化器提供信息，以帮助确定最具成本效益的处理方法。
- DBSLICE 和 DBSLICEPARM 选项提供线程化读取功能。

## 参考文献

- 美国国家标准学会。瑞士日内瓦。www.ansi.org。
- ANSI INCITS 135-1992 (R1998) *信息系统——数据库语言——SQL*（包括 ANSI X3.168-1989）（原 ANSI X3.135-1992 (R1998)）。
- Codd, E. F. 1970。“大型共享数据库的关系数据模型。” *ACM 通讯* 13(6): 377-387。
- INCITS/ISO/IEC 9075-2-2003 *信息技术——数据库语言——SQL——第 2 部分：基础（SQL/Foundation）*。
- INCITS/ISO/IEC 9075-2-1999-技术勘误 1 *信息技术——数据库语言——SQL——第 2 部分：基础（SQL/Foundation）——技术勘误 1:2000（原 ANSI/ISO/IEC 9075-2-1999：技术勘误 1:2000）*。
- INCITS/ISO/IEC 9075-2-1999/Amd1-2001 *信息技术——数据库语言——SQL——第 2 部分：基础（SQL/Foundation）——修正案 1：联机分析处理（SQL/OLAP）（ANSI/ISO/IEC 9075-2-1999 的补充）（原 ANSI/ISO/IEC 9075-2:1999/Amd1:2001）*。
- SAS Institute Inc. 1989。*SAS SQL 过程指南：用法与参考，版本 6*。北卡罗来纳州卡里：SAS Institute Inc.。
- SAS Institute Inc. 1990。*SAS 语言参考：概念，版本 8*。北卡罗来纳州卡里：SAS Institute Inc.。
- SAS Institute Inc. 1990。*SAS 过程指南，版本 8，第 3 版*。北卡罗来纳州卡里：SAS Institute Inc.。
- SAS Institute Inc. 2000。*SAS 技术支持文档 TS-320：深入 PROC SQL 的查询优化器*。北卡罗来纳州卡里：SAS Institute Inc.。
- SAS Institute Inc. 2000。*SAS 技术支持文档 TS-554：SQL 连接——详述与概述*。北卡罗来纳州卡里：SAS Institute Inc.。
- SAS Institute Inc. 2000。*SAS SQL 过程用户指南，版本 8*。北卡罗来纳州卡里：SAS Institute Inc.。
- SAS Institute Inc. 1999。*SAS/STAT 用户指南，版本 8*。北卡罗来纳州卡里：SAS Institute Inc.。
- SAS Institute Inc. 2000。*SAS SQL 查询窗口用户指南，版本 8*。北卡罗来纳州卡里：SAS Institute Inc.。




# 索引

## A

- ADD 子句，ALTER 语句 332, 338–340
  - 别名
    - AS 关键字和 63, 65, 71, 153, 301
    - CALCULATED 关键字和 65, 117, 136–137, 270
    - 连接和 494
    - CREATE TABLE 语句和 63
    - 创建 26
    - 数据库 503
    - 等值连接和 186
    - 错误消息和 63, 65
    - 示例 221
    - FROM 子句和 170, 246
    - GROUP BY 子句和 63, 117, 291
    - HAVING 子句和 63, 117
    - 标签和 61–65, 135
    - LIBNAME 语句和 28
    - 命名约定 25, 63, 71
    - 查询和 163
    - 报表标题和 135
    - SELECT 子句和 63–66, 71, 97–98
    - 自连接和 202
    - 表 70–71, 222
    - WHERE 子句 63, 65–66, 144
- ALL 关键字
  - EXCEPT 运算符和 226–227
  - INTERSECT 运算符和 228–231
  - SET 运算符和 213
  - UNION 运算符和 217–218
- _ALL_ 关键字，LIBNAME 语句 28
- ALL 运算符 256, 260–261
- _ALL_ 选项，PUT 语句 393
- Alpha/OpenVMS 32
- ALTER= 数据集选项 40
- ALTER 语句 332–348
  - ADD 子句 332, 338–340
  - 约束和 14, 332, 448
  - 数据库安全性 6
  - DDL 和 3
  - DROP 子句 332, 345–348
    - 示例 376–378
    - 功能 5
    - htmlSQL 和 427
    - 操作列 290
  - MODIFY 子句 332, 340–344
  - 快速参考 537
  - 中的 SELECT 语句 4
  - 表和 272, 332–348
  - UNIQUE 约束和 305, 333
- ALTER TABLE 语句 277, 340, 374
- ALWAYS 选项，CONTROL 语句（SCL） 419
- 美国国家标准学会
  - 参见 ANSI
- 与号 (&) 394, 396, 416
- AND 逻辑运算符
  - ANSI 标准和 509
  - 复合索引 310
  - 等值连接 169, 174, 178
  - 连接条件 76, 78
  - 非等值连接 196
  - 处理顺序 80
  - SET 运算符和 217
- 尖括号 <> 47, 75
- ANSI（美国国家标准学会）
  - AND 逻辑运算符 509
  - AS 关键字 506
  - AVG 汇总函数 508
  - CONTAINS 运算符 94
  - COUNT 函数 134, 508
  - 数据库和 505–517
  - 历史 2
  - IS NULL 运算符 85
  - 函数命名标准 134
  - 保留字 25, 273, 275, 505–506
  - SET 运算符 212
  - SOUNDS-LIKE 运算符 95
  - 字符串比较运算符 93
  - 子查询和 232
- ANY 运算符 256–262
- APPEND 过程 273, 325
- 应用程序
  - 构建 448–452
  - 字典表和 435–448, 464–465
  - htmlSQL 和 419–434
  - 互联网应用程序 9
  - 宏变量和 386–411, 462–464
  - SCL 和 411–419
  - 验证语句 386
  - 基于 Web 的 9
- 参数
  - 单一函数 140–148
  - 汇总函数 154–156
- 算术函数 52, 132
- 数组函数 132, 134, 508
- AS 关键字
  - 别名和 63, 65, 71, 153, 301
  - ANSI 标准和 506
  - 标签和 63
  - 保留字和 26
- ASC 关键字 101
- 星号 (*)
  - CASE 关键字和 26
  - 注释和 27
  - 存在性测试 252
  - FEEDBACK 选项 35
  - 性能和 163
  - SELECT 子句和 52–54, 257, 340, 347
  - 选择行 310
- ATTRN 函数（SCL） 416, 418
- 审计跟踪，以及 USER 关键字 26
- 身份验证 501
- 自动宏变量 404–411, 538
  - 另请参阅 SQLOBS 自动宏变量
  - 另请参阅 SQLOOPS 自动宏变量
  - 另请参阅 SQLRC 自动宏变量
  - SQLOBS 396
  - _AUTOMATIC_ 选项，PUT 语句 393
- AVG 汇总函数
  - ANSI 标准和 508
  - 功能 156
  - GROUP BY 子句和 102
  - 命名标准 134
  - 空值和 147
  - 子查询和 235

## B

- BEST12. 格式 394
- BETWEEN 运算符 116, 315, 509
- BETWEEN-AND 运算符 83–85
- BIT 数据类型 506
- BIT_LENGTH 函数（ANSI） 508
- Bluesky Publishing 表 19, 469–479
- 布尔运算符 76–81, 116
- BTRIM 函数 133
- BUFFSIZE 选项 500
- BUFNO 系统选项 41, 454
- BUFSIZE 系统选项 40–41, 166, 274, 454
- BY 语句 56, 102, 172

## C

- CALCULATED 关键字
  - 别名和 65, 117, 136–137, 270
  - GROUP BY 子句 63
  - SELECT 子句和 73
  - 变量和 66
  - WHERE 子句和 116
- CALL SYMPUT 例程 386
- CA-OpenIngres 32
- 笛卡尔积
  - 定义 163, 165
  - 示例 175
  - 全外连接和 209
  - 功能 157
  - JOIN 关键字和 167
  - ON 子句和 168
  - 性能 166
  - 快速参考 532
  - 行和 142
  - 表合并和 7
  - WHERE 子句和 142, 168
- CASCADE 引用动作 278, 280, 283
- CASE 表达式
  - CASE 关键字和 26
  - 列和 67
  - ELSE 子句和 367
  - 示例 268, 376
  - 格式和 60–61
  - SELECT 子句和 66–69
  - UNION 运算符 214
  - UPDATE 语句 362–363, 366
- CASE 关键字 26, 505–506
- 大小写敏感性
  - DB2 接口 501
  - 标签和 62
  - LIKE 运算符和 87–88
  - 命名约定和 25
  - Sybase 接口 501
- catalogs 字典表 437, 482
- 世纪，默认值 13
- 字符比较运算符 75
- CHARACTER 数据类型 89, 272–273, 506
- 字符函数 52, 132
- 字符变量 116, 349
- CHARACTER_LENGTH 函数（ANSI） 508
- CHECK 约束 13, 19–20
  - CREATE TABLE 语句 277, 283–284
  - 数据完整性和 6
  - WHERE 子句和 280
- check_constraints 字典表 437, 465, 482
- 分类变量 102
- CLEAR 选项，LIBNAME 语句 28
- CLEAR 语句 496
- COALESCE 函数 132, 135, 148–150
- Codd, E. F. 2, 12
- COL 部分（SCL） 417
- 列
  - 更改 5, 344
  - CASE 表达式和 67
  - 约束和 6, 14–26, 266, 333, 335–338
  - 数据类型和 12, 278
  - 定义 47
  - 确定顺序 349
  - DROP= 数据集选项 38
  - 删除 345–348
  - 表达式和 162
  - 固定宽度 10
  - 格式化 441
  - 函数和 134
  - 识别重复项 56
  - 索引 302, 326
  - 连接和 162
  - KEEP= 数据集选项 39
  - 宏变量和 391
  - 使用 ALTER 语句操作 290
  - 数学计算 141
  - 合并 219
  - 中的缺失值 365
  - 修改值 273–277, 362–368
  - 命名约定 25, 273
  - 限定 242
  - 重命名 340
  - 保留字和 26
  - SELECT 子句和 52–63, 83, 97, 288
  - 视图 5, 271
- columns 字典表 437, 439–442, 483
- 逗号 (,) 53, 71
- 注释 27
  - 星号 (*) 和 27
  - 作为提示 500
  - 快速参考 527
  - 建议 215
- COMMIT 语句 3, 510, 515–516
- 比较运算符 74–76, 116, 191
  - 另请参阅具体运算符
- 复合索引 310
- 复合主键 15
- COMPRESS 函数 146
- COMPRESS 选项，DELETE 语句 370–371, 445–446
- CONNECT 语句
  - 连接选项 497–504
  - 数据库和 493–496
  - DBPROMPT 选项 497–498
  - DEFER 选项 497–498
  - DISCONNECT 语句和 495
  - 功能 8, 33
  - PROMPT 选项 502
  - READBUFF 选项 497–498
  - SYSBUFSZ 选项和 501
- CONNECT TO 语句 494
  - 连接选项 497–504
- 约束列使用字典表 437, 447–448, 465, 483
- 约束
  - 添加消息 356–357
  - ALTER 语句和 14, 332, 448
  - 列和 6, 14–26, 266, 333, 335–338
  - constraint_column_usage 字典表 447–448
  - CREATE 语句和 279, 374
  - CREATE TABLE 语句和 277–278, 283–284, 334
  - DESCRIBE 语句和 333, 335, 338
  - INSERT 语句和 359
  - MODIFY 子句，ALTER 语句 340
  - 快速参考 526
  - 引用动作和 280–286, 361
  - 表和 14–20, 266, 277–286, 374–375
  - 违规警告 20, 355–356
  - WHERE 子句和 19, 49
- constraint_table_usage 字典表 437, 465, 484
- CONTAINS 函数 8
- CONTAINS 运算符 93–94, 507
- CONTENTS 过程 328–330, 333
- CONTINUE 选项，SUBMIT 语句（SCL） 414
- CONTROL 语句（SCL） 419
- 转换 146–147
- CONVERT 函数（ANSI） 508
- CORR 关键字 213, 218–222
- 相关子查询 244–248
  - ANY 运算符和 257
  - EXISTS 运算符和 250
  - 快速参考 535
  - 返回值和 325
  - WHERE 子句和 256
- COUNT 函数
  - ANSI 标准和 134, 508
  - 功能 137
  - 传递 519
  - WHERE 子句和 156
- 计数函数 445
- CPU 时间信息 36, 41
- CREATE INDEX 语句 15, 373
- CREATE 语句
  - CASE 关键字和 26
  - 约束和 279, 374
  - 创建表 272
  - DDL 和 3
  - 示例 30, 503–504, 510–511
  - 功能 4–5
  - htmlSQL 和 427
  - 索引和 303–304, 326–327
  - 连接和 162
  - LIBNAME 语句和 332
  - 非等值连接 195
  - 快速参考 536
  - 中的 SELECT 语句 4
  - 表和 273, 288
  - 视图和 292–294
- CREATE TABLE AS SELECT 语句 162, 371, 446, 503
- CREATE TABLE AS 语句 210
- CREATE TABLE LIKE 语句 286
- CREATE TABLE 语句
  - ADD 子句，ALTER 语句和 338
  - 别名和 63
  - 列格式化 441
  - 约束和 277–278, 283–284, 334
  - 数据集选项 38
  - 数据类型 273
  - DBCREATE_TABLE_OPTS 选项和 499
  - 示例 274, 376, 515
  - 格式和标签 62, 512
  - INFORMAT= 选项 272
  - INTO 子句和 127
  - LABEL 选项 272
  - LENGTH= 选项 272
  - LIBNAME 语句和 33
  - MESSAGE= 选项 278–279, 283
  - MSGTYPE= 选项 278, 279, 281, 283
  - ORDER BY 子句和 97, 288
  - 中的括号 288
  - 查询和 287
  - SELECT 子句 345
  - SELECT DISTINCT 子句 57
  - SELECT 语句和 287–288, 292




## C

- CREATE VIEW 语句
  - 列修饰符和 270、276
  - 数据集选项 38、40
  - DBCONDITION 选项和 522
  - INTO 子句和 127
  - LIBNAME 语句和 126、292–293、297–299
  - ORDER BY 子句 293–294
  - SELECT 语句和 295
  - USING 子句和 293、297–299
- 交叉连接
  - *参见笛卡尔积*

## D

- 破折号 (-) 145
- 数据控制语言 (DCL) 3
- 数据定义语言 (DDL) 3
- 数据字典，以及数据库 502–503
- 数据完整性
  - CHECK 约束 6
  - 错误检查 208
  - 错误消息 336
  - FOREIGN KEY 约束 6、360
  - UNIQUE 约束 6、15
- 数据操作语言 (DML) 3
- 数据集选项
  - CREATE TABLE 语句 38
  - CREATE VIEW 语句 38、40
  - FROM 子句 38
  - SAS/ACCESS 40
  - SELECT 语句 38、40
  - SQL 直传设施 40
  - SQL 过程 38–40
  - 表 38
  - 视图 38、40
- 数据集
  - 访问 28–29
  - 添加行 10
  - 作为 ODS 目标 42
  - 创建 4–5
  - 从中生成报告 52
  - 连接操作 162
  - SCL 和 414
  - SQL 过程选项 38–40
    - 结构 12–13
    - 表和 162
- DATA 步
  - 添加行 273
  - CALL SYMPUT 例程 386
  - 创建表 350–352
  - 等值连接和 172、179–180
  - 固定列和 10
  - 函数和 134
  - 导入数据 359
  - 索引和 302
  - LENGTH 语句和 273
  - 合并过程 162
  - 模拟 4
  - _N_ 自动变量 410
  - 输出选项和 41
  - 快速参考 526
  - 重命名列 290
  - SET 选项 219
  - SQL 过程和 20–25、526
  - 表和 9、266、268
  - 与 SQL 过程对比 20–25
- 数据类型
  - *另见具体数据类型*
  - 更改 340
  - ANSI 标准 506
  - 列和 12、278
  - LIBNAME 语句和 33
  - SCL 支持 413
  - 表和 273–274
- 数据仓库 19
- 数据库
  - *另见关系型数据库*
  - 访问 31–34
  - 别名 503
  - ANSI 标准 505–517
  - APPEND 过程和 273
  - CONNECT 语句和 493–496
  - 连接选项 497–503
  - 数据字典 502–503
  - 括号 287
  - 权限 503–505
  - 快速参考 527
  - SAS/ACCESS 和 495–497
  - 安全性 6
  - 会话 8–9
  - SQL 直传设施 33、493–495、504
  - 子查询 232
  - 表 162
- DATASETS 过程
  - 更改列名 340
  - 约束 14、333
  - 功能 330
- DATE 数据类型
  - ANSI 标准 506
  - CREATE 语句 511
  - 示例 12
  - SAS/ACCESS 512
  - 表 272–274
- DATE 格式 274、511
- 日期函数 132
- DATE 输入格式 274
- DATE9. 格式 513
- 日期
  - 作为数值数据类型 274
  - 世纪默认值 13
  - INSERT 语句 349
  - 查询 12
- DATETIME 数据类型 510–512、514
- DATETIME20. 格式 510
- DATETIME22.3 格式 510、514
- DB2
  - ANSI 标准 508
  - 连接选项 497
  - 数据库接口 501
  - On 子句支持 164
  - 传递函数 519
  - SAS/ACCESS 支持 32
  - 线程读取 467
- DBCOMMIT 选项，LIBNAME 语句 497–499、515
- DBCONDITION 选项 522–523
- DB_CREATE_TABLE_OPTS 选项，LIBNAME 语句 497、499
- DBINDEX 选项 521–523
- DBKEY 数据集选项 521–523
- DBMASTER 选项，SELECT 语句 6、464–467
  - dbms_mempype 列 438
- DBPROMPT 选项
  - CONNECT 语句 497–498
  - LIBNAME 语句 497–498
- DBPROMPT=YES 选项
  - LIBNAME 语句 498
- DBSLICE 选项，SELECT 语句 467
- DBSLICEPARM 选项，SELECT 语句 467
- DCL (数据控制语言) 3
- DDL (数据定义语言) 3
- 调试，以及 PUT 语句 388
- DECIMAL 数据类型 272–273、506
- DECODE 函数 132
- DEFER 选项
  - CONNECT 语句 497–498
  - LIBNAME 语句 497–498
- DEFER=YES 选项，LIBNAME 语句 496、498
- DELETE 语句 368–371
  - COMPRESS 选项 370–371、445–446
  - 数据库安全性 6
  - DBCOMMIT 选项 498–499
  - DML 和 3
  - htmlSQL 和 427
  - 快速参考 538
  - REUSE 选项 370–371、445–446
  - SOL OBS 自动宏变量 404、407
  - 视图 270
  - WHERE 子句 368、521
- 分隔符 9–10、145
- DESC 关键字 101
- DESCRIBE 命令
  - 列字典表 439
  - 索引字典表 446
  - 成员字典表 438
  - 表字典表 442
- DESCRIBE 语句 30–31
  - 约束 333、335、338
  - 确定列顺序 349
  - 删除的视图 372
  - 示例 279、284、290、294–295
  - 索引 303、326、331
  - 快速参考 527
  - 表结构 338
- DESCRIBE TABLE 语句 435
- DESCRIBE VIEW 语句 517
- 字典字典表 437、465、484
- 字典表
  - 访问 393
  - 应用程序 435–448、464–465
  - 描述 481–492
  - 增强功能 464–465
  - 索引 333
  - 查询 327–328
  - 快速参考 539–540
  - SELECT 语句 327、435、458
- DIF 函数 132、134、508
- DIM 数组函数 134
- 指令，htmlSQL 420
- DIRECT_SQL 选项，LIBNAME 语句 507、509、520–521
- DIRECT_SQL=NOMULTOUTJOINS 选项，LIBNAME 语句 508
- DISCONNECT 语句 8、33、495–496、504
- DISTINCT 关键字
  - 等值连接 182
  - SELECT 子句 54–63、124、139–140、150、177、390–391
  - SELECT 语句 56–63、216
  - 自连接 202
  - UNION 运算符 217–218
  - UNIQUE 约束 279
- DISTINCT 运算符 518
- DML (数据操作语言) 3
- 文档，作为 ODS 目标 42
- 美元符号 ($) 502
- 点表示法 414、417、449
- DOUBLE PRECISION 数据类型 272、506
- DQUOTE=ANSI 选项 (SQL) 35
  - 列名 499
  - 功能 26、506
- DQUOTE=SAS 选项 (SQL) 35
- DROP 子句，ALTER 语句 332、345–348
- DROP= 数据集选项 38、56、286
- DROP INDEX 语句 326、373
- DROP 语句 371–375
  - DDL 和 3
  - htmlSQL 和 427
  - 索引 323
  - 目的 345
  - 快速参考 538
- DROP TABLE 语句 374、378
- 删除列 345–348

## E

- {eachrow} 指令 (htmlSQL) 420
- EACHROW 部分 (htmlSQL) 421、423–425
- ELSE 子句 66、367
- EMPTY 选项 (htmlSQL) 428
- END 关键字 67
- 引擎字典表 437、465
- EQ (EQUAL) 比较运算符
  - 定义 74
  - 量化测试 256–257
  - 子查询 235、239–240
- EQT 比较运算符 521
- 等号 (=) 59、61–62、75
- 等值连接 (简单连接) 168–191、202–203、532
- 错误检查 208
- {error} 指令 (htmlSQL) 420
- 错误消息
  - 别名 63、65
  - 删除的视图 372
  - 示例 347
  - 子查询 233、241
  - 索引 313
  - 完整性约束 336
  - 宏变量 399、402
  - SELECT 语句 297
  - 语法 48
  - 查看详细 505
- ERROR 选项，CONTROL 语句 (SCL) 419
- ERROR 部分 (htmlSQL) 425–428
- ERRORSTOP 选项 (SQL) 36n
- ESCAPE 字符 91–92、509
- ESCAPE 子句 87、91
- EVAL 函数 403、410
- EXCEPT ALL 关键字 227
- EXCEPT 关键字 26、506
- EXCEPT 运算符 210、222–227、534
- EXEC 选项 (SQL) 35
- EXECUTE 语句
  - COMMIT 语句 510、515
  - GRANT 语句 495、503
  - 括号 505
  - ROLLBACK 语句 510、515
  - SQL 直传设施 509
- EXIST 函数 (SQL) 414
- 存在测试 249–257、535
- EXISTS 运算符 249–256、509
- 指数运算符 507
- 表达式
  - 别名 63–66
  - CALCULATED 关键字 270
  - 列 162
  - 定义 47
  - 等值连接 172
  - 函数 135、137、142–143、155–156
  - GROUP BY 子句 104
  - INTO 子句 127
  - 标签 61
  - 逻辑运算符 76
  - SELECT 子句 54、128、290
  - SET 运算符 210
- extfiles 字典表 437、484–485
- EXTRACT 函数 (ANSI) 508

## F

- FEEDBACK 选项 (SQL) 35
- 字段 12
- 财务函数 132
- 固定宽度列 10
- FLOAT 数据类型 273、506
- FLOOR 函数 83
- FLOW= 选项 (SQL) 35、36n
- FOLD 函数 133
- FOREIGN KEY 约束 13、15–19
  - 子表 336
  - CREATE TABLE 语句 277、283
  - 数据完整性 6、360
  - DROP 子句，ALTER 语句 332
  - 删除表 374–375
  - 示例 376、378
  - 索引 325
  - 插入行 348
  - PRIMARY KEY 约束 16–17、336–337
  - 目的 338
  - 引用操作 280、361
  - 违规示例 355
- FORMAT 关键字 57、59
- FORMAT= 选项
  - CREATE TABLE 语句 272
  - 标题 62
- FORMAT 过程
  - 应用格式 4、377
  - CASE 表达式 67
  - 格式 60、105
- 格式
  - *另见具体格式*
  - 应用 4
  - CASE 表达式 60–61
  - 列修饰符 274–277
  - 列 62
  - 日期 12
  - FORMAT 过程 60、105
  - 格式字典表 437、465、485
- 格式化选项
  - 列修饰符 58–63、273
  - 增强功能 462
  - htmlSQL 423
  - 标签 270
  - SQL 过程 9
  - 表连接 194
- FRAME 对象 9、411–417、448–449
- FREQ 函数 134、508
- FREQ 过程 193–194
- FROM 子句，DELETE 语句 368
- FROM 子句，SELECT 语句 52–54、69–72
  - 别名 170、246




- 复杂查询和 95–96
- 交叉联接 165
- 数据集选项和 38
- 日期和 513
- DBKEY 数据集选项 522
- 增强功能 461
- 等值联接 169–170, 177, 182, 185–186, 188, 190
- 示例 48, 466
- 内联视图 299
- 内部联接 165, 167
- IN= 选项和 35
- JOIN 关键字和 123, 167, 182–183
- 联接和 162–163
- 非等值联接 191–192, 195
- 外部联接 204, 207
- 快速参考 529, 540
- 要求 46
- 保留字 26
- 限制 167–168
- 自联接 198–199, 201, 203
- 子查询和 232–233, 241–242, 244–246
- 表限定符和 222
- WHERE 子句和 72, 117

- FROM 关键字 26, 373, 506

- FROM-ON 子句，SELECT 语句
  - 等值联接和 182, 187
  - 示例 261
  - 联接和 117, 164

- FULL 关键字 26, 506

- 完全外部联接 209–210, 533

- 函数 131–135
  - *另请参阅单个函数*
  - *另请参阅汇总函数*
  - ANSI 标准和 134, 507–509
  - 算术 52, 132
  - 数组 132, 134, 508
  - 字符函数 52, 132
  - 列和 134
  - 计数函数 445
  - 增强功能 462
  - 数学 132
  - 命名标准 134
  - 嵌套 144–148, 156
  - 传递 519
  - 快速参考 531, 540
  - 样本统计函数 132
  - 统计 52

- 模糊逻辑 7–8

## G

- GE 比较运算符 74–75, 260
- 全局宏变量 393
- _GLOBAL_ 选项，PUT 语句 393, 464
- GLOBAL 语句 394
- 选项字典表 437, 465, 485–486
- GRANT 命令 303
- GRANT 语句 3, 495, 503

- GROUP BY 子句，SELECT 语句 102–115
  - 别名 63, 117, 291
  - AVG 汇总函数和 102
  - CALCULATED 关键字 63
  - 复杂查询和 266
  - 等值联接 177
  - 存在性测试 254
  - 格式和 60
  - 函数和 137–138, 140
  - HAVING 子句和 117, 120–121
  - 联接和 163
  - ON 子句和 124
  - 快速参考 529
  - RANGE 函数和 144
  - 重新合并和 123, 139
  - SELECT 子句和 288, 293
  - 自联接 201
  - 排序顺序和 113, 366
  - SQL 直通功能 51, 102, 494–495
  - 子查询和 244, 256
  - 汇总函数 150
  - WHERE 子句和 115

- GROUP 关键字 26, 506
- GT 比较运算符 74, 83–84, 260

## H

- 哈希算法 173
- 哈希联接 181, 316, 319–320

- HAVING 子句，SELECT 语句 115–123, 128
  - 别名 63, 117
  - ANSI 标准和 507
  - 已删除列和 347
  - 等值联接 177
  - 转义子句和 91
  - 存在性测试 249, 254
  - GROUP BY 子句和 102–103, 112
  - 联接和 163
  - 限制行 287
  - 宏变量 127
  - ON 子句和 123–125
  - 括号 295
  - 量化测试 256
  - 快速参考 530
  - 自联接 201
  - 子查询和 232–233, 238–239, 243–244, 248, 256
  - 汇总函数 152–153

- HAVING 关键字 26, 506
- HBOUND 数组函数 134
- 标题 61–62, 135
- 提示 500
- .hsql 扩展名 420

- HTML 42–43, 455, 458
  - *另请参阅* htmSQL
  - htmSQL 419–428
    - 应用程序和 419–434
    - 指令 420
    - 灵活引用和 461
    - 输入文件 9
    - 快速参考 539
    - 变量引用 428–434

- 连字符 (-) 145, 389

## I

- IBM 2
- IDXNAME= 选项 (SQL) 312–316, 319
- IDXWHERE= 选项 (SQL) 312, 316, 319
- IF 语句 19, 172, 463
- 导入数据 359

- IN 比较运算符
  - ANSI 标准和 509
  - 功能 78
  - 量化测试 256, 261
  - 子查询和 239–240, 243, 262
  - WHERE 子句 81–82, 116, 208, 315

- [include] 指令 (htmSQL) 420
- 索引查找联接 316

- 索引
  - 添加行和 357
  - 自动创建 279
  - 自动更新 344
  - 列 302, 326
  - CREATE 语句和 303–304, 326–327
  - 创建 302–307
  - 数据库安全性 6
  - DELETE 语句和 368
  - 已删除行和 368
  - DESCRIBE 语句和 303, 326, 331
  - 字典表和 333
  - DROP 语句和 323
  - 已删除列和 345–346
  - 消除 371–375
  - 索引字典表 446–447
  - LIKE 运算符和 88
  - 维护 325–331
  - 快速参考 536–537
  - SQL 优化器 73, 307–325
  - 更新 352

- 索引字典表 437, 446–447, 486
- INFORMAT= 选项，CREATE TABLE 语句 272
- 输入格式 12, 274–278
  - *另请参阅特定输入格式*
- Informix 32, 497, 519
- INIT 部分 (SQL) 413–414, 416
- 内联视图 232
- INNER JOIN 关键字 167, 182, 185

- 内部联接 164–204
  - 示例 262
  - 联接条件 163
  - 传递 519
  - 快速参考 532

- INNER 关键字 26, 506

- 内部查询
  - *请参阅子查询*
  - 内部 SELECT 语句
    - 比较运算符和 93
    - 函数和 132
    - 重新合并和 158
    - SOUNDS-LIKE 运算符和 95
    - SQL 直通功能 50–51
    - WHERE 子句和 96

- IN= 选项 (SQL) 35–36

- INPUT 函数
  - 列 291
  - 说明 147
  - 内部联接和 165
  - 嵌套 146
  - 非等值联接 194
  - 外部联接 204
  - 用法 132

- INPUT 语句 9, 340, 351
- INSERT INTO SELECT 语句 357
- INSERT INTO 语句 357

- INSERT 语句 348–362
  - 列修饰符和 277
  - 约束和 359
  - 数据库安全性 6
  - 日期和 515
  - DBCOMMIT 选项和 498–499
  - DML 和 3
  - 示例 229, 285, 512–513, 515–516
  - EXECUTE 语句和 495
  - 功能 10
  - htmSQL 和 419, 426–427
  - 索引和 325
  - 联接和 162
  - 缺失值 349
  - 非等值联接 195
  - 快速参考 537
  - SASDATFMT 数据集选项和 513
  - SPOBS 自动宏变量 404, 407
  - 子查询和 232
  - 表和 272–273
  - USER 关键字 5
  - VALUES 子句 349, 354
  - VALUES 关键字 10, 349
  - 视图和 270

- INT 函数 146
- INTEGER 数据类型 272–273, 506
- Internet 应用程序 9
- INTERSECT 关键字 26, 506

- INTERSECT 运算符 228–231
  - ALL 关键字和 228–231
  - 快速参考 534
  - SET 运算符和 210, 212
  - 子查询和 261–262

- INTERVAL 数据类型 506

- INTO 子句，SELECT 语句 127
  - CREATE TABLE 语句和 127
  - CREATE VIEW 语句和 127
  - 等值联接 177
  - 宏变量和 9, 386–404, 462
  - NOTRIM 选项 390
  - 处理和 518
  - 快速参考 530
  - 子查询和 232–233

- INTO 关键字 287

- IS MISSING 运算符
  - HAVING 子句 116
  - 查询和 507
  - WHERE 子句 85–86, 116

- IS NOT MISSING 运算符 86, 507
- IS NOT NULL 运算符 86, 507

- IS NULL 运算符
  - ANSI 标准和 85
  - HAVING 子句 116
  - 查询和 507
  - WHERE 子句 85–86, 116

## J

- JavaScript 语言 419

- JOIN 关键字
  - ANSI 标准 506
  - 笛卡尔积和 167
  - 交叉联接和 167
  - 等值联接和 187
  - FROM 子句和 123, 167, 182–183
  - INNER JOIN 关键字和 185
  - ON 子句和 245
  - 外部联接 204
  - 保留字和 26

- 联接运算符 162–163
  - 定义 52
  - 内部联接 164–204
  - 外部联接 204–210
  - 快速参考 532
  - 子查询和 262

- 联接
  - *另请参阅表联接*
  - *另请参阅特定联接*
  - 笛卡尔 142, 157
  - 列和 162
  - 复杂查询和 266
  - CREATE 语句和 162
  - 传递 519–520

## K

- KEEP= 数据集选项 38–39, 56
- 关键字 25–26, 47, 215
  - *另请参阅特定关键字*
- KURTOSIS 函数 132

## L

- {label} 指令 (htmSQL) 420
- LABEL 关键字 61–62, 214

- LABEL 选项
  - CONTROL 语句 (SCL) 419
  - CREATE TABLE 语句 272

- 标签
  - 别名和 61–65, 135
  - AS 关键字和 63
  - 列修饰符和 58–64, 273–278
  - 列字典表 441
  - 格式化 270
  - 引号 153

- LAG 函数 132, 134, 508
- LBOUND 数组函数 134
- LE 比较运算符 74–75, 260
- 前导空格 391, 394, 402–404
- LEFT 函数 146, 403–404, 508
- 左联接 205–208
- LEFT 关键字 26, 205, 506
- 左外部联接 205–208, 533
- LENGTH 函数 146–147, 508
- LENGTH= 选项，CREATE TABLE 语句 272
- LENGTH 语句 273
- LET 宏语句 394

- LIBNAME 语句 28–30
  - 别名和 28
  - _ALL_ 关键字 28
  - CLEAR 选项 28
  - 连接选项 497–503
  - CONTAINS 运算符和 94
  - CREATE 语句和 332
  - CREATE TABLE 语句和 33
  - CREATE VIEW 语句 126, 292–293, 297–299
  - DBCOMMIT 选项 497–499, 515
  - DB=CREATE_TABLE_OPTS 选项 497, 499
  - DBPROMPT 选项 497–498
  - DEFER 选项 496, 497–498
  - 字典表和 435, 437
  - DIRECT_SQL 选项 507, 509, 520–521
  - 已删除视图和 372
  - 等值联接 189–190
  - 函数和 132
  - MULTI_DATASRC_OPT 选项 465, 521–522
  - 优化性能和 521–522
  - PRESERVE_COL_NAMES 选项 497, 499
  - PRESERVE_NAMES 选项 497, 499
  - PRESERVE_TAB_NAMES 选项 497, 499
  - 处理和 518
  - 快速参考 527
  - READBUFF 选项 497–498
  - SAS/ACCESS 和 7, 9, 31–33, 298–299, 495–497, 506
  - SAS/AF 和 413, 452
  - SCHEMA 选项 32–33, 497, 499, 504
  - SET 运算符和 212
  - SOUNDS-LIKE 运算符和 95
  - 字符串比较运算符 93
  - USING 子句和 126, 370
  - 视图和 332





- libnames 字典表 437, 465, 486–487
- (library) 指令 (htmSQL) 420
- librefs
  - LIBNAME 语句和 28, 190, 496, 518
  - 传递连接和 520
  - 用途 9
  - 视图和 126
- LIKE 运算符
  - ANSI 标准和 509
  - ESCAPE 字符和 91, 509
  - 字符串比较 92
  - WHERE 子句 86–90, 315
  - 通配符和 8
- 局部宏变量 393
  - _LOCAL_ 选项、PUT 语句 393, 464
- LOCAL 语句 394
- 逻辑运算符 74–82
- LOOPS 选项 (SQL)
  - 说明 35
  - 内连接 168
  - 宏变量和 408, 410
  - PROMPT 选项和 36
- LOWER 函数 (ANSI) 508
- LT 比较运算符 74, 83–84, 260

## M

- 宏变量
  - 应用和 386–411, 462–464
  - 自动 404–411, 538
  - 列和 391
  - 字典表和 441
  - 增强功能 462–464
  - INTO 子句和 9, 127, 386–404
  - NOPRINT 选项和 35
  - 快速参考 538, 540
  - SCL 和 412, 418
  - tables 字典表和 445
- macros 字典表 437, 487
- MAIN 部分 (SCL) 413–414, 419
- 数学函数 132
- 数学运算符 7–8, 191
- MAX 比较运算符 75
- MAX 函数
  - ANSI 标准和 508
  - 等值连接和 170
  - 功能 134
  - GROUP BY 子句和 102
  - HAVING 子句和 116
  - 空值和 147
  - 传递 519
  - 子查询和 235
  - 用法 132
- MEAN 函数
  - ANSI 标准和 508
  - 示例 155
  - 功能 134, 156
  - 命名标准 134
  - 传递 519
- MEANS 过程 102
- members 字典表 437–439, 487–489
- MERGE 语句
  - BY 语句和 172
  - 等值连接 178, 181
  - 连接和 162
  - 合并列 219
- MESSAGE= 选项
  - CREATE TABLE 语句 278–279, 283
  - FOREIGN KEY 约束 356
- 消息，添加到约束 356–357
- _METHOD 选项 (SQL) 181, 308–309, 409
- Microsoft SQL Server
  - 参见 SQL Server
- Microsoft Word 44
- MIN 比较运算符 75
- MIN 函数
  - ANSI 标准和 508
  - 示例 151–153
  - 功能 134
  - GROUP BY 子句和 102
  - 用法 132
- MISSING 语句 349
- 缺失值
  - COALESCE 函数 148
  - 列和 365
  - DATA 步和 351
  - INSERT 语句 349–350
  - IS NULL 运算符和 85
  - NOT 逻辑运算符 86
  - 排序顺序 102
  - UPDATE 语句 339, 348
  - WHERE 子句 507
- MODIFY 子句，ALTER 语句 332, 340–344
- MSGLEVEL= 选项 (SQL) 307, 315, 346
- MSGTYPE= 选项，CREATE TABLE 语句 278, 283
- MSGTYPE=NEWLINE 选项，CREATE TABLE 语句 279
- MSGTYPE=USER 选项
  - CREATE TABLE 语句 279, 281
  - 错误消息和 356
- MULTI_DATASRC_OPT 选项，LIBNAME 语句 465, 521–522
- 多线程排序 454

## N

- _N，自动变量 410
- N 函数 134, 508
- 命名约定
  - 别名和 25, 63, 71
  - ANSI 505–506
  - 列名 273
  - 函数 134
  - 快速参考 526
  - SQL 过程 25–26
  - VALIDVARIABLE 选项 517
- NE ALL 运算符 261
- NE ANY 运算符 258–259
- NE 比较运算符
  - ANSI 标准和 507
  - 定义 74
  - 量化测试 258–259, 261
  - WHERE 子句和 75
- 嵌套
  - CASE 表达式 66
  - 函数 144–148, 156
  - 子查询 232, 248–249, 535
- NEW 函数 (SQL) 414
- NMISS 函数 156
- NOALWAYS 选项，CONTROL 语句 (SCL) 419
- NODUP 选项，SORT 过程 54–56
- NODUPKEY 选项，SORT 过程 55–56
- NODUPRECS 选项，SORT 过程 56
- NOERROR 选项，CONTROL 语句 (SCL) 419
- NOERRORSTOP 选项 (SQL) 35
- NOEXEC 选项 (SQL) 35
- NOFLAW 选项 (SQL) 35
- NOLABEL 选项，CONTROL 语句 (SCL) 419
- 非等值连接 191–197, 202–203, 533
- NONUMBER 选项 (SQL) 36
- NOOBS= 数据集选项 40
- NOPRINT 选项
  - 说明 35
  - 查询和 394
  - SELECT 语句 4, 23, 396, 406
  - 语句和 41, 389
- NOPROMPT 选项 (SQL) 36
- [norows] 指令 (htmSQL) 420
- NOROWS 部分 (htmSQL) 421, 425
- NOSORTMSG 选项 (SQL) 36
- NOSTIMER 选项 (SQL) 36
- NOT EXISTS 运算符 249, 252–253
- NOT IN 运算符 261
- NOT IS MISSING 运算符 86
- NOT IS NULL 运算符 86
- NOT 关键字 251, 260
- NOT LIKE 运算符 88, 315
- NOT 逻辑运算符
  - BETWEEN-AND 运算符和 84
  - 与运算符组合 76, 78, 82
  - 缺失值和 86
- NOT NULL 约束 13, 20
  - CREATE TABLE 语句 277, 283–284
  - 功能 6
  - 索引和 305
  - 插入行和 348
  - 视图和 285
- NOT 运算符 509
- NOTHREADS 选项 (SQL) 36
- NOTRIM 选项
- INTO 子句 390
  - 宏变量和 394
  - SELECT 子句 391
- NULL 运算符 509
- 空值
  - COALESCE 函数 148
  - 列和 14, 19
  - 约束和 266
  - 存在性测试和 249
  - 函数和 147
  - INSERT 语句 349
  - 处理和 519
  - 排序顺序 102
  - WHERE 子句和 507
- NUMBER 选项 (SQL) 36
- NUMBER 语句 37
- NUMBER 系统选项 36n
- 编号列表，宏变量的 389-390
- NUMERIC 数据类型
  - ALTER 语句和 341
  - ANSI 标准 506
  - 数据类型和 273
  - Oracle 支持 515
- NVL 函数 132

## O

- OBS= 数据集选项 38
- OBS=10 选项 80, 84
- OBS=MAX 选项 80
- OCTET_LENGTH 函数 (ANSI) 508
- ODBC
  - 数据库接口 501-502
  - 传递连接 519
  - SAS/ACCESS 支持 32
  - 线程读取和 467
- ODS（输出交付系统）
  - 数据集作为目标 42
  - 文档作为目标 42
  - 增强功能 455-460
  - 格式化输出 42
  - 快速参考 540
  - 指定 4
- ODS DOCUMENT 语句 455-457
- ODS HTML CLOSE 语句 43
- ODS HTML 语句 43
- OLE DB
  - 连接选项 497
  - 数据库接口 501-502
  - SAS/ACCESS 支持 32
- ON 子句，SELECT 语句 123-125
  - 笛卡尔积和 168
  - 复杂查询和 95
  - 交叉连接和 167
  - 等值连接 168, 182-187
  - 内连接 164, 167-168
  - JOIN 关键字和 245
  - 连接和 52, 162-164
  - 链接表 69
  - 非等值连接 195-197
  - 外连接 204
  - 快速参考 530
  - 自连接 203
  - 汇总函数和 154
- ON DELETE 操作 280
- ON 关键字 26, 373, 506
- ON UPDATE 操作 280
- “打开方式”选项（结果窗口）457
- OPEN 语句 (SQL) 414
- OpenVMS 32
- 运算符 507-509
  - *另请参阅特定运算符*
- options 字典表 437, 489
- OPTIONS 过程 37
- OPTIONS 语句
  - 数据字典和 502
  - MSGLEVEL=1 选项 346
  - OBS=10 选项 80
  - OBS=MAX 选项 80
  - 排序顺序和 101
  - 系统选项和 37, 41
- OPTIONS=NUMBER 选项 37
- OR 逻辑运算符
  - AND 运算符和 80
  - ANSI 标准和 509
  - 等值连接 174, 177–178
  - 连接条件 76–78
  - 非等值连接 196
  - SET 运算符和 217
  - WHERE 子句和 79
- Oracle
  - ANSI 标准和 508
  - 数据库接口 499–500
  - DBSLICE 选项和 467
  - 等值连接 188–190
  - ON 子句支持 164
  - 传递函数 519
  - 传递连接 520
  - ROLLBACK/COMMIT 语句 515–516
  - SAS/ACCESS 支持 32, 465, 496
  - SQL 和 2
  - SQL Pass-Through Facility 和 494
- ORDER BY 子句，SELECT 语句 97–102
  - 别名和 63
  - ANSI 标准和 510
  - 排序序列 36
  - CREATE TABLE 语句和 288
  - CREATE VIEW 语句 293–294
  - 数据字典和 502
  - 等值连接 171, 177
  - 示例 48, 124–125, 494
  - 格式和 60
  - 函数和 136
  - GROUP BY 子句和 103, 113
  - 连接和 163
  - 标签和 62
  - 查询和 288, 357
  - 快速参考 529
  - SET 运算符和 211
  - 排序顺序和 167, 366
  - SQL Pass-Through Facility 51, 495
  - 子查询和 232–233
  - 汇总函数 153–154
- ORDER 关键字 26, 506
- OS/2 32
- OS/390 497
- 外连接 204–210
  - 连接条件 163
  - 传递 519–520
  - 快速参考 533
  - 表和 7
- OUTER 关键字 26, 506
- 外层 SELECT 语句 50–51, 96
- OUTER UNION 运算符 218–222
  - ANSI 标准和 212, 510
  - 重复值 213–214
  - SQL 过程 210
- OUTOBS= 选项 (SQL) 35–37, 436, 458
- OUTOBS=MAX 选项 (SQL) 37
- 输出交付系统
  - 参见 ODS

## P

- 父/子关系 17
- 括号 ()
  - 创建视图和 295
  - 数据库和 287
  - 等值连接和 178
  - EXECUTE 语句和 505
  - 逻辑运算符和 76, 82
  - SELECT 语句 288
  - VALUES 子句和 349
- 密码 499, 501
- PATH 环境变量 334
- 模式匹配
  - CONTAINS 运算符 93–94
  - 模糊逻辑和 8
  - LIKE 运算符和 86–90
- PDF（便携式文档格式）44, 455–456
- 百分号 (%) 91, 94
- 性能
  - 笛卡尔积 166
  - 约束和 13
  - DISTINCT 关键字和 139
  - 索引和 88, 302, 314, 319, 325
  - 连接和 163, 520
  - 优化 6–7, 518–523
  - 传递连接和 519
  - 量化测试和 259
- 权限 272, 332
- 加号 (+) 500


- POSITION 函数（ANSI）508
- PRESERVE_COL_NAMES 选项，LIBNAME 语句 497、499
- PRESERVE_COMMENTS 选项 499-500
- PRESERVE_NAMES 选项，LIBNAME 语句 497、499
- PRESERVE_TAB_NAMES 选项，LIBNAME 语句 497、499
- PRIMARY KEY 约束 13-15
    - 检查值 359
    - CREATE TABLE 语句 277、283
    - 数据完整性与 6
    - 删除列与 335
    - DROP 子句，ALTER 语句 332
    - 示例 30-31、376
    - FOREIGN KEY 约束与 16-17、336-337
    - 索引与 305、325
    - 插入行与 348
    - 命名 279
    - 父表与 336
    - UNIQUE 约束与 19
    - 视图与 285
    - 违规示例 355
- PRINT 选项（SQL）35
- PRINT 过程 23、42、62
- PRINTER 目标 44
- 权限 33、503-505
- 概率函数 132
- PROC DATASETS 语句 330
- PROC FORMAT 语句 107
- PROC SORT 语句 54
- PROC SQL 语句
    - LOOPS 选项 408
    - OUTOBS 选项 436
    - 处理与 518
    - 要求 47
    - SASTRACE 选项 133
    - SASTRACELOC 选项 133
- PROMPT 选项（SQL）36-37、502
- PUT 函数 132-133、147
    - 列与 291
    - 内连接与 165
    - 宏变量与 464
    - 非等值连接 194
    - 外连接 204
    - 填充值 146
- PUT 语句 390-391
    - _ALL_ 选项 393
    - _AUTOMATIC_ 选项 393
    - 数据类型与 340
    - 调试与 388
    - _LOCAL_ 选项 393、464
    - 宏变量 396-399、402、463
    - 选项 393
    - 用途 388
    - TRIM 选项 388
    - _USER_ 选项 393
- PW= 数据集选项 40

## Q

- QUALIFIER 选项 501-502
- 量化测试 256-261、535
- 分位数函数 132
- 查询
    - 另请参见 SELECT 语句
    - 另请参见子查询
    - 别名与 163
    - 检查重复项 56
    - CONNECT 语句与 494
    - CREATE TABLE 语句与 287
    - 日期 12
    - 定义 232
    - 已删除行 445
    - 数据字典表与 435
    - DISTINCT 关键字与 139
    - 等值连接与 174
    - 示例 324
    - 存在性测试 254
    - 模糊逻辑 7-8
    - htmlSQL 与 419
    - 索引与 321
    - 关键字 26
    - 宏变量与 389
    - 嵌套函数与 144-145
    - NOPRINT 选项与 394
    - 空值 147
    - 优化 6
    - ORDER BY 子句与 288、357
    - 传递提示 500
    - 量化测试 257
    - 自连接与 202
    - 排序顺序 98
    - SQL 优化器与 307
    - SQL/OLAP 自动宏变量 404
    - SQL/OLAP 自动宏变量 409
    - 汇总函数与 238
    - 表与 266
    - 视图与 296、301
- WHERE 子句 95-96、122、164
- {query} 指令（htmlSQL）420-421
- QUERY 部分（htmlSQL）420-423、429
- 问号 (?) 93
- QUIT 语句 23、406、414-415、515
- 引号 (")
    - DB2 接口 501
    - INSERT 语句 349-351
    - LABEL 关键字与 62
    - 标签与 153
    - LIKE 运算符与 87-88
    - Oracle 接口 499
    - 替换变量与 416
    - Sybase 接口 501
    - 变量与 35
- R
- 随机数函数 132
- RANGE 函数 143-144、156
- Rdb 接口 32
- READ= 数据集选项 40
- READBUFF 选项
    - CONNECT 语句 497-498
    - LIBNAME 语句 497-498
- READONLY 选项（htmlSQL）427
- REAL 数据类型 272-273、506
- 参照动作 278、280-286、361
- referential_constraints 数据字典表 437、465、489
- 自反连接 197-204、533
- 关系数据库
    - 定义 12
    - LIBNAME 语句与 31
    - 命名约定与 25
    - ON 子句支持 164
    - 外连接 204
    - SQL Pass-Through Facility 与 5、133
    - 表与 266
- 重新合并
    - 定义 106
    - GROUP BY 子句与 139
    - 快速参考 531
    - 汇总函数 156-159、507
    - 汇总统计 121-123
- RENAME= 数据集选项
    - DATA 步与 340
    - 关键字与 26
    - SELECT 语句与 290
    - SQL 过程与 38
    - 用法 506
- 重放选项（结果窗口）457
- REPORT 过程 4
- 报表
    - 生成 4
    - 从数据集生成 52
    - 标题与 135
    - SELECT 语句要求 52
    - TITLE 语句 61
- 保留字
    - ANSI 25、273、275、505-506
    - AS 关键字与 26
    - DQUOTE=ANSI 选项 35
    - 标签与 275
    - 建议 273
    - SQL 过程与 25-26
- RESET NUMBER 语句 37
- RESET 语句 36、37
- RESTRICT 参照动作 278、280、283
- 结果窗口（ODS）456
- REUSE 选项，DELETE 语句 370-371、445-446
- REVOKE 语句 3
- 右连接 205-208
- RIGHT 关键字 26、205、506

## S

- 样本统计函数 132
- SAS/ACCESS
    - *另请参见 LIBNAME 语句*
    - ALTER 语句 332
    - APPEND 过程 273
    - 自动宏变量 404
    - CASE 表达式 69
    - 列修饰符与 276
    - 压缩表 370
    - 约束与 14、279
    - CONTAINS 运算符 94
    - 数据字典与 502
    - 数据集选项 40
    - 数据类型定义 274
    - 日期与 512
    - DELETE 语句 368
    - 数据字典表与 436
    - 删除列 345
    - 增强功能 465-466
    - 等值连接 169、189
    - 转义字符 92
    - 函数 132-133、145
    - GROUP BY 子句与 102
    - HAVING 子句与 117
    - 索引与 303
    - INSERT 语句 362
    - IS MISSING 运算符 86
    - IS NULL 运算符 86
    - 连接 162-163
    - 标签 63
    - 外连接 204
    - 括号与 287
    - 快速参考 527、530-532、535-536、538-539、541
    - RANGE 函数 143
    - 移除与 158
    - 保留字 25、273
    - ROLLBACK/COMMIT 语句 515-516
    - 自连接 199
    - SET 运算符与 212
    - SOUNDS-LIKE 运算符 95
    - SQL 优化器与 307
    - SQL 过程与 12、518
    - 字符串比较运算符 93
    - 子查询与 232
    - SYBBUFSZ 选项与 501
    - 表与 266、272
    - UPDATE 语句 363
- SAS/AF 9、411-412、452
- SAS 组件语言
    - *另请参见 SCL*
- SAS/FSP 411
- SAS/SHARE 420-421、425、428、434
- SASDATEFMT 数据集选项 511、513、515
- SASHELP 435、437、464
- SASTRACE= 系统选项 133、518
- SASTRACELOC 选项（PROC SQL）133、518
- SASUSER 库 437
- SCAN 函数
    - ANSI 标准与 508
    - 说明 133
    - 示例 142
    - 解析与 8
    - SUBSTR 函数与 145
    - WHERE 子句与 83
- SCHEMA 选项，LIBNAME 语句
    - 连接与 497、499、504
    - 用法 32-33
- SCL（SAS 组件语言）404、411-419
    - 应用程序与 411-419
    - 数据集与 414
    - 数据字典表与 435
    - 示例 448-452
    - 快速参考 539
- 屏幕控制语言
    - 参见 SCL
- 安全性
    - 程序访问 496-497
    - SQL 过程与 5-6
- SELECT 子句，SELECT 语句 52-56
    - 别名与 63-66、71、97-98
    - ANSI 标准与 507
    - AS 关键字 71
    - 星号与 52-54、257、340、347
    - CALCULATED 关键字 73
    - CASE 表达式与 66-69
    - 列修饰符 58-63、275、277、288
    - 列顺序与 39、357
    - 列与 52-63、83、97、288
    - CORR 关键字与 222
    - CREATE 语句与 292-294
    - CREATE TABLE 语句 345
    - 已删除的列与 347
    - DISTINCT 关键字 54-63、124、139-140、177、390-391
    - DISTINCT 运算符 518
    - DISTINCT 选项 56、390-391
    - 增强功能 461
    - 等值连接与 170
    - 示例 49、70
    - 存在性测试 252
    - 表达式与 54、128、290
    - FROM 子句与 299
    - 函数与 135
    - GROUP BY 子句与 102-110、117、293
    - INPUT 函数 291
    - INTERSECT 运算符与 228、230
    - JOIN 关键字 123
    - 连接操作 162
    - 宏变量与 390
    - 非等值连接 195
    - NOTRIM 选项 391
    - ORDER BY 子句与 97、99-100
    - OUTER UNION 运算符 220
    - 量化测试 257
    - 快速参考 528、540
    - 重新合并与 123
    - 要求 46
    - SCAN 函数与 145
    - 自连接 201
    - SET 运算符与 211-213
    - SORT 过程与 56-58
    - 子查询与 232、242、244-246
    - 汇总函数与 121、138
    - 语法 48
    - 表与 222、241、288
    - TRANSCODE 选项 461
    - UNION 运算符 214、216
    - 视图与 293
    - WHERE 子句与 72-73
- SELECT 表达式
    - EXCEPT 运算符与 222、224-227
    - INTERSECT 运算符与 228-229
    - OUTER UNION 运算符 218-220
    - SET 运算符与 210-213
    - UNION 运算符 216、218
- SELECT 语句 46-49、128-129
    - 另请参见 GROUP BY 子句
    - 另请参见 HAVING 子句
    - 另请参见 INTO 子句
    - 另请参见 ON 子句
    - 另请参见 ORDER BY 子句
    - 另请参见查询
    - 另请参见 SELECT 子句
    - 另请参见 USING 子句
    - 另请参见 WHERE 子句




- 星号和 35
- CASE 关键字和 26
- 列修饰符和 63、277
- 列字典表 440
- 确认条目和 353
- CREATE TABLE 语句和 287-288、292
- CREATE VIEW 语句和 295
- 数据字典和 502
- 数据集选项 38、40
- 数据类型转换 292
- 数据库安全性 6
- 日期和 515
- DBMASTER 选项 6、466-467
- DBSLICE 选项 467
- DBSLICEPARM 选项 467
- 已删除的行和 368-369
- 字典表和 327、435、458
- DISTINCT 关键字 56-63、216
- DML 和 3
- 增强功能 461
- 等值连接 169-170、177、179、184、188-190
- 错误消息和 297
- 示例 34、288、367
- EXCEPT 运算符和 223、225
- EXECUTE 语句和 495、503
- 存在性测试 250、253
- FROM 子句 38、52-54、69-71、165
- FROM-ON 子句 117、164、182、187、261
- 功能 4
- 函数和 133、135-137、146、509
- 生成视图 5
- htmlSQL 和 419、423
- 在 ALTER 语句中 4
- 在 CREATE 语句中 4
- 内联视图 299-301
- 内连接 164-165、167-168
- 连接 162-163、317
- librefs 和 496
- 宏变量和 391、397-402、441
- 成员字典表 438
- 嵌套函数 147
- 非等值连接 194-196
- NOPRINT 选项 4、23、396、406
- ODS 目标和 455-456
- OUTER UNION 运算符 218
- 输出选项 41
- 量化测试 257
- 快速参考 528
- 带引号字符串 89-90
- 移除和 158
- 重命名列 340
- RESET 语句和 37
- 行顺序和 167
- SCL 和 449
- 自连接 202
- SET 运算符和 210-212、217
- SQL 优化器 321
- SQL Pass-Through Facility 和 50-51、506
- SQLOBS 自动宏变量 404、406-407
- SQLRC 自动宏变量 408-409
- 子查询和 231-238、243、321
- 替换变量和 416-417
- 汇总函数 150、152、154
- 汇总信息和 266、268
- 表限定符和 222、241
- 表字典表 442
- UNION 运算符 214
- USER 关键字 26
- VALIDATE 选项 386
- 视图和 270-271
- 自连接 197-204、533
- 分号（;）27、46
- 会话
  - 列字典表 439
  - CONNECT TO 语句 494
  - 数据库和 8-9
  - 字典表和 435
  - 函数和 132
  - 全局宏变量和 393
  - SQLOBS 自动宏变量 407
  - 表字典表 442
  - USER 库 28
- SET NULL 引用动作 278、280、283
- SET 运算符 210–214
  - ALL 关键字 213
  - AND 逻辑运算符和 217
  - ANSI 标准和 212
  - EXCEPT 运算符 222–227
  - INTERSECT 运算符 228–231
  - OUTER UNION 运算符 218–222
  - 快速参考 533–534
  - UNION 运算符 214–218
- SET 选项（DATA 步）219
- 简单连接 167–191
- 单一函数 135–140
  - 参数 140–148
  - 功能 134
  - HAVING 子句和 116
  - 列出 132
  - 快速参考 531
  - RANGE 函数 144
  - 特殊函数 148–150
  - WHERE 子句 83
- SKEWNESS 函数 132
- SMALLINT 数据类型 506
- 雪花架构 19、172
- 排序顺序
  - 更改 97
  - 等值连接和 171
  - GROUP BY 子句和 113、366
  - 空值/缺失值和 102、507
  - OPTIONS 语句和 101
  - ORDER BY 子句和 167、366
  - 并行处理 454
  - 查询结果和 98
- SORT 过程 56–63、172、178
  - NODUP 选项 54–56
  - NODUPKEY 选项 55–56
  - NODUPRECS 选项 56
- SORT 语句 12、162
- 排序-合并连接 316
- SORTSEQ= 选项（SQL）
  - ANSI 标准和 510
  - 说明 36、97
  - 功能 101
- SOUNDEX 函数 8、132
- SOUNDS-LIKE 运算符 95、507
- 特殊函数 132、148–150
- (sql) 指令（htmSQL）420
- SQL 优化器
  - 交叉连接和 166
  - 等值连接 181
  - GROUP BY 子句和 113
  - 索引和 73、307–325
  - 连接处理和 163
  - 非等值连接 191
  - 量化测试 259
  - 快速参考 537
- SQL Pass-Through Facility 8
  - ALTER 语句 332
  - APPEND 过程 273
  - 自动宏变量 404
  - CASE 表达式 69
  - 列修饰符和 276
  - COMMIT 语句 515
  - 复杂查询 96
  - 压缩表 370
  - 约束和 14、279
  - CONTAINS 运算符 94
  - 数据字典和 502
  - 数据集选项 40
  - 数据类型定义 274
  - 数据库和 31–34、493–495、504
  - DELETE 语句 368
  - 字典表和 436
  - 删除列 345
  - 等值连接 169、188
  - 转义字符 92
  - EXECUTE 语句 509
  - 函数 132–133、145
  - GROUP BY 子句和 51、102
  - HAVING 子句和 117
  - 索引和 303
  - INSERT 语句 362
  - IS MISSING 运算符 86
  - IS NULL 运算符 86
  - 连接 162–163
  - 标签 63
  - 空值/缺失值 102
  - ON 子句支持 164
  - ORDER BY 子句 51
  - 外连接 204
  - 括号和 287
  - 权限和 503
  - 快速参考 527–528、530–532、535–536、538–539
  - RANGE 函数 143
  - RDBMS 和 5
  - 重新合并和 158
  - 保留字 25、273
  - ROLLBACK/COMMIT 语句 515–516
  - SELECT 语句 50–51、506
  - 自连接 199
  - SET 运算符和 212
  - 排序和 507
  - SOUNDS-LIKE 运算符 95
  - SQL 优化器和 307
  - SQL 过程和 3、12、518
  - 字符串比较运算符 93
  - 子查询和 232
  - 表和 266、272
  - UPDATE 语句 363
  - VALIDVARNAME 选项 517
  - WHERE 子句 51
- SQL 过程
  - 适应性 7–9
  - 注释 27
  - 约束 12–20
  - 数据集选项 38–40
  - DATA 步和 20–25、526
  - 命名约定 25–26
  - 优化性能 518–523
  - 选项 35–37
  - 输出选项 41–44
  - 快速参考 525–526、528、539–540
  - 学习原因 3–6
  - 系统选项 40–41
  - Version 9 增强功能 454–467
  - 何时不使用 9–10
- SQL 节（htmSQL）421、423–427
- SQL Server（Microsoft）
  - ANSI 标准和 508
  - 数据库接口 501–502
  - 等值连接 190
  - ON 子句支持 164
  - 传递连接 519
  - SAS/ACCESS 支持 32
- SQL 语句
  - 自动宏变量 404
  - 类别 3
  - 注释 27
  - 约束和 14
  - htmSQL 和 420
  - 在括号中 505
  - NOPRINT 选项和 41、389
  - 快速参考 538
  - 学习原因 3–6
  - SCL 和 414–416
  - 子查询和 231
  - 替换变量 416–418
  - 验证 386
  - 变量引用 428–434
- SQLOOPS 自动宏变量 404–407
  - 库成员和 449
  - 循环和 410
  - 观测值和 403
  - PUT 语句和 396
  - 行和 400、445
- SQLOOPS 宏变量和 408
- SYMGET 函数和 418
- SQLOOPS 自动宏变量 408–411
  - PUT 语句和 396
  - SCL 和 404
  - SQL 过程和 35
  - SYMGET 函数和 418
- SQLRC 自动宏变量 407–408
  - PUT 语句和 396
  - 返回码和 386
  - SCL 和 404
  - SYMGET 函数和 418
- SQLOBS 自动宏变量 396
- 星型架构 19、172
- 语句
  - 参见 SQL 语句
- 统计函数 52
- STATS 选项、TEMPLATE 过程 458
- STATUS 选项、SUBMIT 语句（SCL）414
- 步进循环连接 316
- TIMER 系统选项 36、41、462
- TIMERw. 输入格式 462
- 字符串比较运算符 92-93
- 字符串
  - 字符比较运算符 75
  - CONTAINS 运算符 93-94
  - 标签和 62、65
  - LIKE 运算符和 87
  - 引号和 35、88
  - 样式属性 43、459
  - 样式模板 459
  - 样式字典表 437、465、490
- SUBMIT 块（SCL）414-417、419、435
- SUBMIT 语句（SCL）414-415
- 子查询 231-232
  - 另见相关子查询
  - ANSI 标准和 232
  - AVG 汇总函数和 235
  - CASE 表达式和 67
  - 复杂查询和 266
  - 存在性测试 249-256
  - FROM 子句和 232-233
  - INTO 子句和 127
  - 嵌套 232、248-249、535
  - 非等值连接 195
  - 量化测试 256-261
  - 快速参考 534-535
  - 重新合并和 158
  - 返回多个值 239-243
  - 返回单个值 233-239
  - 自连接 199
  - SQL 优化器 321-325
  - 存储数据和 8
  - 表别名和 71
  - WHERE 子句和 57
- 替换变量 416-418
- SUBSTR 函数
  - ANSI 标准和 508
  - CASE 表达式和 214
  - 增强功能 462
  - 等值连接和 170
  - GROUP BY 子句和 137
  - 缺失值和 76
  - SCAN 函数和 145
  - 字符串比较 75、92
  - SUBSTRN 函数和 133
  - 通配符和 87、90
- SUBSTRING 函数（ANSI）508
- SUBSTRN 函数
  - ANSI 标准和 508
  - 说明 133
  - 增强功能 462
  - 缺失值和 76
  - 字符串比较 75、92
  - UNION 运算符 214
  - 通配符和 87、90
- {success} 指令（htmlSQL）420
- SUCCESS 节（htmSQL）425-426、428
- SUM 汇总函数 102、147、508
- 汇总函数
  - 参数 154-156
  - 功能 134
  - HAVING 子句和 116-117、238
  - 列出 132
  - 快速参考 531
  - RANGE 函数 144
  - 重新合并和 106、123、156-159、507
  - SELECT 子句和 121、138、238
- SUMMARY 过程 102、291
- 汇总统计 102-115、121-123
- Sybase
  - ANSI 标准和 508
  - 连接选项 497
  - 数据库接口 501
  - ON 子句支持 164
  - 传递连接 519
  - SAS/ACCESS 支持 32
  - SQL 和 2
  - 线程化读取 467
- SYBBUFSZ 选项 501
- 符号表 393
- SYMEXIST 宏函数 463
- SYMGET 函数 132、418



## 570 索引

- SYMGLOBL 宏函数 393
- SYMGLOBL 宏函数 463
- SYMLOCAL 宏函数 393, 463
- SYMPUT 函数 418
- 同步表 280
- SYSEVAL 函数 404
- SYSEVALF 函数 403–404
- 系统选项
  - *另请参阅特定系统选项*
  - 字典表和 437
  - OPTIONS 语句和 37, 41
  - SQL 过程 40–41

## T

- 表连接 162–163
  - COALESCE 函数 149
  - 约束和 13
  - 格式化和 194
  - FROM-ON 子句和 164
  - 内连接 164–204
  - ON 子句和 123
  - 外连接 7, 204–210
  - 查询和 57, 95, 409
  - SQL 优化器和 316–320
  - WHERE 子句和 164
- table_constraints 字典表 437, 465, 491
- TABLE_NAME 函数（ANSI） 508
- 表 266–271, 376–384
  - 访问 9
  - 添加行 10
  - 别名 70–71, 222
  - ALTER 语句和 272, 332–348
  - ANSI 标准和 510
  - 笛卡尔连接 142
  - 列顺序 39
  - 约束和 14–20, 277–286, 374–375
  - 创建 4–5, 12, 271–292, 350–352, 510–515
  - 数据集选项和 38
  - 数据库安全性 6
  - DELETE 语句 368–371
  - DROP 语句 371–375
  - 增强功能 462
  - FROM 子句和 52
  - INSERT 语句 348–362
  - 链接 69
  - 合并 7
  - 命名约定 25
  - 新表定义 272–286
  - 快速参考 525–526, 540
  - 关系数据库和 12
  - 保留字和 26
  - 回滚插入 355
  - SET 运算符 210–231
  - 结构 12–13
  - 子查询 231–261
  - 符号 393
  - UPDATE 语句 362–368
  - 视图和 271
- tables 字典表 437, 442–446, 490–491
- TABLE_SCHEMA 函数（ANSI） 508
- TABLELIST 过程 4, 102
- TEMPLATE 过程 458–460
  - 功能 4, 42
  - 省略样式 44
  - STATS 选项 458
- Teradata 32, 467, 497
- TERM 节（SCL） 414
- THREADS 选项（SQL） 36–37, 454
- THRU 关键字 390
- TIME 数据类型 274, 506
- 时间函数 132
- TIMESTAMP 数据类型 274, 506
- TITLE 语句 43, 59, 61
- titles 字典表 437, 491–492
- 尾随空格 89, 391, 394, 402
- TRANSCODE 选项，SELECT 子句 461
- TRANSLATE 函数（ANSI） 508
- TRANTAB 过程 97
- _TREE 选项（SQL） 308
- TRIM 函数 89, 508
- TRIM 选项，PUT 语句 388

## U

- UCASE 函数（DB2） 519
- 下划线（_） 63
  - 别名和 63
  - 作为通配符 88, 90–91, 94
  - 约束和 279
  - 命名约定和 25, 517
- UNDO POLICY 选项（SQL） 361, 516
- UNDO POLICY=NONE 选项（SQL） 36, 360
- UNDO POLICY=OPTIONAL 选项（SQL） 36
- UNDO POLICY=REQUIRED 选项（SQL） 36, 354–355, 360–361
- UNION ALL 关键字 218
- UNION 关键字 26, 506
- UNION 运算符 214–218
  - ALL 关键字 217–218
  - CASE 表达式和 214
  - DISTINCT 关键字 217–218
  - EXCEPT 运算符和 222
  - 处理和 518
  - 快速参考 534
  - SQL 过程和 210
- UNIQUE 约束 13, 19
  - ALTER 语句和 305, 333
  - CREATE TABLE 语句 277, 283
  - 数据完整性和 6, 15
  - DISTINCT 关键字和 279
  - 索引和 279, 305
- UNIVARIATE 过程 102
- UNIX 环境 32, 467
- UPCASE 函数 519
- (update) 指令（htmlSQL） 420, 425
- UPDATE 节（htmlSQL） 420, 425–428
- UPDATE 语句 362–368
  - 添加数据 348
  - CASCADE 引用操作 280
  - CASE 表达式 362–363, 366
  - 约束违规 356
  - 数据库安全性 6
  - DBCONMIT 选项和 498–499
  - DML 和 3
  - 示例 376
  - EXECUTE 语句和 495
  - 功能 5
  - htmlSQL 和 419, 427
  - 连接和 162
  - 缺失值和 339, 348
  - 快速参考 537
  - 其中的 SELECT 语句 4
  - SQLOBS 自动宏变量 404, 407
  - 子查询和 232
  - UNDO POLICY 选项和 361
  - USER 关键字 5
  - 视图和 270
  - WHERE 子句 5, 362–364
- UPPER 函数（ANSI） 508, 519
- URL 和 htmlSQL 420
- 用户 ID 5, 26, 32
- USER 关键字 5, 26, 506
- USER 库 28, 292
- _USER_OPTION，PUT 语句 393
- 用户名 499, 501
- USING 子句，SELECT 语句 125–126
  - CREATE VIEW 语句 293, 297–299
  - LIBNAME 语句和 370, 495
  - 处理和 518
  - 快速参考 530
  - 视图和 332

## V

- VALIDATE 语句 386, 408
- 验证语句 386
- VALIDVARNAME 选项 517
- VALIDVARNAME=ANY 选项 517
- VALIDVARNAME=UPCASE 选项 517
- VALUES 子句，INSERT 语句 349, 354
- VALUES 关键字，INSERT 语句 10, 349
- VARBIT 数据类型 506
- VARCHAR 数据类型 506
- VARCHAR2 数据类型 515
- 变量引用 428–434
- 变量
  - *另请参阅* 宏变量
  - 别名和 63
  - CALCULATED 关键字和 66
  - 字符变量 116, 349
  - 类变量 102
  - COALESCE 函数和 150
  - 字段和 12
  - 命名约定 273
  - 数值 116, 343
  - 性能和 163
  - 引号和 35
  - SCL 和 413
  - 子查询和 231
  - VALIDVARNAME 选项 517
  - WHERE 子句和 280
- VERIFY 函数 144
- 竖线（|） 47
- VIEW 关键字 294
- 视图 266–271, 376–384
  - ALTER 语句 332–348
  - 创建 4–5, 292–301, 510–515
  - 数据集选项和 38, 40
  - 数据库安全性 6
  - DELETE 语句 368–371
  - 字典表和 435, 437
  - DROP 语句 371–375
  - 内联 299–301
  - INSERT 语句 348–362
  - LIBNAME 语句和 9
  - 库引用和 126
  - 快速参考 540
  - 表和 162
  - tables 字典表 442
  - UPDATE 语句 362–368
- views 字典表 437, 492
- 违规警告，约束 20, 355–356
- VM 接口 32

### WHERE 子句，SELECT 语句（续）

- BETWEEN-AND 运算符 83–85
- CALCULATED 关键字 116
- 笛卡尔连接和 142
- CHECK 约束 280
- 列顺序和 373
- 比较运算符 74–76, 116
- 复杂查询 95–96
- 约束和 19, 49
- CONTAINS 运算符 93–94
- 相关子查询和 256
- COUNT 函数和 156
- 数据字典和 502
- DBCONDITION 选项和 522
- 已删除的列和 347
- 字典表和 435–436
- 提高性能 13, 187
- 等值连接 168–169, 176–178, 182–183, 188–189
- 转义字符 91–92
- 示例 52, 59, 70, 125, 251, 261, 467
- 存在性测试 249–251, 253–254
- FROM-ON 子句和 117
- 完全外连接和 210
- 函数和 135–138, 140
- GROUP BY 子句和 112
- HAVING 子句和 115–117, 119–120
- IDXNAME= 选项 312–316
- IDXWHERE=YES 选项 312
- IN 运算符 81–82, 116, 208
- 索引和 302
- indexes 字典表 446
- 内连接 164, 166
- IS MISSING 运算符 85–86
- IS NULL 运算符 85–86
- 连接和 162–164
- LIKE 运算符 86–90
- 限制行 166, 287, 363
- 链接表 69
- 逻辑运算符 76–81
- 宏变量 127
- 数学运算符和 7–8
- members 字典表和 439
- 非等值连接 191–194, 196–197
- 空值/缺失值和 507
- ON 子句和 123–124
- OR 运算符和 174
- 外连接 204, 208
- 其中的括号 295
- 传递连接和 519
- 处理和 518
- 量化测试 256–257
- 查询和 57, 95–96, 122
- 快速参考 529
- 限制性 156
- 自连接 199–200, 202
- SET 运算符 217
- 单一函数 83
- 其中的 SOUNDEX 函数 8
- SOUNDS-LIKE 运算符 95
- SQL 优化器 308–311
- SQL 直通功能 51, 494–495
- 字符串比较运算符 92–93
- 子查询和 232–235, 238–240, 243–245, 248, 256, 321–322
- 汇总函数 150–152
- UNION 运算符 216
- UPDATE 语句 5
- 变量和 280
- WHERE 子句，UPDATE 语句 5, 362–364
- WHERE 关键字 26, 506
- 通配符
  - LIKE 运算符和 8, 87, 509
  - 字符串比较 92
  - 下划线作为 88, 90–91, 94
- Windows 环境 32
- Word（Microsoft） 44
- WORK 库 28, 292, 437
- WRITE= 数据集选项 40

## 符号

- &（和号） 394, 396, 416
- <>（尖括号） 47, 75
- *（星号）
  - 参见星号
- ,（逗号） 53, 71
- -（短横线） 145
- (*) 指令（htmlSQL） 420
- $（美元符号） 502
- =（等号） 59, 61–62, 75
- -（连字符） 145, 389
- () 括号
  - 参见括号
- %（百分号） 91, 94
- +（加号） 500
- ?（问号） 93
- "（引号）
  - 参见引号
- ;（分号） 27, 46
- _（下划线）
  - 参见下划线
- |（竖线） 47

## X

- XML 42, 458

## Z

- z/OS 497





## SAS 出版社出版图书

- *使用 SAS® 的进阶对数线性模型* 作者：Daniel Zelterman
- *使用 SAS® 的临床试验分析：实用指南* 作者：Alex Dmitrienko、Geert Molenberghs、Walter Offen 和 Christy Chuang-Stein
- *注释：仅讲基础* 作者：Art Carpenter
- *SAS® 软件应用多元统计，第二版* 作者：Ravindra Khattree 和 Dayanand N. Naik
- *应用统计与 SAS® 编程语言，第四版* 作者：Ronald P. Cody 和 Jeffrey K. Smith
- *挑战系列——测试你的 SAS® 技能* 作者：Robert Virgile
- *Carpenter 的 SAS® 宏语言完整指南，第二版* 作者：Art Carpenter
- *统计卡通指南* 作者：Larry Gonick 和 Woolcott Smith
- *使用 SAS® 系统的分类数据分析，第二版* 作者：Maura E. Stokes、Charles S. Davis 和 Gary G. Koch
- *使用 SAS® 软件的 Cody 数据清洗技术* 作者：Ron Cody
- *临床研究中的常用统计方法及 SAS® 实例，第二版* 作者：Glenn A. Walker
- *SAS® 程序调试：工具与技术手册* 作者：Michele M. Burlew
- *效率：提升您的 SAS® 应用程序性能* 作者：Robert Virgile
- *SAS® 用户必读 PROC SQL 手册* 作者：Katherine Prairie
- *使用 SAS® 进行复杂遗传性状分析* 作者：Arnold M. Saxton
- *使用 SAS® 进行统计分析手册，第二版* 作者：B.S. Everitt 和 G. Der
- *医疗保健数据与 SAS®* 作者：Marge Cerbo、Craig Dickstein 和 Alan Wilson
- *SAS/GRAPH® 软件实用指南* 作者：Thomas Miron
- *即时 ODS：输出交付系统样式模板* 作者：Bernadette Johnson
- *知晓……来自世界各地的 SAS® 技巧与技术* 作者：Phil Mason
- *使用 SAS® 软件通过元分析综述整合结果* 作者：Morgan C. Wang 和 Brad J. Bushman
- *在计算机实验室中学习 SAS®，第二版* 作者：Rebecca J. Elliott
- *小 SAS® 书：入门* 作者：Lora D. Delwiche 和 Susan J. Slaughter
- *小 SAS® 书：入门，第二版* 作者：Lora D. Delwiche 和 Susan J. Slaughter（更新至包含 Version 7 功能）
- *小 SAS® 书：入门，第三版* 作者：Lora D. Delwiche 和 Susan J. Slaughter（更新至包含 SAS 9.1 功能）
- *使用 SAS® 系统的 Logistic 回归：理论与应用* 作者：Paul D. Allison
- *纵向数据与 SAS®：程序员指南* 作者：Ron Cody
- *使用 SAS® 轻松制作地图* 作者：Mike Zdeb
- *离散数据模型* 作者：Daniel Zelterman
- *使用 SAS® 文本和工作簿套件的多次比较与多重检验*（该套件中的书籍也单独出售） 作者：Peter H. Westfall、Randall D. Tobias、Dror Rom、Russell D. Wolfinger 和 Yosef Hochberg
- *多变量图显示：通过宏简化* 作者：Perry Watts
- *使用 SAS® 软件的多元数据降维与判别* 作者：Ravindra Khattree 和 Dayanand N. Naik
- *输出交付系统：基础* 作者：Lauren E. Haworth
- *无痛 Windows：SAS® 用户手册，第三版* 作者：Jodie Gilmore（更新至包含 Version 8 和 SAS 9.1 功能）
- *PROC FORMAT 的威力* 作者：Jonas V. Bilenas
- *PROC TABULATE 实例讲解* 作者：Lauren E. Haworth
- *专业 SAS® 编程快捷键* 作者：Rick Aster
- *SAS/GRAPH® 软件快速结果* 作者：Arthur L. Carpenter 和 Charles E. Shipp
- *输出交付系统快速结果* 作者：Sunil Gupta
- *使用 SAS® 进行数据分析快速入门* 作者：Frank C. DiIorio 和 Kenneth A. Hardy
- *使用 SAS® 读取外部数据文件：实例手册* 作者：Michele M. Burlew
- *回归与 ANOVA：使用 SAS® 软件的整合方法* 作者：Keith E. Muller 和 Bethel A. Fetterman
- *SAS® 应用程序编程：温和入门* 作者：Frank C. DiIorio
- *SAS® 时间序列预测，第二版* 作者：John C. Brocklebank 和 David A. Dickey
- *SAS® 线性模型，第四版* 作者：Ramon C. Littell、Walter W. Stroup 和 Rudolf J. Freund
- *SAS® 蒙特卡洛研究：定量研究人员指南* 作者：Xitao Fan、Ákos Felsővályi、Stephen A. Sivo 和 Sean C. Keenan
- *SAS® 函数实例讲解* 作者：Ron Cody
- *SAS® 报告撰写指南，第二版* 作者：Michele M. Burlew
- *SAS® 宏编程轻松入门* 作者：Michele M. Burlew
- *SAS® 编程实例讲解* 作者：Ron Cody 和 Ray Pass
- *面向研究人员和社会科学家的 SAS® 编程，第二版* 作者：Paul E. Spector
- *SAS® 医学研究生存分析技术，第二版* 作者：Alan B. Cantor
- *SAS® 系统初等统计分析，第二版* 作者：Sandra D. Schlotzhauer 和 Ramon C. Littell
- *SAS® 系统混合模型* 作者：Ramon C. Littell、George A. Milliken、Walter W. Stroup 和 Russell D. Wolfinger
- *SAS® 系统回归分析，第二版* 作者：Rudolf J. Freund 和 Ramon C. Littell
- *SAS® 系统统计图形，第一版* 作者：Michael Friendly
- *SAS® 工作簿与解答集*（该套件中的书籍也单独出售） 作者：Ron Cody
- *选择社会科学数据的统计技术：SAS® 用户指南* 作者：Frank M. Andrews、Laura Klem、Patrick M. O'Malley、Willard L. Rodgers、Kathleen B. Welch 和 Terrence N. Davidson
- *使用 SAS® 系统进行统计质量控制* 作者：Dennis W. King
- *使用 SAS® 系统进行因素分析和结构方程建模的分步方法* 作者：Larry Hatcher
- *使用 SAS® 系统进行单变量和多元统计的分步方法，第二版* 作者：Norm O'Rourke、Larry Hatcher 和 Edward J. Stepanski
- *分步基础统计使用 SAS®：学生指南与练习*（该套件中的书籍也单独出售） 作者：Larry Hatcher
- *使用 SAS® 系统的生存分析：实用指南* 作者：Paul D. Allison
- *在 OS/390 和 z/OS 环境中调优 SAS® 应用程序，第二版* 作者：Michael A. Raithel
- *单变量和多元广义线性模型：使用 SAS® 软件的理论与应用* 作者：Neil H. Timm 和 Tammy A. Mieczkowski
- *使用 SAS® 进行金融研究* 作者：Ekkehart Boehmer、John Paul Broussard 和 Juha-Pekka Kallunki
- *使用 SAS® 窗口环境：快速教程* 作者：Larry Hatcher
- *可视化分类数据* 作者：Michael Friendly
- *使用 SAS® 的网页开发实例讲解* 作者：Frederick Pratter
- *使用 SAS® 系统开展调查研究指南* 作者：Archer Gravely

## JMP® 图书

- *JMP® 基础单变量和多元统计：分步指南* 作者：Ann Lehman、Norm O'Rourke、Larry Hatcher 和 Edward J. Stepanski
- *JMP® 统计入门，第三版* 作者：John Sall、Ann Lehman 和 Lee Creighton
- *使用 JMP® 进行回归分析* 作者：Rudolf J. Freund、Ramon C. Littell 和 Lee Creighton

![](img/7f8c1489153dfbbd285318e55a852e80_591_0.png)

## Katherine Prahne

Katherine Prahne 是 Stone Country Solutions Ltd. 的合伙人及高级系统项目经理，为北美各地的广大客户提供咨询。她拥有在主要数据库系统及其相关 SQL 语言方面工作的丰富经验，自 1983 年以来在应用开发、复杂科学模型和数据挖掘项目等多样化领域使用 SAS。她在南阿尔伯塔理工学院（SAIT）成功设计了数据库管理快轨项目，并教授和撰写了该项目中的许多课程，同时也是一位多产的作家，撰写了众多手册和在线帮助文档。Katherine 拥有化学与生物资源工程硕士学位，并是 Oracle 认证专业 DBA。

## 探索 PROC SQL 的强大功能

通过《SAS® 用户必读 PROC SQL 手册》探索强大 SQL 过程的世界。这本综合参考书采用易于使用的逻辑格式编写，专注于 SQL 过程的功能以及使用 PROC SQL 完成常见任务，使读者能够快速提高和增强其 SQL 技能。

特色包括：

- 超过 300 个 PROC SQL 代码示例，以及展示语句如何处理过程的查询和图表。
- 突出“必知”概念的提示和技术。
- 专门为 SQL 传递设施（Pass-Through Facility）和 SAS/ACCESS 用户设计的附录。

这本实用指南面向所有希望学习如何将 SQL 过程集成到其 BASE SAS 和/或 SAS/ACCESS 程序中的各级 SAS 用户，以及希望将其现有技能适应 SAS 的 SQL 程序员。

![](img/7f8c1489153dfbbd285318e55a852e80_591_1.png)

> 《SAS 用户必读 PROC SQL 手册》组织良好、深思熟虑，并且是一本非常实用的参考指南。它是……任何从关系表中提取数据的 SAS 用户必备之物。
>
> — Kevin L. Smith，SAS 亚太地区运营副总裁

> 这是一本多么有价值的书！它是一本针对从未使用过 SQL 的 SAS 用户的教程。它是程序员将现有 SQL 代码转换为 SAS PROC SQL 的分步指南。它也是任何经验丰富的 SAS 用户都会发现极有价值的资源。即使那些使用 PROC SQL 多年的人，只需花费少量时间阅读这本手册，也可以提高其代码效率和 sophistication。
>
> — Michael S. S... 业务 ... SAS ...

![](img/7f8c1489153dfbbd285318e55a852e80_591_2.png)

SAS 出版社

support.sas.com/pubs  support.sas.com/companions

ISBN 1-59047-571-2

![](img/7f8c1489153dfbbd285318e55a852e80_591_3.png)

9 781590 475713

