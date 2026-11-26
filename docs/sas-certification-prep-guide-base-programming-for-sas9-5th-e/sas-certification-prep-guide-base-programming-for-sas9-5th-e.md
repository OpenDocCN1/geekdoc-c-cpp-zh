# SAS 认证预备指南：SAS 9 的 Base 编程 [第5版]








## 如何准备 SAS Base Programming for SAS®9 考试

### 要求和详细信息

### 要求

要完成本书中的示例，您必须有权访问 SAS 窗口环境、SAS Enterprise Guide 或 SAS Studio。

### 考试目标和本书更新

当前考试目标和本书任何更新列表可于 www.sas.com/certify 查看。考试目标可能会更改。

### 参加模拟考试

可通过 SAS 和 Pearson VUE 购买模拟考试。有关模拟考试的更多信息，请参见 www.sas.com/base_programmer_cert。

### 注册考试

要注册 SAS Base Programming for SAS®9 考试，请参见 SAS 全球认证网站 www.sas.com/certify。

## 学习 SAS 编程的其他资源

| 来自 SAS 软件 | |
|---|---|
| 帮助 | • SAS®9：选择 Help → SAS 帮助和文档。<br>• SAS Enterprise Guide：选择 Help → SAS Enterprise Guide 帮助。<br>• SAS Studio：选择帮助图标。 |
| 文档 | • SAS®9：选择 Help → SAS 帮助和文档。<br>• SAS Enterprise Guide：在网上访问在线文档。<br>• SAS Studio：选择帮助图标 2，然后单击“帮助”。 |





| 网络资源 | |
| --- | --- |
| Base SAS 术语表 | support.sas.com/baseglossary |
| 图书商店 | www.sas.com/books |
| 认证 | www.sas.com/certify |
| 社区 | communities.sas.com |
| 知识库 | support.sas.com/notes |
| 学习中心 | www.sas.com 并单击 Learn。然后选择开始使用 SAS。 |
| SAS 文档 | support.sas.com/documentation documentation.sas.com |
| SAS 全球学术计划 | www.sas.com 并单击 Learn。然后选择面向学生和教育工作者。 |
| SAS OnDemand | support.sas.com/ondemand/ |
| 语法快速参考指南 | support.sas.com/content/dam/SAS/support/en/books/data-base-syntax-ref.pdf |
| 培训 | www.sas.com/training |
| 技术支持 | support.sas.com。然后选择技术支持。 |

## 语法约定

在本书中，SAS 语法如下示例所示：

```
DATA output-SAS-data-set
   (DROP=variable(s) | KEEP=variable(s));
SET SAS-data-set <options>;
BY variable(s);
RUN;
```

本示例中使用的约定如下：

- DATA、DROP=、KEEP=、SET、BY 和 RUN 为大写粗体，因为必须按所示拼写。
- output-SAS-data-set、variable(s)、SAS-data-set 和 options 为斜体，因为每个都表示您提供的值。
- <options> 用尖括号括起来，因为它是可选语法。
- DROP= 和 KEEP= 由垂直线 (|) 分隔，以指示它们互斥。

本书中所示示例语法仅包含备考认证考试所需了解的内容。有关完整语法，请参阅相应的 SAS 参考指南。

## SAS 认证准备指南的无障碍功能

### 概述

SAS 认证准备指南：适用于 SAS®9 的基础编程是一份考试准备文档，使用以下环境和产品：

- SAS 窗口环境
- SAS Enterprise Guide
- SAS Studio 或 SAS 大学版

### 无障碍文档帮助

无障碍文档链接

| 产品或环境 | 查找无障碍文档的位置 |
| --- | --- |
| Base SAS (Microsoft Windows, UNIX, 和 z/OS) | support.sas.com/baseaccess |
| SAS Enterprise Guide | support.sas.com/documentation/onlinedoc/guide/index.html |
| SAS Studio | support.sas.com/studioaccess |

### 文档格式

如果您需要以其他数字格式获取本文档，请联系 accessibility@sas.com。

# 第 1 章 设置练习数据

- 访问您的练习数据 1
- 要求 1
- 练习数据 ZIP 文件 1
- 说明 1

### 访问您的练习数据

### 要求

要完成本书中的示例，您必须能够访问 SAS Studio、SAS Enterprise Guide 或 SAS 窗口环境。

### 练习数据 ZIP 文件

ZIP 文件包括本书示例中使用的 SAS 数据集、Microsoft Excel 工作簿 (.xlsx)、CSV 文件 (.csv) 和 TXT 文件 (.txt)。要访问这些文件并创建练习数据，请按照以下说明操作。

### 说明

- 1. 导航至 support.sas.com/content/dam/SAS/support/en/books/data/base-guide-practice-data.zip，下载并保存练习数据 ZIP 文件。
- 2. 解压缩该文件并将其保存到 SAS 可访问的位置。
- 3. 在您选择的 SAS 环境中打开 credata.sas 程序。
  - SAS Studio：在导航窗格中，展开“文件和文件夹”，然后导航至 practice-data 文件夹中的 Cert 文件夹。
  - SAS Enterprise Guide：在服务器列表中，展开“服务器 ➤ 本地 ➤ 文件”，然后导航至 practice-data 文件夹中的 Cert 文件夹。
  - SAS 窗口环境：单击“文件 ➤ 打开程序”，然后导航至 practice-data 文件夹中的 Cert 文件夹。
- 4. 在 Path 宏变量中，将 /folders/myfolders 替换为 Cert 文件夹的路径并运行程序。

```
%let path=/folders/myfolders/cert;
```

重要：您为 Path 宏变量指定的位置与下载的 SAS 程序的位置应相同。否则，credata.sas 程序无法创建练习数据。

您的练习数据现已创建，可供您使用。

提示：结束 SAS 会话时，credata.sas 程序中的 Path 宏变量将被重置。为避免每次都要重新打开 credata.sas，请从 Cert 文件夹运行 libname.sas 程序以恢复库。

# 第 2 章

### 基本概念

- **入门** 4
- **SAS 语言基础** 4
- SAS 语句 4
- 全局语句 4
- DATA 步 4
- PROC 步 5
- SAS 程序结构 5
- 处理 SAS 程序 6
- 日志消息 7
- 处理结果 7
- **SAS 库** 9
- 定义 9
- 预定义的 SAS 库 10
- 定义库 10
- SAS 文件的存储方式 10
- 临时或永久存储文件 11
- **引用 SAS 文件** 11
- 引用永久 SAS 数据集 11
- 引用临时 SAS 文件 12
- SAS 名称规则 12
- VALIDVARNAME=系统选项 13
- VALIDMEMNAME=系统选项 15
- 何时使用 VALIDMEMNAME=系统选项 16
- **SAS 数据集** 16
- 数据集概述 16
- 描述部分 16
- SAS 变量属性 17
- 数据部分 19
- SAS 索引 20
- 扩展属性 20
- **章节测验** 21

### 入门

在 SAS Base Programming for SAS®9 考试中，您不会被测试在各种环境中运行 SAS 软件的详细信息。但是，在使用练习数据时，您可能会发现此类信息很有用。

您可以在 http://video.sas.com/ 上查看 SAS 窗口环境、SAS Enterprise Guide 和 SAS Studio 中窗口和菜单的简要概述。从“类别”中选择“操作方法教程 => 编程”。选择适用于您的 SAS 环境的视频。SAS 网站上还有其他教程可用。

### SAS 语言基础

### SAS 语句

SAS 语句是 SAS 语言元素的一种，用于在 SAS 程序中执行特定操作或向 SAS 程序提供信息。SAS 语句是自由格式的。这意味着它们可以在一行的任何位置开始和结束，一条语句可以跨多行，并且多条语句可以位于同一行。空格或特殊字符分隔 SAS 语句中的单词。

您可以使用大写或小写指定 SAS 语句。在大多数情况下，引号内的文本区分大小写。

编写 SAS 程序的两条重要规则如下：

- SAS 语句以分号结尾。
- 语句通常以 SAS 关键字开头。

SAS 语句有两种类型：

- 用于 DATA 步和 PROC 步的语句
- 作用域为全局且可在 SAS 程序中任何位置使用的语句

### 全局语句

全局语句可在 SAS 程序中的任何位置使用，并保持有效，直到被更改或取消，或 SAS 会话结束。一些常见的全局语句包括：TITLE、LIBNAME、OPTIONS 和 FOOTNOTE。

### DATA 步

DATA 步创建或修改数据。DATA 步的输入可以是多种类型，例如原始数据或 SAS 数据集。DATA 步的输出可以是多种类型，例如 SAS 数据集或报告。SAS 数据集是 SAS 可以理解的格式化数据文件。

例如，您可以使用 DATA 步执行以下操作：

- 将数据放入 SAS 数据集





- 计算值
- 检查并纠正数据中的错误
- 通过子集化、超集化、合并和更新现有数据集来生成新的 SAS 数据集

## PROC 步骤

PROC 步骤用于分析数据、生成输出或管理 SAS 文件。PROC（过程）步骤的输入通常是 SAS 数据集。PROC 步骤的输出可以是多种类型，例如报告或更新后的 SAS 数据集。

例如，可以使用 PROC 步骤执行以下操作：

- 创建列出数据的报告
- 分析数据
- 创建汇总报告
- 生成图表和图形

## SAS 程序结构

SAS 程序由一系列步骤组成。程序可以是 DATA 步骤或 PROC 步骤的任意组合。步骤是一系列 SAS 语句。

以下是一个简单 SAS 程序的示例。

## 示例代码 1 简单的 SAS 程序

```
title1 'June Billing for Patients Older Than 39';/* 1 */
data work.junefee;/* 2 */
   set cert.admitjune;
   where age>39;
run;/* 3 */
proc print data=work.junefee;/* 4 */
run;
```

- 1 TITLE 语句是一个全局语句。全局语句通常位于步骤之外，不需要 RUN 语句。
- 2 DATA 步骤创建名为 Work.JuneFee 的新 SAS 数据集。SET 语句从 Cert.Admitjune 读取数据。新数据集仅包含 Age 值大于 39 的观测值。
- 3 如果在步骤末尾未使用 RUN 或 QUIT 语句，SAS 会假设新步骤的开始意味着前一步骤的结束。如果在程序的最后一个步骤末尾未使用 RUN 或 QUIT 语句，SAS Studio 和 SAS Enterprise Guide 会在提交的代码后自动提交 RUN 和 QUIT 语句。
- 4 PROC PRINT 步骤打印新 SAS 数据集的列表。PROC 步骤以 PROC 语句开始，该语句以关键字 PROC 开头。

## 输出 2.1 PRINT 过程输出

| 观测值 | ID | 费用 | 核销 | 保险 | 患者支付 |
|---|---|---|---|---|---|
| 1 | 2588 | $85.20 | $8.52 | $61.34 | $15.34 |
| 2 | 2586 | $85.20 | $8.52 | $61.34 | $15.34 |
| 3 | 2458 | $85.20 | $8.52 | $61.34 | $15.34 |
| 4 | 2572 | $85.20 | $8.52 | $61.34 | $15.34 |
| 5 | 2544 | $124.80 | $12.48 | $89.86 | $22.46 |
| 6 | 2574 | $149.75 | $14.98 | $107.82 | $26.95 |
| 7 | 2501 | $149.75 | $14.98 | $107.82 | $26.95 |
| 8 | 2552 | $149.75 | $14.98 | $107.82 | $26.95 |
| 9 | 2462 | $124.80 | $12.48 | $89.86 | $22.46 |
| 10 | 2563 | $124.80 | $12.48 | $89.86 | $22.46 |
| 11 | 2555 | $149.75 | $14.98 | $107.82 | $26.95 |
| 12 | 2575 | $124.80 | $12.48 | $89.86 | $22.46 |
| 13 | 2589 | $149.75 | $14.98 | $107.82 | $26.95 |
| 14 | 2523 | $149.75 | $14.98 | $107.82 | $26.95 |
| 15 | 2584 | $124.80 | $12.48 | $89.86 | $22.46 |
| 16 | 2571 | $149.75 | $14.98 | $107.82 | $26.95 |
| 17 | 2578 | $124.80 | $12.48 | $89.86 | $22.46 |
| 18 | 2568 | $124.80 | $12.48 | $89.86 | $22.46 |
| 19 | 2539 | $124.80 | $12.48 | $89.86 | $22.46 |
| 20 | 2595 | $149.75 | $14.98 | $107.82 | $26.95 |
| 21 | 2579 | $149.75 | $14.98 | $107.82 | $26.95 |

## 处理 SAS 程序

提交 SAS 程序执行时，SAS 首先验证语法，然后编译语句。DATA 和 PROC 语句标志着新步骤的开始。新步骤的开始也意味着前一步骤的结束。在步骤边界处，SAS 会执行任何先前未执行过的语句并结束步骤。

## 示例代码 2 处理 SAS 程序

```
data work.admit2;
   set cert.admit;        /* **B1** */
   where age>39;
   proc print data=work.admit2;  /* **B2** */
   run;                    /* **B3** */
```

- 1 DATA 步骤通过读取 Cert.Admit 创建名为 Work.Admit2 的新 SAS 数据集。DATA 语句是新步骤的开始。SET 语句用于读取数据。WHERE 语句有条件地仅读取变量 Age 值大于 39 的观测值。
- 2 PROC PRINT 步骤打印名为 Work.Admit2 的新 SAS 数据集。在此示例中，PROC PRINT 语句充当步骤边界，因为 DATA 步骤末尾未使用 RUN 语句。PROC 步骤也意味着 DATA 步骤的结束。
- 3 RUN 语句结束 PROC 步骤。

> 提示 SAS 程序中步骤之间不需要使用 RUN 语句。但是，使用 RUN 语句是最佳实践，因为它可以使 SAS 程序更易于阅读，并在调试时使 SAS 日志更易于理解。

## 日志消息

SAS 日志会收集有关 SAS 程序处理以及发生的任何错误的消息。每次执行步骤时，SAS 都会生成处理活动及其结果的日志。

当 SAS 处理示例程序时，会生成如下所示的日志消息。请注意，程序中的每个步骤都会生成单独的消息集。

## 日志 2.1 每个程序步骤的 SAS 日志消息

```
5 data work.admit2;
6 set cert.admit;
7 where age>39;
8 run;

NOTE: There were 10 observations read from the data set CERT.ADMIT.
WHERE age>39;
NOTE: The data set WORK.ADMIT2 has 10 observations and 9 variables.
NOTE: DATA statement used (Total process time):
real time 0.00 seconds
cpu time 0.00 seconds

9 proc print data=work.admit2;
NOTE: Writing HTML Body file: sashtml.htm
10 run;

NOTE: There were 10 observations read from the data set WORK.ADMIT2.
NOTE: PROCEDURE PRINT used (Total process time):
real time 0.35 seconds
cpu time 0.24 seconds
```

## 处理结果

### DATA 步骤

假设您提交以下示例程序：

```
data work.admit2;
set cert.admit;
where age>39;
run;
```

处理程序时，它会创建一个名为 Work.Admit2 的新 SAS 数据集，仅包含年龄值大于 39 的观测值。DATA 步骤会创建新数据集并在 SAS 日志中生成消息，但不会创建报告或其他输出。

### PROC 步骤

如果在同一示例中添加 PROC PRINT 步骤，程序会生成与之前相同的新数据集，但还会创建以下报告：

```
data work.admit2;
   set cert.admit;
   where age>39;
   run;
   proc print data=work.admit2;
   run;
```

## 图 2.1 PRINT 过程输出

| 观测值 | ID | 姓名 | 性别 | 年龄 | 日期 | 身高 | 体重 | 活动水平 | 费用 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 2523 | Johnson, R | F | 43 | 31 | 63 | 137 | MOD | 149.75 |
| 2 | 2539 | LaMance, K | M | 51 | 4 | 71 | 158 | LOW | 124.80 |
| 3 | 2568 | Eberhardt, S | F | 49 | 27 | 64 | 172 | LOW | 124.80 |
| 4 | 2571 | Nunelly, A | F | 44 | 19 | 66 | 140 | HIGH | 149.75 |
| 5 | 2575 | Quigley, M | F | 40 | 8 | 69 | 163 | HIGH | 124.80 |
| 6 | 2578 | Cameron, L | M | 47 | 5 | 72 | 173 | MOD | 124.80 |
| 7 | 2579 | Underwood, K | M | 60 | 22 | 71 | 191 | LOW | 149.75 |
| 8 | 2584 | Takahashi, Y | F | 43 | 29 | 65 | 123 | MOD | 124.80 |
| 9 | 2589 | Wilcox, E | F | 41 | 16 | 67 | 141 | HIGH | 149.75 |
| 10 | 2595 | Warren, C | M | 54 | 7 | 71 | 183 | MOD | 149.75 |

## 其他过程

SAS 程序通常会调用以报告形式创建输出的过程，FREQ 过程即是如此：

```
proc freq data=sashelp.cars;
   table origin*DriveTrain;
   run;
```

## 图 2.2 FREQ 过程输出

| 频率 百分比 行百分比 列百分比 | 来源 | 全部 | 前驱 | 后驱 | 总计 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| | Asia | 34 7.54 21.52 36.96 | 99 22.66 62.66 43.81 | 5 1.11 15.62 22.73 | 158 35.92 |
| | Europe | 36 8.41 29.27 39.13 | 37 8.64 30.08 16.37 | 50 11.68 40.65 45.45 | 123 28.74 |
| | USA | 22 5.00 14.97 23.91 | 90 20.45 61.22 39.82 | 35 7.95 23.81 31.82 | 147 34.35 |
| | Total | 92 21.50 | 226 52.80 | 110 25.70 | 428 100.00 |

其他 SAS 程序执行排序和数据管理等任务，除了日志中的消息外，没有可见结果。（所有 SAS 程序都会生成日志消息，但有些 SAS 程序仅生成日志消息。）

```
proc copy in=cert out=work;
select admit;
run;
```

## 日志 2.2 SAS 日志：COPY 过程输出

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_17_0.png)

## SAS 库

### 定义

SAS 库包含一个或多个由 SAS 定义、识别和可访问的文件，这些文件作为一个单元被引用和存储。一种特殊的文件类型称为目录。在 SAS 库中，目录的作用类似于子文件夹，用于对其他成员进行分组。





## 预定义的 SAS 库

默认情况下，SAS 为您定义了多个库：

- **Sashelp** 是一个永久库，包含示例数据和其他控制 SAS 在您站点工作方式的文件。这是一个只读库。
- **Sasuser** 是一个永久库，包含 Profile 目录中的 SAS 文件，并存储您的个人设置。这也是存储您自己的文件的便捷位置。
- **Work** 是一个临时库，用于存储无需在会话之间保存的文件。

您还可以定义其他库。定义库时，您向 SAS 指示 SAS 文件的位置。定义库后，您可以管理其中的 SAS 文件。

> **注意:** 如果您使用的是 SAS Studio，可能会遇到 Webwork 库。Webwork 是交互模式下的默认输出库。有关 Webwork 库的更多信息，请参阅 SAS Studio: User's Guide。

## 定义库

要定义库，请为其分配库名并指定文件的位置，例如目录路径。

您还可以指定引擎，引擎是 SAS 用于向库中的文件写入和从中读取文件的一组内部指令。

您可以使用编程语句定义 SAS 库。有关如何编写 LIBNAME 语句以定义 SAS 库的信息，请参见第 25 页上的 Assigning Librefs。

> **提示** 根据您的操作环境和许可的 SAS/ACCESS 产品，您可以使用各种引擎创建库。每个引擎使您能够读取不同的文件格式，包括其他软件供应商的文件格式。

删除 SAS 库时，库的指针会被删除，SAS 不再能访问该库。但是，库的内容仍然存在于您的操作环境中。

## SAS 文件的存储方式

SAS 库是 SAS 中信息的最高组织级别。

例如，在 Windows 和 UNIX 环境中，库通常是同一文件夹或目录中的一组 SAS 文件。

下表总结了各种操作环境中 SAS 库的实现方式。

### 表 2.1 环境和 SAS 库

| 环境 | 库定义 |
|---|---|
| Windows, UNIX | 存储在同一目录中的一组 SAS 文件。可以在目录中存储其他文件，但只有带有 SAS 文件扩展名的文件才被识别为 SAS 库的一部分。 |
| z/OS | 仅存储 SAS 文件的特殊格式主机数据集。 |

## 临时或永久存储文件

根据创建文件时使用的库名，您可以临时或永久存储 SAS 文件。

### 表 2.2 临时和永久 SAS 库

| | |
|---|---|
| 临时 SAS 库仅在当前 SAS 会话中有效。 | 如果创建文件时未指定库名，则文件将存储在临时 SAS 库 Work 中。如果指定库名 Work，则文件将存储在临时 SAS 库中。结束会话时，临时库及其所有文件都将被删除。 |
| 永久 SAS 库在后续 SAS 会话中可用。 | 要将文件永久存储在 SAS 库中，请指定默认库名 Work 以外的库名。在示例中，创建文件时指定库名 Cert，即指定将文件存储在永久 SAS 库中。 |

## 引用 SAS 文件

### 引用永久 SAS 数据集

要在 SAS 程序中引用永久 SAS 数据集，请使用由库名和数据集名组成的两级名称：

```
libref.dataset
```

在两级名称中，libref 是包含数据集的 SAS 库的名称，data set 是 SAS 数据集的名称。句点分隔 libref 和数据集名。

### 图 2.3 两级永久 SAS 名称

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_20_0.png)

### 引用临时 SAS 文件

要引用临时 SAS 文件，可以指定默认 libref Work、句点和数据集名。例如，两级名称 Work.Test 引用存储在临时 SAS 库 Work 中的名为 Test 的 SAS 数据集。

### 图 2.4 两级临时 SAS 库名称

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_20_1.png)

或者，可以使用一级名称（仅数据集名）来引用临时 SAS 库中的文件。指定一级名称时，默认使用 libref Work。例如，一级名称 Test 引用存储在临时 SAS 库 Work 中的名为 Test 的 SAS 数据集。

### 图 2.5 一级临时 SAS 库名称

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_20_2.png)

## SAS 名称规则

默认情况下，以下规则适用于 SAS 数据集、变量和库名称：

- 必须以字母（A-Z，大写或小写）或下划线 (_) 开头。
- 后续可以是数字、字母或下划线的任意组合。
- 长度可以为 1 到 32 个字符。
- SAS 库名称（libref）长度可以为 1 到 8 个字符。

以下是有效数据集名和变量名的示例：

- Payroll
- LABDATA2015_2018
- _EstimatedTaxPayments3

## VALIDVARNAME= 系统选项

SAS 对变量名有各种规则。您使用 VALIDVARNAME= 系统选项设置这些规则。VALIDVARNAME 指定 SAS 会话期间可以创建和处理的有效 SAS 变量名的规则。

```
Syntax, VALIDVARNAME=
VALIDVARNAME=V7|UPCASE|ANY
```

V7 指定变量名必须遵循以下规则：

- SAS 变量名长度最多可为 32 个字符。
- 第一个字符必须以拉丁字母（A-Z，大写或小写）或下划线 (_) 开头。后续字符可以是拉丁字母、数字或下划线。
- 忽略尾随空格。变量名左对齐。
- 变量名不能包含空格或特殊字符，下划线除外。
- 变量名可以包含大小写混合的字母。SAS 以首次引用变量时使用的相同大小写存储和写入变量名。但是，当 SAS 处理变量名时，SAS 内部将其转换为大写。因此，您不能使用不同大小写字母组合的相同变量名来表示不同的变量。例如，cat、Cat 和 CAT 都表示同一个变量。
- 不要将变量命名为特殊 SAS 自动变量（例如 _N_ 和 _ERROR_）或变量列表名称（例如 _NUMERIC_、_CHARACTER_ 和 _ALL_）。

UPCASE 指定变量名遵循与 V7 相同的规则，但变量名为大写，类似于早期版本的 SAS。

ANY 指定 SAS 变量名必须遵循以下规则：

- 名称可以以任何字符开头或包含任何字符，包括空格、国家字符、特殊字符和多字节字符。
- 名称长度最多可为 32 字节。
- 名称不能包含任何空字节。
- 保留前导空格，但忽略尾随空格。
- 名称必须至少包含一个字符。不允许全为空格的名称。
- 变量名可以包含大小写混合的字母。SAS 以首次引用变量时使用的相同大小写存储和写入变量名。但是，当 SAS 处理变量名时，SAS 内部将其转换为大写。因此，您不能使用不同大小写字母组合的相同变量名来表示不同的变量。例如，cat、Cat 和 CAT 都表示同一个变量。

> Note: 如果使用 VALIDVARNAME=V7 时有效之外的字符，则必须将变量名表示为名称文字并设置 VALIDVARNAME=ANY。如果名称包含百分号 (%) 或和号 (&)，则在名称文字中使用单引号，以避免与 SAS 宏设施交互。

> CAUTION: 在整个 SAS 中，对超过 32 字节限制或包含过多嵌入引号的 SAS 成员名使用名称文字语法可能会导致意外结果。VALIDVARNAME=ANY 系统选项可与其他 DBMS 变量（列）命名约定兼容，例如允许嵌入空格和国家字符。





## VALIDMEMNAME= 系统选项

可以使用 VALIDMEMNAME= 系统选项来指定 SAS 数据集命名规则。

```
Syntax: VALIDMEMNAME=
VALIDMEMNAME= COMPATIBLE | EXTEND
```

重要：COMPATIBLE 是 VALIDMEMNAME= 的默认系统选项。

COMPATIBLE 指定 SAS 数据集名称必须遵循以下规则：

- 名称长度可达 32 个字符。
- 名称必须以拉丁字母 (A-Z a-z) 或下划线开头。后续字符可以是拉丁字母、数字或下划线。
- 名称不能包含空格或特殊字符，下划线除外
- 名称可以包含大小写混合的字母。SAS 在内部将成员名称转换为大写。因此，您不能使用不同大小写字母组合的相同成员名称来表示不同的变量。例如，customer、Customer 和 CUSTOMER 都表示同一个成员名称。名称在磁盘上的保存方式由操作环境决定。

EXTEND 指定数据集名称必须遵循以下规则：

- 名称可以包含国家字符。
- 名称可以包含特殊字符，但 `/ \ * ? " < > | - :` 字符除外。
- 名称必须至少包含一个字符。
- 名称长度可达 32 个字节。
- 不允许空字节。
- 名称不能以空格或 '.' (句号) 开头。
- 创建成员时，会删除前导和尾随空格。
- 名称可以包含大小写混合的字母。SAS 在内部将成员名称转换为大写。因此，您不能使用不同大小写字母组合的相同成员名称来表示不同的变量。例如，customer、Customer 和 CUSTOMER 都表示同一个成员名称。名称的显示方式由操作环境决定。

> 注意：如果 VALIDMEMNAME=EXTEND，SAS 数据集名称必须写为 SAS 名称文字。如果在名称文字中使用百分号 (%) 或和号 (&)，则必须使用单引号，以避免与 SAS 宏设施交互。
>
> 警告：
> 在整个 SAS 中，对超过 32 字节限制或包含过多嵌入引号的 SAS 成员名称使用名称文字语法可能会导致意外结果。VALIDMEMNAME=EXTEND 系统选项的目的是与其他 DBMS 成员命名约定兼容，例如允许嵌入空格和国家字符。

## 何时使用 VALIDMEMNAME= 系统选项

当 SAS 数据集名称中的字符包含以下任一字符时，请使用 VALIDMEMNAME= EXTEND 系统选项：

- 国际字符
- 第三方数据库支持的字符
- 文件名中常用的字符

## SAS 数据集

### 数据集概述

SAS 数据集是由描述部分和数据部分两部分组成的文件。有时，SAS 数据集还会指向一个或多个索引，以便 SAS 能够更高效地定位数据集中的行。（本章中显示的数据集不包含索引。）扩展属性是用户定义的属性，用于进一步定义 SAS 数据集。

图 2.6 SAS 数据集的各个部分

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_24_0.png)

### 描述部分

SAS 数据集的描述部分包含有关数据集的信息，包括：

- 数据集名称
- 数据集的创建日期和时间
- 观测值数量
- 变量数量

下表列出了数据集 Cert.Insure 的部分描述部分，该数据集包含被送入健康诊所的患者的保险信息。

| 数据集名称： | CERT.INSURE |
| 成员类型： | DATA |
| 引擎： | V9 |
| 创建时间： | 07/03/2018 10:53:05 |
| 观测值： | 21 |
| 变量： | 7 |
| 索引： | 0 |
| 观测值长度： | 64 |

### SAS 变量属性

SAS 数据集的描述部分包含数据集中每个变量属性的信息。属性信息包括变量的名称、类型、长度、格式、输入格式和标签。

编写 SAS 程序时，了解所使用变量的属性非常重要。例如，您可能需要合并包含同名变量的 SAS 数据集。在这种情况下，变量必须是相同的类型（字符型或数值型）。如果同名变量都是字符型变量，您仍然需要检查变量长度是否相同。否则，某些值可能会被截断。

下表使用 Cert.Insure 数据和 VALIDVARNAME=ANY 系统选项。SAS 变量具有多个属性，如下所示：

| 变量属性 | 定义 | 示例 | 可能的值 |
|---|---|---|---|
| 名称 | 标识变量。变量名称必须符合 SAS 命名规则。有关 SAS 名称规则，请参阅“SAS 名称规则”。 | Policy Total Name | 任何有效的 SAS 名称。 |
| 类型 | 将变量标识为数值型或字符型。字符型变量可以包含任何值。数值型变量只能包含数值（数字 0 到 9、+、-、. 以及用于科学计数法的 E）。 | Char<br>Num<br>Char | 数值型和字符型 |
| 长度 | 指在 SAS 数据集中存储变量的每个值所使用的字节数。字符型变量长度可达 32,767 字节。所有数值型变量的默认长度均为 8 字节。数值以浮点数形式存储在 8 字节的存储空间中。 | 5<br>8<br>14 | 2 到 8 字节<br>字符型为 1 到 32,767 字节 |
| 格式 | 影响数据值的写入方式。格式不会以任何方式更改存储的值；它们仅控制该值的显示方式。SAS 提供多种字符型、数值型以及日期和时间格式。 | $98.64 | 任何 SAS 格式<br>如果未指定格式，数值型变量的默认格式为 BEST12.，字符型变量的默认格式为 $w.。 |
| 输入格式 | 以特定形式读取数据值并将其转换为标准 SAS 值。输入格式确定如何将数据值读入 SAS 数据集。读取包含字母或其他特殊字符的数值时，必须使用输入格式。 | 99 | 任何 SAS 输入格式<br>数值的默认输入格式为 w.d，字符型的默认输入格式为 $w.。 |
| 标签 | 指长度可达 256 个字符的描述性标签。某些 SAS 过程可以打印变量标签，这在报告编写中很有用。 | Policy Number<br>Total Balance<br>Patient Name | 最多 256 个字符 |

| # | 变量 | 类型 | 长度 | 格式 | 输入格式 | 标签 |
|---|---|---|---|---|---|---|
| 7 | BalanceDue | Num | 8 | 6.2 | | |
| 4 | Company | Char | 11 | | | |
| 1 | ID | Char | 4 | | | |
| 2 | Name | Char | 14 | | | Patient Name |
| 5 | PctInsured | Num | 8 | | | |
| 3 | Policy | Char | 5 | | | Policy Number |
| 6 | Total | Num | 8 | DOLLAR8.2 | COMMA10. | Total Balance |

### 数据部分

### 数据部分概述

SAS 数据集的数据部分是按矩形表格排列的数据值集合。在以下示例中，公司 **MUTUALITY** 是一个数据值，Policy 32668 是一个数据值，以此类推。

图 2.7 SAS 数据集的各个部分：数据部分

| ID | 姓名 | 保单 | 公司 | 保险百分比 | 总额 | 应付余额 |
|---|---|---|---|---|---|---|
| 2458 | Murray, W | 32668 | MUTUALITY | 100 | 98.64 | 0.00 |
| 2462 | Almers, C | 95824 | RELIABLE | 80 | 780.23 | 156.05 |
| 2501 | Bonaventure, T | 87795 | A&R | 80 | 47.38 | 9.48 |
| 2523 | Johnson, R | 39022 | ACME | 50 | 122.07 | 61.04 |

### 观测值（行）

数据集中的观测值（也称为行）是通常与单个对象相关的数据值集合。以下数据集中显示的单个观测值包含值 2458、Murray, W、32668、MUTUALITY、100、98.64 和 0.00。

图 2.8 SAS 数据集的各个部分：观测值

| ID | 姓名 | 保单 | 公司 | 保险百分比 | 总额 | 应付余额 |
|---|---|---|---|---|---|---|
| 2458 | Murray, W | 32668 | MUTUALITY | 100 | 98.64 | 0.00 |
| 2462 | Almers, C | 95824 | RELIABLE | 80 | 780.23 | 156.05 |
| 2501 | Bonaventure, T | 87795 | A&R | 80 | 47.38 | 9.48 |
| 2523 | Johnson, R | 39022 | ACME | 50 | 122.07 | 61.04 |

此数据集包含 21 个观测值，每个观测值包含关于个人的信息。要查看此数据集的完整描述部分，请参见第 17 页的表 2.3。SAS 数据集可以存储任意数量的观测值。





## 变量（列）

数据集中的变量（也称为列）是描述特定特征的值的集合。下面所示数据集中的变量 ID 包含值 2458、2462、2501 和 2523。

### 图 2.9 SAS 数据集的组成部分：变量

| ID | 姓名 | 保单 | 公司 | 投保百分比 | 总额 | 应付余额 |
|---|---|---|---|---|---|---|
| 2458 | Murray, W | 32668 | MUTUALITY | 100 | 98.64 | 0.00 |
| 2462 | Almers, C | 95824 | RELIABLE | 80 | 780.23 | 156.05 |
| 2501 | Bonaventure, T | 87795 | A&R | 80 | 47.38 | 9.48 |
| 2523 | Johnson, R | 39022 | ACME | 50 | 122.07 | 61.04 |

此数据集包含七个变量：ID、Name、Policy、Company、PctInsured、Total 和 BalanceDue。SAS 数据集可以存储数千个变量。

## 缺失值

SAS 数据集中的每个变量和观测值都必须有一个值。如果某个观测值的数据值未知，则在 SAS 数据集中记录缺失值。句点（.）是缺失数值的默认值，空格是缺失字符值的默认值。

### 图 2.10 SAS 数据集的组成部分：缺失数据值

| ID | 姓名 | 保单 | 公司 | 投保百分比 | 总额 | 应付余额 |
|---|---|---|---|---|---|---|
| 2458 | Murray, W | 32668 | MUTUALITY | 100 | 98.64 | 0.00 |
| 2462 | Almers, C | 95824 | RELIABLE | 80 | 780.23 | 156.05 |
| 2501 | Bonaventure, T | 87795 | A&R | . | 47.38 | 9.48 |
| 2523 | Johnson, R | 39022 | ACME | 50 | 122.07 | 61.04 |

## SAS 索引

索引是您可以为 SAS 数据文件创建的单独文件，以便直接访问特定观测值。索引文件与其数据文件同名，成员类型为 INDEX。索引可以提供对特定观测值的更快访问，尤其是在处理大型数据集时。SAS 索引的目的是优化 WHERE 表达式并促进 BY 组处理。有关更多信息，请参阅“指定 WHERE 表达式”和“使用 BY 语句进行组处理”。

## 扩展属性

扩展属性是为数据集或变量（列）定义的用户自定义元数据。扩展属性表示为名称-值对。

## 章节测验

为每个问题选择最佳答案。使用附录中的答案键检查您的答案。

1. 下面的数据集包含多少个观测值和变量？

| 姓名 | 性别 | 年龄 |
|---|---|---|
| Picker | M | 32 |
| Fletcher | | 28 |
| Romano | F | . |
| Choi | M | 42 |

- a. 3 个观测值，4 个变量
- b. 3 个观测值，3 个变量
- c. 4 个观测值，3 个变量
- d. 无法判断，因为有些值缺失

2. 处理下面的程序时，会执行多少个程序步骤？

```
data user.tables;
set work.jobs; run;
proc sort data=user.tables;
by name; run;
proc print data=user.tables;
run;
```

- a. 三个
- b. 四个
- c. 五个
- d. 六个

3. 下面数据集中的变量 AcctNum 是什么类型的变量？

| 账户编号 | 性别 |
|---|---|
| 3456_1 | M |
| 2451_2 | |
| Romano | F |
| Choi | M |

- a. 数值型
- b. 字符型
- c. 可以是字符型或数值型
- d. 无法从所示数据中判断

4. 下面数据集中的变量 Wear 是什么类型的变量？

| 品牌 | 磨损 |
|---|---|
| Acme | 43 |
| Ajax | 34 |
| Atlas | . |

- a. 数值型
- b. 字符型
- c. 可以是字符型或数值型
- d. 无法从所示数据中判断

5. 使用系统选项 VALIDVARNAME=ANY 时，以下哪个变量名是有效的？

- a. 4BirthDate
- b. SCost
- c. _Items_
- d. Tax-Rate
- e. 以上全部

6. 以下哪个文件是永久 SAS 文件？

- a. Work.PrdSale
- b. Cert.MdSales
- c. Certx1.Quarter1
- d. 仅上述 b 和 c
- e. 以上全部

7. 在 DATA 步骤中，如何引用名为 Forecast 的临时 SAS 数据集？

- a. Forecast
- b. Work.Forecast
- c. Sales.Forecast（在分配库引用 Sales 后）
- d. 仅上述 a 和 b

8. 数值变量 Balance 的默认长度是多少？

| 姓名 | 余额 |
|---|---|
| Adams | 105.73 |
| Geller | 107.89 |
| Martinez | 97.45 |
| Noble | 182.50 |

- a. 5
- b. 6
- c. 7
- d. 8

9. 以下 SAS 程序包含多少条语句？

```
proc print data=cert.admit;
   label double;
   var ID Name Sex Age; where Sex=F;
   label Sex='Gender' ; run;
```

- a. 三个
- b. 四个
- c. 五个
- d. 六个

10. 什么是 SAS 库？

- a. SAS 文件的集合，例如 SAS 数据集和目录
- b. 在某些操作环境中，SAS 文件的物理集合
- c. 同一文件夹或目录中的一组 SAS 文件
- d. 以上全部

# 第 3 章

### 访问您的数据

- SAS 库 .................................................... 25
- 分配库引用 ............................................ 25
- 验证库引用 .............................................. 27
- 库引用保持有效的时间 ............................ 27
- 指定两级名称 ................................... 27
- 引用第三方数据 ................................. 27
- 访问存储的数据 ........................................ 28
- 查看 SAS 库 ........................................ 28
- 查看库 ............................................ 28
- 使用 PROC CONTENTS 查看库 ........................ 28
- 示例：查看整个库的内容 .............. 29
- 示例：查看描述符信息 ......................... 29
- 示例：使用 Varnum 选项查看描述符信息 .. 31
- 章节测验 ................................................... 31

## SAS 库

SAS 库是一个或多个 SAS 文件（包括 SAS 数据集）的集合，这些文件作为一个单元被引用和存储。在基于目录的操作环境中，SAS 库是存储在同一目录中的一组 SAS 文件。在 z/OS 中，SAS 库是存储在操作环境文件中的一组 SAS 文件。

## 分配库引用

设置 SAS 会话时，第一步通常是定义库。您可以使用编程语句来分配库名。

要引用永久 SAS 文件：

1. 为存储文件的 SAS 库分配一个名称（库引用）。
2. 使用库引用作为两级名称（libref.filename）的第一部分，以引用库中的文件。

### 图 3.1 定义库

此示例显示 SAS 数据集 Admit 的两级名称，该数据集存储在已分配库引用 Cert 的 SAS 库中。LIBREF.FILENAME Cert.Admit

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_33_0.png)

可以使用 LIBNAME 语句将逻辑名称（库引用）分配给 SAS 库。您可以将 LIBNAME 语句包含在任何 SAS 程序中，以便在提交程序时每次都分配 SAS 库。使用用户界面，您可以设置 LIBNAME 语句，以便在 SAS 启动时自动分配。

### 语法，LIBNAME 语句：

```
LIBNAME libref engine 'SAS-data-library';
```

- `libref` 长度为 1 到 8 个字符，以字母或下划线开头，且仅包含字母、数字或下划线。
- `engine` 是您操作环境中支持的库引擎的名称。
  - 注：对于 SAS/9，默认引擎是 V9，适用于所有操作环境。
- `SAS-data-library` 是存储 SAS 数据文件的 SAS 库的名称。库的物理名称的规范因操作环境而异。

下面的 LIBNAME 语句在 Windows 环境中将库引用 Cert 分配给 SAS 库 C:\Users\Student1\Cert。使用默认引擎时，无需在 LIBNAME 语句中指定它。

```
libname cert 'C:\Users\Student1\Cert';
```

下表列出了各种操作环境中 SAS 库的物理名称示例。





| 环境 | 示例物理名称 |
|---|---|
| Windows | c:\fitness\data |
| UNIX | /users/april/fitness/sasdata |
| z/OS | april.fitness.sasdata |

提示：您可以使用多个 LIBNAME 语句来分配所需数量的库引用。

## 验证库引用

分配库引用后，最好检查日志以验证库引用是否已成功分配。

### 日志 3.1 Cert 库引用的输出

```
1 libname cert 'C:\Users\Student1\Cert';
NOTE: Libref CERT was successfully assigned as follows:
Engine: V9
Physical Name: C:\Users\Student1\Cert
```

## 库引用保持有效的时间

LIBNAME 语句是全局的，这意味着库引用保持有效，直到被更改或取消，或者 SAS 会话结束。

默认情况下，LIBNAME 语句仅为当前 SAS 会话分配库引用。每次开始 SAS 会话时，都必须为该会话中要访问的每个永久 SAS 库分配一个库引用。（请记住，Work 是临时 SAS 库的默认库引用。）

## 指定两级名称

分配库引用后，将其指定为 SAS 文件两级名称的第一个元素。

为了让 PRINT 过程读取 cert.admit，请按以下方式指定文件的两级名称：

```
proc print data=cert.admit;
run;
```

## 引用第三方数据

您可以使用 LIBNAME 语句不仅引用 SAS 文件，还可以引用使用其他软件产品（例如数据库管理系统）创建的文件。SAS 引擎是 SAS 用于向 SAS 库或第三方数据库中的文件写入和从中读取的一组内部指令。SAS 可以通过为该文件类型使用相应的引擎来读取或写入这些文件。对于某些文件类型，您需要告诉 SAS 使用哪个引擎。对于其他文件类型，SAS 会自动选择相应的引擎。

访问第三方数据的引擎示例是 XLSX 引擎，它用于处理 Microsoft Excel 工作簿。

## 访问存储的数据

如果您的站点拥有 SAS/ACCESS 软件许可，则可以使用 LIBNAME 语句访问存储在数据库管理系统 (DBMS) 文件中的数据。您可以访问的数据类型取决于您的操作环境以及您拥有许可的 SAS/ACCESS 产品。有关 SAS/ACCESS 引擎的更多信息，请参阅 DBMS 的 SAS 文档。

## 查看 SAS 库

### 查看库

除了使用库引用访问库详细信息外，您还可以在其他环境中查看库。您可以在 http://video.sas.com/ 上访问环境窗口和菜单的简要概述。从"类别"中选择"操作方法教程 ➞ 编程"。选择适用于您的 SAS 环境的视频。其他教程可从 SAS 网站获取。

### 使用 PROC CONTENTS 查看库

您可以使用 CONTENTS 过程创建描述以下任一内容的 SAS 输出：

- 库的内容
- 单个 SAS 数据集的描述符信息

默认库取决于您的 SAS 解决方案或环境，可以是 Work 或 User。

语法，PROC CONTENTS 步骤：

```
PROC CONTENTS DATA<=SAS-file-specification> NODS;
RUN;
```

- SAS-file-specification 指定整个库或库中的特定 SAS 数据集。SAS-file-specification 可以采用以下形式之一：
  - <libref>SAS-data-set 指定要处理的一个 SAS 数据集。
  - <libref>.ALL_ 请求列出库中的所有文件。（使用句点 (.) 将 _ALL_ 附加到库引用。）
- NODS 在指定 _ALL_ 时禁止打印每个文件的详细信息。（仅在指定 _ALL_ 时才能指定 NODS。）

## 示例：查看整个库的内容

要查看整个库的内容，请在 PROC CONTENTS 步骤中指定 _ALL_ 和 NODS 选项。_ALL_ 选项列出 Cert 库中的所有文件，NODS 选项禁止打印每个特定文件的详细信息。

```
proc contents data=cert._all_ nods;
run;
```

以下输出显示了 Cert 库内容的部分输出。_ALL_ 选项列出包括索引、视图和目录在内的所有文件。

### 输出 3.1 PROC CONTENTS 输出：SAS 库 Cert（部分输出）

### CONTENTS 过程

| | 目录 |
|---|---|
| 库引用 | CERT |
| 引擎 | V9 |
| 物理名称 | C:\Users\Student1\Cert |
| 文件名 | C:\Users\Student1\Cert |
| 所有者名称 | Users |
| 文件大小 | 96KB |
| 文件大小（字节） | 98304 |

| # | 名称 | 成员类型 | 文件大小 | 上次修改 |
|---|---|---|---|---|
| 1 | ACITIES | 数据 | 128KB | 07/03/2018 10:53:06 |
| 2 | ADMIT | 数据 | 128KB | 07/03/2018 10:53:05 |
| 3 | ADMIT2 | 数据 | 128KB | 08/07/2017 13:46:50 |
| 4 | ADMITFEE | 数据 | 128KB | 08/15/2017 14:25:18 |
| 5 | ADMITJUNE | 数据 | 128KB | 07/03/2018 10:53:05 |
| 6 | AIRPORTS | 数据 | 128KB | 07/03/2018 10:53:06 |
| 7 | ALL | 视图 | 9KB | 07/03/2018 10:53:08 |
| 8 | ALLEMPS | 数据 | 128KB | 07/03/2018 10:53:06 |
| 9 | AMOUNTS | 数据 | 128KB | 11/27/2017 11:04:23 |
| 10 | APRBILLS | 数据 | 128KB | 11/02/2017 15:11:30 |

### 示例：查看描述符信息

要仅查看特定数据集的描述符信息，请使用 PROC CONTENTS 步骤。以下示例列出了 Cert.Amounts 的描述符信息，包括数据集中变量的字母顺序列表。

```
proc contents data=cert.amounts;
run;
```

以下输出是提交 PROC CONTENTS 步骤的结果。

### 输出 3.2 PROC CONTENTS 输出

| 数据集名称 | CERT AMOUNTS | 观测数 | 6 |
| 成员类型 | 数据 | 变量数 | 4 |
| 引擎 | V9 | 索引数 | 0 |
| 创建时间 | 11/27/2017 11:04:23 | 观测长度 | 40 |
| 上次修改时间 | 11/27/2017 11:04:23 | 已删除观测数 | 0 |
| 保护 | | 压缩 | NO |
| 数据集类型 | | 已排序 | NO |
| 标签 | | | |
| 数据表示形式 | WINDOWS_64 | | |
| 编码 | wlatin1 Western (Windows) | | |

| 引擎/主机相关信息 | |
| 数据集页大小 | 65536 |
| 数据集页数 | 1 |
| 第一个数据页 | 1 |
| 每页最大观测数 | 1632 |
| 第一个数据页中的观测数 | 6 |
| 数据集修复次数 | 0 |
| ExtendObsCounter | YES |
| 文件名 | C:\Users\Student1\Cert\amounts.sas7bdat |
| 创建版本 | 9.0401M4 |
| 创建主机 | X64_10PRO |
| 所有者名称 | Users |
| 文件大小 | 128KB |
| 文件大小（字节） | 131072 |

| # | 变量 | 类型 | 长度 |
|---|---|---|---|
| 4 | Amount | 数值 | 8 |
| 3 | Date | 数值 | 8 |
| 2 | EmpID | 数值 | 8 |
| 1 | Name | 字符 | 13 |

### 示例：使用 VARNUM 选项查看描述符信息

默认情况下，PROC CONTENTS 按字母顺序列出变量。要按变量在数据集中的逻辑位置（或创建顺序）列出变量名，请在 PROC CONTENTS 中指定 VARNUM 选项。

```
proc contents data=cert.amounts varnum;
run;
```

### 输出 3.3 使用 VARNUM 选项查看 Cert.Amounts 的描述符信息

| # | 变量 | 类型 | 长度 |
|---|---|---|---|
| 1 | Name | 字符 | 13 |
| 2 | EmpID | 数值 | 8 |
| 3 | Date | 数值 | 8 |
| 4 | Amount | 数值 | 8 |

## 章节测验

为每个问题选择最佳答案。使用附录中的答案检查您的答案。

- 1. 库引用保持有效多长时间？
  - a. 直到更改 LIBNAME 语句
  - b. 直到取消 LIBNAME 语句
  - c. 直到 SAS 会话结束
  - d. 以上全部

- 2. 以下哪些陈述是正确的？
  - a. 使用默认引擎时，无需在 LIBNAME 语句中指定库引用。
  - b. 使用默认引擎时，无需在 LIBNAME 语句中指定引擎名称。
  - c. 使用默认引擎时，无需在 LIBNAME 语句中指定 SAS 库。
  - d. 使用默认引擎时，必须在 LIBNAME 语句中指定库引用、引擎名称和 SAS 库。

- 3. 为库指定引擎时，您指定的是什么？
  - a. 存储在库中的文件的文件格式
  - b. 您正在使用的 SAS 版本
  - c. 访问其他软件供应商的文件
  - d. 创建临时 SAS 文件的指令





4. 哪条语句打印名为 Area51 的库中所有文件的摘要？
a. proc contents data=area51._all_ nods;
b. proc contents data=area51 _all_ nods;
c. proc contents data=area51 _all_ noobs;
d. proc contents data=area51 _all_ .nods;

5. 以下哪个程序正确引用了存储在永久 SAS 库中名为 SalesAnalysis 的 SAS 数据集？
a. data saleslibrary.salesanalysis;
   set mydata.quartersales;
   if mydata>100000;
   run;
b. data mysales_totals;
   set sales2017.salesanalysis;
   if totalsales>50000;
   run;
c. proc print data=salesanalysis.quarter1;
   var sales salesrep month;
   run;
d. proc freq data=2017data.salesanalysis;
   tables quarter*sales;
   run;

6. CONTENTS 过程创建哪种类型的信息？
a. 库的内容
b. 单个 SAS 数据集的描述符信息
c. A 和 B 都是
d. 以上都不是

7. 假设你正在使用 SAS 代码，以下哪个陈述是错误的？
a. LIBNAME 语句可以与 SAS 程序一起存储，以便在提交程序时自动引用 SAS 库。
b. 当你删除 libref 时，SAS 将无法再访问库中的文件。但是，库的内容仍然存在于你的操作系统中。
c. libref 可以在一个 SAS 会话到另一个 SAS 会话之间持续存在。
d. 你可以通过提交 LIBNAME 语句来访问由其他供应商软件创建的文件。

8. 以下语句有什么作用？
libname states 'c:\mylibs\sasdata\popstats';
a. 使用 Popstats 引擎定义名为 States 的库
b. 使用 States 引擎定义名为 Popstats 的库
c. 使用默认引擎定义默认库
d. 使用默认引擎定义名为 States 的库

# 第 4 章 创建 SAS 数据集

- 引用外部数据文件 . . . . . . . . . . . . . . . . . . . . 34
- 使用 FILENAME 语句 . . . . . . . . . . . . . . . . . . . . . . . 34
- 定义完全限定文件名 . . . . . . . . . . . . . . . . . . . 34
- 引用完全限定文件名 . . . . . . . . . . . . . . . . . . 34
- IMPORT 过程 . . . . . . . . . . . . . . . . . . . . . . . . . . 35
- PROC IMPORT 基础 . . . . . . . . . . . . . . . . . . . . . . . 35
- PROC IMPORT 语法 . . . . . . . . . . . . . . . . . . . . . . . . 35
- 示例：导入带有 XLSX 扩展名的 Excel 文件 . . . . . . . . 37
- 示例：导入带有 TXT 扩展名的分隔文件 . . . . . . . . . . 38
- 示例：导入带有 TXT 扩展名的空格分隔文件 . . . . . . 39
- 示例：导入带有 CSV 扩展名的逗号分隔文件 . . . . . . 40
- 示例：导入制表符分隔文件 . . . . . . . . . . . . . . . . 41
- 读取和验证数据 . . . . . . . . . . . . . . . . . . . . . . . 42
- 验证读取数据的代码 . . . . . . . . . . . . . . . . . . . . 42
- 检查 DATA 步处理 . . . . . . . . . . . . . . . . . . . . . 42
- 打印数据集 . . . . . . . . . . . . . . . . . . . . . . . . . 43
- 读取整个外部文件 . . . . . . . . . . . . . . . . . . . . 44
- 在 DATA 步中使用导入的数据 . . . . . . . . . . . . . . . . 44
- 使用 DATA 语句命名数据集 . . . . . . . . . . . . . . . 44
- 使用 SET 语句指定导入的数据 . . . . . . . . . . . . . 44
- 读取单个 SAS 数据集以创建另一个 . . . . . . . . . . . . 45
- 示例：读取 SAS 数据集 . . . . . . . . . . . . . . . . . . . 45
- 指定 DROP= 和 KEEP= 数据集选项 . . . . . . . . . . . . . . 46
- 使用 XLSX 引擎读取 Microsoft Excel 数据 . . . . . . . . . . . 47
- 与 Microsoft Excel 一起运行 SAS . . . . . . . . . . . . . . . 47
- 读取 Excel 数据的步骤 . . . . . . . . . . . . . . . . . . . . 47
- LIBNAME 语句 . . . . . . . . . . . . . . . . . . . . . . . . 48
- 引用 Excel 工作簿 . . . . . . . . . . . . . . . . . . . . . 49
- 在 DATA 步中引用 Excel 工作簿 . . . . . . . . . . . . . 51
- 将 Excel 工作表作为 SAS 数据集打印 . . . . . . . . . . . . . 52
- 创建 Excel 工作表 . . . . . . . . . . . . . . . . . . . . . . . 53
- 显式写入观测值 . . . . . . . . . . . . . . . . . . . . . 54
- 章节测验 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 55

## 引用外部数据文件

### 使用 FILENAME 语句

使用 FILENAME 语句指向包含数据的外部文件的位置。

fileref 执行与 libref 相同的功能：它们暂时指向数据的存储位置。但是，libref 引用 SAS 库，而 fileref 引用外部文件。

FILENAME 语句的语法：

```
FILENAME fileref 'filename';
```

- fileref 是你与外部文件关联的名称。名称长度必须为 1 到 8 个字符，以字母或下划线开头，并且只能包含字母、数字或下划线。
- 'filename' 是文件的完全限定名称或位置。

### 定义完全限定文件名

以下 FILENAME 语句暂时将 fileref Exercise 与包含运动压力测试数据的外部文件关联。在 Windows 操作环境中，完整文件名指定为 C:\Users\Student1\cert\exercise.txt。

```
filename exercise 'C:\Users\Student1\cert\exercise.txt';
```

### 引用完全限定文件名

当你将 fileref 与单个外部文件关联时，你在后续的 SAS 语句和命令中指定 fileref。

图 4.1 引用完全限定文件名

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_41_0.png)

## IMPORT 过程

### PROC IMPORT 基础

IMPORT 过程从外部数据源读取数据并将其写入 SAS 数据集。你可以使用 PROC IMPORT 导入结构化和非结构化数据。你可以导入分隔文件（空格、逗号或制表符）以及 Microsoft Excel 文件。如果你使用的是 SAS 9.4，还可以导入 JMP 7 或更高版本的文件。

运行 IMPORT 过程时，它读取输入文件并将数据写入指定的 SAS 数据集。默认情况下，IMPORT 过程期望变量名称出现在第一行。该过程扫描前 20 行以计算变量数量，并尝试确定每个变量的正确 informat 和 format。你可以使用 IMPORT 过程语句执行以下操作：

- 指示 SAS 扫描多少行以确定变量的类型和长度 (GUESSINGROWS=)
- 修改 SAS 是否从数据集的第一行提取变量名称 (GETNAMES=)
- 指示 SAS 从哪一行开始读取数据 (DATAROW=)

当 IMPORT 过程读取分隔文件时，它会生成一个 DATA 步来导入数据。你可以使用特定于输入数据源的选项和语句来控制结果。

IMPORT 过程生成指定的输出 SAS 数据集，并将导入信息写入 SAS 日志。日志显示由 IMPORT 过程生成的 DATA 步代码。

### PROC IMPORT 语法

IMPORT 过程将外部数据文件导入 SAS 数据集。

```
PROC IMPORT
DATAFILE="filename" | TABLE="tablename"
OUT=<libref.>SAS-data-set<SAS-data-set-options>
<DBMS=identifier>REPLACE>;
```

```
DATAFILE="filename" | "fileref"
```

指定输入 PC 文件、电子表格或分隔外部文件的完整路径和文件名或 fileref。fileref 是与输出文件的物理位置关联的 SAS 名称。要分配 fileref，请使用 FILENAME 语句。

如果你指定的 fileref、完整路径和文件名不包含特殊字符，则可以省略引号。

### 限制

IMPORT 过程不支持 FILENAME 语句的设备类型或访问方法，DISK 除外。例如，IMPORT 过程不支持 TEMP 设备类型，该类型创建临时外部文件。

IMPORT 过程仅在 SAS 支持该数据类型时才能导入数据。SAS 支持数值型和字符型数据，但不支持（例如）二进制对象。如果你想要导入的数据是一种类型



SAS不支持的内容，IMPORT过程可能无法正确导入。在许多情况下，该过程会尽力转换数据。但是，某些类型无法进行转换。

## 交互作用

默认情况下，IMPORT过程将分隔文件读取为变长记录文件。如果您的外部文件具有固定长度格式，请在PROC IMPORT之前使用FILENAME语句，使用RECFM=F和LRECL=选项指定输入文件名。

当使用fileref指定要导入的分隔文件时，逻辑记录长度(LRECL)默认为256，除非您在FILENAME语句中指定LRECL=选项。IMPORT过程支持的最大LRECL值为32,767。

对于分隔文件，将扫描前20行以确定变量属性。您可以使用GUESSINGROWS=语句增加扫描的行数。所有值都作为字符串读取。如果可以将日期和时间格式或数值信息应用于数据值，则类型声明为数值。否则，类型保持为字符。

### OUT=<libref>.SAS数据集

使用一级或二级SAS名称（库名和成员名）标识输出SAS数据集。如果指定的SAS数据集不存在，IMPORT过程将创建它。如果您指定一级名称，默认情况下，IMPORT过程使用USER库（如果已分配）或WORK库（如果未分配USER）。

当还指定VALIDMEMNAME=EXTEND系统选项时，SAS数据集名称可以包含单引号。使用VALIDMEMNAME=扩展了某些SAS成员（例如SAS数据集名称）的命名规则。

如果SAS数据集名称包含国家字符或特殊字符，请使用VALIDMEMNAME=EXTEND系统选项。特殊字符的例外为：/ \ * ? " < > | ; - 。使用VALIDMEMNAME=扩展了某些SAS成员（例如SAS数据集名称）的命名规则。有关更多信息，请参见第15页的“VALIDMEMNAME=系统选项”。

### TABLE="tablename"

指定输入DBMS表的名称。如果名称不包含特殊字符（如问号）、小写字符或空格，可以省略引号。请注意，DBMS表名称可能区分大小写。

**要求** 导入DBMS表时，必须指定DBMS=选项。

### <DBMS=标识符>

指定要导入的数据类型。

以下是Base SAS中包含的常见DBMS标识符：

- CSV — 逗号分隔值。对于带有.CSV扩展名的逗号分隔文件，DBMS=是可选的。
- JMP — JMP文件。使用JMP 7或更高版本。使用DBMS=JMP指定导入JMP文件。JMP变量名称长度可达255个字符。SAS支持导入包含超过32,767个变量的JMP文件。
- TAB — 制表符分隔值。要导入任何其他不以.CSV结尾的分隔文件，请指定DBMS=DLM。

### <REPLACE>

覆盖现有的SAS数据集。如果省略REPLACE，IMPORT过程不会覆盖现有数据集。

相反，请使用带有REPLACE=数据集选项的SAS DATA步骤来替换永久SAS数据集。

### <SAS数据集选项>

指定SAS数据集选项。例如，要为生成的SAS数据集分配密码，可以使用ALTER=、PW=、READ=或WRITE=数据集选项。要仅导入满足指定条件的数据，可以使用WHERE=数据集选项。

- 限制 您无法在导入分隔、逗号分隔或制表符分隔的外部文件时指定数据集选项。

## 示例：导入带有XLSX扩展名的Excel文件

此示例导入Excel文件并创建临时SAS数据集Work.BootSales。

```sas
options validvarname=v7;
proc import datafile='C:\Users\Student1\cert\boots.xlsx'
dbms=xlsx
out=work.bootsales
replace;
sheet=boot;
getnames=yes;
run;
proc contents data=bootsales;
run;
proc print data=bootsales;
run;
```

1. VALIDVARNAME=V7语句强制SAS在将列名转换为变量名时将空格转换为下划线。在SAS Studio中，如果没有VALIDVARNAME=V7语句，Total_Sale中的_（下划线）将不会添加。
2. 指定输入文件。DATAFILE=指定输入文件的路径。DBMS=选项指定要导入的数据类型。导入Excel工作簿时，请指定DBMS=XLSX。REPLACE选项覆盖现有的SAS数据集。OUT=选项标识输出SAS数据集。
3. 使用SHEET选项从Excel工作簿中导入特定工作表。
4. 将GETNAMES=语句设置为YES，以从第一行数据生成变量名。
5. 使用CONTENTS过程显示Work.BootSales数据集的描述部分。

以下内容将打印到SAS日志。SAS日志指出导入成功。它还指出变量名已从Total Sale（两个单词之间带有空格）更改为Total_Sale。SAS将空格转换为下划线（_）。

## 日志4.1 SAS日志

```sas
75 options validvarname=v7;
76 proc import datafile='C:\Users\Student1\cert\boots.xlsx'
77 dbms=xlsx
78 out=work.bootsales replace;
79 sheet=boot;
80 getnames=yes;
81 run;

NOTE: Variable Name Change. Total Sale -> Total_Sale
NOTE: The import data set has 10 observations and 3 variables.
NOTE: WORK.BOOTSALES data set was successfully created.
```

## 输出4.1 PROC CONTENTS描述部分（部分输出）

| # | 变量 | 类型 | 长度 | 格式 | 输入格式 | 标签 |
|---|---|---|---|---|---|---|
| 2 | City | Char | 11 | $11. | $11. | City |
| 1 | Region | Char | 25 | $25. | $25. | Region |
| 3 | Total_Sale | Num | 8 | DOLLAR15.2 | | Total Sale |

## 输出4.2 Work.BootSales数据集的PROC PRINT输出

| 观测数 | Region | City | Total_Sale |
|---|---|---|---|
| 1 | 非洲 | 阿迪斯亚贝巴 | $191,821.00 |
| 2 | 亚洲 | 曼谷 | $9,576.00 |
| 3 | 加拿大 | 卡尔加里 | $63,280.00 |
| 4 | 中美洲/加勒比海 | 金斯顿 | $393,376.00 |
| 5 | 东欧 | 布达佩斯 | $317,515.00 |
| 6 | 中东 | 霍巴尔 | $44,658.00 |
| 7 | 太平洋 | 奥克兰 | $97,919.00 |
| 8 | 南美洲 | 波哥大 | $35,805.00 |
| 9 | 美国 | 芝加哥 | $305,061.00 |
| 10 | 西欧 | 哥本哈根 | $4,657.00 |

有关在SAS中读取Microsoft Excel文件的替代方法，请参见第47页的“使用XLSX引擎读取Microsoft Excel数据”。

## 示例：导入带有TXT扩展名的分隔文件

此示例导入分隔的外部文件并创建临时SAS数据集Work.My.Data。分隔符是与符号（&）。

```sas
options validvarname=v7;
proc import datafile='C:\Users\Student1\cert\delimiter.txt' /* 11 */;
dbms=dlm /* 12 */;
out=mydata
replace;
delimiter='&';
getnames=yes;
run;
proc print data=mydata;
run;
```

1. 指定输入文件。DATAFILE=指定输入文件的路径。DBMS=选项指定要导入的数据类型。如果分隔符不是TAB或CSV以外的字符，则DBMS=选项为DLM。REPLACE选项覆盖现有的SAS数据集。OUT=选项标识输出SAS数据集。
2. 为DELIMITER语句指定与符号（&）。
3. 将GETNAMES=语句设置为YES，以从第一行数据生成变量名。

## 输出4.3 PROC PRINT输出：Work.MyData数据集

| 观测数 | 区域 | 州 | 月份 | 费用 | 收入 |
|---|---|---|---|---|---|
| 1 | 南部 | GA | JAN2001 | 2000 | 8000 |
| 2 | 南部 | GA | FEB2001 | 1200 | 6000 |
| 3 | 南部 | FL | FEB2001 | 8500 | 11000 |
| 4 | 北部 | NY | FEB2001 | 3000 | 4000 |
| 5 | 北部 | NY | MAR2001 | 6000 | 5000 |
| 6 | 南部 | FL | MAR2001 | 9800 | 13500 |
| 7 | 北部 | MA | MAR2001 | 1500 | 1000 |

## 示例：导入带有TXT扩展名的空格分隔文件

此示例导入空格分隔文件并创建名为Work.States的临时SAS数据集。

以下输入数据说明了在希望避免按单词之间的空格分隔值时，将值括在引号中的情况。

```
Region State Capital Bird
South Georgia Atlanta 'Brown Thrasher'
South 'North Carolina' Raleigh Cardinal
North Connecticut Hartford Robin
West Washington Olympia 'American Goldfinch'
Midwest Illinois Springfield Cardinal
```

您可以提交以下代码来导入文件。

```sas
options validvarname=v7;
filename stddata 'C:\\Users\\Student1\\cert\\state_data.txt' lrecl=100; /* 11 */
proc import datafile=stddata /* 12 */
dbms=dlm
out=states
replace;
delimiter=' '; /* 13 */
getnames=yes;
run;
proc print data=states;
```



run;

- 1. 指定文件引用和文件位置。如果文件具有固定长度格式，请指定 LRECL= 系统选项。LRECL= 系统选项指定读取外部文件时使用的默认逻辑记录长度。

- 2. 指定输入文件，并指定其为分隔文件。DBMS= 选项指定要导入的数据类型。如果分隔符类型是 TAB 或 CSV 以外的字符，则 DBMS= 选项为 DLM。REPLACE 选项会覆盖现有的 SAS 数据集。OUT= 选项标识输出 SAS 数据集。

- 3. 为 DELIMITER 语句指定空值。将 GETNAMES= 语句设置为 YES，以从第一行数据生成变量名。

### 输出 4.4 PROC PRINT 输出：Work.States 数据集

| 观察数 | 地区 | 州 | 首府 | 鸟 |
|---|---|---|---|---|
| 1 | 南部 | 乔治亚 | 亚特兰大 | 棕色画眉鸟 |
| 2 | 南部 | 北卡罗来纳 | 罗利 | 红雀 |
| 3 | 北部 | 康涅狄格 | 哈特福德 | 知更鸟 |
| 4 | 西部 | 华盛顿 | 奥林匹亚 | 美洲金翅雀 |
| 5 | 中西部 | 伊利诺伊 | 斯普林菲尔德 | 红雀 |

### 示例：导入带有 CSV 扩展名的逗号分隔文件

本示例导入一个逗号分隔文件，并创建临时 SAS 数据集 Work.Shoes。Boot.csv 是一个逗号分隔值文件，属于分隔文本文件，并使用逗号分隔值。

```
options validvarname=v7;
proc import datafile='C:\\Users\\Student1\\cert\\boot.csv' /* 11 */
    dbms=csv
    out=shoes
    replace
    getnames=no; /* 12 */
run;
proc print data=work.shoes;
run;
```

- 1. 指定输入文件。DATAFILE= 指定输入数据文件，OUT= 指定输出数据集。DBMS= 指定要导入的数据类型。如果文件类型是 CSV，则 DBMS= 选项为 CSV。REPLACE 选项会覆盖现有的 SAS 数据集。

- 2. 将 GETNAMES= 语句设置为 NO，以不将第一行数据用作变量名。

### 输出 4.5 PROC PRINT 输出：Work.Shoes 数据集

| 观察数 | VAR1 | VAR2 | VAR3 | VAR4 | VAR5 | VAR6 | VAR7 |
|---|---|---|---|---|---|---|---|
| 1 | 非洲 | Boot | 亚的斯亚贝巴 | 12 | 29761 | 191821 | 769 |
| 2 | 亚洲 | Boot | 曼谷 | 1 | 1996 | 9576 | 80 |
| 3 | 加拿大 | Boot | 卡尔加里 | 8 | 17720 | 63280 | 472 |
| 4 | 中美洲/加勒比海 | Boot | 金斯敦 | 33 | 102372 | 393376 | 4454 |
| 5 | 东欧 | Boot | 布达佩斯 | 22 | 74102 | 317515 | 3341 |
| 6 | 中东 | Boot | 阿尔科巴 | 10 | 15062 | 44658 | 765 |
| 7 | 太平洋 | Boot | 奥克兰 | 12 | 20141 | 97919 | 962 |
| 8 | 南美洲 | Boot | 波哥大 | 19 | 15312 | 35805 | 1229 |
| 9 | 美国 | Boot | 芝加哥 | 16 | 82483 | 305061 | 3735 |
| 10 | 西欧 | Boot | 哥本哈根 | 2 | 1663 | 4657 | 129 |

### 示例：导入制表符分隔文件

本示例导入一个制表符分隔文件，并创建临时 SAS 数据集 Work.Class。

```
proc import datafile='C:\\Users\\Student1\\cert\\class.txt' /* ... */;
   dbms=tab
   out=class
   replace;
   delimiter='09'x; /* ... */;
run;
proc print data=class;
run;
```

- 1 指定输入文件。DATAFILE= 指定输入数据文件，OUT= 指定输出数据集。DBMS= 指定要导入的数据类型。如果文件类型是 TXT，则 DBMS= 选项为 TAB。REPLACE 选项会覆盖现有的 SAS 数据集。GETNAMES= 语句默认值为 YES。

- 2 指定分隔符。在 ASCII 平台上，制表符的十六进制表示为 '09'x。在 EBCDIC 平台上，制表符的十六进制表示为 '05'x。

### 输出 4.6 PROC PRINT 输出：Work.Class

| 观察数 | 姓名 | 性别 | 年龄 |
|---|---|---|---|
| 1 | Louise | 女 | 12 |
| 2 | James | 男 | 12 |
| 3 | John | 男 | 12 |
| 4 | Robert | 男 | 12 |
| 5 | Alice | 女 | 13 |
| 6 | Barbara | 女 | 13 |
| 7 | Jeffery | 男 | 13 |
| 8 | Carol | 女 | 14 |
| 9 | Judy | 女 | 14 |
| 10 | Alfred | 男 | 14 |
| 11 | Henry | 男 | 14 |
| 12 | Janet | 女 | 15 |
| 13 | Mary | 女 | 15 |
| 14 | Ronald | 男 | 15 |
| 15 | William | 男 | 15 |
| 16 | Philip | 男 | 16 |

## 读取和验证数据

### 验证读取数据的代码

在读取完整的外部文件之前，可以通过限制 SAS 读取的观察数来验证读取数据的代码。可以在 IMPORT 过程之前使用带有 OBS= 选项的 OPTIONS 语句，以限制 SAS 从外部文件读取的观察数。

下面的程序读取 PROC IMPORT 引用的外部数据文件中的前五条记录。

```
options obs=5;
proc import datafile="C:\Users\Student1\cert\boot.csv"
    dbms=csv
    out=shoes
    replace;
    getnames=no;
run;
```

### 检查 DATA 步处理

PROC IMPORT 运行 DATA 步以读取数据后，日志中的消息会验证数据是否已正确读取。日志中的注释指示以下内容：

- 从 infile 'C:\Users\Student1\cert\boot.csv' 读取了五条记录
- 创建了包含五个观察数和七个变量的 SAS 数据集 work.shoes

### 日志 4.2 SAS 日志

```
NOTE: The infile 'C:\Users\Student1\cert\boot.csv' is:
      Filename=C:\Users\Student1\cert\boot.csv,
      RECFM=V,LRECL=32767,File Size (bytes)=657,
      Last Modified=25Jun2018:13:37:49,
      Create Time=25Jun2018:13:37:49

NOTE: 5 records were read from the infile
      'C:\Users\Student1\cert\boot.csv'.
      The minimum record length was 51.
      The maximum record length was 81.
      The data set WORK.SHOES has 5 observations and 7
      variables.

NOTE: DATA statement used (Total process time):
      real time           0.01 seconds
      cpu time            0.00 seconds

5 rows created in WORK.SHOES from
C:\Users\Student1\cert\boot.csv.

NOTE: WORK.SHOES data set was successfully created.

NOTE: The data set WORK.SHOES has 5 observations and 7
      variables.

NOTE: PROCEDURE IMPORT used (Total process time):
      real time           0.05 seconds
      cpu time            0.04 seconds
```

### 打印数据集

日志中的消息似乎表明 PROC IMPORT 步骤已正确访问外部数据文件。但在读取整个外部数据文件之前，查看新数据集中的五个观察数是个好主意。系统选项 OBS=5 仍然生效，因此无需再次指定。可以提交 PROC PRINT 步骤以查看数据。

当省略库引用时，数据集会分配到默认 Work 库。该示例将 Shoes 数据集存储在临时库 Work 中。

以下 PROC PRINT 步骤打印 Work.Shoes 数据集。

```
proc print data=work.shoes;
run;
```

PROC PRINT 输出表明，Work.Shoes 数据集中的变量在前五条记录中已正确读取。

### 图 4.2 PROC Print 输出

| 观察数 | VAR1 | VAR2 | VAR3 | VAR4 | VAR5 | VAR6 | VAR7 |
|---|---|---|---|---|---|---|---|
| 1 | 非洲 | Boot | 亚的斯亚贝巴 | 12 | 29761 | 191821 | 769 |
| 2 | 亚洲 | Boot | 曼谷 | 1 | 1996 | 9576 | 80 |
| 3 | 加拿大 | Boot | 卡尔加里 | 8 | 17720 | 63280 | 472 |
| 4 | 中美洲/加勒比海 | Boot | 金斯敦 | 33 | 102372 | 393376 | 4454 |
| 5 | 东欧 | Boot | 布达佩斯 | 22 | 74102 | 317515 | 3341 |

### 读取整个外部文件

要修改 PROC 步骤以读取整个外部文件，请将 OBS= 系统选项恢复为默认值。为此，请设置 OBS=MAX，然后重新提交程序。

```
options obs=max;
proc import datafile="C:\\Users\\Student1\\cert\\boot.csv"
    dbms=csv
    out=shoes
    replace;
    getnames=no;
run;
```

注意：SAS Studio 在每次代码提交前都会将 OBS=MAX 设置为默认值。

## 在 DATA 步中使用导入的数据

### 使用 DATA 语句命名数据集

DATA 语句指示 DATA 步的开始，并命名要创建的 SAS 数据集。

```
Syntax, DATA statement:
DATA SAS-data-set-1 <...SAS-data-set-n>;
SAS-data-set names (in the format libref.filename) the data set or data sets to be created.
```

请记住，永久 SAS 数据集名是两级名称。例如，两级名称 Clinic.Admit 指定数据集 Admit 存储在 libref Clinic 已分配到的永久 SAS 库中。

### 使用 SET 语句指定导入的数据

SET 语句指定要用作 DATA 步输入数据的 SAS 数据集。使用 PROC IMPORT 导入外部数据时，请使用 OUT= 选项指定输出数据集的名称。使用由 OUT= 选项指定的库名和数据集名作为 SET 语句的 SAS 数据集值。





## SET 语句语法

### 读取单个数据集的 DATA 步骤语法

```
DATA SAS-data-set;
   SET SAS-data-set;
   <more SAS statements;>
RUN;
```

- DATA 语句中的 SAS-data-set 是要创建的 SAS 数据集的名称。
- SET 语句中的 SAS-data-set 是要读取的 SAS 数据集的名称。

## 示例：使用 SET 语句指定导入的数据

在此示例中，DATA 语句指示 SAS 将新数据集命名为 Boots，并将其存储在临时库 Work 中。DATA 步骤中的 SET 语句指定 IMPORT 过程的输出数据集。您可以在 DATA 步骤中使用多个语句根据需要对数据进行子集化。在此示例中，WHERE 语句与 VAR1 一起使用，仅包含 VAR1 为 South America 或 Canada 的观察值。

```
proc import datafile="C:\\certdata\\boot.csv"
   out=shoes
   dbms=csv
   replace;
   getnames=no;
run;

data boots;
   set shoes;
   where var1='South America' OR var1='Canada';
run;
```

## 输出 4.7 使用 SET 语句的 DATA 步骤结果

| Obs | VAR1 | VAR2 | VAR3 | VAR4 | VAR5 | VAR6 | VAR7 |
|---|---|---|---|---|---|---|---|
| 1 | 加拿大 | 靴子 | 卡尔加里 | 8 | 17720 | 63280 | 472 |
| 2 | 南美洲 | 靴子 | 波哥大 | 19 | 15312 | 35805 | 1229 |

## 读取单个 SAS 数据集以创建另一个

## 示例：读取 SAS 数据集

数据集 Cert.Admit 包含诊所中患者的健康信息、活动水平、身高和体重。假设您想创建数据的一个子集。具体来说，您想创建一个小数据集，包含该组中所有年龄超过 50 岁的男性的数据。

要创建数据集，您必须首先引用存储 Cert.Admit 的库。然后，您必须指定要存储 Males 数据集的库名称。最后，向 DATA 步骤添加语句以读取数据并创建新数据集。

下面的 DATA 步骤将现有数据集 Cert.Admit 中的所有观察值和变量读入新数据集 Males。DATA 语句创建永久 SAS 数据集 Males，该数据集存储在 SAS 库 Men50 中。SET 语句读取永久 SAS 数据集 Cert.Admit 并使用 WHERE 语句对数据进行子集化。新数据集 Males 包含 Cert.Admit 中所有年龄超过 50 岁的男性。

```
libname cert 'C:\Users\Student1\cert\';
libname Men50 'C:\Users\Student1\cert\Men50';
data Men50.males;
   set cert.admit;
   where sex='M' and age>50;
run;
```

当您提交此 DATA 步骤时，日志中会出现以下消息，确认已创建新数据集：

## 日志 4.3 SAS 日志输出

```
69205  data Men50.males;
69206  set cert.admit;
69207  where sex='M' and age>50;
69208  run;

NOTE: There were 3 observations read from the data set
      CERT.ADMIT.
WHERE sex='M' and (age>50);
NOTE: The data set Men50.MALES has 3 observations and 9
      variables.
```

您可以向此示例添加 PROC PRINT 语句以查看 Men50.Males 的输出。

```
proc print data=Men50.males;
   title 'Men Over 50';
run;
```

## 输出 4.8 数据集 Males 的 PROC PRINT 输出

| Obs | ID | Name | Sex | Age | Date | Height | Weight | ActLevel | Fee |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 2539 | LaMance, K | 男 | 51 | 08/14/17 | 71 | 158 | 低 | 124.80 |
| 2 | 2579 | Underwood, K | 男 | 60 | 08/14/17 | 71 | 191 | 低 | 149.75 |
| 3 | 2595 | Warren, C | 男 | 54 | 08/17/17 | 71 | 183 | 中 | 149.75 |

## 指定 DROP= 和 KEEP= 数据集选项

您可以在任何命名 SAS 数据集的地方指定 DROP= 和 KEEP= 数据集选项。您可以在 DATA 语句或 SET 语句中指定 DROP= 和 KEEP=。这取决于您是要从输出数据集还是源数据集中删除变量：

- 如果您从不引用某些变量且不希望它们出现在新数据集中，请在 SET 语句中使用 DROP= 选项。

在下面所示的 DATA 步骤中，SET 语句中的 DROP= 或 KEEP= 选项防止读取变量 Triglyc 和 Uric。这些变量不会出现在 Cert.Drug1h 数据集中，并且 DATA 步骤无法使用它们。

- 如果您确实需要引用原始数据集中的变量（例如，在子集化 IF 语句中），您可以在 DATA 语句的 DROP= 或 KEEP= 选项中指定该变量。否则，引用该变量的语句将为该变量使用缺失值。

此 DATA 步骤使用变量 Placebo 来选择观察值。要从新数据集中删除 Placebo，DROP= 选项必须出现在 DATA 语句中。

当在 DATA 语句中使用时，DROP= 选项仅从新数据集中删除变量。但是，它们仍然从原始数据集中读取，并在 DATA 步骤中可用。

```
data cert.drugh(drop=placebo);
   set cert.cltrials(drop=triglyc uric);
   if placebo='YES';
run;
proc print data=cert.drugh1;
run;
```

## 输出 4.9 Cert.Drug1h 的 PROC PRINT 输出

| Obs | TestDate | Name | Sex | Cholesterol |
|---|---|---|---|---|
| 1 | 09AUG2000 | Johnson, R | 女 | 200 |
| 2 | 01AUG2000 | LaMance, K | 男 | 250 |
| 3 | 22MAY2000 | Nunelly, A | 女 | 210 |
| 4 | 22MAY2000 | Cameron, L | 男 | 198 |

## 使用 XLSX 引擎读取 Microsoft Excel 数据

## 与 Microsoft Excel 一起运行 SAS

本节中的示例基于在 Microsoft Windows 64 位上运行 Microsoft Office 2016 64 位的 SAS 9.4 64 位。

此配置不需要 SAS/ACCESS PC Files Server。如果 SAS 在 UNIX 环境中运行并需要访问 Microsoft Windows 上的 Excel 文件，则必须获得 SAS/ACCESS PC Files Server 的许可。

## 读取 Excel 数据的步骤

要读取 Excel 工作簿文件，SAS 必须在 DATA 步骤中接收以下信息：

- 用于引用要读取的 Excel 工作簿的 libref
- 要读取的 Excel 工作表的名称

下表概述了读取 Excel 数据并从 Excel 工作表创建 SAS 数据集的程序中使用的基本语句。PROC CONTENTS 和 PROC PRINT 语句不是读取数据和创建 SAS 数据集的要求。但是，这些语句有助于确认您的 Excel 数据已成功读入 SAS。

## 表 4.1 将 Excel 数据读入 SAS 数据集的基本步骤

| Task | Statement | Example |
|---|---|---|
| 引用 Excel 工作簿文件 | SAS/ACCESS LIBNAME 语句 | LIBNAME cert<br>libname cert xlsx<br>'C:\Users\Student1\cert\exercise.xlsx'; |
| 写出 SAS 库的内容 | PROC CONTENTS | proc contents data=cert._all_; |
| 执行 PROC CONTENTS 语句 | RUN 语句 | run; |
| 命名并创建新 SAS 数据集 | DATA 语句 | data work.stress; |
| 读取 Excel 工作表（作为新 SAS 数据集的输入数据） | SET 语句 | set cert.ActLevel; |
| 执行 DATA 步骤 | RUN 语句 | run; |
| 查看特定数据集的内容 | PROC PRINT | proc print data=stress; |
| 执行 PROC PRINT 语句 | RUN 语句 | run; |

以下是为 Excel 工作簿分配 libref 的语法。

## LIBNAME 语句

要为数据库分配 libref，请使用 LIBNAME 语句。SAS/ACCESS LIBNAME 语句将 SAS libref 与数据库、架构、服务器或一组表和视图相关联。

### SAS/ACCESS LIBNAME 语句语法：

```
LIBNAME <libref>XLSX <physical-path-and-filename.xlsx><options>;
```

- libref 是您与 Excel 工作簿关联的名称。

- XLSX 是 XLSX 文件格式的 SAS LIBNAME 引擎名称。SAS/ACCESS LIBNAME 语句将 libref 与 XLSX 引擎相关联，该引擎支持连接到 Microsoft Excel 2007、2010 及更高版本的文件。

重要：引擎名称 XLSX 是必需的。

读取 Excel 数据时，XLSX 引擎读取混合数据（包含数值和字符值的列）并将其转换为字符数据值。

XLSX 引擎仅允许按顺序读取数据。它不支持随机访问。因此，它不支持某些需要随机访问的任务，例如 RANK 过程，该过程需要以随机顺序读取行。

- 'physical-path-and-filename.xlsx' 是 Excel 工作簿的物理位置。

示例：

```
libname results XLSX 'C:\Users\Student1\cert\exercise.xlsx';
```

注意：XLSX 引擎要求 physical-path-and-filename.xlsx 加引号。

## 引用 Excel 工作簿

### 概述

此示例使用与上一节中原始数据场景类似的数据。数据显示在健康诊所对患者进行的运动压力测试的读数。

压力测试数据位于名为 exercise.xlsx 的 Excel 工作簿中（如下所示），该文件存储在 C:\Users\Student1\cert\ 位置。





## 图 4.3 Excel 工作簿

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_57_0.png)

在上面的示例工作表中，日期列在 Excel 中定义为日期。如果你右键单击单元格并选择“设置单元格格式”，则单元格的类别为日期。SAS 读取此数据，就像它在 Excel 中存储的一样。如果日期在 Excel 中存储为文本，则 SAS 会将其读取为字符串。

要读取此工作簿，请创建一个指向工作簿位置的库引用：

```
libname certx1 XLSX 'C:\Users\Student1\cert\exercise.xlsx';
```

SAS/ACCESS LIBNAME 语句创建了库引用 Certx1，它指向 Excel 工作簿 exercise.xlsx。该工作簿包含两个工作表，Tests 和 Adv，现在作为数据集可在新的 SAS 库（Results）中使用。

## 在 DATA 步骤中引用 Excel 工作簿

### SET 语句

使用 SET 语句指定要读取的 Excel 文件中的哪个工作表。

```
data work.stress;
   set certx1.ActivityLevels;

run;
```

在此示例中，DATA 语句指示 SAS 将新数据集命名为 Stress，并将其存储在临时库 Work 中。SET 语句指定库引用（对 Excel 文件的引用）和工作表名称作为输入数据。

你可以在 DATA 步骤中使用多个语句来根据需要对数据进行子集化。在此示例中，WHERE 语句与变量一起使用，仅包含活动水平为 HIGH 的参与者。

```
data work.stress;
   set certx1.ActivityLevels;
   where ActLevel='HIGH';

run;
```

下图以表格形式显示了此 DATA 步骤的输出。

## 图 4.4 DATA 步骤输出

| | ID | 姓名 | 性别 | 年龄 | 身高 | 体重 | 活动水平 |
|---|---|---|---|---|---|---|---|
| 1 | 2458 | Murray, W | M | 27 | 72 | 168 | HIGH |
| 2 | 2462 | Almers, C | F | 34 | 66 | 152 | HIGH |
| 3 | 2544 | Jones, M | M | 29 | 76 | 193 | HIGH |
| 4 | 2571 | Nunnelly, A | F | 44 | 66 | 140 | HIGH |
| 5 | 2575 | Quigley, M | F | 40 | 69 | 163 | HIGH |
| 6 | 2586 | Derber, M | M | 25 | 75 | 188 | HIGH |
| 7 | 2589 | Wilcox, E | F | 41 | 67 | 141 | HIGH |

## 名称文字（name literal）

SAS/ACCESS LIBNAME 语句创建了一个永久库 Certx1，它是工作簿文件及其位置的库引用。新库包含两个 SAS 数据集，用于访问 Excel 工作表中的数据。

仅当工作表名称包含特殊字符或空格时，XLSX 引擎才需要名称文字。默认情况下，SAS 不允许 SAS 数据集名称中包含特殊字符。SAS _名称文字_ 是一个名称标记，表示为带引号的字符串，后跟大写或小写字母 n。名称文字告诉 SAS 允许数据集名称中包含特殊字符 ($)。

以下示例说明如何使用名称文字读取 Excel 工作表。在引号中指定工作表名称，并在名称后跟一个 n。此语法告诉 SAS，数据集名称中包含特殊字符或空格。

```
libname certx1 xlsx 'C:\Users\Student1\cert\stock.xlsx';
data work.bstock;
set certx1.'boots stock'n;
run;
```

## 将 Excel 工作表作为 SAS 数据集打印

在使用 DATA 步骤读取 Excel 数据并创建 SAS 数据集后，可以使用 PROC PRINT 生成显示数据集值的报告。在以下示例中，PROC PRINT 语句显示新数据集 Work.Bstock 的所有数据值。

```
libname certx1 xlsx 'C:\Users\Student1\cert\stock.xlsx';
data work.bstock;
set certx1.'boots stock'n;
run;
proc print data=work.bstock;
run;
```

## 输出 4.10 Work.BStock 的 PROC PRINT 输出

| 观察 | 地区 | 项目 | 城市 | 库存 |
|---|---|---|---|---|
| 1 | Eastern Europe | Boot | Budapest | 22 |
| 2 | Middle East | Boot | Al-Khobar | 10 |
| 3 | Pacific | Boot | Auckland | 12 |

在以下示例中，PROC PRINT 语句引用工作表 Boot Sales，并打印由 SAS/ACCESS LIBNAME 语句引用的 Excel 工作表的内容。

```
libname certx1 xlsx 'C:\Users\Student1\cert\stock.xlsx';
proc print data=certx1.'boots stock'n;
run;
```

## 输出 4.11 使用名称文字的 PROC PRINT 输出

| 观察 | 地区 | 项目 | 城市 | 库存 |
|---|---|---|---|---|
| 1 | Eastern Europe | Boot | Budapest | 22 |
| 2 | Middle East | Boot | Al-Khobar | 10 |
| 3 | Pacific | Boot | Auckland | 12 |

## 创建 Excel 工作表

除了读取 Microsoft Excel 数据外，SAS 还可以从 SAS 数据集创建 Excel 工作表。

- 如果 Excel 工作簿不存在，SAS 将创建它。
- 如果工作簿中的 Excel 工作表不存在，SAS 将创建它。
- 如果 Excel 工作簿和工作表已存在，则 SAS 将覆盖现有的 Excel 工作簿和工作表。

在以下示例中，你使用 SAS/ACCESS LIBNAME 语句和 DATA 步骤来创建 Excel 工作表。SAS/ACCESS LIBNAME 语句指定新 Excel 文件的名称为 newExcel.xlsx。DATA 步骤读取 Cert.Stress，然后在 newExcel.xlsx 工作簿中创建 Excel 工作表 HighStress。

```
libname excelout xlsx 'C:\Users\Student1\Cert\newExcel.xlsx';
data excelout.HighStress;
   set cert.stress;
run;
```

## 输出 4.12 Excelout.HighStress 工作表

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_61_0.png)

## 显式写入观测值

要覆盖 DATA 步骤将观测值写入输出的默认方式，可以在 DATA 步骤中使用 OUTPUT 语句。在 DATA 步骤中放置显式 OUTPUT 语句将覆盖 DATA 步骤末尾的隐式输出。仅在执行显式 OUTPUT 语句时，观测值才会添加到数据集中。

语法，OUTPUT 语句：

```
OUTPUT <SAS-data-set(s)>;
```

SAS-data-set(s) 指定将观测值写入的数据集或数据集。OUTPUT 语句中指定的所有数据集名称也必须出现在 DATA 语句中。

在不跟随数据集名称的情况下使用 OUTPUT 语句会导致当前观测值写入 DATA 语句中指定的所有数据集。

使用 OUTPUT 语句后，你的程序现在将单个观测值写入输出——观测值 5。有关子集 IF 语句的更多信息，请参见第 151 页中的“使用子集 IF 语句”。

```
data work.usa;
set cert.usa(keep=manager wagerate);
if _n_=5 then output;
run;
proc print data=work.usa5;
run;
```

## 图 4.5 单个观测值

| 观察 | 部门 | 工资类别 | 工资率 | 经理 | 作业类型 |
|---|---|---|---|---|---|
| 1 | ADM20 | S | 4522.5 | Coxe | 240 |

假设你的 DATA 语句包含两个数据集名称，并且你包含一个仅引用其中一个数据集的 OUTPUT 语句。DATA 步骤会创建两个数据集，但 OUTPUT 语句中指定的数据集包含输出。例如，下面的程序创建两个临时数据集，Empty 和 Full。此 DATA 步骤的结果是创建了数据集 Empty 但不包含任何观测值，而数据集 Full 包含 Cert.Usa 中的所有观测值。

```
data empty full;
set cert.usa;
output full;
run;
```

## 章节测验

为每个问题选择最佳答案。使用附录中的答案键检查你的答案。

- 1. 哪个 SAS 语句将文件引用 Crime 与原始数据文件 C:\States\Data\crime.dat 关联？
- a. filename crime 'c:\states\data\crime.dat';
- b. filename crime c:\states\data\crime.dat;
- c. fileref crime 'c:\states\data\crime.dat';
- d. filename 'c:\states\data\crime' crime.dat;

- 2. PROC IMPORT 默认读取哪种类型的分隔文件？
- a. 逻辑记录长度文件
- b. 可变记录长度文件
- c. 固定记录长度文件
- d. 非逻辑记录长度文件

3. 哪个程序正确地仅从外部文件导入前七个观测值？

- a. 
```
options obs=7;
proc import data="C:\users\test.txt"
out=exam
dbms=dlm
replace;
run;
proc print data=exam;
run;
```
- b. 
```
proc import datafile="C:\users\test.txt"
out=exam
dbms=dlm
replace;
options obs=7;
run;
proc print data=exam;
run;
```
- c. 
```
proc import datafile="C:\users\test.txt"
out=exam
dbms=dlm
replace;
run;
proc print data=exam (obs=7);
run;
```
- d. 
```
proc import datafile="C:\users\test.txt"
out=exam
dbms=dlm
replace;
run;
proc print data=exam;
options obs=7;
run;
```

4. SAS 在 DATA 步骤中读取 Excel 工作簿文件需要以下哪些信息？

- a. 用于引用要读取的 Excel 工作簿的库引用
- b. 新 SAS 数据集的名称和位置（使用另一个库引用）
- c. 要读取的 Excel 工作表的名称
- d. 以上全部

5. 如果要让 PROC IMPORT 从输入文件第一行的数据值生成 SAS 变量名，应该使用哪个语句？

- a. getnames=no;
- b. datarow=1;
- c. guessingrows=1;





d. getnames=yes;

### 6. 以下哪项引用了完全限定的单个外部文件?

```
filename workbook 'C:\certdata\class1.csv';
proc import datafile=workbook.class
dbms=csv
out=class1
replace
getnames=yes;
run;
```

```
filename workbook 'C:\certdata\workbook.txt';
proc import datafile=workbook
dbms=dlm
out=workbook
replace
getnames=yes;
run;
```

```
filename workbook 'C:\certdata\workbook.txt';
proc import datafile=class01
dbms=dlm
out=class01work
replace
getnames=yes;
run;
```

- d. 以上全部。

### 7. SAS/ACCESS LIBNAME 语句引用什么?

- a. SAS 库
- b. 制表符分隔的文本文件
- c. Microsoft Excel 工作簿
- d. 逗号分隔的文件

### 8. 可以使用 PROC IMPORT 导入哪种分隔输入文件?

```
Name######Gender######Age
Joyce######F######6111
Thomas######M######6111
Jane######F######4412
Louise######F######2412
James######M######4412
John######M######4412
Robert######M######6112
Alice######F######2413
```

```
"Africa", "Boot", "Addis Ababa", "12", "$29,761", "$191,821", "$769"
"Asia", "Boot", "Bangkok", "1", "$1,996", "$9,576", "$80"
"Canada", "Boot", "Calgary", "8", "$17,720", "$63,280", "$472"
"Eastern Europe", "Boot", "Budapest", "22", "$74,102", "$317,515", "$3,341"
"Middle East", "Boot", "Al-Khobar", "10", "$15,062", "$44,658", "$765"
"Pacific", "Boot", "Auckland", "12", "$20,141", "$97,919", "$962"
"South America", "Boot", "Bogota", "19", "$15,312", "$35,805", "$1,229"
"United States", "Boot", "Chicago", "16", "$82,483", "$305,061", "$3,735"
"Western Europe", "Boot", "Copenhagen", "2", "$1,663", "$4,657", "$129"
```

| 地区 | 州 | 首府 | 鸟 |
|---|---|---|---|
| 南部 | 佐治亚州 | 亚特兰大 | '棕色画眉鸟' |
| 南部 | 北卡罗来纳州 | 罗利 | 红雀 |
| 北部 | 康涅狄格州 | 哈特福德 | 知更鸟 |
| 西部 | 华盛顿州 | 奥林匹亚 | '美国金翅雀' |
| 中西部 | 伊利诺伊州 | 斯普林菲尔德 | 红雀 |

- d. 以上全部

### 9. 要覆盖 DATA 步将观测值写入输出的默认行为，在 DATA 步中应使用什么?

- a. DROP= 和 KEEP= 数据集选项
- b. OUTPUT 语句
- c. OUT= 选项
- d. BY 语句

# 第 5 章 识别和纠正 SAS 语言错误

- 错误消息 ........................ 59
- 错误类型 ....................... 59
- 语法错误 ......................... 59
- 示例：语法错误消息 ........ 60
- 纠正常见错误 .............. 61
- 错误纠正基础 ........ 61
- 重新提交修订后的程序 ........ 61
- 逻辑错误基础 ............ 63
- PUT 语句 ......................... 65
- 缺少 RUN 语句 ................. 67
- 缺少分号 ..................... 68
- 纠正错误：缺少分号 ... 69
- 引号不匹配 ............ 69
- 在 Windows 操作环境中纠正错误 ... 69
- 在 UNIX 环境中纠正错误 ... 70
- 在 z/OS 操作环境中纠正错误 ... 70
- 语义错误：无效选项 ........ 71
- 纠正错误：无效选项 ........ 71
- 章节测验 .......................... 72

### 错误消息

### 错误类型

SAS 可以检测多种类型的错误。以下是两种常见错误：

- 当程序语句不符合 SAS 语言规则时发生的语法错误
- 当您指定的语言元素对特定用途无效时发生的语义错误

### 语法错误

当您提交程序时，SAS 会扫描每条语句中的语法错误，然后执行该步骤（如果未发现语法错误）。SAS 随后转到下一步并重复该过程。语法错误（例如拼写错误的关键字）通常会阻止 SAS 执行发生错误的步骤。

程序执行完毕后，会将注释写入 SAS 日志。当提交包含错误的程序时，有关错误的消息会出现在 SAS 日志中。SAS 的操作如下：

- 显示单词 ERROR
- 标识错误的可能位置
- 给出错误的解释

### 示例：语法错误消息

以下程序包含一个语法错误：

```
data work.admitfee;        /* 81 */
   set cert.admit;
run;

proc prin data=work.admitfee;   /* 82 */
   var id name actlevel fee;   /* 83 */
run;
```

- 1. DATA 步从 Cert.Admit 数据集创建一个名为 Work.Admitfee 的新 SAS 数据集。
- 2. PROC PRINT 中的 SAS 关键字 PRINT 拼写错误。因此，PROC 步骤失败。
- 3. VAR 语句仅打印以下变量的值：ID、Name、ActLevel 和 Fee。

当提交程序时，SAS 日志中的消息指示未找到过程 PRIN，并且 SAS 因错误而停止处理 PROC 步骤。PRINT 过程未生成任何输出，因为第二步未能执行。

以下是对日志的解释。

- ERROR 关键字是错误的通知。
- SAS 日志中的 PRIN 关键字是语句中错误的可能位置。
- 未找到错误解释。

### 日志 5.1 SAS 日志

```
265  proc prin data=work.admitfee;
     ERROR: Procedure PRIN not found.
268    var id name actlevel fee;
267  run;
NOTE: The SAS System stopped processing this step because of errors.
```

当您在结果查看器中查看结果时，语句或数据中的错误可能不明显。每次提交 SAS 程序时，请查看 SAS 日志中的消息。

除了纠正拼写错误外，您可能还需要解决其他常见语法错误，例如：

- 缺少 RUN 语句
- 缺少分号
- 引号不匹配

您可能还需要纠正诸如下面的语义错误：

- 无效选项

### 纠正常见错误

### 错误纠正基础

要纠正简单错误（例如此处的拼写错误），请键入覆盖错误文本、删除文本或插入文本。在以下程序中，已纠正 PROC 步骤中 PRINT 的错误拼写。

```
data work.admitfee;
   set cert.admit;
run;
proc print data=work.admitfee;
   var id name actlevel fee;
run;
```

### 重新提交修订后的程序

更正程序后，可以重新提交它。

### 图 5.1 正确的 PRINT 过程输出

SAS 系统

| 观测数 | ID | 名称 | 活动级别 | 费用 |
|---|---|---|---|---|
| 1 | 2458 | Murray, W | HIGH | 85.20 |
| 2 | 2462 | Almers, C | HIGH | 124.80 |
| 3 | 2501 | Bonaventure, T | LOW | 149.75 |
| 4 | 2523 | Johnson, R | MOD | 149.75 |
| 5 | 2539 | LaMance, K | LOW | 124.80 |
| 6 | 2544 | Jones, M | HIGH | 124.80 |
| 7 | 2552 | Reberson, P | MOD | 149.75 |
| 8 | 2565 | King, E | MOD | 149.75 |
| 9 | 2563 | Pitts, D | LOW | 124.80 |
| 10 | 2568 | Eberhardt, S | LOW | 124.80 |
| 11 | 2571 | Nunnely, A | HIGH | 149.75 |
| 12 | 2572 | Oberon, M | LOW | 85.20 |
| 13 | 2574 | Peterson, V | MOD | 149.75 |
| 14 | 2575 | Quigley, M | HIGH | 124.80 |
| 15 | 2578 | Cameron, L | MOD | 124.80 |
| 16 | 2579 | Underwood, K | LOW | 149.75 |
| 17 | 2584 | Takahashi, Y | MOD | 124.80 |
| 18 | 2586 | Derber, B | HIGH | 85.20 |
| 19 | 2588 | Ivan, H | LOW | 85.20 |
| 20 | 2589 | Wilcox, E | HIGH | 149.75 |
| 21 | 2595 | Warren, C | MOD | 149.75 |

请再次检查 SAS 日志，以验证您的程序是否正确运行。

### 日志 5.2 SAS 日志：无错误消息

```
9321 data work.admitfee;
9322 set cert.admit;
9323 run;

NOTE: There were 21 observations read from the data set CERT.ADMIT.
NOTE: The data set WORK.ADMITFEE has 21 observations and 9 variables.
NOTE: DATA statement used (Total process time):
      real time 0.00 seconds
      cpu time 0.00 seconds

9324 proc print data=work.admitfee;
9325 var id name actlevel fee;
9326 run;

NOTE: There were 21 observations read from the data set WORK.ADMITFEE.
NOTE: PROCEDURE PRINT used (Total process time):
      real time 0.01 seconds
      cpu time 0.01 seconds





## 逻辑错误的基础

### PUTLOG 语句

逻辑错误发生在程序语句执行但产生错误结果时。由于没有消息写入日志，逻辑错误通常难以检测。在 DATA 步中使用 PUTLOG 语句可将消息写入 SAS 日志，以帮助识别逻辑错误。

PUTLOG 语句语法
PUTLOG 'message';
message 指定您要写入 SAS 日志的消息。它可以包含字符常量、变量名、格式和指针控制。
注意：您可以在消息文本前加上 WARNING、MESSAGE 或 NOTE，以更好地在日志中识别输出。

PUTLOG 语句可用于在批处理和交互模式下写入 SAS 日志。如果外部文件已打开用于输出，请使用此语句以确保调试消息写入 SAS 日志，而不是写入外部文件。

### 临时变量

| 变量 | 描述 | 调试用途 |
|---|---|---|
| _N_ | DATA 步迭代的次数 | 为指定次数的 DATA 步迭代显示调试消息 |
| _ERROR_ | 初始化为 0，发生错误时设置为 1 | 发生错误时显示调试消息 |

### 示例：DATA 步产生错误结果但没有错误消息

该数据集包含四名学生的三次考试成绩和作业成绩。下面的程序旨在选择平均分低于 70 的学生。尽管程序产生了错误结果，但日志中没有错误消息。

```
data work.grades;
set cert.class;
Homework=Homework*2;
AverageScore=MEAN(Score1 + Score2 + Score3 + Homework);
if AverageScore<70;
run;
```

查看数据集可知，应该有平均分低于 70 的学生。但是，数据集 Work.Grades 有 0 个观测值和 6 个变量。

```
NOTE: There were 4 observations read from the data set
CERT.CLASS.
NOTE: The data set WORK.GRADES has 0 observations and 6
variables.
NOTE: DATA statement used (Total process time):
real time 0.01 seconds
cpu time 0.01 seconds
```

使用 PUTLOG 语句来确定 DATA 步在哪里接收了错误指令。将 PUTLOG 语句放在子集 IF 语句之前。

```
PUTLOG Name= Score1= Score2= Score3= Homework= AverageScore=;
```

```
29457 data work.grades;
29458 set cert.class;
29459 Homework=Homework*2;
29460 AverageScore=MEAN(Score1 + Score2 + Score3 +
29461 Homework);
29462 putlog Name= Score1= Score2= Score3= Homework=
29463 AverageScore=;
29464 if AverageScore<70;
29465 run;
Name=LINDA Score1=53 Score2=60 Score3=66 Homework=84
AverageScore=263
Name=DEREK Score1=72 Score2=64 Score3=56 Homework=64
AverageScore=256
Name=KATHY Score1=98 Score2=82 Score3=100 Homework=96
AverageScore=376
Name=MICHAEL Score1=80 Score2=55 Score3=95 Homework=100
AverageScore=330
NOTE: There were 4 observations read from the data set
WORK.GRADES.
NOTE: The data set WORK.GRADES has 0 observations and 6
variables.
NOTE: DATA statement used (Total process time):
real time 0.01 seconds
cpu time 0.01 seconds
```

查看日志，您可以看到 PUTLOG 语句的结果。日志中间列出的数据显示变量已正确读入，变量 Homework 已调整为与 Scores1-3 具有相同的权重。但是，AverageScore 的值不正确。它们超过了可用的最高分。

计算 AverageScore 的行中存在语法错误：MEAN 函数中分隔三个分数变量的不是逗号，而是加号。由于函数可以包含算术表达式，SAS 只是按指示将四个变量相加，并计算了单个数字的平均值。这就是为什么没有观测值的 AverageScore 低于 70 的原因。

要修复错误，请将 MEAN 函数中的加号替换为逗号。您可以删除 PUTLOG 语句，并使用 PROC PRINT 语句查看结果。

```
data work.grades;
set cert.class;
Homework=Homework*2;
AverageScore = MEAN(Score1, Score2, Score3, Homework);
if AverageScore < 70;
run;
proc print data=work.grades;
run;
```

下图列出了平均分低于 70 的学生姓名。

### 图 5.2 修正后的程序输出

| 姓名 | Score1 | Score2 | Score3 | Homework | AverageScore |
|---|---|---|---|---|---|
| LINDA | 53 | 60 | 66 | 84 | 65.75 |
| DEREK | 72 | 64 | 56 | 64 | 64.00 |

## PUT 语句

### 语法

当程序错误的来源不明显时，您可以使用 PUT 语句来检查变量值并在日志中打印自己的消息。出于诊断目的，您可以使用 IF-THEN/ELSE 语句有条件地检查值。有关 IF-THEN/ELSE 语句的更多信息，请参见第 9 章“创建和管理变量”，第 141 页。

```
Syntax, PUT statement:
PUT specification(s);
specification specifies what is written, how it is written, and where it is written. Here are examples:
```

- 字符串
- 一个或多个数据集变量
- 自动变量 _N_ 和 _ERROR_
- 自动变量 _ALL_

### 示例：使用 PUT 语句

以下示例说明如何使用 PUT 语句将消息写入 SAS 日志。

```
data work.test;
set cert.loan01;
if code='1' then type='variable'; /* 1 */
else if code='2' then type='fixed';
else type='unknown';
if type='unknown' then put 'MY NOTE: invalid value: ' code=; /* 2 */
run;
```

- 1. 如果变量 Code 的值等于 1，则程序将 Type 的值返回为 variable。如果值等于 2，则 Type 的返回值为 fixed。否则，Type 的值返回为 unknown。
- 2. 如果 PUT 包含值 `unknown`，则 PUT 语句将消息写入日志。

### 日志 5.3 SAS 日志

```
NOTE: Character values have been converted to numeric
values at the places given by: (Line):(Column).
148173:11 418174:18
MY NOTE: invalid value: Code=3
MY NOTE: invalid value: Code=3
MY NOTE: invalid value: Code=3
```

### 示例：字符串

您可以使用 PUT 语句指定一个字符串，以在日志中标识您的消息。字符串必须用引号括起来。

```
data work.loan01;
set cert.loan;
if code='1' then type='variable';
else if code='2' then type='fixed';
else type='unknown';
put 'MY NOTE: The condition was met.';
run;
```

以下内容将打印到 SAS 日志。

### 日志 5.4 SAS 日志

```
MY NOTE: The condition was met.
MY NOTE: The condition was met.
MY NOTE: The condition was met.
MY NOTE: The condition was met.
MY NOTE: The condition was met.
MY NOTE: The condition was met.
MY NOTE: The condition was met.
MY NOTE: The condition was met.
MY NOTE: The condition was met.
MY NOTE: The condition was met.
NOTE: There were 9 observations read from the data set
CERT.LOAN.
NOTE: The data set WORK.LOAN01 has 9 observations and 6
variables.
```

### 示例：数据集变量

您可以使用 PUT 语句指定要在该 DATA 步迭代中检查的一个或多个数据集变量。

注意：在 PUT 语句中指定变量时，只将其值写入日志。要将变量名及其值都写入日志，请在变量名后添加等号 (=)。

```
data work.loan01;
set cert.loan;
if code='1' then type='variable';
else if code='2' then type='fixed';
else type='unknown';
put 'MY NOTE: Invalid Value: ' code= type= ;
run;
```

以下内容将打印到 SAS 日志。

### 日志 5.5 SAS 日志

```
MY NOTE: Invalid Value: Code=1 type=variable
MY NOTE: Invalid Value: Code=1 type=variable
MY NOTE: Invalid Value: Code=1 type=variable
MY NOTE: Invalid Value: Code=2 type=fixed
MY NOTE: Invalid Value: Code=2 type=fixed
MY NOTE: Invalid Value: Code=2 type=fixed
MY NOTE: Invalid Value: Code=3 type=unknown
MY NOTE: Invalid Value: Code=3 type=unknown
MY NOTE: Invalid Value: Code=3 type=unknown
MY NOTE: Invalid Value: Code=3 type=unknown
NOTE: There were 9 observations read from the data set
CERT.LOAN.
NOTE: The data set WORK.LOAN01 has 9 observations and 6
variables.
```

### 示例：条件处理

您可以将 PUT 语句与条件处理（即 IF-THEN/ELSE 语句）结合使用，以标记程序错误或超出范围的数据。在以下示例中，PUT 语句用于标记变量 Rate 中的任何缺失或零值。

```
data work.newcalc;
set cert.loan;
if rate>0 then Interest=amount*(rate/12);
else put 'DATA ERROR: ' rate= n_= ;
run;
```

以下内容将打印到 SAS 日志：

### 日志 5.6 SAS 日志

```
DATA ERROR: Rate=. N_=7
NOTE: There were 10 observations read from the data set
CERT.LOAN.
NOTE: The data set WORK.NEWCALC has 10 observations and 5
variables.
```

## 缺少 RUN 语句

SAS 程序中的每个步骤都独立于其他步骤进行编译和执行。在编译步骤时，SAS 在遇到以下任一语句时会识别当前步骤的结束：

- DATA 或 PROC 语句，指示新步骤的开始
- RUN 或 QUIT 语句，指示当前步骤的结束

注意：QUIT 语句结束某些 SAS 过程。

```
data work.admitfee;
set cert.admit;
proc print data=work.admitfee;
var id name actlevel fee;
```



```
/* *** */
```

- 1. 即使 DATA 步骤后没有 RUN 语句，DATA 步骤仍会执行，因为 PROC 步骤充当步骤边界。

- 2. PROC 步骤不执行。该步骤后没有后续的 RUN 语句，PROC PRINT 步骤后也没有 DATA 或 PROC 步骤。因此，没有任何迹象表明步骤已结束。

- 3. RUN 语句在最后一个步骤末尾是必需的。如果从最后一个步骤中省略了 RUN 语句，程序可能无法完成处理，并可能产生意外结果。

如果您在 Enterprise Guide 或 SAS Studio 中编程，系统会在提交的每个程序后提交一个 RUN 语句，因此上述程序将正常执行。

> 注意：虽然从技术上讲省略 RUN 语句不是错误，但它可能产生意外结果。最佳实践是始终用 RUN 语句结束步骤。

要纠正错误，请在 PROC 步骤末尾提交一个 RUN 语句。

```
run;
```

## 分号缺失

最常见的错误之一是语句末尾缺少分号。以下是一个示例：

```
data work.admitfee;
 set cert.admit;
 run;
 proc print data=work.admitfee
 var id name actlevel fee;
 run;
```

当您省略分号时，SAS 会将缺少分号的语句（连同后续语句）读作一个长语句。

### 日志 5.7 SAS 日志：错误消息

```
9240 proc print data=work.admitfee
9241 var id name actlevel fee;
--
22
76
ERROR 22-322: Syntax error, expecting one of the following: ;, (, BLANKLINE,
CONTENTS, DATA,
_ALL_, _ALL_LABEL, DOUBLE, GRANDTOTAL_LABEL, GRANDTOT_LABEL, GRAND_LABEL,
GTOTAL_LABEL, GTOT_LABEL,
STYLE, SUMLABEL,
HEADING, LABEL, N, NOOBS, NOSUMLABEL, OBS, ROUND, ROWS, SPLIT,
UNIFORM, WIDTH.
ERROR 76-322: Syntax error, statement will be ignored.
9242 run;
```

### 纠正错误：分号缺失

- 1. 找到缺少分号的语句。您通常可以通过查看错误消息中带下划线的关键字并向后查找来找到它。

- 2. 在适当位置添加分号。

- 3. 重新提交更正后的程序。

- 4. 再次检查 SAS 日志，确保没有其他错误。

## 引号不匹配

某些语法错误，例如下面程序中 HIGH 后缺少的引号，会导致 SAS 错误解读程序中的语句。

```
data work.admitfee;
set cert.admit;
where actlevel='HIGH';
run;
proc print data=work.admitfee;
var id name actlevel fee;
run;
```

提交程序时，SAS 无法解析 DATA 步骤，活动窗口顶部会出现 DATA STEP 运行消息。

SAS Enterprise Guide 和 SAS Studio 都会添加一行最终代码来停止引号不匹配。

SAS 日志中有时会出现警告，指示以下内容：

- • 引号字符串已变得过长。

- • 包含引号的语句（例如 TITLE 或 FOOTNOTE 语句）因无效选项或未加引号的文本而含糊不清。

当存在引号不匹配时，SAS 通常无法检测其所在语句的结束位置。在 Enterprise Guide 或 SAS Studio 中，只需添加匹配的引号并重新提交程序即可。但是，在某些环境中，此技术通常无法纠正错误。SAS 仍然认为引号不匹配。

因此，您需要在 Windows 和 UNIX 操作环境中取消提交的语句，或在 z/OS 操作环境中提交一行 SAS 代码来解决引号不匹配问题，然后才能调用、更正并重新提交程序。

### 在 Windows 操作环境中纠正错误

- 1. 按 Ctrl 和 Break 键，或单击工具栏上的 Break 图标。

- 2. 选择 1. 取消提交的语句，然后单击 OK。

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_77_0.png)

- 3. 选择 Y 以取消提交的语句，然后单击 OK。

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_77_1.png)

- 4. 更正错误并重新提交程序。

### 在 UNIX 环境中纠正错误

- 1. 打开会话管理窗口并单击 Interrupt。

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_77_2.png)

- 2. 选择 1. 取消提交的语句，然后单击 Y。

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_77_3.png)

- 3. 更正错误并重新提交程序。

### 在 z/OS 操作环境中纠正错误

- 1. 提交一个星号，后跟一个单引号、一个分号和一个 RUN 语句。

```
/*; run;
```

- 2. 删除包含星号、单引号、分号和 RUN 语句的行。

- 3. 在适当位置插入缺少的引号。

- 4. 提交更正后的程序。

提示：您也可以在 Windows 和 UNIX 操作环境中使用上述方法。

## 语义错误：无效选项

当您指定在特定语句中无效的选项时，会发生无效选项错误。在下面的程序中，KEYLABEL 选项与 PROC PRINT 语句一起使用时无效。

```
data work.admitfee;
   set cert.admit;
   where weight>180 and (actlevel='MOD' or actlevel='LOW');
run;
proc print data=cert.admit keylabel;
   label actlevel='Activity Level';
run;
```

提交包含无效选项的 SAS 语句时，SAS 日志中会出现一条消息，指示该选项无效或未被识别。

### 日志 5.8 SAS 日志：语法错误消息

```
9254  proc print data=cert.admit keylabel;
          ----
          22
          202
ERROR 22-322: Syntax error, expecting one of the following: ;, (, BLANKLINE,
CONTENTS, DATA,
DOUBLE, GRANDTOTAL_LABEL, GRANDTOT_LABEL, GRAND_LABEL,
GTOTAL_LABEL, GTOT_LABEL,
HEADING, LABEL, N, NOOBS, NOSUMLABEL, OBS, ROUND, ROWS, SPLIT,
STYLE, SUMLABEL,
UNIFORM, WIDTH,
ERROR 202-322: The option or parameter is not recognized and will be ignored.
9255  label actlevel='Activity Level';
9256  run;
NOTE: The SAS System stopped processing this step because of errors.
```

### 纠正错误：无效选项

- 1. 删除或替换无效选项，并根据需要检查语句语法。

- 2. 重新提交更正后的程序。

- 3. 再次检查 SAS 日志，确保没有其他错误。

## 章节测验

为每个问题选择最佳答案。使用附录中的答案检查您的答案。

1. 假设您已提交包含拼写错误的 SAS 程序。为修订并重新提交程序，应按所示顺序执行哪组步骤？

- a. 更正错误。
  - 清除 SAS 日志。
  - 重新提交程序。
  - 检查 SAS 日志。

- b. 更正错误。
  - 重新提交程序。
  - 检查输出窗口。
  - 检查 SAS 日志。

- c. 更正错误。
  - 清除 SAS 日志。
  - 重新提交程序。
  - 检查输出窗口。

- d. 更正错误。
  - 检查输出窗口。
  - 重新提交程序。
  - 检查输出窗口。

2. 如果提交以下程序，会发生什么情况？

```
proc sort data=cert.stress out=maxrates;
by maxhr;
run;
proc print data=maxrates label double noobs;
label chrhr='Recovery Heart Rate';
var reschr maxhr reschr date;
where toler='1' and reschr>90;
sum fee;
run;
```

- a. SAS 日志消息指示程序运行成功。

- b. 活动窗口顶部会出现 PROC SORT 运行消息，并且日志消息可能指示看似有效的语句中存在错误。

- c. SAS 日志消息指示选项无效或未被识别。

- d. 活动窗口顶部会出现 PROC PRINT 运行消息，并且 SAS 日志消息可能指示引号字符串已变得过长或语句含糊不清。

3. 检测到语法错误时通常会发生什么情况？




- a. SAS 继续处理该步骤。
- b. SAS 继续处理该步骤，SAS 日志显示有关错误的消息。
- c. SAS 停止处理发生错误的步骤，SAS 日志显示有关错误的消息。
- d. SAS 停止处理发生错误的步骤，输出窗口显示有关错误的消息。

4. 在以下操作期间会发生语法错误：

- a. 某些数据值不适合程序中指定的 SAS 语句。
- b. SAS 语句中元素的形式正确，但这些元素对于该用途无效。
- c. 程序语句不符合 SAS 语言的规则。
- d. 以上都不是。

5. 如何判断在 SAS 程序中是否指定了无效选项？

- a. SAS 日志消息指出看似有效的语句中存在错误。
- b. SAS 日志消息指出选项无效或未识别。
- c. 消息“PROC STEP running”或“DATA STEP running”出现在活动窗口顶部。
- d. 在查看程序输出之前无法判断。

6. 以下哪个程序包含语法错误？

- a. proc sort data=cert.mysales;
  by region;
  run;
- b. dat work.mysales;
  set cert.sales17;
  where sales<5000;
  run;
- c. proc print data=work.mysales label;
  label region='Sales Region';
  run;
- d. 以上都不是。

7. 在 Windows 或 UNIX 操作环境中提交以下程序后，应该怎么做？

```
proc print data=mysales;
where state='NC';
run;
```

- a. 提交 RUN 语句以完成 PROC 步骤。
- b. 调用该程序。然后添加一个引号并重新提交更正后的程序。
- c. 取消已提交的语句。然后调用该程序，添加一个引号，并重新提交更正后的程序。
- d. 调用该程序。然后替换无效选项并重新提交更正后的程序。

8. 假设你提交了一个简短、简单的 DATA 步骤。如果活动窗口长时间显示消息 DATA step running，可能发生了什么？

- a. 你拼错了关键字。
- b. 你忘记使用 RUN 语句结束 DATA 步骤。
- c. 你指定了无效的数据集选项。
- d. 某些数据值不适合你指定的 SAS 语句。

9. PUTLOG 语句可以帮助你解决哪些类型的错误？

- a. 语法错误
- b. 语义错误
- c. 逻辑错误
- d. 以上全部

# 第 6 章
创建报告

- 创建基本报告 . . . . . . . . . . . . . . . . . . . . . . 76
- 选择变量 . . . . . . . . . . . . . . . . . . . . . . . . 77
- VAR 语句 . . . . . . . . . . . . . . . . . . . . . . . . . . 77
- 删除 OBS 列 . . . . . . . . . . . . . . . . . . . . . . 78
- 标识观测值 . . . . . . . . . . . . . . . . . . . . . . 78
- 在 PROC PRINT 中使用 ID 语句 . . . . . . . . . . . . . . . . 78
- 示例：ID 语句 . . . . . . . . . . . . . . . . . . . . . . . 79
- 示例：ID 和 VAR 语句 . . . . . . . . . . . . . . . . . . . 79
- 选择观测值 . . . . . . . . . . . . . . . . . . . . . . . 80
- 指定 WHERE 表达式 . . . . . . . . . . . . . . . . . . . 81
- 使用 CONTAINS 运算符 . . . . . . . . . . . . . . . . . . . 82
- 指定复合 WHERE 表达式 . . . . . . . . . . . . . . . . 82
- WHERE 语句示例 . . . . . . . . . . . . . . . . . . . . 82
- 使用系统选项指定观测值 . . . . . . . . . . . . . . . 83
- 示例：FIRSTOBS= 和 OBS= 选项 . . . . . . . . . . . . . . . 83
- 示例：特定数据集的 FIRSTOBS= 和 OBS= . . . . . . . . . . 85
- 示例：作为数据集选项的 FIRSTOBS= 和 OBS= . . . . . . . . 85
- 排序数据 . . . . . . . . . . . . . . . . . . . . . . . . . . 86
- SORT 过程 . . . . . . . . . . . . . . . . . . . . . . . . 86
- 示例：PROC SORT . . . . . . . . . . . . . . . . . . . . . . . . 86
- 生成列总计 . . . . . . . . . . . . . . . . . . . . . . 88
- SUM 语句 . . . . . . . . . . . . . . . . . . . . . . . . 88
- 为变量组创建小计 . . . . . . . . . . . . . . . . . . . 89
- 示例：SUM 语句 . . . . . . . . . . . . . . . . . . . . . 90
- 使用 BY 组和 ID 变量创建自定义布局 . . 91
- 示例：ID、BY 和 SUM 语句 . . . . . . . . . . . . . . . 91
- 在单独页面上创建小计 . . . . . . . . . . . . . . . . 92
- 示例：PAGEBY 语句 . . . . . . . . . . . . . . . . . . . . 93
- 在过程输出中指定标题和页脚 . . . . . . . . . . . 95
- TITLE 和 FOOTNOTE 语句 . . . . . . . . . . . . . . . . 95
- 示例：创建标题 . . . . . . . . . . . . . . . . . . . . . 95
- 示例：创建页脚 . . . . . . . . . . . . . . . . . . . . . 96
- 修改和取消标题和页脚 . . . . . . . . . . . . . . . . 97
- 分配描述性标签 . . . . . . . . . . . . . . . . . . . . 100
- 临时为变量分配标签 . . . . . . . . . . . . . . . . . . 100
- 示例：在 PROC PRINT 语句中使用 LABEL 选项 . . 101
- 示例：使用多个 LABEL 语句 . . . . . . . . . . . . . 101
- 示例：使用单个 LABEL 语句分配多个标签 ............ 102
- 使用永久分配的标签 .................................................... 102
- 章节测验 ............................................................................ 103

### 创建基本报告

要生成简单的列表报告，首先引用存储 SAS 数据集的库。你还可以设置系统选项来控制报告的外观。然后提交 PROC PRINT 步骤。

```
Syntax, PROC PRINT step:
PROC PRINT DATA=SAS-data-set;
RUN;
SAS-data-set is the name of the SAS data set to be printed.
```

在以下程序中，PROC PRINT 语句调用 PRINT 过程，并指定已将库名 Cert 分配给的 SAS 库中的数据集 Therapy。

```
libname cert 'C:\\Users\\Student1\\Cert';
proc print data=cert.therapy;
run;
```

注意下面生成的报告布局。这些是默认行为：

- 将打印数据集中的所有观测值和变量。
- 观测值编号列出现在最左侧。
- 变量和观测值按其在数据集中出现的顺序显示。

图 6.1 Cert.Therapy 数据集（部分输出）

| Obs | Date | AerClass | Walk.JogRun | Swim |
|---|---|---|---|---|
| 1 | JAN2012 | 56 | 78 | 14 |
| 2 | FEB2012 | 32 | 109 | 19 |
| 3 | MAR2012 | 35 | 106 | 22 |
| 4 | APR2012 | 47 | 115 | 24 |
| 5 | MAY2012 | 55 | 121 | 31 |

### 选择变量

### VAR 语句

默认情况下，PROC PRINT 列出数据集中的所有变量。你可以使用 VAR 语句选择变量并控制它们出现的顺序。

VAR 语句语法：

```
VAR variable(s);
```

variable(s) 是一个或多个变量名称，由空格分隔。

例如，以下 VAR 语句指定仅按顺序打印变量 Age、Height、Weight 和 Fee：

```
proc print data=cert.admit;
   var age height weight fee;
run;
```

带有 VAR 语句的 PROC PRINT 步骤的过程输出仅列出这些变量的值。

图 6.2 PRINT 过程输出

| Obs | Age | Height | Weight | Fee |
|---|---|---|---|---|
| 1 | 27 | 72 | 168 | 85.20 |
| 2 | 34 | 66 | 152 | 124.80 |
| 3 | 31 | 61 | 123 | 149.75 |
| 4 | 43 | 63 | 137 | 149.75 |
| 5 | 51 | 71 | 158 | 124.80 |
| 6 | 29 | 76 | 193 | 124.80 |
| 7 | 32 | 67 | 151 | 149.75 |
| 8 | 35 | 70 | 173 | 149.75 |
| 9 | 34 | 73 | 154 | 124.80 |
| 10 | 49 | 64 | 172 | 124.80 |
| 11 | 44 | 66 | 140 | 149.75 |
| 12 | 28 | 62 | 118 | 85.20 |
| 13 | 30 | 69 | 147 | 149.75 |
| 14 | 40 | 69 | 163 | 124.80 |
| 15 | 47 | 72 | 173 | 124.80 |
| 16 | 60 | 71 | 191 | 149.75 |
| 17 | 43 | 65 | 123 | 124.80 |
| 18 | 25 | 75 | 188 | 85.20 |
| 19 | 22 | 63 | 139 | 85.20 |
| 20 | 41 | 67 | 141 | 149.75 |
| 21 | 54 | 71 | 183 | 149.75 |




## 删除 OBS 列

除了选择变量外，还可以隐藏观察编号。

要删除 Obs 列，请在 PROC PRINT 语句中指定 NOOBS 选项。

```
proc print data=work.example noobs;
   var age height weight fee;
run;
```

### 图 6.3 无观察编号的 PRINT 过程输出

SAS 系统

| 年龄 | 身高 | 体重 | 费用 |
|---|---|---|---|
| 27 | 72 | 168 | 85.20 |
| 34 | 66 | 152 | 124.80 |
| 31 | 61 | 123 | 149.75 |
| 43 | 63 | 137 | 149.75 |
| 51 | 71 | 158 | 124.80 |
| 29 | 76 | 193 | 124.80 |
| 32 | 67 | 151 | 149.75 |
| 35 | 70 | 173 | 149.75 |
| 34 | 73 | 154 | 124.80 |
| 49 | 64 | 172 | 124.80 |
| 44 | 66 | 140 | 149.75 |
| 28 | 62 | 118 | 85.20 |
| 30 | 69 | 147 | 149.75 |
| 40 | 69 | 163 | 124.80 |
| 47 | 72 | 173 | 124.80 |
| 60 | 71 | 191 | 149.75 |
| 43 | 65 | 123 | 124.80 |
| 25 | 75 | 188 | 85.20 |
| 22 | 63 | 139 | 85.20 |
| 41 | 67 | 141 | 149.75 |
| 54 | 71 | 183 | 149.75 |

## 标识观察

### 在 PROC PRINT 中使用 ID 语句

ID 语句使用变量值（例如识别号）而不是观察编号来标识观察。

语法，PRINT 过程中的 ID 语句：

```
ID variable(s);
```

variable(s) 指定一个或多个要打印的变量，其值用于替代报告每行开头的观察编号。

### 示例：ID 语句

在以下示例中，输出中的 OBS 列被 IDnum 和 LastName 的变量值所替换。

```
proc print data=cert.repsa;
    id idnum lastname;
run;
```

以下是 PROC PRINT 生成的输出：

### 图 6.4 PROC PRINT：ID 语句输出

| ID编号 | 姓氏 | 名字 | 城市 | 州 | 性别 | 职位代码 | 薪水 | 出生日期 | 雇佣日期 | 家庭电话 |
|---|---|---|---|---|---|---|---|---|---|---|
| 1269 | CASTON | FRANKLIN | STAMFORD | CT | M | NA1 | 41690.00 | 06MAY60 | 01DEC80 | 203/781-3335 |
| 1935 | FERNANDEZ | KATRINA | BRIDGEPORT | CT | | NA2 | 51081.00 | 31MAR42 | 19OCT69 | 203/675-2962 |
| 1417 | NEWKIRK | WILLIAM | PATERSON | NJ | . | NA2 | 52270.00 | 30JUN52 | 10MAR77 | 201/732-6611 |
| 1839 | NORRIS | DIANE | NEW YORK | NY | F | NA1 | 43433.00 | 02DEC58 | 06JUL81 | 718/384-1767 |
| 1111 | RHODES | JEREMY | PRINCETON | NJ | M | NA1 | 40586.00 | 17JUL61 | 03NOV80 | 201/812-1837 |
| 1352 | RIVERS | SIMON | NEW YORK | NY | M | NA2 | 5379.80 | 05DEC48 | 19OCT74 | 718/383-3345 |
| 1332 | STEPHENSON | ADAM | BRIDGEPORT | CT | M | NA1 | 42178.00 | 20SEP58 | 07JUN79 | 203/675-1497 |
| 1443 | WELLS | AGNES | STAMFORD | CT | F | NA1 | 422.74 | 20NOV56 | 01SEP79 | 203/781-5546 |

### 示例：ID 和 VAR 语句

可以一起使用 ID 和 VAR 语句来控制打印哪些变量以及顺序。如果 ID 语句中的变量也出现在 VAR 语句中，则输出将为该变量包含两列。

```
proc print data=cert.repsa;
    id idnum lastname; /* M1 */
    var idnum sex jobcode salary; /* M2 */
run;
```

- 1. ID 语句用 IDnum 和 LastName 变量值替换输出中的 OBS 列。
- 2. VAR 语句选择输出中出现的变量并确定顺序。

变量 IDnum 同时出现在 ID 语句和 VAR 语句中。因此，IDnum 在输出中出现两次。

### 输出 6.1 PROC PRINT：ID 和 VAR 语句输出

| ID编号 | 姓氏 | ID编号 | 性别 | 职位代码 | 薪水 |
|---|---|---|---|---|---|
| 1269 | CASTON | 1269 | M | NA1 | 41690.00 |
| 1935 | FERNANDEZ | 1935 | | NA2 | 51081.00 |
| 1417 | NEWKIRK | 1417 | . | NA2 | 52270.00 |
| 1839 | NORRIS | 1839 | F | NA1 | 43433.00 |
| 1111 | RHODES | 1111 | M | NA1 | 40586.00 |
| 1352 | RIVERS | 1352 | M | NA2 | 5379.80 |
| 1332 | STEPHENSON | 1332 | M | NA1 | 42178.00 |
| 1443 | WELLS | 1443 | F | NA1 | 422.74 |

## 选择观察

默认情况下，PROC PRINT 步骤列出数据集中的所有观察。可以通过向 PROC PRINT 步骤添加 WHERE 语句来控制打印哪些观察。一个步骤中应只有一个 WHERE 语句。如果发出多个 WHERE 语句，则仅处理最后一条语句。

语法，WHERE 语句：

```
WHERE where-expression;
```

where-expression 指定用于选择观察的条件。where-expression 可以是任何有效的 SAS 表达式。

### 示例代码 1：在 PROC PRINT 中使用 WHERE 语句

```
proc print data=cert.admit;
   var age height weight fee;
   where age>30;
run;
```

- 1. VAR 语句选择变量 Age、Height、Weight 和 Fee，并按该顺序在输出中显示它们。
- 2. WHERE 语句仅选择 Age 值大于 30 的观察并将其打印在输出中。

以下输出仅显示 Age 值大于 30 的观察。

### 图 6.5 带有 WHERE 语句的 PROC PRINT 输出

SAS 系统

| 观察编号 | 年龄 | 身高 | 体重 | 费用 |
|---|---|---|---|---|
| 2 | 34 | 66 | 152 | 124.80 |
| 3 | 31 | 61 | 123 | 149.75 |
| 4 | 43 | 63 | 137 | 149.75 |
| 5 | 51 | 71 | 158 | 124.80 |
| 7 | 32 | 67 | 151 | 149.75 |
| 8 | 35 | 70 | 173 | 149.75 |
| 9 | 34 | 73 | 154 | 124.80 |
| 10 | 49 | 64 | 172 | 124.80 |
| 11 | 44 | 66 | 140 | 149.75 |
| 14 | 40 | 69 | 163 | 124.80 |
| 15 | 47 | 72 | 173 | 124.80 |
| 16 | 60 | 71 | 191 | 149.75 |
| 17 | 43 | 65 | 123 | 124.80 |
| 20 | 41 | 67 | 141 | 149.75 |
| 21 | 54 | 71 | 183 | 149.75 |

## 指定 WHERE 表达式

在 WHERE 语句中，可以指定 SAS 数据集中的任何变量，而不仅仅是 VAR 语句中指定的变量。WHERE 语句适用于字符型和数值型变量。要根据字符变量的值指定条件，请遵循以下规则：

- 将值用引号括起来。
- 按值在数据集中出现的方式，使用小写、大写或混合大小写字母编写该值。

在 WHERE 语句中，使用以下比较运算符来表达条件：

### 表 6.1 WHERE 语句中的比较运算符

| 符号 | 含义 | 示例程序代码 |
|---|---|---|
| = 或 eq | 等于 | where name='Jones, C.'; |
| ^= 或 ne | 不等于 | where temp ne 212; |
| > 或 gt | 大于 | where income>20000; |
| < 或 lt | 小于 | where partno lt "BG05"; |
| >= 或 ge | 大于或等于 | where id>='1543'; |
| <= 或 le | 小于或等于 | where pulse le 85; |

有关有效 SAS 表达式的更多信息，请参见第 4 章“创建 SAS 数据集”，第 33 页。

### 使用 CONTAINS 运算符

CONTAINS 运算符选择包含指定子字符串的观察。CONTAINS 运算符的符号是 ?。可以在代码中使用 CONTAINS 关键字或符号，如下所示。

```
where firstname CONTAINS 'Jon';
where firstname ? 'Jon';
```

### 指定复合 WHERE 表达式

还可以使用 WHERE 语句选择满足多个条件的观察。要将一系列表达式链接为复合表达式，请使用逻辑运算符，包括以下运算符：

| 运算符, 符号 | 描述 |
| :--- | :--- |
| AND & | 且，两者皆满足。如果两个表达式均为真，则复合表达式为真。 |
| OR \| | 或，任一满足。如果任一表达式为真，则复合表达式为真。 |

### WHERE 语句示例

- 可以在 WHERE 语句中使用类似的复合表达式：
  - where age<=55 and pulse>=75;
  - where area='A' or region='S';
  - where IDs='1050' and state='NC';
- 当对同一变量的多个值进行测试时，在每个表达式中指定变量名：
  - where actlevel='LOW' or actlevel='MOD';
  - where fee=124.80 or fee=178.20;
- 可以使用 IN 运算符作为方便的替代方法：
  - where actlevel in ('LOW','MOD');
  - where fee in (124.80,178.20);
- 要控制复合表达式的求值顺序，可以使用括号（括号中的表达式首先求值）：
  - where (age<=55 and pulse>=75) or area='A';
  - where age<=55 and (pulse>=75 or area='A');





## 使用系统选项指定观测值

SAS 系统选项设置 SAS 会话的首选项。您可以在 OPTIONS 语句中使用 FIRSTOBS= 和 OBS= 选项来指定要从 SAS 数据集中处理的观测值。

根据需要指定其中一个或两个选项：

- FIRSTOBS= 从特定观测值开始处理。
- OBS= 在特定观测值之后停止处理。

注意：同时使用 FIRSTOBS= 和 OBS= 会处理特定的一组观测值。

OPTIONS 语句中 FIRSTOBS= 和 OBS= 选项的语法：

```
FIRSTOBS=n
OBS=n
```

n 是正整数。对于 FIRSTOBS=，n 指定要处理的第一个观测值的编号。对于 OBS=，n 指定要处理的最后一个观测值的编号。默认情况下，FIRSTOBS=1。OBS= 的默认值为 MAX，即您的操作环境中可表示的最大有符号 8 字节整数。该数字可能因操作系统而异。

要重置要处理的最后一个观测值的编号，可以在 OPTIONS 语句中指定 OBS=MAX。

```
options obs=max;
```

这会指示 SAS 会话中任何后续的 SAS 程序处理正在读取的数据集中的最后一个观测值。

注意：
这些选项中的每一个都适用于程序或 SAS 进程中使用的每个输入数据集，因为系统选项设置了 SAS 会话的首选项。

### 示例：FIRSTOBS= 和 OBS= 选项

以下示例使用数据集 Cert.Heart，该数据集包含 20 个观测值和 8 个变量。

### 示例代码 2：使用 FIRSTOBS= 选项

```
options firstobs=10; /* 12 */
proc print data=cert.heart; /* 12 */
run;
```

- 1. 使用 OPTIONS 语句指定 FIRSTOBS= 选项。在此示例中，FIRSTOBS=10 选项使 SAS 首先读取数据集的第 10 个观测值，并读取到最后一个观测值。
- 2. 使用 PROC PRINT 步骤总共打印 11 个观测值。

以下是输出：

### 图 6.6 带有 FIRSTOBS=10 的 PROC PRINT 输出

| 观测值 | 患者 | 性别 | 存活 | 休克 | 动脉 | 心脏 | 心脏 | 泌尿 |
|---|---|---|---|---|---|---|---|---|
| 10 | 509 | 2 | SURV | OTHER | 79 | 84 | 256 | 90 |
| 11 | 742 | 1 | DIED | HYPOVOL | 100 | 54 | 135 | 0 |
| 12 | 609 | 2 | DIED | NONSHOCK | 93 | 101 | 260 | 90 |
| 13 | 318 | 2 | DIED | OTHER | 72 | 81 | 410 | 405 |
| 14 | 412 | 1 | SURV | BACTER | 61 | 87 | 296 | 44 |
| 15 | 601 | 1 | DIED | BACTER | 84 | 101 | 260 | 377 |
| 16 | 402 | 1 | SURV | CARDIO | 88 | 137 | 312 | 75 |
| 17 | 98 | 2 | SURV | CARDIO | 84 | 87 | 260 | 377 |
| 18 | 4 | 1 | SURV | HYPOVOL | 81 | 149 | 406 | 200 |
| 19 | 50 | 2 | SURV | HYPOVOL | 72 | 111 | 332 | 12 |
| 20 | 2 | 2 | DIED | OTHER | 101 | 114 | 424 | 97 |

您可以一起指定 FIRSTOBS= 和 OBS= 选项。在以下示例中，SAS 仅读取到第 10 个观测值。

### 示例代码 3：使用 FIRSTOBS= 和 OBS= 选项

```
options firstobs=1 obs=10; /* */;
proc print data=cert.heart; /* */;
run;
```

- 1. FIRSTOBS=1 选项将 FIRSTOBS= 选项重置为默认值。默认值读取数据集中的第一个观测值。当在 OPTIONS 语句中指定 OBS=10 时，SAS 读取到第 10 个观测值。
- 2. 使用 PROC PRINT 步骤总共打印 10 个观测值。

以下是输出：

### 图 6.7 带有 FIRSTOBS=1 和 Obs=10 的 PROC PRINT 输出

| 观测值 | 患者 | 性别 | 存活 | 休克 | 动脉 | 心脏 | 心脏 | 泌尿 |
|---|---|---|---|---|---|---|---|---|
| 1 | 203 | 1 | SURV | NONSHOCK | 88 | 95 | 66 | 110 |
| 2 | 54 | 1 | DIED | HYPOVOL | 83 | 183 | 95 | 0 |
| 3 | 664 | 2 | SURV | CARDIO | 72 | 111 | 332 | 12 |
| 4 | 210 | 2 | DIED | BACTER | 74 | 97 | 369 | 0 |
| 5 | 101 | 2 | DIED | NEURO | 80 | 130 | 291 | 0 |
| 6 | 102 | 2 | SURV | OTHER | 87 | 107 | 471 | 65 |
| 7 | 529 | 1 | DIED | CARDIO | 103 | 106 | 217 | 15 |
| 8 | 524 | 2 | DIED | CARDIO | 145 | 99 | 156 | 10 |
| 9 | 426 | 1 | SURV | OTHER | 68 | 77 | 410 | 75 |
| 10 | 509 | 2 | SURV | OTHER | 79 | 84 | 256 | 90 |

您还可以组合 FIRSTOBS= 和 OBS= 来处理数据集中间的观测值。

### 示例代码 4：处理数据集中间的观测值

```
options firstobs=10 obs=15; /* ... */;
proc print data=cert.heart; /* ... */;
run;
```

- 1. 当设置 FIRSTOBS=10 和 OBS=15 时，程序仅处理第 10 到第 15 个观测值。
- 2. 使用 PROC PRINT 步骤总共打印 6 个观测值。

以下是输出：

### 图 6.8 带有 FIRSTOBS=10 和 Obs=15 的 PROC PRINT 输出

| 观测值 | 患者 | 性别 | 存活 | 休克 | 动脉 | 心脏 | 心脏 | 泌尿 |
|---|---|---|---|---|---|---|---|---|
| 10 | 509 | 2 | SURV | OTHER | 79 | 84 | 256 | 90 |
| 11 | 742 | 1 | DIED | HYPOVOL | 100 | 54 | 135 | 0 |
| 12 | 609 | 2 | DIED | NONSHOCK | 93 | 101 | 260 | 90 |
| 13 | 318 | 2 | DIED | OTHER | 72 | 81 | 410 | 405 |
| 14 | 412 | 1 | SURV | BACTER | 61 | 87 | 296 | 44 |
| 15 | 601 | 1 | DIED | BACTER | 84 | 101 | 260 | 377 |

## 对特定数据集使用 FIRSTOBS= 和 OBS=

使用 FIRSTOBS= 或 OBS= 系统选项分别确定当前 SAS 会话期间或更改设置之前，所有步骤读取的第一个或最后一个观测值。但是，您仍然可以执行以下操作：

- 为给定数据集覆盖这些选项
- 仅将这些选项应用于特定数据集

要影响任何单个文件，请使用 FIRSTOBS= 或 OBS= 作为数据集选项，而不是将其用作系统选项。您在输入数据集名称后立即的括号中指定数据集选项。

> 提示：来自数据集选项的 FIRSTOBS= 或 OBS= 规范会覆盖相应的 FIRSTOBS= 或 OBS= 系统选项，但仅适用于该 DATA 步骤。

### 示例：FIRSTOBS= 和 OBS= 作为数据集选项

如以下示例所示，此程序仅处理第 10 到第 15 个观测值，总共 6 个观测值：

```
options firstobs=10 obs=15;
proc print data=clinic.heart;
run;
```

您可以通过将 FIRSTOBS= 和 OBS= 指定为数据集选项来创建相同的输出，如下所示。数据集选项仅在此实例中覆盖系统选项。

```
options firstobs=10 obs=15;
proc print data=clinic.heart(firstobs=20 obs=30);
run;
```

若要仅为此程序指定 FIRSTOBS= 或 OBS=，可以完全省略 OPTIONS 语句，而只需使用数据集选项。

## 对数据进行排序

### SORT 过程

默认情况下，PROC PRINT 按观测值在数据集中出现的顺序列出观测值。要根据变量的值对报告进行排序，必须在使用 PRINT 过程从数据创建报告之前，使用 PROC SORT 对数据进行排序。

SORT 过程执行以下操作：

- 重新排列 SAS 数据集中的观测值
- 创建包含重新排列的观测值的新 SAS 数据集
- 默认情况下替换原始 SAS 数据集
- 可以对多个变量进行排序
- 可以按升序或降序排序
- 将缺失值视为最小可能值

注意：PROC SORT 不生成打印输出。

PROC SORT 步骤的语法：

```
PROC SORT DATA=SAS-data-set <OUT=SAS-data-set>;
BY <DESCENDING> BY-variable(s);
RUN;
```

- DATA= 选项指定要读取的数据集。
- OUT= 选项创建包含按排序顺序排列的数据的输出数据集。
- 必需的 BY 语句中的 BY 变量指定一个或多个变量，其值用于对数据进行排序。
- BY 语句中的 DESCENDING 选项按降序对观测值进行排序。如果 BY 语句中有多个变量，DESCENDING 仅适用于紧随其后的变量。

注意：
如果不使用 OUT= 选项，PROC SORT 会覆盖 DATA= 选项中指定的数据集。

### 示例：PROC SORT

```
proc sort data=cert.admit out=work.wgtadmit;
by weight age;
run;
proc print data=work.wgtadmit;
var weight age height fee;
where age>30;
run;
```

- 1. PROC SORT 步骤按变量 Weight 的值内按变量 Age 的值对永久 SAS 数据集 Cert.Admit 进行排序。OUT= 选项创建临时 SAS 数据集 Wgtadmit。
- 2. PROC PRINT 步骤打印 Wgtadmit 数据集的一个子集。
- 3. VAR 语句仅选择变量 Weight、Age、Height 和 Fee 以在输出中打印。
- 4. WHERE 语句通过仅打印 Age 值大于 30 的观测值来对数据进行子集化。

报告按 Weight 内 Age 的升序显示观测值。

### 图 6.9 按 Weight 内 Age 的升序显示的观测值

### SAS 系统

| 观测值 | 重量 | 年龄 | 身高 | 费用 |
|---|---|---|---|---|
| 2 | 123 | 31 | 61 | 149.75 |
| 3 | 123 | 43 | 65 | 124.80 |
| 4 | 137 | 43 | 63 | 149.75 |
| 6 | 140 | 44 | 66 | 149.75 |
| 7 | 141 | 41 | 67 | 149.75 |
| 9 | 151 | 32 | 67 | 149.75 |
| 10 | 152 | 34 | 66 | 124.80 |
| 11 | 154 | 34 | 73 | 124.80 |
| 12 | 158 | 51 | 71 | 124.80 |
| 13 | 163 | 40 | 69 | 124.80 |
| 15 | 172 | 49 | 64 | 124.80 |
| 16 | 173 | 35 | 70 | 149.75 |
| 17 | 173 | 47 | 72 | 124.80 |
| 18 | 183 | 54 | 71 | 149.75 |
| 20 | 191 | 60 | 71 | 149.75 |

将 DESCENDING 选项添加到 BY 语句会按 Weight 的降序内 Age 的升序对观测值进行排序。请注意，DESCENDING 仅适用于变量 Weight。

```
proc sort data=cert.admit out=work.wgtadmit;
by descending weight age;
run;
proc print data=work.wgtadmit;
var weight age height fee;
where age>30;
run;





### 图 6.10 按降序显示的观测值

### SAS 系统

| 观测数 | 重量 | 年龄 | 身高 | 费用 |
|-----|--------|-----|--------|-----|
| 2 | 191 | 60 | 71 | 149.75 |
| 4 | 183 | 54 | 71 | 149.75 |
| 5 | 173 | 35 | 70 | 149.75 |
| 6 | 173 | 47 | 72 | 124.80 |
| 7 | 172 | 49 | 64 | 124.80 |
| 9 | 163 | 40 | 69 | 124.80 |
| 10 | 158 | 51 | 71 | 124.80 |
| 11 | 154 | 34 | 73 | 124.80 |
| 12 | 152 | 34 | 66 | 124.80 |
| 13 | 151 | 32 | 67 | 149.75 |
| 15 | 141 | 41 | 67 | 149.75 |
| 16 | 140 | 44 | 66 | 149.75 |
| 18 | 137 | 43 | 63 | 149.75 |
| 19 | 123 | 31 | 61 | 149.75 |
| 20 | 123 | 43 | 65 | 124.80 |

## 生成列合计

### SUM 语句

要为数值变量生成列合计，可以在 PROC PRINT 步骤的 SUM 语句中列出要求合计的变量。

语法，SUM 语句：

```
SUM variable(s);
```

variable(s) 是一个或多个数值变量名，用空格分隔。

以下 PROC PRINT 步骤中的 SUM 语句请求对变量 BalanceDue 生成列合计：

```
proc print data=cert.insure;
   var name policy balanceDue;
   where pctinsured < 100;
   sum balanceDue;
run;
```

列合计出现在报告的末尾，格式与变量值的格式相同。

### 图 6.11 列合计

### SAS 系统

| 观测数 | 姓名 | 保单 | 应缴余额 |
|---|---|---|---|
| 2 | Almers, C | 95824 | 156.05 |
| 3 | Bonaventure, T | 87795 | 9.48 |
| 4 | Johnson, R | 39022 | 61.04 |
| 5 | LaMance, K | 63265 | 43.68 |
| 6 | Jones, M | 92478 | 52.42 |
| 7 | Roberston, P | 25530 | 207.41 |
| 8 | King, E | 18744 | 27.19 |
| 9 | Pitts, D | 60976 | 310.82 |
| 10 | Eberhardt, S | 81589 | 173.17 |
| 13 | Peterson, V | 75986 | 228.00 |
| 14 | Quigley, M | 97048 | 99.01 |
| 15 | Cameron, L | 42351 | 111.41 |
| 17 | Takahashi, Y | 54219 | 186.58 |
| 18 | Derber, B | 74653 | 236.11 |
| 20 | Wilcox, E | 94034 | 212.20 |
| 21 | Warren, C | 20347 | 164.44 |
| | | | 2279.0 |

注意：如果在 VAR 语句和 SUM 语句中指定了相同的变量，可以省略 VAR 语句中的变量名。如果未在 VAR 语句中指定 SUM 变量，则要求合计的变量将按其在 SUM 语句中出现的顺序添加到输出中。

## 为变量组创建小计

您可能还希望对数值变量进行分组和小计。使用 BY 语句对变量进行分组。SAS 将这些组称为 BY 组。可以使用 SUM 语句为组中的变量创建小计值。

语法，PRINT 过程中的 BY 语句：

```
BY <DESCENDING> BY-variable-1
... <DESCENDING> BY-variable-n>
<NOTSORTED>;
```

- BY-variable 指定过程用于形成 BY 组的变量。可以指定多个变量，用空格分隔。
- DESCENDING 选项指定数据集按紧随其后的变量以降序排序。
- NOTSORTED 选项指定数据集中具有相同 BY 值的观测值被分组在一起，但不一定按字母顺序或数字顺序排序。例如，观测值可能使用 DDMMYY 等日期格式按时间顺序排序。如果具有相同 BY 变量值的观测值不相邻，则过程将每个相邻集视为单独的 BY 组。

注意：NOTSORTED 选项适用于 BY 语句中的所有变量。可以在 BY 语句中的任何位置指定 NOTSORTED 选项。使用 NOTSORTED 选项时，暂停按 BY 变量的值对观测值进行排序或索引的要求。

对数据集进行排序时，必须在 PROC SORT 和 PROC PRINT 中使用相同的 BY 变量。

## 示例：SUM 语句

以下示例使用 SUM 语句和 BY 语句为每个 BY 组生成小计，并生成 Fee 变量所有小计的总和。

```
proc sort data=cert.admit out=work.activity; /* 4 */
by actlevel;
run;
proc print data=work.activity;
var age height weight fee;
where age>30;
sum fee; /* 2 */
by actlevel; /* 3 */
run;
```

- 1 PROC SORT 步骤按变量 ActLevel 的值对永久 SAS 数据集 Cert.Admit 进行排序。OUT= 选项创建临时 SAS 数据集 Activity。
- 2 SUM 语句为数值变量 Fee 生成列合计。
- 3 BY 语句指定 ActLevel 为 PROC PRINT 用于形成 BY 组的变量。

在输出中，BY 变量名和值出现在每个 BY 组之前。BY 变量名和小计出现在每个 BY 组的末尾。

### 图 6.12 BY 组输出：高

ActLevel=HIGH

| 观测数 | 年龄 | 身高 | 体重 | 费用 |
|---|---|---|---|---|
| 2 | 34 | 66 | 152 | 124.80 |
| 4 | 44 | 66 | 140 | 149.75 |
| 5 | 40 | 69 | 163 | 124.80 |
| 7 | 41 | 67 | 141 | 149.75 |
| ActLevel | | | | 549.10 |

### 图 6.13 BY 组输出：低

ActLevel=LOW

| 观测数 | 年龄 | 身高 | 体重 | 费用 |
|---|---|---|---|---|
| 8 | 31 | 61 | 123 | 149.75 |
| 9 | 51 | 71 | 158 | 124.80 |
| 10 | 34 | 73 | 154 | 124.80 |
| 11 | 49 | 64 | 172 | 124.80 |
| 13 | 60 | 71 | 191 | 149.75 |
| ActLevel | | | | 673.90 |

### 图 6.14 BY 组输出：中

| 观测数 | 年龄 | 身高 | 体重 | 费用 |
|---|---|---|---|---|
| 15 | 43 | 63 | 137 | 149.75 |
| 16 | 32 | 67 | 151 | 149.75 |
| 17 | 35 | 70 | 173 | 149.75 |
| 19 | 47 | 72 | 173 | 124.80 |
| 20 | 43 | 65 | 123 | 124.80 |
| 21 | 54 | 71 | 183 | 149.75 |
| ActLevel | | | | 848.60 |
| | | | | 2071.60 |

## 使用 BY 组和 ID 变量创建自定义布局

在前面的示例中，您可能注意到了 BY 变量的冗余信息。例如，在以下 PROC PRINT 输出中，BY 变量 ActLevel 既在 BY 组之前标识，又在小计中标识。

### 图 6.15 使用 BY 组和 ID 变量创建自定义布局

| 观测数 | 年龄 | 身高 | 体重 | 费用 |
|---|---|---|---|---|
| 2 | 34 | 66 | 152 | 124.80 |
| 4 | 44 | 66 | 140 | 149.75 |
| 5 | 40 | 69 | 163 | 124.80 |
| 7 | 41 | 67 | 141 | 149.75 |
| ActLevel | | | | 549.10 |

要仅显示一次 BY 变量标题，请将 ID 语句和 BY 语句与 SUM 语句一起使用。当 ID 语句指定与 BY 语句相同的变量时，结果如下：

- 隐藏 Obs 列。
- ID 或 BY 变量打印在最左侧的列中。
- 每个 ID 或 BY 值仅在每个 BY 组的开头以及包含该组小计的行上打印一次。

## 示例：ID、BY 和 SUM 语句

ID、BY 和 SUM 语句协同工作以创建以下所示的输出。

```
proc sort data=cert.admit out=work.activity; /* */;
by actlevel;
run;
proc print data=work.activity;
var age height weight fee;
where age>30;
sum fee; /* */;
by actlevel; /* */;
id actlevel;
run;
/* ... */
```

- 1. PROC SORT 步骤按变量 ActLevel 的值对永久 SAS 数据集 Cert.Admit 进行排序。OUT= 选项创建临时 SAS 数据集 Activity。
- 2. SUM 语句为数值变量 Fee 生成列合计。
- 3. BY 语句指定 ActLevel 为 PROC PRINT 用于形成 BY 组的变量。
- 4. ID 语句指定 ActLevel 为替换 Obs 列的变量，每个 BY 组仅列出一次，每个合计列出一次。BY 行被隐藏，ID 语句变量 ActLevel 的值标识每个 BY 组。

## 输出 6.2 创建自定义输出示例输出

### SAS 系统

| ActLevel | 年龄 | 身高 | 体重 | 费用 |
|---|---|---|---|---|
| HIGH | 34 | 66 | 152 | 124.80 |
| | 44 | 66 | 140 | 149.75 |
| | 40 | 69 | 163 | 124.80 |
| | 41 | 67 | 141 | 149.75 |
| HIGH | | | | 549.10 |

| ActLevel | 年龄 | 身高 | 体重 | 费用 |
|---|---|---|---|---|
| LOW | 31 | 61 | 123 | 149.75 |
| | 51 | 71 | 158 | 124.80 |
| | 34 | 73 | 154 | 124.80 |
| | 49 | 64 | 172 | 124.80 |
| | 60 | 71 | 191 | 149.75 |
| LOW | | | | 673.90 |

| ActLevel | 年龄 | 身高 | 体重 | 费用 |
|---|---|---|---|---|
| MOD | 43 | 63 | 137 | 149.75 |
| | 32 | 67 | 151 | 149.75 |
| | 35 | 70 | 173 | 149.75 |
| | 47 | 72 | 173 | 124.80 |
| | 43 | 65 | 123 | 124.80 |
| | 54 | 71 | 183 | 149.75 |
| MOD | | | | 848.60 |
| | | | | 2071.60 |

## 在单独页面上创建小计

作为对 PROC PRINT 报告的另一项增强，可以使用 PAGEBY 语句请求将每个 BY 组打印在单独的页面上。




语法，PAGEBY 语句：

**PAGEBY BY 变量：**

BY 变量标识出现在 PROC PRINT 步骤的 BY 语句中的变量。如果 BY 变量的值发生变化，或者 BY 语句中位于其前面的任何 BY 变量的值发生变化，PROC PRINT 将开始打印新页面。

注意：PAGEBY 语句中指定的变量也必须在 PROC PRINT 步骤的 BY 语句中指定。

## 示例：PAGEBY 语句

PAGEBY 语句将每个 BY 组打印在单独的页面上。以下示例使用 PAGEBY 语句将变量 ActLevel 的 BY 组分别打印在单独的页面上。在 HTML 输出中，BY 组之间用水平线分隔。

```
proc sort data=cert.admit out=work.activity;
  by actlevel;
run;

proc print data=work.activity;
  var age height weight fee;
  where age>30;
  sum fee;
  by actlevel;
  id actlevel;
  pageby actlevel;
run;
```

## 输出 6.3 PAGEBY 示例输出

| ActLevel | 年龄 | 身高 | 体重 | 费用 |
| :--- | :--- | :--- | :--- | :--- |
| HIGH | 34 | 66 | 152 | 124.80 |
| | 44 | 66 | 140 | 149.75 |
| | 40 | 69 | 163 | 124.80 |
| | 41 | 67 | 141 | 149.75 |
| HIGH | | | | 549.10 |

SAS 系统

| ActLevel | 年龄 | 身高 | 体重 | 费用 |
| :--- | :--- | :--- | :--- | :--- |
| LOW | 31 | 61 | 123 | 149.75 |
| | 51 | 71 | 158 | 124.80 |
| | 34 | 73 | 154 | 124.80 |
| | 49 | 64 | 172 | 124.80 |
| | 60 | 71 | 191 | 149.75 |
| LOW | | | | 673.90 |

SAS 系统

| ActLevel | 年龄 | 身高 | 体重 | 费用 |
| :--- | :--- | :--- | :--- | :--- |
| MOD | 43 | 63 | 137 | 149.75 |
| | 32 | 67 | 151 | 149.75 |
| | 35 | 70 | 173 | 149.75 |
| | 47 | 72 | 173 | 124.80 |
| | 43 | 65 | 123 | 124.80 |
| | 54 | 71 | 183 | 149.75 |
| MOD | | | | 848.60 |
| | | | | 2071.60 |

## 在过程输出中指定标题和脚注

### TITLE 和 FOOTNOTE 语句

要使报告更有意义且自解释，您可以在 PROC 步骤之前使用 TITLE 语句为过程输出分配最多 10 个标题。同样，您可以在 PROC 步骤之前使用 FOOTNOTE 语句指定最多 10 个脚注。

提示 由于 TITLE 和 FOOTNOTE 语句是全局语句，您可以将它们放在 PRINT 过程内或之前的任何位置。读取 TITLE 或 FOOTNOTE 语句后，标题和脚注立即分配；它们适用于所有后续输出。

TITLE、FOOTNOTE 语句的语法：

```
TITLE<n> "<text>";
FOOTNOTE<n> "<text>";
```

n 是 1 到 10 之间的数字，用于指定标题或脚注行，'text' 是要显示的实际标题或脚注。标题或脚注的最大长度取决于您的操作环境以及 LINESIZE= 选项的值。

关键字 TITLE 等效于 TITLE1。同样，FOOTNOTE 等效于 FOOTNOTE1。如果未指定标题，默认标题为 The SAS System。除非您指定脚注，否则不会打印脚注。

最佳实践是确保匹配括住标题或脚注文本的引号。

### 示例：创建标题

在以下示例中，两个 TITLE 语句分别指定为第 1 行和第 3 行。这两个 TITLE 语句为 PROC PRINT 输出定义标题。您可以通过在 TITLE 语句中跳过一个数字来在两个标题之间创建空行。

```
title1 'Heart Rates for Patients with';
title1 'Increased Stress Tolerance Levels';
proc print data=cert.stress;
var resthr maxhr rechr;
where tolerance='1';
run;
```

## 输出 6.4 带标题的 PROC PRINT 输出

患者心率
耐压水平升高

| 观察值 | 静息心率 | 最大心率 | 恢复心率 |
|---|---|---|---|
| 2 | 68 | 171 | 133 |
| 3 | 78 | 177 | 139 |
| 8 | 70 | 167 | 122 |
| 11 | 65 | 181 | 141 |
| 14 | 74 | 152 | 113 |
| 15 | 75 | 158 | 108 |
| 20 | 78 | 189 | 138 |

### 示例：创建脚注

在以下示例中，两个 FOOTNOTE 语句分别指定为第 1 行和第 3 行。这两个 FOOTNOTE 语句为 PROC PRINT 输出定义脚注。由于没有 FOOTNOTE2，输出中在 FOOTNOTE1 和 FOOTNOTE3 之间插入了一个空行。

```
footnote1 'Data from Treadmill Tests';
footnote3 '1st Quarter Admissions';
proc print data=cert.stress;
   var resthr maxhr rechr;
   where tolerance='T';
run;
```

脚注出现在过程输出的每个页面底部。请注意，脚注行是从底部向上推的。编号最大的 FOOTNOTE 语句出现在底行。

## 输出 6.5 带脚注的 PROC PRINT 输出

患者心率
耐压水平升高

| 观察值 | 静息心率 | 最大心率 | 恢复心率 |
|---|---|---|---|
| 2 | 68 | 171 | 133 |
| 3 | 78 | 177 | 139 |
| 8 | 70 | 167 | 122 |
| 11 | 65 | 181 | 141 |
| 14 | 74 | 152 | 113 |
| 15 | 75 | 158 | 108 |
| 20 | 78 | 189 | 138 |

跑步机测试数据
第 1 季度入院

## 修改和取消标题和脚注

作为全局语句，TITLE 和 FOOTNOTE 语句将保持有效，直到您修改语句、取消语句或结束 SAS 会话。在以下示例中，在 PROC PRINT 步骤中分配的标题和脚注也会出现在 PROC MEANS 步骤的输出中。

```
title1 'Heart Rates for Patients with';
title2 'Increased Stress Tolerance Levels';
footnote1 'Data from Treadmill Tests';
footnote2 '1st Quarter Admissions';
proc print data=cert.stress;
   var resthr maxhr rechr;
   where tolerance='1';
   run;
proc means data=cert.stress;
   where tolerance='1';
   var resthr maxhr;
   run;
```

## 输出 6.6 带标题和脚注的 PROC PRINT 输出

患者心率
耐压水平升高

| 观察值 | 静息心率 | 最大心率 | 恢复心率 |
|---|---|---|---|
| 2 | 68 | 171 | 133 |
| 3 | 78 | 177 | 139 |
| 8 | 70 | 167 | 122 |
| 11 | 65 | 181 | 141 |
| 14 | 74 | 152 | 113 |
| 15 | 75 | 158 | 108 |
| 20 | 78 | 189 | 138 |

跑步机测试数据

第 1 季度入院

## 输出 6.7 带标题和脚注的 PROC MEANS 输出

患者心率
耐压水平升高

MEANS 过程

| 变量 | N | 均值 | 标准差 | 最小值 | 最大值 |
|---|---|---|---|---|---|
| RestHR | 7 | 72.5714286 | 5.0284903 | 65.0000000 | 78.0000000 |
| MaxHR | 7 | 170.7142657 | 12.9449383 | 152.0000000 | 189.0000000 |

跑步机测试数据
第 1 季度入院

重新定义标题或脚注行将分别取消任何编号更高的标题或脚注行。在以下示例中，在第二个报告中为第 2 行定义标题会自动取消标题行 3。

```
title1 'Heart Rates for Patients with';
title2 'Participation in Exercise Therapy';
footnote1 'Data from Treadmill Tests';
footnote3 '1st Quarter Admissions';
proc print data=cert.therapy;
  var swim WalkJogRun aerclass;
run;
title2 'Report for March';
proc print data=cert.therapy;
run;
```

## 输出 6.8 Cert.Therapy 的 PROC PRINT 输出（仅标题 1 和标题 3，部分输出）

患者心率
参与运动疗法

| 观察值 | 游泳 | 步行/慢跑/跑步 | 有氧课程 |
|---|---|---|---|
| 1 | 14 | 78 | 56 |
| 2 | 19 | 109 | 32 |
| ... 更多观察值 ... | | | |
| 20 | 53 | 65 | 63 |
| 21 | 68 | 49 | 60 |
| 22 | 41 | 70 | 78 |
| 23 | 58 | 44 | 82 |
| 24 | 47 | 57 | 93 |

跑步机测试数据
第 1 季度入院

## 输出 6.9 Cert.Therapy 的 PROC PRINT 输出（仅标题 1 和标题 2，部分输出）

患者心率 3 月报告

| 观察值 | 日期 | 有氧课程 | 步行/慢跑/跑步 | 游泳 |
|---|---|---|---|---|
| 1 | JAN2012 | 56 | 78 | 14 |
| 2 | FEB2012 | 32 | 109 | 19 |

... 更多观察值 ...

| 20 | AUG2013 | 63 | 65 | 53 |
| 21 | SEP2013 | 60 | 49 | 68 |
| 22 | OCT2013 | 78 | 70 | 41 |
| 23 | NOV2013 | 82 | 44 | 58 |
| 24 | DEC2013 | 93 | 57 | 47 |

跑步机测试数据

第 1 季度入院

要取消所有先前的标题或脚注，请指定空 TITLE 或 FOOTNOTE 语句。空 TITLE 或 FOOTNOTE 语句不包含任何数字或文本，并取消当前生效的所有脚注和标题。

```
title1;
footnote1 'Data from Treadmill Tests'; /* */
footnote3 '1st Quarter Admissions'; /* */
proc print data=cert.stress;
var resthr maxhr rechr;
where tolerance='1';
run;
footnote;
proc means data=cert.stress; /* */
where tolerance='1';
var resthr maxhr;
run;
```

- 1. 指定 TITLE1 语句将取消所有先前的标题并取消默认标题 The SAS System。PRINT 过程和 MEANS 过程的输出中不包含任何标题。
- 2. 在 PRINT 过程之前指定 FOOTNOTE1 和 FOOTNOTE3 语句会导致 PROC PRINT 输出中包含脚注。
- 3. 指定空 FOOTNOTE 语句将取消当前生效的先前定义的脚注。





### Output 6.10 带有脚注且无标题的 PROC PRINT 输出

| Obs | RestHR | MaxHR | RecHR |
|---|---|---|---|
| 2 | 68 | 171 | 133 |
| 3 | 78 | 177 | 139 |
| 8 | 70 | 167 | 122 |
| 11 | 65 | 181 | 141 |
| 14 | 74 | 152 | 113 |
| 15 | 75 | 158 | 108 |
| 20 | 78 | 189 | 138 |

跑步机测试数据

第一季度入院人数

### Output 6.11 无脚注且无标题的 PROC MEANS 输出

| Variable | N | Mean | Std Dev | Minimum | Maximum |
|---|---|---|---|---|---|
| RestHR | 7 | 72.5714286 | 5.0284903 | 65.0000000 | 78.0000000 |
| MaxHR | 7 | 170.7142857 | 12.9449383 | 152.0000000 | 189.0000000 |

## 分配描述性标签

### 临时为变量分配标签

要通过为列添加标签来增强 PROC PRINT：

- 使用 LABEL 语句为变量分配描述性标签。
- 在 PROC PRINT 语句中使用 LABEL 选项以指定显示标签。

语法，LABEL 语句：

```
LABEL variable1='label1'
variable2='label2'
... ;
```

标签长度可达 256 个字符。将标签用引号括起来。

提示：LABEL 语句仅适用于其出现的 PROC 步骤。

### 示例：在 PROC PRINT 语句中使用 LABEL 选项

在以下 PROC PRINT 步骤中，变量名 WalkJogRun 将以标签 Walk/Jog/Run 显示。请注意，LABEL 选项位于 PROC PRINT 语句中。

```
proc print data=cert.therapy label;
   label walkjogrun='Walk/Jog/Run';
run;
```

### Output 6.12 带有 LABEL 选项的 PROC PRINT 输出（部分输出）

| Obs | Date | AerClass | Walk/Jog/Run | Swim |
|---|---|---|---|---|
| 1 | JAN2012 | 56 | 78 | 14 |
| 2 | FEB2012 | 32 | 109 | 19 |
| ... more observations. ... | | | | |
| 20 | AUG2013 | 63 | 65 | 53 |
| 21 | SEP2013 | 60 | 49 | 68 |
| 22 | OCT2013 | 78 | 70 | 41 |
| 23 | NOV2013 | 82 | 44 | 58 |
| 24 | DEC2013 | 93 | 57 | 47 |

如果在 PROC PRINT 语句中省略 LABEL 选项，PROC PRINT 将使用列标题的名称 walkjogrun，即使您为变量指定了值。

### 示例：使用多个 LABEL 语句

以下示例说明了多个 LABEL 语句的用法。

```
proc print data=cert.admit label;    /*1*/
   var age height;
   label age='Age of Patient';       /*2*/
   label height='Height in Inches';  /*3*/
run;
```

- 1. 将 LABEL 选项与 PROC PRINT 语句一起使用。如果在 PROC PRINT 语句中省略 LABEL 选项，PROC PRINT 将使用变量名。
- 2. 您可以在单独的 LABEL 语句中分配标签。在此示例中，将变量 Age 标记为 Age of Patients。
- 3. 这是本示例中的第二个 LABEL 语句。将变量 Height 标记为 Height in Inches。

### Output 6.13 带有多个 LABEL 语句的 PROC PRINT 输出（部分输出）

| Obs | Age of Patient | Height in Inches |
|---|---|---|
| 1 | 27 | 72 |
| 2 | 34 | 66 |
| ... more observations... | | |
| 17 | 43 | 65 |
| 18 | 25 | 75 |
| 19 | 22 | 63 |
| 20 | 41 | 67 |
| 21 | 54 | 71 |

### 示例：使用单个 LABEL 语句分配多个标签

您也可以使用单个 LABEL 语句分配多个标签。

```
proc print data=cert.admit label;        /* 41 */
   var actlevel height weight;
   label actlevel='Activity Level',      /* 42 */
         height='Height in Inches',
         weight='Weight in Pounds';
run;
```

- 1. 将 LABEL 选项与 PROC PRINT 语句一起使用。
- 2. 单个 LABEL 语句为三个不同的变量分配三个标签。请注意，在准备关闭 LABEL 语句之前，标签末尾不需要分号。在此示例中，分号位于 Weight 标签的末尾。

### Output 6.14 带有单个 LABEL 语句的 PROC PRINT 输出（部分输出）

| Obs | Activity Level | Height in Inches | Weight in Pounds |
|---|---|---|---|
| 1 | HIGH | 72 | 168 |
| 2 | HIGH | 66 | 152 |
| ... more observations... | | | |
| 17 | MOD | 65 | 123 |
| 18 | HIGH | 75 | 188 |
| 19 | LOW | 63 | 139 |
| 20 | HIGH | 67 | 141 |
| 21 | MOD | 71 | 183 |

## 使用永久分配的标签

当在 PROC 步骤中使用 LABEL 语句时，标签仅适用于该步骤的输出。

但是，在 PROC 步骤中，您也可以使用永久分配的标签。永久标签可以在 DATA 步骤中分配。这些标签与数据集一起保存，并可供引用该数据集的过程重复使用。

例如，以下 DATA 步骤创建数据集 Cert.Paris 并为变量 Date 定义标签。因为 LABEL 语句位于 DATA 步骤内部，所以标签被写入 Cert.Paris 数据集，并可供后续的 PRINT 过程使用。

```
data cert.paris;
   set cert.laguerdia;
   where dest='PAR' and (boarded=155 or boarded=146);
   label date='Departure Date';
run;

proc print data=cert.paris label;
   var date dest boarded;
run;
```

### Output 6.15 使用永久标签

| Obs | Departure Date | Dest | Boarded |
|---|---|---|---|
| 1 | 04MAR2012 | PAR | 146 |
| 2 | 07MAR2012 | PAR | 155 |
| 3 | 04MAR2012 | PAR | 146 |
| 4 | 07MAR2012 | PAR | 155 |

请注意，PROC PRINT 语句仍然需要 LABEL 选项才能显示永久标签。其他 SAS 过程无需其他语句或选项即可显示永久分配的标签。

有关永久分配标签的更多信息，请参见第 9 章“创建和管理变量”，第 141 页。

## 章节测验

为每个问题选择最佳答案。使用附录中的答案键检查您的答案。

1. 以下哪个 PROC PRINT 步骤创建了下面的输出？

| Date | On | Changed | Flight |
|---|---|---|---|
| 04MAR12 | 232 | 18 | 219 |
| 05MAR12 | 160 | 4 | 219 |
| 06MAR12 | 163 | 14 | 219 |
| 07MAR12 | 241 | 9 | 219 |
| 08MAR12 | 183 | 11 | 219 |
| 09MAR12 | 211 | 18 | 219 |
| 10MAR12 | 167 | 7 | 219 |

- a. 
   ```
   proc print data=cert.laguerdia noobs;
   var on changed flight;
   where on>=160;
   run;
   ```
- b. 
   ```
   proc print data=cert.laguerdia;
   var date on changed flight;
   where changed=3;
   run;
   ```
- c. 
   ```
   proc print data=cert.laguerdia label;
   id date;
   var boarded transferred flight;
   label boarded='On' transferred='Changed';
   where flight='219';
   run;
   ```
- d. 
   ```
   proc print cert.laguerdia noobs;
   id date;
   var date on changed flight;
   where flight='219';
   run;
   ```

2. 如果标签未与数据集一起存储，以下哪个 PROC PRINT 步骤是正确的？

- a. 
   ```
   proc print data=cert.totals label;
   label region='Region 8 Yearly Totals';
   run;
   ```
- b. 
   ```
   proc print data=cert.totals;
   label region='Region 8 Yearly Totals';
   run;
   ```
- c. 
   ```
   proc print data cert.totals label noobs;
   run;
   ```
- d. 
   ```
   proc print cert.totals label;
   run;
   ```

3. 以下哪个语句从数据集中仅选择变量 Style 的值为 RANCH、SPLIT 或 TWOSTORY 的观测值？

- a. where style='RANCH' or 'SPLIT' or 'TWOSTORY';
- b. where style in 'RANCH' or 'SPLIT' or 'TWOSTORY';
- c. where style in (RANCH, SPLIT, TWOSTORY);
- d. where style in ('RANCH', 'SPLIT', 'TWOSTORY');

4. 如果要对数据进行排序并创建名为 Calc 的临时数据集来存储排序后的数据，应提交以下哪个步骤？

- a. 
   ```
   proc sort data=work.calc out=finance.dividend;
   run;
   ```
- b. 
   ```
   proc sort dividend out=calc;
   by account;
   run;
   ```
- c. 
   ```
   proc sort data=finance.dividend out=work.calc;
   by account;
   run;
   ```
- d. 
   ```
   proc sort from finance.dividend to calc;
   by account;
   run;
   ```

5. 可以在 PROC PRINT 步骤中使用以下哪个语句来创建此输出？

| Month | Instructors | AerClass | WalkJogRun | Swim |
|---|---|---|---|---|
| 1 | 1 | 37 | 91 | 83 |
| 2 | 2 | 41 | 102 | 27 |
| 3 | 1 | 52 | 98 | 19 |
| 4 | 1 | 61 | 118 | 22 |
| 5 | 3 | 49 | 88 | 29 |
| 6 | 2 | 24 | 101 | 54 |
| 7 | 1 | 45 | 91 | 69 |
| 8 | 2 | 63 | 65 | 53 |
| 9 | 1 | 60 | 49 | 68 |
| 10 | 1 | 78 | 70 | 41 |
| 11 | 3 | 82 | 44 | 58 |
| 12 | 2 | 93 | 57 | 47 |
| | 20 | 685 | 974 | 570 |

- a. var month instructors aerclass walkjogrun swim;
   sum instructors aerclass walkjogrun swim;
- b. var instructors aerclass walkjogrun swim;
   sum instructors aerclass walkjogrun swim;
- c. var month instructors aerclass;
   sum instructors aerclass walkjogrun swim;
- d. 以上全部

6. 如果提交以下程序，会发生什么情况？

```
proc sort data=cert.diabetes;
run;
proc print data=cert.diabetes;
   var age height weight pulse;
   where sex='F';
run;
```

- a. PROC PRINT 步骤运行成功，按排序顺序打印观测值。
- b. PROC SORT 步骤会永久排序输入数据集。
- c. PROC SORT 步骤生成错误并停止处理，但 PROC PRINT 步骤运行成功，按原始（未排序）顺序打印观测值。
- d. PROC SORT 步骤运行成功，但 PROC PRINT 步骤生成错误并停止处理。

7. 如果提交以下程序，它会创建哪个输出？

```
proc sort data=cert.loans out=work.loans;
   by months amount;
run;
```





```
proc print data=work.loans noobs;
var months amount payment;
sum amount payment;
where months<=360;
run;
```

### a.

| 月数 | 金额 | 付款额 |
|---|---|---|
| 12 | $3,500 | $308.52 |
| 24 | $8,700 | $403.47 |
| 36 | $10,000 | $325.02 |
| 48 | $5,000 | $128.02 |
| 60 | $18,500 | $393.07 |
| 60 | $22,000 | $467.43 |
| | $67,700 | $2,025.53 |

### b.

| 月数 | 金额 | 付款额 |
|---|---|---|
| 12 | $3,500 | $308.52 |
| 24 | $8,700 | $403.47 |
| 36 | $10,000 | $325.02 |
| 48 | $5,000 | $128.02 |
| 60 | $18,500 | $393.07 |
| 60 | $22,000 | $467.43 |
| | $67,700 | $2,025.53 |

### c.

| 月数 | 金额 | 付款额 |
|---|---|---|
| 12 | $3,500 | $308.52 |
| 48 | $5,000 | $128.02 |
| 60 | $18,500 | $393.07 |
| 24 | $8,700 | $403.47 |
| 36 | $10,000 | $325.02 |
| 60 | $22,000 | $467.43 |
| | $67,700 | $2,025.53 |

### d.

| 月数 | 金额 | 付款额 |
|---|---|---|
| 12 | $3,500 | $308.52 |
| 24 | $8,700 | $403.47 |
| 36 | $10,000 | $325.02 |
| 48 | $5,000 | $128.02 |
| 60 | $18,500 | $393.07 |
| 60 | $22,000 | $467.43 |
| | $67,700 | $2,025.53 |

### 8. 下面哪条语句同时满足以下两个条件？

- 金额小于或等于 $5000。
- 账户号为 101-1092 或利率等于 0.095。

a. where amount <= 5000 and account='101-1092' or rate = 0.095;
b. where (amount le 5000 and account='101-1092') or rate = 0.095;
c. where amount <= 5000 and (account='101-1092' or rate eq 0.095);
d. where amount <= 5000 or account='101-1092' and rate = 0.095;

### 9. PROC PRINT 默认显示什么？

a. PROC PRINT 不会创建默认报表；您必须指定要显示的行和列。
b. PROC PRINT 显示数据集中的所有观测值和变量。如果需要额外的观测值编号列，可以请求添加。
c. PROC PRINT 按以下顺序显示列：观测值编号列、所有字符变量和所有数值变量。
d. PROC PRINT 显示数据集中的所有观测值和变量，最左侧有一个观测值编号列，变量按其在数据集中出现的顺序排列。

# 第 7 章 理解 DATA 步骤处理

- SAS 如何处理程序 .................... 109
- 编译阶段 ............................ 112
- 程序数据向量 (PDV) .................... 112
- 语法检查 .............................. 112
- 数据集变量 ........................... 112
- SAS 数据集的描述部分 ....... 113
- 执行阶段 .............................. 115
- 初始化变量 ....................... 115
- SET 语句 ................................ 115
- 顺序处理语句 .............. 115
- DATA 步骤结束 ......................... 116
- DATA 步骤迭代 .................. 117
- 文件结束标记 ........................... 119
- 执行阶段结束 ................... 119
- 调试 DATA 步骤 ........................ 120
- 诊断编译阶段的错误 ... 120
- 诊断执行阶段的错误 ..... 121
- 调试数据错误 ........................ 121
- 使用赋值语句清理无效数据 ... 123
- 测试您的程序 ........................ 125
- 限制观测值 ........................ 125
- 示例：在 SAS 日志中查看执行情况 .... 125
- 章节测验 ................................. 126

### SAS 如何处理程序

当您提交 DATA 步骤时，SAS 会处理该 DATA 步骤并创建一个新的 SAS 数据集。SAS DATA 步骤分两个阶段处理：

### 图 7.1 DATA 步骤处理

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_116_0.png)

当您提交 DATA 步骤以供执行时，SAS 会检查 SAS 语句的语法并对其进行编译。在此阶段，SAS 会识别每个新变量的类型和长度，并确定对变量的每个后续引用是否需要进行变量类型转换。在编译阶段，SAS 会创建以下项目：

- 程序数据向量 (PDV)
- 描述信息

编译阶段完成后，会创建新数据集的描述部分。

默认情况下，简单的 DATA 步骤为正在创建的每个观测值迭代一次。简单 DATA 步骤执行阶段的操作流程如下：

1. DATA 步骤以 DATA 语句开始。每次执行 DATA 语句时，DATA 步骤的新迭代即开始，自动变量 _N_ 加 1。_N_ 自动变量表示 DATA 步骤已迭代的次数。
2. SAS 在程序数据向量 (PDV) 中将新创建的程序变量设置为缺失值。
3. SAS 直接从 SAS 数据集读取一个观测值到 PDV 中。您可以使用 MERGE、SET、MODIFY 或 UPDATE 语句读取记录。
4. SAS 顺序执行后续的任何编程语句并更新 PDV。
5. 当 SAS 执行 DATA 步骤中的最后一条语句时，所有值（临时变量和标记为删除的变量除外）将作为单个观测值写入数据集。请注意，使用 SET、MERGE、MODIFY 或 UPDATE 语句读取的变量在此处不会重置为缺失值。
6. SAS 计算另一次迭代，读取下一个观测值，并为当前观测值执行后续编程语句。
7. 当 SAS 在 SAS 数据集中遇到文件结束标记时，DATA 步骤终止。

图 7.2 显示了读取原始数据时 DATA 步骤处理的一般流程。

### 图 7.2 DATA 步骤处理的编译阶段和执行阶段

编译 SAS 语句（包括语法检查）

- 创建
  - 程序数据向量 (PDV)
  - 描述信息

### 编译阶段

### 执行阶段

以 DATA 语句开始（计算迭代次数）。

在 PDV 中将变量值设置为缺失值。

直接将观测值读取并存储到 PDV 中。

将观测值写入 SAS 数据集，标记为删除的除外。

顺序执行后续编程语句并更新 PDV。

文件结束标记

是否还有要读取的记录？

返回到 SAS DATA 步骤的开头。SAS 计算另一次迭代，读取并执行。

SAS 确认已读取输入数据文件，并显示数据集中的观测值和变量数量。

### 编译阶段

### 程序数据向量 (PDV)

PDV 是内存中的一个逻辑区域，SAS 在其中一次构建一个观测值来生成数据集。当程序执行时，SAS 读取数据值或通过执行 SAS 语言语句来创建数据值。数据值被分配给 PDV 中相应的变量。从此处，SAS 将值作为单个观测值写入 SAS 数据集。

除了数据集变量和计算变量外，PDV 还包含以下自动变量：

- _N_ 变量，用于计算 DATA 步骤迭代的次数。
- _ERROR_ 变量，用于指示执行期间由数据引起的错误。当没有错误时，_ERROR_ 的值为 0。当发生错误时（无论是一个错误还是多个错误），值将设置为 1。默认值为 0。

注意：SAS 不会将这些变量写入输出数据集。

### 语法检查

在编译阶段，SAS 会扫描 DATA 步骤中的每条语句，查找语法错误。示例如下：

- 缺失或拼写错误的关键字
- 无效的变量名
- 缺失或无效的标点符号
- 无效的选项

### 数据集变量

在编译 SET 语句时，PDV 中会为新数据集中的每个变量添加一个槽位。通常，变量属性（如长度和类型）在首次遇到变量时确定。

```
data work.update;
set cert.invent;
Total=instock+backord;
SalePrice=(CostPerUnit*0.65)+CostPerUnit;
format CostPerUnit SalePrice dollar6.2;
run;
```

### 图 7.3 程序数据向量

程序数据向量

| 项目 | ID 编号 | 库存 | 积压订单 | 单位成本 | | | N_ | _ERROR_ |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |





在 DATA 步中，通过赋值语句创建的任何变量也会添加到 PDV。例如，下面的赋值语句创建了两个变量，Total 和 SalePrice。在语句编译时，变量会被添加到 PDV。变量的属性由语句中的表达式确定。因为表达式包含算术运算符并生成数值，Total 和 SalePrice 被定义为数值变量，并被分配默认长度 8。

```
data work.update;
   set cert.invent;
   Total=InStock+BackOrd;
   SalePrice=(CostPerUnit*0.65)+CostPerUnit;
   format CostPerUnit SalePrice dollar6.2;
run;
```

### 图 7.4 程序数据向量

| 项目 | ID 编号 | 库存 | 欠货 | 单位成本 | 总计 | 销售价格 | _N_ | _ERROR_ |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |

## SAS 数据集的描述部分

描述部分是 SAS 为每个 SAS 数据集创建和维护的信息，包括数据集属性和变量属性。示例如下：

- 数据集的名称及其成员类型
- 创建数据集的日期和时间
- 变量的名称、数据类型（字符或数值）和长度

扩展属性描述信息由用户定义，包括属性名称、变量名称和属性值。描述信息还包含有关扩展属性的信息（如果在数据集中定义）。您可以使用 CONTENTS 过程来显示描述信息。

```
proc contents data=work.update;
run;
```

### 图 7.5 CONTENTS 过程输出：数据集描述详细信息

| 数据集名称 | WORK.UPDATE | 观测数 | 9 |
| 成员类型 | DATA | 变量数 | 7 |
| 引擎 | V9 | 索引数 | 0 |
| 创建时间 | 07/25/2018 15:13:34 | 观测长度 | 64 |
| 上次修改时间 | 07/25/2018 15:13:34 | 已删除观测数 | 0 |
| 保护 | | 压缩 | NO |
| 数据集类型 | | 已排序 | NO |
| 标签 | | | |
| 数据表示 | WINDOWS_64 | | |
| 编码 | wlatin1 Western (Windows) | | |

| 引擎/主机依赖信息 | |
| 数据集页面大小 | 65536 |
| 数据集页面数 | 1 |
| 第一个数据页面 | 1 |
| 每页最大观测数 | 1021 |
| 第一个数据页面中的观测数 | 9 |
| 数据集修复次数 | 0 |
| ExtendObsCounter | YES |
| 文件名 | C:\Users\Student1\SAS Temporary Files\TD18132_D7C049_update sas7bdat |
| 创建的发行版 | 9.0401M4 |
| 创建的主机 | X64_10PRO |
| 所有者名称 | Student1 |
| 文件大小 | 128KB |
| 文件大小（字节） | 131072 |

| # | 变量 | 类型 | 长度 | 格式 |
| 4 | BackOrd | Num | 8 | |
| 5 | CostPerUnit | Num | 8 | DOLLAR6.2 |
| 2 | IDnum | Char | 5 | |
| 3 | InStock | Num | 8 | |
| 1 | Item | Char | 13 | |
| 7 | SalePrice | Num | 8 | DOLLAR6.2 |
| 6 | Total | Num | 8 | |

此时，数据集包含输入数据集和赋值语句中定义的六个变量。_N_ 和 _ERROR_ 不会写入数据集。因为 DATA 步尚未执行，所以没有观测值。在执行期间，每个原始数据记录都会被处理，然后作为观测值写入数据集。

## 执行阶段

### 初始化变量

在执行阶段开始时，_N_ 的值为 1。因为没有数据错误，_ERROR_ 的值为 0。

```
data work.update;
set cert.invent;
Total=InStock+BackOrd;
SalePrice=(CostPerUnit*0.65)+CostPerUnit;
format CostPerUnit SalePrice dollar6.2;
run;
```

### 图 7.6 程序数据向量：初始化变量

| 项目 | ID 编号 | 库存 | 欠货 | 单位成本 | 总计 | 销售价格 | _N_ | _ERROR_ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| | | • | • | • | • | • | 1 | 0 |

其余变量初始化为缺失值。缺失的数值用句点表示，缺失的字符值用空格表示。

### SET 语句

SET 语句标识输入数据集的位置。列按其在输入表中出现的顺序添加到 PDV。属性从输入表继承。

```
data work.update;
set cert.invent;
Total=InStock+BackOrd;
SalePrice=(CostPerUnit*0.65)+CostPerUnit;
format CostPerUnit SalePrice dollar6.2;
run;
```

### 顺序处理语句

SET 语句之后，SAS 顺序执行其余语句并更新 PDV 中的值。

```
data work.update;
set cert.invent;
Total=InStock+BackOrd;
SalePrice=(CostPerUnit*0.65)+CostPerUnit;
format CostPerUnit SalePrice dollar6.2;
run;
```

- 1 SAS 处理第一个赋值语句以创建新变量 Total。InStock 和 BackOrd 的值相加以创建 Total 的值。有关 PDV 如何处理第一个赋值语句的可视化表示，请参见下图 7.7。

- 2 SAS 处理第二个赋值语句以创建新变量 SalePrice。CostPerUnit 的值乘以 0.65，然后将结果值加到 CostPerUnit 的值上以创建 SalePrice 的值。有关 PDV 如何处理第二个赋值语句的可视化表示，请参见下图 7.8。

### 图 7.7 PDV：创建新变量 Total

| 项目 | ID 编号 | 库存 | 欠货 | 单位成本 | 总计 | 销售价格 | _N_ | _ERROR_ |
|---|---|---|---|---|---|---|---|---|
| Bird Feeder | LG088 | 3 | 20 | $5.00 | 23 | . | 1 | 0 |

### 图 7.8 PDV：创建新变量 SalePrice

| 项目 | ID 编号 | 库存 | 欠货 | 单位成本 | 总计 | 销售价格 | _N_ | _ERROR_ |
|---|---|---|---|---|---|---|---|---|
| Bird Feeder | LG088 | 3 | 20 | $5.00 | 23 | $8.25 | 1 | 0 |

SAS 将值添加到 PDV 之前，会先应用每个变量的格式。

### DATA 步结束

在 DATA 步结束时，会发生多个操作。首先，PDV 中的值作为第一个观测值写入输出数据集。

```
data work.update;
set cert.invent;
Total=InStock+BackOrd;
SalePrice=(CostPerUnit*0.65)+CostPerUnit;
format CostPerUnit SalePrice dollar6.2;
run;
```

### 图 7.9 程序数据向量和输出数据集

| 项目 | ID 编号 | 库存 | 欠货 | 单位成本 | 总计 | 销售价格 | _N_ | _ERROR_ |
|---|---|---|---|---|---|---|---|---|
| Bird Feeder | LG088 | 3 | 20 | $5.00 | 23 | $8.25 | 1 | 0 |

| 观测数 | 项目 | ID 编号 | 库存 | 欠货 | 单位成本 | 总计 | 销售价格 |
|---|---|---|---|---|---|---|---|
| 1 | Bird Feeder | LG088 | 3 | 20 | $5.00 | 23 | $8.25 |

接下来，控制权返回到 DATA 步的顶部，_N_ 的值从 1 递增到 2。最后，PDV 中的变量值重置为缺失值。请注意，自动变量 _ERROR_ 会在必要时重置为 0。

```
data work.update;
set cert.invent;
Total=InStock+BackOrd;
SalePrice=(CostPerUnit*0.65)+CostPerUnit;
format CostPerUnit SalePrice dollar6.2;
run;
```

### 图 7.10 程序数据向量和输出数据集

| 项目 | ID 编号 | 库存 | 欠货 | 单位成本 | 总计 | 销售价格 | _N_ | _ERROR_ |
|---|---|---|---|---|---|---|---|---|
| Bird Feeder | LG088 | 3 | 20 | $5.00 | . | . | 2 | 0 |

| 观测数 | 项目 | ID 编号 | 库存 | 欠货 | 单位成本 | 总计 | 销售价格 |
|---|---|---|---|---|---|---|---|
| 1 | Bird Feeder | LG088 | 3 | 20 | $5.00 | 23 | $8.25 |

### DATA 步的迭代

您可以看到，DATA 步的工作方式类似于循环，重复执行语句以逐个读取数据值并创建观测值。在第二次迭代开始时，_N_ 的值为 2，_ERROR_ 仍为 0。每个循环（或执行周期）称为一次迭代。

### 图 7.11 DATA 步的迭代

```
data work.update;
   set cert.invent;
   Total=InStock+BackOrd;
   SalePrice=(CostPerUnit*0.65)+CostPerUnit;
   format CostPerUnit SalePrice dollar6.2;
run;
```

当 SET 语句第二次执行时，输入表中的第二条记录的值会被读入 PDV。

### 图 7.12 程序数据向量和输出数据集

| 项目 | ID 编号 | 库存 | 欠货 | 单位成本 | 总计 | 销售价格 | _N_ | _ERROR_ |
|---|---|---|---|---|---|---|---|---|
| 6 Glass Mugs | SB082 | 6 | 12 | $1.50 | . | . | 2 | 0 |

| 观测数 | 项目 | ID 编号 | 库存 | 欠货 | 单位成本 | 总计 | 销售价格 |
|---|---|---|---|---|---|---|---|
| 2 | 6 Glass Mugs | SB082 | 6 | 12 | $1.50 | 18 | $2.48 |

接下来，根据 InStock 和 BackOrd 的当前值计算 Total 的值。

```
data work.update;
   set cert.invent;
   Total=InStock+BackOrd;
   SalePrice=(CostPerUnit*0.65)+CostPerUnit;
   format CostPerUnit SalePrice dollar6.2;
run;





## 图 7.13 程序数据向量和输出数据集

**程序数据向量**

| 项目 | IDnum | InStock | BackOrd | CostPerUnit | Total | SalePrice | _N_ | _ERROR_ |
|---|---|---|---|---|---|---|---|---|
| 6 个玻璃杯 | SB082 | 6 | 12 | $1.50 | 18 | . | 2 | 0 |

**SAS 数据集 Work.Update 输出**

| Obs | 项目 | IDnum | InStock | BackOrd | CostPerUnit | Total | SalePrice |
|---|---|---|---|---|---|---|---|
| 2 | 6 个玻璃杯 | SB082 | 6 | 12 | $1.50 | 18 | $2.48 |

接下来，SalePrice 的值基于 CostPerUnit 的值计算，乘以 0.65，然后加上 CostPerUnit 的值。

```
data work.update;
  set cert.invent;
  Total=instock+backord;
  SalePrice=(CostPerUnit*0.65)+CostPerUnit;
  format CostPerUnit SalePrice dollar6.2;
run;
```

## 图 7.14 程序数据向量和输出数据集

**程序数据向量**

| 项目 | IDnum | InStock | BackOrd | CostPerUnit | Total | SalePrice | _N_ | _ERROR_ |
|---|---|---|---|---|---|---|---|---|
| 6 个玻璃杯 | SB082 | 6 | 12 | $1.50 | 18 | $2.48 | 2 | 0 |

**SAS 数据集 Work.Update 输出**

| Obs | 项目 | IDnum | InStock | BackOrd | CostPerUnit | Total | SalePrice |
|---|---|---|---|---|---|---|---|
| 2 | 6 个玻璃杯 | SB082 | 6 | 12 | $1.50 | 18 | $2.48 |

RUN 语句表示 DATA 步循环的结束。在 DATA 步底部，PDV 中的值作为第二个观测值写入数据集。

```
data work.update;
  set cert.invent;
  Total=instock+backord;
  SalePrice=(CostPerUnit*0.65)+CostPerUnit;
  format CostPerUnit SalePrice dollar6.2;
run;
```

接下来，_N_ 的值从 2 递增到 3，控制返回到 DATA 步顶部，Item、IDnum、InStock、BackOrd、CostPerUnit、Total 和 SalePrice 的值被重置为缺失值。

```
data work.update;
  set cert.invent;
  Total=instock+backord;
  SalePrice=(CostPerUnit*0.65)+CostPerUnit;
  format CostPerUnit SalePrice dollar6.2;
run;
```

## 图 7.15 程序数据向量和输出数据

| 项目 | IDnum | InStock | BackOrd | CostPerUnit | Total | SalePrice | _N_ | _ERROR_ |
|---|---|---|---|---|---|---|---|---|
| | | . | . | . | . | . | 3 | 0 |

| Obs | 项目 | IDnum | InStock | BackOrd | CostPerUnit | Total | SalePrice |
|---|---|---|---|---|---|---|---|
| 1 | 鸟食器 | LG088 | 3 | 20 | $5.00 | 23 | $8.25 |
| 2 | 6 个玻璃杯 | SB082 | 6 | 12 | $1.50 | 18 | $2.48 |

当 PROC IMPORT 读取原始数据时，SAS 在每次执行周期开始时将 DATA 步中每个变量的值设置为缺失值，但以下情况除外：

- RETAIN 语句中命名的变量
- 在求和语句中创建的变量
- 自动变量

相比之下，当从 SAS 数据集读取变量时，SAS 仅在 DATA 步第一次执行周期之前将值设置为缺失值。因此，变量会保留其值，直到有新值可用（例如，通过赋值语句或通过下一次执行 SET 或 MERGE 语句）。在 SET 或 MERGE 语句中使用选项创建的变量也会在执行周期之间保留其值。

## 文件结束标记

执行阶段以这种方式继续，直到在输入数据文件中达到文件结束标记。当输入数据文件中没有更多记录可读取时，新数据集的数据部分即完成，DATA 步停止。

这是 SAS 创建的输出数据集：

## 图 7.16 SAS 数据集 Work.Update

| Obs | 项目 | IDnum | InStock | BackOrd | CostPerUnit | Total | SalePrice |
|---|---|---|---|---|---|---|---|
| 1 | 鸟食器 | LG088 | 3 | 20 | $5.00 | 23 | $8.25 |
| 2 | 6 个玻璃杯 | SB082 | 6 | 12 | $1.50 | 18 | $2.48 |
| 3 | 玻璃托盘 | BQ049 | 12 | 6 | $2.50 | 18 | $4.13 |
| 4 | 加厚衣架 | MN256 | 15 | 6 | $2.00 | 21 | $3.30 |
| 5 | 珠宝盒 | AJ498 | 23 | 0 | $6.50 | 23 | $10.73 |
| 6 | 红色围裙 | AQ072 | 9 | 12 | $1.00 | 21 | $1.65 |
| 7 | 水晶花瓶 | AQ672 | 27 | 0 | $7.00 | 27 | $11.55 |
| 8 | 野餐篮 | LS530 | 21 | 0 | $3.50 | 21 | $5.78 |
| 9 | 挂钟 | AN910 | 2 | 10 | $11.50 | 12 | $18.98 |

## 执行阶段结束

在执行阶段结束时，SAS 日志确认已读取输入数据文件，并显示数据集中的观测值数和变量数。

## 日志 7.1 SAS 日志

```
NOTE: There were 9 observations read from the data set
CERT.INVENT.
NOTE: The data set WORK.UPDATE has 9 observations and 7
variables.
```

请回顾，您可以使用 PRINT 过程显示数据集。

```
proc print data=work.update;
run;
```

## 输出 7.1 PRINT 过程的输出

| Obs | 项目 | IDnum | InStock | BackOrd | CostPerUnit | Total | SalePrice |
|---|---|---|---|---|---|---|---|
| 1 | 鸟食器 | LG088 | 3 | 20 | $5.00 | 23 | $8.25 |
| 2 | 6 个玻璃杯 | SB082 | 6 | 12 | $1.50 | 18 | $2.48 |
| 3 | 玻璃托盘 | BQ049 | 12 | 6 | $2.50 | 18 | $4.13 |
| 4 | 加厚衣架 | MN256 | 15 | 6 | $2.00 | 21 | $3.30 |
| 5 | 珠宝盒 | AJ498 | 23 | 0 | $6.50 | 23 | $10.73 |
| 6 | 红色围裙 | AQ072 | 9 | 12 | $1.00 | 21 | $1.65 |
| 7 | 水晶花瓶 | AQ672 | 27 | 0 | $7.00 | 27 | $11.55 |
| 8 | 野餐篮 | LS530 | 21 | 0 | $3.50 | 21 | $5.78 |
| 9 | 挂钟 | AN910 | 2 | 10 | $11.50 | 12 | $18.98 |

## 调试 DATA 步

## 诊断编译阶段中的错误

在编译阶段检测到的错误包括：

- 拼写错误的关键字和数据集名称
- 不平衡的引号
- 无效选项

在编译阶段，SAS 可以解释某些语法错误（例如将关键字 DATA 拼写为 DAAT）。如果无法解释错误，SAS 将执行以下操作：

- 在 SAS 日志中打印单词 ERROR 后跟错误消息
- 编译但不执行发生错误的步骤，并打印以下消息：
- NOTE: The SAS System stopped processing this step because of errors.

有些错误由 SAS 打印的消息完全解释；其他错误消息则不那么容易解释。例如，因为 SAS 语句是自由格式的，当您未以分号结束 SAS 语句时，SAS 无法检测错误。

## 诊断执行阶段中的错误

当 SAS 在执行阶段检测到错误时，根据错误类型，可能会出现以下情况：

- SAS 日志中显示注释、警告或错误消息。
- SAS 日志中显示 PDV 中存储的值。
- 步骤的处理继续或停止。

## 调试数据错误

请回顾，当数据值不适合程序中指定的 SAS 语句时，就会发生数据错误。SAS 在程序执行期间检测数据错误。当检测到数据错误时，SAS 继续执行程序。

一般来说，SAS 过程分析数据、生成输出或管理 SAS 文件。此外，SAS 过程可用于检测无效数据。除了 PRINT 过程显示缺失值外，以下过程可用于检测无效数据：

- PROC FREQ
- PROC MEANS

FREQ 过程通过查看不同值来检测无效的字符和数值。您可以使用 PROC FREQ 识别任何未赋予预期值的变量。

```
Syntax, FREQ procedure:
PROC FREQ DATA=SAS-data-set <NLEVELS>;
TABLES variable(s);
RUN;
```

- NLEVELS 选项显示一个表，提供 TABLES 语句中命名的每个变量的不同值的数量。
- TABLES 语句根据指定的变量数量指定要生成的频数表。

在以下示例中，数据集中包含变量 Gender 和 Age 的无效字符。PROC FREQ 显示变量的不同值，因此对于查找数据中的无效值很有用。您可以将 PROC FREQ 与 TABLES 语句结合使用，为特定变量生成频数表。

```
proc freq data=cert.pats;
tables Gender Age;
run;
```

在以下图中，请注意 Gender 的有效值（M 和 F）和无效值（G），以及 Age 的有效值和无效值（202）。在 Gender 和 Age 的 FREQ 表中，一个观测值中的数据需要清理。





## 输出 7.2 FREQ 过程输出

| 性别 | 频数 | 百分比 | 累计频数 | 累计百分比 |
|---|---|---|---|---|
| F | 10 | 66.67 | 10 | 66.67 |
| G | 2 | 13.33 | 12 | 80.00 |
| M | 3 | 20.00 | 15 | 100.00 |

| 年龄 | 频数 | 百分比 | 累计频数 | 累计百分比 |
|---|---|---|---|---|
| 16 | 1 | 6.67 | 1 | 6.67 |
| 18 | 1 | 6.67 | 2 | 13.33 |
| 39 | 2 | 13.33 | 4 | 26.67 |
| 40 | 1 | 6.67 | 5 | 33.33 |
| 42 | 1 | 6.67 | 6 | 40.00 |
| 48 | 1 | 6.67 | 7 | 46.67 |
| 56 | 1 | 6.67 | 8 | 53.33 |
| 57 | 1 | 6.67 | 9 | 60.00 |
| 59 | 1 | 6.67 | 10 | 66.67 |
| 60 | 1 | 6.67 | 11 | 73.33 |
| 63 | 1 | 6.67 | 12 | 80.00 |
| 64 | 1 | 6.67 | 13 | 86.67 |
| 116 | 1 | 6.67 | 14 | 93.33 |
| 202 | 1 | 6.67 | 15 | 100.00 |

MEANS 过程也可用于验证数据，因为它生成显示描述性统计量的汇总报告。例如，PROC MEANS 可以显示特定变量的值是否在预期范围内。

### MEANS 过程语法：

```
PROC MEANS DATA=SAS-data-set <statistics>;
VAR variable(s);
RUN;
```

- 可在 PROC MEANS 语句中以选项形式指定要显示的统计量。
- VAR 语句指定分析变量及其在结果中的顺序。

使用与前面示例相同的数据集，您可以提交 PROC MEANS 以确定所有测试对象的年龄是否在合理范围内。请注意，VAR 语句指定了该特定变量（Age），以获取数据值的统计信息或范围。

```
proc means data=cert.pats;
var Age;
run;
```

## 输出 7.3 MEANS 过程输出

| 观测数 | 均值 | 标准差 | 最小值 | 最大值 |
|---|---|---|---|---|
| 15 | 61.2666667 | 45.3375698 | 16.0000000 | 202.0000000 |

## 使用赋值语句清理无效数据

在识别到无效数据时，可以使用赋值语句或条件子句以编程方式清理无效数据。

例如，如果输入数据包含某个字段，而该字段包含无效值，则可以使用赋值语句清理数据。为避免覆盖原始数据集，可以使用 DATA 语句创建新数据集。新数据集包含原始数据集中的所有数据，以及无效数据的正确值。

以下示例假设输入数据中 Gender 具有无效值 'G'。此错误可能是数据录入错误造成的。如果 'G' 实际上应为 'M'，则可以使用赋值语句配合 IF-THEN 语句来纠正 Gender 的无效数据：

```
data work.pats_clean;
   set cert.pats;
   gender=upcase(Gender);
   if Gender='G' then Gender='M';
run;
proc print data=work.pats_clean;
run;
```

请注意，有两个观测值的 Age 包含无效值。这些值超过了最大值 100。可以通过指定变量 ID 来唯一标识每个观测值。在检查每个观测值中的出生日期并确定 Age 的正确值后，可以通过插入 IF-THEN-ELSE 语句来更改数据：

```
data work.clean_data;
   set cert.pats;
   gender=upcase(Gender);
   if Gender='G' then Gender='M';
   if id=1147 then age=65;
   else if id=5277 then age=75;
run;
proc print data=work.clean_data;
run;
```

## 输出 7.4 Work.Clean_Data 数据集的 PROC PRINT 输出

| 观测数 | ID | 性别 | 年龄 |
|---|---|---|---|
| 1 | 1129 | F | 48 |
| 2 | 1147 | M | 65 |
| 3 | 1387 | F | 57 |
| 4 | 2304 | F | 16 |
| 5 | 2486 | F | 63 |
| 6 | 4759 | F | 60 |
| 7 | 5277 | F | 75 |
| 8 | 5438 | F | 42 |
| 9 | 6745 | M | 18 |
| 10 | 6488 | F | 59 |
| 11 | 8045 | M | 40 |
| 12 | 8125 | M | 39 |
| 13 | 9012 | F | 39 |
| 14 | 9125 | F | 56 |
| 15 | 9968 | M | 64 |

确保输出数据集包含有效数据的另一种方法是，以编程方式识别无效数据，并从输出数据集中删除关联的观测值：

```
data work.clean_data;
   set cert.pats;
   gender=upcase(Gender);
   if Gender='G' then Gender='M';
   if Age>=110 then delete;
   run;
proc print data=work.clean_data;
run;
```

## 输出 7.5 删除观测值后的 Work.Clean_Data 数据集的 PROC PRINT 输出

| 观测数 | ID | 性别 | 年龄 |
|---|---|---|---|
| 1 | 1129 | F | 48 |
| 2 | 1387 | F | 57 |
| 3 | 2304 | F | 16 |
| 4 | 2486 | F | 63 |
| 5 | 4759 | F | 60 |
| 6 | 5438 | F | 42 |
| 7 | 6745 | M | 18 |
| 8 | 6488 | F | 59 |
| 9 | 8045 | M | 40 |
| 10 | 8125 | M | 39 |
| 11 | 9012 | F | 39 |
| 12 | 9125 | F | 56 |
| 13 | 9968 | M | 64 |

## 测试您的程序

## 限制观测值

请记住，可以在 SET 语句中使用 OBS= 选项，以限制 DATA 步骤执行期间读取或创建的观测值数量。

```
data work.limitobs;
   set cert.invent (obs=10);
   total=instock+backorder;
run;
```

处理时，此 DATA 步骤会创建带有变量但仅包含 10 个观测值的 Work.LimitObs 数据集。

## 示例：在 SAS 日志中查看执行过程

您可以在 SAS 日志中查看执行过程。使用 PUTLOG 语句在 SAS 日志中打印 PDV。这样，您可以在控制从一条记录转到下一条记录时查看执行过程。您还可以将 PUTLOG 语句放在 FORMAT 语句之前，以查看变量是如何被填充的。

```
data work.update;
   set cert.invent;
   putlog 'PDV After SET Statement';
   putlog _all_;
   Total=instock+backorder;
   SalePrice=(CostPerUnit*0.65)+CostPerUnit;
   format CostPerUnit SalePrice dollar 6.2;
run;
```

## 日志 7.2 SAS 日志

```
PDV After SET Statement
Item=Bird Feeder IDNum=LG088 InStock=3 BackOrd=20
CostPerUnit=$5.00 Totals= . SalePrices= . _ERROR_=0 _N_=1

PDV After SET Statement
Item=6 Glass Mugs IDNum=SB082 InStock=6 BackOrd=12
CostPerUnit=$1.50 Totals= . SalePrices= . _ERROR_=0 _N_=2

PDV After SET Statement
Item=Glass Tray IDNum=BQ049 InStock=12 BackOrd=6
CostPerUnit=$2.50 Totals= . SalePrices= . _ERROR_=0 _N_=3

PDV After SET Statement
Item=Padded Mugs IDNum=MN256 InStock=15 BackOrd=6
CostPerUnit=$20.00 Totals= . SalePrices= . _ERROR_=0 _N_=4

PDV After SET Statement
Item=Jewelry Box IDNum=AJ498 InStock=23 BackOrd=0
CostPerUnit=$6.50 Totals= . SalePrices= . _ERROR_=0 _N_=5

PDV After SET Statement
Item=Red Apron IDNum=AQ072 InStock=9 BackOrd=12
CostPerUnit=$1.00 Totals= . SalePrices= . _ERROR_=0 _N_=6

PDV After SET Statement
Item=Crystal Vase IDNum=AQ672 InStock=27 BackOrd=0
CostPerUnit=$7.00 Totals= . SalePrices= . _ERROR_=0 _N_=7

PDV After SET Statement
Item=Picnic Basket IDNum=LG930 InStock=21 BackOrd=0
CostPerUnit=$3.50 Totals= . SalePrices= . _ERROR_=0 _N_=8

PDV After SET Statement
Item=Brass Clock IDNum=AN910 InStock=2 BackOrd=10
CostPerUnit=$11.50 Totals= . SalePrices= . _ERROR_=0 _N_=9
```

## 章节测验

为每个问题选择最佳答案。使用附录中的答案键检查您的答案。

- 1. 以下哪项在编译阶段不会写入输出？
- a. 数据集描述符
- b. 第一个观测值
- c. 程序数据向量
- d. _N_ 和 _ERROR_ 自动变量

- 2. 在编译阶段，SAS 会扫描 DATA 步骤中的每条语句，查找语法错误。以下哪项不被视为语法错误？
- a. 值和格式不正确
- b. 无效的选项或变量名
- c. 缺失或无效的标点符号
- d. 缺失或拼写错误的关键字

- 3. 除非另有指示，否则 DATA 步骤如何执行？
- a. 每个编译阶段执行一次
- b. 每个 DATA 步骤语句执行一次
- c. 输入文件中的每条记录执行一次
- d. 输入文件中的每个变量执行一次

- 4. 在执行阶段开始时，_N_ 的值为 1，_ERROR_ 的值为 0，其余变量的值设置为以下内容：
- a. 0
- b. 1
- c. 未定义
- d. 缺失值

- 5. 假设您运行一个会导致三个 DATA 步骤错误的程序。在处理包含第三个错误的观测值时，自动变量 _ERROR_ 的值是多少？
- a. 0
- b. 1
- c. 2
- d. 3

- 6. 以下哪项操作发生在 DATA 步骤每次迭代开始时？
- a. 自动变量 _N_ 和 _ERROR_ 递增 1。
- b. DATA 步骤停止执行。
- c. 写入数据集的描述部分。
- d. 编程语句中创建的变量的值在程序数据向量中重置为缺失值。

- 7. 考虑以下 DATA 步骤。根据下面的示例输入文件，变量在新 SAS 数据集中的存储顺序是什么？

```
data work.fin2;
   set cert.finance;
   if Salary>25000 then Raise=0.03;
   else Raise=0.05;
   NewSalary=(Salary*Raise)+Salary;
run;
```

| | SSN | Name | Salary | Date |
|---|---|---|---|---|
| 1 | 029-46-9261 | Rudelich | 35000 | 02JAN17 |
| 2 | 074-53-8892 | Vincent | 35000 | 02JAN17 |
| 3 | 2288-9649 | Bento | 28000 | 15JAN17 |
| 4 | 442-21-8075 | Srigiano | 5000 | 06FEB17 |
| 5 | 446-93-2122 | Harbinger | 33900 | 06FEB17 |
| 6 | 776-84-5391 | Philipon | 29750 | 06JUN16 |
| 7 | 529-75-0218 | Gurtner | 27500 | 06JUN16 |

- a. SSN Name Salary Date Raise NewSalary





- b. Raise NewSalary SSN Name Salary Date
- c. NewSalary Raise SSN Name Salary Date
- d. SSN Name Date Salary Raise NewSalary

## 8. 当 SAS 无法解释语法错误时会发生什么？

- a. 数据集变量包含缺失值。
- b. DATA 步不编译。
- c. DATA 步仍可编译，但不执行。
- d. DATA 步仍可编译并执行。

## 9. 此程序有什么问题？

```
data work.fin2;
   set cert.finance;
   length Raise $9;
   if Salary>25000 then Raise='3 Percent';
   else Raise='5 Percent';
   if Salary>25000 then NewSalary=(25000*0.03)+Salary;
   else NewSalary=(Salary*0.05)+Salary;
   length Bonus $5;
   Bonus=Raise*0.02;
   run;
```

- a. 第二行缺少分号。
- b. 第三行缺少分号。
- c. 变量 Bonus 和 Raise 的长度不正确。
- d. 变量 Bonus 的类型不正确。

## 10. 哪个过程生成变量的不同值并可用于清理数据？

- a. PROC CONTENTS
- b. PROC MEANS
- c. PROC FREQ
- d. PROC PRINT

## 11. 在 DATA 步处理开始时，在编译阶段，变量在程序数据向量 (PDV) 中创建，观测值被设置为以下哪项：

- a. 空白。
- b. 缺失值。
- c. 0。
- d. 没有观测值。

- 定义 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 129

- 预处理数据 . . . . . . . . . . . . . . . . . . . . . . . . . . 130

- 确定数据是否需要预处理 . . . . . . . . . . . . . . . . . . 130

- 示例：使用 BY 组处理对观测值进行排序 . . . . . . . . 130

- FIRST. 和 LAST. DATA 步变量 . . . . . . . . . . . . . . . . . 131

- DATA 步如何识别 BY 组 . . . . . . . . . . . . . . . . . . . 131

- SAS 如何确定 FIRST.variable 和 LAST.variable . . . . . . . . 132

- 示例：使用一个 BY 变量对观测值进行分组 . . . . . . . . 132

- 示例：使用多个 BY 变量对观测值进行分组 . . . . . . . 134

- 章节测验 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 137

## 定义

BY 组处理是一种按一个或多个公共变量的值对一个或多个 SAS 数据集中的观测值进行分组或排序处理的方法。

BY 变量指定对数据集进行排序的一个或多个变量。所有数据集都必须按 BY 变量的值排序。

BY 值是 BY 变量的值。

BY 组包括具有相同 BY 值的所有观测值。如果在 BY 语句中使用多个变量，则 BY 组是这些变量值的相同组合的一组观测值。每个 BY 组都有变量的唯一值组合。

FIRST.variable 和 LAST.variable 是 SAS 为每个 BY 变量创建的变量。SAS 在处理 BY 组中的第一个观测值时设置 FIRST.variable，在处理 BY 组中的最后一个观测值时设置 LAST.variable。这些赋值使您能够根据处理是为新的 BY 组开始还是为 BY 组结束而采取不同的操作。

## 预处理数据

### 确定数据是否需要预处理

在使用 SET、MERGE 和 UPDATE 语句对一个或多个数据集执行 BY 组处理之前，必须检查数据以确定是否需要预处理。如果所有数据集中的观测值出现以下一种模式，则数据不需要预处理：

- 升序或降序数字顺序
- 升序或降序字符顺序
- 非字母或数字顺序，但以某种方式分组，例如按日历月

如果观测值不在您想要的顺序中，请在使用 BY 组处理之前对数据集进行排序。

### 示例：为 BY 组处理排序观测值

您可以使用 SORT 过程更改数据集中观测值的物理顺序。您可以替换原始数据集，也可以使用 SORT 过程的 OUT= 选项创建新的已排序数据集。在此示例中，PROC SORT 根据变量 Manager 的值将数据集 Cert.Usa 中的观测值重新排列为升序。然后，将排序后的数据创建为新的已排序数据集 Work.Usa。

注意：SORT 过程的默认排序顺序为升序。

```
proc sort data=cert.usa out=work.usa;
   by manager;
run;
proc print data=work.usa;
run;
```

在 PROC SORT BY 语句中指定变量的顺序，应与您打算在后续 DATA 或 PROC 步中指定它们的顺序相同。

以下输出显示了按变量 Manager 升序排列的 Work.Usa 数据集。

### 输出 8.1 已排序的 Work.Usa 数据集

| Obs | Dept | WageCat | WageRate | Manager | JobType |
|---|---|---|---|---|---|
| 1 | ADM10 | S | 3392.50 | Coxe | 3 |
| 2 | ADM10 | S | 3420.00 | Coxe | 50 |
| 3 | ADM10 | S | 6862.50 | Coxe | 50 |
| 4 | ADM10 | H | 13.65 | Coxe | 240 |
| 5 | ADM20 | S | 4522.50 | Coxe | 240 |
| 6 | ADM20 | S | 2960.00 | Delgado | 240 |
| 7 | ADM20 | S | 5260.00 | Delgado | 240 |
| 8 | ADM20 | S | 1572.50 | Delgado | 420 |
| 9 | ADM30 | S | 3819.20 | Delgado | 420 |
| 10 | ADM30 | S | 1813.30 | Delgado | 440 |
| 11 | CAM10 | S | 6855.90 | Overby | 1 |
| 12 | CAM10 | S | 4045.80 | Overby | 5 |
| 13 | CAM20 | S | 4480.50 | Overby | 10 |
| 14 | ADM10 | S | 5910.80 | Overby | 20 |
| 15 | CAM10 | S | 9073.80 | Overby | 20 |

### FIRST. 和 LAST. DATA 步变量

### DATA 步如何识别 BY 组

在 DATA 步中，SAS 通过创建以下两个临时变量来识别每个 BY 组的开始和结束：

- FIRST.variable
- LAST.variable

临时变量可用于 DATA 步编程，但不会添加到输出数据集中。它们的值指示观测值是以下哪个位置：

- BY 组中的第一个
- BY 组中的最后一个
- 既不是 BY 组中的第一个也不是最后一个
- 既是第一个也是最后一个，例如当 BY 组中只有一个观测值时

### SAS 如何确定 FIRST.variable 和 LAST.variable

- 当观测值是 BY 组中的第一个时，SAS 将 FIRST.variable 的值设置为 1。当变量的值与前一个观测值不同时会发生这种情况。
- 对于 BY 组中的所有其他观测值，FIRST.variable 的值为 0。
- 当观测值是 BY 组中的最后一个时，SAS 将 LAST.variable 的值设置为 1。当变量的值在下一个观测值中更改时会发生这种情况。
- 对于 BY 组中的所有其他观测值，LAST.variable 的值为 0。
- 对于数据集中的最后一个观测值，所有 LAST.variable 变量的值均设置为 1。

### 示例：使用一个 BY 变量对观测值进行分组

在此示例中，Cert.Usa 数据集包含单个员工的工资单信息。假设您想按部门计算年度工资单。假设按小时计酬员工每年工作 2,000 小时。

在计算年度工资单之前，您需要按变量 Dept 的值对观测值进行分组。

#### 输出 8.2 示例数据集：Cert.Usa

| Obs | Dept | WageCat | WageRate | Manager | JobType |
|---|---|---|---|---|---|
| 1 | ADM10 | S | 3392.50 | Coxe | 3 |
| 2 | ADM10 | S | 3420.00 | Coxe | 50 |
| 3 | ADM10 | S | 6862.50 | Coxe | 50 |
| 4 | ADM10 | H | 13.65 | Coxe | 240 |
| 5 | ADM20 | S | 4522.50 | Coxe | 240 |
| 6 | ADM20 | S | 2960.00 | Delgado | 240 |
| 7 | ADM20 | S | 5260.00 | Delgado | 240 |
| 8 | ADM20 | S | 1572.50 | Delgado | 420 |
| 9 | ADM30 | S | 3819.20 | Delgado | 420 |
| 10 | ADM30 | S | 1813.30 | Delgado | 440 |
| 11 | CAM10 | S | 6855.90 | Overby | 1 |
| 12 | CAM10 | S | 4045.80 | Overby | 5 |
| 13 | CAM20 | S | 4480.50 | Overby | 10 |
| 14 | ADM10 | S | 5910.80 | Overby | 20 |
| 15 | CAM10 | S | 9073.80 | Overby | 20 |

以下程序按部门计算年度工资单。请注意，变量名 Dept 已附加到 FIRST. 和 LAST。

```
proc sort data=cert.usa out=work.temp;
by dept;
```





```sas
run;
data work.budget(keep=dept payroll); /* N2 */
set work.temp; /* N3 */
by dept; /* N4 */
if wagecat='S' then Yearly=wagerate*12; /* N5 */
else if wagecat='H' then Yearly=wagerate*2000; /* N6 */
if first.dept then Payroll=0;
payroll+yearly;
if last.dept; /* N7 */
run;
```

- 1. SORT 过程按 Dept 变量对 Cert.Usa 中的数据进行排序。SORT 过程的结果存储在 Work.Temp 中。

- 2. KEEP= 数据集选项将 Dept 和 Payroll 变量保留在输出数据集 Work.Budget 中。

- 3. DATA 步骤中的 BY 语句仅适用于 SET 语句。数据集 Work.Temp 必须按 Department 变量排序，以便 BY 语句设置分组变量。通过指定 Dept 作为变量，您可以识别每个 Dept 组的第一个和最后一个观测值。Dept 组为 ADM10、ADM20、ADM30、CAM10 和 CAM20。

- 4. IF 语句有条件地执行语句。如果 WageCat 的值为 S，则变量 Yearly 包含 WageRate 乘以 12 的值。如果 WageCat 的值为 H，则变量 Yearly 包含 WageRate 乘以 2000 的值。

- 5. 如果该观测值是变量 Dept 的第一个观测值，则将 Payroll 初始化为 0。注意：FIRST.Dept 变量不会写入数据集，也不会出现在输出中。

- 6. 将 Yearly 的值加到 Payroll 的值中。

- 7. 如果该观测值是变量 Dept 中的最后一个，则结束。否则，读取下一个观测值。注意：LAST.Dept 变量不会写入数据集，也不会出现在输出中。

下图说明了 SAS 如何处理 FIRST.Dept 和 LAST.Dept。请注意，随着 Dept 值的变化，FIRST.Dept 和 LAST.Dept 的值也会发生变化。

## Figure 8.1 按 Dept 分组的 BY 组

| 序号 | Dept | 年薪 | 工资汇总 | FIRST.Dept | LAST.Dept |
|---|---|---|---|---|---|
| 1 | ADM10 | 40710.0 | 40710.0 | 1 | 0 |
| 2 | ADM10 | 41040.0 | 81750.0 | 0 | 0 |
| 3 | ADM10 | 82350.0 | 164100.0 | 0 | 0 |
| 4 | ADM10 | 27300.0 | 191400.0 | 0 | 0 |
| 5 | ADM10 | 70929.6 | 262329.6 | 0 | 1 |
| 6 | ADM20 | 54270.0 | 54270.0 | 1 | 0 |
| 7 | ADM20 | 35520.0 | 89790.0 | 0 | 0 |
| 8 | ADM20 | 63120.0 | 152910.0 | 0 | 0 |
| 9 | ADM20 | 18870.0 | 171780.0 | 0 | 1 |
| 10 | ADM30 | 45830.4 | 45830.4 | 1 | 0 |
| 11 | ADM30 | 21759.6 | 67590.0 | 0 | 1 |
| 12 | CAM10 | 82270.8 | 82270.8 | 1 | 0 |
| 13 | CAM10 | 48549.6 | 130820.4 | 0 | 0 |
| 14 | CAM10 | 108885.6 | 239706.0 | 0 | 1 |
| 15 | CAM20 | 53766.0 | 53766.0 | 1 | 1 |

打印新数据集后，您现在可以按部门列出并汇总年度工资。

```sas
proc print data=work.budget noobs;
   sum payroll;
   format payroll dollar12.2;
run;
```

### Output 8.3 Work.Budget 的 PROC PRINT 输出：工资汇总

| 部门 | 工资汇总 |
|---|---|
| ADM10 | $262,329.60 |
| ADM20 | $171,780.00 |
| ADM30 | $67,590.00 |
| CAM10 | $239,706.00 |
| CAM20 | $53,766.00 |
| | **$795,171.60** |

## 示例：使用多个 BY 变量对观测值进行分组

假设您现在想按每位经理的职位类型计算年度工资。在以下示例中，您指定两个 BY 变量，Manager 和 JobType，创建两个组。Manager 组包含三个子组：Coxe、Delgado 和 Overby。JobType 子组包含九个子组：1、3、5、10、20、50、240、420 和 440。在这些子组中，您可以识别每个子组的第一个和最后一个观测值。

```sas
proc sort data=cert.usa out=work.temp2; /* *1*/
by manager jobtype;
run;
data work.budget2 (keep=manager jobtype payroll); /* *2*/
set work.temp2;
by manager jobtype; /* *3*/
if wagecat='S' then Yearly=wagerate*12; /* *4*/
else if wagecat='B' then Yearly=wagerate*2000; /* *5*/
if first.jobtype then payroll=0; /* *6*/
if last.jobtype; /* *7*/
run;
```

- 1 SORT 过程按 Manager 和 JobType 变量对 Cert.Usa 中的数据进行排序。SORT 过程的结果存储在 Work.Temp2 中。

- 2 KEEP= 数据集选项指定 Manager、JobType 和 Payroll 变量，并将变量写入新数据集 Work.Budget。

- 3 DATA 步骤中的 BY 语句仅适用于 SET 语句。数据集 Work.Temp2 必须按 Manager 和 JobType 变量排序，以便 BY 语句设置分组变量。数据集首先按 Manager 变量排序，然后按 JobType 排序。

- 4 IF 语句有条件地执行语句。如果 WageCat 的值为 S，则变量 Yearly 包含 WageRate 乘以 12 的值。如果 WageCat 的值为 H，则变量 Yearly 包含 WageRate 乘以 2000 的值。

- 5 如果该观测值是 JobType 的第一个，则将 Payroll 初始化为 0。

- 6 将 Yearly 的值加到 Payroll 的值中。

- 7 如果该观测值是变量 JobType 中的最后一个，则结束。否则，读取下一个观测值。

下图说明了 SAS 如何处理 FIRST.Manager、FIRST.JobType、LAST.Manager 和 LAST.JobType。请注意，FIRST.Manager 和 LAST.Manager 的值仅在 Manager 值发生变化时才会改变。但是，即使 Manager 值保持不变，FIRST.JobType 和 LAST.JobType 的值也会多次变化。

### Figure 8.2 多个 BY 组变量：Manager 和 JobType

| # | 经理 | 职位类型 | 工资率 | 年薪 | 工资汇总 | FIRST.Manager | LAST.Manager | FIRST.JobType | LAST.JobType |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Coxe | 3 | 3392.50 | 40710.00 | 40710.00 | 1 | 0 | 1 | 1 |
| 2 | Coxe | 50 | 3420.00 | 41040.00 | 41040.00 | 0 | 0 | 1 | 0 |
| 3 | Coxe | 50 | 6662.50 | 82350.00 | 123390.00 | 0 | 0 | 0 | 1 |
| 4 | Coxe | 240 | 13.65 | 27300.00 | 27300.00 | 0 | 0 | 1 | 0 |
| 5 | Coxe | 240 | 4522.50 | 54270.00 | 81570.00 | 0 | 1 | 0 | 1 |
| 6 | Delgado | 240 | 2960.00 | 35520.00 | 35520.00 | 1 | 0 | 1 | 0 |
| 7 | Delgado | 240 | 5260.00 | 63120.00 | 98640.00 | 0 | 0 | 0 | 1 |
| 8 | Delgado | 420 | 1572.50 | 18870.00 | 18870.00 | 0 | 0 | 1 | 0 |
| 9 | Delgado | 420 | 3819.20 | 45830.40 | 64700.40 | 0 | 0 | 0 | 1 |
| 10 | Delgado | 440 | 1813.30 | 21759.60 | 21759.60 | 0 | 1 | 1 | 1 |
| 11 | Overby | 1 | 6855.90 | 82270.80 | 82270.80 | 1 | 0 | 1 | 1 |
| 12 | Overby | 5 | 4045.80 | 48549.60 | 48549.60 | 0 | 0 | 1 | 1 |
| 13 | Overby | 10 | 4480.50 | 53766.00 | 53766.00 | 0 | 0 | 1 | 1 |
| 14 | Overby | 20 | 5910.80 | 70929.60 | 70929.60 | 0 | 0 | 1 | 0 |
| 15 | Overby | 20 | 9073.80 | 108885.60 | 179815.20 | 0 | 1 | 0 | 1 |

您可以按每位经理的职位类型生成年度工资汇总。以下示例仅显示两位经理 Coxe 和 Delgado 的工资汇总。

```sas
proc print data=work.budget2 noobs;
   by manager;
   var jobtype;
   sum payroll;
   where manager in ('Coxe', 'Delgado');
   format payroll dollar12.2;
run;
```

### Figure 8.3 按职位类型和经理汇总的工资

### Manager=Coxe

| 职位类型 | 工资汇总 |
|---|---|
| 3 | $40,710.00 |
| 50 | $123,390.00 |
| 240 | $81,570.00 |
| 经理合计 | $245,670.00 |

### Manager=Delgado

| 职位类型 | 工资汇总 |
|---|---|
| 240 | $96,640.00 |
| 420 | $64,700.40 |
| 440 | $21,759.60 |
| 经理合计 | $185,100.00 |
| | $430,770.00 |

## 章节测验

为每个问题选择最佳答案。使用附录中的答案键检查您的答案。

- 1. 使用 SET 语句的 BY 语句时，以下哪项陈述是错误的？
  - a. SET 语句中列出的数据集必须按 BY 变量或变量的值建立索引或排序。
  - b. DATA 步骤会自动为 BY 语句中的每个变量创建两个变量，FIRST. 和 LAST.。
  - c. FIRST. 和 LAST. 分别标识每个 BY 组中的第一个和最后一个观测值。
  - d. FIRST. 和 LAST. 存储在数据集中。

- 2. 如果所有数据集中的观测值出现以下哪种模式，则您的数据不需要任何预处理？
  - a. 升序或降序字符顺序。
  - b. 升序或降序数字顺序。
  - c. 数据必须以某种方式分组。
  - d. 以上全部。

- 3. 在 BY 组处理期间，仅用于 DATA 步骤编程但不添加到数据集的临时变量是哪些？
  - a. FIRST.variable 和 LAST.variable。
  - b. _N_ 和 _ERROR_ 变量。
  - c. a 和 b 都是。
  - d. 以上都不是。

- 4. 以下哪个程序创建如下输出？

| 观测数 | 账户 | 姓名 | 类型 | 交易 |
|---|---|---|---|---|
| 1 | 7821 | MICHELLE STANTON | A | 304.45 |
| 2 | 1086 | KATHERINE MORRY | A | 64.98 |
| 3 | 6201 | MARY WATERS | C | 45.00 |
| 4 | 6621 | WALTER LUND | C | 234.76 |
| 5 | 7821 | ELIZABETH WESTIN | C | 188.23 |
| 6 | 0265 | JEFFREY DONALDSON | C | 78.90 |
| 7 | 1118 | ART CONTUCK | D | 57.69 |
| 8 | 2287 | MICHAEL WINSTONE | D | 145.89 |
| 9 | 0556 | LEE MCDONALD | D | 70.82 |
| 10 | 1010 | MARTIN LYNN | D | 150.55 |





- a. proc print data=cert.credit;
  by type;
  run;
- b. proc sort data=cert.credit;
  by type ascending;
  run;
- c. proc sort data=cert.credit;
  by type;
  run;
- d. proc sort data=cert.credit;
  by type descending;
  run;

## 5. 哪个语句正确描述了 BY 组？

- a. 它包含 SAS 为每个 BY 变量创建的临时变量。
- b. 它包括具有相同 BY 值的所有观测值。
- c. 它命名用于对数据集进行排序的变量或变量。
- d. 它是一种处理来自一个或多个 SAS 数据集的观测值的方法，这些观测值按一个或多个公共变量分组或排序。

## 6. SAS 如何确定 FIRST.variable？

- a. 当观测值是 BY 组中的第一个时，SAS 将 FIRST.variable 的值设置为 1。当变量的值相对于前一个观测值发生变化时会发生这种情况。
- b. 对于 BY 组中的所有其他观测值，FIRST.variable 的值为 0。
- c. 以上 a 和 b 都是。
- d. 当观测值是 BY 组中的最后一个时，SAS 将 FIRST.variable 的值设置为 1。

## 7. 哪个程序创建以下输出？

| 观察 | 日期 | 口味 |
|---|---|---|
| 1 | 01 | CHOCOLATE |
| 2 | 01 | RASPBERRY |
| 3 | 01 | VANILLA |
| 4 | 02 | PEACH |
| 5 | 02 | VANILLA |
| 6 | 03 | CHOCOLATE |
| 7 | 04 | CHOCOLATE |
| 8 | 04 | PEACH |
| 9 | 04 | RASPBERRY |
| 10 | 05 | CHOCOLATE |
| 11 | 05 | STRAWBERRY |
| 12 | 05 | VANILLA |

- a.
```
proc sort data=cert.choices out=work.choices;
by day flavor;
run;
proc print data=work.choices;
run;
```

- b.
```
proc sort data=cert.choices out=work.choices;
by day;
run;
proc print data=work.choices;
run;
```

- c.
```
proc sort data=cert.choices out=work.choices;
by day;
run;
```

- d.
```
proc sort data=cert.choices out=work.choices;
by flavor;
run;
proc print data=work.choices;
run;
```

# 第 9 章 创建和管理变量

- **创建变量** .................................................... 142
- 赋值语句 .................................................... 142
- SAS 表达式 ............................................................ 142
- 在 SAS 表达式中使用运算符 ................................... 142
- 示例：赋值变量 ............................................. 144
- 日期常量 ............................................................... 145
- 示例：赋值语句和日期值 ................... 146

- **修改变量** ...................................................... 146
- 选定的有用语句 ............................................... 146
- 累计总计 ........................................................ 147
- 示例：累计总计 ........................................... 147
- 初始化求和变量 ................................................. 148
- 示例：RETAIN 语句 .............................................. 149

- **为变量指定长度** ................................... 149
- 避免变量值被截断 ................................... 149
- 示例：LENGTH 语句 .............................................. 150

- **对数据进行子集化** ............................................................ 151
- 使用子集化 IF 语句 ........................................ 151
- 示例：子集化 IF 语句 ....................................... 151
- 对值进行分类 .......................................................... 152
- 示例：IF-THEN 语句 ............................................. 152
- 示例：逻辑运算符 .............................................. 153
- 提供替代操作 .......................................... 154
- 删除不需要的观测值 ......................................... 155
- 示例：IF-THEN 和 DELETE 语句 ............................. 155
- 选择变量 ............................................................ 156
- 示例：DROP 数据集选项 .......................................... 156
- 示例：使用 DROP 语句 ...................................... 157

- **章节测验** ................................................................. 158

### 创建变量

#### 赋值语句

在任何 DATA 步骤中使用赋值语句，以修改现有值或创建新变量。

```
Syntax, assignment statement:
variable=expression;
```

- variable 命名一个新变量或现有变量
- expression 是任何有效的 SAS 表达式

提示：赋值语句是少数几个不以关键字开头的 SAS 语句之一。

例如，以下是一个赋值语句，它将字符值 托比·威瑟斯彭 赋给变量 Name：

```
Name='Toby Witherspoon';
```

#### SAS 表达式

在赋值语句和许多其他 SAS 编程语句中使用 SAS 表达式，以执行以下操作：

- 转换变量
- 创建新变量
- 有条件地处理变量
- 计算新值
- 赋新值

表达式是由操作数和运算符组成的一组指令序列。

- 操作数是变量名或常量。它们可以是数值型、字符型或两者兼有。
- 运算符是特殊字符运算符、分组括号或函数。

#### 在 SAS 表达式中使用运算符

使用以下算术运算符执行计算。

表 9.1 算术运算符

| 运算符 | 操作 | 示例 | 优先级 |
|---|---|---|---|
| - | 负前缀 | negative=-x; | 1 |
| ** | 幂运算 | raise=x**y; | 1 |
| * | 乘法 | mult=x*y; | 2 |
| / | 除法 | divide=x/y; | 2 |
| + | 加法 | sum=x+y; | 3 |
| - | 减法 | diff=x-y; | 3 |

操作顺序由以下条件确定：

- 优先级 1 的操作在优先级 2 的操作之前执行，以此类推。
- 具有相同优先级的连续操作按以下顺序执行：
  - 在优先级 1 内从右到左
  - 在优先级 2 和 3 内从左到右
- 可以使用括号来控制操作顺序。

注意：当与算术运算符一起使用的值缺失时，表达式的结果为缺失。如果表达式的结果为缺失，赋值语句会将缺失值赋给变量。

使用以下比较运算符来表达条件。

| 运算符 | 含义 | 示例 |
|---|---|---|
| = 或 eq | 等于 | name='Jones, C.' |
| ^= 或 ne | 不等于 | temp ne 212 |
| > 或 gt | 大于 | income>20000 |
| < 或 lt | 小于 | x<5000<br>x<8000 |
| >= 或 ge | 大于或等于 | x>=5000<br>x>=2000 |
| <= 或 le | 小于或等于 | pulse le 85 |

使用逻辑运算符将一系列表达式链接为复合表达式。

| 运算符，符号 | 描述 |
|---|---|
| AND 或 & | 且，两者皆。如果两个表达式都为真，则复合表达式为真。 |
| OR 或 | | 或，任一。如果任一表达式为真，则复合表达式为真。 |

注意：在 SAS 中，除了 0 或缺失值之外的任何数值均为真，0 或缺失值为假。因此，数值变量或表达式可以在条件中单独使用。

- 0 = 假
- . = 假
- 1 = 真

### 示例：赋值变量

#### 示例 1：创建新变量

以下 DATA 步骤中的赋值语句通过将 TimeMin 的值乘以 60 然后加上 TimeSec 的值，创建一个名为 TotalTime 的新变量。

```
data work.stresstest;
set cert.test;
TotalTime=(timemin*60)+timesec;
run;
proc print data=work.stresstest;
run;
```

输出 9.1 赋值语句输出（部分输出）

| 观察 | ID | 姓名 | 静息心率 | 最大心率 | 恢复心率 | 时间分钟 | 时间秒 | 耐受性 | 总时间 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 2458 | Murray, W | 72 | 185 | 128 | 12 | 38 | D | 758 |
| 2 | 2462 | Almers, C | 68 | 171 | 133 | 10 | 5 | I | 605 |
| 3 | 2501 | Bonaventure, T | 78 | 177 | 139 | 11 | 13 | I | 673 |
| 4 | 2523 | Johnson, R | 69 | 162 | 114 | 9 | 42 | S | 582 |
| 5 | 2539 | LaMance, K | 75 | 168 | 141 | 11 | 46 | D | 706 |
| 16 | 2579 | Underwood, K | 72 | 165 | 127 | 13 | 19 | S | 799 |
| 17 | 2584 | Takahashi, Y | 76 | 163 | 135 | 16 | 7 | D | 967 |
| 18 | 2586 | Derber, B | 68 | 176 | 119 | 17 | 35 | N | 1055 |
| 19 | 2608 | Ivan, H | 70 | 182 | 126 | 15 | 41 | N | 941 |
| 20 | 2589 | Wilcox, E | 78 | 189 | 138 | 14 | 57 | I | 897 |
| 21 | 2595 | Warren, C | 77 | 170 | 136 | 12 | 10 | S | 730 |

#### 示例 2：重新求值变量

在以下示例中，赋值语句包含变量 RestHR，该变量出现在等号的两边。此赋值语句对每个


将每个 RestHR 观测值重新定义为提高 10%。当变量名出现在等号两边时，使用等号右侧的原始值来计算表达式。结果将赋给等号左侧的变量。

```
data work.stresstest;
   set cert.tests;
   resthr=resthr+(resthr*.10);
run;
proc print data=work.stresstest;
run;
```

## 输出 9.2 Work.StressTest 的 PROC PRINT 输出（部分输出）

| Obs | ID | Name | RestHR | MaxHR | RechHR | TimeMin | TimeSec | Tolerance |
|---|---|---|---|---|---|---|---|---|
| 1 | 2458 | Murray, W | 79.2 | 185 | 128 | 12 | 38 | D |
| 2 | 2462 | Almers, C | 74.8 | 171 | 133 | 10 | 5 | I |
| 3 | 2501 | Bonaventure, T | 85.8 | 177 | 139 | 11 | 13 | I |
| 4 | 2523 | Johnson, R | 75.9 | 162 | 114 | 9 | 42 | S |
| 5 | 2539 | LaMance, K | 82.5 | 168 | 141 | 11 | 46 | D |
| 6 | 2544 | Jones, M | 86.9 | 187 | 136 | 12 | 26 | N |
| ... 更多观测值 ... |
| 17 | 2584 | Takahashi, Y | 83.6 | 163 | 135 | 16 | 7 | D |
| 18 | 2586 | Derber, B | 74.8 | 176 | 119 | 17 | 35 | N |
| 19 | 2588 | Ivan, H | 77.0 | 182 | 126 | 15 | 41 | N |
| 20 | 2589 | Wilcox, E | 85.8 | 189 | 138 | 14 | 57 | I |
| 21 | 2595 | Warren, C | 84.7 | 170 | 136 | 12 | 10 | S |

## 日期常量

可以在赋值语句中使用日期常量为变量赋予日期值。SAS 会将日期常量转换为 SAS 日期。要以 SAS 日期形式表示常量，请将日期指定为 'ddmmmyy' 或 'ddmmmyyyy'，后面紧跟一个 D。

```
Syntax, date constant:
'ddmmmyy'd
or
'ddmmmyyyy'd
```

- dd 是一天中的一位或两位数值。
- mmm 是月份的三个字母缩写（JAN、FEB 等等）。
- yy 或 yyyy 分别是两位或四位数值的年份。

> 提示：请务必将日期用引号括起来。

您也可以在赋值语句中使用 SAS 时间常量和 SAS 日期时间常量。

```
Time='9:25't;
DateTime='18Jan2018:9:27:05'dt;
```

## 示例：赋值语句和日期值

在以下程序中，第二个赋值语句将日期值赋给变量 TestDate。

```
data work.stresstest;
   set cert.test;
   TotalTime=(timein+60)*timesec;
   TestDate='01jan2015'd;
   run;
   proc print data=work.stresstest;
   run;
```

注意 PROC PRINT 输出中 TestDate 的值显示为 SAS 日期值。

## 输出 9.3 带 SAS 日期值的 Work.StressTest 的 PROC PRINT 输出（部分输出）

| Obs | ID | Name | RestHR | MaxHR | RecHR | TimeMin | TimeSec | Tolerance | TotalTime | TestDate |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 2458 | Murray, W | 72 | 185 | 128 | 12 | 38 | D | 758 | 21185 |
| 2 | 2462 | Almers, C | 68 | 171 | 133 | 10 | 5 | I | 605 | 21185 |
| 3 | 2501 | Bonaventure, T | 78 | 177 | 139 | 11 | 13 | I | 673 | 21185 |
| 4 | 2523 | Johnson, R | 69 | 162 | 114 | 9 | 42 | S | 582 | 21185 |
| 5 | 2539 | LaMance, K | 75 | 168 | 141 | 11 | 46 | D | 706 | 21185 |
| ... 更多观测值 ... |
| 17 | 2584 | Takahashi, Y | 76 | 163 | 135 | 16 | 7 | D | 967 | 21185 |
| 18 | 2586 | Derber, B | 68 | 176 | 119 | 17 | 35 | N | 1055 | 21185 |
| 19 | 2588 | Ivan, H | 70 | 182 | 126 | 15 | 41 | N | 941 | 21185 |
| 20 | 2589 | Wilcox, E | 78 | 189 | 138 | 14 | 57 | I | 897 | 21185 |
| 21 | 2595 | Warren, C | 77 | 170 | 136 | 12 | 10 | S | 730 | 21185 |

您可以在 PROC PRINT 步骤中使用 FORMAT 语句来修改 TestDate 值并将其更改为其他格式。要将格式应用于输出，请参见第 12 章“SAS 格式和输入格式”，第 211 页。

## 修改变量

## 选定的有用语句

以下是完成特定数据操作任务的语句示例。

| 任务 | 示例代码 |
| :--- | :--- |
| 子集数据 | if resthr>70 then delete; if tolerance='D'; |
| 删除不需要的变量 | drop timemin timesec; |
| 创建或修改变量 | TotalTime=(timemin*60)+timesec; |
| 初始化并保留变量 | retain SumSec 5400; |
| 累计总计 | sumsec+totaltime; |
| 指定变量长度 | length TestLength $ 6; |
| 有条件地执行语句 | if totaltime>800 then TestLength='Long'; else if 750<=totaltime<=800 then TestLength='Normal'; else if totaltime<750 then TestLength='Short'; |

以下主题讨论这些任务。

## 累计总计

要将表达式的结果添加到累加器变量，可以在 DATA 步骤中使用求和语句。

```
Syntax, sum statement:
variable+expression;
```

- variable 指定累加器变量的名称。该变量必须是数值型。在读取第一个观测值之前，该变量会自动设置为 0。变量的值会在一次 DATA 步骤执行到下一次执行之间保留。
- expression 是任何有效的 SAS 表达式。

> 注意：如果表达式产生缺失值，求和语句将忽略它。

求和语句是少数几个不以关键字开头的 SAS 语句之一。求和语句将加号（+）右侧表达式的结果加到加号左侧的数值变量上。累加器变量的值在 DATA 步骤的第一次迭代之前初始化为 0，而不是缺失值。随后，变量的值会在一次迭代到下一次迭代之间保留。

## 示例：累计总计

要查找跑步机压力测试中经过的总秒数，您需要变量 SumSec，其值从 0 开始，并按每个观测值中的总秒数增加。要计算跑步机压力测试中经过的总秒数，请使用下面所示的求和语句：

```
data work.stress_test;
   set cert.tests;
   TotalTime=(timemin*60)+timesec;
   SumSec+totalTime;
run;
```

加号左侧变量 SumSec 的值从 0 开始，并随每个观测值按 TotalTime 的值增加。

| SumSec | = | TotalTime | + | 上一总计 |
|---|---|---|---|---|
| 0 | | | | |
| 758 | = | 758 | + | 0 |
| 1363 | = | 605 | + | 758 |
| 2036 | = | 673 | + | 1363 |
| 2618 | = | 582 | + | 2036 |
| 3324 | = | 706 | + | 2618 |

## 初始化求和变量

在前一个示例中，求和变量 SumSec 在读取第一个观测值之前初始化为 0。但是，您可以将 SumSec 初始化为 0 以外的其他数字。

使用 RETAIN 语句为求和语句中的累加器变量赋予 0 以外的初始值。

RETAIN 语句有多种用途：

- 它为保留变量赋予初始值。
- 它防止变量在每次执行 DATA 步骤时被初始化。

语法，用于初始化求和变量的 RETAIN 语句：

```
RETAIN variable <initial-value>;
```

- variable 是您希望保留其值的变量。
- initial-value 为前面的变量指定初始值（数值或字符）。

注意：关于 RETAIN 语句，以下陈述为真：

- 它是仅在编译时的语句，如果变量不存在则会创建变量。
- 如果您未提供初始值，它会在第一次执行 DATA 步骤之前将保留变量初始化为缺失值。
- 它对使用 SET、MERGE 或 UPDATE 语句读取的变量没有影响。

## 示例：RETAIN 语句

假设您在创建数据集时，想要向 StressTest 数据集中的变量 SumSec 添加 5400 秒（来自之前跑步机压力测试的累计总秒数）。要将 SumSec 初始化为 5400，请使用下面所示的 RETAIN 语句。现在，SumSec 的值从 5400 开始，并随每个观测值按 TotalTime 的值增加。

```
data work.stresstest;
   set cert.tests;
   TotalTime=(timemin*60)+timesec;
   retain SumSec 5400;
   sumsec+totaltime;
run;
proc print data=work.stresstest;
run;
```

| SumSec | = | TotalTime | + | 上一总计 |
|---|---|---|---|---|
| 5400 | | | | |
| 6158 | = | 758 | + | 5400 |
| 6763 | = | 605 | + | 6158 |
| 7436 | = | 673 | + | 6763 |
| 8018 | = | 582 | + | 7436 |
| 8724 | = | 706 | + | 8018 |

## 为变量指定长度

## 避免变量值被截断

在编译阶段，使用赋值语句创建新的字符变量。SAS 为该变量分配的存储空间字节数等于其遇到的第一个值中的字符数。

在下图中，变量 TestLength 的长度为四个字节。单词 Short 被截断，因为单词 Norm 使用四个字节。




## 图 9.1 截断的变量值（部分输出）

| TestLength |
|------------|
| Norm |
| Shor |
| Shor |
| Shor |
| Shor |
| Shor |
| Long |

当您将字符常量作为新变量的值时，请使用 LENGTH 语句指定长度，以避免值被截断。

语法，LENGTH 语句：

```
LENGTH variable(s) <$> length;
```

- variable(s) 指定要分配长度的一个或多个变量。
- $ 指定变量为字符变量时使用。
- length 是指定变量长度的整数。

以下是变量列表，其中三个变量均分配了长度 $200。

```
length Address1 Address2 Address3 $200;
```

## 示例：LENGTH 语句

在程序中，包含一个 LENGTH 语句以给变量 TestLength 分配长度，以容纳该变量的最长值。最长值是 'Normal'，包含六个字符。因为 TestLength 是字符变量，所以必须在变量名后跟美元符号 ($)。

确保 LENGTH 语句出现在 DATA 步中对该变量的任何其他引用之前。

```
data stress;
set cert.stress;
TotalTime=(timein*60)+timesec;
retain SumSec 5400;
sumsec+totaltime;
length TestLength $ 6;
if totaltime>800 then testlength='Long';
else if 750<=totaltime<=800 then testlength='Normal';
else if totaltime<750 then TestLength='Short';
run;
```

注意：如果变量已由另一条语句创建，那么后来使用的 LENGTH 语句不会更改其长度。

现在 LENGTH 语句已添加到程序中，TestLength 的值不再被截断。

## 图 9.2 未被截断的变量值（部分输出）

| TestLength |
| :--- |
| Normal |
| Short |
| Short |
| Short |
| Short |
| Short |
| Long |

## 对数据进行子集化

### 使用子集化 IF 语句

子集化 IF 语句会导致 DATA 步仅继续处理满足 IF 语句中指定表达式条件的观测值。生成的 SAS 数据集或数据步包含原始外部文件或 SAS 数据集的子集。

语法，子集化 IF 语句：
IF expression;
expression 是任何有效的 SAS 表达式。
- 如果表达式为真，DATA 步将继续处理该观测值。
- 如果表达式为假，则不会对该观测值处理任何进一步的语句，控制权返回到 DATA 步的顶部。

### 示例：子集化 IF 语句

下面的子集化 IF 语句仅选择 Tolerance 值为 D 的观测值。它位于 DATA 步中以提高效率：其他语句不需要处理不需要的观测值。

```
data work.stresstest;
   set cert.tests;
   if tolerance='D';
      TotalTime=(timemin*60)+timesec;
   run;
   proc print data=work.stresstest;
   run;
```

因为 Tolerance 是字符变量，值 D 必须用引号括起来，并且必须与数据集中的大小写相同。

请注意，在下面的输出中，仅显示 Tolerance 包含值 D 的值，并且计算了 TotalTime。

## 输出 9.4 Work.StressTest 的子集化数据

| Obs | ID | Name | RestHR | MaxHR | RecHR | TimeMin | TimeSec | Tolerance | TotalTime |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 2458 | Murray, W | 72 | 185 | 128 | 12 | 38 | D | 758 |
| 2 | 2539 | LaMance, K | 75 | 168 | 141 | 11 | 46 | D | 706 |
| 3 | 2552 | Roberson, P | 69 | 158 | 139 | 15 | 41 | D | 941 |
| 4 | 2572 | Oberon, M | 74 | 177 | 138 | 12 | 11 | D | 731 |
| 5 | 2574 | Peterson, V | 80 | 164 | 137 | 14 | 9 | D | 849 |
| 6 | 2584 | Takahashi, Y | 76 | 163 | 135 | 16 | 7 | D | 967 |

## 对值进行分类

假设您想创建一个变量，对受试者在压力测试中在跑步机上花费的时间长度进行分类。这个新变量 TestLength 基于现有变量 TotalTime 的值。TestLength 的值是有条件地分配的：

| TotalTime 的值 | TestLength 的结果值 |
|---|---|
| 大于 800 | Long |
| 750 - 800 | Normal |
| 小于 750 | Short |

要有条件地执行操作，请使用 IF-THEN 语句。IF-THEN 语句在 IF 子句中的条件为真时执行 SAS 语句。

```
Syntax, IF-THEN statement:
IF expression THEN statement;
• expression is any valid SAS expression.
• statement is any executable SAS statement.
```

### 示例：IF-THEN 语句

要在 TotalTime 值大于 800 时为变量 TestLength 分配值 Long，请将以下 IF-THEN 语句添加到您的 DATA 步中。

```
data work.stresstest;
set cert.tests;
TotalTime=(timein*60)+timesec;
retain SumSec 5400;
sumsec+totaltime;
if totaltime>800 then TestLength='Long';
run;
```

SAS 仅在条件 (TotalTime>800) 为真时执行赋值语句。如果条件为假，TestLength 的值为缺失值。

## 示例：逻辑运算符

以下示例将 IF-THEN 语句与逻辑运算符一起使用：

- 使用 AND 运算符，仅当由 AND 连接的两个表达式均为真时才执行 THEN 语句。

```
if status='OK' and type=3
   then Count+1;
if (age>=agecheck | time=3)
   & error=1 then Test=1;
```

- 使用 OR 运算符，仅当由 OR 连接的任一表达式为真时才执行 THEN 语句。

```
if (age>=agecheck | time=3)
   & error=1 then Test=1;
if status='S' or cond='E'
   then Control='Stop';
```

- 将 NOT 运算符与其他运算符一起使用，以反转比较的逻辑。

```
if not (loghours=7500)
   then Schedule='Quarterly';
if region not in ('NE', 'SE')
   then Bonus=200;
```

- 字符值必须以它们在数据集中出现的相同大小写指定，并且必须用引号括起来。

```
if status='OK' and type=3
   then Count+1;
if status='S' or cond='E'
   then Control='Stop';
if not (loghours=7500)
   then Schedule='Quarterly';
if region not in ('NE', 'SE')
   then Bonus=200;
```

括起来的逻辑比较会先被评估为真或假，然后再与其他表达式进行比较。在下面的示例中，括号中的 OR 比较会在第一个表达式和 AND 运算符被评估之前先被评估。

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_158_0.png)

因此，在将 OR 运算符与一系列比较一起使用时要小心。请记住，在一系列 OR 比较中，只有一个比较为真就足以使条件为真，并且任何非零且非缺失的常量始终被评估为真。因此，以下子集化 IF 语句始终为真：

```
if x=1 or 2;
```

SAS 首先评估 x=1，结果可以是真或假。但是，由于 2 被评估为非零且非缺失（真），整个表达式为真。然而，在以下语句中，条件不一定为真，因为任一比较都可以被评估为真或假。

```
if x=1 or x=2;
```

注意：OR 的两边都必须包含完整的表达式。

## 提供替代操作

假设您想根据 TotalTime 的其他可能值为 TestLength 分配一个值。一种方法是为其他两个条件添加 IF-THEN 语句。

```
if totaltime>800 then TestLength='Long';
if 750<=totaltime<800 then TestLength='Normal';
if totaltime<750 then TestLength='Short';
```

但是，当 DATA 步执行时，每个 IF 语句都按顺序评估，即使第一个条件为真也是如此。这会浪费系统资源并减慢程序的处理速度。

与使用一系列 IF-THEN 语句不同，您可以使用 ELSE IF 语句来指定在 IF-THEN 语句中的条件为假时要执行的替代操作。如下所示，您可以编写多个 IF-THEN/ELSE 语句来指定一系列互斥条件。

```
if totaltime>800 then TestLength='Long';
else if 750<=totaltime<800 then TestLength='Normal';
else if totaltime<750 then TestLength='Short';
```

ELSE 语句必须在程序中紧跟在 IF-THEN 语句之后。ELSE 语句仅在前一个 IF-THEN/ELSE 语句为假时执行。

语法，ELSE 语句：

```
ELSE statement;
```

statement 是任何可执行的 SAS 语句，包括另一个 IF-THEN 语句。

要在 IF-THEN 语句中的条件为假时为 TestLength 分配值，您可以将 ELSE 语句添加到 DATA 步中：

```
data work.stresstest;
   set cert.tests;
   TotalTime=(timemin*60)+timesec;
   retain SumSec 5400;
   sumsec=totaltime;
   length TestLength $6;
   if totaltime>800 then TestLength='Long';
   else if 750<=totaltime<800 then TestLength='Normal';
   else if totaltime<750 then TestLength='Short';
run;
proc print data=work.stresstest;
run;
```

为了提高效率，请构建概率递减的条件的 IF-THEN/ELSE 语句。




可以使用 PUT 语句来测试条件逻辑。

```
if totaltime>800 then TestLength='Long';
else if 750<=totaltime<=800 then TestLength='Normal';
else put 'NOTE: Check this Length: ' totaltime;
run;
```

## 删除不需要的观测值

可以在 IF-THEN 语句中指定任何可执行的 SAS 语句。例如，可以使用带有 DELETE 语句的 IF-THEN 语句来确定在读取数据时要省略哪些观测值。

语法，DELETE 语句：

```
DELETE;
```

要有条件地执行 DELETE 语句，请对 IF 语句使用以下语法：

```
IF expression THEN DELETE;
```

表达式的求值方式如下：

- 如果为真，则该观测值的执行停止。DELETE 语句从输出数据集中删除该观测值，控制权返回到 DATA 步的顶部。
- 如果为假，DELETE 语句不执行，处理继续执行 DATA 步中的下一条语句。

## 示例：IF-THEN 和 DELETE 语句

在以下示例中，IF-THEN 和 DELETE 语句会省略 RestHR 值低于 70 的任何观测值。

```
data work.stresstest;
set cert.tests;
if resthr<70 then delete;
Totaltime=(timemin*60)+timesec;
retain SumSec 5400;
sumsec+totaltime;
length TestLength $6;
if totaltime>800 then TestLength='Long';
else if 750<=totaltime<=800 then TestLength='Normal';
else if totaltime<750 then TestLength='Short';
run;
proc print data=work.stresstest;
run;
```

## 输出 9.5 RestHR 小于 70 的值不在输出中（部分输出）

| Obs | ID | Name | RestHR | MaxHR | RecHR | TimeMin | TimeSec | Tolerance | TotalTime | SumSec | TestLength |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 2458 | Murray, W | 72 | 185 | 128 | 12 | 38 | D | 758 | 6158 | Normal |
| 2 | 2501 | Bonaventure, T | 78 | 177 | 139 | 11 | 13 | I | 673 | 6831 | Short |
| 3 | 2539 | LaMance, K | 75 | 168 | 141 | 11 | 46 | D | 706 | 7537 | Short |
| 4 | 2544 | Jones, M | 79 | 187 | 136 | 12 | 26 | N | 746 | 8283 | Short |
| 5 | 2555 | King, E | 70 | 167 | 122 | 13 | 13 | I | 793 | 9076 | Normal |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 12 | 2579 | Underwood, K | 72 | 165 | 127 | 13 | 19 | S | 799 | 14639 | Normal |
| 13 | 2584 | Takahashi, Y | 76 | 163 | 135 | 16 | 7 | D | 967 | 15606 | Long |
| 14 | 2598 | Ivan, H | 70 | 182 | 126 | 15 | 41 | N | 941 | 16547 | Long |
| 15 | 2589 | Wilcox, E | 78 | 189 | 138 | 14 | 57 | I | 897 | 17444 | Long |
| 16 | 2595 | Warren, C | 77 | 170 | 136 | 12 | 10 | S | 730 | 18174 | Short |

## 选择变量

您可能希望读取和处理不希望保留在输出数据集中的变量。在这种情况下，请使用 DROP= 和 KEEP= 数据集选项来指定要删除或保留的变量。

如果删除的变量多于保留的变量，请使用 KEEP= 选项而不是 DROP= 选项。

语法，DROP= 和 KEEP= 数据集选项：
**(DROP=variable(s))**
**(KEEP=variable(s))**

- DROP= 或 KEEP= 选项（在括号中）跟在包含要删除或保留的变量的数据集名称之后。
- variable(s) 标识要删除或保留的变量。

## 示例：DROP 数据集选项

假设您想使用 TimeMin 和 TimeSec 变量在 TotalTime 变量中计算总时间，但不希望将它们保留在输出数据集中。您只想保留 TotalTime 变量。使用 DROP 数据集选项时，TimeMin 和 TimeSec 变量不会写入输出数据集：

```
data work.stresstest (drop=timemin timesec);
set cert.tests;
if resthr<70 then delete;
TotalTime=(timemin*60)+timesec;
retain SumSec 5400;
sumsec+totaltime;
length TestLength $6;
if totaltime>800 then TestLength='Long';
else if 750<=totaltime<800 then TestLength='Normal';
```

```
else if totaltime<750 then TestLength='Short';
run;
proc print data=work.stresstest;
run;
```

## 输出 9.6 删除变量的 StressTest 数据集（部分输出）

| Obs | ID | Name | RestHR | MaxHR | RecHR | Tolerance | TotalTime | SumSec | TestLength |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 2458 | Murray, W | 72 | 185 | 128 | D | 758 | 6158 | Normal |
| 2 | 2501 | Bonaventure, T | 78 | 177 | 139 | I | 673 | 6831 | Short |
| 3 | 2539 | LaMance, K | 75 | 168 | 141 | D | 706 | 7537 | Short |
| 4 | 2544 | Jones, M | 79 | 187 | 136 | N | 746 | 8283 | Short |
| 5 | 2555 | King, E | 70 | 167 | 122 | I | 793 | 9076 | Normal |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 12 | 2579 | Underwood, K | 72 | 165 | 127 | S | 799 | 14639 | Normal |
| 13 | 2584 | Takahashi, Y | 76 | 163 | 135 | D | 967 | 15606 | Long |
| 14 | 2588 | Iwan, H | 70 | 182 | 126 | N | 941 | 16547 | Long |
| 15 | 2589 | Wilcox, E | 78 | 189 | 138 | I | 897 | 17444 | Long |
| 16 | 2595 | Warren, C | 77 | 170 | 136 | S | 730 | 18174 | Short |

从数据集中排除变量的另一种方法是使用 DROP 语句或 KEEP 语句。与 DROP= 和 KEEP= 数据集选项类似，这些语句会删除或保留变量。但是，DROP 和 KEEP 语句与 DROP= 和 KEEP= 数据集选项在以下方面有所不同：

- 不能在 SAS 过程步中使用 DROP 和 KEEP 语句。
- DROP 和 KEEP 语句适用于 DATA 语句中命名的所有输出数据集。要从某些数据集中排除变量而不从其他数据集中排除，请在 DATA 语句中使用 DROP= 和 KEEP= 数据集选项。

KEEP 语句与 DROP 语句类似，不同之处在于 KEEP 语句指定要写入输出数据集的变量列表。如果要保留的变量数量少于要删除的变量数量，请使用 KEEP 语句而不是 DROP 语句。

语法，DROP 和 KEEP 语句：

```
DROP variable(s);
KEEP variable(s);

variable(s) identifies the variables to drop or keep.
```

## 示例：使用 DROP 语句

以下示例使用 DROP 语句删除不需要的变量。

```
data work.stresstest;
   set cert.tests;
   if tolerance='D';
   drop timemin timesec;
```

```
TotalTime=(timemin*60)+timesec;
retain SumSec 5400;
sumsec+totaltime;
length TestLength $6;
if totaltime>800 then TestLength='Long';
else if 750<=totaltime<800 then TestLength='Normal';
else if totaltime<750 then TestLength='Short';
run;
proc print data=work.stresstest;
run;
```

## 章节测验

为每个问题选择最佳答案。使用附录中的答案键检查您的答案。

- 1. 给定以下数据集，哪个程序创建下面显示的输出？

| | StockNum | Finish | Style | Item | Price |
|---|---|---|---|---|---|
| 1 | 310 | oak | pedestal | table | 229.99 |
| 2 | 311 | maple | pedestal | table | 369.98 |
| 3 | 312 | brass | floor | lamp | 79.99 |
| 4 | 312 | brass | floor | lamp | 59.99 |
| 5 | 314 | glass | table | chair | 153.39 |
| 6 | 315 | oak | rocking | chair | 178.99 |
| 7 | 316 | oak | pedestal | table | 49.99 |
| 8 | 317 | glass | table | lamp | 169.99 |
| 9 | 318 | maple | rocking | chair | 199.99 |

| StockNum | Finish | Style | Item | TotalPrice |
|---|---|---|---|---|
| 310 | oak | pedestal | table | 229.99 |
| 311 | maple | pedestal | table | 599.98 |
| 312 | brass | floor | lamp | 679.97 |
| 313 | glass | table | lamp | 739.96 |
| 316 | glass | table | lamp | 789.95 |
| 317 | maple | pedestal | table | 959.94 |
| 318 | maple | rocking | chair | 1159.93 |

- a. 
  ```
  data test2;
  set cert.furniture;
  if finish='oak';
  if price<100 then delete;
  TotalPrice=price;
  drop price;
  run;
  proc print data=test2 noobs;
  run;
  ```

- b. 
  ```
  data test2;
  set cert.furniture;
  if finish='oak' and price<200;
  TotalPrice=price;
  drop price;
  run;
  proc print data=test2 nobs;
  run;
  ```

- c. 
  ```
  data cert2;
  set cert.furniture;
  if finish='oak' and price<200 then delete;
  TotalPrice=price;
  drop price;
  run;
  proc print data=test2 nobs;
  run;
  ```

- d. 
  ```
  data test2;
  set cert.furniture;
  if finish='oak' and price<100 then do;
  TotalPrice=price;
  drop price;
  end;
  run;
  proc print data=test2 nobs;
  run;
  ```

## 2. 考虑下面显示的 IF-THEN 语句。执行该语句时，首先求值哪个表达式？

```
if finlexam>95
and research='A' or
(project='A' and present='A'))
then Grades='A+';
```

- a. finlexam>95
- b. research='A'
- c. project='A' and present='A'
- d. research='A' or (project='A' and present='A')

## 3. 对于下面显示的观测值，IF-THEN 语句的结果是什么？

| Status | Type | Count | Action | Control |
|---|---|---|---|---|
| OK | 3 | 12 | E | Go |

```
if status='OK' and type=3
then Count+1;
if status='S' or action='E'
then Control='Stop';
```

- a. Count = 12 Control = Go
- b. Count = 13 Control = Stop
- c. Count = 12 Control = Stop
- d. Count = 13 Control = Go

## 4. 以下哪项可以确定新变量的长度？






- a. 变量在 DATA 步中首次引用的长度
- b. 赋值语句
- c. LENGTH 语句
- d. 以上全部

5. 下列哪组语句与所示代码等价？

```
if code='1' then Type='Fixed';
if code='2' then Type='Variable';
if code='.' and code='2' then Type='Unknown';
```

- a. if code='1' then Type='Fixed';
   else if code='2' then Type='Variable';
   else Type='Unknown';
- b. if code='1' then Type='Fixed';
   if code='2' then Type='Variable';
   else Type='Unknown';
- c. if code='1' then type='Fixed';
   else code='2' and type='Variable';
   else type='Unknown';
- d. if code='1' and type='Fixed';
   then code='2' and type='Variable';
   else type='Unknown';

6. 以下 DATA 步中创建的变量 Type 的长度是多少？

```
data work.newloan;
set cert.loans;
TotLoan=payment;
if code='1' then Type='Fixed';
else Type='Variable';
length
run;
```

- a. 5
- b. 8
- c. 10
- d. 取决于 Type 的第一个值。

7. 哪个程序包含错误？

- a. data stresstest (drop=timemin timesec);
   set cert.tests;
   TotalTime=(timemin*60)+timesec;
   SumSec=totaltime;
   run;
- b. proc print data=stresstest;
   label totaltime='Total Duration of Test';
   drop sumsec;
   run;
- c. proc print data=stresstest (keep=totaltime timemin);
   label totaltime='Total Duration of Test';
   run;
- d. data stresstest;

```
set cert.tests;
TotalTime=(timemin*60)+timesec;
keep id totaltime tolerance;
run;
```

8. 如果提交以下程序，哪些变量会出现在新数据集中？

```
data work.cardiac(drop=age group);
   set cert.fitness(keep=age weight group);
   if group=2 and age>40;
run;
```

- a. 无
- b. Weight
- c. Age, Group
- d. Age, Weight, Group

9. 以下哪个程序正确读取数据集 Orders 并创建数据集 FastOrd？

- a. data cert.fastordr(drop=ordrtime);
   set cert.orders(keep=product units price);
   if ordrtime<4;
   Total=units*price;
   run;
- b. data cert.fastordr(drop=ordrtime);
   set cert.fastordr(keep=product units price);
   if ordrtime<4;
   Total=units*price;
   run;
- c. data cert.fastordr(drop=ordrtime);
   set cert.orders(keep=product units price ordrtime);
   if ordrtime<4;
   Total=units*price;
   run;
- d. 以上都不是

# 第 10 章 合并 SAS 数据集

- **准备您的数据集** .................... 164
  - 确定数据集的结构和内容 ...... 164
  - 测试您的程序 .................................... 164
  - 查看常见问题的来源 .................. 164

- **合并 SAS 数据集的方法：基础** ......... 165

- **一对一读取：详细信息** .......................... 166
  - 一对一读取语法 .............................. 166
  - 一对一读取如何选择数据 .................... 166
  - 一对一读取的工作原理 ........................... 167
  - 示例：使用一对一读取合并数据集 ... 169

- **连接：详细信息** ............................... 170
  - 连接语法 ................................... 170
  - 连接如何选择数据 ......................... 170
  - 示例：使用连接合并数据集 ...... 171

- **匹配合并：详细信息** ............................... 171
  - 匹配合并语法 ................................... 171
  - 匹配合并如何选择数据 ......................... 172
  - 示例：使用匹配合并合并数据集 ...... 173
  - 示例：按降序合并 ..................... 174

- **匹配合并处理** ............................... 175
  - 匹配合并处理的基础 ................... 175
  - 编译阶段：设置新数据集 ....... 176
  - 执行阶段：匹配合并观测值 ........ 176
  - 处理未匹配的观测值和缺失值 ..... 178

- **重命名变量** ................................... 181
  - 重命名变量的基础 ....................... 181
  - RENAME 语句语法 ................................ 182
  - 示例：重命名变量 ............................ 182

- **排除未匹配的观测值** ..................... 183
  - 概述 ............................................... 183
  - 识别两个数据集中的观测值 .............. 183
  - 选择匹配的观测值 ........................ 184

- **章节测验** ......................................... 185

### 准备您的数据集

### 确定数据集的结构和内容

通常，数据来自多个来源，可能采用不同的格式。许多应用程序要求输入数据在处理前必须采用特定格式。尽管应用程序要求各不相同，但所有访问、合并和处理数据的应用程序都存在共同因素。您可以识别数据中的这些共同因素。以下任务可帮助您入门：

- 确定输入数据之间的关系。
- 确保数据已正确排序或建立索引（如有必要）。
- 选择适当的访问方法来处理输入数据。
- 选择适当的 SAS 工具来完成任务。

您可以使用 CONTENTS、DATASETS 和 PRINT 过程来审查数据的结构。

当每个输入数据来源都包含共同数据（无论是在物理层面还是逻辑层面）时，多个输入数据来源之间就存在关系。例如，员工数据和部门数据可以通过共享共同值的员工 ID 变量相关联。另一个数据集可能包含数字序列号，其部分值按观测值编号在逻辑上将其与单独的数据集相关联。

您必须能够识别数据中现有的关系。这种知识对于了解如何处理输入数据以产生所需结果至关重要。所有相关数据都属于以下四类之一，其特征是观测值在数据集之间的关系方式：

- 一对一
- 一对多
- 多对一
- 多对多

最后，为了获得所需结果，您应该了解每种方法如何合并观测值，以及每种方法如何处理共同变量的重复值、缺失值或未匹配值。某些方法要求您通过排序或创建索引来预处理数据集。测试是一个很好的第一步。

### 测试您的程序

创建包含测试程序所有逻辑的行示例的小型临时数据集。如果逻辑有误且得到意外输出，则可以调试程序。

### 查看常见问题的来源

如果程序无法正确运行，请检查输入数据中是否存在以下错误：

- 列名相同但表示不同的数据

要纠正此错误，可以在合并数据集之前使用 SET 或 MERGE 语句中的 RENAME= 表选项重命名列。或者，使用 DATASETS 过程显示所有成员类型（目录除外）的所有库管理功能。

- 共同列数据相同但属性不同

### 合并 SAS 数据集的方法：基础

SAS 编程中的一项常见任务是将两个或多个数据集中的观测值合并到新数据集中。使用 DATA 步，您可以以多种方式合并数据集。

### 表 10.1 数据合并方法快速参考概述

| 合并方法 | 示例 |
|---|---|
| 一对一读取<br>创建包含每个贡献数据集中所有变量的观测值。<br>根据每个数据集中的相对位置合并观测值。<br>语句：SET | SAS 数据集 C<br>Num VarA<br>1 A1<br>3 A2<br>5 A3<br><br>SAS 数据集 D<br>Num VarB<br>2 B1<br>4 B2<br><br>合并<br><br>合并后的 SAS 数据集<br>Num VarA VarB<br>2 A1 B1<br>4 A2 B2 |
| 连接<br>将一个数据集的观测值追加到另一个数据集。<br>语句：SET | SAS 数据集 A<br>Num VarA<br>1 A1<br>2 A2<br>3 A3<br><br>SAS 数据集 C<br>Num VarB<br>1 B1<br>2 B2<br>4 B3<br><br>连接<br><br>合并后的 SAS 数据集<br>Num VarA VarB<br>1 A1<br>2 A2<br>3 A3<br>1 B1<br>2 B2<br>4 B3 |






| 组合方法 | 示例 |
| :--- | :--- |
| 匹配合并<br>根据公共变量的值，将两个或多个数据集中的观测值匹配到新数据集中的单个观测值。<br>语句：MERGE, BY | SAS 数据集 A<br>Num VarA<br>1 A1<br>2 A2<br>3 A3<br><br>SAS 数据集 B<br>Num VarB<br>1 B1<br>2 B2<br>4 B3<br>3 B3<br><br>匹配合并<br><br>合并后的 SAS 数据集<br>Num VarA VarB<br>1 A1 B1<br>1 A2 B2<br>2 A2<br>3 A3 B3<br>4 |

您也可以使用 PROC SQL 按公共值连接数据集。

## 一对一读取：详细信息

### 一对一读取语法

在 DATA 步骤中使用多个 SET 语句来合并数据集。一对一读取通过创建包含每个贡献数据集的所有列的行，将两个或多个数据集中的行合并。行根据其在各数据集中的相对位置进行合并。也就是说，一个数据集中的第一行与另一个数据集中的第一行合并，依此类推。DATA 步骤在读取最小数据集的最后一行后停止。

```
Syntax, DATA step for one-to-one reading:
DATA output-SAS-data-set;
   SET SAS-data-set-1;
   SET SAS-data-set-2;
RUN;
```

- output-SAS-data-set 指定要创建的数据集。
- SAS-data-set-1 和 SAS-data-set-2 指定要读取的数据集。

### 一对一读取如何选择数据

执行一对一读取时，以下陈述为真：

- 新数据集包含所有输入数据集的所有变量。如果数据集中包含同名变量，则从最后一个数据集读取的值将覆盖从早期数据集读取的值。
- 新数据集中的观测值数量等于最小原始数据集中的观测值数量。观测值根据其在各数据集中的相对位置进行合并。也就是说，一个数据集中的第一个观测值与另一个数据集中的第一个观测值连接，依此类推。DATA 步骤在读取最小数据集的最后一个观测值后停止。

```
data onezone;
   set a;
   set b;
run;
```

### 图 10.1 一对一读取

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_171_0.png)

### 一对一读取的工作原理

以下是一对一读取的简单示例。

```
data onezone;
   set a;
   set b;
run;
```

- 1. 第一个 SET 语句将数据集 A 的第一个观测值读入 PDV。

程序数据向量

| Num | VarA |
|-----|------|
| 1   | A1   |

- 2. 第二个 SET 语句将数据集 B 的第一个观测值读入 PDV，并且 SAS 将 PDV 的内容写入新数据集。来自数据集 B 的 Num 值将覆盖来自数据集 A 的 Num 值。

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_172_0.png)

- 3. 第一个 SET 语句从数据集 A 读入 PDV。

| Num | VarA | VarB |
|---|---|---|
| 3 | A2 | |

- 4. 第二个 SET 语句读取数据集 B 的第二个观测值，并且 SAS 将 PDV 的内容写入新数据集。来自数据集 B 的 Num 值将覆盖来自数据集 A 的 Num 值。

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_172_1.png)

- 5. 第一个 SET 语句将数据集 A 的第三个观测值读入 PDV。

| Num | VarA | VarB |
|---|---|---|
| 5 | A3 | |

- 6. 第二个 SET 语句读取数据集 B 的文件结束符，这会停止 DATA 步骤处理且不再向数据集写入输出。数据集 A 的最后一个观测值被读入 PDV，但它不会写入输出数据集。

| Num | VarA | VarB |
| --- | --- | --- |
| 2 | A1 | B1 |
| 4 | A2 | B2 |

## 示例：使用一对一读取合并数据集

在以下示例中，您在 Cert.Patients 中拥有基本患者数据，希望将其与存储在 Cert.Measure 中的其他患者数据合并。身高和体重数据存储在数据集 Cert.Measure 中。两个数据集均按变量 ID 排序。请注意，Cert.Patients 包含患者年龄小于 60 的 11 个观测值，而 Cert.Measure 包含 6 个观测值。

### 图 10.2 示例：一对一读取

| | ID | Sex | Age |
|---|---|---|---|
| 1 | 1129 | F | 48 |
| 2 | 1387 | F | 57 |
| 3 | 2304 | F | 16 |
| 4 | 2498 | F | 63 |
| 5 | 4759 | F | 60 |
| 6 | 5438 | F | 42 |
| 7 | 6488 | F | 59 |
| 8 | 9012 | F | 39 |
| 9 | 9125 | F | 56 |
| 10 | 8045 | M | 40 |
| 11 | 8125 | M | 39 |

| | ID | Height | Weight |
|---|---|---|---|
| 1 | 1129 | 61 | 137 |
| 2 | 1387 | 64 | 142 |
| 3 | 2304 | 61 | 102 |
| 4 | 5438 | 62 | 168 |
| 5 | 6488 | 64 | 154 |
| 6 | 9012 | 63 | 157 |

要从第一个数据集中对观测值进行子集化并将其与第二个数据集中的观测值合并，可以提交以下程序：

```
data work.one2one;
   set cert.patients;
   if age<60;
   set cert.measure;
run;
```

生成的数据集 Work.One2one 包含六个观测值（即从最小数据集 Cert.Measure 中读取的观测值数量）。Cert.Patients 中的最后一个观测值不会写入数据集，因为第二个 SET 语句到达文件结束符，从而停止 DATA 步骤处理。

### 图 10.3 一对一读取示例的生成数据集

| | ID | Sex | Age | Height | Weight |
|---|---|---|---|---|---|
| 1 | 1129 | F | 48 | 61 | 137 |
| 2 | 1387 | F | 57 | 64 | 142 |
| 3 | 2304 | F | 16 | 61 | 102 |
| 4 | 5438 | F | 42 | 62 | 168 |
| 5 | 6488 | F | 59 | 64 | 154 |
| 6 | 9012 | F | 39 | 63 | 157 |

## 连接：详细信息

### 连接语法

使用 SET 语句合并 SAS 数据集的另一种方法是连接，它将一个数据集的观测值追加到另一个数据集。要连接 SAS 数据集，请在 SET 语句中指定数据集名称列表。

```
Syntax, DATA step for concatenating:
DATA output.SAS-data-set;
   SET SAS-data-set-1 SAS-data-set-2;
RUN;
```

- output.SAS-data-set 指定要创建的数据集。
- SAS-data-set-1 和 SAS-data-set-2 指定要连接的数据集。

### 连接如何选择数据

当程序连接数据集时，将读取 SET 语句中列出的第一个数据集的所有观测值。然后读取列出的第二个数据集的所有观测值，依此类推，直到读取完所有列出的数据集。新数据集包含所有输入数据集的所有变量和观测值。

```
data concat;
set a c;
run;
```

### 图 10.4 连接如何选择

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_174_0.png)

请注意，A 和 C 包含名为 Num 的公共变量：

- Num 的两个实例（或任何公共变量）必须具有相同的类型属性，否则 SAS 将停止处理 DATA 步骤并发出错误消息，指出变量不兼容。
- 但是，如果长度属性不同，SAS 将从包含该变量的第一个数据集中获取长度。在此示例中，A 中 Num 的长度决定了 Concat 中 Num 的长度。
- 标签、格式和 informat 属性也是如此：如果这些属性中的任何一个不同，SAS 将从包含具有该属性的变量的第一个数据集中获取该属性。

## 示例：使用连接合并数据集

以下 DATA 步骤通过连接 Cert.Therapy2012 和 Cert.Therapy2013 创建 Work.Concat。每个数据集包含 12 个观测值。

```
data work.concat;
set cert.therapy2012 cert.therapy2013;
run;
proc print data=work.concat;
run;
```

新输出数据集 Work.Concat 中的前 12 个观测值读取自 Cert.Therapy2012，最后 12 个观测值读取自 Cert.Therapy2013。

### 图 10.5 示例：连接（部分输出）

| Obs | Month | Year | AerClass | WalkJogRun | Swim |
|---|---|---|---|---|---|
| 1 | 1 | 2012 | 26 | 78 | 14 |
| 2 | 2 | 2012 | 32 | 109 | 19 |
| 3 | 3 | 2012 | 15 | 106 | 22 |
| 4 | 4 | 2012 | 47 | 115 | 24 |
| 5 | 5 | 2012 | 95 | 121 | 31 |
| ... | ... 更多观测值 ... | ... | ... | ... | ... |
| 20 | 8 | 2013 | 63 | 65 | 53 |
| 21 | 9 | 2013 | 60 | 49 | 68 |
| 22 | 10 | 2013 | 78 | 70 | 41 |
| 23 | 11 | 2013 | 82 | 44 | 58 |
| 24 | 12 | 2013 | 93 | 57 | 47 |

## 匹配合并：详细信息

### 匹配合并语法

匹配合并根据公共变量的值，将两个或多个数据集中的观测值合并到新数据集中的单个观测值中。





当执行匹配合并时，应使用 MERGE 语句而非 SET 语句来合并数据集。

语法：用于匹配合并的 DATA 步骤：

```
DATA output.SAS-data-set;
   MERGE SAS-data-set-1 SAS-data-set-2;
   BY <DESCENDING> variable(s);
```

运行：

- output.SAS-data-set 指定要创建的数据集。
- SAS-data-set-1 和 SAS-data-set-2 指定要读取的数据集。
- BY 语句中的 variable(s) 指定一个或多个变量，其值用于匹配观测值。
- DESCENDING 表示输入数据集按指定变量的值以降序排列（数值从大到小，字符变量按逆字母顺序）。如果 BY 语句中有多个变量，DESCENDING 仅适用于紧随其后的变量。默认排序顺序为 ASCENDING。

提示：MERGE 语句中的每个输入数据集都必须按 BY 变量或变量的值排序，或者必须具有适当的索引。所有要合并的数据集中，每个 BY 变量必须具有相同的类型。

## 匹配合并如何选择数据

在匹配合并期间，SAS 会依次检查每个数据集的每个观测值，以查看 BY 值是否匹配，然后将合并后的观测值写入新数据集。

```
data merged;
   merge a b;
   by num;
run;
```

### 图 10.6 匹配合并如何选择数据

| Num | VarA |
|---|---|
| 1 | A1 |
| 2 | A2 |
| 3 | A3 |

| Num | VarB |
|---|---|
| 1 | B1 |
| 2 | B2 |
| 4 | B3 |

| Num | VarA | VarB |
|---|---|---|
| 1 | A1 | B1 |
| 2 | A2 | B2 |
| 3 | A3 | |
| 4 | | B3 |

基本的 DATA 步骤匹配合并会生成一个输出数据集，该数据集包含所有输入数据集中所有观测值的值。您可以添加语句和选项以仅选择匹配的观测值。

如果输入数据集中没有 BY 变量某个值的任何观测值，则输出数据集中的观测值将包含缺失值。缺失值适用于仅存在于输入数据集中的变量。

提示：在匹配合并中，通常一个数据集包含 BY 变量的唯一值，而其他数据集包含 BY 变量的多个值。

## 示例：使用匹配合并合并数据集

数据集 Cert.Demog 和 Cert.Visit 已按以下方式排序：

```
proc sort data=cert.demog;
   by id;
   run;
proc print data=cert.demog;
   run;
```

### 图 10.7 HTML 输出：对 Cert.Demog 进行排序

| Obs | ID | Age | Sex | Date |
|---|---|---|---|---|
| 1 | A001 | 21 | m | 05/22/07 |
| 2 | A002 | 32 | m | 06/15/06 |
| 3 | A003 | 24 | f | 08/17/07 |
| 4 | A004 | . | . | 01/27/06 |
| 5 | A005 | 44 | f | 02/24/05 |
| 6 | A007 | 39 | m | 11/1/05 |

```
proc sort data=cert.visit;
   by id;
   run;
proc print data=cert.visit;
   run;
```

### 图 10.8 HTML 输出：对 Cert.Visit 进行排序

| Obs | ID | Visit | SysBP | DiasBP | Weight | Date |
|---|---|---|---|---|---|---|
| 1 | A001 | 1 | 140 | 85 | 195 | 11/05/09 |
| 2 | A001 | 2 | 138 | 90 | 198 | 10/13/09 |
| 3 | A001 | 3 | 145 | 95 | 200 | 07/04/09 |
| 4 | A002 | 1 | 121 | 75 | 168 | 04/14/09 |
| 5 | A003 | 1 | 118 | 68 | 125 | 08/12/09 |
| 6 | A003 | 2 | 112 | 65 | 123 | 08/21/09 |
| 7 | A004 | 1 | 143 | 86 | 204 | 03/30/09 |
| 8 | A005 | 1 | 132 | 76 | 174 | 02/27/09 |
| 9 | A005 | 2 | 132 | 78 | 175 | 07/11/09 |
| 10 | A005 | 3 | 134 | 78 | 176 | 04/16/09 |
| 11 | A008 | 1 | 126 | 80 | 182 | 05/22/09 |

然后可以提交此 DATA 步骤，通过按变量 ID 的值合并 Cert.Demog 和 Cert.Visit 来创建 Work.Merged。

```
data work.merged;
merge cert.demog cert.visit;
by id;
run;
proc print data=work.merged;
run;
```

注意：所有观测值（包括未匹配的观测值和包含缺失数据的观测值）都将写入输出数据集。

### 图 10.9 HTML 输出：匹配合并输出

| Obs | ID | Age | Sex | Date | Visit | SysBP | DiasBP | Weight |
|---|---|---|---|---|---|---|---|---|
| 1 | A001 | 23 | M | 11/05/09 | 1 | 140 | 85 | 195 |
| 2 | A001 | 38 | M | 10/13/09 | 2 | 138 | 90 | 198 |
| 3 | A001 | 35 | M | 07/04/09 | 3 | 145 | 95 | 200 |
| 4 | A002 | 22 | M | 04/14/09 | 1 | 121 | 75 | 168 |
| 5 | A003 | 38 | F | 08/12/09 | 1 | 118 | 68 | 125 |
| 6 | A003 | 41 | F | 08/21/09 | 2 | 112 | 65 | 123 |
| 7 | A004 | 26 | | 03/30/09 | 1 | 143 | 86 | 204 |
| 8 | A005 | 33 | F | 02/27/09 | 1 | 136 | 76 | 174 |
| 9 | A005 | 31 | F | 07/11/09 | 2 | 132 | 78 | 175 |
| 10 | A005 | 29 | F | 04/16/09 | 3 | 134 | 78 | 176 |
| 11 | A007 | 39 | M | 11/11/05 | . | . | . | . |
| 12 | A008 | 26 | | 05/22/09 | 1 | 126 | 80 | 182 |

## 示例：以降序合并

上述示例说明了合并按 BY 变量 ID 升序排序的两个数据集。要将数据集降序排序然后合并，可以提交以下程序。

```
proc sort data=cert.demog;
by descending id;
run;
proc sort data=cert.visit;
by descending id;
run;
data work.merged;
merge cert.demog cert.visit;
by descending id;
run;
proc print data=work.merged;
run;
```

注意：在 PROC SORT 步骤和 DATA 步骤的 BY 语句中都要指定 DESCENDING 选项。如果在 DATA 步骤中省略 DESCENDING 选项，将生成关于 BY 变量排序不正确的错误消息。

### 图 10.10 HTML 输出：以降序合并

| Obs | ID | Age | Sex | Date | Visit | SysBP | DiasBP | Weight |
|---|---|---|---|---|---|---|---|---|
| 1 | A008 | 26 | M | 05/22/09 | 1 | 126 | 80 | 182 |
| 2 | A007 | 39 | M | 11/11/05 | . | . | . | . |
| 3 | A005 | 44 | F | 02/24/05 | . | . | . | . |
| 4 | A005 | 33 | | 02/27/09 | 1 | 136 | 76 | 174 |
| 5 | A005 | 31 | | 07/11/09 | 2 | 132 | 78 | 175 |
| 6 | A005 | 29 | | 04/16/09 | 3 | 134 | 78 | 176 |
| 7 | A004 | | | 01/27/06 | . | . | . | . |
| 8 | A004 | 26 | | 03/30/09 | 1 | 143 | 86 | 204 |
| 9 | A003 | 24 | F | 08/17/07 | . | . | . | . |
| 10 | A003 | 38 | | 08/12/09 | 1 | 118 | 68 | 125 |
| 11 | A003 | 41 | | 08/21/09 | 2 | 112 | 65 | 123 |
| 12 | A002 | 32 | M | 06/15/06 | . | . | . | . |
| 13 | A002 | 22 | | 04/14/09 | 1 | 121 | 75 | 168 |
| 14 | A001 | 21 | M | 05/22/07 | . | . | . | . |
| 15 | A001 | 23 | | 11/05/09 | 1 | 140 | 85 | 195 |
| 16 | A001 | 38 | | 10/13/09 | 2 | 138 | 90 | 198 |
| 17 | A001 | 35 | | 07/04/09 | 3 | 145 | 95 | 200 |

## 匹配合并处理

### 匹配合并处理的基础知识

本书中的匹配合并示例都很简单。但是，匹配合并可能更复杂，具体取决于您的数据以及您想要创建的输出数据集。要正确预测匹配合并的结果，您需要了解 DATA 步骤如何执行匹配合并。

提交 DATA 步骤时，它分两个阶段处理：

- 编译阶段：SAS 在此阶段检查 SAS 语句的语法并对其进行编译（将其转换为机器代码）。在此阶段，SAS 还会为输出数据集设置描述符信息并创建 PDV。
- 执行阶段：DATA 步骤在此阶段读取数据并执行后续的任何编程语句。当 DATA 步骤执行时，数据值会读入 PDV 中的相应变量。然后，变量作为单个观测值写入输出数据集。

### 编译阶段：设置新数据集

为准备合并数据集，SAS 执行以下操作：

- 读取 MERGE 语句中列出的数据集的描述符部分
- 读取 DATA 步骤程序的其余部分
- 为合并的数据集创建 PDV
- 为 MERGE 语句中列出的每个数据集分配跟踪指针

如果多个数据集中存在同名变量，则来自第一个数据集（即 MERGE 语句中数据集列出的顺序）的变量决定该变量的长度。

### 图 10.11 编译阶段：设置新数据集

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_180_0.png)

读取数据集 Clients 和 Amounts 的描述符部分后，SAS 执行以下操作：

- 1. 为新的 Claims 数据集创建 PDV。PDV 包含两个数据集的所有变量。请注意，尽管 Name 在两个输入数据集中都出现，但在 PDV 中仅出现一次。
- 2. 为 Clients 和 Amounts 分配跟踪指针。

### 执行阶段：匹配合并观测值

编译 DATA 步骤后，SAS 会通过移动指针依次检查每个数据集的每个观测值，并检查 BY 值是否匹配，从而顺序执行匹配合并。

- 如果 BY 值匹配，则按照数据集在 MERGE 语句中出现的顺序将观测值读入 PDV。任何同名变量的值



被后续观测中同名变量的值覆盖。SAS 将合并后的观测写入新数据集，并在所有数据集的 BY 值发生变化之前保留 PDV 中的值。

```
data work.claims;
merge cert.clients
cert.amounts;
by name;
run;
```

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_181_0.png)

| Name | EmpID |
|---|---|
| ANKERTON, L. | 11123 |
| DAVIS, R. | 22298 |
| MASTERS, T. | 33351 |
| WOLMER, B. | 44483 |

| Name | Date | Amt |
|---|---|---|
| ANKERTON, L. | 08OCT16 | 92 |
| ANKERTON, L. | 15OCT16 | 43 |
| DAVIS, R. | 04OCT16 | 16 |
| MASTERS, T. | 13OCT16 | 18 |
| MASTERS, T. | . | 27 |
| THOMAS, A. | 21OCT16 | 15 |

| Name | EmpID | Date | Amt |
|---|---|---|---|
| ANKERTON, L. | 11123 | 08OCT16 | 92 |

| Name | EmpID | Date | Amt |
|---|---|---|---|
| ANKERTON, L. | 11123 | 08OCT16 | 92 |

- 如果 BY 值不匹配，SAS 会确定哪个 BY 值排在前面，并将包含该值的观测读入 PDV。然后将 PDV 的内容写入。

| Name | EmpID |
|---|---|
| ANKERTON, L. | 11123 |
| DAVIS, R. | 22298 |
| MASTERS, T. | 33351 |
| WOLMER, B. | 44483 |

| Name | Date | Amt |
|---|---|---|
| ANKERTON, L. | 08OCT16 | 92 |
| ANKERTON, L. | 15OCT16 | 43 |
| DAVIS, R. | 04OCT16 | 16 |
| MASTERS, T. | 13OCT16 | 18 |
| MASTERS, T. | . | 27 |
| THOMAS, A. | 21OCT16 | 15 |

| Name | EmpID | Date | Amt |
|---|---|---|---|
| ANKERTON, L. | 11123 | 15OCT16 | 43 |

| Name | EmpID | Date | Amt |
|---|---|---|---|
| ANKERTON, L. | 11123 | 08OCT16 | 92 |
| ANKERTON, L. | 11123 | 15OCT16 | 43 |

- 当所有输入数据集中的 BY 值发生变化时，PDV 将初始化为缺失值。

| Name | EmpID |
|---|---|
| ANKERTON, L. | 11123 |
| DAVIS, R. | 22298 |
| MASTERS, T. | 33351 |
| WOLMER, B. | 44483 |

| Name | Date | Amt |
|---|---|---|
| ANKERTON, L. | 08OCT16 | 92 |
| ANKERTON, L. | 15OCT16 | 43 |
| DAVIS, R. | 04OCT16 | 16 |
| MASTERS, T. | 13OCT16 | 18 |
| MASTERS, T. | . | 27 |
| THOMAS, A. | 21OCT16 | 15 |

| Name | EmpID | Date | Amt |
|---|---|---|---|
| | . | | |

| Name | EmpID | Date | Amt |
|---|---|---|---|
| ANKERTON, L. | 11123 | 08OCT16 | 92 |
| ANKERTON, L. | 11123 | 15OCT16 | 43 |

DATA 步骤合并将继续处理每个数据集中的每个观测，直到处理完所有数据集中的所有观测。

## 处理未匹配观测和缺失值

默认情况下，所有读入 PDV 的观测（包括包含缺失数据且没有匹配 BY 值的观测）都会写入输出数据集。如果指定子集 IF 语句来选择观测，则只有满足 IF 条件的观测才会写入。

- 如果观测中某个变量包含缺失值，则输出数据集中的该观测也包含缺失值。BY 变量包含缺失值的观测会出现在输出数据集的顶部，因为缺失值在升序排序中排在最前面。

```
data work.claims;
merge cert.clients
cert.amounts;
by name;
run;
```

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_183_0.png)

| Name | EmpID |
|---|---|
| ANKERTON, L. | 11123 |
| DAVIS, R. | 22298 |
| MASTERS, T. | 33351 |
| WOLMER, B. | 44483 |

| Name | Date | Amt |
|---|---|---|
| ANKERTON, L. | 08OCT16 | 92 |
| ANKERTON, L. | 15OCT16 | 43 |
| DAVIS, R. | 04OCT16 | 16 |
| MASTERS, T. | 13OCT16 | 18 |
| MASTERS, T. | . | 27 |
| THOMAS, A. | 21OCT16 | 15 |

| Name | EmpID | Date | Amt |
|---|---|---|---|
| MASTERS, T. | 33351 | . | 27 |

| Name | EmpID | Date | Amt |
|---|---|---|---|
| ANKERTON, L. | 11123 | 08OCT16 | 92 |
| ANKERTON, L. | 11123 | 15OCT16 | 43 |
| DAVIS, R. | 22298 | 04OCT16 | 16 |
| MASTERS, T. | 33351 | 13OCT16 | 18 |
| MASTERS, T. | 33351 | . | 27 |

- 如果输入数据集没有匹配的 BY 值，则输出数据集中的观测包含该输入数据集特有变量的缺失值。

| Name | EmpID |
|---|---|
| ANKERTON, L. | 11123 |
| DAVIS, R. | 22298 |
| MASTERS, T. | 33351 |
| WOLMER, B. | 44483 |

| Name | Date | Amt |
|---|---|---|
| ANKERTON, L. | 08OCT16 | 92 |
| ANKERTON, L. | 15OCT16 | 43 |
| DAVIS, R. | 04OCT16 | 16 |
| MASTERS, T. | 13OCT16 | 18 |
| MASTERS, T. | . | 27 |
| THOMAS, A. | 21OCT16 | 15 |

程序数据向量

| Name | EmpID | Date | Amt |
|---|---|---|---|
| THOMAS, A. | | 21OCT16 | 15 |

Work.Claims

| Name | EmpID | Date | Amt |
|---|---|---|---|
| ANKERTON, L. | 11123 | 08OCT16 | 92 |
| ANKERTON, L. | 11123 | 15OCT16 | 43 |
| DAVIS, R. | 22298 | 04OCT16 | 16 |
| MASTERS, T. | 33351 | 13OCT16 | 18 |
| MASTERS, T. | 33351 | . | 27 |
| THOMAS, A. | . | 21OCT16 | 15 |

- Cert.Clients 中的最后一个观测将添加到 Cert.Amounts 中的最后一个观测之后。

| Name | EmpID |
|---|---|
| ANKERTON, L. | 11123 |
| DAVIS, R. | 22298 |
| MASTERS, T. | 33351 |
| WOLMER, B. | 44483 |

| Name | Date | Amt |
|---|---|---|
| ANKERTON, L. | 08OCT16 | 92 |
| ANKERTON, L. | 15OCT16 | 43 |
| DAVIS, R. | 04OCT16 | 16 |
| MASTERS, T. | 13OCT16 | 18 |
| MASTERS, T. | . | 27 |
| THOMAS, A. | 21OCT16 | 15 |

程序数据向量

| Name | EmpID | Date | Amt |
|---|---|---|---|
| WOLMER, B. | 44483 | . | . |

Work.Claims

| Name | EmpID | Date | Amt |
|---|---|---|---|
| ANKERTON, L. | 11123 | 08OCT16 | 92 |
| ANKERTON, L. | 11123 | 15OCT16 | 43 |
| DAVIS, R. | 22298 | 04OCT16 | 16 |
| MASTERS, T. | 33351 | 13OCT16 | 18 |
| MASTERS, T. | 33351 | . | 27 |
| THOMAS, A. | . | 21OCT16 | 15 |
| WOLMER, B. | 44483 | . | . |

PROC PRINT 输出如下所示。在 PRINT 过程中对日期变量使用 FORMAT 语句。要了解如何应用格式，请参见第 12 章“SAS 格式和输入格式”，第 211 页。

```
proc print data=work.claims noobs;
format date date9.;
run;
```

## 图 10.12 合并数据的 PROC PRINT 输出

| Obs | Name | EmpID | Date | Amount |
|---|---|---|---|---|
| 1 | ANKERTON, L. | 11123 | 08OCT2016 | 92 |
| 2 | ANKERTON, L. | 11123 | 15OCT2016 | 43 |
| 3 | DAVIS, R. | 22298 | 04OCT2016 | 16 |
| 4 | MASTERS, T. | 33351 | 13OCT2016 | 18 |
| 5 | MASTERS, T. | 33351 | . | 27 |
| 6 | THOMAS, A. | . | 21OCT2016 | 15 |
| 7 | WOLMER, B. | 44483 | . | . |

## 重命名变量

### 重命名变量的基础知识

DATA 步骤匹配合并会用后续数据集中同名变量的值，覆盖变量首次出现的第一个数据集中同名变量的值。

考虑包含变量 Date（出生日期）的 Cert.Demog 和也包含 Date（2009 年门诊就诊日期）的 Cert.Visit。下面的 DATA 步骤会用门诊就诊日期覆盖出生日期。

```
data work.merged;
   merge cert.demog cert.visit;
   by id;
run;
proc print data=work.merged;
run;
```

以下输出显示了在 Work.Merged 数据集中覆盖变量值的效果。在大多数观测中，日期现在是门诊就诊日期。在第 11 个观测中，日期仍然是出生日期，因为 Cert.Visit 不包含匹配的 ID 值且未对该观测做出贡献。

## 图 10.13 重命名变量

| Obs | ID | Age | Sex | Date | Visit | SysBP | DiasBP | Weight |
|---|---|---|---|---|---|---|---|---|
| 1 | A001 | 23 | M | 11/05/09 | 1 | 140 | 85 | 195 |
| 2 | A001 | 38 | M | 10/13/09 | 2 | 138 | 90 | 198 |
| 3 | A001 | 35 | M | 07/04/09 | 3 | 145 | 95 | 200 |
| 4 | A002 | 22 | M | 04/14/09 | 1 | 121 | 75 | 168 |
| 5 | A003 | 38 | F | 08/12/09 | 1 | 118 | 68 | 125 |
| 6 | A003 | 41 | F | 08/21/09 | 2 | 112 | 65 | 123 |
| 7 | A004 | 26 | | 03/30/09 | 1 | 143 | 86 | 204 |
| 8 | A005 | 33 | F | 02/27/09 | 1 | 136 | 76 | 174 |
| 9 | A005 | 31 | F | 07/11/09 | 2 | 112 | 65 | 175 |
| 10 | A005 | 29 | F | 04/16/09 | 3 | 134 | 78 | 176 |
| 11 | A007 | 39 | M | 11/11/66 | . | . | . | . |
| 12 | A008 | 26 | | 05/22/09 | 1 | 126 | 80 | 182 |

### RENAME 语句语法

为防止覆盖，可以在 MERGE 语句中使用 RENAME= 数据集选项来重命名变量。

```
Syntax, RENAME= data set option:
(RENAME=(old-variable-name=new-variable-name))
```

- RENAME= 选项（带括号）跟在包含一个或多个要重命名变量的每个数据集名称之后
- old-variable-name 指定要重命名的变量。
- new-variable-name 指定变量的新名称。

提示：使用 RENAME= 可以在 SET 语句中或在 DATA 语句中指定的输出数据集中重命名变量。

### 示例：重命名变量

在以下示例中，RENAME= 选项将 Cert.Demog 中的变量 Date 重命名为 BirthDate，并将 Cert.Visit 中的变量 Date 重命名为 VisitDate。

```
data work.merged;
   merge cert.demog (rename=(date=BirthDate))
        cert.visit (rename=(date=VisitDate));
   by id;
run;
proc print data=work.merged;
run;
```

以下输出显示了 RENAME= 选项的效果。





### 图 10.14 RENAME= 选项的输出

| 观察 | ID | 年龄 | 性别 | 出生日期 | 访问 | 收缩压 | 舒张压 | 体重 | 访问日期 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | A001 | 23 | M | 05/22/86 | 1 | 140 | 85 | 195 | 11/05/09 |
| 2 | A001 | 38 | M | 05/22/86 | 2 | 138 | 90 | 198 | 10/13/09 |
| 3 | A001 | 35 | M | 05/22/86 | 3 | 145 | 95 | 200 | 07/04/09 |
| 4 | A002 | 22 | M | 06/15/74 | 1 | 121 | 75 | 168 | 04/14/09 |
| 5 | A003 | 38 | F | 08/17/83 | 1 | 118 | 68 | 125 | 08/12/09 |
| 6 | A003 | 41 | F | 08/17/83 | 2 | 112 | 65 | 123 | 08/21/09 |
| 7 | A004 | 26 | | 01/27/70 | 1 | 143 | 86 | 204 | 03/30/09 |
| 8 | A005 | 33 | F | 02/24/61 | 1 | 136 | 76 | 174 | 02/27/09 |
| 9 | A005 | 31 | F | 02/24/61 | 2 | 132 | 78 | 175 | 07/11/09 |
| 10 | A005 | 29 | F | 02/24/61 | 3 | 134 | 78 | 176 | 04/16/09 |
| 11 | A007 | 39 | M | 11/11/86 | . | . | . | . | . |
| 12 | A008 | 26 | | | 1 | 126 | 80 | 182 | 05/22/09 |

## 排除未匹配的观察

### 概述

默认情况下，DATA 步骤匹配合并会组合所有输入数据集中的所有观察。

要从输出数据集中排除未匹配的观察，请在 DATA 步骤中使用以下方法：

- 使用 IN= 数据集选项创建并命名一个变量，以指示该数据集是否向当前观察提供了数据。
- 使用子集 IF 语句检查 IN= 值，仅将匹配的观察写入合并的数据集

### 标识两个数据集中的观察

要匹配合并数据集 Cert.Demog 和 Cert.Visit 并仅选择同时出现在两个数据集中的观察，请使用 IN= 创建两个临时变量 Indemog 和 Invist。IN= 变量是一个临时变量，在 DATA 步骤期间可供程序语句使用，但不包含在输出 SAS 数据集中。

## 语法，IN= 数据集选项：

```
(IN= variable)
```

- IN= 选项（在括号中）跟在数据集名称之后。
- variable 指定要创建的变量名。

在 DATA 步骤中，如果该数据集向当前观察提供了数据，则变量的值为 1；否则，其值为 0。

包含 IN= 选项的 DATA 步骤如下所示。第一个 IN= 创建临时变量 Indemog，当来自 Cert.Demog 的观察对当前观察有贡献时，其值设为 1；否则，设为 0。同样，Invisit 的值取决于 Cert.Visit 是否对观察有贡献。

```
data work.merged;
merge cert.demog(in=indemog)
      cert.visit(in=invisit
      rename=(date=BirthDate));
by id;
run;
```

> **提示** 要为给定数据集指定多个数据集选项，请将选项括在一组括号中。

## 选择匹配的观察

要仅选择同时出现在 Cert.Demog 和 Cert.Visit 中的观察，请在 DATA 步骤中指定子集 IF 语句。

子集 IF 语句检查 Indemog 和 Invisit 的值，并仅处理满足表达式条件的那些观察。条件是 Cert.Demog 和 Cert.Visit 均对观察有贡献。如果满足条件，则将新观察写入 Work.Merged；否则，删除该观察。

```
data work.merged;
merge cert.demog(in=indemog
      rename=(date=BirthDate))
      cert.visit(in=invisit
      rename=(date=VisitDate));
by id;
if indemog=1 and invisit=1;
run;
proc print data=work.merged;
run;
```

在之前的示例中，Work.Merged 包含 12 个观察。在下面的输出中，请注意只有 10 个观察满足 IF 表达式中的条件。

### 图 10.15 选择匹配的观察

| 观察 | ID | 年龄 | 性别 | 出生日期 | 访问 | 收缩压 | 舒张压 | 体重 | 访问日期 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | A001 | 23 | M | 05/22/86 | 1 | 140 | 85 | 195 | 11/05/09 |
| 2 | A001 | 38 | M | 05/22/86 | 2 | 138 | 90 | 198 | 10/13/09 |
| 3 | A001 | 35 | M | 05/22/86 | 3 | 145 | 95 | 200 | 07/04/09 |
| 4 | A002 | 22 | M | 06/15/74 | 1 | 121 | 75 | 168 | 04/14/09 |
| 5 | A003 | 38 | F | 08/17/83 | 1 | 118 | 68 | 125 | 08/12/09 |
| 6 | A003 | 41 | F | 08/17/83 | 2 | 112 | 65 | 123 | 08/21/09 |
| 7 | A004 | 26 | F | 01/27/70 | 1 | 143 | 86 | 204 | 03/30/09 |
| 8 | A005 | 33 | F | 02/24/61 | 1 | 136 | 76 | 174 | 02/27/09 |
| 9 | A005 | 31 | F | 02/24/61 | 2 | 132 | 78 | 175 | 07/11/09 |
| 10 | A005 | 29 | F | 02/24/61 | 3 | 134 | 78 | 176 | 04/16/09 |

SAS 对 IF 语句中的表达式求值，结果可能为非零、零或缺失。非零且非缺失的结果会使表达式为真；零或缺失的结果会使表达式为假。

可以用以下任一方式指定前一个示例中的子集 IF 语句。第一个 IF 语句专门检查值为 1。第二个 IF 语句检查既不是缺失也不是 0 的值（对于 IN= 变量，该值始终为 1）。

```
if indemog=1 and invisit=1;
if indemog and invisit;
```

## 章节测验

为每个问题选择最佳答案。使用附录中的答案键检查您的答案。

1. 哪个程序将 Work.One 和 Work.Two 合并以生成 Work.Three？

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_189_0.png)

```
a. data work.three,
set work.one;
set work.two;
run;
proc print data=work.three;
run;
```

- b. data work.three;
   set work.one work.two;
   run;
   proc print data=work.three;
   run;

- c. data work.three;
   set work.one work.two;
   by varx;
   run;
   proc print data=work.three;
   run;

- d. data work.three;
   merge work.one work.two;
   by varx;
   run;
   proc print data=work.three;
   run;

2. 哪个程序将 Cert.Props1 和 Cert.Props2 合并以生成 Work.Props3？

Cert.Props1

| 演员 | 道具 |
|---|---|
| Curly | Anvil |
| Larry | Ladder |
| Moe | Poker |

Cert.Props2

| 演员 | 道具 |
|---|---|
| Curly | Ladder |
| Moe | Pliers |

Work.Props3

| 演员 | 道具 |
|---|---|
| Curly | Anvil |
| Larry | Ladder |
| Moe | Poker |
| Curly | Ladder |
| Moe | Pliers |

- a. data work.props3;
   set cert.props1;
   set cert.props2;
   run;

- b. data work.props3;
   set cert.props1 cert.props2;
   run;

- c. data work.props3;
   set cert.props1 cert.props2;
   by actor;
   run;

- d. data work.props3;
   merge cert.props1 cert.props2;
   by actor;
   run;

3. 如果提交以下程序，将创建哪个新数据集？

| 职业 | 监督 | 财务 |
|---|---|---|
| 72 | 26 | 9 |
| 63 | 76 | 7 |
| 96 | 31 | 7 |
| 96 | 98 | 6 |
| 84 | 94 | 6 |

| 多样性 | 反馈 | 自主权 |
|---|---|---|
| 10 | 11 | 70 |
| 85 | 22 | 93 |
| 83 | 63 | 73 |
| 82 | 75 | 97 |
| 36 | 77 | 97 |

```
data work.jobsatis;
set work.dataone work.datatwo;
run;
proc print data=work.jobsatis noobs;
run;
```

- a.

| 职业 | 监督 | 财务 | 多样性 | 反馈 | 自主权 |
|---|---|---|---|---|---|
| 72 | 26 | 9 | . | . | . |
| 63 | 76 | 7 | . | . | . |
| 96 | 31 | 7 | . | . | . |
| 96 | 98 | 6 | . | . | . |
| 84 | 94 | 6 | . | . | . |
| . | . | . | 10 | 11 | 70 |
| . | . | . | 85 | 22 | 93 |
| . | . | . | 83 | 63 | 73 |
| . | . | . | 82 | 75 | 97 |
| . | . | . | 36 | 77 | 97 |

- b.

| 职业 | 监督 | 财务 | 多样性 | 反馈 | 自主权 |
|---|---|---|---|---|---|
| 72 | 26 | 9 | 10 | 11 | 70 |
| 63 | 76 | 7 | 85 | 22 | 93 |
| 96 | 31 | 7 | 83 | 63 | 73 |
| 96 | 98 | 6 | 82 | 75 | 97 |
| 84 | 94 | 6 | 36 | 77 | 97 |

- c.

| 职业 | 监督 | 财务 |
| :--- | :--- | :--- |
| 72 | 26 | 9 |
| 63 | 76 | 7 |
| 96 | 31 | 7 |
| 96 | 98 | 6 |
| 84 | 94 | 6 |
| 10 | 11 | 70 |
| 85 | 22 | 93 |
| 83 | 63 | 73 |
| 82 | 75 | 97 |
| 36 | 77 | 97 |

- d. 以上都不是

4. 如果按所示顺序连接以下数据集，新数据集中第 2 个观察的 Sale 值是多少？

| ID | 姓名 |
| :--- | :--- |
| 1 | Nay Rong |
| 2 | Kelly Windsor |
| 3 | Julio Meraz |
| 4 | Richard Krabill |

| ID | 销售额 |
| :--- | :--- |
| 1 | $28,000 |
| 2 | $30,000 |
| 2 | $40,000 |
| 3 | $15,000 |
| 3 | $20,000 |
| 3 | $25,000 |
| 4 | $35,000 |

| ID | 奖金 |
| :--- | :--- |
| 1 | $2,000 |
| 2 | $4,000 |
| 3 | $3,000 |
| 4 | $2,500 |

- a. 缺失
- b. $30,000
- c. $40,000
- d. 无法连接这些数据集。

5. 如果按变量 SSN 合并以下数据集，会发生什么？

| SSN | 年龄 |
| :--- | :--- |
| 029-46-9261 | 39 |
| 074-53-9892 | 34 |
| 228-88-9649 | 32 |
| 442-21-8075 | 12 |
| 446-93-2122 | 36 |
| 776-84-5391 | 28 |
| 929-75-0218 | 27 |

| SSN | 年龄 | 日期 |
| :--- | :--- | :--- |
| 029-46-9261 | 37 | 02/15/95 |
| 074-53-9892 | 32 | 05/22/97 |
| 228-88-9649 | 30 | 03/04/96 |
| 442-21-8075 | 10 | 11/22/95 |
| 446-93-2122 | 34 | 07/08/96 |
| 776-84-5391 | 26 | 12/15/96 |
| 929-75-0218 | 25 | 04/30/97 |






- a. 数据集 1 中的 Age 值会覆盖数据集 2 中的 Age 值。
- b. 数据集 2 中的 Age 值会覆盖数据集 1 中的 Age 值。
- c. DATA 步骤失败，因为两个数据集包含同名变量且值不同。
- d. 数据集 2 中的 Age 值被设置为缺失值。

6. 假设你要合并下面的数据集 Cert.Set1 和 Cert.Set2：

| ID | Sex | Age |
|---|---|---|
| 1128 | F | 48 |
| 1274 | F | 50 |
| 1387 | F | 57 |
| 2304 | F | 16 |
| 2486 | F | 63 |
| 4425 | F | 48 |
| 4759 | F | 60 |
| 5438 | F | 42 |
| 6488 | F | 59 |
| 9012 | F | 39 |
| 9125 | F | 56 |

| ID | Height | Weight |
|---|---|---|
| 1129 | 61 | 137 |
| 1387 | 64 | 142 |
| 2304 | 61 | 102 |
| 5438 | 62 | 168 |
| 6488 | 64 | 154 |
| 9012 | 63 | 157 |
| 9125 | 64 | 159 |

以下程序会创建哪个输出？

```
data work.merged;
   merge cert.set1(in=in1) cert.set2(in=in2);
   by id;
   if in1 and in2;
run;
proc print data=work.merged;
run;
```

- a.

| Obs | ID | Sex | Age | Height | Weight |
|---|---|---|---|---|---|
| 1 | 1387 | F | 57 | 64 | 142 |
| 2 | 2304 | F | 16 | 61 | 102 |
| 3 | 5438 | F | 42 | 62 | 168 |
| 4 | 6488 | F | 59 | 64 | 154 |
| 5 | 9012 | F | 39 | 63 | 157 |
| 6 | 9125 | F | 56 | 64 | 159 |

- b.

| Obs | ID | Sex | Age | Height | Weight |
|---|---|---|---|---|---|
| 1 | 1128 | F | 48 | . | . |
| 2 | 1129 | . | . | 61 | 137 |
| 3 | 1274 | F | 50 | . | . |
| 4 | 1387 | F | 57 | . | . |
| 5 | 1387 | . | . | 64 | 142 |
| 6 | 2304 | F | 16 | . | . |
| 7 | 2304 | . | . | 61 | 102 |
| 8 | 2486 | F | 63 | . | . |
| 9 | 4425 | F | 48 | . | . |
| 10 | 4759 | F | 60 | . | . |
| 11 | 5438 | F | 42 | . | . |
| 12 | 5438 | . | . | 62 | 168 |
| 13 | 6488 | F | 59 | . | . |
| 14 | 6488 | . | . | 64 | 154 |
| 15 | 9012 | F | 39 | . | . |
| 16 | 9012 | . | . | 63 | 157 |
| 17 | 9125 | F | 56 | . | . |
| 18 | 9125 | . | . | 64 | 159 |

- c.

| Obs | ID | Sex | Age | Height | Weight |
|---|---|---|---|---|---|
| 1 | 1129 | F | 48 | 61 | 137 |
| 2 | 1387 | F | 50 | 64 | 142 |
| 3 | 2304 | F | 57 | 61 | 102 |
| 4 | 5438 | F | 16 | 62 | 168 |
| 5 | 6488 | F | 63 | 64 | 154 |
| 6 | 9012 | F | 48 | 63 | 157 |
| 7 | 9125 | F | 60 | 64 | 159 |

- d. 以上都不是

7. 数据集 Cert.Spring 和 Cert.Summer 都包含名为 Blue 的变量。合并这两个数据集时，如何防止变量 Blue 的值被覆盖？

- a. data work.merged;
merge cert.spring(in=blue)
cert.summer;
by fabric;
run;

- b. data work.merged;
merge cert.spring(out=blue)
cert.summer;
run;

- c. data work.merged;
merge cert.spring(blue=navy)
by cert.summer;
by fabric;
run;

- d. data work.merged;
merge cert.spring(rename=(blue=navy))
by cert.summer;
by fabric;
run;

8. 如果提交以下程序来合并 Cert.Donors1 和 Cert.Donors2（如下所示），会发生什么情况？

```
data work.merged;
merge cert.donors1 cert.donors2;
by id;
run;
```

| ID | Type | Units |
|---|---|---|
| 2304 | O | 16 |
| 1129 | A | 48 |
| 1129 | A | 50 |
| 1129 | A | 57 |
| 2486 | B | 63 |

| ID | Code | Units |
|---|---|---|
| 6488 | 65 | 27 |
| 1129 | 63 | 32 |
| 5438 | 62 | 39 |
| 2304 | 61 | 45 |
| 1387 | 64 | 67 |

- a. 合并后的数据集包含一些缺失值，因为并非所有观测值在另一个数据集中都有匹配的观测值。
- b. 合并后的数据集包含八个观测值。
- c. DATA 步骤会产生错误。
- d. Cert.Donors2 中的 Units 值会覆盖 Cert.Donors1 中的 Units 值。

9. 如果按 ID 合并下面的 Cert.Staff1 和 Cert.Staff2，新数据集包含多少个观测值？

| ID | Name | Dept | Project |
|---|---|---|---|
| 000 | Miguel | A12 | Document |
| 111 | Fred | B45 | Survey |
| 222 | Diane | B45 | Document |
| 888 | Monique | A12 | Document |
| 999 | Vien | D03 | Survey |

| ID | Name | Hours |
|---|---|---|
| 111 | Fred | 35 |
| 222 | Diana | 40 |
| 777 | Steve | 0 |
| 888 | Monique | 37 |

- a. 4
- b. 5
- c. 6
- d. 9

10. 如果按 ID 合并数据集 Work.Reps、Work.Close 和 Work.Bonus，新数据集中第三个观测值的 Bonus 值是多少？

| ID | Name |
|---|---|
| 1 | Nay Rong |
| 2 | Kelly Windsor |
| 3 | Julio Meraz |
| 4 | Richard Krabill |

| ID | Sale |
|---|---|
| 1 | $28,000 |
| 2 | $30,000 |
| 2 | $40,000 |
| 3 | $15,000 |
| 3 | $20,000 |
| 3 | $25,000 |
| 4 | $35,000 |

| ID | Bonus |
|---|---|
| 1 | $2,000 |
| 2 | $4,000 |
| 3 | $3,000 |
| 4 | $2,500 |

- a. $4,000
- b. $3,000
- c. 缺失值
- d. 根据所给信息无法判断。

# 第 11 章
使用 DO 循环处理数据

- DO 循环基础 .................................................... 193
  - 使用分组语句和 DO 组的基础 ............ 193
  - 示例：DO 和 END 语句 ....................................... 194
  - DO 语句，迭代语法 ....................................... 195
  - 示例：处理迭代 DO 循环 ............................. 196
- 构建 DO 循环 .................................................... 198
  - DO 循环执行 ........................................................ 198
  - 使用显式 OUTPUT 语句 ..................................... 199
  - 递减 DO 循环 .................................................. 199
  - 指定一系列项目 ........................................... 200
- 嵌套 DO 循环 ........................................................... 201
  - 缩进和嵌套 DO 组 ...................................... 201
  - 示例：嵌套 DO 循环 ........................................... 201
- 迭代处理数据集中的观测值 .................. 203
- 有条件地执行 DO 循环 ....................................... 204
  - 概述 ...................................................................... 204
  - 使用 DO UNTIL 语句 ......................................... 204
  - 使用 DO WHILE 语句 ......................................... 205
- 章节测验 ................................................................. 206

## DO 循环基础

### 使用分组语句和 DO 组的基础

使用 DO 组可以将一组语句作为一个单元执行。
要构建 DO 组，请使用 DO 和 END 语句以及其他 SAS 语句。

DO 组的语法：

```
DO;
SAS statements
END;
```

- DO 语句启动 DO 组处理。
- DO 和 END 语句之间的 SAS 语句称为 DO 组，并作为一个单元执行。
- END 语句终止 DO 组处理。
- 提示：可以在 DO 组中嵌套 DO 语句。

可以在 IF-THEN/ELSE 语句和 SELECT 组中使用 DO 组，以便在条件操作中执行多个语句。

### 示例：DO 和 END 语句

在这个简单的 DO 组中，仅当 TotalTime 大于 800 时才执行 DO 和 END 之间的语句。如果 TotalTime 小于或等于 800，则不执行 DO 组中的语句，程序将继续执行相应 ELSE 语句后面的赋值语句。

```
data work.stresstest;
   set cert.tests;
   TotalTime=(timemin*60)+timesec;
   retain SumSec 5400;
   sumsec+totaltime;
   length TestLength $6 Message $20;
   if totaltime=800 then
   do;
      TestLength='Long';
      message='Run blood panel';
   end;
   else if 750<=totaltime<800 then TestLength='Normal';
   else if totaltime<750 then TestLength='Short';
   run;
   proc print data=work.stresstest;
   run;
```

### 输出 11.1 PROC PRINT 输出 Work.StressTest（部分输出）

| Obs | ID | Name | TimeSec | Tolerance | TotalTime | SumSec | TestLength | Message |
|---|---|---|---|---|---|---|---|---|
| 1 | 2458 | Murray, W | 38 | D | 758 | 6158 | Normal | |
| ... more observations ... | | | | | | | | |
| 7 | 2552 | Roberston, P | 41 | D | 941 | 10411 | Long | Run blood panel |
| ... more observations ... | | | | | | | | |
| 10 | 2568 | Eberhardt, S | 49 | N | 1009 | 12835 | Long | Run blood panel |
| 11 | 2571 | Nunnelly, A | 2 | I | 902 | 13737 | Long | Run blood panel |
| ... more observations ... | | | | | | | | |
| 13 | 2574 | Peterson, V | 9 | D | 849 | 15317 | Long | Run blood panel |
| ... more observations ... | | | | | | | | |
| 15 | 2578 | Cameron, L | 27 | I | 867 | 16870 | Long | Run blood panel |
| ... more observations ... | | | | | | | | |
| 17 | 2584 | Takahashi, Y | 7 | D | 967 | 18636 | Long | Run blood panel |
| 18 | 2586 | Derber, B | 35 | N | 1055 | 19691 | Long | Run blood panel |
| 19 | 2588 | Ivan, H | 41 | N | 941 | 20632 | Long | Run blood panel |
| 20 | 2589 | Wilcox, E | 57 | I | 897 | 21529 | Long | Run blood panel |

### DO 语句，迭代语法

迭代 DO 语句根据索引变量的值重复执行 DO 和 END 语句之间的语句。




语法，DO 语句，迭代：

```
DO index-variable=specification-1 < , ...specification-n>;
...more SAS statements...
END;
```

- index-variable 指定一个变量，其值控制 DO 组的执行。

> **注意：**
> **避免在 DO 组内更改索引变量。** 如果在迭代 DO 组内修改索引变量，可能会导致无限循环。

注：除非您指定删除它，否则索引变量会包含在正在创建的数据集中。

- specification 表示一个表达式或一系列表达式，例如：

```
start < TO stop > < BY increment > < WHILE(expression) | UNTIL(expression)>
```

DO 组首先在 index-variable 等于 start 时执行。start 的值在循环第一次执行前求值。

- start 指定索引变量的初始值。

> **提示：**
> 在 DO 组内对 stop 所做的任何更改都不会影响迭代次数。要在循环处理完成前停止迭代，请更改 index-variable 的值，或使用 LEAVE 语句转到循环外部的语句。

- TO stop 指定索引变量的结束值。

- BY increment 指定一个正数或负数（或产生数字的表达式）来控制 index-variable 的增量。

increment 的值在循环执行前求值。如果未指定增量，则索引变量增加 1。当 increment 为正数时，start 必须是下界，而 stop（如果存在）必须是循环的上界。如果 increment 为负数，start 必须是上界，而 stop（如果存在）必须是循环的下界。

- WHILE(expression) | UNTIL(expression) 在 DO 组执行前或执行后求值您指定的任何 SAS 表达式。将表达式括在括号中。

WHILE 表达式在每次循环执行前求值，因此只要表达式为真，组内的语句就会重复执行。UNTIL 表达式在每次循环执行后求值，因此组内的语句会重复执行，直到表达式为真。

注：可选的 TO 和 BY 子句的顺序可以颠倒。

注：当使用多个 specification 时，每个 specification 在其执行前都会被求值。

## 示例：处理迭代 DO 循环

DO 循环会重复处理一组语句，而非只执行一次。这可以大大减少重复计算所需的语句数量。例如，这 12 个求和语句计算公司来自投资的年度收益。请注意，所有 12 个语句都相同。

```
data work.earn (drop=month);
set cert.master;
Earned=0;
earned+(amount+earned)*(rate/12);
earned+(amount+earned)*(rate/12);
earned+(amount+earned)*(rate/12);
earned+(amount+earned)*(rate/12);
earned+(amount+earned)*(rate/12);
earned+(amount+earned)*(rate/12);
earned+(amount+earned)*(rate/12);
earned+(amount+earned)*(rate/12);
earned+(amount+earned)*(rate/12);
earned+(amount+earned)*(rate/12);
earned+(amount+earned)*(rate/12);
earned+(amount+earned)*(rate/12);
run;
```

在此程序中，每个求和语句累积某项投资一个月所赚取的计算利息。变量 Earned 在 DATA 步中创建，用于存储已赚取的利息。该投资按月复利，意味着已赚取利息的值是累积的。

相比之下，DO 循环使您能够使用更少的语句达到相同的结果。在此示例中，求和语句在 DATA 步的每次迭代期间在 DO 循环内执行 12 次。在此示例中，DO 组 Month 是索引变量，1 是起始变量，12 是停止变量。

```
data work.earnings (drop=month);
   set cert.master;
   Earned=0;
   do month=1 to 12;
      earned=(amount+earned)*(rate/12);
   end;
   Balance=Amount+Earned;
run;
proc print data=work.earnings;
run;
```

## Output 11.2 Work.Earnings 的 PROC PRINT 输出

| 观测 | 账户 | 金额 | 利率 | 已赚取 | 余额 |
|---|---|---|---|---|---|
| 1 | 1025 | 9600 | 0.07 | 693.985 | 10293.98 |
| 2 | 1026 | 1500 | 0.05 | 76.743 | 1576.74 |
| 3 | 1027 | 2500 | 0.05 | 127.905 | 2627.90 |
| 4 | 1028 | 5000 | 0.08 | 414.998 | 5415.00 |
| 5 | 1029 | 6500 | 0.07 | 469.886 | 6969.89 |
| 6 | 1030 | 5000 | 0.07 | 361.450 | 5361.45 |
| 7 | 1031 | 4000 | 0.06 | 246.711 | 4246.71 |
| 8 | 1032 | 3000 | 0.01 | 30.138 | 3030.14 |
| 9 | 1033 | 2500 | 0.04 | 101.854 | 2601.85 |
| 10 | 1034 | 3500 | 0.04 | 142.595 | 3642.60 |
| 11 | 1035 | 1000 | 0.02 | 20.184 | 1020.18 |

## 构建 DO 循环

### DO 循环执行

以下是 DO 循环在 DATA 步中的执行方式。此示例对一年期投资每月赚取的利息求和。

```
data work.earnings;
Amount=1000;
Rate=0.75/12;
do month=1 to 12;
   Earned=(amount+earned)*rate;
end;
run;
```

此 DATA 步不从外部源读取数据。提交后，它会编译，然后仅执行一次以生成数据。在编译期间，为 Work.Earnings 数据集创建程序数据向量。

程序数据向量

| _N_ | 金额 | 利率 | month | 已赚取 |
|---|---|---|---|---|
| . | . | . | . | . |

当 DATA 步执行时，Amount 和 Rate 的值会被赋予。

程序数据向量

| _N_ | 金额 | 利率 | month | 已赚取 |
|---|---|---|---|---|
| 1 | 1000 | 0.0625 | . | 0 |

接下来，DO 循环执行。在 DO 循环的每次执行期间，会计算 Earned 的值并将其加到其先前的值上。然后，Month 的值会递增。在第 12 次执行 DO 循环时，Month 的值递增到 12，Earned 的值为 1069.839。

程序数据向量

| _N_ | 金额 | 利率 | month | 已赚取 |
|---|---|---|---|---|
| 1 | 1000 | 0.0625 | 12 | 1069.83 |

在第 12 次执行 DO 循环后，Month 的值递增到 13。因为 13 超过了迭代 DO 语句的停止值，所以 DO 循环停止执行，处理继续到下一个 DATA 步语句。达到 DATA 步的末尾，值被写入 Work.Earnings 数据集，在此示例中，DATA 步结束。只有一个观测值被写入数据集。

### 图 11.1 SAS 数据集 Work.Earnings

| | 金额 | 利率 | month | 已赚取 |
|---|---|---|---|---|
| 1 | 1000 | 0.0625 | 13 | 1069.899918 |

请注意，索引变量 Month 也存储在数据集中。在大多数情况下，索引变量仅用于处理 DO 循环，可以从数据集中删除。

## 使用显式 OUTPUT 语句

要为 DO 循环的每次迭代创建一个观测值，请将 OUTPUT 语句放在循环内。默认情况下，每个 DATA 步在步末包含一个隐式 OUTPUT 语句。但在 DATA 步中放置显式 OUTPUT 语句会覆盖自动输出，导致 SAS 仅在执行显式 OUTPUT 语句时才向数据集添加观测值。

前一个示例创建了一个观测值，因为它在 DATA 步末尾使用了自动输出。在以下示例中，OUTPUT 语句覆盖了自动输出，因此 DATA 步写入 20 个观测值。

```
data work.earn;
   Value=2000;
   do Year=1 to 20;
      Interest=value * .075;
      value+interest;
      output;
   end;
run;
proc print data=work.earn;
run;
```

## 图 11.2 HTML 输出：每个 DO 循环内的 OUTPUT 语句（部分输出）

| 观测 | 值 | 利息 |
|---|---|---|
| 1 | 2150.00 | 150.000 |
| 2 | 2311.25 | 161.250 |
| 3 | 2484.59 | 173.344 |
| 4 | 2670.94 | 186.345 |
| 5 | 2871.26 | 200.320 |
| ... more observations ... | | |
| 15 | 5917.75 | 412.867 |
| 16 | 6361.59 | 443.832 |
| 17 | 6838.71 | 477.119 |
| 18 | 7351.61 | 512.903 |
| 19 | 7902.98 | 551.371 |
| 20 | 8495.70 | 592.723 |

## 递减 DO 循环

您可以通过为 BY 子句指定负值来递减 DO 循环的索引变量。例如，此迭代 DO 语句中的规范会减少索引



变量减1，得到的值为5、4、3、2和1。以下简短示例向您展示语法。

```
DO index-variable=5 to 1 by -1;
...more SAS statements...
END;
```

当使用负数BY子句值时，起始值必须始终大于结束值，以便在每次迭代期间减少索引变量。

```
DO index-variable=5 to 1 by -1;
...more SAS statements...
END;
```

## 指定一系列项目

您还可以通过列出一系列项目来指定DO循环执行的次数。

```
Syntax, DO loop with a variable list:
DO index-variable=value1, value2, value3...;
...more SAS statements...
END;
values can be character or numeric.
```

当DO循环执行时，它对系列中的每个项目执行一次。索引变量等于当前项目的值。必须使用逗号分隔系列中的项目。

要列出系列中的项目，必须按语法所示指定以下之一：

- 所有数值。
  ```
  DO index-variable=2,5,9,13,27;
  ...more SAS statements...
  END;
  ```

- 所有字符值，均用引号括起来。
  ```
  DO index-variable='MON', 'TUE', 'WED', 'THU', 'FRI';
  ...more SAS statements...
  END;
  ```

- 所有变量名。索引变量采用指定变量的值。
  ```
  DO index-variable=win,place,show;
  ...more SAS statements...
  END;
  ```

变量名必须表示全部数值或全部字符值。不要将变量名用引号括起来。

## 嵌套DO循环

### 缩进和嵌套DO组

您可以将DO组嵌套到任何级别，就像嵌套IF-THEN/ELSE语句一样。

注意：系统的内存功能可能会限制您可以使用的嵌套DO语句的数量。

以下是嵌套DO组的示例结构：

```
do;
...more SAS statements...;
    do;
    ...more SAS statements...;
    do;
    ...more SAS statements...;
    end;
    end;
end;
```

提示：将DO组中的语句缩进是良好的做法，如上述语句所示，以便其位置指示嵌套级别。

### 示例：嵌套DO循环

迭代DO语句可以在DO循环中执行。将一个DO循环放在另一个DO循环中称为嵌套。

```
do i=1 to 20;
...more SAS statements...
    do j=1 to 10;
    ...more SAS statements...
    end;
...more SAS statements...
end;
```

以下DATA步骤计算一年期投资的价值，年利率为7.5%，按月复利。

```
data work.earn;
Capital=2000;
do month=1 to 12;
Interest=capital*(.075/12);
capital+interest;
end;
run;
```

假设每年向投资中追加相同金额的资本，持续20年。新程序必须对20年中的每个月进行计算。为此，您可以将每月计算包含在另一个执行20次的DO循环中。

```
data work.earn;
do year=1 to 20;
Capital+2000;
do month=1 to 12;
Interest=Capital*(.075/12);
capital+interest;
end;
end;
run;
```

在外部DO循环的每次迭代期间，资本将额外增加2,000，嵌套DO循环执行12次。

```
data work.earn;
do year=1 to 20;
Capital+2000;
do month=1 to 12;
Interest=Capital*(.075/12);
capital+interest;
end;
end;
run;
```

请记住，为了使嵌套DO循环正确执行，必须执行以下操作：

- 在每个迭代DO语句中分配唯一的索引变量名。

```
data work.earn;
do year=1 to 20;
Capital+2000;
do month=1 to 12;
Interest=Capital*(.075/12);
capital+interest;
end;
end;
run;
```

- 用END语句结束每个DO循环。

```
data work.earn;
do year=1 to 20;
Capital+2000;
do month=1 to 12;
Interest=Capital*(.075/12);
capital+interest;
end;
end;
run;
```

如上所示，缩进每个DO循环中的语句，更容易管理嵌套DO循环。

## 迭代处理数据集中的观测值

之前的DATA步骤示例使用DO循环从DATA步骤的一次迭代中生成一个或多个观测值。也可以编写一个读取数据集并使用输入数据集中的变量来计算新变量值的DATA步骤。

SAS数据集Work.CDRates包含多家机构提供的定期存款（CD）利率。

假设您想比较每张CD在到期时以5,000美元投资能赚取多少。以下DATA步骤创建一个新数据集Work.Compare，其中包含新增变量Investment。

```
data work.compare(drop=i);
set work.cdrates;
Investment=5000;
do i=1 to years;
   investment=rate*investment;
end;
run;
proc print data=work.compare;
run;
```

索引变量仅用于执行DO循环，因此它从新数据集中删除。请注意，数据集变量Years在迭代DO语句中用作停止值。因此，DO循环执行的次数由Years的当前值指定。

DATA步骤的每次迭代期间会发生以下情况：

- 从Work.CDRates读取一个观测值。
- 将值5000赋给变量Investment。
- DO循环根据Years的当前值执行。
- Investment的值递增（每次DO循环执行时），使用Rate的当前值。

在DATA步骤的第一次迭代结束时，第一个观测值被写入Work.Compare数据集。控制返回到DATA步骤的顶部，并从Work.CDRates读取下一个观测值。这些步骤对Work.CDRates中的每个观测值重复。生成的数据集包含从Work.CDRates读取的所有观测值的计算Investment值。

**图 11.3** HTML输出：Work.Compare数据集

| 观测值 | 机构 | 利率 | 年限 | 投资额 |
|---|---|---|---|---|
| 1 | MBNA America | 0.0817 | 5 | 7404.64 |
| 2 | Metropolitan Bank | 0.0814 | 3 | 6323.09 |
| 3 | Standard Pacific | 0.0806 | 4 | 6817.57 |

## 有条件地执行DO循环

### 概述

迭代DO语句为DO循环指定固定次数的迭代。但是，有时您希望执行DO循环直到达到某个条件或在条件存在时执行，但不知道需要多少次迭代。

假设您想计算投资达到50,000美元所需的年数。在以下DATA步骤中，使用迭代DO语句不合适，因为您正在尝试确定Capital达到50,000美元所需的迭代次数。

```
data work.invest;
do year=1 to 2;
Capital+2000;
capital=capital*.10;
end;
run;
```

DO WHILE和DO UNTIL语句使您能够根据条件为真或假来执行DO循环。

### 使用DO UNTIL语句

DO UNTIL语句执行DO循环，直到表达式变为真。

```
Syntax, DO UNTIL statement:

DO UNTIL(expression);
...more SAS statements...

END;

expression is a valid SAS expression enclosed in parentheses.
```

表达式直到循环底部才被求值。因此，DO UNTIL循环至少执行一次。当表达式被求值为真时，DO循环停止。

假设您想知道，如果每年向年利率为10%的账户存入2,000美元，需要多少年才能赚取50,000美元。以下DATA步骤使用DO UNTIL语句执行计算，直到达到50,000美元。DO循环的每次迭代表表一年。

```
data work.invest;
do until(capital=50000);
capital+2000;
capital=capital*.10;
Year+1;
end;
run;
```

DO循环的每次迭代期间会发生以下情况：

- 向Capital的值添加2000，以反映每年2,000美元的存款。
- 向Capital添加10%的利息。
- Year的值递增1。

因为DO UNTIL语句中没有索引变量，变量Year在求和语句中创建以计算DO循环的迭代次数。该程序生成一个包含以下所示单个观测值的数据集。要累积超过50,000美元的资本，需要13年（以及13次DO循环迭代）。

**图 11.4** SAS数据集Work.Invest。累积超过50,000美元

| | 资本 | 年份 |
|---|---|---|
| 1 | 53949.97 | 13 |

### 使用DO WHILE语句

与DO UNTIL语句类似，DO WHILE语句有条件地执行DO循环。您可以使用DO WHILE语句在表达式为真时执行DO循环。

```
Syntax, DO WHILE statement:
DO WHILE(expression);
...more SAS statements...
END;
expression is a valid SAS expression enclosed in parentheses.
```

DO UNTIL和DO WHILE语句之间的一个重要区别是，DO WHILE表达式在DO循环顶部求值。如果第一次求值时表达式为假，则DO循环永远不会执行。例如，在以下程序中，DO循环不执行，因为Capital的值最初为零，小于50,000。

```
data work.invest;
do while(Capital<=50000);
   capital+2000;
   capital=capital*.10;
   Year+1;
end;
run;
```

假设您还想将投资资本的年限限制在10年。您可以将UNTIL或WHILE表达式添加到迭代DO语句中，以进一步控制迭代次数。此迭代DO语句使您能够执行DO循环，直到Capital大于或等于50000，或直到DO循环执行10次，以先发生者为准。

```
data work.invest;
do year=1 to 10 until (Capital>=50000);
   capital+2000;
   capital=capital*.10;
end;
run;





## 章节测验

### 图 11.5 SAS 数据集 Work.Invest：执行 DO 循环直至 Capital >= $50,000

| | 年份 | 资本 |
|---|---|---|
| 1 | 10 | 35062.33 |

在此情况下，DO 循环在执行 10 次迭代后停止，Capital 的值从未达到 50000。如果将每年添加到 Capital 的金额增加到 4000，DO 循环在第八次迭代后停止执行，此时 Capital 的值超过 50000。

```
data work.invest;
do year=1 to 10 until (Capital>=50000);
capital+4000;
capital=capital*.10;
end;
run;
```

### 图 11.6 SAS 数据集 Work.Invest：使用 DO 循环增加添加到 Capital 的金额

| | 年份 | 资本 |
|---|---|---|
| 1 | 8 | 50317.91 |

在迭代 DO 语句中，UNTIL 和 WHILE 表达式的功能与 DO UNTIL 和 DO WHILE 语句类似。如以下语法所示，这两条语句都要求一个用括号括起来的有效 SAS 表达式。

```
DO index-variable=start TO stop BY increment UNTIL(expression);
DO index-variable=start TO stop BY increment WHILE(expression);
```

UNTIL 表达式在 DO 循环底部求值。因此，DO 循环至少执行一次。WHILE 表达式在 DO 循环执行之前求值。因此，如果条件最初为假，DO 循环永远不会执行。

### 章节测验

为每个问题选择最佳答案。使用附录中的答案键检查您的答案。

- 1. 关于使用 DO 循环，以下哪项陈述是错误的？
- a. 它们可以包含条件子句。
- b. 它们可以生成多个观测值。
- c. 它们可以用于合并 DATA 和 PROC 步骤。
- d. 它们可以用于读取数据。

- 2. 在以下 DO 循环的每次执行期间，Earned 的值会被计算并加到其先前的值上。这个 DO 循环执行多少次？

```
data work.earnings;
Amount=1000;
Rate=.075/12;
do month=1 to 12;
Earned= (amount+earned)*rate;
end;
run;
```

- a. 0
- b. 1
- c. 12
- d. 13

- 3. 每年 1 月 1 日，向账户投资 5,000 美元。完成以下 DATA 步骤，以确定如果以恒定利率 10% 投资，15 年后账户的价值。

```
data work.invest;
...
Capital+5000;
capital+(capital*.10);
end;
run;
```

- a. do count=1 to 15;
- b. do count=1 to 15 by 10%;
- c. do count=1 to capital;
- d. do count=capital to (capital*.10);

- 4. 在数据集 Work.Invest 中，Year 的存储值将是多少？

```
data work.invest;
do year=1990 to 2004;
Capital+5000;
capital+(capital*.10);
end;
run;
```

- a. 缺失值
- b. 1990
- c. 2004
- d. 2005

- 5. 关于以下所示程序，以下哪项陈述是错误的？

```
data work.invest;
do year=1990 to 2004;
Capital+5000;
capital+(capital*.10);
output;
end;
run;
```

- a. OUTPUT 语句将当前值立即写入数据集。
- b. 新数据集中 Year 的最后一个值是 2005。
- c. OUTPUT 语句覆盖 DATA 步骤末尾的自动输出。
- d. DO 循环执行 15 次迭代。

- 6. 数据集 Work.Earn 将包含多少个观测值？

```
data work.earn;
Value=2000;
do year=1 to 20;
   Interest=value*.075;
   Value+Interest;
   output;
end;
run;
```

- a. 0
- b. 1
- c. 19
- d. 20

- 7. 您将使用以下哪项来比较在三家不同银行每年投资 4,000 美元、为期五年、按月复利的结果？假设五年期固定利率。
- a. DO WHILE 语句
- b. 嵌套 DO 循环
- c. DO UNTIL 语句
- d. 一个 DO 组

- 8. 关于 DO UNTIL 语句，以下哪项陈述是错误的？
- a. 条件在循环顶部求值，在执行封闭语句之前。
- b. 封闭语句始终至少执行一次。
- c. DO 循环中的 SAS 语句会一直执行，直到指定条件为真。
- d. DO 循环必须有结束 END 语句。

- 9. 选择与以下程序生成相同结果的 DO WHILE 语句。

```
data work.invest;
capital=100000;
do until(Capital gt 500000);
   Year+1;
   capital+(capital*.10);
end;
run;
```

- a. do while(Capital ge 500000);
- b. do while(Capital=500000);
- c. do while(Capital le 500000);
- d. do while(Capital>500000);

- 10. 在以下程序中，完成语句，使程序在 Distance 达到 250 英里或使用了 10 加仑燃料时停止生成观测值。

```
data work.go250;
set cert.cars;
do gallons=1 to 10 ... ;
   Distance=gallons*mpg;
   output;
end;
run;
```

- a. while(Distance<=250)
- b. when (Distance>250)
- c. over (Distance le 250)
- d. until (Distance=250)

# 第 12 章 SAS 格式和输入格式

- 应用 SAS 格式和输入格式 ........................ 211
- 临时将格式分配给变量 ................ 211
- 指定 SAS 格式 .................................... 213
- 字段宽度 .............................................. 213
- 小数位数 ............................................ 214
- 示例：数据值和格式 ......................... 214
- FORMAT 过程 ...................................... 215
- 定义 ............................................... 215
- 关于 PROC FORMAT 的说明 .................................. 215
- PROC FORMAT 语句 ................................. 216
- 永久存储您的格式 .......................... 216
- 定义唯一格式 .................................. 217
- VALUE 语句 ....................................... 217
- 指定值范围 ................................... 218
- 将用户定义的格式与变量关联 ........... 219
- SAS 查找格式目录的方式 ............................. 219
- 将格式分配给变量 ............................ 220
- 显示用户定义的格式 ........................... 221
- 章节测验 . . . . . . . . . . . . . . . . . . . . . . . 224

### 应用 SAS 格式和输入格式

### 临时将格式分配给变量

在您的 SAS 报告中，格式控制数据值的显示方式。为了使过程输出中显示的数据值更易于理解，您可以使用 FORMAT 语句，该语句将格式与变量关联。

格式仅影响数据值在输出中的显示方式，而不影响其在 SAS 数据集中存储的实际数据值。

FORMAT 语句的语法：
FORMAT variable(s) format-name;
- variable(s) 是要按照特定模式写入其值的一个或多个变量的名称
- format-name 指定用于写出值的 SAS 格式或用户定义的格式。
提示：FORMAT 语句仅适用于其出现的 PROC 步骤。

您可以为每个变量使用单独的 FORMAT 语句，也可以在单个 FORMAT 语句中格式化多个变量（使用相同的格式或不同的格式）。

### 表 12.1 用于格式化数据的格式

| FORMAT 语句 | 描述 | 示例 |
|---|---|---|
| format date mmddyy8.; | 将格式 MMDDYY8. 与变量 Date 关联 | 01/06/17 |
| format net comma5.0 gross comma8.2; | 将格式 COMMA5.0 与变量 Net 关联，并将格式 COMMA8.2 与变量 Gross 关联 | 1,234 5,678.90 |
| format net gross dollar9.2; | 将格式 DOLLAR9.2 与变量 Net 和 Gross 都关联 | $1,234.00 $5,678.90 |

例如，以下 FORMAT 语句使用美元符号、逗号且不带小数位来写出变量 Fee 的值。

```
proc print data=cert.admit;
   var actlevel fee;
   where actlevel='HIGH';
   format fee dollar4.;
run;
```

### 图 12.1 FORMAT 语句输出

| 观测数 | ActLevel | 费用 |
|---|---|---|
| 1 | HIGH | $85 |
| 2 | HIGH | $125 |
| 6 | HIGH | $125 |
| 11 | HIGH | $150 |
| 14 | HIGH | $125 |
| 18 | HIGH | $85 |
| 20 | HIGH | $150 |





## 指定 SAS 格式

下表描述了报告中常用的一些 SAS 格式。

### 表 12.2 常用 SAS 格式

| 格式 | 描述 | 示例 |
| :--- | :--- | :--- |
| COMMAw.d | 指定包含逗号和小数位的值 | comma8.2 |
| DOLLARw.d | 指定包含美元符号、逗号和小数位的值 | dollar6.2 |
| MMDDYYw. | 指定形式为 09/12/17 (MMDDYY8.) 或 09/12/2017 (MMDDYY10.) 的日期值 | mmddyy10. |
| w. | 指定在 w 个空格中四舍五入到最接近整数的值 | 7. |
| w.d | 指定在 w 个空格中四舍五入到 d 个小数位的值 | 8.2 |
| $w. | 指定在 w 个空格中作为字符值的值 | $12. |
| DATEw. | 指定形式为 16OCT17 (DATE7.) 或 16OCT2017 (DATE9.) 的日期值 | date9. |

## 字段宽度

所有 SAS 格式都指定用于在输出中显示值的总字段宽度 (w)。例如，假设变量 Net 的最长值是一个四位数，例如 5400。要为 Net 指定 COMMAw.d 格式，您需要指定 5 或更大的字段宽度，因为它在输出中占据一个位置。您必须计算逗号，因为它在输出中占据一个位置。

注意：使用 SAS 格式时，请指定足够宽的字段宽度 (w) 以容纳最大可能的值。否则，值可能无法正确显示。

### 图 12.2 使用 FORMAT 语句指定字段宽度 (w)

```
format net comma5.0;
5 , 4 0 0
1 2 3 4 5
```

## 小数位数

对于数值变量，您还可以指定要在输出中显示的小数位数 (d)（如果有）。数字将四舍五入到指定的小数位数。在上面的示例中，不显示小数位数。

将整数 2030 写为 2,030.00 需要八个打印位置，包括两个小数位和小数点。

### 图 12.3 整数小数位数

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_217_0.png)

将 15374 格式化为带有美元符号、逗号和两位小数需要 10 个打印位置。

### 图 12.4 指定 10 个小数位数

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_217_1.png)

## 示例：数据值和格式

本表展示了使用不同格式、字段宽度和小数位数规范时，数据值的显示方式。

### 表 12.3 使用格式显示数据值

| 存储值 | 格式 | 显示值 |
| :--- | :--- | :--- |
| 38245.3975 | COMMA9.2 | 38,245.40 |
| 38245.3975 | 8.2 | 38245.40 |
| 38245.3975 | DOLLAR10.2 | $38,245.40 |
| 38245.3975 | DOLLAR9.2 | $38245.40 |
| 38245.3975 | DOLLAR8.2 | 38245.40 |
| 0 | MMDDYY8. | 01/01/60 |
| 0 | MMDDYY10. | 01/01/1960 |
| 0 | DATE7. | 01JAN60 |
| 0 | DATE9. | 01JAN1960 |

**提示** 如果格式太小，以下消息将写入 SAS 日志：
NOTE: At least one W.D format was too small for the number to be printed. The decimal might be shifted by the 'BEST' format.

## FORMAT 过程

### 定义

SAS 格式根据数据类型（数值、字符、日期、时间或时间戳）确定变量值的打印方式。

SAS informat 根据数据类型（数值、字符、日期、时间或时间戳）确定数据值的读取和存储方式。

### 关于 PROC FORMAT 的说明

SAS 为您提供可用于读取和写入数据的格式和 informat。但是，如果 SAS 格式或 informat 不满足您的需求，您可以使用 FORMAT 过程定义自己的格式和 informat。PROC FORMAT 将用户定义的格式和 informat 存储为 SAS 目录中的条目。

Work.Carsurvey 的以下输出中，Sex 的值为 1 或 2，Color 的值为 B、G、w 和 Y。SAS 不提供用于使 Sex 和 Color 的值更易读的格式。您可以创建自己的格式来格式化这些值。您还可以将格式应用于 Income 的值。

### 图 12.5 Work.Carsurvey 数据集

| 观测数 | 年龄 | 性别 | 收入 | 颜色 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 19 | 1 | 14000 | Y |
| 2 | 45 | 1 | 65000 | G |
| 3 | 62 | 2 | 35000 | W |
| 4 | 31 | 1 | 44000 | Y |
| 5 | 58 | 2 | 83000 | W |
| 6 | 68 | 1 | 44000 | B |
| 7 | 17 | 2 | 15000 | G |
| 8 | 70 | 2 | 33000 | B |

## PROC FORMAT 语句

要开始 PROC FORMAT 步骤，请使用 PROC FORMAT 语句。

### 语法，PROC FORMAT 语句：

```
PROC FORMAT <options>;
```

options 包括以下内容：

- LIBRARY=libref 指定用于存储用户定义格式永久目录的 SAS 库的 libref。
- FMTLIB 显示目录中所有格式的列表，以及它们值的描述。

每次使用 PROC FORMAT 创建格式时，格式都存储在格式目录中。如果 SAS 库不包含格式目录，SAS 会自动创建一个。如果您未指定 LIBRARY= 选项，格式将存储在名为 Work.Formats 的默认格式目录中。

libref Work 表示存储在 Work.Formats 中的任何格式都是临时格式；它仅在当前 SAS 会话中存在。

## 永久存储您的格式

要将格式存储在名为 Fmtlib.Formats 的永久格式目录中：

- 指定一个 LIBNAME 语句，将 libref 与要存储格式目录的永久 SAS 库相关联。

```
libname fmtlib 'c:\sas\formats\lib';
```

- 在 PROC FORMAT 语句中指定 LIBRARY= 选项，并指定 libref fmtlib。

```
PROC FORMAT LIBRARY=fmtlib;
```

LIBRARY= 选项接受格式库中的 libref 和 catalog，格式为 library.format。当 LIBRARY= 选项指定 libref 而不指定 catalog 时，PROC FORMAT 使用目录 Formats。

在后续 DATA 或 PROC 步骤中将用户定义的格式与变量关联时，请使用 LIBRARY libref 引用格式目录的位置。

在此 PROC FORMAT 步骤中创建的任何格式现在都存储在名为 Fmtlib.Formats 的永久格式目录中。

```
libname fmtlib 'C:\Users\Student1\formats\lib';
proc format library=fmtlib;
...more SAS statements...
run;
```

在上面的程序中，目录 Fmtlib.Formats 位于 SAS 库 C:\Users\Student1\formats\lib 中，该库由 libref Fmtlib 引用。

请注意，LIB= 是 LIBRARY= 选项的可接受缩写。

```
proc format lib=fmtlib;
```

## 定义唯一格式

### VALUE 语句

使用 VALUE 语句定义用于显示一个或多个值的格式。

### 语法，VALUE 语句：

```
VALUE format-name
   range1='label1'
   range2='label2'
   ...more-format-names...;
```

关于 format-name，以下内容为真：

- 如果格式适用于字符数据，格式名称必须以美元符号 ($) 开头。
- 格式名称必须是有效的 SAS 名称。
- 格式名称不能是现有 SAS 格式的名称。
- 格式名称不能以数字结尾。
- 在 VALUE 语句中指定时，格式名称不以句点结尾。
- 数值格式名称最长可为 32 个字符。
- 字符格式名称最长可为 31 个字符。

提示：如果您运行的 SAS 版本早于 SAS9.9，格式名称必须是长度最多为八个字符的 SAS 名称，且不能以数字结尾。

请注意，该语句以关键字 VALUE 开头，并在定义所有标签后以分号结尾。以下 VALUE 语句创建了 GENDER、AGEGROUP 和 SCOL 格式，用于指定稍后分别分配给变量 Sex、Age 和 Color 的描述性标签：

```
proc format;
   value gender
      1 = 'Male'
      2 = 'Female';
   value agegroup
      13 -< 20 = 'Teen'
      20 -< 65 = 'Adult'
      65 - HIGH = 'Senior';
   value $col
      'W' = 'Moon White'
      'B' = 'Sky Blue'
      'Y' = 'Sunburst Yellow'
      'G' = 'Rain Cloud Gray';
run;
```

VALUE 范围指定以下类型的值：

- 单个值，例如 24 或 's'
- 数值范围，例如 0-1500
- 用引号括起来的字符值范围，例如 'A'-'M'





- 由逗号分隔的唯一值列表，例如 90,180,270 或 'B', 'D', 'F'。这些值可以是字符值或数值，但不能是字符值和数值的组合（因为格式本身要么是字符型，要么是数值型）。

当指定的值为字符值时，必须用引号括起来，并且必须与变量值的大小写匹配。格式名称也必须以美元符号 ($) 开头。例如，下面的 VALUE 语句定义了 $COL 格式，用于将字符值显示为文本标签。

```
proc format lib=formlib;
   value $col
      'W' = 'Moon White'
      'B' = 'Sky Blue'
      'Y' = 'Sunburst Yellow'
      'G' = 'Rain Cloud Gray';
run;
```

当指定的值为数值时，不需要用引号括起来，且格式名称不应以美元符号 ($) 开头。

## 指定值范围

可以使用小于号 (<) 指定数值的非包含范围，以避免任何重叠。在此示例中，0 到小于 13 的值范围标记为 Child。下一个范围从 13 开始，因此标签 Teenager 将分配给 13 到 19 的值。

```
proc format lib=formlib;
   value agefmt
      0-<13='child'
      13-<20='teenager'
      20-<65='adult'
      65-100='senior citizen';
run;
```

还可以使用关键字 LOW 和 HIGH 来指定变量值范围的下限和上限。关键字 LOW 不包括缺失的数值。关键字 OTHER 可用于标记缺失值以及范围中未具体说明的任何值。

```
proc format lib=formlib;
   value agefmt
      low-<13='child'
      13-<20='teenager'
      20-<65='adult'
      65-high='senior citizen'
      other='unknown';
run;
```

如果应用于字符格式，关键字 LOW 包括缺失的字符值。

在为显示每个范围指定标签时，请记住执行以下操作：

- 将标签用引号括起来。
- 将标签限制在 32,767 个字符以内。
- 如果希望标签中出现撇号，请使用两个单引号：

```
000='employee''s jobtitle unknown';
```

要定义多个格式，可以在单个 PROC FORMAT 步骤中使用多个 VALUE 语句。在此示例中，每个 VALUE 语句定义一个不同的格式。

```
proc format;
   value gender
      1 = 'Male'
      2 = 'Female';
   value agegroup
      13 - < 20 = 'Teen'
      20 - < 65 = 'Adult'
      65 - HIGH = 'Senior';
   value $col
      'W' = 'Moon White'
      'B' = 'Sky Blue'
      'Y' = 'Sunburst Yellow'
      'G' = 'Rain Cloud Gray';
run;
```

SAS 日志会打印信息，通知您格式已创建。

## 日志 12.1 SAS 日志

```
146  proc format lib=fmtlib;
147      value gender   1 = 'Male'
148                      2 = 'Female';
NOTE: Format GENDER is already on the library FMTLIB.FORMATS.
NOTE: Format GENDER has been output.
149
150      value agegroup 13 - < 20 = 'Teen'
151                      20 - < 65 = 'Adult'
152                      65 - HIGH = 'Senior';
NOTE: Format AGEGROUP is already on the library FMTLIB.FORMATS.
NOTE: Format AGEGROUP has been output.
153      value $col     'W' = 'Moon White'
154                  'B' = 'Sky Blue'
155                  'Y' = 'Sunburst Yellow'
156                  'G' = 'Rain Cloud Gray';
NOTE: Format $COL has been output.
NOTE: Format $COL has been output.
```

## 将用户定义的格式与变量关联

## SAS 查找格式目录的方式

要在后续 SAS 会话中使用 GENDER、AGEGROUP 和 $COL 格式，必须再次分配库引用 Fmtlib。

```
libname fmtlib 'C:\Users\Student1\formats\lib';
```

SAS 按以下顺序在两个库中查找格式 GENDER、AGEGROUP 和 $COL：

- 由库引用 Work 引用的临时库
- 由库引用 Fmtlib 引用的永久库

SAS 使用找到的第一个指定格式实例。

提示 您可以使用 PROC CATALOG 删除格式。

## 将格式分配给变量

与 SAS 格式一样，您在 FORMAT 语句中将用户定义的格式与变量关联。

```
data work.carsurvey;
set cert.cars;
format Sex gender. Age agegroup. Color $col. Income Dollar8.;
run;
```

请记住，可以将 FORMAT 语句放在 DATA 步骤或 PROC 步骤中。通过将 FORMAT 语句放在 DATA 步骤中，可以将格式永久关联到变量。请注意，使用用户定义的格式时不需要指定宽度值。

当提交 PRINT 过程时，Work.CarSurvey 的输出现在会显示描述性标签，而不是 Age、Sex、Income 和 Color 的值。

```
proc print data=work.carsurvey;
run;
```

## 输出 12.1 带格式化值的 Work.CarSurvey 数据集

| 观察数 | 年龄 | 性别 | 收入 | 颜色 |
|---|---|---|---|---|
| 1 | 青少年 | 男性 | $14,000 | 日出黄 |
| 2 | 成年人 | 男性 | $65,000 | 雨云灰 |
| 3 | 成年人 | 女性 | $35,000 | 月光白 |
| 4 | 成年人 | 男性 | $44,000 | 日出黄 |
| 5 | 成年人 | 女性 | $83,000 | 月光白 |
| 6 | 老年人 | 男性 | $44,000 | 天空蓝 |
| 7 | 青少年 | 女性 | $15,000 | 雨云灰 |
| 8 | 老年人 | 女性 | $33,000 | 天空蓝 |

在将格式与变量关联时，请记住执行以下操作：

- 在 FORMAT 语句中使用与 VALUE 语句中指定的相同的格式名称。
- 在 FORMAT 语句中使用格式名称时，在名称末尾加上句点。

如果未格式化变量的所有值，则 VALUE 语句中未列出的值将按其在 SAS 数据集中出现的方式打印。在以下示例中，值 2 未在 GENDER 的 VALUE 语句中定义，如观察数 3、5、7 和 8 所示。

```
libname formlib 'C:\Users\Student1\formats\lib';
proc format lib=formlib;
value gender
    1 = 'Male';
value agegroup
    13 <= 20 = 'Teen'
    20 <= 65 = 'Adult'
    65 - HIGH = 'Senior';
value $col
'W' = 'Moon White'
'B' = 'Sky Blue'
'Y' = 'Sunburst Yellow'
'G' = 'Rain Cloud Gray';
run;
data work.carsurvey;
set cert.cars;
format sex gender. Age agegroup. Color $col. Income Dollar8.;
run;
proc print data=work.carsurvey;
run;
```

## 输出 12.2 带缺失格式化值的 Work.Carsurvey 数据集

| 观察数 | 年龄 | 性别 | 收入 | 颜色 |
|---|---|---|---|---|
| 1 | 青少年 | 男性 | $14,000 | 日出黄 |
| 2 | 成年人 | 男性 | $65,000 | 雨云灰 |
| 3 | 成年人 | 2 | $35,000 | 月光白 |
| 4 | 成年人 | 男性 | $44,000 | 日出黄 |
| 5 | 成年人 | 2 | $83,000 | 月光白 |
| 6 | 老年人 | 男性 | $44,000 | 天空蓝 |
| 7 | 青少年 | 2 | $15,000 | 雨云灰 |
| 8 | 老年人 | 2 | $33,000 | 天空蓝 |

## 显示用户定义的格式

当构建大量永久格式目录时，很容易忘记特定格式名称的准确拼写或其值范围。向 PROC FORMAT 语句添加关键字 FMTLIB 会显示目录中所有格式的列表，以及它们值的描述。

```
libname fmtlib 'c:\sas\formats\lib';
proc format library=fmtlib fmtlib;
run;
```

当提交此 PROC 步骤时，将作为输出显示永久目录中每个格式的描述。

## 输出 12.3 Fmtlib 目录的输出

| 格式名称 | 长度 | 值的数量 | 最小长度 | 最大长度 | 默认长度 | 模糊因子 |
|-------------|--------|------------------|------------|------------|----------------|------|
| AGEGROUP | 6 | 3 | 1 | 40 | 6 | STD |

| 开始值 | 结束值 | 标签 |
|-------|-----|-------|
| 13 | 20< | 青少年 |
| 20 | 65< | 成年人 |
| 65 | HIGH | 老年人 |




格式名称: GENDER
长度: 6
值的数量: 2
最小长度: 1
最大长度: 40
默认长度: 6
容差: STD

| 起始 | 结束 | 标签 (版本 V7|V8 2018年7月24日 10:45:25) |
|---|---|---|
| 1 | 1 | 男性 |
| 2 | 2 | 女性 |

格式名称: $COL
长度: 15
值的数量: 4
最小长度: 1
最大长度: 40
默认长度: 15
容差: 0

| 起始 | 结束 | 标签 (版本 V7|V8 2018年7月24日 10:45:25) |
|---|---|---|
| B | B | 天蓝色 |
| G | G | 雨云灰 |
| W | W | 月光白 |
| Y | Y | 日爆黄 |

除了名称、范围和标签之外，格式描述还包括以下详细信息：

- 最长标签的长度
- 此格式定义的值的数量
- 创建格式所使用的 SAS 版本
- 创建的日期和时间

## 章节测验

为每个问题选择最佳答案。使用附录中的答案键检查您的答案。

- 1. 假设您未指定 LIBRARY= 选项，且格式存储在 Work.Formats 中。它们存在多长时间？

  a. 仅当前过程
  b. 仅当前 DATA 步
  c. 仅当前 SAS 会话
  d. 永久

- 2. 以下哪些语句将您的格式存储在永久目录中？

  a. libname formatlib 'C:\Users\Student1\sas\formats\lib';
     proc format lib=formatlib
     ...;

  b. libname formatlib 'C:\Users\Student1\sas\formats\lib';
     format lib=formatlib
     ...;

  c. formatlib='C:\Users\Student1\sas\formats\lib';
     proc format formatlib
     ...;

  d. formatlib='C:\Users\Student1\sas\formats\lib';
     proc format
     ...;

- 3. 使用 VALUE 语句创建格式时，新格式的名称不能以数字结尾，不能以句点结尾，也不能是 SAS 格式的名称。以下哪项也正确？

  a. 名称不能是数据集变量的名称。
  b. 名称长度必须至少为两个字符。
  c. 名称长度必须至少为八个字符。
  d. 如果用于字符变量，名称必须以美元符号 ($) 开头。

- 4. 以下哪个 FORMAT 过程编写正确？

  a. proc format lib=formatlib
     value colorfmt
     1='Red'
     2='Green'
     3='Blue'
     ;
     run;

  b. proc format lib=formatlib;
     value colorfmt
     1='Red'
     2='Green'
     3='Blue';
     run;

  c. proc format lib=formatlib;
     value colorfmt;
     1='Red'
     2='Green'
     3='Blue'
     run;

  d. proc format lib=formatlib;
     value colorfmt
     1='Red'
     2='Green';
     3='Blue';
     run;

- 5. 关于 VALUE 语句中的范围可以指定的内容，以下哪项陈述是错误的？

  a. 它们可以指定单个值，例如 24 或 'S'。
  b. 数值范围，例如 0-1500。
  c. 字符值范围，例如 'A'-'M'。
  d. 由逗号分隔的数值和字符值列表，例如 90,'B', 180,'Z',270。

- 6. 标签中可以使用多少个字符？
  a. 96
  b. 200
  c. 256
  d. 32,767

- 7. 哪个关键字可用于标记缺失的数值以及范围中未指定的任何值？
  a. LOW
  b. MISS
  c. MISSING
  d. OTHER

- 8. 您可以将 FORMAT 语句放在 DATA 步或 PROC 步中。当将其放在 DATA 步中时会发生什么？
  a. 您暂时将格式与变量关联。
  b. 您永久将格式与变量关联。
  c. 您用格式标签替换原始数据。
  d. 您使格式可供其他数据集使用。

- 9. 假设格式 JOBFMT 是在 FORMAT 过程中创建的。哪个 FORMAT 语句将其应用于程序输出中的变量 JobTitle？
  a. format jobtitle jobfmt.;
  b. format jobtitle jobfmt. ;
  c. format jobtitle=jobfmt.;
  d. format jobtitle='jobfmt.';

- 10. 向 PROC FORMAT 语句添加以下哪个关键字，可显示目录中的所有格式？
  a. CATALOG
  b. LISTFMT
  c. FMT CAT
  d. FMTLIB

# 第 13 章
SAS 日期、时间和日期时间值

- SAS 日期和时间值 ......... 227
  - 定义 ......... 227
  - 示例：日期和时间值 ......... 228
- 使用输入格式读取日期和时间 ......... 229
  - 概述 ......... 229
  - MMDDYYw. 输入格式 ......... 229
  - 示例：使用格式和输入格式读取日期 ......... 230
  - DATEw. 输入格式 ......... 231
  - TIMEw. 输入格式 ......... 232
  - DATETIMEw. 输入格式 ......... 232
- 示例：在计算中使用日期和时间 ......... 233
- 使用格式显示日期和时间值 ......... 234
  - WEEKDATEw. 格式 ......... 234
  - WORDDATEw. 格式 ......... 235
- 章节测验 ......... 237

### SAS 日期和时间值

### 定义

SAS 日期值是表示 1960 年 1 月 1 日与指定日期之间天数的值。SAS 可以对 1582 年至 19900 年之间的日期进行计算。1960 年 1 月 1 日之前的日期为负数；之后的日期为正数。

| 1959 年 1 月 1 日 | 1960 年 1 月 1 日 | 1961 年 1 月 1 日 |
|---|---|---|
| -365 | 0 | 366 |

- SAS 日期值考虑所有闰年天数，包括 2000 年的闰年天数。

SAS 日期值基于公历，且对上述日期有效。

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_231_0.png)

- 各种 SAS 语言元素处理 SAS 日期值：函数、格式和输入格式。

### SAS 时间值

是表示自当天午夜以来秒数的值。SAS 时间值介于 0 和 86400 之间。

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_231_1.png)

### SAS 日期时间值

是表示 1960 年 1 月 1 日与指定日期中的小时/分钟/秒之间秒数的值。SAS 会对闰年进行调整，但忽略闰秒。SAS 不会对夏令时进行调整。

### 示例：日期和时间值

SAS 将日期值存储为数字，以便您可以轻松对值进行排序或执行算术计算。您可以像使用任何其他数值一样使用 SAS 日期值。

```
data work.test;
set cert.temp;
TotDay=enddate-startdate;
run;
proc print data=work.test;
run;
```

### 输出 13.1 Work.Test 的 PROC PRINT 输出（部分输出）

| 观测 | 地址 | 开始日期 | 结束日期 | 总天数 |
|---|---|---|---|---|
| 1 | 65 ELM DR | 21142 | 21196 | 54 |
| 2 | 11 SUN DR | 21108 | 21142 | 34 |
| 3 | 712 HARDWICK STREET | 21145 | 21183 | 38 |
| 4 | 5372 WHITEBUD ROAD | 21091 | 21102 | 11 |
| 5 | 11 TALYN COURT | 21125 | 21136 | 11 |
| 6 | 101 HYNERIAN DR | 21139 | 21188 | 49 |
| 7 | 11 RYGEL ROAD | 20668 | 21048 | 380 |
| 8 | 121 E. MOYA STREET | 21098 | 21102 | 4 |
| 9 | 1905 DOCK STREET | 21108 | 21112 | 4 |
| 10 | 1304 CRESCENT AVE | 20999 | 21122 | 123 |

### 使用输入格式读取日期和时间

### 概述

SAS 日期和时间输入格式读取日期和时间表达式，并将其转换为 SAS 日期和时间值。与其他 SAS 输入格式一样，日期和时间输入格式包含以下几个部分：

- 输入格式名称
- 字段宽度
- 句点分隔符

SAS 输入格式名称指示可以使用特定输入格式读取的日期表达式形式。本章介绍常用的日期和时间输入格式，例如：

- DATEw.
- DATETIMEw.
- MMDDYYw.
- TIMEw.

表示日期的方式有多种。例如，以下所有表达式都表示 2017 年 10 月 15 日。可以使用相应的 SAS 日期输入格式读取这些常见日期表达式中的每一个。

### 表 13.1 日期表达式和相应的 SAS 日期输入格式

| 日期表达式 | SAS 日期输入格式 |
|---|---|
| 10/15/17 | MMDDYYw. |
| 15Oct17 | DATEw. |
| 15-10-17 | DDMMYYw. |
| 17/10/15 | YYMMDDw. |

### MMDDYYw. 输入格式

输入格式 MMDDYYw. 以 mmddyy 或 mmddyyyy 形式读取日期值。

```
Syntax, values read with MMDDYYw. informat:
mmddyy or mmddyyyy
```

- mm 是介于 01 和 12 之间的整数，表示月份。
- dd 是介于 01 和 31 之间的整数，表示日期。
- yy 或 yyyy 是表示年份的整数。




在 MMDDYYw. 读入格式中，月、日和年字段可以用空格或 - 或 / 等分隔符分隔。如果存在分隔符，则它们必须出现在值的所有字段之间。请记住指定字段宽度，不仅要包含月、日和年值，还要包含任何分隔符。以下是可以使用 MMDDYYw. 读入格式读取的日期表达式示例：

### Table 13.2 Date Expressions and Corresponding SAS Date Informats

| Date Expression | SAS Date Informat |
|---|---|
| 101517 | MMDDYY6. |
| 10/15/17 | MMDDYY8. |
| 10 15 17 | MMDDYY8. |
| 10-15-2017 | MMDDYY10. |

DDMMYYw. 读入格式和 YYMMDDw. 读入格式类似，都可以在有或没有分隔符的情况下读取日、月和年数字。区别在于日、月和年的顺序。

## Example: Reading Dates with Formats and Informats

The following example illustrates reading a CSV file with dates in MMDDYY10. informat.

```
proc import datafile='C:\Users\Student1\cert\new_hires.csv'
    out=newhires
    dbms=csv
    replace;
    getnames=yes;
run;

proc print data=work.newhires;
run;

proc contents data=work.newhires;
run;
```

### Output 13.2 Partial Output of Work.NewHires

| Obs | Name | Hire_Date | Company | Country | Date_of_Birth |
|---|---|---|---|---|---|
| 1 | Gisela S. Santos | 08/12/2017 | Pede Nunc Sed Limited | Micronesia | 08/21/1971 |
| 2 | Maxwell L. Cooley | 09/04/2017 | A LLP | Somalia | 04/30/1975 |
| 3 | Thane P. Obrien | 10/28/2017 | Consectetuer Limited | Jamaica | 04/23/1988 |
| 4 | Minerva C. Conley | 01/05/2018 | Feugiat Tellus Lorem Institute | Fiji | 02/18/1975 |
| 5 | Kylie R. Finch | 10/31/2017 | Magna Incorporated | Myanmar | 05/18/1973 |
| ... | ... more observations ... | ... | ... | ... | ... |
| 95 | Winifred K. Morales | 04/24/2018 | Fames Incorporated | Italy | 11/25/1975 |
| 96 | Thaddeus J. England | 03/26/2018 | Semper Auctor Corporation | Zambia | 12/21/1996 |
| 97 | Skyler O. George | 05/16/2018 | At Institute | Jamaica | 06/02/1986 |
| 98 | Kieran H. Tyler | 09/21/2017 | Vulputate Eu Ltd | Tuvalu | 02/14/1971 |
| 99 | Cairo F. Baldwin | 05/24/2018 | Amet LLP | Palau | 08/02/1973 |
| 100 | Robin U. Macias | 10/09/2017 | Elit Nullia LLP | Burkina Faso | 05/14/1982 |

### Output 13.3 Partial Output of PROC CONTENTS Work.NewHires

| # | Variable | Type | Len | Format | Informat |
|---|---|---|---|---|---|
| 3 | Company | Char | 30 | $30. | $30. |
| 4 | Country | Char | 31 | $31. | $31. |
| 5 | Date_of_Birth | Num | 8 | MMDDYY10. | MMDDYY10. |
| 2 | Hire_Date | Num | 8 | MMDDYY10. | MMDDYY10. |
| 1 | Name | Char | 20 | $20. | $20. |

## The DATEw. Informat

The DATEw. informat reads date values in the form ddmmmyy or ddmmmyyyy.

```
Syntax, date value with DATEw. informat:
ddmmmyy or ddmmmyyyy
```

- dd is an integer from 01 to 31, representing the day.
- mmm is the first three letters of the month's name.
- yy or yyyy is an integer that represents the year.

Blanks or other special characters can appear between the day, month, and year, as long as you increase the width of the informat to include these delimiters. Here are some date expressions that you can read using the DATEw. informat:

### Table 13.3 Date Expressions and Corresponding SAS Date Informats

| Date Expression | SAS Date Informat |
|---|---|
| 30May17 | DATE7. |
| 30May2017 | DATE9. |
| 30-May-2017 | DATE11. |

## The TIMEw. Informat

The TIMEw. informat reads values in the form hh:mm:ss.ss.

Syntax, values read with TIMEw. informat:

```
hh:mm:ss.ss
```

- hh is an integer from 00 to 23, representing the hour.
- mm is an integer from 00 to 59, representing the minute.
- ss.ss is an optional field that represents seconds and hundredths of seconds.

If you do not enter a value for ss.ss, a value of zero is assumed. Here are some examples of time expressions that you can read using the TIMEw. informat:

### Table 13.4 Time Expressions and Corresponding SAS Time Informats

| Time Expression | SAS Time Informat |
|---|---|
| 17:00:01.34 | TIME11. |
| 17:00 | TIME5. |

Note: Five is the minimum acceptable field width for the TIMEw. informat. If you specify a w value less than 5, you will receive an error message in the SAS log.

## The DATETIMEw. Informat

The DATETIMEw. informat reads expressions that consist of two parts, a date value and a time value, in the form: ddmmmyy hh:mm:ss.ss.

Syntax, values read with DATETIMEw. informat:

```
ddmmmyy hh:mm:ss.ss
```

- ddmmmyy is the date value, the same form as for the DATEw. informat
- The time value must be in the form hh:mm:ss.ss.
- hh is an integer from 00 to 23, representing the hour.
- mm is an integer from 00 to 59, representing the minute.
- ss.ss is an optional field that represents seconds and hundredths of seconds.
- The date value and time value are separated by a blank or other delimiter.

If you do not enter a value for ss.ss, a value of zero is assumed.

Note: In the time value, you must use delimiters to separate the values for hour, minutes, and seconds.

### Table 13.5 Date and Time Expressions and Corresponding SAS Datetime Informats

| Date and Time Expression | SAS Datetime Informat |
|---|---|
| 30May2017:10:03:17.2 | DATETIME20. |
| 30May17 10:03:17.2 | DATETIME18. |
| 30May2017/10:03 | DATETIME15. |

## Example: Using Dates and Times in Calculations

Suppose you work in the billing department of a small community hospital. In this example, you create a new SAS data set from the input data file that is referenced by the fileref Aprbills. A portion of the data file below shows the following patient data:

- last name
- date checked in
- date checked out
- daily room rate
- equipment cost

### Output 13.4 Unformatted Cert.AprBills Data Set

| | LastName | DateIn | DateOut | RoomRate | EquipCost |
|---|---|---|---|---|---|
| 1 | Akron | 21277 | 21282 | 175 | 298.4 |
| 2 | Brown | 21284 | 21304 | 125 | 326.7 |
| 3 | Carnes | 21299 | 21302 | 125 | 174.2 |
| 4 | Denison | 21283 | 21285 | 175 | 87.41 |
| 5 | Fields | 21287 | 21295 | 175 | 378.9 |
| 6 | Jamison | 21288 | 21296 | 125 | 346.2 |

```
data work.aprhospitalbills;
set cert.aprhospitalbills;
Days=dateout-datein+1;      /* 1 */
RoomCharge=days*roomrate;   /* 2 */
Total=roomcharge+equipcost; /* 3 */
run;
proc print data=work.aprhospitalbills;
format DateIn DateOut mmddyy8.; /* 4 */
run;
```

- 1. Create a new variable named Days and calculate how many days each patient was hospitalized. Since DateIn and DateOut are numeric variables, you can simply subtract to find the difference. However, the dates should be inclusive because patients are charged for both the first and last dates. Therefore, you must add 1 to the difference.
- 2. Create a new variable named RoomCharge by multiplying the number of Days by the RoomRate value.
- 3. To calculate the total cost for each patient, create a variable named Total whose value is the sum of RoomCharge and EquipCost.
- 4. Use the FORMAT statement to associate the format MMDDYY8. to the DateIn and DateOut variable.

### Output 13.5 PROC PRINT Output for Work.AprHospitalBills

| Obs | LastName | DateIn | DateOut | RoomRate | EquipCost | Days | RoomCharge | Total |
|---|---|---|---|---|---|---|---|---|
| 1 | Akron | 04/03/18 | 04/08/18 | 175 | 298.40 | 5 | 875 | 1173.40 |
| 2 | Brown | 04/10/18 | 04/30/18 | 125 | 326.70 | 20 | 2500 | 2826.70 |
| 3 | Carnes | 04/25/18 | 04/28/18 | 125 | 174.20 | 3 | 375 | 549.20 |
| 4 | Denison | 04/09/18 | 04/11/18 | 175 | 87.41 | 2 | 350 | 437.41 |
| 5 | Fields | 04/13/18 | 04/21/18 | 175 | 378.90 | 8 | 1400 | 1778.90 |
| 6 | Jamison | 04/14/18 | 04/22/18 | 125 | 346.20 | 8 | 1000 | 1346.20 |

## Displaying Date and Time Values with Formats

SAS stores date and time values as numeric values. You apply SAS formats to the data so that meaningful date and time values are displayed in reports.

## The WEEKDATEw. Format

Use the WEEKDATEw. format to write date values in a format that displays the day of the week, month, day, and year.





### 语法，WEEKDATEw. 格式:

**WEEKDATEw.**

WEEKDATEw. 格式将日期值写为 _星期, 月份 dd, yy_（或 _yyyy_）形式：

- _dd_ 是介于 01 和 31 之间的整数，表示日期。
- _yy_ 或 _yyyy_ 是表示年份的整数。

注意：如果值太小，无法写出完整的星期和月份，SAS 会根据需要进行缩写。

```
proc print data=work.aprhospitalbills;
   format datein dateout weekdate17.;
run;
```

## 输出 13.6 Work.AprHospitalBills 的 PROC PRINT 输出

| 观察数 | 姓氏 | 入院日期 | 出院日期 | 房费率 | 设备费 | 天数 | 房费 | 总计 |
|---|---|---|---|---|---|---|---|---|
| 1 | Akron | 周二, 4月 3, 2018 | 周日, 4月 8, 2018 | 175 | 298.40 | 5 | 875 | 1173.40 |
| 2 | Brown | 周二, 4月 10, 2018 | 周一, 4月 30, 2018 | 125 | 326.70 | 20 | 2500 | 2826.70 |
| 3 | Carnes | 周三, 4月 25, 2018 | 周六, 4月 28, 2018 | 125 | 174.20 | 3 | 375 | 549.20 |
| 4 | Denison | 周一, 4月 9, 2018 | 周三, 4月 11, 2018 | 175 | 87.41 | 2 | 350 | 437.41 |
| 5 | Fields | 周五, 4月 13, 2018 | 周六, 4月 21, 2018 | 175 | 378.90 | 8 | 1400 | 1778.90 |
| 6 | Jamison | 周六, 4月 14, 2018 | 周日, 4月 22, 2018 | 125 | 346.20 | 8 | 1000 | 1346.20 |

可以通过更改格式中的 w 值来更改结果。

| FORMAT 语句 | 结果 |
|---|---|
| format datein weekdate3.; | 周二 |
| format datein weekdate10.; | 星期二 |
| format datein weekdate17.; | 周二, 4月 3, 2018 |
| format datein weekdate31.; | 星期二, 4月 3, 2018 |

## WORDDATEw. 格式

WORDDATEw. 格式与 WEEKDATEw. 格式类似，但不显示星期或两位数年份值。

### 语法，WORDDATEw. 格式:

WORDDATEw.

WORDDATEw. 格式将日期值写为 月份 dd, yyyy 形式。

- _dd_ 是介于 01 和 31 之间的整数，表示日期。
- _yyyy_ 是表示年份的整数。

注意：如果 w 值太小，无法写出完整的月份，SAS 会根据需要进行缩写。

```
proc print data=work.aprhospitalbills;
   format datein dateout worddate12.;
run;
```

## 输出 13.7 Work.AprHospitalBills 的 PROC PRINT 输出

| 观察数 | 姓氏 | 入院日期 | 出院日期 | 房费率 | 设备费 | 天数 | 房费 | 总计 |
|---|---|---|---|---|---|---|---|---|
| 1 | Akron | 4月 3, 2018 | 4月 8, 2018 | 175 | 298.40 | 5 | 875 | 1173.40 |
| 2 | Brown | 4月 10, 2018 | 4月 30, 2018 | 125 | 326.70 | 20 | 2500 | 2826.70 |
| 3 | Carnes | 4月 25, 2018 | 4月 28, 2018 | 125 | 174.20 | 3 | 375 | 549.20 |
| 4 | Denison | 4月 9, 2018 | 4月 11, 2018 | 175 | 87.41 | 2 | 350 | 437.41 |
| 5 | Fields | 4月 13, 2018 | 4月 21, 2018 | 175 | 378.90 | 8 | 1400 | 1778.90 |
| 6 | Jamison | 4月 14, 2018 | 4月 22, 2018 | 125 | 346.20 | 8 | 1000 | 1346.20 |

可以通过更改格式中的 w 值来更改结果。

## Table 13.6 FORMAT 语句及对应结果

| FORMAT 语句 | 结果 |
|---|---|
| format datein worddate3.; | 4月 |
| format datein worddate9.; | 四月 |
| format datein worddate14.; | 4月 3, 2018 |

可以通过在 DATA 步骤中包含 FORMAT 语句，永久地将格式分配给变量值。

```
data work.aprhospitalbills;
   set cert.aprbills;
   Days=dateout-datein+1;
   RoomCharge=days*roomrate;
   Total=roomcharge+equipcost;
   format datein dateout worddate12.;
run;
proc print data=work.aprhospitalbills;
run;
```

## 章节测验

为每个问题选择最佳答案。使用附录中的答案键检查您的答案。

- 1. SAS 日期值是自哪个日期以来的天数？

  a. 1900 年 1 月 1 日
  b. 1950 年 1 月 1 日
  c. 1960 年 1 月 1 日
  d. 1970 年 1 月 1 日

- 2. 将日期和时间存储为 SAS 数值日期和时间值有什么优势？

  a. 它们可以轻松编辑。
  b. 它们可以轻松读取和理解。
  c. 它们可以像其他字符值一样用于文本字符串。
  d. 它们可以像其他数值一样用于计算。

- 3. SAS 不会自动进行夏令时调整，但会对以下哪一项进行调整？

  a. 闰秒
  b. 闰年
  c. 儒略日期
  d. 时区

- 4. 输入数据文件中的日期表达式形式为 10222001。应使用哪个 SAS 格式来读取这些日期？

  a. DATE6.
  b. DATE8.
  c. MMDDYY6.
  d. MMDDYY8.

- 5. TIMEw. 格式的最小宽度是多少？

  a. 4
  b. 5
  c. 6
  d. 7

- 6. 以下是日期和时间表达式及相应的 SAS 日期时间格式。哪个日期和时间表达式无法由其旁边显示的格式读取？

  a. 30May2018:10:03:17.2 DATETIME20.
  b. 30May18 10:03:17.2 DATETIME18.
  c. 30May2018/10/03 DATETIME15.
  d. 30May2018/1003 DATETIME14.

- 7. 假设您的程序从输入文件创建两个变量。两个变量均存储为 SAS 日期值：FirstDay 记录账单周期的开始，LastDay 记录该周期的结束。计算周期总天数的代码是什么？

  a. TotDays=lastday-firstday;

  b. TotDays=lastday-firstday+1;

  c. TotDays=lastday/firstday;

  d. 不能在计算中使用日期值。

# 第 14 章

## 使用函数处理数据

- SAS 函数基础 ........................ 240
  - 定义 ................................................ 240
  - SAS 函数的用途 ................................ 240
  - SAS 函数类别 ............................. 240
- SAS 函数语法 ................................... 241
  - 参数和变量列表 ......................... 241
  - 示例：多个参数 .......................... 242
  - 目标变量 ....................................... 242
- 使用函数转换数据 ....................... 242
  - 关于转换数据的说明 ......................... 242
  - 省略 INPUT 或 PUT 的潜在问题 ........ 242
  - 自动字符到数值转换 .......... 243
  - 自动转换发生时 ................... 243
  - WHERE 表达式的限制 .................. 244
  - 显式字符到数值转换 ........... 245
  - 自动数值到字符转换 .......... 247
  - 显式数值到字符转换 ........... 247
- 使用函数处理 SAS 日期值 ........ 249
  - SAS 日期函数 ..................................... 249
  - YEAR、QTR、MONTH 和 DAY 函数 ................ 250
  - WEEKDAY 函数 ....................................... 252
  - MDY 函数 ........................................... 254
  - DATE 和 TODAY 函数 ............................. 257
  - INTCK 函数 ......................................... 258
  - INTNX 函数 ......................................... 260
  - DATDIF 和 YRDIF 函数 ........................... 261
- 使用函数修改字符值 .......... 263
  - SCAN 函数 .......................................... 263
  - SUBSTR 函数 ........................................ 266
  - SCAN 与 SUBSTR 函数 ......................... 271
  - LEFT 和 RIGHT 函数 ............................. 272
  - 连接运算符 ............................... 273
  - TRIM 函数 .......................................... 273
  - CATX 函数 .......................................... 274
  - INDEX 函数 ......................................... 275
  - 无论大小写查找字符串 .................. 277
  - FIND 函数 .......................................... 277
  - UPCASE 函数 ........................................ 279
  - LOWCASE 函数 . . . . . . . . . . . . . . . . . . . . . . . . 280
  - PROPCASE 函数 . . . . . . . . . . . . . . . . . . . . . . . 280
  - TRANWRD 函数 . . . . . . . . . . . . . . . . . . . . . . . 281
  - COMPBL 函数 . . . . . . . . . . . . . . . . . . . . . . . 283
  - COMPRESS 函数 . . . . . . . . . . . . . . . . . . . . . . 283
  - 使用函数修改数值 . . . . . . . . . . . . . . . . . . . . . 287
  - CEIL 和 FLOOR 函数 . . . . . . . . . . . . . . . . . . 287
  - INT 函数 . . . . . . . . . . . . . . . . . . . . . . . . . 288
  - ROUND 函数 . . . . . . . . . . . . . . . . . . . . . . . . 289
  - 嵌套 SAS 函数 . . . . . . . . . . . . . . . . . . . . 290
  - 章节测验 . . . . . . . . . . . . . . . . . . . . . . . . . 291

### SAS 函数基础

#### 定义

SAS 函数是预先编写的例程，用于对参数执行计算或系统操作并返回一个值。函数可以返回数值或字符结果。返回的值可以用于赋值语句或表达式中的其他位置。

#### SAS 函数的用途

您可以在 DATA 步骤编程语句、WHERE 表达式、宏语言语句、REPORT 过程和结构化查询语言 (SQL) 中使用 SAS 函数。它们使您能够执行以下操作：

- 计算样本统计量
- 创建 SAS 日期值
- 将美国邮政编码转换为州邮政编码
- 四舍五入值
- 生成随机数
- 提取字符值的一部分
- 将数据从一种数据类型转换为另一种数据类型

#### SAS 函数类别

SAS 函数提供编程快捷方式。下表列出了所有 SAS 函数类别。本书涵盖了转换数据、处理 SAS 日期值和修改字符变量值的选定函数。





| 按类别划分的函数 |
| :--- |
| 算术 | 描述性统计* | 数值* | 州和邮政编码* |
| 数组 | 距离 | 概率 | 三角函数 |
| 位逻辑运算 | 外部文件 | 分位数 | 截断* |
| CAS | 外部例程 | 随机数 | 变量控制 |
| 字符* | 财务 | SAS 文件输入/输出 | 变量信息 |
| 字符串匹配 | 双曲函数 | 搜索 | Web 服务 |
| 组合 | 宏 | 排序 | Web 工具 |
| 日期和时间 | 数学* | 特殊* | |

* 表示本章涵盖的函数。

## SAS 函数语法

## 参数和变量列表

要使用 SAS 函数，请指定函数名，后跟用括号括起来的函数参数。

```
Syntax, SAS function:
function-name(argument-1 <,argument-n>);
```

以下各项均为参数：

- 变量：mean(x,y,z)
- 常量：mean(456,502,612,498)
- 表达式：mean(37*2,192.5),mean(22,34,56)

注意：即使函数不需要参数，函数名后面仍必须跟上括号（例如，function-name()）。

当函数包含多个参数时，参数通常用逗号分隔。

```
function-name (argument-1 , argument-2 , argument-n) ;
```

### 示例：多个参数

下面是一个包含多个参数的函数示例。请注意，参数之间用逗号分隔。

```
mean(x1,x2,x3)
```

此函数的参数也可以写成变量列表。

```
mean(of x1-x3)
```

## 目标变量

目标变量是函数结果被赋值的变量。例如，在下面的语句中，变量 AvgScore 是目标变量。

```
AvgScore=mean(exam1,exam2,exam3);
```

除非目标变量的长度之前已定义，否则会分配默认长度。默认长度取决于函数；字符函数的默认长度可长达 200。

提示：默认长度可能导致字符变量在数据集中占用比必要更多的空间。因此，在使用 SAS 函数时，请考虑任何字符目标变量的适当长度。如果需要，请在创建该变量值的语句之前添加 LENGTH 语句来为字符目标变量指定长度。

## 使用函数转换数据

### 关于转换数据的说明

下面的代码会自动将变量 PayRate 从字符型转换为数值型。

```
data work.newtemp;
   set cert.temp;
   Salary=payrate*hours;
run;
```

在执行计算之前，也可以使用 INPUT 函数。INPUT 函数将字符数据值转换为数值。

可以使用 PUT 函数将数值数据值转换为字符值。

### 省略 INPUT 或 PUT 的潜在问题

如果在转换数据时跳过 INPUT 或 PUT 函数，SAS 会检测到不匹配的变量，并尝试自动进行字符到数值或数值到字符的转换。但是，此操作并不总是成功。假设 PayRate 的每个值都以美元符号 ($) 开头。当 SAS 尝试自动将 PayRate 的值转换为数值时，美元符号会阻止该过程。这些值无法转换为数值。自动数值到字符转换也可能出现类似问题。

因此，在程序中包含 INPUT 和 PUT 函数是推荐的最佳实践，以避免数据类型不匹配和自动转换。

### 自动字符到数值转换

默认情况下，如果在数值上下文（例如算术运算）中引用字符变量，SAS 会尝试将变量值转换为数值。例如，在下面的 DATA 步骤中，字符变量 PayRate 出现在数值上下文中。它与数值变量 Hours 相乘，以创建名为 Salary 的新变量。

```
data work.newtemp;
   set cert.temp;
   Salary=payrate*hours;
run;
```

执行此步骤时，SAS 会自动尝试将 PayRate 的字符值转换为数值，以便进行计算。此转换通过为 PayRate 的每个字符值创建一个临时数值来完成。此临时值用于计算。PayRate 的字符值不会被数值替换。

每当自动转换数据时，一条消息会写入 SAS 日志，说明转换已发生。

### 日志 14.1 SAS 日志

```
9246  data work.newtemp;
9247  set cert.temp;
9248  salary=payrate*hours;
9249  run;

NOTE: Character values have been converted to numeric values at the places given
by: (Line):(Column) .
9248:8
NOTE: There were 10 observations read from the data set CERT.TEMP.
NOTE: The data set WORK.TEMP has 10 observations and 16 variables.
NOTE: DATA statement used (Total process time:
       real time           0.00 seconds
       cpu time            0.00 seconds
```

### 自动转换发生的情况

自动字符到数值转换在以下情况下发生：

- 将字符值赋给先前定义的数值变量，例如数值变量 Rate。
  Rate=payrate;

- 在算术运算中使用字符值。
  Salary=payrate*hours;

- 使用比较运算符将字符值与数值进行比较。
  if payrate>=rate;

- 在需要数值参数的函数中指定字符值。
  NewRate=sum(payrate,raise);

关于自动转换，以下陈述为真。

- 它使用 w. 格式，其中 w 是正在转换的字符值的宽度。
- 它从不符合标准数值表示法（带有可选小数点、前导符号或科学计数法的数字）的任何字符值生成数值缺失值。

### 表 14.2 字符变量的自动转换

| 字符值 | 自动转换 | 数值 |
|---|---|---|
| 12.47 | → | 12.47 |
| -8.96 | → | -8.96 |
| 1.243E1 | → | 12.43 |
| 1,742.64 | → | . |

### WHERE 表达式的限制

WHERE 语句在比较中不执行自动转换。下面的简单程序演示了当 WHERE 表达式遇到错误数据类型时会发生什么。变量 Number 包含数值，变量 Character 包含字符值，但两个 WHERE 语句都指定了错误的数据类型。

```
data work.convtest;
   Number=4;
   Character='4';
   run;
   proc print data=work.convtest;
   where character=4;
   run;
   proc print data=work.convtest;
   where number='4';
   run;
```

字符变量和数值变量及值的这种不匹配阻止了程序处理 WHERE 语句。不会执行自动转换。相反，程序停止，错误消息写入 SAS 日志。

### 日志 14.2 SAS 日志

```
9254 data work.convtest;
9255 Number=4;
9256 Character='4';
9257 run;

NOTE: The data set WORK.CONVTEST has 1 observations and 2 variables.
NOTE: DATA statement used (Total process time):
      real time           0.01 seconds
      cpu time            0.01 seconds

9258 proc print data=work.convtest;
9259 where character=4;
ERROR: WHERE clause operator requires compatible variables.
9260 run;

NOTE: The SAS System stopped processing this step because of errors.
NOTE: PROCEDURE PRINT used (Total process time):
      real time           0.00 seconds
      cpu time            0.00 seconds

9261 proc print data=work.convtest;
9262 where number='4';
ERROR: WHERE clause operator requires compatible variables.
9263 run;

NOTE: The SAS System stopped processing this step because of errors.
```

## 显式字符到数值转换

### 使用 INPUT 函数

使用 INPUT 函数将字符数据值转换为数值。可以使用 INPUT 函数显式将 PayRate 的字符值转换为数值。

```
Syntax, INPUT function:
INPUT(source, informat)
```

- source 表示要转换为数值的字符变量、常量或表达式。
- 还必须指定数值格式，如本示例所示：

```
input (payrate,2.)
```

选择格式时，请务必选择能够读取值的形式的数值格式。

### 表 14.3 字符值及其关联的格式

| 字符值 | 格式 |
|---|---|
| 2115233 | 7. |
| 2,115,233 | COMMA9. |





## 示例：INPUT 函数

该函数使用数值格式 COMMA9. 读取字符变量 SaleTest 的值。然后将生成的数值存储在变量 Test 中。以下是 INPUT 函数的示例：

```
Test=input(saletest,comma9.);
```

您可以使用 INPUT 函数将 PayRate 的字符值转换为数值。

因为 PayRate 的长度为 2，因此使用数值格式 2. 读取该变量的值。

```
input(payrate,2.)
```

在以下程序中，该函数被添加到 DATA 步骤的赋值语句中。

```
data work.newtemp;
   set cert.temp;
   Salary=input(payrate,2.)*hours;
run;
```

执行 DATA 步骤后，将创建包含变量 Salary 的新数据集。请注意，使用 INPUT 函数时，SAS 日志中不会显示转换消息。

## 日志 14.3 SAS 日志

```
9272 data work.newtemp;
9273 set cert.temp;
9274 Salary=input(payrate,2.)*hours;
9275 run;

NOTE: There were 10 observations read from the data set CERT.TEMP.
```

## 输出 14.1 Work.NewTemp 的 PROC PRINT 输出（部分输出）

| 观测数 | 地址 | ... | 开始日期 | 结束日期 | 薪资率 | 天数 | 小时数 | ... | 部门 | 站点 | 薪资 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 65 ELM DR | ... | 19NOV2017 | 12JAN2018 | 10 | 11 | 88 | ... | DP | 26 | 880 |
| 2 | 11 SUN DR | ... | 16OCT2017 | 19NOV2017 | 8 | 25 | 200 | ... | PURH | 57 | 1600 |
| 3 | 712 HARDWICK STREET | ... | 22NOV2017 | 30DEC2017 | 40 | 26 | 208 | ... | PERS | 34 | 8320 |
| 4 | 5372 WHITEBUD ROAD | ... | 29SEP2017 | 10OCT2017 | 15 | 10 | 80 | ... | BK | 57 | 1200 |
| 5 | 11 TALYN COURT | ... | 02NOV2017 | 13NOV2017 | 12 | 9 | 72 | ... | DP | 95 | 864 |
| 6 | 101 HYNERIAN DR | ... | 16NOV2017 | 04JAN2018 | 15 | 7 | 64 | ... | BK | 44 | 960 |
| 7 | 17 RYGEL ROAD | ... | 02AUG2016 | 17AUG2017 | 12 | 12 | 96 | ... | DP | 59 | 1152 |
| 8 | 121 E. MOYA STREET | ... | 06OCT2017 | 10OCT2017 | 10 | 5 | 40 | ... | PUB | 38 | 400 |
| 9 | 1905 DOCK STREET | ... | 16OCT2017 | 20OCT2017 | 10 | 5 | 30 | ... | DP | 44 | 300 |
| 10 | 1304 CRESCENT AVE | ... | 23JUN2017 | 30OCT2017 | 15 | 5 | 25 | ... | DP | 90 | 375 |

INPUT 函数的语法与 PUT 函数的语法非常相似（PUT 函数执行数值到字符的转换）。

```
INPUT(source, informat)
PUT(source, format)
```

## 自动数值到字符转换

数值数据到字符数据的自动转换与字符到数值转换非常相似。每当数值数据值在字符上下文中使用时，就会将其转换为字符值。

例如，如果执行以下操作，变量 Site 的数值将转换为字符值：

- 将数值赋给先前定义的字符变量，例如字符变量 SiteCode：SiteCode=site；
- 将数值与需要字符值的运算符一起使用，例如连接运算符：SiteCode=site||dept；
- 在需要字符参数的函数中指定数值，例如 SUBSTR 函数：Region=substr(site,1,4)；

具体来说，SAS 使用 BEST12. 格式写入数值，生成的字符值右对齐。此转换在值被赋值或与任何运算符或函数一起使用之前发生。但是，自动数值到字符转换可能导致意外结果。例如，假设原始数值的位数少于 12 位。生成的字符值带有前导空格，在执行操作或函数时可能会引起问题。

自动数值到字符转换还会在 SAS 日志中写入一条消息，指示转换已发生。

## 显式数值到字符转换

使用 PUT 函数显式将数值数据值转换为字符数据值。

假设您想创建一个名为 Assignment 的新字符变量，该变量连接数值变量 Site 和字符变量 Dept 的值。新变量的值必须包含 Site 的值，后跟斜杠（/），然后是 Dept 的值（例如，26/DP）。

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_250_0.png)

| 部门 | 站点 | 薪资 | 赋值 |
|---|---|---|---|
| DP | 26 | 880 | 26/DP |
| PURH | 57 | 1600 | 57/PURH |
| PERS | 34 | 8320 | 34/PERS |
| BK | 57 | 1200 | 57/BK |
| DP | 95 | 864 | 95/DP |
| BK | 44 | 960 | 44/BK |
| DP | 59 | 1152 | 59/DP |
| PUB | 38 | 400 | 38/PUB |
| DP | 44 | 300 | 44/DP |
| DP | 90 | 375 | 90/DP |

以下是包含连接运算符（||）的赋值语句，用于指示 Site 应与 Dept 连接，并使用斜杠作为分隔符。

```
data work.newtemp;
set cert.temp;
Assignment=site||'/'||dept;
run;
```

注意：斜杠用引号括起来。所有字符常量都必须用引号括起来。

提交此 DATA 步骤会导致 SAS 自动将 Site 的数值转换为字符值，因为 Site 在字符上下文中使用。变量 Site 与连接运算符一起出现，该运算符需要字符值。要显式将 Site 的数值转换为字符值，必须在赋值语句中添加 PUT 函数。

### PUT 函数语法：

```
PUT(source, format)
```

- source 指示要转换为字符值的数值变量、常量或表达式
- 还必须指定与 source 数据类型匹配的格式，如本示例所示：
- put(site,2.)

关于 PUT 函数有以下几点说明。

- PUT 函数始终返回字符串。
- PUT 函数返回使用格式写入的 source。
- 格式必须与 source 在类型上一致。
- 数值格式将结果右对齐；字符格式将结果左对齐。
- 使用 PUT 函数创建先前未定义的变量时，它会创建一个长度等于格式宽度的字符变量。

当使用数值变量作为 source 时，必须指定数值格式。

要显式将 Site 的数值转换为字符值，请在赋值语句中使用 PUT 函数，其中 Site 是 source 变量。因为 Site 的长度为 2，因此选择 2 作为数值格式。DATA 步骤将赋值语句中的新变量添加到数据集中。

```
data work.newtemp;
set cert.temp;
Assignment=put(site,2.)||'/'||dept;
run;
proc print data=work.newtemp;
run;
```

## 输出 14.2 Work.NewTemp 的 PROC PRINT 输出（部分输出）

| 观测数 | 地址 |
|---|---|
| 1 | 65 ELM DR |
| 2 | 11 SUN DR |
| 3 | 712 HARDWICK STREET |
| 4 | 5372 WHITEBUD ROAD |
| 5 | 11 TALYN COURT |
| 6 | 101 HYNERIAN DR |
| 7 | 17 RYGEL ROAD |
| 8 | 121 E. MOYA STREET |
| 9 | 1905 DOCK STREET |
| 10 | 1304 CRESCENT AVE |

| 开始日期 | 结束日期 | 薪资率 | 天数 | 小时数 |
|---|---|---|---|---|
| 19NOV2017 | 12JAN2018 | 10 | 11 | 88 |
| 16OCT2017 | 19NOV2017 | 8 | 25 | 200 |
| 22NOV2017 | 30DEC2017 | 40 | 26 | 208 |
| 29SEP2017 | 10OCT2017 | 15 | 10 | 80 |
| 02NOV2017 | 13NOV2017 | 12 | 9 | 72 |
| 16NOV2017 | 04JAN2018 | 15 | 7 | 64 |
| 02AUG2016 | 17AUG2017 | 12 | 12 | 96 |
| 06OCT2017 | 10OCT2017 | 10 | 5 | 40 |
| 16OCT2017 | 20OCT2017 | 10 | 5 | 30 |
| 23JUN2017 | 30OCT2017 | 15 | 5 | 25 |

| 部门 | 站点 | 薪资 | 赋值 |
|---|---|---|---|
| DP | 26 | 880 | 26/DP |
| PURH | 57 | 1600 | 57/PURH |
| PERS | 34 | 8320 | 34/PERS |
| BK | 57 | 1200 | 57/BK |
| DP | 95 | 864 | 95/DP |
| BK | 44 | 960 | 44/BK |
| DP | 59 | 1152 | 59/DP |
| PUB | 38 | 400 | 38/PUB |
| DP | 44 | 300 | 44/DP |
| DP | 90 | 375 | 90/DP |

请注意，使用 PUT 函数时，SAS 日志中不会显示转换消息。

## 日志 14.4 SAS 日志

```
9355 data work.newtemp;
9356 set cert.temp;
9357 Assignment=put(site,2.)||'/'||dept;
9358 run;
NOTE: There were 10 observations read from the data set CERT.TEMP.
NOTE: The data set WORK.NEWTEMP has 10 observations and 17 variables.
```

## 使用函数操作 SAS 日期值

### SAS 日期函数

SAS 将日期、时间和日期时间值存储为数值。您可以使用多个函数来创建这些值。有关日期时间值的更多信息，请参见第 13 章“SAS 日期、时间和日期时间值”，第 227 页。

### 表 14.4 SAS 日期函数的典型用法

| 函数 | 示例代码 | 结果 |
|---|---|---|
| MDY | date=mdy(mon,day,yr); | SAS 日期 |
| TODAYDATE | now=today(); now=date(); | 作为 SAS 日期的当前日期 |
| TIME | curtime=time(); | 作为 SAS 时间的当前时间 |

使用其他函数从 SAS 日期值中提取月份、季度、天数和年份。





| 函数 | 示例代码 | 结果 |
| :--- | :--- | :--- |
| DAY | day=day(date); | 月份中的天数 (1-31) |
| QTR | quarter=qtr(date); | 季度 (1-4) |
| WEEKDAY | wkday=weekday(date); | 星期中的天数 (1-7) |
| MONTH | month=month(date); | 月份 (1-12) |
| YEAR | yr=year(date); | 年份 (4 位数字) |
| INTCK | x=intck('day',d1,d2);<br>x=intck('week',d1,d2);<br>x=intck('month',d1,d2);<br>x=intck('qtr',d1,d2);<br>x=intck('year',d1,d2); | D1 到 D2 的天数<br>D1 到 D2 的周数<br>D1 到 D2 的月数<br>D1 到 D2 的季度数<br>D1 到 D2 的年数 |
| INTNX | x=intnx('interval',<br>start-from,increment); | 日期、时间或日期时间值 |
| DATDIF | x=datdif(date1,date2,'ACT/ACT'); | date1 和 date2 之间的天数 |
| YRDIF | x=yrdif(date1,date2,'ACT/ACT'); | date1 和 date2 之间的年数 |

## YEAR、QTR、MONTH 和 DAY 函数

### YEAR、QTR、MONTH 和 DAY 函数概述

每个 SAS 日期值都可以查询其年份、季度、月份和日期的值。您可以使用 YEAR、QTR、MONTH 和 DAY 函数提取这些值。它们的工作方式相同。

```
Syntax, YEAR, QTR, MONTH, and DAY functions:
YEAR(date)
QTR(date)
MONTH(date)
DAY(date)
```

date 是 SAS 值，可以指定为变量或 SAS 日期常量。

YEAR 函数返回一个四位数字值，表示年份（例如，2018）。QTR 函数从 SAS 日期值返回 1、2、3 或 4，以指示日期值所属的年份季度。MONTH 函数返回 1 到 12 之间的数字值，表示年份中的月份。值 1 表示一月，2 表示二月，依此类推。DAY 函数返回 1 到 31 之间的数字值，表示月份中的天数。

### 表 14.6 选定的日期函数及其用途

| 函数 | 描述 | 形式 | 示例值 |
| :--- | :--- | :--- | :--- |
| YEAR | 从 SAS 日期值中提取年份值。 | YEAR(date) | 2018 |
| QTR | 从 SAS 日期值中提取季度值 | QTR(date) | 1 |
| MONTH | 从 SAS 日期值中提取月份值。 | MONTH(date) | 12 |
| DAY | 从 SAS 日期值中提取日期值 | DAY(date) | 5 |

### 示例：查找年份和月份

假设您要创建数据集 Cert.Temp 的一个子集，其中包含所有在 2017 年 11 月受雇的临时员工的信息。数据集 Cert.Temp 包含员工雇佣的开始和结束日期，但数据集中没有月份或年份变量。要确定员工受雇的年份，可以将 YEAR 函数应用于包含员工开始日期的变量 Startdate。以下是编写 YEAR 函数的一种方法：

```
year(startdate)
```

同样，要确定员工受雇的月份，可以将 MONTH 函数应用于 StartDate。

```
month(startdate)
```

要创建新数据集，请在 DATA 步骤的子集 IF 语句中包含这些函数。子集 IF 语句指定新数据集仅包含 YEAR 函数提取值为 2017 且 MONTH 函数提取值为 11 的观测值。值 11 代表 11 月。

```
data work.nov17;
set cert.temp;
if year(startdate)=2017 and month(startdate)=11;
run;
```

当您向程序中添加 PROC PRINT 步骤时，可以查看新数据集。

```
proc print data=work.nov17;
format startdate enddate birthdate date9.;
run;
```

新数据集仅包含在 2017 年 11 月受雇的员工的信息。

### 输出 14.3 Work.Nov17 的 PROC PRINT 输出（部分输出）

| Obs | 地址 | 开始日期 | 结束日期 |
|---|---|---|---|
| 1 | 65 ELM DR | 19NOV2017 | 12JAN2018 |
| 2 | 712 HARDWICK STREET | 22NOV2017 | 30DEC2017 |
| 3 | 11 TALYN COURT | 02NOV2017 | 13NOV2017 |
| 4 | 101 HYNERIAN DR | 16NOV2017 | 04JAN2018 |

### 示例：查找年份

假设您要创建数据集 Cert.Temp 的一个子集，其中包含所有在特定年份（例如 2016 年）受雇的临时员工的信息。Cert.Temp 包含员工开始为公司工作的日期及其结束日期，但没有年份变量。

要确定员工受雇的年份，可以将 YEAR 函数应用于包含员工开始日期的变量 StartDate。编写 YEAR 函数如下：

```
year(startdate);
```

要创建新数据集，请在 DATA 步骤的子集 IF 语句中包含此函数。此子集 IF 语句指定仅将 YEAR 函数提取值为 2016 的观测值放入新数据集。

```
data work.temp16;
   set cert.temp;
   if year(startdate)=2016;
   run;
```

当您向程序中添加 PROC PRINT 步骤时，可以查看新数据集。

```
data work.temp16;
   set cert.temp;
   if year(startdate)=2016;
   run;
proc print data=work.temp16;
   format startdate enddate birthdate date9.;
   run;
```

新数据集仅包含在 2016 年受雇的员工的信息。

### 输出 14.4 Work.Temp16 的 PROC PRINT 输出（部分输出）

| Obs | 地址 | 城市 | 州 | 邮编 | 电话 | 开始日期 | 结束日期 |
|---|---|---|---|---|---|---|---|
| 1 | 11 RYGEL ROAD | CHAPEL HILL | NC | 27514 | 9972070 | 02AUG2016 | 17AUG2017 |

## WEEKDAY 函数

### WEEKDAY 函数概述

WEEKDAY 函数使您能够从 SAS 日期值中提取星期中的天数。

WEEKDAY 函数的语法：
WEEKDAY(date)
date 是 SAS 日期值，可以指定为变量或 SAS 日期常量。

WEEKDAY 函数返回 1 到 7 之间的数字值。这些值表示一周中的天数。

### 表 14.7 WEEKDAY 函数的值

| 值 | 等于 | 星期中的天数 |
|---|---|---|
| 1 | = | 星期日 |
| 2 | = | 星期一 |
| 3 | = | 星期二 |
| 4 | = | 星期三 |
| 5 | = | 星期四 |
| 6 | = | 星期五 |
| 7 | = | 星期六 |

### 示例：WEEKDAY 函数

例如，假设数据集 Cert.Sch 包含广播计划。变量 AirDate 包含 SAS 日期值。要创建仅包含周末广播的数据集，请在子集 IF 语句中使用 WEEKDAY 函数。仅包含 AirDate 值对应于星期六或星期日的观测值。

```
data work.schwkend;
set cert.sch;
if weekday(airdate) in(1,7);
run;
proc print data=work.schwkend;
run;
```

### 输出 14.5 WEEKDAY 函数的 PROC PRINT 输出

| Obs | 节目 | 制作方 | 播出日期 |
|---|---|---|---|
| 1 | River to River | NPR | 04/01/2000 |
| 2 | World Cafe | WXPN | 04/08/2000 |
| 3 | Classical Music | NPR | 04/08/2000 |
| 4 | Symphony Live | NPR | 04/01/2000 |
| 5 | Symphony Live | NPR | 04/16/2000 |
| 6 | World Cafe | WXPN | 04/08/2000 |

注意：在上面的示例中，语句 `if weekday(airdate) in (1,7) ;` 与 `if weekday(airdate)=7 or weekday(airdate)=1 ;` 相同。

## MDY 函数

### MDY 函数概述

MDY 函数从月份、日期和年份值返回 SAS 日期值。

MDY 函数的语法：

```
MDY (month, day, year)
```

- `month` 指定表示 1 到 12 之间整数的数值常量、变量或表达式。
- `day` 指定表示 1 到 31 之间整数的数值常量、变量或表达式。
- `year` 指定表示两位数或四位数整数的数值常量、变量或表达式，该整数表示年份。

### 示例：MDY 函数

在数据集 CertDates 中，月份、日期和年份的值存储在数值变量 Month、Day 和 Year 中。可以编写以下 MDY 函数来创建 SAS 日期值：

```
mdy(month,day,year)
```

要创建包含 SAS 日期值的新变量，请将此函数放在赋值语句中。

```
data work.datestamp;
   set cert.dates;
   Dates=mdy(month,day,year);
run;
```

```
proc print data=work.datestamp;
   format date mmddyy10.;
run;





## 输出 14.6 PROC PRINT 输出 Work.Datetemp

| 观察数 | 年 | 月 | 日 | 日期 |
|---|---|---|---|---|
| 1 | 2018 | 1 | 22 | 01/22/2018 |
| 2 | 2018 | 2 | 9 | 02/09/2018 |
| 3 | 2018 | 3 | 5 | 03/05/2018 |
| 4 | 2018 | 4 | 27 | 04/27/2018 |
| 5 | 2018 | 5 | 10 | 05/10/2018 |
| 6 | 2018 | 6 | 6 | 06/06/2018 |
| 7 | 2018 | 7 | 23 | 07/23/2018 |
| 8 | 2018 | 8 | 11 | 08/11/2018 |
| 9 | 2018 | 9 | 3 | 09/03/2018 |
| 10 | 2018 | 10 | 5 | 10/05/2018 |
| 11 | 2018 | 11 | 23 | 11/23/2018 |
| 12 | 2018 | 12 | 13 | 12/13/2018 |

MDY 函数还可以将相同的 SAS 日期添加到每个观测值中。如果您想将固定的开始日期与不同的结束日期进行比较，这可能很有用。在为 MDY 函数提供值时，只需使用数字而不是日期变量。

```
data work.datestemp;
   set cert.datestemp;
   DateCons=mdy(6,17,2018);
run;
proc print data=work.datestemp;
   format DateCons mmddyy10.;
run;
```

## 输出 14.7 PROC PRINT 输出 Work.Datetemp

| 观察数 | 年 | 月 | 日 | 日期常量 |
|---|---|---|---|---|
| 1 | 2018 | 1 | 22 | 06/17/2018 |
| 2 | 2018 | 2 | 9 | 06/17/2018 |
| 3 | 2018 | 3 | 5 | 06/17/2018 |
| 4 | 2018 | 4 | 27 | 06/17/2018 |
| 5 | 2018 | 5 | 10 | 06/17/2018 |
| 6 | 2018 | 6 | 6 | 06/17/2018 |
| 7 | 2018 | 7 | 23 | 06/17/2018 |
| 8 | 2018 | 8 | 11 | 06/17/2018 |
| 9 | 2018 | 9 | 3 | 06/17/2018 |
| 10 | 2018 | 10 | 5 | 06/17/2018 |
| 11 | 2018 | 11 | 23 | 06/17/2018 |
| 12 | 2018 | 12 | 13 | 06/17/2018 |

为清晰显示年份，请使用 DATE9. 格式设置 SAS 日期。这将强制年份以四位数显示，如上所示，在 Work.DatesTemp 输出的 Date 和 DateCons 变量中。

## 示例：查找日期

数据集 Cert.Review2018 包含一个名为 Day 的变量。该变量包含每位员工绩效考核的月份中的日期。所有考核均在 2018 年 12 月完成。

以下 DATA 步骤使用 MDY 函数创建一个名为 ReviewDate 的新变量。该变量包含每次绩效考核日期的 SAS 日期值。

```
data work.review2018 (drop=Day);
   set cert.review2018;
   ReviewDate=mdy(12,day,2018);
   run;
   proc print data=work.review2018;
      format ReviewDate mmddyy10.;
   run;
```

## 输出 14.8 PROC PRINT 输出 Work.Review2018

| 观察数 | 姓名 | 等级 | 地点 | 审核日期 |
|---|---|---|---|---|
| 1 | Mitchell, K. | A2 | Westin | 12/12/2018 |
| 2 | Wornton, M. | A5 | Stockton | 12/03/2018 |
| 3 | Smith, A. | B1 | Center City | 12/17/2018 |
| 4 | Kales, H. | A3 | Stockton | 12/04/2018 |
| 5 | Khalesh, P. | A1 | Stockton | 12/07/2018 |
| 6 | Samuel, P. | B4 | Center City | 12/05/2018 |
| 7 | Daniels, B. | C1 | Westin | 12/07/2018 |
| 8 | Mahes, K. | B2 | Center City | 12/04/2018 |
| 9 | Hunter, D. | B2 | Westin | 12/10/2018 |
| 10 | Moon, D. | A2 | Stockton | 12/05/2018 |
| 11 | Crane, N. | B1 | Stockton | 12/03/2018 |

注意：如果在 MDY 函数中指定无效日期，SAS 会将缺失值赋给目标变量。

```
data work.review2018 (drop=Day);
   set cert.review2018;
   ReviewDate=mdy(15,day,2018);
   run;
   proc print data=work.review2018;
      format ReviewDate mmddyy10.;
   run;
```

## DATE 和 TODAY 函数

### DATE 函数概述

DATE 函数以数值 SAS 日期值的形式返回当前日期。

注意：如果 TIMEZONE= 系统选项的值设置为时区名称或时区 ID，则日期和时间的返回值由时区决定。

语法，DATE 函数：

```
DATE ()
```

DATE 函数不需要任何参数，但后面必须跟括号。

DATE 函数以 SAS 日期值的形式生成当前日期，即自 1960 年 1 月 1 日以来的天数。

### TODAY 函数概述

TODAY 函数以数值 SAS 日期值的形式返回当前日期。

注意：如果 TIMEZONE= 系统选项的值设置为时区名称或时区 ID，则日期和时间的返回值由时区决定。

语法，TODAY 函数：

```
TODAY ()
```

TODAY 函数不需要任何参数，但后面必须跟括号。

TODAY 函数以 SAS 日期值的形式生成当前日期，即自 1960 年 1 月 1 日以来的天数。

### 示例：DATE 和 TODAY 函数

DATE 和 TODAY 函数形式相同，可以互换使用。要向数据集 Cert.Temp 添加一个包含当前日期的新变量，请编写类似于以下内容的赋值语句：

```
EditDate=date();
```

将此语句添加到 DATA 步骤并提交该步骤后，将创建包含 EditDate 的数据集。要以不同形式显示这些 SAS 日期值，可以将 SAS 格式与这些值关联。例如，下面的 FORMAT 语句将 DATE9. 格式与变量 EditDate 关联。此 PROC PRINT 步骤生成的输出如下所示。

注意：对于此示例，下面显示的 SAS 日期值是通过在 2018 年 7 月 20 日提交此程序创建的。

```
data work.tempdate;
set cert.dates;
EditDate=date();
run;
proc print data=work.tempdate;
format EditDate date9.;
run;
```

## 输出 14.9 PROC PRINT 输出 Work.TempDate

| 观察数 | 年 | 月 | 日 | 编辑日期 |
|---|---|---|---|---|
| 1 | 2018 | 1 | 22 | 20JUL2018 |
| 2 | 2018 | 2 | 9 | 20JUL2018 |
| 3 | 2018 | 3 | 5 | 20JUL2018 |
| 4 | 2018 | 4 | 27 | 20JUL2018 |
| 5 | 2018 | 5 | 10 | 20JUL2018 |
| 6 | 2018 | 6 | 6 | 20JUL2018 |
| 7 | 2018 | 7 | 23 | 20JUL2018 |
| 8 | 2018 | 8 | 11 | 20JUL2018 |
| 9 | 2018 | 9 | 3 | 20JUL2018 |
| 10 | 2018 | 10 | 5 | 20JUL2018 |
| 11 | 2018 | 11 | 23 | 20JUL2018 |
| 12 | 2018 | 12 | 13 | 20JUL2018 |

## INTCK 函数

### INTCK 函数概述

INTCK 函数返回两个日期、时间或日期时间值之间给定类型的间隔边界数量。您可以使用它来计算天数、周数、月数等的流逝。

语法，INTCK 函数：

```
INTCK( 'interval' ,from,to )
```

- 'interval' 指定字符常量或变量。间隔可以大写或小写。值可以是以下之一：
- DAY
- WEEKDAY
- WEEK
- TENDAY
- SEMIMONTH
- MONTH
- QTR
- SEMIYEAR
- YEAR
- from 指定标识时间跨度开始的 SAS 日期、时间或日期时间值。
- to 指定标识时间跨度结束的 SAS 日期、时间或日期时间值。

注意：间隔类型（日期、时间或日期时间）必须与 from 中的值类型匹配。

### 详细信息

INTCK 函数从固定的间隔开始处计算间隔，而不是从 from 值开始按间隔单位的倍数计算。不计算部分间隔。例如，WEEK 间隔按星期日计算，而不是从 from 参数开始的七天倍数。MONTH 间隔按每月的第 1 天计算，YEAR 间隔从 01JAN 开始计算，而不是按 365 天的倍数计算。

请参阅下表中的结果。分配给变量 Weeks、Months 和 Years 的值基于连续天数。

### 表 14.8 SAS 语句示例及其值

| 示例代码 | 值 |
|---|---|
| Weeks=intck('week', '31dec2017'd, '01jan2018'd); | 0 |
| Months=intck('month', '31dec2017'd, '01jan2018'd); | 1 |
| Years=intck('year', '31dec2017'd, '01jan2018'd); | 1 |

因为 2017 年 12 月 31 日是星期日，所以该天与 2018 年 1 月 1 日之间没有跨越 WEEK 间隔。但是，跨越了 MONTH 和 YEAR 间隔。

### 示例：INTCK 函数

以下语句创建变量 Years 并将其赋值为 2。INTCK 函数确定 2016 年 6 月 15 日至 2018 年 6 月 15 日之间已过去两年。

```
Years=intck('year', '15jun2016'd, '15jun2018'd);
```

注意：如这里所示，from 和 to 日期通常指定为日期常量。

同样，以下语句将值 24 赋给变量 Months。

```
Months=intck('month', '15jun2016'd, '15jun2018'd);
```

但是，以下语句将 0 赋给变量 Years，尽管已过去 364 天。在这种情况下，未跨越 YEAR 边界 (01JAN)。

```
Years=intck('year', '01jan2018'd, '31dec2018'd);
```

### 示例：INTCK 函数与周期性事件

INTCK 函数的常见用途是识别到期日和纪念日等周期性事件。

以下程序识别当月发生第 20 年雇佣周年纪念日的机械师。它使用 INTCK 函数将变量 Hired 的值与运行程序的日期进行比较。

```
data work.anniversary;
   set cert.mechanics(keep=id lastname firstname hired);
   Years=intck('year',hired,today());
   if years=20 and month(hired)=month(today());
   run;
proc print data=work.anniversary;
   title '20-Year Anniversaries';
run;





以下输出是在2018年7月运行程序时生成的。

## 输出 14.10 PROC PRINT 输出 Work.Anniversary

| Obs | ID | 姓 | 名 | 雇佣日期 | 年数 |
|---|---|---|---|---|---|
| 1 | 1499 | BAREFOOT | JOSEPH | 23JUL98 | 20 |
| 2 | 1065 | CHAPMAN | NEIL | 23JUL98 | 20 |
| 3 | 1406 | FOSTER | GERALD | 10JUL98 | 20 |
| 4 | 1423 | OSWALD | LESLIE | 16JUL98 | 20 |

## INTNX 函数

### INTNX 函数概述

INTNX 函数与 INTCK 函数类似。INTNX 函数将给定间隔的倍数应用于日期、时间或日期时间值，并返回结果值。您可以使用 INTNX 函数来识别过去或未来的天、周、月等。

### 语法，INTNX 函数：

```
INTNX('interval',start-from,increment, <alignment>)
```

- 'interval' 指定字符常量或变量。
- start-from 指定起始 SAS 日期、时间或日期时间值。
- increment 指定表示向过去或未来的时间间隔的负整数或正整数。
- 'alignment'（可选）强制将返回的日期对齐到间隔的开头、中间或结尾。

注意：间隔的类型（日期、时间或日期时间）必须与 start-from 和 increment 中的值的类型匹配。

### 详细信息

当您指定日期间隔时，interval 中使用的字符常量或变量的值可以是以下之一：

- DATETIME
- DAY
- QTR
- MONTH
- SEMIMONTH
- SEMIYEAR
- TENDAY
- TIME
- WEEK
- WEEKDAY
- YEAR

### 示例：INTNX 函数

例如，以下语句创建变量 TargetYear 并将其赋值为 SAS 日期值 22281，该值对应 2021 年 1 月 1 日。

```
TargetYear=intnx('year', '20Jul18'd,3);
```

同样，以下语句将 2018 年 7 月 1 日的值赋给变量 TargetMonth。

```
TargetMonth=intnx('semiyear','01Jan18'd,1);
```

SAS 日期值基于自 1960 年 1 月 1 日以来的天数。然而，INTNX 函数可以使用周、月、年等间隔。

可选 alignment 参数的用途是指定返回的值应位于间隔的开头、中间还是结尾。在 INTNX 函数中指定日期对齐时，请使用以下值或其对应的别名：

- BEGINNING 别名：B
- MIDDLE 别名：M
- END 别名：E
- SAME 别名：SAMEDAY 或 S

理解 alignment 参数的最佳方法是查看其对相同语句的影响。以下表格显示了三个仅在 alignment 值上不同的 INTNX 语句的结果。

### 表 14.9 INTNX 函数的 alignment 值

| 示例代码 | 日期值 |
|---|---|
| MonthX=intnx('month','01Jan2018'd,5,'b'); | 21336 (2018 年 6 月 1 日) |
| MonthX=intnx('month','01Jan2018'd,5,'m'); | 21350 (2018 年 6 月 15 日) |
| MonthX=intnx('month','01Jan2018'd,5,'e'); | 21365 (2018 年 6 月 30 日) |

这些 INTNX 语句从 1 月开始计算五个月，但返回的值取决于 alignment 是指定结果月份的开头、中间还是结尾日期。如果未指定 alignment，则默认返回开头日期。

## DATDIF 和 YRDIF 函数

DATDIF 和 YRDIF 函数分别计算两个 SAS 日期之间的天数和年数差异。两个函数都接受指定为 SAS 日期值的开始日期和结束日期。此外，两个函数都使用 basis 参数来描述 SAS 计算日期差异的方式。

### 语法，DATDIF 和 YRDIF 函数

```
DATDIF(start_date,end_date,basis)
YRDIF(start_date,end_date,basis)
```

- start_date 指定作为 SAS 日期值的起始日期。
- end_date 指定作为 SAS 日期值的结束日期。
- basis 指定描述 SAS 计算日期差异方式的字符常量或变量。

DATDIF 函数中 basis 有两个有效的字符串，YRDIF 函数中 basis 有四个有效的字符串。这些字符串及其含义在下表中列出。

### 表 14.10 DATDIF 函数中的字符串

| 字符串 | 含义 | DATDIF 中有效 | YRDIF 中有效 |
|---|---|---|---|
| '30/360' | 指定 30 天的月份和 360 天的年份 | 是 | 是 |
| 'ACT/ACT' | 使用日期之间的实际天数或年数 | 是 | 是 |
| 'ACT/360' | 在计算年数时使用日期之间的实际天数（按天数除以 360 计算） | 否 | 是 |
| 'ACT/365' | 在计算年数时使用日期之间的实际天数（按天数除以 365 计算） | 否 | 是 |

理解 basis 参数不同选项的最佳方法是查看它们对函数返回值产生的不同影响。下表列出了四个使用相同开始日期和结束日期的 YRDIF 函数。每个函数使用 basis 的一个可能值，并且每个函数返回不同的值。

### 表 14.11 YRDIF 函数示例

| 示例代码 | 返回值 |
|---|---|
| `data _null_; x=yrdif('16feb2016'd,'16jun2018'd,'30/360'); put x; run;` | 2.3333333333 |
| `data _null_; x=yrdif('16feb2016'd,'16jun2018'd,'ACT/ACT'); put x; run;` | 2.3291146094 |
| `data _null_; x=yrdif('16feb2016'd, '16jun2018'd, 'ACT/360'); put x; run;` | 2.3638888889 |
| `data _null_; x=yrdif('16feb2016'd, '16jun2018'd, 'ACT/365'); put x; run;` | 2.3315068493 |

## 使用函数修改字符值

### SCAN 函数

### SCAN 函数概述

SCAN 函数从字符串中返回第 n 个单词。SCAN 函数使您能够将字符值分隔为单词并返回指定的单词。

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_266_0.png)

注意：在 SAS 9.4 或更高版本中，如果变量尚未指定长度，则 SCAN 函数返回值并将变量赋予第一个参数的给定长度。在 SAS 9.3 或更早版本中，默认情况下，变量被赋予长度 200。

### 语法，SCAN 函数：

```
SCAN(argument,n,<delimiters>)
```

- argument 指定要扫描的字符变量或表达式。
- n 指定要返回的单词。
- delimiters 是必须用单引号 (') 括起来的特殊字符。如果您不指定分隔符，则使用默认分隔符。

### 详细信息

- 字符串中第一个单词之前的前导分隔符不影响 SCAN 函数。
- 如果有两个或多个相邻分隔符，SCAN 函数将它们视为一个。
- 如果 n 大于字符串中的单词数，SCAN 函数返回空白值。
- 如果 n 为负数，SCAN 函数从字符串末尾开始选择字符串中的单词。

### 示例：创建新名称变量

使用 SCAN 函数为 Cert.Staff 创建新名称变量。首先，检查现有 Name 变量的值，以确定值中哪些字符分隔名称。

```
LastName=scan(name, 1);
```

请注意，名称之间出现空格和逗号，且员工的姓氏排在第一位，然后是名，再然后是中间名。

要创建用于存储员工姓氏的 LastName 变量，您需要编写包含以下 SCAN 函数的赋值语句：

```
LastName=scan(name, 1, ' ');
```

请注意，已将空格和逗号指定为分隔符。您也可以不列出分隔符来编写该函数，因为空格和逗号是默认分隔符。

```
LastName=scan(name, 1);
```

以下是创建 LastName、FirstName 和 MiddleName 所需的完整 DATA 步骤。请注意，原始 Name 变量已从新数据集中删除。

```
data work.newames(drop=name);
   set cert.staff;
   LastName=scan(name,1);
   FirstName=scan(name,2);
   run;
```

### 指定分隔符

SCAN 函数使用分隔符将字符串分隔为单词。分隔符是指定为单词分隔符的字符。例如，如果您正在处理以下字符串并将逗号指定为分隔符，则 SCAN 函数将字符串分隔为三个单词。

```
LOW,MODERATE,HIGH
↑   ↑     ↑
1   2     3
```

然后函数返回您指定的单词。在此示例中，如果您指定第三个单词，SCAN 函数将返回单词 HIGH。

以下是另一个使用逗号作为分隔符并指定返回第三个单词的示例。

```
209 RADCLIFFE ROAD, CENTER CITY, NY, 92716
```





在此示例中，如果您指定第三个单词，SCAN 函数返回的单词是 NY（YN 包含一个前导空格）。

## 指定多个分隔符

使用 SCAN 函数时，您可以根据需要指定任意数量的分隔符，以正确分隔字符表达式。当您指定多个分隔符时，SAS 会将任意一个分隔符或任意组合的分隔符用作单词分隔符。例如，如果您同时将斜杠和连字符指定为分隔符，SCAN 函数会将以下文本字符串分隔为三个单词：

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_268_0.png)

SCAN 函数将两个或多个相邻的分隔符（例如下面的括号和斜杠）视为一个分隔符。此外，前导分隔符无效。

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_268_1.png)

## 默认分隔符

如果在使用 SCAN 函数时未指定分隔符，则将使用默认分隔符。默认分隔符如下：

```
blank . < ( + | & ! $ * ) ; ^ - / , %
```

## 指定变量长度

如果在将变量指定为 SCAN 函数的参数之前未为其分配长度，则该变量将被赋予第一个参数的长度。此长度对于其余变量可能过小或过大。

您可以向 DATA 步骤添加 LENGTH 语句，并为所有三个变量指定适当的长度。LENGTH 语句应放置在包含 SCAN 函数的赋值语句之前，以便 SAS 在首次遇到变量时即可指定其长度。

```
data work.newnames(drop=name);
   set cert.staff;
   length LastName FirstName $ 12;
   LastName=scan(name,1);
   FirstName=scan(name,2);
   MiddleInitial=scan(name,3);
   run;
   proc print data=newnames;
   run;
```

## 输出 14.11 Work.NewNames 的 PROC PRINT 输出（部分输出）

| Obs | ID | DOB | WageCategory | WageRate | Bonus | LastName | FirstName | Middle_Initial |
|---|---|---|---|---|---|---|---|---|
| 1 | 1351 | -4685 | S | 3392.50 | 1187.38 | Farr | Sue | |
| 2 | 161 | -5114 | S | 5093.75 | 1782.81 | Cox | Kay | B |
| 3 | 212 | -2415 | S | 1813.30 | 634.65 | Moore | Ron | |
| 4 | 2512 | -2819 | S | 1572.50 | 550.37 | Ruth | G | H |
| 5 | 2532 | -780 | H | 13.48 | 500.00 | Hobbs | Roy | |
| .... 更多观察 .... | | | | | | | | |
| 21 | 5002 | -832 | S | 5910.75 | 2068.76 | Welch | W | B |
| 22 | 5112 | -4146 | S | 4045.85 | 1416.05 | Delgado | Ed | |
| 23 | 511 | -822 | S | 4480.50 | 1568.18 | Vega | Julie | |
| 24 | 5132 | -3129 | S | 6855.90 | 2399.57 | Overby | Phil | |
| 25 | 5151 | -10209 | S | 3163.00 | 1107.05 | Coxe | Susan | |
| 26 | 1351 | -4685 | S | 3392.50 | 1187.38 | Farr | Sue | |

## SUBSTR 函数

### SUBSTR 函数概述

SUBSTR 函数从字符串中的特定位置开始提取参数的子字符串。

### 图 14.3 SUBSTR 函数

```
Features = substr(VIN, 4, 5);
```

SUBSTR 函数可用于等号的右侧或左侧，以替换字符值常量。

### 语法，SUBSTR 函数：

```
SUBSTR(argument, position <,n>)
```

- argument 指定要扫描的字符变量或表达式。
- position 是要从中开始的字符位置。
- n 指定要提取的字符数。如果省略 n，则子字符串中包含所有剩余字符。

### 示例：SUBSTR 函数

此示例始于提取值的一部分的任务。在数据集 Cert.AgencyEmp 中，临时员工的姓名存储在三个名称变量中：LastName、FirstName 和 MiddleName。

| Obs | Agency | ID | LastName | FirstName | MiddleName |
|---|---|---|---|---|---|
| 1 | Administrative Support, Inc. | F274 | CICHOCK | ELIZABETH | MARIE |
| 2 | Administrative Support, Inc. | F101 | BENINCASA | HANNAH | LEE |
| 3 | OD Consulting, Inc. | F054 | SHERE | BRIAN | THOMAS |
| 4 | New Time Temps Agency | F077 | HODNOFF | RICHARD | LEE |

但是，假设您想要修改数据集以仅存储中间姓氏的首字母而不是完整的中间姓名。为此，您必须提取中间姓名值的第一个字母，并将这些值分配给新变量 MiddleInitial。

| Obs | Agency | ID | LastName | FirstName | MiddleInitial |
|---|---|---|---|---|---|
| 1 | Administrative Support, Inc. | F274 | CICHOCK | ELIZABETH | M |
| 2 | Administrative Support, Inc. | F101 | BENINCASA | HANNAH | L |
| 3 | OD Consulting, Inc. | F054 | SHERE | BRIAN | T |
| 4 | New Time Temps Agency | F077 | HODNOFF | RICHARD | L |

使用 SUBSTR 函数，您可以提取 MiddleName 值的第一个字母以创建新变量 MiddleInitial。

您可以按如下方式编写 SUBSTR 函数：

```
substr(middlename,1,1)
```

此函数从 MiddleName 的值中提取一个字符串。要提取的字符串从位置 1 开始，包含一个字符。此函数放置在 DATA 步骤的赋值语句中。

```
data work.agencyemp; drop middlename;
set cert.agencyemp;
length MiddleInitial $ 1;
MiddleInitial=substr(middlename,1,1);
run;
proc print data=work.agencyemp;
run;
```

新变量 MiddleInitial 被赋予与 MiddleName 相同的长度。随后，MiddleName 变量从新数据集中删除。

| Obs | Agency | ID | LastName | FirstName | MiddleInitial |
|---|---|---|---|---|---|
| 1 | Administrative Support, Inc. | F274 | CICHOCK | ELIZABETH | M |
| 2 | Administrative Support, Inc. | F101 | BENINCASA | HANNAH | L |
| 3 | OD Consulting, Inc. | F054 | SHERE | BRIAN | T |
| 4 | New Time Temps Agency | F077 | HODNOFF | RICHARD | L |

如果您知道值的位置，可以使用 SUBSTR 函数从任何字符值中提取子字符串。

### 使用 SUBSTR 替换文本

SUBSTR 函数还有第二种用途。此函数也可用于替换字符变量的内容。例如，假设本地电话交换机 622 已被交换机 433 替换。您需要更新 Cert.Temp 中的字符变量 Phone 以反映此更改。

| Obs | Address | Phone |
|---|---|---|
| 1 | 65 ELM DR | 6224549 |
| 2 | 11 SUN DR | 6222251 |
| 3 | 712 HARDWICK STREET | 9974749 |
| 4 | 5372 WHITEBUD ROAD | 6970540 |
| 5 | 11 TALYN COURT | 3633618 |

... 更多观察 ...

您可以使用 SUBSTR 函数完成此修改。当用于替换变量值时，SUBSTR 函数的语法与提取子字符串的语法相同。

```
SUBSTR(argument,position,n)
```

但是，在此情况下，请注意以下事项：

- 第一个参数指定要修改其值的字符变量。
- 第二个参数指定替换开始的位置。
- 第三个参数指定要替换的字符数。如果省略 n，则替换所有剩余字符。

### SUBSTR 函数的位置

SAS 根据函数在赋值语句中的位置，使用 SUBSTR 函数来提取子字符串或修改变量的值。

当函数位于赋值语句的右侧时，函数返回请求的字符串。

```
MiddleInitial=substr(middlename,1,1);
```

但是，如果将 SUBSTR 函数放置在赋值语句的左侧，则该函数用于修改变量值。

```
substr(region,1,3)='NW';
```

当 SUBSTR 函数修改变量值时，赋值语句的右侧必须指定要放入变量的值。例如，要将名为 Test 的变量的第四和第五个字符替换为值 92，请编写以下赋值语句：

```
substr(test,4,2)='92';
```

```
Test           Test
S7381K2   ->   S7392K2
S7381K7   ->   S7392K7
```

可以使用 SUBSTR 函数替换变量 Phone 中的 622 交换机。此赋值语句指定，新交换机 433 应从字符位置 1 开始放入变量 Phone，并替换三个字符。

```
data work.temp2;
set cert.temp;
substr(phone,1,3)='433';
run;
proc print data=work.temp2;
run;
```

但是，执行此 DATA 步骤会将值 433 放入 Phone 的所有值中。

| Obs | Address | ...更多变量 | Phone |
|---|---|---|---|
| 1 | 65 ELM DR | ... | 4334549 |
| 2 | 11 SUN DR | ... | 4333251 |
| 3 | 712 HARDWICK STREET | ... | 4334749 |
| 4 | 5372 WHITEBUD ROAD | ... | 4330540 |
| 5 | 11 TALYN COURT | ... | 4333618 |
| 6 | 101 HYNERIAN DR | ... | 4336732 |
| 7 | 11 RYGEL ROAD | ... | 4332070 |
| 8 | 121 E. MOYA STREET | ... | 4333020 |
| 9 | 1905 DOCK STREET | ... | 4335303 |
| 10 | 1304 CRESCENT AVE | ... | 4331557 |





你需要仅替换 Phone 中包含 622 交换号的值。要从 Phone 中提取交换号，请在 DATA 步中添加一个赋值语句。注意，SUBSTR 函数用于赋值语句的右侧。

```
data work.temp2(drop=exchange);
   set cert.temp;
   Exchange=substr(phone,1,3);
   substr(phone,1,3)='433';
run;
proc print data=work.temp2;
run;
```

现在 DATA 步需要一个 IF-THEN 语句来验证变量 Exchange 的值。如果交换号是 622，则执行赋值语句以替换 Phone 的值。

```
data work.temp2(drop=exchange);
   set cert.temp;
   Exchange=substr(phone,1,3);
   if exchange='622' then substr(phone,1,3)='433';
run;
proc print data=work.temp2;
run;
```

执行 DATA 步后，Phone 的相应值将包含新的交换号。

### Figure 14.4 Work.Temp2 的 PROC PRINT 输出（部分输出）

| Obs | Address | Phone |
|---|---|---|
| 1 | 65 ELM DR | 4334549 |
| 2 | 11 SUN DR | 4333251 |
| 3 | 712 HARDWICK STREET | 9974749 |
| 4 | 5372 WHITEBUD ROAD | 6970540 |
| 5 | 11 TALYN COURT | 3633618 |
| 6 | 101 HYNERIAN DR | 9976732 |
| 7 | 11 RYGEL ROAD | 9972070 |
| 8 | 121 E. MOYA STREET | 3633020 |
| 9 | 1905 DOCK STREET | 6665303 |
| 10 | 1304 CRESCENT AVE | 4341557 |

总结一下，当 SUBSTR 函数位于赋值语句的右侧时，该函数提取子字符串。

```
MiddleInitial=substr(middlename,1,1);
```

当 SUBSTR 函数位于赋值语句的左侧时，该函数替换字符变量的内容。

```
substr(region,1,3)='NNN';
```

## SCAN 与 SUBSTR 函数

SUBSTR 函数与 SCAN 函数类似。以下是简要比较。SCAN 和 SUBSTR 函数都可以从字符值中提取子字符串：

- SCAN 提取由分隔符标记的值中的单词。
- SUBSTR 通过从指定位置开始来提取值的一部分。

当你知道要从字符值中提取的字符串的确切位置时，SUBSTR 函数最适合使用。无需用分隔符标记字符串。例如，变量 ID 的前两个字符标识大学生的班级级别。这些字符在 ID 的值中的位置不会变化。

SUBSTR 函数是从 ID 中提取班级级别信息的最佳选择。相比之下，SCAN 函数在以下操作中最适合使用：

- 你知道字符值中单词的顺序。
- 单词的起始位置各不相同。
- 单词由某个分隔符标记。

## LEFT 和 RIGHT 函数

### LEFT 和 RIGHT 函数概述

- LEFT 函数将字符表达式左对齐。
  LEFT 返回将前导空格移到值末尾的参数。
- RIGHT 函数将字符表达式右对齐。
  RIGHT 返回将尾随空格移到值开头的参数。

### LEFT 和 RIGHT 函数的语法：

```
LEFT(argument)
RIGHT(argument)
```

argument 指定字符常量、变量或表达式。

### 示例：LEFT 函数

以下示例使用 LEFT 函数将字符表达式左对齐。

```
data _null_;
a='DUE DATE';
b= ' DUE DATE';
c=left(a);
d=left(b);
put c $8.;
put d $12.;
run;
```

SAS 日志中显示以下内容。LEFT 函数返回将前导空格移到值末尾的参数。在示例中，b 有三个前导空格，在输出中，前导空格被移到 DUE DATE 的末尾。DUE DATE 左对齐。

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_275_0.png)

### 示例：RIGHT 函数

以下示例使用 RIGHT 函数将字符表达式右对齐。

```
data _null_;
a='DUE DATE';
b=' DUE DATE ';
c=right(a);
d=right(b);
put c $8.;
put d $12.;
run;
```

SAS 日志中显示以下内容。RIGHT 函数返回将前导空格移到值开头的参数。在示例中，b 有三个尾随空格，在输出中，尾随空格被移到 DUE DATE 之前。DUE DATE 右对齐。

| DUE DATE |
|----------|
| DUE DATE |
| DUE DATE |

## 连接运算符

连接运算符连接字符值。该运算符可以表示为 ||（两个竖线）、|!（两个断开的竖线）或 !!（两个感叹号）。

```
FullName = First || Middle || Last;
```

结果变量的长度是连接操作中每个变量或常量长度之和。你也可以使用 LENGTH 语句为新变量指定不同的长度。

连接运算符不会修剪前导或尾随空格。如果变量用尾随空格填充，请在连接之前使用 TRIM 函数从值中修剪尾随空格。

## TRIM 函数

### TRIM 函数概述

TRIM 函数从字符表达式中删除尾随空格，如果表达式包含缺失值，则返回一个空格。

```
FullName = trim(First) || trim(Middle) || Last;
```

TRIM 函数对于连接很有用，因为连接运算符不会删除尾随空格。

如果 TRIM 函数将值返回到尚未分配长度的变量，则默认情况下，变量长度由参数的长度确定。

### TRIM 函数的语法：

```
TRIM(argument)
```

argument 可以是任何字符表达式。示例如下：

- 字符变量：trim(address)
- 另一个字符函数：trim(left(id))

### 示例：TRIM 函数

```
data work.nametrim;
length Name $ 20 First Middle Last $ 10;
Name = 'Jones, Mary Ann, Sue';
First = left(scan(Name, 2, ', '));
Middle = left(scan(Name, 3, ', '));
Last = scan(name, 1, ',');
FullName = trim(First) || trim(Middle) || Last;
drop Name;
run;

proc print data=work.nametrim;
run;
```

### Figure 14.5 TRIM 函数

| Obs | First | Middle | Last | FullName |
|---|---|---|---|---|
| 1 | Mary Ann | Sue | Jones | Mary AnnSueJones |

## CATX 函数

### CATX 函数概述

CATX 函数使你能够连接字符串、删除前导和尾随空格，并插入分隔符。CATX 函数将值返回到变量，或将值返回到临时缓冲区。CATX 函数的结果通常等同于连接运算符与 TRIM 和 LEFT 函数组合产生的结果。

在 DATA 步中，如果 CATX 函数将值返回到之前未分配长度的变量，则该变量被赋予长度 200。为节省存储空间，你可以在 DATA 步中添加 LENGTH 语句，并为变量指定适当的长度。LENGTH 语句应放在包含 CATX 函数的赋值语句之前，以便 SAS 在首次遇到变量时即可指定其长度。

如果变量之前未分配长度，连接运算符 (||) 将值返回到变量。变量的给定长度是正在连接的值的长度之和。否则，你可以在包含 TRIM 函数的赋值语句之前使用 LENGTH 语句来分配长度。

回想一下，你可以将 TRIM 函数与连接运算符结合使用来创建一个地址变量。地址变量包含 Address、City 和 Zip 三个变量的值。要从新值中删除多余空格，请使用如下所示的 DATA 步：

```
data work.newaddress(drop=address city state zip);
   set cert.temp;
   NewAddress=trim(address)||' , '||trim(city)||' , '||zip;
   run;
```

你可以仅使用 CATX 函数来完成相同的连接。

### CATX 函数的语法：

```
CATX(separator,string-1 <,...,string-n>)
```

- separator 指定用作连接字符串之间分隔符的字符串
- string 指定 SAS 字符串。

### 示例：使用 CATX 函数创建新变量

你希望通过连接数据集 Cert.Temp 中 Address、City 和 Zip 变量的值来创建新变量 NewAddress。你希望删除旧变量值中的多余空格，并用逗号和空格分隔变量值。以下 DATA 步使用 CATX 函数创建 NewAddress。

```
data work.newaddress(drop=address city state zip);
   set cert.temp;
   NewAddress=cats(' ', address,city,zip);
   run;
   proc print data=work.newaddress;
   run;
```

修订后的 DATA 步创建了你期望的 NewAddress 值。

### Output 14.12 SAS 数据集 Work.NewAddress

| Obs | Phone | NewAddress |
|---|---|---|
| 1 | 6224549 | 65 ELM DR, CARY, NC, 27513 |
| 2 | 6223251 | 11 SUN DR, CARY, NC, 27513 |
| 3 | 9974749 | 712 HARDWICK STREET, CHAPEL HILL, NC, 27514 |
| ... | ... | ... |
| 4 | 6970540 | 5372 WHITEBUD ROAD, RALEIGH, NC, 27612 |
| 5 | 3633618 | 11 TALYN COURT, DURHAM, NC, 27713 |
| 6 | 9976732 | 101 HYNERIAN DR, CARRBORO, NC, 27510 |
| 7 | 9972070 | 11 RYGEL ROAD, CHAPEL HILL, NC, 27514 |
| 8 | 3633020 | 121 E. MOYA STREET, DURHAM, NC, 27713 |
| 9 | 6565303 | 1905 DOCK STREET, CARY, NC, 27513 |
| 10 | 4341557 | 1304 CRESCENT AVE, RALEIGH, NC, 27612 |

## INDEX 函数

### INDEX 函数概述

INDEX 函数使你能够在字符值中搜索指定字符串。INDEX 函数从左到右搜索值，查找字符串的第一次出现。它返回字符串第一个字符的位置。如果未找到字符串，则返回值 0。





## Syntax, INDEX function:

```
INDEX(source, excerpt)
```

- source 指定要搜索的字符变量或表达式。
- excerpt 指定用引号 ("") 括起来的字符串。

## Example: Search for Occurrences of a Phrase

假设您要搜索变量 Job 的值，该变量列出了工作技能。您想要创建一个数据集，该数据集包含所有具有文字处理经验的临时员工的姓名。下图显示了 Cert.Temp 数据集的部分输出。

Figure 14.6 Cert.Temp (partial output)

| 观察数 | 地址 | 工作 |
|---|---|---|
| 1 | 65 ELM DR | 文字处理 |
| 2 | 11 SUN DR | 归档行政职责 |
| 3 | 712 HARDWICK STREET | 组织发展专家 |
| 4 | 5372 WHITEBUD ROAD | 簿记 文字处理 |
| 5 | 11 TALYN COURT | 文字处理文书工作 |
| 6 | 101 HYNERIAN DR | 簿记 文字处理 |
| 7 | 11 RYGEL ROAD | 文字处理 |
| 8 | 121 E. MOYA STREET | 文字处理文书工作 |
| 9 | 1905 DOCK STREET | 文字处理 |
| 10 | 1304 CRESCENT AVE | 文字处理 |

要在变量 Job 的值中搜索短语“word processing”的出现，请按如下所示编写 INDEX 函数。请注意，字符串用引号括起来。

```
index(job,'word processing')
```

要创建新数据集，请在子集 IF 语句中包含 INDEX 函数。仅当函数找到字符串并返回大于 0 的值时，才将观察值写入数据集。

```
data work.datapool;
   set cert.temp;
   where index(job,'word processing') > 0;
run;
proc print data=work.datapool;
run;
```

以下是显示具有文字处理经验的临时员工的数据集。该程序处理了 Cert.Temp 数据集中的所有观察值。

## Output 14.13 Work.DataPool (partial output)

| 观察数 | 地址 | 工作 |
|---|---|---|
| 1 | 65 ELM DR | 文字处理 |
| 2 | 5372 WHITEBUD ROAD | 簿记 文字处理 |
| 3 | 11 TALYN COURT | 文字处理文书工作 |
| 4 | 101 HYNERIAN DR | 簿记 文字处理 |
| 5 | 11 RYGEL ROAD | 文字处理 |
| 6 | 121 E. MOYA STREET | 文字处理文书工作 |
| 7 | 1905 DOCK STREET | 文字处理 |
| 8 | 1304 CRESCENT AVE | 文字处理 |

请注意，INDEX 函数区分大小写，因此您搜索的字符串必须与数据集中记录的完全一致。例如，下面所示的 INDEX 函数将找不到任何具有文字处理经验的员工。

```
index(job,'WORD PROCESSING')
```

## Finding a String Regardless of Case

为确保找到字符串的所有出现，您可以将 UPCASE 或 LOWCASE 函数与 INDEX 函数一起使用。UPCASE 和 LOWCASE 函数可让您将变量值转换为大写或小写字母。然后您可以相应地在 INDEX 函数中指定字符串。

```
index(upcase(job),'WORD PROCESSING')
```

```
index(lowcase(job),'word processing')
```

## FIND Function

### Overview of the FIND Function

FIND 函数可让您在指定的字符串中搜索特定的字符子串。

- FIND 函数从左到右搜索字符串，查找子串的第一次出现，并返回子串第一个字符在字符串中的位置。
- 如果在字符串中未找到子串，FIND 函数返回值 0。
- 如果子串有多次出现，FIND 函数仅返回第一次出现的位置。

### Syntax, FIND function:

```
FIND(string,substring<,modifiers><,startpos> )
```

- string 指定要在其中搜索子串的字符常量、变量或表达式。
- substring 是字符常量、变量或表达式，用于指定要在 string 中搜索的字符子串。
- modifiers 是字符常量、变量或表达式，用于指定一个或多个修饰符。
- startpos 是一个整数，指定搜索应开始的位置和搜索方向。startpos 的默认值为 1。

注意：如果 string 或 substring 是字符常量，则必须将其用引号括起来。

### Details

modifiers 参数可让您为函数指定一个或多个修饰符，如下所示。

- 修饰符 i 会导致 FIND 函数在搜索期间忽略字符大小写。如果未指定此修饰符，FIND 将搜索与 substring 中字符大小写相同的字符子串。
- 修饰符 t 会删除 string 和 substring 中的尾随空格。

以下是关于修饰符和常量的几点说明。

- 如果修饰符是常量，请将其用引号括起来。
- 在一组引号中指定多个常量。
- 修饰符值不区分大小写。

如果未指定 startpos，FIND 从字符串开头开始搜索，并从左到右搜索字符串。如果指定了 startpos，startpos 的绝对值确定开始搜索的位置。startpos 的符号确定搜索方向。也就是说，当 startpos 为正时，FIND 从 startpos 向右搜索。当 startpos 为负时，FIND 从 startpos 向左搜索。

## Example: Find Word Processing Jobs in a Data Set

变量 Job 的值均为小写。因此，要在变量 Job 的值中搜索 word processing 的出现，请按如下所示编写 FIND 函数。请注意，字符子串用引号括起来。

```
find(job, 'word processing')
```

要创建新数据集，请在子集 IF 语句中包含 FIND 函数。仅当函数找到字符串并返回大于 0 的值时，才将观察值写入数据集。

```
data work.datapool;
   set cert.temp;
   where find(job, 'word processing') > 0;
   run;
   proc print data=work.datapool;
   run;
```

## Output 14.14 Work.DataPool (partial output)

| 观察数 | 地址 | 工作 |
|---|---|---|
| 1 | 65 ELM DR | 文字处理 |
| 2 | 5372 WHITEBUD ROAD | 簿记 文字处理 |
| 3 | 11 TALYN COURT | 文字处理文书工作 |
| 4 | 101 HYNERIAN DR | 簿记 文字处理 |
| 5 | 11 RYGEL ROAD | 文字处理 |
| 6 | 121 E. MOYA STREET | 文字处理文书工作 |
| 7 | 1905 DOCK STREET | 文字处理 |
| 8 | 1304 CRESCENT AVE | 文字处理 |

## UPCASE Function

UPCASE 函数将字符表达式中的所有字母转换为大写。

### Syntax, UPCASE function:

```
UPCASE(argument)
```

argument 可以是任何 SAS 字符表达式，例如字符变量或常量。

在此示例中，该函数放置在 DATA 步骤的赋值语句中。您可以就地更改变量 Job 的值。

```
data work.upcasejob;
   set cert.temp;
   Job=upcase (Job);
   run;
proc print data=work.upcasejob;
run;
```

新数据集包含转换后的 Job 值。

## Output 14.15 Work.UpcaseJob (partial output)

| 观察数 | 地址 | 工作 |
|---|---|---|
| 1 | 65 ELM DR | WORD PROCESSING |
| 2 | 11 SUN DR | FILING ADMIN. DUTIES |
| 3 | 712 HARDWICK STREET | ORGANIZATIONAL DEV. SPECIALIST |
| 4 | 5372 WHITEBUD ROAD | BOOKKEEPING WORD PROCESSING |
| 5 | 11 TALYN COURT | WORD PROCESSING SEC. WORK |
| 6 | 101 HYNERIAN DR | BOOKKEEPING WORD PROCESSING |
| 7 | 11 RYGEL ROAD | WORD PROCESSING |
| 8 | 121 E. MOYA STREET | WORD PROCESSING SEC. WORK |
| 9 | 1905 DOCK STREET | WORD PROCESSING |
| 10 | 1304 CRESCENT AVE | WORD PROCESSING |

## LOWCASE Function

LOWCASE 函数将字符表达式中的所有字母转换为小写。

### Syntax, LOWCASE function:

```
LOWCASE(argument)
```

argument 可以是任何 SAS 字符表达式，例如字符变量或常量。

在此示例中，该函数将变量 Contact 的值转换为小写字母。

```
data work.lowercasecontact;
   set cert.temp;
   Contact=lowcase(contact);
   run;
   proc print data=work.lowercasecontact;
   run;
```

## Output 14.16 Work.LowercaseContact (partial output)

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_283_0.png)

## PROPCASE Function

PROPCASE 函数将参数中的所有单词转换为标题大小写（即每个单词的首字母大写）。

### Syntax, PROPCASE function:

```
PROPCASE(argument<,delimiter(s)>)
```

- argument 可以是任何 SAS 表达式，例如字符变量或常量。
- delimiter(s) 指定一个或多个用引号括起来的分隔符。默认分隔符为空格、正斜杠、连字符、左括号、句点和制表符。

> 注意：如果指定了 delimiter(s)，则默认分隔符不再生效。

- PROPCASE 函数首先将所有字母转换为小写字母，然后将单词的首字符转换为大写。





单词的第一个字符是字符串的第一个字母，或是默认分隔符列表之后的任何字母。

默认分隔符列表：空格 / — ( . 制表符

> 提示 分隔符可以作为第二个参数指定，而无需使用默认列表。

在此示例中，该函数将名为 Contact 的变量的值转换为适当大小写，并使用默认分隔符。

```
data work.propcasecontact;
   set cert.temp;
   Contact=propcase(contact);
run;
proc print data=work.propcasecontact;
run;
```

DATA 步骤执行后，将创建新的数据集。

## 输出 14.17 Work.PropcaseContact（部分输出）

| 观测数 | 地址 | 联系人 |
|---|---|---|
| 1 | 65 ELM DR | 文字处理器 |
| 2 | 11 SUN DR | 行政助理 |
| 3 | 712 HARDWICK STREET | 顾问 |
| 4 | 5372 WHITEBUD ROAD | 簿记助理 |
| 5 | 11 TALYN COURT | 文字处理器 |
| 6 | 101 HYNERIAN DR | 簿记助理 |
| 7 | 11 RYGEL ROAD | 文字处理器 |
| 8 | 121 E. MOYA STREET | 文字处理器 |
| 9 | 1905 DOCK STREET | 文字处理器 |
| 10 | 1304 CRESCENT AVE | 文字处理器 |

## TRANWRD 函数

### TRANWRD 函数概述

TRANWRD 函数替换或删除字符串中单词的所有出现。被替换的字符可以位于字符串中的任何位置。

### 图 14.7 TRANWRD 函数

target 指定在源中搜索的字符串。

```
NewSentence1=tranwrd(Sentence, 'hard', 'easy');
```

replacement 指定替换 target 的字符串。

### 语法，TRANWRD 函数：

```
TRANWRD(source,target,replacement)
```

- source 指定要翻译的源字符串。
- target 指定 SAS 在 source 中搜索的字符串。
- replacement 指定替换 target 的字符串。

注意：target 和 replacement 可以指定为变量或字符串。如果指定字符串，请务必将字符串用引号（'' 或 ""）括起来。

在 DATA 步骤中，如果 TRANWRD 函数将值返回给先前未分配长度的变量，则该变量的长度设置为 200 字节。为节省存储空间，可以向 DATA 步骤添加 LENGTH 语句并为变量指定适当长度。SAS 在 DATA 步骤中首次遇到新字符变量时设置其长度。请务必将 LENGTH 语句放在包含 TRANWRD 函数的赋值语句之前。

### 示例：使用 TRANWRD 函数原地更新变量

可以使用 TRANWRD 函数原地更新变量。在此示例中，该函数通过将字符串 Monroe 的每个出现更改为 Manson 来更新 Name 的值。

```
name=tranwrd(name,'Monroe','Manson')
```

下面显示了 TRANWRD 函数的另一个示例。在此例中，两个赋值语句使用 TRANWRD 函数将 Miss 或 Mrs. 的所有出现更改为 Ms。

```
data work.after;
   set cert.before;
   name=tranwrd(name,'Miss','Ms.');
   name=tranwrd(name,'Mrs.','Ms.');
run;
proc print data=work.after;
run;
```

将创建新的数据集。TRANWRD 函数将 Miss 或 Mrs. 的所有出现更改为 Ms。

### 图 14.8 TRANWRD 函数的 PROC PRINT 输出

| 观测数 | 姓名 |
|---|---|
| 1 | Ms. Millicent Garrett Fawcett |
| 2 | Ms. Charlotte Despard |
| 3 | Ms. Emmeline Pankhurst |
| 4 | Ms. Sylvia Pankhurst |

## COMPBL 函数

COMPBL 函数通过将两个或多个连续空格的每个出现转换为单个空格，从字符串中删除多个空格。

### 语法，COMPBL 函数：

```
COMPBL(source)
```

- source 指定要压缩的字符常量、变量或表达式。

如果在 COMPBL 函数将值返回给变量之前未为变量分配长度，则该变量的长度设置为第一个参数的长度。

以下 SAS 语句生成这些结果：

| SAS 语句 | 结果 |
|---|---|
| | -----+-----1-----+-----2----- |
| data _null_; string='Hey Diddle Diddle'; String=compbl(string); put string; run; | Hey Diddle Diddle |
| data _null_; string='125 E Main St.'; length address $10; address=compbl(string); put address; run; | 125 E Main |

## COMPRESS 函数

### COMPRESS 函数概述

COMPRESS 函数返回从原始字符串中删除指定字符后的字符串。允许空参数，并将其视为长度为零的字符串。

### 语法，COMPRESS 函数：

```
COMPRESS(source<, characters> <, modifier(s)> )
```

- source 指定从中删除指定字符的字符常量、变量或表达式。
- characters 指定用于初始化字符列表的字符常量、变量或表达式。

默认情况下，此列表中的字符将从 source 参数中删除。如果在第三个参数中指定 K 修饰符，则结果中仅保留此列表中的字符。

注意：可以通过在第三个参数中使用其他修饰符向此列表添加更多字符。将字符的字符串用引号括起来。

- modifier 指定字符常量、变量或表达式，其中每个非空格字符修改 COMPRESS 函数的操作。空格被忽略。

- a 或 A
  将字母字符添加到字符列表中。

- c 或 C
  将控制字符添加到字符列表中。

- d 或 D
  将数字添加到字符列表中。

- f 或 F
  将下划线字符和英文字母添加到字符列表中。

- g 或 G
  将图形字符添加到字符列表中。

- h 或 H
  将水平制表符添加到字符列表中。

- i 或 I
  忽略要保留或删除的字符的大小写。

- k 或 K
  保留列表中的字符，而不是删除它们。

- l 或 L
  将小写字母添加到字符列表中。

- n 或 N
  将数字、下划线字符和英文字母添加到字符列表中。

- o 或 O
  仅处理一次第二个和第三个参数，而不是每次调用 COMPRESS 函数时都处理。在循环中调用 COMPRESS 函数且第二个和第三个参数不变时，可以使用 O 修饰符提高效率。

- p 或 P
  将标点符号添加到字符列表中。

- s 或 S
  将空格字符（空格、水平制表符、垂直制表符、回车、换行和换页）添加到字符列表中。

- t 或 T
  修剪第一个和第二个参数的尾随空格。

- u 或 U
  将大写字母添加到字符列表中。

- w 或 W
  将可打印字符添加到字符列表中。

- x 或 X
  将十六进制字符添加到字符列表中。

提示 如果修饰符是常量，请将其用引号括起来。在一组引号中指定多个常量。修饰符也可以表示为变量或表达式。

根据参数数量，COMPRESS 函数的工作方式如下：

| 参数数量 | 结果 |
|---|---|
| 仅第一个参数，source | 参数中的所有空格均已删除。如果参数完全为空白，则结果是长度为零的字符串。如果将结果分配给固定长度的字符变量，则该变量的值将用空格填充以填满其定义长度。 |
| 第一个和第二个参数，source 和 chars | 第二个参数中出现的所有字符均从结果中删除。 |
| 三个参数，source、chars 和 modifier(s) | K 修饰符（在第三个参数中指定）确定第二个参数中的字符是保留在结果中还是从结果中删除。 |

COMPRESS 函数编译一个要保留或删除的字符列表，包括第二个参数中的字符以及修饰符指定的任何字符类型。例如，D 修饰符指定数字。以下两个函数调用均从结果中删除数字：

```
compress(source, '1234567890');
compress(source, , 'd');
```

要删除数字以及加号或减号，可以使用以下任一函数调用：

```
compress(source, '1234567890+-');
compress(source, '+-', 'd');
```

### 示例：压缩字符串

```
data _null_;
a='A B C D';
b=compress(a);
put b=;
run;
```

### 日志 14.5 SAS 日志

```
b=ABCD
```

### 示例：使用修饰符压缩字符串

以下示例使用 I 修饰符忽略要删除的字符的大小写。

```
data _null_;
x='919-000-000 nc 610-000-000 pa 719-000-000 CO 419-000-000 Oh';
y=compress(x, 'ACHOP', 'i');
```



```
put y=;
run;
```

以下内容打印到 SAS 日志中。

### 日志 14.6 SAS 日志

```
y=919-000-000 610-000-000 719-000-000 419-000-000
```

## 使用函数修改数值

SAS 提供了用于创建或修改数值的其他函数。这些函数包括算术函数、财务函数和概率函数。本书介绍了以下选定的函数。

### CEIL 和 FLOOR 函数

要返回大于或等于参数的整数，请使用这些函数：

- CEIL 函数返回大于或等于参数的最小整数。
- FLOOR 函数返回小于或等于参数的最大整数。

CEIL 和 FLOOR 函数的语法：

```
CEIL(argument)
FLOOR(argument)
```

参数是数值变量、常量或表达式。

如果参数与整数的差在 1E-12 以内，则函数返回该整数。

以下 SAS 语句生成此结果：

表 14.12 CEIL 和 FLOOR 函数

| SAS 语句 | 结果 |
|---|---|
| | CEIL 函数示例 |
| data _null_; | a=3 |
| var1=2.1; | b=-2 |
| var2=-2.1; | |
| a=ceil(var1); | |
| b=ceil(var2); | |
| put "a=" a; | |
| put "b=" b; | |
| run; | |
| data _null_;<br>c=ceil(1+1.e-11);<br>d=ceil(1-1e-11);<br>e=ceil(1+1.e-13);<br>put "c=" c;<br>put "d=" d;<br>put "e=" e;<br>run; | c=2<br>d=0<br>e=1 |
| data _null_;<br>f=ceil(223.456);<br>g=ceil(763);<br>h=ceil(1-223.456);<br>put "f=" f;<br>put "g=" g;<br>put "h=" h;<br>run; | f=224<br>g=763<br>h=-223 |
| FLOOR 函数示例 | |
| data _null_;<br>var1=2.1;<br>var2=-2.1;<br>a=floor(var1);<br>b=floor(var2);<br>put "a=" a;<br>put "b=" b;<br>run; | a=2<br>b=-3 |
| data _null_;<br>c=floor(1+1.e-11);<br>d=floor(-1+1e-11);<br>e=floor(1+1.e-13);<br>put "c=" c;<br>put "d=" d;<br>put "e=" e;<br>run; | c=1<br>d=-1<br>e=1 |
| data _null_;<br>f=floor(223.456);<br>g=floor(763);<br>h=floor(-223.456);<br>put "f=" f;<br>put "g=" g;<br>put "h=" h;<br>run; | f=223<br>g=763<br>h=-224 |

### INT 函数

要返回数值的整数部分，请使用 INT 函数。INT 函数参数的任何小数部分都将被丢弃。

INT 函数的语法：
INT(argument)
参数是数值变量、常量或表达式。

下面显示的两个数据集展示了被 INT 函数截断的值的前后对比。

```
data work.creditx;
set cert.credit;
Transaction=int(transaction);
run;
proc print data=work.creditx;
run;
```

输出 14.18 INT 函数比较

| 观测数 | 账户 | 姓名 | 类型 | 交易 |
|---|---|---|---|---|
| 1 | 1118 | ART CONTUCK | D | 57.69 |
| 2 | 2287 | MICHAEL WINSTONE | D | 145.89 |
| 3 | 6201 | MARY WATERS | C | 45.00 |
| 4 | 7821 | MICHELLE STANTON | A | 304.45 |
| 5 | 6621 | WALTER LUND | C | 234.76 |
| 6 | 1086 | KATHERINE MORRY | A | 64.98 |
| 7 | 0556 | LEE McDONALD | D | 70.82 |
| 8 | 7821 | ELIZABETH WESTIN | C | 188.23 |
| 9 | 0265 | JEFFREY DONALDSON | C | 78.90 |
| 10 | 1010 | MARTIN LYNN | D | 150.55 |

| 观测数 | 账户 | 姓名 | 类型 | 交易 |
|---|---|---|---|---|
| 1 | 1118 | ART CONTUCK | D | 57 |
| 2 | 2287 | MICHAEL WINSTONE | D | 145 |
| 3 | 6201 | MARY WATERS | C | 45 |
| 4 | 7821 | MICHELLE STANTON | A | 304 |
| 5 | 6621 | WALTER LUND | C | 234 |
| 6 | 1086 | KATHERINE MORRY | A | 64 |
| 7 | 0556 | LEE McDONALD | D | 70 |
| 8 | 7821 | ELIZABETH WESTIN | C | 188 |
| 9 | 0265 | JEFFREY DONALDSON | C | 78 |
| 10 | 1010 | MARTIN LYNN | D | 150 |

### ROUND 函数

要将值四舍五入到最接近的指定单位，请使用 ROUND 函数。

ROUND 函数的语法：
ROUND(argument,round-off-unit)

- argument 是数值变量、常量或表达式。
- round-off-unit 是数值且非负。

如果未提供舍入单位，则使用默认值 1，并将参数四舍五入到最接近的整数。下面显示的两个数据集展示了被 ROUND 函数修改的值的前后对比。第一个 ROUND 函数将变量 AccountBalance 四舍五入到最接近的整数。第二个 ROUND 函数将变量 InvoicedAmount 四舍五入到最接近的十分位小数。第三个 ROUND 函数将变量 AmountRemaining 四舍五入到最接近的百分位小数。

```
data work.rounders;
set cert.rounders;
AccountBalance=round(AccountBalance, 1);
InvoicedAmount=round(InvoicedAmount, 0.1);
AmountRemaining=round(AmountRemaining, 0.02);
format AccountBalance InvoicedAmount PaymentReceived AmountRemaining dollar9.2;
run;
proc print data=work.rounders;
run;
```

输出 14.19 ROUND 函数前后对比

数据集 Cert.Rounders，ROUND 函数之前

| 观测数 | 账户 | 账户余额 | 开票金额 | 已收款项 | 剩余金额 |
|---|---|---|---|---|---|
| 1 | 1118 | 6246.34 | 967.84 | 1214.18 | 2214.18 |
| 2 | 2287 | 3687.14 | 607.30 | 4294.44 | 0.00 |
| 3 | 6201 | 1607.93 | 137.41 | 700.00 | 1045.34 |
| 4 | 7821 | 7391.62 | 1069.37 | 5000.00 | 3460.99 |
| 5 | 6621 | 7017.50 | 9334.08 | 8351.58 | 8000.00 |
| 6 | 1086 | 556.36 | 1537.28 | 1300.28 | 793.36 |
| 7 | 2556 | 6388.10 | 3577.82 | 6900.82 | 3065.10 |
| 8 | 7821 | 10872.96 | 3885.08 | 10872.96 | 3885.08 |
| 9 | 5265 | 1057.46 | 637.42 | 1200.00 | 494.88 |
| 10 | 1010 | 6387.13 | 0.00 | 3193.57 | 3193.56 |

数据集 Work.Rounders，ROUND 函数之后

| 观测数 | 账户 | 账户余额 | 开票金额 | 已收款项 | 剩余金额 |
|---|---|---|---|---|---|
| 1 | 1118 | $6,246.00 | $967.80 | $1,214.18 | $2,214.18 |
| 2 | 2287 | $3,687.00 | $607.30 | $4,294.44 | $0.00 |
| 3 | 6201 | $1,608.00 | $137.40 | $700.00 | $1,045.34 |
| 4 | 7821 | $7,392.00 | $1,069.40 | $5,000.00 | $3,461.00 |
| 5 | 6621 | $7,018.00 | $9,334.10 | $8,351.58 | $8,000.00 |
| 6 | 1086 | $556.00 | $1,537.30 | $1,300.28 | $793.36 |
| 7 | 2556 | $6,388.00 | $3,577.80 | $6,900.82 | $3,065.10 |
| 8 | 7821 | $10873.00 | $3,885.10 | $10872.96 | $3,885.08 |
| 9 | 5265 | $1,057.00 | $637.40 | $1,200.00 | $494.88 |
| 10 | 1010 | $6,387.00 | $0.00 | $3,193.57 | $3,193.56 |

### 嵌套 SAS 函数

要编写更高效的程序，可以根据需要嵌套函数。只要用作参数的函数满足参数要求，就可以嵌套任何函数。例如，可以在赋值语句中将 SCAN 函数嵌套在 SUBSTR 函数内，以计算 MiddleInitial 的值：

```
MiddleInitial=substr(scan(name,3),1,1);
```

此嵌套数值函数示例确定 2018 年 6 月 15 日与当前日期之间的年数：

```
Years=intck('year','15jun2018'd,today());
```

## 章节测验

为每个问题选择最佳答案。使用附录中的答案键检查您的答案。

- 1. 在数据集 Cert.Temp 中，PayRate 是字符变量，Hours 是数值变量。运行以下程序时会发生什么？

  ```
  data work.temp;
     set cert.temp;
     salary=payrate*hours;
  run;
  ```

  - a. SAS 将 PayRate 的值转换为数值。未向日志写入消息。
  - b. SAS 将 PayRate 的值转换为数值。向日志写入消息。
  - c. SAS 将 Hours 的值转换为字符值。未向日志写入消息。
  - d. SAS 将 Hours 的值转换为字符值。向日志写入消息。

- 2. 字符变量 Target 的典型值为 123,456。创建变量 TargetNo 时，哪条语句正确地将 Target 的值转换为数值？

  - a. TargetNo=Input (target,comma6.);
  - b. TargetNo=Input (target,comma7.);
  - c. TargetNo=put (target,comma6.);
  - d. TargetNo=put (target,comma7.);

- 3. 数值变量 SiteNum 的典型值为 12.3。创建变量 Location 时，哪条语句正确地将 SiteNum 的值转换为字符值？

  - a. Location=dept||' '||input (sitenum,3.1);
  - b. Location=dept||' '||input (sitenum,4.1);
  - c. Location=dept||' '||put (sitenum,3.1);
  - d. Location=dept||' '||put (sitenum,4.1);

- 4. 变量 Address2 包含诸如 Piscataway, NJ 之类的值。如何将两个字母的州缩写分配给名为 State 的新变量？

  - a. State=scan(address2,2);





```
b. State=scan(address2,13,2);
c. State=substr(address2,2);
d. State=substr(address2,13,2);
```

- 5. 变量 IDCode 包含诸如 123FA 和 321MB 之类的值。第四个字符标识性别。如何将这些字符代码分配给名为 Sex 的新变量？

```
a. Sex=scan(idcode,4);
b. Sex=scan(idcode,4,1);
c. Sex=substr(idcode,4);
d. Sex=substr(idcode,4,1);
```

- 6. 由于 919 区号内的增长，电话交换 555 正在重新分配给 920 区号。数据集 Clients.Piedmont 包含变量 Phone，其中包含格式为 919-555-1234 的电话号码。以下哪个程序正确更改了 Phone 的值？

```
data work.piedmont(drop=areacode exchange);
set cert.piedmont;
Areacode=substr(phone,1,3);
Exchange=substr(phone,5,3);
if areacode='919' and exchange='555'
then scan(phone,1,3)='920';
run;
```

```
data work.piedmont(drop=areacode exchange);
set cert.piedmont;
Areacode=substr(phone,1,3);
Exchange=substr(phone,5,3);
if areacode='919' and exchange='555'
then phone=scan('920',1,3);
run;
```

```
data work.piedmont(drop=areacode exchange);
set cert.piedmont;
Areacode=substr(phone,1,3);
Exchange=substr(phone,5,3);
if areacode='919' and exchange='555'
then substr(phone,1,3)='920';
run;
```

```
data work.piedmont(drop=areacode exchange);
set cert.piedmont;
Areacode=substr(phone,1,3);
Exchange=substr(phone,5,3);
if areacode='919' and exchange='555'
then phone=substr('920',1,3);
run;
```

- 7. 假设您需要通过连接 FirstName（包含名）和 LastName（包含姓）的值来创建变量 FullName。删除名和姓之间多余空格的最佳方法是什么？

```
a. data work.maillist;
set cert.maillist;
length FullName $ 40;
fullname=trim firstname||' '||lastname;
run;
```

```
b. data work.mailist;
   set cert.mailist;
   length FullName $ 40;
   fullname=trim(firstname) || ' ' ||lastname;
   run;
```

```
c. data work.mailist;
   set cert.mailist;
   length FullName $ 40;
   fullname=trim(firstname) || ' ' ||trim(lastname);
   run;
```

```
d. data work.mailist;
   set cert.mailist;
   length FullName $ 40;
   fullname=trim(firstname) || ' ' ||lastname);
   run;
```

- 8. 在数据集 Cert.Bookcase 中，变量 Finish 包含诸如 **白蜡木**、**樱桃木**、**柚木**、**哑光黑** 之类的值。以下哪个选项创建了 Finish 值包含字符串 **黑胡桃木** 的数据子集？对字符串的搜索不区分大小写。

```
a. data work.bookcase;
   set cert.bookcase;
   if index(finish,'walnut') = 0;
   run;
```

```
b. data work.bookcase;
   set cert.bookcase;
   if index(finish,'walnut') > 0;
   run;
```

```
c. data work.bookcase;
   set cert.bookcase;
   if index(lowcase(finish),'walnut') = 0;
   run;
```

```
d. data work.bookcase;
   set cert.bookcase;
   if index(lowcase(finish),'walnut') > 0;
   run;
```

# 第 15 章 生成描述性统计

- MEANS 过程 .................................................... 295
- MEANS 过程有什么作用？ ............................ 295
- MEANS 过程语法 .............................................. 296
- 示例：默认 PROC MEANS 输出 ............................ 296
- 指定描述性统计关键字 .................... 297
- 示例：指定统计关键字 ........................ 299
- 使用 MAXDEC= 选项限制小数位数 ................. 300
- 使用 VAR 语句指定变量 ................ 301
- 使用 CLASS 语句进行分组处理 .................. 301
- 使用 BY 语句进行分组处理 ..................... 302
- 使用 OUTPUT 语句创建汇总数据集 . 304

- FREQ 过程 .................................................... 305
- FREQ 过程有什么作用？ .............................. 305
- FREQ 过程语法 .............................................. 306
- 示例：创建单向频数表（默认） ...... 308
- 使用 TABLES 语句指定变量 ............. 310
- 示例：为单个变量创建单向表 ........ 310
- 示例：确定报表布局 ...................... 311
- 创建双向和 N 向表 ............................... 312
- 示例：创建双向表 .............................. 313
- 示例：创建 N 向表 ............................... 313
- 使用 LIST 选项创建表 ......................... 314
- 示例：使用 LIST 选项 ................................ 315
- 示例：使用 CROSSLIST 选项 ......................... 315
- 抑制表信息 ................................... 317
- 示例：抑制百分比 .............................. 318

- 章节测验 .................................................... 319

## MEANS 过程

### MEANS 过程有什么作用？

MEANS 过程提供数据汇总工具，用于计算所有观测值和观测值组中变量的描述性统计量。例如，PROC MEANS 执行以下操作：

- 基于矩计算描述性统计量
  - 估计分位数（包括中位数）
  - 计算均值的置信限
  - 识别极端值
  - 执行 t 检验

默认情况下，PROC MEANS 显示输出。

## MEANS 过程语法

MEANS 过程可以包含许多用于指定统计量的语句和选项。

```
Syntax, MEANS procedure:
PROC MEANS <DATA=SAS-data-set>
<statistic-keyword(s)> </option(s)>;
```

- RUN:
  - SAS-data-set 是要分析的数据集的名称。
  - statistic-keyword(s) 指定要计算的统计量。
  - option(s) 控制输出的内容、分析和外观。

## 示例：默认 PROC MEANS 输出

在最简单的形式中，PROC MEANS 打印数据集中每个数值变量的 n 计数（非缺失值的数量）、均值、标准差以及最小值和最大值。

```
proc means data=cert.survey;
run;
```

## 输出 15.1 Cert.Survey 的 PROC MEANS 输出

### MEANS 过程

| 变量 | N | 均值 | 标准差 | 最小值 | 最大值 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Item1 | 4 | 3.7500000 | 1.2583057 | 2.0000000 | 5.0000000 |
| Item2 | 4 | 3.0000000 | 1.6329932 | 1.0000000 | 5.0000000 |
| Item3 | 4 | 4.2500000 | 0.5000000 | 4.0000000 | 5.0000000 |
| Item4 | 4 | 3.5000000 | 1.2909944 | 2.0000000 | 5.0000000 |
| Item5 | 4 | 3.0000000 | 1.6329932 | 1.0000000 | 5.0000000 |
| Item6 | 4 | 3.7500000 | 1.2583057 | 2.0000000 | 5.0000000 |
| Item7 | 4 | 3.0000000 | 1.8257419 | 1.0000000 | 5.0000000 |
| Item8 | 4 | 2.7500000 | 1.5000000 | 1.0000000 | 4.0000000 |
| Item9 | 4 | 3.0000000 | 1.4142136 | 2.0000000 | 5.0000000 |
| Item10 | 4 | 3.2500000 | 1.2583057 | 2.0000000 | 5.0000000 |
| Item11 | 4 | 3.0000000 | 1.8257419 | 1.0000000 | 5.0000000 |
| Item12 | 4 | 2.7500000 | 0.5000000 | 2.0000000 | 3.0000000 |
| Item13 | 4 | 2.7500000 | 1.5000000 | 1.0000000 | 4.0000000 |
| Item14 | 4 | 3.0000000 | 1.4142136 | 2.0000000 | 5.0000000 |
| Item15 | 4 | 3.0000000 | 1.6329932 | 1.0000000 | 5.0000000 |
| Item16 | 4 | 2.5000000 | 1.9148542 | 1.0000000 | 5.0000000 |
| Item17 | 4 | 3.0000000 | 1.1547005 | 2.0000000 | 4.0000000 |
| Item18 | 4 | 3.2500000 | 1.2583057 | 2.0000000 | 5.0000000 |

## 指定描述性统计关键字

MEANS 过程中的默认统计量是数据集中每个数值变量的 n 计数（非缺失值的数量）、均值、标准差以及最小值和最大值。但是，您可能需要计算其他统计量，例如值的中位数或范围。在 PROC MEANS 语句中使用统计关键字选项，以指定要在输出中显示的一个或多个统计量。

以下是 PROC 语句中可用的关键字：

## 表 15.1 描述性统计关键字

| 关键字 | 描述 |
| :--- | :--- |
| CLM | 均值的双侧置信限。 |
| CSS | 关于均值校正的平方和。 |
| CV | 变异系数（百分比）。 |
| KURTOSIS (KURT) | 衡量尾部的厚度。 |
| LCLM | 均值下方的单侧置信限。 |
| MAX | 最大值。 |
| MEAN | 所有值的算术平均值或平均数。 |
| MIN | 最小值。 |





| 关键字 | 描述 |
|---|---|
| MODE | 出现频率最高的值。 |
| N | 具有非缺失值的观测值数量。 |
| NMISS | 具有缺失值的观测值数量。 |
| RANGE | 计算为最大值与最小值之差。 |
| SKEWNESS | SKEW | 衡量偏差在一个方向上比另一个方向更大的趋势。 |
| STDDEV | STD | 是标准差 s，计算为方差的平方根。 |
| STDERR | STDMEAN | 均值的标准误。 |
| SUM | 求和 |
| SUMWGT | 权重之和。 |
| UCLM | 均值以上的单侧置信限 |
| USS | 未校正平方和的值。 |
| VAR | 方差。 |

## 表 15.2 分位数统计关键字

| 关键字 | 描述 |
|---|---|
| MEDIAN | P50 | 中间值或第 50 个百分位数。 |
| P1 | 第 1 个百分位数。 |
| P5 | 第 5 个百分位数。 |
| P10 | 第 10 个百分位数。 |
| Q1 | P25 | 下四分位数或第 25 个百分位数。 |
| Q3 | P75 | 上四分位数或第 75 个百分位数。 |
| P90 | 第 90 个百分位数。 |
| P95 | 第 95 个百分位数。 |
| P99 | 第 99 个百分位数。 |
| QRANGE | 四分位距计算为上四分位数与下四分位数之差，Q3 - Q1。 |

## 表 15.3 假设检验关键字

| 关键字 | 描述 |
|---|---|
| PROBT | PRT | 学生 t 统计量 T 的双侧 p 值，自由度为 n - 1。此值是在原假设下，获得比本样本中观察到的 T 更极端的值的概率。 |
| T | 学生 t 统计量，用于检验总体均值等于 $\mu_0$ 的原假设，计算公式为 $\frac{\bar{X} - \mu_0}{s / \sqrt{n}}$ |

## 示例：指定统计关键字

要确定 Cert.Survey 数值的中位数和范围，请将 MEDIAN 和 RANGE 关键字作为选项添加。

```
proc means data=cert.survey median range;
run;
```

## 输出 15.2 PROC MEANS 输出 Cert.Survey 仅显示中位数和范围

| 变量 | 中位数 | 范围 |
|---|---|---|
| Item1 | 4.0000000 | 3.0000000 |
| Item2 | 3.0000000 | 4.0000000 |
| Item3 | 4.0000000 | 1.0000000 |
| Item4 | 3.5000000 | 3.0000000 |
| Item5 | 3.0000000 | 4.0000000 |
| Item6 | 4.0000000 | 3.0000000 |
| Item7 | 3.0000000 | 4.0000000 |
| Item8 | 3.0000000 | 3.0000000 |
| Item9 | 2.5000000 | 3.0000000 |
| Item10 | 3.0000000 | 3.0000000 |
| Item11 | 3.0000000 | 4.0000000 |
| Item12 | 3.0000000 | 1.0000000 |
| Item13 | 3.0000000 | 3.0000000 |
| Item14 | 2.5000000 | 3.0000000 |
| Item15 | 3.0000000 | 4.0000000 |
| Item16 | 2.0000000 | 4.0000000 |
| Item17 | 3.0000000 | 2.0000000 |
| Item18 | 3.0000000 | 3.0000000 |

## 使用 MAXDEC= 选项限制小数位数

默认情况下，PROC MEANS 使用 BESTw. 格式在报告中显示数值。

当没有格式说明时，SAS 会根据可用字段宽度选择能提供值最多信息的格式。有时，这会导致不必要的小数位数，使输出难以阅读。要限制小数位数，请在 PROC MEANS 语句中使用 MAXDEC= 选项，并将其设置为您偏好的长度。

语法，带有 MAXDEC= 选项的 PROC MEANS 语句：

```
PROC MEANS <DATA=SAS-data-set>
<statistic-keyword(s)> MAXDEC=n;
```

n 指定小数位数的最大值。

```
proc means data=cert.diabetes min max maxdec=0;
run;
```

## 输出 15.3 带有 MAXDEC= 选项的 PROC MEANS 输出 Cert.Diabetes

| 变量 | 最小值 | 最大值 |
|---|---|---|
| ID | 1128 | 9723 |
| Age | 15 | 63 |
| Height | 61 | 75 |
| Weight | 102 | 240 |
| Pulse | 65 | 100 |
| FastGluc | 152 | 568 |
| PostGluc | 206 | 625 |

## 使用 VAR 语句指定变量

默认情况下，MEANS 过程会为数据集中的每个数值变量生成统计量。但通常只关注少数几个变量，尤其是当数据集很大时。排除某些类型的变量也是合理的。例如，数值标识符变量 ID 的值不太可能产生有用的统计量。

要指定 PROC MEANS 分析的变量，请添加 VAR 语句并列出变量名。

语法，VAR 语句：

```
VAR variable(s);
```

variable(s) 列出要计算统计量的数值变量。

```
proc means data=cert.diabetes min max maxdec=0;
var age height weight;
run;
```

## 输出 15.4 在 PROC MEANS 输出 Cert.Diabetes 中指定变量

| 变量 | 最小值 | 最大值 |
|---|---|---|
| Age | 15 | 63 |
| Height | 61 | 75 |
| Weight | 102 | 240 |

除了单独列出变量外，还可以使用编号范围的变量。

```
proc means data=cert.survey mean stderr maxdec=2;
var item1-item5;
run;
```

## 输出 15.5 带有变量范围的 PROC MEANS 输出 Cert.Survey

| 变量 | 均值 | 标准误 |
|---|---|---|
| Item1 | 3.75 | 0.63 |
| Item2 | 3.00 | 0.82 |
| Item3 | 4.25 | 0.25 |
| Item4 | 3.50 | 0.65 |
| Item5 | 3.00 | 0.82 |

## 使用 CLASS 语句进行分组处理

您通常希望针对观测值组而不是整个数据集获取统计量。例如，按地区分组的普查数字比作为全国总数来查看更有用。要对分组观测值生成单独的分析，请向 MEANS 过程添加 CLASS 语句。

语法，CLASS 语句：

```
CLASS variable(s);
```

variable(s) 指定用于分组处理的类别变量。

CLASS 变量用于对数据进行分类。CLASS 变量可以是字符型或数值型，但应包含有限数量的离散值，以表示有意义的分组。如果使用了 CLASS 语句，则会计算 N Obs 统计量。N Obs 统计量基于 CLASS 变量，如下面的输出所示。

下面所示程序的输出按 Survive 和 Sex 变量的值分组。CLASS 语句中变量的顺序决定了它们在输出表中的顺序。

```
proc means data=cert.heart maxdec=1;
var arterial heart cardiac urinary;
class survive sex;
run;
```

## 输出 15.6 按变量值分组的 PROC MEANS 输出

| Survive | Sex | 观测数 | 变量 | N | 均值 | 标准差 | 最小值 | 最大值 |
|---|---|---|---|---|---|---|---|---|
| DIED | 1 | 4 | Arterial | 4 | 92.5 | 10.5 | 83.0 | 103.0 |
| | | | Heart | 4 | 111.0 | 53.4 | 54.0 | 183.0 |
| | | | Cardiac | 4 | 176.8 | 75.2 | 95.0 | 260.0 |
| | | | Urinary | 4 | 98.0 | 186.1 | 0.0 | 377.0 |
| | 2 | 6 | Arterial | 6 | 94.2 | 27.3 | 72.0 | 145.0 |
| | | | Heart | 6 | 103.7 | 16.7 | 81.0 | 130.0 |
| | | | Cardiac | 6 | 318.3 | 102.6 | 156.0 | 424.0 |
| | | | Urinary | 6 | 100.3 | 155.7 | 0.0 | 405.0 |
| SURV | 1 | 5 | Arterial | 5 | 77.2 | 12.2 | 61.0 | 88.0 |
| | | | Heart | 5 | 109.0 | 32.0 | 77.0 | 149.0 |
| | | | Cardiac | 5 | 298.0 | 139.8 | 66.0 | 410.0 |
| | | | Urinary | 5 | 100.8 | 60.2 | 44.0 | 200.0 |
| | 2 | 5 | Arterial | 5 | 78.8 | 6.8 | 72.0 | 87.0 |
| | | | Heart | 5 | 100.0 | 13.4 | 84.0 | 111.0 |
| | | | Cardiac | 5 | 330.2 | 87.0 | 256.0 | 471.0 |
| | | | Urinary | 5 | 111.2 | 152.4 | 12.0 | 377.0 |

## 使用 BY 语句进行分组处理

与 CLASS 语句类似，BY 语句指定用于对观测值进行分类的变量。

语法，BY 语句：

```
BY variable(s);
```

variable(s) 指定用于分组处理的类别变量。

但是 BY 和 CLASS 在两个关键方面有所不同：

- 与 CLASS 处理不同，BY 组处理要求您的数据已按 BY 变量的顺序排序或索引。除非数据集观测值已排序，否则在将 PROC MEANS 与任何 BY 组一起使用之前，必须先运行 SORT 过程。

**注意：**

如果您不使用 OUT= 选项指定输出数据集，PROC SORT 将用新排序的观测值覆盖初始数据集。

BY 组结果的布局与 CLASS 组结果的布局不同。请注意，下面程序中的 BY 语句创建了四个小表；CLASS 语句将生成一个大表。

```
proc sort data=cert.heart out=work.heartsort;
   by survive sex;
run;
proc means data=work.heartsort maxdec=1;
   var arterial heart cardiac urinary;
   by survive sex;
run;
```

## 图 15.1 PROC MEANS 创建的 BY 组

### Survive=DIED Sex=1

| 变量 | N | 均值 | 标准差 | 最小值 | 最大值 |
|---|---|---|---|---|---|
| Arterial | 4 | 92.5 | 10.5 | 83.0 | 103.0 |
| Heart | 4 | 111.0 | 53.4 | 54.0 | 183.0 |
| Cardiac | 4 | 176.8 | 75.2 | 95.0 | 260.0 |
| Urinary | 4 | 98.0 | 186.1 | 0.0 | 377.0 |

### Survive=DIED Sex=2

| 变量 | N | 均值 | 标准差 | 最小值 | 最大值 |
|---|---|---|---|---|---|
| Arterial | 6 | 94.2 | 27.3 | 72.0 | 145.0 |
| Heart | 6 | 103.7 | 16.7 | 81.0 | 130.0 |
| Cardiac | 6 | 318.3 | 102.6 | 156.0 | 424.0 |
| Urinary | 6 | 100.3 | 155.7 | 0.0 | 405.0 |

### Survive=SURV Sex=1

| 变量 | N | 均值 | 标准差 | 最小值 | 最大值 |
|---|---|---|---|---|---|
| Arterial | 5 | 77.2 | 12.2 | 61.0 | 88.0 |
| Heart | 5 | 109.0 | 32.0 | 77.0 | 149.0 |
| Cardiac | 5 | 298.0 | 139.8 | 66.0 | 410.0 |
| Urinary | 5 | 100.8 | 60.2 | 44.0 | 200.0 |

### Survive=SURV Sex=2

| 变量 | N | 均值 | 标准差 | 最小值 | 最大值 |
|---|---|---|---|---|---|
| Arterial | 5 | 78.8 | 6.8 | 72.0 | 87.0 |
| Heart | 5 | 100.0 | 13.4 | 84.0 | 111.0 |
| Cardiac | 5 | 330.2 | 87.0 | 256.0 | 471.0 |
| Urinary | 5 | 111.2 | 152.4 | 12.0 | 377.0 |





> CLASS 语句比 BY 语句更易于使用，因为它不需要排序步骤。但是，当您的类别可能包含许多级别时，BY 组处理可能更高效。

## 使用 OUTPUT 语句创建汇总数据集

要将汇总统计量写入新数据集，请在 MEANS 过程中使用 OUTPUT 语句。

### OUTPUT 语句语法：

```
OUTPUT OUT=SAS-data-set statistic=variable(s);
```

- OUT= 指定输出数据集的名称。
- statistic= 指定要存储在输出数据集中的统计量。
- variable(s) 指定要创建的变量名称。这些变量表示 VAR 语句中列出的分析变量的统计量。

提示：您可以使用多个 OUTPUT 语句来创建多个 OUT= 数据集。

OUTPUT 语句将统计量写入新的 SAS 数据集。默认情况下，所有数值变量或 VAR 语句中指定的变量都会生成默认汇总统计量。要指定在新 SAS 数据集中生成的特定统计量，请在 OUTPUT 语句中指定 output-statistic-specification=variable-name。

以下示例创建 PROC MEANS 报告。

```
proc means data=cert.diabetes;
   var age height weight;       /* ** 41 ** */
   class sex;                   /* ** 42 ** */
   output out=work.diabetes_by_gender   /* ** 43 ** */
      mean=AvgAge AvgHeight AvgWeight
      min=MinAge MinHeight MinWeight;
run;
proc print data=work.diabetes_by_gender noobs;   /* ** 44 ** */
   title 'Diabetes Results by Gender';
run;
```

- 1. 指定分析变量。VAR 语句指定 PROC MEANS 对 Age、Height 和 Weight 变量计算默认统计量。
- 2. 指定分析的子组。CLASS 语句按 Sex 的值分隔分析。
- 3. 指定输出数据集选项。OUTPUT 语句创建 Work.Diabetes_By_Gender 数据集，并将均值写入新变量 AvgAge、AvgHeight 和 AvgWeight。该语句还将最小值写入新变量 MinAge、MinHeight 和 MinWeight。
- 4. 打印输出数据集 Work.Diabetes_By_Gender。NOBS 选项禁止显示观察编号。

以下输出来自 MEANS 过程的 Cert.Diabetes。

## 输出 15.7 Cert.Diabetes 的 PROC MEANS 输出

| 性别 | 观察数 | 变量 | N | 均值 | 标准差 | 最小值 | 最大值 |
|---|---|---|---|---|---|---|---|
| F | 11 | Age | 11 | 48.9090909 | 13.3075508 | 16.0000000 | 63.0000000 |
| | | Height | 11 | 63.9090909 | 2.1191765 | 61.0000000 | 68.0000000 |
| | | Weight | 11 | 150.4545455 | 18.4464828 | 102.0000000 | 168.0000000 |
| M | 9 | Age | 9 | 44.0000000 | 12.3895117 | 15.0000000 | 54.0000000 |
| | | Height | 9 | 70.6666667 | 2.6457513 | 66.0000000 | 75.0000000 |
| | | Weight | 9 | 204.2222222 | 30.2893454 | 140.0000000 | 240.0000000 |

除您指定的变量外，PROC MEANS 还将以下变量添加到输出集中。

_FREQ_
包含给定输出级别所代表的观察数量。

_STAT_
如果您省略统计量关键字，则包含默认统计量的名称。

_TYPE_
包含关于类变量的信息。默认情况下，_TYPE_ 是数值变量。如果在 PROC 语句中指定 CHARTYPE，则 _TYPE_ 是字符变量。当使用超过 32 个类变量时，_TYPE_ 自动为字符变量。

以下输出来自 PRINT 过程的 Work.Diabetes_By_Gender。

## 输出 15.8 Work.Diabetes_By_Gender 的 PROC PRINT 输出

### 按性别划分的糖尿病结果

| 性别 | TYPE_ | FREQ_ | AvgAge | AvgHeight | AvgWeight | MinAge | MinHeight | MinWeight |
|---|---|---|---|---|---|---|---|---|
| | 0 | 20 | 46.7000 | 66.9500 | 174.650 | 15 | 61 | 102 |
| F | 1 | 11 | 48.9091 | 63.9091 | 150.455 | 16 | 61 | 102 |
| M | 1 | 9 | 44.0000 | 70.6667 | 204.222 | 15 | 66 | 140 |

提示：您可以在 PROC MEANS 语句中使用 NOPRINT 选项来禁止默认报告。

## FREQ 过程

### FREQ 过程有什么作用？

PROC FREQ 是一种用于提供 SAS 数据集描述性统计量的过程。该过程创建单向、双向和 n 向频数表。它还通过报告变量值的分布来描述数据。FREQ 过程创建交叉表，以通过显示每个变量值组合的观察数量来汇总两个或多个分类值的数据。

提示：最佳实践是将 TABLES 语句与 PROC FREQ 一起使用。

## FREQ 过程语法

FREQ 过程可以包含许多用于控制频数输出的语句和选项。

```
Syntax, FREQ procedure:
PROC FREQ <options>;
RUN;
```

以下表格列出了 PROC FREQ 语句中可用的选项。

### 表 15.4 PROC FREQ 语句选项

| 选项 | 描述 |
| :--- | :--- |
| COMPRESS | 如果有足够空间开始表格，则在与前一张单向表相同的页面上开始显示下一张单向频数表。默认情况下，仅当整个表格适合当前页面时，下一张单向表才开始在当前页面上。注意：COMPRESS 选项与 PAGE 选项不兼容。 |
| DATA=SAS-data-set | 为 PROC FREQ 要分析的 SAS 数据集命名。如果省略 DATA= 选项，则过程使用最近创建的 SAS 数据集。 |
| FORMCHAR(1,2,7)='formchar-string' | 定义用于构建交叉表显示单元格轮廓和分隔符的字符。formchar-string 应为三个字符长。这些字符用于绘制垂直分隔符（位置 1）、水平分隔符（位置 2）和垂直-水平交点（位置 7）。如果未指定 FORMCHAR= 选项，PROC FREQ 默认使用 `FORMCHAR(1,2,7)='|-+|'`。位置 1 默认值：`|` 这些字符用于绘制垂直分隔符。位置 2 默认值：- 这些字符用于绘制水平分隔符。位置 7 默认值：+ 这些字符用于绘制垂直和水平分隔符的交点。为 formchar-string 指定全空格会生成没有轮廓或分隔符的交叉表——例如，`FORMCHAR(1,2,7)=' '`。您可以在 formchar-string 中使用任何字符，包括十六进制字符。如果使用十六进制字符，必须在右引号后加上 x。 |
| NLEVELS | 显示“变量级别数”表，该表提供 TABLES 语句中每个变量的级别数量。 |
| NOPRINT | 禁止显示所有输出。当您只想创建输出数据集时，可以使用 NOPRINT 选项。 |
| `<ORDER=DATA | FORMATTED | FREQ | INTERNAL>=` | 指定在 TABLES 语句中请求的频数表和交叉表中变量级别的顺序。
ORDER= 选项可以采用以下值：
DATA
输入数据集中的出现顺序
FORMATTED
外部格式化值，但没有显式格式的数值变量除外，这些变量按其未格式化（内部）值排序
FREQ
按频数计数降序排列；观察数最多的级别在顺序中排在前面
INTERNAL
未格式化值
注意：ORDER= 选项不适用于缺失值，缺失值始终排在前面。 |
| PAGE | 每页仅显示一个表。否则，PROC FREQ 会在空间允许的情况下每页显示多个表。
注意：PAGE 选项与 COMPRESS 选项不兼容。 |

## 示例：创建单向频数表（默认）

默认情况下，FREQ 过程创建一个单向表，该表包含输入数据集中每个变量的每个值的频数、百分比、累积频数和累积百分比。在以下示例中，FREQ 过程为每个变量创建交叉表。

```
proc freq data=cert.usa;
run;
```

## 输出 15.9 Cert.Usa 的 PROC FREQ 输出

| 部门 | 频数 | 百分比 | 累积频数 | 累积百分比 |
| :--- | :--- | :--- | :--- | :--- |
| ADM10 | 5 | 33.33 | 5 | 33.33 |
| ADM20 | 4 | 26.67 | 9 | 60.00 |
| ADM30 | 2 | 13.33 | 11 | 73.33 |
| CAM10 | 3 | 20.00 | 14 | 93.33 |
| CAM20 | 1 | 6.67 | 15 | 100.00 |





| 工资类别 | 频数 | 百分比 | 累计频数 | 累计百分比 |
|---|---|---|---|---|
| H | 1 | 6.67 | 1 | 6.67 |
| S | 14 | 93.33 | 15 | 100.00 |

| 工资率 | 频数 | 百分比 | 累计频数 | 累计百分比 |
|---|---|---|---|---|
| 13.65 | 1 | 6.67 | 1 | 6.67 |
| 1572.5 | 1 | 6.67 | 2 | 13.33 |
| 1813.3 | 1 | 6.67 | 3 | 20.00 |
| 2960 | 1 | 6.67 | 4 | 26.67 |
| 3392.5 | 1 | 6.67 | 5 | 33.33 |
| 3420 | 1 | 6.67 | 6 | 40.00 |
| 3819.2 | 1 | 6.67 | 7 | 46.67 |
| 4045.8 | 1 | 6.67 | 8 | 53.33 |
| 4480.5 | 1 | 6.67 | 9 | 60.00 |
| 4522.5 | 1 | 6.67 | 10 | 66.67 |
| 5260 | 1 | 6.67 | 11 | 73.33 |
| 5910.8 | 1 | 6.67 | 12 | 80.00 |
| 6855.9 | 1 | 6.67 | 13 | 86.67 |
| 6862.5 | 1 | 6.67 | 14 | 93.33 |
| 9073.8 | 1 | 6.67 | 15 | 100.00 |

| 经理 | 频数 | 百分比 | 累计频数 | 累计百分比 |
|---|---|---|---|---|
| Coxe | 5 | 33.33 | 5 | 33.33 |
| Delgado | 5 | 33.33 | 10 | 66.67 |
| Overby | 5 | 33.33 | 15 | 100.00 |

| 作业类型 | 频数 | 百分比 | 累计频数 | 累计百分比 |
|---|---|---|---|---|
| 1 | 1 | 6.67 | 1 | 6.67 |
| 3 | 1 | 6.67 | 2 | 13.33 |
| 5 | 1 | 6.67 | 3 | 20.00 |
| 10 | 1 | 6.67 | 4 | 26.67 |
| 20 | 2 | 13.33 | 6 | 40.00 |
| 50 | 2 | 13.33 | 8 | 53.33 |
| 240 | 4 | 26.67 | 12 | 80.00 |
| 420 | 2 | 13.33 | 14 | 93.33 |
| 440 | 1 | 6.67 | 15 | 100.00 |

## 使用 TABLES 语句指定变量

默认情况下，FREQ 过程会为数据集中的每个变量创建频数表。但这并不总是您想要的。具有连续数值（例如 Date/Time）的变量可能会生成冗长且无意义的表。同样，每个观测值都具有唯一值（例如 FullName）的变量不适合 PROC FREQ 处理。频数分布最适合用于值为类别且其值更适合通过计数而非平均值来汇总的变量。

要指定由 FREQ 过程处理的变量，请包含 TABLES 语句。

```
Syntax, TABLES statement:
TABLES variable(s);
variable(s) lists the variables to include.
```

## 示例：为单个变量创建单向表

TABLES 语句告诉 SAS 您想要创建的特定频数表。以下示例仅为 TABLES 语句中指定的变量 Sex 创建一个频数表。其他变量被抑制。

```
proc freq data=cert.diabetes;
   tables sex;
run;
```

## 输出 15.10 变量 Sex 的单向表

| 性别 | 频数 | 百分比 | 累计频数 | 累计百分比 |
|---|---|---|---|---|
| F | 11 | 55.00 | 11 | 55.00 |
| M | 9 | 45.00 | 20 | 100.00 |

## 示例：确定报告布局

变量在 TABLES 语句中出现的顺序决定了它们在 PROC FREQ 报告中列出的顺序。

考虑 SAS 数据集 Cert.Loans。变量 Rate 和 Months 是类别变量，因此它们是频数表的最佳选择。

```
proc freq data=cert.loans;
   tables rate months;
run;
```

## 输出 15.11 Rate 和 Months 的频数表

| 费率 | 频数 | 百分比 | 累计频数 | 累计百分比 |
|---|---|---|---|---|
| 9.50% | 2 | 22.22 | 2 | 22.22 |
| 9.75% | 1 | 11.11 | 3 | 33.33 |
| 10.00% | 2 | 22.22 | 5 | 55.56 |
| 10.50% | 4 | 44.44 | 9 | 100.00 |

| 月数 | 频数 | 百分比 | 累计频数 | 累计百分比 |
|---|---|---|---|---|
| 12 | 1 | 11.11 | 1 | 11.11 |
| 24 | 1 | 11.11 | 2 | 22.22 |
| 36 | 1 | 11.11 | 3 | 33.33 |
| 48 | 1 | 11.11 | 4 | 44.44 |
| 60 | 2 | 22.22 | 6 | 66.67 |
| 360 | 3 | 33.33 | 9 | 100.00 |

除了单独列出变量外，您还可以使用编号的变量范围。

```
proc freq data=cert.survey;
   tables item1-item3;
run;
```

## 输出 15.12 项目1–项目3 的频数表

| 项目1 | 频数 | 百分比 | 累计频数 | 累计百分比 |
|---|---|---|---|---|
| 2 | 1 | 25.00 | 1 | 25.00 |
| 4 | 2 | 50.00 | 3 | 75.00 |
| 5 | 1 | 25.00 | 4 | 100.00 |

| 项目2 | 频数 | 百分比 | 累计频数 | 累计百分比 |
|---|---|---|---|---|
| 1 | 1 | 25.00 | 1 | 25.00 |
| 3 | 2 | 50.00 | 3 | 75.00 |
| 5 | 1 | 25.00 | 4 | 100.00 |

| 项目3 | 频数 | 百分比 | 累计频数 | 累计百分比 |
|---|---|---|---|---|
| 4 | 3 | 75.00 | 3 | 75.00 |
| 5 | 1 | 25.00 | 4 | 100.00 |

要在单向频数表和列表输出中抑制累计频数和累计百分比的显示，请在 TABLES 语句中添加 NOCUM 选项。语法如下：
TABLES variable(s) / NOCUM;

## 创建双向表和 N 向表

最简单的交叉表是双向表。要在 PROC FREQ 步骤的 TABLES 语句中使用星号 (*) 连接变量来创建双向表或 n 向表。对于双向表，将创建一个表。对于 n 向表，将生成一系列表，每个变量级别对应一个表。

Syntax, TABLES statement for crosstabulation:

```
TABLES variable-1 * variable-2 <* ... *variable-n>;
```

以下是双向表的选项：

- variable-1 指定表行。
- variable-2 指定表列。

提示：您可以在单个多向表请求中包含最多 50 个变量。

指定交叉表时，PROC FREQ 生成的表格中单元格包含以下频数：

- 单元格频数
- 单元格占总频数的百分比
- 单元格占行频数的百分比
- 单元格占列频数的百分比

## 示例：创建双向表

在以下示例中，您可以创建一个双向表，以查看变量 Sex 的每个值对应的空腹血糖水平频数。

```
proc freq data=cert.diabetes;
tables sex*fastgluc;
run;
```

## 输出 15.13 双向表输出 Cert.Diabetes

| 频数 百分比 行百分比 列百分比 | 性别 | 152 | 155 | 156 | 166 | 177 | 193 | ... | 447 | 486 | 492 | 568 | 总计 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| F | 1 | 1 | 0 | 1 | 1 | 1 | ... | 0 | 0 | 0 | 1 | 11 |
| | 5.00 | 5.00 | 0.00 | 5.00 | 5.00 | 5.00 | ... | 0.00 | 0.00 | 0.00 | 5.00 | 55.00 |
| | 9.09 | 9.09 | 0.00 | 9.09 | 9.09 | 9.09 | ... | 0.00 | 0.00 | 0.00 | 9.09 | |
| | 100.00 | 100.00 | 0.00 | 100.00 | 100.00 | 100.00 | ... | 0.00 | 0.00 | 0.00 | 100.00 | |
| M | 0 | 0 | 1 | 0 | 0 | 0 | ... | 1 | 1 | 1 | 0 | 9 |
| | 0.00 | 0.00 | 5.00 | 0.00 | 0.00 | 0.00 | ... | 5.00 | 5.00 | 5.00 | 0.00 | 45.00 |
| | 0.00 | 0.00 | 11.11 | 0.00 | 0.00 | 0.00 | ... | 11.11 | 11.11 | 11.11 | 0.00 | |
| | 0.00 | 0.00 | 100.00 | 0.00 | 0.00 | 0.00 | ... | 100.00 | 100.00 | 100.00 | 0.00 | |
| 总计 | 1 | 1 | 1 | 1 | 1 | 1 | ... | 1 | 1 | 1 | 1 | 20 |
| | 5.00 | 5.00 | 5.00 | 5.00 | 5.00 | 5.00 | ... | 5.00 | 5.00 | 5.00 | 5.00 | 100.00 |

请注意，第一个变量 Sex 构成表格行，第二个变量 FastGluc 构成表格列。反转 TABLES 语句中变量的顺序会反转它们在表格中的位置。另请注意，统计信息列在图例框中。

## 示例：创建 N 向表

以下示例创建一系列双向表，其他变量的每个级别对应一个表。变量 WhiteCells 和 AG 是由变量 Survived 交叉表的行和列。

```
proc format;
value Survive 0='Dead'
             1='Alive';
run;
proc freq data=cert.leukemia;
tables Survived*AG*WhiteCells;
format Survived survive.;
run;
```

## 输出 15.14 N 向表

| AG | 750 | 1500 | 2300 | 2600 | 3000 | 31000 | 32000 | 35000 | 52000 | 79000 | 1000000 | 总计 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 缺失 | 0 0.00 0.00 0.00 | 1 0.56 8.33 100.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 1 5.56 8.33 100.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 1 5.56 8.33 33.33 | 12 66.67 |
| 存在 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 1 5.56 16.67 100.00 | 1 5.56 16.67 100.00 | 0 0.00 0.00 0.00 | 2 11.11 33.33 66.67 | 6 33.33 |
| 总计 | 0 0.00 0.00 0.00 | 1 5.56 0.00 0.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 1 5.56 0.00 0.00 | 0 0.00 0.00 0.00 | 1 5.56 0.00 0.00 | 1 5.56 0.00 0.00 | 0 0.00 0.00 0.00 | 3 16.67 16.67 100.00 | 18 100.00 |

| AG | 750 | 1500 | 2300 | 2600 | 3000 | 31000 | 32000 | 35000 | 52000 | 79000 | 1000000 | 总计 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 缺失 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 1 6.67 25.00 100.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 1 6.67 25.00 50.00 | 1 6.67 25.00 50.00 | 4 26.67 |
| 存在 | 1 6.67 9.09 100.00 | 0 0.00 0.00 0.00 | 1 6.67 9.09 100.00 | 1 6.67 9.09 100.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 1 6.67 9.09 100.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 1 6.67 9.09 50.00 | 11 73.33 |
| 总计 | 1 6.67 | 0 0.00 | 1 6.67 | 1 6.67 | 1 6.67 | 0 0.00 | 1 6.67 | 0 0.00 | 0 0.00 | 1 6.67 | 2 13.33 | 15 100.00 |

## 使用 LIST 选项创建表格

当指定三个或更多变量时，n 向表的多个级别可能会产生大量输出。这种笨重且通常复杂的交叉表，当排列为连续列表时通常更易于阅读。尽管这种排列消除了行和列频数及百分比，但结果紧凑且清晰。

> 提示 当您同时指定统计选项时，LIST 选项不可用。

要为交叉表生成列表输出，请在 PROC FREQ 步骤的 TABLES 语句中添加斜杠 (/) 和 LIST 选项。

```
Syntax, TABLES statement:
TABLES variable-1 *variable-2 <* ... *variable-n> / LIST;
```

以下是双向表的选项：

- variable-1 指定表行。
- variable-2 指定表列。

提示：您可以在单个多向表请求中包含最多 50 个变量。




## 示例：使用 LIST 选项

与前一个示例一样，以下示例创建一系列双向表格，为其他变量的每个级别生成一个表格。变量 WhiteCells 和 AG 是按变量 Survived 进行交叉表格化的行和列。在 TABLES 语句中使用 LIST 选项，可使 PROC FREQ 输出更易于阅读。输出以连续列表的形式生成。

```
proc format;
   value survive 0='Dead'
                   1='Alive';
run;
proc freq data=cert.leukemia;
   tables Survived*AG*WhiteCells / list;
   format Survived survive.;
run;
```

## 输出 15.15 列表格式中的 PROC FREQ 输出

| 存活 | AG | WhiteCells | 频数 | 百分比 | 累计频数 | 累计百分比 |
|---|---|---|---|---|---|---|
| 死亡 | 缺失 | 1500 | 1 | 3.03 | 1 | 3.03 |
| 死亡 | 缺失 | 4000 | 1 | 3.03 | 2 | 6.06 |
| 死亡 | 缺失 | 5300 | 1 | 3.03 | 3 | 9.09 |
| 死亡 | 缺失 | 9000 | 1 | 3.03 | 4 | 12.12 |
| 死亡 | 缺失 | 10000 | 1 | 3.03 | 5 | 15.15 |
| ... 更多观测值 ... | | | | | | |
| 存活 | 存在 | 9400 | 1 | 3.03 | 29 | 87.88 |
| 存活 | 存在 | 10000 | 1 | 3.03 | 30 | 90.91 |
| 存活 | 存在 | 10500 | 1 | 3.03 | 31 | 93.94 |
| 存活 | 存在 | 32000 | 1 | 3.03 | 32 | 96.97 |
| 存活 | 存在 | 1000000 | 1 | 3.03 | 33 | 100.00 |

## 示例：使用 CROSSLIST 选项

CROSSLIST 选项以 ODS 列格式而非默认的交叉表格单元格格式显示交叉表格。在 CROSSLIST 表格显示中，行对应于交叉表格单元格，列对应于频数和百分比等描述性统计量。CROSSLIST 表格显示与默认交叉表格相同的信息，但使用 ODS 列格式而非表格单元格格式。

```
proc format;
   value survive 0='Dead'
                   1='Alive';
run;
proc freq data=cert.leukemia;
   tables Survived*AG*whitecells / crosslist;
   format Survived survive.;
run;
```

## 输出 15.16 由 CROSSLIST 选项创建的表格 Survived=Dead

| AG | WhiteCells | 频数 | 百分比 | 行百分比 | 列百分比 |
|---|---|---|---|---|---|
| 缺失 | 750 | 0 | 0.00 | 0.00 | . |
| | 1500 | 1 | 5.56 | 8.33 | 100.00 |
| | 2300 | 0 | 0.00 | 0.00 | . |
| | 2600 | 0 | 0.00 | 0.00 | . |
| | 3000 | 0 | 0.00 | 0.00 | . |
| ... 更多观测值 ... | | | | | |
| 总计 | | 12 | 66.67 | 100.00 | |
| 存在 | 750 | 0 | 0.00 | 0.00 | . |
| | 1500 | 0 | 0.00 | 0.00 | 0.00 |
| | 2300 | 0 | 0.00 | 0.00 | . |
| | 2600 | 0 | 0.00 | 0.00 | . |
| | 3000 | 0 | 0.00 | 0.00 | . |
| ... 更多观测值 ... | | | | | |
| 总计 | | 6 | 33.33 | 100.00 | |
| 总计 | 750 | 0 | 0.00 | | . |
| | 1500 | 1 | 5.56 | | 100.00 |
| | 2300 | 0 | 0.00 | | . |
| | 2600 | 0 | 0.00 | | . |
| | 3000 | 0 | 0.00 | | . |
| ... 更多观测值 ... | | | | | |
| | 35000 | 1 | 5.56 | | 100.00 |
| | 52000 | 1 | 5.56 | | 100.00 |
| | 79000 | 0 | 0.00 | | . |
| | 1000000 | 3 | 16.67 | | 100.00 |
| 总计 | | 18 | 100.00 | | |

## 输出 15.17 由 CROSSLIST 选项创建的表格 Survived=Alive

| AG | WhiteCells | 频数 | 百分比 | 行百分比 | 列百分比 |
|---|---|---|---|---|---|
| 缺失 | 750 | 0 | 0.00 | 0.00 | 0.00 |
| | 1500 | 0 | 0.00 | 0.00 | . |
| | 2300 | 0 | 0.00 | 0.00 | 0.00 |
| | 2600 | 0 | 0.00 | 0.00 | 0.00 |
| | 3000 | 1 | 6.67 | 25.00 | 100.00 |
| ... 更多观测值 ... | | | | | |
| 总计 | | 4 | 26.67 | 100.00 | |
| 存在 | 750 | 1 | 6.67 | 9.09 | 100.00 |
| | 1500 | 0 | 0.00 | 0.00 | . |
| | 2300 | 1 | 6.67 | 9.09 | 100.00 |
| | 2600 | 1 | 6.67 | 9.09 | 100.00 |
| | 3000 | 0 | 0.00 | 0.00 | 0.00 |
| ... 更多观测值 ... | | | | | |
| | 总计 | 11 | 73.33 | 100.00 | |
| 总计 | 750 | 1 | 6.67 | | 100.00 |
| | 1500 | 0 | 0.00 | | . |
| | 2300 | 1 | 6.67 | | 100.00 |
| | 2600 | 1 | 6.67 | | 100.00 |
| | 3000 | 1 | 6.67 | | 100.00 |
| ... 更多观测值 ... | | | | | |
| | 35000 | 0 | 0.00 | | . |
| | 52000 | 0 | 0.00 | | . |
| | 79000 | 1 | 6.67 | | 100.00 |
| | 1000000 | 2 | 13.33 | | 100.00 |
| | 总计 | 15 | 100.00 | | |

## 隐藏表格信息

控制交叉表格格式的另一种方法是将 FREQ 过程的输出限制为几个特定统计量。请记住，运行交叉表格时，PROC FREQ 会生成包含以下频数的单元格表格：

- 单元格频数
- 单元格占总频数的百分比
- 单元格占行频数的百分比
- 单元格占列频数的百分比

可以使用选项来隐藏其中任何统计量。要控制交叉表格结果的深度，请将以下任意组合的选项添加到 TABLES 语句中：

- NOFREQ 隐藏单元格频数
- NOPERCENT 隐藏单元格百分比
- NOROW 隐藏行百分比
- NOCOL 隐藏列百分比

## 示例：隐藏百分比

可以在 TABLES 语句中使用 NOFREQ、NOROW 和 NOCOL 选项来隐藏频数计数、行百分比和列百分比。

```
proc format;
   value survive 0='Dead'
                 1='Alive';
run;

proc freq data=cert.leukemia;
   tables Survived*AG*whitecells / nofreq norow nocol;
   format Survived survive.;
run;
```

## 输出 15.18 隐藏百分比信息

| | AG 按 WhiteCells 的表 1 |
|---|---|
| | 控制 Survived=Dead |
| | WhiteCells |
| AG | 750 | 1500 | 2300 | 2600 | 3000 | ... | 31000 | 32000 | 35000 | 52000 | 79000 | 1000000 | 总计 |
| 缺失 | 0.00 | 5.56 | 0.00 | 0.00 | 0.00 | ... | 5.56 | 0.00 | 0.00 | 0.00 | 0.00 | 5.56 | 66.67 |
| 存在 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | ... | 0.00 | 0.00 | 5.56 | 5.56 | 0.00 | 11.11 | 33.33 |
| 总计 | 0 | 1 | 0 | 0 | 0 | ... | 1 | 0 | 1 | 1 | 0 | 3 | 18 |
| | 0.00 | 5.56 | 0.00 | 0.00 | 0.00 | ... | 5.56 | 0.00 | 5.56 | 5.56 | 0.00 | 16.67 | 100.00 |

| | AG 按 WhiteCells 的表 2 |
|---|---|
| | 控制 Survived=Alive |
| | WhiteCells |
| AG | 750 | 1500 | 2300 | 2600 | 3000 | ... | 31000 | 32000 | 35000 | 52000 | 79000 | 1000000 | 总计 |
| 缺失 | 0.00 | 0.00 | 0.00 | 0.00 | 6.67 | ... | 0.00 | 0.00 | 0.00 | 0.00 | 6.67 | 6.67 | 26.67 |
| 存在 | 6.67 | 0.00 | 6.67 | 6.67 | 0.00 | ... | 0.00 | 6.67 | 0.00 | 0.00 | 0.00 | 6.67 | 73.33 |
| 总计 | 1 | 0 | 1 | 1 | 1 | ... | 0 | 1 | 0 | 0 | 1 | 2 | 15 |
| | 6.67 | 0.00 | 6.67 | 6.67 | 6.67 | ... | 0.00 | 6.67 | 0.00 | 0.00 | 6.67 | 13.33 | 100.00 |

## 章节测验

为每个问题选择最佳答案。使用附录中的答案检查您的答案。

1. MEANS 过程生成的默认统计量包括 n 计数、均值、最小值、最大值以及以下哪个统计量：
   a. 中位数
   b. 范围
   c. 标准差
   d. 标准误差

2. 哪个语句将 PROC MEANS 分析限制在变量 Boarded、Transfer 和 Deplane 上？
   a. by boarded transfer deplane;
   b. class boarded transfer deplane;
   c. output boarded transfer deplane;
   d. var boarded transfer deplane;

3. 数据集 Cert.Health 包含以下数值变量。哪个不适合用于 PROC MEANS 分析？
   a. IDnum
   b. Age
   c. Height
   d. Weight

4. 关于 BY 组处理，以下哪项陈述是正确的？
   a. BY 变量必须是索引或排序过的。
   b. 汇总统计量是针对 BY 变量计算的。
   c. 当对包含少量变量的数据进行分类时，首选 BY 组处理。
   d. BY 组处理会用新分组的观测值覆盖您的数据集。

5. 以下哪个分组处理语句生成了下面所示的 PROC MEANS 输出？

## MEANS 过程

| 存活 | 性别 | 观测数 | 变量 | N | 均值 | 标准差 | 最小值 | 最大值 |
|---|---|---|---|---|---|---|---|---|
| 已死亡 | 1 | 4 | Arterial | 4 | 92.5000000 | 10.4721854 | 83.0000000 | 103.0000000 |
| | | | Heart | 4 | 111.0000000 | 53.4103610 | 54.0000000 | 183.0000000 |
| | | | Cardiac | 4 | 176.7500000 | 75.2257713 | 95.0000000 | 260.0000000 |
| | | | Urinary | 4 | 98.0000000 | 186.1343601 | 0 | 377.0000000 |
| | 2 | 6 | Arterial | 6 | 94.1666667 | 27.3160514 | 72.0000000 | 145.0000000 |
| | | | Heart | 6 | 103.6666667 | 16.6573307 | 81.0000000 | 130.0000000 |
| | | | Cardiac | 6 | 318.3333333 | 102.6034437 | 156.0000000 | 424.0000000 |
| | | | Urinary | 6 | 100.3333333 | 155.7134120 | 0 | 405.0000000 |
| 存活 | 1 | 5 | Arterial | 5 | 77.2000000 | 12.1942609 | 61.0000000 | 88.0000000 |
| | | | Heart | 5 | 109.0000000 | 31.9687347 | 77.0000000 | 149.0000000 |
| | | | Cardiac | 5 | 298.0000000 | 139.8499196 | 66.0000000 | 410.0000000 |
| | | | Urinary | 5 | 100.8000000 | 60.1722527 | 44.0000000 | 200.0000000 |
| | 2 | 5 | Arterial | 5 | 78.8000000 | 6.8337398 | 72.0000000 | 87.0000000 |
| | | | Heart | 5 | 100.0000000 | 13.3790882 | 84.0000000 | 111.0000000 |
| | | | Cardiac | 5 | 330.2000000 | 86.9839066 | 256.0000000 | 471.0000000 |
| | | | Urinary | 5 | 111.2000000 | 152.4096454 | 12.0000000 | 377.0000000 |

a. class sex survive;
b. class survive sex;
c. by sex survive;
d. by survive sex;

6. 可以使用以下哪个程序来创建下面的输出？

| 性别 | 观测数 | 变量 | N | 均值 | 标准差 | 最小值 | 最大值 |
|---|---|---|---|---|---|---|---|
| F | 11 | Age | 11 | 48.9090909 | 13.3075508 | 16.0000000 | 63.0000000 |
| | | Height | 11 | 63.9090909 | 2.1191765 | 61.0000000 | 68.0000000 |
| | | Weight | 11 | 150.4545455 | 18.4464828 | 102.0000000 | 168.0000000 |
| M | 9 | Age | 9 | 44.0000000 | 12.3895117 | 15.0000000 | 54.0000000 |
| | | Height | 9 | 70.6666667 | 2.6457513 | 66.0000000 | 75.0000000 |
| | | Weight | 9 | 204.2222222 | 30.2893454 | 140.0000000 | 240.0000000 |

```
a. proc means data=cert.diabetes;
var age height weight;
class sex;
output out=work.sum_gender
mean=AvgAge AvgHeight AvgWeight;
run;
```

```
b. proc summary data=cert.diabetes print;
var age height weight; class sex;
output out=work.sum_gender
mean=AvgAge AvgHeight AvgWeight;
run;
```

```
c. proc means data=cert.diabetes noprint;
var age height weight;
class sex;
output out=work.sum_gender
```




mean=AvgAge AvgHeight AvgWeight;
run;

- d. a和b都是。

## 7. 默认情况下，PROC FREQ为哪些数据集变量创建频数和百分比表？
- a. 字符型变量
- b. 数值型变量
- c. 字符型和数值型变量
- d. 无：必须始终指定变量

## 8. 频数分布最适合包含哪种类型值的变量？
- a. 连续值
- b. 数值型值
- c. 类别值
- d. 唯一值

## 9. 哪个PROC FREQ步骤生成了这个双向表？

### The FREQ Procedure

| 体重 | < 5'5" | 5'5"-5'10" | > 5'10" | 总计 |
|---|---|---|---|---|---|
| < 140 | 2 | 0 | 0 | 2 |
| | 10.00 | 0.00 | 0.00 | 10.00 |
| | 100.00 | 0.00 | 0.00 | |
| | 28.57 | 0.00 | 0.00 | |
| 140-180 | 5 | 5 | 0 | 10 |
| | 25.00 | 25.00 | 0.00 | 50.00 |
| | 50.00 | 50.00 | 0.00 | |
| | 71.43 | 62.50 | 0.00 | |
| > 180 | 0 | 3 | 5 | 8 |
| | 0.00 | 15.00 | 25.00 | 40.00 |
| | 0.00 | 37.50 | 62.50 | |
| | 0.00 | 37.50 | 100.00 | |
| 总计 | 7 | 8 | 5 | 20 |
| | 35.00 | 40.00 | 25.00 | 100.00 |

```
a. proc freq data=cert.diabetes;
 tables height weight;
 format height htfmt. weight wtfmt.;
 run;
```

```
b. proc freq data=cert.diabetes;
 tables height weight;
 format weight wtfmt. height htfmt.;
 run;
```

```
c. proc freq data=cert.diabetes;
 tables height*weight;
 format height htfmt. weight wtfmt.;
 run;
```

```
d. proc freq data=cert.diabetes;
 tables weight*height;
 format weight wtfmt. height htfmt.;
 run;
```

## 10. 哪个PROC FREQ步骤生成了这个表？

| 百分比 | 性别 | < 140 | 140-180 | > 180 | 总计 |
|---|---|---|---|---|---|
| | F | 10.00 | 45.00 | 0.00 | 55.00 |
| | M | 0.00 | 5.00 | 40.00 | 45.00 |
| | 总计 | 2 | 10 | 8 | 20 |
| | | 10.00 | 50.00 | 40.00 | 100.00 |

- a. proc freq data=cert.diabetes;
  tables sex*weight / list;
  format weight wtfmt.;
  run;

- b. proc freq data=cert.diabetes;
  tables sex*weight / nocol;
  format weight wtfmt.;
  run;

- c. proc freq data=cert.diabetes;
  tables sex weight / norow nocol;
  format weight wtfmt.;
  run;

- d. proc freq data=cert.diabetes;
  tables sex*weight / nfreq norow nocol;
  format weight wtfmt.;
  run;

# 第16章 创建输出

### 输出传递系统 (ODS)

- ODS概述 .................................................................... 324
- 打开和关闭ODS目标 ........................................ 324
- 使用语句打开和关闭ODS目标 ........................................ 325

### 使用ODS创建HTML输出

- ODS HTML语句 ............................................................ 326
- 示例：使用PROC PRINT创建输出 .................................... 327
- 创建带有目录的HTML输出 ............................. 328
- 使用选项指定链接和路径 ...................................... 331
- 更改HTML输出的外观 ...................................... 334

### 使用ODS创建PDF输出

- ODS PDF语句 ............................................................... 335
- ODS打印机语句族 ............................................ 336
- 打开和关闭PDF目标 ....................................... 336
- 使用目录 ................................................ 336
- 示例：使用FILE=选项创建PDF输出 ....................... 337
- 示例：创建可打印的目录 ............................... 338
- 更改PDF输出的外观 ......................................... 339

### 使用ODS创建RTF输出

- ODS RTF语句 ............................................................... 340
- 打开和关闭RTF目标 ....................................... 341
- 了解RTF如何格式化输出 .......................................... 341
- ODS RTF与图形 ................................................................ 341
- 示例：使用STYLE=选项（FestivalPrinter样式） .................. 342

### 使用ODS创建EXCEL输出

- ODS EXCEL语句 ............................................................. 342
- 关于Excel ODS目标的详细信息 ......................................... 343
- 示例：自定义Excel输出 .......................................... 343

### 章节测验

## 输出传递系统 (ODS)

### ODS概述

SAS输出传递系统（ODS）在生成、存储和再现SAS过程和DATA步骤输出方面为您提供了灵活性，并提供了广泛的格式选项。

ODS使您能够为流行的软件应用程序创建报告。例如，使用ODS PDF语句创建PDF文件，以便使用Adobe Acrobat查看或打印。使用ODS，您可以轻松创建多种格式的输出，包括Microsoft Excel和PowerPoint、HTML、PDF和RTF。

### 打开和关闭ODS目标

您使用ODS语句为输出指定目标。每个目标创建特定类型的格式化输出。下表列出了当前支持的一些ODS目标。

| 目标 | 结果 |
|---|---|
| Document | 输出对象的层次结构，使您无需重新运行过程即可呈现多个ODS输出。 |
| EXCEL | 写入与Microsoft Office 2010及更高版本兼容的Excel电子表格文件。 |
| HTML | 使用超文本标记语言 (HTML) 格式化的输出。您不必指定ODS HTML语句即可生成基本HTML输出。 |
| Markup Languages Family | 使用标记语言（如可扩展标记语言 (XML)）格式化的输出。 |
| Output | SAS数据集。 |
| Printer Family (PDF, and so on) | 为高分辨率打印机（如PostScript (PS)、可移植文档格式 (PDF) 或打印机控制语言 (PCL) 文件）格式化的输出。 |
| RTF | 富文本格式 (RTF) 输出。 |

本书介绍了EXCEL、HTML、PDF和RTF目标。

注意：SAS Studio具有用户界面控件，用于创建和保存HTML、PDF和RTF ODS输出。

### 使用语句打开和关闭ODS目标

#### 语法

对于要创建的每种格式化输出，您都使用ODS语句打开目标。在程序结束时，您使用另一个ODS语句关闭目标，以便您可以访问输出。

打开和关闭目标的ODS语句语法：

```
ODS open-destination;
ODS close-destination CLOSE;
```

- open-destination 是一个关键字，以及您要创建的输出类型所需的任何选项。示例如下：
- HTML FILE='html-file-pathname'
- LISTING
- close-destination 是输出类型的关键字。

您可以按任何顺序发出ODS语句，具体取决于您需要打开还是关闭目标。大多数ODS目标默认处于关闭状态。您在程序开始时打开它们，在结束时关闭它们。例外情况是HTML目标，默认处于打开状态。

#### 图16.1 默认ODS目标

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_327_0.png)

#### 同时关闭多个ODS目标

您可以通过在程序开始时打开每个ODS目标，一次生成多种格式的输出。

当有多个打开的ODS目标时，您可以在ODS CLOSE语句中使用关键字_ALL_一次关闭所有打开的目标。

#### 关闭HTML目标

因为打开的目标会占用系统资源，如果您不想生成HTML输出，最好在程序开始时关闭HTML目标。示例如下：



```
ods html close;
```

HTML 目标将保持关闭状态，直到您结束当前 SAS 会话或重新打开该目标。在程序结束时将 ODS 目标重置为 HTML 输出（默认设置）是良好的编程实践。

```
ods html path="&sysfunc(pathname(work))";
```

## 使用 ODS 创建 HTML 输出

### ODS HTML 语句

若要在默认位置使用默认文件命名约定创建简单的 HTML 输出文件，无需指定 ODS HTML 语句。但是，若要使用指定选项创建 HTML 输出，则需使用 ODS HTML 语句打开 HTML 目标。

注意：除非 HTML 目标已关闭，否则无需指定 ODS HTML 语句即可生成基本 HTML 输出。

语法，ODS HTML 语句：

```
ODS HTML BODY = file-specification;
ODS HTML CLOSE ;
```

- file-specification 标识包含 HTML 输出的文件。规范可以是以下任意一种：
  - 包含 HTML 文件名的带引号字符串（仅使用文件名可将文件写入当前工作目录，例如 C:\Users\Student1\Documents and Settings\username\My Documents\My SAS Files）。示例：ODS HTML BODY="myreport.html";
  - 包含完整目录路径和 HTML 文件名的带引号字符串（如果要将 HTML 文件保存到工作目录以外的特定位置，请包含完整路径名）。示例：ODS HTML BODY="c:\Users\Student1\reportdir\myreport.html";
  - 使用 FILENAME 语句分配给 HTML 文件的 fileref（未加引号的文件快捷方式）。示例：FILENAME MYHTML "c:\reportdir\myreport.html"; ODS HTML BODY=MYHTML;
  - 形式为 entry-name.html 的 SAS 目录项。请注意，目录名称在 PATH= 选项中指定，BODY= 选项的 entry-name.html 值未加引号。示例：ODS HTML PATH=work.mycatalog BODY=myentry BODY=bodyfile.html;

**提示** 还可以使用 FILE= 指定包含 HTML 输出的文件。FILE= 是 BODY= 的别名。

**提示** 还可以使用 PATH= 选项为文件显式指定目录路径。

## 示例：使用 PROC PRINT 创建输出

以下程序在 HTML 文件中创建 PROC PRINT 输出。ODS HTML BODY= 选项将 Windows 操作环境中的文件 C:\Users\Student1\cert\admit.html 指定为包含 PROC PRINT 结果的文件。

```
ods html body='C:\Users\Student1\cert\admit.html';
proc print data=cert.admit label;
   var sex age height weight actlevel;
   label actlevel='Activity Level';
run;
ods html close;
ods html path="&sysfunc(pathname(work))";
```

HTML 文件 admit.html 包含 ODS HTML 语句和 ODS HTML CLOSE 语句之间的所有过程步骤的结果。

## 输出 16.1 HTML 输出

| 观测 | 性别 | 年龄 | 身高 | 体重 | 活动级别 |
|-----|-----|-----|--------|--------|----------------|
| 1 | M | 27 | 72 | 168 | HIGH |
| 2 | F | 34 | 66 | 152 | HIGH |
| 3 | F | 31 | 61 | 123 | LOW |
| 4 | F | 43 | 63 | 137 | MOD |
| 5 | M | 51 | 71 | 158 | LOW |
| 6 | M | 29 | 76 | 193 | HIGH |
| 7 | F | 32 | 67 | 151 | MOD |
| 8 | M | 35 | 70 | 173 | MOD |
| 9 | M | 34 | 73 | 154 | LOW |
| 10 | F | 49 | 64 | 172 | LOW |
| 11 | F | 44 | 66 | 140 | HIGH |
| 12 | F | 28 | 62 | 118 | LOW |
| 13 | M | 30 | 69 | 147 | MOD |
| 14 | F | 40 | 69 | 163 | HIGH |
| 15 | M | 47 | 72 | 173 | MOD |
| 16 | M | 60 | 71 | 191 | LOW |
| 17 | F | 43 | 65 | 123 | MOD |
| 18 | M | 25 | 75 | 188 | HIGH |
| 19 | F | 22 | 63 | 139 | LOW |
| 20 | F | 41 | 67 | 141 | HIGH |
| 21 | M | 54 | 71 | 183 | MOD |

## 使用目录创建 HTML 输出

### 概述

BODY= 规范是创建包含过程输出的 HTML 文件的一种方法。若要创建带有指向各过程输出链接的目录的 HTML 文件，请在 ODS HTML 语句中指定其他文件。

语法，用于创建链接目录的 ODS HTML 语句：

### ODS HTML

- BODY=body-file-specification
- CONTENTS=contents-file-specification
- FRAME=frame-file-specification;

### ODS HTML CLOSE;

- body-file-specification 是包含过程输出的 HTML 文件的名称。
- contents-file-specification 是包含带有指向过程输出链接的目录的 HTML 文件的名称。
- frame-file-specification 是集成目录和正文文件的 HTML 文件的名称。如果指定 FRAME=，则还必须指定 CONTENTS=。

**提示** 若要将 HTML 输出定向到特定存储位置，请在 file-specification 中指定 HTML 文件的完整路径名。

以下示例执行以下操作：

- BODY= 规范在 C:\Users\Student1\cert\ 目录中创建文件 data.html。正文文件包含两个过程的结果。
- CONTENTS= 规范在 C:\Users\Student1\cert\ 目录中创建文件 toc.html。目录文件包含指向正文文件中各过程输出的链接。
- FRAME= 规范在 C:\Users\Student1\cert\ 目录中创建文件 frame.html。框架文件集成目录和正文文件。

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_331_0.png)

```
ods html body='C:\\Users\\Student1\\cert\\data.html'
contents='C:\\Users\\Student1\\cert\\toc.html';
frame='C:\\Users\\Student1\\cert\\frame.html';
proc print data=cert.admit (obs=10) label;
var id sex age height weight actlevel;
label actlevel='Activity Level';
run;
proc print data=cert.stress2 (obs=10);
var id resthr maxhr rechr;
run;
ods html close;
```

## 查看框架文件

结果窗口不显示指向框架文件的链接。在 Windows 环境中，只有正文文件会自动出现在内部浏览器或您首选的 Web 浏览器中。

要查看集成正文文件和目录的框架文件，请在内部浏览器或首选 Web 浏览器中选择“文件”→“打开”。然后打开使用 FRAME= 指定的框架文件。在上面的示例中，此文件为 frame.html，存储在 Windows 环境的 Cert 目录中。

框架文件 frame.html 如下所示。

## 图 16.2 框架文件 frame.html（部分输出）

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_332_0.png)

## 使用目录

由 CONTENTS= 选项创建的目录为每个生成输出的过程包含带编号的标题。每个标题下方都有指向该过程输出的链接。

**提示** 在某些浏览器中，您可以选择标题来折叠或展开目录。

## 图 16.3 目录

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_333_0.png)

## 使用选项指定链接和路径

### 概述

当 ODS 为正文、目录和框架生成 HTML 文件时，它还会使用 ODS HTML 语句中指定的 HTML 文件名在文件之间生成链接。如果指定完整路径名，ODS 会在生成的链接中使用这些路径名。

以下 ODS 语句创建一个指向 C:\Users\Student1\cert\data.html 的框架文件，以及一个包含指向 C:\Users\Student1\cert\data.html 链接的目录文件。

```
ods html body='C:\Users\Student1\cert\data.html'
contents='C:\Users\Student1\cert\toc.html'
frame='C:\Users\Student1\cert\frame.html' ;
```

以下显示了 HTML 文件 frame.html 的部分源代码。请注意，链接具有目录和正文文件规范中的完整路径名。

## 示例代码 1 HTML 文件 Frame.html 的源代码

```
<FRAME MARGINWIDTH="4" MARGINHEIGHT="0" SRC="C:\Users\Student1\cert\toc.html"
NAME="contents" SCROLLING=AUTO>
<FRAME MARGINWIDTH="9" MARGINHEIGHT="0" SRC="C:\Users\Student1\cert\data.html"
NAME="body" SCROLLING=auto>
```

在本地查看 HTML 文件时，这些链接有效。如果要将这些文件放置在 Web 服务器上以便其他人访问，则链接需要包含用于绝对链接的完整 URL 或用于相对链接的 HTML 文件名。

## URL= 子选项

要提供 ODS 在创建指向该文件的所有链接中使用的 URL，请在 BODY= 或 CONTENTS= 文件规范中指定 URL= 子选项。您可以在任何 ODS 文件规范中使用 URL= 子选项，但 FRAME= 除外（因为没有 ODS 文件引用框架文件）。





语法，文件规范中的 URL= 子选项：
(URL= 'Uniform-Resource-Locator');

- Uniform-Resource-Locator 是 HTML 文件的名称或 HTML 文件的完整 URL。ODS 在创建的所有指向该文件的链接和引用中都使用此 URL，而不使用文件规范。

**提示** URL= 子选项对于构建可能从一个位置移动到另一个位置的 HTML 文件很有用。如果目录和页面文件中的链接是使用简单 URL（一个名称）构建的，则只要目录、页面和正文文件都在同一位置，它们就可以正常工作。

## 示例：相对 URL

在此 ODS HTML 语句中，URL= 子选项仅指定 HTML 文件名。这是文件之间最常见的链接样式，因为维护更加容易。只要所有文件都保留在同一目录或存储位置中，就可以移动这些文件。

```
ods html body='C:\Users\Student1\cert\data.html' (url='data.html')
contents='C:\Users\Student1\cert\toc.html' (url='toc.html')
frame='C:\Users\Student1\cert\frame.html';
```

frame.html 的源代码中仅包含正文和目录文件的 URL= 子选项中指定的 HTML 文件名。

## 示例代码 2 HTML 文件 Frame.html 的源代码

```
<FRAME MARGINWIDTH="4" MARGINHEIGHT="0" SRC="toc.html"
NAME="contents" SCROLLING="auto">
<FRAME MARGINWIDTH="9" MARGINHEIGHT="0" SRC="data.html"
NAME="body" SCROLLING="auto">
```

## 示例：绝对 URL

或者，在此 ODS HTML 语句中，URL= 子选项使用 HTTP 指定完整 URL。这些文件可以存储在同一位置或不同位置。

```
ods html body='C:\Users\Student1\cert\data.html',
(url='http://mysite.com/cert/data.html')
contents='C:\Users\Student1\cert\toc.html',
(url='http://mysite.com/cert/toc.html')
frame='C:\Users\Student1\cert\frame.html';
```

如您所料，Frame.html 的源代码包含您在正文和目录文件的 URL= 子选项中指定的完整 HTTP 地址。

## 示例代码 3 HTML 文件 Frame.html 的源代码

```
<FRAME MARGINWIDTH="4" MARGINHEIGHT="0" SRC="http://mysite.com/cert/data.html"
NAME="contents" SCROLLING="auto">
<FRAME MARGINWIDTH="9" MARGINHEIGHT="0" SRC="http://mysite.com/cert/toc.html"
NAME="body" SCROLLING="auto">
```

**提示** 使用 URL= 子选项指定完整 URL 时，您可能需要先将文件移动到该位置，然后才能查看它们。

## PATH= 选项

使用 PATH= 选项指定文件的位置。

语法，带 URL= 子选项的 PATH= 选项：

```
PATH=file-location-specification<(URL=NONE | *Uniform-Resource-Locator*)>
```

- file-location-specification 标识您要保存 HTML 文件的位置。它可以是以下之一：
- 指向聚合存储位置（例如目录或分区数据集）的完整路径名
- 已分配给存储位置的 fileref（文件快捷方式）
- SAS 目录（libname.catalog）
- Uniform-Resource-Locator 为 ODS 生成的 HTML 文件中的链接提供 URL。如果您指定关键字 NONE，则 PATH= 选项中的信息不会出现在链接或引用中。

如果您不使用 URL= 子选项，则 PATH= 选项中的信息将添加到所创建文件的链接和引用中。

注意：在 z/OS 操作环境中，如果将 HTML 文件作为成员存储在分区数据集中，则 PATH= 值必须是 PDSE，而不是 PDS。您可以在 SAS 中按如下示例分配 PDSE：

```
filename pdshtml '...example.htm'
dsntype=library dsorg=po
disp=(new, catlg, delete);
```

您应该为 HTML 文件指定有效的成员名称（不带扩展名）。

## 示例：带 URL=NONE 的 PATH= 选项

在以下程序中，PATH= 选项将文件 data.html、toc.html 和 frame.html 定向到 Windows 操作环境中的 C:\Users\Student1\cert\ 目录。从框架文件到正文和目录文件的链接仅包含 HTML 文件名 data.html 和 toc.html。

```
ods html path='C:\Users\Student1\cert\' (url=none)
body='data.html'
contents='toc.html'
frame='frame.html';
proc print data=cert.admit;
run;
proc print data=cert.stress2;
run;
ods html close;
ods html path="%qsysfunc(pathname(work)) ";
```

此程序生成与前一个示例相同的文件和链接，在前一个示例中您学习了如何将 URL= 子选项与 BODY= 和 CONTENTS= 文件规范一起使用。但是，在 PATH= 选项中一次性指定路径并指定 URL=NONE 更简单。

> 提示 如果您计划移动 HTML 文件，应使用 PATH= 选项指定 URL=NONE，以防止 PATH= 选项中的信息创建无效或不正确的 URL。

## 示例：不带 URL= 子选项的 PATH= 选项

在以下程序中，PATH= 选项将文件 data.html、toc.html 和 frame.html 定向到 Windows 操作环境中的 C:\Users\Student1\cert\ 目录。从框架文件到正文和目录文件的链接包含完整路径名 C:\Users\Student1\cert\data.html 和 C:\Users\Student1\cert\toc.html：

```
ods html path='C:\Users\Student1\cert\'
body='data.html'
contents='toc.html'
frame='frame.html';
proc print data=cert.admit;
run;
proc print data=cert.stress2;
run;
ods html close;
ods html path="%sysfunc(pathname(work)) ";
```

## 示例：带指定 URL 的 PATH= 选项

在以下程序中，PATH= 选项将文件 data.html、toc.html 和 frame.html 定向到 Windows 操作环境中的 C:\Users\Student1\cert\ 目录。从框架文件到正文和目录文件的链接包含指定的 URL http://mysite.com/cert/data.html 和 http://mysite.com/cert/toc.html：

```
ods html path='C:\Users\Student1\cert\' (url='http://mysite.com/cert/')
body='data.html'
contents='toc.html'
frame='frame.html';
proc print data=cert.admit;
run;
proc print data=cert.stress2;
run;
ods html close;
ods html path="%sysfunc(pathname(work)) ";
```

## 更改 HTML 输出的外观

## 样式模板

您可以通过在 ODS HTML 语句的 STYLE= 选项中指定样式来更改 HTML 输出的外观。以下是当前可用的一些样式模板：

- Banker
- BarretsBlue
- Default
- HTMLBlue
- Minimal
- Statistical

**提示** 要查看 SAS 提供的样式列表，请提交以下代码：

```
proc template;
list styles/store=sashelp.tmplmst;
run;
```

语法，STYLE= 选项：
STYLE=style-name;
- style-name 是有效 SAS 或用户定义样式模板的名称。

不要将 style-name 放在引号中。

## 示例：STYLE= 选项（Banker 样式）

在以下程序中，STYLE= 选项将 Banker 样式应用于 PROC PRINT 步骤的输出：

```
ods html body='C:\Users\Student1\cert\data.html';
style=banker;
proc print data=cert.admit label;
var sex age height weight actlevel;
run;
ods html close;
ods html path="%qsysfunc(pathname(work)) ";
```

## 图 16.4 应用 Banker 样式后的 PROC PRINT 输出（部分输出）

| 序号 | 性别 | 年龄 | 身高 | 体重 | 活动水平 |
|---|---|---|---|---|---|
| 1 | M | 27 | 72 | 168 | HIGH |
| 2 | F | 34 | 66 | 152 | HIGH |
| 3 | M | 31 | 61 | 122 | LOW |
| 4 | F | 43 | 63 | 137 | MOD |
| 5 | M | 51 | 71 | 158 | LOW |
| 6 | M | 29 | 76 | 193 | HIGH |

注意：您的站点可能有自己的自定义样式模板。

## 使用 ODS 创建 PDF 输出

## ODS PDF 语句

要打开、管理或关闭生成 PDF 输出的 PDF 目标，请使用 ODS PDF 语句：

语法，ODS PDF 语句：

```
ODS PDF <(<ID>=identifier) <action>;
```

- (<ID>=identifier) 使您可以同时打开同一目标的多个实例。每个实例可以有不同的选项。
  - identifier 可以是数字，也可以是以字母或下划线开头的一系列字符。后续字符可以包括字母、下划线和数字。

- action 可以是以下之一：
  - CLOSE 操作关闭目标及其关联的任何文件。
    > 注意：默认值为 NONE。目标必须处于打开状态，此操作才能生效。
  - EXCLUDE exclusions| ALL | NONE 操作从目标中排除一个或多个输出对象。
    > 注意：默认值为 NONE。目标必须处于打开状态，此操作才能生效。
  - SELECT selections| ALL | NONE 操作为指定目标选择输出对象。
    > 注意：默认值为 ALL。目标必须处于打开状态，此操作才能生效。
  - SHOW 操作将目标的当前选择列表或排除列表写入 SAS 日志。
    > 注意：如果选择或排除列表是默认列表（SELECT ALL），则 SHOW 还会写入完整的选择或排除列表。目标必须处于打开状态，此操作才能生效。

在 SAS Studio 中，PDF 目标默认处于打开状态。在 SAS Studio 中，您必须使用带有至少一个操作或选项的 ODS PDF 语句。执行此操作时，它会打开另一个 PDF 目标实例并创建 PDF 输出。

## ODS 打印机语句系列

ODS PDF 语句是 ODS 打印机语句系列的一部分。打印机系列中的语句会打开 PCL、PDF、PRINTER 或 PS 目标，生成适合高分辨率打印机的输出。ODS PCL、ODS PRINTER 和 ODS PS 语句也是 ODS 打印机语句系列的成员。

## 打开和关闭 PDF 目标

您可以使用许多 ODS PDF 选项修改打开的 PDF 目标。但是，FILE= 和 SAS 选项会对打开的 PDF 目标执行以下操作：

- 关闭 ODS PDF 语句中引用的打开目标
- 关闭与打开的 PDF 目标关联的任何文件
- 打开 PDF 目标的新实例

注意：如果您使用其中一个操作，应该自行显式关闭目标。

## 使用目录

ODS PDF 目标提供以下导航工具：

- 默认目录 (TOC)，它是一个可单击的书签树，不会打印。





## 图 16.5 PDF 输出默认书签树

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_339_0.png)

可打印的目录，它是使用 ODS PDF FILE= 语句中的 CONTENTS=YES 选项生成的。以这种方式创建的输出是静态的，不计入输出 PDF 文件的页数。文本 "目录" 可使用 PROC TEMPLATE 进行自定义，每个条目的文本可使用 ODS PROCLABEL 语句和某些 PROC 语句中的 CONTENTS= 选项进行自定义。

## 图 16.6 PDF 输出默认目录页

| 项目 | 页码 |
| :--- | :--- |
| FREQ 过程 | 1 |
| 表 Origin* Type | 1 |
| 交叉表频数表 | 1 |
| PRINT 过程 | 2 |
| 数据集 SASHELP.CARS | 2 |

各工具节点显示的文本由以下内容控制：

- ODS PROCLABEL 语句
- CONTENTS=、DESCRIPTION= 和 OBJECTLABEL= 选项
- DOCUMENT 目标和过程
- TEMPLATE 过程

## 示例：使用 FILE= 选项创建 PDF 输出

此示例打开 PDF 目标的一个实例以创建 PDF 输出。FILE= 选项指定 PDF 文件名。

```
ods html close;
ods pdf file="SamplePDF";
proc freq data=sashelp.cars;
   tables origin*type;
run;
ods pdf close;
```

## 图 16.7 FREQ 过程的 PDF 输出

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_340_0.png)

## 示例：创建可打印的目录

默认情况下，ODS PDF 不会创建可打印的目录，仅创建可点击的书签树。本示例演示如何创建可打印的目录。

```
ods html close;
title "Create a Table of Contents";
options nodate;
ods pdf file="MyDefaultToC.pdf" contents=yes bookmarklist=hide;
proc freq data=sashelp.cars;
   tables origin*type;
run;
proc print data=sashelp.cars (obs=15);
run;
ods pdf close;
ods html path="&sysfunc(pathname(work))";
```

ODS PDF 语句使用以下选项：

- FILE= 选项指定 PDF 文件名。
- CONTENTS=YES 选项指定创建目录。
- BOOKMARKLIST=HIDE 选项指定创建书签树，但将其隐藏。

## 图 16.8 PDF 输出的可打印目录

| 项目 | 页码 |
| :--- | :--- |
| FREQ 过程 | 1 |
| 表 Origin * Type | 1 |
| 交叉表频数表 | 1 |
| PRINT 过程 | 2 |
| 数据集 SASHELP.CARS | 2 |

## 更改 PDF 输出的外观

### 样式模板

您可以通过在 ODS PDF 语句的 STYLE= 选项中指定样式来更改 PDF 输出的外观。PDF 输出的默认样式为 Pearl。当前可用的样式模板如下：

- FancyPrinter
- FestivalPrinter
- GrayscalePrinter
- Journal
- MeadowPrinter
- MonoChromePrinter
- Monospace
- NormalPrinter
- Pearl
- Printer
- Sapphire
- SasDocPrinter
- SeasidePrinter

## 示例：STYLE= 选项（FestivalPrinter 样式）

在以下程序中，STYLE= 选项将 FestivalPrinter 样式应用于 ODS PDF 语句的输出：

```
ods html close;
ods pdf file="SamplePDF" style=FestivalPrinter;
proc freq data=sashelp.cars;
   tables origin*type;
run;
ods pdf close;
```

## 图 16.9 应用了 FestivalPrinter 样式的 ODS PDF 输出

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_342_0.png)

## 使用 ODS 创建 RTF 输出

### ODS RTF 语句

要打开、管理或关闭生成用于 Microsoft Word 的富文本格式 (Rich Text Format) 输出的 RTF 目标，请使用 ODS RTF 语句：

ODS RTF 语句语法：

```
ODS RTF <(ID=)identifier> <action>;
```

- <ID=identifier> 使您可以同时打开同一目标的多个实例。每个实例可以具有不同的选项。

- identifier 可以是数字，也可以是以字母或下划线开头的一系列字符。后续字符可以包括字母、下划线和数字。

- action 可以是以下之一：

- CLOSE 操作关闭目标及其关联的任何文件。

- EXCLUDE exclusions| ALL | NONE 操作从目标中排除一个或多个输出对象。

注意：默认值为 NONE。目标必须处于打开状态，此操作才能生效。

- SELECT selections| ALL | NONE 操作为指定目标选择输出对象。

注意：默认值为 ALL。目标必须处于打开状态，此操作才能生效。

- SHOW 操作将目标的当前选择列表或排除列表写入 SAS 日志。

注意：如果选择列表或排除列表是默认列表 (SELECT ALL)，则 SHOW 还会写入完整的选择列表或排除列表。目标必须处于打开状态，此操作才能生效。

## 打开和关闭 RTF 目标

您可以使用许多 ODS RTF 选项修改打开的 RTF 目标。但是，FILE= 选项对打开的 RTF 目标执行以下操作：

- 关闭 ODS RTF 语句中引用的打开目标
- 关闭与打开的 RTF 目标关联的所有文件
- 打开 RTF 目标的新实例

**提示** 如果使用 FILE= 选项，应自行显式关闭目标。

### 了解 RTF 如何格式化输出

RTF 为 Microsoft Word 生成输出。虽然其他应用程序可以读取 RTF 文件，但 RTF 输出可能无法与其他应用程序一起成功使用。

RTF 目标使您可以查看和编辑 RTF 输出。ODS 不定义垂直度量，这意味着 SAS 不会确定页面上每个项目的最佳位置。例如，分页不总是固定的，因为在编辑文本时，您不希望 RTF 输出表格在不合适的位置拆分。您的表格保持在一个页面上完整，或者在您指定的位置中断。

但是，Microsoft Word 要求表格列宽，如果表格对于页面来说太宽，Microsoft Word 无法调整表格。因此，ODS 测量文本和表格的宽度（水平度量）。SAS 可以正确设置所有列宽，如果表格太宽无法适应单个页面，则可以将表格分为多个面板。

简而言之，在为 Microsoft Word 生成 RTF 输入时，SAS 确定水平度量，Microsoft Word 控制垂直度量。因为 Microsoft Word 可以确定页面上有多少空间，所以即使在修改 RTF 文件后，您的表格也会保持一致显示。

*注意：* 包含大量观测值的复杂表格可能会降低系统效率并增加处理时间。

### ODS RTF 与图形

ODS RTF 生成富文本格式的输出，该格式支持 Microsoft Word 可读取的三种图形格式。

| 图形格式 | 对应的 SAS 图形驱动程序 |
| :--- | :--- |
| emfblips | EMF |
| pngblips | PNG |
| jpegblips | JPEG |

当您未指定目标设备时，默认目标为 EMF。

## 示例：使用 STYLE= 选项（FestivalPrinter 样式）

在以下程序中，STYLE= 选项将 FestivalPrinter 样式应用于 ODS RTF 语句的输出：

```
ods html close;
ods rtf file='SampleRTF' style=FestivalPrinter;
proc freq data=sashelp.cars;
tables origin*type;
run;
ods rtf close;
```

## 图 16.10 应用了 FestivalPrinter 样式的 ODS RTF 输出

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_344_0.png)

## 使用 ODS 创建 EXCEL 输出

### ODS EXCEL 语句

要打开、管理或关闭生成与 Microsoft 2010 及更高版本兼容的 Excel 电子表格文件的 Excel 目标，请使用 ODS EXCEL 语句：

ODS EXCEL 语句语法：

```
ODS EXCEL <(ID=)identifier> <action>;
ODS EXCEL <(ID=)identifier> <option(s)>;
```

- (ID=)identifier 使您可以同时打开同一目标的多个实例。每个实例可以具有不同的选项。

- identifier 可以是数字，也可以是以字母或下划线开头的一系列字符。后续字符可以包括字母、下划线和数字。

- action 可以是以下之一：

- CLOSE 操作关闭目标及其关联的任何文件。

- EXCLUDE exclusions| ALL | NONE 操作从目标中排除一个或多个输出对象。

注意：默认值为 NONE。目标必须处于打开状态，此操作才能生效。

- SELECT selections| ALL | NONE 操作为指定目标选择输出对象。

注意：默认值为 ALL。目标必须处于打开状态，此操作才能生效。

- SHOW 操作将目标的当前选择列表或排除列表写入 SAS 日志。

注意：如果选择列表或排除列表是默认列表 (SELECT ALL)，则 SHOW 还会写入完整的选择列表或排除列表。目标必须处于打开状态，此操作才能生效。

### 关于 Excel ODS 目标的详细信息

Excel 的 ODS 目标使用适用于 Office 2010 及更高版本的 Microsoft Open Office XML 格式。该语句生成 XML，代表了一种定义和格式化数据以便轻松交换的方式。

Excel 的 ODS 目标在 ML XML 中创建 Microsoft 电子表格。每个表都放置在工作簿中自己的工作表内。此目标支持 ODS 样式、交通灯标记和自定义格式。数字、货币和百分比会被正确检测和显示。样式覆盖（一种 TAGATTR= 样式属性）可用于为数据创建自定义格式。默认情况下，标题和脚注包含在工作表中，但它们是工作表页眉和页脚的一部分。

纵向是默认打印方向。方向可以更改为横向。

## 示例：自定义 Excel 输出

以下示例说明了一个包含 PROC MEANS 输出的自定义 Excel 工作簿。

```
ods excel file='multitablefinal.xlsx'
options (sheet_interval='bygroup'
suppress_bylines='yes'
sheet_label='country'
embedded_titles='yes');
title 'Wage Rates By Manager';
proc means data=cert.usa;
by manager;
var wage rate;
run;
```


ods excel close;
/* */

- 1. ODS EXCEL 语句打开一个 Excel 工作簿实例，并创建名为 Multitablefinal.xlsx 的新 Excel 工作簿。
- 2. SHEET_INTERVAL= 选项为每个 BY 组创建一个新工作表。
- 3. SUPPRESS_BYLINES= 选项禁止每个 BY 组的 BY 行。
- 4. SHEET_LABEL= 选项自定义工作表标签。
- 5. EMBEDDED_TITLES= 选项将由 TITLE 语句创建的标题嵌入到输出中。
- 6. ODS CLOSE 语句关闭目标及任何关联的文件。

### 图 16.11 自定义 Excel 输出

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_346_0.png)

### 章节测验

为每个问题选择最佳答案。使用附录中的答案键检查您的答案。

- 1. 使用 ODS 语句，您一次可以生成多少种类型的输出？
  - a. 1
  - b. 2
  - c. 3
  - d. 您想要的任意数量

- 2. 如果 ODS 设置为默认设置，以下代码会创建哪些类型的输出？

```
ods html file='c:\myt.html';
ods pdf file='c:\mypdf.pdf';
```

  - a. HTML 和 PDF
  - b. 仅 PDF
  - c. HTML、PDF 和 EXCEL
  - d. 未创建任何输出，因为 ODS 默认处于关闭状态。

- 3. 以下代码中关闭 HTML 目标的目的是什么？

```
ods HTML close;
ods pdf ... ;
```

  - a. 它节省系统资源。
  - b. 它简化您的程序。
  - c. 它使您的程序与其他硬件平台兼容。
  - d. 它使您的程序与早期版本的 SAS 兼容。

- 4. 运行以下代码时，文件 D:\Output\body.html 包含什么？

```
ods html body='d:\output\body.html';
proc print data=work.alpha;
run;
proc print data=work.beta;
run;
ods html close;
```

  - a. Work.Alpha 的 PROC PRINT 输出。
  - b. Work.Beta 的 PROC PRINT 输出。
  - c. Work.Alpha 和 Work.Beta 的 PROC PRINT 输出。
  - d. 无内容。未向 D:\Output\body.html 写入任何输出。

- 5. 运行以下代码时，D:\Output\contents.html 中的链接加载哪个文件？

```
ods html body='d:\output\body.html',
     contents='d:\output\contents.html',
     frame='d:\output\frame.html';
```

  - a. D:\Output\body.html
  - b. D:\Output\contents.html
  - c. D:\Output\frame.html
  - d. 文件 D:\Output\contents.html 中没有链接。

- 6. 由 CONTENTS= 选项创建的目录包含以下哪项的带编号标题？

  - a. 每个过程
  - b. 每个创建输出的过程
  - c. 每个过程和 DATA 步
  - d. 您的程序创建的每个 HTML 文件

- 7. 运行以下代码时，文件 D:\Output\frame.html 将显示什么？

```
ods html body='d:\output\body.html',
contents='d:\output\contents.html',
frame='d:\output\frame.html';
```

  - a. 文件 D:\Output\contents.html。
  - b. 文件 D:\Output\frame.html。
  - c. 文件 D:\Output\contents.html 和 D:\Output\body.html。
  - d. 它不显示任何其他文件。

- 8. 以下 URL= 子选项的用途是什么？

```
ods html body='d:\output\body.html' (url='body.html')
contents='d:\output\contents.html'
(url='contents.html')
frame='d:\output\frame.html';
```

  - a. 为从服务器加载文件创建绝对链接地址。
  - b. 为从服务器加载文件创建相对链接地址。
  - c. 允许从本地驱动器加载 HTML 文件。
  - d. 将 HTML 输出发送到两个位置。

- 9. 创建以下表格使用了哪个 ODS HTML 选项？

| Obs | Sex | Age | Height | Weight | ActLevel |
|---|---|---|---|---|---|
| 1 | M | 27 | 72 | 168 | HIGH |
| 2 | F | 34 | 66 | 152 | HIGH |
| 3 | F | 31 | 61 | 123 | LOW |

  - a. format=MeadowPrinter
  - b. format='MeadowPrinter'
  - c. style=MeadowPrinter
  - d. style='MeadowPrinter'

- 10. PATH= 选项的用途是什么？

```
ods html path='d:\output' (url=none)
body='body.html'
contents='contents.html',
frame='frame.html';
```

  - a. 它为从服务器加载 HTML 文件创建绝对链接地址。
  - b. 它为从服务器加载 HTML 文件创建相对链接地址。
  - c. 它允许从本地驱动器加载 HTML 文件。
  - d. 它指定 HTML 文件输出的位置。

# 测验答案键

- 第 2 章：基本概念 ......... 347
- 第 3 章：访问您的数据 ......... 348
- 第 4 章：创建 SAS 数据集 ......... 349
- 第 5 章：识别和纠正 SAS 语言错误 ......... 350
- 第 6 章：创建报表 ......... 351
- 第 7 章：理解 DATA 步处理 ......... 353
- 第 8 章：BY 组处理 ......... 354
- 第 9 章：创建和管理变量 ......... 354
- 第 10 章：合并 SAS 数据集 ......... 356
- 第 11 章：使用 DO 循环处理数据 ......... 357
- 第 12 章：SAS 格式和输入格式 ......... 358
- 第 13 章：SAS 日期、时间和日期时间值 ......... 359
- 第 14 章：使用函数操作数据 ......... 360
- 第 15 章：生成描述性统计 ......... 360
- 第 16 章：创建输出 ......... 361

## 第 2 章：基本概念

- 1. 正确答案：c

数据集中的行称为观测值，列称为变量。
缺失值不影响数据集的结构。

- 2. 正确答案：a

当 SAS 遇到 DATA、PROC 或 RUN 语句时，将停止读取语句并执行程序中的前一步。该程序包含一个 DATA 步和两个 PROC 步，总共三个程序步。

- 3. 正确答案：b

它必须是字符变量，因为值包含字母和下划线，这些不是数值的有效字符。

- 4. 正确答案：a

它必须是数值变量，因为缺失值由句点表示，而不是空格。

- 5. 正确答案：e

如果使用 VALIDVARNAME=ANY，名称可以以任何字符开头或包含任何字符，包括空格、国家字符、特殊字符和多字节字符。名称长度可达 32 字节。名称必须至少包含一个字符，变量名可以包含大小写字母。

- 6. 正确答案：d

要在 SAS 数据库中永久存储文件，需为其分配一个库名。例如，将库名 Cert 分配给 SAS 数据库，即指定库中的文件将被存储直到您将其删除。因此，Cert 和 Certxl 库中的 SAS 文件是永久文件。

- 7. 正确答案：d

要在 DATA 步或 PROC 步中引用临时 SAS 文件，可以指定文件的一级名称（例如，Forecast）或使用库名 Work 的二级名称（例如，Work.Forecast）。

- 8. 正确答案：d

数值变量 Balance 的默认长度为 8。无论数值包含多少位数字，都存储在 8 字节的存储空间中，除非您指定不同的长度。

- 9. 正确答案：c

这五条语句是 1) PROC PRINT 语句（两行长）；2) VAR 语句；3) WHERE 语句（与 VAR 语句在同一行）；4) LABEL 语句；以及 5) RUN 语句（与 LABEL 语句在同一行）。

- 10. 正确答案：d

每个 SAS 文件都存储在 SAS 库中。SAS 库是 SAS 文件的集合，例如 SAS 数据集和目录。在某些操作环境中，SAS 库是文件的物理集合。在其他环境中，文件仅在逻辑上相关。在 Windows 和 UNIX 环境中，SAS 库通常是同一文件夹或目录中的一组 SAS 文件。

## 第 3 章：访问您的数据

- 1. 正确答案：d

库名保持有效，直到 LIBNAME 语句被更改、取消，或 SAS 会话结束。

- 2. 正确答案：b

使用默认引擎时，无需在 LIBNAME 语句中指定引擎名称。但是，您必须指定库名和 SAS 数据库名。

- 3. 正确答案：a



SAS 引擎是一组 SAS 用于向 SAS 库中的文件写入和从中读取文件的内部指令。每个引擎指定存储在库中的文件的文件格式，从而使 SAS 能够访问特定格式的文件。有些引擎访问 SAS 文件，而其他引擎支持访问其他供应商的文件。

- 4. 正确答案：a
  要使用 CONTENTS 过程打印库内容摘要，请使用句点将 _ALL_ 选项追加到 libref。添加 NODS 选项可抑制有关文件的详细信息。

- 5. 正确答案：b
  libref 必须为 1 到 8 个字符长，必须以字母或下划线开头，并且只能包含数字、字母或下划线。分配 libref 后，您将其指定为 SAS 文件两级名称中的第一级。

- 6. 正确答案：c
  CONTENTS 过程创建一份报告，其中包含库的内容或单个 SAS 数据集的描述符信息。

- 7. 正确答案：c
  LIBNAME 语句是全局的，这意味着 libref 保持有效，直到被更改或取消，或者 SAS 会话结束。因此，LIBNAME 语句仅为当前 SAS 会话分配 libref。在访问存储在永久 SAS 数据库中的 SAS 文件之前，必须分配 libref。

- 8. 正确答案：d
  LIBNAME 语句不指定引擎。因此，它使用默认引擎来创建 States 库。

## 第 4 章：创建 SAS 数据集

- 1. 正确答案：a
  您使用 FILENAME 语句分配 fileref，就像使用 LIBNAME 语句分配 libref 一样。

- 2. 正确答案：b
  默认情况下，IMPORT 过程将分隔文件读取为变长记录文件。如果您的外部文件具有固定长度格式，请在 PROC IMPORT 语句之前使用包含 RECFM=F 和 LRECL= 选项的 OPTIONS 语句。

- 3. 正确答案：a
  在 IMPORT 过程之前的 OPTIONS 语句中使用 OBS= 选项，以限制 SAS 从外部文件读取的观测值数量。在 PROC PRINT 语句中使用 OBS= 选项时，整个文件会被导入，但打印被限制为指定的观测值数量。

- 4. 正确答案：d
  要读取 Excel 工作簿文件，SAS 必须在 DATA 步骤中接收以下信息：用于引用要读取的 Excel 工作簿的 libref、新 SAS 数据集的名称和位置（使用另一个 libref），以及要读取的 Excel 工作表名称。

- 5. 正确答案：d
  GETNAMES 语句指定 IMPORT 过程是否从输入文件第一行的数据值生成 SAS 变量名。默认值为 GETNAMES=YES。NO 指定 IMPORT 过程生成的 SAS 变量名为 VAR1、VAR2 等等。

- 6. 正确答案：b
  当您将 fileref 与单个外部文件关联时，您会在后续的 SAS 语句和命令中指定 fileref。

- 7. 正确答案：c
  SAS/ACCESS LIBNAME 语句通过指向其位置将 SAS 名称与 Microsoft Excel 工作簿文件关联。这样，Excel 工作簿就成为 SAS 中的一个新库，而工作簿中的工作表就成为该库中的单个 SAS 数据集。

- 8. 正确答案：d
  IMPORT 过程从外部数据源读取数据并将其写入 SAS 数据集。在分隔文件中，分隔符（例如空格、逗号或制表符）分隔数据值列。您也可以使用空格、逗号或制表符以外的分隔符。在这些情况下，PROC IMPORT 也会从外部数据源读取数据。您可以使用的分隔符例如是 & 符号。

- 9. 正确答案：b
  在 DATA 步骤中放置显式 OUTPUT 语句会覆盖自动输出，因此只有在执行显式 OUTPUT 语句时，观测值才会添加到数据集中。OUTPUT 语句会覆盖 DATA 步骤的默认行为。

## 第 5 章：识别和纠正 SAS 语言错误

- 1. 正确答案：a
  使用编辑器窗口时，要纠正程序中的错误，通常需要从回调缓冲区将提交的语句调回到编辑器窗口。更正错误后，您可以重新提交修订后的程序。但是，在此之前，最好先清除 SAS 日志中的消息，以免将旧错误消息与新消息混淆。请记住再次检查 SAS 日志，以验证您的程序是否正确运行。

- 2. 正确答案：d
  LABEL 语句中缺少引号会导致 SAS 错误解释程序中的语句。提交程序时，SAS 无法解析 PROC 步骤，并且活动窗口顶部会出现 PROC PRINT 运行消息。

- 3. 正确答案：c
  语法错误通常会导致 SAS 停止处理发生错误的步骤。提交包含错误的程序时，有关问题的消息也会出现在 SAS 日志中。检测到语法错误时，SAS 日志会显示单词 ERROR，标识错误的可能位置，并给出错误说明。

- 4. 正确答案：c
  语法错误是因为程序语句不符合 SAS 语言规则而发生的。语法错误（例如拼写错误的关键字）通常会阻止 SAS 执行发生错误的步骤。

- 5. 正确答案：b
  提交包含无效选项的 SAS 语句时，日志消息会通知您该选项无效或未被识别。您应该调回程序，删除或替换无效选项，根据需要检查语句语法，然后重新提交更正后的程序。

- 6. 正确答案：b
  DATA 步骤中包含拼写错误的关键字（dat 而不是 data）。但是，这是一种常见（且易于解释）的错误，因此 SAS 只生成警告消息，而不生成错误。

- 7. 正确答案：c
  此程序包含不平衡的引号。当存在不平衡的引号时，SAS 通常无法检测其所在语句的结束位置。仅添加一个引号并重新提交程序通常无法解决问题。SAS 仍然认为引号不平衡。要更正错误，您需要在调回、更正并重新提交程序之前解决不平衡的引号。

- 8. 正确答案：b
  没有 RUN 语句（或后续的 DATA 或 PROC 步骤），DATA 步骤不会执行，因此会继续运行。如果不平衡的引号后面跟着的代码相对较少，不平衡的引号也可能导致 DATA 步骤运行消息。测验问题中提到的其他三个问题也会在 SAS 日志中生成错误或警告。

- 9. 正确答案：c
  当程序语句遵循规则并执行，但结果不正确时，就会发生逻辑错误。您可以在 DATA 步骤中使用 PUTLOG 语句来帮助识别逻辑错误。

## 第 6 章：创建报告

- 1. 正确答案：c
  DATA= 选项指定要列出的数据集，ID 语句用指定的变量替换 Obs 列。VAR 语句指定变量并控制它们出现的顺序，WHERE 语句根据条件选择行。PROC PRINT 语句中的 LABEL 选项会导致 LABEL 语句中指定的标签显示出来。

- 2. 正确答案：a
  您使用 DATA= 选项指定要打印的数据集。LABEL 选项指定变量标签在输出中显示，而不是变量名。

- 3. 正确答案：d
  在 WHERE 语句中，IN 运算使您能够根据多个值选择观测值。您在括号中指定值，并用空格或逗号分隔。字符值必须用引号括起来，并且必须与数据集中的大小写相同。

- 4. 正确答案：c
  在 PROC SORT 步骤中，您指定 DATA= 选项来指定要排序的数据集。OUT= 选项指定输出数据集。必需的 BY 语句指定用于排序数据的变量或变量。

- 5. 正确答案：d
  如果您在 SUM 语句中指定了变量，则无需在 VAR 语句中命名变量，但可以命名。如果您选择不在 VAR 语句中命名变量，则 SUM 语句决定它们在输出中的顺序。

- 6. 正确答案：c
  BY 语句在 PROC SORT 中是必需的。没有它，PROC SORT 步骤会失败。但是，PROC PRINT 步骤会按要求打印原始数据集。

- 7. 正确答案：a
  列总计以与变量值相同的格式出现在报告末尾，因此 b 不正确。Work.Loans 按 Month 和 Amount 排序，因此 c 不正确。该程序同时对 Amount 和 Payment 求和，因此 d 不正确。

- 8. 正确答案：c
  为了确保复合表达式被正确求值，您可以使用括号对观测值进行分组：

  ```
  account='101-1092' or rate eq 0.095
  ```

  | OBS | Account | Amount | Rate | Months | Payment |
  |---|---|---|---|---|---|
  | 1 | 101-1092 | $22,000 | 10.00% | 60 | $467.43 |
  | 2 | 101-1731 | $114,000 | 9.50% | 360 | $958.57 |
  | 3 | 101-1289 | $10,000 | 10.50% | 36 | $325.02 |
  | 4 | 101-3144 | $3,500 | 10.50% | 12 | $308.52 |
  | 5 | 103-1135 | $8,700 | 10.50% | 24 | $403.47 |
  | 6 | 103-1994 | $18,500 | 10.00% | 60 | $393.07 |
  | 7 | 103-2335 | $5,000 | 10.50% | 48 | $128.02 |
  | 8 | 103-3864 | $87,500 | 9.50% | 360 | $735.75 |
  | 9 | 103-3891 | $30,000 | 9.75% | 360 | $257.75 |

  例如，从上面的数据集中，a 和 b 选择观测值 2 和 8（速率为 0.095 的那些）；c 不选择任何观测值；d 选择观测值 4 和 7（金额小于或等于 5000 的那些）。

- 9. 正确答案：d
  默认情况下，PROC PRINT 打印所有观测值和变量。会生成一个 Obs 列来标识观测值编号，变量和观测值按其在数据集中出现的顺序显示。




## 第 7 章：了解 DATA 步处理

- 1. 正确答案：b

  在编译阶段，会创建程序数据向量。程序数据向量包括两个自动变量 _N_ 和 _ERROR_。新 SAS 数据集的描述部分在编译阶段结束时创建。描述部分包括数据集名称、观测值和变量的数量，以及变量的名称和属性。观测值直到执行阶段才会被写入。

- 2. 正确答案：a

  语法检查可以检测许多常见错误，但无法验证变量的值或格式的正确性。

- 3. 正确答案：c

  除非另有指示，否则 DATA 步针对输入文件中的每条记录执行一次。

- 4. 正确答案：d

  其余变量初始化为缺失值。缺失的数值用句点表示，缺失的字符值用空格表示。

- 5. 正确答案：b

  _ERROR_ 的默认值为 0，表示没有数据错误。当发生错误时，无论是一个错误还是多个错误，该值都会设置为 1。

- 6. 正确答案：d

  默认情况下，在 DATA 步结束时，程序数据向量中的值作为一个观测值写入数据集。然后，控制权返回到 DATA 步的开头，自动变量 _N_ 的值加 1，并在编程语句中创建的变量的值重置为缺失值。自动变量 _ERROR_ 在必要时重置为 0。

- 7. 正确答案：a

  变量在 DATA 步中定义的顺序决定了变量在数据集中存储的顺序。

- 8. 正确答案：c

  当 SAS 无法检测语法错误时，DATA 步会编译，但不会执行。

- 9. 正确答案：d

  Bonus 变量的类型不正确。当存在不正确的变量类型时，SAS 会尝试自动转换为正确的变量类型。如果无法转换，SAS 将继续处理并生成包含缺失值的输出。

- 10. 正确答案：c

  FREQ 过程通过查看不同值来检测无效的字符和数值。您可以使用 PROC FREQ 识别任何未赋予预期值的变量。

- 11. 正确答案：d

  在 DATA 步的底部，编译阶段已完成，新 SAS 数据集的描述部分已创建。没有观测值，因为 DATA 步尚未执行。

## 第 8 章：BY 组处理

- 1. 正确答案：d

  当将 BY 语句与 SET 语句一起使用时，DATA 步会创建临时变量 FIRST. 和 LAST。它们不会存储在数据集中。

- 2. 正确答案：d

  在执行 BY 组处理之前，您的数据必须遵循某种模式。如果您的数据没有按某种模式排序或分组，BY 组处理会导致错误。

- 3. 正确答案：a

  在 DATA 步中，仅在 BY 组处理期间，临时变量 FIRST.variable 和 LAST.variable 可用于 DATA 步编程，但它们不会出现在输出数据集中。

- 4. 正确答案：c

  SORT 过程按变量 Type 的升序对数据 Cert.Credit 进行排序。除非按降序排序，否则无需在 PROC SORT 的 BY 语句中指定顺序。

- 5. 正确答案：b

  BY 组包括具有相同 BY 值的所有观测值。如果在 BY 语句中使用多个变量，则 BY 组是一组具有这些变量相同值组合的观测值。每个 BY 组都有变量的唯一值组合。

- 6. 正确答案：c

  SAS 通过查看每个观测值来确定 FIRST.variable。当观测值是 BY 组中的第一个时，SAS 将 FIRST.variable 的值设置为 1。这种情况发生在变量的值与前一个观测值不同时。对于 BY 组中的所有其他观测值，FIRST.variable 的值为 0。

- 7. 正确答案：a

  SORT 过程首先按变量 Day 对数据 Cert.Choices 进行排序，然后按 Flavor 升序排序，最后将排序后的数据集输出到 Work.Choices。

## 第 9 章：创建和管理变量

- 1. 正确答案：c

  程序 c 正确删除了 Finish 值为 **oak** 且 Price 值小于 200 的观测值。它还通过对观测值中的变量 Price 求和来创建 TotalPrice，然后在 DATA 步中使用 DROP 语句删除 Price。

- 2. 正确答案：c

  括号内的逻辑比较会先求值为真或假，然后再与其他表达式进行比较。在示例中，嵌套括号内的 AND 比较会先求值，然后再与 OR 比较进行比较。

- 3. 正确答案：b

  必须将字符值用引号括起来，并且必须以它们在数据集中出现的相同大小写来指定。值 OK 与 Ok 不相同，因此 IF-THEN 语句不会更改 Count 的值。

- 4. 正确答案：d

  变量的长度由其在 DATA 步中的第一次引用确定。在创建新字符变量时，SAS 分配的存储空间字节数等于对该变量引用中的字符数。对新变量的第一次引用也可以通过 LENGTH 语句或赋值语句进行。

- 5. 正确答案：a

  您可以编写多个 ELSE 语句来指定一系列互斥条件。ELSE 语句必须紧跟在程序中的 IF-THEN 语句之后。ELSE 语句仅在前一个 IF-THEN/ELSE 语句为假时执行。

- 6. 正确答案：a

  新变量的长度由 DATA 步中的第一次引用确定，而不是由数据值决定。在此示例中，Type 的长度由值 Fixed 决定。LENGTH 语句位置不正确；它必须在 DATA 步中对该变量的任何其他引用之前出现。您可以对数据集运行 PROC CONTENTS 以查看每个变量的长度。

- 7. 正确答案：b

  要选择变量，可以在任何 DATA 步中使用 DROP 或 KEEP 语句。您还可以在任何 DATA 或 PROC 步中在数据集名称后使用 DROP= 或 KEEP= 数据集选项。但是，不能在 PROC 步中使用 DROP 或 KEEP 语句。

- 8. 正确答案：b

  变量 Age、Weight 和 Group 通过 SET 语句中的 KEEP= 选项指定。在读取 Cert.Fitness 时，Age、Weight 和 Group 是创建 Work.Cardiac 的变量。变量 Age 和 Group 在 DATA 语句的 DROP= 选项中指定。Age 和 Group 从 Work.Cardiac 中删除。

- 9. 正确答案：a

  您在 DATA 语句中指定要创建的数据集。DROP= 数据集选项防止变量写入数据集。因为您在处理数据时使用了变量 OrdTime，所以不能在 SET 语句中删除 OrdTime。如果在 SET 语句中使用 KEEP= 选项，则必须将 OrdTime 列为要保留的变量之一。

## 第 10 章：合并 SAS 数据集

- 1. 正确答案：a

  此示例是一对一匹配的情况，需要多个 SET 语句。当出现同名变量时，从第二个数据集读取的值将替换从第一个数据集读取的值。此外，新数据集中的观测值数量等于最小原始数据集中的观测值数量。

- 2. 正确答案：b

  这是一个连接的情况，需要在 SET 语句中列出数据集名称，并在 BY 语句中列出一个或多个 BY 变量。请注意，每个 BY 组中的观测值按数据集和 BY 变量列出的顺序依次读取。新数据集包含所有输入数据集中的所有变量，以及所有输入数据集中的记录总数。

- 3. 正确答案：a

  连接将一个数据集中的观测值追加到另一个数据集。新数据集包含所有输入数据集中的记录总数，因此 b 不正确。所有输入数据集中的所有变量都出现在新数据集中，因此 c 不正确。

- 4. 正确答案：a

  连接的数据集按 SET 语句中列出的顺序依次读取。Work.Reps 中的第二个观测值不包含 Sale 的值，因此该变量显示缺失值。（注意，如果合并数据集，第二个观测值的 Sale 值为 $30,000。）

- 5. 正确答案：b

  如果在多个输入数据集中具有同名变量，则该变量首次出现的数据集中的值会被后续数据集中同名变量的值覆盖。

- 6. 正确答案：c

  DATA 步使用 IN= 数据集选项和子集 IF 语句从输出数据集中排除未匹配的观测值。因此，包含未匹配观测值的 a 和 b 不正确。

- 7. 正确答案：d

  匹配合并使用后续数据集中的同名变量覆盖第一个数据集中的同名变量。要防止覆盖，请使用 MERGE 语句中的 RENAME= 数据集选项重命名变量。

- 8. 正确答案：c

  两个输入数据集未按 BY 变量的值排序，因此 DATA 步会产生错误并停止处理。

- 9. 正确答案：c

  在此示例中，新数据集为每个唯一的 ID 值包含一个观测值。新数据集如下所示。





| 观测数 | ID | 姓名 | 部门 | 项目 | 工时 |
|---|---|---|---|---|---|
| 1 | 000 | 米格尔 | A12 | 文档 | . |
| 2 | 111 | 弗雷德 | B45 | 调查 | 35 |
| 3 | 222 | 戴安娜 | B45 | 文档 | 40 |
| 4 | 777 | 史蒂夫 | | | 0 |
| 5 | 888 | 莫妮克 | A12 | 文档 | 37 |
| 6 | 999 | 维恩 | D03 | 调查 | . |

- 10. 正确答案：a

在新数据集中，第三个观测值是ID号为2（凯莉·温莎）的第二个观测值。奖金的值从前一个观测值保留下来，因为BY变量的值未更改。新数据集如下所示。

| 观测数 | ID | 姓名 | 销售额 | 奖金 |
|---|---|---|---|---|
| 1 | 1 | 内·容 | $28,000 | $2,000 |
| 2 | 2 | 凯莉·温莎 | $30,000 | $4,000 |
| 3 | 2 | 凯莉·温莎 | $40,000 | $4,000 |
| 4 | 3 | 朱利奥·梅拉兹 | $15,000 | $3,000 |
| 5 | 3 | 朱利奥·梅拉兹 | $20,000 | $3,000 |
| 6 | 3 | 朱利奥·梅拉兹 | $20,000 | $3,000 |
| 7 | 3 | 朱利奥·梅拉兹 | $25,000 | $3,000 |
| 8 | 4 | 理查德·克拉比尔 | $35,000 | $2,500 |

## 第11章：使用DO循环处理数据

- 1. 正确答案：c

DO循环是DATA步语句，不能与PROC步联合使用。

- 2. 正确答案：c

迭代次数由DO语句的停止值确定，在此例中为12。

- 3. 正确答案：a

使用DO循环从1开始执行重复计算，循环15次。

- 4. 正确答案：d

在DO循环的第15次迭代结束时，Year的值递增至2005。由于该值超过了停止值，DO循环结束。在DATA步底部，当前值被写入数据集。

- 5. 正确答案：b

OUTPUT语句覆盖了DATA步末尾的自动输出。在DO循环的最后一次迭代中，Year的值2004被写入数据集。

- 6. 正确答案：d

观测数基于OUTPUT语句执行的次数。新数据集有20个观测值，每次DO循环迭代对应一个。

- 7. 正确答案：b

将每月计算放在一个DO循环中，该DO循环嵌套在另一个为每年迭代一次的DO循环内。此处未使用DO WHILE和DO UNTIL语句，因为所需迭代次数是固定的。非迭代DO组将无用。

- 8. 正确答案：a

DO UNTIL条件在循环底部求值，因此封闭的语句至少执行一次。

- 9. 正确答案：c

因为DO WHILE循环在循环顶部求值，所以你需要指定执行封闭语句必须满足的条件。

- 10. 正确答案：a

当Distance的值等于或大于250时，WHILE表达式导致DO循环停止执行。

## 第 12 章：SAS 格式和输入格式

- 1. 正确答案：c

如果未指定LIBRARY=选项，格式将存储在名为Work.Formats的默认格式目录中。libref Work表示存储在Work.Formats中的任何格式都是临时格式；它仅在当前SAS会话中存在。

- 2. 正确答案：a

要将格式存储在永久目录中，首先编写LIBNAME语句将libref与将存储目录的SAS数据库关联。然后向PROC FORMAT语句添加LIB=（或LIBRARY=）选项，指定目录的名称。

- 3. 正确答案：d

如果使用VALUE语句创建的格式适用于字符变量，则其名称必须以美元符号($)开头。

- 4. 正确答案：b

PROC FORMAT语句后需要一个分号。VALUE语句以关键字VALUE开头，并在定义所有标签后以分号结束。

- 5. 正确答案：d

可以列出用逗号分隔的值，但列表必须包含全数值或全字符值。数据集变量要么是数值型，要么是字符型。

- 6. 正确答案：d

指定标签时，将其用引号括起来，并将标签限制为32,767个字符。

- 7. 正确答案：d

MISS和MISSING是无效关键字，且LOW不包含缺失数值。关键字OTHER可在VALUE语句中用于标记缺失值以及未明确包含在某个范围内的任何值。

- 8. 正确答案：b

通过将FORMAT语句放在DATA步中，可以将定义的格式永久关联到变量。

- 9. 正确答案：b

要将用户定义的格式与变量关联，请在FORMAT语句中使用格式名称时在其末尾加上句点。

- 10. 正确答案：d

向PROC FORMAT语句添加关键字FMTLIB将显示目录中所有格式的列表，以及它们值的描述。

## 第13章：SAS日期、时间和日期时间值

- 1. 正确答案：c

SAS日期值是从1960年1月1日到给定日期的天数。

- 2. 正确答案：d

除了跟踪时间间隔外，SAS日期和时间值还可以像其他数值一样用于计算。这使得涉及日期的值的计算比其他编程语言更容易。

- 3. 正确答案：b

SAS会自动处理闰年。

- 4. 正确答案：d

SAS导入格式MMDDYYw.读取诸如10222001、10/22/01或10-22-01之类的日期。在此例中，字段宽度为八。

- 5. 正确答案：b

TIMEw.导入格式的最小可接受字段宽度为五。如果指定的w值小于五，则会在SAS日志中收到错误消息。

- 6. 正确答案：d

在日期时间表达式的时间值中，必须使用分隔符来分隔小时、分钟和秒的值。

- 7. 正确答案：b

要计算两个日期之间跨越的天数，请用最后一天减去第一天并加一。由于SAS日期值是数值，因此可以轻松用于计算。

## 第14章：使用函数操作数据

- 1. 正确答案：b

执行此DATA步时，SAS会自动将PayRate的字符值转换为数值，以便进行计算。每当数据自动转换时，一条消息会写入SAS日志，说明转换已发生。

- 2. 正确答案：b

使用INPUT函数显式将字符值转换为数值。请务必选择能够读取值形式的导入格式。

- 3. 正确答案：d

使用PUT函数显式将数值转换为字符值。请务必选择能够读取值形式的格式。

- 4. 正确答案：a

SCAN函数用于从字符值中提取单词，当你知道单词的顺序、它们的位置不固定，并且单词由某个分隔符标记时。在此例中，您不需要指定分隔符，因为空格和逗号是默认分隔符。

- 5. 正确答案：d

当您知道要从字符值中提取的子字符串的确切位置时，SUBSTR函数最适用。您指定起始位置和要提取的字符数。

- 6. 正确答案：c

如果SUBSTR函数位于赋值语句的左侧，则它替换变量值。当位于右侧时（如问题5所示），该函数提取子字符串。

- 7. 正确答案：b

TRIM函数删除字符值末尾的空格。在此例中，必须从FirstName的值中删除多余空格。虽然答案c也有效，但变量LastName的额外TRIM函数是不必要的。由于LENGTH语句，FullName的所有值都填充到40个字符。

- 8. 正确答案：d

在子集IF语句中使用INDEX函数，将字符串用引号括起来。只有函数定位字符串并返回大于0的值的观测值才会写入数据集。

## 第15章：生成描述性统计

- 1. 正确答案：c





默认情况下，MEANS 过程生成 n、均值、最小值、最大值和标准差。

- 2. 正确答案：d

  要指定 PROC MEANS 分析的变量，请添加 VAR 语句并列出变量名。

- 3. 正确答案：a

  与 Age、Height 或 Weight 不同，IDnum 的值不太可能产生任何有用的统计信息。

- 4. 正确答案：a

  与 CLASS 处理不同，BY 组处理要求您的数据已按 BY 变量的顺序编入索引或排序。在将 PROC MEANS 与 BY 组一起使用之前，您可能需要先运行 SORT 过程。

- 5. 正确答案：b

  CLASS 语句生成一个大表，而 BY 组处理创建一系列小表。CLASS 语句中变量的顺序决定了它们在输出表中的顺序。

- 6. 正确答案：d

  您可以使用 PROC MEANS 或 PROC SUMMARY 来创建表。在 PROC SUMMARY 语句中添加 PRINT 选项会生成与使用 PROC MEANS 相同的报告。

- 7. 正确答案：c

  默认情况下，PROC FREQ 为数据集中的所有变量创建表。

- 8. 正确答案：c

  连续值和唯一值都可能导致冗长且无意义的表。频数分布最适合用于分类值。

- 9. 正确答案：d

  星号用于连接双向 TABLES 语句中的变量。第一个变量构成表格行。第二个变量构成表格列。

- 10. 正确答案：d

  星号用于连接交叉表中的变量。此表中仅显示单元格百分比。NOFREQ 选项抑制单元格频数，NOROW 选项抑制行百分比，NOCOL 选项抑制列百分比。

## 第 16 章：创建输出

- 1. 正确答案：d

  只要为要创建的每种输出类型打开 ODS 目标，就可以生成任意数量的输出类型。

- 2. 正确答案：a

  在 Windows 操作环境和 UNIX 的 SAS 窗口环境中，默认会创建 HTML 输出，因此这些语句会创建 HTML 和 PDF 输出。

- 3. 正确答案：a

  默认情况下，在 Windows 操作环境和 UNIX 的 SAS 窗口环境中，SAS 程序会生成 HTML 输出。如果您只想要 RTF 输出，最好在创建 RTF 输出之前关闭 HTML 目标，因为打开的目标会占用系统资源。

- 4. 正确答案：c

  在 HTML 输出打开时运行多个过程时，过程输出会追加到同一个正文文件中。

- 5. 正确答案：a

  CONTENTS= 选项创建包含指向正文文件 D:\Output\body.html 链接的目录。

- 6. 正确答案：b

  目录包含每个生成输出的过程的带编号标题。

- 7. 正确答案：c

  FRAME= 选项创建一个集成目录和正文文件的 HTML 文件。

- 8. 正确答案：b

  在文件规范中指定 URL= 子选项可提供 ODS 在其创建的链接中使用的 URL。指定简单（单名称）URL 会创建指向文件的相对链接地址。

- 9. 正确答案：c

  您可以通过在 ODS HTML 语句中使用 STYLE= 选项来更改 HTML 输出的外观。样式名称不需要加引号。

- 10. 正确答案：d

  您使用 PATH= 选项来指定存储 HTML 文件的位置。使用 PATH= 选项时，无需为正文、目录或框架文件指定完整路径名。

## 索引

### 特殊字符

- _ERROR_ 自动变量
  - DATA 步迭代和 117
  - 功能 112
  - 初始化变量 115
- _N_ 自动变量
  - DATA 步处理和 116
  - 功能 112
- $w. 格式 213

### A

- AND 运算符
  - 示例 153
  - 在 SAS 表达式中 143
  - 在 WHERE 语句，PRINT 过程中 82
- APPEND 过程
  - 功能 165
  - 追加数据集 165
- 函数中的参数 241
- SAS 表达式中的算术运算符 142
- 赋值语句 144
  - 条件处理 152
  - 日期常量 145
  - 示例 144
  - 定位 SUBSTR 函数 268
  - 中的 SAS 表达式 142
- 星号 (*) 312
- 属性
  - 另请参阅 变量属性

### B

- BEST12. 格式 247
- BESTw. 格式 300
- DO 语句中的 BY 子句 200
- BY 组 129
- BY 语句
  - DESCENDING 选项 174
  - 与 组处理 134, 302
  - 匹配合并数据集 165, 172
  - PRINT 过程 89, 91
  - SORT 过程 87, 174
  - 语法 302
- BY 值 129
- BY 变量 129
- BY 组处理
  - BY 组 129
  - BY 值 129
  - BY 变量 129
  - DATA 步 129
  - 确定 FIRST 和 LAST 变量 132
  - FIRST.variable 131
  - LAST.variable 131
  - 排序观测值 130

### C

- 计算
  - 日期和时间中的 233
- 大小写敏感
  - 格式值 218
- CATX 函数
  - 功能 274
  - 语法 274
- CEIL 函数 287
- 字符串 66
  - PUT 语句 66
  - 搜索 275, 277
  - 指定分隔符 264
  - 测试程序 66
- 字符变量
  - 删除尾随空格 272, 273
  - 替换 268
  - 搜索字符串 275
- 字符到数值转换 242, 243
- CLASS 语句，MEANS 过程 301
- 清理数据 121
- CLM 统计量 297
- 列
  - 另请参阅 变量
- 合并数据集 165
  - 通过追加 165
  - 通过串联 165, 170
  - 通过匹配合并 165, 171
  - 通过一对一读取 165, 166
  - 排除未匹配的观测值 183
  - 方法 165
  - 重命名变量 181
- COMMA9. 输入格式 246
- COMMA9.2 格式 214
- COMMAw.d 格式 213
- 常见错误
  - 缺少 RUN 语句 60
  - 缺少分号 (;) 61
  - 引号不匹配 61
- 编译阶段 (DATA 步)
  - 数据集变量 112
  - 数据集的描述部分 113
  - 诊断中的错误 120
  - 匹配合并处理 176
  - 程序数据向量 112
  - 语法检查 112
- 串联数据集 165, 170, 171
- 串联运算符 (||) 247
- 条件处理
  - 分配变量值 152
  - 赋值语句 152
  - DO 组 193
  - DO 循环 204
  - 提供替代操作 154
  - PUT 语句和 67
  - 测试程序 67, 155
- CONTAINS 运算符 82
- CONTENTS 过程
  - 读取 Microsoft Excel 数据 48
  - 查看库内容 28
- 转换数据
  - 另请参阅 数据转换
- CROSSLIST 选项，TABLES 语句 (FREQ) 315
- CSS 统计量
  - MEANS 过程 297
- CV 统计量
  - MEANS 过程 297

### D

- 数据清理 121
- 数据转换 242
  - 字符到数值 243
  - 小写 280
  - 数值到字符 242
  - 数值到字符转换 247
  - 大写 279
- 数据集
  - 另请参阅 合并数据集
  - 另请参阅 匹配合并数据集
  - BY 组处理 134
  - 数据部分 19
  - 描述部分 16, 113
  - 删除和保留变量 156
  - 迭代处理数据 203
  - 操作数据 146
  - 缺失值 20
  - 命名 44
  - 命名约定 12
  - 观测值 (行) 19
  - 读取 45
  - 通过系统选项指定观测值 85
  - 使用 MEANS 过程汇总 304
  - 测试程序 66
  - 变量属性 17, 112
  - 变量和 20
- DATA 步
  - BY 组处理 129
  - 检查处理 42
  - 编译阶段 176
  - 创建/修改变量 142
  - 调试 120
  - 执行阶段 176
  - 功能 109
  - 迭代 117
  - 操作数据 146
  - 命名数据集 44
  - 读取 Microsoft Excel 数据 48, 51
  - 提交 42
  - 语法 44
  - 写入 44, 51
- 数据验证 121
- DATDIF 函数 249, 261
- DATE 函数 249, 257
- DATE7. 格式 214
- DATE9. 格式 214, 251, 252
- 日期和时间
  - 在计算中 233
  - 输入格式支持 229
  - 使用函数操作 227
- DATETIMEw. 格式 299
- DATETIMEw. 输入格式 232
- DATEw. 格式
  - 示例 213, 229
- DATEw. 输入格式
  - 功能 231
  - 语法 231
- DAY 函数
  - 功能 240
  - 操作日期值 250
  - 语法 250
  - 典型用途 249
- 调试
  - 清理数据 121





- 编译阶段诊断错误 120
- 执行阶段诊断错误 121
- 验证数据 121
- 小数位数，限制 300
- DELETE 语句示例 155
- 在 IF-THEN 语句中 155
- SCAN 函数的分隔符 264 指定多个 265
- DESCENDING 选项 BY 语句，SORT 过程 87

- 描述性统计 295
- 创建汇总数据集 304
- 创建列表格式的表 314
- 使用 BY 语句进行分组处理 302
- 使用 CLASS 语句进行分组处理 301
- 限制小数位数 300
- 过程语法 296
- 生成频数表 305, 310, 312
- 选择统计量 297
- 在 FREQ 过程中指定变量 310
- 在 MEANS 过程中指定变量 301

- DO 组缩进 201
- 迭代处理数据 200
- 嵌套 201
- DO 循环条件执行 204
- 构造 196
- 递减 199
- 功能 198
- 索引变量 199, 202
- 嵌套 201
- 指定一系列项目 200
- DO 语句 另请参阅 迭代 DO 语句
- BY 子句 200
- 分组语句 193
- DO UNTIL 语句 204
- DO WHILE 语句 功能 204, 205 语法 205
- 文档目标 324
- 格式名称中的美元符号 ($) 218
- 名称文字和 49, 52
- DOLLAR10.2 格式 214
- DOLLAR8.2 格式 214
- DOLLAR9.2 格式 214
- DOLLARw.d 格式 213
- DROP 语句 157
- DROP= 数据集选项 确定何时指定 46
- 选择变量 156

### E

- END 语句 分组语句 193
- 文件结束标记 119
- 引擎 另请参阅 SAS 引擎
- 错误处理 61
- 纠正常见错误 60
- 错误类型 59
- IF-THEN/ELSE 语句 67
- 在 DATA 步骤编译阶段 120
- 在 DATA 步骤执行阶段 121
- 解释消息 59
- 无效选项 71
- 重新提交修订的程序 61
- 分号错误 68
- 不平衡的引号 69, 70
- 验证或清理数据 121
- Excel 数据 另请参阅 Microsoft Excel 数据
- 执行阶段 (DATA 步骤) 在其中诊断错误 121
- 处理结束操作 116, 119
- 文件结束标记 119
- 初始化变量 115
- 输入数据 115
- DATA 步骤的迭代 117
- 匹配合并处理 176
- 表达式 144
- 另请参阅 SAS 表达式
- 外部文件 读取整个文件 44

### F

- FILENAME 语句 从外部文件创建数据集 34
- 命名数据集 44
- 语法 34
- filerefs 与外部文件关联 34
- 其中的完全限定文件名 34
- 文件 另请参阅 SAS 文件
- FIND 函数示例 278
- 功能 277
- 语法 277
- FIRST 变量示例 132
- FIRSTOBS= 系统选项 83
- FLOOR 函数 287
- FMTLIB 关键字 221
- FOOTNOTE 语句 取消 97
- 示例 96
- 修改 97
- 69 中的引号
- 在列表报告中指定 95
- FORMAT 过程 FMTLIB 关键字 221
- 功能 215, 216
- 调用 216
- LIBRARY= 选项 216
- 语法 216
- VALUE 语句 217, 218, 220
- FORMAT 语句 将格式分配给变量 220, 236
- 格式化日期 251, 252
- 功能 211
- 语法 211
- 格式 18
- 分配永久 236
- 分配给变量 220, 236
- 小数位数 214
- 定义唯一 217
- 示例 214
- 字段宽度 213
- 用于变量 211
- 功能 211
- 永久分配 102
- 指定 213
- 存储 216
- 永久存储 216
- 写入数值 300
- 正斜杠 (/) 指定多个分隔符 265
- FRAME= 选项语法 330
- FREQ 过程 另请参阅 TABLES 语句，FREQ 过程
- 检测无效数据 121
- 生成频数表 305, 310, 312
- 指定变量 310
- 抑制表信息 317
- 语法 121, 306
- 频数表 以列表格式创建 314
- n 向 305, 312
- 单向 305, 310
- 抑制信息 317
- 双向 312
- 函数 参数 241
- 数组和 241
- 字符到数值转换 243
- 转换数据 242
- 操作日期/时间值 227
- 语法 241
- 目标变量和 242
- 变量列表 241

### G

- 使用 BY 语句进行分组处理 134, 302
- 使用 CLASS 语句 301

### H

- HIGH 关键字 218
- HTML 目标 324
- HTML 链接和路径选项 URL= 子选项 331
- HTML 输出 HTML 的外观 334
- 框架文件 330
- 链接和路径选项 331, 333
- ODS 概述 324
- 概述 326
- 指定链接和路径 331
- 目录 328, 330
- HTML 目录 CONTENTS= 选项 330
- 连字符 (-) 265
- 假设检验 297

### I

- ID 语句，PRINT 过程 BY 语句和 91
- VAR 语句和 79
- IF-THEN 语句 有条件地分配值 152
- 清理数据 123
- DELETE 语句在其中 155
- DO 组 193
- ELSE 语句 154
- 示例 152
- 用于标记错误 67
- 语法 152
- 测试程序 65
- IN= 数据集选项 183
- DO 组缩进 201
- INDEX 函数 功能 275 语法 275
- DO 循环中的索引变量 199, 202
- 格式化输入 18
- 组件 229
- 读取日期和时间 229
- 初始化变量 115, 148
- 输入缓冲区 117
- INPUT 函数 字符到数值转换 242, 245
- 示例 246
- 语法 245
- INT 函数 288
- INTCK 函数示例 259
- 功能 249, 259
- 语法 259
- INTNX 函数 249, 260
- 无效数据 121
- 无效选项 71
- 迭代 DO 语句 204
- 条件执行 204
- 嵌套 DO 循环 201

### K

- KEEP 语句 157
- KEEP= 数据集选项 确定何时指定 46
- 选择变量 156
- KURTOSIS 统计量，MEANS 过程 297

### L

- LABEL 选项，PRINT 过程 100
- LABEL 语句 在多个中分配标签 101
- 在单个中分配标签 102
- 示例 101
- 功能 100
- 语法 100
- 标签 分配描述性 100
- 为变量分配 18
- 分配永久 102
- LAST 变量示例 132
- LCLM 统计量，MEANS 过程 297
- 前导空格，删除 274
- LEFT 函数 272
- LENGTH 语句示例 150
- 功能 149, 265
- 长度，变量 18, 265
- LIBNAME 语句 分配 librefs 27
- 定义 SAS 库 26
- 引用其他格式的文件 27
- 语法 26
- 库 另请参阅 SAS 库
- LIBRARY= 选项，FORMAT 过程 216
- librefs 分配 25, 26
- 已定义 11
- 生命周期 27
- 验证 27
- LIST 选项，TABLES 语句 (FREQ) 314
- 列表报告 创建 297
- 为其创建表 314
- 格式化数据值 211
- 生成列总计 88
- 标识观测值 78
- 选择观测值 298
- 选择变量 77
- 排序数据 86
- 指定脚注 95
- 指定标题 95
- 逻辑错误 PUTLOG 语句 63
- SAS 表达式中的逻辑运算符 143
- LOW 关键字 218
- LOWCASE 函数 277, 280

### M

- 标记语言系列目标 324
- 匹配合并数据集 175
- 编译阶段 176
- 示例 173
- 执行阶段 176
- 功能 165, 171
- 处理缺失值 178
- 处理未匹配的观测值 178
- 选择数据 172
- MAX 统计量 MEANS 过程 297, 304
- MAXDEC= 选项，MEANS 过程 300
- MDY 函数示例 256
- 功能 249
- 缺失值 256
- MEAN 统计量 MEANS 过程 297, 304
- MEANS 过程 BY 语句 302
- CLASS 语句 301
- 创建汇总数据集 304
- 描述性统计 297
- 检测无效数据 121, 122
- 功能 295
- 假设检验 297
- 支持的关键字 297
- 限制小数位数 300
- MAXDEC= 选项 300
- OUTPUT 语句 304
- 分位数统计量 297
- 选择统计量 297
- 指定变量 301
- 语法 122, 296
- VAR 语句 122, 301
- MEDIAN 统计量，MEANS 过程 297
- MERGE 语句 匹配合并数据集 165, 171
- RENAME= 数据集选项 182
- RETAIN 语句和 148
- 语法 172
- Microsoft Excel 数据 53
- CONTENTS 过程 48
- 创建工作表 53
- DATA 语句 48, 51
- 名称文字 51
- PRINT 过程 48, 52
- 引用工作簿 49
- RUN 语句 48, 52
- SET 语句 48
- 读取步骤 47
- WHERE 语句，DATA 步骤 51
- 编写 DATA 步骤 51
- MIN 统计量 MEANS 过程 297, 304
- 匹配合并处理中的缺失值 178
- MDY 函数和 256
- 概述 20
- MMDDYY10. 格式 214
- MMDDYY8. 格式 214
- MMDDYYw. 格式 213
- MMDDYYw. 格式化输入示例 229
- 功能 229
- 语法 229
- MODE 统计量 MEANS 过程 297
- MONTH 函数示例 251
- 功能 240
- 操作日期值 250
- 语法 250
- 典型用途 249

### N

- N 统计量 MEANS 过程 297, 304
- n 向频数表 305, 312
- 变量命名约定 17
- SAS 数据集 12
- 嵌套 DO 组 201
- DO 循环 201
- NMISS 统计量 MEANS 过程 297
- NOCOL 选项，TABLES 语句 (FREQ) 318
- NOCOM 选项，TABLES 语句 (FREQ) 312
- NOFREQ 选项，TABLES 语句 (FREQ) 318
- NOOBS 选项，PRINT 过程 78
- NOPERCENT 选项，TABLES 语句 (FREQ) 318
- NOROW 选项，TABLES 语句 (FREQ) 318
- NOT 运算符 153
- 数值到字符转换 242, 247

### O

- OBS= 选项，OPTIONS 语句 44
- OBS= 系统选项 83
- 观测值 19
- 另请参阅 合并数据集
- 从多个数据集合并 165
- 为 DO 循环迭代创建 199
- 删除 155
- 标识 78
- 测试程序时限制 125
- 在列表报告中选择 80
- 选择匹配 184
- 通过系统选项指定 83
- 未匹配 178, 183
- 显式写入 54
- ODS _ALL_ CLOSE 语句 325
- ODS 目标 324
- ODS EXCEL 目标 TAGATTR= 样式 343
- ODS EXCEL 语句语法 342
- ODS HTML CLOSE 语句语法 325
- ODS HTML 语句语法 326
- 目录语法 328
- ODS LISTING CLOSE 语句 325
- ODS PDF 目标 打开和关闭语句 336





- 目录 336
- ODS PDF 语句
  - 语句 336
  - 语法 335
- ODS RTF
  - RTF 格式 341
  - RTF 图形 341
- ODS RTF 目标
  - 打开和关闭语句 341
- ODS RTF 语句
  - 语法 340
- ODS 语句 324
- 一对一读取数据集
  - 示例 169
  - 功能 165, 166, 167
  - 选择数据 166
- 单向频数表 305, 310
- 操作数 142
- 运算符
  - 连接 247
  - 定义 142
  - 在 SAS 表达式中 142
  - 逻辑 143
- OR 运算符
  - 示例 153
  - 在 SAS 表达式中 143
  - 在 WHERE 语句, PRINT 过程中 82
- OTHER 关键字 218
- 输出传递系统 (ODS)
  - 优势 324
  - EXCEL 342, 343
  - HTML 支持 326, 328
  - 打开和关闭目标 324
  - PDF 335, 336, 339
  - RTF 340, 341
- 输出目标 324
- OUTPUT 语句
  - 为 DO 循环迭代创建 199
  - 功能 54
  - 语法 54
- OUTPUT 语句 (MEANS) 304
- OUTPUT 语句, MEANS 过程
  - 功能 304
  - 语法 304

## P

- P1 统计量, MEANS 过程 297
- P10 统计量, MEANS 过程 297
- P25 统计量, MEANS 过程 297
- P5 统计量, MEANS 过程 297
- P50 统计量, MEANS 过程 297
- P75 统计量, MEANS 过程 297
- P90 统计量, MEANS 过程 297
- P95 统计量, MEANS 过程 297

## Q

- Q1 统计量, MEANS 过程 297
- Q3 统计量, MEANS 过程 297
- QRANGE 统计量, MEANS 过程 297
- QTR 函数
  - 功能 240
  - 操作日期值 250
  - 语法 250
  - 典型用途 249
- 分位数统计量 297
- 引号
  - 常见错误 69
  - 格式名称和 218
  - 逻辑操作 153
  - 数值到字符转换 247
  - 读取 Microsoft Excel 数据 49

## R

- 范围统计量
  - MEANS 过程 297
- RENAME= 数据集选项 182
- 重命名变量 181
- RETAIN 语句
  - 初始化求和变量 148
  - 语法 148
- RIGHT 函数 272
- ROUND 函数 289
- 行
  - 另见 观测值
- RTF 目标 324
- RUN 语句
  - 读取 Microsoft Excel 数据 48, 52

## S

- SAS 引擎 28
- SAS 表达式 142
  - 累计总计 147
  - 算术运算符在 142
  - 逻辑运算符在 143
  - 指定复合 82
  - 在列表报告中指定 81
- SAS 文件 11
  - 命名约定 12
  - 引用 11
  - 在其他格式中引用 27
  - 存储 10
  - 临时 12
  - 两级名称 11, 25, 27
- SAS 格式
  - 另见 格式
- SAS 输入格式
  - 另见 输入格式
- SAS 库 10
  - 创建 10
  - 定义 10, 25
  - 删除 10
  - 存储 SAS 文件 10
  - 查看 28
  - 查看库内容 28
- SAS 日志 7, 247
  - 清除 61
  - 重新提交修订的程序 62
- SAS 程序
  - DATA 步处理 109
  - 错误处理 59
  - 处理 6
  - 重新提交修订的 61
  - 处理结果 7
  - SAS 日志 7
- SAS 会话
  - 库引用寿命和 27
- SAS 语句
  - 另见 赋值语句
  - DO 组 193
  - 重复执行 196
- SAS/ACCESS 引擎 28
- SAS/ACCESS LIBNAME 语句
  - 命名数据集 44
  - 语法 48
- Sashelp 库 10
- Sasuser 库 10
- SCAN 函数
  - 功能 263
  - 指定分隔符 264
  - 指定变量长度 265
  - SUBSTR 函数相比 271
  - 语法 264
- 语义错误 59
- 分号 (;)
  - 常见错误 68
- SET 语句
  - BY 语句和 301
  - 连接数据集 165, 170
  - DATA 步处理 115, 117
  - 一对一读取 165, 166
  - 读取数据集 45
  - 读取 Microsoft Excel 数据 48, 51
  - RETAIN 语句和 148
  - 语法 45
- 偏度统计量, MEANS 过程 297
- SORT 过程
  - BY 语句 87, 174
  - 示例 86
  - 在列表报告中排序数据 86
  - 语法 86
- 统计量
  - 分位数 297
  - 汇总 304
- 标准差统计量
  - MEANS 过程 297, 304
- 标准差统计量, MEANS 过程 297
- 标准误统计量
  - MEANS 过程 297
- STEP 语句 51
- 存储
  - 格式 216
  - SAS 文件 10
- 字符串
  - 另见 字符串
- STYLE= 选项
  - 语法 334, 339
- 子集数据 155
- 子集 IF 语句
  - 示例 151
  - 查找年份 252
  - 功能 47
  - 选择匹配的观测值 184
  - 语法 151
- SUBSTR 函数
  - 功能 247, 266
  - 定位 268
  - 替换文本 268
  - SCAN 函数相比 271
  - 语法 266
- 小计变量 89, 311
- 求和语句
  - 累计总计 147
  - DO 循环和 197
  - 语法 147
- SUM 语句, PRINT 过程
  - 创建自定义布局 91
  - 生成列总计 88
  - 请求小计 89
  - 语法 88
- 权重和统计量
  - MEANS 过程 297
- 语法错误 59
- 系统选项
  - 指定观测值 83

## T

- T 统计量
  - MEANS 过程 297
- TABLES 语句, FREQ 过程 121
  - 创建 n-way 表 312
  - 创建 one-way 表 310
  - 创建 two-way 表 312
  - CROSSLIST 选项 315
  - 示例 311
  - LIST 选项 314
  - NOCOL 选项 318
  - NOCUM 选项 312
  - NOFREQ 选项 318
  - NOPERCENT 选项 318
  - NOROW 选项 318
  - 语法 310, 312
- 目标变量
  - 定义 242
  - 缺失值和 256
- 临时变量 183, 301
- 测试程序
  - 字符串 66
  - 条件处理 67, 155
  - 数据集变量 66
  - 假设检验 297
  - 限制观测值 125
  - PUT 语句 65
- TIME 函数 249
- TIMEw. 格式 229
- TIMEw. 输入格式 232
- TITLE 语句
  - 取消 97
  - 示例 95
  - 修改 97
  - 引号在 69
  - 在列表报告中指定 95
- TODAY 函数 249
- 尾随空格, 删除 272, 273, 274
- TRANWRD 函数 281
- TRIM 函数 273
- 双向频数表 312

## U

- UCLM 统计量, MEANS 过程 297
- UNIX 环境
  - SAS 库实现 10, 26
  - 存储文件 10
- 不平衡引号 69, 70
- 未匹配观测值
  - 排除 183
  - 处理 178
- UPCASE 函数 277, 279
- UPDATE 语句 148
- USS 统计量
  - MEANS 过程 297

## V

- 验证数据 121
- VALIDMEMNAME= 系统选项
  - 命名约定 15
- VALIDRNAME= 系统选项
  - 命名约定 13
- VALUE 语句, FORMAT 过程
  - 将格式分配给变量 220
  - 功能 217
  - HIGH 关键字 218
  - LOW 关键字 218
  - OTHER 关键字 218
  - 指定值范围 218
  - 语法 217
- VAR 语句
  - MEANS 过程 122, 297, 301, 304
  - PRINT 过程 77, 79
- 方差统计量
  - MEANS 过程 297
- 变量属性
  - 数据集 17, 112
  - 格式注意事项 18
  - 变量 20
- 变量
  - 累计总计 147
  - 分配格式 220, 236
  - 分配标签 18, 318
  - 有条件地分配值 152
  - 属性 17, 18
  - 创建或修改 142
  - 创建/修改 147
  - DO 组 193
  - 格式概述 18
  - 功能 20
  - 生成总计 88
  - 索引 199, 202
  - 输入格式概述 18
  - 初始化 115, 148
  - 标签 18
  - 长度 18, 265
  - 缺失值 20
  - 命名约定 13, 15, 17
  - 重命名 181
  - 请求小计 89, 311
  - 在列表报告中选择 77
  - 选择删除和保留 156
  - 在 FREQ 过程中指定 310
  - 在 MEANS 过程中指定 301
  - 指定长度 149
  - 子集数据 155
  - 求和 148
  - 目标 242, 256
  - 临时 183, 301
  - 测试程序 66
  - 类型 18

## W

- w. 格式 213
- w.d 格式 213
- w.d 输入格式 244
- WEEKDATEw. 格式 234
- WEEKDAYw. 函数 249, 252
- WHERE 语句, DATA 步
  - 自动转换和 244
  - 读取 Microsoft Excel 数据 51
- WHERE 语句, PRINT 过程
  - CONTAINS 运算符 82
  - 示例 82
  - 指定复合表达式 82
  - 指定表达式 81
  - 语法 80
- Windows 环境
  - SAS 库实现 10, 26
  - 存储文件 10
  - 不平衡引号 69
- WORDDATEx. 格式 235
- Work 库 10
- 显式写入观测值 54

## Y

- YEAR 函数
  - 示例 251
  - 功能 240
  - 操作日期值 250
  - 语法 250
  - 典型用途 249
- YRDIF 函数 249, 261

## Z

- z/OS 环境
  - SAS 库实现 10, 26
  - 不平衡引号 69, 70

