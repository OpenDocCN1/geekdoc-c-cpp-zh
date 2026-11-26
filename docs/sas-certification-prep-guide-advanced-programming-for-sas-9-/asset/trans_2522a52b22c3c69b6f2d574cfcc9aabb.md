

SELECT 语句。Dictionary 表 Dictionary.Columns 在 FROM 子句中指定。库名 Sasuser 和列名 EmpID 在 WHERE 子句中指定。

```
proc sql;
   select memname
   from dictionary.columns
   where libname='SASUSER'
     and name='EmpID';
```

部分输出如下所示。

| 成员名称 |
|---|
| ALLEMPS |
| CONTRIB |
| ECONTRIB |
| EMPDATA |
| EMPDATU |
| EMPDATU2 |
| FLIGHTATTENDANTS |
| FLIGHTSCHEDULE |
| MECHANICSLEVEL1 |
| MECHANICSLEVEL2 |

请记住，您还可以通过引用存储在 Sashelp 库中的表的 PROC SQL 视图来访问 Dictionary 表。在以下 PROC PRINT 步骤中，Sashelp 视图 VColumn 在 DATA= 选项中指定。PROC PRINT 步骤的结果与前面的输出相同。

```
proc print data=sashelp.vcolumn;
   var memname;
   where libname='SASUSER' and name='EmpID';
run;
```

### 注意：

请注意，WHERE 子句中的列名必须使用与 Dictionary 表中相同的大小写指定，并且必须用引号括起来。

### 注：

您可以在任何 SAS 过程或 DATA 步骤中使用 Sashelp 视图。但是，Dictionary 表只能通过 SQL 过程读取。

## 其他功能

### 限制循环次数

LOOPS= 选项限制 PROC SQL 中内部循环的迭代次数。通过设置限制，您可以防止查询消耗过多资源。

例如，在不满足连接匹配条件的情况下连接三个大表可能会创建一个巨大的内部表，处理效率低下。使用 LOOPS= 选项可以防止这种情况发生。

您可以使用 PROMPT | NOPROMPT 选项来修改 LOOPS= 选项的效果，以便在达到 LOOPS= 选项设置的限制时，系统提示您停止或继续处理。

注：您可以使用 SQLOOPS 宏变量中报告的迭代次数（在执行每个 PROC SQL 语句后）来估算 LOOPS= 选项的适当值。有关 SQLOOPS 宏变量的更多信息，请参阅 SQL 过程的 SAS 文档。

### PROC SQL 中发生错误后停止执行

您已经知道，可以使用 EXEC | NOEXEC 选项来指定在检查语句语法准确性后是否应执行该语句。如果 EXEC 选项生效，SAS 会检查 PROC SQL 语法的准确性，如果未发现错误，则执行 SQL 语句。

ERRORSTOP | NOERRORSTOP 选项指定 PROC SQL 在遇到错误时是否停止执行。仅在 EXEC 选项生效时，此选项才有用。默认值为：批处理或非交互会话中为 ERRORSTOP，交互式 SAS 会话中为 NOERRORSTOP。

ERRORSTOP 指示 PROC SQL 在遇到错误后停止执行语句，但继续检查语法。ERRORSTOP 仅在 SAS 以批处理或非交互式错误模式运行时才有效。

NOERRORSTOP 指示 PROC SQL 执行语句并在发生错误后继续检查语法。如果您希望批处理作业在遇到错误后继续执行 SQL 过程语句，则 NOERRORSTOP 很有用。

### 摘要

### 内容

本节包含以下主题。

- "文本摘要" 第 294 页
- "语法" 第 295 页
- "示例程序" 第 295 页
- "要点" 第 296 页

## 文本摘要

### 指定 SQL 选项

SQL 过程提供多种影响处理的选项。有些选项控制执行。例如，您可以限制查询期间读取或写入的行数，或限制 PROC SQL 执行的内部循环次数。其他选项控制输出。例如，您可以对字符列进行流式排版、对行编号或对输出进行双倍行距。还提供用于测试和评估性能的选项。选项在 PROC SQL 语句中指定。

### 限制行处理

OUTOBS= 选项限制 PROC SQL 显示或写入表的行数。INOBS= 选项限制 PROC SQL 从任何单一来源作为输入获取的行数。INOBS= 选项类似于 SAS 系统选项 OBS=，对于调试大表上的查询很有用。

### 控制输出

NUMBER | NONUMBER 选项指定 SELECT 语句是否应包含名为 ROW 的列，即检索数据时的行号。默认值为 NONUMBER。该选项类似于 PRINT 过程中的 NOOBS 选项。

在某些情况下，对输出进行双倍行距可以使其更易于阅读。DOUBLE | NODOUBLE 选项指定 PROC SQL 输出在列表输出中是否双倍行距。默认值为 NODOUBLE。

FLOW | NOFLOW | FLOW=n | FLOW=n m 选项控制列表输出中宽字符列的外观。FLOW 选项导致文本在其列中流式排版，而不是换行整行。指定 n 设置流式列的宽度。指定 n 和 m 会在限制之间浮动列宽，以实现平衡布局。

### 测试和评估性能

STIMER | NOSTIMER 选项指定 PROC SQL 是否将每个语句的计时信息写入 SAS 日志，同时还为整个过程写入累积值。默认值为 NOSTIMER。要在 PROC SQL 中使用 STIMER 选项，SAS 系统选项 STIMER（默认值）也必须生效。

### 重置选项

指定选项后，它将保持生效，直到您更改它或重新调用 PROC SQL。您可以使用 RESET 语句添加、删除或更改 PROC SQL 选项，而无需重新调用 SQL 过程。

### 使用 Dictionary 表

SAS 会话元数据存储在 Dictionary 表中，这些表是特殊的、只读的 SAS 表，包含当前 SAS 会话中可用的 SAS 库、SAS 宏和外部文件的信息。Dictionary 表还包含当前生效的 SAS 系统选项以及 SAS 标题和页脚的设置。

访问 Dictionary 表会导致 PROC SQL 确定 SAS 会话的当前状态并返回您想要的信息。可以通过使用 Dictionary 库引用对表运行 PROC SQL 查询来访问 Dictionary 表。您也可以通过引用存储在 Sashelp 库中的表的 PROC SQL 视图来访问 Dictionary 表。

要查看每个 Dictionary 表的定义，请提交 DESCRIBE TABLE 语句。了解表的定义后，您可以在子集 WHERE 子句中使用其列名以检索特定信息。要显示特定库中文件的信息，请在 SELECT 语句中指定列名，并在 FROM 子句中指定字典表名称。您还可以使用 Dictionary 表来确定更具体的信息，例如 SAS 库中哪些表包含特定列。

### 其他功能

LOOPS= 选项限制 PROC SQL 中内部循环的迭代次数。通过设置限制，您可以防止查询消耗过多资源。

ERRORSTOP | NOERRORSTOP 选项指定 PROC SQL 在遇到错误时是否停止执行。

### 语法

```
PROC SQL <option(s)>;
DESCRIBE TABLE table-name <, ...table-name>;
SELECT column-name | <..., column-n>
FROM table-j | view-j <, ...table-n | view-n>
<WHERE expression>;
RESET <option(s)>;
QUIT;
```

### 示例程序

### 使用 PROC SQL 选项查询表

```
proc sql outobs=5;
select flightnumber, destination
from sasuser.internationalflights;
reset number;
select flightnumber, destination
from sasuser.internationalflights
where boarded gt 200;
quit;
```

### 描述和查询 Dictionary 表

```
proc sql;
describe table dictionary.columns;
select memname
from dictionary.columns
where libname='SASUSER'
and name='EmpID';
quit;
```

## 要点

- 指定选项后，它将保持生效，直到您更改它或重新调用 PROC SQL。
- DOUBLE | NODOUBLE 和 FLOW | NOFLOW | FLOW=n | FLOW=n m 选项不影响使用输出传递系统创建的 HTML、PDF 或 RTF 输出的外观。
- 如果查询关于特定库中文件的 Dictionary 表，则 WHERE 子句中使用的库名必须指定为大写字母，因为 SAS 中是以这种方式存储的。WHERE 子句中使用的列名必须以与其在 Dictionary 表中出现的相同大小写指定。

## 测验

为每个问题选择最佳答案。完成测验后，请使用附录中的答案检查您的答案。

- 1. PROC SQL 选项在以下位置指定
  - a. PROC SQL 语句。
  - b. OPTIONS 语句。
  - c. SELECT 语句。
  - d. OPTIONS 过程。

- 2. 以下哪个 SQL 选项限制 PROC SQL 从任何单一来源作为输入获取的行数？
  - a. OUTOBS=
  - b. INOBS=
  - c. OBS=
  - d. 以上都不是

- 3. 哪个 PROC SQL 步骤创建下面所示的输出？

| 员工 ID | 职位代码 | 姓氏 | 名字 |
|---|---|---|---|
| 1124 | FA1 | FIELDS | DIANA |
| 1422 | FA1 | FLETCHER | MARIE |
| 1094 | FA1 | GOMEZ | ALAN |
| 1113 | FA1 | JONES | LESLIE |
| 1103 | FA1 | MCDANIEL | RONDA |
| 1970 | FA1 | PARKER | ANNE |
| 1132 | FA1 | PEARCE | CAROL |
| 1116 | FA1 | RICHARDS | CASEY |
| 1414 | FA1 | SANDERSON | NATHAN |
| 1425 | FA1 | UNDERWOOD | JENNY |
| 1130 | FA1 | WOOD | DEBORAH |

