

options msglevel=i;
proc sql;
   select *
   from marchflights
   where flightnumber='182';
```

SAS 日志中的消息表明，在处理过程中使用了索引。

### 表 6.6 SAS 日志

| SAS 日志 |
|---------|
| INFO: 为 WHERE 子句优化选择了索引 daily。 |

### 示例：未使用索引的查询

假设你提交了另一个查询，该查询也引用了关键列 FlightNumber：

```
proc sql;
   select *
   from marchflights
   where flightnumber in ('182', '202');
```

在此示例中，SAS 日志显示该查询未使用索引。

### 表 6.7 SAS 日志

| SAS 日志 |
|---------|
| INFO: 未使用索引 daily。按索引顺序排序可能有所帮助。 |
| INFO: 未使用索引 daily。将 bufno 增加到 8 可能有所帮助。 |

注意：有关 BUFSIZE= 选项的更多信息，请参见第 715 页中的“使用 BUFSIZE= 选项”。

注意：SAS 版本 8 会显示指示何时使用索引的信息性消息，但不会显示指示何时未使用索引的消息。

由于 OPTIONS 语句是全局的，设置将保持有效，直到你修改它们或结束 SAS 会话。因此，在第二个查询或任何后续查询中，你不需要指定 MSGLEVEL=i，直到你想更改设置或 SAS 会话结束为止。

## 控制索引使用

一般来说，建议允许 SAS 决定在处理 PROC SQL 查询（或其他 SAS 程序）时是否使用索引，或使用哪个索引。但是，在某些情况下（例如测试），你可能会发现控制 SAS 使用索引很有用。

要控制索引使用，请使用 IDXWHERE= 和 IDXNAME= SAS 数据集选项来覆盖默认设置。你可以使用其中任何一个选项，但不能同时使用这两个选项。与其他 SAS 数据集选项一样，你在 PROC SQL 查询的 FROM 子句中表名后的括号内指定 IDXWHERE= 或 IDXNAME= 选项。

### 使用 IDXWHERE= 指示 SAS 使用或不使用索引

IDXWHERE= 选项使你能够覆盖 SAS 关于是否使用索引的决定。

IDXWHERE= 选项的一般形式：

```
IDXWHERE=YES | NO;
```

其中

- YES：告诉 SAS 选择最佳索引以优化 WHERE 表达式，并忽略对表进行顺序搜索可能更节省资源的可能性。

- NO：告诉 SAS 忽略所有索引，并通过对表进行顺序搜索来满足 WHERE 表达式的条件。

注意：当你知道可用索引不会优化 WHERE 子句处理时，请使用 IDXWHERE=NO 选项。

### 示例

在前一个示例中，你使用了 MSGLEVEL=I 选项来验证 PROC SQL 确实使用索引来处理以下查询：

```
options msglevel=i;
proc sql;
   select *
   from marchflights
   where flightnumber='182';
```

要强制 SAS 忽略索引并顺序处理表中的行，请在查询中指定 IDXWHERE=NO：

```
proc sql;
   select *
   from marchflights (idxwhere=no)
   where flightnumber='182';
```

SAS 日志中的一条消息表明，SAS 被强制顺序处理数据。

### 表 6.8 SAS 日志

| SAS 日志 |
|---------|
| INFO: 数据集选项 (IDXWHERE=NO) 强制对数据进行顺序遍历，而不是使用索引进行 WHERE 子句处理。 |

### 使用 IDXNAME= 指示 SAS 使用指定索引

IDXNAME= 选项指示 SAS 使用你指定的索引，即使 SAS 可能会选择不使用索引或使用不同的索引。

IDXNAME= 选项的一般形式：

```
IDXNAME=index-name;
```

其中 index-name 指定应用于处理的索引名称。

如果满足以下条件，SAS 将使用指定的索引：

- 指定的索引必须存在。
- 指定的索引必须适用，即其第一个或唯一列与 WHERE 表达式中的条件匹配。

注意：当你知道更好的索引时，请使用 IDXNAME= 选项，这样 SAS 就不必进行评估。

### 示例

在前一个示例中，一个名为 daily 的复合索引已定义在临时表 Marchflights 的列 FlightNumber 和 Date 上。假设你使用以下 PROC SQL 步骤在列 Date（复合索引中的次要键）上创建第二个索引（一个简单索引）：

```
proc sql;
   create index Date
   on work.marchflights(Date);
```

接下来，你提交以下查询：

```
proc sql;
   select *
   from marchflights
   where date='01MAR2000'd;
```

此查询中的 WHERE 子句引用了关键列 Date。默认情况下，SAS 决定是否使用索引，以及如果使用索引，使用哪个索引。SAS 日志表明，在 Date 上同时定义了简单索引和复合索引时，PROC SQL 使用了简单索引 Date 来处理查询。

### 表 6.9 SAS 日志

| SAS 日志 |
|---------|
| INFO: 为 WHERE 子句优化选择了索引 Date。 |

注意：此示例假设前一个示例中指定的 MSGLEVEL=I 选项仍然有效。

你决定要强制 PROC SQL 使用索引 daily 而不是 Date，因此你在查询中添加了 IDXNAME=：

```
proc sql;
   select *
   from marchflights (idxname=daily)
   where flightnumber='182';
```

提交此查询后，SAS 日志中的一条消息表明 PROC SQL 使用了索引 daily：

### 表 6.10 SAS 日志

| SAS 日志 |
|---------|
| INFO: 为 WHERE 子句优化选择了索引 daily。 |

## 删除索引

### 概述

要删除（删除）一个或多个索引，请使用 DROP INDEX 语句。

DROP INDEX 语句的一般形式：

```
DROP INDEX index-name-1 <, ...index-name-n>
FROM table-name;
```

其中

index-name 指定一个存在的索引。

table-name 指定包含指定索引的表。table-name 可以是以下之一：

- 一级名称
- 两级 libref.table 名称
- 用单引号括起来的物理路径名。

### 示例：删除复合索引

以下 PROC SQL 步骤使用 DROP INDEX 语句从临时表 Marchflights 中删除复合唯一索引 daily。（此索引在本章前面的示例中创建。）

```
proc sql;
drop index daily
from work.marchflights;
```

提交此步骤后，SAS 日志会显示一条消息，指示索引已被删除。

### 表 6.11 SAS 日志

| SAS 日志 |
|---------|
| NOTE: 索引 daily 已被删除。 |

## 摘要

### 内容

本节包含以下主题。

- “文本摘要”在第 253 页
- “语法”在第 254 页
- “示例程序”在第 254 页
- “要点”在第 255 页

### 文本摘要

### 了解索引

索引是定义在表的一列或多列上的辅助文件，这些列称为键列。索引存储唯一的列值和一组访问指令，使你可以通过索引值访问表中的行。当使用索引来处理 PROC SQL 查询时，PROC SQL 会直接访问（而无需读取所有先前的行），而不是顺序访问。

你可以创建两种类型的索引：

- 简单索引（针对一列的索引）
- 复合索引（针对两列或多列的索引）。

你可以将任一类型的索引定义为唯一索引，这要求每行的键列值必须唯一。

### 决定是否创建索引

在决定是否创建索引时，你必须权衡性能改进的好处与资源使用增加的成本。某些类别的 PROC SQL 查询可以通过使用索引来优化。为了优化 PROC SQL 查询的性能，你可以遵循一些创建索引的基本准则。

### 创建索引

要在表的一列或多列上创建索引，请使用 CREATE INDEX 语句。要指定唯一索引，请添加关键字 UNIQUE。

### 显示索引规范

要为定义了一个或多个指定表的每个索引在 SAS 日志中显示 CREATE INDEX 语句，请使用 DESCRIBE TABLE 语句。

### 管理索引使用

要有效管理索引，了解 SAS 如何决定是否使用索引以及使用哪个索引非常重要。

要查明是否正在使用索引，请在 PROC SQL 语句之前的 OPTIONS 语句中指定 SAS 选项 MSGLEVEL=I。此选项使 SAS 能够写入

