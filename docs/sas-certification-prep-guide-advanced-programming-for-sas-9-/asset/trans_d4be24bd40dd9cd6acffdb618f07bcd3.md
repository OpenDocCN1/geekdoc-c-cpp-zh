

## 使用相关子查询对数据进行子集筛选

### 概述

相关子查询无法独立求值，其结果依赖于外部查询传递给它们的值。相关子查询会针对外部查询中的每一行进行求值，因此通常比非相关子查询需要更多的处理时间。

注意：通常，PROC SQL 连接是相关子查询的更高效替代方案。您应该已经熟悉基本的 PROC SQL 连接。

### 示例

请考虑一个包含相关子查询的 PROC SQL 查询示例。以下查询显示同时也是经理的所有领航员的姓名。子查询中的 WHERE 子句列出了列 Staffmaster.EmpID，即外部查询必须传递给相关子查询的列。

```sql
proc sql;
   select lastname, firstname
   from sasuser.staffmaster
   where 'NA' =
   (select jobcategory
   from sasuser.supervisors
   where staffmaster.empid =
   supervisors.empid);
```

注意：当某列在多个表中出现时，列名前会加上表名或别名以避免歧义。在此示例中，EmpID 同时出现在两个表中，因此在每次引用该列时都会在前面指定相应的表名。

以下是此查询的输出。有三位领航员同时也是经理。

| 姓氏 | 名字 |
|---|---|
| FERNANDEZ | KATRINA |
| NEWKIRK | WILLIAM |
| RIVERS | SIMON |

### 使用 EXISTS 和 NOT EXISTS 条件运算符

在外部查询的 WHERE 子句或 HAVING 子句中，可以使用 EXISTS 或 NOT EXISTS 条件运算符来测试子查询返回的一组值是否存在或不存在。

| 条件 | 为真时... |
|---|---|
| EXISTS | 子查询返回 *至少一行* |
| NOT EXISTS | 子查询返回 *无数据* |

注意：EXISTS 和 NOT EXISTS 运算符可用于相关子查询和非相关子查询。

### 示例：带 NOT EXISTS 的相关子查询

请考虑一个包含 NOT EXISTS 条件运算符的示例 PROC SQL 查询。假设您正在使用以下表：

- Sasuser.Flightattendants 包含所有乘务员的姓名和员工 ID 号。
- Sasuser.Flightschedule 为分配到每个航班的每个日期的每名机组成员包含一行。

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_89_0.png)

现在假设您想按姓名列出未排班的乘务员。也就是说，您想识别下面高亮显示区域中的数据。

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_89_1.png)

以下 PROC SQL 查询通过使用相关子查询和 NOT EXISTS 运算符完成此任务：

```sql
proc sql;
select lastname, firstname
from sasuser.flightattendants
where not exists
(select *
from sasuser.flightschedule
where flightattendants.empid = flightschedule.empid);
```

以下是输出。

| 姓氏 | 名字 |
|---|---|
| PATTERSON | RENEE |
| VEGA | FRANKLIN |

## 验证查询语法

### 概述

在构建 PROC SQL 查询时，您可能会发现不实际执行查询而对其进行检查更高效。要在不执行查询的情况下验证查询中引用的列和表的语法及存在性，请使用以下任一项：

- PROC SQL 语句中的 NOEXEC 选项
- SELECT 语句前的 VALIDATE 关键字。

考虑如何指定 NOEXEC 选项和 VALIDATE 关键字，并检查它们之间的细微差别。

### 使用 NOEXEC 选项

NOEXEC 选项在以下 PROC SQL 语句中指定：

```sql
proc sql noexec;
select empid, jobcode, salary
from sasuser.payrollmaster
where jobcode contains 'NA'
order by salary;
```

如果查询有效且所有引用的列和表都存在，SAS 日志将显示以下消息。

### 表 2.5 SAS 日志

> NOTE: 由于 NOEXEC 选项，未执行该语句。

或者，如果查询中存在任何错误，SAS 会在日志中显示标准错误消息。

调用 NOEXEC 选项时，SAS 会检查该 PROC SQL 步骤中所有查询的语法准确性，但不会执行它们。

### 使用 VALIDATE 关键字

您在 SELECT 语句前指定 VALIDATE 关键字；它不用于任何其他 PROC SQL 语句。

我们将使用 VALIDATE 关键字而不是 NOEXEC 选项来修改前面的 PROC SQL 查询：

```sql
proc sql;
validate;
select empid, jobcode, salary
from sasuser.payrollmaster
where jobcode contains 'NA'
order by salary;
```

注意：VALIDATE 关键字后面不跟分号。

如果查询有效，SAS 日志将显示以下消息。

### 表 2.6 SAS 日志

> NOTE: PROC SQL 语句语法有效。

如果查询中存在错误，SAS 会在日志中显示标准错误消息。

VALIDATE 关键字与 NOEXEC 选项的主要区别在于，VALIDATE 关键字仅影响紧随其后的 SELECT 语句，而 NOEXEC 选项适用于 PROC SQL 步骤中的所有查询。如果您正在处理包含多个 SELECT 语句的 PROC SQL 查询，则必须在要检查的每个 SELECT 语句前指定 VALIDATE 关键字。

### 其他功能

除了 SELECT 语句，PROC SQL 还支持以下语句。

| 语句 | 用途 |
|---|---|
| ALTER TABLE expression; | 在表中添加、删除和修改列 |
| CREATE expression; | 构建新表、视图或索引 |
| DELETE expression; | 从表或视图中删除不需要的行 |
| DESCRIBE expression; | 显示表和视图属性 |
| DROP expression; | 删除整个表、视图或索引 |
| INSERT expression; | 向表或视图添加数据行 |

| 语句 | 用途 |
|---|---|
| RESET <option(s)>; | 在不重新调用过程的情况下添加或更改 PROC SQL 选项 |
| UPDATE expression; | 修改表或视图中现有行的数据值 |

您可以在以下章节中了解这些 PROC SQL 语句的更多信息：

- "使用 PROC SQL 水平合并表格" 第 86 页
- "使用 PROC SQL 垂直合并表格" 第 132 页
- "使用 PROC SQL 创建和管理表格" 第 175 页
- "使用 PROC SQL 创建和管理索引" 第 238 页
- "使用 PROC SQL 创建和管理视图" 第 260 页
- "使用 PROC SQL 管理处理" 第 278 页。

### 摘要

### 内容

本节包含以下主题。

- "文本摘要" 第 77 页
- "语法" 第 79 页
- "示例程序" 第 79 页
- "要点" 第 80 页

### 文本摘要

### 查看 SELECT 语句语法

SELECT 语句及其子句是用于构建所有 PROC SQL 查询的基础。

### 显示所有列

要按表中存储的顺序显示所有列，请在 SELECT 子句中使用星号 (*)。要将列的扩展列表写入 SAS 日志，请在 PROC SQL 语句中使用 FEEDBACK 选项。

### 限制显示的行数

要限制 PROC SQL 显示为输出的行数，请在 PROC SQL 语句中使用 OUTOBS=n 选项。

### 从输出中消除重复行

要从查询结果中消除重复行，请在 SELECT 子句中使用关键字 DISTINCT。

### 使用条件运算符对行进行子集筛选

在 PROC SQL 查询中，使用带有任何有效 SAS 表达式的 WHERE 子句来对数据进行子集筛选。SAS 表达式可以包含一个或多个运算符，包括以下条件运算符：

- BETWEEN-AND 运算符在包含的值范围内进行选择
- CONTAINS 或 ? 运算符选择字符串
- IN 运算符从固定值列表中进行选择
- IS MISSING 或 IS NULL 运算符选择缺失值
- LIKE 运算符选择模式
- sounds-like (*=) 运算符选择拼写变体

### 使用计算值对行进行子集筛选

理解 PROC SQL 如何处理计算列非常重要。当您在 WHERE 子句中使用列别名来引用计算值时，必须将关键字 CALCULATED 与别名一起使用。

### 增强查询输出

您可以使用 SAS 增强功能（如列格式和标签、标题和脚注以及字符约束）来增强 PROC SQL 查询输出。

### 汇总和分组数据

PROC SQL 计算汇总函数并输出结果，其方式取决于多种因素的组合：

- 汇总函数是否将一个或多个列作为参数
- 查询是否包含 GROUP BY 子句
- 如果汇总函数在 SELECT 子句中指定，是否有其他列列在汇总函数之外
- 如果存在 WHERE 子句，是否仅包含在 SELECT 子句中指定的列。

要计算非缺失值，请使用 COUNT 汇总函数。

要选择要显示的组，请在 GROUP BY 子句后使用 HAVING 子句。

当您在 SELECT 子句或 HAVING 子句中使用汇总函数时，在某些情况下，PROC SQL 必须合并数据。当 PROC SQL 合并数据时，它会对数据进行两次遍历，这需要额外的处理时间。

### 使用子查询对数据进行子集筛选

在 PROC SQL 查询的 WHERE 或 HAVING 子句中，可以使用子查询对数据进行子集筛选。子查询是嵌套在另一个查询中并作为其一部分的查询。子查询可以将单行或多行的值返回给外部查询，但只能从单列返回值。

### 使用非相关子查询对数据进行子集筛选

非相关子查询独立于外部查询执行。您可以使用返回单个值或多个值的非相关子查询。要进一步限定 WHERE 或 HAVING 子句中指定的比较，可以在非相关（或相关）子查询前立即使用条件运算符 ANY 和 ALL。

