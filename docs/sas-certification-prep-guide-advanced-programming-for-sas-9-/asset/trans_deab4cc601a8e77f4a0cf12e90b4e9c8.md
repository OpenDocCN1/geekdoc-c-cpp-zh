

### DESCRIBE VIEW 语句的一般形式:

```
DESCRIBE VIEW proc-sql-view-1<...proc-sql-view-n>;
```

where

proc-sql-view

指定一个 PROC SQL 视图，可以是以下之一：

- 一级名称
- 二级 libref.view 名称
- 用单引号括起来的物理路径名。

如果在基于或派生自另一个视图的 DESCRIBE VIEW 语句中使用 PROC SQL 视图，则可能希望在 PROC SQL 语句中使用 FEEDBACK 选项。此选项在 SAS 日志中显示底层视图的定义方式，并展开此视图定义中使用的任何表达式。

### 示例

以下 PROC SQL 步骤将 Sasuser.Faview 的视图定义写入 SAS 日志：

```
proc sql;
  describe view sasuser.faview;
```

### 表 7.2 SAS 日志

```
NOTE: SQL view SASUSER.FAVIEW is defined as:
select lastname, firstname, gender,
  INT('TODAY'()-Dateofbirth)/365.25) as Age,
  SUBSTR(jobcode, 3, 1) as Level, salary
from SASUSER.PATROLMASTER, SASUSER.STAFFMASTER
where jobcode contains 'FA' and
  (staffmaster.empid=payrollmaster.empid);
```

## 管理 PROC SQL 视图

### 使用 PROC SQL 视图的准则

使用 PROC SQL 视图时，最好遵循以下准则：

- 避免在视图定义中使用 ORDER BY 子句，因为这会导致每次执行视图时都对数据进行排序。视图的用户可能在如何或是否对数据进行排序方面有所不同，因此在引用视图的查询中指定 ORDER BY 子句更高效。
- 如果同一数据在一个程序或多个程序中多次使用，则创建表比创建视图更高效，因为每次引用视图时都必须访问数据。（此表可以是 Work 库中的临时表。）
- 避免创建基于结构可能更改的表的视图。当视图引用不存在的列时，该视图不再有效。
- 如果视图与提供的表位于同一 SAS 库中，则最好在 FROM 子句中指定一级名称。

### 省略库名

FROM 子句中表或多个表的默认库名是包含视图的库的库名。在 FROM 子句中使用一级名称，可避免在为包含视图及其提供表的 SAS 库分配不同库名时更改视图。

以下 PROC SQL 步骤创建视图 Sasuser.Payroll。FROM 子句为提供表 Sasuser.Payrollmaster 指定二级名称。但是，无需指定库名 Sasuser，因为假定提供表与视图存储在同一库中。

```
proc sql;
create view sasuser.payroll as
select *
from sasuser.payrollmaster;
```

当在 FROM 子句中使用一级名称 Payrollmaster 时，实际指定的是 Sasuser.Payrollmaster，尽管看起来像是指定了 Work.Payrollmaster。

```
proc sql;
create view sasuser.payroll as
select *
from payrollmaster;
```

> **注意：**
> 如果创建的视图存储在与 FROM 子句中引用的表不同的库中，则必须为表指定二级名称。

### 使用嵌入式 LIBNAME 语句

作为在 FROM 子句中省略库名的替代方法，您可以在 USING 子句中嵌入 LIBNAME 语句以在视图中存储 SAS 库名。嵌入 LIBNAME 语句是一种更灵活的方法，因为

- 无论视图和底层表是否位于同一库中，都可以使用
- 它避免了如果 FROM 子句中的表名省略库名可能产生的混淆

嵌入式 LIBNAME 语句仅可用于 PROC SQL 视图。使用嵌入式 LIBNAME 语句创建的库名不会与 SAS 会话中同名的库名冲突。

### USING 子句的一般形式:

USING libname-clause-1<..., libname-clause-n>;
where

libname-clause

是以下之一：

- 有效的 LIBNAME 语句
- 有效的 SAS/ACCESS LIBNAME 语句。

> **注意：**
> USING 子句必须是 CREATE VIEW 语句中的最后一个子句。

### 示例

在以下示例中，当视图 Sasuser.Payroll 在 PROC PRINT 步骤中执行时，库名 Airline 在 USING 子句中动态分配。

```
proc sql;
create view sasuser.payroll as
select *
from airline.payrollmaster
using libname airline 'SAS-library-one';
quit;
proc print data=sasuser.payroll;
run;
```

如果库名 AIRLINE 的早期分配存在，则嵌入式 LIBNAME 语句会在视图执行期间覆盖该分配。视图执行后，原始库名分配将重新建立，嵌入式分配将被清除。

### 创建视图以增强表安全性

PROC SQL 视图的一个优势是它们可以将来自不同来源的数据合并在一起。这使得视图可以用于对某些用户屏蔽敏感或机密列，同时允许相同的用户查看同一表中的其他列。

> **注意：**
> 虽然可以使用 PROC SQL 视图来增强表安全性，但强烈建议您使用操作环境中可用的安全功能来维护表安全性。

### 示例

以下 PROC SQL 步骤创建视图 Manager.InfoView。该视图访问存储在三个 SAS 库（Fa1、Fa2 和 Fa3）中的关于空乘人员的数据。可以在操作系统级别为 Fa1、Fa2 和 Fa3 库分配访问权限，以防止

- 第 1 级空乘人员读取存储在 Fa2 和 Fa3 库中的数据
- 第 2 级空乘人员读取存储在 Fa1 和 Fa3 库中的数据
- 第 3 级空乘人员读取存储在 Fa1 和 Fa2 库中的数据

还可以分配访问权限，允许管理员（有权访问所有 SAS 库）查看所有信息。

```
proc sql;
   create view manager.info as
   select *
   from fa1:info
   outer union corr
   select *
   from fa2:info
   outer union corr
   select *
   from fa3:info;
```

## 更新 PROC SQL 视图

### 概述

在以下条件下，可以使用 INSERT、DELETE 和 UPDATE 语句更新 PROC SQL 视图底层的数据：

- 只能通过视图更新单个表。该表不能与另一个表连接或链接，也不能包含子查询。
- 可以使用列的别名更新列，但不能更新派生列（由表达式生成的列）。
- 可以更新包含 WHERE 子句的视图。WHERE 子句可以在 UPDATE 子句或视图中指定。不能更新包含任何其他子句（如 ORDER BY 或 HAVING 子句）的视图。
- 不能更新汇总视图（包含 GROUP BY 子句的视图）。

更新视图不会更改视图的存储指令。仅更新底层表中的数据。

### 示例

以下 PROC SQL 步骤创建视图 Sasuser.Raisev，其中包含列 Salary 和 MonthlySalary。引用该视图的后续查询显示这些列。

```
proc sql;
create view sasuser.raisev as
select empid, jobcode,
salary format=dollar12.,
salary/12 as MonthlySalary format=dollar12.
from payroll.master;

proc sql;
select *
from sasuser.raisev
where jobcode in ('PT2','PT3');
```

| 员工 ID | 职位代码 | 薪水 | 月薪 |
|---|---|---|---|
| 1333 | PT2 | $124,048 | $10,337 |
| 1404 | PT2 | $127,926 | $10,661 |
| 1118 | PT3 | $155,931 | $12,994 |
| 1410 | PT2 | $118,559 | $9,880 |
| 1777 | PT3 | $153,482 | $12,790 |
| 1106 | PT2 | $125,485 | $10,457 |
| 1442 | PT2 | $118,350 | $9,863 |
| 1478 | PT2 | $117,884 | $9,824 |
| 1890 | PT2 | $120,254 | $10,021 |
| 1107 | PT2 | $125,968 | $10,497 |
| 1830 | PT2 | $118,259 | $9,855 |
| 1928 | PT2 | $125,801 | $10,483 |

假设您想要更新视图以显示职位代码为 PT3 的员工的薪水增加。可以使用 UPDATE 语句更改列 Salary，并在 UPDATE 子句中使用 WHERE 子句来标识 JobCode 值等于 PT3 的行。虽然 MonthlySalary 是派生列且无法使用 UPDATE 语句更改，但它会被更新，因为它是从 Salary 派生的。

提交 PROC SQL 步骤后，SAS 日志中会出现一条注释，指示更新了多少行：

```
proc sql;
update sasuser.raisev
set salary=salary * 1.20
where jobcode='PT3';
```

### 表 7.3 SAS 日志

```
116 proc sql;
117 update sasuser.raisev
118 set salary=salary * 1.20
119 where jobcode='PT3';
NOTE: 2 rows were updated in SASUSER.RAISEV.
```

注意：请记住，行是在视图 Sasuser.Raisev 的底层表中更新的。

重新提交查询时，JobCode 等于 PT3 的行中会显示 Salary 和 MonthlySalary 的更新值：

