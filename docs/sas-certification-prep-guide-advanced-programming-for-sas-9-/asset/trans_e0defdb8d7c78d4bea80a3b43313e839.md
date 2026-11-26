

虽然需要考虑代码可读性和维护性等因素，但你可能也想知道哪个 PROC SQL 步骤运行最快。

## 重置选项

### 概述

指定选项后，该选项将保持有效，直到你更改它或重新调用 PROC SQL。你可以使用 RESET 语句来添加、删除或更改 PROC SQL 选项，而无需重新调用 SQL 过程。

RESET 语句的一般形式：

```
RESET <option(s)>;
where
option(s)
lists the options in any order.
```

选项是累加的。例如，你可以在 PROC SQL 语句中指定 NOPRINT 选项，提交查询，然后提交带有 NUMBER 选项的 RESET 语句，而不会影响 NOPRINT 选项。

### 示例

假设你想在单个 PROC SQL 步骤中提交两个 PROC SQL 查询。你希望
- 两个查询都只显示输出的前五行
- 第二个查询在输出中显示行号

在以下 PROC SQL 步骤中，PROC SQL 语句指定 OUTOBS= 选项以限制输出中显示的行数。在第一个 SELECT 语句之后，RESET 语句添加 NUMBER 选项以在结果集中显示行号。

```
proc sql outobs=5;
select flightnumber, destination
from sasuser.internationalflights;

reset number;
select flightnumber, destination
from sasuser.internationalflights
where boarded gt 200;
```

输出（包含两个结果集）如下所示。第一个 SELECT 语句的结果集仅反映 OUTOBS= 选项。第二个 SELECT 语句的结果集既反映 OUTOBS= 选项，也反映 RESET 语句中指定的 NUMBER 选项。

| 航班号 | 目的地 |
|---|---|
| 182 | YYZ |
| 219 | LHR |
| 397 | CPH |
| 522 | FRA |
| 921 | LHR |

| 行 | 航班号 | 目的地 |
|---|---|---|
| 1 | 522 | FRA |
| 2 | 521 | LHR |
| 3 | 521 | LHR |
| 4 | 219 | LHR |
| 5 | 219 | LHR |

现在假设你想修改 PROC SQL 步骤，使得只有第一个 SELECT 语句的结果集被限制为五行输出。在修改后的 PROC SQL 步骤中，OUTOBS= 选项被添加到 RESET 语句中以更改（重置）PROC SQL 语句中指定的 OUTOBS= 选项。修改后的步骤如下：

```
proc sql outobs=5;
   select flightnumber, destination
   from sasuser.internationalflights;
reset outobs= number;
select flightnumber, destination
from sasuser.internationalflights
where boarded gt 200;
```

在输出中，第二个 SELECT 语句的结果集现在包含查询生成的所有行。

| 航班号 | 目的地 |
|---|---|
| 182 | YYZ |
| 219 | LHR |
| 397 | CPH |
| 522 | FRA |
| 921 | LHR |

| 行 | 航班号 | 目的地 |
|---|---|---|
| 1 | 522 | FRA |
| 2 | 521 | LHR |
| 3 | 521 | LHR |
| 4 | 219 | LHR |
| 5 | 219 | LHR |
| 6 | 622 | FRA |
| 7 | 921 | LHR |
| 8 | 219 | LHR |
| 9 | 521 | LHR |
| 10 | 219 | LHR |
| 11 | 522 | FRA |
| 12 | 219 | LHR |
| 13 | 521 | LHR |
| 14 | 219 | LHR |
| 15 | 219 | LHR |
| 16 | 521 | LHR |
| 17 | 219 | LHR |
| 18 | 522 | FRA |
| 19 | 522 | FRA |
| 20 | 219 | LHR |
| 21 | 211 | LHR |
| 22 | 522 | FRA |
| 23 | 521 | LHR |

## 使用字典表

### 概述

字典表通常用于监控和管理 SAS 会话，因为与 PROC DATASETS 等过程的输出相比，字典表的数据更易于操作。

字典表是特殊的、只读的 SAS 表，包含当前 SAS 会话中正在使用或可用的 SAS 库、SAS 宏和外部文件的信息。字典表还包含当前生效的 SAS 系统选项以及 SAS 标题和页脚的设置。例如，Dictionary.Columns 表包含当前 SAS 会话所知的所有表中所有列的信息（如名称、类型、长度和格式）。

字典表
- 在 SAS 程序中每次被引用时创建
- 自动更新
- 仅限读取访问。

访问字典表会导致 SAS 确定 SAS 会话的当前状态并返回你想要的信息。可以通过使用 Dictionary 库引用对表运行 PROC SQL 查询来访问字典表。虽然 SAS 库引用通常限制为八个字符，但 Dictionary 是一个自动分配的保留字。你也可以通过引用存储在 Sashelp 库中的表的 PROC SQL 视图来访问字典表。

下表描述了部分可用的字典表，并列出了相应的 Sashelp 视图。有关字典表的完整列表，请参阅 SQL 过程的 SAS 文档。

| 字典表 | Sashelp 视图 | 包含 |
|---|---|---|
| Catalogs | Vcatalog | 关于目录条目的信息 |
| Columns | Vcolumn | 关于变量及其属性的详细信息 |
| Extfiles | Vextfl | 当前分配的 filerefs |
| Indexes | Vindex | 为数据文件定义的索引信息 |
| Macros | Vmacro | 关于用户和系统定义的宏变量的信息 |
| Members | Vmember | 关于数据库成员的一般信息 |
| Options | Voption | SAS 系统选项的当前设置 |
| Tables | Vtable | 关于数据集的详细信息 |
| Titles | Vtitle | 分配给标题和页脚的文本 |
| Views | Vview | 关于数据视图的一般信息 |

### 探索和使用字典表

你可以像查询任何其他表一样查询字典表，包括使用 WHERE 子句进行子集化、对结果进行排序、创建表和创建 PROC SQL 视图。由于字典表是只读对象，你不能向其中插入行或列、更改列属性或向其添加完整性约束。

要查看每个字典表的定义，请提交 DESCRIBE TABLE 语句。DESCRIBE TABLE 语句将 DESCRIBE TABLE 语句中指定的表的 CREATE TABLE 语句写入 SAS 日志。在了解表的定义后，你可以在子集化 WHERE 子句中使用其列名以检索特定信息。

### 示例

Dictionary.Tables 表包含关于表的详细信息。以下 DESCRIBE TABLE 语句在日志窗口中显示关于 Dictionary.Tables 表的信息。该信息包括表中存储的列名。

```
proc sql;
describe table dictionary.tables;
```

### 表 8.8 SAS 日志

```
create table DICTIONARY.TABLES
(
  libname char(8) label='Library Name',
  memname char(32) label='Member Name',
  memtype char(8) label='Member Type',
  memlabel char(256) label='Dataset Label',
  typemen char(8) label='Dataset Type',
  crdate num format=DATETIME informat=DATETIME label='Date Created',
  ...);
```

要显示特定库中文件的信息，请在 SELECT 语句中指定列名，并在 FROM 子句中指定字典表名。

例如，以下 PROC SQL 步骤显示 Sasuser 库中表的以下列
- Memname（名称）
- Nobs（观测数）
- Nvar（变量数）
- Crdate（创建日期）

字典列名在 SELECT 语句中指定，字典表名 Dictionary.Tables 在 FROM 子句中指定。库名 Sasuser 在 WHERE 子句中指定。

### 注意：

注意：你必须在 WHERE 子句中以大写字母指定库名（因为这是 SAS 中的存储方式），并将其用引号括起来。

```
proc sql;
select memname format=$20., nobs, nvar, crdate
from dictionary.tables
where libname='SASUSER';
```

部分输出如下所示。

| 成员名称 | 物理观测数 | 变量数 | 创建日期 |
| :--- | :--- | :--- | :--- |
| ACTIVES | 50 | 4 | 05APR11:13:25:24 |
| ADMIT | 21 | 9 | 05APR11:13:25:17 |
| ADMITLUNE | 21 | 9 | 05APR11:13:25:17 |
| AIRPORTS | 50 | 4 | 05APR11:13:25:24 |
| ALL | | 12 | 05APR11:13:25:25 |
| ALLEMPS | 50 | 5 | 05APR11:13:25:24 |
| CAP2000 | 50 | 8 | 05APR11:13:25:24 |
| CAP2001 | 50 | 8 | 05APR11:13:25:24 |
| CAPACITY | 50 | 7 | 05APR11:13:25:24 |
| CAPINFO | 50 | 7 | 05APR11:13:25:24 |

注意：ALL 的 nobs 值缺失，因为它是视图，而不是表。

注意：你的输出可能与上面显示的不同，具体取决于你的 Sasuser 库的内容。

你还可以使用字典表来确定更具体的信息，例如 SAS 库中哪些表包含特定列。

### 示例

Dictionary.Columns 表包含关于变量及其属性的详细信息。与 Dictionary.Tables 类似，Dictionary.Columns 表包含一个名为 Memname 的列，该列列出库中每个表的名称。

```
proc sql;
describe table dictionary.columns;
```

### 表 8.9 SAS 日志

```
create table DICTIONARY.COLUMNS
(
 libname char(8) label='Library Name',
 memname char(32) label='Member Name',
 memtype char(8) label='Member Type',
 name char(32) label='Column Name',
 type char(4) label='Column Type',
 length num label='Column Length',
 ...);
```

以下 PROC SQL 步骤列出 Sasuser 库中包含名为 EmpID 的列的所有表。字典列名 Memname 在

