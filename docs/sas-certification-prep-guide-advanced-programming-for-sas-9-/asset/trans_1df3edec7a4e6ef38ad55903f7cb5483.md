

## 概览

## 介绍

A PROC SQL view is a stored query expression that reads data values from its underlying files, which can include SAS data files, DATA step views, other PROC SQL views, or DBMS data.

PROC SQL 视图是一个存储的查询表达式，用于从其底层文件中读取数据值，这些文件可以包括 SAS 数据文件、DATA 步骤视图、其他 PROC SQL 视图或 DBMS 数据。

You can refer to views in queries as if they were tables. The view derives its data from the tables or views that are listed in its FROM clause. The data that is accessed by a view is a subset or superset of the data that is in its underlying table(s) or view(s).

你可以在查询中像引用表一样引用视图。视图的数据来源于其 FROM 子句中列出的表或视图。视图访问的数据是其底层表或视图中数据的子集或超集。

```
proc sql;
   create view sasuser.raisev as
   select empid, jobcode,
          salary format=dollar12.2,
          salary/12 as MonthlySalary
          format=dollar12.2
   from sasuser.raisev;
select *
from sasuser.raisev
where jobcode in ('PT2','PT3');
```

| 员工ID | 职位代码 | 薪资 | 月薪 |
| :--- | :--- | :--- | :--- |
| 1333 | PT2 | $124,048.00 | $10,337.33 |
| 1404 | PT2 | $127,026.00 | $10,660.50 |
| 1118 | PT3 | $155,931.00 | $12,994.25 |
| 1410 | PT2 | $118,558.00 | $9,879.92 |
| 1777 | PT3 | $153,482.00 | $12,790.17 |
| 1108 | PT2 | $125,465.00 | $10,457.08 |
| 1442 | PT2 | $118,350.00 | $9,862.50 |
| 1478 | PT2 | $117,884.00 | $9,823.67 |
| 1890 | PT2 | $120,254.00 | $10,021.17 |
| 1107 | PT2 | $125,996.00 | $10,497.33 |
| 1830 | PT2 | $118,259.00 | $9,854.92 |
| 1928 | PT2 | $125,901.00 | $10,483.42 |

## PROC SQL 视图

- 可在 SAS 程序中用于替代实际的 SAS 数据文件
- 可与表或其他视图进行连接
- 可由一个或多个表、PROC SQL 视图或 DATA 步骤视图派生
- 可访问来自 SAS 数据集、DATA 步骤视图、PROC SQL 视图或关系数据库表的数据
- 提取底层数据，使你能够访问最新数据。

## 目标

在本章中，你将学习如何

- 创建和使用 PROC SQL 视图
- 显示 PROC SQL 视图的定义
- 管理 PROC SQL 视图
- 更新 PROC SQL 视图
- 删除（删除）PROC SQL 视图。

## 先决条件

在开始本章之前，你应完成以下章节：

- “使用 PROC SQL 执行查询”，第 4 页
- “使用 PROC SQL 执行高级查询”，第 29 页
- “使用 PROC SQL 水平合并表”，第 86 页
- “使用 PROC SQL 创建和管理表”，第 175 页。

## 创建和使用 PROC SQL 视图

### PROC SQL 视图

A PROC SQL view is a stored query that is executed when you use the view in a SAS procedure or DATA step. A view contains only the descriptor and other information required to retrieve the data values from other SAS files (SAS data files, DATA step views, or other PROC SQL views) or external files (DBMS data files). The view contains only the logic for accessing the data, not the data itself.

PROC SQL 视图是一个存储的查询，当你在 SAS 过程或 DATA 步骤中使用该视图时会执行该查询。视图仅包含从其他 SAS 文件（SAS 数据文件、DATA 步骤视图或其他 PROC SQL 视图）或外部文件（DBMS 数据文件）中检索数据值所需的描述符和其他信息。视图仅包含访问数据的逻辑，而不包含数据本身。

Because PROC SQL views are not separate copies of data, they are referred to as virtual tables. They do not exist as independent entities like real tables. However, views use the same naming conventions as tables and can be used in SAS programs in place of an actual SAS table. Like tables, views are considered to be SAS data sets.

由于 PROC SQL 视图不是数据的独立副本，因此被称为虚拟表。它们不像实际表那样作为独立实体存在。但是，视图使用与表相同的命名约定，可以在 SAS 程序中用于替代实际的 SAS 表。与表一样，视图被视为 SAS 数据集。

Views are useful because they

视图很有用，因为它们

- 通常节省空间（与其访问的数据相比，视图通常非常小）
- 防止用户不断提交查询以排除不需要的列或行
- 确保输入数据集始终是最新的，因为数据在执行时从表中派生
- 在屏蔽用户查看敏感或机密列的同时，允许同一用户查看同一表中的其他列
- 对用户隐藏复杂的连接或查询。

### 创建 PROC SQL 视图

You use the CREATE VIEW statement to create a view.

你使用 CREATE VIEW 语句来创建视图。

General form, CREATE VIEW statement:

CREATE VIEW 语句的一般形式：

```
CREATE VIEW proc-sql-view AS
SELECT column-1,< ... column-n>
FROM table-1 | view-1<, ... table-n | view-n>
<optional query clauses>;
```

where

其中

- proc-sql-view 指定你要创建的 PROC SQL 视图的名称。
- SELECT 指定将出现在表中的列。
- FROM 指定要查询的表或视图。
- 可选查询子句用于进一步细化查询，包括 WHERE、GROUP BY、HAVING 和 ORDER BY 子句。

A PROC SQL view derives its data from the tables or views that are listed in the FROM clause. The data that is accessed by a view is a subset or superset of the data that is in its underlying table(s) or view(s). When a view is referenced by a SAS procedure or in a DATA step, it is executed and, conceptually, an internal table is built. PROC SQL processes this internal table as if it were any other table.

PROC SQL 视图的数据来源于其 FROM 子句中列出的表或视图。视图访问的数据是其底层表或视图中数据的子集或超集。当视图被 SAS 过程引用或在 DATA 步骤中使用时，它会被执行，从概念上讲，会构建一个内部表。PROC SQL 将此内部表视为任何其他表进行处理。

### 示例

The following PROC SQL step creates a view that contains information for flight attendants. The view always returns the employee's age as of the current date.

以下 PROC SQL 步骤创建一个包含乘务员信息的视图。该视图始终返回员工截至当前日期的年龄。

The view Sasuser.Faview creates a virtual table from the accompanying SELECT statement. Although the underlying tables, Sasuser.Payrollmaster and Sasuser.Staffmaster, can change, the instructions that comprise the view stay constant. The libref specified in the FROM clause is optional. It is assumed that the contributing tables are stored in the same library as the view itself, unless otherwise specified.

视图 Sasuser.Faview 根据随附的 SELECT 语句创建一个虚拟表。尽管底层表 Sasuser.Payrollmaster 和 Sasuser.Staffmaster 可以更改，但构成视图的指令保持不变。FROM 子句中指定的库名是可选的。除非另有说明，否则假设提供数据的表与视图本身存储在同一个库中。

```
proc sql;
   create view sasuser.faview as
   select lastname, firstname, gender,
   int((today()-dateofbirth)/365.25) as Age,
   substr(jobcode,3,1) as Level,
   salary
   from sasuser.payrollmaster,
   sasuser.staffmaster
   where jobcode contains 'FA' and
   staffmaster.empid=
   payrollmaster.empid;
```

When this PROC SQL step is submitted, SAS does not actually execute the SELECT statement that follows the AS keyword, but partially compiles and stores the SELECT statement in a data file with a member type of VIEW. A message in the SAS log confirms that the view has been defined.

提交此 PROC SQL 步骤时，SAS 不会实际执行 AS 关键字后面的 SELECT 语句，而是将其部分编译并存储在成员类型为 VIEW 的数据文件中。SAS 日志中的一条消息确认视图已定义。

表 7.1 SAS 日志

| 行 | 内容 |
|------|---------|
| 1 | proc sql; |
| 2 | create view sasuser.favview as |
| 3 | select lastname, firstname, gender, |
| 4 | int((today()-dateofbirth)/365.25) |
| 5 | as Age, |
| 6 | substr(jobcode,3,1) as Level, |
| 7 | salary |
| 8 | from sasuser.payrollmaster, |
| 9 | sasuser.staffmaster |
| 10 | where jobcode contains 'FA' and |
| 11 | staffmaster.empid= |
| 12 | payrollmaster.empid; |
| | 注意：已定义 SQL 视图 SASUSER.FAVVIEW。 |

It is helpful to give a PROC SQL view a name that easily identifies it as a view. For example, Favview or Fav.

为 PROC SQL 视图起一个易于识别为视图的名称很有帮助。例如，Favview 或 Fav。

Note: In the Windows and UNIX operating environments, the default extension for PROC SQL views (and DATA step views) is .sas7bvw.

注意：在 Windows 和 UNIX 操作环境中，PROC SQL 视图（和 DATA 步骤视图）的默认扩展名为 .sas7bvw。

## 使用 PROC SQL 视图

You can use a view in a subsequent PROC SQL step, or later in the same step, just as you would use an actual SAS table. In the following example, the PROC SQL view Sasuser.Favview is used in a query. Because the query stored in the view calculates the age of each flight attendant based on the current date, the resulting output from this PROC SQL step shows each flight attendant's age as of the current date. If Sasuser.Favview were a static table, instead of a view, the age shown for each flight attendant would never change.

你可以在后续的 PROC SQL 步骤中，或在同一步骤的后面部分使用视图，就像使用实际的 SAS 表一样。在以下示例中，PROC SQL 视图 Sasuser.Favview 用于查询。由于视图中存储的查询根据当前日期计算每位乘务员的年龄，因此此 PROC SQL 步骤的输出显示每位乘务员截至当前日期的年龄。如果 Sasuser.Favview 是静态表而不是视图，则显示的每位乘务员的年龄将永远不会改变。

```
proc sql;
select *
from sasuser.favview;
```

Partial output is shown below.

部分输出如下。

| 姓氏 | 名字 | 性别 | 年龄 | 级别 | 薪资 |
|---|---|---|---|---|---|
| ARTHUR | BARBARA | F | 47 | 3 | $46,040 |
| CAHILL | MARSHALL | M | 52 | 2 | $40,001 |
| CARTER | DOROTHY | F | 52 | 3 | $46,346 |
| COOPER | ANTHONY | M | 53 | 3 | $45,104 |
| DEAN | SHARON | F | 51 | 3 | $46,787 |
| DUNLAP | DONNA | F | 44 | 2 | $40,443 |
| EATON | ALICIA | F | 51 | 2 | $38,902 |
| FIELDS | DIANA | F | 54 | 1 | $32,448 |
| FLETCHER | MARIE | F | 48 | 1 | $31,436 |
| GOMEZ | ALAN | M | 42 | 1 | $31,175 |

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_279_0.png)

You can use PROC SQL views in other SAS procedures and DATA steps. In the following example, PROC TABULATE calculates the flight attendants' mean age by level, using the view Sasuser.Favview:

你可以在其他 SAS 过程和 DATA 步骤中使用 PROC SQL 视图。在以下示例中，PROC TABULATE 使用视图 Sasuser.Favview 按级别计算乘务员的平均年龄：

```
proc tabulate data=sasuser.favview;
   class level;
   var age;
   table level*age*mean;
run;
```

| 级别 | 1 | 2 | 3 |
|---|---|---|---|
| 年龄 | 年龄 | 年龄 | 年龄 |
| 平均值 | 平均值 | 平均值 | 平均值 |
| 44.27 | 48.31 | 49.86 |

Note: The values for the variable Age will vary, because the calculation is dependent on the date on which the code is executed.

注意：变量 Age 的值会有所不同，因为计算取决于执行代码的日期。

Note: For information about the TABULATE procedure, see the SAS documentation.

注意：有关 TABULATE 过程的信息，请参阅 SAS 文档。

## 显示 PROC SQL 视图的定义

### 概览

You can use a DESCRIBE VIEW statement to display a definition of a view in the SAS log.

你可以使用 DESCRIBE VIEW 语句在 SAS 日志中显示视图的定义。

