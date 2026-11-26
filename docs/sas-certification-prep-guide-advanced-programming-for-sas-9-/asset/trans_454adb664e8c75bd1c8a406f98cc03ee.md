

需要一个 SAS 程序。该程序将始终提交每日报告，并且如果是星期五，则会有条件地提交每周报告。此外，你可以创建并存储一个宏来自动化此过程，每天只需提交以下代码：

```
%reports
```

## Objectives

在本章中，你将学习如何

- 定义和调用简单宏
- 描述宏处理器在宏编译和执行期间执行的基本操作
- 使用系统选项进行宏调试
- 解释宏处理器生成的错误消息和警告消息
- 定义和调用包含参数的宏
- 描述位置参数和关键字参数之间的区别
- 解释全局符号表和局部符号表之间的区别
- 描述宏处理器如何确定使用哪个符号表
- 描述嵌套宏的概念和符号表的层次结构
- 在宏程序中有条件地处理代码
- 在宏程序中迭代地处理代码。

## Prerequisites

在开始本章之前，你应该完成以下章节：

- “宏变量简介” on page 304
- “执行时处理宏变量” on page 344.

## Basic Concepts

### Defining a Macro

要创建宏程序，必须先定义它。你使用 %MACRO 语句开始宏定义，并使用 %MEND 语句结束定义。

%MACRO 语句和 %MEND 语句的一般形式：

```
%MACRO macro-name;
text
%MEND <macro-name>;
```

where

macro-name
为宏命名。macro-name 的值可以是 SAS 宏设施中非保留字的任何有效 SAS 名称。

text
可以是

- 常量文本，可能包括 SAS 数据集名称、SAS 变量名称或 SAS 语句
- 宏变量、宏函数或宏程序语句
- 以上任意组合。

你可能希望在 %MEND 语句中包含 macro-name，以使程序更易读。但是，在 %MEND 语句中包含 macro-name 完全是可选的。

### Example

此程序创建一个名为 Prtlast 的宏，用于打印最近创建的数据集。（请记住，自动宏变量 SYSLAST 存储最近创建的数据集的名称。）

```
%macro prtlast;
proc print data=&syslast (obs=5);
title "Listing of &syslast data set";
run;
%mend;
```

### Compiling a Macro

要在以后的 SAS 程序中使用此宏，必须先通过提交宏定义来编译它，如下所示：

```
%macro prtlast;
proc print data=&syslast (obs=5);
title "Listing of &syslast data set";
run;
%mend;
```

提交此代码时，单词扫描器将宏分成标记并将标记发送到宏处理器进行编译。宏处理器

- 检查所有宏语言语句的语法错误（非宏语言语句在宏执行前不检查）。
- 如果宏语言语句中发现任何语法错误，则将错误消息写入 SAS 日志并创建一个虚拟（不可执行）宏。
- 如果宏语言语句中未发现任何语法错误，则将所有已编译的宏语言语句和常量文本存储在 SAS 目录条目中。默认情况下，将打开名为 Work.Sasmacr 的目录，并创建名为 Macro-name.Macro 的目录条目。

也就是说，如果宏中的宏语言语句没有语法错误，则 %MACRO 语句和 %MEND 语句之间的文本将以 Prtlast 名称存储，以便以后执行。

Note: 你也可以将已编译的宏存储在永久 SAS 目录中。你可以在“存储宏程序” on page 442 中了解如何执行此操作。

### The MCOMPILENOTE= Option

MCOMPILENOTE= 选项会在宏完成编译时向 SAS 日志发出一条注释。

MCOMPILENOTE= 选项的一般形式：

```
OPTIONS MCOMPILENOTE= NONE | NOAUTOCALL | ALL;
```

其中，选项可以取下列三个值之一，并且

NONE 是默认值，指定不向日志发出任何注释。

NOAUTOCALL 指定除自动调用宏外，对所有宏的已完成宏编译向日志发出一条注释。

ALL 指定对所有已完成的宏编译向日志发出一条注释。

Note: 你可以在“存储宏程序” on page 442 中了解有关自动调用宏的更多信息。

### Example

宏可能实际上会编译但仍包含错误。如果有任何错误，除了注释外，还会将 ERROR 消息写入 SAS 日志。以下是宏无错误编译时写入日志的注释示例：

```
options mcompilenote=all;
%macro mymacro;
%mend mymacro;
```

| | |
|---|---|
| 1 | options mcompilenote=all; |
| 2 | %macro mymacro; |
| 3 | %mend mymacro; |
| | 注意：宏 MYMACRO 已无错误完成编译。 |

### Calling a Macro

宏成功编译后，你可以在 SAS 会话期间在 SAS 程序中使用它，而无需重新提交宏定义。就像你必须引用宏变量才能在代码中访问它们一样，你必须调用宏程序才能在 SAS 程序中执行它。

### A macro call

- 通过在宏名称前放置百分号 (%) 来指定
- 可以在程序中的任何位置进行，但 DATALINES 语句的数据行内除外（类似于宏变量引用）
- 不需要分号，因为它不是 SAS 语句。

要执行宏 Prtlast，请按如下方式调用宏：

```
%prtlast;
```

### CAUTION:

宏调用后的分号可能会将不适当的分号插入生成的程序中，导致编译或执行期间出现错误。

宏根据调用方式分为三种类型：名称样式、命令样式和语句样式。在这三种类型中，名称样式最高效。这是因为对名称样式宏的调用始终以百分号 (%) 开头，这会立即告诉单词扫描器将标记传递给宏处理器。对于其他两种类型，单词扫描器不会立即知道是否应将标记发送到宏处理器。因此，在单词扫描器确定这一点时会浪费时间。本章中的所有宏都是名称样式宏。

### Example

假设 SAS 程序由多个创建 SAS 数据集的程序步骤组成。假设在每个程序步骤之后，你都要打印创建的数据集。请记住，宏 Prtlast 打印最近创建的数据集。如果 Prtlast 已编译，你可以在每个步骤后调用它以打印每个数据集。

```
proc sort data=sasuser.courses out=courses;
   by course_code;
run;
```

```
%prtlast;
```

```
proc sort data=sasuser.schedule out=schedule;
   by begin_date;
run;
```

```
%prtlast;
```

```
proc sort data=sasuser.students out=students;
   by student_name;
run;
```

```
%prtlast;
```

### Note:

上面的示例仅旨在向你展示如何将宏纳入 SAS 程序中。虽然这是 Prtlast 宏的有效用法，但这可能不是编写此示例的最佳方式。由于 Prtlast 宏不使用条件逻辑或宏编程语句且不做任何决策，因此此示例未说明宏程序的全部功能。在本章的其余部分，你将看到比此示例更有用的宏程序示例。

### Macro Execution

在 SAS 程序中调用宏时，单词扫描器将宏调用传递给宏处理器，因为宏名称前的百分号是宏触发器。当宏处理器收到 `%macro-name` 时，它

- 1. 在指定的 SAS 目录（默认为 Work.Sasmacr）中搜索名为 `Macro-name`.Macro 的条目
- 2. 执行 `Macro-name` 中的已编译宏语言语句
- 3. 将 `Macro-name` 中的任何剩余文本发送到输入堆栈以进行单词扫描
- 4. 当 SAS 编译器接收到全局 SAS 语句或遇到 SAS 步骤边界时，挂起宏执行
- 5. SAS 代码执行后，恢复执行宏语言语句。

在本章后面，你将看到宏执行的详细示例。在学习如何编写比本章迄今所见更复杂的宏程序后，这些示例将更容易理解。

目前，请记住，宏调用由宏处理器在任何 SAS 语言语句（如 DATA 步骤）编译或执行 *之前* 进行处理。在宏执行期间，宏处理器可以直接与以下内容通信：

- 全局和局部符号表。例如，宏处理器可以使用 %LET 语句存储宏变量值，并可以解析宏变量引用。
- 输入堆栈。例如，宏处理器可以生成 SAS 代码以供单词扫描器进行标记化。

Note: 你将在本章后面了解有关全局和局部符号表的更多信息。

### Example

此示例演示宏执行。假设 `Prtlast` 宏已编译并存储在 `Work.Sasmacr` 目录中。

- 1. 首先，按如下方式提交宏调用：
- `%prtlast`

- 2. 当单词扫描器遇到此调用时，它将调用传递给宏处理器。宏处理器在目录条目 `Work.Sasmacr.Prtlast.Macro` 中搜索已编译的宏。

### Catalog Entry

```
%macro prtlast;
proc print data=&syslast (obs=5);
title "Listing of &syslast data set";
run;
%mend;
```

- 3. 宏处理器开始执行已编译的宏语言语句。但是，在此示例中，宏中不包含任何已编译的宏语句。

