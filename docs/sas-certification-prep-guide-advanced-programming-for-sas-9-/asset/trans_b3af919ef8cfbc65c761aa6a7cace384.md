

注意：在包含查询子句的 INSERT TABLE 语句中，可在表名后可选地包含目标列名称列表。该列表可以包含表中所有列或仅部分列的名称。如果指定了可选的目标列名称列表，则语句仅为这些列提供值。目标列可以按任何顺序列出，无论它们在表中的位置如何。表中存在但未列出的任何列在插入的行中都将被赋予缺失值。

## 示例

某公司的一名机械师已从 2 级晋升至 3 级，您需要将此员工添加到 Sasuser.Mechanicslevel3（列出所有 3 级机械师的表）中。创建 Sasuser.Mechanicslevel3 的一个名为 Work.Mechanicslevel3_New 的临时副本，并在报告中显示新表：

```
proc sql;
   create table work.mechanicslevel3_new
   select *
   from sasuser.mechanicslevel3;
```

| EmpID | JobCode | Salary |
|---|---|---|
| 1439 | ME3 | $60,235 |
| 1409 | ME3 | $58,171 |
| 1379 | ME3 | $58,170 |
| 1521 | ME3 | $58,136 |
| 1385 | ME3 | $61,460 |
| 1420 | ME3 | $60,289 |
| 1882 | ME3 | $58,153 |

接下来，为新的 3 级员工向 Work.Mechanicslevel3_New 插入一行，该员工的 EmpID 为 1653。该员工目前列在 Sasuser.Mechanicslevel2 中，因此您的 INSERT 语句查询表 Sasuser.Mechanicslevel2。您的 PROC SQL 步骤以一条 SELECT 语句结束，该语句将修订后的表 Work.Mechanicslevel3_New 输出到报告中。

```
proc sql;
   insert into work.mechanicslevel3_new
   select empid, jobcode, salary
   from sasuser.mechanicslevel2
   where empid='1653';
   select *
   from work.mechanicslevel3_new;
```

| EmpID | JobCode | Salary |
|---|---|---|
| 1439 | ME3 | $60,235 |
| 1409 | ME3 | $58,171 |
| 1379 | ME3 | $58,170 |
| 1521 | ME3 | $58,136 |
| 1385 | ME3 | $61,460 |
| 1420 | ME3 | $60,289 |
| 1882 | ME3 | $58,153 |
| 1653 | ME2 | $48,151 |

您插入到 Work.Mechanicslevel3_New 中的行是上面的第 8 行。如您所见，新员工的 JobCode 和 Salary 值将需要更改。表中现有值的更新将在本章后面介绍。

注意：虽然此处在表底部显示了新行，但如果未使用 ORDER BY 子句，则无法保证 PROC SQL 查询中行的顺序。

## 创建具有完整性约束的表

### 概述

完整性约束是您可以指定的规则，用于限制可以存储在表中某个列的数据值。当与某个列关联的值被添加、更新或删除时，SAS 会强制执行完整性约束。完整性约束可帮助您保持数据的有效性和一致性。

您可以使用 PROC SQL 或 PROC DATASETS 创建完整性约束。PROC DATASETS 只能将约束分配给现有表。PROC SQL 可以在创建新表或修改现有表时分配约束。本章讨论在创建表时使用 PROC SQL 创建完整性约束。

注意：要了解使用 PROC DATASETS 创建完整性约束的更多信息，请参见第 656 页的“修改 SAS 数据集和跟踪更改”。有关完整性约束的更多信息，请参见 SAS 文档。

注意：要使用 PROC SQL 向现有表添加完整性约束，请使用 ALTER TABLE 语句。

当您在表上放置完整性约束时，您需要指定要创建的约束类型。每个约束都有不同的操作。

| 约束类型 | 操作 |
| :--- | :--- |
| CHECK | 确保特定值集或值范围是列中唯一的值。它还可以根据同一行中另一列的值来检查某一列中值的有效性。 |
| NOT NULL | 保证列在每行中都有非缺失值。 |
| UNIQUE | 强制列值的唯一性。 |
| PRIMARY KEY | 在表中唯一定义一行，可以是单个列或一组列。一个表只能有一个 PRIMARY KEY。PRIMARY KEY 包含 NOT NULL 和 UNIQUE 约束的属性。 |
| FOREIGN KEY | 通过将一个表中的列或一组列（FOREIGN KEY）与另一个表中的 PRIMARY KEY 匹配，将一个表中的一行或多行链接到另一个表中的特定行。这种父/子关系限制对 PRIMARY KEY 和 FOREIGN KEY 约束所做的修改。FOREIGN KEY 的唯一可接受值是 PRIMARY KEY 的值或缺失值。 |

注意：当您向包含数据的表添加完整性约束时，SAS 在添加约束之前会检查所有数据值，以确定它们是否满足约束。

您可以以两种方式使用完整性约束：常规约束和参照约束。常规约束使您能够限制单个表中列接受的数据值。参照约束使您能够将一个表中列的数据值与另一个表中列的数据值关联起来。

## 常规完整性约束

常规完整性约束使您能够限制单个表中列的值。以下四种完整性约束可用作常规完整性约束：

- CHECK
- NOT NULL
- UNIQUE
- PRIMARY KEY。

注意：如果没有任何 FOREIGN KEY 约束引用 PRIMARY KEY 约束，则该 PRIMARY KEY 约束是常规完整性约束。作为常规约束使用的 PRIMARY KEY 是分配 NOT NULL 和 UNIQUE 约束的简写。

## 参照完整性约束

当一个表中的 PRIMARY KEY 完整性约束被另一个表中的 FOREIGN KEY 完整性约束引用时，将创建参照完整性约束。创建参照完整性约束必须遵循两个步骤：

- 1. 在第一个表上定义 PRIMARY KEY 约束。
- 2. 在其他表上定义 FOREIGN KEY 约束。

注意：完整性约束

- 遵循 ANSI 标准
- 不能为视图定义
- 不能为生成数据集的历史版本定义

要创建具有完整性约束的表，请使用同时指定列和约束的 CREATE TABLE 语句。在 CREATE TABLE 语句中，有两种指定完整性约束的方法：

- 在列规范中
- 作为单独的约束规范。

您可以在同一 CREATE TABLE 语句中使用这两种方法中的一种或两种。

## 在列规范中创建约束

本章前面，您学习了如何使用包含列规范的 CREATE TABLE 语句创建表：

```
CREATE TABLE table-name
(column-specification-1<,
...column-specification-n>);
```

您还了解到，列规范由以下元素组成：

```
column-definition <column-constraint-1<, ... column-constraint-n>>
<MESSAGE=message-string<MSGTYPE=message-type>>
```

前面示例中使用的列规范仅包含列定义。现在我们将学习如何通过在列规范中指定可选列约束来创建带有列的完整性约束：

列规范中列约束的一般形式：

```
column-definition <column-constraint-1<, ... column-constraint-n>>
```

```
<MESSAGE=message-string<MSGTYPE=message-type>>
```

其中

column-constraint 是以下之一：

CHECK (expression)
指定表（由 CREATE TABLE 语句指定）中的所有行都满足该表达式，该表达式可以是任何有效的 where-expression。

DISTINCT
指定列的值在表中必须是唯一的。此约束与 UNIQUE 相同。

NOT NULL
指定列不包含空值或缺失值，包括特殊缺失值。

PRIMARY KEY
指定该列是 PRIMARY KEY 列，即不包含缺失值且其值唯一的列。

REFERENCES table-name <ON DELETE referential-action> <ON UPDATE referential-action>
指定该列是 FOREIGN KEY，即其值与另一个表（REFERENCES 指定的 table_name）中 PRIMARY KEY 列的值相关联的列。当被 FOREIGN KEY 引用的 PRIMARY KEY 列的值被更新或删除时，将执行引用操作。引用操作指定要对所有匹配的 FOREIGN KEY 值执行的操作类型，是以下之一：

CASCADE
允许更新 PRIMARY KEY 数据值，并将 FOREIGN KEY 中匹配的值更新为相同的值。

> 注意：此引用操作目前仅支持更新。

RESTRICT
仅在存在匹配的 FOREIGN KEY 值时发生。此引用操作是默认操作。

SET NULL
将所有匹配的 FOREIGN KEY 值设置为 NULL。

UNIQUE
指定列的值在表中必须是唯一的。此约束与 DISTINCT 相同。

> 注意：可选的 MSGTYPE= 和 MESSAGE= 元素将在本章后面讨论。

与列一样，完整性约束在表中必须具有唯一名称。当您通过在列规范中指定列约束来创建完整性约束时，SAS 会自动为约束分配名称。约束名称的形式取决于约束类型，如下所示：

